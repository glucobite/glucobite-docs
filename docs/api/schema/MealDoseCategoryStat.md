# Datový kontrakt MealDoseCategoryStat

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `category` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_dose` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `min_dose` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `max_dose` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `total_insulin` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

