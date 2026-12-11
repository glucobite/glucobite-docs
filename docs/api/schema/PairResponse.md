# Datový kontrakt PairResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `device_token` | ano | string | Tajný přístupový token zařízení; ukládá se zabezpečeně a předává autentizační vrstvě. |
| `expires_in_days` | ano | integer | Platnost nového device tokenu v dnech; aktuálně 365, ne platnost kódu. |
| `user_hint` | ano | string | Maskovaná nápověda účtu pro kontrolu uživatelem; první znak a celá doména mohou zůstat viditelné. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair`](../operace/garmin_ciq.md#api-d556b1e0deec7c0f)
- [POST `/api/v1/garmin-ciq/pair-poll`](../operace/garmin_ciq.md#api-173ed455659d4bd9)

## Chování při použití

Přístupový údaj dokončeného párování. Povinné device_token:string, expires_in_days:int a user_hint:string. Token je tajný, hint maskovaný email s celou doménou;365 dní v aktuální tokenové službě není životnost pětiminutového párovacího kódu.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
