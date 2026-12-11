# Datový kontrakt ProfileResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `user_id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `weight_kg` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `height_cm` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `birth_date` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `diabetes_onset_date` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `target_low` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `target_high` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `target_postmeal` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `icr` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `isf_manual` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `lab_hba1c` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `lab_hba1c_date` | ne | string (date) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `eating_window_start` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `eating_window_end` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `data_source_preferences` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `post_meal_threshold` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `next_appointment_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `timezone` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `locale` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `first_name` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_name` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `address` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_max_g` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/profile`](../operace/profile.md#api-f13d36295183e8ba)
- [PUT `/api/v1/profile`](../operace/profile.md#api-c48586c1beda3b64)
