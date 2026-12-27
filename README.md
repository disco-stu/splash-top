# splash-top

Real-time ncurses monitor for the local Splash server and its sessions.

## Run

```bash
splash-top [--port PORT] [--host HOST] [--api-key KEY] [--interval SECONDS]
# or from this folder:
./splash-top
```

The API key comes from `--api-key`, `$SPLASH_API_KEY` or - best effort - from
the server process (serve record). Default: `127.0.0.1:8000` or `$SPLASH_PORT`.
With `--url http://host:port` it also works against remote servers.

## Display

- **Runtime**: decode/prefill tok/s (current + average), draft acceptance,
  TTFT/ITL (p50/p95), prefix cache, sparkline history
- **Sessions**: running inference requests of the connected agents
  (claude, opencode, codex, hermes, pi) with phase, token progress, live
  per-session rate, context usage and age
- **Queue**: frontend, connection and admission load, scheduler, transport
  and request counters
- **Memory**: RAM budget by area (governor accounts), RAM-to-SSD sources
  (MoE expert streams with live read rate, embeddings, KV spill, states),
  macOS swap, compressed memory, available RAM
- **Session detail (`s`)**: per-session rates/ETA/KV estimate, scheduler and
  queue internals (waiting reasons, engine-queue latency), KV spill and
  prefix/tokenizer caches, and a history of turns finished while running
- **Memory detail (`m`)**: RAM budget table, RAM-to-SSD sources, host values

## Keys

| Key    | Action                                           |
|--------|--------------------------------------------------|
| `q`    | quit                                             |
| `r`    | refresh now                                      |
| `p`    | pause / resume the view                          |
| `s`    | session detail (rates, queue, KV spill, history) |
| `m`    | memory detail (RAM budget, RAM-to-SSD, host)     |
| `+`/`-`| change poll interval (0.3-10 s)                  |
| `h`    | toggle help                                      |
| `Esc`  | back to the main view / close help               |

## Requirements

Python 3 (standard library only: `curses`, `urllib`) - no external
dependencies. macOS. Data source: `GET /status` of the Splash server.
