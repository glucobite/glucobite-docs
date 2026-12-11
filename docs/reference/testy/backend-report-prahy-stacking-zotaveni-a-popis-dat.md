# Testy backendu: prahy hypoglykémie, věk 65+, stacking, zotavení a popis dat v reportu

**Vlastník oblasti:** vývoj / testy serverového HTML reportu (prahy času pod 3,9 a pod 3,0 mmol/l, věková skupina, stacking, doba zotavení, popis dat a citace) a trendu metrik.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_d1_2_barvy_pod_3_2026_10_03.py`, `test_d1_3_kauzalni_vety_2026_10_03.py`, `test_d2_1_pod_3_9_jedna_tabulka_2026_10_03.py`, `test_d2_2_stacking_minimum_2026_10_03.py`, `test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py`, `test_d2_5_rezistence_popis_dat_2026_10_03.py`, `test_d3_1_vek_65_vcetne_2026_10_04.py` a `test_d3_2_pohyb_popis_dat_2026_10_04.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_d1_2_barvy_pod_3_2026_10_03.py` | `603ebc77f95e4c59e22f54ce1de4f20d767918c6957cf5a1e53469ae660b163c` | 149 |
| `backend/tests/test_d1_3_kauzalni_vety_2026_10_03.py` | `00629c709bd40eed74e0b4aa9c0995956ee5917cce94a85fe4f66fd46b5848bc` | 135 |
| `backend/tests/test_d1_6_metric_trend_metodika_2026_10_03.py` | `6a89b20d559a20bcc2f71c8364919ecd9b51ba433bba6ee9fa72d0a74fb12752` | 72 |
| `backend/tests/test_d2_1_pod_3_9_jedna_tabulka_2026_10_03.py` | `d45ae5c51241177be6d9b50ee1bf72b6c5ef62e0883304193ff115d570628767` | 164 |
| `backend/tests/test_d2_2_stacking_minimum_2026_10_03.py` | `f3a802ce7bb0a6114e66b087f336604e9c783a8d4fae6cce2c0ef33e2194c394` | 161 |
| `backend/tests/test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py` | `16c6d8b010eafa2679f0c4dd3f8a4a2268b026cb4c541bde05ea76c4b1cfb0d6` | 199 |
| `backend/tests/test_d2_4_citace_spanku_2026_10_03.py` | `2963450e0aefd1f0a34badca30707bc83d1bb23f6936686153958e471d327e8a` | 44 |
| `backend/tests/test_d2_5_rezistence_popis_dat_2026_10_03.py` | `f63277ad370080c7373fe577bf1e3261ca5950b1c27571c168ca05dc357b9304` | 118 |
| `backend/tests/test_d3_1_vek_65_vcetne_2026_10_04.py` | `80d42a58afff7af1bef60eb67d5092a30409aa38e20a7ad6a65c9b8d0d889ee7` | 205 |
| `backend/tests/test_d3_2_pohyb_popis_dat_2026_10_04.py` | `c8655a520803ee23c7fcac06ff2a395644f1ec9fd48bdbbd7d8216450b3c8846` | 170 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Prahy reportu](../../medicina/report-prahy.md) · [Semafory a bloky](../../medicina/report-semafory.md) · [Souvislosti v reportu](../../medicina/report-souvislosti.md) · [Statistiky](../../medicina/statistiky.md) · [Trendy metrik](../../technika/statistiky-signaly-trendy.md) · [Aktivita a glykémie](../../medicina/aktivita-glykemie.md)

Deset serverových testových modulů z balíků D1 až D3 (3. a 4. 10. 2026) hlídá HTML report a jeden endpoint statistik. Jde o barvy a banner u času pod 3,0 a pod 3,9 mmol/l z jedné tabulky prahů, věkovou skupinu od 65 let včetně a kartu „Bazál a noční hypoglykémie“, minimum známých dávek u stackingu, neutrální popis doby zotavení a pravidla M193, metodiku bodů trendu metrik a nahrazení kauzálních vět o spánku, stresu, teplotě a pohybu popisem dat s citacemi z registru zdrojů. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 118 evidovaných identit: 65 terminálních test cases, 43 vlastních pomocných definic a 10 registračních kořenů (každý modul jako celek). Dvě pojmenované vnořené funkce (`_trend._tz` a `_r05._h`) jsou pomocné definice s vlastníkem. Lambdy ani anonymní callbacky v modulech nejsou. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky a vazba na výpočetní karty

Podíly času v pásmech (TIR, TBR, TAR) a prahy barev jsou v procentech času; glykémie v mmol/l; dávky a IOB v jednotkách inzulinu U; doba zotavení, okna a odstupy v minutách; věk v celých letech; korelace r je bezrozměrná. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočty, prahy a pravidla reportu tato stránka nemění ani nehodnotí.

- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) — prezentační prahy procent času pod 3,9 a pod 3,0 mmol/l včetně větve `senior` a tabulky `SEMAFOR_PRAHY_B207`.
- [CALC-REPORT-BLOKY](../../medicina/report-semafory.md) — časové bloky dne (Noc, Den, Pozdní večer) pro karty reportu.
- [CALC-BANDS](../../medicina/statistiky.md) — podíly času v pásmech (TIR, TBR, TAR) v procentech.
- [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md) — souběh dávek podle IOB a jmenovatel podílu.
- [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md) — zobrazení stackingu v reportu.
- [CALC-METRIC-TREND-API](../../technika/statistiky-signaly-trendy.md) — body trendu metrik z reportových snímků, jejich metodika a zlom řady.
- [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md) — korelace, její směr a nejistota v souvislostech reportu.
- [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md) — kroky a denní glykémie.
- [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md) — glykémie a hypa během a po aktivitě.

Komentáře a docstringy testů uvádějí záměr, dřívější stav („dnes spadne“) a pozdější změny textů. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář nebo docstring odporuje kódu, platí kód; rozpor je uveden v mezích případu a odkazuje na nález nízké závažnosti. Texty reportu jsou v testech zapsány tak, jak je HTML obsahuje (české texty od commitu `98361b77b` s diakritikou, znaky jako entity); stránka je opisuje doslova v kódu.

## Modul 1: `test_d1_2_barvy_pod_3_2026_10_03.py`

**Zdroj:** `backend/tests/test_d1_2_barvy_pod_3_2026_10_03.py`

Serverový modul hlídá D1-2 v HTML reportu. Banner „Hypoglykémie — primární nález“ dál spouští každá událost pod 3,0 mmol/l a v textu je „Události pod 3,0 (≥ 15 min)“. Barvy procent času pod 3,9 a pod 3,0 na kartách Noc, Den a Pozdní večer a v KPI dlaždici TBR2 se podle docstringu berou z jedné tabulky `SEMAFOR_PRAHY_B207`: červeně od 1 % pod 3,0, od 4 % pod 3,9 (pro skupinu `senior` od 1 %), jinak bez varovné barvy a bez oranžové. Počty událostí zůstávají červené od 1. Prahovou funkci zkouší [`procento_pod_prahem_cervene_b207`](../backend/report-prahy.md#symbol-f0d7c0d498c87a27) přímo. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-aa91dc04315a5189"></a>
#### 1. Prahy barev z jedné tabulky B20.7

**ID:** `SYMBOL-aa91dc04315a5189` · **Funkce:** `85–93` · **Původní název:** `test_prahy_z_semafor_prahy_b207_2026_10_03`

**Příprava:** Bez dat reportu; volá [`procento_pod_prahem_cervene_b207`](../backend/report-prahy.md#symbol-f0d7c0d498c87a27) přímo (v testu jako `f`).

**Požadovaný assert contract:** `f("pod_3_0", 0.4)` je `False` a `f("pod_3_0", 1.0)` `True`; `f("pod_3_9", 3.9)` je `False` a `f("pod_3_9", 4.0)` `True`; se `senior=True` je `f("pod_3_9", 1.0)` `True` a `f("pod_3_9", 0.9)` `False`; `f("pod_3_0", None)` je `False`; `er.SEMAFOR_PRAHY_B207["pod_3_0"] == 1.0`.

**Meze:** Hodnoty jsou procenta času. Komentář ř. 91 váže `None` na DK11 (neznámé není nález). Komentář ř. 92 říká, že prahy se čtou z tabulky, ne natvrdo; test to dokládá jen hodnotou jednoho klíče tabulky, tabulku nemění. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-5cc018d7676a36b3"></a>
#### 2. Model: noc 0,4 % pod 3,0 bez varovné barvy

**ID:** `SYMBOL-5cc018d7676a36b3` · **Funkce:** `98–105` · **Původní název:** `test_model_noc_0_4_procenta_bez_varovne_barvy_2026_10_03`

**Příprava:** `_render()` s výchozími vstupy: noc 2,0 % pod 3,9 a 0,4 % pod 3,0, souhrn 1,5 % a 0,4 %, 1 událost pod 3,0.

**Požadovaný assert contract:** `_pod30(html, "0,4") == ["#333"]`; výřez `_kpi_tbr2` neobsahuje `#F57F17` ani `#C62828` a obsahuje `V normě`.

**Meze:** Komentáře ř. 100 a 102 popisují dřívější stav (červená od více než 0 %, oranžová `#F57F17`); je to historie. Že barva `#333` znamená „bez varovné barvy“, vyplývá z názvu testu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-ec17f9002ae7e740"></a>
#### 3. Model: banner a noční L2 zůstávají

**ID:** `SYMBOL-ec17f9002ae7e740` · **Funkce:** `108–115` · **Původní název:** `test_model_banner_a_nocni_l2_dal_cervene_2026_10_03`

**Příprava:** `_render()` s výchozími vstupy (1 událost pod 3,0).

**Požadovaný assert contract:** HTML obsahuje `Hypoglykemie — primární nález tohoto reportu`, `Události pod 3,0 (&#8805;&#160;15 min): <b>1&times;</b>`, `události pod 3,0 (&#8805;&#160;15 min): 1&times;` (komentář ř. 113: pruh pro lékaře), `Noční L2: <b style="color:#C62828">1</b>` a `<strong>Závažné hypoglykemie:</strong> 1x pod 3,0 mmol/L`; neobsahuje `Epizody &lt;3,0:` ani `epizody &lt;3,0:`.

**Meze:** Červenou barvu kontroluje jen u počtu „Noční L2“, u banneru jen přítomnost textu. Zda banner spouští událost, nebo TBR, tento případ nerozlišuje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-555b557d92040409"></a>
#### 4. Karty jsou červené od prahu

**ID:** `SYMBOL-555b557d92040409` · **Funkce:** `118–127` · **Původní název:** `test_karty_cervene_od_prahu_2026_10_03`

**Příprava:** `_render(noc=(4.5, 1.2), den=(4.0, 1.0), vecer=(3.0, 0.9), tbr1=4.2, tbr2=1.1)`: procenta času pod 3,9 a pod 3,0.

**Požadovaný assert contract:** `_pod30` vrací pro `1,2` i `1,0` `["#C62828"]` a pro `0,9` `["#333"]`; HTML obsahuje `pod 3,9: <span style="color:#C62828;font-weight:700">4,0%</span>` a `pod 3,9: <span style="color:#333;font-weight:400">3,0%</span>`; výřez `_kpi_tbr2` obsahuje `#C62828` a `Zvýšeno!` a neobsahuje `#F57F17`.

**Meze:** Hodnota 4,5 % pod 3,9 u noci se neasertuje. Komentáře ř. 121–123 přiřazují hodnoty blokům noc, den a večer; test blok neověřuje, jen hodnotu a barvu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-a2cea84d7fb4d5f8"></a>
#### 5. Senior: pod 3,9 červeně od 1 %

**ID:** `SYMBOL-a2cea84d7fb4d5f8` · **Funkce:** `130–135` · **Původní název:** `test_senior_pod_3_9_cervene_od_1_procenta_2026_10_03`

**Příprava:** `_render(noc=(1.5, 0.0), age_group="senior")` a pro srovnání `_render(noc=(1.5, 0.0))` bez skupiny.

**Požadovaný assert contract:** Se skupinou `senior` HTML obsahuje `pod 3,9: <span style="color:#C62828;font-weight:700">1,5%</span>`, bez skupiny `pod 3,9: <span style="color:#333;font-weight:400">1,5%</span>`.

**Meze:** Docstring uvádí pro 65+ cíl pod 3,9 méně než 1 % (Q18, B19.5) a dřívější červenou až od 4 %. Hranici 1,0 % u karty tento případ nezkouší. Skupina se zadává přímo, věk se nepočítá. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-7d09b5721d3ee005"></a>
#### 6. Bez události a s nízkým TBR banner není

**ID:** `SYMBOL-7d09b5721d3ee005` · **Funkce:** `138–140` · **Původní název:** `test_banner_bez_udalosti_a_nizke_tbr_neni_2026_10_03`

**Příprava:** `_render(noc=(1.0, 0.0), tbr1=1.0, tbr2=0.0, l2=0)`.

**Požadovaný assert contract:** HTML neobsahuje `Hypoglykemie — primární nález tohoto reportu`.

**Meze:** Jedna kombinace (souhrn pod 3,9 1,0 %, 0 událostí); které podmínky banner spouštějí, případ nerozlišuje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-fc64342422e2817d"></a>
#### 7. Anglický banner bez češtiny

**ID:** `SYMBOL-fc64342422e2817d` · **Funkce:** `143–149` · **Původní název:** `test_anglicky_banner_d1_2_2026_10_03`

**Příprava:** `_render(locale="en")` s výchozími vstupy; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** HTML obsahuje `Events below 3.0 (&#8805;&#160;15 min): <b>1&times;</b>` a `| events below 3.0 (&#8805;&#160;15 min): 1&times;`, neobsahuje `Události pod 3,0` ani `události pod 3,0` a `_czech_hits(html) == []`.

**Meze:** Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d1-2-barvy-pod-3-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d1_2_barvy_pod_3_2026_10_03.py` · **Umístění:** `1–149` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D1-2 (3. 10. 2026) a model noci: 0,4 % času pod 3,0 mmol/l a 1 událost pod 3,0. Importuje `re`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanta `UTC` (ř. 27) nemá vlastní identitu. Běh `--noconftest` v docstringu je projektový pokyn, ne zde provedený běh. Nemá dekorátory, asynchronní případy ani `pytestmark`.

<a id="symbol-9f12655ac12f3f5d"></a>
#### `_blok`

**ID:** `SYMBOL-9f12655ac12f3f5d` · **Umístění:** `30–33` · **Druh:** funkce · **Role:** pomocná definice

Vstupy `tbr1` a `tbr2` (% času pod 3,9 a pod 3,0 mmol/l). Vrátí souhrn časového bloku: TIR 90 %, pod 3,9 a pod 3,0 podle vstupů, TAR `10.0 - tbr1` %, průměr 7,0 mmol/l, 500 měření, pod cílem `tbr1` % a minimum 2,9 mmol/l. Použití podle výskytu jména ve zdroji: v definici [`_render`](#symbol-f73bd1929e182c9e).

<a id="symbol-ca8eac1936954094"></a>
#### `_udalost`

**ID:** `SYMBOL-ca8eac1936954094` · **Umístění:** `36–42` · **Druh:** funkce · **Role:** pomocná definice

Vrátí jednu pevnou událost pod 3,0: 20. 9. 2026 02:00–02:20 UTC (místně 04:00), 20 min, nadir 2,8 mmol/l, úroveň 2, hodina 4, noční, ne pozdní večer ani přes půlnoc, konec pozorován, neprobíhá na konci dat a není prodloužená. Použití podle výskytu jména ve zdroji: v definici [`_render`](#symbol-f73bd1929e182c9e).

<a id="symbol-f73bd1929e182c9e"></a>
#### `_render`

**ID:** `SYMBOL-f73bd1929e182c9e` · **Umístění:** `45–69` · **Druh:** funkce · **Role:** pomocná definice

Klíčové vstupy: dvojice `noc`, `den` a `vecer` (% pod 3,9 a pod 3,0 pro blok; výchozí 2,0 a 0,4, 1,0 a 0,0, 1,0 a 0,0), `tbr1` (1,5 %), `tbr2` (0,4 %), `l2` (počet událostí pod 3,0, výchozí 1), `age_group` (výchozí žádná) a `locale` (`cs`). Sestaví `advanced` s cílem 3,9–10,0 mmol/l, případnou `age_group`, `tir_std_pct` 90, bloky `night_stats`, `day_stats` a `late_evening_stats` z `_blok`, `hypo_level2` a `hypo_count` rovnými `l2` a `l2` kopiemi `_udalost()`. Data [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní mají souhrn [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 90 %, pod 3,9 `tbr1` %, pod 3,0 `tbr2` %, TAR `10.0 - tbr1` %, 4000 měření, průměr 7,0 mmol/l, senzor 95 %). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití podle výskytu jména ve zdroji: 6 z 7 případů modulu ([`test_model_noc_0_4_procenta_bez_varovne_barvy_2026_10_03`](#symbol-5cc018d7676a36b3), [`test_model_banner_a_nocni_l2_dal_cervene_2026_10_03`](#symbol-ec17f9002ae7e740), [`test_karty_cervene_od_prahu_2026_10_03`](#symbol-555b557d92040409), [`test_senior_pod_3_9_cervene_od_1_procenta_2026_10_03`](#symbol-a2cea84d7fb4d5f8), [`test_banner_bez_udalosti_a_nizke_tbr_neni_2026_10_03`](#symbol-7d09b5721d3ee005), [`test_anglicky_banner_d1_2_2026_10_03`](#symbol-fc64342422e2817d)).

<a id="symbol-924e8a4f4e4f07d9"></a>
#### `_pod30`

**ID:** `SYMBOL-924e8a4f4e4f07d9` · **Umístění:** `72–75` · **Druh:** funkce · **Role:** pomocná definice

Docstring: barvy všech hodnot „pod 3,0“ na kartách. Regulárním výrazem najde v HTML výskyty `pod 3,0: <span style="color:X;font-weight:N">hodnota%</span>` pro zadanou hodnotu (s desetinnou čárkou, escapovanou) a vrátí seznam barev X v pořadí výskytu. Použití podle výskytu jména ve zdroji: 2 z 7 případů modulu ([`test_model_noc_0_4_procenta_bez_varovne_barvy_2026_10_03`](#symbol-5cc018d7676a36b3), [`test_karty_cervene_od_prahu_2026_10_03`](#symbol-555b557d92040409)).

<a id="symbol-676959ae21473fd6"></a>
#### `_kpi_tbr2`

**ID:** `SYMBOL-676959ae21473fd6` · **Umístění:** `78–80` · **Druh:** funkce · **Role:** pomocná definice

Najde v HTML popisek KPI dlaždice TBR2 (vzor `text-transform:uppercase">TBR2</div>`) a vrátí 200 znaků před ním a 400 za ním. Když popisek chybí, `index` vyhodí výjimku a případ selže. Použití podle výskytu jména ve zdroji: 2 z 7 případů modulu ([`test_model_noc_0_4_procenta_bez_varovne_barvy_2026_10_03`](#symbol-5cc018d7676a36b3), [`test_karty_cervene_od_prahu_2026_10_03`](#symbol-555b557d92040409)).

## Modul 2: `test_d1_3_kauzalni_vety_2026_10_03.py`

**Zdroj:** `backend/tests/test_d1_3_kauzalni_vety_2026_10_03.py`

Serverový modul hlídá D1-3: věty o spánku a Wellness Score v reportu netvrdí příčinu („způsobuje / zvyšuje inzulinovou rezistenci“), ale popisují souvislost v datech, a stará citace „Spiegel K. et al. Sleep 2005“ není v reportu ani v katalogu textů. Strážní seznam `ZAKAZANE` (ř. 30–52) obsahuje kauzální fráze D1-3 a podle komentářů ř. 34–36 a 43–45 byl rozšířen o fráze D2-5 a D3-2. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Katalogy `locales.cs.REPORT_TEXTS` a `locales.en.REPORT_TEXTS` a registr zdrojů `services.report_zdroje.ZDROJE` se zde nečetly. Helper `_render` importuje i modul [`test_d2_4_citace_spanku_2026_10_03.py`](#pymodule-backend-tests-test-d2-4-citace-spanku-2026-10-03) téže stránky. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-9920462b92d28542"></a>
#### 1. Strážní test: žádná kauzální věta v reportu

**ID:** `SYMBOL-9920462b92d28542` · **Funkce:** `83–89` · **Dekorátor:** ř. 81–82 · **Původní název:** `test_strazni_zadna_kauzalni_veta_v_reportu_2026_10_03`

**Příprava:** Dva dekorátory `pytest.mark.parametrize` dávají čtyři kombinace `locale` (`cs`, `en`) a `sleep` (`True`, `False`); HTML z `_render` převedené na malá písmena.

**Požadovaný assert contract:** Žádná fráze ze `ZAKAZANE` v HTML není; HTML neobsahuje `spiegel k. et al` ani `sleep 2005`.

**Meze:** Fráze se hledají v celém HTML na malých písmenech, jen pro jeden model dat. Komentář ř. 87–88 uvádí, že jméno Spiegel smí být v oddílu „Zdroje“ (L4-42); test proto samotné jméno nehledá. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-f7e188a02545132b"></a>
#### 2. Strážní test katalogů textů

**ID:** `SYMBOL-f7e188a02545132b` · **Funkce:** `92–98` · **Původní název:** `test_strazni_katalog_locales_2026_10_03`

**Příprava:** Projde všechny klíče `loc_cs.REPORT_TEXTS` a `loc_en.REPORT_TEXTS`.

**Požadovaný assert contract:** Text žádného klíče (na malých písmenech) neobsahuje frázi ze `ZAKAZANE` ani `spiegel`.

**Meze:** Kontroluje jen katalogy `REPORT_TEXTS`, ne texty zapsané přímo v šabloně reportu. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-4a4a4fa48ff5f5c9"></a>
#### 3. Spánek: popis dat v češtině

**ID:** `SYMBOL-4a4a4fa48ff5f5c9` · **Funkce:** `101–107` · **Původní název:** `test_spanek_popis_dat_cs_2026_10_03`

**Příprava:** `_render("cs", sleep=True)`.

**Požadovaný assert contract:** HTML obsahuje `souvislost ve vašich datech, ne příčina` a `ve dnech s kratším spánkem bývá ranní glykemie` a neobsahuje `tvych datech` ani `Spánková deprivace`.

**Meze:** Komentář ř. 103 (R2-d, 7. 10. 2026) uvádí vykání. Docstring modulu (ř. 9) dál cituje znění „souvislost v tvých datech, ne příčina“; platí kód (FIND-D3-1630). Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-670d0ba3a614c7e9"></a>
#### 4. Wellness Score: popis dat v češtině

**ID:** `SYMBOL-670d0ba3a614c7e9` · **Funkce:** `110–113` · **Původní název:** `test_wellness_popis_dat_cs_2026_10_03`

**Příprava:** `_render("cs", sleep=True)`.

**Požadovaný assert contract:** HTML obsahuje `Ve dnech s nižším Wellness Score (únava, stres, špatný spánek)` a neobsahuje `Snizene Wellness Score`.

**Meze:** Hledá jen začátek věty; její pokračování test nekontroluje. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-d2745bdc3561977f"></a>
#### 5. Bez dat spánku chybí stará interpretace

**ID:** `SYMBOL-d2745bdc3561977f` · **Funkce:** `116–118` · **Původní název:** `test_spanek_bez_dat_popis_cs_2026_10_03`

**Příprava:** `_render("cs", sleep=False)`.

**Požadovaný assert contract:** HTML neobsahuje `Interpretace vlivu spánku na inzulinovou rezistenci`.

**Meze:** Negativní kontrola jednoho textu; co se zobrazí místo něj, test neověřuje. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-3c8db913f4f56acd"></a>
#### 6. Anglický report: popis dat bez češtiny

**ID:** `SYMBOL-3c8db913f4f56acd` · **Funkce:** `121–126` · **Původní název:** `test_anglicky_report_popis_dat_bez_cestiny_2026_10_03`

**Příprava:** `_render("en", sleep=True)`; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** HTML obsahuje `an association in your data, not a cause` a `On days with a lower Wellness Score` a `_czech_hits(html) == []`.

**Meze:** Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-ff2b7af913812382"></a>
#### 7. Citace ke spánku je v registru jako L4-42

**ID:** `SYMBOL-ff2b7af913812382` · **Funkce:** `129–135` · **Původní název:** `test_citace_spanku_v_registru_je_l4_42_2026_10_03`

**Příprava:** Čte registr `report_zdroje.ZDROJE` přímo, bez reportu.

**Požadovaný assert contract:** `ZDROJE["L4-42"]` obsahuje `J Appl Physiol` a `doi:10.1152/japplphysiol.00660.2005`; žádná hodnota registru neobsahuje na malých písmenech `sleep 2005`.

**Meze:** Docstring případu uvádí dřívější název `test_citace_spanku_v_registru_neni` a doplnění položky auditorem 3. 10. Věta docstringu modulu (ř. 9–10), že obecná věta o literatuře je bez citace, protože položka v registru chybí, je zastaralá; platí kód (FIND-D3-1630). Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d1-3-kauzalni-vety-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d1_3_kauzalni_vety_2026_10_03.py` · **Umístění:** `1–135` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D1-3 a změnu kauzálních vět na popis dat. Importuje `pytest`, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, `locales.cs` a `locales.en` jako `loc_cs` a `loc_en` a `services.report_zdroje`. Konstanty `UTC` (ř. 27) a `ZAKAZANE` (ř. 30–52, 30 frází) nemají vlastní identitu. Jeden případ má dva dekorátory `pytest.mark.parametrize` (ř. 81–82). Běh `--noconftest` v docstringu je projektový pokyn. Nemá asynchronní případy ani `pytestmark`.

<a id="symbol-a9378215d81609b3"></a>
#### `_render`

**ID:** `SYMBOL-a9378215d81609b3` · **Umístění:** `55–78` · **Druh:** funkce · **Role:** pomocná definice

Vstupy `locale` a klíčový `sleep`. Sestaví `advanced` s cílem 3,9–10,0 mmol/l, `tir_std_pct` 80, korelací stresu `stress_cgm` (r 0,2, n 12, bez párů) a jedním Wellness Score 60 (20. 9. 2026). Při `sleep=True` přidá `sleep_cgm`: dostupné, r −0,4, n 10, průměrný spánek 7,0 a 10 párů se spánkem 6,0 až 6,9 a glykémií 7,0 mmol/l (jednotku spánku test neuvádí). Data [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní mají souhrn [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 80 %, TBR 1 %, TAR 19 %, 4000 měření, průměr 6,5 mmol/l, senzor 95 %). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v zadaném jazyce. Použití podle výskytu jména ve zdroji: 5 z 7 případů modulu ([`test_strazni_zadna_kauzalni_veta_v_reportu_2026_10_03`](#symbol-9920462b92d28542), [`test_spanek_popis_dat_cs_2026_10_03`](#symbol-4a4a4fa48ff5f5c9), [`test_wellness_popis_dat_cs_2026_10_03`](#symbol-670d0ba3a614c7e9), [`test_spanek_bez_dat_popis_cs_2026_10_03`](#symbol-d2745bdc3561977f), [`test_anglicky_report_popis_dat_bez_cestiny_2026_10_03`](#symbol-3c8db913f4f56acd)). Mimo tento modul ho importuje modul `test_d2_4_citace_spanku_2026_10_03.py` a volají ho jeho případy [2](#symbol-d2fb55c92f837116) a [3](#symbol-f72ee4ffdb81708f).

## Modul 3: `test_d1_6_metric_trend_metodika_2026_10_03.py`

**Zdroj:** `backend/tests/test_d1_6_metric_trend_metodika_2026_10_03.py`

Serverový modul hlídá D1-6: endpoint `GET /statistics/metric-trend` (funkce [`get_metric_trend`](../backend/statistiky-signaly-trendy.md#symbol-7bd9b01fd53f0ce9)) vrací u každého bodu pole `metodika` podle téže funkce jako tabulka „Trend metrik mezi reporty“ ([`_metodika_snimku`](../backend/report-prahy.md#symbol-db172642053cf77c)) a v odpovědi pole `zlom_metodiky`. Případy volají produkční funkci přes `asyncio.run` s falešnou session `_Db` a s náhradou `resolve_user_timezone`, která vrací pásmo `Europe/Prague`. Docstring uvádí, že změna je aditivní a mobil endpoint dnes nevolá. Modul nepoužívá skutečnou databázi ani HTTP klienta (docstring: falešná session). Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-2bbc42e3f5909b49"></a>
#### 1. Body trendu nesou metodiku podle data

**ID:** `SYMBOL-2bbc42e3f5909b49` · **Funkce:** `52–59` · **Původní název:** `test_body_nesou_metodiku_podle_data_2026_10_03`

**Příprava:** `_trend` se třemi snímky: 1. 10. 2026 (`tir_pct` 70,0), 2. 10. (72,0) a 4. 10. (75,0), žádný s klíčem `metodika`.

**Požadovaný assert contract:** Metodiky bodů jsou `[1, None, 2]` a `out.zlom_metodiky == "2026-10-02"`.

**Meze:** Hodnoty TIR v % se v tomto případě neasertují. Pořadí bodů odpovídá pořadí řádků atrapy; řazení dotazem test nedokládá. Vazba: [CALC-METRIC-TREND-API](../../technika/statistiky-signaly-trendy.md).

<a id="symbol-676ecc55788aceae"></a>
#### 2. Klíč metodika má přednost před datem

**ID:** `SYMBOL-676ecc55788aceae` · **Funkce:** `62–64` · **Původní název:** `test_klic_metodika_prebije_datum_2026_10_03`

**Příprava:** `_trend` s jedním snímkem 2. 10. 2026 s `tir_pct` 72,0 a `metodika` 2.

**Požadovaný assert contract:** `out.points[0].metodika == 2`.

**Meze:** Jen přechodový den 2. 10. (bez klíče by podle případu 1 byl `None`) a jedna hodnota klíče. Vazba: [CALC-METRIC-TREND-API](../../technika/statistiky-signaly-trendy.md).

<a id="symbol-cf4263f6a50a8173"></a>
#### 3. Stará pole odpovědi zůstávají

**ID:** `SYMBOL-cf4263f6a50a8173` · **Funkce:** `67–72` · **Původní název:** `test_stara_pole_beze_zmeny_2026_10_03`

**Příprava:** `_trend` s jedním snímkem 20. 9. 2026 s `tir_pct` 62,0.

**Požadovaný assert contract:** `out.metric == "tir_pct"`, `out.period_days == 14` a `out.months == 36`; první bod má `date == "2026-09-20"` a `value == 62.0` a `model_dump()` bodu má přesně klíče `date`, `value` a `metodika`.

**Meze:** Metodiku tohoto bodu test neasertuje. Hodnota je TIR v %. Vazba: [CALC-METRIC-TREND-API](../../technika/statistiky-signaly-trendy.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d1-6-metric-trend-metodika-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d1_6_metric_trend_metodika_2026_10_03.py` · **Umístění:** `1–72` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D1-6 (z OPRAVY-OPR-3) a očekávání: snímky 1. 10. a 4. 10. dávají body s metodikou 1 a 2, snímek 2. 10. bez klíče `metodika` dává `None`, klíč `metodika` přebije datum a stará pole zůstávají. Importuje `asyncio`, `date`, `SimpleNamespace`, `ZoneInfo` a `routers.statistics` jako `st`. Modulové konstanty nemá. Všechny tři případy žádají vestavěnou fixture `monkeypatch`. Nemá dekorátory, asynchronní případy ani `pytestmark`.

<a id="symbol-c79b941909967123"></a>
#### `_Vysledek`

**ID:** `SYMBOL-c79b941909967123` · **Umístění:** `22–27` · **Druh:** třída · **Role:** pomocná definice

Náhrada výsledku `db.execute()` s řádky pro `fetchall()`. Použití podle výskytu jména ve zdroji: v definici [`_Db.execute`](#symbol-a583d33a0bef85e2).

<a id="symbol-eda32c1dc787118c"></a>
#### `_Vysledek.__init__`

**ID:** `SYMBOL-eda32c1dc787118c` · **Umístění:** `23–24` · **Druh:** funkce · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-c79b941909967123)

Uloží předané řádky beze změny.

<a id="symbol-24654ee705b04d2b"></a>
#### `_Vysledek.fetchall`

**ID:** `SYMBOL-24654ee705b04d2b` · **Umístění:** `26–27` · **Druh:** funkce · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-c79b941909967123)

Vrátí uložený seznam řádků (týž objekt, ne kopii). Test ji přímo nevolá; volá ji produkční kód.

<a id="symbol-10d779b85098599e"></a>
#### `_Db`

**ID:** `SYMBOL-10d779b85098599e` · **Umístění:** `30–35` · **Druh:** třída · **Role:** pomocná definice

Náhrada asynchronní DB session: každé `execute` vrátí `_Vysledek` se stejnými připravenými řádky. Dotaz ani parametry nečte, takže test nedokládá obsah SQL ani jeho řazení. Použití podle výskytu jména ve zdroji: v definici [`_trend`](#symbol-dd03fb1a1d5ec804).

<a id="symbol-cdae4e79cdc072b3"></a>
#### `_Db.__init__`

**ID:** `SYMBOL-cdae4e79cdc072b3` · **Umístění:** `31–32` · **Druh:** funkce · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-10d779b85098599e)

Uloží připravené řádky.

<a id="symbol-a583d33a0bef85e2"></a>
#### `_Db.execute`

**ID:** `SYMBOL-a583d33a0bef85e2` · **Umístění:** `34–35` · **Druh:** asynchronní funkce · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-10d779b85098599e)

Přijme libovolné argumenty a vrátí `_Vysledek` s uloženými řádky. Test ji přímo nevolá; volá ji produkční kód.

<a id="symbol-dd03fb1a1d5ec804"></a>
#### `_trend`

**ID:** `SYMBOL-dd03fb1a1d5ec804` · **Umístění:** `38–45` · **Druh:** funkce · **Role:** pomocná definice

Vstupy: fixture `monkeypatch` a seznam řádků snímků. Nahradí `st.resolve_user_timezone` vnořenou funkcí `_tz` a přes `asyncio.run` zavolá [`get_metric_trend`](../backend/statistiky-signaly-trendy.md#symbol-7bd9b01fd53f0ce9) s `metric="tir"`, `months=36`, `period_days=14`, uživatelem `SimpleNamespace(id=1)` a session `_Db(radky)`. Vrátí odpověď endpointu. Použití podle výskytu jména ve zdroji: 3 z 3 případů modulu ([`test_body_nesou_metodiku_podle_data_2026_10_03`](#symbol-2bbc42e3f5909b49), [`test_klic_metodika_prebije_datum_2026_10_03`](#symbol-676ecc55788aceae), [`test_stara_pole_beze_zmeny_2026_10_03`](#symbol-cf4263f6a50a8173)).

<a id="symbol-6b5ea4b3eb660d74"></a>
#### `_trend._tz`

**ID:** `SYMBOL-6b5ea4b3eb660d74` · **Umístění:** `39–40` · **Druh:** asynchronní funkce · **Role:** pomocná definice · **Vlastník:** [`_trend`](#symbol-dd03fb1a1d5ec804)

Vnořená asynchronní náhrada `resolve_user_timezone`: pro libovolnou session a uživatele vrátí `ZoneInfo("Europe/Prague")`. Vlastník `_trend` ji jen předá do `monkeypatch.setattr`; volá ji produkční kód.

<a id="symbol-dc2e58d06d646ce5"></a>
#### `_r`

**ID:** `SYMBOL-dc2e58d06d646ce5` · **Umístění:** `48–49` · **Druh:** funkce · **Role:** pomocná definice

Vstupy datum a slovník metrik. Vrátí řádek snímku jako `SimpleNamespace` s `generated_at` (datum) a `metrics`. Použití podle výskytu jména ve zdroji: 3 z 3 případů modulu ([`test_body_nesou_metodiku_podle_data_2026_10_03`](#symbol-2bbc42e3f5909b49), [`test_klic_metodika_prebije_datum_2026_10_03`](#symbol-676ecc55788aceae), [`test_stara_pole_beze_zmeny_2026_10_03`](#symbol-cf4263f6a50a8173)).

## Modul 4: `test_d2_1_pod_3_9_jedna_tabulka_2026_10_03.py`

**Zdroj:** `backend/tests/test_d2_1_pod_3_9_jedna_tabulka_2026_10_03.py`

Serverový modul hlídá D2-1: cíl času pod 3,9 mmol/l se v celém reportu bere z jedné tabulky `SEMAFOR_PRAHY_B207` (klíč `pod_3_9` 4 %, `pod_3_9_65` 1 % pro skupinu `senior`, pediatrie beze změny). Podle docstringu všechna místa reportu (KPI TBR1, souhrn, banner, pruh, insight, poznámka a pravidlo „TBR má prioritu“) porovnávají hodnotu s cílem včetně hranice a oranžová se nepoužívá. Číselný cíl vrací [`cil_pod_3_9_d21`](../backend/report-prahy.md#symbol-dee3fdbe3bb84bb6), jeho text [`cil_pod_3_9_text_d21`](../backend/report-prahy.md#symbol-2a340a0680b1a77d). Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Konstanty `_BANNER`, `_INSIGHT` a `_PRAVIDLO` (ř. 29–31) jsou hledané texty banneru, insightu a pravidla. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-0a49988e68530b9c"></a>
#### 1. Cíl pod 3,9 z tabulky B20.7

**ID:** `SYMBOL-0a49988e68530b9c` · **Funkce:** `78–87` · **Původní název:** `test_cil_z_tabulky_b207_2026_10_03`

**Příprava:** Volá [`cil_pod_3_9_d21`](../backend/report-prahy.md#symbol-dee3fdbe3bb84bb6) a [`cil_pod_3_9_text_d21`](../backend/report-prahy.md#symbol-2a340a0680b1a77d) přímo; potom fixture `monkeypatch` nastaví `SEMAFOR_PRAHY_B207["pod_3_9_65"]` na 2,0.

**Požadovaný assert contract:** `cil_pod_3_9_d21()` je 4,0 a rovná se `SEMAFOR_PRAHY_B207["pod_3_9"]`; se `senior=True` je 1,0 a rovná se `SEMAFOR_PRAHY_B207["pod_3_9_65"]`. Texty: bez argumentů `cíl &lt;4 %`, se `senior=True, velke=True` `Cíl &lt;1 % (od 65 let)` a se `senior=True, v_zavorce=True` `cíl &lt;1 %, od 65 let`. Po změně tabulky vrací `cil_pod_3_9_d21(senior=True)` 2,0 a `cil_pod_3_9_text_d21(senior=True)` `cíl &lt;2 % (od 65 let)`.

**Meze:** Hodnoty jsou procenta času pod 3,9 mmol/l. Komentář ř. 84: změna tabulky se propíše bez vlastní kopie čísla; test to ověřuje jen pro klíč `pod_3_9_65`. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-42db92314f149644"></a>
#### 2. Model: senior s 2,5 % pod 3,9

**ID:** `SYMBOL-42db92314f149644` · **Funkce:** `92–107` · **Původní název:** `test_model_senior_2_5_procenta_2026_10_03`

**Příprava:** `_render(2.5, age_group="senior")`.

**Požadovaný assert contract:** Výřez `_kpi_tbr1` obsahuje `#C62828`, `ZVYSENO` a `Cíl &lt;1 % (od 65 let)` a neobsahuje `#F57F17`. Výřez `_exec_tbr` obsahuje `&#10007; Nad cílem`, `#C62828` a `Cíl &lt;1 % (od 65 let)` a neobsahuje `Splňuje cíl`. HTML obsahuje `_BANNER`, `_INSIGHT` a `_PRAVIDLO`, dále `času &lt;3,9 mmol/L (cíl &lt;1 %, od 65 let)`, `TBR 2,5% (cíl &lt;1 %, od 65 let) | události pod 3,0` a `Nízká glykem. 2,5% — nad cílem (cíl &lt;1 %, od 65 let)`; neobsahuje `(cíl &lt;4%)` ani `Cíl &lt;4%`.

**Meze:** Komentář ř. 106 odkazuje na položku 1432 (desetinná čárka). Ve kterém místě reportu který text stojí, test mimo dva výřezy nerozlišuje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-e432b5fa31dd7c52"></a>
#### 3. Model: dospělý s 2,5 % zeleně

**ID:** `SYMBOL-e432b5fa31dd7c52` · **Funkce:** `110–118` · **Původní název:** `test_model_dospely_2_5_procenta_zelene_2026_10_03`

**Příprava:** `_render(2.5)` bez skupiny.

**Požadovaný assert contract:** Výřez `_kpi_tbr1` obsahuje `#2E7D32`, `>OK<` a `Cíl &lt;4 %` a neobsahuje `#F57F17` ani `#C62828`; HTML neobsahuje `_BANNER`, `_INSIGHT` ani `_PRAVIDLO`; výřez `_exec_tbr` obsahuje `&#10003; Splňuje cíl`, `Cíl &lt;4 %` a `#2E7D32`.

**Meze:** Jedna hodnota 2,5 %. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-7aec59b2117c5665"></a>
#### 4. Model: dospělý s přesně 4,0 % má banner

**ID:** `SYMBOL-7aec59b2117c5665` · **Funkce:** `121–129` · **Původní název:** `test_model_dospely_presne_4_procenta_banner_2026_10_03`

**Příprava:** `_render(4.0)` a pro srovnání `_render(3.9)`.

**Požadovaný assert contract:** Při 4,0 % HTML obsahuje `_BANNER`, `času &lt;3,9 mmol/L (cíl &lt;4 %)` a `_INSIGHT` a výřez `_kpi_tbr1` obsahuje `#C62828` a `ZVYSENO`; při 3,9 % HTML neobsahuje `_BANNER` ani `_INSIGHT`.

**Meze:** Hranice se zkouší jen pro dospělé, hodnotami 3,9 a 4,0 %. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-90f9fd11e5695b41"></a>
#### 5. Model: dospělý s 5 % má pravidlo TBR

**ID:** `SYMBOL-90f9fd11e5695b41` · **Funkce:** `132–135` · **Původní název:** `test_model_dospely_5_procent_pravidlo_tbr_priorita_2026_10_03`

**Příprava:** `_render(5.0)` a `_render(3.9)`.

**Požadovaný assert contract:** Při 5,0 % HTML obsahuje `Čas pod 3,9 mmol/L je 5,0% (cíl &lt;4 %). TBR má prioritu nad TIR`; při 3,9 % HTML neobsahuje `_PRAVIDLO`.

**Meze:** Docstring uvádí dřívější práh pravidla (více než 6); hodnoty mezi 4 a 5 % test nezkouší. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-6bc12c548f588c0c"></a>
#### 6. Pediatrie beze změny

**ID:** `SYMBOL-6bc12c548f588c0c` · **Funkce:** `138–143` · **Původní název:** `test_pediatrie_beze_zmeny_2026_10_03`

**Příprava:** `_render(2.5, age_group="pediatrie")` a `_render(4.0, age_group="pediatrie")`.

**Požadovaný assert contract:** Při 2,5 % HTML neobsahuje `_BANNER` a obsahuje `Pediatrie (&lt;18 let): TIR ≥70%, TBR &lt;4%<sup`; při 4,0 % `_BANNER` obsahuje.

**Meze:** Komentář ř. 141 (D6-9): dřív text „ADA 2025 pediatrie“, nyní citace L4-01; test kontroluje jen začátek horního indexu, ne číslo citace. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-5825b1a0e7905d50"></a>
#### 7. Cíl TBR v datech z tabulky

**ID:** `SYMBOL-5825b1a0e7905d50` · **Funkce:** `146–152` · **Původní název:** `test_tbr_goal_v_datech_z_tabulky_2026_10_03`

**Příprava:** Načte zdrojový text modulu `routers.export_report` přes `inspect.getsource`.

**Požadovaný assert contract:** Zdrojový text neobsahuje `"<1%", "senior"` ani `"<4%", "dospělí"` a formát `f'<{er.SEMAFOR_PRAHY_B207["pod_3_9_65"]:g}%'` dává `<1%`.

**Meze:** Kontrola zdrojového textu: hledá jen dvě pevná znění, jiný zápis natvrdo by nezachytila. Docstring uvádí, že jde o text `user_profile.tbr_goal`; samotné pole v datech test nečte. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-1dadd2fa11e0479c"></a>
#### 8. Anglický report D2-1 bez češtiny

**ID:** `SYMBOL-1dadd2fa11e0479c` · **Funkce:** `155–164` · **Původní název:** `test_anglicky_report_bez_cestiny_d2_1_2026_10_03`

**Příprava:** Tři anglické rendery (2,5 % se skupinou `senior`, 5,0 % a 2,5 % bez skupiny) a znovu `_render(2.5, age_group="senior", locale="en")`; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** Pro všechny tři rendery `_czech_hits(html) == []`; poslední HTML obsahuje `Target &lt;1 % (age 65+)`, `of time &lt;3.9 mmol/L (target &lt;1 %, age 65+)` a `TBR takes priority over TIR` a neobsahuje `od 65 let` ani `cíl &lt;`.

**Meze:** Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d2-1-pod-3-9-jedna-tabulka-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d2_1_pod_3_9_jedna_tabulka_2026_10_03.py` · **Umístění:** `1–164` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D2-1 a čtyři modely (65+ s 2,5 %, dospělý s 2,5 %, dospělý s přesně 4,0 % a dospělý s 5 %). Importuje `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC`, `_BANNER`, `_INSIGHT` a `_PRAVIDLO` (ř. 27–31) nemají vlastní identitu. Jeden případ žádá vestavěnou fixture `monkeypatch`. Běh `--noconftest` v docstringu je projektový pokyn. Nemá dekorátory, asynchronní případy ani `pytestmark`.

<a id="symbol-77196a8428fdf288"></a>
#### `_blok`

**ID:** `SYMBOL-77196a8428fdf288` · **Umístění:** `34–37` · **Druh:** funkce · **Role:** pomocná definice

Vstup `tbr1` (% času pod 3,9 mmol/l). Vrátí souhrn časového bloku: TIR 90 %, pod 3,9 `tbr1` %, pod 3,0 0 %, TAR `10.0 - tbr1` %, průměr 7,0 mmol/l, 500 měření, pod cílem `tbr1` % a minimum 3,5 mmol/l. Použití podle výskytu jména ve zdroji: v definici [`_render`](#symbol-af6c6f95c60f0f06).

<a id="symbol-af6c6f95c60f0f06"></a>
#### `_render`

**ID:** `SYMBOL-af6c6f95c60f0f06` · **Umístění:** `40–62` · **Druh:** funkce · **Role:** pomocná definice

Vstupy `tbr1` (% času pod 3,9 mmol/l v souhrnu), klíčové `age_group` (výchozí žádná) a `locale` (`cs`). Sestaví `advanced` s cílem 3,9–10,0 mmol/l, případnou `age_group`, `tir_std_pct` 90, třemi bloky `_blok(0.5)` a bez hyp (`hypo_level2` 0, `hypo_count` 0, prázdné `hypo_events_l2`). Data [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní mají souhrn [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 90 %, pod 3,9 `tbr1` %, pod 3,0 0 %, TAR `10.0 - tbr1` %, 4000 měření, průměr 7,0 mmol/l, senzor 95 %). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití podle výskytu jména ve zdroji: 6 z 8 případů modulu ([`test_model_senior_2_5_procenta_2026_10_03`](#symbol-42db92314f149644), [`test_model_dospely_2_5_procenta_zelene_2026_10_03`](#symbol-e432b5fa31dd7c52), [`test_model_dospely_presne_4_procenta_banner_2026_10_03`](#symbol-7aec59b2117c5665), [`test_model_dospely_5_procent_pravidlo_tbr_priorita_2026_10_03`](#symbol-90f9fd11e5695b41), [`test_pediatrie_beze_zmeny_2026_10_03`](#symbol-6bc12c548f588c0c), [`test_anglicky_report_bez_cestiny_d2_1_2026_10_03`](#symbol-1dadd2fa11e0479c)).

<a id="symbol-5cce78d92d964071"></a>
#### `_exec_tbr`

**ID:** `SYMBOL-5cce78d92d964071` · **Umístění:** `65–68` · **Druh:** funkce · **Role:** pomocná definice

Docstring: dlaždice TBR v Executive Summary (`_tbr1_exec_status`). Najde popisek `letter-spacing:.5px">TBR</div>` a vrátí 500 znaků od jeho začátku. Když popisek chybí, `index` vyhodí výjimku. Použití podle výskytu jména ve zdroji: 2 z 8 případů modulu ([`test_model_senior_2_5_procenta_2026_10_03`](#symbol-42db92314f149644), [`test_model_dospely_2_5_procenta_zelene_2026_10_03`](#symbol-e432b5fa31dd7c52)).

<a id="symbol-3f47d3c22ff83ef5"></a>
#### `_kpi_tbr1`

**ID:** `SYMBOL-3f47d3c22ff83ef5` · **Umístění:** `71–73` · **Druh:** funkce · **Role:** pomocná definice

Najde v HTML popisek KPI dlaždice TBR1 (vzor `text-transform:uppercase">TBR1</div>`) a vrátí 200 znaků před ním a 420 za ním. Když popisek chybí, `index` vyhodí výjimku a případ selže. Použití podle výskytu jména ve zdroji: 3 z 8 případů modulu ([`test_model_senior_2_5_procenta_2026_10_03`](#symbol-42db92314f149644), [`test_model_dospely_2_5_procenta_zelene_2026_10_03`](#symbol-e432b5fa31dd7c52), [`test_model_dospely_presne_4_procenta_banner_2026_10_03`](#symbol-7aec59b2117c5665)).

## Modul 5: `test_d2_2_stacking_minimum_2026_10_03.py`

**Zdroj:** `backend/tests/test_d2_2_stacking_minimum_2026_10_03.py`

Serverový modul hlídá D2-2 u karty „Dávka na dávku“ (stacking). Konstanta `STACKING_MIN_ZNAMYCH_DAVEK` je 20 (podle docstringu pragmatické minimum majitele, ne konsenzus). Pod tímto počtem dávek se známým aktivním inzulinem, nebo když klíč chybí, ukazuje karta „málo dat“ bez procenta, barvy, insightu a pravidla. Od 20 dávek je procento bez barvy (`#333`) a insight i pravidlo nesou větu „k z n … (u m …)“. Výpočet `stacking_pct` se podle docstringu nemění. Statistiku počítá [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) nad atrapou `_FakeDb`, dostatek dat posuzuje [`stacking_dost_dat_d22`](../backend/report-souvislosti.md#symbol-917f49c78060a834). Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Konstanty `_INSIGHT` a `_PRAVIDLO` (ř. 34–35) jsou hledané texty insightu a pravidla. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-c657493161f8adba"></a>
#### 1. Konstanta minima a jeden zdroj

**ID:** `SYMBOL-c657493161f8adba` · **Funkce:** `88–96` · **Původní název:** `test_konstanta_a_jeden_zdroj_2026_10_03`

**Příprava:** Volá [`stacking_dost_dat_d22`](../backend/report-souvislosti.md#symbol-917f49c78060a834) přímo se slovníky statistik; potom fixture `monkeypatch` nastaví `er.STACKING_MIN_ZNAMYCH_DAVEK` na 5.

**Požadovaný assert contract:** `er.STACKING_MIN_ZNAMYCH_DAVEK == 20`; `stacking_dost_dat_d22` vrací `True` pro `{"doses_with_iob": 20}`, `False` pro 19 a `False` pro `{"has_data": True}` bez počtu; po změně konstanty na 5 vrací `True` pro 6; zdrojový text [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) (`inspect.getsource`) jméno konstanty neobsahuje.

**Meze:** Komentář ř. 92 váže chybějící klíč na DK11. Komentář ř. 95 říká, že výpočet `stacking_pct` se nemění; test to dokládá jen nepřítomností jména konstanty ve zdroji funkce. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-cf76f2fb94f37faf"></a>
#### 2. Model: 2 známé dávky dávají „málo dat“

**ID:** `SYMBOL-cf76f2fb94f37faf` · **Funkce:** `101–114` · **Původní název:** `test_model_2_zname_malo_dat_2026_10_03`

**Příprava:** `_stats(zname=2, stacking=1)`: 60 dávek, IOB známý u 2, z toho 1 nad prahem; HTML z `_render`.

**Požadovaný assert contract:** Statistika má `stacking_pct == 50.0` a `has_data is True`. Výřez `_karta` obsahuje `málo dat: 2 dávky se známým aktivním inzulinem (u 58 dávek neznámý; potřeba &#8805; 20)` a neobsahuje `50%`, `#C62828`, `#E65100` ani `#2E7D32`; HTML neobsahuje `_INSIGHT` ani `_PRAVIDLO`.

**Meze:** Komentáře ř. 106–109 (D3-3 a D4-5 b) uvádějí pozdější změny textu karty. Docstring modulu (ř. 8–9) dál uvádí starší znění „malo dat: {n} davek … (potreba ≥ 20)“; platí kód (FIND-D3-1631). Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-37b2812ee8bf471b"></a>
#### 3. Model: 30 známých dávek bez barvy a s větou

**ID:** `SYMBOL-37b2812ee8bf471b` · **Funkce:** `117–128` · **Původní název:** `test_model_30_znamych_bez_barvy_s_vetou_2026_10_03`

**Příprava:** `_stats(zname=30, stacking=12)`: 60 dávek, IOB známý u 30, z toho 12 nad prahem.

**Požadovaný assert contract:** `stacking_pct == 40.0`; HTML obsahuje `color:#333">40%</div>` a neobsahuje `color:#C62828">40%</div>`; věta `12 z 30 dávek se známým aktivním inzulinem (u 30 dávek neznámý)` je do 600 znaků za `_INSIGHT` i do 300 znaků za `_PRAVIDLO`; výřez `_karta` neobsahuje `málo dat`.

**Meze:** Podíl je v %, jmenovatel jsou dávky se známým IOB (12 z 30). Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-a6ad1bf2ea70f302"></a>
#### 4. Hranice 19 a 20 známých dávek

**ID:** `SYMBOL-a6ad1bf2ea70f302` · **Funkce:** `131–138` · **Původní název:** `test_hranice_19_a_20_2026_10_03`

**Příprava:** `_stats(zname=19, stacking=10)` a `_stats(zname=20, stacking=10)`.

**Požadovaný assert contract:** Při 19 výřez karty obsahuje `málo dat: 19 dávek` a HTML nemá `_INSIGHT` ani `_PRAVIDLO`; při 20 výřez karty `málo dat` neobsahuje a HTML obsahuje `color:#333">50%</div>`, `_INSIGHT` i `_PRAVIDLO`.

**Meze:** Jen dvě hodnoty kolem hranice; podíl 50 % je nad hranicí insightu z docstringu (více než 20 %). Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-4b6923ff3149abd7"></a>
#### 5. Starší data bez klíče dávají „málo dat“

**ID:** `SYMBOL-4b6923ff3149abd7` · **Funkce:** `141–147` · **Původní název:** `test_starsi_payload_bez_klice_malo_dat_2026_10_03`

**Příprava:** Ruční slovník bez `doses_with_iob`: `has_data` `True`, `stacking_pct` 40,0, 12 událostí, prázdný seznam událostí a práh 1,5 U.

**Požadovaný assert contract:** Výřez karty obsahuje `málo dat: počet dávek se známým aktivním inzulinem chybí v datech` a neobsahuje `40%`; HTML nemá `_INSIGHT` ani `_PRAVIDLO`.

**Meze:** Jeden ruční slovník; statistika se zde nepočítá. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-160be72bd8d5e8f2"></a>
#### 6. Anglický report D2-2

**ID:** `SYMBOL-160be72bd8d5e8f2` · **Funkce:** `150–161` · **Původní název:** `test_anglicky_report_d2_2_2026_10_03`

**Příprava:** Anglické rendery tří statistik: `_stats(zname=2, stacking=1)`, `_stats(zname=30, stacking=12)` a ruční slovník bez `doses_with_iob`; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** Pro všechny tři `_czech_hits(html) == []` a HTML neobsahuje `málo dat`; render pro 2 známé dávky obsahuje `too little data: 2 doses with known active insulin (unknown for 58 doses; needed &#8805; 20)`.

**Meze:** Komentář ř. 159 (D3-3) uvádí dřívější znění. Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d2-2-stacking-minimum-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d2_2_stacking_minimum_2026_10_03.py` · **Umístění:** `1–161` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D2-2 a modely se 60 dávkami: 2 známé s 1 stackingem („málo dat“), 30 známých s 12 stackingy (40 % bez barvy) a hranici 19 a 20. Importuje `asyncio`, `inspect`, `SimpleNamespace`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC`, `T0` (20. 9. 2026 08:00 UTC), `_INSIGHT` a `_PRAVIDLO` (ř. 31–35) nemají vlastní identitu. Asynchronní [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) spouští `_stats` přes `asyncio.run`; případy samy jsou synchronní. Jeden případ žádá vestavěnou fixture `monkeypatch`. Nemá dekorátory ani `pytestmark`.

<a id="symbol-a8b2c9352f5cce32"></a>
#### `_Vysledek`

**ID:** `SYMBOL-a8b2c9352f5cce32` · **Umístění:** `38–43` · **Druh:** třída · **Role:** pomocná definice

Náhrada výsledku `db.execute()` s jedinou hodnotou pro `scalar()`. Použití podle výskytu jména ve zdroji: v definici [`_FakeDb.execute`](#symbol-b5d7aa9c2cb17c24).

<a id="symbol-a5c5624d91d8a6a3"></a>
#### `_Vysledek.__init__`

**ID:** `SYMBOL-a5c5624d91d8a6a3` · **Umístění:** `39–40` · **Druh:** funkce · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-a8b2c9352f5cce32)

Uloží předanou hodnotu beze změny.

<a id="symbol-8e46b24a14d8834e"></a>
#### `_Vysledek.scalar`

**ID:** `SYMBOL-8e46b24a14d8834e` · **Umístění:** `42–43` · **Druh:** funkce · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-a8b2c9352f5cce32)

Vrátí uloženou hodnotu (IOB v U nebo `None` = neznámý). Test ji přímo nevolá; volá ji produkční kód.

<a id="symbol-57acb09cad011544"></a>
#### `_FakeDb`

**ID:** `SYMBOL-57acb09cad011544` · **Umístění:** `46–51` · **Druh:** třída · **Role:** pomocná definice

Náhrada asynchronní DB session: každé `execute` vrátí `_Vysledek` s další hodnotou IOB z připraveného seznamu (U, `None` = neznámý). Dotaz ani parametry nečte, takže test nedokládá obsah SQL. Použití podle výskytu jména ve zdroji: v definici [`_stats`](#symbol-50475a7c6fe8b19d).

<a id="symbol-f1ab8b0f4bcb0898"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-f1ab8b0f4bcb0898` · **Umístění:** `47–48` · **Druh:** funkce · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-57acb09cad011544)

Vstup: seznam hodnot IOB. Uloží z něj iterátor.

<a id="symbol-b5d7aa9c2cb17c24"></a>
#### `_FakeDb.execute`

**ID:** `SYMBOL-b5d7aa9c2cb17c24` · **Umístění:** `50–51` · **Druh:** asynchronní funkce · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-57acb09cad011544)

Přijme libovolné argumenty a vrátí `_Vysledek(next(...))`; po vyčerpání seznamu by vyhodila `StopIteration`. Test ji přímo nevolá; volá ji produkční kód.

<a id="symbol-50475a7c6fe8b19d"></a>
#### `_stats`

**ID:** `SYMBOL-50475a7c6fe8b19d` · **Umístění:** `54–59` · **Druh:** funkce · **Role:** pomocná definice

Docstring: `celkem` dávek, IOB známý u `zname`, z toho `stacking` nad prahem. Vytvoří `celkem` (výchozí 60) dávek po 2,0 U každé 3 h od `T0` a seznam IOB před dávkou: `stacking` krát 3,0 U, (`zname` − `stacking`) krát 0,5 U a zbytek `None`. Přes `asyncio.run` vrátí výsledek [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) pro uživatele 1 s atrapou `_FakeDb`. Použití podle výskytu jména ve zdroji: 4 z 6 případů modulu ([`test_model_2_zname_malo_dat_2026_10_03`](#symbol-cf76f2fb94f37faf), [`test_model_30_znamych_bez_barvy_s_vetou_2026_10_03`](#symbol-37b2812ee8bf471b), [`test_hranice_19_a_20_2026_10_03`](#symbol-a6ad1bf2ea70f302), [`test_anglicky_report_d2_2_2026_10_03`](#symbol-160be72bd8d5e8f2)).

<a id="symbol-7109abce11d24d20"></a>
#### `_render`

**ID:** `SYMBOL-7109abce11d24d20` · **Umístění:** `62–78` · **Druh:** funkce · **Role:** pomocná definice

Vstupy: slovník statistik stackingu a jazyk (výchozí `cs`). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 80 %, TBR 1 %, TAR 19 %, 4000 měření, průměr 6,5 mmol/l, senzor 95 %) a s `advanced` obsahujícím cíl 3,9–10,0 mmol/l, `tir_std_pct` 80 a `stacking_stats`. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití podle výskytu jména ve zdroji: 5 z 6 případů modulu ([`test_model_2_zname_malo_dat_2026_10_03`](#symbol-cf76f2fb94f37faf), [`test_model_30_znamych_bez_barvy_s_vetou_2026_10_03`](#symbol-37b2812ee8bf471b), [`test_hranice_19_a_20_2026_10_03`](#symbol-a6ad1bf2ea70f302), [`test_starsi_payload_bez_klice_malo_dat_2026_10_03`](#symbol-4b6923ff3149abd7), [`test_anglicky_report_d2_2_2026_10_03`](#symbol-160be72bd8d5e8f2)).

<a id="symbol-bd689e1ff1912ead"></a>
#### `_karta`

**ID:** `SYMBOL-bd689e1ff1912ead` · **Umístění:** `81–83` · **Druh:** funkce · **Role:** pomocná definice

Najde v HTML text `bolusů se stackingem` a vrátí 400 znaků před ním a 300 od jeho začátku jako výřez karty. Když text chybí, `index` vyhodí výjimku. Použití podle výskytu jména ve zdroji: 4 z 6 případů modulu ([`test_model_2_zname_malo_dat_2026_10_03`](#symbol-cf76f2fb94f37faf), [`test_model_30_znamych_bez_barvy_s_vetou_2026_10_03`](#symbol-37b2812ee8bf471b), [`test_hranice_19_a_20_2026_10_03`](#symbol-a6ad1bf2ea70f302), [`test_starsi_payload_bez_klice_malo_dat_2026_10_03`](#symbol-4b6923ff3149abd7)).

## Modul 6: `test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py`

**Zdroj:** `backend/tests/test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py`

Serverový modul hlídá D2-3 u doby zotavení z hypa ve třech bodech. (a) Karty „Vliv léčby“ (M233, M242 a blok v sekci hyp) ukazují obě čísla stejnou neutrální barvou, bez zelené a červené. (b) Pravidlo M193 platí jen při aspoň jednom hypu a méně než polovině hyp se zapsanou léčbou, bez prahu 60 min. (c) V českém reportu nahrazuje název „Recovery“ označení „Doba zotavení“; slovo „Recovery“ má podle docstringu zůstat jen u údajů z hodinek a prstenu. Epizody staví `_ev`, statistiku zotavení [`statistika_zotaveni_d1`](../backend/report-epizody-zotaveni-frekvence.md#symbol-89456e72b56aa9b7) a graf R05 [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d). Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Konstanta `_ZELENA_CERVENA` (ř. 31–32) je osm hodnoticích barev a `_M193` (ř. 134–136) očekávaná věta pravidla. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-54add6a219d92215"></a>
#### 1. Karty „Vliv léčby“ jsou neutrální

**ID:** `SYMBOL-54add6a219d92215` · **Funkce:** `93–116` · **Původní název:** `test_karty_vliv_lecby_neutralne_2026_10_03`

**Příprava:** `_render()` s výchozími vstupy: 4 hypa, 1 s léčbou, průměry 30 a 65 min. Dvě karty vyřízne `_usek` podle nadpisu `&#9889; Doba zotavení se zapsanou léčbou a bez ní` se dvěma různými styly před ním (komentáře: M233 a M242).

**Požadovaný assert contract:** Žádná karta neobsahuje `&#128994;`, `&#128308;` ani barvu z `_ZELENA_CERVENA` a obě obsahují `S léčbou` a `Bez léčby`. V M233 jsou velká čísla `[("#37474F", "30"), ("#37474F", "65")]`, v M242 totéž s jednotkou `min`. M233 obsahuje `popis dat, ne důkaz účinku` a obě karty `Zaznamenaná léčba: 1/4 příhod`.

**Meze:** Komentář ř. 95–97 (D6-3) uvádí změnu nadpisu karet. Čísla jsou minuty; test kontroluje jen jejich zobrazení. Vazba: bez CALC karty; průměrné minuty dodává test přímo a případ hlídá jen jejich zobrazení a barvu.

<a id="symbol-6d277231066192e9"></a>
#### 2. Blok v sekci hyp je neutrální a bez „recovery“

**ID:** `SYMBOL-6d277231066192e9` · **Funkce:** `119–126` · **Původní název:** `test_blok_sekce_hyp_neutralne_a_nazev_2026_10_03`

**Příprava:** `_render()`; úsek 200 znaků před a 700 od textu `&#129657; <b>Zaznamenaná léčba:</b> 1/4 příhod`.

**Požadovaný assert contract:** Blok obsahuje `Průměrná doba zotavení se zaznamenanou léčbou: <b>30 min</b>` a `Průměrná doba zotavení bez záznamu léčby: <b>65 min</b>` a žádnou barvu z `_ZELENA_CERVENA`; celé HTML neobsahuje `Průměrná recovery`.

**Meze:** Jeden model (30 a 65 min). Vazba: bez CALC karty; průměrné minuty dodává test přímo a případ hlídá jen jejich zobrazení a barvu.

<a id="symbol-9732f9e6fd16422f"></a>
#### 3. M193: věta jen při 1 ze 4

**ID:** `SYMBOL-9732f9e6fd16422f` · **Funkce:** `139–144` · **Původní název:** `test_m193_jen_vyzva_1_ze_4_2026_10_03`

**Příprava:** `_render()` s výchozími vstupy (4 hypa, 1 s léčbou).

**Požadovaný assert contract:** HTML obsahuje `_M193` (`Méně než polovina hypoglykémií má zaznamenanou léčbu (1/4). Chybí data: …`) a neobsahuje `Zapisujte léčbu`, `tak dlouho` ani `recovery bez`.

**Meze:** Komentář ř. 131–133 (R-1.7) uvádí, že dřívější pokyn pacientovi nahradil popis chybějících dat a předmět testu se nezměnil. Název testu i docstring modulu (ř. 10 a 16) dál mluví o „výzvě k zápisu léčby“; platí kód (FIND-D3-1632). Vazba: bez CALC karty; jde o text pravidla.

<a id="symbol-92ee5aabd35a20b4"></a>
#### 4. M193 bez prahu 60 min

**ID:** `SYMBOL-92ee5aabd35a20b4` · **Funkce:** `147–153` · **Původní název:** `test_m193_bez_prahu_60_min_2026_10_03`

**Příprava:** Rendery s `bez_lecby=20.0`, s oběma průměry `None`, s `paired=2` a s `hypo=0, paired=0`.

**Požadovaný assert contract:** Při 20 min i bez čísel HTML obsahuje `_M193`; při 2 ze 4 hyp s léčbou ani bez hyp neobsahuje `Méně než polovina hypoglykémií`.

**Meze:** Docstring případu: dřív jen při průměru bez léčby nad 60 min. Podmínku „méně než polovina“ zkouší jen podíly 1/4 a 2/4. Docstring modulu nazývá větu výzvou k zápisu léčby; platí kód (FIND-D3-1632). Vazba: bez CALC karty; jde o text pravidla.

<a id="symbol-61cdbce7e2d7329f"></a>
#### 5. „Recovery“ jen u hodinek a prstenu

**ID:** `SYMBOL-61cdbce7e2d7329f` · **Funkce:** `158–168` · **Původní název:** `test_recovery_jen_u_hodinek_a_prstenu_2026_10_03`

**Příprava:** `_render(r05=True)` s grafem R05.

**Požadovaný assert contract:** HTML obsahuje `Doba od podání léčby (min)`, `>Doba zotavení</th>` a `min od podání léčby (nadir` a neobsahuje `Recovery od rescue`, `>Recovery</th>` ani `zkraceni recovery`; ve viditelném textu (bez skriptů a značek) není slovo `recovery` v žádné velikosti písmen.

**Meze:** Report v testu nemá data z hodinek ani prstenu; případ tak dokládá jen nepřítomnost slova, ne jeho výskyt u těchto údajů, jak by mohl naznačovat název. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-e88ddb633e9cfb14"></a>
#### 6. Bez zapsané léčby popis chybějících dat

**ID:** `SYMBOL-e88ddb633e9cfb14` · **Funkce:** `171–179` · **Původní název:** `test_lecba_0_bez_zkraceni_recovery_2026_10_03`

**Příprava:** `_render(paired=0, s_lecbou=None, bez_lecby=None)`.

**Požadovaný assert contract:** HTML obsahuje `Léčba zaznamenána: 0/4 příhod.` a `Chybí data: bez zapsané léčby nelze popsat dobu zotavení s léčbou a bez léčby.` a neobsahuje `zkraceni recovery` ani `Používejte tlačítko`.

**Meze:** Komentář ř. 175–176 (R-1.7) uvádí dřívější znění. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-512cc9029f76f19a"></a>
#### 7. Regenerace z prstenu zůstává

**ID:** `SYMBOL-512cc9029f76f19a` · **Funkce:** `182–187` · **Původní název:** `test_regenerace_z_prstenu_nedotcena_2026_10_03`

**Příprava:** Načte zdrojový text modulu `routers.report_html` přes `inspect.getsource`.

**Požadovaný assert contract:** Zdrojový text obsahuje `<b>Recovery 20</b>` i `<b>Recovery (regenerace)</b>`.

**Meze:** Docstring: jde o údaje Oura, ne o hypo. Zda se texty v reportu zobrazí, test neověřuje. Vazba: bez CALC karty; jde o kontrolu zdrojového textu.

<a id="symbol-0aaed2b529e28007"></a>
#### 8. Anglický report D2-3

**ID:** `SYMBOL-0aaed2b529e28007` · **Funkce:** `190–199` · **Původní název:** `test_anglicky_report_d2_3_2026_10_03`

**Příprava:** Anglické rendery s výchozími vstupy, s `r05=True` a s nulou léčby (`paired=0`, oba průměry `None`); helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** Pro všechny tři `_czech_hits(html) == []`; render s `r05=True` obsahuje `Fewer than half of hypoglycaemic events have a recorded treatment (1/4)`, `Time from treatment (min)`, `>Recovery time</th>`, `With treatment` a `Without treatment`.

**Meze:** Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d2-3-zotaveni-bez-hodnoceni-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py` · **Umístění:** `1–199` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D2-3 (a–c) a modely: s léčbou 30 min, bez léčby 65 min a M193 se 4 hypy, z nichž 1 má záznam léčby. Importuje `re`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC` a `T0` (20. 9. 2026 10:00 UTC, ř. 28–29), `_ZELENA_CERVENA` (ř. 31–32) a `_M193` (ř. 134–136) nemají vlastní identitu; komentář ř. 131–133 popisuje změnu věty M193 (R-1.7). Běh `--noconftest` v docstringu je projektový pokyn. Nemá dekorátory, asynchronní případy ani `pytestmark`.

<a id="symbol-3430d57b0fc01b45"></a>
#### `_ev`

**ID:** `SYMBOL-3430d57b0fc01b45` · **Umístění:** `35–42` · **Druh:** funkce · **Role:** pomocná definice

Vstupy: pořadí dne `i`, klíčové `zotaveni` (min, výchozí 40) a `rescue` (výchozí `False`). Vrátí hypo epizodu v čase `T0` plus `i` dní (místně 12:00), 20 min, nadir 3,2 mmol/l, úroveň 1, denní, `recovery_time_min` `None`, příčina `Nezjistena`, pozorovaný konec a `zotaveni_min` a `has_rescue` podle vstupů. Použití podle výskytu jména ve zdroji: v definici [`_render`](#symbol-de19082332aa772a).

<a id="symbol-490cc8950b27b22b"></a>
#### `_r05`

**ID:** `SYMBOL-490cc8950b27b22b` · **Umístění:** `45–54` · **Druh:** funkce · **Role:** pomocná definice

Vnořenou továrnou `_h` sestaví pět záznamů léčby (doba zotavení 35, 40, 30, 45 a 50 min; od podání léčby 10, 5, 20, 10 a 15 min; 15, 10, 20, 15 a 10 g) a vrátí výsledek [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d) pro graf R05. Použití podle výskytu jména ve zdroji: v definici [`_render`](#symbol-de19082332aa772a).

<a id="symbol-726108dbaf2ff798"></a>
#### `_r05._h`

**ID:** `SYMBOL-726108dbaf2ff798` · **Umístění:** `46–51` · **Druh:** funkce · **Role:** pomocná definice · **Vlastník:** [`_r05`](#symbol-490cc8950b27b22b)

Vnořená továrna jednoho záznamu. Vstupy: doba zotavení `zot` (min), `delta` (min od podání léčby) a `grams` (g). Vrátí slovník s léčbou, `recovery_time_min` 15, nadirem 10 min od začátku s hodnotou 3,1 mmol/l, množstvím `grams / 5` kostek, gramy a typem sacharidu `sucrose`. Volá ji jen vlastník `_r05`, pětkrát (ř. 53–54).

<a id="symbol-de19082332aa772a"></a>
#### `_render`

**ID:** `SYMBOL-de19082332aa772a` · **Umístění:** `57–83` · **Druh:** funkce · **Role:** pomocná definice

Klíčové vstupy: `hypo` (počet hyp, výchozí 4), `paired` (kolik z nich má léčbu, 1), `s_lecbou` (průměrná doba zotavení s léčbou, 30,0 min), `bez_lecby` (65,0 min), `r05` (`False`) a `locale` (`cs`). Vytvoří `hypo` epizod `_ev`, z nichž prvních `paired` má léčbu, statistiku zotavení z [`statistika_zotaveni_d1`](../backend/report-epizody-zotaveni-frekvence.md#symbol-89456e72b56aa9b7) a souhrn `rescue_stats` se zadanými průměry. Při `r05=True` přidá `rescue_efficacy` z `_r05()`. Data [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní mají souhrn [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 80 %, TBR 1 %, TAR 19 %, 4000 měření, průměr 6,5 mmol/l, senzor 95 %). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití podle výskytu jména ve zdroji: 7 z 8 případů modulu ([`test_karty_vliv_lecby_neutralne_2026_10_03`](#symbol-54add6a219d92215), [`test_blok_sekce_hyp_neutralne_a_nazev_2026_10_03`](#symbol-6d277231066192e9), [`test_m193_jen_vyzva_1_ze_4_2026_10_03`](#symbol-9732f9e6fd16422f), [`test_m193_bez_prahu_60_min_2026_10_03`](#symbol-92ee5aabd35a20b4), [`test_recovery_jen_u_hodinek_a_prstenu_2026_10_03`](#symbol-61cdbce7e2d7329f), [`test_lecba_0_bez_zkraceni_recovery_2026_10_03`](#symbol-e88ddb633e9cfb14), [`test_anglicky_report_d2_3_2026_10_03`](#symbol-0aaed2b529e28007)).

<a id="symbol-19eac8e03f19b4d2"></a>
#### `_usek`

**ID:** `SYMBOL-19eac8e03f19b4d2` · **Umístění:** `86–88` · **Druh:** funkce · **Role:** pomocná definice

Vrátí úsek HTML kolem prvního výskytu textu `kotva`: `pred` znaků před ním (výchozí 0) a `za` znaků od jeho začátku (výchozí 1400). Když kotva chybí, `index` vyhodí výjimku. Použití podle výskytu jména ve zdroji: 2 z 8 případů modulu ([`test_karty_vliv_lecby_neutralne_2026_10_03`](#symbol-54add6a219d92215), [`test_blok_sekce_hyp_neutralne_a_nazev_2026_10_03`](#symbol-6d277231066192e9)).

## Modul 7: `test_d2_4_citace_spanku_2026_10_03.py`

**Zdroj:** `backend/tests/test_d2_4_citace_spanku_2026_10_03.py`

Serverový modul hlídá D2-4: věta „Literatura popisuje souvislost krátkého spánku s nižší citlivostí na inzulin.“ dostane citaci z registru zdrojů pod klíčem `L4-42` (podle docstringu Spiegel K et al., J Appl Physiol 2005; DOI v konstantě `DOI`, ř. 22). V reportu se citace objeví v oddílu „Zdroje“, nikde jako „Sleep 2005“. Citační značku vrací [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f). Report vzniká helperem [`_render`](#symbol-a9378215d81609b3) importovaným z modulu `test_d1_3_kauzalni_vety_2026_10_03.py`, který je popsán výše na této stránce. Vlastní pomocné definice modul nemá. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-0092a3927a1abb13"></a>
#### 1. Věta o literatuře nese citaci L4-42

**ID:** `SYMBOL-0092a3927a1abb13` · **Funkce:** `25–26` · **Původní název:** `test_veta_o_literature_ma_citaci_l4_42_2026_10_03`

**Příprava:** Bez reportu; čte konstantu `rh._D13_SPANEK_POPIS`.

**Požadovaný assert contract:** Konstanta končí citační značkou `report_zdroje.cit("L4-42")`.

**Meze:** Tvar značky ani znění věty test neasertuje; jen konec konstanty. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-d2fb55c92f837116"></a>
#### 2. Report se spánkem má DOI a ne „Sleep 2005“

**ID:** `SYMBOL-d2fb55c92f837116` · **Funkce:** `31–36` · **Dekorátor:** ř. 29–30 · **Původní název:** `test_report_se_spankem_ma_doi_a_ne_sleep_2005_2026_10_03`

**Příprava:** Dva dekorátory `pytest.mark.parametrize` dávají čtyři kombinace `locale` (`cs`, `en`) a `sleep` (`True`, `False`); HTML z importovaného [`_render`](#symbol-a9378215d81609b3).

**Požadovaný assert contract:** HTML obsahuje DOI `10.1152/japplphysiol.00660.2005` a `J Appl Physiol`, na malých písmenech neobsahuje `sleep 2005` a neobsahuje surovou značku `⟦CIT:`.

**Meze:** Že DOI stojí právě v oddílu „Zdroje“, test nerozlišuje; hledá v celém HTML. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-f72ee4ffdb81708f"></a>
#### 3. Anglická věta je přeložená a má citaci

**ID:** `SYMBOL-f72ee4ffdb81708f` · **Funkce:** `39–44` · **Původní název:** `test_anglicka_veta_prelozena_s_citaci_2026_10_03`

**Příprava:** `_render("en", sleep=True)`; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** HTML obsahuje `The literature describes an association between short sleep and lower insulin sensitivity.<sup` a `_czech_hits(html) == []`.

**Meze:** Číslo citace test nečte. Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d2-4-citace-spanku-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d2_4_citace_spanku_2026_10_03.py` · **Umístění:** `1–44` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D2-4 a očekávání: český i anglický report se sekcí spánku (s daty i bez dat) má citaci s DOI v oddílu „Zdroje“ a anglická věta je přeložená. Importuje `pytest`, `routers.report_html` jako `rh`, `services.report_zdroje` a [`_render`](#symbol-a9378215d81609b3) z `tests.test_d1_3_kauzalni_vety_2026_10_03`. Konstanta `DOI` (ř. 22) nemá vlastní identitu. Jeden případ má dva dekorátory `pytest.mark.parametrize` (ř. 29–30). Běh `--noconftest` v docstringu je projektový pokyn. Nemá asynchronní případy ani `pytestmark`.

## Modul 8: `test_d2_5_rezistence_popis_dat_2026_10_03.py`

**Zdroj:** `backend/tests/test_d2_5_rezistence_popis_dat_2026_10_03.py`

Serverový modul hlídá D2-5 (a–f): další věty o inzulinové rezistenci (teplota, možné příčiny TAR, stres, stresová hyperglykémie, trend TDD a aktivita) mají být popisem dat bez tvrzení o příčině; věty o mechanismu bez položky v registru zdrojů jsou podle docstringu odstraněné. Strážní seznam `ZAKAZANE_D25` (ř. 28–38) obsahuje české fráze (dřívější tvary bez diakritiky commit `98361b77b` převedl na diakritiku, takže se v seznamu opakují) a anglické protějšky. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Katalogy `locales.cs.REPORT_TEXTS` a `locales.en.REPORT_TEXTS` se zde nečetly. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-461a9665ce86eea7"></a>
#### 1. Strážní test frází (a–f) v reportu

**ID:** `SYMBOL-461a9665ce86eea7` · **Funkce:** `67–70` · **Dekorátor:** ř. 66 · **Původní název:** `test_strazni_fraze_a_f_v_reportu_2026_10_03`

**Příprava:** Dekorátor `pytest.mark.parametrize` dává `locale` `cs` a `en`; HTML z `_render` na malých písmenech.

**Požadovaný assert contract:** Žádná fráze ze `ZAKAZANE_D25` v HTML není.

**Meze:** Jeden model dat; sekce, které tento model nevykreslí, test nepokrývá. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-586f0c1501a16adb"></a>
#### 2. Strážní test frází (a–f) v katalozích

**ID:** `SYMBOL-586f0c1501a16adb` · **Funkce:** `73–77` · **Původní název:** `test_strazni_fraze_a_f_v_katalogu_2026_10_03`

**Příprava:** Projde všechny klíče `loc_cs.REPORT_TEXTS` a `loc_en.REPORT_TEXTS`.

**Požadovaný assert contract:** Text žádného klíče na malých písmenech neobsahuje frázi ze `ZAKAZANE_D25`.

**Meze:** Jen katalogy `REPORT_TEXTS`. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-06c6c9b15774dd8a"></a>
#### 3. Popis dat v českém reportu (a, b, c, e, f)

**ID:** `SYMBOL-06c6c9b15774dd8a` · **Funkce:** `80–100` · **Původní název:** `test_popis_dat_cs_2026_10_03`

**Příprava:** `_render("cs")`.

**Požadovaný assert contract:** (a) HTML obsahuje `Ve dnech se zvýšenou teplotou může být glykemie ve vašich datech jiná než v ostatních dnech &#8212; souvislost ve vašich datech, ne příčina.` a neobsahuje `tvych datech`; (b) neobsahuje `viroza/nemoc, menstruační cyklus, léky (kortikosteroidy)` ani `Další možné příčiny`; (c) obsahuje `Graf popisuje, jestli ve dnech s vyšším stresem (Garmin)` a neobsahuje `kortizol a adrenalin — hormony`; (e) obsahuje `Trend popisuje změnu celkové denní dávky v čase, ne její příčinu.`; (f) obsahuje `Sekce popisuje, jestli ve dnech s více kroky bývá glykemie`; text klíče `report.n3.wellness_unscored_why` v českém katalogu obsahuje `Insulin Resistance Modifier`.

**Meze:** Komentáře ř. 83 (R2-d, vykání) a ř. 87–89 (D8-5: celý box „Další možné příčiny“ smazán) uvádějí pozdější změny. Docstring modulu dál uvádí, že „viróza / nemoc“ zůstává (ř. 5–6), a cituje „souvislost v tvých datech“ (ř. 7–8); platí kód (FIND-D3-1633). Bod (d) kontroluje případ 4. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-dbce213b0e3d6f0d"></a>
#### 4. Stresová hyperglykémie (d) jen v katalogu

**ID:** `SYMBOL-dbce213b0e3d6f0d` · **Funkce:** `103–107` · **Původní název:** `test_stresova_hyperglykemie_katalog_2026_10_03`

**Příprava:** Čte klíč `report.p3b.stress_hyperglycaemia_cortisol_adrenaline_raise` v obou katalozích.

**Požadovaný assert contract:** Český text klíče obsahuje `ne příčina` a anglický `not a cause`.

**Meze:** Docstring: bod (d) je jen v katalogu, šablona fragment nepoužívá; zobrazení v reportu test neověřuje. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-4c6e7539b3f9561a"></a>
#### 5. Anglický report D2-5

**ID:** `SYMBOL-4c6e7539b3f9561a` · **Funkce:** `110–118` · **Původní název:** `test_anglicky_report_d2_5_2026_10_03`

**Příprava:** `_render("en")`; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** `_czech_hits(html) == []`; HTML obsahuje `On days with elevated temperature, glucose in your data may differ`, `The trend describes the change in total daily dose over time, not its cause.`, `This section describes whether glucose in your data tends to differ on days with more steps` a `The chart describes whether time in range in your data tends to differ` a neobsahuje `viral illness, menstrual cycle`.

**Meze:** Komentář ř. 115 (D8-5) uvádí smazání boxu; docstring modulu tvrdí opak, platí kód (FIND-D3-1633). Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d2-5-rezistence-popis-dat-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d2_5_rezistence_popis_dat_2026_10_03.py` · **Umístění:** `1–118` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D2-5 (a–f). Importuje `pytest`, `locales.cs` a `locales.en` jako `loc_cs` a `loc_en`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC` (ř. 25) a `ZAKAZANE_D25` (ř. 28–38, 17 frází) nemají vlastní identitu. Jeden případ má dekorátor `pytest.mark.parametrize` (ř. 66). Běh `--noconftest` v docstringu je projektový pokyn. Nemá asynchronní případy ani `pytestmark`.

<a id="symbol-b0460c2746ab3ab1"></a>
#### `_render`

**ID:** `SYMBOL-b0460c2746ab3ab1` · **Umístění:** `41–63` · **Druh:** funkce · **Role:** pomocná definice

Vstup `locale` (výchozí `cs`). Sestaví `advanced` s cílem 3,9–10,0 mmol/l, `tir_std_pct` 80, daty Oura (dostupná, 5 dní, teplotní upozornění 15. 9.), korelací stresu (r 0,2, n 12, bez párů) a jednou TAR epizodou 15. 9. ve 14:00 (40 min, vrchol 11,0 mmol/l, úroveň `TAR1`, denní, příčina `Nezjistena`). Data [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní mají souhrn [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 80 %, TBR 1 %, TAR 19 %, 4000 měření, průměr 6,5 mmol/l, senzor 95 %). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití podle výskytu jména ve zdroji: 3 z 5 případů modulu ([`test_strazni_fraze_a_f_v_reportu_2026_10_03`](#symbol-461a9665ce86eea7), [`test_popis_dat_cs_2026_10_03`](#symbol-06c6c9b15774dd8a), [`test_anglicky_report_d2_5_2026_10_03`](#symbol-4c6e7539b3f9561a)).

## Modul 9: `test_d3_1_vek_65_vcetne_2026_10_04.py`

**Zdroj:** `backend/tests/test_d3_1_vek_65_vcetne_2026_10_04.py`

Serverový modul hlídá D3-1. Jedna funkce [`vekova_skupina`](../backend/report-semafory.md#symbol-aa51dbab9fe302c4) určuje věkovou skupinu: od 65 let včetně `senior`, pod 18 let `pediatrie`, jinak (i bez věku) `dospeli`. Podle docstringu ji používá [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) i karta vzorců. Karta „Bazál a noční hypoglykémie“ z [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) se ukazuje od cíle z tabulky `SEMAFOR_PRAHY_B207` (4 %, od 65 let 1 %) a nese text cíle z tabulky. Karty vzorců získává `_karty` s jazykem nastaveným přes kontextovou proměnnou `_report_locale_var`. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Konstanty `_BANNER` a `_KARTA_TITULEK` (ř. 36–37) jsou hledaný text banneru a český titulek karty. Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-cd7e99b600208184"></a>
#### 1. Věková skupina od 65 let včetně

**ID:** `SYMBOL-cd7e99b600208184` · **Funkce:** `103–112` · **Původní název:** `test_vekova_skupina_od_65_vcetne_2026_10_04`

**Příprava:** Volá [`vekova_skupina`](../backend/report-semafory.md#symbol-aa51dbab9fe302c4) přímo s věkem v celých letech.

**Požadovaný assert contract:** Vrací `senior` pro 65, 66 a 67, `dospeli` pro 64, 40 a 18, `pediatrie` pro 17 a `dospeli` pro `None`; `er.VEK_SENIOR_OD == 65`.

**Meze:** Komentáře ř. 104 a 111 uvádějí dřívější hranici (`> 65`) a chování bez data narození. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-80ae09cb94148b85"></a>
#### 2. Jádro reportu používá jednu funkci

**ID:** `SYMBOL-80ae09cb94148b85` · **Funkce:** `115–127` · **Původní název:** `test_jadro_reportu_pouziva_jednu_funkci_2026_10_04`

**Příprava:** Načte zdrojové texty [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) a celých modulů `routers.export_report` a `routers.report_html` přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj jádra obsahuje `_age_group_rd = vekova_skupina(_up_age_rd)` a volání odpovídající výrazu `_detect_patterns\(\s*advanced,\s*age_group=vekova_skupina\(_up_age_rd\)\)`; text `_up_age_rd = (_today_rd.year` stojí před prvním `_detect_patterns(`. V žádném z obou modulů není porovnání odpovídající `age\w*\s*(>|>=|<|<=)\s*65\b` ani `\b65\s*(<|<=)\s*_?\w*age`.

**Meze:** Kontrola zdrojového textu: jiné zápisy hranice (například přes konstantu) regulární výrazy nezachytí. Výpočet věku test neověřuje. Vazba: bez CALC karty; jde o kontrolu zdrojového textu.

<a id="symbol-53fb420e4e16eeba"></a>
#### 3. Model: 65 let s 2,5 % je senior

**ID:** `SYMBOL-53fb420e4e16eeba` · **Funkce:** `132–138` · **Původní název:** `test_model_65_let_2_5_procenta_senior_2026_10_04`

**Příprava:** `_render(2.5, vek=65)`.

**Požadovaný assert contract:** Výřez `_kpi_tbr1` obsahuje `#C62828`, `ZVYSENO` a `Cíl &lt;1 % (od 65 let)`; HTML obsahuje `_BANNER` a `času &lt;3,9 mmol/L (cíl &lt;1 %, od 65 let)`.

**Meze:** Jedna hodnota 2,5 %. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f22f8f7f960765b4"></a>
#### 4. Model: 64 let beze změny

**ID:** `SYMBOL-f22f8f7f960765b4` · **Funkce:** `141–146` · **Původní název:** `test_model_64_let_beze_zmeny_2026_10_04`

**Příprava:** `_render(2.5, vek=64)`.

**Požadovaný assert contract:** Výřez `_kpi_tbr1` obsahuje `#2E7D32`, `>OK<` a `Cíl &lt;4 %`; HTML neobsahuje `_BANNER`.

**Meze:** Jedna hodnota 2,5 %. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-18617f0c015a4d5e"></a>
#### 5. Model: 67 let a noční 2 % mají kartu

**ID:** `SYMBOL-18617f0c015a4d5e` · **Funkce:** `151–155` · **Původní název:** `test_model_67_let_nocni_2_procenta_karta_ano_2026_10_04`

**Příprava:** `_karty(67, 2.0)`: 67 let, 2 % noci pod 3,9.

**Požadovaný assert contract:** Karta existuje, její text obsahuje `2 % času — cíl &lt;1 % (od 65 let).` a neobsahuje `cíl &lt;4 %`.

**Meze:** Jen karta vzorců, ne celý report. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-16f99592d7bdf46f"></a>
#### 6. Hranice karty pro 65 let od 1 %

**ID:** `SYMBOL-16f99592d7bdf46f` · **Funkce:** `158–161` · **Původní název:** `test_hranice_karty_65_let_od_1_procenta_2026_10_04`

**Příprava:** `_karty` pro 65 let s 1,0 % a 0,9 % a pro 64 let s 2,0 %.

**Požadovaný assert contract:** Karta je pro 65 let a 1,0 %, chybí pro 65 let a 0,9 % a chybí pro 64 let a 2,0 %.

**Meze:** Komentáře ř. 159 a 161: 1,0 % je hranice jako v tabulce, 64 let má cíl 4 %. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b01f6add3d76f513"></a>
#### 7. Model: 40 let beze změny

**ID:** `SYMBOL-b01f6add3d76f513` · **Funkce:** `164–173` · **Původní název:** `test_model_40_let_beze_zmeny_2026_10_04`

**Příprava:** `_karty` pro 40 let s 3,0 % a 4,0 %, bez věku s 3,0 % a přímé volání [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) bez parametru `age_group` se vstupem 4,0 %.

**Požadovaný assert contract:** Pro 40 let a 3,0 % karta chybí; pro 40 let a 4,0 % existuje, obsahuje `4 % času — cíl &lt;4 %.` a neobsahuje `od 65 let`; bez věku a s 3,0 % chybí; volání bez parametru kartu vrátí.

**Meze:** Komentář ř. 170: bez věku i bez parametru (starší volání) platí standardní cíl 4 %. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b85d87da0b9cabb8"></a>
#### 8. Karta bere cíl z tabulky

**ID:** `SYMBOL-b85d87da0b9cabb8` · **Funkce:** `176–181` · **Původní název:** `test_karta_cil_z_tabulky_2026_10_04`

**Příprava:** Fixture `monkeypatch` nastaví `SEMAFOR_PRAHY_B207["pod_3_9_65"]` na 2,0; potom `_karty(67, 1.5)` a `_karty(67, 2.0)`.

**Požadovaný assert contract:** Pro 1,5 % karta chybí; pro 2,0 % existuje a text obsahuje `cíl &lt;2 % (od 65 let)`.

**Meze:** Docstring: změna tabulky se propíše do prahu i textu karty; ověřeno jen pro klíč `pod_3_9_65`. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-1466f78462fbc130"></a>
#### 9. Karta je v českém reportu

**ID:** `SYMBOL-1466f78462fbc130` · **Funkce:** `184–187` · **Původní název:** `test_karta_v_reportu_cs_2026_10_04`

**Příprava:** `_render(0.5, vek=67, patterns=_karty(67, 2.0))`.

**Požadovaný assert contract:** HTML obsahuje `_KARTA_TITULEK` (`Bazál a noční hypoglykemie`) a `cíl &lt;1 % (od 65 let)`.

**Meze:** Karty vzorců se do dat vkládají hotové z `_karty`. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-9d5f683ea4ec7085"></a>
#### 10. Anglická karta a report D3-1 bez češtiny

**ID:** `SYMBOL-9d5f683ea4ec7085` · **Funkce:** `192–205` · **Původní název:** `test_anglicky_bez_cestiny_d3_1_2026_10_04`

**Příprava:** Anglické karty pro 67 let s 2,0 % a 40 let s 4,0 % a anglické rendery s TBR 2,5 % a kartami pro 65 a 67 let; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** Karta pro 67 let existuje a obsahuje `target &lt;1 % (age 65+)`; karta pro 40 let obsahuje `target &lt;4 %` a ne `65+`. Oba rendery mají `_czech_hits(html) == []`, obsahují `target &lt;1 % (age 65+)` a `Target &lt;1 % (age 65+)` a neobsahují `od 65 let`.

**Meze:** Existenci karty pro 40 let test výslovně neasertuje; kdyby chyběla, případ selže při čtení textu. Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d3-1-vek-65-vcetne-2026-10-04"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d3_1_vek_65_vcetne_2026_10_04.py` · **Umístění:** `1–205` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D3-1 a modely 65, 64, 67 a 40 let a doporučuje běh `python -m pytest tests/test_d3_1_vek_65_vcetne_2026_10_04.py -q --noconftest`; je to projektový pokyn, ne zde provedený běh. Importuje `inspect`, `re`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC`, `_BANNER` a `_KARTA_TITULEK` (ř. 34–37) nemají vlastní identitu. Jeden případ žádá vestavěnou fixture `monkeypatch`. Nemá dekorátory, asynchronní případy ani `pytestmark`.

<a id="symbol-73309fac580bd49c"></a>
#### `_bazal_noc`

**ID:** `SYMBOL-73309fac580bd49c` · **Umístění:** `40–42` · **Druh:** funkce · **Role:** pomocná definice

Vstup `noc_tbr` (% noci pod 3,9 mmol/l). Vrátí vstup vzorce `basal_nocturnal`: bazál ano, noční TBR podle vstupu, `med_hour` 22, 18,0 U za den a `spread_h` 1,0 h. Použití podle výskytu jména ve zdroji: 1 z 10 případů modulu ([`test_model_40_let_beze_zmeny_2026_10_04`](#symbol-b01f6add3d76f513)); v definici [`_karty`](#symbol-5daa04e0c119b25d).

<a id="symbol-5daa04e0c119b25d"></a>
#### `_karty`

**ID:** `SYMBOL-5daa04e0c119b25d` · **Umístění:** `45–51` · **Druh:** funkce · **Role:** pomocná definice

Vstupy věk, `noc_tbr` a klíčový jazyk (výchozí `cs`). Nastaví jazyk reportu přes `er._report_locale_var`, zavolá [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) nad `{"basal_nocturnal": _bazal_noc(noc_tbr)}` se skupinou z [`vekova_skupina`](../backend/report-semafory.md#symbol-aa51dbab9fe302c4) a v bloku `finally` jazyk vrátí zpět. Vrátí seznam karet. Použití podle výskytu jména ve zdroji: 6 z 10 případů modulu ([`test_model_67_let_nocni_2_procenta_karta_ano_2026_10_04`](#symbol-18617f0c015a4d5e), [`test_hranice_karty_65_let_od_1_procenta_2026_10_04`](#symbol-16f99592d7bdf46f), [`test_model_40_let_beze_zmeny_2026_10_04`](#symbol-b01f6add3d76f513), [`test_karta_cil_z_tabulky_2026_10_04`](#symbol-b85d87da0b9cabb8), [`test_karta_v_reportu_cs_2026_10_04`](#symbol-1466f78462fbc130), [`test_anglicky_bez_cestiny_d3_1_2026_10_04`](#symbol-9d5f683ea4ec7085)).

<a id="symbol-67059e81642017ac"></a>
#### `_karta_bazal`

**ID:** `SYMBOL-67059e81642017ac` · **Umístění:** `54–59` · **Druh:** funkce · **Role:** pomocná definice

Vstupy: seznam karet a jazyk (výchozí `cs`). Vybere karty s titulkem `_KARTA_TITULEK` (česky) nebo `Basal insulin and overnight hypoglycaemia` (jiný jazyk), sám asertuje, že je nejvýš jedna, a vrátí ji, jinak `None`. Použití podle výskytu jména ve zdroji: 5 z 10 případů modulu ([`test_model_67_let_nocni_2_procenta_karta_ano_2026_10_04`](#symbol-18617f0c015a4d5e), [`test_hranice_karty_65_let_od_1_procenta_2026_10_04`](#symbol-16f99592d7bdf46f), [`test_model_40_let_beze_zmeny_2026_10_04`](#symbol-b01f6add3d76f513), [`test_karta_cil_z_tabulky_2026_10_04`](#symbol-b85d87da0b9cabb8), [`test_anglicky_bez_cestiny_d3_1_2026_10_04`](#symbol-9d5f683ea4ec7085)).

<a id="symbol-a0e91bb3f29c8774"></a>
#### `_blok`

**ID:** `SYMBOL-a0e91bb3f29c8774` · **Umístění:** `62–65` · **Druh:** funkce · **Role:** pomocná definice

Vstup `tbr1` (% času pod 3,9 mmol/l). Vrátí souhrn časového bloku: TIR 90 %, pod 3,9 `tbr1` %, pod 3,0 0 %, TAR `10.0 - tbr1` %, průměr 7,0 mmol/l, 500 měření, pod cílem `tbr1` % a minimum 3,5 mmol/l. Použití podle výskytu jména ve zdroji: v definici [`_render`](#symbol-505e12bdca60c4d5).

<a id="symbol-505e12bdca60c4d5"></a>
#### `_render`

**ID:** `SYMBOL-505e12bdca60c4d5` · **Umístění:** `68–93` · **Druh:** funkce · **Role:** pomocná definice

Docstring: render `_build_html` bez DB s `age_group` přesně tak, jak ho dává [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) do `user_profile`. Vstupy `tbr1` (% času pod 3,9 mmol/l), klíčové `vek`, `locale` (`cs`) a `patterns` (výchozí žádné). Profil má cíl 3,9–10,0 mmol/l, `age` a `age_group` z [`vekova_skupina`](../backend/report-semafory.md#symbol-aa51dbab9fe302c4); `advanced` má `tir_std_pct` 90, tři bloky `_blok(0.5)`, žádná hypa a případně `patterns`. Data [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní mají souhrn [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 90 %, pod 3,9 `tbr1` %, pod 3,0 0 %, TAR `10.0 - tbr1` %, 4000 měření, průměr 7,0 mmol/l, senzor 95 %). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití podle výskytu jména ve zdroji: 4 z 10 případů modulu ([`test_model_65_let_2_5_procenta_senior_2026_10_04`](#symbol-53fb420e4e16eeba), [`test_model_64_let_beze_zmeny_2026_10_04`](#symbol-f22f8f7f960765b4), [`test_karta_v_reportu_cs_2026_10_04`](#symbol-1466f78462fbc130), [`test_anglicky_bez_cestiny_d3_1_2026_10_04`](#symbol-9d5f683ea4ec7085)).

<a id="symbol-9919811a6ec3b195"></a>
#### `_kpi_tbr1`

**ID:** `SYMBOL-9919811a6ec3b195` · **Umístění:** `96–98` · **Druh:** funkce · **Role:** pomocná definice

Najde v HTML popisek KPI dlaždice TBR1 (vzor `text-transform:uppercase">TBR1</div>`) a vrátí 200 znaků před ním a 420 za ním. Když popisek chybí, `index` vyhodí výjimku a případ selže. Použití podle výskytu jména ve zdroji: 2 z 10 případů modulu ([`test_model_65_let_2_5_procenta_senior_2026_10_04`](#symbol-53fb420e4e16eeba), [`test_model_64_let_beze_zmeny_2026_10_04`](#symbol-f22f8f7f960765b4)).

## Modul 10: `test_d3_2_pohyb_popis_dat_2026_10_04.py`

**Zdroj:** `backend/tests/test_d3_2_pohyb_popis_dat_2026_10_04.py`

Serverový modul hlídá D3-2: věty o pohybu v reportu jsou popisem dat a doplňuje je jedna obecná věta o literatuře s citací z registru `L4-27` (podle docstringu Riddell 2017; DOI v konstantě `DOI`, ř. 34). Věta je v sekci kroků s daty i bez dat a v pravidle „Noční hypoglykémie po fyzické zátěži“. Pole `interpretation` u korelace kroky × glykémie popisuje souvislost a vrací ho [`interpretace_kroky_d32`](../backend/jazyk-reportu.md#symbol-3f75bb190555a555). Konstanty `VETA_CS` a `VETA_EN` (ř. 35–39) jsou očekávané věty o literatuře, `NIZSI_CS` (ř. 41) věta pro záporný směr. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) se souhrnem [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Citační značku vrací [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f). Modul nepoužívá skutečnou databázi ani HTTP klienta; docstring uvádí běh `--noconftest`. Pokud `backend/tests/conftest.py` přidává autouse fixture, ten patří do jiné dávky (W2-01) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-2a12b8eeffc45fb4"></a>
#### 1. Registr obsahuje L4-27 Riddell 2017

**ID:** `SYMBOL-2a12b8eeffc45fb4` · **Funkce:** `94–97` · **Původní název:** `test_registr_l4_27_riddell_2017_2026_10_04`

**Příprava:** Čte registr `report_zdroje.ZDROJE` přímo.

**Požadovaný assert contract:** `ZDROJE["L4-27"]` obsahuje `Riddell MC`, `Lancet Diabetes Endocrinol. 2017` a `doi:10.1016/S2213-8587(17)30014-1`.

**Meze:** Jen tři podřetězce položky. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-ddf8877767a1683d"></a>
#### 2. Věta o literatuře nese citaci L4-27

**ID:** `SYMBOL-ddf8877767a1683d` · **Funkce:** `100–101` · **Původní název:** `test_veta_o_literature_ma_citaci_l4_27_2026_10_04`

**Příprava:** Bez reportu; čte konstantu `rh._D32_POHYB_LITERATURA`.

**Požadovaný assert contract:** `rh._D32_POHYB_LITERATURA == VETA_CS + report_zdroje.cit("L4-27")`.

**Meze:** Tvar citační značky test neasertuje. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-a37afbc1aed66570"></a>
#### 3. Sekce kroků s daty: popis dat a citace

**ID:** `SYMBOL-a37afbc1aed66570` · **Funkce:** `104–116` · **Původní název:** `test_sekce_kroku_s_daty_popis_dat_a_citace_cs_2026_10_04`

**Příprava:** `_render("cs", kroky=True)` s r −0,5; výřez `_sekce_kroku`.

**Požadovaný assert contract:** Výřez obsahuje `souvislost ve vašich datech, ne příčina` a `VETA_CS` a neobsahuje `tvych`; za `VETA_CS` stojí číslo citace (`_cislo_citace`); HTML obsahuje DOI a `Riddell MC, Gallen IW` (komentář: oddíl „Zdroje“) a neobsahuje `24-72`, `24–72`, `exercise window`, `Ref: Riddell`, `zvyšuje citlivost svalovych buněk`, `při stejném dávkování` ani `⟦CIT:`.

**Meze:** Komentář ř. 107 (R2-d) uvádí vykání. Docstring modulu (ř. 7–8) cituje znění „souvislost v tvých datech“; platí kód (FIND-D3-1634). Vazba: [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-1e5065286ffdf9b6"></a>
#### 4. Sekce kroků bez dat má citaci

**ID:** `SYMBOL-1e5065286ffdf9b6` · **Funkce:** `119–124` · **Původní název:** `test_sekce_kroku_bez_dat_ma_tutez_citaci_2026_10_04`

**Příprava:** `_render("cs", kroky=False)`.

**Požadovaný assert contract:** Výřez sekce obsahuje `VETA_CS`, za ní stojí číslo citace a HTML obsahuje DOI.

**Meze:** Že jde o tutéž citaci jako v sekci s daty, jak říká název, test neporovnává; číslo jen čte. Vazba: bez CALC karty; případ hlídá text, překlad nebo citaci, ne výpočet.

<a id="symbol-a4ac6d0f38aee862"></a>
#### 5. Pravidlo noční hypo po zátěži nese citaci

**ID:** `SYMBOL-a4ac6d0f38aee862` · **Funkce:** `127–134` · **Původní název:** `test_pravidlo_nocni_hypo_po_zatezi_nese_citaci_2026_10_04`

**Příprava:** `_render("cs", kroky=True, pravidlo=True)`.

**Požadovaný assert contract:** HTML obsahuje úryvek `(literatura popisuje vyšší citlivost na inzulin ještě hodiny po aerobní zátěži`; číslo citace za ním je stejné jako za `VETA_CS` (komentář ř. 132) a HTML neobsahuje `aerobní zátěž zvyšuje citlivost`.

**Meze:** Jeden model aktivit (2 aktivity, 1 pozdní noční hypo). Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-e9be65a3536f8b7a"></a>
#### 6. Interpretace r je popis souvislosti

**ID:** `SYMBOL-e9be65a3536f8b7a` · **Funkce:** `142–143` · **Dekorátor:** ř. 137–141 · **Původní název:** `test_interpretace_r_popis_souvislosti_2026_10_04`

**Příprava:** Dekorátor `pytest.mark.parametrize` dává tři dvojice r a očekávaného textu; volá [`interpretace_kroky_d32`](../backend/jazyk-reportu.md#symbol-3f75bb190555a555) přímo.

**Požadovaný assert contract:** Pro r −0,5 vrací `NIZSI_CS` (`Ve dnech s více kroky bývá glykemie ve vašich datech nižší (souvislost, ne příčina)`), pro 0,5 `Ve dnech s více kroky bývá glykemie ve vašich datech vyšší (souvislost, ne příčina)` a pro 0,1 `Bez významné korelace`.

**Meze:** Hranice mezi „bez významné korelace“ a směrem test nezkouší; funkce dostává jen r. Docstring modulu (ř. 17–18) cituje pro r = −0,5 znění „v tvých datech“; platí kód (FIND-D3-1634). Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md), [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-5258b2ae0ffd4af6"></a>
#### 7. r = −0,5 v reportu je zatím nejisté

**ID:** `SYMBOL-5258b2ae0ffd4af6` · **Funkce:** `146–154` · **Původní název:** `test_r_minus_0_5_v_reportu_2026_10_04`

**Příprava:** `_render("cs", kroky=True, r=-0.5)` a `_render("cs", kroky=True, r=-0.9)`, oba s n 10.

**Požadovaný assert contract:** Při r −0,5 HTML neobsahuje `NIZSI_CS`, obsahuje `n = 10 dní s daty &#8212; zatím nejisté</b>` a neobsahuje `zlepsuje citlivost na inzulin`; při r −0,9 HTML `NIZSI_CS` obsahuje.

**Meze:** Komentář ř. 147–149 (R-1.4) uvádí, že při r −0,5 a n 10 zasahuje 95% interval přes nulu, a proto report směr neuvádí; interval test sám nepočítá. Docstring modulu (ř. 17–18) dál uvádí pro r = −0,5 větu o nižší glykémii; platí kód (FIND-D3-1634). Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md), [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-cde68111b442af61"></a>
#### 8. Anglický report s citací bez češtiny

**ID:** `SYMBOL-cde68111b442af61` · **Funkce:** `157–170` · **Původní název:** `test_anglicky_report_bez_cestiny_s_citaci_2026_10_04`

**Příprava:** `_render("en", kroky=True, pravidlo=True, r=-0.9)` a `_render("en", kroky=False)`; helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) se importuje uvnitř případu z modulu `tests/test_report_en_p3b_2026_09_28.py`, který se v tomto balíku nečetl.

**Požadovaný assert contract:** První HTML obsahuje `VETA_EN` s `<sup` hned za ní, `On days with more steps, glucose in your data tends to be lower`, úryvek `the literature describes higher insulin sensitivity for hours after aerobic exercise<sup` a DOI; druhé obsahuje `VETA_EN` s `<sup`; obě mají `_czech_hits(html) == []`.

**Meze:** Komentář ř. 159–160 (R-1.4) uvádí změnu r z −0,5 na −0,9. Chování [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) uvádím podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md): vrací česká slova a znaky diakritiky nalezené ve viditelném textu HTML, prázdný seznam tedy znamená, že helper žádné nenašel. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md), [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d3-2-pohyb-popis-dat-2026-10-04"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d3_2_pohyb_popis_dat_2026_10_04.py` · **Umístění:** `1–170` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D3-2 a model: sekce kroků s daty a bez dat, pravidlo noční hypo po zátěži a r = −0,5. Importuje `re`, `pytest`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `services.report_zdroje`. Konstanty `UTC`, `DOI`, `VETA_CS`, `VETA_EN` a `NIZSI_CS` (ř. 33–41) nemají vlastní identitu; komentář ř. 40 uvádí vykání (R2-d). Jeden případ má dekorátor `pytest.mark.parametrize` (ř. 137–141). Běh `--noconftest` v docstringu je projektový pokyn. Nemá asynchronní případy ani `pytestmark`.

<a id="symbol-362585152594afb2"></a>
#### `_render`

**ID:** `SYMBOL-362585152594afb2` · **Umístění:** `44–78` · **Druh:** funkce · **Role:** pomocná definice

Vstupy `locale`, klíčové `kroky`, `pravidlo` (výchozí `False`) a `r` (výchozí −0,5). Při `kroky=True` přidá `activity_cgm`: dostupné, korelace `r`, n 10, průměr 8000 kroků, 10 párů (6000 až 10 500 kroků, glykémie 8,0 až 7,1 mmol/l) a `interpretation` z [`interpretace_kroky_d32`](../backend/jazyk-reportu.md#symbol-3f75bb190555a555). Při `pravidlo=True` přidá `activity_glucose`: 2 aktivity, okna 360, 240 a 720 min, práh hypa 3,9 mmol/l a jedno pozdní noční hypo po aerobní zátěži. Data [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní mají souhrn [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb) (TIR 80 %, TBR 1 %, TAR 19 %, 4000 měření, průměr 6,5 mmol/l, senzor 95 %). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití podle výskytu jména ve zdroji: 5 z 8 případů modulu ([`test_sekce_kroku_s_daty_popis_dat_a_citace_cs_2026_10_04`](#symbol-a37afbc1aed66570), [`test_sekce_kroku_bez_dat_ma_tutez_citaci_2026_10_04`](#symbol-1e5065286ffdf9b6), [`test_pravidlo_nocni_hypo_po_zatezi_nese_citaci_2026_10_04`](#symbol-a4ac6d0f38aee862), [`test_r_minus_0_5_v_reportu_2026_10_04`](#symbol-5258b2ae0ffd4af6), [`test_anglicky_report_bez_cestiny_s_citaci_2026_10_04`](#symbol-cde68111b442af61)).

<a id="symbol-4119d9431ccc0258"></a>
#### `_cislo_citace`

**ID:** `SYMBOL-4119d9431ccc0258` · **Umístění:** `81–86` · **Druh:** funkce · **Role:** pomocná definice

Docstring: číslo horního indexu hned za větou. Najde konec zadané věty v HTML a výrazem `<sup[^>]*>\[?(\d+)` přečte číslo citace hned za ní; když tam není, sám selže asercí. Vrátí číslo jako text. Použití podle výskytu jména ve zdroji: 3 z 8 případů modulu ([`test_sekce_kroku_s_daty_popis_dat_a_citace_cs_2026_10_04`](#symbol-a37afbc1aed66570), [`test_sekce_kroku_bez_dat_ma_tutez_citaci_2026_10_04`](#symbol-1e5065286ffdf9b6), [`test_pravidlo_nocni_hypo_po_zatezi_nese_citaci_2026_10_04`](#symbol-a4ac6d0f38aee862)).

<a id="symbol-0786f9f61fbb8f17"></a>
#### `_sekce_kroku`

**ID:** `SYMBOL-0786f9f61fbb8f17` · **Umístění:** `89–91` · **Druh:** funkce · **Role:** pomocná definice

Najde nadpis `Fyzická aktivita x Glykemie` a vrátí 6000 znaků od jeho začátku. Když nadpis chybí, `index` vyhodí výjimku. Použití podle výskytu jména ve zdroji: 2 z 8 případů modulu ([`test_sekce_kroku_s_daty_popis_dat_a_citace_cs_2026_10_04`](#symbol-a37afbc1aed66570), [`test_sekce_kroku_bez_dat_ma_tutez_citaci_2026_10_04`](#symbol-1e5065286ffdf9b6)).

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy jako „jen u hodinek a prstenu“, „tutéž citaci“ nebo „jen výzva“ popisují záměr autora testu; aserce platí jen pro uvedené vstupy a hledané texty, jak uvádějí meze případů. Reportové případy hledají v HTML pevné řetězce a barvy; nedokládají rozvržení stránky ani její vzhled. Kontroly zdrojového textu (`inspect.getsource`) dokládají jen přítomnost nebo nepřítomnost konkrétních zápisů. Popisy dřívějšího stavu a rozhodnutí majitele v docstrinzích jsou historické poznámky, ne výsledek této reference.

Řádky na této stránce jsou čerstvé z revize `472c9978d`. Osm modulů se obsahem shoduje se zmrazenou evidencí z 23. 10. 2026. U `test_d1_2_barvy_pod_3_2026_10_03.py` a `test_d2_1_pod_3_9_jedna_tabulka_2026_10_03.py` se od té doby změnil obsah, ale ne počet řádků ani rozsahy definic. Identita se ověřila podle souboru, kvalifikovaného jména a druhu; zmrazené rozsahy vede registr jen jako historii.

Přiřazení všech 118 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Metody atrap a vnořené funkce mají přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta ani fixture `conftest.py`. Nečetl se ani pomocný testový modul `test_report_en_p3b_2026_09_28.py` (jeho helper `_czech_hits` je popsán podle přijaté reference [Testy soukromí: cache reportu, předstránka a pravdivé texty reportu](soukromi-report-cache-predstranka-a-pravdivost.md)), katalogy `locales`, registr `report_zdroje`, zadání v `docs/audit-overeni-2026-10-02/` ani produkční služby. Odkazy na produkční funkce vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
