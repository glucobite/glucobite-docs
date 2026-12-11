# Datový kontrakt AppErrorsBatchCreate

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Povinné JSON tělo POST. Errors je seznam 1–200 platných AppErrorItem; mobilní dávka je v současném klientu nejvýše 50. Device je volitelný kvůli starším klientům a nedostupným pluginům. Jediná schema-invalid položka odmítne celé tělo s 422. Servisní odmítnutí po úspěšné validaci se naopak objeví v rejected_items odpovědi 201.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Dávka chyb. Strop 200/req (menší než app-events: položky jsou tlustší
o stack trace a chodí v návalech po výpadku sítě).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `errors` | ano | pole: [AppErrorItem](AppErrorItem.md); min. počet 1, max. počet 200 | Popis není součástí schématu; význam určuje operace a modul. |
| `device` | ne | [AppErrorDeviceContext](AppErrorDeviceContext.md) nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/app-errors`](../operace/app_errors.md#api-d5074c5de9a0ea4b)
