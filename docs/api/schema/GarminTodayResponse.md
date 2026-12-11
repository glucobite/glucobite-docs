# Datový kontrakt GarminTodayResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `date` | ano | string | Dnešní datum pacienta připojené ke cache; nemusí být dnem uložených měření. |
| `steps` | ne | integer nebo null | Uložené kroky cloudového snapshotu, nebo null. |
| `step_goal` | ne | integer nebo null | Uložený cloudový cíl kroků. |
| `body_battery` | ne | [GarminBodyBattery](GarminBodyBattery.md) | Vnořená skupina nabití/vyčerpání a maxim/minim; existuje i s prázdnými poli. |
| `stress` | ne | [GarminStress](GarminStress.md) | Vnořená skupina cloudového stresu. |
| `sleep` | ne | [GarminSleep](GarminSleep.md) | Vnořená skupina spánku podle data předaného při stahování. |
| `spo2` | ne | [GarminSpo2](GarminSpo2.md) | Vnořený průměr SpO₂ bez počtu měření. |
| `heart_rate` | ne | [GarminHeartRate](GarminHeartRate.md) | Vnořená dvojice tepových polí; význam avg má doloženou odchylku. |
| `last_sync` | ne | string nebo null | Skutečný čas posledního zapsaného snapshotu; pro stáří je rozhodující více než obálkové date. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/garmin/today`](../operace/garmin.md#api-06a49954a80b834b)

## Chování při použití

Vnořená obálka cloudové cache. Povinné date:string, volitelné kroky/cíl/last_sync a vnořené objekty BodyBattery/Stress/Sleep/Spo2/HeartRate s prázdnými defaulty. Date není garantovaný den měření staré cache. Nejde o garmin_daily_data.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
