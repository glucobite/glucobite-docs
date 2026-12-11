# Datový kontrakt ProactiveAlertsResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `active_alerts` | ano | pole: [ProactiveAlertItem](ProactiveAlertItem.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `recovery_status` | ano | [RecoveryStatusOut](RecoveryStatusOut.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `night_hypo_risk` | ano | [NightHypoRiskOut](NightHypoRiskOut.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `post_exercise` | ano | [PostExerciseOut](PostExerciseOut.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `weekly_recovery_variability` | ano | [WeeklyRecoveryOut](WeeklyRecoveryOut.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `wearables_coverage` | ano | pole: [WearableCoverageOut](WearableCoverageOut.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `risky_hours` | ano | [RiskyHoursOut](RiskyHoursOut.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `server_time` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/alerts/proactive`](../operace/alerts.md#api-bab73a3278e717b1)

## Ověřený význam

Skládá aktuální signály a dříve uložené aktivní události. Všech osm hlavních polí je povinných: active_alerts, šest skupin signálů a server_time. Vnořené modely validují strukturu. Server_time je string a vzniká před výpočty; nedokládá čerstvost jednotlivých zdrojů. Prázdné seznamy jsou platné.

[Pravidla a jednotky](../../medicina/proaktivni-signaly.md) · [Chování API](../operace/alerts.md) · [Reference modelu](../../reference/backend/proaktivni-signaly.md). Strukturální schéma zde není důkaz klinické validity ani doručení; význam byl ověřen v rámci 31karet a93kontrol služby/routeru.
