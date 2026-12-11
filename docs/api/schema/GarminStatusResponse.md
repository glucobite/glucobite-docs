# Datový kontrakt GarminStatusResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `connected` | ano | boolean | Aktivita uložené cloudové vazby; nikoli zkouška současného přihlášení. |
| `last_sync` | ne | string nebo null | ISO čas posledního zapsaného snapshotu, může být starý nebo null. |
| `garmin_email` | ne | string nebo null | Uložený e-mail cloudové vazby vlastního účtu; není maskovaný hint hodinek. |
| `rate_limited` | ne | boolean; výchozí `false` | Zda stále trvá uložený cooldown. |
| `rate_limited_until` | ne | string nebo null | ISO konec stále platného cooldownu, jinak null; prošlou hodnotu čtení nemaže. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/garmin/status`](../operace/garmin.md#api-d8cf4e62b5b535bc)

## Chování při použití

Stav uloženého cloudového spojení. Connected povinné, last_sync/email volitelné string/null, rate_limited defaultFalse a rate_limited_until volitelný string. Časy nejsou v tomto modelu validované datetime; připojeno není živá zkouška relace.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
