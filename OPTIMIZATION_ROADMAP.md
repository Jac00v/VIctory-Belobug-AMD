# Optimization Roadmap

Priorities follow the directive's P0–P3 classes. **No optimisation may begin
before the controlled baseline (§P0-0) and the RT correctness check (§P0-1).**
Each item lists expected benefit, evidence, complexity, risk, and validation.

## P0 — establish facts before optimising

### P0-0  Controlled 4-way baseline (blocking)

- What: run Series S/X × RT on/off with one save/camera, ≥60 s settle, and
  record median frame time, preparing, GPU time, copyback, draws, list calls,
  submissions, memory, VRAM (see `PERFORMANCE_BASELINE.md`).
- Expected benefit: a trustworthy denominator for every later change.
- Evidence: current numbers are single-session and the historical log does not
  match the dirty tree.
- Complexity: low (no code).
- Risk: none.
- Validation: median reproducible within ~5% across repeats.

### P0-1  Validate ray tracing correctness (blocking for RT performance work)

- What: confirm the builder path produces correct interiors without the
  documented size-read/copy overlap; confirm no visual corruption before
  measuring RT performance.
- Evidence: documented open gaps in `docs/fork-ray-tracing.md` and
  `crates/victory-shader/src/bvh.rs:58-69`, `memory.rs:29-43`.
- Risk: high (garbage structures wrote over title objects historically).
- Validation: side-by-side visual comparison, `VICTORY_BVH_QUARANTINE`/trace
  runs.

### P0-2  CPU profile to a real top-20

- What: WPR ETW + `VICTORY_PROFILE` + `VICTORY_TIMELINE` on a fixed scene
  (`diag` build for symbols), then produce inclusive/exclusive per-function
  costs.
- Expected benefit: converts the §P1 items below from "suspected" to "verified".
- Risk: profiling overhead; use a scene where it is acceptable.
- Validation: sample counts agree across two captures.

## P1 — high value, source-supported (measure first)

### P1-1  Reduce submission count / batch adjacent submissions

- What: join more parts/lists safely (`VICTORY_JOIN_PARTS`, `VICTORY_JOIN_LISTS`)
  and revisit the per-submission fixed steps (write-watch ask, heap-record
  round) once per joined group.
- Evidence: ~41–43 submissions/frame in the log; the lane works ~39–50 ms;
  `host.rs:3298-3346` already joins ~23.
- Expected benefit: potentially several ms/frame.
- Risk: ordering/dependency/barrier regressions (join logic already careful).
- Validation: `VICTORY_UPCOPY_CHECK=1`, replay `--check-written`, visual diff.

### P1-2  Narrow the descriptor fallback

- What: disassemble/cover the title writer routines the six patched sites miss
  (top writers `title+0x18849c`, `title+0x4e9b4e2`, and the non-title writers),
  or make a missed record an assertion in diagnostics instead of a silent page
  scan.
- Evidence: ~3.3–4.5k missed records/frame, ~3–5 ms fallback
  (`port_descriptors.rs`; `diag-run.log`).
- Risk: low-to-moderate; requires inspecting title code.
- Validation: missed-record count and scan time before/after.

### P1-3  Reduce copyback volume

- What: identify the producers of the ~28–36 MB/frame of changed bytes; keep
  CPU-read-mostly shader-written buffers on the card with bounded eviction;
  batch adjacent pieces into larger transfers.
- Evidence: `diag-run.log` landed line; `land.rs`, `shadow.rs` copyback.
- Risk: stale title reads if eviction is wrong.
- Validation: copyback MB and time before/after; `VICTORY_TEXTURE_BACK` precedent
  for correctness.

### P1-4  Reduce unwatched/whole-copy refresh

- What: coalesce write-watch askings over stable blocks, refresh stable blocks
  on a rotation instead of every frame, reuse claims.
- Evidence: ~43 MB/frame "copied whole (memory not watched)" and ~5–6 ms
  write-watch ask (`draw.rs:966-993`, `diag-run.log`).
- Risk: stale-data regressions; needs upcheck validation.
- Validation: bytes copied and ask time before/after.

## P2 — medium value

### P2-1  Heap-buffer pass cost

- What: profile `heap_buffer_pass` (`draw.rs:858-1017`); consider per-heap
  sweep (`VICTORY_SWEEP_PER_HEAP=1`) and tune the 16-pass full re-scan.
- Evidence: 4.9–55 ms/frame variability in the log.
- Risk: stale views if the sweep is skipped wrongly.

### P2-2  Enable residency throttling

- What: test `VICTORY_RESIDENCY=1` on the 64 GB host to cap prefetch/staging
  under commit pressure.
- Evidence: ~7 GB commit headroom vs ~23 GB free RAM (`residency.rs`,
  `diag-run.log`).
- Risk: texture pop-in if too aggressive.

### P2-3  Affinity experiment on 5800X3D

- What: test `VICTORY_LANE_CORE=1` for the submit thread, and evaluate
  `VICTORY_FAST_CORES`; measure before/after.
- Evidence: `cores.rs` currently no-ops on this uniform single-CCD part.
- Risk: low; a scheduling experiment only.

## P3 — experimental / architectural

### P3-1  Expand the in-place (existing-heap) path

- What: broaden port #1 to more title memory.
- Evidence: `port.rs`, `inplace.rs` already remove copy/refresh/copyback for
  185 MB of the title's 32-bit graphics heap.
- Risk: **high** — existing-heap APIs are documented as diagnostic-only with
  cross-adapter properties; driver-dependent; can conflict with title
  free/protect. Evaluate only after P0-0 and with re-validation on RDNA 4.

### P3-2  RDNA 4-specific GPU tuning

- What: RGP-guided shader/barrier/occupancy work.
- Evidence: none yet (GPU-side profile not captured).
- Risk: low value until GPU execution is shown to be the bound resource.

## Validation toolkit (already in-tree)

- `VICTORY_UPCOPY_CHECK=1`, replay `--check-written`, `--compare`, `--upcopies`.
- `victory warm --used` for pipeline cold-start.
- RGP, PIX, WPR/WPA (external), RMV for memory.

## Status

- [ ] P0-0 baseline
- [ ] P0-1 RT correctness
- [ ] P0-2 CPU profile / top-20
- [ ] P1-1 … P3-2 all pending measurement
