# Datový kontrakt NightHypoPatternResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `should_alert` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `pattern_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/night-hypo-pattern`](../operace/statistics.md#api-5e5c7f3323d6c516)
