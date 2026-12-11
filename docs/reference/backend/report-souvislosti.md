# Souvislosti v reportu — reference funkcí

[Reference](../README.md) · [Souvislý výklad](../../medicina/report-souvislosti.md)

12 reportových helperů a 3 exportové funkce; 137 kontrol původních těl a vybraných podmínek volajícího. Žádný celý renderer, klinický detektor ani databáze.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.


**Platnost popsaných částí export_report:** celý rozdíl zdroje porovnán 23. října. Přidán již dříve ověřený helper veřejné adresy a jeho jediné volání při sestavení odkazu; zbytek AST shodný. Aktuální otisk má všech 15 dosavadních karet. Soubor obsahuje 264 definic, z nichž 249 stále čeká na vlastní významový výklad. Toto není dokončení celé datové vrstvy reportu. [Rozsah kontroly](../../vyvoj/overeni-dokumentace.md#overeni-export-report-adresa-20261023).

## Modul `backend/routers/report_html.py`

<a id="symbol-87bd77e0f674fe06"></a>
### `stacking_definice_r16`

**ID:** `SYMBOL-87bd77e0f674fe06` · **Umístění:** `backend/routers/report_html.py:2764`

```python
stacking_definice_r16(prah_u) -> str
```

Vysvětlí další dávku při zbývajícím účinku inzulinu s konkrétní hranicí.

**Vstupy, výsledek, účinky a meze:** prah_u je již vypočtený práh v U; helper jej neodvozuje. Věta říká přísné překročení, desetinu průměrné rapid TDD a minimum 1,5 U. Čísla formátuje _cislo_cz_d73 podle ContextVar. Dva současné průchody _build_html připojují citaci L2-23, model IOB a kontext; tento helper sám citaci nemá. Nevybírá dávky ani neověřuje IOB. Obecný zdroj o kumulaci účinku nedokládá vlastní práh 1,5 U/10 % ani klinickou validaci detektoru.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-6514aac3c6b81257"></a>
### `stacking_jmenovatel_text`

**ID:** `SYMBOL-6514aac3c6b81257` · **Umístění:** `backend/routers/report_html.py:3170`

```python
stacking_jmenovatel_text(stats: dict) -> str
```

Ukáže, z kolika hodnotitelných dávek vzniklo procento a u kolika IOB chybí.

**Vstupy, výsledek, účinky a meze:** Ze stats čte doses_with_iob; None nebo chybějící n znamená prázdný text, nikoli nulu. Při známém n převede n/k/m přes int a vytvoří k z n dávek, u m neznámý. Chybějící nebo nepravdivé k a m se stanou 0. Procento nepočítá, nekontroluje k<=n ani minimum 20. Nečíselné počty mohou vyvolat ValueError/TypeError. _build_html výsledek sdílí mezi procentní kartou, insightem a pravidlem; výsledek nepopisuje jmenovatel všech dávek včetně neznámých.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-917f49c78060a834"></a>
### `stacking_dost_dat_d22`

**ID:** `SYMBOL-917f49c78060a834` · **Umístění:** `backend/routers/report_html.py:3183`

```python
stacking_dost_dat_d22(stats: dict) -> bool
```

Rozhodne, zda známý počet dávek dovolí běžné procentní zobrazení stackingu.

**Vstupy, výsledek, účinky a meze:** Líně načte STACKING_MIN_ZNAMYCH_DAVEK=20 z export_report. Chybějící/None doses_with_iob vrátí False; jinak porovná int(n)>=20. Desetinné počty se zkrátí převodem, vadný řetězec selže. Neověřuje has_data ani procento; ty přidávají volající. Stejná brána omezuje procentní kartu, běžný insight i pravidlo, poslední dva navíc vyžadují podíl>20 %. Minimum je pragmatické pravidlo projektu, ne klinický konsenzus.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-586e949e71b6e2fb"></a>
### `stacking_malo_dat_text_d22`

**ID:** `SYMBOL-586e949e71b6e2fb` · **Umístění:** `backend/routers/report_html.py:3196`

```python
stacking_malo_dat_text_d22(stats: dict) -> str
```

Vysvětlí nedostatečný nebo neznámý počet dávek místo zavádějícího procenta.

**Vstupy, výsledek, účinky a meze:** Ze stats čte známý a neznámý počet; None u známého píše výslovně chybějící údaj, None u neznámého doplněk vynechá. Čtyři kombinace přítomnosti počtů vždy uvádějí minimum>=20 ze sdílené konstanty. U známého čísla volá davka_tvar_d45 pro 1/2–4/ostatní. Nevybírá svou větev podle n<20; správný výběr musí zajistit _build_html. Nemění slovník, nepřipojuje citaci, hodnotící barvu ani nový počet.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-6334d23d13048270"></a>
### `stacking_jen_nezname_d33`

**ID:** `SYMBOL-6334d23d13048270` · **Umístění:** `backend/routers/report_html.py:3233`

```python
stacking_jen_nezname_d33(stats: dict) -> bool
```

Udrží informační sekci viditelnou, když chybí běžný výsledek a existují dávky s neznámým IOB.

**Vstupy, výsledek, účinky a meze:** Při pravdivém has_data vrací False, jinak int(doses_unknown_iob or 0)>0. Samostatně netestuje doses_with_iob==0: spoléhá na konzistentní payload. _build_html volá helper až ve větvi elif po běžné has_data sekci a vypíše málo dat bez procenta, tabulky a dalších běžných částí. None/prázdný slovník odpovídají False. Nejde o opravu nebo doplnění samotných dat.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-b6a39828f334c262"></a>
### `correlation_strength_label`

**ID:** `SYMBOL-b6a39828f334c262` · **Umístění:** `backend/routers/report_html.py:3296`

```python
correlation_strength_label(r: float) -> str
```

Převede absolutní velikost bodové korelace na popisný štítek.

**Vstupy, výsledek, účinky a meze:** Z abs(float(r)): <=0,3 velmi slabá, <=0,5 slabá, <=0,7 střední, jinak silná. Znaménko nezahrnuje, n ani interval nepřijímá a p-hodnotu nepočítá. _build_html jej používá u posledního jídla a noční glykémie; směr doplní podle znaménka r a přidá upozornění na pouhou souvislost. Přesně 0,3/0,5/0,7 patří do nižšího pásma, na rozdíl od sila_korelace. Chyby převodu nejsou zde zachyceny a konečnost není validována.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-bba2fbe75de23b01"></a>
### `correlation_direction_label`

**ID:** `SYMBOL-bba2fbe75de23b01` · **Umístění:** `backend/routers/report_html.py:3315`

```python
correlation_direction_label(r: float) -> str
```

Vrátí slovo pro kladný, záporný nebo nulový směr korelace.

**Vstupy, výsledek, účinky a meze:** float(r)>0 dává kladná, <0 záporná, jinak žádná. Neurčuje sílu, interval nebo významnost; _build_html jej kombinuje s předanou silou a případným intervalem v korelační tabulce. Nulový směr není náhradou za chybějící r. Vadné převody propagují výjimku; NaN se neodmítá a spadne do poslední větve.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-e8165430461306e6"></a>
### `korelace_s_intervalem_text`

**ID:** `SYMBOL-e8165430461306e6` · **Umístění:** `backend/routers/report_html.py:3326`

```python
korelace_s_intervalem_text(k: dict, *, jednotka: str='dni') -> str
```

Sestaví krátký číselný text korelace, intervalu a počtu párů.

**Vstupy, výsledek, účinky a meze:** `k` musí obsahovat číselné `r` typu int/float, jinak vrátí prázdný text; bool je na této hranici také číselný. Oba konce intervalu musí být int/float, jinak interval vynechá. `r` a meze nyní procházejí `_cislo_cz_znam_be4`: mají znaménko a dvě desetiny, v českém číselném kontextu s čárkou a v ostatních s tečkou. `n` je `int(n or 0)`; jednotka přesně `weeks` znamená týdny, jinak dny. Neznámá/chybějící `sila` má text zatím nejisté. Volají jej box sledovaných souvislostí, ranní vzestup a stres. Nepočítá korelaci, nemění interval ani nefiltruje kvalitu dat; nový formátovač navíc sám neodmítá NaN/Infinity.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-c7933c72052f5a08"></a>
### `korelace_z_r_n_r14`

**ID:** `SYMBOL-c7933c72052f5a08` · **Umístění:** `backend/routers/report_html.py:3341`

```python
korelace_z_r_n_r14(r, n) -> dict | None
```

Doplní interval a slovní sílu k již hotovému r a počtu párů.

**Vstupy, výsledek, účinky a meze:** r mimo int/float nebo bool vrací None. n zkouší int(n or 0), TypeError/ValueError nahradí 0. Pro n<=3 zachová r, n a neznámý interval se silou zatím nejisté; nad 3 volá původní interval_korelace a sila_korelace. Vrací nezaokrouhlené meze, nepočítá r z původních párů a nevyžaduje n>=30. Používá se u spánku a kroků; pokud dostane zaokrouhlené r, přesnost nemůže obnovit. Není to validátor rozsahu/konečnosti r.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-9ae557dab1200d33"></a>
### `korelace_veta_r14`

**ID:** `SYMBOL-9ae557dab1200d33` · **Umístění:** `backend/routers/report_html.py:3364`

```python
korelace_veta_r14(k: dict, *, jednotka: str, veta_nizsi: str, veta_vyssi: str) -> str
```

Vybere číselnou nejistou větu nebo dodanou směrovou formulaci.

**Vstupy, výsledek, účinky a meze:** Přijme slovník s r/n/ci/sila a texty jednotka, veta_nizsi, veta_vyssi. Neznámé meze vynechá, přítomné převede float; čísla mají znaménko, dvě desetiny a aktuální oddělovač. Při chybějící síle, přesně zatim_nejiste nebo r==0 ukáže jen číselný základ. Jinak vybere nižší/vyšší podle znaménka a připojí základ. Není zde minimum 30, přepočet síly nebo kontrola souladu intervalu. Neznámý neprázdný kód síly se zobrazí jako nejistý, ale může projít směrovou větví; jde o mez neplatného kontraktu. Textové fragmenty jsou důvěryhodné HTML, neescapují se.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-13c0b63c00de24d5"></a>
### `_korelace_sledujeme_html`

**ID:** `SYMBOL-13c0b63c00de24d5` · **Umístění:** `backend/routers/report_html.py:3385`

```python
_korelace_sledujeme_html(polozky: list) -> str
```

Vykreslí box sledovaných, zatím nejistých souvislostí.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam vrátí prázdno. Každá položka dodává icon/title/korelace; vnitřní jednotka korelace jde do korelace_s_intervalem_text. Box vysvětluje široký interval, blízkost nule nebo méně než 30 dní a připomíná, že souvislost není příčina. Sám nic z toho nekontroluje ani položky nefiltruje. _build_html mu předává jen položky patterns s pravdivým sledujeme; ostatní směruje do hlavního boxu. Tituly a ikony jsou vkládány jako interní HTML.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-aa263dfd2c8f9bbc"></a>
### `build_rebound_scale_note`

**ID:** `SYMBOL-aa263dfd2c8f9bbc` · **Umístění:** `backend/routers/report_html.py:3406`

```python
build_rebound_scale_note(rebound: dict) -> str
```

Vysvětlí vztah hlavního podílu vzestupů po hypoglykémii k osobní horní mezi.

**Vstupy, výsledek, účinky a meze:** Chybějící klíč patient_threshold_mmol vrátí prázdno, přítomné None výslovně vysvětlí chybějící profilový práh. Pravdivý příznak patient_threshold_is_intl vede k větě o shodě bez nového porovnání. Jinak chybějící rebound_rate_patient_pct znamená prázdno; 0 je platné celé procento. Vypíše předané k/m a práh v mmol/L na desetinu. Hlavní threshold_mmol bere z číselného payloadu, jinak STD_TIR_HIGH=10; nikdy tím nedosazuje osobní práh. _build_html připojí fragment k hlavní hodnotě. Procento nepřepočítává, nehodnotí riziko a důvěřuje shodě předaných počtů/příznaků.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

## Modul `backend/routers/export_report.py`

<a id="symbol-be67156765a62764"></a>
### `korelace_s_nejistotou`

**ID:** `SYMBOL-be67156765a62764` · **Umístění:** `backend/routers/export_report.py:1925`

```python
korelace_s_nejistotou(xs: list, ys: list, min_n: int=KORELACE_MIN_N_VYPOCET) -> dict
```

Spočítá Pearsonovo r, jeho interval a podmínku pro zařazení souvislosti do hlavního boxu.

**Vstupy, výsledek, účinky a meze:** xs/ys jsou již časově spárované číselné řady. n=min délek; pracuje s prefixy, při n<max(min_n,3) vrací r/ci None a nejistotu. Výchozí min_n=8, producent Oura explicitně předává 7. Nulový rozptyl vrací neznámé r. Jinak vypočte součet součinů centrovaných hodnot dělený normami, omezí r na [-1,1], uloží round(r,2). Při n>3 vypočte meze z nezaokrouhleného r, uloží je round 2, sílu ale zvolí z přesných mezí. jiste je síla!=zatim_nejiste a n>=30. Volají oura_korelace, _compute_fable_correlations._pearson, stres_tir_po_dnech a _compute_dawn_sleep_correlation. Samotná funkce nefiltruje NaN, nedopáruje čas a neřeší opakované testování nebo autokorelaci.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-1512ecf72eb48a74"></a>
### `interval_korelace`

**ID:** `SYMBOL-1512ecf72eb48a74` · **Umístění:** `backend/routers/export_report.py:1961`

```python
interval_korelace(r: float, n: int) -> tuple[float, float]
```

Vypočte meze 95% intervalu pomocí Fisherovy transformace.

**Vstupy, výsledek, účinky a meze:** Pro platné r s |r|<1 a n>3 používá atanh(r), chybu 1/sqrt(n-3) a zpětnou tanh po přičtení/odečtení 1,959964 násobku chyby. Vrací dvě nezaokrouhlená bezrozměrná float čísla. Při |r|>=1 vrací (r,r), včetně neplatného r mimo rozsah. n<=3 přímo nehlídá: n=3 vede k ZeroDivisionError, menší k ValueError. Nadřazené korelace_s_nejistotou a korelace_z_r_n_r14 hlídají malé n před voláním. Nezávislý Decimal log/exp oracle ověřil meze s tolerancí 1e-12, ne vhodnost statistických předpokladů u pacienta.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

<a id="symbol-78f387d8560de5f7"></a>
### `sila_korelace`

**ID:** `SYMBOL-78f387d8560de5f7` · **Umístění:** `backend/routers/export_report.py:1970`

```python
sila_korelace(lo: float, hi: float) -> str
```

Určí konzervativnější slovní sílu podle konce intervalu bližšího nule.

**Vstupy, výsledek, účinky a meze:** Pokud lo<=0<=hi, blízkost nule je 0; jinak min(abs(lo),abs(hi)). Od 0,7 silná, od 0,5 střední, od 0,3 slabá, jinak zatim_nejiste. Přesné hranice jsou včetně; na rozdíl od descriptive correlation_strength_label nejde o samotné r. Neověřuje pořadí, konečnost ani původ mezí a nemá vstup n. Volají jej oba korelační obaly, samostatnou hranici 30 přidává jen korelace_s_nejistotou. Pásma jsou pravidlem projektu, nikoli testem p-hodnoty.

**Souvislosti:** [Výklad pravidel a příkladů](../../medicina/report-souvislosti.md), [reporty](../../technika/reporty.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).
