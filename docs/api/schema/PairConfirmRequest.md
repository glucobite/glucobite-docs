# Datový kontrakt PairConfirmRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `code` | ano | string; min. délka 1, max. délka 64 | Stejný kód jako v náhledu, znovu se kontroluje jeho stav a expirace. |
| `pairing_id` | ano | string; min. délka 1, max. délka 128 | Spojka beze změny přenesená z lookup; schéma nevyžaduje ASCII/hex, což vede k doložené výjimce pro ne-ASCII. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-confirm`](../operace/garmin_ciq.md#api-3b58522b881b6122)

## Chování při použití

Kód a spojka, které uživatel právě schválil. Povinné code 1–64 a pairing_id1–128 znaků. Nepožaduje 32hex znaků nebo ASCII. Chybějící pairing_id neprojde schema validací 422, nesedící platný ASCII řetězec končí 400; ne-ASCII může v service vyvolat neobslouženou TypeError.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
