# Memory Management Analysis

## 1. Xbox unified memory model (as represented)

On Xbox Series S/X the CPU and GPU share one physical memory space. Victory
models this with CPU-addressable host memory and adapts the GPU side:

- Title GPU addresses are CPU addresses (`crates/victory-gpu/src/resource.rs`).
- `xmem.dll` serves console allocations from host memory
  (`crates/victory-hle/src/modules/xmem.rs:1-6`):
  - `XMemVirtualAlloc` honours 40-bit (or field-limited) address ranges and a
    32-bit (< 4 GiB) graphics range (`xmem.rs:78-85`), reserves with
    `MEM_WRITE_WATCH` where possible (`xmem.rs:130-139`), and uses
    placeholders for 64 KiB pages.
  - Physical pages are pagefile-backed sections (`SEC_RESERVE`); a mapping is a
    view of consecutive 64 KiB slices over a host placeholder
    (`xmem.rs:386-450`).
  - `XMemAlloc`/`XMemFree` call the title's own hooks where present, else a
    header-prefixed system allocation (`xmem.rs:302-379`).
- Bandwidth classes and memory types change nothing because the GPU side works
  from CPU addresses (`xmem.rs:1-6`).

## 2. PC memory architecture in the implementation

### 2.1 Host copies ("shadows")

Title buffers the host GPU cannot read get a persistent host `ID3D12Resource`
copy on first use (`crates/victory-gpu/src/shadow.rs:1-16,27-105`). Ranges a
submission reads (vertex/index/constant data, buffer views) are refreshed from
title memory before it runs; shader-written ranges are compared/merged back.

### 2.2 Device-local ("card") copies

Large title buffers can have two sides: a card-side buffer shaders read/write,
and a CPU staging side the layer fills (`shadow.rs:133-167`). Changes are
copied up before each submission; shader writes are found on the card via a
compare pass and only differing 64 KiB pieces are fetched and merged back.
Sizes are budgeted against the local VRAM budget (`shadow.rs:164-248`).

### 2.3 In-place (zero-copy) path

Renderer port #1 (`port.rs`, `inplace.rs`) opens the title's 32-bit graphics
heap as a host heap through a second view of the same section, so the card
reads/writes the title's bytes directly — no copy, refresh, or copyback.

Important caveat: this uses `OpenExistingHeapFromAddress1` /
`OpenExistingHeapFromFileMapping`. Microsoft documents existing-heap APIs as
**special-purpose diagnostic system-memory heaps** with cross-adapter
properties that "preclude many optimization opportunities"
(`D3D12_FEATURE_DATA_EXISTING_HEAPS`). It is a valid targeted experiment, not a
general zero-copy model; see §5.

### 2.4 Write detection

`watch.rs` uses kernel write-watch for watched allocations and read-only guards
(64 KiB blocks) plus a fault handler for physical-page views. A journal of
per-page write askings lets overlapping copies share answers
(`watch.rs:1-28`). Renderer ports #6/#7 shard the guards' lock and the journal
to reduce contention (`watch.rs:443-497,1515+`, `port_journal.rs`).

### 2.5 Ray-tracing title memory by address

`memory.rs` gives shaders a 64 KiB-page directory and arenas on the card for
structures accessed by raw 40-bit addresses; faults are read back once a frame
so missing pages exist from the next frame on (`memory.rs:1-67,79-119`).

## 3. Identified inefficiencies (source-derived)

1. **Unwatched memory copied whole** every refresh (~43 MB/frame in the log)
   because it cannot be tracked by write-watch or guards
   (`crates/victory-gpu/src/draw.rs:966-993`).
2. **Copyback volume** (~28–36 MB/frame as changed dwords) is the price of the
   discrete split for shader-written buffers the CPU reads back.
3. **Windows outside buffers duplicated**: ~4.4 GB of windows over title memory,
   and the log shows memory in more than one window is copied once per window
   (`copystat.rs` "memory, windows" line).
4. **Host textures + staging** grow with streaming (~5.2 GB textures, ~100 MB
   staging alive); a large fraction are "placed" host copies of title memory.
5. **Process-wide commit**, not title memory, is what `XMemGetWorkingSetStatistics`
   reports (`xmem.rs:1939-1946`) — an accuracy limitation, not a perf cost.
6. **Commit headroom is the tight constraint**: the log shows ~7 GB left to
   commit while ~23 GB physical RAM is free. `residency.rs` (off by default)
   exists to throttle prefetch/staging under pressure but was not enabled in the
   logged run.

## 4. What the 43.9 GB figure is not

43.9 GB is **total system** memory usage (user observation). The game process in
the log was ~29.3 GB private / ~24.5 GB working set. Do not equate total RAM
usage with game-process memory or with memory pressure. The metrics to track
are: process private bytes, working set, available commit, free physical RAM,
and the two VRAM budgets (`QueryVideoMemoryInfo`). The runtime already logs
most of these (`copystat.rs:571-595,806-1055`; `host.rs` `log_video_memory`).

## 5. Hybrid-memory opportunities (ranked by risk)

| Opportunity | Evidence | Risk |
|---|---|---|
| Expand the **card-side (device-local) copy** for large read-mostly buffers within the VRAM budget | `shadow.rs:164-248` already does this; log shows card copies ~825 MB | VRAM headroom is ~2–5 GB; must respect budget |
| Reduce **copyback volume** by keeping read-only-by-CPU shader-written buffers on the card (bounded eviction) | copyback is ~28–36 MB/frame | title reads must not go stale; `VICTORY_TEXTURE_BACK` precedent |
| Coalesce **write-watch/refresh** ranges and skip stable blocks on a rotation | `fps-plan-9070xt.md` phase 3; ~5–6 ms write-watch ask/frame | stale-data risk; needs upcheck-style validation |
| Enable **residency throttling** (`VICTORY_RESIDENCY=1`) on the 64 GB host | `residency.rs` gates staging/prefetch under commit pressure | visual pop-in if too aggressive |
| Extend **in-place** coverage | `port.rs`, `inplace.rs` | existing-heap APIs are diagnostic-only, cross-adapter; driver-dependent; see §2.3 |

None of these should be implemented before a controlled baseline and before the
correctness of the existing in-place path is re-validated on RDNA 4.

## 6. Deep dive: the actual PC heap classes in use

The PC side is already a layered hybrid, not a single strategy. Five D3D12 heap
classes are used (`crates/victory-gpu/src/host.rs:9174-10343`):

| Purpose | Heap type | CPU | GPU |
|---|---|---|---|
| upload / staging | `D3D12_HEAP_TYPE_UPLOAD` (`upload_buffer`) | write | read |
| host copies shaders may also write | `CUSTOM` WRITE_BACK / pool L0 (`shared_buffer`) | RW | RW over PCIe |
| device-local UAV / card copies | `DEFAULT` (`uav_buffer`) | none | RW |
| card memory the CPU maps (ReBAR) | `GPU_UPLOAD` (`mapped_card_buffer`, optional) | write | read |
| pooled texture / staging blocks | `DEFAULT` / `UPLOAD` via `pool.rs` (64 MiB blocks, placed resources) | — | — |

Additional confirmed mechanics:

- Textures get host copies lazily on **first use**, not creation — the title had
  created 3,871 textures (~9.2 GB) before its first world frame
  (`resource.rs:1212-1240`).
- Textures the title fills are detiled into a staging buffer and copied into
  the host texture; a change detiles the **whole** texture, and unwatched
  (physical-page-view) textures are content-hashed at every sampling
  submission (`texture.rs:1-17`).
- Aliased views of the same bytes in another format are copied level-by-level
  through a device-local buffer (`texture.rs:145-249`).
- List upload memory is arena-allocated in `[4 GiB, 2^37)` so translated
  shaders reach it by 40-bit address; arenas are write-watched and persist for
  the process (`upload.rs:1-14`).
- Residency is explicit: `MakeResident`, a side queue wait until newly-created
  memory is mapped, and `keep_freed` retention of empty texture blocks, windows,
  and scratch under budget/RAM conditions (`host.rs:230-409`). These exist
  because the discrete card can page-fault (and remove the device) on
  not-yet-mapped memory — a failure mode the console does not have.
- The texture/staging pool cuts 64 MiB blocks into placed resources, rests
  pieces 2.5 s before reuse, and hands out only "ripe" blocks to avoid the same
  device-loss class (`pool.rs:78-130`).

## 7. What the evidence says about actual memory problems

From `diag-run.log` (Series S, uncontrolled):

- Process private ~29.3 GB, working set ~24.5 GB, **~7.0 GB commit headroom**
  while ~23 GB physical RAM was free. The constraint is **commit**, not RAM and
  not VRAM (VRAM was ~79% of a shrinking ~13–15 GB budget).
- Duplication is real and roughly 10 GB live on top of the title's own memory:
  ~5.0 GB host copies, ~4.4 GB windows, ~5.2 GB host textures, ~100 MB staging.
- Per-frame transfer volume is the unified→discrete tax: ~95–150 MB copied up,
  ~28–36 MB copied back, plus ~43 MB copied whole (unwatched memory).

These are magnitudes, not yet a proof of a specific fix. The one thing missing
for controlled measurement was reliable **collection** (the verbose memory lines
wrap across console lines). A diagnostics-only single-line snapshot
(`VICTORY_MEMORY_SNAPSHOT=1`, `copystat::log_memory_snapshot`) has now been
added for that; see `OPTIMIZATION_ROADMAP.md` and the changelog. Field
semantics to be aware of when interpreting it: `copy_back_mb` is bytes
compared/examined after submissions (`C::BackCompared`), which overcounts bytes
actually written back; and `whole_mb` is reported separately from `copy_up_mb`
(`C::WholeBytes` vs `C::CopyBytes`+`C::RefreshBytes`).

## 8. Ryzen 7 5800X3D cache considerations

- The 5800X3D is a single CCD with a uniform 96 MB L3; `cores.rs` applies fast-
  core/L3 affinity only on heterogeneous or multi-CCD parts, so by default it
  does nothing here (`crates/victory-gpu/src/cores.rs:96-145`). No false "fast
  core" behaviour is active.
- Per-frame traffic (≈95–150 MB copied up, ≈28–36 MB copied back, plus title
  reads) far exceeds L3, so the 96 MB L3 cannot absorb it; cache locality wins
  will be limited to hot metadata (journal, descriptor maps, shadow lookup).
- The journal and descriptor maps are already sharded (`watch.rs` port #7,
  `port_descriptors.rs`) to cut contention/false sharing; `copystat.rs` uses
  cache-line-aligned per-thread counter banks (`copystat.rs:139-160`).
- `safecopy` and compare paths are AVX2-accelerated
  (`crates/victory-gpu/src/safecopy.rs`, `shadow.rs:2172-2274`,
  `host/torn.rs:171-236`).
