# Datový kontrakt MealDoseStatsResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `period_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `categories` | ano | pole: [MealDoseCategoryStat](MealDoseCategoryStat.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `total_meals_with_dose` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `total_insulin_u` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/meal-dose-stats`](../operace/statistics.md#api-360d8b39d67cd52d)
