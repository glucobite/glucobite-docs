# Datový kontrakt GarminSleep

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `duration_seconds` | ne | integer nebo null | Celková délka spánku v sekundách. |
| `score` | ne | integer nebo null | Skóre ze sleepScores.overall.value; není délka. |
| `deep_seconds` | ne | integer nebo null | Sekundy hlubokého spánku. |
| `light_seconds` | ne | integer nebo null | Sekundy lehkého spánku. |
| `rem_seconds` | ne | integer nebo null | Sekundy REM spánku. |
| `awake_seconds` | ne | integer nebo null | Sekundy bdění v rámci cloudového spánkového souhrnu. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.


## Chování při použití

Cloudový souhrn spánku. Duration_seconds,score,deep/light/rem/awake_seconds jsou nepovinné int/null. Jednotka většiny polí sekundy, score skóre. Neověřuje součet fází, nezápornost nebo to, ke které noci date skutečně patří.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
