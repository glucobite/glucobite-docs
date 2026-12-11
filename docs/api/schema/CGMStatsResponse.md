# Datový kontrakt CGMStatsResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** základní exportovaný kontrakt snímku V1, doplněný dvěma poli podle izolovaného JSON Schema původního CGMStatsResponse z23. října. Nejde o nový export celého OpenAPI. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `period_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `avg_glucose` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `sd_glucose` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `cv_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `gmi_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `gmi_mmolmol` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `tir_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `tbr1_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `tbr2_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `tar1_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `tar2_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `total_readings` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_active_percent` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `tbr_3_0_3_9_percent` | ne | number nebo null; výchozí null | Podíl 3,0 ≤ v <3,9 mmol/l, v %; nový handler jej výslovně vypočítá. |
| `tar_nad_cilem_do_13_9_percent` | ne | number nebo null; výchozí null | Podíl tir_high < v ≤13,9 mmol/l v %; při tir_high>13,9 null. |
| `tir_low` | ne | number; výchozí `3.9` | Popis není součástí schématu; význam určuje operace a modul. |
| `tir_high` | ne | number; výchozí `10.0` | Popis není součástí schématu; význam určuje operace a modul. |
| `below_target_percent` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `titr_percent` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `days_with_data` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `gmi_stav` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/statistics/cgm-stats`](../operace/statistics.md#api-15ddc265a1e27407)

## Kumulativní a mezilehlá pásma

TBR1/TBR2 ani TAR1/TAR2 se nesčítají jako dvě oddělené kategorie. Nová pole jsou mezilehlé podíly z nezaokrouhlených hodnot. Null horního pole je platný výsledek nového handleru při osobním horním cíli nad 13,9. Bez dat mají nové hodnoty 0 a0/None podle téhož cíle; čtěte total_readings=0. Starší payload bez obou polí má v modelu None, nikoli odhadnutou nulu. [Úplný význam a příklady](../../medicina/mezilehla-cgm-pasma.md) · [Izolované ověření schématu](../../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023).
