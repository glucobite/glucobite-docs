# Datový kontrakt MealCreate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `name` | ano | string; min. délka 2, max. délka 255 | Popis není součástí schématu; význam určuje operace a modul. |
| `key` | ano | string; min. délka 2, max. délka 100, vzor ^[a-z0-9_]+$ | Popis není součástí schématu; význam určuje operace a modul. |
| `category_id` | ne | integer; větší než 0.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `default_portion_unit` | ne | string; min. délka 1, max. délka 50, výchozí `"porce"` | Popis není součástí schématu; význam určuje operace a modul. |
| `default_portion_value` | ne | number; min 0.01, max 2000.0, výchozí `1.0` | Popis není součástí schématu; význam určuje operace a modul. |
| `notes` | ne | string; max. délka 1000 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `aliases` | ne | pole: string | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_grams` | ne | number; min 0.0, max 2000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `kcal` | ne | number; min 0.0, max 5000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `protein_g` | ne | number; min 0.0, max 2000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fat_g` | ne | number; min 0.0, max 2000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fiber_g` | ne | number; min 0.0, max 2000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_grams` | ne | number; max 5000.0, větší než 0.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ne | string; volby `"manual"`, `"import"`, `"barcode"`, `"food_db"` nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/meals/`](../operace/meals.md#api-248b0cc1853eff9e)
