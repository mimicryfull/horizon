# Stage 05 — Decompose `struct Game`: `WorldServer` + Independent `LevelRuntime` + `PlayerStore`

**Status:** Open — ready to `/claim`.

## Goal
Break the primary single-threaded architectural blocker in Horizon — the monolithic `struct Game` with `enter_level` / `Parked` (sequential dimension swapping) and `as_guest` (sequential player swapping). After this stage, **every dimension (`Overworld`, `Nether`, `End`, `Extra`) ticks independently in parallel**, and players no longer swap exclusively into global `Game` fields.

## Constraints
- Keep all behavior identical (structural refactor); skip trivial unit tests.
- Compile cheaply with `cargo check -p horizon-client` after cohesive steps.
- Use `docs/architecture.md` to locate fields/functions rather than reading all of `game.rs` at once.
- Isolate any headless game run inside `mktemp -d` with `HORIZON_NO_AUDIO=1` and `--offscreen`.

## Target Files
- `crates/horizon-client/src/game.rs` (`struct Game`, `tick`, `tick_world`)
- `crates/horizon-client/src/game/world/levels.rs` (`struct Parked`, `enter_level`, `tick_server_body`)
- `crates/horizon-client/src/game/world/integrated.rs`, `server_travel.rs`
- `crates/horizon-client/src/game/network/lan_actions/turns.rs` (`as_guest`, `enter_guest`, `leave_guest`), `tick.rs` (`tick_guests`)

## Engineering Tasks
1. **Extract `LevelRuntime` and Remove `Parked` / `enter_level`**
   - Move everything currently listed in `struct Parked` (`levels.rs`: `world`, `streaming`, `locator`, `save`, `block_ticks`, `tick_chunks`, `tickets`, `terrain_tiers`, `random_tick_sections`, `postprocess_ready`, `portal_sections`, entity `JoinList`s, `mobs`, `hoppers`, `raiding`, `sculk`, `creaking`, `border`, `sleep_seen`, `lan_states`) into a self-contained `pub(super) struct LevelRuntime`.
   - Store all dimensions uniformly inside `WorldServer::levels`, ticking each via `(&mut LevelRuntime, &WorldShared)` without swapping into `Game`.
   - Hold only read-mostly or synchronized global state in `WorldShared`: `Arc<Resources>`, `Arc<PackResources>`, `Arc<RuleRegistry>`, atomic/RCU `game_time`/`day_time`/`weather`/`tick_rate`, and lock-free mailboxes for cross-dimension events (`PortalArrival`, `CrossDimTeleport`, `ScoreboardUpdate`, `ChatBroadcast`).
   - Run all active `LevelRuntime` ticks in parallel on `horizon_threads::jobs` (or scoped threads); drain cross-dimension mailboxes after the barrier in deterministic `Dim` order.
2. **Extract `PlayerStore` and Remove `as_guest` Swaps**
   - Move active player fields (`position`, `inventory`, `carried`, `craft_grid`, `container`, `mode`, `mining`, `cooldowns`, `using_item`, `shield_cooldown`, health/food/effects) into `struct PlayerState` stored in `PlayerStore` inside the player's current `LevelRuntime`.
   - Replace `as_guest` / `enter_guest` / `leave_guest` (`turns.rs`) with `(&mut LevelRuntime, &WorldShared, PlayerId)` (or a thin `PlayerCtx<'a>`).
   - Ensure the entire player tick hot path (`tick_guests`, movement, mining, combat, inventory, packets) runs with zero `GuestSwap`s.
3. **Separate `ClientView`**
   - Keep window/UI/camera/`Renderer`/input fields out of server-thread `WorldServer` so `LevelRuntime: Send` cleanly and dedicated/integrated servers never initialize client state.

## Benchmarks (Before vs After)
```sh
cargo run --release -p horizon-client-lib --example chunk_install_bench_game
cargo run --release -p horizon-client-lib --example entity_tick_bench
cargo run --release -p horizon-client-lib --example mob_tick_bench
```
- Also measure parallel Overworld + Nether ticking (isolated `mktemp -d` with `--offscreen` or `horizon-bots` across 2 dimensions): total tick time should approach `max(Overworld, Nether)` instead of `Overworld + Nether`.

## Definition of Done
- `Parked` and `enter_level` are removed; dimensions tick in parallel.
- `as_guest` / `GuestSwap` are removed from the player tick hot path.
- `cargo check -p horizon-client` and `python3 tools/check_layers.py` pass cleanly.
- PR includes **Before vs After** benchmarks including multi-dimension tick time.
