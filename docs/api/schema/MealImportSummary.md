# Datový kontrakt MealImportSummary

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `total` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `created` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `filled` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `skipped_duplicate` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `rejected` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

