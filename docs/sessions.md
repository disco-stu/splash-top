# Session detail (`s`)

![session detail view](sessions.png)

The session view goes one level deeper than the main view's SESSIONS
panel: per-session rates and ETAs, the internals of the queue and
scheduler, the KV spill machinery, and a history of turns that finished
while the tool was running. Sections, top to bottom: **ACTIVE SESSIONS**,
**HISTORY**, **QUEUE & SCHEDULER**, **KV SPILL & CACHE**.

## ACTIVE SESSIONS

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Active 2 · 29.8 tok/s total` | number of running requests and the sum of their live rates | `len(active_requests)`; sum of per-session EMA rates |
| `context load 0.1%` | all active contexts vs. the per-request limit | `(Σ prompt + generated) / maximum_context_tokens` |
| `KV ~7.5 MB` | estimated KV bytes of all active contexts | context tokens × KV bytes per token from `memory_plan.model.kv_page_bytes / kv_page_tokens` |
| `PROC 100%` | how much of the prompt has been processed | `prompt_processed / prompt_tokens` |
| `ETA 1:10` | remaining decode time at the current rate | `(max_new_tokens - generated_tokens) / rate`, decode phase only |
| `KV 3.8 MB` | per-session KV estimate, or `kv_mode` when the size is not derivable | same per-token KV size as above |

The remaining columns (ID, PHASE, PROMPT, GEN/MAX, PROGRESS, TOK/S, CTX%,
AGE) match the main view; see [main view](main-view.md#sessions).

## HISTORY

Turns that finished while the tool was running - the server reports no
history of its own, so this list is assembled tool-side.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Since tool start 15 completed · 0 cancelled · 0 failed · 0 timed out` | counter deltas since the tool started | delta of `requests.completed` / `.cancelled` / `.failed` / `.timed_out` |
| `ID` | request id of the finished turn | tracked from `active_requests` |
| `DURATION 55s` | wall time from first sight to disappearance | `last poll ts - first poll ts`; approx. ±1 poll interval |
| `PROMPT` / `GEN/MAX` | prompt tokens and generated/max tokens at the last poll before it ended | last tracked values |
| `STATUS` | end status | correlated from the same-poll counter deltas: completed only when only `completed` moved; cancelled/failed/timed out win over completed; several turns ending in one poll stay ambiguous |

Caveats, by design:

- Only turns that end **while the tool runs** appear; nothing is read from
  the server's history.
- Durations carry poll jitter (±1 interval) because the end is detected at
  the poll that notices the disappearance.
- The list is capped at 50 entries and resets when the server restarts
  (changed `instance.id`).
- The list grows into the rows the other sections leave; on small terminals
  it shrinks or reports that there is no space.

## QUEUE & SCHEDULER

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Scheduler queued 0` | requests waiting for a slot | `scheduler.queued` |
| `waiting resources / prefix / mask / terminal` | why they wait | `scheduler.waiting_resources` / `.waiting_prefix` / `.waiting_mask` / `.terminal` |
| `prefilling 0 · decoding 2` | currently running phases | `scheduler.prefilling` / `.decoding` |
| `prefill batches 558 (928,711 rows)` | cumulative prefill batches and rows | `scheduler.prefill_batches` / `.prefill_rows` |
| `decode batches 189,130 [2 181,130 4 8,000]` | cumulative decode batches, then the breakdown by batch width | `scheduler.decode_batches`, `scheduler.decode_batches_by_width` |
| `Admission waiting 0 (memory 0 · concurrency 0)` | admission queue split by reason | `admission.*` |
| `oldest wait 0ms · stalled 0ms` | how long the oldest waiter has waited, and stalled time | `admission.oldest_wait_ms` / `.stalled_wait_ms` |
| `Engine queue p50 ≤10ms · p95 ≤5.0s (cumulative 343 requests)` | percentiles of the engine-internal queue wait | cumulative histogram `latency.native_queue`: the bucket bound the cumulative count reaches at p50/p95; `≤` because a histogram only gives bounds |
| `Prefill causes group_pass 7,031 lanes` | why prefill units exist (lane causes) | `scheduler.prefill_unit_causes[].lanes` |

## KV SPILL & CACHE

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `Requests 302 resident · 43 spilled · 0 converted` | KV requests fully in RAM / spilled to SSD / converted format | `kv_spill.requests.resident` / `.spill` / `.converted` |
| `refused quota 0 · waiting quota 0` | quota pressure on the spill path | `kv_spill.requests.refused.quota`, `.waiting_quota` |
| `Pages 0 spilled (0 B) · write-through 6,411 (2.3 GB, in flight 0) · moves 681 · unspills 178` | spilled pages and bytes, write-through volume, spill/unspill moves | `kv_spill.pages.*`, `.write_through.*`, `.spill_moves`, `.unspills` |
| `Prefix cache 87.2% blocks · 97.9% tokens · hits/cold misses · reused/deduplicated` | prefix-cache effectiveness, cumulative | `cache.hit_rate` / `.token_hit_rate` / `.hits` / `.cold_misses` / `.reused_tokens` / `.deduplicated_kv_tokens` |
| `Tokenizer cache 16 entries (15.0 MB) · hits/misses · tokens reused` | tokenizer result cache | `tokenizer_cache.*` |
| `Draft context 398,048 rows avoided · materialized · resets` | speculative-context bookkeeping | `draft_context.avoided_rows` / `.materialization_rows` / `.resets` |
| `State 291 entries · 1 in use · 2 lanes` | engine state objects | `state.entries` / `.in_use` / `.active_lanes` |

## Reading it in practice

- A rising `spilled` count with a healthy `headroom` means KV pressure but
  working spill; compare with the SSD read rate in
  [memory detail](memory.md).
- `waiting resources` climbing while `decode` stays low usually means the
  admission gate (memory or concurrency), not the engine.
- `TOK/S` per session is the most stable single-session number; the total
  line sums the per-session EMAs, so it moves smoother than any single row.