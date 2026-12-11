# Datový kontrakt BatchResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** OpenAPI a významový přezkum původního routeru 18. října 2026. [Celý datový průchod](../../technika/garmin-ciq-prenos.md) vysvětluje čas, jednotky a omezení.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `accepted` | ano | integer | Počet nově vložených raw vzorků. |
| `duplicates` | ano | integer | Opakování vzorků v dávce plus vzorky, které již byly v raw tabulce. |
| `cursor` | ano | object | Poslední uložené epochové sekundy pro vyžádané známé metriky účtu/instalace; activity je začátek aktivity. |
| `rejected` | ne | object | Počty důvodů vyřazení; některé důvody znamenají jen vyřazenou vzdálenost nebo sloučenou aktivitu. |
| `activities_accepted` | ne | integer; výchozí `0` | Počet nových aktivit podle předchozího čtení existujících začátků. |
| `activities_duplicates` | ne | integer; výchozí `0` | Počet již existujících aktivit; neobsahuje opakování uvnitř dávky hlášená v rejected. |
| `current` | ne | [CurrentResponse](CurrentResponse.md) nebo null | Společné CurrentResponse jako při GET /current, nebo null. Klíč s null se nevynechává. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/garmin-ciq/batch`](../operace/garmin_ciq.md#api-165299570317da4e)

## Chování při použití

Vrátí potvrzení přenosu a případně aktuální stav pro displej. accepted/duplicates povinné počty vzorků, cursor povinný slovník epochových sekund. rejected default{}, aktivity mají oddělené počty default 0. current může být CurrentResponse nebo null. Neodstraňuje null při serializaci. Rejected může počítat jen zahodenou vzdálenost či opakování aktivity, ne nutně celé odmítnuté položky.

[Reference implementace](../../reference/backend/garmin-ciq-prenos.md) · [Ověření a meze](../../technika/garmin-ciq-prenos.md).

Přiložené current používá [CurrentResponse](CurrentResponse.md) včetně výchozím vypínačem řízené delty a [CurrentSeries](CurrentSeries.md). Jde o tutéž sestavovací funkci jako samostatný GET; null current stále znamená chybějící nebo zachyceně nedostupné celé tělo, zatímco null delta/series pouze chybějící doplňky. [Přesná pravidla](../../technika/garmin-cifernik-server.md).
