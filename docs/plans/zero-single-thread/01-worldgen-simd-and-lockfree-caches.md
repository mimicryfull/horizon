# Stage 01 — Worldgen SIMD Batching, Lock-Free Caches & 3×3 Wave Decorate

**Status:** Implemented on branch `perf/zero-single-thread-01-worldgen-simd` (`350f5aa28a`).

## Goal
Eliminate CPU and lock contention inside chunk generation (`horizon-simd`, `horizon-core`, `horizon-world`) so worldgen scales across 12–32+ cores while keeping output **bit-exact** relative to vanilla.

## Target Files
- `crates/horizon-simd/src/lut256.rs`, `crates/horizon-simd/src/x86/lut256.rs`
- `crates/horizon-core/src/noise/perlin.rs`
- `crates/horizon-world/src/worldgen/generator.rs`
- `crates/horizon-world/src/worldgen/material_stage.rs`, `material_stage/marks.rs`, `material_condition/density.rs`
- `crates/horizon-world/src/worldgen/decoration_order.rs`
- `crates/horizon-world/examples/chunkgen_bench.rs`

## Engineering Tasks
1. **SIMD Perlin / Noise Kernels (`horizon-simd`, `horizon-core`)**
   - Register-resident 256-entry packed-nibble LUT kernels (`avx512f,avx512bw,avx512vbmi`) for 16-lane full volume, masked X-slice, and 2D surface Perlin evaluation.
   - Preserve strict separate IEEE-754 `mul`/`add`/`sub` ordering (no FMA, no `popcnt`/`lzcnt` on baseline).
2. **Zero-Allocation Worker Scratch Arenas**
   - Reuse typed scratch buffers inside worker TLS (`FusedScratch`, `dirty_cols`, `Marks::reset` bounded by `active`, skip empty `MaterialDensitySources::retarget` allocations).
3. **Lock-Free L1 & Sharded L2 Caches (`generator.rs`)**
   - Add 32-entry (8×4 direct-mapped) lock-free `SpatialL1<V>` caches with `CachePadded<AtomicU64>` epoch coherence for `biome_l1` and `lattice_l1`.
   - Raise `WORK_SHARDS` and `CACHE_SHARDS` from `64 → 256` with SplitMix64 avalanche hashing; reuse `valid_biomes` and pre-reserve `lattice`.
4. **3×3 Wave Coloring API (`decoration_order.rs`)**
   - Expose `DECORATION_WAVE_COUNT = 9`, `decoration_wave(cx, cz)`, and deterministic `partition_decoration_waves(...)` keyed by `(cx.rem_euclid(3), cz.rem_euclid(3))` so chunks in the same wave have non-overlapping 3×3 windows.
   - Wire into `crates/horizon-world/examples/chunkgen_bench.rs`.

## Benchmarks & Oracle
```sh
cargo run --release -p horizon-core --example perlin_volume_bench
cargo run --release -p horizon-world --example deco_order_bench
# With prepared .local/horizon-client/26.4.1:
cargo run --release -p horizon-world --example density_router_bench
cargo run --release -p horizon-world --example chunkgen_bench -- \
  .local/horizon-client/26.4.1 --seed 12345 --size 16 --threads 8 --warmup --json --no-map --snapshot /tmp/cg_after
```
- **Oracle:** `sha256sum` of `-terrain.bin` and `-decorated.bin` must match 100%, and `noise::perlin::tests` must stay bit-exact across ISAs.

## Verification Constraints
- Keep `#![forbid(unsafe_code)]` in `horizon-core` and `horizon-world`; SIMD intrinsics stay strictly in `crates/horizon-simd`.
- Run `python3 tools/check_layers.py` and `python3 tools/check_cpu_baseline.py` on release bench binaries.
- Measured on Ryzen 7 9700X (Zen 5 AVX-512): **1.48×–2.92×** speedup across all 12 `perlin_volume_bench` cases.

## Open Follow-Ups (Optional)
- Add `SamplerContext::take_lattice` in `horizon-core` to eliminate the last small per-chunk `Vec<LatticeSamples>` allocation.
- Extend horizontal SIMD batching to `crates/horizon-core/src/density/` router eval loops when `.local/` is available for `density_router_bench`.
