# Datový kontrakt MealCategoryRead

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `name` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `name_normalized` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `color` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `icon` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sort_order` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `is_active` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/meal-categories/`](../operace/meal_categories.md#api-06dfee5a5126907f)
- [POST `/api/v1/meal-categories/`](../operace/meal_categories.md#api-2968dac43b003fe4)
- [PUT `/api/v1/meal-categories/{category_id}`](../operace/meal_categories.md#api-f990986153289f8e)
