# Datový kontrakt RegisterRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `email` | ano | string; min. délka 3 | Popis není součástí schématu; význam určuje operace a modul. |
| `password` | ano | string; min. délka 1, max. délka 128 | Popis není součástí schématu; význam určuje operace a modul. |
| `locale` | ne | string; max. délka 10 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `timezone` | ne | string; max. délka 64 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `invite_code` | ne | string; max. délka 64 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/auth/register`](../operace/auth.md#api-d814a93629a4afd0)
