# Stage 04 — Unified `ClientLink` & Parallel Network Fan-Out (`tick_lan`)

**Status:** Open — ready to `/claim`.

## Goal
Move network fan-out (`tick_lan`: entity tracking diff, chunk-subscribed broadcast, packet encoding, compression, and inbound decoding + stateless anticheat checks) off the server tick thread into a **Parallel Network Worker Pool**, unified behind a single `ClientLink` abstraction for 1 local player (Zero-Copy from Stage 02), 2–5 LAN guests, and 1000+ dedicated players.

## Constraints
- Preserve Minecraft protocol 779 compatibility (`horizon-protocol`) and strict per-connection FIFO packet ordering (`ConnId`).
- Keep `#![forbid(unsafe_code)]` and `docs/layers.md` boundaries (`python3 tools/check_layers.py`).
- Validate with the `--release` benchmarks below (plus share of `tick_lan` on the server thread); skip trivial unit tests.

## Target Files
- `crates/horizon-client/src/lan/hub.rs` (`Hub::tick`, `Hub::poll`, `Hub::tick_level`, `Hub::poll_region`)
- `crates/horizon-client/src/lan/chunks.rs`, `chunk_cache.rs`, `chunk_watch.rs`
- `crates/horizon-client/src/lan/entity.rs` and `crates/horizon-client/src/lan/entity/` (`cells.rs`, `runs.rs`, `slab.rs`, `send_bench.rs`)
- `crates/horizon-client/src/lan/tracking.rs`, `conn.rs`, `anticheat.rs`
- `crates/horizon-client/src/game.rs` (`tick_lan_packets`, `tick_lan`)
- `crates/horizon-client/src/game/network/lan_entities.rs`

## Engineering Tasks
1. **Unified `ClientLink` + Append-Only `TickDelta`**
   - Decouple simulation change collection from wire serialization:
     - During a tick, simulation appends compact deltas (changed blocks per chunk, updated entity states, level/entity events, sounds/particles) into per-chunk / per-level append-only `TickDelta` buffers.
     - `ClientLink` supports `LocalZeroCopy` (local window reads `Arc<Chunk>` + `TickDelta` directly, zero serialization) and `NetworkSharded` (publishes `Arc<TickDelta>` to Network Workers).
2. **Chunk-Subscribed Broadcast Lists**
   - Maintain a compact subscriber list per chunk (`SmallVec<[ConnId; 8]>` or index in `chunk_watch.rs`), updated only when a player crosses a chunk boundary, replacing O(players × changed_blocks) scans on the tick thread.
   - Network Workers filter block changes, block-entity updates, and chunk events strictly for their owned players' chunks.
3. **Sharded Network Worker Pool (`ConnId % N`)**
   - Move `Hub::tick`, entity tracking diffs (`lan/entity.rs`), `ChunkDataPacket` encoding/caching (`chunk_cache.rs`), packet serialization, and zlib compression onto sharded Network Workers:
     - Each worker exclusively owns connections matching `ConnId % num_net_workers`, avoiding per-connection mutexes and preserving FIFO ordering.
     - At tick end, the simulation publishes `Arc<TickDelta>` plus an immutable entity-position snapshot and immediately moves on.
   - Decode inbound packets, framing, and stateless `horizon-anticheat` checks on those same workers, pushing `Vec<DecodedPlayerAction>` into a lock-free queue for the next tick.

## Benchmarks (Before vs After)
```sh
cargo run --release -p horizon-client-lib --example lan_entity_bench
cargo run --release -p horizon-client-lib --example chunk_encoding_bench
cargo run --release -p horizon-client-lib --example chunk_send_bench
cargo run --release -p horizon-client-lib --example compression_pool_bench
```

## Definition of Done
- `cargo check -p horizon-protocol -p horizon-anticheat -p horizon-client-lib -p horizon-client` passes cleanly.
- `python3 tools/check_layers.py` passes.
- PR includes a **Before vs After** benchmark table plus measured `tick_lan` share on the server thread (target: `<5%` of prior cost).
