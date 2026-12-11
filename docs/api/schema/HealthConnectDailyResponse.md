# Datový kontrakt HealthConnectDailyResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Daily HC summary response.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `date` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `steps` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sleep_duration_seconds` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sleep_deep_seconds` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sleep_rem_seconds` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sleep_light_seconds` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `resting_heart_rate` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_heart_rate` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_spo2` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `calories` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `data_sources` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ne | string; výchozí `"health_connect"` | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/health-connect/daily/{date}`](../operace/health_connect.md#api-d815ec48b161975f)
- [GET `/api/v1/health-connect/daily`](../operace/health_connect.md#api-c8563ebcc6c242bc)
