# Datový kontrakt AccountDeleteResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `status` | ne | string; výchozí `"deleted"` | Popis není součástí schématu; význam určuje operace a modul. |
| `user_id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `total_rows` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `files_deleted` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `deleted` | ano | object | Popis není součástí schématu; význam určuje operace a modul. |
| `files_cleanup_pending` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [DELETE `/api/v1/account`](../operace/data_subject.md#api-91599e19c3cd15db)
