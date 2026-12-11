# Datový kontrakt InsulinDoseItem

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Single insulin dose in a batch request.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `amount` | ano | number; min 0.1, max 300.0 | Units (IU) |
| `insulin_type` | ano | string; volby `"rapid"`, `"long"`, `"slow"`, `"mixed"` | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_name` | ano | string; min. délka 1, max. délka 100 | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string; min. délka 1, max. délka 50 | Popis není součástí schématu; význam určuje operace a modul. |
| `pen_serial` | ne | string; max. délka 100 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string; min. délka 1, max. délka 36 | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string; max. délka 1000 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_subtype` | ne | string; max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_prime` | ne | boolean; výchozí `false` | Pen priming/flush dose |
| `update_existing` | ne | boolean; výchozí `false` | Explicit edit of an existing dose (same idempotency_key) |
| `bolus_suggestion_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

