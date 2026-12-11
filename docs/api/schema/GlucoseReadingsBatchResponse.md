# Datový kontrakt GlucoseReadingsBatchResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `accepted_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `duplicate_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `rejected_items` | ne | pole: [schemas__batch_polozky__RejectedItem](schemas__batch_polozky__RejectedItem.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `rejected_unknown_source_count` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `rejected_invalid_count` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/glucose/readings/`](../operace/glucose.md#api-f93800cd98a42bb2)
