# Datový kontrakt AGPDataPoint

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `hour_minute` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `p5` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `p25` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `p50` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `p75` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `p95` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/export/agp-data`](../operace/export_report.md#api-567217becfa9a018)
