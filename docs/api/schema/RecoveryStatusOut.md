# Datový kontrakt RecoveryStatusOut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `status` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `hrv_today` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `hrv_baseline` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `readiness_today` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `readiness_baseline` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `available` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `as_of` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `stale` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Zpřístupňuje klasifikaci regenerace spolu s dostupností a podklady. Povinné status a available; volitelné float HRV/readiness a baseline, as_of string/None a stale False. Normal není důkaz dostupnosti. Datové validace nejsou novou klinickou kontrolou. Plní se výsledkem compute_recovery_status.

[Pravidla a jednotky](../../medicina/proaktivni-signaly.md) · [Chování API](../operace/alerts.md) · [Reference modelu](../../reference/backend/proaktivni-signaly.md). Strukturální schéma zde není důkaz klinické validity ani doručení; význam byl ověřen v rámci 31karet a93kontrol služby/routeru.
