# Datový kontrakt ReportInsulinData

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `avg_tdd` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_rapid_daily` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_slow_daily` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `total_rapid_doses` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `total_slow_doses` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `daily_tdd` | ne | pole: object; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_bolus_timing_min` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `meals_with_bolus` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `meals_without_bolus` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `isf_estimates` | ne | pole: object; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

