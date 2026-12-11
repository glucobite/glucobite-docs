# Datový kontrakt LabMarkerOut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `code` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `label` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `unit` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `ref_low` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ref_high` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `category` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `decimals` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/labs/catalog`](../operace/labs.md#api-0f2461b108b4fb01)
