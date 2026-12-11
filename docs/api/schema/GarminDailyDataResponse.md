# Datový kontrakt GarminDailyDataResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `date` | ano | string | Nejvyšší datum dostupného denního řádku účtu; může být starší i budoucí, není nuceně dnešek. |
| `steps` | ne | integer nebo null | Denní počet kroků; v CIQ agregaci maximum čítače, null není 0. |
| `step_goal` | ne | integer nebo null | Cíl kroků dodaný cloudem/klientem; není naměřený počet ani kritérium pokrytí backfillu. |
| `body_battery_high` | ne | integer nebo null | Nejvyšší dostupná úroveň Body Battery dne. |
| `body_battery_low` | ne | integer nebo null | Nejnižší dostupná úroveň Body Battery dne. |
| `avg_stress` | ne | integer nebo null | Průměr stresu podle zapisující cesty; CIQ denní SQL používá jen kladné hodnoty. |
| `max_stress` | ne | integer nebo null | Nejvyšší stres podle zapisující cesty; CIQ SQL ignoruje nuly. |
| `sleep_duration_seconds` | ne | integer nebo null | Délka spánku v sekundách dodaná zdrojem; CIQ agregace ji nedopočítává. |
| `sleep_score` | ne | integer nebo null | Skóre spánku ze zdroje; schéma neomezuje rozsah. |
| `deep_sleep_seconds` | ne | integer nebo null | Hluboký spánek v sekundách. |
| `light_sleep_seconds` | ne | integer nebo null | Lehký spánek v sekundách. |
| `rem_sleep_seconds` | ne | integer nebo null | REM spánek v sekundách. |
| `resting_heart_rate` | ne | integer nebo null | Klidový tep v bpm; CIQ používá denní průměr Garminova sedmidenního údaje, historická definice se měnila. |
| `avg_spo2` | ne | number nebo null | Denní průměr SpO₂ v procentech podle zapisující cesty; při CIQ se čte spolu s počtem vzorků. |
| `calories` | ne | integer nebo null | Denní energie v kcal; CIQ maximum kumulativního čítače. |
| `avg_respiration_rate` | ne | number nebo null | Bodový denní průměr dechů/min, zaokrouhlený SQL na desetinu. |
| `min_respiration_rate` | ne | number nebo null | Minimum dostupných vzorků dechů/min; není samostatná diagnóza. |
| `min_spo2` | ne | number nebo null | Nejnižší dostupný vzorek SpO₂ v procentech. |
| `spo2_measurements` | ne | integer nebo null | Počet raw SpO₂ řádků v agregaci účtu/dne; při žádných vzorcích null. |
| `floors_climbed` | ne | integer nebo null | Maximum denního čítače vystoupaných pater. |
| `active_minutes` | ne | integer nebo null | Maximum denního čítače aktivních minut dodaného widgetem. |
| `distance_meters` | ne | integer nebo null | Maximum denního čítače vzdálenosti v metrech. |
| `source` | ne | string; výchozí `"flutter_direct"` | Označení zapisující cesty celého řádku; nemusí vystihovat původ každého pole. V push default flutter_direct může přepsat starší označení. |
| `updated_at` | ne | string nebo null | Čas změny denního řádku, nikoli čas měření každé metriky. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/garmin/daily-data`](../operace/garmin.md#api-7810d0e78b0bcca2)

## Chování při použití

Výstup nejnovějšího dne historické tabulky. Povinné date:string; metrikyvolitelné int/float/null, source default flutter_direct a updated_at volitelný string. Rozšířené metriky už umí agregace i widget; starý komentář o nepřenosu active_minutes/distance neodpovídá současnému widgetu. Neodvozuje chybějící čísla z jiných metrik.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
