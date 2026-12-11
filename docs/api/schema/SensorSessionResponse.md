# Datový kontrakt SensorSessionResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `client_session_id` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `started_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `expected_duration_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_type` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_serial` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ended_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `supply_deducted` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ends_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `remaining_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `remaining_hours` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `overdue_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `state` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/sensors/sessions`](../operace/sensor_sessions.md#api-5ec9502c0d57354f)
- [PUT `/api/v1/sensors/sessions`](../operace/sensor_sessions.md#api-8bcf09fe024a783d)
