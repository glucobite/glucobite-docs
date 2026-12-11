# Reference proměnlivosti glykémie a sestavení bloků

[Reference](../README.md) · [Modulový kontext](../../technika/report-numerika-a-bloky.md) · [Semafory](../../medicina/report-semafory.md)

Čtrnáct jednotlivých definic: MODD, CONGA, pomocníci hodin a běhů, dva blokoví producenti a jejich callbacky. Závislosti dřívějšího semaforu nejsou znovu započítané jako nové karty. Výklad zahrnuje pozdější věkový krok hlavního builderu, který přehodnotí seniora.

## Modul `backend/routers/export_report.py`

<a id="symbol-844742feb4ed7f20"></a>
### `calculate_modd`

**ID:** `SYMBOL-844742feb4ed7f20` · **Umístění:** `backend/routers/export_report.py:1150`

```python
calculate_modd(readings: list) -> float
```

Vyjádří průměr absolutních rozdílů glykémie mezi dvojicemi měření vzdálenými přibližně 24 hodin. Hlavní datový builder jej volá přes CPU službu při více než 10 hodnotách.

**Vstupy, výsledek, účinky a meze:** Vstupní řádky s timestamp/value musí být vzestupně seřazené a časově srovnatelné; jednotka hodnoty je mmol/L. Pro každý bod hledá mezi předchozími poslední čas v intervalu 24h±7,5min, s oběma kraji včetně. Nevybírá vždy bod nejbližší přesným 24 h. Průměr |rozdílů| vrátí na dvě desetinná místa, bez jediného páru 0,0; nevrací počet párů. Stejná nula může znamenat platnou shodu i nedostatek podkladu. Nemění vstup ani nevyrovnává místní hodiny přes DST. Chyby chybějících/nesrovnatelných hodnot a neplatný sdílený řád se neodchytávají.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-f9e175a9c63b985e"></a>
### `_calc_conga`

**ID:** `SYMBOL-f9e175a9c63b985e` · **Umístění:** `backend/routers/export_report.py:1192`

```python
_calc_conga(cgm_rows: list, n_hours: int, ts_list: list | None=None) -> dict
```

Spočítá reportovou CONGA pro zadaný hodinový horizont jako výběrovou směrodatnou odchylku rozdílů časově spárovaných měření. Hlavní builder používá 1, 2 a 4 hodiny.

**Vstupy, výsledek, účinky a meze:** Pro každý bod vybere poslední předchozí bod v okně n_hours×60±7,5min, včetně krajů; vstup musí být vzestupný. Při alespoň 10 párech vrací conga_value na tři místa v mmol/L, jinak None; n_pairs vrací vždy. Volitelný ts_list je výkonnostní nosič přesně stejných časů a indexů jako cgm_rows, nekontroluje se jeho délka/shoda. Používá SD s dělením n−1, nikoli populační SD. Prázdný podklad není nula. Horizont se zde nevaliduje, neprovádí se časové vážení ani převod pásma. Nesouměřitelné časy či chybný společný seznam mohou vyhodit.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-976e1cd791fe3ab2"></a>
### `_block_index_for_hour`

**ID:** `SYMBOL-976e1cd791fe3ab2` · **Umístění:** `backend/routers/export_report.py:1260`

```python
_block_index_for_hour(hour: int, blocks: list)
```

Najde první časový blok obsahující předanou místní hodinu; používá jej počítání začátků epizod.

**Vstupy, výsledek, účinky a meze:** Vstup hour a seznam slovníků start/end/night; vrací index, mimo bloky None. Běžný blok je start≤hour<end. Při night=True použije hour≥start OR hour<end pro podporu staršího okna přes půlnoc. Neověřuje0–23ani překryvy bloků; pořadí seznamu rozhoduje. Dnešní pětice bloků přes půlnoc nepřechází. Neprovádí převod UTC→místní čas, ten musí udělat producent hodin.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-ac5fd5f0e1739a2d"></a>
### `_episode_counts_by_block`

**ID:** `SYMBOL-ac5fd5f0e1739a2d` · **Umístění:** `backend/routers/export_report.py:1272`

```python
_episode_counts_by_block(start_hours: list, blocks: list) -> list
```

Spočítá události podle místní hodiny jejich začátku a předá počty přehledu hypo/TAR bloků.

**Vstupy, výsledek, účinky a meze:** Vytvoří seznam nul délky blocks, pro každou hodinu zavolá _block_index_for_hour a odpovídající počet zvýší. Hodinu mimo bloky vynechá, opakované hodiny představují více událostí. Výsledek nemá jednotku času ani procent; jedna dlouhá epizoda se nerozdělí do několika bloků. Vlastní validace počtu dnů, trvání epizody a kvality vstupů zde není.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-6c5f69b2d426a34e"></a>
### `_run_start_hours`

**ID:** `SYMBOL-6c5f69b2d426a34e` · **Umístění:** `backend/routers/export_report.py:1282`

```python
_run_start_hours(rows_sorted: list, predicate, *, min_dur_min: float, gap_max_min: float | None=None) -> list
```

Podpůrná kompatibilní funkce najde místní hodiny začátků souvislých řad splňujících libovolnou číselnou podmínku. Současný report pro ni nemá doložené aktivní volání.

**Vstupy, výsledek, účinky a meze:** Přebírá seřazené řádky, predicate(value), minimum délky v minutách a volitelnou maximální mezeru. Běh uzavře první nevyhovující bod, konec dat nebo mezera mezi vyhovujícími body přísně nad gap_max_min, výchozí 25. Zařadí pouze běh s rozdílem poslední−první čas alespoň min_dur_min. Není to současná definice epizod cgm_epizody: nepožaduje návrat 15min, nepoužívá statistické váhy a má jiný práh mezery. Při přímém minimu 0 může přijmout jediný bod. Nic netřídí, chybné časy/predikát se šíří.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-0d6014253e8833f7"></a>
### `_run_start_hours._close`

**ID:** `SYMBOL-0d6014253e8833f7` · **Umístění:** `backend/routers/export_report.py:1295`

```python
_close()
```

Vnitřní uzávěrka kompatibilního běhu přidá hodinu začátku, jestliže dosažená délka splňuje minimum. Volá ji _run_start_hours při mezeře, normálním bodu a po dokončení řady.

**Vstupy, výsledek, účinky a meze:** Čte zachycené start,last,min_dur_min a zapisuje do out; sama stav start/last neresetuje. Při start=None nic nepřidá. Délku bere jako rozdíl časů v minutách a hranici zahrnuje; převod začátku to_local provede až při přidání hodiny. Není samostatným veřejným detektorem a nevrací epizodový objekt.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-a5507ad675fdd408"></a>
### `_calc_hypo_risk_blocks`

**ID:** `SYMBOL-a5507ad675fdd408` · **Umístění:** `backend/routers/export_report.py:1445`

```python
_calc_hypo_risk_blocks(cgm_rows: list, days: int, *, senior: bool=False) -> list
```

Sestaví pět blokových záznamů TBR, počtů epizod, dostupnosti a semaforu. Spojuje již popsané časové váhy a společné prahy s polem advanced.hypo_risk_blocks.

**Vstupy, výsledek, účinky a meze:** Přebírá vybranou CGM řadu, nominální počet dnů a senior=False. Váhy/pokrytí získá z _bloky_vazene_b207; epizodovému adaptéru předá časy seřazené řádky a začátky přiřadí do bloků. Procenta pod 3,9 a pod 3,0 včetně podmnožiny jsou ze součtu vah, ne počtu bodů. Barva pochází z hypo_semafor_b207, počty událostí ji neovlivní. Výstup nese label,hours,tbr_pct,tbr2_pct,hypo_count,risk,porusene,duvod_nodata,pokryti_pct,senior,n. První volání builderu ponechá senior=False; po získání věkové skupiny builder při senior znovu vyhodnotí semafor ze stejných procent a nastaví příznak True. Je třeba sledovat oba kroky. Chyby závislostí se šíří. Zdejší izolovaný běh měl skutečné váhy/semafor, události výslovně jako RAM nosič, nikoli skutečný epizodový výpočet.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-f1762ba40210cdcf"></a>
### `_calc_hypo_risk_blocks.lambda#1`

**ID:** `SYMBOL-f1762ba40210cdcf` · **Umístění:** `backend/routers/export_report.py:1465`

```python
lambda r
```

Řadicí callback připraví pořadí časů pro hypo epizodový adaptér uvnitř _calc_hypo_risk_blocks.

**Vstupy, výsledek, účinky a meze:** Vrací r.timestamp; sorted podle něj vytvoří nový seznam. Nevylučuje chybný čas, duplicity, kvalitu ani hodnotu a původní řadu nemění. Slouží jen k řazení epizodové větve; váhy se předtím odvozují samostatně nad původní řadou.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-a0811ad6954ca5ba"></a>
### `_calc_hypo_risk_blocks.lambda#2`

**ID:** `SYMBOL-a0811ad6954ca5ba` · **Umístění:** `backend/routers/export_report.py:1470`

```python
lambda v
```

Podmínka prvního TBR podílu vybere hodnoty přísně pod 3,9 mmol/L pro _pct_vahy.

**Vstupy, výsledek, účinky a meze:** Vrací v<3.9. Rovnost nepatří pod mez. O počtu minut rozhodují přiřazené váhy a společný jmenovatel, callback sám nepočítá procenta ani epizody. None či nevhodný typ nejsou zde opravované.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-3e0b609bb4d644ff"></a>
### `_calc_hypo_risk_blocks.lambda#3`

**ID:** `SYMBOL-3e0b609bb4d644ff` · **Umístění:** `backend/routers/export_report.py:1471`

```python
lambda v
```

Podmínka podílu hlubších nízkých hodnot vybere hodnoty přísně pod 3,0 mmol/L pro _pct_vahy.

**Vstupy, výsledek, účinky a meze:** Vrací v<3.0. Hodnota přesně 3,0 neprojde, ale může patřit pod 3,9. Jde o procento času, nikoli počet samostatných L2 událostí. Vyhodnocení epizodové úrovně i semaforu leží mimo callback.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-251f14f78718f27e"></a>
### `_calc_tar_risk_blocks`

**ID:** `SYMBOL-251f14f78718f27e` · **Umístění:** `backend/routers/export_report.py:1491`

```python
_calc_tar_risk_blocks(cgm_rows: list, tir_high: float=10.0, days=None) -> list
```

Sestaví pět blokových záznamů osobního i standardního TAR, počtu hyper epizod, dostupnosti a semaforu. Hlavní builder jej používá vedle hypo přehledu.

**Vstupy, výsledek, účinky a meze:** Přebírá cgm_rows, osobní tir_high výchozí 10,0 a days=None. Stejné váhy/bloky doplní osobním >tir_high, standardním >10,0 a >13,9. hyper_semafor_b207 používá jen poslední dvě procenta; osobní TAR zůstává údaj bez vlivu na tuto barvu. Počty z _detect_tar_episodes rozdělí podle začátku; ani ty nerozhodují o barvě. Vrací label,hours,tar1_pct,tar2_pct,tar_std_pct,tar_episode_count,risk,porusene,duvod_nodata,pokryti_pct,tir_high,n. Bez days přechází semafor na kompatibilní početní bránu, hlavní build days předává. Zde události byly explicitní RAM nosič, jejich adapter ještě samostatně čeká na výklad.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-553341659f08846e"></a>
### `_calc_tar_risk_blocks.lambda#1`

**ID:** `SYMBOL-553341659f08846e` · **Umístění:** `backend/routers/export_report.py:1509`

```python
lambda v
```

Podmínka osobního TAR vybere hodnotu nad horní mezí předanou pro tento report. Používá ji _pct_vahy uvnitř TAR bloků.

**Vstupy, výsledek, účinky a meze:** Vrací v>tir_high a zachytí lokální parametr. Rovnost osobní mezi neprojde. Jednotka glykémie je mmol/L; callback neověřuje rozsah ani pořadí osobních cílů a neovládá standardní semafor.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-c28f8c7ccd47d540"></a>
### `_calc_tar_risk_blocks.lambda#2`

**ID:** `SYMBOL-c28f8c7ccd47d540` · **Umístění:** `backend/routers/export_report.py:1510`

```python
lambda v
```

Podmínka horního TAR podílu vybere hodnoty přísně nad 13,9 mmol/L pro časové vážení.

**Vstupy, výsledek, účinky a meze:** Vrací v>13.9, přesná rovnost neprojde. Podíl je podmnožinou standardního TAR nad 10,0, nesčítá se s ním jako samostatný díl. Epizody a jejich minimální trvání se v tomto callbacku nevyhodnocují.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

<a id="symbol-62da7e16a6bbd030"></a>
### `_calc_tar_risk_blocks.lambda#3`

**ID:** `SYMBOL-62da7e16a6bbd030` · **Umístění:** `backend/routers/export_report.py:1511`

```python
lambda v
```

Podmínka standardního TAR vybere hodnoty přísně nad 10,0 mmol/L, které skutečně vstupují do hyper semaforu.

**Vstupy, výsledek, účinky a meze:** Vrací v>10.0 bez ohledu na tir_high pacienta. Je tak možný osobní TAR 100 % se standardním 0 % i obráceně; jde o jiné hranice. Nevyhodnocuje přímo 25% mez semaforu: procento nejprve vznikne ze skutečných vah a až pak se předá společnému evaluatoru.

**Souvislosti:** [Proměnlivost a bloky](../../technika/report-numerika-a-bloky.md), [společné vzorce](../../medicina/statistiky.md), [semaforová tabulka](../../medicina/report-semafory.md), [výběr dat](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).

