# Config detail (`c`)

![config detail view](config.png)

The config view pairs **how the server was started** with **how its
configured limits are being used**. The two sections degrade
independently: launch parameters come from the process command line,
limits from `GET /status`, so the view still opens while the server is
unreachable. Sections: **LAUNCH**, **LIMITS & USAGE**.

## LAUNCH

Parsed from the server process's command line (`ps -p <pid> -o
command=`; the pid comes from the serve record and is cached until the
server restarts), so the values reflect exactly what Splash-M1 passed to
the engine - not what `/status` claims.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M` | model the server was started with | `--model` on the command line |
| `serve port 8000 · bind 0.0.0.0 · allowed-host lisa.local` | listen port, bind address, allowed Host header | `--port`, `--host`, `--allowed-host` |
| `options expert-file-cache on · idle-release off` | expert file cache and idle release flags | `--expert-file-cache`, `--idle-release` |
| `engine Splash-M1 1.9.1-m1.1` | engine version | serve record / command line |
| `launch parameters unavailable` | no serve record or `ps` failed | - |

Parsing handles spaces in paths (a value runs until the next `--`) and
tells `--host` apart from `--allowed-host`.

## LIMITS & USAGE

Each configured limit next to its live usage, so a flag and its effect
sit on one line.

| Displayed | Meaning | Source |
|-----------|---------|--------|
| `memory limit 25.7 GB · charged 24.6 GB · headroom 1.1 GB` + bar | governor budget, charge and headroom; bar warn above 95% | `memory_governor.limit_bytes` / `.charged_bytes` / `.headroom_bytes` |
| `batch max width 4 · decode width 2` | configured maximum decode batch width vs. current width | `memory_plan.budget.maximum_batch_width`, `metrics.current_decode_batch.width` |
| `connect capacity 96 · active 3` | HTTP connection capacity vs. active | `http.connections.capacity` / `.active` |
| `context max 1,048,576 tokens · largest active 463 (0.0%)` | per-request context limit vs. the largest active request | `maximum_context_tokens` (or `capabilities.max_context_tokens`), max of `prompt_tokens + generated_tokens` over `active_requests` |
| `experts file-cache on · decode hit 98.9% · SSD 686 MB/s` | the `--expert-file-cache` flag vs. its live effect: decode hit rate and SSD read rate | launch flag, `streamed_experts.decode.hit_rate`, EMA of `streamed_experts.*.read_bytes` delta |
| `idle release off · weights loaded` | the `--idle-release` flag vs. the current weights state | launch flag, `weights.released` / `.restoring` |
| `server unreachable - limits come from /status` | status side missing; launch side still shown | - |

## Reading it in practice

- `decode width` pinned at `max width` with a high `charged/limit` ratio
  means the batch is the throughput lever; a low ratio with queued
  requests means admission, not the batch, is the limit.
- `connect active` near `capacity` means new agents will be refused until
  connections free up.
- `experts file-cache off` with a high SSD rate in the same row shows what
  turning the flag on would save; compare with
  [memory detail](memory.md).
- `idle release on` + `weights released` explains slow first tokens after
  idle periods (weights come back from SSD; `restores` in the memory view
  counts them).