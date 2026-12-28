# Main view

![splash-top main view](main.gif)

The main view answers three questions at a glance: what is the server
doing, what are the connected agents asking it to do, and how does the
machine react. It polls `GET /status` of the Splash server every interval
(default 1 s, `+`/`-` changes it between 0.3 and 10 s); host metrics are
sampled in parallel and render even while the server is down.

Panels, top to bottom: title bar, **RUNTIME**, **SESSIONS**, **SYSTEM**,
**QUEUE & CONNECTIONS**, **MEMORY & CACHE**, footer. Panels that do not fit
the terminal height are dropped in that order and named in a
`... hidden (terminal too small)` line.

## Title bar and header

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `READY` / `LOADING` | server answers and is ready, or still loading weights | `status.ready` |
| `STARTING (phase)` / `RECOVERING` / `SERVER FAILED` / `DISCONNECTED` / `AUTH FAILED` | server unreachable; phase from the serve record (`phase`) | serve record, HTTP error class |
| clock (right) | local time of the draw | - |
| `●` state dot | same state as the title bar, colored | derived |
| model | model the server runs | `instance.model` |
| base URL | what the tool polls | CLI/env (`--url`, `--host`, `--port`, `$SPLASH_PORT`) |
| `up 1d 18:38` | server uptime | `now - instance.started_at` |
| `PID` | server process id | `instance.pid` |
| `schema 8` | `/status` schema version | `schema_version` |
| `key auto` | API key was discovered from the server process | key source = auto |
| `⚠` line | key rejected or server unreachable, with reason | HTTP 401/403, connection error |

## RUNTIME

Throughput and latency of the engine, i.e. how fast tokens are produced
right now and how the tail percentiles look.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Decode  40.8 tok/s (avg 47.4)` | tokens/s of the current decode batch, plus the running average | `metrics.current_decode_batch.tokens_per_second` (only when `valid`), `metrics.decode_tokens_per_second` |
| `batch width 4` | requests decoded together in the current batch | `current_decode_batch.width` |
| `Prefill 264.9 tok/s (avg 388.1)` | prompt-processing rate of the current prefill batch + average | `metrics.current_prefill_batch.tokens_per_second`, `metrics.prefill_tokens_per_second` |
| `Draft acceptance 59.2% (407,042/687,303 tokens)` | share of speculative draft tokens that were accepted, cumulative | `metrics.draft_acceptance_rate`, `accepted_draft_tokens` / `drafted_tokens` |
| `TTFT p50 / p95` | time to first token, percentiles | `metrics.ttft_ms.p50` / `.p95` |
| `ITL p50 / p95` | inter-token latency, percentiles | `metrics.itl_ms.p50` / `.p95` |
| `Prefix cache 86.8% blocks · 97.9% tokens · N tokens reused` | prefix-cache hit rate on blocks and on tokens, reused token count | `cache.hit_rate`, `cache.token_hit_rate`, `cache.reused_tokens` |
| `Decode history ▁▂▅█ … 112 tok/s peak` | sparkline of the per-poll decode rate (240 samples) + peak | tool-side history of `current_decode_batch.tokens_per_second` |

## SESSIONS

One row per active inference request. The server keeps no session names:
every active request is one turn of whatever agent sent it (claude,
opencode, codex, hermes, pi), and sessions are anonymous to the server.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Active sessions: N` | number of running requests | `len(active_requests)` |
| `lanes` | decode lanes in use | `state.active_lanes` |
| `waiting` | requests waiting for admission or frontend slots | `admission.waiting + frontend.waiting` |
| `ID` | request id | `active_requests[].id` |
| `PHASE` | `prefill`, `decode` or a waiting phase | `active_requests[].phase` |
| `PRIORITY` | scheduler priority | `active_requests[].priority` |
| `PROMPT` | prompt tokens | `active_requests[].prompt_tokens` |
| `GEN/MAX` | generated vs. requested max tokens | `generated_tokens` / `max_new_tokens` |
| `PROGRESS ▓░ 14%` | generated / max as a bar | derived |
| `AGE` | time since the request started | `active_requests[].age_ms` |
| `TOK/S` | live per-session rate: generation rate during decode, prompt rate during prefill | tool-side EMA (0.6 old / 0.4 new) of the per-poll delta of `generated_tokens` / `prompt_processed` |
| `CTX%` | context used vs. the per-request limit | `(prompt_tokens + generated_tokens) / maximum_context_tokens` |
| `KV` | KV residency mode of the request | `active_requests[].kv_mode` |

`TOK/S`, `CTX%`, `PRIORITY` and `KV` are optional columns: on narrow
terminals they drop out in that order so the fixed columns never compress.

## SYSTEM

Host values only - no server involvement - so this panel keeps working
while the server is down.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `CPU 12%` + sparkline | total busy percentage + short history | `host_statistics()` CPU load ticks, delta per poll |
| `(u 8 · s 4)` | user vs. system share of the busy time | same sample |
| `load 3.98 2.67 1.92` | 1/5/15-minute load average | `os.getloadavg()` |
| `GPU` | residency % and frequency, or why not | `powermetrics --samplers gpu_power` (needs sudo); otherwise `sudo required` |
| `Disk R 1.4 GB/s · W 0.0 MB/s` + sparkline | read/write rate of the block storage | `ioreg` `IOBlockStorageDriver` byte counters, delta per poll |
| `since boot R 15.8 TB · W 163.0 GB` | cumulative totals | same counters, absolute values |
| `RAM wired 24.1 GB · compressor 1.8 GB` | wired memory and compressed memory | `vm_stat` |
| `swap 405.4 MB/1.0 GB` | swap used / total | `sysctl vm.swapusage` |
| `pageout 0/s · swapout 0/s` | paging activity rates | `vm_stat` counters, delta per poll |

## QUEUE & CONNECTIONS

How loaded the admission path, the HTTP frontend and the scheduler are.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Frontend active 0/4` | active vs. preparation capacity of the HTTP frontend | `frontend.active` / `frontend.preparation_capacity` |
| `Connections 2/96` | active vs. capacity of HTTP connections | `http.connections.active` / `.capacity` |
| `Scheduler queued 0 · prefill 0 · decode 1` | scheduler state counts | `scheduler.queued` / `.prefilling` / `.decoding` |
| `Admission waiting 0 (memory 0 · concurrency 0)` | requests waiting for memory or concurrency slots | `admission.waiting_memory` / `.waiting_concurrency` |
| `Requests 333 sent · 331 done · 0 failed · 1 cancelled · 0 timed out` | cumulative request counters | `requests.submitted` / `.completed` / `.failed` / `.cancelled` / `.timed_out` |
| `Transport pending 1/32` | pending vs. limit of the transport queue | `transport.pending` / `.pending_limit` |
| `Restarts 0` | engine restarts | `transport.restarts` |
| `Metal healthy` | Metal backend health | `metal.healthy` |

## MEMORY & CACHE

Compact summary of the memory situation; the `m` detail view explains
every number in depth.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Metal 23.8 GB current · peak 24.7 GB · budget 25.7 GB` + bar | current/peak GPU-managed memory vs. the hard budget; bar turns warn above 95% | `memory_actual.current_bytes` / `.peak_bytes`, `memory_plan.budget.hard_budget_bytes` |
| `RAM budget experts 16.2 GB · fixed 6.5 GB · kv 1.2 GB · states 989.3 MB · headroom 880.4 MB` | the four largest RAM accounts and the unreserved headroom | `memory_governor.accounts` (top 4 by `current_bytes`), `.headroom_bytes` |
| `Experts 7,895/10,240 in RAM · decode hit 98.9% · file/SSD 617 MB/s` | MoE experts resident in RAM, decode hit rate, live SSD read rate | `streamed_experts.resident` / `.experts`, `.decode.hit_rate`; rate = tool-side EMA of the cumulative `read_bytes` delta |
| `KV/SSD 20 active · 3,289 cache · spill 15.6 GB` | KV pages in RAM / in cache / spilled to SSD | `kv.pages_active` / `.pages_cache`, `disk.kv_bytes` |
| `Disk cache 21.5 GB · states on SSD 5.9 GB` | disk cache usage, state objects on SSD | `disk.used_bytes`, `state.disk_bytes` |
| `System pressure normal · thermal nominal · GPU share 100% · weights loaded` | pressure/thermal state, GPU share, weights residency | `memory_pressure`, `thermal_state`, `gpu_share.percent`, `weights.released` / `.restoring` |
| `Host swap 405.4 MB/1.0 GB · compressed 1.6 GB · file-backed 2.1 GB · available 5.3 GB` | macOS host memory context | `sysctl vm.swapusage`, `memory_governor.host_telemetry`, `.host_available_bytes` |

## Footer

Key list on the left; on the right the time of the last successful poll
(`update HH:MM:SS`), the current interval and a `PAUSE` marker while the
view is frozen with `p`.

## Derivation notes

- **Rates** (disk, expert/SSD reads, per-session tok/s) are not reported by
  the server: the tool diffs the cumulative counters between polls and
  smooths with an EMA (0.6 old, 0.4 new), so they lag a fraction of the
  interval and smooth out spikes.
- **Histories** (sparklines) keep 240 samples, one per poll.
- **Session tracking** resets when the server restarts (detected via a
  changed `instance.id`); see [session detail](sessions.md) for the
  finished-turn history and its caveats.