# Testy soukromí: souhlasy, mazání, OAuth a metriky reportu

**Vlastník oblasti:** vývoj / testy ochrany dat (souhlas diagnostiky, mazání souborů účtu, hlavička osobního exportu, OAuth `state`) a metrik reportu pro lékaře (TIR, Wellness, epizody, vážení časem, GMI, CV, indexy, citace, snapshoty, krevní tlak).  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_n3_reporty_ochrana_2026_09_28.py`, `test_report_b18_2026_10_02.py`, `test_report_b19_2026_10_02.py` a `test_report_b21_2026_10_02.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`). Modul `test_report_b31_2026_10_02.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`). Dřívější otisk modulu `test_report_b31_2026_10_02.py` byl SHA-256 souboru revize `aaa535a83` s konci řádků CRLF (pracovní kopie); výchozím stavem dorovnání je proto revize `aaa535a83` a nový otisk je v LF jako u ostatních modulů.

| Zdrojový soubor | SHA-256 celého přečteného souboru (na disku) | Řádky |
|---|---|---:|
| `backend/tests/test_n3_reporty_ochrana_2026_09_28.py` | `bbe865eda095d5323a6c6dd37d1fa1822ec12514662ab30175c024065831a81e` | 826 |
| `backend/tests/test_o147_hlavicka_exportu_2026_09_27.py` | `44df66683b2b50ee1758d479ad5b5455146b191e71515ddb7e5e519c4778526b` | 389 |
| `backend/tests/test_oauth_state_persistence_2026_08.py` | `92a6522c66432bd137d1149b92a969e9eab74206c46d69845c749a1ceb594e1a` | 223 |
| `backend/tests/test_opr1_report_2026_10_02.py` | `7c38f29d3821e74ff70fddf7e7da7e898b05eaead53d398bd7689ba1f5d84347` | 125 |
| `backend/tests/test_report_b18_2026_10_02.py` | `e5fd7ffcccc3a76bb48a9ff83d2235324baed286235ba2ab97fa0c8a0e919af2` | 314 |
| `backend/tests/test_report_b19_2026_10_02.py` | `26b0c197337198fb6a23687b383131680c259045f7004f241fa668f68a66beb6` | 426 |
| `backend/tests/test_report_b21_2026_10_02.py` | `0dbfdfacd78555f6dc7ffcc303c37a0e07348b794a94b13bebc84bc27fddefab` | 453 |
| `backend/tests/test_report_b31_2026_10_02.py` | `2a7e3130c65f77888a3e7d27e4d87bbae01386ee4b9f488b390de90a4cf70196` | 355 |

Soubor `test_report_b31_2026_10_02.py` má na disku konce řádků CRLF (nastavení Gitu `core.autocrlf`); obsah po normalizaci na LF má SHA-256 `14df96dbff7a627d09d747069af0eaaacfdf39674f927e638a6dc7193f5b9d42`.

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Souhlasy](../backend/souhlasy-sluzba.md) · [Sběr chyb serveru](../backend/serverovy-sber-chyb.md) · [Vlastní data a mazání](../backend/vlastni-data.md) · [Model B M0](../backend/model-b-m0.md) · [OAuth Oury](../backend/oura-provider-auth.md) · [Router Oury](../backend/oura-router.md) · [Skládání reportu](../backend/report-skladani.md) · [Glykemická knihovna](../backend/glykemicka-knihovna.md)

Osm serverových testových modulů. Tři hlídají ochranu dat: odvolání diagnostického souhlasu, mazání souborů účtu a odložený úklid (balík N3), hlavičku osobního výzkumného exportu (O147) a OAuth `state` pro Ouru (E2). Ostatní, které dávka zařadila do stejné domény, hlídají čísla a texty reportu pro lékaře: hodnocení TIR, Wellness, zotavení z hypa, epizody, dvě měřítka nad a pod cílem, GMI, CV, TITR, indexy, citace, vážení časem, AGP, nejistotu procent, snapshoty, krevní tlak a spánek. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

Žádný z testů nedokládá ochranu soukromí obecně. Každý ověřuje jen konkrétní aserce uvedené u případu, většinou na jednom syntetickém vstupu a s atrapami místo DB, souborového systému nebo poskytovatele. Například odvolání souhlasu se zkouší atrapami session a jedním polem `user_id`, mazání jen ve složce `tmp_path` nebo v upload složce testu, nepřítomnost osobních údajů v souhrnu exportu jen pro řetězec `user_id` a nepředvídatelnost `state` jen nerovností dvou hodnot a jejich délkou. Kde název nebo komentář slibuje víc, uvádějí to meze. Izolaci dat mezi uživateli žádný z případů výslovně neověřuje.

V souborech je 269 evidovaných identit: 152 terminálních test cases, 78 vlastních pomocných definic, 8 registračních kořenů (každý modul jako celek) a 31 vnořených funkcí, tříd a lambd. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují. Dva nové pomocné symboly jsou mimo zmrazený inventář; jsou popsané u modulů 1 a 2 a do počtu identit se nezapočítávají.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, krevní tlak v mmHg, čas v minutách, hodinách nebo dnech podle testu, podíly v %. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) — prezentační pravidla reportu: hodnocení TIR, zvýraznění řádků, štítky GMI, CV, TITR a indexů (moduly 1, 4, 5, 6).
- [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md) — denní Wellness skóre a dny bez hodnocení (modul 1).
- [CALC-CGM-EPISODES](../../medicina/epizody.md) — epizody hypo a výpadek dat (moduly 1 a 4).
- [CALC-BANDS](../../medicina/statistiky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md), [CALC-GMI](../../medicina/statistiky.md), [CALC-RISK-INDICES](../../medicina/statistiky.md) a [CALC-AGP](../../medicina/statistiky.md) — pásma, průměr/SD/CV, GMI, rizikové indexy a percentily AGP (moduly 5–7).
- [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md) a [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md) — pokrytí časem a serverový souhrn `/statistics/cgm-stats` (moduly 5–7).
- [CALC-REPORT-CGM-TIME-BLOCK](../../technika/report-cgm-casove-bloky.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md) a [CALC-REPORT-AGP](../../technika/report-grafy.md) — časové bloky, semafor bloků a AGP v reportu (moduly 5 a 7).
- [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md), [CALC-REPORT-SNIMKY](../../technika/report-snimky.md), [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md) a [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md) — snapshot metrik, trend mezi reporty, krevní tlak a fáze spánku (modul 8).

Případy bez glykemických hodnot (souhlasy, mazání, hlavička exportu, OAuth, katalogy textů, citace, verze cache) vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_n3_reporty_ochrana_2026_09_28.py`

**Zdroj:** `backend/tests/test_n3_reporty_ochrana_2026_09_28.py`

Serverový modul balíku N3 (28. 9. 2026) spojuje report pro lékaře s ochranou dat. Hlídá hodnocení TIR jen z mezinárodního čísla (CL-NEW-03), denní Wellness skóre jen při pokrytí CGM aspoň 70 % (CL-NEW-04), dobu zotavení z hypa přes mezeru v datech (K2), odvolání diagnostického souhlasu (SO-NEW-01), počítání zbylých souborů při mazání (SO-NEW-02) a odložené mazání souborů smazaného účtu (SO-NEW-03). Přijaté reference hlavních volaných funkcí jsou [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0), [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2), [`_add_recovery_times`](../backend/report-epizody-zotaveni-frekvence.md#symbol-d3d589d35f83e7f3), [`_resolve_consented_users`](../backend/serverovy-sber-chyb.md#symbol-3aeb79409b9ad5fb), [`flush_once`](../backend/serverovy-sber-chyb.md#symbol-cef5dd7282be6a49), [`ConsentService.revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69), [`_smaz_strom`](../backend/vlastni-data.md#symbol-9f825d2c7ff4a5eb), [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) a [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013). Případy s argumentem `db` nebo `test_user` závisí na fixture z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Jinak případy žádají jen vestavěné fixture `monkeypatch` a `tmp_path`, vlastní fixture `denik` a parametry parametrizace. Pomocná funkce `_czech_hits` z `tests/test_report_en_p3b_2026_09_28.py` se v tomto balíku nečetla; co přesně považuje za český text, se zde nedokládá. Testovací heslo, e-mailová adresa a token reportu jsou syntetické; hodnoty testovacích hesel, e-mailů, tokenů a připojovacích řetězců se na této stránce neopisují. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-48a4efd2bde7f27c"></a>
#### 1. Širší vlastní cíl nehodnotí vlastní TIR proti 70 %

**ID:** `SYMBOL-48a4efd2bde7f27c` · **Funkce:** `104–143` · **Zmrazený rozsah (historie):** `99–138` · **Původní název:** `test_cl03_sirsi_vlastni_cil_nehodnoti_vlastni_cislo_proti_70`

**Příprava:** Data s cílem 3,9–13,0, TIR 90 % a mezinárodním TIR 50 %; render v češtině. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** V HTML není poznámka „TIR 90,0% — splňuje cíl“ ani čtyři varianty „Výborná/Dobrá kompenzace“. Je tam věta, že mezinárodní TIR 50,0 % je pod cílem. KPI karta TIR v Executive Summary obsahuje „90,0%“, nemá žádnou ze tří barev hodnocení (`#2E7D32`, `#C62828`, `#F57F17`), nese verdikt „Nesplňuje cíl ≥ 70 %“ u mezinárodního čísla a nemá „Pod cílem“. Karta TIR v klíčových metrikách má třídu `blue`, verdikt u mezinárodního čísla a bez „Pod cílem“; v HTML není `Cíl >=70% dle ADA 2024`. Lékařský souhrn nese štítek „MEZINÁR. 50,0%: Nesplňuje cíl“, ne `>OK<` ani „POD CÍLEM“. Tabulka má řádek vlastního cíle 90,0 % „(bez normy)“ a žlutě zvýrazněný (`tgtmiss`) řádek mezinárodního TIR 50,0 %; řádek s třídou `hl` tam není. Citace „Standard: Int. Consensus 2019“ je jednou a za řádkem mezinárodního TIR. Řádek s prostým `TIR (3,9–13,0)` není.

**Meze:** Ověřuje jedno nastavení (90 % proti 50 %) a přesné podřetězce HTML. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-671dbe8179b84e55"></a>
#### 2. Užší vlastní cíl neznamená falešně „pod cílem“

**ID:** `SYMBOL-671dbe8179b84e55` · **Funkce:** `146–157` · **Zmrazený rozsah (historie):** `141–152` · **Původní název:** `test_cl03_uzsi_vlastni_cil_neni_falesne_pod_cilem`

**Příprava:** Cíl 3,9–7,8, TIR 40 %, mezinárodní TIR 85 %, GMI 6,3. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** V HTML není „TIR 40,0% — pod cílem“ ani „Kompenzace pod cílem“. KPI karta TIR nese „Mezinár. TIR 85,0%: … Splňuje cíl“. Hlavička obsahuje větu, že čas v rozmezí 85,0 % (3,9–10,0) splňuje cíl ≥ 70 %. Tabulka má řádek vlastního cíle 3,9–7,8 a nezvýrazněný řádek mezinárodního TIR 85,0 %.

**Meze:** Jedno nastavení; České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-d527d8e915c37741"></a>
#### 3. Bez mezinárodního TIR se kompenzace nehodnotí

**ID:** `SYMBOL-d527d8e915c37741` · **Funkce:** `160–170` · **Zmrazený rozsah (historie):** `155–165` · **Původní název:** `test_cl03_chybi_mezinarodni_tir_nelze_hodnotit`

**Příprava:** Cíl 3,9–13,0, TIR 90 %, bez `tir_std_pct` (starý uložený report podle docstringu). Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** KPI karta TIR neobsahuje „Splňuje cíl“ a obsahuje „Bez hodnocení (chybí mezinárodní TIR)“. Lékařský souhrn má „BEZ HODNOCENÍ“. V HTML jsou věty, že kompenzaci podle TIR nelze hodnotit a mezinárodní TIR v reportu není. Není tam „Výborná kompenzace“ v obou hlídaných tvarech.

**Meze:** Neověřuje skutečný uložený report; chybějící pole jen simuluje. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-68d059aa31f7db75"></a>
#### 4. „Dobrý TIR“ se při vyšším podílu pod 3,9 nepíše

**ID:** `SYMBOL-68d059aa31f7db75` · **Funkce:** `173–186` · **Zmrazený rozsah (historie):** `168–181` · **Původní název:** `test_cl03_dobry_tir_jen_kdyz_mezinarodni_splnuje`

**Příprava:** Dva rendery se standardním cílem 3,9–10,0 a podílem pod 3,9 6 %: TIR i mezinárodní TIR 40 % a podruhé 80 %. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** V obou HTML chybí „Dobrý TIR“ a je nadpis „Zvýšené hypoglykemické riziko“ (s entitou varování).

**Meze:** Docstring popisuje historii (B18 nahradil dřívější větev); test hlídá jen tyto dvě kombinace. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-8176adbf653df75f"></a>
#### 5. Noc a den u vlastního cíle bez barvy hodnocení

**ID:** `SYMBOL-8176adbf653df75f` · **Funkce:** `189–194` · **Zmrazený rozsah (historie):** `184–189` · **Původní název:** `test_cl03_noc_den_a_vikend_u_vlastniho_cile_bez_barvy_hodnoceni`

**Příprava:** Cíl 3,9–13,0, TIR 90 %, mezinárodní 50 %; noc TIR 95 %, den TIR 30 %. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** Každé velké procento (28px, tučné) v HTML má barvu `#546E7A`.

**Meze:** Název jmenuje i víkend, data ale nesou jen `night_stats` a `day_stats`. Pokud regulární výraz nic nenajde, cyklus nic neověří; test nepožaduje, aby nějaký výskyt existoval. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-953f712226d50449"></a>
#### 6. Standardní cíl: texty TIR beze změny

**ID:** `SYMBOL-953f712226d50449` · **Funkce:** `198–214` · **Zmrazený rozsah (historie):** `193–208` · **Původní název:** `test_cl03_standardni_cil_beze_zmeny`

**Příprava:** Parametrizace `tir` = 90, 65 a 40; cíl 3,9–10,0, TIR i mezinárodní TIR stejné. Pomocník `_cz1` (nový symbol) formátuje číslo s čárkou. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** Tabulka má jeden řádek `TIR (3,9–10,0)` s hodnotou a cílem ≥ 70 %, při TIR pod 70 se třídou `tgtmiss`; řádek s `hl` není. Citace cíle je přes značku `sup`, ne „dle ADA 2024“. Řádek vlastního cíle ani „Mezinár.“ nejsou. Při TIR ≥ 70 je poznámka `splňuje cíl (>=70%)` a v KPI kartě „Splňuje cíl“; jinak „pod cílem“.

**Meze:** Docstring zmiňuje bajtové porovnání se starým modulem; to test neprovádí. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-036f29536d9e6fad"></a>
#### 7. Anglický render reportu s vlastním cílem bez češtiny

**ID:** `SYMBOL-036f29536d9e6fad` · **Funkce:** `219–226` · **Zmrazený rozsah (historie):** `213–220` · **Původní název:** `test_cl03_en_render_bez_cestiny`

**Příprava:** Parametrizace tří kombinací (cíl 3,9–13,0 s mezinárodním 50 % nebo bez něj, cíl 3,9–7,8 s mezinárodním 85 %); render `en`.

**Požadovaný assert contract:** `_czech_hits(h)` vrátí prázdný seznam. Pokud je mezinárodní TIR zadán, HTML obsahuje „Intl. TIR“ a „TIR international (3.9–10.0)“.

**Meze:** Co `_czech_hits` hledá, se nečetlo (viz úvod modulu). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-e657669f7c4a25de"></a>
#### 8. Den s jediným měřením nemá skóre 100

**ID:** `SYMBOL-e657669f7c4a25de` · **Funkce:** `275–283` · **Zmrazený rozsah (historie):** `269–277` · **Původní název:** `test_cl04_den_s_jedinym_merenim_neni_100`

**Příprava:** Jedno měření 6,0 mmol/l 15. 7. 2026 a jednodenní období; `_ws` volá [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2) s atrapou DB.

**Požadovaný assert contract:** Výsledek má jeden den, `score` je `None`, `unavailable` je `True` s důvodem `low_coverage`, `coverage_pct` je pod 70 a `is_red_flag` je `False`.

**Meze:** Atrapa DB vrací CGM jen pro dotaz obsahující `glucose_readings`; ostatní dotazy (např. Garmin) dostanou prázdný seznam. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-7247df85ee8666f4"></a>
#### 9. Plný den: skóre jako dřív

**ID:** `SYMBOL-7247df85ee8666f4` · **Funkce:** `286–291` · **Zmrazený rozsah (historie):** `280–285` · **Původní název:** `test_cl04_plny_den_skore_jako_driv`

**Příprava:** 288 měření 6,0 po 5 min jednoho dne.

**Požadovaný assert contract:** `score` je 100, `unavailable` je `False` a `coverage_pct` je 100,0.

**Meze:** Docstring odvozuje 100 ze vzorce bez Garminu; test ověřuje jen výsledné číslo. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-c8175c72fe94e52c"></a>
#### 10. Nevyhodnocený den s hodnotou pod 3,0 zůstává označený

**ID:** `SYMBOL-c8175c72fe94e52c` · **Funkce:** `294–303` · **Zmrazený rozsah (historie):** `288–297` · **Původní název:** `test_cl04_nevyhodnoceny_den_s_hodnotou_pod_3_zustane_red_flag`

**Příprava:** Tři měření jednoho dne, prostřední 2,8 mmol/l.

**Požadovaný assert contract:** `score` je `None`, `is_red_flag` je `True`, `red_flag_reason` je `severe_hypo_unevaluated_day` a `severe_hypo_in_data` je `True`.

**Meze:** Jediný den a jedna hodnota pod 3,0. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-b541e724f6de1f74"></a>
#### 11. Hranice pokrytí 70 % dne

**ID:** `SYMBOL-b541e724f6de1f74` · **Funkce:** `306–318` · **Zmrazený rozsah (historie):** `300–312` · **Původní název:** `test_cl04_hranice_70_procent`

**Příprava:** Tři běhy s 202, 201 a 200 měřeními po 5 min od půlnoci.

**Požadovaný assert contract:** Při 202 a 201 měřeních je `score` vyplněné, při 200 je `None`.

**Meze:** Docstring vysvětluje pokrytí časem a zaokrouhlení (201 měření dá 69,97 %, zobrazí se 70,0 % a den se vyhodnotí); test ověřuje jen výsledek tří běhů. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-15d3dc23b56537c7"></a>
#### 12. Den změny času s plným pokrytím se vyhodnotí

**ID:** `SYMBOL-15d3dc23b56537c7` · **Funkce:** `321–324` · **Zmrazený rozsah (historie):** `315–318` · **Původní název:** `test_cl04_den_zmeny_casu_s_plnym_pokrytim_se_vyhodnoti`

**Příprava:** 276 měření 29. 3. 2026 (den má podle docstringu 23 h).

**Požadovaný assert contract:** První den má datum `2026-03-29` a vyplněné `score`.

**Meze:** Jen jarní změna času. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-9e925cd79ea7f1d4"></a>
#### 13. Průměr skóre jen z vyhodnocených dnů a šedý den v grafu

**ID:** `SYMBOL-9e925cd79ea7f1d4` · **Funkce:** `327–346` · **Zmrazený rozsah (historie):** `321–340` · **Původní název:** `test_cl04_render_prumer_jen_z_vyhodnocenych_a_sedy_den`

**Příprava:** Dva dny Wellness: jeden se skóre 80, druhý bez skóre s označením kvůli hodnotě pod 3,0; render cs a en. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** HTML obsahuje průměrné skóre 80, řádek „Dny bez hodnoceni: 1 (09-02)“, větu o hodnotě pod 3,0 mmol/L a výraz `x.score==null?[0,100]:x.score` pro šedý sloupec. Anglický render nemá `_czech_hits`.

**Meze:** Jen data předaná do renderu, bez výpočtu skóre. Co `_czech_hits` hledá, se nečetlo (viz úvod modulu). Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-2f4bd2df106fe68b"></a>
#### 14. Bez vyhodnoceného dne je průměr pomlčka

**ID:** `SYMBOL-2f4bd2df106fe68b` · **Funkce:** `349–354` · **Zmrazený rozsah (historie):** `343–348` · **Původní název:** `test_cl04_zadny_vyhodnoceny_den_prumer_pomlcka`

**Příprava:** Jediný den bez skóre. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** HTML obsahuje průměrné skóre jako pomlčku (`&#8212;`).

**Meze:** Jeden den, render bez výpočtu. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-0a7864cbf3eb39d4"></a>
#### 15. Zotavení z hypa přes den bez dat je neznámé

**ID:** `SYMBOL-0a7864cbf3eb39d4` · **Funkce:** `369–378` · **Zmrazený rozsah (historie):** `363–372` · **Původní název:** `test_k2_zotaveni_pres_den_bez_dat_je_nezname`

**Příprava:** Čtyři čtení 3,3 po 5 min, další čtení až o den později; jedna událost hypo. Volá [`_add_recovery_times`](../backend/report-epizody-zotaveni-frekvence.md#symbol-d3d589d35f83e7f3).

**Požadovaný assert contract:** `recovery_time_min` je `None` a `recovery_unknown_gap` je `True`.

**Meze:** Jedna událost, mezera celý den. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-dbfef351a895aeaf"></a>
#### 16. Mezera mezi dvěma body nad 4,0 dělá zotavení neznámým

**ID:** `SYMBOL-dbfef351a895aeaf` · **Funkce:** `381–387` · **Zmrazený rozsah (historie):** `375–381` · **Původní název:** `test_k2_mezera_mezi_dvema_potvrzujicimi_body`

**Příprava:** Čtyři čtení 3,3, pak 4,5 ve 20. min a 5,0 až v 80. min.

**Požadovaný assert contract:** `recovery_time_min` je `None` a `recovery_unknown_gap` je `True`.

**Meze:** Jedna mezera 60 min mezi potvrzujícími body. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-ec2811e0ee669ab4"></a>
#### 17. Souvislá data: doba zotavení jako dřív

**ID:** `SYMBOL-ec2811e0ee669ab4` · **Funkce:** `390–398` · **Zmrazený rozsah (historie):** `384–392` · **Původní název:** `test_k2_souvisla_data_beze_zmeny`

**Příprava:** Osm čtení po 5 min (nejnižší 3,0 v 10. min, druhý bod ≥ 4,0 ve 30. min).

**Požadovaný assert contract:** `recovery_time_min` je 20 a `recovery_unknown_gap` je `False`.

**Meze:** Komentář v testu odvozuje 20 min z nadiru v 10. min a bodu ve 30. min; kód porovnává jen výsledné číslo. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-e5e58ba85df4485f"></a>
#### 18. Mezera přesně 20 min se ještě počítá

**ID:** `SYMBOL-e5e58ba85df4485f` · **Funkce:** `401–406` · **Zmrazený rozsah (historie):** `395–400` · **Původní název:** `test_k2_mezera_presne_20_min_se_jeste_pocita`

**Příprava:** Čtení 3,0 v čase 0, 4,5 ve 20. min a 4,8 ve 25. min.

**Požadovaný assert contract:** `recovery_time_min` je 25 a `recovery_unknown_gap` je `False`.

**Meze:** Jen hranice 20 min, bez hodnoty těsně nad ní. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-745c8eeef182d86e"></a>
#### 19. Hranice mezery shodná s metrikami jídel

**ID:** `SYMBOL-745c8eeef182d86e` · **Funkce:** `409–412` · **Zmrazený rozsah (historie):** `403–406` · **Původní název:** `test_k2_hranice_shodna_s_metrikami_jidel`

**Příprava:** Import `services.meal_protocol_service`.

**Požadovaný assert contract:** `er.RECOVERY_MAX_GAP_MIN` se rovná `mps.METRIKY_MAX_MEZERA_MIN`.

**Meze:** Ověřuje jen rovnost dvou konstant, ne jejich hodnotu. Modul `meal_protocol_service` se nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a1f40d20ecbe08d1"></a>
#### 20. Souhlas z paměti se po čekání na DB ověří znovu

**ID:** `SYMBOL-a1f40d20ecbe08d1` · **Funkce:** `436–451` · **Zmrazený rozsah (historie):** `430–445` · **Původní název:** `test_so01_granted_z_cache_se_po_awaitu_overi_znovu`

**Příprava:** Paměť souhlasů vyprázdněna, uživatel A uložen jako udělený, `database.AsyncSessionLocal` nahrazena atrapou `_Sess`, která při dotazu odvolá souhlas A a vrátí pro B řádek `revoked`. Volá [`_resolve_consented_users`](../backend/serverovy-sber-chyb.md#symbol-3aeb79409b9ad5fb); použité [`_store_consent`](../backend/serverovy-sber-chyb.md#symbol-a8f82735ef009a00) a [`on_consent_revoked`](../backend/serverovy-sber-chyb.md#symbol-b23ad62b89db9340).

**Požadovaný assert contract:** `_resolve_consented_users({a, b})` vrátí prázdnou množinu. Na konci se paměť souhlasů vyprázdní.

**Meze:** Simuluje odvolání jen během jednoho dotazu atrapou; skutečnou souběžnost ani DB nespouští. Docstring odkazuje na auditní skript, který se nečetl. Ověřuje jen výsledek funkce, ne obsah zapsaných řádků telemetrie. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-319e607f65bd662d"></a>
#### 21. Bez odvolání zůstává souhlas z paměti

**ID:** `SYMBOL-319e607f65bd662d` · **Funkce:** `454–466` · **Zmrazený rozsah (historie):** `448–460` · **Původní název:** `test_so01_bez_odvolani_granted_z_cache_zustava`

**Příprava:** A uložen jako udělený, atrapa `_Sess` bez odvolání vrátí pro B řádek `granted`.

**Požadovaný assert contract:** `_resolve_consented_users({a, b})` vrátí `{a, b}`.

**Meze:** Jen kladná kontrola k předchozímu případu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-6580e8ced1178152"></a>
#### 22. Zápis telemetrie těsně před uložením odfiltruje odvolaný souhlas

**ID:** `SYMBOL-6580e8ced1178152` · **Funkce:** `469–514` · **Zmrazený rozsah (historie):** `463–508` · **Původní název:** `test_so01_flush_prefiltruje_tesne_pred_zapisem`

**Příprava:** Uživatel uložen jako udělený; atrapa session `_WSess` při otevření odvolá souhlas, atrapa repozitáře `_Repo` jen uloží řádky do slovníku. Do sběrače se vloží jedna chyba s `user_id` přes [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) a spustí se [`flush_once`](../backend/serverovy-sber-chyb.md#symbol-cef5dd7282be6a49).

**Požadovaný assert contract:** Atrapa repozitáře dostala aspoň jeden řádek a všechny řádky mají `user_id` rovné `None`. Na konci se paměť i sběrač vyprázdní.

**Meze:** Odvolání simuluje atrapa při otevření session; neověřuje skutečnou DB ani jiná pole řádku než `user_id`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-6df20c0d76c4f8cd"></a>
#### 23. Odvolání souhlasu smaže paměť znovu po commitu

**ID:** `SYMBOL-6df20c0d76c4f8cd` · **Funkce:** `518–549` · **Zmrazený rozsah (historie):** `512–543` · **Původní název:** `test_so01_revoke_smaze_pamet_souhlasu_znovu_po_commitu`

**Příprava:** Fixture `db` a `test_user`; aktivní verze souhlasu je nahrazena funkcí vracející `None`. Souhlas `analytics_diagnostics` se udělí přes [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3). Funkce `purge_diagnostics_for_user` je obalená tak, že po původním mazání uloží do paměti „udělený“ s aktuální generací (simulace souběžného zápisu telemetrie). Pak se zavolá [`ConsentService.revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69).

**Požadovaný assert contract:** Uvnitř obalu `_store_consent` vrátí pravdivou hodnotu. Po odvolání [`_cached_consent`](../backend/serverovy-sber-chyb.md#symbol-dba216513e4c866b) nevrací uživatele mezi udělenými. Na konci se paměť vyprázdní.

**Meze:** Značka `db`. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Souběžný zápis je simulovaný v obalu, ne skutečným druhým spojením. Docstring zmiňuje paměť na 300 s; test to neověřuje. Funkce `purge_diagnostics_for_user` nemá v obsah/ přijatou kotvu a její tělo se nečetlo. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-092565b7c70d3127"></a>
#### 24. Nečitelná složka při mazání nehlásí nulu

**ID:** `SYMBOL-092565b7c70d3127` · **Funkce:** `567–579` · **Zmrazený rozsah (historie):** `561–573` · **Původní název:** `test_so02_necitelny_adresar_neni_nula`

**Příprava:** Strom `_strom` se třemi soubory; podsložce `medical_docs` se odeberou práva (`chmod 0`). Volá [`_smaz_strom`](../backend/vlastni-data.md#symbol-9f825d2c7ff4a5eb).

**Požadovaný assert contract:** Smazán je 1 soubor, zbylých je aspoň 1 a kořen stromu existuje. Na konci se práva obnoví.

**Meze:** Přeskočí se při běhu pod účtem root (`skipif`). Na systému bez POSIX práv (např. Windows) se výsledek může lišit; test to neošetřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-daa8c55c17ef56ad"></a>
#### 25. Chyba výčtu složky se počítá jako zbylý soubor

**ID:** `SYMBOL-daa8c55c17ef56ad` · **Funkce:** `582–597` · **Zmrazený rozsah (historie):** `576–591` · **Původní název:** `test_so02_chyba_vyctu_adresare_se_pocita`

**Příprava:** Strom `_strom`; `os.scandir` je nahrazen funkcí `_scandir`, která pro `medical_docs` vyhodí `PermissionError`.

**Požadovaný assert contract:** Počet zbylých souborů je aspoň 1.

**Meze:** Počet smazaných souborů neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-755b984c10f6378c"></a>
#### 26. Čitelný strom se smaže celý

**ID:** `SYMBOL-755b984c10f6378c` · **Funkce:** `600–606` · **Zmrazený rozsah (historie):** `594–600` · **Původní název:** `test_so02_citelny_strom_beze_zmeny`

**Příprava:** Strom `_strom` se třemi soubory.

**Požadovaný assert contract:** `_smaz_strom` vrátí `(3, 0)` a kořen už neexistuje; pro neexistující cestu vrátí `(0, 0)`.

**Meze:** Jen malý syntetický strom v `tmp_path`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cfae169705e585af"></a>
#### 27. Když selže přesun do koše i mazání, zůstane značka a úklid soubory dočistí

**ID:** `SYMBOL-cfae169705e585af` · **Funkce:** `668–715` · **Zmrazený rozsah (historie):** `662–709` · **Původní název:** `test_so03_presun_i_mazani_selze_znacka_a_uklid`

**Příprava:** Fixture `db` a `denik`; uživatel z `_user`, dva soubory v jeho složce v `settings.upload_dir`. Přesun do koše vyhodí `OSError` a `os.remove` uvnitř složky `PermissionError`; logger je špion `_SpionLogu`. Volá [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) a dvakrát [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013).

**Požadovaný assert contract:** Výsledek mazání má `files_cleanup_pending` ≥ 1 a `files_cleanup_scheduled` je `deferred_marker`. Po obnovení `os.remove` je v koši právě jedna značka uživatele. První úklid (čerstvá značka) složku ponechá a `ponechano_cerstve` je ≥ 1. Úklid s časem o 25 h později složku smaže, značka zmizí, `znacky_vyrizeno` je 1 a `smazano` ≥ 2.

**Meze:** Značka `db`. Fixture `db` z `conftest.py` se nečetla (viz úvod modulu); `test_user` tento případ nežádá. Docstring zmiňuje týdenní úklid; test volá úklid přímo, plán neověřuje. Zápisy deníku mazání (fixture `denik`) ani záznamy špiona neověřuje. Pracuje v `settings.upload_dir`, jehož hodnota se nečetla. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b444f45f129acc05"></a>
#### 28. Značka existujícího účtu nic nesmaže

**ID:** `SYMBOL-b444f45f129acc05` · **Funkce:** `719–744` · **Zmrazený rozsah (historie):** `713–738` · **Původní název:** `test_so03_znacka_ziveho_uctu_nic_nesmaze`

**Příprava:** Fixture `db`; uživatel z `_user` se souborem ve složce a značka v koši stará 3 dny. Logger je špion `_SpionLogu`.

**Požadovaný assert contract:** Po úklidu [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013) soubor i značka existují, `ponechano_zivy_ucet` je ≥ 1 a špion zachytil chybu `account.trash_of_live_account_kept`.

**Meze:** Značka `db`. Fixture `db` z `conftest.py` se nečetla (viz úvod modulu); `test_user` tento případ nežádá. Docstring zmiňuje obnovu zálohy DB; test ji jen modeluje existujícím uživatelem. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5d492e30af62e806"></a>
#### 29. Značka v koši se rozpozná, jiná přípona ne

**ID:** `SYMBOL-5d492e30af62e806` · **Funkce:** `747–752` · **Zmrazený rozsah (historie):** `741–746` · **Původní název:** `test_so03_znacka_je_rozpoznana_ne_neznama_polozka`

**Příprava:** Dva názvy položky koše (přípona `.odlozeno` a `.jinak`). Volá [`_rozeber_polozku_kose`](../backend/vlastni-data.md#symbol-a1a753c28b3bd86a).

**Požadovaný assert contract:** U značky vrátí uid 42 a čas s rokem 2026; u jiné přípony `None`.

**Meze:** Ověřuje jen uid a rok, ne celý čas. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c7f6f1bfda881a75"></a>
#### 30. Úplný report z DB česky i anglicky

**ID:** `SYMBOL-c7f6f1bfda881a75` · **Funkce:** `793–826` · **Zmrazený rozsah (historie):** `787–820` · **Původní název:** `test_uplny_render_z_db_cz_en`

**Příprava:** Fixture `db` a `test_user`; `_seed_n3` vloží profil s cílem 3,9–13,0 a 26 dní Dexcom po 5 min se řídkým dnem a noční mezerou. Volá [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) a dvakrát [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba) se syntetickým tokenem reportu (hodnota se neopisuje).

**Požadovaný assert contract:** Řídký den nemá skóre, je označený a je v `wellness_unavailable_days`. Součet dobrých a špatných dnů IR modifikátoru se rovná počtu dnů se skóre. Aspoň jedna událost hypo má `recovery_unknown_gap`, `unknown_gap_count` je ≥ 1 a žádná doba zotavení není 200 min a víc. Český report má řádky vlastního i mezinárodního TIR, nemá `Cíl >=70% dle ADA 2024` a má „Dny bez hodnocení:“ a „Bez konce v datech:“. Anglický report nemá `_czech_hits` a má „TIR own target (3.9–13.0)“, „Days not scored:“ a „No end in the data:“.

**Meze:** Značka `db`. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Proměnná `hyp` slouží jen jako zpráva aserce. Výběr dní podle aktuálního data může záviset na čase běhu. Co `_czech_hits` hledá, se nečetlo (viz úvod modulu). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="novy-symbol-cz1"></a>
#### Nový symbol mimo zmrazený inventář: Pomocník `_cz1`: číslo s desetinnou čárkou

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `50–52` · **Původní název:** `_cz1`

**Příprava:** Pomocná funkce modulu (podle docstringu BE-4 z 29. 10. 2026).

**Požadovaný assert contract:** Není test case; vrátí číslo na jedno desetinné místo s čárkou. Používá ho případ `test_cl03_standardni_cil_beze_zmeny`.

**Meze:** Jen formát textu, žádný výpočet. Vazba: bez CALC karty.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-n3-reporty-ochrana-2026-09-28"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_n3_reporty_ochrana_2026_09_28.py` · **Umístění:** `1–826` · **Role:** registrační kořen

Registrační kořen modulu. Na úrovni modulu importuje `routers.export_report` jako `er` a `routers.report_html` jako `rh` a definuje konstantu `UTC`. Vlastní fixture je `denik`. Šest asynchronních případů nemá dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Čtyři případy mají značku `db`, jeden `skipif` pro běh pod účtem root a dva parametrizaci. Docstring uvádí, že případy označené „DNES SPADNE“ byly puštěny proti kódu před opravou; to je tvrzení autora testu, ne doklad této reference.

<a id="symbol-c2821503ae3327ca"></a>
#### `_data`

**ID:** `SYMBOL-c2821503ae3327ca` · **Umístění:** `54–72` · **Zmrazený rozsah (historie):** `49–67` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) pro 14 dní: cíl `lo`–`hi`, TIR, podíl pod 3,9, nad cílem jako doplněk do 100, 4 000 čtení, průměr 8,5 a GMI; mezinárodní TIR `tir_std_pct` jen když `std` není `None`; další pole z `advanced_extra`. Podle výskytu jména ve zdroji ho používá 9 z 30 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 13, 14).

<a id="symbol-0f5c1a68d8be76c7"></a>
#### `_render`

**ID:** `SYMBOL-0f5c1a68d8be76c7` · **Umístění:** `75–77` · **Zmrazený rozsah (historie):** `70–72` · **Role:** pomocná definice

Vykreslí report přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez snímků a s pevnými texty platnosti; jazyk podle `locale`. Podle výskytu jména ve zdroji ho používá 9 z 30 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 13, 14).

<a id="symbol-dce856f280a65740"></a>
#### `_exec_tir_kpi`

**ID:** `SYMBOL-dce856f280a65740` · **Umístění:** `80–84` · **Zmrazený rozsah (historie):** `75–79` · **Role:** pomocná definice

Regulárním výrazem vyřízne obsah KPI karty TIR v Executive Summary; když chybí, aserce selže. Podle výskytu jména ve zdroji ho používá 4 z 30 případů modulu (č. 1, 2, 3, 6).

<a id="symbol-12e7830f01d17976"></a>
#### `_doc_tir_kpi`

**ID:** `SYMBOL-12e7830f01d17976` · **Umístění:** `87–91` · **Zmrazený rozsah (historie):** `82–86` · **Role:** pomocná definice

Vyřízne blok KPI TIR v lékařském souhrnu; když chybí, aserce selže. Podle výskytu jména ve zdroji ho používá 2 z 30 případů modulu (č. 1, 3).

<a id="symbol-3ec234e8965abf1a"></a>
#### `_tir_card`

**ID:** `SYMBOL-3ec234e8965abf1a` · **Umístění:** `94–97` · **Zmrazený rozsah (historie):** `89–92` · **Role:** pomocná definice

Vyřízne kartu „Čas v rozmezí (TIR)“ a vrátí její třídu a obsah oddělené svislou čarou. Podle výskytu jména ve zdroji ho používá 1 z 30 případů modulu (č. 1).

<a id="symbol-9a7157d201b81a31"></a>
#### `_CgmRow`

**ID:** `SYMBOL-9a7157d201b81a31` · **Umístění:** `233–238` · **Zmrazený rozsah (historie):** `227–232` · **Role:** pomocná definice

Malá třída řádku CGM se sloty `value` a `timestamp`. Podle výskytu jména ve zdroji ho žádný z 30 případů modulu nevolá přímo; používají ho helpery [`_den`](#symbol-311f22d750e3fa32).

<a id="symbol-591d92b98dc460b1"></a>
#### `_CgmRow.__init__`

**ID:** `SYMBOL-591d92b98dc460b1` · **Umístění:** `236–238` · **Zmrazený rozsah (historie):** `230–232` · **Role:** pomocná definice · **Vlastník:** [`_CgmRow`](#symbol-9a7157d201b81a31)

Uloží hodnotu a čas.

<a id="symbol-b96fafb8192716e6"></a>
#### `_Res`

**ID:** `SYMBOL-b96fafb8192716e6` · **Umístění:** `241–246` · **Zmrazený rozsah (historie):** `235–240` · **Role:** pomocná definice

Výsledek atrapy DB s metodou `fetchall`. Podle výskytu jména ve zdroji ho žádný z 30 případů modulu nevolá přímo; používají ho helpery [`_FakeDb`](#symbol-6c7222a8606221ca).

<a id="symbol-a22898a418374bd8"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-a22898a418374bd8` · **Umístění:** `242–243` · **Zmrazený rozsah (historie):** `236–237` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b96fafb8192716e6)

Uloží řádky.

<a id="symbol-2efd3e48858dea26"></a>
#### `_Res.fetchall`

**ID:** `SYMBOL-2efd3e48858dea26` · **Umístění:** `245–246` · **Zmrazený rozsah (historie):** `239–240` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b96fafb8192716e6)

Vrátí kopii řádků jako seznam.

<a id="symbol-6c7222a8606221ca"></a>
#### `_FakeDb`

**ID:** `SYMBOL-6c7222a8606221ca` · **Umístění:** `249–257` · **Zmrazený rozsah (historie):** `243–251` · **Role:** pomocná definice

Atrapa asynchronní DB pro výpočet Wellness: vrací zadané CGM řádky. Podle výskytu jména ve zdroji ho žádný z 30 případů modulu nevolá přímo; používají ho helpery [`_ws`](#symbol-0787b7ec5358b5c9).

<a id="symbol-332fd4d6211ba2c5"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-332fd4d6211ba2c5` · **Umístění:** `250–251` · **Zmrazený rozsah (historie):** `244–245` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-6c7222a8606221ca)

Uloží seznam CGM řádků.

<a id="symbol-d1a499d49f1a4a17"></a>
#### `_FakeDb.execute`

**ID:** `SYMBOL-d1a499d49f1a4a17` · **Umístění:** `253–257` · **Zmrazený rozsah (historie):** `247–251` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-6c7222a8606221ca)

Asynchronně vrátí CGM řádky, když text dotazu obsahuje `glucose_readings`, jinak prázdný výsledek.

<a id="symbol-f5046fc8abf0beeb"></a>
#### `_period`

**ID:** `SYMBOL-f5046fc8abf0beeb` · **Umístění:** `260–262` · **Zmrazený rozsah (historie):** `254–256` · **Role:** pomocná definice

Vrátí začátek období z [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) a konec jako místní půlnoc zadaného dne převedenou na UTC. Podle výskytu jména ve zdroji ho používá 5 z 30 případů modulu (č. 8, 9, 10, 11, 12).

<a id="symbol-311f22d750e3fa32"></a>
#### `_den`

**ID:** `SYMBOL-311f22d750e3fa32` · **Umístění:** `265–268` · **Zmrazený rozsah (historie):** `259–262` · **Role:** pomocná definice

Vytvoří `n` řádků CGM se zadanou hodnotou od místní půlnoci dne s krokem `krok_min`. Podle výskytu jména ve zdroji ho používá 5 z 30 případů modulu (č. 8, 9, 10, 11, 12).

<a id="symbol-0787b7ec5358b5c9"></a>
#### `_ws`

**ID:** `SYMBOL-0787b7ec5358b5c9` · **Umístění:** `271–272` · **Zmrazený rozsah (historie):** `265–266` · **Role:** pomocná definice

Spustí [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2) pro uživatele 1 s atrapou `_FakeDb` přes `asyncio.run`. Podle výskytu jména ve zdroji ho používá 5 z 30 případů modulu (č. 8, 9, 10, 11, 12).

<a id="symbol-d6a36ef2c9408c5c"></a>
#### `_r`

**ID:** `SYMBOL-d6a36ef2c9408c5c` · **Umístění:** `361–362` · **Zmrazený rozsah (historie):** `355–356` · **Role:** pomocná definice

Vytvoří čtení jako `SimpleNamespace` s časem a hodnotou. Podle výskytu jména ve zdroji ho používá 4 z 30 případů modulu (č. 15, 16, 17, 18).

<a id="symbol-79367ab630f763c0"></a>
#### `_hypo_event`

**ID:** `SYMBOL-79367ab630f763c0` · **Umístění:** `365–366` · **Zmrazený rozsah (historie):** `359–360` · **Role:** pomocná definice

Vytvoří slovník události hypo se začátkem a trváním (výchozí 15 min). Podle výskytu jména ve zdroji ho používá 4 z 30 případů modulu (č. 15, 16, 17, 18).

<a id="symbol-67fd93e7d480f3b1"></a>
#### `_Sess`

**ID:** `SYMBOL-67fd93e7d480f3b1` · **Umístění:** `419–433` · **Zmrazený rozsah (historie):** `413–427` · **Role:** pomocná definice

Atrapa asynchronní session pro paměť souhlasů: při dotazu volitelně zavolá `on_execute` a vrátí objekt s metodou `all` nad zadanými řádky. Podle výskytu jména ve zdroji ho používá 2 z 30 případů modulu (č. 20, 21).

<a id="symbol-d5e6eb33fdb74a51"></a>
#### `_Sess.__init__`

**ID:** `SYMBOL-d5e6eb33fdb74a51` · **Umístění:** `420–422` · **Zmrazený rozsah (historie):** `414–416` · **Role:** pomocná definice · **Vlastník:** [`_Sess`](#symbol-67fd93e7d480f3b1)

Uloží zpětné volání a řádky.

<a id="symbol-0b49fab5dc65f08b"></a>
#### `_Sess.__aenter__`

**ID:** `SYMBOL-0b49fab5dc65f08b` · **Umístění:** `424–425` · **Zmrazený rozsah (historie):** `418–419` · **Role:** pomocná definice · **Vlastník:** [`_Sess`](#symbol-67fd93e7d480f3b1)

Vrátí sebe.

<a id="symbol-a590563b8381033b"></a>
#### `_Sess.__aexit__`

**ID:** `SYMBOL-a590563b8381033b` · **Umístění:** `427–428` · **Zmrazený rozsah (historie):** `421–422` · **Role:** pomocná definice · **Vlastník:** [`_Sess`](#symbol-67fd93e7d480f3b1)

Vrátí `False` (výjimky nepotlačí).

<a id="symbol-b8c6a86f5d82787b"></a>
#### `_Sess.execute`

**ID:** `SYMBOL-b8c6a86f5d82787b` · **Umístění:** `430–433` · **Zmrazený rozsah (historie):** `424–427` · **Role:** pomocná definice · **Vlastník:** [`_Sess`](#symbol-67fd93e7d480f3b1)

Zavolá `on_execute`, pokud je zadané, a vrátí `SimpleNamespace` s lambdou `all`.

<a id="symbol-b604ece8872d2c77"></a>
#### `_strom`

**ID:** `SYMBOL-b604ece8872d2c77` · **Umístění:** `556–562` · **Zmrazený rozsah (historie):** `550–556` · **Role:** pomocná definice

Vytvoří v `tmp_path` složku `123` s podsložkou `medical_docs` a třemi jednobajtovými soubory. Podle výskytu jména ve zdroji ho používá 3 z 30 případů modulu (č. 24, 25, 26).

<a id="symbol-619686c7e1a0b5d0"></a>
#### `_SpionLogu`

**ID:** `SYMBOL-619686c7e1a0b5d0` · **Umístění:** `613–627` · **Zmrazený rozsah (historie):** `607–621` · **Role:** pomocná definice

Špion loggeru: `error` a `exception` ukládají událost a pojmenované argumenty do seznamu `errory`, `warning` a `info` nic nedělají. Podle výskytu jména ve zdroji ho používá 2 z 30 případů modulu (č. 27, 28).

<a id="symbol-51fd1e9c0bade8b3"></a>
#### `_SpionLogu.__init__`

**ID:** `SYMBOL-51fd1e9c0bade8b3` · **Umístění:** `614–615` · **Zmrazený rozsah (historie):** `608–609` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-619686c7e1a0b5d0)

Založí prázdný seznam `errory`.

<a id="symbol-9a1b37d295cef3bc"></a>
#### `_SpionLogu.error`

**ID:** `SYMBOL-9a1b37d295cef3bc` · **Umístění:** `617–618` · **Zmrazený rozsah (historie):** `611–612` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-619686c7e1a0b5d0)

Přidá událost a argumenty do `errory`.

<a id="symbol-8ecfa0a536dd0bc3"></a>
#### `_SpionLogu.warning`

**ID:** `SYMBOL-8ecfa0a536dd0bc3` · **Umístění:** `620–621` · **Zmrazený rozsah (historie):** `614–615` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-619686c7e1a0b5d0)

Nic nedělá.

<a id="symbol-2e36abfafbf34296"></a>
#### `_SpionLogu.info`

**ID:** `SYMBOL-2e36abfafbf34296` · **Umístění:** `623–624` · **Zmrazený rozsah (historie):** `617–618` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-619686c7e1a0b5d0)

Nic nedělá.

<a id="symbol-478631f88a0cd804"></a>
#### `_SpionLogu.exception`

**ID:** `SYMBOL-478631f88a0cd804` · **Umístění:** `626–627` · **Zmrazený rozsah (historie):** `620–621` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-619686c7e1a0b5d0)

Přidá událost a argumenty do `errory`.

<a id="symbol-df34373acc5a9c0c"></a>
#### `_kos`

**ID:** `SYMBOL-df34373acc5a9c0c` · **Umístění:** `630–633` · **Zmrazený rozsah (historie):** `624–627` · **Role:** pomocná definice

Vrátí cestu ke koši `.trash` v `settings.upload_dir` (hodnota konfigurace se nečetla). Podle výskytu jména ve zdroji ho používá 2 z 30 případů modulu (č. 27, 28); dále helpery [`_znacky`](#symbol-c3c6415a627ec717).

<a id="symbol-c3c6415a627ec717"></a>
#### `_znacky`

**ID:** `SYMBOL-c3c6415a627ec717` · **Umístění:** `636–639` · **Zmrazený rozsah (historie):** `630–633` · **Role:** pomocná definice

Vrátí názvy značek v koši, které začínají `uid-` a končí `.odlozeno`; bez koše prázdný seznam. Podle výskytu jména ve zdroji ho používá 1 z 30 případů modulu (č. 27).

<a id="symbol-499af653371742a6"></a>
#### `denik`

**ID:** `SYMBOL-499af653371742a6` · **Umístění:** `643–648` · **Zmrazený rozsah (historie):** `637–642` · **Role:** pomocná definice

Fixture: přesměruje cestu deníku mazání (`erasure_ledger.cesta_deniku`) na soubor v `tmp_path` a cestu vrátí. Podle argumentů ve zdroji ho jako fixture žádá 1 z 30 případů modulu (č. 27).

<a id="symbol-8aba3ffe4d82da15"></a>
#### `_zapis`

**ID:** `SYMBOL-8aba3ffe4d82da15` · **Umístění:** `651–653` · **Zmrazený rozsah (historie):** `645–647` · **Role:** pomocná definice

Zapíše bajty do souboru (výchozí obsah je krátký text). Podle výskytu jména ve zdroji ho používá 2 z 30 případů modulu (č. 27, 28).

<a id="symbol-3697f08e6c9a565a"></a>
#### `_user`

**ID:** `SYMBOL-3697f08e6c9a565a` · **Umístění:** `656–664` · **Zmrazený rozsah (historie):** `650–658` · **Role:** pomocná definice

Asynchronně vytvoří a uloží (`flush`) aktivního uživatele se zadaným jménem, syntetickým e-mailem a otiskem testovacího hesla (hodnoty se neopisují). Podle výskytu jména ve zdroji ho používá 2 z 30 případů modulu (č. 27, 28).

<a id="symbol-63fb02767e712115"></a>
#### `_seed_n3`

**ID:** `SYMBOL-63fb02767e712115` · **Umístění:** `759–789` · **Zmrazený rozsah (historie):** `753–783` · **Role:** pomocná definice

Asynchronně vloží profil s cílem 3,9–13,0 a CGM Dexcom po 5 min za `days` dní (výchozí 26) s hodnotami zhruba 9–12,5. Den před 5 dny má jen tři měření (prostřední 2,8), den před 8 dny má mezi 2:00 a 6:00 jen čtení 3,2 do 2:25. Vrátí oba dny. Podle výskytu jména ve zdroji ho používá 1 z 30 případů modulu (č. 30).

## Modul 2: `test_o147_hlavicka_exportu_2026_09_27.py`

**Zdroj:** `backend/tests/test_o147_hlavicka_exportu_2026_09_27.py`

Serverový modul O147 (27. 9. 2026) hlídá, že výzkumné skripty Modelu B a C čtou osobní export jen s platnou hlavičkou `export_manifest.json` (datum vytvoření, souhlas `model_training`, žádné potlačení, otisky CSV). Kontrolu dělá [`require_personal_export_manifest`](../backend/model-b-m0.md#symbol-bbdeee6c81a11ca3), prázdnost složky [`export_dir_has_data`](../backend/model-b-m0.md#symbol-26fd9abc9a32778c). Docstring modulu uvádí, že pracuje jen se syntetickými daty v `tmp_path` a bez DB. Případy nežádají argumentem žádnou fixture z `conftest.py`; případné automatické fixture z `conftest.py` se nečetly. Tři případy importují výzkumné skripty (`scripts.model_b_*`, `scripts.model_c_m0_data_audit`) a jeden čte jejich text; skripty se v tomto balíku nečetly. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-07c221fb3252f611"></a>
#### 1. Platná hlavička projde a souhrn nemá řetězec `user_id`

**ID:** `SYMBOL-07c221fb3252f611` · **Funkce:** `111–119` · **Zmrazený rozsah (historie):** `103–111` · **Původní název:** `test_platna_hlavicka_projde_a_vrati_souhrn_bez_osobnich_udaju`

**Příprava:** Platný syntetický export z `_export`; volání [`require_personal_export_manifest`](../backend/model-b-m0.md#symbol-bbdeee6c81a11ca3) s časem `NOW`.

**Požadovaný assert contract:** Souhrn má `export_created_at` 1. 10. 2026 6:00Z, `subject_count` 1, `file_count` 2, `consent_purpose` `model_training`, `manifest_sha256` začínající `sha256:` a v JSON souhrnu není řetězec `user_id`.

**Meze:** Nepřítomnost se kontroluje jen pro řetězec `user_id`; jiné osobní údaje se nevyjmenovávají. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ff0916a7c7a41898"></a>
#### 2. Export bez hlavičky se nečte

**ID:** `SYMBOL-ff0916a7c7a41898` · **Funkce:** `122–132` · **Zmrazený rozsah (historie):** `114–124` · **Původní název:** `test_export_bez_hlavicky_se_necte`

**Příprava:** Platný export, pak se smaže soubor hlavičky.

**Požadovaný assert contract:** Volání vyhodí `ResearchExportManifestError` a text chyby obsahuje „O147“, název hlavičky, `model_training` a název runbooku `MODEL-B-M0-DATA-EXPORT-RUNBOOK.md`.

**Meze:** Ověřuje jen text chyby, ne to, že se nic nepřečetlo. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d73dd68b0ec03b9d"></a>
#### 3. Neexistující složka se nečte

**ID:** `SYMBOL-d73dd68b0ec03b9d` · **Funkce:** `135–137` · **Zmrazený rozsah (historie):** `127–129` · **Původní název:** `test_neexistujici_slozka_se_necte`

**Příprava:** Cesta, která neexistuje.

**Požadovaný assert contract:** Volání vyhodí `ResearchExportManifestError` se zprávou obsahující „neexistuje“.

**Meze:** Jedna cesta. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a370c8134bb0493b"></a>
#### 4. Neúplná nebo chybná hlavička se nečte

**ID:** `SYMBOL-a370c8134bb0493b` · **Funkce:** `155–158` · **Zmrazený rozsah (historie):** `147–150` · **Původní název:** `test_neuplna_hlavicka_se_necte`

**Příprava:** Parametrizace deseti změn hlavičky: chybějící, bez zóny, nečitelné, budoucí a 31 dní staré `created_at`, jiné `manifest_version` a `export_schema_version`, prázdné a chybějící `subjects` a chybějící `files`.

**Požadovaný assert contract:** Každá změna vyhodí `ResearchExportManifestError` se zprávou odpovídající zadanému vzoru (název pole, „v budoucnosti“ nebo „starý 31 dní“).

**Meze:** Vzor `match` je regulární výraz hledaný ve zprávě; přesné znění zprávy neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5c8947264fa179b8"></a>
#### 5. Účet bez platného souhlasu nebo potlačený se nečte

**ID:** `SYMBOL-5c8947264fa179b8` · **Funkce:** `179–183` · **Zmrazený rozsah (historie):** `171–175` · **Původní název:** `test_ucet_bez_platneho_souhlasu_nebo_potlaceny_se_necte`

**Příprava:** Parametrizace deseti změn položky účtu: odvolaný nebo chybějící stav souhlasu, jiný účel, chybějící nebo tři dny staré ověření souhlasu, neznámé, pravdivé nebo řetězcové potlačení a `user_id` jako řetězec nebo `True`.

**Požadovaný assert contract:** Každá změna vyhodí `ResearchExportManifestError` se zprávou odpovídající vzoru.

**Meze:** Docstring zmiňuje deník odvolání; test pracuje jen s polem hlavičky, deník nečte. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2832c26788426805"></a>
#### 6. Dvakrát tentýž účet se nečte

**ID:** `SYMBOL-2832c26788426805` · **Funkce:** `186–189` · **Zmrazený rozsah (historie):** `178–181` · **Původní název:** `test_dvakrat_tentyz_ucet_se_necte`

**Příprava:** Hlavička se dvěma stejnými položkami účtu.

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou „víckrát“.

**Meze:** Jen duplicitní `user_id` 1. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5b9c80dc4ac6ee84"></a>
#### 7. Druhý účet s odvolaným souhlasem zastaví celý export

**ID:** `SYMBOL-5b9c80dc4ac6ee84` · **Funkce:** `192–200` · **Zmrazený rozsah (historie):** `184–192` · **Původní název:** `test_druhy_ucet_s_odvolanym_souhlasem_zastavi_cely_export`

**Příprava:** Hlavička s účtem 1 (udělený) a účtem 2 (odvolaný).

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou obsahující `user_id=2`.

**Meze:** Jen dva účty. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e8b120a2725337a7"></a>
#### 8. Hlavička jiného účtu, než jehož data export nese, se nečte

**ID:** `SYMBOL-e8b120a2725337a7` · **Funkce:** `203–208` · **Zmrazený rozsah (historie):** `195–200` · **Původní název:** `test_hlavicka_jineho_uctu_nez_v_exportu_se_necte`

**Příprava:** Hlavička se souhlasem jen u účtu 2.

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou „souhlas musí být ověřený“.

**Meze:** Podle docstringu export nese data účtu 1; odkud kontrola bere účet exportu, se zde nečetlo (automatická fixture modulu nastaví `PERSONAL_EXPORT_USER_IDS` na 1). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ee87de4506a968ce"></a>
#### 9. Přidané CSV, které hlavička nezná, se nečte

**ID:** `SYMBOL-ee87de4506a968ce` · **Funkce:** `211–215` · **Zmrazený rozsah (historie):** `203–207` · **Původní název:** `test_pridane_csv_ktere_hlavicka_nezna_se_necte`

**Příprava:** Platný export a jeden další soubor CSV.

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou „nezná: model_b_meal_events.csv“.

**Meze:** Jen přípona `.csv`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c445d67a1bd1f28f"></a>
#### 10. CSV změněné po exportu se nečte

**ID:** `SYMBOL-c445d67a1bd1f28f` · **Funkce:** `218–224` · **Zmrazený rozsah (historie):** `210–216` · **Původní název:** `test_zmenene_csv_po_exportu_se_necte`

**Příprava:** Platný export; jeden CSV soubor se přepíše jinou hodnotou.

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou „neodpovídá otisku“.

**Meze:** Jedna změna jednoho souboru. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3289a2e9462af915"></a>
#### 11. Chybějící soubor z hlavičky se nečte

**ID:** `SYMBOL-3289a2e9462af915` · **Funkce:** `227–231` · **Zmrazený rozsah (historie):** `219–223` · **Původní název:** `test_chybejici_soubor_z_hlavicky_se_necte`

**Příprava:** Platný export; jeden CSV soubor se smaže.

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou „soubor chybí“.

**Meze:** Jeden soubor. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d371bc40e3b51ca9"></a>
#### 12. Špatný tvar otisku se nečte

**ID:** `SYMBOL-d371bc40e3b51ca9` · **Funkce:** `234–240` · **Zmrazený rozsah (historie):** `226–232` · **Původní název:** `test_spatny_tvar_otisku_se_necte`

**Příprava:** V hlavičce se otisk jednoho souboru nahradí tvarem `md5:abc`.

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou obsahující `sha256`.

**Meze:** Jen jeden chybný tvar. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e817c5ec8dfaa960"></a>
#### 13. Poškozený JSON hlavičky se nečte

**ID:** `SYMBOL-e817c5ec8dfaa960` · **Funkce:** `243–247` · **Zmrazený rozsah (historie):** `235–239` · **Původní název:** `test_poskozeny_json_se_necte`

**Příprava:** Soubor hlavičky obsahuje nedokončený JSON.

**Požadovaný assert contract:** Vyhodí `ResearchExportManifestError` se zprávou „platný JSON“.

**Meze:** Jeden vzor poškození. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-396f6a8ef79e421c"></a>
#### 14. Export starý přesně 30 dní ještě projde

**ID:** `SYMBOL-396f6a8ef79e421c` · **Funkce:** `250–256` · **Zmrazený rozsah (historie):** `242–248` · **Původní název:** `test_hranice_stari_30_dni_jeste_projde`

**Příprava:** Hlavička i ověření souhlasu 30 dní před `NOW`.

**Požadovaný assert contract:** Souhrn má `export_age_days` 30.

**Meze:** Hranice 31 dní je v parametrizaci neúplné hlavičky. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-86edb601fbcd682d"></a>
#### 15. Rozpoznání složky s daty

**ID:** `SYMBOL-86edb601fbcd682d` · **Funkce:** `259–263` · **Zmrazený rozsah (historie):** `251–255` · **Původní název:** `test_export_dir_has_data`

**Příprava:** Neexistující složka, prázdná složka a platný export. Volá [`export_dir_has_data`](../backend/model-b-m0.md#symbol-26fd9abc9a32778c).

**Požadovaný assert contract:** Pro první dvě vrátí `False`, pro export `True`.

**Meze:** Tři stavy. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5d2945aa0a37a759"></a>
#### 16. Skripty s osobním exportem volají kontrolu hlavičky v `main()`

**ID:** `SYMBOL-5d2945aa0a37a759` · **Funkce:** `278–301` · **Zmrazený rozsah (historie):** `270–293` · **Původní název:** `test_kazdy_skript_s_osobnim_exportem_kontroluje_hlavicku_v_main`

**Příprava:** Seznam skriptů z `_skripty_s_osobnim_exportem`; každý se parsuje modulem `ast`.

**Požadovaný assert contract:** Skriptů je aspoň 6 a ve funkci `main` nejvyšší úrovně každého z nich je volání se jménem `require_personal_export_manifest`; seznam skriptů bez něj je prázdný.

**Meze:** Ověřuje jen přítomnost volání v `main`, ne jeho pořadí před čtením dat; docstring „PŘED čtením“ tím doložen není. Skript bez funkce `main` by se počítal jako bez kontroly. Skripty se v tomto balíku nečetly. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-00afa8c9881aada9"></a>
#### 17. Skript bez hlavičky skončí hned na vstupu

**ID:** `SYMBOL-00afa8c9881aada9` · **Funkce:** `321–348` · **Zmrazený rozsah (historie):** `313–340` · **Původní název:** `test_skript_bez_hlavicky_skonci_hned_na_vstupu`

**Příprava:** Parametrizace šesti skriptů; export bez hlavičky z `_export_bez_hlavicky`, argumenty příkazové řádky přes `sys.argv` (u tří skriptů i neexistující veřejná data).

**Požadovaný assert contract:** `mod.main()` vyhodí `ResearchExportManifestError` se zprávou „O147“.

**Meze:** Neověřuje, že skript předtím nic nepřečetl; jen typ a text výjimky. Import skriptu může mít vlastní vedlejší účinky, které se nečetly. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-44c5a18e18ddede9"></a>
#### 18. M0 bez osobního exportu běží dál

**ID:** `SYMBOL-44c5a18e18ddede9` · **Funkce:** `355–368` · **Zmrazený rozsah (historie):** `347–360` · **Původní název:** `test_m0_bez_osobniho_exportu_bezi_dal_jako_driv`

**Příprava:** Skript `model_b_m0_data_audit`; `_read_prior_split` je nahrazen funkcí `_stop`, která vyhodí `_DalsiKrok`; složka osobního exportu neexistuje.

**Požadovaný assert contract:** `m0.main()` vyhodí `_DalsiKrok`, tedy doběhne za kontrolu hlavičky.

**Meze:** Jen skript M0 a neexistující složka; prázdnou složku tento případ nezkouší, i když ji docstring zmiňuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d53fc92647e546a4"></a>
#### 19. M0 s platnou hlavičkou pokračuje

**ID:** `SYMBOL-d53fc92647e546a4` · **Funkce:** `371–389` · **Zmrazený rozsah (historie):** `363–381` · **Původní název:** `test_m0_s_platnou_hlavickou_pokracuje`

**Příprava:** Platný export; `require_personal_export_manifest` ve skriptu je nahrazena lambdou, která volá skutečnou funkci s časem `NOW`; `_read_prior_split` vyhodí `_DalsiKrok`.

**Požadovaný assert contract:** `m0.main()` vyhodí `_DalsiKrok`.

**Meze:** Jen skript M0. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="novy-symbol-ucty-exportu-z-konfigurace"></a>
#### Nový symbol mimo zmrazený inventář: Automatická fixture účtů exportu z konfigurace

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `36–40` · **Původní název:** `_ucty_exportu_z_konfigurace`

**Příprava:** Fixture s `autouse=True` (podle docstringu F0 D z 3. 11. 2026).

**Požadovaný assert contract:** Není test case; před každým případem modulu nastaví proměnnou prostředí `PERSONAL_EXPORT_USER_IDS` na účet 1.

**Meze:** Docstring odkazuje na jiný test chování bez konfigurace (`test_f0_d_konfigurace_misto_majitele_2026_11_03`), který se v tomto balíku nečetl. Vazba: bez CALC karty.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-o147-hlavicka-exportu-2026-09-27"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_o147_hlavicka_exportu_2026_09_27.py` · **Umístění:** `1–389` · **Role:** registrační kořen

Registrační kořen modulu. Importuje z `services.research_export_manifest` konstanty `MANIFEST_FILENAME`, `MANIFEST_VERSION`, výjimku `ResearchExportManifestError` a funkce `export_dir_has_data` a `require_personal_export_manifest`. Definuje pevný čas `NOW` (1. 10. 2026 8:00 UTC), cesty `BACKEND` a `SCRIPTS`, značku `_DELETE` pro smazání pole a automatickou fixture `_ucty_exportu_z_konfigurace` (nový symbol mimo zmrazený inventář, popsaný níže). Tři případy jsou parametrizované.

<a id="symbol-03ef71647be6379c"></a>
#### `_iso`

**ID:** `SYMBOL-03ef71647be6379c` · **Umístění:** `45–46` · **Zmrazený rozsah (historie):** `37–38` · **Role:** pomocná definice

Převede čas na ISO text se `Z` místo `+00:00`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 14); dále helpery [`_export`](#symbol-7aea99473f472bac), [`_subject`](#symbol-3ef8eca49524ed5c), deklarace modulu na ř. 146, 147, 169.

<a id="symbol-7aea99473f472bac"></a>
#### `_export`

**ID:** `SYMBOL-7aea99473f472bac` · **Umístění:** `49–86` · **Zmrazený rozsah (historie):** `41–78` · **Role:** pomocná definice

Vytvoří v `tmp_path` složku `model-b-m0-export` se dvěma syntetickými CSV a platnou hlavičkou (verze, schéma, čas vytvoření 2 h před `NOW`, jeden účet se souhlasem `model_training`, otisky souborů). Pole z `overrides` přepíše, hodnota `_DELETE` pole smaže. Podle výskytu jména ve zdroji ho používá 15 z 19 případů modulu (č. 1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 19); dále helpery [`_export_bez_hlavicky`](#symbol-7bcc8c097b6ad51b).

<a id="symbol-3ef8eca49524ed5c"></a>
#### `_subject`

**ID:** `SYMBOL-3ef8eca49524ed5c` · **Umístění:** `92–105` · **Zmrazený rozsah (historie):** `84–97` · **Role:** pomocná definice

Vrátí seznam s jednou položkou účtu se souhlasem; změny přepíší pole, `_DELETE` pole smaže. Podle výskytu jména ve zdroji ho používá 5 z 19 případů modulu (č. 5, 6, 7, 8, 14).

<a id="symbol-c885e10ae5ef6fa5"></a>
#### `_skripty_s_osobnim_exportem`

**ID:** `SYMBOL-c885e10ae5ef6fa5` · **Umístění:** `269–275` · **Zmrazený rozsah (historie):** `261–267` · **Role:** pomocná definice

Vrátí seřazené skripty v `backend/scripts`, jejichž text obsahuje `model-b-m0-export` nebo `--personal-export-dir`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 16).

<a id="symbol-7bcc8c097b6ad51b"></a>
#### `_export_bez_hlavicky`

**ID:** `SYMBOL-7bcc8c097b6ad51b` · **Umístění:** `304–307` · **Zmrazený rozsah (historie):** `296–299` · **Role:** pomocná definice

Vytvoří platný export a smaže jeho hlavičku. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 17).

<a id="symbol-cd105515e6b1c8f5"></a>
#### `_DalsiKrok`

**ID:** `SYMBOL-cd105515e6b1c8f5` · **Umístění:** `351–352` · **Zmrazený rozsah (historie):** `343–344` · **Role:** pomocná definice

Vlastní výjimka, kterou atrapy vyhodí na místě dalšího kroku skriptu. Podle výskytu jména ve zdroji ho používá 2 z 19 případů modulu (č. 18, 19).

## Modul 3: `test_oauth_state_persistence_2026_08.py`

**Zdroj:** `backend/tests/test_oauth_state_persistence_2026_08.py`

Serverový modul E2 (srpen 2026) hlídá, že OAuth2 `state` pro Ouru přežije restart backendu a že se tím nezeslabí jeho bezpečnostní vlastnosti: odmítnutí neznámého, prošlého a znovu použitého `state`, oddělení podle poskytovatele a uložení jen otisku SHA-256. Volané funkce mají přijaté reference [`create_state`](../backend/oura-provider-auth.md#symbol-f23d92bf28f5977a), [`consume_state`](../backend/oura-provider-auth.md#symbol-52bdf5bfcae990cc), [`hash_state`](../backend/oura-provider-auth.md#symbol-e9344e51224d8e15), [`get_authorize_url`](../backend/oura-provider-auth.md#symbol-69d30dbfa15e0241), [`_create_state`](../backend/oura-router.md#symbol-848deb7a1bc4764b), [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) a [`_create_state_signed`](../backend/oura-router.md#symbol-d3d3600043e1df4f). Modul přepisuje fixture `setup_schema` a `db` vlastní verzí s in-memory SQLite; docstring doporučuje běh s `--noconftest`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-7df62008f3072f2a"></a>
#### 1. `state` přežije restart backendu

**ID:** `SYMBOL-7df62008f3072f2a` · **Funkce:** `79–93` · **Původní název:** `test_state_survives_process_restart`

**Příprava:** Fixture `db` (SQLite). `oura._create_state` pro uživatele 42; restart se simuluje vyprázdněním procesové paměti spotřebovaných podpisů `_spotrebovane_podpisy` v `routers/oura.py` (podle reference [`_pop_state_user_id_signed`](../backend/oura-router.md#symbol-1e816ad8f3b70c56) drží jen již použité podpisy, ne vydané `state`).

**Požadovaný assert contract:** Vydaný `state` nezačíná `s1.` (podepsaná záložní vrstva) a [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) po „restartu“ vrátí 42.

**Meze:** Restart je jen vyprázdnění paměťové struktury v procesu testu, ne nový proces. Docstring mluví o vyprázdnění paměťové mapy v `routers/oura.py`; tomu kód odpovídá, protože vyprazdňuje procesovou paměť spotřebovaných podpisů. Více workerů ani skutečný nový proces test nezkouší. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-4db426a210781578"></a>
#### 2. Vydaný `state` je v autorizační URL

**ID:** `SYMBOL-4db426a210781578` · **Funkce:** `96–101` · **Původní název:** `test_login_url_contains_the_issued_state`

**Příprava:** Fixture `db`; `svc.create_state` pro uživatele 7.

**Požadovaný assert contract:** URL z [`get_authorize_url`](../backend/oura-provider-auth.md#symbol-69d30dbfa15e0241) obsahuje `state=` s vydanou hodnotou.

**Meze:** Jen přítomnost podřetězce, ne tvar celé URL. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-fee531f7913c21c3"></a>
#### 3. Neznámý `state` se odmítne

**ID:** `SYMBOL-fee531f7913c21c3` · **Funkce:** `107–110` · **Původní název:** `test_unknown_state_is_rejected`

**Příprava:** Fixture `db`; existuje jiný platný `state`. Podvržená hodnota má 64 stejných znaků (hodnota se neopisuje).

**Požadovaný assert contract:** `consume_state` vrátí `None`.

**Meze:** Jedna podvržená hodnota. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-47902658241c1cc0"></a>
#### 4. Prázdný nebo krátký `state` se odmítne

**ID:** `SYMBOL-47902658241c1cc0` · **Funkce:** `114–116` · **Původní název:** `test_empty_or_trivial_state_is_rejected`

**Příprava:** Parametrizace čtyř hodnot: prázdná, tři mezery, krátké slovo a 31 stejných znaků (hodnoty se neopisují).

**Požadovaný assert contract:** `consume_state` vrátí `None`.

**Meze:** Docstring říká „bez sáhnutí do DB“; test to neověřuje, kontroluje jen návratovou hodnotu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5e2e8432b4618607"></a>
#### 5. Prošlý `state` se odmítne a řádek zmizí

**ID:** `SYMBOL-5e2e8432b4618607` · **Funkce:** `119–128` · **Původní název:** `test_expired_state_is_rejected_and_removed`

**Příprava:** Fixture `db`; `state` s TTL 10 min, pak se v DB posune `expires_at` do minulosti.

**Požadovaný assert contract:** První `consume_state` vrátí `None`, tabulka má 0 řádků a druhý pokus vrátí `None`.

**Meze:** Jedno posunutí času. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-7d926022d05b473d"></a>
#### 6. `state` jde použít jen jednou

**ID:** `SYMBOL-7d926022d05b473d` · **Funkce:** `131–135` · **Původní název:** `test_state_is_single_use`

**Příprava:** Fixture `db`; `state` pro uživatele 9.

**Požadovaný assert contract:** První `consume_state` vrátí 9, druhý `None`.

**Meze:** Jen dvě volání po sobě. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2f135a70c7f19940"></a>
#### 7. `state` platí jen pro svého poskytovatele

**ID:** `SYMBOL-2f135a70c7f19940` · **Funkce:** `138–142` · **Původní název:** `test_state_is_namespaced_by_provider`

**Příprava:** Fixture `db`; `state` pro Ouru.

**Požadovaný assert contract:** `consume_state` s poskytovatelem `dexcom` vrátí `None` a následně s Ourou vrátí 3.

**Meze:** Neověřuje, zda pokus s jiným poskytovatelem `state` nespotřebuje; druhé volání ukazuje, že ne. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a574e81e7482e35a"></a>
#### 8. Sloupec `state_hash` nese otisk, ne samotný `state`

**ID:** `SYMBOL-a574e81e7482e35a` · **Funkce:** `145–151` · **Původní název:** `test_plaintext_state_is_never_stored`

**Příprava:** Fixture `db`; `state` pro uživatele 11.

**Požadovaný assert contract:** Uložená hodnota se liší od `state`, rovná se [`hash_state`](../backend/oura-provider-auth.md#symbol-e9344e51224d8e15) a má 64 znaků.

**Meze:** Kontroluje jen sloupec `state_hash` jednoho řádku; jiné sloupce a logy neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2425a37620fa5f39"></a>
#### 9. Dva `state` se liší a jsou dost dlouhé

**ID:** `SYMBOL-2425a37620fa5f39` · **Funkce:** `154–159` · **Původní název:** `test_states_are_unpredictable`

**Příprava:** Fixture `db`; dvě volání `create_state`.

**Požadovaný assert contract:** Hodnoty se liší a každá má aspoň 40 znaků.

**Meze:** Dvě hodnoty nedokládají nepředvídatelnost ani kvalitu náhody; test ověřuje jen nerovnost a délku. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-18a503242a05026b"></a>
#### 10. Prošlé řádky se smažou při dalším přihlášení

**ID:** `SYMBOL-18a503242a05026b` · **Funkce:** `162–170` · **Původní název:** `test_expired_rows_are_purged_on_new_login`

**Příprava:** Fixture `db`; první `state` se posune do minulosti, pak se vydá druhý.

**Požadovaný assert contract:** Tabulka má právě 1 řádek.

**Meze:** Neověřuje, který řádek zůstal. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a5fd5b4aad9ac53d"></a>
#### 11. Bez DB se použije podepsaný záložní `state`

**ID:** `SYMBOL-a5fd5b4aad9ac53d` · **Funkce:** `192–210` · **Zmrazený rozsah (historie):** `192–209` · **Původní název:** `test_falls_back_to_memory_when_db_is_unavailable`

**Příprava:** Atrapa `_BrokenDb`, jejíž dotazy a commit selžou; vyprázdněná procesová paměť spotřebovaných podpisů `_spotrebovane_podpisy`.

**Požadovaný assert contract:** `_create_state` vrátí `state` začínající `s1.`; první [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) vrátí 77, druhý `None` a podvržená hodnota (64 stejných znaků, neopisuje se) `None`.

**Meze:** Název říká „memory“, docstring i kód popisují podepsaný `state` (od 28. 10. 2026). Jednorázovost se ověřuje jen dvěma voláními v jednom běhu bez vyprázdnění `_spotrebovane_podpisy` mezi nimi. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-584cf64fc11cfe9e"></a>
#### 12. Záložní `state` po 10 min vyprší

**ID:** `SYMBOL-584cf64fc11cfe9e` · **Funkce:** `213–223` · **Zmrazený rozsah (historie):** `212–223` · **Původní název:** `test_memory_fallback_still_expires`

**Příprava:** Podepsaný `state` vytvořený [`_create_state_signed`](../backend/oura-router.md#symbol-d3d3600043e1df4f) s časem o 11 min dříve.

**Požadovaný assert contract:** `_pop_state_user_id` s atrapou `_BrokenDb` vrátí `None`.

**Meze:** Docstring mluví o „záložní paměťové větvi“, kód testuje podepsaný `state` (komentář v kódu „Podepsaný `state`“). Platí kód. Hodnota TTL 10 min se ověřuje jen nepřímo jedním časem 11 min. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-oauth-state-persistence-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_oauth_state_persistence_2026_08.py` · **Umístění:** `1–223` · **Role:** registrační kořen

Registrační kořen modulu. Importuje model `OAuthState`, `Base` a službu `oauth_state_service` jako `svc`, definuje `PROVIDER = "oura"` a přepisuje fixture `setup_schema` a `db`. Všech dvanáct případů je asynchronních bez dekorátoru `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Jeden případ je parametrizovaný.

<a id="symbol-6c3a010e2c2847ba"></a>
#### `setup_schema`

**ID:** `SYMBOL-6c3a010e2c2847ba` · **Umístění:** `48–50` · **Role:** pomocná definice

Fixture s rozsahem `session`: prázdné přepsání stejnojmenné fixture, podle docstringu proto, že modul nepotřebuje PostgreSQL. Žádný případ ji nežádá argumentem; přepisuje fixture stejného jména z `conftest.py`, který se nečetl.

<a id="symbol-dc2bbf7464ffd95f"></a>
#### `db`

**ID:** `SYMBOL-dc2bbf7464ffd95f` · **Umístění:** `54–69` · **Role:** pomocná definice

Asynchronní fixture: in-memory SQLite engine, vytvoří jen tabulku `oauth_states` a vrátí session; na konci session zavře a engine uvolní. Přepisuje fixture `db` z `conftest.py`. Podle argumentů ve zdroji ho jako fixture žádá 10 z 12 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10); dále helpery [`_row_count`](#symbol-e2bc22eb8ed3df9c).

<a id="symbol-e2bc22eb8ed3df9c"></a>
#### `_row_count`

**ID:** `SYMBOL-e2bc22eb8ed3df9c` · **Umístění:** `72–73` · **Role:** pomocná definice

Asynchronně vrátí počet řádků `OAuthState`. Podle výskytu jména ve zdroji ho používá 2 z 12 případů modulu (č. 5, 10).

<a id="symbol-7bc8abf848c0e81c"></a>
#### `_BrokenDb`

**ID:** `SYMBOL-7bc8abf848c0e81c` · **Umístění:** `176–189` · **Role:** pomocná definice

Atrapa session, které každý dotaz a commit selže; `rollback` a `add` nic nedělají. Podle výskytu jména ve zdroji ho používá 2 z 12 případů modulu (č. 11, 12).

<a id="symbol-19319f56d14775e1"></a>
#### `_BrokenDb.execute`

**ID:** `SYMBOL-19319f56d14775e1` · **Umístění:** `179–180` · **Role:** pomocná definice · **Vlastník:** [`_BrokenDb`](#symbol-7bc8abf848c0e81c)

Vyhodí `RuntimeError` o chybějící tabulce.

<a id="symbol-ce6443d446ed3cdc"></a>
#### `_BrokenDb.commit`

**ID:** `SYMBOL-ce6443d446ed3cdc` · **Umístění:** `182–183` · **Role:** pomocná definice · **Vlastník:** [`_BrokenDb`](#symbol-7bc8abf848c0e81c)

Vyhodí `RuntimeError`.

<a id="symbol-89751252cd80760a"></a>
#### `_BrokenDb.rollback`

**ID:** `SYMBOL-89751252cd80760a` · **Umístění:** `185–186` · **Role:** pomocná definice · **Vlastník:** [`_BrokenDb`](#symbol-7bc8abf848c0e81c)

Vrátí `None`.

<a id="symbol-d8841763c1c80c07"></a>
#### `_BrokenDb.add`

**ID:** `SYMBOL-d8841763c1c80c07` · **Umístění:** `188–189` · **Role:** pomocná definice · **Vlastník:** [`_BrokenDb`](#symbol-7bc8abf848c0e81c)

Vrátí `None`.

## Modul 4: `test_opr1_report_2026_10_02.py`

**Zdroj:** `backend/tests/test_opr1_report_2026_10_02.py`

Serverový modul OPR-1 (2. 10. 2026) hlídá dva body oprav reportu před nasazením: výpadek dat v epizodách hypo je odstup nad 16 min (bod 3) a věta u TIR v tabulce CGM odpovídá zdroji L4-01 (bod 8). Volané funkce: [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Modul přepisuje fixture `setup_schema` prázdnou verzí; podle docstringu nepotřebuje DB.

### Dohledatelné test cases

<a id="symbol-cda1ce07885b56a9"></a>
#### 1. Historie Libre po 16 min je jedna epizoda

**ID:** `SYMBOL-cda1ce07885b56a9` · **Funkce:** `42–50` · **Původní název:** `test_libre_historie_po_16_min_je_jedna_epizoda_2026_10_02`

**Příprava:** Pět čtení 3,5 po 16 min a pět čtení 5,0. Volá [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276).

**Požadovaný assert contract:** Vznikne 1 epizoda s `trvani_min` 75,0 a pozorovaným koncem.

**Meze:** Docstring vysvětluje 75 min tím, že každé čtení zastupuje 2 × 7,5 min; test ověřuje jen číslo. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-60dcc237849ba701"></a>
#### 2. Odstupy 15 min ± 30 s jsou jedna epizoda

**ID:** `SYMBOL-60dcc237849ba701` · **Funkce:** `53–60` · **Původní název:** `test_libre_historie_15_min_plus_minus_30_s_je_jedna_epizoda_2026_10_02`

**Příprava:** Pět nízkých čtení se střídavými odstupy 15,5 a 14,5 min, pak pět čtení 5,0.

**Požadovaný assert contract:** Vznikne 1 epizoda s pozorovaným koncem.

**Meze:** Délku epizody neověřuje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-78652f2499531999"></a>
#### 3. Odstup 16 min 1 s epizodu rozdělí

**ID:** `SYMBOL-78652f2499531999` · **Funkce:** `63–74` · **Původní název:** `test_odstup_16_min_1_s_dal_deli_2026_10_02`

**Příprava:** Šest čtení 6,0, čtyři 3,6, mezera 16 min 1 s, čtyři 3,6 a pět 5,5.

**Požadovaný assert contract:** Vzniknou 2 epizody; první nemá pozorovaný konec, druhá ano.

**Meze:** Hranice jen nad 16 min; odstup přesně 16 min tu není. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-c9c5ffe4f6af5fca"></a>
#### 4. Konstanty výpadku a minimálního trvání

**ID:** `SYMBOL-c9c5ffe4f6af5fca` · **Funkce:** `77–79` · **Původní název:** `test_konstanty_opr1_bod3_2026_10_02`

**Příprava:** Modul `cgm_epizody`.

**Požadovaný assert contract:** `VYPADEK_MIN` je 16,0 a `MIN_TRVANI_MIN` 15,0.

**Meze:** Jen hodnoty konstant. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-a113c5dba8f52cb9"></a>
#### 5. Věta u TIR v katalogu textů

**ID:** `SYMBOL-a113c5dba8f52cb9` · **Funkce:** `89–93` · **Původní název:** `test_veta_tir_v_katalogu_cs_en_2026_10_02`

**Příprava:** Klíč `_KLIC` v `cs.REPORT_TEXTS` a `en.REPORT_TEXTS`.

**Požadovaný assert contract:** Český text obsahuje „+10 % TIR ≈ −0,5 % HbA1c“ a ne „pokles GMI“; anglický „+10% TIR ≈ −0.5% HbA1c“ a ne „decrease in GMI“.

**Meze:** Jen jeden klíč katalogu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-53da913567b109cf"></a>
#### 6. Věta u TIR ve vykresleném reportu

**ID:** `SYMBOL-53da913567b109cf` · **Funkce:** `116–125` · **Původní název:** `test_veta_tir_v_reportu_cs_en_2026_10_02`

**Příprava:** Render `_report` v češtině a angličtině.

**Požadovaný assert contract:** Český HTML obsahuje „+10 % TIR ≈ −0,5 % HbA1c“ a ne starou větu o 5 % ani „pokles GMI“; anglický obsahuje „+10% TIR ≈ −0.5% HbA1c“ a ne „decrease in GMI“ ani „pokles GMI“.

**Meze:** Komentář v testu vysvětluje, proč dlaždice TIR s jinou větou o 5 % se nehlídá. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-opr1-report-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_opr1_report_2026_10_02.py` · **Umístění:** `1–125` · **Role:** registrační kořen

Registrační kořen modulu. Importuje katalogy textů `locales.cs` a `locales.en` a `services.cgm_epizody`, přepisuje fixture `setup_schema` a definuje počátek `T0` (1. 9. 2026 0:00 UTC) a klíč textu `_KLIC`. Případy jsou synchronní.

<a id="symbol-f10135faa3d7b5ce"></a>
#### `setup_schema`

**ID:** `SYMBOL-f10135faa3d7b5ce` · **Umístění:** `26–28` · **Role:** pomocná definice

Fixture s rozsahem `session`: prázdné přepsání stejnojmenné fixture z `conftest.py` (nečteno); podle docstringu modul nepotřebuje DB. Žádný případ ji nežádá argumentem.

<a id="symbol-9e09a6e5f51eb1c6"></a>
#### `_r`

**ID:** `SYMBOL-9e09a6e5f51eb1c6` · **Umístění:** `34–35` · **Role:** pomocná definice

Vytvoří čtení jako `SimpleNamespace` s časem `T0` + zadané minuty a hodnotou. Podle výskytu jména ve zdroji ho používá 3 z 6 případů modulu (č. 1, 2, 3).

<a id="symbol-c18174016eda09d5"></a>
#### `_report`

**ID:** `SYMBOL-c18174016eda09d5` · **Umístění:** `96–113` · **Role:** pomocná definice

Sestaví data reportu (TIR 75 %, standardní cíl, mezinárodní TIR 75 %) a vykreslí je přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v zadaném jazyce. Podle výskytu jména ve zdroji ho používá 1 z 6 případů modulu (č. 6).

## Modul 5: `test_report_b18_2026_10_02.py`

**Zdroj:** `backend/tests/test_report_b18_2026_10_02.py`

Serverový modul B18 (2. 10. 2026) hlídá řádky TIR, TAR a TBR v reportu dvěma měřítky (vlastní cíl a mezinárodní pásmo), hranice hodnocení podle konsenzu a noční pruh se součtem 100 %. Volané funkce: [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6), [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e), [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Pomocná funkce `_czech_hits` z `tests/test_report_en_p3b_2026_09_28.py` se v tomto balíku nečetla; co přesně považuje za český text, se zde nedokládá. Modul nežádá fixture z `conftest.py`; asynchronní endpoint spouští přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-c59b461a4ab63c66"></a>
#### 1. Pásma vracejí nad cílem i nad 10,0 s rozpadem

**ID:** `SYMBOL-c59b461a4ab63c66` · **Funkce:** `80–92` · **Původní název:** `test_b18_1_glucose_stats_vraci_tar_std_a_rozpad_2026_10_02`

**Příprava:** Sto hodnot z `_hodnoty_b18_1`, pásmo 3,8–7,8 a znovu 3,9–10,0; prázdný vstup. Volá [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6).

**Požadovaný assert contract:** U 3,8–7,8: `tar1` 30, `tar_std` 10, `tar_std_l1` 8, `tar2` 2 a `tar_std` = `tar_std_l1` + `tar2`. U standardního pásma `tar_std` = `tar1`. Prázdný vstup má `tar_std` 0,0.

**Meze:** Porovnání s tolerancí `pytest.approx`. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-af33bf746a4489de"></a>
#### 2. Hranice 10,0 a 13,9

**ID:** `SYMBOL-af33bf746a4489de` · **Funkce:** `95–99` · **Původní název:** `test_b18_1_hranice_10_0_a_13_9_2026_10_02`

**Příprava:** Hodnoty 10,0, 10,05, 13,9 a 13,95 v pásmu 3,9–10,0.

**Požadovaný assert contract:** `tar_std` 75, `tar_std_l1` 50 a `tar2` 25.

**Meze:** Komentář upřesňuje, že 10,0 není „nad 10,0“; kód to dokládá součtem. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-b5b74e3001122b81"></a>
#### 3. Vlastní pásmo: tabulka ukazuje dvě měřítka

**ID:** `SYMBOL-b5b74e3001122b81` · **Funkce:** `102–114` · **Původní název:** `test_b18_1_vlastni_pasmo_dve_meritka_v_tabulce_2026_10_02`

**Příprava:** Data s cílem 3,8–7,8; výřez tabulky `_cgm_tabulka`. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** Tabulka nemá řádky `TAR1 (10-13.9)` a `TAR2 (&gt;13.9)` ani „Nad tvym cílem“. Má řádek `Nad vaším cílem (&gt;7,8)` 30,0 % bez normy, nezvýrazněný „Nad 10,0 (mezinárodně)“ 10,0 % s cílem pod 25 %, „z toho 10,1–13,9“ 8,0 % a „z toho nad 13,9“ 2,0 % s cílem pod 5 %. Řádek vlastního cíle není zvýrazněný.

**Meze:** Docstring modulu (ř. 6–7) uvádí znění „Nad tvým cílem“; kód požaduje vykání „Nad vaším cílem“ a tykání zakazuje. Platí kód. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-8be3d02701af677b"></a>
#### 4. Standardní pásmo: jedna sada řádků

**ID:** `SYMBOL-8be3d02701af677b` · **Funkce:** `117–121` · **Původní název:** `test_b18_1_standardni_pasmo_jedna_sada_radku_2026_10_02`

**Příprava:** Cíl 3,9–10,0, `tar1` 10.

**Požadovaný assert contract:** Tabulka nemá řádek „nad cílem“ v obou zněních, „Nad 10,0 (mezinárodně)“ je jednou a jsou tam oba řádky „z toho“.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-3bbca3ef36cbeaae"></a>
#### 5. Chybějící nad 10,0 u vlastního pásma je pomlčka

**ID:** `SYMBOL-3bbca3ef36cbeaae` · **Funkce:** `124–131` · **Původní název:** `test_b18_1_chybejici_tar_std_u_vlastniho_pasma_je_pomlcka_ne_nula_2026_10_02`

**Příprava:** Cíl 3,8–7,8 bez `tar_std_percent`; podruhé standardní cíl s `tar1` 12 bez `tar_std_percent`.

**Požadovaný assert contract:** U vlastního pásma má řádek „Nad 10,0“ pomlčku. U standardního pásma má 12,0 % a „z toho 10,1–13,9“ 10,0 %.

**Meze:** Komentář odvozuje 10,0 jako 12,0 − 2,0; kód ověřuje jen výsledný řádek. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f7f854d4e57dc8f9"></a>
#### 6. Zvýraznění od 25 % nad 10,0 a od 5 % nad 13,9

**ID:** `SYMBOL-f7f854d4e57dc8f9` · **Funkce:** `134–138` · **Původní název:** `test_b18_1_zvyrazneni_od_25_a_od_5_procent_2026_10_02`

**Příprava:** Standardní cíl, nad 10,0 30 %, z toho nad 13,9 6 %.

**Požadovaný assert contract:** Řádek „Nad 10,0“ i řádek „z toho nad 13,9“ mají třídu `hl`.

**Meze:** Jen hodnoty nad prahem; přesná hranice 25 % a 5 % se tu nezkouší. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-a03c6480201e5c47"></a>
#### 7. Semafor bloku se hodnotí proti 10,0

**ID:** `SYMBOL-a03c6480201e5c47` · **Funkce:** `148–156` · **Původní název:** `test_b18_1_semafor_bloku_proti_10_0_ne_proti_horni_mezi_2026_10_02`

**Příprava:** Dvacet čtení 9,0 a pak 11,0 v bloku Ráno (8:00 Praha); horní mez cíle 7,8. Volá [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e).

**Požadovaný assert contract:** U 9,0: `tar1_pct` 100, `tar_std_pct` 0 a riziko `low`. U 11,0: `tar_std_pct` 100 a riziko `high`.

**Meze:** Jen blok „Ráno“ a dvě hodnoty. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-c9c0327f4b7a929e"></a>
#### 8. Karta bloků neukazuje starý popisek nad 7,8

**ID:** `SYMBOL-c9c0327f4b7a929e` · **Funkce:** `159–163` · **Původní název:** `test_b18_1_karta_bloku_ukazuje_nad_10_0_2026_10_02`

**Příprava:** Bloky z předchozího výpočtu (9,0, horní mez 7,8) vložené do dat reportu s cílem 3,8–7,8.

**Požadovaný assert contract:** HTML neobsahuje `TAR1 (&gt;7.8 mmol/L)` ani „TAR1 = čas nad 7.8 mmol/L“.

**Meze:** Název slibuje, že karta ukazuje „nad 10,0“; test ověřuje jen nepřítomnost starých popisků, nový text nehledá. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-62a6c6fcdbdfd8a2"></a>
#### 9. Pod 3,9 celkem a rozpad

**ID:** `SYMBOL-62a6c6fcdbdfd8a2` · **Funkce:** `170–180` · **Původní název:** `test_b18_2_pod_3_9_celkem_a_rozpad_2026_10_02`

**Příprava:** Standardní cíl, pod 3,9 3,5 %, pod 3,0 1,5 %.

**Požadovaný assert contract:** Tabulka nemá řádky `TBR1`/`TBR2` ani „Cíl: 0%“. Má nezvýrazněný řádek `Pod 3,9 celkem (vč. &lt;3,0)` 3,5 %, „z toho 3,0–3,8“ 2,0 % bez cíle a zvýrazněný „z toho pod 3,0“ 1,5 %.

**Meze:** Rozpad 2,0 % vzniká rozdílem vstupů; České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-81b74eabc77c2e01"></a>
#### 10. Senior: pod 3,9 se zvýrazní od 1 %

**ID:** `SYMBOL-81b74eabc77c2e01` · **Funkce:** `183–186` · **Původní název:** `test_b18_2_senior_cil_pod_1_procento_2026_10_02`

**Příprava:** Standardní cíl, pod 3,9 1,5 %, skupina `senior`.

**Požadovaný assert contract:** Řádek „Pod 3,9 celkem“ má třídu `hl`.

**Meze:** Jedna hodnota nad prahem. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-289f6b48af293344"></a>
#### 11. Dvě měření pod 3,0 nejsou zvýšené riziko

**ID:** `SYMBOL-289f6b48af293344` · **Funkce:** `193–201` · **Původní název:** `test_b18_3_dve_mereni_pod_3_0_nejsou_zvysene_riziko_2026_10_02`

**Příprava:** TIR 90 %, pod 3,9 i pod 3,0 0,05 %, nad 13,9 0,3 %.

**Požadovaný assert contract:** V HTML není „Zvýšené hypoglykemické riziko“; řádky „z toho nad 13,9“ 0,3 % a „z toho pod 3,0“ 0,1 % nejsou zvýrazněné.

**Meze:** Docstring modulu mluví o 2 měřeních ze 4 032; test zadává jen procenta. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-394bf1984f376840"></a>
#### 12. Nadpis hypo rizika podle konsenzu

**ID:** `SYMBOL-394bf1984f376840` · **Funkce:** `211–216` · **Původní název:** `test_b18_3_nadpis_hypo_rizika_podle_konsenzu_2026_10_02`

**Příprava:** Parametrizace pěti kombinací pod 3,9, pod 3,0 a věkové skupiny s očekávaným výsledkem.

**Požadovaný assert contract:** Přítomnost „Zvýšené hypoglykemické riziko“ odpovídá očekávání (pod 3,0 ≥ 1 %, pod 3,9 ≥ 4 %, u seniora pod 3,9 ≥ 1 %) a nikde není „hypo zátěž nad cílem“.

**Meze:** Pět bodů, ne úplná hranice. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-6026316d29f576d7"></a>
#### 13. Noční věta až od 1 % pod 3,0

**ID:** `SYMBOL-6026316d29f576d7` · **Funkce:** `228–235` · **Původní název:** `test_b18_3_nocni_veta_jen_od_1_procenta_pod_3_0_2026_10_02`

**Příprava:** Noc s pod 3,0 0,5 % a podruhé 1,2 % (`_noc`).

**Požadovaný assert contract:** U 0,5 % chybí stará věta i „Noční hodnoty pod 3,0“; u 1,2 % je věta „Noční hodnoty pod 3,0: 1,2 % — probrat s lékařem.“.

**Meze:** Dva body. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-750127ffc9f73c84"></a>
#### 14. Noční pruh je rozklad na 100 %

**ID:** `SYMBOL-750127ffc9f73c84` · **Funkce:** `250–264` · **Původní název:** `test_b18_4_nocni_pruh_je_rozklad_na_100_procent_2026_10_02`

**Příprava:** Noc TIR 83 %, pod 3,9 4 %, nad cílem 16 %, pod cílem 1 %; cíl 3,8–7,8. Výřez `_nocni_karta`.

**Požadovaný assert contract:** Šířky barevných úseků jsou `[83, 16]` nebo `[1, 83, 16]`, součet ≤ 100 a úsek šířky 4 tam není. Karta má samostatný údaj „pod 3,9 (mezinárodně):“ s 4,0 % a nemá „z toho pod 3,9:“ ani „TBR1:“.

**Meze:** Test připouští dvě varianty pruhu; součet přesně 100 nevyžaduje. Vazba: [CALC-REPORT-CGM-TIME-BLOCK](../../technika/report-cgm-casove-bloky.md).

<a id="symbol-af8ed03bf348ee20"></a>
#### 15. Bez pole pod cílem se pruh doplní do 100

**ID:** `SYMBOL-af8ed03bf348ee20` · **Funkce:** `267–273` · **Původní název:** `test_b18_4_bez_pole_below_target_doplnek_do_100_2026_10_02`

**Příprava:** Noc bez `below_target_percent`, TIR 83 %, nad cílem 15 %.

**Požadovaný assert contract:** Úsek pod cílem má šířku 2 a karta má `Pod cílem (&lt;3,8) 2,0%`.

**Meze:** Jeden výpočet doplňku. Vazba: [CALC-REPORT-CGM-TIME-BLOCK](../../technika/report-cgm-casove-bloky.md).

<a id="symbol-55b0409921f939cb"></a>
#### 16. `/statistics/cgm-stats` vrací podíl pod cílem

**ID:** `SYMBOL-55b0409921f939cb` · **Funkce:** `276–298` · **Původní název:** `test_b18_4_cgm_stats_vraci_below_target_2026_10_02`

**Příprava:** Řada 100 čtení po 5 min s hodnotami 3,7 a 3,8 uprostřed; `_resolve_user_targets` a `_cgm_radky_pro_statistiky` nahrazené vnořenými `_targets` (3,8–7,8) a `_radky`. Volá [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) přes `asyncio.run`.

**Požadovaný assert contract:** `below_target_percent` ≈ 1,0 a `tbr1_percent` ≈ 4,0 (± 0,15) a součet pod cílem, TIR a nad cílem ≈ 100 (± 0,15).

**Meze:** Komentář vysvětluje toleranci váhami krajních čtení; DB se nepoužívá. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-18d215ca0667040a"></a>
#### 17. Anglický render vlastního pásma bez češtiny

**ID:** `SYMBOL-18d215ca0667040a` · **Funkce:** `305–314` · **Původní název:** `test_b18_en_render_vlastni_pasmo_bez_cestiny_2026_10_02`

**Příprava:** Cíl 3,8–7,8, pod 3,9 3,5 %, pod 3,0 1,5 %, noc 1,2 % pod 3,0; render `en`.

**Požadovaný assert contract:** `_czech_hits` je prázdný; HTML má `Above your target (&gt;7.8)`, „Above 10.0 (international)“, `Below 3.9 total (incl. &lt;3.0)`, noční větu a „below 3.9 (international):“, ne „of which below 3.9:“.

**Meze:** Co `_czech_hits` hledá, se nečetlo (viz úvod modulu). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-b18-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_b18_2026_10_02.py` · **Umístění:** `1–314` · **Role:** registrační kořen

Registrační kořen modulu. Importuje `routers.export_report`, `routers.statistics`, `routers.report_html`, `services.glucose_stats`, `_czech_hits` a `PRAGUE_TZ`. Případy jsou synchronní, jeden je parametrizovaný (pět řádků).

<a id="symbol-8aac6dda14dc50d0"></a>
#### `_hodnoty_b18_1`

**ID:** `SYMBOL-8aac6dda14dc50d0` · **Umístění:** `34–36` · **Role:** pomocná definice

Vrátí 100 hodnot: 70× 6,0, 20× 9,0, 8× 12,0 a 2× 15,0. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 1).

<a id="symbol-b2f789e8f85bb9c9"></a>
#### `_data`

**ID:** `SYMBOL-b2f789e8f85bb9c9` · **Umístění:** `39–63` · **Role:** pomocná definice

Sestaví `ReportDataResponse` pro 14 dní s cílem `lo`–`hi`, pásmy TIR/TBR/TAR, mezinárodními nad 10,0 a 10,1–13,9, volitelnou věkovou skupinou a mezinárodním TIR 80; podíl pod cílem je `tbr1`, pokud není zadán. Podle výskytu jména ve zdroji ho používá 13 z 17 případů modulu (č. 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 14, 15, 17).

<a id="symbol-2fbf9e44c8a3e92a"></a>
#### `_render`

**ID:** `SYMBOL-2fbf9e44c8a3e92a` · **Umístění:** `66–68` · **Role:** pomocná definice

Vykreslí report přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v zadaném jazyce. Podle výskytu jména ve zdroji ho používá 13 z 17 případů modulu (č. 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 14, 15, 17).

<a id="symbol-4d92e90fec4900c3"></a>
#### `_cgm_tabulka`

**ID:** `SYMBOL-4d92e90fec4900c3` · **Umístění:** `71–73` · **Role:** pomocná definice

Vyřízne HTML od nadpisu „CGM Statistiky“ po konec tabulky. Podle výskytu jména ve zdroji ho používá 7 z 17 případů modulu (č. 3, 4, 5, 6, 9, 10, 11).

<a id="symbol-e679c919a0d22271"></a>
#### `_blok_rows`

**ID:** `SYMBOL-e679c919a0d22271` · **Umístění:** `141–145` · **Role:** pomocná definice

Vrátí `n` čtení po 5 min od zadané hodiny 15. 9. 2026 pražského času se zadanou hodnotou. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 7, 8).

<a id="symbol-c82b1cc6c517d8c3"></a>
#### `_noc`

**ID:** `SYMBOL-c82b1cc6c517d8c3` · **Umístění:** `219–225` · **Role:** pomocná definice

Vrátí `night_stats` a `day_stats` se zadaným podílem pod 3,0 v noci a pevnými ostatními hodnotami. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 13, 17).

<a id="symbol-d6e8883f61807c8c"></a>
#### `_nocni_karta`

**ID:** `SYMBOL-d6e8883f61807c8c` · **Umístění:** `242–247` · **Role:** pomocná definice

Vyřízne HTML od nadpisu noční karty (00:00–05:59) po nadpis denní karty. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 14, 15).

## Modul 6: `test_report_b19_2026_10_02.py`

**Zdroj:** `backend/tests/test_report_b19_2026_10_02.py`

Serverový modul B19 (2. 10. 2026) hlídá, že report a Statistiky neukazují nedoložená hodnocení u GMI, CV, TITR a průměru, rizikové indexy jsou bez kategorií, cíl od 65 let je vysvětlený a citace jsou číslované s oddílem „Zdroje“. Volané funkce: [`gmi_stav`](../backend/glykemicka-knihovna.md#symbol-e06c9ca933addd26), [`gmi_zaokrouhlene`](../backend/glykemicka-knihovna.md#symbol-c5c49856a0cf2923), [`dny_s_daty_okna`](../backend/glykemicka-knihovna.md#symbol-19e70c7b5ccbf621), [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f), [`ocisluj`](../backend/citace-reportu.md#symbol-0650069925d7977e) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Čtyři případy čtou jako text zdroj `routers/statistics.py`, `routers/report_html.py` nebo `services/report_zdroje.py` a jeden soubor `docs/audit-medicinsky-2026-10/ZDROJE.md`; tyto soubory se v tomto balíku nečetly. Pomocná funkce `_czech_hits` z `tests/test_report_en_p3b_2026_09_28.py` se v tomto balíku nečetla; co přesně považuje za český text, se zde nedokládá. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-97cf18bd4b6db5eb"></a>
#### 1. GMI bez hodnocení a barvy

**ID:** `SYMBOL-97cf18bd4b6db5eb` · **Funkce:** `92–110` · **Původní název:** `test_b19_1_gmi_bez_hodnoceni_a_barvy_2026_10_02`

**Příprava:** Data se 14 dny, GMI 6,8 % a 51 mmol/mol; výřezy `_exec_karta`, `_klicova_karta` a `_cgm_tabulka`. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** Karta GMI v Executive Summary nemá „Nad cílem“, „Splňuje“ ani „Cíl“, žádnou ze tří barev hodnocení a má „6,8%“. Klíčová karta nemá `Cíl: < 7.0%` ani „Výborně“ a má větu s vykáním, že jde o odhad HbA1c k porovnání s cílem od lékaře; tykání „porovnej s“ v HTML není. Tabulka má řádek GMI „6,8% / 51 mmol/mol“ bez cíle a v HTML nejsou staré stupně ani „— výborná kompenzace“.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-bfe012125c6629a1"></a>
#### 2. GMI z 10–13 dní je orientační

**ID:** `SYMBOL-bfe012125c6629a1` · **Funkce:** `113–117` · **Původní název:** `test_b19_1_gmi_10_az_13_dni_orientacni_2026_10_02`

**Příprava:** Data s 12 dny s daty.

**Požadovaný assert contract:** Karta GMI má „orientační (méně než 14 dní)“ a tabulka větu o méně než 14 dnech s ≥ 70 % dat a hodnotu „6,8% / 51 mmol/mol“.

**Meze:** Jen 12 dní. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-7a781d9bc86d3f46"></a>
#### 3. GMI pod 10 dní je pomlčka s vysvětlením

**ID:** `SYMBOL-7a781d9bc86d3f46` · **Funkce:** `120–129` · **Původní název:** `test_b19_1_gmi_pod_10_dni_pomlcka_s_vysvetlenim_2026_10_02`

**Příprava:** Data s 5 dny s daty.

**Požadovaný assert contract:** Karta GMI nemá „6.8%“, má pomlčku a „nedostatek dat (méně než 10 dní)“. Tabulka má řádek GMI s pomlčkou a větu, že GMI se nepočítá z 5 dní (potřeba aspoň 10, plný odhad od 14).

**Meze:** Negace hledá „6.8%“ s tečkou, kladné aserce ostatních případů čárku „6,8%“; negace tedy nehlídá zápis s čárkou. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-a41368e0ea15b272"></a>
#### 4. Hranice stavu GMI podle dní

**ID:** `SYMBOL-a41368e0ea15b272` · **Funkce:** `132–139` · **Původní název:** `test_b19_1_gmi_stav_hranice_2026_10_02`

**Příprava:** Volání [`gmi_stav`](../backend/glykemicka-knihovna.md#symbol-e06c9ca933addd26) pro `None`, 14, 30, 13, 10, 9 a 0.

**Požadovaný assert contract:** `None`, 14 a 30 dají `ok`, 13 a 10 `orientacni`, 9 a 0 `malo_dat`.

**Meze:** Sedm bodů. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-e741189f2d689926"></a>
#### 5. mmol/mol se počítá ze zaokrouhleného GMI

**ID:** `SYMBOL-e741189f2d689926` · **Funkce:** `142–150` · **Původní název:** `test_b19_1_mmolmol_ze_zaokrouhleneho_gmi_2026_10_02`

**Příprava:** Průměr odvozený tak, aby GMI bylo 6,86 %. Volá `gs.gmi_percent`, `gs.gmi_percent_to_mmolmol` a [`gmi_zaokrouhlene`](../backend/glykemicka-knihovna.md#symbol-c5c49856a0cf2923).

**Požadovaný assert contract:** GMI z průměru je 6,86 (± 0,005) a nezaokrouhlený převod dá 51; `gmi_zaokrouhlene` vrátí 6,9 % a 52,0 mmol/mol, totéž co převod z 6,9.

**Meze:** Jeden bod. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-891a54e228f3560b"></a>
#### 6. `/cgm-stats` bere GMI ze zaokrouhlené funkce

**ID:** `SYMBOL-891a54e228f3560b` · **Funkce:** `153–162` · **Původní název:** `test_b19_1_cgm_stats_pocita_mmol_ze_zaokrouhleneho_2026_10_02`

**Příprava:** Text zdroje `routers/statistics.py` a model `CGMStatsResponse`.

**Požadovaný assert contract:** Zdroj obsahuje `gs.gmi_zaokrouhlene(avg)` a ne starý převod; model má nepovinná pole `titr_percent`, `days_with_data` a `gmi_stav`.

**Meze:** Strážní kontrola textu zdroje, ne výpočet endpointu. Zdroj routeru se v tomto balíku nečetl. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-9f281109b09bbb2f"></a>
#### 7. Počet dní s daty v okně

**ID:** `SYMBOL-9f281109b09bbb2f` · **Funkce:** `170–182` · **Původní název:** `test_b19_1_dny_s_daty_okna_2026_10_02`

**Příprava:** Okno 14 dní; časy z `_ctení` po 5 min. Volá [`dny_s_daty_okna`](../backend/glykemicka-knihovna.md#symbol-19e70c7b5ccbf621).

**Požadovaný assert contract:** 14 plných dní dá 14, posledních 10 dní dá 10, 14 dní po 12 h dá 0 a prázdný vstup 0.

**Meze:** Hranice 70 % dne se tu nezkouší přímo. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-e81a21713b389d45"></a>
#### 8. CV má jeden štítek

**ID:** `SYMBOL-e81a21713b389d45` · **Funkce:** `189–206` · **Původní název:** `test_b19_2_cv_jeden_stitek_2026_10_02`

**Příprava:** CV 34,5 % a podruhé 40 %.

**Požadovaný assert contract:** U 34,5 % mají Executive Summary i klíčová karta „Stabilní (≤36 %)“, ne „Zvýšená“, a v HTML není „mez 33“. U 40 % je `Vyšší kolísání (&gt;36 %)`, ne „Nestabilní“; tabulka nemá starou větu o 33 %, má poznámku konsenzu s mezí pod 33 % a citací a nemá „vyborne“ ani „prijatelne“.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-0cf6bd74702abc70"></a>
#### 9. Průměr bez cíle

**ID:** `SYMBOL-0cf6bd74702abc70` · **Funkce:** `209–218` · **Původní název:** `test_b19_2_prumer_bez_cile_a_bez_5_min_2026_10_02`

**Příprava:** Data se 14 dny, průměr 8,0.

**Požadovaný assert contract:** Tabulka má řádek „Průměr 8,0 mmol/L — (bez uznávaného cíle)“ a nemá „8.6“. Karta průměru nemá „každých 5 min“ ani „Optimum“ a má „bez uznávaného cíle“; v HTML není „Optimum DM1/DM2“.

**Meze:** Negace „8.6“ s tečkou; České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-60fbb26e7dc50d61"></a>
#### 10. TITR bez hodnocení

**ID:** `SYMBOL-60fbb26e7dc50d61` · **Funkce:** `225–238` · **Zmrazený rozsah (historie):** `225–237` · **Původní název:** `test_b19_3_titr_bez_hodnoceni_2026_10_02`

**Příprava:** TITR 48 % a 62 %.

**Požadovaný assert contract:** Tabulka má řádek TITR s hodnotou s čárkou a „— (bez cíle)“ a větu o doplňkové metrice; v HTML není „Battelino 2023“ ani cíl `>= 50%`. Karta TITR má „doplňková metrika“, kromě hodnoty neobsahuje „50“ a nemá zelenou ani oranžovou barvu.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f69d11355c7d7da0"></a>
#### 11. Rizikové indexy bez kategorií

**ID:** `SYMBOL-f69d11355c7d7da0` · **Funkce:** `252–265` · **Zmrazený rozsah (historie):** `251–264` · **Původní název:** `test_b19_4_indexy_bez_kategorii_2026_10_02`

**Příprava:** Indexy `_INDEXY`; výřez `_indexy`.

**Požadovaný assert contract:** Výřez nemá žádnou ze 17 položek `_KATEGORIE`, má sloupec „Co měří“, popisy LBGI a HBGI, řádek LBGI 1,20 a CONGA(4h) 2,60 mmol/L. Před „Post-hypo“ není barevný styl řádku; „Jak číst CONGA“ v HTML není.

**Meze:** Jedna sada hodnot. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-6be46bb66f5ed01b"></a>
#### 12. Nespočtený index je pomlčka

**ID:** `SYMBOL-6be46bb66f5ed01b` · **Funkce:** `268–276` · **Zmrazený rozsah (historie):** `267–275` · **Původní název:** `test_b19_4_nespoctena_hodnota_je_pomlcka_2026_10_02`

**Příprava:** MODD 0,0, ADRR 0,0 bez dní a CONGA `None`.

**Požadovaný assert contract:** Výřez má pětkrát „nedostatek dat“, MODD a ADRR s pomlčkou a nemá „0.00“.

**Meze:** Hodnotu 0,0 test bere jako nespočtenou podle komentáře; zda produkce rozlišuje skutečnou nulu, se zde nedokládá. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-e1376fc083f4e046"></a>
#### 13. Banner LBGI bez kategorie

**ID:** `SYMBOL-e1376fc083f4e046` · **Funkce:** `279–282` · **Zmrazený rozsah (historie):** `278–281` · **Původní název:** `test_b19_4_banner_lbgi_bez_kategorie_2026_10_02`

**Příprava:** Pod 3,9 6 % a indexy `_INDEXY`.

**Požadovaný assert contract:** HTML má „LBGI: 1,20“ a nemá „(nízké riziko)“ ani „(střední riziko)“.

**Meze:** Jen dvě kategorie v negaci. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-01871753e9cda311"></a>
#### 14. Senior: vysvětlený cíl a „(65+)“

**ID:** `SYMBOL-01871753e9cda311` · **Funkce:** `289–304` · **Zmrazený rozsah (historie):** `288–303` · **Původní název:** `test_b19_5_senior_vysvetleni_a_65_plus_2026_10_02`

**Příprava:** Data se skupinou `senior` a podruhé bez ní.

**Požadovaný assert contract:** Tabulka má větu, že od 65 let GlucoBite používá přísnější cíl pod 3,9 (pod 1 % místo pod 4 %, rozhodnutí provozovatele), že zdravý senior má standardní cíl, že volba cíle patří lékaři, a buňku cíle `&lt;1% (65+)`; nemá „ADA Standards 2025“. HTML má citaci Older Adults v oddílu zdrojů. Bez seniora není „(65+)“ ani „Older Adults“.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-07671268d937de03"></a>
#### 15. Klíče citací v šabloně jsou v registru

**ID:** `SYMBOL-07671268d937de03` · **Funkce:** `311–320` · **Zmrazený rozsah (historie):** `310–319` · **Původní název:** `test_b19_7_klice_v_sablone_jsou_v_registru_2026_10_02`

**Příprava:** Text `routers/report_html.py`; klíče z volání `cit(...)`.

**Požadovaný assert contract:** Nalezená množina klíčů není prázdná a je podmnožinou `rz.ZDROJE`; `rz.cit("L9-99")` vyhodí `KeyError`.

**Meze:** Regulární výraz zachytí jen klíče ve tvaru písmena/číslice-pomlčka; jinak zapsané volání by nenašel. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-34408e77d4ef0c3c"></a>
#### 16. Registr citací jen ze `ZDROJE.md`

**ID:** `SYMBOL-34408e77d4ef0c3c` · **Funkce:** `324–338` · **Zmrazený rozsah (historie):** `323–337` · **Původní název:** `test_b19_7_registr_jen_ze_zdroje_md_2026_10_02`

**Příprava:** Soubor `ZDROJE.md`; přeskočí se, když neexistuje.

**Požadovaný assert contract:** Každý klíč registru je v `ZDROJE.md` tučně; DOI, pokud ho text má, je v `ZDROJE.md`, jinak musí mít text URL a ta je v `ZDROJE.md`.

**Meze:** Při chybějícím souboru se přeskočí (`skipif`). Rok, který docstring zmiňuje, se samostatně neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e779cb93c6a2499d"></a>
#### 17. Číslování citací je souvislé a oddíl „Zdroje“ odpovídá

**ID:** `SYMBOL-e779cb93c6a2499d` · **Funkce:** `347–368` · **Zmrazený rozsah (historie):** `346–367` · **Původní název:** `test_b19_7_cislovani_souvisle_a_oddil_zdroje_2026_10_02`

**Příprava:** Parametrizace `cs` a `en`; senior a `_INDEXY`.

**Požadovaný assert contract:** V HTML nejsou nenahrazené značky. Před oddílem zdrojů jsou citace, každé nové číslo je nejvýš o 1 větší než dosavadní maximum, položky oddílu jsou 1 až N, každé číslo je citované, oddíl má nadpis podle jazyka a obsahuje disclaimer.

**Meze:** Jedna sada dat na jazyk. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-272702b2763e7477"></a>
#### 18. Bez citací není oddíl zdrojů

**ID:** `SYMBOL-272702b2763e7477` · **Funkce:** `371–379` · **Zmrazený rozsah (historie):** `370–378` · **Původní název:** `test_b19_7_ocisluj_bez_citaci_bez_oddilu_2026_10_02`

**Příprava:** Volání [`ocisluj`](../backend/citace-reportu.md#symbol-0650069925d7977e) nad krátkým HTML se značkou oddílu.

**Požadovaný assert contract:** Bez citací vrátí HTML bez oddílu a prázdné pořadí. Se dvěma klíči vrátí pořadí `["L4-04", "L4-01"]`, čísla `[1]` a `[1,2]` a dvě položky seznamu.

**Meze:** Jen dva klíče. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d15ad3449d4f0aad"></a>
#### 19. Wellness má štítek interního ukazatele

**ID:** `SYMBOL-d15ad3449d4f0aad` · **Funkce:** `382–385` · **Zmrazený rozsah (historie):** `381–384` · **Původní název:** `test_b19_7_wellness_ma_stitek_interni_2026_10_02`

**Příprava:** Text `routers/report_html.py` a `rz.INTERNI_STITEK`.

**Požadovaný assert contract:** Zdroj obsahuje nadpis Wellness se štítkem a štítek obsahuje text o interním ukazateli bez literární opory.

**Meze:** Strážní kontrola textu zdroje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-dae4785540feb9de"></a>
#### 20. Autor a rok jsou nahrazené citací

**ID:** `SYMBOL-dae4785540feb9de` · **Funkce:** `388–393` · **Zmrazený rozsah (historie):** `387–392` · **Původní název:** `test_b19_7_autor_rok_nahrazeny_citaci_2026_10_02`

**Příprava:** Data se 14 dny.

**Požadovaný assert contract:** Před oddílem zdrojů není žádný z pěti řetězců autor-rok.

**Meze:** Jen pět vyjmenovaných řetězců. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cf2db6010da5b391"></a>
#### 21. Anglický render B19 bez češtiny

**ID:** `SYMBOL-cf2db6010da5b391` · **Funkce:** `401–404` · **Zmrazený rozsah (historie):** `400–403` · **Původní název:** `test_b19_en_render_bez_cestiny_2026_10_02`

**Příprava:** Parametrizace dní `None`, 14, 12, 5; v každém běhu senior i ne-senior.

**Požadovaný assert contract:** `_czech_hits` je prázdný.

**Meze:** Co `_czech_hits` hledá, se nečetlo (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9f9dcd624c57ae05"></a>
#### 22. Klíče B19 v češtině a angličtině

**ID:** `SYMBOL-9f9dcd624c57ae05` · **Funkce:** `407–422` · **Zmrazený rozsah (historie):** `406–421` · **Původní název:** `test_b19_klice_cs_en_2026_10_02`

**Příprava:** Klíče `report.b19.` v obou katalozích a text šablony a `report_zdroje.py`.

**Požadovaný assert contract:** Množiny klíčů nejsou prázdné a jsou shodné. Nahrazený klíč `report.b19.cv_popis` v šabloně není; ostatní české texty jsou ve zdroji přesně nebo po odstranění mezer a uvozovek.

**Meze:** Porovnání po odstranění mezer je volné. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-212b7c25d5193004"></a>
#### 23. Verze schématu cache reportu

**ID:** `SYMBOL-212b7c25d5193004` · **Funkce:** `425–426` · **Zmrazený rozsah (historie):** `424–425` · **Původní název:** `test_cache_reportu_v15_2026_10_02`

**Příprava:** Konstanta `rh._REPORT_CACHE_SCHEMA_VERSION`.

**Požadovaný assert contract:** Hodnota je `gb024-v26`.

**Meze:** Název případu uvádí `v15`, aserce požaduje `gb024-v26`. Platí kód. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-b19-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_b19_2026_10_02.py` · **Umístění:** `1–426` · **Role:** registrační kořen

Registrační kořen modulu. Importuje katalogy textů, `routers.export_report`, `routers.report_html`, `services.glucose_stats`, `services.report_zdroje` a `_czech_hits`. Definuje cesty `_BACKEND` a `_ZDROJE_MD`, slovník rizikových indexů `_INDEXY` a n-tici zakázaných kategorií `_KATEGORIE`. Případy jsou synchronní, jeden má `skipif` při chybějícím `ZDROJE.md` a dva jsou parametrizované.

<a id="symbol-e6115964da1d6240"></a>
#### `_data`

**ID:** `SYMBOL-e6115964da1d6240` · **Umístění:** `37–56` · **Role:** pomocná definice

Sestaví `ReportDataResponse` pro 14 dní se standardním cílem, TIR 75 %, GMI, CV, TITR, volitelně skupinou `senior`, počtem dní s daty a dalšími poli. Podle výskytu jména ve zdroji ho používá 13 z 23 případů modulu (č. 1, 2, 3, 8, 9, 10, 11, 12, 13, 14, 17, 20, 21).

<a id="symbol-28844340a17e89db"></a>
#### `_render`

**ID:** `SYMBOL-28844340a17e89db` · **Umístění:** `59–61` · **Role:** pomocná definice

Vykreslí report přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v zadaném jazyce. Podle výskytu jména ve zdroji ho používá 13 z 23 případů modulu (č. 1, 2, 3, 8, 9, 10, 11, 12, 13, 14, 17, 20, 21).

<a id="symbol-7a633beb69d38728"></a>
#### `_cgm_tabulka`

**ID:** `SYMBOL-7a633beb69d38728` · **Umístění:** `64–66` · **Role:** pomocná definice

Vyřízne tabulku CGM statistik. Podle výskytu jména ve zdroji ho používá 7 z 23 případů modulu (č. 1, 2, 3, 8, 9, 10, 14).

<a id="symbol-bef78a891c2f4cd7"></a>
#### `_exec_karta`

**ID:** `SYMBOL-bef78a891c2f4cd7` · **Umístění:** `69–71` · **Role:** pomocná definice

Vyřízne kartu Executive Summary podle názvu. Podle výskytu jména ve zdroji ho používá 5 z 23 případů modulu (č. 1, 2, 3, 8, 10).

<a id="symbol-b86180a5f3ebbf74"></a>
#### `_klicova_karta`

**ID:** `SYMBOL-b86180a5f3ebbf74` · **Umístění:** `74–76` · **Role:** pomocná definice

Vyřízne kartu klíčových metrik podle názvu po začátek další karty. Podle výskytu jména ve zdroji ho používá 3 z 23 případů modulu (č. 1, 8, 9).

<a id="symbol-3ec14be8c0aac392"></a>
#### `_indexy`

**ID:** `SYMBOL-3ec14be8c0aac392` · **Umístění:** `83–85` · **Role:** pomocná definice

Vyřízne tabulku „Pokročilé CGM metriky“. Podle výskytu jména ve zdroji ho používá 2 z 23 případů modulu (č. 11, 12).

<a id="symbol-5c668d1d10856cc8"></a>
#### `_ctení`

**ID:** `SYMBOL-5c668d1d10856cc8` · **Umístění:** `165–167` · **Role:** pomocná definice

Vrátí časy po `krok_min` minutách od `od` na zadaný počet dní. Podle výskytu jména ve zdroji ho používá 1 z 23 případů modulu (č. 7).

<a id="symbol-5f28f632565de9f0"></a>
#### `_citace`

**ID:** `SYMBOL-5f28f632565de9f0` · **Umístění:** `341–343` · **Zmrazený rozsah (historie):** `340–342` · **Role:** pomocná definice

Vrátí čísla z citací `sup class="cit"` jako seznam skupin čísel. Podle výskytu jména ve zdroji ho používá 1 z 23 případů modulu (č. 17).

## Modul 7: `test_report_b21_2026_10_02.py`

**Zdroj:** `backend/tests/test_report_b21_2026_10_02.py`

Serverový modul B21 (2. 10. 2026) hlídá vážení CGM časem místo počtem čtení, pokrytí senzorem, kolik dat stačí na vzorec a na AGP, nejistotu procent podle počtu dní a odstranění MAGE a štítku „Validováno“. Volané funkce: [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780), [`pokryti_casem`](../backend/glykemicka-knihovna.md#symbol-ac3b37815d7ebd5d), [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6), [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d), [`percentile_vazeny`](../backend/glykemicka-knihovna.md#symbol-bf1a53979bfd31fb), [`nejistota_tir_body`](../backend/glykemicka-knihovna.md#symbol-453b1cc19feddc1b), [`_calc_block_stats`](../backend/report-korekce-jidla-bloky.md#symbol-d5ab22db28e17d1a), [`_calculate_cgm_coverage`](../backend/report-cgm-vyber-a-pokryti.md#symbol-04e897102e82e95f), [`_dny_s_daty`](../backend/report-cgm-vyber-a-pokryti.md#symbol-1974361a608f0d57), [`_hypo_hours_from_cgm`](../backend/report-vzorce-a-stres.md#symbol-918521461ff3a481), [`_basal_nocturnal_insight`](../backend/report-vzorce-a-stres.md#symbol-b5d308f67e91e182), [`_agp_body`](../backend/report-grafy.md#symbol-39ec51284a23fa60), [`get_agp_data`](../backend/report-trend-agp.md#symbol-0a6612b42156b6fe), [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Případ s `/agp-data` používá harness `tests/test_agp_cgm_sources_2026_07.py`, který se v tomto balíku nečetl. Pomocná funkce `_czech_hits` z `tests/test_report_en_p3b_2026_09_28.py` se v tomto balíku nečetla; co přesně považuje za český text, se zde nedokládá.

### Dohledatelné test cases

<a id="symbol-eac58698f609f9a7"></a>
#### 1. Stejný interval dá stejná čísla počtem i časem

**ID:** `SYMBOL-eac58698f609f9a7` · **Funkce:** `60–77` · **Původní název:** `test_vahy_casem_stejny_interval_da_dnesni_cisla_2026_10_02`

**Příprava:** Dexcom po 5 min 14 dní s cyklicky opakovanými deseti hodnotami; váhy [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780) v okně celého období.

**Požadovaný assert contract:** Každé pásmo z [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) a průměr, SD i CV z [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d) jsou počtem i časem stejné po zaokrouhlení na 0,1.

**Meze:** Jedna pravidelná řada. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-ee8e1502345c465c"></a>
#### 2. Vážená SD při stejných vahách je výběrová

**ID:** `SYMBOL-ee8e1502345c465c` · **Funkce:** `80–83` · **Původní název:** `test_sd_vazena_pri_stejnych_vahach_je_presne_vyberova_2026_10_02`

**Příprava:** Pět hodnot se stejnými vahami 5,0.

**Požadovaný assert contract:** Průměr, SD a CV se rovnají nevážené variantě (relativní tolerance 1e-12).

**Meze:** Jedna řada. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-25e9c2a076d6e6dc"></a>
#### 3. Řídká noc váží víc časem než počtem

**ID:** `SYMBOL-25e9c2a076d6e6dc` · **Funkce:** `86–92` · **Původní název:** `test_vahy_casem_libre_den_a_ridka_noc_2026_10_02`

**Příprava:** Model A (`_model_a`): den 16 h po 1 min a noc 8 h po 15 min se 2 h pod 3,9.

**Požadovaný assert contract:** Pod 3,9 je počtem 0,8 % a časem 8,3 %.

**Meze:** Jeden model. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-c58970f662244c7e"></a>
#### 4. Mezera nad 15 min jsou chybějící data

**ID:** `SYMBOL-c58970f662244c7e` · **Funkce:** `95–102` · **Původní název:** `test_vahy_casem_mezera_nad_15_min_je_chybejici_data_2026_10_02`

**Příprava:** Dvě čtení hodinu od sebe a dvě 10 min od sebe. Volá [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780) a [`pokryti_casem`](../backend/glykemicka-knihovna.md#symbol-ac3b37815d7ebd5d).

**Požadovaný assert contract:** Váhy jsou `[15.0, 15.0]` a `[12.5, 12.5]`; pokrytí hodinového okna je 15,0 min.

**Meze:** Komentář rozepisuje 15 min jako 0 + 7,5 a 7,5 + 0 oříznuté oknem. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-bce28c933dacc9e7"></a>
#### 5. Duplicitní čas se počítá jednou

**ID:** `SYMBOL-bce28c933dacc9e7` · **Funkce:** `105–111` · **Původní název:** `test_vahy_casem_duplicitni_cas_se_pocita_jednou_2026_10_02`

**Příprava:** Tři časy, dva shodné.

**Požadovaný assert contract:** Váhy jsou `[10.0, 10.0, 0.0]` v pořadí vstupu a pod 3,9 s nimi vyjde 50 %.

**Meze:** Komentář uvádí dřívější 66,7 % počtem; to se neověřuje. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-b25b8359f09c374d"></a>
#### 6. Dva senzory po sobě se nesčítají

**ID:** `SYMBOL-b25b8359f09c374d` · **Funkce:** `114–128` · **Původní název:** `test_vahy_casem_dva_senzory_se_nescitaji_2026_10_02`

**Příprava:** Model B: 76 dní po 1 min a 14 dní po 5 min; text funkce [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) přes `inspect.getsource`.

**Požadovaný assert contract:** Pod 3,9 je počtem 3,6 % a časem 15,6 %. Ve zdroji je výběr `CGM_SENSOR_ONLY` dřív než výpočet vah z `cgm_rows`.

**Meze:** Pořadí ve zdroji se ověřuje podle polohy textu, ne během. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-7bd3b27d22c6b95e"></a>
#### 7. `/cgm-stats` váží časem jako report

**ID:** `SYMBOL-7bd3b27d22c6b95e` · **Funkce:** `131–151` · **Původní název:** `test_cgm_stats_vazi_casem_jako_report_2026_10_02`

**Příprava:** Model A; čas `now` nahrazen třídou `_Dt`, cíle a řádky vnořenými `_targets` a `_radky`. Volá [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a).

**Požadovaný assert contract:** `tbr1_percent` je 8,3.

**Meze:** DB se nepoužívá. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-60ee239ede6ae12a"></a>
#### 8. Bloky noc a den vážené časem

**ID:** `SYMBOL-60ee239ede6ae12a` · **Funkce:** `154–163` · **Původní název:** `test_bloky_noc_den_vazene_casem_2026_10_02`

**Příprava:** Model A jako řádky; volá [`_calc_block_stats`](../backend/report-korekce-jidla-bloky.md#symbol-d5ab22db28e17d1a) pro 22–6 a 6–22.

**Požadovaný assert contract:** Noc má pod 3,9 25 % (± 0,5) a den 0,0 %.

**Meze:** Docstring počítá i variantu počtem (3,1 %); test ji neověřuje. Vazba: [CALC-REPORT-CGM-TIME-BLOCK](../../technika/report-cgm-casove-bloky.md).

<a id="symbol-d34eadbe1a9af21c"></a>
#### 9. Řídká noc je pokrytá a hlásí řídká data

**ID:** `SYMBOL-d34eadbe1a9af21c` · **Funkce:** `170–176` · **Původní název:** `test_pokryti_ridka_noc_je_pokryta_a_hlasi_ridka_data_2026_10_02`

**Příprava:** Časy modelu A; volá [`_calculate_cgm_coverage`](../backend/report-cgm-vyber-a-pokryti.md#symbol-04e897102e82e95f) v okně jednoho dne.

**Požadovaný assert contract:** `coverage_pct` ≈ 100 a `sparse_pct` ≈ 33,3 (± 0,6).

**Meze:** Docstring uvádí dřívější hodnoty; ty se neověřují. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-d8b482b091b1020b"></a>
#### 10. Den s daty je od 70 % dne

**ID:** `SYMBOL-d8b482b091b1020b` · **Funkce:** `179–189` · **Původní název:** `test_den_s_daty_70_procent_2026_10_02`

**Příprava:** Tři místní dny: plný, 75 % a 60 % po 5 min. Volá [`_dny_s_daty`](../backend/report-cgm-vyber-a-pokryti.md#symbol-1974361a608f0d57).

**Požadovaný assert contract:** Výsledek je 2.

**Meze:** Hranice přesně 70 % se nezkouší. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-b0e81a408c04605d"></a>
#### 11. Jeden banner o 14 dnech

**ID:** `SYMBOL-b0e81a408c04605d` · **Funkce:** `220–232` · **Původní název:** `test_banner_14_dni_jednotny_2026_10_02`

**Příprava:** Rendery se 14 dny, 12 dny při 85 % a 75 % pokrytí a sedmidenní období. Render jde přes `_render` (volá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez DB).

**Požadovaný assert contract:** Se 14 dny ani 12 dny při 85 % banner není; při 75 % je i s počtem 12 dní. Sedmidenní období má banner právě jednou a nemá dřívější varování o 10 dnech ani `(doporučeno >= 14)`.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-6507667a3c557d45"></a>
#### 12. Řídká data v reportu

**ID:** `SYMBOL-6507667a3c557d45` · **Funkce:** `235–238` · **Původní název:** `test_ridka_data_v_reportu_2026_10_02`

**Příprava:** Data s řídkým časem 33,3 % a podruhé 0 %.

**Požadovaný assert contract:** První HTML má větu o 33 % času z řídkých dat, druhé ne.

**Meze:** Dva body. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-a1c6b1c75ba80144"></a>
#### 13. Vzorec hypa až ze 3 různých nocí

**ID:** `SYMBOL-a1c6b1c75ba80144` · **Funkce:** `259–265` · **Původní název:** `test_vzorec_az_ze_3_ruznych_dni_2026_10_02`

**Příprava:** 14 dní Dexcom (`_dny_dexcom`) s hypem 3:00–3:40 v 1, 2 a 3 nocích. Volá [`_hypo_hours_from_cgm`](../backend/report-vzorce-a-stres.md#symbol-918521461ff3a481).

**Požadovaný assert contract:** Při 1 a 2 nocích je výsledek prázdný, při 3 nocích jsou hodiny `[3]`.

**Meze:** Jen hodina 3:00. Vazba: samostatná CALC karta pro tento výběr hodin neexistuje; výběr pracuje nad CGM v mmol/l (hypo 3,2 mmol/l) a technicky ho popisuje [Souhrnné vzorce, noční bazál a stres v reportu](../../technika/report-vzorce-a-stres.md).

<a id="symbol-797cb5be8502b36a"></a>
#### 14. Vzorec potřebuje pokrytí hodiny v polovině dní

**ID:** `SYMBOL-797cb5be8502b36a` · **Funkce:** `268–271` · **Původní název:** `test_vzorec_potrebuje_pokryti_hodiny_v_polovine_dni_2026_10_02`

**Příprava:** Data jen ze 3 dní s hypem v období 14 dní.

**Požadovaný assert contract:** Výsledek je prázdný.

**Meze:** Jeden případ. Vazba: samostatná CALC karta pro tento výběr hodin neexistuje; výběr pracuje nad CGM v mmol/l a technicky ho popisuje [Souhrnné vzorce, noční bazál a stres v reportu](../../technika/report-vzorce-a-stres.md).

<a id="symbol-3f193b8ae19fc2e0"></a>
#### 15. Noční čas pod 3,9 u bazálu až ze 3 nocí

**ID:** `SYMBOL-3f193b8ae19fc2e0` · **Funkce:** `274–280` · **Původní název:** `test_bazal_nocni_cas_pod_3_9_az_ze_3_noci_2026_10_02`

**Příprava:** Deset dávek bazálu a CGM 2 nebo 3 noci s hypem. Volá [`_basal_nocturnal_insight`](../backend/report-vzorce-a-stres.md#symbol-b5d308f67e91e182).

**Požadovaný assert contract:** U 2 nocí je `noc_tbr` `None` a `noc_noci_s_daty` 2; u 3 nocí je `noc_tbr` ≈ 40/360 × 100 (± 0,2).

**Meze:** Výpočet dávky se neověřuje; jen noční podíl času pod 3,9 mmol/l v %. Vazba: samostatná CALC karta pro noční bazální vhled neexistuje; technicky ho popisuje [Souhrnné vzorce, noční bazál a stres v reportu](../../technika/report-vzorce-a-stres.md). Golden hodnota 40/360 × 100 dokládá očekávání testu, ne klinickou správnost.

<a id="symbol-b42c12cffdb33369"></a>
#### 16. Konstanty vzorců

**ID:** `SYMBOL-b42c12cffdb33369` · **Funkce:** `283–287` · **Původní název:** `test_konstanty_vzorcu_na_jednom_miste_2026_10_02`

**Příprava:** Konstanty modulu `export_report`.

**Požadovaný assert contract:** `VZOREC_MIN_RUZNYCH_DNI` 3, `VZOREC_MIN_POKRYTI_HODINY_PCT` 70,0, `VZOREC_PODIL_DNI_S_POKRYTIM` 0,5 a `NOC_MIN_NOCI_S_DATY` 3.

**Meze:** Název slibuje „na jednom místě“; test ověřuje jen hodnoty, ne jejich jediné umístění. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-81b1fe0e5538e34e"></a>
#### 17. Slot AGP až ze 7 dní

**ID:** `SYMBOL-81b1fe0e5538e34e` · **Funkce:** `298–313` · **Původní název:** `test_agp_slot_min_7_dni_2026_10_02`

**Příprava:** Řady 6 a 7 dní z `_agp_rows` a řada, kde 7. den končí v poledne. Volá [`_agp_body`](../backend/report-grafy.md#symbol-39ec51284a23fa60).

**Požadovaný assert contract:** Šest dní dá prázdný výsledek; sedm dní 96 slotů s mediánem 6,0. U zkrácené řady má první slot medián 6,0 a poslední `None`. Bez mezer (`s_mezerami=False`) vrátí 48 slotů, všechny s mediánem.

**Meze:** Jen konstantní hodnota 6,0. Vazba: [CALC-REPORT-AGP](../../technika/report-grafy.md), [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-740ce4a31cb22ff0"></a>
#### 18. Vážený percentil při stejných vahách jako lineární

**ID:** `SYMBOL-740ce4a31cb22ff0` · **Funkce:** `316–322` · **Původní název:** `test_percentil_vazeny_pri_stejnych_vahach_jako_linearni_2026_10_02`

**Příprava:** Sedm hodnot a percentily 5–95. Volá [`percentile_vazeny`](../backend/glykemicka-knihovna.md#symbol-bf1a53979bfd31fb).

**Požadovaný assert contract:** Výsledky se rovnají `percentile_linear`; prázdný vstup dá `None` a nulová váha se nepočítá (výsledek 9,0).

**Meze:** Jedna řada. Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-76be67dc8276a932"></a>
#### 19. AGP pod 10 dní se nekreslí

**ID:** `SYMBOL-76be67dc8276a932` · **Funkce:** `325–334` · **Původní název:** `test_agp_pod_10_dni_se_nekresli_2026_10_02`

**Příprava:** 96 slotů AGP; rendery s 9, 12 a 14 dny.

**Požadovaný assert contract:** U 9 dní není `canvas` AGP a je věta „AGP se kreslí od 10 dní dat“. U 12 dní je `canvas` i „orientační (10–13 dní dat)“, u 14 dní jen `canvas`.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-AGP](../../technika/report-grafy.md).

<a id="symbol-42bafb85300a9468"></a>
#### 20. AGP s mezerou se vykreslí

**ID:** `SYMBOL-42bafb85300a9468` · **Funkce:** `337–344` · **Původní název:** `test_agp_s_mezerou_se_vykresli_2026_10_02`

**Příprava:** Polovina slotů s hodnotami `None`.

**Požadovaný assert contract:** HTML obsahuje `canvas` AGP.

**Meze:** Ověřuje jen přítomnost prvku, ne mini AGP v lékařském souhrnu, který jmenuje docstring. Vazba: [CALC-REPORT-AGP](../../technika/report-grafy.md).

<a id="symbol-f942f4bfd7d79d1e"></a>
#### 21. `/agp-data` má horní mez času

**ID:** `SYMBOL-f942f4bfd7d79d1e` · **Funkce:** `347–369` · **Původní název:** `test_agp_api_ma_horni_mez_2026_10_02`

**Příprava:** Harness `test_agp_cgm_sources_2026_07`: 14 dní hodnot 6,0 a čtení 25,0 z budoucnosti; zóna nahrazena vnořenou `_tz`. Volá [`get_agp_data`](../backend/report-trend-agp.md#symbol-0a6612b42156b6fe).

**Požadovaný assert contract:** Body nejsou prázdné a všechny p95 jsou 6,0; poslední dotaz harness DB nemá čtení po „teď + 5 s“; sloty jsou po 15 min. Na konci se kontextové proměnné vynulují.

**Meze:** Harness se nečetl; co zaznamenává do `calls`, se zde nedokládá. Vazba: [CALC-REPORT-AGP](../../technika/report-grafy.md).

<a id="symbol-f250017b70060649"></a>
#### 22. Nejistota procent podle dní, ne čtení

**ID:** `SYMBOL-f250017b70060649` · **Funkce:** `376–387` · **Původní název:** `test_nejistota_podle_dni_ne_cteni_2026_10_02`

**Příprava:** 14 dní s 20 160 a 4 032 čteními. Volá [`nejistota_tir_body`](../backend/glykemicka-knihovna.md#symbol-453b1cc19feddc1b).

**Požadovaný assert contract:** `nejistota_tir_body(14)` je 5,1 a oba rendery mají otázku o přesnosti, „± 5,1 procentních bodů“, „méně než 5,1 bodů“, větu o času pod 3,9 a poznámku o modelové studii.

**Meze:** České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou; podřetězce HTML jsou uvedené jen v kódu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-f1add11a9c206c85"></a>
#### 23. Nejistota mezi řádky bere horší hodnotu

**ID:** `SYMBOL-f1add11a9c206c85` · **Funkce:** `390–395` · **Původní název:** `test_nejistota_mezi_radky_bere_horsi_2026_10_02`

**Příprava:** Volání pro 7 až 365 dní a pro 6 dní; render s 5 dny.

**Požadovaný assert contract:** Hodnoty jsou 7,2 / 7,2 / 5,1 / 5,1 / 5,1 / 3,5 / 3,5 / 2,5 / 2,5 / 2,0 / 2,0; pro 6 dní `None`. Render má větu o méně než 7 dnech.

**Meze:** Pevná tabulka bodů. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e99658ebb7239510"></a>
#### 24. Report bez Wilsonova intervalu

**ID:** `SYMBOL-e99658ebb7239510` · **Funkce:** `398–405` · **Původní název:** `test_report_bez_wilsona_2026_10_02`

**Příprava:** Data s `tir_confidence`.

**Požadovaný assert contract:** HTML nemá „Wilson“, „spolehlivý odhad TIR“ ani interval 60–80 %; `er` nemá `_compute_tir_confidence`.

**Meze:** Jen nepřítomnost. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-1b4ba1cd6dc95cb9"></a>
#### 25. Report bez MAGE a bez „Validováno“

**ID:** `SYMBOL-1b4ba1cd6dc95cb9` · **Funkce:** `412–425` · **Původní název:** `test_report_bez_mage_a_bez_validovano_2026_10_02`

**Příprava:** Data s `mage` a dalšími indexy; render cs a en.

**Požadovaný assert contract:** HTML nemá „MAGE“ ani „Mean Amplitude“; před oddílem zdrojů není „Validov“ ani „Validated“; oddíl pokročilých metrik je. `er` nemá `calculate_mage` a žádný text katalogů neobsahuje „MAGE“.

**Meze:** Komentář vysvětluje, proč se „Validated“ hlídá jen před oddílem zdrojů. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-4a797e2d3d905b73"></a>
#### 26. Anglický render B21 bez češtiny

**ID:** `SYMBOL-4a797e2d3d905b73` · **Funkce:** `432–442` · **Původní název:** `test_b21_en_render_bez_cestiny_2026_10_02`

**Příprava:** Tři sady dat s AGP a jedna bez AGP; render `en`.

**Požadovaný assert contract:** `_czech_hits` je prázdný a HTML má anglickou otázku o přesnosti a „± 5.1 percentage points“.

**Meze:** Co `_czech_hits` hledá, se nečetlo (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b43d438654266e6d"></a>
#### 27. Klíče B21 v češtině a angličtině

**ID:** `SYMBOL-b43d438654266e6d` · **Funkce:** `445–448` · **Původní název:** `test_b21_klice_cs_en_2026_10_02`

**Příprava:** Klíče `report.b21.` v obou katalozích.

**Požadovaný assert contract:** Množiny nejsou prázdné a jsou shodné.

**Meze:** Neověřuje obsah textů. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-483d25333fb18cf2"></a>
#### 28. Verze schématu cache reportu

**ID:** `SYMBOL-483d25333fb18cf2` · **Funkce:** `451–453` · **Původní název:** `test_cache_reportu_v14_2026_10_02`

**Příprava:** Konstanta `rh._REPORT_CACHE_SCHEMA_VERSION`.

**Požadovaný assert contract:** Hodnota je `gb024-v26`.

**Meze:** Název uvádí `v14` a komentář „⇒ v15“, aserce požaduje `gb024-v26`. Platí kód. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-b21-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_b21_2026_10_02.py` · **Umístění:** `1–453` · **Role:** registrační kořen

Registrační kořen modulu. Importuje katalogy textů, `routers.export_report`, `routers.statistics`, `routers.report_html`, `services.glucose_stats` a `_czech_hits`. Definuje počátek `T0` (1. 7. 2026 0:00 UTC) a text banneru `_BANNER`. Případy jsou synchronní.

<a id="symbol-7f0dd1b8c4db2c6f"></a>
#### `_rada`

**ID:** `SYMBOL-7f0dd1b8c4db2c6f` · **Umístění:** `39–41` · **Role:** pomocná definice

Vrátí dvojice (čas, hodnota) po `krok` minutách v intervalu od `start` délky `minut`. Podle výskytu jména ve zdroji ho žádný z 28 případů modulu nevolá přímo; používají ho helpery [`_model_a`](#symbol-22586b0cb8debd35).

<a id="symbol-22586b0cb8debd35"></a>
#### `_model_a`

**ID:** `SYMBOL-22586b0cb8debd35` · **Umístění:** `44–53` · **Role:** pomocná definice

Model A: noc 8 h po 15 min s časy uprostřed úseků, z toho 2 h hodnota 3,5, a den 16 h po 1 min s hodnotou 6,0. Podle výskytu jména ve zdroji ho používá 4 z 28 případů modulu (č. 3, 7, 8, 9).

<a id="symbol-7768e253d945303b"></a>
#### `_data`

**ID:** `SYMBOL-7768e253d945303b` · **Umístění:** `192–209` · **Role:** pomocná definice

Sestaví `ReportDataResponse` se standardním cílem, mezinárodním TIR 70, pokrytím, řídkým časem a kvalitou dat (období, platné dny, dny s daty). Podle výskytu jména ve zdroji ho používá 9 z 28 případů modulu (č. 11, 12, 19, 20, 22, 23, 24, 25, 26).

<a id="symbol-60d5fbb213d7825a"></a>
#### `_render`

**ID:** `SYMBOL-60d5fbb213d7825a` · **Umístění:** `212–214` · **Role:** pomocná definice

Vykreslí report přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s volitelnými body AGP. Podle výskytu jména ve zdroji ho používá 9 z 28 případů modulu (č. 11, 12, 19, 20, 22, 23, 24, 25, 26).

<a id="symbol-b504ee25e503dca0"></a>
#### `_dny_dexcom`

**ID:** `SYMBOL-b504ee25e503dca0` · **Umístění:** `245–256` · **Role:** pomocná definice

Vrátí `n_dni` dní Dexcom po 5 min s hodnotou 6,0; v prvních `hypo_noci` nocích 3:00–3:39 místního času 3,2. Podle výskytu jména ve zdroji ho používá 3 z 28 případů modulu (č. 13, 14, 15); dále helpery [`_agp_rows`](#symbol-af519ce2477f09af).

<a id="symbol-af519ce2477f09af"></a>
#### `_agp_rows`

**ID:** `SYMBOL-af519ce2477f09af` · **Umístění:** `294–295` · **Role:** pomocná definice

Vrátí `_dny_dexcom` bez hypa. Podle výskytu jména ve zdroji ho používá 1 z 28 případů modulu (č. 17).

## Modul 8: `test_report_b31_2026_10_02.py`

**Zdroj:** `backend/tests/test_report_b31_2026_10_02.py`

Serverový modul B31 (2. 10. 2026) hlídá nálezy kontroly B28 v reportu: trend metrik mezi reporty jen při stejném cíli, krevní tlak (popis trendu, práh, posledních 20 měření, horní mez období), zastaralé texty, zdroj fází spánku a období reportu pro dialog appky. Volané funkce: [`snapshot_metrics_payload`](../backend/report-cache-snapshot.md#symbol-1f9326623eb2e0bd), [`_build_snapshot_trend_section`](../backend/report-prahy.md#symbol-57677b9574cef9b3), [`blood_pressure_summary`](../backend/report-zdravi-laboratore.md#symbol-8ed6cf7893955664), [`health_period_selects`](../backend/report-zdravi-laboratore.md#symbol-4ae73b25a1d03ee0), [`calc_sleep_phases`](../backend/report-spanek-bb.md#symbol-96d44ebc4d7763c1), [`export_period_payload`](../backend/report-export-tokeny-csv.md#symbol-2e1228ecf7a291a9), [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6), [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Modul před importem aplikace nastaví výchozí proměnné prostředí pro připojení k DB, JWT a správce; hodnoty testovacích hesel, e-mailů, tokenů a připojovacích řetězců se na této stránce neopisují. Docstring doporučuje běh s `--noconftest`. Soubor má na disku konce řádků CRLF; čísla řádků odpovídají normalizovanému textu.

### Dohledatelné test cases

<a id="symbol-67b5c660c7635d06"></a>
#### 1. Snapshot ukládá mezinárodní TIR a meze cíle

**ID:** `SYMBOL-67b5c660c7635d06` · **Funkce:** `106–111` · **Původní název:** `test_snapshot_payload_uklada_tir_std_a_meze_2026_10_02`

**Příprava:** Atrapa CGM (`_fake_cgm`, TIR 62), mezinárodní TIR 85 a cíl 3,8–7,8. Volá [`snapshot_metrics_payload`](../backend/report-cache-snapshot.md#symbol-1f9326623eb2e0bd).

**Požadovaný assert contract:** Payload má `tir_pct` 62, `tir_std_pct` 85 a meze 3,8 a 7,8.

**Meze:** Jen tři pole. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-b3565cf94e1c6c75"></a>
#### 2. Bez pokročilých dat se nové klíče neukládají

**ID:** `SYMBOL-b3565cf94e1c6c75` · **Funkce:** `114–117` · **Původní název:** `test_snapshot_payload_bez_advanced_bez_novych_klicu_2026_10_02`

**Příprava:** Prázdné `advanced`.

**Požadovaný assert contract:** Payload nemá `tir_std_pct`, `target_low` ani `target_high`.

**Meze:** Docstring modulu uvádí, že tento případ prochází i před B31; to se zde nedokládá. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-2cfe0ccf02c5a2f8"></a>
#### 3. Trend snapshotů hodnotí barvou jen mezinárodní TIR

**ID:** `SYMBOL-2cfe0ccf02c5a2f8` · **Funkce:** `120–134` · **Původní název:** `test_snapshot_tir_mezinarodni_2026_10_02`

**Příprava:** Dva snapshoty s cílem 3,8–7,8. Volá [`_build_snapshot_trend_section`](../backend/report-prahy.md#symbol-57677b9574cef9b3).

**Požadovaný assert contract:** Mezinárodní 85,0 je zeleně tučně, TIR za cílem 62,0 je barvou `#333` a ne červeně; HTML má popisky obou řádků a meze „3,8–7,8“.

**Meze:** Aserce jsou na diakritiku bez háčků a čárek, jak je report podle testu píše; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-6e1a7997e0be7b28"></a>
#### 4. Šipka trendu jen při stejném cíli

**ID:** `SYMBOL-6e1a7997e0be7b28` · **Funkce:** `137–164` · **Původní název:** `test_snapshot_sipka_jen_stejny_cil_2026_10_02`

**Příprava:** Tři dvojice snapshotů: stejný cíl, změna cíle a starý snapshot bez mezí.

**Požadovaný assert contract:** Při stejném cíli jsou šedé šipky +6,0 a +5,0 a není „jiný cíl“. Při změně cíle je „— (jiný cíl)“ a není delta −8,0. U starého snapshotu není delta ani „jiný cíl“ a u 62,0 je šedá pomlčka.

**Meze:** Negace zelené šipky hledá zápis „+5.0“ s tečkou, zatímco kladná aserce o řádek výš hledá „+5,0“ s čárkou; zelenou šipku v zápisu s čárkou tak nehlídá. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-800ec2bc5ae7d035"></a>
#### 5. Starý snapshot bez mezinárodního TIR nelze hodnotit

**ID:** `SYMBOL-800ec2bc5ae7d035` · **Funkce:** `167–173` · **Původní název:** `test_snapshot_stary_bez_tir_std_nelze_hodnotit_2026_10_02`

**Příprava:** Dva snapshoty jen s `tir_pct`.

**Požadovaný assert contract:** HTML má dvakrát „nelze hodnotit“ a žádnou zelenou tučnou buňku.

**Meze:** Aserce jsou na diakritiku bez háčků a čárek, jak je report podle testu píše; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-780bd877e8f473f9"></a>
#### 6. Anglická sekce trendu bez češtiny

**ID:** `SYMBOL-780bd877e8f473f9` · **Funkce:** `176–187` · **Původní název:** `test_snapshot_sekce_anglicky_bez_cestiny_2026_10_02`

**Příprava:** Tři snapshoty; HTML lokalizované [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b).

**Požadovaný assert contract:** Výstup nemá pět vybraných českých fragmentů a má „not assessable“ a „different target“.

**Meze:** Jen pět fragmentů. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-3e22133ce85f6bbb"></a>
#### 7. Popis trendu krevního tlaku

**ID:** `SYMBOL-3e22133ce85f6bbb` · **Funkce:** `194–205` · **Původní název:** `test_tk_trend_popis_2026_10_02`

**Příprava:** 30 měření, systola první poloviny 125 a druhé 135. Volá [`blood_pressure_summary`](../backend/report-zdravi-laboratore.md#symbol-8ed6cf7893955664).

**Požadovaný assert contract:** Trend je `rising` s deltou 10,0; HTML má „Stoupá (+10 mmHg)“ s definicí prahu nad 5 mmHg a nemá syrové „rising“ ani „Zlepšující“/„Zhorsujici“. Anglický render má „Rising (+10 mmHg)“.

**Meze:** Aserce jsou na diakritiku bez háčků a čárek, jak je report podle testu píše; podřetězce HTML jsou uvedené jen v kódu. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-7031d0e22f37fd74"></a>
#### 8. Práh trendu je větší než 5 mmHg

**ID:** `SYMBOL-7031d0e22f37fd74` · **Funkce:** `208–213` · **Původní název:** `test_tk_trend_prah_vetsi_nez_5_2026_10_02`

**Příprava:** Deset měření 125→130 a 135→125.

**Požadovaný assert contract:** První je `stable` s deltou 5,0, druhé `falling`.

**Meze:** Dva body. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-5d7302d04c3d804a"></a>
#### 9. Málo měření: trend nelze určit

**ID:** `SYMBOL-5d7302d04c3d804a` · **Funkce:** `216–220` · **Původní název:** `test_tk_malo_mereni_trend_nelze_urcit_2026_10_02`

**Příprava:** Tři měření.

**Požadovaný assert contract:** HTML má „nelze určit (méně než 4 měření)“ a nemá „Stabilní“ se šipkou.

**Meze:** Jen 3 měření. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-639f24523febfee3"></a>
#### 10. Tabulka posledních 20 měření od nejnovějšího

**ID:** `SYMBOL-639f24523febfee3` · **Funkce:** `223–240` · **Původní název:** `test_tk_tabulka_poslednich_20_2026_10_02`

**Příprava:** 30 denních měření od 1. 9. 2026.

**Požadovaný assert contract:** `readings` začínají 1. 9.; HTML má větu „Posledních 20 z 30 měření, od nejnovějšího.“, nejnovější a 11. měření jsou v tabulce, nejstarší a 10. ne, nejnovější je první. Anglický render má odpovídající větu.

**Meze:** Jedna řada. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-e73385b14fd814a2"></a>
#### 11. Dotazy TK, HbA1c a hmotnosti mají horní mez

**ID:** `SYMBOL-e73385b14fd814a2` · **Funkce:** `243–256` · **Původní název:** `test_tk_hba1c_hmotnost_bez_mereni_po_konci_obdobi_2026_10_02`

**Příprava:** Období 1. 9.–1. 10. 2026. Volá [`health_period_selects`](../backend/report-zdravi-laboratore.md#symbol-4ae73b25a1d03ee0).

**Požadovaný assert contract:** U každého ze tří dotazů je podmínka `>=` i `<` na časovém sloupci a horní mez se rovná konci období.

**Meze:** Ověřuje strukturu SQL výrazu, ne dotaz nad DB. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-31f54dffd09c9708"></a>
#### 12. Zastaralé texty nejsou v reportu

**ID:** `SYMBOL-31f54dffd09c9708` · **Funkce:** `282–291` · **Původní název:** `test_stare_texty_nejsou_v_reportu_cs_ani_en_2026_10_02`

**Příprava:** Render cs a en bez dalších dat.

**Požadovaný assert contract:** Český HTML nemá žádný z deseti textů `_STARE_CZ`, anglický žádný ze šesti `_STARE_EN`; oba mají novou větu, že v období nejsou návrhy dávky z kalkulačky.

**Meze:** Jen vyjmenované texty. Dva texty `_STARE_CZ` mají od commitu `98361b77b` smíšený tvar bez diakritiky a s ní („NovoPen 6 NFC prenasi pouze skutečně podane dávky“, „Data o doporucene dávce nejsou dostupná“; FIND-D3-3425). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-aefd3e72b959dc3f"></a>
#### 13. Zastaralé texty nejsou ve zdroji ani v katalogu

**ID:** `SYMBOL-aefd3e72b959dc3f` · **Funkce:** `294–303` · **Původní název:** `test_stare_texty_nejsou_ve_zdroji_ani_katalogu_2026_10_02`

**Příprava:** Text `routers/report_html.py` a hodnoty obou katalogů.

**Požadovaný assert contract:** Zdroj nemá sedm vybraných textů a katalogy sedm vybraných fragmentů.

**Meze:** Strážní kontrola textu zdroje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-27fecb970c5f661e"></a>
#### 14. Zdroj fází spánku jmenuje jen použité zdroje

**ID:** `SYMBOL-27fecb970c5f661e` · **Funkce:** `306–326` · **Původní název:** `test_spanek_faze_zdroj_vsechny_pouzite_2026_10_02`

**Příprava:** Tři noci (Oura a Garmin s fázemi, Health Connect bez nich); `_resolved_sleep_by_date` nahrazena vnořenou `_fake`. Volá [`calc_sleep_phases`](../backend/report-spanek-bb.md#symbol-96d44ebc4d7763c1).

**Požadovaný assert contract:** `nights_with_phases` je 2, `sources` `["garmin", "oura"]` a popisky nemají Health Connect. Český render má větu o 2 nocích (potřeba ≥ 3) se zdrojem a do 200 znaků za ní „Garmin“; anglický odpovídající větu.

**Meze:** Pořadí zdrojů je abecední; zda je to pravidlo produkce, se zde nedokládá. Vazba: [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md).

<a id="symbol-044d473be2756f71"></a>
#### 15. Spánek bez fází vypíše zdroj noci

**ID:** `SYMBOL-044d473be2756f71` · **Funkce:** `329–337` · **Původní název:** `test_spanek_bez_faz_vypise_zdroj_noci_2026_10_02`

**Příprava:** Jedna noc Health Connect bez fází; vnořená `_fake`.

**Požadovaný assert contract:** `nights_with_phases` je 0 a `sources` `["health_connect"]`.

**Meze:** Název slibuje výpis; test ověřuje jen data, ne render. Vazba: [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md).

<a id="symbol-40d5818d56faad09"></a>
#### 16. Období reportu pro dialog podle zóny profilu

**ID:** `SYMBOL-40d5818d56faad09` · **Funkce:** `340–350` · **Původní název:** `test_obdobi_reportu_pro_dialog_ze_zony_profilu_2026_10_02`

**Příprava:** Zóna Praha, dnes 2. 10. a 27. 10. 2026, 14 dní. Volá [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) a [`export_period_payload`](../backend/report-export-tokeny-csv.md#symbol-2e1228ecf7a291a9).

**Požadovaný assert contract:** Payload je `{days: 14, timezone: Europe/Prague, date_from: 2026-09-18, date_to: 2026-10-01}`; přes změnu času 13. 10.–26. 10.

**Meze:** Dvě data. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3fc702b1f1649e39"></a>
#### 17. Endpoint `/export/period` existuje

**ID:** `SYMBOL-3fc702b1f1649e39` · **Funkce:** `353–355` · **Původní název:** `test_endpoint_obdobi_existuje_2026_10_02`

**Příprava:** Cesty `er.router.routes`.

**Požadovaný assert contract:** Mezi cestami je `/export/period`.

**Meze:** Jen registrace cesty, ne odpověď. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-b31-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_b31_2026_10_02.py` · **Umístění:** `1–355` · **Role:** registrační kořen

Registrační kořen modulu. Před importem aplikace nastaví `os.environ.setdefault` pro `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (hodnoty se neopisují). Importuje `operators` ze SQLAlchemy, katalogy textů, `routers.export_report`, `routers.report_html` a `localize_report_html` a definuje n-tice zastaralých textů `_STARE_CZ` a `_STARE_EN`. Případy jsou synchronní. Na disku má soubor konce řádků CRLF; obsah se porovnává po normalizaci.

<a id="symbol-1e985ffe393ae6c6"></a>
#### `_fake_cgm`

**ID:** `SYMBOL-1e985ffe393ae6c6` · **Umístění:** `60–64` · **Role:** pomocná definice

Atrapa CGM souhrnu se zadaným TIR a pevnými dalšími metrikami. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 1, 2).

<a id="symbol-79884a5a10b4bc61"></a>
#### `_snap`

**ID:** `SYMBOL-79884a5a10b4bc61` · **Umístění:** `67–68` · **Role:** pomocná definice

Atrapa snapshotu s datem, metrikami a délkou období. Podle výskytu jména ve zdroji ho používá 4 z 17 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-e4283361c2e5a13a"></a>
#### `_render`

**ID:** `SYMBOL-e4283361c2e5a13a` · **Umístění:** `71–88` · **Role:** pomocná definice

Vykreslí report pro 30 dní přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) se standardním cílem a dalšími poli `advanced` z argumentů. Podle výskytu jména ve zdroji ho používá 5 z 17 případů modulu (č. 7, 9, 10, 12, 14).

<a id="symbol-cbd30e41c2df19f1"></a>
#### `_bp_rows`

**ID:** `SYMBOL-cbd30e41c2df19f1` · **Umístění:** `91–99` · **Role:** pomocná definice

Vrátí `n` denních měření tlaku; první polovina se systolou `sys_first`, druhá `sys_second`, diastola 78 a puls 70. Podle výskytu jména ve zdroji ho používá 4 z 17 případů modulu (č. 7, 8, 9, 10).

## Dohledatelnost vnořených funkcí

Vnořené funkce a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-cd5e21e39b4911a8"></a>`SYMBOL-cd5e21e39b4911a8` · 433 (zmrazeno 427) | `_Sess.execute.lambda#1`, metoda `all` výsledku | [helper `_Sess.execute`](#symbol-b8c6a86f5d82787b) | Vrátí kopii řádků atrapy jako seznam. |
| <a id="symbol-dc8d1bc953ac11a7"></a>`SYMBOL-dc8d1bc953ac11a7` · 447 (zmrazeno 441) | `test_so01_granted_z_cache_se_po_awaitu_overi_znovu.lambda#1`, náhrada `database.AsyncSessionLocal` | [případ 1.20 `test_so01_granted_z_cache_se_po_awaitu_overi_znovu`](#symbol-a1f40d20ecbe08d1) | Vrátí atrapu `_Sess`, která při dotazu odvolá souhlas A a vrátí řádek B se stavem `revoked`. |
| <a id="symbol-92cfe9a2fca27ff5"></a>`SYMBOL-92cfe9a2fca27ff5` · 447 (zmrazeno 441) | `test_so01_granted_z_cache_se_po_awaitu_overi_znovu.lambda#1.lambda#1`, zpětné volání `on_execute` | [vnořený objekt případu 1.20 `test_so01_granted_z_cache_se_po_awaitu_overi_znovu.lambda#1`](#symbol-dc8d1bc953ac11a7) | Zavolá `lt.on_consent_revoked(a)`. |
| <a id="symbol-92df2173d4a366ca"></a>`SYMBOL-92df2173d4a366ca` · 462 (zmrazeno 456) | `test_so01_bez_odvolani_granted_z_cache_zustava.lambda#1`, náhrada `database.AsyncSessionLocal` | [případ 1.21 `test_so01_bez_odvolani_granted_z_cache_zustava`](#symbol-319e607f65bd662d) | Vrátí atrapu `_Sess` bez zpětného volání s řádkem B `granted`. |
| <a id="symbol-2afb009386cdd8c2"></a>`SYMBOL-2afb009386cdd8c2` · 481–493 (zmrazeno 475–487) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess`, atrapa session zápisu | [případ 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem`](#symbol-6580e8ced1178152) | Asynchronní kontextový správce, který při otevření odvolá souhlas uživatele. |
| <a id="symbol-00aa65ca8cd360a5"></a>`SYMBOL-00aa65ca8cd360a5` · 482–484 (zmrazeno 476–478) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess.__aenter__`, otevření session | [vnořený objekt případu 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess`](#symbol-2afb009386cdd8c2) | Zavolá `lt.on_consent_revoked(uid)` a vrátí sebe. |
| <a id="symbol-9d84a51daafc91b9"></a>`SYMBOL-9d84a51daafc91b9` · 486–487 (zmrazeno 480–481) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess.__aexit__`, zavření session | [vnořený objekt případu 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess`](#symbol-2afb009386cdd8c2) | Vrátí `False`. |
| <a id="symbol-1c774390cff04c21"></a>`SYMBOL-1c774390cff04c21` · 489–490 (zmrazeno 483–484) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess.commit`, commit | [vnořený objekt případu 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess`](#symbol-2afb009386cdd8c2) | Nic nedělá. |
| <a id="symbol-155f3efc56db6824"></a>`SYMBOL-155f3efc56db6824` · 492–493 (zmrazeno 486–487) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess.rollback`, rollback | [vnořený objekt případu 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem._WSess`](#symbol-2afb009386cdd8c2) | Nic nedělá. |
| <a id="symbol-cddca45bb9d0a355"></a>`SYMBOL-cddca45bb9d0a355` · 495–501 (zmrazeno 489–495) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._Repo`, náhrada `AppErrorLogRepository` | [případ 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem`](#symbol-6580e8ced1178152) | Atrapa repozitáře chyb. |
| <a id="symbol-5852b6983fece861"></a>`SYMBOL-5852b6983fece861` · 496–497 (zmrazeno 490–491) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._Repo.__init__`, konstruktor | [vnořený objekt případu 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem._Repo`](#symbol-cddca45bb9d0a355) | Argument `db` ignoruje. |
| <a id="symbol-90242233e4ccf1b8"></a>`SYMBOL-90242233e4ccf1b8` · 499–501 (zmrazeno 493–495) | `test_so01_flush_prefiltruje_tesne_pred_zapisem._Repo.upsert_system_rows`, zápis řádků | [vnořený objekt případu 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem._Repo`](#symbol-cddca45bb9d0a355) | Uloží řádky do slovníku `zapsano` a vrátí jejich počet. |
| <a id="symbol-7e7d3c050d6a9450"></a>`SYMBOL-7e7d3c050d6a9450` · 503 (zmrazeno 497) | `test_so01_flush_prefiltruje_tesne_pred_zapisem.lambda#1`, náhrada `database.AsyncSessionLocal` | [případ 1.22 `test_so01_flush_prefiltruje_tesne_pred_zapisem`](#symbol-6580e8ced1178152) | Vrátí novou atrapu `_WSess`. |
| <a id="symbol-5e9c08d375c2a01a"></a>`SYMBOL-5e9c08d375c2a01a` · 528–529 (zmrazeno 522–523) | `test_so01_revoke_smaze_pamet_souhlasu_znovu_po_commitu._no_active`, náhrada `ConsentService._active_version` | [případ 1.23 `test_so01_revoke_smaze_pamet_souhlasu_znovu_po_commitu`](#symbol-6df20c0d76c4f8cd) | Asynchronně vrátí `None`. |
| <a id="symbol-957a338435d91d95"></a>`SYMBOL-957a338435d91d95` · 536–541 (zmrazeno 530–535) | `test_so01_revoke_smaze_pamet_souhlasu_znovu_po_commitu._purge_a_souběžny_flush`, obal `purge_diagnostics_for_user` | [případ 1.23 `test_so01_revoke_smaze_pamet_souhlasu_znovu_po_commitu`](#symbol-6df20c0d76c4f8cd) | Zavolá původní mazání, pak uloží do paměti „udělený“ s aktuální generací, asercí ověří úspěch uložení a vrátí výsledek mazání. |
| <a id="symbol-34eae3458137d43d"></a>`SYMBOL-34eae3458137d43d` · 590–593 (zmrazeno 584–587) | `test_so02_chyba_vyctu_adresare_se_pocita._scandir`, náhrada `os.scandir` | [případ 1.25 `test_so02_chyba_vyctu_adresare_se_pocita`](#symbol-daa8c55c17ef56ad) | Pro složku `medical_docs` vyhodí `PermissionError`, jinak volá původní `os.scandir`. |
| <a id="symbol-3ff30b8cbae23d7c"></a>`SYMBOL-3ff30b8cbae23d7c` · 647 (zmrazeno 641) | `denik.lambda#1`, náhrada `erasure_ledger.cesta_deniku` | [helper `denik`](#symbol-499af653371742a6) | Vrátí cestu deníku v `tmp_path`. |
| <a id="symbol-846bb922738dac7f"></a>`SYMBOL-846bb922738dac7f` · 683–684 (zmrazeno 677–678) | `test_so03_presun_i_mazani_selze_znacka_a_uklid._presun_nejde`, náhrada `_presun_do_kose` | [případ 1.27 `test_so03_presun_i_mazani_selze_znacka_a_uklid`](#symbol-cfae169705e585af) | Vyhodí `OSError` 18 (přesun mezi disky). |
| <a id="symbol-60ee81822560272d"></a>`SYMBOL-60ee81822560272d` · 688–691 (zmrazeno 682–685) | `test_so03_presun_i_mazani_selze_znacka_a_uklid._remove_nejde`, náhrada `os.remove` | [případ 1.27 `test_so03_presun_i_mazani_selze_znacka_a_uklid`](#symbol-cfae169705e585af) | Pro cesty ve složce uživatele vyhodí `PermissionError`, jinak volá původní `os.remove`. |
| <a id="symbol-ede7d5bfc1f8f34a"></a>`SYMBOL-ede7d5bfc1f8f34a` · 360–361 (zmrazeno 352–353) | `test_m0_bez_osobniho_exportu_bezi_dal_jako_driv._stop`, náhrada `_read_prior_split` | [případ 2.18 `test_m0_bez_osobniho_exportu_bezi_dal_jako_driv`](#symbol-44c5a18e18ddede9) | Vyhodí `_DalsiKrok`. |
| <a id="symbol-191b3ddb11fa499d"></a>`SYMBOL-191b3ddb11fa499d` · 380 (zmrazeno 372) | `test_m0_s_platnou_hlavickou_pokracuje.lambda#1`, náhrada `require_personal_export_manifest` ve skriptu | [případ 2.19 `test_m0_s_platnou_hlavickou_pokracuje`](#symbol-d53fc92647e546a4) | Zavolá skutečnou kontrolu s časem `NOW`. |
| <a id="symbol-5e150d912b84495e"></a>`SYMBOL-5e150d912b84495e` · 383–384 (zmrazeno 375–376) | `test_m0_s_platnou_hlavickou_pokracuje._stop`, náhrada `_read_prior_split` | [případ 2.19 `test_m0_s_platnou_hlavickou_pokracuje`](#symbol-d53fc92647e546a4) | Vyhodí `_DalsiKrok`. |
| <a id="symbol-f6e9f6fce01fb65c"></a>`SYMBOL-f6e9f6fce01fb65c` · 286–287 | `test_b18_4_cgm_stats_vraci_below_target_2026_10_02._targets`, náhrada `_resolve_user_targets` | [případ 5.16 `test_b18_4_cgm_stats_vraci_below_target_2026_10_02`](#symbol-55b0409921f939cb) | Asynchronně vrátí cíl 3,8–7,8. |
| <a id="symbol-2219961ac134a5f1"></a>`SYMBOL-2219961ac134a5f1` · 289–290 | `test_b18_4_cgm_stats_vraci_below_target_2026_10_02._radky`, náhrada `_cgm_radky_pro_statistiky` | [případ 5.16 `test_b18_4_cgm_stats_vraci_below_target_2026_10_02`](#symbol-55b0409921f939cb) | Asynchronně vrátí připravené řádky a prázdný seznam. |
| <a id="symbol-bf15ea048b0489b4"></a>`SYMBOL-bf15ea048b0489b4` · 136–139 | `test_cgm_stats_vazi_casem_jako_report_2026_10_02._Dt`, náhrada `datetime` v `routers.statistics` | [případ 7.7 `test_cgm_stats_vazi_casem_jako_report_2026_10_02`](#symbol-7bd3b27d22c6b95e) | Podtřída `datetime` s pevným `now`. |
| <a id="symbol-94eb140e23c4f8be"></a>`SYMBOL-94eb140e23c4f8be` · 138–139 | `test_cgm_stats_vazi_casem_jako_report_2026_10_02._Dt.now`, metoda třídy `now` | [vnořený objekt případu 7.7 `test_cgm_stats_vazi_casem_jako_report_2026_10_02._Dt`](#symbol-bf15ea048b0489b4) | Vrátí minutu po posledním čtení modelu A bez ohledu na zónu. |
| <a id="symbol-8520139e76776717"></a>`SYMBOL-8520139e76776717` · 141–142 | `test_cgm_stats_vazi_casem_jako_report_2026_10_02._targets`, náhrada `_resolve_user_targets` | [případ 7.7 `test_cgm_stats_vazi_casem_jako_report_2026_10_02`](#symbol-7bd3b27d22c6b95e) | Asynchronně vrátí cíl 3,9–10,0. |
| <a id="symbol-2eb8325f183a6ba8"></a>`SYMBOL-2eb8325f183a6ba8` · 144–145 | `test_cgm_stats_vazi_casem_jako_report_2026_10_02._radky`, náhrada `_cgm_radky_pro_statistiky` | [případ 7.7 `test_cgm_stats_vazi_casem_jako_report_2026_10_02`](#symbol-7bd3b27d22c6b95e) | Asynchronně vrátí řádky modelu A a prázdný seznam. |
| <a id="symbol-1da08fd04ffeac99"></a>`SYMBOL-1da08fd04ffeac99` · 351–352 | `test_agp_api_ma_horni_mez_2026_10_02._tz`, náhrada `resolve_user_timezone` | [případ 7.21 `test_agp_api_ma_horni_mez_2026_10_02`](#symbol-f942f4bfd7d79d1e) | Asynchronně vrátí `er.REPORT_TZ`. |
| <a id="symbol-b119ac9c219e775c"></a>`SYMBOL-b119ac9c219e775c` · 313–314 | `test_spanek_faze_zdroj_vsechny_pouzite_2026_10_02._fake`, náhrada `_resolved_sleep_by_date` | [případ 8.14 `test_spanek_faze_zdroj_vsechny_pouzite_2026_10_02`](#symbol-27fecb970c5f661e) | Asynchronně vrátí tři připravené noci. |
| <a id="symbol-6eab518b8829bf07"></a>`SYMBOL-6eab518b8829bf07` · 330–332 | `test_spanek_bez_faz_vypise_zdroj_noci_2026_10_02._fake`, náhrada `_resolved_sleep_by_date` | [případ 8.15 `test_spanek_bez_faz_vypise_zdroj_noci_2026_10_02`](#symbol-044d473be2756f71) | Asynchronně vrátí jednu noc Health Connect bez fází. |

## Rozsah důkazu

Název ani docstring testu nedokládá víc než jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „unpredictable“, „DNES SPADNE“ nebo „bez osobních údajů“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Tvrzení o produkčním chování (pořadí kontrol, obsah konstant, souběžnost, plánování úklidu, fixture) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`; u souborů, kde se od zmrazeného inventáře posunuly, je zmrazený rozsah uveden jako historie. Přiřazení všech 269 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nové symboly `_cz1` a `_ucty_exportu_z_konfigurace` mají vlastní kotvu, ale nejsou klíči C1. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Testovací hesla, e-maily, tokeny, hodnoty OAuth `state` a připojovací řetězce v modulech se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, souborový systém, HTTP klienta, Ouru ani zařízení. Fixture `backend/tests/conftest.py`, pomocné testové moduly `tests/test_report_en_p3b_2026_09_28.py` a `tests/test_agp_cgm_sources_2026_07.py`, výzkumné skripty v `backend/scripts` a soubor `ZDROJE.md` se nečetly. Produkční moduly routerů a služeb a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
