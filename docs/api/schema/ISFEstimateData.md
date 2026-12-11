# Datový kontrakt ISFEstimateData

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `time_block` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `isf_value` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `confidence_score` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `sample_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_cgm_drop` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_dose` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `calculated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/isf-estimates`](../operace/statistics.md#api-1a1d9ec5c5ecd4fb)
