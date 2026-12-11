# Datový kontrakt NutritionDayResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `date` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `timezone` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `fully_known_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `is_complete` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrients` | ano | object | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/nutrition/day`](../operace/statistics.md#api-3c49f2c89abd184a)
