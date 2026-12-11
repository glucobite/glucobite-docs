# Datový kontrakt DetectedSensorResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Návrh z LibreLinkUp. `available=False` = není co nabízet.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `available` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_serial` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `activated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `already_tracked` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `suggested_duration_days` | ne | integer; výchozí `14` | Popis není součástí schématu; význam určuje operace a modul. |
| `reason` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/sensors/sessions/detected`](../operace/sensor_sessions.md#api-74d11a442e50ac56)
