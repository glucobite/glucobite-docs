# Datový kontrakt DocumentResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `kind` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `original_name` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `content_type` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `size_bytes` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `taken_at` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `linked_lab_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `uploaded_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/labs/documents`](../operace/labs.md#api-ff6c617830da6efd)
- [GET `/api/v1/labs/documents`](../operace/labs.md#api-395b0d8ca5eed6e5)
