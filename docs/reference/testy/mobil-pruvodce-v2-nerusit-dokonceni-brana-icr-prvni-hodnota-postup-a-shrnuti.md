# Testy mobilu: průvodce v2 – Nerušit, dřívější dokončení, brána ICR, první hodnota, navigace, oprávnění, profil, obnova postupu, léčba hypo a shrnutí

**Vlastník oblasti:** vývoj / testy mobilního průvodce nastavením v2: krok Nerušit a místní most pro dohled, nabídka „Dokončit teď“, brána rozhodnutí o ICR a ukládání ICR v profilu, karta první hodnoty CGM, průchod kroky a systémové Zpět, krok oprávnění, obnova rozdělaného postupu, krok léčby hypoglykémie a závěrečné shrnutí.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `wizard_v2_permissions_test.dart` a `wizard_v2_summary_test.dart` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `5bc4eda02`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/wizard/wizard_v2_dnd_test.dart` | `75c6598d78c110e31040729b6bb6e0bfff763cfbd41c74ecba5f379ac126969e` | 373 |
| `mobile/test/presentation/wizard/wizard_v2_finish_early_test.dart` | `0d03f6ea437f1e57fb9dd6d2af3bcc7d80be3c25e0afd16475e18d9a3d303f1a` | 176 |
| `mobile/test/presentation/wizard/wizard_v2_icr_brana_test.dart` | `21569b55fc4c2770c272fa8b709a28e838cebefa868300cf3ca0d15bfa00c026` | 382 |
| `mobile/test/presentation/wizard/wizard_v2_live_value_test.dart` | `1d0ed81fd0aa89d092753dc626bb3a996546416fa219c1d1f8b528322155b3c7` | 75 |
| `mobile/test/presentation/wizard/wizard_v2_page_test.dart` | `80b583c7ee592efbf238c740c4dc277ae66dd080621889c40215fe0bdf120a52` | 147 |
| `mobile/test/presentation/wizard/wizard_v2_permissions_test.dart` | `af2da83bdbee5d416203bd5bad19a5c1503c4fe69e328ba4a3f30f8e4a512183` | 126 |
| `mobile/test/presentation/wizard/wizard_v2_profile_icr_test.dart` | `cf3d44fe1a9d6375cdd479dac6da8d9ce3e879f5ead597a27c2cfa98daed7d39` | 235 |
| `mobile/test/presentation/wizard/wizard_v2_progress_test.dart` | `a176e1e8ad5cb37a8732bbb31cd35ff9e1441c2b91fd08a098960d88325c1e23` | 363 |
| `mobile/test/presentation/wizard/wizard_v2_rescue_test.dart` | `07973d19ef174d7e4c821b10de6a6b5b897fb2038161f90c85b7796fcec64500` | 67 |
| `mobile/test/presentation/wizard/wizard_v2_summary_test.dart` | `ac99d5728423cceb7f5a5232827d3834fe42aa5ea74c56cd89bd9461095a9a46` | 323 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Navigace průvodce](../mobile/pruvodce-navigace.md) · [Karty a kontrakt kroků](../mobile/pruvodce-karty-a-kontrakt.md) · [Pero, Nerušit a baterie](../mobile/pruvodce-v2-pero-dnd-baterie.md) · [Nerušit pro alarmy](../mobile/alarm-dnd.md) · [Profil v průvodci](../mobile/pruvodce-profil.md) · [Volba CGM a první hodnota](../mobile/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Katalog léčby v průvodci](../mobile/pruvodce-katalogem-lecby.md) · [Shrnutí](../mobile/pruvodce-shrnuti.md) · [Profil a shrnutí: technické karty](../../technika/pruvodce-profil-a-shrnuti.md)

Deset mobilních testových modulů hlídá průvodce nastavením v2: krok Nerušit a jeho místní most pro dohled, nabídku „Dokončit teď“ od prvního nepovinného kroku, bránu rozhodnutí o ICR, kartu první hodnoty CGM, průchod kroky se systémovým Zpět, krok oprávnění, ukládání ICR v profilu, obnovu rozdělaného postupu podle `id` kroku, krok léčby hypoglykémie a závěrečné shrnutí. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které průvodce odesílá

Žádný z testů nedokládá ochranu soukromí obecně. S údaji, které mohou opustit telefon, souvisí jen několik konkrétních asercí nad mockem profilu a místními předvolbami; server ani dohled se nevolají:

- [Modul 7, případ 7.2](#symbol-0ab90c7ff1ea37c7): ruční ICR se v poslední zachycené mapě profilu pošle jako `icr` = 10,0.
- [Modul 7, případ 7.3](#symbol-f1ced15f284bc43e): při nenačteném profilu nemá žádná zachycená mapa klíč `icr` ani `isf_manual`; případ 7.4 totéž před rozhodnutím o ICR.
- [Modul 7, případ 7.5](#symbol-1abeecd6ee2d3c1f): vědomé „teď ji nemám“ pošle v poslední mapě klíč `icr` s hodnotou `null` a klíč `isf_manual` vynechá.
- [Modul 1, případ 1.7](#symbol-a5788ab870ebe089): místní most předvoleb pro tep dohledu dostane stav oprávnění a výjimky z režimu Nerušit jako `true` nebo `false`.
- [Modul 1, případ 1.8](#symbol-804454f80fe986c1): když nativní strana selže, klíče mostu se odstraní místo zápisu `false`.

Ostatní moduly (dokončení průvodce, první hodnota, navigace, oprávnění, obnova postupu, léčba hypo a shrnutí) soukromí neověřují. Mapy profilu zachytává mock `ProfileRepository` a most dohledu jsou jen místní předvolby; co s nimi udělá server nebo dohled, testy nedokládají. Syntetické přihlašovací údaje ani identifikátory v modulech nejsou.

V souborech je 250 evidovaných identit: 73 terminálních test cases, 53 vlastních pomocných definic (atrapy nativní strany Nerušit s konstruktorem a metodami, mocky služeb, minimální krok průvodce s konstruktorem a metodami, funkce modulu a lokální funkce `main` a skupin), 32 registračních kořenů (mobilní `main`, jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 92 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (případ 4.3 i v mg/dl), ICR v g sacharidů na 1 U, čas v ms a s podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision) — rozhodnutí o ICR v bráně kroku Profil, dokončení na dřívějším nepovinném kroku, které brána neblokuje, a podoba klíče `icr` v odeslané mapě (modul 3, případy 1–12; modul 7, případy 1–6).
- [CALC-WIZARD-PS-SAVE-REVISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-save-revision) — odložené uložení profilu po psaní a vynechání klinických klíčů při neznámém profilu (modul 7, případy 2–5).
- [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status) — třístavový stav kontrolního seznamu shrnutí a tlačítko `Dodělat` (modul 10, případy 1–11).
- [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md) — převod glykémie z mmol/l na mg/dl na kartě první hodnoty (modul 4, případ 3).
- [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy) — veřejné dotazy na stav upozornění a výjimky z baterie a žádost o upozornění; jejich chybu krok oprávnění sám převede na nezjištěný stav (modul 6, případy 1–2).

Ostatní případy (krok Nerušit a most pro dohled, dokončení a navigace průvodce, čekací stav karty a zobrazení v mmol/l, zařazení a navigace kroku oprávnění, obnova postupu podle `id`, krok léčby hypo a volitelnost kroků) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `wizard_v2_dnd_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_dnd_test.dart`

Případy 1.1–1.8 vykreslují krok [`DndStep`](../mobile/pruvodce-v2-pero-dnd-baterie.md#symbol-0b09beabe37f297f) s atrapou nativní strany [`_FakeDnd`](#symbol-86a7a24f17e0bb91) nebo [`_ThrowingDnd`](#symbol-8ed5ac420d0309ff) a kontrolují, kdy se volá [`AlarmDndPlatform.ensureBypassChannel`](../mobile/alarm-dnd.md#symbol-67c81d4e05401cc5), texty kroku a místní most předvoleb pro [`MonitorHeartbeatReporter`](../mobile/monitor-heartbeat-reporter.md#symbol-71f96f0f8478e166); případy 1.9–1.11 kontrolují zařazení kroku přes [`DndStep.showFor`](../mobile/pruvodce-v2-pero-dnd-baterie.md#symbol-39fea2d7dd2c8610) a [`WizardController`](../mobile/pruvodce-navigace.md#symbol-0d1b69a11887fe13). Hlavička ř. 1–13 popisuje záměr: kanál vzniklý bez oprávnění podle autora testu výjimku z režimu Nerušit už nezíská, proto se bez oprávnění nesmí ani zkusit založit. Očekávané texty kroku jsou konstanty modulu na ř. 32–39 (podle komentáře ř. 31 přesně z `app_cs.arb`, nečteno).

### Dohledatelné test cases

<a id="symbol-68e0a3e953cf7336"></a>
#### 1.1 Bez oprávnění se kanál nezaloží a krok ukáže chybějící povolení

**ID:** `SYMBOL-68e0a3e953cf7336` · **Volání `testWidgets`:** ř. 82 · **Callback:** `84–98` · **Původní název:** `⛔ bez oprávnění se kanál ANI NEZKUSÍ založit — a krok to řekne nahlas`

**Příprava:** [`main.host`](#symbol-22a87752af79f17c) s nově vytvořenou atrapou [`_FakeDnd.new`](#symbol-ac3e3d45740798e3) (oprávnění neuděleno); vykreslení a `pumpAndSettle`.

**Požadovaný assert contract:** Počet volání `ensureBypassChannel` (`ensureCalls`) je 0 a `created` je `false`; text `_missing` je vidět jednou, text `_granted` vůbec a tlačítko `_openSettings` jednou.

**Meze:** Skutečné oprávnění Androidu ani nativní kanál se nezkouší, jen atrapa. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-1d037bae8f74c62f"></a>
#### 1.2 Odchod do nastavení a návrat bez udělení nechá krok v chybějícím stavu

**ID:** `SYMBOL-1d037bae8f74c62f` · **Volání `testWidgets`:** ř. 100 · **Callback:** `102–124` · **Původní název:** `odchod do nastavení a návrat BEZ udělení → pořád červeně, pořád nic nevzniklo`

**Příprava:** [`main.host`](#symbol-22a87752af79f17c) s atrapou [`_FakeDnd.new`](#symbol-ac3e3d45740798e3) bez oprávnění; klepnutí na `_openSettings` a návrat přes [`main.returnFromSettings`](#symbol-3ff940c495a7b624).

**Požadovaný assert contract:** `openCalls` je 1; po návratu je `ensureCalls` 0, `created` `false`, text `_missing` je vidět jednou a tlačítko `_openSettings` zůstává vidět jednou.

**Meze:** Návrat je simulovaný zprávami životního cyklu; systémové nastavení se neotevírá. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-1a90600d70635f13"></a>
#### 1.3 Kanál vznikne až po udělení oprávnění a krok ukáže povolený stav

**ID:** `SYMBOL-1a90600d70635f13` · **Volání `testWidgets`:** ř. 126 · **Callback:** `127–147` · **Původní název:** `⭐ kanál vznikne AŽ PO udělení a stav se přečte zpátky`

**Příprava:** [`main.host`](#symbol-22a87752af79f17c) s atrapou [`_FakeDnd.new`](#symbol-ac3e3d45740798e3) bez oprávnění; po vykreslení se v atrapě nastaví `granted` na `true` a proběhne [`main.returnFromSettings`](#symbol-3ff940c495a7b624).

**Požadovaný assert contract:** Před návratem je `ensureCalls` 0; po návratu je `ensureCalls` 1, `created` `true`, text `_granted` je vidět jednou a tlačítko `_openSettings` chybí.

**Meze:** „Stav se přečte zpátky“ dokládá jen `created` atrapy a text kroku; skutečné čtení kanálu se nezkouší. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-e680f8a9a3463b6d"></a>
#### 1.4 Bez návratu z nastavení se nic nezaloží ani netvrdí

**ID:** `SYMBOL-e680f8a9a3463b6d` · **Volání `testWidgets`:** ř. 149 · **Callback:** `151–165` · **Původní název:** `uživatel se z nastavení NEVRÁTÍ → nic se nezaloží a nic se netvrdí`

**Příprava:** [`main.host`](#symbol-22a87752af79f17c) s atrapou [`_FakeDnd.new`](#symbol-ac3e3d45740798e3) bez oprávnění; klepnutí na `_openSettings` bez následné zprávy `resumed`.

**Požadovaný assert contract:** `ensureCalls` je 0, `created` `false` a text `_granted` chybí.

**Meze:** Text `_missing` ani `openCalls` se tu nekontrolují. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-e1266cc41ca8ddab"></a>
#### 1.5 Když telefon obrazovku nastavení nemá, krok to řekne

**ID:** `SYMBOL-e1266cc41ca8ddab` · **Volání `testWidgets`:** ř. 167 · **Callback:** `168–184` · **Původní název:** `telefon obrazovku nemá → řekne se to, ⛔ nezamlčí se`

**Příprava:** [`main.host`](#symbol-22a87752af79f17c) s atrapou [`_FakeDnd.new`](#symbol-ac3e3d45740798e3) s `canOpenSettings: false`; klepnutí na `_openSettings`.

**Požadovaný assert contract:** Je vidět jeden text obsahující `Najděte ji ručně`.

**Meze:** Kontroluje se jen podřetězec textu; celé znění ani `openCalls` ne. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-cd596a7dea2ef116"></a>
#### 1.6 Vědomě vypnuté přebíjení ukáže jiný text a tlačítko Zapnout

**ID:** `SYMBOL-cd596a7dea2ef116` · **Volání `testWidgets`:** ř. 186 · **Callback:** `188–215` · **Původní název:** `vědomě vypnuté přebíjení = jiný text a jiné tlačítko (⛔ neposílat ho do systému kvůli přepínači v appce)`

**Příprava:** Mockované předvolby s `AlarmDndService.prefEnabled` = `false` a atrapa [`_FakeDnd.new`](#symbol-ac3e3d45740798e3) s uděleným oprávněním; [`main.host`](#symbol-22a87752af79f17c), poté klepnutí na `Zapnout`.

**Požadovaný assert contract:** Před klepnutím je text `_off` vidět jednou, `Zapnout` jednou, `_openSettings` chybí a `ensureCalls` je 0. Po klepnutí je `ensureCalls` 1 a text `_granted` je vidět jednou.

**Meze:** Že se uživatel kvůli přepínači v aplikaci neposílá do systému, dokládá jen nepřítomnost `_openSettings`. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-a5788ab870ebe089"></a>
#### 1.7 Stav kroku se propíše do místního mostu pro dohled

**ID:** `SYMBOL-a5788ab870ebe089` · **Volání `testWidgets`:** ř. 220 · **Callback:** `221–238` · **Původní název:** `` stav se propíše do mostu pro dohled (`mh_dnd_*`) ``

**Příprava:** [`main.host`](#symbol-22a87752af79f17c) s atrapou [`_FakeDnd.new`](#symbol-ac3e3d45740798e3) bez oprávnění; čtení předvoleb po `reload`; pak `granted` = `true`, [`main.returnFromSettings`](#symbol-3ff940c495a7b624) a nové `reload`.

**Požadovaný assert contract:** Nejdřív jsou `MonitorHeartbeatReporter.prefPermDndPolicy` i `MonitorHeartbeatReporter.prefDndBypassActive` `false`, po udělení a návratu jsou `true`.

**Meze:** Kontroluje se jen zápis do místních předvoleb; tep do dohledu se nesestavuje ani neodesílá. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-804454f80fe986c1"></a>
#### 1.8 Když nativní strana neodpoví, z mostu zmizí zastaralé hodnoty místo zápisu false

**ID:** `SYMBOL-804454f80fe986c1` · **Volání `testWidgets`:** ř. 240 · **Callback:** `242–269` · **Původní název:** `` ⛔ nativní strana neodpoví → do dohledu jde „nevím" (chybějící klíč), NE `false` ``

**Příprava:** Mockované předvolby s klíči mostu `prefPermDndPolicy` a `prefDndBypassActive` = `true`; [`main.host`](#symbol-22a87752af79f17c) s atrapou [`_ThrowingDnd`](#symbol-8ed5ac420d0309ff), jejíž metody vyhazují `StateError`.

**Požadovaný assert contract:** Po vykreslení předvolby nemají klíč `prefPermDndPolicy` ani `prefDndBypassActive` a text `_granted` chybí.

**Meze:** Že dohled pak chápe chybějící klíč jako „nevím“, je jen v názvu a komentáři; tep se nespouští. „Žádný pád“ dokládá jen dokončení vykreslení. Vazba: krok Nerušit nemá vlastní CALC kartu; případ ověřuje jen volání atrapy nativní strany, texty kroku nebo klíče místního mostu.

<a id="symbol-df7b1ef500deee44"></a>
#### 1.9 Krok Nerušit se nabízí jen na Androidu

**ID:** `SYMBOL-df7b1ef500deee44` · **Volání `test`:** ř. 274 · **Callback:** `274–278` · **Původní název:** `krok Nerušit je Android-only (na iOS se nezobrazí)`

**Příprava:** Konstantní `DndStep()` a `WizardStepContext` s `isAndroid` `true` a `false`.

**Požadovaný assert contract:** `showFor` vrátí pro Android `true`, jinak `false`.

**Meze:** iOS se nespouští; jde jen o návratovou hodnotu `showFor`. Vazba: zařazení a navigace kroků průvodce nemají vlastní CALC kartu; případ ověřuje jen návratové hodnoty kroku a controlleru.

<a id="symbol-a5eb6b86091f2daa"></a>
#### 1.10 Krok Nerušit je povinný a leží před prvním nepovinným krokem

**ID:** `SYMBOL-a5eb6b86091f2daa` · **Volání `test`:** ř. 280 · **Callback:** `280–302` · **Původní název:** `⭐ krok je POVINNÝ a leží PŘED prvním nepovinným krokem`

**Příprava:** `WizardController` nad kroky `WelcomeStep`, `DndStep` a `SummaryStep` s mockem nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku).

**Požadovaný assert contract:** `DndStep().optional` je `false`, `firstOptionalIndex` 2, `indexOfId('dnd')` 1 a je menší než `firstOptionalIndex`.

**Meze:** Kontroluje se pořadí jen v tomto seznamu kroků, ne ve skutečném průvodci. Vazba: zařazení a navigace kroků průvodce nemají vlastní CALC kartu; případ ověřuje jen návratové hodnoty kroku a controlleru.

<a id="symbol-6a5c0a9f089931e5"></a>
#### 1.11 Krok Nerušit neblokuje pokračování

**ID:** `SYMBOL-6a5c0a9f089931e5` · **Volání `test`:** ř. 304 · **Callback:** `304–322` · **Původní název:** `krok NIC neblokuje — dál se jde i bez oprávnění`

**Příprava:** Stejný seznam kroků jako v případu 1.10 a nový mock nastavení; `goTo(1)` a `next()`, pak `goToId('dnd')`.

**Požadovaný assert contract:** Po `next()` je `index` 2; `goToId('dnd')` vrátí `true` a `index` je 1.

**Meze:** Oprávnění se v případu nenastavuje; „i bez oprávnění“ dokládá jen to, že navigace controlleru žádnou podmínku nedostane. Vazba: zařazení a navigace kroků průvodce nemají vlastní CALC kartu; případ ověřuje jen návratové hodnoty kroku a controlleru.

### Vlastní pomocné definice a registrace

<a id="symbol-1dd4fcfc1efd25b4"></a>
#### `main`

**ID:** `SYMBOL-1dd4fcfc1efd25b4` · **Umístění:** `41–323` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu `TestWidgetsFlutterBinding`. Lokální `void main()` registruje `setUp` a 11 případů na nejvyšší úrovni a definuje lokální funkce [`main.host`](#symbol-22a87752af79f17c), [`main.returnFromSettings`](#symbol-3ff940c495a7b624); volajícím je testovací framework.

<a id="symbol-7721f296dfb4424a"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-7721f296dfb4424a` · **Volání:** ř. 44 · **Umístění:** `44–47` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a zruší jejich statickou instanci (`resetStatic`).

<a id="symbol-22a87752af79f17c"></a>
#### `main.host`

**ID:** `SYMBOL-22a87752af79f17c` · **Umístění:** `49–60` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-1dd4fcfc1efd25b4)

Lokální funkce `main`: `MaterialApp` s českým jazykem a lokalizacemi aplikace, v posuvném těle přes `Builder` vykreslí `DndStep(platform: …).build` se zadanou platformou. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8).

<a id="symbol-3ff940c495a7b624"></a>
#### `main.returnFromSettings`

**ID:** `SYMBOL-3ff940c495a7b624` · **Umístění:** `65–77` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-1dd4fcfc1efd25b4)

Lokální funkce `main`: pošle na kanál `flutter/lifecycle` zprávy `AppLifecycleState.paused` a `AppLifecycleState.resumed` a počká na `pumpAndSettle`. Doc komentář na ř. 62–64 to zdůvodňuje tím, že přímé volání chráněné metody by rozbilo `flutter analyze`. Podle výskytu jména ve zdroji ho používají 3 z 11 případů modulu (č. 1.2, 1.3, 1.7).

<a id="symbol-86a7a24f17e0bb91"></a>
#### `_FakeDnd`

**ID:** `SYMBOL-86a7a24f17e0bb91` · **Umístění:** `325–354` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 325–326, deklarace na ř. 327: atrapa nativní strany [`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4) bez Androidu. Drží `granted`, `canOpenSettings`, `created` a počítadla `ensureCalls` a `openCalls`; kanál „vznikne“ jen při uděleném oprávnění (komentář: zrcadlí `AlarmDndChannel.kt`, nečteno). Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7).

<a id="symbol-ac3e3d45740798e3"></a>
#### `_FakeDnd.new`

**ID:** `SYMBOL-ac3e3d45740798e3` · **Umístění:** `328` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeDnd`](#symbol-86a7a24f17e0bb91)

Konstruktor s volitelnými `granted` (výchozí `false`) a `canOpenSettings` (výchozí `true`).

<a id="symbol-9a9214481b9736a1"></a>
#### `_FakeDnd.isPolicyAccessGranted`

**ID:** `SYMBOL-9a9214481b9736a1` · **Umístění:** `336–337` · **Role:** člen třídy · **Vlastník:** [`_FakeDnd`](#symbol-86a7a24f17e0bb91)

Vrátí `granted`.

<a id="symbol-9b212cedb1295a06"></a>
#### `_FakeDnd.openPolicyAccessSettings`

**ID:** `SYMBOL-9b212cedb1295a06` · **Umístění:** `339–343` · **Role:** člen třídy · **Vlastník:** [`_FakeDnd`](#symbol-86a7a24f17e0bb91)

Zvýší `openCalls` a vrátí `canOpenSettings`.

<a id="symbol-e6c5ef02a9c9a47d"></a>
#### `_FakeDnd.ensureBypassChannel`

**ID:** `SYMBOL-e6c5ef02a9c9a47d` · **Umístění:** `345–350` · **Role:** člen třídy · **Vlastník:** [`_FakeDnd`](#symbol-86a7a24f17e0bb91)

Zvýší `ensureCalls`; při `granted` nastaví `created` na `true`; vrátí `created`.

<a id="symbol-66923dbaadd50a53"></a>
#### `_FakeDnd.isBypassChannelReady`

**ID:** `SYMBOL-66923dbaadd50a53` · **Umístění:** `352–353` · **Role:** člen třídy · **Vlastník:** [`_FakeDnd`](#symbol-86a7a24f17e0bb91)

Vrátí `created`.

<a id="symbol-8ed5ac420d0309ff"></a>
#### `_ThrowingDnd`

**ID:** `SYMBOL-8ed5ac420d0309ff` · **Umístění:** `356–373` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 356, deklarace na ř. 357: atrapa [`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4), jejíž metody vždy vyhodí `StateError` (simulace selhání nativní strany). Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 1.8).

<a id="symbol-acdfcce5809e122c"></a>
#### `_ThrowingDnd.isPolicyAccessGranted`

**ID:** `SYMBOL-acdfcce5809e122c` · **Umístění:** `358–360` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDnd`](#symbol-8ed5ac420d0309ff)

Vyhodí `StateError`.

<a id="symbol-e0a620094ad49021"></a>
#### `_ThrowingDnd.openPolicyAccessSettings`

**ID:** `SYMBOL-e0a620094ad49021` · **Umístění:** `362–364` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDnd`](#symbol-8ed5ac420d0309ff)

Vyhodí `StateError`.

<a id="symbol-08a2e6716b8f06db"></a>
#### `_ThrowingDnd.ensureBypassChannel`

**ID:** `SYMBOL-08a2e6716b8f06db` · **Umístění:** `366–368` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDnd`](#symbol-8ed5ac420d0309ff)

Vyhodí `StateError`.

<a id="symbol-0640070606dde1cc"></a>
#### `_ThrowingDnd.isBypassChannelReady`

**ID:** `SYMBOL-0640070606dde1cc` · **Umístění:** `370–372` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDnd`](#symbol-8ed5ac420d0309ff)

Vyhodí `StateError`.

## Modul 2: `wizard_v2_finish_early_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_finish_early_test.dart`

Případ 2.1 vykreslí celý [`WizardV2Page`](../mobile/pruvodce-navigace.md#symbol-1555fb05dbc85a12) v minimálním routeru [`main.app`](#symbol-e24f833eaa3a3b40) s dvojníky služeb z `setUp` a klepe na `Další`; případ 2.2 volá [`WizardController.canFinishHere`](../mobile/pruvodce-navigace.md#symbol-3860622c72282e5a) a [`WizardController.firstOptionalIndex`](../mobile/pruvodce-navigace.md#symbol-8e5cdd76d84325fa) přímo na [`WizardController`](../mobile/pruvodce-navigace.md#symbol-0d1b69a11887fe13). Hlavička ř. 1–14 popisuje záměr: povinné jsou jen kroky, bez kterých aplikace nefunguje, a od prvního nepovinného kroku se nabízí `Dokončit teď`. Dokončení případ 2.1 ověřuje přes [`UserSettingsService.setWizardCompleted`](../mobile/mistni-nastaveni.md#symbol-8735f84605a961b2) na mocku nastavení.

### Dohledatelné test cases

<a id="symbol-a4e27ca25cb04afe"></a>
#### 2.1 Tlačítko „Dokončit teď“ se objeví až za povinnými kroky a průvodce dokončí

**ID:** `SYMBOL-a4e27ca25cb04afe` · **Volání `testWidgets`:** ř. 122 · **Callback:** `123–156` · **Původní název:** `„Dokončit teď" se objeví až za povinnými kroky`

**Příprava:** [`main.app`](#symbol-e24f833eaa3a3b40) s dvojníky ze `setUp`, čekání přes [`_settle`](#symbol-e6c3a307781c168a); opakované klepnutí na `Další`, pak `Dokončit teď`.

**Požadovaný assert contract:** Na úvodním kroku a po každém ze 3 klepnutí na `Další` chybí `Dokončit teď`; po dalším klepnutí je vidět `Prahy trendu` a `Dokončit teď` jednou. Po klepnutí na `Dokončit teď` je `setWizardCompleted(true)` zavolané právě jednou a je vidět text `PŘEHLED`.

**Meze:** Které kroky jsou povinné, určuje produkční seznam průvodce; případ ho nečte, jen počítá klepnutí (komentář ř. 127–128 jmenuje uvítání, zdroj CGM, připojení a cílové rozmezí). Že dokončení zapíše i prahy notifikací přes `completeWizard`, je jen v komentáři ř. 146–148; ověřuje se jen `setWizardCompleted(true)`. Vazba: dokončení a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen viditelnost tlačítka, příznak dokončení a návratové hodnoty controlleru.

<a id="symbol-3db1f83ea53348ce"></a>
#### 2.2 Dokončit lze až od prvního nepovinného kroku

**ID:** `SYMBOL-3db1f83ea53348ce` · **Volání `test`:** ř. 158 · **Callback:** `158–175` · **Původní název:** `canFinishHere platí až od prvního nepovinného kroku`

**Příprava:** `WizardController` nad kroky `WelcomeStep`, `TargetRangeStep` (podle komentářů povinné), `ThresholdsStep` a `SummaryStep` (nepovinné) s mockem nastavení ze `setUp`.

**Požadovaný assert contract:** `firstOptionalIndex` je 2; `canFinishHere` je `false` na začátku i po prvním `next()` a `true` po následujícím `next()`.

**Meze:** Volitelnost kroků určují produkční třídy; komentáře v seznamu ji jen uvádějí. Vazba: dokončení a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen viditelnost tlačítka, příznak dokončení a návratové hodnoty controlleru.

### Vlastní pomocné definice a registrace

<a id="symbol-a4e41b3e2e95c59f"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-a4e41b3e2e95c59f` · **Umístění:** `40` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsNotifier` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-561730e36d48dd64).

<a id="symbol-730f4dbec8339018"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-730f4dbec8339018` · **Umístění:** `42` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-561730e36d48dd64).

<a id="symbol-9b660e7948f81525"></a>
#### `_MockAppSettingsSyncService`

**ID:** `SYMBOL-9b660e7948f81525` · **Umístění:** `44–45` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsSyncService` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-561730e36d48dd64).

<a id="symbol-e6c3a307781c168a"></a>
#### `_settle`

**ID:** `SYMBOL-e6c3a307781c168a` · **Umístění:** `47–54` · **Role:** pomocná definice

Doc komentář na ř. 47–48, deklarace na ř. 49: jednou `pump` a pak 4× `pump` po 350 ms; komentář to zdůvodňuje spinnerem kroku připojení CGM, se kterým by `pumpAndSettle` nedosedl. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 2.1).

<a id="symbol-058f26767ee859fa"></a>
#### `main`

**ID:** `SYMBOL-058f26767ee859fa` · **Umístění:** `56–176` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu, vezme `GetIt.instance` a deklaruje pozdě nastavovaný mock nastavení. Lokální `void main()` registruje `setUp`, `tearDown` a 2 případy na nejvyšší úrovni a definuje lokální funkce [`main.put`](#symbol-a90b551a5863a681), [`main.app`](#symbol-e24f833eaa3a3b40); volajícím je testovací framework.

<a id="symbol-a90b551a5863a681"></a>
#### `main.put`

**ID:** `SYMBOL-a90b551a5863a681` · **Umístění:** `62–65` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-058f26767ee859fa)

Lokální funkce `main`: je-li typ v `GetIt` registrovaný, odregistruje ho, a zaregistruje instanci jako singleton. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-561730e36d48dd64).

<a id="symbol-561730e36d48dd64"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-561730e36d48dd64` · **Volání:** ř. 67 · **Umístění:** `67–86` · **Role:** registrační kořen

Před každým případem: prázdné mockované předvolby, mock nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku), mock jazyka (`setLocale`), mock profilu (`getProfile` vrátí `null`, `updateProfile` prázdnou mapu) a mock synchronizace nastavení (`pull` vrátí 0); přes [`main.put`](#symbol-a90b551a5863a681) je zaregistruje v `GetIt` spolu s novou instancí `LibreLinkUpService`.

<a id="symbol-83e6a97af296307e"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-83e6a97af296307e` · **Volání:** ř. 88 · **Umístění:** `88–98` · **Role:** registrační kořen

Po každém případu odregistruje z `GetIt` nastavení, jazyk, profil, synchronizaci nastavení a `LibreLinkUpService` (seznam closure volaný ve smyčce).

<a id="symbol-e24f833eaa3a3b40"></a>
#### `main.app`

**ID:** `SYMBOL-e24f833eaa3a3b40` · **Umístění:** `103–120` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-058f26767ee859fa)

Lokální funkce `main`: `GoRouter` s trasou `/` na `WizardV2Page` a pojmenovanou trasou `dashboard` s textem `PŘEHLED`, zabalený do `MaterialApp.router` s českým jazykem. Komentář ř. 100–102: bez routeru by dokončení spadlo na chybějící `GoRouter`. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 2.1).

## Modul 3: `wizard_v2_icr_brana_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_icr_brana_test.dart`

Skupina případů 3.1–3.6 volá přímo čistou funkci [`vyhodnotIcrBranu`](../mobile/pruvodce-profil.md#symbol-1db9e91acd965fb4) a porovnává výsledek s hodnotami [`IcrBrana`](../mobile/pruvodce-profil.md#symbol-b0aacdbf6159f825). Případy 3.7–3.12 vykreslí celý [`WizardV2Page`](../mobile/pruvodce-navigace.md#symbol-1555fb05dbc85a12) s dvojníky služeb ze `setUp`, dojdou na krok Profil přes [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7) a zkoušejí bránu shellu na tlačítkách `Další` a `Dokončit teď`; případ 3.13 čte [`ProfileStep.optional`](../mobile/pruvodce-profil.md#symbol-1f6533ef76b77781). Hlavička ř. 1–27 popisuje záměr: vynucuje se rozhodnutí o ICR, ne hodnota, a krok zůstává nepovinný. ICR je v g sacharidů na 1 U.

### Dohledatelné test cases

<a id="symbol-5c1564e10c2135b8"></a>
#### 3.1 Bez volby brána nepustí, ani se zaškrtnutým potvrzením

**ID:** `SYMBOL-5c1564e10c2135b8` · **Volání `test`:** ř. 70 · **Callback:** `70–81` · **Skupina:** [`main.@group:1`](#symbol-fefc3cd673744fb2) · **Původní název:** `⛔ nevybráno ⇒ nepouštět`

**Příprava:** [`vyhodnotIcrBranu`](../mobile/pruvodce-profil.md#symbol-1db9e91acd965fb4) s volbou `undecided`, prázdnou hodnotou a potvrzením `false` i `true`.

**Požadovaný assert contract:** Pro potvrzení `false` i `true` je výsledek `IcrBrana.vyberteMoznost`.

**Meze:** Volá se jen čistá funkce; obrazovka se nevykresluje. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-d18c2678ff25e01f"></a>
#### 3.2 Neznámá volba se chová jako nerozhodnuto

**ID:** `SYMBOL-d18c2678ff25e01f` · **Volání `test`:** ř. 83 · **Callback:** `83–89` · **Skupina:** [`main.@group:1`](#symbol-fefc3cd673744fb2) · **Původní název:** `⛔ neznámá volba se chová jako NEVÍME, ⛔ ne jako v pořádku`

**Příprava:** Volba `automaticky`, prázdná hodnota a potvrzení `true`.

**Požadovaný assert contract:** Výsledek je `IcrBrana.vyberteMoznost`.

**Meze:** Zkouší se jediné neznámé jméno volby. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-dff514a799d522a7"></a>
#### 3.3 „Mám od lékaře“ bez platné hodnoty brána nepustí

**ID:** `SYMBOL-dff514a799d522a7` · **Volání `test`:** ř. 91 · **Callback:** `91–107` · **Skupina:** [`main.@group:1`](#symbol-fefc3cd673744fb2) · **Původní název:** `„mám od lékaře" + prázdné pole ⇒ ⛔ nepouštět`

**Příprava:** Volba `fromDoctor` s hodnotou prázdnou, ze samých mezer (s potvrzením) a s textem `deset`.

**Požadovaný assert contract:** V každém z volání je výsledek `IcrBrana.zadejteHodnotu`.

**Meze:** Že na server jde `icr: null`, je jen v textu `reason`; odeslaná mapa se zde nesleduje. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-8789b7f8eb6d531b"></a>
#### 3.4 Nulové a záporné ICR neprojde

**ID:** `SYMBOL-8789b7f8eb6d531b` · **Volání `test`:** ř. 109 · **Callback:** `109–120` · **Skupina:** [`main.@group:1`](#symbol-fefc3cd673744fb2) · **Původní název:** `⛔ nula a záporné ICR ⛔ neprojdou`

**Příprava:** Volba `fromDoctor` s hodnotou `0` a `-8`, bez potvrzení.

**Požadovaný assert contract:** Výsledek je pokaždé `IcrBrana.zadejteHodnotu`.

**Meze:** Horní mez ani serverové meze se nezkoušejí. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-6b270cb419f94ea2"></a>
#### 3.5 Vyplněná hodnota pustí, i s desetinnou čárkou

**ID:** `SYMBOL-6b270cb419f94ea2` · **Volání `test`:** ř. 122 · **Callback:** `122–134` · **Skupina:** [`main.@group:1`](#symbol-fefc3cd673744fb2) · **Původní název:** `✅ vyplněná hodnota pustí — i s ČESKOU desetinnou čárkou`

**Příprava:** Volba `fromDoctor` s hodnotou `10` a `12,5`, bez potvrzení.

**Požadovaný assert contract:** Výsledek je pokaždé `IcrBrana.pustit`.

**Meze:** Zkouší se jen tvar čísla; horní mez ani klinická vhodnost ne. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-8e524f93294033cd"></a>
#### 3.6 „Teď ji nemám“ pustí až po vědomém potvrzení

**ID:** `SYMBOL-8e524f93294033cd` · **Volání `test`:** ř. 136 · **Callback:** `136–147` · **Skupina:** [`main.@group:1`](#symbol-fefc3cd673744fb2) · **Původní název:** `🔴 „teď ji nemám" pustí AŽ po vědomém potvrzení`

**Příprava:** Volba `notNow`, prázdná hodnota, potvrzení `false` a `true`.

**Požadovaný assert contract:** Bez potvrzení je výsledek `IcrBrana.potvrdteRozumim`, s potvrzením `IcrBrana.pustit`.

**Meze:** Volá se jen čistá funkce. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-6db74dd7e163ac54"></a>
#### 3.7 Nerozhodnuté ICR nepustí tlačítko Další

**ID:** `SYMBOL-6db74dd7e163ac54` · **Volání `testWidgets`:** ř. 246 · **Callback:** `246–269` · **Původní název:** `🔴 nerozhodnuté ICR ⛔ NEPUSTÍ „Další"`

**Příprava:** [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7), pak klepnutí na `Další` a [`_settle`](#symbol-512160ec308d972b).

**Požadovaný assert contract:** Před klepnutím je prvek s klíčem `wizard_profile_icr_choose` vidět jednou a `wizard_profile_icr_ack` chybí; po klepnutí je dál vidět `Váš profil` a hláška s klíčem `wizard_brana_kroku` jednou.

**Meze:** Text hlášky se nekontroluje, jen klíč prvku. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-fb4df2b64f570c3e"></a>
#### 3.8 Nerozhodnuté ICR nepustí ani „Dokončit teď“

**ID:** `SYMBOL-fb4df2b64f570c3e` · **Volání `testWidgets`:** ř. 271 · **Callback:** `272–289` · **Původní název:** `🔴 nerozhodnuté ICR ⛔ NEPUSTÍ ani „Dokončit teď"`

**Příprava:** [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7) a jako první klepnutí `Dokončit teď`, pak [`_settle`](#symbol-512160ec308d972b).

**Požadovaný assert contract:** Text `PŘEHLED` chybí, `setWizardCompleted(true)` se nezavolá (`verifyNever`) a hláška `wizard_brana_kroku` je vidět jednou.

**Meze:** Komentář ř. 273–274 zdůvodňuje samostatný případ tím, že dole ještě nesmí viset hláška od `Další`. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-21f76db4ccd994f6"></a>
#### 3.9 „Teď ji nemám“ bez zaškrtnutí pořád nepustí

**ID:** `SYMBOL-21f76db4ccd994f6` · **Volání `testWidgets`:** ř. 291 · **Callback:** `292–313` · **Původní název:** `🔴 „teď ji nemám" BEZ zaškrtnutí ⛔ pořád nepustí`

**Příprava:** [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7), [`main.klepni`](#symbol-bd211a0665e07c33) na `wizard_profile_icr_not_now`, pak `Další` a [`_settle`](#symbol-512160ec308d972b).

**Požadovaný assert contract:** Po volbě je vidět zaškrtnutí `wizard_profile_icr_ack` a text `Rozumím, že mi aplikace dávku na jídlo nespočítá.` jednou; po `Další` je dál vidět `Váš profil`.

**Meze:** Hláška brány se tu nekontroluje. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-64cf01c9155be585"></a>
#### 3.10 Po zaškrtnutí brána pustí

**ID:** `SYMBOL-64cf01c9155be585` · **Volání `testWidgets`:** ř. 315 · **Callback:** `316–332` · **Původní název:** `⭐ po zaškrtnutí brána PUSTÍ — dvě klepnutí, ⛔ nic víc`

**Příprava:** [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7), [`main.klepni`](#symbol-bd211a0665e07c33) na `wizard_profile_icr_not_now` a na `wizard_profile_icr_ack`, pak `Další` a [`_settle`](#symbol-512160ec308d972b).

**Požadovaný assert contract:** Text `Váš profil` už není vidět.

**Meze:** Na který krok průvodce přejde, se nekontroluje; text `reason` o splnění bez sítě a bez oprávnění je tvrzení autora testu. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-da4ef802cd40bf01"></a>
#### 3.11 Vyplněné ICR pustí také

**ID:** `SYMBOL-da4ef802cd40bf01` · **Volání `testWidgets`:** ř. 334 · **Callback:** `335–355` · **Původní název:** `⭐ vyplněné ICR pustí taky (hodnotu nikdo vynutit nemusí)`

**Příprava:** [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7), [`main.klepni`](#symbol-bd211a0665e07c33) na `wizard_profile_icr_have`, `Další` s prázdným polem, [`main.pockejNezHlaskaZmizi`](#symbol-31867e1e02e82f39), zápis `12` do pole `wizard_profile_icr` a znovu `Další`.

**Požadovaný assert contract:** Po prvním `Další` je dál vidět `Váš profil`; po zápisu hodnoty a dalším `Další` už ne.

**Meze:** Odeslaná mapa profilu se nesleduje; ověřuje se jen průchod krokem. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-8a3aa33890d51ecd"></a>
#### 3.12 Dokončení před krokem Profil brána neblokuje

**ID:** `SYMBOL-8a3aa33890d51ecd` · **Volání `testWidgets`:** ř. 357 · **Callback:** `358–377` · **Původní název:** `⚠️ ICR zůstává NEPOVINNÉ — únikový východ PŘED profilem drží`

**Příprava:** [`main.app`](#symbol-6a36c1a7080d772f) a [`_settle`](#symbol-512160ec308d972b), klepání na `Další`, dokud se neukáže `Dokončit teď` (nejvýš 20 pokusů), pak `Dokončit teď`.

**Požadovaný assert contract:** Před dokončením chybí `Váš profil`; `setWizardCompleted(true)` je zavolané právě jednou a je vidět `PŘEHLED`.

**Meze:** Na kterém kroku smyčka skončí, se nekontroluje, jen že to není Profil. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-66a8fef7d3f1caef"></a>
#### 3.13 Krok Profil je dál nepovinný

**ID:** `SYMBOL-66a8fef7d3f1caef` · **Volání `test`:** ř. 379 · **Callback:** `379–381` · **Původní název:** `⚠️ krok je DÁL nepovinný — brána vynucuje volbu, ⛔ ne hodnotu`

**Příprava:** Konstantní `ProfileStep()`.

**Požadovaný assert contract:** `optional` je `true`.

**Meze:** Že brána vynucuje volbu, ne hodnotu, je jen v názvu. Vazba: případ čte jen příznak volitelnosti kroku, bez rozhodnutí o ICR.

### Vlastní pomocné definice a registrace

<a id="symbol-cce8149028a49453"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-cce8149028a49453` · **Umístění:** `48` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsNotifier` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-5ab3c40c2ef97802).

<a id="symbol-721fa93bb4e054fb"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-721fa93bb4e054fb` · **Umístění:** `50` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-5ab3c40c2ef97802).

<a id="symbol-97f8f31ce039c4ba"></a>
#### `_MockAppSettingsSyncService`

**ID:** `SYMBOL-97f8f31ce039c4ba` · **Umístění:** `52–53` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsSyncService` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-5ab3c40c2ef97802).

<a id="symbol-512160ec308d972b"></a>
#### `_settle`

**ID:** `SYMBOL-512160ec308d972b` · **Umístění:** `55–62` · **Role:** pomocná definice

Doc komentář na ř. 55–56, deklarace na ř. 57: jednou `pump` a pak 4× `pump` po 350 ms; komentář to zdůvodňuje spinnerem kroku připojení CGM. Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 3.7, 3.8, 3.9, 3.10, 3.11, 3.12); dále helpery [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7), [`main.klepni`](#symbol-bd211a0665e07c33), [`main.pockejNezHlaskaZmizi`](#symbol-31867e1e02e82f39).

<a id="symbol-90fccacd9bd8257e"></a>
#### `main`

**ID:** `SYMBOL-90fccacd9bd8257e` · **Umístění:** `64–382` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu, vezme `GetIt.instance` a deklaruje pozdě nastavovaný mock nastavení. Lokální `void main()` registruje `setUp`, `setUpAll`, `tearDown`, 1 skupinu a 7 případů na nejvyšší úrovni a definuje lokální funkce [`main.put`](#symbol-1e9185e6c1879027), [`main.app`](#symbol-6a36c1a7080d772f), [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7), [`main.klepni`](#symbol-bd211a0665e07c33), [`main.pockejNezHlaskaZmizi`](#symbol-31867e1e02e82f39); volajícím je testovací framework.

<a id="symbol-fefc3cd673744fb2"></a>
#### `main.@group:1`

**ID:** `SYMBOL-fefc3cd673744fb2` · **Volání:** ř. 69 · **Umístění:** `69–148` · **Role:** registrační kořen

Skupina `⭐ pravidlo: kdy je člověk u ICR ROZHODNUTÝ` registruje 6 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6).

<a id="symbol-1e9185e6c1879027"></a>
#### `main.put`

**ID:** `SYMBOL-1e9185e6c1879027` · **Umístění:** `155–158` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-90fccacd9bd8257e)

Lokální funkce `main`: je-li typ v `GetIt` registrovaný, odregistruje ho, a zaregistruje instanci jako singleton. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-5ab3c40c2ef97802).

<a id="symbol-5ab3c40c2ef97802"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-5ab3c40c2ef97802` · **Volání:** ř. 160 · **Umístění:** `160–179` · **Role:** registrační kořen

Před každým případem: prázdné mockované předvolby, mock nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku), mock jazyka (`setLocale`), mock profilu (`getProfile` vrátí `null`, `updateProfile` prázdnou mapu) a mock synchronizace nastavení (`pull` vrátí 0); přes [`main.put`](#symbol-1e9185e6c1879027) je zaregistruje v `GetIt` spolu s novou instancí `LibreLinkUpService`.

<a id="symbol-12d5c6f844b45b2b"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-12d5c6f844b45b2b` · **Volání:** ř. 181 · **Umístění:** `181` · **Role:** registrační kořen

Jednou před případy zaregistruje přes `registerFallbackValue` náhradní hodnotu prázdné mapy pro argumentové matchery mocktailu.

<a id="symbol-85447546b039f4c5"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-85447546b039f4c5` · **Volání:** ř. 183 · **Umístění:** `183–193` · **Role:** registrační kořen

Po každém případu odregistruje z `GetIt` nastavení, jazyk, profil, synchronizaci nastavení a `LibreLinkUpService` (seznam closure volaný ve smyčce).

<a id="symbol-6a36c1a7080d772f"></a>
#### `main.app`

**ID:** `SYMBOL-6a36c1a7080d772f` · **Umístění:** `197–214` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-90fccacd9bd8257e)

Lokální funkce `main`: `GoRouter` s trasou `/` na `WizardV2Page` a pojmenovanou trasou `dashboard` s textem `PŘEHLED` (podle komentáře ř. 196 kvůli rozlišení propuštění od zablokování), zabalený do `MaterialApp.router` s českým jazykem. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 3.12); dále helper [`main.dojdiNaProfil`](#symbol-37263bf0f7b7e4b7).

<a id="symbol-37263bf0f7b7e4b7"></a>
#### `main.dojdiNaProfil`

**ID:** `SYMBOL-37263bf0f7b7e4b7` · **Umístění:** `219–228` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-90fccacd9bd8257e)

Lokální funkce `main`: vykreslí [`main.app`](#symbol-6a36c1a7080d772f), počká přes [`_settle`](#symbol-512160ec308d972b) a nejvýš 20× klepne na `Další`, dokud není vidět `Váš profil`; jinak případ selže přes `fail`. Doc komentář na ř. 216–218 uvádí, proč se kroky baterie, Nerušit a léčby hypo v testu neukazují (tvrzení o produkčním kódu, nečteno). Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 3.7, 3.8, 3.9, 3.10, 3.11).

<a id="symbol-bd211a0665e07c33"></a>
#### `main.klepni`

**ID:** `SYMBOL-bd211a0665e07c33` · **Umístění:** `230–235` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-90fccacd9bd8257e)

Lokální funkce `main`: posune prvek do viditelné oblasti, počká přes [`_settle`](#symbol-512160ec308d972b), klepne a znovu počká. Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 3.9, 3.10, 3.11).

<a id="symbol-31867e1e02e82f39"></a>
#### `main.pockejNezHlaskaZmizi`

**ID:** `SYMBOL-31867e1e02e82f39` · **Umístění:** `240–244` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-90fccacd9bd8257e)

Lokální funkce `main`: posune čas o 6 s, počká přes [`_settle`](#symbol-512160ec308d972b) a ověří, že hláška `wizard_brana_kroku` zmizela. Doc komentář na ř. 237–239 to zdůvodňuje tím, že by další klepnutí jinak trefilo hlášku místo tlačítka. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 3.11).

## Modul 4: `wizard_v2_live_value_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_live_value_test.dart`

Případy vykreslí kartu [`WizardCgmLiveValue`](../mobile/pruvodce-cgm-volba-a-prvni-hodnota.md#symbol-b45edd577c7f7320) přes [`main.host`](#symbol-172aee998ce1992b) s testovací sondou a čtou její text; sonda vrací `null` nebo [`WizardCgmSample`](../mobile/pruvodce-cgm-volba-a-prvni-hodnota.md#symbol-9a1cc6eb046f1dbb). Hlavička ř. 1–6 popisuje záměr: karta nesmí nic blokovat a dokud hodnota nedorazí, netvrdí úspěch. Případ 4.3 kontroluje zobrazení v mg/dl.

### Dohledatelné test cases

<a id="symbol-c5dcd6a5f471d355"></a>
#### 4.1 Dokud hodnota nedorazí, karta čeká a úspěch netvrdí

**ID:** `SYMBOL-c5dcd6a5f471d355` · **Volání `testWidgets`:** ř. 28 · **Callback:** `29–38` · **Původní název:** `dokud hodnota nedorazí, karta ČEKÁ (netvrdí úspěch)`

**Příprava:** [`main.host`](#symbol-172aee998ce1992b) se sondou, která vrátí `null`; `pump` a `pump` po 50 ms.

**Požadovaný assert contract:** Je vidět jeden text obsahující `Čekáme na první hodnotu` a žádný obsahující `Vidíme vás`.

**Meze:** Jak dlouho karta čeká ani opakování dotazu se nekontroluje. Vazba: případ ověřuje jen čekací stav karty bez hodnoty; převod jednotek se nepoužije.

<a id="symbol-1114b22592f62e6c"></a>
#### 4.2 První přijatá hodnota se ukáže v mmol/l

**ID:** `SYMBOL-1114b22592f62e6c` · **Volání `testWidgets`:** ř. 40 · **Callback:** `40–56` · **Původní název:** `první přijatá hodnota se ukáže v mmol/L`

**Příprava:** [`main.host`](#symbol-172aee998ce1992b) s výchozí jednotkou `mmol/L` a sondou vracející `WizardCgmSample` 6,4 mmol/l naměřený 7. 8. 2026 v 9:05; `pump` a `pump` po 50 ms.

**Požadovaný assert contract:** Je vidět přesně text `✅ Vidíme vás: 6,4 mmol/L` a text `naměřeno v 09:05`.

**Meze:** Formát čísla a času se zkouší jen pro český jazyk. Vazba: zobrazení v mmol/l jednotky nepřevádí; případ ověřuje jen text karty.

<a id="symbol-81b8bc96a26796a0"></a>
#### 4.3 Uživatel s jednotkou mg/dl vidí mg/dl

**ID:** `SYMBOL-81b8bc96a26796a0` · **Volání `testWidgets`:** ř. 58 · **Callback:** `58–74` · **Původní název:** `mg/dL uživatel vidí mg/dL`

**Příprava:** [`main.host`](#symbol-172aee998ce1992b) s jednotkou `mg/dL` a sondou vracející 6,4 mmol/l; `pump` a `pump` po 50 ms.

**Požadovaný assert contract:** Je vidět přesně text `✅ Vidíme vás: 115 mg/dL`.

**Meze:** Čas měření se nekontroluje; převod jednotky se ověřuje jen přes očekávaný text. Vazba: [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md).

### Vlastní pomocné definice a registrace

<a id="symbol-c5cb1b07b452a7d6"></a>
#### `main`

**ID:** `SYMBOL-c5cb1b07b452a7d6` · **Umístění:** `15–75` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu. Lokální `void main()` registruje 3 případy na nejvyšší úrovni a definuje lokální funkci [`main.host`](#symbol-172aee998ce1992b); volajícím je testovací framework.

<a id="symbol-172aee998ce1992b"></a>
#### `main.host`

**ID:** `SYMBOL-172aee998ce1992b` · **Umístění:** `18–26` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-c5cb1b07b452a7d6)

Lokální funkce `main`: `MaterialApp` s českým jazykem, v těle `WizardCgmLiveValue` se zadanou sondou a jednotkou (výchozí `mmol/L`). Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

## Modul 5: `wizard_v2_page_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_page_test.dart`

Případy vykreslí celý [`WizardV2Page`](../mobile/pruvodce-navigace.md#symbol-1555fb05dbc85a12) přes [`main.app`](#symbol-b6cb848a5d79ab76) v `MaterialApp` bez routeru, s dvojníky služeb ze `setUp`, a procházejí kroky klepnutím a systémovým Zpět. Hlavička ř. 1–13 popisuje záměr: připojení k Dexcomu [`DexcomConnectionTile`](../mobile/dexcom-senzor-a-pripojeni.md#symbol-79626b736702c8b9) je přímo v kroku průvodce a Zpět na prvním kroku průvodce neopustí.

### Dohledatelné test cases

<a id="symbol-00ee5e62bd8655d1"></a>
#### 5.1 Volba Dexcom vede na vestavěné připojení bez opuštění průvodce

**ID:** `SYMBOL-00ee5e62bd8655d1` · **Volání `testWidgets`:** ř. 100 · **Callback:** `101–120` · **Původní název:** `tester dojde ke CGM připojení, aniž by opustil wizard`

**Příprava:** [`main.app`](#symbol-b6cb848a5d79ab76) a [`_settle`](#symbol-bece955423082cd9); `Další`, volba `Dexcom` a znovu `Další`.

**Požadovaný assert contract:** Na úvodním kroku je vidět `Vítejte v GlucoBite 👋`; po volbě a `Další` je ve stromu jedna dlaždice `DexcomConnectionTile`.

**Meze:** Že by navigace ven případ shodila chybou routeru, je zdůvodnění hlavičky; skutečné připojení k Dexcomu se nezkouší. Vazba: navigace průvodce nemá vlastní CALC kartu; případ ověřuje jen texty a widgety ve stromu.

<a id="symbol-a9280e06588a8b14"></a>
#### 5.2 Systémové Zpět vrací krok a na prvním kroku průvodce neopustí

**ID:** `SYMBOL-a9280e06588a8b14` · **Volání `testWidgets`:** ř. 122 · **Callback:** `123–146` · **Původní název:** `systémové Zpět: uvnitř krok zpět, na prvním kroku NEZAVŘE app`

**Příprava:** [`main.app`](#symbol-b6cb848a5d79ab76) a [`_settle`](#symbol-bece955423082cd9); `Další`, pak `handlePopRoute` (systémové Zpět) na druhém kroku a znovu na prvním.

**Požadovaný assert contract:** Po `Další` je vidět `Odkud berete glykémii?`; po prvním Zpět `Vítejte v GlucoBite 👋`; po dalším Zpět je dál vidět uvítání a jeden text obsahující `Nastavení dokončete`.

**Meze:** Že se aplikace nezavře, dokládá jen to, že uvítání zůstane ve stromu; systémové ukončení se nesimuluje. Vazba: navigace průvodce nemá vlastní CALC kartu; případ ověřuje jen texty a widgety ve stromu.

### Vlastní pomocné definice a registrace

<a id="symbol-320b52ef795432d3"></a>
#### `MockAppSettingsNotifier`

**ID:** `SYMBOL-320b52ef795432d3` · **Umístění:** `33` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsNotifier` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d).

<a id="symbol-ed76742cd0ab03f6"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-ed76742cd0ab03f6` · **Umístění:** `35` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d).

<a id="symbol-66c735f93570d4d5"></a>
#### `MockAppSettingsSyncService`

**ID:** `SYMBOL-66c735f93570d4d5` · **Umístění:** `37–38` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsSyncService` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d).

<a id="symbol-bece955423082cd9"></a>
#### `_settle`

**ID:** `SYMBOL-bece955423082cd9` · **Umístění:** `40–47` · **Role:** pomocná definice

Doc komentář na ř. 40–41, deklarace na ř. 42: jednou `pump` a pak 4× `pump` po 350 ms; komentář to zdůvodňuje spinnerem živé karty s glykémií. Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

<a id="symbol-9e0949d62c67c9aa"></a>
#### `main`

**ID:** `SYMBOL-9e0949d62c67c9aa` · **Umístění:** `49–147` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu, vezme `GetIt.instance` a deklaruje pozdě nastavovaný mock nastavení. Lokální `void main()` registruje `setUp`, `tearDown` a 2 případy na nejvyšší úrovni a definuje lokální funkce [`main.put`](#symbol-3da7261f70bf58f8), [`main.app`](#symbol-b6cb848a5d79ab76); volajícím je testovací framework.

<a id="symbol-3da7261f70bf58f8"></a>
#### `main.put`

**ID:** `SYMBOL-3da7261f70bf58f8` · **Umístění:** `55–58` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-9e0949d62c67c9aa)

Lokální funkce `main`: je-li typ v `GetIt` registrovaný, odregistruje ho, a zaregistruje instanci jako singleton. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d).

<a id="symbol-0d5d7e3cdc6edc4d"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-0d5d7e3cdc6edc4d` · **Volání:** ř. 60 · **Umístění:** `60–79` · **Role:** registrační kořen

Před každým případem: prázdné mockované předvolby, mock nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku), mock jazyka (`setLocale`), mock profilu (`getProfile` vrátí `null`, `updateProfile` prázdnou mapu) a mock synchronizace nastavení (`pull` vrátí 0); přes [`main.put`](#symbol-3da7261f70bf58f8) je zaregistruje v `GetIt` spolu s novou instancí `LibreLinkUpService`.

<a id="symbol-a71e9f88738236f1"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-a71e9f88738236f1` · **Volání:** ř. 81 · **Umístění:** `81–91` · **Role:** registrační kořen

Po každém případu odregistruje z `GetIt` nastavení, jazyk, profil, synchronizaci nastavení a `LibreLinkUpService` (seznam closure volaný ve smyčce).

<a id="symbol-b6cb848a5d79ab76"></a>
#### `main.app`

**ID:** `SYMBOL-b6cb848a5d79ab76` · **Umístění:** `93–98` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-9e0949d62c67c9aa)

Lokální funkce `main`: konstantní `MaterialApp` s českým jazykem a domovskou stránkou `WizardV2Page`, bez routeru. Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

## Modul 6: `wizard_v2_permissions_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_permissions_test.dart`

Případy 6.1–6.2 vykreslí krok [`BatteryStep`](../mobile/pruvodce-v2-pero-dnd-baterie.md#symbol-c98460de41550ce0) přes [`main.host`](#symbol-8b53f9e40f6a5de6) bez pluginu oprávnění; případy 6.3–6.4 volají [`WizardController`](../mobile/pruvodce-navigace.md#symbol-0d1b69a11887fe13) a [`BatteryStep.showFor`](../mobile/pruvodce-v2-pero-dnd-baterie.md#symbol-1d0d9d74ec957387). Hlavička ř. 1–13 popisuje záměr: krok ukáže oprávnění k upozorněním i k běhu na pozadí, neznámý stav netvrdí a průvodce neblokuje.

### Dohledatelné test cases

<a id="symbol-5944068be4c00be0"></a>
#### 6.1 Krok nabídne upozornění i běh na pozadí

**ID:** `SYMBOL-5944068be4c00be0` · **Volání `testWidgets`:** ř. 53 · **Callback:** `53–63` · **Původní název:** `krok nabídne notifikace I běh na pozadí`

**Příprava:** [`main.host`](#symbol-8b53f9e40f6a5de6) vykreslí `BatteryStep().build` v posuvném těle.

**Požadovaný assert contract:** Texty `Upozornění`, `Běh na pozadí (baterie)`, `Povolit upozornění` a `Povolit běh na pozadí` jsou vidět každý jednou.

**Meze:** Stav oprávnění případ nekontroluje; krok ho přesto zjišťuje a dotaz v testu skončí chybou (podle komentáře ř. 69 v případu 6.2 plugin oprávnění chybí). Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-96b0e90154eba6d0"></a>
#### 6.2 Neznámý stav nic netvrdí a pokračování neblokuje

**ID:** `SYMBOL-96b0e90154eba6d0` · **Volání `testWidgets`:** ř. 65 · **Callback:** `65–92` · **Původní název:** `neznámý stav nic netvrdí a průchod NEBLOKUJE`

**Příprava:** [`main.host`](#symbol-8b53f9e40f6a5de6); po kontrole textů klepnutí na `Povolit upozornění`, pak `pump` a `pump` po 350 ms.

**Požadovaný assert contract:** Text `Stav se nepodařilo zjistit` je vidět 2× a `Povoleno — upozornění vám přijdou` chybí; je vidět věta, že pokračovat lze i bez povolení; po klepnutí je dál vidět `Upozornění`.

**Meze:** Že se netvrdí ani „nepovoleno“, případ nekontroluje. Že klepnutí skončí chybějícím pluginem, je jen v komentáři. Vazba: [CALC-CGM-PERMISSION-CACHE](../../technika/cgm-cache-opravneni.md#tri-stavy).

<a id="symbol-17a2aeabd33461a8"></a>
#### 6.3 Navigace průvodce na oprávněních nezávisí

**ID:** `SYMBOL-17a2aeabd33461a8` · **Volání `test`:** ř. 94 · **Callback:** `94–119` · **Původní název:** `navigace wizardu nemá na oprávněních žádnou bránu`

**Příprava:** `WizardController` nad kroky `WelcomeStep`, `BatteryStep` a `SummaryStep` s mockem nastavení ze `setUp`; `goTo(1)`, `next()` a `goToId`.

**Požadovaný assert contract:** Po `goTo(1)` je `index` 1, po `next()` 2 a `isLast` je `true`; `indexOfId('battery')` je 1, `goToId('battery')` vrátí `true` a `index` 1, `goToId('neexistuje')` vrátí `false`. Po `dispose` je `setWizardProgressStepId` zavolané aspoň jednou.

**Meze:** Oprávnění se nenastavuje; že `next()` podmínku „znát nesmí“, je záměr z komentáře. Vazba: zařazení a navigace kroku oprávnění nemají vlastní CALC kartu; případ stav oprávnění nečte a ověřuje jen návratové hodnoty controlleru.

<a id="symbol-01ed2d975d69f6d3"></a>
#### 6.4 Krok oprávnění se nabízí jen na Androidu

**ID:** `SYMBOL-01ed2d975d69f6d3` · **Volání `test`:** ř. 121 · **Callback:** `121–125` · **Původní název:** `krok oprávnění je Android-only (na iOS se nezobrazí)`

**Příprava:** Konstantní `BatteryStep()` a `WizardStepContext` s `isAndroid` `true` a `false`.

**Požadovaný assert contract:** `showFor` vrátí pro Android `true`, jinak `false`.

**Meze:** iOS se nespouští; jde jen o návratovou hodnotu `showFor`. Vazba: zařazení kroku oprávnění nemá vlastní CALC kartu; případ stav oprávnění nečte a ověřuje jen návratovou hodnotu `showFor`.

### Vlastní pomocné definice a registrace

<a id="symbol-622b5925e0bf689d"></a>
#### `main`

**ID:** `SYMBOL-622b5925e0bf689d` · **Umístění:** `30–126` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a deklaruje pozdě nastavovaný mock nastavení. Lokální `void main()` registruje `setUp` a 4 případy na nejvyšší úrovni a definuje lokální funkci [`main.host`](#symbol-8b53f9e40f6a5de6); volajícím je testovací framework.

<a id="symbol-3f18e50d3c11f49b"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-3f18e50d3c11f49b` · **Volání:** ř. 35 · **Umístění:** `35–38` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a mock nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku).

<a id="symbol-8b53f9e40f6a5de6"></a>
#### `main.host`

**ID:** `SYMBOL-8b53f9e40f6a5de6` · **Umístění:** `40–51` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-622b5925e0bf689d)

Lokální funkce `main`: `MaterialApp` s českým jazykem, v posuvném těle přes `Builder` vykreslí `BatteryStep().build`. Podle výskytu jména ve zdroji ho používají 2 z 4 případů modulu (č. 6.1, 6.2).

## Modul 7: `wizard_v2_profile_icr_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_profile_icr_test.dart`

Případy vykreslí samotný krok [`ProfileStep`](../mobile/pruvodce-profil.md#symbol-4aea27677629c032) přes [`main.host`](#symbol-61b1c37798e87713) s mockem [`ProfileRepository`](../mobile/profil-klient-a-stav.md#symbol-37b3e54a23ffa480) a sledují mapy předané [`ProfileRepository.updateProfile`](../mobile/profil-klient-a-stav.md#symbol-5c4794249716b447); odpověď [`ProfileRepository.getProfile`](../mobile/profil-klient-a-stav.md#symbol-83e05d9c69f036c0) nastavuje každý případ zvlášť. Hlavička ř. 1–23 popisuje záměr: předvyplnit ICR ze serverového profilu, ukládat ho pod klíčem `icr`, při nenačteném profilu klinické klíče neposílat a bez rozhodnutí klíč `icr` vynechat. ICR je v g sacharidů na 1 U (popisek pole: „g sacharidů na 1 j.“).

### Dohledatelné test cases

<a id="symbol-1fab1d16452bc32c"></a>
#### 7.1 ICR ze serveru se předvyplní jako ruční hodnota

**ID:** `SYMBOL-1fab1d16452bc32c` · **Volání `testWidgets`:** ř. 86 · **Callback:** `87–104` · **Zmrazený rozsah (historie):** `87–102` · **Původní název:** `ICR ze serveru se předvyplní a zůstane jako ruční hodnota`

**Příprava:** `getProfile` vrátí `icr` 11,0 a `isf_manual` 2,0; [`main.host`](#symbol-61b1c37798e87713) vykreslí `ProfileStep().build`.

**Požadovaný assert contract:** Je vidět text `11,0` a popisek `ICR ručně (g sacharidů na 1 j.)`; prvky s klíči `wizard_profile_icr_choose` a `wizard_profile_icr_no_value` chybí.

**Meze:** Že pole čte čárku i tečku, je jen v komentáři ř. 95–96 a nekontroluje se. ISF se nekontroluje. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-0ab90c7ff1ea37c7"></a>
#### 7.2 Ruční ICR se uloží do profilu pod klíčem icr

**ID:** `SYMBOL-0ab90c7ff1ea37c7` · **Volání `testWidgets`:** ř. 106 · **Callback:** `106–123` · **Zmrazený rozsah (historie):** `104–121` · **Původní název:** `ruční ICR se uloží do profilu pod klíč icr`

**Příprava:** `getProfile` vrátí `null`; [`main.host`](#symbol-61b1c37798e87713), [`main.tapChoice`](#symbol-e13ffe62808c9034) na `wizard_profile_icr_have`, zápis `10` do pole `wizard_profile_icr`, čekání 1500 ms; odeslané mapy z [`main.sentPayloads`](#symbol-f28e9ee38e02749d).

**Požadovaný assert contract:** Odeslaných map je aspoň jedna a poslední má `icr` = 10,0.

**Meze:** Komentář ř. 114 uvádí ukládání s prodlevou po psaní; délku prodlevy případ nekontroluje, jen čeká 1500 ms. Odpověď serveru je atrapa. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision), [CALC-WIZARD-PS-SAVE-REVISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-save-revision).

<a id="symbol-f1ced15f284bc43e"></a>
#### 7.3 Když se profil nenačte, ICR ani ISF se nemažou

**ID:** `SYMBOL-f1ced15f284bc43e` · **Volání `testWidgets`:** ř. 125 · **Callback:** `125–147` · **Zmrazený rozsah (historie):** `123–145` · **Původní název:** `když se profil nenačte, ICR ani ISF se NEmažou`

**Příprava:** `getProfile` vyhodí výjimku `offline`; [`main.host`](#symbol-61b1c37798e87713), zápis `80` do textového pole `at(2)` (podle komentáře váha), čekání 1500 ms; [`main.sentPayloads`](#symbol-f28e9ee38e02749d).

**Požadovaný assert contract:** Odeslaných map je aspoň jedna; každá má `weight_kg` = 80,0 a nemá klíč `icr` ani `isf_manual`.

**Meze:** Že by `null` serverovou hodnotu smazal, je tvrzení komentáře o serveru (nečteno). Pořadí polí kroku určuje produkční krok (nečteno). Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision), [CALC-WIZARD-PS-SAVE-REVISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-save-revision).

<a id="symbol-ffacb7c84df78af7"></a>
#### 7.4 Výchozí stav je nerozhodnuto a klíč icr se neposílá

**ID:** `SYMBOL-ffacb7c84df78af7` · **Volání `testWidgets`:** ř. 149 · **Callback:** `150–178` · **Zmrazený rozsah (historie):** `148–176` · **Původní název:** `⭐ výchozí stav je NEROZHODNUTO — nic se nepředvybírá`

**Příprava:** `getProfile` vrátí `null`; [`main.host`](#symbol-61b1c37798e87713); po kontrole stavu zápis `80` do pole `at(2)` a čekání 1500 ms; [`main.sentPayloads`](#symbol-f28e9ee38e02749d).

**Požadovaný assert contract:** Prvek `wizard_profile_icr_choose` je vidět jednou, pole `wizard_profile_icr` chybí a je vidět aspoň jeden text obsahující `dávku na jídlo nespočítá`; odeslaných map je aspoň jedna a žádná nemá klíč `icr` ani `isf_manual`.

**Meze:** Hodnota váhy v mapě se tu nekontroluje. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision), [CALC-WIZARD-PS-SAVE-REVISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-save-revision).

<a id="symbol-1abeecd6ee2d3c1f"></a>
#### 7.5 Vědomé „teď ji nemám“ pošle null a ukáže následek

**ID:** `SYMBOL-1abeecd6ee2d3c1f` · **Volání `testWidgets`:** ř. 180 · **Callback:** `181–207` · **Zmrazený rozsah (historie):** `179–205` · **Původní název:** `⭐ vědomé „teď ji nemám" pošle null a řekne, co to znamená`

**Příprava:** `getProfile` vrátí `null`; [`main.host`](#symbol-61b1c37798e87713), [`main.tapChoice`](#symbol-e13ffe62808c9034) na `wizard_profile_icr_not_now`, čekání 1500 ms; [`main.sentPayloads`](#symbol-f28e9ee38e02749d).

**Požadovaný assert contract:** Prvek `wizard_profile_icr_no_value` je vidět jednou a `wizard_profile_icr_choose` chybí; odeslaných map je aspoň jedna a poslední má klíč `icr` s hodnotou `null` a nemá klíč `isf_manual`.

**Meze:** Text následku se nekontroluje, jen klíč prvku. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision), [CALC-WIZARD-PS-SAVE-REVISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-save-revision).

<a id="symbol-da638062b66988c5"></a>
#### 7.6 Volba se pamatuje po znovuotevření kroku

**ID:** `SYMBOL-da638062b66988c5` · **Volání `testWidgets`:** ř. 209 · **Callback:** `210–230` · **Zmrazený rozsah (historie):** `208–228` · **Původní název:** `volba se pamatuje — návrat na krok se neptá znovu`

**Příprava:** `getProfile` vrátí `null`; [`main.host`](#symbol-61b1c37798e87713), [`main.tapChoice`](#symbol-e13ffe62808c9034) na `wizard_profile_icr_not_now`, nahrazení kroku prázdným widgetem a nové vykreslení přes [`main.host`](#symbol-61b1c37798e87713).

**Požadovaný assert contract:** Po znovuotevření je prvek `wizard_profile_icr_no_value` vidět jednou a `wizard_profile_icr_choose` chybí.

**Meze:** Kde se volba pamatuje, případ neurčuje; odeslané mapy se tu nesledují. Vazba: [CALC-WIZARD-PS-DECISION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-profile-decision).

<a id="symbol-3704b72efb5edbc9"></a>
#### 7.7 Krok Profil je nepovinný

**ID:** `SYMBOL-3704b72efb5edbc9` · **Volání `test`:** ř. 232 · **Callback:** `232–234` · **Zmrazený rozsah (historie):** `230–232` · **Původní název:** `krok je nepovinný — profil není podmínka funkčnosti`

**Příprava:** Konstantní `ProfileStep()`.

**Požadovaný assert contract:** `optional` je `true`.

**Meze:** Že profil není podmínkou funkčnosti, je jen v názvu. Vazba: případ čte jen příznak volitelnosti kroku, bez rozhodnutí o ICR.

### Vlastní pomocné definice a registrace

<a id="symbol-98219d1c8ee2fdb5"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-98219d1c8ee2fdb5` · **Umístění:** `36` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-8dc4ef3a9a53b601), [`main.@setUp:1`](#symbol-9d0efcbb15c9faee).

<a id="symbol-8dc4ef3a9a53b601"></a>
#### `main`

**ID:** `SYMBOL-8dc4ef3a9a53b601` · **Umístění:** `38–235` · **Zmrazený rozsah (historie):** `38–233` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu, vezme `GetIt.instance` a deklaruje pozdě nastavovaný mock profilu. Lokální `void main()` registruje `setUpAll`, `setUp`, `tearDown` a 7 případů na nejvyšší úrovni a definuje lokální funkce [`main.host`](#symbol-61b1c37798e87713), [`main.tapChoice`](#symbol-e13ffe62808c9034), [`main.sentPayloads`](#symbol-f28e9ee38e02749d); volajícím je testovací framework.

<a id="symbol-6a319c03c7825e6f"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-6a319c03c7825e6f` · **Volání:** ř. 44 · **Umístění:** `44` · **Role:** registrační kořen

Jednou před případy zaregistruje přes `registerFallbackValue` náhradní hodnotu prázdné mapy pro argumentové matchery mocktailu.

<a id="symbol-9d0efcbb15c9faee"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-9d0efcbb15c9faee` · **Volání:** ř. 46 · **Umístění:** `46–55` · **Role:** registrační kořen

Před každým případem: prázdné mockované předvolby, nový mock profilu s `updateProfile` vracejícím prázdnou mapu a jeho registrace v `GetIt` (předchozí registrace se odregistruje).

<a id="symbol-b38d2dd396d11464"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-b38d2dd396d11464` · **Volání:** ř. 57 · **Umístění:** `57` · **Role:** registrační kořen

Po každém případu odregistruje mock profilu z `GetIt`.

<a id="symbol-61b1c37798e87713"></a>
#### `main.host`

**ID:** `SYMBOL-61b1c37798e87713` · **Umístění:** `59–70` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-8dc4ef3a9a53b601)

Lokální funkce `main`: `MaterialApp` s českým jazykem, v posuvném těle přes `Builder` vykreslí `ProfileStep().build`. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6).

<a id="symbol-e13ffe62808c9034"></a>
#### `main.tapChoice`

**ID:** `SYMBOL-e13ffe62808c9034` · **Umístění:** `73–79` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-8dc4ef3a9a53b601)

Lokální funkce `main`: najde prvek podle klíče, posune ho do viditelné oblasti, klepne a pokaždé počká na `pumpAndSettle` (doc komentář ř. 72: krok je delší než testovací plátno). Podle výskytu jména ve zdroji ho používají 3 z 7 případů modulu (č. 7.2, 7.5, 7.6).

<a id="symbol-f28e9ee38e02749d"></a>
#### `main.sentPayloads`

**ID:** `SYMBOL-f28e9ee38e02749d` · **Umístění:** `81–84` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-8dc4ef3a9a53b601)

Lokální funkce `main`: ověří volání `updateProfile` se zachycením argumentu a vrátí zachycené mapy jako seznam. Podle výskytu jména ve zdroji ho používají 4 z 7 případů modulu (č. 7.2, 7.3, 7.4, 7.5).

## Modul 8: `wizard_v2_progress_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_progress_test.dart`

Případy 8.1–8.6 a 8.12 volají čistou funkci [`WizardController.resolveSavedProgress`](../mobile/pruvodce-navigace.md#symbol-430d1bd19eafe7b6) přes [`_resolve`](#symbol-c47cf25c316f5837) a čtou [`WizardProgressResolution`](../mobile/pruvodce-navigace.md#symbol-f7f4297d84c873df); případy 8.7–8.11 a 8.13 obnovují a ukládají postup přes [`WizardController.restoreProgress`](../mobile/pruvodce-navigace.md#symbol-e97b22ea6cd4156a) a mock [`UserSettingsService.getWizardProgressStepId`](../mobile/mistni-nastaveni.md#symbol-129957b61e821e3a) a [`UserSettingsService.setWizardProgressStepId`](../mobile/mistni-nastaveni.md#symbol-9a657fe947d9cd05); případy 8.14–8.18 čtou skutečný seznam kroků z [`buildWizardV2Steps`](../mobile/pruvodce-navigace.md#symbol-1c8542fa3608a039). Hlavička ř. 1–19 popisuje záměr: postup se ukládá podle `id` kroku, ne podle indexu, a stará čísla se překládají podle dnešního pořadí. Modulová konstanta `_order130` drží pinnuté pořadí id kroků starší verze.

### Dohledatelné test cases

<a id="symbol-ea0bc17cc68ab67f"></a>
#### 8.1 Bez uložené hodnoty se začíná od začátku a nic se nezapisuje

**ID:** `SYMBOL-ea0bc17cc68ab67f` · **Volání `test`:** ř. 84 · **Callback:** `84–90` · **Skupina:** [`main.@group:1`](#symbol-e78b7f436aab0e98) · **Původní název:** `nic uloženo ⇒ od začátku, nic se nezapisuje`

**Příprava:** [`_resolve`](#symbol-c47cf25c316f5837) pro `null`, prázdný řetězec a řetězec mezer se seznamem `ids` z `main`.

**Požadovaný assert contract:** Pokaždé je `index` 0 a `idToPersist` `null`.

**Meze:** Volá se jen čistá statická funkce. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-097bd16e5349d097"></a>
#### 8.2 Uložené id vede na index téhož kroku a nic se nezapisuje

**ID:** `SYMBOL-097bd16e5349d097` · **Volání `test`:** ř. 92 · **Callback:** `92–99` · **Skupina:** [`main.@group:1`](#symbol-e78b7f436aab0e98) · **Původní název:** `` uložené `id` ⇒ index TOHO kroku, nic se nezapisuje ``

**Příprava:** [`_resolve`](#symbol-c47cf25c316f5837) pro `target_range`, `welcome` a `summary`.

**Požadovaný assert contract:** `target_range` dá `index` 2 a `idToPersist` `null`; `welcome` dá index 0 a `summary` index 4.

**Meze:** `idToPersist` se kontroluje jen u `target_range`. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-9e161d465de885e9"></a>
#### 8.3 Staré číslo v rozsahu vede na týž krok a uloží se zpět jako id

**ID:** `SYMBOL-9e161d465de885e9` · **Volání `test`:** ř. 101 · **Callback:** `101–113` · **Skupina:** [`main.@group:1`](#symbol-e78b7f436aab0e98) · **Původní název:** `` 🔴 staré číslo v rozsahu ⇒ týž krok + uložit zpět jako `id` ``

**Příprava:** [`_resolve`](#symbol-c47cf25c316f5837) pro `3`, `0` a `4`.

**Požadovaný assert contract:** `3` dá index 3 a `idToPersist` `thresholds`; `0` index 0 a `welcome`; `4` index 4 a `summary`.

**Meze:** Jen tento seznam kroků. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-83dcc880b5db5307"></a>
#### 8.4 Staré číslo mimo rozsah vede na začátek a nahradí se id

**ID:** `SYMBOL-83dcc880b5db5307` · **Volání `test`:** ř. 115 · **Callback:** `115–125` · **Skupina:** [`main.@group:1`](#symbol-e78b7f436aab0e98) · **Původní název:** `` staré číslo MIMO rozsah ⇒ od začátku, číslo se nahradí `id` ``

**Příprava:** [`_resolve`](#symbol-c47cf25c316f5837) pro `5` a `-1`.

**Požadovaný assert contract:** Pro `5` i `-1` je `index` 0 a `idToPersist` `welcome`.

**Meze:** Věta komentáře o dřívějším ořezu na poslední krok je historická poznámka. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-1a65044fb21f649a"></a>
#### 8.5 Neznámé id nepadá, začíná od začátku a nezapisuje

**ID:** `SYMBOL-1a65044fb21f649a` · **Volání `test`:** ř. 127 · **Callback:** `128–132` · **Skupina:** [`main.@group:1`](#symbol-e78b7f436aab0e98) · **Původní název:** `` neznámé `id` (krok odstraněn) ⇒ ⛔ nepadá, od začátku, nezapisuje ``

**Příprava:** [`_resolve`](#symbol-c47cf25c316f5837) pro `zmizely_krok`.

**Požadovaný assert contract:** `index` je 0 a `idToPersist` `null`.

**Meze:** „Nepadá“ dokládá jen to, že volání vrátí výsledek. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-e3a08e95457e6137"></a>
#### 8.6 Prázdný seznam kroků dá index 0 bez zápisu

**ID:** `SYMBOL-e3a08e95457e6137` · **Volání `test`:** ř. 134 · **Callback:** `134–138` · **Skupina:** [`main.@group:1`](#symbol-e78b7f436aab0e98) · **Původní název:** `prázdný seznam kroků ⇒ index 0 bez zápisu (žádná výjimka)`

**Příprava:** [`_resolve`](#symbol-c47cf25c316f5837) pro `3` s prázdným seznamem.

**Požadovaný assert contract:** `index` je 0 a `idToPersist` `null`.

**Meze:** Zkouší se jen uložené `3`. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-f66b58e4f4476871"></a>
#### 8.7 Uložené id obnoví týž krok a do úložiště se nesahá

**ID:** `SYMBOL-f66b58e4f4476871` · **Volání `test`:** ř. 156 · **Callback:** `156–167` · **Skupina:** [`main.@group:2`](#symbol-da6eed385842eeec) · **Původní název:** `` uložené `id` ⇒ obnoví se ten krok, do úložiště se nesahá ``

**Příprava:** Mock `getWizardProgressStepId` vrátí `target_range`; `WizardController` nad [`main.@group:2.steps`](#symbol-f9bef73b764f5524) a `restoreProgress()`.

**Požadovaný assert contract:** `index` je 2, `current.id` `target_range` a `setWizardProgressStepId` se nezavolá.

**Meze:** Úložiště je jen mock. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-6b5f902a400b6972"></a>
#### 8.8 Staré číslo obnoví týž krok a hned se přepíše na id

**ID:** `SYMBOL-6b5f902a400b6972` · **Volání `test`:** ř. 169 · **Callback:** `169–182` · **Skupina:** [`main.@group:2`](#symbol-da6eed385842eeec) · **Původní název:** `` 🔴 staré číslo ⇒ týž krok + HNED se přepíše na `id` ``

**Příprava:** Mock vrátí `2`; `WizardController` nad [`main.@group:2.steps`](#symbol-f9bef73b764f5524) a `restoreProgress()`.

**Požadovaný assert contract:** `index` je 2, `current.id` `target_range` a `setWizardProgressStepId('target_range')` je zavolané právě jednou.

**Meze:** Že migrace musí proběhnout při obnově, ne až při `Další`, je zdůvodnění komentáře. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-ae779dd02cefbb79"></a>
#### 8.9 Neznámé id obnoví začátek, nepadá a nezapisuje

**ID:** `SYMBOL-ae779dd02cefbb79` · **Volání `test`:** ř. 184 · **Callback:** `184–195` · **Skupina:** [`main.@group:2`](#symbol-da6eed385842eeec) · **Původní název:** `` neznámé `id` ⇒ od začátku, nepadá, nezapisuje ``

**Příprava:** Mock vrátí `krok_co_uz_neni`; `WizardController` nad [`main.@group:2.steps`](#symbol-f9bef73b764f5524) a `restoreProgress()`.

**Požadovaný assert contract:** `index` je 0, `current.id` `welcome` a `setWizardProgressStepId` se nezavolá.

**Meze:** „Nepadá“ dokládá jen dokončení obnovy. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-a3a6a4a5d165e86d"></a>
#### 8.10 Navigace ukládá id aktuálního kroku, ne index

**ID:** `SYMBOL-a3a6a4a5d165e86d` · **Volání `test`:** ř. 197 · **Callback:** `197–216` · **Skupina:** [`main.@group:2`](#symbol-da6eed385842eeec) · **Původní název:** `` navigace ukládá `id` aktuálního kroku, ⛔ ne index ``

**Příprava:** `WizardController` nad [`main.@group:2.steps`](#symbol-f9bef73b764f5524); `next()`, `goTo(3)` a `back()`.

**Požadovaný assert contract:** Zachycené argumenty `setWizardProgressStepId` jsou přesně `cgm_source`, `thresholds` a `target_range` v tomto pořadí a žádný nejde přečíst jako celé číslo (`int.tryParse` vrátí `null`).

**Meze:** Komentář ř. 204–206 vysvětluje, proč případ používá jediné `verify` se zachycením. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-ed2082870a12053f"></a>
#### 8.11 Uložené id po vložení kroku doprostřed ukazuje pořád na týž krok

**ID:** `SYMBOL-ed2082870a12053f` · **Volání `test`:** ř. 226 · **Callback:** `227–264` · **Skupina:** [`main.@group:3`](#symbol-fcd779e9c9eb8f0a) · **Původní název:** `` ⭐ uložené `id` ukazuje pořád na TÝŽ krok, i když se posunul index ``

**Příprava:** `WizardController` nad seznamem `before` (`welcome`, `cgm_source`, `target_range`, `summary`), `goTo(2)` a zachycení posledního uloženého id; pak mock `getWizardProgressStepId` vrátí toto id a nový controller nad seznamem `after` s krokem `novy_povinny_krok` před `target_range` provede `restoreProgress()`.

**Požadovaný assert contract:** Uložené id je `target_range`; po obnově nad `after` je `index` 3 a `current.id` `target_range`.

**Meze:** Komentář ř. 257–260 tvrdí, že uložené číslo by uživatele poslalo na `summary`. Případ 8.12 ale na seznamu se stejnými id ve stejném pořadí ukazuje, že číslo `2` vede na `novy_povinny_krok` (index 2), index 3 je `target_range` a `summary` je až na konci seznamu. Platí kód (FIND-D3-2050). Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-04743ab73df0088e"></a>
#### 8.12 Staré číslo by po vložení kroku ukázalo na jiný krok

**ID:** `SYMBOL-04743ab73df0088e` · **Volání `test`:** ř. 266 · **Callback:** `267–281` · **Skupina:** [`main.@group:3`](#symbol-fcd779e9c9eb8f0a) · **Původní název:** `kontrast: staré ČÍSLO by po vložení kroku ukázalo na JINÝ krok`

**Příprava:** [`_resolve`](#symbol-c47cf25c316f5837) pro `2` se seznamem id `welcome`, `cgm_source`, `novy_povinny_krok`, `target_range`, `summary`.

**Požadovaný assert contract:** `index` je 2 a `idToPersist` `novy_povinny_krok`.

**Meze:** Případ dokládá jen překlad čísla; že se proto ukládá id, je zdůvodnění komentáře. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-edf755651ea3ef49"></a>
#### 8.13 Odstranění kroku před rozdělaným místem id nerozbije

**ID:** `SYMBOL-edf755651ea3ef49` · **Volání `test`:** ř. 283 · **Callback:** `284–298` · **Skupina:** [`main.@group:3`](#symbol-fcd779e9c9eb8f0a) · **Původní název:** `` odstranění kroku PŘED rozdělaným místem ⇒ `id` pořád sedí ``

**Příprava:** Mock vrátí `target_range`; `WizardController` nad seznamem bez `cgm_source` (`welcome`, `target_range`, `summary`) a `restoreProgress()`.

**Požadovaný assert contract:** `index` je 1 a `current.id` `target_range`.

**Meze:** Jen tento seznam kroků. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-8c69a51881392be7"></a>
#### 8.14 Id kroků skutečného průvodce jsou jedinečná a nejsou číselná

**ID:** `SYMBOL-8c69a51881392be7` · **Volání `test`:** ř. 308 · **Callback:** `308–317` · **Skupina:** [`main.@group:4`](#symbol-81779c86d14e0a2a) · **Původní název:** `` `id` jsou unikátní a ⛔ žádné není čistě číselné ``

**Příprava:** [`main.@group:4.idsFor`](#symbol-faec3d9dc3fa0d8c) s kontextem Android s katalogem hypo.

**Požadovaný assert contract:** Počet různých id se rovná počtu id; každé id je bez okrajových mezer, neprázdné a `int.tryParse` pro ně vrátí `null`.

**Meze:** Kontroluje se jen kontext Android s katalogem. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-9516106ac6bce72a"></a>
#### 8.15 Pořadí kroků je připnuté na pořadí starší verze

**ID:** `SYMBOL-9516106ac6bce72a` · **Volání `test`:** ř. 319 · **Callback:** `320–328` · **Skupina:** [`main.@group:4`](#symbol-81779c86d14e0a2a) · **Původní název:** `⚠️ pořadí z 1.3.0+5 je pinnuté, dokud mají lidé v úložišti číslo`

**Příprava:** [`main.@group:4.idsFor`](#symbol-faec3d9dc3fa0d8c) s kontextem Android s katalogem hypo.

**Požadovaný assert contract:** Seznam id se rovná modulové konstantě `_order130` (od `welcome` po `whats_next`).

**Meze:** Pokyny komentáře, kdy pin aktualizovat, jsou poznámka autora testu, ne kontrola. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-c40d3b33b2fe5303"></a>
#### 8.16 Stará čísla se na Androidu přeloží na správný krok

**ID:** `SYMBOL-c40d3b33b2fe5303` · **Volání `test`:** ř. 330 · **Callback:** `330–344` · **Skupina:** [`main.@group:4`](#symbol-81779c86d14e0a2a) · **Původní název:** `🔴 stará čísla z 1.3.0+5 se přeloží na správný krok (Android)`

**Příprava:** [`main.@group:4.idsFor`](#symbol-faec3d9dc3fa0d8c) s kontextem Android s katalogem hypo a [`_resolve`](#symbol-c47cf25c316f5837) pro čísla.

**Požadovaný assert contract:** `5` dá `target_range`, `6` `thresholds`, `13` `wearables` a `15` `whats_next`; pro každé `n` od 0 po poslední index je `index` rovné `n` a `idToPersist` id na pozici `n`.

**Meze:** Překládá se podle dnešního seznamu, ne podle seznamu z doby uložení. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-34fea89543cfc1be"></a>
#### 8.17 Na iOS chybí baterie a Nerušit a číslo se překládá podle iOS seznamu

**ID:** `SYMBOL-34fea89543cfc1be` · **Volání `test`:** ř. 346 · **Callback:** `346–353` · **Skupina:** [`main.@group:4`](#symbol-81779c86d14e0a2a) · **Původní název:** `` iOS: bez `battery`/`dnd` — číslo se překládá podle iOS seznamu ``

**Příprava:** [`main.@group:4.idsFor`](#symbol-faec3d9dc3fa0d8c) s kontextem iOS s katalogem hypo a [`_resolve`](#symbol-c47cf25c316f5837) pro `3`.

**Požadovaný assert contract:** Seznam neobsahuje `battery` ani `dnd` a `3` dá `target_range`.

**Meze:** Že číslo vzniklo na iOS, je předpoklad komentáře. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

<a id="symbol-3a7969ee57b21e5c"></a>
#### 8.18 Bez katalogu hypo chybí krok léčby a zbytek drží

**ID:** `SYMBOL-3a7969ee57b21e5c` · **Volání `test`:** ř. 355 · **Callback:** `355–361` · **Skupina:** [`main.@group:4`](#symbol-81779c86d14e0a2a) · **Původní název:** `` bez katalogu hypo (starší DI) chybí `rescue`, zbytek drží ``

**Příprava:** [`main.@group:4.idsFor`](#symbol-faec3d9dc3fa0d8c) s kontextem Android bez katalogu a [`_resolve`](#symbol-c47cf25c316f5837) pro `profile`.

**Požadovaný assert contract:** Seznam neobsahuje `rescue`, má o 1 id méně než `_order130` a `profile` dá index rovný poloze `profile` v seznamu.

**Meze:** „Zbytek drží“ dokládá jen délka seznamu a poloha `profile`, ne celé pořadí. Vazba: obnova postupu a navigace průvodce nemají vlastní CALC kartu; případ ověřuje jen index a id kroku.

### Vlastní pomocné definice a registrace

<a id="symbol-529a948fb7818ed3"></a>
#### `_Step`

**ID:** `SYMBOL-529a948fb7818ed3` · **Umístění:** `32–48` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 32–33, deklarace na ř. 34: minimální krok [`WizardStep`](../mobile/pruvodce-karty-a-kontrakt.md#symbol-4e0bf87372c9a43a) pro testy navigace s poli `id` a `optional`; `title` vrací `id` a `build` prázdný widget. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 8.11, 8.13); dále helper [`main.@group:2.steps`](#symbol-f9bef73b764f5524).

<a id="symbol-d6d3a93b58886c3f"></a>
#### `_Step.new`

**ID:** `SYMBOL-d6d3a93b58886c3f` · **Umístění:** `35` · **Role:** konstruktor třídy · **Vlastník:** [`_Step`](#symbol-529a948fb7818ed3)

Konstantní konstruktor s povinným `id` a volitelným `optional` (výchozí `false`).

<a id="symbol-b2e856b0f89ae2f8"></a>
#### `_Step.title`

**ID:** `SYMBOL-b2e856b0f89ae2f8` · **Umístění:** `43–44` · **Role:** člen třídy · **Vlastník:** [`_Step`](#symbol-529a948fb7818ed3)

Vrátí `id`.

<a id="symbol-cb69f2bfe2d84b04"></a>
#### `_Step.build`

**ID:** `SYMBOL-cb69f2bfe2d84b04` · **Umístění:** `46–47` · **Role:** člen třídy · **Vlastník:** [`_Step`](#symbol-529a948fb7818ed3)

Vrátí `SizedBox.shrink()`.

<a id="symbol-c47cf25c316f5837"></a>
#### `_resolve`

**ID:** `SYMBOL-c47cf25c316f5837` · **Umístění:** `71–72` · **Role:** pomocná definice

Volá [`WizardController.resolveSavedProgress`](../mobile/pruvodce-navigace.md#symbol-430d1bd19eafe7b6) s uloženou hodnotou a seznamem id. Podle výskytu jména ve zdroji ho používá 10 z 18 případů modulu (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.12, 8.16, 8.17, 8.18).

<a id="symbol-b4ad5d1fc2798717"></a>
#### `main`

**ID:** `SYMBOL-b4ad5d1fc2798717` · **Umístění:** `74–363` · **Role:** registrační kořen

Registrační kořen se seznamem `ids` (`welcome`, `cgm_source`, `target_range`, `thresholds`, `summary`). Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-e78b7f436aab0e98"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e78b7f436aab0e98` · **Volání:** ř. 83 · **Umístění:** `83–139` · **Role:** registrační kořen

Skupina `resolveSavedProgress — čistý překlad uložené hodnoty` registruje 6 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6).

<a id="symbol-da6eed385842eeec"></a>
#### `main.@group:2`

**ID:** `SYMBOL-da6eed385842eeec` · **Volání:** ř. 141 · **Umístění:** `141–217` · **Role:** registrační kořen

Skupina `WizardController.restoreProgress — s úložištěm` registruje `setUp` a 4 případy (č. 8.7, 8.8, 8.9, 8.10) a definuje lokální funkci [`main.@group:2.steps`](#symbol-f9bef73b764f5524). Skupina deklaruje pozdě nastavovaný mock nastavení.

<a id="symbol-d99f43c1766ebfdb"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-d99f43c1766ebfdb` · **Volání:** ř. 144 · **Umístění:** `144–146` · **Role:** registrační kořen

Před každým případem skupiny vytvoří mock nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku).

<a id="symbol-f9bef73b764f5524"></a>
#### `main.@group:2.steps`

**ID:** `SYMBOL-f9bef73b764f5524` · **Umístění:** `148–154` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-da6eed385842eeec)

Lokální funkce skupiny: vrátí konstantní kroky [`_Step`](#symbol-529a948fb7818ed3) `welcome`, `cgm_source`, `target_range` a nepovinné `thresholds` a `summary`. Podle výskytu jména ve zdroji ho používají 4 z 18 případů modulu (č. 8.7, 8.8, 8.9, 8.10).

<a id="symbol-fcd779e9c9eb8f0a"></a>
#### `main.@group:3`

**ID:** `SYMBOL-fcd779e9c9eb8f0a` · **Volání:** ř. 219 · **Umístění:** `219–299` · **Role:** registrační kořen

Skupina `🔴 vložení kroku doprostřed` registruje `setUp` a 3 případy (č. 8.11, 8.12, 8.13). Skupina deklaruje pozdě nastavovaný mock nastavení.

<a id="symbol-4e427d275df51f93"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-4e427d275df51f93` · **Volání:** ř. 222 · **Umístění:** `222–224` · **Role:** registrační kořen

Před každým případem skupiny vytvoří mock nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku).

<a id="symbol-81779c86d14e0a2a"></a>
#### `main.@group:4`

**ID:** `SYMBOL-81779c86d14e0a2a` · **Volání:** ř. 301 · **Umístění:** `301–362` · **Role:** registrační kořen

Skupina `reálný registr kroků (buildWizardV2Steps)` registruje 5 případů (č. 8.14, 8.15, 8.16, 8.17, 8.18) a definuje lokální funkci [`main.@group:4.idsFor`](#symbol-faec3d9dc3fa0d8c). Skupina deklaruje kontexty `android` a `ios` s katalogem hypo.

<a id="symbol-faec3d9dc3fa0d8c"></a>
#### `main.@group:4.idsFor`

**ID:** `SYMBOL-faec3d9dc3fa0d8c` · **Umístění:** `305–306` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-81779c86d14e0a2a)

Lokální funkce skupiny: vrátí id kroků z [`buildWizardV2Steps`](../mobile/pruvodce-navigace.md#symbol-1c8542fa3608a039) pro zadaný kontext. Podle výskytu jména ve zdroji ho používá 5 z 18 případů modulu (č. 8.14, 8.15, 8.16, 8.17, 8.18).

## Modul 9: `wizard_v2_rescue_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_rescue_test.dart`

Případ 9.1 vykreslí krok [`RescueStep`](../mobile/pruvodce-katalogem-lecby.md#symbol-9f0c25bdedf9a233) přes [`main.host`](#symbol-36d75fdd48a43aea) bez katalogové služby v `GetIt`; případ 9.2 volá [`RescueStep.showFor`](../mobile/pruvodce-katalogem-lecby.md#symbol-85e5f725b924f1a1). Hlavička ř. 1–9 popisuje záměr: věta, že sacharidy z léčby hypoglykémie nevstupují do doporučené dávky, musí být na obrazovce, bez katalogové služby se krok nenabízí a je nepovinný.

### Dohledatelné test cases

<a id="symbol-7552398c1596a609"></a>
#### 9.1 Varování, že léčba hypo nevstupuje do dávky, je vidět

**ID:** `SYMBOL-7552398c1596a609` · **Volání `testWidgets`:** ř. 38 · **Callback:** `38–51` · **Původní název:** `varování „nevstupuje do dávky" je vidět`

**Příprava:** [`main.host`](#symbol-36d75fdd48a43aea) vykreslí `RescueStep().build`; katalogová služba podle komentáře v `GetIt` registrovaná není.

**Požadovaný assert contract:** Je vidět jeden text obsahující `NIKDY nezapočítají do doporučené dávky` a jeden obsahující `Nepovinné`.

**Meze:** Kontrolují se jen podřetězce; celé znění věty ani nabídka položek ne. Že je věta klinické rozhodnutí, je tvrzení hlavičky. Vazba: případ ověřuje jen text kroku bez katalogu; katalog léčby ani sacharidy se nepočítají.

<a id="symbol-d1859788684d4e56"></a>
#### 9.2 Bez katalogové služby se krok nenabídne

**ID:** `SYMBOL-d1859788684d4e56` · **Volání `test`:** ř. 53 · **Callback:** `53–66` · **Původní název:** `bez katalogové služby se krok vůbec nenabídne`

**Příprava:** Konstantní `RescueStep()` a `WizardStepContext` pro Android s `hasRescueCatalog: true` a bez něj.

**Požadovaný assert contract:** `showFor` vrátí s katalogem `true`, bez něj `false`; `optional` je `true`.

**Meze:** Služba katalogu se nezkoumá; rozhoduje jen příznak kontextu. Vazba: případ čte jen podmínku zobrazení a volitelnost kroku; katalog léčby se nespouští.

### Vlastní pomocné definice a registrace

<a id="symbol-caaa4040ee35fa86"></a>
#### `main`

**ID:** `SYMBOL-caaa4040ee35fa86` · **Umístění:** `20–67` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu. Lokální `void main()` registruje `setUp` a 2 případy na nejvyšší úrovni a definuje lokální funkci [`main.host`](#symbol-36d75fdd48a43aea); volajícím je testovací framework.

<a id="symbol-491003a7316d8914"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-491003a7316d8914` · **Volání:** ř. 23 · **Umístění:** `23` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby.

<a id="symbol-36d75fdd48a43aea"></a>
#### `main.host`

**ID:** `SYMBOL-36d75fdd48a43aea` · **Umístění:** `25–36` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-caaa4040ee35fa86)

Lokální funkce `main`: `MaterialApp` s českým jazykem, v posuvném těle přes `Builder` vykreslí `RescueStep().build`. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 9.1).

## Modul 10: `wizard_v2_summary_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_v2_summary_test.dart`

Skupina případů 10.1–10.4 sestavuje přímo [`WizardSetupStatus`](../mobile/pruvodce-uvitani-jazyk-a-stav.md#symbol-0a29589e2fa1ed79) a čte [`WizardSetupStatus.cgmChosen`](../mobile/pruvodce-uvitani-jazyk-a-stav.md#symbol-d558a90b21fcc173) a [`WizardSetupStatus.hasWarnings`](../mobile/pruvodce-uvitani-jazyk-a-stav.md#symbol-5d3cd68cb1c67b51). Případy 10.5–10.11 vykreslí krok [`SummaryStep`](../mobile/pruvodce-shrnuti.md#symbol-10d53f229cbd6464) přes [`main.host`](#symbol-309d925ec13f95c8) s cubitem z [`main.cubit`](#symbol-f0ee3dbaba77d42f) (zdroj nastavený přes [`WizardCubit.setSensorType`](../mobile/pruvodce-sdileny-cubit.md#symbol-5b22de6b74103bc6)) a loaderem stavu z [`main.loaderOf`](#symbol-4e2571a51430e44c); kontrolují texty řádků a tlačítko `Dodělat`. Hlavička ř. 1–7 popisuje záměr: shrnutí má ukázat, co skutečně nefunguje, ne jen co je zvolené.

### Dohledatelné test cases

<a id="symbol-34933e6f8414164b"></a>
#### 10.1 „Zvoleno“ ještě není „funguje“

**ID:** `SYMBOL-34933e6f8414164b` · **Volání `test`:** ř. 91 · **Callback:** `91–100` · **Skupina:** [`main.@group:1`](#symbol-90eb42ed3166018d) · **Původní název:** `„zvoleno" ještě není „funguje"`

**Příprava:** Konstantní `WizardSetupStatus` se `sensorType` `dexcom`, `cgmConnected` `false` a upozorněními i baterií `true`.

**Požadovaný assert contract:** `cgmChosen` je `true` a `hasWarnings` `true`.

**Meze:** Obrazovka se nevykresluje. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-7fa4c8f7e8a8bb8e"></a>
#### 10.2 „Nevíme“ se za problém nepovažuje

**ID:** `SYMBOL-7fa4c8f7e8a8bb8e` · **Volání `test`:** ř. 102 · **Callback:** `102–110` · **Skupina:** [`main.@group:1`](#symbol-90eb42ed3166018d) · **Původní název:** `„nevíme" se za problém NEpovažuje (nestraší bez důvodu)`

**Příprava:** Konstantní `WizardSetupStatus` se `sensorType` `dexcom` a `null` u připojení, upozornění i baterie.

**Požadovaný assert contract:** `hasWarnings` je `false`.

**Meze:** `icrSet` a `dndBypassActive` se nezadávají (výchozí hodnoty konstruktoru, nečteno). Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-707d841f83397361"></a>
#### 10.3 Chybějící ICR je varování, neznámé ICR ne

**ID:** `SYMBOL-707d841f83397361` · **Volání `test`:** ř. 114 · **Callback:** `114–132` · **Skupina:** [`main.@group:1`](#symbol-90eb42ed3166018d) · **Původní název:** `chybějící ICR je varování; „nevíme" o ICR není`

**Příprava:** Stav s připojeným CGM a povolenými oprávněními jednou s `icrSet: false` a jednou s `icrSet: null`.

**Požadovaný assert contract:** S `false` je `hasWarnings` `true`, s `null` `false`.

**Meze:** Jen tyto kombinace; `dndBypassActive` se nezadává. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-5fe5d084ca214bdd"></a>
#### 10.4 Umlčující Nerušit je varování, neznámé Nerušit ne

**ID:** `SYMBOL-5fe5d084ca214bdd` · **Volání `test`:** ř. 136 · **Callback:** `136–154` · **Skupina:** [`main.@group:1`](#symbol-90eb42ed3166018d) · **Původní název:** `umlčující Nerušit je varování; „nevíme" o Nerušit není`

**Příprava:** Stav s připojeným CGM a povolenými oprávněními jednou s `dndBypassActive: false` a jednou s `dndBypassActive: null`.

**Požadovaný assert contract:** S `false` je `hasWarnings` `true`, s `null` `false`.

**Meze:** Skutečný stav režimu Nerušit se nezjišťuje. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-a28a5a6eaef6bb3c"></a>
#### 10.5 Zvolený, ale nepřipojený Dexcom je varování s tlačítkem Dodělat

**ID:** `SYMBOL-a28a5a6eaef6bb3c` · **Volání `testWidgets`:** ř. 157 · **Callback:** `158–178` · **Původní název:** `zvolený, ale nepřipojený Dexcom = varování + „Dodělat"`

**Příprava:** [`main.cubit`](#symbol-f0ee3dbaba77d42f) se zdrojem `dexcom` (`setSensorType`), [`main.host`](#symbol-309d925ec13f95c8) s loaderem z [`main.loaderOf`](#symbol-4e2571a51430e44c) (`cgmConnected: false`, upozornění a baterie `true`).

**Požadovaný assert contract:** Text `Dexcom — jen zvoleno, připojení zatím nefunguje` je vidět jednou, `Dexcom — připojeno, data chodí` chybí a `Dodělat` je vidět aspoň jednou.

**Meze:** Zda `Dodělat` patří k řádku Dexcomu, případ neurčuje; jen jeho přítomnost. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-0c208f4e79848a9f"></a>
#### 10.6 Připojený Dexcom je kladný řádek bez Dodělat

**ID:** `SYMBOL-0c208f4e79848a9f` · **Volání `testWidgets`:** ř. 180 · **Callback:** `181–197` · **Původní název:** `připojený Dexcom = zelený řádek bez tlačítka „Dodělat"`

**Příprava:** [`main.cubit`](#symbol-f0ee3dbaba77d42f) se zdrojem `dexcom` (`setSensorType`), [`main.host`](#symbol-309d925ec13f95c8) s loaderem z [`main.loaderOf`](#symbol-4e2571a51430e44c) (`cgmConnected: true`, upozornění a baterie `true`).

**Požadovaný assert contract:** Text `Dexcom — připojeno, data chodí` je vidět jednou a `Dodělat` chybí.

**Meze:** „Zelený“ je jen v názvu; barva ani ikona se nekontrolují. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-b3238a4ac18f5ae3"></a>
#### 10.7 Odmítnutá oprávnění se ve shrnutí objeví jako varování

**ID:** `SYMBOL-b3238a4ac18f5ae3` · **Volání `testWidgets`:** ř. 199 · **Callback:** `200–225` · **Původní název:** `odmítnutá oprávnění se ve shrnutí OBJEVÍ jako varování`

**Příprava:** [`main.cubit`](#symbol-f0ee3dbaba77d42f) se zdrojem `dexcom` (`setSensorType`), [`main.host`](#symbol-309d925ec13f95c8) s loaderem z [`main.loaderOf`](#symbol-4e2571a51430e44c) (`cgmConnected: true`, upozornění a baterie `false`).

**Požadovaný assert contract:** Texty `Upozornění nejsou povolená — žádné vám nepřijde` a `Běh na pozadí není povolený — v noci vás systém uspí` jsou vidět každý jednou a `Shrnutí` aspoň jednou.

**Meze:** Lišta shellu s tlačítkem `Hotovo` se v tomto stromu nevykresluje; že nic neblokuje, je jen v komentáři. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-f67cb285ac886ddc"></a>
#### 10.8 Chybějící ICR je ve shrnutí vidět s tlačítkem Dodělat

**ID:** `SYMBOL-f67cb285ac886ddc` · **Volání `testWidgets`:** ř. 229 · **Callback:** `230–254` · **Původní název:** `chybějící ICR je ve shrnutí vidět i s cestou k nápravě`

**Příprava:** [`main.cubit`](#symbol-f0ee3dbaba77d42f) se zdrojem `dexcom` (`setSensorType`), [`main.host`](#symbol-309d925ec13f95c8) s loaderem z [`main.loaderOf`](#symbol-4e2571a51430e44c) (připojeno, upozornění a baterie `true`, `icr: false`).

**Požadovaný assert contract:** Text `ICR chybí — dávku na jídlo aplikace nespočítá` je vidět jednou a `Dodělat` aspoň jednou.

**Meze:** Kam `Dodělat` vede, se nekontroluje. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-d39bfc551a9b6220"></a>
#### 10.9 Vyplněné ICR je kladný řádek bez Dodělat

**ID:** `SYMBOL-d39bfc551a9b6220` · **Volání `testWidgets`:** ř. 256 · **Callback:** `256–272` · **Původní název:** `vyplněné ICR = zelený řádek bez „Dodělat"`

**Příprava:** [`main.cubit`](#symbol-f0ee3dbaba77d42f) se zdrojem `dexcom` (`setSensorType`), [`main.host`](#symbol-309d925ec13f95c8) s loaderem z [`main.loaderOf`](#symbol-4e2571a51430e44c) (připojeno, upozornění a baterie `true`, výchozí `icr` a `dnd` `true`).

**Požadovaný assert contract:** Text `Kalkulačka dávky: ICR je vyplněné` je vidět jednou a `Dodělat` chybí.

**Meze:** Barva ani ikona se nekontrolují. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-3f7145be3272ce91"></a>
#### 10.10 Umlčující Nerušit je ve shrnutí vidět s tlačítkem Dodělat

**ID:** `SYMBOL-3f7145be3272ce91` · **Volání `testWidgets`:** ř. 276 · **Callback:** `277–301` · **Původní název:** `umlčující „Nerušit" je ve shrnutí vidět i s cestou k nápravě`

**Příprava:** [`main.cubit`](#symbol-f0ee3dbaba77d42f) se zdrojem `dexcom` (`setSensorType`), [`main.host`](#symbol-309d925ec13f95c8) s loaderem z [`main.loaderOf`](#symbol-4e2571a51430e44c) (připojeno, upozornění a baterie `true`, `dnd: false`).

**Požadovaný assert contract:** Text `Režim „Nerušit“ noční alarm na nízkou glykémii umlčí` je vidět jednou a `Dodělat` aspoň jednou.

**Meze:** Kam `Dodělat` vede, se nekontroluje. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

<a id="symbol-74e870abfc6b05be"></a>
#### 10.11 Funkční Nerušit je kladný řádek bez Dodělat

**ID:** `SYMBOL-74e870abfc6b05be` · **Volání `testWidgets`:** ř. 303 · **Callback:** `303–322` · **Původní název:** `funkční „Nerušit" = zelený řádek bez „Dodělat"`

**Příprava:** [`main.cubit`](#symbol-f0ee3dbaba77d42f) se zdrojem `dexcom` (`setSensorType`), [`main.host`](#symbol-309d925ec13f95c8) s loaderem z [`main.loaderOf`](#symbol-4e2571a51430e44c) (připojeno, upozornění a baterie `true`, výchozí `dnd` `true`).

**Požadovaný assert contract:** Text `Režim „Nerušit“: noční alarm na nízkou glykémii vás probudí` je vidět jednou a `Dodělat` chybí.

**Meze:** Barva se nekontroluje; skutečný stav režimu Nerušit se nezjišťuje. Vazba: [CALC-WIZARD-PS-STATUS](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-status).

### Vlastní pomocné definice a registrace

<a id="symbol-3eb2bcbbd99cbd38"></a>
#### `MockAppSettingsNotifier`

**ID:** `SYMBOL-3eb2bcbbd99cbd38` · **Umístění:** `26` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsNotifier` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-49cb40e27be64a2e), [`main.@setUp:1`](#symbol-33985e21e7a22eae).

<a id="symbol-aba5a0b19466caa6"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-aba5a0b19466caa6` · **Umístění:** `28` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-49cb40e27be64a2e), [`main.@setUp:1`](#symbol-33985e21e7a22eae).

<a id="symbol-49cb40e27be64a2e"></a>
#### `main`

**ID:** `SYMBOL-49cb40e27be64a2e` · **Umístění:** `30–323` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a deklaruje pozdě nastavované mocky nastavení, jazyka a profilu. Lokální `void main()` registruje `setUp`, 1 skupinu a 7 případů na nejvyšší úrovni a definuje lokální funkce [`main.cubit`](#symbol-f0ee3dbaba77d42f), [`main.host`](#symbol-309d925ec13f95c8), [`main.loaderOf`](#symbol-4e2571a51430e44c); volajícím je testovací framework.

<a id="symbol-33985e21e7a22eae"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-33985e21e7a22eae` · **Volání:** ř. 37 · **Umístění:** `37–46` · **Role:** registrační kořen

Před každým případem: prázdné mockované předvolby, mock nastavení z `createMockUserSettingsService()` (sdílený helper testů mimo dávku), mock jazyka se `setLocale` a mock profilu (`getProfile` vrátí `null`, `updateProfile` prázdnou mapu).

<a id="symbol-f0ee3dbaba77d42f"></a>
#### `main.cubit`

**ID:** `SYMBOL-f0ee3dbaba77d42f` · **Umístění:** `48–53` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-49cb40e27be64a2e)

Lokální funkce `main`: sestaví [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf) s mocky ze `setUp` a novou instancí `LibreLinkUpService`. Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 10.5, 10.6, 10.7, 10.8, 10.9, 10.10, 10.11).

<a id="symbol-309d925ec13f95c8"></a>
#### `main.host`

**ID:** `SYMBOL-309d925ec13f95c8` · **Umístění:** `55–70` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-49cb40e27be64a2e)

Lokální funkce `main`: `MaterialApp` s českým jazykem, `BlocProvider` se zadaným cubitem a v posuvném těle přes `Builder` `SummaryStep(statusLoader: …).build`. Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 10.5, 10.6, 10.7, 10.8, 10.9, 10.10, 10.11).

<a id="symbol-4e2571a51430e44c"></a>
#### `main.loaderOf`

**ID:** `SYMBOL-4e2571a51430e44c` · **Umístění:** `72–88` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-49cb40e27be64a2e)

Lokální funkce `main`: vrátí loader stavu, který pro zadaný typ senzoru sestaví `WizardSetupStatus` s připojením, upozorněními a baterií podle argumentů a s `icr` a `dnd` (výchozí `true`; komentář ř. 77–78: aby případy, které Nerušit neřeší, měřily jen své). Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 10.5, 10.6, 10.7, 10.8, 10.9, 10.10, 10.11).

<a id="symbol-90eb42ed3166018d"></a>
#### `main.@group:1`

**ID:** `SYMBOL-90eb42ed3166018d` · **Volání:** ř. 90 · **Umístění:** `90–155` · **Role:** registrační kořen

Skupina `WizardSetupStatus` registruje 4 případy (č. 10.1, 10.2, 10.3, 10.4).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-40588d4e811d657e"></a>`SYMBOL-40588d4e811d657e` · 56 | `main.host.@builder:1`, stavitel `builder` | [helper `main.host`](#symbol-22a87752af79f17c) | Vrátí `DndStep(platform: platform).build(context)`. |
| <a id="symbol-7bd36b331da19f94"></a>`SYMBOL-7bd36b331da19f94` · 73 | `main.returnFromSettings.@handlePlatformMessage:1`, odpověď `handlePlatformMessage` | [helper `main.returnFromSettings`](#symbol-3ff940c495a7b624) | Prázdná obsluha odpovědi kanálu; nic nedělá. |
| <a id="symbol-db30ca3dcd70d303"></a>`SYMBOL-db30ca3dcd70d303` · 72 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Zachytí volání `setLocale` s libovolným argumentem. |
| <a id="symbol-b4b5c7a9f22e6bcd"></a>`SYMBOL-b4b5c7a9f22e6bcd` · 72 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Vrátí dokončený prázdný `Future`. |
| <a id="symbol-14a66ed9c326adef"></a>`SYMBOL-14a66ed9c326adef` · 74 | `main.@setUp:1.@when:2`, předpis `when` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Zachytí volání `getProfile`. |
| <a id="symbol-d6cf6134e22e751b"></a>`SYMBOL-d6cf6134e22e751b` · 74 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Vrátí `null`. |
| <a id="symbol-da8feff1f430b8f9"></a>`SYMBOL-da8feff1f430b8f9` · 75 | `main.@setUp:1.@when:3`, předpis `when` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Zachytí volání `updateProfile` s libovolnou mapou. |
| <a id="symbol-f7cb4c94e6efde9f"></a>`SYMBOL-f7cb4c94e6efde9f` · 76 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Vrátí prázdnou mapu. |
| <a id="symbol-900d48dd1d965056"></a>`SYMBOL-900d48dd1d965056` · 78 | `main.@setUp:1.@when:4`, předpis `when` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Zachytí volání `pull` s libovolným `onlyMissing`. |
| <a id="symbol-4782f3ffb10158be"></a>`SYMBOL-4782f3ffb10158be` · 79 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-561730e36d48dd64) | Vrátí 0. |
| <a id="symbol-032202899f6d9495"></a>`SYMBOL-032202899f6d9495` · 90 | `main.@tearDown:1.@callback:1`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-83e6a97af296307e) | Odregistruje `UserSettingsService` z `GetIt`. |
| <a id="symbol-c16c3cd5b59d2e14"></a>`SYMBOL-c16c3cd5b59d2e14` · 91 | `main.@tearDown:1.@callback:2`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-83e6a97af296307e) | Odregistruje `AppSettingsNotifier` z `GetIt`. |
| <a id="symbol-6178bbf470d7f532"></a>`SYMBOL-6178bbf470d7f532` · 92 | `main.@tearDown:1.@callback:3`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-83e6a97af296307e) | Odregistruje `ProfileRepository` z `GetIt`. |
| <a id="symbol-4a898d0dba99719c"></a>`SYMBOL-4a898d0dba99719c` · 93 | `main.@tearDown:1.@callback:4`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-83e6a97af296307e) | Odregistruje `AppSettingsSyncService` z `GetIt`. |
| <a id="symbol-26df3bb4062362d0"></a>`SYMBOL-26df3bb4062362d0` · 94 | `main.@tearDown:1.@callback:5`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-83e6a97af296307e) | Odregistruje `LibreLinkUpService` z `GetIt`. |
| <a id="symbol-1d1e250395a8e6be"></a>`SYMBOL-1d1e250395a8e6be` · 106 | `main.app.@builder:1`, stavitel trasy `builder` | [helper `main.app`](#symbol-e24f833eaa3a3b40) | Vrátí `WizardV2Page`. |
| <a id="symbol-b47d12de85bee1af"></a>`SYMBOL-b47d12de85bee1af` · 110 | `main.app.@builder:2`, stavitel trasy `builder` | [helper `main.app`](#symbol-e24f833eaa3a3b40) | Vrátí `Scaffold` s textem `PŘEHLED`. |
| <a id="symbol-0bc07737340e2dea"></a>`SYMBOL-0bc07737340e2dea` · 151 | `main.@testWidgets:1.@verify:1`, ověření `verify` | [případ 2.1 `main.@testWidgets:1`](#symbol-a4e27ca25cb04afe) | Ověřované volání `setWizardCompleted(true)` na mocku nastavení. |
| <a id="symbol-43d038d899811c44"></a>`SYMBOL-43d038d899811c44` · 165 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Zachytí volání `setLocale` s libovolným argumentem. |
| <a id="symbol-1b0fbfdb2d490dc3"></a>`SYMBOL-1b0fbfdb2d490dc3` · 165 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Vrátí dokončený prázdný `Future`. |
| <a id="symbol-47ad5b56c07046de"></a>`SYMBOL-47ad5b56c07046de` · 167 | `main.@setUp:1.@when:2`, předpis `when` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Zachytí volání `getProfile`. |
| <a id="symbol-d0e1365712413356"></a>`SYMBOL-d0e1365712413356` · 167 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Vrátí `null`. |
| <a id="symbol-6dcb9732db8a7c1c"></a>`SYMBOL-6dcb9732db8a7c1c` · 168 | `main.@setUp:1.@when:3`, předpis `when` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Zachytí volání `updateProfile` s libovolnou mapou. |
| <a id="symbol-3a5fe4c69e48183d"></a>`SYMBOL-3a5fe4c69e48183d` · 169 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Vrátí prázdnou mapu. |
| <a id="symbol-27aad43ca468583c"></a>`SYMBOL-27aad43ca468583c` · 171 | `main.@setUp:1.@when:4`, předpis `when` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Zachytí volání `pull` s libovolným `onlyMissing`. |
| <a id="symbol-4f57317d30ca9eab"></a>`SYMBOL-4f57317d30ca9eab` · 172 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-5ab3c40c2ef97802) | Vrátí 0. |
| <a id="symbol-88de128d42bb617c"></a>`SYMBOL-88de128d42bb617c` · 185 | `main.@tearDown:1.@callback:1`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-85447546b039f4c5) | Odregistruje `UserSettingsService` z `GetIt`. |
| <a id="symbol-0834f9d0422ba6fa"></a>`SYMBOL-0834f9d0422ba6fa` · 186 | `main.@tearDown:1.@callback:2`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-85447546b039f4c5) | Odregistruje `AppSettingsNotifier` z `GetIt`. |
| <a id="symbol-1a6c4e63967e9095"></a>`SYMBOL-1a6c4e63967e9095` · 187 | `main.@tearDown:1.@callback:3`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-85447546b039f4c5) | Odregistruje `ProfileRepository` z `GetIt`. |
| <a id="symbol-07722968245f99f1"></a>`SYMBOL-07722968245f99f1` · 188 | `main.@tearDown:1.@callback:4`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-85447546b039f4c5) | Odregistruje `AppSettingsSyncService` z `GetIt`. |
| <a id="symbol-bbe74b5d1006fe60"></a>`SYMBOL-bbe74b5d1006fe60` · 189 | `main.@tearDown:1.@callback:5`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-85447546b039f4c5) | Odregistruje `LibreLinkUpService` z `GetIt`. |
| <a id="symbol-ed3084d5a4cdccbd"></a>`SYMBOL-ed3084d5a4cdccbd` · 200 | `main.app.@builder:1`, stavitel trasy `builder` | [helper `main.app`](#symbol-6a36c1a7080d772f) | Vrátí `WizardV2Page`. |
| <a id="symbol-f40c5fb91512a214"></a>`SYMBOL-f40c5fb91512a214` · 204 | `main.app.@builder:2`, stavitel trasy `builder` | [helper `main.app`](#symbol-6a36c1a7080d772f) | Vrátí `Scaffold` s textem `PŘEHLED`. |
| <a id="symbol-5045efd50fc648de"></a>`SYMBOL-5045efd50fc648de` · 285 | `main.@testWidgets:2.@verifyNever:1`, ověření `verifyNever` | [případ 3.8 `main.@testWidgets:2`](#symbol-fb4df2b64f570c3e) | Ověřované volání `setWizardCompleted(true)`, které nesmí nastat. |
| <a id="symbol-1237cd37b755527b"></a>`SYMBOL-1237cd37b755527b` · 373 | `main.@testWidgets:6.@verify:1`, ověření `verify` | [případ 3.12 `main.@testWidgets:6`](#symbol-8a3aa33890d51ecd) | Ověřované volání `setWizardCompleted(true)` na mocku nastavení. |
| <a id="symbol-20cbf2ec22815b52"></a>`SYMBOL-20cbf2ec22815b52` · 30 | `main.@testWidgets:1.@probe:1`, sonda `probe` | [případ 4.1 `main.@testWidgets:1`](#symbol-c5dcd6a5f471d355) | Vrátí `null` (hodnota zatím nedorazila). |
| <a id="symbol-208394ba7721ccb8"></a>`SYMBOL-208394ba7721ccb8` · 43–46 | `main.@testWidgets:2.@probe:1`, sonda `probe` | [případ 4.2 `main.@testWidgets:2`](#symbol-1114b22592f62e6c) | Vrátí `WizardCgmSample` s 6,4 mmol/l a časem 7. 8. 2026 9:05. |
| <a id="symbol-a97414ae6e474c22"></a>`SYMBOL-a97414ae6e474c22` · 62–65 | `main.@testWidgets:3.@probe:1`, sonda `probe` | [případ 4.3 `main.@testWidgets:3`](#symbol-81b8bc96a26796a0) | Vrátí `WizardCgmSample` s 6,4 mmol/l a časem 7. 8. 2026 9:05. |
| <a id="symbol-73c62773426abb59"></a>`SYMBOL-73c62773426abb59` · 65 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Zachytí volání `setLocale` s libovolným argumentem. |
| <a id="symbol-d76ddd82aea95c3e"></a>`SYMBOL-d76ddd82aea95c3e` · 65 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Vrátí dokončený prázdný `Future`. |
| <a id="symbol-94a73907341cb26c"></a>`SYMBOL-94a73907341cb26c` · 67 | `main.@setUp:1.@when:2`, předpis `when` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Zachytí volání `getProfile`. |
| <a id="symbol-b1398a340c81b091"></a>`SYMBOL-b1398a340c81b091` · 67 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Vrátí `null`. |
| <a id="symbol-44cb2e2dace2dabd"></a>`SYMBOL-44cb2e2dace2dabd` · 68 | `main.@setUp:1.@when:3`, předpis `when` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Zachytí volání `updateProfile` s libovolnou mapou. |
| <a id="symbol-7e24a1f251835fb6"></a>`SYMBOL-7e24a1f251835fb6` · 69 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Vrátí prázdnou mapu. |
| <a id="symbol-fc15d6f52e3633c9"></a>`SYMBOL-fc15d6f52e3633c9` · 71 | `main.@setUp:1.@when:4`, předpis `when` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Zachytí volání `pull` s libovolným `onlyMissing`. |
| <a id="symbol-71bb3bce4aaebda0"></a>`SYMBOL-71bb3bce4aaebda0` · 72 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-0d5d7e3cdc6edc4d) | Vrátí 0. |
| <a id="symbol-8e366fba7aaceb6d"></a>`SYMBOL-8e366fba7aaceb6d` · 83 | `main.@tearDown:1.@callback:1`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-a71e9f88738236f1) | Odregistruje `UserSettingsService` z `GetIt`. |
| <a id="symbol-32d94de1e54e6432"></a>`SYMBOL-32d94de1e54e6432` · 84 | `main.@tearDown:1.@callback:2`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-a71e9f88738236f1) | Odregistruje `AppSettingsNotifier` z `GetIt`. |
| <a id="symbol-a2daa4509be02aed"></a>`SYMBOL-a2daa4509be02aed` · 85 | `main.@tearDown:1.@callback:3`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-a71e9f88738236f1) | Odregistruje `ProfileRepository` z `GetIt`. |
| <a id="symbol-dbb4ebdf12e432d8"></a>`SYMBOL-dbb4ebdf12e432d8` · 86 | `main.@tearDown:1.@callback:4`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-a71e9f88738236f1) | Odregistruje `AppSettingsSyncService` z `GetIt`. |
| <a id="symbol-d7ef0659e6c09329"></a>`SYMBOL-d7ef0659e6c09329` · 87 | `main.@tearDown:1.@callback:5`, odregistrace v seznamu | [registrace `main.@tearDown:1`](#symbol-a71e9f88738236f1) | Odregistruje `LibreLinkUpService` z `GetIt`. |
| <a id="symbol-71e808bd0aff9d8e"></a>`SYMBOL-71e808bd0aff9d8e` · 47 | `main.host.@builder:1`, stavitel `builder` | [helper `main.host`](#symbol-8b53f9e40f6a5de6) | Vrátí `BatteryStep().build(context)`. |
| <a id="symbol-d120d248ede221dc"></a>`SYMBOL-d120d248ede221dc` · 117 | `main.@test:1.@verify:1`, ověření `verify` | [případ 6.3 `main.@test:1`](#symbol-17a2aeabd33461a8) | Ověřované volání `setWizardProgressStepId` s libovolným argumentem. |
| <a id="symbol-7777eafbd9018423"></a>`SYMBOL-7777eafbd9018423` · 49 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-9d0efcbb15c9faee) | Zachytí volání `updateProfile` s libovolnou mapou. |
| <a id="symbol-91197c476a5eed07"></a>`SYMBOL-91197c476a5eed07` · 50 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-9d0efcbb15c9faee) | Vrátí prázdnou mapu. |
| <a id="symbol-84feec5ce859b15d"></a>`SYMBOL-84feec5ce859b15d` · 66 | `main.host.@builder:1`, stavitel `builder` | [helper `main.host`](#symbol-61b1c37798e87713) | Vrátí `ProfileStep().build(context)`. |
| <a id="symbol-e973a95b6f9b2b4c"></a>`SYMBOL-e973a95b6f9b2b4c` · 82 | `main.sentPayloads.@verify:1`, ověření `verify` | [helper `main.sentPayloads`](#symbol-f28e9ee38e02749d) | Ověřované volání `updateProfile` se zachyceným argumentem `captureAny()`. |
| <a id="symbol-ab3e7b4cd9370876"></a>`SYMBOL-ab3e7b4cd9370876` · 88 | `main.@testWidgets:1.@when:1`, předpis `when` | [případ 7.1 `main.@testWidgets:1`](#symbol-1fab1d16452bc32c) | Zachytí volání `getProfile`. |
| <a id="symbol-e020d6da9500f4cb"></a>`SYMBOL-e020d6da9500f4cb` · 89 | `main.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.1 `main.@testWidgets:1`](#symbol-1fab1d16452bc32c) | Vrátí mapu s `icr` 11,0 a `isf_manual` 2,0. |
| <a id="symbol-97011c7d647ada11"></a>`SYMBOL-97011c7d647ada11` · 107 | `main.@testWidgets:2.@when:1`, předpis `when` | [případ 7.2 `main.@testWidgets:2`](#symbol-0ab90c7ff1ea37c7) | Zachytí volání `getProfile`. |
| <a id="symbol-d5d660916c84bfc2"></a>`SYMBOL-d5d660916c84bfc2` · 107 | `main.@testWidgets:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.2 `main.@testWidgets:2`](#symbol-0ab90c7ff1ea37c7) | Vrátí `null`. |
| <a id="symbol-8798d633002c714f"></a>`SYMBOL-8798d633002c714f` · 127 | `main.@testWidgets:3.@when:1`, předpis `when` | [případ 7.3 `main.@testWidgets:3`](#symbol-f1ced15f284bc43e) | Zachytí volání `getProfile`; případ na něj nastaví `thenThrow` s výjimkou `offline`. |
| <a id="symbol-a53fa641676426ef"></a>`SYMBOL-a53fa641676426ef` · 151 | `main.@testWidgets:4.@when:1`, předpis `when` | [případ 7.4 `main.@testWidgets:4`](#symbol-ffacb7c84df78af7) | Zachytí volání `getProfile`. |
| <a id="symbol-db9f9c08eced6690"></a>`SYMBOL-db9f9c08eced6690` · 151 | `main.@testWidgets:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.4 `main.@testWidgets:4`](#symbol-ffacb7c84df78af7) | Vrátí `null`. |
| <a id="symbol-a941189869d845a1"></a>`SYMBOL-a941189869d845a1` · 182 | `main.@testWidgets:5.@when:1`, předpis `when` | [případ 7.5 `main.@testWidgets:5`](#symbol-1abeecd6ee2d3c1f) | Zachytí volání `getProfile`. |
| <a id="symbol-59e112d9db49fd74"></a>`SYMBOL-59e112d9db49fd74` · 182 | `main.@testWidgets:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.5 `main.@testWidgets:5`](#symbol-1abeecd6ee2d3c1f) | Vrátí `null`. |
| <a id="symbol-f78343ad15cafc99"></a>`SYMBOL-f78343ad15cafc99` · 211 | `main.@testWidgets:6.@when:1`, předpis `when` | [případ 7.6 `main.@testWidgets:6`](#symbol-da638062b66988c5) | Zachytí volání `getProfile`. |
| <a id="symbol-78e90aaeca8dc732"></a>`SYMBOL-78e90aaeca8dc732` · 211 | `main.@testWidgets:6.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.6 `main.@testWidgets:6`](#symbol-da638062b66988c5) | Vrátí `null`. |
| <a id="symbol-e9ddca5680b0dd08"></a>`SYMBOL-e9ddca5680b0dd08` · 157 | `main.@group:2.@test:1.@when:1`, předpis `when` | [případ 8.7 `main.@group:2.@test:1`](#symbol-f66b58e4f4476871) | Zachytí volání `getWizardProgressStepId`. |
| <a id="symbol-ff9d5b0c0f18f1c8"></a>`SYMBOL-ff9d5b0c0f18f1c8` · 158 | `main.@group:2.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.7 `main.@group:2.@test:1`](#symbol-f66b58e4f4476871) | Vrátí `target_range`. |
| <a id="symbol-4c9bf4a0c9cc40bf"></a>`SYMBOL-4c9bf4a0c9cc40bf` · 165 | `main.@group:2.@test:1.@verifyNever:1`, ověření `verifyNever` | [případ 8.7 `main.@group:2.@test:1`](#symbol-f66b58e4f4476871) | Ověřované volání `setWizardProgressStepId` s libovolným argumentem, které nesmí nastat. |
| <a id="symbol-da88210701193962"></a>`SYMBOL-da88210701193962` · 170 | `main.@group:2.@test:2.@when:1`, předpis `when` | [případ 8.8 `main.@group:2.@test:2`](#symbol-6b5f902a400b6972) | Zachytí volání `getWizardProgressStepId`. |
| <a id="symbol-04f2b4d61baa9538"></a>`SYMBOL-04f2b4d61baa9538` · 171 | `main.@group:2.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.8 `main.@group:2.@test:2`](#symbol-6b5f902a400b6972) | Vrátí `2`. |
| <a id="symbol-ac25bf20832f3faf"></a>`SYMBOL-ac25bf20832f3faf` · 180 | `main.@group:2.@test:2.@verify:1`, ověření `verify` | [případ 8.8 `main.@group:2.@test:2`](#symbol-6b5f902a400b6972) | Ověřované volání `setWizardProgressStepId('target_range')`. |
| <a id="symbol-280cdbdbf2cff322"></a>`SYMBOL-280cdbdbf2cff322` · 185 | `main.@group:2.@test:3.@when:1`, předpis `when` | [případ 8.9 `main.@group:2.@test:3`](#symbol-ae779dd02cefbb79) | Zachytí volání `getWizardProgressStepId`. |
| <a id="symbol-cd89b01f16a88a00"></a>`SYMBOL-cd89b01f16a88a00` · 186 | `main.@group:2.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.9 `main.@group:2.@test:3`](#symbol-ae779dd02cefbb79) | Vrátí `krok_co_uz_neni`. |
| <a id="symbol-e375300ec57d7c3e"></a>`SYMBOL-e375300ec57d7c3e` · 193 | `main.@group:2.@test:3.@verifyNever:1`, ověření `verifyNever` | [případ 8.9 `main.@group:2.@test:3`](#symbol-ae779dd02cefbb79) | Ověřované volání `setWizardProgressStepId` s libovolným argumentem, které nesmí nastat. |
| <a id="symbol-3d14d7eb7e75b3c4"></a>`SYMBOL-3d14d7eb7e75b3c4` · 208 | `main.@group:2.@test:4.@verify:1`, ověření `verify` | [případ 8.10 `main.@group:2.@test:4`](#symbol-a3a6a4a5d165e86d) | Ověřované volání `setWizardProgressStepId` se zachycením argumentu `captureAny()`. |
| <a id="symbol-0b29ba9bba05473e"></a>`SYMBOL-0b29ba9bba05473e` · 238 | `main.@group:3.@test:1.@verify:1`, ověření `verify` | [případ 8.11 `main.@group:3.@test:1`](#symbol-ed2082870a12053f) | Ověřované volání `setWizardProgressStepId` se zachycením; případ vezme poslední zachycené id. |
| <a id="symbol-2c63a26101175e8d"></a>`SYMBOL-2c63a26101175e8d` · 252 | `main.@group:3.@test:1.@when:1`, předpis `when` | [případ 8.11 `main.@group:3.@test:1`](#symbol-ed2082870a12053f) | Zachytí volání `getWizardProgressStepId`. |
| <a id="symbol-cbfc12a5f8c15a0d"></a>`SYMBOL-cbfc12a5f8c15a0d` · 253 | `main.@group:3.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.11 `main.@group:3.@test:1`](#symbol-ed2082870a12053f) | Vrátí dříve zachycené id `saved`. |
| <a id="symbol-ce0f18d90e938410"></a>`SYMBOL-ce0f18d90e938410` · 291 | `main.@group:3.@test:3.@when:1`, předpis `when` | [případ 8.13 `main.@group:3.@test:3`](#symbol-edf755651ea3ef49) | Zachytí volání `getWizardProgressStepId`. |
| <a id="symbol-c391ef9275a1e713"></a>`SYMBOL-c391ef9275a1e713` · 292 | `main.@group:3.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.13 `main.@group:3.@test:3`](#symbol-edf755651ea3ef49) | Vrátí `target_range`. |
| <a id="symbol-bfe6428deb47a70d"></a>`SYMBOL-bfe6428deb47a70d` · 32 | `main.host.@builder:1`, stavitel `builder` | [helper `main.host`](#symbol-36d75fdd48a43aea) | Vrátí `RescueStep().build(context)`. |
| <a id="symbol-abd17809a2720e23"></a>`SYMBOL-abd17809a2720e23` · 42 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-33985e21e7a22eae) | Zachytí volání `setLocale` s libovolným argumentem. |
| <a id="symbol-d699fbaa9ad0aa1a"></a>`SYMBOL-d699fbaa9ad0aa1a` · 42 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-33985e21e7a22eae) | Vrátí dokončený prázdný `Future`. |
| <a id="symbol-86fb3437a1539c62"></a>`SYMBOL-86fb3437a1539c62` · 43 | `main.@setUp:1.@when:2`, předpis `when` | [registrace `main.@setUp:1`](#symbol-33985e21e7a22eae) | Zachytí volání `getProfile`. |
| <a id="symbol-0f404e983ad0a3df"></a>`SYMBOL-0f404e983ad0a3df` · 43 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-33985e21e7a22eae) | Vrátí `null`. |
| <a id="symbol-bcbe21a6704b8b93"></a>`SYMBOL-bcbe21a6704b8b93` · 44 | `main.@setUp:1.@when:3`, předpis `when` | [registrace `main.@setUp:1`](#symbol-33985e21e7a22eae) | Zachytí volání `updateProfile` s libovolnou mapou. |
| <a id="symbol-dd16358a23df69e1"></a>`SYMBOL-dd16358a23df69e1` · 45 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-33985e21e7a22eae) | Vrátí prázdnou mapu. |
| <a id="symbol-bbe31b89a317b8da"></a>`SYMBOL-bbe31b89a317b8da` · 64–65 | `main.host.@builder:1`, stavitel `builder` | [helper `main.host`](#symbol-309d925ec13f95c8) | Vrátí `SummaryStep(statusLoader: loader).build(context)`. |
| <a id="symbol-c42524454a6b55f9"></a>`SYMBOL-c42524454a6b55f9` · 81–88 | `main.loaderOf.@callback:1`, vrácený loader | [helper `main.loaderOf`](#symbol-4e2571a51430e44c) | Pro `sensorType` vrátí `WizardSetupStatus` s hodnotami z argumentů `loaderOf`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „jediné“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Widgetové případy běží nad atrapami a mocky služeb (nativní strana Nerušit, nastavení, profil, jazyk, synchronizace nastavení); skutečné oprávnění, systémové nastavení, síť, server ani dohled se nezkoušejí. Hlavičky a komentáře o nálezech, analýzách a stavu před opravou („do 2026-08“, „dřív“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 4 a 7 se liší od zmrazeného pinu; posunuté rozsahy má jen modul 7 (zmrazený rozsah je u dotčených identit uveden jako historie). Přiřazení všech 250 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani produkční soubory průvodce (`lib/presentation/pages/wizard/…`), `alarm_dnd_service.dart`, `monitor_heartbeat_reporter.dart`, lokalizace `lib/l10n/app_cs.arb`, nativní `AlarmDndChannel.kt` ani sdílený testový helper `test/helpers/mock_user_settings_service.dart`. Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
