# Datový kontrakt GarminCIQDataRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum původního routeru 18. října 2026. [Celý datový průchod](../../technika/garmin-ciq-prenos.md) vysvětluje čas, jednotky a omezení.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `heart_rate` | ne | integer nebo null | Tep v bpm; tento kompatibilní model nemá rozsah batch. |
| `body_battery` | ne | integer nebo null | Body Battery, skóre; chybění/null není nula. |
| `stress` | ne | integer nebo null | Stres, skóre; zde bez rozsahové validace. |
| `steps` | ne | integer nebo null | Denní počet kroků; číselná nula je platný údaj. |
| `timestamp` | ne | integer nebo null | Unix sekundy měření; kladný čas se použije, chybění/null/nekladný se nahradí serverovým now. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/data`](../operace/garmin_ciq.md#api-fd665ecce722ae25)

## Chování při použití

Přijímá jeden starší push čtyř základních metrik. Pět nepovinných int/null polí: heart_rate, body_battery, stress, steps, timestamp. Bez ge/le a bez časových mezí; neaplikuje limity nového batch. Pydantic provádí svou konverzi typu, ne klinickou validaci. Chybějící metrika se ukládá jako null při vložení, při konfliktu původní neprázdnou hodnotu zachová.

[Reference implementace](../../reference/backend/garmin-ciq-prenos.md) · [Ověření a meze](../../technika/garmin-ciq-prenos.md).
