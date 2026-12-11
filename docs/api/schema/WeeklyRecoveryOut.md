# Datový kontrakt WeeklyRecoveryOut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `flag` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `glucose_cv` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `hrv_z` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `week_hrv_mean` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `baseline_hrv_mean` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Nese týdenní souběh CV a HRV. Flag povinné bool, glucose_cv,hrv_z a oba průměry volitelné float. Jednotky: procenta, bezrozměrné z a HRV ms. None znamená nevyčíslitelnou část, False samo neprokazuje dostupnost obou vstupů.

[Pravidla a jednotky](../../medicina/proaktivni-signaly.md) · [Chování API](../operace/alerts.md) · [Reference modelu](../../reference/backend/proaktivni-signaly.md). Strukturální schéma zde není důkaz klinické validity ani doručení; význam byl ověřen v rámci 31karet a93kontrol služby/routeru.
