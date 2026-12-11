# Datový kontrakt ConsentItem

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `purpose` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `status` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `version` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `locale` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `shown_locale` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `granted_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `revoked_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `needs_reconsent` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `text_available` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/consents`](../operace/consents.md#api-668ada60ffd1a6a4)
- [POST `/api/v1/consents/{purpose}/revoke`](../operace/consents.md#api-8a7b91e7aba0718b)
