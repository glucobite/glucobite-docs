# Datový kontrakt PairCodeResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `code` | ano | string | Osmiznakový kód starší cesty, zobrazený s pomlčkou; zadává se do staršího klienta. |
| `expires_in_seconds` | ano | integer | Původní platnost od vydání v sekundách; aktuálně 600. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-code`](../operace/garmin_ciq.md#api-f3e43b45cbec049b)

## Chování při použití

Kód starší cesty a jeho platnost. Povinné code:string a expires_in_seconds:int, služba standardně 600s. Schéma samo nekontroluje abecedu, délku nebo kladnost sekund.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
