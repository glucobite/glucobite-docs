# Datový kontrakt LabResultUpdate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `test_code` | ne | string; min. délka 1, max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `value` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `unit` | ne | string; min. délka 1, max. délka 30 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ref_low` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ref_high` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `taken_at` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ne | string; volby `"manual"`, `"doc"` nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string; max. délka 500 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PATCH `/api/v1/labs/results/{result_id}`](../operace/labs.md#api-1f2962212c299bdd)
