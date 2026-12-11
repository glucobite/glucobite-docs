# Datový kontrakt WearableDailyResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `days` | ano | pole: [WearableDay](WearableDay.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `sources` | ano | object | Popis není součástí schématu; význam určuje operace a modul. |
| `aggregation` | ano | object | Popis není součástí schématu; význam určuje operace a modul. |
| `missing` | ano | pole: string | Popis není součástí schématu; význam určuje operace a modul. |
| `not_configured` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/wearables/daily`](../operace/wearables.md#api-23f9943a13dcbabf)

## Ověřený význam

Spojí denní výsledky, provenienci a důvody chybějících metrik. Povinné days, sources, aggregation a missing; not_configured výchozí prázdný seznam. Sources jsou počty vybraných dnů po metrikách. Žádné součty měření napříč zařízeními ani záruka měřicí kvality.

[Úplný kontrakt operace](../operace/wearables.md) · [Jednotky a rozhodování](../../technika/priorita-wearables.md) · [Reference](../../reference/backend/priorita-wearables.md).
