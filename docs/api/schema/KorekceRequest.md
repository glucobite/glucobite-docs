# Datový kontrakt KorekceRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** ⭐ B10: kalkulačka korekce bez jídla — stejné vstupy CGM / IOB / trend
jako ``SuggestRequest`` (bez jídla, porce a sacharidů).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `current_cgm` | ano | number; min 1.0, max 30.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `current_iob` | ne | number; min 0.0, max 50.0, výchozí `0.0` | Popis není součástí schématu; význam určuje operace a modul. |
| `current_trend` | ne | string; max. délka 20, výchozí `"stable"` | Popis není součástí schématu; význam určuje operace a modul. |
| `current_trend_rate` | ne | number; výchozí `0.0` | Popis není součástí schématu; význam určuje operace a modul. |
| `current_cgm_timestamp` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_fresh` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `client_unsynced_iob` | ne | number; min 0.0, max 50.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `client_dose_count_5h` | ne | integer; min 0.0, max 1000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `client_max_dose_ts` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `pen_step_u` | ne | number; max 5.0, větší než 0.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/bolus-calculator/korekce`](../operace/bolus_calculator.md#api-b18a2746d3dacd16)

## Význam v korekci a potvrzení

| Pole | Výklad |
|---|---|
| `current_cgm` | Povinná konečná glykémie 1–30 mmol/l. Pod 3,9 běží první hypo větev ještě před serverovým stale testem. |
| `current_iob` | Klientské IOB0–50 U, default 0. Server načte vlastní hodnotu a porovná autoritu. |
| `current_trend` | Text, default stable, maximálně 20 znaků. Není enum; jednotlivé matematické větve rozpoznávají konkrétní řetězce. |
| `current_trend_rate` | Konečná rychlost v mmol/l/min, default 0. Schéma nemá zde další číselné meze. |
| `current_cgm_timestamp` | Volitelný aware čas; při přítomnosti má jeho stáří přednost před cgm_fresh=true. |
| `cgm_fresh` | False vynutí stale; bez timestampu je pouze True přijaté jako čerstvé. |
| `client_unsynced_iob` | Volitelné konečné IOB nesynchronizovaných dávek 0–50 U. |
| `client_dose_count_5h` | Volitelný počet 0–1000; v porovnání autority pouze diagnostický údaj. |
| `client_max_dose_ts` | Volitelný aware čas nejnovější dávky, diagnostika. |
| `pen_step_u` | Volitelný kladný krok nejvýše 5 U, pouze převod Na pero; nemění suggested_dose. |

[Úplný průchod](../../technika/bolus-potvrzeni-korekce.md). Pole a meze převzaty ze současného původního schématu; při tvorbě dokumentace se samostatně nevykonávaly přes HTTP.

Aktuální původní Pydantic model byl následně vykonán v [dokumentačním ověření celého routeru](../../technika/bolus-router.md): hraniční a neplatné hodnoty, aware čas a ASGI validace. Podrobná [reference modelů a validátorů](../../reference/backend/bolus-router.md) odděluje validní typ od dostupnosti návrhu a jeho revalidace. Test nepoužil skutečný účet.
