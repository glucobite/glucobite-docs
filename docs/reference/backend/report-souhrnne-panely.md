# Souhrnné panely reportu — reference

[Reference](../README.md) · [Význam souhrnů](../../technika/report-souhrnne-panely.md)

Dvanáct pojmenovaných helperů a deset callbacků navázaných na konkrétní výběr či pořadí. Konečných 87 izolovaných kontrol zahrnuje původní MIDI/BVI, dostupnost a výběr Wellness, řazení i omezení seznamů. Databázové sestavení a celý renderer jsou mimo tento běh.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-d84a69b0a86f9fa3"></a>
### `_build_html._inc`

**ID:** `SYMBOL-d84a69b0a86f9fa3` · **Umístění:** `backend/routers/report_html.py:4856`

```python
_inc(c: dict) -> bool
```

Určí zahrnutí složky Wellness z výslovného příznaku nebo staršího známého příspěvku.

**Vstupy, výsledek, účinky a meze:** Existující included vrací přímo, i False nebo None; anotace bool nevynucuje typ. Jen chybějící klíč použije contribution is not None, takže 0 bodů je zahrnuto. Volají pruhy pěti složek a kompatibilní odvození důvodu _why. Neověřuje měření, nepřepočítává skóre a nemá vedlejší účinky.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-d463a9b8a3d9edcf"></a>
### `_build_html._why`

**ID:** `SYMBOL-d463a9b8a3d9edcf` · **Umístění:** `backend/routers/report_html.py:4859`

```python
_why(c: dict, key: str) -> str
```

Vybere vysvětlení nezahrnutých dat Oury do složky Wellness.

**Vstupy, výsledek, účinky a meze:** Vstup c je připravená složka, key identifikuje readiness/sleep/hrv_trend, uzavřený _oura_state_gw je stav zdroje. Výslovný status má přednost. Bez status se zahrnutí převezme z _inc, not_used znamená not_collected, jiný neprázdný stav missing_data, prázdný unknown. Not_collected říká nesbírá; missing_data říká data chybějí, u HRV a used dodá minimum 5 dní. Ostatní stavy vracejí obecné nehodnoceno. Volá sestavení pruhů; samo netestuje připojení ani nevyhodnocuje počet nocí.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-eeaf80df32c31289"></a>
### `_build_html.lambda#1`

**ID:** `SYMBOL-eeaf80df32c31289` · **Umístění:** `backend/routers/report_html.py:5017`

```python
lambda c
```

Pořadí nejslabších složek Wellness.

**Vstupy, výsledek, účinky a meze:** Z trojice klíč,příspěvek,váha vrací příspěvek/váha při nenulové váze, jinak 1.0. Původní sort vzestupně zachová shody; následný filtr vybere poměr<0,85 a nejvýše dvě položky. Dostupnost komponent určil předchozí výběr. Neprovádí doporučení. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-dbf0cbce222d651b"></a>
### `_build_html._category_row`

**ID:** `SYMBOL-dbf0cbce222d651b` · **Umístění:** `backend/routers/report_html.py:5185`

```python
_category_row(c)
```

Zobrazí připravený souhrn inzulinu podle kategorie jídla.

**Vstupy, výsledek, účinky a meze:** Název category escapuje, při chybění použije Ostatní. Meal_count má výchozí 0; avg_dose, min_dose, max_dose, total_insulin mají výchozí 0 a tisknou se na jedno místo v U. Výslovné None není nahrazeno výchozí nulou a číselný formát může selhat. Vrací HTML řádek pro meal_dose_by_category, dávky sám nepřiřazuje ani nesčítá. Bez I/O.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-eb8a11b6b2d2f5b4"></a>
### `_build_html._agg_row`

**ID:** `SYMBOL-eb8a11b6b2d2f5b4` · **Umístění:** `backend/routers/report_html.py:5232`

```python
_agg_row(a)
```

Zobrazí souhrn opakovaných výskytů jednoho jídla s neutrálním směrem AUC.

**Vstupy, výsledek, účinky a meze:** Povinné meal_name, occurrence_count, avg_auc a median_auc doplňuje volitelný peak, trend a četnosti. Název escapuje; AUC tiskne celé, peak v mmol/L na jedno místo jen při pravdivé hodnotě. Improving/worsening znamená AUC klesá/roste, jinak stabilní. Success a TAR potřebují procento ne-None a nenulový jmenovatel; známá nula při kladném počtu se zobrazí. TAR tooltip používá osobní _tir_high_html a dodaný podíl celkového času. Žádné hodnocení dávky ani výpočet AUC, úspěchu nebo trendu zde nevzniká. Volá seznam meal_agg.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-c6e365c4e54a8466"></a>
### `_build_html.lambda#2`

**ID:** `SYMBOL-c6e365c4e54a8466` · **Umístění:** `backend/routers/report_html.py:5287`

```python
lambda x
```

Výběr jídla s nejvyšším podílem na čase nad rozmezím.

**Vstupy, výsledek, účinky a meze:** Vrací tar_contribution_pct s výchozí 0. Původní max má defaultNone a předchozí filtr vyžaduje podíl>20 % a tar_count>0. Při shodě vyhraje první položka. Neodvozuje podíl z měření, nevytváří příčinné tvrzení. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-fa5e6620d00b7016"></a>
### `_build_html.lambda#3`

**ID:** `SYMBOL-fa5e6620d00b7016` · **Umístění:** `backend/routers/report_html.py:5334`

```python
lambda x
```

Výběr nejnižšího průměru inzulinu na porci.

**Vstupy, výsledek, účinky a meze:** Vrací avg_ipp z připravené skupiny pro min. Předchozí skutečný volající seskupuje podle názvu, vyžaduje>=3 známé hodnoty na skupinu a>=2 skupiny. Výsledek se popisuje jako nejméně inzulinu na porci; starší název best_icr neznamená klinicky nejlepší jídlo. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-2a6f407e0f7062e1"></a>
### `_build_html.lambda#4`

**ID:** `SYMBOL-2a6f407e0f7062e1` · **Umístění:** `backend/routers/report_html.py:5335`

```python
lambda x
```

Výběr nejvyššího průměru inzulinu na porci.

**Vstupy, výsledek, účinky a meze:** Vrací avg_ipp pro max nad stejnými způsobilými skupinami jako předchozí min. Shody zachovají první položku, minimum a maximum proto mohou označit stejnou skupinu. Neověřuje srovnatelnou sacharidovou zátěž a nedoporučuje změnu dávky. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-133cbf5b92ac2aa2"></a>
### `_build_html.lambda#5`

**ID:** `SYMBOL-133cbf5b92ac2aa2` · **Umístění:** `backend/routers/report_html.py:5370`

```python
lambda x
```

Pořadí tří skupin podle BVI.

**Vstupy, výsledek, účinky a meze:** Vrací již zaokrouhlené cv. Původní sort(reverse=True) řadí sestupně, shody stabilně; následuje výběr prvních 3. CV bylo vypočteno z výběrové odchylky kladných dávek u stejného jména s>=3 záznamy. Jde o pořadí rozptylu, ne léčebné riziko. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-927dea0d02cd6003"></a>
### `_build_html._bvi_row`

**ID:** `SYMBOL-927dea0d02cd6003` · **Umístění:** `backend/routers/report_html.py:5373`

```python
_bvi_row(b: dict) -> str
```

Vypíše experimentální rozptyl absolutních dávek u stejného názvu jídla.

**Vstupy, výsledek, účinky a meze:** Přijímá připravené mean a sd v U zaokrouhlené na jedno místo a cv v procentech; vypíše mean−sd / mean+sd a BVI na celé procento. Dolní konec neořezává: mean=4, sd=5,2 dává −1,2 U. Není to minimum/maximum ani doporučené dávkování. Meal escapuje a všechny hodnoty jsou neutrální. Volající nejprve vybere známé kladné bolusy, skupiny podle názvu s alespoň 3 záznamy, výběrovou odchylku a tři nejvyšší zaokrouhlená CV. Tento přesný volající byl vykonán s nezávislým Decimal očekáváním.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-705e63d67f0362a0"></a>
### `_build_html._meal_row`

**ID:** `SYMBOL-705e63d67f0362a0` · **Umístění:** `backend/routers/report_html.py:7306`

```python
_meal_row(m)
```

Zobrazí jeden připravený výskyt jídla v tabulce otisku glykémie a dávek.

**Vstupy, výsledek, účinky a meze:** Název escapuje, AUC tiskne celé neutrálně, čas bolusu vyžaduje celé minuty se znaménkem, bolus_u na jedno a effective_icr na dvě místa. Známá nula se zachová. Shared_bolus při neznámém poměru vypíše Sdílený bolus; známý poměr má přednost. Peak známý a > osobní horní mez dává neutrální TAR, jinak OK; neznámý indikátor je pomlčka. Textové sloupce peak_value/peak_time_min vkládají hodnotu přímo, takže explicitní None se může vypsat doslova. Doses_text a timestamp jsou připravený interní obsah bez dalšího escapu. Nepočítá přiřazení dávky ani nevaliduje producenta, vrací HTML pro konečnou tabulku.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Bolus a vrchol formátuje `_cislo_cz_d73` (ICR na dvě místa), `peak_value` `_cislo_cz_raw_be4` (hodnota jako `str(v)`, v češtině čárka; explicitní None se dál vypíše jako text) a `doses_text` `_text_cz_be4` (desetinná čísla v hotovém textu s čárkou, časy a verze beze změny). Jen zobrazení (BE-4).

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-cbeda78085846ffe"></a>
### `_build_html.tip`

**ID:** `SYMBOL-cbeda78085846ffe` · **Umístění:** `backend/routers/report_html.py:7354`

```python
tip(t)
```

Vytvoří otazník s nápovědou v atributu title.

**Vstupy, výsledek, účinky a meze:** Vstup t vkládá přímo bez escapování do HTML atributu. Tři dohledaná současná volání jsou interní texty pro úspěšnost, TAR rate a MIDI, první dvě obsahují číselnou _tir_high_html. Helper není určen pro libovolný uživatelský text; uvozovky by porušily atribut. Nemá vlastní zdravotní pravidlo ani událost; zobrazení title obslouží prohlížeč. Současné volající výrazy byly vykonány samostatně.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-27e783201a494535"></a>
### `_build_html.mc`

**ID:** `SYMBOL-27e783201a494535` · **Umístění:** `backend/routers/report_html.py:7642`

```python
mc(val, lo, hi)
```

Zachovává starší obecný výběr barvy, který současný modul přímo nevolá.

**Vstupy, výsledek, účinky a meze:** Vrací green pro lo<=val<=hi, jinak orange při abs(val−(lo+hi)/2)<hi a jinak red. Vstupy předpokládá číselné, žádné jednotky či klinický význam nevynucuje. U lo=3,hi=10 je 2 oranžové a 16,5 již červené. Statický AST průchod aktuálního report_html nenalezl přímé volání; není to aktivní specifikace barev současných karet. Bez vedlejších účinků; dynamické aliasy celého repozitáře tímto průchodem nevyloučeny.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-5cb64467f9b87ff9"></a>
### `_build_html.lambda#6`

**ID:** `SYMBOL-5cb64467f9b87ff9` · **Umístění:** `backend/routers/report_html.py:7783`

```python
lambda kv
```

Pořadí četností souvislostí hypo příhod.

**Vstupy, výsledek, účinky a meze:** Vrací záporný počet z dvojice název,počet, takže sorted vzestupně ukáže nejčetnější první. Souhrn počítá první 10 předaných hypo_events; nerozhoduje, zda jsou nejnovější, a shody zachovají pořadí slovníku. Popisky jsou současné faktické souvislosti, ne příčiny; neznámý text escapuje volající. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-ac5f2d47f806f097"></a>
### `_build_html.lambda#7`

**ID:** `SYMBOL-ac5f2d47f806f097` · **Umístění:** `backend/routers/report_html.py:7894`

```python
lambda x
```

Pořadí tří úvodních zjištění.

**Vstupy, výsledek, účinky a meze:** Vrací první prvek připravené dvojice priorita,text. Původní list.sort je vzestupný a stabilní, potom exec_insights vezme první 3. Callback sám neaktivuje pravidla ani neodvozuje medicínskou prioritu. Vybrané řazení a omezení byly vykonány; celý generátor zjištění při tvorbě dokumentace ne. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-f0746be954fa0e2b"></a>
### `_build_html._d12_col`

**ID:** `SYMBOL-f0746be954fa0e2b` · **Umístění:** `backend/routers/report_html.py:8141`

```python
_d12_col(_m: str, _v) -> tuple
```

Převede společné pravidlo TBR na barvu a tloušťku písma pro denní karty.

**Vstupy, výsledek, účinky a meze:** Metrika _m a procento _v delegují procento_pod_prahem_cervene_b207 s uzavřeným příznakem _d12_senior. Kladný výsledek vrací červenou #C62828 a váhu 700, jinak #333 a400. Společná původní tabulka používá pod 3,0 >=1 %; pod 3,9 >=4 %, senior>=1 %. None nemá varovný styl. Nevybírá věk a nepočítá procento ani pokrytí. Volá šest buněk noc/den/pozdní večer pro dvě metriky; neznámý klíč může v delegaci vyvolat KeyError.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-bc278f36c49bf6e8"></a>
### `_build_html._rs_card`

**ID:** `SYMBOL-bc278f36c49bf6e8` · **Umístění:** `backend/routers/report_html.py:9126`

```python
_rs_card(label, value, color='#1565C0', note='')
```

Vykreslí malou souhrnnou kartu záchranných sacharidů s dodaným obsahem.

**Vstupy, výsledek, účinky a meze:** Label, value, color a note vkládá přímo; výchozí barva #1565C0 a prázdná poznámka. Vytvoří rámeček a hodnotu stejnou barvou, nic neklasifikuje a neformátuje. Čtyři volání zobrazují počet epizod, součet gramů, průměr a rebound; odhad versus potvrzené gramy připraví volající. Parametry musejí být interní bezpečný obsah. Bez změny dat a I/O.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-5bd2d5bbc7d3f745"></a>
### `_build_html.lambda#8`

**ID:** `SYMBOL-5bd2d5bbc7d3f745` · **Umístění:** `backend/routers/report_html.py:9178`

```python
lambda kv
```

Pořadí typů záchranných sacharidů.

**Vstupy, výsledek, účinky a meze:** Vrací záporný počet z dvojice typ,počet pro klesající četnost. Volající používá původní mapu glukóza/sacharóza/směs/jiné, neznámé klíče escapuje a shody zachová v pořadí slovníku. Neodhaduje gramy nebo rychlost účinku; vstupy jsou hotové počty. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-b67c8f79d5cb2e26"></a>
### `_build_html._isf_num`

**ID:** `SYMBOL-b67c8f79d5cb2e26` · **Umístění:** `backend/routers/report_html.py:9556`

```python
_isf_num(v) -> str
```

Vypíše známou číselnou hodnotu ISF se dvěma desetinnými místy podle jazyka reportu.

**Vstupy, výsledek, účinky a meze:** Přijme jen int/float, převádí float a formátuje na dvě místa přes _carka_d89. None i číselný řetězec vrátí HTML pomlčku; bool v Pythonu je int a projde jako 0/1. Známá nula se zobrazí. Volá řádek odhadu pro ISF a obě meze rozsahu, jednotku mmol/L/U uvádí hlavička. Neověřuje fyziologii ani nepřepočítává odhad.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-b53759256cbffa65"></a>
### `_build_html._isf_od_row`

**ID:** `SYMBOL-b53759256cbffa65` · **Umístění:** `backend/routers/report_html.py:9559`

```python
_isf_od_row(label: str, u: dict, minimum: int) -> str
```

Zobrazí odhad ISF, rozsah, počet korekcí a dodanou použitelnost jedné části dne.

**Vstupy, výsledek, účinky a meze:** Label je interní HTML, u připravený slovník a minimum požadovaný počet. Pocet_korekci převádí int z hodnoty nebo 0; rozsah musí být list/tuple délky 2, jinak pomlčka. Pouzitelny rozhoduje bool příznak, ne opětovné porovnání počtu s minimem. Kladný stav má zelené ano s uvedeným minimem, záporný šedé ne s počtem a ztlumený odhad. ISF a meze deleguje _isf_num. Volající používá min_blok nebo 5 a min_den nebo 10, neznámý název bloku escapuje. Nespočítá ISF ani nevolí dávku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-b7cef00de1c6fae8"></a>
### `_build_html.lambda#9`

**ID:** `SYMBOL-b7cef00de1c6fae8` · **Umístění:** `backend/routers/report_html.py:10089`

```python
lambda kv
```

Pořadí stupňů jistoty návrhu kalkulačky.

**Vstupy, výsledek, účinky a meze:** Vrací dvojici pořadí ve fixním seznamu high,medium,low,unknown a řetězcový klíč. Ostatní klíče dostanou pozici za seznamem a seřadí se podle str. Volající je nezatají: escapovaný název a počet doplní do textu; prázdné rozdělení má pomlčku. Neurčuje samotnou jistotu modelu. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).

<a id="symbol-271e2d92871d8e76"></a>
### `_build_html.lambda#10`

**ID:** `SYMBOL-271e2d92871d8e76` · **Umístění:** `backend/routers/report_html.py:10469`

```python
lambda r
```

Pořadí šesti bodů k diskusi.

**Vstupy, výsledek, účinky a meze:** Vrací první prvek připraveného pravidla, jeho číselnou prioritu. Původní sort vzestupně a stabilně, potom slice[:6]. Karty používají neutrální barvy, priorita 1/2 je interní pořadí. Callback neprokazuje klinickou stupnici ani správnost podmínek vzniku jednotlivých pravidel. Bez I/O; stabilní kontext události je uveden v účelu, číslo callbacku odkazuje na inventář dokumentovaného snímku.

**Souvislosti:** [Souhrnné panely](../../technika/report-souhrnne-panely.md), [reporty](../../technika/reporty.md), [tabulky příhod](../../technika/report-tabulky-prihod.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souhrnne-panely).
