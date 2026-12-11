# Datový kontrakt PairInitRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `device_id` | ano | string; min. délka 1, max. délka 64 | Identita instalace hodinek, po Trim 1–64 znaků; legacy-app odmítá vlastní validator. |
| `device_model` | ne | string; max. délka 40 nebo null | Volitelný popis modelu po Trim, nejvýše 40 znaků; žádná záruka autentického hardwaru. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-init`](../operace/garmin_ciq.md#api-6ef03a7edd78ae18)

## Chování při použití

Vstup vydání kódu z nepřipojených hodinek. ConfigDict stripuje whitespace ve string polích. Povinné device_id1–64 znaků, volitelný/null device_model do 40 znaků. Validator odmítne legacy-app, prázdný po Trim neprojde. Nepožaduje prefix ciq-, kryptografickou náhodnost nebo důkaz fyzického zařízení.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
