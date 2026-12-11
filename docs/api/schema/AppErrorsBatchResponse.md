# Datový kontrakt AppErrorsBatchResponse

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Accepted_count je počet nově vložených řádků, duplicate_count počet opakovaných klíčů v dávce nebo DB. Nejde o součet occurrence_count. Rejected_items obsahuje index od nuly ve vstupním seznamu a důvod, například empty_error_kind nebo třídu chyby insertu. I accepted_count 0 a samé odmítnuté položky mohou přijít s HTTP 201. Současný ErrorTelemetry mobilu tělo nevyhodnocuje a po 2xx dávku považuje za vyřízenou.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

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

- [POST `/api/v1/app-errors`](../operace/app_errors.md#api-d5074c5de9a0ea4b)
