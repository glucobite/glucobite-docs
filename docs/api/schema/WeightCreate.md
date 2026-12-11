# Datový kontrakt WeightCreate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `measured_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `value` | ano | number; min 20.0, max 300.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string; max. délka 500 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string; max. délka 36 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/weight/`](../operace/health_readings.md#api-0d8c1aa25f0e2317)
