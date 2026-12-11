# Testy dávky: korekce, chybějící dávka a reportové texty inzulinu a jídel

**Vlastník oblasti:** vývoj / testy serverové korekce, vysvětlení chybějící dávky a reportových výstupů o inzulinu a jídlech.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_b20_3_vecerni_bolus_2026_10_03.py`, `test_d1_4_stacking_zname_davky_2026_10_03.py`, `test_d6_5_hlavicka_kompenzace_2026_10_05.py`, `test_d6_6_inzulin_bazal_nalacno_2026_10_05.py` a `test_d7_4_jidla_bolusy_2026_10_06.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_b10_dodelavka_korekce_texty_2026_10_03.py` | `f6b7f5c4d626da9cd4f651bfd8931de15845f67b1bc610838ca2992bc613a390` | 69 |
| `backend/tests/test_b20_3_vecerni_bolus_2026_10_03.py` | `60e9b15bd4d736befe526805d560f445d266df76743cc20375d0b73392b5e92d` | 242 |
| `backend/tests/test_bolus_no_dose_explains_2026_08.py` | `1abb6b387c12a7ed589140bbfed584a899a041bb60161ec892e3ab9e88da73d9` | 197 |
| `backend/tests/test_d1_4_stacking_zname_davky_2026_10_03.py` | `b43f10be42941ba9698bc42e7a374d47af151c7699d3e6475ddd67b585875bc4` | 134 |
| `backend/tests/test_d1_5_median_bez_vlastniho_jidla_2026_10_03.py` | `81248ac2f879dc66955cd6b8377b4e0218fd32526472c7f3ef93e4a1f3cc09c2` | 142 |
| `backend/tests/test_d6_5_hlavicka_kompenzace_2026_10_05.py` | `ebd1264fafa186f48529b01316bc061146dfd35705fe4eea208dcd696bc0ddcd` | 245 |
| `backend/tests/test_d6_6_inzulin_bazal_nalacno_2026_10_05.py` | `e441f735d0d1aa134b1e0783db6d12fe225d77bebcae2cd4ad128c03b17e7ccd` | 455 |
| `backend/tests/test_d7_4_jidla_bolusy_2026_10_06.py` | `c631b2614a96b2c7fc0317b3db8ea418a160051f688c1b40152fd6af16dd8c03` | 288 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Návrh dávky](../../medicina/davka.md) · [ISF, ICR a TDD](../../medicina/isf.md) · [Večerní párování](../../technika/report-vecerni-parovani.md) · [Jídlo, noc a stacking](../../technika/report-jidlo-noc-stacking.md) · [Souvislosti TAR](../../technika/report-tar-souvislosti.md) · [Statistiky](../../medicina/statistiky.md) · [Klinické popisky reportu](../../medicina/report-klinicke-popisky.md) · [Nalačno](../../technika/report-nalacno.md) · [Korekce a jídla v reportu](../../technika/report-korekce-a-jidla.md)

Osm serverových testových modulů pokrývá dvě oblasti dávky. První jsou texty a vysvětlení u kalkulačky: korekce ve stavu 0 U a odpověď, když dávka k jídlu nevznikne. Druhou jsou reportové výstupy o inzulinu a jídlech: večerní bolus před hypem s limitem podle doby působení inzulinu, stacking ze známých dávek, obvyklá dávka na 10 g bez posuzovaného jídla, hlavička kompenzace a zóny GRI, inzulin na kg, podíl bazálu, glykémie nalačno, pravidlo 15-15 a jídla a bolusy bez hodnoticích barev. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 139 evidovaných identit: 81 terminálních test cases, 50 vlastních pomocných definic a 8 registračních kořenů (každý modul jako celek). Vnořené callbacky (lambda) v těchto modulech nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Jedna novější pomocná funkce mimo zmrazenou evidenci je popsána samostatně a do počtů se nezapočítává.

## Jednotky a vazba na výpočetní karty

Dávky, IOB a TDD jsou v jednotkách inzulinu U (TDD za den, TDD na kg v U/kg/den). Glykémie je v mmol/l, ISF v mmol/l na U, ICR v g na U, sacharidy v g, obvyklá dávka v U na 10 g, čas v minutách nebo hodinách. TIR, TBR, TAR, GMI, podíl bazálu, stacking a úspěšnosti jsou v procentech; GRI je bezrozměrný index 0 až 100. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky ani reportových ukazatelů tato stránka nemění ani nehodnotí.

- [CALC-DAVKA](../../medicina/davka.md) — návrh dávky k jídlu a stav „dávka nevznikla“.
- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md) — korekční složka a trend.
- [CALC-DAVKA-GUARDY](../../medicina/davka.md) — ochranná pravidla včetně varování G5 při vysokém IOB.
- [CALC-ICR](../../medicina/isf.md) — ruční ICR a jeho zdroj.
- [CALC-TDD-FALLBACK](../../medicina/isf.md) — náhradní pravidla z TDD.
- [CALC-IOB-PARAMETRY](../../medicina/iob.md) — doba působení (DIA) rychlého inzulinu podle nastavení B7.
- [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md) — pár večerní dávky a hypa v reportu.
- [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md) — limit párování podle DIA a jeho zdroj.
- [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md) — souběh dávek podle IOB a jmenovatel podílu.
- [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md) — zobrazení stackingu v reportu.
- [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md) — obvyklá dávka v U na 10 g bez posuzovaného jídla.
- [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md) — kategorie souvislosti TAR epizody.
- [CALC-BANDS](../../medicina/statistiky.md) — čas v rozmezí (TIR) a pásma.
- [CALC-GMI](../../medicina/statistiky.md) — GMI.
- [CALC-GRI](../../medicina/statistiky.md) — index GRI a jeho zóny.
- [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md) — vysvětlivky TDD na kg a podílu bazálu s citací L1-18.
- [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md) — ranní glykémie „nalačno“ 02:00–05:00.
- [CALC-REPORT-PROFILE-CONTEXT](../../technika/report-souhrnne-ukazatele.md) — TDD na kg z profilové hmotnosti.
- [CALC-REPORT-MISSED-SUMMARY](../../technika/report-souhrnne-ukazatele.md) — vynechané bolusy.
- [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md) — souhrn záchranných sacharidů.
- [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md) — AUC odezvy jídla a její pásma.
- [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md) — agregáty a mapa jídel.
- [CALC-REPORT-MEAL-INSTANCE-RANKING](../../technika/report-jidla-a-parovani-davek.md) — jídelní fingerprint jednotlivých odezev.
- [CALC-REPORT-BVI](../../technika/report-souhrnne-panely.md) — rozptyl dávek u stejného názvu jídla.
- [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md) — vrcholy po jídle a podíl jídel pod 10,0 mmol/l.
- [CALC-REPORT-ASSISTANT-SUMMARY](../../technika/report-asistent-a-zdroje-vyzivy.md) — úspěšnost vyhodnocených jídel asistenta.
- [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md) — korekční bolusy a jejich úspěšnost.

Komentáře a docstringy testů uvádějí záměr, dřívější stav („dnes spadne“) a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo docstring odporuje kódu, platí kód; rozpor je uveden v mezích případu a odkazuje na nález nízké závažnosti. Texty reportu jsou v testech zapsány tak, jak je HTML obsahuje (české texty od commitu `98361b77b` s diakritikou, znaky jako entity); stránka je přepisuje čitelně.

## Modul 1: `test_b10_dodelavka_korekce_texty_2026_10_03.py`

**Zdroj:** `backend/tests/test_b10_dodelavka_korekce_texty_2026_10_03.py`

Serverový modul hlídá texty a varování stránky Korekce ve stavu 0 U po dodělávce B10 (NOC-B10-04 a NOC-B10-05). Docstring zdůrazňuje, že číslo dávky se nemění. Tři asynchronní případy volají [`korekce_dose`](../backend/bolus-potvrzeni-korekce.md#symbol-0c0e4afaed85eece) přes helper `_korekce` nad atrapou `FakeDb`; místo [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) dosazují pomocí `monkeypatch` náhradu `_server_iob` s pevnou hodnotou. Atrapy a továrny dat jsou z modulu `tests/test_bolus_golden.py`; ten se v tomto balíku nečetl a jeho chování uvádím podle přijaté reference [Testy dávky: golden sada bolusové kalkulačky](davka-bolus-golden.md): [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) vrací připravené výsledky [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) v pořadí volání a SQL nespouští, [`FakeDb.remaining`](davka-bolus-golden.md#symbol-2f76d35363614749) je počet nespotřebovaných výsledků, [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) vrací náhradu serverového IOB s pevnou hodnotou v U a [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a) čas teď minus 2 min. Autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) se importuje kvůli účinku na sběr. Modul nepoužívá databázi ani HTTP klienta; žádnou fixture z `backend/tests/conftest.py` jménem nežádá. Pokud tam jsou autouse fixture, ten soubor patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-99fb55eeb8578092"></a>
#### 1. Nula kvůli poklesu není vysvětlena aktivním inzulinem

**ID:** `SYMBOL-99fb55eeb8578092` · **Funkce:** `49–55` · asynchronní · **Původní název:** `test_nula_kvuli_poklesu_neni_iob_2026_10_03`

**Příprava:** Náhrada [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) vrací 0,0 U. `_korekce(7.0, 0.0, trend="falling_fast", rate=-0.2)`: CGM 7,0 mmol/l, IOB 0 U, rychlý pokles.

**Požadovaný assert contract:** `suggested_dose == 0.0` U, `stav == "nula"`, `breakdown["vypocet"] <= 0` a `vysvetleni` je český text klíče `korekce.nula.pokles`.

**Meze:** Text klíče se zde nečetl, test ho porovnává s překladem. Docstring uvádí pro NOC-B10-04 cíl 5,8 mmol/l, ISF 1 a trend −1,5 U; čísla jen připravuje `_db`, test je jednotlivě neasertuje. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-806aef0188cf438d"></a>
#### 2. Nula při vysokém IOB nese varování G5

**ID:** `SYMBOL-806aef0188cf438d` · **Funkce:** `58–63` · asynchronní · **Původní název:** `test_nula_s_vysokym_iob_ma_varovani_g5_2026_10_03`

**Příprava:** Náhrada [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) vrací 10,0 U. `_korekce(7.0, 10.0)`: CGM 7,0 mmol/l, IOB 10 U, stabilní trend; TDD podle `_db` 40 U za den.

**Požadovaný assert contract:** `suggested_dose == 0.0` U, `"G5_high_iob_warning"` je v `breakdown["guardrails_applied"]` a český text `bolus.high_iob` je v `warnings`.

**Meze:** Hranici G5 (docstring: více než 20 % TDD) test nezkouší; jen jedna hodnota 10 U. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-3fbb2bc61fcf44e1"></a>
#### 3. Když IOB pokryje korekci, text zůstává

**ID:** `SYMBOL-3fbb2bc61fcf44e1` · **Funkce:** `66–69` · asynchronní · **Původní název:** `test_iob_pokryje_text_beze_zmeny_2026_10_03`

**Příprava:** Náhrada [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) vrací 2,0 U. `_korekce(7.0, 2.0)`.

**Požadovaný assert contract:** `vysvetleni` je český text `korekce.nula.iob_pokryva` s `iob=2.0`.

**Meze:** Číslo dávky ani stav zde neasertuje; jen text. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-b10-dodelavka-korekce-texty-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b10_dodelavka_korekce_texty_2026_10_03.py` · **Umístění:** `1–69` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje dvě noční chyby B10 a pojistku „IOB pokryje korekci“. Importuje `bolus_calculator_service` jako `bcs`, [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) a z `tests.test_bolus_golden` `FakeDb`, `FakeResult`, autouse fixture `bez_vypocteneho_isf`, `_fresh_cgm_ts`, `_profile_row`, `_server_iob` a `_tdd_doses`. Konstanta `_TR = translator("cs")` (ř. 28) bez vlastní identity. Nemá `pytestmark`. Asynchronní případy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini` (V1-08).

<a id="symbol-53de3ef064e048cf"></a>
#### `_db`

**ID:** `SYMBOL-53de3ef064e048cf` · **Umístění:** `31–37` · **Role:** pomocná definice

Sestaví `FakeDb` se čtyřmi připravenými výsledky v tomto pořadí: `scalar=0`, profil [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) s `isf_manual=1.0` a `target_postmeal=5.8` (ISF 1,0 mmol/l na U, cíl 5,8 mmol/l), dávky [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e) `(40.0, 14)` (podle přijaté reference 14 uzavřených dní po jedné dávce 40 U) a znovu `scalar=0`. Význam jednotlivých dotazů komentáře neuvádějí. Použití: v definici [`_korekce`](#symbol-ef632458bdb2742e).

<a id="symbol-ef632458bdb2742e"></a>
#### `_korekce`

**ID:** `SYMBOL-ef632458bdb2742e` · **Umístění:** `40–46` · **Role:** pomocná definice

Vstupy `cgm` (mmol/l), `iob` (U), `trend="stable"` a `rate=0.0`. Zavolá [`korekce_dose`](../backend/bolus-potvrzeni-korekce.md#symbol-0c0e4afaed85eece) s čerstvou atrapou `_db()`, `user_id=1`, časem z `_fresh_cgm_ts()`, `cgm_fresh=True` a `client_unsynced_iob=None` a vrátí slovník odpovědi. Použití: 3 z 3 případů modulu ([`test_nula_kvuli_poklesu_neni_iob_2026_10_03`](#symbol-99fb55eeb8578092), [`test_nula_s_vysokym_iob_ma_varovani_g5_2026_10_03`](#symbol-806aef0188cf438d), [`test_iob_pokryje_text_beze_zmeny_2026_10_03`](#symbol-3fbb2bc61fcf44e1)).

## Modul 2: `test_b20_3_vecerni_bolus_2026_10_03.py`

**Zdroj:** `backend/tests/test_b20_3_vecerni_bolus_2026_10_03.py`

Serverový modul hlídá vzorec reportu „večerní bolus → hypo“ po změně B20.3: rozdíl dávka → hypo v minutách z časových razítek, obě noční okna (pozdní večer 22:00–23:59 a noc 00:00–05:59) a limit párování podle doby působení rychlého inzulinu z nastavení B7 místo pevných 180 min. Případy volají [`_detect_evening_bolus_hypo_pattern`](../backend/report-vecer-nalacno.md#symbol-00bedc955ec423c5), [`_limit_parovani_davky_min`](../backend/report-vecer-nalacno.md#symbol-0b814c7a810a0fc0), [`_nacti_parametry_parovani_b203`](../backend/report-vecer-nalacno.md#symbol-3f8002a17401802b) a [`_fmt_limit_parovani_b203`](../backend/report-vstupy.md#symbol-2730dfe0cd8b0f9a) přímo, hypa vznikají přes [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) z umělé řady glykémií. Časy jsou podle docstringu pražské letní (UTC+2), den 15. 7. 2026. Modul nepoužívá databázi ani HTTP klienta; žádnou fixture z `backend/tests/conftest.py` jménem nežádá. Pokud tam jsou autouse fixture, ten soubor patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-1cc4741a6f5ed7ec"></a>
#### 1. Model 1: dávka 20:10, hypo 22:40 v pozdním večeru, 150 min

**ID:** `SYMBOL-1cc4741a6f5ed7ec` · **Funkce:** `71–84` · **Původní název:** `test_model_davka_20_10_hypo_22_40_pozdni_vecer_150_min_2026_10_03`

**Příprava:** Hypo `_hypa(22:40–23:10)`, jedna dávka `_davka(20:10)` 4,0 U NovoRapid, parametry `_LOOP`.

**Požadovaný assert contract:** Epizoda má `start_local == "22:40"` a `pozdni_vecer is True`. [`_detect_evening_bolus_hypo_pattern`](../backend/report-vecer-nalacno.md#symbol-00bedc955ec423c5) vrací `pattern_count == 1`; výskyt má `minut_od_davky == 150` min, `okno == "pozdni_vecer"`, `pres_pulnoc is False`, `bolus_time == "20:10"`, `hypo_time == "22:40"` a je uložen v `per_day["2026-07-15"]`.

**Meze:** Docstring popisuje dřívější chybu (120 místo 150 min, nespárováno); to test neověřuje. Jediná dávka. Vazba: [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md), [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md).

<a id="symbol-4b0ff4b85c838cf7"></a>
#### 2. Model 2: dávka 21:05, hypo 00:55, 230 min podle limitu

**ID:** `SYMBOL-4b0ff4b85c838cf7` · **Funkce:** `87–104` · **Původní název:** `test_model_davka_21_05_hypo_00_55_230_min_podle_limitu_2026_10_03`

**Příprava:** Hypo `_hypa(00:55–01:30, 16. 7.)`, dávka `_davka(21:05)`. Nejdřív `_LOOP`, pak dvě tabulky se stejnou DIA pro všechny `SUBTYPY` (230 a 225 min, vrchol 55 min) přes [`EfektivniIobParametry.z_tabulky`](../backend/iob-parametry.md#symbol-2c05409b8cc35561).

**Požadovaný assert contract:** S `_LOOP`: `pattern_count == 1`, `minut_od_davky == 230` min, `okno == "noc"` a `limit_parovani_min == 360` min. S DIA 230 min `pattern_count == 1`, s DIA 225 min `0`.

**Meze:** Hranice testuje jen 225 a 230 min. Obsah `SUBTYPY` se nečetl. Vazba: [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md), [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-aa9adc34c19dfc65"></a>
#### 3. Rozdíl dávka → hypo v minutách

**ID:** `SYMBOL-aa9adc34c19dfc65` · **Funkce:** `107–118` · **Původní název:** `test_vecerni_bolus_rozdil_v_minutach_2026_10_03`

**Příprava:** Dvě nezávislá volání [`_detect_evening_bolus_hypo_pattern`](../backend/report-vecer-nalacno.md#symbol-00bedc955ec423c5) s `_LOOP`: dávka 19:55 a hypo 22:50, dávka 20:59 a hypo 23:00.

**Požadovaný assert contract:** `minut_od_davky == 175` min v prvním a `121` min ve druhém výskytu.

**Meze:** Dřívější hodnoty 180 min z docstringu se neověřují. Vazba: [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md).

<a id="symbol-ebf933d404d81481"></a>
#### 4. Limit párování z nastavení B7

**ID:** `SYMBOL-ebf933d404d81481` · **Funkce:** `125–148` · **Původní název:** `test_limit_parovani_z_nastaveni_b7_2026_10_03`

**Příprava:** Dávka 20:00 a hypo 01:30 (16. 7.) s `_MIGRACE` a `_LOOP`. Potom dávka 20:00 s názvem `Fiasp` a hypa 23:50 a 00:30. Nakonec dávka s názvem `Pero A` a mapou per `{"Pero A": "fiasp"}`.

**Požadovaný assert contract:** S `_MIGRACE` `pattern_count == 0`; s `_LOOP` `pattern_count == 1`, `minut_od_davky == 330` min a `limit_zdroj == er.LIMIT_B203_NASTAVENI`. [`_limit_parovani_davky_min`](../backend/report-vecer-nalacno.md#symbol-0b814c7a810a0fc0) pro Fiasp s `_MIGRACE` vrací `240` min; hypo 23:50 se spáruje (`1`), hypo 00:30 ne (`0`). Pero mapované na `fiasp` vrací také `240` min.

**Meze:** Docstring uvádí pro migrovaného uživatele NovoRapid 5 h a Fiasp 4 h; DIA tabulky `PARAMETRY_PRED_B7` se zde nečetla, test asertuje jen 240 min pro Fiasp a výsledky párování. Hodnota konstanty `LIMIT_B203_NASTAVENI` se nečetla. Vazba: [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md), [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-f448d41ffa61a3a4"></a>
#### 5. Bez parametrů výchozích 6 h a výstup to řekne

**ID:** `SYMBOL-f448d41ffa61a3a4` · **Funkce:** `151–164` · **Původní název:** `test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03`

**Příprava:** [`_detect_evening_bolus_hypo_pattern`](../backend/report-vecer-nalacno.md#symbol-00bedc955ec423c5) bez `iob_params` (dávka 20:10, hypo 22:40). Potom [`_nacti_parametry_parovani_b203`](../backend/report-vecer-nalacno.md#symbol-3f8002a17401802b) přes `asyncio.run` s lokální atrapou `_RozbitaDb`, jejíž `execute` vyhodí výjimku, a `user_id=1`.

**Požadovaný assert contract:** `limit_zdroj == er.LIMIT_B203_VYCHOZI` a `limit_parovani_min_od == limit_parovani_min_do == 360` min. Načtení s chybou DB vrací `par is None`, `pens == {}` a `zdroj == er.LIMIT_B203_VYCHOZI`, bez výjimky.

**Meze:** Jen jeden typ výjimky. Že výchozí hodnota pochází z šablony v1 B7.3, je tvrzení docstringu. Vazba: [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-88a7ea0c1046dfb5"></a>
#### 6. Hypo mimo obě noční okna se nepočítá

**ID:** `SYMBOL-88a7ea0c1046dfb5` · **Funkce:** `167–173` · **Původní název:** `test_hypo_ve_dne_se_nepocita_2026_10_03`

**Příprava:** Hypo 21:30–22:00, dávka 20:00, `_LOOP`.

**Požadovaný assert contract:** Epizoda má `pozdni_vecer is False` a `nocturnal is False`; `pattern_count == 0`.

**Meze:** Jediný čas mimo okna. Vazba: [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md).

<a id="symbol-38f60df3a650df39"></a>
#### 7. Report uvádí minuty, okno a limit

**ID:** `SYMBOL-38f60df3a650df39` · **Funkce:** `214–224` · **Původní název:** `test_report_rika_minuty_okno_a_limit_2026_10_03`

**Příprava:** `_dve_noci(_LOOP)`, data `_data` a HTML `_render` v češtině.

**Požadovaný assert contract:** Vzorec má `pattern_count == 2` a `warning is True`. HTML neobsahuje starou větu „předcházel noční hypo do 3h“ ani „nastavení nebylo k dispozici“ a obsahuje větu o večerním bolusu 18–22 h s limitem „(6 h)“, „hypo 22:40 (150 min, okno: pozdní večer)“ a „hypo 00:55 (230 min, okno: noc)“.

**Meze:** Kontroluje jen přítomnost textů, ne jejich umístění v reportu. Vazba: [CALC-REPORT-EVENING-HYPO-PATTERN](../../technika/report-vecerni-parovani.md), [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md).

<a id="symbol-938aecb8235b195f"></a>
#### 8. Výchozí limit je v reportu vidět česky i anglicky

**ID:** `SYMBOL-938aecb8235b195f` · **Funkce:** `227–235` · **Původní název:** `test_report_vychozi_limit_je_videt_cs_en_2026_10_03`

**Příprava:** `_dve_noci(None)`, HTML v češtině a angličtině.

**Požadovaný assert contract:** Česky „(6 h; výchozí hodnota — nastavení nebylo k dispozici)“ (pomlčka jako entita). Anglicky věta o limitu „(6 h; default value“, „(150 min, window: late evening)“, „(230 min, window: night)“ a `_czech_hits` z modulu `tests/test_report_en_p3b_2026_09_28.py` (mimo tento balík, nečten) vrací prázdný seznam.

**Meze:** Pravidla `_czech_hits` se zde nečetla. Vazba: [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md).

<a id="symbol-ee74885360f4e9ec"></a>
#### 9. Formát limitu párování

**ID:** `SYMBOL-ee74885360f4e9ec` · **Funkce:** `238–242` · **Původní název:** `test_fmt_limit_parovani_2026_10_03`

**Příprava:** Přímá volání [`_fmt_limit_parovani_b203`](../backend/report-vstupy.md#symbol-2730dfe0cd8b0f9a).

**Požadovaný assert contract:** `(360, 360)` → `"6 h"`, `(240, 360)` → `"4-6 h"`, `(285, 285)` → `"4 h 45 min"` a `(None, None)` → `"?"`.

**Meze:** Jen čtyři dvojice minut. Vazba: [CALC-REPORT-EVENING-DIA-LIMIT](../../technika/report-vecerni-parovani.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-b20-3-vecerni-bolus-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b20_3_vecerni_bolus_2026_10_03.py` · **Umístění:** `1–242` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje změnu B20.3 a tabulku dvou modelů runbooku. Importuje `routers.export_report` jako `er`, `routers.report_html` jako `rh`, `services.iob_parametry` a `_czech_hits` z `tests.test_report_en_p3b_2026_09_28` (nečten). Konstanty bez vlastní identity: `UTC` (ř. 30), `_MIGRACE` (ř. 63, parametry z `PARAMETRY_PRED_B7`) a `_LOOP` (ř. 64, parametry z `SABLONA_V1`), obě přes [`EfektivniIobParametry.z_tabulky`](../backend/iob-parametry.md#symbol-2c05409b8cc35561); hodnoty těchto tabulek se zde nečetly. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-611c6ad42fc3c8ff"></a>
#### `_lokalne`

**ID:** `SYMBOL-611c6ad42fc3c8ff` · **Umístění:** `33–35` · **Role:** pomocná definice

Vstupy hodina, minuta a den (výchozí 15). Vrátí okamžik v UTC odpovídající pražskému letnímu času toho dne v červenci 2026, tedy zadaný čas minus 2 h. Použití: 6 z 9 případů modulu ([`test_model_davka_20_10_hypo_22_40_pozdni_vecer_150_min_2026_10_03`](#symbol-1cc4741a6f5ed7ec), [`test_model_davka_21_05_hypo_00_55_230_min_podle_limitu_2026_10_03`](#symbol-4b0ff4b85c838cf7), [`test_vecerni_bolus_rozdil_v_minutach_2026_10_03`](#symbol-aa9adc34c19dfc65), [`test_limit_parovani_z_nastaveni_b7_2026_10_03`](#symbol-ebf933d404d81481), [`test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03`](#symbol-f448d41ffa61a3a4), [`test_hypo_ve_dne_se_nepocita_2026_10_03`](#symbol-88a7ea0c1046dfb5)); v definicích [`_hypa`](#symbol-236a5467612f43e5), [`_dve_noci`](#symbol-b60d2b3bdb94dafa).

<a id="symbol-d2c86cec8e31cfb6"></a>
#### `_rada`

**ID:** `SYMBOL-d2c86cec8e31cfb6` · **Umístění:** `38–47` · **Role:** pomocná definice

Vytvoří řadu glykémií po 5 min od `od` do `do` včetně jako `SimpleNamespace(timestamp, value)`. V intervalu `[nizko_od, nizko_do]` má hodnotu `nizko` (výchozí 3,5 mmol/l), jinde `jinak` (6,0 mmol/l). Docstring řadu nazývá Dexcom; zdroj v datech není. Použití: v definicích [`_hypa`](#symbol-236a5467612f43e5), [`_dve_noci`](#symbol-b60d2b3bdb94dafa).

<a id="symbol-c677f8bfea289cd4"></a>
#### `_davka`

**ID:** `SYMBOL-c677f8bfea289cd4` · **Umístění:** `50–52` · **Role:** pomocná definice

Vytvoří dávku jako `SimpleNamespace` s časem, množstvím (výchozí 4,0 U), názvem inzulinu (výchozí `NovoRapid`), podtypem (výchozí `None`) a `insulin_type="rapid"`. Použití: 6 z 9 případů modulu ([`test_model_davka_20_10_hypo_22_40_pozdni_vecer_150_min_2026_10_03`](#symbol-1cc4741a6f5ed7ec), [`test_model_davka_21_05_hypo_00_55_230_min_podle_limitu_2026_10_03`](#symbol-4b0ff4b85c838cf7), [`test_vecerni_bolus_rozdil_v_minutach_2026_10_03`](#symbol-aa9adc34c19dfc65), [`test_limit_parovani_z_nastaveni_b7_2026_10_03`](#symbol-ebf933d404d81481), [`test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03`](#symbol-f448d41ffa61a3a4), [`test_hypo_ve_dne_se_nepocita_2026_10_03`](#symbol-88a7ea0c1046dfb5)); v definici [`_dve_noci`](#symbol-b60d2b3bdb94dafa).

<a id="symbol-236a5467612f43e5"></a>
#### `_hypa`

**ID:** `SYMBOL-236a5467612f43e5` · **Umístění:** `55–60` · **Role:** pomocná definice

Z řady `_rada` od 18:00 15. 7. do 05:00 16. 7. s nízkými hodnotami v zadaném intervalu získá epizody přes [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a). Sám asertuje, že vznikla právě jedna epizoda, a vrátí seznam. Použití: 6 z 9 případů modulu ([`test_model_davka_20_10_hypo_22_40_pozdni_vecer_150_min_2026_10_03`](#symbol-1cc4741a6f5ed7ec), [`test_model_davka_21_05_hypo_00_55_230_min_podle_limitu_2026_10_03`](#symbol-4b0ff4b85c838cf7), [`test_vecerni_bolus_rozdil_v_minutach_2026_10_03`](#symbol-aa9adc34c19dfc65), [`test_limit_parovani_z_nastaveni_b7_2026_10_03`](#symbol-ebf933d404d81481), [`test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03`](#symbol-f448d41ffa61a3a4), [`test_hypo_ve_dne_se_nepocita_2026_10_03`](#symbol-88a7ea0c1046dfb5)).

<a id="symbol-c66113073dbea942"></a>
#### `test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03._RozbitaDb`

**ID:** `SYMBOL-c66113073dbea942` · **Umístění:** `159–161` · **Role:** pomocná definice · **Vlastník:** [`test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03`](#symbol-f448d41ffa61a3a4)

Lokální atrapa databáze uvnitř případu. Má jen metodu `execute`, která vždy selže. Případ ji jednou předá do [`_nacti_parametry_parovani_b203`](../backend/report-vecer-nalacno.md#symbol-3f8002a17401802b).

<a id="symbol-7c83453c3a7f87d6"></a>
#### `test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03._RozbitaDb.execute`

**ID:** `SYMBOL-7c83453c3a7f87d6` · **Umístění:** `160–161` · **Role:** pomocná definice · **Vlastník:** [`test_bez_parametru_vychozi_6_h_a_rekne_to_2026_10_03._RozbitaDb`](#symbol-c66113073dbea942)

Přijme libovolné argumenty a vyhodí `RuntimeError("db pryc")`. Simuluje nedostupnou databázi; test ji přímo nevolá.

<a id="symbol-bd5252ab49e59fde"></a>
#### `_data`

**ID:** `SYMBOL-bd5252ab49e59fde` · **Umístění:** `180–194` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s časem „teď“, souhrnem CGM (TIR 70 %, TBR 4 % a 0,5 %, TAR 26 % a 3 %, 4032 měření, průměr 7,5 mmol/l, senzor 95 %, GMI 6,6 %), prázdnými odhady ISF, kvalitou 14 platných dnů a `advanced` s cílem 3,9–10,0 mmol/l, `tir_std_pct` 70 a zadaným výsledkem vzorce `night_bolus_hypo_pattern`. Použití: 2 z 9 případů modulu ([`test_report_rika_minuty_okno_a_limit_2026_10_03`](#symbol-38f60df3a650df39), [`test_report_vychozi_limit_je_videt_cs_en_2026_10_03`](#symbol-938aecb8235b195f)).

<a id="symbol-b60d2b3bdb94dafa"></a>
#### `_dve_noci`

**ID:** `SYMBOL-b60d2b3bdb94dafa` · **Umístění:** `197–206` · **Role:** pomocná definice

Dvě noci podle docstringu: 15. 7. dávka 20:10 a hypo 22:40 (pozdní večer), 16. 7. dávka 21:05 a hypo 00:55 (noc). Spojí dvě řady `_rada`, epizody získá přes [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) a vrátí výsledek [`_detect_evening_bolus_hypo_pattern`](../backend/report-vecer-nalacno.md#symbol-00bedc955ec423c5) se zadanými `iob_params` (výchozí `None`). Použití: 2 z 9 případů modulu ([`test_report_rika_minuty_okno_a_limit_2026_10_03`](#symbol-38f60df3a650df39), [`test_report_vychozi_limit_je_videt_cs_en_2026_10_03`](#symbol-938aecb8235b195f)).

<a id="symbol-071d4c920f6b7cfd"></a>
#### `_render`

**ID:** `SYMBOL-071d4c920f6b7cfd` · **Umístění:** `209–211` · **Role:** pomocná definice

Zavolá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad daty reportu s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]` a zadaným jazykem (výchozí `cs`) a vrátí HTML. Použití: 2 z 9 případů modulu ([`test_report_rika_minuty_okno_a_limit_2026_10_03`](#symbol-38f60df3a650df39), [`test_report_vychozi_limit_je_videt_cs_en_2026_10_03`](#symbol-938aecb8235b195f)).

## Modul 3: `test_bolus_no_dose_explains_2026_08.py`

**Zdroj:** `backend/tests/test_bolus_no_dose_explains_2026_08.py`

Serverový modul hlídá dvě věci podle docstringu: podmínka dávky k jídlu je „ruční ICR **nebo** aspoň 3 protokoly“, ne obojí, a když dávka nevznikne, odpověď [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) nese lidský text `message` i strojový seznam `missing_inputs`. Golden číslo 6,4 U u ICR větve má podle docstringu ukázat, že text dávku neposunul. Atrapy a továrny dat jsou z modulu `tests/test_bolus_golden.py`; ten se v tomto balíku nečetl a jeho chování uvádím podle přijaté reference [Testy dávky: golden sada bolusové kalkulačky](davka-bolus-golden.md): [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) vrací připravené výsledky [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) v pořadí volání a SQL nespouští, [`FakeDb.remaining`](davka-bolus-golden.md#symbol-2f76d35363614749) je počet nespotřebovaných výsledků, [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) vrací náhradu serverového IOB s pevnou hodnotou v U a [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a) čas teď minus 2 min; dále [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) vrací `{"detected": False}`, [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) staví řádek profilu (výchozí ruční ISF 2,0 mmol/l na U a cíl po jídle 6,0 mmol/l) a [`_proto`](davka-bolus-golden.md#symbol-161448da39195723) úspěšný protokol jídla s bolusem v U. Autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) se importuje kvůli účinku na sběr. Modul nahrazuje session fixture `setup_schema` vlastní verzí bez akce. Příprava jinak závisí na případných autouse fixture z `backend/tests/conftest.py`; ten patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-35be64324f8fd391"></a>
#### 1. Ruční ICR samo stačí i bez historie jídla

**ID:** `SYMBOL-35be64324f8fd391` · **Funkce:** `56–91` · asynchronní · **Původní název:** `test_manual_icr_alone_is_enough_without_any_meal_history`

**Příprava:** `monkeypatch` dosadí místo [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) náhradu `_no_pizza` a místo [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) náhradu vracející 0 U. `FakeDb` s osmi výsledky podle komentářů: směsný inzulin 0, žádná historie jídla, profil s ISF 2,5 mmol/l na U a cílem 6,5 mmol/l, sonda přiřazeného IOB 0, TDD z `_tdd_doses(40.0, 7)`, G10 0, prázdná historie protokolů a ruční ICR 12,0 g na U. [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 10,0 mmol/l, IOB 0 U, stabilním trendem a 60 g sacharidů.

**Požadovaný assert contract:** `suggested_dose == 6.4` U, `primary_source == "icr"`, `midi_suggestion is None`, `icr_suggestion["icr_source"] == "manual"`, `message is None`, `missing_inputs == []` a `db.remaining == 0` (spotřebovány všechny připravené výsledky).

**Meze:** Komentář uvádí 6,4 U jako shodné s golden sadou; golden modul se zde nečetl. Odkaz docstringu na řádek služby „r. ~1012“ se nečetl a neověřoval. Atrapa DB dotazy neprovádí, pořadí výsledků je předpoklad testu. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-d06a8d3acd21db2b"></a>
#### 2. Historie protokolů sama stačí bez ICR i bez gramů

**ID:** `SYMBOL-d06a8d3acd21db2b` · **Funkce:** `94–120` · asynchronní · **Původní název:** `test_meal_history_alone_is_enough_without_icr_or_carbs`

**Příprava:** Stejné náhrady. `FakeDb` se sedmi výsledky: směsný inzulin 0, pět protokolů `_proto(6.0)`, výchozí profil (komentář: ISF 2,0, cíl 6,0), sonda IOB 0, prázdné TDD, G10 0 a prázdná historie protokolů. [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 8,0 mmol/l, IOB 0 U a bez sacharidů.

**Požadovaný assert contract:** `suggested_dose == 7.0` U, `primary_source == "midi"`, `message is None`, `missing_inputs == []` a `db.remaining == 0`.

**Meze:** Komentář skládá 7,0 U jako 6,0 + korekce 1,0; jde o poznámku autora testu. Podle přijaté reference je [`_proto`](davka-bolus-golden.md#symbol-161448da39195723) `(6.0)` úspěšný protokol s bolusem 6,0 U a [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) má výchozí ruční ISF 2,0 mmol/l na U a cíl po jídle 6,0 mmol/l. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-5af9631ebd8f7910"></a>
#### 3. Bez ICR a bez historie odpověď řekne, že chybí ICR

**ID:** `SYMBOL-5af9631ebd8f7910` · **Funkce:** `127–165` · asynchronní · **Původní název:** `test_no_icr_and_no_history_explains_that_icr_is_missing`

**Příprava:** Stejné náhrady. `FakeDb` s deseti výsledky: směsný inzulin 0, žádná historie, chybějící profil (`fetchone=None`), prázdné TDD pro pravidlo 100, sonda IOB 0, prázdné TDD pro guardraily, G10 0, prázdná historie protokolů, ICR z profilu `None` a prázdné TDD pro pravidlo 500. [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 8,0 mmol/l a 60 g sacharidů.

**Požadovaný assert contract:** `suggested_dose is None`, `primary_source == "none"`, `message` je český text `bolus.no_dose.needs_icr` s `total=0`, obsahuje „ICR“ a malými písmeny „profil“, `missing_inputs == ["icr", "isf", "meal_history"]` bez `"carbs"` a `db.remaining == 0`.

**Meze:** Komentář uvádí, že dotaz na `isf_estimates` z návrhu zmizel (V2c-B, 25. 9. 2026); test to dokládá jen počtem výsledků. Reakci mobilu z docstringu neověřuje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-3a062ff2cd541b3f"></a>
#### 4. Bez gramů a bez historie odpověď řekne, čím blok odemknout

**ID:** `SYMBOL-3a062ff2cd541b3f` · **Funkce:** `168–188` · asynchronní · **Původní název:** `test_no_carbs_and_no_history_explains_what_to_fill_in`

**Příprava:** Stejné náhrady. `FakeDb` se čtyřmi výsledky: směsný inzulin 0, méně než 3 protokoly, prázdný náhradní výběr přes buckety a počet všech protokolů 0. [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 8,0 mmol/l, bez sacharidů.

**Požadovaný assert contract:** `suggested_dose is None`, `message` je český text `bolus.insufficient_history` s `total=0` a obsahuje „ICR“, `missing_inputs == ["carbs", "meal_history"]` a `db.remaining == 0`.

**Meze:** `primary_source` zde neasertuje. Docstring větev nazývá G7. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-9d70f1d9b1fc8b0c"></a>
#### 5. Texty „dávka nevznikla“ existují česky i anglicky

**ID:** `SYMBOL-9d70f1d9b1fc8b0c` · **Funkce:** `191–197` · **Původní název:** `test_every_no_dose_locale_string_exists_in_cs_and_en`

**Příprava:** Čtyři klíče `bolus.no_dose.needs_icr`, `bolus.no_dose.needs_carbs`, `bolus.no_dose.generic` a `bolus.insufficient_history`, jazyky `cs` a `en`, [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) s `total=0`.

**Požadovaný assert contract:** Každý text je neprázdný a nezačíná `bolus.`, tedy není vrácen holý klíč.

**Meze:** Obsah textů neověřuje. Vazba: bez medicínské hodnoty; jde o text, překlad nebo zdrojový řetězec.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-bolus-no-dose-explains-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_bolus_no_dose_explains_2026_08.py` · **Umístění:** `1–197` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje důvod modulu a doporučuje běh `python -m pytest tests/test_bolus_no_dose_explains_2026_08.py -q`; je to projektový pokyn, ne zde provedený běh. Importuje `meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs`, [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) a z `tests.test_bolus_golden` `FakeDb`, `FakeResult`, autouse fixture `bez_vypocteneho_isf`, `_fresh_cgm_ts`, `_no_pizza`, `_profile_row`, `_proto`, `_server_iob` a `_tdd_doses`. Konstanta `_TR = translator("cs")` (ř. 43) bez vlastní identity. Nemá `pytestmark`. Asynchronní případy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini` (V1-08).

<a id="symbol-b77254baa52c240b"></a>
#### `setup_schema`

**ID:** `SYMBOL-b77254baa52c240b` · **Umístění:** `47–49` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 46), která jen předá řízení (`yield`) a nic nepřipraví. Podle docstringu nahrazuje stejnojmennou fixture z `conftest.py`, aby modul nepotřeboval skutečnou databázi; ta se zde nečetla. Žádný případ ji nežádá jménem.

## Modul 4: `test_d1_4_stacking_zname_davky_2026_10_03.py`

**Zdroj:** `backend/tests/test_d1_4_stacking_zname_davky_2026_10_03.py`

Serverový modul hlídá D1-4: podíl „dávka na dávku“ (stacking) se počítá jen ze známých dávek, tedy jmenovatelem jsou dávky se známým aktivním inzulinem před podáním, a report to řekne větou „k z n dávek se známým aktivním inzulinem (u m dávek neznámý)“. Případy volají [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) a [`stacking_jmenovatel_text`](../backend/report-souvislosti.md#symbol-6514aac3c6b81257) přímo; atrapa `_FakeDb` vrací při každém `execute` další IOB z připraveného seznamu. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Modul nepoužívá databázi ani HTTP klienta; žádnou fixture z `backend/tests/conftest.py` jménem nežádá. Pokud tam jsou autouse fixture, ten soubor patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-cfa005719fb4b266"></a>
#### 1. Model: jmenovatel jen ze známých dávek

**ID:** `SYMBOL-cfa005719fb4b266` · **Funkce:** `57–64` · **Původní název:** `test_model_jmenovatel_jen_zname_davky_2026_10_03`

**Příprava:** `_model()`: 60 dávek, IOB 12× 3,0 U, 18× 0,5 U a 30× neznámý. [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) přes `asyncio.run` s `_FakeDb`.

**Požadovaný assert contract:** `total_stacking_events == 12`, `doses_with_iob == 30`, `doses_unknown_iob == 30`, `stacking_pct == 40.0` % a `threshold_used == 1.5` U.

**Meze:** Komentář uvádí dřívějších 20 % (12 / 60); to test neověřuje. Vazba: [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-5f793ad6733b83b1"></a>
#### 2. Všechny dávky bez IOB

**ID:** `SYMBOL-5f793ad6733b83b1` · **Funkce:** `67–71` · **Původní název:** `test_vsechny_davky_bez_iob_2026_10_03`

**Příprava:** Pět dávek po 2,0 U ve stejném čase `T0`, IOB pětkrát `None`.

**Požadovaný assert contract:** `has_data is False`, `doses_with_iob == 0` a `doses_unknown_iob == 5`.

**Meze:** Procento ani počet událostí neasertuje. Vazba: [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-b8d40ce2d5d0c7d7"></a>
#### 3. Bez dávek pole existují

**ID:** `SYMBOL-b8d40ce2d5d0c7d7` · **Funkce:** `74–76` · **Původní název:** `test_bez_davek_pole_existuji_2026_10_03`

**Příprava:** Prázdný seznam dávek a prázdná atrapa.

**Požadovaný assert contract:** `doses_with_iob == 0` a `doses_unknown_iob == 0`.

**Meze:** Ostatní pole neasertuje. Vazba: [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-06a1e70780055d6c"></a>
#### 4. Věta s jmenovatelem

**ID:** `SYMBOL-06a1e70780055d6c` · **Funkce:** `79–84` · **Původní název:** `test_text_jmenovatele_2026_10_03`

**Příprava:** Přímá volání [`stacking_jmenovatel_text`](../backend/report-souvislosti.md#symbol-6514aac3c6b81257).

**Požadovaný assert contract:** Pro 12 událostí, 30 známých a 30 neznámých vrací „12 z 30 dávek se známým aktivním inzulinem (u 30 dávek neznámý)“. Starší tvar jen s `total_stacking_events` vrací prázdný text.

**Meze:** Jen čeština. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-5ffa6a5a355f6b26"></a>
#### 5. Karta i insight s jmenovatelem

**ID:** `SYMBOL-5ffa6a5a355f6b26` · **Funkce:** `111–117` · **Původní název:** `test_karta_a_insight_s_jmenovatelem_2026_10_03`

**Příprava:** HTML `_render(_model_stats())` v češtině.

**Požadovaný assert contract:** Věta o 12 z 30 dávkách je v HTML aspoň dvakrát, HTML obsahuje „Stacking inzulinu: 40% bolusů“ (tučný popisek) a hodnotu „40%“ v kartě.

**Meze:** Komentář vysvětluje, že insight se ukáže, protože 40 % je nad 20 %; samotný práh test nezkouší. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-64b7ce14eeaf6f3d"></a>
#### 6. Procento stackingu bez barvy

**ID:** `SYMBOL-64b7ce14eeaf6f3d` · **Funkce:** `120–126` · **Původní název:** `test_procento_bez_barvy_2026_10_03`

**Příprava:** HTML `_render(_model_stats())` v češtině.

**Požadovaný assert contract:** Hodnota „40%“ v kartě má barvu `#333` a nemá červenou `#C62828`.

**Meze:** **Platí kód.** Docstring (ř. 121) tvrdí, že prahy barvy nad 20 % oranžově a nad 30 % červeně se nemění. Kód (ř. 125–126) ale asertuje, že procento je bez barvy (`#333`) a červené není; komentář na ř. 123–124 to vysvětluje rozhodnutím majitele K-D1-2. Nález FIND-D3-1250 (nízká závažnost). Komentář u definice uvádí dřívější název `test_prahy_barvy_beze_zmeny_2026_10_03`. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-7386f3e902a800bc"></a>
#### 7. Anglický report D1-4

**ID:** `SYMBOL-7386f3e902a800bc` · **Funkce:** `129–134` · **Původní název:** `test_anglicky_report_d1_4_2026_10_03`

**Příprava:** HTML `_render(_model_stats(), locale="en")`; `_czech_hits` z modulu `tests/test_report_en_p3b_2026_09_28.py` (mimo tento balík, nečten).

**Požadovaný assert contract:** HTML obsahuje „12 of 30 doses with known active insulin (unknown for 30 doses)“, neobsahuje „dávek se známým“ ani „neznámý“ a `_czech_hits(html) == []`.

**Meze:** Pravidla `_czech_hits` se zde nečetla. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d1-4-stacking-zname-davky-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d1_4_stacking_zname_davky_2026_10_03.py` · **Umístění:** `1–134` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D1-4 a model 60 dávek (IOB známý u 30, stacking 12: dřív 20 %, nově 40 %). Importuje `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty bez vlastní identity: `UTC` (ř. 27) a `T0` = 20. 9. 2026 08:00 UTC (ř. 28). Docstring zmiňuje běh `--noconftest`; je to projektový pokyn. Nemá `pytestmark`. Asynchronní produkční funkce spouští přes `asyncio.run`, testy samy jsou synchronní.

<a id="symbol-fa91eba4eaa29e9a"></a>
#### `_Vysledek`

**ID:** `SYMBOL-fa91eba4eaa29e9a` · **Umístění:** `31–36` · **Role:** pomocná definice

Náhrada výsledku `db.execute()` s jedinou hodnotou pro `scalar()`. Použití: v definici [`_FakeDb.execute`](#symbol-9cc2c0f7bccc5852).

<a id="symbol-55df643d4e29f5ce"></a>
#### `_Vysledek.__init__`

**ID:** `SYMBOL-55df643d4e29f5ce` · **Umístění:** `32–33` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-fa91eba4eaa29e9a)

Uloží předanou hodnotu `v` beze změny.

<a id="symbol-a6389dda1288892e"></a>
#### `_Vysledek.scalar`

**ID:** `SYMBOL-a6389dda1288892e` · **Umístění:** `35–36` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-fa91eba4eaa29e9a)

Vrátí uloženou hodnotu; `None` znamená podle docstringu `_FakeDb` neznámý IOB. Test ji přímo nevolá.

<a id="symbol-cdd6346237f3f7ac"></a>
#### `_FakeDb`

**ID:** `SYMBOL-cdd6346237f3f7ac` · **Umístění:** `39–46` · **Role:** pomocná definice

Náhrada asynchronní DB session: každé volání `execute` vrátí `_Vysledek` s dalším IOB z připraveného seznamu (U, `None` = neznámý). Dotazy ani parametry nečte, takže test nedokládá obsah SQL. Použití: 3 z 7 případů modulu ([`test_model_jmenovatel_jen_zname_davky_2026_10_03`](#symbol-cfa005719fb4b266), [`test_vsechny_davky_bez_iob_2026_10_03`](#symbol-5f793ad6733b83b1), [`test_bez_davek_pole_existuji_2026_10_03`](#symbol-b8d40ce2d5d0c7d7)); v definici [`_model_stats`](#symbol-00c618608de29f17).

<a id="symbol-40e4fd30a0dafa07"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-40e4fd30a0dafa07` · **Umístění:** `42–43` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-cdd6346237f3f7ac)

Vstup: seznam hodnot IOB. Uloží z něj iterátor.

<a id="symbol-9cc2c0f7bccc5852"></a>
#### `_FakeDb.execute`

**ID:** `SYMBOL-9cc2c0f7bccc5852` · **Umístění:** `45–46` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-cdd6346237f3f7ac)

Přijme libovolné argumenty a vrátí `_Vysledek(next(...))`. Při vyčerpání seznamu by vyhodila `StopIteration`; žádný případ k tomu dávky nepřipraví. Test ji přímo nevolá.

<a id="symbol-42aed82671c9cb98"></a>
#### `_model`

**ID:** `SYMBOL-42aed82671c9cb98` · **Umístění:** `49–54` · **Role:** pomocná definice

Vrátí model z docstringu modulu: 60 dávek po 2,0 U každé 3 h od `T0` a seznam IOB před dávkou 12× 3,0 U, 18× 0,5 U a 30× `None`. Docstring helperu: 12 dávek nad prahem 1,5 U. Použití: 1 z 7 případů modulu ([`test_model_jmenovatel_jen_zname_davky_2026_10_03`](#symbol-cfa005719fb4b266)); v definici [`_model_stats`](#symbol-00c618608de29f17).

<a id="symbol-f2da516a7b7aa6f4"></a>
#### `_render`

**ID:** `SYMBOL-f2da516a7b7aa6f4` · **Umístění:** `87–103` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 80 %, TBR 1 %, TAR 19 %, 4000 měření, průměr 6,5 mmol/l, senzor 95 %) s `advanced` obsahujícím cíl 3,9–10,0 mmol/l, `tir_std_pct` 80 a zadané `stacking_stats` a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v zadaném jazyce. Použití: 3 z 7 případů modulu ([`test_karta_a_insight_s_jmenovatelem_2026_10_03`](#symbol-5ffa6a5a355f6b26), [`test_procento_bez_barvy_2026_10_03`](#symbol-64b7ce14eeaf6f3d), [`test_anglicky_report_d1_4_2026_10_03`](#symbol-7386f3e902a800bc)).

<a id="symbol-00c618608de29f17"></a>
#### `_model_stats`

**ID:** `SYMBOL-00c618608de29f17` · **Umístění:** `106–108` · **Role:** pomocná definice

Spustí [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) nad modelem `_model()` a atrapou `_FakeDb` a vrátí slovník statistik. Použití: 3 z 7 případů modulu ([`test_karta_a_insight_s_jmenovatelem_2026_10_03`](#symbol-5ffa6a5a355f6b26), [`test_procento_bez_barvy_2026_10_03`](#symbol-64b7ce14eeaf6f3d), [`test_anglicky_report_d1_4_2026_10_03`](#symbol-7386f3e902a800bc)).

## Modul 5: `test_d1_5_median_bez_vlastniho_jidla_2026_10_03.py`

**Zdroj:** `backend/tests/test_d1_5_median_bez_vlastniho_jidla_2026_10_03.py`

Serverový modul hlídá D1-5: medián „obvyklé dávky na 10 g“ v souvislostech vysoké glykémie se počítá bez posuzovaného jídla a bez jídel od konce období reportu. Čisté funkce [`_tar_median_u_na_10g`](../backend/report-tar-souvislosti.md#symbol-ddab2d36f988e1e2) a [`_tar_median_bez_vlastniho_d15`](../backend/report-tar-souvislosti.md#symbol-157926c831da4e25) se volají přímo, celý průchod přes [`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2) nad atrapou `_Db`, která vrací řádky v pořadí volání. Docstring uvádí, že služba protokolů jídel ani zmrazené měření se změny netýká. Modul nepoužívá databázi ani HTTP klienta; žádnou fixture z `backend/tests/conftest.py` jménem nežádá. Pokud tam jsou autouse fixture, ten soubor patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-72c4f09a267a8a71"></a>
#### 1. Model: medián bez vlastního a pozdějšího jídla

**ID:** `SYMBOL-72c4f09a267a8a71` · **Funkce:** `80–84` · **Původní název:** `test_model_median_bez_vlastniho_a_pozdejsiho_2026_10_03`

**Příprava:** `_hist([2.0, 2.0, 2.0], [0.5])` v U na 10 g: vlastní 1,0, tři ostatní 2,0 a jedno pozdější 0,5.

**Požadovaný assert contract:** [`_tar_median_u_na_10g`](../backend/report-tar-souvislosti.md#symbol-ddab2d36f988e1e2) nad prvními třemi sloupci vrací `2.0` U na 10 g; [`_tar_median_bez_vlastniho_d15`](../backend/report-tar-souvislosti.md#symbol-157926c831da4e25) s `VLASTNI_ID` a `KONEC` vrací také `2.0`.

**Meze:** V tomto modelu dávají stará i nová funkce stejné číslo; rozdíl ukazuje až další případ. Vazba: [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md).

<a id="symbol-5619299eebf97acc"></a>
#### 2. Medián se změní, když převáží pozdější jídla

**ID:** `SYMBOL-5619299eebf97acc` · **Funkce:** `87–92` · **Původní název:** `test_median_se_zmeni_kdyz_pozdejsi_prevazi_2026_10_03`

**Příprava:** `_hist([2.0, 2.0, 2.0], [0.5, 0.5, 0.5])`.

**Požadovaný assert contract:** [`_tar_median_u_na_10g`](../backend/report-tar-souvislosti.md#symbol-ddab2d36f988e1e2) vrací `1.0` U na 10 g, [`_tar_median_bez_vlastniho_d15`](../backend/report-tar-souvislosti.md#symbol-157926c831da4e25) vrací `2.0`.

**Meze:** Jen jedna sada hodnot. Vazba: [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md).

<a id="symbol-a416444958d126ca"></a>
#### 3. Po vyloučení málo jídel znamená „nevíme“

**ID:** `SYMBOL-a416444958d126ca` · **Funkce:** `95–99` · **Původní název:** `test_po_vylouceni_malo_jidel_nevime_2026_10_03`

**Příprava:** `_hist([2.0, 2.0], [])`: vlastní a dvě ostatní jídla.

**Požadovaný assert contract:** [`_tar_median_u_na_10g`](../backend/report-tar-souvislosti.md#symbol-ddab2d36f988e1e2) vrací `2.0`, [`_tar_median_bez_vlastniho_d15`](../backend/report-tar-souvislosti.md#symbol-157926c831da4e25) vrací `None`.

**Meze:** Minimum 3 jídel uvádí docstring; test zkouší jen 2 zbylá. Vazba: [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md).

<a id="symbol-2cc307a8dd34d3bf"></a>
#### 4. Starší tvar řádku bez času

**ID:** `SYMBOL-2cc307a8dd34d3bf` · **Funkce:** `102–105` · **Původní název:** `test_starsi_tvar_radku_bez_casu_2026_10_03`

**Příprava:** Čtyři řádky se třemi sloupci: vlastní 5,0 U na 50 g a tři po 10,0 U na 50 g.

**Požadovaný assert contract:** [`_tar_median_bez_vlastniho_d15`](../backend/report-tar-souvislosti.md#symbol-157926c831da4e25) vrací `2.0` U na 10 g.

**Meze:** Že se vlastní jídlo vyloučí, plyne z výsledku 2,0; řádky bez času se nevylučují podle konce období. Vazba: [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md).

<a id="symbol-feeb877d0a8971c8"></a>
#### 5. Model v souvislostech: menší dávka než obvykle

**ID:** `SYMBOL-feeb877d0a8971c8` · **Funkce:** `110–114` · **Původní název:** `test_model_mensi_davka_nez_obvykle_2026_10_03`

**Příprava:** `_spust(_hist([2.0, 2.0, 2.0], [0.5]), period_to=KONEC)`.

**Požadovaný assert contract:** `root_cause == "Mensi davka nez obvykle"`, `souvislost["u_na_10g"] == 1.0` a `souvislost["obvykle_u_na_10g"] == 2.0` (U na 10 g).

**Meze:** Docstring modulu skládá verdikt jako 1,0 pod 0,8 × 2,0; práh 0,8 test nezkouší. Vazba: [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md), [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-07a8e3551afc2499"></a>
#### 6. Pozdější jídla by změnila verdikt

**ID:** `SYMBOL-07a8e3551afc2499` · **Funkce:** `117–121` · **Původní název:** `test_pozdejsi_jidla_by_zmenila_verdikt_2026_10_03`

**Příprava:** `_spust(_hist([2.0, 2.0, 2.0], [0.5, 0.5, 0.5]), period_to=KONEC)`.

**Požadovaný assert contract:** `root_cause == "Mensi davka nez obvykle"` a `obvykle_u_na_10g == 2.0`.

**Meze:** Dřívější verdikt „Po jidle“ z docstringu test neověřuje. Vazba: [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md), [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-31b3e0d9e2432b20"></a>
#### 7. Cache podle názvu vylučuje každé jídlo zvlášť

**ID:** `SYMBOL-31b3e0d9e2432b20` · **Funkce:** `124–142` · **Původní název:** `test_cache_podle_nazvu_vylucuje_kazde_jidlo_zvlast_2026_10_03`

**Příprava:** Dvě epizody po dvou záznamech jídla „Obed“ (id 100 s 5,0 U a id 101 s 10,0 U na 50 g) a historie pěti řádků (id 100 až 104). Atrapa `_Db` s pěti sadami; [`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2) s epizodami v pořadí `ev2`, `ev1` a `period_to=KONEC`.

**Požadovaný assert contract:** `db.calls == 5` (historie se čte jednou). `ev1` má `root_cause == "Mensi davka nez obvykle"` a `obvykle_u_na_10g == 2.0`; `ev2` má `root_cause == "Po jidle"`.

**Meze:** Komentář vykládá `ev2` jako 2,0 U na 10 g proti mediánu 2,0; test asertuje jen kategorii. Vazba: [CALC-REPORT-TAR-USUAL-DOSE](../../technika/report-tar-souvislosti.md), [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d1-5-median-bez-vlastniho-jidla-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d1_5_median_bez_vlastniho_jidla_2026_10_03.py` · **Umístění:** `1–142` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D1-5 a model jídla. Importuje `routers.export_report` jako `er`. Konstanty bez vlastní identity: `UTC` (ř. 27), `BASE` = 15. 9. 2026 00:00 UTC (ř. 28), `KONEC` = `BASE` + 1 den jako exkluzivní konec období (ř. 29), `JIDLO_T` = `BASE` + 11 h jako čas posuzovaného jídla (ř. 30) a `VLASTNI_ID = 100` (ř. 31). Docstring zmiňuje běh `--noconftest`. Nemá `pytestmark`. Asynchronní [`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2) spouští přes `asyncio.run`.

<a id="symbol-20c73f6793bb6dba"></a>
#### `_ts`

**ID:** `SYMBOL-20c73f6793bb6dba` · **Umístění:** `34–35` · **Role:** pomocná definice

Vrátí `BASE` posunutý o zadaný počet minut. Použití: žádný případ ani helper modulu ho nevolá (0 z 7 případů).

<a id="symbol-cd7db5f4a187b001"></a>
#### `_Res`

**ID:** `SYMBOL-cd7db5f4a187b001` · **Umístění:** `38–43` · **Role:** pomocná definice

Náhrada výsledku `db.execute()` s řádky pro `fetchall()`. Použití: v definici [`_Db.execute`](#symbol-de90401e86771597).

<a id="symbol-5b5c68797286ca65"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-5b5c68797286ca65` · **Umístění:** `39–40` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-cd7db5f4a187b001)

Uloží předané řádky.

<a id="symbol-2e48bae8a5e48a4d"></a>
#### `_Res.fetchall`

**ID:** `SYMBOL-2e48bae8a5e48a4d` · **Umístění:** `42–43` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-cd7db5f4a187b001)

Vrátí kopii uložených řádků jako seznam. Test ji přímo nevolá.

<a id="symbol-680fc9e7a1df7f0f"></a>
#### `_Db`

**ID:** `SYMBOL-680fc9e7a1df7f0f` · **Umístění:** `46–56` · **Role:** pomocná definice

Náhrada asynchronní DB session: vrací připravené sady řádků v pořadí volání (docstring: jídla, dávky, stres, IOB, historie) a počítá volání v `calls`. Dotazy nečte. Použití: 1 z 7 případů modulu ([`test_cache_podle_nazvu_vylucuje_kazde_jidlo_zvlast_2026_10_03`](#symbol-31b3e0d9e2432b20)); v definici [`_spust`](#symbol-b195078c59b9fe15).

<a id="symbol-cfd67ae9fe03a205"></a>
#### `_Db.__init__`

**ID:** `SYMBOL-cfd67ae9fe03a205` · **Umístění:** `49–51` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-680fc9e7a1df7f0f)

Uloží kopii seznamu sad řádků a nastaví `calls = 0`.

<a id="symbol-de90401e86771597"></a>
#### `_Db.execute`

**ID:** `SYMBOL-de90401e86771597` · **Umístění:** `53–56` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-680fc9e7a1df7f0f)

Asertuje, že zbývá připravený výsledek (jinak selže se zprávou „Test nepripravil dost vysledku“), zvýší `calls` o 1 a vrátí `_Res` s první sadou. Test ji přímo nevolá.

<a id="symbol-05aa5c550b1dd0f6"></a>
#### `_hist`

**ID:** `SYMBOL-05aa5c550b1dd0f6` · **Umístění:** `59–66` · **Role:** pomocná definice

Sestaví řádky historie `(id, g, U, čas)`, vždy 50 g: posuzované jídlo `VLASTNI_ID` s 5,0 U (1,0 U na 10 g) v čase `JIDLO_T`, pak ostatní jídla s id od 200 po jednom dni před `BASE` a pozdější jídla s id od 300 po jednom dni po `KONEC`. Hodnoty zadává v U na 10 g a násobí 5. Použití: 5 z 7 případů modulu ([`test_model_median_bez_vlastniho_a_pozdejsiho_2026_10_03`](#symbol-72c4f09a267a8a71), [`test_median_se_zmeni_kdyz_pozdejsi_prevazi_2026_10_03`](#symbol-5619299eebf97acc), [`test_po_vylouceni_malo_jidel_nevime_2026_10_03`](#symbol-a416444958d126ca), [`test_model_mensi_davka_nez_obvykle_2026_10_03`](#symbol-feeb877d0a8971c8), [`test_pozdejsi_jidla_by_zmenila_verdikt_2026_10_03`](#symbol-07a8e3551afc2499)).

<a id="symbol-b195078c59b9fe15"></a>
#### `_spust`

**ID:** `SYMBOL-b195078c59b9fe15` · **Umístění:** `69–75` · **Role:** pomocná definice

Vytvoří jednu epizodu se začátkem 60 min po `JIDLO_T` a hodinou 12, atrapu `_Db` s pěti sadami (jídlo „Obed“ 50 g s `MealEvent.id` 100, dávka 5,0 U, dvě prázdné sady a zadaná historie) a spustí [`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2) s prázdnými dalšími vstupy a `{"detected": False}`. Vrátí upravenou epizodu; klíčové argumenty předá dál. Použití: 2 z 7 případů modulu ([`test_model_mensi_davka_nez_obvykle_2026_10_03`](#symbol-feeb877d0a8971c8), [`test_pozdejsi_jidla_by_zmenila_verdikt_2026_10_03`](#symbol-07a8e3551afc2499)).

## Modul 6: `test_d6_5_hlavicka_kompenzace_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_5_hlavicka_kompenzace_2026_10_05.py`

Serverový modul hlídá D6-5 v HTML reportu: hlavička kompenzace jen jako „čas v rozmezí X % … cíl ≥ 70 % splněn / nesplněn“ se dvěma barvami a citací, hypo větev s citací, klíčová zjištění bez slovních stupňů a zóny GRI A až E s citací. Případy hledají v HTML pevné vzory přes `_hlavicky`, `_zjisteni`, `_gri_karta` a `_gri_tabulka`. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Zónu GRI dosazuje [`gri_zone`](../backend/glykemicka-knihovna.md#symbol-8dfc623b0b9d4177). Konstanty modulu `_SLOVNI` (ř. 34–35, staré slovní stupně) a `_CIT` (ř. 36, vzor citace) nemají vlastní identitu. Modul nepoužívá databázi ani HTTP klienta; žádnou fixture z `backend/tests/conftest.py` jménem nežádá. Pokud tam jsou autouse fixture, ten soubor patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-435a07b50fe5efd3"></a>
#### 1. Hlavička při TIR 90 % a GMI 6,2 % bez „Výborná“

**ID:** `SYMBOL-435a07b50fe5efd3` · **Funkce:** `94–102` · **Původní název:** `test_hlavicka_tir_90_gmi_6_2_bez_vyborna_2026_10_05`

**Příprava:** `_render(tir=90.0, gmi=6.2)` a obě hlavičky z `_hlavicky`.

**Požadovaný assert contract:** Žádné slovo z `_SLOVNI` v textu; text začíná „Čas v rozmezí 90,0 % (3,9–10,0) — cíl ≥ 70 % splněn“ (znaky jako HTML entity), za „splněn“ následuje citace a barva je `#C8E6C9`.

**Meze:** Docstring popisuje dřívější text; to se neověřuje. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-0c795ceccde71725"></a>
#### 2. Hlavička při TIR 60 % „nesplněn“

**ID:** `SYMBOL-0c795ceccde71725` · **Funkce:** `105–111` · **Původní název:** `test_hlavicka_tir_60_nesplnen_2026_10_05`

**Příprava:** `_render(tir=60.0)`.

**Požadovaný assert contract:** Bez „Přijatelná“; text obsahuje „Čas v rozmezí 60,0 % (3,9–10,0) — cíl ≥ 70 % nesplněn“ s citací a barva je `#FFE082`.

**Meze:** Jen jedna hodnota pod cílem. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-d8465af580319666"></a>
#### 3. Hlavičku nerozhoduje GMI ani prahy 85 a 50 %, jen dvě barvy

**ID:** `SYMBOL-d8465af580319666` · **Funkce:** `114–126` · **Původní název:** `test_hlavicka_bez_gmi_a_prahu_85_50_jen_dve_barvy_2026_10_05`

**Příprava:** Čtyři kombinace TIR a GMI: 75 % a 8,0 %, 95 % a 7,5 % (splněno), 60 % a 6,0 %, 40 % a 6,0 % (nesplněno).

**Požadovaný assert contract:** Text obsahuje „cíl ≥ 70 % splněn“ nebo „nesplněn“ podle očekávání, žádné slovo z `_SLOVNI`, a množina barev obou hlaviček je přesně `{"#C8E6C9", "#FFE082"}`.

**Meze:** Hranici přesně 70 % netestuje. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-d38853637a11cf1e"></a>
#### 4. Hypo větev hlavičky s citací

**ID:** `SYMBOL-d38853637a11cf1e` · **Funkce:** `129–137` · **Původní název:** `test_hlavicka_tbr_6_hypo_vetev_s_citaci_2026_10_05`

**Příprava:** `_render(tir=85.0, tbr1=6.0)`; potom `tbr1=2.0` a `tbr2=1.0`.

**Požadovaný assert contract:** Při TBR 6 % text začíná „Zvýšené hypoglykemické riziko“ s citací, bez „Čas v rozmezí“, barva `#FFCDD2`. Při `tbr1=2.0` a `tbr2=1.0` (pod 3,9 a pod 3,0 mmol/l) je v hero hlavičce také „Zvýšené hypoglykemické riziko“.

**Meze:** Komentář říká, že podmínka pod 3,0 ≥ 1 % je beze změny; hranice se netestují. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-20e1d2eb157ef2e3"></a>
#### 5. Bez mezinárodního TIR hlavička beze změny

**ID:** `SYMBOL-20e1d2eb157ef2e3` · **Funkce:** `140–143` · **Původní název:** `test_hlavicka_bez_mezinarodniho_tir_beze_zmeny_2026_10_05`

**Příprava:** `_render(tir=90.0, tir_std=None, target_high=13.0)`.

**Požadovaný assert contract:** Text je přesně „Kompenzaci podle TIR nelze hodnotit (chybí mezinárodní TIR)“ s bílým kruhem jako entitou a barva `#E0E0E0`.

**Meze:** Jen vlastní horní cíl 13,0 mmol/l. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-8973d2239f4ce0af"></a>
#### 6. Vlastní cíl: hodnotí se mezinárodní TIR

**ID:** `SYMBOL-8973d2239f4ce0af` · **Funkce:** `146–150` · **Původní název:** `test_hlavicka_vlastni_cil_hodnoti_mezinarodni_tir_2026_10_05`

**Příprava:** `_render(tir=90.0, tir_std=60.0, target_high=13.0)`.

**Požadovaný assert contract:** Obě hlavičky obsahují „Čas v rozmezí 60,0 %“ a „nesplněn“.

**Meze:** Neověřuje, že číslo 90 v hlavičce chybí. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-0384d9510f60ab9a"></a>
#### 7. Klíčové zjištění při TIR 92 %: jedno „splňuje cíl“

**ID:** `SYMBOL-0384d9510f60ab9a` · **Funkce:** `155–164` · **Původní název:** `test_zjisteni_tir_92_jedno_splnuje_cil_2026_10_05`

**Příprava:** Zjištění z `_render(tir=92.0)` filtrovaná na „splňuje cíl“.

**Požadovaný assert contract:** Aspoň jedno takové zjištění; každé začíná „TIR 92,0 % splňuje cíl ≥ 70 %“ s citací za „70 %“. HTML neobsahuje tučné „Výborná kompenzace:“ ani „výrazně nad cílem“.

**Meze:** Název slibuje jedno zjištění; test vyžaduje aspoň jedno. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-eb61f70b1dd49701"></a>
#### 8. Zjištění při TIR 75 % bez „Dobra kompenzace“

**ID:** `SYMBOL-eb61f70b1dd49701` · **Funkce:** `167–172` · **Původní název:** `test_zjisteni_tir_75_bez_dobra_kompenzace_2026_10_05`

**Příprava:** `_render(tir=75.0, gmi=6.8)`; potom `_render(tir=60.0)`.

**Požadovaný assert contract:** Bez tučného „Dobrá kompenzace:“; obsahuje „TIR 75,0 % splňuje cíl ≥ 70 %“ těsně před citací. Při TIR 60 % žádné „% splňuje cíl ≥“.

**Meze:** Text je porovnán s HTML entitami. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-bebc6b86687ca6a4"></a>
#### 9. GRI 15: zóna A s citací

**ID:** `SYMBOL-bebc6b86687ca6a4` · **Funkce:** `187–202` · **Původní název:** `test_gri_15_zona_a_s_citaci_2026_10_05`

**Příprava:** `_render(gri=15.0)`, úseky `_gri_karta` a `_gri_tabulka`.

**Požadovaný assert contract:** Karta má „zóna A“ s citací a bez „Výborná“; HTML nemá „0-20 = výborná“; tabulka má „zóny A–E: A 0–20 … E 81–100“ s citací a „Výsledek: zóna A“ v neutrální barvě `#455A64`, ne zelené `#2E7D32`, bez „Výborná“. V kartě a tabulce je právě jedno číslo citace.

**Meze:** Komentář uvádí změnu barvy zóny z D7-6 (6. 10. 2026). Číslo citace L4-06 test neověřuje, jen jeho jedinečnost. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-32847b14337b7d97"></a>
#### 10. Zóny GRI A až E podle hranic

**ID:** `SYMBOL-32847b14337b7d97` · **Funkce:** `207–212` · **Dekorátor:** ř. 205–206 · **Původní název:** `test_gri_zony_a_az_e_podle_hranic_2026_10_05`

**Příprava:** Pět sad parametrů `gri, zona`: 20 A, 30 B, 50 C, 70 D, 90 E.

**Požadovaný assert contract:** Karta obsahuje „zona X“ s citací a karta ani tabulka nemají slova „Výborná“, „Dobra“, „Přijatelná“, „Špatná“, „Velmi špatná“ jako samostatný text.

**Meze:** Testuje jen jednu hodnotu na zónu; hranice 20/21 atd. přímo netestuje. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-e1ea26d97851bbab"></a>
#### 11. Legenda mapy jídel zůstává (S5-53)

**ID:** `SYMBOL-e1ea26d97851bbab` · **Funkce:** `215–224` · **Původní název:** `test_legenda_mapy_jidel_zustava_s5_53_2026_10_05`

**Příprava:** Importuje `locales.cs`, `locales.en` a zdrojový text `routers.report_html` přes `inspect.getsource`.

**Požadovaný assert contract:** Klíč `report.p3b.good_compensation` je česky „Dobra kompenzace“ a anglicky „Good compensation“; zdroj rendereru obsahuje „Dobra kompenzace“ aspoň jednou a neobsahuje literál se zaškrtnutím a „Dobra kompenzace“.

**Meze:** Test čte zdrojový text modulu, ne vykreslený report; docstring uvádí plán změny až v D7/D8. Vazba: bez medicínské hodnoty; jde o text, překlad nebo zdrojový řetězec.

<a id="symbol-1c46ac4d13b59f1b"></a>
#### 12. Anglický report D6-5 bez češtiny

**ID:** `SYMBOL-1c46ac4d13b59f1b` · **Funkce:** `232–245` · **Dekorátor:** ř. 229–231 · **Původní název:** `test_anglicky_report_bez_cestiny_d6_5_2026_10_05`

**Příprava:** Čtyři sady `tir, tbr1, gri, tir_std, th`: (90, 0,5, 15, „=“, 10,0), (60, 0,5, 55, „=“, 10,0), (85, 6,0, 90, „=“, 10,0), (90, 0,5, 30, `None`, 13,0); HTML anglicky; `_czech_hits` z modulu `tests/test_report_en_p3b_2026_09_28.py` (mimo tento balík, nečten).

**Požadovaný assert contract:** `_czech_hits(html) == []`, HTML bez osmi českých výrazů („Čas v rozmezí“, „splněn“ atd.), karta GRI s „zone A“ až „zone E“ a citací. Pokud `tir_std == "="` a TBR pod 4 %, hero hlavička obsahuje „target ≥ 70 % met“ právě při TIR ≥ 70 a „not met“ právě při TIR pod 70.

**Meze:** Pravidla `_czech_hits` se zde nečetla. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-GRI](../../medicina/statistiky.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d6-5-hlavicka-kompenzace-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_5_hlavicka_kompenzace_2026_10_05.py` · **Umístění:** `1–245` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D6-5 (hlavička, klíčová zjištění, GRI) a modely TIR 90 % a GMI 6,2 %, TIR 60 %, TBR 6 % a GRI 15. Importuje `re`, `pytest`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `services.glucose_stats` jako `gs`. Konstanty `UTC`, `_SLOVNI` a `_CIT` (ř. 32–36) bez vlastní identity. Dva případy mají dekorátor `pytest.mark.parametrize`. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-4d7f3c87c4591439"></a>
#### `_blok`

**ID:** `SYMBOL-4d7f3c87c4591439` · **Umístění:** `39–42` · **Role:** pomocná definice

Vrátí pevný souhrn časového bloku: TIR 80 %, TBR 0,5 % a 0 %, TAR 19,5 %, průměr 7,0 mmol/l, 500 měření, pod cílem 0,5 % a minimum 3,5 mmol/l. Použití: v definici [`_render`](#symbol-c2897169c52b80cf).

<a id="symbol-c2897169c52b80cf"></a>
#### `_render`

**ID:** `SYMBOL-c2897169c52b80cf` · **Umístění:** `45–69` · **Role:** pomocná definice

Klíčové vstupy: `tir` (výchozí 90 %), `tbr1` (0,5 %), `tbr2` (0 %), `gmi` (6,2 %), `gri` (15), `tir_std` (`"="` znamená stejné jako `tir`, `None` vynechá), `target_high` (10,0 mmol/l) a jazyk. Sestaví `advanced` s cílem 3,9 mmol/l až `target_high`, třemi bloky `_blok()` a nulovými hypy, CGM souhrn s TAR jako `max(0.0, 100.0 - tir - tbr1)`, 4000 měřeními a zónou GRI z [`gri_zone`](../backend/glykemicka-knihovna.md#symbol-8dfc623b0b9d4177), a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Použití: 11 z 12 případů modulu (bez [`test_legenda_mapy_jidel_zustava_s5_53_2026_10_05`](#symbol-e1ea26d97851bbab)).

<a id="symbol-79b1f86f2986e165"></a>
#### `_hlavicky`

**ID:** `SYMBOL-79b1f86f2986e165` · **Umístění:** `72–85` · **Role:** pomocná definice

Dvěma regulárními výrazy najde v HTML štítek hodnocení v hlavičce (hero) a v lékařském souhrnu a vrátí dvojice (barva pozadí, text). Pokud vzor chybí, sám selže asercí. Použití: 7 z 12 případů modulu ([`test_hlavicka_tir_90_gmi_6_2_bez_vyborna_2026_10_05`](#symbol-435a07b50fe5efd3), [`test_hlavicka_tir_60_nesplnen_2026_10_05`](#symbol-0c795ceccde71725), [`test_hlavicka_bez_gmi_a_prahu_85_50_jen_dve_barvy_2026_10_05`](#symbol-d8465af580319666), [`test_hlavicka_tbr_6_hypo_vetev_s_citaci_2026_10_05`](#symbol-d38853637a11cf1e), [`test_hlavicka_bez_mezinarodniho_tir_beze_zmeny_2026_10_05`](#symbol-20e1d2eb157ef2e3), [`test_hlavicka_vlastni_cil_hodnoti_mezinarodni_tir_2026_10_05`](#symbol-8973d2239f4ce0af), [`test_anglicky_report_bez_cestiny_d6_5_2026_10_05`](#symbol-1c46ac4d13b59f1b)).

<a id="symbol-d9b893e690058aff"></a>
#### `_zjisteni`

**ID:** `SYMBOL-d9b893e690058aff` · **Umístění:** `88–89` · **Role:** pomocná definice

Vrátí texty všech řádků se stylem `border-bottom:1px solid #f0f0f0`, tedy položky klíčových zjištění podle vzoru v HTML. Použití: 1 z 12 případů modulu ([`test_zjisteni_tir_92_jedno_splnuje_cil_2026_10_05`](#symbol-0384d9510f60ab9a)).

<a id="symbol-cd7d08d4ba942957"></a>
#### `_gri_karta`

**ID:** `SYMBOL-cd7d08d4ba942957` · **Umístění:** `177–179` · **Role:** pomocná definice

Vyřízne z HTML úsek karty GRI od nadpisu „GRI“ po nejbližší `</div></div>`. Použití: 3 z 12 případů modulu ([`test_gri_15_zona_a_s_citaci_2026_10_05`](#symbol-bebc6b86687ca6a4), [`test_gri_zony_a_az_e_podle_hranic_2026_10_05`](#symbol-32847b14337b7d97), [`test_anglicky_report_bez_cestiny_d6_5_2026_10_05`](#symbol-1c46ac4d13b59f1b)).

<a id="symbol-52c6dd2d6155d931"></a>
#### `_gri_tabulka`

**ID:** `SYMBOL-52c6dd2d6155d931` · **Umístění:** `182–184` · **Role:** pomocná definice

Vyřízne z HTML úsek tabulky od buňky „GRI (Glycemia Risk Index)“ po druhý následující konec řádku tabulky. Použití: 2 z 12 případů modulu ([`test_gri_15_zona_a_s_citaci_2026_10_05`](#symbol-bebc6b86687ca6a4), [`test_gri_zony_a_az_e_podle_hranic_2026_10_05`](#symbol-32847b14337b7d97)).

## Modul 7: `test_d6_6_inzulin_bazal_nalacno_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_6_inzulin_bazal_nalacno_2026_10_05.py`

Serverový modul hlídá D6-6 v HTML reportu: inzulin na kg, podíl bazálu, glykémie nalačno a pravidlo 15-15, vždy bez hodnoticích barev a se zdrojovou citací (L1-18 ADA 2026 oddíl 9, L1-19 Holt 2021, L4-20). Konstanta `DNES` (ř. 45–54) je seznam starých textů, které se v reportu nesmí objevit; `_ZDROJE_MD` (ř. 42) míří na `docs/audit-medicinsky-2026-10/ZDROJE.md`, který se v tomto balíku nečetl. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Osm případů importuje helpery z jiných testových modulů (`test_report_b19_2026_10_02`, `test_b20_6_zotaveni_2026_10_03`, `test_report_texty_2026_09_2x`, `test_d2_3_zotaveni_bez_hodnoceni_2026_10_03`, `test_d6_4a_rady_k_davce_sablona_2026_10_05`, `test_report_en_p3b_2026_09_28`); ty jsou mimo tento balík a nečetly se. Modul nepoužívá databázi ani HTTP klienta; žádnou fixture z `backend/tests/conftest.py` jménem nežádá. Pokud tam jsou autouse fixture, ten soubor patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-9c813025085c63f6"></a>
#### 1. Registr zdrojů: texty L1-18 a L1-19

**ID:** `SYMBOL-9c813025085c63f6` · **Funkce:** `118–130` · **Původní název:** `test_registr_l1_18_a_l1_19_text_ze_zadani_2026_10_05`

**Příprava:** Přímé čtení slovníku `rz.ZDROJE`.

**Požadovaný assert contract:** `L1-18` je přesná bibliografická citace ADA Standards of Care 2026, oddíl 9 (Diabetes Care 2026;49 Suppl 1:S183–S215); `L1-19` je přesná citace konsenzu Holt a kol. 2021 (Diabetologia 2021;64(12):2609–2652). Klíč `L2-45` v registru není a text „Holt RIG“ je v registru právě jednou.

**Meze:** Test porovnává řetězce, ne obsah zdrojů. Vazba: bez výpočetní karty; jde o bibliografické řetězce, k nimž patří [registr zdrojů](../../medicina/zdroje.md).

<a id="symbol-0bb666b2e2554bee"></a>
#### 2. Strážní test registru a ZDROJE.md

**ID:** `SYMBOL-0bb666b2e2554bee` · **Funkce:** `133–138` · **Původní název:** `test_strazni_test_registru_zeleny_2026_10_05`

**Příprava:** Zavolá `test_b19_7_registr_jen_ze_zdroje_md_2026_10_02` z modulu `tests/test_report_b19_2026_10_02.py` (mimo tento balík, nečten) a přečte `_ZDROJE_MD`.

**Požadovaný assert contract:** Volaný test nevyhodí výjimku; `ZDROJE.md` obsahuje větu o `cit("L1-18")` jako sekci 9 a větu, že L2-45 je tentýž článek jako L1-19.

**Meze:** Co volaný test kontroluje, se zde nečetlo. Soubor `ZDROJE.md` se nečetl. Vazba: bez medicínské hodnoty; jde o text, překlad nebo zdrojový řetězec.

<a id="symbol-b8653d9b82205c00"></a>
#### 3. TDD 0,8 U/kg bez verdiktu, s rozmezím ADA

**ID:** `SYMBOL-b8653d9b82205c00` · **Funkce:** `143–157` · **Původní název:** `test_tdd_kg_0_8_bez_verdiktu_s_rozmezim_ada_2026_10_05`

**Příprava:** `_render(_adv(tdd_kg=0.8, interp="vysoká"))`; číslo citace L1-18 z `_cislo_zdroje`.

**Požadovaný assert contract:** Řádek „TDD/kg:“ obsahuje „0,80 U/kg/den“, žádnou z barev `#C62828`, `#2E7D32`, `#F57F17` a větu „ADA 2026 uvádí běžně 0,4–1,0 U/kg/den“. Věta je v HTML přesně třikrát a za každým výskytem stojí citace L1-18. HTML nemá „Vysoká potřeba“ ani šest dalších starých výrazů.

**Meze:** Komentář umisťuje tři výskyty do profilu, karty TDD a tabulky; test je počítá, ale neověřuje místo. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md), [CALC-REPORT-PROFILE-CONTEXT](../../technika/report-souhrnne-ukazatele.md).

<a id="symbol-2b312df6c1da4bd5"></a>
#### 4. Rozmezí TDD na kg z konstanty

**ID:** `SYMBOL-2b312df6c1da4bd5` · **Funkce:** `160–163` · **Původní název:** `test_tdd_kg_rozmezi_z_konstanty_2026_10_05`

**Příprava:** `monkeypatch` nastaví `rh.TDD_KG_ADA_D66` na `(0.3, 1.2)`; `_render(_adv(tdd_kg=0.5, interp="norma"))`.

**Požadovaný assert contract:** HTML obsahuje „ADA 2026 uvádí běžně 0,3–1,2 U/kg/den“.

**Meze:** Původní hodnotu konstanty test neasertuje. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md).

<a id="symbol-990acaad1c9c9172"></a>
#### 5. Bazál 25 % bez „pouze“ a bez červené

**ID:** `SYMBOL-990acaad1c9c9172` · **Funkce:** `172–188` · **Původní název:** `test_bazal_25_bez_pouze_a_bez_cervene_2026_10_05`

**Příprava:** `_render(_adv(basal=25.0, fasting=8.0))`; číslo citace L1-18.

**Požadovaný assert contract:** Mimo „POUZE ORIENTAČNÍ“ není v HTML „pouze“. Box s větou `_bazal_veta(25)` nemá červenou ani zelenou (`#C62828`, `#FFEBEE`, `#2E7D32`, `#E8F5E9`). Klíčové zjištění „Bazální inzulin: 25 % celkové denní dávky“ s informační ikonou. Text „25 % celkové denní dávky (ADA 2026 uvádí 30–50 %)“ je v HTML aspoň pětkrát a za „30–50 %)“ stojí vždy citace L1-18. Šest starých výrazů chybí.

**Meze:** Komentář vyjmenovává pět míst výskytu; test je jen počítá. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md).

<a id="symbol-9247a9e82cdb2799"></a>
#### 6. Bazál jedno znění bez zelené i nad 50 %

**ID:** `SYMBOL-9247a9e82cdb2799` · **Funkce:** `192–205` · **Dekorátor:** ř. 191 · **Původní název:** `test_bazal_jedno_zneni_bez_zelene_i_nad_50_2026_10_05`

**Příprava:** Tři sady `basal, status`: 40 % `ok`, 55 % a 65 % `high`; stav se přepíše ve vstupu.

**Požadovaný assert contract:** Box s větou `_bazal_veta` nemá `#E8F5E9`, `#2E7D32`, `#FFF3E0` ani zaškrtnutí. Při bazálu nad 60 % (jen 65 %) HTML obsahuje větu bazálu a „. Noční profil: nalačno 6,0 mmol/L, noční TIR 97%. Probrat s lékařem.“ a nemá „(nad 60%)“ ani „typické rozmezí do 50%“.

**Meze:** Práh 60 % podle komentáře beze změny; hranici netestuje. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md).

<a id="symbol-b3a780f0d5af0cbd"></a>
#### 7. Chybějící podíl bazálu není 0 %

**ID:** `SYMBOL-b3a780f0d5af0cbd` · **Funkce:** `208–214` · **Původní název:** `test_bazal_chybi_data_neni_nula_2026_10_05`

**Příprava:** `_adv()` s prázdným `basal_bolus`.

**Požadovaný assert contract:** HTML obsahuje „Bazální inzulin: podíl v celkové denní dávce nelze spočítat (chybí data o dávkách).“ a nemá „v doporučeném rozmezí“.

**Meze:** Jen úplně prázdný slovník. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md).

<a id="symbol-418528905d78e538"></a>
#### 8. Poznámka M232 hned za kartou bazálu

**ID:** `SYMBOL-418528905d78e538` · **Funkce:** `227–244` · **Původní název:** `test_m232_poznamka_hned_za_kartou_bazalu_2026_10_05`

**Příprava:** `_render(_adv(basal=20.0, fasting=6.0, night_tir=90.0))`; noční TBR výchozí 0,5 %; úsek za kartou z `_m232_karta_a_poznamka`.

**Požadovaný assert contract:** Úsek začíná `div` s pozadím `#ECEFF1`; poznámka obsahuje „Pozn.: Ranní glykemie nalačno (median) 6,0 mmol/L (02–05h), noční TBR 0,5 %, noční TIR 90 %. Popis dat — probrat s lékařem.“ (s entitami) bez zelené. Box „Klinický kontext:“ v plném reportu má `#ECEFF1`, ne zelenou, obsahuje obdobnou větu a HTML nemá „může souviset“; box nemá „IF vzorec“.

**Meze:** Práh M232 pod 25 % uvádí docstring; test zkouší jen 20 %. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md), [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-f8a97ec63300f6d0"></a>
#### 9. M232 se řídí příznakem, ne textem karty

**ID:** `SYMBOL-f8a97ec63300f6d0` · **Funkce:** `247–250` · **Původní název:** `test_m232_podle_priznaku_ne_textu_karty_2026_10_05`

**Příprava:** Čte zdrojový text `routers/report_html.py` přes `Path(rh.__file__)`.

**Požadovaný assert contract:** Zdroj neobsahuje podmínku `"Bazální inzulin tvoří pouze" in _at` a obsahuje `_at == _bazal_nizky_rule_txt_d66`.

**Meze:** Test hledá text ve zdroji, chování nespouští. Vazba: bez medicínské hodnoty; jde o text, překlad nebo zdrojový řetězec.

<a id="symbol-54acc9d39c109b31"></a>
#### 10. M232 jen při nalačno 4,4 až 7,2 mmol/l

**ID:** `SYMBOL-54acc9d39c109b31` · **Funkce:** `254–257` · **Dekorátor:** ř. 253 · **Původní název:** `test_m232_rozmezi_nalacno_4_4_az_7_2_2026_10_05`

**Příprava:** Čtyři sady `fasting, ma_byt`: 4,3 ne, 4,4 ano, 7,2 ano, 7,3 ne (mmol/l); bazál 20 %, noční TIR 90 %.

**Požadovaný assert contract:** Přítomnost poznámky „Pozn.: Ranní glykemie nalačno (median)“ i boxu „Klinický kontext:“ odpovídá `ma_byt`.

**Meze:** Krajní hodnoty po 0,1 mmol/l. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md), [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md).

<a id="symbol-2db314f0b362406c"></a>
#### 11. M232 a R20 nic při nočním TBR nad cílem nebo neznámém

**ID:** `SYMBOL-2db314f0b362406c` · **Funkce:** `261–264` · **Dekorátor:** ř. 260 · **Původní název:** `test_m232_r20_nic_pri_nocnim_tbr_nad_cilem_nebo_neznamem_2026_10_05`

**Příprava:** Dvě sady `night_tbr`: 5,0 % a `None`; bazál 20 %, nalačno 6,0 mmol/l.

**Požadovaný assert contract:** HTML nemá poznámku „Pozn.: Ranní glykemie nalačno“ ani box „Klinický kontext:“.

**Meze:** Cíl nočního TBR test neuvádí; zkouší jen 5,0 %. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-d8449d40ca4626b2"></a>
#### 12. Sekce nalačno bez barvy, s citací L4-20

**ID:** `SYMBOL-d8449d40ca4626b2` · **Funkce:** `280–294` · **Dekorátor:** ř. 279 · **Původní název:** `test_sekce_nalacno_bez_barvy_s_citaci_l4_20_2026_10_05`

**Příprava:** Tři sady `fasting`: 3,9, 6,0 a 7,5 mmol/l; úsek `_sekce_nalacno`; číslo citace L4-20; český formát čísla přes novější helper `_cz1` (bez C1 klíče, viz níže).

**Požadovaný assert contract:** Sekce nemá starý tvar „(median):“; obsahuje „Ranní glykemie nalačno (02–05 h, median): X,Y mmol/L. ADA 2026 uvádí cíl před jídlem 4,4–7,2 mmol/L“ s citací L4-20 hned za ní; žádnou ze šesti barev ani zaškrtnutí; „kolísání mezi dny: CV 12,5 %“; bez „Stabilní“, „Variabilní“, „dawn“, „nízká“ a „zvýšená“.

**Meze:** Komentář uvádí změnu textu okna z D7-7 (6. 10. 2026). Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-9de96416ba58826e"></a>
#### 13. Věta R20 o nočním TBR v sekci nalačno zůstává

**ID:** `SYMBOL-9de96416ba58826e` · **Funkce:** `297–304` · **Původní název:** `test_sekce_nalacno_r20_nocni_tbr_veta_zustava_2026_10_05`

**Příprava:** Tři sekce: noční TBR 0,5 %, 5,0 % a `None`, nalačno 6,0 mmol/l.

**Požadovaný assert contract:** Při 0,5 % „Noční TBR 0,5 %. Popis dat — probrat s lékařem.“; při 5,0 % varování „noční TBR 5,0 % — noční hypoglykemie probrat s lékařem.“; bez dat „noční TBR nelze hodnotit (chybí noční data) — noční hypoglykemie probrat s lékařem.“ (s entitami).

**Meze:** Hranici mezi větami netestuje. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-db14134762d6ee03"></a>
#### 14. Pravidlo nalačno se při 7,3 spustí bez „dawn“

**ID:** `SYMBOL-db14134762d6ee03` · **Funkce:** `311–318` · **Původní název:** `test_pravidlo_nalacno_7_3_spusti_bez_dawn_2026_10_05`

**Příprava:** `_render(_adv(basal=40.0, fasting=7.3))`, pravidla `_pravidla_nalacno`.

**Požadovaný assert contract:** Aspoň jedno pravidlo; každé začíná „Ranní glykemie nalačno 7,3 mmol/L je nad 7,2 mmol/L — probrat s lékařem.“; za tímto textem vždy citace L4-20; HTML nemá „dawn“ ani „možné souvislosti: bazální“.

**Meze:** Jediná hodnota nad horní mezí. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-e93df14c958feaf5"></a>
#### 15. Pravidlo nalačno se při 7,1 nespustí

**ID:** `SYMBOL-e93df14c958feaf5` · **Funkce:** `321–323` · **Původní název:** `test_pravidlo_nalacno_7_1_nespusti_2026_10_05`

**Příprava:** `_render(_adv(basal=40.0, fasting=7.1))`.

**Požadovaný assert contract:** `_pravidla_nalacno(html) == []`.

**Meze:** Docstring uvádí dřívější práh 7,5; ten se neověřuje. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-9d23580482b41415"></a>
#### 16. Pravidlo nalačno pod 4,4 bez „(noční bazál)“

**ID:** `SYMBOL-9d23580482b41415` · **Funkce:** `327–334` · **Dekorátor:** ř. 326 · **Původní název:** `test_pravidlo_nalacno_pod_4_4_bez_nocni_bazal_2026_10_05`

**Příprava:** Tři sady `fasting, spusti`: 4,3 ano, 4,4 a 4,5 ne (mmol/l); bazál 40 %.

**Požadovaný assert contract:** Pravidlo existuje právě podle `spusti`; když existuje, každé začíná „Ranní glykemie nalačno 4,3 mmol/L je pod 4,4 mmol/L — nález k diskusi s lékařem.“ (formát přes `_cz1`). HTML nemá „(noční bazál)“.

**Meze:** Krajní hodnota 4,4 se nespouští. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-4f1fe2777c2220b4"></a>
#### 17. Nalačno: jedna konstanta rozmezí

**ID:** `SYMBOL-4f1fe2777c2220b4` · **Funkce:** `337–343` · **Původní název:** `test_nalacno_jedna_konstanta_2026_10_05`

**Příprava:** `monkeypatch` nastaví `rh.NALACNO_ROZMEZI_D66` na `(5.0, 6.0)`; bazál 20 %, nalačno 6,5 mmol/l, noční TIR 90 %.

**Požadovaný assert contract:** HTML obsahuje „před jídlem 5,0–6,0 mmol/L“ a „je nad 6 mmol/L“ a nemá poznámku M232.

**Meze:** Že sekce, pravidlo i M232 berou rozmezí odtud, dokládá jen tato jedna kombinace. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-6fb194639d284a40"></a>
#### 18. Pravidlo 15-15 u rozložení zotavení s citací L1-19

**ID:** `SYMBOL-6fb194639d284a40` · **Funkce:** `348–355` · **Původní název:** `test_pravidlo_15_15_rozlozeni_zotaveni_s_citaci_l1_19_2026_10_05`

**Příprava:** HTML z `_render` a `_adv_s_rozlozenim` modulu `tests/test_b20_6_zotaveni_2026_10_03.py` (mimo balík, nečten); číslo citace L1-19.

**Požadovaný assert contract:** Za „když je pořád pod 3,9, zopakujte.“ vždy citace L1-19; HTML nemá „zopakuj.“ a obsahuje „Není to cíl pro dobu zotavení.“.

**Meze:** Komentář uvádí vykání z R2-d (7. 10. 2026). Data přípravy se nečetla. Vazba: bez výpočetní karty; test hlídá citovaný text pravidla a jeho citaci L1-19 ([registr zdrojů](../../medicina/zdroje.md)).

<a id="symbol-75c098de79bc4ba6"></a>
#### 19. Pravidlo 15-15 po hypu s citací L1-19

**ID:** `SYMBOL-75c098de79bc4ba6` · **Funkce:** `358–362` · **Původní název:** `test_pravidlo_15_15_po_hypu_s_citaci_l1_19_2026_10_05`

**Příprava:** HTML z `_render` modulu `tests/test_report_texty_2026_09_2x.py` se čtyřmi epizodami `_tar_ep("Po hypu", i)` (mimo balík, nečten).

**Požadovaný assert contract:** Za „opakovat při trvající nízké hodnotě“ vždy citace L1-19.

**Meze:** Data přípravy se nečetla. Vazba: bez výpočetní karty; test hlídá citovaný text pravidla a jeho citaci L1-19 ([registr zdrojů](../../medicina/zdroje.md)).

<a id="symbol-2870f488ff619218"></a>
#### 20. Postup léčby hypa bez „ADA 2025“

**ID:** `SYMBOL-2870f488ff619218` · **Funkce:** `366–379` · **Dekorátor:** ř. 365 · **Původní název:** `test_postup_lecby_hypa_bez_ada_2025_s_citaci_l1_19_2026_10_05`

**Příprava:** Dvě sady `r05`: `True` a `False`; HTML z `_render` modulu `tests/test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py` (mimo balík, nečten).

**Požadovaný assert contract:** HTML nemá „ADA Standards of Care 2025“. Při `r05=False` nemá „Postup léčby hypa probrat s lékařem.“ ani „Graf popisuje zaznamenaná data, ne doporučenou dávku.“ a případ končí. Při `r05=True` stojí za „Postup léčby hypa probrat s lékařem.“ vždy citace L1-19.

**Meze:** Název slibuje citaci L1-19; větev `r05=False` citaci nekontroluje a podle komentáře (R-1.3, 6. 10. 2026) naopak hlídá, že věta chybí. Platí kód; komentář rozdíl vysvětluje, proto bez nálezu. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md), [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md).

<a id="symbol-e6b1f4e1bba8baeb"></a>
#### 21. Záchranné sacharidy bez „~5 g dle ADA“

**ID:** `SYMBOL-e6b1f4e1bba8baeb` · **Funkce:** `382–387` · **Původní název:** `test_rescue_bez_5_g_dle_ada_2026_10_05`

**Příprava:** HTML z `_render` a `_adv_vse` modulu `tests/test_d6_4a_rady_k_davce_sablona_2026_10_05.py` (mimo balík, nečten).

**Požadovaný assert contract:** HTML obsahuje „Léčba hypoglykemie (rescue)“ a „(dopočet z pseudojednotky, nebo neověřená gramáž položky katalogu)“ a nemá „dle ADA 15-15“ ani „~5 g“ s nezlomitelnou mezerou.

**Meze:** Data přípravy se nečetla. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md).

<a id="symbol-6513730b8b49d3c5"></a>
#### 22. Zdroj Holt 2021 jen jednou

**ID:** `SYMBOL-6513730b8b49d3c5` · **Funkce:** `392–402` · **Původní název:** `test_zdroje_holt_2021_jen_jednou_2026_10_05`

**Příprava:** `_adv(basal=20.0)` doplněný o `_adv_vse(basal_ratio=20.0)` a čtyři epizody `_tar_ep("Po hypu", i)` z cizích modulů (nečteny); `basal_bolus` znovu z `_adv(basal=20.0)`.

**Požadovaný assert contract:** Oddíl „Zdroje“ obsahuje „Holt RIG“ přesně jednou a „Standards of Care in Diabetes—2026. Section 9“ přesně jednou; HTML neobsahuje znak `⟦`.

**Meze:** Že zdroj je citován z více míst, dokládá jen příprava; test počítá jen výpis zdrojů. Vazba: bez výpočetní karty; jde o výpis zdrojů reportu ([registr zdrojů](../../medicina/zdroje.md)).

<a id="symbol-1c270f9fa15f592c"></a>
#### 23. Český report bez starých textů

**ID:** `SYMBOL-1c270f9fa15f592c` · **Funkce:** `408–411` · **Dekorátor:** ř. 405–407 · **Původní název:** `test_cz_report_bez_textu_dnes_2026_10_05`

**Příprava:** Čtyři sady klíčových argumentů `_adv`: bazál 25 % a nalačno 8,0; bazál 20 %, nalačno 6,0 a noční TIR 90 %; bazál 65 % a nalačno 7,3; bazál 40 % a nalačno 4,0.

**Požadovaný assert contract:** Žádný text z konstanty `DNES` (ř. 45–54) se v HTML nevyskytuje.

**Meze:** Seznam `DNES` je výběr autora testu. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md), [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-ceb9ad73114cbb26"></a>
#### 24. Anglický report D6-6 bez češtiny

**ID:** `SYMBOL-ceb9ad73114cbb26` · **Funkce:** `417–430` · **Dekorátor:** ř. 414–416 · **Původní název:** `test_anglicky_report_bez_cestiny_d6_6_2026_10_05`

**Příprava:** Čtyři sady jako výše, třetí s neznámým nočním TBR a čtvrtá s nočním TBR 5,0 %; HTML anglicky; `_czech_hits` z modulu `tests/test_report_en_p3b_2026_09_28.py` (mimo tento balík, nečten).

**Požadovaný assert contract:** `_czech_hits(html) == []`; HTML obsahuje „ADA 2026 gives a usual range of 0.4–1.0 U/kg/day“ a ne „0,4–1,0“; větu „Basal insulin: X % of the total daily dose (ADA 2026 gives 30–50 %)“; „Fasting morning glucose (02–05 h, median):“ a ne „(median):“; žádný z pěti českých výrazů.

**Meze:** Komentáře uvádějí změny D8-9 a D7-7 (6. 10. 2026). Pravidla `_czech_hits` se nečetla. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md), [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-e19f5a073535f04d"></a>
#### 25. Anglické 15-15 a postup léčby

**ID:** `SYMBOL-e19f5a073535f04d` · **Funkce:** `433–445` · **Původní název:** `test_anglicky_15_15_a_postup_lecby_2026_10_05`

**Příprava:** Tři HTML anglicky z helperů cizích modulů (`test_b20_6…`, `test_d2_3…` s `r05=True`, `test_d6_4a…`; nečteny); `_czech_hits` z modulu `tests/test_report_en_p3b_2026_09_28.py` (mimo tento balík, nečten).

**Požadovaný assert contract:** První obsahuje „if it is still below 3.9, repeat.“ před citací, druhé „Discuss the hypoglycaemia treatment approach with the clinician.“ před citací, třetí „(derived from pseudo-units, or an unverified catalogue item gram amount)“; u všech tří `_czech_hits == []`.

**Meze:** Čísla citací neověřuje. Vazba: [CALC-REPORT-KLINICKE-POPISKY](../../medicina/report-klinicke-popisky.md), [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md).

<a id="symbol-a940ad4bdd2a7b43"></a>
#### 26. Klíče D6-6 česky i anglicky

**ID:** `SYMBOL-a940ad4bdd2a7b43` · **Funkce:** `448–455` · **Původní název:** `test_klice_d6_6_v_cs_i_en_2026_10_05`

**Příprava:** Z `cs.REPORT_TEXTS` vybere klíče začínající `report.d6.` ze šestice `bazal_celkove_davky`, `tdd_kg_ada_bezne`, `nalacno_ada_cil`, `pravidlo_15_15`, `odhad_pseudojednotky`, `nalacno_median`.

**Požadovaný assert contract:** Česky existuje všech 6 klíčů a každý je i v `en.REPORT_TEXTS`.

**Meze:** Obsah textů neověřuje. Vazba: bez medicínské hodnoty; jde o text, překlad nebo zdrojový řetězec.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d6-6-inzulin-bazal-nalacno-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_6_inzulin_bazal_nalacno_2026_10_05.py` · **Umístění:** `1–455` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D6-6 v pěti bodech a modely (0,8 U/kg, bazál 25 % a 20 %, nalačno 7,3 a 7,1 mmol/l, Holt 2021 jednou). Importuje `html`, `re`, `Path`, `pytest`, `locales.cs` a `locales.en`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `services.report_zdroje` jako `rz`. Konstanty `UTC`, `_ZDROJE_MD` a `DNES` (ř. 41–54) bez vlastní identity. Osm případů má dekorátor `pytest.mark.parametrize`. Novější pomocná funkce `_cz1` (ř. 269–271) je mimo zmrazenou evidenci, viz níže. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-f77e90c96165bb5a"></a>
#### `_adv`

**ID:** `SYMBOL-f77e90c96165bb5a` · **Umístění:** `57–75` · **Role:** pomocná definice

Klíčové vstupy: `basal` (podíl bazálu, výchozí 25 %), `fasting` (glykémie nalačno, 6,0 mmol/l; `None` = bez dat), `tdd_kg` (0,8 U/kg/den; `None` = bez pole), `night_tir` (97 %), `night_tbr` (0,5 %; `None` = bez pole), `interp` a `extra`. Sestaví `advanced` s profilem (cíl 3,9–10,0 mmol/l, 70 kg), noční statistikou se 7 dny nalačno a CV 12,5 % a `basal_bolus` se stavem `low` pod 30 %, `ok` do 50 % a jinak `high`. Použití: 17 z 26 případů modulu (bez [`test_registr_l1_18_a_l1_19_text_ze_zadani_2026_10_05`](#symbol-9c813025085c63f6), [`test_strazni_test_registru_zeleny_2026_10_05`](#symbol-0bb666b2e2554bee), [`test_m232_podle_priznaku_ne_textu_karty_2026_10_05`](#symbol-f8a97ec63300f6d0), [`test_pravidlo_15_15_rozlozeni_zotaveni_s_citaci_l1_19_2026_10_05`](#symbol-6fb194639d284a40), [`test_pravidlo_15_15_po_hypu_s_citaci_l1_19_2026_10_05`](#symbol-75c098de79bc4ba6), [`test_postup_lecby_hypa_bez_ada_2025_s_citaci_l1_19_2026_10_05`](#symbol-2870f488ff619218), [`test_rescue_bez_5_g_dle_ada_2026_10_05`](#symbol-e6b1f4e1bba8baeb), [`test_anglicky_15_15_a_postup_lecby_2026_10_05`](#symbol-e19f5a073535f04d), [`test_klice_d6_6_v_cs_i_en_2026_10_05`](#symbol-a940ad4bdd2a7b43)); v definici [`_render`](#symbol-a70daa97aee473c8).

<a id="symbol-a70daa97aee473c8"></a>
#### `_render`

**ID:** `SYMBOL-a70daa97aee473c8` · **Umístění:** `78–93` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 80 %, CV 30 %, průměrná TDD 56 U, rychlý 40 U a pomalý 16 U za den) s `advanced` ze vstupu nebo z `_adv()` a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v zadaném jazyce. Použití: 17 z 26 případů modulu (bez [`test_registr_l1_18_a_l1_19_text_ze_zadani_2026_10_05`](#symbol-9c813025085c63f6), [`test_strazni_test_registru_zeleny_2026_10_05`](#symbol-0bb666b2e2554bee), [`test_m232_podle_priznaku_ne_textu_karty_2026_10_05`](#symbol-f8a97ec63300f6d0), [`test_pravidlo_15_15_rozlozeni_zotaveni_s_citaci_l1_19_2026_10_05`](#symbol-6fb194639d284a40), [`test_pravidlo_15_15_po_hypu_s_citaci_l1_19_2026_10_05`](#symbol-75c098de79bc4ba6), [`test_postup_lecby_hypa_bez_ada_2025_s_citaci_l1_19_2026_10_05`](#symbol-2870f488ff619218), [`test_rescue_bez_5_g_dle_ada_2026_10_05`](#symbol-e6b1f4e1bba8baeb), [`test_anglicky_15_15_a_postup_lecby_2026_10_05`](#symbol-e19f5a073535f04d), [`test_klice_d6_6_v_cs_i_en_2026_10_05`](#symbol-a940ad4bdd2a7b43)).

<a id="symbol-a2da322c57705cb9"></a>
#### `_cislo_zdroje`

**ID:** `SYMBOL-a2da322c57705cb9` · **Umístění:** `96–102` · **Role:** pomocná definice

V oddílu „Zdroje“ (za `id="zdroje"`) najde položku s HTML-escapovaným textem zdroje `rz.ZDROJE[klic]` a vrátí její číslo jako text; když chybí, sám selže asercí. Použití: 7 z 26 případů modulu ([`test_tdd_kg_0_8_bez_verdiktu_s_rozmezim_ada_2026_10_05`](#symbol-b8653d9b82205c00), [`test_bazal_25_bez_pouze_a_bez_cervene_2026_10_05`](#symbol-990acaad1c9c9172), [`test_sekce_nalacno_bez_barvy_s_citaci_l4_20_2026_10_05`](#symbol-d8449d40ca4626b2), [`test_pravidlo_nalacno_7_3_spusti_bez_dawn_2026_10_05`](#symbol-db14134762d6ee03), [`test_pravidlo_15_15_rozlozeni_zotaveni_s_citaci_l1_19_2026_10_05`](#symbol-6fb194639d284a40), [`test_pravidlo_15_15_po_hypu_s_citaci_l1_19_2026_10_05`](#symbol-75c098de79bc4ba6), [`test_postup_lecby_hypa_bez_ada_2025_s_citaci_l1_19_2026_10_05`](#symbol-2870f488ff619218)).

<a id="symbol-69761aaecf5e2380"></a>
#### `_sup`

**ID:** `SYMBOL-69761aaecf5e2380` · **Umístění:** `105–106` · **Role:** pomocná definice

Vrátí regulární výraz citace `<sup class="cit">` se seznamem čísel, který obsahuje číslo `n`. Použití: v definici [`_za`](#symbol-afd71d6aef896c7e).

<a id="symbol-afd71d6aef896c7e"></a>
#### `_za`

**ID:** `SYMBOL-afd71d6aef896c7e` · **Umístění:** `109–113` · **Role:** pomocná definice

Asertuje, že `kotva` se v HTML vyskytuje, a vrátí, zda hned za každým jejím výskytem stojí citace s číslem `n` (vzor `_sup`). Použití: 7 z 26 případů modulu ([`test_tdd_kg_0_8_bez_verdiktu_s_rozmezim_ada_2026_10_05`](#symbol-b8653d9b82205c00), [`test_bazal_25_bez_pouze_a_bez_cervene_2026_10_05`](#symbol-990acaad1c9c9172), [`test_sekce_nalacno_bez_barvy_s_citaci_l4_20_2026_10_05`](#symbol-d8449d40ca4626b2), [`test_pravidlo_nalacno_7_3_spusti_bez_dawn_2026_10_05`](#symbol-db14134762d6ee03), [`test_pravidlo_15_15_rozlozeni_zotaveni_s_citaci_l1_19_2026_10_05`](#symbol-6fb194639d284a40), [`test_pravidlo_15_15_po_hypu_s_citaci_l1_19_2026_10_05`](#symbol-75c098de79bc4ba6), [`test_postup_lecby_hypa_bez_ada_2025_s_citaci_l1_19_2026_10_05`](#symbol-2870f488ff619218)).

<a id="symbol-45672f47fedf5a9c"></a>
#### `_bazal_veta`

**ID:** `SYMBOL-45672f47fedf5a9c` · **Umístění:** `168–169` · **Role:** pomocná definice

Vrátí očekávanou větu „Bazální inzulin: X % celkové denní dávky (ADA 2026 uvádí 30–50 %)“ s pomlčkou jako HTML entitou. Použití: 2 z 26 případů modulu ([`test_bazal_25_bez_pouze_a_bez_cervene_2026_10_05`](#symbol-990acaad1c9c9172), [`test_bazal_jedno_zneni_bez_zelene_i_nad_50_2026_10_05`](#symbol-9247a9e82cdb2799)); v definici [`_m232_karta_a_poznamka`](#symbol-e78825125494bad0).

<a id="symbol-e78825125494bad0"></a>
#### `_m232_karta_a_poznamka`

**ID:** `SYMBOL-e78825125494bad0` · **Umístění:** `217–224` · **Role:** pomocná definice

Asertuje, že v HTML není červený štítek „Vysoká priorita“, najde kartu pravidla s neutrálním štítkem `#37474F` a větou `_bazal_veta(20)` a vrátí dvojici: kartu a 600 znaků HTML za ní. Komentář uvádí změnu barvy štítku z D7-1 (6. 10. 2026). Použití: 1 z 26 případů modulu ([`test_m232_poznamka_hned_za_kartou_bazalu_2026_10_05`](#symbol-418528905d78e538)).

<a id="symbol-457cd0873d8aea9e"></a>
#### `_sekce_nalacno`

**ID:** `SYMBOL-457cd0873d8aea9e` · **Umístění:** `274–276` · **Role:** pomocná definice

Vyřízne úsek sekce „Ranní glykemie nalačno (02:00–05:00)“ po nejbližší `</div></div>`. Použití: 2 z 26 případů modulu ([`test_sekce_nalacno_bez_barvy_s_citaci_l4_20_2026_10_05`](#symbol-d8449d40ca4626b2), [`test_sekce_nalacno_r20_nocni_tbr_veta_zustava_2026_10_05`](#symbol-9de96416ba58826e)).

<a id="symbol-7f09e9ea9436cd67"></a>
#### `_pravidla_nalacno`

**ID:** `SYMBOL-7f09e9ea9436cd67` · **Umístění:** `307–308` · **Role:** pomocná definice

Vrátí všechny výskyty pravidla „Ranní glykemie nalačno X,Y mmol/L je …“ do nejbližší značky; podle komentáře připouští desetinnou tečku i čárku (BE-4). Použití: 3 z 26 případů modulu ([`test_pravidlo_nalacno_7_3_spusti_bez_dawn_2026_10_05`](#symbol-db14134762d6ee03), [`test_pravidlo_nalacno_7_1_nespusti_2026_10_05`](#symbol-e93df14c958feaf5), [`test_pravidlo_nalacno_pod_4_4_bez_nocni_bazal_2026_10_05`](#symbol-9d23580482b41415)).

### Nový symbol mimo zmrazenou evidenci

<a id="novy-symbol-d6-6-cz1"></a>
#### `_cz1`

**Umístění:** `269–271` · **Druh:** funkce, bez C1 klíče

Pomocná funkce přidaná 29. 10. 2026 (komentář „BE-4“): číslo naformátuje na jedno desetinné místo a tečku nahradí čárkou, tedy český zápis reportu. Používají ji případy `test_sekce_nalacno_bez_barvy_s_citaci_l4_20_2026_10_05` a `test_pravidlo_nalacno_pod_4_4_bez_nocni_bazal_2026_10_05`. Vznikla až po zmrazení evidence 23. 10. 2026, nemá C1 klíč a do 139 identit se nepočítá.

## Modul 8: `test_d7_4_jidla_bolusy_2026_10_06.py`

**Zdroj:** `backend/tests/test_d7_4_jidla_bolusy_2026_10_06.py`

Serverový modul hlídá D7-4 v HTML reportu: jídla a bolusy bez hodnoticích barev a slovních stupňů bez zdroje (agregáty AUC, fingerprint, mapa jídel, asistent, korekce, vynechané bolusy, BVI a PPG). Konstanta `NEUTRALNI = "#455A64"` (ř. 36) je očekávaná neutrální barva a `HODNOTICI` (ř. 37–38) devět dřívějších hodnoticích barev; ani jedna nemá vlastní identitu. Data reportu staví helper `_render` přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými argumenty `expires_str="e"`, `remaining_str="r"`, `snapshots=[]`. Modul nepoužívá databázi ani HTTP klienta; žádnou fixture z `backend/tests/conftest.py` jménem nežádá. Pokud tam jsou autouse fixture, ten soubor patří do odloženého modulu a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-33109dc673660266"></a>
#### 1. Agregáty jídel: AUC, trend, úspěšnost a TAR rate bez barvy

**ID:** `SYMBOL-33109dc673660266` · **Funkce:** `120–134` · **Původní název:** `test_agregaty_auc_trend_uspesnost_tar_rate_bez_barvy_2026_10_06`

**Příprava:** `_render()`; úsek tabulky agregátů přes `_usek`.

**Požadovaný assert contract:** Řádky tabulky bez hodnoticích barev; trendy „↓ AUC klesá“ a „↑ AUC roste“ (entity) v `NEUTRALNI`; žádné „zlepšení“, „zhoršení“, „lepší kompenzace“, „horší kompenzace“; AUC „650 / 600“ a úspěšnost „2/5 (40%)“ v `NEUTRALNI`; neutrální TAR rate s titulkem. Záhlaví nemá slova „zelená“, „oranžová“, „červená“.

**Meze:** Jednotku AUC test neuvádí; čísla jsou ze vstupu `_adv`. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md), [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-e1fef99856636ec7"></a>
#### 2. Popis a legenda agregátů bez hodnocení

**ID:** `SYMBOL-e1fef99856636ec7` · **Funkce:** `137–152` · **Původní název:** `test_agregaty_popis_a_legenda_bez_hodnoceni_2026_10_06`

**Příprava:** `_render()`; sekce od „Jídla — historický přehled (90 dní)“ po „Jídelní fingerprint“.

**Požadovaný assert contract:** Bez „Klesající AUC = lepší kompenzace“, „vysoká odezva“, „= dobrá“; obsahuje „Trend = směr změny AUC v čase, bez hodnocení.“, větu o pásmech AUC pod 200 / 200–500 / nad 500 jako „jen popis velikosti odezvy“ a „≥ 70 % času se senzorem.“. Celková úspěšnost má tučné písmo v `NEUTRALNI`; box „Největší podíl na čase nad rozmezím“ je bez hodnoticích barev a má `#ECEFF1` a `#607D8B`.

**Meze:** Texty se porovnávají s entitami HTML. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md), [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-322daa448769d9c3"></a>
#### 3. Pásma AUC z konstanty

**ID:** `SYMBOL-322daa448769d9c3` · **Funkce:** `155–160` · **Původní název:** `test_auc_pasma_z_konstanty_2026_10_06`

**Příprava:** `monkeypatch` nastaví `rh.AUC_PASMA_D74` na `(250, 600)`; `_render()`.

**Požadovaný assert contract:** HTML obsahuje „pásma pod 250 / 250–600 / nad 600“ (jako entity) a štítky grafu `AUC < 250` a `AUC 250-600`.

**Meze:** Výchozí hodnotu konstanty neasertuje; že v textu není kopie 200 / 500, uvádí jen docstring. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-c60708a68fba1726"></a>
#### 4. Fingerprint: AUC, načasování a TAR bez barvy

**ID:** `SYMBOL-c60708a68fba1726` · **Funkce:** `165–177` · **Původní název:** `test_fingerprint_auc_nacasovani_tar_bez_barvy_2026_10_06`

**Příprava:** `_render()`; úsek tabulky fingerprintu.

**Požadovaný assert contract:** Řádky bez hodnoticích barev; buňka AUC „650“, načasování „+20m“ a „-10m“ a vrchol s titulkem „Peak 13,0“ v `NEUTRALNI`. Pata tabulky nemá „výrazná odezva“ ani „(červeně)“ a obsahuje větu o pásmech AUC jako popisu velikosti odezvy.

**Meze:** Načasování v minutách je ze vstupu `_fp`. Vazba: [CALC-REPORT-MEAL-INSTANCE-RANKING](../../technika/report-jidla-a-parovani-davek.md), [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-0cec9c50d9e551e7"></a>
#### 5. Mapa jídel bez hodnocení

**ID:** `SYMBOL-0cec9c50d9e551e7` · **Funkce:** `182–191` · **Původní název:** `test_mapa_jidel_bez_hodnoceni_2026_10_06`

**Příprava:** `_render()`.

**Požadovaný assert contract:** HTML nemá „Mapa rizika jídel“, „bezpečná“, „riziková“ ani štítky „Dobrá kompenzace“, „Střední“, „Špatná“; obsahuje „Mapa jídel — AUC vs. Peak glykemie“ a větu o tvaru bodu podle pásma AUC; pro tři štítky pásem AUC existuje `label:` i porovnání `q===`.

**Meze:** Kontrola textu skriptu grafu, ne vykreslení. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md), [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-a854dfdc5b87c5db"></a>
#### 6. Asistent: úspěšnost neutrálně

**ID:** `SYMBOL-a854dfdc5b87c5db` · **Funkce:** `196–206` · **Původní název:** `test_asistent_uspesnost_neutralne_2026_10_06`

**Příprava:** `_render()`; potom `_render` s asistentem bez vyhodnocených jídel (`meal_success_rate_pct=None`).

**Požadovaný assert contract:** Karta „Úspěšnost vyhodnocených jídel v období“ má třídu `mc neutral`, hodnotu „40%“ v `NEUTRALNI`, ne třídu `mc red`; CSS má `.mc.neutral{border-left-color:#607D8B}`. Bez úspěšnosti je hodnota pomlčka v šedé `#9E9E9E`.

**Meze:** Komentář odkazuje na DK11 („nevíme“ šedě). Vazba: [CALC-REPORT-ASSISTANT-SUMMARY](../../technika/report-asistent-a-zdroje-vyzivy.md).

<a id="symbol-da5b09bea5d38d90"></a>
#### 7. Korekce a vynechané bolusy neutrálně

**ID:** `SYMBOL-da5b09bea5d38d90` · **Funkce:** `211–221` · **Původní název:** `test_korekce_a_vynechane_bolusy_neutralne_2026_10_06`

**Příprava:** `_render()`; úsek „Korekční vs. jídelní bolusy“ a úsek „Vynechané bolusy“.

**Požadovaný assert contract:** Počet korekcí „8“ a úspěšnost „50%“ v `NEUTRALNI`, bez červené a žluté varianty; úsek vynechaných bez hodnoticích barev, počet „3“ v `NEUTRALNI` a levý okraj `#607D8B`.

**Meze:** Podíl 44,4 % z přípravy se neasertuje. Vazba: [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md), [CALC-REPORT-MISSED-SUMMARY](../../technika/report-souhrnne-ukazatele.md).

<a id="symbol-82e26a9258d8bda0"></a>
#### 8. BVI: jeden popis bez barvy

**ID:** `SYMBOL-82e26a9258d8bda0` · **Funkce:** `226–235` · **Původní název:** `test_bvi_jeden_popis_bez_barvy_2026_10_06`

**Příprava:** `_render()`; sekce „Bolus Variability Index (BVI)“.

**Požadovaný assert contract:** Bez hodnoticích barev, bez „Velký rozptyl“, „Menší rozptyl“ a symbolů varování a zaškrtnutí; obsahuje „Rozptyl dávek u stejného názvu jídla: 65 %“; nemá „Rozptyl dávek může být dán“.

**Meze:** Komentář u přípravy odvozuje 65 % z dávek Pizza 2, 4 a 8 U; výpočet se zde nehodnotí. Komentář uvádí smazání hypotézy v D8-5 (6. 10. 2026). Vazba: [CALC-REPORT-BVI](../../technika/report-souhrnne-panely.md).

<a id="symbol-26ae55021f8ba1ba"></a>
#### 9. BVI: malý rozptyl stejným stylem

**ID:** `SYMBOL-26ae55021f8ba1ba` · **Funkce:** `238–245` · **Původní název:** `test_bvi_maly_rozptyl_stejny_styl_2026_10_06`

**Příprava:** Fingerprint tří jídel Kase s dávkami 4,0, 4,4 a 3,6 U.

**Požadovaný assert contract:** Sekce BVI bez hodnoticích barev, bez „Menší rozptyl“, s „Rozptyl dávek u stejného názvu jídla: 10 %“.

**Meze:** Docstring uvádí CV 10 %; test asertuje jen text. Vazba: [CALC-REPORT-BVI](../../technika/report-souhrnne-panely.md).

<a id="symbol-9cde16c2b6f2c774"></a>
#### 10. PPG: jídla pod 10,0 bez barvy

**ID:** `SYMBOL-9cde16c2b6f2c774` · **Funkce:** `250–256` · **Původní název:** `test_ppg_jidel_pod_10_bez_barvy_2026_10_06`

**Příprava:** `_render()`; sekce „Postprandiální glykemie (PPG)“.

**Požadovaný assert contract:** Bez „v cíli za 2h“ a „Jídel v cíli“; obsahuje „Jídel pod 10,0 za 2 h“ (s nezlomitelnými mezerami) a „40%“ v `NEUTRALNI`; bez hodnoticích barev.

**Meze:** Jednotka 10,0 je mmol/l podle cíle profilu; test ji nepíše. Vazba: [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md).

<a id="symbol-0ad2299f8501f8f3"></a>
#### 11. Barva PPG nezávisí na podílu

**ID:** `SYMBOL-0ad2299f8501f8f3` · **Funkce:** `260–264` · **Dekorátor:** ř. 259 · **Původní název:** `test_ppg_barva_nezavisi_na_podilu_2026_10_06`

**Příprava:** Tři sady `pct`: 40, 60 a 90 %; vlastní `ppg_stats` s vrcholem 9,0 mmol/l.

**Požadovaný assert contract:** HTML obsahuje hodnotu podílu v procentech bez desetin v barvě `NEUTRALNI`.

**Meze:** Jen tři hodnoty. Vazba: [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md).

<a id="symbol-d3923e64dae9745d"></a>
#### 12. Anglický report D7-4 bez češtiny

**ID:** `SYMBOL-d3923e64dae9745d` · **Funkce:** `269–288` · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_06`

**Příprava:** `_render(locale="en")`; `_czech_hits` z modulu `tests/test_report_en_p3b_2026_09_28.py` (mimo tento balík, nečten).

**Požadovaný assert contract:** `_czech_hits(html) == []`; HTML obsahuje 10 nových anglických textů (např. „AUC falling“, „Dose spread for the same meal name: 65 %“, „Meals below 10.0 within 2 h“) a žádný ze 14 starých (např. „Good compensation“, „Meal risk map“, „Meals below 10,0“, „The dose spread may be due to portion size“).

**Meze:** Komentáře uvádějí změny D8-9 a D8-5. Pravidla `_czech_hits` se nečetla. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md), [CALC-REPORT-BVI](../../technika/report-souhrnne-panely.md), [CALC-REPORT-PPG-SUMMARY](../../technika/report-korekce-a-jidla.md).

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-d7-4-jidla-bolusy-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d7_4_jidla_bolusy_2026_10_06.py` · **Umístění:** `1–288` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D7-4 a doplněk T-07 po položkách S5-51 až S5-64 a K-D6-5. Importuje `pytest`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC`, `NEUTRALNI` a `HODNOTICI` (ř. 35–38) bez vlastní identity. Jeden případ má dekorátor `pytest.mark.parametrize`. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-148c4fd2e66fce21"></a>
#### `_fp`

**ID:** `SYMBOL-148c4fd2e66fce21` · **Umístění:** `41–46` · **Role:** pomocná definice

Vytvoří položku jídelního fingerprintu: název, AUC, vrchol (mmol/l), čas vrcholu 60 min, načasování bolusu `bt` (min), bolus (U), `effective_icr` a `insulin_per_portion` 1,0, pevný čas a text dávky. Kvalitu `icr_quality` odvodí z AUC: pod 200 `good`, do 500 včetně `moderate`, jinak `poor`. Použití: 1 z 12 případů modulu ([`test_bvi_maly_rozptyl_stejny_styl_2026_10_06`](#symbol-26ae55021f8ba1ba)); v definici [`_adv`](#symbol-94004d1a4ddd5d49).

<a id="symbol-94004d1a4ddd5d49"></a>
#### `_adv`

**ID:** `SYMBOL-94004d1a4ddd5d49` · **Umístění:** `49–88` · **Role:** pomocná definice

Výchozí `advanced`: cíl 3,9–10,0 mmol/l; 8 korekčních a 10 jídelních bolusů (podíl korekcí 44,4 %, jejich úspěšnost 50 %); vynechané bolusy 3 z 10 jídel (30 %); agregáty Pizza (AUC 650/600, trend `improving`, úspěšnost 2/5 = 40 %, TAR rate 60 %) a Kase (AUC 150/140, trend `worsening`, 100 %, 25 %); fingerprint tři Pizza (AUC 650, 300 a 150, bolus +20, 0 a −10 min, 2, 4 a 8 U) a jedna Kase; PPG 40 % jídel pod 10 mmol/l; asistent 4 z 10 úspěšných jídel (40 %). Komentáře uvádějí, jaké barvy tyto hodnoty měly dřív. Klíčové argumenty nahradí celé položky. Použití: v definici [`_render`](#symbol-55504109ac11825a).

<a id="symbol-55504109ac11825a"></a>
#### `_render`

**ID:** `SYMBOL-55504109ac11825a` · **Umístění:** `91–105` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 80 %, průměr 7,5 mmol/l) s `advanced` z `_adv(**zmeny)` a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v zadaném jazyce. Použití: 12 z 12 případů modulu.

<a id="symbol-9856441756effccc"></a>
#### `_usek`

**ID:** `SYMBOL-9856441756effccc` · **Umístění:** `108–110` · **Role:** pomocná definice

Vrátí úsek HTML od prvního výskytu `zacatek` po následující výskyt `konec`; chybějící text vyhodí `ValueError`. Použití: 8 z 12 případů modulu ([`test_agregaty_auc_trend_uspesnost_tar_rate_bez_barvy_2026_10_06`](#symbol-33109dc673660266), [`test_agregaty_popis_a_legenda_bez_hodnoceni_2026_10_06`](#symbol-e1fef99856636ec7), [`test_fingerprint_auc_nacasovani_tar_bez_barvy_2026_10_06`](#symbol-c60708a68fba1726), [`test_asistent_uspesnost_neutralne_2026_10_06`](#symbol-a854dfdc5b87c5db), [`test_korekce_a_vynechane_bolusy_neutralne_2026_10_06`](#symbol-da5b09bea5d38d90), [`test_bvi_jeden_popis_bez_barvy_2026_10_06`](#symbol-82e26a9258d8bda0), [`test_bvi_maly_rozptyl_stejny_styl_2026_10_06`](#symbol-26ae55021f8ba1ba), [`test_ppg_jidel_pod_10_bez_barvy_2026_10_06`](#symbol-9cde16c2b6f2c774)).

<a id="symbol-08cb3f961082e924"></a>
#### `_bez_hodnoticich`

**ID:** `SYMBOL-08cb3f961082e924` · **Umístění:** `113–115` · **Role:** pomocná definice

Asertuje, že úsek neobsahuje žádnou barvu z `HODNOTICI`; chybu ohlásí kódem barvy. Použití: 7 z 12 případů modulu ([`test_agregaty_auc_trend_uspesnost_tar_rate_bez_barvy_2026_10_06`](#symbol-33109dc673660266), [`test_agregaty_popis_a_legenda_bez_hodnoceni_2026_10_06`](#symbol-e1fef99856636ec7), [`test_fingerprint_auc_nacasovani_tar_bez_barvy_2026_10_06`](#symbol-c60708a68fba1726), [`test_korekce_a_vynechane_bolusy_neutralne_2026_10_06`](#symbol-da5b09bea5d38d90), [`test_bvi_jeden_popis_bez_barvy_2026_10_06`](#symbol-82e26a9258d8bda0), [`test_bvi_maly_rozptyl_stejny_styl_2026_10_06`](#symbol-26ae55021f8ba1ba), [`test_ppg_jidel_pod_10_bez_barvy_2026_10_06`](#symbol-9cde16c2b6f2c774)).

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy jako „jedno znění“, „bez barvy“ nebo „nikdy prázdno“ popisují záměr autora testu; aserce platí jen pro uvedené vstupy a hledané texty. Reportové případy hledají v HTML pevné řetězce a barvy; nedokládají rozvržení stránky ani její vzhled. Popisy dřívějšího stavu, incidentů a rozhodnutí majitele v docstrinzích jsou historické poznámky, ne výsledek této reference.

Řádky na této stránce jsou čerstvé z revize `472c9978d`. Pět modulů se shoduje se zmrazenou evidencí z 23. 10. 2026. U `test_d6_5_hlavicka_kompenzace_2026_10_05.py` a `test_d7_4_jidla_bolusy_2026_10_06.py` se změnil jen obsah, ne řádky definic. V `test_d6_6_inzulin_bazal_nalacno_2026_10_05.py` přibyla funkce `_cz1` (ř. 269–271), proto je 17 pozdějších definic o 5 řádků níž. Identita se ověřila podle souboru, kvalifikovaného jména a druhu; zmrazené rozsahy vede registr jen jako historii.

Přiřazení všech 139 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Lokální třída `_RozbitaDb` a její metoda mají přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta ani fixture `conftest.py`. Nečetly se ani pomocné testové moduly, ze kterých případy importují (`test_bolus_golden.py`, `test_report_en_p3b_2026_09_28.py`, `test_report_b19_2026_10_02.py`, `test_b20_6_zotaveni_2026_10_03.py`, `test_report_texty_2026_09_2x.py`, `test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py`, `test_d6_4a_rady_k_davce_sablona_2026_10_05.py`), soubor `docs/audit-medicinsky-2026-10/ZDROJE.md`, překlady ani produkční služby. Odkazy na produkční funkce vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
