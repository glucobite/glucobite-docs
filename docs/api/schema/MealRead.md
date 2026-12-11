# Datový kontrakt MealRead

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `name` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `name_normalized` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `category_id` | ano | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `category_snapshot` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `default_portion_unit` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `default_portion_value` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `notes` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_grams` | ano | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `kcal` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `protein_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fat_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fiber_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_grams` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `photo_path` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_favorite` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `is_active` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/meals/favorites`](../operace/meals.md#api-886812bce2c09b42)
- [GET `/api/v1/meals/recent`](../operace/meals.md#api-d4d12288fad25b6c)
- [GET `/api/v1/meals/search`](../operace/meals.md#api-1b3316bc98bbb2bd)
- [POST `/api/v1/meals/`](../operace/meals.md#api-248b0cc1853eff9e)
- [GET `/api/v1/meals/{meal_id}`](../operace/meals.md#api-f56149904e8e335e)
- [PUT `/api/v1/meals/{meal_id}`](../operace/meals.md#api-acd0a9cfb0aeff49)
- [POST `/api/v1/meals/{meal_id}/photo`](../operace/meals.md#api-f88a5b21d0eea36d)
