# Datový kontrakt ConfirmRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `suggestion_id` | ano | integer; větší než 0.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `actual_dose` | ano | number; min 0.0, max 100.0 | Popis není součástí schématu; význam určuje operace a modul. |
| `meal_event_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `current_cgm` | ne | number; min 1.0, max 30.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `current_cgm_timestamp` | ne | string (date-time) nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `current_iob` | ne | number; min 0.0, max 50.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/bolus-calculator/confirm`](../operace/bolus_calculator.md#api-168c723d0b8d861b)

## Význam v korekci a potvrzení

| Pole | Výklad |
|---|---|
| `suggestion_id` | Vlastní serverové ID návrhu, kladné. Nenalezení je ve službě stav, router confirm ponechává 200. |
| `actual_dose` | Konečná hodnota 0–100 U. Při prvním přijetí plán; při již přijatém návrhu bez všech revalidačních polí první observed_dose. Není automatickým vložením injekce. |
| `meal_event_id` | Volitelné ID události, bez kladné meze v tomto schématu. Vlastnictví ověří služba, cizí/neexistující ignoruje. |
| `current_cgm` | Volitelné ve schématu kvůli režimu pozorování; první přijetí potřebuje hodnotu 1–30 mmol/l. Není novým výpočtem návrhu. |
| `current_cgm_timestamp` | Aware čas měření, povinný pro první přijetí. Služba vyžaduje stáří 0–15min včetně. |
| `current_iob` | Konečné IOB0–50 U, povinné pro první přijetí; porovnává se se serverem. Samostatně poslané pole u již přijatého návrhu vybere replay, nikoli pozorování. |

[Úplný průchod](../../technika/bolus-potvrzeni-korekce.md). Pole a meze převzaty ze současného původního schématu; při tvorbě dokumentace se samostatně nevykonávaly přes HTTP.

Aktuální původní Pydantic model byl následně vykonán v [dokumentačním ověření celého routeru](../../technika/bolus-router.md): hraniční a neplatné hodnoty, aware čas a ASGI validace. Podrobná [reference modelů a validátorů](../../reference/backend/bolus-router.md) odděluje validní typ od dostupnosti návrhu a jeho revalidace. Test nepoužil skutečný účet.
