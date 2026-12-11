# Datový kontrakt SyncChangeFeedResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** GB-012 v2 change feed.

Each stream is ordered by change-time ``(updated_at, id)`` (NOT clinical
``timestamp``) and INCLUDES tombstones (``is_deleted`` on glucose/insulin,
``deleted_at`` on meal events). Consume until ``has_more`` is False, then
persist ``next_cursor`` atomically. Idempotent — a repeated page is safe.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `meal_events` | ne | pole: [MealEventRead](MealEventRead.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `glucose_readings` | ne | pole: [GlucoseReadingRead](GlucoseReadingRead.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_doses` | ne | pole: [InsulinDoseRead](InsulinDoseRead.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `blood_pressure` | ne | pole: [SyncBloodPressureChange](SyncBloodPressureChange.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `hba1c_readings` | ne | pole: [SyncHealthReadingChange](SyncHealthReadingChange.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `weight_readings` | ne | pole: [SyncHealthReadingChange](SyncHealthReadingChange.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `rescue_events` | ne | pole: [SyncRescueEventChange](SyncRescueEventChange.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `server_time` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `next_cursor` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `has_more` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/sync/pull/v2`](../operace/sync.md#api-008f57539faee90e)
