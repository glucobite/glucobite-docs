# Datový kontrakt schemas__app_event__RejectedItem

<!-- udalosti-aplikace-vyznam -->
## Význam a meze

Index označuje pozici od nuly v původním odeslaném poli, reason je důvod odmítnutí. Tento sdílený model sám neověřuje nezápornost/rozsah indexu ani délku důvodu. App-events vrací při chybě insertu celý str(exc), app-errors používá třídu výjimky; bezpečnost obsahu důvodu tedy nelze odvodit z názvu tohoto společného modelu.

**Vlastník:** serverová analytika péče. Výklad vychází z původních modelů a izolovaného ověření; viz [operace](../operace/app_events.md), [datový tok](../../technika/udalosti-aplikace.md) a [evidence vydání](../../zmeny/vydani.md).

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `index` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `reason` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

