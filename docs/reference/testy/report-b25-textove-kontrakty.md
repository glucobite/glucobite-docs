# Testy textových kontraktů reportu B25

**Vlastník oblasti:** vývoj / serverové reporty a jejich testy.  
**Dokumentovaný stav:** vlastní úplná četba jediného testového modulu ze 6. listopadu 2026; `source-only`, všechny ruční kontrakty jsou `NOT_EXECUTED`. Modul `test_b25_report_texty_2026_10_03.py` je dorovnaný na revizi `aae0f183f` (otisk, velikost a citace řetězců testu s diakritikou po commitu `98361b77b`; polohy definic se nezměnily).  
**Rozsah:** 27 testovacích funkcí, sedm kořenových helperů/fixture, dva vnořené helpery a jedna lambda; samostatný `LOCAL` záznam modulu není další funkcí.

[Reference](../README.md) · [Druhy důkazů a testovací prostředí](../../vyvoj/testovani.md) · [Skládání reportu](../../technika/report-skladani.md) · [Jazyk reportu](../../technika/jazyk-reportu.md)

Modul sestavuje lokální testové vstupy a kontroluje vybrané výsledky importovaných funkcí, české a anglické reportové texty a katalogové hodnoty. Stránka vysvětluje skutečné aserce a vlastní přípravu testů. Názvy funkcí ani jejich počty nejsou výsledkem běhu. Importované implementace, překladové katalogy, DB, skutečné reporty a skutečná zdravotní data se zde nečetly ani nespouštěly.

| Zdroj | Současný SHA-256 | Celý přečtený rozsah |
|---|---|---|
| `backend/tests/test_b25_report_texty_2026_10_03.py` | `d9ebcfd229796fc340edc5ec333c04e8851fd3790c343599d2a00690c570e832` | `1–501`, `27550 B` |

Historický katalog popisoval `500` řádků a descriptor `c0c35817440edc6a6c8717bebeef3b104dfe3ed399e82a4dcea949626b778136`. Existující ID jsou zachována s odděleným historickým a současným rozsahem v katalogu. Nejde o tvrzení shody historických bajtů nebo převzetí starého významového schválení; aktuální popis má vlastní omezenou zdrojovou četbu. Současná aserce na řádku `235` u položky s ID `SYMBOL-380d7479a6921761` je zahrnuta, přestože uložený historický rozsah této položky končil na `234`. Samotný rozdíl rozsahů neurčuje historii změny.

Číselné zdravotní hodnoty fixtur, číselná očekávání, časové hodnoty a slovní obsah rad či diagnostických vět zůstaly při četbě neprůhledné. Tam, kde nejsou odhalené jako bezpečný software token, je kontrakt zapsán symbolicky a navázán na přesné řádky pinovaného zdroje. Text proto dokládá operaci a typ očekávání, nikoli nezávislý výpočet těchto konstant nebo odbornou správnost formulací. Žádný výsledek `PASS` zde nevznikl.

<a id="local-pymodule-backend-tests-test-b25-report-texty-2026-10-03-py"></a>
## Modul, vstupy a lifecycle

**Existující klíč:** `LOCAL:PYMODULE:backend/tests/test_b25_report_texty_2026_10_03.py`, původ `pracovni/registry/moduly-python.json#/562`; nejde o nové kanonické ID.

Případné načtení modulu importuje pytest, standardní knihovny, překlady, reportové moduly, službu a translator. Na úrovni modulu založí `UTC`, `PRAHA`, sestaví `_CZ_MARKERS` a lokální `PAT_IN`, `ADV`, `PROFIL` a `_RADY`. Tyto objekty jsou testové podklady, nikoli aktuální údaje z provozu. Neobsahuje vlastní třídu ani explicitní databázové/HTTP volání; účinky importovaných modulů tím nejsou přezkoumány. Nechrání načtení před chybou importu, sestavení pásma nebo regulárního výrazu.

Všechny terminal testy mají implicitní výsledek `None`, žádný doménový návrat. Parametry tvoří pouze níže uvedené reportové fixture; ostatní jsou bez argumentů. Nesplněný assert vede k `AssertionError`; chyby chybějících klíčů, indexů, převodů, importovaných volání nebo čtení souboru nejsou zde zachytávány. Pouze `_render` má konkrétní `finally` pro reset locale během detekce vzorů. Vlastní helpery nejsou zahrnuty mezi 27 testovacích funkcí.

`PAT_IN`, `ADV` a `PROFIL` jsou sdílené module-level slovníky, které `_render` používá při neuvedeném override. Tato reference z těla importovaných funkcí nedokládá, že s nimi nikdy nemutují. Modulové fixture mohou při skutečném běhu sdílet jednou vytvořený markup; zde se žádný markup nevytvořil.

## Vlastní helpery a fixture

<a id="symbol-8df476f39728e5cd"></a>
### Příprava bez vlastní databázové operace

**ID:** `SYMBOL-8df476f39728e5cd` · **Definice:** `setup_schema` · **Současný rozsah:** `44–46` · **Historický rozsah:** `44–46`.

`setup_schema()` je session fixture bez `autouse=True`. Tělo pouze jednou předá řízení přes `yield`; nevytváří schéma, nic nevrací jako doménový výsledek a nemá závěrečný úklid. Nemá argumenty. Jeho případné vyžádání a vztah k vnějším fixture nelze odvodit z názvu; `conftest.py` se zde nečetl.

<a id="symbol-1fd089eea1250580"></a>
### Normalizace textu HTML

**ID:** `SYMBOL-1fd089eea1250580` · **Definice:** `_visible` · **Současný rozsah:** `58–61` · **Historický rozsah:** `58–61`.

`_visible(markup: str) -> str` přijme řetězec, regexem s `re.S` odstraní bloky `style` a `script`, odstraní značky, rozbalí HTML entity a sloučí bílé znaky do mezer. Neprovádí `strip`, DOM parsing ani vykreslení; neřeší obecnou validitu HTML a neskryje každý CSS způsob potlačení obsahu. Vrací nový řetězec bez zápisu do souboru. Chyby typu nebo regexového zpracování neodchytává. Volají jej testy obou jazykových reportů a `_render` volající test bez profilu.

<a id="symbol-321ddd352e4d6c8e"></a>
### Převod testového místního času

**ID:** `SYMBOL-321ddd352e4d6c8e` · **Definice:** `_lokal` · **Současný rozsah:** `64–66` · **Historický rozsah:** `64–66`.

`_lokal(dt_str: str) -> datetime` parsuje přes `%Y-%m-%d %H:%M`, připojí `Europe/Prague` pomocí `replace(tzinfo=PRAHA)` a převede na `UTC`. Neprověřuje neexistující nebo nejednoznačný místní čas. Neplatný vstup propustí jako výjimku, bez fallbacku či I/O. Používají jej `_cgm` a testy vytvářející časové dvojice, události a okna; žádný skutečný časový záznam se zde nečetl.

<a id="symbol-ed58006d6495c55e"></a>
### Sestavení časové řady fixtury

**ID:** `SYMBOL-ed58006d6495c55e` · **Definice:** `_cgm` · **Současný rozsah:** `69–78` · **Historický rozsah:** `69–78`.

`_cgm(od, do, hodnota, krok=…) -> list` přes `_lokal` získá meze a od počátku do výlučného konce přidává `SimpleNamespace(timestamp=t, value=v)`. Je-li `hodnota` callable, dostane dosavadní index násobený krokem; jinak se použije předaná hodnota. Posun používá `timedelta(minutes=krok)`. Vytváří jen lokální seznam a objekty. Nevaliduje krok: nulový nebo záporný krok při rostoucím intervalu nemusí skončit; při počátku za koncem je seznam prázdný. Chyby převodu, aritmetiky či callbacku propouští. Numerický výchozí krok a hodnoty fixtur zde zůstávají neprůhledné. Volající jsou testy denních párů a ranních oken, včetně tří vnořených callbacků níže.

<a id="symbol-92993a61743737e2"></a>
### Syntetický model a reportový markup

**ID:** `SYMBOL-92993a61743737e2` · **Definice:** `_render` · **Současný rozsah:** `128–147` · **Historický rozsah:** `128–147`.

`_render(locale="cs", *, adv=None, profil=None) -> str` čte aktuální UTC čas pro pole modelu. Nastaví reportový locale token, v `try` volá `_detect_patterns(PAT_IN)` a v `finally` token resetuje; následné sestavení modelu a `_build_html` již leží mimo tento blok. Reset tedy chrání detekci vzorů, nikoli libovolný vnější lifecycle importovaných modulů. `advanced` obsahuje `user_profile`, `tir_std_pct` a `patterns`. Profil sloučí základní `target_low`/`target_high` s `PROFIL`, nebo s výslovně předaným slovníkem; prázdný slovník se liší od `None`. Také `adv={}` nepoužije `ADV`; dodané položky se rozbalí za výchozím `tir_std_pct`, zatímco závěrečné `patterns` přepíše případný shodný klíč z override. Vytvoří `ReportDataResponse`, `ReportCGMData`, prázdný seznam `isf_estimates` a `ReportDataQuality`; `_build_html` dostane prázdné seznamy a syntetické texty konce platnosti. Vrátí jeho markup. Výjimky modelů či rendereru neodchytává; tento soubor neobsahuje vlastní DB či HTTP volání. Implementace importovaných volání se zde neposuzují. Volají jej obě reportové fixture a test bez profilu.

<a id="symbol-f3a1a7354ee031d3"></a>
### Česká reportová fixture

**ID:** `SYMBOL-f3a1a7354ee031d3` · **Definice:** `report_cs` · **Současný rozsah:** `151–152` · **Historický rozsah:** `151–152`.

`report_cs() -> str` je module-scoped fixture, která vrací `_render("cs")`. Nemá vlastní argumenty ani úklid; životnost výsledku řídí pytest při případném běhu, nikoli tato dokumentace. Chyby `_render` propustí. Je vstupem testů s parametrem `report_cs`.

<a id="symbol-a4e2f0df530eef78"></a>
### Anglická reportová fixture

**ID:** `SYMBOL-a4e2f0df530eef78` · **Definice:** `report_en` · **Současný rozsah:** `156–157` · **Historický rozsah:** `156–157`.

`report_en() -> str` je module-scoped fixture vracející `_render("en")`, bez vlastního argumentu, úklidu nebo zachytávání chyb. Je vstupem testů s parametrem `report_en`. Žádný fixture výsledek se nyní nevytvářel.

<a id="symbol-494a0ceb24a45980"></a>
### Hodnotový callback jedné smyčky

**ID:** `SYMBOL-494a0ceb24a45980` · **Definice:** `test_stres_po_dnech_n_jsou_dny_2026_10_03.lambda#1` · **Současný rozsah:** `263–263` · **Historický rozsah:** `262–262`.

Vnořená `lambda m, d=d` na řádku 263 předává `_cgm` kusově konstantní hodnotu podle porovnání `m` s mezí odvozenou z daného dne. Default `d=d` zachytí současné `d` každé iterace, místo pozdějšího čtení sdílené smyčkové proměnné. Vrací jen fixturový skalár, bez I/O a asercí; není samostatným testem. Numerika je neprůhledná a není dávkovací pravidlo.

<a id="symbol-acfae852bb4a50f1"></a>
### První lokální časová křivka

**ID:** `SYMBOL-acfae852bb4a50f1` · **Definice:** `test_ranni_vzestup_snidane_se_nepocita_2026_10_03.krivka` · **Současný rozsah:** `327–328` · **Historický rozsah:** `326–327`.

`krivka(m)` uvnitř předchozího případu vrací kusově konstantní a poté shora omezený lineární fixturový skalár. Používá pouze `m` a pevné lokální konstanty; nemění stav a neodchytává chyby aritmetiky či typů. Jediným volajícím je `_cgm` v tomto testu. Nemá vlastní assert ani samostatný pytest lifecycle.

<a id="symbol-6789505d4555352b"></a>
### Druhá lokální časová křivka

**ID:** `SYMBOL-6789505d4555352b` · **Definice:** `test_ranni_vzestup_sobota_probuzeni_oura_2026_10_03.krivka` · **Současný rozsah:** `344–345` · **Historický rozsah:** `343–344`.

Vnořená `krivka(m)` vrací skalár složený z posunu a lineární části omezené přes `max` a `min`. Bez I/O, mutace nebo vlastního assertu; výjimky neodchytává. Používá ji pouze `_cgm` v nadřazeném testu. Neprůhledné fixturové konstanty nejsou klinická doporučení.

## Dohledatelné testovací případy

Sloveso „požaduje“ níže označuje pouze přečtený assert contract, `NOT_EXECUTED`. Symbolické konstanty a textové selectory mají přesné fyzické locatory v pinovaném zdroji; nebyly znovu vypočítány.

<a id="symbol-d18e4fd665e480a0"></a>
### Trend ze zadané řady

**ID:** `SYMBOL-d18e4fd665e480a0` · **Definice:** `test_hrv_trend_z_3_noci_2026_10_03` · **Současný rozsah:** `164–172` · **Historický rozsah:** `164–172`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Volá `hrv_trend_3_noci` s pevnými neprůhlednými číselnými řadami. Požaduje `trend == stabilni`, přesné testové konstanty polí `avg_3_noci` a `latest` a pro druhou řadu `trend == klesajici`. Jde o aserce řádků 168–172, nikoli nezávislé odvození číselného očekávání nebo klinická interpretace trendu.

<a id="symbol-f966ff9dc5941da2"></a>
### Nedostatek podkladů

**ID:** `SYMBOL-f966ff9dc5941da2` · **Definice:** `test_hrv_trend_malo_noci_je_malo_dat_2026_10_03` · **Současný rozsah:** `175–177` · **Historický rozsah:** `175–177`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Požaduje `None` pro krátkou pevnou řadu i pro prázdný seznam při volání `hrv_trend_3_noci`. Netestuje všechny délky nebo všechny chybné typy.

<a id="symbol-a93a9e7afa66fcc6"></a>
### Zdrojový a katalogový text

**ID:** `SYMBOL-a93a9e7afa66fcc6` · **Definice:** `test_hrv_trend_vysvetlivka_ve_wellness_2026_10_03` · **Současný rozsah:** `180–184` · **Historický rozsah:** `180–184`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Z `er.__file__` nahradí `export_report.py` za `report_html.py`, při případném běhu načte takto získaný soubor jako UTF-8 a požaduje přesnou zdrojovou podsekvenci. Navíc kontroluje `startswith` u `cs.REPORT_TEXTS[report.b25.hrv_trend]`. První aserce je textový lookup souboru, nikoli kontrola vytvořeného HTML. I/O či chybějící klíč propustí jako chybu. Importovaná implementace ani katalog se při této četbě neotevřely; textové očekávání zůstává pinované řádky 183–184.

<a id="symbol-70c668fb5af2c56b"></a>
### Interval a kategorie nejistoty

**ID:** `SYMBOL-70c668fb5af2c56b` · **Definice:** `test_korelace_model_r_minus_022_n16_2026_10_03` · **Současný rozsah:** `191–196` · **Historický rozsah:** `191–196`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Předá pevné neprůhledné koeficienty `interval_korelace`, porovná zaokrouhlenou spodní mez s uzavřeným testovým intervalem a horní mez s pevnou konstantou. Poté požaduje `sila_korelace(lo, hi) == zatim_nejiste`. Přesné skaláry jsou v pinovaných řádcích 193–196, nebyly zde přepočítány ani potvrzeny nezávislým statistickým oraclem.

<a id="symbol-f89695a2c8c9ec18"></a>
### Tvar výsledku korelace a degenerované vstupy

**ID:** `SYMBOL-f89695a2c8c9ec18` · **Definice:** `test_korelace_s_nejistotou_sila_a_jistota_2026_10_03` · **Současný rozsah:** `199–208` · **Historický rozsah:** `199–208`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Vytvoří dvě deterministické lokální řady. Požaduje pevné `n`, kladné `r` a `ci_low`, kategorii `silna` a `jiste is True`; pro kratší výřez požaduje `jiste is False`. U velmi krátké dvojice a konstantní jedné řady požaduje `r is None`. Číselné meze a velikosti se ponechávají symbolicky ve zdroji 200–208; test není důkaz všech intervalů spolehlivosti.

<a id="symbol-4707175032bfd2af"></a>
### Oddělení vzoru a vybraných částí textu

**ID:** `SYMBOL-4707175032bfd2af` · **Definice:** `test_korelace_hlavni_box_jen_jiste_2026_10_03` · **Současný rozsah:** `211–226` · **Historický rozsah:** `211–226`.

**Vstupy / volající:** pytest test, parametry `report_cs`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Volá `_detect_patterns(PAT_IN)`, filtruje položky přes pravdivé `korelace` a požaduje počet z testového očekávání i `sledujeme is True` na vybrané položce. Ve `_visible(report_cs)` požaduje přítomnost a nepřítomnost přesných selectorů. Výřez `hlavni` vzniká podmíněným `split`; pokud rozhodný selector chybí, použije prázdný řetězec. Závěrečná negativní aserce tak sama nedokazuje, že hlavní oddíl vznikl. Nejde o DOM ani vizuální rozvržení.

<a id="symbol-380d7479a6921761"></a>
### Vzor s výslovným příznakem jistoty

**ID:** `SYMBOL-380d7479a6921761` · **Definice:** `test_korelace_jista_jde_do_hlavniho_boxu_2026_10_03` · **Současný rozsah:** `229–235` · **Historický rozsah:** `229–234`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Sestaví vlastní vstup `fable_corr/hrv_next_tbr` s klíči `r`, `n`, `ci_low`, `ci_high`, `sila=stredni`, `jiste=True`. Po `_detect_patterns` požaduje `sledujeme is False` na první položce a dvě přesné podsekvence v jejím `text`. Druhá textová aserce existuje v současném řádku 235; historický rozsah končil na 234. Historická shoda celého těla se tím netvrdí.

<a id="symbol-f216a4638b8e7dcf"></a>
### Konečný lexikální zákaz v překladových zprávách

**ID:** `SYMBOL-f216a4638b8e7dcf` · **Definice:** `test_korelace_bez_kauzalnich_slov_2026_10_03` · **Současný rozsah:** `238–250` · **Historický rozsah:** `237–249`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Pro české i anglické `MESSAGES` a čtyři pevné suffixy `hrv`, `steps`, `weekly`, `sleep` spojí `.title` a `.text` zprávy `report.pattern.{k}` a kontroluje nepřítomnost konečné sady podsekvencí. Dvě další aserce kontrolují podsekvence ve výsledku `translator("cs")` a `translator("en")` s předanými parametry. Neprohledává všechny texty ani nezávisle neposuzuje jejich medicínskou správnost; slovní obsah zakázaných formulací zde zůstává neprůhledný. Od commitu `98361b77b` má jeden ze zakázaných řetězců (ř. 240) tvar `Po aktivnějším dní`, dříve `Po aktivnějším dni` (viz FIND-D3-3420).

<a id="symbol-37dff5a378b50bbb"></a>
### Párování výsledků po dnech

**ID:** `SYMBOL-37dff5a378b50bbb` · **Definice:** `test_stres_po_dnech_n_jsou_dny_2026_10_03` · **Současný rozsah:** `253–272` · **Historický rozsah:** `252–271`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Sestaví lokální časované vstupy, jednu další dvojici mimo hlavní smyčku a zavolá `stres_tir_po_dnech`. Požaduje přesný testový `n`, počet `pairs`, `jednotka == dni`, nenulovou existenci `r` s testovou zápornou mezí, neprázdné `ci_low` a `sila` z konečné množiny čtyř kategorií. Aserce 268–272 se týkají této fixtury; nezakládají obecnou platnost vztahu mezi zdravotními údaji.

<a id="symbol-6ba58d73a20373b7"></a>
### Korelační seznam a pokrytí vstupních dní

**ID:** `SYMBOL-6ba58d73a20373b7` · **Definice:** `test_oura_korelace_mezinarodni_tir_a_dny_s_daty_2026_10_03` · **Současný rozsah:** `275–291` · **Historický rozsah:** `274–290`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Vytvoří lokální objekty nocí a slovníky s `date`, `tir_percent`, `tir_std_percent`, `coverage_pct`, zavolá `oura_korelace(noci, tir, [])` a vybere dvě položky podle pevného `label`. Požaduje testové `n`, přesné `r` vybrané položky, nepřítomnost dalšího selectoru ve všech `label` a omezení absolutní hodnoty druhého `r`. Hodnoty a počty fixtur nejsou publikovány; chybějící vybraná položka skončí chybou indexu, ne fallbackem.

<a id="symbol-62b74c8f3c621b5f"></a>
### Dva selectory v korelačním reportu

**ID:** `SYMBOL-62b74c8f3c621b5f` · **Definice:** `test_oura_korelace_v_reportu_s_intervalem_2026_10_03` · **Současný rozsah:** `294–297` · **Historický rozsah:** `293–296`.

**Vstupy / volající:** pytest test, parametry `report_cs`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Na `_visible(report_cs)` vyžaduje jednu pevnou podsekvenci a odmítá jinou, řádky 296–297. Název testu nenahrazuje numerickou aserci: tato funkce sama interval nepřepočítává ani neporovnává meze.

<a id="symbol-62a1c023b77d2ce8"></a>
### Selectory denního textu

**ID:** `SYMBOL-62a1c023b77d2ce8` · **Definice:** `test_stres_v_reportu_po_dnech_2026_10_03` · **Současný rozsah:** `300–303` · **Historický rozsah:** `299–302`.

**Vstupy / volající:** pytest test, parametry `report_cs`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Po `_visible(report_cs)` požaduje jeden selector a nepřítomnost jiného v omezeném prefixu části získané `split`; dále odmítá dvě podsekvence v celém textu. Jde o konečný textový kontrakt 302–303, nikoli důkaz všech textů či denního agregačního algoritmu. Jedna z odmítaných podsekvencí má od commitu `98361b77b` smíšený tvar `zmenit lékaři` (viz FIND-D3-3420).

<a id="symbol-55f466632268396d"></a>
### Výběr času a prázdné možnosti

**ID:** `SYMBOL-55f466632268396d` · **Definice:** `test_cas_probuzeni_oura_health_connect_zadny_2026_10_03` · **Současný rozsah:** `310–319` · **Historický rozsah:** `309–318`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Vytvoří dvě lokální časové dvojice se software označeními `oura` a `jiný`. `vyber_cas_probuzeni` má vrátit konec vybrané dvojice, pro prázdný seznam `None` a pro jiný den také `None`. Zdravotní či skutečný spánkový záznam se nečetl; ostatní kombinace zdrojů a intervalů nejsou touto funkcí pokryty.

<a id="symbol-9c5cab406e53a81d"></a>
### Porovnání dvou volání ranního okna

**ID:** `SYMBOL-9c5cab406e53a81d` · **Definice:** `test_ranni_vzestup_snidane_se_nepocita_2026_10_03` · **Současný rozsah:** `322–338` · **Historický rozsah:** `321–337`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Přes `_cgm` a lokální `krivka` vytvoří fixturu. U `detect_dawn_phenomenon` požaduje `detected is True`; pro `ranni_vzestup` se seznamem událostí porovná `dni`, absolutní `median` s tolerancí, `detected is False` a `konec_okna/jidlo_davka`. S explicitním mapováním probuzení navíc požaduje `dni` a `vyrazeno/jidlo_v_okne`. Konstanty a tolerance jsou pouze testem zadané hodnoty na 332–338, ne nezávislý klinický oracle.

<a id="symbol-f4a586fd39200573"></a>
### Okno s výslovným probuzením

**ID:** `SYMBOL-f4a586fd39200573` · **Definice:** `test_ranni_vzestup_sobota_probuzeni_oura_2026_10_03` · **Současný rozsah:** `341–352` · **Historický rozsah:** `340–351`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Předá `_cgm` druhou lokální křivku a `ranni_vzestup` seznam událostí i mapování dne na čas. Požaduje `dni`, `konec_okna/probuzeni`, `median` mezi dvěma pevnými mezemi a `od_probuzeni/dni`. Rozsah se omezuje na připravenou fixturu, nikoli všechny dny v týdnu nebo produkční časová pásma.

<a id="symbol-d353616be2e4f043"></a>
### Tři výstupní větve ranního okna

**ID:** `SYMBOL-d353616be2e4f043` · **Definice:** `test_ranni_vzestup_bez_jidla_a_hypa_2026_10_03` · **Současný rozsah:** `355–365` · **Historický rozsah:** `354–364`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Na stejné konstantní fixtuře volá `ranni_vzestup` s prázdnými událostmi a `hypo_zacatky`, s jednou událostí a poté s prázdnými událostmi bez této volby. Každé volání porovnává `dni` a jeden konkrétní čítač: `vyrazeno/nocni_hypo`, `vyrazeno/kratke_okno`, respektive `konec_okna/limit`. Žádný další důvod vyřazení se netestuje.

<a id="symbol-a19425f98c09cf8f"></a>
### Přítomnost a absence popisných selectorů

**ID:** `SYMBOL-a19425f98c09cf8f` · **Definice:** `test_ranni_vzestup_v_reportu_popisne_2026_10_03` · **Současný rozsah:** `368–374` · **Historický rozsah:** `367–373`.

**Vstupy / volající:** pytest test, parametry `report_cs`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Na českém viditelném reportovém textu vyžaduje dva selectory a odmítá čtyři další podle řádků 370–374. Aserce jsou lexikální a konečné; význam neprůhledných formulací nebyl nově klinicky posuzován.

<a id="symbol-c070aa87ba28bc2b"></a>
### Konečná sada selectorů v textu služby

**ID:** `SYMBOL-c070aa87ba28bc2b` · **Definice:** `test_ranni_zatez_bez_davkovani_2026_10_03` · **Současný rozsah:** `387–394` · **Historický rozsah:** `386–393`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Požaduje prefix u `RISK_TIPS[high]`, spojí hodnoty `RISK_TIPS` a třetí člen každé trojice `RISK_LEVELS`. Bez ohledu na velikost písmen odmítá podsekvence z `_RADY` a dvě další. Neověřuje výpočet rizika ani všechny možné texty služby; importované implementace zůstaly mimo četbu. Tři položky `_RADY` (ř. 381–382) mají od commitu `98361b77b` smíšený tvar místo dřívějšího tvaru bez diakritiky, například `Konzervativni dávkování` (viz FIND-D3-3420).

<a id="symbol-6ae04212fbf61237"></a>
### Zpráva recovery v obou katalozích

**ID:** `SYMBOL-6ae04212fbf61237` · **Definice:** `test_banner_recovery_bez_rady_k_davce_2026_10_03` · **Současný rozsah:** `397–401` · **Historický rozsah:** `396–400`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

V českém i anglickém `MESSAGES[alert.recovery_low.v1]` převede text na lowercase a odmítá čtyři pevné podsekvence. Neukládá uživatelský stav a neověřuje zobrazení banneru ani doručení upozornění.

<a id="symbol-17fff7dafe0286a2"></a>
### Souhrnný slovník a prázdný vstup

**ID:** `SYMBOL-17fff7dafe0286a2` · **Definice:** `test_po_snidani_popis_2026_10_03` · **Současný rozsah:** `404–410` · **Historický rozsah:** `403–409`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Z lokálních časových trojic včetně jedné s `None` volá `po_snidani_popis`. Požaduje rovnost celého slovníku s testovými hodnotami pro `dni`, `median_vrchol`, `median_min`; pro prázdný seznam požaduje testový počet a `None` u obou medianů. Hodnoty vstupů i číselného očekávání jsou neprůhledné a nebyly přepočítány.

<a id="symbol-77140efe8b3f67ec"></a>
### Společná textová sada českého a anglického reportu

**ID:** `SYMBOL-77140efe8b3f67ec` · **Definice:** `test_report_bez_rad_k_davce_cz_en_2026_10_03` · **Současný rozsah:** `413–423` · **Historický rozsah:** `412–422`.

**Vstupy / volající:** pytest test, parametry `report_cs, report_en`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Pro oba markupy použije `_visible` a case-insensitive odmítá konečnou sadu `_RADY` rozšířenou o další podsekvence. Poté požaduje dva selectory v češtině a jeden v angličtině, řádky 420–423. Nejde o úplné jazykové ani bezpečnostní/klinické ověření reportu.

<a id="symbol-3aa499b110702eb5"></a>
### Další konečný lexikální seznam v reportech

**ID:** `SYMBOL-3aa499b110702eb5` · **Definice:** `test_diagnosticke_vety_pryc_2026_10_03` · **Současný rozsah:** `430–444` · **Historický rozsah:** `429–443`.

**Vstupy / volající:** pytest test, parametry `report_cs, report_en`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

V lowercase textu obou fixture odmítá devět pevných podsekvencí a v českém textu požaduje tři další. Slovní obsah je ponechán neprůhledný; konkrétní řádkové odkazy asercí jsou 435–444. Ani negativní shody nepokrývají libovolné parafráze.

<a id="symbol-febf37543a5ef418"></a>
### Obsah katalogových hodnot

**ID:** `SYMBOL-febf37543a5ef418` · **Definice:** `test_diagnosticke_klice_z_katalogu_pryc_2026_10_03` · **Současný rozsah:** `447–452` · **Historický rozsah:** `446–451`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Spojí všechny hodnoty českého a anglického `REPORT_TEXTS`, převede na lowercase a odmítá pět pevných podsekvencí. Kontroluje hodnoty, nikoli odstranění katalogových klíčů, navzdory názvu funkce. Není to kontrola všech ostatních překladových katalogů.

<a id="symbol-d6802b38a68bbc88"></a>
### Konečné opravené a odmítané formulace

**ID:** `SYMBOL-d6802b38a68bbc88` · **Definice:** `test_chybne_vety_pryc_cz_en_2026_10_03` · **Současný rozsah:** `459–476` · **Historický rozsah:** `458–475`.

**Vstupy / volající:** pytest test, parametry `report_cs, report_en`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

V obou viditelných textech odmítá dvanáct podsekvencí; v českém požaduje čtyři další a odmítá dvě další. Přesné formulace zůstávají opaque; aserce jsou jednoznačně dohledatelné v současných řádcích 462–476. Změna vyjadřování může porušit textový test bez změny výpočtu. Od commitu `98361b77b` mají tři odmítané řetězce smíšený tvar: `zlepsuje s kazdym jídlem`, `Tvuj nastavený cíl` a `tvych jídel` (viz FIND-D3-3420).

<a id="symbol-810bc71fbf1bb311"></a>
### Prázdný override profilu

**ID:** `SYMBOL-810bc71fbf1bb311` · **Definice:** `test_cil_posledniho_jidla_bez_profilu_neni_2026_10_03` · **Současný rozsah:** `479–483` · **Historický rozsah:** `478–482`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Předá `_render("cs", profil={})`, normalizuje markup, vyžaduje jeden selector a odmítá dva další. Prázdný profil zde stále ponechá základní `target_low`/`target_high` z helperu; nelze jej popsat jako odstranění celého profilu nebo všech cílových mezí. Odmítaný řetězec `Tvuj nastavený cíl` má od commitu `98361b77b` smíšený tvar (viz FIND-D3-3420).

<a id="symbol-ed403d82c34fd335"></a>
### Konečný jazykový regex

**ID:** `SYMBOL-ed403d82c34fd335` · **Definice:** `test_en_report_b25_bez_cestiny_2026_10_03` · **Současný rozsah:** `490–493` · **Historický rozsah:** `489–492`.

**Vstupy / volající:** pytest test, parametry `report_en`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Na `_visible(report_en)` sbírá množinu `group(0)` všech shod `_CZ_MARKERS`, seřadí ji a požaduje prázdný seznam. Regex má word-boundary a `IGNORECASE` a obsahuje konečný seznam tokenů. Od commitu `98361b77b` je většina tokenů zapsaná s diakritikou (například `lékařem`, `dávky`, `šedá`); `tvuj` a `tvem` zůstaly bez ní. Aserce tedy nehledá tvary bez diakritiky u tokenů převedených na diakritiku a nepokrývá všechnu češtinu, stylistickou správnost ani celý překlad.

<a id="symbol-1d4624c705fe633f"></a>
### Shoda klíčů a odlišnost hodnot

**ID:** `SYMBOL-1d4624c705fe633f` · **Definice:** `test_b25_klice_cs_en_2026_10_03` · **Současný rozsah:** `496–501` · **Historický rozsah:** `495–500`.

**Vstupy / volající:** pytest test, parametry `žádné`; návrat implicitně `None`, bez lokálního úklidu či zachycení chyb.

Vybere klíče českého `REPORT_TEXTS` s prefixem `report.b25.`, vyžaduje alespoň testem zadaný počet a rovnost množiny s anglickými klíči stejného prefixu. Pro každý vybraný klíč požaduje nerovnost české a anglické hodnoty. Nerovnost sama nedokládá správný překlad; jiné prefixy nejsou zahrnuty.

## Jak tuto referenci používat

Při změně reportového textu rozlišujte přímé porovnání slovníku, konečný seznam podsekvencí, regex normalizovaného textu a čtení zdrojového souboru. Tyto kontroly mají různou sílu a křehkost vůči přejmenování. Aserce nad importovaným výsledkem není důkaz, že se nyní vykonala.

**Ruční příklad, `NOT_EXECUTED`:** při úpravě `_visible` se má porovnat jeho popsaná posloupnost odstranění stylu a skriptu, značek, rozbalení entit a whitespace s příslušnými textovými případy. Tento příklad nic nespouští, neslibuje DOM ekvivalenci a nepřidává nový výsledek testu. Při skutečném budoucím běhu je nutné samostatně zaznamenat revizi importovaných implementací a prostředí; tato reference sama takovým protokolem není.
