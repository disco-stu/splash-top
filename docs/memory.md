# Memory detail (`m`)

![memory detail view](memory.png)

The memory view explains where the server's RAM goes and which parts
live on RAM versus file/SSD. Sections: **RAM BUDGET**, **SOURCE: RAM <->
SSD**, **HOST (macOS)**. All values come from `GET /status`
(`memory_governor`, `streamed_experts`, `streamed_table`, `kv`, `disk`,
`state`, `weights`) plus macOS host telemetry.

## RAM BUDGET

The governor charges every RAM consumer against one limit; this section
shows the charge and who causes it.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `limit 25.7 GB` | hard RAM budget for the server's accounts | `memory_governor.limit_bytes` |
| `used 24.8 GB` | currently charged bytes | `memory_governor.charged_bytes` |
| `headroom 880.4 MB` | unreserved headroom; warn-colored below 1 GB | `memory_governor.headroom_bytes` |
| `pressure normal` | OS-level memory pressure | `memory_pressure` |
| stacked bar `[█░]` | each account's share of the limit, colored per account | `memory_governor.accounts[].current_bytes` |
| table `Area / Current / Limit / Share of budget` | per-account charge, per-account cap, share of the limit | `accounts[].current_bytes` / `.cap_bytes`; share = current / limit |
| `2 empty accounts: kv_staging, vision_arena` | accounts with neither charge nor cap, named in one line | derived from the accounts list |
| `Denied reservations: 34,768 · growth allowed: yes` | reservations the governor refused, and whether accounts may grow past their cap | `memory_governor.denied_reservations` / `.growth_allowed` |

Typical accounts: `experts` (MoE expert weights), `fixed` (embeddings,
states floor), `kv` (KV cache pages), `states` (engine states).

## SOURCE: RAM <-> SSD

For every streamed object: how much is resident in RAM, what the hit rate
is, and what the live file/SSD read rate is.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Experts (MoE) 7,895/10,240 resident in RAM` | expert layers resident vs. total | `streamed_experts.resident` / `.experts` |
| `arena 15.5 GB · staging 604.0 MB` | resident arena and staging buffer sizes | `streamed_experts.arena_bytes` / `.staging_bytes` |
| `RAM hits prefill 84.2% · decode 98.9% (rest from file/SSD)` | hit rate per phase | `streamed_experts.prefill.hit_rate` / `.decode.hit_rate` |
| `live: 438 MB/s` | current file/SSD read rate of expert streams | tool-side EMA of the delta of `streamed_experts.{prefill,decode}.read_bytes` |
| `cumulative reads 1.4 TB (prefill) · 10.2 TB (decode) · chunks 16/16` | bytes read since server start, per phase; chunk slots in use | `streamed_experts.{prefill,decode}.read_bytes`, `.chunks` / `.cap_chunks` |
| `Embeddings table 11.5 GB · RAM cache 208.7 MB · rows … · evictions …` | embedding table size, RAM cache, cached rows vs. capacity, evictions | `streamed_table.table_bytes` / `.cache_bytes` / `.cached_rows` / `.cache_capacity_rows` / `.evictions` |
| `RAM hits 94.3% / 78.2% · live: 0.0 MB/s` | embedding cache hit rates (prefill/decode) and live read rate | `streamed_table.{prefill,decode}.hit_rate`; rate = EMA of `streamed_table.read_bytes` delta |
| `KV cache RAM used 1.2 GB · pages 38 active, 3,310 cache, 269 free` | KV account charge and page census | `memory_governor.accounts[kv].current_bytes`, `kv.pages_active` / `.pages_cache` / `.pages_free` |
| `SSD spill 15.6 GB · 43,281 blocks · demotions … · copies …` | KV bytes on SSD, block count, and how they got there (demotions = evicted, copies = written through) | `disk.kv_bytes` / `.kv_blocks`, `disk.written_by.kv_demotions` / `.kv_copies` |
| `States RAM used 989.3 MB · 296 entries (1 in use) · SSD 5.9 GB · offloads 286 · disk hits 19` | engine states: RAM charge, entries, SSD bytes, offload/hit counters | `memory_governor.accounts[states].current_bytes`, `state.entries` / `.in_use` / `.disk_bytes` / `.offloads` / `.disk_hits` |
| `Weights in RAM · idle-release: off · restores 0` | weights residency; `released to SSD` / `restoring (RAM <-> SSD)` when idle release is active | `weights.released` / `.restoring` / `.idle_release_seconds` / `.restores` |

## HOST (macOS)

The server's view of the machine - useful to separate server memory from
OS memory pressure.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Process footprint 24.5 GB` | physical footprint of the server process | `memory_governor.host_telemetry.phys_footprint_bytes` |
| `compressed 1.6 GB · file-backed 2.1 GB · inactive 4.0 GB` | compressed, file-backed and inactive pages of the process | `host_telemetry.compressed_bytes` / `.file_backed_bytes` / `.inactive_bytes` |
| `swap 405.4 MB/1.0 GB` | host swap used/total | `sysctl vm.swapusage` |
| `file-cache floor 2.4 GB` | file-cache size the governor keeps at minimum | `host_telemetry.filecache_min_bytes` |
| `available 5.3 GB · reserve 2.1 GB · spare 3.8 GB` | host memory available, reserved and spare | `memory_governor.host_available_bytes` / `.host_reserve_bytes` / `.host_spare_bytes` |

## Reading it in practice

- `headroom` small + `denied reservations` climbing = the governor is
  squeezing accounts; watch which account's share grows in the table.
- A high `SSD spill` with a low `live` rate is idle disk pressure; a high
  `live` rate with decode hit < 100% means experts are being re-read from
  SSD on demand - compare with the disk rate in
  [system detail](system.md).
- `Weights released to SSD` after idle release explains a cold first
  request after idle time (`restores` counts them).