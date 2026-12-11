# Datový kontrakt AppErrorsSummaryResponse

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Days a group_by popisují aplikovaný dotaz. Total_rows a total_events jsou samostatné celkové agregace; groups obsahuje jen nejvýše limit skupin. Jejich součet tedy nemusí pokrýt celý výběr. Generated_at je čas vytvoření odpovědi, nikoli poslední událost. Prázdný výběr má nuly a prázdný seznam; odpověď neslibuje atomický snapshot obou dotazů.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `group_by` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `total_events` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `total_rows` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `groups` | ano | pole: [AppErrorGroup](AppErrorGroup.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `generated_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/app-errors/summary`](../operace/app_errors.md#api-deab13fe0913cb06)
