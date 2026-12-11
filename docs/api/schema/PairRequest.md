# Datový kontrakt PairRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt a významový přezkum původního routeru/služby 18. října 2026. Strukturální omezení níže doplňuje [stavový průchod párování](../../technika/garmin-parovani-server.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `code` | ano | string; min. délka 1, max. délka 64 | Kód dříve vydaný přihlášenému účtu přes pair-code; služba jej normalizuje. |
| `device_id` | ano | string; min. délka 1, max. délka 64 | Identita instalace, pro kterou se vydá přístup; bez automatického Trim v tomto starším modelu. |
| `device_model` | ne | string; max. délka 64 nebo null | Volitelný popis zařízení; chybění/null dovoleno, neznámý název je v tokenu unknown. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/pair`](../operace/garmin_ciq.md#api-d556b1e0deec7c0f)

## Chování při použití

Vstup starší výměny kódu za token. Povinné code a device_id mají 1–64 znaků, device_model je volitelný/null do 64 znaků. Na rozdíl od nového init/poll se globálně netrimují; device_id tvořený mezerou proto typově projde. Vlastníka určí spotřebovaný legacy kód.

[Přesná reference schématu a handlerů](../../reference/backend/garmin-parovani.md) · [Transakce, chyby a rozsah ověření](../../technika/garmin-parovani-server.md).
