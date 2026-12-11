# Reference hyper epizod, následného vzestupu a časových lookup

[Reference](../README.md) · [Výpočty a modulový kontext](../../technika/report-tar-rebound.md) · [Souvislosti reportu](../../medicina/report-souvislosti.md)

Sedm definic propojuje společné epizodové jádro, hlavní a osobní hyper sadu, časové řezy a popisný podíl vzestupu po hypo. Stejný práh neznamená stejnou definici ani jmenovatel.

## Modul `backend/routers/export_report.py`

<a id="symbol-193a30827a1ad097"></a>
### `_detect_tar_episodes`

**ID:** `SYMBOL-193a30827a1ad097` · **Umístění:** `backend/routers/export_report.py:5878`

```python
_detect_tar_episodes(cgm_rows: list, tir_high: float=TAR_EPIZODA_MEZINARODNI, min_dur_min: int=15, correction_bolus_ts: list | None=None, meritko: str='mezinarodni') -> list
```

Převede původní časově vážené hyper epizody ze společného CGM jádra na řádky reportu; nevytváří vlastní definici začátku či konce. Hlavní builder přes hyper_epizody_dve_meritka získává hlavní standardní a případně doplňkovou osobní sadu (CALC-REPORT-TAR-EVENTS).

**Vstupy, výsledek, účinky a meze:** Vstupem jsou CGM objekty s timestamp a value v mmol/L. Jádro vyfiltruje chybějící čas/hodnotu a řadí; tir_high je výchozí 10, meritko textová značka. min_dur_min i correction_bolus_ts jsou pouze kompatibilní parametry bez účinku. Původní core používá váhy, 15 min potvrzení startu/návratu, přerušení mezerou >16 min, L2 po souvislých 15 min nad 13.9 a vlastní 90/120 pravidlo prodloužené hyper; nejde o počet bodů. Vrací nový seznam: ISO start/end, místní čas/den/hodinu podle reportového ContextVar, zaokrouhlené trvání na celé minuty a peak na 2 desetiny, práh, TAR1/TAR2, okna noc 0–6 / pozdní večer 22–24 podle začátku a přes_půlnoc, prvotní root_cause Nezjistena a odlišné konec_pozorovan/ongoing/prodlouzena/meritko. Ongoing není opak konec_pozorovan: krátký nepotvrzený návrat může mít obě False. Prázdný výstup je bez detekce; žádný IO, mutace vstupních řádků, log nebo souběžný stav mimo čtený časový kontext. Nevaliduje konečnost/typy/časové zóny; neporovnatelné časy nebo hodnoty mohou vyvolat chybu a není vlastní retry. Samostatné jádro a formátovače jsou dříve popsané závislosti, nových 78 případů společně pokrývá wrapper, nikoli nové klinické převzetí.

**Souvislosti:** [Dvě výpočtové karty a meze](../../technika/report-tar-rebound.md), [původní hypo a zotavení](../../technika/report-epizody-zotaveni-frekvence.md), [rescue časové souvislosti](../../technika/report-rescue.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).

<a id="symbol-ce8e8ba98a1de9b1"></a>
### `hyper_epizody_dve_meritka`

**ID:** `SYMBOL-ce8e8ba98a1de9b1` · **Umístění:** `backend/routers/export_report.py:5940`

```python
hyper_epizody_dve_meritka(cgm_rows: list, target_high) -> tuple
```

Vrátí dvojici hlavních epizod nad 10 mmol/L a volitelného doplňku nad horní mezí profilu. Osobní sada nemění standardní počty a sama nemá být klinickým hodnocením (CALC-REPORT-TAR-EVENTS).

**Vstupy, výsledek, účinky a meze:** CGM vstup deleguje dvakrát _detect_tar_episodes, standard vždy s meritko mezinarodni. target_high převede float; None, TypeError/ValueError znamenají neznámou mez. Doplněk s meritko cil vznikne pouze při absolutním rozdílu >=0.05; jinak druhá položka None, nikoli prázdná známá sada. Známá odlišná mez s nulou nálezů dá [], takže jde o jiný stav. Nemá vlastní profilové rozsahy ani finite guard; NaN v přímém kontraktu doplněk nevytvoří, přestože profilové API má širší FiniteFloatModel validaci. Validní číselný řetězec převést umí. Bez IO, změn vstupu a retry, může propagovat chybu jádra/časů. Hlavní builder volá na řádku 9003 (kontext 8998–9010); používá už _tir_high s fallbackem, takže úroveň pomocníka None a skutečně předané nastavení je nutné rozlišit. Tolerance je přesné porovnání floating-point hodnot, nikoli příslib stejné klasifikace každého bodu. Izolovaná kontrola obou sad, hranic a neznámých vstupů je součást 78 společných případů.

**Souvislosti:** [Dvě výpočtové karty a meze](../../technika/report-tar-rebound.md), [původní hypo a zotavení](../../technika/report-epizody-zotaveni-frekvence.md), [rescue časové souvislosti](../../technika/report-rescue.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).

<a id="symbol-8541dea2d0a3e822"></a>
### `_rc_nearest`

**ID:** `SYMBOL-8541dea2d0a3e822` · **Umístění:** `backend/routers/export_report.py:5968`

```python
_rc_nearest(ts_list: list, rows: list, target, max_diff_s: float)
```

Najde nejbližší časově indexovaný řádek v povoleném odstupu; slouží paměťovému přiřazování kontextu k epizodám bez samostatné query pro každou událost.

**Vstupy, výsledek, účinky a meze:** ts_list musí být vzestupný a délkově/indexově sladěný s rows; target je porovnatelný datetime, max_diff_s sekundy včetně hranice. bisect_left vybere sousedy i−1 a i, porovná absolutní rozdíl; mění kandidáta jen při přísně menším rozdílu, proto remíza připadne dřívějšímu. Přesný duplicitní timestamp vybere první na bisect_left. Vrátí původní objekt, nebo None pro žádný řádek nebo odstup >limit; nulu vzdálenosti zachovává. Nevytváří nový řádek, nesortuje/nevaliduje a nemá IO či změnu vstupů. Záporná tolerance odmítne i shodu, rozdílné seznamy mohou vyvolat IndexError či potichu omezit kandidáty, naive/aware TypeError se neobnovuje. Složitost O(log n), bez vlastního souběhu. Nové společné kontroly zahrnují remízu, duplicity, přesnou toleranci a kontrakt chyb.

**Souvislosti:** [Dvě výpočtové karty a meze](../../technika/report-tar-rebound.md), [původní hypo a zotavení](../../technika/report-epizody-zotaveni-frekvence.md), [rescue časové souvislosti](../../technika/report-rescue.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).

<a id="symbol-8febc2defdf42426"></a>
### `_rc_count_between`

**ID:** `SYMBOL-8febc2defdf42426` · **Umístění:** `backend/routers/export_report.py:5987`

```python
_rc_count_between(ts_list: list, lo, hi) -> int
```

Spočítá časové záznamy v intervalu s levým krajem včetně a pravým bez, aby paměťové přiřazení odpovídalo příslušnému SQL časovému filtru.

**Vstupy, výsledek, účinky a meze:** Vstup vzestupné ts_list a porovnatelné lo/hi; výsledek bisect_left(hi)−bisect_left(lo), počítá všechny duplicity. Prázdný či nulový interval dává 0. Při obrácených krajích může vrátit záporné číslo, protože nevaliduje pořadí, nikoli automatickou nulu. Nejde o časově vážené minuty nebo počet různých událostí. Bez IO, mutace, logu/stavu/retry, O(log n); neporovnatelné typy propagují chybu. Používají jej prefetche klasifikace souvislostí, jejich pravidla nejsou sama ověřena pouhou funkčností lookup. Hrany a záporný kontrakt pokrývá společný výsledek 78 případů.

**Souvislosti:** [Dvě výpočtové karty a meze](../../technika/report-tar-rebound.md), [původní hypo a zotavení](../../technika/report-epizody-zotaveni-frekvence.md), [rescue časové souvislosti](../../technika/report-rescue.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).

<a id="symbol-76ad49d3cacb6cec"></a>
### `_rc_slice_incl`

**ID:** `SYMBOL-76ad49d3cacb6cec` · **Umístění:** `backend/routers/export_report.py:5992`

```python
_rc_slice_incl(ts_list: list, rows: list, lo, hi) -> list
```

Vyřízne časové řádky v plně uzavřeném intervalu; rebound jej používá pro zahrnutí obou přesných krajů následného okna (CALC-REPORT-REBOUND-EPISODES).

**Vstupy, výsledek, účinky a meze:** Vzestupné ts_list odpovídá rows, lo/hi jsou porovnatelné časy. Použije rows[bisect_left(lo):bisect_right(hi)], tedy [lo,hi], včetně všech duplicit v krajních okamžicích. Vrací nový seznam odkazů na původní objekty; nemutuje zdroj, ale objekty nekopíruje. Nulové okno může obsahovat přesné body, obrácené je prázdné. Nenormalizuje pořadí ani zóny a nekontroluje délky; chyby či špatné zarovnání se propagují. Bez IO/stavu/retry, hledání O(log n) a kopie O(k). Samotný helper neprovádí minimum pokrytí ani validaci CGM. Hrany, duplicity a identita kopie jsou vykonané v 78 společných případech.

**Souvislosti:** [Dvě výpočtové karty a meze](../../technika/report-tar-rebound.md), [původní hypo a zotavení](../../technika/report-epizody-zotaveni-frekvence.md), [rescue časové souvislosti](../../technika/report-rescue.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).

<a id="symbol-d7a6450900448332"></a>
### `_rc_slice_left_incl`

**ID:** `SYMBOL-d7a6450900448332` · **Umístění:** `backend/routers/export_report.py:5997`

```python
_rc_slice_left_incl(ts_list: list, rows: list, lo, hi) -> list
```

Vyřízne časové řádky v intervalu s levým krajem včetně a pravým bez pro prefetchnutý kontext epizod.

**Vstupy, výsledek, účinky a meze:** Vzestupné a indexově sladěné ts_list/rows, porovnatelné lo/hi. Vrací nový seznam rows[bisect_left(lo):bisect_left(hi)], tedy [lo,hi); duplicity vlevo všechny uvnitř, vpravo všechny venku. Nulové i obrácené okno prázdné. Zůstávají stejné objekty, žádná změna vstupů, IO, časový kontext, retry nebo validace/korekce nesladěných seznamů. Neznalost času/naive-aware může způsobit TypeError. O(log n+k), kontextové klasifikátory si definují vlastní šířku a výklad, tento helper nepotvrzuje jejich příčiny. Hrany a nulové okno jsou součást 78 společných kontrol.

**Souvislosti:** [Dvě výpočtové karty a meze](../../technika/report-tar-rebound.md), [původní hypo a zotavení](../../technika/report-epizody-zotaveni-frekvence.md), [rescue časové souvislosti](../../technika/report-rescue.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).

<a id="symbol-95cf2244c79b3163"></a>
### `_calc_rebound_rate`

**ID:** `SYMBOL-95cf2244c79b3163` · **Umístění:** `backend/routers/export_report.py:6018`

```python
_calc_rebound_rate(hypo_ev: list, cgm_rows: list, *, threshold: float=_REBOUND_THRESHOLD_MMOL, window_min: int=_REBOUND_WINDOW_MIN, patient_threshold: float | None=None) -> dict
```

Spočítá podíl hypo epizod s alespoň jedním následným CGM maximem nad hlavní či osobní mezí; jmenovatelem jsou jen epizody s bodem ve vybraném okně. Jde o popis projektového pravidla, nikoli rizikovou klasifikaci nebo důkaz příčiny (CALC-REPORT-REBOUND-EPISODES).

**Vstupy, výsledek, účinky a meze:** hypo_ev jsou slovníky start v ISO a duration_min, CGM rows musí být již seřazené a časově porovnatelné. Hlavní threshold default 10 mmol/L, window_min 120 min. Vypočte kotvu start+duration_min (default 0) a přes _rc_slice_incl vezme [kotva,kotva+window]; nikoli pole end, zotaveni_min nebo potvrzený konec. Jeden bod stačí, bez bodu nehodnotitelná; max striktně >prahu počítá nález, rovnost ne. Podíl zaokrouhlí na 1 desetinu, bez hodnotitelné None, naměřená absence 0. total_hypos jsou všechny, evaluable/unevaluable oddělené. Tentýž bod smí hodnotit více epizod. Osobní mez pouze None znamená neznalost; číselný vstup se zde nepřevádí, nula je známá a profilové validace nejsou odpovědností helperu. Stejný jmenovatel, vlastní count/rate, hlavní číslo nezměněné; patient_threshold_is_intl je abs(rozdíl)<0.05, což nemusí znamenat stejný count, viz FIND-D3-666. Vážené duration se může lišit od potvrzeného zotavení a ani konec_pozorovan=False nevyřazuje epizodu, FIND-D3-665. Žádná vlastní kontrola duplicit, kvality, výpadku, pokrytí, minima trvání vzestupu ani kauzálního vlivu rescue. Bez IO/mutace/retry/souběhu; neplatné ISO, duration=None, nečíselný práh nebo naive/aware mohou propagovat ValueError/TypeError. Aktuální main předává raw osobní mez bez fallbacku; HTML neutrálně vypisuje N/M, celé procento a případný počet bez dat, starý slovník má kompatibilní jmenovatel všech. Původní úzký HTML úsek a scale note s přiznaným formátovacím nosičem byly vykonány vedle výpočtu v 78 společných případech, nikoli celý report.

**Souvislosti:** [Dvě výpočtové karty a meze](../../technika/report-tar-rebound.md), [původní hypo a zotavení](../../technika/report-epizody-zotaveni-frekvence.md), [rescue časové souvislosti](../../technika/report-rescue.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).

