# Stage 06 — Always-On Spatial Regions with O(1) Section Handoff

**Status:** Open — ready to `/claim`.

## Goal
Promote the existing experimental region system (`regions.rs`, currently opt-in and tied to monolithic `split/merge` into `Game`) into the **always-on execution model of every `LevelRuntime`**. Each region owns `4×4`-chunk section buckets with an independent 50 ms schedule, and moving sections between regions is an **O(1) `Arc`/bucket ownership transfer** with zero world copies.

## Constraints
- Depends on Stage 05 (`LevelRuntime`).
- Keep `HORIZON_SERIAL_TICK=1` as an explicit fallback strictly for parity harnesses requiring global serial order.
- Isolate all game/`horizon-bots` runs in `mktemp -d` with `HORIZON_NO_AUDIO=1` and `--offscreen`.
- Validate with `horizon-bots` load tests and `region_profile.rs`; skip trivial unit tests.

## Target Files
- `crates/horizon-client/src/game/runtime/regions.rs` (`Regions`, `region_threads_on`, `tick_world_regions`)
- `crates/horizon-client/src/game/runtime/region_cell.rs`, `region_map.rs`, `region_pool.rs`, `region_handoff.rs`, `region_arrivals.rs`, `region_players.rs`, `region_entities.rs`, `region_profile.rs`
- `crates/horizon-client/src/game/world/levels.rs` (`LevelRuntime` from Stage 05)
- `crates/horizon-bots/`

## Engineering Tasks
1. **Always-On `Region` Execution in `LevelRuntime`**
   - Replace the opt-in `HORIZON_REGIONS=1` split-from-main-thread design so every `LevelRuntime` always runs `1..N` `Region`s:
     - 1 player (single-player): 1 region (zero split/merge overhead).
     - 2–5 players (LAN): automatically splits into `1..5` regions once players exceed `MERGE_RADIUS + SPLIT_SLACK`.
     - 100–1000+ players (Dedicated): dozens/hundreds of independent regions across the dimension.
2. **O(1) `4×4`-Chunk Section Bucket Handoff**
   - Replace `split_level` / `absorb_region` repacking with section-bucketed storage (`SectionBucket` covering `4×4` chunks holding `Arc<Chunk>`s, local `BlockTicks`, `BlockEntities`, and local entity/player lists).
   - Splitting or merging a section between two regions becomes an **O(1) `HashMap::remove` + `insert` of a `SectionBucket`** at the tick boundary without scanning the whole level.
3. **Independent 50 ms Schedules & Lock-Free `RegionMailbox`**
   - Schedule regions on `horizon_threads::jobs` with independent 50 ms budgets so one lagging region never stalls neighboring regions.
   - Route cross-region interactions (players/entities crossing boundaries, projectiles, teleports, boundary redstone, raids, sleep status) through typed lock-free MPSC `RegionMailbox`es drained at region tick start.
   - Eliminate `land_level_residents` during normal gameplay (commands, chat, `/tp`, autosave via Stage 03, and join/leave all work asynchronously through mailboxes).

## Benchmarks (Before vs After)
```sh
cargo build --release -p horizon-game -p horizon-bots
# Measure MSPT (mean / p95 / p99) and TPS in an isolated mktemp -d server with:
#   - 1 player (overhead check vs baseline)
#   - 5 spread bots
#   - 50 spread bots
#   - 200+ spread bots (multiple regions and dimensions)
# Include region_profile metrics: split/merge ms, active regions, MSPT per region.
```

## Definition of Done
- `Region` is the sole default execution model in `LevelRuntime`; `land_level_residents` is removed from normal gameplay paths.
- `4×4` section split/merge completes in O(1) (`<0.2 ms`).
- `cargo check -p horizon-client` and `python3 tools/check_layers.py` pass cleanly.
- PR includes a **Before vs After** table for 1, 5, 50, and 200+ spread players plus split/merge timings.
