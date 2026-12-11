# Datový kontrakt PenConfigIn

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `pen_id` | ano | string; min. délka 1, max. délka 100 | Popis není součástí schématu; význam určuje operace a modul. |
| `name` | ne | string; max. délka 100, výchozí `""` | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_type` | ne | string; max. délka 20, výchozí `"rapid"` | Popis není součástí schématu; význam určuje operace a modul. |
| `color` | ne | string; max. délka 20, výchozí `"none"` | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_subtype` | ne | string; max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cartridge_full_u` | ne | number; min 0.0, max 10000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cartridge_remaining_u` | ne | number; min 0.0, max 10000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `low_threshold_u` | ne | number; min 0.0, max 10000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cartridge_changed_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `tracking_enabled` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_tracking_enabled` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_injection_count` | ne | integer; min 0.0, max 100000.0, výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_changed_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_max_injections` | ne | integer; min 1.0, max 1000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `dose_step_u` | ne | number; max 5.0, větší než 0.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

