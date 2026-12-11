# Testy backendu: report bez rad k dávce, neutrální barvy a citace zdrojů

**Vlastník oblasti:** vývoj / testy šablony serverového reportu pro lékaře: popis dat místo rad k dávce, vzorce v datech, mazání doporučení bez zdroje, strážní grep tištěných textů, neutrální barvy karet a interních skóre, čas v rozmezí a trendy, drobnosti D7-7, registr zdrojů a citace.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_d6_4a_rady_k_davce_sablona_2026_10_05.py`, `test_d6_8_doporuceni_bez_zdroje_2026_10_05.py`, `test_d6_9_grep_tistene_texty_2026_10_05.py`, `test_d7_1_karty_pravidel_2026_10_06.py`, `test_d7_6_interni_skore_nositelna_2026_10_06.py`, `test_d7_7_drobnosti_2026_10_06.py` a `test_d8_2_citace_2026_10_06.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`). Modul `test_d7_2_cas_v_rozmezi_trendy_2026_10_06.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`). Dřívější otisk modulu `test_d7_2_cas_v_rozmezi_trendy_2026_10_06.py` byl SHA-256 souboru revize `aaa535a83` s konci řádků CRLF (pracovní kopie); výchozím stavem dorovnání je proto revize `aaa535a83` a nový otisk je v LF jako u ostatních modulů.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_d6_4a_rady_k_davce_sablona_2026_10_05.py` | `52fc4998828f4e0500cd829b2550cc74b9a45ac5eac74470819fd11d65fba7ff` | 367 |
| `backend/tests/test_d6_4b_vzorce_2026_10_05.py` | `50cd39adec95747e3408a510c61f174cc68971bd2ae60ea4b5da345feb5669ac` | 161 |
| `backend/tests/test_d6_8_doporuceni_bez_zdroje_2026_10_05.py` | `7d6df1535b6f683b080c564a30af49284bbc9e70461dba61d78f546751810b77` | 269 |
| `backend/tests/test_d6_9_grep_tistene_texty_2026_10_05.py` | `31d471216349372ae43fd47e02a9398a60dba7a8b574d5536ce2f2defd36e390` | 129 |
| `backend/tests/test_d7_1_karty_pravidel_2026_10_06.py` | `da47d9d2673f39d41261092424aa69404365409d8f1321a1dd37cf91eda5e407` | 128 |
| `backend/tests/test_d7_2_cas_v_rozmezi_trendy_2026_10_06.py` | `2c050cd84c25a318a9ee1a6be2abf48d33f317e84ec0019254dd5ee3f3ccfeb8` | 304 |
| `backend/tests/test_d7_6_interni_skore_nositelna_2026_10_06.py` | `1a1973d1b6896f8af4e9de72697450e253ca4612f7db24b7472819d406599ea8` | 365 |
| `backend/tests/test_d7_7_drobnosti_2026_10_06.py` | `d9ec225ad6746494605626bc8557fd57d856d75d9a572f57c92d6de8fc8d5e3d` | 135 |
| `backend/tests/test_d8_1_registr_zdroje_2026_10_06.py` | `9980d91a8ad0b2f0e18887552e9e7c4596b354b290e4e15586ecfdf3463c8b62` | 174 |
| `backend/tests/test_d8_2_citace_2026_10_06.py` | `b5d77373650d286783280bedb7245058d8053d82fc0757e38cd4ce9b504d58f1` | 308 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Skládání reportu](../backend/report-skladani.md) · [Vzorce a stres](../backend/report-vzorce-a-stres.md) · [Prahy reportu](../backend/report-prahy.md) · [Popisky reportu](../backend/report-popisky.md) · [Citace reportu](../backend/citace-reportu.md) · [Jazyk reportu](../backend/jazyk-reportu.md) · [Sestavení reportu](../../technika/reporty.md)

Deset serverových testových modulů z balíků D6 až D8 (5. a 6. 10. 2026) hlídá text a vzhled HTML reportu pro lékaře: místo rad k dávce a příčin má report popisovat data, doporučení bez zdroje v registru mizí, hodnoticí barvy (červená, oranžová, zelená) nahrazují neutrální tóny a čísla s cílem nesou citaci zdroje. Většina případů vykreslí report rendererem [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad syntetickými daty bez databáze a v HTML hledá konkrétní řetězce. Část případů čte text zdroje šablony nebo katalogů. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o textech a barvách reportu

Testy nedokládají, že je report klinicky správný ani že žádná rada k dávce v něm nezůstala. Dokládají jen konkrétní řetězce v HTML vykresleném z jejich syntetických dat, případně v textu zdroje. Příklady:

- [Modul 1, případ 1](#symbol-33227790eb65dd06): řádek reboundu má větu o počtu hypo epizod se vzestupem nad 10,0 mmol/l bez slova „riziko“ a bez tří hodnoticích barev; jen tři kombinace dat.
- [Modul 1, případ 7](#symbol-e13c39a473eb428b): text bloků částí dne nejmenuje bolus, bazál, dávkování, korekci ani lačnění; kontroluje se jen pět jmenovaných bloků nalezených regulárním výrazem.
- [Modul 2, případ 1](#symbol-e5d666259f925d62): karta vzorce „Hypo po korekci“ má přesný popisný text a tón `watch`; volá se [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) přímo.
- [Modul 3, případ 2](#symbol-20103d8a23b5d14f): 38 vyjmenovaných doporučení a cílů bez zdroje v CZ HTML není; jiné formulace téhož doporučení test nehledá.
- [Modul 4, případ 1](#symbol-cb4a2029539d7405): zakázané fráze nejsou v řetězcových konstantách souboru šablony; jde o textový grep zdroje, ne o render.
- [Modul 5, případ 1](#symbol-d8c02374abc01d7a): karty pravidel s prioritou 1 a 2 mají neutrální barvy a žádnou ze čtyř dřívějších hodnoticích.
- [Modul 6, případ 1](#symbol-ad6d7bb46bfae0ca): TIR 60 % je „Nesplnuje cil ≥ 70 %“ žlutě, bez oranžové a červené.
- [Modul 7, případ 1](#symbol-51530422839c32f8): box Wellness Score nese štítek interního ukazatele a žádnou ze 14 hodnoticích barev.
- [Modul 8, případ 7](#symbol-9e4a5a24d6d4449f): bez spuštěného pravidla report píše neutrálně „Zadne pravidlo se nespustilo.“ místo zeleného textu.
- [Modul 9, případ 1](#symbol-3395f2f90c0fb279): 11 nových klíčů zdrojů je v registru a [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f) pro ně vrací značku citace.
- [Modul 10, případ 4](#symbol-ca4cf908590ad79c): cíl TAR2 má citaci L4-01 a L4-20 a ruční „ATTD 2019“ v HTML není.

Barvy se hledají jako hexadecimální kódy v úseku HTML vymezeném textovými značkami; jiné vyjádření barvy (třída CSS, jiný kód) test nevidí, pokud ho výslovně nejmenuje. Anglické varianty kontrolují nepřítomnost češtiny helperem [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z jiného testového modulu. Citlivé hodnoty (hesla, tokeny, e-maily, klíče) v těchto souborech nejsou.

V souborech je 170 evidovaných identit: 116 terminálních test cases, 44 vlastních pomocných definic (42 funkcí nejvyšší úrovně včetně fixture a 2 pojmenované vnořené funkce) a 10 registračních kořenů (každý modul jako celek). Lambdy, vnořené anonymní callbacky ani místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, TIR, TBR, TAR, CV, pokrytí, podíly a skóre v % nebo bodech podle testu, čas v hodinách a minutách, krevní tlak v mmHg, SpO2 v %, HRV v ms. Čísla v testech jsou syntetická vstupní data nebo očekávaný text; dokládají, co program podle testu vypíše, nikoli medicínskou správnost ani klinickou vhodnost prahů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) a [CALC-BANDS](../../medicina/statistiky.md) — práh TIR 70 %, cíle TAR, pokrytí senzoru a barevná pravidla reportu (moduly 3, 6 a 10).
- [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md) a [CALC-REPORT-RESCUE-REBOUND](../../technika/report-rescue.md) — popis reboundu po hypu a karta léčby hypa (modul 1).
- [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md) a [CALC-REPORT-NIGHT-WINDOW](../../technika/report-jidlo-noc-stacking.md) — stacking a noční okno (modul 10).
- [CALC-REPORT-BLOKY](../../medicina/report-semafory.md) a [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md) — bloky částí dne a okno jídla (moduly 1, 6 a 10).
- [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md) a [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md) — PPG, žebříček jídel a podíl jídla na čase nad rozmezím (modul 1).
- [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md) — glykémie nalačno (moduly 1, 5 a 8).
- [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md) — kandidáti nezaznamenaných jídel (modul 8).
- [CALC-REPORT-IR-EXPLORATORY](../../technika/report-zaznamy-a-porovnani-inzulinu.md) — inzulin ve dnech s nižším Wellness Score (modul 2).
- [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md), [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md), [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md), [CALC-REPORT-RESTING-RESPIRATION](../../technika/report-aktivita-dech-tep.md) a [CALC-REPORT-BB-BEFORE-HYPO](../../technika/report-spanek-bb.md) — spánek, kroky, dech a Body Battery (moduly 1, 3 a 7).
- [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md) a [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md) — Wellness Score a označené dny (moduly 3, 7 a 10).
- [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md), [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md), [CALC-REPORT-SNIMKY](../../technika/report-snimky.md) a [CALC-REPORT-WEEKDAY-WEEKEND](../../technika/report-heatmap-aktivita.md) — měsíční trend, předchozí období, snapshoty a pracovní dny × víkend (moduly 6 a 10).
- [CALC-GRI](../../medicina/statistiky.md) a [CALC-MEAN-SD-CV](../../medicina/statistiky.md) — zóny GRI a variabilita (moduly 3, 6, 7 a 10).
- [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md) a [CALC-LABS-REF-RANGE](../../medicina/laboratorni-meze.md) — krevní tlak a laboratorní rozmezí (moduly 3 a 7).

Případy, které kontrolují jen katalog klíčů, registr zdrojů, strážní grep textu zdroje nebo češtinu v anglické verzi, vlastní CALC vazbu nemají; u každého je důvod uvedený. Karta vzorců v datech ([souhrnné vzorce](../../technika/report-vzorce-a-stres.md)) vlastní CALC ID nemá. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_d6_4a_rady_k_davce_sablona_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_4a_rady_k_davce_sablona_2026_10_05.py`

Serverový modul D6-4a (5. 10. 2026) hlídá, že šablona reportu `routers/report_html.py` místo rad k dávce a příčin ukazuje popis dat: rebound po hypu, PPG, dávku a „U na porci“ v žebříčku jídel, pravidla podílu bazálu, bloky částí dne B20.7, spánek a dech a jídlo s největším podílem na čase nad rozmezím. Report vykreslí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad modely [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) bez databáze. Data skládá helper [`_adv_vse`](#symbol-306ac58b5c007714) a render [`_render`](#symbol-2b2357ce6dc7763c). Docstring odkazuje na zadání v `docs/audit-overeni-2026-10-02/` (nečteno) a uvádí, že každý test před opravou padal; je to tvrzení autora testu, ne zde provedený běh. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-33227790eb65dd06"></a>
#### 1. Řádek reboundu popisuje data bez verdiktu a bez barvy

**ID:** `SYMBOL-33227790eb65dd06` · **Funkce:** `185–200` · **Dekorátor:** ř. 184 · **Původní název:** `test_rebound_popis_dat_bez_verdiktu_a_barvy_2026_10_05`

**Příprava:** Parametrizace `(pct, n)`: (25,0; 1), (60,0; 3) a (0,0; 0), tedy 3 instance. `rebound_rate` je `REBOUND` s `rebound_rate_pct = pct` a `rebound_count = n` (4 hodnotitelné epizody). Řádek vyřízne [`_radek_reboundu`](#symbol-7d80da34bcb7476a) z CZ renderu.

**Požadovaný assert contract:** Řádek neobsahuje „riziko“ a obsahuje větu `Vzestup nad 10,0 mmol/L následoval po <b>{n}</b> z <b>4</b> hypo epizod ({pct:.0f} %).`. Nemá barvy `#C62828`, `#E65100` ani `#2E7D32`, nemá `překorektivním`, `Cíl: &lt;30%` ani `Popis vpravo` a obsahuje `Popis ve sloupci Co měří je jen z hlavního čísla (mezinárodní práh 10,0)` i `(srovnatelně v čase i s literaturou)`.

**Meze:** Komentář na ř. 194 uvádí „Popis vpravo“ místo „Verdikt“, kód na ř. 198 ale požaduje, aby „Popis vpravo“ v řádku nebyl (komentář ř. 196–197 popisuje pozdější změnu R-1.6); platí kód. Práh 10,0 mmol/l a jmenovatel 4 jsou data testu; výpočet reboundu se nespouští. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-0b699a22d63f2033"></a>
#### 2. Bez hodnotitelných epizod ukáže řádek reboundu nedostatek dat

**ID:** `SYMBOL-0b699a22d63f2033` · **Funkce:** `203–208` · **Původní název:** `test_rebound_bez_hodnotitelnych_prihod_nedostatek_dat_2026_10_05`

**Příprava:** `rebound_rate` má 2 epizody, 0 hodnotitelných, 2 nehodnotitelné a `rebound_rate_pct = None`.

**Požadovaný assert contract:** Řádek z [`_radek_reboundu`](#symbol-7d80da34bcb7476a) obsahuje `Nedostatek dat` a neobsahuje `Vzestup nad`.

**Meze:** Jen jedna kombinace dat; přesné znění řádku kromě dvou řetězců se nekontroluje. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-72bab09d903540a7"></a>
#### 3. Karta reboundu v sekci léčby hypa má neutrální horní okraj

**ID:** `SYMBOL-72bab09d903540a7` · **Funkce:** `211–220` · **Původní název:** `test_rebound_karta_lecby_hypa_bez_barvy_a_prekorigovani_2026_10_05`

**Příprava:** Pro `rebound_pct` 10, 40 a 60 % render dat [`_adv_vse`](#symbol-306ac58b5c007714) (hodnota jde do `rebound_rate` i `rescue_section`). Karta je úsek od posledního `<div style="background:#f8f9ff;border-radius:8px;padding:10px` před `Rebound rate</div>` do 300 znaků za ním.

**Požadovaný assert contract:** Karta obsahuje `border-top:3px solid #455A64` a neobsahuje `#C62828`, `#F57F17` ani `#2E7D32`. Celé HTML neobsahuje `naznačuje překorigování` a obsahuje `CGM před = poslední senzorové čtení max 20 min před podáním.`.

**Meze:** Úsek karty je vymezený pevnou délkou 300 znaků; barvy za ním test nevidí. Vazba: [CALC-REPORT-RESCUE-REBOUND](../../technika/report-rescue.md).

<a id="symbol-f7f6374c245e4d37"></a>
#### 4. PPG peak je bez výkladu o bolusu a v neutrální barvě

**ID:** `SYMBOL-f7f6374c245e4d37` · **Funkce:** `225–233` · **Původní název:** `test_ppg_bez_vykladu_o_bolusu_a_bez_barvy_peaku_2026_10_05`

**Příprava:** Výchozí render (průměrný peak 11,6 mmol/l). Blok čísla je úsek od posledního `<div style="font-size:28px` před `Průměrný PPG peak`.

**Požadovaný assert contract:** HTML neobsahuje `naznačuje nedostatečný`; blok obsahuje `color:#1A237E` a neobsahuje `#C62828`, `#F57F17` ani `#2E7D32`. Zdroj modulu `routers.report_html` (`inspect.getsource`) neobsahuje dřívější přiřazení `_ppg_peak_color = "#2E7D32" if`.

**Meze:** Kontrola zdroje hledá jen jeden dřívější výraz, ne obecně barvu podle hodnoty. Vazba: [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md).

<a id="symbol-b7e6e5dfb51b7cf7"></a>
#### 5. Dávka a „U na porci“ v žebříčku jídel a scatter jsou bez hodnoticí barvy

**ID:** `SYMBOL-b7e6e5dfb51b7cf7` · **Funkce:** `238–254` · **Původní název:** `test_davka_a_u_na_porci_bez_cervene_2026_10_05`

**Příprava:** Výchozí render; žebříček má jídla Pizza (`icr_quality` poor), Rizek (moderate) a Jogurt (good), dávka 1,5 U a „U na porci“ 1,20.

**Požadovaný assert contract:** HTML neobsahuje červeně tučnou dávku `color:#C62828;font-weight:600">1.5` a obsahuje `<td style="">1,5</td>`; „U na porci“ je `<span style="color:#333">1,20</span>`, ne červeně, zeleně ani oranžově. Skript scatteru (od `const ma=` do `})();`) nemá `#22c55e`, `#f97316` ani `#ef4444` a má právě 3× `backgroundColor:'#5C6BC0'`. Zdroj `routers.export_report` obsahuje `icr_quality`.

**Meze:** Proč přesně 3 výskyty, test neuvádí; komentář mluví o skupinách odlišených tvarem bodu. Přítomnost `icr_quality` ve zdroji je jen textová kontrola, ne kontrola dat exportu. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

<a id="symbol-3389ed42fc2ee61d"></a>
#### 6. Pravidla podílu bazálu mají jedno popisné znění bez výkladu

**ID:** `SYMBOL-3389ed42fc2ee61d` · **Funkce:** `259–272` · **Původní název:** `test_bazal_pravidla_bez_vykladu_2026_10_05`

**Příprava:** Dva rendery: podíl bazálu 25 %, noční TIR 97 %, nalačno 6,0 mmol/l; a 65 %, 90 %, 6,0 mmol/l.

**Požadovaný assert contract:** První render neobsahuje `pravděpodobně odraz` ani `stravovací vzorce` a obsahuje `Bazální inzulin: 25 % celkové denní dávky (ADA 2026 uvádí 30&#8211;50 %)` a `. Noční profil: nalačno 6,0 mmol/L, noční TIR 97%. Probrat s lékařem.`. Druhý neobsahuje `v normálu` ani `sledujte trendy` a obsahuje stejné dvě věty s 65 % a 90 %.

**Meze:** Znění „ADA 2026 uvádí 30–50 %“ je text šablony; podmínky spuštění pravidla bazálu se zde nečetly ani nehodnotí. Podíl bazálu přijatou CALC kartu nemá. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-e13c39a473eb428b"></a>
#### 7. Bloky částí dne nemají hypotézy ani jmenování dávky

**ID:** `SYMBOL-e13c39a473eb428b` · **Funkce:** `278–288` · **Dekorátor:** ř. 277 · **Původní název:** `test_bloky_casti_dne_bez_hypotez_a_davky_2026_10_05`

**Příprava:** Parametrizace `if_okno` False a True (2 instance); `True` zkrátí okno jídla (poslední jídlo 15,0 h, okno 6,5 h). Data mají pět hypo a pět TAR bloků z [`hypo_semafor_b207`](../backend/report-semafory.md#symbol-aeca325c06e31ed7) a [`hyper_semafor_b207`](../backend/report-semafory.md#symbol-b7b2ad05e2f1585b).

**Požadovaný assert contract:** [`_bez_dnesnich`](#symbol-88c9f1a80fdd7ade) vrátí prázdný seznam; `Tuto část dne probrat s lékařem.` je v HTML aspoň 10×; HTML obsahuje `<b>Ráno: pod 3,9: 6,0 % (cíl &lt; 4 %)</b><br>Průměrné první jídlo dne: 08:30.<br>`. V textu každého bloku nalezeného regulárním výrazem pro Noc, Ráno, Odpoledne, Večer a Pozdní večer není (malými písmeny) `bolus`, `bazál`, `dávkování`, `korekce` ani `lačnění`.

**Meze:** Komentář mluví o pěti červených hypo a pěti červených TAR blocích; barvu bloků test nekontroluje, jen počet vět aspoň 10. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md), [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-68489f0fbeeca98b"></a>
#### 8. Ranní blok bez dat okna jídla má jen obecnou větu

**ID:** `SYMBOL-68489f0fbeeca98b` · **Funkce:** `291–296` · **Původní název:** `test_ranni_blok_bez_dat_okna_jen_obecna_veta_2026_10_05`

**Příprava:** `eating_window` je prázdný slovník.

**Požadovaný assert contract:** HTML obsahuje `<b>Ráno: pod 3,9: 6,0 % (cíl &lt; 4 %)</b><br>Tuto část dne probrat s lékařem.` a 200 znaků za `<b>Ráno: pod 3,9` neobsahuje `neznámý`.

**Meze:** Kontroluje jen ranní blok. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-1208c435150da616"></a>
#### 9. Spánek a dech jsou bez úvah o příčinách

**ID:** `SYMBOL-1208c435150da616` · **Funkce:** `301–310` · **Původní název:** `test_spanek_a_dech_bez_pricin_2026_10_05`

**Příprava:** Výchozí render (hluboký spánek 10 %, klidová dechová frekvence nad vlastní baseline).

**Požadovaný assert contract:** HTML neobsahuje `matrace`, entitní tvar „Možné příčiny“, `AASM`, `infekce` ani `potřebu inzulinu`; obsahuje `>10.0%</div>` a `&#9888; Klidová dechová frekvence je v posledních dnech vyšší než vlastní baseline pacienta. <b>Je to popis dat, ne diagnóza.</b>`.

**Meze:** `AASM` se hledá v celém HTML; data nemají `sleep_cgm`, proč se věta D8-8 s AASM v tomto renderu nevykreslí, test neuvádí. Vazba: [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md), [CALC-REPORT-RESTING-RESPIRATION](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-276c425753ddcdee"></a>
#### 10. Korekce a jídlo s největším podílem na TAR jsou bez rady k dávce

**ID:** `SYMBOL-276c425753ddcdee` · **Funkce:** `315–320` · **Původní název:** `test_korekce_a_tar_jidlo_bez_rady_k_davce_2026_10_05`

**Příprava:** Výchozí render; agregát jídla Pizza má podíl na čase nad rozmezím 42 %.

**Požadovaný assert contract:** HTML neobsahuje `neoptimální`, `Největší přispěvatel` ani `k tomuto jídlu probrat` a obsahuje `&#9651; <b>Největší podíl na čase nad rozmezím:</b> <b>Pizza</b> (42 %).` a za ním šedým `Probrat s lékařem.`.

**Meze:** Jedno jídlo a jedna hodnota podílu. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

<a id="symbol-d3376fb6edd4eb33"></a>
#### 11. Ve třech variantách dat není žádný z 30 dřívějších textů

**ID:** `SYMBOL-d3376fb6edd4eb33` · **Funkce:** `325–329` · **Původní název:** `test_zadny_text_dnes_v_cz_reportu_d6_4a_2026_10_05`

**Příprava:** Tři rendery: výchozí data, bazál 65 % s nočním TIR 90 %, okno jídla s reboundem 10 %.

**Požadovaný assert contract:** [`_bez_dnesnich`](#symbol-88c9f1a80fdd7ade) je u všech tří prázdné.

**Meze:** Hledá jen 30 vyjmenovaných řetězců `DNES` (od commitu `98361b77b` zapsaných s diakritikou); jiné formulace nevidí. Vazba: bez CALC karty (případ kontroluje nepřítomnost vyjmenovaných textů, ne výpočet).

<a id="symbol-fba3630f694e2bd0"></a>
#### 12. Šestnáct klíčů D6-4a je v českém i anglickém katalogu s jiným textem

**ID:** `SYMBOL-fba3630f694e2bd0` · **Funkce:** `332–343` · **Původní název:** `test_klice_d6_4a_v_obou_katalozich_2026_10_05`

**Příprava:** Vybere klíče `report.d6.…` z `cs.REPORT_TEXTS`, které jsou v pevné množině 16 jmen.

**Požadovaný assert contract:** Vybraných klíčů je 16; každý je v `en.REPORT_TEXTS` a jeho anglický text se liší od českého.

**Meze:** Kontroluje jen přítomnost a odlišnost textu, ne jeho obsah ani použití v šabloně. Vazba: bez CALC karty (případ kontroluje klíče katalogu textů, ne glykemické hodnoty).

<a id="symbol-410bd5dc66b07aba"></a>
#### 13. Anglický report D6-4a je bez češtiny a bez starých výkladů

**ID:** `SYMBOL-410bd5dc66b07aba` · **Funkce:** `347–367` · **Dekorátor:** ř. 346 · **Původní název:** `test_anglicky_report_bez_cestiny_d6_4a_2026_10_05`

**Příprava:** Parametrizace `varianta`: `vse`, `bazal_vysoky` a `if_okno` (3 instance); render s `locale="en"`.

**Požadovaný assert contract:** Pro všechny varianty [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde a HTML obsahuje `Discuss this part of the day with the clinician.`. U `vse` obsahuje větu reboundu s desetinnou tečkou (`A rise above 10.0 mmol/L followed <b>3</b> of <b>4</b> hypo episodes (60 %).`), ne s čárkou, a texty o největším podílu na TAR a prvním jídle; šest starých výrazů (např. `overcorrection`, `mattress`) chybí. U `bazal_vysoky` obsahuje `% of the total daily dose (ADA 2026 gives 30&#8211;50 %)` a `. Overnight profile:` a neobsahuje `monitor trends`.

**Meze:** U varianty `if_okno` se kontroluje jen čeština a obecná věta. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d6-4a-rady-k-davce-sablona-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_4a_rady_k_davce_sablona_2026_10_05.py` · **Umístění:** `1–367` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje body S5-06 až S5-63 soupisu D6-4 (rebound, PPG, dávka a „U na porci“, výklad bazálu, bloky částí dne, spánek a dech, korekce a jídlo s největším podílem na TAR). Importuje `inspect`, `re`, `pytest`, katalogy `locales.cs` a `en`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC`, `DNES` (30 dřívějších textů, od commitu `98361b77b` zapsaných s diakritikou) a `REBOUND` (slovník reboundu se 4 hodnotitelnými epizodami a prahem 10,0 mmol/l) nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; tři případy jsou parametrizované (3, 2 a 3 instance).

<a id="symbol-a51a50cb71d5df49"></a>
#### `_hypo`

**ID:** `SYMBOL-a51a50cb71d5df49` · **Umístění:** `77–81` · **Role:** pomocná definice

Vstupy: popisek bloku, TBR a TBR2 v %. Vrátí slovník bloku hypo rizika (600 měření, pokrytí 95 %, 1 hypo) doplněný o výstup [`hypo_semafor_b207`](../backend/report-semafory.md#symbol-aeca325c06e31ed7). Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_adv_vse`](#symbol-306ac58b5c007714).

<a id="symbol-60d500551288d51f"></a>
#### `_hyper`

**ID:** `SYMBOL-60d500551288d51f` · **Umístění:** `84–89` · **Role:** pomocná definice

Vstupy: popisek bloku, TAR a TAR2 v %. Vrátí slovník bloku TAR (600 měření, pokrytí 95 %, 1 epizoda) doplněný o výstup [`hyper_semafor_b207`](../backend/report-semafory.md#symbol-b7b2ad05e2f1585b). Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_adv_vse`](#symbol-306ac58b5c007714).

<a id="symbol-306ac58b5c007714"></a>
#### `_adv_vse`

**ID:** `SYMBOL-306ac58b5c007714` · **Umístění:** `99–150` · **Role:** pomocná definice

Vstupy (jen klíčové): podíl bazálu (výchozí 25 %), noční TIR (97 %), nalačno (6,0 mmol/l), rebound v % (60) a přepínač zkráceného okna jídla. Vrátí slovník `advanced`, jehož data podle docstringu spustila každou dřívější větu: rebound a sekci léčby hypa, PPG (peak 11,6 mmol/l), žebříček tří jídel s `icr_quality`, agregáty jídel (Pizza 42 % podílu na TAR), bazál a korekce, noční statistiky, fáze spánku, dech nad baseline, okno jídla a pět hypo a pět TAR bloků. Počet reboundů je 3 nad 50 %, jinak 1. Podle výskytu jména ve zdroji ho používá 8 z 13 případů modulu (č. 1, 2, 3, 6, 7, 8, 11, 13); dále helper [`_render`](#symbol-2b2357ce6dc7763c).

<a id="symbol-2b2357ce6dc7763c"></a>
#### `_render`

**ID:** `SYMBOL-2b2357ce6dc7763c` · **Umístění:** `153–170` · **Role:** pomocná definice

Vstupy: slovník `advanced` (výchozí z [`_adv_vse`](#symbol-306ac58b5c007714)) a jazyk (`cs`). Doplní profil 3,9–7,8 mmol/l a TIR 80 %, sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s pevnými CGM hodnotami a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez snapshotů. Bez databáze; čas je aktuální UTC. Podle výskytu jména ve zdroji ho používá 12 z 13 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13).

<a id="symbol-88c9f1a80fdd7ade"></a>
#### `_bez_dnesnich`

**ID:** `SYMBOL-88c9f1a80fdd7ade` · **Umístění:** `173–174` · **Role:** pomocná definice

Vstup: HTML. Vrátí seznam řetězců z `DNES`, které v HTML jsou. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 7, 11).

<a id="symbol-7d80da34bcb7476a"></a>
#### `_radek_reboundu`

**ID:** `SYMBOL-7d80da34bcb7476a` · **Umístění:** `177–179` · **Role:** pomocná definice

Vstup: HTML. Vyřízne úsek od `Post-hypo Rebound Rate</b>` po první `</td></tr>` za následujícím řádkem tabulky `<tr class="dr">`. Vyhodí výjimku, pokud značka chybí. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 1, 2).

## Modul 2: `test_d6_4b_vzorce_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_4b_vzorce_2026_10_05.py`

Serverový modul D6-4b (5. 10. 2026) hlídá texty karet „vzorce v datech“ z [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075): „Hypo po korekci“ a „Inzulin ve dnech s nižším Wellness Score“ bez tvrzení o příčině, prahy spuštění, okno 3 h a klíče katalogu. Vzorce počítá helper [`_vzorce`](#symbol-9c3e15342ba2c11c) pod nastaveným jazykem, report vykreslí [`_render`](#symbol-ba31ad126e75f6a5). Docstring uvádí, že prahy spuštění a data se nemění; modul to ověřuje jen pro vyjmenované hodnoty a textem zdroje funkce. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-e5d666259f925d62"></a>
#### 1. Karta „Hypo po korekci“ má popisný text

**ID:** `SYMBOL-e5d666259f925d62` · **Funkce:** `59–65` · **Původní název:** `test_hypo_po_korekci_popis_dat_2026_10_05`

**Příprava:** [`_vzorce`](#symbol-9c3e15342ba2c11c) se 4 korekcemi s následným hypem (`correction_overshoot_count = 4`), česky.

**Požadovaný assert contract:** Karta s titulkem `Hypo po korekci` existuje, text je přesně „Po 4 korekcích bez jídla přišla do 3 h hypoglykémie. Korekce a jejich odstup probrat s lékařem.“, tón `watch` a titulek ani text neobsahují žádnou z 9 frází `DNES`.

**Meze:** Volá [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) přímo, bez renderu. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text a tón karty a podmínku spuštění).

<a id="symbol-21681d448418b16f"></a>
#### 2. Práh tří korekcí a okno 3 h zůstávají

**ID:** `SYMBOL-21681d448418b16f` · **Funkce:** `68–74` · **Původní název:** `test_hypo_po_korekci_prah_a_okno_beze_zmeny_2026_10_05`

**Příprava:** [`_vzorce`](#symbol-9c3e15342ba2c11c) s 2 a 3 korekcemi; zdroj funkce přes `inspect.getsource`.

**Požadovaný assert contract:** Při 2 karta není, při 3 je. `er.KOREKCE_OKNO_DO` má 3 × 3 600 s. Zdroj [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) obsahuje `if corr_over >= 3:` a neobsahuje `report.pattern.overcorrection`.

**Meze:** Podmínka spuštění se ověřuje dvěma hodnotami a textem zdroje; hodnota okna je konstanta, ne výpočet. Prahy se zde nehodnotí. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text a tón karty a podmínku spuštění).

<a id="symbol-b43f8217d74665b1"></a>
#### 3. U metody `tdd_fallback` mluví karta o denní dávce

**ID:** `SYMBOL-b43f8217d74665b1` · **Funkce:** `79–84` · **Původní název:** `test_wellness_davka_metoda_tdd_fallback_denni_davka_2026_10_05`

**Příprava:** [`_vzorce`](#symbol-9c3e15342ba2c11c) s `ir_method = "tdd_fallback"` a `ir_modifier` 22.

**Požadovaný assert contract:** Karta „Inzulin ve dnech s nižším Wellness Score“ má přesný text „Ve dnech s Wellness Score pod 60 byla průměrná denní dávka o 22 % vyšší než v ostatních dnech — souvislost, ne příčina.“ a žádnou frázi `DNES`.

**Meze:** Hodnota 22 % je vstup testu, ne výpočet. Vazba: [CALC-REPORT-IR-EXPLORATORY](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-5932161f835f7186"></a>
#### 4. U metody AUC nebo bez metody karta nemluví o denní dávce

**ID:** `SYMBOL-5932161f835f7186` · **Funkce:** `88–94` · **Dekorátor:** ř. 87 · **Původní název:** `test_wellness_davka_metoda_auc_bez_denni_davky_2026_10_05`

**Příprava:** Parametrizace `metoda`: `tdd_per_meal_auc` a `None` (bez klíče `ir_method`), 2 instance.

**Požadovaný assert contract:** Karta existuje, text neobsahuje `denní dávka`, obsahuje `na jednotku plochy pod křivkou glykémie po jídlech (AUC)` a `o 22 % víc inzulinu než v ostatních dnech — souvislost, ne příčina.` a žádnou frázi `DNES`.

**Meze:** Že chybějící metoda vede na text AUC, test dokládá jen pro tuto jednu hodnotu modifikátoru. Vazba: [CALC-REPORT-IR-EXPLORATORY](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-54fbc68577eb1837"></a>
#### 5. Práh modifikátoru 15 a přípona o podílu korekcí zůstávají

**ID:** `SYMBOL-54fbc68577eb1837` · **Funkce:** `97–103` · **Původní název:** `test_wellness_davka_prah_a_pripona_beze_zmeny_2026_10_05`

**Příprava:** [`_vzorce`](#symbol-9c3e15342ba2c11c) s `ir_modifier` 14,9, `None` a 15,0 (s podílem korekcí 45 %); zdroj funkce.

**Požadovaný assert contract:** Při 14,9 a `None` karta není; při 15,0 text končí `souvislost, ne příčina. Podíl korekcí je 45 %.`. Zdroj [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) obsahuje `ir_mod >= 15` a neobsahuje `report.pattern.reactive.text`.

**Meze:** Při 15,0 test kartu nekontroluje na `None` a přistupuje k ní přímo. Prahy se zde nehodnotí. Vazba: [CALC-REPORT-IR-EXPLORATORY](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-1b18c0805a48a6b3"></a>
#### 6. V CZ reportu jsou obě karty bez dřívějších frází

**ID:** `SYMBOL-1b18c0805a48a6b3` · **Funkce:** `126–131` · **Původní název:** `test_zadny_text_dnes_v_cz_reportu_d6_4b_2026_10_05`

**Příprava:** Pro metody `tdd_per_meal_auc` a `tdd_fallback` render [`_render`](#symbol-ba31ad126e75f6a5) se vzorci z [`_vzorce`](#symbol-9c3e15342ba2c11c).

**Požadovaný assert contract:** HTML obsahuje oba titulky a žádnou z 9 frází `DNES`.

**Meze:** Fráze se hledají v celém HTML, ne jen v kartách. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text a tón karty a podmínku spuštění).

<a id="symbol-83598d133a2dc812"></a>
#### 7. Pět klíčů vzorců D6 je v obou katalozích a staré klíče překorigování ne

**ID:** `SYMBOL-83598d133a2dc812` · **Funkce:** `134–146` · **Zmrazený rozsah (historie):** `134–142` · **Původní název:** `test_klice_d6_4b_v_obou_katalozich_2026_10_05`

**Příprava:** Pevný seznam pěti klíčů `report.pattern.…_d6.…`.

**Požadovaný assert contract:** Každý je v `cs.MESSAGES` i `en.MESSAGES` s odlišným textem; `report.pattern.overcorrection.title` a `.text` nejsou v žádném katalogu; `report.pattern.reactive.text` je v obou.

**Meze:** Komentář uvádí, že `reactive.text` se dál používá; případ 2.5 zároveň požaduje, aby nebyl ve zdroji `_detect_patterns`. Kde se klíč používá, test neověřuje. Vazba: bez CALC karty (případ kontroluje klíče katalogu textů, ne glykemické hodnoty).

<a id="symbol-0a769c2814db12f2"></a>
#### 8. Anglický report vzorců je bez češtiny a bez starých výrazů

**ID:** `SYMBOL-0a769c2814db12f2` · **Funkce:** `150–161` · **Dekorátor:** ř. 149 · **Zmrazený rozsah (historie):** `146–157` · **Původní název:** `test_anglicky_report_bez_cestiny_d6_4b_2026_10_05`

**Příprava:** Parametrizace `metoda`: `tdd_per_meal_auc` a `tdd_fallback` (2 instance); vzorce i render v `en`.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; HTML obsahuje `Hypo after a correction`, `After 4 corrections without a meal, hypoglycaemia followed within 3 h.` a `an association, not a cause` a neobsahuje `overcorrection`, `chasing`, `Reactive` ani `dosing style`. U AUC metody 600 znaků za titulkem karty neobsahuje `daily dose`.

**Meze:** Úsek za titulkem má pevnou délku 600 znaků. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d6-4b-vzorce-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_4b_vzorce_2026_10_05.py` · **Umístění:** `1–161` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje změny S5-18 a S5-17 v `routers/export_report.py` a prahy spuštění (aspoň 3 hypa po korekci, modifikátor aspoň 15). Importuje `inspect`, `pytest`, katalogy `cs` a `en`, `export_report` jako `er` a `report_html` jako `rh`. Konstanty `UTC` a `DNES` (9 dřívějších frází s diakritikou) nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; dva případy jsou parametrizované (po 2 instancích). Modul 5 tohoto balíku importuje jeho `_render`.

<a id="symbol-9c3e15342ba2c11c"></a>
#### `_vzorce`

**ID:** `SYMBOL-9c3e15342ba2c11c` · **Umístění:** `38–50` · **Role:** pomocná definice

Vstupy: počet korekcí s následným hypem (4), modifikátor (22,0), metoda (`tdd_per_meal_auc`; `None` klíč odstraní), podíl korekcí (10 %) a jazyk. Sestaví minimální `advanced`, nastaví kontextovou proměnnou jazyka `er._report_locale_var`, vrátí výstup [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) a jazyk v `finally` vrátí. Podle výskytu jména ve zdroji ho používá 7 z 8 případů modulu (č. 1, 2, 3, 4, 5, 6, 8).

<a id="symbol-0e3c6fe8f1cefc22"></a>
#### `_karta`

**ID:** `SYMBOL-0e3c6fe8f1cefc22` · **Umístění:** `53–54` · **Role:** pomocná definice

Vstupy: seznam karet a titulek. Vrátí první kartu s tímto titulkem, jinak `None`. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-ba31ad126e75f6a5"></a>
#### `_render`

**ID:** `SYMBOL-ba31ad126e75f6a5` · **Umístění:** `108–123` · **Role:** pomocná definice

Vstupy: seznam karet `patterns` a jazyk. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s profilem 3,9–10,0 mmol/l a TIR 80 % a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 6, 8). Mimo tento soubor ho importuje modul 5 jako `_render_vzorce`.

## Modul 3: `test_d6_8_doporuceni_bez_zdroje_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_8_doporuceni_bez_zdroje_2026_10_05.py`

Serverový modul D6-8 (5. 10. 2026, rozhodnutí 4) hlídá, že z reportu zmizela doporučení a cíle bez zdroje v registru (kroky, spánek, fáze spánku, PPG, HbA1c, BMI, krevní tlak, čáry cílů v grafech, SD a pokrytí senzoru) a popis dat zůstal. Jeden render s bohatými daty skládá helper [`_render`](#symbol-0a92221a890e26cd) a sdílí ho fixture [`html_cs`](#symbol-6111110c45706f55) s rozsahem modulu. Report vykreslí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad modely [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) bez databáze. Docstring uvádí běh bez DB s volbou `--noconftest`; jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-1ab950694ac60d9f"></a>
#### 1. Stráž: render opravdu vykreslil dotčené sekce

**ID:** `SYMBOL-1ab950694ac60d9f` · **Funkce:** `153–162` · **Původní název:** `test_render_obsahuje_vsechny_sekce_d6_8_2026_10_05`

**Příprava:** Fixture [`html_cs`](#symbol-6111110c45706f55). Docstring: stráž, že render vykreslil sekce, které bod mění.

**Požadovaný assert contract:** HTML obsahuje 9 značek sekcí (např. `Fyzická aktivita x Glykemie`, `Postprandiální glykemie (PPG)`, `Krevní tlak (8 měření)`, `Nejslabší složky skóre`, `Aktivita senzoru`) a neobsahuje `Co zlepšit`.

**Meze:** Přítomnost nadpisů neříká nic o jejich obsahu; ten kontrolují další případy. Vazba: bez CALC karty (případ kontroluje přítomnost sekcí, ne výpočet).

<a id="symbol-20103d8a23b5d14f"></a>
#### 2. Žádné ze smazaných doporučení a cílů bez zdroje není v CZ reportu

**ID:** `SYMBOL-20103d8a23b5d14f` · **Funkce:** `166–167` · **Dekorátor:** ř. 165 · **Původní název:** `test_smazany_text_neni_v_cz_reportu_2026_10_05`

**Příprava:** Parametrizace `text` přes n-tici `_SMAZANE` (38 řetězců, 38 instancí): mimo jiné doporučení kroků a spánku, staré tvary reference AASM, „Postprandiální cíl“, cíl HbA1c podle ADA, kategorie TK a BMI podle WHO, popisky čar cílů a cíl SD; fixture [`html_cs`](#symbol-6111110c45706f55).

**Požadovaný assert contract:** Řetězec instance není v HTML.

**Meze:** Hledá jen přesné řetězce; komentáře uvádějí, že D8-8 vrátil věty s AASM a WHO v jiném tvaru s citací, a proto se hlídají jen staré tvary. Vazba: bez CALC karty (případ kontroluje nepřítomnost vyjmenovaných textů, ne výpočet).

<a id="symbol-a9300b42003155dd"></a>
#### 3. Popis kroků a délky spánku zůstává, rada ke spánkové hygieně ne

**ID:** `SYMBOL-a9300b42003155dd` · **Funkce:** `170–182` · **Zmrazený rozsah (historie):** `170–181` · **Původní název:** `test_kroky_spanek_popis_dat_zustava_2026_10_05`

**Příprava:** Fixture [`html_cs`](#symbol-6111110c45706f55) (průměr 6 200 kroků, spánek 6,4 h).

**Požadovaný assert contract:** HTML obsahuje `Průměrný počet kroků za den: 6&#160;200 kroků.</span>` (tisíce nezlomitelnou mezerou), ne tvar s čárkou, a `Průměrná délka spánku: 6,4h za noc.</small>`; neobsahuje `dostatečná délka, tma a chlad v ložnici` ani `spánková hygiena` a obsahuje položku `<li style="margin:4px 0"><b>Spánek</b></li>`.

**Meze:** Položka se jménem složky dokládá jen přítomnost jména, ne pořadí nejslabších složek. Vazba: [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md), [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md), [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-90211701e00ef31a"></a>
#### 4. Fáze spánku jsou jen procenta bez značek a reference

**ID:** `SYMBOL-90211701e00ef31a` · **Funkce:** `185–191` · **Zmrazený rozsah (historie):** `184–190` · **Původní název:** `test_faze_spanku_jen_procenta_bez_znacek_2026_10_05`

**Příprava:** Fixture [`html_cs`](#symbol-6111110c45706f55); blok od `Slo&#382;en&#237; sp&#225;nku (6` do 40 znaků za `Pr&#367;m. d&#233;lka`.

**Požadovaný assert contract:** Blok obsahuje `>10.0%<`, `>18.0%<`, `>62.0%<` a `>6.4h<` a neobsahuje značku zatržení, varovný trojúhelník ani `pod referenc`.

**Meze:** Desetinná tečka v procentech fází je očekávání testu, ne kontrola jazykového formátu. Vazba: [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md).

<a id="symbol-d92e084595ecc3eb"></a>
#### 5. Krevní tlak ukazuje hodnoty a trend bez kategorie

**ID:** `SYMBOL-d92e084595ecc3eb` · **Funkce:** `194–201` · **Zmrazený rozsah (historie):** `193–200` · **Původní název:** `test_tk_hodnoty_a_trend_zustavaji_bez_kategorie_2026_10_05`

**Příprava:** Fixture [`html_cs`](#symbol-6111110c45706f55); data [`_bp`](#symbol-a97b3a59fa87836f) (8 měření kolem 151/95 mmHg, klasifikace `stage2`). Blok od `Krevní tlak (8 měření)` po `</table>`.

**Požadovaný assert contract:** Blok obsahuje `>151/95<`, `mmHg</div>`, hlavičku tabulky `<th>Datum</th><th>TK (mmHg)</th><th>Puls</th></tr>` a `Stabilní`; [`_classify_bp`](../backend/report-zdravi-laboratore.md#symbol-48f46b0456cca546) je volatelná.

**Meze:** Že klasifikace zůstává v datech, dokládá jen `callable(er._classify_bp)`; nepřítomnost sloupce kategorie hlídá případ 3.2 přes `<th>Klasifikace</th>`. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-ce38efe97423c755"></a>
#### 6. BMI je číslo; nadváhu podle WHO uvádí hlavička s citací

**ID:** `SYMBOL-ce38efe97423c755` · **Funkce:** `204–212` · **Zmrazený rozsah (historie):** `203–211` · **Původní název:** `test_bmi_jen_cislo_2026_10_05`

**Příprava:** Fixture [`html_cs`](#symbol-6111110c45706f55) (90 kg, 180 cm, poslední BMI 27,8).

**Požadovaný assert contract:** HTML obsahuje `BMI&nbsp;27,8&nbsp;&#8212; nadváha (WHO)<sup` a neobsahuje starý tvar `BMI&nbsp;27.8&nbsp;(Nad`; karta „Poslední BMI“ obsahuje `>27,8<` a neobsahuje `Nadvaha`.

**Meze:** Citace za hlavičkou se kontroluje jen začátkem `<sup`, ne klíčem zdroje. Vazba: bez CALC karty (BMI přijatou CALC kartu nemá; případ kontroluje text hlavičky a karty).

<a id="symbol-a8fd3a27b133626e"></a>
#### 7. Zdroj šablony nemá staré popisky čar cílů ani čáru +0,5 °C u Oury

**ID:** `SYMBOL-a8fd3a27b133626e` · **Funkce:** `215–226` · **Zmrazený rozsah (historie):** `214–225` · **Původní název:** `test_grafy_bez_cilovych_car_oura_zustava_2026_10_05`

**Příprava:** Text zdroje modulu `routers.report_html` přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj neobsahuje `Cíl SYS 130`, `Cíl DIA 80`, `content:'Cíl <7%'`, `Nadváha 25`, `sysTarget`, `diaTarget`, `who25` ani `content:'+0.5°C'`.

**Meze:** Název případu („oura_zustava“) a docstring modulu (ř. 15, čára „+0.5°C“ u Oury zůstává do D7) tvrdí, že čára zůstává; kód na ř. 226 požaduje, aby ve zdroji nebyla (komentář ř. 224–225 popisuje odstranění v D7-6); platí kód. Kontroluje text zdroje, ne vykreslené grafy; nové popisky čar hlídá podle komentáře jiný modul. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, ne výpočet).

<a id="symbol-55886bc9ced87bcc"></a>
#### 8. Pokrytí senzoru má hranici 70 % s citací a bez dřívějších 85 %

**ID:** `SYMBOL-55886bc9ced87bcc` · **Funkce:** `229–232` · **Zmrazený rozsah (historie):** `228–231` · **Původní název:** `test_pokryti_senzoru_70_s_citaci_bez_85_2026_10_05`

**Příprava:** Fixture [`html_cs`](#symbol-6111110c45706f55) (aktivita senzoru 80 %).

**Požadovaný assert contract:** HTML odpovídá regulárním výrazům `Pod 70% snižuje spolehlivost metrik` a `Pod 70% berte metriky s rezervou`, každý následovaný značkou citace s číslem (`_CIT`); 600 znaků za `Aktivita senzoru` neobsahuje `85%`.

**Meze:** Klíč citace se nekontroluje, jen přítomnost číslované značky. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-8ac6ce676c338bb9"></a>
#### 9. Definice SD zůstává bez cíle

**ID:** `SYMBOL-8ac6ce676c338bb9` · **Funkce:** `235–237` · **Zmrazený rozsah (historie):** `234–236` · **Původní název:** `test_sd_definice_zustava_bez_cile_2026_10_05`

**Příprava:** Fixture [`html_cs`](#symbol-6111110c45706f55).

**Požadovaný assert contract:** HTML obsahuje `<b>SD</b> = směrodatná odchylka glykemie` a `Průměrná vzdálenost hodnot od průměru.</td>`.

**Meze:** Nepřítomnost dřívějšího cíle SD hlídá případ 3.2. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-d5721da5e9f1dc7f"></a>
#### 10. Anglický report D6-8 je přeložený a bez starých doporučení

**ID:** `SYMBOL-d5721da5e9f1dc7f` · **Funkce:** `240–269` · **Zmrazený rozsah (historie):** `239–268` · **Původní název:** `test_anglicky_report_bez_cestiny_d6_8_2026_10_05`

**Příprava:** Vlastní render [`_render`](#symbol-0a92221a890e26cd) s `locale="en"` (ne fixture).

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; HTML obsahuje 11 anglických fragmentů (např. `Mean number of steps per day: 6,200 steps.`, `Weakest score components`, `Below 70% reduces the reliability of metrics<sup`) a neobsahuje 10 českých zbytků ani `Sleep hygiene` a 14 starých anglických výrazů (např. `ACC/AHA`, `Overweight`, `>=85%`, `0.33`).

**Meze:** Podle komentáře se zbylé „ADA 2024/2025“ mimo řádky D6-8 záměrně nehlídají. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d6-8-doporuceni-bez-zdroje-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_8_doporuceni_bez_zdroje_2026_10_05.py` · **Umístění:** `1–269` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje body D6-8 (kroky, spánek, fáze spánku, PPG, HbA1c, BMI, TK, čáry cílů, SD a pokrytí senzoru) a uvádí běh bez DB s `--noconftest`. Importuje `re`, `pytest`, `export_report` jako `er`, `report_html` jako `rh` a `services.glucose_stats` jako `gs`. Konstanty `UTC`, `_SMAZANE` (38 řetězců) a `_CIT` (regulární výraz číslované citace) nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný (38 instancí).

<a id="symbol-d39a707c44edf7ad"></a>
#### `_blok`

**ID:** `SYMBOL-d39a707c44edf7ad` · **Umístění:** `65–68` · **Role:** pomocná definice

Bez vstupu. Vrátí statistiku bloku: TIR 80 %, TBR1 0,5 %, TBR2 0 %, TAR1 19,5 %, průměr 7,0 mmol/l, 500 měření, minimum 3,5 mmol/l. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-0a92221a890e26cd).

<a id="symbol-a97b3a59fa87836f"></a>
#### `_bp`

**ID:** `SYMBOL-a97b3a59fa87836f` · **Umístění:** `71–78` · **Role:** pomocná definice

Bez vstupu. Vrátí souhrn krevního tlaku: 8 měření (systola 150–152, diastola 95 mmHg, puls 70) s klasifikací `stage2`, průměr 151/95, trend stabilní. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-0a92221a890e26cd).

<a id="symbol-4ee22aad8cfbea53"></a>
#### `_trend`

**ID:** `SYMBOL-4ee22aad8cfbea53` · **Umístění:** `81–85` · **Role:** pomocná definice

Vstup: seznam hodnot. Vrátí dostupný rostoucí trend s posledním číslem a datovanými měřeními od 1. 9. 2026. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-0a92221a890e26cd).

<a id="symbol-0a92221a890e26cd"></a>
#### `_render`

**ID:** `SYMBOL-0a92221a890e26cd` · **Umístění:** `88–145` · **Role:** pomocná definice

Vstup: jazyk. Sestaví `advanced` s profilem (90 kg, 180 cm), bloky noc, den a pozdní večer z [`_blok`](#symbol-d39a707c44edf7ad), aktivitou (6 200 kroků), spánkem 6,4 h, fázemi spánku, PPG, TK z [`_bp`](#symbol-a97b3a59fa87836f), trendy HbA1c, hmotnosti a BMI z [`_trend`](#symbol-4ee22aad8cfbea53) a Wellness Score 55 se slabým spánkem; CGM má GRI 25 a zónu z [`gri_zone`](../backend/glykemicka-knihovna.md#symbol-8dfc623b0b9d4177). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 10); dále helper [`html_cs`](#symbol-6111110c45706f55).

<a id="symbol-6111110c45706f55"></a>
#### `html_cs`

**ID:** `SYMBOL-6111110c45706f55` · **Umístění:** `149–150` · **Role:** pomocná definice

Fixture s rozsahem `module`: jednou zavolá [`_render`](#symbol-0a92221a890e26cd) česky a HTML sdílí. Jménem ji žádá 8 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 8 a 9).

## Modul 4: `test_d6_9_grep_tistene_texty_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_9_grep_tistene_texty_2026_10_05.py`

Serverový modul D6-9 (5. 10. 2026) je strážní grep na konci balíku D6, rozšířený 6. 10. 2026 o fráze Z-1 z balíků D7 a D8. Nevykresluje report: helper [`_tistene_retezce`](#symbol-e0de6c4391fbdfbf) staticky parsuje soubor šablony `routers/report_html.py` modulem `ast` a vrací jeho řetězcové konstanty bez docstringů; helper [`_pouzite_klice`](#symbol-16d408f74bef2755) hledá klíče `report.…` v textu šablony a `routers/export_report.py`. Cesty k oběma souborům jsou odvozené od umístění testu. Konstanty modulu (`_SABLONA`, `ZAKAZANE` 13 frází, `AASM_POVOLENO_D88`, `ZAKAZANE_Z1` 18 frází, `ZAKAZANE_Z1_KATALOG_CS` 17 a `ZAKAZANE_Z1_KATALOG_EN` 11 frází, `_EXPORT`) nemají vlastní identitu. Jedna ze zakázaných frází je dřívější věta o povaze aplikace; zde se neopisuje. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-cb4a2029539d7405"></a>
#### 1. Zakázané fráze D6 nejsou v tištěných řetězcích šablony

**ID:** `SYMBOL-cb4a2029539d7405` · **Funkce:** `50–52` · **Dekorátor:** ř. 49 · **Původní název:** `test_zakazana_fraze_neni_v_tistenych_textech_2026_10_05`

**Příprava:** Parametrizace `fraze` přes `ZAKAZANE` (13 frází, 13 instancí): mimo jiné hodnocení kompenzace, `Doporučeno`, ruční `ADA 2024` a `ADA 2025`, tři staré tvary AASM, `naznačuje nedostatečný`, `&gt;3U`, `Konzistentní se semafory`, dvě podoby pásma 0,5–0,7 a dřívější věta o povaze aplikace (neopisuje se). Řetězce dodá [`_tistene_retezce`](#symbol-e0de6c4391fbdfbf).

**Požadovaný assert contract:** Žádný řetězec šablony frázi neobsahuje (seznam nálezů je prázdný).

**Meze:** Jde o grep konstant zdroje, ne renderu; texty z katalogů `locales` ani spojené za běhu tento případ nevidí. Docstring modulu (ř. 6) řadí mezi fráze, které nesmějí zůstat, AASM obecně; kód (ř. 26–29 a 56–63) zakazuje jen staré tvary a jednu větu s AASM výslovně povoluje (komentář ř. 22–25 popisuje návrat věty v D8-8); platí kód. Vazba: bez CALC karty (případ kontroluje text zdroje šablony nebo katalogu, ne glykemické hodnoty).

<a id="symbol-34f4364e347f0456"></a>
#### 2. „AASM“ smí být v šabloně jen v jediné větě D8-8

**ID:** `SYMBOL-34f4364e347f0456` · **Funkce:** `59–63` · **Původní název:** `test_aasm_jen_veta_d8_8_2026_10_06`

**Příprava:** Řetězce z [`_tistene_retezce`](#symbol-e0de6c4391fbdfbf) obsahující `AASM`, zkrácené na 80 znaků. Konstanta `AASM_POVOLENO_D88` je začátek povolené věty.

**Požadovaný assert contract:** Seznam nálezů je přesně `[AASM_POVOLENO_D88]`, tedy jediný řetězec, jehož prvních 80 znaků je `AASM doporučuje dospělým` včetně koncové mezery.

**Meze:** Porovnání je přesné: povolený řetězec musí být kratší než 80 znaků a končit mezerou; citaci LX5-04 test nekontroluje. Vazba: bez CALC karty (případ kontroluje text zdroje šablony nebo katalogu, ne glykemické hodnoty).

<a id="symbol-1c9f731a6b67923b"></a>
#### 3. Fráze Z-1 z balíků D7 a D8 nejsou v tištěných řetězcích šablony

**ID:** `SYMBOL-1c9f731a6b67923b` · **Funkce:** `102–104` · **Dekorátor:** ř. 101 · **Původní název:** `test_z1_zakazana_fraze_neni_v_tistenych_textech_2026_10_06`

**Příprava:** Parametrizace `fraze` přes `ZAKAZANE_Z1` (18 frází, 18 instancí): „hlavne v noci“, „typicky noc“, tvary „Red Flag“, „Vysoké riziko“, „anomalie“, šipky se „zlepšení/zhoršení“ a „lepší/horší kompenzace“.

**Požadovaný assert contract:** Žádný řetězec z [`_tistene_retezce`](#symbol-e0de6c4391fbdfbf) frázi neobsahuje.

**Meze:** Podle komentáře samotné „Zlepseni“ zakázané není (věta s citací L4-01); hlídají se jen tvary u šipek. Vazba: bez CALC karty (případ kontroluje text zdroje šablony nebo katalogu, ne glykemické hodnoty).

<a id="symbol-10b97f03096ab4dc"></a>
#### 4. Texty klíčů, které šablona a export jmenují, nemají fráze Z-1

**ID:** `SYMBOL-10b97f03096ab4dc` · **Funkce:** `116–129` · **Původní název:** `test_z1_katalog_pouzitych_klicu_bez_zakazanych_frazi_2026_10_06`

**Příprava:** Klíče z [`_pouzite_klice`](#symbol-16d408f74bef2755); katalogy `cs` a `en` (`MESSAGES` sloučené s `REPORT_TEXTS`).

**Požadovaný assert contract:** Klíčů je víc než 20 (pojistka regulárního výrazu). Pro každý klíč s textovou hodnotou český text neobsahuje žádnou ze 17 frází `ZAKAZANE_Z1_KATALOG_CS` a anglický žádnou z 11 frází `ZAKAZANE_Z1_KATALOG_EN`.

**Meze:** Klíče skládané za běhu (bez doslovného výskytu v uvozovkách) regulární výraz nenajde; nepoužité klíče katalogu se nekontrolují. Vazba: bez CALC karty (případ kontroluje text zdroje šablony nebo katalogu, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d6-9-grep-tistene-texty-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_9_grep_tistene_texty_2026_10_05.py` · **Umístění:** `1–129` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje strážní grep D6-9 a uvádí, že před D6 byly fráze v tištěných řetězcích šablony; je to tvrzení autora testu. Importuje `ast`, `Path` a `pytest`. Konstanty `_SABLONA` a `_EXPORT` (cesty k `routers/report_html.py` a `routers/export_report.py` odvozené od polohy testu), `ZAKAZANE`, `AASM_POVOLENO_D88`, `ZAKAZANE_Z1`, `ZAKAZANE_Z1_KATALOG_CS` a `ZAKAZANE_Z1_KATALOG_EN` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; dva případy jsou parametrizované (13 a 18 instancí).

<a id="symbol-e0de6c4391fbdfbf"></a>
#### `_tistene_retezce`

**ID:** `SYMBOL-e0de6c4391fbdfbf` · **Umístění:** `33–46` · **Role:** pomocná definice

Bez vstupu. Přečte soubor šablony, parsuje ho `ast`, označí docstringy (první výraz s konstantou v modulu, funkci, asynchronní funkci a třídě) a vrátí seznam ostatních řetězcových konstant. Čte soubor při každém volání. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 3).

<a id="symbol-16d408f74bef2755"></a>
#### `_pouzite_klice`

**ID:** `SYMBOL-16d408f74bef2755` · **Umístění:** `107–113` · **Role:** pomocná definice

Bez vstupu. Z textu šablony a `routers/export_report.py` vrátí množinu klíčů ve tvaru `report.…` uvnitř jednoduchých nebo dvojitých uvozovek. Podle výskytu jména ve zdroji ho používá 1 ze 4 případů modulu (č. 4).

## Modul 5: `test_d7_1_karty_pravidel_2026_10_06.py`

**Zdroj:** `backend/tests/test_d7_1_karty_pravidel_2026_10_06.py`

Serverový modul D7-1 (6. 10. 2026, rozhodnutí majitele 2 a T-06) hlídá, že karty pravidel pro lékaře (plný report i souhrn) a karty „Vzorce v tvých datech“ nemají barvu hodnocení. Render a data přebírá z jiných testových modulů: [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8), [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-f77e90c96165bb5a) a [`_bazal_veta`](davka-korekce-a-reportove-kontrakty.md#symbol-45672f47fedf5a9c) z `test_d6_6_inzulin_bazal_nalacno_2026_10_05.py` a `_render` z modulu 2 tohoto balíku pod jménem `_render_vzorce`. Konstanty `NEUTRAL`, `STARE_PRAVIDLA` a `STARE_VZORCE` jsou n-tice barev. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-d8c02374abc01d7a"></a>
#### 1. Karty pravidel priority 1 a 2 jsou neutrální a štítky zůstávají

**ID:** `SYMBOL-d8c02374abc01d7a` · **Funkce:** `48–63` · **Původní název:** `test_karty_pravidel_neutralne_stitky_zustavaji_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8) nad daty [`_adv_dve_priority`](#symbol-98ed027086877443) (bazál 20 %, nalačno 7,3 mmol/l, noční TIR 90 %); karty vybere [`_karty_pravidel`](#symbol-8296995f80d8fdd7) podle štítků „Vysoká priorita“ a „Střední priorita“.

**Požadovaný assert contract:** Karet s „Vysoká priorita“ i se „Střední priorita“ je aspoň po 2 (plný report a souhrn); některá vysoká obsahuje větu [`_bazal_veta`](davka-korekce-a-reportove-kontrakty.md#symbol-45672f47fedf5a9c) pro 20 % a některá střední `Ranní glykemie nalačno 7,3 mmol/L je nad 7,2`. Žádná vybraná karta nemá `#C62828`, `#FFEBEE`, `#E65100` ani `#FFF3E0` a každá má `#ECEFF1`, `#607D8B` i `#37474F`. HTML nemá štítky v červeném ani oranžovém tučném písmu.

**Meze:** Karty se hledají regulárním výrazem podle stylu flexu; kartu s jiným stylem test nevidí. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-55ffc2f6f4fee9de"></a>
#### 2. Priorita 1 stojí v plném reportu i souhrnu před prioritou 2

**ID:** `SYMBOL-55ffc2f6f4fee9de` · **Funkce:** `66–70` · **Původní název:** `test_karty_pravidel_poradi_priorit_beze_zmeny_2026_10_06`

**Příprava:** Stejný render jako 5.1.

**Požadovaný assert contract:** Každý úsek HTML za `Vysoká priorita</b><br>` s větou bazálu 20 % obsahuje `Střední priorita</b><br>Ranní glykemie nalačno 7,3`.

**Meze:** Pokud by vysoká priorita v HTML nebyla, smyčka neproběhne a případ nic nepožaduje. Vazba: bez CALC karty (případ kontroluje pořadí karet, ne výpočet).

<a id="symbol-88a6f5c80de0bd60"></a>
#### 3. Karta bazálu 20 % nemá červenou ani oranžovou

**ID:** `SYMBOL-88a6f5c80de0bd60` · **Funkce:** `73–79` · **Původní název:** `test_karta_bazalu_20_bez_cervene_a_oranzove_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8) nad [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-f77e90c96165bb5a) s bazálem 20 %, nalačno 6,0, noční TIR 90 %. Docstring: model ze zadání.

**Požadovaný assert contract:** Existuje aspoň jedna karta „Vysoká priorita“ s větou bazálu 20 % a žádná taková nemá `#C62828` ani `#E65100`.

**Meze:** Pravidlo podílu bazálu nemá přijatou CALC kartu; podmínky jeho spuštění se nečetly. Vazba: bez CALC karty (podíl bazálu přijatou CALC kartu nemá; případ kontroluje barvu karty).

<a id="symbol-fec27eeecafe3c49"></a>
#### 4. Anglické karty pravidel jsou neutrální a bez češtiny

**ID:** `SYMBOL-fec27eeecafe3c49` · **Funkce:** `82–92` · **Původní název:** `test_anglicky_report_karty_neutralne_bez_cestiny_2026_10_06`

**Příprava:** Render dat [`_adv_dve_priority`](#symbol-98ed027086877443) v `en`; karty podle štítků „High priority“ a „Moderate priority“.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; existuje karta s `>High priority</b>` i s `>Moderate priority</b>`, žádná nemá čtyři staré barvy a HTML nemá české štítky.

**Meze:** Neutrální barvy se v angličtině kontrolují jen nepřítomností starých. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

<a id="symbol-d97077282ccf9b68"></a>
#### 5. Karty vzorců se třemi tóny mají stejný neutrální styl a pořadí

**ID:** `SYMBOL-d97077282ccf9b68` · **Funkce:** `110–122` · **Dekorátor:** ř. 109 · **Původní název:** `test_karty_vzorcu_vsechny_tony_neutralne_2026_10_06`

**Příprava:** Parametrizace `locale`: `cs` a `en` (2 instance). Render `_render_vzorce` (helper modulu 2) nad [`_vzorce_vsech_tonu`](#symbol-4e96875b4c1c1498); karty vyřízne [`_karta_vzorce`](#symbol-827cf31370d5ca77).

**Požadovaný assert contract:** Žádná karta nemá `#c47f2a`, `#2e7d5b` ani `#3b6ea5`; každá obsahuje `#607D8B` a `color:#37474F`. Po odstranění jména tónu a ikony jsou si karty rovné (jeden styl). Pořadí v HTML je watch, good, info.

**Meze:** Porovnání stylu odstraní jen jméno tónu a tři ikony; jiný rozdíl by test zachytil i v textu. Tóny jsou syntetické karty, ne výstup [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075). Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text a tón karty a podmínku spuštění).

<a id="symbol-6ca7a77a27275701"></a>
#### 6. Karta vzorce s tónem `watch` není oranžová

**ID:** `SYMBOL-6ca7a77a27275701` · **Funkce:** `125–128` · **Původní název:** `test_karta_vzorce_watch_neni_oranzova_2026_10_06`

**Příprava:** Render `_render_vzorce` jen s první kartou z [`_vzorce_vsech_tonu`](#symbol-4e96875b4c1c1498) (tón `watch`). Docstring: model ze zadání.

**Požadovaný assert contract:** HTML neobsahuje `#c47f2a`.

**Meze:** Kontroluje jednu barvu v celém HTML. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text a tón karty a podmínku spuštění).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d7-1-karty-pravidel-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d7_1_karty_pravidel_2026_10_06.py` · **Umístění:** `1–128` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje změny D7-1 (karty pravidel, karty vzorců) a modely ze zadání. Importuje `re`, `pytest`, z `tests.test_d6_6_inzulin_bazal_nalacno_2026_10_05` `_adv`, `_bazal_veta` a `_render` a z `tests.test_d6_4b_vzorce_2026_10_05` `_render` jako `_render_vzorce`. Konstanty `NEUTRAL`, `STARE_PRAVIDLA` a `STARE_VZORCE` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný (2 instance).

<a id="symbol-8296995f80d8fdd7"></a>
#### `_karty_pravidel`

**ID:** `SYMBOL-8296995f80d8fdd7` · **Umístění:** `33–40` · **Role:** pomocná definice

Vstupy: HTML a dvojice štítků. Regulárním výrazem (přes řádky) najde bloky od `<div style="display:flex;gap:Npx;align-items:flex-start;` po první `</span></div>` a vrátí ty, které obsahují některý štítek ve tvaru `>štítek</b><br>`. Docstring: karty plného reportu i souhrnu. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 3, 4).

<a id="symbol-98ed027086877443"></a>
#### `_adv_dve_priority`

**ID:** `SYMBOL-98ed027086877443` · **Umístění:** `43–45` · **Role:** pomocná definice

Bez vstupu. Vrátí data [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-f77e90c96165bb5a) s bazálem 20 %, nalačno 7,3 mmol/l a nočním TIR 90 %; podle komentáře vznikne pravidlo bazálu s prioritou 1 a nalačno s prioritou 2. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 2, 4).

<a id="symbol-4e96875b4c1c1498"></a>
#### `_vzorce_vsech_tonu`

**ID:** `SYMBOL-4e96875b4c1c1498` · **Umístění:** `95–100` · **Role:** pomocná definice

Bez vstupu. Vrátí tři syntetické karty vzorců s tóny `watch`, `good` a `info`, titulky „Vzorec …“ a ikonami jako HTML entity. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 5, 6).

<a id="symbol-827cf31370d5ca77"></a>
#### `_karta_vzorce`

**ID:** `SYMBOL-827cf31370d5ca77` · **Umístění:** `103–106` · **Role:** pomocná definice

Vstupy: HTML a titulek. Vyřízne úsek od posledního `<div style="background:#fff;` před titulkem po první `</div></div>` za ním. Podle výskytu jména ve zdroji ho používá 1 ze 6 případů modulu (č. 5).

## Modul 6: `test_d7_2_cas_v_rozmezi_trendy_2026_10_06.py`

**Zdroj:** `backend/tests/test_d7_2_cas_v_rozmezi_trendy_2026_10_06.py`

Serverový modul D7-2 (6. 10. 2026, rozhodnutí majitele 1) hlídá jeden práh TIR 70 % (žlutě pod ním, zeleně od něj) v KPI, kartách, souhrnu, denních čtverečcích a JS grafech, neutrální šipky vůči předchozímu měsíci, období a snapshotu, rámeček pracovní dny × víkend a tabulku 12 měsíců. Report vykreslí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad modely [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) bez databáze. Data skládají helpery [`_adv`](#symbol-171c20359e248da3), [`_mesic`](#symbol-10469154ed91b160), [`_blok`](#symbol-6817782b735e01b2) a [`_daily_tir`](#symbol-93bd46aeef5e8c6e), snapshoty [`_snapshoty`](#symbol-b9afcee92b4bb9ac). Konstanty `ZLUTA`, `ZELENA` a `CERVENA_ORANZOVA` jsou barvy. Modul 10 tohoto balíku importuje jeho `_render`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-ad6d7bb46bfae0ca"></a>
#### 1. TIR 60 % „nesplňuje cíl ≥ 70 %“ žlutě, bez třetího stupně

**ID:** `SYMBOL-ad6d7bb46bfae0ca` · **Funkce:** `120–139` · **Původní název:** `test_tir_60_nesplnuje_zlute_bez_cervene_2026_10_06`

**Příprava:** Render [`_render`](#symbol-506041beb7b8b12e) s TIR 60 %. Úsek KPI a souhrnu vyřízne [`_usek`](#symbol-d2539f0cf7060c92) od značky `TIR</div>` do `</div></div>`.

**Požadovaný assert contract:** HTML obsahuje `&#10007; Nesplňuje cíl &#8805;&#160;70 %` (exec KPI), `>Nesplňuje cíl &#8805;&#160;70 %</div>` (karta TIR), žlutou kartu `<div class="mc yellow"><div class="ml">Čas v rozmezí (TIR)</div>` a pravidlo `.mc.yellow .mv{color:#F9A825}`. KPI má `color:#F9A825` a žádnou ze čtyř barev `CERVENA_ORANZOVA`; souhrn má žlutý štítek. HTML nemá `&#9888; Pod cílem`, `>POD CÍLEM<`, `>Splňuje cíl</div>` ani `>Pod cílem</div>`.

**Meze:** Komentář o kartě TBR je jen vysvětlení; TBR test nekontroluje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-f0e06ae8839be5ee"></a>
#### 2. TIR 45 % má stejný štítek a barvu jako 60 %

**ID:** `SYMBOL-f0e06ae8839be5ee` · **Funkce:** `142–153` · **Původní název:** `test_tir_45_stejny_text_a_barva_jako_60_2026_10_06`

**Příprava:** Vnořená funkce [`test_tir_45_stejny_text_a_barva_jako_60_2026_10_06._kpi`](#symbol-a253b476d59044d6) vykreslí report pro 45 a 60 % a z úseku KPI nahradí číslo TIR (s desetinnou čárkou) značkou X.

**Požadovaný assert contract:** Úseky KPI pro 45 a 60 % jsou po náhradě shodné, obsahují `&#10007; Nesplňuje cíl` a nemají `#C62828`; HTML pro 45 % neobsahuje `&#10007; Nesplňuje cíl</div>` (dřívější tvar bez prahu).

**Meze:** Shoda se kontroluje jen v úseku exec KPI. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-8d33222b1b1f7fce"></a>
#### 3. TIR 80 % splňuje cíl zeleně

**ID:** `SYMBOL-8d33222b1b1f7fce` · **Funkce:** `156–160` · **Původní název:** `test_tir_80_splnuje_zelene_2026_10_06`

**Příprava:** Render s TIR 80 %.

**Požadovaný assert contract:** Úsek KPI obsahuje `color:#2E7D32` a `&#10003; Splňuje cíl &#8805;&#160;70 %`; HTML obsahuje `<div class="mc green"><div class="ml">Čas v rozmezí (TIR)</div>`.

**Meze:** Hodnota přesně na hranici 70 % se nezkouší. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-31e90ff906f9072e"></a>
#### 4. Karty Noc, Den a Pozdní večer jsou při TIR 60 i 45 % žluté

**ID:** `SYMBOL-31e90ff906f9072e` · **Funkce:** `164–169` · **Dekorátor:** ř. 163 · **Původní název:** `test_karty_noc_den_vecer_zlute_2026_10_06`

**Příprava:** Parametrizace `tir`: 60,0 a 45,0 (2 instance); bloky [`_blok`](#symbol-6817782b735e01b2) mají stejný TIR.

**Požadovaný assert contract:** Regulární výraz najde právě 3 velká čísla TIR (s čárkou) s barvou a ta barva je jen `#F9A825`.

**Meze:** Počet 3 vychází z hledaného stylu písma; jiné výskyty čísla s jiným stylem se nepočítají. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-811f71a6bd188dbc"></a>
#### 5. Denní čtverečky a legenda souhrnu nemají stupeň 50 %

**ID:** `SYMBOL-811f71a6bd188dbc` · **Funkce:** `172–178` · **Původní název:** `test_denni_ctverecky_a_legenda_souhrnu_bez_50_2026_10_06`

**Příprava:** Render s TIR 60 %; denní TIR [`_daily_tir`](#symbol-93bd46aeef5e8c6e) 80, 60 a 45 %. Úsek od `TIR den po dni` do `</div></div></div>`.

**Požadovaný assert contract:** Úsek nemá pozadí `#FB8C00` ani `#C62828` a má právě 2 žluté čtverečky (60 a 45 %); HTML nemá `50–70%` ani entitní tvar a má žlutou položku legendy `&lt;70%`.

**Meze:** Zelený čtvereček pro 80 % se nekontroluje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-61a843454f0b8eca"></a>
#### 6. JS grafy a denní karty mají jeden práh 70 %

**ID:** `SYMBOL-61a843454f0b8eca` · **Funkce:** `181–196` · **Původní název:** `test_js_grafy_a_denni_karty_jeden_prah_2026_10_06`

**Příprava:** Render s TIR 60 %; text souboru `rh.__file__`.

**Požadovaný assert contract:** HTML nemá `x.tir_percent>=50`, `x.tir>=50`, `x.tir>=85`, `d.tir_percent<50` ani `d.tir_percent>=50`; má výraz barvy denního TIR s `x.tir_percent>=70` a `const rf=d.has_severe_hypo&&!d.low_coverage;`. Zdroj šablony nemá `oranžová 50-70%` a má legendu `Barevný pruh = TIR vizuálně: zelená = cíl &#8805;&#160;{TIR_CIL_PCT_D72} % splněn, žlutá = nesplněn`.

**Meze:** Legenda denních karet se kontroluje jen textem zdroje, protože sekce se podle komentáře kreslí jen s denními profily. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-70566d1fcb4b9cd9"></a>
#### 7. Šipky vůči předchozímu kalendářnímu měsíci jsou neutrální

**ID:** `SYMBOL-70566d1fcb4b9cd9` · **Funkce:** `201–212` · **Původní název:** `test_sipky_vs_predchozi_mesic_neutralne_2026_10_06`

**Příprava:** Render s TIR 80 %; trend má měsíce 2026-07, 2026-08 (GMI 7,4, CV 30, TDD 60) a 2026-09 z [`_mesic`](#symbol-10469154ed91b160).

**Požadovaný assert contract:** HTML nemá `vs předchozí měsíc</div>`; regulární výraz najde právě 4 šipky „vs předchozí kalendářní měsíc“ (TIR, GMI, CV, TDD), jejich barvy jsou jen z `#455A64` a `#666` a `#455A64` mezi nimi je; aspoň jedna šipka začíná ↓ a aspoň jedna ↑.

**Meze:** Které metriky mají kterou šipku, test nepřiřazuje. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-775dc92bf267b1a6"></a>
#### 8. Srovnání s předchozím obdobím je neutrální

**ID:** `SYMBOL-775dc92bf267b1a6` · **Funkce:** `215–223` · **Původní název:** `test_srovnani_predchoziho_obdobi_neutralne_2026_10_06`

**Příprava:** Render s TIR 60 %; předchozí období má TIR 70 %. Úsek od `vs. předchozí období (` do `</div>`.

**Požadovaný assert contract:** Úsek nemá `#2E7D32` ani `#C62828`, má `#455A64` a šipku `&#11015;`; obal od posledního `<div` před značkou má `#ECEFF1` a ne `#f1f8e9`.

**Meze:** Jedna kombinace dat. Vazba: [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md).

<a id="symbol-f054f62a50d1e7d3"></a>
#### 9. Šipky mezi snapshoty jsou šedé, TIR pod 70 % žlutě

**ID:** `SYMBOL-f054f62a50d1e7d3` · **Funkce:** `238–248` · **Původní název:** `test_sipky_snapshotu_neutralne_tir_pod_70_zlute_2026_10_06`

**Příprava:** Sekce [`_build_snapshot_trend_section`](../backend/report-prahy.md#symbol-57677b9574cef9b3) nad dvěma snapshoty z [`_snapshoty`](#symbol-b9afcee92b4bb9ac) (TIR 72 → 60 %, CV 34 → 38, GRI 30 → 40).

**Požadovaný assert contract:** Sekce nemá šipky v `#C62828` ani `#2E7D32`, má aspoň 3 šedé šipky `#666`, nemá „zelená = zlepšení“ ani „červená = zhoršení“ a má větu `Šipka = směr změny vs. předchozí snapshot, bez hodnocení (šedá).`. TIR 60,0 je žlutě, ne červeně, TIR 72,0 zeleně.

**Meze:** Volá se jen sekce, ne celý report. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-1e1e5aea7bd0b686"></a>
#### 10. Legenda prahů barev snapshotů má citace

**ID:** `SYMBOL-1e1e5aea7bd0b686` · **Funkce:** `251–255` · **Původní název:** `test_legenda_snapshotu_s_citaci_v_reportu_2026_10_06`

**Příprava:** Render s TIR 60 % a snapshoty [`_snapshoty`](#symbol-b9afcee92b4bb9ac); úsek od `Trend metrik mezi reporty` do `</table>`.

**Požadovaný assert contract:** Úsek odpovídá regulárnímu výrazu „Prahy barev: TIR ≥ 70 %“ s číslovanou citací, „(pod tím žlutě)“ a „CV ≤ 36 %“ s citací.

**Meze:** Klíče citací (podle docstringu L4-01 a L4-08) test nekontroluje, jen číslované značky. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-f170a80da44d9281"></a>
#### 11. Rámeček pracovní dny × víkend je bez barvy rozdílu

**ID:** `SYMBOL-f170a80da44d9281` · **Funkce:** `260–271` · **Původní název:** `test_pracovni_dny_vikend_bez_barvy_rozdilu_2026_10_06`

**Příprava:** Render s TIR 60 %; pracovní dny TIR 60 %, víkend 45 %, rozdíl −15 p. b.

**Požadovaný assert contract:** Rámeček od posledního `<div` před `Víkendový TIR je nižší o` má `background:#ECEFF1;border-left:4px solid #607D8B` a žádnou ze šesti hodnoticích barev; HTML má 60,0 % i 45,0 % žlutě.

**Meze:** Kontroluje jen rámeček a dvě hodnoty. Vazba: [CALC-REPORT-WEEKDAY-WEEKEND](../../technika/report-heatmap-aktivita.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-916a841ed5174a49"></a>
#### 12. Tabulka 12 měsíců má počet hyp bez barvy a TIR pod 70 % žlutě

**ID:** `SYMBOL-916a841ed5174a49` · **Funkce:** `276–284` · **Původní název:** `test_tabulka_12_mesicu_hypo_bez_barvy_tir_zlute_2026_10_06`

**Příprava:** Render s TIR 60 %; úsek od `Dlouhodobý trend` do `</table>`.

**Požadovaný assert contract:** Řádek 2026-07 (TIR 45 %, 1 hypo) má `<td style="color:#333">1</td>` a žluté `45,0%`; tabulka nemá `#C62828`; řádek 2026-08 (0 hyp) má `<td style="color:#333">0</td>`.

**Meze:** Komentář „CV všude ≤ 36“ odpovídá datům [`_mesic`](#symbol-10469154ed91b160) (CV 33, 30 a 33). Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-def4431a7e0250b4"></a>
#### 13. Anglický report D7-2 je bez češtiny a s anglickými prahy

**ID:** `SYMBOL-def4431a7e0250b4` · **Funkce:** `290–304` · **Dekorátor:** ř. 289 · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_06`

**Příprava:** Parametrizace `tir`: 60,0 a 45,0 (2 instance); render v `en` se snapshoty. Navíc [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) nad českou větou legendy.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; HTML má `&#10007; Does not meet target &#8805;&#160;70 %`, `>Does not meet target &#8805;&#160;70 %</div>`, větu o šipce snapshotu a `Colour thresholds: TIR &#8805;&#160;70 %` a nemá `Below target</div>` ani `green = improvement`. Lokalizace legendy dá `Colour bar = TIR visually: green = target &#8805;&#160;70 % met, yellow = not met`.

**Meze:** Lokalizace legendy se volá na ručně zadaném řetězci, ne na renderu. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d7-2-cas-v-rozmezi-trendy-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d7_2_cas_v_rozmezi_trendy_2026_10_06.py` · **Umístění:** `1–304` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje body S5-25, S5-26, S5-56, S5-57 a S5-130 a modely testů (TIR 60 a 45 %, měsíc s 1 hypem, šipky TDD a GMI dolů, CV nahoru). Importuje `re`, `date`, `SimpleNamespace`, `pytest`, `export_report` jako `er` a `report_html` jako `rh`. Konstanty `UTC`, `ZLUTA`, `ZELENA` a `CERVENA_ORANZOVA` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; dva případy jsou parametrizované (po 2 instancích). Modul 10 tohoto balíku importuje jeho `_render`.

<a id="symbol-10469154ed91b160"></a>
#### `_mesic`

**ID:** `SYMBOL-10469154ed91b160` · **Umístění:** `41–45` · **Role:** pomocná definice

Vstupy: popisek měsíce, TIR v %, počet hyp a volitelně GMI (7,0 %), CV (33 %) a TDD (50 U). Vrátí řádek měsíčního trendu s průměrem 8,0 mmol/l a pokrytím 95 %. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_adv`](#symbol-171c20359e248da3).

<a id="symbol-6817782b735e01b2"></a>
#### `_blok`

**ID:** `SYMBOL-6817782b735e01b2` · **Umístění:** `48–51` · **Role:** pomocná definice

Vstup: TIR v %. Vrátí statistiku bloku s TBR1 1 %, TAR1 doplňkem do 99 %, průměrem 8,0 mmol/l, 500 měřeními a minimem 4,2 mmol/l. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_adv`](#symbol-171c20359e248da3).

<a id="symbol-171c20359e248da3"></a>
#### `_adv`

**ID:** `SYMBOL-171c20359e248da3` · **Umístění:** `54–86` · **Role:** pomocná definice

Vstup: TIR v %. Vrátí `advanced` s profilem 3,9–10,0 mmol/l, bloky noc, den a pozdní večer z [`_blok`](#symbol-6817782b735e01b2), trendem tří měsíců z [`_mesic`](#symbol-10469154ed91b160) (2026-07 TIR 45 % a 1 hypo; 2026-08 TIR 50 %, GMI 7,4, CV 30, TDD 60; 2026-09 s TIR modelu a 3 hypy), předchozím obdobím (TIR o 10 p. b. vyšší, GMI 7,4, TDD 60) a pracovními dny a víkendem (TIR 60 a 45 %). Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-506041beb7b8b12e).

<a id="symbol-93bd46aeef5e8c6e"></a>
#### `_daily_tir`

**ID:** `SYMBOL-93bd46aeef5e8c6e` · **Umístění:** `89–91` · **Role:** pomocná definice

Bez vstupu. Vrátí denní TIR pro 10., 11. a 12. 9. 2026: 80, 60 a 45 %. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-506041beb7b8b12e).

<a id="symbol-506041beb7b8b12e"></a>
#### `_render`

**ID:** `SYMBOL-506041beb7b8b12e` · **Umístění:** `94–110` · **Role:** pomocná definice

Vstupy: TIR v %, jazyk a volitelné snapshoty. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) (GMI 7,0 %, CV 33 %, průměrný TDD 50 U, denní TIR z [`_daily_tir`](#symbol-93bd46aeef5e8c6e), data z [`_adv`](#symbol-171c20359e248da3)) a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 12 z 13 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13). Mimo tento soubor ho volá modul 10 jako `d72._render`.

<a id="symbol-d2539f0cf7060c92"></a>
#### `_usek`

**ID:** `SYMBOL-d2539f0cf7060c92` · **Umístění:** `113–115` · **Role:** pomocná definice

Vstupy: HTML, začátek a konec. Vrátí úsek od první značky začátku po první značku konce za ní (začátek včetně, konec bez). Podle výskytu jména ve zdroji ho používá 7 z 13 případů modulu (č. 1, 2, 3, 5, 8, 10, 12).

<a id="symbol-a253b476d59044d6"></a>
#### `test_tir_45_stejny_text_a_barva_jako_60_2026_10_06._kpi` (vnořená funkce)

**ID:** `SYMBOL-a253b476d59044d6` · **Umístění:** `144–147` · **Role:** pomocná definice · **Vlastník:** [případ 6.2 `test_tir_45_stejny_text_a_barva_jako_60_2026_10_06`](#symbol-f0e06ae8839be5ee)

Vnořená funkce případu 6.2. Vstup: TIR v %. Vykreslí report přes [`_render`](#symbol-506041beb7b8b12e), vyřízne úsek exec KPI přes [`_usek`](#symbol-d2539f0cf7060c92) a v něm nahradí číslo TIR ve tvaru s desetinnou čárkou (např. „45,0%“) značkou X; vrátí HTML a upravený úsek. Vlastník ji volá dvakrát (45,0 a 60,0, ř. 148–149).

<a id="symbol-b9afcee92b4bb9ac"></a>
#### `_snapshoty`

**ID:** `SYMBOL-b9afcee92b4bb9ac` · **Umístění:** `228–235` · **Role:** pomocná definice

Bez vstupu. Vrátí dva snapshoty z vnořené funkce [`_snapshoty.s`](#symbol-41149071319cec42): 3. 10. 2026 (TIR 72 %, CV 34 %, GRI 30) a 5. 10. 2026 (TIR 60 %, CV 38 %, GRI 40). Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 9, 10, 13).

<a id="symbol-41149071319cec42"></a>
#### `_snapshoty.s` (vnořená funkce)

**ID:** `SYMBOL-41149071319cec42` · **Umístění:** `229–233` · **Role:** pomocná definice · **Vlastník:** [`_snapshoty`](#symbol-b9afcee92b4bb9ac)

Vnořená funkce helperu `_snapshoty`. Vstupy: datum, TIR, CV a GRI. Vrátí `SimpleNamespace` s datem, obdobím 14 dní a metrikami (stejné TIR jako `tir_pct` i `tir_std_pct`, GMI 7,0 %, průměr 8,0 mmol/l, TDD 50 U, pokrytí 95 %, meze 3,9–10,0, `metodika` 2). Vlastník ji volá dvakrát (ř. 234–235).

## Modul 7: `test_d7_6_interni_skore_nositelna_2026_10_06.py`

**Zdroj:** `backend/tests/test_d7_6_interni_skore_nositelna_2026_10_06.py`

Serverový modul D7-6 (6. 10. 2026) hlídá interní skóre a nositelnou elektroniku: číslo a štítek interního ukazatele `INTERNI_STITEK` (ze `services.report_zdroje`) bez hodnoticích barev u Wellness Score, označených dnů, Strain, Oury, SpO2, Body Battery, korelací, aktivity, laboratoře, porovnání dvou CGM, zón GRI a krevního tlaku. Report vykreslí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad modely [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) bez databáze. Data skládá [`_adv`](#symbol-f1f8b827c510a654), render [`_render`](#symbol-6cd459c489310073); fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6) a [`html_en`](#symbol-8469e103766548b0) sdílejí render s rozsahem modulu. Konstanta `HODNOTICI` je n-tice 14 barev, které nesmějí být v kontrolovaných úsecích; kontroluje je [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92). Modul 10 tohoto balíku importuje jeho `_render`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-51530422839c32f8"></a>
#### 1. Wellness Score 85 má štítek interního ukazatele bez hodnoticí barvy

**ID:** `SYMBOL-51530422839c32f8` · **Funkce:** `164–169` · **Původní název:** `test_wellness_skore_85_bez_zelene_se_stitkem_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); box od `GlucoBite Wellness Score` do `Co je GlucoBite Wellness Score?`.

**Požadovaný assert contract:** Box obsahuje `>85<`, `INTERNI_STITEK` a `rh.NEUTRALNI_RAMECEK_D73` a [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) v něm nic nenajde.

**Meze:** Hodnoty konstant štítku a rámečku se nečetly. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-24cb42b0346f9ea0"></a>
#### 2. Wellness Score 30 nemá hodnoticí barvu

**ID:** `SYMBOL-24cb42b0346f9ea0` · **Funkce:** `172–177` · **Původní název:** `test_wellness_skore_30_stejna_barva_jako_85_2026_10_06`

**Příprava:** Render se `score` 30 (kopie z [`_adv`](#symbol-f1f8b827c510a654)). Docstring: skóre 30 vypadá barevně stejně jako 85.

**Požadovaný assert contract:** [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) v boxu nic nenajde.

**Meze:** Shodu s boxem pro 85 test přímo neporovnává; kontroluje jen nepřítomnost 14 barev. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-3e58d62607440a90"></a>
#### 3. Místo „Red Flag“ report píše o označených dnech

**ID:** `SYMBOL-3e58d62607440a90` · **Funkce:** `182–190` · **Původní název:** `test_oznacene_dny_misto_red_flag_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); 4 dny s příznakem z 5.

**Požadovaný assert contract:** HTML nemá `Red Flag`, `dnů se skóre &lt;50` ani `Červené sloupce`; má `Označené dny (interní ukazatel):</strong> 4 (` a `Tmavší sloupce = označené dny`; řádek od `Průměrné score:` do `</div>` obsahuje označené dny a ne `#C62828`.

**Meze:** Výběr dnů s příznakem je vstup testu. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-168e73b2eafeb81b"></a>
#### 4. JS graf Wellness je bez hodnoticích barev a stupňů

**ID:** `SYMBOL-168e73b2eafeb81b` · **Funkce:** `193–200` · **Původní název:** `test_wellness_graf_bez_cervene_zelene_oranzove_2026_10_06`

**Příprava:** Zdroj šablony od `// M150i: Wellness` do `// M150m`.

**Požadovaný assert contract:** Úsek nemá tři hodnoticí barvy RGBA (zelená, oranžová, červená ve dvou průhlednostech) ani `x.score>=70` a `x.score>=50` a obsahuje `WL_SLOUPEC_OZNACENY_D76`.

**Meze:** Textová kontrola zdroje mezi dvěma komentáři; vykreslený graf se nespouští. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, ne výpočet).

<a id="symbol-cc3aadf6d5ddc323"></a>
#### 5. Nevyhodnocený den s těžkým hypem se počítá mezi označené dny

**ID:** `SYMBOL-cc3aadf6d5ddc323` · **Funkce:** `203–210` · **Původní název:** `test_nevyhodnoceny_den_s_hypem_bez_red_flag_2026_10_06`

**Příprava:** Render s jedním dnem bez skóre, s pokrytím 20 % a příznakem těžkého hypa.

**Požadovaný assert contract:** HTML obsahuje `počítá se mezi označené dny (interní ukazatel)` a ne `vede se jako Red Flag`.

**Meze:** Jeden den. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-c6c94fa14edba4e2"></a>
#### 6. Strain Score je průměr se štítkem, bez rizika a barev

**ID:** `SYMBOL-c6c94fa14edba4e2` · **Funkce:** `215–224` · **Původní název:** `test_strain_bez_rizika_a_barev_se_stitkem_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); průměr 80, 3 dny ze 6 nad prahem, 1 den s neznámými složkami. Box od `Ranní Metabolic Strain Score` do `Váhové skóre`.

**Požadovaný assert contract:** Box obsahuje `INTERNI_STITEK`, `Průměrné skóre 80` a větu o dnech se skóre ≥ `rh.STRAIN_PRAH_D76` („3 z 6“), nemá `riziko`, `Vysoke`, `Zvysene` ani `rizikem` a [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) nic nenajde. HTML nemá `bez rizika` a má `nepočítá jako nulová zátěž`.

**Meze:** Hodnota prahu `STRAIN_PRAH_D76` se nečetla. Vazba: bez CALC karty (případ kontroluje barvu nebo text interního ukazatele nositelné elektroniky, ne jeho výpočet).

<a id="symbol-e07e5ac9a2a264c0"></a>
#### 7. JS graf Strain je bez čáry „Zvýšené riziko“

**ID:** `SYMBOL-e07e5ac9a2a264c0` · **Funkce:** `227–232` · **Původní název:** `test_strain_graf_bez_zvysene_riziko_2026_10_06`

**Příprava:** Zdroj šablony od `// M299: Morning Strain Score bar chart` do `// M296`.

**Požadovaný assert contract:** Úsek nemá `Zvýšené riziko`, `d.score>=75` ani `rgba(198,40,40`.

**Meze:** Textová kontrola zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, ne výpočet).

<a id="symbol-d1802b792d7a2182"></a>
#### 8. Oura: HRV, teplota a SpO2 neutrálně a teplota jako popis dnů

**ID:** `SYMBOL-d1802b792d7a2182` · **Funkce:** `237–245` · **Původní název:** `test_oura_hrv_teplota_spo2_neutralne_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); HRV 40 ms klesající, odchylka teploty +0,6 °C ve 2 dnech, SpO2 92 %. Úsek od nadpisu Oury do `Ranní Metabolic Strain Score`.

**Požadovaný assert contract:** Úsek má HRV `40 ms` v barvě `rh.NEUTRALNI_TEXT_D73`, nemá `Teplotní anomálie` ani `anomal` (malými písmeny), má `Dny s odchylkou teploty nad +0,5&#176;C:</b> 2 (2026-09-02, 2026-09-03)`, nemá třídy `mc red` ani `mc green` a [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) nic nenajde.

**Meze:** Úsek končí u nadpisu boxu Strain; podle komentáře tak do kontroly nespadne jeho oranžová poznámka o neúplných datech (kvalita dat). Vazba: bez CALC karty (případ kontroluje barvu nebo text interního ukazatele nositelné elektroniky, ne jeho výpočet).

<a id="symbol-5347f694d3eb41eb"></a>
#### 9. JS graf Oury je bez čáry +0,5 °C

**ID:** `SYMBOL-5347f694d3eb41eb` · **Funkce:** `248–252` · **Původní název:** `test_oura_graf_bez_cary_0_5_2026_10_06`

**Příprava:** Zdroj šablony od `// M286: Oura HRV + temperature trend chart` do `// M299`.

**Požadovaný assert contract:** Úsek nemá `+0.5°C` ani `tempWarn`.

**Meze:** Textová kontrola zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, ne výpočet).

<a id="symbol-6e96136fd86bd73a"></a>
#### 10. Sekce Dech a saturace ukazuje SpO2 92 % neutrálně

**ID:** `SYMBOL-6e96136fd86bd73a` · **Funkce:** `255–258` · **Původní název:** `test_dech_a_saturace_spo2_92_neutralne_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); úsek od `Dech a saturace</div>` do `Zdroj:`.

**Požadovaný assert contract:** Úsek obsahuje `92,0%` a [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) nic nenajde.

**Meze:** Jedna hodnota SpO2. Vazba: [CALC-REPORT-RESTING-RESPIRATION](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-0d1d367ebe6a82f5"></a>
#### 11. Body Battery × hypoglykémie je bez „rizika“ a barev mimo nadir hypa

**ID:** `SYMBOL-0d1d367ebe6a82f5` · **Funkce:** `263–274` · **Původní název:** `test_body_battery_bez_rizika_a_barev_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); 5 hyp s Body Battery, 3 po nízké BB (60 %). Úsek od `Body Battery x hypoglykemie` do `</table>`.

**Požadovaný assert contract:** Zdroj šablony nemá `Riziko hypoglykemie {EB}`; HTML nemá `Body Battery x Riziko hypoglykemie`; úsek má `INTERNI_STITEK` a `<th>BB &lt; 40?</th>`, nemá `Nízký BB?` ani symbolové „Ano/Ne“, má `<td>Ano</td>` a `<td>Ne</td>`. Po odstranění dvou buněk nadiru hypa (3,2 a 3,5 červeně) [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) nic nenajde.

**Meze:** Nadir hypa zůstává podle komentáře červeně; test jeho barvu výslovně vyjímá. Vazba: [CALC-REPORT-BB-BEFORE-HYPO](../../technika/report-spanek-bb.md).

<a id="symbol-acefd8bef4ea6e7b"></a>
#### 12. JS graf Body Battery je bez „Riziko“ a červené

**ID:** `SYMBOL-acefd8bef4ea6e7b` · **Funkce:** `277–281` · **Původní název:** `test_body_battery_graf_bez_riziko_2026_10_06`

**Příprava:** Zdroj šablony od `// M150o: BB Timeline` do `// M286`.

**Požadovaný assert contract:** Úsek nemá `Riziko` ani `#C62828`.

**Meze:** Textová kontrola zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, ne výpočet).

<a id="symbol-f9dbe7add062643c"></a>
#### 13. Korelace kroků a spánku jsou neutrální

**ID:** `SYMBOL-f9dbe7add062643c` · **Funkce:** `286–290` · **Zmrazený rozsah (historie):** `286–289` · **Původní název:** `test_r_kroku_a_spanku_neutralne_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); r kroků −0,5 a r spánku 0,5.

**Požadovaný assert contract:** HTML má `r = -0,500` i `r = 0,500` v barvě `rh.NEUTRALNI_TEXT_D73` a nemá `r =` v zelené ani červené.

**Meze:** Desetinná čárka je podle komentáře jen zobrazení. Vazba: [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md), [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md).

<a id="symbol-5d4ce9b79a9d68d7"></a>
#### 14. Změna glykémie během aktivity je neutrální

**ID:** `SYMBOL-5d4ce9b79a9d68d7` · **Funkce:** `293–305` · **Zmrazený rozsah (historie):** `292–304` · **Původní název:** `test_zmena_glykemie_behem_aktivity_neutralne_2026_10_06`

**Příprava:** Sekce aktivit z `_render_activity_section` a dvě aktivity z `_rendered_activity` (změna +2,5 a −2,5 mmol/l) z `test_garmin_activities_2026_08.py` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl).

**Požadovaný assert contract:** HTML má `#455A64;font-weight:700">+2,5` a `-2,5` a nemá červené `+2.5` ani zelené `-2.5`.

**Meze:** Záporné kontroly hledají tvar s desetinnou tečkou; render má podle pozitivních kontrol čárku. Vazba: bez CALC karty (případ kontroluje barvu zobrazené změny, ne její výpočet).

<a id="symbol-a4fc8f5d784dfe87"></a>
#### 15. Laboratoř zvýrazní jen hodnotu mimo rozmezí uvedené laboratoří

**ID:** `SYMBOL-a4fc8f5d784dfe87` · **Funkce:** `310–317` · **Zmrazený rozsah (historie):** `309–316` · **Původní název:** `test_laborator_barva_jen_podle_rozmezi_z_laboratore_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); LDL 4,2 mmol/l nad rozmezím laboratoře, TG 2,5 mmol/l nad výchozím rozmezím katalogu. Úsek od `Laboratorní výsledky` do `</table>`.

**Požadovaný assert contract:** LDL je červeně tučně s šipkou nahoru, TG bez barvy (`2.50&nbsp;mmol/L</td>`); úsek má `laboratoř rozmezí neuvedla`; HTML nemá `je použito výchozí rozmezí aplikace` a má větu `Zvýrazněny jsou jen hodnoty mimo rozmezí, které uvedla laboratoř.`.

**Meze:** Dva markery. Vazba: [CALC-LABS-REF-RANGE](../../medicina/laboratorni-meze.md).

<a id="symbol-02a2269d7ecd424c"></a>
#### 16. Buňka laboratoře bez rozmezí laboratoře je bez barvy

**ID:** `SYMBOL-02a2269d7ecd424c` · **Funkce:** `321–323` · **Dekorátor:** ř. 320 · **Zmrazený rozsah (historie):** `320–322` · **Původní název:** `test_lab_bunka_bez_rozmezi_laboratore_bez_barvy_2026_10_06`

**Příprava:** Parametrizace `src`: `catalog` a `None` (2 instance); přímé volání [`lab_hodnota_bunka_d76`](../backend/report-popisky.md#symbol-0e5103546ec2b116).

**Požadovaný assert contract:** S příznakem `high` a zdrojem `src` vrátí přesně `2.5&nbsp;mmol/L`; s příznakem `low` a zdrojem `lab` výstup obsahuje `#C62828`.

**Meze:** Jen tyto kombinace příznaku a zdroje. Vazba: [CALC-LABS-REF-RANGE](../../medicina/laboratorni-meze.md).

<a id="symbol-7a70e7e3ffea34e9"></a>
#### 17. Porovnání dvou CGM je neutrální

**ID:** `SYMBOL-7a70e7e3ffea34e9` · **Funkce:** `328–331` · **Zmrazený rozsah (historie):** `327–330` · **Původní název:** `test_rozpor_dvou_cgm_neutralne_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); rozpor 15 %. Úsek od `Porovnání dvou CGM senzorů` do `Jak se to počítá`.

**Požadovaný assert contract:** Úsek obsahuje `15,0 %` a [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) nic nenajde.

**Meze:** Jedna dvojice senzorů. Vazba: bez CALC karty (porovnání dvou CGM zde nemá přijatou CALC kartu; případ kontroluje barvu).

<a id="symbol-2b440c1411a0045d"></a>
#### 18. Zóna GRI je uvedená bez barvy

**ID:** `SYMBOL-2b440c1411a0045d` · **Funkce:** `337–344` · **Dekorátor:** ř. 336 · **Zmrazený rozsah (historie):** `336–343` · **Původní název:** `test_gri_zona_bez_barvy_2026_10_06`

**Příprava:** Parametrizace `zona`: `green`, `red` a `dark_red` (3 instance); render s GRI 65 a danou zónou.

**Požadovaný assert contract:** Řádek od `GRI = 3,0` do `</tr>` obsahuje `zona` s mezerou za slovem a [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) v něm ani v 300 znacích od `GRI (Glycemia Risk Index)` nic nenajde; HTML nemá řádek s třídou `dr w` začínající `GRI = 3,0`.

**Meze:** Zóna je vstup testu nezávislý na hodnotě GRI; [`gri_zone`](../backend/glykemicka-knihovna.md#symbol-8dfc623b0b9d4177) se nevolá. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-d9be07cfea1d6cb7"></a>
#### 19. Karta průměrného TK stage 2 je bez hodnoticí barvy

**ID:** `SYMBOL-d9be07cfea1d6cb7` · **Funkce:** `349–354` · **Zmrazený rozsah (historie):** `348–353` · **Původní název:** `test_tk_stage2_bez_cervene_2026_10_06`

**Příprava:** Fixture [`html_cs`](#symbol-7c7cd98aa04bb1c6); průměr 165/100 mmHg, klasifikace `stage2`.

**Požadovaný assert contract:** Karta od `Průměrný TK` do `mmHg</div>` obsahuje `165/100` a [`_bez_hodnoticich`](#symbol-843cb3ba199e0e92) nic nenajde ani v kartě, ani ve 120 znacích před ní.

**Meze:** Úsek před kartou má pevnou délku 120 znaků. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-96b03f1d35dab109"></a>
#### 20. Anglický report D7-6 je bez češtiny a s novými texty

**ID:** `SYMBOL-96b03f1d35dab109` · **Funkce:** `359–365` · **Zmrazený rozsah (historie):** `358–364` · **Původní název:** `test_en_bez_cestiny_2026_10_06`

**Příprava:** Fixture [`html_en`](#symbol-8469e103766548b0).

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; HTML obsahuje pět nových anglických textů (např. `Flagged days (internal indicator):`, `Mean score 80`, `the laboratory did not state a range`) a neobsahuje `Red Flag`.

**Meze:** Barvy v angličtině se nekontrolují. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d7-6-interni-skore-nositelna-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d7_6_interni_skore_nositelna_2026_10_06.py` · **Umístění:** `1–365` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje body S5-15 až S5-119 a T-04, T-05 (Wellness, označené dny, Strain, Oura, SpO2, Body Battery, korelace, aktivita, laboratoř, dva CGM, GRI, TK). Importuje `inspect`, `pytest`, `export_report` jako `er`, `report_html` jako `rh`, `INTERNI_STITEK` ze `services.report_zdroje` a `_czech_hits`. Konstanty `UTC` a `HODNOTICI` (14 barev) nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; dva případy jsou parametrizované (3 a 2 instance). Modul 10 tohoto balíku importuje jeho `_render`.

<a id="symbol-f1f8b827c510a654"></a>
#### `_adv`

**ID:** `SYMBOL-f1f8b827c510a654` · **Umístění:** `46–122` · **Role:** pomocná definice

Vstup: změny jako pojmenované argumenty. Vrátí `advanced` s profilem 3,9–10,0 mmol/l a daty: Wellness Score 85, pět denních skóre (4 označené dny), Strain průměr 80, Oura (HRV 40 ms klesající, teplota +0,6 °C, SpO2 92 %), dech a saturace, Body Battery před hypy, korelace kroků (−0,5) a spánku (0,5), dva laboratorní markery (rozmezí od laboratoře a z katalogu), porovnání dvou CGM (rozpor 15 %) a TK 165/100 `stage2`. Změny přepíšou klíče nejvyšší úrovně. Podle výskytu jména ve zdroji ho používá 1 z 20 případů modulu (č. 2); dále helper [`_render`](#symbol-6cd459c489310073).

<a id="symbol-6cd459c489310073"></a>
#### `_render`

**ID:** `SYMBOL-6cd459c489310073` · **Umístění:** `125–139` · **Role:** pomocná definice

Vstupy: jazyk, zóna GRI (výchozí `red`) a změny pro [`_adv`](#symbol-f1f8b827c510a654). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s GRI 65 a danou zónou a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 3 z 20 případů modulu (č. 2, 5, 18); dále helpery [`html_cs`](#symbol-7c7cd98aa04bb1c6), [`html_en`](#symbol-8469e103766548b0). Mimo tento soubor ho volá modul 10 jako `d76._render`.

<a id="symbol-7c7cd98aa04bb1c6"></a>
#### `html_cs`

**ID:** `SYMBOL-7c7cd98aa04bb1c6` · **Umístění:** `143–144` · **Role:** pomocná definice

Fixture s rozsahem `module`: česky vykreslený [`_render`](#symbol-6cd459c489310073). Jménem ji žádá 10 z 20 případů modulu (č. 1, 3, 6, 8, 10, 11, 13, 15, 17 a 19).

<a id="symbol-8469e103766548b0"></a>
#### `html_en`

**ID:** `SYMBOL-8469e103766548b0` · **Umístění:** `148–149` · **Role:** pomocná definice

Fixture s rozsahem `module`: anglicky vykreslený [`_render`](#symbol-6cd459c489310073). Jménem ji žádá 1 z 20 případů modulu (č. 20).

<a id="symbol-7408436a4b2f871e"></a>
#### `_usek`

**ID:** `SYMBOL-7408436a4b2f871e` · **Umístění:** `152–154` · **Role:** pomocná definice

Vstupy: HTML, začátek a konec. Vrátí úsek od první značky začátku po první značku konce hledanou až za celou značkou začátku. Podle výskytu jména ve zdroji ho používá 11 z 20 případů modulu (č. 1, 2, 3, 6, 8, 10, 11, 15, 17, 18, 19).

<a id="symbol-843cb3ba199e0e92"></a>
#### `_bez_hodnoticich`

**ID:** `SYMBOL-843cb3ba199e0e92` · **Umístění:** `157–159` · **Role:** pomocná definice

Vstup: úsek HTML. Pro každou barvu z `HODNOTICI` (14) ověří aserci, že v úseku není; nic nevrací a při nálezu selže s kódem barvy. Podle výskytu jména ve zdroji ho používá 9 z 20 případů modulu (č. 1, 2, 6, 8, 10, 11, 17, 18, 19).

## Modul 8: `test_d7_7_drobnosti_2026_10_06.py`

**Zdroj:** `backend/tests/test_d7_7_drobnosti_2026_10_06.py`

Serverový modul D7-7 (6. 10. 2026) hlídá tři drobnosti: větu o kandidátech nezaznamenaných jídel („Kdyby těchto N kandidátů byly jídelní bolusy…“) a komentář u `PHANTOM_MIN_DAVKA_U`, okno ranní glykémie nalačno 02–05 h z konstanty `NALACNO_OKNO_HOD` a neutrální text bez spuštěného pravidla. Render přebírá z testových modulů `test_d6_2_fakta_2026_10_05.py` (`_render`, `_phantom_adv`; přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl) a `test_d6_6_inzulin_bazal_nalacno_2026_10_05.py` ([`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8), [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-f77e90c96165bb5a)); report bez pravidel skládá [`_render_bez_pravidel`](#symbol-11597ece7289cee4) a sdílí fixture [`html_bez_pravidel`](#symbol-8d959d1ee57ef4a0). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-a58d78cab71fe448"></a>
#### 1. Věta o kandidátech nezaznamenaných jídel počítá je jako jídelní bolusy

**ID:** `SYMBOL-a58d78cab71fe448` · **Funkce:** `36–41` · **Původní název:** `test_phantom_veta_kdyby_byly_jidelni_bolusy_2026_10_06`

**Příprava:** Render `d62._render(d62._phantom_adv())` z `test_d6_2_fakta_2026_10_05.py` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl); podle komentáře 20 korekcí, 30 jídelních bolusů a 4 kandidáti.

**Požadovaný assert contract:** HTML nemá `Bez těchto` ani `se všemi` a má `Kdyby těchto <b>4</b> kandidátů byly jídelní bolusy, podíl korekčních bolusů by byl <b>32%</b> (teď 40%).</div>`.

**Meze:** Data `_phantom_adv` se nečetla; čísla 32 % a 40 % jsou očekávaný text. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-247f4cb611c9db5c"></a>
#### 2. Anglická věta o kandidátech je bez češtiny

**ID:** `SYMBOL-247f4cb611c9db5c` · **Funkce:** `44–49` · **Původní název:** `test_phantom_veta_en_bez_cestiny_2026_10_06`

**Příprava:** Stejný render v `en`.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; HTML nemá `Without these` ani `with all of them` a má `If these <b>4</b> candidates were meal boluses, the share of correction boluses would be <b>32%</b> (now 40%).`.

**Meze:** Stejná data jako 8.1. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-310fd3f34a68edc4"></a>
#### 3. Komentář u `PHANTOM_MIN_DAVKA_U` nese štítek S5-129

**ID:** `SYMBOL-310fd3f34a68edc4` · **Funkce:** `52–58` · **Původní název:** `test_phantom_komentar_stitek_s5_129_2026_10_06`

**Příprava:** Zdroj `routers.export_report`; komentář od posledního `#: ⭐ D6-2 b` před `PHANTOM_MIN_DAVKA_U = 5.0`.

**Požadovaný assert contract:** Komentář obsahuje `S5-129` a neobsahuje `(5. 10. 2026, S5-52)`; `er.PHANTOM_MIN_DAVKA_U` je 5,0.

**Meze:** Kontroluje komentář produkčního zdroje a hodnotu konstanty, ne detekci kandidátů. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-e4941874929c8fdd"></a>
#### 4. Text ranní glykémie nalačno uvádí okno 02–05 h

**ID:** `SYMBOL-e4941874929c8fdd` · **Funkce:** `63–67` · **Původní název:** `test_nalacno_okno_02_05_v_textu_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8) nad [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-f77e90c96165bb5a) s nalačno 6,0 mmol/l.

**Požadovaný assert contract:** HTML nemá `Ranní glykemie nalačno (medián):` a má `Ranní glykemie nalačno (02&#8211;05 h, median): 6,0 mmol/L. ADA 2026 uvádí cíl před jídlem`.

**Meze:** Jedna hodnota. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-e216bf6d84ae52b7"></a>
#### 5. Okno nalačno pochází z konstanty `NALACNO_OKNO_HOD`

**ID:** `SYMBOL-e216bf6d84ae52b7` · **Funkce:** `70–77` · **Původní název:** `test_nalacno_okno_z_konstanty_kodu_2026_10_06`

**Příprava:** Zdroj [`_calc_fasting_stats`](../backend/report-vecer-nalacno.md#symbol-3ba0aa2b5db60f96) přes `inspect.getsource`; `monkeypatch` přepíše `er.NALACNO_OKNO_HOD` na (3, 6).

**Požadovaný assert contract:** `er.NALACNO_OKNO_HOD` je (2, 5); zdroj funkce obsahuje podmínku s `NALACNO_OKNO_HOD[0]` a `[1]` nad `to_local(r.timestamp).hour` a neobsahuje pevné `2 <= … < 5`; po přepsání render obsahuje `Ranní glykemie nalačno (03&#8211;06 h, median): 6,0`.

**Meze:** Že výpočet mediánu používá přepsané okno, test dokládá jen textem zdroje; render po přepsání ukazuje text okna, hodnota 6,0 je vstup dat. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-f217b3f0f6871db2"></a>
#### 6. Anglický text nalačno uvádí okno a je bez češtiny

**ID:** `SYMBOL-f217b3f0f6871db2` · **Funkce:** `80–83` · **Původní název:** `test_nalacno_en_bez_cestiny_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8) v `en`.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; HTML má `Fasting morning glucose (02&#8211;05 h, median): 6.0 mmol/L.`.

**Meze:** Jedna hodnota. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-9e4a5a24d6d4449f"></a>
#### 7. Bez spuštěného pravidla je text neutrální v plném reportu i souhrnu

**ID:** `SYMBOL-9e4a5a24d6d4449f` · **Funkce:** `112–122` · **Původní název:** `test_zadne_pravidlo_neutralne_2026_10_06`

**Příprava:** Fixture [`html_bez_pravidel`](#symbol-8d959d1ee57ef4a0) (pokrytí 95 %, TIR 85 %, nic dalšího).

**Požadovaný assert contract:** HTML nemá tři staré zelené věty; má `Žádné pravidlo se nespustilo.` v barvě `rh.NEUTRALNI_TEXT_D73` velikostí 13 px i 12 px a nemá zelené zatržení `#4CAF50` v těchto velikostech.

**Meze:** Že se opravdu žádné pravidlo nespustí, plyne z dat podle docstringu helperu; podmínky pravidel se nečetly. Vazba: bez CALC karty (případ kontroluje text a barvu bez pravidla).

<a id="symbol-4f3fde7b03883a98"></a>
#### 8. Zdroj šablony nemá staré zelené věty

**ID:** `SYMBOL-4f3fde7b03883a98` · **Funkce:** `125–128` · **Původní název:** `test_zadne_pravidlo_zdroj_bez_zelene_2026_10_06`

**Příprava:** Zdroj modulu `routers.report_html`.

**Požadovaný assert contract:** Zdroj nemá `Na základě dat za toto období nebyly detekovány` ani `&#10003; Žádné významné signály k diskusi.`.

**Meze:** Textová kontrola zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, ne výpočet).

<a id="symbol-0589a1cfec29059b"></a>
#### 9. Anglický report bez pravidla je bez češtiny

**ID:** `SYMBOL-0589a1cfec29059b` · **Funkce:** `131–135` · **Původní název:** `test_zadne_pravidlo_en_bez_cestiny_2026_10_06`

**Příprava:** Vlastní render [`_render_bez_pravidel`](#symbol-11597ece7289cee4) v `en`.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; HTML má `No rule was triggered.` a neobsahuje (malými písmeny) `no significant signals`.

**Meze:** Barva se v angličtině nekontroluje. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d7-7-drobnosti-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d7_7_drobnosti_2026_10_06.py` · **Umístění:** `1–135` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje body K-D6-2 (S5-129), K-D6-3 a T-08 (S5-47). Importuje `inspect`, `pytest`, `export_report` jako `er`, `report_html` jako `rh`, `_czech_hits` a testové moduly `test_d6_2_fakta_2026_10_05` jako `d62` a `test_d6_6_inzulin_bazal_nalacno_2026_10_05` jako `d66`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark`, asynchronní ani parametrizované případy.

<a id="symbol-11597ece7289cee4"></a>
#### `_render_bez_pravidel`

**ID:** `SYMBOL-11597ece7289cee4` · **Umístění:** `88–104` · **Role:** pomocná definice

Vstup: jazyk. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s pokrytím 95 %, TIR 85 %, CV 28 %, 14 dny s daty a `advanced` jen s profilem a TIR 85 %; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Docstring: nic dalšího, tedy žádné pravidlo. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 9); dále helper [`html_bez_pravidel`](#symbol-8d959d1ee57ef4a0).

<a id="symbol-8d959d1ee57ef4a0"></a>
#### `html_bez_pravidel`

**ID:** `SYMBOL-8d959d1ee57ef4a0` · **Umístění:** `108–109` · **Role:** pomocná definice

Fixture s rozsahem `module`: česky vykreslený [`_render_bez_pravidel`](#symbol-11597ece7289cee4). Jménem ji žádá 1 z 9 případů modulu (č. 7).

## Modul 9: `test_d8_1_registr_zdroje_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_1_registr_zdroje_2026_10_06.py`

Serverový modul D8-1 (6. 10. 2026, T-31) hlídá registr citací `services.report_zdroje.ZDROJE` ([citace reportu](../backend/citace-reportu.md)) a dokument `docs/audit-medicinsky-2026-10/ZDROJE.md`: 11 nových klíčů (7 ze `ZDROJE.md` a 4 LX5 z doplňku `docs/audit-overeni-2026-10-02/ZDROJE-DOPLNEK-D8.md`), jejich texty, oddíl LX5 v `ZDROJE.md`, očíslování v oddílu „Zdroje“ přes [`ocisluj`](../backend/citace-reportu.md#symbol-0650069925d7977e) a angličtinu citací. Konstanty `_DOCS`, `_ZDROJE_MD`, `_DOPLNEK`, `_Z_ZDROJE_MD`, `_LX5` a `_NOVE` nemají vlastní identitu. Značka `_docs` (`pytest.mark.skipif`) přeskočí pět případů, když jeden z dokumentů v `docs/` chybí (důvod podle zdroje: docs není v kontejneru). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu).

### Dohledatelné test cases

<a id="symbol-3395f2f90c0fb279"></a>
#### 1. Jedenáct nových klíčů je v registru a mají značku citace

**ID:** `SYMBOL-3395f2f90c0fb279` · **Funkce:** `55–59` · **Původní název:** `test_d8_1_nove_klice_jsou_v_registru_2026_10_06`

**Příprava:** N-tice `_NOVE` = 7 klíčů ze `ZDROJE.md` a 4 klíče LX5.

**Požadovaný assert contract:** Žádný klíč nechybí v `rz.ZDROJE` a [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f) vrací pro každý `⟦CIT:klíč⟧`.

**Meze:** Neověřuje texty; ty kontroluje 9.2. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

<a id="symbol-175c62b7a94b63b8"></a>
#### 2. Texty sedmi nových záznamů registru odpovídají pevným citacím

**ID:** `SYMBOL-175c62b7a94b63b8` · **Funkce:** `62–91` · **Původní název:** `test_d8_1_texty_z_zdroje_md_2026_10_06`

**Příprava:** Bez vstupu; docstring: text registru tvoří autoři, název, časopis, rok, strany a DOI ze `ZDROJE.md`.

**Požadovaný assert contract:** Záznamy L2-23, L3-04, L3-44, L4-07, L4-22b a L5-46 se rovnají pevným řetězcům v testu a L2-35 obsahuje adresu repozitáře oref0. Klíče L4-25, L6-17, L6-28 a L3-46 v registru nejsou a články s autory de Bock a Walsh jsou v registru právě jednou.

**Meze:** Porovnává registr s literály testu, ne přímo se `ZDROJE.md`; to dělá 9.3. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

<a id="symbol-f62b0bdfb082ca56"></a>
#### 3. Kusy citací jsou doslova v `ZDROJE.md`

**ID:** `SYMBOL-f62b0bdfb082ca56` · **Funkce:** `95–115` · **Dekorátor:** ř. 94 · **Původní název:** `test_d8_1_kusy_textu_jsou_doslova_v_zdroje_md_2026_10_06`

**Příprava:** Značka `_docs`; čte `ZDROJE.md` bez hvězdiček. Docstring: nic z hlavy.

**Požadovaný assert contract:** Osm kusů textu (autoři a názvy pěti článků, záznam GRI s adresou, DOI L4-22b a záznam oref0 se třemi soubory a adresou) je v dokumentu.

**Meze:** Bez dokumentů v `docs/` se případ přeskočí; obsah `docs/` se v balíku nečetl. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

<a id="symbol-20ccc038c5c68c69"></a>
#### 4. Citace LX5 v registru jsou přesně řádky „Citace pro registr“ z doplňku

**ID:** `SYMBOL-20ccc038c5c68c69` · **Funkce:** `119–123` · **Dekorátor:** ř. 118 · **Původní název:** `test_d8_1_lx5_presne_citace_pro_registr_2026_10_06`

**Příprava:** Značka `_docs`; [`_citace_pro_registr`](#symbol-51959d775a876686) přečte doplněk D8.

**Požadovaný assert contract:** Klíče z doplňku jsou přesně LX5-01 až LX5-04 a `rz.ZDROJE[k]` se rovná textu z doplňku.

**Meze:** Přeskočí se bez dokumentů v `docs/`. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

<a id="symbol-7566da3afcdb63ef"></a>
#### 5. Nové klíče jsou v `ZDROJE.md` a sedm z nich s poznámkou o citaci

**ID:** `SYMBOL-7566da3afcdb63ef` · **Funkce:** `129–134` · **Dekorátor:** ř. 128 · **Původní název:** `test_d8_1_kazdy_novy_klic_je_v_zdroje_md_s_poznamkou_2026_10_06`

**Příprava:** Značka `_docs`; text `ZDROJE.md`.

**Požadovaný assert contract:** Pro všech 11 klíčů je tučný klíč v dokumentu aspoň jednou; pro 7 klíčů ze `ZDROJE.md` je v něm `V reportu jako` s voláním `cit` daného klíče.

**Meze:** Přeskočí se bez dokumentů v `docs/`. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

<a id="symbol-10d815054cd5e157"></a>
#### 6. Oddíl LX5 stojí za LX4 a je jedna ku jedné z doplňku

**ID:** `SYMBOL-10d815054cd5e157` · **Funkce:** `138–150` · **Dekorátor:** ř. 137 · **Původní název:** `test_d8_1_oddil_lx5_za_lx4_jedna_ku_jedne_z_doplnku_2026_10_06`

**Příprava:** Značka `_docs`; texty `ZDROJE.md` a doplňku.

**Požadovaný assert contract:** Nadpis `### LX5 — report D8 (doplněno 6. 10. 2026)` je v dokumentu jako samostatný řádek právě jednou, mezi `### LX4 — modely` a `### LX1 — jídla a pizza`; celý oddíl doplňku od nadpisu do konce je v dokumentu a každý klíč LX5 je tučně právě jednou.

**Meze:** Přeskočí se bez dokumentů v `docs/`. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

<a id="symbol-75b0cbaf7ba5b216"></a>
#### 7. Očíslování citací vypíše položky v oddílu „Zdroje“

**ID:** `SYMBOL-75b0cbaf7ba5b216` · **Funkce:** `155–162` · **Původní název:** `test_d8_1_render_s_citaci_vypise_polozku_ve_zdrojich_2026_10_06`

**Příprava:** Syntetický markup: odstavec s citací pro každý z 11 klíčů a značka oddílu `rz.ODDIL_ZNACKA`; [`ocisluj`](../backend/citace-reportu.md#symbol-0650069925d7977e) s nadpisem „Zdroje“.

**Požadovaný assert contract:** Pořadí citací je `_NOVE`; za kotvou `zdroje` (atribut `id` v HTML) je pro každý klíč `<b>[i]</b>` s escapovaným textem registru; ve výstupu nezůstala značka `⟦`.

**Meze:** Syntetický markup, ne render reportu. Vazba: bez CALC karty (případ kontroluje citační značku u textu, ne výpočet).

<a id="symbol-5edd5ff3ce585fcc"></a>
#### 8. Texty nových citací nemají češtinu

**ID:** `SYMBOL-5edd5ff3ce585fcc` · **Funkce:** `165–168` · **Původní název:** `test_d8_1_citace_bez_cestiny_pro_en_report_2026_10_06`

**Příprava:** Bez vstupu. Docstring: citace jsou stejné pro cs i en.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde v textu žádného z 11 záznamů.

**Meze:** Kontroluje jen nové klíče. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

<a id="symbol-996b53a87f255dc8"></a>
#### 9. Strážní test registru B19-7 projde

**ID:** `SYMBOL-996b53a87f255dc8` · **Funkce:** `172–174` · **Dekorátor:** ř. 171 · **Původní název:** `test_d8_1_strazni_test_registru_zeleny_2026_10_06`

**Příprava:** Značka `_docs`; import a přímé volání [`test_b19_7_registr_jen_ze_zdroje_md_2026_10_02`](soukromi-souhlasy-oauth-a-metriky-reportu.md#symbol-34408e77d4ef0c3c).

**Požadovaný assert contract:** Volaný test nevyhodí výjimku.

**Meze:** Obsah strážního testu popisuje jeho stránka; přeskočí se bez dokumentů v `docs/`. Vazba: bez CALC karty (případ kontroluje registr literatury a dokumenty zdrojů, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d8-1-registr-zdroje-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_1_registr_zdroje_2026_10_06.py` · **Umístění:** `1–174` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje bod D8-1 a uvádí, že citace se do reportu v tomto bodu nepřipojují a render se ověřuje přes `ocisluj`. Importuje `html` jako `_html`, `re`, `Path`, `pytest`, `services.report_zdroje` jako `rz` a `_czech_hits`. Konstanty cest `_DOCS`, `_ZDROJE_MD` a `_DOPLNEK` (odvozené od polohy testu do `docs/`), n-tice klíčů `_Z_ZDROJE_MD` (7), `_LX5` (4) a `_NOVE` a značka `_docs` (`pytest.mark.skipif`, když jeden z dokumentů chybí) nemají vlastní identitu. Značkou `_docs` je označeno 5 z 9 případů (č. 3, 4, 5, 6 a 9). Nemá `pytestmark`, asynchronní ani parametrizované případy.

<a id="symbol-51959d775a876686"></a>
#### `_citace_pro_registr`

**ID:** `SYMBOL-51959d775a876686` · **Umístění:** `39–50` · **Role:** pomocná definice

Bez vstupu. Přečte doplněk D8, rozdělí ho na bloky podle řádků začínajících tučným `LX5-0N` a z každého bloku vrátí text v kódu za „Citace pro registr:“ pod klíčem bloku. Pokud blok LX5 tento řádek nemá, selže aserci. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 4).

## Modul 10: `test_d8_2_citace_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_2_citace_2026_10_06.py`

Serverový modul D8-2 (6. 10. 2026) hlídá, že čísla s cílem nebo prahem v reportu nesou citaci zdroje (L4-01, L4-20, L4-02, L4-06, L4-07, L3-44, LX3-04, L2-23, L4-16, L4-17) a ruční „ATTD 2019“ či „ADA/ATTD“ zmizely. Citaci ověřuje trojice helperů [`_cislo`](#symbol-9db66a82d78679f2), [`_sup_za`](#symbol-1cbdaa1967f3e464) a [`_cituje`](#symbol-e167e9c249591b18) nad oddílem „Zdroje“. Rendery přebírá z modulů 6 a 7 tohoto balíku (`d72`, `d76`) a z dalších testových modulů: [`_render`](report-b25-textove-kontrakty.md#symbol-92993a61743737e2) a [`_visible`](report-b25-textove-kontrakty.md#symbol-1fd089eea1250580) (`b25`), [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-c2897169c52b80cf) a [`_gri_karta`](davka-korekce-a-reportove-kontrakty.md#symbol-cd7d08d4ba942957) (`d65`), `d21._render`, `d22._render` a `d22._stats` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl). Fixture [`html_76`](#symbol-dd1b27a58aca1418) a [`html_76_en`](#symbol-79c195c9162d706c) sdílejí render modulu 7. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Anglická varianta volá [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) (z `tests.test_report_en_p3b_2026_09_28`, importovaný uvnitř případu nebo na úrovni modulu). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-8b92539a49833975"></a>
#### 1. Cíl ≥ 70 % v trendu 12 měsíců má citaci L4-01 a L4-20

**ID:** `SYMBOL-8b92539a49833975` · **Funkce:** `90–93` · **Původní název:** `test_trend_12_mesicu_cil_70_s_citaci_bez_ideal_2026_10_06`

**Příprava:** Render `d72._render(60.0)` (modul 6).

**Požadovaný assert contract:** HTML nemá `ideál &ge;70 %` a [`_cituje`](#symbol-e167e9c249591b18) platí pro `, cíl &ge;{TIR_CIL_PCT_D72} %` s klíči L4-01 a L4-20.

**Meze:** Hodnota `TIR_CIL_PCT_D72` se nečetla. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-3502422fdadf4022"></a>
#### 2. Automatické shrnutí „splňuje cíl“ má citaci

**ID:** `SYMBOL-3502422fdadf4022` · **Funkce:** `96–97` · **Původní název:** `test_automaticke_shrnuti_splnuje_cil_s_citaci_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418).

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `— splňuje cíl (>=70%)` s L4-01 a L4-20.

**Meze:** Jedna věta. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-7dc7f0c79e50ae9f"></a>
#### 3. Shrnutí s vlastním cílem a bez mezinárodního TIR má citaci

**ID:** `SYMBOL-7dc7f0c79e50ae9f` · **Funkce:** `100–105` · **Původní název:** `test_automaticke_shrnuti_vlastni_cil_s_citaci_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-c2897169c52b80cf) s TIR 80 %, mezinárodním TIR 60 % a horní mezí 12,0 mmol/l; pak bez mezinárodního TIR.

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `— pod cílem (>=70%)` a pro `nelze hodnotit proti cíli (>=70%).`, obojí s L4-01 a L4-20.

**Meze:** Dvě kombinace dat. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-ca4cf908590ad79c"></a>
#### 4. Cíle TAR jsou bez „ATTD 2019“, s citací a desetinnou čárkou

**ID:** `SYMBOL-ca4cf908590ad79c` · **Funkce:** `108–114` · **Původní název:** `test_tar_cile_bez_attd_2019_s_citaci_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418).

**Požadovaný assert contract:** HTML nemá `ATTD 2019`; [`_cituje`](#symbol-e167e9c249591b18) platí pro `TAR2 (&gt;13,9 mmol/L): cíl &lt;5%` s L4-01 a L4-20; HTML má `TAR1 (&gt;10,0 mmol/L): cíl &lt;25% &nbsp;|&nbsp;` a nemá tvary s desetinnou tečkou.

**Meze:** Citace se kontroluje jen za TAR2. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-7aaf7efd381e099d"></a>
#### 5. Cíle TAR se berou z tabulky `SEMAFOR_PRAHY_B207`

**ID:** `SYMBOL-7aaf7efd381e099d` · **Funkce:** `117–121` · **Původní název:** `test_tar_cile_z_tabulky_b207_2026_10_06`

**Příprava:** `monkeypatch.setitem` nastaví v `er.SEMAFOR_PRAHY_B207` klíč `nad_10_0` na 30,0 a `nad_13_9` na 6,0; render `d76._render()`.

**Požadovaný assert contract:** HTML má `cíl &lt;30% &nbsp;|&nbsp; TAR2` a `cíl &lt;6%<sup`.

**Meze:** Dokládá převzetí hodnot z tabulky do textu, ne jejich klinickou platnost. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-ba2750c298304b70"></a>
#### 6. Report nemá ruční „ADA/ATTD“

**ID:** `SYMBOL-ba2750c298304b70` · **Funkce:** `126–128` · **Původní název:** `test_bez_rucniho_ada_attd_v_reportu_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418).

**Požadovaný assert contract:** HTML nemá `ADA/ATTD` ani `Primární vizuál dle ADA/ATTD`.

**Meze:** Jen jeden render. Vazba: bez CALC karty (případ kontroluje citační značku u textu, ne výpočet).

<a id="symbol-497f83f80799290c"></a>
#### 7. Poznámka o dvou měřítkách TIR cituje L4-01

**ID:** `SYMBOL-497f83f80799290c` · **Funkce:** `131–138` · **Původní název:** `test_dve_meritka_tir_cil_s_citaci_2026_10_06`

**Příprava:** Přímé volání [`build_tir_scale_note`](../backend/report-prahy.md#symbol-d7d66fe786673994) (TIR pacienta 80 %, meze 3,9–12,0, mezinárodní 65 %) a [`ocisluj`](../backend/citace-reportu.md#symbol-0650069925d7977e) (přes `rh.ocisluj`).

**Požadovaný assert contract:** Poznámka nemá `ADA/ATTD`; [`_cituje`](#symbol-e167e9c249591b18) platí pro mezinárodní rozmezí 3,9–10,0 mmol/l s cílem `TIR_CIL_PCT_D72` s L4-01; výstup má `): <b>65,0 %</b>`.

**Meze:** Jedna kombinace hodnot. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-431ad1e60a13fb5a"></a>
#### 8. Popis Wellness Score cituje cíl TIR

**ID:** `SYMBOL-431ad1e60a13fb5a` · **Funkce:** `141–143` · **Původní název:** `test_wellness_popis_tir_cil_s_citaci_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418).

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro „cílové rozmezí (cíl ≥ … % času v pásmu“ s L4-01.

**Meze:** Jedna věta. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-eb551e10a7346dc9"></a>
#### 9. Karta TIR, karta Aktivita senzoru a KPI citují zdroje

**ID:** `SYMBOL-eb551e10a7346dc9` · **Funkce:** `146–151` · **Původní název:** `test_karta_a_kpi_tir_cil_s_citaci_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418); čísla L4-01 a L4-20 z [`_cislo`](#symbol-9db66a82d78679f2).

**Požadovaný assert contract:** [`_sup_za`](#symbol-1cbdaa1967f3e464) pro `<div class="ms">Cíl: >= 70%` vrátí právě dvě citace: {L4-01} (karta TIR) a {L4-01, L4-20} (Aktivita senzoru); [`_cituje`](#symbol-e167e9c249591b18) platí pro `· Cíl: ≥ 70%` (s mezerou před tečkou) a pro větu o zlepšení TIR o 5 % s L4-01.

**Meze:** Pořadí výskytů je pevné; třetí výskyt by test zachytil jako chybu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-0ab36e8a81e4ba5d"></a>
#### 10. Karta TIR s vlastním cílem cituje L4-01

**ID:** `SYMBOL-0ab36e8a81e4ba5d` · **Funkce:** `154–156` · **Původní název:** `test_karta_tir_vlastni_cil_s_citaci_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-c2897169c52b80cf) s vlastním cílem do 12,0 mmol/l.

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `Cíl >= 70% platí jen pro mezinárodní TIR` s L4-01.

**Meze:** Jedna kombinace. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-62596f8a361592ec"></a>
#### 11. AGP bez „ADA/ATTD“ dál cituje L4-16 a L4-17

**ID:** `SYMBOL-62596f8a361592ec` · **Funkce:** `159–160` · **Původní název:** `test_agp_bez_ada_attd_citace_zustava_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418).

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `Primární vizuál dle konsenzu.` s L4-16 a L4-17.

**Meze:** Jedna věta. Vazba: bez CALC karty (případ kontroluje citační značku u textu, ne výpočet).

<a id="symbol-3963464e2b62a20b"></a>
#### 12. Pediatrické cíle citují L3-44

**ID:** `SYMBOL-3963464e2b62a20b` · **Funkce:** `165–167` · **Původní název:** `test_pediatrie_cituje_ispad_l3_44_2026_10_06`

**Příprava:** Render `d21._render(2.5, age_group="pediatrie")` z `test_d2_1_pod_3_9_jedna_tabulka_2026_10_03.py` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl).

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `Pediatrie (&lt;18 let): TIR ≥70%, TBR &lt;4%` s L3-44.

**Meze:** Data renderu se nečetla. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-5099860ffe9fa706"></a>
#### 13. Věta o přesnosti času pod 3,9 cituje LX3-04

**ID:** `SYMBOL-5099860ffe9fa706` · **Funkce:** `172–173` · **Původní název:** `test_presnost_casu_pod_3_9_cituje_lx3_04_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418).

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `je to za 14 dní zhruba &#177;&#160;2 body.` s LX3-04.

**Meze:** Jedna věta. Vazba: bez CALC karty (případ kontroluje citační značku u textu, ne výpočet).

<a id="symbol-23962003a819927e"></a>
#### 14. „Po snídani bývá vysoko“ má práh 10,0 s citací

**ID:** `SYMBOL-23962003a819927e` · **Funkce:** `178–184` · **Původní název:** `test_po_snidani_vysoko_prah_10_s_citaci_2026_10_06`

**Příprava:** Render [`_render`](report-b25-textove-kontrakty.md#symbol-92993a61743737e2) v `cs`.

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `11,2&#160;mmol/L (nad 10,0` s L4-01; HTML nemá `(nad 10.0`; viditelný text z [`_visible`](report-b25-textove-kontrakty.md#symbol-1fd089eea1250580) obsahuje větu B25 s mediánem 11,2 mmol/l.

**Meze:** Data B25 se v tomto balíku nečetla; viz jejich stránka. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-7b342d252e7bed3f"></a>
#### 15. Po snídani pod 10 není věta s prahem

**ID:** `SYMBOL-7b342d252e7bed3f` · **Funkce:** `187–191` · **Původní název:** `test_po_snidani_pod_10_bez_prahu_2026_10_06`

**Příprava:** `b25.ADV` s `po_snidani` (8 dní, medián vrcholu 9,4 mmol/l, 60 min); render [`_render`](report-b25-textove-kontrakty.md#symbol-92993a61743737e2).

**Požadovaný assert contract:** HTML má `Po snídani &#8212; medián vrcholu: 9,4&#160;mmol/L;` a nemá `(nad 10.0`.

**Meze:** Záporná kontrola hledá jen tvar s tečkou; tvar `(nad 10,0` s čárkou se nekontroluje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-eccb29530c73038e"></a>
#### 16. Varování o CGM aktivitě cituje L4-01, jiné varování ne

**ID:** `SYMBOL-eccb29530c73038e` · **Funkce:** `215–222` · **Původní název:** `test_kvalita_dat_cgm_aktivita_cituje_l4_01_2026_10_06`

**Příprava:** Render [`_render_kvalita`](#symbol-71b480e6239f0326) v `cs`.

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `<div class="warn">CGM aktivita 60% (cíl >70%)` s L4-01; [`_sup_za`](#symbol-1cbdaa1967f3e464) za `Chyb&#237; data aktivn&#237;ho inzulinu (IOB).` vrátí `[None]`; HTML nemá `Naskenujte pero`.

**Meze:** Podle komentáře se varování IOB tiskne jiným textem, než má v datech. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-ed267a95e061e46a"></a>
#### 17. Text varování v datech je beze změny a bez značky citace

**ID:** `SYMBOL-ed267a95e061e46a` · **Funkce:** `225–228` · **Původní název:** `test_kvalita_dat_data_beze_zmeny_2026_10_06`

**Příprava:** [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65)(`cs`) pro `report.quality.cgm` s 60 %. Docstring: značka citace jen v HTML.

**Požadovaný assert contract:** Výsledek je přesně `CGM aktivita 60% (cíl >70%)` a neobsahuje `⟦`.

**Meze:** Kontroluje jeden klíč katalogu. Vazba: bez CALC karty (případ kontroluje klíče katalogu textů, ne glykemické hodnoty).

<a id="symbol-5e58d78b2a2bdb5c"></a>
#### 18. Anglické varování o CGM aktivitě cituje L4-01 a je bez češtiny

**ID:** `SYMBOL-5e58d78b2a2bdb5c` · **Funkce:** `231–234` · **Původní název:** `test_kvalita_dat_en_cituje_bez_cestiny_2026_10_06`

**Příprava:** Render [`_render_kvalita`](#symbol-71b480e6239f0326) v `en`.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde; [`_cituje`](#symbol-e167e9c249591b18) platí pro `<div class="warn">CGM active 60% (target >70%)` s L4-01.

**Meze:** Jen varování o CGM. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-d35ee45c4fa40846"></a>
#### 19. Poznámka konsenzu k CV je bez „velmi stabilní“ a cituje L4-01

**ID:** `SYMBOL-d35ee45c4fa40846` · **Funkce:** `239–243` · **Původní název:** `test_cv_poznamka_konsenzu_33_bez_velmi_stabilni_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418); značka „Poznámka konsenzu“ s `rh.CV_POZNAMKA_PCT_D82`.

**Požadovaný assert contract:** HTML nemá `velmi stabilní`; značka je v HTML právě 2× (podle komentáře karta CV a tabulka CGM statistik) a za oběma je citace L4-01.

**Meze:** Hodnota konstanty `CV_POZNAMKA_PCT_D82` se nečetla. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-a5f336c4ab958454"></a>
#### 20. Noc 00:00–05:59 podle konsenzu cituje L4-02

**ID:** `SYMBOL-a5f336c4ab958454` · **Funkce:** `248–252` · **Původní název:** `test_noc_podle_konsenzu_cituje_l4_02_2026_10_06`

**Příprava:** Fixture [`html_76`](#symbol-dd1b27a58aca1418).

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `Noc = 00:00&#8211;05:59 podle mezinárodního konsenzu` s L4-02; HTML má i navazující větu o pozdním večeru a epizodě přes půlnoc.

**Meze:** Jedna věta. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/report-jidlo-noc-stacking.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-dcdd0e6ab3501890"></a>
#### 21. Věta o kumulativní hypoglykémii cituje L2-23

**ID:** `SYMBOL-dcdd0e6ab3501890` · **Funkce:** `258–260` · **Dekorátor:** ř. 257 · **Původní název:** `test_stacking_kumulativni_hypo_cituje_l2_23_2026_10_06`

**Příprava:** Parametrizace `zname, stacking, celkem`: (30, 12, 60) a (0, 0, 40), 2 instance; render `d22._render(d22._stats(…))` z `test_d2_2_stacking_minimum_2026_10_03.py` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl).

**Požadovaný assert contract:** [`_cituje`](#symbol-e167e9c249591b18) platí pro `Může vést k kumulativní hypoglykemii.` s L2-23.

**Meze:** Data `_stats` se nečetla; [`_sup_za`](#symbol-1cbdaa1967f3e464) vyžaduje aspoň jeden výskyt věty v obou instancích. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-c7d8ad400a476ef1"></a>
#### 22. Zóny GRI citují L4-06 a L4-07, vzorec jen L4-06

**ID:** `SYMBOL-c7d8ad400a476ef1` · **Funkce:** `265–270` · **Původní název:** `test_gri_zony_l4_06_a_l4_07_vzorec_jen_l4_06_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-c2897169c52b80cf) s GRI 15; karta GRI z [`_gri_karta`](davka-korekce-a-reportove-kontrakty.md#symbol-cd7d08d4ba942957).

**Požadovaný assert contract:** Za `>zóna A` v kartě je jediná citace s čísly L4-06 a L4-07; [`_cituje`](#symbol-e167e9c249591b18) platí pro popis zón A–E s L4-06 a L4-07 a pro vzorec `GRI = 3,0×VLow + 2,4×Low + 1,6×VHigh + 0,8×High` jen s L4-06.

**Meze:** Koeficienty vzorce jsou text šablony; výpočet GRI se nespouští. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-7b3462f1be5eec05"></a>
#### 23. Anglické rendery jsou bez češtiny, ručních odkazů a s citacemi

**ID:** `SYMBOL-7b3462f1be5eec05` · **Funkce:** `275–292` · **Původní název:** `test_anglicky_report_bez_cestiny_d8_2_2026_10_06`

**Příprava:** Fixture [`html_76_en`](#symbol-79c195c9162d706c) a pět dalších renderů v `en` (moduly 6, B25, d21, d22, d65).

**Požadovaný assert contract:** V žádném z šesti HTML [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde a není `ATTD 2019`, `ADA/ATTD`, `very stable` ani `ideál &ge;70`. [`_cituje`](#symbol-e167e9c249591b18) platí pro anglickou poznámku konsenzu k CV (L4-01), noc (L4-02), TAR2 s tečkou (L4-01 a L4-20), cíl ve Wellness (L4-01), B25 nad 10.0 (L4-01) a trend modulu 6 (L4-01 a L4-20).

**Meze:** Pro B25 a modul 6 se render volá znovu uvnitř aserce. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané anglické texty, ne výpočet).

<a id="symbol-9767ab283938b1c8"></a>
#### 24. Tištěné řetězce šablony nemají ruční odkazy

**ID:** `SYMBOL-9767ab283938b1c8` · **Funkce:** `295–308` · **Původní název:** `test_sablona_bez_rucnich_odkazu_2026_10_06`

**Příprava:** Text souboru `rh.__file__` parsovaný `ast`; řetězcové konstanty bez docstringů modulu, funkcí a tříd (stejný postup jako helper `_tistene_retezce` modulu 4, zde napsaný přímo v případu).

**Požadovaný assert contract:** Žádný řetězec neobsahuje `ATTD 2019`, `ADA/ATTD`, `velmi stabilní` ani `ideál &ge;70`.

**Meze:** Grep konstant zdroje, ne katalogů ani renderu. Vazba: bez CALC karty (případ kontroluje text zdroje šablony nebo katalogu, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d8-2-citace-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_2_citace_2026_10_06.py` · **Umístění:** `1–308` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje body S5-87 až S5-131 a K-D6-4 (citace u cílů, pediatrie, přesnost, po snídani, kvalita dat, CV, noc, stacking, zóny GRI). Importuje `ast`, `html` jako `_html`, `re`, `Path`, `pytest`, `export_report` jako `er`, `report_html` jako `rh`, `report_zdroje` jako `rz`, `_czech_hits`, testové moduly `b25`, `d21`, `d22`, `d65`, `d72` (modul 6) a `d76` (modul 7) a `translator` z `utils.i18n`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný (2 instance).

<a id="symbol-9db66a82d78679f2"></a>
#### `_cislo`

**ID:** `SYMBOL-9db66a82d78679f2` · **Umístění:** `51–58` · **Role:** pomocná definice

Vstupy: HTML a klíč zdroje. Ověří, že HTML má oddíl s kotvou `zdroje`, a v něm najde položku `<b>[N]</b>` s escapovaným textem registru klíče; vrátí N jako řetězec. Selže aserci, pokud oddíl nebo položka chybí. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 9, 22); dále helper [`_cituje`](#symbol-e167e9c249591b18).

<a id="symbol-1cbdaa1967f3e464"></a>
#### `_sup_za`

**ID:** `SYMBOL-1cbdaa1967f3e464` · **Umístění:** `61–69` · **Role:** pomocná definice

Vstupy: HTML a kotva textu. Ověří, že kotva v HTML je, a vrátí seznam: pro jednotlivé výskyty množinu čísel z citace `<sup class="cit"…>[a,b]</sup>` hned za ním, nebo `None`, když citace nenásleduje. Podle výskytu jména ve zdroji ho používají 4 z 24 případů modulu (č. 9, 16, 19, 22); dále helper [`_cituje`](#symbol-e167e9c249591b18).

<a id="symbol-e167e9c249591b18"></a>
#### `_cituje`

**ID:** `SYMBOL-e167e9c249591b18` · **Umístění:** `72–75` · **Role:** pomocná definice

Vstupy: HTML, kotva a klíče. Vrátí `True`, když za každým výskytem kotvy z [`_sup_za`](#symbol-1cbdaa1967f3e464) stojí citace s přesně množinou čísel klíčů podle [`_cislo`](#symbol-9db66a82d78679f2). Podle výskytu jména ve zdroji ho používá 19 z 24 případů modulu (č. 1, 2, 3, 4, 7, 8, 9, 10, 11, 12, 13, 14, 16, 18, 19, 20, 21, 22, 23).

<a id="symbol-dd1b27a58aca1418"></a>
#### `html_76`

**ID:** `SYMBOL-dd1b27a58aca1418` · **Umístění:** `79–80` · **Role:** pomocná definice

Fixture s rozsahem `module`: česky vykreslený `d76._render()` (helper modulu 7). Jménem ji žádá 9 z 24 případů modulu (č. 2, 4, 6, 8, 9, 11, 13, 19 a 20).

<a id="symbol-79c195c9162d706c"></a>
#### `html_76_en`

**ID:** `SYMBOL-79c195c9162d706c` · **Umístění:** `84–85` · **Role:** pomocná definice

Fixture s rozsahem `module`: anglicky vykreslený `d76._render("en")`. Jménem ji žádá 1 z 24 případů modulu (č. 23).

<a id="symbol-71b480e6239f0326"></a>
#### `_render_kvalita`

**ID:** `SYMBOL-71b480e6239f0326` · **Umístění:** `196–212` · **Role:** pomocná definice

Vstup: jazyk. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s aktivitou senzoru 60 % a dvěma varováními kvality přeloženými [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) (`report.quality.cgm` s 60 % a `report.quality.no_iob`) a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 16, 18).

## Dohledatelnost vnořených funkcí

Lambdy ani anonymní vnořené callbacky zmrazený inventář těchto souborů nemá a současný zdroj žádné neobsahuje. Dvě pojmenované vnořené funkce s vlastní logikou jsou podle `ROOT-UPRESNENI-VNORENE-FUNKCE.json` vedené jako pomocné definice s lexikálním vlastníkem a mají vlastní kotvu v oddílu modulu 6: `_kpi` uvnitř případu 6.2 a `s` uvnitř helperu `_snapshoty`.

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „bez rady“, „neutrálně“, „každý test dnes spadne“ nebo „všechny tóny“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů hledá v HTML jen vyjmenované řetězce a barvy v úseku vymezeném textovou značkou; jinou formulaci nebo barvu mimo úsek nevidí. Několik případů kontroluje jen text zdroje šablony nebo funkce (`inspect.getsource`, čtení souboru, `ast`), ne její běh; meze to uvádějí. Tvrzení o produkčním chování (prahy, konstanty, obsah katalogů a registru zdrojů) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 170 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, fixture `backend/tests/conftest.py`, soubory `docs/` čtené případy modulu 9, zadání v `docs/audit-overeni-2026-10-02/` ani zařízení. Produkční moduly `routers/report_html.py`, `routers/export_report.py`, `services/report_zdroje.py`, `utils/i18n.py` a katalogy `locales` se zde nově nečetly; odkazy vedou na jejich přijaté reference. Testové moduly, z nichž případy importují helpery, se v tomto balíku nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
