# Stage 07 — Intra-Region Parallel Tick (Snapshot-and-Commit + 4-Color Checkerboard + Local PRNG)

**Status:** Open — ready to `/claim`.

## Goal
Eliminate the final heavy single-threaded bottleneck — **simulation inside ONE region** (critical for 1 player with a massive base/farm and for 50–200 players clustered at spawn). After this stage, no major per-tick phase (mobs, AI/pathfinding, entity physics, random ticks, redstone, hoppers/furnaces) runs single-threaded.

## Constraints
- Keep `#![forbid(unsafe_code)]` and `docs/layers.md` boundaries (`python3 tools/check_layers.py`).
- Keep `HORIZON_STRICT_VANILLA_RNG=1` as an explicit fallback for vanilla RNG parity harnesses.
- Validate thread scaling (`1, 4, 8, 16` threads) with the 6 `--release` benchmarks below; skip trivial unit tests.

## Target Files
- `crates/horizon-client/src/game/creatures/mob_islands.rs`, `mob_group.rs`, `crates/horizon-client/src/game/creatures.rs`
- `crates/horizon-client/src/mobs/` (`ai.rs`, `brain.rs`, `nav.rs`, `path.rs`, `seen_grid.rs`)
- `crates/horizon-client/src/game/blocks/block_ticks.rs`, `block_entity_ticks.rs`, `fluid_ticks.rs`
- `crates/horizon-world/src/level/` (`tick.rs`, `redstone.rs`, `pistons.rs`)
- `crates/horizon-client/src/game/items/item_entities.rs`, `crates/horizon-client/src/game/entities/` (`general/tick.rs`, `falling_tick.rs`, `minecarts.rs`)
- `crates/horizon-core/src/random/` (`ordered.rs`, local PRNG)

## Engineering Tasks
1. **Deterministic Local PRNG (Remove `OrderedDraws` Serialization)**
   - Per-chunk RNG (`SplitMix64` / `Xoroshiro128++` seeded by `(world_seed, tick_count, cx, cz)`) for random ticks, precipitation, and natural spawning.
   - Per-entity 128-bit RNG state (seeded by entity UUID / spawn seq) for AI, movement, loot, and attacks.
   - Preserve `HORIZON_STRICT_VANILLA_RNG=1` (off by default) for parity harnesses.
2. **Phase A (Parallel Read/Compute) — Entities, AI, Pathfinding, Physics**
   - Build an immutable `RegionReadView` (read-only chunks + spatial AABB index `SpatialGrid`/`SeenGrid`).
   - Run AI (`brain.rs`, `goals.rs`), A* pathfinding (`nav.rs`, `path.rs`), sensors, block collisions (`entity_move.rs`), and trajectories in parallel chunks of 32–64 entities on `horizon_threads::jobs`.
   - Lower the rigid fallback threshold in `mob_islands.rs` (e.g., `>= 64` active entities).
   - Emit thread-local `Vec<SimCommand>` outputs with zero shared mutexes.
3. **Phase B (Parallel Partitioned Commit) — 4-Color Checkerboard & Entity Shards**
   - **Entity mutations:** shard by `target_entity_id % shards`, sorting conflicts deterministically by `(source_id, seq)`.
   - **Blocks & Random Ticks:** partition active chunks into 4 non-adjacent colors (`((cx & 1) << 1) | (cz & 1)`), executing each color (`0 → 1 → 2 → 3`) in parallel so ±1 border writes never race.
   - **Redstone & Scheduled Block/Fluid Ticks:** partition by connected spatial chunk clusters and tick independent clusters in parallel.
4. **Event-Driven Sleep/Wake for Block Entities**
   - In `block_entity_ticks.rs`, move furnaces/hoppers/brewing stands onto a `wake_tick` / dirty-flag schedule so idle block entities consume 0 CPU until woken by a neighbor, inventory, or item event.

## Benchmarks (Before vs After, Scaling `1 / 4 / 8 / 16` Threads)
```sh
cargo run --release -p horizon-client-lib --example mob_tick_bench
cargo run --release -p horizon-client-lib --example entity_tick_bench
cargo run --release -p horizon-client-lib --example path_ai_bench
cargo run --release -p horizon-client-lib --example random_tick_execution_bench
cargo run --release -p horizon-world --example redstone_bench
cargo run --release -p horizon-world --example fluids_bench
```

## Definition of Done
- Phase A (Compute) and Phase B (4-color checkerboard + entity shards) scale cleanly across cores without `OrderedDraws` blocking.
- Idle hoppers and furnaces consume 0 CPU per tick.
- `cargo check -p horizon-core -p horizon-world -p horizon-client-lib -p horizon-client` and `python3 tools/check_layers.py` pass cleanly.
- PR includes a **Before vs After** scaling table across all 6 benchmarks (no single-thread regression; `3×–6×` speedup at 8+ threads).
