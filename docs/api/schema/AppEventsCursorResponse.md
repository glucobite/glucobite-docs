# Datový kontrakt AppEventsCursorResponse

<!-- udalosti-aplikace-vyznam -->
## Význam a meze

Items je omezený výběr vlastních událostí, server_time čas odpovědi. Next_cursor je sice součástí modelu, ale původní route jej vždy nastavuje null. Since používá pouze striktní čas bez druhého klíče, takže při shodných časech přes hranici limitu není úplnost dalších stránek zaručena.

**Vlastník:** serverová analytika péče. Výklad vychází z původních modelů a izolovaného ověření; viz [operace](../operace/app_events.md), [datový tok](../../technika/udalosti-aplikace.md) a [evidence vydání](../../zmeny/vydani.md).

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Cursor-based paginated response for app events (mirror glucose).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `items` | ano | pole: [AppEventRead](AppEventRead.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `next_cursor` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `server_time` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/app-events`](../operace/app_events.md#api-a24322f7ad26e8ed)
