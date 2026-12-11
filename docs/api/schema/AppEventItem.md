# Datový kontrakt AppEventItem

<!-- udalosti-aplikace-vyznam -->
## Význam a meze

Typ1–60znaků, čas události povinně s pásmem a klíč 1–64znaků identifikují jednu doplňkovou událost. Payload je null nebo libovolný vnořený objekt, nikoli diagnostický allowlist. Může nést zdravotní kontext; význam a jednotky závisí na event_type. Samotné schéma payload neanonymizuje a nepřevádí jednotky.

**Vlastník:** serverová analytika péče. Výklad vychází z původních modelů a izolovaného ověření; viz [operace](../operace/app_events.md), [datový tok](../../technika/udalosti-aplikace.md) a [evidence vydání](../../zmeny/vydani.md).

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Single app event in a batch request (F4 catch-all logger).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `event_type` | ano | string; min. délka 1, max. délka 60 | Popis není součástí schématu; význam určuje operace a modul. |
| `event_ts` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `payload` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string; min. délka 1, max. délka 64 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

