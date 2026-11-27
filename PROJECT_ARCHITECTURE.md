# Project Architecture

This document describes the actual, source-verified architecture of the
Victory Royale translation layer. It supersedes the older `docs/architecture.md`
where that document differs from the current source (notably: host pipelines are
made on first use, not at creation; see "Shaders and pipelines" below).

> Status: read-only audit. No source was modified. The working tree still
> carries the user's uncommitted changes in `crates/victory-gpu/src/draw.rs`,
> `crates/victory-gpu/src/port_descriptors.rs`, `crates/victory-gpu/src/shadow.rs`,
> and `scripts/play.ps1`.

## 1. Executive summary

Victory Royale is **native x86-64 title execution with a Windows/Xbox
compatibility layer and GPU shader translation**, not general CPU emulation.

- The title executable and its own DLLs are mapped into the process and their
  original AMD64 machine code runs directly on the host CPU.
- Xbox system APIs are reimplemented in Rust; selected Windows APIs are passed
  through to the host.
- D3D12.X objects and the console ABI are emulated with custom object layouts
  and vtables; real work is issued to the host D3D12 device.
- Console GFX10 shader machine code is translated to Shader Model 6.6 DXIL,
  which the host driver compiles and executes.
- Unified console memory, descriptor layouts, texture layouts, and a small set
  of unsupported CPU/GPU instructions are adapted selectively.

References: `crates/victory-pe/src/lib.rs:1-7`,
`crates/victory-loader/src/lib.rs:1-22`,
`crates/victory-gpu/src/lib.rs:1-17`,
`crates/victory-shader/src/lib.rs:1-29`.

## 2. Workspace layout

| Crate / path | Role |
|---|---|
| `apps/victory` | CLI front end (`run`, `census`, `inspect`, `shaders`, `translate`, `warm`, `replay`, `config`) |
| `crates/victory-core` | configuration (`victory.toml`), asset-policy guard, logging |
| `crates/victory-pe` | read-only PE32+/COFF import-library parsing |
| `crates/victory-loader` | prepare/map/bind/start the title image; native patching; TLS; threads; crash reporting |
| `crates/victory-hle` | console API implementations; host pass-through policy |
| `crates/victory-gpu` | D3D12.X objects, command lists, GPU memory → host D3D12 |
| `crates/victory-shader` | Xbox GFX10 shader containers → host DXIL |
| `crates/victory-formats` | console texture layouts, BCPack, audio codecs |
| `crates/victory-pipeline` | content-addressed conversion cache |
| `crates/victory-game` | title-specific format/build identification (currently an empty table) |
| `xtask` | asset-policy checks, git hooks |

Build: workspace `Cargo.toml`; pinned toolchain `rust-toolchain.toml` (1.98.1,
`x86_64-pc-windows-msvc`). Profiles: `release` (thin LTO, 1 codegen unit,
line-table debug), `diag` (no LTO, 16 codegen units). The `diagnostics` feature
is additive and must be passed separately from the profile.

## 3. Startup and native execution

`apps/victory/src/main.rs:182-246` dispatches `victory run --execute <exe>` to
`apps/victory/src/run.rs:43-265`, which:

1. Checks for AVX2 (`run.rs:11-40`; the title code requires it — a capability
   check, not translation).
2. Loads config and the optional FSR 4K preset.
3. Reads the original executable and calls `victory_loader::prepare`.
4. Maps the prepared image via `LoadLibraryExW` (Windows does relocation,
   static TLS allocation, and unwind registration).
5. Sets runtime identity, mounts `G:`/`T:`/`Z:` drives, and sets the console
   model.
6. Maps title DLLs, resolves imports, applies requested native patches.
7. Runs title TLS callbacks and the original entry point directly on a
   `title-main` thread.

`prepare` (`crates/victory-loader/src/prepare.rs`) marks the image as a DLL,
clears the entry point, redirects the import directory to its terminator, and
clears TLS callbacks/checksum, so Windows maps the image without initialising it.

Import resolution order (`crates/victory-hle/src/lib.rs:39-75`):

1. an HLE registry export,
2. a host function the `HostPolicy` allows,
3. an export of a mapped title DLL,
4. a generated unimplemented-import thunk (`--unimplemented trap|zero`).

Thread attach/detach notices are forwarded through Victory's own CRT TLS
callback so attached images see them in load/reverse order
(`crates/victory-loader/src/threads.rs`).

Native patches (all fail closed when bytes differ):
- descriptor-store patching for renderer port #2
  (`crates/victory-loader/src/descriptor_sites.rs`),
- frame-rate and resolution sites (`frame_rate.rs`, `resolution.rs`),
- write sites (`write_sites.rs`),
- a few unsupported AMD instructions replaced after first fault
  (`console_insn.rs`).

There is **no fetch/decode/dispatch loop** for the title's x86-64 code; the
original entry point and DLL routines run as host machine code.

## 4. HLE and D3D12.X interception

`d3d12_xs.dll` is answered by Rust functions, not an injected DLL. Registered
exports (`crates/victory-hle/src/modules/d3d12x.rs:96-129`):
`D3D12ConfigureVirtualMemoryX`, `D3D12XboxCreateDevice`,
`D3D12SerializeRootSignature`, `D3D12SerializeVersionedRootSignature`,
`D3D12CreateRootSignatureDeserializer`, and `IID_ID3D12Device`.

`D3D12XboxCreateDevice` installs the title's `XMem` allocator/page mappers, then
returns Victory's fake console device (`crates/victory-gpu/src/device.rs`). The
device has a console-compatible header whose `out_of_line` first word is `1`,
forcing the title's otherwise-inlinable calls through the vtable
(`device.rs:103-119`).

Command-list interception relies on the console list's zero put/limit fields:
inline fast paths fail their bounds checks and every command arrives through the
vtable (`crates/victory-gpu/src/list.rs:1-10`). The vtable maps draws, indexed
draws, dispatches, copies, barriers, root state, render targets, indirect
execution, mesh dispatch, waits, and bottom-of-pipe writes
(`list.rs:2258-2376`).

A deferred "thin" mode serialises title list calls with copied arguments and
replays them on worker threads (`crates/victory-gpu/src/list/thin.rs:1-28`).
This changes when/where translation happens, not the fundamental architecture.

The real host D3D12 device is created lazily on first GPU use
(`crates/victory-gpu/src/host.rs:938-1113`), preferring a high-performance SM 6.6
adapter (`crates/victory-shader/src/emit/host.rs:103-156`).

## 5. Unified memory → discrete GPU

The console's unified memory model is adapted, not replicated:

- Title GPU addresses are CPU addresses (`crates/victory-gpu/src/resource.rs`).
- Most title buffers get a persistent host `ID3D12Resource` "shadow" copy
  (`crates/victory-gpu/src/shadow.rs:1-16,27-105`); ranges are refreshed from
  title memory before submission and shader-written ranges are compared/merged
  back afterwards.
- Large buffers can have a device-local card side plus a CPU staging side
  (`shadow.rs:133-167`).
- An in-place path can open a D3D12 heap over title memory (`inplace.rs`,
  renderer port #1 `port.rs`), avoiding copies for one stretch of the title's
  32-bit graphics heap.
- Physical-page views are served from pagefile-backed sections (`xmem.rs`).
- Ray-tracing structures accessed by raw 40-bit addresses use a page directory
  plus arenas on the card (`memory.rs`).

See `MEMORY_MANAGEMENT_ANALYSIS.md` for details.

## 6. Shaders and pipelines

`victory_shader` translates native GFX10 code, not embedded PC DXIL:

- Container model: `crates/victory-shader/src/lib.rs`, `native.rs`, `dxbc.rs`,
  `dxil.rs`, `gfx10/*`.
- Pipeline: `emit/mod.rs:388-440` (one-to-one SSA IR → structurisation →
  resource tracking → stage I/O → GFX10 lowering → DXIL → SM 6.6 container).
- Wave64-on-32-lane-host handling is host-capability dependent
  (`emit/mod.rs:465-661`).

Host pipeline creation is deferred to **first use**, not creation, because the
title creates ~60,000 pipelines in its first 20 seconds but draws with a few
dozen (`crates/victory-gpu/src/pipeline.rs:1-16`). Only vertex+pixel, mesh, and
compute stages get host pipelines.

Two levels of caching persist across runs:

- translated shaders keyed by content, translator version/settings, and host
  capabilities (`crates/victory-gpu/src/shader_cache.rs:1-20,81-150`);
- host pipeline libraries keyed by translated code/root signature/graphics state
  (`crates/victory-gpu/src/pipeline/library.rs`).

## 7. Submission, synchronisation, presentation

`Host::submit` (`crates/victory-gpu/src/host.rs:5745-6211`) holds one
**submission lock** across: flight dependencies, write-watch collection,
deferred list steps/refreshes, snapshots, card-buffer preparation, descriptor
heap synchronisation, host `ExecuteCommandLists`, fence wait, shader-write
copyback, and bottom-of-pipe writes.

Two deferred modes reduce, but do not remove, the serial critical path:

- the background submission lane (`crates/victory-gpu/src/queue/behind.rs`),
  which joins adjacent submissions where safe;
- the relay/late path (`host.rs:5410-5500,5557-5700`), which sends flights
  ahead and settles them at observation points.

Presentation: `queue.rs:909-1068` → `Host::present_planes`
(`host.rs:9673-9968`), a two-buffer FLIP_DISCARD swap chain with optional
two-plane composition (`compose.rs`). The frame clock is independent of actual
swap-chain presentation (`frame.rs`).

## 8. Ray tracing (not PC DXR)

`-RayTracing` only sets `VICTORY_BVH_BUILDER=1` (`scripts/play.ps1:32`). The
title's `XboxBvhBuilder.dll` runs as a native title DLL; its compute stages run
**all or none** (`crates/victory-gpu/src/pipeline.rs:246-369`). Traversal is
ordinary compute shader code; the only "hardware" piece is the console node
test `image_bvh_intersect_ray` / `image_bvh64_intersect_ray`, which is lowered to
inline DXIL arithmetic (`crates/victory-shader/src/emit/intersect.rs`,
reference `bvh.rs`).

There are explicit correctness limits: a missing raw-memory page loses the
current read/store (`crates/victory-gpu/src/memory.rs:29-43`), instance/
procedural node kinds 6/7 return a miss, and exact rounding/tie behaviour is not
fully known (`crates/victory-shader/src/bvh.rs:58-69`). See
`BOTTLENECK_ANALYSIS.md`.

## 9. Series S vs Series X

Both models share the same host GPU backend. The model changes what the title
observes, which then changes the title's own workload:

- `ConsoleMode` `0x64`/`0x60` via a registry shim
  (`crates/victory-hle/src/modules/xsystem.rs:133-169,221-260`);
- title memory sizes (`crates/victory-gpu/src/console.rs:15-27`): Series X
  10 GiB GPU-optimal + 3.5 GiB standard; Series S 7,776 MiB standard only;
- DXGI adapter memory sizes (`dxgi.rs:142-168`);
- analytics form string (`xsystem.rs`);
- two-plane presentation is driven by the number of planes presented plus
  `VICTORY_PLANES`, not by the console enum (`compose.rs:37-44`);
- FSR 4K is restricted to Series X (`apps/victory/src/run.rs:71-85`).

## 10. Known limitations

- Selective, not comprehensive, CPU instruction emulation
  (`crates/victory-loader/src/console_insn_decode.rs`).
- D3D12.X ABI coverage is partly inferred from title behaviour; unknown methods
  return `E_NOTIMPL` (`device.rs:349-400`).
- Series S memory reporting is approximate; working-set statistics are
  process-wide, not title-only (`xmem.rs:1939-1946`).
- Presentation timing is not vblank/flip timing (`frame.rs`).
