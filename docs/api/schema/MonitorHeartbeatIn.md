# Datový kontrakt MonitorHeartbeatIn

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jeden tep. Všechno kromě ``device_id`` je volitelné — telefon, který
zrovna něco neumí zjistit, má poslat ``null``, NE si vymyslet ``true``.
``null`` se v dohledu zobrazí jako „nevím" (a to je informace), zatímco
vymyšlená ``true`` by byla falešná zelená.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `device_id` | ano | string; min. délka 4, max. délka 64, vzor ^[A-Za-z0-9_.\-]+$ | Popis není součástí schématu; význam určuje operace a modul. |
| `sent_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `app_version` | ne | string; max. délka 32 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `os_name` | ne | string; max. délka 16 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `os_sdk` | ne | integer; min 0.0, max 999.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `monitoring_enabled` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fgs_running` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_cycle_fgs_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_cycle_wm_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_cycle_fg_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_reading_measured_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_reading_source` | ne | string; max. délka 32 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_push_success_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `consecutive_failures` | ne | integer; min 0.0, max 9999.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_error_code` | ne | string; max. délka 48 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_error_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `backend_token_fault_code` | ne | string; max. délka 48 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `backend_token_unavailable_since` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `watchdog_armed_for` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `watchdog_last_fired_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `watchdog_fired_count` | ne | integer; min 0.0, max 9999.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `perm_notifications` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `perm_battery_unrestricted` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `perm_exact_alarms` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `perm_dnd_policy` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `dnd_bypass_active` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `hc_permissions_granted` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `alarm_low_enabled` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `alarm_high_enabled` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `alarm_signal_loss_enabled` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_source` | ne | string; max. délka 32 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_source_connected` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/monitor-heartbeat`](../operace/monitor_heartbeat.md#api-71944a8927eedb4e)
