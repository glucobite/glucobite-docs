# Datový kontrakt WearableDay

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `date` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `metrics` | ano | object | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Sdružuje metriky jednoho kalendářního data. Date je povinný string, metrics mapa názvu na WearableValue. Chybějící metriku nevytváří jako nulu. Model sám nepřepočítává pásmo.

[Úplný kontrakt operace](../operace/wearables.md) · [Jednotky a rozhodování](../../technika/priorita-wearables.md) · [Reference](../../reference/backend/priorita-wearables.md).
