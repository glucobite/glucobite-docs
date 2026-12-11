# Datový kontrakt GarminConnectResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `connected` | ano | boolean | Úspěšné dokončení connect, běžně true. |
| `message` | ano | string | Lidská zpráva o připojení. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin/connect`](../operace/garmin.md#api-d6c1e19a85678dcc)

## Chování při použití

Výsledek připojení cloudového účtu. Povinné connected:boolean a message:string. True potvrzuje úspěšný průchod connect, nikoli úplnost historie.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
