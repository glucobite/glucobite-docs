# Testy backendu: drobnosti reportu R2, váhy u výpadku, řetěz stropů, jeden worker, registrace, repozitáře a příčiny TAR a hypa

**Vlastník oblasti:** vývoj / serverové testy: drobnosti reportu pro lékaře R2 (procentní body, noci, souvislost, vykání), časové váhy u výpadku CGM, ruční zdroj náběhu, řetěz stropů dávky bez čísla, kotva jednoho workeru, registrace a ověření e-mailu, repozitáře, hraniční vstupy T2-B a dávkové párování souvislostí TAR a hypa.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_r2_drobnosti_2026_10_07.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_r2_drobnosti_2026_10_07.py` | `207ad2e2b02257864bc8d6f4f1fd53a923b212216f646a3fbd424dbd6e186a40` | 518 |
| `backend/tests/test_r5_vahy_vypadek_2026_10_03.py` | `aa59b6a972bdc377ce4568240ef88be5be667c2ce996d9563605d3daa6cfaeab` | 87 |
| `backend/tests/test_r6_nabeh_migrace_2026_10_03.py` | `915d18a47be8619dee28e40062a752cdd376ef6d05dbae7690ea0c85b36f971b` | 20 |
| `backend/tests/test_r8_retez_stropu_bez_cisla_2026_10_03.py` | `cc667dbfaa17b97c10afda05054cde0a3694ed19ba2bc616b393578c67fea969` | 50 |
| `backend/tests/test_rate_limit_jeden_worker_2026_09_23.py` | `0459e528206b23062b352f064ab168f1a2cde572af5ac699486a8b7d50506a4f` | 115 |
| `backend/tests/test_registration.py` | `ebd5329869560b7cfc11e3a890a7f2f6d03d62ce05968b0e79985f3d7d503ac4` | 130 |
| `backend/tests/test_registration_email_verification_2026_08.py` | `a07344145e24ba6a064836434fdbe98391da6ed9d1e11d32c32aa3c54dca9375` | 120 |
| `backend/tests/test_repositories.py` | `54c3d7896998ccf247adacfbc2d650cb78afa669b617331b345549d79f7bc3a3` | 278 |
| `backend/tests/test_revize_t2b_hranice_2026_09_30.py` | `aa7c8455fe1c0f3f190295ab556caac80df4b9b7569e6d5210a21cc8024800b2` | 59 |
| `backend/tests/test_root_cause_batch_2026_07.py` | `602000f4aeb228b3e301c3a5edd57235848526f7fdf2488cad4aad89434c52fd` | 344 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Jazyk reportu](../backend/jazyk-reportu.md) · [Statistická knihovna](../backend/glykemicka-knihovna.md) · [Omezení dávky a IOB](../backend/bolus-omezeni-iob.md) · [Autentizace](../backend/autentizace.md) · [Úložiště katalogu](../backend/katalog-uloziste.md) · [Souvislosti TAR](../backend/report-tar-souvislosti.md) · [Souvislosti hypa](../backend/report-hypo-souvislosti.md)

Deset serverových testových modulů z července až října 2026 hlídá drobnosti textu reportu pro lékaře (R2), časové váhy čtení CGM u výpadku, ruční zdroj nastavení pro odhad náběhu, větu a varování při řetězu stropů dávky, předpoklad jednoho workeru pro in-memory rate limiter, registraci a ověření e-mailu, vrstvu repozitářů, hraniční vstupy importu katalogu a denního souhrnu a dávkové párování souvislostí epizod nad cílem a hypoglykémií. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o reportu, registraci a úložišti

Testy nedokládají, že report, váhy, registrace ani úložiště fungují v provozu. Dokládají jen konkrétní texty a hodnoty nad syntetickými daty, falešnými session a textem souborů repa; případy modulů 6 až 9, které žádají fixture conftestu, pracují s testovací PostgreSQL. Příklady:

- [Modul 1, případ 1](#symbol-83e340075e985399): rozdíly TIR, TBR a GMI proti předchozímu období se v reportu píší v procentních bodech (`p. b.`, v angličtině `pp`), ne v procentech.
- [Modul 1, případ 10](#symbol-7addd9fa94235742): český report pro lékaře vyká; regex tvarů tykání nic nenajde ani v surovém HTML.
- [Modul 2, případ 1](#symbol-b57b232de49225a5): osamocené čtení mezi dvěma výpadky má časovou váhu 5 min, ne 15.
- [Modul 4, případ 1](#symbol-b827783e1e9323bc): při řetězu stropů G1 a G2 věta o omezení neukazuje 50,0 ani 30,0, jen výsledných 11,0 U.
- [Modul 5, případ 1](#symbol-e844672948128d18): Dockerfile spouští backend s jedním workerem, na kterém stojí in-memory rate limiter.
- [Modul 6, případ 4](#symbol-1c4d85178c9becea): registrace existujícího e-mailu vrátí stejný stav 202 a druhý účet nevznikne.
- [Modul 7, případ 1](#symbol-c6eaa33dc3d79659): veřejnou registraci nejde nastavit bez příznaku ověření e-mailu.
- [Modul 8, případ 10](#symbol-5c28a107ecb85c4c): druhé založení události jídla se stejným klíčem idempotence vrátí tentýž záznam.
- [Modul 9, případ 2](#symbol-f34d7580f2823a15): obří celé číslo v importu katalogu odmítne jen jednu položku a zbytek projde (suchý běh).
- [Modul 10, případ 1](#symbol-5aed9b1a89bf87a6): párování přes `bisect` dává pro 30 semínek stejný výsledek jako hrubá replika sémantiky SQL.
- [Modul 10, případ 18](#symbol-08c758d75ea8016d): hypo s IOB 2,5, ISF 0,85 a CGM 4,5 dvě hodiny před epizodou dostane kategorii `Overcorrection`.

Moduly 1 až 5 a 10 volají funkce přímo bez HTTP a bez práce s databází; modul 5 čte jen soubory nasazení a zdroj limiteru jako text. Modul 6 a dva případy modulu 9 volají endpointy přes HTTP klienta; modul 8 a dva případy modulu 7 volají repozitáře a službu přímo nad testovací session, zbylé případy modulů 7 a 9 konfiguraci a validaci bez DB. E-maily a hesla ze zdroje se na této stránce neopisují.

V souborech je 117 evidovaných identit: 76 terminálních test cases, 27 vlastních pomocných definic (23 definic nejvyšší úrovně včetně fixture a tříd, 4 metody tříd; pojmenované vnořené funkce ani třídy uvnitř případů nebo helperů nejsou), 4 vnořené lambdy (4 v případech, 0 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Dva současné symboly ve zmrazeném inventáři nejsou: pomocná funkce `_cislo_cs` v modulu 1 a fixture `_server_uz_ma_ucet` v modulu 6. Mají níže vlastní kotvu a popis, ale nejsou klíči C1.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, rozdíly TIR, TBR a GMI v procentních bodech, dávky a IOB v jednotkách U (u souvislostí TAR i U/10 g sacharidů), sacharidy v gramech, čas v sekundách, minutách, hodinách a dnech, tep v úderech za minutu a stres jako skóre Garminu. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost prahů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; u modulu 4 popisuje jen texty a výsledek řetězu stropů tak, jak je test požaduje.

- [CALC-REPORT-PERIOD-DELTA](../../technika/jazyk-reportu.md), [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md), [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md) a [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md) — rozdíly proti předchozímu období, jednotky zdrojů dat, název a interval korelace a interpretace kroků v reportu (modul 1).
- [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md) — řetěz stropů G1 a G2 a věta o omezení dávky (modul 4).
- [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md) — denní souhrn výživy na okraji kalendáře (modul 9).
- [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md) a [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md) — souvislosti epizod nad cílem a hypoglykémií v reportu (modul 10).

Moduly 2 a 3 kontrolují časové váhy, výpadek CGM a zdroje nastavení náběhu; karty s CALC ID pro ně nejsou, proto případy uvádějí důvod bez karty. Modul 1 má i čistě textové kontrakty katalogu a vykání bez karty. Moduly 5 až 8 a validace importu v modulu 9 kontrolují nasazení, registraci, konfiguraci, účty a repozitáře, ne výpočet. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_r2_drobnosti_2026_10_07.py`

**Zdroj:** `backend/tests/test_r2_drobnosti_2026_10_07.py`

Přílepek R2 (7. 10. 2026) hlídá drobnosti v reportu pro lékaře: R2-a rozdíly TIR, TBR a GMI proti předchozímu období v procentních bodech, R2-b jednotku nocí ve zdrojích dat a ve štítku zdroje sekce, R2-c slovo „souvislost (r)“ místo Pearsonova r a R2-d vykání v českém textu reportu. Případy renderují HTML bez DB přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad modelovými daty `_data` z testového modulu `test_r1_sanity_renderu_2026_10_06.py` (přijatá reference ani testová stránka toho modulu zatím není a modul se v tomto balíku nečetl); z téhož modulu pocházejí `_txt`, `_fold`, `_N_ANALYZY_R19` a `_POCITADLA_INV03`. Detektor češtiny [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) pochází z přijatého testového modulu `test_report_en_p3b_2026_09_28.py`. Render připravují [`_r2a_render`](#symbol-cc4092cbab6d163c), [`_r2b_render`](#symbol-cf33ea51f8905f7c), [`_r2c_bohata`](#symbol-39941d9b95d7dfbf), [`_r2c_chuda`](#symbol-29889739349010d2) a [`_r2d_bohata`](#symbol-1fa98f59021c929d), řádek srovnání čte [`_radek_srovnani`](#symbol-0b5f73ec2d57052e) a úseky [`_usek`](#symbol-ada6b052acbe3b37). Funkce [`_cislo_cs`](#novy-symbol-test-r2-drobnosti-2026-10-07-cislo-cs) (BE-4, 29. 10. 2026) je nový symbol mimo zmrazený inventář. Konstanty `NASTAVENI` (2 nastavení cílového pásma) a `LOCALES` (2 jazyky), rozdíly `_D_TIR` až `_D_TDD`, parametrizace `_R2A_PARAMS`, `_R2B_PARAMS`, `_R2C_PARAMS` a `_R2D_PARAMS`, tabulky `_R2B_TVAR`, `_R2C_MISTA` a `_R2C_RENDER`, seznamy klíčů a míst a regexy tykání nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Automatickou session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) modul nepřepisuje. Případy jsou synchronní. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-83e340075e985399"></a>
#### 1. Rozdíly TIR, TBR a GMI jsou v procentních bodech, ne v procentech

**ID:** `SYMBOL-83e340075e985399` · **Funkce:** `79–96` · **Dekorátor:** ř. 78 · **Zmrazený rozsah (historie):** `74–91` · **Původní název:** `test_r2a_tir_tbr_gmi_v_pb_ne_procenta_2026_10_07`

**Příprava:** `_R2A_PARAMS` (4 instance: obě nastavení `NASTAVENI` × `cs` a `en`); render [`_r2a_render`](#symbol-cc4092cbab6d163c) s výchozími rozdíly (TIR +2,3, TBR −1,2, GMI +0,6); řádek srovnání z [`_radek_srovnani`](#symbol-0b5f73ec2d57052e) a úseky TIR, TBR a GMI z [`_usek`](#symbol-ada6b052acbe3b37).

**Požadovaný assert contract:** Úsek TIR obsahuje `⬆ +2,3 p. b.` (v `en` `⬆ +2.3 pp`), TBR `⬇ -1,2 p. b.` a GMI `⬆ +0,6 p. b.` (v `en` s tečkou a `pp`); v žádném z těchto úseků není číslo se znaménkem a procentem (regex `[+-]\d+[.,]\d\s*%`). V `en` řádek neobsahuje `p. b.` a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nad 3 000 znaky HTML od stylu řádku srovnání vrátí prázdný seznam.

**Meze:** Docstring popisuje stav před opravou (`+2.3%`). Pomocné funkce dat a textu jsou z jiného testového modulu (viz úvod). Vazba: [CALC-REPORT-PERIOD-DELTA](../../technika/jazyk-reportu.md).

<a id="symbol-20bff9d291cfc72f"></a>
#### 2. Hypa bez jednotky a TDD v U beze změny

**ID:** `SYMBOL-20bff9d291cfc72f` · **Funkce:** `100–108` · **Dekorátor:** ř. 99 · **Zmrazený rozsah (historie):** `95–103` · **Původní název:** `test_r2a_hypa_a_tdd_beze_zmeny_2026_10_07`

**Příprava:** `_R2A_PARAMS` (4 instance: obě nastavení `NASTAVENI` × `cs` a `en`); render [`_r2a_render`](#symbol-cc4092cbab6d163c); řádek srovnání z [`_radek_srovnani`](#symbol-0b5f73ec2d57052e) a úseky Hypo a TDD z [`_usek`](#symbol-ada6b052acbe3b37).

**Požadovaný assert contract:** Úsek Hypo obsahuje `⬇ -3` bez další číslice a neobsahuje `p. b.`, `pp` ani `%`; úsek TDD obsahuje `⬆ +2,5U` (v `en` `⬆ +2.5U`) a neobsahuje `p. b.` ani `pp`.

**Meze:** Docstring: pojistka; od BE-4 (29. 10.) má TDD v češtině desetinnou čárku. Vazba: [CALC-REPORT-PERIOD-DELTA](../../technika/jazyk-reportu.md).

<a id="symbol-2b6dccf85aec688c"></a>
#### 3. Rozdíl TIR pod 0,5 se píše jako beze změny

**ID:** `SYMBOL-2b6dccf85aec688c` · **Funkce:** `112–117` · **Dekorátor:** ř. 111 · **Zmrazený rozsah (historie):** `107–112` · **Původní název:** `test_r2a_prah_0_5_beze_zmeny_2026_10_07`

**Příprava:** `_R2A_PARAMS` (4 instance: obě nastavení `NASTAVENI` × `cs` a `en`); render [`_r2a_render`](#symbol-cc4092cbab6d163c) s rozdílem TIR 0,4; řádek srovnání z [`_radek_srovnani`](#symbol-0b5f73ec2d57052e) a úsek TIR z [`_usek`](#symbol-ada6b052acbe3b37).

**Požadovaný assert contract:** Úsek TIR obsahuje `beze změny` (v `en` `→`), neobsahuje `p. b.` ani `pp` a za poslední závorkou úseku není `%`.

**Meze:** Docstring: pojistka, projde i před opravou. Kontroluje jen TIR, ne TBR a GMI. Vazba: [CALC-REPORT-PERIOD-DELTA](../../technika/jazyk-reportu.md).

<a id="symbol-ecc8045332ea08e8"></a>
#### 4. Noci ve zdrojích dat mají mezeru a tvar podle čísla

**ID:** `SYMBOL-ecc8045332ea08e8` · **Funkce:** `154–170` · **Dekorátor:** ř. 153 · **Zmrazený rozsah (historie):** `149–165` · **Původní název:** `test_r2b_noci_s_mezerou_a_tvarem_podle_cisla_2026_10_07`

**Příprava:** `_R2B_PARAMS` (12 instancí: obě nastavení × `cs` a `en` × 1, 3 a 14 nocí); render [`_r2b_render`](#symbol-cf33ea51f8905f7c) a text přes `_txt`.

**Požadovaný assert contract:** Text obsahuje řádek spánku `/ sloučeno (N tvar)` (v `en` `/ merged (N tvar)`) a štítek zdroje sekce `(zdroj: …, N tvar)` (v `en` `source`), kde tvar je podle `_R2B_TVAR` (cs: `noc`, `noci`, `nocí`; en: `night`, `nights`, `nights`); po `_fold` není číslo spojené s `noc` nebo `noč` bez mezery a v `en` není za číslem `noc` ani s mezerou.

**Meze:** Docstring popisuje stav před opravou (`(14noci)` i v angličtině). Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-2cc9e3e203f22b5b"></a>
#### 5. Jednotky dní a počtu jídel ve zdrojích beze změny

**ID:** `SYMBOL-2cc9e3e203f22b5b` · **Funkce:** `174–186` · **Dekorátor:** ř. 173 · **Zmrazený rozsah (historie):** `169–181` · **Původní název:** `test_r2b_jednotky_d_a_x_beze_zmeny_2026_10_07`

**Příprava:** `_R2A_PARAMS` (4 instance: obě nastavení `NASTAVENI` × `cs` a `en`); render [`_r2b_render`](#symbol-cf33ea51f8905f7c) se 14 nocemi.

**Požadovaný assert contract:** Text obsahuje `Dexcom (13d)`, `Garmin (11d)` a `Oura Ring (13d)` a řádek jídel `Manuální zadání (42x)` (v `en` `Manual entry (42x)`); regex nad surovým HTML za ikonou jídla najde počet 42; štítek kroků je `(zdroj: Garmin, 11 dní)` (v `en` `(source: Garmin, 11 days)`).

**Meze:** Docstring: pojistka, projde i před opravou (sanity invariant 3, řádek jídel). Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-dd407ce7252eea58"></a>
#### 6. Počítadlo invariantu 3 chytá nový tvar nocí

**ID:** `SYMBOL-dd407ce7252eea58` · **Funkce:** `190–200` · **Dekorátor:** ř. 189 · **Zmrazený rozsah (historie):** `185–195` · **Původní název:** `test_r2b_inv03_pocitadlo_chyta_novy_tvar_2026_10_07`

**Příprava:** `_R2A_PARAMS` (4 instance: obě nastavení `NASTAVENI` × `cs` a `en`); pro 1, 3 a 14 nocí render [`_r2b_render`](#symbol-cf33ea51f8905f7c), `_txt`, `_fold`, odstranění vzoru `_N_ANALYZY_R19` a hledání vzorem `_POCITADLA_INV03`.

**Požadovaný assert contract:** Mezi nalezenými čísly je počet nocí a také 13 a 11; samotné vzory `(14 noci)`, `(1 noc)`, `(3 nights)`, `(1 night)` a `(13d)` dají právě jedno číslo 14, 1, 3, 1 a 13.

**Meze:** Docstring: regex invariantu sanity testu (ten pracuje s DB) se tu zkouší bez DB nad stejným textem; samotný invariant ani DB se nespouští. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-7eb30c4e3d169420"></a>
#### 7. Report nepíše Pearson, ale souvislost (r)

**ID:** `SYMBOL-7eb30c4e3d169420` · **Funkce:** `273–284` · **Dekorátor:** ř. 272 · **Zmrazený rozsah (historie):** `268–279` · **Původní název:** `test_r2c_report_bez_pearson_2026_10_07`

**Příprava:** `_R2C_PARAMS` (8 instancí: obě nastavení × `cs` a `en` × varianty `bohata` a `chuda`); render podle varianty ze slovníku `_R2C_RENDER` ([`_r2c_bohata`](#symbol-39941d9b95d7dfbf) nebo [`_r2c_chuda`](#symbol-29889739349010d2)) a text přes `_txt` se sloučenými mezerami.

**Požadovaný assert contract:** Text neobsahuje `pearson` bez ohledu na velikost písmen a obsahuje každý očekávaný text z `_R2C_MISTA` pro danou variantu a jazyk (bohatá: metodika Oura, hluboký spánek, popis stresu a stravovací okno; chudá: stres a spánek v blocích „Co bude zobrazeno“); v `en` po `_fold` není `souvislost`.

**Meze:** Docstring vyjmenovává dřívější tvary s `Pearsonuv r`. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-d192488e2dd06264"></a>
#### 8. Korelace stravovacího okna (název: bez nového intervalu)

**ID:** `SYMBOL-d192488e2dd06264` · **Funkce:** `288–299` · **Dekorátor:** ř. 287 · **Zmrazený rozsah (historie):** `283–292` · **Původní název:** `test_r2c_stravovaci_okno_bez_noveho_intervalu_2026_10_07`

**Příprava:** `_R2A_PARAMS` (4 instance: obě nastavení `NASTAVENI` × `cs` a `en`); render [`_r2c_bohata`](#symbol-39941d9b95d7dfbf), text se sloučenými mezerami a úsek 160 znaků od kotvy `noční glykemie ` (v `en` `overnight glucose `).

**Požadovaný assert contract:** Kotva existuje a úsek odpovídá regexu `\(r\) = 0[.,]05 \(14 (dní s daty|days with data)\) — 95% interval -0[.,]49; \+0[.,]57`, tedy za počtem dní následuje 95% interval.

**Meze:** Název případu a komentář oddílu R2-c (interval u stravovacího okna zůstává v R-2, nepřidávat) odporují kódu, který interval požaduje; docstring (RUN8 B4, 5. 11. 2026) uvádí, že se interval nově přidává. Platí kód (FIND-D3-1800). Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-65f84f173b1f7341"></a>
#### 9. Nové klíče R2-c existují v češtině i angličtině

**ID:** `SYMBOL-65f84f173b1f7341` · **Funkce:** `312–322` · **Zmrazený rozsah (historie):** `305–315` · **Původní název:** `test_r2c_nove_klice_cs_en_2026_10_07`

**Příprava:** Katalogy `locales.cs` a `locales.en` (`REPORT_TEXTS`); seznamy `_R2C_KLICE` (6 klíčů) a `_R2C_STARE` (7 klíčů).

**Požadovaný assert contract:** Nový klíč je v obou katalozích; žádná z obou hodnot neobsahuje `Pearson`, česká obsahuje `ouvislost (r)`, anglická `ssociation (r)`, hodnoty se liší a anglická nemá podle [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) české výskyty; starý klíč je v obou katalozích dál.

**Meze:** Docstring: staré klíče zůstávají do úklidu po 31. 10. Katalogy se zde nečetly. Vazba: bez CALC karty (případ kontroluje text reportu nebo katalogu, ne výpočet).

<a id="symbol-7addd9fa94235742"></a>
#### 10. Český report pro lékaře vyká

**ID:** `SYMBOL-7addd9fa94235742` · **Funkce:** `428–446` · **Dekorátor:** ř. 427 · **Zmrazený rozsah (historie):** `421–439` · **Původní název:** `test_r2d_cz_report_vyka_2026_10_07`

**Příprava:** `_R2D_PARAMS["cs"]` (2 instance: obě nastavení); render [`_r2d_bohata`](#symbol-1fa98f59021c929d) v `cs`; text po `_txt`, `_fold` a sloučení mezer.

**Požadovaný assert contract:** Regex tykání `_R2D_TYKANI` v textu nic nenajde; v textu je každé ze 16 míst `_R2D_CZ_MISTA` (po `_fold`); při horní mezi 9,0 text obsahuje `Nad vasim cilem (>9,0)`; surové HTML po `unescape` a `_fold` nemá shodu se širším regexem `_R2D_TYKANI_SIRSI` a obsahuje tooltip horní meze s číslem z [`_cislo_cs`](#novy-symbol-test-r2-drobnosti-2026-10-07-cislo-cs) (desetinná čárka).

**Meze:** Docstring popisuje stav před opravou (28 výskytů tykání ve vlastním pásmu, 27 ve standardním). Rozhodnutí o vykání (T-35, 7. 10. 2026) a výjimku textů aplikace uvádí komentář oddílu R2-d. Vazba: bez CALC karty (případ kontroluje text reportu nebo katalogu, ne výpočet).

<a id="symbol-11d75b8a46d56e38"></a>
#### 11. Anglický render je beze změny a bez češtiny

**ID:** `SYMBOL-11d75b8a46d56e38` · **Funkce:** `450–463` · **Dekorátor:** ř. 449 · **Zmrazený rozsah (historie):** `443–456` · **Původní název:** `test_r2d_en_beze_zmeny_a_bez_cestiny_2026_10_07`

**Příprava:** `_R2D_PARAMS["en"]` (2 instance); render [`_r2d_bohata`](#symbol-1fa98f59021c929d) v `en`.

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nad celým HTML vrátí prázdný seznam; v textu je každé ze 16 míst `_R2D_EN_MISTA`; při horní mezi 9,0 text obsahuje `Above your target (>9.0)`; text po `_fold` a převodu na malá písmena neobsahuje žádný z vyjmenovaných českých tvarů vykání (např. `vasich`, `jste pod`, `nahlaste`).

**Meze:** Docstring: pojistka, projde i před opravou. Vazba: bez CALC karty (případ kontroluje text reportu nebo katalogu, ne výpočet).

<a id="symbol-489b7dada7350719"></a>
#### 12. Katalog textů reportu netyká

**ID:** `SYMBOL-489b7dada7350719` · **Funkce:** `490–502` · **Zmrazený rozsah (historie):** `483–495` · **Původní název:** `test_r2d_katalog_report_vyka_2026_10_07`

**Příprava:** Katalogy `locales.cs` (`REPORT_TEXTS` a `MESSAGES`) a `locales.en`; seznam `_R2D_KLICE` (33 klíčů).

**Požadovaný assert contract:** V obou českých katalozích nemá žádná hodnota klíče začínajícího `report.` po `_fold` shodu s `_R2D_TYKANI_SIRSI`; klíč seznamu má neprázdnou českou i anglickou hodnotu (z `REPORT_TEXTS`, jinak z `MESSAGES`), hodnoty se liší a anglická nemá podle [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) české výskyty.

**Meze:** Docstring: před opravou mělo tykání 33 klíčů; tolik položek má i seznam `_R2D_KLICE`. Katalogy se zde nečetly. Vazba: bez CALC karty (případ kontroluje text reportu nebo katalogu, ne výpočet).

<a id="symbol-3cd4177136d0490a"></a>
#### 13. Interpretace kroků vyká a má anglický překlad

**ID:** `SYMBOL-3cd4177136d0490a` · **Funkce:** `505–518` · **Zmrazený rozsah (historie):** `498–511` · **Původní název:** `test_r2d_interpretace_kroky_vyka_a_ma_preklad_2026_10_07`

**Příprava:** Volání [`interpretace_kroky_d32`](../backend/jazyk-reportu.md#symbol-3f75bb190555a555) s −0,5, 0,5 a 0,1; katalog `locales.cs`; [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) (import uvnitř případu).

**Požadovaný assert contract:** Pro −0,5 vrátí větu o nižší glykémii ve dnech s více kroky ve vykání (`ve vasich datech nizsi`), pro 0,5 o vyšší a pro 0,1 `Bez významné korelace`; obě věty se rovnají hodnotám klíčů `report.p3b.more_steps_lower_glucose_physical_activity` a `report.p3b.more_steps_higher_glucose_may_compensation` v `REPORT_TEXTS`; lokalizace tučně obalené nižší věty do `en` obsahuje anglickou větu `On days with more steps, glucose in your data tends to be lower (association, not cause)` v tučném obalu.

**Meze:** Případ kontroluje jen tři vstupní hodnoty; prahy funkce se zde nehodnotí. Vazba: [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r2-drobnosti-2026-10-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r2_drobnosti_2026_10_07.py` · **Umístění:** `1–518` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (přílepek R2, 7. 10. 2026) odkazuje na zadání v `docs/audit-overeni-2026-10-02/` (nečteno); oddíl odpovídá jednomu bodu R2-x a testy kromě označených pojistek měly před opravou spadnout. Importuje `html`, `re`, `pytest`, `routers.report_html` jako `rh`, `routers.export_report` jako `er`, `locales.cs` a `locales.en` a pomocné funkce dvou testových modulů (viz úvod). Deset ze třinácti případů je parametrizovaných; `pytestmark` modul nemá.

<a id="symbol-cc4092cbab6d163c"></a>
#### `_r2a_render`

**ID:** `SYMBOL-cc4092cbab6d163c` · **Umístění:** `37–53` · **Zmrazený rozsah (historie):** `32–48` · **Role:** pomocná definice

Vstupy `lo`, `hi`, `locale` a pojmenovaný `d_tir` (výchozí `_D_TIR`). Data z `_data`; do `prev_period_diff` v `advanced` doplní předchozí hodnoty jako aktuální minus rozdíl (TIR, TBR, GMI, hypa a TDD), osobní škálu TIR, definici TBR, pokrytí 95 % a období; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 1, 2, 3).

<a id="symbol-0b5f73ec2d57052e"></a>
#### `_radek_srovnani`

**ID:** `SYMBOL-0b5f73ec2d57052e` · **Umístění:** `56–63` · **Zmrazený rozsah (historie):** `51–58` · **Role:** pomocná definice

Vstup: HTML. Najde řádek srovnání s předchozím obdobím podle inline stylu (aserce, že existuje), vyřízne obalující `div`, odstraní značky, dekóduje entity a sloučí mezery. Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 1, 2, 3).

<a id="symbol-ada6b052acbe3b37"></a>
#### `_usek`

**ID:** `SYMBOL-ada6b052acbe3b37` · **Umístění:** `66–71` · **Zmrazený rozsah (historie):** `61–66` · **Role:** pomocná definice

Vstupy: řádek, počáteční text a koncový text nebo `None`. Vrátí úsek od počátečního textu po koncový, případně do konce; aserce, že oba texty existují. Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 1, 2, 3).

<a id="symbol-cf33ea51f8905f7c"></a>
#### `_r2b_render`

**ID:** `SYMBOL-cf33ea51f8905f7c` · **Umístění:** `136–146` · **Zmrazený rozsah (historie):** `131–141` · **Role:** pomocná definice

Vstupy `lo`, `hi`, `locale` a počet nocí. Data z `_data`; zdroje dat sestaví [`_build_data_sources_used`](../backend/report-zdroje-metadata.md#symbol-567b436e5747be35) (Garmin, Oura 13 dní, stres 12, kroky 11, spánek N nocí, 4 tlaky, inzulin, CGM 95 % z Dexcomu, 42 jídel, období 14 dní); aserce, že jednotka spánku v datech zůstává `noci`; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 4, 5, 6).

<a id="symbol-39941d9b95d7dfbf"></a>
#### `_r2c_bohata`

**ID:** `SYMBOL-39941d9b95d7dfbf` · **Umístění:** `214–232` · **Zmrazený rozsah (historie):** `209–227` · **Role:** pomocná definice

Vstupy `lo`, `hi`, `locale`. Data z `_data` doplněná o Oura s korelací HRV, ranní vzestup, korelaci hlubokého spánku s ranním vzestupem a stres z Garminu s 12 páry; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 8); dále deklarace modulu na ř. 267.

<a id="symbol-29889739349010d2"></a>
#### `_r2c_chuda`

**ID:** `SYMBOL-29889739349010d2` · **Umístění:** `235–241` · **Zmrazený rozsah (historie):** `230–236` · **Role:** pomocná definice

Vstupy `lo`, `hi`, `locale`. Data z `_data` s nedostupným spánkem (`sleep_cgm`) a 3 nocemi v kvalitě dat; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s bloky „Co bude zobrazeno“. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho deklarace modulu na ř. 267.

<a id="symbol-1fa98f59021c929d"></a>
#### `_r2d_bohata`

**ID:** `SYMBOL-1fa98f59021c929d` · **Umístění:** `345–379` · **Zmrazený rozsah (historie):** `338–372` · **Role:** pomocná definice

Vstupy `lo`, `hi`, `locale`. Data z `_data` doplněná o Oura (teplota, SpO2, korelace), ranní vzestup, stres, skóre Wellness, silnou korelaci spánku a kroků (`r` −0,8, interpretace z [`interpretace_kroky_d32`](../backend/jazyk-reportu.md#symbol-3f75bb190555a555)), agregace dvou jídel a degradovanou sekci Oura; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 10, 11).

<a id="novy-symbol-test-r2-drobnosti-2026-10-07-cislo-cs"></a>
#### Nový symbol mimo zmrazený inventář: `_cislo_cs`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `20–22` · **Původní název:** `_cislo_cs`

Funkce od BE-4 (29. 10. 2026; docstring: český report má desetinnou čárku, jen formát). Vstup číslo; vrátí ho s jedním desetinným místem a desetinnou čárkou. Podle výskytu jména ve zdroji ji používá jen případ [`test_r2d_cz_report_vyka_2026_10_07`](#symbol-7addd9fa94235742) pro tooltip horní meze. Symbol není ve zmrazeném inventáři a na této stránce má jen popis.

## Modul 2: `test_r5_vahy_vypadek_2026_10_03.py`

**Zdroj:** `backend/tests/test_r5_vahy_vypadek_2026_10_03.py`

Modul (R5, OPR-2, NOC-REP-04 a NOC-TEST-02, 3. 10. 2026) hlídá vážení čtení CGM časem u výpadku ve funkci [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780) a hypo epizody v [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276). Podle docstringu strana do výpadku (soused dál než 16 min) nedostane automaticky 7,5 min, ale polovinu odstupu k sousedovi na druhé straně, když ten výpadkem není, jinak polovinu typického odstupu (medián odstupů do 16 min); vždy nejvýš 7,5 min. Řady časů tvoří [`_rada`](#symbol-f5d85b0ebb209984), čtení [`_cteni`](#symbol-6e70368e719e4f16) a scénář s osamoceným čtením [`_dexcom_s_osamocenym`](#symbol-42dd27be09554c49); konstanty `UTC` a `T0` (3. 10. 2026 00:00 UTC) nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Automatickou session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) modul nepřepisuje. Případy jsou synchronní; podle docstringu bez DB (čisté funkce).

### Dohledatelné test cases

<a id="symbol-b57b232de49225a5"></a>
#### 1. Osamocené čtení Dexcomu mezi výpadky váží 5 min

**ID:** `SYMBOL-b57b232de49225a5` · **Funkce:** `48–54` · **Původní název:** `test_osamocene_cteni_dexcom_vazi_5_min_2026_10_03`

**Příprava:** Scénář [`_dexcom_s_osamocenym`](#symbol-42dd27be09554c49); váhy z [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780).

**Požadovaný assert contract:** Osamocené čtení má váhu přibližně 5,0 min (`pytest.approx`) a oba jeho sousedé také přibližně 5,0.

**Meze:** Komentář: před opravou mělo osamocené čtení váhu 15,0. Výpočet vah se zde nehodnotí. Vazba: bez CALC karty (časové váhy a výpadek popisuje [technická stránka statistické knihovny](../../technika/cgm-statistiky-knihovna.md) bez vlastní CALC identity; výpočet se zde nehodnotí).

<a id="symbol-4bd1e717981cacf7"></a>
#### 2. Osamocené nízké čtení neudělá hypo epizodu

**ID:** `SYMBOL-4bd1e717981cacf7` · **Funkce:** `57–59` · **Původní název:** `test_osamocene_cteni_neudela_hypo_epizodu_2026_10_03`

**Příprava:** Scénář [`_dexcom_s_osamocenym`](#symbol-42dd27be09554c49) převedený na čtení přes [`_cteni`](#symbol-6e70368e719e4f16).

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) vrátí prázdný seznam.

**Meze:** Komentář: před opravou vznikla 1 epizoda 15 min. Vazba: bez CALC karty (časové váhy a výpadek popisuje [technická stránka statistické knihovny](../../technika/cgm-statistiky-knihovna.md) bez vlastní CALC identity; výpočet se zde nehodnotí).

<a id="symbol-beccf79b0e6884e2"></a>
#### 3. Pravidelný Dexcom a historie Libre beze změny

**ID:** `SYMBOL-beccf79b0e6884e2` · **Funkce:** `62–69` · **Původní název:** `test_pravidelny_dexcom_a_historie_libre_beze_zmeny_2026_10_03`

**Příprava:** 10 h čtení po 5 min (Dexcom) a 10 h po 15 min (Libre) z [`_rada`](#symbol-f5d85b0ebb209984); váhy z [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780).

**Požadovaný assert contract:** U Dexcomu má první a poslední čtení váhu 10,0 a ostatní přibližně 5,0; u Libre má každé čtení přibližně 15,0.

**Meze:** Docstring: pojistka beze změny. Vazba: bez CALC karty (časové váhy a výpadek popisuje [technická stránka statistické knihovny](../../technika/cgm-statistiky-knihovna.md) bez vlastní CALC identity; výpočet se zde nehodnotí).

<a id="symbol-70d75d3aa99d7846"></a>
#### 4. Libre před výpadkem dál započte 7,5 min do mezery

**ID:** `SYMBOL-70d75d3aa99d7846` · **Funkce:** `72–77` · **Původní název:** `test_libre_pred_vypadkem_dal_7_5_min_do_mezery_2026_10_03`

**Příprava:** Libre po 15 min 2 h, výpadek 2 h a další 2 h po 15 min ([`_rada`](#symbol-f5d85b0ebb209984)).

**Požadovaný assert contract:** Poslední čtení před výpadkem i první po něm mají váhu přibližně 15,0.

**Meze:** Komentář: 7,5 min zpět a 7,5 min do mezery. Vazba: bez CALC karty (časové váhy a výpadek popisuje [technická stránka statistické knihovny](../../technika/cgm-statistiky-knihovna.md) bez vlastní CALC identity; výpočet se zde nehodnotí).

<a id="symbol-8c8be98064bab35c"></a>
#### 5. Bez odstupu do 16 min platí typicky 7,5 min

**ID:** `SYMBOL-8c8be98064bab35c` · **Funkce:** `80–82` · **Původní název:** `test_bez_odstupu_do_16_min_typicky_je_7_5_2026_10_03`

**Příprava:** Dvě čtení hodinu od sebe.

**Požadovaný assert contract:** [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780) vrátí přesně `[15.0, 15.0]`.

**Meze:** Komentář: bez typického odstupu platí 7,5 min jako dřív. Vazba: bez CALC karty (časové váhy a výpadek popisuje [technická stránka statistické knihovny](../../technika/cgm-statistiky-knihovna.md) bez vlastní CALC identity; výpočet se zde nehodnotí).

<a id="symbol-3223fe76de583349"></a>
#### 6. Konstanta výpadku je jedna

**ID:** `SYMBOL-3223fe76de583349` · **Funkce:** `85–87` · **Původní název:** `test_jedna_konstanta_vypadku_2026_10_03`

**Příprava:** Konstanty `VYPADEK_MIN` v `services.glucose_stats` a `services.cgm_epizody`.

**Požadovaný assert contract:** `VYPADEK_MIN` statistické knihovny je 16,0 a konstanta v `cgm_epizody` je tentýž objekt (`is`).

**Meze:** Kontroluje identitu objektu, ne použití konstanty ve výpočtu. Vazba: bez CALC karty (časové váhy a výpadek popisuje [technická stránka statistické knihovny](../../technika/cgm-statistiky-knihovna.md) bez vlastní CALC identity; výpočet se zde nehodnotí).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r5-vahy-vypadek-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r5_vahy_vypadek_2026_10_03.py` · **Umístění:** `1–87` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává scénář, který měl před opravou spadnout (osamocené čtení Dexcomu s váhou 15 min a jednou hypo epizodou), a pojistky beze změny. Importuje `datetime`, `SimpleNamespace`, `pytest`, `services.cgm_epizody` a `services.glucose_stats` jako `gs`. Nemá `pytestmark` ani parametrizaci.

<a id="symbol-f5d85b0ebb209984"></a>
#### `_rada`

**ID:** `SYMBOL-f5d85b0ebb209984` · **Umístění:** `30–31` · **Role:** pomocná definice

Vstupy začátek, počet minut a krok. Vrátí seznam časů od začátku po kroku, bez horní meze. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 3, 4); dále helper [`_dexcom_s_osamocenym`](#symbol-42dd27be09554c49).

<a id="symbol-6e70368e719e4f16"></a>
#### `_cteni`

**ID:** `SYMBOL-6e70368e719e4f16` · **Umístění:** `34–35` · **Role:** pomocná definice

Vstupy časy a hodnoty. Vrátí `SimpleNamespace` s `timestamp` a `value` po dvojicích. Podle výskytu jména ve zdroji ho používá 1 ze 6 případů modulu (č. 2).

<a id="symbol-42dd27be09554c49"></a>
#### `_dexcom_s_osamocenym`

**ID:** `SYMBOL-42dd27be09554c49` · **Umístění:** `38–45` · **Role:** pomocná definice

Bez vstupu. Vrátí časy, hodnoty a index osamoceného čtení: 2 h po 5 min od `T0` s hodnotou 6,0, čtení 3,4 v 02:25 (30 min po posledním) a další 2 h po 5 min od 02:55 s hodnotou 6,0. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

## Modul 3: `test_r6_nabeh_migrace_2026_10_03.py`

**Zdroj:** `backend/tests/test_r6_nabeh_migrace_2026_10_03.py`

Modul (R6, OPR-2, NOC-B30.2-01, 3. 10. 2026) hlídá, že zdroj nastavení `migrace` se u odhadu doby náběhu bere jako ruční nastavení. Kontroluje množinu `RUCNI_ZDROJE` v `services.iob_nabeh` ([reference odhadu náběhu](../backend/iob-nabeh.md); konstanta tam nemá vlastní kotvu a zde se nečetla). Docstring: hodnoty z doby před B7 si uživatel zvolil sám, šablony `vychozi_v1` a `sablona` zůstávají ne ruční; bez DB. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Automatickou session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) modul nepřepisuje. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-03cfe2f1e160b453"></a>
#### 1. Zdroj migrace je ruční nastavení

**ID:** `SYMBOL-03cfe2f1e160b453` · **Funkce:** `13–14` · **Původní název:** `test_migrace_je_rucni_nastaveni_2026_10_03`

**Příprava:** Import `services.iob_nabeh` jako `nab`.

**Požadovaný assert contract:** Řetězec `migrace` je prvkem `nab.RUCNI_ZDROJE`.

**Meze:** Kontroluje jen členství v množině, ne výpočet náběhu. Vazba: bez CALC karty (případ kontroluje množinu zdrojů nastavení, ne výpočet).

<a id="symbol-a3bfd72c04ac127b"></a>
#### 2. Šablony nejsou ruční nastavení

**ID:** `SYMBOL-a3bfd72c04ac127b` · **Funkce:** `17–20` · **Původní název:** `test_sablony_nejsou_rucni_2026_10_03`

**Příprava:** Import `services.iob_nabeh` jako `nab`.

**Požadovaný assert contract:** `vychozi_v1` ani `sablona` v `RUCNI_ZDROJE` nejsou a dvojice `uzivatel` a `spravce` je její podmnožinou.

**Meze:** Kontroluje jen členství v množině, ne výpočet náběhu. Vazba: bez CALC karty (případ kontroluje množinu zdrojů nastavení, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r6-nabeh-migrace-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r6_nabeh_migrace_2026_10_03.py` · **Umístění:** `1–20` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje stav před opravou (`rucni_nastaveni` false u zdroje `migrace`). Importuje jen `services.iob_nabeh` jako `nab`. Nemá `pytestmark` ani parametrizaci.

## Modul 4: `test_r8_retez_stropu_bez_cisla_2026_10_03.py`

**Zdroj:** `backend/tests/test_r8_retez_stropu_bez_cisla_2026_10_03.py`

Modul (R8, OPR-2, K1 z kontroly OPR-1, 3. 10. 2026) hlídá, že při řetězu stropů G1 (strop k jídlu) a G2 (strop aktivního inzulinu) věta o omezení dávky ani varování neukazují číslo před stropy. Modelová situace podle docstringu: výpočet 50 U, G1 30 U, IOB 5 a TDD 40, výsledek 11,0 U. Řetěz sestaví [`_retez`](#symbol-68e9f60a33d2976c) přes [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) a [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6). Výpočet dávky a stropů se zde nehodnotí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Automatickou session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) modul nepřepisuje. Případy jsou synchronní; podle docstringu bez DB. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-b827783e1e9323bc"></a>
#### 1. Věta při řetězu G1 a G2 je bez čísla před stropy

**ID:** `SYMBOL-b827783e1e9323bc` · **Funkce:** `31–36` · **Původní název:** `test_g1_g2_veta_bez_cisla_pred_stropy_2026_10_03`

**Příprava:** [`_retez`](#symbol-68e9f60a33d2976c) s výchozím IOB 5,0 a stropem 30,0.

**Požadovaný assert contract:** Výsledná dávka je 11,0; text věty obsahuje `11,0 U` a neobsahuje `50,0` ani `30,0`; původní dávka v payloadu (`original_dose`) je 50,0.

**Meze:** Komentáře: dávka a payload pro tlačítko jsou beze změny. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-f5855354b3621f1f"></a>
#### 2. Varování při řetězu G1 a G2 je bez čísla maxima

**ID:** `SYMBOL-f5855354b3621f1f` · **Funkce:** `39–42` · **Původní název:** `test_g1_g2_warnings_bez_max_cisla_2026_10_03`

**Příprava:** [`_retez`](#symbol-68e9f60a33d2976c) s výchozími hodnotami.

**Požadovaný assert contract:** Žádné varování neobsahuje `max 30,0` a aspoň jedno obsahuje `strop velikosti dávky`.

**Meze:** Docstring popisuje varování před opravou s číslem maxima. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-c0b6b45b8f4804b9"></a>
#### 3. Samotný strop G1 dál ukazuje čísla

**ID:** `SYMBOL-c0b6b45b8f4804b9` · **Funkce:** `45–50` · **Původní název:** `test_samotny_g1_dal_s_cislem_2026_10_03`

**Příprava:** [`_retez`](#symbol-68e9f60a33d2976c) s IOB 0,0 (podle komentáře G2 nezasáhne).

**Požadovaný assert contract:** Dávka je 30,0; text obsahuje `50,0 U` i `30,0 U`; aspoň jedno varování obsahuje `max 30,0`.

**Meze:** Komentář případu uvádí očekávanou větu s desetinnou tečkou (`sražena z 50.0 U na 30.0 U`), kód požaduje desetinnou čárku (`50,0 U`, `30,0 U`). Platí kód (FIND-D3-1801). Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r8-retez-stropu-bez-cisla-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r8_retez_stropu_bez_cisla_2026_10_03.py` · **Umístění:** `1–50` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje modelovou situaci, stav před opravou (věta „sražena z … na …“ a varování s číslem maxima) a pojistky (dávka 11,0 U, samotný G1 s číslem, samotný G2 beze změny). Importuje `services.bolus_calculator_service` jako `bcs`. Nemá `pytestmark` ani parametrizaci.

<a id="symbol-68e9f60a33d2976c"></a>
#### `_retez`

**ID:** `SYMBOL-68e9f60a33d2976c` · **Umístění:** `18–28` · **Role:** pomocná definice

Vstupy `current_iob` (výchozí 5,0) a `cap` (výchozí 30,0). Zavolá [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) s dávkou 50,0, relativním stropem `cap`, popiskem stropu, CGM 8,0, daným IOB, TDD 40,0, prázdnými guardraily, `locale` `cs` a seznamy varování a limitů; potom [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6) s původní dávkou 50,0 a výsledkem. Vrátí výslednou dávku, varování, payload a text. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

## Modul 5: `test_rate_limit_jeden_worker_2026_09_23.py`

**Zdroj:** `backend/tests/test_rate_limit_jeden_worker_2026_09_23.py`

Kotva z 23. 9. 2026: in-memory rate limiter (kbelíky `_buckets` v `middleware/rate_limit.py`, viz [základní bezpečnosti backendu](../backend/bezpecnost-zaklad.md)) platí jen při jednom workeru. Docstring popisuje měření v repu (Dockerfile s `--workers 1`, compose se `container_name` bez replik, žádný `gunicorn` ani `WEB_CONCURRENCY`), rozhodnutí kód neměnit a postup při pádu testu (neměnit číslo v testu, doplnit `limit_req` v nginxu). Cesty `_DOCKERFILE` a `_RATE_LIMIT` odvozené od kořene repa nemají vlastní identitu; soubory Compose od commitu `700456a50` (19. 11. 2026) vrací pomocná funkce [`compose_s_mountem`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-361c8ee05aaa38df) (v úplném repozitáři produkční soubor i veřejný vzor, ve veřejném kódu vzor). Případy čtou soubory jako text, Dockerfile přes [`_dockerfile`](#symbol-11922729fd8ca9c1). Vlastní session fixture [`setup_schema`](#symbol-5f1e17d8b4d9ec8a) přepisuje automatickou fixture conftestu, takže se schéma DB nezakládá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Nové testy veřejného souboru mají karty „Nový symbol mimo zmrazený inventář“.

### Dohledatelné test cases

<a id="symbol-e844672948128d18"></a>
#### 1. Backend se spouští s jedním workerem

**ID:** `SYMBOL-e844672948128d18` · **Funkce:** `61–74` · **Původní název:** `test_backend_se_spousti_s_jednim_workerem`

**Příprava:** Text Dockerfile z [`_dockerfile`](#symbol-11922729fd8ca9c1).

**Požadovaný assert contract:** Regex najde argument `--workers` s číslem v uvozovkách (jinak aserce se zprávou o chybějícím explicitním počtu) a číslo je 1 (jinak zpráva s postupem přes `limit_req`).

**Meze:** Kontrola je textová; počet procesů běžícího kontejneru se neověřuje. Vazba: bez CALC karty (případ kontroluje text souborů nasazení a zdroje, ne výpočet).

<a id="symbol-4e3f64921d18313e"></a>
#### 2. Není druhý spouštěcí mechanismus

**ID:** `SYMBOL-4e3f64921d18313e` · **Funkce:** `77–81` · **Původní název:** `test_neni_druhy_spousteci_mechanismus`

**Příprava:** Text Dockerfile z [`_dockerfile`](#symbol-11922729fd8ca9c1).

**Požadovaný assert contract:** Text neobsahuje `gunicorn` ani `WEB_CONCURRENCY`.

**Meze:** Prohledává jen Dockerfile; docstring modulu mluví o celém repu. Vazba: bez CALC karty (případ kontroluje text souborů nasazení a zdroje, ne výpočet).

<a id="symbol-6fc1e914e2280866"></a>
#### 3. Backend běží v jediné instanci

**ID:** `SYMBOL-6fc1e914e2280866` · **Funkce:** `94–102` · **Dekorátor:** ř. 92–93 · **Původní název:** `test_backend_bezi_v_jedine_instanci`

**Příprava:** Parametrizace `compose_cesta`: text každého souboru Compose z [`compose_s_mountem`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-361c8ee05aaa38df) (v úplném repozitáři produkční `docker/docker-compose.yml` i vzor `deploy/docker-compose.example.yml`, ve veřejném kódu jen vzor).

**Požadovaný assert contract:** Žádný soubor neobsahuje `replicas`; produkční soubor navíc obsahuje `container_name: glucobite` (vzor ho podle docstringu nemá).

**Meze:** Docstring zmiňuje i `scale`; to případ nekontroluje. Vazba: bez CALC karty (případ kontroluje text souborů nasazení a zdroje, ne výpočet).

<a id="symbol-086b00d547554986"></a>
#### 4. Omezení je v kódu pojmenované

**ID:** `SYMBOL-086b00d547554986` · **Funkce:** `105–110` · **Původní název:** `test_omezeni_je_v_kodu_POJMENOVANE`

**Příprava:** Text `backend/middleware/rate_limit.py`.

**Požadovaný assert contract:** Text obsahuje `IN-MEMORY, SINGLE-PROCESS`, `limit_req` a jméno tohoto testového modulu.

**Meze:** Kontroluje jen přítomnost textu v produkčním zdroji (zde nečteném), ne chování limiteru. Docstring modulu odkazuje na konkrétní řádek limiteru; ten se zde neověřuje. Vazba: bez CALC karty (případ kontroluje text souborů nasazení a zdroje, ne výpočet).

<a id="novy-symbol-test-rate-limit-jeden-worker-2026-09-23-test-compose-soubory-v-repu-2026-11-19"></a>
#### Nový symbol mimo zmrazený inventář: Mezi soubory Compose je vždy vzor a v úplném repozitáři i produkce

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `84–89` · **Původní název:** `test_compose_soubory_v_repu_2026_11_19`

**Příprava:** Seznam souborů Compose z [`compose_s_mountem`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-361c8ee05aaa38df).

**Požadovaný assert contract:** Seznam obsahuje veřejný vzor `COMPOSE_VZOR`; v úplném repozitáři autora (`SOUKROME_REPO`) obsahuje i produkční `COMPOSE_PRODUKCE`.

**Meze:** Podle docstringu měřidlo pro případ 3, aby parametrizace tiše nic nevynechala. Přidal ho commit `700456a50` (19. 11. 2026). Nový případ mimo zmrazený inventář, není klíčem C1. Vazba: bez CALC karty (případ kontroluje text souborů nasazení a zdroje, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-rate-limit-jeden-worker-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_rate_limit_jeden_worker_2026_09_23.py` · **Umístění:** `1–115` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (kotva, 23. 9. 2026) uvádí, že modul nepotřebuje databázi ani běžící aplikaci a čte repo. Importuje `re`, `Path`, `pytest` a pomocný modul `tests._cesty_repa` (alias `cr`). Nemá `pytestmark`; případ 3 je parametrizovaný přes soubory Compose. Za kódem jsou tři řádky komentáře (výplň konce souboru kvůli OneDrive).

<a id="symbol-5f1e17d8b4d9ec8a"></a>
#### `setup_schema`

**ID:** `SYMBOL-5f1e17d8b4d9ec8a` · **Umístění:** `52–54` · **Role:** pomocná definice

Session fixture (rozsah `session`) bez těla, jen předá řízení (`yield`); stejným jménem přepisuje automatickou session fixture conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), takže se schéma testovací DB nezakládá. Docstring: modul nepotřebuje PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-11922729fd8ca9c1"></a>
#### `_dockerfile`

**ID:** `SYMBOL-11922729fd8ca9c1` · **Umístění:** `57–58` · **Role:** pomocná definice

Bez vstupu; vrátí text `docker/Dockerfile` v UTF-8. Podle výskytu jména ve zdroji ho používají 2 ze 4 případů modulu (č. 1, 2).

## Modul 6: `test_registration.py`

**Zdroj:** `backend/tests/test_registration.py`

Modul (K1 severka) hlídá registraci přes HTTP klienta proti testovací DB: fail-closed příznak `enable_registration`, založení uživatele s profilem, neenumeraci a přihlášení po registraci (endpointy [`register`](../backend/autentizace.md#symbol-dcc0f100c12f9aef) a [`login`](../backend/autentizace.md#symbol-ec13ff3dc5a35d5e)). Docstring: v produkci je registrace vypnutá a testy ji zapínají přes `monkeypatch`; rate-limit kbelík se mezi testy čistí, jinak by šesté volání vrátilo 429. Kbelík čistí automatická fixture [`_reset_rate_limit`](#symbol-14956031143f746c); od VV-R1 B (28. 10. 2026) zakládá fixture [`_server_uz_ma_ucet`](#novy-symbol-test-registration-server-uz-ma-ucet) (nový symbol mimo zmrazený inventář) jeden existující účet. Konstanta `_PW` (testovací heslo) nemá vlastní identitu a hodnota se neopisuje. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-097dfc290fbe1347"></a>
#### 1. Vypnutá registrace vrátí 404

**ID:** `SYMBOL-097dfc290fbe1347` · **Funkce:** `43–54` · **Dekorátor:** ř. 42 · **Zmrazený rozsah (historie):** `27–38` · **Původní název:** `test_register_disabled_returns_404`

**Příprava:** Fixture [`_server_uz_ma_ucet`](#novy-symbol-test-registration-server-uz-ma-ucet); `monkeypatch` vypne `enable_registration` i `study_mode`; `POST /api/v1/auth/register` s testovacím e-mailem a heslem.

**Požadovaný assert contract:** Stav 404.

**Meze:** Docstring: oba příznaky se pinují, aby test nezávisel na produkčním `STUDY_MODE` (jinak 403 z větve pozvánek). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-680ce5e94ab44309"></a>
#### 2. Registrace založí izolovaného uživatele s profilem

**ID:** `SYMBOL-680ce5e94ab44309` · **Funkce:** `58–82` · **Dekorátor:** ř. 57 · **Zmrazený rozsah (historie):** `42–66` · **Původní název:** `test_register_creates_isolated_tenant`

**Příprava:** Fixture [`_server_uz_ma_ucet`](#novy-symbol-test-registration-server-uz-ma-ucet); registrace zapnutá; registrace s testovacím e-mailem, heslem, `locale` `cs` a zónou Europe/Prague.

**Požadovaný assert contract:** Stav 202; v DB je [`User`](../backend/modely.md#symbol-20f7aec47ec384c1) s tím e-mailem, který není správce, je aktivní, má `email_verified` False, `created_via` `self_signup` a jméno `user_` s vlastním ID; existuje [`UserProfile`](../backend/modely.md#symbol-79408ccad4866405) uživatele se zónou Europe/Prague.

**Meze:** Docstring mluví o atomickém založení; selhání uprostřed se netestuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-5e26bf989e668b63"></a>
#### 3. Slabé heslo vrátí 422

**ID:** `SYMBOL-5e26bf989e668b63` · **Funkce:** `86–93` · **Dekorátor:** ř. 85 · **Zmrazený rozsah (historie):** `70–77` · **Původní název:** `test_register_weak_password_422`

**Příprava:** Registrace zapnutá; registrace s krátkým heslem (hodnota se neopisuje).

**Požadovaný assert contract:** Stav 422.

**Meze:** Docstring: jednotná politika hesel; konkrétní pravidlo se zde nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-1c4d85178c9becea"></a>
#### 4. Registrace existujícího e-mailu neprozradí účet

**ID:** `SYMBOL-1c4d85178c9becea` · **Funkce:** `97–114` · **Dekorátor:** ř. 96 · **Zmrazený rozsah (historie):** `81–98` · **Původní název:** `test_register_no_enumeration`

**Příprava:** Registrace zapnutá; dvě registrace se stejným testovacím e-mailem a heslem.

**Požadovaný assert contract:** Obě odpovědi mají stav 202 a v DB je s tím e-mailem právě jeden uživatel.

**Meze:** Shodnost odpovědí kontroluje jen stavový kód, ne tělo. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-43842bcc2384e21e"></a>
#### 5. Registrovaný uživatel se přihlásí

**ID:** `SYMBOL-43842bcc2384e21e` · **Funkce:** `118–130` · **Dekorátor:** ř. 117 · **Zmrazený rozsah (historie):** `102–114` · **Původní název:** `test_registered_user_can_login`

**Příprava:** Registrace zapnutá; registrace a potom `POST /api/v1/auth/login` stejným testovacím e-mailem a heslem.

**Požadovaný assert contract:** Registrace vrátí 202, přihlášení 200 a tělo obsahuje `access_token`.

**Meze:** Docstring: automatické přihlášení po registraci záměrně není; to se netestuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-registration"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_registration.py` · **Umístění:** `1–130` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: registrace za příznakem, testy proti testovací DB z conftestu, čištění rate-limit kbelíku. Importuje `pytest`, `pytest_asyncio`, `select`, `settings` z `config` a modely `User` a `UserProfile`. Nemá `pytestmark` ani parametrizaci.

<a id="symbol-14956031143f746c"></a>
#### `_reset_rate_limit`

**ID:** `SYMBOL-14956031143f746c` · **Umístění:** `19–24` · **Zmrazený rozsah (historie):** `18–23` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) bez vstupu: importuje `middleware.rate_limit` a před i po testu vyprázdní `_buckets` (limiter popisuje [základní bezpečnosti backendu](../backend/bezpecnost-zaklad.md)). Jménem ji žádný případ nežádá; uplatní se automaticky.

<a id="novy-symbol-test-registration-server-uz-ma-ucet"></a>
#### Nový symbol mimo zmrazený inventář: `_server_uz_ma_ucet`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `28–39` · **Původní název:** `_server_uz_ma_ucet`

Asynchronní fixture (`pytest_asyncio.fixture`) od VV-R1 B (28. 10. 2026), žádá [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Docstring: na prázdném serveru je první účet správce (rozhodnutí majitele), proto testy registrace na serveru, kde účet už je, předem založí jeden existující účet. Přidá aktivního správce [`User`](../backend/modely.md#symbol-20f7aec47ec384c1) s testovacím e-mailem, jménem a otiskem hesla z [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082) (hodnoty se neopisují) a provede `flush`. Jménem ji žádají případy 1 a 2 (strojově z argumentů). Symbol není ve zmrazeném inventáři a na této stránce má jen popis.

## Modul 7: `test_registration_email_verification_2026_08.py`

**Zdroj:** `backend/tests/test_registration_email_verification_2026_08.py`

Modul z 28. 8. 2026 hlídá rozhodnutí o ověření e-mailu. Docstring: `users.email_verified` nic nevynucuje; pozvaný tester jde cestou `study_mode` a jednorázový zvací kód doručený mimo aplikaci nahrazuje ověření (účet dostane `email_verified=True`); self-signup zůstává neověřený; veřejnou registraci nejde zapnout bez `email_verification_enabled` (guard v `config.py`, jinak backend nenastartuje). Konfiguraci popisuje [životní cyklus a konfigurace backendu](../backend/zivotni-cyklus.md). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Tři případy jsou synchronní, dva asynchronní s dekorátorem `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-c6eaa33dc3d79659"></a>
#### 1. Veřejná registrace vyžaduje příznak ověření e-mailu

**ID:** `SYMBOL-c6eaa33dc3d79659` · **Funkce:** `37–48` · **Původní název:** `test_public_registration_requires_email_verification_flag`

**Příprava:** Import [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) uvnitř případu; konstrukce s prostředím `development`, `enable_registration=True`, `consent_enforced=True`, `email_verification_enabled=False` a `study_mode=False`.

**Požadovaný assert contract:** Konstrukce vyvolá výjimku a její text obsahuje `EMAIL_VERIFICATION_ENABLED`.

**Meze:** `pytest.raises(Exception)` přijme libovolný typ výjimky; rozhoduje jen text. Guard v `config.py` se zde nečetl. Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-2045be1d2119cf1c"></a>
#### 2. Režim studie s pozvánkou pojistka neblokuje

**ID:** `SYMBOL-2045be1d2119cf1c` · **Funkce:** `51–63` · **Původní název:** `test_invite_only_study_mode_is_not_blocked_by_the_guard`

**Příprava:** Import [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) uvnitř případu; konstrukce s `enable_registration=False`, `study_mode=True`, `consent_enforced=False` a `email_verification_enabled=False`.

**Požadovaný assert contract:** Konstrukce projde a `study_mode` je True.

**Meze:** Docstring: pojistka nesmí zablokovat bezpečnou cestu pozvaného testera. Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-e7b3eed28d609c31"></a>
#### 3. Ověření e-mailu je ve výchozím stavu vypnuté

**ID:** `SYMBOL-e7b3eed28d609c31` · **Funkce:** `66–70` · **Původní název:** `test_email_verification_is_off_by_default`

**Příprava:** Pole modelu [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) (import uvnitř případu).

**Požadovaný assert contract:** Výchozí hodnota pole `email_verification_enabled` je False.

**Meze:** Docstring: příznak je jen pojistka, ne tvrzení, že ověření existuje. Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-86793912e90985fc"></a>
#### 4. Registrace s pozvánkou označí e-mail za ověřený

**ID:** `SYMBOL-86793912e90985fc` · **Funkce:** `76–100` · **Dekorátor:** ř. 75 · **Původní název:** `test_study_invite_registration_marks_email_verified`

**Příprava:** `monkeypatch` zapne `study_mode`; v DB [`StudyInvite`](../backend/modely.md#symbol-b3b12ce3ddea2f50) s otiskem náhodného kódu `INV-…` z [`hash_code`](../backend/autentizace.md#symbol-1ba1fd8b76ce6b8b); požadavek (ad hoc třída `Req`) s náhodným testovacím e-mailem, heslem, kódem, zónou a `locale`; [`AuthService.register_study`](../backend/autentizace.md#symbol-12dbda9af51a2129).

**Požadovaný assert contract:** Uživatel s tím e-mailem má `created_via` `study_invite` a `email_verified` True.

**Meze:** Volá službu přímo, ne endpoint. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

<a id="symbol-fa043a5b2cee9bc6"></a>
#### 5. Self-signup nechá e-mail neověřený

**ID:** `SYMBOL-fa043a5b2cee9bc6` · **Funkce:** `104–120` · **Dekorátor:** ř. 103 · **Původní název:** `test_self_signup_leaves_email_unverified`

**Příprava:** `monkeypatch` zapne `enable_registration`; požadavek bez kódu s náhodným testovacím e-mailem a heslem; [`AuthService.register`](../backend/autentizace.md#symbol-ff19f7793adc9154).

**Požadovaný assert contract:** Uživatel má `created_via` `self_signup` a `email_verified` False.

**Meze:** Volá službu přímo, ne endpoint. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje registraci, konfiguraci nebo účet, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-registration-email-verification-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_registration_email_verification_2026_08.py` · **Umístění:** `1–120` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (nález, rozhodnutí a pojistka, 28. 8. 2026) odkazuje na shrnutí v `BACKLOG.md` (nečteno). Importuje `uuid`, `pytest`, `select` a model `User`; konfiguraci, `StudyInvite`, `AuthService` a `hash_code` importují případy uvnitř. Nemá `pytestmark` ani parametrizaci.

## Modul 8: `test_repositories.py`

**Zdroj:** `backend/tests/test_repositories.py`

Modul testuje vrstvu repozitářů nad testovací DB: `UserRepository` (produkční `repositories/user_repo.py`; přijatá reference s kotvou tohoto symbolu zatím není a zde se nečetl), [`MealCategoryRepository`](../backend/katalog-uloziste.md#symbol-9a6a5c1c4b3133e8) a [`MealEventRepository`](../backend/udalosti-jidel-sql.md#symbol-7376ca52303acbaf). Docstring: testy používají fixture `db` se savepointy. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`test_category`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-11a619401b8e5a01) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-eab7270a41243add"></a>
#### 1. Uživatel se najde podle e-mailu

**ID:** `SYMBOL-eab7270a41243add` · **Funkce:** `21–27` · **Dekorátor:** ř. 20 · **Původní název:** `test_user_repo_get_by_email_found`

**Příprava:** `UserRepository` nad session `db`; `get_by_email` s e-mailem uživatele z fixture `test_user`.

**Požadovaný assert contract:** Nalezený uživatel není `None` a má ID uživatele z fixture.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-4b7b7f6c23b5e610"></a>
#### 2. Neznámý e-mail vrátí None

**ID:** `SYMBOL-4b7b7f6c23b5e610` · **Funkce:** `31–36` · **Dekorátor:** ř. 30 · **Původní název:** `test_user_repo_get_by_email_not_found`

**Příprava:** `UserRepository`; `get_by_email` se syntetickou neexistující adresou (hodnota se neopisuje).

**Požadovaný assert contract:** Výsledek je `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-569d4939f4879b6b"></a>
#### 3. Repozitář založí uživatele

**ID:** `SYMBOL-569d4939f4879b6b` · **Funkce:** `40–53` · **Dekorátor:** ř. 39 · **Původní název:** `test_user_repo_create`

**Příprava:** `UserRepository`; `create` s náhodným e-mailem a jménem, otiskem testovacího hesla z [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082) a `is_admin=False`.

**Požadovaný assert contract:** Uživatel má ID, zadaný e-mail a `is_admin` False.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-5c8ffd066df56b6c"></a>
#### 4. Uživatel se najde podle ID

**ID:** `SYMBOL-5c8ffd066df56b6c` · **Funkce:** `57–63` · **Dekorátor:** ř. 56 · **Původní název:** `test_user_repo_get_by_id`

**Příprava:** `UserRepository`; `get_by_id` s ID uživatele z fixture `test_user`.

**Požadovaný assert contract:** Nalezený uživatel má e-mail uživatele z fixture.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-3647b5fc603e316a"></a>
#### 5. Výpis aktivních kategorií vynechá neaktivní

**ID:** `SYMBOL-3647b5fc603e316a` · **Funkce:** `69–87` · **Dekorátor:** ř. 68 · **Původní název:** `test_meal_category_repo_list_active_returns_only_active`

**Příprava:** [`MealCategoryRepository`](../backend/katalog-uloziste.md#symbol-9a6a5c1c4b3133e8); [`create`](../backend/katalog-uloziste.md#symbol-b5804224cba7c591) kategorie `Inactive Category` a její [`soft_delete`](../backend/katalog-uloziste.md#symbol-4b919bdc7970f020); [`list_active`](../backend/katalog-uloziste.md#symbol-9decce2822f12844) uživatele.

**Požadovaný assert contract:** Mezi aktivními je kategorie z fixture `test_category` a smazaná kategorie mezi nimi není.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-f71df94bf4132c47"></a>
#### 6. Kategorie se najde podle normalizovaného jména

**ID:** `SYMBOL-f71df94bf4132c47` · **Funkce:** `91–101` · **Dekorátor:** ř. 90 · **Původní název:** `test_meal_category_repo_get_by_name_normalized`

**Příprava:** [`get_by_name_normalized`](../backend/katalog-uloziste.md#symbol-5111fe606af2a9f8) s normalizovaným jménem kategorie z fixture `test_category` a ID uživatele.

**Požadovaný assert contract:** Najde se kategorie z fixture.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-82c91ba97612bed7"></a>
#### 7. Měkké smazání kategorie nastaví neaktivní

**ID:** `SYMBOL-82c91ba97612bed7` · **Funkce:** `105–119` · **Dekorátor:** ř. 104 · **Původní název:** `test_meal_category_repo_soft_delete`

**Příprava:** [`create`](../backend/katalog-uloziste.md#symbol-b5804224cba7c591) kategorie `Delete Me`, [`soft_delete`](../backend/katalog-uloziste.md#symbol-4b919bdc7970f020), `flush` a [`get_by_id`](../backend/katalog-uloziste.md#symbol-52360ed3a90de002).

**Požadovaný assert contract:** Kategorie se dál najde a `is_active` je False.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-52a978f354ac69b2"></a>
#### 8. Úprava kategorie uloží pole

**ID:** `SYMBOL-52a978f354ac69b2` · **Funkce:** `123–129` · **Dekorátor:** ř. 122 · **Původní název:** `test_meal_category_repo_update`

**Příprava:** [`update`](../backend/katalog-uloziste.md#symbol-bd6428ac2b5ba121) kategorie z fixture `test_category` se jménem `Nový název` a barvou.

**Požadovaný assert contract:** Vrácená kategorie má nové jméno a barvu `#6d28d9`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-bd48ed6fd4359dcb"></a>
#### 9. Repozitář založí událost jídla

**ID:** `SYMBOL-bd48ed6fd4359dcb` · **Funkce:** `135–149` · **Dekorátor:** ř. 134 · **Původní název:** `test_meal_event_repo_create`

**Příprava:** [`create`](../backend/udalosti-jidel-sql.md#symbol-ffad64a5771df165) s náhodným klíčem idempotence, jménem jídla z fixture `test_meal`, časem před 10 min, porcí 1,5 `porce` a ID jídla.

**Požadovaný assert contract:** Událost má ID a snímek jména jídla.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-5c28a107ecb85c4c"></a>
#### 10. Stejný klíč idempotence vrátí tentýž záznam

**ID:** `SYMBOL-5c28a107ecb85c4c` · **Funkce:** `153–179` · **Dekorátor:** ř. 152 · **Původní název:** `test_meal_event_repo_idempotency`

**Příprava:** Dvakrát [`create`](../backend/udalosti-jidel-sql.md#symbol-ffad64a5771df165) se stejným klíčem, jménem a časem.

**Požadovaný assert contract:** Obě volání vrátí stejné ID.

**Meze:** Docstring tvrdí i to, že se nevloží duplicitní řádek; počet řádků se v případu nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-aa126d8df5851a93"></a>
#### 11. Měkce smazaná událost se podle ID nevrací

**ID:** `SYMBOL-aa126d8df5851a93` · **Funkce:** `183–200` · **Dekorátor:** ř. 182 · **Původní název:** `test_meal_event_repo_soft_delete`

**Příprava:** Založení události přes [`create`](../backend/udalosti-jidel-sql.md#symbol-ffad64a5771df165), [`soft_delete`](../backend/udalosti-jidel-sql.md#symbol-2224b0552cefaf3c), `flush` a [`get_by_id`](../backend/udalosti-jidel-sql.md#symbol-3b0b0ed99e90016f).

**Požadovaný assert contract:** Výsledek je `None` (zpráva aserce: smazaná událost se nevrací).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-91824d5d88268ae2"></a>
#### 12. Stránkovaný výpis vrátí události uživatele

**ID:** `SYMBOL-91824d5d88268ae2` · **Funkce:** `204–229` · **Dekorátor:** ř. 203 · **Původní název:** `test_meal_event_repo_list_paginated`

**Příprava:** Dvě události (před 30 a 20 min) přes [`create`](../backend/udalosti-jidel-sql.md#symbol-ffad64a5771df165); [`list_paginated`](../backend/udalosti-jidel-sql.md#symbol-075b6991937dc27a) se stránkou 1 a velikostí 50.

**Požadovaný assert contract:** Celkový počet i počet vrácených událostí je aspoň 2.

**Meze:** Docstring mluví o vynechání smazaných událostí; žádná smazaná událost se v případu nezakládá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

<a id="symbol-cadeff7fbbd76b23"></a>
#### 13. Úklid trvale smaže jen staré smazané události

**ID:** `SYMBOL-cadeff7fbbd76b23` · **Funkce:** `233–278` · **Dekorátor:** ř. 232 · **Původní název:** `test_meal_event_repo_cleanup_deleted`

**Příprava:** Přímo v DB dvě události [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) s `deleted_at` před 91 dny a před 1 dnem; [`cleanup_deleted`](../backend/udalosti-jidel-sql.md#symbol-9b76d9176f23d2d8) s `older_than_days=90`.

**Požadovaný assert contract:** Smazána aspoň 1 událost; stará událost už v DB není (`db.get` vrátí `None`), čerstvá zůstala.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vrstvu repozitářů nad databází, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-repositories"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_repositories.py` · **Umístění:** `1–278` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: unit testy vrstvy repozitářů nad fixture `db`. Importuje `uuid`, `datetime`, `pytest`, `AsyncSession`, model `MealEvent`, tři repozitáře a `hash_password`. Nemá `pytestmark` ani parametrizaci.

## Modul 9: `test_revize_t2b_hranice_2026_09_30.py`

**Zdroj:** `backend/tests/test_revize_t2b_hranice_2026_09_30.py`

Modul z revize backendu 30. 9. 2026 hlídá hraniční vstupy endpointů T2-B. Docstring: JSON celé číslo mimo rozsah float shodilo import katalogu (500 místo odmítnutí položky s důvodem podle DK11) a datum na okraji kalendáře shodilo denní souhrn výživy (500 místo 422); odkazuje na záznam revize v `docs/tester1/zaznamy` (podle zadání neotevřeno). Konstanty `IMPORT`, `DAY` a `OBRI` (jednička se 400 nulami) nemají vlastní identitu. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-e7b6211269fb66c7"></a>
#### 1. Obří celé číslo je odmítnutí, ne výjimka

**ID:** `SYMBOL-e7b6211269fb66c7` · **Funkce:** `25–32` · **Původní název:** `test_validate_item_obri_cele_cislo_je_odmitnuti_ne_vyjimka`

**Příprava:** Pro pole `portion`, `kcal`, `carbs_g` a `portion_grams` JSON položka s obřím celým číslem v daném poli; [`validate_item`](../backend/katalog-format.md#symbol-748135b05f68f4dc) ze `schemas.meal_catalog`.

**Požadovaný assert contract:** Položka je `None` a chyba má kód `number_invalid` a pole shodné s testovaným.

**Meze:** Bez HTTP a DB; volá validaci přímo. Vazba: bez CALC karty (případ kontroluje validaci importu katalogu, ne výpočet).

<a id="symbol-f34d7580f2823a15"></a>
#### 2. Obří číslo v importu odmítne položku a zbytek projde

**ID:** `SYMBOL-f34d7580f2823a15` · **Funkce:** `35–53` · **Původní název:** `test_import_obri_cislo_odmitne_polozku_zbytek_projde`

**Příprava:** Fixture `client` a `auth_headers`; tělo importu (formát `FORMAT_ID`, verze 1) se dvěma položkami: obří `kcal` a normální jídlo; `POST /api/v1/meals/import` s `dry_run=true` (endpoint [`import_meal_catalog`](../backend/katalog-routery.md#symbol-b598e66146dd20d2)).

**Požadovaný assert contract:** Stav 200; souhrn má 1 odmítnutou a 1 založenou položku; první položka má stav `rejected`, kód `number_invalid` a pole `kcal`.

**Meze:** Suchý běh (`dry_run`), zápis do DB se neověřuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje validaci importu katalogu, ne výpočet).

<a id="symbol-034fa75a563cac01"></a>
#### 3. Denní souhrn na okraji kalendáře vrátí 422

**ID:** `SYMBOL-034fa75a563cac01` · **Funkce:** `56–59` · **Původní název:** `test_denni_souhrn_okraj_kalendare_422`

**Příprava:** Fixture `client` a `auth_headers`; `GET /api/v1/statistics/nutrition/day` s daty 9999-12-31 a 0001-01-01 (endpoint [`get_nutrition_day`](../backend/vyziva-snimky.md#symbol-e61199c36fdfb000)).

**Požadovaný assert contract:** Obě odpovědi mají stav 422.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-revize-t2b-hranice-2026-09-30"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_revize_t2b_hranice_2026_09_30.py` · **Umístění:** `1–59` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: obě díry vedly na 500 místo řádné odpovědi; testy jsou bez úloh na pozadí a bez DDL (brána G5, jeden proces). Importuje `json`, `AsyncClient` a `schemas.meal_catalog` jako `rules`. Nemá `pytestmark` ani parametrizaci.

## Modul 10: `test_root_cause_batch_2026_07.py`

**Zdroj:** `backend/tests/test_root_cause_batch_2026_07.py`

Modul (AUDIT-FIX 2026-07, kap. 2.5) podle docstringu dokládá, že nahrazení dotazů po událostech v [`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2) a [`_add_hypo_root_cause`](../backend/report-hypo-souvislosti.md#symbol-d5acc0d821c89fff) prefetchem a párováním přes `bisect` je bajtově stabilní: (1) fuzz ekvivalencí pomocníků [`_rc_nearest`](../backend/report-tar-rebound.md#symbol-8541dea2d0a3e822), [`_rc_count_between`](../backend/report-tar-rebound.md#symbol-8febc2defdf42426), [`_rc_slice_left_incl`](../backend/report-tar-rebound.md#symbol-d7a6450900448332) a [`_rc_slice_incl`](../backend/report-tar-rebound.md#symbol-76ad49d3cacb6cec) proti hrubé replice sémantiky SQL a (2) scénáři obou funkcí přes falešnou session [`FakeDb`](#symbol-9fc3eda5a614e359) (jedno pravidlo, jeden test). Blokový komentář nad oddílem TAR (B20.5, 3. 10. 2026) popisuje nové pořadí prefetch (jídla, dávky, stres, IOB; podmíněně pizza a historie U/10 g), zánik hypo dotazu a hledání jídla 0–4 h před začátkem; komentář nad oddílem hypo uvádí pořadí jídla, rapid, CGM-2h a HR. Kotva `BASE` (10. 7. 2026 00:00 UTC) nemá vlastní identitu; čas tvoří [`_ts`](#symbol-fed47f22cd8a8322) a korutiny spouští [`_run`](#symbol-d9fc5cf21b66fb60). Vlastní session fixture [`setup_schema`](#symbol-262ade7c096e5a29) přepisuje automatickou fixture conftestu; docstring uvádí i běh s `--noconftest`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní. Prahy a kategorie souvislostí se zde nehodnotí.

### Dohledatelné test cases

<a id="symbol-5aed9b1a89bf87a6"></a>
#### 1. Nejbližší řádek přes bisect se rovná hrubé replice

**ID:** `SYMBOL-5aed9b1a89bf87a6` · **Funkce:** `74–89` · **Dekorátor:** ř. 73 · **Původní název:** `test_rc_nearest_equals_bruteforce`

**Příprava:** Parametrizace `seed` 0–29 (30 instancí); generátor `Random(seed)`; 0 až 50 řádků s náhodným časem 0–2000 min z [`_ts`](#symbol-fed47f22cd8a8322) a hodnotou, seřazených; 25 cílů s náhodným posunem (i o půl minuty) a oknem 300, 450, 600 nebo 3600 s.

**Požadovaný assert contract:** [`_rc_nearest`](../backend/report-tar-rebound.md#symbol-8541dea2d0a3e822) vrátí totéž co hrubá replika: řádek v okně s nejmenším absolutním rozdílem od cíle, při shodě dřívější, bez kandidáta `None`.

**Meze:** Dvě lambdy klíčů řazení a výběru jsou vnořené callbacky případu (tabulka níže). Shoda se SQL je tvrzení docstringu; SQL se zde nespouští. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md), [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-2bba9eecd8b4e0a5"></a>
#### 2. Počet a výřezy přes bisect se rovnají hrubé replice

**ID:** `SYMBOL-2bba9eecd8b4e0a5` · **Funkce:** `93–109` · **Dekorátor:** ř. 92 · **Původní název:** `test_rc_count_and_slices_equal_bruteforce`

**Příprava:** Parametrizace `seed` 0–29 (30 instancí), generátor `Random(100 + seed)`; 0 až 60 řádků s časem z [`_ts`](#symbol-fed47f22cd8a8322); 25 náhodných oken.

**Požadovaný assert contract:** [`_rc_count_between`](../backend/report-tar-rebound.md#symbol-8febc2defdf42426) vrátí počet časů v `[lo, hi)`, [`_rc_slice_left_incl`](../backend/report-tar-rebound.md#symbol-d7a6450900448332) řádky v `[lo, hi)` a [`_rc_slice_incl`](../backend/report-tar-rebound.md#symbol-76ad49d3cacb6cec) řádky v `[lo, hi]`.

**Meze:** Lambda klíče řazení je vnořený callback případu. Shoda se SQL je tvrzení docstringu; SQL se zde nespouští. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md), [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-b56b731ef3d40dd2"></a>
#### 3. Hranice okna je včetně a při remíze vyhraje dřívější

**ID:** `SYMBOL-b56b731ef3d40dd2` · **Funkce:** `112–120` · **Původní název:** `test_rc_nearest_boundary_inclusive_and_tie`

**Příprava:** Dva řádky v 0 a 10 min ([`_ts`](#symbol-fed47f22cd8a8322)).

**Požadovaný assert contract:** Cíl 17,5 min s oknem 450 s najde řádek v 10 min; cíl 17,51 min vrátí `None`; cíl 5 min s oknem 3600 s vrátí dřívější řádek v 0 min.

**Meze:** Hranici a remízu kontroluje jen u [`_rc_nearest`](../backend/report-tar-rebound.md#symbol-8541dea2d0a3e822). Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md), [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-c791ef41ac63a59d"></a>
#### 4. Bez epizod TAR žádný dotaz

**ID:** `SYMBOL-c791ef41ac63a59d` · **Funkce:** `141–144` · **Původní název:** `test_tar_no_events_makes_no_queries`

**Příprava:** Prázdná [`FakeDb`](#symbol-9fc3eda5a614e359); [`_run`](#symbol-d9fc5cf21b66fb60) spustí [`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2) bez epizod.

**Požadovaný assert contract:** Session nedostane žádný dotaz (`calls` 0).

**Meze:** Ověřuje jen počet dotazů. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-054ceeb63063c963"></a>
#### 5. Jídlo bez dávky dá souvislost bez zapsané dávky

**ID:** `SYMBOL-054ceeb63063c963` · **Funkce:** `147–155` · **Původní název:** `test_tar_missed_bolus`

**Příprava:** Epizoda [`_tar_event`](#symbol-5ccfa488f25fd7a8) ve 12:00; [`_tar_db`](#symbol-fbe15abb4ee71f3d) s jídlem 10 min před začátkem bez dávky; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` je `Bez zapsane davky`, `souvislost.bez_davky` je True a session dostala 4 dotazy.

**Meze:** Komentář (B20.5): dřív jídlo 10 min po začátku a 5 dotazů; jídlo po začátku se nově nehledá. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-852e5008e7c8a144"></a>
#### 6. Dávka po jídle

**ID:** `SYMBOL-852e5008e7c8a144` · **Funkce:** `158–167` · **Původní název:** `test_tar_late_bolus`

**Příprava:** [`_tar_event`](#symbol-5ccfa488f25fd7a8); přes [`_tar_db`](#symbol-fbe15abb4ee71f3d) jídlo 30 min před začátkem a dávka 6,0 U o 30 min později (v okamžiku začátku); [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Davka po jidle`, `souvislost.davka_po_jidle_min` 30 a `bolus_timing_min` 30.

**Meze:** Komentář: dřívější kategorie byla pozdní bolus s údajem v textu. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-706007db9cee3d7d"></a>
#### 7. Menší dávka než obvykle a cache historie

**ID:** `SYMBOL-706007db9cee3d7d` · **Funkce:** `170–186` · **Původní název:** `test_tar_underdose_median_cached_across_events`

**Příprava:** Dvě epizody ve 12:00 a 18:00 (slovníky v případu) s pizzou 60 g 10 min před začátkem a dávkou 3,0 U; [`_tar_db`](#symbol-fbe15abb4ee71f3d) s dalším výsledkem historie tří jídel 60 g s 6,0 U; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** Obě epizody mají `root_cause` `Mensi davka nez obvykle`; první má `u_na_10g` 0,5 a `obvykle_u_na_10g` 1,0; session dostala 5 dotazů.

**Meze:** Docstring: menší dávka se posuzuje jen po přepočtu na 10 g sacharidů; komentář: 4 dotazy prefetch a 1 historie, druhá epizoda z cache. Cache se ověřuje jen počtem dotazů. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-02c4747b18c18a07"></a>
#### 8. Epizoda TAR po hypu

**ID:** `SYMBOL-02c4747b18c18a07` · **Funkce:** `189–201` · **Původní název:** `test_tar_rebound_after_hypo`

**Příprava:** [`_tar_event`](#symbol-5ccfa488f25fd7a8); CGM řada `SimpleNamespace` (import uvnitř případu): 5 čtení 3,4 po 5 min od 120 min před začátkem a 19 čtení 6,0 od 95 min před začátkem; prázdná [`_tar_db`](#symbol-fbe15abb4ee71f3d); [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Po hypu` a `souvislost.po_hypu_cas` je pravdivé.

**Meze:** Komentář (B20.5): hypo epizoda B20.1 (aspoň 15 min pod 3,9) skončila do 3 h před začátkem; dřív stačila tři čtení pod 3,9 v DB. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-93dffb426a1dd19f"></a>
#### 9. Stres z Garminu před epizodou

**ID:** `SYMBOL-93dffb426a1dd19f` · **Funkce:** `204–211` · **Původní název:** `test_tar_stress_cortisol`

**Příprava:** [`_tar_event`](#symbol-5ccfa488f25fd7a8); přes [`_tar_db`](#symbol-fbe15abb4ee71f3d) stres 75 a 65 v 30 a 20 min před začátkem; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Stres (Garmin)` a `souvislost.stres_prumer` 70.

**Meze:** Komentář: průměr 70 je nad 60; dřívější kategorie se jmenovala stres (kortizol). Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-1a62e2ad9fae6b9d"></a>
#### 10. Ranní vzestup

**ID:** `SYMBOL-1a62e2ad9fae6b9d` · **Funkce:** `214–219` · **Původní název:** `test_tar_dawn_phenomenon`

**Příprava:** Epizoda ve 03:00 UTC s hodinou 5 (slovník v případu); prázdná [`_tar_db`](#symbol-fbe15abb4ee71f3d); kontext ranního vzestupu s `detected` True; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Ranni vzestup`.

**Meze:** Komentář uvádí 05:00 místního času a dřívější název kategorie (dawn fenomén). Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-5566e782e5ce609e"></a>
#### 11. Okno stresu nezahrnuje okamžik začátku

**ID:** `SYMBOL-5566e782e5ce609e` · **Funkce:** `222–228` · **Původní název:** `test_tar_stress_window_excludes_start`

**Příprava:** [`_tar_event`](#symbol-5ccfa488f25fd7a8); přes [`_tar_db`](#symbol-fbe15abb4ee71f3d) stres 100 přesně v okamžiku začátku; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Nezjistena`.

**Meze:** Docstring: okno stresu je `[start-60min, start)`; případ ověřuje jen pravou hranici. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-7fca52fd05e5ae18"></a>
#### 12. Bez hypo epizod žádný dotaz

**ID:** `SYMBOL-7fca52fd05e5ae18` · **Funkce:** `245–248` · **Původní název:** `test_hypo_no_events_makes_no_queries`

**Příprava:** Prázdná [`FakeDb`](#symbol-9fc3eda5a614e359); [`_run`](#symbol-d9fc5cf21b66fb60) spustí [`_add_hypo_root_cause`](../backend/report-hypo-souvislosti.md#symbol-d5acc0d821c89fff) bez epizod s prahem 2,0.

**Požadovaný assert contract:** Session nedostane žádný dotaz (`calls` 0).

**Meze:** Ověřuje jen počet dotazů. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-0b61253d9c8f143a"></a>
#### 13. Stacking

**ID:** `SYMBOL-0b61253d9c8f143a` · **Funkce:** `251–256` · **Původní název:** `test_hypo_stacking`

**Příprava:** Epizoda [`_hypo_event`](#symbol-6b970e918f184a13) s IOB 4,5; přes [`_hypo_db`](#symbol-f2ee6dd22da3ea28) rychlá dávka 30 min před začátkem; práh 2,0; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Stacking` a session dostala 4 dotazy.

**Meze:** Komentář: IOB je nad dvojnásobkem prahu. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-898cf5967ce065b6"></a>
#### 14. Fyzická zátěž podle trvale zvýšeného tepu

**ID:** `SYMBOL-898cf5967ce065b6` · **Funkce:** `259–267` · **Původní název:** `test_hypo_exercise_sustained_hr`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) s IOB 0,2; přes [`_hypo_db`](#symbol-f2ee6dd22da3ea28) tep 110, 115 a 120 v 90, 60 a 40 min před začátkem; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Fyzicka zatez`, `hr_elevation_start_min` 90 a `avg_hr_2h_before` 115,0.

**Meze:** Komentář: třikrát nad 100, zvýšení 90 min před hypem. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-b5350400f6594ea1"></a>
#### 15. Velký bolus

**ID:** `SYMBOL-b5350400f6594ea1` · **Funkce:** `270–274` · **Původní název:** `test_hypo_big_bolus`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) s IOB 3,0; přes [`_hypo_db`](#symbol-f2ee6dd22da3ea28) jídlo 2 h před začátkem; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Velky bolus`.

**Meze:** Komentář: IOB nad prahem a jídlo před 2 h. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-e229fcc4feb9fada"></a>
#### 16. Bazální přeúčinek v noci

**ID:** `SYMBOL-e229fcc4feb9fada` · **Funkce:** `277–281` · **Původní název:** `test_hypo_basal_nocturnal`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) ve 02:00 UTC s IOB 0,2 a příznakem noci; prázdná [`_hypo_db`](#symbol-f2ee6dd22da3ea28); [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Bazalni preucinek`.

**Meze:** Rozhodnutí podle hodiny a příznaku dělá produkční funkce; zde se nehodnotí. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-4fe38bc562ea2adf"></a>
#### 17. Dozvuk inzulinu

**ID:** `SYMBOL-4fe38bc562ea2adf` · **Funkce:** `284–288` · **Původní název:** `test_hypo_tail_effect`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) s IOB 1,5; přes [`_hypo_db`](#symbol-f2ee6dd22da3ea28) jídlo 4 h před začátkem; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Tail efekt`.

**Meze:** Komentář: IOB mezi 1,0 a prahem, jídlo před 4 h. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-08c758d75ea8016d"></a>
#### 18. Překorigování s CGM 2 h před epizodou

**ID:** `SYMBOL-08c758d75ea8016d` · **Funkce:** `291–303` · **Původní název:** `test_hypo_overcorrection_with_cgm_2h`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) s IOB 2,5; přes [`_hypo_db`](#symbol-f2ee6dd22da3ea28) jídlo 5 h před začátkem a CGM 4,5 přesně 2 h před začátkem; ISF dodá lambda `isf_pro_udalost` s hodnotou 0,85; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Overcorrection` a `cgm_2h_before` 4,5.

**Meze:** Komentář: 2,5 × 0,85 = 2,125 je víc než 4,5 − 3,9. Blokový komentář (B24.4, 3. 10. 2026) uvádí, že záložní parametr `avg_isf` zmizel, ISF jde jen z odhadu `isf_service` a bez ISF se pravidlo nepoužije (odkazovaný testový modul se nečetl). Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-c37471094ac97dae"></a>
#### 19. Prodloužené lačnění

**ID:** `SYMBOL-c37471094ac97dae` · **Funkce:** `306–311` · **Původní název:** `test_hypo_prolonged_fasting_if`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) v 06:00 UTC s IOB 0,5; přes [`_hypo_db`](#symbol-f2ee6dd22da3ea28) jídlo 11 h před začátkem; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Prodlouzene lacneni (IF)`.

**Meze:** Komentář: 08:00 místního letního času. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-e41314a8eacd19d3"></a>
#### 20. Nezjištěná příčina a chybějící CGM 2 h před

**ID:** `SYMBOL-e41314a8eacd19d3` · **Funkce:** `314–320` · **Původní název:** `test_hypo_unknown_and_null_cgm2h`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) bez IOB; prázdná [`_hypo_db`](#symbol-f2ee6dd22da3ea28); [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Nezjistena`; `cgm_2h_before` i `avg_hr_2h_before` jsou `None`.

**Meze:** Ověřuje jen prázdná data. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-0f7d7cd656b35e00"></a>
#### 21. CGM 2 h před epizodou jen v okně 7,5 min

**ID:** `SYMBOL-0f7d7cd656b35e00` · **Funkce:** `323–335` · **Původní název:** `test_hypo_cgm2h_nearest_within_450s_only`

**Příprava:** Dva běhy, pokaždé [`_hypo_event`](#symbol-6b970e918f184a13) bez IOB a [`_hypo_db`](#symbol-f2ee6dd22da3ea28): CGM 5,0 8 min před bodem −2 h a CGM 5,25 přesně 7,5 min před ním; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** V prvním běhu je `cgm_2h_before` `None`, ve druhém 5,25 (hranice včetně).

**Meze:** Docstring: okno ±7,5 min; čtení po bodu −2 h případ nezkouší. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-b549ac724d114f57"></a>
#### 22. Poslední jídlo i dny zpět

**ID:** `SYMBOL-b549ac724d114f57` · **Funkce:** `338–344` · **Původní název:** `test_hypo_last_meal_unbounded_lookback`

**Příprava:** [`_hypo_event`](#symbol-6b970e918f184a13) v 06:00 UTC s IOB 0,5; přes [`_hypo_db`](#symbol-f2ee6dd22da3ea28) jídlo 3 dny před začátkem; [`_run`](#symbol-d9fc5cf21b66fb60).

**Požadovaný assert contract:** `root_cause` `Prodlouzene lacneni (IF)`.

**Meze:** Docstring: prefetch posledního jídla nemá dolní mez; komentář: přes 10 h od jídla, ráno a nízký IOB. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-root-cause-batch-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_root_cause_batch_2026_07.py` · **Umístění:** `1–344` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (AUDIT-FIX 2026-07, kap. 2.5) popisuje prefetch a párování a běh bez PostgreSQL. Importuje `asyncio`, `random`, `datetime`, `pytest` a z `routers.export_report` funkce `_add_hypo_root_cause` a `_add_tar_root_cause` a čtyři pomocníky `_rc_*`. Dva případy jsou parametrizované (`seed`, po 30 instancích); `pytestmark` modul nemá.

<a id="symbol-262ade7c096e5a29"></a>
#### `setup_schema`

**ID:** `SYMBOL-262ade7c096e5a29` · **Umístění:** `32–34` · **Role:** pomocná definice

Session fixture (rozsah `session`) bez těla, jen předá řízení (`yield`); stejným jménem přepisuje automatickou session fixture conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)). Komentář a docstring: modul DB nepotřebuje. Jménem ji žádný případ nežádá.

<a id="symbol-fed47f22cd8a8322"></a>
#### `_ts`

**ID:** `SYMBOL-fed47f22cd8a8322` · **Umístění:** `40–41` · **Role:** pomocná definice

Vstup: minuty (i desetinné). Vrátí `BASE` posunutý o dané minuty. Podle výskytu jména ve zdroji ho používá 18 z 22 případů modulu (č. 1, 2, 3, 5, 6, 7, 8, 9, 10, 11, 13, 14, 15, 17, 18, 19, 21, 22); dále helpery [`_hypo_event`](#symbol-6b970e918f184a13), [`_tar_event`](#symbol-5ccfa488f25fd7a8).

<a id="symbol-d9fc5cf21b66fb60"></a>
#### `_run`

**ID:** `SYMBOL-d9fc5cf21b66fb60` · **Umístění:** `44–45` · **Role:** pomocná definice

Vstup: korutina. Spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 19 z 22 případů modulu (č. 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22).

<a id="symbol-8972d12ae139fe46"></a>
#### `FakeResult`

**ID:** `SYMBOL-8972d12ae139fe46` · **Umístění:** `48–53` · **Role:** pomocná definice

Třída falešného výsledku dotazu s metodami `__init__` a `fetchall`. Podle výskytu jména ve zdroji ho žádný z 22 případů modulu nevolá přímo; používá ho helper [`FakeDb`](#symbol-9fc3eda5a614e359).

<a id="symbol-29ea1b5745f3ab47"></a>
#### `FakeResult.__init__` (metoda)

**ID:** `SYMBOL-29ea1b5745f3ab47` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-8972d12ae139fe46)

Uloží předané řádky.

<a id="symbol-0b1a89b1d5803b6e"></a>
#### `FakeResult.fetchall` (metoda)

**ID:** `SYMBOL-0b1a89b1d5803b6e` · **Umístění:** `52–53` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-8972d12ae139fe46)

Vrátí kopii řádků jako seznam.

<a id="symbol-9fc3eda5a614e359"></a>
#### `FakeDb`

**ID:** `SYMBOL-9fc3eda5a614e359` · **Umístění:** `56–66` · **Role:** pomocná definice

Falešná session; docstring: vrací připravené `FakeResult` v pořadí volání `execute`. Podle výskytu jména ve zdroji ho používají 2 z 22 případů modulu (č. 4, 12); dále helpery [`_hypo_db`](#symbol-f2ee6dd22da3ea28), [`_tar_db`](#symbol-fbe15abb4ee71f3d).

<a id="symbol-b910c3749ac1ec32"></a>
#### `FakeDb.__init__` (metoda)

**ID:** `SYMBOL-b910c3749ac1ec32` · **Umístění:** `59–61` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-9fc3eda5a614e359)

Uloží kopii seznamu výsledků a vynuluje počítadlo `calls`.

<a id="symbol-e7d685da576b874f"></a>
#### `FakeDb.execute` (metoda)

**ID:** `SYMBOL-e7d685da576b874f` · **Umístění:** `63–66` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-9fc3eda5a614e359)

Asynchronní; argumenty ignoruje. Aserce, že zbývá připravený výsledek (jinak zpráva, že test nepřipravil dost výsledků); zvýší `calls` a vrátí `FakeResult` s prvním zbývajícím výsledkem.

<a id="symbol-fbe15abb4ee71f3d"></a>
#### `_tar_db`

**ID:** `SYMBOL-fbe15abb4ee71f3d` · **Umístění:** `132–134` · **Role:** pomocná definice

Vstupy jídla, dávky, stres, IOB a další výsledky. Vrátí [`FakeDb`](#symbol-9fc3eda5a614e359) s výsledky v pořadí jídla, dávky, stres, IOB a potom další. Podle výskytu jména ve zdroji ho používá 7 z 22 případů modulu (č. 5, 6, 7, 8, 9, 10, 11).

<a id="symbol-5ccfa488f25fd7a8"></a>
#### `_tar_event`

**ID:** `SYMBOL-5ccfa488f25fd7a8` · **Umístění:** `137–138` · **Role:** pomocná definice

Vstup: začátek v minutách (výchozí 12 × 60). Vrátí slovník epizody s časem začátku z [`_ts`](#symbol-fed47f22cd8a8322) v ISO a hodinou 12. Podle výskytu jména ve zdroji ho používá 5 z 22 případů modulu (č. 5, 6, 8, 9, 11).

<a id="symbol-f2ee6dd22da3ea28"></a>
#### `_hypo_db`

**ID:** `SYMBOL-f2ee6dd22da3ea28` · **Umístění:** `235–237` · **Role:** pomocná definice

Vstupy jídla, rapid, CGM-2h a HR. Vrátí [`FakeDb`](#symbol-9fc3eda5a614e359) s výsledky jídla a rapid (po jednom sloupci), CGM-2h a HR v tomto pořadí. Podle výskytu jména ve zdroji ho používá 10 z 22 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 20, 21, 22).

<a id="symbol-6b970e918f184a13"></a>
#### `_hypo_event`

**ID:** `SYMBOL-6b970e918f184a13` · **Umístění:** `240–242` · **Role:** pomocná definice

Vstupy začátek (výchozí 12 × 60 min), IOB 2 h před a příznak noci. Vrátí slovník epizody s časem z [`_ts`](#symbol-fed47f22cd8a8322) v ISO, `iob_2h_before` a `nocturnal`. Podle výskytu jména ve zdroji ho používá 10 z 22 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 20, 21, 22).

## Dohledatelnost vnořených funkcí

Metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastnickou třídu (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`); pojmenované vnořené funkce v těchto souborech nejsou. Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-f97b5736e181c762"></a>`SYMBOL-f97b5736e181c762` · 80 | `test_rc_nearest_equals_bruteforce.lambda#1`, klíč `sorted` při řazení řádků | [případ 10.1 `test_rc_nearest_equals_bruteforce`](#symbol-5aed9b1a89bf87a6) | Vstup řádek; vrátí jeho čas (první prvek). |
| <a id="symbol-ef03126c32e59c5a"></a>`SYMBOL-ef03126c32e59c5a` · 87 | `test_rc_nearest_equals_bruteforce.lambda#2`, klíč `min` při výběru očekávaného kandidáta | [případ 10.1 `test_rc_nearest_equals_bruteforce`](#symbol-5aed9b1a89bf87a6) | Vstup řádek; vrátí dvojici absolutní rozdíl od cíle v sekundách a čas, takže při shodě vyhraje dřívější. |
| <a id="symbol-fe8387274f8739f7"></a>`SYMBOL-fe8387274f8739f7` · 99 | `test_rc_count_and_slices_equal_bruteforce.lambda#1`, klíč `sorted` při řazení řádků | [případ 10.2 `test_rc_count_and_slices_equal_bruteforce`](#symbol-2bba9eecd8b4e0a5) | Vstup řádek; vrátí jeho čas (první prvek). |
| <a id="symbol-702ce06ca0329884"></a>`SYMBOL-702ce06ca0329884` · 300 | `test_hypo_overcorrection_with_cgm_2h.lambda#1`, argument `isf_pro_udalost` funkce `_add_hypo_root_cause` | [případ 10.18 `test_hypo_overcorrection_with_cgm_2h`](#symbol-08c758d75ea8016d) | Vstup epizoda; vrátí konstantní ISF 0,85. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „dnes spadne“, „pojistka“ nebo „byte-stable“ popisují záměr a historii autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Modul 5 ověřuje nasazení a limiter jen textovou přítomností výrazů v souborech repa, ne během. Session v modulu 10 jsou falešné a odpovídají připravenými výsledky v pořadí volání; skutečné SQL se tím neověřuje. Tvrzení o produkčním chování (prahy, texty katalogů, konfigurace) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 117 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč ani kontejner. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční moduly `routers/report_html.py`, `routers/export_report.py`, `utils/i18n.py`, `locales/cs.py` a `locales/en.py`, `services/glucose_stats.py`, `services/cgm_epizody.py`, `services/iob_nabeh.py`, `services/bolus_calculator_service.py`, `middleware/rate_limit.py`, `config.py`, `services/auth_service.py`, `services/study_invite_service.py`, repozitáře, `schemas/meal_catalog.py` a soubory `docker/Dockerfile` a `docker/docker-compose.yml` se zde nově nečetly; odkazy vedou na jejich přijaté reference. V `routers/meals.py` se jen vyhledalo jméno obslužné funkce cesty `/import`. Testové moduly `test_r1_sanity_renderu_2026_10_06.py` a `test_report_en_p3b_2026_09_28.py`, z nichž modul 1 importuje, a `test_b24_report_vstupy_2026_10_03.py`, na který odkazuje komentář modulu 10, se v tomto balíku nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
