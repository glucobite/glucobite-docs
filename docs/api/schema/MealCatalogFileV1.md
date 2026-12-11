# Datový kontrakt MealCatalogFileV1

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `format` | ne | string; výchozí `"glucobite-meal-catalog"` | Popis není součástí schématu; význam určuje operace a modul. |
| `version` | ne | integer; výchozí `1` | Popis není součástí schématu; význam určuje operace a modul. |
| `exported_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `items` | ano | pole: [MealCatalogItemV1](MealCatalogItemV1.md) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/meals/export`](../operace/meals.md#api-0cdffed7516be952)
