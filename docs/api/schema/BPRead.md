# Datový kontrakt BPRead

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `systolic` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `diastolic` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `pulse` | ano | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `arm` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `position` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `classification` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/blood-pressure/`](../operace/blood_pressure.md#api-6a9967c6ba043657)
- [GET `/api/v1/blood-pressure/`](../operace/blood_pressure.md#api-b55bd8fdd540c869)
- [PATCH `/api/v1/blood-pressure/{bp_id}`](../operace/blood_pressure.md#api-c24fadc988e5bb1c)
