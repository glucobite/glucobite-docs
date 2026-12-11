# Datový kontrakt GarminSyncResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum současného routeru/služby 18. října 2026. [Denní souhrny a jejich původ](../../technika/garmin-denni-souhrny.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `synced` | ano | boolean | Dokončení fetch_today; nezaručuje neprázdnost každé metriky ani doplnění historie. |
| `message` | ano | string | Text výsledku synchronizace. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin/sync`](../operace/garmin.md#api-311a09d59506553b)

## Chování při použití

Výsledek ručního nového cloudového snapshotu. Povinné synced:boolean/message:string; úspěšná odpověď nezaručuje neprázdnost každé metriky a nepředstavuje dokončený backfill.

[Reference definic](../../reference/backend/garmin-denni-souhrny.md) · [Ověření a meze](../../technika/garmin-denni-souhrny.md).
