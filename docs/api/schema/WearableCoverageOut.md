# Datový kontrakt WearableCoverageOut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `label` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `days_present` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `coverage_pct` | ano | number | Popis není součástí schématu; význam určuje operace a modul. |
| `last_date` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `gap_days` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `ever` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `needs_attention` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `configured` | ne | boolean; výchozí `true` | Popis není součástí schématu; význam určuje operace a modul. |
| `state` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `connected_since` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Přenáší stav jednoho připojeného a sledovaného wearable zdroje. Povinné source,label,days_present,coverage_pct,ever a needs_attention. Datum/gap/connected_since mohou chybět; configured defaultTrue, state volitelnýstring. Vynechaný zdroj se neztotožňuje s položkou 0%. Datové typy samy nezaručují pokrytí všech metrik v daném dni.

[Pravidla a jednotky](../../medicina/proaktivni-signaly.md) · [Chování API](../operace/alerts.md) · [Reference modelu](../../reference/backend/proaktivni-signaly.md). Strukturální schéma zde není důkaz klinické validity ani doručení; význam byl ověřen v rámci 31karet a93kontrol služby/routeru.
