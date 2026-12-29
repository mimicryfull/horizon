# Stage 02 — Sharded Async Chunk Queue, Pre-Baked Metadata & Zero-Copy Local Transport

**Status:** Implemented on branch `perf/zero-single-thread-02-streaming-dag-local-handoff` (stacked on Stage 01).

## Goal
1. Replace the single `Mutex<BinaryHeap<Queued>>` in `streaming.rs` with a sharded priority `JobQueue` plus lock-free `Mailbox` fast-path and Stage 01 3×3 wave batching for `decorate`.
2. Pre-bake heightmaps, `RandomTickSections` masks, and portal section masks on background workers instead of scanning on the tick thread.
3. Add a **Zero-Copy `Arc<Chunk>` fast-path (`HZDC`)** between the integrated server and local window so single-player/host clients skip full chunk serialization, compression, and wire decoding.

## Target Files
- `crates/horizon-client-render/src/streaming.rs`, `streaming/job_queue.rs`
- `crates/horizon-client-render/src/chunk.rs`
- `crates/horizon-client/src/random_tick_sections.rs`, `portal_sections.rs`, `vanillagen.rs`
- `crates/horizon-client/src/lan/handoff.rs`, `lan/hub.rs`
- `crates/horizon-client/src/game/network/remote_chunks.rs`

## Engineering Tasks
1. **Sharded `JobQueue` & Lock-Free `Mailbox`**
   - Bucket `0` (`urgent`): `at.is_none()` and `Job::Save(..)` jobs.
   - Buckets `1..=16`: column-scoped jobs tiered monotonically by priority band.
   - Atomic `non_empty` bitmask, `total_len`, `save_count`, and `bucket_caps` so `Jobs::queued()` and empty `Mailbox` polls take zero locks.
   - Group unblocked decoration jobs by `decoration_wave(x, z)` while keeping `decoration_order.blocked_stored(...)` intact for deterministic order.
2. **Pre-Baked Chunk Metadata**
   - Add `Chunk::prebake_heightmaps`, `Chunk::prebake_section_masks`, `prebaked_random_ticks`, and `prebaked_portals` (cleared on `Chunk::set` and `Chunk::replace_blocks`).
   - Adopt `prebaked_random_ticks` in `RandomTickSections::Cached::refresh` on first admission.
   - Add dedicated `PortalSections::get_nether_portal` / `seed_prebaked` without affecting generic `PortalSections::get` (used by sculk/dripleaf/end gateways).
   - Populate exact predicates in `VanillaTerrain::assemble` and invoke pre-baking on workers in `finish` / `prepare_loaded`.
3. **Zero-Copy Local Chunk Transport (`HZDC`)**
   - Add bounded `offer_direct` / `take_direct` registry (`DIRECT_CAP = 8192`) and 12-byte `HZDC` stub codec in `lan/handoff.rs`.
   - In `lan/hub.rs::update_chunks_in`, bypass `ChunkEncoder::warm` / `bodies_sending` / `chunk_ref` for eligible local memory guests, scanning only real block entities and sending the `HZDC` stub.
   - In `remote_chunks.rs::column_with_scratch`, take the offered `Arc<Chunk>` and clone its `Vec<Arc<Section>>` (CoW-safe via `Arc::make_mut` on edits), handling Nether/End `min_y` padding cleanly.

## Benchmarks & Oracle
```sh
cargo run --release -p horizon-client-render --example streaming_bookkeeping_bench
cargo run --release -p horizon-client-lib --bin chunk_install_bench
# With prepared .local/horizon-client/26.4.1:
cargo run --release -p horizon-client-lib --example streaming_churn_bench
cargo run --release -p horizon-client-lib --example gen_light_bench -- \
  .local/horizon-client/26.4.1 --seed 12345 --radius 12 --threads 1,4,8 --json
```
- **Oracles:** `streaming_bookkeeping_bench` `state_hash=b3c0210e2493b2e3`, all 3 `chunk_install_bench` `state_hash` values, `streaming_churn_bench` `hash=4d14af4baa0771d5`, and `gen_light_bench` `checksum=52471b1e2dcf55aa` across `1, 4, 8` threads — all **100% identical** to `main`.

## Verified Results (`--release`, Stacked Stage 01+02 vs `main`)
- `streaming_bookkeeping_bench`: `2.295 → 2.093 ms/round` (**-8.8%**).
- `streaming_churn_bench`: `join` `32,094 → 30,782 ns` (**-4.1%**), `leave` `30,598 → 30,096 ns` (**-1.6%**), `teleport` `169,418 → 157,370 ns` (**-7.1%**), `ticket` `55,446 → 55,565 ns`, `unload` `83,685 → 79,095 ns` (**-5.5%**).
- `gen_light_bench --seed 12345 --radius 12 --threads 1,4,8`:
  - `1 worker`: `1.50 → 1.44 s` (`352.9 → 367.6 cols/s`, **+4.2%**)
  - `4 workers`: `0.41 → 0.39 s` (`1286.8 → 1345.9 cols/s`, **+4.6%**)
  - `8 workers`: `0.31 → 0.27 s` (`1719.5 → 1972.3 cols/s`, **+14.7%**, `cpu_s` `-14.2%`, `coordinator_s` `-13.3%`, `generate` `1.43 → 1.16 ms`, `decorate` `1.38 → 1.25 ms`, `light` `0.26 → 0.22 ms`, `finish` `0.05 → 0.07 ms` from pre-baking)

## Open Follow-Ups (Optional)
- Switch nether-portal callers in `game/blocks/nether_portal.rs` from `sections.get(...)` to `sections.get_nether_portal(...)`.
