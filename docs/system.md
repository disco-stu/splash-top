# System detail (`y`)

![system detail view](system.png)

The system view measures the **host**, not the server: CPU, disk I/O,
host memory and GPU, each with a sparkline history. It renders even while
the server is down, because none of it depends on `/status`. Sections:
**CPU & LOAD**, **DISK I/O**, **HOST MEMORY**, **GPU**.

All sampling is sudo-free except the GPU.

## CPU & LOAD

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `CPU 12.4% busy` | total busy percentage; warn above 85% | `host_statistics()` CPU-load ticks, delta between samples |
| `user 9.1% · sys 3.3%` | split of the busy time | same sample |
| `10 cores` | logical core count | `host_processor_info`-style tick scaling |
| `Load 3.02 (1m) · 2.71 (5m) · 2.24 (15m)` | load averages | `os.getloadavg()` |
| `History ▁▂▅█ … peak 22%` | busy-percentage history (240 samples) + peak | tool-side history of the busy delta |

## DISK I/O

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Read 373 MB/s · Write 0.0 MB/s` | current read/write rate of the block storage | `ioreg` `IOBlockStorageDriver` byte counters, delta per poll |
| `Since boot R 16.1 TB · W 164.1 GB (expert streams from the SSD show up here)` | cumulative totals since boot | same counters, absolute values |
| `Read` / `Write` sparklines | rate histories (240 samples) | tool-side history |

This is also where MoE expert streams from the SSD surface: the rate
spikes while the server re-reads experts that are not resident in RAM
(see [memory detail](memory.md)).

## HOST MEMORY

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Free 166.0 MB · active 4.0 GB · inactive 4.0 GB` | VM page census | `vm_stat` |
| `Wired 23.8 GB · compressor 1.8 GB` | wired pages and compressed-memory pool | `vm_stat` |
| `Swap 405.4 MB/1.0 GB` | swap used/total | `sysctl vm.swapusage` |
| `Paging pagein 25/s · pageout 0/s · swapin 0/s · swapout 0/s` | per-second page/swap activity | `vm_stat` counters, delta per poll |
| `Swap-out` sparkline | swapout-rate history | tool-side history |

Sustained `pageout`/`swapout` while the server is busy means the machine
is memory-bound; compare with the host line in
[memory detail](memory.md).

## GPU

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `GPU sudo required` | no GPU sample without root | - |
| `100% residency · frequency 947 MHz` + history | GPU residency and clock, with history | `powermetrics --samplers gpu_power` (needs sudo) |
| unparsed `powermetrics` output | output arrived but did not parse | shown verbatim for debugging |
| `DRAM bandwidth is not exposed on macOS without private APIs; the disk I/O and SSD expert-stream rate above are the observable proxies.` | limitation note | - |

Run with `sudo` to enable the GPU sample:

```bash
sudo splash-top
```

True DRAM bandwidth is not available on macOS without private IOReport
APIs; disk I/O plus the SSD expert-stream rate (memory view) are the
observable proxies for memory traffic.