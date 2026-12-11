# Datový kontrakt BPUpdate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `timestamp` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `systolic` | ne | integer; min 80.0, max 250.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `diastolic` | ne | integer; min 40.0, max 150.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `pulse` | ne | integer; min 30.0, max 220.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string; max. délka 500 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PATCH `/api/v1/blood-pressure/{bp_id}`](../operace/blood_pressure.md#api-c24fadc988e5bb1c)
