# Datový kontrakt AppErrorsListResponse

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Items jsou poslední vlastní mobilní chyby v limitu, mohou být prázdné. Server_time je čas sestavení odpovědi, nikoli poslední přijaté měření nebo chyba. Neobsahuje kurzor, celkový počet nebo příznak dalších stránek; prázdný či krátký výsledek je třeba vykládat společně s časovým oknem.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `items` | ano | pole: [AppErrorRead](AppErrorRead.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `server_time` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/app-errors/recent`](../operace/app_errors.md#api-4889b046df480947)
