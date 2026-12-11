# Datový kontrakt SyncPushMealEvent

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Meal event in a sync push request.

T2-B (O4b A): volitelný snímek výživy ``nutrition_*`` (viz
``NutritionSnapshotIn``) — staré APK ho neposílá ⇒ server dopočítá
z katalogu.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `nutrition_carbs_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_kcal` | ne | number; min 0.0, max 100000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_protein_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_fat_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `nutrition_fiber_g` | ne | number; min 0.0, max 20000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_name_override` | ne | string; max. délka 255 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string; min. délka 1, max. délka 36 | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_value` | ano | number; min 0.01, max 2000.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_unit` | ano | string; min. délka 1, max. délka 50 | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string; max. délka 1000 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ne | string; max. délka 50, výchozí `"mobile"` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

