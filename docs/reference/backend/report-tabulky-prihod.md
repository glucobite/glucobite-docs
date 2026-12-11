# Tabulky příhod v reportu — reference

[Reference](../README.md) · [Tabulky a jejich význam](../../technika/report-tabulky-prihod.md)

12 definic a 80 izolovaných kontrol s připravenými syntetickými událostmi. Vykonány původní řádky i vybrané části sestavení tabulek. Výpočet epizod, jejich klasifikace, IOB, SQL a celý renderer jsou mimo tento běh.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-03d995ab991282e5"></a>
### `_build_html._b202_ep_row`

**ID:** `SYMBOL-03d995ab991282e5` · **Umístění:** `backend/routers/report_html.py:8195`

```python
_b202_ep_row(_nazev: str, _s: dict, _n) -> str
```

Sestaví souhrnný řádek pozdního večera nebo noci s minimem CGM a počty hypo příhod.

**Vstupy, výsledek, účinky a meze:** Přijímá název období, připravený slovník statistiky a počet měření n. Bez n>0 nebo při min_cgm=None vrátí přes pět sloupců bez dat. Jinak minimum v mmol/L tiskne na jedno místo a barví podle nezkrácené hodnoty: pod 3 červeně, pod 3,9 oranžově, ostatní zeleně. Počty hypo, úrovně 2, maximální délka v minutách a příhody po pozdní dávce používají při chybění či nepravdivé hodnotě nulu. Počet epizod je neutrální, kladný přes půlnoc doplní poznámku. Nezjišťuje epizody ani neoznačuje cenzorované maximum délky; volající předává zvlášť 22–24 h a 00–06 h.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-583033b11e36865c"></a>
### `_build_html._b18_hl`

**ID:** `SYMBOL-583033b11e36865c` · **Umístění:** `backend/routers/report_html.py:8454`

```python
_b18_hl(flag: bool) -> str
```

Vybere CSS označení zvýrazněné buňky pro již vyhodnocenou podmínku.

**Vstupy, výsledek, účinky a meze:** Pravdivý flag vrací atribut class s hodnotou hl, jinak prázdný řetězec. Nevytváří podmínku, nezná glykémii, počet událostí ani jednotky. Používají jej buňky kontextových tabulek; přesný práh patří volajícímu. Nemá stav ani vedlejší účinky.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-f52db1ad9aada51e"></a>
### `_build_html._fall_cell`

**ID:** `SYMBOL-f52db1ad9aada51e` · **Umístění:** `backend/routers/report_html.py:8617`

```python
_fall_cell(e: dict) -> str
```

Vypíše dodanou kategorii a rychlost poklesu glykémie v detailu hypo epizody.

**Vstupy, výsledek, účinky a meze:** Rate_of_fall=None vrací pomlčku. Jinak použije typ rapid→Rychlý, moderate→Střední, ostatní→Pomalý a číslo se znaménkem na dvě místa za minutu; při vstupní glykémii mmol/L jde o mmol/L/min. Všechny kategorie mají neutrální barvu. Typ z čísla neodvozuje a neodmítá kladnou rychlost. Nenumerické číslo může selhat. Používá tabulka jednotlivých hypoglykémií, klasifikaci dodává producent.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Rychlost tiskne `_cislo_cz_znam_be4(rofv, 2)`: se znaménkem na dvě místa, v českém reportu s desetinnou čárkou (BE-4, jen zobrazení).

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-8c051f3ec8ef0b22"></a>
### `_build_html._iob_hypo_cell`

**ID:** `SYMBOL-8c051f3ec8ef0b22` · **Umístění:** `backend/routers/report_html.py:8628`

```python
_iob_hypo_cell(e: dict) -> str
```

Zobrazí aktivní inzulin na začátku hypo epizody a případný údaj dvě hodiny před ní.

**Vstupy, výsledek, účinky a meze:** Rozhoduje přítomnost klíče iob_pri_zacatku, nikoli jeho pravdivost: známé číslo včetně 0 ukáže na jedno místo v U; explicitní None nechá hlavní pomlčku. Je-li současně známé iob_2h_before, doplní je pod hlavní údaj. Pokud začátkový klíč úplně chybí, použije starší iob_2h_before jako hlavní údaj a neduplikuje jej. Obě čísla formátuje `_cislo_cz_d73` na jedno místo, takže český report píše desetinnou čárku (anglická technická větev tečku). Barva je neutrální. IOB zde nevypočítává a velikost nepřevádí na návrh dávky; volá řádek hypo příhody.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-649f8c0d27bee833"></a>
### `_build_html._cause_cell`

**ID:** `SYMBOL-649f8c0d27bee833` · **Umístění:** `backend/routers/report_html.py:8660`

```python
_cause_cell(e: dict) -> str
```

Převede interní kategorii souvislosti hypo epizody na současný popis dostupných dat.

**Vstupy, výsledek, účinky a meze:** Z root_cause nebo výchozí Nezjištěná vybere společný lidský popisek a původní hypo_souvislost_detail. Neznámý název vypíše escapovaný. Aktuální mapy barev jsou po původním literálu přepsány na neutrální text; chybějící klíč má šedou zálohu, včetně jednoho známého pozdního popisku mimo barevnou mapu. Detail dává přednost korekci za 2 h před obecným rychlým inzulinem, doplní dostupnou glykémii při korekci, odstup jídla do 24 h a vzestup CGM. Vrací HTML buňky, ne diagnózu příčiny. Výběr kategorie a vstupní data vlastní producent.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-290edab2f8bcfb8f"></a>
### `_build_html._tar_cause_key`

**ID:** `SYMBOL-290edab2f8bcfb8f` · **Umístění:** `backend/routers/report_html.py:8705`

```python
_tar_cause_key(cause) -> str
```

Sjednotí neznámou kategorii hyper epizody na podporovaný klíč bez zjištěné souvislosti.

**Vstupy, výsledek, účinky a meze:** Z předaného názvu kategorie rc vybere pouze klíč přítomný v uzavřené mapě tar_cause_labels; jinak vrátí Nezjištěná. Chybějící nebo None tedy neuniká jako libovolný popisek. Očekává hashovatelný klíč. Volá _tar_cause_cell; nemá klinické prahy a příčinu sám nevyhodnocuje.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-d844df2439362ec4"></a>
### `_build_html._tar_cislo`

**ID:** `SYMBOL-d844df2439362ec4` · **Umístění:** `backend/routers/report_html.py:8708`

```python
_tar_cislo(x, des: int=1) -> str
```

Formátuje čísla v detailech hyper souvislostí a zachovává koncové nuly celých čísel.

**Vstupy, výsledek, účinky a meze:** Převede hodnotu na float, vytiskne požadovaný počet desetinných míst a koncové nuly odstraňuje jen tehdy, obsahuje-li výsledek desetinnou tečku. Při přesnosti 0 proto 100 zůstane 100. Následně použije jazykový desetinný oddělovač přes _carka_d89. Nevalidní převod či přesnost může vyvolat chybu. Volající zajišťuje nepřítomné hodnoty a připojí jednotky: h, g, U, U/10 g nebo mmol/L.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-78d4c3769543458d"></a>
### `_build_html._tar_souvislost_text`

**ID:** `SYMBOL-78d4c3769543458d` · **Umístění:** `backend/routers/report_html.py:8715`

```python
_tar_souvislost_text(e: dict) -> str
```

Složí doplňující text z připravených údajů o jídle, dávce a okolí hyper epizody.

**Vstupy, výsledek, účinky a meze:** Čte slovník souvislost. Známý jidlo_h_pred včetně 0 vybírá větev jídla s escapovaným názvem, pizza příznakem, sacharidy, dávkou, odstupem, oběma poměry dávky na 10 g, IOB a vzestupem za 30 min podle dostupnosti. Dávka 0 je známá a má přednost před bez_davky; bez dávky uvádí okno ±90 min. Minuty po jídle převádí int, tedy odřezává zlomek. Neprázdný slovník bez odstupu jídla vybere text bez zapsaného jídla 4 h před a případně stres/ranní příznak. Nezávisle doplní escapovaný čas předchozího hypa. Neověřuje deník ani klasifikaci; přesný význam neúplného slovníku je součást kontraktu producenta. Vrací text/HTML pro _tar_cause_cell.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-c6dcc6f8dc11d3e7"></a>
### `_build_html._tar_cause_cell`

**ID:** `SYMBOL-c6dcc6f8dc11d3e7` · **Umístění:** `backend/routers/report_html.py:8754`

```python
_tar_cause_cell(e: dict) -> str
```

Vykreslí neutrální označení souvislosti hyperglykémie a jeho dostupný detail.

**Vstupy, výsledek, účinky a meze:** Nejprve _tar_cause_key omezí kategorii na podporovanou mapu, potom vybere lidský název, neutrální barvu a _tar_souvislost_text. Neznámá kategorie se zobrazí jako bez zjištěné souvislosti, nikoli jako původní název. Současný barevný slovník je přepsán po historickém literálu; staré barvy tedy nejsou aktivní. Volá _tar_ep_row pro mezinárodní i osobní doplňkovou tabulku. Neurčuje příčinu ani závažnost.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-8cba4daf5e21458c"></a>
### `_build_html._rescue_cell`

**ID:** `SYMBOL-8cba4daf5e21458c` · **Umístění:** `backend/routers/report_html.py:9613`

```python
_rescue_cell(e: dict) -> str
```

Zobrazí evidované záchranné sacharidy a časový odstup od hypo epizody.

**Vstupy, výsledek, účinky a meze:** Bez pravdivého has_rescue vrací pomlčku bez ohledu na ostatní pole. Jinak escapuje popis množství, přidá gramy včetně 0, jsou-li známé, a čas v minutách: nezáporný s plusem, záporný s mínusem, None bez čísla. Poznámku krátí na prvních 80 znaků a escapuje do title včetně uvozovek. Symbol je stejný pro všechny odstupy, pozadí je neutrální; helper neposuzuje dostatečnost množství nebo rychlost podání. Volá detail hypo tabulky, spojení záznamu s příhodou už musí udělat producent.

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-1b4ca78f1c15f46f"></a>
### `_build_html._stacking_row`

**ID:** `SYMBOL-1b4ca78f1c15f46f` · **Umístění:** `backend/routers/report_html.py:9676`

```python
_stacking_row(ev: dict) -> str
```

Sestaví neutrální řádek dávky podané při předaném aktivním inzulinu.

**Vstupy, výsledek, účinky a meze:** Přijímá událost s timestamp, případným ts_local, iob_at_injection, dose_u a combined_iob. Tři číselné hodnoty tiskne v U na jedno místo; combined_iob nepřepočítává. I při ts_local je povinný timestamp, protože náhradní výraz get se vyhodnotí před výběrem. Bez místního času bere znakový úsek timestamp od 11 do 16, případně celý krátký vstup. Chybějící číselná pole či timestamp mohou selhat. Původní volající obrací posledních pět položek pro náhled a zbytek zvlášť pro rozbalení; sám seznam netřídí a neurčuje, co je stacking.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

<a id="symbol-6e6fd35fd543f6d4"></a>
### `_build_html._tar_ep_row`

**ID:** `SYMBOL-6e6fd35fd543f6d4` · **Umístění:** `backend/routers/report_html.py:11323`

```python
_tar_ep_row(_te: dict, *, s_typem: bool) -> str
```

Sestaví jeden řádek hyper epizody pro hlavní nebo osobní doplňkovou tabulku.

**Vstupy, výsledek, účinky a meze:** Přebírá místní datum/čas, trvání, peak v mmol/L, level a příznaky části dne. Délku formátuje hypo_duration_label včetně priority ongoing_at_data_end před konec_pozorovan=False. Noc má přednost před pozdním večerem, jinak Den. S_typem=True přidá TAR2 červeně a ostatní dodané typy oranžově; False štítek vynechá. Vrchol je neutrální, výchozí při chybějícím klíči 0; explicitní None není podporovaný číselný vstup. Souvislost deleguje _tar_cause_cell. Sám neřadí: původní volající odebírá posledních 20 už chronologických položek a zachovává jejich pořadí. Osobní prázdná sada s mezí má známý počet 0; neznámá sada/mez doplněk skryje.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Čísla formátuje `_cislo_cz_d73` (český report desetinná čárka, anglická technická větev tečka); počet desetinných míst ani hodnoty se nemění (BE-4, jen zobrazení).

**Souvislosti:** [Tabulky příhod](../../technika/report-tabulky-prihod.md), [definice epizod](../../medicina/epizody.md), [popisky a délky](../../technika/report-popisky.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).
