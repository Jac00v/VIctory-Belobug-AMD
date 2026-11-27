# Performance Changelog

Each entry records a code change, its justification, benchmark results, and
conclusions. **No performance changes have been made yet** — this file starts
with the audit record.

## Unreleased

### 2026-11-27 — initial audit (no code changes)

- What: read-only repository audit; created the seven project documents
  (`PROJECT_ARCHITECTURE.md`, `PERFORMANCE_BASELINE.md`, `BOTTLENECK_ANALYSIS.md`,
  `MEMORY_MANAGEMENT_ANALYSIS.md`, `CPU_PERFORMANCE_ANALYSIS.md`,
  `OPTIMIZATION_ROADMAP.md`, `CHANGELOG_PERFORMANCE.md`).
- Reason: establish a durable, evidence-based foundation before any optimisation.
- Source changes: none. The pre-existing user modifications remain untouched:
  - `crates/victory-gpu/src/draw.rs` (vertex/index shadow cache)
  - `crates/victory-gpu/src/port_descriptors.rs` (writer aggregation)
  - `crates/victory-gpu/src/shadow.rs` (refresh early-return, FOUND cache size,
    compiler fence)
  - `scripts/play.ps1` (defaults: release build, ports on, MAP_THREADS auto)
- Benchmark results: none (no controlled run).
- Test results:
  - `cargo test --workspace --locked` **fails** solely in `victory-shader` with
    `STATUS_ACCESS_VIOLATION` in
    `emit::size_tests::the_record_count_of_a_structured_buffer_read_by_index`.
  - That test reproduces single-threaded on the RX 9070 XT and passes on WARP
    (`VICTORY_WARP=1`), i.e. hardware/driver-specific and not caused by the
    dirty `victory-gpu` changes.
- Conclusions: no optimisation should begin until the controlled baseline and
  RT correctness check in `OPTIMIZATION_ROADMAP.md` P0 are complete.

### 2026-11-27 — memory snapshot instrumentation (diagnostics only)

- What: added `copystat::log_memory_snapshot(frames)` + `memory_snapshot()`
  switch + `mb()` helper, called at the top of `copystat::log`, gated by
  `VICTORY_MEMORY_SNAPSHOT=1`. Emits one parseable `mem_snapshot ...` line per
  5-second interval (private/working/commit, VRAM, host copies/windows, staging,
  textures, cumulative upload/shared/card buffer counts, per-interval
  copy-up/copy-back/whole bytes, and own-allocation delta).
- Reason: make the section-E memory questions measurable/diffable across the
  four benchmark configs; the existing verbose lines wrap across console lines.
- Source: `crates/victory-gpu/src/copystat.rs` only.
- Benchmark: n/a (instrumentation, no runtime effect in release builds).
- Test: `cargo test -p victory-gpu --lib` 390 passed; `--features diagnostics`
  copystat tests pass. (A separate, unrelated timing-sensitive
  `host::stamps::tests::a_submissions_times_are_the_pcs` failure was observed
  under `--features diagnostics`; not caused by this change.)
- Conclusion: kept. Note for interpretation: `copy_back_mb` = bytes compared
  (examined), not bytes actually written back; `whole_mb` is reported alongside
  `copy_up_mb`.

### 2026-11-27 — fix `mem_snapshot` transfer-volume fields

- What: `copy_up_mb`/`copy_back_mb` in the snapshot now accumulate the raw
  bytes from `PREPARING[1]`/`COPY_BACK[1]` (captured at the per-second reset in
  `Host::meter_lines`) instead of `C::CopyBytes`+`C::RefreshBytes` /
  `C::BackCompared`, which measured refresh *spans* (≈200× too high) and
  compared *ranges* (≈8× too high). `whole_mb` stays on `C::WholeBytes` (a true
  byte count).
- Reason: the first capture (`diag-series-x-rt.log`) showed implausible
  ~600–1000 GB/5 s `copy_up_mb`; the real figure is ~125 MB/frame.
- Source: `copystat.rs` (new `COPY_UP_BYTES`/`COPY_BACK_BYTES` accumulators +
  `note_copy_up`/`note_copy_back`) and `host.rs` (`meter_lines`).
- Test: `cargo check -p victory-gpu` and `--features diagnostics` pass;
  `cargo test -p victory-gpu --lib --features diagnostics copystat` passes.
- Conclusion: kept; needs one re-run to confirm the field now reports ~GB/5 s
  scale, not TB.

## Template for future entries

```
### <date> — <short description>

- What: <change>
- Reason: <bottleneck addressed>
- Source: <files/functions>
- Benchmark before: <median frame time / relevant metric>
- Benchmark after: <median frame time / relevant metric>
- Regression check: <tests + visual/save checks>
- Conclusion: <kept/reverted, with evidence>
```
