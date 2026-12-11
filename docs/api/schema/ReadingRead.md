# Datový kontrakt ReadingRead

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `measured_at` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `value` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/hba1c/`](../operace/health_readings.md#api-050086cc0ed7ba7b)
- [GET `/api/v1/hba1c/`](../operace/health_readings.md#api-273c471a7aeb44e4)
- [PATCH `/api/v1/hba1c/{reading_id}`](../operace/health_readings.md#api-7b86017a22b35742)
- [POST `/api/v1/weight/`](../operace/health_readings.md#api-0d8c1aa25f0e2317)
- [GET `/api/v1/weight/`](../operace/health_readings.md#api-678086b2fd888428)
- [PATCH `/api/v1/weight/{reading_id}`](../operace/health_readings.md#api-1829254c6a539542)
