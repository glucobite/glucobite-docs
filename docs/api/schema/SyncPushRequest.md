# Datový kontrakt SyncPushRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Bulk sync push from mobile app.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `meal_events` | ne | pole: [SyncPushMealEvent](SyncPushMealEvent.md); max. počet 500 | Popis není součástí schématu; význam určuje operace a modul. |
| `glucose_readings` | ne | pole: [GlucoseReadingItem](GlucoseReadingItem.md); max. počet 1440 | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_doses` | ne | pole: [InsulinDoseItem](InsulinDoseItem.md); max. počet 500 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/sync/push/`](../operace/sync.md#api-f2afb17840530979)
