# Datový kontrakt BPCreate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `timestamp` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `systolic` | ano | integer; min 80.0, max 250.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `diastolic` | ano | integer; min 40.0, max 150.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `pulse` | ne | integer; min 30.0, max 220.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `arm` | ne | string; max. délka 10 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `position` | ne | string; max. délka 20 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string; max. délka 500 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string; max. délka 36 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/blood-pressure/`](../operace/blood_pressure.md#api-6a9967c6ba043657)
