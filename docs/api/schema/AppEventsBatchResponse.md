# Datový kontrakt AppEventsBatchResponse

<!-- udalosti-aplikace-vyznam -->
## Význam a meze

Accepted_count a duplicate_count jsou počty řádků. Rejected_items je seznam původních indexů a důvodů. HTTP 201 může doprovázet nulové přijetí. Mobilní událostní synchronizace porovnává součet s odeslanou dávkou a ponechá odmítnuté nebo celý nesoulad pending. Doménový ukazatel úspěchu klienta přesto může označit tento průchod jako OK.

**Vlastník:** serverová analytika péče. Výklad vychází z původních modelů a izolovaného ověření; viz [operace](../operace/app_events.md), [datový tok](../../technika/udalosti-aplikace.md) a [evidence vydání](../../zmeny/vydani.md).

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `accepted_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `duplicate_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `rejected_items` | ne | pole: [schemas__app_event__RejectedItem](schemas__app_event__RejectedItem.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/app-events`](../operace/app_events.md#api-d63b5c2ca5977483)
