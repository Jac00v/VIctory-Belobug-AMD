# Bottleneck Analysis

This document separates **confirmed** source-level findings, **strongly
suspected** bottlenecks, and **hypotheses** that need profiling. Nothing here
is yet backed by a controlled CPU profile; the top-20 function ranking is
deliberately deferred to `CPU_PERFORMANCE_ANALYSIS.md`.

## 1. Confirmed findings

### 1.1 Series X + RT is GPU-bound, not GPU-starved (measured 2026-11-27)

A real `diag` capture (`diag-series-x-rt.log`) shows that in steady ray-traced
gameplay the runtime's own card clock reports the GPU **~84–85% busy**, and the
submission/relay threads spend **~60–95 ms/frame waiting on the GPU** of a
~125 ms frame. Preparing (CPU) is only ~42–48 ms and copy-back ~29–39 ms.

Conclusion: **for Series X + RT the GPU is the dominant cost**, not an
underutilised resource. The user's earlier "10–17% GPU" Task Manager reading
corresponds to the loading/menu phase (card clock showed 0–9% busy there), not
steady gameplay, and Task Manager's engine metric also under-reports this
compute-heavy workload. Any optimisation must therefore be driven by a GPU
profile (RGP) as well as a CPU profile — shader/barrier/occupancy cost on the
card, not only CPU submission work. The historical Series S *no-RT* log (§1.2)
remains a valid reference for the non-RT CPU path but does not represent RT
behaviour.

### 1.2 The submission critical path is serial

`Host::submit` (`crates/victory-gpu/src/host.rs:5745-6211`) holds one
**submission lock** from flight-settle through fence-wait and copyback. The
log shows the lane ("victory-submit") working ~39–50 ms/frame and the relay
landing ~24–31 ms/frame. A frame's preparing is dominated by:

- write-watch asking (~5–6 ms),
- list steps/refreshes (~20–24 ms, of which refreshes ~13–16 ms),
- card-side copies (~6–7 ms),
- descriptor-heap record wait (~1–3 ms at the end of prepare).

The deferred lane (`queue/behind.rs`) and joins reduce, but do not eliminate,
this serial path. This is the most defensible CPU-side architectural lead.

### 1.3 Copyback / landing is large and mostly unavoidable

~28–36 MB/frame is returned to title memory as changed dwords (~900–970 pieces,
~8–10 ms merge wall, ~25–30 ms across threads). This is the cost of the
discrete-memory split for shader-written buffers that the title's CPU reads.
It is correctness-critical; optimisations must reduce the volume, not remove
the synchronisation (see `MEMORY_MANAGEMENT_ANALYSIS.md`).

### 1.4 Descriptor port #2 still misses thousands of records per frame

`port_descriptors.rs` patches six title store sites, but the log shows ~3.3–4.5k
view records/frame found only by the page fallback (~3–5 ms), plus ~8k
`memcpy`/`memmove` calls into the heap that marked 0 records. The top writers
reported are `title+0x18849c`, `title+0x4e9b4e2`, and two non-title addresses
(`0x7ffdf4940000`, `0x7ffe9b07c26f`). The patched sites do not cover every
writer path. This is confirmed from the log, but the exact title writer
routines have not been disassembled.

### 1.5 Ray tracing has documented correctness gaps, independent of speed

- Builder stages run all-or-none; a missing host pipeline drops the dispatch
  (`crates/victory-gpu/src/pipeline.rs:246-369`).
- A raw-memory page that is not present loses the current access
  (`crates/victory-gpu/src/memory.rs:29-43`).
- Dynamic structures are documented as overlapping (older `docs/fork-ray-tracing.md`
  "Known gaps"); the size-read/copy race was still listed open as of that note.
- Instance/procedural node kinds and exact rounding are approximate
  (`crates/victory-shader/src/bvh.rs:58-69`).

Until RT is validated visually, RT performance numbers are secondary to
correctness. `VICTORY_BVH_BUILDER=1` should be treated as experimental.

## 2. Strongly suspected bottlenecks (source-derived, unprofiled)

1. **Per-submission fixed cost.** ~41–43 submissions/frame with the submission
   lock taken each time, plus write-watch/heap-record steps per submission.
   Reducing submission count or batching adjacent submissions is the highest-
   value candidate, but must preserve order/dependencies/barriers.
2. **Heap buffer pass for index-picked views** (`draw.rs:2057-2120`,
   `heap_buffer_pass` at `draw.rs:858-1017`). Log reports 1 pass/frame but
   highly variable cost (4.9–55 ms in the log). It scans tens of thousands of
   slots and refreshes their copies; the source documents that per-list it once
   cost ~18 s/frame (now once/frame). The 16-pass full re-scan and the
   unwatched-copy refresh are candidate hotspots.
3. **Unwatched memory copied whole** (`draw.rs:966-993`): memory that is not
   write-watched is copied whole every refresh; the log shows ~43 MB/frame
   "copied whole (memory not watched)".
4. **Texture streaming / DStorage** (`dstorage.rs`): 16 workers by default,
   BC-pack/zlib inflate on the CPU, and title page mapping under the process
   address-space lock (`xmem.rs` Section/views). Not yet proven to be the wall.
5. **Pipeline misses during streaming** cause multi-hundred-ms frames (documented
   in `docs/findings.md`); `victory warm` mitigates. The log shows `0.0 ms
   waiting for pipelines` in steady state, so this is a cold-start problem, not
   steady-state.

## 3. Hypotheses requiring measurement

- That the ~104 ms frame decomposes roughly as preparing (~54 ms) + copyback
  (~24 ms) + title/other, with the GPU between ~56–92% busy — this needs a
  per-frame CPU+GPU timeline, not the aggregate log.
- That per-draw CPU cost can be reduced by state/pipeline/descriptor caching.
  The draw counter is not a per-draw denominator (see `PERFORMANCE_BASELINE.md`),
  so any "cost per draw" claim is currently unfounded.
- That thread oversubscription (16 DStorage + 8 thin + landing/records/views/
  under workers + title threads) reduces effective throughput. No per-thread
  utilisation data exists yet.
- That the ~7 GB commit headroom (vs ~23 GB free RAM) is an actual constraint.
  Not demonstrated.

## 4. Test-suite crash (must be tracked, not hidden)

`cargo test --workspace --locked` fails **only** in `victory-shader` with a
`STATUS_ACCESS_VIOLATION` in:

- `emit::size_tests::the_record_count_of_a_structured_buffer_read_by_index`

Reproducibility:

- Reproduces with `--test-threads=1 --nocapture` on the RX 9070 XT.
- **Passes** when forced to WARP (`VICTORY_WARP=1`).

Interpretation:

- The crash is **hardware-specific** (RDNA 4 / driver `32.0.32029.2010`).
- The test uses `victory-shader`'s own `emit::host` D3D12 harness, so the dirty
  `victory-gpu` changes (draw/shadow/port_descriptors) are **not** implicated.
- The harness already documents flaky access violations when hardware and WARP
  run together (`crates/victory-shader/src/emit/waterfall_tests.rs:110-116`),
  but this crash reproduces single-threaded on hardware alone.

This is most likely a driver-level fault in-process during repeated device/
pipeline/dispatch creation on RDNA 4, but that is **not yet proven**. It needs
a focused reproduction with the D3D12 debug layer, DRED, and/or Radeon GPU
Detective to determine whether the driver, the translated DXIL, or the harness
is at fault. It is a test-infrastructure blocker, not a demonstrated game
crash.

## 5. Evidence log

- Historical per-frame timings: `diag-run.log` (untracked, preserved).
- Draw/list counters: `crates/victory-gpu/src/list.rs:1866-1960`,
  `crates/victory-gpu/src/draw.rs:536-540,800-805`.
- Submission path: `crates/victory-gpu/src/host.rs:5745-6211`.
- Card-idle accounting: `crates/victory-gpu/src/host.rs:751-846`.
- Copyback/landing: `crates/victory-gpu/src/land.rs`,
  `crates/victory-gpu/src/safecopy.rs`.
- Descriptor port #2: `crates/victory-gpu/src/port_descriptors.rs`.
- RT correctness: `crates/victory-gpu/src/pipeline.rs:246-369`,
  `crates/victory-gpu/src/memory.rs:29-43`,
  `crates/victory-shader/src/bvh.rs:58-69`.
