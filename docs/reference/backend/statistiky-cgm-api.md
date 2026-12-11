# CGM souhrny, denní TIR a grafové podklady API

[Reference](../README.md) · [Výklad](../../technika/statistiky-cgm-api.md) · [Statistiky v telefonu](../../uzivatel/statistiky.md)

Vlastník: backend statistik. Vybraných 13 symbolů routeru a celý 2symbolový stress helper,48 izolovaných kontrol. Ostatní části routeru mají samostatnou evidenci. [Platnost](../../zmeny/vydani.md).


**Platnost statistického routeru:** všech 48 současných definic má zachovanou identitu a přezkum celého zdroje z 23. října. Rozdíl obsahuje pouze dvě přídavná pole mezilehlých CGM pásem a jejich předání v obou odpovědích. Předchozí kontroly ostatních větví zůstaly zachované bez nového spuštění. [33 cílených kontrol a meze](../../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023). Přezkum nerozšiřuje platnost dalších zdrojů případně uvedených na této stránce.

## Modul `backend/routers/statistics.py`

<a id="symbol-4f9febd5ba4ffca8"></a>
### `_prague_day_str`

**ID:** `SYMBOL-4f9febd5ba4ffca8` · **Umístění:** `backend/routers/statistics.py:50`

```python
_prague_day_str(ts: datetime, tz=None) -> str
```

Zařadí čas do místního kalendářního dne.

**Vstupy, výsledek, účinky a meze:** Naivní datetime označí UTC, převede do předaného tz nebo do Prahy a vrátí YYYY-MM-DD. Název neznamená pevnou Prahu pro všechny volající. Daily TIR předává profilovou zónu. Nečte DB ani nemění původní čas.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-edfd22676daa64bf"></a>
### `_resolve_user_targets`

**ID:** `SYMBOL-edfd22676daa64bf` · **Umístění:** `backend/routers/statistics.py:65`

```python
_resolve_user_targets(db: AsyncSession, user_id: int) -> tuple
```

Načte osobní cílové meze pro souhrnný a denní TIR.

**Vstupy, výsledek, účinky a meze:** Jeden SELECT target_low/target_high profilu podle účtu; chybějící řádek předá jako dvě None do původního cgm_window_stats.resolve_targets. Ten používá default 3.9/10 při nepravdivém vstupu, číselná nula tedy propadne na default. Nenačítá celý profil, nevaliduje pořadí mezí a neřeší chybu dotazu fallbackem.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-8adf05b128051d5d"></a>
### `_cgm_radky_pro_statistiky`

**ID:** `SYMBOL-8adf05b128051d5d` · **Umístění:** `backend/routers/statistics.py:127`–`160`

```python
_cgm_radky_pro_statistiky(db: AsyncSession, user_id: int, since: datetime, now: datetime, period_days: int) -> tuple[list, list]
```

Načte společný kvalitativně filtrovaný CGM podklad pro souhrn, denní trend a stres.

**Vstupy, výsledek, účinky a meze:** SELECT source/value/timestamp pro účet v inkluzivním [since,now]. Vyloučí manual/mock, kalibrace a smazané; použije sdílený stats_exclusion_clause. Řadí čas vzestupně, nedělá DISTINCT ani průměr duplicit. Potom _jeden_zdroj_v_kazdem_okamziku vrátí vybrané řádky a případné segmenty. V současném kódu repozitáře (TZ-N4, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) při více než jednom zdroji nejprve přečte pásmo pacienta přes resolve_user_timezone (jeden SELECT navíc) a předá ho jako tz; při jediném zdroji pásmo nečte. Bez DB zápisů; SQL chyby propaguje. Rozsah a jednotku vstupu musí zajistit schéma/volající.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-43629f40f885a235"></a>
### `_jeden_zdroj_v_kazdem_okamziku`

**ID:** `SYMBOL-43629f40f885a235` · **Umístění:** `backend/routers/statistics.py:163`–`202`

```python
_jeden_zdroj_v_kazdem_okamziku(rows, period_days: int, tz=None) -> tuple[list, list]
```

Použije jednoho vlastníka CGM v každém úseku období.

**Vstupy, výsledek, účinky a meze:** Materializuje řádky, při nanejvýš jednom zdroji vrací beze změny a []. Jinak reportová _resolve_cgm_sources(rows, tz nebo PRAGUE_TZ, period_days). Pokud jsou segmenty, bisect_right nad začátky od druhého segmentu vybírá vlastníka; přesný přechod patří novému zdroji. Hodnota end není samostatně ověřena. Jediný segment se při návratu vynechá, i když se použil pro filtr. Bez segmentů použije primary; při jeho absenci či výjimce fallback nejvyšším počtem a lexikograficky vyšším jménem. Výjimku loguje do 200 znaků. V současném kódu repozitáře (TZ-N4, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) dostává arbitráž pásmo pacienta, None znamená Prahu. Na výsledek to podle zdroje nemá vliv: reportová segmentace v2 (`_build_cgm_segments`) parametr tz výslovně nepoužívá a kvalita zdroje (`_cgm_source_quality`) s pásmem nepracuje. Vybrané řádky a segmenty jsou proto stejné jako s Prahou; projektové testy ověřují jen předání argumentu.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-e6a7b0be666fdccb"></a>
### `_jeden_zdroj_v_kazdem_okamziku.lambda#1`

**ID:** `SYMBOL-e6a7b0be666fdccb` · **Umístění:** `backend/routers/statistics.py:201`

```python
lambda item
```

Deterministicky rozřeší shodu ve fallbacku CGM zdrojů.

**Vstupy, výsledek, účinky a meze:** Vrací (počet,jméno) pro max. Nejvyšší počet řádků rozhoduje, při rovnosti nejvyšší lexikografický název. Není to důkaz lepšího senzoru ani preferovaného zdroje telefonu.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-3fd549deefb8d6a4"></a>
### `CGMStatsResponse`

**ID:** `SYMBOL-3fd549deefb8d6a4` · **Umístění:** `backend/routers/statistics.py:207`

```python
CGMStatsResponse(BaseModel)
```

Popíše serverový glykemický souhrn a jeho dostupnost.

**Vstupy, výsledek, účinky a meze:** Pydantic model s obdobím, průměrem/SD/CV, GMI v obou jednotkách, pásmy, počtem měření a sensor_active_percent. Přídavné osobní meze mají default 3.9/10; below_target_percent,titr_percent,days_with_data,gmi_stav mohou být None pro kompatibilitu. Číselné GMI není samo potvrzení dostupnosti: číst gmi_stav a počet. Model nevynucuje procenta 0–100 ani nezáporný počet. Odpověď je čtenářská, ne léčebný návrh.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

**Mezilehlá pásma:** Dvě další nepovinná nullable pole jsou `tbr_3_0_3_9_percent` a `tar_nad_cilem_do_13_9_percent`, obě s defaultem None. Starší tělo bez polí tedy nevyvolá chybějící nulu. Současný handler horní pole výslovně vrací None i při osobním horním cíli nad 13,9 mmol/l; None proto samo neurčuje stáří serveru. [Přesná karta](../../medicina/mezilehla-cgm-pasma.md).


<a id="symbol-20577b312abfd4f8"></a>
### `DailyTIRResponse`

**ID:** `SYMBOL-20577b312abfd4f8` · **Umístění:** `backend/routers/statistics.py:270`

```python
DailyTIRResponse(BaseModel)
```

Nese jeden neprázdný den grafu TIR.

**Vstupy, výsledek, účinky a meze:** Date jako text, tir_percent, avg_glucose v mmol/L a reading_count. Chybějící den se nevytváří jako nula. Neobsahuje přímo osobní meze, klient je musí znát ze souvisejícího souhrnu/profilu. Pydantic vyžaduje všechna čtyři pole, ale neposuzuje klinickou kvalitu dne.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-4e63b31ef42bc5e2"></a>
### `IOBCGMPointResponse`

**ID:** `SYMBOL-4e63b31ef42bc5e2` · **Umístění:** `backend/routers/statistics.py:277`

```python
IOBCGMPointResponse(BaseModel)
```

Nese uložený bod pro překrytí IOB a CGM.

**Vstupy, výsledek, účinky a meze:** Timestamp text, iob_value v U, cgm_value v mmol/L volitelné. Tady není nově spárovaný vzorek ani výpočet aktuálního IOB; jde o projekci uloženého IOBTimeline. Model neobsahuje úplnost období ani časový rozdíl původního páru.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-a93a74c29a062842"></a>
### `StressCGMPointResponse`

**ID:** `SYMBOL-a93a74c29a062842` · **Umístění:** `backend/routers/statistics.py:283`

```python
StressCGMPointResponse(BaseModel)
```

Nese časově přiřazenou dvojici Garmin stresu a CGM.

**Vstupy, výsledek, účinky a meze:** Timestamp odpovídá stresovému bodu, stress integer, cgm_value mmol/L. Výběr nejbližšího CGM má vlastní toleranci; pole neobsahuje časový rozdíl páru. Není zde korelační koeficient ani důkaz příčiny. Model samotný nevynucuje rozsah skóre.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-18c77bd223d1b51a"></a>
### `get_cgm_stats`

**ID:** `SYMBOL-18c77bd223d1b51a` · **Umístění:** `backend/routers/statistics.py:293`

```python
get_cgm_stats(days: int=Query(default=14, ge=1, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí souhrnnou statistiku posledních N dní pro přihlášený účet.

**Vstupy, výsledek, účinky a meze:** GET /statistics/cgm-stats; HTTP days výchozí 14,rozsah 1–90. Použije skutečné UTC now, profilové meze a společný CGM výběr. Bez řádků model nul s count 0,days_with_data0,malo_dat a zachovanými mezemi. Jinak časové váhy ořízne celým oknem, vypočítá průměr/SD/CV, GMI správným pořadím zaokrouhlení, pásma a kvalifikované 24h úseky. Číselné GMI vrací i při malo_dat. Sensor active se odvozuje jiným reportovým helperem podle kadence: s více segmenty předá window/segments, bez nich jen časy a dny. Zaokrouhlení průměru/SD2, CV/pásem/coverage1. Bez cache/zápisů v této funkci; reportový import a chyby se zde nechytají.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

**Mezilehlá pásma:** Vedle kumulativních TBR1/TBR2 a TAR1/TAR2 vrací mezilehlé podíly. Dolní je round(max(0,tbr1−tbr2),1). Horní je round(max(0,tar1−tar2),1) jen při tir_high≤13,9, jinak None. Odečítá nezaokrouhlené podíly. Bez dat dolní 0, horní 0/None podle stejné podmínky. Počet 0 musí zůstat rozpoznatelný jako nedostatek dat. [Přesná karta](../../medicina/mezilehla-cgm-pasma.md).


<a id="symbol-992e69a666b810b2"></a>
### `get_daily_tir`

**ID:** `SYMBOL-992e69a666b810b2` · **Umístění:** `backend/routers/statistics.py:440`

```python
get_daily_tir(days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí časově vážený denní TIR pro graf telefonu.

**Vstupy, výsledek, účinky a meze:** GET /statistics/daily-tir, HTTP days 14 v rozsahu 7–90. Použije tentýž CGM výběr jako souhrn, pak načte profilovou zónu a osobní meze. Váhy spočítá jednou nad celým posuvným oknem; přiřadí je do dne podle timestamp, neořezává zvlášť při půlnoci. Pro každý existující den vrátí TIR round1, průměr round 2 a počet řádků. Dny řadí vzestupně, nevytváří chybějící dny s0 a nemá vlastní minimální počet bodů za den. Prázdný vstup[] stále vyžaduje načtení zóny a mezí.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-f6cb9da4d6b5cb60"></a>
### `get_iob_cgm_overlay`

**ID:** `SYMBOL-f6cb9da4d6b5cb60` · **Umístění:** `backend/routers/statistics.py:496`

```python
get_iob_cgm_overlay(hours: int=Query(default=24, ge=1, le=168), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí uložené kladné IOB body s jejich historickou CGM hodnotou.

**Vstupy, výsledek, účinky a meze:** GET /statistics/iob-cgm-overlay, HTTP hours 24 v rozsahu 1–168. SELECT IOBTimeline účtu timestamp>=since a iob_value>0, čas vzestupně. Horní mez now chybí; syntetický budoucí bod byl zahrnut. IOB round 2, CGM round 2 jen při pravdivé hodnotě, takže uložená 0 se převede None. Žádný nový dotaz do CGM ani kvalitativní přefiltrování historického páru. Prázdný seznam není souvislá nula IOB.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-693f19f61fd9c316"></a>
### `get_stress_cgm`

**ID:** `SYMBOL-693f19f61fd9c316` · **Umístění:** `backend/routers/statistics.py:526`

```python
get_stress_cgm(days: int=Query(default=7, ge=1, le=30), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Spáruje starší Garmin tabulku stresu se společným CGM výběrem.

**Vstupy, výsledek, účinky a meze:** GET /statistics/stress-cgm, HTTP days 7 v rozsahu 1–30. Legacy GarminRealtimeReading: účet, inkluzivní časové okno, stress is not None a řazení. Nula stresu platí. Bez Garmin řádků[] ještě před CGM dotazem; jinak _cgm_radky_pro_statistiky se všemi jeho filtry/segmenty. Bez CGM[]; původní pair_stress_with_cgm s tolerancí 7.5min, CGM round 2. Vrací modely timestamp stresu/stress/CGM. Nečte všechny nové CIQ metrikové tabulky a nepočítá Pearson ani léčebnou kauzalitu.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

## Modul `backend/services/stress_cgm.py`

<a id="symbol-6206ff2846553474"></a>
### `pair_stress_with_cgm`

**ID:** `SYMBOL-6206ff2846553474` · **Umístění:** `backend/services/stress_cgm.py:27`

```python
pair_stress_with_cgm(stress_points: Sequence[StressPoint], cgm_points: Sequence[CgmPoint], max_diff_min: float=7.5, round_ndigits: int | None=2) -> List[PairedPoint]
```

Přiřadí každému stresovému bodu nejbližší CGM v toleranci.

**Vstupy, výsledek, účinky a meze:** Vstup sekvence (datetime,stress) a (datetime,mmol/L), default 7.5min a round 2. Prázdná kterákoli→[]. CGM se stabilně seřadí; pro každý stres hledá bisect_left a posoudí levého a pravého souseda. Při stejné vzdálenosti vyhraje levý, tedy dřívější. Tolerance je včetně, round_ndigits=None zachová raw hodnotu. Výstup zachová pořadí stresových bodů; jeden CGM může být použit vícekrát. Přesná duplicita času bere první exact, těsně po duplicitách poslední levý. Bez filtrování zdroje/kvality či validace vzájemné porovnatelnosti časů. Složitost O(m log m+n log m), nikoli obecně čistě lineární.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).

<a id="symbol-66b852e59fbf07fe"></a>
### `pair_stress_with_cgm.lambda#1`

**ID:** `SYMBOL-66b852e59fbf07fe` · **Umístění:** `backend/services/stress_cgm.py:51`

```python
lambda c
```

Seřadí CGM dvojice podle času pro binární hledání.

**Vstupy, výsledek, účinky a meze:** Klíč c[0]. Stabilita zachová vstupní pořadí stejných časů, které může ovlivnit výběr hodnoty při duplicitě. Stresové body se podle tohoto klíče nepřerovnávají.

**Souvislosti:** [Statistická knihovna](glykemicka-knihovna.md), [hodinkové okno](hodinkove-statistiky.md), [serverové souhrny a grafy](../../technika/statistiky-cgm-api.md), [uživatelský návod](../../uzivatel/statistiky.md).
