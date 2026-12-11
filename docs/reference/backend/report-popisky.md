# Čísla, dostupnost údajů a popisky reportu — reference

[Reference](../README.md) · [Význam popisků](../../technika/report-popisky.md)

23 pomocných definic a 101 izolovaných kontrol původního kódu. Zkoušky zahrnují skutečný ContextVar, dvě souběžná vlákna a původní datové třídy ISF. Medicínský detektor a celý renderer zde nejsou vykonané; popisky přebírají jejich výsledky.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-7b00f20137aaab68"></a>
### `_s_jazykem_cisel_d89`

**ID:** `SYMBOL-7b00f20137aaab68` · **Umístění:** `backend/routers/report_html.py:2364`

```python
_s_jazykem_cisel_d89(fn)
```

Obalí synchronní renderer přepnutím desetinného oddělovače podle jeho locale.

**Vstupy, výsledek, účinky a meze:** Při dekorování uloží inspect.signature původní funkce a vrátí _obal s functools.wraps. Volání dočasně nastaví sdílenou ContextVar, potom ji v finally obnoví. Skutečně dekoruje _build_html; nevytváří anglický překlad celého HTML, mění jen helpery, které tuto proměnnou čtou. Není navržený jako async dekorátor. Izolované testy prokázaly původní wrapper ve vnoření, při výjimce a ve dvou skutečných vláknech, nikoli celý medicínský renderer.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-24db0ed2a329ce8f"></a>
### `_s_jazykem_cisel_d89._obal`

**ID:** `SYMBOL-24db0ed2a329ce8f` · **Umístění:** `backend/routers/report_html.py:2370`

```python
_obal(*args, **kwargs)
```

Nastaví jazyk čísel na dobu jednoho synchronního volání a vrátí původní kontext.

**Vstupy, výsledek, účinky a meze:** Přes bind_partial získá předanou locale, jinak použije cs; při TypeError vazby zkusí kwargs locale nebo cs. Normalizuje locale a nastaví čárku právě pro cs. Zavolá fn s původními argumenty a v finally resetuje token ContextVar, i když fn selže. Neopravuje chybnou signaturu ani neaplikuje všechny defaulty původní funkce přes apply_defaults; skutečný _build_html má default cs. functools.wraps zachovává metadata/signaturu. Výjimka původní funkce se šíří.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-19e14e69d006b8d8"></a>
### `_cislo_cz`

**ID:** `SYMBOL-19e14e69d006b8d8` · **Umístění:** `backend/routers/report_html.py:2383`

```python
_cislo_cz(x, des: int=1) -> str
```

Vypíše číslo s volitelnými desetinnými místy a odstraní koncovou desetinnou nulu.

**Vstupy, výsledek, účinky a meze:** float(x) formátuje na des míst, poté rstrip(0), rstrip(.) a kontextový oddělovač. Výchozí des=1 dává 2.0 → 2, čeština 3.9 → 3,9. Nevalidní typ/číslo se šíří jako výjimka; NaN/inf zvlášť neodmítá. FIND608: při des=0 odstraní i platné celkové koncové nuly, 100 → 1 a 0 → prázdný text. Všechny nalezené přímé hovory v aktuálním povoleném Python kódu používají výchozí des=1, takže test není doklad chybného čísla běžného reportu. Používají souvislosti hyp, prahy a procentní popisky.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-17c3ed0da84b96af"></a>
### `prah_gb_d86`

**ID:** `SYMBOL-17c3ed0da84b96af` · **Umístění:** `backend/routers/report_html.py:2572`

```python
prah_gb_d86(prah: str, *, zjisteni: bool=True) -> str
```

Označí popisek jako programové pravidlo GlucoBite.

**Vstupy, výsledek, účinky a meze:** Přijme již naformátovaný prah a volbu zjisteni. Vrací závorku s volitelným textem prah zjisteni, prahem a pravidlo GlucoBite. Není to ověření prahu podle literatury ani samotné rozhodnutí. Vstup vkládá jako interní HTML včetně entit, bez escapování. Používá renderer k oddělení programových detekčních mezí od odborně citovaných doporučení.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-1681fe5c6a6a0e7f"></a>
### `_tisice_r18`

**ID:** `SYMBOL-1681fe5c6a6a0e7f` · **Umístění:** `backend/routers/report_html.py:2664`

```python
_tisice_r18(x) -> str
```

Vypíše oddělovače tisíců a desetinnou značku v jazyce reportu.

**Vstupy, výsledek, účinky a meze:** Nejprve Python formát x:, bez nové volby zaokrouhlení. Pro český ContextVar zamění čárky skupin přes dočasný nulový znak za nezlomitelnou mezeru `&#160;` (1428, 28. 10. 2026) a tečku za čárku; pro angličtinu vrátí původní formát. Například 12345.6 → `12&#160;345,6` nebo 12,345.6. Je určen pro číslo, nikoli celé HTML s čárkami v CSS; nevaliduje medicínský rozsah. String nemusí podporovat tento formát a může vyvolat výjimku.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-f934a70877c598b8"></a>
### `objem_dne_r17`

**ID:** `SYMBOL-f934a70877c598b8` · **Umístění:** `backend/routers/report_html.py:2705`

```python
objem_dne_r17(n, unit: str) -> str
```

Připojí český tvar jednotky k počtu podkladových záznamů zdroje.

**Vstupy, výsledek, účinky a meze:** Prázdná unit vrátí jen původní n jako text. Tvar 5 z tvar_cz_r17 používá jednotku beze změny, pro 1 a 2–4 hledá tvary v _OBJEM_TVARY_R17: vzorky tepu, vzorky tepu z telefonu a minutové vzorky. Neznámá jednotka při 1–4 se vypíše jednotka: n. Samotné číslo nepřevádí do desetinného locale; záporná hodnota může dostat tvar podle absolutní velikosti z helperu. Nejde o počítání záznamů nebo potvrzení jejich úplnosti.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-4e54f3832e156b0f"></a>
### `tbr_bazal_text_r17`

**ID:** `SYMBOL-4e54f3832e156b0f` · **Umístění:** `backend/routers/report_html.py:2734`

```python
tbr_bazal_text_r17(text: str, noc_tbr) -> str
```

Zpřesní již hotový popisek nočního TBR na jedno desetinné místo.

**Vstupy, výsledek, účinky a meze:** Bez textu nebo při nečíselném `noc_tbr` vrátí text beze změny. Spočítá celočíselný formát `noc_tbr` a hledá buď český fragment mezera N % času, nebo anglický mezera N% of the night. Nahradí pouze první nalezený výskyt. Česká větev používá `_cislo_cz_d73`; anglická větev nově také formátuje přes číselný kontext, takže uvnitř rendereru s `locale` mimo `cs` zachová tečku, zatímco přímé volání bez nastavené anglické větve může zdědit výchozí českou čárku. Není to výpočet TBR ani obecný překladač celého odstavce. Nesouvisející řetězec se nemění a vstupní číslo se neukládá.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-311591c41c203a37"></a>
### `nejnovejsi_r17`

**ID:** `SYMBOL-311591c41c203a37` · **Umístění:** `backend/routers/report_html.py:2750`

```python
nejnovejsi_r17(items, limit: int) -> list
```

Vybere konec dodané posloupnosti pro omezenou tabulku reportu.

**Vstupy, výsledek, účinky a meze:** Převede items nebo prázdno na nový list. Při délce nejvýše limit vrátí celý seznam, jinak items[-limit:]. Sám podle času netřídí; označení nejnovější závisí na správném pořadí od volajícího. Aktuální přímé hovory mají limit 15 pro záchranné události a 20 pro hypo/TAR. Nevaliduje limit: 0 kvůli [-0:] vrátí vše, záporný limit jiný řez. Tyto mezní sondy nejsou doklad nynějšího volání s neplatným limitem.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-d6641df0c63768c7"></a>
### `oriznuto_r17`

**ID:** `SYMBOL-d6641df0c63768c7` · **Umístění:** `backend/routers/report_html.py:2756`

```python
oriznuto_r17(zobrazeno: int, celkem: int, popisek: str='') -> str
```

Vytvoří oznámení o vynechaných starších řádcích tabulky.

**Vstupy, výsledek, účinky a meze:** Pokud celkem není int nebo není větší než zobrazeno, vrátí prázdno. Jinak HTML s popiskem Zobrazeno X z Y (nejnovejsi). Sám neřeže ani netřídí data, takže zobrazeno/celkem musí dodat správně volající. Popisek vkládá bez escapování, je určen pro interní fragment. Float počet 21.0 nevyvolá zprávu. Nejde o počet chybějících měření, ale omezení rozsahu zobrazení.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-41b7be3fbf8ee084"></a>
### `_hm_ctverec_d75`

**ID:** `SYMBOL-41b7be3fbf8ee084` · **Umístění:** `backend/routers/report_html.py:2859`

```python
_hm_ctverec_d75(barva: str, popis: str) -> str
```

Složí značku barevného čtverce a jeho popisku do legendy.

**Vstupy, výsledek, účinky a meze:** Vrací HTML span s předanou barvou v inline CSS a popisem za čtvercem. Barva i popis se vkládají přímo jako důvěryhodné interní konstanty/fragmenty; helper neslouží k sanitizaci volného uživatelského vstupu. Nevybírá hranici barev ani nehodnotí průměr nebo SD. Volají dvě legendy heatmap.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-0e5103546ec2b116"></a>
### `lab_hodnota_bunka_d76`

**ID:** `SYMBOL-0e5103546ec2b116` · **Umístění:** `backend/routers/report_html.py:2926`

```python
lab_hodnota_bunka_d76(val_txt: str, join: str, unit: str, flag, ref_source) -> str
```

Složí laboratorní hodnotu s jednotkou a případnou šipkou podle reference laboratoře.

**Vstupy, výsledek, účinky a meze:** Spojí val_txt, join a unit. Červený tučný span a šipku nahoru/dolů přidá jen při přesném ref_source=lab a flag high/low. Jiný zdroj nebo flag vrátí základní text. Neurčuje referenční mez, nesrovnává výsledek s číslem a neinterpretuje diagnózu. Nula v dodaném textu se zachová. Všechny části jsou předformátované interní fragmenty, zde bez obecné sanitizace.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-b0a1a83f82a2af74"></a>
### `_rozmezi_cz_d66`

**ID:** `SYMBOL-b0a1a83f82a2af74` · **Umístění:** `backend/routers/report_html.py:2937`

```python
_rozmezi_cz_d66(lo, hi, des: int=1) -> str
```

Vypíše dvě číselné meze s pevnou přesností a kontextovým oddělovačem.

**Vstupy, výsledek, účinky a meze:** float(lo) a float(hi) formátuje na des desetinných míst, spojí HTML entitou en dash a předá _carka_d89. Na rozdíl od _cislo_cz nemaže koncové nuly; des=0 tak 40–60 zachová. Nevaliduje pořadí, klinický význam či finite hodnotu. Používají popisky rozmezí v rendereru.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-f9b0229eb7f7c111"></a>
### `hypo_souvislost_detail`

**ID:** `SYMBOL-f9b0229eb7f7c111` · **Umístění:** `backend/routers/report_html.py:2955`

```python
hypo_souvislost_detail(e: dict) -> str
```

Vypíše dostupné záznamové souvislosti jedné hypoglykemické epizody.

**Vstupy, výsledek, účinky a meze:** V e.souvislost přijímá pouze dict, jinak prázdno. Nenulové ve smyslu is not None korekce_2h_u má přednost před agregovaným davky_2h_u; při korekci může doplnit glykemie_pri_korekci. Jidlo_h_pred vypíše při dostupnosti a hodnotě nejvýše 24, včetně rovnosti. Samostatné m241_cgm_rise při is not None přidá vzestup 2–4 h před epizodou. Nula je zobrazitelný údaj, chybějící pole se nepřemění na nulu. Spojuje středníkem. Nic z toho neurčuje kauzalitu, nepáruje události a nepřepočítává detektor; čísla očekává převoditelná formatterem.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-e0f70619211d3fde"></a>
### `isf_odhad_pro_report`

**ID:** `SYMBOL-e0f70619211d3fde` · **Umístění:** `backend/routers/report_html.py:3003`

```python
isf_odhad_pro_report(odhad) -> dict
```

Převede původní výsledek odhadu ISF na strukturu pro renderer.

**Vstupy, výsledek, účinky a meze:** Z IsfOdhad vezme čas přes isoformat, okno_dni, konstanty minima bloku/dne a všechny bloky v pořadí isf_service.BLOKY. Každému přidá jméno a hodiny z TIME_BLOCKS a převedenou úroveň _u; navíc celodenní úroveň. Nepočítá nový medián ani použitelnost. Současné hodiny jsou noc 0–6, ráno 6–12, odpoledne 12–18 a večer 18–24, minima 5/10 podle služby. Chybějící povinný blok vyvolá KeyError. Původní dataclasses i konstanty byly při testu použity se smyšlenými čísly, samotný odhad_isf se zde nevykonával.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-001604303629fc3f"></a>
### `isf_odhad_pro_report._u`

**ID:** `SYMBOL-001604303629fc3f` · **Umístění:** `backend/routers/report_html.py:3012`

```python
_u(u) -> dict
```

Zachová jednu úroveň ISF v serializovatelném slovníku.

**Vstupy, výsledek, účinky a meze:** Přebírá isf, pocet_korekci a min_korekci, pouzitelny převádí bool a rozsah na list, pokud je truthy, jinak None. Nevypočítává žádný údaj znovu a neodstraňuje hodnotu isf jen kvůli pouzitelny=False. None zůstává neznámým údajem; počet nula je samostatný stav. Volá vnější adaptér pro všechny bloky i den. Vstup musí mít požadované atributy.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-5b975c2a3b75a483"></a>
### `json_for_script`

**ID:** `SYMBOL-5b975c2a3b75a483` · **Umístění:** `backend/routers/report_html.py:3035`

```python
json_for_script(obj) -> str
```

Serializuje datový objekt pro vložení do obsahu script bez doslovného ukončovacího tagu.

**Vstupy, výsledek, účinky a meze:** Volá json.dumps s výchozími parametry a každý znak < nahrazuje literálem backslash-u003c. Řetězec \</script> tak nemůže doslovně ukončit HTML script; po JSON dekódování je hodnota stejná. Výchozí ensure_ascii také escapuje diakritiku. Není sanitizer libovolného JavaScriptu, URL ani schématu dat. Výchozí allow_nan zůstává zapnuté, tedy NaN/Infinity nejsou přísný standardní JSON. Neznámý serializovaný typ vyvolá TypeError. Používá vložená data grafů.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-23bfe2918c82b04d"></a>
### `vynechana_jidla_pokryti_html`

**ID:** `SYMBOL-23bfe2918c82b04d` · **Umístění:** `backend/routers/report_html.py:3044`

```python
vynechana_jidla_pokryti_html(pocet) -> str
```

Vysvětlí počet jídel vyřazených ze srovnání kvůli pokrytí senzorem.

**Vstupy, výsledek, účinky a meze:** Převede int(pocet or 0); TypeError/ValueError a počet≤0 vedou k prázdnému textu. Pro 1, 2–4 a ostatní kladné počty vybírá tvar slova a vloží aktuální MIN_POKRYTI_SROVNANI_PCT z meal_auc_service, nyní 70 %. Desetinný pocet truncuje; není to jeho validátor. Šedý informační blok říká, že taková jídla nelze porovnat, nikoli že měla dobrý průběh. Helper nevybírá jídla a nepočítá pokrytí; pravidlo AUC má vlastní výpočtovou kartu.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-efc72c1feee9698e"></a>
### `hypo_duration_label`

**ID:** `SYMBOL-efc72c1feee9698e` · **Umístění:** `backend/routers/report_html.py:3071`

```python
hypo_duration_label(event: dict) -> str
```

Rozliší délku epizody od její pozorované dolní meze.

**Vstupy, výsledek, účinky a meze:** duration_min se čte s defaultem 0. ongoing_at_data_end is True má přednost a vrací ≥ N min (konec mimo data). Jinak konec_pozorovan is False vrací ≥ N min (konec nepozorovan). Ostatní větev vypíše Nm. Hodnotu escapuje. Boolean podmínky používají identitu: integer 1 není True a 0 není False. Chybějící duration_min dává 0m, výslovné None prázdnou hodnotu před m; helper sám nevaliduje konzistenci payloadu. Neprovádí detekci epizody ani léčebné doporučení.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-6e3ead1568d00e13"></a>
### `zotaveni_bunka_text`

**ID:** `SYMBOL-6e3ead1568d00e13` · **Umístění:** `backend/routers/report_html.py:3091`

```python
zotaveni_bunka_text(event: dict) -> str
```

Zobrazí dobu zotavení nebo přesný důvod nedostupnosti.

**Vstupy, výsledek, účinky a meze:** Při zotaveni_min is not None vždy vypíše escapovanou hodnotu a min, včetně skutečné nuly. Teprve jinak konec_pozorovan is False dává bez konce v datech, zbytek pomlčku. Nepoužívá legacy recovery_time_min. Při rozporném vstupu s číselným zotaveni_min a False má podle pořadí kódu přednost číslo; konzistenci musí zajistit původní detektor. Žádná barevná či klinická klasifikace doby a žádný přepočet od podání sacharidů.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-01d58667cf3bb286"></a>
### `_zotaveni_bunka_styl`

**ID:** `SYMBOL-01d58667cf3bb286` · **Umístění:** `backend/routers/report_html.py:3107`

```python
_zotaveni_bunka_styl(event: dict) -> str
```

Přidá šedý styl pouze při nedostupné době zotavení.

**Vstupy, výsledek, účinky a meze:** Vrací prázdný řetězec při zotaveni_min is not None, jinak style s barvou #888. Nula je známá hodnota a zůstává bez dodatečného stylu. Nehodnotí dlouhé zotavení jako červené a nečte konec_pozorovan. Volá buňka reportové tabulky; stylistický stav není medicínské doporučení.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-0613e708033657d2"></a>
### `davka_tvar_d45`

**ID:** `SYMBOL-0613e708033657d2` · **Umístění:** `backend/routers/report_html.py:3222`

```python
davka_tvar_d45(n: int) -> str
```

Vybere jednoduchý český tvar slova dávka pro počet.

**Vstupy, výsledek, účinky a meze:** n==1 → davka, 2≤n≤4 → davky, jinak davek. Neprovádí validaci integeru, absolutní hodnotu nebo překlad; anotace n:int sama neomezuje vstup za běhu. Používá věta o počtu dávek se známým IOB. Nemění číselný počet ani dostatečnost dat.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-04be471b6322965a"></a>
### `_fmt_cil_d21`

**ID:** `SYMBOL-04be471b6322965a` · **Umístění:** `backend/routers/report_html.py:3279`

```python
_fmt_cil_d21(cil: float) -> str
```

Vypíše číselný cíl bez zbytečných nul v jazyce reportu.

**Vstupy, výsledek, účinky a meze:** Použije formát :g na cil a pak _carka_d89. Například 0.5 → 0,5 v češtině. Nevybírá práh pro věk nebo metriku, nepřidává procento a neporovnává naměřený výsledek. Tyto kroky dělá volající cil_pod_3_9_text_d21. Není totožný s _cislo_cz rstrip větví.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).

<a id="symbol-28cbd51eb399ca9a"></a>
### `_hypo_okno_label`

**ID:** `SYMBOL-28cbd51eb399ca9a` · **Umístění:** `backend/routers/report_html.py:3465`

```python
_hypo_okno_label(e: dict) -> str
```

Složí označení úrovně a denního okna epizody.

**Vstupy, výsledek, účinky a meze:** Level přesně porovnaný s 2 dává L2, jiné/missing L1. Truthy nocturnal má přednost před pozdni_vecer, potom Den. Truthy pres_pulnoc přidá závorku přes půlnoc. Žádné timestampy nebo glykémie zde nevyhodnocuje; přebírá flagy upstream. Chybějící data tak dostanou L1 Den jako formátovací fallback, nikoli nově prokázanou klasifikaci.

**Souvislosti:** [Čísla a chybějící údaje](../../technika/report-popisky.md), [jazyk reportu](../../technika/jazyk-reportu.md), [ISF](../../medicina/isf.md), [AUC jídel](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-popisky).
