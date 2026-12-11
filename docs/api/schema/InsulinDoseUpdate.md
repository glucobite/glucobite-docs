# Datový kontrakt InsulinDoseUpdate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** M290b: Partial update for an insulin dose.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `amount` | ne | number; max 100.0, větší než 0.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_subtype` | ne | string; max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `insulin_type` | ne | string; volby `"rapid"`, `"long"`, `"slow"`, `"mixed"` nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_prime` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PATCH `/api/v1/insulin/doses/{dose_id}`](../operace/insulin.md#api-3dfcbb2553131016)
