# Stage 03 — Non-Blocking CoW (`Arc`) Async Persistence

**Status:** Open — ready to `/claim`.

## Goal
Eliminate p99/max tick spikes during autosave, chunk unloads, and world saves (single-player and 1000-player servers alike) by taking instant **Copy-on-Write (`Arc`) snapshots** on the tick thread and performing all NBT encoding, compression, and disk writes on background I/O workers.

## Constraints
- Keep 100% compatibility with Anvil region files and `horizon-chunk-native`.
- Preserve guaranteed flush on shutdown, idle dimension unload (`close_idle_levels`), and crash `emergency_save` (`integrated.rs`).
- Keep `#![forbid(unsafe_code)]` and `docs/layers.md` boundaries (`python3 tools/check_layers.py`).
- Validate with the `--release` benchmarks below (focus: tick-thread stall ms / p99 and write throughput); skip trivial unit tests.

## Target Files
- `crates/horizon-client/src/game/world/saving.rs`, `autosave.rs`, `persist.rs`
- `crates/horizon-client/src/save.rs` (`SaveDir`, writer threads)
- `crates/horizon-client-render/src/chunk.rs` (`Chunk`, `Arc<Section>`)
- `crates/horizon-world/src/region.rs`, `crates/horizon-chunk-native/src/`
- `crates/horizon-threads/src/jobs.rs`

## Engineering Tasks
1. **Instant CoW Snapshots (`saving.rs`, `autosave.rs`, `save_chunks_eagerly`)**
   - Remove synchronous NBT encoding, `BlockEntity` serialization, and chunk compression from the tick thread.
   - Build a lightweight immutable `ChunkSaveSnapshot`:
     - Clone `Arc<Section>` pointers (O(1) refcount bump; subsequent block edits trigger `Arc::make_mut` only on edited sections).
     - Capture compact metadata (block entities, scheduled ticks, chunk entities) without building full `Tag` NBT trees on the tick thread.
   - Send snapshot batches through a bounded backpressure queue so slow disks cannot exhaust RAM while normal autosaves never stall the tick.
2. **Two-Stage Parallel Encode & Sharded Region Writer**
   - **Stage A — Parallel Encode + Compress:** run snapshot → NBT/native bytes + compression (zlib/lz4/zstd) on `horizon_threads::jobs` (`Class::Far`, or `Urgent` on shutdown).
   - **Stage B — Sharded Region File Writer (by `(rx, rz)`):** write compressed chunks to each `.mca` / native sector store independently with no global mutex across all regions.
   - Track monotonic `save_seq` per chunk so an older queued snapshot can never overwrite a newer one.
3. **Guaranteed Synchronous Flush**
   - On world exit, dimension unload (`close_idle_levels`), or `emergency_save`, drain all in-flight batches within the existing timeout deadline.

## Benchmarks (Before vs After)
```sh
cargo run --release -p horizon-client-lib --example autosave_bench
cargo run --release -p horizon-client-lib --example level_save_bench
cargo run --release -p horizon-client-lib --example save_batch_bench
cargo run --release -p horizon-world --example region_save_bench
```

## Definition of Done
- `cargo check -p horizon-world -p horizon-chunk-native -p horizon-client-lib -p horizon-client` passes cleanly.
- `python3 tools/check_layers.py` passes.
- PR includes a **Before vs After** benchmark table highlighting tick-thread stall reduction during autosave.
