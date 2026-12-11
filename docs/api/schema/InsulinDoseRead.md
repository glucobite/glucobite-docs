# Datový kontrakt InsulinDoseRead

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `amount` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_type` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_name` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `pen_serial` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ano | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_subtype` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_event_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_prime` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `bolus_suggestion_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `is_deleted` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PATCH `/api/v1/insulin/doses/{dose_id}`](../operace/insulin.md#api-3dfcbb2553131016)
