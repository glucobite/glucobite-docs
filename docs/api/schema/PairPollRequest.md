# Datový kontrakt PairPollRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `device_id` | ano | string; min. délka 1, max. délka 64 | Tatáž identita instalace jako při init, po Trim; jiná instalace nemůže vyzvednout párování. |
| `code` | ano | string; min. délka 1, max. délka 64 | Aktuální kód hodinek po Trim a následné normalizaci ve službě. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-poll`](../operace/garmin_ciq.md#api-173ed455659d4bd9)

## Chování při použití

Kód a identita instalace při doptávání hodinek. Oba povinné stringy code/device_id mají 1–64 znaků a procházejí globálním Trim. Rezervované legacy-app tu nemá vlastní schema validator, ale service jej vrátí jako invalid. Sériové číslo není zamýšleným device_id.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
