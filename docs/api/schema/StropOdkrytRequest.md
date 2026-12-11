# Datový kontrakt StropOdkrytRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** ⭐ B2.1: „Ukázat spočtenou dávku (bez stropu)" — jen ID návrhu.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `suggestion_id` | ano | integer; větší než 0.0 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/bolus-calculator/strop-odkryt`](../operace/bolus_calculator.md#api-3f894fa50d97eba2)

## Význam v korekci a potvrzení

| Pole | Výklad |
|---|---|
| `suggestion_id` | Kladné ID vlastního návrhu. Neznamená samo ověření přítomnosti G2 nebo klinické schválení odkrytého čísla. |

[Úplný průchod](../../technika/bolus-potvrzeni-korekce.md). Pole a meze převzaty ze současného původního schématu; při tvorbě dokumentace se samostatně nevykonávaly přes HTTP.

Aktuální původní Pydantic model byl následně vykonán v [dokumentačním ověření celého routeru](../../technika/bolus-router.md): hraniční a neplatné hodnoty, aware čas a ASGI validace. Podrobná [reference modelů a validátorů](../../reference/backend/bolus-router.md) odděluje validní typ od dostupnosti návrhu a jeho revalidace. Test nepoužil skutečný účet.
