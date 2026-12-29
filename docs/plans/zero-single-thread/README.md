# Zero Single-Thread Architecture — Contributor Roadmap

This directory contains the 8-stage incremental roadmap for moving Horizon from the monolithic single-threaded `struct Game` model to a unified multi-threaded architecture (**One Engine: 1 → 2–5 → 1000+ players**).

## Stage Graph

```text
[01] Worldgen SIMD + Lock-Free Caches + 3×3 Wave Decorate            (Implemented — PR #1)
  ↓
[02] Async Chunk DAG Queue + Pre-Baked Metadata + Zero-Copy Local    (Implemented — PR #2)
  ↓
[03] Non-Blocking CoW (Arc) Async Persistence                        (Open — ready to /claim)
  ↓
[04] Unified ClientLink + Parallel Network Fan-Out (tick_lan)        (Open — ready to /claim)
  ↓
[05] Decompose Game → WorldServer + LevelRuntime + PlayerStore       (Open — ready to /claim)
  ↓
[06] Always-On Spatial Regions with O(1) Section Handoff             (Open — ready to /claim)
  ↓
[07] Intra-Region Parallel Tick (Snapshot-Commit + 4-Color + PRNG)   (Open — ready to /claim)
  ↓
[08] Unified Priority Work-Stealing Scheduler + Frame Helpers        (Open — ready to /claim)
```

> Stages `01`, `03`, and `04` have minimal file overlap and can be developed on separate branches if desired, though executing `01 → 08` sequentially gives the cleanest diffs and cumulative benchmark tracking.

## Stages

| # | Spec | Status | Focus | Key Benchmarks |
|---|---|---|---|---|
| 01 | [01-worldgen-simd-and-lockfree-caches.md](01-worldgen-simd-and-lockfree-caches.md) | Implemented | AVX-512VBMI Perlin LUT, worker scratch arenas, L1/L2 cache sharding, 3×3 wave decorate | `perlin_volume_bench`, `density_router_bench`, `chunkgen_bench`, `gen_light_bench` |
| 02 | [02-async-chunk-dag-and-zero-copy-local.md](02-async-chunk-dag-and-zero-copy-local.md) | Implemented | Sharded `JobQueue`, lock-free `Mailbox`, 3×3 wave batching, pre-baked masks/heightmaps, `HZDC` zero-copy local handoff | `streaming_bookkeeping_bench`, `streaming_churn_bench`, `chunk_install_bench`, `gen_light_bench` |
| 03 | [03-cow-async-persistence.md](03-cow-async-persistence.md) | Open | Copy-on-Write `Arc` save snapshots + sharded background encode/compress/write | `autosave_bench`, `level_save_bench`, `save_batch_bench`, `region_save_bench` |
| 04 | [04-parallel-network-fanout.md](04-parallel-network-fanout.md) | Open | `ClientLink`, append-only `TickDelta`, chunk-subscribed broadcast, sharded Network Workers | `lan_entity_bench`, `chunk_encoding_bench`, `chunk_send_bench`, `compression_pool_bench` |
| 05 | [05-decompose-game-levels-and-players.md](05-decompose-game-levels-and-players.md) | Open | Split `struct Game` into `WorldServer` + parallel `LevelRuntime` + `PlayerStore` | `chunk_install_bench_game`, `entity_tick_bench`, `mob_tick_bench` |
| 06 | [06-always-on-sharded-regions.md](06-always-on-sharded-regions.md) | Open | Always-on `regions.rs` + O(1) `4×4` section bucket handoff + lock-free mailboxes | `horizon-bots` (1/5/50/200+ bots), `region_profile` |
| 07 | [07-intra-region-parallel-tick.md](07-intra-region-parallel-tick.md) | Open | Snapshot-and-Commit Phase A + 4-color checkerboard Phase B + local PRNG + event-driven BEs | `mob_tick_bench`, `entity_tick_bench`, `path_ai_bench`, `random_tick_execution_bench`, `redstone_bench`, `fluids_bench` |
| 08 | [08-unified-priority-scheduler-and-frame-helpers.md](08-unified-priority-scheduler-and-frame-helpers.md) | Open | Unified `P0..P4` priority pool, parallel frame helpers, Client vs Dedicated profiles | `frustum_cull_bench`, `entity_cull_bench`, `particle_tick_bench`, `--benchmark standard` |

## Contributor Guidelines

1. **Claim an issue first** per [CONTRIBUTING.md](../../../CONTRIBUTING.md#claim-before-you-start) — comment `/claim` on the stage issue linked from the tracker (one stage per PR, keep each PR under ~3000 LOC).
2. **Preserve architecture & safety invariants (`AGENTS.md`):**
   - Keep `#![forbid(unsafe_code)]` in engine crates; all SIMD intrinsics live strictly in `crates/horizon-simd`.
   - Respect layer boundaries (`docs/layers.md`), verified by `python3 tools/check_layers.py`.
   - Never commit Mojang files or `.local/` data, verified by `python3 tools/check_public_tree.py --history`.
   - Isolate game and benchmark runs inside `mktemp -d` with `HORIZON_HOME`, `XDG_DATA_HOME`, `XDG_CONFIG_HOME`, `HORIZON_NO_AUDIO=1`, and `--offscreen`.
3. **Preserve vanilla compatibility:**
   - Worldgen must stay bit-identical to vanilla (verify sha256 snapshots and `gen_light_bench` checksums across thread counts when `.local/` is available).
   - Keep `HORIZON_STRICT_VANILLA_RNG=1` and serial-tick fallbacks for parity harnesses where internal execution order changes (`CONTRIBUTING.md` — *When it doesn't have to be 1:1*).
4. **Verify efficiently:**
   - Use `cargo check -p <crate>` during iteration; run `python3 tools/pr_ready.py` (or `gh workflow run self-check.yml` on your fork) before requesting review.
   - Skip trivial unit tests for refactors, getters, or pure internal rearrangements; prove performance changes with before/after `--release` benchmarks.
