# Datový kontrakt PaginatedResponse_MealRead_

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `items` | ano | pole: [MealRead](MealRead.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `total` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `page` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `page_size` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `pages` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `has_next` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `has_prev` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/meals/`](../operace/meals.md#api-452d5f0890c72aa9)
