# Semafory a mapy reportu — reference

[Reference](../README.md) · [Výklad semaforů](../../medicina/report-semafory.md)

20 definic:12 vnořených funkcí reportu a8 funkcí exportu. 100 izolovaných kontrol původních těl, původních časových vah a přesné legendy. Celý renderer, SQL ani detekce epizod nebyly spuštěny.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.


**Platnost popsaných částí export_report:** celý rozdíl zdroje porovnán 23. října. Přidán již dříve ověřený helper veřejné adresy a jeho jediné volání při sestavení odkazu; zbytek AST shodný. Aktuální otisk má všech 15 dosavadních karet. Soubor obsahuje 264 definic, z nichž 249 stále čeká na vlastní významový výklad. Toto není dokončení celé datové vrstvy reportu. [Rozsah kontroly](../../vyvoj/overeni-dokumentace.md#overeni-export-report-adresa-20261023).

## Modul `backend/routers/report_html.py`

<a id="symbol-7aa22449e349c02c"></a>
### `_build_html._blk_below`

**ID:** `SYMBOL-7aa22449e349c02c` · **Umístění:** `backend/routers/report_html.py:3712`

```python
_blk_below(_s: dict, _tir: float, _tar: float, _n) -> float
```

Vrátí podíl pod osobním rozmezím pro přehled TIR, přednostně ze samostatného údaje.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou slovník statistik, osobní TIR a TAR v procentech a počet čtení. Známé below_target_percent vrátí jako float i při nulovém počtu. Jinak při n>0 doplní round(max(0,100−(TIR or0)−(TAR or0)),1), bez čtení nulu. Nejde automaticky o TBR pod 3,9. Nulové dolní omezení chrání před záporným doplňkem, horní 100 se samostatně neomezuje. Chybný číselný typ může vyvolat výjimku. Volající skládá osobní přehled dne/noci; žádný I/O.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-bc3d62e6c3faa4c1"></a>
### `_build_html._blk_tar_std`

**ID:** `SYMBOL-bc3d62e6c3faa4c1` · **Umístění:** `backend/routers/report_html.py:6912`

```python
_blk_tar_std(_blk: dict)
```

Najde standardní podíl nad 10,0 mmol/L, aby se nehodnotil neporovnatelný osobní TAR.

**Vstupy, výsledek, účinky a meze:** Známé tar_std_pct převede na float a vrátí. Jinak float(tir_high or10) musí být od STD_TIR_HIGH vzdálené přísně méně než 0,05; pak vrátí float(tar1_pct or0). Při jiné horní mezi None. Chybějící/None/nulová horní mez tak v kompatibilní větvi znamená 10,0, chybějící osobní podíl nulu. To je fallback kontrakt, nikoli dodatečné měření. Používají normalizátor, text TAR a tabulka; chybné řetězce mohou selhat.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-713cb6aaab4009fb"></a>
### `_build_html._b207_hypo_norm`

**ID:** `SYMBOL-713cb6aaab4009fb` · **Umístění:** `backend/routers/report_html.py:6923`

```python
_b207_hypo_norm(_b: dict) -> dict
```

Přehodnotí starší hypoglykemický blok společnými pravidly semaforu.

**Vstupy, výsledek, účinky a meze:** Pokud existuje klíč porusene nebo není dostupný importovaný evaluator, vrátí stejný objekt beze změny. Jinak předá tbr_pct,tbr2_pct,pokryti_pct,n a bool(senior) skutečnému hypo_semafor_b207 a vrátí nový slovník se zachováním původních polí a přepsáním rozhodovacích polí. Přítomnost klíče, nikoli správnost jeho obsahu, označuje moderní kontrakt. Volající list comprehension předem vybere slovníky z _hrb. Nemutuje původní slovník, nedopočítává měření ani epizody.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-8c0b094b34c9ac9e"></a>
### `_build_html._b207_hyper_norm`

**ID:** `SYMBOL-8c0b094b34c9ac9e` · **Umístění:** `backend/routers/report_html.py:6930`

```python
_b207_hyper_norm(_b: dict) -> dict
```

Přehodnotí starší hyperglykemický blok podle standardních mezí.

**Vstupy, výsledek, účinky a meze:** Stejná identitní větev při klíči porusene nebo chybějícím evaluatoru jako u hypo. Jinak standardní TAR získá přes _blk_tar_std a spolu s tar2_pct,pokryti_pct,n předá hyper_semafor_b207. Nový slovník přepíše risk,porusene,duvod_nodata. Při osobní horní mezi 8 a chybějícím standardním podílu nemusí být zelená doložitelná; známé jiné porušení přesto může být červené. Volající normalizuje _trb. Žádné SQL ani změna nastavení.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-8ed9ff4315904be9"></a>
### `_build_html._b207_cast`

**ID:** `SYMBOL-8ed9ff4315904be9` · **Umístění:** `backend/routers/report_html.py:6942`

```python
_b207_cast(_m: str, _h, _cil, _senior: bool=False) -> str
```

Sestaví jednu položku porušeného procentního cíle.

**Vstupy, výsledek, účinky a meze:** Přijímá klíč metriky, podíl v procentech, cíl v procentech a příznak senior. Název čte z uzavřené _B207_NAZEV; hodnota má jedno desetinné místo přes `_cislo_cz_d73` (v českém reportu s čárkou, v anglické technické větvi s tečkou), cíl obecný formát `g` bez převodu oddělovače. HTML nerovnost cíle je přísné méně než. Dodatek 65+ se přidává pouze pro pod_3_9 při senior=True. Neznámý klíč KeyError, nečíselné hodnoty převodní chyba. Volají oba texty bloků; nejde o samostatný výpočet nebo klinickou klasifikaci.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-508154e880044b87"></a>
### `_build_html._b207_div`

**ID:** `SYMBOL-508154e880044b87` · **Umístění:** `backend/routers/report_html.py:6947`

```python
_b207_div(_barva: str, _obsah: str) -> str
```

Zabalí interní obsah semaforu do barevného HTML boxu.

**Vstupy, výsledek, účinky a meze:** Podporuje pouze red a green. Červená používá pozadí#FFEBEE,levýokraj#C62828,text#B71C1C; zelená#E8F5E9/#28a745/#1B5E20. Jiný klíč vyvolá KeyError. Obsah připojí bez escapování, proto očekává interní připravené HTML. Nevyhodnocuje hodnoty a nemá vedlejší účinky mimo vytvoření řetězce. Používají _hrb_rec_text a _trb_rec_text.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-1197f14f15c9ce97"></a>
### `_build_html._hrb_rec_text`

**ID:** `SYMBOL-1197f14f15c9ce97` · **Umístění:** `backend/routers/report_html.py:6975`

```python
_hrb_rec_text(blk: dict) -> str
```

Vytvoří čitelný výsledek hypoglykemického bloku včetně dostupnosti.

**Vstupy, výsledek, účinky a meze:** Pro risk mimo low/high deleguje _blk_nodata_html s označenímTBR. Low vytvoří zelený box s podíly pod 3,9/pod 3,0; chybějící hodnoty v této prezentační větvi nahrazuje nulou a spoléhá na předchozí normalizaci. High vypíše porusene přes _b207_cast, obecnou větu k diskusi a jen pro labelRano při _ew_has_data a známém _ew_avg_first přidá předaný čas prvního jídla. Neodvozuje dávku ani příčinu. Label a interní texty se neescapují; nekonzistentní moderní payload je mimo záruku helperu.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-a7292d4911c1d93c"></a>
### `_build_html._po_snidani_veta`

**ID:** `SYMBOL-a7292d4911c1d93c` · **Umístění:** `backend/routers/report_html.py:7006`

```python
_po_snidani_veta() -> str
```

Popíše již vypočtený medián vrcholu po snídani a počet dní.

**Vstupy, výsledek, účinky a meze:** Bez parametrů čte adv.po_snidani. Int(dni or0) musí být alespoň 1 a median_vrchol int/float; jinak prázdno. Přísně nad 10,0 vybírá výraz bývá vysoko a citaciL4-01 s lokalizovanou mezí. Vrchol tiskne s jedním desetinným místem, případný číselný median_min převádí int, tedy usekne zlomek. Samotný helper nemá minimum více dní, nepočítá mediány, nekontroluje kvalitu upstream výběru. Bool je podle Pythonu číselný typ; neplatné dni mohou selhat. Používá ranní červený TAR box.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-3a5e4f78e5bb4fbc"></a>
### `_build_html._trb_rec_text`

**ID:** `SYMBOL-3a5e4f78e5bb4fbc` · **Umístění:** `backend/routers/report_html.py:7026`

```python
_trb_rec_text(blk: dict) -> str
```

Vytvoří slovní výsledek hyperglykemického bloku se standardními mezemi.

**Vstupy, výsledek, účinky a meze:** Risk mimo low/high deleguje _blk_nodata_html s TAR. Standardní podíl získává _blk_tar_std. Low vypíše zeleně standardní TAR a TAR2, v této větvi chybějící hodnoty převádí na 0 a důvěřuje normalizaci. High vypíše porušené podmínky a obecnou větu k probrání; pro Rano připojí _po_snidani_veta. Neurčuje konkrétní léčbu. Volají sekce TAR bloků, sdílené formátování cíle zachovává stejnou tabulku jako barva.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-08576da1e457fbc5"></a>
### `_build_html._b207_nd_sub`

**ID:** `SYMBOL-08576da1e457fbc5` · **Umístění:** `backend/routers/report_html.py:10607`

```python
_b207_nd_sub(_b: dict) -> str
```

Doplní stručný údaj o množství dat pod nehodnotitelnou kartou.

**Vstupy, výsledek, účinky a meze:** Přijímá slovník bloku. Pouze duvod_nodata=pokryti a známé pokryti_pct vypíše jako celé procento času se senzorem. Jinak vrátí n nebo 0 s popiskem CGM čtení; také při chybi_udaj s n100 může text uvádět 100 čtení. Sám nezobrazuje úplné vysvětlení chybějící metriky ani nepřepočítává stav. Volají stručné hypo a hyper karty. Formát celého procenta je až prezentační krok.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-fc8ce7ec021edfbf"></a>
### `_build_html._block_tbr_tar_224`

**ID:** `SYMBOL-fc8ce7ec021edfbf` · **Umístění:** `backend/routers/report_html.py:11127`

```python
_block_tbr_tar_224(weekday: int, hours: list) -> tuple
```

Sloučí hodinové buňky stejného dne týdne do početního TBR a TAR malé mapy.

**Vstupy, výsledek, účinky a meze:** Přijímá weekday 0–6 a seznam hodin, čte zachycené hm_grid. U odpovídajících buněk s count>0 sečte count,hypo_count a tar_count; chybějící dílčí počty nahradí nulou. Bez bodů vrátí(None,None,0), jinak dva podíly v procentech round1 a celkový počet. Neváží minutami, neshromažďuje různé dny a nededuplikuje. Skupina22/23/0/1 patří vždy stejnému weekday, nikoli posunuté noci. Volá smyčka malé mapy 7×6; bez I/O.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-56a5e15d10037034"></a>
### `_build_html._cell_color_tbr_224`

**ID:** `SYMBOL-56a5e15d10037034` · **Umístění:** `backend/routers/report_html.py:11150`

```python
_cell_color_tbr_224(tbr_pct, tar_pct, total_cnt)
```

Určí barvu buňky malé mapy podle TBR, případného standardního TAR a počtu.

**Vstupy, výsledek, účinky a meze:** TBRNone nebo počet<3 znamená šedou#E0E0E0. Pak původní sdílený predikát pod 3,9 při _tbr1_senior vybírá červenou#EF5350; potom heatmapa_rizika_zluta_d73 z TAR a _hm_tir_high vybírá žlutou#FFD54F. Zbytek zelená#66BB6A. NeposuzujeTBR2 ani 70%pokrytí. Odlišná horní mez vypíná žlutou, ale skutečná legenda nadále říká V cíli: FIND612 reprodukuje zelenou při 100 %měření14 mmol/L nad mezí 8 i10. Nejde o klinický incident; volá smyčka malé mapy.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

## Modul `backend/routers/export_report.py`

<a id="symbol-a68a30f7e7404c10"></a>
### `_bloky_dne_semaforu`

**ID:** `SYMBOL-a68a30f7e7404c10` · **Umístění:** `backend/routers/export_report.py:1314`

```python
_bloky_dne_semaforu() -> list
```

Převede společnou tabulku denních oken na kontrakt bloků reportu.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí nový seznam slovníků key,label,hours,start,end,night z denni_okna.BLOKY_DNE. Hours má dvě dvouciferné hodiny s pomlčkou; end 24 je výlučný konec dne. Night je od>do, ve všech pěti současných blocích False. Nepočítá časové pásmo ani váhy. Používají _bloky_vazene_b207 a další souhrny; společná tabulka odlišuje noc00–06 od pozdního večera 22–24.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-aa51dbab9fe302c4"></a>
### `vekova_skupina`

**ID:** `SYMBOL-aa51dbab9fe302c4` · **Umístění:** `backend/routers/export_report.py:1352`

```python
vekova_skupina(vek) -> str
```

Zařadí dodaný věk do reportové věkové skupiny.

**Vstupy, výsledek, účinky a meze:** Věk v dokončených letech>=65 vrací senior, jinak známý věk<18 pediatrie, jinak dospeli. None tedy používá dospělé. Nepočítá věk z data narození, nehodnotí křehkost ani jiný zdravotní stav, nemá vlastní validaci záporné hodnoty. Špatný srovnatelný typ může vyvolat TypeError. Používá _build_report_data_core pro profil a vzorce; číselná hranice 65 je vlastní projektové pravidlo.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-1e21139345869154"></a>
### `_semafor_b207`

**ID:** `SYMBOL-1e21139345869154` · **Umístění:** `backend/routers/export_report.py:1366`

```python
_semafor_b207(podminky: list, pokryti_pct, n) -> dict
```

Vyhodnotí společné podmínky dostupnosti a překročení procentních cílů.

**Vstupy, výsledek, účinky a meze:** Podminky jsou trojice metrika/hodnota%/cíl%, pokryti_pct známé čiNone a n počet čtení. Známé pokrytí<70 vrací nodata/pokryti; pouze přiNone kontroluje n>=12 a jinak nodata/cteni. Při dostatku dat vybere všechny známé hodnoty>=cíli v pořadí vstupu, vrátí high a porusene. Bez porušení a s alespoň jednímNone vrací nodata/chybi_udaj, jinak low. Výstup má vždy risk,porusene,duvod_nodata. Prázdné podmínky při dostatku dat dají low, ale běžné wrappery předávají dva cíle. Nevaliduje konečnost ani rozsah a nemá I/O.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-aeca325c06e31ed7"></a>
### `hypo_semafor_b207`

**ID:** `SYMBOL-aeca325c06e31ed7` · **Umístění:** `backend/routers/export_report.py:1390`

```python
hypo_semafor_b207(tbr_pct, tbr2_pct, pokryti_pct=None, *, senior: bool=False, n=None) -> dict
```

Sestaví obě hypoglykemické podmínky a předá je společnému evaluatoru.

**Vstupy, výsledek, účinky a meze:** Vstupy tbr_pct pod 3,9,tbr2_pct pod 3,0,pokryti_pct,n a keywordsenior. Cíl pod 3,9 je 1%při senior,jinak 4%; cíl pod 3,0 vždy 1%. Pořadí podmínek je pod 3,0 pakpod 3,9, takže odpověď i výpis mají L2 před širším pásmem. Tabulka SEMAFOR_PRAHY_B207 je jediný zdroj těchto čísel. Samotný wrapper neodvozuje senior z věku. Volají exportbloky a kompatibilní normalizace reportu.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-b7b2ad05e2f1585b"></a>
### `hyper_semafor_b207`

**ID:** `SYMBOL-b7b2ad05e2f1585b` · **Umístění:** `backend/routers/export_report.py:1399`

```python
hyper_semafor_b207(tar_std_pct, tar2_pct, pokryti_pct=None, *, n=None) -> dict
```

Sestaví standardní hyperglykemické podmínky bez použití osobní horní meze.

**Vstupy, výsledek, účinky a meze:** Vstupy tar_std_pct nad 10,0 a tar2_pct nad 13,9 v procentech, optionalpokryti_pct a keywordn. Společnému evaluatoru předá nejprve nad 13,9 s cílem 5%, potom nad 10,0 s cílem 25%. Nemá argumenttir_high ani věkovou větev. Dědí pořadí dostupnosti, chybějících hodnot a přesných rovností. Používají exportTARbloky a starší reportové payloady; nesčítá překrývající se pásma.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-1a7b01b91c04b6cd"></a>
### `_bloky_vazene_b207`

**ID:** `SYMBOL-1a7b01b91c04b6cd` · **Umístění:** `backend/routers/export_report.py:1407`

```python
_bloky_vazene_b207(cgm_rows: list, days) -> tuple
```

Připraví vážená měření a procento dostupnosti v každé části dne.

**Vstupy, výsledek, účinky a meze:** Cgm_rows obsahují timestamp a value; days je počet dní neboNone. Původní to_local získá hodinu, glucose_stats.vahy_casem vrátí minuty nad celou řadou. Po indexech rozdělí řádky i váhy podle denni_okna.v_okne, celá váha patří bloku časové značky. Vrací(blocks,[(rows,w)],coverage). DaysNone vrací pokrytíNone, jinak pevná délka bloku×floatdays; nekladný jmenovatel 0, jinak min 100 a round1. DSTden se zvlášť nepřeměřuje. Výsledek vstupuje do hypo/TAR bloků; původní výpočet vah a správné lokální pásmo jsou nutné závislosti.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-7d0084f3b87342b5"></a>
### `_pct_vahy`

**ID:** `SYMBOL-7d0084f3b87342b5` · **Umístění:** `backend/routers/export_report.py:1436`

```python
_pct_vahy(rows: list, w: list, podminka) -> float
```

Vypočte vážené procento hodnot splňujících předanou podmínku.

**Vstupy, výsledek, účinky a meze:** Vstup rows,w musí mít shodné pořadí a délku; podminka dostává r.value v mmol/L. Pokud sum(w)<=0, vrací 0.0. Jinak sečte váhy při pravdivé podmínce přes zip(rows,w), vydělí součtem všech vah a zaokrouhlí procento na 1místo. Při rozdílných délkách zip zkrátí čitatele, jmenovatel přesto obsahuje celéw; aktuální producent délky udržuje. Výjimky predikátu se šíří. Volají čtyři typy podílů rizikových bloků; nedetekuje epizody.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).

<a id="symbol-071350c80edc8b3f"></a>
### `_calc_heatmap`

**ID:** `SYMBOL-071350c80edc8b3f` · **Umístění:** `backend/routers/export_report.py:4389`

```python
_calc_heatmap(cgm_rows, tir_high: float=10.0) -> dict
```

Vytvoří hodinovou mřížku pro mapy průměru, variability a podílů měření.

**Vstupy, výsledek, účinky a meze:** Cgm_rows seskupí podle lokálního weekday 0=pondělí a hour 0–23. Vždy vrací 168buněk grid s avg_cgm(round1),výběrovým sd_cgm(round2,při n<2None),hypo_count(<3,9),tar_count(>tir_high),count. Prázdné průměry/SDNone,počty 0. Vrací také min/max ze zaokrouhlených průměrů, osobnítir_high,cells_with_data s count>=3,cells_total a překladové zkratky dnů. Bez dat oba meze 0; min používá sentinel 999. Nepoužívá časové váhy, filtrovanou kvalitu ani deduplikaci. Volají hlavní datový builder a navazující mapové vzorce; n1 má barvitelný průměr, ale není započten v cells_with_data.

**Souvislosti:** [Semafory a mapy](../../medicina/report-semafory.md), [barvy a cíle](../../medicina/report-prahy.md), [čas a CGM](../../medicina/cgm-a-cas.md), [dostupnost](../../technika/report-dostupnost.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-semafory).
