# Datový kontrakt ReportDataQuality

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `period_days` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `valid_days` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `days_with_data` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `completeness_pct` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_coverage_pct` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `has_insulin_data` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `has_slow_insulin` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `has_meal_data` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `has_iob_data` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `has_garmin_data` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `warnings` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `degraded_sections` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `data_from` | ne | string; výchozí `""` | Popis není součástí schématu; význam určuje operace a modul. |
| `data_to` | ne | string; výchozí `""` | Popis není součástí schématu; význam určuje operace a modul. |
| `generated_at` | ne | string; výchozí `""` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

