# Datový kontrakt SourceFreshness

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `label` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `kind` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `last_ts` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `age_minutes` | ano | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `expected_interval_min` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `stale` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `ever` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `action_hint` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `anchor` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `configured` | ne | boolean; výchozí `true` | Popis není součástí schématu; význam určuje operace a modul. |
| `state` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

