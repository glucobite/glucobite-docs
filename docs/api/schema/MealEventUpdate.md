# Datový kontrakt MealEventUpdate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `nutrition_carbs_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_kcal` | ne | number; min 0.0, max 100000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_protein_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_fat_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_fiber_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_value` | ne | number; min 0.01, max 2000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_unit` | ne | string; min. délka 1, max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string; max. délka 1000 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PUT `/api/v1/meal-events/{event_id}`](../operace/meal_events.md#api-377b1483c0c75904)
