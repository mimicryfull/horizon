# Stage 08 — Unified Priority Work-Stealing Scheduler & Parallel Frame Helpers

**Status:** Open — ready to `/claim`.

## Goal
Unify Stages `01..07` under a **single adaptive work-stealing scheduler** (`horizon-threads::jobs` + `parallel.rs`) with strict `P0..P4` priority classes so that:
- In **Client / LAN Host mode**: every CPU core stays utilized while Render Thread (`P0`) and Frame Helpers (`P1`: culling, particles, animations) never starve, keeping p99 FPS smooth.
- In **Dedicated Server mode (`--dedicated`)**: `P0/P1` are disabled and **100% of CPU cores** dynamically balance across Simulation (`P2`), Chunk Gen DAG (`P3`), Network Workers, and Async I/O (`P4`).

## Constraints
- Eliminate oversubscription (total active CPU-bound threads <= `available_parallelism()`).
- Isolate all game runs in `mktemp -d` with `HORIZON_NO_AUDIO=1` and `--offscreen`.
- Skip trivial unit tests; validate with the final end-to-end benchmark suite below.

## Target Files
- `crates/horizon-threads/src/jobs.rs`, `server_core.rs`, `sizing.rs`
- `crates/horizon-client/src/parallel.rs` (`frame_pool`, `hand_to_frames`, `Auto`)
- `crates/horizon-client-render/src/gfx/` (`cull`, `occlusion`, `upload`), `particles.rs`, `block_entity_render.rs`
- `crates/horizon-client/src/mobs/anim.rs`, `body_anim.rs`
- `crates/horizon-client/src/game/world/integrated.rs`

## Engineering Tasks
1. **Unified `P0..P4` Priority Hierarchy (`horizon-threads::jobs`)**
   - **P0 (Dedicated Render Thread, windowed only):** never shares a core with background `P3/P4` work.
   - **P1 (`Class::Frame`):** short 0.2–1 ms bursts (culling, particles, animations) that preempt free workers immediately.
   - **P2 (`Class::Sim`):** region tick phases (Phase A Compute, Phase B 4-color commit, network delta fan-out).
   - **P3 (`Class::NearGen`):** Async Chunk DAG (Proto, 3×3 wave decorate, Light, Meshing) near players.
   - **P4 (`Class::Background`):** Far LOD and CoW autosave encode/compress; capped at `max(1, N - 2)` workers so `P1/P2/P3` always start immediately.
   - Delegate `parallel.rs` directly into `horizon_threads::jobs` instead of maintaining a duplicate pool.
2. **Parallel Client Frame Helpers (`P1`)**
   - Move section/entity frustum & occlusion culling (`gfx/cull`, `entity_cull`), particle ticks (`particles.rs`), and mob/block-entity animation prep (`mobs/anim.rs`, `block_entity_render.rs`) onto `P1` work-stealing batches (respecting `HORIZON_SERIAL_FRAME=1` fallback).
   - Keep Render Thread (`P0`) focused on command recording and `wgpu::Queue::submit`.
3. **Adaptive `Client` vs `Dedicated` Profiles**
   - **Client (Single Player / LAN Host):** reserve core for `P0`, enable `P1`, use `LocalZeroCopy` for local window + `NetworkSharded` for LAN guests (seamless toggle on Open to LAN).
   - **Dedicated (`--dedicated`):** disable `P0/P1`, give all `N` hardware threads to `P2/P3/P4`.

## Benchmarks (Final End-to-End Validation)
```sh
cargo run --release -p horizon-client-render --example frustum_cull_bench
cargo run --release -p horizon-client-render --example entity_cull_bench
cargo run --release -p horizon-client-render --example particle_tick_bench
cargo run --release -p horizon-client-render --example block_entity_prep_bench

SCRATCH=$(mktemp -d)
HORIZON_HOME="$SCRATCH/home" XDG_DATA_HOME="$SCRATCH/data" XDG_CONFIG_HOME="$SCRATCH/cfg" \
  HORIZON_NO_AUDIO=1 cargo run --release -p horizon-game -- \
  --game-dir "$SCRATCH/game" --resources .local/horizon-client/26.4.1 --offscreen --benchmark standard
```
- Capture the full summary across 4 scenarios: (1) Single-player local (FPS mean/p99, chunks/s, heavy-base MSPT, autosave stall), (2) 2–5 player LAN, (3) 50–200+ spread bots (Dedicated), (4) 50+ clustered bots (Dedicated).

## Definition of Done
- Single priority pool governs `Frame`, `Sim`, `Gen`, `Net`, and `Save` with zero oversubscription.
- `cargo check --workspace` and `python3 tools/check_layers.py` pass cleanly.
- PR includes the **Baseline (pre-Stage 01) vs Final (post-Stage 08)** comparison table across all key benchmarks.
