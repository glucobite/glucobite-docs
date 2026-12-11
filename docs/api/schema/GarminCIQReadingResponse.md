# Datový kontrakt GarminCIQReadingResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum původního routeru 18. října 2026. [Celý datový průchod](../../technika/garmin-ciq-prenos.md) vysvětluje čas, jednotky a omezení.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `timestamp` | ano | string (date-time) | Čas tohoto kompatibilního řádku, ISO datetime. |
| `heart_rate` | ne | integer nebo null | Tep v bpm v tomto okamžiku, nebo null. |
| `body_battery` | ne | integer nebo null | Body Battery v tomto okamžiku, nebo null. |
| `stress` | ne | integer nebo null | Skóre stresu v tomto okamžiku, nebo null. |
| `steps` | ne | integer nebo null | Denní čítač odečtený v tomto okamžiku, nebo null. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/garmin-ciq/history`](../operace/garmin_ciq.md#api-33215443e13e51a8)

## Chování při použití

Přenáší historický řádek kompatibilních metrik. Povinný datetime timestamp a čtyři nepovinné int/null hodnoty; from_attributes dovoluje čtení ORM. Neobsahuje device_id, source ani ostatní metriky batch. Jedna řádka může mít pouze jednu neprázdnou metriku, což musí respektovat graf.

[Reference implementace](../../reference/backend/garmin-ciq-prenos.md) · [Ověření a meze](../../technika/garmin-ciq-prenos.md).
