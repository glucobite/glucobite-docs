# Datový kontrakt NutrientDayTotal

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `sum` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `known_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `unknown_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `is_complete` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

