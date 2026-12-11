# Posuvné statistické okno pro hodinky

[Reference](../README.md) · [Výklad](../../technika/cgm-statistiky-knihovna.md) · [Widget](../../uzivatel/garmin-widget.md)

Vlastník: backend Garmin. Všech 10 symbolů modulu; společné dokumentační ověření má 165 kontrol původního kódu. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/cgm_window_stats.py`

<a id="symbol-d516b96659dd0469"></a>
### `WindowStats`

**ID:** `SYMBOL-d516b96659dd0469` · **Umístění:** `backend/services/cgm_window_stats.py:151`

```python
WindowStats()
```

Nese neměnný výsledek posuvného glykemického přehledu.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass: délka okna window_h, osobní tir/below/tar, pevné klinické tbr, avg v mmol/L, count hodnot jiných než None a použité tir_low/high. Podíly na 1 desetinu, průměr 2 místa při tvorbě. Sám konstruktor nevaliduje konzistenci, důvěřuje _summarize. Zobrazení mg/dL až ve volajícím routeru.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-779f632fa9a6a82f"></a>
### `WindowStats.sums_to_100`

**ID:** `SYMBOL-779f632fa9a6a82f` · **Umístění:** `backend/services/cgm_window_stats.py:186`

```python
sums_to_100(self) -> bool
```

Diagnosticky porovná součet osobního TIR/TAR s pevným TBR.

**Vstupy, výsledek, účinky a meze:** Round(tir+tbr+tar,1)==100. Tato trojice obecně není rozklad, protože TBR je vždy pod 3.9 a osobní cíl může začínat jinde. Nejde o datovou bránu ani úpravu procent. V aktuálním runtime routeru se vlastnost nepoužívá.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-0067178d4b747a3b"></a>
### `WindowStats.bands_sum_to_100`

**ID:** `SYMBOL-0067178d4b747a3b` · **Umístění:** `backend/services/cgm_window_stats.py:202`

```python
bands_sum_to_100(self) -> bool
```

Diagnosticky porovná součet tří osobních pásem s tolerancí.

**Vstupy, výsledek, účinky a meze:** Abs(below+tir+tar−100)<=0.1. Matematický rozklad před zaokrouhlením vyžaduje platné meze. U tří 33.3 vrátí kvůli binárnímu výsledku odchylky 0.10000000000000853 False, přestože komentář tento příklad slibuje tolerovat. Samotná procenta nezmění; aktuální runtime router vlastnost nečte.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-f05a1a563eaf1a33"></a>
### `resolve_targets`

**ID:** `SYMBOL-f05a1a563eaf1a33` · **Umístění:** `backend/services/cgm_window_stats.py:214`

```python
resolve_targets(target_low, target_high) -> tuple[float, float]
```

Převede profilové meze do hodnot používaných společnou statistickou cestou.

**Vstupy, výsledek, účinky a meze:** Pravdivý vstup převede float, nepravdivý použije 3.9/10.0. Číselná 0 tedy znamená default, text 0 se převede na skutečnou 0. Nevynucuje pořadí ani fyziologický rozsah; nečíselný text vyhodí. Sdíleno s mobilní serverovou statistikou; není náhradou validace při ukládání profilu.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-7e3d639074305150"></a>
### `_primary_source`

**ID:** `SYMBOL-7e3d639074305150` · **Umístění:** `backend/services/cgm_window_stats.py:235`

```python
_primary_source(rows, tz) -> Optional[str]
```

Vybere jediný zdroj pro celé posuvné okno.

**Vstupy, výsledek, účinky a meze:** Bez řádků None, jediný zdroj přímo. Při více zdrojích líně zavolá reportovou _resolve_cgm_sources(rows,tz,1) a použije pouze primary; segmenty zahodí. Parametr 1 zůstává i při jiném programovém window. Při chybě varování s textem do 200 znaků, pak fallback počtem řádků; při prázdném primary stejný fallback bez chyby. Vítězí nejvyšší počet, při rovnosti lexikograficky vyšší jméno. Fallback počítá i řádky s value None a sám neopravuje kadenci.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-124036bba67babe2"></a>
### `_primary_source.lambda#1`

**ID:** `SYMBOL-124036bba67babe2` · **Umístění:** `backend/services/cgm_window_stats.py:267`

```python
lambda item
```

Rozhodne deterministickou shodu ve fallbacku zdrojů.

**Vstupy, výsledek, účinky a meze:** Klíč (počet, jméno zdroje) pro max. Při stejném počtu vyhraje řetězec s vyšším lexikografickým pořadím; nejde o preferenci výrobce, kvality senzoru nebo aktuálně zvolený zdroj telefonu.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-68d06b410126d184"></a>
### `compute_window_stats`

**ID:** `SYMBOL-68d06b410126d184` · **Umístění:** `backend/services/cgm_window_stats.py:270`

```python
compute_window_stats(db: AsyncSession, user_id: int, *, now: datetime, tir_low: float, tir_high: float, tz=None, window: timedelta=DEFAULT_WINDOW, min_readings: int=MIN_READINGS, use_cache: bool=True) -> Optional[WindowStats]
```

Načte filtrované CGM a poskytne případně uložený výsledek pro hodinky.

**Vstupy, výsledek, účinky a meze:** Async, účet/now/prahy, volitelná zóna, okno výchozí 24 h, minimum 12, cache True. Cache klíč účet/low/high/délka_okna_s; neobsahuje now,tz,min_readings. Platný jen expiry>monotonic. Jinak jeden SELECT source/timestamp/value: účet, oba časové kraje včetně, bez manual/mock/kalibrací/smazaných a přes původní kvalitativní filtr. Bez ORDER BY či DISTINCT. _summarize vrátí objekt nebo None, obojí se uloží. Window_h max(1,int(round(hodiny))) je popis, přesný SQL interval zůstává původní. DB chyby propagují do routeru, který je zachytí a ponechá aktuální glykémii. Bez DB zápisů; lokální cache má vedlejší účinek.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-939196ec5a72768a"></a>
### `_summarize`

**ID:** `SYMBOL-939196ec5a72768a` · **Umístění:** `backend/services/cgm_window_stats.py:351`

```python
_summarize(rows, *, tz, tir_low: float, tir_high: float, window_h: int, min_readings: int) -> Optional[WindowStats]
```

Spočítá podíly a průměr z vybraného jediného zdroje.

**Vstupy, výsledek, účinky a meze:** Nejdříve minimum všech řádků, pak primary, vyřazení jiných zdrojů a None hodnot a druhé minimum. Volá společná pásma a mean_sd_cv BEZ časových vah; používá podíl měření. Vrací WindowStats s round1 pro procenta/round2 pro avg a count. Minimum 0 v přímém volání umožní prázdný nulový objekt, ale běžná cesta má 12. Hodnota 0 sama se nevyřadí. Nezajišťuje klinické pokrytí 14 dní/70 %.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-cf55d631db571243"></a>
### `_remember`

**ID:** `SYMBOL-cf55d631db571243` · **Umístění:** `backend/services/cgm_window_stats.py:397`

```python
_remember(key: tuple, stats: Optional[WindowStats]) -> None
```

Uloží úspěšný či nedostupný výsledek do lokální mezipaměti.

**Vstupy, výsledek, účinky a meze:** Při počtu položek≥512 odstraní ty s expiry<=monotonic; pokud zůstává plná, vyprázdní celou. Potom uloží key s koncem monotonic+60 s. Není LRU a nemá per-key zámek ani invalidaci podle vloženého CGM. I opakovaný klíč při plné mapě může vyvolat úklid. Platí pouze v jednom procesu.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-2ceb9ce8ea79e932"></a>
### `clear_cache`

**ID:** `SYMBOL-2ceb9ce8ea79e932` · **Umístění:** `backend/services/cgm_window_stats.py:408`

```python
clear_cache() -> None
```

Vyprázdní mezipaměť statistik v aktuálním procesu.

**Vstupy, výsledek, účinky a meze:** Smaže celou lokální mapu; žádný DB nebo síťový účinek. Existuje pro testy a výslovné zajištění nového výpočtu. Aktuální čtení runtime volajících neprokázalo jeho automatické vyvolání po ingestu; nelze proto slíbit okamžité přepočítání po každém vzorku.

**Souvislosti:** [Společná knihovna](glykemicka-knihovna.md), [uživatelský widget](../../uzivatel/garmin-widget.md), [příjem a kvalita CGM](../../technika/cgm-zdroje-a-kvalita.md), [hranice posuvného okna](../../technika/cgm-statistiky-knihovna.md).

