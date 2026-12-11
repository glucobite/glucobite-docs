# Datový kontrakt AppEventsBatchCreate

<!-- udalosti-aplikace-vyznam -->
## Význam a meze

Povinný seznam events má 1–500 položek. Chybná struktura jediné položky odmítne celé tělo 422. Původní mobilní DAO vybírá default 200 čekajících, což je samostatné omezení klienta. Při opakování se zachovávají idempotentní klíče.

**Vlastník:** serverová analytika péče. Výklad vychází z původních modelů a izolovaného ověření; viz [operace](../operace/app_events.md), [datový tok](../../technika/udalosti-aplikace.md) a [evidence vydání](../../zmeny/vydani.md).

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Batch of app events (max 500 per request) — stejný vzor jako glucose.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `events` | ano | pole: [AppEventItem](AppEventItem.md); min. počet 1, max. počet 500 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/app-events`](../operace/app_events.md#api-d63b5c2ca5977483)
