# splash-top

Echtzeit-Monitor (ncurses) für den lokalen Splash-Server und seine Sessions.

## Start

```bash
splash-top [--port PORT] [--host HOST] [--api-key KEY] [--interval SEK]
# oder aus diesem Ordner:
./splash-top
```

Der API-Key wird aus `--api-key`, `$SPLASH_API_KEY` oder – als Best-Effort –
aus dem Server-Prozess (serve record) übernommen. Standard: `127.0.0.1:8000`
bzw. `$SPLASH_PORT`. Mit `--url http://host:port` auch gegen ferne Server.

## Anzeige

- **Laufzeit**: Decode/Prefill tok/s (aktuell + Schnitt), Draft-Akzeptanz,
  TTFT/ITL (p50/p95), Prefix-Cache, Sparkline-Verlauf
- **Sessions**: laufende Inferenz-Requests der verbundenen Agents
  (claude, opencode, codex, hermes, pi) mit Phase, Token-Fortschritt und Alter
- **Warteschlange**: Frontend-, Connection- und Admission-Auslastung,
  Scheduler-, Transport- und Request-Zähler
- **Speicher**: RAM-Budget nach Bereichen (Governor-Konten), RAM↔SSD-Herkunft
  (MoE-Experten-Streams mit Live-Leserate, Embeddings, KV-Spill, States),
  macOS-Swap, komprimierter Speicher, verfügbarer RAM

## Tasten

| Taste  | Wirkung                                             |
|--------|-----------------------------------------------------|
| `q`    | beenden                                              |
| `r`    | sofort aktualisieren                                 |
| `p`    | Ansicht pausieren / fortsetzen                       |
| `m`    | Speicher-Detail (RAM-Budget, RAM↔SSD, Host)          |
| `+`/`-`| Abfrageintervall ändern (0.3–10 s)                   |
| `h`    | Hilfe ein-/ausblenden                                |

## Anforderungen

Python 3 (nur Standardbibliothek: `curses`, `urllib`) – keine externen
Abhängigkeiten. macOS. Datenquelle: `GET /status` des Splash-Servers.
