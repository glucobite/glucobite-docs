# Datový kontrakt CurrentResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** průběžný OpenAPI kontrakt a tematický přezkum routeru z 23. října 2026. Nové komponenty byly odvozené z původních tříd pomocí projektového Pydantic/FastAPI bez importu aplikace. [Celý datový průchod](../../technika/garmin-ciq-prenos.md) vysvětluje čas, jednotky a omezení.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `glucose` | ne | number nebo null | Vybraná glykémie v uvedené unit; null není nula. Při zcela chybějícím výběru vrací samostatný endpoint 204. |
| `unit` | ano | string | Zobrazovací jednotka mmol/L nebo mg/dL; schéma string ji samo neomezuje. |
| `trend` | ano | string | Kategorie sklonu posledních tří bodů zdroje: rising_fast/rising/flat/falling/falling_fast/unknown. |
| `trend_arrow` | ano | string | Znak přiřazený kategorii trendu; neznámý je otazník. |
| `measured_ago_s` | ne | integer nebo null | Nezáporné celé sekundy stáří vybraného CGM měření při sestavení odpovědi. |
| `iob_u` | ne | number nebo null | Informativní serverový aktivní inzulin v jednotkách U; null znamená nedostupný výsledek. |
| `iob_measured_ago_s` | ne | integer nebo null | Stáří nejnovější neodstraněné nepriming dávky na serveru; není čas stažení nebo výpočtu IOB. |
| `server_time` | ano | integer | Čas sestavení odpovědi v celých Unix sekundách. |
| `stale` | ano | boolean | CGM stáří je větší než 15 minut; přesná rovnost patří ještě do false. |
| `low_threshold` | ne | number nebo null | Osobní dolní cíl ve stejné unit jako glucose. |
| `high_threshold` | ne | number nebo null | Osobní horní cíl ve stejné unit jako glucose. |
| `stats` | ne | [CurrentStats](CurrentStats.md) nebo null | Statistiky posuvného okna; null při nedostatku podkladů i zachycené chybě. |
| `delta` | ne | number nebo null | Rozdíl hlavní glykémie proti bodu téhož zdroje přibližně před pěti minutami (tolerance ±2 min); stejná unit. Výchozí vypnutí nebo nedostupnost znamená null. |
| `last_bolus_ago_s` | ne | integer nebo null; default null, bez deklarovaného minima | Stáří poslední nesmazané nepriming dávky rychlého inzulínu známé serveru, v celých sekundách. Neznámý bolus je null, platná dávka právě nyní může mít 0. |
| `series` | ne | [CurrentSeries](CurrentSeries.md) nebo null | 36 pětiminutových oken vybraného zdroje; bez interpolace, s mezerami null. Dostupnost podléhá vypínači a limitu dotazu. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/garmin-ciq/current`](../operace/garmin_ciq.md#api-04a2ca06b56b23a9)

## Chování při použití

Přenáší zobrazení CGM a doplňků, ne dávkovací doporučení. Povinné unit/trend/trend_arrow/server_time/stale; další hodnoty mohou být null. glucose, prahy a stats.avg mají stejnou jednotku. measured_ago_s je stáří CGM, iob_measured_ago_s stáří nejnovější relevantní dávky na serveru, nikoli čas stažení IOB. iob_u je informativní vypočtený aktivní inzulin. Model neomezuje unit/trend enumem a nevynucuje konečnost; handler dodává běžné hodnoty.

[Reference implementace](../../reference/backend/garmin-ciq-prenos.md) · [Ověření a meze](../../technika/garmin-ciq-prenos.md).

Deltu a řadu řídí výchozí zapnutá volba GARMIN_CIFERNIK_DATA. Samotné vypnutí neodstraní jejich definice ze schématu. [Časová pravidla, vypínač a limit 200](../../technika/garmin-cifernik-server.md) vysvětlují také rozdíl nuly a null. Stejné CurrentResponse se používá uvnitř [BatchResponse.current](BatchResponse.md).

[Čas posledního bolusu](../../technika/garmin-posledni-bolus.md) je dostupný a tomuto vypínači nepodléhá. Sdílí pouze přenosový model; nezaměňujte jej s věkem podkladů IOB. Nový modelový přezkum používá Pydantic 2.6.3 bez importu aplikace.
