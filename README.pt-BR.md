<p align="center"><img src="assets/logo.svg" width="120" alt="ara1677 logo"></p>

# ara1677 — Laboratório de Química de Baterias

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

> Laboratório de tipos, tensão e capacidade de baterias — local, private, trilingual.

## O que faz

Laboratório de tipos, tensão e capacidade de baterias local e privado. Dashboard escuro premium com herói “cell stack diagram”, interface trilíngue EN/PT/ES (inglês padrão, escolha salva), zero dependências, só biblioteca padrão.

- Records: **Nominal voltage (V)** × **Capacity (Ah)**, with totals, average, top record and share.
- Built-in calculator: **Stored energy (Wh)** (Wh).
- Deterministic offline demo (fictional data, reference date 2026-12-18).

![print](assets/print.png)

![chart](assets/grafico.svg)

## Como rodar

```sh
make check
make demo
make serve
```

Abra http://127.0.0.1:16770 após `make serve`. CLI: `demo`, `analyze exemplo/items.json`, `grafico [caminho]`, `serve`, `--version`, `--lang en|pt|es`.

## Exemplo (saída real da demo)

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

`GET /api/health`, `GET /api/demo`, `POST /api/analyze` com `{"items":[{"name":"x","value":1,"secondary":2}]}`.

## Testes

`make check` roda todos os testes (incluindo os trilíngues), regenera o gráfico e confere o diff, e executa demo + analyze no exemplo.

## Privacidade

Roda só em 127.0.0.1. Sem nuvem, sem telemetria, sem requisições externas; seus dados não saem desta máquina.

## Limites honestos

Nunca abra, curto-circuite ou sobrecarregue células; siga a folha de dados do fabricante e as regras locais de descarte.

## Licença

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
