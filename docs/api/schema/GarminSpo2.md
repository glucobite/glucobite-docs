# Datový kontrakt GarminSpo2

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `avg` | ne | number nebo null | Cloudový průměr SpO₂; u seznamu bodový průměr na desetinu. Výstupní model nemá vlastní finite/range validaci. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.


## Chování při použití

Cloudový průměr SpO₂. Avg volitelnéfloat/null, bez vlastní validace konečnosti či rozsahu; jde o výstupní model, ne FiniteFloatModel. Chybění není 0 % a model neobsahuje počet vzorků.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
