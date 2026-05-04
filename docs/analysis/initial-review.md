# Code Review: apple-bce-drv

**Date:** 2026-04-27
**Branch:** `main` (= `aur` HEAD `6e7de5a`)
**Scope:** Full module — `apple-bce.ko` (~4,500 LOC across BCE core, VHCI, audio).
**Reviewer focus:** memory safety, locking, error paths, DMA correctness, IRQ races, trust boundaries.

This is a kernel module bound to PCI device `106b:1801` (Apple T2). Bugs at this layer cause kernel panics, memory corruption, lockups, or interfere with NVMe (function 0). Severity ratings reflect that context.

## Methodology

This document is the result of six passes:

1. **Initial pass** (single reviewer, full module) — first cut of findings.
2. **Per-file deep dive** — 11 dedicated reviewer agents, one per `.c`/`.h` pair, each instructed to (a) confirm or refute the initial pass's findings for their files, and (b) hunt independently for additional bugs.
3. **Per-file second deep dive** — 11 fresh reviewer agents, each told to read this document, locate their file's section, deduplicate against documented items, and hunt for further bugs.
4. **Per-file third deep dive** — 11 further reviewer agents, same dedup discipline, told to be honest about diminishing returns.
5. **Per-file fourth deep dive** — 11 final reviewer agents, strict dedup; 10 of 11 returned "No new findings." **Loop terminated** — the corpus is effectively exhausted.
6. **Per-file validation pass** — 11 reviewer agents critically re-read each documented finding against the actual source; 3 findings REFUTED, 17 severity corrections applied, 6 duplicates flagged.

Headers without a matching `.c` (`vhci/command.h`, `audio/description.h`) were folded into their natural neighbor's review.

Findings below are organized **by file**. Within each file, items are ordered by severity (CRITICAL → LOW). Each entry preserves the original ID where applicable (e.g. `[C1]`, `[H4]`); items added in pass 2 are tagged `[NEW]`; items added in pass 3 are tagged `[NEW-R2]`; items added in pass 4 are tagged `[NEW-R3]`; the single item added in pass 5 is tagged `[NEW-R4]`. Pass-6 validation outcomes are inline: `**[VALIDATED]**` confirms; `**[REFUTED]**` marks a finding as invalid; `**[RE-CLASSED: X→Y]**` records a severity adjustment.

## Severity legend

- **CRITICAL** — memory unsafety, kernel panic, persistent lockup, security boundary issue.
- **HIGH** — functional breakage on common paths, leaks that grow without bound, missing NULL checks on allocations that fail under memory pressure.
- **MEDIUM** — correctness gaps that surface on edge paths, race windows, missing error propagation.
- **LOW** — style, dead code, minor inefficiency, log noise.

## Headline counts

| Severity | P1 | P2 | P3 | P4 | P5 | Validated | **Net** |
|----------|----|----|----|----|----|-----------|---------|
| CRITICAL | 9  | 16 | 2  | 1  | 0  | −4        | **24**  |
| HIGH     | 12 | 38 | 25 | 9  | 0  | −6        | **78**  |
| MEDIUM   | 14 | 33 | 31 | 25 | 1  | +3        | **107** |
| LOW      | 10 | 21 | 23 | 15 | 0  | +4        | **73**  |
| **Total**|**45**|**108**|**81**|**50**|**1**|**−3**|**282**|

**Convergence + validation:** discovery density dropped 45 → 108 → 81 → 52 → 1 across five discovery rounds. The final validation pass confirmed the big-ticket CRITICALs (queue_dma data corruption, protocol.c macro trust boundaries, audio probe/teardown UAFs, mailbox C2), REFUTED 3 findings (apple_bce firmware-owns-buffer misread, vhci/queue "second C3 variant", transfer.c control-URB accounting asymmetry), and re-classed 17 findings (mostly downgrades where the threat model or lock-graph was overstated).

Two findings from pass 1 were re-evaluated as **partially incorrect** (`[H11]`, `[M1]`) — see the apple_bce.c section.

---

## GitHub issue tracker progress

**Target:** https://github.com/ronnyf/apple-bce-drv (issues enabled, labels created)

**Plan (per user direction):**
- Skip REFUTED and DUPLICATE findings.
- CRITICAL + HIGH → one GitHub issue each (rich body: location / root cause / impact / suggested fix / references).
- MEDIUM + LOW → one **tracker issue per file** linking back to the relevant section of this doc.

**Labels applied per issue:** `severity:{critical|high|medium|low}` + one `component:*` + one or more `kind:*`.

**Resumability:** every new issue gets recorded in the per-file tables below with its GitHub issue number. On restart, work continues from the first `pending` row.

### Global status

| Stage | Status |
|-------|--------|
| Enable issues | ✅ done |
| Create labels | ✅ done (24 labels) |
| Tracker tables seeded | ✅ done |
| CRITICAL issues created | ✅ done (21 created; AB-C01 re-classed to HIGH, AP-C04 re-classed to MEDIUM/tracker) |
| HIGH issues created | ✅ done (81 created; VH-H01 re-classed from CRITICAL) |
| Per-file MEDIUM/LOW trackers | ✅ done (11 created: #10, #15, #22, #46, #53, #72, #89, #97, #100, #105, #115) |

### Per-file tracker tables

Each finding below is assigned a stable ID of the form `<FILE>-<SEV><NN>`. Columns:
- **ID** — stable ID (this doc's ordering)
- **Sev** — CRITICAL (C) / HIGH (H) / MEDIUM (M) / LOW (L)
- **File:line** — primary source location
- **Issue** — GitHub issue number once created; `—` if skipped (REFUTED/DUPLICATE); `…` if pending
- **Status** — pending / created / skipped

#### apple_bce.c / apple_bce.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| AB-C01 | C | apple_bce.c:285–301 | Double-free of `dma_ptr` after 5 SAVE_STATE failures (RE-CLASSED to HIGH) | [#1](https://github.com/ronnyf/apple-bce-drv/issues/1) | created |
| AB-C02 | C | apple_bce.c:82–89 | `pci_get_slot` result not NULL-checked → NULL deref | [#2](https://github.com/ronnyf/apple-bce-drv/issues/2) | created |
| AB-H01 | H | apple_bce.c:104 | `bce_vhci_create` return value ignored | [#3](https://github.com/ronnyf/apple-bce-drv/issues/3) | created |
| AB-H02 | H | apple_bce.c:260 | `global_bce` not cleared in remove → UAF | [#4](https://github.com/ronnyf/apple-bce-drv/issues/4) | created |
| AB-H03 | H | apple_bce.c:50–54,120 | `device_create` ERR_PTR not normalized in fail block | [#5](https://github.com/ronnyf/apple-bce-drv/issues/5) | created |
| AB-H04 | H | apple_bce.c:342–353 | `apple_bce_suspend` missing `pci_save_state` / `pci_set_power_state` | [#6](https://github.com/ronnyf/apple-bce-drv/issues/6) | created |
| AB-H05 | H | apple_bce.c:72 vs 97 / 196–201 | DMA IRQ registered before queues; unbarriered publication | [#7](https://github.com/ronnyf/apple-bce-drv/issues/7) | created |
| AB-H06 | H | apple_bce.c:7,396,50 | `alloc_chrdev_region` size-1 collides on second probe | [#8](https://github.com/ronnyf/apple-bce-drv/issues/8) | created |
| AB-H07 | H | apple_bce.c:177–183 vs 169–174 | Asymmetric cleanup in `bce_free_command_queues` → dangling `queues[1]` / `cmd_cmdq` | [#9](https://github.com/ronnyf/apple-bce-drv/issues/9) | created |
| AB-M-track | M/L | apple_bce.c | Tracker: 11 MEDIUM + 4 LOW in this file | [#10](https://github.com/ronnyf/apple-bce-drv/issues/10) | created |

#### mailbox.c / mailbox.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| MB-C01 | C | mailbox.c:35–46 | C2: Mailbox permanently stuck after a single timeout | [#16](https://github.com/ronnyf/apple-bce-drv/issues/16) | created |
| MB-H01 | H | mailbox.c:36–44 | Missing memory barrier between IRQ `mb_result` store and waiter load | [#17](https://github.com/ronnyf/apple-bce-drv/issues/17) | created |
| MB-H02 | H | mailbox.c:23–26 | `bce_mailbox_send` unannotated for atomic-context safety | [#18](https://github.com/ronnyf/apple-bce-drv/issues/18) | created |
| MB-H03 | H | mailbox.h:29 | `BCE_MB_MSG` silently truncates oversized type/value | [#19](https://github.com/ronnyf/apple-bce-drv/issues/19) | created |
| MB-H04 | H | mailbox.c:19–46 | No sender-to-reply correlation; stale late IRQ wakes new sender | [#20](https://github.com/ronnyf/apple-bce-drv/issues/20) | created |
| MB-H05 | H | mailbox.h:16–27, mailbox.c:69–77 | IRQ handler has no type dispatch; unsolicited events consumed | [#21](https://github.com/ronnyf/apple-bce-drv/issues/21) | created |
| MB-M-track | M/L | mailbox.c | Tracker: 7 MEDIUM + 8 LOW in this file | [#22](https://github.com/ronnyf/apple-bce-drv/issues/22) | created |

#### queue.c / queue.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| Q-H01 | H | queue.c:7,100,113,193,203,319,348 | H1: multiple unchecked kzallocs, misordered checks, IDA leaks | [#34](https://github.com/ronnyf/apple-bce-drv/issues/34) | created |
| Q-H02 | H | queue.c:49 | IRQ-side `dev->queues[qid]` read without `queues_lock` → UAF | [#43](https://github.com/ronnyf/apple-bce-drv/issues/43) | created |
| Q-H03 | H | queue.c:241–256 | `bce_cmd_start` `__always_inline` returns with `cmdq->lck` held | [#49](https://github.com/ronnyf/apple-bce-drv/issues/49) | created |
| Q-H04 | H | queue.c:113 | H12: use `kcalloc` for overflow-safe alloc | [#54](https://github.com/ronnyf/apple-bce-drv/issues/54) | created |
| Q-H05 | H | queue.c:55–57 | Completion-index mismatch poisons CQ permanently | [#61](https://github.com/ronnyf/apple-bce-drv/issues/61) | created |
| Q-H06 | H | queue.c:67 vs queue.h:136 | `wmb()`/`rmb()` insufficient — use `smp_load_acquire`/`smp_store_release` | [#67](https://github.com/ronnyf/apple-bce-drv/issues/67) | created |
| Q-M-track | M/L | queue.c | Tracker: 8 MEDIUM + 5 LOW in this file | [#72](https://github.com/ronnyf/apple-bce-drv/issues/72) | created |

#### queue_dma.c / queue_dma.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| QD-C01 | C | queue_dma.c:88–93,126,141,144 | C6: multiple unchecked allocations (NULL deref) | [#36](https://github.com/ronnyf/apple-bce-drv/issues/36) | created |
| QD-C02 | C | queue_dma.c:153–156 | `el++` missing in segment-list loop — every multi-seg URB corrupts data | [#44](https://github.com/ronnyf/apple-bce-drv/issues/44) | created |
| QD-C03 | C | queue_dma.c:180–190 | `bce_unmap_segement_list` leaks a page per multi-seg URB | [#50](https://github.com/ronnyf/apple-bce-drv/issues/50) | created |
| QD-C04 | C | queue_dma.c:192–220 | `element->addr = offset` writes CPU offset where device expects DMA addr | [#57](https://github.com/ronnyf/apple-bce-drv/issues/57) | created |
| QD-H01 | H | queue_dma.c:162 | `dma_map_single` on `__get_free_page` buffer; missing `dma_sync_single_for_device` | [#60](https://github.com/ronnyf/apple-bce-drv/issues/60) | created |
| QD-H02 | H | queue_dma.c:21 | `cnt != nents` rejects valid IOMMU-coalesced mappings | [#64](https://github.com/ronnyf/apple-bce-drv/issues/64) | created |
| QD-H03 | H | queue_dma.c:77–104 | `vmalloc_to_page` assumes vmalloc origin; `pages[]` unchecked | [#68](https://github.com/ronnyf/apple-bce-drv/issues/68) | created |
| QD-H04 | H | queue_dma.c:58–61 | `sg_alloc_table` failure path calls `sg_free_table` on uninit'd table | [#73](https://github.com/ronnyf/apple-bce-drv/issues/73) | created |
| QD-H05 | H | queue_dma.c:127–130 | Page-coalescing math anchored on stale base | [#77](https://github.com/ronnyf/apple-bce-drv/issues/77) | created |
| QD-H06 | H | queue_dma.h:8–18 | Wire-format descriptor structs lack `__packed` + `__le*` | [#81](https://github.com/ronnyf/apple-bce-drv/issues/81) | created |
| QD-H07 | H | queue_dma.c:106–108 | `BCE_ELEMENTS_PER_PAGE` differs between 4 KiB vs 16 KiB host pages | [#92](https://github.com/ronnyf/apple-bce-drv/issues/92) | created |
| QD-H08 | H | queue_dma.c:123 | `for_each_sg` iterates pre-coalesce `nents` with post-coalesce `dma_address` | [#98](https://github.com/ronnyf/apple-bce-drv/issues/98) | created |
| QD-M-track | M/L | queue_dma.c | Tracker: 6 MEDIUM + 4 LOW in this file | [#100](https://github.com/ronnyf/apple-bce-drv/issues/100) | created |

#### vhci/vhci.c / vhci/vhci.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| VH-C01 | C | vhci.c:248 | C5: unchecked `kzalloc` for `bce_vhci_device` | [#29](https://github.com/ronnyf/apple-bce-drv/issues/29) | created |
| VH-C02 | C | vhci.c:781–784 | `bce_vhci_module_init` `fail_class:` runs `class_destroy(ERR_PTR)` | [#39](https://github.com/ronnyf/apple-bce-drv/issues/39) | created |
| VH-H01 | H | vhci.c:73–79 | `bce_vhci_destroy` leaks hcd (missing `usb_put_hcd`) + workqueue (RE-CLASSED from CRITICAL) | [#45](https://github.com/ronnyf/apple-bce-drv/issues/45) | created |
| VH-H02 | H | vhci.c:61–64 | `fail_hcd:` path leaks hcd on `usb_add_hcd` failure; `tq_state_wq` leak on every fail path | [#51](https://github.com/ronnyf/apple-bce-drv/issues/51) | created |
| VH-H03 | H | vhci.c:514,524 | H3: destroy on uninitialized cq | [#56](https://github.com/ronnyf/apple-bce-drv/issues/56) | created |
| VH-H04 | H | vhci.c:294–338 | H10: `dev` leaked on recreate failure in reset_device | [#59](https://github.com/ronnyf/apple-bce-drv/issues/59) | created |
| VH-H05 | H | vhci.c:86–105 | Controller left enabled if `cmd_controller_start` fails after enable | [#70](https://github.com/ronnyf/apple-bce-drv/issues/70) | created |
| VH-H06 | H | vhci.c:232–258 | `enable_device` doesn't validate `udev->portnum` (OOB into `port_to_device[16]`) | [#74](https://github.com/ronnyf/apple-bce-drv/issues/74) | created |
| VH-H07 | H | vhci.c:621–677 | `handle_firmware_events_w` peek logic drops ABORT check for msg2 | [#78](https://github.com/ronnyf/apple-bce-drv/issues/78) | created |
| VH-H08 | H | vhci.c:711–731 | `handle_usb_event` reads `devices[devid]` without locking → UAF | [#83](https://github.com/ronnyf/apple-bce-drv/issues/83) | created |
| VH-H09 | H | vhci.c:170 | `BIT(wIndex)` against u16 `port_power_mask` silently disables port ≥16 | [#91](https://github.com/ronnyf/apple-bce-drv/issues/91) | created |
| VH-H10 | H | vhci.c:41 | `alloc_ordered_workqueue` missing `WQ_MEM_RECLAIM` | [#101](https://github.com/ronnyf/apple-bce-drv/issues/101) | created |
| VH-H11 | H | vhci.c:340–343 | `check_bandwidth` stub returns 0 always (breaks ISOC/USB-audio) | [#103](https://github.com/ronnyf/apple-bce-drv/issues/103) | created |
| VH-M-track | M/L | vhci.c | Tracker: 10 MEDIUM + 13 LOW in this file | [#105](https://github.com/ronnyf/apple-bce-drv/issues/105) | created |

#### vhci/queue.c / vhci/queue.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| VQ-C01 | C | vhci/queue.c:228–249 | C3: `c->result` left pointing at caller's stack on cancel-reservation failure | [#11](https://github.com/ronnyf/apple-bce-drv/issues/11) | created |
| VQ-C02 | C | vhci/queue.c:37–45 | `message_queue_destroy` frees DMA before SQ teardown → device DMA into freed buffer | [#12](https://github.com/ronnyf/apple-bce-drv/issues/12) | created |
| VQ-H01 | H | vhci/queue.c:47–58 | `message_queue_write` advances tail + writes + doorbell without lock | [#13](https://github.com/ronnyf/apple-bce-drv/issues/13) | created |
| VQ-H02 | H | vhci/queue.c:148–162 | `reinit_completion` in pause loses a wake-up → 5s false timeout | [#14](https://github.com/ronnyf/apple-bce-drv/issues/14) | created |
| VQ-M-track | M/L | vhci/queue.c | Tracker: 5 MEDIUM + 8 LOW in this file | [#15](https://github.com/ronnyf/apple-bce-drv/issues/15) | created |

#### vhci/transfer.c / vhci/transfer.h / vhci/command.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| VT-C01 | C | transfer.c:17–50,317–360 | C4: void return + unchecked kzalloc in transfer queue setup | [#82](https://github.com/ronnyf/apple-bce-drv/issues/82) | created |
| VT-H01 | H | transfer.c:71–75 | H4: unchecked `kmalloc` with `GFP_KERNEL` under `urb_lock` | [#28](https://github.com/ronnyf/apple-bce-drv/issues/28) | created |
| VT-H02 | H | transfer.c:281–292 | H9: pause/resume window in `reset_w` | [#85](https://github.com/ronnyf/apple-bce-drv/issues/85) | created |
| VT-H03 | H | transfer.c:52–61 | `destroy_transfer_queue` missing `cancel_work_sync(&q->w_reset)` | [#86](https://github.com/ronnyf/apple-bce-drv/issues/86) | created |
| VT-H04 | H | transfer.c:157–182 | `available_commands` accounting drift on stale completions | [#87](https://github.com/ronnyf/apple-bce-drv/issues/87) | created |
| VT-H05 | H | transfer.c:562–584 | `q->active`/`q->stalled` mutated without `urb_lock` (verify lock path) | [#88](https://github.com/ronnyf/apple-bce-drv/issues/88) | created |
| VT-H06 | H | transfer.c:398–446 | `urb_request_cancel` NULL-derefs `urb->hcpriv`; double-giveback hazard | [#90](https://github.com/ronnyf/apple-bce-drv/issues/90) | created |
| VT-H07 | H | transfer.c:471 | `send_offset` wrap → device asked to DMA ~4 GB into small buffer | [#35](https://github.com/ronnyf/apple-bce-drv/issues/35) | created |
| VT-H08 | H | transfer.c:459–486 | Half-consumed message-queue reservation when DMA path errors | [#94](https://github.com/ronnyf/apple-bce-drv/issues/94) | created |
| VT-H09 | H | transfer.c:665–673 | `urb_resume` only handles `WAITING_FOR_COMPLETION` → URBs hang forever | [#95](https://github.com/ronnyf/apple-bce-drv/issues/95) | created |
| VT-M-track | M/L | transfer.c / command.h | Tracker: 9 MEDIUM + 5 LOW in this file group | [#97](https://github.com/ronnyf/apple-bce-drv/issues/97) | created |

#### audio/audio.c / audio.h / description.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| AU-C01 | C | audio.c:139–145 | C1: UAF + NULL deref in probe fail path | [#32](https://github.com/ronnyf/apple-bce-drv/issues/32) | created |
| AU-C02 | C | audio.c:262 | C7: off-by-one heap overflow on device UID | [#42](https://github.com/ronnyf/apple-bce-drv/issues/42) | created |
| AU-C03 | C | audio.c:113–115 | C8: `return status` in probe leaks all earlier resources permanently | [#48](https://github.com/ronnyf/apple-bce-drv/issues/48) | created |
| AU-C04 | C | audio.c:399–404 | C9: untrusted `bs_base` from device memory used as host pointer offset | [#52](https://github.com/ronnyf/apple-bce-drv/issues/52) | created |
| AU-C05 | C | audio.c:159–161 | `aaudio_remove` unconditional drvdata deref | [#63](https://github.com/ronnyf/apple-bce-drv/issues/63) | created |
| AU-C06 | C | audio.c:161–166 | `snd_card_free` ordered before subdevice teardown → UAF vs ALSA close & notifications | [#65](https://github.com/ronnyf/apple-bce-drv/issues/65) | created |
| AU-C07 | C | audio.c:411,367,409,125 | `dev->name` device-supplied field not guaranteed NUL-terminated | [#69](https://github.com/ronnyf/apple-bce-drv/issues/69) | created |
| AU-C08 | C | audio.c:104,107,119 | `aaudio_bce_init` resources leaked on probe-fail paths | [#75](https://github.com/ronnyf/apple-bce-drv/issues/75) | created |
| AU-C09 | C | audio.c:429–434 | Second-loop `i` OOB write into `bs->devices[20]` / `num_devices` wrap | [#79](https://github.com/ronnyf/apple-bce-drv/issues/79) | created |
| AU-H01 | H | audio.c:170 | H7: `pci_free_irq_vectors` without prior `pci_alloc_irq_vectors` | [#96](https://github.com/ronnyf/apple-bce-drv/issues/96) | created |
| AU-H02 | H | audio.c:248,476,503,512,599 | H8: multiple unchecked allocations | [#99](https://github.com/ronnyf/apple-bce-drv/issues/99) | created |
| AU-H03 | H | audio.c:484–517 | `dma_alloc_coherent` in `init_bs_stream_host` never freed (leaks per probe) | [#102](https://github.com/ronnyf/apple-bce-drv/issues/102) | created |
| AU-H04 | H | audio.c:594–604 | `handle_prop_change` unchecked kmalloc, parser ignored, work-after-exit | [#104](https://github.com/ronnyf/apple-bce-drv/issues/104) | created |
| AU-H05 | H | audio.c:619–620 | `aaudio_find_dev_by_dev_id` may return NULL; passed unconditionally | [#106](https://github.com/ronnyf/apple-bce-drv/issues/106) | created |
| AU-H06 | H | audio.c:443–446 | `set_input_stream_address_ranges` partial failure leaves BS BAR mutated | [#107](https://github.com/ronnyf/apple-bce-drv/issues/107) | created |
| AU-H07 | H | audio.c:63 | `device_link_add` return value ignored | [#108](https://github.com/ronnyf/apple-bce-drv/issues/108) | created |
| AU-H08 | H | audio.c:311 | `aaudio_cmd_property_listener` never unregistered | [#109](https://github.com/ronnyf/apple-bce-drv/issues/109) | created |
| AU-H09 | H | audio.c:305–306 | `aaudio_create_pcm` return value discarded | [#110](https://github.com/ronnyf/apple-bce-drv/issues/110) | created |
| AU-H10 | H | audio.c:326–337 | `aaudio_init_stream_info` continues with garbage on query failure | [#111](https://github.com/ronnyf/apple-bce-drv/issues/111) | created |
| AU-H11 | H | audio.c:491 | `dma_alloc_coherent` on wrong PCI device (audio vs BCE mask) | [#112](https://github.com/ronnyf/apple-bce-drv/issues/112) | created |
| AU-H12 | H | audio.c:173 | `aaudio_remove` never `pci_set_drvdata(dev, NULL)` | [#113](https://github.com/ronnyf/apple-bce-drv/issues/113) | created |
| AU-H13 | H | audio.c:574–592 vs 161–173 | Concrete UAF chain: prop-change work runs after `kfree(aaudio)` | [#114](https://github.com/ronnyf/apple-bce-drv/issues/114) | created |
| AU-M-track | M/L | audio/* | Tracker: 13 MEDIUM + 7 LOW in this file group | [#115](https://github.com/ronnyf/apple-bce-drv/issues/115) | created |

#### audio/protocol.c / audio/protocol.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| AP-C01 | C | protocol.c:13–19 | `READ_VAL`/`READ_VAR` macros have no bounds check | [#24](https://github.com/ronnyf/apple-bce-drv/issues/24) | created |
| AP-C02 | C | protocol.c:43–55,93,102,117 | Returned pointers into message buffer with unchecked device-controlled lengths | [#25](https://github.com/ronnyf/apple-bce-drv/issues/25) | created |
| AP-C03 | C | protocol.c:133–134,152–180 | `WRITE_VAL`/`WRITE_BIN` no destination bounds check — heap overflow possible | [#26](https://github.com/ronnyf/apple-bce-drv/issues/26) | created |
| AP-C04 | M | protocol.c:285 | Response echo (`obj`/`prop`) not validated — wrong-field writes silently accepted (RE-CLASSED to MEDIUM) | [#53](https://github.com/ronnyf/apple-bce-drv/issues/53) | created |
| AP-H01 | H | protocol.c:5–11 | `aaudio_msg_read_base` magic `*2` size check; `READ_START` doesn't enforce | [#27](https://github.com/ronnyf/apple-bce-drv/issues/27) | created |
| AP-H02 | H | protocol.c:285,295,320,325–329,342–346 | Out-pointer NULL not checked in response parsers | [#31](https://github.com/ronnyf/apple-bce-drv/issues/31) | created |
| AP-H03 | H | protocol.c:134 | `memcpy(dst, NULL, 0)` UB in `WRITE_BIN`; callers pass `NULL,0` | [#40](https://github.com/ronnyf/apple-bce-drv/issues/40) | created |
| AP-H04 | H | protocol.c:307–313 | `aaudio_cmd_set_property` ignores firmware-set status field | [#47](https://github.com/ronnyf/apple-bce-drv/issues/47) | created |
| AP-M-track | M/L | protocol.c | Tracker: 7 MEDIUM + 4 LOW in this file | [#53](https://github.com/ronnyf/apple-bce-drv/issues/53) | created |

#### audio/protocol_bce.c / audio/protocol_bce.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| APB-H01 | H | protocol_bce.c:11–29 | `aaudio_bce_init` resource leaks on partial failure | [#33](https://github.com/ronnyf/apple-bce-drv/issues/33) | created |
| APB-H02 | H | protocol_bce.c:128–134 | Missing upper bound on `tagn` → OOB read of `pending_entries[1000]` | [#41](https://github.com/ronnyf/apple-bce-drv/issues/41) | created |
| APB-M-track | M/L | protocol_bce.c | Tracker: 7 MEDIUM + 5 LOW in this file | [#46](https://github.com/ronnyf/apple-bce-drv/issues/46) | created |

#### audio/pcm.c / audio/pcm.h

| ID | Sev | File:line | Title | Issue | Status |
|----|-----|-----------|-------|-------|--------|
| PCM-H01 | H | pcm.c:163–175 | H5: `kmalloc`'d back-buffer never freed; unchecked; `GFP_KERNEL` under trigger | [#23](https://github.com/ronnyf/apple-bce-drv/issues/23) | created |
| PCM-H02 | H | pcm.c:113 | H6: NULL deref on `alsa_hw_desc` | [#30](https://github.com/ronnyf/apple-bce-drv/issues/30) | created |
| PCM-H03 | H | pcm.c:101–108 | `aaudio_pcm_stream` OOB on `substream->number` | [#38](https://github.com/ronnyf/apple-bce-drv/issues/38) | created |
| PCM-H04 | H | pcm.c:298–307 | `aaudio_handle_timestamp` derefs `sdev->pcm` without NULL check (IRQ context) | [#55](https://github.com/ronnyf/apple-bce-drv/issues/55) | created |
| PCM-H05 | H | pcm.c:273 vs 287 | `nonatomic = 1` PCM but `snd_pcm_stream_lock_irqsave` in timestamp handler | [#58](https://github.com/ronnyf/apple-bce-drv/issues/58) | created |
| PCM-H06 | H | pcm.c:304 | `u64 dev_timestamp` aliased to `ktime_t` without domain conversion | [#62](https://github.com/ronnyf/apple-bce-drv/issues/62) | created |
| PCM-H07 | H | pcm.c:118–122 | `aaudio_pcm_close` empty — back-buffer leak + no `stop_io` | [#66](https://github.com/ronnyf/apple-bce-drv/issues/66) | created |
| PCM-H08 | H | pcm.c:143–147 | `aaudio_pcm_hw_free` empty — reconfig path risks aliasing | [#71](https://github.com/ronnyf/apple-bce-drv/issues/71) | created |
| PCM-H09 | H | pcm.c:162 | Userspace-controlled `appl_ptr` → `kmalloc(huge)` local DoS / heap overflow | [#76](https://github.com/ronnyf/apple-bce-drv/issues/76) | created |
| PCM-H10 | H | pcm.c:247 | `snd_pcm_lib_mmap_iomem` exposes BAR with device-controlled size | [#80](https://github.com/ronnyf/apple-bce-drv/issues/80) | created |
| PCM-M-track | M/L | pcm.c | Tracker: 10 MEDIUM + 7 LOW in this file | [#89](https://github.com/ronnyf/apple-bce-drv/issues/89) | created |

### Skipped (REFUTED / DUPLICATE)

| ID | File:line | Reason |
|----|-----------|--------|
| — | apple_bce.c:296–306 | REFUTED: firmware explicitly released buffer on FAILURE branch |
| — | vhci/queue.c:218 vs 231 | REFUTED: `c->result` is NULL at line 218 entry — no stack pointer stored |
| — | transfer.c:339–348 / 426–432 | REFUTED (validator): control-URB accounting decrement/increment are symmetric in the cited trace |
| — | vhci/queue.h:134 (rmb pairing) | DUPLICATE of [NEW-R2] queue.c:67 vs queue.h:136 |
| — | pcm.c:218–220,234 signed division | DUPLICATE of [M7] |
| — | pcm.c:113 (OOB + NULL combined) | DUPLICATE of [H6] + [NEW] pcm.c:101–108 |
| — | mailbox.h:29 (1ULL<<58 wrap) | DUPLICATE of [NEW-R2] mailbox.h:29 truncation |
| — | mailbox.c:85 / mailbox.h:43 lockdep consequence | DUPLICATE of [NEW-R2] `struct spinlock` typedef |

---

## apple_bce.c / apple_bce.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| H2  | confirmed | Return of `bce_vhci_create` ignored; on failure `vhci->hcd` stays NULL and `bce_vhci_destroy` later does `usb_remove_hcd(NULL)` plus `device_destroy` on a never-created `vdev`. |
| H11 | **partial** | `fail:` does call `pci_disable_device(dev)` (line 133), but it also unconditionally calls `pci_release_regions(dev)` (line 132). When the goto is taken from line 31 (request_regions itself failed), regions were never reserved → kernel WARN. |
| M1  | confirmed (worse than reported) | `PTR_ERR(bce_class)` (line 52) — `bce_class` is a *valid* pointer, so `PTR_ERR` returns it cast to long. The `if (!status) status = -EINVAL;` fallback only triggers when that long is 0 — impossible for any kernel pointer. Probe actually returns a bogus large positive value, which the PCI core treats as success on some kernel versions. |
| L8  | confirmed | `global_bce` set at line 102 *before* `bce_vhci_create` runs at 104; never cleared in remove. |

### CRITICAL

- **[NEW] apple_bce.c:285–301** — Double-free of `dma_ptr` after 5 SAVE_STATE failures. On the FAILURE branch `dma_free_coherent` runs and `continue` is taken without setting `dma_ptr = NULL;`. After 5 attempts the loop exits with `dma_ptr` still pointing at the just-freed buffer; the post-loop `if (dma_ptr) dma_free_coherent(...)` frees it a second time. Triggered any time firmware rejects 5 buffer sizes during S3.  
  **Fix:** `dma_ptr = NULL;` after the inner `dma_free_coherent`.  
  **[RE-CLASSED: CRITICAL→HIGH]** — validator narrows the trigger: FAILURE branch frees+continues, post-loop `dma_ptr` is stale only if the 5th attempt was the freeing one. Effectively a single-free-of-stale, not a true double-free.

- **[NEW] apple_bce.c:82–89** — `pci_get_slot(dev->bus, PCI_DEVFN(slot, 0))` can return NULL (function 0 hidden, hot-removed, under rescan). Lines 84 (`pci_enable_device_mem`) and 89 (`pci_set_master`) then dereference NULL.  
  **Fix:** `if (!bce->pci0) { status = -ENODEV; goto fail_interrupt; }` immediately after the call.

### HIGH

- **[H2] apple_bce.c:104** — `bce_vhci_create(bce, &bce->vhci);` return value ignored.

- **[NEW] apple_bce.c:260** — `global_bce` not cleared in `apple_bce_remove`. After `kfree(bce)` it points to freed memory; audio (`audio.c:47`) reads it from probe paths → use-after-free / kernel panic.  
  **Fix:** `global_bce = NULL;` before `kfree(bce);`.

- **[NEW] apple_bce.c:50–54, 120** — On `device_create` failure, `bce->dev` holds an `ERR_PTR`. The fail-block guard `if (bce && bce->dev)` evaluates true (ERR_PTR is non-NULL), so `device_destroy` runs against a never-created node → WARN/BUG in device core.  
  **Fix:** `bce->dev = NULL;` before `goto fail;`, or `!IS_ERR_OR_NULL(bce->dev)`.

- **[NEW] apple_bce.c:342–353** — `apple_bce_suspend` does not call `pci_save_state` / `pci_set_power_state(D3hot)`; resume has no `pci_restore_state`. BAR contents and MSI configuration may be lost on real S3.  
  **Fix:** `pci_save_state` before `bce_save_state_and_sleep`; `pci_restore_state` at the start of resume.

- **[NEW] apple_bce.c:72 vs 97 / 196–201** — DMA IRQ registered before `bce_create_command_queues`. `bce->queues[0]/[1]` written without `queues_lock` (lines 151–152); concurrent IRQ on another CPU can observe a half-published `cmd_cq`.  
  **Fix:** assign queues under `queues_lock` (or `smp_store_release`); register the IRQ after queues are constructed.

- **[NEW-R2] apple_bce.c:7, 396, 50** — `alloc_chrdev_region(&bce_chrdev, 0, 1, ...)` reserves exactly one minor; `device_create` is then called for every probed device with the same `devt` and same name. A second BCE device (or the same device re-probed before remove) collides on (major,minor) → `device_create` returns `ERR_PTR`. Combined with NEW above (ERR_PTR fail-block guard), causes WARN/BUG.  
  **Fix:** allocate per-instance minor via `ida`; synthesize unique names (`apple-bce%d`).

- **[NEW-R2] apple_bce.c:34–38** — `pci_alloc_irq_vectors(dev, 1, 8, PCI_IRQ_MSI)` accepts 5..8, but only vectors 0 and 4 are used. If firmware returns 6 or 7 vectors, the extras are unmasked but unhandled → spurious-IRQ disabling. Worse, `PCI_IRQ_MSI` excludes MSI-X; on platforms where T2 advertises only MSI-X, allocation fails outright with no fallback.  
  **Fix:** request `min=max=5` (or exact count needed); pass `PCI_IRQ_MSI | PCI_IRQ_MSIX`.  
  **[RE-CLASSED: HIGH→MEDIUM]** — MSI-X-only scenario speculative for a fixed PCI device ID; extras-unhandled is soft.

- **[NEW-R3] apple_bce.c:154–164** — `bce_create_command_queues` leaks the `cfg` buffer (`kzalloc` at line 154) when `bce_register_command_queue` fails at line 160 or 163 — the `err:` path only frees `cmd_cq`/`cmd_cmdq`. Triggers any time firmware rejects CQ or SQ registration during probe.  
  **Fix:** `kfree(cfg);` before `goto err;`, and again at the successful-return path.  
  **[RE-CLASSED: HIGH→MEDIUM]** — probe-path bounded (≤ 64 bytes), not growth-unbounded.

- **[NEW-R3] apple_bce.c:177–183 vs 169–174** — Asymmetric cleanup in `bce_free_command_queues`: frees `cmd_cq`/`cmd_cmdq` but only NULLs `cmd_cq` and `queues[0]`. `bce->cmd_cmdq` is left dangling; `bce->queues[1]` (which equals `cmd_cmdq->sq` from line 152) still points at memory freed inside `bce_free_cmdq`. Combined with the late-IRQ window, DMA handler walking `queues[1]` after free-time → UAF.  
  **Fix:** NULL both `cmd_cmdq` and `queues[1]` on free.

### MEDIUM

- **[M1] apple_bce.c:52** — `PTR_ERR(bce_class)` should be `PTR_ERR(bce->dev)`.

- **[H11 → M] apple_bce.c:132** — `pci_release_regions(dev)` runs in `fail:` even when `pci_request_regions` failed.

- **[NEW] apple_bce.c:260** — `ida_destroy(&bce->queue_ida)` missing in `apple_bce_remove`.

- **[NEW] apple_bce.c:355–369** — On `bce_restore_state_and_wake` failure, resume returns without `pci_clear_master`. Both functions remain bus master while firmware is unresumed.

- **[NEW] apple_bce.c:412–428** — `apple_bce_module_init` `fail_drv:` calls `pci_unregister_driver` for a driver that just failed to register; `bce_vhci_module_exit()` never invoked on this unwind.

- **[NEW] apple_bce.c:47, 128** — `pci_set_drvdata(dev, bce)` runs before failure-prone init; on failure path, `pci_set_drvdata(dev, NULL)` is missing.

- **[NEW] apple_bce.h:30** — `is_being_removed` is a plain `bool` written without barrier and read without `READ_ONCE`.

- **[NEW-R2] apple_bce.c:75–78** — `dma_set_mask_and_coherent(DMA_BIT_MASK(37))` is only set on the BCE function; if any code path DMAs through `bce->pci0`, it inherits the default 32-bit mask.  
  **Fix:** either document that pci0 is never used for DMA, or set the mask there too.  
  **[RE-CLASSED: MEDIUM→LOW]** — validator confirms pci0 is only a bus-master proxy in this driver; no DMA path through it.

- **[NEW-R2] apple_bce.c:296–306** — `bce_save_state_and_sleep` `else` branch sets `status = -EINVAL; break;` — but `dma_ptr` is non-NULL and points to a buffer that was *registered* with firmware via the just-completed mailbox round-trip. Post-loop `dma_free_coherent` releases memory that firmware may still own.  
  **Fix:** send an explicit "abort save-state" mailbox before freeing.  
  **[REFUTED]** — validator re-read the firmware contract: on `SAVE_STATE_AND_SLEEP_FAILURE` firmware explicitly rejected the buffer ("give me bigger"), so firmware is NOT holding it. The "else" branch is "invalid device response" — status is unknowable, but there is no evidence firmware retained the buffer. The cited "firmware may still own" claim is unsupported.

- **[NEW-R2] apple_bce.c:393–428** — `aaudio_module_init()` called without checking return; module-init reports success even if audio is dead. Module unload still calls `aaudio_module_exit` on uninitialized state.  
  **Fix:** capture and unwind on failure.

- **[NEW-R2] apple_bce.c:185–201** — IRQ handlers `bce_handle_mb_irq` / `bce_handle_dma_irq` deref `pci_get_drvdata(dev)` without NULL check. Once the recommended `pci_set_drvdata(dev, NULL)` lands in remove, late MSIs delivered after `pci_free_irq` returns crash on NULL.  
  **Fix:** `if (!bce) return IRQ_NONE;` at the top of both handlers.

- **[NEW-R3] apple_bce.c:151–152** — `bce->queues[0]/[1]` published **before** firmware registration succeeds. On registration failure the `err:` path frees the queues but never NULLs `queues[0]/[1]`; probe then bails through `fail_ts:` without calling `bce_free_command_queues` — `bce` is kfreed with stale pointers. Not exploitable on current code paths but a trap for future cleanup hooks.  
  **Fix:** publish `queues[]` only after `bce_register_command_queue` succeeds; NULL on failure.

- **[NEW-R3] apple_bce.c:344–353, 357–368** — `apple_bce_suspend`/`resume` don't NULL-check `pci_get_drvdata`. If PM core invokes them on a device whose probe failed after `pci_set_drvdata(dev, bce)` but before driver-data was cleared, `bce_timestamp_stop(&bce->timestamp)` dereferences freed memory. Distinct from the suspend/remove serialization gap — this is the suspend-after-failed-probe path.  
  **Fix:** check for non-NULL drvdata at entry.

### LOW

- **[L8] apple_bce.c:10, 102** — singleton `global_bce`.

- **[NEW-R2] apple_bce.c:269** — `max(PAGE_SIZE, 4096UL)` is dead code since `PAGE_SIZE >= 4096` on every supported arch.

- **[NEW-R2] apple_bce.c:382–390** — `pci_driver` lacks `.shutdown` and `.err_handler`. No shutdown means kexec/reboot leaves T2 mid-transaction; no AER error handling.  
  **Fix:** add `.shutdown = apple_bce_remove` (or quieter variant) and at minimum a `.error_detected` callback.

- **[NEW-R3] apple_bce.h:25** — `struct spinlock queues_lock` should be `spinlock_t`. Both compile (spinlock_t is a typedef) but `struct spinlock` exposes the raw struct and breaks `PREEMPT_RT`'s lockdep-friendly typedef indirection. Same pattern as other `struct spinlock` usages elsewhere.

- **[NEW-R4] apple_bce.c:396–397, 424–425** — `apple_bce_module_init` inverted error-label semantics: when `alloc_chrdev_region` fails at line 396, control jumps to `fail_chrdev:` which then calls `unregister_chrdev_region(bce_chrdev, 1)` on a region that was never allocated (`bce_chrdev` is an uninitialized static `dev_t`, effectively 0). Kernel WARNs from `__unregister_chrdev_region` for an unregistered major. Symmetric issue at `fail_class:` when `class_create` fails — `class_destroy(bce_class)` runs on an `ERR_PTR`. Distinct from the `fail_drv` unwind bug already documented.  
  **Fix:** each goto target must skip the step that failed, or guard with `IS_ERR_OR_NULL`.

---

## mailbox.c / mailbox.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| C2 | confirmed | `mb_status` flips to 2 after waiter's reset to 0; subsequent `cmpxchg(0, 1)` fails forever. |
| M3 | confirmed | Loop overwrites `mb_result`; only last reply survives. `complete()` called once. |

### CRITICAL

- **[C2] mailbox.c:35–46** — Mailbox permanently stuck after a single timeout. Suspend/resume most likely trigger.  
  **Fix:** acquire IRQ-side spinlock before status check, or detect/reset `mb_status == 2` at top of `bce_mailbox_send`.

### HIGH

- **[NEW] mailbox.c:36–44** — Missing memory barrier between IRQ store of `mb_result`/`mb_status` and waiter load. On the timeout-recheck path, no `smp_rmb()` before reading `mb_result`.  
  **Fix:** `smp_load_acquire`/`smp_store_release` pair.

- **[NEW] mailbox.c:41, 64** — 64-bit `mb_result` torn read on 32-bit kernels.  
  **Fix:** spinlock around both, or two-half `WRITE_ONCE`/`READ_ONCE`.  
  **[RE-CLASSED: HIGH→LOW]** — driver never runs on 32-bit kernels (x86_64 + arm64 only); purely theoretical.

- **[NEW-R2] mailbox.c:23–26** — `bce_mailbox_send` is unsafe in atomic context (calls `wait_for_completion_timeout`) but unannotated. Future callers from notifier chains, panic notifiers, or PCI error recovery → scheduling-while-atomic.  
  **Fix:** `might_sleep();` at entry; document in `mailbox.h`.

- **[NEW-R2] mailbox.h:29** — `BCE_MB_MSG(type, value)` shifts `type` left by 58 with no mask; if a future enum reaches > 0x3F, it bleeds into the value field. `value` is masked but truncation is silent — a 60-bit physical address loses its top 2 bits.  
  **Fix:** `BUILD_BUG_ON((type) > 0x3F)` and `WARN_ON_ONCE((value) & ~0x3FFFFFFFFFFFFFFLL)`.

- **[NEW-R3] mailbox.c:19–46** — Even after fixing C2 (the cmpxchg-stuck path), the single-slot `mb_result` has **no sender-to-reply correlation**. A stale waiter that returned `-ETIMEDOUT` releases `mb_status` to 0; the next sender starts a new transaction; the IRQ-side `complete()` could wake the new sender with the **previous** message's late reply. `complete()` is single-waker (correct if only one waiter is ever queued), but the payload mismatch means the new sender reads the old reply.  
  **Fix:** tag each send with a sequence number; check the sequence on receive.

- **[NEW-R3] mailbox.h:16–27, mailbox.c:69–77** — `BCE_MB_SAVE_STATE_AND_SLEEP_FAILURE` (0x19) and `_COMPLETE` (0x1A) are marked "from-device" but `bce_mailbox_handle_interrupt` doesn't dispatch by type — it just stores `mb_result` and signals the completion. An unsolicited 0x1A arriving while no `bce_mailbox_send` is pending is silently consumed and leaves a stale completion/result that the next sender may pick up immediately.  
  **Fix:** validate `BCE_MB_TYPE(result)` against expected responses before signaling.

### MEDIUM

- **[M3] mailbox.c:54–66** — Only-last-reply.

- **[NEW] mailbox.c:134–154** — `bc_send_timestamp` does `local_irq_save` then `spin_lock` (non-IRQ variant) — inverted; lockdep can't track as IRQ-safe.

- **[NEW] mailbox.c:117–132** — Timer-restart race in `bce_timestamp_stop` if `_start` is called concurrently.

- **[NEW] mailbox.c:13–17** — `bce_mailbox_init` doesn't initialize `mb_status` or `mb_result`.

- **[NEW-R2] mailbox.c:114 vs 11** — 150 ms timestamp timer fires `bc_send_timestamp` (MMIO writes) on the same MSI line servicing mailbox replies. Under heavy USB/audio IRQ load, mailbox completion IRQs can be delayed ≥50 ms (close to the 200 ms budget) → spurious `-ETIMEDOUT` → C2.  
  **Fix:** widen `BCE_MBOX_TIMEOUT_MS` to ≥ 1 s; back off the timestamp tick.  
  **[RE-CLASSED: MEDIUM→LOW]** — validator: mailbox and DMA/timestamp are on distinct MSI vectors (0 and 4 per apple_bce.c:70/72); shared-IRQ claim unsupported.

- **[NEW-R2] mailbox.c:30–33** — Four `iowrite32` to `REG_MBOX_OUT_BASE+0..3` are not bracketed by `local_irq_save`/`preempt_disable`. Long preempt window between writes 0 and 1 could cause the device to consume `(garbage_hi << 32) | low` if firmware latches on the high write.  
  **Fix:** wrap the four writes in `preempt_disable`/`preempt_enable`.

- **[NEW-R3] mailbox.c:11 vs apple_bce.c:209** — 200 ms covers the *first* version handshake during probe. On cold boot the T2 may not be ready yet; the first `bce_mailbox_send` (set FW protocol version) is gated by the same 200 ms, so slow boot → probe failure → driver never loads. Distinct from the "too short for SAVE_STATE_AND_SLEEP" note, which only covers PM.  
  **Fix:** longer first-handshake timeout (≥1 s) plus retry.

- **[NEW-R3] mailbox.h:29** — Value exactly equal to `1ULL << 58` wraps to 0 under the mask (`value & 0x3FFFFFFFFFFFFFFLL`). Distinct from "silent truncation" in that a specific bit-pattern clears the encoded payload. Compile-time or runtime guard needed for callers with known ranges.

### LOW

- **[NEW] mailbox.c:11** — `BCE_MBOX_TIMEOUT_MS = 200` likely too short for `SAVE_STATE_AND_SLEEP`.

- **[NEW] mailbox.c:61–62** — Two `ioread32` results (regb+2, regb+3) read but unused; likely intentional ack-reads.

- **[NEW] mailbox.c:69–77** — `-ENODATA` from spurious IRQ silently dropped.

- **[NEW-R2] mailbox.c:6–9, 103–108, 130–131** — Magic register offsets (`0x820`, `0x108`, `0x810`, `0xC000`) and timestamp opcodes (`-4`, `-1`, `-3`, `-2`) undocumented.

- **[NEW-R2] mailbox.h:43** — `struct spinlock stop_sl` should be `spinlock_t` (canonical Linux idiom; carries lockdep instrumentation properly under `CONFIG_PREEMPT_RT`).

- **[NEW-R3] mailbox.c:79, 95, 134** — `bce_timestamp.timer` is a plain `timer_list` (not `TIMER_DEFERRABLE | TIMER_PINNED`). On `nohz_full`/RT systems the timer can migrate CPUs between fires; the per-CPU `local_irq_save`/`_restore` at lines 143/154 then provides no atomicity for the 4-MMIO-write sequence on the new CPU against that CPU's MSI handler.  
  **Fix:** document the migration assumption or use `TIMER_PINNED`.

- **[NEW-R3] mailbox.c:144–148** — Undocumented read-before-write handshake: `ioread32(regb + 2); mb(); ... iowrite32(bt, regb + 2)`. Mirrors the discarded read at line 92 in `_init`. Looks like a device-mandated arm/clear; no comment explains it.

- **[NEW-R3] mailbox.c:85 / mailbox.h:43** — Concrete consequence of `struct spinlock` vs `spinlock_t`: `spin_lock_init(&ts->stop_sl)` bypasses the macro that hooks lockdep keys. The stop_sl/timer ordering inversion at lines 143–154 will not be caught by lockdep even with `CONFIG_PROVE_LOCKING=y`.

---

## queue.c / queue.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| H1  | confirmed | All four sub-issues reproduce. |
| M2  | confirmed | `bce_destroy_sq` logs `"CQ unregister failed"`. |
| M10 | confirmed | Pre-`mb()` read of `e->flags`. |
| H12 | confirmed | `kzalloc(... * el_count, GFP_KERNEL)` → `kcalloc`. |

### HIGH

- **[H1] queue.c:7, 100, 113, 193, 203, 319, 348** — Multiple unchecked `kzalloc`s; misordered checks; IDA leaks.

- **[NEW] queue.c:49** — `bce_handle_cq_completion` reads `dev->queues[e->qid]` without `queues_lock`. UAF possible against `bce_destroy_sq`.

- **[NEW] queue.c:241–256** — `bce_cmd_start` is `__always_inline`, takes `cmdq->lck`, returns *with the lock held*.  
  **Fix:** `__acquires`/`__releases` annotations or refactor.

- **[H12] queue.c:113** — Use `kcalloc`.

- **[NEW-R2] queue.c:55–57** — Completion-index mismatch poisons CQ permanently. Caller at queue.c:86 does `e->flags = 0` and advances `cq->index` regardless, but `target_sq->completion_tail` is never advanced — subsequent valid completions for that SQ also mismatch. SQ becomes permanently broken; `available_commands` drains to zero; all reservations fail with `-EAGAIN`.  
  **Fix:** treat mismatch as fatal for that SQ (mark dead, signal all waiters with error), or resync `completion_tail = e->completion_index` defensively.

- **[NEW-R2] queue.c:61** — `dev->int_sq_list[ce]` array is `BCE_MAX_QUEUE_COUNT` (256) entries. Cap depends on `has_pending_completions` flag being honest; if corrupted (concurrent reset, freed-and-realloced SQ), `ce` can exceed 256 and write OOB into adjacent fields of `apple_bce_device`.  
  **Fix:** `if (WARN_ON(ce >= BCE_MAX_QUEUE_COUNT)) break;`.  
  **[RE-CLASSED: HIGH→MEDIUM]** — requires separate corruption to trigger; in-loop invariant holds without it.

- **[NEW-R2] queue.c:67 vs queue.h:136** — `wmb()`/`rmb()` insufficient. Producer stores `completion_data[idx]`, then `wmb()`, then `completion_tail`. Consumer's `rmb()` runs *before* reading `completion_tail`, ordering nothing useful relative to that load. Correct pattern is `smp_load_acquire` paired with `smp_store_release` on `completion_tail`, or `rmb()` *after* the tail read and *before* the data read.  
  **Fix:** `smp_load_acquire`/`smp_store_release` on `completion_tail`; drop standalone `rmb()`/`wmb()`.

- **[NEW-R3] queue.c:280–281** — `bce_cmd_register_queue` name truncation loses NUL terminator. `cmd->name_len = (u16) min(strlen(name), sizeof(cmd->name))` then `memcpy(cmd->name, name, cmd->name_len)`; `cmd->name` is 32 bytes, so `strlen(name) >= 32` fills the buffer with no terminator. Works if firmware honors `name_len` as a length; silent truncation + undefined behavior if firmware treats it as a C string.  
  **Fix:** cap at `sizeof(cmd->name) - 1`, or document the firmware contract.  
  **[RE-CLASSED: HIGH→MEDIUM]** — no kernel memory-safety impact; firmware-side behavior only.

### MEDIUM

- **[M2] queue.c:402–415** — Misleading log message.

- **[M10] queue.c:71–80** — Pre-`mb()` read.

- **[NEW] queue.c:142–155** — `bce_reserve_submission` race; multiple racing timeouts can drift the counter.

- **[NEW] queue.c:162–167** — `bce_next_submission` advances `tail` before slot is filled.

- **[NEW] queue.c:387–414** — Destroy window between firmware unregister and `queues[qid] = NULL` plus IDA reuse hazard.

- **[NEW-R2] queue.c:326 vs 361** — `ida_alloc_range` upper bound is **inclusive**, `ida_simple_get` is **exclusive**. The 6.18+ branch passes `BCE_QUEUE_USER_MAX - 1`, narrowing usable IDs by 2 vs pre-6.18 (loses both 254 and 255). Asymmetric capacity between kernel versions.  
  **Fix:** `ida_alloc_range(..., BCE_QUEUE_USER_MAX, ...)`. Same at line 363.

- **[NEW-R2] queue.h:14–17, queue.c:50, 54** — `bce_queue`, `bce_queue_cq`, `bce_queue_sq` all start with `int qid; int type;`. Cast at queue.c:54 is strict-aliasing-safe only because all three are POD with identical leading layout — but the compiler is not told they form a tagged hierarchy; LTO + TBAA may miscompile.  
  **Fix:** use a union, or store the discriminator separately.

- **[NEW-R3] queue.c:248** — Cascading 5-minute hang. `bce_cmd_start` waits up to 5 minutes per submission slot. If the mailbox-stall path (C2) prevents the cmd CQ from draining, every cmdq slot stays occupied and every subsequent `bce_cmd_register_queue`/`bce_create_cq`/`bce_create_sq` blocks the full 5 minutes. With ~16 queues registered at probe (audio + VHCI), module load can hang ~80 minutes before failing.  
  **Fix:** propagate a shorter shared deadline; fail fast once one cmdq command times out.

- **[NEW-R3] queue.c:90, 172** — `iowrite32(cq->index, (u32 *) ((u8 *) dev->reg_mem_dma + REG_DOORBELL_BASE) + cq->qid)` strips `__iomem` via the `(u8 *)` cast, then re-uses the result as MMIO. Sparse will warn ("cast removes address space"). Same pattern at queue.c:172.  
  **Fix:** keep the `__iomem` qualifier: `((u32 __iomem *)(dev->reg_mem_dma + REG_DOORBELL_BASE)) + cq->qid`.

### LOW

- **[NEW] queue.c:5, queue.h:7** — Magic numbers undocumented.

- **[NEW] queue.h:131** — `bce_cq_element` no bounds check on `i`.

- **[NEW] queue.h:134** — `bce_next_completion` rmb pairing undocumented.

- **[NEW] queue.c:348–385** — `el_count` not validated.

- **[NEW-R2] queue.c:14, 36, 109, 138** — DMA buffer size not a multiple of `SMP_CACHE_BYTES`; firmware's alignment expectations undocumented.  
  **Fix:** `WARN_ON` or document.

---

## queue_dma.c / queue_dma.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| C6 | confirmed | All three sub-issues real. |

### CRITICAL

- **[C6] queue_dma.c:88–93, 126, 141, 144** — Multiple unchecked allocations.

- **[NEW] queue_dma.c:153–156** — **`el++` is missing inside the loop.** Every successive sg overwrites `el[0]`. Device-visible segment list contains only the LAST sg per page. **Fundamental data-corruption bug** on every multi-segment URB.  
  **Fix:** `el++;` after line 154.

- **[NEW] queue_dma.c:180–190** — `bce_unmap_segement_list` never calls `free_page((unsigned long) list->page_start)`. Every multi-segment URB leaks at least one page.  
  **Fix:** add `free_page(...)` (and refactor to track per-page pointers for coalesced runs).

- **[NEW] queue_dma.c:192–220** — `bce_set_submission_buf` writes `element->addr = offset` where the device expects a DMA address. Also overwrites `element->length = sgl->dma_length` (length of just the first sg), ignoring the function's `length` parameter.  
  **Fix:** verify on-wire protocol; at minimum, `element->length = length;`.

### HIGH

- **[NEW] queue_dma.c:162** — `dma_map_single` on `__get_free_page` buffer with hard-coded `DMA_TO_DEVICE`; missing `dma_sync_single_for_device`.  
  **Fix:** switch to `dma_alloc_coherent`.

- **[NEW] queue_dma.c:21** — `cnt != nents` check rejects valid IOMMU-coalesced mappings.  
  **Fix:** accept `cnt > 0` and use `cnt`.

- **[NEW] queue_dma.c:77–104** — `vmalloc_to_page` assumes vmalloc origin; `pages[]` allocation unchecked.

- **[NEW] queue_dma.c:58–61** — `sg_alloc_table` failure path calls `sg_free_table` on a not-initialized table.

- **[NEW] queue_dma.c:70–74** — `bce_unmap_dma_buffer` always invokes `bce_unmap_segement_list`.

- **[NEW] queue_dma.c:127–130** — Page-coalescing math anchored on stale base.

- **[NEW-R2] queue_dma.h:8–18** — Device-visible structs lack `__packed` and explicit endianness. Future field additions silently insert padding firmware can't interpret. Wire fields are bare `u64` not `__le64`; CPU-order writes only work because driver runs on LE.  
  **Fix:** `__attribute__((packed))` on both descriptor structs; convert all device-visible fields to `__le*`.

- **[NEW-R2] queue_dma.c:106–108** — `BCE_ELEMENTS_PER_PAGE` derived from `PAGE_SIZE` produces different layouts on x86_64 (4 KiB) vs ARM64 16 KiB pages (the only two T2 targets!) — 254 vs 1022 elements per "page". `next_segl_length = page_count * PAGE_SIZE` reported to firmware also varies. If firmware was sized for 4 KiB only, the 16 KiB build silently mismatches.  
  **Fix:** parameterize on a fixed wire-side page size (4 KiB) regardless of host PAGE_SIZE.

- **[NEW-R2] queue_dma.c:123** — `for_each_sg(pages, sg, pagen, i)` iterates pre-coalesce `nents` while `sg->dma_address`/`sg->length` reflect post-coalesce mapping. After IOMMU coalescing, only the first `cnt` entries have valid `sg_dma_*` data; iterating `pagen` reads zeros/garbage from the unused tail. Compounds the existing `cnt != nents` finding.  
  **Fix:** pass `cnt` from `bce_map_dma_buffer`; iterate on `cnt`; use `sg_dma_address`/`sg_dma_len` accessors.

### MEDIUM

- **[NEW] queue_dma.c:158–172** — DMA-mapping-error path frees in-progress out_root.

- **[NEW] queue_dma.c:84** — `((size_t)data + len - 1)` underflows when `len == 0`.

- **[NEW-R2] queue_dma.c:92** — `int i` vs `size_t page_count`. For `len` close to `SIZE_MAX`, `page_count > INT_MAX`, loop is UB; `pages = vmalloc(page_count * sizeof(struct page *))` may itself overflow (no `array_size` / `kvmalloc_array`).  
  **Fix:** `size_t i`; `kvmalloc_array`.

- **[NEW-R2] queue_dma.c:38–50, 52–68 / queue_dma.h:34** — sg_table ownership leak on success path. `bce_map_dma_buffer_vm/_km` allocate the table locally; `bce_unmap_dma_buffer` calls `dma_unmap_sg` but **never `sg_free_table(&buf->scatterlist)`**. Internal page array leaked on every successful map/unmap cycle.  
  **Fix:** `sg_free_table(&buf->scatterlist)` in `bce_unmap_dma_buffer`.

- **[NEW-R3] queue_dma.c:127** — `pptr` overflow check missing. `ptr == pptr + PAGE_SIZE` can wrap on the rare last-page-of-address-space case, spuriously "coalescing" two non-adjacent pages → silent data corruption in the segment list.  
  **Fix:** `ptr > pptr && ptr - pptr == PAGE_SIZE`.

- **[NEW-R3] queue_dma.c:208** — Off-by-one in offset walk. `if (offset <= seg_header->data_size) break;` accepts `offset == data_size`, one past the last valid byte; `element->addr = offset` then points just past the segment's data.  
  **Fix:** `offset < data_size`.

- **[NEW-R3] queue_dma.c:216** — `length` parameter of `bce_set_submission_buf` completely unused in the multi-segment branch — `element->length = buf->scatterlist.sgl->dma_length` overwrites the caller's request with the first sg's dma_length. Compounds the existing CRITICAL `addr = offset` finding: the entire submission descriptor for multi-segment buffers is essentially garbage.

### LOW

- **[NEW] queue_dma.c:9, 180** — Symbol typo `segement`.

- **[NEW-R2] queue_dma.c:58–60** — `_km` variant has same `sg_alloc_table` failure leak as `_vm` (already noted for `_vm`).

- **[NEW-R3] queue_dma.c:120, 122** — `header = &theader` and `el = el_end = NULL` are dead writes; first iteration hits `el >= el_end` (NULL >= NULL) and immediately overwrites them. The local `theader` exists only to silence a compiler warning.

- **[NEW-R3] queue_dma.c:124** — `el >= el_end` with both initially NULL is UB per C11 6.5.8/5 (relational comparison defined only within the same object). Works on GCC/Linux in practice but not standards-conformant.  
  **Fix:** `if (!el || el >= el_end)`.

---

## vhci/vhci.c / vhci/vhci.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| C5  | confirmed | NULL deref on next two lines after kzalloc. |
| H3  | confirmed | `bce_vhci_command_queue_destroy` invoked on never-initialized struct. |
| H10 | confirmed | `dev` leaked on device_create failure. |
| L1  | confirmed | `pr_info` in hot paths. |
| L2  | confirmed | `dump_stack()` on every unhandled hub control. |
| L7  | confirmed | Hardcoded `16`/`32`. |
| M8  | confirmed | `timeout_ms` ignored. |

### CRITICAL

- **[C5] vhci.c:248** — Unchecked `kzalloc` for `bce_vhci_device`.

- **[NEW] vhci.c:73–79** — `bce_vhci_destroy` calls `usb_remove_hcd(vhci->hcd)` but **never `usb_put_hcd`**. Also `vhci->tq_state_wq` never destroyed. Every module unload leaks an `usb_hcd` and a workqueue.  
  **Fix:** `usb_put_hcd(vhci->hcd);` and `destroy_workqueue(vhci->tq_state_wq);` in destroy.

- **[NEW] vhci.c:61–64** — `fail_hcd:` path leaks the hcd if `usb_create_hcd` succeeded but `usb_add_hcd` failed; `tq_state_wq` leaked on every failure.

- **[NEW] vhci.c:781–784** — `bce_vhci_module_init` `fail_class:` calls `class_destroy(bce_vhci_class)` even when `class_create` failed and returned `IS_ERR(...)` → kernel oops.

### HIGH

- **[H3] vhci.c:514, 524** — Failure path destroys uninitialized cq.

- **[H10] vhci.c:294–338** — `bce_vhci_reset_device` leaks `dev` on recreate failure.

- **[NEW] vhci.c:86–105** — `bce_vhci_start` leaves controller enabled if `cmd_controller_start` fails.

- **[NEW] vhci.c:137–230** — `bce_vhci_hub_control` `wIndex` not bounded; `BIT(wIndex)` UB when `wIndex >= 32`.

- **[NEW] vhci.c:232–258** — `bce_vhci_enable_device` doesn't validate `udev->portnum`.

- **[NEW] vhci.c:621–677** — `handle_firmware_events_w` peek logic advances `cidx` speculatively; on no-match, the second completion is consumed but ABORT status never re-checked.

- **[NEW] vhci.c:711–731** — `handle_usb_event` reads `q->vhci->devices[devid]` without locking → UAF vs `free_device`.

- **[NEW-R2] vhci.c:170** — `BIT(wIndex)` against `bce_vhci_port_mask` (u16 module parameter at line 12). For `wIndex >= 16`, `1UL << wIndex` AND a u16 always yields 0 → port silently disabled regardless of user setting.  
  **Fix:** range-check `wIndex < 16`; widen `bce_vhci_port_mask` to u32 if more ports are ever expected.

- **[NEW-R3] vhci.c:41** — `alloc_ordered_workqueue("bce-vhci-tq-state", 0)` uses flags=0 — no `WQ_MEM_RECLAIM`. This queue services `w_fw_events` on a path that USB probe/disconnect ultimately depend on. Under memory pressure it may stall waiting for an allocation that itself waits for USB (keyboard → user can't recover).  
  **Fix:** add `WQ_MEM_RECLAIM`.

- **[NEW-R3] vhci.c:340–343** — `bce_vhci_check_bandwidth` is a stub returning 0. USB core consults this for ISOC/INT bandwidth budgets; always-true means a configuration that the T2 hub can't actually carry is accepted; the failure surfaces as an opaque transfer error rather than `-ENOSPC` at config-set. Combined with get_frame_number=0 breaks audio-USB-class devices.  
  **Fix:** delete the callback (core treats absence as "no constraints") or implement a real check.

- **[NEW-R3] vhci.c:54** — `hcd->speed = HCD_USB2` with `HCD_USB2` in flags — hard-coded USB 2.0. Functionally fine for current T2 (Touch Bar, ambient-light sensor, camera are all USB 2.0) but forecloses USB 3 for any future T2-replacement silicon. Add a TODO.

### MEDIUM

- **[M8] vhci.c:262–264** — `timeout_ms` ignored.

- **[NEW] vhci.c:113–133** — `port_change_pending` byte-packing assumes little-endian + `port_count + 1 <= BITS_PER_LONG`.

- **[NEW] vhci.c:350–425** — `bus_suspend`/`bus_resume` partial failure not rolled back.

- **[NEW] vhci.c:684–708** — `pr_warn` for normal port-change spams dmesg.

- **[NEW] vhci.c:451–456 vs vhci.c:501** — Endpoint encoding inconsistency between `endpoint_index` mapping and the raw `bEndpointAddress & 0x8F` in destroy.

- **[NEW] vhci.c:270–292** — `free_device` clears state before async destroy; if destroy fails, slot reuse collides.

- **[NEW-R2] vhci.c:99–103** — `port_count` becomes 0 if firmware reports `port_mask == 0`; `bce_vhci_hub_status_data` then returns 1 byte of garbage; `GetHubDescriptor` advertises `bNbrPorts = 0`. `handle_system_event` line 691 silently rejects all real port-status events.  
  **Fix:** treat `port_mask == 0` as fatal start error; return `-ENODEV`.

- **[NEW-R2] vhci.c:451–456** — `bce_vhci_endpoint_index` collides ep0-OUT and the control endpoint at slot 0. A malformed device descriptor advertising a non-control OUT endpoint at address 0 will overwrite `vdev->tq[0]` (the live ep0 transfer queue).  
  **Fix:** in `add_endpoint`, reject `bEndpointAddress == 0` for non-ep0 callers.

- **[NEW-R2] vhci.c:524–525** — `bce_vhci_destroy_message_queues` destroys the cq layered on `msg_commands` *before* `msg_commands` itself. Success-path ordering not synchronized against in-flight `bce_vhci_handle_firmware_events_w`.

### LOW

- **[L1] vhci.c lines 237, 246, 276, 491, etc.** — `pr_info` in hot paths.

- **[L2] vhci.c:228** — `dump_stack()` on unhandled hub control.

- **[L7] vhci.c:281, 307, 358, 361, 412, 415** — Hardcoded `16`/`32`.

- **[NEW] vhci.c:735–762** — `hc_driver` table missing `.endpoint_disable`.

- **[NEW] vhci.h:14–41** — `hcd_spinlock` field exists but never used.

- **[NEW] vhci.c:443–449** — `endpoint_reset` doesn't wait for firmware ack.

- **[NEW] vhci.c:427–434** — `pr_debug("...%i:%x\n", q->dev_addr, ...)` runs before NULL check on `q`.

- **[NEW-R2] vhci.c:340–348** — `bce_vhci_get_frame_number` returns constant 0; breaks USB-audio clock recovery and isochronous URB scheduling (drivers may divide by inter-frame delta of 0).  
  **Fix:** at minimum return a monotonic counter (e.g. `ktime_get_boottime_ns() / 1000`).

- **[NEW-R2] vhci.c:768** — `alloc_chrdev_region` reserves single minor; `device_create` collides on second BCE device.

- **[NEW-R2] vhci.c:795–796** — `MODULE_PARM_DESC(vhci_port_mask, ...)` is opaque about bit semantics, 16-bit limit, and read-only timing.

- **[NEW-R3] vhci.c:567** — `unsigned long timeout = 1000;` in `bce_vhci_send_fw_event_response` — magic. 1000 jiffies is HZ-dependent (1 s @ 1000Hz, 10 s @ 100Hz).  
  **Fix:** `msecs_to_jiffies(1000)` named via `#define`.

- **[NEW-R3] vhci.c:50–52** — `vhci->hcd->self.uses_dma = 1;` compat block for pre-5.4 kernels is unannotated; next maintainer has to `git blame` to understand.  
  **Fix:** one-line comment naming `HCD_DMA` as the modern replacement.

---

## vhci/queue.c / vhci/queue.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| C3  | confirmed | `c->result` left dangling on cancel-reservation failure. |
| M9  | confirmed | Race on availability check vs `complete()`. |
| L10 | confirmed | Redundant NULL stores after destroy. |

### CRITICAL

- **[C3] vhci/queue.c:228–249** — `c->result` left pointing at caller's stack on cancel-reservation failure.

- **[NEW] vhci/queue.c:37–45** — `message_queue_destroy` may call `bce_destroy_sq(NULL)`; also frees DMA before SQ teardown → device may DMA-write into freed buffer.

### HIGH

- **[NEW] vhci/queue.c:47–58** — `message_queue_write` advances `q->sq->tail` and writes `q->data[sidx]` without lock; concurrent caller can ring the doorbell before another caller has populated its slot.

- **[NEW] vhci/queue.c:148–162** — `bce_vhci_event_queue_pause` does `reinit_completion` *after* a prior completer may have signaled; signal is lost; pause times out 5 s when queue is already empty.

- **[NEW-R2] vhci/queue.c:218 vs 231** — Second instance of the C3 root cause. `bce_reserve_submission` failure for the cancel at line 231 returns without clearing `c->result`. Another stack-corruption vector.  
  **Fix:** clear `c->result` under `completion_lock` before each error-return.  
  **[REFUTED]** — validator: at line 218 `bce_reserve_submission`, `c->result` is still NULL (it's set to `res` only at line 222, after the reservation succeeds). An early return from line 218 doesn't leak a stack pointer. Only the original C3 at line 231 is real.

### MEDIUM

- **[M9] vhci/queue.c:127–128** — Availability/`complete()` race.

- **[NEW] vhci/queue.c:182–195** — `command_queue_destroy` may write to caller's stale stack via `c->result`; memset before the mutex is acquired.

- **[NEW-R2] vhci/queue.c:218–219** — Primary `bce_reserve_submission` decrements `available_commands` but on subsequent early-exit (e.g. cancel-reservation failure) the slot is never submitted nor released. SQ counter drains by one per occurrence; eventually message queue refuses all reservations. Same accounting class as transfer.c's drain bug, in a different file.  
  **Fix:** add a release helper for un-submitted reservations and invoke on every pre-submit early return.

- **[NEW-R2] vhci/queue.c:246–247** — Race between cancel-completion wake at 238 and a primary completion arriving in the window before the read at 246. `c->result` was not re-armed; a third completion (late cancel reply) could overwrite `res` while execute reads it.  
  **Fix:** clear `c->result` under `completion_lock` immediately on any wakeup before further reads of `*res`.

- **[NEW-R2] vhci/queue.c:115–119** — `head` advances on aborted completions, but `event_queue_submit_pending` re-arms slots indexed by `tail`. Invariant relating head and tail across abort/replenish is never asserted; if drift occurs, replenish count diverges from real free slots.  
  **Fix:** `WARN_ON` to catch drift before `submit_pending`.

### LOW

- **[L10] vhci/queue.c:30, 33, 82** — Redundant NULL stores.

- **[NEW] vhci/queue.c:210–258** — `creq.cmd |= 0x4000` collides if any command ever uses bit 0x4000.

- **[NEW] vhci/queue.c:131–146** — Doorbell rung even on empty submit_pending.

- **[NEW-R2] vhci/queue.h:14 / vhci/queue.c:255** — `BCE_VHCI_SUCCESS = 1` mapped to return 0 at line 255, but every other enum value returned **as-is** at line 257. Callers using `if (ret < 0)` treat firmware errors (positive enums) as success.  
  **Fix:** translate the entire `bce_vhci_message_status` enum to `-EIO`/`-EPIPE`/`-EINVAL`/etc. at the execute boundary.

- **[NEW-R2] vhci/queue.c:131–146** — Init-time `submit_pending` partial-fill silently leaves event queue under-armed (count = 32, NULL timeout means non-blocking; partial failure logs but doesn't propagate).  
  **Fix:** during init, treat partial as fatal and return `-ENOMEM`.

- **[NEW-R2] vhci/queue.c:6** — `bce_vhci_message_queue_completion` callback is just a 3-line drain. Plumb NULL through `bce_create_sq` to mean "no per-completion work".

- **[NEW-R3] vhci/queue.c:113–126** — `event_queue_completion` increments `cnt` only for non-aborted completions, then re-arms with `cnt`. But `bce_notify_submission_complete(sq)` is invoked for *both* aborted and non-aborted paths, so `available_commands` reflects **all** drained slots. Re-arming with only `cnt` under-arms by the abort count → event queue depth slowly bleeds after each pause/flush cycle until permanently below `VHCI_EVENT_PENDING_COUNT`.  
  **Fix:** count all completions when re-arming, or re-arm `(el_count - 1) - available_commands`.

- **[NEW-R3] vhci/queue.c:228–249** — Cancel-vs-original race: no clearing of `c->result` between the first `wait_for_completion_timeout` returning 0 and the second wait. If the original arrives between 228 and 234, its reply fires `complete()` and writes `*res`; second wait returns immediately; then cancel reply arrives later and `deliver_completion` silently drops it. Concurrent read of `res->cmd` at line 246 against `deliver_completion` writing `*res` at line 203 is racy.  
  **Fix:** snapshot `*res` under `completion_lock` and clear `c->result` immediately on the first wakeup.

- **[NEW-R3] vhci/queue.c:152–153** — `bce_vhci_event_queue_pause` ignores the failure from `bce_cmd_flush_memory_queue`; control falls into the 5 s wait loop with no expectation of being satisfied.  
  **Fix:** propagate the flush failure; shorten timeout or skip the wait.

- **[NEW-R3] vhci/queue.c:8–35** — All three error paths return `-EINVAL` for what are actually OOM conditions.  
  **Fix:** `-ENOMEM`.

---

## vhci/transfer.c / vhci/transfer.h / vhci/command.h

### Confirmations

All 6 originally-flagged items confirmed (C4, H4, H9, M6, M13, M14).

### CRITICAL

- **[C4] transfer.c:17–50, 317–360** — `void` return on `create_transfer_queue`; `urb_create` kzalloc unchecked.

### HIGH

- **[H4] transfer.c:71–75** — Unchecked `kmalloc` and `GFP_KERNEL` under `urb_lock`.

- **[H9] transfer.c:281–292** — Pause/resume window in `reset_w`.

- **[NEW] transfer.c:52–61** — `destroy_transfer_queue` does not call `cancel_work_sync(&q->w_reset)`.

- **[NEW] transfer.c:157–182** — `available_commands` accounting drift on stale completions.

- **[NEW] transfer.c:562–584** — `q->active`/`q->stalled` mutated without `urb_lock`.

- **[NEW] transfer.c:398–446** — `urb_request_cancel` NULL-derefs `urb->hcpriv`; double-giveback hazard.

- **[NEW-R2] transfer.c:471** — `urb->send_offset = urb->receive_offset; tr_len = transfer_buffer_length - urb->send_offset;` — if `receive_offset > transfer_buffer_length` (from a prior partial completion or buggy resume), unsigned subtraction wraps to ~4 GB, sent verbatim as `msg.param2` and used as DMA length. Device asked to DMA gigabytes into a small buffer. Compounds with the same wrap at line 525.  
  **Fix:** clamp `if (urb->send_offset >= urb->urb->transfer_buffer_length) tr_len = 0;`.

- **[NEW-R2] transfer.c:459–486** — Half-consumed message-queue reservation when DMA submission path errors. After both reservations succeed, no rollback if any intermediate step faults; `msg_asynchronous` queue runs with one fewer free slot for the lifetime of the controller.  
  **Fix:** validate `sq_in != NULL` and `s != NULL` before writing the message; restructure so message-write is the last side effect.

- **[NEW-R2] transfer.c:665–673** — `bce_vhci_urb_resume` only handles `WAITING_FOR_COMPLETION`. URBs in any of the other 6 active states are silently stranded after resume — device-side state was reset (we sent ENDPOINT_ACTIVE), but firmware will not re-emit prior pending events. URBs hang forever.  
  **Fix:** re-issue the appropriate transfer for each non-completion state, or fail with `-EPROTO`.

### MEDIUM

- **[M6] transfer.c:392–393, 431** — `remaining_active_requests` overflow.

- **[M13] transfer.c:535–536** — `EAGAIN` ambiguity.

- **[M14] transfer.c:344** — `q->stalled` read without `urb_lock`.  
  **[RE-CLASSED: MEDIUM→LOW]** — validator: line 345 is inside `spin_lock_irqsave` taken at line 330; protected. The concerning pattern would be a read elsewhere without the lock (which didn't materialize).

- **[NEW] transfer.c:210–237** — `do_resume` ignores `urb_init` failures; URB stays `INIT_PENDING` forever.

- **[NEW] transfer.c:239–265** — `pause_lock` mutex called from contexts adjacent to spinlock-irqsave; `paused_by` cleared optimistically before `do_resume` succeeds.

- **[NEW] transfer.c:127–155** — `turb = urb->hcpriv` no NULL check.

- **[NEW] transfer.c:502–517** — `send_out_data` returns `-EPIPE` for transient resource pressure.

- **[NEW-R2] command.h:171** — `cmd.param2 = endpoint_type | ((max_active_requests_pow2 & 0xf) << 4) | (maxp << 16) | ((u64) maxp_burst << 32);` — `maxp` is `int`; `(maxp << 16)` is performed at int width before promotion. Today safe (USB usually masks to 11 bits) but a 17-bit `maxp` would corrupt `maxp_burst`. Also `(bInterval - 1) << 8` undefined when `bInterval == 0`.  
  **Fix:** `((u64)(maxp & 0xFFFF) << 16)`; clamp `bInterval >= 1`.

- **[NEW-R2] transfer.c:32–35** — Only `USB_ENDPOINT_XFER_BULK` gets the bumped active-request ceiling. ISOC (used by T2 audio capture) and INT keep the default 1 — ALSA submits multiple URBs ahead for double/triple buffering; with cap at 1 the rest queue as `INIT_PENDING` and only progress after each completion → doubled latency, xrun risk.  
  **Fix:** allow ISOC/INT a configurable ceiling.

- **[NEW-R2] transfer.c:562–584** — `urb_control_check_status` never times out waiting for `CONTROL_TRANSFER_STATUS`. If firmware never sends it, the URB sits indefinitely on `endp->urb_list` — leak. USB core's URB-level timeout is caller-dependent.  
  **Fix:** per-control-URB timer on entering `WAITING_FOR_COMPLETION`; complete with `-ETIMEDOUT` on expiry.

### LOW

- **[NEW] transfer.c:28, 188, 216, 287; command.h:168** — Endpoint-address mask `0x8F` discards bits 4–6 silently.

- **[NEW] transfer.c:184–206** — `do_pause` for OUT endpoints unimplemented (functional gap).

- **[NEW-R2] transfer.h:32** — `struct spinlock urb_lock` should be `spinlock_t` (RT-hostile otherwise).

- **[NEW-R2] transfer.h:38–47** — `bce_vhci_urb_state` lacks central transition validator; e.g. `CANCELLED → any other state` is silently allowed by next message handler before `kfree(vurb)`.  
  **Fix:** central `bce_vhci_urb_set_state(vurb, new)` with `WARN_ON_ONCE` on disallowed transitions.

- **[NEW-R3] transfer.c:339–348 / 426–432** — Asymmetric `remaining_active_requests` accounting for cancel-before-init of control URBs. In setup-wait state (`CONTROL_WAITING_FOR_SETUP_REQUEST`), the counter was never decremented (control bypasses the data-start path; `urb_init` at 372 only sets state then decrements at 378). Cancel path at 431 unconditionally increments when `old_state != INIT_PENDING`, over-crediting by 1 for each cancelled in-setup control URB. Repeated cancels (e.g. enumerator timeouts) lift the counter above `max_active_requests`, breaking the throttle.  
  **Fix:** track an explicit "init-debited" flag; only re-increment when URB progressed past setup.

- **[NEW-R3] transfer.c:33–34 vs command.h:159–175** — `max_active_requests` cap (host-side, transfer.c:33–34) and `max_active_requests_pow2` (device-side encoded in endpoint_create command, command.h:169–170) are both keyed off `USB_ENDPOINT_XFER_BULK` in separate files. Any future change to one without the other will silently desync host throttling from device credit.  
  **Fix:** factor a single helper returning both values.

---

## audio/audio.c / audio/audio.h / audio/description.h

### Confirmations

All 11 originally-flagged items confirmed.

### CRITICAL

- **[C1] audio.c:139–145** — UAF + NULL deref in probe fail path.

- **[C7] audio.c:262** — Off-by-one heap overflow on UID.

- **[C8] audio.c:113–115** — `return status` instead of `goto fail_snd`.

- **[C9] audio.c:399–404** — Untrusted `bs_base` used as host pointer offset.

- **[NEW] audio.c:159–161** — `aaudio_remove` derefs `pci_get_drvdata(dev)` unconditionally.

- **[NEW] audio.c:161–166** — `snd_card_free` runs *before* subdevice teardown; UAF/race vs ALSA close callbacks and BCE notifications still arriving.

- **[NEW] audio.c:411, 367, 409, 125** — `dev->name` from device memory not guaranteed NUL-terminated → `strcmp`/`dev_info("%s")` OOB.

- **[NEW-R2] audio.c:104, 107, 119** — `aaudio_bce_init` (line 86) allocates BCE CQ/SQ pairs and a DMA reply pool. The three `goto fail_snd` labels never tear it down, and the audio-PCI BCE queues remain registered with firmware after probe failure. Subsequent unbind/rebind double-registers; firmware may NACK with no recovery path.  
  **Fix:** add `fail_bce:` label that tears down `bcem`; chain `fail_snd` into it.

- **[NEW-R2] audio.c:429–434** — Second-loop `i` continuation can hit 20 (`ARRAY_SIZE(bs->devices)`); writes `a->bs->devices[i]` go OOB into BAR territory; `num_devices` (u8) wraps at 256. Pass-1 noted the OOB but did not call out the index-continuation mechanism.  
  **Fix:** `if (i >= 20) break;` inside the second loop.

### HIGH

- **[H7] audio.c:170** — `pci_free_irq_vectors` without prior allocation.

- **[H8] audio.c:248, 476, 503, 512, 599** — Multiple unchecked allocations.

- **[NEW] audio.c:484–517** — `dma_alloc_coherent` in `init_bs_stream_host` never freed; every probe leaks; `bytes_per_packet * 16640` may overflow.

- **[NEW] audio.c:594–604** — `aaudio_handle_prop_change` kmalloc unchecked, parser failure ignored, work may run after module exit.

- **[NEW] audio.c:619–620** — `aaudio_find_dev_by_dev_id` may return NULL; passed unconditionally to `aaudio_handle_timestamp`.

- **[NEW] audio.c:443–446** — `set_input_stream_address_ranges` partial failure leaves BS BAR mutated.

- **[NEW-R2] audio.c:63** — `device_link_add` return value ignored. NULL means link cycle or alloc failure; PM ordering between aaudio and bce undefined.  
  **Fix:** check return; on NULL, `goto fail` or warn loudly.

- **[NEW-R2] audio.c:311** — `aaudio_cmd_property_listener` never unregistered. After remove or rebind, firmware emits prop-change notifications targeting a freed dev_id; `aaudio_find_dev_by_dev_id` returns NULL with noisy errors. Listener leak compounds on re-probe.  
  **Fix:** add `aaudio_cmd_property_unlisten` on free.

- **[NEW-R2] audio.c:305–306** — `aaudio_create_pcm` return value discarded; `sdev->pcm` may be NULL but sdev still added to `subdevice_list`. Upstream root cause for the previously-flagged NULL deref in IRQ.  
  **Fix:** unwind sdev on PCM creation failure.

- **[NEW-R2] audio.c:326–337** — `aaudio_init_stream_info` continues with garbage on query failure (only `dev_warn`). `strm->desc.format_id == AAUDIO_FORMAT_LPCM` may evaluate against partially-stale data; `is_pcm` may be set spuriously, `aaudio_create_pcm` then operates on partial descriptor → DIV0 in pcm.c.  
  **Fix:** propagate failure; skip stream init.

- **[NEW-R2] audio.c:491** — `dma_alloc_coherent(&a->pci->dev, ...)` uses the audio-PCI device, not the BCE device that performs the DMA. If the audio mask is narrower, returned address may be unreachable by BCE.  
  **Fix:** allocate against `a->bce->pci->dev`.

- **[NEW-R3] audio.c:173** — `aaudio_remove` never calls `pci_set_drvdata(dev, NULL)`. After `kfree(aaudio)` the PCI core's drvdata still points at freed memory; a late `aaudio_suspend` queued during teardown, or rebind racing with hotplug, returns a dangling pointer. Compounds R1 UAF findings.  
  **Fix:** `pci_set_drvdata(dev, NULL);` before `kfree(aaudio);`.

- **[NEW-R3] audio.c:574–592 vs aaudio_remove:161–173** — Concrete UAF chain via prop-change work: (a) prop-change notification arrives, work queued with `work->a` → aaudio; (b) remove runs, `kfree(aaudio)`; (c) workqueue picks up the item, dereferences `work->a->dev`/`subdevice_list` → UAF. H8 noted the generic race; this sharpens the chain and indicates it is not covered by merely NULL-checking kmalloc.  
  **Fix:** track work items per-device; drain via `cancel_work_sync` in remove, or use a per-device workqueue destroyed in remove.

### MEDIUM

- **[M1] audio.c:60** — `PTR_ERR(aaudio_class)` should be `PTR_ERR(aaudio->dev)`.

- **[M11] audio.c:407–423** — Trusts device counts.

- **[M12] audio.c:432–434** — `++i` mutated mid-line.

- **[NEW] audio.c:309–311** — `snd_jack_new` failure leaves `sdev->jack` undefined.

- **[NEW] audio.c:69–72** — Magic config-write `cfg | 6u`.

- **[NEW] audio.c:128** — `snprintf(... channels_min)` may NULL-deref if `alsa_hw_desc == NULL`.

- **[NEW] audio.c:676–682** — `aaudio_module_init` `fail_drv:` double-unregisters PCI driver.

- **[NEW] audio.h:24, 31, 47** — `packed + aligned(4)` with embedded `size_t` is fragile; structs overlaid on PCI BAR accessed without `ioread*`.

- **[NEW-R2] audio.c:521–548, 626–639** — `AAUDIO_MSG_PROPERTY_LISTENER_RESPONSE` and other expected-but-unhandled message types fall through to "Unhandled" default; dev_info-spams dmesg per event.  
  **Fix:** add explicit case (no-op) or downgrade to dev_dbg.

- **[NEW-R2] audio.c:390** — GPR version check `if (ver < 3)` rejects old firmware but accepts arbitrarily-new versions whose BS layout may be incompatible.  
  **Fix:** check known-supported range.

- **[NEW-R2] audio.c:400 / audio.h:96** — `(u8 *)reg_mem_bs` strips `__iomem`, then struct overlay accesses fields via direct C dereferences. Sparse warns; on archs requiring special MMIO accessors this is functionally broken.  
  **Fix:** keep `__iomem` and use `ioread*`/`iowrite*`, or document the BAR is memory-like.

- **[NEW-R3] audio.c:558–572** — `aaudio_handle_jack_connection_change` only queries OUTPUT-scope `JACK_PLUGGED`. For headphone-vs-internal-mic switching (single TRRS jack) the INPUT scope also changes; userspace expects `SND_JACK_MICROPHONE` reporting. Functional gap (comment acknowledges the scoping but waves it off).

- **[NEW-R3] audio.c:646–657** — `struct dev_pm_ops aaudio_pci_driver_pm` and the `.driver = { .pm = ... }` initializer bypass the kernel's recommended `SIMPLE_DEV_PM_OPS`/`SET_SYSTEM_SLEEP_PM_OPS` macros. Only the legacy `suspend`/`resume` callbacks run; `freeze`/`thaw`/`poweroff`/`restore` are NULL, so hibernation (S4) silently skips audio remote-access shutdown and the device may hang on resume-from-disk. Distinct from BCE-side hibernation gap.

- **[NEW-R3] audio.c:490** — Magic constant `16640` in `size = desc->bytes_per_packet * 16640;` — no `#define`, no comment. Likely ~320 ms at 48 kHz with 1024-frame packets but unclear.  
  **Fix:** `#define AAUDIO_INPUT_BUFFER_FRAMES 16640` with a one-line rationale.

- **[NEW-R3] audio.c:69–72** — Existing M flag covers magic `cfg | 6u`, but does not flag that the read-failure path (line 70) `dev_warn`s and then proceeds to `pci_write_config_dword(dev, 4, cfg | 6u)` with `cfg` **uninitialized** (stack garbage). On config-read failure we OR random bits into PCI command register — may disable BME or set reserved bits.  
  **Fix:** initialize `cfg = 0;` before the read, or skip the write on read failure.

### LOW

- **[L5] audio.c:122–130** — Speaker detection iterates entire list.

- **[L9] audio.c:131, 183, 192** — Suspend/resume BAR remap concerns.

- **[NEW] audio.h:31** — `buffers[100]` mismatch with `AAUDIO_DEVICE_MAX_BUFFER_COUNT == 1`.

- **[NEW] description.h:32–40** — `aaudio_double_to_u64` UB for large exponents.

- **[NEW-R2] description.h:6–15** — Wire-format `aaudio_apple_description` fields are plain `u32` not `__le32`/`__be32`; comparisons like `format_id == AAUDIO_FORMAT_LPCM` only work on LE.  
  **Fix:** declare as `__le32`; use `le32_to_cpu`.

- **[NEW-R2] audio.c:699–706** — `aaudio_alsa_id_mappings[]` sentinel `{}` relies on first-field NULL.  
  **Fix:** explicit `{ .name = NULL }`.

- **[NEW-R2] audio.c:96–98** — `strcpy` on fixed `snd_card->shortname` (literal source so safe today, but `strscpy` is the recommended idiom).

---

## audio/protocol.c / audio/protocol.h

### Confirmations

No items flagged in pass 1. All findings below are new from passes 2 and 3.

### CRITICAL

- **[NEW] protocol.c:13–19** — `READ_VAL`/`READ_VAR` macros perform no bounds check against `msg->size`. Truncated messages from T2 dereference past the buffer.

- **[NEW] protocol.c:43–55, 93, 102, 117** — Returned pointers into message buffer with unchecked device-controlled length. `aaudio_cmd_get_primitive_property` `memcpy`s up to 2^64-1 bytes from beyond the reply buffer.

- **[NEW] protocol.c:133–134, 152–180** — `WRITE_VAL`/`WRITE_BIN` no destination bounds check. Combined `data + qualifier` size > 4096 overflows the heap allocation.

- **[NEW-R3] protocol.c:285 (applies to get/set/listener)** — Response `obj`/`prop` **overwrite** the caller's request values, with no echo validation. `aaudio_cmd_get_primitive_property` then `memcpy`s `r_data` into the caller's buffer purely on a `r_data_size == data_size` check. If the T2 (or a corrupted reply) returns a payload of the right size for an unrelated (obj, prop), the driver silently writes wrong values into device state (volume, jack-plugged, etc.). Also affects `aaudio_cmd_set_property` and `aaudio_cmd_property_listener`.  
  **Fix:** capture pre-call request `(obj, prop)` and reject mismatches in every `_response` parser.

### HIGH

- **[NEW] protocol.c:5–11** — `aaudio_msg_read_base` size check uses magic `*2`; `READ_START` doesn't apply the same minimum.

- **[NEW-R2] protocol.c:285, 295, 320, 325–329, 342–346** — `aaudio_cmd_get_property` derefs `data`/`data_size` (and `str_l`/`str_cnt`/`dev_l`/`dev_cnt` for the list variants) without NULL checks. Single in-tree caller is safe today, but functions are exported in protocol.h with no contract.  
  **Fix:** `if (!data || !data_size) return -EINVAL;` (or WARN_ON) in each `_response` parser.

- **[NEW-R3] protocol.c:134 (`WRITE_BIN`)** — `memcpy(dst, NULL, 0)` is undefined behavior per C11 7.1.4. `aaudio_msg_write_get_property` and `_set_property` forward caller-supplied `qualifier`/`data` directly; callsites pass `NULL, 0` for qualifier-less queries.  
  **Fix:** `if (size) memcpy(...)`; also reject `value == NULL && size > 0`.

- **[NEW-R3] protocol.c:307–313** — `aaudio_cmd_set_property` ignores firmware status. `_read_set_property_response` only consumes the response `obj` field; `aaudio_msg_base.status` (which firmware may set on responses) is never inspected. Firmware silently rejecting a SET appears as success. Same gap exists for every other `_response` reader.  
  **Fix:** read base via `aaudio_msg_read_base` first; fail when `base.status != 0`.

### MEDIUM

- **[NEW] protocol.c:133** — `WRITE_VAL` uses `sizeof(value)` instead of `sizeof(type)`.

- **[NEW] protocol.c:262–264** — `CMD_HNDL_REPLY_NO_FREE` returns parsed pointers into `buf`; lifetime contract undocumented.

- **[NEW-R2] protocol.c:135 (`WRITE_BASE`)** — Always writes `WRITE_VAL(u32, 0)` for the `status` field; indistinguishable from real status replies. If firmware ever begins to interpret status on inbound responses, every reply silently reports "success".  
  **Fix:** comment that status slot is host-zero by convention; expose `WRITE_BASE_STATUS(type, status)` for response writers.

- **[NEW-R2] protocol.c:223–229** — `aaudio_msg_write_alive_notification` sends `1, 3` magic versions (no `#define`); no negotiation logic. If firmware ever bumps proto/msg version, alive handshake silently keeps reporting v1/v3.  
  **Fix:** define `AAUDIO_PROTO_VER`/`AAUDIO_MSG_VER` constants in protocol.h.

- **[NEW-R3] protocol.c:166–179** — `aaudio_msg_write_set_property` writes in order: msg ID, obj, prop, data_size, data, qualifier_size, qualifier. CoreAudio HAL typically places qualifier *before* data; if T2 firmware follows that convention, the current ordering swaps the two regions → every non-trivial SET corrupts device state. Verify against macOS captures.

- **[NEW-R3] protocol.c:7–8** — `aaudio_msg_read_base` returns `-EINVAL` silently on undersized input. Combined with `protocol_bce.c` truncation, undersized replies disappear without trace.  
  **Fix:** `pr_warn_ratelimited` on parse failure.

- **[NEW-R3] protocol.c:314–319** — `aaudio_cmd_property_listener` discards parsed out-params (`obj`/`prop`). Wasted parsing and a missed validation opportunity (should compare against requested values).

- **[NEW-R3] protocol.c:33–41 / audio.c:617** — `update_seed` is parsed but only fed to `pr_dbg`. If the seed gates timestamp validity (typical for ring-buffer sequence counters), ignoring it risks acting on torn timestamps.

### LOW

- **[NEW] protocol.h:16, 21** — Packed structs may cause unaligned u64 accesses.

- **[NEW-R2] protocol.h:88–105** — All `aaudio_msg_read/write_*` helpers exported but most only consumed in protocol.c itself. Needlessly enlarges kABI surface; prevents inlining.  
  **Fix:** `static` for internal helpers.

- **[NEW-R2] protocol.c:194–199** — `aaudio_msg_write_set_input_stream_address_ranges` writes only header+base; firmware learns addresses out-of-band from BS BAR (audio.c:443). Function name implies it carries ranges but it doesn't.  
  **Fix:** rename or extend wire format to actually carry the ranges.

- **[NEW-R3] protocol.c (cmd wrappers)** — Conflated error returns: cmd wrappers return raw `aaudio_send_cmd_sync` codes (`-ETIMEDOUT`, `-ENOMEM`, …) intermixed with parser `-EINVAL`. Callers cannot distinguish "firmware never replied" from "reply was malformed", precluding correct retry policy.

---

## audio/protocol_bce.c / audio/protocol_bce.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| M4 | confirmed | Strict-aliasing + unaligned u32 access. |
| M5 | confirmed | `kstrtoint` accepts negative tags. |

### HIGH

- **[NEW] protocol_bce.c:11–29** — `aaudio_bce_init` resource leaks on partial failure.

- **[NEW] protocol_bce.c:128–134** — Companion to M5: missing upper bound `tagn >= AAUDIO_BCE_QUEUE_TAG_COUNT`.

### MEDIUM

- **[M4] protocol_bce.c:50–57, 73, 121, 126** — Strict-aliasing.

- **[M5] protocol_bce.c:128–134** — Tag parsing trusts device.

- **[NEW] protocol_bce.c:92–111** — Stack-allocated completion races with late reply on timeout.

- **[NEW] protocol_bce.c:215–221** — `aaudio_reply_alloc` ignores kmalloc failure.

- **[NEW] protocol_bce.c:79–90** — Missing `dma_wmb()` between payload writes and doorbell.

- **[NEW-R2] protocol_bce.c:136–138** — Silent reply truncation when `reply->size < entry->msg->size`; caller cannot distinguish full vs partial reply. Combined with protocol.c bounds bugs, a short reply leads to OOB reads in callers.  
  **Fix:** distinct status for short replies; preserve original buffer capacity separately from "bytes-valid".

- **[NEW-R2] protocol_bce.c:148–154** — `aaudio_bce_out_queue_completion` ignores `c->status`; firmware-rejected submissions are treated identically to successful ones. Synchronous senders learn only via timeout; async senders never learn.  
  **Fix:** read `c->status`; on non-success, mark the matching pending entry so its `complete()` wakes with error.

### LOW

- **[NEW] protocol_bce.c:50–57** — `tag_num` rollover collision risk.

- **[NEW] protocol_bce.h:32** — `struct spinlock` should be `spinlock_t`.

- **[NEW-R2] protocol_bce.c:84** — DEBUG hex dump unbounded (full 4 KiB) while IN-side capped at 128. Floods dmesg in DEBUG builds; happens under spinlock.  
  **Fix:** mirror the IN-side cap; move dump out from under spinlock.

- **[NEW-R2] protocol_bce.h:48–67 / protocol_bce.c:65** — `tout == 0` produces immediate failure with no diagnostic.  
  **Fix:** treat `tout == 0` as `MAX_SCHEDULE_TIMEOUT`, or `WARN_ON_ONCE(tout == 0)`.

- **[NEW-R3] protocol_bce.c:184–198** — `aaudio_bce_in_queue_handle_msg` silently drops unknown message types (no else branch). Firmware regressions or protocol-version drift are invisible.  
  **Fix:** `pr_warn_ratelimited("aaudio: unknown msg type %u\n", header->type);` in the else.

- **[NEW-R3] protocol_bce.c:166** — `mb()` (full barrier) where `dma_rmb()` (DMA read barrier) suffices; completion handler only reads producer-written CQ entries. Cosmetic perf, not correctness.

---

## audio/pcm.c / audio/pcm.h

### Confirmations

| ID | Status | Notes |
|----|--------|-------|
| H5 | confirmed | `kmalloc`'d back-buffer never freed; unchecked; `GFP_KERNEL` from trigger. |
| H6 | confirmed | NULL deref on `alsa_hw_desc`. |
| M7 | confirmed | DIV0 on multiple paths. |

### HIGH

- **[H5] pcm.c:163–175** — Memory leak per playback start; unchecked; `GFP_KERNEL` from trigger.

- **[H6] pcm.c:113** — NULL deref on `alsa_hw_desc`.

- **[NEW] pcm.c:101–108** — `aaudio_pcm_stream` OOB on `substream->number`.

- **[NEW] pcm.c:298–307** — `aaudio_handle_timestamp` derefs `sdev->pcm->streams[...]` without NULL check.

- **[NEW] pcm.c:273 vs 287** — `pcm->nonatomic = 1` declares ops sleepable but `snd_pcm_stream_lock_irqsave` runs in `aaudio_handle_stream_timestamp`; lockdep warns.

- **[NEW] pcm.c:304** — `u64 dev_timestamp` aliased to `ktime_t` (s64); device counter not in boottime-ns units → garbage subtraction.

- **[NEW-R2] pcm.c:118–122** — `aaudio_pcm_close` performs no cleanup. Compounds H5 (no natural free site for the back-buffer); also no `aaudio_cmd_stop_io` if userspace closes without TRIGGER_STOP — firmware keeps streaming into now-disowned DMA memory.  
  **Fix:** in close, call `aaudio_cmd_stop_io` if `stream->started`; free per-substream resources.

- **[NEW-R2] pcm.c:143–147** — `aaudio_pcm_hw_free` is empty. ALSA contract: `hw_free` must undo `hw_params`. Reconfig (legal: hw_params may be called multiple times) silently overwrites; if a future code path swaps buffers, this becomes a UAF.  
  **Fix:** clear `runtime->dma_area`/`dma_addr`/`dma_bytes` in `hw_free`.

- **[NEW-R2] pcm.c:162** — Userspace-controlled `appl_ptr` (in mmap'd `snd_pcm_mmap_control`) drives kernel `kmalloc` size — DoS vector. Adversarial app sets `appl_ptr` to near `ULONG_MAX` immediately before `TRIGGER_START`; `kmalloc(s)` either fails (and unchecked `memcpy_fromio` NULL-derefs) or succeeds with a huge alloc → OOM, or `s` overflows `size_t` → tiny buffer + giant `memcpy_fromio` from MMIO → heap corruption. Local DoS via any process holding audio access (typically pipewire/pulse user).  
  **Fix:** clamp `s` to `runtime->dma_bytes`; reject `appl_ptr > buffer_size`; never trust mmap'd control fields.

- **[NEW-R2] pcm.c:247** — `snd_pcm_lib_mmap_iomem` exposes BAR to userspace without bounds discipline. `astream->buffers[0].size` originates from device-supplied buffer-struct (cf. C9) and isn't bounds-checked against `pci_resource_len(dev, 0)` — userspace may map past the BAR. Combined with C9, an attacker controlling the buffer-struct can map arbitrary BAR offsets into userspace.  
  **Fix:** validate `astream->buffers[0].ptr` and `.size` lie strictly within an audio-data sub-region of the BAR before accepting in `hw_params`.

### MEDIUM

- **[M7] pcm.c:218–235** — DIV0 + signed division on negative.

- **[NEW] pcm.c:35–46** — Fall-through after PACKED switch.

- **[NEW] pcm.c:91–94** — DIV0 if `bytes_per_packet == 0`; degenerate periods.

- **[NEW] pcm.c:181–203** — Multi-substream triggers silently dropped.

- **[NEW] pcm.c:218–220, 234** — Signed division on negative `time_from_start`.

- **[NEW-R2] pcm.c:219–220** — `NSEC_PER_SEC * buffer_size` and `ktime_to_ns(time_from_start) * buffer_size` can overflow s64 for large buffers/positions; result wraps negative; signed division compounds existing M7.  
  **Fix:** `mul_u64_u64_div_u64` or `div_u64`.

- **[NEW-R2] pcm.c:233–234** — Negative-frame wrap math may return value `>= buffer_size` after the cast; ALSA core misinterprets as huge position.  
  **Fix:** `frames %= buffer_size` defensively after wrap; assert `0 <= frames < buffer_size` before cast.

- **[NEW-R2] pcm.c:173** — Synchronous `aaudio_cmd_start_io` from `trigger` blocks ALSA core (potentially under stream lock) for full mailbox round-trip. With the mailbox stuck per C2, blocks for full timeout each call.  
  **Fix:** offload start to a workqueue; return immediately after queuing.

- **[NEW-R2] pcm.c:124–127** — `aaudio_pcm_prepare` is a no-op; ALSA contract is to reset position/state. Today no observable bug because `start` does the reset, but fragile if init moves out of `start`.  
  **Fix:** move state-reset assignments into `prepare`.

- **[NEW-R2] pcm.c:266–267** — `alsa_id` collision detection missing. If firmware reports two devices with the same UID, `snd_pcm_new` returns `-EBUSY`, propagated up where caller in audio.c ignores it (sdev->pcm stays NULL → IRQ NULL deref).  
  **Fix:** detect collision before `snd_pcm_new`; warn loudly; allocate fresh `alsa_id`.

### LOW

- **[NEW] pcm.c:173, 196** — Command return codes ignored.

- **[NEW] pcm.c:137** — `runtime->dma_area` set to iomem.

- **[NEW-R2] pcm.c:73–76** — `snd_pcm_hardware.info` missing `PAUSE`/`RESUME`/`SYNC_START` flags. Userspace `snd_pcm_pause` returns `-EINVAL`; resume after S3 unsupported (compounds L9).  
  **Fix:** advertise capability flags only for ops actually supported; consider TRIGGER_PAUSE_PUSH/RELEASE.

- **[NEW-R2] pcm.c:82–83** — `aaudio_create_hw_info` returns `-EINVAL` only when `formats == 0`. The PACKED fall-through path (M5/NEW) silently presents wrong formats — driver claims working PCM that produces wrong audio.  
  **Fix:** `aaudio_get_alsa_fmtbit` should `return` directly from each branch.

- **[NEW-R3] pcm.c:138** — `runtime->dma_addr = astream->buffers[0].dma_addr` stores a device-side DMA address, not a host-mappable bus address from `dma_map_*`. ALSA core treats `dma_addr` as a host bus address. Works today only because the mmap op is `snd_pcm_lib_mmap_iomem` which doesn't consult `dma_addr`; any future switch to the default mmap or `snd_dma_buffer`-aware helpers would program IOMMU/userspace with the device's internal pointer → silent corruption.  
  **Fix:** drop the assignment or document the non-host semantics.

- **[NEW-R3] pcm.c:113** — `aaudio_pcm_open` derefs `alsa_hw_desc` AND indexes `out_streams[substream->number]` BEFORE either is validated. Substream-number OOB is reachable from `open()`, not just trigger/pointer paths — lower bar to trigger the existing OOB finding.

- **[NEW-R3] pcm.c:267** — `sdev->alsa_id = sdev->a->next_alsa_id++` is an unprotected RMW. Invoked per-subdevice from probe/handshake; on multi-device or future multi-card scenarios it races. Combined with the missing-collision check (R2), concurrent devices can collide on the same `alsa_id`.  
  **Fix:** serialize with a mutex or use `atomic_inc_return`.

- **[NEW-R3] pcm.h:14** — `aaudio_handle_timestamp(... u64 dev_timestamp)` declares device timestamp as `u64`, while OS timestamp is `ktime_t`; inside `aaudio_handle_stream_timestamp` both are stored into the same `ktime_t remote_timestamp` field. The header encodes the unit mismatch (already flagged in the implementation).  
  **Fix:** change the API to take two typed parameters.

---

## Cross-cutting observations

### O1. Allocations under `_irqsave` use `GFP_KERNEL`

Both `vhci/transfer.c:71` (H4) and `audio/pcm.c:163` (H5) issue `GFP_KERNEL` from contexts where IRQs are disabled or atomic contexts are likely. Audit all `kmalloc`/`kzalloc` call sites under spinlock-irqsave; convert to `GFP_ATOMIC`.

### O2. Singleton `global_bce` couples Audio to BCE init order, with UAF on remove

`audio.c:47` reads `global_bce` directly; `apple_bce_remove` doesn't clear it (HIGH). PCI subsystem doesn't guarantee probe order. A device link or deferred probe (`-EPROBE_DEFER`) would be cleaner; clearing `global_bce` in remove is a minimum.

### O3. No documented locking discipline

Per-file reviews repeatedly turned up missing locks on shared state:
- `dev->queues[]` (queue.c) read in IRQ without `queues_lock`.
- `vhci->devices[]` / `port_to_device[]` (vhci.c) read in event handlers without any lock.
- `q->stalled` / `q->active` (transfer.c) mutated outside `urb_lock`.
- `bce_vhci_message_queue.data` / `tail` written without exclusion (round 2 found this in vhci/queue.c).

`vhci.h:14` defines `hcd_spinlock` but it is **never used in any .c file**. The intended discipline should be documented and applied; lockdep on `CONFIG_PROVE_LOCKING` should be a CI gate.

### O4. Trust boundary with the T2 firmware is porous

`audio.c:399` reads an offset from device memory and uses it as a host pointer with no bounds check. `protocol.c:43–117` returns pointers into messages with device-controlled lengths. `audio.c:411` strcmps a 128-byte device-supplied field that may not be NUL-terminated. `audio.c:407` iterates `num_devices` without bounds. `pcm.c` exposes the BAR to userspace via mmap with sizes ultimately controlled by the device. The T2 is trusted on production MacBooks, but firmware bugs/aftermarket boards/exploit chains warrant explicit bounds checks at every host-trust transition.

### O5. Suspend/resume code is partial

Pass-1 noted the README's caveat. Subsequent passes added: missing `pci_save_state`/`pci_restore_state`, no rollback on `restore_state_and_wake` failure, `bus_suspend`/`bus_resume` partial-failure handling absent, audio side missing too. C2 (mailbox stuck after timeout) is most likely to manifest during S3/S4. PCM side missing PAUSE/RESUME flags (audio is broken across S3 even if mailbox holds).

### O6. DMA scatter-gather code (queue_dma.c) is fundamentally broken

Three CRITICAL findings — `el++` missing, page leak in unmap, `element->addr = offset` writing the wrong field — combine to mean every multi-segment URB on this driver corrupts data and leaks a page. Round 2 added: `for_each_sg` iterates pre-coalesce nents, sg_table internal allocation also leaked, host-page-size-dependent layout differs between x86_64 (4 KiB) and ARM64 (16 KiB). The single-segment fast path bypasses the broken segment-list code entirely. **Treat queue_dma.c as untrusted until rewritten.**

### O7. Multi-device assumptions baked in

Multiple findings (apple_bce.c chrdev region size 1, vhci.c chrdev region size 1, singleton `global_bce`) assume there is exactly one BCE/VHCI device on the system. True for current MacBook hardware but not enforced; multi-device probe attempts collide on `device_create` with `-EEXIST`. Either document the singleton constraint or use per-instance minor allocation.

### O8. Wire-format structs lack endianness annotations

Many structs that cross the host/device boundary use bare `u32`/`u64` instead of `__le*`/`__be*`. The driver only runs on LE hosts (x86_64 + Apple Silicon ARM64) so no functional bug today, but: (a) sparse warnings off by default, (b) a sparse-clean refactor would catch real bugs elsewhere, (c) the `__packed` discipline is also inconsistent (some structs use it, queue_dma.h's wire structs don't).

### O9. No automated tests / CI

Kernel module → unit tests are hard, but a CI build matrix across the kernel versions referenced in `LINUX_VERSION_CODE` ifdefs (5.4, 6.4, 6.8, 6.15, 6.18) would catch regressions like the recent `class_create` / `del_timer_sync` API changes. Sparse + lockdep + KASAN are also free wins given the volume of issues found here. The IDA off-by-two on 6.18+ (queue.c) is an example of a kernel-version-specific bug nobody would catch without a build matrix.

---

## Suggested triage order

**Phase 1 — eliminate kernel-panic vectors with localized fixes.** Each ≤ 30 lines.

1. `audio.c:139–145` (C1) — UAF in probe fail path.
2. `audio.c:262` (C7) — heap overflow on UID.
3. `mailbox.c:35–46` (C2) — stuck mailbox after timeout (suspend/resume blocker).
4. `audio.c:113–115` (C8) — return-vs-goto leaks.
5. `apple_bce.c:285–301` (NEW) — double-free of `dma_ptr`.
6. `apple_bce.c:82–89` (NEW) — `pci_get_slot` NULL-check.
7. `audio.c:411` (NEW) — `dev->name` not NUL-terminated.
8. `vhci.c:781–784` (NEW) — `class_destroy` on `IS_ERR()`.
9. `pcm.c:298–307` + `audio.c:619–620` (NEW) — NULL `sdev->pcm`/`sdev` in IRQ.
10. `audio.c:104, 107, 119` (NEW-R2) — `aaudio_bce_init` resources leaked on probe-fail; firmware double-registration on rebind.
11. `pcm.c:162` (NEW-R2) — userspace `appl_ptr` → `kmalloc(huge)` DoS.

**Phase 2 — fix systemic data corruption.**

12. `queue_dma.c` (NEW × 4 CRITICAL + NEW-R2 × 3 HIGH) — `el++`, page leak, `element->addr` semantics, `cnt != nents`, pre/post-coalesce nents iteration, sg_table leak, host-page-size assumption. **Treat as a rewrite.**
13. `protocol.c:13–134` (NEW × 3 CRITICAL) — bounds checks on every macro-based read/write.
14. `queue.c:55–57` (NEW-R2) — completion-index mismatch poisons the SQ permanently.

**Phase 3 — life-cycle and resource tracking.**

15. `vhci.c:73–79` + `:61–64` (NEW) — hcd + workqueue leaks.
16. `audio.c:484–517` (NEW) — DMA buffer never freed.
17. `vhci/queue.c:37–45` (NEW) — DMA freed before SQ teardown.
18. `apple_bce.c:260` (NEW) — `global_bce` UAF.
19. `audio.c:429–434` (NEW-R2) — second-loop OOB into `bs->devices[20]`.
20. C3, C4, C5, C9 — earlier CRITICALs that need a careful refactor.

**Phase 4 — H-tier locking + UAF + state-machine fixes.**

21. `vhci.c:711–731` (NEW) and `queue.c:49` (NEW) — UAF via missing locks on `devices[]`/`queues[]`.
22. `vhci/queue.c:47–58` (NEW) — `message_queue_write` needs a lock.
23. `transfer.c:52–61, 157–182` (NEW), `transfer.c:471, 459–486, 665–673` (NEW-R2) — work cancel, accounting drift, send_offset wrap, half-consumed reservation rollback, urb_resume only-one-state.
24. `pcm.c:101–108, 273` (NEW) — substream OOB and nonatomic-vs-irqsave mismatch.
25. `pcm.c:118–122, 143–147, 247` (NEW-R2) — close/hw_free missing cleanup; mmap exposes BAR.
26. `mailbox.c:23–26, 30–33, mailbox.h:29` (NEW-R2) — `might_sleep` annotation, preempt-disable around 4-write MMIO sequence, BCE_MB_MSG truncation guards.
27. Remaining H-tier items by file.

**Phase 5 — M and L tier in batches grouped by file.**

Most CRITICAL items are localized fixes (≤ 30 lines each). The two big-ticket exceptions are `queue_dma.c` (effectively a rewrite) and the `protocol.c` bounds-check propagation (touches ~14 reader functions). Nothing in the M/L tier needs urgent attention before the C/H phases land.
