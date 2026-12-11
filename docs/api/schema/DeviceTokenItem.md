# Datový kontrakt DeviceTokenItem

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `device_type` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `device_model` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `device_id` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `last_seen_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `revoked_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `expires_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/auth/device-tokens`](../operace/auth.md#api-a0a2cc7c212d6754)
