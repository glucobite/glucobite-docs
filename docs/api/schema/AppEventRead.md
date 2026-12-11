# Datový kontrakt AppEventRead

<!-- udalosti-aplikace-vyznam -->
## Význam a meze

Id je serverový řádek, event_ts čas klientské události a created_at čas vložení; oba časy mají pásmo. Payload se dešifruje v routeru mimo ORM. Idempotency_key se vrací, user_id nikoli. Null payload znamená bez obsahu, ne chybu dešifrování; ta může přerušit celou odpověď.

**Vlastník:** serverová analytika péče. Výklad vychází z původních modelů a izolovaného ověření; viz [operace](../operace/app_events.md), [datový tok](../../technika/udalosti-aplikace.md) a [evidence vydání](../../zmeny/vydani.md).

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `event_type` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `event_ts` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `payload` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

