# Datový kontrakt MealCatalogItemV1

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `name` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `portion` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `unit` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_grams` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `kcal` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `protein_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fat_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fiber_g` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

