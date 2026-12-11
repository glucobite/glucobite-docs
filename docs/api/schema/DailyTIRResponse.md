# Datový kontrakt DailyTIRResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `date` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `tir_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_glucose` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `reading_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/daily-tir`](../operace/statistics.md#api-cfcb04e228bfd1ab)
