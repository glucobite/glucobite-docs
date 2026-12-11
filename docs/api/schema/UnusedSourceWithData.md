# Datový kontrakt UnusedSourceWithData

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jedna položka ``sources[]`` z ``GET /export/unused-sources-with-data``.

Mobil je tolerantní (chybějící ``label`` ⇒ použije ``key``, chybějící
``days_with_data`` ⇒ 0, položka bez ``key`` se zahodí) — my ale posíláme
vždy všechno, ať dialog nikdy neukazuje technický klíč místo jména.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `label` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `intent` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `days_with_data` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

