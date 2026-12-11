# Dostupnost zdrojů v reportu — reference

[Reference](../README.md) · [Výklad dostupnosti](../../technika/report-dostupnost.md)

14 vnořených funkcí sestavení reportu, 102 izolovaných kontrol. Původní registry a jejich čisté producenty; nevolané nosiče databázových modelů a callbacků. Celý renderer ani databáze nebyly spuštěny.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-ea00a6264bba44b4"></a>
### `_build_html._has_wear`

**ID:** `SYMBOL-ea00a6264bba44b4` · **Umístění:** `backend/routers/report_html.py:3543`

```python
_has_wear(key: str) -> bool
```

Rozhodne, zda má renderer se zdrojem zacházet jako s používaným nebo připojeným.

**Vstupy, výsledek, účinky a meze:** Uzavírá _wsrc a mapu _wsrc_state. Bez neprázdného přehledu vrací True pro kompatibilitu; jinak požaduje used nebo connected_no_data pro klíč. Neznámý klíč při známém přehledu vrací False. Neověřuje přenos ani konkrétní metriku. Používají jej rady, odznak Health Connect HR a části s náhradním textem. Prázdný slovník a neprázdný slovník se sources=[] mají rozdílný výsledek.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-08a8363b7ad181cf"></a>
### `_build_html._has_any_wear`

**ID:** `SYMBOL-08a8363b7ad181cf` · **Umístění:** `backend/routers/report_html.py:3550`

```python
_has_any_wear(*keys: str) -> bool
```

Zkombinuje dostupnost několika zdrojů do jedné podmínky sekce.

**Vstupy, výsledek, účinky a meze:** Variadické keys prochází přes _has_wear pomocí any, zkráceně končí u první pravdivé hodnoty. Bez klíčů vrací False. Jediný připojený zdroj bez dat může stačit; neznamená dostatek obsahu. Dědí kompatibilní True pro každý klíč při chybějícím přehledu. Používá se při rozhodování o souhrnech zařízení a náhradních větách; nevlastní další stav.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-dc77e2e7efd69243"></a>
### `_build_html._wear_hint`

**ID:** `SYMBOL-dc77e2e7efd69243` · **Umístění:** `backend/routers/report_html.py:3556`

```python
_wear_hint(key: str, hint: str, *, absent: str='') -> str
```

Vybere radu pouze pro zdroj, který se podle přehledu používá nebo je připojený.

**Vstupy, výsledek, účinky a meze:** Přijme klíč a předpřipravený hint, volitelně absent s výchozím prázdnem. Podle _has_wear vrátí právě jeden text bez úpravy či escapování. Bez přehledu může kompatibilní větev radu ponechat. Nevytváří systémové upozornění ani neprovádí připojení; je součástí skládání HTML a očekává interní text.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-5cb2f388c41003f1"></a>
### `_build_html._wear_reconnect_hint`

**ID:** `SYMBOL-5cb2f388c41003f1` · **Umístění:** `backend/routers/report_html.py:3562`

```python
_wear_reconnect_hint(key: str) -> str
```

Najde radu pro obnovení přenosu uloženou u konkrétního zdroje.

**Vstupy, výsledek, účinky a meze:** Prochází sources ze zachyceného _wsrc a vrátí první pravdivý reconnect_hint shodného key, jinak prázdno. Sám netestuje connected_no_data, přestože jej docstring zmiňuje: tento invariant zajišťuje build_overview. Syntetický used se zadanou radou ji proto vrátí. Rady používají chybějící unikátní analýzy, spánek, Body Battery a kroky. Žádný I/O vedlejší účinek.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-ab1d55635336af0e"></a>
### `_build_html._absence_box`

**ID:** `SYMBOL-ab1d55635336af0e` · **Umístění:** `backend/routers/report_html.py:3569`

```python
_absence_box(source_keys: tuple, *, what: str='') -> str
```

Přeloží důvod nedostupnosti z centrálního registru do informačního boxu.

**Vstupy, výsledek, účinky a meze:** source_keys a _wsrc předá původnímu absence_for. None vrací prázdno. Druh no_data vede k oranžovému boxu s textem, seznamem zařízení, volitelným what a hint. Všechny ostatní druhy vedou do šedého boxu s dovětkem, že pacient zařízení nepoužívá. Současný registr ale vrací také excluded_by_patient: nadpis vynechání tak dostane nepřesný dovětek, FIND611. Text ani zařízení se neescapují. Neurčuje sám minimum dat; used s nedostatkem měření nemá náhradní box tohoto helperu.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-44731eba7a7d413c"></a>
### `_build_html._absent_section`

**ID:** `SYMBOL-44731eba7a7d413c` · **Umístění:** `backend/routers/report_html.py:3599`

```python
_absent_section(title_html: str, source_keys: tuple, *, what: str='', extra_html: str='') -> str
```

Zachová nadpis sekce a vysvětlení chybějícího obsahu.

**Vstupy, výsledek, účinky a meze:** Zavolá _absence_box; prázdný výsledek vrátí jako prázdno, jinak zabalí title_html, box a extra_html do sekce. Výchozí what/extra jsou prázdné. Používá se u Oury, dechu/saturace, unikátních analýz, spánku, Body Battery a kroků. Prázdná návratová hodnota pouze dovolí jinou větev volajícího, nezaručuje zobrazení obsahu. Dědí textový problém excluded_by_patient; původní výraz Oura fallback byl vykonán s původním producentem.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-653fbcbc077c6318"></a>
### `_build_html._src_txt`

**ID:** `SYMBOL-653fbcbc077c6318` · **Umístění:** `backend/routers/report_html.py:5793`

```python
_src_txt(sources: dict) -> str
```

Vypíše dílčí zdroje dechových či saturačních údajů s počty dní.

**Vstupy, výsledek, účinky a meze:** Vnořuje se do dostupné větve breathing. Prázdná mapa vrací prázdno, jinak sorted(sources.items()) podle klíče a label_for z registru. Každé číslo v seřazeném výpisu má příponu dni, mezi zdroji je plus. Nesčítá počty, nepřepočítává příspěvky ani nepoznává překrývající se dny. Neznámý klíč vrátí registr jako popisek. Pozdější část stejného rendereru používá jméno _src_txt také pro řetězec tabulky; tato karta popisuje dřívější lokální funkci.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-807d65fc069febea"></a>
### `_build_html._src_label`

**ID:** `SYMBOL-807d65fc069febea` · **Umístění:** `backend/routers/report_html.py:6016`

```python
_src_label(metric_key: str) -> str
```

Přidá nenápadný údaj o původu a počtu vstupů konkrétní metriky.

**Vstupy, výsledek, účinky a meze:** Z uzavřené mapy _dsu čte metric_key. Chybějící nebo nepravdivě available řádek vrací prázdno. Vyžaduje source_label a days; neúplný dostupný řádek může vyvolat KeyError. Unit noci volá _noci_r2b, x vypíše měření, ostatní dny. Samotný helper netestuje minimum počtu. Volají části krevního tlaku, stresu, spánku, Body Battery a kroků. Celkový překlad reportu je další vrstva.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-00e13c47e2b5996b"></a>
### `_build_html._low_data_warn`

**ID:** `SYMBOL-00e13c47e2b5996b` · **Umístění:** `backend/routers/report_html.py:6031`

```python
_low_data_warn(metric_key: str, label: str, min_d: int=3) -> str
```

Upozorní na malý kladný počet dostupných údajů.

**Vstupy, výsledek, účinky a meze:** Z _dsu vybere řádek; bez dostupnosti prázdno. Při 0<days<min_d vrátí oranžovou orientační poznámku s předaným názvem, jinak prázdno. Výchozí min_d=3, volající spánku má 5; ostatní aktuální volání stres/Body Battery/kroky používají 3. Nula není málo dat této větve a musí se vysvětlit jinde. Jednotku netestuje, vždy píše dny. None nebo nesrovnatelný typ v days může selhat; nejde o normalizátor.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-81efadb2f7c5f23c"></a>
### `_build_html._dsu_dot_color`

**ID:** `SYMBOL-81efadb2f7c5f23c` · **Umístění:** `backend/routers/report_html.py:6479`

```python
_dsu_dot_color(entry: dict) -> str
```

Určí barvu tečky v tabulce zdrojů podle dostupnosti a počtu.

**Vstupy, výsledek, účinky a meze:** Nepravdivé available vede k oranžové #FF9800. Dostupná položka je zelená #4CAF50 při days>=5, jinak oranžová. Days se nepřevádí ani neposuzuje jeho jednotka; u tlaku jde o počet měření. Běžná smyčka před voláním vynechá available=None, ale helper sám by jej obarvil oranžově. Nejde o stejné pravidlo jako poznámka _low_data_warn s minimem 3/5 nebo procentní odznak 50/80.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-9050d73df28645c5"></a>
### `_build_html._dq_badge`

**ID:** `SYMBOL-9050d73df28645c5` · **Umístění:** `backend/routers/report_html.py:6760`

```python
_dq_badge(label: str, pct: float) -> str
```

Vytvoří barevný odznak s názvem metriky a předaným procentem dostupnosti.

**Vstupy, výsledek, účinky a meze:** pct>=80 dává zelený text #28a745 na #d4edda se zaškrtnutím; pct>=50 žlutohnědý #856404 na #fff3cd s výstrahou; zbytek červený #dc3545 na #f8d7da s křížkem. Procento zobrazí bez desetinných míst až po výběru barvy, takže 49,9 se vypíše 50 v červené. None vyvolá TypeError, rozsah 0–100 se neomezuje. Nepočítá pokrytí a nedokládá zdraví, spolehlivost přístroje ani dodržování léčby. Volající omezuje wearable odznaky podle registru.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-d482da413dcfec16"></a>
### `_build_html._metric_has_source`

**ID:** `SYMBOL-d482da413dcfec16` · **Umístění:** `backend/routers/report_html.py:6776`

```python
_metric_has_source(metric: str) -> bool
```

Rozhodne, zda má konkrétní metrika alespoň jeden používaný nebo připojený zdroj.

**Vstupy, výsledek, účinky a meze:** Bez přehledu vrací True pro staré chování. Jinak volá původní wearable_source_registry.metric_has_source a převede odpověď bool. Registr používá skutečnou mapu default_priority a stavy used/connected_no_data, ne osobní preferenci konkrétního dne. Oura sama umí spánek, ale ne kroky; vynechané zdroje s not_used se nepočítají. Ovládá wearable odznaky kroků/spánku/stresu; HR odznak má samostatnou podmínku Health Connect.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-6f52978e44f65253"></a>
### `_build_html._blk_nodata_html`

**ID:** `SYMBOL-6f52978e44f65253` · **Umístění:** `backend/routers/report_html.py:6884`

```python
_blk_nodata_html(blk: dict, what: str) -> str
```

Vysvětlí, proč se glykemický blok nehodnotí místo zobrazení zdánlivé nuly.

**Vstupy, výsledek, účinky a meze:** Přijme slovník blk a název what. Pokrytí s dostupným pokryti_pct vypíše celé procento a zachycené minimum 70; chybi_udaj vysvětlí chybějící pod 3,0/nad13,9; ostatní případy použijí int(n or0) a starší minimum 12. Šedý box vždy odlišuje neměření od příznivého výsledku. Neurčuje semafor ani nepřepočítává pokrytí, pouze vysvětluje vybranou nodata větev. Čísla 12/70 pocházejí z exportu, importní výjimka má shodné záložní hodnoty v rendereru. Formát 69,9→70 nemění předaný důvod.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).

<a id="symbol-831e7e644a7cbaf0"></a>
### `_build_html._doc_dq_col`

**ID:** `SYMBOL-831e7e644a7cbaf0` · **Umístění:** `backend/routers/report_html.py:10795`

```python
_doc_dq_col(pct: float) -> str
```

Sdílí tříbarevné procentní pásmo pro stručnou lékařskou hlavičku.

**Vstupy, výsledek, účinky a meze:** Vrací zelenou #28a745 pro pct>=80, žlutohnědou #856404 pro pct>=50, jinak červenou #dc3545. Používá se pro CGM, dny s dávkou z pera a jídla. Stejné textové barvy jako _dq_badge, bez pozadí a HTML. Chybějící hodnotu neřeší a procento neomezuje; rozhoduje z nezaokrouhlené hodnoty. Jde o technické pravidlo dostupnosti, ne klinické hodnocení.

**Souvislosti:** [Dostupnost a barvy](../../technika/report-dostupnost.md), [centrální registr](../../technika/registr-wearables.md), [relativní kvalita dat](../../medicina/kvalita-dat-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-dostupnost).
