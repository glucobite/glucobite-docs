# Datový kontrakt MealEventRead

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_id` | ano | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_name_snapshot` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `category_snapshot` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_value` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_unit` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `photo_path` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_carbs_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_kcal` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_protein_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_fat_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_fiber_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_snapshot_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_source` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `deleted_at` | ano | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/meal-events/`](../operace/meal_events.md#api-411b93ae0fb98e7b)
- [GET `/api/v1/meal-events/search`](../operace/meal_events.md#api-4a29b2bfb536aa1b)
- [GET `/api/v1/meal-events/{event_id}`](../operace/meal_events.md#api-23b58d3228f3f5db)
- [PUT `/api/v1/meal-events/{event_id}`](../operace/meal_events.md#api-377b1483c0c75904)
- [POST `/api/v1/meal-events/{event_id}/duplicate`](../operace/meal_events.md#api-8594e5e939dadf83)
- [POST `/api/v1/meal-events/{event_id}/photo`](../operace/meal_events.md#api-8356c4361bc54585)
