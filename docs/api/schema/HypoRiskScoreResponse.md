# Datový kontrakt HypoRiskScoreResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `score` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `risk_level` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_value` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_trend` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `iob_value` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `body_battery` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `stress` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `contributing_factors` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_age_min` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/hypo-risk`](../operace/statistics.md#api-47b4c605501772c7)
