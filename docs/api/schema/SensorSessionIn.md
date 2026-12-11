# Datový kontrakt SensorSessionIn

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `client_session_id` | ano | string; min. délka 1, max. délka 64 | Popis není součástí schématu; význam určuje operace a modul. |
| `started_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `expected_duration_days` | ano | integer; min 1.0, max 30.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_type` | ne | string; max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ne | string; max. délka 20, výchozí `"manual"` | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_serial` | ne | string; max. délka 100 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ended_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `supply_deducted` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

