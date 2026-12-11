# Testy mobilu: průvodce, zdravotní záznamy, přesné budíky, registrace, statistiky a oprávnění pro provozní tep

**Vlastník oblasti:** vývoj / testy mobilní aplikace: kroky průvodce (prahy trendu v jednotkách glykémie, hodinky a prsteny), zdravotní záznamy (čas a meze léčby hypa, meze a opakované uložení tlaku, meze laboratoře, offline smazání senzoru, odečet ze zásob), řádek přesných budíků v Nastavení, lokalizace zvacího kódu při registraci, stavy sekcí statistik a cache oprávnění pro provozní tep.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané; kde značka otazníku stála místo slova, je nahrazená slovem „nevíme“ v lomených závorkách ⟨nevíme⟩.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/wizard/wizard_v2_thresholds_unit_test.dart` | `723c242a6340786113837275068b7a56f677182408c2eb18adfe61be579e771b` | 137 |
| `mobile/test/presentation/wizard/wizard_v2_wearables_logic_test.dart` | `453e6893b42a76d9694898eecddb4fa29693831e588efba90bcf2cec2421bd78` | 227 |
| `mobile/test/presentation/zdravotni_zaznamy_2026_09_2x_test.dart` | `b7d6c6f6f8217409ad7c3d81165b74933a42c8a2f9f0256b459ebc72400eac47` | 593 |
| `mobile/test/presne_budiky_stav_2026_09_21_test.dart` | `54346c9b3a0ffe1bb5887739d9bc12f3dd0fe4cd00003dc4fb00a8f2185561d8` | 128 |
| `mobile/test/registrace_zvaci_kod_l10n_2026_09_21_test.dart` | `3674342b5a7f3eda4d0a7071c2267f2194838ab87900d2e3bc00d7033bb1cef6` | 78 |
| `mobile/test/statistiky_prazdne_grafy_2026_09_23_test.dart` | `4a0cbb35399463f57631a611af13d13cbd9c52366fccde6b99bd46045ae19e0a` | 251 |
| `mobile/test/statistiky_prazdno_neni_ok_2026_09_21_test.dart` | `9ff959b36ef91d492defa04e7dcd0390c18fb6d8c5c519607cc82959d12b996a` | 138 |
| `mobile/test/statistiky_tri_stavy_2026_09_21c_test.dart` | `f47cde6d7ae7ef34db630c210c91e5ece988c41596764ec7571b5651f858a9ef` | 486 |
| `mobile/test/tep_hc_opravneni_2026_09_21c_test.dart` | `6818cd6522cbbe3f9508bd86993c0cb464e1a81530477f83a260dbe5ff5bfc29` | 366 |
| `mobile/test/tep_opravneni_resume_2026_09_21_test.dart` | `0892bdc973675f272a0065f71ab37c6027b403dd58117353399ef32a84a70c6f` | 237 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Prahy trendu v průvodci](../mobile/pruvodce-cile-a-trendove-prahy.md) · [Krok nositelností](../mobile/pruvodce-nositelnosti.md) · [Dialog léčby hypa](../mobile/dialog-lecby-hypo.md) · [Formulář tlaku](../mobile/tlak-formular.md) · [Laboratoře](../mobile/laboratore-obrazovka.md) · [Senzorové relace](../mobile/senzorove-relace-sluzba.md) · [Systémové dialogy v Nastavení](../mobile/nastaveni-systemove-dialogy.md) · [Registrace](../mobile/registrace-a-reset.md) · [Statistiky](../mobile/inzulinove-statistiky-ui.md) · [Klient statistik](../mobile/statistiky-klient.md) · [Provozní tep](../mobile/monitor-heartbeat-reporter.md) · [Cache oprávnění](../mobile/cgm-cache-opravneni.md) · [Služba Health Connect](../mobile/health-connect-sluzba.md)

Deset mobilních testových modulů hlídá krok prahů trendu v průvodci (zobrazení v mmol/l nebo mg/dl a ukládání v mmol/l), výběr změn v kroku hodinek a prstenů, zdravotní záznamy (čas a meze léčby hypa, meze a opakované uložení tlaku, meze laboratoře podle jednotky, offline smazání senzoru, klíč idempotence při odečtu ze zásob), řádek odepřených přesných budíků, lokalizaci zvacího kódu, stavy `ok`/`empty`/`failed` sekcí statistik a cache oprávnění (včetně Health Connect) pro provozní tep. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které opouštějí telefon

Žádný z testů nedokládá ochranu soukromí obecně. S údaji, které telefon odesílá, souvisí jen několik konkrétních asercí nad čistými funkcemi a atrapami sítě:

- [Modul 2, případ 2.1](#symbol-8b8c74e955ad1291): bez dotyku uživatele krok hodinek a prstenů neposílá žádnou změnu záměru.
- [Modul 2, případ 2.3](#symbol-c0c8743d0622a00e): záměr `pause` u zdroje, se kterým uživatel nehnul, se do odesílané mapy nedostane.
- [Modul 9, případ 9.1](#symbol-011c05e4b3aa02fc): payload provozního tepu nese `hc_permissions_granted` jen jako `true` nebo `false`.
- [Modul 9, případ 9.2](#symbol-61c8474e23968160): při neznámém stavu oprávnění klíč `hc_permissions_granted` v payloadu chybí.
- [Modul 3, případ 3.23](#symbol-be1fc19dd09e761b): opakovaný požadavek odečtu senzoru ze zásob nese stejnou hlavičku `Idempotency-Key`.

Ostatní případy (zobrazení prahů, meze formulářů, přesné budíky, lokalizace, statistiky a lokální cache oprávnění) soukromí neověřují; patří sem jako testy mobilní aplikace téže dávky. V testech nejsou e-maily, hesla, tokeny ani sériová čísla; evidence to ověřuje strojově.

V souborech je 271 evidovaných identit: 99 terminálních test cases, 47 vlastních pomocných definic (atrapy z mocktail, funkce modulu a lokální funkce `main`, skupin a 1 případu), 53 registračních kořenů (mobilní `main`, jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 72 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l nebo mg/dl podle testu (v průvodci převod mmol/l na mg/dl), sacharidy v g, dávka inzulinu v U, krevní tlak v mmHg, puls v tepech za minutu, čas v sekundách, minutách, hodinách nebo dnech podle testu, rozměry plátna v px. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md) — převod zobrazení prahů z mmol/l na mg/dl v kroku průvodce (stránka kroku volá převodní funkci nastavení) (modul 1, případy 2–3).
- [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md) — výběr cílového záměru a mapy změn v kroku hodinek a prstenů (modul 2, případy 1–13).
- [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input) — čas léčby hypa a vstupní meze počtu kusů a gramů v dialogu léčby (modul 3, případy 1–4 a 6–10).
- [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection) — výběr místních záznamů léčby podle času (počítání uložených záznamů) (modul 3, případy 8–10).
- [CALC-LABS-REF-RANGE](../../medicina/laboratorni-meze.md) — platnost referenčních mezí laboratoře při změně jednotky (modul 3, případy 16–17).
- [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state) — řádky karty „Co tu zatím není“ podle stavů sekcí statistik (modul 6, případy 1–5; modul 7, případy 1–5; modul 8, případy 8–14).
- [CALC-STATISTICS-LOCAL-DOSE-VIEW](../../technika/inzulinove-statistiky-ui.md#calc-statistics-local-dose-view) — místní načtení dávek při otevření stránky statistik (modul 6, případy 4–5; modul 8, případy 13–14).
- [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state) — místní výběr dávek z DAO, který stránka statistik při otevření volá (modul 6, případy 4–5; modul 8, případy 13–14).
- [CALC-STATISTICS-GRAPH-ADAPTERS](../../technika/inzulinove-statistiky-ui.md#calc-statistics-graph-adapters) — vykreslení grafu TIR po dnech při načtených datech (modul 8, případ 14).
- [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md#payload) — pole payloadu provozního tepu a vynechání neznámé hodnoty (modul 9, případy 1–2).
- [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md#casova-brana) — otisk stavu pro změnovou cestu provozního tepu (modul 9, případ 3).
- [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy) — tříhodnotová cache oprávnění a oddělení od stavu Nerušit (modul 9, případy 4–17; modul 10, případy 1–5).
- [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions) — převod udělených oprávnění Health Connect na stav, včetně neznámého výsledku při chybě dotazu (modul 9, případy 4–6, 11–13 a 15–16).

Ostatní případy (nepovinnost kroků, záložní seznam zdrojů, meze a ukládání tlaku, offline smazání senzoru, klíč odečtu ze zásob, přesné budíky, lokalizace, služba statistik a textové kontroly zdroje) vlastní CALC vazbu nemají; u každého je důvod uvedený. Vazby jsou strojově zkontrolované proti volanému produkčnímu kódu: karta, jejíž symbol případ nebo jím volaný helper jmenuje, je navázaná vždy; nepřímé vazby (stránka nebo služba volá kód karty) mají v evidenci důvod. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `wizard_v2_thresholds_unit_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_thresholds_unit_test.dart`

Případy vykreslí krok [`ThresholdsStep`](../mobile/pruvodce-cile-a-trendove-prahy.md#symbol-2e21362253e7a9db) přes lokální funkci [`main.host`](#symbol-8726e6b98255e7df) nad skutečným [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf); jednotku přepínají přes [`WizardCubit.setGlucoseUnit`](../mobile/pruvodce-sdileny-cubit.md#symbol-6183223ee873a609). Hlavička souboru (ř. 1–17) popisuje nález s prahy natvrdo v mmol/l a vyjmenovává 4 hlídané body; odpovídají případům 1.1–1.4. Nastavení je atrapa ze sdíleného helperu mimo modul, profil a nastavení aplikace jsou atrapy modulu.

### Dohledatelné test cases

<a id="symbol-c82ed4d03c7e76da"></a>
#### 1.1 Uživatel s mmol/l vidí prahy v mmol/l

**ID:** `SYMBOL-c82ed4d03c7e76da` · **Volání `testWidgets`:** ř. 78 · **Callback:** `78–89` · **Zmrazený rozsah (historie):** `78–88` · **Původní název:** `mmol/L uživatel vidí mmol/L`

**Příprava:** Výchozí stav cubitu ze `setUp` (jednotka se nemění); [`main.host`](#symbol-8726e6b98255e7df) vykreslí krok prahů v češtině.

**Požadovaný assert contract:** Text `6,5 mmol/L` i `4,5 mmol/L` je zobrazen právě jednou a žádný text neobsahuje `mg/dL`.

**Meze:** Výchozí prahy test nenastavuje, bere je z výchozího stavu cubitu; desetinná čárka je podle komentáře jen zobrazení. Vazba: zobrazení v mmol/l nic nepřevádí; případ ověřuje jen texty kroku.

<a id="symbol-2ad70eaaeff4214a"></a>
#### 1.2 Uživatel s mg/dl vidí prahy v mg/dl, ne v cizí jednotce

**ID:** `SYMBOL-2ad70eaaeff4214a` · **Volání `testWidgets`:** ř. 91 · **Callback:** `91–106` · **Zmrazený rozsah (historie):** `90–103` · **Původní název:** `mg/dL uživatel vidí mg/dL, ne cizí jednotku`

**Příprava:** `setGlucoseUnit('mg/dL')` na cubitu, potom [`main.host`](#symbol-8726e6b98255e7df).

**Požadovaný assert contract:** Text `117 mg/dL` i `81 mg/dL` je zobrazen právě jednou; texty `6.5 mmol/L`, `4.5 mmol/L`, `6,5 mmol/L` ani `4,5 mmol/L` nejsou nalezeny.

**Meze:** Převodní faktor 18 je jen v komentáři; test porovnává hotové texty, ne výpočet. Vazba: [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md).

<a id="symbol-b49794897aae113a"></a>
#### 1.3 Posun posuvníku v mg/dl uloží práh v mmol/l

**ID:** `SYMBOL-b49794897aae113a` · **Volání `testWidgets`:** ř. 108 · **Callback:** `108–132` · **Zmrazený rozsah (historie):** `105–129` · **Původní název:** `posun v mg/dL uloží KANONICKOU mmol/L`

**Příprava:** Jednotka `mg/dL`, [`main.host`](#symbol-8726e6b98255e7df); krok má 2 posuvníky (`Slider`) a první se táhne o 1000 px doprava.

**Požadovaný assert contract:** Zobrazí se `216 mg/dL` právě jednou; `alertRisingThreshold` ve stavu cubitu je 12,0 mmol/l s tolerancí 0,05; hodnoty zachycené z `setAlertRisingThreshold` na atrapě nastavení nejsou prázdné a žádná nepřesahuje 20.

**Meze:** Že jde o maximum posuvníku a o práh stoupání, je komentář. Mez 20 jen odliší mmol/l od mg/dl; přesnou uloženou hodnotu test nekontroluje. Vazba: [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md).

<a id="symbol-056fcb66feb2cd63"></a>
#### 1.4 Krok prahů je nepovinný

**ID:** `SYMBOL-056fcb66feb2cd63` · **Volání `test`:** ř. 134 · **Callback:** `134–136` · **Zmrazený rozsah (historie):** `131–133` · **Původní název:** `krok je nepovinný → smí se z něj „Dokončit teď"`

**Příprava:** Konstantní `ThresholdsStep()` bez vykreslení.

**Požadovaný assert contract:** Vlastnost `optional` je `true`.

**Meze:** Že se z kroku smí průvodce dokončit („Dokončit teď“), test neověřuje; čte jen příznak. Vazba: příznak nepovinného kroku není výpočet; případ jen čte vlastnost kroku.

### Vlastní pomocné definice a registrace

<a id="symbol-7953fb227201d26e"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-7953fb227201d26e` · **Umístění:** `33` · **Role:** atrapa nebo třída na oko

Atrapa `AppSettingsNotifier` z mocktail bez vlastních členů; `setUp` na ní stubuje `setLocale`. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-301c91deca73f275).

<a id="symbol-57681f20124efa0a"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-57681f20124efa0a` · **Umístění:** `35` · **Role:** atrapa nebo třída na oko

Atrapa `ProfileRepository` z mocktail bez vlastních členů; `setUp` na ní stubuje `getProfile` (vrací `null`) a `updateProfile` (vrací prázdnou mapu). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-301c91deca73f275).

<a id="symbol-52ef575af92de609"></a>
#### `main`

**ID:** `SYMBOL-52ef575af92de609` · **Umístění:** `37–137` · **Zmrazený rozsah (historie):** `37–134` · **Role:** registrační kořen

Registrační kořen; inicializuje testovací binding a drží pozdě inicializované `settings` a `cubit`. Lokální `void main()` registruje `setUp`, `tearDown` a 4 případy na nejvyšší úrovni a definuje lokální funkci [`main.host`](#symbol-8726e6b98255e7df); volajícím je testovací framework.

<a id="symbol-301c91deca73f275"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-301c91deca73f275` · **Volání:** ř. 43 · **Umístění:** `43–58` · **Role:** registrační kořen

Před každým případem vynuluje SharedPreferences, vytvoří atrapu nastavení `createMockUserSettingsService()` (sdílený helper mimo modul), atrapy [`_MockAppSettingsNotifier`](#symbol-7953fb227201d26e) a [`_MockProfileRepository`](#symbol-57681f20124efa0a) se stuby a sestaví `WizardCubit` s nimi a s `LibreLinkUpService()`.

<a id="symbol-af825d6b2ea6ef1c"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-af825d6b2ea6ef1c` · **Volání:** ř. 60 · **Umístění:** `60` · **Role:** registrační kořen

Po každém případu zavře cubit (`cubit.close()`).

<a id="symbol-8726e6b98255e7df"></a>
#### `main.host`

**ID:** `SYMBOL-8726e6b98255e7df` · **Umístění:** `62–76` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-52ef575af92de609)

Lokální funkce `main`: `MaterialApp` v češtině s lokalizacemi, `BlocProvider` s cubitem a krok `ThresholdsStep` vykreslený přes `Builder` v posuvném `Scaffold`. Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 1.1, 1.2, 1.3).

## Modul 2: `wizard_v2_wearables_logic_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_wearables_logic_test.dart`

Případy volají čistou logiku kroku hodinek a prstenů bez widgetů, sítě a prefs: [`WearablesStepLogic.changesToSend`](../mobile/pruvodce-nositelnosti.md) přes funkci [`_send`](#symbol-b1538dcbf2d82110), [`WearablesStepLogic.desiredIntent`](../mobile/pruvodce-nositelnosti.md), [`WearablesStepLogic.isChecked`](../mobile/pruvodce-nositelnosti.md), [`WearablesStepLogic.rowsFromServer`](../mobile/pruvodce-nositelnosti.md) a [`WearablesStepLogic.fallbackRows`](../mobile/pruvodce-nositelnosti.md); seznam ze serveru skládá [`DataSource.listFromResponse`](../mobile/zdroje-klient.md#symbol-8874a14ac7ef546f) a stavy jsou [`WearableIntent`](../mobile/zdroje-cache-a-karty.md#symbol-4e1c3f8c5cc2d938). Hlavička (ř. 1–10) uvádí audit F2 a pravidlo posílat jen to, co uživatel opravdu změnil. Klíče zdrojů jsou konstanty modulu `garmin`, `oura` a `health_connect`.

### Dohledatelné test cases

<a id="symbol-8b8c74e955ad1291"></a>
#### 2.1 Bez dotyku se neposílá nic, ani při prázdné výchozí mapě

**ID:** `SYMBOL-8b8c74e955ad1291` · **Volání `test`:** ř. 39 · **Callback:** `39–53` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `bez dotyku se ⛔ neposílá nic (ani při prázdné cache)`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) s `touched: false`: jednou s prázdnou výchozí mapou i výběrem, podruhé s výchozím Garmin `use`, Oura `pause` a zaškrtnutým Garminem i Ourou.

**Požadovaný assert contract:** Výsledkem je pokaždé prázdná mapa.

**Meze:** Cache z názvu test modeluje jen prázdnou výchozí mapou; žádnou cache neotevírá. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-53938da74e343c20"></a>
#### 2.2 Nic nezaškrtnuto, bez „Nic z toho“ a bez dotyku znamená nic

**ID:** `SYMBOL-53938da74e343c20` · **Volání `test`:** ř. 55 · **Callback:** `55–61` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `nic nezaškrtnuto + bez „Nic z toho" + bez dotyku ⇒ nic`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) s prázdnou výchozí mapou, bez zaškrtnutí, `none` výchozí `false` a `touched: false`.

**Požadovaný assert contract:** Prázdná mapa.

**Meze:** Volání je stejné jako první volání případu 2.1; rozlišení `null` a `dont_use` na serveru je jen komentář. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-c0c8743d0622a00e"></a>
#### 2.3 `pause` zůstane `pause`, když s ním uživatel nehne

**ID:** `SYMBOL-c0c8743d0622a00e` · **Volání `test`:** ř. 63 · **Callback:** `63–73` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `🔴 pause zůstane pause, když s ním uživatel nehne`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) s výchozím Garmin `use` a Oura `pause`, zaškrtnutými Garminem, Ourou i Health Connect a `touched` výchozím `true`.

**Požadovaný assert contract:** Výstup je přesně `{health_connect: use}`; klíče Oura ani Garmin v něm nejsou.

**Meze:** Hub a jeho uložený stav se nespouštějí; výchozí mapa je literál testu. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-3b4412029b0427f5"></a>
#### 2.4 Zaškrtnutý řádek s výchozím `pause` zůstane `pause` a nic se nepošle

**ID:** `SYMBOL-3b4412029b0427f5` · **Volání `test`:** ř. 75 · **Callback:** `75–101` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `pause: odškrtnout a znovu zaškrtnout ⇒ pořád pause ⇒ nic`

**Příprava:** `desiredIntent` s výchozím `WearableIntent.pause`, zaškrtnuto, bez „Nic z toho“; potom [`_send`](#symbol-b1538dcbf2d82110) jen nad klíčem Oura s výchozím `pause` a zaškrtnutou Ourou.

**Požadovaný assert contract:** `desiredIntent` vrátí `WearableIntent.pause` a [`_send`](#symbol-b1538dcbf2d82110) prázdnou mapu.

**Meze:** Komentář ř. 85–92 vysvětluje, proč případ omezuje klíče jen na Ouru. Sled odškrtnutí a nového zaškrtnutí z názvu se neprovádí, předává se jen výsledný výběr. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-44701a30851178ae"></a>
#### 2.5 `pause` se přepíše jen výslovným odškrtnutím

**ID:** `SYMBOL-44701a30851178ae` · **Volání `test`:** ř. 103 · **Callback:** `103–113` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `pause se přepíše JEN výslovným odškrtnutím`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) jen nad klíčem Oura s výchozím `pause` a bez zaškrtnutí (`touched` výchozí `true`).

**Požadovaný assert contract:** Výstup je přesně `{oura: dont_use}`.

**Meze:** Výslovné odškrtnutí test modeluje prázdným výběrem s dotykem; jiné klíče se nezkoušejí. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-e88561b51e158ad5"></a>
#### 2.6 `use` po odškrtnutí a zaškrtnutí odpovídá výchozímu stavu a nic se nepošle

**ID:** `SYMBOL-e88561b51e158ad5` · **Volání `test`:** ř. 115 · **Callback:** `115–125` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `use → odškrtnout → zaškrtnout ⇒ stejné jako výchozí ⇒ nic`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) jen nad Garminem s výchozím `use` a zaškrtnutým Garminem.

**Požadovaný assert contract:** Prázdná mapa.

**Meze:** Sled odškrtnutí a zaškrtnutí z názvu se neprovádí; předává se jen výsledný stav. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-efece35890fc38b2"></a>
#### 2.7 Server už má všude `dont_use` a „Nic z toho“ nic nepošle

**ID:** `SYMBOL-efece35890fc38b2` · **Volání `test`:** ř. 127 · **Callback:** `127–136` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `server už má vše dont_use a uživatel klepne „Nic z toho" ⇒ nic`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) s výchozí mapou, kde jsou Garmin, Oura i Health Connect `dont_use`, s prázdným výběrem a `none: true`.

**Požadovaný assert contract:** Prázdná mapa.

**Meze:** Klepnutí na „Nic z toho“ je modelováno jen parametrem `none`. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-db8cdd3ccb2bf549"></a>
#### 2.8 „Nic z toho“ dá `dont_use` tam, kde ještě není

**ID:** `SYMBOL-db8cdd3ccb2bf549` · **Volání `test`:** ř. 138 · **Callback:** `138–145` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `„Nic z toho" ⇒ dont_use u všech, kde to ještě není`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) s výchozím Garmin `use`, Oura `pause` a Health Connect `dont_use`, s prázdným výběrem a `none: true`.

**Požadovaný assert contract:** Výstup je přesně `{garmin: dont_use, oura: dont_use}`.

**Meze:** Health Connect, který už `dont_use` má, ve výstupu není. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-3082b5cc6e9a92f9"></a>
#### 2.9 Nový uživatel zaškrtne Garmin a ostatní dostanou `dont_use`

**ID:** `SYMBOL-3082b5cc6e9a92f9` · **Volání `test`:** ř. 147 · **Callback:** `147–156` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `čerstvý uživatel (vše null) zaškrtne Garmin ⇒ ostatní dont_use`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) s prázdnou výchozí mapou a zaškrtnutým Garminem (`touched` výchozí `true`).

**Požadovaný assert contract:** Výstup je přesně `{garmin: use, oura: dont_use, health_connect: dont_use}`.

**Meze:** Pravidlo „nezaškrtnuté = nemám“ je podle komentáře stávající sémantika kroku. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-d6002989fda66ee6"></a>
#### 2.10 Rozdíl se počítá jen přes nabízené řádky (iOS bez Health Connect)

**ID:** `SYMBOL-d6002989fda66ee6` · **Volání `test`:** ř. 158 · **Callback:** `158–166` · **Skupina:** [`main.@group:1`](#symbol-04ac81e558b5dff4) · **Původní název:** `rozdíl jen přes nabízené řádky (iOS bez Health Connect)`

**Příprava:** [`_send`](#symbol-b1538dcbf2d82110) s prázdnou výchozí mapou, zaškrtnutým Garminem a nabízenými klíči jen `garmin` a `oura`.

**Požadovaný assert contract:** Výstup nemá klíč `health_connect`.

**Meze:** Platforma iOS se nesimuluje, jde jen o výčet nabízených klíčů; ostatní klíče výstupu se nekontrolují. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-dffde09938cac2e2"></a>
#### 2.11 `use` a `pause` jsou zaškrtnuté, `dont_use` a `null` ne

**ID:** `SYMBOL-dffde09938cac2e2` · **Volání `test`:** ř. 170 · **Callback:** `170–175` · **Skupina:** [`main.@group:2`](#symbol-80cccee6f44610ec) · **Původní název:** `use i pause ⇒ zaškrtnuto; dont_use i null ⇒ ne`

**Příprava:** `isChecked` pro `WearableIntent.use`, `WearableIntent.pause`, `WearableIntent.dontUse` a `null`.

**Požadovaný assert contract:** `true` pro `use` a `pause`, `false` pro `dontUse` a `null`.

**Meze:** Jen mapování stavu na zaškrtnutí; předvyplnění obrazovky se nevykresluje. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-dcb05f0cfa784ab4"></a>
#### 2.12 Pořadí, popisky i neznámý zdroj se přebírají ze serveru

**ID:** `SYMBOL-dcb05f0cfa784ab4` · **Volání `test`:** ř. 191 · **Callback:** `191–197` · **Skupina:** [`main.@group:3`](#symbol-e75cc0f4e70ffbad) · **Původní název:** `pořadí, popisky i neznámý zdroj se přebírají ze serveru`

**Příprava:** [`main.@group:3.serverList`](#symbol-6b5ea3b7800a61ce) a `rowsFromServer` s `isAndroid: true`.

**Požadovaný assert contract:** Klíče řádků jsou v pořadí `oura`, `garmin`, `health_connect`, `whoop`; první popisek je `Oura Ring`, poslední `Whoop`.

**Meze:** Zahození duplicitní Oury plyne jen z výsledného seznamu klíčů; záměry ze serveru se nekontrolují. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-a1e394a5eb2ca4a4"></a>
#### 2.13 Na iOS se Health Connect nenabízí

**ID:** `SYMBOL-a1e394a5eb2ca4a4` · **Volání `test`:** ř. 199 · **Callback:** `199–206` · **Skupina:** [`main.@group:3`](#symbol-e75cc0f4e70ffbad) · **Původní název:** `na iOS se Health Connect nenabízí`

**Příprava:** [`main.@group:3.serverList`](#symbol-6b5ea3b7800a61ce) a `rowsFromServer` s `isAndroid: false`.

**Požadovaný assert contract:** Klíče řádků neobsahují `health_connect` a obsahují `whoop`.

**Meze:** Platforma se volí jen parametrem. Vazba: [CALC-WIZARD-WEARABLE-INTENT-DIFF](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-88fb27ba102ce1a7"></a>
#### 2.14 Záložní seznam při selhání GET obsahuje jen známé klíče, Health Connect jen na Androidu

**ID:** `SYMBOL-88fb27ba102ce1a7` · **Volání `test`:** ř. 208 · **Callback:** `208–221` · **Skupina:** [`main.@group:3`](#symbol-e75cc0f4e70ffbad) · **Původní název:** `záloha (GET selhal) = jen tři známé klíče, HC jen na Androidu`

**Příprava:** `fallbackRows` s `isAndroid: true` a `isAndroid: false`.

**Požadovaný assert contract:** Pro Android klíče `garmin`, `oura`, `health_connect` v tomto pořadí, jinak `garmin`, `oura`.

**Meze:** Selhání GET se nesimuluje; volá se přímo záložní seznam. Vazba: záložní seznam řádků není součástí karty výběru změn; případ ověřuje jen pevný výčet.

<a id="symbol-59442f46b670f171"></a>
#### 2.15 Krok hodinek a prstenů je nepovinný

**ID:** `SYMBOL-59442f46b670f171` · **Volání `test`:** ř. 223 · **Callback:** `223–225` · **Skupina:** [`main.@group:3`](#symbol-e75cc0f4e70ffbad) · **Původní název:** `krok je nepovinný → smí se z něj „Dokončit teď"`

**Příprava:** Konstantní `WearablesStep()` bez vykreslení.

**Požadovaný assert contract:** Vlastnost `optional` je `true`.

**Meze:** Že se z kroku smí průvodce dokončit („Dokončit teď“), test neověřuje. Vazba: příznak nepovinného kroku není výpočet; případ jen čte vlastnost kroku.

### Vlastní pomocné definice a registrace

<a id="symbol-b1538dcbf2d82110"></a>
#### `_send`

**ID:** `SYMBOL-b1538dcbf2d82110` · **Umístění:** `22–35` · **Role:** pomocná definice

Obal `WearablesStepLogic.changesToSend` s pojmenovanými parametry `baseline`, `checked`, `none` (výchozí `false`), `touched` (výchozí `true`) a `keys` (výchozí konstanta `_keys` s Garminem, Ourou a Health Connect). Podle výskytu jména ve zdroji ho používá 10 z 15 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10).

<a id="symbol-90c4b8aa12811368"></a>
#### `main`

**ID:** `SYMBOL-90c4b8aa12811368` · **Umístění:** `37–227` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-04ac81e558b5dff4"></a>
#### `main.@group:1`

**ID:** `SYMBOL-04ac81e558b5dff4` · **Volání:** ř. 38 · **Umístění:** `38–167` · **Role:** registrační kořen

Skupina `W-3 — posílá se jen rozdíl proti výchozímu stavu` registruje 10 případů (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10).

<a id="symbol-80cccee6f44610ec"></a>
#### `main.@group:2`

**ID:** `SYMBOL-80cccee6f44610ec` · **Volání:** ř. 169 · **Umístění:** `169–176` · **Role:** registrační kořen

Skupina `předvyplnění — co je zaškrtnuté` registruje 1 případ (č. 2.11).

<a id="symbol-e75cc0f4e70ffbad"></a>
#### `main.@group:3`

**ID:** `SYMBOL-e75cc0f4e70ffbad` · **Volání:** ř. 178 · **Umístění:** `178–226` · **Role:** registrační kořen

Skupina `N-6 — seznam zdrojů ze serveru` registruje 4 případy (č. 2.12, 2.13, 2.14, 2.15) a definuje lokální funkci [`main.@group:3.serverList`](#symbol-6b5ea3b7800a61ce).

<a id="symbol-6b5ea3b7800a61ce"></a>
#### `main.@group:3.serverList`

**ID:** `SYMBOL-6b5ea3b7800a61ce` · **Umístění:** `179–189` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-e75cc0f4e70ffbad)

Lokální funkce skupiny: `DataSource.listFromResponse` nad pevnou odpovědí se zdroji `oura` (záměr `pause`), `garmin` (záměr `null`), `health_connect`, neznámým `whoop` a duplicitní `oura`. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 2.12, 2.13).

## Modul 3: `zdravotni_zaznamy_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/presentation/zdravotni_zaznamy_2026_09_2x_test.dart`

Hlavička (ř. 1–11) vyjmenovává 7 oblastí auditu V4-G a každé odpovídá 1 skupina: čas léčby hypa bez data (M52) přes [`casLecbyZVolby`](../mobile/dialog-lecby-hypo.md#symbol-bfdcbd5e67762fa7), meze léčby (M53) přes [`chybaPoctuKusuLecby`](../mobile/dialog-lecby-hypo.md#symbol-0d0616d5493df726), [`chybaGramuLecby`](../mobile/dialog-lecby-hypo.md#symbol-ecb1153473484087) a dialog [`RescueDialog`](../mobile/dialog-lecby-hypo.md#symbol-495437e5eb690140), meze tlaku (CUI02) přes [`chybaMereniTlaku`](../mobile/tlak-formular.md#symbol-b49d4bf2e9878fb8), opakované uložení tlaku (CUI01) na [`BloodPressureEntryPage`](../mobile/tlak-formular.md#symbol-bd806dcf2b51f6ee), meze laboratoře podle jednotky (HR03) přes [`mezeNeplatiProJednotku`](../mobile/laboratore-obrazovka.md#symbol-a4f2c4cb825afdc6), offline smazání senzoru (HR05) přes [`SensorSessionService`](../mobile/senzorove-relace-sluzba.md#symbol-9e525ab17a57b588) a odečet ze zásob s klíčem idempotence (HR07) přes [`klicOdectuSenzoru`](../mobile/senzorove-relace-ui.md#symbol-de24b16089b6c522) a [`askSensorSupplyDeduction`](../mobile/senzorove-relace-ui.md#symbol-465fa0931fc1707f). Databáze je v paměti (`NativeDatabase.memory()`), služby se registrují v `GetIt` a síť nahrazují atrapy modulu. Poznámky „Dnes“ v případech popisují stav před opravou.

### Dohledatelné test cases

<a id="symbol-4df3049f547a09da"></a>
#### 3.1 Zadání 23:55 krátce po půlnoci znamená včerejší večer

**ID:** `SYMBOL-4df3049f547a09da` · **Volání `test`:** ř. 86 · **Callback:** `86–91` · **Skupina:** [`main.@group:1`](#symbol-70bd49e53fa3541a) · **Původní název:** `⭐ 00:05 zadáno 23:55 ⇒ včera 23:55`

**Příprava:** „Teď“ je 26. 9. 2026 0:05, zvolený čas 23:55.

**Požadovaný assert contract:** `casLecbyZVolby` vrátí 25. 9. 2026 23:55.

**Meze:** Komentář o dřívějším výsledku v budoucnosti je historická poznámka. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input).

<a id="symbol-becb2b45f0fce6b3"></a>
#### 3.2 Zadání 0:01 krátce po půlnoci zůstává dnes

**ID:** `SYMBOL-becb2b45f0fce6b3` · **Volání `test`:** ř. 93 · **Callback:** `93–99` · **Skupina:** [`main.@group:1`](#symbol-70bd49e53fa3541a) · **Původní název:** `00:05 zadáno 00:01 ⇒ dnes`

**Příprava:** „Teď“ je 26. 9. 2026 0:05, zvolený čas 0:01.

**Požadovaný assert contract:** `casLecbyZVolby` vrátí 26. 9. 2026 0:01.

**Meze:** Jen čas před „teď“. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input).

<a id="symbol-86005368e1769368"></a>
#### 3.3 Tolerance 2 minut: o 2 minuty později ještě dnes, o 3 už včera

**ID:** `SYMBOL-86005368e1769368` · **Volání `test`:** ř. 101 · **Callback:** `101–111` · **Skupina:** [`main.@group:1`](#symbol-70bd49e53fa3541a) · **Původní název:** `tolerance 2 min: +2 min ještě dnes, +3 min už včera`

**Příprava:** „Teď“ je 26. 9. 2026 10:00:30, zvolené časy 10:02 a 10:03.

**Požadovaný assert contract:** 10:02 zůstane 26. 9. 2026, 10:03 dá 25. 9. 2026.

**Meze:** „Teď“ obsahuje 30 s; +2 a +3 min z názvu se počítají od celé minuty 10:00. Hranici „teď + 2 min“ uvádí hlavička modulu. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input).

<a id="symbol-7317c567ee94b0f4"></a>
#### 3.4 Přes hranici měsíce: 1. 10. v 0:05 a čas 23:55 dá 30. 9.

**ID:** `SYMBOL-7317c567ee94b0f4` · **Volání `test`:** ř. 113 · **Callback:** `113–119` · **Skupina:** [`main.@group:1`](#symbol-70bd49e53fa3541a) · **Původní název:** `přes hranici měsíce: 1. 10. 00:05, 23:55 ⇒ 30. 9.`

**Příprava:** „Teď“ je 1. 10. 2026 0:05, zvolený čas 23:55.

**Požadovaný assert contract:** `casLecbyZVolby` vrátí 30. 9. 2026 23:55.

**Meze:** Jen přechod měsíce, ne roku. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input).

<a id="symbol-a18d1236f3f606ec"></a>
#### 3.5 Dialog dál ukládá `createdAtLocal` jako „teď“ a čas léčby počítá z volby

**ID:** `SYMBOL-a18d1236f3f606ec` · **Volání `test`:** ř. 121 · **Callback:** `121–126` · **Skupina:** [`main.@group:1`](#symbol-70bd49e53fa3541a) · **Původní název:** `⛔ kontrakt V4-F1: createdAtLocal zůstává „teď" (klíč idempotence)`

**Příprava:** Čte text souboru `lib/presentation/widgets/rescue_dialog.dart` (relativně k pracovnímu adresáři testu).

**Požadovaný assert contract:** Text obsahuje `createdAtLocal: now,` a `casLecbyZVolby(DateTime.now(), _selectedTime)`.

**Meze:** Textová kontrola zdroje, ne běh dialogu; soubor se zde nečetl. Klíč idempotence je zdůvodnění z názvu. Vazba: textová kontrola zdrojového souboru dialogu; výpočet času se nevolá.

<a id="symbol-0e711e90f5049914"></a>
#### 3.6 Meze počtu kusů léčby

**ID:** `SYMBOL-0e711e90f5049914` · **Volání `test`:** ř. 133 · **Callback:** `133–142` · **Skupina:** [`main.@group:2`](#symbol-4e1ee50e7b1c64e4) · **Původní název:** `počet kusů`

**Příprava:** Česká lokalizace `cs` z `lookupAppLocalizations` (registrace skupiny); `chybaPoctuKusuLecby` pro texty `4`, `0,5`, `100`, `150`, `0`, `-2`, `abc` a prázdný.

**Požadovaný assert contract:** Bez chyby (`null`) pro 4, 0,5 a 100 ks; chyba pro 150 a 0 ks, `-2`, `abc` a prázdný text.

**Meze:** Hlášky se neporovnávají, jen přítomnost chyby; shodu s mezemi serveru uvádí jen název skupiny. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input).

<a id="symbol-8d635e712ff547e8"></a>
#### 3.7 Meze gramů u mimořádně jiné léčby

**ID:** `SYMBOL-8d635e712ff547e8` · **Volání `test`:** ř. 144 · **Callback:** `144–152` · **Skupina:** [`main.@group:2`](#symbol-4e1ee50e7b1c64e4) · **Původní název:** `gramy („mimořádně jiná léčba")`

**Příprava:** `chybaGramuLecby` s lokalizací `cs` pro prázdný text, `15,5`, `0`, `999`, `-10`, `1000` a `abc`.

**Požadovaný assert contract:** Bez chyby prázdný text (gramy neznámé), 15,5, 0 a 999 g; chyba pro `-10`, 1000 g a `abc`.

**Meze:** Hlášky se neporovnávají. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input).

<a id="symbol-55f97a9fad76efc8"></a>
#### 3.8 Nečíselné gramy: chyba u pole a nic se neuloží

**ID:** `SYMBOL-55f97a9fad76efc8` · **Volání `testWidgets`:** ř. 213 · **Callback:** `214–223` · **Skupina:** [`main.@group:2.@group:1`](#symbol-2b78e43bc4ab6ff4) · **Původní název:** `⭐ nečíselné gramy ⇒ chyba u pole, nic se neuloží`

**Příprava:** Ze `setUp` skupiny databáze v paměti a katalog s glukózovými tabletami; [`_lokalizovane`](#symbol-998f1b1910ade0bf) s `RescueDialog(cgmValue: 3.2)` (glykémie 3,2 mmol/l) a [`main.@group:2.@group:1.vyplnitGramyAUlozit`](#symbol-bcc31240c304f9b4) s textem `abc`.

**Požadovaný assert contract:** [`main.@group:2.@group:1.pocet`](#symbol-4ba9d3550ad4430f) vrátí 0 záznamů a hláška `kNeplatneCisloHlaska` je zobrazena právě jednou.

**Meze:** Komentář „Dnes“ popisuje stav před opravou; odeslání na server se nekontroluje. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection).

<a id="symbol-7b0c657cc5585bfd"></a>
#### 3.9 1000 g: nic se neuloží

**ID:** `SYMBOL-7b0c657cc5585bfd` · **Volání `testWidgets`:** ř. 225 · **Callback:** `226–233` · **Skupina:** [`main.@group:2.@group:1`](#symbol-2b78e43bc4ab6ff4) · **Původní název:** `⭐ 1000 g ⇒ nic se neuloží (server by 422 navždy)`

**Příprava:** [`_lokalizovane`](#symbol-998f1b1910ade0bf) s `RescueDialog(cgmValue: 3.2)` a [`main.@group:2.@group:1.vyplnitGramyAUlozit`](#symbol-bcc31240c304f9b4) s textem `1000`.

**Požadovaný assert contract:** [`main.@group:2.@group:1.pocet`](#symbol-4ba9d3550ad4430f) vrátí 0 záznamů.

**Meze:** Odmítnutí serverem (422) je jen v názvu; hláška u pole se nekontroluje. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection).

<a id="symbol-91778f8ec04292ad"></a>
#### 3.10 Platné gramy se uloží

**ID:** `SYMBOL-91778f8ec04292ad` · **Volání `testWidgets`:** ř. 235 · **Callback:** `235–242` · **Skupina:** [`main.@group:2.@group:1`](#symbol-2b78e43bc4ab6ff4) · **Původní název:** `platné gramy se uloží (regrese)`

**Příprava:** [`_lokalizovane`](#symbol-998f1b1910ade0bf) s `RescueDialog(cgmValue: 3.2)` a [`main.@group:2.@group:1.vyplnitGramyAUlozit`](#symbol-bcc31240c304f9b4) s textem `18`.

**Požadovaný assert contract:** [`main.@group:2.@group:1.pocet`](#symbol-4ba9d3550ad4430f) vrátí 1 záznam.

**Meze:** Ukládá se jen místně; odeslání na server a uložené gramy se nekontrolují. Vazba: [CALC-RESCUE-DIALOG-INPUT](../../technika/dialog-lecby-hypo.md#calc-rescue-dialog-input), [CALC-RESCUE-LOCAL-SELECTION](../../medicina/lecba-hypo-ukladani.md#calc-rescue-local-selection).

<a id="symbol-8fb2358c88979c9f"></a>
#### 3.11 Tlak 79/50 mmHg se odmítne, 80/40 mmHg přijme

**ID:** `SYMBOL-8fb2358c88979c9f` · **Volání `test`:** ř. 251 · **Callback:** `251–260` · **Skupina:** [`main.@group:3`](#symbol-35031323be1e8250) · **Původní název:** `79/50 odmítnuto, 80/40 přijato`

**Příprava:** `chybaMereniTlaku` s lokalizací `cs` (registrace skupiny) pro systolický a diastolický tlak 79/50 a 80/40 mmHg.

**Požadovaný assert contract:** 79/50 vrátí chybu, 80/40 bez chyby.

**Meze:** Shoda s mezemi serveru je podle hlavičky a názvu skupiny; server se nevolá. Vazba: vstupní meze a ukládání formuláře tlaku nemají kartu CALC; karta klasifikace tlaku se tu nevolá.

<a id="symbol-5ee13d8295bbf37c"></a>
#### 3.12 Puls 221 nebo `abc` se odmítne, prázdný projde

**ID:** `SYMBOL-5ee13d8295bbf37c` · **Volání `test`:** ř. 262 · **Callback:** `262–294` · **Skupina:** [`main.@group:3`](#symbol-35031323be1e8250) · **Původní název:** `puls 221 / „abc" odmítnut, prázdný povolen`

**Příprava:** `chybaMereniTlaku` pro tlak 130/80 mmHg s pulsem `221`, `abc`, `72` a bez pulsu.

**Požadovaný assert contract:** Chyba pro puls 221 a `abc`; bez chyby pro puls 72 tepů za minutu a bez pulsu.

**Meze:** Dolní mez pulsu z hlavičky test nezkouší. Vazba: vstupní meze a ukládání formuláře tlaku nemají kartu CALC; karta klasifikace tlaku se tu nevolá.

<a id="symbol-6f4e18a94e2ec00e"></a>
#### 3.13 Diastolický 151, systolický 251, systolický nejvýš diastolický a poznámka 501 znaků se odmítnou

**ID:** `SYMBOL-6f4e18a94e2ec00e` · **Volání `test`:** ř. 296 · **Callback:** `296–318` · **Skupina:** [`main.@group:3`](#symbol-35031323be1e8250) · **Původní název:** `dia 151, sys 251, sys ≤ dia, poznámka 501 znaků`

**Příprava:** `chybaMereniTlaku` pro 200/151, 251/100 a 120/120 mmHg a pro 120/80 mmHg s poznámkou 501 znaků.

**Požadovaný assert contract:** Každá z těchto kombinací vrátí chybu.

**Meze:** Platná délka poznámky se nezkouší, jen 501 znaků. Vazba: vstupní meze a ukládání formuláře tlaku nemají kartu CALC; karta klasifikace tlaku se tu nevolá.

<a id="symbol-c4bac9cb9fb2f376"></a>
#### 3.14 Rychlé ťuknutí a hned další na Uložit dá 1 záznam tlaku

**ID:** `SYMBOL-c4bac9cb9fb2f376` · **Volání `testWidgets`:** ř. 360 · **Callback:** `360–370` · **Skupina:** [`main.@group:4`](#symbol-ab47eb90c2c4e6df) · **Původní název:** `⭐ dvě rychlá ťuknutí ⇒ 1 řádek`

**Příprava:** Ze `setUp` skupiny databáze v paměti a `BloodPressureDao`; [`_lokalizovane`](#symbol-998f1b1910ade0bf) s `BloodPressureEntryPage`, [`main.@group:4.vyplnit`](#symbol-09a8a6f2651a3a1d) 130/80 mmHg, posun na „Uložit měření“ a ťuknutí na tlačítko a hned znovu bez čekání.

**Požadovaný assert contract:** [`main.@group:4.pocet`](#symbol-0989a5103f955789) vrátí 1 záznam.

**Meze:** Komentář „Dnes“ popisuje stav před opravou; odeslání na server se nekontroluje. Vazba: vstupní meze a ukládání formuláře tlaku nemají kartu CALC; karta klasifikace tlaku se tu nevolá.

<a id="symbol-e3f86625f58ef8c1"></a>
#### 3.15 Tlak 79/50 mmHg se neuloží

**ID:** `SYMBOL-e3f86625f58ef8c1` · **Volání `testWidgets`:** ř. 372 · **Callback:** `372–381` · **Skupina:** [`main.@group:4`](#symbol-ab47eb90c2c4e6df) · **Původní název:** `⭐ 79/50 ⇒ nic se neuloží`

**Příprava:** [`_lokalizovane`](#symbol-998f1b1910ade0bf) s `BloodPressureEntryPage`, [`main.@group:4.vyplnit`](#symbol-09a8a6f2651a3a1d) 79/50 mmHg a ťuknutí na „Uložit měření“.

**Požadovaný assert contract:** [`main.@group:4.pocet`](#symbol-0989a5103f955789) vrátí 0 záznamů.

**Meze:** Komentář „Dnes“ popisuje dřívější stav; hláška se nekontroluje. Vazba: vstupní meze a ukládání formuláře tlaku nemají kartu CALC; karta klasifikace tlaku se tu nevolá.

<a id="symbol-b01e06ac198fd4ee"></a>
#### 3.16 Změna jednotky zruší referenční meze

**ID:** `SYMBOL-b01e06ac198fd4ee` · **Volání `test`:** ř. 386 · **Callback:** `386–389` · **Skupina:** [`main.@group:5`](#symbol-b19e548a96868ae3) · **Původní název:** `změna jednotky ⇒ meze pryč`

**Příprava:** `mezeNeplatiProJednotku` pro jednotky `mmol/mol` → `%` a `mmol/mol` → `mmol/mo`.

**Požadovaný assert contract:** Každé z volání vrátí `true`.

**Meze:** Jen porovnání jednotek; formulář se nevykresluje. Vazba: [CALC-LABS-REF-RANGE](../../medicina/laboratorni-meze.md).

<a id="symbol-189aeefa6f78eb2a"></a>
#### 3.17 Stejná jednotka (jiná velikost písmen, mezery) meze ponechá

**ID:** `SYMBOL-189aeefa6f78eb2a` · **Volání `test`:** ř. 391 · **Callback:** `391–394` · **Skupina:** [`main.@group:5`](#symbol-b19e548a96868ae3) · **Původní název:** `stejná jednotka (velikost písmen / mezery) ⇒ meze zůstanou`

**Příprava:** `mezeNeplatiProJednotku` pro `mmol/mol` → `MMOL/mol` s mezerou před i za a pro `null` → `%`.

**Požadovaný assert contract:** Každé z volání vrátí `false`.

**Meze:** Bez původní jednotky (`null`) meze zůstanou. Vazba: [CALC-LABS-REF-RANGE](../../medicina/laboratorni-meze.md).

<a id="symbol-de6e9614bd8c851d"></a>
#### 3.18 Formulář laboratoře volá kontrolu při změně jednotky

**ID:** `SYMBOL-de6e9614bd8c851d` · **Volání `test`:** ř. 396 · **Callback:** `396–401` · **Skupina:** [`main.@group:5`](#symbol-b19e548a96868ae3) · **Původní název:** `formulář volá kontrolu při změně jednotky`

**Příprava:** Čte text souboru `lib/presentation/pages/labs/labs_page.dart`.

**Požadovaný assert contract:** Text obsahuje `onChanged: _onUnitChanged,` a `_refLowCtrl.clear();`.

**Meze:** Že se kontrola volá při změně jednotky, plyne jen z textu; formulář se nevykresluje a soubor se zde nečetl. Vazba: textová kontrola zdrojového souboru formuláře; funkce mezí se nevolá.

<a id="symbol-aa358cac378b9415"></a>
#### 3.19 Offline smazání poslední session: po obnovení sítě 0 lokálně a DELETE zopakován

**ID:** `SYMBOL-aa358cac378b9415` · **Volání `test`:** ř. 435 · **Callback:** `436–464` · **Skupina:** [`main.@group:6`](#symbol-71802902651aa98b) · **Původní název:** `⭐ offline smazání poslední session ⇒ po obnovení sítě 0 lokálně, DELETE zopakován`

**Příprava:** Ze `setUp` skupiny atrapa API senzorů (serverová kopie) a `SensorSessionService`. Případ přidá senzor (start před 3 dny, 14 dní, typ `libre3`) a [`_dobehnout`](#symbol-4de3cfb4a5103170); `delete` pak hází [`main.@group:6.vypadek`](#symbol-d894242baf9ada0f), následuje `deleteSession` a znovu [`_dobehnout`](#symbol-4de3cfb4a5103170); potom `delete` uspěje a nastaví smazání na serveru a volá se `pullIfEmpty(force: true)` a `push(force: true)`.

**Požadovaný assert contract:** Po přidání má serverová kopie 1 záznam; po neúspěšném smazání je lokální seznam prázdný a čekající smazání obsahuje id senzoru; po obnovení `pullIfEmpty` vrátí 0, lokální seznam i čekající smazání jsou prázdné a `delete(id)` proběhl nejméně 2× (`greaterThanOrEqualTo(2)`).

**Meze:** Síť se nesimuluje, jen výjimka atrapy; komentář „Dnes“ popisuje stav před opravou. Vazba: mobilní služba senzorových relací nemá kartu CALC; serverové karty životnosti senzoru se nevolají.

<a id="symbol-579f79020e1c2203"></a>
#### 3.20 Server smazání stále nepotvrdil a pull session neobnoví

**ID:** `SYMBOL-579f79020e1c2203` · **Volání `test`:** ř. 466 · **Callback:** `467–481` · **Skupina:** [`main.@group:6`](#symbol-71802902651aa98b) · **Původní název:** `⭐ server DELETE pořád nepotvrdil ⇒ pull tombstonovanou session neobnoví`

**Příprava:** Senzor (start před 3 dny, 14 dní), [`_dobehnout`](#symbol-4de3cfb4a5103170), `delete` hází [`main.@group:6.vypadek`](#symbol-d894242baf9ada0f), `deleteSession`, [`_dobehnout`](#symbol-4de3cfb4a5103170) a `pullIfEmpty(force: true)` bez úspěšného smazání.

**Požadovaný assert contract:** `pullIfEmpty` vrátí 0, lokální seznam je prázdný a čekající smazání stále obsahuje id senzoru.

**Meze:** Serverová kopie session stále existuje (smazání na serveru není nastaveno); obnově brání jen čekající smazání. Vazba: mobilní služba senzorových relací nemá kartu CALC; serverové karty životnosti senzoru se nevolají.

<a id="symbol-d9d402e89aec6565"></a>
#### 3.21 Odpověď 404 znamená, že na serveru session už není, a čekající smazání se uklidí

**ID:** `SYMBOL-d9d402e89aec6565` · **Volání `test`:** ř. 483 · **Callback:** `483–502` · **Skupina:** [`main.@group:6`](#symbol-71802902651aa98b) · **Původní název:** `404 = na serveru už není ⇒ tombstone se uklidí`

**Příprava:** Senzor (start před 1 dnem, 14 dní), [`_dobehnout`](#symbol-4de3cfb4a5103170), `delete` hází `DioException` s odpovědí 404, `deleteSession` a [`_dobehnout`](#symbol-4de3cfb4a5103170).

**Požadovaný assert contract:** Čekající smazání je prázdné.

**Meze:** Lokální seznam se nekontroluje. Vazba: mobilní služba senzorových relací nemá kartu CALC; serverové karty životnosti senzoru se nevolají.

<a id="symbol-c74b785e80b5e22e"></a>
#### 3.22 Klíč odečtu je odvozený z výměny senzoru

**ID:** `SYMBOL-c74b785e80b5e22e` · **Volání `test`:** ř. 533 · **Callback:** `533–535` · **Skupina:** [`main.@group:7`](#symbol-54fe6bee14aee4fe) · **Původní název:** `klíč je odvozený z výměny (session)`

**Příprava:** `klicOdectuSenzoru('abc-1')`.

**Požadovaný assert contract:** Vrátí `sensor-supply:abc-1`.

**Meze:** Jen tvar klíče. Vazba: odvození klíče idempotence není výpočetní karta.

<a id="symbol-be1fc19dd09e761b"></a>
#### 3.23 Ztracená odpověď a opakování: opakovaný požadavek POST nese stejný klíč

**ID:** `SYMBOL-be1fc19dd09e761b` · **Volání `testWidgets`:** ř. 537 · **Callback:** `538–591` · **Skupina:** [`main.@group:7`](#symbol-54fe6bee14aee4fe) · **Původní název:** `⭐ ztracená odpověď + opakování ⇒ oba POSTy se STEJNÝM klíčem`

**Příprava:** Ze `setUp` skupiny atrapa `Dio`, jejíž `get` vrací zásobu senzorů (id 7, množství 3), a registrované `SuppliesRepository` a `SensorSessionService()`. V případu `post` zaznamenává hlavičku `Idempotency-Key`; první pokus hází `receiveTimeout`, další vrátí 200 s množstvím 2. Senzor se přidá v `runAsync` (start před 1 h, 14 dní), [`_lokalizovane`](#symbol-998f1b1910ade0bf) vykreslí prázdnou kotvu a v cyklu 2× se zavolá `askSensorSupplyDeduction` s ťuknutím na „Odečíst 1“.

**Požadovaný assert contract:** Zaznamenané jsou 2 klíče; první se rovná `klicOdectuSenzoru(session.id)` a druhý prvnímu.

**Meze:** Množství na serveru se nekontroluje, jen hlavičky požadavků; komentář „Dnes“ popisuje stav před opravou. Vazba: odečet ze zásob nemá mobilní kartu CALC; serverová karta výdrže zásob se nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-479bbc95db038f36"></a>
#### `_MockConnectivity`

**ID:** `SYMBOL-479bbc95db038f36` · **Umístění:** `46` · **Role:** atrapa nebo třída na oko

Atrapa `ConnectivityService` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 23 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@group:1.@setUp:1`](#symbol-f3250bea47eb1779).

<a id="symbol-0e62c3b9de635736"></a>
#### `_MockRescueItemsApi`

**ID:** `SYMBOL-0e62c3b9de635736` · **Umístění:** `48` · **Role:** atrapa nebo třída na oko

Atrapa `RescueItemsApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 23 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@group:1.@setUp:1`](#symbol-f3250bea47eb1779).

<a id="symbol-d38bf8a4f4a9f4a3"></a>
#### `_MockSensorApi`

**ID:** `SYMBOL-d38bf8a4f4a9f4a3` · **Umístění:** `50` · **Role:** atrapa nebo třída na oko

Atrapa `SensorSessionsApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 23 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:6`](#symbol-71802902651aa98b), [`main.@group:6.@setUp:1`](#symbol-a81cb327b36ac918).

<a id="symbol-25449745b1bc4f84"></a>
#### `_MockDio`

**ID:** `SYMBOL-25449745b1bc4f84` · **Umístění:** `52` · **Role:** atrapa nebo třída na oko

Atrapa `Dio` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 23 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:7`](#symbol-54fe6bee14aee4fe), [`main.@group:7.@setUp:1`](#symbol-96098172e791c464).

<a id="symbol-998f1b1910ade0bf"></a>
#### `_lokalizovane`

**ID:** `SYMBOL-998f1b1910ade0bf` · **Umístění:** `63–68` · **Role:** pomocná definice

`MaterialApp` v češtině s lokalizacemi a zadanou domovskou obrazovkou. Podle výskytu jména ve zdroji ho používá 6 z 23 případů modulu (č. 3.8, 3.9, 3.10, 3.14, 3.15, 3.23).

<a id="symbol-4de3cfb4a5103170"></a>
#### `_dobehnout`

**ID:** `SYMBOL-4de3cfb4a5103170` · **Umístění:** `70–74` · **Role:** pomocná definice

Nechá proběhnout čekající asynchronní práci: 20× `Future.delayed(Duration.zero)`. Podle výskytu jména ve zdroji ho používají 3 z 23 případů modulu (č. 3.19, 3.20, 3.21).

<a id="symbol-5b92cf30b24cd232"></a>
#### `main`

**ID:** `SYMBOL-5b92cf30b24cd232` · **Umístění:** `76–593` · **Role:** registrační kořen

Registrační kořen; inicializuje testovací binding a vypne varování drift o více databázích. Lokální `void main()` registruje `setUpAll` a 7 skupin; volajícím je testovací framework.

<a id="symbol-7f63a648ba199441"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-7f63a648ba199441` · **Volání:** ř. 80 · **Umístění:** `80–82` · **Role:** registrační kořen

Jednou před případy zaregistruje náhradní hodnotu `Options()` pro `any()`.

<a id="symbol-70bd49e53fa3541a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-70bd49e53fa3541a` · **Volání:** ř. 85 · **Umístění:** `85–127` · **Role:** registrační kořen

Skupina `M52 — čas léčby hypa bez data (Q20 A)` registruje 5 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5).

<a id="symbol-4e1ee50e7b1c64e4"></a>
#### `main.@group:2`

**ID:** `SYMBOL-4e1ee50e7b1c64e4` · **Volání:** ř. 130 · **Umístění:** `130–244` · **Role:** registrační kořen

Skupina `M53 — meze léčby hypa = meze serveru` registruje 2 případy (č. 3.6, 3.7). Při registraci získá lokalizaci `cs` z `lookupAppLocalizations` a obsahuje vnořenou skupinu [`main.@group:2.@group:1`](#symbol-2b78e43bc4ab6ff4).

<a id="symbol-2b78e43bc4ab6ff4"></a>
#### `main.@group:2.@group:1`

**ID:** `SYMBOL-2b78e43bc4ab6ff4` · **Volání:** ř. 154 · **Umístění:** `154–243` · **Role:** registrační kořen

Skupina `dialog` registruje `setUp`, `tearDown` a 3 případy (č. 3.8, 3.9, 3.10) a definuje lokální funkce [`main.@group:2.@group:1.pocet`](#symbol-4ba9d3550ad4430f), [`main.@group:2.@group:1.vyplnitGramyAUlozit`](#symbol-bcc31240c304f9b4).

<a id="symbol-f3250bea47eb1779"></a>
#### `main.@group:2.@group:1.@setUp:1`

**ID:** `SYMBOL-f3250bea47eb1779` · **Volání:** ř. 158 · **Umístění:** `158–185` · **Role:** registrační kořen

Před každým případem: prázdné SharedPreferences, databáze v paměti (`AppDatabase.forTesting`) a `RescueEventDao`, atrapa [`_MockRescueItemsApi`](#symbol-0e62c3b9de635736) s prázdným katalogem, offline atrapa [`_MockConnectivity`](#symbol-479bbc95db038f36), reset `GetIt` a registrace databáze, DAO, `AccountScope`, připojení, atrapy `SyncService` a `RescueCatalogService`; nakonec uloží do katalogu konstantu `_tablets` (glukózové tablety).

<a id="symbol-ca6c1842ee1de97b"></a>
#### `main.@group:2.@group:1.@tearDown:1`

**ID:** `SYMBOL-ca6c1842ee1de97b` · **Volání:** ř. 187 · **Umístění:** `187–190` · **Role:** registrační kořen

Po každém případu reset `GetIt` a zavření databáze.

<a id="symbol-4ba9d3550ad4430f"></a>
#### `main.@group:2.@group:1.pocet`

**ID:** `SYMBOL-4ba9d3550ad4430f` · **Umístění:** `192–196` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2.@group:1`](#symbol-2b78e43bc4ab6ff4)

Lokální funkce skupiny: počet záznamů léčby z `RescueEventDao.getByTimeRange` od 2 dnů zpět do 2 dnů dopředu od teď. Podle výskytu jména ve zdroji ho používají 3 z 23 případů modulu (č. 3.8, 3.9, 3.10).

<a id="symbol-bcc31240c304f9b4"></a>
#### `main.@group:2.@group:1.vyplnitGramyAUlozit`

**ID:** `SYMBOL-bcc31240c304f9b4` · **Umístění:** `198–211` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2.@group:1`](#symbol-2b78e43bc4ab6ff4)

Lokální funkce skupiny: ťukne na „Mimořádně jiná léčba“, vyplní pole „Sacharidů celkem (g)“ zadaným textem a ťukne na „Uložit“, vždy s posunem na viditelné místo a `pumpAndSettle`. Podle výskytu jména ve zdroji ho používají 3 z 23 případů modulu (č. 3.8, 3.9, 3.10).

<a id="symbol-35031323be1e8250"></a>
#### `main.@group:3`

**ID:** `SYMBOL-35031323be1e8250` · **Volání:** ř. 247 · **Umístění:** `247–319` · **Role:** registrační kořen

Skupina `CUI02 — meze měření tlaku = server BPCreate` registruje 3 případy (č. 3.11, 3.12, 3.13). Při registraci získá lokalizaci `cs` z `lookupAppLocalizations`.

<a id="symbol-ab47eb90c2c4e6df"></a>
#### `main.@group:4`

**ID:** `SYMBOL-ab47eb90c2c4e6df` · **Volání:** ř. 321 · **Umístění:** `321–382` · **Role:** registrační kořen

Skupina `CUI01 — dvojí ťuknutí na Uložit` registruje `setUp`, `tearDown` a 2 případy (č. 3.14, 3.15) a definuje lokální funkce [`main.@group:4.pocet`](#symbol-0989a5103f955789), [`main.@group:4.vyplnit`](#symbol-09a8a6f2651a3a1d).

<a id="symbol-8aeaa51eeafa89f3"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-8aeaa51eeafa89f3` · **Volání:** ř. 325 · **Umístění:** `325–335` · **Role:** registrační kořen

Před každým případem: prázdné SharedPreferences, databáze v paměti a `BloodPressureDao`, reset `GetIt` a registrace databáze, DAO, `AccountScope` a atrapy `SyncService`.

<a id="symbol-d661a3be012e9031"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-d661a3be012e9031` · **Volání:** ř. 337 · **Umístění:** `337–340` · **Role:** registrační kořen

Po každém případu reset `GetIt` a zavření databáze.

<a id="symbol-0989a5103f955789"></a>
#### `main.@group:4.pocet`

**ID:** `SYMBOL-0989a5103f955789` · **Umístění:** `342–346` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-ab47eb90c2c4e6df)

Lokální funkce skupiny: počet záznamů tlaku z `BloodPressureDao.getByTimeRange` od 2 dnů zpět do 2 dnů dopředu od teď. Podle výskytu jména ve zdroji ho používají 2 z 23 případů modulu (č. 3.14, 3.15).

<a id="symbol-09a8a6f2651a3a1d"></a>
#### `main.@group:4.vyplnit`

**ID:** `SYMBOL-09a8a6f2651a3a1d` · **Umístění:** `348–358` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-ab47eb90c2c4e6df)

Lokální funkce skupiny: zapíše systolický a diastolický tlak (mmHg) do polí formuláře a zavolá `pump`. Podle výskytu jména ve zdroji ho používají 2 z 23 případů modulu (č. 3.14, 3.15).

<a id="symbol-b19e548a96868ae3"></a>
#### `main.@group:5`

**ID:** `SYMBOL-b19e548a96868ae3` · **Volání:** ř. 385 · **Umístění:** `385–402` · **Role:** registrační kořen

Skupina `HR03 — meze patří k jednotce` registruje 3 případy (č. 3.16, 3.17, 3.18).

<a id="symbol-71802902651aa98b"></a>
#### `main.@group:6`

**ID:** `SYMBOL-71802902651aa98b` · **Volání:** ř. 405 · **Umístění:** `405–503` · **Role:** registrační kořen

Skupina `HR05 — offline smazání session senzoru` registruje `setUp` a 3 případy (č. 3.19, 3.20, 3.21) a definuje lokální funkci [`main.@group:6.vypadek`](#symbol-d894242baf9ada0f).

<a id="symbol-a81cb327b36ac918"></a>
#### `main.@group:6.@setUp:1`

**ID:** `SYMBOL-a81cb327b36ac918` · **Volání:** ř. 411 · **Umístění:** `411–428` · **Role:** registrační kořen

Před každým případem: prázdné SharedPreferences, atrapa [`_MockSensorApi`](#symbol-d38bf8a4f4a9f4a3) se stuby `putAll` (uloží serverovou kopii) a `list` (vrací kopii, dokud není nastaveno smazání na serveru) a `SensorSessionService(api: api)`.

<a id="symbol-d894242baf9ada0f"></a>
#### `main.@group:6.vypadek`

**ID:** `SYMBOL-d894242baf9ada0f` · **Umístění:** `430–433` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:6`](#symbol-71802902651aa98b)

Lokální funkce skupiny: `DioException` typu `connectionError` pro cestu smazání session. Podle výskytu jména ve zdroji ho používají 2 z 23 případů modulu (č. 3.19, 3.20).

<a id="symbol-54fe6bee14aee4fe"></a>
#### `main.@group:7`

**ID:** `SYMBOL-54fe6bee14aee4fe` · **Volání:** ř. 506 · **Umístění:** `506–592` · **Role:** registrační kořen

Skupina `HR07 — odečet senzoru ze zásob s Idempotency-Key` registruje `setUp`, `tearDown` a 2 případy (č. 3.22, 3.23).

<a id="symbol-96098172e791c464"></a>
#### `main.@group:7.@setUp:1`

**ID:** `SYMBOL-96098172e791c464` · **Volání:** ř. 509 · **Umístění:** `509–527` · **Role:** registrační kořen

Před každým případem: prázdné SharedPreferences, atrapa [`_MockDio`](#symbol-25449745b1bc4f84), jejíž `get` vrací zásobu senzorů, reset `GetIt` a registrace `SuppliesRepository` nad `SuppliesApiClient` a `SensorSessionService()`.

<a id="symbol-28d9187d82bd92f4"></a>
#### `main.@group:7.@tearDown:1`

**ID:** `SYMBOL-28d9187d82bd92f4` · **Volání:** ř. 529 · **Umístění:** `529–531` · **Role:** registrační kořen

Po každém případu reset `GetIt`.

## Modul 4: `presne_budiky_stav_2026_09_21_test.dart`

**Zdroj:** `mobile/test/presne_budiky_stav_2026_09_21_test.dart`

Hlavička (ř. 1–31) popisuje řádek [`ExactAlarmStatusRow`](../mobile/nastaveni-systemove-dialogy.md#symbol-5e352a341b5c9426) v Nastavení, který se ukáže jen při prokazatelně odepřeném oprávnění přesných budíků, a vyjmenovává 4 hlídané body: bod 1 odpovídá případům 4.1–4.3 nad [`ExactAlarmStatusRow.needsAttention`](../mobile/nastaveni-systemove-dialogy.md#symbol-1fbcba1f180dcc31), body 2–4 případům 4.4–4.6 s vykresleným řádkem. Kanál pluginu `permission_handler` nahrazuje obsluha z lokální funkce [`main.mockExactAlarm`](#symbol-913aeef5b387eacc). Seznam mutací v hlavičce je historická poznámka autora testu.

### Dohledatelné test cases

<a id="symbol-46f712dbc647dbfb"></a>
#### 4.1 Neznámý stav (`null`) řádek neukáže

**ID:** `SYMBOL-46f712dbc647dbfb` · **Volání `test`:** ř. 79 · **Callback:** `79–81` · **Skupina:** [`main.@group:1`](#symbol-79ae98980a7d428e) · **Původní název:** `„nevím" (null) ⇒ ⛔ neukazovat: poplach bez důkazu není poplach`

**Příprava:** `ExactAlarmStatusRow.needsAttention(null)`.

**Požadovaný assert contract:** Vrátí `false`.

**Meze:** Zdůvodnění „poplach bez důkazu“ je z názvu. Vazba: rozhodnutí o zobrazení řádku přesných budíků nemá kartu CALC; plánování budíků se nevolá.

<a id="symbol-ef097b3dff162271"></a>
#### 4.2 Udělené oprávnění řádek neukáže

**ID:** `SYMBOL-ef097b3dff162271` · **Volání `test`:** ř. 82 · **Callback:** `82–87` · **Skupina:** [`main.@group:1`](#symbol-79ae98980a7d428e) · **Původní název:** `uděleno ⇒ neukazovat`

**Příprava:** `needsAttention(PermissionStatus.granted)`.

**Požadovaný assert contract:** Vrátí `false`.

**Meze:** Jen stav udělено. Vazba: rozhodnutí o zobrazení řádku přesných budíků nemá kartu CALC; plánování budíků se nevolá.

<a id="symbol-b489d2bc9765a7c6"></a>
#### 4.3 Odepřené i trvale odepřené oprávnění řádek ukáže

**ID:** `SYMBOL-b489d2bc9765a7c6` · **Volání `test`:** ř. 88 · **Callback:** `88–97` · **Skupina:** [`main.@group:1`](#symbol-79ae98980a7d428e) · **Původní název:** `odepřeno / trvale odepřeno ⇒ ukázat`

**Příprava:** `needsAttention` pro `PermissionStatus.denied` a `PermissionStatus.permanentlyDenied`.

**Požadovaný assert contract:** Každé z volání vrátí `true`.

**Meze:** Jiné stavy (například omezený) se nezkoušejí. Vazba: rozhodnutí o zobrazení řádku přesných budíků nemá kartu CALC; plánování budíků se nevolá.

<a id="symbol-8212dc321ad86f74"></a>
#### 4.4 Odepřené oprávnění: řádek s tlačítkem „Povolit“

**ID:** `SYMBOL-8212dc321ad86f74` · **Volání `testWidgets`:** ř. 101 · **Callback:** `101–109` · **Skupina:** [`main.@group:2`](#symbol-7433a128ddbc87b8) · **Původní název:** `odepřené oprávnění ⇒ červený řádek s „Povolit"`

**Příprava:** [`main.mockExactAlarm`](#symbol-913aeef5b387eacc) se stavem odepřeno a [`main.host`](#symbol-3b0eff0b42123954).

**Požadovaný assert contract:** Prvek s klíčem `settings_exact_alarm_row` i `settings_exact_alarm_fix` je nalezen právě jednou a text obsahující „přesné budíky“ také.

**Meze:** Barvu řádku z názvu test nekontroluje; tlačítko se ověřuje jen klíčem. Vazba: rozhodnutí o zobrazení řádku přesných budíků nemá kartu CALC; plánování budíků se nevolá.

<a id="symbol-b69f72f94b0a7217"></a>
#### 4.5 Udělené oprávnění: řádek se nezobrazí

**ID:** `SYMBOL-b69f72f94b0a7217` · **Volání `testWidgets`:** ř. 111 · **Callback:** `111–117` · **Skupina:** [`main.@group:2`](#symbol-7433a128ddbc87b8) · **Původní název:** `udělené oprávnění ⇒ nic (žádná zelená za nic)`

**Příprava:** [`main.mockExactAlarm`](#symbol-913aeef5b387eacc) se stavem uděleno a [`main.host`](#symbol-3b0eff0b42123954).

**Požadovaný assert contract:** Prvek s klíčem `settings_exact_alarm_row` není nalezen.

**Meze:** Jen nepřítomnost řádku. Vazba: rozhodnutí o zobrazení řádku přesných budíků nemá kartu CALC; plánování budíků se nevolá.

<a id="symbol-1a4fa60fd0267089"></a>
#### 4.6 Bez pluginu se nic nezobrazí a nic nespadne

**ID:** `SYMBOL-1a4fa60fd0267089` · **Volání `testWidgets`:** ř. 119 · **Callback:** `119–126` · **Skupina:** [`main.@group:2`](#symbol-7433a128ddbc87b8) · **Původní název:** `bez pluginu ⇒ nic a nic nespadne`

**Příprava:** Bez obsluhy kanálu (`tearDown` předchozího případu ji zrušil), jen [`main.host`](#symbol-3b0eff0b42123954).

**Požadovaný assert contract:** Prvek s klíčem `settings_exact_alarm_row` není nalezen a `takeException()` vrátí `null`.

**Meze:** Že uvnitř vznikne `MissingPluginException`, je jen komentář. Vazba: rozhodnutí o zobrazení řádku přesných budíků nemá kartu CALC; plánování budíků se nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-2c719e8fc6160947"></a>
#### `main`

**ID:** `SYMBOL-2c719e8fc6160947` · **Umístění:** `48–128` · **Role:** registrační kořen

Registrační kořen; inicializuje testovací binding. Lokální `void main()` registruje `setUp`, `tearDown` a 2 skupiny a definuje lokální funkce [`main.mockExactAlarm`](#symbol-913aeef5b387eacc), [`main.host`](#symbol-3b0eff0b42123954); volajícím je testovací framework.

<a id="symbol-913aeef5b387eacc"></a>
#### `main.mockExactAlarm`

**ID:** `SYMBOL-913aeef5b387eacc` · **Umístění:** `51–60` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-2c719e8fc6160947)

Lokální funkce `main`: nastaví na kanálu `permission_handler` obsluhu, která na `checkPermissionStatus` pro oprávnění přesných budíků vrátí zadaný stav, jinak hodí `PlatformException`. Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 4.4, 4.5).

<a id="symbol-af2a195cde57ea22"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-af2a195cde57ea22` · **Volání:** ř. 62 · **Umístění:** `62–64` · **Role:** registrační kořen

Před každým případem prázdné SharedPreferences.

<a id="symbol-81e29d33dda30c39"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-81e29d33dda30c39` · **Volání:** ř. 66 · **Umístění:** `66–69` · **Role:** registrační kořen

Po každém případu zruší obsluhu kanálu `permission_handler`.

<a id="symbol-3b0eff0b42123954"></a>
#### `main.host`

**ID:** `SYMBOL-3b0eff0b42123954` · **Umístění:** `71–76` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-2c719e8fc6160947)

Lokální funkce `main`: `MaterialApp` v češtině s lokalizacemi a `ExactAlarmStatusRow` ve `Scaffold`. Podle výskytu jména ve zdroji ho používají 3 z 6 případů modulu (č. 4.4, 4.5, 4.6).

<a id="symbol-79ae98980a7d428e"></a>
#### `main.@group:1`

**ID:** `SYMBOL-79ae98980a7d428e` · **Volání:** ř. 78 · **Umístění:** `78–98` · **Role:** registrační kořen

Skupina `needsAttention — čisté rozhodnutí` registruje 3 případy (č. 4.1, 4.2, 4.3).

<a id="symbol-7433a128ddbc87b8"></a>
#### `main.@group:2`

**ID:** `SYMBOL-7433a128ddbc87b8` · **Volání:** ř. 100 · **Umístění:** `100–127` · **Role:** registrační kořen

Skupina `ExactAlarmStatusRow — widget` registruje 3 případy (č. 4.4, 4.5, 4.6).

## Modul 5: `registrace_zvaci_kod_l10n_2026_09_21_test.dart`

**Zdroj:** `mobile/test/registrace_zvaci_kod_l10n_2026_09_21_test.dart`

Případy vykreslí [`RegisterPage`](../mobile/registrace-a-reset.md#symbol-b490d666a8ad3c02) přes lokální funkci [`main.host`](#symbol-f5c8ac809ecccd10) v různých lokalizacích a čtou texty `registerInviteCodeLabel` a `registerInviteCodeHelper` z `AppLocalizations`. Hlavička (ř. 1–23) popisuje opravu natvrdo českého pole zvacího kódu a vyjmenovává 3 hlídané body; odpovídají případům 5.1–5.3.

### Dohledatelné test cases

<a id="symbol-5a6f0ed4e0c3e943"></a>
#### 5.1 V angličtině je pole zvacího kódu anglicky, ne česky

**ID:** `SYMBOL-5a6f0ed4e0c3e943` · **Volání `testWidgets`:** ř. 40 · **Callback:** `40–51` · **Původní název:** `EN: pole zvacího kódu je anglicky, ne česky`

**Příprava:** [`main.host`](#symbol-f5c8ac809ecccd10) s lokalizací `en`.

**Požadovaný assert contract:** Text `Invite code (study)` i anglická nápověda ke kódu jsou nalezeny právě jednou; český popisek `Zvací kód (studie)` ani text obsahující `Máte-li zvací kód` nalezen není.

**Meze:** Ostatní texty obrazovky se nekontrolují. Vazba: lokalizační texty nejsou výpočet.

<a id="symbol-4cce94d58afd9acc"></a>
#### 5.2 V češtině zůstává původní české znění

**ID:** `SYMBOL-4cce94d58afd9acc` · **Volání `testWidgets`:** ř. 53 · **Callback:** `53–62` · **Původní název:** `CS: původní české znění zůstává`

**Příprava:** [`main.host`](#symbol-f5c8ac809ecccd10) s lokalizací `cs`.

**Požadovaný assert contract:** Popisek `Zvací kód (studie)` i česká nápověda ke kódu jsou nalezeny právě jednou.

**Meze:** Jen čeština. Vazba: lokalizační texty nejsou výpočet.

<a id="symbol-4267eeb890e4dd1c"></a>
#### 5.3 Angličtina, čeština a slovenština mají překlad neprázdný a odlišný

**ID:** `SYMBOL-4267eeb890e4dd1c` · **Volání `test`:** ř. 64 · **Callback:** `64–77` · **Původní název:** `EN / CS / SK mají překlad neprázdný a vzájemně různý`

**Příprava:** `AppLocalizations.delegate.load` pro `en`, `cs` a `sk`.

**Požadovaný assert contract:** Popisek i nápověda jsou po oříznutí neprázdné v každém jazyce; anglický i slovenský popisek a nápověda se liší od českých.

**Meze:** Název i hlavička modulu mluví o vzájemné různosti; test porovnává jen angličtinu a slovenštinu s češtinou, angličtinu se slovenštinou ne. Jde o mez testu, ne o rozpor s kódem. Vazba: lokalizační texty nejsou výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-dbccc368cec5e319"></a>
#### `main`

**ID:** `SYMBOL-dbccc368cec5e319` · **Umístění:** `32–78` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 případy na nejvyšší úrovni a definuje lokální funkci [`main.host`](#symbol-f5c8ac809ecccd10); volajícím je testovací framework.

<a id="symbol-f5c8ac809ecccd10"></a>
#### `main.host`

**ID:** `SYMBOL-f5c8ac809ecccd10` · **Umístění:** `33–38` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-dbccc368cec5e319)

Lokální funkce `main`: `MaterialApp` se zadanou lokalizací, lokalizacemi aplikace a `RegisterPage`. Podle výskytu jména ve zdroji ho používají 2 z 3 případů modulu (č. 5.1, 5.2).

## Modul 6: `statistiky_prazdne_grafy_2026_09_23_test.dart`

**Zdroj:** `mobile/test/statistiky_prazdne_grafy_2026_09_23_test.dart`

Hlavička (ř. 1–35) zdůvodňuje, proč smí prázdné místo na Statistikách zůstat jen tehdy, když nic nechybí, a vyjmenovává body A–C: A a B ověřují případy 6.1–6.3 nad [`chybejiciSekceStatistik`](../mobile/inzulinove-statistiky-ui.md#symbol-52d7e9a82ce80614), C případy 6.4–6.5 na [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6). Případy 6.2 a 6.3 jsou ve zdroji uvnitř cyklu `for` přes mapu `sekce`, takže by za běhu vznikly pro každou sekci zvlášť; tato reference je vede jako 2 identity. Síť nahrazuje `Dio` z [`fakeDio`](#symbol-894ef952ade9fa3d), který odpovídá přímo v interceptoru.

### Dohledatelné test cases

<a id="symbol-36a5cd1d89ba26d4"></a>
#### 6.1 Všechny sekce v pořádku: prázdný seznam, jediné povolené prázdné místo

**ID:** `SYMBOL-36a5cd1d89ba26d4` · **Volání `test`:** ř. 126 · **Callback:** `127–130` · **Skupina:** [`main.@group:1`](#symbol-685da803b5040f48) · **Původní název:** `` všech šest sekcí ok ⇒ prázdný seznam — TO je ten jediný `shrink()` ``

**Příprava:** [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) s výchozím stavem `ok` (50) u všech sekcí.

**Požadovaný assert contract:** Prázdný seznam řádků.

**Meze:** Vykreslení karty se nezkouší; jde o čistou funkci. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-ca30ee1440cd17f6"></a>
#### 6.2 Prázdná sekce se nezamlčí a nemluví o poruše

**ID:** `SYMBOL-ca30ee1440cd17f6` · **Volání `test`:** ř. 143 · **Callback:** `143–150` · **Skupina:** [`main.@group:1`](#symbol-685da803b5040f48) · **Původní název:** `„${e.key}" — prázdno se ⛔ nezamlčí a mluví o DATECH`

**Příprava:** Pro sekci z cyklu (název je klíč mapy `sekce`) zavolá příslušnou closure se stavem `prazdno` (`empty`, počet 0); ostatní sekce zůstanou `ok`.

**Požadovaný assert contract:** Právě 1 řádek; jeho název obsahuje název sekce a text neobsahuje „nenačetlo“.

**Meze:** Že text mluví o datech (název), test pozitivně neověřuje; vylučuje jen „nenačetlo“. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-8889515656199300"></a>
#### 6.3 Nenačtená sekce se nevydává za chybějící data

**ID:** `SYMBOL-8889515656199300` · **Volání `test`:** ř. 152 · **Callback:** `152–161` · **Skupina:** [`main.@group:1`](#symbol-685da803b5040f48) · **Původní název:** `„${e.key}" — nenačtení se ⛔ nevydává za „nemáte data"`

**Příprava:** Pro sekci z cyklu zavolá příslušnou closure se stavem `selhalo` (`failed`, počet 0).

**Požadovaný assert contract:** Právě 1 řádek s názvem sekce; text obsahuje „nenačetlo se“ a neobsahuje „zatím“ ani „nemáte“.

**Meze:** Jen text řádku; jiné sekce se nemění. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-20b62c4e730525e8"></a>
#### 6.4 Odpověď 200 s prázdným seznamem: graf TIR zmizí a karta řekne „zatím“

**ID:** `SYMBOL-20b62c4e730525e8` · **Volání `testWidgets`:** ř. 220 · **Callback:** `221–234` · **Skupina:** [`main.@group:2`](#symbol-8ca950e266dffb3f) · **Původní název:** `200 s prázdným seznamem ⇒ graf pryč, karta řekne „zatím"`

**Příprava:** [`main.@group:2.pripravDi`](#symbol-e8b9a5573ac0d94c) s [`fakeDio`](#symbol-894ef952ade9fa3d) bez cest (každá odpověď 200 s prázdným seznamem) a [`main.@group:2.pumpStranku`](#symbol-da910510a9076ad7).

**Požadovaný assert contract:** [`main.@group:2.grafTir`](#symbol-356788c9000943e5) nic nenajde; v [`main.@group:2.textyKarty`](#symbol-d21270eef7e0494a) je právě 1 text s „TIR trend“, který obsahuje „zatím“ a neobsahuje „nenačetlo se“.

**Meze:** Stránka se pumpuje 6× po 50 ms bez `pumpAndSettle`; ostatní sekce a místní dávky se nekontrolují. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state), [CALC-STATISTICS-LOCAL-DOSE-VIEW](../../technika/inzulinove-statistiky-ui.md#calc-statistics-local-dose-view), [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state).

<a id="symbol-b8ac69d5c670fcb5"></a>
#### 6.5 Chyba 500: graf TIR zmizí také, ale karta řekne „nenačetlo se“

**ID:** `SYMBOL-b8ac69d5c670fcb5` · **Volání `testWidgets`:** ř. 236 · **Callback:** `237–249` · **Skupina:** [`main.@group:2`](#symbol-8ca950e266dffb3f) · **Původní název:** `500 ⇒ graf pryč taky, ale karta říká „nenačetlo se"`

**Příprava:** [`main.@group:2.pripravDi`](#symbol-e8b9a5573ac0d94c) s [`fakeDio`](#symbol-894ef952ade9fa3d), kde cesta `/statistics/daily-tir` vrací [`http500`](#symbol-e458e4e03165bd0f), a [`main.@group:2.pumpStranku`](#symbol-da910510a9076ad7).

**Požadovaný assert contract:** [`main.@group:2.grafTir`](#symbol-356788c9000943e5) nic nenajde; právě 1 text karty s „TIR trend“ obsahuje „nenačetlo se“ a neobsahuje „zatím“.

**Meze:** Ostatní cesty vracejí 200 s prázdným seznamem; jejich řádky se nekontrolují. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state), [CALC-STATISTICS-LOCAL-DOSE-VIEW](../../technika/inzulinove-statistiky-ui.md#calc-statistics-local-dose-view), [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state).

### Vlastní pomocné definice a registrace

<a id="symbol-ad4690036e049b71"></a>
#### `MockApiClient`

**ID:** `SYMBOL-ad4690036e049b71` · **Umístění:** `56` · **Role:** atrapa nebo třída na oko

Atrapa `ApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používá ho helper [`main.@group:2.pripravDi`](#symbol-e8b9a5573ac0d94c).

<a id="symbol-894ef952ade9fa3d"></a>
#### `fakeDio`

**ID:** `SYMBOL-894ef952ade9fa3d` · **Umístění:** `60–83` · **Role:** pomocná definice

Doc komentář na ř. 60, deklarace na ř. 61: `Dio` s interceptorem, který odpoví přímo bez spojení. Pro první cestu, kterou URL končí, zavolá zadanou funkci; výsledek typu `DioException` odmítne, jiný vrátí jako 200; neuvedená cesta dostane 200 s prázdným seznamem. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 6.4, 6.5).

<a id="symbol-e458e4e03165bd0f"></a>
#### `http500`

**ID:** `SYMBOL-e458e4e03165bd0f` · **Umístění:** `85–93` · **Role:** pomocná definice

`DioException.badResponse` se stavem 500 a tělem `Internal Server Error`. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 6.5).

<a id="symbol-a6c48fc17d55ae4a"></a>
#### `main`

**ID:** `SYMBOL-a6c48fc17d55ae4a` · **Umístění:** `95–251` · **Role:** registrační kořen

Registrační kořen; nastaví výchozí časový limit testu 30 s a vypne varování drift o více databázích. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-685da803b5040f48"></a>
#### `main.@group:1`

**ID:** `SYMBOL-685da803b5040f48` · **Volání:** ř. 104 · **Umístění:** `104–163` · **Role:** registrační kořen

Skupina `⭐ Mlčet se smí JEN když nechybí nic` registruje 3 případy (č. 6.1, 6.2, 6.3) a definuje lokální funkci [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd). Při registraci definuje konstanty `ok` (počet 50), `prazdno` a `selhalo` (počet 0) a mapu `sekce` s closures volajícími [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) pro jednotlivé sekce; z ní v cyklu registruje případy 6.2 a 6.3.

<a id="symbol-4c8f67deb7e8debd"></a>
#### `main.@group:1.karta`

**ID:** `SYMBOL-4c8f67deb7e8debd` · **Umístění:** `109–124` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-685da803b5040f48)

Lokální funkce skupiny: `chybejiciSekceStatistik` se stavy sekcí přehledu glykémie, TIR po dnech, IOB, stresu, ISF a dávek podle jídla; výchozí stav je `ok`. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 6.1); dále registrace [`main.@group:1`](#symbol-685da803b5040f48).

<a id="symbol-8ca950e266dffb3f"></a>
#### `main.@group:2`

**ID:** `SYMBOL-8ca950e266dffb3f` · **Volání:** ř. 167 · **Umístění:** `167–250` · **Role:** registrační kořen

Skupina `🔒 TIR trend: graf zmizí, důvod ⛔ nikdy` registruje `tearDown` a 2 případy (č. 6.4, 6.5) a definuje lokální funkce [`main.@group:2.pripravDi`](#symbol-e8b9a5573ac0d94c), [`main.@group:2.pumpStranku`](#symbol-da910510a9076ad7), [`main.@group:2.grafTir`](#symbol-356788c9000943e5), [`main.@group:2.textyKarty`](#symbol-d21270eef7e0494a).

<a id="symbol-e8b9a5573ac0d94c"></a>
#### `main.@group:2.pripravDi`

**ID:** `SYMBOL-e8b9a5573ac0d94c` · **Umístění:** `170–186` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-8ca950e266dffb3f)

Lokální funkce skupiny: prázdné SharedPreferences, databáze v paměti se synchronním zavíráním proudů, reset `GetIt`, registrace databáze, `InsulinDoseDao`, `GlucoseReadingDao` a atrapy [`MockApiClient`](#symbol-ad4690036e049b71), jejíž `dio` vrací zadané `Dio`. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 6.4, 6.5).

<a id="symbol-a37de6ead5534d1a"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-a37de6ead5534d1a` · **Volání:** ř. 188 · **Umístění:** `188–191` · **Role:** registrační kořen

Po každém případu reset `GetIt` a zavření databáze.

<a id="symbol-da910510a9076ad7"></a>
#### `main.@group:2.pumpStranku`

**ID:** `SYMBOL-da910510a9076ad7` · **Umístění:** `194–209` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-8ca950e266dffb3f)

Lokální funkce skupiny: plátno 1200 × 6000 px s poměrem pixelů 1,0, `InsulinStatisticsPage` v češtině a 6× `pump` po 50 ms; komentář nad funkcí vylučuje `pumpAndSettle` kvůli animacím grafů. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 6.4, 6.5).

<a id="symbol-356788c9000943e5"></a>
#### `main.@group:2.grafTir`

**ID:** `SYMBOL-356788c9000943e5` · **Umístění:** `211–213` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-8ca950e266dffb3f)

Lokální funkce skupiny: najde `InfoButton` s titulkem „TIR trend po dnech“. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 6.4, 6.5).

<a id="symbol-d21270eef7e0494a"></a>
#### `main.@group:2.textyKarty`

**ID:** `SYMBOL-d21270eef7e0494a` · **Umístění:** `215–218` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-8ca950e266dffb3f)

Lokální funkce skupiny: prostý text widgetů `RichText` na obrazovce. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 6.4, 6.5).

## Modul 7: `statistiky_prazdno_neni_ok_2026_09_21_test.dart`

**Zdroj:** `mobile/test/statistiky_prazdno_neni_ok_2026_09_21_test.dart`

Případy volají [`chybejiciSekceStatistik`](../mobile/inzulinove-statistiky-ui.md#symbol-52d7e9a82ce80614) přes lokální funkce [`main.vse`](#symbol-61405954f0f79abd) a [`main.odpovedel`](#symbol-b4eb55dacb1c1925). Hlavička (ř. 1–38) popisuje kartu „Co tu zatím není“, přechod na stavy `ok`/`empty`/`failed` po sekcích (B2-d) a 5 hlídaných bodů, které odpovídají případům 7.1–7.5; seznam mutací uvádí dřívější tvary funkce a je historickou poznámkou.

### Dohledatelné test cases

<a id="symbol-35b4cda307c3924a"></a>
#### 7.1 Všeho dost: karta se nekreslí

**ID:** `SYMBOL-35b4cda307c3924a` · **Volání `test`:** ř. 83 · **Callback:** `83–85` · **Původní název:** `všeho dost ⇒ karta se nekreslí (jediné povolené ticho)`

**Příprava:** [`main.vse`](#symbol-61405954f0f79abd) s výchozími počty (přehled načten, 7 dní TIR, 50 bodů IOB, 40 párů stresu, 3 odhady ISF, 2 kategorie).

**Požadovaný assert contract:** Prázdný seznam řádků.

**Meze:** Karta se nevykresluje; jde o čistou funkci. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-e55dfa8cddb83ec5"></a>
#### 7.2 Každá sekce má svůj řádek, když jí chybí data

**ID:** `SYMBOL-e55dfa8cddb83ec5` · **Volání `test`:** ř. 87 · **Callback:** `87–106` · **Původní název:** `každá sekce má svůj řádek, když jí chybí data`

**Příprava:** [`main.vse`](#symbol-61405954f0f79abd) s nenačteným přehledem a počty 0 dní TIR, 3 body IOB, 2 páry stresu, 0 odhadů ISF a 0 kategorií.

**Požadovaný assert contract:** Právě 6 řádků; názvy obsahují „Glykémie — přehled“, „TIR trend“, „IOB × Glykémie“, „Stres × Glykémie“, „ISF“ a „dle kategorie“.

**Meze:** Texty řádků (důvody) se nekontrolují. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-52fe220f0e829d16"></a>
#### 7.3 Důvod nese pokrok jako číslo

**ID:** `SYMBOL-52fe220f0e829d16` · **Volání `test`:** ř. 108 · **Callback:** `108–115` · **Původní název:** `důvod nese pokrok — číslo, ne jen „chybí"`

**Příprava:** [`main.vse`](#symbol-61405954f0f79abd) s 3 body IOB a 7 páry stresu.

**Požadovaný assert contract:** Řádek IOB obsahuje „zatím jich je 3“ a řádek stresu „zatím jich je 7“.

**Meze:** Jen tyto 2 sekce. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-5522e4e4ef386b17"></a>
#### 7.4 Přesně na prahu zapnutí sekce řádek není

**ID:** `SYMBOL-5522e4e4ef386b17` · **Volání `test`:** ř. 117 · **Callback:** `117–126` · **Původní název:** `prahy sedí se zapnutím sekcí: přesně na prahu řádek NENÍ`

**Příprava:** [`main.vse`](#symbol-61405954f0f79abd) postupně s IOB 5 a 4, se stresem 10 a 9 a s 1 dnem TIR, 1 odhadem ISF a 1 kategorií.

**Požadovaný assert contract:** IOB 5 a stres 10 dají prázdný seznam, IOB 4 a stres 9 právě 1 řádek; 1 den TIR, 1 odhad ISF i 1 kategorie dají prázdný seznam.

**Meze:** Prahy zapnutí sekcí na stránce statistik uvádí jen komentář; stránka se nevykresluje. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-b2fe36973b6fecd3"></a>
#### 7.5 Nenačtení ze serveru: pravá příčina, ne „zatím“

**ID:** `SYMBOL-b2fe36973b6fecd3` · **Volání `test`:** ř. 128 · **Callback:** `128–137` · **Původní název:** `nenačetlo se ze serveru ⇒ pravá příčina, ⛔ ne „zatím nemáte data"`

**Příprava:** [`main.vse`](#symbol-61405954f0f79abd) s `loadFailed: true` (u každé sekce `failed`).

**Požadovaný assert contract:** Právě 1 řádek s „nenačetly se“; žádný řádek neobsahuje „zatím jich je“.

**Meze:** Název mluví o „zatím nemáte data“; test vylučuje jen text „zatím jich je“. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

### Vlastní pomocné definice a registrace

<a id="symbol-663f20d7fb10fff0"></a>
#### `main`

**ID:** `SYMBOL-663f20d7fb10fff0` · **Umístění:** `46–138` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 5 případů na nejvyšší úrovni a definuje lokální funkce [`main.odpovedel`](#symbol-b4eb55dacb1c1925), [`main.vse`](#symbol-61405954f0f79abd); volajícím je testovací framework.

<a id="symbol-b4eb55dacb1c1925"></a>
#### `main.odpovedel`

**ID:** `SYMBOL-b4eb55dacb1c1925` · **Umístění:** `48–51` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-663f20d7fb10fff0)

Lokální funkce `main`: stav sekce, kdy server odpověděl, s daným počtem; `ok` pro kladný počet, jinak `empty`. Doc komentář na ř. 47 říká, že počet rozhodne o prahu; funkce sama rozlišuje jen nulu a kladný počet, práh vyhodnocuje až produkční funkce. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používá ho helper [`main.vse`](#symbol-61405954f0f79abd).

<a id="symbol-61405954f0f79abd"></a>
#### `main.vse`

**ID:** `SYMBOL-61405954f0f79abd` · **Umístění:** `53–81` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-663f20d7fb10fff0)

Lokální funkce `main`: při `loadFailed` předá do `chybejiciSekceStatistik` u každé sekce `failed` s počtem 0, jinak stavy z [`main.odpovedel`](#symbol-b4eb55dacb1c1925) (přehled glykémie s 3800 měřeními, nebo 0 při nenačteném přehledu, a zadané počty dní TIR, bodů IOB, párů stresu, odhadů ISF a kategorií). Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

## Modul 8: `statistiky_tri_stavy_2026_09_21c_test.dart`

**Zdroj:** `mobile/test/statistiky_tri_stavy_2026_09_21c_test.dart`

Skupina 1 volá [`StatisticsService`](../mobile/statistiky-klient.md) nad `Dio` z [`fakeDio`](#symbol-371148e7c335693a) bez sítě, skupina 2 [`chybejiciSekceStatistik`](../mobile/inzulinove-statistiky-ui.md#symbol-52d7e9a82ce80614) přes lokální funkci [`main.@group:2.karta`](#symbol-e8b76555f68a1d03) a skupina 3 vykreslí [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6). Hlavička (ř. 1–43) popisuje stavy `ok`/`empty`/`failed` a body A–C; seznam mutací je historická poznámka. Věta hlavičky o chybě 500 jen na 1 endpointu neodpovídá případu 8.14, viz tam.

### Dohledatelné test cases

<a id="symbol-5e339058ce0a158a"></a>
#### 8.1 Chyba 500: stav `failed` s kódem, ne prázdno

**ID:** `SYMBOL-5e339058ce0a158a` · **Volání `test`:** ř. 154 · **Callback:** `154–181` · **Skupina:** [`main.@group:1`](#symbol-1835fdd5223e4677) · **Původní název:** `500 ⇒ failed s kódem, ⛔ ne prázdno`

**Příprava:** `StatisticsService` nad [`fakeDio`](#symbol-371148e7c335693a), kde cesty `cgm-stats`, `daily-tir`, `iob-cgm-overlay`, `stress-cgm`, `isf-estimates`, `meal-dose-stats` vracejí [`http500`](#symbol-8c5d3ce5b5af6f6e); zavolá `getCGMStats`, `getDailyTIR`, `getIOBCGMOverlay`, `getStressCGM`, `getISFEstimates` a `getMealDoseStats`.

**Požadovaný assert contract:** U každého výsledku je `isFailed` `true`, `isEmpty` `false`, `failure` `http_500` a `data` `null`.

**Meze:** Jen stav výsledků; karta se nevolá. Vazba: služba StatisticsService nemá kartu CALC; karta stavu sekcí popisuje až funkci karty a stránku.

<a id="symbol-976515eb0c6f403f"></a>
#### 8.2 Výpadek sítě: stav `failed` bez kódu HTTP a bez výjimky

**ID:** `SYMBOL-976515eb0c6f403f` · **Volání `test`:** ř. 183 · **Callback:** `183–192` · **Skupina:** [`main.@group:1`](#symbol-1835fdd5223e4677) · **Původní název:** `výpadek sítě ⇒ failed (bez HTTP kódu), ⛔ nehází`

**Příprava:** [`fakeDio`](#symbol-371148e7c335693a) s cestou `/statistics/daily-tir` vracející [`offline`](#symbol-6c3a44072026450e); `getDailyTIR`.

**Požadovaný assert contract:** `isFailed` je `true` a `failure` nezačíná `http_`.

**Meze:** Že služba nehází, plyne jen z doběhnutí `await`; výjimka se zvlášť nekontroluje. Vazba: služba StatisticsService nemá kartu CALC; karta stavu sekcí popisuje až funkci karty a stránku.

<a id="symbol-5ef6a20080fe63d9"></a>
#### 8.3 Odpověď 200 s prázdným seznamem: stav `empty`

**ID:** `SYMBOL-5ef6a20080fe63d9` · **Volání `test`:** ř. 194 · **Callback:** `195–202` · **Skupina:** [`main.@group:1`](#symbol-1835fdd5223e4677) · **Původní název:** `200 s prázdným seznamem ⇒ empty (server odpověděl, dat není)`

**Příprava:** [`fakeDio`](#symbol-371148e7c335693a) bez cest (každá odpověď 200 s prázdným seznamem); `getDailyTIR`, `getIOBCGMOverlay`, `getStressCGM` a `getISFEstimates`.

**Požadovaný assert contract:** Každý výsledek má `isEmpty` `true`.

**Meze:** Přehled glykémie a kategorie dávkování se tu nevolají. Vazba: služba StatisticsService nemá kartu CALC; karta stavu sekcí popisuje až funkci karty a stránku.

<a id="symbol-2171baac28dbc0c9"></a>
#### 8.4 Odpověď 200 s daty: stav `ok` a data k dispozici

**ID:** `SYMBOL-2171baac28dbc0c9` · **Volání `test`:** ř. 204 · **Callback:** `204–231` · **Skupina:** [`main.@group:1`](#symbol-1835fdd5223e4677) · **Původní název:** `200 s daty ⇒ ok a data jsou k dispozici`

**Příprava:** [`fakeDio`](#symbol-371148e7c335693a): `daily-tir` vrací [`dailyTirJson`](#symbol-8f008b767ef1e37b), `cgm-stats` [`cgmStatsJson`](#symbol-e32ec5a002659a09) (3800 měření) a `meal-dose-stats` 1 kategorii (Oběd, 3 jídla, průměr 5,0 U).

**Požadovaný assert contract:** TIR má `isOk` a 2 záznamy; přehled má `isOk` a `totalReadings` 3800; kategorie dávkování mají `isOk` a 1 kategorii.

**Meze:** Hodnoty v datech kromě počtů se nekontrolují. Vazba: služba StatisticsService nemá kartu CALC; karta stavu sekcí popisuje až funkci karty a stránku.

<a id="symbol-79aaac75de7a7159"></a>
#### 8.5 Přehled glykémie s 0 měřeními: `empty`, ale s mezemi pacienta

**ID:** `SYMBOL-79aaac75de7a7159` · **Volání `test`:** ř. 233 · **Callback:** `234–247` · **Skupina:** [`main.@group:1`](#symbol-1835fdd5223e4677) · **Původní název:** `CGM přehled s 0 měřeními ⇒ empty, ale prahy pacienta se přibalí`

**Příprava:** [`fakeDio`](#symbol-371148e7c335693a) s `cgm-stats` z [`cgmStatsJson`](#symbol-e32ec5a002659a09) s 0 měřeními.

**Požadovaný assert contract:** `isEmpty` je `true` a `tirRangeLabel` obsahuje `4.0–9.0` (meze TIR v mmol/l).

**Meze:** Že backend při 0 měřeních vrací nuly a meze, je tvrzení komentáře; server se nevolá. Vazba: služba StatisticsService nemá kartu CALC; karta stavu sekcí popisuje až funkci karty a stránku.

<a id="symbol-a3e3b93d2792cae5"></a>
#### 8.6 Prázdný seznam kategorií dávkování: `empty`

**ID:** `SYMBOL-a3e3b93d2792cae5` · **Volání `test`:** ř. 249 · **Callback:** `249–262` · **Skupina:** [`main.@group:1`](#symbol-1835fdd5223e4677) · **Původní název:** `kategorie dávkování: prázdný seznam kategorií ⇒ empty`

**Příprava:** [`fakeDio`](#symbol-371148e7c335693a) s `meal-dose-stats`: prázdný seznam kategorií, 0 jídel s dávkou a 0 U inzulinu.

**Požadovaný assert contract:** `getMealDoseStats` má `isEmpty` `true`.

**Meze:** Jen tato cesta. Vazba: služba StatisticsService nemá kartu CALC; karta stavu sekcí popisuje až funkci karty a stránku.

<a id="symbol-a139749052d1e405"></a>
#### 8.7 Nečitelná odpověď 200 jiného tvaru: `failed` bez výjimky

**ID:** `SYMBOL-a139749052d1e405` · **Volání `test`:** ř. 264 · **Callback:** `265–276` · **Skupina:** [`main.@group:1`](#symbol-1835fdd5223e4677) · **Původní název:** `nečitelná odpověď (200, ale jiný tvar) ⇒ failed, ⛔ nehází`

**Příprava:** [`fakeDio`](#symbol-371148e7c335693a) s `daily-tir` vracející seznam s řetězcem místo objektu; `getDailyTIR`.

**Požadovaný assert contract:** `isFailed` je `true` a `failure` začíná `parse`.

**Meze:** Že služba nehází, plyne jen z doběhnutí `await`. Vazba: služba StatisticsService nemá kartu CALC; karta stavu sekcí popisuje až funkci karty a stránku.

<a id="symbol-204a35e02c372812"></a>
#### 8.8 Selhaná sekce říká „nenačetlo se“, ne „zatím“

**ID:** `SYMBOL-204a35e02c372812` · **Volání `test`:** ř. 303 · **Callback:** `304–312` · **Skupina:** [`main.@group:2`](#symbol-67f26922ca568f07) · **Původní název:** `jedna sekce failed ⇒ JEJÍ řádek říká „nenačetlo se", ⛔ ne „zatím"`

**Příprava:** [`main.@group:2.karta`](#symbol-e8b76555f68a1d03) se stresem `selhalo`, ostatní `ok`.

**Požadovaný assert contract:** Právě 1 řádek; název obsahuje „Stres“, text „nenačetlo se“ a neobsahuje „zatím“ ani „nemáte“.

**Meze:** Jen sekce stresu. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-bbc077f3a70a7492"></a>
#### 8.9 Selhání má přednost před prahem i s 0 body

**ID:** `SYMBOL-bbc077f3a70a7492` · **Volání `test`:** ř. 314 · **Callback:** `315–320` · **Skupina:** [`main.@group:2`](#symbol-67f26922ca568f07) · **Původní název:** `failed má přednost před prahem — i s 0 body se ⛔ neřekne „zatím"`

**Příprava:** [`main.@group:2.karta`](#symbol-e8b76555f68a1d03) s IOB `selhalo` (počet 0).

**Požadovaný assert contract:** Text jediného řádku neobsahuje „zatím jich je“.

**Meze:** Počet řádků kontroluje jen `single`. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-0afa9f1ce36da917"></a>
#### 8.10 Prázdný přehled glykémie: „nejsou žádná CGM data“ bez „offline“

**ID:** `SYMBOL-0afa9f1ce36da917` · **Volání `test`:** ř. 322 · **Callback:** `323–330` · **Skupina:** [`main.@group:2`](#symbol-67f26922ca568f07) · **Původní název:** `empty CGM přehled ⇒ „nejsou žádná CGM data", bez hedge „offline?"`

**Příprava:** [`main.@group:2.karta`](#symbol-e8b76555f68a1d03) s přehledem `prazdno`.

**Požadovaný assert contract:** Právě 1 řádek; text obsahuje „nejsou žádná CGM data“ a neobsahuje „offline“.

**Meze:** Komentář o dřívějším hádání je historická poznámka. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-309aa8583aa335ae"></a>
#### 8.11 Smíšené stavy: každá sekce po svém

**ID:** `SYMBOL-309aa8583aa335ae` · **Volání `test`:** ř. 332 · **Callback:** `332–347` · **Skupina:** [`main.@group:2`](#symbol-67f26922ca568f07) · **Původní název:** `míchání: failed + empty + ok vedle sebe, každá po svém`

**Příprava:** [`main.@group:2.karta`](#symbol-e8b76555f68a1d03) s přehledem `selhalo`, TIR `prazdno` a IOB `ok` s 3 body.

**Požadovaný assert contract:** Právě 3 řádky; přehled obsahuje „nenačetlo se“, TIR „zatím“ a IOB „zatím jich je 3“.

**Meze:** Ostatní sekce zůstávají `ok`. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-41dbefdfef732106"></a>
#### 8.12 Selhalo všechno: jeden společný řádek

**ID:** `SYMBOL-41dbefdfef732106` · **Volání `test`:** ř. 349 · **Callback:** `349–360` · **Skupina:** [`main.@group:2`](#symbol-67f26922ca568f07) · **Původní název:** `všechno failed ⇒ jeden společný řádek (ne šest výčitek)`

**Příprava:** [`main.@group:2.karta`](#symbol-e8b76555f68a1d03) se stavem `selhalo` u každé sekce.

**Požadovaný assert contract:** Právě 1 řádek s „nenačetly se“.

**Meze:** Název řádku se nekontroluje. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state).

<a id="symbol-4191c1ed833f7461"></a>
#### 8.13 Chyba 500 na každém endpointu: „nenačetly se“ a nikde „zatím“

**ID:** `SYMBOL-4191c1ed833f7461` · **Volání `testWidgets`:** ř. 419 · **Callback:** `420–445` · **Skupina:** [`main.@group:3`](#symbol-4dd343a67b486c91) · **Původní název:** `🔒 500 na všech endpointech ⇒ „nenačetly se", ⛔ nikde „zatím"`

**Příprava:** [`main.@group:3.pripravDi`](#symbol-a0f1fb6a9a30a6c3) s [`fakeDio`](#symbol-371148e7c335693a), kde cesty `cgm-stats`, `daily-tir`, `iob-cgm-overlay`, `stress-cgm`, `isf-estimates`, `meal-dose-stats` vracejí [`http500`](#symbol-8c5d3ce5b5af6f6e), a [`main.@group:3.pumpStranku`](#symbol-6ca2ef1df561bfec).

**Požadovaný assert contract:** Text „Co tu zatím není“ je nalezen právě jednou; v [`main.@group:3.textyKarty`](#symbol-ad03e7b12cebea29) je právě 1 text s „nenačetly se“ a žádný text neobsahuje „zatím jich je“, „nemáte“ ani „nejsou žádná CGM data“.

**Meze:** Grafy a místní dávky se nekontrolují. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state), [CALC-STATISTICS-LOCAL-DOSE-VIEW](../../technika/inzulinove-statistiky-ui.md#calc-statistics-local-dose-view), [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state).

<a id="symbol-b1b970214013ae3d"></a>
#### 8.14 Chyba 500 jen u části endpointů: „nenačetlo se“ jen u dotčených sekcí

**ID:** `SYMBOL-b1b970214013ae3d` · **Volání `testWidgets`:** ř. 447 · **Callback:** `448–484` · **Skupina:** [`main.@group:3`](#symbol-4dd343a67b486c91) · **Původní název:** `500 jen na jednom endpointu ⇒ JEN ta sekce „nenačetlo se"`

**Příprava:** [`main.@group:3.pripravDi`](#symbol-a0f1fb6a9a30a6c3) s [`fakeDio`](#symbol-371148e7c335693a): `stress-cgm` a `meal-dose-stats` vracejí [`http500`](#symbol-8c5d3ce5b5af6f6e), `daily-tir` [`dailyTirJson`](#symbol-8f008b767ef1e37b), `cgm-stats` [`cgmStatsJson`](#symbol-e32ec5a002659a09), ostatní cesty dostanou výchozí prázdný seznam; [`main.@group:3.pumpStranku`](#symbol-6ca2ef1df561bfec).

**Požadovaný assert contract:** `InfoButton` s titulkem „TIR trend po dnech“ je nalezen právě jednou; v [`main.@group:3.textyKarty`](#symbol-ad03e7b12cebea29) je právě 1 text se „Stres × Glykémie“, obsahuje „nenačetlo se“ a neobsahuje „zatím“; text s „dle kategorie“ obsahuje „nenačetlo se“, text s „IOB × Glykémie“ obsahuje „zatím jich je 0“ a žádný text neobsahuje „nenačetly se“.

**Meze:** Původní název slibuje 500 jen na 1 endpointu a „nenačetlo se“ jen u té sekce; případ ale vrací 500 na cestách `stress-cgm` (ř. 451) i `meal-dose-stats` (ř. 454) a „nenačetlo se“ očekává u stresu (ř. 472) i u kategorií (ř. 476). Platí kód (FIND-D3-2060). Graf TIR se ověřuje jen přítomností `InfoButton`. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md#calc-statistics-section-state), [CALC-STATISTICS-LOCAL-DOSE-VIEW](../../technika/inzulinove-statistiky-ui.md#calc-statistics-local-dose-view), [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state), [CALC-STATISTICS-GRAPH-ADAPTERS](../../technika/inzulinove-statistiky-ui.md#calc-statistics-graph-adapters).

### Vlastní pomocné definice a registrace

<a id="symbol-0684cc2d4adcc976"></a>
#### `MockApiClient`

**ID:** `SYMBOL-0684cc2d4adcc976` · **Umístění:** `64` · **Role:** atrapa nebo třída na oko

Atrapa `ApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používá ho helper [`main.@group:3.pripravDi`](#symbol-a0f1fb6a9a30a6c3).

<a id="symbol-371148e7c335693a"></a>
#### `fakeDio`

**ID:** `SYMBOL-371148e7c335693a` · **Umístění:** `69–93` · **Role:** pomocná definice

Doc komentář na ř. 69–70, deklarace na ř. 71: `Dio` s interceptorem, který odpoví přímo bez spojení. Pro první cestu, kterou URL končí, zavolá zadanou funkci; výsledek typu `DioException` odmítne, jiný vrátí jako 200; neuvedená cesta dostane 200 s prázdným seznamem. Podle výskytu jména ve zdroji ho používá 9 z 14 případů modulu (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.13, 8.14).

<a id="symbol-8c5d3ce5b5af6f6e"></a>
#### `http500`

**ID:** `SYMBOL-8c5d3ce5b5af6f6e` · **Umístění:** `95–104` · **Role:** pomocná definice

Doc komentář na ř. 95, deklarace na ř. 96: `DioException.badResponse` se stavem 500 a tělem `Internal Server Error`. Podle výskytu jména ve zdroji ho používají 3 z 14 případů modulu (č. 8.1, 8.13, 8.14).

<a id="symbol-6c3a44072026450e"></a>
#### `offline`

**ID:** `SYMBOL-6c3a44072026450e` · **Umístění:** `106–109` · **Role:** pomocná definice

`DioException.connectionError` s důvodem `network unreachable`. Podle výskytu jména ve zdroji ho používá 1 z 14 případů modulu (č. 8.2).

<a id="symbol-e32ec5a002659a09"></a>
#### `cgmStatsJson`

**ID:** `SYMBOL-e32ec5a002659a09` · **Umístění:** `111–127` · **Role:** pomocná definice

JSON přehledu glykémie za 7 dní: průměr 7,2 mmol/l (při 0 měřeních 0), SD 2,1, CV 29 %, GMI 6,6 %, TIR 72 %, meze TIR 4,0 a 9,0 mmol/l a zadaný počet měření (výchozí 3800). Podle výskytu jména ve zdroji ho používají 3 z 14 případů modulu (č. 8.4, 8.5, 8.14).

<a id="symbol-8f008b767ef1e37b"></a>
#### `dailyTirJson`

**ID:** `SYMBOL-8f008b767ef1e37b` · **Umístění:** `129–142` · **Role:** pomocná definice

Seznam dnů TIR: 16. 9. 2026 (TIR 71 %, průměr 7,1 mmol/l, 270 měření) a 17. 9. 2026 (TIR 66,5 %, průměr 7,6 mmol/l, 281 měření). Podle výskytu jména ve zdroji ho používají 2 z 14 případů modulu (č. 8.4, 8.14).

<a id="symbol-34c1cb9f47ce67e6"></a>
#### `main`

**ID:** `SYMBOL-34c1cb9f47ce67e6` · **Umístění:** `144–486` · **Role:** registrační kořen

Registrační kořen; nastaví výchozí časový limit testu 30 s a vypne varování drift o více databázích. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-1835fdd5223e4677"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1835fdd5223e4677` · **Volání:** ř. 153 · **Umístění:** `153–277` · **Role:** registrační kořen

Skupina `StatisticsService — tři stavy` registruje 7 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7).

<a id="symbol-67f26922ca568f07"></a>
#### `main.@group:2`

**ID:** `SYMBOL-67f26922ca568f07` · **Volání:** ř. 281 · **Umístění:** `281–361` · **Role:** registrační kořen

Skupina `chybejiciSekceStatistik — tři stavy per sekci` registruje 5 případů (č. 8.8, 8.9, 8.10, 8.11, 8.12) a definuje lokální funkci [`main.@group:2.karta`](#symbol-e8b76555f68a1d03). Při registraci definuje konstanty `ok` (počet 50), `selhalo` a `prazdno` (počet 0).

<a id="symbol-e8b76555f68a1d03"></a>
#### `main.@group:2.karta`

**ID:** `SYMBOL-e8b76555f68a1d03` · **Umístění:** `286–301` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-67f26922ca568f07)

Lokální funkce skupiny: `chybejiciSekceStatistik` se stavy sekcí přehledu glykémie, TIR po dnech, IOB, stresu, ISF a dávek podle jídla; výchozí stav je `ok`. Podle výskytu jména ve zdroji ho používá 5 z 14 případů modulu (č. 8.8, 8.9, 8.10, 8.11, 8.12).

<a id="symbol-4dd343a67b486c91"></a>
#### `main.@group:3`

**ID:** `SYMBOL-4dd343a67b486c91` · **Volání:** ř. 365 · **Umístění:** `365–485` · **Role:** registrační kořen

Skupina `InsulinStatisticsPage — 🔒 při 500 se NEŘEKNE „nemáte data"` registruje `tearDown` a 2 případy (č. 8.13, 8.14) a definuje lokální funkce [`main.@group:3.pripravDi`](#symbol-a0f1fb6a9a30a6c3), [`main.@group:3.pumpStranku`](#symbol-6ca2ef1df561bfec), [`main.@group:3.textyKarty`](#symbol-ad03e7b12cebea29).

<a id="symbol-a0f1fb6a9a30a6c3"></a>
#### `main.@group:3.pripravDi`

**ID:** `SYMBOL-a0f1fb6a9a30a6c3` · **Umístění:** `368–386` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-4dd343a67b486c91)

Lokální funkce skupiny: prázdné SharedPreferences, databáze v paměti se synchronním zavíráním proudů (komentář: kvůli nulovému časovači drift), reset `GetIt`, registrace databáze, `InsulinDoseDao`, `GlucoseReadingDao` a atrapy [`MockApiClient`](#symbol-0684cc2d4adcc976), jejíž `dio` vrací zadané `Dio`. Podle výskytu jména ve zdroji ho používají 2 z 14 případů modulu (č. 8.13, 8.14).

<a id="symbol-dc87d61f5d9cf7a5"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-dc87d61f5d9cf7a5` · **Volání:** ř. 388 · **Umístění:** `388–391` · **Role:** registrační kořen

Po každém případu reset `GetIt` a zavření databáze.

<a id="symbol-6ca2ef1df561bfec"></a>
#### `main.@group:3.pumpStranku`

**ID:** `SYMBOL-6ca2ef1df561bfec` · **Umístění:** `396–411` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-4dd343a67b486c91)

Lokální funkce skupiny: plátno 1200 × 6000 px s poměrem pixelů 1,0, `InsulinStatisticsPage` v češtině a 6× `pump` po 50 ms; komentář nad funkcí vylučuje `pumpAndSettle` kvůli animacím grafů a vysoké plátno zdůvodňuje kartou na konci seznamu. Podle výskytu jména ve zdroji ho používají 2 z 14 případů modulu (č. 8.13, 8.14).

<a id="symbol-ad03e7b12cebea29"></a>
#### `main.@group:3.textyKarty`

**ID:** `SYMBOL-ad03e7b12cebea29` · **Umístění:** `414–417` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-4dd343a67b486c91)

Lokální funkce skupiny: prostý text widgetů `RichText` na obrazovce. Podle výskytu jména ve zdroji ho používají 2 z 14 případů modulu (č. 8.13, 8.14).

## Modul 9: `tep_hc_opravneni_2026_09_21c_test.dart`

**Zdroj:** `mobile/test/tep_hc_opravneni_2026_09_21c_test.dart`

Hlavička (ř. 1–45) popisuje pole `hc_permissions_granted` v provozním tepu se 3 stavy (`true`, `false`, `null` = nevíme) a 8 hlídaných bodů: body 1–2 odpovídají případům 9.1–9.3 ([`MonitorHeartbeatReporter.buildPayload`](../mobile/monitor-heartbeat-reporter.md#symbol-64f865a3ed8c11ac), [`MonitorHeartbeatReporter.fingerprint`](../mobile/monitor-heartbeat-reporter.md#symbol-42d2efdc7b866c96) nad [`MonitorHeartbeatSnapshot`](../mobile/monitor-heartbeat-reporter.md#symbol-076efb2bbc3c477b)), bod 3 případům 9.4–9.7 ([`HealthConnectPermissionStatus.heartbeatValue`](../mobile/health-connect-sluzba.md#symbol-85b7ab5d42f66a79), [`HealthConnectPermissionStatus.fromAndroidPermissions`](../mobile/health-connect-sluzba.md#symbol-83211568cdaf7506), [`HealthConnectPermissionStatus.unknown`](../mobile/health-connect-sluzba.md#symbol-2dde23b060eac2d8)), body 4–5 případům 9.8–9.10 ([`MonitorHeartbeatReporter.cacheRuntimePermissions`](../mobile/monitor-heartbeat-reporter.md#symbol-e8d6576e78431dc2), [`MonitorHeartbeatReporter.cacheHealthConnectState`](../mobile/monitor-heartbeat-reporter.md#symbol-d3c7e551727e07e0)), bod 6 případům 9.11–9.14 ([`HealthConnectService.checkPermissions`](../mobile/health-connect-sluzba.md#symbol-b38115896d71234f)), bod 7 případům 9.15–9.17 ([`BackgroundCgmService.refreshPermissionCacheForHeartbeat`](../mobile/cgm-cache-opravneni.md#symbol-9bf088973973037e)) a bod 8 případu 9.18. Most mezi isoláty je klíč SharedPreferences `MonitorHeartbeatReporter.prefHcPermissionsGranted`; nativní kanál Health Connect a kanál `permission_handler` nahrazují obsluhy testu. Seznam mutací je historická poznámka.

### Dohledatelné test cases

<a id="symbol-011c05e4b3aa02fc"></a>
#### 9.1 `true` a `false` se pošlou pod klíčem, který zná backend

**ID:** `SYMBOL-011c05e4b3aa02fc` · **Volání `test`:** ř. 121 · **Callback:** `122–125` · **Skupina:** [`main.@group:1`](#symbol-921134ceae5d1b75) · **Původní název:** `` `true` a `false` se pošlou pod klíčem, který zná backend (0085) ``

**Příprava:** [`main.@group:1.payload`](#symbol-9d1d7f17a36ed902) s `true` a s `false`.

**Požadovaný assert contract:** `hc_permissions_granted` v payloadu je `true`, resp. `false`.

**Meze:** Že klíč zná backend (migrace 0085), je tvrzení názvu; server se nevolá. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md#payload).

<a id="symbol-61c8474e23968160"></a>
#### 9.2 Neznámý stav (`null`): klíč v payloadu chybí, není `false`

**ID:** `SYMBOL-61c8474e23968160` · **Volání `test`:** ř. 127 · **Callback:** `127–132` · **Skupina:** [`main.@group:1`](#symbol-921134ceae5d1b75) · **Původní název:** `` ⛔ `null` = nevíme ⇒ klíč v payloadu CHYBÍ, ⛔ není `false` ``

**Příprava:** [`main.@group:1.payload`](#symbol-9d1d7f17a36ed902) s `null`.

**Požadovaný assert contract:** Payload nemá klíč `hc_permissions_granted`.

**Meze:** Reakce dohledu je jen zdůvodnění v `reason`. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md#payload).

<a id="symbol-c399e3d8f47e0377"></a>
#### 9.3 Pole je v otisku stavu, takže změna jde změnovou cestou

**ID:** `SYMBOL-c399e3d8f47e0377` · **Volání `test`:** ř. 134 · **Callback:** `135–146` · **Skupina:** [`main.@group:1`](#symbol-921134ceae5d1b75) · **Původní název:** `pole je v otisku: změna projde změnovou cestou (5 min), ne za 30`

**Příprava:** [`main.@group:1.@test:3.otisk`](#symbol-df39463609041c0f) pro `true`, `false` a `null`.

**Požadovaný assert contract:** Otisk pro `true` se liší od otisku pro `false` i pro `null`; opakovaný otisk pro `true` je stejný.

**Meze:** Intervaly 5 a 30 min z názvu se neověřují; jde jen o rovnost otisků. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md#casova-brana).

<a id="symbol-f11ac9a72c91e488"></a>
#### 9.4 Všech 6 oprávnění uděleno: `true`

**ID:** `SYMBOL-f11ac9a72c91e488` · **Volání `test`:** ř. 152 · **Callback:** `152–157` · **Skupina:** [`main.@group:2`](#symbol-5244a562c31e4baf) · **Původní název:** `všech šest uděleno → true`

**Příprava:** `HealthConnectPermissionStatus.fromAndroidPermissions` s množinou `_vsech6` (6 oprávnění čtení Health Connect).

**Požadovaný assert contract:** `isGranted` i `heartbeatValue` jsou `true`.

**Meze:** Jen převod množiny; systémový dotaz se nevolá. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-a575f47fc2e63068"></a>
#### 9.5 Nic uděleno: `false`

**ID:** `SYMBOL-a575f47fc2e63068` · **Volání `test`:** ř. 159 · **Callback:** `159–162` · **Skupina:** [`main.@group:2`](#symbol-5244a562c31e4baf) · **Původní název:** `nic uděleno → false (doloženo systémem)`

**Příprava:** `fromAndroidPermissions` s prázdnou množinou.

**Požadovaný assert contract:** `heartbeatValue` je `false`.

**Meze:** Že jde o stav doložený systémem, je z názvu. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-5a9b75e63370d68f"></a>
#### 9.6 Část udělena: `false`

**ID:** `SYMBOL-5a9b75e63370d68f` · **Volání `test`:** ř. 164 · **Callback:** `165–170` · **Skupina:** [`main.@group:2`](#symbol-5244a562c31e4baf) · **Původní název:** `ČÁST uděleno → false: ten typ dat nechodí a dohled má znát příčinu`

**Příprava:** `fromAndroidPermissions` s prvními 3 oprávněními z `_vsech6`.

**Požadovaný assert contract:** `isPartial` je `true` a `heartbeatValue` `false`.

**Meze:** Která data nechodí, se nekontroluje. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-585e728e73ef5b5e"></a>
#### 9.7 Nevíme: `null`, ne `false`

**ID:** `SYMBOL-585e728e73ef5b5e` · **Volání `test`:** ř. 172 · **Callback:** `172–175` · **Skupina:** [`main.@group:2`](#symbol-5244a562c31e4baf) · **Původní název:** `nevíme → null, ⛔ ne false`

**Příprava:** `HealthConnectPermissionStatus.unknown('kanál neodpověděl')`.

**Požadovaný assert contract:** `heartbeatValue` je `null`.

**Meze:** Jen tento konstruktor. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-a10cdaa0afdcfc05"></a>
#### 9.8 `cacheRuntimePermissions` zapíše klíč Health Connect a nesáhne na Nerušit

**ID:** `SYMBOL-a10cdaa0afdcfc05` · **Volání `test`:** ř. 181 · **Callback:** `182–200` · **Skupina:** [`main.@group:3`](#symbol-b98794e143184177) · **Původní název:** `cacheRuntimePermissions píše HC klíč a ⛔ nesahá na Nerušit`

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s politikou Nerušit a aktivním obejitím Nerušit `true`; `cacheRuntimePermissions` s notifikacemi, baterií a budíky `true` a HC `false`.

**Požadovaný assert contract:** Klíč HC je `false`; klíče politiky Nerušit i obejití Nerušit zůstanou `true`.

**Meze:** Klíče runtime oprávnění se nekontrolují. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-b42cd9285a674a84"></a>
#### 9.9 `cacheRuntimePermissions` s `null` smaže starý stav Health Connect

**ID:** `SYMBOL-b42cd9285a674a84` · **Volání `test`:** ř. 202 · **Callback:** `203–216` · **Skupina:** [`main.@group:3`](#symbol-b98794e143184177) · **Původní název:** `` cacheRuntimePermissions: `null` SMAŽE starý stav (⛔ ne false) ``

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s klíčem HC `true`; `cacheRuntimePermissions` s HC `null`.

**Požadovaný assert contract:** Klíč HC v úložišti chybí.

**Meze:** Jen klíč HC. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-00c3bcfdce028301"></a>
#### 9.10 `cacheHealthConnectState` zapíše jen klíč Health Connect

**ID:** `SYMBOL-00c3bcfdce028301` · **Volání `test`:** ř. 218 · **Callback:** `218–239` · **Skupina:** [`main.@group:3`](#symbol-b98794e143184177) · **Původní název:** `cacheHealthConnectState píše JEN HC klíč`

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s notifikacemi `true` a politikou Nerušit `false`; `cacheHealthConnectState` s `granted: true`, potom s `granted: null`.

**Požadovaný assert contract:** Po prvním volání je klíč HC `true`, notifikace zůstanou `true` a politika Nerušit `false`; po druhém volání klíč HC chybí.

**Meze:** Jiné klíče než tyto se nekontrolují. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-4b96463817742544"></a>
#### 9.11 Všech 6 oprávnění uděleno: `true` v mostu

**ID:** `SYMBOL-4b96463817742544` · **Volání `test`:** ř. 245 · **Callback:** `245–254` · **Skupina:** [`main.@group:4`](#symbol-360086e97a8c7859) · **Původní název:** `vše uděleno → true v mostu`

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) prázdné, [`main.hcUdeleno`](#symbol-26646ce30ed5ab4f) s `_vsech6` a `HealthConnectService().checkPermissions()`.

**Požadovaný assert contract:** `isGranted` je `true`; po `reload` je klíč HC `true`.

**Meze:** Nativní kanál je obsluha testu. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-2e35f9b223bc5417"></a>
#### 9.12 Odebrané oprávnění přepíše dřívější `true` na `false`

**ID:** `SYMBOL-2e35f9b223bc5417` · **Volání `test`:** ř. 256 · **Callback:** `256–266` · **Skupina:** [`main.@group:4`](#symbol-360086e97a8c7859) · **Původní název:** `odebrané oprávnění PŘEPÍŠE starou zelenou na false`

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s klíčem HC `true`, [`main.hcUdeleno`](#symbol-26646ce30ed5ab4f) s prvními 2 oprávněními z `_vsech6` a `checkPermissions()`.

**Požadovaný assert contract:** Po `reload` je klíč HC `false`.

**Meze:** Vrácený stav se nekontroluje. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-ce262593a0b5e471"></a>
#### 9.13 Chyba dotazu: dřívější `true` se smaže a `false` se nezapíše

**ID:** `SYMBOL-ce262593a0b5e471` · **Volání `test`:** ř. 268 · **Callback:** `269–283` · **Skupina:** [`main.@group:4`](#symbol-360086e97a8c7859) · **Původní název:** `` chyba dotazu → ⟨nevíme⟩: starý `true` se SMAŽE, ⛔ nezapíše se false ``

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s klíčem HC `true`; [`main.mockHc`](#symbol-e971227c0bc1382a) s obsluhou, která na `isAvailable` vrátí `true` a jinak hodí `PlatformException` s kódem `HC_ERROR`; `checkPermissions()`.

**Požadovaný assert contract:** `isUnknown` je `true`; po `reload` klíč HC chybí.

**Meze:** Text chyby se nekontroluje. Stav „nevíme“ tu vrací větev chyby dotazu v `HealthConnectService._readPermissionStatusUnguarded` (kód karty); pojistka `_guarded` volání propustí, protože obsluha na `isAvailable` vrací `true`. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-a53a029421995693"></a>
#### 9.14 Bez kanálu: stav nevíme a nic se nehodí

**ID:** `SYMBOL-a53a029421995693` · **Volání `test`:** ř. 285 · **Callback:** `285–293` · **Skupina:** [`main.@group:4`](#symbol-360086e97a8c7859) · **Původní název:** `bez kanálu (background isolát) → ⟨nevíme⟩, nic nehodí`

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s klíčem HC `false`, bez obsluhy nativního kanálu; `checkPermissions()`.

**Požadovaný assert contract:** Volání se dokončí (`completes`); po `reload` klíč HC chybí.

**Meze:** Vrácený stav se nekontroluje; `MissingPluginException` je jen komentář. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-11f681013d5637f4"></a>
#### 9.15 Obnova cache přečte Health Connect přes nativní kanál a uloží doložené `false`

**ID:** `SYMBOL-11f681013d5637f4` · **Volání `test`:** ř. 299 · **Callback:** `299–311` · **Skupina:** [`main.@group:5`](#symbol-9ece44baf2fa927c) · **Původní název:** `` přečte HC přes nativní kanál a uloží doložené `false` ``

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s klíčem HC `true`, [`main.mockRuntimeVseUdeleno`](#symbol-63525b5f5062fe9e), [`main.hcUdeleno`](#symbol-26646ce30ed5ab4f) s prázdným seznamem a `BackgroundCgmService.refreshPermissionCacheForHeartbeat()`.

**Požadovaný assert contract:** Po `reload` je klíč HC `false` a klíč notifikací `true`.

**Meze:** Ostatní runtime klíče se nekontrolují. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-c2b71ec574780ed5"></a>
#### 9.16 Obnova cache se všemi oprávněními: `true`

**ID:** `SYMBOL-c2b71ec574780ed5` · **Volání `test`:** ř. 313 · **Callback:** `313–322` · **Skupina:** [`main.@group:5`](#symbol-9ece44baf2fa927c) · **Původní název:** `vše uděleno → true`

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) prázdné, [`main.mockRuntimeVseUdeleno`](#symbol-63525b5f5062fe9e), [`main.hcUdeleno`](#symbol-26646ce30ed5ab4f) s `_vsech6` a `refreshPermissionCacheForHeartbeat()`.

**Požadovaný assert contract:** Po `reload` je klíč HC `true`.

**Meze:** Runtime klíče se nekontrolují. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy), [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-1dce1a244c3d42a6"></a>
#### 9.17 Bez kanálu Health Connect: klíč smazán, runtime oprávnění se zapíšou

**ID:** `SYMBOL-1dce1a244c3d42a6` · **Volání `test`:** ř. 324 · **Callback:** `325–340` · **Skupina:** [`main.@group:5`](#symbol-9ece44baf2fa927c) · **Původní název:** `bez HC kanálu → ⟨nevíme⟩ (klíč smazán), runtime oprávnění se zapíšou dál`

**Příprava:** [`main.prefsWith`](#symbol-c7e5c53d36c949a0) s klíčem HC `true`, [`main.mockRuntimeVseUdeleno`](#symbol-63525b5f5062fe9e), bez obsluhy kanálu HC; `refreshPermissionCacheForHeartbeat()`.

**Požadovaný assert contract:** Volání se dokončí; po `reload` klíč HC chybí a klíč přesných budíků je `true`.

**Meze:** Klíče notifikací a baterie se nekontrolují. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-76e23fd1813a8545"></a>
#### 9.18 Snímek tepu čte klíč Health Connect z mostu

**ID:** `SYMBOL-76e23fd1813a8545` · **Volání `test`:** ř. 346 · **Callback:** `346–364` · **Skupina:** [`main.@group:6`](#symbol-0b5f4b3fe0128597) · **Původní název:** `` _bgSendHeartbeat čte `prefHcPermissionsGranted` z mostu ``

**Příprava:** Čte text souboru `lib/core/services/background_cgm_service.dart`; najde začátek `final snapshot = MonitorHeartbeatSnapshot(` a konec `MonitorHeartbeatReporter.reportIfDue`.

**Požadovaný assert contract:** Začátek má index větší než 0 a úsek se sloučenými mezerami obsahuje `hcPermissionsGranted: cachedBool(MonitorHeartbeatReporter.prefHcPermissionsGranted)`.

**Meze:** Textová kontrola zdroje, ne běh; `_bgSendHeartbeat` se nevolá a tato část souboru se zde nečetla. Vazba: textová kontrola zdrojového souboru služby; funkce tepu se nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-98c5e4f889e2705b"></a>
#### `main`

**ID:** `SYMBOL-98c5e4f889e2705b` · **Umístění:** `75–366` · **Role:** registrační kořen

Registrační kořen; inicializuje testovací binding a drží `messenger` pro obsluhy kanálů. Lokální `void main()` registruje `tearDown` a 6 skupin a definuje lokální funkce [`main.prefsWith`](#symbol-c7e5c53d36c949a0), [`main.mockHc`](#symbol-e971227c0bc1382a), [`main.hcUdeleno`](#symbol-26646ce30ed5ab4f), [`main.mockRuntimeVseUdeleno`](#symbol-63525b5f5062fe9e); volajícím je testovací framework.

<a id="symbol-c7e5c53d36c949a0"></a>
#### `main.prefsWith`

**ID:** `SYMBOL-c7e5c53d36c949a0` · **Umístění:** `80–83` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-98c5e4f889e2705b)

Lokální funkce `main`: nastaví počáteční hodnoty SharedPreferences a vrátí instanci. Podle výskytu jména ve zdroji ho používá 10 z 18 případů modulu (č. 9.8, 9.9, 9.10, 9.11, 9.12, 9.13, 9.14, 9.15, 9.16, 9.17).

<a id="symbol-e971227c0bc1382a"></a>
#### `main.mockHc`

**ID:** `SYMBOL-e971227c0bc1382a` · **Umístění:** `86–88` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-98c5e4f889e2705b)

Lokální funkce `main`: nastaví zadanou obsluhu nativního kanálu Health Connect; `null` obsluhu zruší (podle komentáře kanál v isolátu neexistuje). Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 9.13); dále helper [`main.hcUdeleno`](#symbol-26646ce30ed5ab4f), registrace [`main.@tearDown:1`](#symbol-d5c5217eebfed682).

<a id="symbol-26646ce30ed5ab4f"></a>
#### `main.hcUdeleno`

**ID:** `SYMBOL-26646ce30ed5ab4f` · **Umístění:** `91–95` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-98c5e4f889e2705b)

Lokální funkce `main`: přes [`main.mockHc`](#symbol-e971227c0bc1382a) nastaví obsluhu, která na `isAvailable` vrátí `true`, na `getGrantedPermissions` zadaný seznam a jinak `null`. Podle výskytu jména ve zdroji ho používají 4 z 18 případů modulu (č. 9.11, 9.12, 9.15, 9.16).

<a id="symbol-63525b5f5062fe9e"></a>
#### `main.mockRuntimeVseUdeleno`

**ID:** `SYMBOL-63525b5f5062fe9e` · **Umístění:** `99–104` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-98c5e4f889e2705b)

Lokální funkce `main`: obsluha kanálu `permission_handler`, která na `checkPermissionStatus` vrátí 1 (podle komentáře `granted`) a jinak `null`. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 9.15, 9.16, 9.17).

<a id="symbol-d5c5217eebfed682"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-d5c5217eebfed682` · **Volání:** ř. 106 · **Umístění:** `106–109` · **Role:** registrační kořen

Po každém případu zruší obsluhu nativního kanálu přes [`main.mockHc`](#symbol-e971227c0bc1382a) a obsluhu kanálu `permission_handler`.

<a id="symbol-921134ceae5d1b75"></a>
#### `main.@group:1`

**ID:** `SYMBOL-921134ceae5d1b75` · **Volání:** ř. 113 · **Umístění:** `113–147` · **Role:** registrační kořen

Skupina `buildPayload / fingerprint` registruje 3 případy (č. 9.1, 9.2, 9.3) a definuje lokální funkci [`main.@group:1.payload`](#symbol-9d1d7f17a36ed902).

<a id="symbol-9d1d7f17a36ed902"></a>
#### `main.@group:1.payload`

**ID:** `SYMBOL-9d1d7f17a36ed902` · **Umístění:** `114–119` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-921134ceae5d1b75)

Lokální funkce skupiny: `MonitorHeartbeatReporter.buildPayload` pro snímek se zadaným stavem HC, `deviceId` `itest` a časem 21. 9. 2026 12:00 UTC. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 9.1, 9.2).

<a id="symbol-df39463609041c0f"></a>
#### `main.@group:1.@test:3.otisk`

**ID:** `SYMBOL-df39463609041c0f` · **Umístění:** `136–141` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:1.@test:3`](#symbol-c399e3d8f47e0377)

Lokální funkce případu 9.3 (volání ř. 142–145): `MonitorHeartbeatReporter.fingerprint` snímku se zapnutým dohledem a zadaným stavem HC.

<a id="symbol-5244a562c31e4baf"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5244a562c31e4baf` · **Volání:** ř. 151 · **Umístění:** `151–176` · **Role:** registrační kořen

Skupina `HealthConnectPermissionStatus.heartbeatValue` registruje 4 případy (č. 9.4, 9.5, 9.6, 9.7).

<a id="symbol-b98794e143184177"></a>
#### `main.@group:3`

**ID:** `SYMBOL-b98794e143184177` · **Volání:** ř. 180 · **Umístění:** `180–240` · **Role:** registrační kořen

Skupina `most v SharedPreferences` registruje 3 případy (č. 9.8, 9.9, 9.10).

<a id="symbol-360086e97a8c7859"></a>
#### `main.@group:4`

**ID:** `SYMBOL-360086e97a8c7859` · **Volání:** ř. 244 · **Umístění:** `244–294` · **Role:** registrační kořen

Skupina `HealthConnectService.checkPermissions() → most` registruje 4 případy (č. 9.11, 9.12, 9.13, 9.14).

<a id="symbol-9ece44baf2fa927c"></a>
#### `main.@group:5`

**ID:** `SYMBOL-9ece44baf2fa927c` · **Volání:** ř. 298 · **Umístění:** `298–341` · **Role:** registrační kořen

Skupina `refreshPermissionCacheForHeartbeat — hlavní isolát` registruje 3 případy (č. 9.15, 9.16, 9.17).

<a id="symbol-0b5f4b3fe0128597"></a>
#### `main.@group:6`

**ID:** `SYMBOL-0b5f4b3fe0128597` · **Volání:** ř. 345 · **Umístění:** `345–365` · **Role:** registrační kořen

Skupina `napojení snímku tepu` registruje 1 případ (č. 9.18).

## Modul 10: `tep_opravneni_resume_2026_09_21_test.dart`

**Zdroj:** `mobile/test/tep_opravneni_resume_2026_09_21_test.dart`

Hlavička (ř. 1–36) popisuje obnovu cache runtime oprávnění (notifikace, baterie bez omezení, přesné budíky) pro provozní tep při návratu do popředí a 5 hlídaných bodů: body 1–2 odpovídají případům 10.1–10.2 ([`MonitorHeartbeatReporter.cacheRuntimePermissions`](../mobile/monitor-heartbeat-reporter.md#symbol-e8d6576e78431dc2)), body 3–4 případům 10.3–10.5 ([`BackgroundCgmService.refreshPermissionCacheForHeartbeat`](../mobile/cgm-cache-opravneni.md#symbol-9bf088973973037e)) a bod 5 případu 10.6. Kanál `permission_handler` nahrazuje obsluha z lokální funkce [`main.mockPermissions`](#symbol-a93b8d0aa89c1f34). Hodnotící věta hlavičky o falešné zelené je zdůvodnění autora testu; seznam mutací je historická poznámka.

### Dohledatelné test cases

<a id="symbol-169e718a4d39472c"></a>
#### 10.1 Zapíše runtime klíče a nesáhne na stav Nerušit

**ID:** `SYMBOL-169e718a4d39472c` · **Volání `test`:** ř. 89 · **Callback:** `89–121` · **Skupina:** [`main.@group:1`](#symbol-c0740b5b880e3c97) · **Původní název:** `zapíše tři runtime klíče a ⛔ NESAHÁ na stav Nerušit`

**Příprava:** [`main.prefsWith`](#symbol-a33b3cd3e4b00a2f) s politikou Nerušit a obejitím Nerušit `true` a starými notifikacemi `true`; `cacheRuntimePermissions` s notifikacemi `false`, baterií `true`, budíky `false` a HC `null`.

**Požadovaný assert contract:** Notifikace `false`, baterie `true`, přesné budíky `false`; politika i obejití Nerušit zůstanou `true` a čas uložení cache (`prefPermCachedAtMs`) není `null`.

**Meze:** Klíč HC se tu nekontroluje (podle komentáře ho hlídá modul 9). Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-5cf79ed46c28a2b5"></a>
#### 10.2 Neznámý stav (`null`) znamená chybějící klíč, ne `false`

**ID:** `SYMBOL-5cf79ed46c28a2b5` · **Volání `test`:** ř. 123 · **Callback:** `123–143` · **Skupina:** [`main.@group:1`](#symbol-c0740b5b880e3c97) · **Původní název:** `` `null` („nevím") = CHYBĚJÍCÍ klíč, ⛔ ne `false` ``

**Příprava:** [`main.prefsWith`](#symbol-a33b3cd3e4b00a2f) se starými přesnými budíky `true`; `cacheRuntimePermissions` se všemi hodnotami `null`.

**Požadovaný assert contract:** Klíče notifikací, baterie i přesných budíků v úložišti chybějí.

**Meze:** Klíče Nerušit se nekontrolují. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-ede75c86a312b2dc"></a>
#### 10.3 Obnova přečte plugin a uloží skutečný stav včetně `false`

**ID:** `SYMBOL-ede75c86a312b2dc` · **Volání `test`:** ř. 147 · **Callback:** `148–172` · **Skupina:** [`main.@group:2`](#symbol-cbffca5e4fcab1bd) · **Původní název:** `` přečte plugin a uloží skutečný stav (vč. doloženého `false`) ``

**Příprava:** [`main.prefsWith`](#symbol-a33b3cd3e4b00a2f) s politikou Nerušit `true` a obejitím `false`; [`main.mockPermissions`](#symbol-a93b8d0aa89c1f34) s notifikacemi uděleno, baterií odepřeno a budíky uděleno; `BackgroundCgmService.refreshPermissionCacheForHeartbeat()`.

**Požadovaný assert contract:** Po `reload` jsou notifikace `true`, baterie `false` a přesné budíky `true`; politika Nerušit zůstane `true` a obejití `false`.

**Meze:** Kanál Health Connect nemá obsluhu; klíč HC se nekontroluje. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-2f8a82c77021658e"></a>
#### 10.4 Odebrané oprávnění po návratu do popředí přepíše dřívější `true`

**ID:** `SYMBOL-2f8a82c77021658e` · **Volání `test`:** ř. 174 · **Callback:** `175–194` · **Skupina:** [`main.@group:2`](#symbol-cbffca5e4fcab1bd) · **Původní název:** `odebrané oprávnění po návratu do popředí PŘEPÍŠE starou zelenou`

**Příprava:** [`main.prefsWith`](#symbol-a33b3cd3e4b00a2f) s notifikacemi, baterií i budíky `true`; [`main.mockPermissions`](#symbol-a93b8d0aa89c1f34) s notifikacemi odepřeno, baterií a budíky uděleno; `refreshPermissionCacheForHeartbeat()`.

**Požadovaný assert contract:** Po `reload` jsou notifikace `false`.

**Meze:** Ostatní klíče se nekontrolují. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-d0c093c63d194e3e"></a>
#### 10.5 Bez pluginu se nic nehodí a uloží se „nevím“

**ID:** `SYMBOL-d0c093c63d194e3e` · **Volání `test`:** ř. 196 · **Callback:** `196–214` · **Skupina:** [`main.@group:2`](#symbol-cbffca5e4fcab1bd) · **Původní název:** `bez pluginu nic nehodí a uloží „nevím" (chybějící klíč)`

**Příprava:** [`main.prefsWith`](#symbol-a33b3cd3e4b00a2f) s notifikacemi `true`, bez obsluhy kanálu; `refreshPermissionCacheForHeartbeat()`.

**Požadovaný assert contract:** Volání se dokončí (`completes`); po `reload` chybějí klíče notifikací, baterie i přesných budíků.

**Meze:** `MissingPluginException` je jen komentář. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-f758609bddd14803"></a>
#### 10.6 `MainScaffold` volá obnovu při návratu do popředí

**ID:** `SYMBOL-f758609bddd14803` · **Volání `test`:** ř. 218 · **Callback:** `218–235` · **Skupina:** [`main.@group:3`](#symbol-105a1b2070085265) · **Původní název:** `` MainScaffold volá refresh při `resumed` ``

**Příprava:** Čte text souboru `lib/presentation/widgets/main_scaffold.dart`; úsek od `void didChangeAppLifecycleState(` po `Future<void> _showPendingNotification`.

**Požadovaný assert contract:** Začátek má index větší než 0; úsek obsahuje `AppLifecycleState.resumed` a `BackgroundCgmService.refreshPermissionCacheForHeartbeat()`.

**Meze:** Textová kontrola zdroje, ne běh; že volání je ve větvi `resumed`, test nerozlišuje, kontroluje jen přítomnost textu `resumed` i volání obnovy v úseku. Vazba: textová kontrola zdrojového souboru; obnova cache se nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-cd3ab8d0bdd68f7e"></a>
#### `main`

**ID:** `SYMBOL-cd3ab8d0bdd68f7e` · **Umístění:** `60–237` · **Role:** registrační kořen

Registrační kořen; inicializuje testovací binding. Lokální `void main()` registruje `tearDown` a 3 skupiny a definuje lokální funkce [`main.prefsWith`](#symbol-a33b3cd3e4b00a2f), [`main.mockPermissions`](#symbol-a93b8d0aa89c1f34); volajícím je testovací framework.

<a id="symbol-a33b3cd3e4b00a2f"></a>
#### `main.prefsWith`

**ID:** `SYMBOL-a33b3cd3e4b00a2f` · **Umístění:** `63–67` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-cd3ab8d0bdd68f7e)

Lokální funkce `main`: nastaví počáteční hodnoty SharedPreferences, zruší statickou instanci (`resetStatic`) a vrátí novou. Podle výskytu jména ve zdroji ho používá 5 z 6 případů modulu (č. 10.1, 10.2, 10.3, 10.4, 10.5).

<a id="symbol-a93b8d0aa89c1f34"></a>
#### `main.mockPermissions`

**ID:** `SYMBOL-a93b8d0aa89c1f34` · **Umístění:** `69–81` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-cd3ab8d0bdd68f7e)

Lokální funkce `main`: obsluha kanálu `permission_handler`, která na `checkPermissionStatus` vrátí stav ze zadané mapy podle čísla oprávnění a pro chybějící číslo hodí `PlatformException`; jiná volání vrátí `null`. Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 10.3, 10.4).

<a id="symbol-b0eed98b68b74816"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-b0eed98b68b74816` · **Volání:** ř. 83 · **Umístění:** `83–86` · **Role:** registrační kořen

Po každém případu zruší obsluhu kanálu `permission_handler`.

<a id="symbol-c0740b5b880e3c97"></a>
#### `main.@group:1`

**ID:** `SYMBOL-c0740b5b880e3c97` · **Volání:** ř. 88 · **Umístění:** `88–144` · **Role:** registrační kořen

Skupina `cacheRuntimePermissions — úzký zápis mostu` registruje 2 případy (č. 10.1, 10.2).

<a id="symbol-cbffca5e4fcab1bd"></a>
#### `main.@group:2`

**ID:** `SYMBOL-cbffca5e4fcab1bd` · **Volání:** ř. 146 · **Umístění:** `146–215` · **Role:** registrační kořen

Skupina `refreshPermissionCacheForHeartbeat — hlavní isolát` registruje 3 případy (č. 10.3, 10.4, 10.5).

<a id="symbol-105a1b2070085265"></a>
#### `main.@group:3`

**ID:** `SYMBOL-105a1b2070085265` · **Volání:** ř. 217 · **Umístění:** `217–236` · **Role:** registrační kořen

Skupina `napojení na návrat do popředí` registruje 1 případ (č. 10.6).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-8b91858c3dccb165"></a>`SYMBOL-8b91858c3dccb165` · 47 | `main.@setUp:1.@when:1`, `when` (výběr stubovaného volání) | [registrace `main.@setUp:1`](#symbol-301c91deca73f275) | Vybere volání `notifier.setLocale(any())`. |
| <a id="symbol-f014e2c90ebcf46c"></a>`SYMBOL-f014e2c90ebcf46c` · 47 | `main.@setUp:1.@thenAnswer:1`, `thenAnswer` (odpověď stubu) | [registrace `main.@setUp:1`](#symbol-301c91deca73f275) | Na `setLocale` odpoví prázdnou asynchronní akcí. |
| <a id="symbol-1aab0ba269315d94"></a>`SYMBOL-1aab0ba269315d94` · 49 | `main.@setUp:1.@thenAnswer:2`, `thenAnswer` (odpověď stubu) | [registrace `main.@setUp:1`](#symbol-301c91deca73f275) | Na `getProfile` vrátí `null`. |
| <a id="symbol-81948969ef275095"></a>`SYMBOL-81948969ef275095` · 49 | `main.@setUp:1.@when:2`, `when` (výběr stubovaného volání) | [registrace `main.@setUp:1`](#symbol-301c91deca73f275) | Vybere volání `profile.getProfile()`. |
| <a id="symbol-1db6bc08d2017744"></a>`SYMBOL-1db6bc08d2017744` · 50 | `main.@setUp:1.@when:3`, `when` (výběr stubovaného volání) | [registrace `main.@setUp:1`](#symbol-301c91deca73f275) | Vybere volání `profile.updateProfile(any())`. |
| <a id="symbol-4cf562b02205a26e"></a>`SYMBOL-4cf562b02205a26e` · 51 | `main.@setUp:1.@thenAnswer:3`, `thenAnswer` (odpověď stubu) | [registrace `main.@setUp:1`](#symbol-301c91deca73f275) | Na `updateProfile` vrátí prázdnou mapu. |
| <a id="symbol-4fc5808011aed2d7"></a>`SYMBOL-4fc5808011aed2d7` · 71 | `main.host.@builder:1`, pojmenovaný argument `builder` | [helper `main.host`](#symbol-8726e6b98255e7df) | Vrátí `const ThresholdsStep().build(context)`. |
| <a id="symbol-e2e1e11da1e28727"></a>`SYMBOL-e2e1e11da1e28727` · 124 | `main.@testWidgets:3.@verify:1`, `verify` (ověření volání) | [případ 1.3 `main.@testWidgets:3`](#symbol-b49794897aae113a) | Ověří volání `settings.setAlertRisingThreshold(captureAny())` na atrapě nastavení; případ z něj čte zachycené hodnoty. |
| <a id="symbol-2a2b9c90add24996"></a>`SYMBOL-2a2b9c90add24996` · 128 | `main.@testWidgets:3.@every:1`, predikát `every` | [případ 1.3 `main.@testWidgets:3`](#symbol-b49794897aae113a) | Pro zachycenou hodnotu vrací, zda je nejvýš 20. |
| <a id="symbol-c1d4f39873967fda"></a>`SYMBOL-c1d4f39873967fda` · 193 | `main.@group:3.@test:1.@map:1`, `map` | [případ 2.12 `main.@group:3.@test:1`](#symbol-dcb05f0cfa784ab4) | Z řádku vybere klíč (`r.key`). |
| <a id="symbol-99f60712c27ecb08"></a>`SYMBOL-99f60712c27ecb08` · 203 | `main.@group:3.@test:2.@map:1`, `map` | [případ 2.13 `main.@group:3.@test:2`](#symbol-a1e394a5eb2ca4a4) | Z řádku vybere klíč (`r.key`). |
| <a id="symbol-520a009fed95fea1"></a>`SYMBOL-520a009fed95fea1` · 211 | `main.@group:3.@test:3.@map:1`, `map` | [případ 2.14 `main.@group:3.@test:3`](#symbol-88fb27ba102ce1a7) | Z řádku záložního seznamu pro Android vybere klíč. |
| <a id="symbol-62687cb58487923c"></a>`SYMBOL-62687cb58487923c` · 217 | `main.@group:3.@test:3.@map:2`, `map` | [případ 2.14 `main.@group:3.@test:3`](#symbol-88fb27ba102ce1a7) | Z řádku záložního seznamu mimo Android vybere klíč. |
| <a id="symbol-3f9848e7a1b96976"></a>`SYMBOL-3f9848e7a1b96976` · 164–167 | `main.@group:2.@group:1.@setUp:1.@thenAnswer:1`, `thenAnswer` (odpověď stubu) | [registrace `main.@group:2.@group:1.@setUp:1`](#symbol-f3250bea47eb1779) | Na `api.list` vrátí prázdné položky i návrhy. |
| <a id="symbol-324b67a96797b412"></a>`SYMBOL-324b67a96797b412` · 169 | `main.@group:2.@group:1.@setUp:1.@when:1`, `when` (výběr stubovaného volání) | [registrace `main.@group:2.@group:1.@setUp:1`](#symbol-f3250bea47eb1779) | Vybere volání `api.putAll(any())`. |
| <a id="symbol-7138bd31ebfe7c1e"></a>`SYMBOL-7138bd31ebfe7c1e` · 170 | `main.@group:2.@group:1.@setUp:1.@thenAnswer:2`, `thenAnswer` (odpověď stubu) | [registrace `main.@group:2.@group:1.@setUp:1`](#symbol-f3250bea47eb1779) | Na `putAll` vrátí prázdný seznam. |
| <a id="symbol-d8a43239a06ce10e"></a>`SYMBOL-d8a43239a06ce10e` · 173 | `main.@group:2.@group:1.@setUp:1.@when:2`, `when` (výběr stubovaného volání) | [registrace `main.@group:2.@group:1.@setUp:1`](#symbol-f3250bea47eb1779) | Vybere getter `connectivity.isOnline` (stub vrací `false`). |
| <a id="symbol-b17ef74601f8e63d"></a>`SYMBOL-b17ef74601f8e63d` · 416 | `main.@group:6.@setUp:1.@when:1`, `when` (výběr stubovaného volání) | [registrace `main.@group:6.@setUp:1`](#symbol-a81cb327b36ac918) | Vybere volání `api.putAll(any())`. |
| <a id="symbol-5be28d2d22039fdc"></a>`SYMBOL-5be28d2d22039fdc` · 416–421 | `main.@group:6.@setUp:1.@thenAnswer:1`, `thenAnswer` (odpověď stubu) | [registrace `main.@group:6.@setUp:1`](#symbol-a81cb327b36ac918) | Uloží první poziční argument jako serverovou kopii a vrátí prázdný seznam. |
| <a id="symbol-5627b473f340398f"></a>`SYMBOL-5627b473f340398f` · 422 | `main.@group:6.@setUp:1.@when:2`, `when` (výběr stubovaného volání) | [registrace `main.@group:6.@setUp:1`](#symbol-a81cb327b36ac918) | Vybere volání `api.list(limit: any(named: 'limit'))`. |
| <a id="symbol-5047da857a071646"></a>`SYMBOL-5047da857a071646` · 423–425 | `main.@group:6.@setUp:1.@thenAnswer:2`, `thenAnswer` (odpověď stubu) | [registrace `main.@group:6.@setUp:1`](#symbol-a81cb327b36ac918) | Vrátí prázdný seznam, je-li nastaveno smazání na serveru, jinak serverovou kopii. |
| <a id="symbol-2670bf789e69bb0d"></a>`SYMBOL-2670bf789e69bb0d` · 446 | `main.@group:6.@test:1.@when:1`, `when` (výběr stubovaného volání) | [případ 3.19 `main.@group:6.@test:1`](#symbol-aa358cac378b9415) | Vybere volání `api.delete(any())` (stub hází výpadek). |
| <a id="symbol-732c866fdc2f2622"></a>`SYMBOL-732c866fdc2f2622` · 453 | `main.@group:6.@test:1.@when:2`, `when` (výběr stubovaného volání) | [případ 3.19 `main.@group:6.@test:1`](#symbol-aa358cac378b9415) | Znovu vybere volání `api.delete(any())` pro úspěšnou odpověď. |
| <a id="symbol-b96aca33b3160cc6"></a>`SYMBOL-b96aca33b3160cc6` · 453–455 | `main.@group:6.@test:1.@thenAnswer:1`, `thenAnswer` (odpověď stubu) | [případ 3.19 `main.@group:6.@test:1`](#symbol-aa358cac378b9415) | Nastaví smazání na serveru. |
| <a id="symbol-c58aa7cba7689a26"></a>`SYMBOL-c58aa7cba7689a26` · 463 | `main.@group:6.@test:1.@verify:1`, `verify` (ověření volání) | [případ 3.19 `main.@group:6.@test:1`](#symbol-aa358cac378b9415) | Ověří volání `api.delete(s.id)`; počet volání musí být nejméně 2. |
| <a id="symbol-ff60a80cb3e044dd"></a>`SYMBOL-ff60a80cb3e044dd` · 473 | `main.@group:6.@test:2.@when:1`, `when` (výběr stubovaného volání) | [případ 3.20 `main.@group:6.@test:2`](#symbol-579f79020e1c2203) | Vybere volání `api.delete(any())` (stub hází výpadek). |
| <a id="symbol-acae516ccaa4448c"></a>`SYMBOL-acae516ccaa4448c` · 489 | `main.@group:6.@test:3.@when:1`, `when` (výběr stubovaného volání) | [případ 3.21 `main.@group:6.@test:3`](#symbol-d9d402e89aec6565) | Vybere volání `api.delete(any())` (stub hází odpověď 404). |
| <a id="symbol-7aa30a6344ab5212"></a>`SYMBOL-7aa30a6344ab5212` · 512 | `main.@group:7.@setUp:1.@when:1`, `when` (výběr stubovaného volání) | [registrace `main.@group:7.@setUp:1`](#symbol-96098172e791c464) | Vybere volání `dio.get(any())`. |
| <a id="symbol-3180174e4ba474dd"></a>`SYMBOL-3180174e4ba474dd` · 513–519 | `main.@group:7.@setUp:1.@thenAnswer:1`, `thenAnswer` (odpověď stubu) | [registrace `main.@group:7.@setUp:1`](#symbol-96098172e791c464) | Vrátí odpověď 200 se zásobou senzorů (id 7, množství 3). |
| <a id="symbol-b5845af31d876ef0"></a>`SYMBOL-b5845af31d876ef0` · 543–546 | `main.@group:7.@testWidgets:1.@when:1`, `when` (výběr stubovaného volání) | [případ 3.23 `main.@group:7.@testWidgets:1`](#symbol-be1fc19dd09e761b) | Vybere volání `dio.post(any(), options: any(named: 'options'))`. |
| <a id="symbol-fd890ae072098ea6"></a>`SYMBOL-fd890ae072098ea6` · 547–562 | `main.@group:7.@testWidgets:1.@thenAnswer:1`, `thenAnswer` (odpověď stubu) | [případ 3.23 `main.@group:7.@testWidgets:1`](#symbol-be1fc19dd09e761b) | Přidá hlavičku `Idempotency-Key` z `options` do seznamu a zvýší počet pokusů; první pokus hází `DioException` typu `receiveTimeout`, další vrátí 200 s množstvím 2. |
| <a id="symbol-7d86d7a26449e072"></a>`SYMBOL-7d86d7a26449e072` · 565–568 | `main.@group:7.@testWidgets:1.@runAsync:1`, `runAsync` (reálný čas) | [případ 3.23 `main.@group:7.@testWidgets:1`](#symbol-be1fc19dd09e761b) | Zavolá `addSensor` (start před 1 h, 14 dní) na `SensorSessionService` z `GetIt`. |
| <a id="symbol-62eac6155d69b157"></a>`SYMBOL-62eac6155d69b157` · 53–59 | `main.mockExactAlarm.@setMockMethodCallHandler:1`, obsluha `setMockMethodCallHandler` | [helper `main.mockExactAlarm`](#symbol-913aeef5b387eacc) | Na `checkPermissionStatus` s argumentem `_permExactAlarm` vrátí zadaný stav, jiné volání hodí `PlatformException` s kódem `unexpected`. |
| <a id="symbol-5e15574779f95872"></a>`SYMBOL-5e15574779f95872` · 64–81 | `fakeDio.@onRequest:1`, pojmenovaný argument `onRequest` | [helper `fakeDio`](#symbol-894ef952ade9fa3d) | Projde mapu cest; při shodě konce cesty zavolá funkci a `DioException` odmítne, jiný výsledek vrátí jako 200; jinak vrátí 200 s prázdným seznamem. |
| <a id="symbol-a1b0623880f032e8"></a>`SYMBOL-a1b0623880f032e8` · 134 | `main.@group:1.@callback:1`, hodnota mapy `sekce` (`callback`) | [registrace `main.@group:1`](#symbol-685da803b5040f48) | Zavolá [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) se zadaným stavem jen u sekce `cgmStats`. |
| <a id="symbol-d2fecf39bcc18783"></a>`SYMBOL-d2fecf39bcc18783` · 135 | `main.@group:1.@callback:2`, hodnota mapy `sekce` (`callback`) | [registrace `main.@group:1`](#symbol-685da803b5040f48) | Zavolá [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) se zadaným stavem jen u sekce `dailyTir`. |
| <a id="symbol-ff907527b4d94e0c"></a>`SYMBOL-ff907527b4d94e0c` · 136 | `main.@group:1.@callback:3`, hodnota mapy `sekce` (`callback`) | [registrace `main.@group:1`](#symbol-685da803b5040f48) | Zavolá [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) se zadaným stavem jen u sekce `iobCgm`. |
| <a id="symbol-a9c0ed2f6845ceec"></a>`SYMBOL-a9c0ed2f6845ceec` · 137 | `main.@group:1.@callback:4`, hodnota mapy `sekce` (`callback`) | [registrace `main.@group:1`](#symbol-685da803b5040f48) | Zavolá [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) se zadaným stavem jen u sekce `stressCgm`. |
| <a id="symbol-3312e10309b38965"></a>`SYMBOL-3312e10309b38965` · 138 | `main.@group:1.@callback:5`, hodnota mapy `sekce` (`callback`) | [registrace `main.@group:1`](#symbol-685da803b5040f48) | Zavolá [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) se zadaným stavem jen u sekce `isf`. |
| <a id="symbol-ec927ddc63e45205"></a>`SYMBOL-ec927ddc63e45205` · 139 | `main.@group:1.@callback:6`, hodnota mapy `sekce` (`callback`) | [registrace `main.@group:1`](#symbol-685da803b5040f48) | Zavolá [`main.@group:1.karta`](#symbol-4c8f67deb7e8debd) se zadaným stavem jen u sekce `mealDose`. |
| <a id="symbol-71d11c23f6ddd110"></a>`SYMBOL-71d11c23f6ddd110` · 184 | `main.@group:2.pripravDi.@when:1`, `when` (výběr stubovaného volání) | [helper `main.@group:2.pripravDi`](#symbol-e8b9a5573ac0d94c) | Vybere getter `api.dio` (stub vrací zadané `Dio`). |
| <a id="symbol-45e08d47bd30154e"></a>`SYMBOL-45e08d47bd30154e` · 212 | `main.@group:2.grafTir.@byWidgetPredicate:1`, predikát `byWidgetPredicate` | [helper `main.@group:2.grafTir`](#symbol-356788c9000943e5) | Widget je `InfoButton` s titulkem „TIR trend po dnech“. |
| <a id="symbol-dc48cdfef1ef6cf7"></a>`SYMBOL-dc48cdfef1ef6cf7` · 217 | `main.@group:2.textyKarty.@map:1`, `map` | [helper `main.@group:2.textyKarty`](#symbol-d21270eef7e0494a) | Převede `RichText` na prostý text. |
| <a id="symbol-a899a87d90efbd99"></a>`SYMBOL-a899a87d90efbd99` · 228 | `main.@group:2.@testWidgets:1.@where:1`, filtr `where` | [případ 6.4 `main.@group:2.@testWidgets:1`](#symbol-20b62c4e730525e8) | Ponechá texty obsahující „TIR trend“. |
| <a id="symbol-28f9008ea32398e6"></a>`SYMBOL-28f9008ea32398e6` · 243 | `main.@group:2.@testWidgets:2.@where:1`, filtr `where` | [případ 6.5 `main.@group:2.@testWidgets:2`](#symbol-b8ac69d5c670fcb5) | Ponechá texty obsahující „TIR trend“. |
| <a id="symbol-a617fad94bf96abf"></a>`SYMBOL-a617fad94bf96abf` · 96 | `main.@test:2.@map:1`, `map` | [případ 7.2 `main.@test:2`](#symbol-e55dfa8cddb83ec5) | Z řádku vybere název (`r.$1`). |
| <a id="symbol-2d65d75bea958b55"></a>`SYMBOL-2d65d75bea958b55` · 110 | `main.@test:3.@firstWhere:1`, `firstWhere` | [případ 7.3 `main.@test:3`](#symbol-52fe220f0e829d16) | Najde první řádek, jehož název obsahuje „IOB“. |
| <a id="symbol-5dd6e468d28ea987"></a>`SYMBOL-5dd6e468d28ea987` · 111 | `main.@test:3.@firstWhere:2`, `firstWhere` | [případ 7.3 `main.@test:3`](#symbol-52fe220f0e829d16) | Najde první řádek, jehož název obsahuje „Stres“. |
| <a id="symbol-54726665dad6b24e"></a>`SYMBOL-54726665dad6b24e` · 74–91 | `fakeDio.@onRequest:1`, pojmenovaný argument `onRequest` | [helper `fakeDio`](#symbol-371148e7c335693a) | Projde mapu cest; při shodě konce cesty zavolá funkci a `DioException` odmítne, jiný výsledek vrátí jako 200; jinak vrátí 200 s prázdným seznamem. |
| <a id="symbol-b0c100e628678d70"></a>`SYMBOL-b0c100e628678d70` · 207 | `main.@group:1.@test:4.@callback:1`, hodnota mapy cest (`callback`) | [případ 8.4 `main.@group:1.@test:4`](#symbol-2171baac28dbc0c9) | Vrátí [`dailyTirJson`](#symbol-8f008b767ef1e37b). |
| <a id="symbol-a9c5d5a99f6e16c2"></a>`SYMBOL-a9c5d5a99f6e16c2` · 208 | `main.@group:1.@test:4.@callback:2`, hodnota mapy cest (`callback`) | [případ 8.4 `main.@group:1.@test:4`](#symbol-2171baac28dbc0c9) | Vrátí [`cgmStatsJson`](#symbol-e32ec5a002659a09). |
| <a id="symbol-505c0a272cccccb9"></a>`SYMBOL-505c0a272cccccb9` · 209–216 | `main.@group:1.@test:4.@callback:3`, hodnota mapy cest (`callback`) | [případ 8.4 `main.@group:1.@test:4`](#symbol-2171baac28dbc0c9) | Vrátí JSON kategorií dávkování za 7 dní: kategorie Oběd (3 jídla, průměr 5,0 U), 3 jídla s dávkou a celkem 15,0 U. |
| <a id="symbol-cf1faf46f567f1f3"></a>`SYMBOL-cf1faf46f567f1f3` · 239 | `main.@group:1.@test:5.@callback:1`, hodnota mapy cest (`callback`) | [případ 8.5 `main.@group:1.@test:5`](#symbol-79aaac75de7a7159) | Vrátí [`cgmStatsJson`](#symbol-e32ec5a002659a09) s 0 měřeními. |
| <a id="symbol-5dd020a9a0bb6ebd"></a>`SYMBOL-5dd020a9a0bb6ebd` · 252–257 | `main.@group:1.@test:6.@callback:1`, hodnota mapy cest (`callback`) | [případ 8.6 `main.@group:1.@test:6`](#symbol-a3e3b93d2792cae5) | Vrátí JSON kategorií dávkování za 7 dní s prázdným seznamem kategorií, 0 jídly s dávkou a 0 U. |
| <a id="symbol-3faabcd76cc74fdc"></a>`SYMBOL-3faabcd76cc74fdc` · 268 | `main.@group:1.@test:7.@callback:1`, hodnota mapy cest (`callback`) | [případ 8.7 `main.@group:1.@test:7`](#symbol-a139749052d1e405) | Vrátí seznam s řetězcem místo objektu. |
| <a id="symbol-5b9092112f39136c"></a>`SYMBOL-5b9092112f39136c` · 341 | `main.@group:2.@test:4.@firstWhere:1`, `firstWhere` | [případ 8.11 `main.@group:2.@test:4`](#symbol-309aa8583aa335ae) | Najde řádek, jehož název obsahuje „Glykémie — přehled“. |
| <a id="symbol-fe09e066a05124d0"></a>`SYMBOL-fe09e066a05124d0` · 342 | `main.@group:2.@test:4.@firstWhere:2`, `firstWhere` | [případ 8.11 `main.@group:2.@test:4`](#symbol-309aa8583aa335ae) | Najde řádek, jehož název obsahuje „TIR trend“. |
| <a id="symbol-18444bf418aadab4"></a>`SYMBOL-18444bf418aadab4` · 343 | `main.@group:2.@test:4.@firstWhere:3`, `firstWhere` | [případ 8.11 `main.@group:2.@test:4`](#symbol-309aa8583aa335ae) | Najde řádek, jehož název obsahuje „IOB“. |
| <a id="symbol-9708443f7019ffbc"></a>`SYMBOL-9708443f7019ffbc` · 384 | `main.@group:3.pripravDi.@when:1`, `when` (výběr stubovaného volání) | [helper `main.@group:3.pripravDi`](#symbol-a0f1fb6a9a30a6c3) | Vybere getter `api.dio` (stub vrací zadané `Dio`). |
| <a id="symbol-33597fb2ac99a1fa"></a>`SYMBOL-33597fb2ac99a1fa` · 416 | `main.@group:3.textyKarty.@map:1`, `map` | [helper `main.@group:3.textyKarty`](#symbol-ad03e7b12cebea29) | Převede `RichText` na prostý text. |
| <a id="symbol-fd3abcc6077449d2"></a>`SYMBOL-fd3abcc6077449d2` · 437 | `main.@group:3.@testWidgets:1.@where:1`, filtr `where` | [případ 8.13 `main.@group:3.@testWidgets:1`](#symbol-4191c1ed833f7461) | Ponechá texty obsahující „nenačetly se“. |
| <a id="symbol-b7c81c2de60187c8"></a>`SYMBOL-b7c81c2de60187c8` · 452 | `main.@group:3.@testWidgets:2.@callback:1`, hodnota mapy cest (`callback`) | [případ 8.14 `main.@group:3.@testWidgets:2`](#symbol-b1b970214013ae3d) | Vrátí [`dailyTirJson`](#symbol-8f008b767ef1e37b). |
| <a id="symbol-8719055ac8510ad5"></a>`SYMBOL-8719055ac8510ad5` · 453 | `main.@group:3.@testWidgets:2.@callback:2`, hodnota mapy cest (`callback`) | [případ 8.14 `main.@group:3.@testWidgets:2`](#symbol-b1b970214013ae3d) | Vrátí [`cgmStatsJson`](#symbol-e32ec5a002659a09). |
| <a id="symbol-cfde9346d6790c48"></a>`SYMBOL-cfde9346d6790c48` · 464 | `main.@group:3.@testWidgets:2.@byWidgetPredicate:1`, predikát `byWidgetPredicate` | [případ 8.14 `main.@group:3.@testWidgets:2`](#symbol-b1b970214013ae3d) | Widget je `InfoButton` s titulkem „TIR trend po dnech“. |
| <a id="symbol-d33b70b8ad1cbd22"></a>`SYMBOL-d33b70b8ad1cbd22` · 470 | `main.@group:3.@testWidgets:2.@where:1`, filtr `where` | [případ 8.14 `main.@group:3.@testWidgets:2`](#symbol-b1b970214013ae3d) | Ponechá texty obsahující „Stres × Glykémie“. |
| <a id="symbol-8832787dfe5cd2b0"></a>`SYMBOL-8832787dfe5cd2b0` · 475 | `main.@group:3.@testWidgets:2.@where:2`, filtr `where` | [případ 8.14 `main.@group:3.@testWidgets:2`](#symbol-b1b970214013ae3d) | Ponechá texty obsahující „dle kategorie“. |
| <a id="symbol-5daf7bf6044a25e9"></a>`SYMBOL-5daf7bf6044a25e9` · 479 | `main.@group:3.@testWidgets:2.@where:3`, filtr `where` | [případ 8.14 `main.@group:3.@testWidgets:2`](#symbol-b1b970214013ae3d) | Ponechá texty obsahující „IOB × Glykémie“. |
| <a id="symbol-6c833a0b785692d3"></a>`SYMBOL-6c833a0b785692d3` · 482 | `main.@group:3.@testWidgets:2.@where:4`, filtr `where` | [případ 8.14 `main.@group:3.@testWidgets:2`](#symbol-b1b970214013ae3d) | Ponechá texty obsahující „nenačetly se“. |
| <a id="symbol-17b9a1b3d43ce1e2"></a>`SYMBOL-17b9a1b3d43ce1e2` · 91–95 | `main.hcUdeleno.@mockHc:1`, obsluha předaná `mockHc` | [helper `main.hcUdeleno`](#symbol-26646ce30ed5ab4f) | Na `isAvailable` vrátí `true`, na `getGrantedPermissions` zadaný seznam, jinak `null`. |
| <a id="symbol-8c27cd7d2a17f6b1"></a>`SYMBOL-8c27cd7d2a17f6b1` · 100–103 | `main.mockRuntimeVseUdeleno.@setMockMethodCallHandler:1`, obsluha `setMockMethodCallHandler` | [helper `main.mockRuntimeVseUdeleno`](#symbol-63525b5f5062fe9e) | Na `checkPermissionStatus` vrátí 1, jinak `null`. |
| <a id="symbol-cea6aaaf61456e0b"></a>`SYMBOL-cea6aaaf61456e0b` · 271–274 | `main.@group:4.@test:3.@mockHc:1`, obsluha předaná `mockHc` | [případ 9.13 `main.@group:4.@test:3`](#symbol-ce262593a0b5e471) | Na `isAvailable` vrátí `true`, jinak hodí `PlatformException` s kódem `HC_ERROR`. |
| <a id="symbol-9870c119e230527e"></a>`SYMBOL-9870c119e230527e` · 71–80 | `main.mockPermissions.@setMockMethodCallHandler:1`, obsluha `setMockMethodCallHandler` | [helper `main.mockPermissions`](#symbol-a93b8d0aa89c1f34) | Na `checkPermissionStatus` vrátí stav z mapy podle čísla oprávnění, pro neznámé číslo hodí `PlatformException` s kódem `unknown`; jinak `null`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „navždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje zdroj aplikace jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky o auditech, seznamy mutací („každá ho zčervenala“) a poznámky „Dnes“ o stavu před opravou jsou historické poznámky, ne výsledek této reference. Žádná hlavička netvrdí, že by u každého testu byl uveden důvod; build to ověřuje strojově.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulu 1 se liší od zmrazeného pinu; posunuté rozsahy má jeho `main`, 4 případy a 2 vnořené closure případu 1.3 (zmrazený rozsah je u nich uveden jako historie); mimo zmrazený inventář není žádný současný symbol. Přiřazení všech 271 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/presentation/widgets/rescue_dialog.dart`, `lib/presentation/pages/labs/labs_page.dart`, `lib/core/services/background_cgm_service.dart` (snímek tepu) a `lib/presentation/widgets/main_scaffold.dart`. Sdílené testové helpery `createMockUserSettingsService` a `createMockSyncService` se nečetly. Produkční moduly se nově nečetly celé; výběrem řádků (vyhledáním volání) se ověřilo jen to, co určuje nepřímé vazby CALC: převod jednotek v kroku prahů a v cubitu průvodce, otevření stránky statistik (`initState`, `_loadData`, `_loadStats`, graf TIR), `HealthConnectService.checkPermissions` a obnova cache oprávnění. Odkazy vedou na přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
