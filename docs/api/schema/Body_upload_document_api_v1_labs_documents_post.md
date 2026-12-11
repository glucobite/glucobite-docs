# Datový kontrakt Body_upload_document_api_v1_labs_documents_post

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `file` | ano | string (binary) | Popis není součástí schématu; význam určuje operace a modul. |
| `kind` | ne | string; výchozí `"other"` | Popis není součástí schématu; význam určuje operace a modul. |
| `taken_at` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `linked_lab_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/labs/documents`](../operace/labs.md#api-ff6c617830da6efd)
