# Datový kontrakt BatchRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum původního routeru 18. října 2026. [Celý datový průchod](../../technika/garmin-ciq-prenos.md) vysvětluje čas, jednotky a omezení.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `device_id` | ne | string; max. délka 64 nebo null | Volitelné ID instalace pro starý token bez vlastního device_id; ověřený claim má přednost. |
| `metrics` | ne | object | Slovník metrika→seznam [Unix sekundy,hodnota]. Vnitřní Any filtruje parser; celý dict má standardně prázdný default. |
| `activities` | ne | typ schématem neurčen nebo null | Volitelný seznam intervalů aktivit; tolerantní parser řeší obsah a počítá odmítnutí. |
| `widget_version` | ne | typ schématem neurčen nebo null | Oznámená verze widgetu; validuje až tokenová služba, vadný tvar nemá zablokovat vzorky. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/batch`](../operace/garmin_ciq.md#api-165299570317da4e)

## Chování při použití

Přijímá dávku metrik, dokončených aktivit a verzi widgetu. device_id volitelné/null max 64. metrics je dict[str,Any] default nový prázdný slovník; chybný vnitřní vzorek má filtrovat parser, ale ne-dict/null metrics nepřijímá samotný model. activities a widget_version jsou Any/null. Neznámá pole Pydantic standardně ignoruje. Limity 200vzorků/20aktivit jsou v handleru, ne ve schématu.

[Reference implementace](../../reference/backend/garmin-ciq-prenos.md) · [Ověření a meze](../../technika/garmin-ciq-prenos.md).
