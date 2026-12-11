# Datový kontrakt SyncEntityResult

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `accepted` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `duplicates` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `updated` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `conflicts` | ne | pole: typ schématem neurčen | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

