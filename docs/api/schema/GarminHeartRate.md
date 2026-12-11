# Datový kontrakt GarminHeartRate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `resting` | ne | integer nebo null | Klidový tep z get_rhr_day, případně náhradně z get_heart_rates. |
| `avg` | ne | integer nebo null | Současný parser plní restingHeartRate z get_heart_rates; nejde o spočtený denní průměr tepové řady. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.


## Chování při použití

Dvojice cloudových tepových polí. Resting aavg volitelné int/null. Současný parser plní avg z restingHeartRate volání get_heart_rates, nikoli průměrem celé řady; technický výklad tento rozdíl označuje.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
