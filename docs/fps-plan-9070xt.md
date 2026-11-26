# FPS plan: RX 9070 XT, Ryzen 7 5800X3D, 64 GB

Goal: raise full-quality ray-traced gameplay from the current 8–9 fps toward
30 fps without reducing render resolution or visual settings. 30 fps is a
33.3 ms frame.

## Measurements so far

| Run | Frame | CPU preparing | GPU | Copyback | Draws |
|---|---:|---:|---:|---:|---:|
| Series X, RT off | 11–13 fps, 85–91 ms | ~42–55 ms | ~36–60 ms | ~30–40 ms | ~9,300 |
| Series X, RT on | 7.5–9 fps, 108–134 ms | ~50–55 ms | ~50–74 ms | ~38–42 ms | ~4,600 |
| Series S, RT on | 8–9 fps, 109–123 ms | ~78–91 ms | ~35 ms | ~30–39 ms | ~10,600 |
| 1440p output + ports | visual regression, no reliable gain | — | — | — | — |

Series S and 1440p did not improve the frame. The card is often only 70–86%
busy, so resolution and GPU shading are not the current limit. The limit is
the CPU-side path: list preparation, descriptor tracking, memory guards,
copyback/landing, and BVH synchronization.

The current frame also does substantial avoidable work:

- 550–730 kernel write-watch askings over 5–7 GB a frame.
- 1,300–1,700 landing pieces and 40–60 MB of changed title memory a frame.
- Guards waiting about 170 ms summed across all threads.
- Descriptor-record scanning around 28–30 ms in the heavier scenes.
- 10,000+ draws and 70,000+ list calls a frame.

## Phase 0 — make every result comparable

1. Use one save, one position and one camera direction.
2. Let the scene settle for 60 seconds before recording.
3. Record, from the log, median FPS, median frame time, CPU preparing, GPU,
   copyback and draw count.
4. Change one group of settings at a time.
5. Keep a run only if the median improves by at least 5% without visual or
   save regressions.

Baseline commands:

```powershell
# Series X, RT on, no experimental ports
.\scripts\play.ps1 -Exe 'D:\GTA 6\GTA6.Xbox.v1.0.2.1-Selfdump\game_scarlett_master.exe' -RayTracing -Console series-x

# The same without RT, for headroom measurements
.\scripts\play.ps1 -Exe 'D:\GTA 6\GTA6.Xbox.v1.0.2.1-Selfdump\game_scarlett_master.exe' -Console series-x
```

## Phase 1 — low-risk configuration experiments

Test these separately, not all at once.

1. Renderer ports 1, 5, 6 and 7:
   `VICTORY_PORT_CONSTANTS=1`, `VICTORY_PORT_CBV=1`,
   `VICTORY_PORT_GUARD=1`, `VICTORY_PORT_JOURNAL=1`.
   Leave port 2 off for now: it repeatedly reported uncaptured view records
   and fell back to scanning.
2. Landing threads: compare 4 (default), 6 and 8 with
   `VICTORY_LAND_THREADS`.
3. More joined work: try `VICTORY_JOIN_PARTS=12` and 16, plus
   `VICTORY_JOIN_LISTS=96`. The submitter currently runs 17 submissions
   with about 14 ms waiting on the submission lock.
4. Do not raise `VICTORY_CARD_BUFFERS_MIN_MB`: VRAM has been near its
   budget in RT scenes. Measure free VRAM before any change.
5. Do not use `VICTORY_OUTPUT` for performance until its 1440p visual
   regression is understood.

Expected outcome: a few milliseconds per frame, not 30 fps. This phase
determines which CPU costs are worth attacking in code.

## Phase 2 — fix the descriptor-record path

Port 2 is the largest concrete CPU target. In the heavier runs it missed
200–350 view records per frame, including records written by the title's
memory-copy paths, and the fallback scanned pages continuously.

Work:

1. Cover the title's `memcpy`/`memmove` writes into the view heap, not only
   the patched scalar stores.
2. Account for the remaining title writers named in the fallback logs.
3. Make a missed record an assertion in diagnostics, not a silent full-page
   scan.
4. Measure scan time and missed-record count before/after.

Success: eliminate the 28–30 ms descriptor scan and the fallback warnings.

## Phase 3 — reduce guard and write-watch traffic

The guard waits and write-watch askings cost tens of milliseconds across
threads every frame.

Work:

1. Profile which title allocations account for the 5–7 GB watched each frame.
2. Coalesce adjacent 64 KiB blocks before asking the kernel.
3. Keep stable blocks out of the per-frame watch set for several frames;
   refresh them on a rotation rather than every frame.
4. Reuse claims when several refreshes cover the same block.
5. Verify no stale-data or save-corruption regressions after each change.

Success: cut guard/write-watch CPU time by at least 50% without increasing
copybacks.

## Phase 4 — reduce landing and copyback

Current copyback is roughly 30–40 ms a frame, with 1,300–1,700 pieces.

Work:

1. Find the producers of the 40–60 MB of changed bytes. The same large
   buffers dominate every run.
2. Batch adjacent pieces into larger transfers.
3. Keep read-mostly buffers on the card where VRAM permits, with bounded
   eviction only for cold data.
4. Parallelize landing across more threads only after the volume is reduced;
   adding threads alone showed limited benefit.

Success: copyback below 15 ms, with less than 20 MB of changed data a frame.

## Phase 5 — BVH and RT synchronization

The RT builder itself works, but the RT path adds GPU work and page-fault
spikes.

Work:

1. Measure builder dispatches, packed structure uploads and missing-page
   events separately from tracing.
2. Pre-resolve and keep static packed structures resident instead of
   rehydrating them during play.
3. Batch dynamic BVH updates into fewer submissions.
4. Fix the known structure-size race so copied structures do not overlap.
5. Revisit `VICTORY_BVH_SIZES_WAIT` only after scheduling is fixed; it was
   slower before.

Success: no multi-hundred-page fault spikes while walking, and RT GPU time
below 40 ms.

## Phase 6 — CPU parallelism and submission count

Once the waste above is gone, tune the remaining work:

- Use all eight physical cores for list translation and landing.
- Join more submissions without extending the critical path.
- Move descriptor mirroring and snapshot work off the submitter.
- Target fewer than 10 submissions a frame.

## Milestones

| Milestone | Frame target | Meaning |
|---|---:|---|
| Baseline | 8–9 fps RT / 11–13 fps no RT | current |
| A | 11–12 fps RT | config-only wins |
| B | 15 fps RT | descriptor, guard and landing fixes |
| C | 20–24 fps RT | memory traffic halved |
| D | 30 fps RT | CPU path under ~20 ms, GPU under ~30 ms |

## Honest limit

At 30 fps the entire frame must fit in 33.3 ms. RT currently needs about
50 ms of GPU time before CPU work in the heavier scenes. Settings alone
therefore cannot reach 30 fps. The viable path is Phases 2–5: remove CPU
memory-synchronization work and reduce RT synchronization overhead. Every
phase must be measured against the same save and view.
