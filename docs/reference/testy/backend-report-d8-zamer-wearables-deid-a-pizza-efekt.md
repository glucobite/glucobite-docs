# Testy backendu: věty a prahy reportu D8, záměr u wearable zdrojů, de-identifikace a ruční pizza efekt

**Vlastník oblasti:** vývoj / testy serveru: věty, prahy, cíle a desetinný oddělovač reportu pro lékaře (D8-5 až D8-9), záměr uživatele u wearable zdrojů a překlad rady, de-identifikovaný dataset, ruční zadání pizza efektu a diagnostické SQL.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_d8_5_vety_vyklady_2026_10_06.py`, `test_d8_6_prahy_zjisteni_2026_10_06.py`, `test_d8_7_karta_bazalu_2026_10_06.py`, `test_d8_8_cile_kategorie_2026_10_06.py` a `test_d8_9_en_tecka_cache_2026_10_06.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitech `98361b77b` a `ff281cb91`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_d8_5_vety_vyklady_2026_10_06.py` | `bdecec07f09fad98be9d968989413d10e9fd32bed41c73c55c51f2a11ffb1fef` | 482 |
| `backend/tests/test_d8_6_prahy_zjisteni_2026_10_06.py` | `e3711883eebe7e836a2b2bc49379e49e0eeec96fe253db0b77efc2991c019882` | 440 |
| `backend/tests/test_d8_7_karta_bazalu_2026_10_06.py` | `509c08c0cdbfcba90155da8a4f4188346b4b2b9ce10bb2c35aaa9de42b910a3b` | 124 |
| `backend/tests/test_d8_8_cile_kategorie_2026_10_06.py` | `34e452c3686327846e1423e2b5872b1cd4345ed56a7acf0d9ee7359009cd9305` | 286 |
| `backend/tests/test_d8_9_en_tecka_cache_2026_10_06.py` | `2ae1f86df9b20dd3697c7b25a5e09e359b7ae9310bd5aafb2bfbe0ce6dfd3fcb` | 192 |
| `backend/tests/test_data_sources_2026_09_09.py` | `06570115f9c8e148d55def26586d606e3766a3c9e0e04e5092c041b1f2e01031` | 1867 |
| `backend/tests/test_data_sources_hint_i18n_2026_09_10.py` | `bca7ec01e8591123855f941e75a4065d0071bdac9d0ac77e053659f2c6ae31b5` | 411 |
| `backend/tests/test_deid_dataset.py` | `7cbfd8a0567f27b98d62333547dddbebd52553e181af1b02f2675ed07468a6c6` | 120 |
| `backend/tests/test_delayed_absorption_2026_08.py` | `ba5563a181dad81891c35ed8ca304e381a9b24ae05455bfdbff28b4d4179b14a` | 521 |
| `backend/tests/test_diagnosticke_sql_historie_jidel_2026_09_25.py` | `ae447a700d7be9976f576b7cdb96e5386d1eccaddbeaf5fae3c2020599a5b67a` | 54 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Skládání reportu](../backend/report-skladani.md) · [Klinické popisky reportu](../backend/report-klinicke-popisky.md) · [Jazyk reportu](../backend/jazyk-reportu.md) · [Registr wearables](../backend/registr-wearables.md) · [Stavy zdrojů v API](../backend/stavy-zdroju-api.md) · [Protokoly jídel](../backend/protokoly-jidel.md) · [Společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md)

Deset serverových testových modulů. Pět z balíku D8 (6. 10. 2026) hlídá text HTML reportu pro lékaře: věty bez příčin a rad, prahy zjištění se štítkem „pravidlo GlucoBite“, kartu podílu bazálu, cíle a kategorie jen s citací zdroje a desetinnou tečku v angličtině; případy vykreslují report rendererem [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad syntetickými daty bez databáze nebo čtou text zdroje šablony a katalogů. Dva moduly (9. a 10. 9. 2026) hlídají záměr uživatele u wearable zdrojů a radu „Co s tím?“ ve třech jazycích mobilu, část případů přes testovací databázi. Zbylé tři hlídají de-identifikovaný dataset, ruční zadání druhého vzestupu po jídle bez vlivu na návrh dávky a diagnostické SQL jen pro čtení. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o reportu, zdrojích a návrhu dávky

Testy nedokládají klinickou správnost reportu, úplnost odstranění rad ani správnost výpočtu dávky. Dokládají konkrétní řetězce v HTML vykresleném z jejich syntetických dat, hodnoty vrácené z volaných funkcí nebo text zdrojových souborů. Příklady:

- [Modul 1, případ 3](#symbol-e2604184c50b62d8): box nejslabších složek Wellness Score má větu „bez doporuceni“ a žádnou ze sedmi vyjmenovaných rad.
- [Modul 2, případ 9](#symbol-55ce76248f8809c1): box pozdního jídla počítá noci s průměrem nad 10,0 mmol/l s citací L4-01 a štítkem pravidla GlucoBite.
- [Modul 3, případ 4](#symbol-300876345ee0d48e): karta podílu bazálu se ukáže pod 30 % a nad 60 %; ověřeno v pěti bodech.
- [Modul 4, případ 5](#symbol-fb7a7c07fb17eac4): tlak 135/85 má cíl při léčbě s citací LX5-02 a v tabulce žádnou kategorii ani červenou.
- [Modul 5, případ 10](#symbol-7117a7860efe4f1d): viditelný text devíti anglických renderů nemá desetinnou čárku.
- [Modul 6, případ 1](#symbol-540251da63ed3c7f): bez řádku záměru se zdroj hlídá jako před vlnou tří stavů.
- [Modul 6, případ 68](#symbol-312d8e2a3aa3075d): po volbě „nepoužívám“ zmizí Garmin z čerstvosti, coverage i z hlášení reportu a token v DB zůstává; jen s testovací DB.
- [Modul 7, případ 12](#symbol-c8c7bf13a7fb9394): starší klient dostane v `hint` stejnou českou větu a jediné nové pole je `hint_key`.
- [Modul 8, případ 1](#symbol-deebe3cd284392af): de-identifikovaný dataset obsahuje jen uživatele se souhlasem `model_training`.
- [Modul 9, případ 18](#symbol-5141a2c453156dcb): ruční zadání druhého vzestupu nezmění navrženou dávku 5,5 U ani vyjmenovaná pole rozpadu, mění jen připomínku.
- [Modul 10, případ 1](#symbol-96c8650e87243d7f): diagnostické SQL jsou v transakci jen pro čtení a jejich dotazy začínají `WITH` nebo `SELECT`.

Anglické varianty kontrolují nepřítomnost češtiny helperem [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z jiného testového modulu. Případy se značkou `pytest.mark.db` (23 v modulu 6), všechny případy modulu 8 a případ 10.2 potřebují testovací databázi z conftestu. Citlivé hodnoty ze zdroje (připojovací řetězec s heslem, syntetický klíč JWT, hesla a e-maily testovacích uživatelů) se zde neopisují.

V souborech je 349 evidovaných identit: 239 terminálních test cases, 88 vlastních pomocných definic (64 definic nejvyšší úrovně včetně fixture a tříd a 24 pojmenovaných vnořených funkcí a metod), 12 vnořených lambd (11 uvnitř případů, 1 uvnitř helperu) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, HbA1c, TIR a podíly v %, inzulin v jednotkách U, krevní tlak v mmHg, BMI v kg/m², časy v minutách, hodinách a dnech. Čísla v testech jsou syntetická vstupní data nebo očekávaný text; dokládají, co program podle testu vypíše nebo vrátí, nikoli medicínskou správnost ani klinickou vhodnost prahů a cílů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; u modulu 9 jen popisuje, že test porovnává návrh dávky se zadáním a bez něj.

- [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md) — vzorce v mapě týdne (modul 1).
- [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md) a [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md) — okno jídla, pozdní jídlo a večerní bolus před nočním hypem (moduly 1, 2 a 5).
- [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md) a [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md) — PPG a krevní tlak (moduly 2 a 4).
- [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md) — laboratorní HbA1c proti GMI (modul 2).
- [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md) — spánek (modul 4).
- [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md), [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md) a [CALC-SOURCE-FRESHNESS-API](../../technika/statistiky-signaly-trendy.md) — kvalita dat, pokrytí a čerstvost wearable zdrojů (modul 6).
- [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md) a [CALC-DAVKA](../../medicina/davka.md) — sladění ručního zadání druhého vzestupu s měřením a nezměněný návrh dávky (modul 9).

Případy, které kontrolují katalogy, jazyk, text zdroje, verzi cache, stavy a kontrakt zdrojů, schéma, de-identifikaci nebo diagnostické SQL, vlastní CALC vazbu nemají; u každého je důvod uvedený. Karty vzorců v datech ([souhrnné vzorce](../../technika/report-vzorce-a-stres.md)) vlastní CALC ID nemají. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_d8_5_vety_vyklady_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_5_vety_vyklady_2026_10_06.py`

Serverový modul D8-5 (6. 10. 2026) hlídá, že šablona reportu `routers/report_html.py` a karty vzorců z [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) nemají kauzální a hodnoticí věty, imperativy („Sledujte…“) ani obecné výklady bez zdroje: box „Co zlepšit“ jen vypíše nejslabší složky Wellness Score a korekce, vynechané bolusy, BVI, hyperglykémie, heatmapa, Body Battery, označené dny, dva CGM, korelace a karta IF jsou popis dat; věty jmenující dávkování odkazují na lékaře. Rendery přebírá z jiných testových modulů: [`_render`](alarm-cgm-priorita-report-a-dexcom.md#symbol-dc34d8aff7d93888) (`d73`), [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-55504109ac11825a) a [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-94004d1a4ddd5d49) (`d74`), [`_render`](davka-korekce-isf-historie-a-zaznamy.md#symbol-3caf15457b101b74) (`d84`) a z modulů D6-4a ([`_render`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-2b2357ce6dc7763c) a [`_adv_vse`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-306ac58b5c007714), `d64a`), D6-8 ([`_render`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-0a92221a890e26cd), `d68`) a D7-6 ([`_render`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-6cd459c489310073) a [`_adv`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-f1f8b827c510a654), `d76`), popsaných v přijaté stránce dávky W2-06; tištěné řetězce šablony vrací [`_tistene_retezce`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-e0de6c4391fbdfbf) z modulu D6-9. Čtyři fixture s rozsahem modulu ([`wellness_cs`](#symbol-cc2f1cb5574db858), [`bolusy_cs`](#symbol-807ba05a23f3a9e8), [`hypo_cs`](#symbol-900aae4cf090643d) a [`nositelna_cs`](#symbol-5d90bcf164aadf42)) sdílejí rendery. Konstanty `NEUTRALNI` (`rh.NEUTRALNI_TEXT_D73`), `ZAKAZANE_SABLONA` (38 frází), `NOVE_KLICE_REPORT` (31 klíčů), `NOVE_KLICE_MESSAGES` (7 klíčů) a `ADV_VZORCE` nemají vlastní identitu. Docstring uvádí, že každý test „dnes spadne → po opravě projde“; je to tvrzení autora testu, ne zde provedený běh. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se zde znovu nečetlo ([přijatá reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md)). Případy jsou synchronní, bez `pytestmark`. Anglické varianty volají [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z `tests.test_report_en_p3b_2026_09_28`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-2997e279e455c513"></a>
#### 1. Fráze odstraněné v D8-5 nejsou v tištěných řetězcích šablony

**ID:** `SYMBOL-2997e279e455c513` · **Funkce:** `101–103` · **Dekorátor:** ř. 100 · **Původní název:** `test_fraze_neni_v_tistenych_textech_sablony_2026_10_06`

**Příprava:** Parametrizace `fraze` přes 38 položek `ZAKAZANE_SABLONA` (38 instancí). Řetězce vrací `_tistene_retezce` z modulu D6-9 (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)); bez renderu.

**Požadovaný assert contract:** Seznam prvních 80 znaků tištěných řetězců, které frázi obsahují, je prázdný.

**Meze:** Jde o textový grep zdroje šablony, ne o render; jiné formulace téhož výkladu test nevidí. Komentář u konstanty, že „dnes“ je v šabloně každá fráze, je historický údaj autora testu. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, katalogu nebo jiného souboru, ne výpočet).

<a id="symbol-2d5087e4774ba0ae"></a>
#### 2. Nové klíče D8-5 jsou v českém i anglickém katalogu

**ID:** `SYMBOL-2d5087e4774ba0ae` · **Funkce:** `106–116` · **Původní název:** `test_nove_klice_cs_en_2026_10_06`

**Příprava:** Import `locales.cs` a `locales.en` uvnitř případu.

**Požadovaný assert contract:** Všech 31 klíčů `NOVE_KLICE_REPORT` je v `REPORT_TEXTS` obou katalogů a 7 klíčů `NOVE_KLICE_MESSAGES` v `MESSAGES` obou katalogů; šest starých klíčů (např. `report.pattern.small_corrections.text` a `report.p3b.hypothesis`) je v českém `MESSAGES` nebo `REPORT_TEXTS`.

**Meze:** Kontroluje jen přítomnost klíčů, ne jejich text. Komentář „úklid po 31. 10.“ je plán autora testu. Vazba: bez CALC karty (případ kontroluje klíče katalogu textů, ne glykemické hodnoty).

<a id="symbol-e2604184c50b62d8"></a>
#### 3. Box nejslabších složek Wellness Score je bez rad

**ID:** `SYMBOL-e2604184c50b62d8` · **Funkce:** `126–134` · **Původní název:** `test_nejslabsi_slozky_bez_rad_2026_10_06`

**Příprava:** Fixture [`wellness_cs`](#symbol-cc2f1cb5574db858). Box je úsek HTML od `Nejslabší složky skóre` po nejbližší `</ul>`.

**Požadovaný assert contract:** Box obsahuje `Podle podílu dosažených bodů z maxima složky; bez doporučení.` a položku `<li style="margin:4px 0"><b>Spánek</b></li>`; neobsahuje `hygiena`, `pomuze`, `Pomůže`, `probrat`, `Zvažte`, `Sledujte` ani `je nízký`. Celé HTML neobsahuje `Co zlepšit`.

**Meze:** Body složek z komentáře (TIR 28/30, Bez hypo 18/20, Spánek 6/15, jen spánek pod 85 %) test neověřuje; kontroluje jen položku Spánek. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-0816205510e71563"></a>
#### 4. Popis vah skóre je bez slova „nejdůležitější“

**ID:** `SYMBOL-0816205510e71563` · **Funkce:** `137–139` · **Původní název:** `test_popis_vah_bez_nejdulezitejsi_2026_10_06`

**Příprava:** Fixture [`wellness_cs`](#symbol-cc2f1cb5574db858).

**Požadovaný assert contract:** HTML obsahuje `<b>TIR 30</b> = největší váha; <b>Bez hypo 20</b>` a neobsahuje `nejdulezitejsi`.

**Meze:** Kontroluje jen jeden úsek popisu vah. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-a3e4d1f7541bae17"></a>
#### 5. Oddíl HbA1c a BMI je bez hodnocení trendu

**ID:** `SYMBOL-a3e4d1f7541bae17` · **Funkce:** `142–145` · **Původní název:** `test_hba1c_bez_hodnoceni_trendu_2026_10_06`

**Příprava:** Fixture [`wellness_cs`](#symbol-cc2f1cb5574db858).

**Požadovaný assert contract:** HTML obsahuje `BMI je dopocitano z hmotnosti a výšky z profilu pacienta.</div>` a neobsahuje `Klesající HbA1c`.

**Meze:** Název mluví o HbA1c; kladná kontrola se týká věty o BMI a hodnocení trendu HbA1c se kontroluje jen nepřítomností jedné fráze. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-c7eb5c3bdbb0747a"></a>
#### 6. Anglický Wellness a HbA1c bez češtiny a bez dřívějších rad

**ID:** `SYMBOL-c7eb5c3bdbb0747a` · **Funkce:** `148–158` · **Původní název:** `test_wellness_hba1c_anglicky_2026_10_06`

**Příprava:** Anglický render `d68._render("en")` (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)).

**Požadovaný assert contract:** `_czech_hits` vrátí prázdný seznam; HTML obsahuje `Weakest score components`, `By the share of points achieved out of the component maximum; no recommendations.`, `= the greatest weight;` a `BMI is calculated from weight and height in the patient profile.</div>`; neobsahuje `Decreasing HbA1c`, `glycaemic control is the most important`, `Sleep hygiene` ani `What to improve`.

**Meze:** Jen vyjmenované řetězce; co je čeština, určuje helper z jiného modulu. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-72116deb99e3b95e"></a>
#### 7. Úspěšnost korekcí má definici okna

**ID:** `SYMBOL-72116deb99e3b95e` · **Funkce:** `180–183` · **Původní název:** `test_korekce_definice_uspesnosti_2026_10_06`

**Příprava:** Fixture [`bolusy_cs`](#symbol-807ba05a23f3a9e8).

**Požadovaný assert contract:** HTML obsahuje `Úspěšnost korekcí (konec v 3,9&#8211;10,0 mmol/L; okno 30 min &#8211; 3 h po korekci)` a neobsahuje `CGM v cíli za 2-3h`.

**Meze:** Hodnota úspěšnosti se nekontroluje, jen definice v popisku. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-cc4ba2933b9267cf"></a>
#### 8. Hypo po korekcích je popis dat v neutrální barvě

**ID:** `SYMBOL-cc4ba2933b9267cf` · **Funkce:** `186–192` · **Původní název:** `test_korekce_po_ktere_hypo_popis_dat_neutralne_2026_10_06`

**Příprava:** Fixture [`bolusy_cs`](#symbol-807ba05a23f3a9e8) (`correction_overshoot_count = 2`).

**Požadovaný assert contract:** HTML obsahuje `&#9432; Hypo následovalo po 2 korekcích.</div>`; 120 znaků před touto větou obsahuje `color:{NEUTRALNI};font-style:italic` s hodnotou `rh.NEUTRALNI_TEXT_D73`; HTML neobsahuje `vedla k hypoglykemii` ani `neuspesna`.

**Meze:** Barva se hledá jen v pevném okně 120 znaků; hodnotu konstanty test nečte, jen ji dosazuje. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-ccf575b458991957"></a>
#### 9. Okno úspěšnosti korekce se bere z konstant

**ID:** `SYMBOL-ccf575b458991957` · **Funkce:** `195–199` · **Původní název:** `test_korekce_definice_z_konstant_2026_10_06`

**Příprava:** `monkeypatch` nastaví `er.KOREKCE_OKNO_OD` na 45 min a `er.KOREKCE_OKNO_DO` na 4 h; render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-55504109ac11825a).

**Požadovaný assert contract:** HTML obsahuje `okno 45 min &#8211; 4 h po korekci)`.

**Meze:** Ověřuje, že popisek čte konstanty; jejich výchozí hodnoty test nečte. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-8742ad44ae2efb5c"></a>
#### 10. Vynechané bolusy jsou bez tvrzení o příčině

**ID:** `SYMBOL-8742ad44ae2efb5c` · **Funkce:** `202–204` · **Původní název:** `test_vynechane_bolusy_bez_kauzality_2026_10_06`

**Příprava:** Fixture [`bolusy_cs`](#symbol-807ba05a23f3a9e8).

**Požadovaný assert contract:** HTML obsahuje `Data z NovoPen 6 NFC — párování jídlo +-30 min od dávky.` a neobsahuje `způsobuje postprandiální`.

**Meze:** Jedna kladná a jedna záporná věta. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-1bedd4582503f261"></a>
#### 11. Rozptyl dávek je bez hypotézy a asistent bez označení PERSONA

**ID:** `SYMBOL-1bedd4582503f261` · **Funkce:** `207–211` · **Původní název:** `test_bvi_bez_hypotezy_a_asistent_bez_persona_2026_10_06`

**Příprava:** Fixture [`bolusy_cs`](#symbol-807ba05a23f3a9e8).

**Požadovaný assert contract:** HTML obsahuje `Rozptyl dávek u stejného názvu jídla: 65 %` a `Orientační — konzultujte s lékařem.`; neobsahuje `Rozptyl dávek může být dán` ani `PERSONA`.

**Meze:** Hodnota 65 % pochází z dat `d74._adv`; výpočet rozptylu se nekontroluje. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-46cba5827369b92f"></a>
#### 12. Anglické texty korekcí a bolusů

**ID:** `SYMBOL-46cba5827369b92f` · **Funkce:** `214–227` · **Původní název:** `test_bolusy_anglicky_2026_10_06`

**Příprava:** Stejná data jako [`bolusy_cs`](#symbol-807ba05a23f3a9e8), render [`_render_adv`](#symbol-98a2be04e49bb184) nad `d74` v jazyce `en`.

**Požadovaný assert contract:** Bez češtiny podle `_czech_hits`; obsahuje `Hypoglycaemia followed 2 corrections.`, `Correction success rate (end value within`, `mmol/L; window 30 min &#8211; 3 h after the correction)`, `Data from NovoPen 6 NFC — meal pairing within +-30 min of the dose.` a `Indicative — consult the clinician.`; neobsahuje `led to hypoglycaemia`, `unsuccessful`, `causes postprandial`, `PERSONA` ani `may be due to portion size`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-c7db606119b62f5f"></a>
#### 13. TAR po aktivitě je bez hypotézy o příčině

**ID:** `SYMBOL-c7db606119b62f5f` · **Funkce:** `237–240` · **Původní název:** `test_post_cviceni_bez_hypotezy_2026_10_06`

**Příprava:** Fixture [`hypo_cs`](#symbol-900aae4cf090643d).

**Požadovaný assert contract:** HTML obsahuje `TAR po fyzické aktivitě` a `Režim po aktivitě (jídlo, korekce) probrat s lékařem.`; neobsahuje `Možná příčina` ani `replenishment`.

**Meze:** Data aktivity určuje render `d73`; jejich obsah se zde nečetl. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-64bc4884ff14e08a"></a>
#### 14. Léčba hypa je bez výkladu typu cukru

**ID:** `SYMBOL-64bc4884ff14e08a` · **Funkce:** `243–245` · **Původní název:** `test_lecba_hypa_bez_vykladu_typu_cukru_2026_10_06`

**Příprava:** Fixture [`hypo_cs`](#symbol-900aae4cf090643d).

**Požadovaný assert contract:** HTML obsahuje `<b>Rebound</b> = glykemie` a neobsahuje `nese rychlost nástupu`.

**Meze:** Kontroluje jen začátek definice reboundu. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-3b58ad05c7eb387b"></a>
#### 15. Epizody hyperglykémie jsou bez výčtu možných příčin

**ID:** `SYMBOL-3b58ad05c7eb387b` · **Funkce:** `248–251` · **Původní název:** `test_hyper_epizody_bez_vyctu_pricin_2026_10_06`

**Příprava:** Fixture [`hypo_cs`](#symbol-900aae4cf090643d).

**Požadovaný assert contract:** HTML obsahuje `Souvislosti jsou popis dat` (podle komentáře se sekce vykreslila) a neobsahuje `Další možné příčiny` ani `menstruační cyklus`.

**Meze:** Že jde o sekci hyperglykémií, test dovozuje jen z jedné věty. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-38ff917d98ec35c5"></a>
#### 16. Úvod heatmapy je popis bez hypotézy

**ID:** `SYMBOL-38ff917d98ec35c5` · **Funkce:** `254–257` · **Původní název:** `test_heatmapa_uvod_bez_hypotezy_2026_10_06`

**Příprava:** Fixture [`hypo_cs`](#symbol-900aae4cf090643d).

**Požadovaný assert contract:** HTML obsahuje `Průměrná glykemie / variabilita (SD) podle dne týdne a hodiny.` a neobsahuje `Odhaluje opakující` ani `pátek večer`.

**Meze:** Kontroluje jen úvodní větu. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-e6f0f5d376c0755b"></a>
#### 17. Anglická léčba hypa, aktivita a heatmapa

**ID:** `SYMBOL-e6f0f5d376c0755b` · **Funkce:** `260–266` · **Původní název:** `test_hypo_aktivity_anglicky_2026_10_06`

**Příprava:** Anglický render `d73._render("en")`.

**Požadovaný assert contract:** Bez češtiny; obsahuje `Mean glucose / variability (SD) by day of week and hour.`; neobsahuje `glycogen replenishment`, `Possible cause`, `Reveals recurring`, `Other possible causes` ani `speed of onset`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-f12cdabefd5ed580"></a>
#### 18. Body Battery je bez hypotézy

**ID:** `SYMBOL-f12cdabefd5ed580` · **Funkce:** `289–293` · **Původní název:** `test_body_battery_bez_hypotezy_2026_10_06`

**Příprava:** Fixture [`nositelna_cs`](#symbol-5d90bcf164aadf42).

**Požadovaný assert contract:** HTML obsahuje `slouží jako podpůrný signál.<br><br>Graf zobrazuje průběh BB` a neobsahuje `Hypotéza` ani `glykogenové zásoby`.

**Meze:** Jedna kladná věta a dvě záporné fráze. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-2f7fa12640cb834a"></a>
#### 19. Označené dny a víkend jsou bez výzvy „Sledujte“

**ID:** `SYMBOL-2f7fa12640cb834a` · **Funkce:** `296–303` · **Původní název:** `test_oznacene_dny_a_vikend_bez_sledujte_2026_10_06`

**Příprava:** Fixture [`nositelna_cs`](#symbol-5d90bcf164aadf42).

**Požadovaný assert contract:** HTML obsahuje `<strong>Označené dny (interní ukazatel):</strong> 4 (2026-09-01, 2026-09-02, 2026-09-03, 2026-09-04).` a `TIR o víkendu horší o 20 p. b. oproti pracovním dnům.`; neobsahuje `20% oproti pracovním dnům.`, `Sledujte vzorec` ani `Sledujte režim`. Rozdíl TIR v procentních bodech požaduje test od commitu `ff281cb91` (komentář R-2, 17. 11. 2026).

**Meze:** Čtyři označené dny pocházejí z `d76._adv` (nečteno); víkendová data doplnil [`_adv_d76_plus`](#symbol-d626220053ffb76a). Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-75c07aa00ced4f45"></a>
#### 20. Závažná hypoglykémie odkazuje na lékaře bez jmenování dávkování

**ID:** `SYMBOL-75c07aa00ced4f45` · **Funkce:** `306–310` · **Původní název:** `test_zavazne_hypo_bez_jmenovani_davkovani_2026_10_06`

**Příprava:** Fixture [`nositelna_cs`](#symbol-5d90bcf164aadf42) (`hypo_level2 = 2`).

**Požadovaný assert contract:** HTML obsahuje `<strong>Závažné hypoglykemie:</strong> 2x pod 3,0 mmol/L. Probrat s lékařem.` a neobsahuje `Bezpečnostní priorita` ani `dávkování a načasování`.

**Meze:** Kontroluje jednu větu a dvě fráze. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-9a0fc3722ff9dfea"></a>
#### 21. Porovnání dvou CGM je bez uklidňující věty

**ID:** `SYMBOL-9a0fc3722ff9dfea` · **Funkce:** `313–316` · **Původní název:** `test_dva_cgm_bez_uklidneni_2026_10_06`

**Příprava:** Fixture [`nositelna_cs`](#symbol-5d90bcf164aadf42).

**Požadovaný assert contract:** HTML obsahuje `stejná definice, jakou používá aplikace pro upozornění v reálném čase. Počítáno jen ze senzorových hodnot` a neobsahuje `běžný provoz`.

**Meze:** Data dvou CGM určuje `d76._adv` (nečteno). Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-d4e10c509d5c6ab0"></a>
#### 22. Wellness pro lékaře je bez „špatných dní“

**ID:** `SYMBOL-d4e10c509d5c6ab0` · **Funkce:** `319–324` · **Původní název:** `test_wellness_pro_lekare_bez_spatnych_dni_2026_10_06`

**Příprava:** Fixture [`nositelna_cs`](#symbol-5d90bcf164aadf42).

**Požadovaný assert contract:** HTML obsahuje `Nenahrazuje standardní klinické ukazatele (TIR, GMI, TBR).</div>` a neobsahuje `ukázatele`, `špatných dní` ani `sledovat trend`.

**Meze:** Komentář R-1.7 popisuje opravu překlepu. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-5c5062076f54fd5e"></a>
#### 23. Síla korelace má štítek „pravidlo GlucoBite“

**ID:** `SYMBOL-5c5062076f54fd5e` · **Funkce:** `327–328` · **Původní název:** `test_korelace_sila_se_stitkem_pravidlo_gb_2026_10_06`

**Příprava:** Fixture [`nositelna_cs`](#symbol-5d90bcf164aadf42) (korelace HRV × TIR s r 0,42 a n 10 z [`_adv_d76_plus`](#symbol-d626220053ffb76a)).

**Požadovaný assert contract:** HTML obsahuje `silná od 0,7 (pravidlo GlucoBite). kladná = obě hodnoty`.

**Meze:** Výpočet korelace se nespouští; kontroluje se jen legenda. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-65753efbf84898e0"></a>
#### 24. Anglická nositelná elektronika bez dřívějších vět

**ID:** `SYMBOL-65753efbf84898e0` · **Funkce:** `331–342` · **Původní název:** `test_nositelna_anglicky_2026_10_06`

**Příprava:** Data [`_adv_d76_plus`](#symbol-d626220053ffb76a), render [`_render_adv`](#symbol-98a2be04e49bb184) nad `d76` v jazyce `en`.

**Požadovaný assert contract:** Bez češtiny; obsahuje `strong from 0.7 (GlucoBite rule). positive = both values`, `x below 3.0 mmol/L. Discuss with the clinician.`, `20 pp compared with weekdays.`, `It does not replace standard clinical indicators (TIR, GMI, TBR).</div>` a `the same definition the app uses for real-time alerts. Calculated only`; neobsahuje `Monitor the pattern`, `Monitor the weekend`, `Hypothesis`, `Safety priority`, `normal operation`, `bad days` ani `insulin dosing and timing`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-dcdd2814124a8fb8"></a>
#### 25. Karta přerušovaného půstu je bez reference a hypotézy

**ID:** `SYMBOL-dcdd2814124a8fb8` · **Funkce:** `347–355` · **Původní název:** `test_if_karta_bez_reference_a_hypotezy_2026_10_06`

**Příprava:** Render `d64a._render(d64a._adv_vse(if_okno=True))` z modulu D6-4a (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)).

**Požadovaný assert contract:** HTML obsahuje `Detekován vzorec přerušovaného půstu` a `&#9888; Režim IF probrat s endokrinologem. Průměrný začátek stravování:`; neobsahuje `Zaharieva`, `Rinaldi`, `prodlouženým lačněním`, `a dávkování probrat` ani `Pozdní jídlo a noční hyperglykemii probrat s lékařem.`.

**Meze:** Poslední zápor je podle komentáře R-1.3 změna z dřívější přítomnosti: věta se tiskne jen při nálezu, který model nemá. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-5226e6ebeeec7985"></a>
#### 26. Standardní okno jídla je popis dat

**ID:** `SYMBOL-5226e6ebeeec7985` · **Funkce:** `358–361` · **Původní název:** `test_standardni_okno_popis_dat_2026_10_06`

**Příprava:** Render `d64a._render(d64a._adv_vse(if_okno=False))`.

**Požadovaný assert contract:** HTML obsahuje `— standardní vzorec. Ranní TBR (blok 06–12h):` a neobsahuje `Sledujte korelaci`.

**Meze:** Jedna kladná a jedna záporná věta. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-42096a9722a9db18"></a>
#### 27. Anglické okno jídla bez češtiny a bez věty o pozdním jídle

**ID:** `SYMBOL-42096a9722a9db18` · **Funkce:** `365–370` · **Dekorátor:** ř. 364 · **Původní název:** `test_stravovaci_okno_anglicky_2026_10_06`

**Příprava:** Parametrizace `if_okno` True a False (2 instance), render `d64a` v jazyce `en`.

**Požadovaný assert contract:** Bez češtiny; neobsahuje `Zaharieva`, `Monitor the correlation` ani `Discuss late meals and overnight hyperglycaemia with the clinician.`.

**Meze:** Kladný anglický text se nekontroluje; poslední zápor vysvětluje komentář R-1.3. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-a998b2a00c0e7709"></a>
#### 28. Úvod načasování bolusu je bez výkladu

**ID:** `SYMBOL-a998b2a00c0e7709` · **Funkce:** `375–378` · **Původní název:** `test_bolus_timing_uvod_bez_vykladu_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-isf-historie-a-zaznamy.md#symbol-3caf15457b101b74).

**Požadovaný assert contract:** HTML obsahuje `Kladné = inzulin po jídle.<br>Data z párování NovoPen 6 NFC` a neobsahuje `začne působit dříve`.

**Meze:** Jedna kladná a jedna záporná věta. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-fb19f57845d87b94"></a>
#### 29. Denní karta spojuje bolus a hypo bez šipky

**ID:** `SYMBOL-fb19f57845d87b94` · **Funkce:** `381–384` · **Původní název:** `test_denni_karta_bez_sipky_2026_10_06`

**Příprava:** Fixture [`bolusy_cs`](#symbol-807ba05a23f3a9e8).

**Požadovaný assert contract:** HTML obsahuje šablonový řetězec skriptu `${d.m249_warning.bolus_time}; hypo ${d.m249_warning.hypo_time} (souvislost, ne příčina)</div>` a neobsahuje `&#8594; hypo ${d.m249_warning`.

**Meze:** Kontroluje text skriptu v HTML, ne kartu vykreslenou v prohlížeči. Vazba: bez CALC karty (případ kontroluje znění a vzhled textu reportu, ne výpočet hodnoty).

<a id="symbol-ac4949adedde7795"></a>
#### 30. Filtr IOB nalačno je lidská věta bez vzorce a bez slova „bias“

**ID:** `SYMBOL-ac4949adedde7795` · **Funkce:** `387–393` · **Původní název:** `test_nalacno_iob_filtr_bez_tvrzeni_2026_10_06`

**Příprava:** Bez renderu; tištěné řetězce šablony z `_tistene_retezce` (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)).

**Požadovaný assert contract:** Žádný řetězec neobsahuje `max(0,5; TDD&times;3%)`; aspoň jeden obsahuje `práh = 3 % průměrné denní dávky inzulinu` a žádný z těchto řetězců neobsahuje `bias`.

**Meze:** Komentář R-1.6 popisuje přechod ze vzorce na větu; kontroluje se jen text zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, katalogu nebo jiného souboru, ne výpočet).

<a id="symbol-63973de6b86fc704"></a>
#### 31. Karta častých malých korekcí je bez tvrzení o datech a s definicí úspěšnosti

**ID:** `SYMBOL-63973de6b86fc704` · **Funkce:** `420–425` · **Původní název:** `test_male_korekce_bez_tvrzeni_o_datech_s_definici_2026_10_06`

**Příprava:** Karty z [`_vzorce`](#symbol-08402da80aec109e) nad `ADV_VZORCE`, kartu podle začátku titulku vybere [`_karta`](#symbol-ac18b5f1ee770eeb) (`Časté malé korekce`). `ADV_VZORCE` má korekční poměr 50 %, průměr 1,5 U, 20 korekcí, úspěšnost 60 %, 5 hypo, z toho 3 noční, bazál ve 21 h s rozptylem 4 h a hypo hodiny 1:00 (20 %) a 12:00 (15 %).

**Požadovaný assert contract:** Text karty neobsahuje `ne o chybu v datech` ani `nezaznamenaná jídla` a končí mezerou a větou `Úspěšnost korekcí je 60 % (konec v 3,9–10,0 mmol/L za 30 min – 3 h po korekci).`

**Meze:** Kontroluje jen konec textu a dvě fráze. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-f20308e966ad9e52"></a>
#### 32. Karta nočních hypoglykémií je bez slova „hlavně“

**ID:** `SYMBOL-f20308e966ad9e52` · **Funkce:** `428–431` · **Původní název:** `test_nocni_hypo_bez_hlavne_2026_10_06`

**Příprava:** Karty z [`_vzorce`](#symbol-08402da80aec109e) nad `ADV_VZORCE`, kartu podle začátku titulku vybere [`_karta`](#symbol-ac18b5f1ee770eeb) (`Hypoglykémie v noci`).

**Požadovaný assert contract:** Titulek je přesně `Hypoglykémie v noci: 3 z 5`; titulek ani text neobsahují `hlavně`.

**Meze:** Jedna kombinace dat. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-df932d51ac9f1db0"></a>
#### 33. Karta bazálu popisuje kolísání času bez rady k dávce

**ID:** `SYMBOL-df932d51ac9f1db0` · **Funkce:** `434–439` · **Původní název:** `test_bazal_cas_kolisa_a_bez_davky_2026_10_06`

**Příprava:** Karty z [`_vzorce`](#symbol-08402da80aec109e) nad `ADV_VZORCE`, kartu podle začátku titulku vybere [`_karta`](#symbol-ac18b5f1ee770eeb) (`Bazál a noční`).

**Požadovaný assert contract:** Text obsahuje `Čas aplikace bazálu kolísá ±4 h.`, končí `<b>Noční hypoglykémie probrat s lékařem.</b>` a neobsahuje `zvyšuje riziko`, `dávka bazálu` ani `neupravuj`.

**Meze:** Jedna kombinace dat. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-86f9797f87dceb0f"></a>
#### 34. Karta ostrých hypo oken je bez slova „typicky“

**ID:** `SYMBOL-86f9797f87dceb0f` · **Funkce:** `442–445` · **Původní název:** `test_hypo_hodiny_bez_typicky_2026_10_06`

**Příprava:** Karty z [`_vzorce`](#symbol-08402da80aec109e) nad `ADV_VZORCE`, kartu podle začátku titulku vybere [`_karta`](#symbol-ac18b5f1ee770eeb) (`Ostrá hypo okna`).

**Požadovaný assert contract:** Text neobsahuje `typicky` a obsahuje `1:00 (20%), 12:00 (15%)`.

**Meze:** Jedna kombinace dat. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-f89a7312c9ffe886"></a>
#### 35. Anglické karty vzorců

**ID:** `SYMBOL-f89a7312c9ffe886` · **Funkce:** `448–459` · **Původní název:** `test_vzorce_anglicky_2026_10_06`

**Příprava:** [`_vzorce`](#symbol-08402da80aec109e) nad `ADV_VZORCE` v jazyce `en`; titulky a texty karet spojené mezerou.

**Požadovaný assert contract:** Bez češtiny; obsahuje `Overnight hypoglycaemia: 3 of 5`, `(end value within 3.9–10.0 mmol/L 30 min – 3 h after the correction)`, `Basal administration time varies by ±4 h.` a `Discuss overnight hypoglycaemia with the clinician.`; neobsahuje `mainly overnight`, `not a data error`, `increase overnight variability`, `typically night` ani `adjust the dose`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-c7a3e41aa05e21cf"></a>
#### 36. Vzorec hodiny mimo rozmezí je popis s desetinným oddělovačem podle jazyka

**ID:** `SYMBOL-c7a3e41aa05e21cf` · **Funkce:** `473–482` · **Dekorátor:** ř. 468–472 · **Zmrazený rozsah (historie):** `470–479` · **Původní název:** `test_heatmapa_mimo_pasmo_popis_2026_10_06`

**Příprava:** Parametrizace `(locale, ocekavane)` pro `cs` a `en` (2 instance). Mřížka [`_heatmapa_mimo`](#symbol-e82bbb4cce7ebcc0) (průměr 12,0 mmol/l ve 14 h, jinak 7,0); jazyk nastaví `er._report_locale_var` a po výpočtu ho vrátí; volá se [`_calc_heatmap_patterns`](../backend/report-heatmap-aktivita.md#symbol-de0aac00f3432fc8).

**Požadovaný assert contract:** Vzorec typu `out_of_range` má popis přesně `Průměr hodiny mimo 3,9–10,0 mmol/L: 14h (12,0 mmol/L, vysoká)` (cs), resp. `Hourly mean outside 3.9–10.0 mmol/L: 14h (12.0 mmol/L, high)` (en); popis neobsahuje `Stabilně` ani `Consistently` a `severity` je `medium`.

**Meze:** Komentář RUN5-NAL-4 vysvětluje desetinnou čárku v češtině. Jiné typy vzorců se nekontrolují. Vazba: [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d8-5-vety-vyklady-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_5_vety_vyklady_2026_10_06.py` · **Umístění:** `1–482` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje body D8-5 (S5-21 až S5-128), rozhodnutí 8 a věci odložené z D7-3 až D8-4. Importuje `timedelta`, `pytest`, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, testové moduly `d64a`, `d68`, `d73`, `d74`, `d76` a `d84`, `_tistene_retezce` a `_czech_hits`. Konstanty `NEUTRALNI`, `ZAKAZANE_SABLONA`, `NOVE_KLICE_REPORT`, `NOVE_KLICE_MESSAGES` a `ADV_VZORCE` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; tři případy jsou parametrizované (38, 2 a 2 instance).

<a id="symbol-cc2f1cb5574db858"></a>
#### `wellness_cs`

**ID:** `SYMBOL-cc2f1cb5574db858` · **Umístění:** `122–123` · **Role:** pomocná definice

Fixture s rozsahem modulu. Bez vstupu vrátí CZ HTML z `d68._render()` (modul D6-8, přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)). Jménem ji žádají případy 3, 4 a 5.

<a id="symbol-807ba05a23f3a9e8"></a>
#### `bolusy_cs`

**ID:** `SYMBOL-807ba05a23f3a9e8` · **Umístění:** `164–167` · **Role:** pomocná definice

Fixture s rozsahem modulu. Vezme data [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-94004d1a4ddd5d49), v `basal_bolus` nastaví `correction_overshoot_count = 2` a vrátí CZ render přes [`_render_adv`](#symbol-98a2be04e49bb184) nad modulem `d74`. Jménem ji žádají případy 7, 8, 10, 11 a 29.

<a id="symbol-98a2be04e49bb184"></a>
#### `_render_adv`

**ID:** `SYMBOL-98a2be04e49bb184` · **Umístění:** `170–177` · **Role:** pomocná definice

Vstupy: testový modul, slovník `advanced` a jazyk. Dočasně nahradí `modul._adv` lambdou, která vrátí předaný slovník, zavolá `modul._render(locale)` a v bloku `finally` vrátí původní `_adv`. Vrátí HTML. Podle výskytu jména ve zdroji ho používají 2 ze 36 případů modulu (č. 12, 24); dále helpery [`bolusy_cs`](#symbol-807ba05a23f3a9e8), [`nositelna_cs`](#symbol-5d90bcf164aadf42).

<a id="symbol-900aae4cf090643d"></a>
#### `hypo_cs`

**ID:** `SYMBOL-900aae4cf090643d` · **Umístění:** `233–234` · **Role:** pomocná definice

Fixture s rozsahem modulu; vrátí CZ render [`_render`](alarm-cgm-priorita-report-a-dexcom.md#symbol-dc34d8aff7d93888). Jménem ji žádají případy 13, 14, 15 a 16.

<a id="symbol-d626220053ffb76a"></a>
#### `_adv_d76_plus`

**ID:** `SYMBOL-d626220053ffb76a` · **Umístění:** `272–281` · **Role:** pomocná definice

Bez vstupu. Vezme `d76._adv()` (modul D7-6, přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)), do `oura` doplní korelaci HRV × TIR (r 0,42, n 10), nastaví `hypo_level2 = 2` a `weekday_weekend` (5 pracovních dnů s TIR 80 %, 2 víkendové s TIR 60 %, rozdíl TIR −20). Vrátí slovník. Podle výskytu jména ve zdroji ho používá 1 ze 36 případů modulu (č. 24); dále helper [`nositelna_cs`](#symbol-5d90bcf164aadf42).

<a id="symbol-5d90bcf164aadf42"></a>
#### `nositelna_cs`

**ID:** `SYMBOL-5d90bcf164aadf42` · **Umístění:** `285–286` · **Role:** pomocná definice

Fixture s rozsahem modulu; vrátí CZ render [`_render_adv`](#symbol-98a2be04e49bb184) nad `d76` s daty [`_adv_d76_plus`](#symbol-d626220053ffb76a). Jménem ji žádají případy 18, 19, 20, 21, 22 a 23.

<a id="symbol-08402da80aec109e"></a>
#### `_vzorce`

**ID:** `SYMBOL-08402da80aec109e` · **Umístění:** `398–403` · **Role:** pomocná definice

Vstupy: slovník `advanced` a jazyk (`cs`). Nastaví `er._report_locale_var`, zavolá [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) a v `finally` jazyk vrátí. Vrátí seznam karet vzorců. Podle výskytu jména ve zdroji ho používá 5 ze 36 případů modulu (č. 31, 32, 33, 34, 35).

<a id="symbol-ac18b5f1ee770eeb"></a>
#### `_karta`

**ID:** `SYMBOL-ac18b5f1ee770eeb` · **Umístění:** `416–417` · **Role:** pomocná definice

Vstupy: seznam karet a začátek titulku. Vrátí první kartu, jejíž titulek tímto textem začíná (`next`; bez shody vyhodí `StopIteration`). Podle výskytu jména ve zdroji ho používají 4 ze 36 případů modulu (č. 31, 32, 33, 34).

<a id="symbol-e82bbb4cce7ebcc0"></a>
#### `_heatmapa_mimo`

**ID:** `SYMBOL-e82bbb4cce7ebcc0` · **Umístění:** `462–465` · **Role:** pomocná definice

Bez vstupu. Vrátí `{"grid": …}` se 168 buňkami (7 dní × 24 h): průměr 12,0 mmol/l v hodině 14, jinak 7,0, SD 1,0 a počet 10. Podle výskytu jména ve zdroji ho používá 1 ze 36 případů modulu (č. 36).

## Modul 2: `test_d8_6_prahy_zjisteni_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_6_prahy_zjisteni_2026_10_06.py`

Serverový modul D8-6 (6. 10. 2026, rozhodnutí majitele 4, T-28) hlídá prahy zjištění reportu: kde je zdroj, platí jeho číslo (noční hyperglykémie po pozdním jídle s průměrem noci nad 10,0 místo 9,0 mmol/l a citací L4-01), jinak zůstává práh beze změny se štítkem „pravidlo GlucoBite“ a bez slova „typicky“. Report s minimem dat skládá helper [`_render`](#symbol-28c1892132516789) nad [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) rendererem [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez databáze; karty vzorců vrací [`_vzorce`](#symbol-ee89eaa33cf9adfd). Případ 9 ověřuje citaci přes [`_cituje`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-e167e9c249591b18) z modulu D8-2 a případy 18 a 25 vykreslují [`_render`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-6cd459c489310073) z modulu D7-6 (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)). Konstanty `STITEK`, `BOLUS_TIMING`, `OZNACENE`, `VYNECHANE`, `SPIKE`, `VECERNI`, `JIDLA`, `ADV_VZORCE`, `VSE` a `NOVE_KLICE_REPORT` (16 klíčů) nemají vlastní identitu; `VECERNI` a `VSE` volají helpery [`_occ`](#symbol-f52bd8a2c0321bc4) a [`_ew`](#symbol-8e418c0327d2778f) už při importu modulu. Docstring uvádí, že každý test kromě pojistek „práh beze změny“ před opravou padal; je to tvrzení autora testu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se zde znovu nečetlo ([přijatá reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md)). Případy jsou synchronní, bez `pytestmark`. Anglické varianty volají [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z `tests.test_report_en_p3b_2026_09_28`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-d16e22a767fcd5dd"></a>
#### 1. Zjištění o načasování bolusu má štítek v souhrnu i v pravidle

**ID:** `SYMBOL-d16e22a767fcd5dd` · **Funkce:** `69–75` · **Původní název:** `test_bolus_timing_stitek_v_souhrnu_i_pravidle_2026_10_06`

**Příprava:** [`_render`](#symbol-28c1892132516789) s `BOLUS_TIMING` (průměr +12 min po jídle, 10 bolusů).

**Požadovaný assert contract:** HTML obsahuje `průměr +12 min po jídle. Načasování bolusu vůči jídlu probrat s lékařem.` a `Průměrný bolus podán +12 min po jídle. Načasování bolusu vůči jídlu probrat s lékařem.`, obě hned následované mezerou a štítkem `(práh zjištění &gt;&#160;+5 min &#8212; pravidlo GlucoBite)`.

**Meze:** Kde přesně jsou souhrn a pravidlo, test neurčuje; hledá dva řetězce v celém HTML. Vazba: bez CALC karty (případ kontroluje štítek a práh zobrazení zjištění v šabloně, ne výpočet hodnoty).

<a id="symbol-91a5c26ce38590ef"></a>
#### 2. Načasování +5 min zjištění nespustí

**ID:** `SYMBOL-91a5c26ce38590ef` · **Funkce:** `78–82` · **Původní název:** `test_bolus_timing_prah_beze_zmeny_2026_10_06`

**Příprava:** [`_render`](#symbol-28c1892132516789) s průměrem +5 min.

**Požadovaný assert contract:** HTML neobsahuje `Bolus timing:</strong> průměr` ani `Průměrný bolus podán`.

**Meze:** Docstring: pojistka, že práh „nad 5“ je beze změny; ověřeno jen pro hodnotu 5. Vazba: bez CALC karty (případ kontroluje štítek a práh zobrazení zjištění v šabloně, ne výpočet hodnoty).

<a id="symbol-e2ae600b69001e70"></a>
#### 3. Označené dny mají štítek a nezměněný práh

**ID:** `SYMBOL-e2ae600b69001e70` · **Funkce:** `85–90` · **Původní název:** `test_oznacene_dny_stitek_a_prah_beze_zmeny_2026_10_06`

**Příprava:** [`_render`](#symbol-28c1892132516789) s `OZNACENE` (4 dny, 1.–4. 9. 2026), pak s počtem 3.

**Požadovaný assert contract:** První HTML obsahuje `2026-09-04). (práh zjištění &gt;&#160;3 &#8212; pravidlo GlucoBite)`; při `red_flag_count = 3` HTML neobsahuje `Označené dny (interní ukazatel):</strong>`.

**Meze:** Hranice ověřena jen pro 3 a 4. Vazba: bez CALC karty (případ kontroluje štítek a práh zobrazení zjištění v šabloně, ne výpočet hodnoty).

<a id="symbol-4317b81090e2568a"></a>
#### 4. Vynechané bolusy mají štítek a nezměněný práh

**ID:** `SYMBOL-4317b81090e2568a` · **Funkce:** `93–98` · **Původní název:** `test_vynechane_bolusy_stitek_a_prah_beze_zmeny_2026_10_06`

**Příprava:** `VYNECHANE` (20 jídel, 4 vynechané, 20 %), pak 15 %.

**Požadovaný assert contract:** HTML obsahuje `Zkontrolujte návyk skenování pera pred/po jídle. (práh zjištění &gt;&#160;15 % &#8212; pravidlo GlucoBite)`; při 15,0 % neobsahuje `Vynechané bolusy:</strong>`.

**Meze:** Hranice ověřena jen pro 15 a 20 %. Vazba: bez CALC karty (případ kontroluje štítek a práh zobrazení zjištění v šabloně, ne výpočet hodnoty).

<a id="symbol-ec955229757c952f"></a>
#### 5. Postprandiální spike má štítek a nezměněný práh

**ID:** `SYMBOL-ec955229757c952f` · **Funkce:** `101–106` · **Původní název:** `test_spike_stitek_a_prah_beze_zmeny_2026_10_06`

**Příprava:** `SPIKE` (40 % jídel nad 10 mmol/l za 2 h), pak 30 %.

**Požadovaný assert contract:** HTML obsahuje `40% jídel s CGM > 10,0 za 2h. Načasování bolusu vůči jídlu probrat s lékařem. (práh zjištění &gt;&#160;30 % &#8212; pravidlo GlucoBite)`; při 30,0 % neobsahuje `Postprandiální spike:</strong>`.

**Meze:** Hranice ověřena jen pro 30 a 40 %. Vazba: [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md).

<a id="symbol-3c753ce7d6eb1545"></a>
#### 6. Práh načasování bolusu se bere z konstanty

**ID:** `SYMBOL-3c753ce7d6eb1545` · **Funkce:** `109–114` · **Původní název:** `test_prahy_z_konstant_2026_10_06`

**Příprava:** `monkeypatch` nastaví `rh.BOLUS_TIMING_PRAH_MIN_D86` na 15, pak na 10; data `BOLUS_TIMING`.

**Požadovaný assert contract:** Při 15 HTML neobsahuje `Průměrný bolus podán`; při 10 obsahuje `(práh zjištění &gt;&#160;+10 min` následované mezerou.

**Meze:** Výchozí hodnotu konstanty test nečte. Vazba: bez CALC karty (případ kontroluje štítek a práh zobrazení zjištění v šabloně, ne výpočet hodnoty).

<a id="symbol-354c0d5e24caa048"></a>
#### 7. Večerní bolus před hypem je bez šipky a se štítkem

**ID:** `SYMBOL-354c0d5e24caa048` · **Funkce:** `138–147` · **Zmrazený rozsah (historie):** `138–146` · **Původní název:** `test_vecerni_bolus_bez_sipky_se_stitkem_2026_10_06`

**Příprava:** `VECERNI`: 2 noční hypa po pozdním bolusu a vzorec se 3 výskyty z [`_occ`](#symbol-f52bd8a2c0321bc4) (20., 22. a 25. 9. 2026).

**Požadovaný assert contract:** HTML neobsahuje `&#8594;hypo`; obsahuje `09-20 bolus 2,0U 20:10, hypo 22:40 (150 min, okno: pozdní večer)`, `(150 min, okno: pozdní večer) (souvislost, ne příčina). Probrat s lékařem. (práh zjištění &#8805;&#160;2&times; &#8212; pravidlo GlucoBite)` a `Noční hypoglykemie 2&times; předcházelo podání bolusu 1-3h před spaním. Probrat s lékařem. (práh zjištění &#8805;&#160;2&times; &#8212; pravidlo GlucoBite)`.

**Meze:** Komentář R2-11 vysvětluje desetinnou čárku u dávky. Vazba: [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md).

<a id="symbol-ce3fc8b2015606a5"></a>
#### 8. Jedno noční hypo po večerním bolusu pravidlo nespustí

**ID:** `SYMBOL-ce3fc8b2015606a5` · **Funkce:** `150–153` · **Zmrazený rozsah (historie):** `149–152` · **Původní název:** `test_vecerni_bolus_prah_beze_zmeny_2026_10_06`

**Příprava:** Jen `night_stats` s `post_late_bolus_hypo = 1`.

**Požadovaný assert contract:** HTML neobsahuje `předcházelo podání bolusu 1-3h před spaním`.

**Meze:** Docstring: práh „nad 1“ beze změny; ověřeno jen pro 1. Vazba: [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md).

<a id="symbol-55ce76248f8809c1"></a>
#### 9. Box pozdního jídla má práh 10,0 s citací L4-01

**ID:** `SYMBOL-55ce76248f8809c1` · **Funkce:** `167–179` · **Zmrazený rozsah (historie):** `166–175` · **Původní název:** `test_pozdni_jidlo_prah_10_s_citaci_2026_10_06`

**Příprava:** [`_render`](#symbol-28c1892132516789) s [`_ew`](#symbol-8e418c0327d2778f) (nové pole 60 %). Box je úsek od `pozdní jídlo</b> (po 19:00). V <b>60%</b>` po nejbližší `</div>`.

**Požadovaný assert contract:** Box obsahuje `těchto nocí následovala noční hyperglykemie (průměr nocí nad 10,0 mmol/L<sup`, `nebo maximum nad 11,0 mmol/L). (práh zjištění` a `(práh zjištění &gt;&#160;50 % nocí; maximum a čas pozdního jídla &#8212; pravidlo GlucoBite)`; neobsahuje `Časování večeře probrat` ani `9,0`. Volání `_cituje(html, "(průměr nocí nad 10,0 mmol/L", "L4-01")` vrátí pravdu.

**Meze:** Co přesně `_cituje` ověřuje, popisuje modul D8-2 (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)). Komentář RUN8 B4 popisuje odstranění druhé podobné věty z boxu. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-c1069b7b0f975575"></a>
#### 10. Noc s průměrem 9,5 už box nespustí

**ID:** `SYMBOL-c1069b7b0f975575` · **Funkce:** `182–186` · **Zmrazený rozsah (historie):** `178–182` · **Původní název:** `test_pozdni_jidlo_9_5_uz_neni_hyper_2026_10_06`

**Příprava:** [`_ew`](#symbol-8e418c0327d2778f) s novým polem 40 % a starým 75 %.

**Požadovaný assert contract:** HTML neobsahuje `pozdní jídlo</b> (po 19:00)` ani `CGM &gt;9,0`.

**Meze:** Docstring popisuje model (staré pole by box spustilo, nové ne); test zadává rovnou procenta. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-365cdc78e4edf8c8"></a>
#### 11. Bez nového pole se box nekreslí

**ID:** `SYMBOL-365cdc78e4edf8c8` · **Funkce:** `189–192` · **Zmrazený rozsah (historie):** `185–188` · **Původní název:** `test_pozdni_jidlo_bez_noveho_pole_bez_boxu_2026_10_06`

**Příprava:** [`_ew`](#symbol-8e418c0327d2778f) bez nového pole, staré 75 %.

**Požadovaný assert contract:** HTML neobsahuje `pozdní jídlo</b> (po 19:00)`.

**Meze:** Docstring: cache před D8-6 má jen staré pole s prahem 9,0. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-489ac83d4a83d245"></a>
#### 12. Výpočet okna jídla plní nové pole podle 10,0 a staré beze změny

**ID:** `SYMBOL-489ac83d4a83d245` · **Funkce:** `208–213` · **Dekorátor:** ř. 202–207 · **Zmrazený rozsah (historie):** `204–209` · **Původní název:** `test_eating_window_nove_pole_10_stare_beze_zmeny_2026_10_06`

**Příprava:** Parametrizace `(noc, stary, novy)` – 4 instance: čtyři noční hodnoty 9,5; čtyři 10,5; tři 9,5 a jedna 11,5; čtyři 8,0. Jídlo 20. 9. 2026 v 18:30 UTC (komentář: 20:30 místně), noční hodnoty z [`_noc`](#symbol-5d3dc6be76616706); volá se [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6).

**Požadovaný assert contract:** `late_meal_night_hyper_pct` je postupně 100, 100, 100 a 0; `late_meal_night_hyper_pct_d86` je 0, 100, 100 a 0.

**Meze:** Jedno jídlo a jedna noc; komentáře řadí staré pole k prahu 9,0 a nové k 10,0 nebo maximu nad 11,0. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-7bc649345fb3c92b"></a>
#### 13. Konstanty pozdního jídla mají hodnoty 10,0 a 11,0

**ID:** `SYMBOL-7bc649345fb3c92b` · **Funkce:** `216–218` · **Zmrazený rozsah (historie):** `212–214` · **Původní název:** `test_konstanty_pozdniho_jidla_2026_10_06`

**Příprava:** Bez dat.

**Požadovaný assert contract:** `er.NOCNI_HYPER_PRUMER_D86`, `er.STD_TIR_HIGH` a `rh.STD_TIR_HIGH` se rovnají 10,0; `er.NOCNI_HYPER_MAX_D86` a `rh.POZDNI_JIDLO_MAX_D86` se rovnají 11,0.

**Meze:** Jen hodnoty konstant. Vazba: bez CALC karty (případ porovnává hodnoty konstant, ne výpočet).

<a id="symbol-6aece4a60730dce6"></a>
#### 14. Banner kvality jídelních dat má práh GlucoBite

**ID:** `SYMBOL-6aece4a60730dce6` · **Funkce:** `231–234` · **Dekorátor:** ř. 230 · **Zmrazený rozsah (historie):** `227–230` · **Původní název:** `test_kvalita_jidel_prah_glucobite_2026_10_06`

**Příprava:** Parametrizace `uroven` `critical`, `low` a `acceptable` (3 instance); `JIDLA` (Pizza a Jogurt) a `meal_quality` s `meal_quality_low = True`.

**Požadovaný assert contract:** HTML obsahuje `(práh GlucoBite: &gt;80% dní se záznamem).</div>` a neobsahuje `cíl: &gt;80% dní`.

**Meze:** Text banneru pro jednotlivé úrovně se nerozlišuje. Vazba: bez CALC karty (případ kontroluje štítek a práh zobrazení zjištění v šabloně, ne výpočet hodnoty).

<a id="symbol-dfd0bb67eacf43dc"></a>
#### 15. Starý laboratorní záznam má štítek 120 dní

**ID:** `SYMBOL-dfd0bb67eacf43dc` · **Funkce:** `239–250` · **Zmrazený rozsah (historie):** `235–246` · **Původní název:** `test_laborator_stary_zaznam_stitek_2026_10_06`

**Příprava:** `gmi_lab_hba1c` (HbA1c 7,4 % z 1. 3. 2026, GMI 7,0 %, `stale`) a `gmi_hba1c_delta` (nespolehlivé, 200 dní od laboratoře).

**Požadovaný assert contract:** HTML obsahuje `je pouze orientační. (&gt;&#160;120 dní &#8212; pravidlo GlucoBite)</div>` a `(200&nbsp;dn&#237;) &#8212; star&#253; z&#225;znam (&gt;&#160;120 dní &#8212; pravidlo GlucoBite); k diskusi s l&#233;ka&#345;em`; neobsahuje `(&gt;4&nbsp;m&#283;s&#237;ce)`.

**Meze:** Jedna kombinace dat. Vazba: [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-8f99885443a75736"></a>
#### 16. Práh stáří laboratoře je v exportu stejný jako v šabloně

**ID:** `SYMBOL-8f99885443a75736` · **Funkce:** `253–256` · **Zmrazený rozsah (historie):** `249–252` · **Původní název:** `test_laborator_prah_je_kopie_export_report_2026_10_06`

**Příprava:** Zdroj modulu `routers.export_report` přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj obsahuje `"stale": _days_lab_lb > N` a `"reliable": _days_since_lab_rd <= N`, kde N je hodnota `rh.LAB_STARY_DNI_D86` dosazená do textu.

**Meze:** Textová shoda zdroje, ne běh; hodnotu konstanty test nečte. Vazba: [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-e689dba02bd9b7fe"></a>
#### 17. Krátké okno jídla má štítek pravidla GlucoBite

**ID:** `SYMBOL-e689dba02bd9b7fe` · **Funkce:** `261–269` · **Zmrazený rozsah (historie):** `257–265` · **Původní název:** `test_stravovaci_okno_if_stitek_2026_10_06`

**Příprava:** Okno jídla 6,5 h (první jídlo 9,0 h, poslední 15,5 h, 7 dní, bez pozdních dnů).

**Požadovaný assert contract:** HTML obsahuje `Krátké stravovací okno (&lt;&#160;10 h &#8212; pravidlo GlucoBite) odpovídající vzorci přerušovaného půstu (IF).` a `krátké stravovací okno odpovídá IF vzorci (&lt;&#160;10 h &#8212; pravidlo GlucoBite).</div>`; neobsahuje `(&lt;10h)`.

**Meze:** Jedna kombinace dat. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-3fc31f6ce33addf0"></a>
#### 18. Legenda označených dnů má štítek a Body Battery bez procent

**ID:** `SYMBOL-3fc31f6ce33addf0` · **Funkce:** `274–283` · **Zmrazený rozsah (historie):** `270–279` · **Původní název:** `test_legenda_oznacenych_dni_stitek_2026_10_06`

**Příprava:** Render `d76._render()` z modulu D7-6 (import uvnitř případu; přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)).

**Požadovaný assert contract:** HTML obsahuje jednu ze dvou variant legendy: `(interní ukazatel: TIR &lt;50% nebo BB &lt;25 nebo výrazná hypo; pravidlo GlucoBite).<br>` nebo `(interní ukazatel: TIR &lt;50% nebo výrazná hypo; pravidlo GlucoBite).<br>`; neobsahuje `nebo výrazná hypo).<br>` ani `BB &lt;25%`.

**Meze:** Komentář R-1.7 vysvětluje Body Battery bez procent (škála 0–100). Vazba: bez CALC karty (případ kontroluje štítek a práh zobrazení zjištění v šabloně, ne výpočet hodnoty).

<a id="symbol-24e4bfaf9c71b5cf"></a>
#### 19. Zdroj šablony má obě varianty legendy se štítkem

**ID:** `SYMBOL-24e4bfaf9c71b5cf` · **Funkce:** `286–293` · **Zmrazený rozsah (historie):** `282–289` · **Původní název:** `test_legenda_oznacenych_dni_obe_varianty_ve_zdroji_2026_10_06`

**Příprava:** Zdroj [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) přes `inspect.getsource`.

**Požadovaný assert contract:** Řetězec `nebo výrazná hypo; {PRAVIDLO_GB_D8}).<br>` s mezerou před ním je ve zdroji právě 2×, řetězec `% nebo výrazná hypo; {PRAVIDLO_GB_D8}).<br>` právě 1×; zdroj neobsahuje `{OZNACENY_DEN_BB_D86}%` ani `TIR &lt;50%`.

**Meze:** Textová kontrola zdroje funkce, ne render. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, katalogu nebo jiného souboru, ne výpočet).

<a id="symbol-be590e0d51af39d2"></a>
#### 20. Karta ranního vzestupu má práh zjištění se štítkem

**ID:** `SYMBOL-be590e0d51af39d2` · **Funkce:** `318–322` · **Zmrazený rozsah (historie):** `314–318` · **Původní název:** `test_ranni_vzestup_stitek_2026_10_06`

**Příprava:** Karty z [`_vzorce`](#symbol-ee89eaa33cf9adfd) nad `ADV_VZORCE`, kartu podle začátku titulku vybere [`_karta`](#symbol-f339869da8e34f2c) (`Ranní vzestup`). `ADV_VZORCE` má ranní vzestup s mediánem 2,1 mmol/l z 5 dní, 5 hypo, z toho 3 noční, a bazál ve 21 h s rozptylem 1 h.

**Požadovaný assert contract:** Text karty končí `Ranní vzestup probrat s lékařem. Práh zjištění: medián vzestupu nad 1,5 mmol/L aspoň ze 3 dní (pravidlo GlucoBite).`

**Meze:** Kontroluje jen konec textu. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-23c8423d8b6c4ac8"></a>
#### 21. Karta nočních hypoglykémií má práh se štítkem a nezměněnou hranici

**ID:** `SYMBOL-23c8423d8b6c4ac8` · **Funkce:** `325–332` · **Zmrazený rozsah (historie):** `321–328` · **Původní název:** `test_nocni_hypo_stitek_a_prah_beze_zmeny_2026_10_06`

**Příprava:** Karty z [`_vzorce`](#symbol-ee89eaa33cf9adfd) nad `ADV_VZORCE`, kartu podle začátku titulku vybere [`_karta`](#symbol-f339869da8e34f2c) (`Hypoglykémie v noci`); pojistka se 3 hypo, z toho 1 noční.

**Požadovaný assert contract:** Text karty končí `Práh zjištění: aspoň 40 % hypoglykémií v noci, aspoň 2 noční a 3 celkem (pravidlo GlucoBite).`; při 3 hypo s 1 noční se karta s tímto titulkem nevytvoří.

**Meze:** Komentář: 1 ze 3 (33 %) se nespustí; jiné hraniční kombinace test nezkouší. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-454a13a33cdd46cd"></a>
#### 22. Karta bazálu vyká a je bez slova „typicky“

**ID:** `SYMBOL-454a13a33cdd46cd` · **Funkce:** `335–340` · **Zmrazený rozsah (historie):** `331–336` · **Původní název:** `test_bazal_bez_typicky_2026_10_06`

**Příprava:** Karty z [`_vzorce`](#symbol-ee89eaa33cf9adfd) nad `ADV_VZORCE`, kartu podle začátku titulku vybere [`_karta`](#symbol-f339869da8e34f2c) (`Bazál a noční`).

**Požadovaný assert contract:** Text obsahuje `inzulín aplikujete kolem 21:00, průměrně` a neobsahuje `aplikuješ` ani `typicky`.

**Meze:** Komentář R2-d: report vyká. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-b98fbd2ead5865ec"></a>
#### 23. Anglické prahy zjištění v kartách vzorců

**ID:** `SYMBOL-b98fbd2ead5865ec` · **Funkce:** `343–351` · **Zmrazený rozsah (historie):** `339–347` · **Původní název:** `test_vzorce_anglicky_2026_10_06`

**Příprava:** [`_vzorce`](#symbol-ee89eaa33cf9adfd) v jazyce `en`; titulky a texty karet spojené mezerou.

**Požadovaný assert contract:** Bez češtiny; obsahuje `Finding threshold: median rise above 1.5 mmol/L from at least 3 days (GlucoBite rule).` a `Finding threshold: at least 40% of hypoglycaemias overnight, at least 2 overnight and 3 in total (GlucoBite rule).`; neobsahuje `usually administered`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (přijatá stránka souhrnných vzorců CALC ID nemá; případ kontroluje text karty vzorce a podmínku jejího vzniku).

<a id="symbol-87870e000eb77286"></a>
#### 24. Anglický report se štítky prahů bez češtiny

**ID:** `SYMBOL-87870e000eb77286` · **Funkce:** `362–378` · **Zmrazený rozsah (historie):** `358–374` · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_06`

**Příprava:** [`_render`](#symbol-28c1892132516789) v jazyce `en` se souhrnem `VSE` (načasování bolusu, vynechané bolusy, večerní bolus, pozdní jídlo 60 %, jídla, kritická kvalita jídel a nespolehlivé HbA1c).

**Požadovaný assert contract:** Bez češtiny; obsahuje 9 vyjmenovaných anglických úseků, např. `(finding threshold &gt;&#160;+5 min &#8212; GlucoBite rule)`, `of these nights were followed by overnight hyperglycaemia (night mean above 10.0 mmol/L`, `(GlucoBite threshold: &gt;80% of days with records).` a `(context, not cause). Discuss with the clinician. (finding threshold`; neobsahuje `&#8594;hypo`, `CGM &gt;9.0`, `target: &gt;80%`, `&gt;4&nbsp;months`, `above 10,0 mmol/L` ani `above 11,0 mmol/L`.

**Meze:** Komentáře D8-9 a RUN8 B4 vysvětlují desetinnou tečku a jednu větu. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-74cd01e68fd8afbf"></a>
#### 25. Anglické krátké okno jídla a legenda označených dnů

**ID:** `SYMBOL-74cd01e68fd8afbf` · **Funkce:** `381–391` · **Zmrazený rozsah (historie):** `377–387` · **Původní název:** `test_anglicky_stravovaci_okno_a_legenda_2026_10_06`

**Příprava:** [`_render`](#symbol-28c1892132516789) s krátkým oknem v jazyce `en`; anglický `d76._render("en")` (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)).

**Požadovaný assert contract:** První HTML je bez češtiny a obsahuje `Short eating window (&lt;&#160;10 h &#8212; GlucoBite rule) consistent with an intermittent fasting (IF) pattern.`; druhé je bez češtiny a obsahuje `or marked hypo; GlucoBite rule).<br>`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-46776218fdee8e7a"></a>
#### 26. Nové klíče D8-6 jsou v obou katalozích a odpovídají konstantám šablony

**ID:** `SYMBOL-46776218fdee8e7a` · **Funkce:** `404–415` · **Zmrazený rozsah (historie):** `400–411` · **Původní název:** `test_nove_klice_cs_en_2026_10_06`

**Příprava:** Katalogy `cs` a `en` importované na úrovni modulu.

**Požadovaný assert contract:** Všech 16 klíčů `NOVE_KLICE_REPORT` je v `REPORT_TEXTS` obou katalogů; `report.d8.dawn_prah` a `report.d8.nocni_hypo_prah` jsou v `MESSAGES` obou; český text `report.d8.prah_zjisteni` se rovná `rh.PRAH_ZJISTENI_D86` a `report.d8.pravidlo_gb` se rovná `rh.PRAVIDLO_GB_D8`; pět starých klíčů (např. `report.b25.ew_if` a `report.d7.wl_popis_s_bb`) zůstává v českém `REPORT_TEXTS`.

**Meze:** Anglické texty se nekontrolují. Vazba: bez CALC karty (případ kontroluje klíče katalogu textů, ne glykemické hodnoty).

<a id="symbol-854efc287fd40300"></a>
#### 27. Služby zmrazeného měření a dávky nečtou nová pole D8-6

**ID:** `SYMBOL-854efc287fd40300` · **Funkce:** `427–431` · **Dekorátor:** ř. 420–426 · **Zmrazený rozsah (historie):** `423–427` · **Původní název:** `test_zmrazene_a_davka_necte_prahy_d86_2026_10_06`

**Příprava:** Parametrizace `soubor` přes 5 souborů služeb (`historie_rozpad.py`, `meal_protocol_service.py`, `meal_protocol_rebuild.py`, `bolus_calculator_service.py` a `iob_service.py`), tedy 5 instancí; čte se text souboru z repozitáře.

**Požadovaný assert contract:** Text žádného z nich neobsahuje `late_meal_night_hyper`, `eating_window`, `NOCNI_HYPER_`, `NOCNI_HYPO_MIN` ani `_D86`.

**Meze:** Textová pojistka nad pěti soubory; jiné moduly ani nepřímé použití nevidí. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, katalogu nebo jiného souboru, ne výpočet).

<a id="symbol-4860a0b214932931"></a>
#### 28. Mobilní kód nečte nová pole reportu

**ID:** `SYMBOL-4860a0b214932931` · **Funkce:** `434–440` · **Zmrazený rozsah (historie):** `430–436` · **Původní název:** `test_mobil_necte_pole_reportu_2026_10_06`

**Příprava:** Projde soubory `*.dart` pod `mobile/lib` (čtení textu, chyby kódování ignoruje).

**Požadovaný assert contract:** Žádný neobsahuje `late_meal_night_hyper` ani `night_bolus_hypo_pattern`; seznam nálezů je prázdný.

**Meze:** Bez mobilního stromu v checkoutu by seznam zůstal prázdný; test to nehlídá. Vazba: bez CALC karty (případ kontroluje text zdroje šablony, katalogu nebo jiného souboru, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d8-6-prahy-zjisteni-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_6_prahy_zjisteni_2026_10_06.py` · **Umístění:** `1–440` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje D8-6 a modelovou situaci (noc 9,5 dřív hyperglykémie, teď ne; 10,5 ano). Importuje `inspect`, `datetime`, `timedelta`, `timezone`, `Path`, `SimpleNamespace`, `pytest`, katalogy `cs` a `en`, `er`, `rh`, `_cituje` z modulu D8-2 a `_czech_hits`. Konstanty `UTC`, `_BACKEND`, `_REPO` (cesty odvozené od polohy testu), `STITEK` a datové slovníky zjištění nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; tři případy jsou parametrizované (4, 3 a 5 instancí).

<a id="symbol-28c1892132516789"></a>
#### `_render`

**ID:** `SYMBOL-28c1892132516789` · **Umístění:** `36–54` · **Role:** pomocná definice

Vstupy: slovník `extra` (spouštěč jednoho zjištění), jazyk (`cs`) a pojmenované `period_days` (14). Postaví `advanced` s cílem 3,9–10,0 a `tir_std_pct` 80, doplní `extra`, sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s CGM (TIR 80 %, TBR1 1 %, TAR1 19 %, 4 000 hodnot, průměr 7,0, SD 2,0, CV 30 %, senzor 95 %), prázdným inzulinem a kvalitou dat a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez snapshotů. Podle výskytu jména ve zdroji ho používá 16 z 28 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 14, 15, 17, 24, 25).

<a id="symbol-f52bd8a2c0321bc4"></a>
#### `_occ`

**ID:** `SYMBOL-f52bd8a2c0321bc4` · **Umístění:** `119–122` · **Role:** pomocná definice

Vstupy: den, čas bolusu a čas hypa. Vrátí výskyt večerního bolusu: dávka 2,0 U, nadir 3,3 mmol/l, 150 min od dávky, okno `pozdni_vecer`, bez přechodu přes půlnoc, limit párování 300 min. Podle výskytu jména ve zdroji ho žádný z 28 případů modulu nevolá přímo; používají ho deklarace modulu na ř. 130, 131, 132.

<a id="symbol-8e418c0327d2778f"></a>
#### `_ew`

**ID:** `SYMBOL-8e418c0327d2778f` · **Umístění:** `158–164` · **Zmrazený rozsah (historie):** `157–163` · **Role:** pomocná definice

Vstupy: nové pole `late_meal_night_hyper_pct_d86` (může být `None`) a pojmenované `stary` (75,0). Vrátí `{"eating_window": …}` se 7 dny dat, prvním jídlem v 8,0 h, posledním ve 20,5 h, oknem 12,5 h, 4 pozdními dny a starým polem; nové pole doplní, jen když není `None`. Podle výskytu jména ve zdroji ho používají 3 z 28 případů modulu (č. 9, 10, 11); dále deklarace modulu na ř. 356.

<a id="symbol-5d3dc6be76616706"></a>
#### `_noc`

**ID:** `SYMBOL-5d3dc6be76616706` · **Umístění:** `195–199` · **Zmrazený rozsah (historie):** `191–195` · **Role:** pomocná definice

Vstupy: den a seznam hodnot. Vrátí `SimpleNamespace` s časem a hodnotou po 30 minutách od 21:00 UTC téhož dne (komentář: 23:00 místního letního času). Podle výskytu jména ve zdroji ho používá 1 z 28 případů modulu (č. 12).

<a id="symbol-ee89eaa33cf9adfd"></a>
#### `_vzorce`

**ID:** `SYMBOL-ee89eaa33cf9adfd` · **Umístění:** `298–303` · **Zmrazený rozsah (historie):** `294–299` · **Role:** pomocná definice

Vstupy: slovník `advanced` a jazyk (`cs`). Nastaví `er._report_locale_var`, zavolá [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) a v `finally` jazyk vrátí. Vrátí seznam karet vzorců. Podle výskytu jména ve zdroji ho používají 4 z 28 případů modulu (č. 20, 21, 22, 23).

<a id="symbol-f339869da8e34f2c"></a>
#### `_karta`

**ID:** `SYMBOL-f339869da8e34f2c` · **Umístění:** `314–315` · **Zmrazený rozsah (historie):** `310–311` · **Role:** pomocná definice

Vstupy: seznam karet a začátek titulku. Vrátí první kartu, jejíž titulek tímto textem začíná (`next`). Podle výskytu jména ve zdroji ho používají 3 z 28 případů modulu (č. 20, 21, 22).

## Modul 3: `test_d8_7_karta_bazalu_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_7_karta_bazalu_2026_10_06.py`

Serverový modul D8-7 (6. 10. 2026, rozhodnutí majitele 3, varianta A) hlídá kartu podílu bazálu: větu „Bazální inzulin: X % celkové denní dávky (ADA 2026 uvadi 30–50 %)“ se štítkem prahů spuštění GlucoBite (pod 30 % a nad 60 %), box a poznámku M232 (pod 25 %) se štítkem téhož typu a nezměněné prahy a priority M185 a M196. Render, data a výřezy přebírá z [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8), [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-f77e90c96165bb5a), [`_bazal_veta`](davka-korekce-a-reportove-kontrakty.md#symbol-45672f47fedf5a9c) a [`_m232_karta_a_poznamka`](davka-korekce-a-reportove-kontrakty.md#symbol-e78825125494bad0) (`test_d6_6_inzulin_bazal_nalacno_2026_10_05.py`); text karty vyřízne helper [`_karta`](#symbol-e6325bb2017c4e98). Konstanty `STITEK_KARTA` (`(práh zjištění &lt;&#160;30 % / &gt;&#160;60 % &#8212; pravidlo GlucoBite)`), `STITEK_ZJISTENI` (jen `&lt;&#160;30 %`) a `STITEK_M232` (`&lt;&#160;25 %`) jsou očekávané štítky, každý s mezerou na začátku. Docstring uvádí, že každý test kromě pojistek před opravou padal; je to tvrzení autora testu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se zde znovu nečetlo ([přijatá reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md)). Případy jsou synchronní, bez `pytestmark`. Anglické varianty volají [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z `tests.test_report_en_p3b_2026_09_28`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-dcd2b4d6a47f2564"></a>
#### 1. Bazál 55 % kartu nevytvoří

**ID:** `SYMBOL-dcd2b4d6a47f2564` · **Funkce:** `38–41` · **Původní název:** `test_bazal_55_zadna_karta_2026_10_06`

**Příprava:** Render [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8) s daty [`_adv`](davka-korekce-a-reportove-kontrakty.md#symbol-f77e90c96165bb5a) a podílem bazálu 55 %.

**Požadovaný assert contract:** HTML neobsahuje `Noční profil:` ani `práh zjištění &lt;&#160;30 %`.

**Meze:** Docstring: modelová situace pacienta na perech. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-558cc972114cdfef"></a>
#### 2. Karta bazálu má štítek prahů GlucoBite

**ID:** `SYMBOL-558cc972114cdfef` · **Funkce:** `45–52` · **Dekorátor:** ř. 44 · **Původní název:** `test_karta_bazalu_se_stitkem_pravidlo_gb_2026_10_06`

**Příprava:** Parametrizace `basal` 25,0 a 65,0 (2 instance); kartu vyřízne [`_karta`](#symbol-e6325bb2017c4e98).

**Požadovaný assert contract:** Karta obsahuje `</sup>`, štítek `STITEK_KARTA` a `. Noční profil: nalačno 6,0 mmol/L, noční TIR 97%. Probrat s lékařem.` těsně za sebou; štítek je v HTML aspoň 2× (komentář: lékařský souhrn i plný report).

**Meze:** Citaci L1-18 z komentáře test nekontroluje, jen konec značky `</sup>`. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-18336d7f30a350b2"></a>
#### 3. Zjištění pod 30 % má štítek

**ID:** `SYMBOL-18336d7f30a350b2` · **Funkce:** `55–58` · **Původní název:** `test_zjisteni_pod_30_se_stitkem_2026_10_06`

**Příprava:** Podíl bazálu 25 %.

**Požadovaný assert contract:** HTML obsahuje `&#8505; <strong>Bazální inzulin:</strong> 25 % celkové denní dávky` a `</sup>` těsně následované štítkem `STITEK_ZJISTENI` a `. Probrat s lékařem.`.

**Meze:** Jedna hodnota. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-300876345ee0d48e"></a>
#### 4. Prahy spuštění karty 30 % a 60 % jsou beze změny

**ID:** `SYMBOL-300876345ee0d48e` · **Funkce:** `63–67` · **Dekorátor:** ř. 61–62 · **Původní název:** `test_prahy_spusteni_beze_zmeny_2026_10_06`

**Příprava:** Parametrizace `(basal, karta)` – 5 instancí: 30,0 ne, 29,9 ano, 60,0 ne, 60,1 ano a 50,0 ne.

**Požadovaný assert contract:** Přítomnost `Noční profil:` i štítku `STITEK_KARTA` v HTML je přesně hodnota `karta` (porovnání `is`).

**Meze:** Docstring: pojistka; meze se ověřují jen v těchto bodech. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-3c0f93472176b9ea"></a>
#### 5. Priority M185 a M196 jsou beze změny

**ID:** `SYMBOL-3c0f93472176b9ea` · **Funkce:** `76–78` · **Dekorátor:** ř. 70–75 · **Původní název:** `test_priority_m185_m196_beze_zmeny_2026_10_06`

**Příprava:** Parametrizace `(basal, night_tir, fasting, priorita)` – 4 instance: 65/97/6,0 střední, 65/70/6,0 vysoká, 25/97/6,0 střední a 25/90/6,0 vysoká (komentáře M196 a M185).

**Požadovaný assert contract:** HTML obsahuje `<b style="color:#37474F">{priorita}</b><br>` hned následované větou [`_bazal_veta`](davka-korekce-a-reportove-kontrakty.md#symbol-45672f47fedf5a9c) pro daný podíl.

**Meze:** Podmínky priorit se zde nečetly; test kontroluje jen výsledný text. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-8ec111e47a61489b"></a>
#### 6. Box a poznámka M232 mají štítek a poznámka je hned za kartou

**ID:** `SYMBOL-8ec111e47a61489b` · **Funkce:** `81–90` · **Původní název:** `test_m232_box_a_poznamka_se_stitkem_hned_za_kartou_2026_10_06`

**Příprava:** Bazál 20 %, nalačno 6,0, noční TIR 90 %; kartu a text za ní vrátí [`_m232_karta_a_poznamka`](davka-korekce-a-reportove-kontrakty.md#symbol-e78825125494bad0).

**Požadovaný assert contract:** Karta obsahuje `STITEK_KARTA`; poznámka (text za kartou do prvního `</div>` včetně) začíná `<div style="margin-top:-4px;` a obsahuje `Popis dat &#8212; probrat s lékařem.` se štítkem `STITEK_M232` a `</div>`; totéž je v boxu od `<b>Klinický kontext:</b>` po první `</div>`.

**Meze:** Jedna kombinace dat. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-78408342438fb896"></a>
#### 7. Bazál 25 % box M232 nespustí

**ID:** `SYMBOL-78408342438fb896` · **Funkce:** `93–97` · **Původní název:** `test_m232_prah_25_beze_zmeny_2026_10_06`

**Příprava:** Bazál 25 %, nalačno 6,0, noční TIR 90 %.

**Požadovaný assert contract:** HTML neobsahuje `<b>Klinický kontext:</b>` ani `STITEK_M232`, ale obsahuje `STITEK_KARTA`.

**Meze:** Hranice ověřena jen pro 25 %. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-d9a4cbb9791b64c9"></a>
#### 8. Horní práh karty se bere z konstanty

**ID:** `SYMBOL-d9a4cbb9791b64c9` · **Funkce:** `100–105` · **Původní název:** `test_prahy_z_konstant_2026_10_06`

**Příprava:** `monkeypatch` nastaví `rh.BAZAL_KARTA_NAD_PCT_D87` na 70.

**Požadovaný assert contract:** Při 65 % HTML neobsahuje `Noční profil:`; při 75 % obsahuje `(práh zjištění &lt;&#160;30 % / &gt;&#160;70 % &#8212; pravidlo GlucoBite)`.

**Meze:** Dolní práh a práh M232 se tu nemění. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-b03b0619220ab8c5"></a>
#### 9. Prahy nejsou v šabloně natvrdo a mají původní hodnoty

**ID:** `SYMBOL-b03b0619220ab8c5` · **Funkce:** `108–113` · **Původní název:** `test_prahy_nejsou_natvrdo_a_maji_puvodni_hodnoty_2026_10_06`

**Příprava:** Text souboru `rh.__file__`.

**Požadovaný assert contract:** Text neobsahuje `bb_basal_r < 30:`, `bb_basal_r > 60:` ani `bb_basal_r < 25 and`; trojice `rh.BAZAL_KARTA_POD_PCT_D87`, `rh.BAZAL_KARTA_NAD_PCT_D87` a `rh.BAZAL_M232_POD_PCT_D87` je (30, 60, 25).

**Meze:** Textová kontrola zdroje hledá jen tři dřívější výrazy. Vazba: bez CALC karty (přijatá CALC karta podílu bazálu není; případ kontroluje text a prahy zobrazení karty).

<a id="symbol-8ead7873222dbae9"></a>
#### 10. Anglická karta bazálu se štítkem bez češtiny

**ID:** `SYMBOL-8ead7873222dbae9` · **Funkce:** `117–124` · **Dekorátor:** ř. 116 · **Původní název:** `test_anglicky_bez_cestiny_se_stitkem_2026_10_06`

**Příprava:** Parametrizace `basal` 20,0 a 65,0 (2 instance), nalačno 6,0, noční TIR 90 %, jazyk `en`.

**Požadovaný assert contract:** Bez češtiny; obsahuje `(finding threshold &lt;&#160;30 % / &gt;&#160;60 % &#8212; GlucoBite rule)`, při 20 % navíc `(finding threshold &lt;&#160;25 % &#8212; GlucoBite rule)`; neobsahuje `pravidlo GlucoBite` ani `práh zjištění`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d8-7-karta-bazalu-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_7_karta_bazalu_2026_10_06.py` · **Umístění:** `1–124` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje D8-7 a modelovou situaci (bazál 55 % bez karty, 25 % a 65 % se štítkem). Importuje `Path`, `pytest`, `routers.report_html` jako `rh`, z `tests.test_d6_6_inzulin_bazal_nalacno_2026_10_05` `_adv`, `_bazal_veta`, `_m232_karta_a_poznamka` a `_render`, z `tests.test_report_en_p3b_2026_09_28` `_czech_hits`. Konstanty `STITEK_KARTA`, `STITEK_ZJISTENI` a `STITEK_M232` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; čtyři případy jsou parametrizované (2, 5, 4 a 2 instance).

<a id="symbol-e6325bb2017c4e98"></a>
#### `_karta`

**ID:** `SYMBOL-e6325bb2017c4e98` · **Umístění:** `31–35` · **Role:** pomocná definice

Vstupy: HTML a celé číslo podílu bazálu. Najde větu [`_bazal_veta`](davka-korekce-a-reportove-kontrakty.md#symbol-45672f47fedf5a9c) těsně následovanou `<sup`, od ní první `Probrat s lékařem.` a vrátí úsek včetně této věty. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 2).

## Modul 4: `test_d8_8_cile_kategorie_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_8_cile_kategorie_2026_10_06.py`

Serverový modul D8-8 (6. 10. 2026, rozhodnutí majitele 5–7) hlídá cíle a kategorie vrácené do reportu jen s citací zdroje: HbA1c pod 7 % pro mnoho dospělých (LX5-01) a od 65 let podle L4-21, kapilární PPG podle ADA jako přibližné srovnání (LX5-01), cíl krevního tlaku 130/80 při léčbě (LX5-02) bez kategorií a barev, BMI podle WHO jen pod 18,5, od 25 a od 30 (LX5-03) a větu AASM o 7 a více hodinách spánku (LX5-04), včetně čar v grafech. Report skládá helper [`_render`](#symbol-7dc09fc89f98146b) (výchozí dospělý s HbA1c 7,4 %, BMI 26, TK 135/85 a spánkem 6,2 h) z dílčích dat [`_blok`](#symbol-3b3578250be9b78e), [`_bp`](#symbol-298676cfbdcb8713) a [`_trend`](#symbol-da84d02ce850c2be); fixture [`html_40`](#symbol-31bcf533bb3b4356) sdílí výchozí render. Citaci ověřují [`_cit_klic`](#symbol-35fcce73124737de) a [`_cit_odkazuje`](#symbol-646578fe1edf9644) proti `services.report_zdroje.ZDROJE` ([citace reportu](../backend/citace-reportu.md)). Konstanta `_CIT` je regulární výraz číslované citační značky. Docstring uvádí, že každý test před opravou padal; je to tvrzení autora testu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se zde znovu nečetlo ([přijatá reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md)). Případy jsou synchronní, bez `pytestmark`. Anglické varianty volají [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z `tests.test_report_en_p3b_2026_09_28`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-4e9b0098a77f704e"></a>
#### 1. Cíl HbA1c pro dospělé má citaci LX5-01

**ID:** `SYMBOL-4e9b0098a77f704e` · **Funkce:** `122–128` · **Původní název:** `test_hba1c_7_4_dospely_veta_s_citaci_lx5_01_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356).

**Požadovaný assert contract:** HTML obsahuje `HbA1c: cíl &lt;&#160;7&#160;% pro mnoho dospělých (ADA)` a citace hned za ní vede na položku LX5-01 ([`_cit_odkazuje`](#symbol-646578fe1edf9644)); neobsahuje `zdraví senioři`, `cíl DM1: &lt;7,0` ani `ADA 2025`.

**Meze:** Klinickou vhodnost cíle test nehodnotí. Vazba: bez CALC karty (případ kontroluje citovaný cíl, kategorii nebo čáru grafu v reportu, ne výpočet).

<a id="symbol-b8541c622e631bc6"></a>
#### 2. Čára cíle HbA1c 7 % v grafu je neutrální

**ID:** `SYMBOL-b8541c622e631bc6` · **Funkce:** `131–137` · **Původní název:** `test_hba1c_graf_cara_7_neutralne_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356); úsek skriptu od `getElementById('hba1cTrendChart')` po `})();`.

**Požadovaný assert contract:** Úsek obsahuje `hba1cCilD88:{type:'line',yMin:7.0,yMax:7.0`, `content:'< 7 % (ADA)'` a `backgroundColor:'#607D8B'`; neobsahuje `#C62828` ani `Cíl <7%`.

**Meze:** Kontroluje text skriptu, ne vykreslený graf. Vazba: bez CALC karty (případ kontroluje citovaný cíl, kategorii nebo čáru grafu v reportu, ne výpočet).

<a id="symbol-a194fd87cc052dac"></a>
#### 3. Senior má cíl HbA1c podle L4-21 a čáru 7,5

**ID:** `SYMBOL-a194fd87cc052dac` · **Funkce:** `140–149` · **Původní název:** `test_hba1c_70_let_l4_21_misto_7_2026_10_06`

**Příprava:** [`_render`](#symbol-7dc09fc89f98146b) se skupinou `senior`.

**Požadovaný assert contract:** HTML obsahuje `HbA1c (65+): zdraví senioři &lt;&#160;7,0&#8211;7,5&#160;%, složitější zdravotní stav &lt;&#160;8,0&#160;% (ADA 2026)` s citací na L4-21 a neobsahuje `pro mnoho dospělých`; skript grafu HbA1c obsahuje `yMin:7.5,yMax:7.5` a `content:'< 7,5 % (ADA 2026, 65+)'`.

**Meze:** Věk se zadává skupinou, ne číslem. Vazba: bez CALC karty (případ kontroluje citovaný cíl, kategorii nebo čáru grafu v reportu, ne výpočet).

<a id="symbol-132881fbe6d832d5"></a>
#### 4. Kapilární cíl PPG podle ADA je jen přibližné srovnání

**ID:** `SYMBOL-132881fbe6d832d5` · **Funkce:** `154–161` · **Původní název:** `test_ppg_kapilarni_ada_jako_srovnani_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356).

**Požadovaný assert contract:** HTML obsahuje `ADA uvádí pro kapilární glykemii 1&#8211;2 h po začátku jídla &lt;&#160;10,0&#160;mmol/L; CGM hodnota je přibližně srovnání` s citací LX5-01 a `Jídel pod&#160;10,0&#160;za 2 h`; neobsahuje `Postprandiální cíl:` ani `Cíl ADA 2024`.

**Meze:** Kontroluje text, ne výpočet PPG. Vazba: [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md).

<a id="symbol-fb7a7c07fb17eac4"></a>
#### 5. Krevní tlak 135/85 má cíl při léčbě bez kategorie a červené

**ID:** `SYMBOL-fb7a7c07fb17eac4` · **Funkce:** `166–176` · **Původní název:** `test_tk_135_85_cil_pri_lecbe_bez_kategorie_a_cervene_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356); blok od `Krevní tlak (8 měření)` po `</table>`.

**Požadovaný assert contract:** HTML obsahuje `Cíl TK při léčbě hypertenze u diabetu: &lt;&#160;130/80&#160;mmHg, pokud ho lze bezpečně dosáhnout (ADA 2026)` s citací LX5-02; blok obsahuje `>135/85<` a neobsahuje `Hypertenze`, `Zvýšený`, `Normální`, `stage1`, `ACC/AHA`, `Klasifikace`, `#C62828` ani `#E65100`.

**Meze:** Barvy se hledají jen v bloku tabulky. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-798c248994396a66"></a>
#### 6. Čáry 130 a 80 v grafu tlaku jsou neutrální

**ID:** `SYMBOL-798c248994396a66` · **Funkce:** `179–187` · **Původní název:** `test_tk_graf_cary_130_80_neutralne_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356); skript grafu `bpTrendChart`.

**Požadovaný assert contract:** Skript obsahuje `tkSysD88:{type:'line',yMin:130,yMax:130`, `tkDiaD88:{type:'line',yMin:80,yMax:80`, `content:'130 cíl ADA při léčbě'` a `content:'80 cíl ADA při léčbě'`; úsek od `annotation:` neobsahuje `#C62828` ani `#1565C0`; skript neobsahuje `Cíl SYS 130` ani `Cíl DIA 80`.

**Meze:** Kontroluje text skriptu. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-88c9a878ab5e4813"></a>
#### 7. BMI 26 má v hlavičce i kartě nadváhu podle WHO s citací

**ID:** `SYMBOL-88c9a878ab5e4813` · **Funkce:** `192–199` · **Původní název:** `test_bmi_26_nadvaha_who_hlavicka_karta_s_citaci_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356); karta od `Poslední BMI` po `</div></div>`.

**Požadovaný assert contract:** Hlavička obsahuje `<span>BMI&nbsp;26,0&nbsp;&#8212; nadvaha (WHO)` následované citační značkou a `</span>` (regulární výraz) s citací na LX5-03; karta obsahuje `<div class="ms">nadvaha (WHO)` s citační značkou a pomlčkou `&#8212;` mezi mezerami za ní a prvních 40 znaků za `class="ms"` neobsahuje `color:`.

**Meze:** Barvu test hledá jen ve 40 znacích. Vazba: bez CALC karty (případ kontroluje citovaný cíl, kategorii nebo čáru grafu v reportu, ne výpočet).

<a id="symbol-41d24af21bc52b1f"></a>
#### 8. Čára BMI 25 v grafu je nadváha podle WHO

**ID:** `SYMBOL-41d24af21bc52b1f` · **Funkce:** `202–207` · **Původní název:** `test_bmi_graf_cara_25_nadvaha_who_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356); skript grafu `bmiTrendChart`.

**Požadovaný assert contract:** Skript obsahuje `bmiWhoD88:{type:'line',yMin:25,yMax:25` a `content:'25 nadváha (WHO)'` a neobsahuje `#E65100` ani `Nadváha 25`.

**Meze:** Kontroluje text skriptu. Vazba: bez CALC karty (případ kontroluje citovaný cíl, kategorii nebo čáru grafu v reportu, ne výpočet).

<a id="symbol-d0c85688b8d812b7"></a>
#### 9. BMI 22 je bez štítku kategorie

**ID:** `SYMBOL-d0c85688b8d812b7` · **Funkce:** `210–217` · **Původní název:** `test_bmi_22_bez_stitku_2026_10_06`

**Příprava:** [`_render`](#symbol-7dc09fc89f98146b) s BMI 22.

**Požadovaný assert contract:** HTML obsahuje `<span>BMI&nbsp;22,0</span>`; karta od `Poslední BMI` neobsahuje `(WHO)`; HTML před `getElementById('bmiTrendChart')` neobsahuje `podváha (WHO)`, `nadváha (WHO)</` ani `obezita (WHO)`.

**Meze:** Popisek čáry v grafu zůstává; kontrola se mu vyhýbá výřezem před grafem. Vazba: bez CALC karty (případ kontroluje citovaný cíl, kategorii nebo čáru grafu v reportu, ne výpočet).

<a id="symbol-98945cbb351c0311"></a>
#### 10. Hranice kategorií BMI podle WHO

**ID:** `SYMBOL-98945cbb351c0311` · **Funkce:** `224–225` · **Dekorátor:** ř. 220–223 · **Původní název:** `test_bmi_hranice_who_2026_10_06`

**Příprava:** Parametrizace `(bmi, stitek)` – 8 instancí: 18,4 podváha, 18,5 a 24,9 bez štítku, 25,0 a 29,9 nadváha, 30,0 obezita, `None` a `"x"` bez štítku.

**Požadovaný assert contract:** `rh._bmi_kategorie_d88(bmi)` ([`_bmi_kategorie_d88`](../backend/report-klinicke-popisky.md#symbol-6f2f28cbb293681d)) vrátí přesně očekávaný štítek: `podváha (WHO)`, `nadvaha (WHO)`, `obezita (WHO)` nebo prázdný řetězec.

**Meze:** Hranice ověřena v uvedených bodech. Vazba: bez CALC karty (případ kontroluje citovaný cíl, kategorii nebo čáru grafu v reportu, ne výpočet).

<a id="symbol-40693e71cc899bda"></a>
#### 11. Věta AASM o spánku má citaci LX5-04

**ID:** `SYMBOL-40693e71cc899bda` · **Funkce:** `230–238` · **Původní název:** `test_spanek_veta_aasm_7_a_vice_hodin_2026_10_06`

**Příprava:** Fixture [`html_40`](#symbol-31bcf533bb3b4356) (spánek 6,2 h za 10 nocí).

**Požadovaný assert contract:** HTML obsahuje `AASM doporučuje dospělým 7 a více hodin spánku` s citací LX5-04 a `Průměrná délka spánku: 6,2h za noc.</small>`; neobsahuje `Doporučeno: 7-9 hodin`, `ideál 7&#8211;9 h`, `ref. AASM`, `referenc&#237; AASM` ani `7 500 kroků`.

**Meze:** Kontroluje text, ne výpočet spánku. Vazba: [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md).

<a id="symbol-352b0af523403210"></a>
#### 12. Čísla cílů se berou z konstant

**ID:** `SYMBOL-352b0af523403210` · **Funkce:** `243–251` · **Původní název:** `test_cisla_z_konstant_2026_10_06`

**Příprava:** `monkeypatch` nastaví `rh.TK_CIL_LECBA_SYS_D88` na 131 a `rh.SPANEK_AASM_H_D88` na 8.

**Požadovaný assert contract:** [`tk_cil_veta_d88`](../backend/report-klinicke-popisky.md#symbol-95a1804a8b3929f4) obsahuje `&lt;&#160;131/80&#160;mmHg` a [`spanek_aasm_veta_d88`](../backend/report-klinicke-popisky.md#symbol-2db7043a3c87bffb) obsahuje `dospělým 8 a více hodin`; sedmice konstant HbA1c (dospělí, senioři, složitější stav), PPG a BMI (podváha, nadváha, obezita) má hodnoty 7, (7,0; 7,5), 8,0, 10,0, 18,5, 25,0 a 30,0.

**Meze:** Jen hodnoty konstant a dvě věty. Vazba: bez CALC karty (případ porovnává hodnoty konstant, ne výpočet).

<a id="symbol-6f236fb299758ea2"></a>
#### 13. Klíče cílů, BMI a spánku jsou v obou katalozích a přeložené

**ID:** `SYMBOL-6f236fb299758ea2` · **Funkce:** `254–261` · **Původní název:** `test_klice_katalogu_cs_en_2026_10_06`

**Příprava:** Import `locales.cs` a `en` uvnitř případu.

**Požadovaný assert contract:** Českých klíčů `REPORT_TEXTS` začínajících `report.d8.cil_`, `report.d8.bmi_` nebo `report.d8.spanek_` je přesně 15; každý je i v anglickém katalogu a jeho anglický text se liší od českého.

**Meze:** Kvalitu překladu test nehodnotí. Vazba: bez CALC karty (případ kontroluje klíče katalogu textů, ne glykemické hodnoty).

<a id="symbol-3d7dd71ab58e4b9d"></a>
#### 14. Anglický report s cíli a kategoriemi bez češtiny

**ID:** `SYMBOL-3d7dd71ab58e4b9d` · **Funkce:** `265–286` · **Dekorátor:** ř. 264 · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_06`

**Příprava:** Parametrizace `age_group` `dospeli` a `senior` (2 instance), jazyk `en`.

**Požadovaný assert contract:** Bez češtiny; obsahuje 8 anglických úseků (např. `BP goal when treating hypertension in diabetes: &lt;&#160;130/80`, `content:'25 overweight (WHO)'` a `The AASM recommends adults get 7 or more hours of sleep<sup`); u seniorů `HbA1c (65+): healthy older adults &lt;&#160;`, `&#160;%, more complex health status &lt;&#160;8.0&#160;% (ADA 2026)` a `healthy older adults &lt;&#160;7.0&#8211;7.5&#160;%` bez `8,0&#160;%` a `7,0&#8211;7,5`; u dospělých `HbA1c: goal &lt;&#160;7&#160;% for many adults (ADA)<sup`; v obou chybí 7 českých úseků (např. `pro mnoho dospělých` a `kapilarni`).

**Meze:** Komentář D8-9 vysvětluje desetinnou tečku. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d8-8-cile-kategorie-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_8_cile_kategorie_2026_10_06.py` · **Umístění:** `1–286` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje D8-8, zdroje LX5-01 až LX5-04 a L4-21 a modelové situace (HbA1c 7,4 % u 40letého, 70 let, TK 135/85, BMI 26 a 22, spánek 6,2 h). Importuje `html` jako `_html`, `re`, `datetime`, `timezone`, `pytest`, `er`, `rh`, `services.glucose_stats` jako `gs`, `ZDROJE` a `_czech_hits`. Konstanty `UTC` a `_CIT` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; dva případy jsou parametrizované (8 a 2 instance). Modul 5 tohoto balíku importuje jeho `_render`.

<a id="symbol-3b3578250be9b78e"></a>
#### `_blok`

**ID:** `SYMBOL-3b3578250be9b78e` · **Umístění:** `42–45` · **Role:** pomocná definice

Bez vstupu. Vrátí statistiku bloku dne: TIR 80 %, TBR1 0,5 %, TBR2 0, TAR1 19,5 %, průměr 7,0, 500 hodnot a minimum 3,5. Podle výskytu jména ve zdroji ho žádný ze 14 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-7dc09fc89f98146b).

<a id="symbol-298676cfbdcb8713"></a>
#### `_bp`

**ID:** `SYMBOL-298676cfbdcb8713` · **Umístění:** `48–54` · **Role:** pomocná definice

Vstupy: systolický a diastolický tlak. Vrátí přehled krevního tlaku s 8 měřeními (1.–8. 9. 2026 v 8:00, puls 70, klasifikace `stage1`), průměry, maximem a minimem a trendem `stable`. Podle výskytu jména ve zdroji ho žádný ze 14 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-7dc09fc89f98146b).

<a id="symbol-da84d02ce850c2be"></a>
#### `_trend`

**ID:** `SYMBOL-da84d02ce850c2be` · **Umístění:** `57–61` · **Role:** pomocná definice

Vstup: seznam hodnot. Vrátí trend s počtem, poslední hodnotou, trendem `stable` a měřeními po dnech od 1. 9. 2026. Podle výskytu jména ve zdroji ho žádný ze 14 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-7dc09fc89f98146b).

<a id="symbol-7dc09fc89f98146b"></a>
#### `_render`

**ID:** `SYMBOL-7dc09fc89f98146b` · **Umístění:** `64–98` · **Role:** pomocná definice

Pojmenované vstupy: `hba1c` (7,4), `age_group` (`dospeli`), `bmi` (26,0), `bp` (135, 85) a `locale` (`cs`). Váhu dopočítá z BMI a výšky 180 cm. Postaví `advanced` s profilem, bloky dne z [`_blok`](#symbol-3b3578250be9b78e), spánkem 6,2 h za 10 nocí, PPG (peak 9,6, 40 % jídel nad 10), tlakem z [`_bp`](#symbol-298676cfbdcb8713) a trendy HbA1c (o 0,2 vyšší, pak zadaná hodnota), váhy a BMI z [`_trend`](#symbol-da84d02ce850c2be); CGM má TIR 80 %, GMI 6,8 % a GRI 25 se zónou z `gs.gri_zone`. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 3 ze 14 případů modulu (č. 3, 9, 14); dále helper [`html_40`](#symbol-31bcf533bb3b4356).

<a id="symbol-35fcce73124737de"></a>
#### `_cit_klic`

**ID:** `SYMBOL-35fcce73124737de` · **Umístění:** `101–105` · **Role:** pomocná definice

Vstupy: HTML a text. Regulárním výrazem najde citační značku hned za textem (jinak `assert` selže) a vrátí její číslo. Podle výskytu jména ve zdroji ho žádný ze 14 případů modulu nevolá přímo; používá ho helper [`_cit_odkazuje`](#symbol-646578fe1edf9644).

<a id="symbol-646578fe1edf9644"></a>
#### `_cit_odkazuje`

**ID:** `SYMBOL-646578fe1edf9644` · **Umístění:** `108–112` · **Role:** pomocná definice

Vstupy: HTML, text a klíč zdroje. Číslo citace z [`_cit_klic`](#symbol-35fcce73124737de) spojí s HTML escapovaným textem `ZDROJE[klic]` do položky `<b>[n]</b> …` a `assert` ověří, že je v HTML. Nic nevrací. Podle výskytu jména ve zdroji ho používá 6 ze 14 případů modulu (č. 1, 3, 4, 5, 7, 11).

<a id="symbol-31bcf533bb3b4356"></a>
#### `html_40`

**ID:** `SYMBOL-31bcf533bb3b4356` · **Umístění:** `116–117` · **Role:** pomocná definice

Fixture s rozsahem modulu; vrátí výchozí render [`_render`](#symbol-7dc09fc89f98146b) (podle docstringu modulu 40letý dospělý). Jménem ji žádají případy 1, 2, 4, 5, 6, 7, 8 a 11.

## Modul 5: `test_d8_9_en_tecka_cache_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_9_en_tecka_cache_2026_10_06.py`

Serverový modul D8-9 (6. 10. 2026, T-30, T-33, T-35) hlídá desetinnou tečku v anglickém reportu u čísel, která šablona skládá mimo český katalog (pomocné funkce jako [`_cislo_cz_d73`](../backend/jazyk-reportu.md#symbol-23cd16add1dc5e0e) řízené proměnnou kontextu `_DESETINNA_CARKA_D89`), a verzi a klíč cache reportu. Rendery přebírá z modulu 4 (`d88._render`) a modulu 2 (`d86._render`, `d86._ew`) tohoto balíku, z [`_render`](davka-korekce-a-reportove-kontrakty.md#symbol-a70daa97aee473c8) (`d66`), [`_render`](alarm-cgm-priorita-report-a-dexcom.md#symbol-a12369283c413ddc) (`d75`), [`_render`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-4f4db820cc550abd) (`p3b`), [`_render`](report-b25-textove-kontrakty.md#symbol-92993a61743737e2) (`b25_render`) a [`_render`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-6cd459c489310073) z modulu D7-6 (`d76`). Viditelný text bez skriptů, stylů, značek a seznamů citací vrací helper [`_viditelny_text`](#symbol-77816737e503bfab), čárky v něm hledá [`_carky`](#symbol-7e60c29e3e864631) regulárním výrazem `_CARKA` (číslice, čárka, číslice, pokud nejde o oddělovač tisíců). Docstring modulu popisuje přechod cache z `gb024-v22` na `gb024-v23`; případ 13 dnes požaduje `gb024-v26`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se zde znovu nečetlo ([přijatá reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md)). Případy jsou synchronní, bez `pytestmark`.

### Dohledatelné test cases

<a id="symbol-1d031b262e80e027"></a>
#### 1. Anglický cíl HbA1c seniorů má desetinnou tečku

**ID:** `SYMBOL-1d031b262e80e027` · **Funkce:** `57–61` · **Původní název:** `test_en_hba1c_seniori_desetinna_tecka_2026_10_06`

**Příprava:** Render `d88._render(age_group="senior", locale="en")` z modulu 4.

**Požadovaný assert contract:** HTML obsahuje `healthy older adults &lt;&#160;7.0&#8211;7.5&#160;%` a `more complex health status &lt;&#160;8.0&#160;% (ADA 2026)` a neobsahuje `7,0&#8211;7,5` ani `8,0&#160;%`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-8ea23a64739a26eb"></a>
#### 2. Anglický popisek čáry HbA1c má desetinnou tečku

**ID:** `SYMBOL-8ea23a64739a26eb` · **Funkce:** `64–69` · **Původní název:** `test_en_cara_grafu_hba1c_7_5_2026_10_06`

**Příprava:** Stejný render; úsek skriptu od `getElementById('hba1cTrendChart')` po `})();`.

**Požadovaný assert contract:** Úsek obsahuje `content:'< 7.5 % (ADA 2026, 65+)'` a neobsahuje `< 7,5 %`.

**Meze:** Kontroluje text skriptu. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-f177d0b2f9ceaf21"></a>
#### 3. Anglický kapilární cíl PPG má desetinnou tečku

**ID:** `SYMBOL-f177d0b2f9ceaf21` · **Funkce:** `72–75` · **Původní název:** `test_en_ppg_10_0_2026_10_06`

**Příprava:** Render `d88._render(locale="en")`.

**Požadovaný assert contract:** HTML obsahuje `1&#8211;2 h after the start of a meal &lt;&#160;10.0&#160;mmol/L` a neobsahuje `10,0&#160;mmol/L`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-95514a6aa663994f"></a>
#### 4. Český report má dál desetinnou čárku

**ID:** `SYMBOL-95514a6aa663994f` · **Funkce:** `78–84` · **Původní název:** `test_cz_cile_beze_zmeny_s_carkou_2026_10_06`

**Příprava:** Český render seniora a výchozí český render z modulu 4.

**Požadovaný assert contract:** Render seniora obsahuje `zdraví senioři &lt;&#160;7,0&#8211;7,5&#160;%` a `content:'< 7,5 % (ADA 2026, 65+)'`; výchozí render obsahuje `ADA uvádí pro kapilární glykemii 1&#8211;2 h po začátku jídla &lt;&#160;10,0&#160;mmol/L`.

**Meze:** Docstring: pojistka, která podle autora prochází i před opravou. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-0a67ea9c1b88dfd0"></a>
#### 5. Anglická legenda heatmap má desetinné tečky

**ID:** `SYMBOL-0a67ea9c1b88dfd0` · **Funkce:** `89–95` · **Původní název:** `test_en_legenda_heatmap_prumer_a_sd_2026_10_06`

**Příprava:** Render `d75._render(locale="en")`, viditelný text z [`_viditelny_text`](#symbol-77816737e503bfab).

**Požadovaný assert contract:** Text obsahuje `3.9–10.0`, `10.0–13.9`, `>13.9`, `SD <0.5`, `SD 0.5–1.0`, `SD 1.5–2.0` a `SD ≥2.0`; neobsahuje `3,9–10,0`, `SD 0,5–1,0` ani `SD <0,5`.

**Meze:** Jen vyjmenované úseky legendy. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-30a7c21beee2e8c0"></a>
#### 6. Anglická rozmezí ADA pro TDD a nalačno mají desetinné tečky

**ID:** `SYMBOL-30a7c21beee2e8c0` · **Funkce:** `100–105` · **Původní název:** `test_en_rozmezi_ada_tdd_a_nalacno_2026_10_06`

**Příprava:** Render `d66._render(locale="en")`, viditelný text z [`_viditelny_text`](#symbol-77816737e503bfab).

**Požadovaný assert contract:** Text obsahuje `0.4–1.0 U/kg/day` a `4.4–7.2 mmol/L` a neobsahuje `0,4–1,0` ani `4,4–7,2`.

**Meze:** Jen dvě rozmezí. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-3ed05855a2c3c422"></a>
#### 7. TAR v lékařském souhrnu má čárku česky a tečku anglicky

**ID:** `SYMBOL-3ed05855a2c3c422` · **Funkce:** `110–117` · **Původní název:** `test_tar_souhrn_cz_carka_en_tecka_2026_10_06`

**Příprava:** Český a anglický `d76._render` (přijatá reference [W2-06](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md)).

**Požadovaný assert contract:** Česky obsahuje `TAR1 (&gt;10,0 mmol/L): cíl &lt;25%` a `TAR2 (&gt;13,9 mmol/L): cíl &lt;5%` a neobsahuje `TAR2 (&gt;13.9 mmol/L)` ani `TAR1 (&gt;10.0 mmol/L)`; anglicky obsahuje `TAR2 (&gt;13.9 mmol/L): target &lt;5%` a `TAR1 (&gt;10.0 mmol/L)`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-abfd69585c2fef83"></a>
#### 8. Věta po snídani má čárku česky a tečku anglicky

**ID:** `SYMBOL-abfd69585c2fef83` · **Funkce:** `120–123` · **Původní název:** `test_po_snidani_nad_10_cz_carka_en_tecka_2026_10_06`

**Příprava:** Render [`_render`](report-b25-textove-kontrakty.md#symbol-92993a61743737e2) (`b25_render`) v jazycích `cs` a `en`.

**Požadovaný assert contract:** Česky obsahuje `mmol/L (nad 10,0<sup`; anglicky obsahuje `(above 10.0<sup` a viditelný text z [`_viditelny_text`](#symbol-77816737e503bfab) neobsahuje `10,0`.

**Meze:** Jen vyjmenované řetězce. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-82c1dd21c7bcb870"></a>
#### 9. Anglický box pozdního jídla má desetinné tečky

**ID:** `SYMBOL-82c1dd21c7bcb870` · **Funkce:** `128–132` · **Původní název:** `test_en_box_pozdniho_jidla_tecka_2026_10_06`

**Příprava:** Render `d86._render(d86._ew(60.0), "en")` z modulu 2; viditelný text z [`_viditelny_text`](#symbol-77816737e503bfab).

**Požadovaný assert contract:** Text obsahuje `10.0 mmol/L` a `11.0 mmol/L` a neobsahuje `10,0 mmol/L` ani `11,0 mmol/L`.

**Meze:** Jen dvě čísla. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-7117a7860efe4f1d"></a>
#### 10. Viditelný text anglických renderů je bez desetinné čárky

**ID:** `SYMBOL-7117a7860efe4f1d` · **Funkce:** `148–149` · **Dekorátor:** ř. 137–147 · **Původní název:** `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`

**Příprava:** Parametrizace `render` přes 9 lambd s ID `d88_senior`, `d88`, `d75`, `d75_cil12`, `d76`, `d66`, `p3b`, `b25` a `d86` (9 instancí); lambdy jsou vnořené callbacky v tabulce níže.

**Požadovaný assert contract:** [`_carky`](#symbol-7e60c29e3e864631) nad HTML z lambdy vrátí prázdný seznam.

**Meze:** Hledá jen vzor `_CARKA` ve viditelném textu; čísla ve skriptech grafů a v atributech nevidí. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-f1e6c1c5aee379bc"></a>
#### 11. Oddělovač podle jazyka se po renderu vrátí

**ID:** `SYMBOL-f1e6c1c5aee379bc` · **Funkce:** `154–167` · **Původní název:** `test_helper_podle_jazyka_a_navrat_po_renderu_2026_10_06`

**Příprava:** Volání pomocných funkcí šablony před a po anglickém renderu `d88._render(locale="en")`; pak ruční nastavení `rh._DESETINNA_CARKA_D89` na `False` s návratem v `finally`.

**Požadovaný assert contract:** [`_cislo_cz_d73`](../backend/jazyk-reportu.md#symbol-23cd16add1dc5e0e) vrátí pro 3,9 `3,9` před i po anglickém renderu; `rh._cislo_cz(2.5)` je `2,5` a `rh._rozmezi_cz_d66(0.4, 1.0)` je `0,4&#8211;1,0`. S hodnotou `False` vrací `13.9`, `0.4&#8211;1.0` a druhý prvek výsledku [`hba1c_cara_d88`](../backend/report-klinicke-popisky.md#symbol-90a18485d09c02c7) s argumentem `True` je `< 7.5 % (ADA 2026, 65+)`.

**Meze:** Souběžné rendery test nezkouší. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-5467fe1bf8e6f37e"></a>
#### 12. Oddělovač se vrátí i po chybě renderu

**ID:** `SYMBOL-5467fe1bf8e6f37e` · **Funkce:** `170–173` · **Původní název:** `test_navrat_i_po_chybe_renderu_2026_10_06`

**Příprava:** Render `rh._build_html(None, [], locale="en")`.

**Požadovaný assert contract:** Render vyhodí výjimku (`pytest.raises(Exception)`) a potom `rh._cislo_cz_d73(10.0)` vrátí `10,0`.

**Meze:** Typ výjimky se nekontroluje. Vazba: bez CALC karty (případ kontroluje jazyk, desetinný oddělovač a vybrané anglické texty, ne výpočet).

<a id="symbol-172f10596acadc0e"></a>
#### 13. Verze schématu cache reportu

**ID:** `SYMBOL-172f10596acadc0e` · **Funkce:** `178–181` · **Původní název:** `test_cache_verze_v23_2026_10_06`

**Příprava:** Bez dat.

**Požadovaný assert contract:** `rh._REPORT_CACHE_SCHEMA_VERSION` je přesně `gb024-v26`.

**Meze:** Název případu a docstring modulu (ř. 11) mluví o verzi v23 po přechodu z v22 a komentář na ř. 179–180 o přechodu v23 na v24; kód na ř. 181 požaduje `gb024-v26` (komentář na témže řádku: diakritika 20. 11. 2026, v25 na v26). Platí kód. Vazba: bez CALC karty (případ kontroluje verzi a klíč cache reportu, ne výpočet).

<a id="symbol-157b77c183d5955c"></a>
#### 14. Změna verze cache mění klíč

**ID:** `SYMBOL-157b77c183d5955c` · **Funkce:** `184–192` · **Původní název:** `test_cache_klic_se_zmenil_2026_10_06`

**Příprava:** `monkeypatch`; argumenty klíče `(7, 14, "en", "rev-1", "2026-10-06")`.

**Požadovaný assert contract:** [`_report_cache_key`](../backend/report-cache.md#symbol-60ee24e11ed2b781) s aktuální verzí a s verzí `gb024-v22` dá různé klíče a oba začínají `u7-`.

**Meze:** Docstring: artefakt bez pole `late_meal_night_hyper_pct_d86` se tím nenačte; test kontroluje jen rozdíl klíčů. Vazba: bez CALC karty (případ kontroluje verzi a klíč cache reportu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d8-9-en-tecka-cache-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_9_en_tecka_cache_2026_10_06.py` · **Umístění:** `1–192` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje D8-9 (desetinná tečka v angličtině a cache `gb024-v22` na `gb024-v23`) a modelové situace. Importuje `html` jako `_html`, `re`, `pytest`, `routers.report_html` jako `rh` a testové moduly `d66`, `d75`, `d76`, `d86` (modul 2), `d88` (modul 4), `p3b` a `_render` z `b25` jako `b25_render`. Konstanta `_CARKA` nemá vlastní identitu. Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný (9 instancí přes lambdy).

<a id="symbol-77816737e503bfab"></a>
#### `_viditelny_text`

**ID:** `SYMBOL-77816737e503bfab` · **Umístění:** `42–47` · **Role:** pomocná definice

Vstup: HTML. Odstraní bloky `script` a `style` a značky, převede HTML entity na znaky a seznamy citací typu `[1,4]` nahradí `[]`. Vrátí text. Podle výskytu jména ve zdroji ho používají 4 ze 14 případů modulu (č. 5, 6, 8, 9); dále helper [`_carky`](#symbol-7e60c29e3e864631).

<a id="symbol-7e60c29e3e864631"></a>
#### `_carky`

**ID:** `SYMBOL-7e60c29e3e864631` · **Umístění:** `50–52` · **Role:** pomocná definice

Vstup: HTML. Z textu [`_viditelny_text`](#symbol-77816737e503bfab) vrátí výřezy (30 znaků před shodou a 15 za ní) kolem shod `_CARKA`. Podle výskytu jména ve zdroji ho používá 1 ze 14 případů modulu (č. 10).

## Modul 6: `test_data_sources_2026_09_09.py`

**Zdroj:** `backend/tests/test_data_sources_2026_09_09.py`

Serverový modul (9. 9. 2026) je kontrakt mezi díly vlny „tři stavy wearables“: modelem a migrací 0081 tabulky `user_data_sources` ([`UserDataSource`](../backend/modely.md#symbol-8f8d62b3c3e4e210)), pravidly v [registr wearables](../backend/registr-wearables.md) a endpointem `/api/v1/data-sources` ([stavy zdrojů v API](../backend/stavy-zdroju-api.md)). Hlídá záměr uživatele u zdroje (`use`, `dont_use`, `pause`) vedle faktu „je připojeno“: bez řádku záměru se má vše chovat jako před vlnou (`watch` pravdivé), stav `state` určuje strom [`derive_state`](../backend/stavy-zdroju-api.md#symbol-79d4cde3575a637e), rada je jen u `stale` a `never_arrived`, čtení záměrů je odolné vůči spadlému dotazu; dále GDPR registr, skutečný endpoint, tři čtenáře `watch` (W-1), čas posledních dat `last_data_at` (W-4) a rozpor `receiving_anyway` (G1). Skupiny 1–5, 7a, 8a a 8b běží bez databáze nad falešnými session ([`_QueueDb`](#symbol-7badddf63f0390ab), [`_BoomDb`](#symbol-e0fe08462c4536cf), [`_NoNestedBoomDb`](#symbol-794eb7039aed0160) a [`_MustNotTouchDb`](#symbol-d4cc4793b2fed9d7) s výsledky [`_Result`](#symbol-42c90a5918008d87)) nebo nad podstrčenými vstupy routeru ([`_stub_build`](#symbol-8b7848d1c71bd085)); 23 případů se značkou `pytest.mark.db` jde přes HTTP klienta a testovací Postgres. Na úrovni modulu nastaví `os.environ.setdefault` syntetické hodnoty `DATABASE_URL` a `JWT_SECRET_KEY` (neopisují se), aby šly skupiny bez DB spustit i s `--noconftest`. Konstanty `ALLOWED_STATES` (8 stavů), `_NOW` (9. 9. 2026 12:00 UTC), `URL`, `FRESHNESS_URL`, `_SUMMARY_NOTHING`, `_GARMIN_FR`, `_GARMIN_STALE_AFTER` a heslo druhého uživatele `_PW_B` (neopisuje se) nemají vlastní identitu; část importů je uprostřed souboru (ř. 1068–1072 a 1478). Docstring uvádí, že modul nesahá na IOB, bolus, COB ani alarmy glykémie. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference); conftest se v tomto balíku znovu nečetl a popis přípravy vychází z volání v testu, docstringů a té reference. Asynchronní případy mají `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-540251da63ed3c7f"></a>
#### 1. Bez záznamu záměru se zdroj hlídá jako dřív

**ID:** `SYMBOL-540251da63ed3c7f` · **Funkce:** `162–174` · **Původní název:** `test_bez_zaznamu_se_chova_jako_dnes`

**Příprava:** Bez DB.

**Požadovaný assert contract:** [`watch_from_intent`](../backend/registr-wearables.md#symbol-9697227ac08acb69) pro `None` vrátí `True`; [`SourceOwnership`](../backend/registr-wearables.md#symbol-7fffe6e9b92d75b5) bez záměru (`oura`, připojeno) má `intent` `None` a `watch` `True`.

**Meze:** Docstring ho označuje za nejdůležitější test vlny; ověřuje pravidlo a výchozí hodnoty objektu, ne čtenáře. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-55b9e661020d2c04"></a>
#### 2. Záměr `use` znamená hlídat

**ID:** `SYMBOL-55b9e661020d2c04` · **Funkce:** `177–179` · **Původní název:** `test_intent_use_znamena_watch_true`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Pro `wsr.INTENT_USE` i řetězec `use` vrátí [`watch_from_intent`](../backend/registr-wearables.md#symbol-9697227ac08acb69) `True`.

**Meze:** Jen pravidlo. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-4334dfe0d3fbf712"></a>
#### 3. Záměr `dont_use` znamená nehlídat

**ID:** `SYMBOL-4334dfe0d3fbf712` · **Funkce:** `182–184` · **Původní název:** `test_intent_dont_use_znamena_watch_false`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Pro `wsr.INTENT_DONT_USE` i řetězec `dont_use` vrátí `False`.

**Meze:** Jen pravidlo. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-e704673e5694576a"></a>
#### 4. Záměr `pause` znamená nehlídat

**ID:** `SYMBOL-e704673e5694576a` · **Funkce:** `187–189` · **Původní název:** `test_intent_pause_znamena_watch_false`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Pro `wsr.INTENT_PAUSE` i řetězec `pause` vrátí `False`.

**Meze:** Jen pravidlo. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-b18efa66fcd97ab2"></a>
#### 5. Pravidlo `watch` je přesně „záměr není dont_use ani pause“

**ID:** `SYMBOL-b18efa66fcd97ab2` · **Funkce:** `192–198` · **Původní název:** `test_watch_pravidlo_je_presne_intent_not_in_dont_use_pause`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Pro `None` a každý záměr z `wsr.VALID_INTENTS` je výsledek přesně `intent not in ("dont_use", "pause")` (porovnání `is`).

**Meze:** Neznámé záměry pokrývá případ 6. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-38e5a2c39c906304"></a>
#### 6. Neznámý záměr zdroj neumlčí

**ID:** `SYMBOL-38e5a2c39c906304` · **Funkce:** `201–205` · **Původní název:** `test_neznamy_intent_je_fail_open_na_dnesni_chovani`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Pro `whatever` i prázdný řetězec vrátí [`watch_from_intent`](../backend/registr-wearables.md#symbol-9697227ac08acb69) `True`.

**Meze:** Docstring: nesmysl v DB nemá zdroj umlčet kvůli překlepu. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-5ed0d6a7dbc0811d"></a>
#### 7. Bez tabulky záměrů vrátí registr výsledek jako dřív

**ID:** `SYMBOL-5ed0d6a7dbc0811d` · **Funkce:** `209–236` · **Dekorátor:** ř. 208 · **Původní název:** `test_user_wearable_sources_bez_tabulky_zameru_dava_dnesni_vysledek`

**Příprava:** [`_QueueDb`](#symbol-7badddf63f0390ab) s frontou: výjimka (relace `user_data_sources` neexistuje), počet tokenů Oury 1, čas připojení Oury před 30 dny, počet Garmin tokenů 0.

**Požadovaný assert contract:** [`user_wearable_sources`](../backend/registr-wearables.md#symbol-12d9b7a44e3cec24) pro uživatele 42 vrátí přesně klíče `wsr.source_keys()`; Oura je připojená s daným `since`, Garmin nepřipojený a Health Connect má `connected` `None`; u každého zdroje je `intent` `None` a `watch` `True`; do savepointu se vstoupilo jednou.

**Meze:** Pořadí dotazů je podle docstringu kontrakt registru; SQL se neověřuje. Komentář: spadlý dotaz běžel ve vlastním savepointu. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-821b8f2a8d5305ca"></a>
#### 8. Platné klíče zdrojů

**ID:** `SYMBOL-821b8f2a8d5305ca` · **Funkce:** `244–245` · **Dekorátor:** ř. 243 · **Původní název:** `test_platne_klice_zdroju`

**Příprava:** Parametrizace `key` `oura`, `garmin` a `health_connect` (3 instance).

**Požadovaný assert contract:** [`is_valid_source_key`](../backend/registr-wearables.md#symbol-45fd6fdd26a4d17f) vrátí `True`.

**Meze:** Jen tři klíče. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-6748820adcb6d603"></a>
#### 9. Neplatné klíče včetně velkých písmen a mezer

**ID:** `SYMBOL-6748820adcb6d603` · **Funkce:** `249–253` · **Dekorátor:** ř. 248 · **Původní název:** `test_neplatne_klice_zdroju_vcetne_velkych_pismen`

**Příprava:** Parametrizace `key` přes 6 hodnot: `whoop`, prázdný řetězec, `GARMIN`, `Oura`, `garmin` s mezerou na začátku a `garmin` s mezerou na konci (6 instancí).

**Požadovaný assert contract:** [`is_valid_source_key`](../backend/registr-wearables.md#symbol-45fd6fdd26a4d17f) vrátí `False`.

**Meze:** Docstring: klíče rozlišují velikost písmen a nenormalizují se. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-4b95ceaa9631f46c"></a>
#### 10. Klíč jiného typu nezpůsobí pád

**ID:** `SYMBOL-4b95ceaa9631f46c` · **Funkce:** `256–260` · **Původní název:** `test_neplatny_klic_neni_string_nepada`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Pro `None` i `42` vrátí `False` bez výjimky.

**Meze:** Jen dva typy. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-8d565aa4011e214b"></a>
#### 11. Registr zná přesně tři klíče v daném pořadí

**ID:** `SYMBOL-8d565aa4011e214b` · **Funkce:** `263–266` · **Původní název:** `test_registr_klicu_a_kontrakt_mobilu_se_shoduji`

**Příprava:** Bez DB.

**Požadovaný assert contract:** `wsr.source_keys()` je přesně `("oura", "garmin", "health_connect")`.

**Meze:** Docstring: pořadí je i pořadím v aplikaci. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-aac3e6204beb4848"></a>
#### 12. Neplatný záměr se odmítne před zápisem

**ID:** `SYMBOL-aac3e6204beb4848` · **Funkce:** `270–272` · **Dekorátor:** ř. 269 · **Původní název:** `test_set_source_intent_odmitne_nesmyslny_intent_pred_zapisem`

**Příprava:** [`_MustNotTouchDb`](#symbol-d4cc4793b2fed9d7).

**Požadovaný assert contract:** [`set_source_intent`](../backend/registr-wearables.md#symbol-0297ac03501884dd) s uživatelem 1, zdrojem `garmin`, záměrem `maybe` a původem `user` vyhodí `ValueError` a na DB nesáhne.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-f6378543b438ba28"></a>
#### 13. Neplatný původ se odmítne před zápisem

**ID:** `SYMBOL-f6378543b438ba28` · **Funkce:** `276–278` · **Dekorátor:** ř. 275 · **Původní název:** `test_set_source_intent_odmitne_nesmyslny_set_by_pred_zapisem`

**Příprava:** [`_MustNotTouchDb`](#symbol-d4cc4793b2fed9d7).

**Požadovaný assert contract:** [`set_source_intent`](../backend/registr-wearables.md#symbol-0297ac03501884dd) se záměrem `use` a původem `robot` vyhodí `ValueError` a na DB nesáhne.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-73dc2e75922ce6b5"></a>
#### 14. Neznámý zdroj se odmítne před zápisem

**ID:** `SYMBOL-73dc2e75922ce6b5` · **Funkce:** `282–287` · **Dekorátor:** ř. 281 · **Původní název:** `test_set_source_intent_odmitne_neznamy_zdroj_pred_zapisem`

**Příprava:** [`_MustNotTouchDb`](#symbol-d4cc4793b2fed9d7).

**Požadovaný assert contract:** Pro klíče `whoop`, `GARMIN` a prázdný řetězec vyhodí [`set_source_intent`](../backend/registr-wearables.md#symbol-0297ac03501884dd) `ValueError`.

**Meze:** Docstring: DB nemá CHECK na `source_key`, toto je jediná brána. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-688b7902d97e6b21"></a>
#### 15. Konstanty záměrů a původu odpovídají kontraktu

**ID:** `SYMBOL-688b7902d97e6b21` · **Funkce:** `290–292` · **Původní název:** `test_konstanty_zameru_a_puvodu_odpovidaji_kontraktu`

**Příprava:** Bez DB.

**Požadovaný assert contract:** `wsr.VALID_INTENTS` je `("use", "dont_use", "pause")` a `wsr.VALID_SET_BY` je `("user", "wizard", "system")`.

**Meze:** Jen hodnoty konstant. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-f1254ceb0ed045c5"></a>
#### 16. Seznamy záměrů a původu sedí s CHECK omezením migrace 0081

**ID:** `SYMBOL-f1254ceb0ed045c5` · **Funkce:** `302–316` · **Původní název:** `test_valid_intents_presne_odpovida_check_constraintu_migrace_0081`

**Příprava:** Čte text migrace `backend/migrations/versions/0081_user_data_sources.py`.

**Požadovaný assert contract:** Soubor existuje a [`_values_from_check`](#symbol-b2c60aad09b9a0fe) z jeho textu dá pro `intent` přesně `VALID_INTENTS` a pro `set_by` přesně `VALID_SET_BY`, včetně pořadí.

**Meze:** Textová kontrola migrace, ne běh nad DB. Vazba: bez CALC karty (případ kontroluje schéma, migraci nebo GDPR registr tabulky, ne výpočet).

<a id="symbol-a867faa7fb4c76d0"></a>
#### 17. Migrace 0081 navazuje na 0080

**ID:** `SYMBOL-a867faa7fb4c76d0` · **Funkce:** `319–324` · **Původní název:** `test_migrace_0081_ma_spravnou_identitu_v_retezu`

**Příprava:** Text migrace 0081.

**Požadovaný assert contract:** Text má řádek `revision = "0081"` a řádek `down_revision = "0080"` (regulární výraz od začátku řádku).

**Meze:** Další hlavy řetězu test nehledá. Vazba: bez CALC karty (případ kontroluje schéma, migraci nebo GDPR registr tabulky, ne výpočet).

<a id="symbol-126081c1898d1016"></a>
#### 18. CHECK omezení modelu odpovídají registru

**ID:** `SYMBOL-126081c1898d1016` · **Funkce:** `327–339` · **Původní název:** `test_model_check_constrainty_odpovidaji_registru`

**Příprava:** Tabulka ORM modelu [`UserDataSource`](../backend/modely.md#symbol-8f8d62b3c3e4e210).

**Požadovaný assert contract:** `INTENT_VALUES` a `SET_BY_VALUES` se rovnají registru; omezení `ck_user_data_sources_intent` a `ck_user_data_sources_set_by` dají přes [`_values_from_check`](#symbol-b2c60aad09b9a0fe) stejné n-tice.

**Meze:** Kontroluje metadata modelu, ne databázi. Vazba: bez CALC karty (případ kontroluje schéma, migraci nebo GDPR registr tabulky, ne výpočet).

<a id="symbol-42082160929c8d86"></a>
#### 19. Tabulka záměrů má sloupce a omezení z kontraktu

**ID:** `SYMBOL-42082160929c8d86` · **Funkce:** `342–359` · **Původní název:** `test_model_user_data_sources_ma_sloupce_z_kontraktu`

**Příprava:** Tabulka ORM modelu [`UserDataSource`](../backend/modely.md#symbol-8f8d62b3c3e4e210).

**Požadovaný assert contract:** Tabulka `user_data_sources` má přesně sloupce `id`, `user_id`, `source_key`, `intent`, `set_by`, `created_at` a `updated_at`; délky 32, 16 a 16; UNIQUE `(user_id, source_key)`; jediný cizí klíč `user_id` na `users` s `ON DELETE CASCADE`.

**Meze:** Kontroluje metadata modelu, ne migraci. Vazba: bez CALC karty (případ kontroluje schéma, migraci nebo GDPR registr tabulky, ne výpočet).

<a id="symbol-df55654a34bc9ad4"></a>
#### 20. Klient smí poslat původ jen `user` nebo `wizard`

**ID:** `SYMBOL-df55654a34bc9ad4` · **Funkce:** `362–367` · **Původní název:** `test_klient_smi_poslat_jen_user_nebo_wizard`

**Příprava:** Bez DB.

**Požadovaný assert contract:** `ds._CLIENT_SET_BY` je `("user", "wizard")`, neobsahuje `wsr.SET_BY_SYSTEM` a je podmnožinou `VALID_SET_BY`.

**Meze:** Jen hodnoty konstant. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-c3ce1dc76eb5b58e"></a>
#### 21. Výčet stavů routeru je přesně kontrakt

**ID:** `SYMBOL-c3ce1dc76eb5b58e` · **Funkce:** `382–386` · **Původní název:** `test_vycet_stavu_routeru_je_presne_kontrakt_a3`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Osm konstant `ds.STATE_…` tvoří přesně množinu `ALLOWED_STATES`.

**Meze:** Docstring modulu: výčet je v testu opsaný záměrně. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-e16ba80eb0e0989f"></a>
#### 22. Připojeno s čerstvými daty je `ok`

**ID:** `SYMBOL-e16ba80eb0e0989f` · **Funkce:** `389–392` · **Původní název:** `test_state_ok_pripojeno_a_cerstve`

**Příprava:** [`_state`](#symbol-258abca376bc8a08) s výchozími vstupy.

**Požadovaný assert contract:** Výchozí vstupy i záměr `use` dají `ok`.

**Meze:** Jen dvě kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-272444e33c20c31a"></a>
#### 23. Data chodila a jsou stará: `stale`

**ID:** `SYMBOL-272444e33c20c31a` · **Funkce:** `395–396` · **Původní název:** `test_state_stale_pripojeno_data_chodila_ted_stara`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** Data někdy přišla a jsou stará: `stale`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-3f8774527c71e850"></a>
#### 24. Týden po připojení bez dat: `never_arrived`

**ID:** `SYMBOL-3f8774527c71e850` · **Funkce:** `399–400` · **Původní název:** `test_state_never_arrived_pripojeno_tyden_a_nic`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** Bez dat a `since` před 8 dny: `never_arrived`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-6092e2633d987a64"></a>
#### 25. Bez času připojení a bez dat: `never_arrived`

**ID:** `SYMBOL-6092e2633d987a64` · **Funkce:** `403–406` · **Původní název:** `test_state_never_arrived_kdyz_nevime_odkdy`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** Bez dat a se `since` `None`: `never_arrived`.

**Meze:** Docstring: ne `pending`, aby se výpadek neschoval. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-5c29b27d9010d692"></a>
#### 26. Den po připojení bez dat: `pending`

**ID:** `SYMBOL-5c29b27d9010d692` · **Funkce:** `409–412` · **Původní název:** `test_state_pending_pripojeno_pred_chvili_a_nic`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** Bez dat a `since` před 1 dnem: `pending`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-60994da0cebdce0e"></a>
#### 27. Hranice okna `pending` je ostrá

**ID:** `SYMBOL-60994da0cebdce0e` · **Funkce:** `415–420` · **Původní název:** `test_state_pending_hranice_okna_je_ostra`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** `ds.PENDING_WINDOW` je 7 dní; přesně 7 dní dá `never_arrived`, o sekundu méně `pending`.

**Meze:** Jen hranice okna. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-42acf3106079a7fe"></a>
#### 28. Nepřipojený zdroj je `not_connected`

**ID:** `SYMBOL-42acf3106079a7fe` · **Funkce:** `423–426` · **Původní název:** `test_state_not_connected_fakt_nema`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** `connected` `False` dá `not_connected`, i se starými daty.

**Meze:** Dvě kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-9bd14807f28b051c"></a>
#### 29. Záměr `dont_use` má přednost před faktem

**ID:** `SYMBOL-9bd14807f28b051c` · **Funkce:** `429–437` · **Původní název:** `test_state_not_used_zamer_ma_prednost_pred_faktem`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** `dont_use` dá `not_used` s výchozími vstupy, se starými daty, bez připojení, s `connected` `None` i bez dat a bez `since`.

**Meze:** Pět kombinací. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-2c2d7906cf83b879"></a>
#### 30. Záměr `pause` dá `paused`

**ID:** `SYMBOL-2c2d7906cf83b879` · **Funkce:** `440–444` · **Původní název:** `test_state_paused_zamer_ted_nehlidat`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** `pause` dá `paused` s výchozími vstupy, se starými daty i bez připojení.

**Meze:** Tři kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-2f01577abbd722b6"></a>
#### 31. Neznámý fakt připojení dá `unknown`

**ID:** `SYMBOL-2f01577abbd722b6` · **Funkce:** `447–454` · **Původní název:** `test_state_unknown_kdyz_fakt_neumime_zjistit_health_connect`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** `connected` `None` dá `unknown` s výchozími vstupy, s čerstvými daty i bez dat.

**Meze:** Docstring: Health Connect nemá token ani párování. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-b72754dab809bb61"></a>
#### 32. Nespočitatelná čerstvost dá `unknown`

**ID:** `SYMBOL-b72754dab809bb61` · **Funkce:** `457–460` · **Původní název:** `test_state_unknown_kdyz_cerstvost_neumime_spocitat`

**Příprava:** [`_state`](#symbol-258abca376bc8a08).

**Požadovaný assert contract:** Připojeno s `ever` i `stale` `None` dá `unknown`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-d8e38eb0236349f0"></a>
#### 33. Strom stavů pokryje kartézský součin vstupů

**ID:** `SYMBOL-d8e38eb0236349f0` · **Funkce:** `463–478` · **Původní název:** `test_derive_state_vzdy_vrati_stav_z_vyctu_a_nikdy_nepadne`

**Příprava:** Přímo [`derive_state`](../backend/stavy-zdroju-api.md#symbol-79d4cde3575a637e) s časem `_NOW`.

**Požadovaný assert contract:** Pro 405 kombinací (5 záměrů včetně `nesmysl`, 3 hodnoty `connected`, 3 hodnoty `since`, 3 hodnoty `ever` a 3 hodnoty `stale`) je výsledek stav z `ALLOWED_STATES` a množina viděných stavů je přesně `ALLOWED_STATES`.

**Meze:** Nekontroluje, který stav patří ke které kombinaci. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-ec35bab71fe6a0f4"></a>
#### 34. Odpověď bez řádků vrátí zdroje v pořadí registru

**ID:** `SYMBOL-ec35bab71fe6a0f4` · **Funkce:** `524–543` · **Dekorátor:** ř. 523 · **Původní název:** `test_odpoved_bez_radku_vraci_vsechny_zdroje_v_poradi_registru`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); bez řádků a verdiktů, Oura a Garmin nepřipojené, Health Connect `None`; sestavuje [`_build_response`](../backend/stavy-zdroju-api.md#symbol-1074e5e0deee1999).

**Požadovaný assert contract:** Pořadí klíčů je `wsr.source_keys()`; u každého zdroje jsou `intent`, `set_by` a `updated_at` `None` a popisek z registru; Oura a Garmin `not_connected`, Health Connect `unknown`.

**Meze:** Bez DB; vstupy routeru jsou podstrčené. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-58171f74fa211747"></a>
#### 35. Nepoužívaný zdroj nedostane radu, i když token je a data stojí

**ID:** `SYMBOL-58171f74fa211747` · **Funkce:** `547–573` · **Dekorátor:** ř. 546 · **Původní název:** `test_dont_use_da_not_used_a_hint_is_none_i_kdyz_token_je_a_data_stoji`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); Garmin připojený před 100 dny se záměrem `dont_use`, řádek [`_RowStub`](#symbol-fdc8da06881492af) (`user`, `_NOW`) a verdikt se starými daty.

**Požadovaný assert contract:** Garmin má `not_used`, `hint` `None`, `intent` `dont_use`, `set_by` `user`, `updated_at` `_NOW` a `connected` `True`; čerstvost se pro Garmin počítala; `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Komentář G1 popisuje vědomou změnu kontraktu (dřív se čerstvost u `dont_use` nepočítala). Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-8a3a047574a698f2"></a>
#### 36. Pozastavený zdroj je `paused` bez rady

**ID:** `SYMBOL-8a3a047574a698f2` · **Funkce:** `577–594` · **Dekorátor:** ř. 576 · **Původní název:** `test_pause_da_paused_a_hint_is_none`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); Oura připojená se záměrem `pause`, řádek od `wizard` a verdikt se starými daty.

**Požadovaný assert contract:** Oura má `paused`, `hint` `None` a `set_by` `wizard`; čerstvost se počítala; `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-a3018a43db8ad913"></a>
#### 37. Health Connect bez faktu je `unknown`, ne `not_connected`

**ID:** `SYMBOL-a3018a43db8ad913` · **Funkce:** `598–611` · **Dekorátor:** ř. 597 · **Původní název:** `test_health_connect_connected_none_je_unknown_ne_not_connected`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); bez řádků a verdiktů.

**Požadovaný assert contract:** Health Connect má `unknown`, `connected` `None` a `hint` `None` a čerstvost se pro něj nepočítala.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-7ef8517adab8019e"></a>
#### 38. Radu dostanou jen `stale` a `never_arrived` a je z registru

**ID:** `SYMBOL-7ef8517adab8019e` · **Funkce:** `615–644` · **Dekorátor:** ř. 614 · **Původní název:** `test_hint_dostanou_jen_stale_a_never_arrived_a_je_to_rada_z_registru`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); Oura se starými daty a Garmin bez dat (oba připojené před 100 dny); druhé sestavení s čerstvou Ourou a nepřipojeným Garminem.

**Požadovaný assert contract:** Oura `stale` a Garmin `never_arrived` mají `hint` přesně `reconnect_hint` ze `wsr.spec_for` daného zdroje a Ourin hint je neprázdný. Ve druhém sestavení má Oura `ok` a `hint` `None` a Garmin `hint` `None`.

**Meze:** Text rady se porovnává s registrem, ne s pevnou větou. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-86ed4f2dbdaae864"></a>
#### 39. Selhaná čerstvost dá `unknown`, ne `ok`

**ID:** `SYMBOL-86ed4f2dbdaae864` · **Funkce:** `648–660` · **Dekorátor:** ř. 647 · **Původní název:** `test_selhana_cerstvost_da_unknown_ne_ok`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); verdikt Oury `(None, None)`.

**Požadovaný assert contract:** Oura má `unknown` a `hint` `None`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-247518a76d8942ce"></a>
#### 40. Schéma odpovědi nemá pole typu `float`

**ID:** `SYMBOL-247518a76d8942ce` · **Funkce:** `663–670` · **Původní název:** `test_schema_odpovedi_nema_zadne_float_pole`

**Příprava:** Import `schemas.data_sources` uvnitř případu.

**Požadovaný assert contract:** Žádné pole `DataSourceOut` ani `DataSourceIntentIn` nemá anotaci `float` a text anotace neobsahuje `float`.

**Meze:** Docstring: strukturální pojistka, že v odpovědi nejsou zdravotní data; jiné číselné typy test nehledá. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-a49b006116883f8a"></a>
#### 41. Spadlý dotaz na záměry vrátí prázdný slovník

**ID:** `SYMBOL-a49b006116883f8a` · **Funkce:** `678–687` · **Dekorátor:** ř. 677 · **Původní název:** `test_user_source_intents_je_fail_safe_pri_spadlem_dotazu`

**Příprava:** [`_BoomDb`](#symbol-e0fe08462c4536cf) s prázdnou frontou.

**Požadovaný assert contract:** [`user_source_intents`](../backend/registr-wearables.md#symbol-4d062faecdcf0847) pro uživatele 7 vrátí přesně `{}` (typ slovník) a dotaz proběhl jednou.

**Meze:** Docstring: test bezpečného nasazení před migrací 0081. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-f4cf79f578553abd"></a>
#### 42. Session bez savepointu a se spadlým dotazem vrátí prázdný slovník

**ID:** `SYMBOL-f4cf79f578553abd` · **Funkce:** `691–694` · **Dekorátor:** ř. 690 · **Původní název:** `test_user_source_intents_je_fail_safe_i_bez_begin_nested`

**Příprava:** [`_NoNestedBoomDb`](#symbol-794eb7039aed0160).

**Požadovaný assert contract:** [`user_source_intents`](../backend/registr-wearables.md#symbol-4d062faecdcf0847) vrátí `{}` bez výjimky.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-652729aef519ffc6"></a>
#### 43. Čtení záměrů vrátí jen existující řádky

**ID:** `SYMBOL-652729aef519ffc6` · **Funkce:** `698–706` · **Dekorátor:** ř. 697 · **Původní název:** `test_user_source_intents_vraci_jen_existujici_radky_bez_defaultu`

**Příprava:** [`_QueueDb`](#symbol-7badddf63f0390ab) s řádky (`garmin`, `pause`) a (`oura`, `dont_use`).

**Požadovaný assert contract:** Výsledek je přesně `{"garmin": "pause", "oura": "dont_use"}` bez Health Connect; jeden dotaz a jeden vstup do savepointu.

**Meze:** Docstring: server nedoplňuje `use`. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-f29310af062282cd"></a>
#### 44. Prázdná tabulka dá prázdný slovník

**ID:** `SYMBOL-f29310af062282cd` · **Funkce:** `710–711` · **Dekorátor:** ř. 709 · **Původní název:** `test_user_source_intents_prazdna_tabulka_da_prazdny_dict`

**Příprava:** [`_QueueDb`](#symbol-7badddf63f0390ab) s prázdnými řádky.

**Požadovaný assert contract:** [`user_source_intents`](../backend/registr-wearables.md#symbol-4d062faecdcf0847) vrátí `{}`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-7b5c38523824cc65"></a>
#### 45. Nová pole vlastnictví mají výchozí hodnoty

**ID:** `SYMBOL-7b5c38523824cc65` · **Funkce:** `714–729` · **Původní název:** `test_source_ownership_nova_pole_maji_defaulty_stary_kod_funguje`

**Příprava:** Bez DB.

**Požadovaný assert contract:** [`SourceOwnership`](../backend/registr-wearables.md#symbol-7fffe6e9b92d75b5) pojmenovaně bez záměru má `intent` `None`, `watch` `True` a `since` `None`; pozičně (`garmin`, `Garmin`, `True`) má `intent` `None` a `watch` `True`; s explicitním `pause` a `watch=False` hodnoty drží.

**Meze:** Docstring: starý kód staví objekt bez nových polí. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-7f964b990e9ebf20"></a>
#### 46. Objekt vlastnictví nelze přepsat

**ID:** `SYMBOL-7f964b990e9ebf20` · **Funkce:** `732–737` · **Původní název:** `test_source_ownership_je_frozen`

**Příprava:** Bez DB.

**Požadovaný assert contract:** Přiřazení `watch = False` vyhodí výjimku (`pytest.raises(Exception)`).

**Meze:** Typ výjimky se nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-48bda23f1112bd9c"></a>
#### 47. Tabulka záměrů je v GDPR registru pro export i výmaz

**ID:** `SYMBOL-48bda23f1112bd9c` · **Funkce:** `744–756` · **Původní název:** `test_user_data_sources_je_v_owned_tables_export_i_hard_delete`

**Příprava:** Bez DB.

**Požadovaný assert contract:** `OWNED_TABLES` má právě jednu položku s klíčem `user_data_sources`; jejím modelem je [`UserDataSource`](../backend/modely.md#symbol-8f8d62b3c3e4e210), je v exportu i ve výmazu a rozsah je `SCOPE_USER_ID`.

**Meze:** Samotný export ani výmaz se nespouští. Vazba: bez CALC karty (případ kontroluje schéma, migraci nebo GDPR registr tabulky, ne výpočet).

<a id="symbol-1e6750563e4295db"></a>
#### 48. GET vrátí zdroje registru i bez řádků a nic nezapíše

**ID:** `SYMBOL-1e6750563e4295db` · **Funkce:** `804–828` · **Dekorátor:** ř. 802–803 · **Původní název:** `test_get_vraci_vsechny_zdroje_registru_v_poradi_i_bez_radku`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).); čerstvý uživatel bez řádků a tokenů.

**Požadovaný assert contract:** GET `/api/v1/data-sources` vrátí 200; klíče jsou v pořadí registru; u každého zdroje jsou `intent`, `set_by`, `updated_at` a `hint` `None` a `state` je z `ALLOWED_STATES`; Oura a Garmin mají `not_connected` a `connected` `False`, Health Connect `unknown` a `None`; v DB nevznikl řádek ([`_rows_for`](#symbol-88df41637603bc5e)).

**Meze:** Běh vyžaduje testovací Postgres; zde nespuštěno. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-9f2d87f29cc30f2a"></a>
#### 49. GET bez přihlášení je 401

**ID:** `SYMBOL-9f2d87f29cc30f2a` · **Funkce:** `833–835` · **Dekorátor:** ř. 831–832 · **Původní název:** `test_get_bez_prihlaseni_je_401`

**Příprava:** Značka `db`; fixture `client` a `db`.

**Požadovaný assert contract:** GET bez hlavičky vrátí 401.

**Meze:** Tělo odpovědi se nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-52d7cf66704dc267"></a>
#### 50. PUT je částečný: zápis Oury nesmaže Garmin

**ID:** `SYMBOL-52d7cf66704dc267` · **Funkce:** `840–870` · **Dekorátor:** ř. 838–839 · **Původní název:** `test_put_je_castecny_garmin_nezmizi_po_zapisu_oury`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** PUT s Garminem `dont_use` vrátí 200 a záměr; druhý PUT jen s Ourou `pause` vrátí 200, Garmin má dál `dont_use` (`not_used`, bez rady), Oura `pause` (`paused`, bez rady) a Health Connect bez záměru; následný GET vrátí u Garminu dál `dont_use` a v DB jsou právě řádky `garmin` a `oura` s těmito záměry.

**Meze:** Docstring odkazuje na incident M3-003 s prahy alarmů; test sám alarmy nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-3b83860eaabe42cd"></a>
#### 51. PUT s prázdným seznamem nic nezmění

**ID:** `SYMBOL-3b83860eaabe42cd` · **Funkce:** `875–881` · **Dekorátor:** ř. 873–874 · **Původní název:** `test_put_prazdny_seznam_je_no_op`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** Po zápisu Garmin `pause` vrátí PUT s prázdným seznamem 200 a záměr i jediný řádek `garmin` zůstanou.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-eeebddeafd7de362"></a>
#### 52. Opakovaný PUT je idempotentní

**ID:** `SYMBOL-eeebddeafd7de362` · **Funkce:** `886–902` · **Dekorátor:** ř. 884–885 · **Původní název:** `test_put_je_idempotentni`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** Dvakrát stejný PUT (Garmin `dont_use`) vrátí 200 a trojici (`dont_use`, `user`, `not_used`); v DB je pro Garmin uživatele právě 1 řádek.

**Meze:** Docstring: upsert na `(user_id, source_key)`. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-3165b7dcd5e56a49"></a>
#### 53. Přepis záměru změní záměr i původ a zachová čas vzniku

**ID:** `SYMBOL-3165b7dcd5e56a49` · **Funkce:** `907–944` · **Dekorátor:** ř. 905–906 · **Původní název:** `test_put_prepis_zameru_zmeni_intent_i_set_by_a_zachova_created_at`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).); PUT `pause` od `wizard`, pak `db.expire_all()` (komentář: artefakt sdílené session harnessu, ne chyba routeru) a PUT `use` bez původu.

**Požadovaný assert contract:** První odpověď i řádek mají `set_by` `wizard`; druhá odpověď má `use`, `user` (výchozí ze serveru) a `not_connected`; po `db.refresh` má řádek `use`, `user` a nezměněné `created_at`.

**Meze:** Komentář vysvětluje, proč se po `expire_all` nesahá na `test_user`. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-907b644209d4c0d9"></a>
#### 54. Původ `system` od klienta je 422

**ID:** `SYMBOL-907b644209d4c0d9` · **Funkce:** `949–955` · **Dekorátor:** ř. 947–948 · **Původní název:** `test_put_set_by_system_z_klienta_je_422_a_nic_se_nezapise`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** PUT se `set_by` `system` vrátí 422 a do DB se nic nezapíše.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-52ce2fb5552c0139"></a>
#### 55. Neznámý klíč zdroje je 422

**ID:** `SYMBOL-52ce2fb5552c0139` · **Funkce:** `961–969` · **Dekorátor:** ř. 958–960 · **Původní název:** `test_put_neznamy_klic_je_422_ne_500_ne_ticho`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).); parametrizace `bad_key` `whoop`, `GARMIN` a `Oura` (3 instance).

**Požadovaný assert contract:** PUT vrátí 422 a do DB se nic nezapíše.

**Meze:** Docstring: DB nemá CHECK na `source_key`, router je jediná brána. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-188d470480e26021"></a>
#### 56. Neznámý záměr je 422

**ID:** `SYMBOL-188d470480e26021` · **Funkce:** `974–978` · **Dekorátor:** ř. 972–973 · **Původní název:** `test_put_neznamy_intent_je_422`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** PUT se záměrem `maybe` vrátí 422 a do DB se nic nezapíše.

**Meze:** Jedna hodnota. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-c7bd018cd9a0320d"></a>
#### 57. Validace je atomická

**ID:** `SYMBOL-c7bd018cd9a0320d` · **Funkce:** `983–995` · **Dekorátor:** ř. 981–982 · **Původní název:** `test_put_validace_je_atomicka_platna_polozka_pred_neplatnou_se_nezapise`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** PUT s platnou položkou Garmin a neplatnou `whoop` vrátí 422; v DB nic není a GET vrátí Garmin bez záměru.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-559194dc495f42e5"></a>
#### 58. Neznámé pole položky je 422

**ID:** `SYMBOL-559194dc495f42e5` · **Funkce:** `1000–1006` · **Dekorátor:** ř. 998–999 · **Původní název:** `test_put_nezname_pole_je_422_extra_forbid`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** Položka s polem `watch` navíc vrátí 422.

**Meze:** Že jde o `extra="forbid"`, uvádí docstring; schéma se zde nečte. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-ff149a18aa5dcf9d"></a>
#### 59. Záměry dvou uživatelů jsou izolované

**ID:** `SYMBOL-ff149a18aa5dcf9d` · **Funkce:** `1011–1036` · **Dekorátor:** ř. 1009–1010 · **Původní název:** `test_izolace_uzivatel_a_nevidi_a_nemeni_zamery_uzivatele_b`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).); navíc fixture [`user_b`](#symbol-84ed210b34df2d1c) a [`headers_b`](#symbol-071757f8f230a856).

**Požadovaný assert contract:** A zapíše Garmin `dont_use` (200); B při GET vidí Garmin bez záměru a `not_connected`; B zapíše `pause` (200); A při GET vidí dál `dont_use`; v DB má A řádek `dont_use` se svým ID a B řádek `pause` se svým ID.

**Meze:** Docstring: žádné `user_id` zvenku, jen token. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-373d15f05d543c94"></a>
#### 60. Odpověď PUT má stejný tvar jako GET

**ID:** `SYMBOL-373d15f05d543c94` · **Funkce:** `1041–1054` · **Dekorátor:** ř. 1039–1040 · **Původní název:** `test_put_odpoved_ma_stejny_tvar_jako_get`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** Po PUT s Ourou `dont_use` je tělo PUT rovné tělu následného GET (oba 200) a první zdroj má přesně 12 polí: `key`, `label`, `intent`, `set_by`, `updated_at`, `connected`, `state`, `since`, `last_data_at`, `receiving_anyway`, `hint` a `hint_key`.

**Meze:** Komentáře uvádějí, kdy která pole přibyla (W-4, G1, 10. 9. 2026). Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-edfe9be3cd8db227"></a>
#### 61. Dotaz čtenářů na hlídání zdroje

**ID:** `SYMBOL-edfe9be3cd8db227` · **Funkce:** `1082–1093` · **Původní název:** `test_is_watched_none_je_hlidat_a_watch_false_je_nehlidat`

**Příprava:** Bez DB; vlastnictví z [`_own`](#symbol-2e0fd5ea4a75abe1).

**Požadovaný assert contract:** [`is_watched`](../backend/registr-wearables.md#symbol-a2de8e432579e73c) vrátí `True` pro `None`, Garmin bez záměru a Garmin s `use`; `False` pro `dont_use` a `pause` u připojeného Garminu, pro `dont_use` u nepřipojeného Garminu a pro Health Connect s `pause`.

**Meze:** Porovnání `is`. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-e823b7ee84a4571f"></a>
#### 62. Přehled reportu: `dont_use` s tokenem bez dat je `not_used` bez rady

**ID:** `SYMBOL-e823b7ee84a4571f` · **Funkce:** `1106–1122` · **Původní název:** `test_w1_overview_dont_use_s_tokenem_bez_dat_je_not_used_bez_rady`

**Příprava:** [`_overview`](#symbol-58fded69674da535) se záměrem `dont_use` (token, 0 dnů dat).

**Požadovaný assert contract:** Garmin má `not_used`, `reconnect_hint` `None`, `connected` `True`, `watch` `False` a `intent` `dont_use`; `connected_no_data` je prázdné, `not_used` je `["oura", "garmin", "health_connect"]`, `any_wearable` `False` a `summary` přesně `_SUMMARY_NOTHING` bez textu „Připojeno, ale bez dat“.

**Meze:** Bez DB; přehled skládá [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46). Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-1818601b0bfbfd2d"></a>
#### 63. Přehled reportu: `pause` se chová jako `dont_use`

**ID:** `SYMBOL-1818601b0bfbfd2d` · **Funkce:** `1125–1133` · **Původní název:** `test_w1_overview_pause_se_chova_presne_jako_dont_use`

**Příprava:** Dva přehledy z [`_overview`](#symbol-58fded69674da535) (`dont_use` a `pause`); lokální lambda `strip` (vnořený callback) z nich odstraní `intent` zdrojů.

**Požadovaný assert contract:** Přehledy bez `intent` se rovnají a Garmin v druhém má `intent` `pause`.

**Meze:** Docstring: rozdíl je jen v UI mobilu. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-c4358de5dc583c8e"></a>
#### 64. Přehled reportu bez záměru je stejný jako před W-1

**ID:** `SYMBOL-c4358de5dc583c8e` · **Funkce:** `1136–1154` · **Původní název:** `test_w1_overview_bez_zaznamu_je_presne_totez_co_pred_zmenou`

**Příprava:** [`_overview`](#symbol-58fded69674da535) bez záměru a s `use`; pak kombinace faktu a dnů.

**Požadovaný assert contract:** Pro `None` i `use` je stav Garminu roven [`classify_presence`](../backend/registr-wearables.md#symbol-382b713e47f743e9) s argumenty `True` a 0, tedy `connected_no_data`, s radou z registru, `watch` `True`, `connected_no_data` `["garmin"]`, `any_wearable` `True` a souhrnem s `Připojeno, ale bez dat za období: hodinky Garmin.`; pro `connected` True, False a None a 0 nebo 3 dny je stav bez záměru roven `classify_presence`.

**Meze:** Docstring: test bezpečného nasazení. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-edf845041656a4b0"></a>
#### 65. Přehled reportu: `dont_use` s daty v období zůstává `used`

**ID:** `SYMBOL-edf845041656a4b0` · **Funkce:** `1157–1165` · **Původní název:** `test_w1_overview_dont_use_s_daty_v_obdobi_zustava_used`

**Příprava:** [`_overview`](#symbol-58fded69674da535) se záměrem `dont_use` a 5 dny dat.

**Požadovaný assert contract:** Garmin má `used` bez rady a `used` je `["garmin"]`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-47afa0c73e546505"></a>
#### 66. Nepoužívaný zdroj nevstupuje do kvality dat

**ID:** `SYMBOL-47afa0c73e546505` · **Funkce:** `1168–1178` · **Původní název:** `test_w1_overview_nevstupuje_do_kvality_dat_kdyz_dont_use`

**Příprava:** [`_overview`](#symbol-58fded69674da535) se záměrem `dont_use` a bez záměru.

**Požadovaný assert contract:** [`build_data_quality`](../backend/registr-wearables.md#symbol-db5357ce902d0bdd) nad přehledem s `dont_use` dá `overall_pct` `None` a prázdné zdroje; bez záměru obsahuje jen Garmin s `quality_pct` 0,0.

**Meze:** Bez denních objemů dat. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-cfcb16671c524e33"></a>
#### 67. Tři čtenáři bez záměru vrátí výsledek starých pravidel

**ID:** `SYMBOL-cfcb16671c524e33` · **Funkce:** `1223–1266` · **Dekorátor:** ř. 1221–1222 · **Původní název:** `test_w1_bez_zaznamu_vsichni_tri_ctenari_vrati_presne_totez_co_pred_zmenou`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f) (Garmin token před 200 dny, vzorek před 3 min, jeden denní řádek); tři čtenáře čte [`_read_three`](#symbol-4c671822d984c461).

**Požadovaný assert contract:** Bez řádků záměru: `wsr.is_configured(True, True)` je `True`; čerstvost vrací jen Garmin se stavem `ok`, `ever` `True`, `stale` `False`, `configured` `True` a `last_ts` rovným vzorku; coverage jen Garmin se stavem a pozorností rovnými výsledku [`classify_coverage`](../backend/proaktivni-signaly.md#symbol-5e6e82ec4355434a) a dvojici (`gap`, `True`), `ever` a `configured` `True`; přehled reportu má Garmin `connected_no_data` s radou, `watch` `True`, `intent` `None` a seznam `connected_no_data` rovný `["garmin"]` a souhrn s větou o připojení bez dat.

**Meze:** Běh vyžaduje testovací Postgres; zde nespuštěno. Vazba: [CALC-SOURCE-FRESHNESS-API](../../technika/statistiky-signaly-trendy.md), [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-312d8e2a3aa3075d"></a>
#### 68. Záměr `dont_use` umlčí tři čtenáře, token zůstává

**ID:** `SYMBOL-312d8e2a3aa3075d` · **Funkce:** `1271–1302` · **Dekorátor:** ř. 1269–1270 · **Původní název:** `test_w1_dont_use_s_tokenem_zmizi_z_coverage_freshness_i_reportu`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f) (Garmin token před 200 dny, vzorek před 3 min, jeden denní řádek); tři čtenáře čte [`_read_three`](#symbol-4c671822d984c461).

**Požadovaný assert contract:** PUT Garmin `dont_use` vrátí 200 a `not_used`; registr dál hlásí Garmin připojený; čerstvost i coverage jsou prázdné; přehled má Garmin `not_used` bez rady, `connected` `True`, `watch` `False`, `intent` `dont_use`, prázdné `connected_no_data`, `any_wearable` `False` a souhrn `_SUMMARY_NOTHING`.

**Meze:** Docstring: test, který by chytil nález auditu z 9. 9. 2026. Vazba: [CALC-SOURCE-FRESHNESS-API](../../technika/statistiky-signaly-trendy.md), [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-00140d1de9dfb656"></a>
#### 69. Ve třech čtenářích se `pause` chová jako `dont_use`

**ID:** `SYMBOL-00140d1de9dfb656` · **Funkce:** `1307–1332` · **Dekorátor:** ř. 1305–1306 · **Původní název:** `test_w1_pause_se_chova_ve_trech_ctenarich_stejne_jako_dont_use`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f) (Garmin token před 200 dny, vzorek před 3 min, jeden denní řádek); tři čtenáře čte [`_read_three`](#symbol-4c671822d984c461); zápis a čtení dělá vnořená funkce [`test_w1_pause_se_chova_ve_trech_ctenarich_stejne_jako_dont_use._set`](#symbol-fa80bf90c2e8e9a9).

**Požadovaný assert contract:** Výsledky po `dont_use` a po `pause` (bez `intent` v přehledu) se rovnají; čerstvost a coverage jsou prázdné; Garmin má v přehledu `not_used`; řádek v DB má `pause`.

**Meze:** Jedna kombinace. Vazba: [CALC-SOURCE-FRESHNESS-API](../../technika/statistiky-signaly-trendy.md), [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-8083c13de804c0f0"></a>
#### 70. Záměr umlčí jen svůj zdroj

**ID:** `SYMBOL-8083c13de804c0f0` · **Funkce:** `1337–1353` · **Dekorátor:** ř. 1335–1336 · **Původní název:** `test_w1_zamer_umlci_jen_ten_zdroj_ne_ostatni`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f) (Garmin token před 200 dny, vzorek před 3 min, jeden denní řádek); tři čtenáře čte [`_read_three`](#symbol-4c671822d984c461).

**Požadovaný assert contract:** PUT Oura `pause` vrátí 200; čerstvost vrací dál jen Garmin `ok`, coverage Garmin `gap`, přehled Garmin `connected_no_data` a Oura `not_used` s `watch` `False`.

**Meze:** Jedna kombinace. Vazba: [CALC-SOURCE-FRESHNESS-API](../../technika/statistiky-signaly-trendy.md), [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-e7718f1c5a3270a3"></a>
#### 71. Verdikt čerstvosti vrací kotvu v UTC

**ID:** `SYMBOL-e7718f1c5a3270a3` · **Funkce:** `1359–1379` · **Dekorátor:** ř. 1358 · **Původní název:** `test_w4_freshness_verdict_vraci_kotvu_jako_utc_a_bez_kotvy_none`

**Příprava:** Specifikace Garminu z registru a [`_QueueDb`](#symbol-7badddf63f0390ab) s jedním skalárem; čas `_NOW`.

**Požadovaný assert contract:** [`_freshness_verdict`](../backend/stavy-zdroju-api.md#symbol-9c417f6a38e7a931) pro naivní čas 11:57 dá (`True`, `False`) a kotvu se zónou UTC; pro čas před 5 h (`True`, `True`, ten čas); pro `None` (`False`, `False`, `None`); se [`_BoomDb`](#symbol-e0fe08462c4536cf) trojici `None`; pro Health Connect s [`_MustNotTouchDb`](#symbol-d4cc4793b2fed9d7) trojici `None` bez dotazu.

**Meze:** Práh stáří bere z registru; jeho hodnotu test nečte. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-64ca0bb8cd09c113"></a>
#### 72. Čas posledních dat je u `ok` a `stale`, jinak prázdný

**ID:** `SYMBOL-64ca0bb8cd09c113` · **Funkce:** `1383–1432` · **Dekorátor:** ř. 1382 · **Původní název:** `test_w4_last_data_at_je_u_ok_a_stale_a_null_kdyz_kotva_chybi`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); tři sestavení s trojicemi verdiktů.

**Požadovaný assert contract:** Garmin `ok` a Oura `stale` nesou kotvu z verdiktu, Health Connect `None`; ve druhém sestavení má Oura `never_arrived` bez kotvy a se `since` před 100 dny a Garmin s `dont_use` `not_used` bez kotvy a s `receiving_anyway` `False` (čerstvost počítána); ve třetím má Oura `unknown` bez kotvy.

**Meze:** Komentář G1 vysvětluje, proč kotva u `not_used` ven nejde. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-133360bf99d1a02a"></a>
#### 73. Čas posledních dat není čas připojení

**ID:** `SYMBOL-133360bf99d1a02a` · **Funkce:** `1437–1458` · **Dekorátor:** ř. 1435–1436 · **Původní název:** `test_w4_last_data_at_neni_since_u_stareho_tokenu_s_cerstvymi_daty`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f).

**Požadovaný assert contract:** GET vrátí 200; Garmin má `ok`, `since` rovné vzniku tokenu a `last_data_at` rovné vzorku, obě hodnoty se liší, `last_data_at` je mladší než 10 min a `since` starší než 199 dní; Oura a Health Connect mají `last_data_at` `None`.

**Meze:** Běh vyžaduje testovací Postgres; zde nespuštěno. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-da4894e8f69e7d48"></a>
#### 74. Rozpor: `dont_use` a čerstvá data po volbě

**ID:** `SYMBOL-da4894e8f69e7d48` · **Funkce:** `1497–1500` · **Původní název:** `test_g1_rozpor_je_true_kdyz_dont_use_a_cerstva_data_po_volbe`

**Příprava:** [`_ra`](#symbol-1165539113179357) s výchozími vstupy.

**Požadovaný assert contract:** [`derive_receiving_anyway`](../backend/stavy-zdroju-api.md#symbol-9ebc7e7a65ce6360) vrátí `True`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-934138cdbdcb5bca"></a>
#### 75. Data starší než volba rozpor nespustí

**ID:** `SYMBOL-934138cdbdcb5bca` · **Funkce:** `1503–1515` · **Původní název:** `test_g1_dont_use_s_daty_STARSIMI_nez_volba_nezajeci_hned_po_klepnuti`

**Příprava:** [`_ra`](#symbol-1165539113179357).

**Požadovaný assert contract:** Volba teď a kotva před 3 min dá `False`; kotva ve stejném okamžiku jako volba `False`; o sekundu novější kotva `True`.

**Meze:** Komentář: hranice je ostrá, bez ochranné lhůty. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-0d08f9cbc2af9e40"></a>
#### 76. Stará data po volbě rozpor nespustí

**ID:** `SYMBOL-0d08f9cbc2af9e40` · **Funkce:** `1518–1523` · **Původní název:** `test_g1_dont_use_s_daty_po_volbe_ale_STARYMI_je_false`

**Příprava:** [`_ra`](#symbol-1165539113179357).

**Požadovaný assert contract:** `stale` `True` i `None` dá `False`.

**Meze:** Dvě hodnoty. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-83b1f84bc0370b23"></a>
#### 77. Rozpor: `pause` se chová jako `dont_use`

**ID:** `SYMBOL-83b1f84bc0370b23` · **Funkce:** `1526–1538` · **Původní název:** `test_g1_pause_se_chova_presne_jako_dont_use`

**Příprava:** [`_ra`](#symbol-1165539113179357) pro pět sad podmínek.

**Požadovaný assert contract:** Pro sady rozpor, data před volbou, stará data, bez kotvy a bez volby je výsledek pro `pause` stejný jako pro `dont_use`; `pause` s výchozími vstupy dá `True`.

**Meze:** Pět sad. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-846b8355ec78769b"></a>
#### 78. U `use`, bez záměru a u neznámého záměru rozpor není

**ID:** `SYMBOL-846b8355ec78769b` · **Funkce:** `1541–1547` · **Původní název:** `test_g1_use_a_none_jsou_vzdy_false`

**Příprava:** [`_ra`](#symbol-1165539113179357).

**Požadovaný assert contract:** `use`, `None` i `nesmysl` dají `False`.

**Meze:** Tři hodnoty. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-19ac3208ed4dc54d"></a>
#### 79. Bez kotvy nebo volby rozpor není a naivní čas je UTC

**ID:** `SYMBOL-19ac3208ed4dc54d` · **Funkce:** `1550–1561` · **Původní název:** `test_g1_bez_kotvy_nebo_bez_volby_je_false_a_nikdy_nepadne`

**Příprava:** [`_ra`](#symbol-1165539113179357).

**Požadovaný assert contract:** Chybějící kotva, volba nebo obojí dá `False`; naivní časy se berou jako UTC: tři kombinace s novější kotvou dají `True`, obrácená dá `False`.

**Meze:** Bez výjimky; typ výjimky se nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-430c9379231669a5"></a>
#### 80. Záměry bez hlídání jsou `dont_use` a `pause`

**ID:** `SYMBOL-430c9379231669a5` · **Funkce:** `1564–1567` · **Původní název:** `test_g1_non_watch_intents_jsou_presne_dont_use_a_pause`

**Příprava:** Bez DB.

**Požadovaný assert contract:** `ds._NON_WATCH_INTENTS` je `("dont_use", "pause")`.

**Meze:** Jen hodnota konstanty. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-e7b15e35ad9e31e1"></a>
#### 81. Rozpor v odpovědi vyplní čas posledních dat a stav nezmění

**ID:** `SYMBOL-e7b15e35ad9e31e1` · **Funkce:** `1580–1604` · **Dekorátor:** ř. 1578–1579 · **Původní název:** `test_g1_odpoved_rozpor_vyplni_last_data_at_a_state_zustava`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); parametrizace `(intent, expected_state)`: (`dont_use`, `not_used`) a (`pause`, `paused`), 2 instance; vlastnictví [`_ownership_garmin`](#symbol-a8bca7b257522089), řádek s volbou před 2 h a verdikt s kotvou před 3 min.

**Požadovaný assert contract:** Garmin má očekávaný stav, `receiving_anyway` `True`, `last_data_at` rovné kotvě, `hint` `None`, daný záměr a `connected` `True`; čerstvost se počítala; Oura a Health Connect mají `receiving_anyway` `False`.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-20b0a85249fea190"></a>
#### 82. Hned po klepnutí rozpor není

**ID:** `SYMBOL-20b0a85249fea190` · **Funkce:** `1608–1621` · **Dekorátor:** ř. 1607 · **Původní název:** `test_g1_odpoved_hned_po_klepnuti_je_false_a_last_data_at_null`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); volba v `_NOW`, kotva před 3 min.

**Požadovaný assert contract:** Garmin má `not_used`, `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-8ae025434f5c754c"></a>
#### 83. Stará data po volbě rozpor v odpovědi nespustí

**ID:** `SYMBOL-8ae025434f5c754c` · **Funkce:** `1625–1636` · **Dekorátor:** ř. 1624 · **Původní název:** `test_g1_odpoved_stara_data_po_volbe_je_false`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); `pause` od `wizard` před 3 dny a stará kotva před 2 dny.

**Požadovaný assert contract:** Garmin má `paused`, `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-71dc7b9e9411b7f0"></a>
#### 84. U `use` a bez záměru je rozpor vždy nepravdivý

**ID:** `SYMBOL-71dc7b9e9411b7f0` · **Funkce:** `1640–1654` · **Dekorátor:** ř. 1639 · **Původní název:** `test_g1_odpoved_use_a_bez_zameru_je_vzdy_false`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); smyčka přes `use` (s řádkem) a bez záměru, čerstvá kotva.

**Požadovaný assert contract:** V obou průchodech má Garmin `ok`, `receiving_anyway` `False` a `last_data_at` rovné kotvě.

**Meze:** Dvě kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-c896d319ba5f8e90"></a>
#### 85. U `dont_use` bez tokenu se kotva počítá

**ID:** `SYMBOL-c896d319ba5f8e90` · **Funkce:** `1658–1674` · **Dekorátor:** ř. 1657 · **Původní název:** `test_g1_odpoved_dont_use_bez_tokenu_se_kotva_pocita_a_bez_dat_je_false`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); Garmin nepřipojený s `dont_use`, verdikt bez dat.

**Požadovaný assert contract:** Čerstvost se pro Garmin počítala; stav je `not_used`, `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-80d9cdde40e94499"></a>
#### 86. Selhaná kotva u `dont_use` nezpůsobí pád

**ID:** `SYMBOL-80d9cdde40e94499` · **Funkce:** `1678–1690` · **Dekorátor:** ř. 1677 · **Původní název:** `test_g1_odpoved_selhana_kotva_u_dont_use_je_false_ne_pad`

**Příprava:** Vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); verdikt `(None, None, None)`.

**Požadovaný assert contract:** Garmin má `not_used`, `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Docstring: ne 500 a ne `unknown`. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-2ff38ff6e1f5cd0f"></a>
#### 87. Výjimka ve výpočtu rozporu nezpůsobí pád

**ID:** `SYMBOL-2ff38ff6e1f5cd0f` · **Funkce:** `1694–1710` · **Dekorátor:** ř. 1693 · **Původní název:** `test_g1_odpoved_vyjimka_ve_vypoctu_rozporu_je_false_ne_pad`

**Příprava:** `monkeypatch` nahradí [`derive_receiving_anyway`](../backend/stavy-zdroju-api.md#symbol-9ebc7e7a65ce6360) vnořenou funkcí [`test_g1_odpoved_vyjimka_ve_vypoctu_rozporu_je_false_ne_pad._boom`](#symbol-454d78f15f74fdd2); vstupy routeru podstrčí [`_stub_build`](#symbol-8b7848d1c71bd085) (`monkeypatch`); vlastnictví [`_ownership_garmin`](#symbol-a8bca7b257522089) s `dont_use`, řádek Garmin `dont_use` od uživatele před 2 h a verdikt (`True`, `False`, kotva před 3 min).

**Požadovaný assert contract:** Sestavení nespadne: Garmin má `not_used`, `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Docstring zmiňuje i log; ten test nekontroluje. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-66b2469e5989a12f"></a>
#### 88. Pole rozporu je `bool` s výchozím `False`

**ID:** `SYMBOL-66b2469e5989a12f` · **Funkce:** `1713–1719` · **Původní název:** `test_g1_schema_receiving_anyway_je_bool_s_defaultem_false`

**Příprava:** Import `schemas.data_sources` uvnitř případu.

**Požadovaný assert contract:** Pole `receiving_anyway` schématu `DataSourceOut` má anotaci `bool` a výchozí hodnotu `False`.

**Meze:** Jen schéma. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-ea1c84b7b24a9b37"></a>
#### 89. Skutečný PUT hned po klepnutí rozpor nehlásí

**ID:** `SYMBOL-ea1c84b7b24a9b37` · **Funkce:** `1739–1758` · **Dekorátor:** ř. 1737–1738 · **Původní název:** `test_g1_db_hned_po_klepnuti_na_nepouzivam_zadny_rozpor`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f).

**Požadovaný assert contract:** PUT Garmin `dont_use` vrátí 200; `updated_at` je novější než vzorek (předpoklad testu); Garmin má `not_used`, `receiving_anyway` `False` a `last_data_at` `None`; GET vrátí stejnou trojici.

**Meze:** Běh vyžaduje testovací Postgres; zde nespuštěno. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-96919c8b3dbc4bb3"></a>
#### 90. Čerstvá data po volbě hlásí rozpor, ale zdroj se hlídačům nevrátí

**ID:** `SYMBOL-96919c8b3dbc4bb3` · **Funkce:** `1764–1801` · **Dekorátor:** ř. 1761–1763 · **Původní název:** `test_g1_db_cerstva_data_po_volbe_hlasi_rozpor_ale_nevraci_zdroj_hlidacum`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f) (Garmin token před 200 dny, vzorek před 3 min, jeden denní řádek); tři čtenáře čte [`_read_three`](#symbol-4c671822d984c461); parametrizace `(intent, expected_state)` (2 instance); po PUT posune [`_set_intent_updated_at`](#symbol-9e40e51166cdd3ee) volbu o 3 h zpět.

**Požadovaný assert contract:** GET: Garmin má očekávaný stav, `receiving_anyway` `True`, `last_data_at` rovné vzorku a novější než `updated_at`, `hint` `None`, daný záměr a `connected` `True`; tři čtenáři: čerstvost a coverage prázdné, přehled Garmin `not_used`, `watch` `False`, bez rady, prázdné `connected_no_data` a souhrn `_SUMMARY_NOTHING`; registr dál hlásí `watch` `False`.

**Meze:** Docstring ho označuje za hlavní test G1. Vazba: [CALC-SOURCE-FRESHNESS-API](../../technika/statistiky-signaly-trendy.md), [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-f43cea938057db47"></a>
#### 91. Stará data po volbě v DB rozpor nehlásí

**ID:** `SYMBOL-f43cea938057db47` · **Funkce:** `1806–1831` · **Dekorátor:** ř. 1804–1805 · **Původní název:** `test_g1_db_stara_data_po_volbe_zadny_rozpor`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f); volba posunutá o 6 h zpět ([`_set_intent_updated_at`](#symbol-9e40e51166cdd3ee)) a jediný vzorek posunutý příkazem `UPDATE` o `_GARMIN_STALE_AFTER` a 30 min do minulosti.

**Požadovaný assert contract:** PUT Garmin `dont_use` vrátí 200; vzorek je novější než volba (předpoklad testu); Garmin má `not_used`, `receiving_anyway` `False` a `last_data_at` `None`.

**Meze:** Docstring uvádí práh 90 min; test ho bere z registru. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-f0fec1c779d83864"></a>
#### 92. Skutečný PUT `use` s čerstvými daty rozpor nehlásí

**ID:** `SYMBOL-f0fec1c779d83864` · **Funkce:** `1836–1849` · **Dekorátor:** ř. 1834–1835 · **Původní název:** `test_g1_db_use_s_cerstvymi_daty_je_false_a_ostatni_zdroje_taky`

**Příprava:** Značka `db`; fixture `client`, `db`, `auth_headers` a [`garmin_user_with_data`](#symbol-ea58bed899e3e54f).

**Požadovaný assert contract:** PUT Garmin `use` vrátí 200; Garmin má `ok`, `receiving_anyway` `False` a vyplněné `last_data_at`; Oura a Health Connect mají `receiving_anyway` `False`.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

<a id="symbol-a6ce88d62ecfb431"></a>
#### 93. Čerstvý uživatel bez řádků má rozpor všude nepravdivý

**ID:** `SYMBOL-a6ce88d62ecfb431` · **Funkce:** `1854–1862` · **Dekorátor:** ř. 1852–1853 · **Původní název:** `test_g1_db_cerstvy_uzivatel_bez_radku_ma_vsude_false`

**Příprava:** Značka `db`; fixture `client`, `db`, `test_user` a `auth_headers` z conftestu (Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).).

**Požadovaný assert contract:** GET vrátí 200 a u každého zdroje je `receiving_anyway` přesně `False`.

**Meze:** Běh vyžaduje testovací Postgres; zde nespuštěno. Vazba: bez CALC karty (případ kontroluje záměr, stav nebo kontrakt wearable zdroje, ne výpočet z naměřených dat).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-data-sources-2026-09-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_data_sources_2026_09_09.py` · **Umístění:** `1–1867` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje vlnu tří stavů wearables (A1 až A4), pravidla psaní testů (přesné hodnoty, `is True` a `is False`) a skupiny 1–8. Importuje `os`, `re`, `asynccontextmanager`, `datetime`, `timedelta`, `timezone`, `Path`, `SimpleNamespace`, `pytest`, `pytest_asyncio`, z `sqlalchemy` `CheckConstraint`, `func` a `select`, model `User`, `INTENT_VALUES`, `SET_BY_VALUES` a `UserDataSource`, router `data_sources` jako `ds`, registr jako `wsr`, `OWNED_TABLES`, `SCOPE_USER_ID` a `hash_password`; uprostřed souboru `proactive_alerts_service` jako `pas`, modely Garmin dat a `DeviceToken` a `update` jako `_sa_update`. Konstanty `_BACKEND_DIR` a `_MIGRATION_0081` a výše uvedené nemají vlastní identitu. Nemá `pytestmark`; 46 asynchronních případů má `@pytest.mark.asyncio`, 23 z nich `@pytest.mark.db`; pět případů je parametrizovaných (3, 6, 3, 2 a 2 instance).

<a id="symbol-9d7fbd13b7ccf6f6"></a>
#### `_ago`

**ID:** `SYMBOL-9d7fbd13b7ccf6f6` · **Umístění:** `85–86` · **Role:** pomocná definice

Pojmenované argumenty pro `timedelta`; vrátí `_NOW` mínus tento interval. Podle výskytu jména ve zdroji ho používá 19 z 93 případů modulu (č. 7, 24, 26, 33, 35, 36, 38, 39, 72, 75, 77, 79, 81, 82, 83, 84, 85, 86, 87); dále helpery [`_overview`](#symbol-58fded69674da535), [`_ownership_garmin`](#symbol-a8bca7b257522089), [`_ra`](#symbol-1165539113179357), [`_state`](#symbol-258abca376bc8a08).

<a id="symbol-42c90a5918008d87"></a>
#### `_Result`

**ID:** `SYMBOL-42c90a5918008d87` · **Umístění:** `94–106` · **Role:** pomocná definice

Atrapa výsledku dotazu s řádky a skalárem. Podle výskytu jména ve zdroji ho používají 4 z 93 případů modulu (č. 7, 43, 44, 71).

<a id="symbol-f60c07ccac88f51e"></a>
#### `_Result.__init__` (vnořená funkce)

**ID:** `SYMBOL-f60c07ccac88f51e` · **Umístění:** `95–97` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-42c90a5918008d87)

Uloží `rows` (bez zadání prázdný seznam) a `scalar`.

<a id="symbol-2a182dfec589232a"></a>
#### `_Result.scalars` (vnořená funkce)

**ID:** `SYMBOL-2a182dfec589232a` · **Umístění:** `99–100` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-42c90a5918008d87)

Vrátí sebe (pro řetězení `scalars().all()`).

<a id="symbol-aa9c6b4d86d4a2f3"></a>
#### `_Result.all` (vnořená funkce)

**ID:** `SYMBOL-aa9c6b4d86d4a2f3` · **Umístění:** `102–103` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-42c90a5918008d87)

Vrátí uložené řádky.

<a id="symbol-a7e1b9b9252d1a76"></a>
#### `_Result.scalar` (vnořená funkce)

**ID:** `SYMBOL-a7e1b9b9252d1a76` · **Umístění:** `105–106` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-42c90a5918008d87)

Vrátí uložený skalár.

<a id="symbol-7badddf63f0390ab"></a>
#### `_QueueDb`

**ID:** `SYMBOL-7badddf63f0390ab` · **Umístění:** `109–132` · **Role:** pomocná definice

Falešná session, která odpovídá z fronty v pořadí dotazů; položka typu výjimka znamená spadlý dotaz. Počítá dotazy a vstupy do savepointu. Podle výskytu jména ve zdroji ho používají 4 z 93 případů modulu (č. 7, 43, 44, 71); dále z něj dědí třída [`_BoomDb`](#symbol-e0fe08462c4536cf).

<a id="symbol-c400c299032ca386"></a>
#### `_QueueDb.__init__` (vnořená funkce)

**ID:** `SYMBOL-c400c299032ca386` · **Umístění:** `112–115` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb`](#symbol-7badddf63f0390ab)

Zkopíruje frontu výsledků a nastaví `calls` a `nested_enters` na 0.

<a id="symbol-5efbf55b1d995fa1"></a>
#### `_QueueDb.execute` (vnořená funkce)

**ID:** `SYMBOL-5efbf55b1d995fa1` · **Umístění:** `117–124` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb`](#symbol-7badddf63f0390ab)

Zvýší `calls`; při prázdné frontě vyhodí `RuntimeError` (kód se ptá víckrát, než test čekal), jinak vyjme první položku a výjimku vyhodí, jiný objekt vrátí.

<a id="symbol-fc6c3c4d767b4465"></a>
#### `_QueueDb.begin_nested` (vnořená funkce)

**ID:** `SYMBOL-fc6c3c4d767b4465` · **Umístění:** `126–132` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb`](#symbol-7badddf63f0390ab)

Vrátí asynchronní kontextový manažer z vnořené funkce [`_QueueDb.begin_nested._cm`](#symbol-9cef7adfbfc488ca).

<a id="symbol-9cef7adfbfc488ca"></a>
#### `_QueueDb.begin_nested._cm` (vnořená funkce)

**ID:** `SYMBOL-9cef7adfbfc488ca` · **Umístění:** `128–130` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb.begin_nested`](#symbol-fc6c3c4d767b4465)

Asynchronní kontextový manažer (`asynccontextmanager`): zvýší `nested_enters` své session a jednou předá řízení.

<a id="symbol-e0fe08462c4536cf"></a>
#### `_BoomDb`

**ID:** `SYMBOL-e0fe08462c4536cf` · **Umístění:** `135–140` · **Role:** pomocná definice

Podtřída [`_QueueDb`](#symbol-7badddf63f0390ab), jejíž dotaz vždy spadne (simulace neexistující tabulky). Podle výskytu jména ve zdroji ho používají 2 z 93 případů modulu (č. 41, 71).

<a id="symbol-e792d5cf7bf9790a"></a>
#### `_BoomDb.execute` (vnořená funkce)

**ID:** `SYMBOL-e792d5cf7bf9790a` · **Umístění:** `138–140` · **Role:** pomocná definice · **Vlastník:** [`_BoomDb`](#symbol-e0fe08462c4536cf)

Zvýší `calls` a vyhodí `RuntimeError` s textem, že relace `user_data_sources` neexistuje.

<a id="symbol-794eb7039aed0160"></a>
#### `_NoNestedBoomDb`

**ID:** `SYMBOL-794eb7039aed0160` · **Umístění:** `143–148` · **Role:** pomocná definice

Session bez `begin_nested`, jejíž dotaz spadne. Podle výskytu jména ve zdroji ho používá 1 z 93 případů modulu (č. 42).

<a id="symbol-6072ebb2c0532ab4"></a>
#### `_NoNestedBoomDb.execute` (vnořená funkce)

**ID:** `SYMBOL-6072ebb2c0532ab4` · **Umístění:** `147–148` · **Role:** pomocná definice · **Vlastník:** [`_NoNestedBoomDb`](#symbol-794eb7039aed0160)

Vyhodí `RuntimeError` s textem „db down“.

<a id="symbol-d4cc4793b2fed9d7"></a>
#### `_MustNotTouchDb`

**ID:** `SYMBOL-d4cc4793b2fed9d7` · **Umístění:** `151–155` · **Role:** pomocná definice

Session, na kterou se nesmí sáhnout. Podle výskytu jména ve zdroji ho používají 4 z 93 případů modulu (č. 12, 13, 14, 71).

<a id="symbol-108d3cf95eb19ed8"></a>
#### `_MustNotTouchDb.execute` (vnořená funkce)

**ID:** `SYMBOL-108d3cf95eb19ed8` · **Umístění:** `154–155` · **Role:** pomocná definice · **Vlastník:** [`_MustNotTouchDb`](#symbol-d4cc4793b2fed9d7)

Vyhodí `AssertionError`: validace měla odmítnout vstup dřív, než se sáhne na DB.

<a id="symbol-b2c60aad09b9a0fe"></a>
#### `_values_from_check`

**ID:** `SYMBOL-b2c60aad09b9a0fe` · **Umístění:** `295–299` · **Role:** pomocná definice

Vstupy: text a jméno sloupce. Regulárním výrazem najde `sloupec IN (…)` (jinak `assert` selže) a vrátí n-tici hodnot v apostrofech. Podle výskytu jména ve zdroji ho používají 2 z 93 případů modulu (č. 16, 18).

<a id="symbol-258abca376bc8a08"></a>
#### `_state`

**ID:** `SYMBOL-258abca376bc8a08` · **Umístění:** `374–379` · **Role:** pomocná definice

Pojmenované argumenty přepisují výchozí vstupy (bez záměru, připojeno, `since` před 30 dny, data někdy přišla, nejsou stará, čas `_NOW`); vrátí výsledek [`derive_state`](../backend/stavy-zdroju-api.md#symbol-79d4cde3575a637e). Podle výskytu jména ve zdroji ho používá 11 z 93 případů modulu (č. 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32).

<a id="symbol-fdc8da06881492af"></a>
#### `_RowStub`

**ID:** `SYMBOL-fdc8da06881492af` · **Umístění:** `483–484` · **Role:** pomocná definice

Prázdná podtřída `SimpleNamespace` jako řádek záměru (`intent`, `set_by`, `updated_at`). Podle výskytu jména ve zdroji ho používá 10 z 93 případů modulu (č. 35, 36, 72, 81, 82, 83, 84, 85, 86, 87).

<a id="symbol-8b7848d1c71bd085"></a>
#### `_stub_build`

**ID:** `SYMBOL-8b7848d1c71bd085` · **Umístění:** `487–514` · **Role:** pomocná definice

Vstupy: `monkeypatch` a pojmenované `ownership`, `rows` a `verdicts`. Přes `monkeypatch` nahradí [`user_wearable_sources`](../backend/registr-wearables.md#symbol-12d9b7a44e3cec24), `ds._intent_rows` a `ds._freshness_verdict` vnořenými funkcemi a vrátí dvojici: asynchronní funkci [`_stub_build._run`](#symbol-a7fdc11e319f314a) a seznam klíčů, pro které se čerstvost počítala. Podle výskytu jména ve zdroji ho používá 14 z 93 případů modulu (č. 34, 35, 36, 37, 38, 39, 72, 81, 82, 83, 84, 85, 86, 87).

<a id="symbol-931a043eb2b25046"></a>
#### `_stub_build._own` (vnořená funkce)

**ID:** `SYMBOL-931a043eb2b25046` · **Umístění:** `492–493` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-8b7848d1c71bd085)

Náhrada `user_wearable_sources`: ignoruje argumenty a vrátí `ownership`.

<a id="symbol-9da62ea1eee2e214"></a>
#### `_stub_build._rows` (vnořená funkce)

**ID:** `SYMBOL-9da62ea1eee2e214` · **Umístění:** `495–496` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-8b7848d1c71bd085)

Náhrada [`_intent_rows`](../backend/stavy-zdroju-api.md#symbol-26115525a42681ab): vrátí `rows`.

<a id="symbol-af872e00a382f296"></a>
#### `_stub_build._verdict` (vnořená funkce)

**ID:** `SYMBOL-af872e00a382f296` · **Umístění:** `498–504` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-8b7848d1c71bd085)

Náhrada [`_freshness_verdict`](../backend/stavy-zdroju-api.md#symbol-9c417f6a38e7a931): zapíše klíč zdroje do seznamu volání a vrátí verdikt z `verdicts` (bez záznamu dvojici `None`); dvojici doplní o `None` jako kotvu `last_data_at`, trojici vrátí beze změny.

<a id="symbol-a7fdc11e319f314a"></a>
#### `_stub_build._run` (vnořená funkce)

**ID:** `SYMBOL-a7fdc11e319f314a` · **Umístění:** `510–512` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-8b7848d1c71bd085)

Zavolá [`_build_response`](../backend/stavy-zdroju-api.md#symbol-1074e5e0deee1999) s obecným objektem místo session a uživatelem 1; vrátí slovník zdrojů podle klíče a seznam klíčů v pořadí odpovědi.

<a id="symbol-2e0fd5ea4a75abe1"></a>
#### `_own`

**ID:** `SYMBOL-2e0fd5ea4a75abe1` · **Umístění:** `517–520` · **Role:** pomocná definice

Vstupy: klíč, `connected` a volitelně `since` a `intent`. Vrátí [`SourceOwnership`](../backend/registr-wearables.md#symbol-7fffe6e9b92d75b5) s popiskem z registru a `watch` z [`watch_from_intent`](../backend/registr-wearables.md#symbol-9697227ac08acb69). Podle výskytu jména ve zdroji ho používá 9 z 93 případů modulu (č. 34, 35, 36, 37, 38, 39, 61, 72, 85); dále helpery [`_overview`](#symbol-58fded69674da535), [`_ownership_garmin`](#symbol-a8bca7b257522089).

<a id="symbol-84ed210b34df2d1c"></a>
#### `user_b`

**ID:** `SYMBOL-84ed210b34df2d1c` · **Umístění:** `768–779` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio`) nad `db`: založí druhého aktivního uživatele (ne administrátora) přímo v DB se syntetickým e-mailem, jménem a hashem hesla `_PW_B` (hodnoty se neopisují), `flush` a vrátí ho. Jménem ji žádá případ 59. Používá ji i fixture [`headers_b`](#symbol-071757f8f230a856).

<a id="symbol-071757f8f230a856"></a>
#### `headers_b`

**ID:** `SYMBOL-071757f8f230a856` · **Umístění:** `783–788` · **Role:** pomocná definice

Asynchronní fixture nad `client` a [`user_b`](#symbol-84ed210b34df2d1c): přihlásí se na `/api/v1/auth/login` e-mailem a heslem B, `assert` ověří stav 200 a vrátí hlavičku `Authorization` s tokenem Bearer. Jménem ji žádá případ 59.

<a id="symbol-7f740d0666aef5d3"></a>
#### `_by_key`

**ID:** `SYMBOL-7f740d0666aef5d3` · **Umístění:** `791–792` · **Role:** pomocná definice

Vstup: tělo odpovědi. Vrátí slovník zdrojů podle `key`. Podle výskytu jména ve zdroji ho používá 13 z 93 případů modulu (č. 48, 50, 51, 52, 53, 57, 59, 68, 73, 89, 90, 91, 92).

<a id="symbol-88df41637603bc5e"></a>
#### `_rows_for`

**ID:** `SYMBOL-88df41637603bc5e` · **Umístění:** `795–799` · **Role:** pomocná definice

Vstupy: session a uživatel. Vybere řádky [`UserDataSource`](../backend/modely.md#symbol-8f8d62b3c3e4e210) uživatele a vrátí slovník podle `source_key`. Podle výskytu jména ve zdroji ho používá 11 z 93 případů modulu (č. 48, 50, 51, 53, 54, 55, 56, 57, 59, 67, 69).

<a id="symbol-58fded69674da535"></a>
#### `_overview`

**ID:** `SYMBOL-58fded69674da535` · **Umístění:** `1096–1103` · **Role:** pomocná definice

Pojmenované vstupy pro Garmin (záměr, `connected`, počet dnů dat). Zavolá [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46) s Ourou nepřipojenou, Garminem (token před 200 dny) a Health Connect `None` a s počtem dnů jen pro Garmin. Podle výskytu jména ve zdroji ho používá 5 z 93 případů modulu (č. 62, 63, 64, 65, 66).

<a id="symbol-ea58bed899e3e54f"></a>
#### `garmin_user_with_data`

**ID:** `SYMBOL-ea58bed899e3e54f` · **Umístění:** `1187–1203` · **Role:** pomocná definice

Asynchronní fixture nad `db` a `test_user`: přidá aktivní Garmin token založený před 200 dny (syntetický identifikátor), minutový vzorek tepu před 3 minutami a jeden denní řádek s 1 000 kroky na dnešní místní datum (Praha), `flush` a vrátí `SimpleNamespace` s ID uživatele, časem tokenu a vzorku. Docstring: bez záměru coverage hlásí mezeru a potřebu pozornosti. Jménem ji žádají případy 67, 68, 69, 70, 73, 89, 90, 91 a 92.

<a id="symbol-4c671822d984c461"></a>
#### `_read_three`

**ID:** `SYMBOL-4c671822d984c461` · **Umístění:** `1206–1218` · **Role:** pomocná definice

Vstupy: klient, session, hlavičky a uživatel. Přečte tři čtenáře: endpoint `/api/v1/statistics/source-freshness` (`assert` stavu 200), [`compute_wearables_coverage`](../backend/proaktivni-signaly.md#symbol-fbb222475e44ddb1) a [`build_report_overview`](../backend/registr-wearables.md#symbol-4cfacc07c81eb903) za období −60 až −30 dní; vrátí slovník `fresh`, `cov`, `ov` a `ov_by_key`. Podle výskytu jména ve zdroji ho používá 5 z 93 případů modulu (č. 67, 68, 69, 70, 90).

<a id="symbol-1165539113179357"></a>
#### `_ra`

**ID:** `SYMBOL-1165539113179357` · **Umístění:** `1488–1494` · **Role:** pomocná definice

Pojmenované argumenty přepisují výchozí rozpor (`dont_use`, volba před hodinou, kotva před 3 min, data nejsou stará); vrátí výsledek [`derive_receiving_anyway`](../backend/stavy-zdroju-api.md#symbol-9ebc7e7a65ce6360). Podle výskytu jména ve zdroji ho používá 6 z 93 případů modulu (č. 74, 75, 76, 77, 78, 79).

<a id="symbol-a8bca7b257522089"></a>
#### `_ownership_garmin`

**ID:** `SYMBOL-a8bca7b257522089` · **Umístění:** `1572–1575` · **Role:** pomocná definice

Vstup: záměr. Vrátí vlastnictví s Ourou nepřipojenou, Garminem připojeným před 200 dny se zadaným záměrem a Health Connect `None`. Podle výskytu jména ve zdroji ho používá 6 z 93 případů modulu (č. 81, 82, 83, 84, 86, 87).

<a id="symbol-9e40e51166cdd3ee"></a>
#### `_set_intent_updated_at`

**ID:** `SYMBOL-9e40e51166cdd3ee` · **Umístění:** `1724–1734` · **Role:** pomocná definice

Vstupy: session, uživatel, klíč a čas. Příkazem `UPDATE` mimo ORM přepíše `updated_at` záměru, zavolá `flush` a `expire_all` (docstring: jinak by sdílená session vrátila starý objekt). Podle výskytu jména ve zdroji ho používají 2 z 93 případů modulu (č. 90, 91).

<a id="symbol-fa80bf90c2e8e9a9"></a>
#### `test_w1_pause_se_chova_ve_trech_ctenarich_stejne_jako_dont_use._set` (vnořená funkce)

**ID:** `SYMBOL-fa80bf90c2e8e9a9` · **Umístění:** `1315–1324` · **Role:** pomocná definice · **Vlastník:** [případ 6.69 `test_w1_pause_se_chova_ve_trech_ctenarich_stejne_jako_dont_use`](#symbol-00140d1de9dfb656)

Vstup: záměr. Zapíše ho přes PUT (`assert` stavu 200), zavolá `db.expire_all()`, přečte tři čtenáře přes [`_read_three`](#symbol-4c671822d984c461), ze zdrojů přehledu odstraní `intent`, zahodí `ov_by_key` a vrátí výsledek.

<a id="symbol-454d78f15f74fdd2"></a>
#### `test_g1_odpoved_vyjimka_ve_vypoctu_rozporu_je_false_ne_pad._boom` (vnořená funkce)

**ID:** `SYMBOL-454d78f15f74fdd2` · **Umístění:** `1697–1698` · **Role:** pomocná definice · **Vlastník:** [případ 6.87 `test_g1_odpoved_vyjimka_ve_vypoctu_rozporu_je_false_ne_pad`](#symbol-2ff38ff6e1f5cd0f)

Pojmenované argumenty ignoruje a vyhodí `RuntimeError` (simulovaná chyba výpočtu rozporu).

## Modul 7: `test_data_sources_hint_i18n_2026_09_10.py`

**Zdroj:** `backend/tests/test_data_sources_hint_i18n_2026_09_10.py`

Serverový modul (10. 9. 2026) hlídá radu „Co s tím?“ u wearable zdroje ve všech jazycích mobilní aplikace: server vedle české věty `hint` (beze změny) posílá aditivní klíč `hint_key` z [`hint_key_for`](../backend/registr-wearables.md#symbol-2c29d7310a69be9b) a mobil ho překládá z `mobile/lib/l10n/app_{cs,en,sk}.arb` přes `data_source_hint_l10n.dart`. Případy volají [registr wearables](../backend/registr-wearables.md), ARB soubory a zdroj mobilu čtou jako text a sestavují odpověď routeru přes [`_stub_build`](#symbol-798ea82498ef8dad) (vzor modulu 6). ARB klíč skládá [`_arb_key_for`](#symbol-b8e9a491c699d31d), soubory načte [`_load_arb`](#symbol-4ec53676e860bd69) a bez mobilního stromu případy přeskočí [`_require_mobile_tree`](#symbol-125729ebc5549508). Na úrovni modulu nastaví stejné syntetické proměnné prostředí jako modul 6 (neopisují se). Konstanty `MOBILE_LOCALES` (`cs`, `en`, `sk`) a `_NOW` (skutečné „teď“; komentář popisuje opravu z 18. 9. 2026, kdy test s pevným datem zestárl) nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se zde znovu nečetlo ([přijatá reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md)). Asynchronní případy mají `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-e1020faa798811f6"></a>
#### 1. Každý zdroj má klíč rady i českou větu

**ID:** `SYMBOL-e1020faa798811f6` · **Funkce:** `119–130` · **Původní název:** `test_kazdy_zdroj_ma_neprazdny_hint_key_a_ceskou_vetu`

**Příprava:** Registr `wsr.all_sources()`.

**Požadovaný assert contract:** Pro každý zdroj je `reconnect_hint` neprázdný řetězec bez okrajových mezer a [`hint_key_for`](../backend/registr-wearables.md#symbol-2c29d7310a69be9b) vrátí neprázdný řetězec rovný `reconnect_hint_key`.

**Meze:** Obsah vět se nehodnotí. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-7422f72ef30e5260"></a>
#### 2. Klíče rad jsou malými písmeny s podtržítky a unikátní

**ID:** `SYMBOL-7422f72ef30e5260` · **Funkce:** `133–139` · **Původní název:** `test_hint_key_je_snake_case_a_unikatni_pres_registr`

**Příprava:** Registr.

**Požadovaný assert contract:** Každý klíč odpovídá výrazu `[a-z][a-z0-9_]*` a klíče jsou navzájem různé.

**Meze:** Jen tvar klíče. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-223017e6f68778ae"></a>
#### 3. Dnešní klíče rad jsou pevně dané

**ID:** `SYMBOL-223017e6f68778ae` · **Funkce:** `142–150` · **Původní název:** `test_dnesni_klice_jsou_presne_tyto`

**Příprava:** Registr.

**Požadovaný assert contract:** Mapa zdroj na klíč je přesně `oura`: `oura_open_app`, `garmin`: `garmin_check_widget` a `health_connect`: `health_connect_pull_refresh`.

**Meze:** Docstring: klíč se po vydání nepřejmenovává. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-de7e703eb68f9aa6"></a>
#### 4. Zdroj bez klíče dostane náhradní klíč

**ID:** `SYMBOL-de7e703eb68f9aa6` · **Funkce:** `153–172` · **Původní název:** `test_hint_key_for_bez_klice_odvodi_srozumitelny_fallback_nikdy_prazdny`

**Příprava:** Tři atrapy `SimpleNamespace` s klíčem `whoop` a prázdným, mezerovým a `None` klíčem rady; skutečný [`WearableSourceSpec`](../backend/registr-wearables.md#symbol-3d94447015d05b80) bez klíče rady s detekcí a počítáním dnů Health Connect.

**Požadovaný assert contract:** U atrap vrátí [`hint_key_for`](../backend/registr-wearables.md#symbol-2c29d7310a69be9b) `whoop_reconnect`; skutečný spec má `reconnect_hint_key` prázdný a dá také `whoop_reconnect`.

**Meze:** Jen jeden klíč zdroje. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-c1a3b1f6b7bc1821"></a>
#### 5. Každý zdroj má text rady v jazyce mobilu

**ID:** `SYMBOL-c1a3b1f6b7bc1821` · **Funkce:** `180–194` · **Dekorátor:** ř. 179 · **Původní název:** `test_kazdy_zdroj_ma_text_rady_v_jazyce`

**Příprava:** Parametrizace `locale` `cs`, `en` a `sk` (3 instance); ARB z [`_load_arb`](#symbol-4ec53676e860bd69).

**Požadovaný assert contract:** Pro každý zdroj je klíč z [`_arb_key_for`](#symbol-b8e9a491c699d31d) v ARB a jeho hodnota je neprázdný řetězec bez znaků `{` a `}`.

**Meze:** Bez mobilního stromu se případ přeskočí; chybějící ARB je chyba. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-6f0be0890b7628a9"></a>
#### 6. Anglický a slovenský text nejsou kopie češtiny

**ID:** `SYMBOL-6f0be0890b7628a9` · **Funkce:** `197–204` · **Původní název:** `test_en_a_sk_nejsou_zkopirovana_cestina`

**Příprava:** ARB tří jazyků z [`_load_arb`](#symbol-4ec53676e860bd69).

**Požadovaný assert contract:** Pro každý zdroj jsou tři jazykové texty navzájem různé.

**Meze:** Kvalitu překladu test nehodnotí. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-4ca9f478a3b848b8"></a>
#### 7. Česká věta v ARB je přesně věta z registru

**ID:** `SYMBOL-4ca9f478a3b848b8` · **Funkce:** `207–212` · **Původní název:** `test_ceska_veta_v_arb_je_presne_veta_z_registru`

**Příprava:** Český ARB z [`_load_arb`](#symbol-4ec53676e860bd69).

**Požadovaný assert contract:** Pro každý zdroj se český text pod klíčem z [`_arb_key_for`](#symbol-b8e9a491c699d31d) rovná `reconnect_hint`.

**Meze:** Bez mobilního stromu se případ přeskočí. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-b008529a443eb1c3"></a>
#### 8. Mobil mapuje každý klíč na getter ARB

**ID:** `SYMBOL-b008529a443eb1c3` · **Funkce:** `215–226` · **Původní název:** `test_mobil_kazdy_hint_key_opravdu_mapuje_na_arb_getter`

**Příprava:** Po [`_require_mobile_tree`](#symbol-125729ebc5549508) čte `mobile/lib/presentation/pages/health/data_source_hint_l10n.dart`.

**Požadovaný assert contract:** Soubor existuje a pro každý klíč obsahuje větev `case 'klíč':` a volání `l10n.` s getterem z [`_arb_key_for`](#symbol-b8e9a491c699d31d).

**Meze:** Textová kontrola zdroje mobilu, ne běh aplikace. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-8b1e3e33758c1bcb"></a>
#### 9. Stavy `stale` a `never_arrived` dostanou větu i klíč

**ID:** `SYMBOL-8b1e3e33758c1bcb` · **Funkce:** `268–282` · **Dekorátor:** ř. 267 · **Původní název:** `test_stale_a_never_arrived_dostanou_hint_i_hint_key_spolu`

**Příprava:** Odpověď přes [`_stub_build`](#symbol-798ea82498ef8dad) s [`_all_three`](#symbol-1c4295d91cfcd19b): Oura se starými daty, Garmin bez dat (oba připojené před 100 dny).

**Požadovaný assert contract:** Oura má `stale`, `hint` z registru a `hint_key` `oura_open_app`; Garmin `never_arrived`, větu z registru a `garmin_check_widget`.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-9c8ac24f44303787"></a>
#### 10. Klíč rady chybí přesně tam, kde chybí věta

**ID:** `SYMBOL-9c8ac24f44303787` · **Funkce:** `286–324` · **Dekorátor:** ř. 285 · **Původní název:** `test_hint_key_je_none_presne_tam_kde_je_hint_none`

**Příprava:** Dvě sestavení přes [`_stub_build`](#symbol-798ea82498ef8dad).

**Požadovaný assert contract:** V prvním (Oura `ok`, Garmin `pending`, Health Connect `unknown`) mají tři zdroje `hint` i `hint_key` `None`; ve druhém (Oura `dont_use` a Garmin `pause` se starými daty) mají `not_used` a `paused` bez věty i klíče.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-b8580cfaa3a6ac3a"></a>
#### 11. Klíč rady v odpovědi není prázdný řetězec

**ID:** `SYMBOL-b8580cfaa3a6ac3a` · **Funkce:** `328–344` · **Dekorátor:** ř. 327 · **Původní název:** `test_hint_key_nikdy_prazdny_retezec_v_odpovedi`

**Příprava:** Čtyři verdikty (True, True), (True, False), (False, False) a (None, None) pro Ouru i Garmin.

**Požadovaný assert contract:** U každého zdroje je `hint_key` `None` nebo klíč z registru, nikdy prázdný řetězec, a `hint` je `None` právě tehdy, když je `None` `hint_key`.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-c8c7bf13a7fb9394"></a>
#### 12. Starší klient dostane v `hint` totéž co dřív

**ID:** `SYMBOL-c8c7bf13a7fb9394` · **Funkce:** `348–382` · **Dekorátor:** ř. 347 · **Původní název:** `test_starsi_klient_dostane_v_hint_presne_totez_co_pred_zmenou`

**Příprava:** Sestavení přes [`_stub_build`](#symbol-798ea82498ef8dad); Oura se starými daty, Garmin nepřipojený.

**Požadovaný assert contract:** Serializovaná Oura (`model_dump(mode="json")`) obsahuje 11 dosavadních polí a navíc jen `hint_key`; `hint` je přesně česká věta o prstenu Oura (rovná registru), `hint_key` je `oura_open_app` a stav `stale`; Garmin má `not_connected` a `hint` i `hint_key` `None`.

**Meze:** Docstring zmiňuje APK 1.3.0+5; test kontroluje jen tvar a hodnoty JSON. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-49fd925c3d1856b5"></a>
#### 13. Pole klíče rady je volitelné s výchozím `None`

**ID:** `SYMBOL-49fd925c3d1856b5` · **Funkce:** `385–392` · **Původní název:** `test_schema_hint_key_je_aditivni_s_defaultem_none`

**Příprava:** Schéma `DataSourceOut`.

**Požadovaný assert contract:** Objekt `DataSourceOut` s klíčem `oura`, popiskem a stavem `ok` má `hint` i `hint_key` `None`; pole `hint_key` je ve schématu s výchozí hodnotou `None`.

**Meze:** Jen schéma. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

<a id="symbol-fa5326c41c5c0e9b"></a>
#### 14. Věty rad v registru zůstaly beze změny

**ID:** `SYMBOL-fa5326c41c5c0e9b` · **Funkce:** `395–406` · **Původní název:** `test_veta_v_registru_zustala_cesky_a_beze_zmeny`

**Příprava:** Registr.

**Požadovaný assert contract:** Věty `reconnect_hint` Garminu a Health Connect se rovnají přesně dvěma opsaným českým větám (spárované hodinky a widget GlucoBite; zapnutý Health Connect a potažení dolů v „Přehledu dat“).

**Meze:** Docstring: změna věty je změna na třech místech. Vazba: bez CALC karty (případ kontroluje klíč a text rady a jejich překlady, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-data-sources-hint-i18n-2026-09-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_data_sources_hint_i18n_2026_09_10.py` · **Umístění:** `1–411` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje problém české rady u anglicky a slovensky mluvících uživatelů, rozhodnutí „server posílá klíč, mobil překládá“ a čtyři hlídané body. Importuje `json`, `os`, `re`, `datetime`, `timedelta`, `timezone`, `Path`, `SimpleNamespace`, `pytest`, router `data_sources` jako `ds`, `DataSourceOut` a registr jako `wsr`. Konstanty `_BACKEND_DIR`, `_REPO`, `_L10N_DIR`, `_HINT_L10N_DART`, `MOBILE_LOCALES` a `_NOW` nemají vlastní identitu. Nemá `pytestmark`; 4 asynchronní případy mají `@pytest.mark.asyncio`; jeden případ je parametrizovaný (3 instance).

<a id="symbol-b8e9a491c699d31d"></a>
#### `_arb_key_for`

**ID:** `SYMBOL-b8e9a491c699d31d` · **Umístění:** `91–94` · **Role:** pomocná definice

Vstup: klíč rady. Vrátí `dataSourceHint` a části klíče oddělené podtržítkem s velkým prvním písmenem (např. `oura_open_app` na `dataSourceHintOuraOpenApp`). Podle výskytu jména ve zdroji ho používají 4 ze 14 případů modulu (č. 5, 6, 7, 8).

<a id="symbol-125729ebc5549508"></a>
#### `_require_mobile_tree`

**ID:** `SYMBOL-125729ebc5549508` · **Umístění:** `97–103` · **Role:** pomocná definice

Bez vstupu. Když v repozitáři není adresář `mobile/lib`, zavolá `pytest.skip`. Podle výskytu jména ve zdroji ho používá 1 ze 14 případů modulu (č. 8); dále helper [`_load_arb`](#symbol-4ec53676e860bd69).

<a id="symbol-4ec53676e860bd69"></a>
#### `_load_arb`

**ID:** `SYMBOL-4ec53676e860bd69` · **Umístění:** `106–112` · **Role:** pomocná definice

Vstup: jazyk. Po [`_require_mobile_tree`](#symbol-125729ebc5549508) načte `app_{jazyk}.arb` jako JSON; chybějící soubor je `pytest.fail`, ne přeskočení. Podle výskytu jména ve zdroji ho používají 3 ze 14 případů modulu (č. 5, 6, 7).

<a id="symbol-b58cdeece453ded9"></a>
#### `_own`

**ID:** `SYMBOL-b58cdeece453ded9` · **Umístění:** `233–236` · **Role:** pomocná definice

Vstupy: klíč, `connected` a volitelně `since` a `intent`. Vrátí [`SourceOwnership`](../backend/registr-wearables.md#symbol-7fffe6e9b92d75b5) s popiskem z registru a `watch` z [`watch_from_intent`](../backend/registr-wearables.md#symbol-9697227ac08acb69). Podle výskytu jména ve zdroji ho používají 4 ze 14 případů modulu (č. 9, 10, 11, 12); dále helper [`_all_three`](#symbol-1c4295d91cfcd19b).

<a id="symbol-798ea82498ef8dad"></a>
#### `_stub_build`

**ID:** `SYMBOL-798ea82498ef8dad` · **Umístění:** `239–260` · **Role:** pomocná definice

Vstupy: `monkeypatch` a pojmenované `ownership`, `rows` a `verdicts`. Nahradí `user_wearable_sources`, `_intent_rows` a `_freshness_verdict` vnořenými funkcemi a vrátí jen asynchronní funkci [`_stub_build._run`](#symbol-862221dd67d11a8f) (bez seznamu volání čerstvosti). Podle výskytu jména ve zdroji ho používají 4 ze 14 případů modulu (č. 9, 10, 11, 12).

<a id="symbol-1cc447bf24ac6341"></a>
#### `_stub_build._ownership` (vnořená funkce)

**ID:** `SYMBOL-1cc447bf24ac6341` · **Umístění:** `242–243` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-798ea82498ef8dad)

Náhrada [`user_wearable_sources`](../backend/registr-wearables.md#symbol-12d9b7a44e3cec24): vrátí `ownership`.

<a id="symbol-7edba9d2a67438c3"></a>
#### `_stub_build._rows` (vnořená funkce)

**ID:** `SYMBOL-7edba9d2a67438c3` · **Umístění:** `245–246` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-798ea82498ef8dad)

Náhrada [`_intent_rows`](../backend/stavy-zdroju-api.md#symbol-26115525a42681ab): vrátí `rows`.

<a id="symbol-6c0aa4f1857f4912"></a>
#### `_stub_build._verdict` (vnořená funkce)

**ID:** `SYMBOL-6c0aa4f1857f4912` · **Umístění:** `248–250` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-798ea82498ef8dad)

Náhrada [`_freshness_verdict`](../backend/stavy-zdroju-api.md#symbol-9c417f6a38e7a931): vrátí verdikt z `verdicts` (bez záznamu dvojici `None`) a dvojici doplní o `None` jako třetí prvek.

<a id="symbol-862221dd67d11a8f"></a>
#### `_stub_build._run` (vnořená funkce)

**ID:** `SYMBOL-862221dd67d11a8f` · **Umístění:** `256–258` · **Role:** pomocná definice · **Vlastník:** [`_stub_build`](#symbol-798ea82498ef8dad)

Zavolá [`_build_response`](../backend/stavy-zdroju-api.md#symbol-1074e5e0deee1999) s obecným objektem a uživatelem 1 a vrátí slovník zdrojů podle klíče.

<a id="symbol-1c4295d91cfcd19b"></a>
#### `_all_three`

**ID:** `SYMBOL-1c4295d91cfcd19b` · **Umístění:** `263–264` · **Role:** pomocná definice

Vstupy: vlastnictví Oury a Garminu. Doplní Health Connect s `connected` `None` přes [`_own`](#symbol-b58cdeece453ded9) a vrátí slovník tří zdrojů. Podle výskytu jména ve zdroji ho používají 3 ze 14 případů modulu (č. 9, 11, 12).

## Modul 8: `test_deid_dataset.py`

**Zdroj:** `backend/tests/test_deid_dataset.py`

Serverový modul K7 hlídá kostru de-identifikovaného datasetu `services.deid_dataset.build_deid_dataset`: souhlasovou bránu (jen účty se souhlasem `model_training`), nepřítomnost přímých identifikátorů, pseudonym `subject_id` a vyřazení dávek `is_prime` (průtok pera) a `is_deleted`. Dva syntetické uživatele zakládají fixture [`user_a`](#symbol-b5035938bc245d8e) a [`user_b`](#symbol-8212c874a0b16853) přímo v DB se syntetickými e-maily a heslem `_PW` (hodnoty se neopisují); souhlas uděluje [`_grant_training`](#symbol-f0ac7baac4993dd3) přes [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259) a řádky CGM a dávek staví [`_cgm`](#symbol-96923456eb5e7c60) a [`_dose`](#symbol-24563e3aa1d2dcbe). Produkční `services/deid_dataset.py` se zde nečetl; přijatá reference ani CALC karta pro něj není. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference); conftest se v tomto balíku znovu nečetl a popis přípravy vychází z volání v testu, docstringů a té reference. Asynchronní případy mají `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-deebe3cd284392af"></a>
#### 1. Dataset obsahuje jen uživatele se souhlasem

**ID:** `SYMBOL-deebe3cd284392af` · **Funkce:** `70–81` · **Dekorátor:** ř. 69 · **Původní název:** `test_deid_only_consented_subjects`

**Příprava:** Fixture `db`, [`user_a`](#symbol-b5035938bc245d8e) a [`user_b`](#symbol-8212c874a0b16853); A má souhlas z [`_grant_training`](#symbol-f0ac7baac4993dd3) a CGM, B jen CGM.

**Požadovaný assert contract:** Dataset obsahuje pseudonym A, neobsahuje pseudonym B a má právě 1 subjekt.

**Meze:** Běh vyžaduje testovací DB; zde nespuštěno. Vazba: bez CALC karty (případ kontroluje souhlasovou bránu a de-identifikaci datasetu, ne glykemický výpočet).

<a id="symbol-ad64e2b7eab6ad31"></a>
#### 2. Dataset neobsahuje přímé identifikátory

**ID:** `SYMBOL-ad64e2b7eab6ad31` · **Funkce:** `85–95` · **Dekorátor:** ř. 84 · **Původní název:** `test_deid_no_direct_identifiers`

**Příprava:** Fixture `db` a [`user_a`](#symbol-b5035938bc245d8e) se souhlasem a jedním CGM.

**Požadovaný assert contract:** JSON datasetu neobsahuje e-mail ani uživatelské jméno A ani klíč `"user_id"`.

**Meze:** Jiné možné identifikátory (např. časy) test nehledá. Vazba: bez CALC karty (případ kontroluje souhlasovou bránu a de-identifikaci datasetu, ne glykemický výpočet).

<a id="symbol-14f4d59dd18a32e5"></a>
#### 3. Pseudonym subjektu je stabilní a liší se od ID

**ID:** `SYMBOL-14f4d59dd18a32e5` · **Funkce:** `99–107` · **Dekorátor:** ř. 98 · **Původní název:** `test_deid_subject_id_deterministic_pseudonym`

**Příprava:** Fixture `db` a [`user_a`](#symbol-b5035938bc245d8e).

**Požadovaný assert contract:** `pseudonymous_subject_id` je pro A dvakrát stejný, začíná `gb-`, liší se od textu ID uživatele a má 19 znaků.

**Meze:** Docstring mluví o HMAC; test ověřuje jen stabilitu, předponu, délku a odlišnost. Vazba: bez CALC karty (případ kontroluje souhlasovou bránu a de-identifikaci datasetu, ne glykemický výpočet).

<a id="symbol-252f46279c765b96"></a>
#### 4. Dávky průtoku pera a smazané se do datasetu nedostanou

**ID:** `SYMBOL-252f46279c765b96` · **Funkce:** `111–120` · **Dekorátor:** ř. 110 · **Původní název:** `test_deid_excludes_prime_and_deleted_doses`

**Příprava:** Fixture `db` a [`user_a`](#symbol-b5035938bc245d8e) se souhlasem; tři dávky z [`_dose`](#symbol-24563e3aa1d2dcbe) (platná, `is_prime`, `is_deleted`).

**Požadovaný assert contract:** První subjekt datasetu má v `insulin` právě 1 dávku.

**Meze:** Která dávka zůstala, test neověřuje. Vazba: bez CALC karty (případ kontroluje souhlasovou bránu a de-identifikaci datasetu, ne glykemický výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-deid-dataset"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_deid_dataset.py` · **Umístění:** `1–120` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje čtyři ověřované body (a) až (d). Importuje `json`, `uuid`, `datetime`, `timezone`, `pytest`, `pytest_asyncio`, model `User` a `hash_password`; služby a modely `GlucoseReading` a `InsulinDose` se importují uvnitř funkcí. Konstanta `_PW` (syntetické heslo, neopisuje se) nemá vlastní identitu. Nemá `pytestmark`; 4 asynchronní případy mají `@pytest.mark.asyncio`; nic není parametrizované.

<a id="symbol-b5035938bc245d8e"></a>
#### `user_a`

**ID:** `SYMBOL-b5035938bc245d8e` · **Umístění:** `22–29` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio`) nad `db`: založí aktivního uživatele A (ne administrátora) se syntetickým e-mailem, jménem a hashem hesla `_PW` (hodnoty se neopisují), `flush` a vrátí ho. Jménem ji žádají případy 1, 2, 3 a 4.

<a id="symbol-8212c874a0b16853"></a>
#### `user_b`

**ID:** `SYMBOL-8212c874a0b16853` · **Umístění:** `33–40` · **Role:** pomocná definice

Asynchronní fixture nad `db`: totéž pro uživatele B. Jménem ji žádá případ 1.

<a id="symbol-f0ac7baac4993dd3"></a>
#### `_grant_training`

**ID:** `SYMBOL-f0ac7baac4993dd3` · **Umístění:** `43–45` · **Role:** pomocná definice

Vstupy: session a uživatel. Uvnitř funkce importuje [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259) a udělí souhlas `model_training` se zdrojem `test`. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 4).

<a id="symbol-96923456eb5e7c60"></a>
#### `_cgm`

**ID:** `SYMBOL-96923456eb5e7c60` · **Umístění:** `48–55` · **Role:** pomocná definice

Vstupy: uživatel a pojmenované přepisy. Vrátí `GlucoseReading` s hodnotou 6,1, časem teď, zdrojem `libre2` a náhodným klíčem idempotence. Podle výskytu jména ve zdroji ho používají 2 ze 4 případů modulu (č. 1, 2).

<a id="symbol-24563e3aa1d2dcbe"></a>
#### `_dose`

**ID:** `SYMBOL-24563e3aa1d2dcbe` · **Umístění:** `58–66` · **Role:** pomocná definice

Vstupy: uživatel a pojmenované přepisy. Vrátí `InsulinDose` 5,0 U typu `rapid` (NovoRapid), zdroj `manual`, čas teď a náhodný klíč idempotence (komentář: NOT NULL, unikátní pro dávku). Podle výskytu jména ve zdroji ho používá 1 ze 4 případů modulu (č. 4).

## Modul 9: `test_delayed_absorption_2026_08.py`

**Zdroj:** `backend/tests/test_delayed_absorption_2026_08.py`

Serverový modul (7. 8. 2026) hlídá ruční zadání „pizza efektu“ (druhého vzestupu po jídle) proti měření: zadání funguje od prvního jídla, shodu a rozpor s měřením řeší [`reconcile`](../backend/protokoly-jidel.md#symbol-1de1c63f3188ec8a) (rozpor se ohlásí, uživatelova hodnota se nepřepíše) a ruční zadání nezmění výši návrhu dávky [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb). Tuto pojistku test ověřuje porovnáním výsledku stejného výpočtu se zadáním a bez něj nad falešnou DB [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s výsledky [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) z golden sady ([`_proto`](davka-bolus-golden.md#symbol-161448da39195723), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a)). Import přináší i autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (komentář: vypočtený ISF mimo FakeDb). Vlastní fixture [`setup_schema`](#symbol-84703c9d112ef9c0) přepisuje stejnojmennou fixture z conftestu. Docstring označuje výpočet dávky za chráněné klinické jádro projektu. Výpočet dávky stránka nemění ani nehodnotí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se zde znovu nečetlo ([přijatá reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md)). Asynchronní případy nemají značku a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-fb53873e851b9007"></a>
#### 1. Ruční zadání funguje bez jediného protokolu

**ID:** `SYMBOL-fb53873e851b9007` · **Funkce:** `101–114` · **Původní název:** `test_declaration_works_with_zero_protocols`

**Příprava:** [`_measured`](#symbol-8580fb31f7be53f8) s 0 protokoly a [`_declared`](#symbol-1ed94dcc0c80d6bb) se zpožděním 60 min.

**Požadovaný assert contract:** [`reconcile`](../backend/protokoly-jidel.md#symbol-1de1c63f3188ec8a) vrátí `detected` `True`, navržené zpoždění 60, zdroj `SOURCE_DECLARED`, stav `STATUS_DECLARED_ONLY` a `needs_user_decision` `False`.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-53973172a204a0bb"></a>
#### 2. Ruční zadání nevyrobí jednotky druhé dávky

**ID:** `SYMBOL-53973172a204a0bb` · **Funkce:** `117–127` · **Původní název:** `test_declaration_never_invents_second_dose_units`

**Příprava:** [`_measured`](#symbol-8580fb31f7be53f8) s 1 protokolem a výchozí [`_declared`](#symbol-1ed94dcc0c80d6bb).

**Požadovaný assert contract:** `avg_second_dose`, `second_dose_source` i `measured.avg_second_dose` jsou `None`.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-1750b8699a5b6cd7"></a>
#### 3. Naměřené jednotky zůstanou i se zadáním

**ID:** `SYMBOL-1750b8699a5b6cd7` · **Funkce:** `130–138` · **Původní název:** `test_measured_units_survive_declaration`

**Příprava:** Měření s detekcí 55 min, 4 protokoly a 3 s druhou dávkou 2,0 U; deklarace 60.

**Požadovaný assert contract:** `avg_second_dose` je 2,0 a `second_dose_source` je `SOURCE_DETECTED`.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-37992aeda6f173c9"></a>
#### 4. Zadání „nemá“ umlčí připomínku a měření zůstane

**ID:** `SYMBOL-37992aeda6f173c9` · **Funkce:** `141–155` · **Původní název:** `test_declared_no_second_rise_silences_reminder_but_keeps_measurement`

**Příprava:** Měření s detekcí 70 min (4 protokoly) a deklarace „nemá“ bez zpoždění.

**Požadovaný assert contract:** `detected` je `False`, `measured.detected` `True`, stav `STATUS_CONFLICT_PRESENCE` a `needs_user_decision` `True`.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-c2b5ee84f71ed98c"></a>
#### 5. Bez zadání je výsledek jako dřív

**ID:** `SYMBOL-c2b5ee84f71ed98c` · **Funkce:** `158–170` · **Původní název:** `test_no_declaration_behaves_exactly_as_before`

**Příprava:** Měření s detekcí 45 min, 5 protokoly, 4 s druhou dávkou 1,5 U; bez deklarace.

**Požadovaný assert contract:** `detected`, navržené zpoždění, `avg_second_dose` a `frequency` se rovnají měření; zdroj `SOURCE_DETECTED`, stav `STATUS_DETECTED_ONLY` a `declared` `None`.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-0007881ab3646390"></a>
#### 6. Prázdné měření nezpůsobí pád

**ID:** `SYMBOL-0007881ab3646390` · **Funkce:** `173–178` · **Původní název:** `test_empty_measurement_dict_is_tolerated`

**Příprava:** Měření `{"detected": False}` bez deklarace.

**Požadovaný assert contract:** `detected` je `False`, stav `STATUS_UNKNOWN` a `transparency.protocol_count` 0.

**Meze:** Docstring: volající si detekci mockují. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-3b0617da0f0dfbf9"></a>
#### 7. Měření 62 min potvrdí zadání 60 min

**ID:** `SYMBOL-3b0617da0f0dfbf9` · **Funkce:** `185–202` · **Původní název:** `test_agreement_when_measurement_confirms_the_user`

**Příprava:** Měření s detekcí 62 min (4 protokoly, 3 s druhou dávkou 2,0 U), deklarace 60.

**Požadovaný assert contract:** Stav `STATUS_AGREEMENT`, zdroj `SOURCE_BOTH`, `needs_user_decision` `False`; `declared.delay_min` je 60 a `measured.delay_min` 62.

**Meze:** Docstring zdůvodňuje toleranci 45–75 min; její hodnotu test nečte (viz případ 8). Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-ece7a01e34e1baaa"></a>
#### 8. Hranice tolerance shody je včetně

**ID:** `SYMBOL-ece7a01e34e1baaa` · **Funkce:** `205–219` · **Původní název:** `test_agreement_boundary_is_inclusive`

**Příprava:** Deklarace 60; měření 60 plus `AGREEMENT_TOLERANCE_MIN` a o minutu víc.

**Požadovaný assert contract:** Na hranici je stav `STATUS_AGREEMENT`, o minutu dál `STATUS_CONFLICT_TIMING`.

**Meze:** Hodnotu tolerance test nečte. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-6c6611de98059d8b"></a>
#### 9. Měření bez nálezu není rozpor

**ID:** `SYMBOL-6c6611de98059d8b` · **Funkce:** `222–231` · **Původní název:** `test_measurement_without_verdict_is_not_a_conflict`

**Příprava:** [`_measured`](#symbol-8580fb31f7be53f8) se 2 protokoly bez detekce, výchozí deklarace.

**Požadovaný assert contract:** Stav `STATUS_DECLARED_ONLY` a `needs_user_decision` `False`.

**Meze:** Docstring: málo dat neznamená „nemá to“. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-bcb68c1e2e1f0ee0"></a>
#### 10. Rozpor se ohlásí, ale uživatelova hodnota platí

**ID:** `SYMBOL-bcb68c1e2e1f0ee0` · **Funkce:** `238–256` · **Původní název:** `test_conflict_reports_but_never_overwrites_the_user`

**Příprava:** Měření s detekcí 120 min (5 protokolů, 4 s druhou dávkou 3,0 U), deklarace 60.

**Požadovaný assert contract:** Stav `STATUS_CONFLICT_TIMING`, `needs_user_decision` `True`, navržené zpoždění 60, zdroj `SOURCE_DECLARED`; `declared.delay_min` 60 a `measured.delay_min` 120.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-95e079af5b295d31"></a>
#### 11. Odsouhlasený rozpor přestane otravovat, ale zůstane vidět

**ID:** `SYMBOL-95e079af5b295d31` · **Funkce:** `259–272` · **Původní název:** `test_acknowledged_conflict_stops_nagging_but_stays_visible`

**Příprava:** Měření 120 min, deklarace 60 s odsouhlaseným zpožděním 120.

**Požadovaný assert contract:** Stav zůstává `STATUS_CONFLICT_TIMING`, `needs_user_decision` je `False` a navržené zpoždění 60.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-cc08a092cfde8309"></a>
#### 12. Posunuté měření se zeptá znovu

**ID:** `SYMBOL-cc08a092cfde8309` · **Funkce:** `275–282` · **Původní název:** `test_moving_measurement_asks_again`

**Příprava:** Měření 135 min (6 protokolů), deklarace 60 s odsouhlaseným 120.

**Požadovaný assert contract:** `needs_user_decision` je `True`.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-356cf0f6fbb79380"></a>
#### 13. Klíč odsouhlasení rozliší „nic nenalezeno“ od nuly

**ID:** `SYMBOL-356cf0f6fbb79380` · **Funkce:** `285–290` · **Původní název:** `test_review_key_distinguishes_no_finding_from_delay_zero`

**Příprava:** [`_measured`](#symbol-8580fb31f7be53f8) bez nálezu a s detekcí 90 min.

**Požadovaný assert contract:** [`review_key_for`](../backend/protokoly-jidel.md#symbol-42ffd37d7d40d0cb) vrátí pro měření bez nálezu −1 a pro detekci se zpožděním 90 hodnotu 90.

**Meze:** Dvě kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-86545a3340777135"></a>
#### 14. Průhlednost vysvětlí, proč aplikace mlčí

**ID:** `SYMBOL-86545a3340777135` · **Funkce:** `295–310` · **Původní název:** `test_transparency_explains_the_silence`

**Příprava:** Bez deklarace; 3 protokoly s 1 druhou dávkou (podle docstringu data z katalogu majitele).

**Požadovaný assert contract:** `transparency` má 3 protokoly, 1 s druhou dávkou, potřebu 2 výskytů, 0 chybějících protokolů a důvod `no_pattern`.

**Meze:** Komentář uvádí výpočet zaokrouhlením 3 × 0,5 nahoru; test ho nepočítá. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-2de61119a98cf99f"></a>
#### 15. Průhlednost spočítá chybějící protokoly

**ID:** `SYMBOL-2de61119a98cf99f` · **Funkce:** `313–318` · **Původní název:** `test_transparency_counts_missing_protocols`

**Příprava:** 1 protokol bez deklarace.

**Požadovaný assert contract:** Chybí 2 protokoly, `min_protocols` je `MIN_PROTOCOLS_FOR_DETECTION` a důvod `insufficient_data`.

**Meze:** Hodnotu konstanty test nečte. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-79985f918b5be3a4"></a>
#### 16. Zadané zpoždění se ořízne na meze

**ID:** `SYMBOL-79985f918b5be3a4` · **Funkce:** `321–326` · **Původní název:** `test_declared_delay_is_clamped_to_documented_bounds`

**Příprava:** Bez dat.

**Požadovaný assert contract:** [`clamp_declared_delay`](../backend/protokoly-jidel.md#symbol-79c82fb413640bc6) dá pro 5 dolní mez `DECLARED_DELAY_MIN_MINUTES`, pro 9999 horní mez `DECLARED_DELAY_MAX_MINUTES`, pro `None` `None` a pro 60 hodnotu 60.

**Meze:** Docstring uvádí meze 20–300 min; hodnoty konstant test nečte. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-be5ce1b5835ffe1f"></a>
#### 17. Slovník původu je stejný jako u záchranných sacharidů

**ID:** `SYMBOL-be5ce1b5835ffe1f` · **Funkce:** `329–339` · **Původní název:** `test_stored_source_vocabulary_matches_rescue_carbs`

**Příprava:** Import `services.rescue_carbs` uvnitř případu.

**Požadovaný assert contract:** `SOURCE_DECLARED` se rovná `rescue_carbs.CARBS_SOURCE_DECLARED`, `SOURCE_BOTH` není ve `VALID_STORED_SOURCES` a ta je přesně množina deklarováno a detekováno.

**Meze:** Jen hodnoty konstant. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-5141a2c453156dcb"></a>
#### 18. Ruční zadání nezmění návrh dávky

**ID:** `SYMBOL-5141a2c453156dcb` · **Funkce:** `395–422` · **Původní název:** `test_declaration_does_not_change_suggested_dose`

**Příprava:** [`_suggest`](#symbol-8f3c23456a41b7df) dvakrát s měřením bez nálezu: bez deklarace (`NO_DECLARATION`) a s [`_declared`](#symbol-1ed94dcc0c80d6bb) 60.

**Požadovaný assert contract:** `suggested_dose` je v obou 5,5 a rovná se; `breakdown`, `primary_source`, `midi_suggestion`, `icr_suggestion`, `dose_limited` a `warnings` se rovnají; první uložený návrh má v obou 5,5. Liší se jen `delayed_absorption`: bez deklarace nedetekováno, s deklarací detekováno se zpožděním 60 a bez jednotek druhé dávky.

**Meze:** Docstring mluví o každé hodnotě dávky; test porovnává vyjmenovaná pole. Výpočet dávky se zde nehodnotí, popisuje se jen kontrakt testu. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-8dc21e3de6163868"></a>
#### 19. Návrh dávky se nezmění ani při rozporu se zadáním

**ID:** `SYMBOL-8dc21e3de6163868` · **Funkce:** `425–442` · **Původní název:** `test_declaration_does_not_change_dose_even_when_it_contradicts_data`

**Příprava:** [`_suggest`](#symbol-8f3c23456a41b7df) dvakrát s měřením 120 min (5 protokolů, 3,0 U): bez deklarace a s deklarací 60.

**Požadovaný assert contract:** `suggested_dose` je v obou 5,5 a `breakdown` se rovná; `delayed_absorption` s deklarací má `STATUS_CONFLICT_TIMING`, `needs_user_decision` `True`, zpoždění 60 a `avg_second_dose` 3,0.

**Meze:** Porovnávají se jen dvě pole návrhu. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-335ba07b5462f217"></a>
#### 20. Uložený návrh nese zdroj příznaku

**ID:** `SYMBOL-335ba07b5462f217` · **Funkce:** `445–456` · **Původní název:** `test_suggestion_record_carries_the_source`

**Příprava:** [`_suggest`](#symbol-8f3c23456a41b7df) s deklarací 60 a měřením bez nálezu.

**Požadovaný assert contract:** První uložený návrh má `delayed_absorption` `True`, zdroj `SOURCE_DECLARED`, `suggested_second_dose` `None` a `suggested_second_delay_min` 60.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-c7dbd941d153b4f3"></a>
#### 21. Bez zadání má uložený návrh zdroj měření

**ID:** `SYMBOL-c7dbd941d153b4f3` · **Funkce:** `459–467` · **Původní název:** `test_suggestion_record_source_is_detected_without_declaration`

**Příprava:** [`_suggest`](#symbol-8f3c23456a41b7df) bez deklarace, měření 45 min s 1,5 U.

**Požadovaný assert contract:** První uložený návrh má `delayed_absorption` `True`, zdroj `SOURCE_DETECTED` a `suggested_second_dose` 1,5.

**Meze:** Jedna kombinace. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-2db313fe0bd75c91"></a>
#### 22. Detekce vrací už sladěný výsledek

**ID:** `SYMBOL-2db313fe0bd75c91` · **Funkce:** `474–492` · **Původní název:** `test_detect_reconciles_measurement_with_declaration`

**Příprava:** `monkeypatch` nahradí `_detect_from_protocols` vnořenou funkcí [`test_detect_reconciles_measurement_with_declaration._fake_detect`](#symbol-060b56c19cef4651) a `_load_second_rise_declaration` lambdou, která přes [`_async`](#symbol-0b6e5b4a948ca78a) vrátí deklaraci 90 min.

**Požadovaný assert contract:** [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) s DB `None`, uživatelem 1 a jídlem 10 vrátí `detected` `True`, zpoždění 90 a zdroj `SOURCE_DECLARED`.

**Meze:** Docstring: sladění nesmí dělat každý volající sám. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-e0de735faff54da2"></a>
#### 23. Jídlo s ID 0 nečte DB

**ID:** `SYMBOL-e0de735faff54da2` · **Funkce:** `495–500` · **Původní název:** `test_load_declaration_skips_missing_meal`

**Příprava:** [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) bez výsledků.

**Požadovaný assert contract:** [`_load_second_rise_declaration`](../backend/protokoly-jidel.md#symbol-65191b34f13d6a2c) pro jídlo 0 vrátí prázdnou deklaraci (`is_empty`) a DB se nedotkne (`consumed` 0).

**Meze:** Docstring: položka z databáze potravin nebo čárového kódu. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

<a id="symbol-091ad22b56fc4248"></a>
#### 24. Deklarace se čte z řádku jídla

**ID:** `SYMBOL-091ad22b56fc4248` · **Funkce:** `503–517` · **Původní název:** `test_load_declaration_reads_the_meal_row`

**Příprava:** [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s jedním výsledkem: řádek jídla s deklarací 75 min.

**Požadovaný assert contract:** [`_load_second_rise_declaration`](../backend/protokoly-jidel.md#symbol-65191b34f13d6a2c) pro jídlo 10 vrátí `has_second_rise` `True`, zpoždění 75 a fronta DB je vyčerpaná (`remaining` 0).

**Meze:** Filtr na uživatele z docstringu test neověřuje. Vazba: [CALC-MEAL-DECLARATION](../../medicina/druha-davka.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-delayed-absorption-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_delayed_absorption_2026_08.py` · **Umístění:** `1–521` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje pizza efekt (pizza rozepsaná do pěti katalogových položek, ruční zadání), čtyři hlídané body a běh bez PostgreSQL. Importuje `SimpleNamespace`, `pytest`, `services.meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs`, `delayed_absorption` jako `da` a z `tests.test_bolus_golden` `FakeDb`, `FakeResult`, `bez_vypocteneho_isf`, `_fresh_cgm_ts`, `_profile_row`, `_proto` a `_server_iob`. Nemá `pytestmark`; 7 asynchronních případů je bez značky (`asyncio_mode = auto`); nic není parametrizované.

<a id="symbol-84703c9d112ef9c0"></a>
#### `setup_schema`

**ID:** `SYMBOL-84703c9d112ef9c0` · **Umístění:** `49–51` · **Role:** pomocná definice

Fixture s rozsahem session, která jen předá řízení (`yield`); přepisuje stejnojmennou fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu, aby modul nepotřeboval PostgreSQL. Jménem ji žádný případ modulu nežádá.

<a id="symbol-8580fb31f7be53f8"></a>
#### `_measured`

**ID:** `SYMBOL-8580fb31f7be53f8` · **Umístění:** `56–84` · **Role:** pomocná definice

Pojmenované vstupy (`detected`, `delay`, `protocols`, `with_second_dose`, `avg_second_dose`, `reason`). Vrátí slovník ve tvaru výstupu [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b): důvod (`pattern_detected` při detekci, jinak `no_pattern` od 3 protokolů a `insufficient_data` pod nimi), frekvenci `x/n`, čas druhého vzestupu o 15 min za zpožděním, velikost 2,1 jen při detekci, průměrnou druhou dávku, zpoždění i navržené zpoždění připomínky, počty protokolů a pole průhlednosti druhé dávky (základ `unscaled_no_portion_context` jen při zadané dávce). Podle výskytu jména ve zdroji ho používá 19 z 24 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 18, 19, 20, 21, 22).

<a id="symbol-1ed94dcc0c80d6bb"></a>
#### `_declared`

**ID:** `SYMBOL-1ed94dcc0c80d6bb` · **Umístění:** `87–93` · **Role:** pomocná definice

Pojmenované vstupy `has` (`True`), `delay` (60), `source` (`da.SOURCE_DECLARED`) a `reviewed`. Vrátí [`DeclaredSecondRise`](../backend/protokoly-jidel.md#symbol-455b4f1357705ac4). Podle výskytu jména ve zdroji ho používá 14 z 24 případů modulu (č. 1, 2, 3, 4, 7, 8, 9, 10, 11, 12, 18, 19, 20, 22).

<a id="symbol-b6b617bfdccc14bd"></a>
#### `_golden_db`

**ID:** `SYMBOL-b6b617bfdccc14bd` · **Umístění:** `350–360` · **Role:** pomocná definice

Bez vstupu. Vrátí [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se sedmi výsledky v pořadí dotazů GOLDEN #1: bez smíšeného inzulinu, 5 úspěšných protokolů z [`_proto`](davka-bolus-golden.md#symbol-161448da39195723), profil z [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) (komentář: ISF 2,0, cíl 6,0), sonda IOB 0, bez TDD, bez bolusů a prázdná historie protokolů. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_suggest`](#symbol-8f3c23456a41b7df).

<a id="symbol-8f3c23456a41b7df"></a>
#### `_suggest`

**ID:** `SYMBOL-8f3c23456a41b7df` · **Umístění:** `363–392` · **Role:** pomocná definice

Vstupy: `monkeypatch`, deklarace a měření. Nahradí `mps._detect_from_protocols` a `mps._load_second_rise_declaration` vnořenými funkcemi a `bcs._compute_server_iob` výsledkem [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) s 1,5; zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) (uživatel 1, jídlo 10, 1 porce, CGM 8,0 stabilní, IOB 1,5, čerstvé CGM z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a)) nad [`_golden_db`](#symbol-b6b617bfdccc14bd), `assert` ověří vyčerpání fronty (`remaining` 0) a vrátí výsledek a DB. Podle výskytu jména ve zdroji ho používají 4 z 24 případů modulu (č. 18, 19, 20, 21).

<a id="symbol-2bcd8af4a83c717a"></a>
#### `_suggest._fake_detect` (vnořená funkce)

**ID:** `SYMBOL-2bcd8af4a83c717a` · **Umístění:** `371–375` · **Role:** pomocná definice · **Vlastník:** [`_suggest`](#symbol-8f3c23456a41b7df)

Náhrada [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b): ignoruje argumenty včetně kontextu porce a vrátí kopii zadaného měření.

<a id="symbol-b905c90d15caa075"></a>
#### `_suggest._fake_declaration` (vnořená funkce)

**ID:** `SYMBOL-b905c90d15caa075` · **Umístění:** `377–378` · **Role:** pomocná definice · **Vlastník:** [`_suggest`](#symbol-8f3c23456a41b7df)

Náhrada [`_load_second_rise_declaration`](../backend/protokoly-jidel.md#symbol-65191b34f13d6a2c): vrátí zadanou deklaraci.

<a id="symbol-060b56c19cef4651"></a>
#### `test_detect_reconciles_measurement_with_declaration._fake_detect` (vnořená funkce)

**ID:** `SYMBOL-060b56c19cef4651` · **Umístění:** `480–481` · **Role:** pomocná definice · **Vlastník:** [případ 9.22 `test_detect_reconciles_measurement_with_declaration`](#symbol-2db313fe0bd75c91)

Náhrada `_detect_from_protocols`: vrátí [`_measured`](#symbol-8580fb31f7be53f8) s 1 protokolem.

<a id="symbol-0b6e5b4a948ca78a"></a>
#### `_async`

**ID:** `SYMBOL-0b6e5b4a948ca78a` · **Umístění:** `520–521` · **Role:** pomocná definice

Vstup: hodnota. Asynchronní funkce, která ji vrátí. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 22).

## Modul 10: `test_diagnosticke_sql_historie_jidel_2026_09_25.py`

**Zdroj:** `backend/tests/test_diagnosticke_sql_historie_jidel_2026_09_25.py`

Serverový modul (25. 9. 2026, K2-3) hlídá diagnostické SQL soubory `scripts/diagnostika/historie-jidel-2026-09-25.sql` a `isf-korekce-2026-09-25.sql` (K3-2): jsou jen pro čtení a jejich dotazy projdou proti schématu prázdné testovací DB. Dotazy z textu souboru vybírá helper [`_dotazy`](#symbol-21c962a2eed0d9e8). Konstanty `DIAG`, `SQL` a `SQL_ISF` jsou cesty odvozené od polohy testu. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference); conftest se v tomto balíku znovu nečetl a popis přípravy vychází z volání v testu, docstringů a té reference. Asynchronní případ má `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-96c8650e87243d7f"></a>
#### 1. Diagnostické SQL je jen pro čtení

**ID:** `SYMBOL-96c8650e87243d7f` · **Funkce:** `39–46` · **Dekorátor:** ř. 38 · **Původní název:** `test_soubor_je_jen_pro_cteni`

**Příprava:** Parametrizace `(soubor, pocet)`: historie jídel se 4 dotazy a ISF korekce s 1 dotazem (2 instance).

**Požadovaný assert contract:** Text obsahuje `BEGIN TRANSACTION READ ONLY;` a končí `ROLLBACK;`; každý dotaz z [`_dotazy`](#symbol-21c962a2eed0d9e8) začíná `WITH` nebo `SELECT` a dotazů je přesně `pocet`.

**Meze:** Textová kontrola; zápis uvnitř dotazu začínajícího `WITH` by test neodhalil. Vazba: bez CALC karty (případ kontroluje diagnostické SQL proti schématu, ne výpočet).

<a id="symbol-730824fe892ed2ae"></a>
#### 2. Dotazy projdou proti schématu testovací DB

**ID:** `SYMBOL-730824fe892ed2ae` · **Funkce:** `51–54` · **Dekorátor:** ř. 49–50 · **Původní název:** `test_dotazy_projdou_proti_schematu`

**Příprava:** Parametrizace `soubor` (2 instance); fixture `db`.

**Požadovaný assert contract:** Každý dotaz z [`_dotazy`](#symbol-21c962a2eed0d9e8) se provede přes `db.execute(text(dotaz))` a `fetchall()` bez výjimky.

**Meze:** Docstring: prázdná DB; výsledky se nekontrolují. Vazba: bez CALC karty (případ kontroluje diagnostické SQL proti schématu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-diagnosticke-sql-historie-jidel-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_diagnosticke_sql_historie_jidel_2026_09_25.py` · **Umístění:** `1–54` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje zadání majitele a uvádí, že dotazy vznikly čtením modelů a soubor pouští majitel proti produkci. Importuje `re`, `Path`, `pytest` a `text` ze `sqlalchemy`. Konstanty `DIAG`, `SQL` a `SQL_ISF` nemají vlastní identitu. Nemá `pytestmark`; jeden asynchronní případ má `@pytest.mark.asyncio`; oba případy jsou parametrizované (po 2 instancích).

<a id="symbol-21c962a2eed0d9e8"></a>
#### `_dotazy`

**ID:** `SYMBOL-21c962a2eed0d9e8` · **Umístění:** `28–35` · **Role:** pomocná definice

Vstup: soubor (výchozí `SQL`). Vynechá řádky meta-příkazů psql začínající zpětným lomítkem, odstraní komentáře `--`, rozdělí text středníky a vrátí neprázdné kusy kromě `BEGIN TRANSACTION READ ONLY` a `ROLLBACK`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Dohledatelnost vnořených funkcí

Vnořené lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Pojmenované vnořené funkce a metody tříd (24) jsou podle `ROOT-UPRESNENI-VNORENE-FUNKCE.json` vedené jako pomocné definice s lexikálním vlastníkem a mají vlastní kotvu v oddílu svého modulu.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-82587373e9fb57be"></a>`SYMBOL-82587373e9fb57be` · 174 | `_render_adv.lambda#1`, náhrada `modul._adv` | [helper `_render_adv`](#symbol-98a2be04e49bb184) | Přijme libovolné pojmenované argumenty a vrátí předaný slovník `adv`. |
| <a id="symbol-bf7f80a0513d88de"></a>`SYMBOL-bf7f80a0513d88de` · 138 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#1`, hodnota parametru `render` s ID `d88_senior` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `d88._render(age_group="senior", locale="en")`. |
| <a id="symbol-701fa110e40f7045"></a>`SYMBOL-701fa110e40f7045` · 139 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#2`, hodnota parametru `render` s ID `d88` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `d88._render(locale="en")`. |
| <a id="symbol-aa79dc7344b97979"></a>`SYMBOL-aa79dc7344b97979` · 140 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#3`, hodnota parametru `render` s ID `d75` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `d75._render(locale="en")`. |
| <a id="symbol-aadaf7101ff49a4e"></a>`SYMBOL-aadaf7101ff49a4e` · 141 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#4`, hodnota parametru `render` s ID `d75_cil12` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `d75._render(locale="en", target_high=12.0)`. |
| <a id="symbol-0284b0adc88e9e7c"></a>`SYMBOL-0284b0adc88e9e7c` · 142 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#5`, hodnota parametru `render` s ID `d76` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `d76._render(locale="en")`. |
| <a id="symbol-5e71ea6c297f860d"></a>`SYMBOL-5e71ea6c297f860d` · 143 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#6`, hodnota parametru `render` s ID `d66` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `d66._render(locale="en")`. |
| <a id="symbol-72ecdcf818c271bd"></a>`SYMBOL-72ecdcf818c271bd` · 144 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#7`, hodnota parametru `render` s ID `p3b` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `p3b._render("en")`. |
| <a id="symbol-5069f198fa4a8617"></a>`SYMBOL-5069f198fa4a8617` · 145 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#8`, hodnota parametru `render` s ID `b25` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `b25_render("en")`. |
| <a id="symbol-280599b2905063ff"></a>`SYMBOL-280599b2905063ff` · 146 | `test_en_viditelny_text_bez_desetinne_carky_2026_10_06.lambda#9`, hodnota parametru `render` s ID `d86` | [případ 5.10 `test_en_viditelny_text_bez_desetinne_carky_2026_10_06`](#symbol-7117a7860efe4f1d) | Bez argumentů vrátí HTML z `d86._render(d86._ew(60.0), "en")`. |
| <a id="symbol-fad55a37361c2a8e"></a>`SYMBOL-fad55a37361c2a8e` · 1130–1131 | `test_w1_overview_pause_se_chova_presne_jako_dont_use.lambda#1`, lokální funkce `strip` | [případ 6.63 `test_w1_overview_pause_se_chova_presne_jako_dont_use`](#symbol-1818601b0bfbfd2d) | Vrátí kopii přehledu, v jehož zdrojích chybí klíč `intent`. |
| <a id="symbol-6fede6719fb88a21"></a>`SYMBOL-6fede6719fb88a21` · 486 | `test_detect_reconciles_measurement_with_declaration.lambda#1`, náhrada `_load_second_rise_declaration` | [případ 9.22 `test_detect_reconciles_measurement_with_declaration`](#symbol-2db313fe0bd75c91) | Přijme DB, uživatele a jídlo a vrátí korutinu [`_async`](#symbol-0b6e5b4a948ca78a) s deklarací 90 min z [`_declared`](#symbol-1ed94dcc0c80d6bb). |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „každý test dnes spadne“, „bez rady“, „nezmění ani jednu hodnotu“ nebo „nikdy nepadne“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů hledá v HTML jen vyjmenované řetězce; jinou formulaci test nevidí. Několik případů kontroluje jen text zdroje šablony, migrace, ARB souboru, mobilního kódu nebo SQL souboru, ne jeho běh; meze to uvádějí. Tvrzení o produkčním chování (prahy, konstanty, obsah katalogů a registru, SQL) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 349 existujících identit k případům, pomocným definicím, registraci a vnořeným lambdám zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, mobilní strom, ARB soubory, diagnostické SQL soubory ani zařízení. Fixture `backend/tests/conftest.py` a helpery jiných testových modulů se znovu nečetly; odkazy vedou na jejich přijaté reference (u modulů D6-4a, D6-8, D6-9, D7-6 a D8-2 na přijatou stránku dávky W2-06). Produkční moduly `routers/report_html.py`, `routers/export_report.py`, `routers/data_sources.py`, `services/wearable_source_registry.py`, `services/delayed_absorption.py`, `services/meal_protocol_service.py`, `services/bolus_calculator_service.py`, `services/deid_dataset.py`, migrace 0081 a katalogy `locales` se zde nově nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
