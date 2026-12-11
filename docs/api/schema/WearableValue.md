# Datový kontrakt WearableValue

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** ⭐ Hodnota VŽDY se zdrojem — holé číslo se odsud nevrací.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `value` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `source_label` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Nese jedno číslo s identifikátorem a názvem zdroje. Pydantic model value float, source string a source_label string, vše povinné. Nedefinuje konkrétní jednotku či klinický rozsah; význam určuje metrika a aggregation.

[Úplný kontrakt operace](../operace/wearables.md) · [Jednotky a rozhodování](../../technika/priorita-wearables.md) · [Reference](../../reference/backend/priorita-wearables.md).
