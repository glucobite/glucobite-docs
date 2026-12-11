# Datový kontrakt GarminPushDataRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `date` | ano | string | Kalendářní datum řádku; u vstupu prostý string převáděný až v handleru, bez omezení na minulost. |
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
| `avg_spo2` | ne | number nebo null | Průměr SpO₂ v procentech; vstup vyžaduje konečné číslo, rozsah zde neomezuje. |
| `calories` | ne | integer nebo null | Denní energie v kcal; CIQ maximum kumulativního čítače. |
| `source` | ne | string; výchozí `"flutter_direct"` | Označení zapisující cesty celého řádku; nemusí vystihovat původ každého pole. V push default flutter_direct může přepsat starší označení. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin/push-data`](../operace/garmin.md#api-43a28b1c4c44414f)

## Chování při použití

Přímý denní push klienta. Povinné date:string, volitelné metriky v int/float/null, výchozí source flutter_direct. FiniteFloatModel zakazuje NaN/Infinity u floatu, ale nevaliduje datum ani zdravotní rozsahy. Nové metriky respirace/minSpO₂/počet/patra/aktivníminuty/vzdálenost tu nemají pole; standardníextra se ignoruje.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
