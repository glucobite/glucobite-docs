# Datový kontrakt PairLookupRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `code` | ano | string; min. délka 1, max. délka 64 | Kód opsaný z hodinek; služba normalizuje oddělovače a vyžaduje osm znaků. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-lookup`](../operace/garmin_ciq.md#api-35a24388eb87a438)

## Chování při použití

Kód opsaný do přihlášeného telefonu. Povinný string code 1–64 znaků. Samotný model neomezuje abecedu; service normalizuje a vyžaduje délku 8. Neplatný tvar těla je 422, nenalezený normalizovaný kód doménově 400.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
