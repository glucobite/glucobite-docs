# Datový kontrakt BolusTimingResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `total_meals` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `meals_with_bolus` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `meals_without_bolus` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_timing_min` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `median_timing_min` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `early_bolus_count` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `late_bolus_count` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `optimal_count` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/bolus-timing`](../operace/statistics.md#api-ecd10f5f71b7abcc)
