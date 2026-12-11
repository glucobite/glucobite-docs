# Datový kontrakt PairConfirmResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `device_model` | ne | string nebo null | Model právě potvrzeného párování; null je platný neznámý model, nikoli neúspěch. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair-confirm`](../operace/garmin_ciq.md#api-3b58522b881b6122)

## Chování při použití

Model zařízení po přiřazení kódu účtu. Jediné pole device_model je volitelné/null. Úspěch 200 s null je legitimní neznámý model, nikoli selhání. Odpověď neobsahuje device token, ten si teprve vyzvednou hodinky.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
