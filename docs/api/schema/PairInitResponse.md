# Datový kontrakt PairInitResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `code` | ano | string | Nový osmiznakový kód zobrazený jako XXXX-XXXX; dosud bez vlastníka. |
| `expires_in_seconds` | ano | integer | Původní TTL v sekundách, aktuálně 300; hodiny klienta jej neprodlužují. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-init`](../operace/garmin_ciq.md#api-6ef03a7edd78ae18)

## Chování při použití

Kód zobrazený na hodinkách a celé původní TTL. Povinné code:string, expires_in_seconds:int; aktuální service vrací formát 4-4 a300s. Model nemá další regex nebo kladnou mez sekund.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
