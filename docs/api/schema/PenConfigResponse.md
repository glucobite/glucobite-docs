# Datový kontrakt PenConfigResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `pen_id` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `name` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_type` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `color` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_subtype` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cartridge_full_u` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cartridge_remaining_u` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `low_threshold_u` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cartridge_changed_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `tracking_enabled` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_tracking_enabled` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_injection_count` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_changed_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `needle_max_injections` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `dose_step_u` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/pens/configs`](../operace/pen_configs.md#api-1040e8c370dece84)
- [PUT `/api/v1/pens/configs`](../operace/pen_configs.md#api-40986835fa958f20)
