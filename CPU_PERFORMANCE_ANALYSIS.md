# CPU Performance Analysis

This document covers CPU hotspots, threading, synchronisation, graphics
translation overhead, and cache behaviour. It does **not** claim a measured
top-20 function ranking; that requires the profiling in §6.

## 1. Graphics translation overhead

Every title list call is intercepted (zero put/limit forces vtable dispatch,
`crates/victory-gpu/src/list.rs:1-10`) and translated into host D3D12. The
per-call work includes:

- resolving host pipeline/root state (`draw.rs` `State::prepare`),
- resolving vertex/index buffers through the shadow cache
  (`draw.rs:1450-1557`),
- resolving descriptor tables and mirroring heap slots
  (`draw.rs` `tables`, `descriptor.rs`),
- refreshing the host copies the draw reads (`shadow.rs`),
- recording the host command (`DrawInstanced` etc.).

The "thin" mode (`list/thin.rs`) defers this to worker threads: the title writes
arguments to a stream, and workers replay them. In the log this is ~52–58k
calls/frame at ~310–360 ms **summed across 6 threads**. It does not remove the
serial submission path (§2).

Candidate waste, source-derived (all need profiling to confirm magnitude):

- repeated pipeline/root lookups per draw,
- table re-creation for constant buffers (now largely eliminated by port #5),
- the index-picked heap-buffer pass (`draw.rs:2057-2120`), whose cost is highly
  variable (4.9–55 ms/frame in the log),
- unwatched memory copied whole (`draw.rs:966-993`).

## 2. The submission critical path

`Host::submit` (`crates/victory-gpu/src/host.rs:5745-6211`) is the serial wall.
Its stages (from the `split_line` instrumentation, `host.rs:7861-7963`) are:

1. wait for the submission lock,
2. write-watch ask (`crate::watch::ask_once`),
3. title bytes under flights' writes,
4. list steps (refreshes, copies, fills),
5. snapshots,
6. card-side copies,
7. sending the lists,
8. waiting for descriptor-heap records.

The log attributes ~5–6 ms to the write-watch ask, ~20–24 ms to list steps
(refreshes ~13–16 ms), ~6–7 ms to card copies, ~1 ms to sending, and ~1–3 ms to
the heap-record wait, for ~39–50 ms of lane work/frame.

The deferred lane (`queue/behind.rs`) and join logic (`host.rs:3298-3346`)
reduce this by preparing submissions off the title thread and joining safe
adjacent parts, but one thread still executes the joined submissions in order.

## 3. Threads and synchronisation

Named threads (from source):

| Thread | Source |
|---|---|
| `victory-submit` | `queue/behind.rs:778` |
| `victory-list-N` (thin, default 8) | `list/thin.rs:307-332` |
| `victory-relay` (landing/copyback) | `host.rs` relay |
| `victory-land` helpers (default 4) | `land.rs:199-355` |
| `victory-records` (6) / `victory-views` (4) | `land.rs:347-355` |
| `victory-under` (6) | `land.rs:333-340` |
| `dstorage` workers (16) | `dstorage.rs:631-642` |
| pipeline workers | `pipeline/make.rs:633-710` |
| `victory-meter`, `victory-caption`, `victory-memory-map` | `host.rs`, `copystat.rs` |

Plus the title's own threads. On a 16-logical-processor host this is a lot of
worker threads, but whether this causes oversubscription is **unproven** — no
per-thread utilisation data exists.

Synchronisation hotspots the source/log identify:

- the submission lock (`host.rs:5752-5753`),
- the write-watch journal/asking range lock (`watch.rs:602-642`),
- the guards' lock (sharded by port #6) and the journal's sharded parts
  (port #7, `watch.rs:443-497`),
- the descriptor-heap record round (`port_journal.rs`).

The log shows the guard/journal waits reduced to ~0.3–2.5 ms/frame each with
ports #6/#7 on, and the heap-record wait ~0.9–2.5 ms/frame.

Affinity: `cores.rs` only pins to fast cores/L3 on heterogeneous or multi-CCD
parts (`cores.rs:96-145`). On the 5800X3D nothing is pinned by default;
`VICTORY_LANE_CORE=1` is off by default. This is not a scheduling bug, but the
effect of enabling lane-core affinity on the 5800X3D is untested.

## 4. GPU idle behind the CPU

The "card idle behind us" figure (`host.rs:841-845`) reports how much of the
card-idle time the submitting thread was working. In the log it is ~5–8 ms of
the idle stretch in heavy samples. Combined with §2, the CPU→GPU submission
path is the primary suspect for the GPU not staying fed, but a proper
CPU+GPU timeline is required before claiming the GPU is the victim.

## 5. What is NOT yet known

- The actual per-function CPU distribution (no sampling profile captured in this
  session). The runtime has `VICTORY_PROFILE` stack sampling
  (`crates/victory-loader/src/profile.rs:1-12,61-111`) and a Chrome-trace
  timeline (`crates/victory-gpu/src/timeline.rs:1-21`) but neither was run in
  this session.
- Whether draw processing, write-watch, refreshes, or the heap pass dominates
  the prepare time. The aggregate split only names stages, not functions.
- Whether thread oversubscription or lock contention is material.

## 6. Profiling plan to obtain a real ranking

1. **ETW / WPR** (present at `C:\WINDOWS\system32\wpr.exe`, v10.0.26100.9818):
   CPU sampling (call stacks), context switches, GPU activity, and D3D12
   providers. Build the `diag` profile (LTO off, 16 codegen units) so symbols
   resolve; record during a settled, fixed-scene run.
2. **VICTORY_PROFILE** (`<from>,<to>,<ms>,<file>`): the runtime's own stack
   sampler over the busiest threads, writes `module+rva` stacks.
3. **VICTORY_TIMELINE** (`<file>`): per-thread spans, waits, wake-ups, and card
   submission timestamps; already produces a per-thread/per-span breakdown.
4. **RGP** (RX 9000 supported, D3D12): GPU-side event/barrier/occupancy view to
   separate "GPU busy but slow" from "GPU starved".

Only after these produce inclusive/exclusive sample counts should a top-20
function table be written. Until then, any such list would be fabricated.
