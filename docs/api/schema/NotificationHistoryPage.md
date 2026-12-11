# Datový kontrakt NotificationHistoryPage

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `items` | ano | pole: [NotificationHistoryItem](NotificationHistoryItem.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `total` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `limit` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `offset` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `has_more` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/notifications/history`](../operace/notifications.md#api-b55a73d16971cef3)
