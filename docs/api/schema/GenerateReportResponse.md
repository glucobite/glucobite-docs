# Datový kontrakt GenerateReportResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `report_url` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `pdf_url` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `expires_at` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `token` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `id` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/export/generate`](../operace/export_report.md#api-73f957b526eb0fb0)
