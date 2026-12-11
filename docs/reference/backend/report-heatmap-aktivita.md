# Reference týdenních vzorců, aktivních dnů a víkendových skupin

[Reference](../README.md) · [Modulový kontext a čtyři výpočtové karty](../../technika/report-heatmap-aktivita.md) · [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md)

Deset definic: čtyři producenti, dva početní pomocníci confidence, tři řadicí callbacky a jedna vnitřní výpočetní skupina. Původní mapa a sdílená matematika jsou dřívější samostatné závislosti, nikoli duplicitní nové karty.

## Modul `backend/routers/export_report.py`

<a id="symbol-de0aac00f3432fc8"></a>
### `_calc_heatmap_patterns`

**ID:** `SYMBOL-de0aac00f3432fc8` · **Umístění:** `backend/routers/export_report.py:4441`

```python
_calc_heatmap_patterns(heatmap: dict, period_days: int=0) -> list
```

Najde nejvýše pět popisných vzorců v agregované týdenní mapě CGM. Pracuje s dny týdne a hodinami, nikoli se seznamem skutečných epizod.

**Vstupy, výsledek, účinky a meze:** Vstup heatmap obsahuje grid a případně weekday_labels; period_days je nepoužitý. Přijme známý avg_cgm v mmol/L jen při count alespoň 3. Do lookup uloží průměr a dostupné SD podle dvojice weekday/hour. Prázdný podklad vrátí [].

Hypo hodina vyžaduje průměr pod 3,9 ve dvou dnech týdne. Záložní sousední hodiny používají OR, pokud žádná už nebyla vybraná samostatně; přes půlnoc se nespojují. Hyper_repeat je pevně nad 9 ve třech dnech týdne. Out_of_range vybere jedinou hodinu s průměrem alespoň tří buněk mimo 3,9–10, nejvzdálenější od pásma; shoda zvýhodní pozdější hodinu. Stable_window vezme nejmenší průměr SD alespoň tří buněk, při shodě dřívější hodinu; stabilní neznamená v cíli.

Průměry buněk jsou stejně vážené a zaokrouhlí se na dvě místa. Severity se rozhoduje z tohoto výsledku. Occurrence_count je počet různých dnů týdne, total_possible vždy 7. Confidence je interní početní štítek, nikoli interval jistoty. Stabilní sort podle severity a limit pěti omezí výstup. Aktuální HTML je neutrální a píše N ze 7 dnů týdne, staré stupně jistoty nezobrazuje. Funkce vstupy nemění, nemá IO/cache/zápis; chybné struktury a popisky mohou vyvolat typovou či indexovou chybu.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-c80ba7ace4864c58"></a>
### `_calc_heatmap_patterns._confidence`

**ID:** `SYMBOL-c80ba7ace4864c58` · **Umístění:** `backend/routers/export_report.py:4464`

```python
_confidence(occ: int) -> str
```

Převede počet zastoupených dnů týdne na historický datový štítek. Nespočítá pravděpodobnost ani klinickou jistotu.

**Vstupy, výsledek, účinky a meze:** Vstup occ při alespoň 5 dává high, při 3–4 medium, při 2 low, jinak minimal. Rodič běžně tvoří vzorce od dvou dnů. Obranná větev pro jeden den byla zvlášť vykonaná původním AST. Helper nemá stav, vedlejší účinky ani vlastní validaci. Současný renderer štítek nepoužívá jako verdikt.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-823ce56baedd4c1c"></a>
### `_calc_heatmap_patterns.lambda#1`

**ID:** `SYMBOL-823ce56baedd4c1c` · **Umístění:** `backend/routers/export_report.py:4605`

```python
lambda p
```

Určí pořadí karty podle interní severity při závěrečném výběru pěti vzorců.

**Vstupy, výsledek, účinky a meze:** Vstup p je slovník karty; closure _sev_order mapuje high/medium/low/minimal na 0/1/2/3, neznámý stupeň na 3. Vrací číselný klíč stabilního list.sort; shody zachovají pořadí vzniku. Nečte confidence ani četnost. Sama nemutuje kartu, rodič řadí jen svůj nový seznam. Chybějící severity vyvolá KeyError.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-a2156c700a2f0145"></a>
### `_detect_tar_clusters`

**ID:** `SYMBOL-a2156c700a2f0145` · **Umístění:** `backend/routers/export_report.py:4609`

```python
_detect_tar_clusters(heatmap: dict, tir_high: float=10.0) -> list
```

Najde shluky hodinových průměrů nad osobní horní mezí. Odlišuje se od obecného vzorce nad pevnou hodnotou 9.

**Vstupy, výsledek, účinky a meze:** Vstupy heatmap a tir_high v mmol/L, výchozí 10. Přijme známé průměry buněk s count alespoň 3. Hodina vyžaduje dva různé dny týdne nad tir_high. Sousední okno používá OR přes h/h+1 a vynechá hodiny už použité v samostatném shluku. Přes 23→0 nepřechází.

Prostý průměr buněk zaokrouhlí na dvě místa; high je až při tomto průměru nad 13,9, jinak medium. Výstup zachová osobní práh, počet dnů týdne a total_possible=7. Řadí severity a klesající occurrence_count, vrací nejvýše pět. Confidence je starý početní štítek. Aktuální HTML jej nenazývá spolehlivostí, ale počtem dnů týdne a příslušným prahem.

Bez dat vrací [], což samo není negativní nález; datovou bránu celé mapy řeší renderer. Nemá DB/cache/zápis ani vlastní kontrolu délky skutečného období. Typové a strukturální chyby se šíří.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-2a0e872d1f7f9196"></a>
### `_detect_tar_clusters._confidence`

**ID:** `SYMBOL-2a0e872d1f7f9196` · **Umístění:** `backend/routers/export_report.py:4632`

```python
_confidence(occ: int) -> str
```

Přiřadí historický slovní stupeň podle počtu dnů týdne v TAR shluku.

**Vstupy, výsledek, účinky a meze:** Vstup occ: alespoň 5 znamená Spolehlivy, 3–4 Pravdepodobny, jinak Predbezny. Rodič tvoří shluky od dvou dnů; větev pro jeden den byla přímo zkoušená jako obranný kontrakt. Bez IO, změn vstupu či validace. Aktuální karta tyto stupně neukazuje jako odborný závěr.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-fa078d5d1075e8f3"></a>
### `_detect_tar_clusters.lambda#1`

**ID:** `SYMBOL-fa078d5d1075e8f3` · **Umístění:** `backend/routers/export_report.py:4692`

```python
lambda c
```

Seřadí TAR shluky podle interní severity a počtu zastoupených dnů týdne.

**Vstupy, výsledek, účinky a meze:** Vstup c je karta. Vrací dvojici mapovaného pořadí severity a záporného occurrence_count. High je před medium, větší počet před menším; neznámá severity má pořadí 2. Stabilní sort zachová přesné shody. Closure je jen mapa severity. Bez IO a mutace karty; chybějící či nečíselný počet může vyvolat chybu.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-7c12ee2e407da998"></a>
### `_detect_exercise_tar`

**ID:** `SYMBOL-7c12ee2e407da998` · **Umístění:** `backend/routers/export_report.py:4696`

```python
_detect_exercise_tar(activity_pairs: list, cgm_rows: list, tir_high: float=10.0, days: int=30, steps_threshold: int=7500, db=None, user_id: int | None=None, period_from: datetime | None=None) -> dict
```

Spojí označené aktivní dny s vysokými CGM body v pevných oknech. Název po aktivitě sám neprokazuje časový sled konkrétního cvičení a vysoké hodnoty.

**Vstupy, výsledek, účinky a meze:** Async vstupy jsou activity_pairs s datem/kroky, cgm_rows, tir_high v mmol/L, days (30), steps_threshold (7500) a volitelné db/user_id/period_from. Pevný spouštěč je počet kroků nad prahem. Relativní je počet nad round(1,3 × průměr dodaných známých kroků včetně nuly); při nekladném průměru použije pevný práh. Název avg_steps_30d není důkaz pevného třicetidenního výběru. HR query od period_from nemá horní mez: Health Connect HR nad 150 tepů/min, alespoň 15 vzorků a rozpětí max−min alespoň 15 minut. Rozpětí neprokazuje souvislé trvání.

Bez kroků a DB časně vrátí no_step_data. Bez aktivního dne po všech spouštěčích vrací dostupnost podle přítomnosti krokových párů; není to negativní nález. HR může vytvořit aktivní den i bez kroků. Step_days_pct je počet párů/days. CGM převádí do reportové zóny, naivní čas bere jako UTC. Každý aktivní den zkouší 14≤hodina<22 a opožděné 20–24 stejného dne plus 00–02 následujícího. Neověřuje čas skutečné aktivity mezi 14–18. Jeden bod v okně stačí k hodnotitelnému dni; jeden bod nad tir_high k nálezu. Nejde o epizodu s potvrzeným trváním ani bránu pokrytí.

Primární nález má přednost před opožděným a den se nezdvojí. Procento jsou nálezy/hodnotitelné aktivní dny ×100 na jedno místo; při nulovém jmenovateli zůstává nula s odděleným počtem hodnotitelných dnů. Výstup nese počty, spouštěče, prahy, průměr a chronologické detaily. Nemění vstupy, necommituje a nemá cache; chyby se šíří. Pevný HTML popisek průměru 30d je při různých délkách nepřesný, FIND-D3-660. Historická příčinná věta v docstringu není touto sadou potvrzený klinický podklad.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-726a314f690bebbd"></a>
### `_detect_exercise_tar.lambda#1`

**ID:** `SYMBOL-726a314f690bebbd` · **Umístění:** `backend/routers/export_report.py:4927`

```python
lambda d
```

Stabilizuje pořadí detailů aktivních dnů bez závislosti na průchodu množinou.

**Vstupy, výsledek, účinky a meze:** Vstup d je detail, výstup dvojice d[date], d[window]. ISO datum umožní chronologické řazení, okno rozliší shody. Sorted vytvoří nový seznam, karty nemění. Chybějící klíč vyvolá KeyError. Callback nepřepočítává nález ani volbu primárního proti opožděnému oknu.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-cf71f0f7c3ad4806"></a>
### `_calc_weekday_weekend`

**ID:** `SYMBOL-cf71f0f7c3ad4806` · **Umístění:** `backend/routers/export_report.py:4931`

```python
_calc_weekday_weekend(cgm_rows, insulin_doses, days: int, tir_low: float=3.9, tir_high: float=10.0) -> dict
```

Porovná CGM a dávky pracovních dnů proti víkendu podle místního data dostupných CGM.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou cgm_rows, insulin_doses, days a osobní tir_low/high (výchozí 3,9/10 mmol/L). Days se nepoužije. Místní weekday<5 jsou pracovní dny, zbytek víkend. Pro každou skupinu vezme všechny body a množinu jejich různých dat. _block používá bodové podíly bez R5 vah, průměr, populační SD a CV. Počet dnů neznamená 70 % pokrytí ani počet dnů s dávkou.

TDD v U/den je součet částek dodaných dávek pouze na CGM datech, dělený počtem těchto dat. Den s CGM bez dávky zůstane ve jmenovateli; dávka bez CGM data vypadne. Výběr a typy dávek vlastní volající. Prázdná skupina má nuly a day_count=0, prahy zachová. Výstup obsahuje obě skupiny a rozdíl víkend−pracovní den: TIR v procentních bodech, glykémie mmol/L, TDD U/den.

Hlavní call předává osobní hranice; fixní TBR 3,9/3,0 se nemění. Aktuální HTML vyžaduje nejméně dvě CGM data v obou skupinách a u osobního pásma potlačuje hodnotící TIR barvu. Bez zápisů, mutace a cache; špatné časy, hodnoty a dávky mohou vyvolat chybu.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

<a id="symbol-7f0dd1d9ed025030"></a>
### `_calc_weekday_weekend._block`

**ID:** `SYMBOL-7f0dd1d9ed025030` · **Umístění:** `backend/routers/export_report.py:4961`

```python
_block(vals, dose_list, day_set)
```

Spočítá jednu skupinu pracovních či víkendových dat se stejnými prahy jako rodič.

**Vstupy, výsledek, účinky a meze:** Vstupy vals jsou glykémie v mmol/L, dose_list dávky s amount/timestamp, day_set místní CGM data. Closure přebírá tir_low/high, lokální math alias a sdílené knihovny. Bez bodů či dat vrátí nuly, day_count=0 a prahy. Jinak počítá mean, populační SD se jmenovatelem n, CV na jedno místo (při nekladném průměru nula), podíly bez vah na jedno místo a průměr glykémie na dvě místa. TDD je sum(amount na day_set)/počet dat na jedno místo. Den bez dávky zůstane ve jmenovateli. Bez mutace a IO; typové chyby se šíří.

**Souvislosti:** [Výpočty a skutečný význam počtů](../../technika/report-heatmap-aktivita.md), [denní kroky](../../technika/report-aktivita-dech-tep.md), [korelace a souvislosti](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).

