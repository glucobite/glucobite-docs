# Reference historického mediánu a souvislostí hyper epizod

[Reference](../README.md) · [Dvě výpočtové karty a kontext](../../technika/report-tar-souvislosti.md) · [Vznik hyper epizody](../../technika/report-tar-rebound.md)

Tři definice oddělují obvyklé U na 10 g, vyloučení vlastního jídla a prioritu popisných souvislostí. Název root_cause není důkaz příčiny ani návrh dávkování.

## Modul `backend/routers/export_report.py`

<a id="symbol-ddab2d36f988e1e2"></a>
### `_tar_median_u_na_10g`

**ID:** `SYMBOL-ddab2d36f988e1e2` · **Umístění:** `backend/routers/export_report.py:6125`

```python
_tar_median_u_na_10g(rows: list)
```

Vytvoří referenční medián zaznamenaných U na 10 g sacharidů pro stejnojmenné jídlo. Slouží historickému srovnání v TAR souvislostech, nikoli výpočtu doporučené dávky (CALC-REPORT-TAR-USUAL-DOSE).

**Vstupy, výsledek, účinky a meze:** Vstup je seznam trojic (meal_event_id, sacharidy_g, davka_u), obvykle řádky časového joinu jídel a rychlých dávek. None a neúspěšné float převody přeskočí, stejně tak sacharidy <=0. Seskupí podle ID události: první přijaté gramy zůstanou, všechny přijaté U tohoto ID se sečtou. Pro každé jídlo vypočte součet_U / gramy ×10 a vrátí statistics.median až při alespoň třech různých ID; jinak None. Počet řádků či dávek nenahrazuje počet jídel. Známé nulové U zachová; helper sám neodmítá záporné/nekonečné U ani NaN a neověřuje skutečné podání, jedinečnost joinu nebo příslušnost dávky k jedinému jídlu. Číselné řetězce přijímá. Žádné zaokrouhlení, IO, změny vstupů, retry či vlastní souběh; špatný tvar řádku/None místo seznamu je chyba kontraktu. Přímou funkci používá D15 filtr, který odpovídá za vyloučení vlastního jídla a období. Příklady: 10 g/1 U,30 g/3 U,60 g/6 U dávají medián 1 U/10 g; dvě dávky téhož ID se sečtou před normalizací. Nových 77 společných případů zahrnuje skupiny, minimum, konverzi, nulu a chybné kontrakty; klinické minimum platnosti tato fixture nedokládá.

**Souvislosti:** [Výběr dat, karty a příklady](../../technika/report-tar-souvislosti.md), [hyper epizody a rebound](../../technika/report-tar-rebound.md), [medicínský výklad reportu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-souvislosti-20261023).

<a id="symbol-157926c831da4e25"></a>
### `_tar_median_bez_vlastniho_d15`

**ID:** `SYMBOL-157926c831da4e25` · **Umístění:** `backend/routers/export_report.py:6152`

```python
_tar_median_bez_vlastniho_d15(rows: list, vlastni_id=None, konec_obdobi=None)
```

Před historickým mediánem vyřadí samotné posuzované jídlo a známé události na konci reportového období či později. Zachovává cache historie podle názvu a filtruje ji znovu pro každou událost (CALC-REPORT-TAR-USUAL-DOSE).

**Vstupy, výsledek, účinky a meze:** rows jsou trojice ID/g/U nebo čtveřice navíc s časem jídla, vlastni_id a konec_obdobi volitelné. rows=None/prázdné znamenají neznámý medián. Pokud je vlastní ID známé, vynechá všechny jeho řádky; se známým koncem vynechá čas>=konec. Třísloupcové řádky nebo výslovně neznámý čas zachová, protože datum nedovozuje. Vytvoří nové trojice a deleguje _tar_median_u_na_10g včetně minima tří různých jídel až po filtraci. Nemá počáteční datum ani filtr před časem posuzovaného jídla: záznam pozdější než toto jídlo, ale stále před period_to, může tvořit referenci retrospektivního reportu. Naive/aware či jiný neporovnatelný čas může vyvolat TypeError, chybný tvar IndexError/ValueError; žádný IO, mutace zdroje, log/retry/souběh. Používá jej _add_tar_root_cause při aplikaci cache, nikoli jen při jejím načtení. Původní helper, hranice a starší třísloupcová kompatibilita jsou vykonané v 77 společných případech; nevytvářejí klinicky validované dávkování.

**Souvislosti:** [Výběr dat, karty a příklady](../../technika/report-tar-souvislosti.md), [hyper epizody a rebound](../../technika/report-tar-rebound.md), [medicínský výklad reportu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-souvislosti-20261023).

<a id="symbol-40ae17c4cdc362f2"></a>
### `_add_tar_root_cause`

**ID:** `SYMBOL-40ae17c4cdc362f2` · **Umístění:** `backend/routers/export_report.py:6176`

```python
_add_tar_root_cause(events: list, db, user_id: int, cgm_rows: list, dawn: dict, tir_high: float=10.0, period_to: datetime | None=None) -> None
```

Doplní TAR epizodám kategorii a popis zaznamenaných souvislostí před epizodou. Název root_cause zůstává kompatibilní, ale kategorie nejsou prokázané příčiny ani doporučení inzulinu (CALC-REPORT-TAR-CONTEXT).

**Vstupy, výsledek, účinky a meze:** Async funkce dostává mutovatelné eventdicts se start v ISO a volitelnou místní hour, session, user_id, již seřazené CGM a dawn.detected; tir_high je nečtený kompatibilní argument, period_to omezuje historická jídla. Bez events vrátí None bez query. Prefetch na účet načte nesmazaná jídla od nejstaršího start−4h do nejpozdějšího start včetně, rychlé nesmazané neprostřikové dávky s oboustranným 90min bufferem, nenulový Garmin stress [minstart−60min,maxstart), IOB s 10min bufferem kolem jídel; jen při katalogových meal_id dotaz na deklarovaný pizza příznak nebo libovolný delayed_absorption návrh stejného účtu/meal_id. Čte současné příznaky, nikoli historický snapshot u jídla. Použije původní čisté hypo jádro stejné CGM řady. Pro každý event vybere nejnovější jídlo 0–4h před startem, včetně. Předchozí hypo vybírá podle posledního nízkého timestampu 0–3h před TAR bez samostatné kontroly potvrzeného konce a přidá jeho startčas. U jídla první vyhovující kategorie: bez rychlé dávky ±90min; první dávka >15min po jídle; součet_U/10g<0.8×medián aspoň 3 jiných jídel; známý nejbližší IOB ±10min<0.5 U pro odstup 30–120min včetně; odstup >120min a pizza; maximum CGM 25–35 min po jídle minus minimum CGM ±7.5 min >3 mmol/L; jinak Po jidle. Opožděnost se porovnává před zaokrouhlením, timing na event se zaokrouhlí na celé minuty, textový údaj int ořízne. Historický join má stejný název, účet/nesmazání/rapid/neprostřik a dávku±90min od každého jídla, konec<period_to když známý, bez dolní hranice, DESC limit 300 spojených řádků; cache nejvýše 1 query na název v tomto volání, D15 vyřazuje vlastní event znovu. Bez jídla priorita: předchozí hypo; bodový průměr Garmin stresu >60 za poslední hodinu; místní 4<=hour<8 a dawnflag; jinak Nezjistena. Žádná vlastní minima pokrytí/počtu stresbodů nebo kauzální validace. Inplace přepíše root_cause/souvislost, bolus_timing_min setdefault může zachovat starý údaj; návrat None. Ne všechny možné údaje se počítají: brány priority přeskočí nižší kategorie. Žádný zápis do DB, ale čtecí query/await, chyby bez lokální catch/retry/cancellationguard a bez transakčního snapshotu v této funkci; shoda časů/typů/řazení/SQL odpovědí je kontrakt okolí. Hlavní builder na 9004 předává spojenou standardní a osobní sadu stejných mutovatelných objektů, pak je uloží do oddělených polí. Nových 77případů vykonalo původní 3 těla, pureCGM/lookup a úzký textový renderer s označenými RAM řádky a skutečnou kompilací SQL pro PostgreSQL; žádná skutečná query/DB nebo celý report.

**Souvislosti:** [Výběr dat, karty a příklady](../../technika/report-tar-souvislosti.md), [hyper epizody a rebound](../../technika/report-tar-rebound.md), [medicínský výklad reportu](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-souvislosti-20261023).

