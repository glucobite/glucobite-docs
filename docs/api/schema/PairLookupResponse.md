# Datový kontrakt PairLookupResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `device_model` | ne | string nebo null | Popis modelu, null znamená neznámý model při jinak úspěšném náhledu. |
| `expires_in_seconds` | ano | integer | Celé zbývající sekundy při náhledu; zaokrouhlení dolů, nula už není úspěch. |
| `pairing_id` | ano | string | HMAC spojka pro potvrzení téhož kódu; není device token a neváže účet ani relaci. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-lookup`](../operace/garmin_ciq.md#api-35a24388eb87a438)

## Chování při použití

Náhled modelu a spojka pro následné potvrzení. device_model volitelný/null, expires_in_seconds povinné celé zbývající sekundy a pairing_id povinný string. Neobsahuje owner/device_id. Klient spojku předá ke stejnému kódu; neprezentuje ji jako údaj pro uživatele nebo samostatný token.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
