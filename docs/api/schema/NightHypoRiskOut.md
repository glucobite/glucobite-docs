# Datový kontrakt NightHypoRiskOut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `level` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `score` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `factors` | ano | pole: string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Nese úroveň, bodové skóre a textové faktory nočního signálu. Povinné level string, score int, factors seznam string. Model nestanoví rozsah 0–100 ani enum, význam určuje služba. Skóre není pravděpodobnost.

[Pravidla a jednotky](../../medicina/proaktivni-signaly.md) · [Chování API](../operace/alerts.md) · [Reference modelu](../../reference/backend/proaktivni-signaly.md). Strukturální schéma zde není důkaz klinické validity ani doručení; význam byl ověřen v rámci 31karet a93kontrol služby/routeru.
