# Life in the Countryside Organizer · ARA 5996

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5996/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5996/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Life in the Countryside Organizer logo">

**Town shopping list for the countryside.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Town shopping list for the countryside. The demo is offline and deterministic: same input, same output, every time.

- Everything in its place: plots, records and responsibilities named once, and the season stops starting with a search through notebooks.
- The countryside week has its own rhythm: plan the trips to town, the market list and the diary by season, not by hurry.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59960> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (countryside week tasks)** = `54.0`
- **Already organized** = `13.5`
- **Organized per week** = `2.0`
- **Weeks available** = `10.0`

Outputs:

- **Still to organize**: `40.5`
- **Needed per week**: `4.05`
- **Projected organized**: `33.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5996 demo
Life in the Countryside Organizer
{"agent": "ara5996", "name": "Life in the Countryside Organizer", "inputs": [54.0, 13.5, 2.0, 10.0], "result": [40.5, 4.05, 33.5, 25.0]}
$ ./bin/ara5996 calculate 54.0 13.5 2.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5996","port":59960}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. The countryside week has its own rhythm: plan the trips to town, the market list and the diary by season, not by hurry.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
