# Reference vložených grafů a denních karet reportu

[Reference](../README.md) · [Kontext grafů](../../technika/report-grafy-javascript.md) · [Hlavní sestavení](../../technika/report-skladani.md) · [Ovládání mapy a souhrnu](report-ovladani.md)

Jednotlivé karty všech 21 inicializátorů a 92 jejich callbacků plus jeden inline stacking handler. Jména vycházejí z cíle a účelu. Signatury ukazují vstupní parametry; parserové náhradní nuly nejsou skutečné hodnoty Pythonových vložení. Grafové funkce mají zdrojové ověření, pouze stacking handler čtyři nově vykonané případy.

## Modul `backend/routers/report_html.py`

<a id="symbol-6ce0df923b23fc71"></a>
### `charts.agp.initialize`

**ID:** `SYMBOL-6ce0df923b23fc71` · **Umístění:** `backend/routers/report_html.py:7719`

```python
function () { /* inicializátor agp */ }
```

Inicializuje AGP z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné pole percentilů předá konfiguraci knihovně Chart. Cíl: agp. Pět řad p95/p5,p75/p25,p50 vytváří dvě pásma a medián; percentily se zde nepočítají. Y je pevně 2–16 mmol/L. Přidá body p5 pod 3,9 a vodorovnou čáru 3,9. Nemá vlastní guard chybějícího canvasu. Vyžaduje hotovou knihovnu Chart a případný annotation plugin. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-e477f26148e13802"></a>
### `charts.agp.labels.hour`

**ID:** `SYMBOL-e477f26148e13802` · **Umístění:** `backend/routers/report_html.py:7719`

```python
x=> /* labels.hour */
```

Vytvoří řídký časový popisek tříhodinové osy AGP.

**Vstupy, výsledek, účinky a meze:** Pro slot x vezme floor(hour_minute); vypíše h:00 jen při h dělitelném3 a zlomku hodiny<0,02, jinak prázdný řetězec. Nevypočítá časové pásmo. Používá labels AGP; závisí na numerickém hour_minute.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-84311f28fc44259d"></a>
### `charts.agp.annotations.lowP5`

**ID:** `SYMBOL-84311f28fc44259d` · **Umístění:** `backend/routers/report_html.py:7719`

```python
(x,i)=> /* annotations.lowP5 */
```

Doplní bodové značky nízkého pátého percentilu AGP.

**Vstupy, výsledek, účinky a meze:** ForEach přijímá bod x a index i; pouze při p5 != null a p5<3,9 vloží do místního ha pod klíčem hypo_i bod x=i,y=p5. Přesná 3,9 neprojde. Nemění percentily a svislý index je pořadí slotu, nikoli surový čas.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-015331e21dc8ff07"></a>
### `charts.agp.series.p95`

**ID:** `SYMBOL-015331e21dc8ff07` · **Umístění:** `backend/routers/report_html.py:7719`

```python
x=> /* series.p95 */
```

Vybere p95 v mmol/L pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. Známé číslo i null projde beze změny; pásmo/medián se skládá v rodiči.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-97376902d0160fa9"></a>
### `charts.agp.series.p5`

**ID:** `SYMBOL-97376902d0160fa9` · **Umístění:** `backend/routers/report_html.py:7719`

```python
x=> /* series.p5 */
```

Vybere p5 v mmol/L pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. Známé číslo i null projde beze změny; pásmo/medián se skládá v rodiči.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-136f69314675bbf1"></a>
### `charts.agp.series.p75`

**ID:** `SYMBOL-136f69314675bbf1` · **Umístění:** `backend/routers/report_html.py:7719`

```python
x=> /* series.p75 */
```

Vybere p75 v mmol/L pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. Známé číslo i null projde beze změny; pásmo/medián se skládá v rodiči.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-3abbe54bd8e2b154"></a>
### `charts.agp.series.p25`

**ID:** `SYMBOL-3abbe54bd8e2b154` · **Umístění:** `backend/routers/report_html.py:7719`

```python
x=> /* series.p25 */
```

Vybere p25 v mmol/L pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. Známé číslo i null projde beze změny; pásmo/medián se skládá v rodiči.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-e1d0e12e31e07629"></a>
### `charts.agp.series.p50`

**ID:** `SYMBOL-e1d0e12e31e07629` · **Umístění:** `backend/routers/report_html.py:7719`

```python
x=> /* series.p50 */
```

Vybere p50 v mmol/L pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. Známé číslo i null projde beze změny; pásmo/medián se skládá v rodiči.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-3bcaed56cba0705c"></a>
### `charts.agp.legend.visible`

**ID:** `SYMBOL-3bcaed56cba0705c` · **Umístění:** `backend/routers/report_html.py:7719`

```python
i=> /* legend.visible */
```

Skryje pomocné dolní řady z legendy AGP.

**Vstupy, výsledek, účinky a meze:** Přijímá legendovou položku i a vrací !i.text.startsWith(underscore). Řady _p5/_p25 se tak nezobrazí v legendě, jejich data se však nemažou. Předpokládá řetězec text.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-77a897d7b1b33d4e"></a>
### `charts.tir.initialize`

**ID:** `SYMBOL-77a897d7b1b33d4e` · **Umístění:** `backend/routers/report_html.py:7721`

```python
function () { /* inicializátor tir */ }
```

Inicializuje denní TIR z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné denní pole předá konfiguraci knihovně Chart. Cíl: tir. Sloupce mají osu 0–100 %. Barvu podle osobního/mezinárodního cíle vloží Python. Nemá vlastní guard chybějícího canvasu; samostatnou dostupnost celého reportu neurčuje. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-5ff4c5b481e19f3a"></a>
### `charts.tir.labels.date`

**ID:** `SYMBOL-5ff4c5b481e19f3a` · **Umístění:** `backend/routers/report_html.py:7721`

```python
x=> /* labels.date */
```

Vybere date.substring(5), tedy řetězcový konec data pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-03faea19e4f2b9f0"></a>
### `charts.tir.series.tir`

**ID:** `SYMBOL-03faea19e4f2b9f0` · **Umístění:** `backend/routers/report_html.py:7721`

```python
x=> /* series.tir */
```

Vybere tir_percent v % pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-723f6c841eceaa0e"></a>
### `charts.tir.series.tirColor`

**ID:** `SYMBOL-723f6c841eceaa0e` · **Umístění:** `backend/routers/report_html.py:7721`

```python
x=> /* series.tirColor */
```

Zvolí barvu denního sloupce TIR podle větve vložené Pythonem.

**Vstupy, výsledek, účinky a meze:** Přijímá den x. Pro standardní rozmezí porovnává tir_percent sTIR_CIL_PCT_D72, splnění zeleně, nesplnění žlutě; pro vlastní cíl vrátí jednotnou neutrální barvu. Skutečný výraz dodává _o16_graf_tir_js, parserová nula není jeho běhová hodnota. Jde o barvu již známého čísla.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-b059fa6e285e99f3"></a>
### `charts.tir.axis.tirPercent`

**ID:** `SYMBOL-b059fa6e285e99f3` · **Umístění:** `backend/routers/report_html.py:7721`

```python
v=> /* axis.tirPercent */
```

Doplní jednotku k rysce osy grafu.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu v a vrací JavaScriptové v + '%'. Číslo nepřevádí, nezaokrouhluje a nevaliduje. Výsledek je pouze text osy; u hodiny nevypočítává minuty.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-e81c84f4cc39521b"></a>
### `charts.tdd.initialize`

**ID:** `SYMBOL-e81c84f4cc39521b` · **Umístění:** `backend/routers/report_html.py:7723`

```python
function () { /* inicializátor tdd */ }
```

Inicializuje denní TDD z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné denní pole předá konfiguraci knihovně Chart. Cíl: tdd. Fialové sloupce dávky v U, s datovým popiskem. Nemá vlastní guard chybějícího canvasu. Jde o zobrazení připraveného TDD, nikoli nový součet dávek. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-c1c3a48860a75d10"></a>
### `charts.tdd.labels.date`

**ID:** `SYMBOL-c1c3a48860a75d10` · **Umístění:** `backend/routers/report_html.py:7723`

```python
x=> /* labels.date */
```

Vybere date.substring(5) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-5d6ea69796a4b546"></a>
### `charts.tdd.series.tdd`

**ID:** `SYMBOL-5d6ea69796a4b546` · **Umístění:** `backend/routers/report_html.py:7723`

```python
x=> /* series.tdd */
```

Vybere tdd v U pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-da738e73a7979a16"></a>
### `charts.tdd.axis.tddUnit`

**ID:** `SYMBOL-da738e73a7979a16` · **Umístění:** `backend/routers/report_html.py:7723`

```python
v=> /* axis.tddUnit */
```

Doplní jednotku k rysce osy grafu.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu v a vrací JavaScriptové v + 'U'. Číslo nepřevádí, nezaokrouhluje a nevaliduje. Výsledek je pouze text osy; u hodiny nevypočítává minuty.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-4686c144ec0dd087"></a>
### `charts.stressChart.initialize`

**ID:** `SYMBOL-4686c144ec0dd087` · **Umístění:** `backend/routers/report_html.py:7725`

```python
function () { /* inicializátor stressChart */ }
```

Inicializuje stres a TIR z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 5 párů předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: stressChart. Bodový graf denního stresu proti TIR; obě osy 0–100. Fallback y na staré cgm pole je kompatibilita formátu, ne nový výpočet TIR. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-364a4a6201058c64"></a>
### `charts.stressChart.series.stressPair`

**ID:** `SYMBOL-364a4a6201058c64` · **Umístění:** `backend/routers/report_html.py:7725`

```python
x=> /* series.stressPair */
```

Převede pár stresu a CGM do bodu scatter grafu.

**Vstupy, výsledek, účinky a meze:** Zx vrátí nový objekt x=stress,y=tir, pokud tir není undefined; jen jinak použije starší cgm. Výslovné tir:null se nenahradí cgm. Neodvozuje korelaci ani TIR a nefiltruje hodnoty; jednotky jsou Garmin skóre a procento mezinárodního TIR v aktuálním kontraktu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-a7beff361aec0ea9"></a>
### `charts.wellnessChart.initialize`

**ID:** `SYMBOL-a7beff361aec0ea9` · **Umístění:** `backend/routers/report_html.py:7727`

```python
function () { /* inicializátor wellnessChart */ }
```

Inicializuje denní skóre zátěže z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné denní pole předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: wellnessChart. Sloupce 0–100; nehodnocený den má plovoucí sloupec[0,100] a zvláštní barvu, nevydává se za číselné skóre 100. Tooltip vypíše nehodnocení, pokrytí a zachycenou nízkou hodnotu. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-b53209c7e4cc102d"></a>
### `charts.wellnessChart.labels.date`

**ID:** `SYMBOL-b53209c7e4cc102d` · **Umístění:** `backend/routers/report_html.py:7727`

```python
x=> /* labels.date */
```

Vybere date.substring(5) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-4d78fe36488c1941"></a>
### `charts.wellnessChart.series.scoreOrUnknown`

**ID:** `SYMBOL-4d78fe36488c1941` · **Umístění:** `backend/routers/report_html.py:7727`

```python
x=> /* series.scoreOrUnknown */
```

Zachová nehodnocený den jako zvláštní sloupec místo nulového skóre.

**Vstupy, výsledek, účinky a meze:** Zx vrátí score, nebo při score==null dvojici [0,100] pro plovoucí sloupec. Null i undefined jsou nehodnocené, známá 0 zůstane 0. Barvu a tooltip doplňují jiné callbacky; dvojice není přiřazené skóre 100.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-fe34244793c76fbe"></a>
### `charts.wellnessChart.series.scoreColor`

**ID:** `SYMBOL-fe34244793c76fbe` · **Umístění:** `backend/routers/report_html.py:7727`

```python
x=> /* series.scoreColor */
```

Odliší sloupec skóre, označený den a den bez hodnocení.

**Vstupy, výsledek, účinky a meze:** Přijímá den x; nejprve rozlišuje score==null a vobou větvích is_red_flag. Vrací jednu ze čtyř barevných konstant WL_SLOUPEC_* předaných Pythonem. Neznámé skóre se nerozhoduje jako nulové. Parserové řetězce 0 jsou pouze nosiče, nikoli skutečné barvy.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-151889b6eaf33186"></a>
### `charts.wellnessChart.tooltip.score`

**ID:** `SYMBOL-151889b6eaf33186` · **Umístění:** `backend/routers/report_html.py:7727`

```python
ctx=> /* tooltip.score */
```

Vysvětlí skutečné skóre nebo nehodnocený den ve výběru grafu.

**Vstupy, výsledek, účinky a meze:** Zcontextu ctx.dataIndex vezme den w. Score==null vrací Bez hodnocení, pokrytí nebo otazník a případně hodnotu pod 3,0; známé skóre vrací String(score). Nepočítá průměr ani kritérium označeného dne. Neplatný index není zvlášť ošetřen.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-a08a451c4a13107e"></a>
### `charts.sleepChart.initialize`

**ID:** `SYMBOL-a08a451c4a13107e` · **Umístění:** `backend/routers/report_html.py:7729`

```python
function () { /* inicializátor sleepChart */ }
```

Inicializuje spánek a ranní glykémie z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 3 páry předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: sleepChart. Scatter s osou spánku 3–12 h a glykémie 3–12 mmol/L. Připravené body mimo pevné osy mohou ležet mimo kreslicí oblast; údaj tím není přepočten. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-fb8a122bc16dbb96"></a>
### `charts.sleepChart.series.sleepPair`

**ID:** `SYMBOL-fb8a122bc16dbb96` · **Umístění:** `backend/routers/report_html.py:7729`

```python
x=> /* series.sleepPair */
```

Převede spánkový pár na bod délky spánku a ranní glykémie.

**Vstupy, výsledek, účinky a meze:** Zx vytvoří objekt x=sleep_hours v hodinách,y=morning_cgm v mmol/L. Nemění vstup a nepočítá korelaci. Chybějící či mimoosé hodnoty předává grafové knihovně bez dodatečné validace.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-d3d42babd2944760"></a>
### `charts.sleepChart.tooltip.sleep`

**ID:** `SYMBOL-d3d42babd2944760` · **Umístění:** `backend/routers/report_html.py:7729`

```python
ctx=> /* tooltip.sleep */
```

Vypíše souřadnice vybraného spánkového páru.

**Vstupy, výsledek, účinky a meze:** Použije ctx.parsed.x/y a připojí h spánku a mmol/L. Šipka je popisek bodu, ne výpočet příčinnosti. Číselný zápis má běžné JS vložení, nikoli samostatnou lokalizaci reportu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-2270dc01dac7bcc6"></a>
### `charts.bolusTimingChart.initialize`

**ID:** `SYMBOL-2270dc01dac7bcc6` · **Umístění:** `backend/routers/report_html.py:7731`

```python
function () { /* inicializátor bolusTimingChart */ }
```

Inicializuje histogram času bolusu z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky pravdivý objekt buckets předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: bolusTimingChart. Šest pevně seřazených košů, chybějící/nepravdivý počet nahrazuje 0. Všechny mají neutrální barvu. Starý klíč optimal je pouze název datového koše, nikoli zdejší zdravotní hodnocení. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-2fbab280ed5af3b2"></a>
### `charts.bbTimelineChart.initialize`

**ID:** `SYMBOL-2fbab280ed5af3b2` · **Umístění:** `backend/routers/report_html.py:7733`

```python
function () { /* inicializátor bbTimelineChart */ }
```

Inicializuje časová řada Body Battery z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 3 body předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: bbTimelineChart. Čára 0–100 a vlastní referenční čára BB_NIZKY_PRAH_D76. Zdrojový kód této inicializace nepřidává značky jednotlivých hypo příhod, přestože okolní popis grafu je zmiňuje; bez nového vizuálního dokladu to nelze slíbit. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-e9108c0019da08a4"></a>
### `charts.bbTimelineChart.labels.time`

**ID:** `SYMBOL-e9108c0019da08a4` · **Umístění:** `backend/routers/report_html.py:7733`

```python
d=> /* labels.time */
```

Vybere ts.substring(5,13), tedy zkrácený časový řetězec pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-7bc5bb63d63779f3"></a>
### `charts.bbTimelineChart.series.bb`

**ID:** `SYMBOL-7bc5bb63d63779f3` · **Umístění:** `backend/routers/report_html.py:7733`

```python
d=> /* series.bb */
```

Vybere bb, Body Battery0–100 pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-de08a53416f4f86e"></a>
### `charts.ouraChart.initialize`

**ID:** `SYMBOL-de08a53416f4f86e` · **Umístění:** `backend/routers/report_html.py:7735`

```python
function () { /* inicializátor ouraChart */ }
```

Inicializuje Oura HRV a teplota z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 5 dní předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: ouraChart. Dvě osy: HRV v ms a odchylka teploty v °C, bez vlastní klasifikace. Chybějící body předává knihovně, nevytváří fyziologický odhad. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-c3a97f32286d7db5"></a>
### `charts.ouraChart.labels.date`

**ID:** `SYMBOL-c3a97f32286d7db5` · **Umístění:** `backend/routers/report_html.py:7735`

```python
d=> /* labels.date */
```

Vybere date.substring(5) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-3688c43d7df5449b"></a>
### `charts.ouraChart.series.hrv`

**ID:** `SYMBOL-3688c43d7df5449b` · **Umístění:** `backend/routers/report_html.py:7735`

```python
d=> /* series.hrv */
```

Vybere hrv v ms pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-efcd4095cc3eb0bf"></a>
### `charts.ouraChart.series.temperature`

**ID:** `SYMBOL-efcd4095cc3eb0bf` · **Umístění:** `backend/routers/report_html.py:7735`

```python
d=> /* series.temperature */
```

Vybere temp_dev v °C pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-046d3d84e076c3e2"></a>
### `charts.strainChart.initialize`

**ID:** `SYMBOL-046d3d84e076c3e2` · **Umístění:** `backend/routers/report_html.py:7737`

```python
function () { /* inicializátor strainChart */ }
```

Inicializuje ranní Strain z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 5 dní předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: strainChart. Sloupce 0–100, neutrální barva a čára STRAIN_PRAH_D76. Samotný graf nepřepočítává složky skóre a nedává léčebný pokyn. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-7adf0bb633e13312"></a>
### `charts.strainChart.labels.date`

**ID:** `SYMBOL-7adf0bb633e13312` · **Umístění:** `backend/routers/report_html.py:7737`

```python
d=> /* labels.date */
```

Vybere date.substring(5) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-dc4f48fcf75c5c51"></a>
### `charts.strainChart.series.score`

**ID:** `SYMBOL-dc4f48fcf75c5c51` · **Umístění:** `backend/routers/report_html.py:7737`

```python
d=> /* series.score */
```

Vybere score 0–100 pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-4bba754efd26fdf7"></a>
### `charts.bpTrendChart.initialize`

**ID:** `SYMBOL-4bba754efd26fdf7` · **Umístění:** `backend/routers/report_html.py:7739`

```python
function () { /* inicializátor bpTrendChart */ }
```

Inicializuje krevní tlak z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 3 měření předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: bpTrendChart. Systola a diastola sdílejí mmHg osu; suggestedMin50/suggestedMax160 jsou návrhy rozsahu, nikoli pevné min/max ani diagnostické hranice. Dospělé cílové čáry přicházejí z Pythonové věkové větve. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-578d2051f7a2793c"></a>
### `charts.bpTrendChart.labels.date`

**ID:** `SYMBOL-578d2051f7a2793c` · **Umístění:** `backend/routers/report_html.py:7739`

```python
d=> /* labels.date */
```

Vybere date.substring(5,10) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-9eb0798ec126808e"></a>
### `charts.bpTrendChart.series.systolic`

**ID:** `SYMBOL-9eb0798ec126808e` · **Umístění:** `backend/routers/report_html.py:7739`

```python
d=> /* series.systolic */
```

Vybere systolic vmmHg pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-6958dbf716c0acc7"></a>
### `charts.bpTrendChart.series.diastolic`

**ID:** `SYMBOL-6958dbf716c0acc7` · **Umístění:** `backend/routers/report_html.py:7739`

```python
d=> /* series.diastolic */
```

Vybere diastolic vmmHg pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-b78622cb8d4efdb0"></a>
### `charts.hba1cTrendChart.initialize`

**ID:** `SYMBOL-b78622cb8d4efdb0` · **Umístění:** `backend/routers/report_html.py:7741`

```python
function () { /* inicializátor hba1cTrendChart */ }
```

Inicializuje trend HbA1c z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 2 měření předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: hba1cTrendChart. Řada procent s navrženým rozsahem 5–9, nikoli pevným ořezem. Věkově řízená anotační čára z Pythonu; laboratorní hodnoty se nepřevádějí. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-0c824ffbda02d20f"></a>
### `charts.hba1cTrendChart.labels.date`

**ID:** `SYMBOL-0c824ffbda02d20f` · **Umístění:** `backend/routers/report_html.py:7741`

```python
x=> /* labels.date */
```

Vybere date.substring(0,10) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-c27822a94ab5fc60"></a>
### `charts.hba1cTrendChart.series.value`

**ID:** `SYMBOL-c27822a94ab5fc60` · **Umístění:** `backend/routers/report_html.py:7741`

```python
x=> /* series.value */
```

Vybere value laboratorního HbA1c v % pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-a7b245b36c7e613c"></a>
### `charts.weightTrendChart.initialize`

**ID:** `SYMBOL-a7b245b36c7e613c` · **Umístění:** `backend/routers/report_html.py:7743`

```python
function () { /* inicializátor weightTrendChart */ }
```

Inicializuje trend hmotnosti z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 2 měření předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: weightTrendChart. Řada kilogramů s vyplněnou plochou a běžným automatickým rozsahem osy. Neukazuje samostatný cíl hmotnosti. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-fa69b02f1940bad5"></a>
### `charts.weightTrendChart.labels.date`

**ID:** `SYMBOL-fa69b02f1940bad5` · **Umístění:** `backend/routers/report_html.py:7743`

```python
x=> /* labels.date */
```

Vybere date.substring(0,10) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-02fb8cc32595d5f6"></a>
### `charts.weightTrendChart.series.value`

**ID:** `SYMBOL-02fb8cc32595d5f6` · **Umístění:** `backend/routers/report_html.py:7743`

```python
x=> /* series.value */
```

Vybere value hmotnosti v kg pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-e31dec841bad3d64"></a>
### `charts.bmiTrendChart.initialize`

**ID:** `SYMBOL-e31dec841bad3d64` · **Umístění:** `backend/routers/report_html.py:7745`

```python
function () { /* inicializátor bmiTrendChart */ }
```

Inicializuje trend BMI z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 2 měření předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: bmiTrendChart. Připravené BMI v kg/m²; dospělá anotační čára přichází z Pythonu. Samotný JS BMI z hmotnosti a výšky nepočítá. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-47580f6f85011a25"></a>
### `charts.bmiTrendChart.labels.date`

**ID:** `SYMBOL-47580f6f85011a25` · **Umístění:** `backend/routers/report_html.py:7745`

```python
x=> /* labels.date */
```

Vybere date.substring(0,10) pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-db31f1967bb72dda"></a>
### `charts.bmiTrendChart.series.value`

**ID:** `SYMBOL-db31f1967bb72dda` · **Umístění:** `backend/routers/report_html.py:7745`

```python
x=> /* series.value */
```

Vybere value BMI v kg/m² pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-e8e6d1a1f54e655b"></a>
### `charts.activityChart.initialize`

**ID:** `SYMBOL-e8e6d1a1f54e655b` · **Umístění:** `backend/routers/report_html.py:7747`

```python
function () { /* inicializátor activityChart */ }
```

Inicializuje kroky a glykémie z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 3 páry předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: activityChart. Scatter, glykémie má pevné 3–12 mmol/L; osa kroků zkracuje tisíce na celé k. Tooltip používá jazyk prohlížeče pro oddělovač tisíců, ne explicitní report locale. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-ebcf59643ec8fdaf"></a>
### `charts.activityChart.series.activityPair`

**ID:** `SYMBOL-ebcf59643ec8fdaf` · **Umístění:** `backend/routers/report_html.py:7747`

```python
p=> /* series.activityPair */
```

Převede den kroků a glykémie na bod scatter grafu.

**Vstupy, výsledek, účinky a meze:** Vrátí nový objekt x=steps,y=avg_cgm v mmol/L. Předané dny nefiltruje a statistiku r nepočítá; hodnoty předává přímo do rodičovského grafu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-23afbf8c2e606894"></a>
### `charts.activityChart.tooltip.activity`

**ID:** `SYMBOL-23afbf8c2e606894` · **Umístění:** `backend/routers/report_html.py:7747`

```python
ctx=> /* tooltip.activity */
```

Vypíše kroky a glykémii vybraného bodu aktivity.

**Vstupy, výsledek, účinky a meze:** Použije ctx.parsed.x.toLocaleString() bez explicitní locale a ctx.parsed.y. Tisícový zápis tedy vybírá prostředí prohlížeče. Vrací text s kroky a mmol/L; neprovádí převod glykémie.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-e6e36ff4cc10a022"></a>
### `charts.activityChart.axis.stepsThousands`

**ID:** `SYMBOL-e6e36ff4cc10a022` · **Umístění:** `backend/routers/report_html.py:7747`

```python
v=> /* axis.stepsThousands */
```

Zkrátí velké počty kroků na celé tisíce.

**Vstupy, výsledek, účinky a meze:** Při v>=1000 vrátí(v/1000).toFixed(0)+k, jinak původní v. Například 1500 se zobrazí 2k. Záporné hodnoty podmínkou neprojdou. Nezaokrouhluje uložený počet kroků, jen popisek osy.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-40fc224ea01652a6"></a>
### `charts.trendTirChart.initialize`

**ID:** `SYMBOL-40fc224ea01652a6` · **Umístění:** `backend/routers/report_html.py:7749`

```python
function () { /* inicializátor trendTirChart/trendGmiChart/trendCvChart */ }
```

Inicializuje měsíční trendy z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné měsíční pole a alespoň 2 záznamy has_data předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: trendTirChart/trendGmiChart/trendCvChart. Jeden inicializátor zakládá až tři grafy; každý canvas kontroluje samostatně. Všechna období ponechá na ose, neznámé měsíce v řadách mají null, spanGapsFalse u čar. TIR pevně 0–100 s čárou 70, CV čára 36. Barvy TIR rozlišují bezdat/low_coverage a dosažení prahu. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-ef4d0197250506a6"></a>
### `charts.trendTirChart.availability.measuredMonths`

**ID:** `SYMBOL-ef4d0197250506a6` · **Umístění:** `backend/routers/report_html.py:7749`

```python
x=> /* availability.measuredMonths */
```

Vybere měsíce se známým příznakem dat pro bránu trendových grafů.

**Vstupy, výsledek, účinky a meze:** Filter vrací x.has_data podle pravdivosti. Rodič vyžaduje alespoň 2 takové položky, ale pro skutečné řady stále používá celé m. Filtr tedy neodstraní prázdné měsíce zčasové osy.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-6466e9915737c9c2"></a>
### `charts.trendTirChart.labels.month`

**ID:** `SYMBOL-6466e9915737c9c2` · **Umístění:** `backend/routers/report_html.py:7749`

```python
x=> /* labels.month */
```

Vybere month_label pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-8b2f96d64661d884"></a>
### `charts.trendTirChart.series.tir`

**ID:** `SYMBOL-8b2f96d64661d884` · **Umístění:** `backend/routers/report_html.py:7750`

```python
x=> /* series.tir */
```

Předá měsíční tir nebo explicitní mezeru řady.

**Vstupy, výsledek, účinky a meze:** Zx vrátí x.tir při pravdivém has_data, jinak null. Nehodnotí samostatně počet měření či kvalitu; low_coverage zde číslo neskrývá. Rodič se věnuje barvě a u čar spanGaps:false.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-db7647dbcd7534a8"></a>
### `charts.trendTirChart.series.monthTirColor`

**ID:** `SYMBOL-db7647dbcd7534a8` · **Umístění:** `backend/routers/report_html.py:7750`

```python
x=> /* series.monthTirColor */
```

Zvolí vzhled měsíčního TIR podle dostupnosti a pokrytí.

**Vstupy, výsledek, účinky a meze:** Pořadí: !has_data světlá šedá; low_coverage průhledná šedá; jinak tir>=TIR_CIL_PCT_D72 zelená, pod prahem žlutá. Skutečný práh dodává Python, parserová 0 není jeho běhová hodnota. Barva nepřepočítává TIR.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-c5601537f48fcec6"></a>
### `charts.trendTirChart.tooltip.monthTir`

**ID:** `SYMBOL-c5601537f48fcec6` · **Umístění:** `backend/routers/report_html.py:7750`

```python
ctx=> /* tooltip.monthTir */
```

Doplní měsíční TIR o upozornění na slabé pokrytí.

**Vstupy, výsledek, účinky a meze:** Zctx.dataIndex vybere m. Bez has_data vrátí Bez dat; jinak TIR, low_coverage doplněk a pravdivé coverage_pct. Nulové pokrytí se v doplňku neukáže. Neprovádí nový odhad dostupnosti a nechrání index.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-fce74da2eae7d589"></a>
### `charts.trendTirChart.axis.tirPercent`

**ID:** `SYMBOL-fce74da2eae7d589` · **Umístění:** `backend/routers/report_html.py:7750`

```python
v=> /* axis.tirPercent */
```

Doplní jednotku k rysce osy grafu.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu v a vrací JavaScriptové v + '%'. Číslo nepřevádí, nezaokrouhluje a nevaliduje. Výsledek je pouze text osy; u hodiny nevypočítává minuty.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-12a1fd64162cc1ad"></a>
### `charts.trendTirChart.series.gmi`

**ID:** `SYMBOL-12a1fd64162cc1ad` · **Umístění:** `backend/routers/report_html.py:7751`

```python
x=> /* series.gmi */
```

Předá měsíční gmi nebo explicitní mezeru řady.

**Vstupy, výsledek, účinky a meze:** Zx vrátí x.gmi při pravdivém has_data, jinak null. Nehodnotí samostatně počet měření či kvalitu; low_coverage zde číslo neskrývá. Rodič se věnuje barvě a u čar spanGaps:false.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-c7e8fde0b8520d9e"></a>
### `charts.trendTirChart.axis.gmiPercent`

**ID:** `SYMBOL-c7e8fde0b8520d9e` · **Umístění:** `backend/routers/report_html.py:7751`

```python
v=> /* axis.gmiPercent */
```

Doplní jednotku k rysce osy grafu.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu v a vrací JavaScriptové v + '%'. Číslo nepřevádí, nezaokrouhluje a nevaliduje. Výsledek je pouze text osy; u hodiny nevypočítává minuty.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-b4ac5e6bd285dc0b"></a>
### `charts.trendTirChart.series.cv`

**ID:** `SYMBOL-b4ac5e6bd285dc0b` · **Umístění:** `backend/routers/report_html.py:7752`

```python
x=> /* series.cv */
```

Předá měsíční cv nebo explicitní mezeru řady.

**Vstupy, výsledek, účinky a meze:** Zx vrátí x.cv při pravdivém has_data, jinak null. Nehodnotí samostatně počet měření či kvalitu; low_coverage zde číslo neskrývá. Rodič se věnuje barvě a u čar spanGaps:false.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-ae938eb19830f838"></a>
### `charts.trendTirChart.axis.cvPercent`

**ID:** `SYMBOL-ae938eb19830f838` · **Umístění:** `backend/routers/report_html.py:7752`

```python
v=> /* axis.cvPercent */
```

Doplní jednotku k rysce osy grafu.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu v a vrací JavaScriptové v + '%'. Číslo nepřevádí, nezaokrouhluje a nevaliduje. Výsledek je pouze text osy; u hodiny nevypočítává minuty.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-1deefa397336af2f"></a>
### `charts.dailyGrid.initialize`

**ID:** `SYMBOL-1deefa397336af2f` · **Umístění:** `backend/routers/report_html.py:7755`

```python
function () { /* inicializátor dailyGrid */ }
```

Inicializuje denní karty z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné daily_profiles a přítomný dailyGrid předá konfiguraci knihovně Chart. Cíl: dailyGrid. Pro každý den nejprve vytvoří DOM kartu. I bez CGM bodů karta může zůstat, ale graf se nezaloží. Denní graf má pevné x0–1440 min a y2–14 mmol/L, IOB druhou osu až od 3 bodů, dávky vlastní svislé čáry. Není responsive a nemá animaci; data neukládá. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Inicializátor nejprve vloží definici `nc` podle jazyka reportu (`{_r211_nc_js}`, R2-11, 29. 10. 2026): v českém reportu `String(v)` s čárkou místo tečky, jinak beze změny; `null` dá prázdný text. Přes `nc` jdou viditelné hodnoty karty (TIR %, Ø glykémie, bolus v upozornění), štítek dávky a popisky os. Data grafu a geometrie zůstávají s tečkou.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-fc9ab99de8d43269"></a>
### `charts.dailyGrid.dailyCard.render`

**ID:** `SYMBOL-fc9ab99de8d43269` · **Umístění:** `backend/routers/report_html.py:7755`

```python
(d,i)=> /* dailyCard.render */
```

Vytvoří jednu denní DOM kartu a její CGM/IOB graf.

**Vstupy, výsledek, účinky a meze:** ForEach dostane den d a index i. Přidá lowcov a hypo/shypo třídy, vloží datum,TIR,průměr,počty měření/dávek a upozornění na časovou souvislost bolusu. Cílový canvas má id dp+i. DOM vloží před kontrolou cgm_points; bez bodů zůstane karta bez grafu. Přímé d.dose_points.length a d.cgm_points.length vyžadují pole. Počet dávek není počet NFC načtení. Barva tc používá Pythonový osobní/standardní výraz, ne parserovou 0. CGM má pevnou osu 2–14, IOB se přidá od 3 bodů s max + 0,5. Textové položky vkládá do innerHTML a předpokládá vnitřní kontrakt, nemá vlastní sanitizer, síť ani zápis účtu.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Inicializátor nejprve vloží definici `nc` podle jazyka reportu (`{_r211_nc_js}`, R2-11, 29. 10. 2026): v českém reportu `String(v)` s čárkou místo tečky, jinak beze změny; `null` dá prázdný text. Přes `nc` jdou viditelné hodnoty karty (TIR %, Ø glykémie, bolus v upozornění), štítek dávky a popisky os. Data grafu a geometrie zůstávají s tečkou.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-d082697fc937a300"></a>
### `charts.dailyGrid.dailyCard.annotations.dose`

**ID:** `SYMBOL-d082697fc937a300` · **Umístění:** `backend/routers/report_html.py:7755`

```python
(dp,di)=> /* dailyCard.annotations.dose */
```

Přidá svislou čáru jedné dávky do denního grafu.

**Vstupy, výsledek, účinky a meze:** Pro dp a index di uloží pod dose_di čáru x=dp.x. Rapid je oranžový, jiný typ fialový. Číselný štítek dávky se ukáže od amount >= 4 U, samotná čára je i pod 4. Jde o lokální mapu anotací; žádné podání dávky nevytváří.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Inicializátor nejprve vloží definici `nc` podle jazyka reportu (`{_r211_nc_js}`, R2-11, 29. 10. 2026): v českém reportu `String(v)` s čárkou místo tečky, jinak beze změny; `null` dá prázdný text. Přes `nc` jdou viditelné hodnoty karty (TIR %, Ø glykémie, bolus v upozornění), štítek dávky a popisky os. Data grafu a geometrie zůstávají s tečkou.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-82fdf04dda88f49d"></a>
### `charts.dailyGrid.dailyCard.series.cgmPoint`

**ID:** `SYMBOL-82fdf04dda88f49d` · **Umístění:** `backend/routers/report_html.py:7755`

```python
p=> /* dailyCard.series.cgmPoint */
```

Překopíruje připravené souřadnice bodu denní řady.

**Vstupy, výsledek, účinky a meze:** Zp vrátí nový objekt{x:p.x,y:p.y}. X jsou minuty místního dne, y je pro CGM mmol/L a pro IOB U. Nevyhlazuje, neřadí, nefiltruje a nedopočítává mezery. Osy i případný vizuální ořez řeší rodič.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-0f8dfa0d723c590a"></a>
### `charts.dailyGrid.dailyCard.axis.sixHours`

**ID:** `SYMBOL-0f8dfa0d723c590a` · **Umístění:** `backend/routers/report_html.py:7755`

```python
v=> /* dailyCard.axis.sixHours */
```

Vypíše šestihodinové rysky denní časové osy.

**Vstupy, výsledek, účinky a meze:** Zminut v vezme floor(v/60); při h%6===0 vrátí h+h, jinak prázdný text. Graf má x0–1440 a krok 360. Nenormalizuje den ani časové pásmo, takže poslední bod může být 24 h.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-541fb06a635765ff"></a>
### `charts.dailyGrid.dailyCard.axis.targetTicks`

**ID:** `SYMBOL-541fb06a635765ff` · **Umístění:** `backend/routers/report_html.py:7755`

```python
a=> /* dailyCard.axis.targetTicks */
```

Nahradí rysky glykemické osy osobními mezemi.

**Vstupy, výsledek, účinky a meze:** Callback afterBuildTicks přijímá osu a a přepíše a.ticks dvěma objekty value=Pythonová dolní/horní mez. Je to skutečná mutace grafové osy, nikoli měření nebo profilu. Pevné min 2 / max 14 rodiče tím nezmění.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-91018787cb808570"></a>
### `charts.dailyGrid.dailyCard.axis.cgmDecimal`

**ID:** `SYMBOL-91018787cb808570` · **Umístění:** `backend/routers/report_html.py:7755`

```python
v=> /* dailyCard.axis.cgmDecimal */
```

Formátuje rysku denní číselné osy na jedno místo.

**Vstupy, výsledek, účinky a meze:** Vstup v musí podporovat toFixed; vrací `nc(v.toFixed(1))` (R2-11): v českém reportu s desetinnou čárkou, známou nulu tedy jako 0,0, jinak 0.0. Neomezuje rozsah; CGM osa má mmol/L, druhá osa IOB U.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-895cc2e4f2140da0"></a>
### `charts.dailyGrid.dailyCard.axis.gridColor`

**ID:** `SYMBOL-895cc2e4f2140da0` · **Umístění:** `backend/routers/report_html.py:7755`

```python
ctx=> /* dailyCard.axis.gridColor */
```

Odliší barvu vodorovné mřížky u osobní dolní meze.

**Vstupy, výsledek, účinky a meze:** Zctx.tick.value vrátí červený odstín při hodnotě<=Pythonové dolní meze, jinak oranžový. Barva je kreslicí vlastnost grafu, nikoli přepočet TBR. Parserová 0 zastupuje vloženou mez.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-3253058f36aee13e"></a>
### `charts.dailyGrid.dailyCard.axis.iobMaximumInput`

**ID:** `SYMBOL-3253058f36aee13e` · **Umístění:** `backend/routers/report_html.py:7755`

```python
p=> /* dailyCard.axis.iobMaximumInput */
```

Vybere IOB hodnoty pro horní mez denní druhé osy.

**Vstupy, výsledek, účinky a meze:** Map zp vrátí p.y v U. Rodič aplikuje Math.max nad všemi body a přičte 0,5. Tato funkce maximum sama nepočítá; nečíselné hodnoty mohou rozsah zneplatnit.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-c917af5b4d526b25"></a>
### `charts.dailyGrid.dailyCard.series.iobPoint`

**ID:** `SYMBOL-c917af5b4d526b25` · **Umístění:** `backend/routers/report_html.py:7755`

```python
p=> /* dailyCard.series.iobPoint */
```

Překopíruje připravené souřadnice bodu denní řady.

**Vstupy, výsledek, účinky a meze:** Zp vrátí nový objekt{x:p.x,y:p.y}. X jsou minuty místního dne, y je pro CGM mmol/L a pro IOB U. Nevyhlazuje, neřadí, nefiltruje a nedopočítává mezery. Osy i případný vizuální ořez řeší rodič.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-fd87680dc959e7cd"></a>
### `charts.dailyGrid.dailyCard.axis.iobDecimal`

**ID:** `SYMBOL-fd87680dc959e7cd` · **Umístění:** `backend/routers/report_html.py:7755`

```python
v=> /* dailyCard.axis.iobDecimal */
```

Formátuje rysku denní číselné osy na jedno místo.

**Vstupy, výsledek, účinky a meze:** Vstup v musí podporovat toFixed; vrací `nc(v.toFixed(1))` (R2-11): v českém reportu s desetinnou čárkou, známou nulu tedy jako 0,0, jinak 0.0. Neomezuje rozsah; CGM osa má mmol/L, druhá osa IOB U.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-61e3d1cab82f0a60"></a>
### `charts.avgIobChart.initialize`

**ID:** `SYMBOL-61e3d1cab82f0a60` · **Umístění:** `backend/routers/report_html.py:7757`

```python
function () { /* inicializátor avgIobChart */ }
```

Inicializuje průměrný IOB a CGM z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 3hodinové body předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: avgIobChart. Sloupce IOB v U; CGM čára se přidá, je-li alespoň jedna známá hodnota. Pak je druhá osa pevně 3–14 mmol/L. Nemění IOB model ani nedopočítává chybějící CGM. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-6811004b8ba2bf2b"></a>
### `charts.avgIobChart.series.iob`

**ID:** `SYMBOL-6811004b8ba2bf2b` · **Umístění:** `backend/routers/report_html.py:7757`

```python
d=> /* series.iob */
```

Vybere avg_iob v U pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-921ce53c461a2f72"></a>
### `charts.avgIobChart.availability.anyCgm`

**ID:** `SYMBOL-921ce53c461a2f72` · **Umístění:** `backend/routers/report_html.py:7757`

```python
d=> /* availability.anyCgm */
```

Rozhodne, zda průměrný IOB graf dostane i CGM osu a řadu.

**Vstupy, výsledek, účinky a meze:** Some přijímá hodinový záznam d a vrací d.avg_cgm!=null. Null / undefined jsou neznámé, číselná 0 je známá. Jediná známá položka stačí; jiné neznámé body tím nedopočítává.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-bbea7efdc926fd8c"></a>
### `charts.avgIobChart.series.cgm`

**ID:** `SYMBOL-bbea7efdc926fd8c` · **Umístění:** `backend/routers/report_html.py:7757`

```python
d=> /* series.cgm */
```

Vybere avg_cgm v mmol/L pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-6737192bb6cdf282"></a>
### `charts.avgIobChart.labels.hour`

**ID:** `SYMBOL-6737192bb6cdf282` · **Umístění:** `backend/routers/report_html.py:7757`

```python
d=> /* labels.hour */
```

Vybere hour následovanou h pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-cfc761903aca33bc"></a>
### `charts.avgIobChart.tooltip.iobCgm`

**ID:** `SYMBOL-cfc761903aca33bc` · **Umístění:** `backend/routers/report_html.py:7757`

```python
ctx=> /* tooltip.iobCgm */
```

Vypíše jednotku podle vybrané IOB nebo CGM řady.

**Vstupy, výsledek, účinky a meze:** Podle ctx.dataset.label.startsWith IOB/CGM vybere odpovídající údaj z ib[ctx.dataIndex]. IOB vypíše v U, známé CGM v mmol/L, neznámé CGM pomlčkou, jiná řada vrátí ctx.formattedValue. Předpokládá platný label a index.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-d82f07102be9d9b0"></a>
### `charts.isfBarChart.initialize`

**ID:** `SYMBOL-d82f07102be9d9b0` · **Umístění:** `backend/routers/report_html.py:7759`

```python
function () { /* inicializátor isfBarChart */ }
```

Inicializuje ISF podle části dne z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné pole bloků předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: isfBarChart. Sloupce připraveného ISF v mmol/L/U s barvou podle confidence. Rozsah a počet vzorků zůstávají v tooltipu; starší možné medium oranžově. Samotný odhad a použitelnost pocházejí z producenta. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-b49a76e2be55dda6"></a>
### `charts.isfBarChart.labels.block`

**ID:** `SYMBOL-b49a76e2be55dda6` · **Umístění:** `backend/routers/report_html.py:7759`

```python
b=> /* labels.block */
```

Vybere block, jméno části dne pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-1f3fa9a3a9dc761f"></a>
### `charts.isfBarChart.series.isf`

**ID:** `SYMBOL-1f3fa9a3a9dc761f` · **Umístění:** `backend/routers/report_html.py:7759`

```python
b=> /* series.isf */
```

Vybere avg_isf v mmol/L/U pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-b0b64c2f647cfc4f"></a>
### `charts.isfBarChart.series.confidenceColor`

**ID:** `SYMBOL-b0b64c2f647cfc4f` · **Umístění:** `backend/routers/report_html.py:7759`

```python
b=> /* series.confidenceColor */
```

Převede předanou jistotu ISF na barvu sloupce.

**Vstupy, výsledek, účinky a meze:** Zconfidence vybírá high zeleně,medium oranžově,low šedě; neznámý klíč šedě. Neodvozuje jistotu z počtu korekcí ani z rozptylu a nepočítá nové ISF.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-99c2005128d00af4"></a>
### `charts.isfBarChart.tooltip.isf`

**ID:** `SYMBOL-99c2005128d00af4` · **Umístění:** `backend/routers/report_html.py:7759`

```python
ctx=> /* tooltip.isf */
```

Vypíše odhad ISF, rozsah a počet vzorků.

**Vstupy, výsledek, účinky a meze:** Zib[ctx.dataIndex] vrátí třířádkové pole textů: avg_isf v mmol/L/U, min/max a sample_count plusconfidence. Pole hodnot nijak nevaliduje, nezaokrouhluje a nerozhoduje použitelnost návrhu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-7d9bf2fcaea47524"></a>
### `charts.ewChart.initialize`

**ID:** `SYMBOL-7d9bf2fcaea47524` · **Umístění:** `backend/routers/report_html.py:7761`

```python
function () { /* inicializátor ewChart */ }
```

Inicializuje čas posledního jídla z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky neprázdné denní pole předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: ewChart. Sloupce desetinných hodin s pevnou osou 10–24. Známý cíl vytvoří čáru; null nemá čáru ani varovnou oranžovou pro překročení. Přesná rovnost cíli se neobarví jako překročení. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-7bd41a0a3efa8758"></a>
### `charts.ewChart.series.lastMealHour`

**ID:** `SYMBOL-7bd41a0a3efa8758` · **Umístění:** `backend/routers/report_html.py:7761`

```python
x=> /* series.lastMealHour */
```

Vybere last_meal_hour v desetinných hodinách pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-99455737406d8bcb"></a>
### `charts.ewChart.series.afterGoalColor`

**ID:** `SYMBOL-99455737406d8bcb` · **Umístění:** `backend/routers/report_html.py:7761`

```python
h=> /* series.afterGoalColor */
```

Zvýrazní hodinu posledního jídla nad známým cílem.

**Vstupy, výsledek, účinky a meze:** Přijímá h; oranžovou vrátí jen při cil!==null a h>cil, jinak neutrální. Přesná rovnost cíli a null cíl jsou neutrální. Nevytváří výchozí cíl a neupravuje stravovací profil.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-0265af205205f67b"></a>
### `charts.ewChart.labels.date`

**ID:** `SYMBOL-0265af205205f67b` · **Umístění:** `backend/routers/report_html.py:7761`

```python
x=> /* labels.date */
```

Vybere date beze zkrácení pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. 

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-2524d5936b7d540d"></a>
### `charts.ewChart.axis.hour`

**ID:** `SYMBOL-2524d5936b7d540d` · **Umístění:** `backend/routers/report_html.py:7761`

```python
v=> /* axis.hour */
```

Doplní jednotku k rysce osy grafu.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu v a vrací JavaScriptové v + ':00'. Číslo nepřevádí, nezaokrouhluje a nevaliduje. Výsledek je pouze text osy; u hodiny nevypočítává minuty.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-7ff1f9df98fb0704"></a>
### `charts.mealScatter.initialize`

**ID:** `SYMBOL-7ff1f9df98fb0704` · **Umístění:** `backend/routers/report_html.py:7763`

```python
function () { /* inicializátor mealScatter */ }
```

Inicializuje mapa jídel AUC a vrcholu z dat vložených serverem.

**Vstupy, výsledek, účinky a meze:** Okamžitě volaná funkce bez parametrů; uzavírá vlastní vložené pole a po splnění podmínky alespoň 3 jídla předá konfiguraci knihovně Chart. Cílové plátno navíc kontroluje a při jeho nepřítomnosti skončí. Cíl: mealScatter. Skupiny good/moderate/poor rozlišují AUC tvarem bodu, všechny stejnou barvou; nepřítomný icr_quality má šedou řadu. Radius odpovídá pravdivému bolusu s omezením 5–15. Čáry AUC200/500 jsou prezentační hranice, nikoli výpočet dávky. Tooltip vyhledává původní položku podle skupiny a indexu. Výsledkem je vedlejší vytvoření grafu/DOM, nikoli návrat měření. Nemá síťové volání, zápis účtu ani vlastní záchyt chyb knihovny či vadného vnitřního typu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-ee5f148c66f1bf4b"></a>
### `charts.mealScatter.groups.good.points.filter`

**ID:** `SYMBOL-ee5f148c66f1bf4b` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.good.points.filter */
```

Vybere jídla datové skupiny good pro souřadnice.

**Vstupy, výsledek, účinky a meze:** Filter přijímá m a vrací přesnou rovnost m.icr_quality s řetězcem good. Zachová pořadí, nepřepočítává AUC ani zdravotní kvalitu. Oddělený filtr pro poloměry musí zůstat souhlasný sřadou souřadnic.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-8d48d4e1b4465d1a"></a>
### `charts.mealScatter.groups.good.points.map`

**ID:** `SYMBOL-8d48d4e1b4465d1a` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.good.points.map */
```

Převede vybrané jídlo na bod AUC a vrcholu.

**Vstupy, výsledek, účinky a meze:** Z m vrátí{x:auc_value,y:peak_value||0}. Výslovná neznámá/nepravdivá peak hodnota se tak pro kreslení nahradí 0; nejde o skutečně změřený nulový vrchol. X má AUC jednotku producenta, y mmol/L. Filtr skupiny a radius jsou samostatné callbacky.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-862889299fdecf66"></a>
### `charts.mealScatter.groups.good.radius.filter`

**ID:** `SYMBOL-862889299fdecf66` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.good.radius.filter */
```

Vybere jídla datové skupiny good pro velikost bodů.

**Vstupy, výsledek, účinky a meze:** Filter přijímá m a vrací přesnou rovnost m.icr_quality s řetězcem good. Zachová pořadí, nepřepočítává AUC ani zdravotní kvalitu. Oddělený filtr pro poloměry musí zůstat souhlasný sřadou souřadnic.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-98c6b43488b0bf6a"></a>
### `charts.mealScatter.groups.good.radius.map`

**ID:** `SYMBOL-98c6b43488b0bf6a` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.good.radius.map */
```

Určí velikost bodu podle předaného bolusu.

**Vstupy, výsledek, účinky a meze:** Pravdivé bolus_u dává min(15,max(5,bolus_u*2)), jinak 8. Nula má tedy náhradní 8, nikoli 5; záporné pravdivé číslo se omezí na 5. Poloměr neudává doporučenou dávku a vstup dále nevaliduje.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-ba77b28f73f93964"></a>
### `charts.mealScatter.groups.moderate.points.filter`

**ID:** `SYMBOL-ba77b28f73f93964` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.moderate.points.filter */
```

Vybere jídla datové skupiny moderate pro souřadnice.

**Vstupy, výsledek, účinky a meze:** Filter přijímá m a vrací přesnou rovnost m.icr_quality s řetězcem moderate. Zachová pořadí, nepřepočítává AUC ani zdravotní kvalitu. Oddělený filtr pro poloměry musí zůstat souhlasný sřadou souřadnic.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-dc2a1360968233f9"></a>
### `charts.mealScatter.groups.moderate.points.map`

**ID:** `SYMBOL-dc2a1360968233f9` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.moderate.points.map */
```

Převede vybrané jídlo na bod AUC a vrcholu.

**Vstupy, výsledek, účinky a meze:** Z m vrátí{x:auc_value,y:peak_value||0}. Výslovná neznámá/nepravdivá peak hodnota se tak pro kreslení nahradí 0; nejde o skutečně změřený nulový vrchol. X má AUC jednotku producenta, y mmol/L. Filtr skupiny a radius jsou samostatné callbacky.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-786d0d304f543b51"></a>
### `charts.mealScatter.groups.moderate.radius.filter`

**ID:** `SYMBOL-786d0d304f543b51` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.moderate.radius.filter */
```

Vybere jídla datové skupiny moderate pro velikost bodů.

**Vstupy, výsledek, účinky a meze:** Filter přijímá m a vrací přesnou rovnost m.icr_quality s řetězcem moderate. Zachová pořadí, nepřepočítává AUC ani zdravotní kvalitu. Oddělený filtr pro poloměry musí zůstat souhlasný sřadou souřadnic.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-6cd6195743a54249"></a>
### `charts.mealScatter.groups.moderate.radius.map`

**ID:** `SYMBOL-6cd6195743a54249` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.moderate.radius.map */
```

Určí velikost bodu podle předaného bolusu.

**Vstupy, výsledek, účinky a meze:** Pravdivé bolus_u dává min(15,max(5,bolus_u*2)), jinak 8. Nula má tedy náhradní 8, nikoli 5; záporné pravdivé číslo se omezí na 5. Poloměr neudává doporučenou dávku a vstup dále nevaliduje.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-a54d75851e82bad9"></a>
### `charts.mealScatter.groups.poor.points.filter`

**ID:** `SYMBOL-a54d75851e82bad9` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.poor.points.filter */
```

Vybere jídla datové skupiny poor pro souřadnice.

**Vstupy, výsledek, účinky a meze:** Filter přijímá m a vrací přesnou rovnost m.icr_quality s řetězcem poor. Zachová pořadí, nepřepočítává AUC ani zdravotní kvalitu. Oddělený filtr pro poloměry musí zůstat souhlasný sřadou souřadnic.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-c2b2fb5149d6d8f3"></a>
### `charts.mealScatter.groups.poor.points.map`

**ID:** `SYMBOL-c2b2fb5149d6d8f3` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.poor.points.map */
```

Převede vybrané jídlo na bod AUC a vrcholu.

**Vstupy, výsledek, účinky a meze:** Z m vrátí{x:auc_value,y:peak_value||0}. Výslovná neznámá/nepravdivá peak hodnota se tak pro kreslení nahradí 0; nejde o skutečně změřený nulový vrchol. X má AUC jednotku producenta, y mmol/L. Filtr skupiny a radius jsou samostatné callbacky.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-2c9c6112b4b6a49d"></a>
### `charts.mealScatter.groups.poor.radius.filter`

**ID:** `SYMBOL-2c9c6112b4b6a49d` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.poor.radius.filter */
```

Vybere jídla datové skupiny poor pro velikost bodů.

**Vstupy, výsledek, účinky a meze:** Filter přijímá m a vrací přesnou rovnost m.icr_quality s řetězcem poor. Zachová pořadí, nepřepočítává AUC ani zdravotní kvalitu. Oddělený filtr pro poloměry musí zůstat souhlasný sřadou souřadnic.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-5b86af6df8109c60"></a>
### `charts.mealScatter.groups.poor.radius.map`

**ID:** `SYMBOL-5b86af6df8109c60` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.poor.radius.map */
```

Určí velikost bodu podle předaného bolusu.

**Vstupy, výsledek, účinky a meze:** Pravdivé bolus_u dává min(15,max(5,bolus_u*2)), jinak 8. Nula má tedy náhradní 8, nikoli 5; záporné pravdivé číslo se omezí na 5. Poloměr neudává doporučenou dávku a vstup dále nevaliduje.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-0cf48837a25987b7"></a>
### `charts.mealScatter.groups.noBolus.points.filter`

**ID:** `SYMBOL-0cf48837a25987b7` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.noBolus.points.filter */
```

Vybere jídla bez pravdivé klasifikace pro šedou řadu.

**Vstupy, výsledek, účinky a meze:** Vrací !m.icr_quality, takže projde nepřítomnost,null,prázdný řetězec i jiné nepravdivé hodnoty. Nerozhoduje přímo podle existence bolusu; neznámý pravdivý klasifikační řetězec neprojde žádnou známou skupinou.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-cb8175faf3b66412"></a>
### `charts.mealScatter.groups.noBolus.points.map`

**ID:** `SYMBOL-cb8175faf3b66412` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* groups.noBolus.points.map */
```

Převede vybrané jídlo na bod AUC a vrcholu.

**Vstupy, výsledek, účinky a meze:** Z m vrátí{x:auc_value,y:peak_value||0}. Výslovná neznámá/nepravdivá peak hodnota se tak pro kreslení nahradí 0; nejde o skutečně změřený nulový vrchol. X má AUC jednotku producenta, y mmol/L. Filtr skupiny a radius jsou samostatné callbacky.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-96750dab294cac3b"></a>
### `charts.mealScatter.unused.mealNames`

**ID:** `SYMBOL-96750dab294cac3b` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* unused.mealNames */
```

Vybere meal_name do pomocného pole nn pro odpovídající řadu nebo popisek grafu.

**Vstupy, výsledek, účinky a meze:** Callback map přijímá jednu připravenou položku a vrací uvedenou hodnotu; pole projde v původním pořadí. Nemění vstupní záznam, nefiltruje chybějící měření a nepočítá novou statistiku. Pole nn u mapy jídel se dál nepoužívá.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-5dd0ae34bbf5c0a7"></a>
### `charts.mealScatter.groups.nonempty`

**ID:** `SYMBOL-5dd0ae34bbf5c0a7` · **Umístění:** `backend/routers/report_html.py:7763`

```python
d=> /* groups.nonempty */
```

Odstraní z konfigurace mapy jídel prázdné řady.

**Vstupy, výsledek, účinky a meze:** Filter vrací d.data.length>0. Nepřidává ztracená jídla do jiné skupiny a nepřepočítává jejich index; jen omezí legendu a předané datasety na neprázdné.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-9075a9776907c84e"></a>
### `charts.mealScatter.tooltip.meal`

**ID:** `SYMBOL-9075a9776907c84e` · **Umístění:** `backend/routers/report_html.py:7763`

```python
ctx=> /* tooltip.meal */
```

Dohledá a vypíše původní jídlo pro bod mapy.

**Vstupy, výsledek, účinky a meze:** Použije dataset.label a dataIndex, zopakuje filtr ma a vezme odpovídající položku. Bez ní vrátí jen souřadnice AUC/Peak. Jinak vrátí pole jméno,AUC,vrchol,pravdivý bolus nebo Bez bolusu a pravdivé effective_icr. Nulový bolus je textově bez bolusu, nulové effective_icr prázdný text. Vnitřní kód tento poslední řádek stále jmenuje ICR, zatímco tabulky jej popisují jako MIDI; nepřevádí jej na g/U. Parserové 0 u štítků skupin zastupují Pythonové názvy pásma.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-6a0e28c99868dba3"></a>
### `charts.mealScatter.tooltip.meal.groupFilter`

**ID:** `SYMBOL-6a0e28c99868dba3` · **Umístění:** `backend/routers/report_html.py:7763`

```python
m=> /* tooltip.meal.groupFilter */
```

Vybere stejnou skupinu původních jídel pro tooltip mapy.

**Vstupy, výsledek, účinky a meze:** S uzavřeným q porovná štítek datasetu sPythonovými názvy AUC pásma a přesnou icr_quality good/moderate/poor, případně Bez dat bolusu s!icr_quality. Vrací booleovský predikát. Místní qm se spočte, ale není použit. Neznámá pravdivá klasifikace nemá fallback skupinu.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

<a id="symbol-b446072785e8435f"></a>
### `events.stacking.toggleExtraRows`

**ID:** `SYMBOL-b446072785e8435f` · **Umístění:** `backend/routers/report_html.py:9695`

```python
onclick(event) /* this = tlačítko; událost se nepoužívá */
```

Rozbalí nebo skryje další předané stacking příhody přímo v reportu.

**Vstupy, výsledek, účinky a meze:** Inline událost používá this jako tlačítko a vyhledá stacking-extra. Display===none změní na table-row-group a text na ▲ Skrýt; jakýkoli jiný stav včetně prázdného display změní na none a obnoví text s předaným počtem dalších příhod. Událost ani návratovou hodnotu nepoužívá. Nemá ochranu chybějícího prvku, načítání ze serveru ani doplnění položek oříznutých producentem. Původní výraz byl vykonán se syntetickým počtem 7 a minimálním DOM nosičem; není to nové prohlížečové ověření.

**Souvislosti:** [Vložení, osy, dostupnost a omezení](../../technika/report-grafy-javascript.md), [kompozice](../../technika/report-skladani.md), [serverové SVG](../../technika/report-grafy.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).

