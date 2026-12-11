# Datový kontrakt GarminStress

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `avg` | ne | integer nebo null | Průměr/slovníkový souhrn stresu podle cloudové odpovědi; nulové hodnoty mohou v parseru zaniknout. |
| `max` | ne | integer nebo null | Nejvyšší stres podle cloudové odpovědi. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.


## Chování při použití

Cloudový souhrn stresu. Avg/max jsou volitelné int/null bez rozsahu. Parser může nulu vynechat a u seznamu používá kladné body; nulová měření zbatch a denní agregace proto nejsou stejný výpočet.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
