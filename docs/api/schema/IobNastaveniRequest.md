# Datový kontrakt IobNastaveniRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `polozky` | ne | pole: [IobNastaveniPolozka](IobNastaveniPolozka.md); max. počet 12 | Popis není součástí schématu; význam určuje operace a modul. |
| `predvolba` | ne | string; vzor ^(loop\|aaps\|vlastni\|vychozi)$, výchozí `"vlastni"` | Popis není součástí schématu; význam určuje operace a modul. |
| `poznamka` | ne | string; max. délka 500 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PUT `/api/v1/iob/nastaveni`](../operace/iob.md#api-72c90e6ce2ef76c8)
