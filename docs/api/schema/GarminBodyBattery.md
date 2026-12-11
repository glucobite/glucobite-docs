# Datový kontrakt GarminBodyBattery

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `charged` | ne | integer nebo null | Souhrn nabití Body Battery dodaný cloudem; seznamový parser sčítá pravdivé hodnoty. |
| `drained` | ne | integer nebo null | Souhrn vyčerpání Body Battery dodaný cloudem. |
| `highest` | ne | integer nebo null | Nejvyšší úroveň ze souhrnu. |
| `lowest` | ne | integer nebo null | Nejnižší úroveň ze souhrnu; seznamový parser nulové úrovně vynechá. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.


## Chování při použití

Čtyři pole Body Battery cloudového snapshotu. Nepovinnéint/null charged,drained,highest,lowest; bez meze 0–100. Nabito/vybito jsou jiné veličiny než momentální skóre a dennímaximum/minimum.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
