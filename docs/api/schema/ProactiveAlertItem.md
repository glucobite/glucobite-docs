# Datový kontrakt ProactiveAlertItem

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `type` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `fired_at` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `message` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `extra` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Popisuje jednu uloženou proaktivní událost v API odpovědi. Pydantic: type, fired_at a aktuálně lokalizované message jsou povinné řetězce, extra volitelný slovník. Fired_at není zde typově AwareDatetime. Uložený extra.message může mít jiný jazyk než message. Bez metod se zápisem; vytváří handler.

[Pravidla a jednotky](../../medicina/proaktivni-signaly.md) · [Chování API](../operace/alerts.md) · [Reference modelu](../../reference/backend/proaktivni-signaly.md). Strukturální schéma zde není důkaz klinické validity ani doručení; význam byl ověřen v rámci 31karet a93kontrol služby/routeru.
