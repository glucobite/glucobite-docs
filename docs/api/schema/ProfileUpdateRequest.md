# Datový kontrakt ProfileUpdateRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `weight_kg` | ne | number; min 20.0, max 300.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `height_cm` | ne | number; min 50.0, max 250.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `birth_date` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `diabetes_onset_date` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `target_low` | ne | number; min 2.0, max 5.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `target_high` | ne | number; min 5.5, max 20.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `target_postmeal` | ne | number; min 3.5, max 15.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `icr` | ne | number; min 0.1, max 50.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `isf_manual` | ne | number; min 0.5, max 10.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `lab_hba1c` | ne | number; min 3.0, max 20.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `lab_hba1c_date` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `eating_window_start` | ne | number; min 0.0, max 24.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `eating_window_end` | ne | number; min 0.0, max 24.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `data_source_preferences` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `post_meal_threshold` | ne | number; min 5.0, max 15.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `next_appointment_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `timezone` | ne | string; max. délka 64 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `locale` | ne | string; max. délka 10 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `first_name` | ne | string; max. délka 100 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_name` | ne | string; max. délka 100 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `address` | ne | string; max. délka 255 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_max_g` | ne | integer; min 50.0, max 2000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PUT `/api/v1/profile`](../operace/profile.md#api-c48586c1beda3b64)
