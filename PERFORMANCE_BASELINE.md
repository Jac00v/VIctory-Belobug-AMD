# Performance Baseline

## 1. Hardware (verified on this machine)

| Part | Value |
|---|---|
| CPU | AMD Ryzen 7 5800X3D, 8 cores / 16 logical processors, 96 MB L3, Zen 3 |
| GPU | AMD Radeon RX 9070 XT (RDNA 4), driver `32.0.32029.2010` |
| System RAM | 68,638,633,984 bytes (~64 GB) |
| OS | Windows 11 Pro, build 26200 |

`Win32_VideoController.AdapterRAM` reports only ~4 GB because that WMI field is
32-bit; do not use it. The runtime log reports the adapter as
`AMD Radeon RX 9070 XT`, `vendor=0x1002 device=0x7550`, `vram_mb=16191`
(≈16 GB), which matches the published RX 9070 XT specification.

## 2. User-reported figures (unverified, single session)

| Configuration | Reported |
|---|---|
| Series X + ray tracing | ~8–9 FPS |
| Series S + ray tracing | ~16 FPS |

Additional user observations: ~104 ms frame time at ~9 FPS; CPU ~59–90%;
GPU ~10–17% and consistently low; CPU spread across logical processors with no
single saturated thread; ~43.9 GB total system RAM; "~5,000 draws/frame" of
unverified origin.

**These are hypotheses to verify, not a confirmed root cause.** In particular:

- 43.9 GB is **total system** memory, not the game process.
- "5,000 draws" was not tied to a counter in the source; see below for what the
  code actually counts.
- Task Manager's GPU utilisation is a different metric from the runtime's own
  "card idle" accounting and cannot be compared directly.

## 3. What the "draw" counters actually measure

Two independent counters exist:

- `list::DRAWS` / `list::DISPATCHES`
  (`crates/victory-gpu/src/list.rs:1866-1960`) count title list calls
  (`count_draw`/`count_dispatch`). `execute_indirect` increments `DRAWS` once
  per call regardless of how many records it executes (`list.rs:1887-1938`).
- `draw::DRAWN` (`crates/victory-gpu/src/draw.rs:536-540`) counts draws actually
  recorded on a host list: `DrawInstanced` (`draw.rs:3802`),
  `DrawIndexedInstanced` (`draw.rs:3907`), mesh dispatch (`draw.rs:3318`), and a
  non-dispatch `ExecuteIndirect` (`draw.rs:4215`). `draw::DISPATCHED`
  (`draw.rs:800-805`) counts `Dispatch` separately (`draw.rs:2901`).

The frame-rate line (`host.rs:9568-9596`) reports `draw::drawn()` — i.e.
host-recorded draw-like calls, with one count per `ExecuteIndirect` even though
one call can expand to thousands of GPU draw records. **Do not use this number
as a per-draw CPU-cost denominator.** The title also issues tens of thousands of
state/list calls per frame (see §4).

## 4. Historical log evidence (`diag-run.log`, 2026-11-26)

The repository contains a real diagnostics log captured on this machine. It is
**not** a controlled benchmark and does **not** match the current dirty worktree
exactly (the current `scripts/play.ps1` defaults to `release`, sets
`VICTORY_MAP_THREADS=auto`, and no longer always sets DRED; the log reports
`VICTORY_THIN threads=6` while current source defaults to 8). Treat it as
qualitative evidence, not the baseline.

Observed at the start of the session (`21:22:05Z`):

- `console        Xbox Series S`
- adapter `AMD Radeon RX 9070 XT`, `vram_mb=16191`
- display mode `3840x2160`, frame interval 33.333 ms
- ports 1/2/5/6/7 enabled (per the port logs present in the file)

Steady, heavy-world samples (rounded, from the `victory_gpu::host` line):

| Sample | FPS | ms/frame | preparing | copies | copy-back | draws |
|---|---:|---:|---:|---:|---:|---:|
| 21:23:07 | 18.5 | 54.1 | 34.5 | 13.4 ms / 98.5 MB | 23.6 ms / 33.3 MB | 5071 |
| 21:23:23 | 15.5 | 64.5 | 42.1 | 17.8 / 113.1 | 22.8 / 31.7 | 6976 |
| 21:23:55 | 9.6 | 104.5 | 54.1 | 28.3 / 148.9 | 24.3 / 31.4 | 9025 |
| 21:24:10 | 15.8 | 63.2 | 37.5 | 15.1 / 93.4 | 21.9 / 30.5 | 8503 |

There is one outlier frame window at ~9.6 FPS / 104.5 ms (matching the user's
"~104 ms" observation) amid otherwise ~15–18 FPS samples in this Series S run.
Scenes are not identical across samples.

Per-frame corroborating counters (late session):

- list calls translated (`VICTORY_THIN`): ~52–58k calls, ~310–360 ms summed
  across 6 threads, ~210–220 lists/frame.
- submissions prepared by the lane: ~41–43/frame; ~23 joined; the lane works
  ~39–50 ms.
- submitting-thread preparing: write-watch ask ~5–6 ms; list steps ~20–24 ms
  (refreshes ~13–16 ms); card copies ~6–7 ms; send ~1 ms.
- landing/copyback: ~900–970 pieces, ~28–36 MB as dwords, ~8–10 ms merge wall
  (~25–30 ms across threads); the relay thread ~24–31 ms landing.
- descriptor port #2: ~100k slots told/frame (~1.1–1.4 ms), but ~3.3–4.5k view
  records missed by the patched stores and recovered by the page fallback
  (~3–5 ms), plus ~8k `memcpy`/`memmove` calls into the heap marking 0 records.
- port #5 (CBV): ~20k constant buffers/frame read in place (≈0 fills).
- card idle ("nothing of ours queued"): varies ~5–79 ms/frame → ~40–92% "busy
  by this count".

Memory (from `victory_gpu::copystat` memory line):

- private ~29.3 GB; in-memory (working set) ~24.5 GB; free physical ~23.1 GB;
  **~7.0 GB left to commit** (a distinct, tighter constraint than free RAM).
- host copies of title memory ~4.7k alive / ~5.0 GB; host textures ~40k alive /
  ~5.2 GB; windows outside buffers ~1k / ~4.4 GB.

Video memory (from `log_video_memory`):

- card local: budget ~13.2–15.4 GB (budget changed during the run), in use
  ~8.3–10.5 GB; shared (non-local): in use ~9.3–11.1 GB. The layer reserves no
  video memory.

## 5. Measured baseline — Series X + RT (2026-11-27, ~2.5 min)

A `diag` build (current dirty source + memory-snapshot instrumentation) was run
with `scripts/play.ps1 -Build diag -Console series-x -RayTracing
-More @{VICTORY_MEMORY_SNAPSHOT='1'}` and captured to `diag-series-x-rt.log`.
This is a representative single capture, not a pinned-scene benchmark.

Steady-state gameplay (~12:14:40Z onward; the first ~40 s are loading/menu at a
capped 30 fps):

| Metric | Value |
|---|---|
| FPS | ~7.2–8.9 (median ≈ 8) |
| Frame time | ~112–142 ms (median ≈ 126 ms) |
| preparing (submit thread) | ~42–48 ms |
| — of which waiting for flights (GPU) | ~60–69 ms |
| copying back (relay) | ~29–39 ms |
| **GPU ("on the GPU" wait)** | **~67–95 ms** |
| **GPU busy (runtime card clock)** | **~84–85 %** |
| copies up | ~120–150 MB/frame (~14 ms) |
| copied back | ~22–26 MB/frame (~30–39 ms) |
| draws/frame (host-recorded) | ~5,000–8,500 |
| submissions/frame | 38 (22 joined); lane worked ~104–114 ms (mostly GPU waits) |

**This overturns the "GPU 10–17 % underutilised" hypothesis for RT.** In actual
ray-traced gameplay the runtime measures the card ~84 % busy and the GPU taking
~70–90 ms of a ~125 ms frame. The earlier 10–17 % Task Manager observation was
almost certainly the loading/menu phase (the card clock showed 0–9 % busy then),
not steady gameplay.

Memory at steady state (from the new `mem_snapshot` line):

| Metric | Value |
|---|---|
| process private | ~32.5 GB (plateaued — no growth after load) |
| working set | ~27.8 GB |
| **commit left** | **~2.2–3.1 GB** (was ~24 GB at start) |
| free physical RAM | ~18.6 GB |
| VRAM budget | 12.6 GB (dropped from 15.4 GB mid-run) |
| VRAM used | ~11.1 GB (~88 % of budget) |
| VRAM shared (non-local) | ~11.9 GB |
| host copies | ~4,760 / ~6.1 GB |
| windows outside buffers | ~985 / ~4.3 GB |
| host textures | ~32,000 / ~6.3 GB |
| staging buffers | ~800 / ~100 MB |
| made so far (cumulative) | upload 448 / 2.9 GB, shared 9,474 / 6.7 GB, card 2,838 / 2.1 GB |

Ray tracing was active: the structure builder ran with all 53 host pipelines
("the ray-tracing structure builder runs ... pipelines=53"). No device removal,
crash, or error was logged; the title exited normally.

> Instrumentation note: the first capture's `mem_snapshot` `copy_up_mb`/
> `copy_back_mb` fields were wrong (~200× high: they measured refresh *spans*,
> not bytes copied). That has been fixed (see the changelog) so they now
> accumulate the actual per-second copy-up/copy-back bytes; a re-run is needed
> to confirm the corrected values.

## 6. What has NOT been measured yet

- No controlled 4-way (Series S/X × RT on/off) run has been executed in this
  session. The user's headline 8–9 FPS (Series X+RT) and 16 FPS (Series S+RT)
  are still unverified.
- No process-private memory, VRAM, per-thread CPU, or function-level CPU data
  has been captured under controlled conditions.
- No before/after optimisation comparison exists.

## 7. Baseline methodology (to run)

`PERFORMANCE_BASELINE` is not yet established. The following procedure is the
minimum for a reproducible baseline (requires the user's own game files and an
interactive session, which are outside this repository):

1. Build both `release` and `diag` with `--locked`.
2. Use one save, one world position, one camera direction, and the same
   settings for every run. Let the scene settle ≥60 s before recording.
3. Record, from the log, median FPS, median frame time, preparing, GPU time,
   copyback, draw count, list calls, submissions, and memory/VRAM lines.
4. Keep a run only if the median improves ≥5% without visual/save regressions.
5. Capture, in parallel, an ETW/WPR CPU trace and (for GPU) an RGP profile.

The four configs are:

| Config | Command (`scripts/play.ps1`) |
|---|---|
| Series S, RT off | `-Console series-s` |
| Series S, RT on | `-Console series-s -RayTracing` |
| Series X, RT off | `-Console series-x` |
| Series X, RT on | `-Console series-x -RayTracing` |

Series X + RT on is the only configuration currently known to be the primary
performance concern and also the one with documented correctness limits (see
`BOTTLENECK_ANALYSIS.md`). Until the RT path is validated visually, its
performance numbers are secondary to correctness.
