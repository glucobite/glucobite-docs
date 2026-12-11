# Datový kontrakt ReportCGMData

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `avg_glucose` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `sd_glucose` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `cv_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `gmi_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `gmi_mmolmol` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `tir_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `tbr1_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `tbr2_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `tar1_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `tar2_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `titr_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `below_target_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `tar_std_percent` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `tar_std_l1_percent` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `gri` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `gri_zone` | ne | string; výchozí `"green"` | Popis není součástí schématu; význam určuje operace a modul. |
| `total_readings` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_active_percent` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `expected_readings_per_day` | ne | integer; výchozí `288` | Popis není součástí schématu; význam určuje operace a modul. |
| `missing_hours` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `missing_days` | ne | number; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `sparse_time_percent` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `daily_tir` | ne | pole: object; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

