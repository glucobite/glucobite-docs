# Datový kontrakt PenSubtypeResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `insulin_name` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_subtype` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/pens/subtypes`](../operace/pens.md#api-62d56fdf885d961b)
- [PUT `/api/v1/pens/subtypes/{insulin_name}`](../operace/pens.md#api-9308584e8ed84e12)
