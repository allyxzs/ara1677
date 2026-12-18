<p align="center"><img src="assets/logo.svg" width="120" alt="ara1677 logo"></p>

# ara1677 — Laboratorio de Química de Baterías

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

> Laboratorio de tipos, voltaje y capacidad de baterías — local, private, trilingual.

## Qué hace

Laboratorio de tipos, voltaje y capacidad de baterías local y privado. Panel oscuro premium con héroe «cell stack diagram», interfaz trilingüe EN/PT/ES (inglés por defecto, elección guardada), cero dependencias, solo biblioteca estándar.

- Records: **Nominal voltage (V)** × **Capacity (Ah)**, with totals, average, top record and share.
- Built-in calculator: **Stored energy (Wh)** (Wh).
- Deterministic offline demo (fictional data, reference date 2026-12-18).

![print](assets/print.png)

![chart](assets/grafico.svg)

## Cómo ejecutarlo

```sh
make check
make demo
make serve
```

Abre http://127.0.0.1:16770 tras `make serve`. CLI: `demo`, `analyze exemplo/items.json`, `grafico [ruta]`, `serve`, `--version`, `--lang en|pt|es`.

## Ejemplo (salida real de la demo)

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

`GET /api/health`, `GET /api/demo`, `POST /api/analyze` con `{"items":[{"name":"x","value":1,"secondary":2}]}`.

## Pruebas

`make check` ejecuta todas las pruebas (incluidas las trilingües), regenera el gráfico y verifica el diff, y corre demo + analyze en el ejemplo.

## Privacidad

Funciona solo en 127.0.0.1. Sin nube, sin telemetría, sin peticiones externas; tus datos no salen de esta máquina.

## Límites honestos

Nunca abras, cortocircuites ni sobrecargues celdas; sigue la hoja de datos del fabricante y las reglas locales de desecho.

## Licencia

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
