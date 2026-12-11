# Datový kontrakt SecondRiseDeclarationUpdate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Ruční zadání pizza efektu u jídla (2026-08-07).

⛔ Schválně tu NENÍ pole pro počet jednotek druhé dávky. Jednotky smí
pocházet jen z naměřených protokolů a ručně zadaný příznak nesmí měnit výši dávky.
(Popis je zkrácený z docstringu schématu `backend/schemas/meal.py`.)
Rozbor: ``services/delayed_absorption.py``.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `has_second_rise` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `delay_min` | ne | integer; min 20.0, max 300.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `acknowledge_measurement` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PUT `/api/v1/meals/{meal_id}/delayed-absorption`](../operace/meals.md#api-67c845b7f2f83dc7)
