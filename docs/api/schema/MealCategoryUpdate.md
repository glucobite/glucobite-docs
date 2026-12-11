# Datový kontrakt MealCategoryUpdate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `name` | ne | string; min. délka 1, max. délka 100 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `color` | ne | string; vzor ^#[0-9a-fA-F]{6}$ nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `icon` | ne | string; max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sort_order` | ne | integer; min 0.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_active` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PUT `/api/v1/meal-categories/{category_id}`](../operace/meal_categories.md#api-f990986153289f8e)
