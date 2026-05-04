# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Out-of-tree Linux kernel module (`apple-bce.ko`) for MacBook 2018+ models with the Apple T2 chip. Binds to PCI device `106b:1801` and provides three layers of functionality from a single module.

## Build / install

```sh
make           # builds against /lib/modules/$(uname -r)/build
make clean
make install   # installs into modules tree (modules_install)
```

There is no test suite — this is a kernel driver. Verification means loading the module on real T2 hardware and checking `dmesg` for the `apple-bce:` / `bce-vhci:` / `aaudio:` prefixes.

Build-time flags live at the top of `Makefile`:
- `-DWITHOUT_NVME_PATCH` is set by default. See "Function-0 NVMe quirk" below before changing it.
- Uncomment `MY_CFLAGS += -g -DDEBUG` to enable `pr_debug` output.

Targets multiple kernel versions; expect `LINUX_VERSION_CODE` ifdefs (e.g. `class_create` API change at 6.4, build fixes through 6.18). When changing kernel-API touchpoints, preserve the version guards.

## Branch layout

- `main` / `aur` — current development; identical heads. `aur` is the upstream default.
- `master` — older branch; per README, does **not** support system suspend/resume.
- `suspend`, `suspend-merge` — suspend/resume work.

Open PRs target `aur`, not `main` (see git status preamble).

## Architecture

Three components compiled into one module (see `apple-bce-objs` in `Makefile`):

```
                    PCI probe (apple_bce.c)
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
     BCE core            VHCI (vhci/)       Audio (audio/)
   mailbox + queues   virtual USB HCD      ALSA PCM driver
```

### 1. BCE core (root directory)

Establishes the transport that VHCI and Audio both ride on. Two distinct mechanisms:

**Mailbox** (`mailbox.[ch]`) — small synchronous control channel via MMIO at PCI BAR 4. Used only at startup/shutdown for the firmware version handshake (`BCE_MB_SET_FW_PROTOCOL_VERSION`, currently `0x20001`), command-queue registration, and suspend/resume state save/restore. `bce_mailbox_send` blocks on a completion; the response is delivered by `bce_handle_mb_irq` (IRQ vector 0).

**Submission Queue / Completion Queue pairs** (`queue.[ch]`, `queue_dma.[ch]`) — ring buffers in DMA-coherent memory at PCI BAR 2, used for all ongoing data flow. Architecture mirrors NVMe: one CQ can collect completions for many SQs. Up to `BCE_MAX_QUEUE_COUNT` (256) queues live in `bce->queues[]`.
- Queues 0 and 1 are special: `cmd_cq` (CQ) and `cmd_cmdq` (a `bce_queue_cmdq` wrapping an SQ). The cmdq is how the *driver* asks the *device* to register additional SQ/CQ pairs after boot — see `bce_cmd_register_queue`.
- All other queues (2..255) are allocated by the higher layers via `bce_create_cq` / `bce_create_sq`.
- The shared DMA-IRQ handler (`bce_handle_dma_irq`, IRQ vector 4) walks every CQ and dispatches completions back to the originating SQ's callback.

**Function-0 NVMe quirk** (`apple_bce.c:80-89`) — Apple's silicon will only accept DMA from this PCI function if function 0 (the NVMe controller) on the same slot has been made bus master. The driver grabs function 0 via `pci_get_slot` and `pci_set_master`s it. `WITHOUT_NVME_PATCH` skips the `pci_enable_device_mem` call on function 0 — appropriate when a separate NVMe driver patch already enables that device. Without the flag, both this module and the NVMe driver would call enable/disable on the same `pci_dev`, which breaks refcounts.

`global_bce` is a singleton: the driver assumes one BCE device per system. Audio init (`aaudio_module_init`) reads it directly.

### 2. VHCI — virtual USB host controller (`vhci/`)

Registers a `usb_hcd` so the Linux USB stack can talk to T2-attached devices (built-in keyboard, trackpad, Touch Bar, ambient-light sensor, etc.) — actual class drivers (hid, etc.) come from elsewhere in the kernel.

Five **message queues** (`bce_vhci_message_queue` in `vhci/queue.[ch]`) carry traffic to the device, paired with five **event queues** that receive responses/notifications back. They split traffic by criticality/latency: `commands`, `system`, `isochronous`, `interrupt`, `asynchronous`. All five share one CQ (`ev_cq`) on the host side.

The **command queue** (`bce_vhci_command_queue`, layered on top of `msg_commands`) wraps request/response into a synchronous call. The full command vocabulary — controller enable/start/pause, port power/reset/status, device create/destroy, endpoint create/destroy/set-state — lives as inline helpers in `vhci/command.h`. Add new commands there.

Each USB endpoint becomes a `bce_vhci_transfer_queue` (`vhci/transfer.[ch]`) with its own CQ + in/out SQs. URBs flow through a state machine (`bce_vhci_urb_state`); control transfers have extra states for the SETUP packet round-trip.

Hub state changes from the device arrive as events; `port_change_pending` is the bitmap consumed by `bce_vhci_hub_status_data`. Recent fixes in this area: `12dd8f9`, `e39a7da`, `bbdfac9` — touch this carefully.

### 3. Audio — ALSA PCM driver (`audio/`)

Output-only ALSA card for the T2's audio interface (speakers, headphone jack with hotplug detection via `snd_jack`).

`audio/protocol.[ch]` defines the wire protocol: tagged messages with a 4-byte tag, a type (command/response/notification), a device id, and op-specific payload. Property gets/sets use Apple's CoreAudio four-char-code addressing (scope `'glob'` / `'inpt'` / `'outp'`, selectors like `'uid '`, `'jack'`, `'ltnc'`).

`audio/protocol_bce.[ch]` is the transport adapter — a private BCE CQ plus two SQs (`qin` for device→host, `qout` for host→device). Outgoing requests get a numeric tag (`AAUDIO_BCE_QUEUE_TAG_COUNT` slots in `pending_entries[]`); the matching response is routed back to the waiting caller's completion. Use the `aaudio_send` / `aaudio_send_cmd_sync` macros in callers — they handle reservation, tag assignment, and timeout in one shot.

`audio/audio.[ch]` runs device discovery: alive notification → `GET_DEVICE_LIST` → for each device, `GET_OUTPUT_STREAM_LIST`, fetch UID/format/latency, allocate an `aaudio_subdevice`, and register a `snd_pcm`. The device sends timestamp updates via `AAUDIO_MSG_UPDATE_TIMESTAMP` which `pcm.c` translates to ALSA frame positions.

DMA buffers for audio data live in a separate MMIO region (`reg_mem_bs`, BAR-mapped) that's written to by the host CPU and read by the T2 — not the SQ/CQ rings.

## Conventions worth knowing

- All three components register cleanup paths with goto chains in their probe/init — when adding a new init step, add the matching `goto fail_*:` unwind in reverse order. The pattern in `apple_bce_probe` is the canonical example.
- Mailbox messages encode `(type, value)` into a u64 via `BCE_MB_MSG` / `BCE_MB_TYPE` / `BCE_MB_VALUE`. `value` is 58 bits.
- DMA mask is 37 bits (`DMA_BIT_MASK(37)`) — this is what the T2 supports, don't widen it.
- Don't add new `pr_info` for hot paths; the driver already runs in performance-sensitive USB/audio code paths. Use `pr_debug` (gated by the `DEBUG` build flag) instead.
