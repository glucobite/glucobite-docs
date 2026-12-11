# Datový kontrakt CursorResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Cursor-based paginated response for glucose readings.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `items` | ano | pole: [GlucoseReadingRead](GlucoseReadingRead.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `next_cursor` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `server_time` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/glucose/readings/`](../operace/glucose.md#api-d61a55eada92b8bf)
