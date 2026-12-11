# Datový kontrakt ReportDataResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `period_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `period_from` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `period_to` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `generated_at` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `patient_name` | ne | string; výchozí `"Pacient"` | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm` | ano | [ReportCGMData](ReportCGMData.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin` | ano | [ReportInsulinData](ReportInsulinData.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `quality` | ano | [ReportDataQuality](ReportDataQuality.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `advanced` | ne | object; výchozí `{}` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/export/report-data`](../operace/export_report.md#api-5a1d8d545afbd271)
