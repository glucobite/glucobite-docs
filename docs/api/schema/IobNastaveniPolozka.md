# Datový kontrakt IobNastaveniPolozka

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `insulin_subtype` | ano | string; min. délka 1, max. délka 50 | Popis není součástí schématu; význam určuje operace a modul. |
| `dia_min` | ne | integer; min 0.0, max 10000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `peak_min` | ne | integer; min 0.0, max 10000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

