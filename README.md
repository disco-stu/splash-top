# splash-top

Real-time ncurses monitor for the local Splash server and its sessions.

## Screenshots

The main view with six live sessions (animated):

![splash-top main view](docs/main.gif)

**Session detail (`s`)** - per-session rates and ETA, queue internals, KV
spill and a history of finished turns:

![session detail view](docs/sessions.png)

**Memory detail (`m`)** - RAM budget by governor account, RAM-to-SSD
sources and host values:

![memory detail view](docs/memory.png)

**System detail (`y`)** - CPU and load, disk I/O, host memory, GPU:

![system detail view](docs/system.png)

**Config detail (`c`)** - launch parameters and the configured limits with
live usage:

![config detail view](docs/config.png)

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
- **System**: macOS host metrics - CPU (busy/user/sys + load average), disk
  I/O, RAM paging/swap and (with sudo) GPU - so request activity can be
  watched against the machine it runs on
- **Session detail (`s`)**: per-session rates/ETA/KV estimate, scheduler and
  queue internals (waiting reasons, engine-queue latency), KV spill and
  prefix/tokenizer caches, and a history of turns finished while running
- **Memory detail (`m`)**: RAM budget table, RAM-to-SSD sources, host values
- **System detail (`y`)**: CPU & load with history, disk read/write rates and
  cumulative totals, host memory (free/active/wired/compressor, swap, paging
  rates), and GPU residency/frequency (when run with sudo)
- **Config detail (`c`)**: the launch parameters the server was started with
  (model, port, bind/allowed host, expert-file-cache, idle release, engine
  version) and the configured limits with usage (memory budget, batch width,
  connections, context, expert cache, idle release)

## Keys

| Key    | Action                                           |
|--------|--------------------------------------------------|
| `q`    | quit                                             |
| `r`    | refresh now                                      |
| `p`    | pause / resume the view                          |
| `s`    | session detail (rates, queue, KV spill, history) |
| `m`    | memory detail (RAM budget, RAM-to-SSD, host)     |
| `y`    | system detail (CPU, disk, RAM paging, GPU)       |
| `c`    | config detail (launch parameters, limits/usage) |
| `+`/`-`| change poll interval (0.3-10 s)                  |
| `h`    | toggle help                                      |
| `Esc`  | back to the main view / close help               |

## Requirements

Python 3 (standard library only: `curses`, `urllib`) - no external
dependencies. macOS. Data source: `GET /status` of the Splash server.

System metrics (key `y`) are sampled from the host without elevated
privileges (`host_statistics`, `ioreg`, `vm_stat`). GPU utilisation
additionally needs root: start `splash-top` with `sudo` to sample it via
`powermetrics`. True DRAM bandwidth is not exposed on macOS without private
APIs; disk I/O and the SSD expert-stream rate are the observable proxies.

The config view (key `c`) reads the server's launch parameters from its
process command line (`ps`), so they reflect exactly how Splash-M1 started
the server; the limits/usage come from `GET /status`.

## License

MIT - see [LICENSE](LICENSE).
