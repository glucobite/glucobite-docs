# Datový kontrakt MetricTrendResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `metric` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `period_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `months` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `points` | ano | pole: [MetricTrendPoint](MetricTrendPoint.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `zlom_metodiky` | ne | string; výchozí `"2026-10-02"` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/metric-trend`](../operace/statistics.md#api-f0fe06763b65d17c)
