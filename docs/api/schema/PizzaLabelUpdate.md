# Datový kontrakt PizzaLabelUpdate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** `ano` = pizza (druhá) dávka, `ne` = korekce (⛔ do pizza detekce ani
velikosti druhé dávky), `null` = vzít odpověď zpět (neoznačeno).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `pizza_label` | ano | string; volby `"ano"`, `"ne"` nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PATCH `/api/v1/insulin/doses/{dose_id}/pizza-label`](../operace/insulin.md#api-da8fdec567ecf43a)
