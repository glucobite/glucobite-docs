# Datový kontrakt NotificationLogIn

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `type` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `fired_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_value` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `trend` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `predicted_value` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `threshold` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `extra` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `title` | ne | string; max. délka 4000 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `body` | ne | string; max. délka 8000 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `channel_id` | ne | string; max. délka 60 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `client_notification_id` | ne | string; max. délka 64 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_actionable` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ne | string; max. délka 64 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/notifications/log`](../operace/notifications.md#api-62df9fdeb73bcd02)
