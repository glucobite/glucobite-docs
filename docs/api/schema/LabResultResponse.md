# Datový kontrakt LabResultResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `test_code` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `value` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `unit` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `ref_low` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ref_high` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `taken_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/labs/results`](../operace/labs.md#api-4e8cee643238df99)
- [POST `/api/v1/labs/results`](../operace/labs.md#api-feab524f638b37aa)
- [PATCH `/api/v1/labs/results/{result_id}`](../operace/labs.md#api-1f2962212c299bdd)
