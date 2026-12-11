# Datový kontrakt MealResponseData

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `meal_event_id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `baseline_cgm` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `auc_value` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `peak_value` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `peak_time_min` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_coverage_pct` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_clean` | ne | boolean; výchozí `true` | Popis není součástí schématu; význam určuje operace a modul. |
| `bolus_timing_min` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `calculated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/meal-responses`](../operace/statistics.md#api-f3bfd57c8d5b5e92)
