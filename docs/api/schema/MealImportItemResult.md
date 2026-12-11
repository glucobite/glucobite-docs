# Datový kontrakt MealImportItemResult

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `index` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `name` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `status` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `reason_code` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `reason` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `field` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `filled_fields` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

