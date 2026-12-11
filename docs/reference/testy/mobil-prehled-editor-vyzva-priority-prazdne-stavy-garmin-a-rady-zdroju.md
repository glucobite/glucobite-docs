# Testy mobilu: editor přehledu, výzva priority senzoru, přehled V4, prázdné stavy, SnackBar, Garmin, Health Connect a rady ke zdrojům

**Vlastník oblasti:** vývoj / testy mobilní prezentační vrstvy: editor a rozložení hlavní obrazovky, výzva a načtení priority CGM, prostřik a popisky grafu, ranní predikce z Oury, prázdné stavy prvního dne, akce SnackBaru, karta a párování Garmin, obrazovka Health Connect a rady ke zdrojům dat.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `garmin_pair_page_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `5bc4eda02`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/dashboard/t2a_upravit_prehled_2026_09_30_test.dart` | `83ae182c5cbe74aa224e70a50b10d3542f1364a85d82332a055899ed23c78220` | 256 |
| `mobile/test/presentation/dashboard/vyzva_prioritni_senzor_2026_09_25_test.dart` | `c102a6b5b2b6dbbc45d8d9dbc1ce1b6f9edd43406a81f4f82118f117990ddfa6` | 186 |
| `mobile/test/presentation/dashboard_v4_2026_09_2x_test.dart` | `275d21f78a2c08a13fff1ffe1822271d47c7bf71944c72e36ed5dd2d26cbc45c` | 645 |
| `mobile/test/presentation/day1_empty_states_test.dart` | `b50ad4c7f2b69b6a871477fa458085192fddcbc6c6f4304753afb6dca610722f` | 315 |
| `mobile/test/presentation/food/snackbar_akce_neprezije_obrazovku_test.dart` | `b0df879c115efd8ffab1bc7e4c9aa8f77900df51911fd1b5b80afac42c738474` | 140 |
| `mobile/test/presentation/garmin/garmin_live_issue_test.dart` | `36e535e6c3bc9f03b292c86796789a0e01fb312055442c8fe30b0a846e7d30e2` | 81 |
| `mobile/test/presentation/garmin/garmin_pair_page_test.dart` | `b0dd42a11b0fdacb37625ed1eaca27d7b56c40451f1d74110b6cdd89a741acac` | 462 |
| `mobile/test/presentation/garmin/garmin_setup_page_test.dart` | `fa9712655b0866422a3c863bd90fb0c249daa3938ae2ee29b9c0472604802bf7` | 177 |
| `mobile/test/presentation/garmin/health_connect_permission_states_test.dart` | `2bc2251a308e9d79c384d8cf66d9b48c8937cae1094e8e61ffd10aab3663891c` | 227 |
| `mobile/test/presentation/health/data_source_hint_l10n_test.dart` | `9b24080469096b720478d1a6bc03785a686dee225cd9c743dd31562a4fe230cd` | 133 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Editor přehledu](../mobile/prehled-rozlozeni-editor.md) · [Rozložení přehledu](../mobile/prehled-rozlozeni-model-a-uloziste.md) · [Priorita CGM](../mobile/priority-cgm.md) · [Přehled: Oura a IOB](../mobile/prehled-oura-a-iob.md) · [Blok přehledu](../mobile/dashboard-bloc.md) · [Prázdný stav](../mobile/prazdny-stav-a-akce.md) · [Garmin na přehledu zdraví](../mobile/garmin-prehled.md) · [Párování hodinek](../mobile/garmin-parovani-stranka.md) · [Nastavení Health Connect](../mobile/health-connect-nastaveni.md) · [Zdroje dat](../mobile/zdroje-klient.md)

Deset mobilních testových modulů hlídá editor rozložení hlavní obrazovky a skrytou kartu náplně, výzvu k volbě prioritního senzoru, prostřik, popisky grafu, načtení priority a badge ranní predikce na přehledu, prázdné stavy prvního dne, akce SnackBaru po zániku obrazovky, hlášky karty Garmin, párování hodinek, obrazovku Health Connect (instalace, kolečko a stavy oprávnění) a překlad rad ke zdrojům dat. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které telefon odesílá

Žádný z testů nedokládá ochranu soukromí obecně. S údaji, které telefon posílá na server, souvisí jen několik konkrétních asercí nad mocky a callbacky testu; síť se nikde nepoužívá:

- [Modul 2, případ 2.4](#symbol-117ef48f0638d48e): volba priority se „zrcadlí na server“ jen callbackem testu jako mapa `mode` a `preferred`.
- [Modul 3, případ 3.10](#symbol-c5c68a753b31b97c): volba, která se offline nedostala na server, zůstane v telefonu jako čekající na odeslání a serverová hodnota ji nepřepíše.
- [Modul 3, případ 3.11](#symbol-8f55a142dc098ce5): online volba se odešle právě jednou a nic nečeká.
- [Modul 7, případ 7.4](#symbol-42386c84c4f0f3eb): neúplný kód hodinek se na server neposílá.
- [Modul 7, případ 7.5](#symbol-33423eab940134d6): na server jde očištěný kód bez pomlčky a potvrzení párování až po klepnutí v dialogu, který upozorní na přístup hodinek k údajům o glykémii a inzulinu.
- [Modul 7, případ 7.8](#symbol-e959ed9aafab561a): po „Zrušit“ se potvrzení párování nezavolá.

Ostatní moduly (rozložení přehledu, prázdné stavy, akce SnackBaru, hlášky Garmin a Health Connect, rady ke zdrojům) odesílání údajů neověřují. Kódy hodinek, `pairing_id` a sériové číslo pera v testech jsou syntetické; přihlašovací údaje, tokeny ani osobní údaje moduly neobsahují.

V souborech je 308 evidovaných identit: 90 terminálních test cases, 55 vlastních pomocných definic (úložiště v paměti s metodami, mocky služeb a repozitářů, funkce modulů a lokální funkce `main`, skupin a případů), 43 registračních kořenů (mobilní `main`, jejich skupiny, `setUp` a `tearDown`) a 120 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, dávka inzulinu, prostřik a náplň pera v U, čas v milisekundách, sekundách, minutách nebo hodinách podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render) — skrývání karet, režim „jen s varováním“ a patička skrytých karet (modul 1, případy 1–2 a 5–7).
- [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize) — dekódování uloženého rozložení `DashboardLayout.decode` v asercích (modul 1, případy 2–3).
- [CALC-DASH-LAYOUT-MOVE](../../technika/prehled-rozlozeni.md#calc-dash-layout-move) — přesun karty v editoru rozložení a `DashboardLayout.move` v přípravě (modul 1, případy 3 a 7).
- [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots) — sloty Garmin: prohození metriky a výchozí seznam (modul 1, případy 4 a 7).
- [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md) — výzva k volbě priority CGM, výběr zobrazeného zdroje a výběr zdroje pro alarm (modul 2, případy 1–6; modul 3, případy 7–11).
- [CALC-DASH-INPUT](../../medicina/zobrazeni-prehledu.md) — vstupní množina přehledu v `DashboardBloc` (`_onDbReadingsUpdated`, `_onSettingsUpdated`) při změně priority (modul 3, případy 7–9).
- [CALC-OURA-MOBILE-UNKNOWN](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-unknown) — zachování neznámých hodnot ranní predikce (modul 3, případy 12 a 18–19).
- [CALC-OURA-MOBILE-FRESHNESS](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-freshness) — kalendářní stáří noci ranní predikce (modul 3, případy 13–17).
- [CALC-DASH-COLOR](../../medicina/zobrazeni-prehledu.md) — podmínka vykreslení a zešednutí badge ranní predikce v `MorningStrainBadgeView.build` (modul 3, případy 14–19).
- [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate) — formátování a brána úplnosti párovacího kódu, odeslání přes `_submit` (modul 7, případy 1–13).
- [CALC-GARMIN-MOBILE-DEVICE-ACTIVE](../../technika/garmin-parovani-mobil.md#device-active) a [CALC-GARMIN-MOBILE-LAST-CONTACT](../../technika/garmin-parovani-mobil.md#last-contact) — výběr aktivního zařízení a popisek posledního kontaktu (modul 7, případ 16).
- [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions) — Dart část pravidla oprávnění Health Connect: `_checkStatus`, stavy `_unknown`/`_connected`, `fromAndroidPermissions` a `requestFeedbackMessage` (modul 8, případy 1–5; modul 9, případy 1–11); nativní most se nespouští.

Ostatní případy (prostřik a popisky grafu, textové kontroly zdroje, prázdné stavy, akce SnackBaru, hlášky karty Garmin, návod párování hodinek a překlad rad ke zdrojům) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `t2a_upravit_prehled_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/t2a_upravit_prehled_2026_09_30_test.dart`

Případy otevírají editor rozložení hlavní obrazovky [`DashboardLayoutEditorPage`](../mobile/prehled-rozlozeni-editor.md#symbol-319442d095358dae) nad skutečným [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907) s úložištěm v paměti [`PametovyBackend`](#symbol-182f6ec8f5a4cc74) (implementace [`DashboardLayoutBackend`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-af6544b7ad1171f0)), dále vykreslují patičku [`DashboardHiddenFooter`](../mobile/prehled-rozlozeni-editor.md#symbol-e0866a090ff22b92) a kartu náplně [`CartridgeStatusCard`](../mobile/prehled-zaznamy-a-zasoby.md#symbol-728d7d70ff9e12e0) a volají [`cartridgeNeedsAttention`](../mobile/prehled-zaznamy-a-zasoby.md#symbol-0f7c91da9a89a272) s perem [`PenConfig`](../mobile/novopen-nfc-driver.md#symbol-2bb8f2a0b8df6823). Doc komentář na ř. 1–18 je připojený k direktivě `library`, ne k identitě: popisuje obrazovku „Upravit přehled“, historii „Dnes spadne“ a výčet mutací, které mají případy 1.1–1.6 zachytit. Rozložení se čte přes [`DashboardLayout`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-4e8c0e83a1443bb8); síť, zařízení ani předvolby se nepoužívají.

### Dohledatelné test cases

<a id="symbol-5f254cbf758a9786"></a>
#### 1.1 Pevné karty nemají přepínač, jen informaci „Vždy nahoře“

**ID:** `SYMBOL-5f254cbf758a9786` · **Volání `testWidgets`:** ř. 88 · **Callback:** `89–120` · **Původní název:** `1) ⛔ pevné karty nemají přepínač, jen informaci „Vždy nahoře"`

**Příprava:** Editor otevřený přes [`main.otevri`](#symbol-a4efba0878768f23) s prázdným úložištěm v paměti.

**Požadovaný assert contract:** Text `Vždy nahoře` je jednou; uvnitř `ReorderableListView` je přesně 10 přepínačů `Switch`; pro žádné id z `DashboardCardIds.fixedTop` není klíč `t2a_edit_switch_$id`; `ReorderableListView` je jeden a karty `Aktivní inzulín (IOB)`, `Inzulín v náplni pera` a `Životnost senzoru` leží shora dolů v tomto pořadí.

**Meze:** Které karty jsou pevné, test nevypisuje; bere je z produkční konstanty. Vypínač „Upozornění při korekci“ mimo seznam karet (komentář ř. 93–94) se nepočítá a jinak nekontroluje. Výchozí pořadí ověřuje jen u těchto karet. Vazba: [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render).

<a id="symbol-2496cb6f6cebf522"></a>
#### 1.2 Vypnutí přepínače kartu skryje a uloží

**ID:** `SYMBOL-2496cb6f6cebf522` · **Volání `testWidgets`:** ř. 122 · **Callback:** `122–129` · **Původní název:** `2) vypnutí přepínače ⇒ karta skrytá a uložená`

**Příprava:** [`main.otevri`](#symbol-a4efba0878768f23) a klepnutí na přepínač s klíčem `t2a_edit_switch_tir`.

**Požadovaný assert contract:** `store.layout.value.isHidden('tir')` je `true`, totéž platí pro rozložení dekódované z uloženého textu backendu přes `DashboardLayout.decode`, a text `Skryto` je jednou.

**Meze:** Jen karta `tir`; opětovné zapnutí ani jiné karty se nezkouší. Vazba: [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render), [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize).

<a id="symbol-788bbff1fcd5105c"></a>
#### 1.3 Přesun karty změní pořadí a uloží ho

**ID:** `SYMBOL-788bbff1fcd5105c` · **Volání `testWidgets`:** ř. 131 · **Callback:** `132–142` · **Původní název:** `3) přetažení (onReorder) změní pořadí a uloží ho`

**Příprava:** [`main.otevri`](#symbol-a4efba0878768f23); test vezme widget `ReorderableListView` a přímo zavolá jeho `onReorderItem` s indexy 4 a 0 (podle komentáře Garmin na začátek).

**Požadovaný assert contract:** První id v `store.layout.value.order` i v pořadí dekódovaném z uloženého textu backendu je `garmin`.

**Meze:** Skutečné tažení prstem se nesimuluje, volá se přímo callback. Název testu i výčet mutací v hlavičce modulu jmenují `onReorder`, kód případu volá `onReorderItem`; platí kód (FIND-D3-1990). Že je Garmin na indexu 4, test jen předpokládá; ověřuje výsledné první id. Vazba: [CALC-DASH-LAYOUT-MOVE](../../technika/prehled-rozlozeni.md#calc-dash-layout-move), [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize).

<a id="symbol-30327d9206bcf87d"></a>
#### 1.4 Garmin slot: metrika z jiného slotu se prohodí, ne zdvojí

**ID:** `SYMBOL-30327d9206bcf87d` · **Volání `testWidgets`:** ř. 144 · **Callback:** `145–160` · **Původní název:** `4) Garmin slot: metrika z jiného slotu se prohodí, ne zdvojí`

**Příprava:** [`main.otevri`](#symbol-a4efba0878768f23), klepnutí na rozbalovací seznam `t2a_garmin_dropdown_0` a výběr posledního textu `Kroky`.

**Požadovaný assert contract:** `store.garminSlots.value` je `steps`, `body_battery`, `stress`, `heart_rate`: kroky přešly do prvního slotu a jeho původní metrika `heart_rate` na místo, kde kroky byly.

**Meze:** Výchozí obsah slotů test předpokládá (komentář: kroky jsou ve slotu 4); kontroluje jen hodnotu v úložišti, ne uložený text backendu. Vazba: [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots).

<a id="symbol-060cb7f3bb641f5a"></a>
#### 1.5 Patička skrytých karet: při 0 nic, při 2 počet a klepnutí volá úpravu

**ID:** `SYMBOL-060cb7f3bb641f5a` · **Volání `testWidgets`:** ř. 162 · **Callback:** `163–182` · **Původní název:** `5) patička: 0 skrytých ⇒ nic, 2 ⇒ „Skryté karty: 2"`

**Příprava:** Sloupec s `DashboardHiddenFooter` s počtem 0 a s počtem 2 v [`_app`](#symbol-70ae73b94c318b85); `onEdit` každé patičky zvýší čítač klepnutí.

**Požadovaný assert contract:** Text obsahující `Skryté karty` je jednou a text obsahující `2` také jednou; po klepnutí na text `Skryté karty` je čítač 1.

**Meze:** Přesné znění „Skryté karty: 2“ z názvu se neověřuje, jen podřetězce. Že patička s počtem 0 nic nevykreslí, plyne jen z jediného nálezu textu. Vazba: [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render).

<a id="symbol-7c286fa28bcaa9c2"></a>
#### 1.6 Skrytá karta náplně se ukáže jen s varováním

**ID:** `SYMBOL-7c286fa28bcaa9c2` · **Volání `testWidgets`:** ř. 184 · **Callback:** `185–237` · **Původní název:** `6) O2b A: skrytá karta náplně se ukáže JEN s varováním`

**Příprava:** Nejprve [`_pero`](#symbol-7bd1f82418a21967) se zbývajícími 15 U a 200 U pro `cartridgeNeedsAttention`; potom postupně `CartridgeStatusCard` v [`_app`](#symbol-70ae73b94c318b85): a) `onlyWhenWarning: true` s perem 200 U, b) totéž s perem 15 U a vlastním klíčem, c) bez `onlyWhenWarning` s perem 200 U; `loadPens` vrací vždy jediné pero.

**Požadovaný assert contract:** `cartridgeNeedsAttention` je `true` pro 15 U a `false` pro 200 U. a) Text `Rychlé` ani `DashboardHiddenWarningNote` nejsou; b) `Rychlé` je jednou a poznámka `Skrytá karta — ukazuje se kvůli varování` jednou; c) `Rychlé` je jednou a `DashboardHiddenWarningNote` není.

**Meze:** Práh 20 U je výchozí parametr [`_pero`](#symbol-7bd1f82418a21967), test ho nemění a hraniční hodnotu u prahu nezkouší. Karta se kreslí samostatně, ne na hlavní obrazovce; v b) se poznámka hledá textem, v a) a c) typem. Vazba: [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render).

<a id="symbol-7047d1a32b4438c2"></a>
#### 1.7 „Obnovit výchozí“ vrátí pořadí, viditelnost i sloty

**ID:** `SYMBOL-7047d1a32b4438c2` · **Volání `testWidgets`:** ř. 239 · **Callback:** `240–255` · **Původní název:** `7) „Obnovit výchozí" vrátí pořadí, viditelnost i sloty`

**Příprava:** Před otevřením uloží přes `saveLayout` výchozí rozložení s kartou z indexu 4 přesunutou na začátek a se skrytým `iob` a přes `saveGarminSlots` sloty `spo2`, `floors`, `stress`, `steps`; potom [`main.otevri`](#symbol-a4efba0878768f23) a klepnutí na `t2a_edit_reset`.

**Požadovaný assert contract:** `store.layout.value` se rovná `DashboardLayout.defaults` a `store.garminSlots.value` je `heart_rate`, `body_battery`, `stress`, `steps`.

**Meze:** Uložený text backendu po obnovení se nekontroluje, jen hodnoty v úložišti. Vazba: [CALC-DASH-LAYOUT-MOVE](../../technika/prehled-rozlozeni.md#calc-dash-layout-move), [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render), [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots).

### Vlastní pomocné definice a registrace

<a id="symbol-182f6ec8f5a4cc74"></a>
#### `PametovyBackend`

**ID:** `SYMBOL-182f6ec8f5a4cc74` · **Umístění:** `31–51` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 31 („Úložiště v paměti“), deklarace na ř. 32: implementace [`DashboardLayoutBackend`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-af6544b7ad1171f0) s poli `layout` a `slots` typu `String?`. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-6f76312fa3fc2684), [`main.@setUp:1`](#symbol-5a84e06984f184cf).

<a id="symbol-9f8873f3c9102a18"></a>
#### `PametovyBackend.readLayout`

**ID:** `SYMBOL-9f8873f3c9102a18` · **Umístění:** `36–37` · **Role:** člen třídy · **Vlastník:** [`PametovyBackend`](#symbol-182f6ec8f5a4cc74)

Vrátí pole `layout`.

<a id="symbol-415e600e354a04fd"></a>
#### `PametovyBackend.writeLayout`

**ID:** `SYMBOL-415e600e354a04fd` · **Umístění:** `39–42` · **Role:** člen třídy · **Vlastník:** [`PametovyBackend`](#symbol-182f6ec8f5a4cc74)

Uloží předaný text do pole `layout`.

<a id="symbol-48d3e0114885c9a9"></a>
#### `PametovyBackend.readGarminSlots`

**ID:** `SYMBOL-48d3e0114885c9a9` · **Umístění:** `44–45` · **Role:** člen třídy · **Vlastník:** [`PametovyBackend`](#symbol-182f6ec8f5a4cc74)

Vrátí pole `slots`.

<a id="symbol-0f1db9b23082afdc"></a>
#### `PametovyBackend.writeGarminSlots`

**ID:** `SYMBOL-0f1db9b23082afdc` · **Umístění:** `47–50` · **Role:** člen třídy · **Vlastník:** [`PametovyBackend`](#symbol-182f6ec8f5a4cc74)

Uloží předaný text do pole `slots`.

<a id="symbol-70ae73b94c318b85"></a>
#### `_app`

**ID:** `SYMBOL-70ae73b94c318b85` · **Umístění:** `53–58` · **Role:** pomocná definice

Obalí předaný widget do `MaterialApp` s českým locale a delegáty `AppLocalizations`. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 1.5, 1.6); dále helper [`main.otevri`](#symbol-a4efba0878768f23).

<a id="symbol-7bd1f82418a21967"></a>
#### `_pero`

**ID:** `SYMBOL-7bd1f82418a21967` · **Umístění:** `60–68` · **Role:** pomocná definice

Sestaví `PenConfig` pera `SN-1` jménem `Rychlé` s rychlým inzulinem, sledováním náplně, plnou náplní 300 U, zadaným zbytkem v U a prahem `lowThresholdU` (výchozí 20 U). Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 1.6).

<a id="symbol-6f76312fa3fc2684"></a>
#### `main`

**ID:** `SYMBOL-6f76312fa3fc2684` · **Umístění:** `70–256` · **Role:** registrační kořen

Registrační kořen s proměnnými `backend` a `store`. Lokální `void main()` registruje `setUp` a 7 případů na nejvyšší úrovni a definuje lokální funkci [`main.otevri`](#symbol-a4efba0878768f23); volajícím je testovací framework.

<a id="symbol-5a84e06984f184cf"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-5a84e06984f184cf` · **Volání:** ř. 74 · **Umístění:** `74–77` · **Role:** registrační kořen

Před každým případem vytvoří nový [`PametovyBackend`](#symbol-182f6ec8f5a4cc74) a nad ním `DashboardLayoutStore`.

<a id="symbol-a4efba0878768f23"></a>
#### `main.otevri`

**ID:** `SYMBOL-a4efba0878768f23` · **Umístění:** `79–86` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-6f76312fa3fc2684)

Lokální funkce `main`: nastaví testovací plátno 1080 × 3200 s poměrem 2.0 (návrat přes `addTearDown`), vykreslí `DashboardLayoutEditorPage` nad úložištěm `store` v [`_app`](#symbol-70ae73b94c318b85) a počká na ustálení. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 1.1, 1.2, 1.3, 1.4, 1.7).

## Modul 2: `vyzva_prioritni_senzor_2026_09_25_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/vyzva_prioritni_senzor_2026_09_25_test.dart`

Případy vykreslují kartu výzvy [`CgmPriorityPromptCard`](../mobile/prehled-cgm-a-graf.md#symbol-a9f653cc0d3c3806) přes [`_app`](#symbol-e116ae5dcbb56178) s pevnými hodinami `t0` (25. 9. 2026 20:00) a s mockovanými předvolbami; otázku hledá getter [`_otazka`](#symbol-4ab87d18bdf328e7), nenápadný řádek getter [`_radek`](#symbol-92be579ec392ccea) podle českého textu `cgmPriorityPromptReminder`. Uloženou prioritu čte [`CgmSourcePreference.load`](../mobile/priority-cgm.md#symbol-971c0c8d92c98de5), odklad je v předvolbě s klíčem z [`CgmPriorityPrompt`](../mobile/priority-cgm.md#symbol-b9f981359a5a115f). Komentář hlavičky na ř. 1–10 cituje rozhodnutí majitele a uvádí, že appka při nenastavené prioritě alarmuje z Libre i Dexcomu; alarm ani výběr glykémie se v tomto modulu nespouští.

### Dohledatelné test cases

<a id="symbol-c549eb944a4078ae"></a>
#### 2.1 Libre i Dexcom čerstvé a priorita nenastavená: zobrazí se otázka

**ID:** `SYMBOL-c549eb944a4078ae` · **Volání `testWidgets`:** ř. 63 · **Callback:** `64–81` · **Původní název:** `⭐ dva čerstvé senzory + priorita nenastavená ⇒ otázka`

**Příprava:** [`_app`](#symbol-e116ae5dcbb56178) se seznamem `oba` (`libre_linkup`, `dexcom_share`), hodinami vracejícími `t0` a prázdnými předvolbami ze `setUp`.

**Požadovaný assert contract:** [`_otazka`](#symbol-4ab87d18bdf328e7) najde jeden widget; celá věta `Vidím dva senzory (Libre, Dexcom) — který je pro vás hlavní? Podle něj se budou řídit alarmy, dávky i graf.` je jednou; tlačítka s klíči `cgm_priority_libre_linkup` a `cgm_priority_dexcom_share` jsou po jednom a text `cgmPriorityPromptLater` z české lokalizace je jednou.

**Meze:** Co se stane po volbě, případ neověřuje. Tvrzení hlavičky o alarmu z Libre i Dexcomu zde ověřeno není; alarm se nevolá. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-6c07b05f427b1c16"></a>
#### 2.2 Jen jeden čerstvý senzor: nic

**ID:** `SYMBOL-6c07b05f427b1c16` · **Volání `testWidgets`:** ř. 83 · **Callback:** `83–89` · **Původní název:** `jen jeden čerstvý senzor ⇒ nic`

**Příprava:** [`_app`](#symbol-e116ae5dcbb56178) se seznamem jen `libre_linkup` a hodinami vracejícími `t0`.

**Požadovaný assert contract:** [`_otazka`](#symbol-4ab87d18bdf328e7) ani [`_radek`](#symbol-92be579ec392ccea) nic nenajdou.

**Meze:** Zkouší se jen Libre; samotný Dexcom ani prázdný seznam se nezkouší. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-5bdee0c11eccdfb2"></a>
#### 2.3 Priorita už nastavená: nic

**ID:** `SYMBOL-5bdee0c11eccdfb2` · **Volání `testWidgets`:** ř. 91 · **Callback:** `91–101` · **Původní název:** `priorita už nastavená ⇒ nic`

**Příprava:** Předvolby `PrefKeys.cgmPriorityMode` = `prefer` a `PrefKeys.cgmPreferredSource` = `dexcom_share`; [`_app`](#symbol-e116ae5dcbb56178) se seznamem `oba` a hodinami vracejícími `t0`.

**Požadovaný assert contract:** [`_otazka`](#symbol-4ab87d18bdf328e7) ani [`_radek`](#symbol-92be579ec392ccea) nic nenajdou.

**Meze:** Jen preference Dexcomu; výslovně uložený režim nejnovějšího senzoru se nezkouší. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-117ef48f0638d48e"></a>
#### 2.4 Volba Dexcomu uloží prioritu do předvoleb, předá ji zrcadlení a výzva zmizí

**ID:** `SYMBOL-117ef48f0638d48e` · **Volání `testWidgets`:** ř. 103 · **Callback:** `105–136` · **Původní název:** `⭐ volba Dexcom ⇒ priorita uložená STEJNĚ jako v Nastavení + zrcadlo na server + výzva zmizí`

**Příprava:** [`_app`](#symbol-e116ae5dcbb56178) se seznamem `oba`, hodinami vracejícími `t0`, seznamem `mirrored` pro zrcadlení a `onChosen`, který zvýší čítač; klepnutí na `cgm_priority_dexcom_share`.

**Požadovaný assert contract:** Předvolby mají `cgmPriorityMode` = `prefer` a `cgmPreferredSource` = `dexcom_share`; `CgmSourcePreference.load` vrátí `isLatest` = `false` a `preferredId` = `dexcom_share`; v `mirrored` je právě jedna preference a její `toJson()` je přesně mapa `mode` = `prefer`, `preferred` = `dexcom_share`; čítač je 1; [`_otazka`](#symbol-4ab87d18bdf328e7) ani [`_radek`](#symbol-92be579ec392ccea) nic nenajdou.

**Meze:** „Stejně jako v Nastavení“ dokládá jen shoda klíčů předvoleb; obrazovka Nastavení se nespouští. Zrcadlo na server je jen callback testu, síť se nepoužívá. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-e86fb814f4007272"></a>
#### 2.5 „Později“: 24 h jen nenápadný řádek, potom znovu otázka

**ID:** `SYMBOL-e86fb814f4007272` · **Volání `testWidgets`:** ř. 138 · **Callback:** `139–171` · **Původní název:** `⭐ „Později" ⇒ 24 h jen nenápadný řádek, potom znovu otázka`

**Příprava:** Proměnná `ted` = `t0` a [`_app`](#symbol-e116ae5dcbb56178) s hodinami vracejícími `ted`; klepnutí na `cgm_priority_later`. Potom `ted` = `t0` + 23 h a nové vykreslení přes prázdný `SizedBox`, nakonec `ted` = `t0` + 24 h 1 min a další nové vykreslení.

**Požadovaný assert contract:** Po klepnutí [`_otazka`](#symbol-4ab87d18bdf328e7) nic nenajde a [`_radek`](#symbol-92be579ec392ccea) najde jeden widget; předvolba s klíčem `CgmPriorityPrompt.prefSnoozeUntilKey` je `t0` + 24 h v milisekundách a `cgmPriorityMode` je `null`. Po 23 h je stále jen řádek; po 24 h 1 min [`_otazka`](#symbol-4ab87d18bdf328e7) najde jeden widget.

**Meze:** Přesná hranice 24 h se nezkouší (komentář říká „Za 24 h“, kód posouvá o 24 h 1 min). Že alarmy dál hlídají Libre i Dexcom, je jen v textu důvodu aserce. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-3e45dd0c80249d79"></a>
#### 2.6 Klepnutí na řádek otázku znovu otevře

**ID:** `SYMBOL-3e45dd0c80249d79` · **Volání `testWidgets`:** ř. 173 · **Callback:** `173–185` · **Původní název:** `klepnutí na řádek otázku znovu otevře`

**Příprava:** Předvolba s klíčem `CgmPriorityPrompt.prefSnoozeUntilKey` = `t0` + 5 h; [`_app`](#symbol-e116ae5dcbb56178) se seznamem `oba` a hodinami vracejícími `t0`.

**Požadovaný assert contract:** [`_radek`](#symbol-92be579ec392ccea) najde jeden widget; po klepnutí na něj [`_otazka`](#symbol-4ab87d18bdf328e7) najde jeden widget.

**Meze:** Zda klepnutí změní uložený odklad, se nekontroluje. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

### Vlastní pomocné definice a registrace

<a id="symbol-e116ae5dcbb56178"></a>
#### `_app`

**ID:** `SYMBOL-e116ae5dcbb56178` · **Umístění:** `24–46` · **Role:** pomocná definice

Sestaví `MaterialApp` s českým locale a seznamem s jedinou kartou `CgmPriorityPromptCard`; předá čerstvé zdroje, hodiny, `onChosen` a zrcadlení `mirrorToServer`, které volbu přidá do volitelného seznamu `mirrored`. Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

<a id="symbol-4ab87d18bdf328e7"></a>
#### `_otazka`

**ID:** `SYMBOL-4ab87d18bdf328e7` · **Umístění:** `49` · **Role:** pomocná definice

Getter nejvyšší úrovně (registr ho vede jako funkci): `find.textContaining` s textem `který je pro vás hlavní?`; komentář ř. 48 uvádí, že se po přechodu na vykání hlídá jen nové znění. Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

<a id="symbol-92be579ec392ccea"></a>
#### `_radek`

**ID:** `SYMBOL-92be579ec392ccea` · **Umístění:** `54` · **Role:** pomocná definice

Getter nejvyšší úrovně: `find.text` s českým textem `cgmPriorityPromptReminder` z lokalizace `_cs`, načtené mimo widget (komentář ř. 51). Podle výskytu jména ve zdroji ho používá 5 z 6 případů modulu (č. 2.2, 2.3, 2.4, 2.5, 2.6).

<a id="symbol-121af00564e55f4a"></a>
#### `main`

**ID:** `SYMBOL-121af00564e55f4a` · **Umístění:** `56–186` · **Role:** registrační kořen

Registrační kořen: zajistí testovací vazbu. Lokální `void main()` registruje `setUp` a 6 případů na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-660161a5a72f4da0"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-660161a5a72f4da0` · **Volání:** ř. 59 · **Umístění:** `59–61` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby.

## Modul 3: `dashboard_v4_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard_v4_2026_09_2x_test.dart`

Modul pokrývá řádek a značku prostřiku ([`DashboardInsulinDoseRow`](../mobile/prehled-oura-a-iob.md#symbol-9968e8f03679ae99), [`dashboardDoseMarkerLabel`](../mobile/prehled-oura-a-iob.md#symbol-c61183966742e89b), [`dashboardDoseMarkerColor`](../mobile/prehled-oura-a-iob.md#symbol-0c5f62db3d3dba9e), [`dashboardDoseRowTitle`](../mobile/prehled-oura-a-iob.md#symbol-7790e8b3d86f8062)), popisek osy [`dashboardChartTimeLabel`](../mobile/prehled-oura-a-iob.md#symbol-87b4173a45c92005), načtení priority senzoru v [`DashboardBloc`](../mobile/dashboard-bloc.md#symbol-a27957f9dbb17ba4) (událost nastavení a [`DashboardBloc.reloadCgmPreference`](../mobile/dashboard-bloc.md#symbol-b14003c871b77dd4)), offline volbu z výzvy přes [`CgmPriorityServerSync`](../mobile/priority-sync-a-identita.md#symbol-b704f4382e19983a) a [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648) a badge ranní predikce [`MorningStrainBadgeView`](../mobile/prehled-oura-a-iob.md#symbol-d91205b125455899) nad [`MorningStrainResult.fromJson`](../mobile/oura-klient.md#symbol-aab1c748325907af) a [`MorningStrainResult.freshnessAt`](../mobile/oura-klient.md#symbol-974a8ece6c7d2c1b). Případy 3.3, 3.5 a 3.6 čtou soubor obrazovky jako text přes [`_kodBezKomentaru`](#symbol-52ed90f3c64aae74) relativně k adresáři `mobile`. Hlavička na ř. 6–7 tvrdí, že by každý test na kódu před V4-D spadl (historie, neověřitelná), a že je důvod uveden u každého testu. To druhé je ověřitelné tvrzení o souboru a kód ho vyvrací: poznámku „Dnes by spadl“ má jen 11 z 19 případů (3.1–3.4, 3.6–3.8, 3.10, 3.12, 3.15 a 3.18; ř. 127, 181, 195, 220, 239, 341, 366, 404, 544, 589, 620); případy 3.5, 3.9, 3.11, 3.13, 3.14, 3.16, 3.17 a 3.19 (testy na ř. 228, 386, 477, 566, 581, 603, 610, 634) žádnou takovou poznámku nemají. Platí kód (FIND-D3-1991). Glykémie je v mmol/l, dávky v U.

### Dohledatelné test cases

<a id="symbol-64360523db946b00"></a>
#### 3.1 Prostřik 2 U a dávka 6 U: prostřik šedě a ztlumeně s „test průtoku“, dávka ne

**ID:** `SYMBOL-64360523db946b00` · **Volání `testWidgets`:** ř. 130 · **Callback:** `132–179` · **Skupina:** [`main.@group:1`](#symbol-18dcca3f1a165ca7) · **Původní název:** `⭐ prostřik 2 U + dávka 6 U ⇒ řádek prostřiku šedě „test průtoku", dávka beze změny`

**Příprava:** Sloupec s řádkem `DashboardInsulinDoseRow` s klíčem `prostrik` pro prostřik 2 U z [`_dose`](#symbol-2c77c0f216beffa8) s `isPrime: true` (čas `07:30`) a řádkem s klíčem `davka` pro dávku 6 U (čas `07:31`) v [`main.@group:1.app`](#symbol-f85b8432a831bc1d).

**Požadovaný assert contract:** Text `2 U · test průtoku` je jednou a `6 U` jednou; ikona `Icons.vaccines_outlined` má v řádku prostřiku barvu `DT.text3` a v řádku dávky `DT.accent` (přes lokální funkci [`main.@group:1.@testWidgets:1.ikona`](#symbol-48a32b816fca651e)); řádek prostřiku obsahuje jeden widget `Opacity`, řádek dávky žádný.

**Meze:** „Dávka beze změny“ dokládá jen text `6 U`, barva ikony a chybějící `Opacity`; výpočet dávky ani IOB se nevolá. Předané časy se nekontrolují. Vazba: zobrazení prostřiku nemá vlastní výpočetní kartu; případ ověřuje jen text, barvu ikony a ztlumení řádku.

<a id="symbol-688d45215680140f"></a>
#### 3.2 Značka v grafu: prostřik šedě „test průtoku“, 7,5 U ne „8U“

**ID:** `SYMBOL-688d45215680140f` · **Volání `test`:** ř. 183 · **Callback:** `183–193` · **Skupina:** [`main.@group:1`](#symbol-18dcca3f1a165ca7) · **Původní název:** `⭐ marker v grafu: prostřik šedě „test průtoku", 7,5 U ne „8U"`

**Příprava:** Česká lokalizace z `lookupAppLocalizations` a dávky z [`_dose`](#symbol-2c77c0f216beffa8): prostřik 2 U, dávka 6 U a dávka 7,5 U.

**Požadovaný assert contract:** `dashboardDoseMarkerLabel` vrátí pro prostřik `2U test průtoku`, pro 6 U `6U` a pro 7,5 U `7,5U`; `dashboardDoseMarkerColor` dá prostřiku `DT.text3` a dávce 6 U `DT.accent`; `dashboardDoseRowTitle` pro 7,5 U vrátí `7,5 U`.

**Meze:** Čisté funkce bez widgetu; barva dávky 7,5 U se nekontroluje. Text „8U“ z názvu se výslovně nehledá, plyne z rovnosti s `7,5U`. Vazba: formátování popisku bez vlastní výpočetní karty; hodnota dávky se nepočítá.

<a id="symbol-9d15308c6fb5107c"></a>
#### 3.3 Zdroj přehledu obsahuje volání nových funkcí značky a řádku dávky (textová kontrola)

**ID:** `SYMBOL-9d15308c6fb5107c` · **Volání `test`:** ř. 197 · **Callback:** `197–213` · **Zmrazený rozsah (historie):** `197–212` · **Skupina:** [`main.@group:1`](#symbol-18dcca3f1a165ca7) · **Původní název:** `graf i přehled opravdu používají nové funkce (zdroják)`

**Příprava:** [`_kodBezKomentaru`](#symbol-52ed90f3c64aae74) nad souborem `lib/presentation/pages/dashboard/dashboard_page.dart` (konstanta `_dashboardPath`).

**Požadovaný assert contract:** Text obsahuje `dashboardDoseMarkerLabel(l10n, dose)`, `dashboardDoseMarkerColor(dose, context.gb)` a `return DashboardInsulinDoseRow(` a neobsahuje zápisy `${dose.amount.toStringAsFixed(0)}U` ani `${dose.amount.toStringAsFixed(0)} U` v jednoduchých uvozovkách.

**Meze:** Jde o hledání textu v souboru, ne o běh; vynechány jsou jen celé řádky komentářů, komentář za kódem na témže řádku by se počítal. Produkční soubor se zde nečetl. Vazba: textová kontrola zdroje obrazovky; žádný výpočet se nevolá.

<a id="symbol-1270bdd2f03a94db"></a>
#### 3.4 Osa grafu: v 15:47 je bod před hodinou popsaný „14:47“

**ID:** `SYMBOL-1270bdd2f03a94db` · **Volání `test`:** ř. 221 · **Callback:** `221–226` · **Skupina:** [`main.@group:2`](#symbol-0ab762e7a2d4dd58) · **Původní název:** `⭐ v 15:47 je bod před hodinou popsaný „14:47"`

**Příprava:** `now` = 26. 9. 2026 15:47.

**Požadovaný assert contract:** `dashboardChartTimeLabel(now, 60)` je `14:47`, pro 180 minut `12:47` a pro 26. 9. 2026 0:05 a 60 minut `23:05`.

**Meze:** Jen tyto body; přechod letního času se nezkouší. Vazba: popisek osy je formátování času bez vlastní výpočetní karty.

<a id="symbol-765a6e5d6e7c0a89"></a>
#### 3.5 Zdroj přehledu obsahuje volání nové funkce popisku osy (textová kontrola)

**ID:** `SYMBOL-765a6e5d6e7c0a89` · **Volání `test`:** ř. 228 · **Callback:** `228–233` · **Skupina:** [`main.@group:2`](#symbol-0ab762e7a2d4dd58) · **Původní název:** `graf popisek opravdu bere z nové funkce (zdroják)`

**Příprava:** [`_kodBezKomentaru`](#symbol-52ed90f3c64aae74) nad souborem `lib/presentation/pages/dashboard/dashboard_page.dart` (konstanta `_dashboardPath`).

**Požadovaný assert contract:** Text obsahuje `dashboardChartTimeLabel(now, minutesAgo)` a neobsahuje zápis `${dt.hour.toString().padLeft(2, '0')}:00` v jednoduchých uvozovkách.

**Meze:** Jde o hledání textu v souboru, ne o běh; vynechány jsou jen celé řádky komentářů, komentář za kódem na témže řádku by se počítal. Produkční soubor se zde nečetl. Vazba: textová kontrola zdroje obrazovky; žádný výpočet se nevolá.

<a id="symbol-021e8ff3754d1a5c"></a>
#### 3.6 Zdroj přehledu volá dorovnání připomínky a neobsahuje větev NFC (textová kontrola)

**ID:** `SYMBOL-021e8ff3754d1a5c` · **Volání `test`:** ř. 241 · **Callback:** `241–254` · **Původní název:** `⭐ M17: dashboard po návratu jen dorovná připomínku, NFC neotvírá`

**Příprava:** [`_kodBezKomentaru`](#symbol-52ed90f3c64aae74) nad souborem `lib/presentation/pages/dashboard/dashboard_page.dart` (konstanta `_dashboardPath`).

**Požadovaný assert contract:** Text obsahuje `getIt<InsulinDoseReminderService>().checkPendingOnStartup()` a neobsahuje `consumePendingNfc`, `showPenScanSheet` ani `pen_scan_helper.dart`.

**Meze:** Jde o hledání textu v souboru, ne o běh; vynechány jsou jen celé řádky komentářů, komentář za kódem na témže řádku by se počítal. Produkční soubor se zde nečetl. Návrat do aplikace, připomínka ani NFC se nespouští; komentář ř. 239–240 popisuje stav před V4-A jako historii. Vazba: textová kontrola zdroje obrazovky; připomínka dávky ani výpočet dávky se nevolá.

<a id="symbol-afd5aa4d03a08435"></a>
#### 3.7 Změna priority v Nastavení: po `DashboardSettingsUpdated` ukáže přehled Dexcom bez restartu

**ID:** `SYMBOL-afd5aa4d03a08435` · **Volání `test`:** ř. 343 · **Callback:** `345–364` · **Zmrazený rozsah (historie):** `344–363` · **Skupina:** [`main.@group:3`](#symbol-74943039847c3255) · **Původní název:** `⭐ změna priority v Nastavení ⇒ po DashboardSettingsUpdated (návrat do appky) ukáže dashboard prioritní Dexcom bez restartu`

**Příprava:** Blok z [`main.@group:3.createBloc`](#symbol-5ab0efabb1ffecc3) nad daty skupiny (Libre `libre_api` 9,0 mmol/l teď, Dexcom `dexcom_share` 5,0 mmol/l před 3 min, priorita Libre ze `setUp`), načtený přes [`main.@group:3.startLoaded`](#symbol-b37f2cd6f5ae736d); potom [`main.@group:3.ulozDexcom`](#symbol-b1d41e6630b04c06) a událost `DashboardSettingsUpdated`.

**Požadovaný assert contract:** Po načtení je `currentGlucose.value` 9.0 a `cgmSource` `libre_api`; stream potom do 5 s dodá stav s hodnotou 5.0 a zdrojem `dexcom_share` a ten zůstane stavem bloku.

**Meze:** Restart obrazovky se nezkouší, jen událost bloku; síť nahrazuje `_offlineDio`. Alarm se nevolá. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md), [CALC-DASH-INPUT](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-662dcb6002949861"></a>
#### 3.8 Volba ve výzvě (`reloadCgmPreference`): hodnota hned z Dexcomu

**ID:** `SYMBOL-662dcb6002949861` · **Volání `test`:** ř. 369 · **Callback:** `370–384` · **Skupina:** [`main.@group:3`](#symbol-74943039847c3255) · **Původní název:** `⭐ volba ve výzvě (reloadCgmPreference) ⇒ hodnota hned z Dexcomu`

**Příprava:** Blok z [`main.@group:3.createBloc`](#symbol-5ab0efabb1ffecc3) načtený přes [`main.@group:3.startLoaded`](#symbol-b37f2cd6f5ae736d); [`main.@group:3.ulozDexcom`](#symbol-b1d41e6630b04c06) a přímé volání `reloadCgmPreference()`.

**Požadovaný assert contract:** Před změnou je hodnota 9.0; do 5 s přijde stav se zdrojem `dexcom_share` a hodnota je potom 5.0.

**Meze:** Že metodu volá výzva na hlavní obrazovce, je jen v komentáři; výzva se zde nevykresluje. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md), [CALC-DASH-INPUT](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-2d834d9a3b4307a4"></a>
#### 3.9 Bez změny priority `DashboardSettingsUpdated` zobrazení nemění

**ID:** `SYMBOL-2d834d9a3b4307a4` · **Volání `test`:** ř. 386 · **Callback:** `387–395` · **Skupina:** [`main.@group:3`](#symbol-74943039847c3255) · **Původní název:** `bez změny priority DashboardSettingsUpdated zobrazení nemění`

**Příprava:** Blok z [`main.@group:3.createBloc`](#symbol-5ab0efabb1ffecc3) načtený přes [`main.@group:3.startLoaded`](#symbol-b37f2cd6f5ae736d); událost `DashboardSettingsUpdated` a čekání 50 ms.

**Požadovaný assert contract:** Hodnota zůstane 9.0 a zdroj `libre_api`.

**Meze:** Pevné čekání 50 ms; pozdější změnu stavu by případ neodhalil. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md), [CALC-DASH-INPUT](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-c5c68a753b31b97c"></a>
#### 3.10 Noc: offline volba Libre ve výzvě čeká na odeslání, server ji nepřebije a výběr pro alarm dá Libre 3,2 mmol/l

**ID:** `SYMBOL-c5c68a753b31b97c` · **Volání `testWidgets`:** ř. 407 · **Callback:** `409–475` · **Zmrazený rozsah (historie):** `408–474` · **Původní název:** `⭐ NOC: offline volba Libre ve výzvě ⇒ čeká na odeslání, server ji nepřebije a alarm hlídá Libre 3,2`

**Příprava:** Prázdné předvolby; `CgmPriorityPromptCard` s Libre a Dexcomem, hodinami 26. 9. 2026 23:00 a zrcadlením, které vyhodí `SocketException`; klepnutí na `cgm_priority_libre_linkup`. Potom `CgmPriorityServerSync.hydrate` s profilem serveru, který má preferenci Dexcom, a s `put`, který také vyhodí `SocketException`; nakonec `CgmSourceSelector.selectForAlarm` s body Libre `libre_api` 3,2 mmol/l a Dexcom 5,5 mmol/l, každý minutu před 27. 9. 2026 3:00.

**Požadovaný assert contract:** `CgmPriorityServerSync.isPending` je `true`; `hydrate` vrátí preferenci `libre_linkup` a stejnou vrátí i `CgmSourcePreference.load`; výběr pro alarm má `sourceId` `libre_linkup` a první bod řady 3.2.

**Meze:** Alarm se nespouští ani nedoručuje; ověřuje se jen výběr zdroje a řady, prahy se nehodnotí. Síť se nepoužívá, offline napodobují výjimky callbacků. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-8f55a142dc098ce5"></a>
#### 3.11 Online volba ve výzvě se odešle a nic nečeká

**ID:** `SYMBOL-8f55a142dc098ce5` · **Volání `testWidgets`:** ř. 477 · **Callback:** `477–507` · **Původní název:** `online volba ve výzvě ⇒ odešle se a nic nečeká`

**Příprava:** Prázdné předvolby; karta jako v případu 3.10, zrcadlo ukládá volbu do seznamu `odeslano`; klepnutí na `cgm_priority_dexcom_share`.

**Požadovaný assert contract:** V `odeslano` je právě jedna preference s `preferredId` `dexcom_share` a `CgmPriorityServerSync.isPending` je `false`.

**Meze:** Uložení do předvoleb se v tomto případu nekontroluje. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-33dfe4137d70367e"></a>
#### 3.12 fromJson čte datum, důvod, poslední datum a neznámé složky; chybějící hodnota zůstává null, ne 0

**ID:** `SYMBOL-33dfe4137d70367e` · **Volání `test`:** ř. 545 · **Callback:** `546–564` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `⭐ fromJson čte date, reason, last_date, unknown_components; chybějící hodnota zůstává null (ne 0)`

**Příprava:** Mapa z [`main.@group:4.json`](#symbol-82c1df583ffe3185) s neznámou složkou `temperature` (skóre 18, datum 2026-09-26) a ruční mapa s `available` = `false`, `reason` = `no_recent_night` a `last_date` = `2026-09-20`.

**Požadovaný assert contract:** `date` je `2026-09-26`, `unknownComponents` je `temperature`, `componentValues` má klíč `temperature` s hodnotou `null` a `hrv` 42.5; výsledek ruční mapy má `available` = `false`, `reason` `no_recent_night` a `lastDate` `2026-09-20`.

**Meze:** Jen tyto složky; nečíselná hodnota složky se nezkouší. Vazba: [CALC-OURA-MOBILE-UNKNOWN](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-unknown).

<a id="symbol-32ad64daf9463019"></a>
#### 3.13 Stáří noci podle kalendářních dnů

**ID:** `SYMBOL-32ad64daf9463019` · **Volání `test`:** ř. 566 · **Callback:** `566–579` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `stáří noci podle kalendářních dnů`

**Příprava:** Lokální funkce [`main.@group:4.@test:2.f`](#symbol-a593dea3713a6b3b) sestaví výsledek z [`main.@group:4.json`](#symbol-82c1df583ffe3185) se zadaným datem a vrátí `freshnessAt(now)` pro `now` 26. 9. 2026 8:15.

**Požadovaný assert contract:** Datum 2026-09-26 je `dnes`, 2026-09-25 `vcera`, 2026-09-20 `stara` a chybějící datum `neznama`; datum 2026-10-25 je při `now` 26. 10. 2026 7:00 `vcera`.

**Meze:** Komentář zdůvodňuje poslední bod přechodem z letního času; časové pásmo se nenastavuje. Budoucí datum se nezkouší. Vazba: [CALC-OURA-MOBILE-FRESHNESS](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-freshness).

<a id="symbol-27c2cb304b94b311"></a>
#### 3.14 Dnešní noc: stav dnešní noci a bez věty o stáří

**ID:** `SYMBOL-27c2cb304b94b311` · **Volání `testWidgets`:** ř. 581 · **Callback:** `581–587` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `dnešní noc ⇒ barevně, bez věty o stáří`

**Příprava:** Badge v [`main.@group:4.app`](#symbol-d93c93f072fb6b62) s výsledkem z výchozí mapy [`main.@group:4.json`](#symbol-82c1df583ffe3185) (datum 2026-09-26, skóre 18).

**Požadovaný assert contract:** Klíč `morning-strain-dnes` je jednou, text `Ranní predikce: 18/100` jednou a žádný text neobsahuje `ne z dnešní noci`.

**Meze:** „Barevně“ dokládá jen klíč dnešního stavu; barva textu se nekontroluje. Vazba: [CALC-OURA-MOBILE-FRESHNESS](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-freshness), [CALC-DASH-COLOR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-efe3508ce428a1e7"></a>
#### 3.15 Badge ze včerejška: zešedlé a s větou, odkud data jsou

**ID:** `SYMBOL-efe3508ce428a1e7` · **Volání `testWidgets`:** ř. 590 · **Callback:** `591–601` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `⭐ badge ze včerejška ⇒ zešedlé + odkud data jsou`

**Příprava:** Badge v [`main.@group:4.app`](#symbol-d93c93f072fb6b62) s výsledkem z [`main.@group:4.json`](#symbol-82c1df583ffe3185) s datem 2026-09-25.

**Požadovaný assert contract:** Klíč `morning-strain-zesedle` je jednou, text `Data z 25. 9. — ne z dnešní noci` jednou a nadpis `Ranní predikce: 18/100` má barvu `DT.text3`.

**Meze:** Tmavé téma je jen v komentáři; kontroluje se konstanta `DT.text3`. Vazba: [CALC-OURA-MOBILE-FRESHNESS](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-freshness), [CALC-DASH-COLOR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-b1daad92c913c943"></a>
#### 3.16 Starší než včera: badge vůbec není

**ID:** `SYMBOL-b1daad92c913c943` · **Volání `testWidgets`:** ř. 603 · **Callback:** `603–608` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `starší než včera ⇒ badge vůbec není`

**Příprava:** Badge v [`main.@group:4.app`](#symbol-d93c93f072fb6b62) s výsledkem z [`main.@group:4.json`](#symbol-82c1df583ffe3185) s datem 2026-09-20.

**Požadovaný assert contract:** Žádný text neobsahuje `Ranní predikce`.

**Meze:** Jiný obsah se nekontroluje. Vazba: [CALC-OURA-MOBILE-FRESHNESS](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-freshness), [CALC-DASH-COLOR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-6e79b3dd8075e6f9"></a>
#### 3.17 Server datum neposlal: zešedlé „nevíme, ze které noci“

**ID:** `SYMBOL-6e79b3dd8075e6f9` · **Volání `testWidgets`:** ř. 610 · **Callback:** `611–618` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `server datum neposlal ⇒ zešedlé „nevíme, ze které noci"`

**Příprava:** Badge v [`main.@group:4.app`](#symbol-d93c93f072fb6b62) s výsledkem z [`main.@group:4.json`](#symbol-82c1df583ffe3185) bez data (`date: null`).

**Požadovaný assert contract:** Klíč `morning-strain-zesedle` je jednou a text `Nevíme, ze které noci data jsou` jednou.

**Meze:** Nadpis a jeho barva se nekontrolují. Vazba: [CALC-OURA-MOBILE-FRESHNESS](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-freshness), [CALC-DASH-COLOR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-f8894c9f72f39b8f"></a>
#### 3.18 Neznámé skóre: žádné „0/100“ (neznámo není 0)

**ID:** `SYMBOL-f8894c9f72f39b8f` · **Volání `testWidgets`:** ř. 621 · **Callback:** `622–628` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `⭐ neznámé skóre ⇒ žádné „0/100" (neznámo ≠ 0)`

**Příprava:** Badge v [`main.@group:4.app`](#symbol-d93c93f072fb6b62) s výsledkem z [`main.@group:4.json`](#symbol-82c1df583ffe3185) se skóre `null`.

**Požadovaný assert contract:** Žádný text neobsahuje `0/100` ani `Ranní predikce`.

**Meze:** Případ vyžaduje víc než název: badge se při neznámém skóre neukáže vůbec. Vazba: [CALC-OURA-MOBILE-UNKNOWN](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-unknown), [CALC-DASH-COLOR](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-c69543f8d2f55047"></a>
#### 3.19 Chybějící složka je vidět

**ID:** `SYMBOL-c69543f8d2f55047` · **Volání `testWidgets`:** ř. 634 · **Callback:** `634–643` · **Skupina:** [`main.@group:4`](#symbol-5948c62085adaa5a) · **Původní název:** `⭐ chybějící složka je vidět`

**Příprava:** Badge v [`main.@group:4.app`](#symbol-d93c93f072fb6b62) s výsledkem z [`main.@group:4.json`](#symbol-82c1df583ffe3185) s neznámou složkou `temperature`.

**Požadovaný assert contract:** Text `Chybí: teplota` je jednou.

**Meze:** Komentář ř. 630–633 odkazuje pro víc chybějících složek na jiný testový modul (`v4_20_rozhodnuti_2026_09_26_test.dart`, nečten); zde jen jediná složka. Vazba: [CALC-OURA-MOBILE-UNKNOWN](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-unknown), [CALC-DASH-COLOR](../../medicina/zobrazeni-prehledu.md).

### Vlastní pomocné definice a registrace

<a id="symbol-fad7185040268696"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-fad7185040268696` · **Umístění:** `41` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` (mocktail). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-74943039847c3255), [`main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc).

<a id="symbol-aa4697c4dd5b59ba"></a>
#### `_MockMealEventRepository`

**ID:** `SYMBOL-aa4697c4dd5b59ba` · **Umístění:** `43` · **Role:** atrapa nebo třída na oko

Mock `MealEventRepository` (mocktail). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-74943039847c3255), [`main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc).

<a id="symbol-2b1129f56dc4c1ce"></a>
#### `_MockConnectivityService`

**ID:** `SYMBOL-2b1129f56dc4c1ce` · **Umístění:** `45` · **Role:** atrapa nebo třída na oko

Mock `ConnectivityService` (mocktail). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-74943039847c3255), [`main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc).

<a id="symbol-ff1b91a7bff147e6"></a>
#### `_MockGlucoseReadingDao`

**ID:** `SYMBOL-ff1b91a7bff147e6` · **Umístění:** `47` · **Role:** atrapa nebo třída na oko

Mock `GlucoseReadingDao` (mocktail). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-74943039847c3255), [`main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc).

<a id="symbol-905ad139a2aff515"></a>
#### `_MockInsulinDoseDao`

**ID:** `SYMBOL-905ad139a2aff515` · **Umístění:** `49` · **Role:** atrapa nebo třída na oko

Mock `InsulinDoseDao` (mocktail). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-74943039847c3255), [`main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc).

<a id="symbol-2afeeb95dfd00e2f"></a>
#### `_offlineDio`

**ID:** `SYMBOL-2afeeb95dfd00e2f` · **Umístění:** `51–64` · **Role:** pomocná definice

Doc komentář na ř. 51, deklarace na ř. 52: `Dio` s interceptorem, který požadavky hned odmítá odpovědí se stavem 404. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používá ho helper [`main.@group:3.createBloc`](#symbol-5ab0efabb1ffecc3).

<a id="symbol-2c77c0f216beffa8"></a>
#### `_dose`

**ID:** `SYMBOL-2c77c0f216beffa8` · **Umístění:** `66–85` · **Role:** pomocná definice

Sestaví `InsulinDoseRow` rychlého inzulinu NovoRapid ze zdroje `novopen6` s časem 26. 9. 2026 7:30, zadanou dávkou v U a příznakem `isPrime` (prostřik má `localId` 1, dávka 2). Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 3.1, 3.2).

<a id="symbol-01a3521ed85833ed"></a>
#### `_reading`

**ID:** `SYMBOL-01a3521ed85833ed` · **Umístění:** `87–100` · **Role:** pomocná definice

Sestaví `GlucoseReadingRow` se zadanou hodnotou v mmol/l a zdrojem, s časem `DateTime.now()` minus `minutesAgo` minut a bez kalibrace. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:3`](#symbol-74943039847c3255).

<a id="symbol-52ed90f3c64aae74"></a>
#### `_kodBezKomentaru`

**ID:** `SYMBOL-52ed90f3c64aae74` · **Umístění:** `102–107` · **Role:** pomocná definice

Doc komentář na ř. 102–103, deklarace na ř. 104: načte soubor po řádcích, filtrem `where` vynechá řádky, které po odsazení začínají `//`, a zbytek spojí. Doc komentář mechanismus popisuje přesně (řádky, které jsou celé komentář); komentář za kódem na témže řádku a blokové komentáře v textu zůstanou, takže záměr „hlídat kód, ne zmínku v komentáři“ platí jen pro celé řádky komentářů (mez případů 3.3, 3.5 a 3.6). Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 3.3, 3.5, 3.6).

<a id="symbol-3956a2435ed09f3c"></a>
#### `main`

**ID:** `SYMBOL-3956a2435ed09f3c` · **Umístění:** `112–645` · **Zmrazený rozsah (historie):** `112–643` · **Role:** registrační kořen

Registrační kořen: zajistí testovací vazbu. Lokální `void main()` registruje 4 skupiny a 3 případy na nejvyšší úrovni; volajícím je testovací framework. Hlavička souboru (ř. 6–7) tvrdí, že je u každého testu uveden důvod, proč by na kódu před V4-D spadl; 8 z 19 případů ho nemá (3.5, 3.9, 3.11, 3.13, 3.14, 3.16, 3.17, 3.19), platí kód (FIND-D3-1991).

<a id="symbol-18dcca3f1a165ca7"></a>
#### `main.@group:1`

**ID:** `SYMBOL-18dcca3f1a165ca7` · **Volání:** ř. 119 · **Umístění:** `119–214` · **Zmrazený rozsah (historie):** `119–213` · **Role:** registrační kořen

Skupina `M38 prostřik na hlavní obrazovce` registruje 3 případy (č. 3.1, 3.2, 3.3) a definuje lokální funkci [`main.@group:1.app`](#symbol-f85b8432a831bc1d).

<a id="symbol-f85b8432a831bc1d"></a>
#### `main.@group:1.app`

**ID:** `SYMBOL-f85b8432a831bc1d` · **Umístění:** `120–125` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-18dcca3f1a165ca7)

Lokální funkce skupiny: obalí widget do `Scaffold` v `MaterialApp` s českým locale. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 3.1).

<a id="symbol-48a32b816fca651e"></a>
#### `main.@group:1.@testWidgets:1.ikona`

**ID:** `SYMBOL-48a32b816fca651e` · **Umístění:** `155–160` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:1.@testWidgets:1`](#symbol-64360523db946b00)

Lokální funkce případu 3.1: najde ikonu `Icons.vaccines_outlined` uvnitř řádku se zadaným klíčem a vrátí widget `Icon`; volá se na ř. 161–162.

<a id="symbol-0ab762e7a2d4dd58"></a>
#### `main.@group:2`

**ID:** `SYMBOL-0ab762e7a2d4dd58` · **Volání:** ř. 219 · **Umístění:** `219–234` · **Role:** registrační kořen

Skupina `M39 časy na ose grafu` registruje 2 případy (č. 3.4, 3.5).

<a id="symbol-74943039847c3255"></a>
#### `main.@group:3`

**ID:** `SYMBOL-74943039847c3255` · **Volání:** ř. 261 · **Umístění:** `261–396` · **Role:** registrační kořen

Skupina `M34 priorita po změně` registruje `setUp`, `tearDown` a 3 případy (č. 3.7, 3.8, 3.9) a definuje lokální funkce [`main.@group:3.createBloc`](#symbol-5ab0efabb1ffecc3), [`main.@group:3.startLoaded`](#symbol-b37f2cd6f5ae736d), [`main.@group:3.ulozDexcom`](#symbol-b1d41e6630b04c06). Skupina drží mocky a seznam `rows` (Libre `libre_api` 9,0 mmol/l teď, Dexcom `dexcom_share` 5,0 mmol/l před 3 min z [`_reading`](#symbol-01a3521ed85833ed)).

<a id="symbol-a61a1e0d7423dabc"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-a61a1e0d7423dabc` · **Volání:** ř. 273 · **Umístění:** `273–303` · **Role:** registrační kořen

Před každým případem skupiny nastaví předvolby priority `prefer` s `libre_linkup`, vytvoří mocky profilu, jídel, konektivity, DAO glykémie a DAO dávek a nastaví odpovědi: profil `null`, prázdná jídla, konektivita bez změn a online, glykémie ze seznamu `rows` skupiny, poslední bod jeho první řádek, dávky pro IOB i nedávné dávky prázdné.

<a id="symbol-af67f33cc7d48bed"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-af67f33cc7d48bed` · **Volání:** ř. 305 · **Umístění:** `305–311` · **Role:** registrační kořen

Po každém případu skupiny počká nejvýš 5 s na dokončení zpráv platformy; chybu nebo vypršení spolkne.

<a id="symbol-5ab0efabb1ffecc3"></a>
#### `main.@group:3.createBloc`

**ID:** `SYMBOL-5ab0efabb1ffecc3` · **Umístění:** `313–323` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-74943039847c3255)

Lokální funkce skupiny: sestaví `DashboardBloc` s mocky skupiny, mockovanou synchronizací a nastavením ze sdílených helperů testů (nečteny), skutečnou `LibreLinkUpService` a `Dio` z [`_offlineDio`](#symbol-2afeeb95dfd00e2f). Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 3.7, 3.8, 3.9).

<a id="symbol-b37f2cd6f5ae736d"></a>
#### `main.@group:3.startLoaded`

**ID:** `SYMBOL-b37f2cd6f5ae736d` · **Umístění:** `325–331` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-74943039847c3255)

Lokální funkce skupiny: připraví čekání (nejvýš 10 s) na první stav `DashboardStatus.loaded`, přidá událost `DashboardStarted` a vrátí toto čekání. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 3.7, 3.8, 3.9).

<a id="symbol-b1d41e6630b04c06"></a>
#### `main.@group:3.ulozDexcom`

**ID:** `SYMBOL-b1d41e6630b04c06` · **Umístění:** `333–339` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-74943039847c3255)

Lokální funkce skupiny: uloží do předvoleb `CgmSourcePreference` s režimem `prefer` a `preferredId` `dexcom_share`. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 3.7, 3.8).

<a id="symbol-5948c62085adaa5a"></a>
#### `main.@group:4`

**ID:** `SYMBOL-5948c62085adaa5a` · **Volání:** ř. 512 · **Umístění:** `512–644` · **Role:** registrační kořen

Skupina `INT10 ranní predikce z Oury` registruje 8 případů (č. 3.12, 3.13, 3.14, 3.15, 3.16, 3.17, 3.18, 3.19) a definuje lokální funkce [`main.@group:4.json`](#symbol-82c1df583ffe3185), [`main.@group:4.app`](#symbol-d93c93f072fb6b62). Čas skupiny `now` je 26. 9. 2026 8:15.

<a id="symbol-82c1df583ffe3185"></a>
#### `main.@group:4.json`

**ID:** `SYMBOL-82c1df583ffe3185` · **Umístění:** `515–535` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-5948c62085adaa5a)

Lokální funkce skupiny: mapa odpovědi ranní predikce s `available` = `true`, skóre (výchozí 18), nízkým rizikem, datem (výchozí 2026-09-26; při `null` klíč chybí), seznamem neznámých složek a složkami `temperature` (hodnota `null`, příspěvek 0) a `hrv` (42.5, příspěvek 3). Podle výskytu jména ve zdroji ho používá 8 z 19 případů modulu (č. 3.12, 3.13, 3.14, 3.15, 3.16, 3.17, 3.18, 3.19).

<a id="symbol-d93c93f072fb6b62"></a>
#### `main.@group:4.app`

**ID:** `SYMBOL-d93c93f072fb6b62` · **Umístění:** `537–542` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-5948c62085adaa5a)

Lokální funkce skupiny: vykreslí `MorningStrainBadgeView` se zadanými daty a `now` skupiny v českém `MaterialApp`. Podle výskytu jména ve zdroji ho používá 6 z 19 případů modulu (č. 3.14, 3.15, 3.16, 3.17, 3.18, 3.19).

<a id="symbol-a593dea3713a6b3b"></a>
#### `main.@group:4.@test:2.f`

**ID:** `SYMBOL-a593dea3713a6b3b` · **Umístění:** `567–568` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:4.@test:2`](#symbol-32ad64daf9463019)

Lokální funkce případu 3.13: vrátí `freshnessAt(now)` výsledku z [`main.@group:4.json`](#symbol-82c1df583ffe3185) se zadaným datem; volá se na ř. 569–572.

## Modul 4: `day1_empty_states_test.dart`

**Zdroj:** `mobile/test/presentation/day1_empty_states_test.dart`

Případy vykreslují sdílený prázdný stav [`Day1EmptyState`](../mobile/prazdny-stav-a-akce.md#symbol-392801cfe1098473) a stránky [`MealsCatalogPage`](../mobile/katalog-obrazovka.md#symbol-0a9a38bf27313489), [`QuickAddPage`](../mobile/rychle-pridani.md#symbol-ed0d51f282fab99b), [`FoodSearchPage`](../mobile/hledani-potravin.md#symbol-ceeb0e72cef5de0b) a [`SuppliesPage`](../mobile/zasoby-stranka.md#symbol-afc801a20dd1f24d) s prázdnými daty (drift databáze v paměti z [`_testDb`](#symbol-e490ca471cf65904), služby přes GetIt) a texty berou z lokalizace stránky přes [`_l10n`](#symbol-9e882e18c21c3927), ne natvrdo. Hlavička na ř. 1–17 cituje audit cesty prvního dne a výslovně uvádí, že se výpočtu dávky ani alarmů nic netýká.

### Dohledatelné test cases

<a id="symbol-0d537100fc9ac2af"></a>
#### 4.1 Prázdný stav ukáže nadpis, vysvětlení a primární i sekundární tlačítko

**ID:** `SYMBOL-0d537100fc9ac2af` · **Volání `testWidgets`:** ř. 130 · **Callback:** `130–156` · **Skupina:** [`main.@group:1`](#symbol-3db0591fd08e7f63) · **Původní název:** `ukáže nadpis, vysvětlení a OBĚ tlačítka`

**Příprava:** `Day1EmptyState` s ikonou, nadpisem `Katalog je prázdný`, textem `Přidejte si jídlo.`, primárním tlačítkem `Přidat` a sekundárním `Hledat`; každé zvýší vlastní čítač; obal [`_wrap`](#symbol-841e20939472a994).

**Požadovaný assert contract:** Nadpis i text jsou po jednom; po klepnutí na klíče `day1_empty_primary` a `day1_empty_secondary` je každý čítač 1.

**Meze:** Popisky tlačítek se textem nehledají, jen klíči. Vazba: prázdný stav je jen zobrazení bez výpočtu dávky či alarmu; případ ověřuje texty, klíče a tlačítka.

<a id="symbol-66f3c066df530237"></a>
#### 4.2 Bez akcí se tlačítka nevykreslí

**ID:** `SYMBOL-66f3c066df530237` · **Volání `testWidgets`:** ř. 158 · **Callback:** `159–168` · **Skupina:** [`main.@group:1`](#symbol-3db0591fd08e7f63) · **Původní název:** `bez akcí nevykreslí tlačítka (nemá co nabídnout)`

**Příprava:** `Day1EmptyState` jen s ikonou a nadpisem `Nic tu není` v [`_wrap`](#symbol-841e20939472a994).

**Požadovaný assert contract:** Nadpis je jednou; klíče `day1_empty_primary` ani `day1_empty_secondary` nejsou.

**Meze:** Varianta s jedinou akcí se nezkouší. Vazba: prázdný stav je jen zobrazení bez výpočtu dávky či alarmu; případ ověřuje texty, klíče a tlačítka.

<a id="symbol-fded802e8fd33ca2"></a>
#### 4.3 Prázdný katalog ukáže prázdný stav s nadpisem, vysvětlením a primárním i sekundárním tlačítkem

**ID:** `SYMBOL-fded802e8fd33ca2` · **Volání `testWidgets`:** ř. 187 · **Callback:** `188–200` · **Skupina:** [`main.@group:2`](#symbol-24ed02a22c3effec) · **Původní název:** `prázdný katalog nabídne „přidat vlastní" i „hledat v DB"`

**Příprava:** `MealsCatalogPage` v [`_wrap`](#symbol-841e20939472a994) nad prázdnou databází v paměti ze `setUp` skupiny; [`_pumpPage`](#symbol-c6ad0b3ef4ea19bf).

**Požadovaný assert contract:** Klíč `meals_catalog_empty` je jednou; texty `day1EmptyMealsTitle` a `day1EmptyMealsBody` z lokalizace stránky (přes [`_l10n`](#symbol-9e882e18c21c3927)) jsou po jednom a klíče `day1_empty_primary` i `day1_empty_secondary` po jednom.

**Meze:** Co tlačítka dělají a zda nesou popisky „přidat vlastní“ a „hledat v DB“ z názvu, se nekontroluje. Vazba: prázdný stav je jen zobrazení bez výpočtu dávky či alarmu; případ ověřuje texty, klíče a tlačítka.

<a id="symbol-9d46ca2ae05cfb6b"></a>
#### 4.4 „Nic nenalezeno“ po hledání se neplete s prázdným katalogem

**ID:** `SYMBOL-9d46ca2ae05cfb6b` · **Volání `testWidgets`:** ř. 202 · **Callback:** `203–223` · **Skupina:** [`main.@group:2`](#symbol-24ed02a22c3effec) · **Původní název:** `„nic nenalezeno" po hledání se NEplete s prázdným katalogem`

**Příprava:** Do databáze se vloží jídlo `Rohlík`; `MealsCatalogPage` v [`_wrap`](#symbol-841e20939472a994) a [`_pumpPage`](#symbol-c6ad0b3ef4ea19bf); potom text `zzzzz` do prvního pole `TextField` a znovu [`_pumpPage`](#symbol-c6ad0b3ef4ea19bf).

**Požadovaný assert contract:** Před hledáním klíč `meals_catalog_empty` není; po hledání je jednou, text `noMealsFound` je jednou a `day1EmptyMealsTitle` není (texty přes [`_l10n`](#symbol-9e882e18c21c3927)).

**Meze:** Jen jeden nevyhovující dotaz. Vazba: prázdný stav je jen zobrazení bez výpočtu dávky či alarmu; případ ověřuje texty, klíče a tlačítka.

<a id="symbol-390df0384f9a6263"></a>
#### 4.5 Rychlý zápis jídla s prázdným katalogem ukáže prázdný stav, ne hlášku o hledání

**ID:** `SYMBOL-390df0384f9a6263` · **Volání `testWidgets`:** ř. 250 · **Callback:** `251–262` · **Skupina:** [`main.@group:3`](#symbol-eded9d882553024a) · **Původní název:** `prázdný katalog místo lživého „Žádná jídla nenalezena"`

**Příprava:** `QuickAddPage` v [`_wrap`](#symbol-841e20939472a994) se službami ze `setUp` skupiny; [`_pumpPage`](#symbol-c6ad0b3ef4ea19bf).

**Požadovaný assert contract:** Klíč `quick_add_empty` je jednou, `day1EmptyMealsTitle` jednou, `noMealsFound` není a `day1_empty_primary` je jednou (texty přes [`_l10n`](#symbol-9e882e18c21c3927)).

**Meze:** Že `noMealsFound` je hláška „Žádná jídla nenalezena“, je jen v názvu; sekundární tlačítko se nekontroluje. Vazba: prázdný stav je jen zobrazení bez výpočtu dávky či alarmu; případ ověřuje texty, klíče a tlačítka.

<a id="symbol-3bd5310762ddb01c"></a>
#### 4.6 Hledání potravin bez dotazu ukáže nápovědu místo prázdné obrazovky

**ID:** `SYMBOL-3bd5310762ddb01c` · **Volání `testWidgets`:** ř. 275 · **Callback:** `276–284` · **Skupina:** [`main.@group:4`](#symbol-4696b5d42d620f2a) · **Původní název:** `bez dotazu a bez historie NENÍ prázdná bílá obrazovka`

**Příprava:** `FoodSearchPage` v [`_wrap`](#symbol-841e20939472a994) po vyprázdnění GetIt ze `setUp` skupiny; [`_pumpPage`](#symbol-c6ad0b3ef4ea19bf).

**Požadovaný assert contract:** Klíč `food_search_hint` je jednou a text `day1FoodSearchHint` (přes [`_l10n`](#symbol-9e882e18c21c3927)) jednou.

**Meze:** Historie hledání se výslovně nenastavuje; případ jen nic neregistruje. Vazba: prázdný stav je jen zobrazení bez výpočtu dávky či alarmu; případ ověřuje texty, klíče a tlačítka.

<a id="symbol-80a399c9cee2edc3"></a>
#### 4.7 Prázdné zásoby mají tlačítko přidání přímo na místě

**ID:** `SYMBOL-80a399c9cee2edc3` · **Volání `testWidgets`:** ř. 303 · **Callback:** `304–313` · **Skupina:** [`main.@group:5`](#symbol-b39d3cfc56632512) · **Původní název:** `prázdné zásoby mají tlačítko „Přidat zásobu" rovnou v místě`

**Příprava:** `SuppliesPage` v [`_wrap`](#symbol-841e20939472a994); mock repozitáře zásob ze `setUp` skupiny vrací prázdný seznam; [`_pumpPage`](#symbol-c6ad0b3ef4ea19bf).

**Požadovaný assert contract:** Klíč `supplies_empty` je jednou, text `supplyEmpty` (přes [`_l10n`](#symbol-9e882e18c21c3927)) jednou a klíč `day1_empty_primary` jednou.

**Meze:** Popisek „Přidat zásobu“ z názvu se nekontroluje. Vazba: prázdný stav je jen zobrazení bez výpočtu dávky či alarmu; případ ověřuje texty, klíče a tlačítka.

### Vlastní pomocné definice a registrace

<a id="symbol-a0fd91714de66f3f"></a>
#### `MockSuppliesRepository`

**ID:** `SYMBOL-a0fd91714de66f3f` · **Umístění:** `45` · **Role:** atrapa nebo třída na oko

Mock `SuppliesRepository` (mocktail). Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:5`](#symbol-b39d3cfc56632512), [`main.@group:5.@setUp:1`](#symbol-8bb716f32f3bd0da).

<a id="symbol-ae606c2283113eb3"></a>
#### `MockApiClient`

**ID:** `SYMBOL-ae606c2283113eb3` · **Umístění:** `47` · **Role:** atrapa nebo třída na oko

Mock `ApiClient` (mocktail). Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho helper [`_emptyStatsApiClient`](#symbol-bf2a6a3ad3b0e5d1).

<a id="symbol-bf2a6a3ad3b0e5d1"></a>
#### `_emptyStatsApiClient`

**ID:** `SYMBOL-bf2a6a3ad3b0e5d1` · **Umístění:** `49–71` · **Role:** pomocná definice

Doc komentář na ř. 49–54, deklarace na ř. 55: vytvoří [`MockApiClient`](#symbol-ae606c2283113eb3), jehož `dio` má interceptor, který požadavky hned vyřizuje odpovědí 200 s prázdným seznamem; podle komentáře tím odpadá hláška o neregistrovaném `ApiClient` a nevzniká spojení ani časovač. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@setUp:1`](#symbol-42de56ad13a8b533).

<a id="symbol-841e20939472a994"></a>
#### `_wrap`

**ID:** `SYMBOL-841e20939472a994` · **Umístění:** `73–78` · **Role:** pomocná definice

Obalí stránku do `MaterialApp` s českým locale. Podle výskytu jména ve zdroji ho používá všech 7 případů modulu.

<a id="symbol-9e882e18c21c3927"></a>
#### `_l10n`

**ID:** `SYMBOL-9e882e18c21c3927` · **Umístění:** `80–83` · **Role:** pomocná definice

Doc komentář na ř. 80–81, deklarace na ř. 82: vrátí `AppLocalizations` z elementu stránky zadaného typu, aby texty v asercích nebyly opsané natvrdo. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 4.3, 4.4, 4.5, 4.6, 4.7).

<a id="symbol-c6ad0b3ef4ea19bf"></a>
#### `_pumpPage`

**ID:** `SYMBOL-c6ad0b3ef4ea19bf` · **Umístění:** `85–92` · **Role:** pomocná definice

Doc komentář na ř. 85–87, deklarace na ř. 88: místo `pumpAndSettle` (blikající kurzor by ho podle komentáře nenechal doběhnout) vykreslí snímek bez posunu času a potom posune čas o 50 ms a ještě jednou o 50 ms. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 4.3, 4.4, 4.5, 4.6, 4.7).

<a id="symbol-e490ca471cf65904"></a>
#### `_testDb`

**ID:** `SYMBOL-e490ca471cf65904` · **Umístění:** `94–113` · **Role:** pomocná definice

Doc komentář na ř. 94–107, deklarace na ř. 108: `AppDatabase.forTesting` nad drift databází v paměti s `closeStreamsSynchronously: true`; komentář vysvětluje, že tím odpadá nulový časovač po odhlášení posledního posluchače, na který by widget test jinak padal. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2.@setUp:1`](#symbol-42de56ad13a8b533), [`main.@group:3.@setUp:1`](#symbol-2bacea815452a1ce).

<a id="symbol-d7cd0b1fddafbfe0"></a>
#### `main`

**ID:** `SYMBOL-d7cd0b1fddafbfe0` · **Umístění:** `115–315` · **Role:** registrační kořen

Registrační kořen: zajistí testovací vazbu, u automatizované vazby nastaví výchozí časový limit testu na 30 s a vypne varování drift o více databázích. Lokální `void main()` registruje 5 skupin; volajícím je testovací framework.

<a id="symbol-3db0591fd08e7f63"></a>
#### `main.@group:1`

**ID:** `SYMBOL-3db0591fd08e7f63` · **Volání:** ř. 129 · **Umístění:** `129–169` · **Role:** registrační kořen

Skupina `Day1EmptyState` registruje 2 případy (č. 4.1, 4.2).

<a id="symbol-24ed02a22c3effec"></a>
#### `main.@group:2`

**ID:** `SYMBOL-24ed02a22c3effec` · **Volání:** ř. 172 · **Umístění:** `172–224` · **Role:** registrační kořen

Skupina `Katalog jídel (nový účet = prázdný)` registruje `setUp`, `tearDown` a 2 případy (č. 4.3, 4.4).

<a id="symbol-42de56ad13a8b533"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-42de56ad13a8b533` · **Volání:** ř. 175 · **Umístění:** `175–180` · **Role:** registrační kořen

Před každým případem skupiny vytvoří databázi z [`_testDb`](#symbol-e490ca471cf65904), vyprázdní GetIt a zaregistruje databázi a klienta z [`_emptyStatsApiClient`](#symbol-bf2a6a3ad3b0e5d1).

<a id="symbol-345622ef8ee5db47"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-345622ef8ee5db47` · **Volání:** ř. 182 · **Umístění:** `182–185` · **Role:** registrační kořen

Po každém případu skupiny vyprázdní GetIt a zavře databázi.

<a id="symbol-eded9d882553024a"></a>
#### `main.@group:3`

**ID:** `SYMBOL-eded9d882553024a` · **Volání:** ř. 227 · **Umístění:** `227–263` · **Role:** registrační kořen

Skupina `Rychlý zápis jídla (FAB +)` registruje `setUp`, `tearDown` a 1 případ (č. 4.5).

<a id="symbol-2bacea815452a1ce"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-2bacea815452a1ce` · **Volání:** ř. 230 · **Umístění:** `230–243` · **Role:** registrační kořen

Před každým případem skupiny vytvoří databázi z [`_testDb`](#symbol-e490ca471cf65904), vyprázdní GetIt a zaregistruje databázi, mock synchronizace ze sdíleného helperu testů (nečten), `MealRepositoryImpl`, `MealEventRepositoryImpl` a `AccountScope` bez načtení předvoleb (komentář: `userId` pak vrací náhradní 1).

<a id="symbol-a56ab599c3e18dcc"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-a56ab599c3e18dcc` · **Volání:** ř. 245 · **Umístění:** `245–248` · **Role:** registrační kořen

Po každém případu skupiny vyprázdní GetIt a zavře databázi.

<a id="symbol-4696b5d42d620f2a"></a>
#### `main.@group:4`

**ID:** `SYMBOL-4696b5d42d620f2a` · **Volání:** ř. 266 · **Umístění:** `266–285` · **Role:** registrační kořen

Skupina `Hledání v databázi potravin` registruje `setUp`, `tearDown` a 1 případ (č. 4.6).

<a id="symbol-33308dc1b3690dc2"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-33308dc1b3690dc2` · **Volání:** ř. 267 · **Umístění:** `267–269` · **Role:** registrační kořen

Před každým případem skupiny vyprázdní GetIt.

<a id="symbol-f763894a9f496dea"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-f763894a9f496dea` · **Volání:** ř. 271 · **Umístění:** `271–273` · **Role:** registrační kořen

Po každém případu skupiny vyprázdní GetIt.

<a id="symbol-b39d3cfc56632512"></a>
#### `main.@group:5`

**ID:** `SYMBOL-b39d3cfc56632512` · **Volání:** ř. 288 · **Umístění:** `288–314` · **Role:** registrační kořen

Skupina `Zásoby` registruje `setUp`, `tearDown` a 1 případ (č. 4.7).

<a id="symbol-8bb716f32f3bd0da"></a>
#### `main.@group:5.@setUp:1`

**ID:** `SYMBOL-8bb716f32f3bd0da` · **Volání:** ř. 291 · **Umístění:** `291–297` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné mockované předvolby, vyprázdní GetIt, vytvoří [`MockSuppliesRepository`](#symbol-a0fd91714de66f3f) s prázdným seznamem z `list()` a zaregistruje ho.

<a id="symbol-21cbfd0077b429f2"></a>
#### `main.@group:5.@tearDown:1`

**ID:** `SYMBOL-21cbfd0077b429f2` · **Volání:** ř. 299 · **Umístění:** `299–301` · **Role:** registrační kořen

Po každém případu skupiny vyprázdní GetIt.

## Modul 5: `snackbar_akce_neprezije_obrazovku_test.dart`

**Zdroj:** `mobile/test/presentation/food/snackbar_akce_neprezije_obrazovku_test.dart`

Modul nevolá produkční kód: čte jako text soubory `.dart` pod adresářem `lib` (relativně k pracovnímu adresáři `mobile`, existenci hlídá [`_lib`](#symbol-7e9562a45a91257e)) a hledá bloky `SnackBarAction(`. Hlavička na ř. 1–30 popisuje skutečný pád z 10. 9. 2026 (akce SnackBaru sáhla na `context` zaniklé obrazovky), pravidlo `mounted` a záměrné omezení jen na `SnackBarAction`; tvrzení hlavičky o počtu akcí v aplikaci test nepočítá.

### Dohledatelné test cases

<a id="symbol-92c176074ae506a3"></a>
#### 5.1 V aplikaci vůbec existují akce SnackBaru (pojistka proti prázdnému seznamu)

**ID:** `SYMBOL-92c176074ae506a3` · **Volání `test`:** ř. 84 · **Callback:** `84–94` · **Skupina:** [`main.@group:1`](#symbol-5c5fe3e2770eb415) · **Původní název:** `⭐ nějaké SnackBarAction v aplikaci vůbec existují`

**Příprava:** [`_snackBarAkce`](#symbol-d748b0c2dc5273d1) nad adresářem `lib`.

**Požadovaný assert contract:** Seznam nalezených bloků není prázdný.

**Meze:** Počet bloků se nekontroluje; nalezen by byl i výskyt `SnackBarAction(` v komentáři nebo řetězci. Vazba: textová kontrola zdrojů aplikace bez výpočtu dávky, IOB či alarmu.

<a id="symbol-f1902e8e52c3267d"></a>
#### 5.2 Žádná akce SnackBaru nesahá na `context` bez `mounted`

**ID:** `SYMBOL-f1902e8e52c3267d` · **Volání `test`:** ř. 96 · **Callback:** `96–126` · **Skupina:** [`main.@group:1`](#symbol-5c5fe3e2770eb415) · **Původní název:** `` ⛔ žádná akce nesahá na `context` bez `mounted` ``

**Příprava:** Pro každý blok z [`_snackBarAkce`](#symbol-d748b0c2dc5273d1) odstraní komentáře přes [`_bezKomentaru`](#symbol-40aa67accde8a1ef); blok bez podřetězce `context` nebo s podřetězcem `mounted` projde, jinak se zapíše soubor, řádek a text zkrácený přes [`_jednaRadka`](#symbol-c7b8fb4392bd037f).

**Požadovaný assert contract:** Seznam provinilých bloků je prázdný.

**Meze:** Hledá se jen podřetězec: `mounted` kdekoli v bloku (i v řetězci nebo bez skutečné podmínky) blok omluví a `context` v řetězci nebo uvnitř jiného jména ho zachytí. Jiné asynchronní callbacky (`Future.delayed`, `Timer`, `then`) hlavička výslovně vynechává. Vazba: textová kontrola zdrojů aplikace bez výpočtu dávky, IOB či alarmu.

### Vlastní pomocné definice a registrace

<a id="symbol-7e9562a45a91257e"></a>
#### `_lib`

**ID:** `SYMBOL-7e9562a45a91257e` · **Umístění:** `35–45` · **Role:** pomocná definice

Doc komentář na ř. 35, deklarace na ř. 36: vrátí adresář `lib`; předtím aserce ověří, že existuje (jinak hláška, že se test spouští z adresáře `mobile`). Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`_snackBarAkce`](#symbol-d748b0c2dc5273d1).

<a id="symbol-d748b0c2dc5273d1"></a>
#### `_snackBarAkce`

**ID:** `SYMBOL-d748b0c2dc5273d1` · **Umístění:** `47–80` · **Role:** pomocná definice

Doc komentář na ř. 47, deklarace na ř. 48: projde rekurzivně soubory `.dart` z [`_lib`](#symbol-7e9562a45a91257e), v textu každého najde výskyty `SnackBarAction(` a od první závorky vezme blok po párovou závorku podle závorkové rovnováhy; vrací soubor, řádek a blok. Závorky v řetězcích a komentářích se počítají také. Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

<a id="symbol-af01ecb6ddc6e4eb"></a>
#### `main`

**ID:** `SYMBOL-af01ecb6ddc6e4eb` · **Umístění:** `82–128` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-5c5fe3e2770eb415"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5c5fe3e2770eb415` · **Volání:** ř. 83 · **Umístění:** `83–127` · **Role:** registrační kořen

Skupina `SnackBarAction × zaniklá obrazovka` registruje 2 případy (č. 5.1, 5.2).

<a id="symbol-40aa67accde8a1ef"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-40aa67accde8a1ef` · **Umístění:** `130–133` · **Role:** pomocná definice

Doc komentář na ř. 130, deklarace na ř. 131: nahradí blokové komentáře `/* … */` a vše od `//` do konce řádku mezerou. Řetězce zůstávají; `//` uvnitř řetězce (například v adrese URL) usekne i zbytek řádku. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 5.2).

<a id="symbol-c7b8fb4392bd037f"></a>
#### `_jednaRadka`

**ID:** `SYMBOL-c7b8fb4392bd037f` · **Umístění:** `135–140` · **Role:** pomocná definice

Sloučí bílé znaky do mezer a text delší než 160 znaků zkrátí na 160 znaků s výpustkou. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 5.2).

## Modul 6: `garmin_live_issue_test.dart`

**Zdroj:** `mobile/test/presentation/garmin/garmin_live_issue_test.dart`

Případy volají čisté funkce [`classifyGarminLiveError`](../mobile/garmin-prehled.md#symbol-d3bc3ab0a68d0a2c) a [`garminLiveIssueLabel`](../mobile/garmin-prehled.md#symbol-17a1329f2d388943) s výčtem [`GarminLiveIssue`](../mobile/garmin-prehled.md#symbol-602e1a1572d93644); chybové odpovědi serveru staví [`_http`](#symbol-3f1e32eb858f28f0) jako `DioException` pro cestu `/api/v1/garmin-ciq/latest`. Síť ani obrazovka se nepoužívají.

### Dohledatelné test cases

<a id="symbol-9f2705f0cc235bd8"></a>
#### 6.1 Stav 404 se zařadí jako neodeslaná data (`neverSent`)

**ID:** `SYMBOL-9f2705f0cc235bd8` · **Volání `test`:** ř. 25 · **Callback:** `25–27` · **Skupina:** [`main.@group:1`](#symbol-3e82740097f4c6f0) · **Původní název:** `404 = server o uživateli nemá ani jeden vzorek`

**Příprava:** [`_http`](#symbol-3f1e32eb858f28f0) se stavem 404.

**Požadovaný assert contract:** `classifyGarminLiveError` vrátí `GarminLiveIssue.neverSent`.

**Meze:** Co stav 404 na serveru znamená, je jen v názvu; server se nevolá. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-57c0003c5c433aae"></a>
#### 6.2 Stav 500 neznamená „hodinky nic neposlaly“

**ID:** `SYMBOL-57c0003c5c433aae` · **Volání `test`:** ř. 29 · **Callback:** `29–31` · **Skupina:** [`main.@group:1`](#symbol-3e82740097f4c6f0) · **Původní název:** `⛔ 500 NENÍ „hodinky nic neposlaly"`

**Příprava:** [`_http`](#symbol-3f1e32eb858f28f0) se stavem 500.

**Požadovaný assert contract:** `classifyGarminLiveError` vrátí `GarminLiveIssue.fetchFailed`.

**Meze:** Jiné stavy serverové chyby se nezkouší. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-0e5ffe8fe7f24a64"></a>
#### 6.3 Stav 401 (vypadlé přihlášení) také ne

**ID:** `SYMBOL-0e5ffe8fe7f24a64` · **Volání `test`:** ř. 33 · **Callback:** `33–35` · **Skupina:** [`main.@group:1`](#symbol-3e82740097f4c6f0) · **Původní název:** `⛔ 401 (vypadlé přihlášení) taky ne`

**Příprava:** [`_http`](#symbol-3f1e32eb858f28f0) se stavem 401.

**Požadovaný assert contract:** `classifyGarminLiveError` vrátí `GarminLiveIssue.fetchFailed`.

**Meze:** Jiné klientské stavy kromě 404 se nezkouší. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-4d7cd05f21cae4cd"></a>
#### 6.4 Výpadek sítě bez odpovědi: nevíme

**ID:** `SYMBOL-4d7cd05f21cae4cd` · **Volání `test`:** ř. 37 · **Callback:** `37–43` · **Skupina:** [`main.@group:1`](#symbol-3e82740097f4c6f0) · **Původní název:** `výpadek sítě bez odpovědi = nevíme`

**Příprava:** `DioException` typu `connectionError` bez odpovědi.

**Požadovaný assert contract:** `classifyGarminLiveError` vrátí `GarminLiveIssue.fetchFailed`.

**Meze:** Vypršení časového limitu se nezkouší. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-946fd594871b9ac1"></a>
#### 6.5 Libovolná jiná výjimka: nevíme

**ID:** `SYMBOL-946fd594871b9ac1` · **Volání `test`:** ř. 45 · **Callback:** `45–50` · **Skupina:** [`main.@group:1`](#symbol-3e82740097f4c6f0) · **Původní název:** `libovolná jiná výjimka = nevíme`

**Příprava:** Obecná `Exception` s textem `rozsypaný JSON`.

**Požadovaný assert contract:** `classifyGarminLiveError` vrátí `GarminLiveIssue.fetchFailed`.

**Meze:** Jen obecná `Exception`. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-a2912ee0501dcfa5"></a>
#### 6.6 Hláška pro neodeslaná data zmiňuje Garmin widget

**ID:** `SYMBOL-a2912ee0501dcfa5` · **Volání `test`:** ř. 54 · **Callback:** `54–59` · **Skupina:** [`main.@group:2`](#symbol-50580e629ae50d25) · **Původní název:** `404 pošle uživatele spustit widget`

**Příprava:** `garminLiveIssueLabel(GarminLiveIssue.neverSent)`.

**Požadovaný assert contract:** Text obsahuje `Garmin widget`.

**Meze:** Celá věta se nekontroluje. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-f742a921bb48ff42"></a>
#### 6.7 Selhané načtení nesvádí na widget

**ID:** `SYMBOL-f742a921bb48ff42` · **Volání `test`:** ř. 61 · **Callback:** `61–65` · **Skupina:** [`main.@group:2`](#symbol-50580e629ae50d25) · **Původní název:** `⛔ selhané načtení NESMÍ svádět na widget`

**Příprava:** `garminLiveIssueLabel(GarminLiveIssue.fetchFailed)`.

**Požadovaný assert contract:** Text obsahuje `načíst` a neobsahuje `widget`.

**Meze:** Hledá se jen `widget` malými písmeny; tvar s velkým písmenem by případ nezachytil. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-aade5cef06e207fe"></a>
#### 6.8 Věty pro neodeslaná data a pro selhané načtení se liší

**ID:** `SYMBOL-aade5cef06e207fe` · **Volání `test`:** ř. 67 · **Callback:** `67–72` · **Skupina:** [`main.@group:2`](#symbol-50580e629ae50d25) · **Původní název:** `⭐ obě věty se od sebe liší`

**Příprava:** `garminLiveIssueLabel` pro `fetchFailed` a pro `neverSent`.

**Požadovaný assert contract:** Věty si nejsou rovny.

**Meze:** Míra rozdílu se nekontroluje. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

<a id="symbol-eceaa6bfb626a63e"></a>
#### 6.9 Bez zjištěné příčiny zůstává původní věta

**ID:** `SYMBOL-eceaa6bfb626a63e` · **Volání `test`:** ř. 74 · **Callback:** `74–79` · **Skupina:** [`main.@group:2`](#symbol-50580e629ae50d25) · **Původní název:** `bez zjištěné příčiny se drží původní (nejčastější) věta`

**Příprava:** `garminLiveIssueLabel(null)`.

**Požadovaný assert contract:** Rovná se větě pro `GarminLiveIssue.neverSent`.

**Meze:** Že je to nejčastější věta, je jen v názvu. Vazba: klasifikace chyby načtení a text hlášky bez výpočtu.

### Vlastní pomocné definice a registrace

<a id="symbol-3f1e32eb858f28f0"></a>
#### `_http`

**ID:** `SYMBOL-3f1e32eb858f28f0` · **Umístění:** `6–21` · **Role:** pomocná definice

Doc komentář na ř. 6–13 je formálně připojený k této funkci, popisuje ale kartu „živě z hodinek“ a pravidlo pozitivní detekce; deklarace na ř. 14: vrátí `DioException` typu `badResponse` s odpovědí se zadaným stavem pro cestu `/api/v1/garmin-ciq/latest`. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 6.1, 6.2, 6.3).

<a id="symbol-e5673c2628757241"></a>
#### `main`

**ID:** `SYMBOL-e5673c2628757241` · **Umístění:** `23–81` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-3e82740097f4c6f0"></a>
#### `main.@group:1`

**ID:** `SYMBOL-3e82740097f4c6f0` · **Volání:** ř. 24 · **Umístění:** `24–51` · **Role:** registrační kořen

Skupina `classifyGarminLiveError` registruje 5 případů (č. 6.1, 6.2, 6.3, 6.4, 6.5).

<a id="symbol-50580e629ae50d25"></a>
#### `main.@group:2`

**ID:** `SYMBOL-50580e629ae50d25` · **Volání:** ř. 53 · **Umístění:** `53–80` · **Role:** registrační kořen

Skupina `garminLiveIssueLabel` registruje 4 případy (č. 6.6, 6.7, 6.8, 6.9).

## Modul 7: `garmin_pair_page_test.dart`

**Zdroj:** `mobile/test/presentation/garmin/garmin_pair_page_test.dart`

Případy vykreslují [`GarminPairPage`](../mobile/garmin-parovani-stranka.md#symbol-9db2cab9b8e56400) s mockem [`GarminPairApiClient`](../mobile/garmin-parovani-api-klient.md#symbol-f5ed3929e407b3ce) ([`MockGarminPairApi`](#symbol-a0c67dbf03ad4b72)) a hodinami vracejícími pevný čas 27. 8. 2026 10:00 přes lokální funkci [`main.pumpPage`](#symbol-6de08b5ec55b7866); kód zadávají přes [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d). Odpověď lookupu staví [`_lookup`](#symbol-43c00f58b5fd57c7) jako [`GarminPairLookup`](../mobile/garmin-parovani-api-klient.md#symbol-d9ae0962a12a8d56), chyby serveru [`_http`](#symbol-ba554cd5cb59d33c). Doc komentář na ř. 10–28, formálně připojený k [`MockGarminPairApi`](#symbol-a0c67dbf03ad4b72), vyjmenovává hlídané vlastnosti obrazovky. Síť se nepoužívá; kódy a `pairing_id` jsou syntetické.

### Dohledatelné test cases

<a id="symbol-fba287fa356bd97b"></a>
#### 7.1 Pole doplní pomlčku a převede kód na velká písmena

**ID:** `SYMBOL-fba287fa356bd97b` · **Volání `testWidgets`:** ř. 111 · **Callback:** `112–122` · **Původní název:** `pole doplní pomlčku a převede na velká písmena`

**Příprava:** [`main.pumpPage`](#symbol-6de08b5ec55b7866); do pole `TextField` text `k7m4p2xq`.

**Požadovaný assert contract:** Text řadiče pole je `K7M4-P2XQ`.

**Meze:** Jen jeden vstup. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-882e3e3db10a459f"></a>
#### 7.2 Vložený kód s pomlčkou nezíská další pomlčku

**ID:** `SYMBOL-882e3e3db10a459f` · **Volání `testWidgets`:** ř. 124 · **Callback:** `125–135` · **Původní název:** `vložení kódu i s pomlčkou funguje (nesečtou se dvě)`

**Příprava:** [`main.pumpPage`](#symbol-6de08b5ec55b7866); do pole text `K7M4-P2XQ`.

**Požadovaný assert contract:** Text řadiče pole je `K7M4-P2XQ`.

**Meze:** Jen tento tvar vložení. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-663c4ae0998c24c3"></a>
#### 7.3 Matoucí znaky 0, O, 1, I a L se do pole nedostanou

**ID:** `SYMBOL-663c4ae0998c24c3` · **Volání `testWidgets`:** ř. 137 · **Callback:** `138–150` · **Původní název:** `matoucí znaky (0 O 1 I L) se do pole vůbec nedostanou`

**Příprava:** [`main.pumpPage`](#symbol-6de08b5ec55b7866); do pole text `K0O1ILM4P2XQ`.

**Požadovaný assert contract:** Text řadiče pole je `KM4P-2XQ`.

**Meze:** Že jde o abecedu serveru `CODE_ALPHABET` a že pole nedá hlášku, je jen v komentáři; hláška se nekontroluje. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-42386c84c4f0f3eb"></a>
#### 7.4 Neúplný kód se na server neposílá

**ID:** `SYMBOL-42386c84c4f0f3eb` · **Volání `testWidgets`:** ř. 152 · **Callback:** `153–164` · **Původní název:** `neúplný kód se na server neposílá (rozpočet je 5 pokusů)`

**Příprava:** [`main.pumpPage`](#symbol-6de08b5ec55b7866); do pole text `K7M4` a klepnutí na `Spárovat`.

**Požadovaný assert contract:** `lookupPairCode` se nezavolá.

**Meze:** Že je tlačítko zakázané, je jen v komentáři; rozpočet 5 pokusů z názvu se nekontroluje. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-33423eab940134d6"></a>
#### 7.5 Úspěšný lookup ukáže potvrzovací dialog s modelem a potvrzení pošle až po klepnutí

**ID:** `SYMBOL-33423eab940134d6` · **Volání `testWidgets`:** ř. 168 · **Callback:** `169–202` · **Původní název:** `úspěšný lookup VŽDY ukáže potvrzovací dialog s modelem`

**Příprava:** `lookupPairCode` vrátí [`_lookup`](#symbol-43c00f58b5fd57c7) s modelem `venusq2`; [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`; potom klepnutí na tlačítko `Spárovat` v dialogu.

**Požadovaný assert contract:** Před potvrzením je dialog `Spárovat hodinky?` jednou, text obsahující `Venu Sq 2` jednou a věta `Hodinky získají přístup k vašim údajům o glykémii a inzulinu.` jednou; `lookupPairCode('K7M4P2XQ')` je volán právě jednou a `confirmPairCode` zatím vůbec. Po klepnutí je `confirmPairCode('K7M4P2XQ', '3f2a')` volán právě jednou, dialog zmizel, text obsahující `Venu Sq 2 — potvrzeno` je jednou a pole je prázdné.

**Meze:** „Vždy“ z názvu dokládá jen tento úspěšný lookup; převod `venusq2` na `Venu Sq 2` patří produkční mapě názvů. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-429e782971f54e29"></a>
#### 7.6 Neznámý model se ukáže v surovém tvaru, ne jako „neznámé zařízení“

**ID:** `SYMBOL-429e782971f54e29` · **Volání `testWidgets`:** ř. 204 · **Callback:** `205–219` · **Původní název:** `neznámý model se ukáže SYROVĚ, ne jako „neznámé zařízení"`

**Příprava:** `lookupPairCode` vrátí [`_lookup`](#symbol-43c00f58b5fd57c7) s číslem dílu `006-B9999-00`; [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`.

**Požadovaný assert contract:** Text obsahující `006-B9999-00` je jednou a text obsahující `neznámé zařízení` není.

**Meze:** Komentář uvádí, že známé číslo dílu Venu Sq 2 má od 30. 9. název; to se zde nezkouší. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-6802833b032f9368"></a>
#### 7.7 Chybějící model dialog nepřeskočí, ale varuje

**ID:** `SYMBOL-6802833b032f9368` · **Volání `testWidgets`:** ř. 221 · **Callback:** `222–233` · **Původní název:** `chybějící model dialog nepřejde mlčky, ale varuje`

**Příprava:** `lookupPairCode` vrátí [`_lookup`](#symbol-43c00f58b5fd57c7) s modelem `null`; [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`.

**Požadovaný assert contract:** Dialog `Spárovat hodinky?` je jednou a texty obsahující `hodinky model neuvedly` a `nejde ověřit, čí jsou` po jednom.

**Meze:** Co se stane po potvrzení, se nezkouší. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-e959ed9aafab561a"></a>
#### 7.8 „Zrušit“ v dialogu nezavolá potvrzení párování

**ID:** `SYMBOL-e959ed9aafab561a` · **Volání `testWidgets`:** ř. 246 · **Callback:** `246–260` · **Původní název:** `⭐ „Zrušit" v dialogu NEZAVOLÁ pair-confirm`

**Příprava:** `lookupPairCode` vrátí [`_lookup`](#symbol-43c00f58b5fd57c7); [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`; klepnutí na `Zrušit` v dialogu.

**Požadovaný assert contract:** `confirmPairCode` se nezavolá a `lookupPairCode('K7M4P2XQ')` je volán právě jednou.

**Meze:** Server se nevolá; že se na serveru nic nesváže, dokládá jen nevolání mocku. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-679325aab451512d"></a>
#### 7.9 Zrušení klidně řekne, že se nic nestalo

**ID:** `SYMBOL-679325aab451512d` · **Volání `testWidgets`:** ř. 262 · **Callback:** `262–286` · **Původní název:** `zrušení řekne klidně, že se nic nestalo`

**Příprava:** `lookupPairCode` vrátí [`_lookup`](#symbol-43c00f58b5fd57c7); [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`; klepnutí na `Zrušit` v dialogu.

**Požadovaný assert contract:** Věta `Párování jste zrušili. Kód se nepoužil a hodinky zůstávají nepřipojené.` je jednou; texty obsahující `kód už server přijal`, `odpojte je` a `potvrzeno` nejsou; tlačítko `Spárovat` je jednou.

**Meze:** Že lze hned párovat znovu, dokládá jen přítomnost tlačítka. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-4c42f5e3876a6d50"></a>
#### 7.10 Kód vypršelý mezi dialogem a potvrzením má vlastní hlášku

**ID:** `SYMBOL-4c42f5e3876a6d50` · **Volání `testWidgets`:** ř. 288 · **Callback:** `289–316` · **Původní název:** `kód vypršelý mezi dialogem a potvrzením má vlastní hlášku`

**Příprava:** `lookupPairCode` vrátí [`_lookup`](#symbol-43c00f58b5fd57c7); `confirmPairCode` vyhodí [`_http`](#symbol-ba554cd5cb59d33c) se stavem 400 a `detail` `invalid_code` na cestě potvrzení; [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`; klepnutí na `Spárovat` v dialogu.

**Požadovaný assert contract:** Věta `Kód mezitím vypršel. Nechte si na hodinkách zobrazit nový.` je jednou; texty obsahující `potvrzeno` a `invalid_code` nejsou a výjimka widgetu není.

**Meze:** Skutečné vypršení času se nesimuluje; jde jen o odpověď 400 z potvrzení. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-44c99762a1ce84bb"></a>
#### 7.11 Lookup 400 `invalid_code` dá českou větu, ne strojový kód

**ID:** `SYMBOL-44c99762a1ce84bb` · **Volání `testWidgets`:** ř. 320 · **Callback:** `320–338` · **Původní název:** `400 invalid_code → česká věta, ne strojový kód`

**Příprava:** `lookupPairCode` vyhodí [`_http`](#symbol-ba554cd5cb59d33c) se stavem 400 a `detail` `invalid_code`; [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`.

**Požadovaný assert contract:** Věta `Kód neplatí nebo vypršel. Nechte si na hodinkách zobrazit nový.` je jednou, text obsahující `invalid_code` není a výjimka widgetu není.

**Meze:** Jiné hodnoty `detail` se nezkouší. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-a8b33c5a8a112994"></a>
#### 7.12 Stav 429: „Příliš mnoho pokusů“ a obrazovka nespadne

**ID:** `SYMBOL-a8b33c5a8a112994` · **Volání `testWidgets`:** ř. 340 · **Callback:** `341–357` · **Původní název:** `429 → „Příliš mnoho pokusů" a obrazovka nespadne`

**Příprava:** `lookupPairCode` vyhodí [`_http`](#symbol-ba554cd5cb59d33c) se stavem 429 a `detail` `too_many_attempts`; [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`.

**Požadovaný assert contract:** Věta `Příliš mnoho pokusů, zkuste to za chvíli.` je jednou, tlačítko `Spárovat` jednou a výjimka widgetu není.

**Meze:** Čekání před dalším pokusem se nekontroluje. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-7eb5f53f8e34b235"></a>
#### 7.13 Offline se ukáže česky

**ID:** `SYMBOL-7eb5f53f8e34b235` · **Volání `testWidgets`:** ř. 359 · **Callback:** `359–377` · **Původní název:** `offline se ukáže česky (ne DioException v UI)`

**Příprava:** `lookupPairCode` vyhodí `DioException` typu `connectionError`; [`main.pumpPage`](#symbol-6de08b5ec55b7866) a [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d) s kódem `K7M4P2XQ`.

**Požadovaný assert contract:** Věta `Nejste připojeni k serveru. Zkontrolujte internet a zkuste to znovu.` je jednou.

**Meze:** Že v obrazovce není text `DioException` z názvu, se výslovně nehledá. Vazba: [CALC-GARMIN-MOBILE-CLAIM-GATE](../../technika/garmin-parovani-mobil.md#claim-gate).

<a id="symbol-4bbe11eb0f68cc70"></a>
#### 7.14 Návod říká postup i pětiminutovou platnost kódu

**ID:** `SYMBOL-4bbe11eb0f68cc70` · **Volání `testWidgets`:** ř. 381 · **Callback:** `381–400` · **Původní název:** `návod říká postup i pětiminutovou platnost`

**Příprava:** [`main.pumpPage`](#symbol-6de08b5ec55b7866).

**Požadovaný assert contract:** Texty `Na hodinkách otevřete widget GlucoBite.` a `Na displeji se zobrazí osmiznakový kód.` jsou po jednom; texty obsahující `Opište ho sem` a `Kód platí 5 minut` po jednom. Text obsahující `aplikace GlucoBite` ani `aplikaci GlucoBite` na obrazovce není a text obsahující `widget GlucoBite v hodinkách` je jednou.

**Meze:** Skutečná platnost kódu se neměří. Vazba: formátování kódu a stavy obrazovky párování bez výpočtu dávky, IOB či alarmu.

<a id="symbol-d7f746dd37c2d054"></a>
#### 7.15 Návod přizná, že aplikaci do hodinek nejde stáhnout

**ID:** `SYMBOL-d7f746dd37c2d054` · **Volání `testWidgets`:** ř. 407 · **Callback:** `408–418` · **Původní název:** `⭐ návod přizná, že widget do hodinek nejde stáhnout`

**Příprava:** [`main.pumpPage`](#symbol-6de08b5ec55b7866).

**Požadovaný assert contract:** Texty obsahující `NENÍ v obchodě Connect IQ` a `funguje i bez` jsou po jednom.

**Meze:** Komentář uvádí, že případ smí zmizet až s publikací widgetu; stav obchodu se neověřuje. Vazba: formátování kódu a stavy obrazovky párování bez výpočtu dávky, IOB či alarmu.

<a id="symbol-f3c89498a208c6cb"></a>
#### 7.16 Odpojení zařízení se ptá a varuje před následkem

**ID:** `SYMBOL-f3c89498a208c6cb` · **Volání `testWidgets`:** ř. 422 · **Callback:** `423–461` · **Původní název:** `odpojení zařízení se ptá a varuje před následkem`

**Příprava:** `listDevices` vrátí zařízení 7 (`garmin_ciq`, model `venusq2`, poslední kontakt před 4 min) a `revokeDevice(7)` uspěje; [`main.pumpPage`](#symbol-6de08b5ec55b7866); klepnutí na `Odpojit`, potom `listDevices` vrátí prázdný seznam a klepnutí na poslední tlačítko `Odpojit` v potvrzení.

**Požadovaný assert contract:** Před odpojením je text `Garmin Venu Sq 2` jednou a `Naposledy se ozvalo před 4 min` jednou; potvrzení obsahuje text `přestanou posílat data`; po potvrzení je `revokeDevice(7)` volán právě jednou a věta `Zatím nejsou spárované žádné hodinky.` je jednou.

**Meze:** Že seznam a dialog sdílejí mapu názvů, je jen v komentáři. Vazba: [CALC-GARMIN-MOBILE-DEVICE-ACTIVE](../../technika/garmin-parovani-mobil.md#device-active), [CALC-GARMIN-MOBILE-LAST-CONTACT](../../technika/garmin-parovani-mobil.md#last-contact).

### Vlastní pomocné definice a registrace

<a id="symbol-a0c67dbf03ad4b72"></a>
#### `MockGarminPairApi`

**ID:** `SYMBOL-a0c67dbf03ad4b72` · **Umístění:** `10–29` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 10–28 popisuje obrazovku „Připojit hodinky“ a výčet hlídaných vlastností; deklarace na ř. 29: mock [`GarminPairApiClient`](../mobile/garmin-parovani-api-klient.md#symbol-f5ed3929e407b3ce) (mocktail). Podle výskytu jména ve zdroji ho žádný z 16 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-9ce0d8fe36bff4c5), [`main.@setUp:1`](#symbol-4d6e0081410ceff0).

<a id="symbol-43c00f58b5fd57c7"></a>
#### `_lookup`

**ID:** `SYMBOL-43c00f58b5fd57c7` · **Umístění:** `34–40` · **Role:** pomocná definice

Doc komentář na ř. 34–35, deklarace na ř. 36: vrátí `GarminPairLookup` se zadaným modelem (výchozí `venusq2`), platností 248 s a syntetickým `pairingId`. Podle výskytu jména ve zdroji ho používá 6 z 16 případů modulu (č. 7.5, 7.6, 7.7, 7.8, 7.9, 7.10).

<a id="symbol-ba554cd5cb59d33c"></a>
#### `_http`

**ID:** `SYMBOL-ba554cd5cb59d33c` · **Umístění:** `42–55` · **Role:** pomocná definice

Doc komentář na ř. 42, deklarace na ř. 43: vrátí `DioException` typu `badResponse` se zadaným stavem, tělem a cestou (výchozí `/api/v1/garmin-ciq/pair-lookup`). Podle výskytu jména ve zdroji ho používají 3 z 16 případů modulu (č. 7.10, 7.11, 7.12).

<a id="symbol-9ce0d8fe36bff4c5"></a>
#### `main`

**ID:** `SYMBOL-9ce0d8fe36bff4c5` · **Umístění:** `57–462` · **Role:** registrační kořen

Registrační kořen s proměnnými `api` a `now`; zajistí testovací vazbu. Lokální `void main()` registruje `setUp` a 16 případů na nejvyšší úrovni a definuje lokální funkce [`main.pumpPage`](#symbol-6de08b5ec55b7866), [`main.enterAndSubmit`](#symbol-c7f3e2568b18463d); volajícím je testovací framework.

<a id="symbol-4d6e0081410ceff0"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-4d6e0081410ceff0` · **Volání:** ř. 63 · **Umístění:** `63–73` · **Role:** registrační kořen

Před každým případem vytvoří [`MockGarminPairApi`](#symbol-a0c67dbf03ad4b72), nastaví `now` na pevný čas `_t0` a výchozí odpovědi: prázdný seznam zařízení a úspěšné potvrzení s modelem `venusq2`.

<a id="symbol-6de08b5ec55b7866"></a>
#### `main.pumpPage`

**ID:** `SYMBOL-6de08b5ec55b7866` · **Umístění:** `75–96` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-9ce0d8fe36bff4c5)

Lokální funkce `main`: nastaví plátno 1200 × 2600 s poměrem 2.0 (návrat přes úklid `addTearDown`), vykreslí `GarminPairPage` s mockem a hodinami vracejícími `now` v `MaterialApp` s českou lokalizací (`locale` `cs`, delegáti a podporované jazyky z `AppLocalizations`; texty návodu jsou v lokalizaci) a dokreslí snímek. Podle výskytu jména ve zdroji ho používá všech 16 případů modulu.

<a id="symbol-c7f3e2568b18463d"></a>
#### `main.enterAndSubmit`

**ID:** `SYMBOL-c7f3e2568b18463d` · **Umístění:** `99–107` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-9ce0d8fe36bff4c5)

Lokální funkce `main` (doc komentář na ř. 98 leží mimo rozsah): zapíše kód do pole, posune tlačítko `Spárovat` do viditelné části, počká na ustálení a klepne na něj. Podle výskytu jména ve zdroji ho používá 9 z 16 případů modulu (č. 7.5, 7.6, 7.7, 7.8, 7.9, 7.10, 7.11, 7.12, 7.13).

## Modul 8: `garmin_setup_page_test.dart`

**Zdroj:** `mobile/test/presentation/garmin/garmin_setup_page_test.dart`

Případy vykreslují [`GarminSetupPage`](../mobile/health-connect-nastaveni.md#symbol-83ef4dcebb7e660c) s mockem [`HealthConnectService`](../mobile/health-connect-sluzba.md#symbol-8a82c750e63b6577) ([`MockHealthConnect`](#symbol-2ec10456618e49fd)) přes lokální funkci [`main.pumpPage`](#symbol-313a3fae860c1a72); otevření odkazu nahrazuje předaný callback `openUrl`. Doc komentář na ř. 8–25, formálně připojený k [`MockHealthConnect`](#symbol-2ec10456618e49fd), vymezuje rozsah: tlačítko instalace Health Connectu a nekonečné kolečko; chování oprávnění se tu záměrně netestuje (na téže obrazovce ho hlídá modul 9 této stránky). Na widgety se čeká přes [`main.pumpUntilFound`](#symbol-df814f45d9d633f2) s limitem, ne pevnou pauzou.

### Dohledatelné test cases

<a id="symbol-bcb3efd1049cef7e"></a>
#### 8.1 „Nainstalovat Health Connect“ otevře stránku v Obchodu Play

**ID:** `SYMBOL-bcb3efd1049cef7e` · **Volání `testWidgets`:** ř. 85 · **Callback:** `86–102` · **Původní název:** `⭐ „Nainstalovat Health Connect" otevře stránku v Obchodu Play`

**Příprava:** `openUrl` uloží adresu a vrátí `true`; [`main.pumpPage`](#symbol-313a3fae860c1a72) a [`main.tapInstall`](#symbol-86a908d13c9b36b1) (Health Connect podle `setUp` chybí).

**Požadovaný assert contract:** Adresa není `null`, její text se rovná `kHealthConnectPlayStoreUrl` a parametr `id` je `com.google.android.apps.healthdata`.

**Meze:** Obchod Play se neotevírá; otevření dělá jen callback testu. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-bbbf78bb96541239"></a>
#### 8.2 Neúspěšné otevření Obchodu Play neskončí tichem

**ID:** `SYMBOL-bbbf78bb96541239` · **Volání `testWidgets`:** ř. 104 · **Callback:** `105–114` · **Původní název:** `⛔ neúspěšné otevření Obchodu Play NESMÍ skončit tichem`

**Příprava:** `openUrl` vrátí `false`; [`main.pumpPage`](#symbol-313a3fae860c1a72) a [`main.tapInstall`](#symbol-86a908d13c9b36b1).

**Požadovaný assert contract:** [`main.pumpUntilFound`](#symbol-df814f45d9d633f2) dočká text obsahující `Obchod Play se nepodařilo otevřít`.

**Meze:** Podoba hlášky (SnackBar nebo text stránky) se nekontroluje. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-e5989d44f3e01976"></a>
#### 8.3 Výjimka při otevírání odkazu obrazovku neshodí a řekne to

**ID:** `SYMBOL-e5989d44f3e01976` · **Volání `testWidgets`:** ř. 116 · **Callback:** `117–131` · **Původní název:** `⛔ výjimka při otevírání odkazu obrazovku neshodí a řekne to`

**Příprava:** `openUrl` vyhodí výjimku s textem `no activity found`; [`main.pumpPage`](#symbol-313a3fae860c1a72) a [`main.tapInstall`](#symbol-86a908d13c9b36b1).

**Požadovaný assert contract:** [`main.pumpUntilFound`](#symbol-df814f45d9d633f2) dočká text obsahující `Obchod Play se nepodařilo otevřít` a text `Android Health Connect` je jednou.

**Meze:** Že obrazovka žije dál, dokládá jen tento nadpis. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-3a89c0fd3e512fbe"></a>
#### 8.4 Výjimka při zjišťování stavu nenechá obrazovku v kolečku

**ID:** `SYMBOL-3a89c0fd3e512fbe` · **Volání `testWidgets`:** ř. 135 · **Callback:** `136–152` · **Původní název:** `⛔ výjimka při zjišťování stavu NENECHÁ obrazovku v kolečku`

**Příprava:** `isAvailable` vyhodí výjimku s textem `HC channel died`; [`main.pumpPage`](#symbol-313a3fae860c1a72).

**Požadovaný assert contract:** [`main.pumpUntilFound`](#symbol-df814f45d9d633f2) dočká text obsahující `nepodařilo zjistit`; `CircularProgressIndicator` není, texty `Health Connect není k dispozici` a `Nainstalovat Health Connect` nejsou a tlačítko `Zkusit znovu` je jednou.

**Meze:** „Navždy“ z hlavičky se ověřuje jen do limitu čekání (výchozí 5 s). Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-68e0cd07b104e428"></a>
#### 8.5 „Zkusit znovu“ se o stav opravdu zeptá znovu

**ID:** `SYMBOL-68e0cd07b104e428` · **Volání `testWidgets`:** ř. 154 · **Callback:** `154–176` · **Původní název:** `⭐ „Zkusit znovu" se o stav opravdu zeptá znovu`

**Příprava:** `isAvailable` zvýší čítač a vyhodí výjimku; [`main.pumpPage`](#symbol-313a3fae860c1a72) a [`main.pumpUntilFound`](#symbol-df814f45d9d633f2) na tlačítko `Zkusit znovu`; klepnutí na něj a pumpování po 20 ms nejvýš 5 s, dokud čítač nedosáhne 2.

**Požadovaný assert contract:** Po prvním vykreslení je čítač 1, po klepnutí 2.

**Meze:** Co obrazovka ukáže po druhém dotazu, se nekontroluje. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

### Vlastní pomocné definice a registrace

<a id="symbol-2ec10456618e49fd"></a>
#### `MockHealthConnect`

**ID:** `SYMBOL-2ec10456618e49fd` · **Umístění:** `8–26` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 8–25 vymezuje rozsah modulu; deklarace na ř. 26: mock `HealthConnectService` (mocktail). Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-44595da60804abff), [`main.@setUp:1`](#symbol-24766f498b327aea).

<a id="symbol-44595da60804abff"></a>
#### `main`

**ID:** `SYMBOL-44595da60804abff` · **Umístění:** `28–177` · **Role:** registrační kořen

Registrační kořen s proměnnou `hc`; zajistí testovací vazbu. Lokální `void main()` registruje `setUp` a 5 případů na nejvyšší úrovni a definuje lokální funkce [`main.pumpUntilFound`](#symbol-df814f45d9d633f2), [`main.pumpPage`](#symbol-313a3fae860c1a72), [`main.tapInstall`](#symbol-86a908d13c9b36b1); volajícím je testovací framework.

<a id="symbol-24766f498b327aea"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-24766f498b327aea` · **Volání:** ř. 33 · **Umístění:** `33–39` · **Role:** registrační kořen

Před každým případem vytvoří [`MockHealthConnect`](#symbol-2ec10456618e49fd); `isAvailable` vrátí `false` a `getCachedData` `null`. Komentář uvádí, že se v této větvi obrazovka na oprávnění neptá.

<a id="symbol-df814f45d9d633f2"></a>
#### `main.pumpUntilFound`

**ID:** `SYMBOL-df814f45d9d633f2` · **Umístění:** `43–58` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-44595da60804abff)

Lokální funkce `main` (doc komentář na ř. 41–42 leží mimo rozsah): pumpuje po 20 ms, dokud hledaný widget nenajde, nejvýš 300 pokusů a nejvýš do limitu skutečného času (výchozí 5 s); když ho nenajde, případ selže. Podle výskytu jména ve zdroji ho používají 4 z 5 případů modulu (č. 8.2, 8.3, 8.4, 8.5); dále helper [`main.tapInstall`](#symbol-86a908d13c9b36b1).

<a id="symbol-313a3fae860c1a72"></a>
#### `main.pumpPage`

**ID:** `SYMBOL-313a3fae860c1a72` · **Umístění:** `60–73` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-44595da60804abff)

Lokální funkce `main`: nastaví plátno 1200 × 2600 s poměrem 2.0 (návrat přes úklid `addTearDown`), vykreslí `GarminSetupPage` s mockem a volitelným `openUrl` a dokreslí snímek. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-86a908d13c9b36b1"></a>
#### `main.tapInstall`

**ID:** `SYMBOL-86a908d13c9b36b1` · **Umístění:** `75–81` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-44595da60804abff)

Lokální funkce `main`: počká přes [`main.pumpUntilFound`](#symbol-df814f45d9d633f2) na tlačítko `Nainstalovat Health Connect`, posune ho do viditelné části a klepne na něj. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 8.1, 8.2, 8.3).

## Modul 9: `health_connect_permission_states_test.dart`

**Zdroj:** `mobile/test/presentation/garmin/health_connect_permission_states_test.dart`

Případy vykreslují [`GarminSetupPage`](../mobile/health-connect-nastaveni.md#symbol-83ef4dcebb7e660c) s mockem [`HealthConnectService`](../mobile/health-connect-sluzba.md#symbol-8a82c750e63b6577) ([`MockHealthConnect`](#symbol-0abe37d233641567)) přes lokální funkci [`main.pumpPage`](#symbol-cc2e36b63bbfa041) a čekají přes [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7); stav oprávnění staví [`_statusOf`](#symbol-ad8a8cb249ca99d9) přes [`HealthConnectPermissionStatus.fromAndroidPermissions`](../mobile/health-connect-sluzba.md#symbol-83211568cdaf7506), neověřený stav [`HealthConnectPermissionStatus.unknown`](../mobile/health-connect-sluzba.md#symbol-2dde23b060eac2d8). Skupina 2 volá čistou funkci [`requestFeedbackMessage`](../mobile/health-connect-nastaveni.md#symbol-854cc149189318b6) s výsledky [`HealthConnectRequestResult`](../mobile/health-connect-sluzba.md#symbol-59148933dcb19dfe). Hlavička na ř. 1–11 popisuje stavy oprávnění (nevíme, chybí, uděleno) a uvádí, že modul doplňuje `garmin_setup_page_test.dart` (sousední modul této stránky).

### Dohledatelné test cases

<a id="symbol-1049397acb5b1839"></a>
#### 9.1 Neověřený stav neukáže výzvu „Povolit přístup“

**ID:** `SYMBOL-1049397acb5b1839` · **Volání `testWidgets`:** ř. 77 · **Callback:** `77–87` · **Skupina:** [`main.@group:1`](#symbol-590a889332177bca) · **Původní název:** `⛔ NEUKÁŽE výzvu „Povolit přístup"`

**Příprava:** `checkPermissions` ze `setUp` skupiny vrátí `HealthConnectPermissionStatus.unknown` s důvodem `kanál mlčel`; [`main.pumpPage`](#symbol-cc2e36b63bbfa041) a [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7) na text `Stav se nepodařilo ověřit`.

**Požadovaný assert contract:** Texty `Povolit přístup` a `Oprávnění potřeba` nejsou; `Zkusit znovu` a `Otevřít Health Connect nastavení` jsou po jednom.

**Meze:** Jen důvod `kanál mlčel`; jiné příčiny neověřeného stavu se nezkouší. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-60cf60c18f0967d5"></a>
#### 9.2 Neověřený stav řekne, že se data přesto zkusí načíst

**ID:** `SYMBOL-60cf60c18f0967d5` · **Volání `testWidgets`:** ř. 89 · **Callback:** `89–93` · **Skupina:** [`main.@group:1`](#symbol-590a889332177bca) · **Původní název:** `⭐ řekne, že se data přesto zkusí načíst`

**Příprava:** `checkPermissions` ze `setUp` skupiny vrátí `HealthConnectPermissionStatus.unknown` s důvodem `kanál mlčel`; [`main.pumpPage`](#symbol-cc2e36b63bbfa041).

**Požadovaný assert contract:** [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7) dočká text obsahující `Data se přesto zkusí načíst`.

**Meze:** Zda se data opravdu načítají, se nekontroluje. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-40e0214f61495fcf"></a>
#### 9.3 Prokazatelně 0 z 6 oprávnění: výzva „Povolit přístup“

**ID:** `SYMBOL-40e0214f61495fcf` · **Volání `testWidgets`:** ř. 98 · **Callback:** `98–107` · **Původní název:** `⛔ prokazatelně 0/6 → výzva „Povolit přístup"`

**Příprava:** `checkPermissions` vrátí [`_statusOf`](#symbol-ad8a8cb249ca99d9) s prázdnou množinou; [`main.pumpPage`](#symbol-cc2e36b63bbfa041) a [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7) na text `Oprávnění potřeba`.

**Požadovaný assert contract:** `Povolit přístup` je jednou a `Stav se nepodařilo ověřit` není.

**Meze:** Počet 6 skupin případ nečte; plyne z produkčního výčtu. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-a26cf2c1b246fcf4"></a>
#### 9.4 Částečné udělení: texty saturace a kalorií jsou vidět, tlačítko nastavení Health Connect ano a „Povolit přístup“ ne

**ID:** `SYMBOL-a26cf2c1b246fcf4` · **Volání `testWidgets`:** ř. 111 · **Callback:** `111–130` · **Původní název:** `⭐ částečné udělení VYPÍŠE, co konkrétně chybí`

**Příprava:** `checkPermissions` vrátí [`_statusOf`](#symbol-ad8a8cb249ca99d9) s kroky, spánkem, tepem a klidovým tepem; [`main.pumpPage`](#symbol-cc2e36b63bbfa041) a [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7) na text obsahující `Saturace kyslíkem`.

**Požadovaný assert contract:** Text obsahující `Spálené kalorie` je aspoň jednou, `Otevřít Health Connect nastavení` jednou a `Povolit přístup` není.

**Meze:** Že jsou saturace a kalorie označené jako chybějící, případ nerozlišuje: hledá jen přítomnost jejich textu. Komentář o `USER_FIXED` je zdůvodnění autora testu. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-660a827952dc6e26"></a>
#### 9.5 Udělených 6 z 6: Připojeno

**ID:** `SYMBOL-660a827952dc6e26` · **Volání `testWidgets`:** ř. 134 · **Callback:** `134–143` · **Původní název:** `✅ 6/6 → Připojeno`

**Příprava:** `checkPermissions` vrátí [`_statusOf`](#symbol-ad8a8cb249ca99d9) se všemi `HealthPermissionGroup.values`; [`main.pumpPage`](#symbol-cc2e36b63bbfa041) a [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7) na text `Připojeno ✅`.

**Požadovaný assert contract:** `Povolit přístup` není a `Aktualizovat oprávnění` je jednou.

**Meze:** Počet skupin se nečte. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-ee94e9a6f9eb40bf"></a>
#### 9.6 Dialog nic nezměnil: žádné „Oprávnění uděleno ✅“

**ID:** `SYMBOL-ee94e9a6f9eb40bf` · **Volání `testWidgets`:** ř. 147 · **Callback:** `148–175` · **Původní název:** `⛔ dialog nic nezměnil → ⛔ ŽÁDNÉ „Oprávnění uděleno ✅"`

**Příprava:** `checkPermissions` vrátí [`_statusOf`](#symbol-ad8a8cb249ca99d9) s prázdnou množinou a `requestPermissions` výsledek `HealthConnectRequestResult` se stejným stavem, `changed` = `false` a `dialogUnavailable` = `false`; [`main.pumpPage`](#symbol-cc2e36b63bbfa041), [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7) na `Povolit přístup`, posun do viditelné části a klepnutí.

**Požadovaný assert contract:** [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7) dočká text obsahující `Android už dialog nezobrazí` a text `Oprávnění uděleno ✅` není.

**Meze:** Na konci se čas posune o 5 s jen kvůli časovači SnackBaru (komentář: falešný čas, nic se neměří). Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-ab2a939d84b7cfbe"></a>
#### 9.7 Hláška „Oprávnění uděleno ✅“ při udělených 6 z 6

**ID:** `SYMBOL-ab2a939d84b7cfbe` · **Volání `test`:** ř. 191 · **Callback:** `191–197` · **Skupina:** [`main.@group:2`](#symbol-61d8b939e58d6d4e) · **Původní název:** `✅ jen při skutečném 6/6`

**Příprava:** [`main.@group:2.r`](#symbol-f674b715bb116698) se stavem z [`_statusOf`](#symbol-ad8a8cb249ca99d9) se všemi skupinami a `changed` = `true`.

**Požadovaný assert contract:** `requestFeedbackMessage` vrátí přesně `Oprávnění uděleno ✅`.

**Meze:** Že s menším počtem skupin tato hláška nevznikne, dokládají ostatní případy skupiny jen nepřímo. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-62bf0a96b2b49b9b"></a>
#### 9.8 Dialog neproběhl a nic se nezměnilo: poslat do nastavení Health Connect

**ID:** `SYMBOL-62bf0a96b2b49b9b` · **Volání `test`:** ř. 199 · **Callback:** `199–203` · **Skupina:** [`main.@group:2`](#symbol-61d8b939e58d6d4e) · **Původní název:** `🪤 dialog neproběhl a nic se nezměnilo → pošli do nastavení HC`

**Příprava:** [`main.@group:2.r`](#symbol-f674b715bb116698) se stavem z [`_statusOf`](#symbol-ad8a8cb249ca99d9) s prázdnou množinou.

**Požadovaný assert contract:** Hláška obsahuje `Android už dialog nezobrazí` a `Kroky`.

**Meze:** Celé znění se nekontroluje. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-90d30cd1dafeaa85"></a>
#### 9.9 „Nevíme“ se netváří jako zamítnutí

**ID:** `SYMBOL-90d30cd1dafeaa85` · **Volání `test`:** ř. 205 · **Callback:** `205–210` · **Skupina:** [`main.@group:2`](#symbol-61d8b939e58d6d4e) · **Původní název:** `⛔ „nevíme" se nesmí tvářit jako zamítnutí`

**Příprava:** [`main.@group:2.r`](#symbol-f674b715bb116698) se stavem `HealthConnectPermissionStatus.unknown` s důvodem `kanál mlčel`.

**Požadovaný assert contract:** Hláška obsahuje `nepodařilo ověřit` a neobsahuje `Android už dialog nezobrazí`.

**Meze:** Celé znění se nekontroluje. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-578226709050c6a1"></a>
#### 9.10 Neotevřený dialog není totéž co „Android se už neptá“

**ID:** `SYMBOL-578226709050c6a1` · **Volání `test`:** ř. 212 · **Callback:** `212–216` · **Skupina:** [`main.@group:2`](#symbol-61d8b939e58d6d4e) · **Původní název:** `nešel otevřít dialog ≠ Android se už neptá`

**Příprava:** [`main.@group:2.r`](#symbol-f674b715bb116698) se stavem z [`_statusOf`](#symbol-ad8a8cb249ca99d9) s prázdnou množinou a `dialogUnavailable` = `true`.

**Požadovaný assert contract:** Hláška obsahuje `Dialog se nepodařilo otevřít`.

**Meze:** Že neobsahuje větu `Android už dialog nezobrazí`, se nekontroluje. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-7201ef1bf86f3723"></a>
#### 9.11 Přibylo, ale ne všechno: výčet zbytku

**ID:** `SYMBOL-7201ef1bf86f3723` · **Volání `test`:** ř. 218 · **Callback:** `218–225` · **Skupina:** [`main.@group:2`](#symbol-61d8b939e58d6d4e) · **Původní název:** `přibylo, ale ne všechno → výčet zbytku`

**Příprava:** [`main.@group:2.r`](#symbol-f674b715bb116698) se stavem z [`_statusOf`](#symbol-ad8a8cb249ca99d9) jen s kroky a `changed` = `true`.

**Požadovaný assert contract:** Hláška začíná `Chybí ještě:`, obsahuje `Spánek` a neobsahuje `Kroky`.

**Meze:** Ostatní chybějící skupiny se nevyjmenovávají. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

### Vlastní pomocné definice a registrace

<a id="symbol-0abe37d233641567"></a>
#### `MockHealthConnect`

**ID:** `SYMBOL-0abe37d233641567` · **Umístění:** `19` · **Role:** atrapa nebo třída na oko

Mock `HealthConnectService` (mocktail). Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-26d29a09b11ccf20), [`main.@setUp:1`](#symbol-d397020c8dde9398).

<a id="symbol-ad8a8cb249ca99d9"></a>
#### `_statusOf`

**ID:** `SYMBOL-ad8a8cb249ca99d9` · **Umístění:** `21–23` · **Role:** pomocná definice

Převede množinu `HealthPermissionGroup` na jejich `androidPermission` a sestaví stav přes `HealthConnectPermissionStatus.fromAndroidPermissions`. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 9.3, 9.4, 9.5, 9.6, 9.7, 9.8, 9.10, 9.11).

<a id="symbol-26d29a09b11ccf20"></a>
#### `main`

**ID:** `SYMBOL-26d29a09b11ccf20` · **Umístění:** `25–227` · **Role:** registrační kořen

Registrační kořen s proměnnou `hc`; zajistí testovací vazbu. Lokální `void main()` registruje `setUp`, 2 skupiny a 4 případy na nejvyšší úrovni a definuje lokální funkce [`main.pumpUntilFound`](#symbol-a61068c9dc862aa7), [`main.pumpPage`](#symbol-cc2e36b63bbfa041); volajícím je testovací framework.

<a id="symbol-d397020c8dde9398"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d397020c8dde9398` · **Volání:** ř. 30 · **Umístění:** `30–36` · **Role:** registrační kořen

Před každým případem vytvoří [`MockHealthConnect`](#symbol-0abe37d233641567); `isAvailable` vrátí `true`, `getCachedData` a `fetchTodayData` `null` a `openSettings` nic.

<a id="symbol-a61068c9dc862aa7"></a>
#### `main.pumpUntilFound`

**ID:** `SYMBOL-a61068c9dc862aa7` · **Umístění:** `40–53` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-26d29a09b11ccf20)

Lokální funkce `main` (doc komentář na ř. 38–39 leží mimo rozsah): pumpuje po 20 ms, dokud hledaný widget nenajde, nejvýš 300 pokusů a nejvýš do limitu skutečného času (výchozí 5 s); když ho nenajde, případ selže. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 9.1, 9.2, 9.3, 9.4, 9.5, 9.6).

<a id="symbol-cc2e36b63bbfa041"></a>
#### `main.pumpPage`

**ID:** `SYMBOL-cc2e36b63bbfa041` · **Umístění:** `55–66` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-26d29a09b11ccf20)

Lokální funkce `main`: nastaví plátno 1200 × 3000 s poměrem 2.0 (návrat přes úklid `addTearDown`), vykreslí `GarminSetupPage` s mockem a dokreslí snímek. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 9.1, 9.2, 9.3, 9.4, 9.5, 9.6).

<a id="symbol-590a889332177bca"></a>
#### `main.@group:1`

**ID:** `SYMBOL-590a889332177bca` · **Volání:** ř. 70 · **Umístění:** `70–94` · **Role:** registrační kořen

Skupina `stav se nepodařilo ověřit` registruje `setUp` a 2 případy (č. 9.1, 9.2).

<a id="symbol-2c3662b656b3cbb5"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-2c3662b656b3cbb5` · **Volání:** ř. 71 · **Umístění:** `71–75` · **Role:** registrační kořen

Před každým případem skupiny nastaví `checkPermissions` na `HealthConnectPermissionStatus.unknown` s důvodem `kanál mlčel`.

<a id="symbol-61d8b939e58d6d4e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-61d8b939e58d6d4e` · **Volání:** ř. 179 · **Umístění:** `179–226` · **Role:** registrační kořen

Skupina `requestFeedbackMessage` registruje 5 případů (č. 9.7, 9.8, 9.9, 9.10, 9.11) a definuje lokální funkci [`main.@group:2.r`](#symbol-f674b715bb116698).

<a id="symbol-f674b715bb116698"></a>
#### `main.@group:2.r`

**ID:** `SYMBOL-f674b715bb116698` · **Umístění:** `180–189` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-61d8b939e58d6d4e)

Lokální funkce skupiny: sestaví `HealthConnectRequestResult` se zadaným stavem, `changed` a `dialogUnavailable` (výchozí `false`). Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 9.7, 9.8, 9.9, 9.10, 9.11).

## Modul 10: `data_source_hint_l10n_test.dart`

**Zdroj:** `mobile/test/presentation/health/data_source_hint_l10n_test.dart`

Případy volají čisté funkce [`localizedDataSourceHint`](../mobile/zdroje-klient.md#symbol-d21bfc8608c6a655) a [`effectiveDataSourceHint`](../mobile/zdroje-klient.md#symbol-727533363dde3e86) s lokalizacemi cs, en a sk z `lookupAppLocalizations`; zdroj dat pro druhou funkci staví [`_src`](#symbol-d8456e1e9a3d2847) přes [`DataSource.fromJson`](../mobile/zdroje-klient.md#symbol-cfe66f914fc5418a). Seznam `_knownKeys` (`oura_open_app`, `garmin_check_widget`, `health_connect_pull_refresh`) je podle doc komentáře na ř. 15–18 záměrně opsaný ze serveru (`backend/services/wearable_source_registry.py`, nečten). Hlavička na ř. 1–7 uvádí, že appka dává přednost klíči před serverovou větou a věta je jen záloha.

### Dohledatelné test cases

<a id="symbol-445a3e4fb48e649a"></a>
#### 10.1 Každý známý klíč má v cs, en i sk neprázdný a navzájem různý text

**ID:** `SYMBOL-445a3e4fb48e649a` · **Volání `test`:** ř. 45 · **Callback:** `45–60` · **Skupina:** [`main.@group:1`](#symbol-72fb4fdc1f9902e6) · **Původní název:** `$key: cs / en / sk neprázdné a navzájem různé`

**Příprava:** Pro každý klíč ze seznamu `_knownKeys` se registruje samostatný případ (smyčka `for` ve skupině); `localizedDataSourceHint` pro cs, en a sk.

**Požadovaný assert contract:** Žádný text není `null` ani prázdný po ořezu mezer; en se liší od cs, sk od cs a sk od en.

**Meze:** Jedna identita pokrývá všechny klíče seznamu; nový klíč serveru by případ nezachytil, dokud nebude doplněn do seznamu. Přesné znění kontroluje jen případ 10.2, a to pro `oura_open_app`. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

<a id="symbol-38c9ee04592e4841"></a>
#### 10.2 Přesné texty pro `oura_open_app` v cs, en a sk

**ID:** `SYMBOL-38c9ee04592e4841` · **Volání `test`:** ř. 63 · **Callback:** `63–82` · **Skupina:** [`main.@group:1`](#symbol-72fb4fdc1f9902e6) · **Původní název:** `přesné texty pro oura_open_app (cs / en / sk)`

**Příprava:** `localizedDataSourceHint` pro klíč `oura_open_app` v cs, en a sk.

**Požadovaný assert contract:** Vrátí přesně věty uvedené ve zdroji na ř. 66–68, 72–74, 78–80; radí otevřít aplikaci Oura, protože prsten nahrává data do cloudu až po jejím otevření.

**Meze:** Jen tento klíč. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

<a id="symbol-4e811007eb3b57e5"></a>
#### 10.3 Neznámý, prázdný nebo chybějící klíč dá `null`, ne text jiného zdroje

**ID:** `SYMBOL-4e811007eb3b57e5` · **Volání `test`:** ř. 86 · **Callback:** `87–93` · **Skupina:** [`main.@group:2`](#symbol-d16bc850b1cf3175) · **Původní název:** `⛔ neznámý / null / prázdný klíč ⇒ null (NE text jiného zdroje)`

**Příprava:** Hodnoty `null`, prázdný text, `whoop_open_app` a `OURA_OPEN_APP` (velkými písmeny) pro cs, en a sk.

**Požadovaný assert contract:** Pro každou hodnotu a jazyk vrátí `localizedDataSourceHint` `null`.

**Meze:** Klíč s mezerami kolem se nezkouší. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

<a id="symbol-6d1328e8a1815800"></a>
#### 10.4 Známý klíč dá přeložený text v jazyce aplikace, ne českou větu serveru

**ID:** `SYMBOL-6d1328e8a1815800` · **Volání `test`:** ř. 97 · **Callback:** `97–103` · **Skupina:** [`main.@group:3`](#symbol-985e09d876bbf882) · **Původní název:** `známý klíč ⇒ přeložený text v jazyce appky, ⛔ ne česká věta`

**Příprava:** [`_src`](#symbol-d8456e1e9a3d2847) s větou `_serverSentence` a klíčem `oura_open_app`.

**Požadovaný assert contract:** `effectiveDataSourceHint` vrátí pro en, sk i cs text `dataSourceHintOuraOpenApp` dané lokalizace a pro en se nerovná serverové větě.

**Meze:** Pro cs se nerovnost se serverovou větou nekontroluje. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

<a id="symbol-8f13e16ac9cc4d03"></a>
#### 10.5 Neznámý klíč (nový wearable) dá serverovou větu

**ID:** `SYMBOL-8f13e16ac9cc4d03` · **Volání `test`:** ř. 105 · **Callback:** `105–109` · **Skupina:** [`main.@group:3`](#symbol-985e09d876bbf882) · **Původní název:** `neznámý klíč (nový wearable) ⇒ serverová věta`

**Příprava:** [`_src`](#symbol-d8456e1e9a3d2847) s větou `_serverSentence` a klíčem `whoop_open_app`.

**Požadovaný assert contract:** `effectiveDataSourceHint` vrátí pro en i sk `_serverSentence`.

**Meze:** Lokalizace cs se nezkouší. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

<a id="symbol-96d2f45fc1caa81a"></a>
#### 10.6 Bez klíče (starší server) dá serverovou větu

**ID:** `SYMBOL-96d2f45fc1caa81a` · **Volání `test`:** ř. 111 · **Callback:** `111–116` · **Skupina:** [`main.@group:3`](#symbol-985e09d876bbf882) · **Původní název:** `bez klíče (starší server) ⇒ serverová věta = chování jako dřív`

**Příprava:** [`_src`](#symbol-d8456e1e9a3d2847) jen s větou `_serverSentence`.

**Požadovaný assert contract:** `hintKey` je `null` a `effectiveDataSourceHint` vrátí pro en i cs `_serverSentence`.

**Meze:** Lokalizace sk se nezkouší. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

<a id="symbol-049db524642ee5b9"></a>
#### 10.7 Bez věty a bez klíče dá `null`

**ID:** `SYMBOL-049db524642ee5b9` · **Volání `test`:** ř. 118 · **Callback:** `118–122` · **Skupina:** [`main.@group:3`](#symbol-985e09d876bbf882) · **Původní název:** `⛔ bez věty i bez klíče ⇒ null (tlačítko se nekreslí)`

**Příprava:** [`_src`](#symbol-d8456e1e9a3d2847) bez věty a bez klíče.

**Požadovaný assert contract:** `effectiveDataSourceHint` vrátí pro cs i en `null`.

**Meze:** Že se tlačítko nekreslí, je jen v názvu; widget se nevykresluje. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

<a id="symbol-cc43db0753d364ce"></a>
#### 10.8 Známý klíč bez věty dá přeložený text

**ID:** `SYMBOL-cc43db0753d364ce` · **Volání `test`:** ř. 124 · **Callback:** `124–131` · **Skupina:** [`main.@group:3`](#symbol-985e09d876bbf882) · **Původní název:** `známý klíč bez věty ⇒ přeložený text (věta není podmínkou)`

**Příprava:** [`_src`](#symbol-d8456e1e9a3d2847) jen s klíčem `garmin_check_widget`.

**Požadovaný assert contract:** `hint` je `null` a `effectiveDataSourceHint` vrátí pro sk `dataSourceHintGarminCheckWidget`.

**Meze:** Jen lokalizace sk. Vazba: výběr a překlad textu rady ke zdroji dat bez výpočtu.

### Vlastní pomocné definice a registrace

<a id="symbol-d8456e1e9a3d2847"></a>
#### `_src`

**ID:** `SYMBOL-d8456e1e9a3d2847` · **Umístění:** `27–35` · **Role:** pomocná definice

Sestaví `DataSource` z mapy s klíčem `oura`, popiskem `Oura Ring`, stavem `stale` a volitelně `hint` a `hint_key` (chybějící hodnota klíč vynechá). Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 10.4, 10.5, 10.6, 10.7, 10.8).

<a id="symbol-4ef2dfafc1deb470"></a>
#### `main`

**ID:** `SYMBOL-4ef2dfafc1deb470` · **Umístění:** `37–133` · **Role:** registrační kořen

Registrační kořen: připraví lokalizace cs, en a sk. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-72fb4fdc1f9902e6"></a>
#### `main.@group:1`

**ID:** `SYMBOL-72fb4fdc1f9902e6` · **Volání:** ř. 42 · **Umístění:** `43–83` · **Role:** registrační kořen

Skupina `localizedDataSourceHint — každý známý klíč má text ve VŠECH jazycích` registruje 2 případy (č. 10.1, 10.2). Případ 10.1 se registruje uvnitř smyčky přes `_knownKeys`, tedy zvlášť pro jednotlivé klíče seznamu.

<a id="symbol-d16bc850b1cf3175"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d16bc850b1cf3175` · **Volání:** ř. 85 · **Umístění:** `85–94` · **Role:** registrační kořen

Skupina `localizedDataSourceHint — neznámý klíč` registruje 1 případ (č. 10.3).

<a id="symbol-985e09d876bbf882"></a>
#### `main.@group:3`

**ID:** `SYMBOL-985e09d876bbf882` · **Volání:** ř. 96 · **Umístění:** `96–132` · **Role:** registrační kořen

Skupina `effectiveDataSourceHint — klíč před větou, věta jako fallback` registruje 5 případů (č. 10.4, 10.5, 10.6, 10.7, 10.8).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-41d240a4f6528931"></a>`SYMBOL-41d240a4f6528931` · 170 | `main.@testWidgets:5.@onEdit:1`, callback `onEdit` | [případ 1.5 `main.@testWidgets:5`](#symbol-060cb7f3bb641f5a) | Patička s počtem 0: zvýší čítač `klik`. |
| <a id="symbol-eb7adb1d168ccd75"></a>`SYMBOL-eb7adb1d168ccd75` · 171 | `main.@testWidgets:5.@onEdit:2`, callback `onEdit` | [případ 1.5 `main.@testWidgets:5`](#symbol-060cb7f3bb641f5a) | Patička s počtem 2: zvýší čítač `klik`. |
| <a id="symbol-c6acb862c7a2c535"></a>`SYMBOL-c6acb862c7a2c535` · 195 | `main.@testWidgets:6.@loadPens:1`, callback `loadPens` | [případ 1.6 `main.@testWidgets:6`](#symbol-7c286fa28bcaa9c2) | Krok a): vrátí seznam s perem z [`_pero`](#symbol-7bd1f82418a21967) se zbytkem 200 U. |
| <a id="symbol-993e25ebbbda19a3"></a>`SYMBOL-993e25ebbbda19a3` · 211 | `main.@testWidgets:6.@loadPens:2`, callback `loadPens` | [případ 1.6 `main.@testWidgets:6`](#symbol-7c286fa28bcaa9c2) | Krok b): vrátí seznam s perem z [`_pero`](#symbol-7bd1f82418a21967) se zbytkem 15 U. |
| <a id="symbol-54ff7d954e900f5d"></a>`SYMBOL-54ff7d954e900f5d` · 229 | `main.@testWidgets:6.@loadPens:3`, callback `loadPens` | [případ 1.6 `main.@testWidgets:6`](#symbol-7c286fa28bcaa9c2) | Krok c): vrátí seznam s perem z [`_pero`](#symbol-7bd1f82418a21967) se zbytkem 200 U. |
| <a id="symbol-aea02db9d9a9412a"></a>`SYMBOL-aea02db9d9a9412a` · 41 | `_app.@mirrorToServer:1`, callback `mirrorToServer` | [helper `_app`](#symbol-e116ae5dcbb56178) | Přidá předanou preferenci do `mirrored`, pokud seznam existuje. |
| <a id="symbol-b37ee26a8a1794d0"></a>`SYMBOL-b37ee26a8a1794d0` · 65 | `main.@testWidgets:1.@clock:1`, hodiny `clock` | [případ 2.1 `main.@testWidgets:1`](#symbol-c549eb944a4078ae) | Vrátí pevný čas `t0`. |
| <a id="symbol-ca070db0f4a86729"></a>`SYMBOL-ca070db0f4a86729` · 84 | `main.@testWidgets:2.@clock:1`, hodiny `clock` | [případ 2.2 `main.@testWidgets:2`](#symbol-6c07b05f427b1c16) | Vrátí pevný čas `t0`. |
| <a id="symbol-9f736c7a28eef9ee"></a>`SYMBOL-9f736c7a28eef9ee` · 96 | `main.@testWidgets:3.@clock:1`, hodiny `clock` | [případ 2.3 `main.@testWidgets:3`](#symbol-5bdee0c11eccdfb2) | Vrátí pevný čas `t0`. |
| <a id="symbol-14aadb4e24fabc29"></a>`SYMBOL-14aadb4e24fabc29` · 111 | `main.@testWidgets:4.@clock:1`, hodiny `clock` | [případ 2.4 `main.@testWidgets:4`](#symbol-117ef48f0638d48e) | Vrátí pevný čas `t0`. |
| <a id="symbol-fa6b69a0bab54bd9"></a>`SYMBOL-fa6b69a0bab54bd9` · 113 | `main.@testWidgets:4.@onChosen:1`, callback `onChosen` | [případ 2.4 `main.@testWidgets:4`](#symbol-117ef48f0638d48e) | Zvýší čítač `chosen`. |
| <a id="symbol-b644b859c6df411f"></a>`SYMBOL-b644b859c6df411f` · 141 | `main.@testWidgets:5.@clock:1`, hodiny `clock` | [případ 2.5 `main.@testWidgets:5`](#symbol-e86fb814f4007272) | Vrátí proměnnou `ted` případu. (první vykreslení) |
| <a id="symbol-493463d33317b177"></a>`SYMBOL-493463d33317b177` · 160 | `main.@testWidgets:5.@clock:2`, hodiny `clock` | [případ 2.5 `main.@testWidgets:5`](#symbol-e86fb814f4007272) | Vrátí proměnnou `ted` případu. (vykreslení po 23 h) |
| <a id="symbol-8b105d5814a95a4a"></a>`SYMBOL-8b105d5814a95a4a` · 168 | `main.@testWidgets:5.@clock:3`, hodiny `clock` | [případ 2.5 `main.@testWidgets:5`](#symbol-e86fb814f4007272) | Vrátí proměnnou `ted` případu. (vykreslení po 24 h 1 min) |
| <a id="symbol-46d989b8ef897153"></a>`SYMBOL-46d989b8ef897153` · 178 | `main.@testWidgets:6.@clock:1`, hodiny `clock` | [případ 2.6 `main.@testWidgets:6`](#symbol-3e45dd0c80249d79) | Vrátí pevný čas `t0`. |
| <a id="symbol-966ee7d19def9174"></a>`SYMBOL-966ee7d19def9174` · 55–62 | `_offlineDio.@onRequest:1`, callback `onRequest` | [helper `_offlineDio`](#symbol-2afeeb95dfd00e2f) | Odmítne požadavek výjimkou `DioException.badResponse` se stavem 404 a odpovědí se stavem 404. |
| <a id="symbol-97354a719a46f7b3"></a>`SYMBOL-97354a719a46f7b3` · 106 | `_kodBezKomentaru.@where:1`, filtr `where` | [helper `_kodBezKomentaru`](#symbol-52ed90f3c64aae74) | Ponechá řádek, který po odsazení nezačíná `//`. |
| <a id="symbol-07f8fcb2045e22ee"></a>`SYMBOL-07f8fcb2045e22ee` · 284 | `main.@group:3.@setUp:1.@when:1`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí volání `profileRepo.getProfile()`. |
| <a id="symbol-d0e9e25994d4094b"></a>`SYMBOL-d0e9e25994d4094b` · 284 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí `null`. |
| <a id="symbol-6e4df81fdfa27f03"></a>`SYMBOL-6e4df81fdfa27f03` · 285 | `main.@group:3.@setUp:1.@when:2`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí `mealEventRepo.watchRecent` s libovolným `limit`. |
| <a id="symbol-1507b8fb20076163"></a>`SYMBOL-1507b8fb20076163` · 286 | `main.@group:3.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí stream s prázdným seznamem. |
| <a id="symbol-2eff71205c128dbd"></a>`SYMBOL-2eff71205c128dbd` · 287 | `main.@group:3.@setUp:1.@when:3`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí getter `connectivityService.onConnectivityChanged`. |
| <a id="symbol-7468b8b4a69daec8"></a>`SYMBOL-7468b8b4a69daec8` · 288 | `main.@group:3.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí prázdný stream. |
| <a id="symbol-66b480860e59c107"></a>`SYMBOL-66b480860e59c107` · 289 | `main.@group:3.@setUp:1.@when:4`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí getter `connectivityService.isOnline`; odpověď `thenReturn(true)`. |
| <a id="symbol-6d85b2956fe18368"></a>`SYMBOL-6d85b2956fe18368` · 290 | `main.@group:3.@setUp:1.@when:5`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí `glucoseDao.watchLastHours` s libovolným argumentem. |
| <a id="symbol-abc128857bb2dc77"></a>`SYMBOL-abc128857bb2dc77` · 291 | `main.@group:3.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí stream se seznamem `rows`. |
| <a id="symbol-c00d2fd4258c0436"></a>`SYMBOL-c00d2fd4258c0436` · 292 | `main.@group:3.@setUp:1.@when:6`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí `glucoseDao.getLastReading()`. |
| <a id="symbol-5f3c60f4dd209758"></a>`SYMBOL-5f3c60f4dd209758` · 293 | `main.@group:3.@setUp:1.@thenAnswer:5`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí první řádek `rows`. |
| <a id="symbol-4671113af7a40986"></a>`SYMBOL-4671113af7a40986` · 294 | `main.@group:3.@setUp:1.@when:7`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí `glucoseDao.getRecentForArbitration()`. |
| <a id="symbol-0b80ee61e6c1401c"></a>`SYMBOL-0b80ee61e6c1401c` · 295 | `main.@group:3.@setUp:1.@thenAnswer:6`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí seznam `rows`. |
| <a id="symbol-5580e71a8b7f7751"></a>`SYMBOL-5580e71a8b7f7751` · 297 | `main.@group:3.@setUp:1.@when:8`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí `insulinDao.watchRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-24919b63c016a459"></a>`SYMBOL-24919b63c016a459` · 298 | `main.@group:3.@setUp:1.@thenAnswer:7`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí stream s prázdným seznamem dávek. |
| <a id="symbol-0a9f0d4f7bddf23e"></a>`SYMBOL-0a9f0d4f7bddf23e` · 299 | `main.@group:3.@setUp:1.@when:9`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí `insulinDao.getRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-0ce9cc6dd73df32e"></a>`SYMBOL-0ce9cc6dd73df32e` · 300 | `main.@group:3.@setUp:1.@thenAnswer:8`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí prázdný seznam dávek. |
| <a id="symbol-a574ffce6c11835e"></a>`SYMBOL-a574ffce6c11835e` · 301 | `main.@group:3.@setUp:1.@when:10`, mock `when` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Zachytí `insulinDao.watchRecent` s libovolným `limit`. |
| <a id="symbol-3ea487a24bc06426"></a>`SYMBOL-3ea487a24bc06426` · 302 | `main.@group:3.@setUp:1.@thenAnswer:9`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-a61a1e0d7423dabc) | Vrátí stream s prázdným seznamem dávek. |
| <a id="symbol-273b507f5b654ef6"></a>`SYMBOL-273b507f5b654ef6` · 327 | `main.@group:3.startLoaded.@firstWhere:1`, podmínka `firstWhere` | [helper `main.@group:3.startLoaded`](#symbol-b37f2cd6f5ae736d) | Stav má `status` `DashboardStatus.loaded`. |
| <a id="symbol-bca2e2780acaca61"></a>`SYMBOL-bca2e2780acaca61` · 354–355 | `main.@group:3.@test:1.@firstWhere:1`, podmínka `firstWhere` | [případ 3.7 `main.@group:3.@test:1`](#symbol-afd5aa4d03a08435) | Stav má hodnotu 5.0 a zdroj `dexcom_share`. |
| <a id="symbol-364368896eaca435"></a>`SYMBOL-364368896eaca435` · 377 | `main.@group:3.@test:2.@firstWhere:1`, podmínka `firstWhere` | [případ 3.8 `main.@group:3.@test:2`](#symbol-662dcb6002949861) | Stav má zdroj `dexcom_share`. |
| <a id="symbol-135eadf2d0de0a88"></a>`SYMBOL-135eadf2d0de0a88` · 421 | `main.@testWidgets:1.@clock:1`, hodiny `clock` | [případ 3.10 `main.@testWidgets:1`](#symbol-c5c68a753b31b97c) | Vrátí 26. 9. 2026 23:00. |
| <a id="symbol-250a5729680ce653"></a>`SYMBOL-250a5729680ce653` · 422–423 | `main.@testWidgets:1.@mirrorToServer:1`, callback `mirrorToServer` | [případ 3.10 `main.@testWidgets:1`](#symbol-c5c68a753b31b97c) | Vyhodí `SocketException` (offline). |
| <a id="symbol-2204137d3b2b8655"></a>`SYMBOL-2204137d3b2b8655` · 443–450 | `main.@testWidgets:1.@getProfile:1`, callback `getProfile` | [případ 3.10 `main.@testWidgets:1`](#symbol-c5c68a753b31b97c) | Vrátí profil serveru s preferencí CGM `prefer` a `dexcom_share`. |
| <a id="symbol-423a5087f655b10e"></a>`SYMBOL-423a5087f655b10e` · 451 | `main.@testWidgets:1.@put:1`, callback `put` | [případ 3.10 `main.@testWidgets:1`](#symbol-c5c68a753b31b97c) | Vyhodí `SocketException` (offline). |
| <a id="symbol-e89345ed3f846848"></a>`SYMBOL-e89345ed3f846848` · 490 | `main.@testWidgets:2.@clock:1`, hodiny `clock` | [případ 3.11 `main.@testWidgets:2`](#symbol-8f55a142dc098ce5) | Vrátí 26. 9. 2026 23:00. |
| <a id="symbol-6cead442614ae4ea"></a>`SYMBOL-6cead442614ae4ea` · 491 | `main.@testWidgets:2.@mirrorToServer:1`, callback `mirrorToServer` | [případ 3.11 `main.@testWidgets:2`](#symbol-8f55a142dc098ce5) | Přidá volbu do seznamu `odeslano`. |
| <a id="symbol-cd82ef288b4f5cc9"></a>`SYMBOL-cd82ef288b4f5cc9` · 59–65 | `_emptyStatsApiClient.@onRequest:1`, callback `onRequest` | [helper `_emptyStatsApiClient`](#symbol-bf2a6a3ad3b0e5d1) | Vyřídí požadavek odpovědí se stavem 200 a prázdným seznamem. |
| <a id="symbol-1658c0fbd0bd5e4c"></a>`SYMBOL-1658c0fbd0bd5e4c` · 69 | `_emptyStatsApiClient.@when:1`, mock `when` | [helper `_emptyStatsApiClient`](#symbol-bf2a6a3ad3b0e5d1) | Zachytí getter `api.dio`; odpověď `thenReturn` vrátí připravené `Dio`. |
| <a id="symbol-f91f0887479b5a70"></a>`SYMBOL-f91f0887479b5a70` · 139 | `main.@group:1.@testWidgets:1.@onPrimary:1`, callback `onPrimary` | [případ 4.1 `main.@group:1.@testWidgets:1`](#symbol-0d537100fc9ac2af) | Zvýší čítač `primary`. |
| <a id="symbol-b4123185e66f337a"></a>`SYMBOL-b4123185e66f337a` · 141 | `main.@group:1.@testWidgets:1.@onSecondary:1`, callback `onSecondary` | [případ 4.1 `main.@group:1.@testWidgets:1`](#symbol-0d537100fc9ac2af) | Zvýší čítač `secondary`. |
| <a id="symbol-43c96df8611c60d0"></a>`SYMBOL-43c96df8611c60d0` · 295 | `main.@group:5.@setUp:1.@when:1`, mock `when` | [registrace `main.@group:5.@setUp:1`](#symbol-8bb716f32f3bd0da) | Zachytí `repo.list()`. |
| <a id="symbol-966efac11d105a0b"></a>`SYMBOL-966efac11d105a0b` · 295 | `main.@group:5.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-8bb716f32f3bd0da) | Vrátí prázdný seznam map. |
| <a id="symbol-bddc7e84a2753773"></a>`SYMBOL-bddc7e84a2753773` · 67 | `main.@setUp:1.@when:1`, mock `when` | [registrace `main.@setUp:1`](#symbol-4d6e0081410ceff0) | Zachytí `api.listDevices()`. |
| <a id="symbol-1e68b58cd08f37dd"></a>`SYMBOL-1e68b58cd08f37dd` · 68 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-4d6e0081410ceff0) | Vrátí prázdný seznam zařízení. |
| <a id="symbol-b4616c86c24f587c"></a>`SYMBOL-b4616c86c24f587c` · 70 | `main.@setUp:1.@when:2`, mock `when` | [registrace `main.@setUp:1`](#symbol-4d6e0081410ceff0) | Zachytí `api.confirmPairCode` s libovolnými argumenty. |
| <a id="symbol-f5def473bb768dca"></a>`SYMBOL-f5def473bb768dca` · 71 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-4d6e0081410ceff0) | Vrátí `GarminPairConfirmation` s modelem `venusq2`. |
| <a id="symbol-7be8e1cd722b1a6c"></a>`SYMBOL-7be8e1cd722b1a6c` · 81–84 | `main.pumpPage.@addTearDown:1`, úklid `addTearDown` | [helper `main.pumpPage`](#symbol-6de08b5ec55b7866) | Vrátí velikost plátna a poměr pixelů na výchozí hodnoty. |
| <a id="symbol-cab53832d40420a3"></a>`SYMBOL-cab53832d40420a3` · 92 | `main.pumpPage.@clock:1`, hodiny `clock` | [helper `main.pumpPage`](#symbol-6de08b5ec55b7866) | Vrátí proměnnou `now`. |
| <a id="symbol-76437a6af6290a87"></a>`SYMBOL-76437a6af6290a87` · 163 | `main.@testWidgets:4.@verifyNever:1`, ověření `verifyNever` | [případ 7.4 `main.@testWidgets:4`](#symbol-42386c84c4f0f3eb) | Volání `api.lookupPairCode` s libovolným argumentem. |
| <a id="symbol-b4b67b1d946f34d0"></a>`SYMBOL-b4b67b1d946f34d0` · 170 | `main.@testWidgets:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.5 `main.@testWidgets:5`](#symbol-33423eab940134d6) | Vrátí výsledek [`_lookup`](#symbol-43c00f58b5fd57c7). |
| <a id="symbol-4f5502d60e135bc7"></a>`SYMBOL-4f5502d60e135bc7` · 170 | `main.@testWidgets:5.@when:1`, mock `when` | [případ 7.5 `main.@testWidgets:5`](#symbol-33423eab940134d6) | Zachytí `api.lookupPairCode` s libovolným argumentem. |
| <a id="symbol-4e1e2f67038b18c1"></a>`SYMBOL-4e1e2f67038b18c1` · 187 | `main.@testWidgets:5.@verify:1`, ověření `verify` | [případ 7.5 `main.@testWidgets:5`](#symbol-33423eab940134d6) | Volání `api.lookupPairCode('K7M4P2XQ')`. |
| <a id="symbol-c69e39906d2004d2"></a>`SYMBOL-c69e39906d2004d2` · 189 | `main.@testWidgets:5.@verifyNever:1`, ověření `verifyNever` | [případ 7.5 `main.@testWidgets:5`](#symbol-33423eab940134d6) | Volání `api.confirmPairCode` s libovolnými argumenty. |
| <a id="symbol-5ca424528eb7e755"></a>`SYMBOL-5ca424528eb7e755` · 195 | `main.@testWidgets:5.@verify:2`, ověření `verify` | [případ 7.5 `main.@testWidgets:5`](#symbol-33423eab940134d6) | Volání `api.confirmPairCode('K7M4P2XQ', '3f2a')`. |
| <a id="symbol-aa291be7905f869a"></a>`SYMBOL-aa291be7905f869a` · 210 | `main.@testWidgets:6.@when:1`, mock `when` | [případ 7.6 `main.@testWidgets:6`](#symbol-429e782971f54e29) | Zachytí `api.lookupPairCode` s libovolným argumentem. |
| <a id="symbol-0d9a01bd679c4792"></a>`SYMBOL-0d9a01bd679c4792` · 211 | `main.@testWidgets:6.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.6 `main.@testWidgets:6`](#symbol-429e782971f54e29) | Vrátí [`_lookup`](#symbol-43c00f58b5fd57c7) s číslem dílu `006-B9999-00`. |
| <a id="symbol-1d4badb52d7d1db1"></a>`SYMBOL-1d4badb52d7d1db1` · 223 | `main.@testWidgets:7.@when:1`, mock `when` | [případ 7.7 `main.@testWidgets:7`](#symbol-6802833b032f9368) | Zachytí `api.lookupPairCode` s libovolným argumentem. |
| <a id="symbol-388ed550368ec614"></a>`SYMBOL-388ed550368ec614` · 224 | `main.@testWidgets:7.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.7 `main.@testWidgets:7`](#symbol-6802833b032f9368) | Vrátí [`_lookup`](#symbol-43c00f58b5fd57c7) bez modelu. |
| <a id="symbol-c72cf5e7e898da86"></a>`SYMBOL-c72cf5e7e898da86` · 247 | `main.@testWidgets:8.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.8 `main.@testWidgets:8`](#symbol-e959ed9aafab561a) | Vrátí výsledek [`_lookup`](#symbol-43c00f58b5fd57c7). |
| <a id="symbol-e241d81b2c5bfad3"></a>`SYMBOL-e241d81b2c5bfad3` · 247 | `main.@testWidgets:8.@when:1`, mock `when` | [případ 7.8 `main.@testWidgets:8`](#symbol-e959ed9aafab561a) | Zachytí `api.lookupPairCode` s libovolným argumentem. |
| <a id="symbol-829f5f70492a3674"></a>`SYMBOL-829f5f70492a3674` · 257 | `main.@testWidgets:8.@verifyNever:1`, ověření `verifyNever` | [případ 7.8 `main.@testWidgets:8`](#symbol-e959ed9aafab561a) | Volání `api.confirmPairCode` s libovolnými argumenty. |
| <a id="symbol-3ad63e17309db97f"></a>`SYMBOL-3ad63e17309db97f` · 259 | `main.@testWidgets:8.@verify:1`, ověření `verify` | [případ 7.8 `main.@testWidgets:8`](#symbol-e959ed9aafab561a) | Volání `api.lookupPairCode('K7M4P2XQ')`. |
| <a id="symbol-90809cfaeb35abf0"></a>`SYMBOL-90809cfaeb35abf0` · 263 | `main.@testWidgets:9.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.9 `main.@testWidgets:9`](#symbol-679325aab451512d) | Vrátí výsledek [`_lookup`](#symbol-43c00f58b5fd57c7). |
| <a id="symbol-94be4e54e33f83ef"></a>`SYMBOL-94be4e54e33f83ef` · 263 | `main.@testWidgets:9.@when:1`, mock `when` | [případ 7.9 `main.@testWidgets:9`](#symbol-679325aab451512d) | Zachytí `api.lookupPairCode` s libovolným argumentem. |
| <a id="symbol-3c71072bee71de72"></a>`SYMBOL-3c71072bee71de72` · 292 | `main.@testWidgets:10.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.10 `main.@testWidgets:10`](#symbol-4c42f5e3876a6d50) | Vrátí výsledek [`_lookup`](#symbol-43c00f58b5fd57c7). |
| <a id="symbol-6d05a422032806cd"></a>`SYMBOL-6d05a422032806cd` · 292 | `main.@testWidgets:10.@when:1`, mock `when` | [případ 7.10 `main.@testWidgets:10`](#symbol-4c42f5e3876a6d50) | Zachytí `api.lookupPairCode` s libovolným argumentem. |
| <a id="symbol-c0f5dec65baa5f00"></a>`SYMBOL-c0f5dec65baa5f00` · 293 | `main.@testWidgets:10.@when:2`, mock `when` | [případ 7.10 `main.@testWidgets:10`](#symbol-4c42f5e3876a6d50) | Zachytí `api.confirmPairCode` s libovolnými argumenty (odpověď `thenThrow` s chybou 400). |
| <a id="symbol-9933827aa2ca7eb4"></a>`SYMBOL-9933827aa2ca7eb4` · 321 | `main.@testWidgets:11.@when:1`, mock `when` | [případ 7.11 `main.@testWidgets:11`](#symbol-44c99762a1ce84bb) | Zachytí `api.lookupPairCode` s libovolným argumentem (odpověď `thenThrow` s chybou 400). |
| <a id="symbol-603090a9bc1fd127"></a>`SYMBOL-603090a9bc1fd127` · 342 | `main.@testWidgets:12.@when:1`, mock `when` | [případ 7.12 `main.@testWidgets:12`](#symbol-a8b33c5a8a112994) | Zachytí `api.lookupPairCode` s libovolným argumentem (odpověď `thenThrow` s chybou 429). |
| <a id="symbol-8dcdacd2f707082b"></a>`SYMBOL-8dcdacd2f707082b` · 360 | `main.@testWidgets:13.@when:1`, mock `when` | [případ 7.13 `main.@testWidgets:13`](#symbol-7eb5f53f8e34b235) | Zachytí `api.lookupPairCode` s libovolným argumentem (odpověď `thenThrow` s `DioException` typu `connectionError`). |
| <a id="symbol-0bc31942bbeac69f"></a>`SYMBOL-0bc31942bbeac69f` · 424 | `main.@testWidgets:16.@when:1`, mock `when` | [případ 7.16 `main.@testWidgets:16`](#symbol-f3c89498a208c6cb) | Zachytí `api.listDevices()` před odpojením. |
| <a id="symbol-0243f17d052b6d97"></a>`SYMBOL-0243f17d052b6d97` · 425–432 | `main.@testWidgets:16.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.16 `main.@testWidgets:16`](#symbol-f3c89498a208c6cb) | Vrátí seznam se zařízením 7, modelem `venusq2` a posledním kontaktem před 4 min. |
| <a id="symbol-97de9e9f6ffe5838"></a>`SYMBOL-97de9e9f6ffe5838` · 434 | `main.@testWidgets:16.@thenAnswer:2`, odpověď `thenAnswer` | [případ 7.16 `main.@testWidgets:16`](#symbol-f3c89498a208c6cb) | Nic nevrátí (úspěšné odpojení). |
| <a id="symbol-f44fc4cc5f73d1ee"></a>`SYMBOL-f44fc4cc5f73d1ee` · 434 | `main.@testWidgets:16.@when:2`, mock `when` | [případ 7.16 `main.@testWidgets:16`](#symbol-f3c89498a208c6cb) | Zachytí `api.revokeDevice(7)`. |
| <a id="symbol-785896793e099b77"></a>`SYMBOL-785896793e099b77` · 454 | `main.@testWidgets:16.@when:3`, mock `when` | [případ 7.16 `main.@testWidgets:16`](#symbol-f3c89498a208c6cb) | Zachytí `api.listDevices()` po odpojení. |
| <a id="symbol-0028bc9efae6cd14"></a>`SYMBOL-0028bc9efae6cd14` · 455 | `main.@testWidgets:16.@thenAnswer:3`, odpověď `thenAnswer` | [případ 7.16 `main.@testWidgets:16`](#symbol-f3c89498a208c6cb) | Vrátí prázdný seznam zařízení. |
| <a id="symbol-ec0cd2c07ce8dd94"></a>`SYMBOL-ec0cd2c07ce8dd94` · 459 | `main.@testWidgets:16.@verify:1`, ověření `verify` | [případ 7.16 `main.@testWidgets:16`](#symbol-f3c89498a208c6cb) | Volání `api.revokeDevice(7)`. |
| <a id="symbol-7870f4da60f6c3b8"></a>`SYMBOL-7870f4da60f6c3b8` · 37 | `main.@setUp:1.@when:1`, mock `when` | [registrace `main.@setUp:1`](#symbol-24766f498b327aea) | Zachytí `hc.isAvailable()`. |
| <a id="symbol-e9f73e681df02cee"></a>`SYMBOL-e9f73e681df02cee` · 37 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-24766f498b327aea) | Vrátí `false`. |
| <a id="symbol-b615ed8ccab55dd1"></a>`SYMBOL-b615ed8ccab55dd1` · 38 | `main.@setUp:1.@when:2`, mock `when` | [registrace `main.@setUp:1`](#symbol-24766f498b327aea) | Zachytí `hc.getCachedData()`. |
| <a id="symbol-526e216802108963"></a>`SYMBOL-526e216802108963` · 38 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-24766f498b327aea) | Vrátí `null`. |
| <a id="symbol-379b1a47bb17e45a"></a>`SYMBOL-379b1a47bb17e45a` · 64–67 | `main.pumpPage.@addTearDown:1`, úklid `addTearDown` | [helper `main.pumpPage`](#symbol-313a3fae860c1a72) | Vrátí velikost plátna a poměr pixelů na výchozí hodnoty. |
| <a id="symbol-ec7c634f50fc6b3a"></a>`SYMBOL-ec7c634f50fc6b3a` · 90–93 | `main.@testWidgets:1.@openUrl:1`, callback `openUrl` | [případ 8.1 `main.@testWidgets:1`](#symbol-bcb3efd1049cef7e) | Uloží adresu do `opened` a vrátí `true`. |
| <a id="symbol-a80c539d9c3aff23"></a>`SYMBOL-a80c539d9c3aff23` · 106 | `main.@testWidgets:2.@openUrl:1`, callback `openUrl` | [případ 8.2 `main.@testWidgets:2`](#symbol-bbbf78bb96541239) | Vrátí `false`. |
| <a id="symbol-66d509238ad49b8b"></a>`SYMBOL-66d509238ad49b8b` · 120 | `main.@testWidgets:3.@openUrl:1`, callback `openUrl` | [případ 8.3 `main.@testWidgets:3`](#symbol-e5989d44f3e01976) | Vyhodí `Exception`. |
| <a id="symbol-f376ce2ab86666a8"></a>`SYMBOL-f376ce2ab86666a8` · 137 | `main.@testWidgets:4.@when:1`, mock `when` | [případ 8.4 `main.@testWidgets:4`](#symbol-3a89c0fd3e512fbe) | Zachytí `hc.isAvailable()`. |
| <a id="symbol-caff80adfee51458"></a>`SYMBOL-caff80adfee51458` · 138 | `main.@testWidgets:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.4 `main.@testWidgets:4`](#symbol-3a89c0fd3e512fbe) | Vyhodí výjimku s textem `HC channel died`. |
| <a id="symbol-f3dcf53cf761a167"></a>`SYMBOL-f3dcf53cf761a167` · 156–159 | `main.@testWidgets:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.5 `main.@testWidgets:5`](#symbol-68e0cd07b104e428) | Zvýší čítač `calls` a vyhodí výjimku. |
| <a id="symbol-d73fdaabaab7deca"></a>`SYMBOL-d73fdaabaab7deca` · 156 | `main.@testWidgets:5.@when:1`, mock `when` | [případ 8.5 `main.@testWidgets:5`](#symbol-68e0cd07b104e428) | Zachytí `hc.isAvailable()`. |
| <a id="symbol-3e18099f92571a40"></a>`SYMBOL-3e18099f92571a40` · 23 | `_statusOf.@map:1`, projekce `map` | [helper `_statusOf`](#symbol-ad8a8cb249ca99d9) | Ze skupiny vezme `androidPermission`. |
| <a id="symbol-9eba51c276da702d"></a>`SYMBOL-9eba51c276da702d` · 32 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Vrátí `true`. |
| <a id="symbol-a960340954cb8ca6"></a>`SYMBOL-a960340954cb8ca6` · 32 | `main.@setUp:1.@when:1`, mock `when` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Zachytí `hc.isAvailable()`. |
| <a id="symbol-a79587b522efdb78"></a>`SYMBOL-a79587b522efdb78` · 33 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Vrátí `null`. |
| <a id="symbol-87c599ba86320a1f"></a>`SYMBOL-87c599ba86320a1f` · 33 | `main.@setUp:1.@when:2`, mock `when` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Zachytí `hc.getCachedData()`. |
| <a id="symbol-2ecc89e366459f86"></a>`SYMBOL-2ecc89e366459f86` · 34 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Vrátí `null`. |
| <a id="symbol-ab7203485d796dde"></a>`SYMBOL-ab7203485d796dde` · 34 | `main.@setUp:1.@when:3`, mock `when` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Zachytí `hc.fetchTodayData()`. |
| <a id="symbol-1449c2b551abe6e7"></a>`SYMBOL-1449c2b551abe6e7` · 35 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Nic nevrátí. |
| <a id="symbol-3b45917ae3ee068d"></a>`SYMBOL-3b45917ae3ee068d` · 35 | `main.@setUp:1.@when:4`, mock `when` | [registrace `main.@setUp:1`](#symbol-d397020c8dde9398) | Zachytí `hc.openSettings()`. |
| <a id="symbol-59e203e0554dffad"></a>`SYMBOL-59e203e0554dffad` · 58–61 | `main.pumpPage.@addTearDown:1`, úklid `addTearDown` | [helper `main.pumpPage`](#symbol-cc2e36b63bbfa041) | Vrátí velikost plátna a poměr pixelů na výchozí hodnoty. |
| <a id="symbol-ff1b4c1b60799b9b"></a>`SYMBOL-ff1b4c1b60799b9b` · 72 | `main.@group:1.@setUp:1.@when:1`, mock `when` | [registrace `main.@group:1.@setUp:1`](#symbol-2c3662b656b3cbb5) | Zachytí `hc.checkPermissions()`. |
| <a id="symbol-6270b2b05ee50c43"></a>`SYMBOL-6270b2b05ee50c43` · 73 | `main.@group:1.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-2c3662b656b3cbb5) | Vrátí `HealthConnectPermissionStatus.unknown` s důvodem `kanál mlčel`. |
| <a id="symbol-46fcc8501fa6f5e4"></a>`SYMBOL-46fcc8501fa6f5e4` · 99 | `main.@testWidgets:1.@when:1`, mock `when` | [případ 9.3 `main.@testWidgets:1`](#symbol-40e0214f61495fcf) | Zachytí `hc.checkPermissions()`. |
| <a id="symbol-c9e54b4a96dfb9f4"></a>`SYMBOL-c9e54b4a96dfb9f4` · 100 | `main.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.3 `main.@testWidgets:1`](#symbol-40e0214f61495fcf) | Vrátí [`_statusOf`](#symbol-ad8a8cb249ca99d9) s prázdnou množinou. |
| <a id="symbol-2925f2eb8cb1228e"></a>`SYMBOL-2925f2eb8cb1228e` · 112 | `main.@testWidgets:2.@when:1`, mock `when` | [případ 9.4 `main.@testWidgets:2`](#symbol-a26cf2c1b246fcf4) | Zachytí `hc.checkPermissions()`. |
| <a id="symbol-3a78649dae6812c6"></a>`SYMBOL-3a78649dae6812c6` · 113–118 | `main.@testWidgets:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.4 `main.@testWidgets:2`](#symbol-a26cf2c1b246fcf4) | Vrátí [`_statusOf`](#symbol-ad8a8cb249ca99d9) s kroky, spánkem, tepem a klidovým tepem. |
| <a id="symbol-2e8d36297f17384d"></a>`SYMBOL-2e8d36297f17384d` · 135 | `main.@testWidgets:3.@when:1`, mock `when` | [případ 9.5 `main.@testWidgets:3`](#symbol-660a827952dc6e26) | Zachytí `hc.checkPermissions()`. |
| <a id="symbol-758882a4afca3435"></a>`SYMBOL-758882a4afca3435` · 136 | `main.@testWidgets:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.5 `main.@testWidgets:3`](#symbol-660a827952dc6e26) | Vrátí [`_statusOf`](#symbol-ad8a8cb249ca99d9) se všemi skupinami. |
| <a id="symbol-30d75f95861428d6"></a>`SYMBOL-30d75f95861428d6` · 150 | `main.@testWidgets:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.6 `main.@testWidgets:4`](#symbol-ee94e9a6f9eb40bf) | Vrátí stav `nothing` (prázdná množina). |
| <a id="symbol-17fe84b178d759ed"></a>`SYMBOL-17fe84b178d759ed` · 150 | `main.@testWidgets:4.@when:1`, mock `when` | [případ 9.6 `main.@testWidgets:4`](#symbol-ee94e9a6f9eb40bf) | Zachytí `hc.checkPermissions()`. |
| <a id="symbol-a02e037589921be9"></a>`SYMBOL-a02e037589921be9` · 151 | `main.@testWidgets:4.@when:2`, mock `when` | [případ 9.6 `main.@testWidgets:4`](#symbol-ee94e9a6f9eb40bf) | Zachytí `hc.requestPermissions()`. |
| <a id="symbol-8a2d8e37df606da9"></a>`SYMBOL-8a2d8e37df606da9` · 152–156 | `main.@testWidgets:4.@thenAnswer:2`, odpověď `thenAnswer` | [případ 9.6 `main.@testWidgets:4`](#symbol-ee94e9a6f9eb40bf) | Vrátí `HealthConnectRequestResult` se stavem `nothing`, `changed` = `false` a `dialogUnavailable` = `false`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „vždy“, „nikdy“, „nesmí“ nebo „navždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje zdroj aplikace jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky a komentáře o auditech, rozhodnutích a stavu před opravou („dřív“, „Dnes spadne“, „na kódu před … by spadl“) jsou historické poznámky, ne výsledek této reference. Výjimkou je tvrzení hlavičky modulu 3, že je důvod uveden u každého testu: je ověřitelné ze zdroje a kód mu odporuje (FIND-D3-1991).

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulu 3 se liší od zmrazeného pinu a má posunuté rozsahy (zmrazený rozsah je u dotčených identit uveden jako historie); ostatní moduly odpovídají zmrazenému pinu. Přiřazení všech 308 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/presentation/pages/dashboard/dashboard_page.dart` (textové kontroly modulu 3) a strom `lib/` (modul 5). Nečetly se ani sdílené testovací helpery `test/helpers/mock_sync_service.dart` a `test/helpers/mock_user_settings_service.dart`, testový modul `v4_20_rozhodnuti_2026_09_26_test.dart` a serverový `backend/services/wearable_source_registry.py` zmíněné v komentářích. Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
