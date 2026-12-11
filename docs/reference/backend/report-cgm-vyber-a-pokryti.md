# Reference CGM výběru a pokrytí reportu

[Reference](../README.md) · [Modulový kontext](../../technika/report-cgm-vyber-a-pokryti.md) · [Čtení reportu](../../uzivatel/report-a-sdileni.md)

31 jednotlivých definic: nosič segmentu, dynamické filtry, kadence, časové pokrytí, dny s daty, arbitráž a její obaly. Výklad zachovává rozdíly mezi počtem bodů a časem a uvádí reprodukované meze krátkého koncového předání i pořadí kvalitativního filtru. Na konci stránky je navíc vnitřní funkce varování kvality dat jádra reportu, protože čte pokrytí CGM.

## Modul `backend/routers/export_report.py`

<a id="symbol-4af39845410c0ba4"></a>
### `_CgmSegment`

**ID:** `SYMBOL-4af39845410c0ba4` · **Umístění:** `backend/routers/export_report.py:407`

```python
_CgmSegment(NamedTuple)
```

Neměnný nosič přiřadí časový úsek právě jednomu názvu senzoru a uchová počet vybraných bodů i odhad jeho kadence. Používají jej segmentace, SQL filtr, výběr řádků a popis zdrojů reportu.

**Vstupy, výsledek, účinky a meze:** Pole start/end jsou vědomé časové okamžiky; start patří do úseku, end již ne. None znamená neomezenou stranu, nikoli chybějící datum. source je název, points počet bodů vlastníka, expected_per_day počet čtení za den nebo None pro dodatečný odhad. NamedTuple nevynucuje seřazení, návaznost ani platnost vlastních vstupů; tyto invarianty vytváří _build_cgm_segments. Krajní neomezenost extrapoluje vlastníka, nedoplňuje měření.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-aa8269d88bb6c541"></a>
### `_cgm_segment_clause`

**ID:** `SYMBOL-aa8269d88bb6c541` · **Umístění:** `backend/routers/export_report.py:440`

```python
_cgm_segment_clause(segments)
```

Sestaví výraz databázového filtru, který propojí alternativní segmenty pomocí OR a uvnitř každého vyžaduje správný zdroj i čas. Volá jej vícezdrojová větev _cgm_source_predicate.

**Vstupy, výsledek, účinky a meze:** Pro každý segment přidá source == source, případně timestamp >= start a timestamp < end. Vrací SQLAlchemy výraz, dotaz nevykonává a nemění kontext. Vyžaduje správně utvořené segmenty; výjimku při sestavení zachytává až volající. Prázdné OR není běžná cesta zdrojového predikátu, který sem přichází jen s více segmenty.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-f7c0aeddc5f801e3"></a>
### `_cgm_source_predicate`

**ID:** `SYMBOL-f7c0aeddc5f801e3` · **Umístění:** `backend/routers/export_report.py:453`

```python
_cgm_source_predicate()
```

Zvolí zdrojovou část filtru podle aktuálního kontextu sestavovaného reportu. Je společným vstupem dynamického CGM filtru.

**Vstupy, výsledek, účinky a meze:** Pořadí: neprázdné segmenty → jediný zdroj bez časových hranic, nebo OR segmentů; dále primary; nakonec source NOT IN manual/mock. Chyba při použití segmentů se zaloguje a pokračuje na primary či základní vyloučení. Sám nepřidává účet, období, kvalitu, kalibraci ani smazání. Když neexistuje ani primary, náhradní podmínka nezaručuje právě jeden zdroj. Kontext čte při volání, ne při importu modulu.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-1381820a61cc77bb"></a>
### `cgm_quality_clause`

**ID:** `SYMBOL-1381820a61cc77bb` · **Umístění:** `backend/routers/export_report.py:473`

```python
cgm_quality_clause()
```

Předá sloupec kvality společnému statistickému filtru příjmového guardu, aby report znovu nekopíroval seznam podezřelých příznaků. Volá jej _CgmSensorOnly.__iter__.

**Vstupy, výsledek, účinky a meze:** Vrací SQL podmínku quality_flag IS NULL OR quality_flag NOT IN sensor_inactive/sensor_expired/warmup/frozen. trend_unreliable a neznámý jiný neprázdný název projdou. Nehodnotí samotnou glykémii ani senzor znovu neanalyzuje: výjimka pro nízké hodnoty patří příjmu, nikoli tomuto filtru. Samotná shodná podmínka kvality neprokazuje shodný výsledek různých vstupních oken a pořadí arbitráže.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-03603a43f2075294"></a>
### `cgm_reading_is_suspect`

**ID:** `SYMBOL-03603a43f2075294` · **Umístění:** `backend/routers/export_report.py:497`

```python
cgm_reading_is_suspect(quality_flag) -> bool
```

Rozhodne nad již načteným řádkem, zda jeho příznak patří mezi statisticky vylučované. Používá jej _cgm_rows_for_sources a příprava mezer grafové křivky.

**Vstupy, výsledek, účinky a meze:** Vstupem je název příznaku nebo None; výstup je bool podle členství ve společné STATS_EXCLUDED_FLAGS. Nic neukládá. None, trend_unreliable i neznámý název vracejí False. Vstup má být hashovatelný; nevhodný objekt může vyhodit TypeError. Neporovnává hodnotu v mmol/L, věk bodu ani jeho zdroj.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-0f6f130a9b3936dc"></a>
### `_CgmSensorOnly`

**ID:** `SYMBOL-0f6f130a9b3936dc` · **Umístění:** `backend/routers/export_report.py:503`

```python
_CgmSensorOnly()
```

Představuje opakovaně použitelnou iterovatelnou sadu podmínek pro senzorové dotazy. Zajišťuje, že výběr zdroje vznikne až při sestavování konkrétního dotazu.

**Vstupy, výsledek, účinky a meze:** Vlastní pouze přepínač include_quality; nevlastní DB, účet ani kopii segmentů. Výchozí instance CGM_SENSOR_ONLY zahrnuje kvalitu, CGM_SENSOR_WITH_SUSPECT ji vynechá pro grafovou křivku s mezerami. Při každé iteraci znovu čte kontext. Samotný objekt dotaz nevykonává; obalový dotaz musí přidat účet a časové období.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-d91aea9e23049098"></a>
### `_CgmSensorOnly.__init__`

**ID:** `SYMBOL-d91aea9e23049098` · **Umístění:** `backend/routers/export_report.py:512`

```python
__init__(self, *, include_quality: bool=True)
```

Uloží, zda má nová sada podmínek zahrnovat i filtr kvality; používá se při vytváření statistické a grafové varianty.

**Vstupy, výsledek, účinky a meze:** Pouze pojmenovaný argument include_quality má výchozí True. Uloží jej do _include_quality a nic nevrací. Typ bool je deklarace, nikoli vlastní runtime validace. Nevytváří DB spojení ani se v tomto okamžiku nedívá na právě zvolený senzor.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-ff73e268543429cc"></a>
### `_CgmSensorOnly.__iter__`

**ID:** `SYMBOL-ff73e268543429cc` · **Umístění:** `backend/routers/export_report.py:515`

```python
__iter__(self)
```

Při rozbalení *CGM_SENSOR_ONLY postupně poskytne aktuální SQL podmínky dotazu. Změna kontextu se tak projeví i na již existujícím objektu filtru.

**Vstupy, výsledek, účinky a meze:** Vrací generátor: zdrojový predikát, is_calibration == False, is_deleted == False a případně cgm_quality_clause. Výchozí větev má čtyři podmínky, grafová tři. Není to seznam řádků a neprovádí dotaz. Výjimky mimo zachycenou zdrojovou větev se šíří; účet a okno stále přidává volající.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-eb414e57264b74df"></a>
### `_cgm_per_day_from_interval`

**ID:** `SYMBOL-eb414e57264b74df` · **Umístění:** `backend/routers/export_report.py:574`

```python
_cgm_per_day_from_interval(interval_s: float) -> int
```

Převede typický odstup měření v sekundách na informativní počet čtení za den; využívá jej odhad kadence.

**Vstupy, výsledek, účinky a meze:** Nepravdivý nebo nekladný odstup vrátí 288. Jinak se nejbližší celá minuta přijme při odchylce nejvýše 5 % původního odstupu; pak se odstup omezí na 30–1800 s a vrátí round(86400/odstup), nejméně 1. Pro 61 s vyjde 1440, pro 65 s 1329. Není zde seznam značek. NaN/nekonečno nemají samostatnou validaci; převod může vyhodit. Jde o metadata vzorkování, nikoli vzorec procenta pokrytí.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-9f75e98fbf663817"></a>
### `_cgm_median_interval_seconds`

**ID:** `SYMBOL-9f75e98fbf663817` · **Umístění:** `backend/routers/export_report.py:585`

```python
_cgm_median_interval_seconds(timestamps, *, min_intervals: int=1)
```

Odhadne typický kladný odstup sousedních měření a umožní rozlišit nedostatek podkladu od výchozí kadence. Volá jej _cgm_cadence_per_day.

**Vstupy, výsledek, účinky a meze:** Zahodí None, seřadí časy, vynechá nulové odstupy duplicit. Potřebuje max(1,int(min_intervals)) odstupů. Nejprve vezme pouze odstupy nejvýše 900 s; jestli jejich počet stačí, medián vrátí hned. Jinak zkusí pool nejvýše 3600 s. Bez dostatku vrátí None. Nejde vždy o medián všech kladných mezer: jediná minutová mezera může při min_intervals=1 převážit více půlhodinových. Nesouměřitelné časy vyhodí při řazení/odečítání.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-4ae9bfca8683580a"></a>
### `_cgm_cadence_per_day`

**ID:** `SYMBOL-4ae9bfca8683580a` · **Umístění:** `backend/routers/export_report.py:608`

```python
_cgm_cadence_per_day(timestamps, *, min_intervals: int=1)
```

Propojí medián časových odstupů s převodem na denní kadenci a zachová informaci, že podklad nestačí. Používají jej odhady celého zdroje a jednotlivých částí.

**Vstupy, výsledek, účinky a meze:** Vrací None, pokud _cgm_median_interval_seconds nic neurčil; jinak počet čtení za den z _cgm_per_day_from_interval. Předává min_intervals beze změny a nedoplňuje výchozí 288 sám. Neprovádí filtr vlastnictví, kvality nebo období a přebírá typové chyby obou helperů.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-2287be3dd981167f"></a>
### `_cgm_expected_per_day`

**ID:** `SYMBOL-2287be3dd981167f` · **Umístění:** `backend/routers/export_report.py:614`

```python
_cgm_expected_per_day(timestamps) -> int
```

Získá vždy číselnou denní kadenci pro segmentaci a souhrnná metadata; doplní výchozí počet, pokud se z dat nedá určit.

**Vstupy, výsledek, účinky a meze:** Volá _cgm_cadence_per_day s minimem jeden interval; None/nulový výsledek nahradí 288 čteními za den. Dva vhodně vzdálené body již mohou určit kadenci. Prázdný seznam, jeden bod či jen velké výpadky proto neznamenají odhadnutý pětiminutový senzor: 288 je zde náhradní hodnota. Bez DB a změn kontextu.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-f413f4b6d486a47b"></a>
### `_cgm_coverage_pieces`

**ID:** `SYMBOL-f413f4b6d486a47b` · **Umístění:** `backend/routers/export_report.py:624`

```python
_cgm_coverage_pieces(ordered_ts: list, window, segments) -> list
```

Rozdělí metadata očekávaných počtů na části s vlastní kadencí, aby různé zdroje nemusely sdílet jediný očekávaný počet čtení. Volá jej _calculate_cgm_coverage.

**Vstupy, výsledek, účinky a meze:** ordered_ts musí být seřazený seznam. segments=None čte kontext. Platné okno ořeže segmenty; každé části přidělí podíl její délky na součtu délek částí, kadenci a počet bodů. Bez průniku/okna/segmentů vrátí jednu část s podílem 1. Krajní části pro počty úmyslně zahrnou i dodané časy mimo okno; vlastní předvýběr je povinnost volajícího. Nepřepočítává source jednotlivého bodu a neopravuje překryvy či mezery ručně vytvořených segmentů. Časové procento se počítá až samostatnou knihovnou.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-a343d021f5ac6a46"></a>
### `_cgm_piece_cadence`

**ID:** `SYMBOL-a343d021f5ac6a46` · **Umístění:** `backend/routers/export_report.py:674`

```python
_cgm_piece_cadence(piece_ts: list, all_ts: list, seg) -> int
```

Vybere hustší z kadence uložené u vlastníka a dostatečně podložené kadence konkrétní části. Používá jej _cgm_coverage_pieces.

**Vstupy, výsledek, účinky a meze:** Základ je seg.expected_per_day, případně odhad z all_ts nebo piece_ts s minimem jeden interval. Zpřesnění z části musí mít nejméně 12 použitelných intervalů. Z kladně pravdivých kandidátů vezme maximum, bez kandidátů 288. Neověřuje značku zdroje; dodaný segment je důvěryhodný nosič. Maximum ovlivňuje informativní expected, nikoli již přímo časové coverage_pct.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-04e897102e82e95f"></a>
### `_calculate_cgm_coverage`

**ID:** `SYMBOL-04e897102e82e95f` · **Umístění:** `backend/routers/export_report.py:685`

```python
_calculate_cgm_coverage(timestamps, period_days: float, *, window=None, segments=None) -> dict
```

Vypočítá souhrn časového pokrytí, řídkého času a informativní kadence pro report, denní profily, trend, předchozí období i statistické API.

**Vstupy, výsledek, účinky a meze:** Časy bez None se seřadí; observed počítá i duplicity. d=max(0,float(period_days)); expected=Σ d×podíl×kadence. Platné window určí skutečnou délku pro gs.pokryti_casem, jinak d×1440 min. coverage=min(1,pokryté min/délka); sparse nejvýše coverage. Pokud expected=0, publikovaná procenta jsou 0. Chybějící hodiny jsou (1−coverage)×d×24, nikoli rozdíl skutečných minut okna; DST se proto může lišit. Výstup má procenta/hodiny na jedno místo, dny na dvě, expected zaokrouhlený počet. Předvýběr času, zdroje a kvality musí být hotový; helper nefiltruje sám podle source.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-1974361a608f0d57"></a>
### `_dny_s_daty`

**ID:** `SYMBOL-1974361a608f0d57` · **Umístění:** `backend/routers/export_report.py:757`

```python
_dny_s_daty(timestamps, period_from: datetime, period_to: datetime) -> int
```

Spočítá místní kalendářní dny, ve kterých reportové CGM zastupuje alespoň 70 % celého dne. Počet se používá u datových bran a dostupnosti reportu.

**Vstupy, výsledek, účinky a meze:** Neplatné/chybějící okno vrátí 0. Od místní půlnoci jde kalendářně po dnech v kontextové zóně; pro každý den binárně vybere [a,b) oříznuté na report. gs.pokryti_casem rozdělí skutečnou délkou CELÉHO místního dne, 23/24/25 h; hranice 70 % je včetně. I u zkráceného reportového dne je jmenovatel celý den, takže plně doložených 12 h nestačí, 18 h může stačit. To se liší od obecného dny_s_daty_okna. Vyžaduje srovnatelné vědomé časy; nemění kontext ani data.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-0f5184f74d093a55"></a>
### `_cgm_source_quality`

**ID:** `SYMBOL-0f5184f74d093a55` · **Umístění:** `backend/routers/export_report.py:784`

```python
_cgm_source_quality(source: str, timestamps, span_days: float, expected_per_day: int | None=None) -> tuple
```

Vytvoří řadicí klíč kvality dodávání jednoho zdroje pro celkové primary i místní arbitráž při souběhu. Tento klíč není klinická přesnost senzoru ani časové coverage_pct.

**Vstupy, výsledek, účinky a meze:** Vrací pětici pro lexikografické maximum: počet/(kadence×nezáporné dny), záporné chybějící hodiny z počtů, počet bodů, nejnovější čas, název zdroje. Kadence může být předaná z celého okna, jinak se odvodí. Poměr není omezen na 1; duplicity se nezahazují. timestamps musí být neprázdný seznam, jinak max vyhodí ValueError. Nečte quality_flag ani hodnotu glykémie; stejné příznaky proto samy pořadí nezmění.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-71e34f98a50d04f1"></a>
### `_cgm_cadence_seconds`

**ID:** `SYMBOL-71e34f98a50d04f1` · **Umístění:** `backend/routers/export_report.py:815`

```python
_cgm_cadence_seconds(expected_per_day: int) -> float
```

Převede počet čtení za den na nominální délku jednoho vzorkovacího kroku, kterou potřebuje odhad aktivních intervalů.

**Vstupy, výsledek, účinky a meze:** Nenulové expected_per_day převádí 86400/hodnota v sekundách; nepravdivá hodnota dává 300 s. Neomezuje ani nevaliduje záporný cizí vstup. Běžný caller předává kladný výsledek _cgm_expected_per_day, takže náhradní větev není potvrzením skutečné kadence senzoru.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-177082a679f70b4b"></a>
### `_cgm_active_intervals`

**ID:** `SYMBOL-177082a679f70b4b` · **Umístění:** `backend/routers/export_report.py:820`

```python
_cgm_active_intervals(sorted_ts: list, cadence_s: float) -> list
```

Seskupí již seřazené časy jednoho zdroje do aktivních běhů pro segmentaci. Jejich konec prodlouží o jednu kadenci za poslední měření.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam → []. Rozdělí až mezeru přísně větší než max(6×kadence,30 min); rovnost běh nepřeruší. Výsledek jsou polootevřené dvojice časů; konec je poslední bod+kadence. Při 15min kadenci je mez 90 min. Neřadí ani nededuplikuje vstup. Aktivní běh není tvrzení o plném časovém pokrytí: pokrytí používá jiný, podstatně kratší podpůrný interval kolem bodů.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-9d0b473b1862abe6"></a>
### `_build_cgm_segments`

**ID:** `SYMBOL-9d0b473b1862abe6` · **Umístění:** `backend/routers/export_report.py:849`

```python
_build_cgm_segments(by_source: dict, tz=None) -> list
```

Rozdělí zdrojové období na vlastníky, aby dvě souběžné senzorové řady nevstupovaly do stejné reportové statistiky. Využívá jej _resolve_cgm_sources.

**Vstupy, výsledek, účinky a meze:** Prázdné zdroje ignoruje; jediný zdroj vrátí neomezený segment. Pro více zdrojů odvodí kadenci a aktivní běhy, z jejich hranic ponechá kandidáty vzdálené alespoň 30 min. V každé části hledá skutečné body: bez nich dědí vlastníka; při jediném zdroji obvykle předá, kromě stále aktivního předchozího vlastníka; při souběhu řadí _cgm_source_quality a drží předchozího, pokud vyzyvatel nepřekročí jeho skóre o více než 25 %. Sousední stejné vlastníky sloučí. Nad 24 segmentů pohlcuje nejkratší vnitřní úseky do předchozího a zaloguje omezení. Krajní segmenty jsou neomezené, uvnitř navazují. tz je zachovaný, ale nepoužitý parametr. Krátký koncový úsek může chybět v arbitráži: výměna s posledními 15 min nového zdroje byla reprodukována jako jediný starý segment. Neplatí bezpodmínečný slib zachování všech nepřekrytých bodů.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-4f8a98b9b1501a73"></a>
### `_resolve_cgm_sources`

**ID:** `SYMBOL-4f8a98b9b1501a73` · **Umístění:** `backend/routers/export_report.py:1002`

```python
_resolve_cgm_sources(db_rows, tz, period_days: int)
```

Z načtených dvojic zdroj–čas vybere celoobdobový primary a vedle něj časové segmenty. Odděluje CPU výpočet od načítání databáze.

**Vstupy, výsledek, účinky a meze:** Seskupí řádky podle source; u nanejvýš jednoho zdroje vezme jeho název/None, jinak maximum _cgm_source_quality nad celým period_days. Teprve volání _build_cgm_segments je v try: při chybě zaloguje a vrátí prázdné segmenty s už určeným primary. Chyba předchozího řazení/klíče se touto větví nezachytí. Samo nefiltruje účet, období, manual/mock ani kvalitu. Výběr primary není totéž co vlastnictví každé části.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-5dafd3473561228f"></a>
### `_load_cgm_sources`

**ID:** `SYMBOL-5dafd3473561228f` · **Umístění:** `backend/routers/export_report.py:1022`

```python
_load_cgm_sources(db, user_id, period_from, period_to)
```

Načte podklad arbitráže jedním asynchronním dotazem a předá vlastní segmentaci CPU službě. Volají jej sestavení reportu, AGP, kompatibilní wrapper i kontextový správce vedlejšího okna.

**Vstupy, výsledek, účinky a meze:** SQL vybírá source/timestamp pro účet a [period_from,period_to), vylučuje manual/mock, kalibrace a smazané řádky; řadí podle source a timestamp. Neobsahuje quality_flag filtr. Zónu čte z kontextu, lokální počet dat přes _cgm_window_period_days, poté await _cpu(_resolve_cgm_sources,...). Vrací primary/segments, samo contextvary nenastaví. Chyby DB/CPU se šíří. Izolovaná zkouška vykonala původní async tělo s výslovným RAM nosičem odpovědi; není skutečný DB ani executor test.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-ef5f5e87ccdbe085"></a>
### `_cgm_window_period_days`

**ID:** `SYMBOL-ef5f5e87ccdbe085` · **Umístění:** `backend/routers/export_report.py:1046`

```python
_cgm_window_period_days(period_from, period_to, tz) -> int
```

Určí nezáporný rozdíl místních kalendářních dat hranic okna, společný pro běžnou arbitráž a trend.

**Vstupy, výsledek, účinky a meze:** Oba vědomé časy převede do předané zóny, odečte jejich date a omezí na nejméně 0. Nejde o délku v sekundách/86400: jarní den o 23 h stále dává 1, různé hodiny téhož dne 0. Nenormalizuje časy na půlnoc a nevaliduje None či chybnou zónu. Nepoužívá zónu procesu, pokud má platné aware vstupy a explicitní tz.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-3d2cd3adfac8580d"></a>
### `_cgm_rows_for_sources`

**ID:** `SYMBOL-3d2cd3adfac8580d` · **Umístění:** `backend/routers/export_report.py:1054`

```python
_cgm_rows_for_sources(rows, primary, segments) -> list
```

Provede výběr vlastníka a kvality nad řádky, které už prošly základním účtovým a senzorovým filtrem. Je Python protějškem pro rychlou jednodotazovou cestu trendu.

**Vstupy, výsledek, účinky a meze:** Jediný segment porovná pouze source, více segmentů pomocí bisect_right nad jejich začátky určí vlastníka; přesná hranice patří novému. Bez segmentů použije primary nebo všechny předfiltrované řádky. Pak vyřadí podezřelý quality_flag a zachová pořadí. Znovu netestuje manual/mock, kalibraci, smazání ani reportové okno; při přímém cizím vstupu tedy nemá stejnou úplnou smlouvu jako SQL. Chybně seřazené/neúplné segmenty nemají vlastní náhradní větev.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-4503d166f224d76c"></a>
### `_cgm_rows_for_sources.lambda#1`

**ID:** `SYMBOL-4503d166f224d76c` · **Umístění:** `backend/routers/export_report.py:1070`

```python
lambda r
```

Rozhodovací callback větve jediného segmentu nechá jen jeho zdroj. Vytváří jej _cgm_rows_for_sources pro filtrování každého řádku.

**Vstupy, výsledek, účinky a meze:** Porovná r.source s lokálně zachyceným _src. Nezkoumá časové hranice segmentu, protože normální jediný segment je neomezený. Vrací bool; kvalitu následně posuzuje vnější list comprehension. Chybějící source se šíří jako AttributeError.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-d3645eacc4df1317"></a>
### `_cgm_rows_for_sources.lambda#2`

**ID:** `SYMBOL-d3645eacc4df1317` · **Umístění:** `backend/routers/export_report.py:1075`

```python
lambda r
```

Rozhodovací callback více segmentů přiřadí řádek vlastníku jeho časové části. Používá jej _cgm_rows_for_sources.

**Vstupy, výsledek, účinky a meze:** bisect_right(_starts,r.timestamp) zvolí index segmentu a porovná jeho source s r.source. Rovnost se začátkem patří pravému/novému segmentu; první i poslední vlastník pokrývají vnější časy. Předpokládá navazující seřazené segmenty a vědomé časy; neporovnává samostatně jejich end ani nespravuje chybnou posloupnost.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-27f7eea991bde518"></a>
### `_cgm_rows_for_sources.lambda#3`

**ID:** `SYMBOL-27f7eea991bde518` · **Umístění:** `backend/routers/export_report.py:1077`

```python
lambda r
```

Rozhodovací callback náhradní větve ponechá řádky celoobdobového primary, když nejsou časové segmenty.

**Vstupy, výsledek, účinky a meze:** Vrací r.source == primary. Neřeší kadenci, čas ani kvalitu; tyto části smlouvy zajišťuje okolí. Je aktivní jen pro pravdivý primary a prázdné segmenty. Neurčuje primary znovu a nic nemění.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-ae321ce234e12b21"></a>
### `_cgm_rows_for_sources.lambda#4`

**ID:** `SYMBOL-ae321ce234e12b21` · **Umístění:** `backend/routers/export_report.py:1079`

```python
lambda r
```

Rozhodovací callback při chybějících segmentech i primary propustí každý již základně vybraný řádek do kontroly kvality.

**Vstupy, výsledek, účinky a meze:** Vždy vrací True. Neznamená to neomezené přijetí libovolných CGM dat: vnější funkce vyžaduje dokončený účet/období/senzorový předfiltr a dále kontroluje quality_flag. Při porušení předpokladu by propustil i manual/mock; proto jej nelze samostatně používat jako senzorový validátor.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-7a14e5f4262c11b5"></a>
### `_trend_cgm_from_one_query`

**ID:** `SYMBOL-7a14e5f4262c11b5` · **Umístění:** `backend/routers/export_report.py:1084`

```python
_trend_cgm_from_one_query(rows, tz, period_days: int)
```

Propojí arbitráž a výběr načtených řádků do jedné CPU operace pro historický trend. Vlastní databázové čtení provádí get_historical_trend před voláním.

**Vstupy, výsledek, účinky a meze:** Vrátí (primary,segments,vybrané řádky) z _resolve_cgm_sources a _cgm_rows_for_sources. Je bez DB/kontextových změn, ale využívá logger uvnitř náhradních větví. Arbitráž vidí i příznakem označené body; kvalita se vyřadí až potom. V modelu minutového frozen zdroje a platného pětiminutového souběhu tak vybral první zdroj a následně nula řádků. Přefiltrování kvality před arbitráží dalo jiný výsledek; běžná cesta statistik toto pořadí má odlišné.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-43baed1a2e3ef721"></a>
### `_resolve_cgm_primary`

**ID:** `SYMBOL-43baed1a2e3ef721` · **Umístění:** `backend/routers/export_report.py:1098`

```python
_resolve_cgm_primary(db, user_id, period_from, period_to)
```

Zachová starší rozhraní, které potřebuje pouze celoobdobový název nejlepšího zdroje, a deleguje načítání na současnou arbitráž.

**Vstupy, výsledek, účinky a meze:** Asynchronně zavolá _load_cgm_sources se všemi čtyřmi argumenty a vrátí primary, seznam segmentů odloží. Nenastavuje kontext a nefiltruje následné dotazy. Chyby načítání se šíří. Není vhodným náhradním rozhraním pro klienta, který musí zachovat předání mezi zdroji uvnitř období.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

<a id="symbol-d4a85544d8a4e85a"></a>
### `_apply_cgm_sources`

**ID:** `SYMBOL-d4a85544d8a4e85a` · **Umístění:** `backend/routers/export_report.py:1109`

```python
_apply_cgm_sources(db, user_id, period_from, period_to, *, where: str)
```

Před sestavením dotazů uloží výsledek arbitráže do kontextu aktuálního běhu reportu nebo AGP. Dynamický filtr pak z těchto hodnot čerpá.

**Vstupy, výsledek, účinky a meze:** Await _load_cgm_sources, potom set primary a segments, včetně None/[] při prázdných datech. Při více segmentech zapíše provozní informaci s účelem where, zdroji, hranicemi a primary. Vrátí stejnou dvojici. Samotný helper tokeny neuchová a předchozí kontext neobnovuje; vedlejší okna používají samostatný _cgm_sources_for_window nebo try/finally. Chyba před načtením ponechá původní kontext a šíří se. RAM ověření nedokládá souběžnou izolaci celých requestů.

**Souvislosti:** [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md), [společná knihovna](../../technika/cgm-statistiky-knihovna.md), [medicínský význam času](../../medicina/cgm-a-cas.md), [důkaz a rozsah](../../vyvoj/overeni-dokumentace.md#overeni-report-cgm-20261023).

### `_build_report_data_core._varovani_kvality`

**ID:** `SYMBOL-c9d805dd29ece246` · **Umístění:** `backend/routers/export_report.py:8609`

```python
_varovani_kvality(_jidel: int) -> List[str]
```

Vnitřní funkce jádra report dat [`_build_report_data_core`](report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) sestaví seznam textových varování kvality dat. Stejná pravidla ve stejném pořadí slouží dvěma výstupům: poli `warnings` pro mobil a poli `report_warnings` pro lékařský report. Na této stránce je proto, že první pravidlo čte časové pokrytí CGM.

**Vstupy, výsledek, účinky a meze:** Jediný parametr `_jidel` je počet jídel. Ostatní hodnoty bere z prostředí volající funkce: `cgm.sensor_active_percent`, seznamy rychlého a bazálního inzulinu `rapid` a `slow`, délku období `days` a počet záznamů IOB `iob_cnt`. Pravidla platí v tomto pořadí: pokrytí CGM pod 70 % (`report.quality.cgm` s procentem), žádný rychlý inzulin (`report.quality.no_rapid`), žádný bazální inzulin (`report.quality.no_basal`), méně jídel než `days * 0.3` (`report.quality.few_meals` s počtem a dny) a nulový počet IOB (`report.quality.no_iob`). Text každé položky přeloží `_tr` podle jazyka právě sestavovaného reportu. Vrací nový seznam `List[str]`; když žádné pravidlo neplatí, je prázdný. Nic neukládá, nečte databázi a nemění vstupy. Pokrytí musí být číslo, hodnotu `None` funkce zvlášť neošetřuje.

**Volající:** Dvě volání v `_build_report_data_core`. Pole `warnings` dostane výsledek pro `meal_cnt`, tedy jídla od začátku období bez horní meze včetně dneška. Pole `report_warnings` dostane výsledek pro `_meal_cnt_zobrazeny_r19`, tedy jen jídla uzavřených dní (`< period_to`, změna R-2 c z 3. 11. 2026). Faktory kompletnosti (`completeness_pct`, `report_completeness_pct`) počítá volající zvlášť; prahy 70 % a `days * 0.3` mají stejné, ale funkci nesdílejí. Pravidla popisují úplnost sběru dat, nejde o výpočet dávky, IOB ani alarmu.

**Souvislosti:** [Jádro report dat](report-jadro-zaklad.md#symbol-8b4082968ccb9e6f), [Výběr a pokrytí reportu](../../technika/report-cgm-vyber-a-pokryti.md).

