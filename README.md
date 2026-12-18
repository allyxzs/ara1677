<p align="center"><img src="assets/logo.svg" width="120" alt="ara1677 logo"></p>

# ara1677 — Battery Chemistry Lab

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

> Battery types, voltage and capacity laboratory — local, private, trilingual.

## What it does

Local-first battery types, voltage and capacity laboratory. Dark premium dashboard with a cell stack diagram hero, trilingual EN/PT/ES interface (English by default, choice saved), zero dependencies, standard library only.

- Records: **Nominal voltage (V)** × **Capacity (Ah)**, with totals, average, top record and share.
- Built-in calculator: **Stored energy (Wh)** (Wh).
- Deterministic offline demo (fictional data, reference date 2026-12-18).

![print](assets/print.png)

![chart](assets/grafico.svg)

## Quick start

```sh
make check
make demo
make serve
```

Open http://127.0.0.1:16770 after `make serve`. CLI: `demo`, `analyze exemplo/items.json`, `grafico [path]`, `serve`, `--version`, `--lang en|pt|es`.

## Example (real demo output)

```json
{
  "agent": "ara1677",
  "name": "Battery Chemistry Lab",
  "reference_date": "2026-12-18",
  "items": [
    {
      "name": "Li-ion 18650",
      "value": 3.7,
      "secondary": 3.4
    },
    {
      "name": "LiFePO4 cell",
      "value": 3.2,
      "secondary": 100
    },
    {
      "name": "NiMH AA",
      "value": 1.2,
      "secondary": 2.5
    },
    {
      "name": "Lead-acid 12V",
      "value": 12,
      "secondary": 70
    },
    {
      "name": "Alkaline AA",
      "value": 1.5,
      "secondary": 2.8
    },
    {
      "name": "Sodium-ion cell",
      "value": 3.1,
      "secondary": 75
    }
  ],
  "summary": {
    "agent": "ara1677",
    "count": 6,
    "total": 24.7,
    "average": 4.12,
    "top": "Lead-acid 12V",
    "top_value": 12,
    "top_share_pct": 48.6,
    "secondary_average": 42.28,
    "reference_date": "2026-12-18"
  }
}
```

## API

`GET /api/health`, `GET /api/demo`, `POST /api/analyze` with `{"items":[{"name":"x","value":1,"secondary":2}]}`.

## Tests

`make check` runs the full test suite (including trilingual checks), regenerates the chart and diffs it, and runs demo + analyze on the example.

## Privacy

Runs only on 127.0.0.1. No cloud, no telemetry, no external requests; your data never leaves this machine.

## Honest limits

Never open, short or overcharge cells; follow the manufacturer datasheet and local battery-disposal rules.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
