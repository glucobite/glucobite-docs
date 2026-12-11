# Testy mobilu: statistiky GMI a TITR, banner recovery, text nemoci a AI asistent katalogu s fotkou

**Vlastník oblasti:** vývoj / testy statistik CGM v mobilu (GMI, CV, TITR), textu banneru nízké recovery a textu nemoci bez rady ke směru dávky a AI asistenta katalogu jídel (Responses API přes plán ChatGPT, SSE, chyby, místní limit, fotky).  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/b19_statistiky_2026_10_02_test.dart` | `03577f82da86f25181d12a049d543e5c94f0cecf3a87f195cf6c898777297b36` | 148 |
| `mobile/test/b25_4_recovery_banner_2026_10_03_test.dart` | `d7ae067e54c98ca2339d2409c89249a09ea522c19e1029035dc672ddae5de4d5` | 68 |
| `mobile/test/b27_2_text_nemoci_2026_10_03_test.dart` | `7b9ab282152e4956edf94f033c35151dc7039ee0e3bb4cc77c69ea155d86710c` | 123 |
| `mobile/test/core/ai/asistent/asistent_katalogu_2026_10_12_test.dart` | `8d17e513004892c20506c8a7f7f3042c615d11099fd406809271d383b1640259` | 619 |
| `mobile/test/core/ai/asistent/asistent_pomocnik.dart` | `66656c0685b09eac8dab76b8b0ce01b69106e84fdc984400163efd9012b8b905` | 209 |
| `mobile/test/core/ai/asistent/asistent_pozadavek_2026_10_12_test.dart` | `ea8bdb6b8721078f246693285c2f7e588260bfd6f6a867e425d50ad9201f7c86` | 178 |
| `mobile/test/core/ai/asistent/asistent_sse_2026_10_12_test.dart` | `4e7f4a5aae82469a41fad34610a3511ee02035b126606ee3549a0d8a1ef38212` | 64 |
| `mobile/test/core/ai/asistent/u6_asistent_fotka_2026_10_13_test.dart` | `daade2a43f7c501846fb62584ea06ba0e77c88ab8f98e8772c0e844841b21744` | 406 |
| `mobile/test/core/ai/asistent/u6_asistent_fotka_formaty_2026_10_13_test.dart` | `e0f38987f56b9d87d68c3710928b84b923b82cf84ff121ac2e373d92e866f4c0` | 271 |
| `mobile/test/core/ai/asistent/u6_asistent_limit_instrukce_2026_10_13_test.dart` | `b1d7678bd49e3ad8cdbdf7b8cd0c82ed42a968b3ef717b85d0cdb98f3e54f705` | 99 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Statistiky v mobilu](../mobile/statistiky-klient.md) · [Oura a nemoc](../mobile/oura-klient.md) · [Služba asistenta](../mobile/asistent-sluzba.md) · [Formát, fotka a limit asistenta](../mobile/asistent-format-limit.md) · [Obrazovka asistenta](../mobile/asistent-obrazovka.md) · [Testovací pomocník SIWC](siwc-testovaci-pomocnik.md)

Deset mobilních modulů (devět testových a sdílený pomocník) hlídá převzetí statistik CGM ze serveru a jejich texty (GMI, CV, TITR), text banneru nízké recovery a text nemoci bez rady ke směru dávky a AI asistenta katalogu jídel: tělo požadavku Responses API, parser SSE, reakce na chyby HTTP a přerušený stream, místní limit dotazů, zrušení, redakci logu a fotky (formáty, převod, velikost). Dávka je zařadila do domény mobil. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o datech posílaných AI asistentovi

Žádný z testů nedokládá ochranu údajů obecně ani chování skutečného Responses API. S tím, co odchází k modelu nebo do logu, souvisí jen několik konkrétních asercí nad čistými funkcemi a atrapami:

- [Modul 4, případ 4.29](#symbol-bb3b8303655a048a): výstup `debugPrint` služby neobsahuje prefixy testovacích tokenů, `Bearer`, text uživatele, odpověď modelu ani detail chyby s e-mailem; `toString` chyby detail neobsahuje.
- [Modul 6, případ 6.3](#symbol-d9532ea8f5ebfe07): `input` těla obsahuje jen text uživatele a nemá podřetězce `mmol`, `glyk`, `IOB`, `inzul`, `email` ani `@`; případ 6.2: tělo nemá zakázaná pole, roli `system`, `defer_loading` ani `tool_search`.
- [Modul 6, případ 6.4](#symbol-abde7a6f43694a96): historie jde k modelu jen jako text a nejvýš 6 tahů.
- [Modul 7, případ 7.4](#symbol-de066915cc7e2c19): `toString` události SSE neobsahuje data události.
- [Modul 8, případ 8.3](#symbol-77295d5be454e9b5): obrázek je v těle požadavku jen jednou, historie nese jen textového zástupce fotky.
- [Modul 8, případ 8.7](#symbol-1467339f3a0ac13d): `toString` fotky nese jen záměr a velikost, ne obsah.
- [Modul 8, případ 8.9](#symbol-6b92939313853929): instrukce, tělo s fotkou a texty k fotce nemají zakázané zdravotní kmeny.
- [Modul 10, případ 10.1](#symbol-d47108a53cf50949): instrukce pro model nemají diagnózu ani kmeny o inzulinu, glykémii a dávce; případ 10.2 totéž pro celé tělo požadavku.

Moduly statistik, recovery a nemoci a modul formátů fotek data pro AI neověřují. Testovací tokeny, identifikátory klienta a hostitele, subjekt a e-mail ze sdíleného pomocníka a z modulu 4 se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 219 evidovaných identit: 91 terminálních test cases, 44 vlastních pomocných definic (helpery modulů, sdílený pomocník s atrapou Responses API, třídy a jejich členy, lokální funkce registrací a případů), 31 registračních kořenů (devět mobilních `main`, jejich skupiny, `setUp` a `setUpAll`) a 53 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (průměr ve vzorové odpovědi statistik 8,0 mmol/l; text nemoci zmiňuje ketony při glykémii nad 11,1 mmol/l), GMI v % a mmol/mol, CV, TIR a TITR v %. Dávky inzulinu (U) žádný z testů nezadává ani nepočítá; moduly recovery a nemoci jen hlídají, že text nedává radu ke směru dávky. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-GMI](../../medicina/statistiky.md) — GMI počítá server; případy ověřují jen jeho převzetí, stav a text v mobilu (modul 1, případy 1–4).
- [CALC-MEAN-SD-CV](../../medicina/statistiky.md) — štítek CV podle `cv_percent` ze serveru (modul 1, případ 5).
- [CALC-UI-TIR-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-tir-presentation) — neutrální řádek TITR v liště TIR (modul 1, případ 8).

Ostatní případy (texty banneru a nemoci, AI asistent katalogu, tělo požadavku, SSE, fotky a limit) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `b19_statistiky_2026_10_02_test.dart`

**Zdroj:** `mobile/test/b19_statistiky_2026_10_02_test.dart`

Případy čtou model [`CGMStats`](../mobile/statistiky-klient.md) (přijatá reference statistik v mobilu) z mapy helperu [`odpoved`](#symbol-10e6e0e4ac8491d0), veřejné texty `textCiluPrehledu` a `textNapovedyPrehledu` z importovaných produkčních modulů, ověřují neexistenci starého souboru generátoru PDF a renderují [`TirBar`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-5a471b945d10e581) s hodnotou TITR. Hlavička souboru (ř. 1–12) popisuje runbook B19 a stav před opravou („Dnes spadne“); je to historická poznámka.

### Dohledatelné test cases

<a id="symbol-83c4704c7b35f12e"></a>
#### 1.1 Nová pole ze serveru se převezmou a GMI má poznámku s cílem HbA1c od lékaře

**ID:** `SYMBOL-83c4704c7b35f12e` · **Volání `test`:** ř. 50 · **Callback:** `50–62` · **Skupina:** [`main.@group:1`](#symbol-394d0e188420d587) · **Původní název:** `nova_pole_ze_serveru_2026_10_02`

**Příprava:** Mapa z [`odpoved`](#symbol-10e6e0e4ac8491d0) s `titr` 48.0, `dny` 14 a `stav` `ok`, převedená `CGMStats.fromJson`.

**Požadovaný assert contract:** `titrPercent` je 48.0, `daysWithData` 14, `gmiStav` `ok`, `gmiText` `6.9%` a `gmiPoznamka` přesně věta „GMI 6.9 % (52 mmol/mol) — odhad HbA1c z CGM; porovnejte s cílem HbA1c od lékaře.“

**Meze:** GMI počítá server; případ ověřuje jen převzetí hodnoty a text. Komentář ř. 56 uvádí vykání podle rozhodnutí majitele. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-1c6bb11085b2fe6a"></a>
#### 1.2 Starší server bez nových polí dá `null`, ne 0, a GMI zůstane zobrazené

**ID:** `SYMBOL-1c6bb11085b2fe6a` · **Volání `test`:** ř. 64 · **Callback:** `64–71` · **Skupina:** [`main.@group:1`](#symbol-394d0e188420d587) · **Původní název:** `starsi_server_bez_poli_null_ne_0_2026_10_02`

**Příprava:** Mapa z [`odpoved`](#symbol-10e6e0e4ac8491d0) bez volitelných argumentů.

**Požadovaný assert contract:** `titrPercent`, `daysWithData`, `gmiStav` a `gmiPoznamka` jsou `null` a `gmiText` je `6.9%`. Důvod první aserce odkazuje na DK11 (chybějící ≠ 0).

**Meze:** Jak se chybějící stav projeví na obrazovce, případ neověřuje. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-5a48635d6c4cf8a6"></a>
#### 1.3 Při stavu `malo_dat` je GMI skryté a poznámka uvede počet dní

**ID:** `SYMBOL-5a48635d6c4cf8a6` · **Volání `test`:** ř. 73 · **Callback:** `73–78` · **Skupina:** [`main.@group:1`](#symbol-394d0e188420d587) · **Původní název:** `malo_dat_pomlcka_s_vysvetlenim_2026_10_02`

**Příprava:** Mapa z [`odpoved`](#symbol-10e6e0e4ac8491d0) s `dny` 5 a `stav` `malo_dat`.

**Požadovaný assert contract:** `gmiSkryte` je `true`, `gmiText` je pomlčka `—` a `gmiPoznamka` přesně „GMI se počítá od 10 dní s ≥ 70 % dat (teď 5).“

**Meze:** Prahy 10 dní a 70 % jsou jen v očekávaném textu; případ nezkouší, zda skrytí vychází ze stavu, nebo z počtu dní. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-9e1ab2b9ed0b495d"></a>
#### 1.4 Při stavu `orientacni` se GMI zobrazí s poznámkou o méně než 14 dnech

**ID:** `SYMBOL-9e1ab2b9ed0b495d` · **Volání `test`:** ř. 80 · **Callback:** `80–85` · **Skupina:** [`main.@group:1`](#symbol-394d0e188420d587) · **Původní název:** `orientacni_10_az_13_dni_2026_10_02`

**Příprava:** Mapa z [`odpoved`](#symbol-10e6e0e4ac8491d0) s `dny` 12 a `stav` `orientacni`.

**Požadovaný assert contract:** `gmiText` je `6.9%` a `gmiPoznamka` obsahuje „orientační“ a „méně než 14 dní“.

**Meze:** Ověřují se jen podřetězce poznámky; název uvádí rozmezí 10 až 13 dní, zkouší se jen 12. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-54acb215ced983c5"></a>
#### 1.5 Štítek CV: 36 % je „Stabilní“, 40 % a 50 % „Vyšší kolísání“

**ID:** `SYMBOL-54acb215ced983c5` · **Volání `test`:** ř. 88 · **Callback:** `88–101` · **Původní název:** `b19_2_cv_jeden_stitek_2026_10_02`

**Příprava:** Mapy z [`odpoved`](#symbol-10e6e0e4ac8491d0) s přepsaným `cv_percent` na 36.0, 40.0 a 50.0.

**Požadovaný assert contract:** `cvInterpretation` je pro 36.0 „Stabilní“, pro 40.0 a 50.0 „Vyšší kolísání“.

**Meze:** Hodnoty mezi 36 a 40 se nezkouší; název „jeden štítek“ dokládá jen, že 40 i 50 mají stejný text. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-db324d47b65f0085"></a>
#### 1.6 Texty cílů a nápovědy přehledu mají jen uznávané cíle

**ID:** `SYMBOL-db324d47b65f0085` · **Volání `test`:** ř. 103 · **Callback:** `103–110` · **Původní název:** `b19_6_napoveda_jen_uznavane_cile_2026_10_02`

**Příprava:** Veřejné konstanty `textCiluPrehledu` a `textNapovedyPrehledu` z importovaných produkčních modulů; jejich hodnoty se zde nečetly.

**Požadovaný assert contract:** `textCiluPrehledu` obsahuje „CV ≤ 36 %“ a „≥ 70 %“ a neobsahuje „GMI“ ani „6–8“; `textNapovedyPrehledu` neobsahuje `GMI < 7` a obsahuje „cílem HbA1c od lékaře“.

**Meze:** Jde o podřetězce konstant; které obrazovky texty zobrazují, případ neověřuje. Vazba: texty nápovědy a cílů nemají vlastní CALC kartu; případ ověřuje jen podřetězce konstant.

<a id="symbol-e99ddfde6ab842cc"></a>
#### 1.7 Soubor `lib/core/services/report_generator_service.dart` neexistuje

**ID:** `SYMBOL-e99ddfde6ab842cc` · **Volání `test`:** ř. 112 · **Callback:** `112–117` · **Původní název:** `b19_6_mrtvy_mobilni_pdf_smazan_2026_10_02`

**Příprava:** Cesta relativní k pracovnímu adresáři `mobile`.

**Požadovaný assert contract:** `File(...).existsSync()` vrací `false`.

**Meze:** Kontroluje se jen neexistence souboru na této cestě, ne že stejný kód nikde jinde není; výsledek závisí na pracovním adresáři běhu. Vazba: případ ověřuje jen neexistenci souboru; nejde o výpočet.

<a id="symbol-85488d29e2648d37"></a>
#### 1.8 Lišta TIR s TITR má jediný zelený `Container`

**ID:** `SYMBOL-85488d29e2648d37` · **Volání `testWidgets`:** ř. 119 · **Callback:** `119–147` · **Původní název:** `b19_3_titr_bez_zelene_2026_10_02`

**Příprava:** [`TirBar`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-5a471b945d10e581) v `MaterialApp` s českou lokalizací: `inPct` 75, `lowPct` 3, `highPct` 22 a `titrPct` 62.

**Požadovaný assert contract:** Je nalezen právě 1 widget s textem obsahujícím `TITR` a právě 1 `Container`, jehož dekorace je `BoxDecoration` s barvou `DT.gluIn` (filtr `where`).

**Meze:** Komentář ř. 137 tvrdí, že zelenou tečku smí mít jen legenda „V cíli“; aserce jen počítá zelené `Container` a nezjišťuje, ke které části widgetu patří. Vazba: [CALC-UI-TIR-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-tir-presentation).

### Vlastní pomocné definice a registrace

<a id="symbol-10e6e0e4ac8491d0"></a>
#### `odpoved`

**ID:** `SYMBOL-10e6e0e4ac8491d0` · **Umístění:** `24–46` · **Role:** pomocná definice

Vrátí mapu odpovědi statistik CGM za 14 dní: průměr glykémie `avg_glucose` 8,0 mmol/l, `sd_glucose` 2,4, CV 30 %, GMI 6,9 % a 52 mmol/mol, TIR 75 %, TBR 3 % a 0,5 %, TAR 22 % a 4 %, 4000 měření a 95 % aktivity senzoru. Pole `titr_percent`, `days_with_data` a `gmi_stav` přidá, jen když je argument zadaný. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1.1, 1.2, 1.3, 1.4, 1.5).

<a id="symbol-68c21403bb052b63"></a>
#### `main`

**ID:** `SYMBOL-68c21403bb052b63` · **Umístění:** `48–148` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu a 4 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-394d0e188420d587"></a>
#### `main.@group:1`

**ID:** `SYMBOL-394d0e188420d587` · **Volání:** ř. 49 · **Umístění:** `49–86` · **Role:** registrační kořen

Skupina `B19.1 GMI` registruje 4 případy (č. 1.1, 1.2, 1.3, 1.4).

## Modul 2: `b25_4_recovery_banner_2026_10_03_test.dart`

**Zdroj:** `mobile/test/b25_4_recovery_banner_2026_10_03_test.dart`

Případy čtou text `recoveryLowBanner` z tříd lokalizace `AppLocalizationsCs`, `AppLocalizationsEn` a `AppLocalizationsSk` a výřez zdroje `lib/presentation/widgets/meal_insight_card.dart` jako text, relativně k pracovnímu adresáři `mobile`. Seznam zakázaných podřetězců `_zakazane` (ř. 20–27) nemá vlastní identitu. Hlavička souboru (ř. 1–11) popisuje změnu banneru nízké recovery v kalkulačce dávky na text bez rady ke směru dávky; věta, že se výpočet dávky ani příznak `recoveryLow` nemění, je tvrzení autora testu a případy ji neověřují.

### Dohledatelné test cases

<a id="symbol-1bbd23acb255a0fd"></a>
#### 2.1 Text banneru nízké recovery v cs, en a sk nemá radu k dávce a zmiňuje HRV

**ID:** `SYMBOL-1bbd23acb255a0fd` · **Volání `test`:** ř. 31 · **Callback:** `31–47` · **Skupina:** [`main.@group:1`](#symbol-d9166a045a298223) · **Původní název:** `recovery_banner_bez_rady_k_davce_cs_en_sk_2026_10_03`

**Příprava:** Texty `recoveryLowBanner` ze tříd `AppLocalizationsCs`, `AppLocalizationsEn` a `AppLocalizationsSk`.

**Požadovaný assert contract:** Žádný text po převodu na malá písmena neobsahuje podřetězec ze seznamu `_zakazane` (`opatrn`, `korekc`, `correction`, `cautious`, `dávku sniž`, `uber`) a obsahuje `hrv`; český text obsahuje „častěji se koukněte na glykémii“ a „Aplikace dávku nemění“.

**Meze:** Jde o podřetězce, ne o celé znění; anglický a slovenský text se kromě zakázaných podřetězců a `hrv` nekontroluje. Komentář ř. 44 uvádí, že se hlídá jen nové znění s vykáním. Vazba: případ ověřuje text nebo výřez zdroje; výpočet dávky se nevolá.

<a id="symbol-8b4e91aea7713cf4"></a>
#### 2.2 Výřez kalkulačky mezi `if (state.recoveryLow` a `M298c: Sick day warning` bere text z lokalizace

**ID:** `SYMBOL-8b4e91aea7713cf4` · **Volání `test`:** ř. 49 · **Callback:** `49–66` · **Skupina:** [`main.@group:1`](#symbol-d9166a045a298223) · **Původní název:** `recovery_banner_v_kalkulacce_z_l10n_2026_10_03`

**Příprava:** Zdroj `lib/presentation/widgets/meal_insight_card.dart` čtený jako text; výřez od `if (state.recoveryLow` po první `M298c: Sick day warning` za ním.

**Požadovaný assert contract:** Značky výřezu existují, výřez obsahuje `recoveryLowBanner` a po vynechání řádků začínajících `//` (filtr `where`) a převodu na malá písmena neobsahuje `opatrnější` ani `korekci`.

**Meze:** Textová kontrola zdroje, ne běh widgetu; komentář za kódem na stejném řádku se nevynechá. Že se banner skutečně zobrazí, případ neověřuje. Vazba: případ ověřuje text nebo výřez zdroje; výpočet dávky se nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-785aa44fc8943d2e"></a>
#### `main`

**ID:** `SYMBOL-785aa44fc8943d2e` · **Umístění:** `29–68` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-d9166a045a298223"></a>
#### `main.@group:1`

**ID:** `SYMBOL-d9166a045a298223` · **Volání:** ř. 30 · **Umístění:** `30–67` · **Role:** registrační kořen

Skupina `B25.4 banner nízké recovery` registruje 2 případy (č. 2.1, 2.2).

## Modul 3: `b27_2_text_nemoci_2026_10_03_test.dart`

**Zdroj:** `mobile/test/b27_2_text_nemoci_2026_10_03_test.dart`

Případy volají [`SickDayResult.fromJson`](../mobile/oura-klient.md#symbol-f1dc1c2bb45cf15b) a čtou záložní konstantu `kSickDayTextZaloha`; strážní případ čte výřezy produkčních zdrojů jako text přes [`_vyrez`](#symbol-a9bdcf4a379cef11) a [`_textZdroje`](#symbol-0d86bd3c2cc573ca). Konstanty `_textOura06` (ř. 19–22, očekávaný text nemoci s ketony nad 11,1 mmol/l) a `_zakazane` (ř. 24) nemají vlastní identitu. Hlavička souboru (ř. 1–12) popisuje runbook B27.2 a stav před opravou. Serverovou stranu téže změny popisuje [stránka backendových testů B27.2](backend-udalosti-pod-3-nemoc-ulohy-hc-oura-vymaz-a-verze.md).

### Dohledatelné test cases

<a id="symbol-be9f0cfbba7e5991"></a>
#### 3.1 Text a nadpis nemoci ze serveru se převezmou beze změny

**ID:** `SYMBOL-be9f0cfbba7e5991` · **Volání `test`:** ř. 51 · **Callback:** `51–62` · **Skupina:** [`main.@group:1`](#symbol-35c197cfe144134f) · **Původní název:** `text_nemoci_ze_serveru_model_oura_06_2026_10_03`

**Příprava:** Mapa s `detected` `true`, `severity` `alert`, `temp_deviation` 0.6, `nadpis` „Možná nemoc“ a polem `text` i `recommended_actions` s textem `_textOura06`.

**Požadovaný assert contract:** `text` výsledku [`SickDayResult.fromJson`](../mobile/oura-klient.md#symbol-f1dc1c2bb45cf15b) je `_textOura06` a `nadpis` je „Možná nemoc“.

**Meze:** Teplotní odchylka ani závažnost se nevyhodnocují; případ ověřuje převzetí polí. Vazba: případ ověřuje text nebo výřez zdroje; výpočet dávky se nevolá.

<a id="symbol-336a544d3aa7f608"></a>
#### 3.2 Starší server bez pole `text` dá záložní text, ne staré rady

**ID:** `SYMBOL-336a544d3aa7f608` · **Volání `test`:** ř. 64 · **Callback:** `64–81` · **Skupina:** [`main.@group:1`](#symbol-35c197cfe144134f) · **Původní název:** `text_nemoci_starsi_server_zalozni_konstanta_2026_10_03`

**Příprava:** Mapa s `detected`, `severity` `urgent` a starými radami v `recommended_actions` bez `text`; dále konstantní `SickDayResult` se `severity` `warning`.

**Požadovaný assert contract:** `text` je `kSickDayTextZaloha` a nadpis „Možná nemoc“; pro `warning` je nadpis ([`SickDayResult.nadpis`](../mobile/oura-klient.md#symbol-9e5e710e413f2a59)) „Tělo pod zátěží“.

**Meze:** Komentář ř. 65–66 uvádí, že se staré rady nesmí zobrazit; aserce kontroluje jen, že `text` je záložní konstanta, obrazovku nevidí. Vazba: případ ověřuje text nebo výřez zdroje; výpočet dávky se nevolá.

<a id="symbol-f88d97eee7fadfed"></a>
#### 3.3 Záložní text má věty serveru a nemá slovo o dávce

**ID:** `SYMBOL-f88d97eee7fadfed` · **Volání `test`:** ř. 83 · **Callback:** `83–93` · **Skupina:** [`main.@group:1`](#symbol-35c197cfe144134f) · **Původní název:** `zalozni_text_stejna_veta_jako_server_2026_10_03`

**Příprava:** Konstanta `kSickDayTextZaloha`.

**Požadovaný assert contract:** Obsahuje „Inzulin nevysazujte“, „Měřte častěji“, „hlavně nad 11,1 mmol/l“ a „Postup při nemoci proberte“; po převodu na malá písmena neobsahuje `dávk` ani podřetězec ze `_zakazane` (`opatrnější dávk`, `opatrnejsi davk`, `13,9`).

**Meze:** Shoda se serverovou větou se neověřuje porovnáním se serverem; jsou to podřetězce. Název „stejná věta jako server“ je záměr autora. Vazba: případ ověřuje text nebo výřez zdroje; výpočet dávky se nevolá.

<a id="symbol-d5091c9bb3813307"></a>
#### 3.4 Výřezy dashboardu, kalkulačky a `SickDayResult` nemají opatrnější dávku, `13,9` ani „dávkování“

**ID:** `SYMBOL-d5091c9bb3813307` · **Volání `test`:** ř. 95 · **Callback:** `95–121` · **Skupina:** [`main.@group:1`](#symbol-35c197cfe144134f) · **Původní název:** `strazni_text_nemoci_bez_opatrnejsi_davky_a_13_9_2026_10_03`

**Příprava:** Výřezy z [`_vyrez`](#symbol-a9bdcf4a379cef11): `dashboard_page.dart` od `class _SickDayBannerState` po další třídu, `meal_insight_card.dart` od `M298c: Sick day warning` po `// Pizza effect` a `oura_api_client.dart` od `kSickDayTextZaloha =` po `enum MorningStrainFreshness`; text výřezu upraví [`_textZdroje`](#symbol-0d86bd3c2cc573ca).

**Požadovaný assert contract:** Žádný upravený výřez neobsahuje podřetězec ze `_zakazane` ani `dávkování`; [`_vyrez`](#symbol-a9bdcf4a379cef11) navíc požaduje, aby se počáteční i koncová značka ve zdroji našly.

**Meze:** Textová kontrola zdroje, ne běh obrazovek. Komentář ř. 118 jmenuje jen kalkulačku a dashboard, aserce na `dávkování` se ale týká i výřezu `SickDayResult`. [`_textZdroje`](#symbol-0d86bd3c2cc573ca) vynechá jen celé řádky komentářů. Vazba: případ ověřuje text nebo výřez zdroje; výpočet dávky se nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-0d86bd3c2cc573ca"></a>
#### `_textZdroje`

**ID:** `SYMBOL-0d86bd3c2cc573ca` · **Umístění:** `26–38` · **Role:** pomocná definice

Doc komentář na ř. 26–27, deklarace na ř. 28: rozdělí text na řádky, vynechá řádky, které po odsazení začínají `//` (filtr `where`), rozbalí escape `\uXXXX` na znaky (`replaceAllMapped` s regulárním výrazem) a vrátí text malými písmeny. Doc komentář uvádí, že helper zahodí řádkové komentáře; kód vynechá jen řádky, které jsou celé komentářem, komentář za kódem na stejném řádku zůstane. Platí kód (FIND-D3-1891). Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 3.4).

<a id="symbol-a9bdcf4a379cef11"></a>
#### `_vyrez`

**ID:** `SYMBOL-a9bdcf4a379cef11` · **Umístění:** `40–47` · **Role:** pomocná definice

Přečte soubor jako text, najde první výskyt značky `od` a za ním první výskyt značky `po`; chybějící značka selže v aserci s důvodem, který jmenuje soubor a značku. Vrátí výřez od začátku `od` po začátek `po`. Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 3.4).

<a id="symbol-62fdef671347418b"></a>
#### `main`

**ID:** `SYMBOL-62fdef671347418b` · **Umístění:** `49–123` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-35c197cfe144134f"></a>
#### `main.@group:1`

**ID:** `SYMBOL-35c197cfe144134f` · **Volání:** ř. 50 · **Umístění:** `50–122` · **Role:** registrační kořen

Skupina `B27.2 text nemoci` registruje 4 případy (č. 3.1, 3.2, 3.3, 3.4).

## Modul 4: `asistent_katalogu_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/asistent/asistent_katalogu_2026_10_12_test.dart`

Případy volají [`AsistentKatalogu`](../mobile/asistent-sluzba.md#symbol-b56513bb68cbf9f4) přes lokální funkci [`main.asistent`](#symbol-40ccf227448b2b60) nad falešným Responses API [`FalesneResponses`](#symbol-e8bc5291eeca5c7b) ze sdíleného pomocníka (modul 5), falešným poskytovatelem přihlášení [`FalesnaOpenAi`](siwc-testovaci-pomocnik.md#symbol-feaece275c3ab638) a trezorem v paměti [`TrezorVPameti`](siwc-testovaci-pomocnik.md#symbol-5af7626d827af5ed) ze sdíleného `siwc_pomocnik.dart`. `setUp` uloží přihlášený profil přes [`ulozPrihlasenyProfil`](#symbol-6f9e0c55246ba34f), hodiny vracejí pevný čas `ted` (12. 10. 2026 10:00 UTC) a čekání před opakováním se jen zapisuje do seznamu `cekani`. Položky `rohlik` a `snickers` (ř. 76–85) sestaví `main` z [`polozka`](#symbol-0e242c52bed188d3). Hlavička souboru (ř. 1–12) jmenuje hlídané chování; u místního limitu odporuje kódu (FIND-D3-1890, viz případ 4.23). Testovací tokeny a e-mail se neopisují.

### Dohledatelné test cases

<a id="symbol-24f468a67e4065c5"></a>
#### 4.1 Volání funkce složené z delt je dokument v1 pro náhled se stejnou validací jako soubor

**ID:** `SYMBOL-24f468a67e4065c5` · **Volání `test`:** ř. 88 · **Callback:** `89–133` · **Skupina:** [`main.@group:1`](#symbol-5c095f50dd610f31) · **Původní název:** `volani_funkce_z_delt_je_dokument_v1_pro_nahled_2026_10_12`

**Příprava:** Fronta API dostane [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f) se streamem z [`streamFunkce`](#symbol-9e6c728f42b8fbfe) nad [`argumentyNavrhu`](#symbol-bff856ae49ba7f49) s položkami `rohlik` a `snickers` a poznámkou; dotaz přes [`main.asistent`](#symbol-40ccf227448b2b60).

**Požadovaný assert contract:** Návrh má 2 položky celkem, 2 zobrazené a 2 platné, není oříznutý a nese poznámku z argumentů; dokument má právě klíče `format`, `version`, `items` s `kFormatKatalogu`, `kVerzeKatalogu` a položkami přesně podle modelu. [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) s existujícím názvem „Rohlík žitný“ a `zdrojAi` dá první řádek `odmitnuta` a druhý `nova` s varováními `zdroj_ai` a `odhad_ai`. Odpověď má `requestId` `req_ok1`, model `gpt-6-mini` a web search dostupný; profil v trezoru ([`profilVTrezoru`](#symbol-9a1cb004e1cb2c8b)) si zapamatuje model a `web_search` `ano`. API dostalo 1 tělo s modelem `gpt-6-mini` a prvním nástrojem `web_search`, poslední autorizace nese testovací přístupový token (hodnota se neopisuje) a limit započítal 1 dotaz.

**Meze:** Komentář ř. 116 uvádí, že AI duplicitu jen přeskočí; to je záměr autora. Obsah streamu je syntetický; skutečné Responses API se nevolá. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-f373afc9dfd264de"></a>
#### 4.2 Funkce pojmenovaná s namespace `glucobite.navrhni_polozky` se přijme

**ID:** `SYMBOL-f373afc9dfd264de` · **Volání `test`:** ř. 135 · **Callback:** `135–146` · **Skupina:** [`main.@group:1`](#symbol-5c095f50dd610f31) · **Původní název:** `funkce_pojmenovana_s_namespace_2026_10_12`

**Příprava:** [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f) se streamem z [`streamFunkce`](#symbol-9e6c728f42b8fbfe) nad [`argumentyNavrhu`](#symbol-bff856ae49ba7f49) s položkou `rohlik` a jménem funkce `glucobite.navrhni_polozky`.

**Požadovaný assert contract:** Návrh má 1 položku celkem.

**Meze:** Ostatní vlastnosti návrhu se nekontrolují. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-1aca68be054ff218"></a>
#### 4.3 Záložní JSON katalogu v textové odpovědi se použije místo volání funkce

**ID:** `SYMBOL-1aca68be054ff218` · **Volání `test`:** ř. 148 · **Callback:** `148–159` · **Skupina:** [`main.@group:1`](#symbol-5c095f50dd610f31) · **Původní název:** `zaloha_json_v_textu_misto_volani_funkce_2026_10_12`

**Příprava:** JSON s `format` `kFormatKatalogu`, `version` 1 a položkou `rohlik` vložený do bloku kódu v textu z [`streamTextu`](#symbol-c122769e15171a08) a [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f).

**Požadovaný assert contract:** Položky dokumentu návrhu jsou přesně `[rohlik]`.

**Meze:** Jiné tvary textu (bez bloku kódu, víc bloků) se nezkouší. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-0df0a6e96c474db3"></a>
#### 4.4 Odpověď textem bez katalogu je otázka bez návrhu a průběžný text jde do `priTextu`

**ID:** `SYMBOL-0df0a6e96c474db3` · **Volání `test`:** ř. 161 · **Callback:** `161–170` · **Skupina:** [`main.@group:1`](#symbol-5c095f50dd610f31) · **Původní název:** `odpoved_textem_je_otazka_bez_navrhu_2026_10_12`

**Příprava:** Text otázky „Myslíte Snickers 50 g, nebo 2pack?“ přes [`streamTextu`](#symbol-c122769e15171a08); `priTextu` přidává průběžné texty do seznamu `zive`.

**Požadovaný assert contract:** Návrh je `null`, text odpovědi je otázka, poslední průběžný text je celá otázka a průběžných textů jsou aspoň 2.

**Meze:** [`streamTextu`](#symbol-c122769e15171a08) dělí text na 2 delty; jiné dělení se nezkouší. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-25a1a5dbb8ce8f71"></a>
#### 4.5 Víc než 50 položek: návrh nese 60, zobrazí prvních 50 a je oříznutý

**ID:** `SYMBOL-25a1a5dbb8ce8f71` · **Volání `test`:** ř. 172 · **Callback:** `172–182` · **Skupina:** [`main.@group:1`](#symbol-5c095f50dd610f31) · **Původní název:** `vic_nez_50_polozek_zobrazeno_prvnich_50_2026_10_12`

**Příprava:** 60 položek z [`polozka`](#symbol-0e242c52bed188d3) („Jídlo 1“ až „Jídlo 60“, jednotka `g`, porce 100, `grams` `null`) přes [`streamFunkce`](#symbol-9e6c728f42b8fbfe) a [`argumentyNavrhu`](#symbol-bff856ae49ba7f49).

**Požadovaný assert contract:** `pocetCelkem` je 60, `pocetZobrazeno` 50, `oriznuto` `true` a poslední položka dokumentu je vstupní položka s indexem 49.

**Meze:** Strop 50 je v asercích jako číslo; konstantu `AsistentKonstanty.maxPolozek` případ nečte. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-5941750d98d45cf5"></a>
#### 4.6 Neplatný JSON argumentů je chyba `neplatnyVystup` s kódem `json_invalid`

**ID:** `SYMBOL-5941750d98d45cf5` · **Volání `test`:** ř. 186 · **Callback:** `186–197` · **Skupina:** [`main.@group:2`](#symbol-40a4d39f4ee83c96) · **Původní název:** `spatny_json_argumentu_2026_10_12`

**Příprava:** [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f) se streamem z [`streamFunkce`](#symbol-9e6c728f42b8fbfe) nad nedokončeným textem JSON.

**Požadovaný assert contract:** Dotaz skončí [`AsistentChyba`](../mobile/asistent-format-limit.md#symbol-5c70c8ab813fb658) s důvodem `neplatnyVystup`, kódem `json_invalid` a `requestId` `req_ok1`.

**Meze:** Že se nic neuloží, uvádí jen název skupiny; ukládání se v případu nezkouší. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-c230f24568a20f52"></a>
#### 4.7 Argumenty, kde `polozky` není seznam, jsou chyba `neplatnyVystup`

**ID:** `SYMBOL-c230f24568a20f52` · **Volání `test`:** ř. 199 · **Callback:** `199–207` · **Skupina:** [`main.@group:2`](#symbol-40a4d39f4ee83c96) · **Původní název:** `argumenty_bez_seznamu_polozek_2026_10_12`

**Příprava:** [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f) se streamem z [`streamFunkce`](#symbol-9e6c728f42b8fbfe) nad JSON s `polozky` jako textem a polem `x`.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `neplatnyVystup` (matcher [`_chyba`](#symbol-2263e3a19c737c69)).

**Meze:** Kód chyby se nekontroluje. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-88745b338de9c954"></a>
#### 4.8 Neplatná položka projde do návrhu, ale validace náhledu ji odmítne

**ID:** `SYMBOL-88745b338de9c954` · **Volání `test`:** ř. 209 · **Callback:** `210–218` · **Skupina:** [`main.@group:2`](#symbol-40a4d39f4ee83c96) · **Původní název:** `neplatna_polozka_projde_validaci_jako_odmitnuta_2026_10_12`

**Příprava:** Položka z [`polozka`](#symbol-0e242c52bed188d3) s adresou webu v názvu, poslaná přes [`streamFunkce`](#symbol-9e6c728f42b8fbfe) a [`argumentyNavrhu`](#symbol-bff856ae49ba7f49).

**Požadovaný assert contract:** Návrh má 0 platných položek; [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) bez existujících názvů dá jediný řádek ve stavu `odmitnuta`, který nelze vybrat.

**Meze:** Důvod odmítnutí (adresa v názvu) aserce nečte. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-fa1d05c5556cc96e"></a>
#### 4.9 Stream jen s `response.completed` je chyba `prazdnyVysledek`

**ID:** `SYMBOL-fa1d05c5556cc96e` · **Volání `test`:** ř. 220 · **Callback:** `220–226` · **Skupina:** [`main.@group:2`](#symbol-40a4d39f4ee83c96) · **Původní název:** `prazdny_vysledek_2026_10_12`

**Příprava:** [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f) s událostí z [`completed`](#symbol-9ef5f17f4b5c3455) bez výstupu.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `prazdnyVysledek` ([`_chyba`](#symbol-2263e3a19c737c69)).

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-015af745804d0cac"></a>
#### 4.10 `response.incomplete` je chyba `nedokonceno` s kódem důvodu

**ID:** `SYMBOL-015af745804d0cac` · **Volání `test`:** ř. 230 · **Callback:** `230–253` · **Skupina:** [`main.@group:3`](#symbol-c427f091ad428213) · **Původní název:** `response_incomplete_2026_10_12`

**Příprava:** Stream z [`sse`](#symbol-b0baad73a682e771): textová delta a událost `response.incomplete` s důvodem `max_output_tokens`.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `nedokonceno` a kódem `max_output_tokens`.

**Meze:** Částečný text před přerušením se nekontroluje. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-345d21be43c0c91e"></a>
#### 4.11 Stream bez `response.completed` je přerušení

**ID:** `SYMBOL-345d21be43c0c91e` · **Volání `test`:** ř. 255 · **Callback:** `255–266` · **Skupina:** [`main.@group:3`](#symbol-c427f091ad428213) · **Původní název:** `stream_bez_completed_je_preruseni_2026_10_12`

**Příprava:** Stream z [`sse`](#symbol-b0baad73a682e771) jen s deltou argumentů funkce.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `preruseno` ([`_chyba`](#symbol-2263e3a19c737c69)).

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-6849f9eedb52fe40"></a>
#### 4.12 `response.failed` s limitem plánu pozastaví odesílání do ručního obnovení

**ID:** `SYMBOL-6849f9eedb52fe40` · **Volání `test`:** ř. 268 · **Callback:** `269–300` · **Skupina:** [`main.@group:3`](#symbol-c427f091ad428213) · **Původní název:** `response_failed_limit_planu_pozastavi_odesilani_2026_10_12`

**Příprava:** Stream z [`sse`](#symbol-b0baad73a682e771) s chybou `subscription_sharing_usage_limit_exceeded`; jedna instance z [`main.asistent`](#symbol-40ccf227448b2b60).

**Požadovaný assert contract:** První dotaz skončí důvodem `limitPlanu` s nabídkou správy využití a [`AsistentKatalogu.pozastavenoLimitemPlanu`](../mobile/asistent-sluzba.md#symbol-f49dbf7cb80de720) je `true`; další dotaz skončí `limitPlanu` a API má stále 1 tělo. Po [`AsistentKatalogu.obnovitPoLimitu`](../mobile/asistent-sluzba.md#symbol-00301d042238ea0f) a novém streamu z [`streamFunkce`](#symbol-9e6c728f42b8fbfe) dotaz vrátí návrh a API má 2 těla.

**Meze:** Komentář ř. 293 popisuje záměr, že se další dotaz neodešle, dokud uživatel ručně nezkusí znovu; aserce to dokládá počtem těl. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-74ab669cf953ee94"></a>
#### 4.13 Při 401 proběhne 1 obnova tokenu a 1 nový pokus

**ID:** `SYMBOL-74ab669cf953ee94` · **Volání `test`:** ř. 304 · **Callback:** `304–318` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `401_jedna_obnova_tokenu_a_jeden_pokus_2026_10_12`

**Příprava:** Fronta: [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 401 s kódem `subscription_sharing_invalid_user`, pak úspěšný stream z [`streamFunkce`](#symbol-9e6c728f42b8fbfe).

**Požadovaný assert contract:** Odpověď má návrh, falešný poskytovatel dostal 1 požadavek na token ([`FalesnaOpenAi.tokenPozadavky`](siwc-testovaci-pomocnik.md#symbol-30586349df84bd18)), API 2 těla, poslední autorizace nese obnovený testovací token (hodnota se neopisuje) a limit započítal 1 dotaz.

**Meze:** Hodnotu obnoveného tokenu určuje sdílený `siwc_pomocnik.dart`; zde se neopisuje. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-e2cd9f326bbe59fb"></a>
#### 4.14 Druhé 401 po obnově je `prihlaseniNeplati` bez další obnovy

**ID:** `SYMBOL-e2cd9f326bbe59fb` · **Volání `test`:** ř. 320 · **Callback:** `321–335` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `401_podruhe_prihlaseni_neplati_bez_dalsi_obnovy_2026_10_12`

**Příprava:** 3× [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 401 v cyklu.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `prihlaseniNeplati` a nabídkou přihlášení; 1 požadavek na token a API 2 těla.

**Meze:** Třetí odpověď ve frontě zůstane nevyužitá; to aserce nekontroluje. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-5b70e2dbea2f7ea1"></a>
#### 4.15 403 bez nároku je `nemaNarok` bez opakování a bez obnovy tokenu

**ID:** `SYMBOL-5b70e2dbea2f7ea1` · **Volání `test`:** ř. 337 · **Callback:** `337–354` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `403_bez_naroku_bez_opakovani_2026_10_12`

**Příprava:** [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 403 s kódem `subscription_sharing_user_not_eligible`.

**Požadovaný assert contract:** Chyba `nemaNarok` s `requestId` `req_err1` a nabídkou správy využití; API 1 tělo a žádný požadavek na token.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-5dfc6593f44cf109"></a>
#### 4.16 403 s detailem je `odmitnuto`, 403 se zamítnutým rozsahem je `chybaNastaveni`

**ID:** `SYMBOL-5dfc6593f44cf109` · **Volání `test`:** ř. 356 · **Callback:** `356–374` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `403_s_detailem_a_chyba_nastaveni_2026_10_12`

**Příprava:** Fronta: [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 403 s `detail` „Region not supported“, pak 403 s kódem `chatpass_v2_scope_not_authorized`; jedna instance z [`main.asistent`](#symbol-40ccf227448b2b60).

**Požadovaný assert contract:** První dotaz skončí `odmitnuto` s detailem „Region not supported“, druhý `chybaNastaveni`.

**Meze:** Počet těl ani obnova tokenu se nekontrolují. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-2e2b3389192a93ac"></a>
#### 4.17 429 s limitem plánu je `limitPlanu` bez opakování

**ID:** `SYMBOL-2e2b3389192a93ac` · **Volání `test`:** ř. 376 · **Callback:** `376–384` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `429_limit_planu_http_2026_10_12`

**Příprava:** [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 429 s kódem `subscription_sharing_usage_limit_exceeded`.

**Požadovaný assert contract:** Chyba `limitPlanu` a API 1 tělo.

**Meze:** Pozastavení dalších dotazů se u 429 nezkouší. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-e0040e4e52eb4498"></a>
#### 4.18 503 se 2× zopakuje, pak je důvod `nedostupne`

**ID:** `SYMBOL-e0040e4e52eb4498` · **Volání `test`:** ř. 386 · **Callback:** `386–397` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `503_dve_opakovani_pak_nedostupne_2026_10_12`

**Příprava:** 3× [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 503 s kódem `subscription_sharing_usage_unavailable`.

**Požadovaný assert contract:** Chyba `nedostupne`, API 3 těla a zapsaná čekání 2 s a 8 s.

**Meze:** Na čekání se nečeká, jen se zapisuje přes `cekej` z [`main.asistent`](#symbol-40ccf227448b2b60). Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-169ebbe31aa3d207"></a>
#### 4.19 Odmítnutý web search: 1 pokus bez něj, zapamatování a další dotaz rovnou bez něj

**ID:** `SYMBOL-169ebbe31aa3d207` · **Volání `test`:** ř. 399 · **Callback:** `400–427` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `web_search_odmitnut_jeden_pokus_bez_nej_a_zapamatovano_2026_10_12`

**Příprava:** Fronta: [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 400 `subscription_sharing_unsupported_capability` s `param` `tools[0]`, pak 2 streamy z [`streamFunkce`](#symbol-9e6c728f42b8fbfe). Lokální funkce [`main.@group:4.@test:7.maWeb`](#symbol-a301c514578abb1a) zjistí nástroj `web_search` v těle.

**Požadovaný assert contract:** První odpověď nese `webSearchNedostupny` a návrh; 1. tělo má web search, 2. ne a profil ([`profilVTrezoru`](#symbol-9a1cb004e1cb2c8b)) má `web_search` `ne`. Druhý dotaz má 3. tělo bez web search a `webSearchNedostupny`; API má 3 těla a limit 2 dotazy.

**Meze:** Komentář ř. 421 uvádí, že nevzniká zbytečný 400; aserce to dokládá počtem těl. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-fd2b30d9a196ce5d"></a>
#### 4.20 Nepodporovaný model je `modelNedostupny` bez opakování a model se zapomene

**ID:** `SYMBOL-fd2b30d9a196ce5d` · **Volání `test`:** ř. 429 · **Callback:** `429–445` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `nepodporovany_model_zapomenut_2026_10_12`

**Příprava:** Profil uložený přes [`ulozPrihlasenyProfil`](#symbol-6f9e0c55246ba34f) s modelem `gpt-6-mini`; [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 400 s `param` `model`.

**Požadovaný assert contract:** Chyba `modelNedostupny`, API 1 tělo a model v profilu ([`profilVTrezoru`](#symbol-9a1cb004e1cb2c8b)) je `null`.

**Meze:** Komentář ř. 443: stejné tělo se znovu neposílá; dokládá to počet těl. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-4f5d64a444480545"></a>
#### 4.21 Výjimka klienta mimo seznam modelů je důvod `sit`

**ID:** `SYMBOL-4f5d64a444480545` · **Volání `test`:** ř. 447 · **Callback:** `447–458` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `bez_site_2026_10_12`

**Příprava:** Vlastní `MockClient`: na `AsistentKonstanty.modelsUrl` vrátí `modely` atrapy, jinak vyhodí `http.ClientException`; předán do [`main.asistent`](#symbol-40ccf227448b2b60) jako `klient`.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `sit`.

**Meze:** Simuluje se jen výjimka klienta; skutečná síť se nevolá. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-96c4ceadce0f0619"></a>
#### 4.22 Bez přihlášení se nic neodešle ani nezapočítá

**ID:** `SYMBOL-96c4ceadce0f0619` · **Volání `test`:** ř. 460 · **Callback:** `460–468` · **Skupina:** [`main.@group:4`](#symbol-f357b5461267625d) · **Původní název:** `neprihlaseno_nic_neodesle_2026_10_12`

**Příprava:** Mapa `data` trezoru se vyprázdní.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `neprihlaseno`, API nemá žádnou autorizaci a limit žádný dotaz.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-7c4bdb90d433e312"></a>
#### 4.23 Dotaz nad limitem `AsistentKonstanty.maxDotazu` je zablokovaný a po 24 h se uvolní

**ID:** `SYMBOL-7c4bdb90d433e312` · **Volání `test`:** ř. 474 · **Callback:** `474–498` · **Skupina:** [`main.@group:5`](#symbol-84859a9bcf0d3b85) · **Původní název:** `51_dotaz_zablokovan_a_po_24_h_se_uvolni_2026_10_12`

**Příprava:** [`AsistentLimit`](../mobile/asistent-format-limit.md#symbol-5b7b368b84165a4b) nad úložištěm ze `setUp` s hodinami `ted`; `n` = `AsistentKonstanty.maxDotazu` započtení, mezi nimi posun o 1 minutu.

**Požadovaný assert contract:** Po `n` započteních `zbyva` vrátí 0 a další `zapocitat` skončí `mistniLimit` s `dalsiPokusZa` 24 h minus `n` minut. Po posunu `ted` na 13. 10. 2026 10:00:01 UTC se 1 dotaz započítá a další skončí `mistniLimit`.

**Meze:** Název mluví o 51. dotazu, kód bere limit z konstanty; podle komentáře ř. 471–472 se limit změnil z 50 na 300 a modul 10 požaduje 300 (případ 10.3). Hlavička souboru přesto uvádí místní limit 50 za 24 h; platí kód (FIND-D3-1890). Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-ce3a89992e284457"></a>
#### 4.24 Přes asistenta nad limitem nic neodejde, po 24 h dotaz projde

**ID:** `SYMBOL-ce3a89992e284457` · **Volání `test`:** ř. 500 · **Callback:** `500–514` · **Skupina:** [`main.@group:5`](#symbol-84859a9bcf0d3b85) · **Původní název:** `pres_asistenta_nad_limitem_nic_neodejde_2026_10_12`

**Příprava:** Úložiště limitu naplněné `n` = `AsistentKonstanty.maxDotazu` časy z posledních minut před `ted`.

**Požadovaný assert contract:** Dotaz skončí `mistniLimit` a API nemá žádné tělo; po posunu `ted` o 24 h a novém streamu z [`streamFunkce`](#symbol-9e6c728f42b8fbfe) dotaz vrátí návrh.

**Meze:** Případ nezkouší, kdy přesně nejstarší čas vypadne z okna. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-e58be23e6b7f100f"></a>
#### 4.25 Zrušení během streamu ukončí dotaz `zruseno` a souběžný druhý dotaz se odmítne

**ID:** `SYMBOL-e58be23e6b7f100f` · **Volání `test`:** ř. 518 · **Callback:** `518–542` · **Skupina:** [`main.@group:6`](#symbol-3e71355cb0d19922) · **Původní název:** `zruseni_behem_streamu_2026_10_12`

**Příprava:** Visící odpověď [`OdpovedApi.visici`](#symbol-1c1cf3a04b32c086) nad `StreamController`, který zavře `addTearDown`; [`ZruseniDotazu`](../mobile/asistent-sluzba.md#symbol-adfdebc9ceb43437) a `Completer` prvního textu dokončený v `priTextu`. Do proudu se pošle textová delta z [`sse`](#symbol-b0baad73a682e771).

**Požadovaný assert contract:** Po prvním textu je `bezi` `true` a druhý dotaz téže instance skončí `jinyDotazBezi`; po `zrusit()` první dotaz skončí `zruseno` a `bezi` je `false`.

**Meze:** Komentář ř. 537 uvádí, že druhý dotaz najednou nesmí; aserce to dokládá důvodem chyby. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-c118c8069714fa47"></a>
#### 4.26 Zrušení před odesláním nic neodešle ani nezapočítá

**ID:** `SYMBOL-c118c8069714fa47` · **Volání `test`:** ř. 544 · **Callback:** `544–552` · **Skupina:** [`main.@group:6`](#symbol-3e71355cb0d19922) · **Původní název:** `zruseni_pred_odeslanim_nic_neodesle_2026_10_12`

**Příprava:** [`ZruseniDotazu`](../mobile/asistent-sluzba.md#symbol-adfdebc9ceb43437) zrušené před dotazem.

**Požadovaný assert contract:** Dotaz skončí `zruseno`, API nemá tělo a limit dotaz.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-3a722c9750cf4e32"></a>
#### 4.27 Visící stream skončí po limitu odpovědi důvodem `casovyLimit`

**ID:** `SYMBOL-3a722c9750cf4e32` · **Volání `test`:** ř. 554 · **Callback:** `554–563` · **Skupina:** [`main.@group:6`](#symbol-3e71355cb0d19922) · **Původní název:** `casovy_limit_odpovedi_2026_10_12`

**Příprava:** [`OdpovedApi.visici`](#symbol-1c1cf3a04b32c086) a [`main.asistent`](#symbol-40ccf227448b2b60) s `limitOdpovedi` 300 ms.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `casovyLimit`.

**Meze:** Případ čeká skutečný čas 300 ms; výchozí `AsistentKonstanty.limitOdpovedi` se nezkouší. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-ac9f219176962b7a"></a>
#### 4.28 Prázdný dotaz a dotaz o 2001 znacích se neodešlou

**ID:** `SYMBOL-ac9f219176962b7a` · **Volání `test`:** ř. 565 · **Callback:** `565–575` · **Skupina:** [`main.@group:6`](#symbol-3e71355cb0d19922) · **Původní název:** `prazdny_a_prilis_dlouhy_dotaz_2026_10_12`

**Příprava:** Dotaz z mezer a dotaz z 2001 znaků `a`.

**Požadovaný assert contract:** Dotaz z mezer skončí `prazdnyDotaz`, dlouhý dotaz `dlouhyDotaz` a API nemá žádnou autorizaci.

**Meze:** Přesná hranice délky se nezkouší; zkouší se jen 2001 znaků. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-bb3b8303655a048a"></a>
#### 4.29 V logu není token, text uživatele ani odpověď modelu

**ID:** `SYMBOL-bb3b8303655a048a` · **Volání `test`:** ř. 578 · **Callback:** `579–618` · **Původní název:** `zadny_token_text_uzivatele_ani_odpoved_modelu_v_logu_2026_10_12`

**Příprava:** `debugPrint` přesměrovaný do seznamu `log` a po případu vrácený přes `addTearDown`. Fronta: 401 s detailem obsahujícím testovací token, úspěšný stream s položkami `rohlik` a `snickers` z [`streamFunkce`](#symbol-9e6c728f42b8fbfe), 403 s detailem se značkou `TAJNY_DETAIL` a testovacím e-mailem a textová odpověď `Odpověď modelu SNICKERS_TEXT` z [`streamTextu`](#symbol-c122769e15171a08). Dotazy obsahují značku `MUJ_TEXT`.

**Požadovaný assert contract:** Log obsahuje `[AI]` a `req=req_ok1` a neobsahuje prefixy testovacích tokenů, `Bearer`, `MUJ_TEXT`, `Snickers`, `Rohlík`, `SNICKERS_TEXT`, `TAJNY_DETAIL` ani lokální část testovacího e-mailu (hodnoty tokenů a e-mailu se neopisují). Druhý dotaz skončí chybou. `toString` konstantní [`AsistentChyba`](../mobile/asistent-format-limit.md#symbol-5c70c8ab813fb658) s detailem `TAJNY_DETAIL` detail neobsahuje.

**Meze:** Kontroluje se jen výstup `debugPrint`; jiné cesty logování případ nehlídá. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

### Vlastní pomocné definice a registrace

<a id="symbol-2263e3a19c737c69"></a>
#### `_chyba`

**ID:** `SYMBOL-2263e3a19c737c69` · **Umístění:** `33–34` · **Role:** pomocná definice

Vrátí matcher `throwsA` pro [`AsistentChyba`](../mobile/asistent-format-limit.md#symbol-5c70c8ab813fb658) s daným důvodem (vlastnost `duvod` přes `having`). Podle výskytu jména ve zdroji ho používá 16 z 29 případů modulu (č. 4.7, 4.9, 4.11, 4.12, 4.16, 4.17, 4.18, 4.20, 4.21, 4.22, 4.23, 4.24, 4.25, 4.26, 4.27, 4.28).

<a id="symbol-5394b540754ead4a"></a>
#### `main`

**ID:** `SYMBOL-5394b540754ead4a` · **Umístění:** `36–619` · **Role:** registrační kořen

Registrační kořen: deklaruje pozdě inicializovaný RSA klíč, falešného poskytovatele, trezor, `SiwcSluzba`, atrapu API, úložiště limitu, seznam čekání a čas `ted` a sestaví položky `rohlik` a `snickers` z [`polozka`](#symbol-0e242c52bed188d3). Lokální `void main()` registruje `setUpAll`, `setUp`, 6 skupin a 1 případ na nejvyšší úrovni a definuje lokální funkci [`main.asistent`](#symbol-40ccf227448b2b60); volajícím je testovací framework.

<a id="symbol-9cfa09a6719de55a"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-9cfa09a6719de55a` · **Volání:** ř. 46 · **Umístění:** `46` · **Role:** registrační kořen

Jednou pro modul vytvoří testovací RSA klíč přes [`RsaKlic.novy`](siwc-testovaci-pomocnik.md#symbol-921156d7ef9b3f5d).

<a id="symbol-ce7dab6bab4fc611"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-ce7dab6bab4fc611` · **Volání:** ř. 48 · **Umístění:** `48–61` · **Role:** registrační kořen

Před každým případem založí falešného poskytovatele [`FalesnaOpenAi`](siwc-testovaci-pomocnik.md#symbol-feaece275c3ab638), trezor v paměti, [`SiwcSluzba`](../mobile/chatgpt-prihlaseni.md#symbol-c4d363f18047604e) nad jeho klientem s úložištěm [`SiwcUloziste`](../mobile/chatgpt-profil-a-stavy.md#symbol-fb5de48f7278b2f3) a okamžitým čekáním, novou atrapu [`FalesneResponses`](#symbol-e8bc5291eeca5c7b), úložiště limitu, prázdný seznam čekání a čas `ted` 12. 10. 2026 10:00 UTC; nakonec uloží přihlášený profil přes [`ulozPrihlasenyProfil`](#symbol-6f9e0c55246ba34f).

<a id="symbol-40ccf227448b2b60"></a>
#### `main.asistent`

**ID:** `SYMBOL-40ccf227448b2b60` · **Umístění:** `63–74` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-5394b540754ead4a)

Lokální funkce registrace: sestaví [`AsistentKatalogu`](../mobile/asistent-sluzba.md#symbol-b56513bb68cbf9f4) se službou SIWC ze `setUp`, klientem (výchozí klient atrapy přes [`FalesneResponses.klient`](#symbol-bd2f0fc9dc80b1d7)), limitem [`AsistentLimit`](../mobile/asistent-format-limit.md#symbol-5b7b368b84165a4b) nad úložištěm ze `setUp` s hodinami `ted`, čekáním, které jen zapíše dobu do `cekani`, hodinami `ted` a limitem odpovědi (výchozí `AsistentKonstanty.limitOdpovedi`). Podle výskytu jména ve zdroji ho používá 28 z 29 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 4.10, 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.19, 4.20, 4.21, 4.22, 4.24, 4.25, 4.26, 4.27, 4.28, 4.29).

<a id="symbol-5c095f50dd610f31"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5c095f50dd610f31` · **Volání:** ř. 87 · **Umístění:** `87–183` · **Role:** registrační kořen

Skupina `úspěch` registruje 5 případů (č. 4.1, 4.2, 4.3, 4.4, 4.5).

<a id="symbol-40a4d39f4ee83c96"></a>
#### `main.@group:2`

**ID:** `SYMBOL-40a4d39f4ee83c96` · **Volání:** ř. 185 · **Umístění:** `185–227` · **Role:** registrační kořen

Skupina `neplatný výstup = chyba, nic k uložení` registruje 4 případy (č. 4.6, 4.7, 4.8, 4.9).

<a id="symbol-c427f091ad428213"></a>
#### `main.@group:3`

**ID:** `SYMBOL-c427f091ad428213` · **Volání:** ř. 229 · **Umístění:** `229–301` · **Role:** registrační kořen

Skupina `stream` registruje 3 případy (č. 4.10, 4.11, 4.12).

<a id="symbol-f357b5461267625d"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f357b5461267625d` · **Volání:** ř. 303 · **Umístění:** `303–469` · **Role:** registrační kořen

Skupina `HTTP chyby` registruje 10 případů (č. 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.19, 4.20, 4.21, 4.22).

<a id="symbol-a301c514578abb1a"></a>
#### `main.@group:4.@test:7.maWeb`

**ID:** `SYMBOL-a301c514578abb1a` · **Umístění:** `416–417` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:4.@test:7`](#symbol-169ebbe31aa3d207)

Lokální funkce případu 4.19: vrátí, zda seznam `tools` předaného těla obsahuje nástroj typu `web_search` (`any`). Volá se na ř. 418–419 a ř. 423.

<a id="symbol-84859a9bcf0d3b85"></a>
#### `main.@group:5`

**ID:** `SYMBOL-84859a9bcf0d3b85` · **Volání:** ř. 473 · **Umístění:** `473–515` · **Role:** registrační kořen

Skupina `místní limit AsistentKonstanty.maxDotazu / 24 h` registruje 2 případy (č. 4.23, 4.24).

<a id="symbol-3e71355cb0d19922"></a>
#### `main.@group:6`

**ID:** `SYMBOL-3e71355cb0d19922` · **Volání:** ř. 517 · **Umístění:** `517–576` · **Role:** registrační kořen

Skupina `zrušení a časový limit` registruje 4 případy (č. 4.25, 4.26, 4.27, 4.28).

## Modul 5: `asistent_pomocnik.dart`

**Zdroj:** `mobile/test/core/ai/asistent/asistent_pomocnik.dart`

Sdílený pomocník bez `main` a bez případů; importují ho moduly 4 a 8 této stránky. Uloží přihlášený profil SIWC do trezoru v paměti (typy ze sdíleného `siwc_pomocnik.dart`, [`TrezorVPameti`](siwc-testovaci-pomocnik.md#symbol-5af7626d827af5ed)), skládá události SSE falešného Responses API a položky katalogu a obsahuje atrapu klienta `MockClient.streaming`. Hlavička souboru (ř. 1–5) uvádí, že nic neodchází do sítě; atrapa sama obsluhuje jen adresy modelů a odpovědí a jiné adrese vrátí 404. Testovací tokeny, identifikátory klienta a hostitele, subjekt a e-mail jsou literály pomocníka a neopisují se.

### Pomocné definice

<a id="symbol-6f9e0c55246ba34f"></a>
#### `ulozPrihlasenyProfil`

**ID:** `SYMBOL-6f9e0c55246ba34f` · **Umístění:** `19–38` · **Role:** pomocná definice

Doc komentář na ř. 19, deklarace na ř. 20: uloží přes [`SiwcUloziste`](../mobile/chatgpt-profil-a-stavy.md#symbol-fb5de48f7278b2f3) do předaného trezoru profil [`SiwcProfil`](../mobile/chatgpt-profil-a-stavy.md#symbol-7c10cf924a6d4484) se syntetickým identifikátorem hostitele agenta, klientem, subjektem, e-mailem, přístupovým a obnovovacím tokenem (hodnoty se neopisují), platností 1 hodinu od teď v UTC, rozsahy `SiwcKonstanty.scopes`, volitelným modelem a stavem web search (výchozí `nevime`). Modul sám případy nemá. Přes import ho podle výskytu jména v kódu používá modul 4 (případ 4.20, registrace [`main.@setUp:1`](#symbol-ce7dab6bab4fc611)) a modul 8 (registrace [`main.@group:4.@setUp:1`](#symbol-263c849d6ea307a4)).

<a id="symbol-9a1cb004e1cb2c8b"></a>
#### `profilVTrezoru`

**ID:** `SYMBOL-9a1cb004e1cb2c8b` · **Umístění:** `40–41` · **Role:** pomocná definice

Přečte z mapy `data` trezoru hodnotu pod klíčem `SiwcUloziste.klic` a dekóduje ji z JSON na mapu. Modul sám případy nemá. Přes import ho podle výskytu jména v kódu používá modul 4 (případy 4.1 a 4.19–4.20) a modul 8 (případ 8.14).

<a id="symbol-b0baad73a682e771"></a>
#### `sse`

**ID:** `SYMBOL-b0baad73a682e771` · **Umístění:** `43–45` · **Role:** pomocná definice

Doc komentář na ř. 43, deklarace na ř. 44: vrátí text jedné události SSE: řádek `event:` s hodnotou `type` mapy, řádek `data:` s JSON celé mapy a prázdný řádek. Modul sám případy nemá; v modulu ho podle výskytu jména ve zdroji používají helpery [`completed`](#symbol-9ef5f17f4b5c3455), [`streamFunkce`](#symbol-9e6c728f42b8fbfe), [`streamTextu`](#symbol-c122769e15171a08). Přes import ho podle výskytu jména v kódu používá modul 4 (případy 4.10–4.12 a 4.25) a modul 8 (případ 8.16).

<a id="symbol-9ef5f17f4b5c3455"></a>
#### `completed`

**ID:** `SYMBOL-9ef5f17f4b5c3455` · **Umístění:** `47–50` · **Role:** pomocná definice

Vrátí událost z [`sse`](#symbol-b0baad73a682e771) typu `response.completed` s odpovědí `resp_1`, stavem `completed` a volitelným seznamem `output` (výchozí prázdný). Modul sám případy nemá; v modulu ho podle výskytu jména ve zdroji používají helpery [`streamFunkce`](#symbol-9e6c728f42b8fbfe), [`streamTextu`](#symbol-c122769e15171a08). Přes import ho podle výskytu jména v kódu používá modul 4 (případ 4.9) a modul 8 (případy 8.16–8.17).

<a id="symbol-9e6c728f42b8fbfe"></a>
#### `streamFunkce`

**ID:** `SYMBOL-9e6c728f42b8fbfe` · **Umístění:** `52–83` · **Role:** pomocná definice

Doc komentář na ř. 52–53, deklarace na ř. 54: rozdělí text argumentů na 3 části podle třetiny délky a vrátí sled událostí z [`sse`](#symbol-b0baad73a682e771): `response.created`, `response.output_item.added` s voláním funkce `fc_1` (`call_1`) a jménem (výchozí `navrhni_polozky`), 3 delty argumentů bez události `.done` a nakonec [`completed`](#symbol-9ef5f17f4b5c3455). Modul sám případy nemá. Přes import ho podle výskytu jména v kódu používá modul 4 (případy 4.1–4.2, 4.5–4.8, 4.12–4.13, 4.19, 4.24 a 4.29) a modul 8 (případy 8.10 a 8.13).

<a id="symbol-c122769e15171a08"></a>
#### `streamTextu`

**ID:** `SYMBOL-c122769e15171a08` · **Umístění:** `85–99` · **Role:** pomocná definice

Doc komentář na ř. 85, deklarace na ř. 86: rozdělí text v polovině délky na 2 delty `response.output_text.delta` z [`sse`](#symbol-b0baad73a682e771) a přidá [`completed`](#symbol-9ef5f17f4b5c3455). Modul sám případy nemá. Přes import ho podle výskytu jména v kódu používá modul 4 (případy 4.3–4.4 a 4.29).

<a id="symbol-0e242c52bed188d3"></a>
#### `polozka`

**ID:** `SYMBOL-0e242c52bed188d3` · **Umístění:** `101–122` · **Role:** pomocná definice

Vrátí mapu položky katalogu ve tvaru argumentů funkce: název, porce (výchozí 1), jednotka (výchozí `ks`), gramy porce 43, sacharidy 24,5 g, 125 kcal, bílkoviny 4,0 g, tuky 1,3 g a vláknina 1,2 g; nutriční hodnoty jdou přepsat i na `null`. Modul sám případy nemá. Přes import ho podle výskytu jména v kódu používá modul 4 (případy 4.5 a 4.8, registrace [`main`](#symbol-5394b540754ead4a)) a modul 8 (případy 8.10 a 8.13).

<a id="symbol-bff856ae49ba7f49"></a>
#### `argumentyNavrhu`

**ID:** `SYMBOL-bff856ae49ba7f49` · **Umístění:** `124–125` · **Role:** pomocná definice

Vrátí JSON s klíči `polozky` a `poznamka` (volitelná, jinak `null`). Modul sám případy nemá. Přes import ho podle výskytu jména v kódu používá modul 4 (případy 4.1–4.2, 4.5, 4.8, 4.12–4.13, 4.19, 4.24 a 4.29) a modul 8 (případy 8.10 a 8.13).

<a id="symbol-d7734539f61e74d5"></a>
#### `rozsekat`

**ID:** `SYMBOL-d7734539f61e74d5` · **Umístění:** `127–134` · **Role:** pomocná definice

Doc komentář na ř. 127, deklarace na ř. 128: zakóduje text do UTF-8 a vrátí seznam kousků bajtů po `velikost` (výchozí 7); poslední kousek může být kratší. Modul sám případy nemá; v modulu ho podle výskytu jména ve zdroji používá helper [`OdpovedApi`](#symbol-a84d753b3f01688e). Jiný modul této stránky ho přímo nepoužívá.

<a id="symbol-a84d753b3f01688e"></a>
#### `OdpovedApi`

**ID:** `SYMBOL-a84d753b3f01688e` · **Umístění:** `136–160` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 136, deklarace na ř. 137: nastavená odpověď falešného API s neměnnými poli `status`, `telo`, `kousky`, `proud` a `requestId`; instance vznikají přes pojmenované konstruktory [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f), [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) a [`OdpovedApi.visici`](#symbol-1c1cf3a04b32c086). Modul sám případy nemá; v modulu ho podle výskytu jména ve zdroji používá helper [`FalesneResponses`](#symbol-e8bc5291eeca5c7b). Přes import ho podle výskytu jména v kódu používá modul 4 (případy 4.1–4.20, 4.24–4.25, 4.27 a 4.29) a modul 8 (případy 8.10 a 8.13–8.17).

<a id="symbol-5c04b2e69555f32f"></a>
#### `OdpovedApi.stream`

**ID:** `SYMBOL-5c04b2e69555f32f` · **Umístění:** `138–142` · **Role:** konstruktor třídy · **Vlastník:** [`OdpovedApi`](#symbol-a84d753b3f01688e)

Pojmenovaný konstruktor: stav 200, bez těla, `kousky` z [`rozsekat`](#symbol-d7734539f61e74d5) nad předaným textem SSE, bez proudu; `requestId` výchozí `req_ok1`.

<a id="symbol-faee3b6618dabdd0"></a>
#### `OdpovedApi.chyba`

**ID:** `SYMBOL-faee3b6618dabdd0` · **Umístění:** `144–147` · **Role:** konstruktor třídy · **Vlastník:** [`OdpovedApi`](#symbol-a84d753b3f01688e)

Pojmenovaný konstruktor: předaný stav a tělo jako JSON předaného objektu, bez kousků a proudu; `requestId` výchozí `req_err1`.

<a id="symbol-1c1cf3a04b32c086"></a>
#### `OdpovedApi.visici`

**ID:** `SYMBOL-1c1cf3a04b32c086` · **Umístění:** `149–153` · **Role:** konstruktor třídy · **Vlastník:** [`OdpovedApi`](#symbol-a84d753b3f01688e)

Doc komentář na ř. 149, deklarace na ř. 150: pojmenovaný konstruktor se stavem 200 a předaným proudem bajtů, bez těla a kousků; `requestId` výchozí `req_visi`. Doc komentář mluví o nekonečném streamu; jak dlouho proud trvá, určuje volající.

<a id="symbol-e8bc5291eeca5c7b"></a>
#### `FalesneResponses`

**ID:** `SYMBOL-e8bc5291eeca5c7b` · **Umístění:** `162–209` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 162, deklarace na ř. 163: falešné API s frontou odpovědí [`OdpovedApi`](#symbol-a84d753b3f01688e), zapsanými těly požadavků, hlavičkami `Authorization`, počítadlem dotazů na modely a mapou `modely` se skrytým modelem a modely `gpt-6.1-sol` a `gpt-6-mini` s viditelností `list`. Klienta vrací [`FalesneResponses.klient`](#symbol-bd2f0fc9dc80b1d7). Modul sám případy nemá. Přes import ho podle výskytu jména v kódu používá modul 4 (registrace [`main`](#symbol-5394b540754ead4a), [`main.@setUp:1`](#symbol-ce7dab6bab4fc611)) a modul 8 (registrace [`main.@group:4`](#symbol-23df2f6491befef0), [`main.@group:4.@setUp:1`](#symbol-263c849d6ea307a4)).

<a id="symbol-bd2f0fc9dc80b1d7"></a>
#### `FalesneResponses.klient`

**ID:** `SYMBOL-bd2f0fc9dc80b1d7` · **Umístění:** `177–208` · **Role:** člen třídy · **Vlastník:** [`FalesneResponses`](#symbol-e8bc5291eeca5c7b)

Metoda: vrátí `MockClient.streaming`, jehož obsluhu popisuje vnořená closure [`FalesneResponses.klient.@streaming:1`](#symbol-92c1dfe312f88598).

## Modul 6: `asistent_pozadavek_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/asistent/asistent_pozadavek_2026_10_12_test.dart`

Případy volají čisté funkce [`sestavitTeloPozadavku`](../mobile/asistent-format-limit.md#symbol-8452ae5e7c386ede), [`rozebratModely`](../mobile/asistent-format-limit.md#symbol-3b28c0cf667c37e6) a [`vybratModel`](../mobile/asistent-format-limit.md#symbol-845554cf5aa84004) a čtou konstanty `kInstrukceAsistenta`, `kPromptProAi` a `AsistentKonstanty.zakazanaPole`. Lokální funkce [`main.telo`](#symbol-ada9eddb2001a997) sestaví tělo pro model `gpt-6-mini` a text uživatele „přidej Snickers a rohlík“ a převede ho tam a zpět přes JSON. Nic se neodesílá. Hlavička souboru (ř. 1–4) odkazuje na návrh U5; věta „Dnes padá“ je historická poznámka.

### Dohledatelné test cases

<a id="symbol-4600de7f8d188c94"></a>
#### 6.1 Tělo má přesně klíče `model`, `store`, `stream`, `instructions`, `input` a `tools`

**ID:** `SYMBOL-4600de7f8d188c94` · **Volání `test`:** ř. 30 · **Callback:** `30–40` · **Původní název:** `telo_ma_presny_tvar_store_false_stream_true_2026_10_12`

**Příprava:** Tělo z [`main.telo`](#symbol-ada9eddb2001a997) s výchozími hodnotami (web search zapnutý, prázdná historie).

**Požadovaný assert contract:** Množina klíčů je přesně uvedená, `store` je `false`, `stream` `true`, `model` `gpt-6-mini` a `instructions` je `kInstrukceAsistenta`.

**Meze:** Obsah `input` a `tools` ověřují další případy. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-2485bb042e9ea5fc"></a>
#### 6.2 Tělo nemá zakázaná pole, roli `system`, `defer_loading` ani `tool_search`

**ID:** `SYMBOL-2485bb042e9ea5fc` · **Volání `test`:** ř. 42 · **Callback:** `42–56` · **Původní název:** `telo_bez_zakazanych_poli_a_bez_system_zpravy_2026_10_12`

**Příprava:** [`main.telo`](#symbol-ada9eddb2001a997) s historií: uživatel „Snickers“, asistent „Myslíte 50 g?“.

**Požadovaný assert contract:** Tělo nemá žádný klíč z `AsistentKonstanty.zakazanaPole`; text JSON těla neobsahuje `defer_loading`, `"system"` ani `tool_search`.

**Meze:** Obsah seznamu `zakazanaPole` se nečte; pro něj se kontrolují jen klíče nejvyšší úrovně těla. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-d9532ea8f5ebfe07"></a>
#### 6.3 `input` obsahuje jen text uživatele bez údajů aplikace

**ID:** `SYMBOL-d9532ea8f5ebfe07` · **Volání `test`:** ř. 58 · **Callback:** `58–68` · **Původní název:** `input_obsahuje_jen_text_uzivatele_2026_10_12`

**Příprava:** [`main.telo`](#symbol-ada9eddb2001a997) bez historie.

**Požadovaný assert contract:** `input` je přesně jedna zpráva role `user` s textem „přidej Snickers a rohlík“ a JSON `input` neobsahuje `mmol`, `glyk`, `IOB`, `inzul`, `email` ani `@`.

**Meze:** Komentář ř. 63 jmenuje glykémii, dávku, katalog a identitu; aserce hledá jen uvedené podřetězce, katalog nijak. Text uživatele je pevný; případ nezkouší, co se pošle, když údaje napíše sám uživatel. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-abde7a6f43694a96"></a>
#### 6.4 Historie jde jen jako text a nejvýš 6 tahů

**ID:** `SYMBOL-abde7a6f43694a96` · **Volání `test`:** ř. 70 · **Callback:** `70–84` · **Původní název:** `historie_jen_text_a_max_6_tahu_2026_10_12`

**Příprava:** Historie 8 tahů, střídavě uživatel (`u0`, `u2`, …) a asistent (`a1`, …).

**Požadovaný assert contract:** `input` má 7 položek (6 tahů a aktuální dotaz), první je uživatel `u2`, poslední aktuální dotaz a položky mají právě klíče `role` a `content`.

**Meze:** Ořez se zkouší jen pro 8 tahů. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-c5a200b3fd93a76c"></a>
#### 6.5 Nástroje: `web_search` a namespace `glucobite` s jedinou striktní funkcí `navrhni_polozky`

**ID:** `SYMBOL-c5a200b3fd93a76c` · **Volání `test`:** ř. 86 · **Callback:** `86–126` · **Původní název:** `nastroje_web_search_a_namespace_se_strict_funkci_2026_10_12`

**Příprava:** [`main.telo`](#symbol-ada9eddb2001a997) s web search.

**Požadovaný assert contract:** První nástroj je `{type: web_search}`, poslední namespace `glucobite` s 1 nástrojem: funkce `navrhni_polozky` se `strict` `true` a bez `defer_loading`. Parametry nepovolují další vlastnosti a vyžadují `polozky` a `poznamka`; položka nepovoluje další vlastnosti a vyžaduje v tomto pořadí `name`, `portion`, `unit`, `portion_grams`, `carbs_g`, `kcal`, `protein_g`, `fat_g`, `fiber_g`, které má i jako vlastnosti ve stejném pořadí; `unit` má výčet `g`, `ml`, `ks`, `porce` a `carbs_g` typ `number` nebo `null`.

**Meze:** Typy ostatních vlastností položky se nekontrolují. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-5f9fa5b3966bb941"></a>
#### 6.6 Bez web search zůstane jen namespace

**ID:** `SYMBOL-5f9fa5b3966bb941` · **Volání `test`:** ř. 128 · **Callback:** `128–132` · **Původní název:** `bez_web_search_kdyz_ucet_odmitl_2026_10_12`

**Příprava:** [`main.telo`](#symbol-ada9eddb2001a997) s `web: false`.

**Požadovaný assert contract:** Nástroje mají 1 položku typu `namespace`.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-d2ebe13b1e2ef783"></a>
#### 6.7 Instrukce převzaly pravidla 1–7 vydaného promptu, strop 50 položek a odhad `null`

**ID:** `SYMBOL-d2ebe13b1e2ef783` · **Volání `test`:** ř. 134 · **Callback:** `134–153` · **Původní název:** `instrukce_z_pravidel_promptu_odhad_null_50_polozek_2026_10_12`

**Příprava:** Konstanty `kInstrukceAsistenta` a `kPromptProAi`.

**Požadovaný assert contract:** Instrukce obsahují `navrhni_polozky`, `(odhad)` s mezerou před závorkou, `napiš null — NIKDY 0`, „Nejvýš 50 položek“ a „Řeš jen jídlo“, neobsahují „Nejvýš 500 položek“ ani „VÝSTUP: odpověz JEN“ a obsahují celý úsek `kPromptProAi` od „PRAVIDLA:“ po začátek „8. Nejvýš“. `kPromptProAi` sám obsahuje „Nejvýš 500 položek“ a „VÝSTUP: odpověz JEN jedním blokem kódu“.

**Meze:** Komentář ř. 142 tvrdí, že úsek tvoří řádky pravidel 1–7; případ to dokládá jen hranicemi úseku. Komentář ř. 148 o ruční cestě beze změny dokládají jen uvedené podřetězce. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-9642cd3aa824bf88"></a>
#### 6.8 Seznam modelů: jen `visibility` `list`, v pořadí serveru

**ID:** `SYMBOL-9642cd3aa824bf88` · **Volání `test`:** ř. 155 · **Callback:** `155–168` · **Původní název:** `modely_jen_visibility_list_v_poradi_serveru_2026_10_12`

**Příprava:** Odpověď serveru s modely `b-model` (`list`, název „B“), `skryty` (`hide`), `a-model` (`list`) a záznamem bez `slug`.

**Požadovaný assert contract:** [`rozebratModely`](../mobile/asistent-format-limit.md#symbol-3b28c0cf667c37e6) vrátí slugy `b-model` a `a-model` (projekce `map`) a první má název „B“; mapa bez `models` i `null` dají prázdný seznam.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-0c67a10d399351a4"></a>
#### 6.9 Výběr modelu: uložený, jinak preferovaný mini, jinak první

**ID:** `SYMBOL-0c67a10d399351a4` · **Volání `test`:** ř. 170 · **Callback:** `170–177` · **Původní název:** `vyber_modelu_ulozeny_preferovany_mini_prvni_2026_10_12`

**Příprava:** Lokální funkce [`main.@test:9.l`](#symbol-0b9e6d65b0bce6c7) sestaví seznam `AiModel` ze slugů.

**Požadovaný assert contract:** [`vybratModel`](../mobile/asistent-format-limit.md#symbol-845554cf5aa84004) vrátí uložený `y`; pro zmizelý uložený `gpt-5-mini`; bez uloženého ze `big`, `codex-mini`, `nano`, `g-mini` model `g-mini`; ze `prvni`, `druhy` model `prvni`; z prázdného seznamu `null`.

**Meze:** Pořadí mezi modely s `mini` (zde `codex-mini` a `g-mini`) ukazuje jen tento příklad; obecné pravidlo z případu neplyne. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

### Vlastní pomocné definice a registrace

<a id="symbol-6abdea0d11f80e52"></a>
#### `main`

**ID:** `SYMBOL-6abdea0d11f80e52` · **Umístění:** `14–178` · **Role:** registrační kořen

Registrační kořen bez přípravy. Lokální `void main()` registruje 9 případů na nejvyšší úrovni a definuje lokální funkci [`main.telo`](#symbol-ada9eddb2001a997); volajícím je testovací framework.

<a id="symbol-ada9eddb2001a997"></a>
#### `main.telo`

**ID:** `SYMBOL-ada9eddb2001a997` · **Umístění:** `15–28` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-6abdea0d11f80e52)

Lokální funkce registrace: zavolá [`sestavitTeloPozadavku`](../mobile/asistent-format-limit.md#symbol-8452ae5e7c386ede) s modelem `gpt-6-mini`, textem „přidej Snickers a rohlík“, předanou historií (výchozí prázdná) a přepínačem web search (výchozí `true`); výsledek převede přes JSON tam a zpět na mapu. Podle výskytu jména ve zdroji ho používá 6 z 9 případů modulu (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6).

<a id="symbol-0b9e6d65b0bce6c7"></a>
#### `main.@test:9.l`

**ID:** `SYMBOL-0b9e6d65b0bce6c7` · **Umístění:** `171` · **Role:** lokální funkce případu · **Vlastník:** [`main.@test:9`](#symbol-0c67a10d399351a4)

Lokální funkce případu 6.9: vytvoří seznam `AiModel` se zadanými slugy. Volá se na ř. 172–175.

## Modul 7: `asistent_sse_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/asistent/asistent_sse_2026_10_12_test.dart`

Případy volají parser [`parsovatSse`](../mobile/asistent-format-limit.md#symbol-856eab93c59aec6b) přes [`_parsovat`](#symbol-7546093c33449c07) a `toString` třídy [`SseUdalost`](../mobile/asistent-format-limit.md#symbol-20498df766bdc9f2). Hlavička souboru (ř. 1–5) jmenuje hlídané vlastnosti parseru; věta „Dnes padá“ je historická poznámka.

### Dohledatelné test cases

<a id="symbol-358b1244e59677b8"></a>
#### 7.1 Událost rozsekaná po jednom bajtu se složí včetně vícebajtových znaků

**ID:** `SYMBOL-358b1244e59677b8` · **Volání `test`:** ř. 17 · **Callback:** `17–31` · **Původní název:** `rozpuleny_radek_i_znak_utf8_mezi_bloky_2026_10_12`

**Příprava:** Text jedné události `response.output_text.delta` s českými znaky a emoji, zakódovaný do UTF-8 a předaný do [`_parsovat`](#symbol-7546093c33449c07) po jednotlivých bajtech.

**Požadovaný assert contract:** Vznikne 1 událost s typem `response.output_text.delta` a `delta` v datech je původní text „Rohlík žitný 🥖“.

**Meze:** Komentář ř. 21 uvádí, že dělení po bajtu rozpůlí každý řádek i vícebajtový znak. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-cd1f1a80e3474574"></a>
#### 7.2 Víc řádků `data:`, `[DONE]`, komentář a CRLF

**ID:** `SYMBOL-cd1f1a80e3474574` · **Volání `test`:** ř. 33 · **Callback:** `33–50` · **Původní název:** `vice_data_radku_done_komentar_crlf_2026_10_12`

**Příprava:** Jeden blok textu do [`_parsovat`](#symbol-7546093c33449c07): komentář `: keep-alive`, událost s rozděleným `data:` a konci řádků CRLF, událost `data: [DONE]` a událost `x` s `id: 5` a `data:` bez mezery.

**Požadovaný assert contract:** Vzniknou 2 události: první bez typu s daty, která po spojení řádků dekódují na `{"a":1}`, druhá s typem `x` a daty `{"b":2}`; `[DONE]` událost nedá.

**Meze:** Pole `id` se nekontroluje. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-0a79c9b5a7f5b211"></a>
#### 7.3 Nedokončená událost na konci streamu se zahodí

**ID:** `SYMBOL-0a79c9b5a7f5b211` · **Volání `test`:** ř. 52 · **Callback:** `52–58` · **Původní název:** `nedokoncena_udalost_na_konci_se_zahodi_2026_10_12`

**Příprava:** Úplná událost s daty `{"a":1}` a za ní událost bez prázdného řádku na konci, předané do [`_parsovat`](#symbol-7546093c33449c07).

**Požadovaný assert contract:** Vznikne 1 událost s daty `{"a":1}`.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-de066915cc7e2c19"></a>
#### 7.4 `toString` události neobsahuje data

**ID:** `SYMBOL-de066915cc7e2c19` · **Volání `test`:** ř. 60 · **Callback:** `60–63` · **Původní název:** `to_string_bez_obsahu_2026_10_12`

**Příprava:** Konstantní [`SseUdalost`](../mobile/asistent-format-limit.md#symbol-20498df766bdc9f2) s typem `e` a daty `TAJNY TEXT`.

**Požadovaný assert contract:** `toString` neobsahuje `TAJNY`.

**Meze:** Ověřuje se jen nepřítomnost slova z dat. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

### Vlastní pomocné definice a registrace

<a id="symbol-7546093c33449c07"></a>
#### `_parsovat`

**ID:** `SYMBOL-7546093c33449c07` · **Umístění:** `13–14` · **Role:** pomocná definice

Předá seznam kousků bajtů jako stream do [`parsovatSse`](../mobile/asistent-format-limit.md#symbol-856eab93c59aec6b) a vrátí seznam událostí. Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 7.1, 7.2, 7.3).

<a id="symbol-318be255f4de88f3"></a>
#### `main`

**ID:** `SYMBOL-318be255f4de88f3` · **Umístění:** `16–64` · **Role:** registrační kořen

Registrační kořen bez přípravy. Lokální `void main()` registruje 4 případy na nejvyšší úrovni; volajícím je testovací framework.

## Modul 8: `u6_asistent_fotka_2026_10_13_test.dart`

**Zdroj:** `mobile/test/core/ai/asistent/u6_asistent_fotka_2026_10_13_test.dart`

Skupiny 1 až 3 volají čisté funkce pro fotku v asistentovi: [`sestavitTeloPozadavku`](../mobile/asistent-format-limit.md#symbol-8452ae5e7c386ede) s parametrem `fotka`, [`AsistentFotka`](../mobile/asistent-format-limit.md#symbol-7cc2650d40e5eac0), [`vychoziTextFotky`](../mobile/asistent-format-limit.md#symbol-a0863dd9fccc955c), [`textKFotce`](../mobile/asistent-format-limit.md#symbol-da2a294a3777d577), [`textTahuSFotkou`](../mobile/asistent-format-limit.md#symbol-e984b1820d1d3ff3), [`zkontrolovatFotku`](../mobile/asistent-format-limit.md#symbol-2457c3ca578fec7f) a konstantu instrukcí. Skupina 4 volá [`AsistentKatalogu.zeptatSeSFotkou`](../mobile/asistent-sluzba.md#symbol-00c0a16725790014) a [`AsistentKatalogu.zeptatSe`](../mobile/asistent-sluzba.md#symbol-179be709926b74cd) nad falešným API [`FalesneResponses`](#symbol-e8bc5291eeca5c7b) a falešným poskytovatelem [`FalesnaOpenAi`](siwc-testovaci-pomocnik.md#symbol-feaece275c3ab638) se stejnou přípravou přihlášení jako modul 4, jen bez zápisu čekání. Seznam `_zakazana` (ř. 48) nemá vlastní identitu. Hlavička souboru (ř. 1–15) popisuje modelovou situaci s fotkou nutriční tabulky; věta „DNES … PADÁ“ je historická poznámka.

### Dohledatelné test cases

<a id="symbol-b13fd228b9aa25d2"></a>
#### 8.1 Poslední tah s fotkou je text a obrázek jako data URL, historie zůstane textem

**ID:** `SYMBOL-b13fd228b9aa25d2` · **Volání `test`:** ř. 56 · **Callback:** `56–89` · **Skupina:** [`main.@group:1`](#symbol-5b2406b895d016a1) · **Původní název:** `posledni_tah_je_text_a_obrazek_data_url_2026_10_13`

**Příprava:** Fotka z [`_jpeg`](#symbol-8094d218cd9ecd7a) s výchozí délkou a záměrem `etiketa`, historie s textovým tahem uživatele „rohlík“ a asistenta, text „jogurt“.

**Požadovaný assert contract:** `input` má 3 položky; první je textová zpráva „rohlík“ a druhá má textový obsah. Poslední zpráva role `user` má 2 části: `input_text` „jogurt“ a `input_image` s adresou `data:image/jpeg;base64,`, jejíž dekódovaný obsah je fotka. Tělo nemá žádný klíč z `AsistentKonstanty.zakazanaPole`.

**Meze:** Komentář ř. 70 uvádí, že historie jde jen jako text; aserce to dokládá u prvních 2 položek. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-4fff5927d74cc444"></a>
#### 8.2 Bez fotky zůstane poslední tah textem

**ID:** `SYMBOL-4fff5927d74cc444` · **Volání `test`:** ř. 91 · **Callback:** `91–101` · **Skupina:** [`main.@group:1`](#symbol-5b2406b895d016a1) · **Původní název:** `bez_fotky_tah_zustava_textem_2026_10_13`

**Příprava:** Model `m`, text „rohlík“, bez historie a bez web search.

**Požadovaný assert contract:** Poslední položka `input` je zpráva `user` s textem „rohlík“.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-77295d5be454e9b5"></a>
#### 8.3 Obrázek je v celém těle jen jednou a historie nese zástupce „(fotka jídla)“

**ID:** `SYMBOL-77295d5be454e9b5` · **Volání `test`:** ř. 103 · **Callback:** `103–117` · **Skupina:** [`main.@group:1`](#symbol-5b2406b895d016a1) · **Původní název:** `obrazek_jen_jednou_v_celem_tele_2026_10_13`

**Příprava:** Historie s tahem z [`textTahuSFotkou`](../mobile/asistent-format-limit.md#symbol-e984b1820d1d3ff3) pro prázdný text a záměr `talir`, nová fotka z [`_jpeg`](#symbol-8094d218cd9ecd7a) se záměrem `talir`.

**Požadovaný assert contract:** JSON těla obsahuje `input_image` právě jednou a obsahuje „(fotka jídla)“.

**Meze:** Že obrázek nese právě poslední tah, ověřuje případ 8.1. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-bb8eb61a2fa2add0"></a>
#### 8.4 Výchozí dotaz a uvození textu podle záměru fotky

**ID:** `SYMBOL-bb8eb61a2fa2add0` · **Volání `test`:** ř. 122 · **Callback:** `122–133` · **Skupina:** [`main.@group:2`](#symbol-c263a6117ed565d1) · **Původní název:** `vychozi_dotaz_podle_zameru_2026_10_13`

**Příprava:** Záměry `etiketa` a `talir`.

**Požadovaný assert contract:** [`vychoziTextFotky`](../mobile/asistent-format-limit.md#symbol-a0863dd9fccc955c) pro `etiketa` obsahuje „nutriční tabulka“, pro `talir` „jídlo na talíři“ a „zeptej se“. [`textKFotce`](../mobile/asistent-format-limit.md#symbol-da2a294a3777d577) s textem z mezer vrátí výchozí dotaz; s textem „jogurt Pilos“ a `etiketa` obsahuje „nutriční tabulky“ a končí textem, s „pizza“ a `talir` obsahuje „jídla na talíři“ a končí textem.

**Meze:** Ověřují se podřetězce, ne celé věty. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-64a77e4f725500f4"></a>
#### 8.5 Zástupce fotky v historii

**ID:** `SYMBOL-64a77e4f725500f4` · **Volání `test`:** ř. 135 · **Callback:** `135–138` · **Skupina:** [`main.@group:2`](#symbol-c263a6117ed565d1) · **Původní název:** `zastupce_fotky_v_historii_2026_10_13`

**Příprava:** Prázdný text a text s mezerami kolem.

**Požadovaný assert contract:** [`textTahuSFotkou`](../mobile/asistent-format-limit.md#symbol-e984b1820d1d3ff3) pro prázdný text a `etiketa` vrátí „(fotka obalu)“, pro „ kuře “ a `talir` vrátí „(fotka jídla) kuře“.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-7516fb5fffccb954"></a>
#### 8.6 Kontrola fotky: velikost do `maxBajtuFotky`, JPEG a PNG projdou, neznámé a prázdné ne

**ID:** `SYMBOL-7516fb5fffccb954` · **Volání `test`:** ř. 140 · **Callback:** `140–156` · **Skupina:** [`main.@group:2`](#symbol-c263a6117ed565d1) · **Původní název:** `kontrola_jpeg_a_velikosti_2026_10_13`

**Příprava:** Fotky z [`_jpeg`](#symbol-8094d218cd9ecd7a) s výchozí délkou, s délkou `maxBajtuFotky` a o 1 bajt delší; začátek PNG, 5 neznámých bajtů a prázdný seznam.

**Požadovaný assert contract:** `AsistentKonstanty.maxBajtuFotky` je 1500000. [`zkontrolovatFotku`](../mobile/asistent-format-limit.md#symbol-2457c3ca578fec7f) vrátí `null` pro výchozí JPEG, JPEG délky limitu a začátek PNG, `fotkaVelka` pro JPEG o 1 bajt delší a `fotkaFormat` pro neznámé bajty i prázdný seznam.

**Meze:** Komentář ř. 141 tvrdí, že hodnota odpovídá „1,5 MB“ v ARB; lokalizace se nečetla. Komentář ř. 151–152 popisuje změnu U6-8 (PNG dřív `fotkaFormat`). Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-1467339f3a0ac13d"></a>
#### 8.7 `toString` fotky má jen záměr a velikost

**ID:** `SYMBOL-1467339f3a0ac13d` · **Volání `test`:** ř. 158 · **Callback:** `158–162` · **Skupina:** [`main.@group:2`](#symbol-c263a6117ed565d1) · **Původní název:** `tostring_fotky_bez_obsahu_2026_10_13`

**Příprava:** Fotka z [`_jpeg`](#symbol-8094d218cd9ecd7a) se záměrem `etiketa`.

**Požadovaný assert contract:** `toString` je přesně `AsistentFotka(etiketa, 64 B)` a neobsahuje `base64`.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-96206eaeb9c9561e"></a>
#### 8.8 Instrukce mají pravidla pro fotky

**ID:** `SYMBOL-96206eaeb9c9561e` · **Volání `test`:** ř. 167 · **Callback:** `167–177` · **Skupina:** [`main.@group:3`](#symbol-da0555300a13e000) · **Původní název:** `instrukce_maji_pravidla_fotek_2026_10_13`

**Příprava:** Konstanta `kInstrukceAsistenta`.

**Požadovaný assert contract:** Obsahuje „FOTKY“, „nutriční tabulky z obalu“, „na porci“, „100 g“, „NIKDY neodhaduj“, „zeptej se“, `" (odhad)"` a „nikdy nepopisuj lidi“.

**Meze:** Jde o podřetězce; pořadí a úplnost pravidel se nekontroluje. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-6b92939313853929"></a>
#### 8.9 Instrukce, tělo s fotkou a texty k fotce nemají zdravotní slova

**ID:** `SYMBOL-6b92939313853929` · **Volání `test`:** ř. 179 · **Callback:** `179–204` · **Skupina:** [`main.@group:3`](#symbol-da0555300a13e000) · **Původní název:** `instrukce_i_telo_s_fotkou_bez_zdravotnich_slov_2026_10_13`

**Příprava:** Tělo s výchozím textem pro `talir` a fotkou z [`_jpeg`](#symbol-8094d218cd9ecd7a); seznam `_zakazana`.

**Požadovaný assert contract:** Instrukce ani JSON těla po převodu na malá písmena neobsahují `diabet`, `inzul`, `insul`, `glyk`, `dávk` ani `davk`; pro záměry z `ZamerFotky.values` to platí i pro spojený výchozí dotaz, uvození a zástupce v historii.

**Meze:** Seznam zakázaných kmenů je v testu pevný; jiná zdravotní slova se nehledají. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-8d937e648f04d9cd"></a>
#### 8.10 Prázdný text s fotkou projde s výchozím dotazem

**ID:** `SYMBOL-8d937e648f04d9cd` · **Volání `test`:** ř. 238 · **Callback:** `239–260` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `prazdny_text_s_fotkou_projde_s_vychozim_dotazem_2026_10_13`

**Příprava:** Stream z [`OdpovedApi.stream`](#symbol-5c04b2e69555f32f) a [`streamFunkce`](#symbol-9e6c728f42b8fbfe) nad [`argumentyNavrhu`](#symbol-bff856ae49ba7f49) s položkou „Jogurt bílý“ z [`polozka`](#symbol-0e242c52bed188d3); [`AsistentKatalogu.zeptatSeSFotkou`](../mobile/asistent-sluzba.md#symbol-00c0a16725790014) přes [`main.@group:4.asistent`](#symbol-d486bf6dcadfc03a) s prázdným textem a fotkou z [`_jpeg`](#symbol-8094d218cd9ecd7a) (`etiketa`).

**Požadovaný assert contract:** Odpověď má návrh; poslední tah jediného těla má text výchozího dotazu pro `etiketa` a obrázek `data:image/jpeg;base64,`; limit započítal 1 dotaz.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-623e0c2194b540e6"></a>
#### 8.11 Bez fotky je prázdný text dál chyba

**ID:** `SYMBOL-623e0c2194b540e6` · **Volání `test`:** ř. 262 · **Callback:** `262–267` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `bez_fotky_prazdny_text_porad_chyba_2026_10_13`

**Příprava:** `zeptatSe` přes [`main.@group:4.asistent`](#symbol-d486bf6dcadfc03a) s textem z mezer.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `prazdnyDotaz` ([`_chyba`](#symbol-98e959be848748bc)).

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-349e000a7bae40ff"></a>
#### 8.12 Příliš velká fotka se neodešle ani nezapočítá

**ID:** `SYMBOL-349e000a7bae40ff` · **Volání `test`:** ř. 269 · **Callback:** `269–282` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `velka_fotka_se_neodesle_ani_nezapocita_2026_10_13`

**Příprava:** Fotka z [`_jpeg`](#symbol-8094d218cd9ecd7a) o 1 bajt delší než `maxBajtuFotky`.

**Požadovaný assert contract:** Dotaz skončí chybou s důvodem `fotkaVelka` ([`_chyba`](#symbol-98e959be848748bc)), API nemá tělo a limit dotaz.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-59bb6c078b3d428d"></a>
#### 8.13 PNG se odešle jako `image/png`, neznámý formát se neodešle ani nezapočítá

**ID:** `SYMBOL-59bb6c078b3d428d` · **Volání `test`:** ř. 286 · **Callback:** `286–318` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `png_se_odesle_neznamy_format_ne_2026_10_13`

**Příprava:** Stream s položkou „Pizza (odhad)“ z [`polozka`](#symbol-0e242c52bed188d3) přes [`streamFunkce`](#symbol-9e6c728f42b8fbfe); fotka začínající bajty PNG, pak fotka z 6 neznámých bajtů.

**Požadovaný assert contract:** Obrázek prvního těla má adresu `data:image/png;base64,` a limit 1 dotaz; druhý dotaz skončí `fotkaFormat`, API má stále 1 tělo a limit 1 dotaz.

**Meze:** Komentář ř. 284–285 popisuje změnu U6-8 (dřív se PNG neodeslal). Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-e3f2fde85ad1fd1a"></a>
#### 8.14 400 kvůli obrázku je `fotkaNepodporovana` bez opakování a web search zůstane povolený

**ID:** `SYMBOL-e3f2fde85ad1fd1a` · **Volání `test`:** ř. 320 · **Callback:** `321–340` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `400_obrazek_je_fotka_nepodporovana_bez_opakovani_2026_10_13`

**Příprava:** [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 400 s kódem `invalid_image_format` a `param` k obrázku; fotka z [`_jpeg`](#symbol-8094d218cd9ecd7a).

**Požadovaný assert contract:** Chyba `fotkaNepodporovana`, API 1 tělo a `web_search` v profilu ([`profilVTrezoru`](#symbol-9a1cb004e1cb2c8b)) není `ne`.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-7ccfe48ffbc94e78"></a>
#### 8.15 Opakovaná 400 kvůli nepodporované schopnosti u fotky je `fotkaNepodporovana`

**ID:** `SYMBOL-7ccfe48ffbc94e78` · **Volání `test`:** ř. 342 · **Callback:** `343–362` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `400_capability_s_fotkou_po_opakovani_bez_webu_2026_10_13`

**Příprava:** 2× [`OdpovedApi.chyba`](#symbol-faee3b6618dabdd0) 400 `subscription_sharing_unsupported_capability` s `param` `input`; fotka z [`_jpeg`](#symbol-8094d218cd9ecd7a) se záměrem `talir`.

**Požadovaný assert contract:** Chyba `fotkaNepodporovana` a API 2 těla.

**Meze:** Název uvádí opakování bez webu; zda druhé tělo web search nemá, aserce nekontroluje. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-3adc138abcfc97c6"></a>
#### 8.16 Odmítnutí modelu ve streamu se ukáže jako text

**ID:** `SYMBOL-3adc138abcfc97c6` · **Volání `test`:** ř. 364 · **Callback:** `364–382` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `odmitnuti_modelu_se_ukaze_jako_text_2026_10_13`

**Příprava:** Stream z [`sse`](#symbol-b0baad73a682e771) s deltou `response.refusal.delta` „Na fotce nevidím žádné jídlo.“ a [`completed`](#symbol-9ef5f17f4b5c3455).

**Požadovaný assert contract:** Návrh je `null` a text odpovědi je odmítnutí.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-a1534334c664595c"></a>
#### 8.17 Odmítnutí jen v `response.completed` se ukáže jako text

**ID:** `SYMBOL-a1534334c664595c` · **Volání `test`:** ř. 384 · **Callback:** `384–404` · **Skupina:** [`main.@group:4`](#symbol-23df2f6491befef0) · **Původní název:** `odmitnuti_jen_v_completed_se_ukaze_jako_text_2026_10_13`

**Příprava:** [`completed`](#symbol-9ef5f17f4b5c3455) s výstupem zprávy s částí `refusal` „Tohle nedokážu přečíst.“

**Požadovaný assert contract:** Text odpovědi je „Tohle nedokážu přečíst.“

**Meze:** Bez dalších asercí. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

### Vlastní pomocné definice a registrace

<a id="symbol-8094d218cd9ecd7a"></a>
#### `_jpeg`

**ID:** `SYMBOL-8094d218cd9ecd7a` · **Umístění:** `35–46` · **Role:** pomocná definice

Doc komentář na ř. 35, deklarace na ř. 36: vrátí bajty zadané délky (výchozí 64) se začátkem `FF D8 FF E0` a dále hodnotami `i % 251`. Podle výskytu jména ve zdroji ho používá 11 z 17 případů modulu (č. 8.1, 8.3, 8.6, 8.7, 8.9, 8.10, 8.12, 8.14, 8.15, 8.16, 8.17).

<a id="symbol-98e959be848748bc"></a>
#### `_chyba`

**ID:** `SYMBOL-98e959be848748bc` · **Umístění:** `50–51` · **Role:** pomocná definice

Vrátí matcher `throwsA` pro [`AsistentChyba`](../mobile/asistent-format-limit.md#symbol-5c70c8ab813fb658) s daným důvodem (vlastnost `duvod` přes `having`). Podle výskytu jména ve zdroji ho používá 5 z 17 případů modulu (č. 8.11, 8.12, 8.13, 8.14, 8.15).

<a id="symbol-dcb94da8aa933960"></a>
#### `main`

**ID:** `SYMBOL-dcb94da8aa933960` · **Umístění:** `53–406` · **Role:** registrační kořen

Registrační kořen bez přípravy. Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-5b2406b895d016a1"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5b2406b895d016a1` · **Volání:** ř. 55 · **Umístění:** `55–118` · **Role:** registrační kořen

Skupina `U6-5 tělo požadavku s fotkou` registruje 3 případy (č. 8.1, 8.2, 8.3).

<a id="symbol-c263a6117ed565d1"></a>
#### `main.@group:2`

**ID:** `SYMBOL-c263a6117ed565d1` · **Volání:** ř. 121 · **Umístění:** `121–163` · **Role:** registrační kořen

Skupina `U6-5 výchozí dotazy, zástupci, kontrola` registruje 4 případy (č. 8.4, 8.5, 8.6, 8.7).

<a id="symbol-da0555300a13e000"></a>
#### `main.@group:3`

**ID:** `SYMBOL-da0555300a13e000` · **Volání:** ř. 166 · **Umístění:** `166–205` · **Role:** registrační kořen

Skupina `U6-5 instrukce pro fotky` registruje 2 případy (č. 8.8, 8.9).

<a id="symbol-23df2f6491befef0"></a>
#### `main.@group:4`

**ID:** `SYMBOL-23df2f6491befef0` · **Volání:** ř. 208 · **Umístění:** `208–405` · **Role:** registrační kořen

Deklaruje pozdě inicializovaný RSA klíč, trezor, `SiwcSluzba`, atrapu API a úložiště limitu a pevný čas `ted` 13. 10. 2026 10:00 UTC. Skupina `U6-5 služba zeptatSeSFotkou` registruje `setUpAll`, `setUp` a 8 případů (č. 8.10, 8.11, 8.12, 8.13, 8.14, 8.15, 8.16, 8.17) a definuje lokální funkci [`main.@group:4.asistent`](#symbol-d486bf6dcadfc03a).

<a id="symbol-d8ae813e5d3f0e73"></a>
#### `main.@group:4.@setUpAll:1`

**ID:** `SYMBOL-d8ae813e5d3f0e73` · **Volání:** ř. 216 · **Umístění:** `216` · **Role:** registrační kořen

Jednou pro skupinu vytvoří testovací RSA klíč přes [`RsaKlic.novy`](siwc-testovaci-pomocnik.md#symbol-921156d7ef9b3f5d).

<a id="symbol-263c849d6ea307a4"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-263c849d6ea307a4` · **Volání:** ř. 218 · **Umístění:** `218–228` · **Role:** registrační kořen

Před každým případem skupiny založí trezor v paměti, [`SiwcSluzba`](../mobile/chatgpt-prihlaseni.md#symbol-c4d363f18047604e) nad klientem nového [`FalesnaOpenAi`](siwc-testovaci-pomocnik.md#symbol-feaece275c3ab638) s úložištěm [`SiwcUloziste`](../mobile/chatgpt-profil-a-stavy.md#symbol-fb5de48f7278b2f3) a okamžitým čekáním, atrapu [`FalesneResponses`](#symbol-e8bc5291eeca5c7b) a úložiště limitu a uloží přihlášený profil přes [`ulozPrihlasenyProfil`](#symbol-6f9e0c55246ba34f).

<a id="symbol-d486bf6dcadfc03a"></a>
#### `main.@group:4.asistent`

**ID:** `SYMBOL-d486bf6dcadfc03a` · **Umístění:** `230–236` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-23df2f6491befef0)

Lokální funkce registrace: sestaví [`AsistentKatalogu`](../mobile/asistent-sluzba.md#symbol-b56513bb68cbf9f4) se službou SIWC, klientem atrapy ([`FalesneResponses.klient`](#symbol-bd2f0fc9dc80b1d7)), limitem [`AsistentLimit`](../mobile/asistent-format-limit.md#symbol-5b7b368b84165a4b) nad úložištěm s hodinami `ted`, okamžitým čekáním a hodinami `ted`. Podle výskytu jména ve zdroji ho používá 8 z 17 případů modulu (č. 8.10, 8.11, 8.12, 8.13, 8.14, 8.15, 8.16, 8.17).

## Modul 9: `u6_asistent_fotka_formaty_2026_10_13_test.dart`

**Zdroj:** `mobile/test/core/ai/asistent/u6_asistent_fotka_formaty_2026_10_13_test.dart`

Případy volají [`rozpoznatFormat`](../mobile/asistent-format-limit.md#symbol-3215263c91ff28a3), [`mimeFotky`](../mobile/asistent-format-limit.md#symbol-6e9f8484956eafe6), [`pripravitFotku`](../mobile/asistent-format-limit.md#symbol-8f5cf10cae833bb7), [`prevestFotkuNaPng`](../mobile/asistent-format-limit.md#symbol-f1695ab2ef3e5d5e), [`zkontrolovatFotku`](../mobile/asistent-format-limit.md#symbol-2457c3ca578fec7f) a vlastnost [`AsistentFotka.dataUrl`](../mobile/asistent-format-limit.md#symbol-51745bdcc11afa90) nad syntetickými hlavičkami formátů z helperů modulu. Skupina 2 nahrazuje převod podvrhem [`_Prevod`](#symbol-84e21012fcc909b1); skupina 3 volá skutečný dekodér `dart:ui` uvnitř `tester.runAsync`. Hlavička souboru (ř. 1–15) popisuje modelovou situaci s fotkou HEIC; věta „DNES … PADÁ“ je historická poznámka.

### Dohledatelné test cases

<a id="symbol-c51a3dc717b9db94"></a>
#### 9.1 Rozpoznání formátu podle magických bajtů

**ID:** `SYMBOL-c51a3dc717b9db94` · **Volání `test`:** ř. 97 · **Callback:** `97–111` · **Skupina:** [`main.@group:1`](#symbol-4fd7eb88649aa979) · **Původní název:** `magicke_bajty_jpeg_png_webp_gif_heic_bmp_2026_10_13`

**Příprava:** Hlavičky z [`_jpeg`](#symbol-cee7fe5ad80baecb), [`_png`](#symbol-0efe82302abcb43e), [`_webp`](#symbol-68b72e3ef6dc5796), [`_gif`](#symbol-8874eda9a07a357e), [`_bajty`](#symbol-b98bf563c4459472) s `GIF87a`, [`_ftyp`](#symbol-48c729bac725771d) se značkami `heic`, `heix`, `mif1`, `msf1`, `avif` a `isom`, [`_bmpHlavicka`](#symbol-d8ca8f05a7713c90), krátké a prázdné seznamy a samotné `RIFF` z [`_a`](#symbol-58cb1c887bca6ea1).

**Požadovaný assert contract:** [`rozpoznatFormat`](../mobile/asistent-format-limit.md#symbol-3215263c91ff28a3) vrátí `jpeg`, `png`, `webp`, `gif` (i pro `GIF87a`), `heif` pro značky `heic`, `heix`, `mif1`, `msf1` a `avif`, `bmp` a `nezname` pro `isom`, 3 bajty, prázdný seznam a samotné `RIFF`.

**Meze:** Komentáře ř. 107 a ř. 110 označují `isom` jako MP4 a `RIFF` jako krátký vstup. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-e97b5cf164b69c3c"></a>
#### 9.2 MIME jen pro formáty, které OpenAI bere

**ID:** `SYMBOL-e97b5cf164b69c3c` · **Volání `test`:** ř. 113 · **Callback:** `113–124` · **Skupina:** [`main.@group:1`](#symbol-4fd7eb88649aa979) · **Původní název:** `mime_jen_pro_formaty_ktere_openai_bere_2026_10_13`

**Příprava:** Hlavičky z [`_jpeg`](#symbol-cee7fe5ad80baecb), [`_png`](#symbol-0efe82302abcb43e), [`_webp`](#symbol-68b72e3ef6dc5796), [`_gif`](#symbol-8874eda9a07a357e), [`_gifAnimovany`](#symbol-5ba7aa45f54fd51f), [`_webpAnimovany`](#symbol-4fbd47d479bc2b0b), [`_ftyp`](#symbol-48c729bac725771d) (`heic`), [`_bmpHlavicka`](#symbol-d8ca8f05a7713c90) a neznámé bajty.

**Požadovaný assert contract:** [`mimeFotky`](../mobile/asistent-format-limit.md#symbol-6e9f8484956eafe6) vrátí `image/jpeg`, `image/png`, `image/webp`, `image/gif` a pro animovaný GIF, animovaný WebP, HEIC, BMP a neznámé bajty `null`.

**Meze:** Komentář ř. 118 tvrdí, že OpenAI bere jen neanimované obrázky; je to tvrzení autora testu. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-62efd13d80cee0a3"></a>
#### 9.3 Data URL má MIME podle obsahu

**ID:** `SYMBOL-62efd13d80cee0a3` · **Volání `test`:** ř. 126 · **Callback:** `126–133` · **Skupina:** [`main.@group:1`](#symbol-4fd7eb88649aa979) · **Původní název:** `data_url_ma_spravny_mime_2026_10_13`

**Příprava:** Lokální funkce [`main.@group:1.@test:3.url`](#symbol-e868ce4cba0ec1c5) vrátí `dataUrl` fotky se záměrem `talir`; hlavičky z [`_jpeg`](#symbol-cee7fe5ad80baecb), [`_png`](#symbol-0efe82302abcb43e), [`_webp`](#symbol-68b72e3ef6dc5796) a [`_gif`](#symbol-8874eda9a07a357e).

**Požadovaný assert contract:** Adresa začíná `data:image/jpeg;base64,`, `data:image/png;base64,`, `data:image/webp;base64,` a `data:image/gif;base64,` podle formátu.

**Meze:** Celý obsah adresy se nekontroluje. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-92feeeddba56e5e9"></a>
#### 9.4 Kontrola před odesláním: HEIC a BMP neprojdou, velký PNG je `fotkaVelka`

**ID:** `SYMBOL-92feeeddba56e5e9` · **Volání `test`:** ř. 135 · **Callback:** `135–145` · **Skupina:** [`main.@group:1`](#symbol-4fd7eb88649aa979) · **Původní název:** `kontrola_pred_odeslanim_heic_bmp_neprojde_2026_10_13`

**Příprava:** Hlavičky z [`_png`](#symbol-0efe82302abcb43e), [`_webp`](#symbol-68b72e3ef6dc5796), [`_gif`](#symbol-8874eda9a07a357e), [`_ftyp`](#symbol-48c729bac725771d) (`heic`) a [`_bmpHlavicka`](#symbol-d8ca8f05a7713c90); PNG o 1 bajt delší než `maxBajtuFotky`.

**Požadovaný assert contract:** [`zkontrolovatFotku`](../mobile/asistent-format-limit.md#symbol-2457c3ca578fec7f) vrátí `null` pro PNG, WebP a GIF, `fotkaFormat` pro HEIC a BMP a `fotkaVelka` pro dlouhý PNG.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-187535573809fa04"></a>
#### 9.5 PNG projde beze změny a bez převodu

**ID:** `SYMBOL-187535573809fa04` · **Volání `test`:** ř. 150 · **Callback:** `150–157` · **Skupina:** [`main.@group:2`](#symbol-80338dd2d177e3b3) · **Původní název:** `png_projde_beze_zmeny_bez_prevodu_2026_10_13`

**Příprava:** Podvrh [`_Prevod`](#symbol-84e21012fcc909b1) s délkou 100 pro libovolnou stranu; PNG z [`_png`](#symbol-0efe82302abcb43e).

**Požadovaný assert contract:** [`pripravitFotku`](../mobile/asistent-format-limit.md#symbol-8f5cf10cae833bb7) vrátí bez vady tentýž objekt bajtů a převod se nezavolá.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-652d125e07f5eb86"></a>
#### 9.6 HEIC se převede na PNG se stranou 1280

**ID:** `SYMBOL-652d125e07f5eb86` · **Volání `test`:** ř. 159 · **Callback:** `159–170` · **Skupina:** [`main.@group:2`](#symbol-80338dd2d177e3b3) · **Původní název:** `heic_se_prevede_na_png_1280_2026_10_13`

**Příprava:** [`_Prevod`](#symbol-84e21012fcc909b1) s délkou 500; HEIC z [`_ftyp`](#symbol-48c729bac725771d).

**Požadovaný assert contract:** Bez vady; výsledek je PNG délky 500, převod byl volán jednou se stranou 1280 a `dataUrl` začíná `data:image/png;base64,`.

**Meze:** Podvrh dostává jen číslo strany; jeho význam v pixelech uvádí hlavička souboru. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-1f535e968d7c533e"></a>
#### 9.7 BMP, animovaný GIF a animovaný WebP jdou přes převod

**ID:** `SYMBOL-1f535e968d7c533e` · **Volání `test`:** ř. 172 · **Callback:** `172–179` · **Skupina:** [`main.@group:2`](#symbol-80338dd2d177e3b3) · **Původní název:** `bmp_animovany_gif_a_nezname_jdou_pres_prevod_2026_10_13`

**Příprava:** Hlavičky z [`_bmpHlavicka`](#symbol-d8ca8f05a7713c90), [`_gifAnimovany`](#symbol-5ba7aa45f54fd51f) a [`_webpAnimovany`](#symbol-4fbd47d479bc2b0b), pro každou nový [`_Prevod`](#symbol-84e21012fcc909b1) s délkou 200.

**Požadovaný assert contract:** Výsledek je bez vady a převod byl volán se stranou 1280.

**Meze:** Název jmenuje i neznámý formát, cyklus ale místo něj zkouší animovaný WebP. Neznámé bajty zkouší případ 9.10 jen s převodem, který vyhodí výjimku, a čeká `fotkaFormat`; zda se převod u nich zavolal, aserce nekontroluje. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-e018a3e67ca1452e"></a>
#### 9.8 Velká fotka se zmenšuje po stranách 1280, 1024 a 800, dokud se nevejde

**ID:** `SYMBOL-e018a3e67ca1452e` · **Volání `test`:** ř. 181 · **Callback:** `181–189` · **Skupina:** [`main.@group:2`](#symbol-80338dd2d177e3b3) · **Původní název:** `velka_fotka_se_postupne_zmensi_2026_10_13`

**Příprava:** [`_Prevod`](#symbol-84e21012fcc909b1) vrací pro strany od 1024 délku o 1 nad limitem, jinak délku limitu; vstup z [`_jpeg`](#symbol-cee7fe5ad80baecb) o 1 bajt nad limitem.

**Požadovaný assert contract:** Bez vady, výsledek má délku limitu, převod byl volán se stranami 1280, 1024 a 800 a `stranyPrevoduFotky` je 1280, 1024, 800, 640.

**Meze:** Podmínka podvrhu `s >= 1024` platí i pro stranu 1280, proto převod pokračuje. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-614f87a0d9cc8874"></a>
#### 9.9 Když se nevejde ani nejmenší strana, je to `fotkaVelka`

**ID:** `SYMBOL-614f87a0d9cc8874` · **Volání `test`:** ř. 191 · **Callback:** `191–197` · **Skupina:** [`main.@group:2`](#symbol-80338dd2d177e3b3) · **Původní název:** `ani_nejmensi_se_nevejde_je_fotka_velka_2026_10_13`

**Příprava:** [`_Prevod`](#symbol-84e21012fcc909b1) vrací pro libovolnou stranu délku o 1 nad limitem; HEIC z [`_ftyp`](#symbol-48c729bac725771d).

**Požadovaný assert contract:** Bajty jsou `null`, vada `fotkaVelka` a převod byl volán se stranami `stranyPrevoduFotky` v pořadí.

**Meze:** Bez dalších asercí. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-f83272ed4325ad0d"></a>
#### 9.10 Nečitelný obrázek je `fotkaFormat`

**ID:** `SYMBOL-f83272ed4325ad0d` · **Volání `test`:** ř. 199 · **Callback:** `199–221` · **Skupina:** [`main.@group:2`](#symbol-80338dd2d177e3b3) · **Původní název:** `neprectitelny_obrazek_je_fotka_format_2026_10_13`

**Příprava:** Podvrh [`_Prevod`](#symbol-84e21012fcc909b1) vracející `null`, převod vyhazující `StateError`, převod vracející 3 bajty, které nejsou obrázek, a prázdný vstup; hlavičky z [`_ftyp`](#symbol-48c729bac725771d) a [`_bmpHlavicka`](#symbol-d8ca8f05a7713c90).

**Požadovaný assert contract:** HEIC s převodem na `null` dá `fotkaFormat`, bajty `null` a jediné volání se stranou 1280; výjimka převodu, neobrázkový výsledek převodu a prázdný vstup dají `fotkaFormat`.

**Meze:** Komentář ř. 205 uvádí, že po `null` nejsou další pokusy; dokládá to seznam stran. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-939a40a8e026e802"></a>
#### 9.11 Skutečný dekodér zmenší PNG se zachováním poměru stran a nezvětšuje

**ID:** `SYMBOL-939a40a8e026e802` · **Volání `testWidgets`:** ř. 226 · **Callback:** `227–250` · **Skupina:** [`main.@group:3`](#symbol-c33e478dcf530861) · **Původní název:** `png_se_zmensi_a_zachova_pomer_stran_2026_10_13`

**Příprava:** Uvnitř `tester.runAsync`: obrázek 40×20 px nakreslený přes `PictureRecorder` a zakódovaný do PNG.

**Požadovaný assert contract:** [`prevestFotkuNaPng`](../mobile/asistent-format-limit.md#symbol-f1695ab2ef3e5d5e) na stranu 16 vrátí PNG 16×8 ([`_pngSirka`](#symbol-48d23534ea125db9), [`_pngVyska`](#symbol-77333875eaaa210a)); na stranu 1280 vrátí PNG 40×20.

**Meze:** Komentář ř. 245 uvádí, že menší obrázek se nezvětšuje. Výsledek závisí na dekodéru testovacího prostředí. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-dab4e04f3e888eaf"></a>
#### 9.12 Skutečný BMP 2×2 se převede na PNG

**ID:** `SYMBOL-dab4e04f3e888eaf` · **Volání `testWidgets`:** ř. 252 · **Callback:** `252–260` · **Skupina:** [`main.@group:3`](#symbol-c33e478dcf530861) · **Původní název:** `bmp_se_prevede_na_png_2026_10_13`

**Příprava:** BMP z [`_bmp2x2`](#symbol-468540eb7f3e1fac) a výchozí převod uvnitř `tester.runAsync`.

**Požadovaný assert contract:** [`pripravitFotku`](../mobile/asistent-format-limit.md#symbol-8f5cf10cae833bb7) bez podvrhu vrátí bez vady PNG 2×2 ([`_pngSirka`](#symbol-48d23534ea125db9), [`_pngVyska`](#symbol-77333875eaaa210a)).

**Meze:** Výsledek závisí na dekodéru testovacího prostředí. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

<a id="symbol-ca8424fc263a11fe"></a>
#### 9.13 Poškozený soubor: převod vrátí `null`, příprava `fotkaFormat`

**ID:** `SYMBOL-ca8424fc263a11fe` · **Volání `testWidgets`:** ř. 262 · **Callback:** `262–269` · **Skupina:** [`main.@group:3`](#symbol-c33e478dcf530861) · **Původní název:** `poskozeny_soubor_vrati_null_2026_10_13`

**Příprava:** Hlavička HEIC z [`_ftyp`](#symbol-48c729bac725771d) bez obsahu; 4 neznámé bajty.

**Požadovaný assert contract:** [`prevestFotkuNaPng`](../mobile/asistent-format-limit.md#symbol-f1695ab2ef3e5d5e) vrátí `null`; [`pripravitFotku`](../mobile/asistent-format-limit.md#symbol-8f5cf10cae833bb7) bez podvrhu vrátí vadu `fotkaFormat`.

**Meze:** Výsledek závisí na dekodéru testovacího prostředí. Vazba: případ ověřuje formát, převod nebo kontrolu fotky; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-b98bf563c4459472"></a>
#### `_bajty`

**ID:** `SYMBOL-b98bf563c4459472` · **Umístění:** `30–34` · **Role:** pomocná definice

Vrátí pole bajtů délky `delka` (výchozí 64), nejméně však délky hlavičky, se zadanou hlavičkou na začátku a nulami za ní. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 9.1); dále helpery [`_jpeg`](#symbol-cee7fe5ad80baecb), [`_png`](#symbol-0efe82302abcb43e), [`_webp`](#symbol-68b72e3ef6dc5796), [`_webpAnimovany`](#symbol-4fbd47d479bc2b0b), [`_gif`](#symbol-8874eda9a07a357e), [`_gifAnimovany`](#symbol-5ba7aa45f54fd51f), [`_ftyp`](#symbol-48c729bac725771d), [`_bmpHlavicka`](#symbol-d8ca8f05a7713c90).

<a id="symbol-58cb1c887bca6ea1"></a>
#### `_a`

**ID:** `SYMBOL-58cb1c887bca6ea1` · **Umístění:** `36` · **Role:** pomocná definice

Vrátí kódové jednotky textu jako seznam čísel (pro značky v ASCII). Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 9.1); dále helpery [`_webp`](#symbol-68b72e3ef6dc5796), [`_webpAnimovany`](#symbol-4fbd47d479bc2b0b), [`_gif`](#symbol-8874eda9a07a357e), [`_gifAnimovany`](#symbol-5ba7aa45f54fd51f), [`_ftyp`](#symbol-48c729bac725771d), [`_bmpHlavicka`](#symbol-d8ca8f05a7713c90).

<a id="symbol-cee7fe5ad80baecb"></a>
#### `_jpeg`

**ID:** `SYMBOL-cee7fe5ad80baecb` · **Umístění:** `38–39` · **Role:** pomocná definice

Hlavička `FF D8 FF E0` z [`_bajty`](#symbol-b98bf563c4459472) se zadanou délkou (výchozí 64). Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 9.1, 9.2, 9.3, 9.8).

<a id="symbol-0efe82302abcb43e"></a>
#### `_png`

**ID:** `SYMBOL-0efe82302abcb43e` · **Umístění:** `40–41` · **Role:** pomocná definice

Signatura PNG v hlavičce z [`_bajty`](#symbol-b98bf563c4459472) se zadanou délkou (výchozí 64). Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 9.1, 9.2, 9.3, 9.4, 9.5); dále helper [`_Prevod`](#symbol-84e21012fcc909b1).

<a id="symbol-68b72e3ef6dc5796"></a>
#### `_webp`

**ID:** `SYMBOL-68b72e3ef6dc5796` · **Umístění:** `42–43` · **Role:** pomocná definice

Hlavička `RIFF`, délka a značka `WEBPVP8` s mezerou na konci, z [`_bajty`](#symbol-b98bf563c4459472) a [`_a`](#symbol-58cb1c887bca6ea1). Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 9.1, 9.2, 9.3, 9.4).

<a id="symbol-4fbd47d479bc2b0b"></a>
#### `_webpAnimovany`

**ID:** `SYMBOL-4fbd47d479bc2b0b` · **Umístění:** `44–48` · **Role:** pomocná definice

Hlavička `RIFF` se značkou `WEBPVP8X` z [`_bajty`](#symbol-b98bf563c4459472) a [`_a`](#symbol-58cb1c887bca6ea1) a příznak animace na bajtu 20. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 9.2, 9.7).

<a id="symbol-8874eda9a07a357e"></a>
#### `_gif`

**ID:** `SYMBOL-8874eda9a07a357e` · **Umístění:** `50` · **Role:** pomocná definice

Hlavička `GIF89a` z [`_bajty`](#symbol-b98bf563c4459472) a [`_a`](#symbol-58cb1c887bca6ea1). Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 9.1, 9.2, 9.3, 9.4).

<a id="symbol-5ba7aa45f54fd51f"></a>
#### `_gifAnimovany`

**ID:** `SYMBOL-5ba7aa45f54fd51f` · **Umístění:** `51–52` · **Role:** pomocná definice

Hlavička `GIF89a`, nulové bajty a značka `NETSCAPE2.0` z [`_bajty`](#symbol-b98bf563c4459472) a [`_a`](#symbol-58cb1c887bca6ea1). Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 9.2, 9.7).

<a id="symbol-48c729bac725771d"></a>
#### `_ftyp`

**ID:** `SYMBOL-48c729bac725771d` · **Umístění:** `53–54` · **Role:** pomocná definice

Hlavička kontejneru ISO: velikost boxu, značka `ftyp` a zadaná značka formátu, z [`_bajty`](#symbol-b98bf563c4459472) a [`_a`](#symbol-58cb1c887bca6ea1). Podle výskytu jména ve zdroji ho používá 7 z 13 případů modulu (č. 9.1, 9.2, 9.4, 9.6, 9.9, 9.10, 9.13).

<a id="symbol-d8ca8f05a7713c90"></a>
#### `_bmpHlavicka`

**ID:** `SYMBOL-d8ca8f05a7713c90` · **Umístění:** `55` · **Role:** pomocná definice

Jen značka `BM` z [`_bajty`](#symbol-b98bf563c4459472) a [`_a`](#symbol-58cb1c887bca6ea1). Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 9.1, 9.2, 9.4, 9.7, 9.10).

<a id="symbol-468540eb7f3e1fac"></a>
#### `_bmp2x2`

**ID:** `SYMBOL-468540eb7f3e1fac` · **Umístění:** `57–75` · **Role:** pomocná definice

Doc komentář na ř. 57, deklarace na ř. 58: sestaví úplný BMP 2×2 px s 24 bity na pixel: hlavička 54 B, řádek 8 B (podle komentáře ř. 59 jde o 2 px × 3 B + 2 B zarovnání) a pixely s hodnotou `0x80`. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 9.12).

<a id="symbol-48d23534ea125db9"></a>
#### `_pngSirka`

**ID:** `SYMBOL-48d23534ea125db9` · **Umístění:** `77` · **Role:** pomocná definice

Přečte šířku PNG jako 32bitové číslo od bajtu 16. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 9.11, 9.12).

<a id="symbol-77333875eaaa210a"></a>
#### `_pngVyska`

**ID:** `SYMBOL-77333875eaaa210a` · **Umístění:** `78` · **Role:** pomocná definice

Přečte výšku PNG jako 32bitové číslo od bajtu 20. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 9.11, 9.12).

<a id="symbol-84e21012fcc909b1"></a>
#### `_Prevod`

**ID:** `SYMBOL-84e21012fcc909b1` · **Umístění:** `80–92` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 80, deklarace na ř. 81: podvržený převod s funkcí `delkaProStranu` a seznamem volaných stran `strany`. Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 9.5, 9.6, 9.7, 9.8, 9.9, 9.10).

<a id="symbol-217653e94dad0dfa"></a>
#### `_Prevod.new`

**ID:** `SYMBOL-217653e94dad0dfa` · **Umístění:** `82` · **Role:** konstruktor třídy · **Vlastník:** [`_Prevod`](#symbol-84e21012fcc909b1)

Konstruktor: uloží funkci, která pro stranu vrátí délku výsledku nebo `null`.

<a id="symbol-5057902060bd833a"></a>
#### `_Prevod.call`

**ID:** `SYMBOL-5057902060bd833a` · **Umístění:** `87–91` · **Role:** člen třídy · **Vlastník:** [`_Prevod`](#symbol-84e21012fcc909b1)

Metoda: zapíše stranu do `strany` a vrátí PNG z [`_png`](#symbol-0efe82302abcb43e) s délkou podle `delkaProStranu`, nebo `null`. Případy ji předávají jako `prevest` funkci [`pripravitFotku`](../mobile/asistent-format-limit.md#symbol-8f5cf10cae833bb7).

<a id="symbol-a9e5e3286048158f"></a>
#### `main`

**ID:** `SYMBOL-a9e5e3286048158f` · **Umístění:** `94–271` · **Role:** registrační kořen

Registrační kořen bez přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-4fd7eb88649aa979"></a>
#### `main.@group:1`

**ID:** `SYMBOL-4fd7eb88649aa979` · **Volání:** ř. 96 · **Umístění:** `96–146` · **Role:** registrační kořen

Skupina `U6-8 rozpoznání formátu` registruje 4 případy (č. 9.1, 9.2, 9.3, 9.4).

<a id="symbol-e868ce4cba0ec1c5"></a>
#### `main.@group:1.@test:3.url`

**ID:** `SYMBOL-e868ce4cba0ec1c5` · **Umístění:** `127–128` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:1.@test:3`](#symbol-62efd13d80cee0a3)

Lokální funkce případu 9.3: vrátí `dataUrl` fotky [`AsistentFotka`](../mobile/asistent-format-limit.md#symbol-7cc2650d40e5eac0) se záměrem `talir`. Volá se na ř. 129–132.

<a id="symbol-80338dd2d177e3b3"></a>
#### `main.@group:2`

**ID:** `SYMBOL-80338dd2d177e3b3` · **Volání:** ř. 149 · **Umístění:** `149–222` · **Role:** registrační kořen

Skupina `U6-8 příprava fotky` registruje 6 případů (č. 9.5, 9.6, 9.7, 9.8, 9.9, 9.10).

<a id="symbol-c33e478dcf530861"></a>
#### `main.@group:3`

**ID:** `SYMBOL-c33e478dcf530861` · **Volání:** ř. 225 · **Umístění:** `225–270` · **Role:** registrační kořen

Skupina `U6-8 výchozí převod dart:ui` registruje 3 případy (č. 9.11, 9.12, 9.13).

## Modul 10: `u6_asistent_limit_instrukce_2026_10_13_test.dart`

**Zdroj:** `mobile/test/core/ai/asistent/u6_asistent_limit_instrukce_2026_10_13_test.dart`

Případy čtou `kInstrukceAsistenta` a konstanty [`AsistentKonstanty`](../mobile/asistent-format-limit.md#symbol-ede1361962bc01fc), volají [`sestavitTeloPozadavku`](../mobile/asistent-format-limit.md#symbol-8452ae5e7c386ede), [`AsistentLimit`](../mobile/asistent-format-limit.md#symbol-5b7b368b84165a4b) nad úložištěm [`AsistentLimitVPameti`](../mobile/asistent-format-limit.md#symbol-f114a2bfc3c77956) a [`textAsistentDuvodu`](../mobile/asistent-obrazovka.md#symbol-3d8d83e56ff97c3d) nad lokalizací načtenou přes `AppLocalizations.delegate`. Seznam `_zakazana` (ř. 30) nemá vlastní identitu; doc komentář ř. 28–29 ho popisuje jako zdravotní slova, která model nesmí dostat. Hlavička souboru (ř. 1–13) popisuje U6-3 a U6-4 a stav před opravou.

### Dohledatelné test cases

<a id="symbol-d47108a53cf50949"></a>
#### 10.1 Instrukce nemají diagnózu ani slova o inzulinu, glykémii a dávce

**ID:** `SYMBOL-d47108a53cf50949` · **Volání `test`:** ř. 34 · **Callback:** `34–47` · **Skupina:** [`main.@group:1`](#symbol-daf41e1bd88b5548) · **Původní název:** `instrukce_bez_diagnozy_inzulinu_glykemie_davky_2026_10_13`

**Příprava:** Konstanta `kInstrukceAsistenta` převedená na malá písmena a seznam `_zakazana`.

**Požadovaný assert contract:** Instrukce neobsahují `diabet`, `inzul`, `insul`, `glyk`, `dávk` ani `davk`; obsahují „Nejvýš 50 položek“, „Řeš jen jídlo“ a „Nedávej žádné zdravotní“.

**Meze:** Hledají se jen tyto kmeny; komentář ř. 43 uvádí, že pravidla a strop položek zůstávají. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-6fa32e790ea5011e"></a>
#### 10.2 Celé tělo požadavku nemá zdravotní slova

**ID:** `SYMBOL-6fa32e790ea5011e` · **Volání `test`:** ř. 49 · **Callback:** `49–61` · **Skupina:** [`main.@group:1`](#symbol-daf41e1bd88b5548) · **Původní název:** `cele_telo_pozadavku_bez_zdravotnich_slov_2026_10_13`

**Příprava:** Tělo z [`sestavitTeloPozadavku`](../mobile/asistent-format-limit.md#symbol-8452ae5e7c386ede) pro `gpt-6-mini`, text „přidej rohlík“, bez historie, s web search.

**Požadovaný assert contract:** JSON těla po převodu na malá písmena neobsahuje žádný kmen ze `_zakazana`.

**Meze:** Text uživatele zdravotní slova nemá; případ nezkouší, co se pošle, když je napíše uživatel. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-89262444bf61a762"></a>
#### 10.3 Místní limit je 300 dotazů za 24 h a strop položek 50

**ID:** `SYMBOL-89262444bf61a762` · **Volání `test`:** ř. 65 · **Callback:** `65–70` · **Skupina:** [`main.@group:2`](#symbol-0bbccf8364b9c291) · **Původní název:** `limit_je_300_dotazu_za_24_h_2026_10_13`

**Příprava:** Konstanty `AsistentKonstanty`.

**Požadovaný assert contract:** `AsistentKonstanty.maxDotazu` je 300, `oknoLimitu` 24 h a `maxPolozek` 50.

**Meze:** Komentář ř. 68 uvádí, že strop položek na odpověď je beze změny. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-37a3c4acfa42bb42"></a>
#### 10.4 Limit zablokuje až dotaz po 300 započteních

**ID:** `SYMBOL-37a3c4acfa42bb42` · **Volání `test`:** ř. 72 · **Callback:** `72–88` · **Skupina:** [`main.@group:2`](#symbol-0bbccf8364b9c291) · **Původní název:** `limit_az_po_300_dotazech_2026_10_13`

**Příprava:** [`AsistentLimit`](../mobile/asistent-format-limit.md#symbol-5b7b368b84165a4b) nad `AsistentLimitVPameti` s hodinami `ted` od 13. 10. 2026 8:00 UTC, posouvanými po 30 s.

**Požadovaný assert contract:** Po 300 započteních `zbyva` vrátí 0 a další `zapocitat` skončí `mistniLimit`.

**Meze:** Počet 300 je v testu pevně, ne z konstanty; uvolnění po 24 h se zde nezkouší. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

<a id="symbol-75b96dac81a0f550"></a>
#### 10.5 Hláška limitu ukáže 300 v cs, en a sk

**ID:** `SYMBOL-75b96dac81a0f550` · **Volání `test`:** ř. 90 · **Callback:** `90–97` · **Skupina:** [`main.@group:2`](#symbol-0bbccf8364b9c291) · **Původní název:** `hlaska_limitu_ukaze_300_cs_en_sk_2026_10_13`

**Příprava:** Lokalizace `cs`, `en` a `sk` načtené přes `AppLocalizations.delegate`; text důvodu `mistniLimit` z [`textAsistentDuvodu`](../mobile/asistent-obrazovka.md#symbol-3d8d83e56ff97c3d).

**Požadovaný assert contract:** Text obsahuje `300` a neobsahuje `50` s mezerou za číslem.

**Meze:** Kontroluje se jen podřetězec 50 s mezerou; jiný zápis staré hodnoty by aserce nezachytila. Vazba: případ ověřuje službu nebo čistou funkci AI asistenta katalogu nad atrapami; nejde o výpočet nad glykémií ani dávkou.

### Vlastní pomocné definice a registrace

<a id="symbol-3342045c3061a44f"></a>
#### `main`

**ID:** `SYMBOL-3342045c3061a44f` · **Umístění:** `32–99` · **Role:** registrační kořen

Registrační kořen bez přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-daf41e1bd88b5548"></a>
#### `main.@group:1`

**ID:** `SYMBOL-daf41e1bd88b5548` · **Volání:** ř. 33 · **Umístění:** `33–62` · **Role:** registrační kořen

Skupina `U6-4 instrukce bez zdravotních údajů` registruje 2 případy (č. 10.1, 10.2).

<a id="symbol-0bbccf8364b9c291"></a>
#### `main.@group:2`

**ID:** `SYMBOL-0bbccf8364b9c291` · **Volání:** ř. 64 · **Umístění:** `64–98` · **Role:** registrační kořen

Skupina `U6-3 limit 300 / 24 h` registruje 3 případy (č. 10.3, 10.4, 10.5).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-6191541f0c2f77ed"></a>`SYMBOL-6191541f0c2f77ed` · 141–143 | `main.@testWidgets:1.@where:1`, filtr `where` | [případ 1.8 `main.@testWidgets:1`](#symbol-85488d29e2648d37) | Ponechá `Container`, jehož dekorace je `BoxDecoration` s barvou `DT.gluIn`. |
| <a id="symbol-06a2f19c4c157a44"></a>`SYMBOL-06a2f19c4c157a44` · 61 | `main.@group:1.@test:2.@where:1`, filtr `where` | [případ 2.2 `main.@group:1.@test:2`](#symbol-8b4e91aea7713cf4) | Ponechá řádky výřezu, které po odsazení nezačínají `//`. |
| <a id="symbol-3c257e9ebaf43da8"></a>`SYMBOL-3c257e9ebaf43da8` · 31 | `_textZdroje.@where:1`, filtr `where` | [helper `_textZdroje`](#symbol-0d86bd3c2cc573ca) | Ponechá řádky, které po odsazení nezačínají `//`. |
| <a id="symbol-6c027d3ed3ac0726"></a>`SYMBOL-6c027d3ed3ac0726` · 35 | `_textZdroje.@replaceAllMapped:1`, náhrada `replaceAllMapped` | [helper `_textZdroje`](#symbol-0d86bd3c2cc573ca) | Převede šestnáctkovou skupinu escape na znak (`String.fromCharCode`). |
| <a id="symbol-4bef43d97d623dea"></a>`SYMBOL-4bef43d97d623dea` · 34 | `_chyba.@having:1`, výběr `having` | [helper `_chyba`](#symbol-2263e3a19c737c69) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-84f3d32202bed03c"></a>`SYMBOL-84f3d32202bed03c` · 54 | `main.@setUp:1.@cekej:1`, čekání `cekej` | [registrace `main.@setUp:1`](#symbol-ce7dab6bab4fc611) | Okamžitě dokončené čekání služby SIWC. |
| <a id="symbol-2effab93533209b0"></a>`SYMBOL-2effab93533209b0` · 70 | `main.asistent.@hodiny:1`, hodiny `hodiny` | [helper `main.asistent`](#symbol-40ccf227448b2b60) | Vrátí čas `ted` pro limit. |
| <a id="symbol-d4be1e5c42bafbfa"></a>`SYMBOL-d4be1e5c42bafbfa` · 71 | `main.asistent.@cekej:1`, čekání `cekej` | [helper `main.asistent`](#symbol-40ccf227448b2b60) | Zapíše dobu čekání do `cekani` místo skutečného čekání. |
| <a id="symbol-b318371f3d683c81"></a>`SYMBOL-b318371f3d683c81` · 72 | `main.asistent.@hodiny:2`, hodiny `hodiny` | [helper `main.asistent`](#symbol-40ccf227448b2b60) | Vrátí čas `ted` pro asistenta. |
| <a id="symbol-e47aa7a6be40a6b8"></a>`SYMBOL-e47aa7a6be40a6b8` · 192 | `main.@group:2.@test:1.@having:1`, výběr `having` | [případ 4.6 `main.@group:2.@test:1`](#symbol-5941750d98d45cf5) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-ad8a626511340ad5"></a>`SYMBOL-ad8a626511340ad5` · 193 | `main.@group:2.@test:1.@having:2`, výběr `having` | [případ 4.6 `main.@group:2.@test:1`](#symbol-5941750d98d45cf5) | Vezme kód chyby (`kod`). |
| <a id="symbol-1936295cb96c5fbd"></a>`SYMBOL-1936295cb96c5fbd` · 194 | `main.@group:2.@test:1.@having:3`, výběr `having` | [případ 4.6 `main.@group:2.@test:1`](#symbol-5941750d98d45cf5) | Vezme `requestId` chyby. |
| <a id="symbol-35813e65a788548e"></a>`SYMBOL-35813e65a788548e` · 249 | `main.@group:3.@test:1.@having:1`, výběr `having` | [případ 4.10 `main.@group:3.@test:1`](#symbol-015af745804d0cac) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-13001bb049d08fa4"></a>`SYMBOL-13001bb049d08fa4` · 250 | `main.@group:3.@test:1.@having:2`, výběr `having` | [případ 4.10 `main.@group:3.@test:1`](#symbol-015af745804d0cac) | Vezme kód chyby (`kod`). |
| <a id="symbol-1ab5dbaf0d18dacc"></a>`SYMBOL-1ab5dbaf0d18dacc` · 288 | `main.@group:3.@test:3.@having:1`, výběr `having` | [případ 4.12 `main.@group:3.@test:3`](#symbol-6849f9eedb52fe40) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-c7a112a2f72c5d80"></a>`SYMBOL-c7a112a2f72c5d80` · 289 | `main.@group:3.@test:3.@having:2`, výběr `having` | [případ 4.12 `main.@group:3.@test:3`](#symbol-6849f9eedb52fe40) | Vezme příznak `nabidnoutSpravovatVyuziti`. |
| <a id="symbol-2b8a72d2aded4ba7"></a>`SYMBOL-2b8a72d2aded4ba7` · 329 | `main.@group:4.@test:2.@having:1`, výběr `having` | [případ 4.14 `main.@group:4.@test:2`](#symbol-e2cd9f326bbe59fb) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-8aa35cbea2ffe05f"></a>`SYMBOL-8aa35cbea2ffe05f` · 330 | `main.@group:4.@test:2.@having:2`, výběr `having` | [případ 4.14 `main.@group:4.@test:2`](#symbol-e2cd9f326bbe59fb) | Vezme příznak `nabidnoutPrihlaseni`. |
| <a id="symbol-c01ecfe464f75e65"></a>`SYMBOL-c01ecfe464f75e65` · 347 | `main.@group:4.@test:3.@having:1`, výběr `having` | [případ 4.15 `main.@group:4.@test:3`](#symbol-5b70e2dbea2f7ea1) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-1290d5854299a733"></a>`SYMBOL-1290d5854299a733` · 348 | `main.@group:4.@test:3.@having:2`, výběr `having` | [případ 4.15 `main.@group:4.@test:3`](#symbol-5b70e2dbea2f7ea1) | Vezme `requestId` chyby. |
| <a id="symbol-5fc5ef1150e2c8b0"></a>`SYMBOL-5fc5ef1150e2c8b0` · 349 | `main.@group:4.@test:3.@having:3`, výběr `having` | [případ 4.15 `main.@group:4.@test:3`](#symbol-5b70e2dbea2f7ea1) | Vezme příznak `nabidnoutSpravovatVyuziti`. |
| <a id="symbol-b05e972386604f25"></a>`SYMBOL-b05e972386604f25` · 369 | `main.@group:4.@test:4.@having:1`, výběr `having` | [případ 4.16 `main.@group:4.@test:4`](#symbol-5dfc6593f44cf109) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-786c745ea8179c49"></a>`SYMBOL-786c745ea8179c49` · 370 | `main.@group:4.@test:4.@having:2`, výběr `having` | [případ 4.16 `main.@group:4.@test:4`](#symbol-5dfc6593f44cf109) | Vezme `detail` chyby. |
| <a id="symbol-0346f7a53a329c2c"></a>`SYMBOL-0346f7a53a329c2c` · 417 | `main.@group:4.@test:7.maWeb.@any:1`, test `any` | [helper `main.@group:4.@test:7.maWeb`](#symbol-a301c514578abb1a) | Pravda, když má nástroj typ `web_search`. |
| <a id="symbol-7ada04e67ec6e4e4"></a>`SYMBOL-7ada04e67ec6e4e4` · 448–453 | `main.@group:4.@test:9.@MockClient:1`, obsluha `MockClient` | [případ 4.21 `main.@group:4.@test:9`](#symbol-4f5d64a444480545) | Na adresu seznamu modelů vrátí `modely` atrapy se stavem 200, jinak vyhodí `http.ClientException`. |
| <a id="symbol-a3585d52cf3bf444"></a>`SYMBOL-a3585d52cf3bf444` · 476 | `main.@group:5.@test:1.@hodiny:1`, hodiny `hodiny` | [případ 4.23 `main.@group:5.@test:1`](#symbol-7c4bdb90d433e312) | Vrátí aktuální `ted`. |
| <a id="symbol-719925546d2deb46"></a>`SYMBOL-719925546d2deb46` · 486 | `main.@group:5.@test:1.@having:1`, výběr `having` | [případ 4.23 `main.@group:5.@test:1`](#symbol-7c4bdb90d433e312) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-ab1317a921c25444"></a>`SYMBOL-ab1317a921c25444` · 488 | `main.@group:5.@test:1.@having:2`, výběr `having` | [případ 4.23 `main.@group:5.@test:1`](#symbol-7c4bdb90d433e312) | Vezme `dalsiPokusZa`. |
| <a id="symbol-31d9d08214a68982"></a>`SYMBOL-31d9d08214a68982` · 520 | `main.@group:6.@test:1.@addTearDown:1`, úklid `addTearDown` | [případ 4.25 `main.@group:6.@test:1`](#symbol-e58be23e6b7f100f) | Zavře `StreamController` bez čekání (`unawaited`). |
| <a id="symbol-aca9d2bcff865e6e"></a>`SYMBOL-aca9d2bcff865e6e` · 528–530 | `main.@group:6.@test:1.@priTextu:1`, průběžný text `priTextu` | [případ 4.25 `main.@group:6.@test:1`](#symbol-e58be23e6b7f100f) | Při prvním textu dokončí `Completer` `prvniText`. |
| <a id="symbol-49f4e12b8a00167d"></a>`SYMBOL-49f4e12b8a00167d` · 556 | `main.@group:6.@test:3.@addTearDown:1`, úklid `addTearDown` | [případ 4.27 `main.@group:6.@test:3`](#symbol-3a722c9750cf4e32) | Zavře `StreamController` bez čekání (`unawaited`). |
| <a id="symbol-12b4ae10efedc0f2"></a>`SYMBOL-12b4ae10efedc0f2` · 582 | `main.@test:1.@callback:1`, náhrada `debugPrint` | [případ 4.29 `main.@test:1`](#symbol-bb3b8303655a048a) | Přidá zprávu (místo `null` prázdný text) do seznamu `log`. |
| <a id="symbol-aa6553ee2da1e66c"></a>`SYMBOL-aa6553ee2da1e66c` · 583 | `main.@test:1.@addTearDown:1`, úklid `addTearDown` | [případ 4.29 `main.@test:1`](#symbol-bb3b8303655a048a) | Vrátí původní `debugPrint`. |
| <a id="symbol-92c1dfe312f88598"></a>`SYMBOL-92c1dfe312f88598` · 177–208 | `FalesneResponses.klient.@streaming:1`, obsluha `MockClient.streaming` | [helper `FalesneResponses.klient`](#symbol-bd2f0fc9dc80b1d7) | Zapíše hlavičku `Authorization` (nebo prázdný text). Na adresu modelů zvýší počítadlo a vrátí `modely` se stavem 200. Na adresu odpovědí zapíše tělo požadavku; prázdná fronta dá stav 500, jinak vezme první odpověď: s tělem vrátí tělo se stavem a hlavičkou `x-request-id`, jinak proud nebo kousky s `content-type` `text/event-stream`. Jiná adresa dá 404. |
| <a id="symbol-3a3f431cf5f18734"></a>`SYMBOL-3a3f431cf5f18734` · 164 | `main.@test:8.@map:1`, projekce `map` | [případ 6.8 `main.@test:8`](#symbol-9642cd3aa824bf88) | Vezme slug modelu. |
| <a id="symbol-53a6739f4bda5b12"></a>`SYMBOL-53a6739f4bda5b12` · 51 | `_chyba.@having:1`, výběr `having` | [helper `_chyba`](#symbol-98e959be848748bc) | Vezme důvod chyby (`duvod`). |
| <a id="symbol-4e81e10186bc3899"></a>`SYMBOL-4e81e10186bc3899` · 223 | `main.@group:4.@setUp:1.@cekej:1`, čekání `cekej` | [registrace `main.@group:4.@setUp:1`](#symbol-263c849d6ea307a4) | Okamžitě dokončené čekání služby SIWC. |
| <a id="symbol-da1f118ab35bc7cb"></a>`SYMBOL-da1f118ab35bc7cb` · 233 | `main.@group:4.asistent.@hodiny:1`, hodiny `hodiny` | [helper `main.@group:4.asistent`](#symbol-d486bf6dcadfc03a) | Vrátí čas `ted` pro limit. |
| <a id="symbol-3f5676e0fa856899"></a>`SYMBOL-3f5676e0fa856899` · 234 | `main.@group:4.asistent.@cekej:1`, čekání `cekej` | [helper `main.@group:4.asistent`](#symbol-d486bf6dcadfc03a) | Okamžitě dokončené čekání asistenta. |
| <a id="symbol-d0254bb1fa474afb"></a>`SYMBOL-d0254bb1fa474afb` · 235 | `main.@group:4.asistent.@hodiny:2`, hodiny `hodiny` | [helper `main.@group:4.asistent`](#symbol-d486bf6dcadfc03a) | Vrátí čas `ted` pro asistenta. |
| <a id="symbol-48561bb27724cb5f"></a>`SYMBOL-48561bb27724cb5f` · 151 | `main.@group:2.@test:1.@_Prevod:1`, funkce `delkaProStranu` | [případ 9.5 `main.@group:2.@test:1`](#symbol-187535573809fa04) | Pro libovolnou stranu vrátí 100. |
| <a id="symbol-c484d1a9593330d9"></a>`SYMBOL-c484d1a9593330d9` · 160 | `main.@group:2.@test:2.@_Prevod:1`, funkce `delkaProStranu` | [případ 9.6 `main.@group:2.@test:2`](#symbol-652d125e07f5eb86) | Pro libovolnou stranu vrátí 500. |
| <a id="symbol-e3853702f3062ca5"></a>`SYMBOL-e3853702f3062ca5` · 174 | `main.@group:2.@test:3.@_Prevod:1`, funkce `delkaProStranu` | [případ 9.7 `main.@group:2.@test:3`](#symbol-1f535e968d7c533e) | Pro libovolnou stranu vrátí 200. |
| <a id="symbol-1ec2b258dbcf5b5c"></a>`SYMBOL-1ec2b258dbcf5b5c` · 183 | `main.@group:2.@test:4.@_Prevod:1`, funkce `delkaProStranu` | [případ 9.8 `main.@group:2.@test:4`](#symbol-e018a3e67ca1452e) | Pro stranu od 1024 vrátí délku o 1 nad limitem, jinak délku limitu. |
| <a id="symbol-402ebc1418a9db3f"></a>`SYMBOL-402ebc1418a9db3f` · 192 | `main.@group:2.@test:5.@_Prevod:1`, funkce `delkaProStranu` | [případ 9.9 `main.@group:2.@test:5`](#symbol-614f87a0d9cc8874) | Pro libovolnou stranu vrátí délku o 1 nad limitem. |
| <a id="symbol-75a428fcff0f6754"></a>`SYMBOL-75a428fcff0f6754` · 201 | `main.@group:2.@test:6.@_Prevod:1`, funkce `delkaProStranu` | [případ 9.10 `main.@group:2.@test:6`](#symbol-f83272ed4325ad0d) | Pro libovolnou stranu vrátí `null`. |
| <a id="symbol-b5b20f8283c0f16c"></a>`SYMBOL-b5b20f8283c0f16c` · 209 | `main.@group:2.@test:6.@prevest:1`, převod `prevest` | [případ 9.10 `main.@group:2.@test:6`](#symbol-f83272ed4325ad0d) | Vyhodí `StateError`. |
| <a id="symbol-8bcacdaf6a14f429"></a>`SYMBOL-8bcacdaf6a14f429` · 215 | `main.@group:2.@test:6.@prevest:2`, převod `prevest` | [případ 9.10 `main.@group:2.@test:6`](#symbol-f83272ed4325ad0d) | Vrátí 3 bajty, které nejsou obrázek. |
| <a id="symbol-7cc295f873d81ab6"></a>`SYMBOL-7cc295f873d81ab6` · 228–249 | `main.@group:3.@testWidgets:1.@runAsync:1`, blok `runAsync` | [případ 9.11 `main.@group:3.@testWidgets:1`](#symbol-939a40a8e026e802) | Nakreslí a zakóduje obrázek a volá skutečný převod; obsahuje aserce případu. |
| <a id="symbol-fac88ef8071a6ab0"></a>`SYMBOL-fac88ef8071a6ab0` · 253–259 | `main.@group:3.@testWidgets:2.@runAsync:1`, blok `runAsync` | [případ 9.12 `main.@group:3.@testWidgets:2`](#symbol-dab4e04f3e888eaf) | Volá přípravu fotky se skutečným převodem; obsahuje aserce případu. |
| <a id="symbol-db288b5fe84b8ff2"></a>`SYMBOL-db288b5fe84b8ff2` · 263–268 | `main.@group:3.@testWidgets:3.@runAsync:1`, blok `runAsync` | [případ 9.13 `main.@group:3.@testWidgets:3`](#symbol-ca8424fc263a11fe) | Volá skutečný převod a přípravu poškozených bajtů; obsahuje aserce případu. |
| <a id="symbol-02454af3dd0380df"></a>`SYMBOL-02454af3dd0380df` · 75 | `main.@group:2.@test:2.@hodiny:1`, hodiny `hodiny` | [případ 10.4 `main.@group:2.@test:2`](#symbol-37a3c4acfa42bb42) | Vrátí aktuální `ted`. |
| <a id="symbol-aef70518982d3667"></a>`SYMBOL-aef70518982d3667` · 85 | `main.@group:2.@test:2.@having:1`, výběr `having` | [případ 10.4 `main.@group:2.@test:2`](#symbol-37a3c4acfa42bb42) | Vezme důvod chyby (`duvod`). |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „NIKDY“ nebo „⛔“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností nebo nepřítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Hlavičky a komentáře o stavu před opravou („Dnes spadne“, „Dnes padá“, „DNES … PADÁ“) jsou historické poznámky, ne výsledek této reference. Síťová volání AI jdou jen na atrapy; žádný případ nedokládá chování skutečného Responses API ani přihlášení ChatGPT.

Rozsahy řádků jsou čerstvé z revize `55b361347` a u všech 10 souborů se shodují se zmrazeným pinem. Přiřazení všech 219 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/presentation/widgets/meal_insight_card.dart`, `lib/presentation/pages/dashboard/dashboard_page.dart`, `lib/data/remote/oura_api_client.dart` a cestu `lib/core/services/report_generator_service.dart` (případ hlídá jen její neexistenci). Sdílený pomocník `test/core/ai/siwc/siwc_pomocnik.dart` se nečetl; odkazy vedou na jeho přijatou referenci. Produkční moduly a hodnoty jejich konstant (`kInstrukceAsistenta`, `kPromptProAi`, `AsistentKonstanty`, `textCiluPrehledu`, `textNapovedyPrehledu`, `kSickDayTextZaloha`, lokalizace) se zde nově nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
