# Datový kontrakt DataQualityResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `isf_available` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `isf_warning` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_data_complete` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_warning` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `slow_insulin_recorded` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `slow_insulin_warning` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `overall_completeness_pct` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/data-quality`](../operace/statistics.md#api-96b0154d3c287b23)
