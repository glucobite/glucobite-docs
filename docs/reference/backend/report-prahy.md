# Prahy a trend uložených reportů — reference

[Reference](../README.md) · [Barvy a cíle](../../medicina/report-prahy.md) · [Snímky reportů](../../technika/report-snimky.md)

20 významových definic, 166 Python kontrol a 49 kontrol původní JavaScriptové heatmapy. Skutečný Fernet se smyšleným klíčem v paměti, explicitní nosič citace a DOM. Žádná pacientská data, prohlížeč ani celý medicínský report.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-ee16664b156861bc"></a>
### `_snap_arrow`

**ID:** `SYMBOL-ee16664b156861bc` · **Umístění:** `backend/routers/report_html.py:2029`

```python
_snap_arrow(curr, prev, higher_is_better: bool=True, threshold: float=0.5, neutral: bool=False) -> str
```

Vypíše směr a velikost rozdílu dvou metrik uložených reportů.

**Vstupy, výsledek, účinky a meze:** Při curr nebo prev=None vrací prázdno. Jinak počítá curr−prev. Absolutní rozdíl menší než threshold (výchozí 0,5) dává šedou vodorovnou šipku bez čísla; na hranici a výše směr a delta na jedno desetinné místo. Kladná delta dostane ručně prefix `+`, záporná nese `-` z číselné hodnoty a číslo prochází `_cislo_cz_d73`; v českém číselném kontextu proto používá desetinnou čárku, v ostatních tečku. Neutral=True vždy znamená šedou, jinak higher_is_better určí zelenou nebo červenou. Snapshot renderer všechny šipky volá neutrálně. Jednotka delty odpovídá vstupu: TIR/CV v procentních bodech, TDD v U/den. Typ, konečnost čísla ani rozumnost prahu helper ani formátovač nevalidují; nekompatibilní typ vyvolá výjimku. Neurčuje klinickou významnost ani nemění výpočet rozdílu.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-c24a9e2005e35d53"></a>
### `_bp_delta_txt`

**ID:** `SYMBOL-c24a9e2005e35d53` · **Umístění:** `backend/routers/report_html.py:2054`

```python
_bp_delta_txt(delta: float, trend: str, locale: str='cs') -> str
```

Vypíše předem určený trend systolického tlaku, aniž zaokrouhlení skryje překročení meze.

**Vstupy, výsledek, účinky a meze:** Znaménko je + právě pro trend=rising, pro všechny ostatní řetězce −. Pracuje s abs(float(delta)), neodvozuje směr ze znaménka čísla. Pokud zaokrouhlená velikost nepřekračuje společný práh BP_TREND_THRESHOLD_MMHG=5, vypíše +>5 nebo −>5. Platnost této větve předpokládá rozhodnutí datové vrstvy z nezaokrouhleného rozdílu >5 mmHg. Celé číslo vypíše bez desetin, ostatní na jedno místo; locale s prefixem cs používá čárku, ostatní tečku. Přímý nulový nebo rozporný vstup by také dostal >5; helper není validátor trendu. _build_html jej používá pro rising/falling. Práh 5 je pravidlo projektu.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-db172642053cf77c"></a>
### `_metodika_snimku`

**ID:** `SYMBOL-db172642053cf77c` · **Umístění:** `backend/routers/report_html.py:2083`

```python
_metodika_snimku(s, m: dict)
```

Určí, zda lze uložené metriky srovnávat stejnou metodou.

**Vstupy, výsledek, účinky a meze:** Celočíselné m.metodika kromě bool má přednost, včetně jiných čísel než 1/2. Jinak použije generated_at: datetime s pásmem převede do Europe/Prague, naivní datetime vezme podle jeho data, date přijme přímo. Před 2. 10. 2026 vrací 1, v tento den None, později 2. Chybějící nebo nerozpoznatelný atribut bez year vrací None. Celý přechodový den abstinuje, protože datum samo neodliší okamžik tehdejší změny. Jde o aktivní kompatibilitu starších snímků, ne doklad přesné běhové verze. Volá renderer historie.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-57677b9574cef9b3"></a>
### `_build_snapshot_trend_section`

**ID:** `SYMBOL-57677b9574cef9b3` · **Umístění:** `backend/routers/report_html.py:2109`

```python
_build_snapshot_trend_section(snapshots: list) -> str
```

Sestaví tabulku vývoje metrik z nejméně dvou uložených reportů.

**Vstupy, výsledek, účinky a meze:** Přebírá chronologicky seřazené řádky stejného účtu a period_days od _build_report_artifact; sám neřadí, nefiltruje ani nelimituje. Dešifruje metrics přes decrypt_json, určí metodiku a porovnává bezprostředního předchůdce. Standardní TIR má barvu podle hranice 70 %, CV podle 36 %; osobní TIR a GMI jsou bez tohoto hodnocení. TIR/GMI/CV/GRI porovná jen při stejné známé metodice. Osobní TIR navíc vyžaduje známé obě meze shodné s tolerancí <0,05 mmol/L. TDD se metodickou bránou neřídí. Všechny šipky jsou neutrální. Průměr má dvě desetiny, ostatní metriky jednu, senzor žádnou; viditelný oddělovač se řídí číselným kontextem rendereru, tedy čárkou pro `cs` a tečkou pro ostatní větve. Nedostupné údaje mají pomlčku, standardní TIR navíc nelze hodnotit. Typy všech polí ani konečnost nevaliduje. Změna oddělovače nemění výběr metrik, porovnání, prahy ani zaokrouhlení. Dřívější zkouška původního rendereru s reálným Fernet a syntetickými řádky zůstává datovaným důkazem staršího těla; aktuální změna byla prověřena pouze staticky a je zvlášť spojena s převzatými výsledky Z7/Z7b.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-bd3bdf17192833c9"></a>
### `_build_snapshot_trend_section._cell`

**ID:** `SYMBOL-bd3bdf17192833c9` · **Umístění:** `backend/routers/report_html.py:2119`

```python
_cell(val, dec: int=1) -> str
```

Vypíše jednu číselnou buňku tabulky, jinak pomlčku.

**Vstupy, výsledek, účinky a meze:** Int/float formátuje pevně na `dec` desetinných míst, výchozí je jedno, a výsledek předá `_carka_d89`; český číselný kontext proto používá čárku, ostatní tečku. Ostatní typy včetně None vrací jako pomlčku. Python bool je podtřída int, proto se zde projeví jako 1,0/0,0 v českém kontextu nebo 1.0/0.0 mimo něj, na rozdíl od `_num`. NaN ani Infinity helper neodmítá. Správný vstupní typ a konečnost musí zajistit producent; sonda booleanu není dokladem takového běžného pacientského záznamu. Změna oddělovače nemění zaokrouhlení ani hodnotu.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-dba644b2813e8474"></a>
### `_build_snapshot_trend_section._num`

**ID:** `SYMBOL-dba644b2813e8474` · **Umístění:** `backend/routers/report_html.py:2123`

```python
_num(val) -> bool
```

Rozpozná int/float kromě booleanu pro TIR a osobní meze.

**Vstupy, výsledek, účinky a meze:** Vrací True pro int/float kromě bool. Nepřevádí řetězec ani nekontroluje konečnost čísla a rozsah. Používají jej standardní a osobní TIR a _limits; GMI/CV/GRI mají jiné vnitřní kontroly. Není úplným schématem snapshotu.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-1bb7843e1dfe62c3"></a>
### `_build_snapshot_trend_section._limits`

**ID:** `SYMBOL-1bb7843e1dfe62c3` · **Umístění:** `backend/routers/report_html.py:2126`

```python
_limits(mm: dict)
```

Přečte dvojici uložených osobních glykemických mezí pro srovnání.

**Vstupy, výsledek, účinky a meze:** Obě target_low/target_high musejí projít _num; pak vrátí dvojici float, jinak None. Jednotka je mmol/L. Nedoplňuje dnešní profil za historický, nekontroluje pořadí ani konečnost mezí. Chybějící meze zabrání šipce osobního TIR, nikoli zobrazení známé hodnoty nebo standardního TIR.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-1ad3d77e479fa185"></a>
### `_build_snapshot_trend_section._sipka`

**ID:** `SYMBOL-1ad3d77e479fa185` · **Umístění:** `backend/routers/report_html.py:2146`

```python
_sipka(curr, prev, higher_is_better, threshold=0.5, neutral=False, je_prvni=je_prvni, stejna_met=stejna_met)
```

Potlačí srovnání metrik, pokud chybí srovnatelná metodika.

**Vstupy, výsledek, účinky a meze:** Uzavírá je_prvni a stejna_met jako výchozí argumenty aktuální iterace. První řádek vrací prázdno. Jiná či neznámá metodika dává šedé — (jina metodika), pokud curr není None. Při stejné metodice deleguje _snap_arrow včetně prahu a neutrality. Používají standardní TIR, GMI, CV a GRI; osobní TIR má vlastní bránu mezí a TDD volá _snap_arrow přímo. Nejde o statistickou významnost.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-43890c1ef1ad88db"></a>
### `is_standard_tir_range`

**ID:** `SYMBOL-43890c1ef1ad88db` · **Umístění:** `backend/routers/report_html.py:2246`

```python
is_standard_tir_range(tir_low: float, tir_high: float) -> bool
```

Porovná osobní meze s pevným mezinárodním rozmezím reportu.

**Vstupy, výsledek, účinky a meze:** Obě meze převede na float a porovná abs(mez−standard)<0,05 mmol/L proti pevným 3,9/10,0. Obě podmínky musejí platit. Jde o toleranci zobrazení, ne záruku rovnosti procent TIR. Binární čísla na nominální hranici odliší 3,85 od 3,95: první přijme, druhou odmítne. Před porovnáním nezaokrouhluje, neplatné typy vyvolají výjimku, NaN neprojde. Používají poznámka a další místa rendereru rozlišující osobní a standardní hodnocení.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-d7d66fe786673994"></a>
### `build_tir_scale_note`

**ID:** `SYMBOL-d7d66fe786673994` · **Umístění:** `backend/routers/report_html.py:2252`

```python
build_tir_scale_note(*, tir_patient: float, tir_low: float, tir_high: float, tir_std: float | None, cgm_readings: int | None=None) -> str
```

Vysvětlí hlavní osobní a vedlejší standardní TIR.

**Vstupy, výsledek, účinky a meze:** Prázdno vrací jen při `tir_std=None` nebo `cgm_readings==0`. Neznámý počet čtení sám zprávu neskrývá, známých 0 % zůstává údajem. Přes `is_standard_tir_range` vybere text o shodných či jiných mezích; samotná procenta neporovnává. Přebírá obě metriky, nic nepřepočítává. Osobní meze/TIR formátuje na jedno desetinné místo přes dosavadní lokalizovaný helper; standardní TIR nyní prochází `_cislo_cz_raw_be4`, takže v českém kontextu změní desetinnou tečku čistě číselného `float` nebo řetězce na čárku, zatímco celé číslo, None, text s jednotkou nebo nečeský kontext ponechá. Pozadí je neutrální. Věta o shodných číslech předpokládá konzistentní data od producenta; tolerance mezí není matematickou zárukou stejného podílu. Helper nevaliduje konečnost a změna typografie nemění TIR ani meze. Deklarovanou vazbu na wellness je nutné číst spolu s kartou skutečného skóre.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-d360486df4483ce8"></a>
### `_tir_barva_d72`

**ID:** `SYMBOL-d360486df4483ce8` · **Umístění:** `backend/routers/report_html.py:2592`

```python
_tir_barva_d72(tir) -> str
```

Vrátí barvu standardního TIR podle jediného prahu aplikace.

**Vstupy, výsledek, účinky a meze:** Při tir>=70 % vrací #2E7D32, jinak #F9A825. Nemá samostatný stupeň 50 % ani červenou. Porovnání předchází následnému formátování. Helper nezná osobní meze, počet dat nebo věk; použitelnost a standardní význam zajistí volající. None vyvolá TypeError, NaN přejde do žluté. Přesná rovnost 70 splňuje programovou podmínku. Rozdíl oproti >70 v tabulkách L4-01/L4-20 je FIND609; tato karta jej nevydává za doslovné převzetí doporučení.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-a6014fef85a58464"></a>
### `_tir_stitek_d72`

**ID:** `SYMBOL-a6014fef85a58464` · **Umístění:** `backend/routers/report_html.py:2597`

```python
_tir_stitek_d72(tir, ikona: bool=True) -> str
```

Vypíše slovní výsledek stejné podmínky TIR jako barva.

**Vstupy, výsledek, účinky a meze:** Při tir>=70 vypíše Splnuje cil ≥70 %, jinak Nesplnuje cil ≥70 %. Ikona=True přidá check/cross, False je vynechá. Číslo pochází z TIR_CIL_PCT_D72 a stojí mimo překládaný fragment. Nepřidává jiný věkový cíl ani bránu kvality dat; bez použitelné hodnoty jej renderer nemá volat. Výsledek popisuje programový práh, ne individuální posouzení celého zdravotního stavu.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-772a886599399ec3"></a>
### `heatmapa_rizika_zluta_d73`

**ID:** `SYMBOL-772a886599399ec3` · **Umístění:** `backend/routers/report_html.py:2777`

```python
heatmapa_rizika_zluta_d73(tar_pct, tar_prah_bunky) -> bool
```

Rozhodne, zda se má v rizikové heatmapě zvýraznit známý TAR.

**Vstupy, výsledek, účinky a meze:** None pro podíl nebo horní mez vrací False. Pokud abs(float(tar_prah_bunky)−10)>=0,05 mmol/L, také vrátí False, protože podíl neodpovídá standardnímu TAR. Jinak podíl >=25 % ze společné tabulky dává True. Nepočítá procenta, časové váhy ani kvalitu dat; v celkovém výběru barvy má hypo větev volajícího přednost. False není klinické potvrzení splnění cíle. Chybné typy se šíří; explicitní NaN mez může projít porovnáním, proto helper není validátor konečnosti čísla.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-9e9df5950d17dd1a"></a>
### `hm_prumer_barva_d75`

**ID:** `SYMBOL-9e9df5950d17dd1a` · **Umístění:** `backend/routers/report_html.py:2835`

```python
hm_prumer_barva_d75(v) -> str
```

Přiřadí barvu známému průměru glykémie v buňce heatmapy.

**Vstupy, výsledek, účinky a meze:** None vrací šedou #e5e7eb. Jinak float(v): <3,9 červená #dc2626; 3,9 až 10 včetně zelená #22c55e; >10 až 13,9 včetně oranžová #f97316; >13,9 červená #ef4444. Jednotka mmol/L, pevné standardní meze, nikoli profilové. Barva průměru neprokazuje četnost ani trvání hypa. NaN přejde do poslední barvy, neplatný řetězec vyvolá ValueError. Citace odborných pásem sama nevaliduje interpretaci průměru jako epizody.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-8fbaccee8b55ec9d"></a>
### `hm_sd_barva_d75`

**ID:** `SYMBOL-8fbaccee8b55ec9d` · **Umístění:** `backend/routers/report_html.py:2849`

```python
hm_sd_barva_d75(v) -> str
```

Přiřadí neutrální odstín rozptylu glykémie v heatmapě.

**Vstupy, výsledek, účinky a meze:** None znamená šedou bez dat. Jinak float(v) proti ostrým horním mezím 0,5/1/1,5/2 mmol/L; rovnost přechází do dalšího tmavšího odstínu, poslední větev je ≥2. Barvy jsou #ECEFF1, #CFD8DC, #90A4AE, #607D8B, #37474F. Prahy dělí vizuální škálu, nejsou klinickými kategoriemi bezpečné/rizikové. Nevaliduje konečnost ani záporné SD; NaN přejde do posledního odstínu, neplatný řetězec vyvolá ValueError.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-2aec1798c45f63e4"></a>
### `hm_legenda_prumer_d75`

**ID:** `SYMBOL-2aec1798c45f63e4` · **Umístění:** `backend/routers/report_html.py:2865`

```python
hm_legenda_prumer_d75() -> str
```

Vytvoří legendu čtyř pásem průměrné glykémie a stavu bez dat.

**Vstupy, výsledek, účinky a meze:** Použije pevné meze 3,9/10 a 13,9, společné barvy, _cislo_cz_d73 podle jazykové ContextVar a _hm_ctverec_d75. Doplní mmol/L a citaci L4-01. Popisky intervalů samy nezapisují všechny otevřené a uzavřené hrany; přesné porovnání je v hm_prumer_barva_d75. Citace pásem není validací jednotlivé barvy ani celého algoritmu.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-e7238ebc2f00dbea"></a>
### `hm_legenda_sd_d75`

**ID:** `SYMBOL-e7238ebc2f00dbea` · **Umístění:** `backend/routers/report_html.py:2879`

```python
hm_legenda_sd_d75() -> str
```

Vytvoří legendu neutrální škály SD.

**Vstupy, výsledek, účinky a meze:** Z HM_SD_HRANICE_D75 sestaví popisky <0,5, 0,5–1, 1–1,5, 1,5–2, ≥2 a bez dat. Desetinnou značku přebírá z ContextVar. Použije odpovídající odstíny a původní čtvercový helper. Nepřidává hodnocení stabilní/vysoké riziko ani klinickou citaci těchto vlastních vizuálních prahů. Jednotku mmol/L nese kontext heatmapy.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-f0d7c0d498c87a27"></a>
### `procento_pod_prahem_cervene_b207`

**ID:** `SYMBOL-f0d7c0d498c87a27` · **Umístění:** `backend/routers/report_html.py:3244`

```python
procento_pod_prahem_cervene_b207(metrika: str, hodnota, *, senior: bool=False) -> bool
```

Porovná známé procento s centrálním prahem reportu.

**Vstupy, výsledek, účinky a meze:** None vrací False ještě před hledáním klíče. Pro pod_3_9 vybere 4 %, nebo 1 % při senior=True. Jiný klíč hledá přímo v SEMAFOR_PRAHY_B207: pod_3_0=1, nad_13_9=5, nad_10_0=25. Vrací float(hodnota)>=prah. Název neomezuje argument jen na hypo; neznámý klíč s dostupnou hodnotou vyvolá KeyError. Text a barva sdílejí práh, bez oranžové mezivrstvy. Neprovádí klinické zařazení seniora ani počítání epizod. Známá nula a None nejsou stejný údaj, byť predikát v obou případech může vrátit False.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-dee3fdbe3bb84bb6"></a>
### `cil_pod_3_9_d21`

**ID:** `SYMBOL-dee3fdbe3bb84bb6` · **Umístění:** `backend/routers/report_html.py:3267`

```python
cil_pod_3_9_d21(*, senior: bool=False) -> float
```

Vrátí programovou hranici cíle TBR pod 3,9 mmol/L.

**Vstupy, výsledek, účinky a meze:** Vrátí float ze společné tabulky: běžně 4 %, při senior=True 1 %. V rendereru příznak pochází z user_profile.age_group, kterou export odvozuje od věku ≥65. Původní věkový selector byl zkoušen také pro hranici 65 a chybějící věk. Jde o rozhodnutí projektu od 65 let, nikoli automatickou klasifikaci zdravotního stavu podle ADA. Pediatrická větev má zde stejné číslo 4; karta jej nevydává za odborně schválený dětský cíl.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).

<a id="symbol-2a340a0680b1a77d"></a>
### `cil_pod_3_9_text_d21`

**ID:** `SYMBOL-2a340a0680b1a77d` · **Umístění:** `backend/routers/report_html.py:3284`

```python
cil_pod_3_9_text_d21(*, senior: bool=False, velke: bool=False, v_zavorce: bool=False) -> str
```

Vypíše cíl TBR ze stejné tabulky jako jeho barevné srovnání.

**Vstupy, výsledek, účinky a meze:** cil_pod_3_9_d21 poskytne 4 nebo 1 a _fmt_cil_d21 číslo zobrazí bez nepotřebné desetiny. Velke řídí Cil/cil. Senior přidá (od 65 let), nebo čárku a od 65 let při v_zavorce=True, aby nevznikla vnořená závorka. Výstup používá HTML entitu pro < a procenta. Neprovádí druhý výpočet ani klinickou volbu cíle, pouze přečte stejné pravidlo jako KPI.

**Souvislosti:** [Výpočetní karta barev a prahů](../../medicina/report-prahy.md), [srovnatelnost snímků](../../technika/report-snimky.md), [životní cyklus reportu](../../technika/reporty.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-prahy).
