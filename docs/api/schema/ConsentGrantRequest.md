# Datový kontrakt ConsentGrantRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `purpose` | ano | [ConsentPurpose](ConsentPurpose.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `version` | ne | integer; min 1.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `locale` | ne | string; max. délka 10 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ne | string; max. délka 20 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `text_hash` | ne | string; max. délka 64 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/consents`](../operace/consents.md#api-668ada60ffd1a6a4)
