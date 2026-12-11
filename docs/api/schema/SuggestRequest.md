# Datový kontrakt SuggestRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `meal_id` | ano | integer; min 0.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `portions` | ne | number; výchozí `1.0` | Popis není součástí schématu; význam určuje operace a modul. |
| `portion_unit` | ne | string; min. délka 1, max. délka 50 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `current_cgm` | ano | number; min 1.0, max 30.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `current_iob` | ne | number; min 0.0, max 50.0, výchozí `0.0` | Popis není součástí schématu; význam určuje operace a modul. |
| `current_trend` | ne | string; výchozí `"stable"` | Popis není součástí schématu; význam určuje operace a modul. |
| `current_trend_rate` | ne | number; výchozí `0.0` | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_grams` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `current_cgm_timestamp` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `cgm_fresh` | ne | boolean nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `client_unsynced_iob` | ne | number; min 0.0, max 50.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `client_dose_count_5h` | ne | integer; min 0.0, max 1000.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `client_max_dose_ts` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_event_local_uuid` | ne | string; min. délka 1, max. délka 64 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `pen_step_u` | ne | number; max 5.0, větší než 0.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/bolus-calculator/suggest`](../operace/bolus_calculator.md#api-77317cd2321dbd86)

## Význam jednotlivých polí návrhu k jídlu

| Pole | Význam a aktuální validace |
|---|---|
| meal_id | Povinné celé číslo ≥0; nula je jídlo bez serverové předlohy |
| portions | Skutečné množství, default 1; konečné číslo 0,01–2000 včetně, nikoli obecně počet katalogových porcí |
| portion_unit | Volitelný text délky 1–50, musí souhlasit s katalogovou jednotkou pro přímý poměr; není univerzální převodník g/kg |
| current_cgm | Povinná konečná glykémie 1–30 mmol/l |
| current_iob | Konečné klientské IOB 0–50 U, default 0; server určí vlastní autoritu |
| current_trend | Text, default stable; zde není enum ani max_length20 jako v KorekceRequest |
| current_trend_rate | Konečná rychlost mmol/l/min, default 0, bez dalšího rozsahu ve schématu |
| carbs_grams | Null nebo konečné kladné sacharidy celé porce; tvrdý strop schématu 2000 g, následný limit profilu, při chybějícím nastavení 500 g |
| current_cgm_timestamp | Volitelný aware čas měření; při přítomnosti rozhoduje jeho stáří i při cgm_fresh=true |
| cgm_fresh | Volitelný bool; false vynutí stale, bez timestampu je pouze true dokladem čerstvosti pro službu |
| client_unsynced_iob | Volitelné konečné IOB nesynchronizovaných dávek 0–50 U |
| client_dose_count_5h | Volitelný diagnostický počet 0–1000, není přímý násobitel dávky |
| client_max_dose_ts | Volitelný aware čas poslední klientské dávky; diagnostika |
| meal_event_local_uuid | Volitelný text délky 1–64; vazba jídla, nikoli idempotentní klíč POST suggest |
| pen_step_u | Volitelný konečný kladný krok nejvýše 5 U pro Na pero; nepřepisuje základní matematické suggested_dose |

Nekonečné/nekladné/nadměrné množství porce má vlastní validační kódy portions_not_finite, portions_not_positive a portions_over_absolute_limit. Sacharidový validátor používá textové ValueError pro neplatná čísla; profilový nadlimit vzniká až v handleru. Aktuální [lidský kontrakt](../operace/bolus_calculator.md) rozlišuje hranice schématu, profilu a služby. Tato tabulka je staticky ověřený kontrakt; celý HTTP průchod se zde nevydává za vykonaný.

Aktuální původní Pydantic model byl následně vykonán v [dokumentačním ověření celého routeru](../../technika/bolus-router.md): hraniční a neplatné hodnoty, aware čas a ASGI validace. Podrobná [reference modelů a validátorů](../../reference/backend/bolus-router.md) odděluje validní typ od dostupnosti návrhu a jeho revalidace. Test nepoužil skutečný účet.

## Texty validace a katalogové údaje

Aktuální validační hlášky vykají; pro nekladné sacharidy říkají „doplňte ji u jídla, nebo dávku zadejte ručně“. Kódy porcí, meze a podmínky zůstávají podle tabulky. Katalogové sacharidy nejsou novým polem tohoto těla ani automatickou náhradou chybějícího `carbs_grams`; [operace suggest](../operace/bolus_calculator.md) vysvětluje samostatná metadata předlohy. Šest původních chybových větví modelu a dvě platné hrany porce byly znovu vykonány v [cílené sadě](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023).
