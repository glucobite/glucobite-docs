# Testy mobilu: nastavení a akcent, výživa dne, zásoby, navigace záložek, texty doplňku a kanál alarmu, omezovač hledání a HbA1c

**Vlastník oblasti:** vývoj / testy mobilního UI: cubit Nastavení, volba a barva akcentu, karta Výživa a rozsah Den ve Statistikách, životní cyklus stránky Zásob a text naskladnění, návrat záložek spodní lišty, texty „GlucoBite je doplněk“ a bez BLE, ztlumený kanál alarmu nízké glykémie, hláška omezovače hledání potravin a nejnovější HbA1c na Kartě pacienta.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `settings_cubit_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `5bc4eda02`). Odebrané registrace posunuly čítače `@…:N`: jméno, které na HEAD patří jiné registraci, popisuje registraci na HEAD a jména, která na HEAD neexistují, mají kartu „Vyřazená jednotka“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/settings/settings_cubit_test.dart` | `defff5bf25f13609942a86e4e6315b79ecb77e47cef1901a2b2c4675c71595b2` | 214 |
| `mobile/test/presentation/settings/vzhled_akcent_2026_09_30_test.dart` | `6b56ba6b47b561c950da982f6a63ce5d01c2e8825651ae53199a6a51d5e8be8e` | 108 |
| `mobile/test/presentation/statistiky_den_vyziva_2026_09_29_test.dart` | `34a85ed1cc631ea75b260e7f2bd6fb0015587dc95ae2e834ecf3656357fd1e47` | 246 |
| `mobile/test/presentation/supplies/supplies_page_lifecycle_test.dart` | `267f677f4f12677c43baf21e4392418ef73194209cd252ef9b15388f31d31c18` | 140 |
| `mobile/test/presentation/supplies/t1a_zasoby_text_2026_09_29_test.dart` | `6d5084a3c2df38ffc16ffc8c1693123d3a069de86fb4515e610fb04ff5536de1` | 55 |
| `mobile/test/presentation/t1a_menu_navigace_2026_09_29_test.dart` | `17475a986946e022f3a9640826ad60001832611033b14ab960937d8c8d15f821` | 317 |
| `mobile/test/presentation/t2a_akcent_zalozka_2026_09_30_test.dart` | `5f5e871775236c42513f2e76991ebcfb719b9cd4bbf0c76cd50c3d67c9ac317f` | 148 |
| `mobile/test/presentation/texty_doplnek_2026_09_25_test.dart` | `5a70c84894cf1e933acc4de33cc512a52895712bbd20ac9ab11e102c362a8825` | 463 |
| `mobile/test/presentation/u14_b3_omezovac_hledani_2026_10_18_test.dart` | `c4280afd16f6fce6f4593269dde7c0581b511af10390de98a212c3e27b22b317` | 129 |
| `mobile/test/presentation/u14_e5_hba1c_karta_pacienta_2026_10_18_test.dart` | `553621d8025190ceb03a800e238c804cbc9bd799edcb6453f220172b3840f81f` | 110 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Stav Nastavení](../mobile/nastaveni-stav.md) · [Vzhled a notifier](../mobile/vzhled-a-notifier.md) · [Karta výživy dne](../mobile/karta-vyzivy-dne.md) · [Inzulinové statistiky](../mobile/inzulinove-statistiky-ui.md) · [Stránka Zásob](../mobile/zasoby-stranka.md) · [Navigace záložek](../mobile/navigace-zalozek-a-navrat.md) · [Hlavní rámec](../mobile/hlavni-ramec.md) · [Alarm a nerušit](../mobile/alarm-dnd.md) · [Hledání potravin](../mobile/hledani-potravin.md) · [Nejnovější HbA1c](../mobile/nejnovejsi-hba1c.md)

Deset mobilních testových modulů hlídá cubit Nastavení (načtení a změny voleb), volbu akcentu a jeho promítnutí do záložky a karty Garmin bez změny barev glykémie a dat inzulinu, kartu Výživa s neúplnými daty a rozsah Den ve Statistikách, odchod ze stránky Zásob během operace a text naskladnění, návrat záložek spodní lišty bez ztráty rozpracovaného formuláře, texty „GlucoBite je doplněk“ a bez slibu BLE, rozhodnutí o ztlumeném kanálu alarmu nízké glykémie, hlášku omezovače hledání potravin a výběr nejnovějšího HbA1c. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o alarmech, neznámých hodnotách a barvě glykémie

Žádný z testů nedokládá spolehlivost alarmů ani správnost zobrazených hodnot obecně. S alarmy, s tím, že neznámá hodnota není nula, a s barvou glykémie souvisí jen několik konkrétních asercí:

- [Modul 8, případ 8.3](#symbol-4849cd2deb74b74e): česká, anglická a slovenská poznámka k prioritě alarmů neslibuje alarmy ze všech senzorů a obsahuje „doplněk“ (`add-on`, `doplnok`).
- [Modul 8, případ 8.13](#symbol-73a3dd0eb9198d26): ztlumený kanál alarmu nízké glykémie se po obnovení hlásí jako ztlumený, dotaz jde na kanál alarmu a nastavení kanálu se neotevře; případy 8.9–8.12 zkoušejí čisté rozhodnutí o slyšitelnosti.
- [Modul 8, případ 8.15](#symbol-2c8dc7f0a3a05105): stará nativní strana bez rozhraní kanálu dá „nevíme“ (`null`) bez falešného varování.
- [Modul 3, případ 3.1](#symbol-83426c73466fd6b7): karta Výživa při neúplných datech ukáže „nejméně 300 kcal“ a text `300 kcal` ani `0 g` samotný neukáže.
- [Modul 10, případ 10.5](#symbol-bc9a12396bf38b9b): bez jakékoli hodnoty HbA1c je text pomlčka s důvodem a neobsahuje `0 %`.
- [Modul 2, případ 2.2](#symbol-32135640b4a64d96): hodnota glykémie 3,0 mmol/l má po změně akcentu barvu `DT.gluLow`.
- [Modul 7, případ 7.3](#symbol-6125f77e88d85128): pevná měď v přehledu zůstává jen na řádcích povolených pro data inzulinu (textová kontrola zdroje).

Ostatní moduly (Nastavení, navigace, Zásoby, hledání potravin) alarmy ani neznámé hodnoty neověřují; patří sem jako testy mobilního UI téže dávky. Prahy alarmů v modulu 1 jsou jen hodnoty stavu cubitu, nehodnotí se jako doporučení. Syntetické jméno předvyplněné ve formuláři modulu 6 se na stránce, v registru ani v doprovodné evidenci neopisuje; evidence ho drží jen jako otisk SHA-256.

V souborech je 260 evidovaných identit: 54 terminálních test cases, 58 vlastních pomocných definic (atrapy a třídy na oko s konstruktory a metodami, funkce modulu a lokální funkce `main`, skupiny a případu), 27 registračních kořenů (mobilní `main`, jejich skupiny, `setUp` a `tearDown`) a 121 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (prahy alarmů v modulu 1, ukázka 3,0 mmol/l v modulu 2), HbA1c v % nebo v mmol/mol podle laboratorní jednotky (modul 10, bez přepočtu), energie v kcal a živiny v g (modul 3), čas v ms nebo s. Dávky inzulinu v U se v testech nezadávají. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation) — zónová barva hodnoty glykémie pod spodní mezí ve widgetu `BigGlucoseReadout` (modul 2, případ 2).
- [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md) — denní souhrn výživy ze serveru (`VyzivaDne.zeServeru`) nebo z prázdného seznamu záznamů (`vyzivaDneZeZaznamu`) a jeho zobrazení s počtem jídel s údaji, spodní mezí „nejméně“ a neznámou hodnotou místo nuly; energie v kcal, živiny v g (modul 3, případy 1, 2 a 4).
- [CALC-SUPPLIES-UI-FORM](../../technika/zasoby-tok.md#stock-prompt-member) — naskladňovací dialog `showSupplyStockPrompt` jako člen formulářového kontraktu zásob; případ ověřuje jen texty otázky a popisku množství náplní nebo per (modul 5, případ 1).
- [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md) — obnova nebo reset cílové větve po klepnutí na záložku přes `TabNavigace.onTabTapped` včetně rozpoznání rozpracované stránky (modul 6, případy 1–8).
- [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md) — rozhodnutí o slyšitelnosti kanálu alarmu nízké glykémie (`AlarmDndService.evaluateChannelAudible`) a z něj odvozené `channelAudible` a `channelMuted` po `refresh` (modul 8, případy 9–16).

Ostatní případy a volání `blocTest` (stav Nastavení, akcent, štítek zdroje výživy v případu 3.3, životní cyklus stránky Zásob, texty lokalizací, otevření nastavení a widget varování kanálu alarmu, omezovač hledání a HbA1c) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `settings_cubit_test.dart`

**Zdroj:** `mobile/test/presentation/settings/settings_cubit_test.dart`

Případy a volání `blocTest` zkoušejí skutečný [`SettingsCubit`](../mobile/nastaveni-stav.md#symbol-9aa49a8e695f4403) se stavem [`SettingsState`](../mobile/nastaveni-stav.md#symbol-59d4a636843208af); cubit sestavuje lokální funkce [`main.createCubit`](#symbol-7218190157dc77c3) s atrapami [`AuthRepository`](../mobile/prihlaseni.md#symbol-5aec147b4b7bd10a), `AppSettingsNotifier` a [`ProfileRepository`](../mobile/profil-klient-a-stav.md#symbol-37b3e54a23ffa480), se skutečnou instancí [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) a s dvojníkem služby nastavení ze sdíleného helperu `createMockUserSettingsService` (`test/helpers/mock_user_settings_service.dart`, mimo dávku, nečten). Komentář na ř. 27–29 uvádí, že výchozí hodnoty pro metody služby nastavení (podle komentáře produkční) drží tento sdílený helper. Skupina vedle obyčejných případů `test` obsahuje volání `blocTest`, která v inventáři nemají vlastní identitu; jejich callbacky `seed`, `act`, `expect` a `verify` jsou evidované jako vnořené closure skupiny. Komentář na ř. 138–140 je historická poznámka o odstraněném případu.

### Dohledatelné test cases

<a id="symbol-bf321e64c2b8aafb"></a>
#### 1.1 Nový cubit začíná ve stavu načítání

**ID:** `SYMBOL-bf321e64c2b8aafb` · **Volání `test`:** ř. 53 · **Callback:** `53–57` · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `initial state isLoading`

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3).

**Požadovaný assert contract:** `cubit.state.isLoading` je `true`; cubit se potom zavře.

**Meze:** Ostatní pole počátečního stavu se nekontrolují. Vazba: nastavení cubitu nemají vlastní CALC kartu; případ ověřuje jen stav a volání atrap, žádný výpočet.

<a id="symbol-a761175ca5469d7a"></a>
#### 1.2 Odhlášení zavolá repozitář přihlášení

**ID:** `SYMBOL-a761175ca5469d7a` · **Volání `test`:** ř. 200 · **Callback:** `200–205` · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `logout calls auth repository`

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3); stub `mockAuth.logout()` z registrace `setUp` se dokončí bez hodnoty. Případ čeká na `cubit.logout()`.

**Požadovaný assert contract:** `mockAuth.logout()` proběhl právě jednou (`verify(...).called(1)`).

**Meze:** Stav cubitu, navigace ani mazání místních dat po odhlášení se nekontrolují. Vazba: nastavení cubitu nemají vlastní CALC kartu; případ ověřuje jen stav a volání atrap, žádný výpočet.

<a id="symbol-53fa626e7dfefb5e"></a>
#### 1.3 Reset průvodce zavolá službu nastavení

**ID:** `SYMBOL-53fa626e7dfefb5e` · **Volání `test`:** ř. 207 · **Callback:** `207–212` · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `resetWizard calls settings service`

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3); případ čeká na `cubit.resetWizard()`.

**Požadovaný assert contract:** `mockSettings.resetWizard()` proběhl právě jednou.

**Meze:** Chování dvojníka služby určuje sdílený helper mimo dávku; stav cubitu se nekontroluje. Vazba: nastavení cubitu nemají vlastní CALC kartu; případ ověřuje jen stav a volání atrap, žádný výpočet.

### Registrace `blocTest` bez vlastní identity

Volání `blocTest` (balík bloc_test) nemají ve zmrazeném inventáři vlastní identitu ani klíč C1; inventář eviduje jen jejich callbacky `seed`, `act`, `expect` a `verify` (a vnořené výběry pro `having` a `verify`) jako vnořené closure skupiny. Proto je každé volání níže popsané bez vlastní kotvy, s odkazy na své callbacky s ID. `blocTest` sestaví cubit přes `build`, nastaví počáteční stav `seed`, provede `act`, porovná vydané stavy se seznamem `expect` a nakonec spustí `verify`.

#### 1.B1 Načtení nastavení vydá stav načítání a potom načtené hodnoty

**Volání `blocTest`:** ř. 59–74 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `loadSettings populates all fields` · **Callbacky s ID:** [`main.@group:1.@act:1`](#symbol-079400d7560ce00c), [`main.@group:1.@expect:1`](#symbol-99197259c5dbd1fd), [`main.@group:1.@expect:1.@having:1`](#symbol-7008f1660cb516f9), [`main.@group:1.@expect:1.@having:2`](#symbol-00177e392622ffa7), [`main.@group:1.@expect:1.@having:3`](#symbol-8d92be1f64652d43), [`main.@group:1.@expect:1.@having:4`](#symbol-d0e7b7aefee0775d), [`main.@group:1.@expect:1.@having:5`](#symbol-5507d3ea51d98b3e), [`main.@group:1.@expect:1.@having:6`](#symbol-c41f0b2666cb3927)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) bez počátečního stavu; akce `cubit.loadSettings()`.

**Požadovaný assert contract:** Cubit vydá právě tyto stavy v tomto pořadí: nejprve stav s `isLoading` = `true`, potom stav s `isLoading` = `false`, `language` = `cs`, `glucoseUnit` = `mmol/L`, `alarmHypoThreshold` = 3.9 (mmol/l) a `alarmHyperThreshold` = 10.0 (mmol/l).

**Meze:** Název slibuje „všechna pole“, kontrolují se jen pole uvedená výše. Hodnoty pocházejí z dvojníka služby nastavení ze sdíleného helperu (mimo dávku); test je jen porovná, neověřuje, že jde o produkční výchozí hodnoty. Prahy se nehodnotí jako klinická doporučení. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B2 Změna jazyka se projeví ve stavu a předá se notifieru

**Volání `blocTest`:** ř. 76–87 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setLanguage updates and persists` · **Callbacky s ID:** [`main.@group:1.@seed:1`](#symbol-69e18d2a468a702d), [`main.@group:1.@act:2`](#symbol-fd593cdfc451205c), [`main.@group:1.@expect:2`](#symbol-8528690535d00ad1), [`main.@group:1.@expect:2.@having:1`](#symbol-c3c0fd270d632368), [`main.@group:1.@verify:1`](#symbol-7be469113de77650), [`main.@group:1.@verify:1.@verify:1`](#symbol-680c66ae395d85ee)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setLanguage('en')`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `language` = `en`; `mockAppNotifier.setLocale('en')` proběhl právě jednou.

**Meze:** Uložení do služby nastavení se nekontroluje; „persists“ v názvu dokládá jen volání notifieru. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B3 Změna režimu motivu se projeví ve stavu a předá se notifieru

**Volání `blocTest`:** ř. 89–100 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setThemeMode updates and persists` · **Callbacky s ID:** [`main.@group:1.@seed:2`](#symbol-658e961850e3fd36), [`main.@group:1.@act:3`](#symbol-35fbde2fbf324604), [`main.@group:1.@expect:3`](#symbol-e9f7de4f4010bdfa), [`main.@group:1.@expect:3.@having:1`](#symbol-6eddfb093b49b3fb), [`main.@group:1.@verify:2`](#symbol-9c9428d89b5c0ec7), [`main.@group:1.@verify:2.@verify:1`](#symbol-7f80b7758a361bfd)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setThemeMode('dark')`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `themeMode` = `dark`; `mockAppNotifier.setThemeMode('dark')` proběhl právě jednou.

**Meze:** Uložení do služby nastavení se nekontroluje; jiné režimy se nezkoušejí. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B4 Vypnutí alarmu nízké glykémie se projeví ve stavu a uloží

**Volání `blocTest`:** ř. 102–114 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setAlarmHypoEnabled toggles off` · **Callbacky s ID:** [`main.@group:1.@seed:3`](#symbol-de23be07192c06dc), [`main.@group:1.@act:4`](#symbol-61a71a411e49cf17), [`main.@group:1.@expect:4`](#symbol-57225942dfe815de), [`main.@group:1.@expect:4.@having:1`](#symbol-9da62ce214f7b4e6), [`main.@group:1.@verify:3`](#symbol-c65e4b59b7303f63), [`main.@group:1.@verify:3.@verify:1`](#symbol-44be1c55edba1277)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setAlarmHypoEnabled(false)`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `alarmHypoEnabled` = `false`; `mockSettings.setAlarmHypoEnabled(false)` proběhl právě jednou.

**Meze:** Plánování alarmů ani jiné stavy se nekontrolují. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B5 Změna prahu nízké glykémie se projeví ve stavu

**Volání `blocTest`:** ř. 116–125 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setAlarmHypoThreshold updates value` · **Callbacky s ID:** [`main.@group:1.@seed:4`](#symbol-6eb3a3cac1cd76d9), [`main.@group:1.@act:5`](#symbol-972466e28eed68a2), [`main.@group:1.@expect:5`](#symbol-e41966cede9853f2), [`main.@group:1.@expect:5.@having:1`](#symbol-c56534e3b0b26f7d)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setAlarmHypoThreshold(3.5)` (mmol/l).

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `alarmHypoThreshold` = 3.5 (mmol/l).

**Meze:** Uložení do služby nastavení ani meze prahu se nekontrolují. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B6 Změna prahu vysoké glykémie se projeví ve stavu

**Volání `blocTest`:** ř. 127–136 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setAlarmHyperThreshold updates value` · **Callbacky s ID:** [`main.@group:1.@seed:5`](#symbol-216970899601766a), [`main.@group:1.@act:6`](#symbol-8b987b0c8b63d463), [`main.@group:1.@expect:6`](#symbol-9113fb11b85ea234), [`main.@group:1.@expect:6.@having:1`](#symbol-229e82f2dcadba4d)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setAlarmHyperThreshold(12.0)` (mmol/l).

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `alarmHyperThreshold` = 12.0 (mmol/l).

**Meze:** Uložení do služby nastavení ani meze prahu se nekontrolují. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B7 Zapnutí biometrického přihlášení se projeví ve stavu

**Volání `blocTest`:** ř. 142–151 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setBiometricAuthEnabled toggles on` · **Callbacky s ID:** [`main.@group:1.@seed:6`](#symbol-a4485e243830c667), [`main.@group:1.@act:7`](#symbol-74eb35f82c4c24ae), [`main.@group:1.@expect:7`](#symbol-c92b7bb633c969e5), [`main.@group:1.@expect:7.@having:1`](#symbol-39c672d41e12c535)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setBiometricAuthEnabled(true)`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `biometricAuthEnabled` = `true`.

**Meze:** Uložení ani dostupnost biometrie na zařízení se nekontrolují. Komentář ř. 138–140 nad voláním je historická poznámka o odstraněném případu přepínače hlášení pádů. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B8 Změna typu senzoru se projeví ve stavu a uloží

**Volání `blocTest`:** ř. 153–165 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setSensorType updates and persists` · **Callbacky s ID:** [`main.@group:1.@seed:7`](#symbol-8dcf638228ba62b5), [`main.@group:1.@act:8`](#symbol-7ca7f4273b84b757), [`main.@group:1.@expect:8`](#symbol-f23198dd089caa1d), [`main.@group:1.@expect:8.@having:1`](#symbol-2d8ee2f722cbda59), [`main.@group:1.@verify:4`](#symbol-b63fe88fbe4c2814), [`main.@group:1.@verify:4.@verify:1`](#symbol-f1ea1f56f1709c8c)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setSensorType('libre3')`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `sensorType` = `libre3`; `mockSettings.setSensorType('libre3')` proběhl právě jednou.

**Meze:** Jiné typy senzoru se nezkoušejí. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B9 Změna typu pera se projeví ve stavu

**Volání `blocTest`:** ř. 167–176 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setPenType updates and persists` · **Callbacky s ID:** [`main.@group:1.@seed:8`](#symbol-fcba1234fd915ca3), [`main.@group:1.@act:9`](#symbol-04cffe5122151d58), [`main.@group:1.@expect:9`](#symbol-594d3fd2d3f11483), [`main.@group:1.@expect:9.@having:1`](#symbol-2a494e26dd50fcfd)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setPenType('novopen6')`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `penType` = `novopen6`.

**Meze:** Název slibuje i uložení („persists“), volání `verify` tu ale chybí; uložení do služby nastavení se nekontroluje. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B10 Vypnutí alarmu rychlého vzestupu se projeví ve stavu

**Volání `blocTest`:** ř. 178–187 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setAlarmRapidRiseEnabled toggles` · **Callbacky s ID:** [`main.@group:1.@seed:9`](#symbol-26abddfe07c3f1b5), [`main.@group:1.@act:10`](#symbol-d00242ef86a57e51), [`main.@group:1.@expect:10`](#symbol-1706da7a633e6738), [`main.@group:1.@expect:10.@having:1`](#symbol-6ee08e7e32b5d67d)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setAlarmRapidRiseEnabled(false)`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `alarmRapidRiseEnabled` = `false`.

**Meze:** Uložení do služby nastavení se nekontroluje. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

#### 1.B11 Vypnutí alarmu rychlého poklesu se projeví ve stavu

**Volání `blocTest`:** ř. 189–198 · **Skupina:** [`main.@group:1`](#symbol-d40030ef4c368992) · **Původní název:** `setAlarmRapidFallEnabled toggles` · **Callbacky s ID:** [`main.@group:1.@seed:10`](#symbol-41605ad594d5c684), [`main.@group:1.@act:11`](#symbol-e0460cd0b85f9509), [`main.@group:1.@expect:11`](#symbol-dab949c6ce31625f), [`main.@group:1.@expect:11.@having:1`](#symbol-40fe4503b631e20a)

**Příprava:** Cubit z [`main.createCubit`](#symbol-7218190157dc77c3) (`build`) s počátečním stavem `const SettingsState(isLoading: false)` (`seed`); akce `cubit.setAlarmRapidFallEnabled(false)`.

**Požadovaný assert contract:** Cubit vydá právě 1 stav s `alarmRapidFallEnabled` = `false`.

**Meze:** Uložení do služby nastavení se nekontroluje. Vazba: nastavení cubitu nemají vlastní CALC kartu; volání ověřuje jen vydaný stav a volání atrap, žádný výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-63a9ab273daa9b33"></a>
#### `MockAuthRepository`

**ID:** `SYMBOL-63a9ab273daa9b33` · **Umístění:** `14` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující [`AuthRepository`](../mobile/prihlaseni.md#symbol-5aec147b4b7bd10a). Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-e60e81155fc18524), [`main.@setUp:1`](#symbol-eea7f12c31fd4c02).

<a id="symbol-1234051cbb36e3f8"></a>
#### `MockAppSettingsNotifier`

**ID:** `SYMBOL-1234051cbb36e3f8` · **Umístění:** `16` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující `AppSettingsNotifier`. Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-e60e81155fc18524), [`main.@setUp:1`](#symbol-eea7f12c31fd4c02).

<a id="symbol-8b1fdae16a5afc58"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-8b1fdae16a5afc58` · **Umístění:** `18` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující [`ProfileRepository`](../mobile/profil-klient-a-stav.md#symbol-37b3e54a23ffa480). Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-e60e81155fc18524), [`main.@setUp:1`](#symbol-eea7f12c31fd4c02).

<a id="symbol-e60e81155fc18524"></a>
#### `main`

**ID:** `SYMBOL-e60e81155fc18524` · **Umístění:** `20–214` · **Role:** registrační kořen

Registrační kořen; deklaruje `late` proměnné `mockSettings`, `mockAuth`, `mockAppNotifier` a `mockProfileRepo`. Lokální `void main()` registruje `setUp` a 1 skupinu a definuje lokální funkci [`main.createCubit`](#symbol-7218190157dc77c3); volajícím je testovací framework.

<a id="symbol-eea7f12c31fd4c02"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-eea7f12c31fd4c02` · **Volání:** ř. 26 · **Umístění:** `26–42` · **Role:** registrační kořen

Před každým případem i voláním `blocTest`: `mockSettings` ze sdíleného helperu `createMockUserSettingsService` (mimo dávku, nečten), nové atrapy [`MockAuthRepository`](#symbol-63a9ab273daa9b33), [`MockAppSettingsNotifier`](#symbol-1234051cbb36e3f8) a [`MockProfileRepository`](#symbol-8b1fdae16a5afc58); stub `updateProfile` vrátí prázdnou mapu, stuby `logout`, `setLocale` a `setThemeMode` se dokončí bez hodnoty. Komentář ř. 27–29 uvádí, že výchozí hodnoty pro metody služby nastavení drží sdílený helper.

<a id="symbol-7218190157dc77c3"></a>
#### `main.createCubit`

**ID:** `SYMBOL-7218190157dc77c3` · **Umístění:** `44–50` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-e60e81155fc18524)

Lokální funkce `main`: vrátí nový [`SettingsCubit`](../mobile/nastaveni-stav.md#symbol-9aa49a8e695f4403) s `mockSettings`, `mockAuth`, `mockAppNotifier`, novou instancí [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) a `mockProfileRepo`. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu; dále registrace [`main.@group:1`](#symbol-d40030ef4c368992). Volání `blocTest` ve skupině ji předávají jako `build`.

<a id="symbol-d40030ef4c368992"></a>
#### `main.@group:1`

**ID:** `SYMBOL-d40030ef4c368992` · **Volání:** ř. 52 · **Umístění:** `52–213` · **Role:** registrační kořen

Skupina `SettingsCubit` registruje 3 případy (č. 1.1, 1.2, 1.3); dále obsahuje 11 volání `blocTest` bez vlastní identity (č. 1.B1–1.B11).

## Modul 2: `vzhled_akcent_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/settings/vzhled_akcent_2026_09_30_test.dart`

Případy 2.1 a 2.2 vkládají [`_app`](#symbol-ba49a72c301a0ff6) s dlaždicí [`AccentColorTile`](../mobile/vzhled-a-notifier.md#symbol-188eacb2a291e74e) a ukázkou [`BigGlucoseReadout`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-a97bde2554269f7f) nad skutečným [`AppSettingsNotifier`](../mobile/vzhled-a-notifier.md#symbol-80d4ccac95a14137) (s dvojníkem služby nastavení ze sdíleného helperu `createMockUserSettingsService`, mimo dávku, nečten) a s prázdnými `SharedPreferences`; čtou [`AccentPreset`](../mobile/vzhled-a-notifier.md#symbol-8811a56b9a432bc0), [`AccentStore`](../mobile/vzhled-a-notifier.md#symbol-787ff9ebbc885960) a [`AccentPalette`](../mobile/vzhled-a-notifier.md#symbol-889a42d623e62d32). Případ 2.3 čte zdroj `lib/presentation/pages/settings/settings_page.dart` jako text (relativně k pracovnímu adresáři `mobile`). Hlavička souboru (ř. 1–8, obyčejné komentáře) uvádí záměr T1-F, nové klíče lokalizace a historickou poznámku „Dnes spadne“; jde o tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-4badc4f21c2a7eb0"></a>
#### 2.1 Dlaždice Vzhled ukazuje výchozí měděný akcent

**ID:** `SYMBOL-4badc4f21c2a7eb0` · **Volání `testWidgets`:** ř. 58 · **Callback:** `58–64` · **Původní název:** `dlaždice ukazuje výchozí měděnou`

**Příprava:** [`_app`](#symbol-ba49a72c301a0ff6) s notifierem z registrace `setUp`; `pumpAndSettle`.

**Požadovaný assert contract:** Dlaždice s klíčem `AccentColorTile.tileKey` je jednou, text `Vzhled` jednou a text `Barva zvýraznění: Měděná (výchozí)` jednou.

**Meze:** Barva dlaždice ani tématu se nekontroluje, jen texty. Vazba: volba akcentu nemá vlastní CALC kartu; případ ověřuje jen zobrazení, uložení volby a téma.

<a id="symbol-32135640b4a64d96"></a>
#### 2.2 Výběr nabízí předvolby akcentu bez světlého režimu a volba se projeví hned

**ID:** `SYMBOL-32135640b4a64d96` · **Volání `testWidgets`:** ř. 66 · **Callback:** `68–97` · **Zmrazený rozsah (historie):** `68–96` · **Původní název:** `výběr nabízí 5 barev, ⛔ žádný „Světlý režim"; volba se projeví hned`

**Příprava:** [`_app`](#symbol-ba49a72c301a0ff6) s notifierem; klepnutí na dlaždici, potom na volbu s klíčem `t1f-accent-teal`.

**Požadovaný assert contract:** Pro předvolby z `AccentPreset.values` je jednou volba s klíčem `t1f-accent-<id>`; texty `Světlý režim` a `Systémový` nejsou. Po volbě je `notifier.accent` = `AccentPreset.teal`, v `SharedPreferences` je pod `AccentStore.prefKey` hodnota `teal`, primární barva tématu u dlaždice je `AccentPalette.teal.accent` a text `Barva zvýraznění: Tyrkysová` je jednou. Text hodnoty glykémie `3,0` (3.0 mmol/l, desetinná čárka v češtině) má barvu `DT.gluLow`.

**Meze:** Počet 5 barev z názvu případ nepočítá; prochází jen `AccentPreset.values`. Spodní mez glykémie, vůči které je 3.0 mmol/l nízká, test nezadává; bere výchozí cíle widgetu. Jiné akcenty než tyrkysový se nezkoušejí. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-ea1ec3e777320f65"></a>
#### 2.3 Stránka Nastavení má zapojenou dlaždici akcentu a nemá volbu světlého režimu

**ID:** `SYMBOL-ea1ec3e777320f65` · **Volání `test`:** ř. 99 · **Callback:** `99–107` · **Zmrazený rozsah (historie):** `98–106` · **Původní název:** `Nastavení: dlaždice akcentu je zapojená a volba „Světlý" pryč`

**Příprava:** Zdroj `lib/presentation/pages/settings/settings_page.dart` načtený jako text.

**Požadovaný assert contract:** Text obsahuje `AccentColorTile(notifier:` a neobsahuje `l10n.lightMode` ani `class _ThemeModeTile`.

**Meze:** Jde o textovou kontrolu zdroje, ne o běh stránky; komentář ř. 100 to zdůvodňuje počtem služeb, které stránka potřebuje. Vazba: textová kontrola zdroje stránky Nastavení; žádný výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-ba49a72c301a0ff6"></a>
#### `_app`

**ID:** `SYMBOL-ba49a72c301a0ff6` · **Umístění:** `26–46` · **Role:** pomocná definice

Doc komentář na ř. 26–27, deklarace na ř. 28: `ListenableBuilder` nad notifierem; při změně notifieru znovu sestaví `MaterialApp` v češtině s tématy `AppTheme.light` a `AppTheme.dark` z `notifier.accent.palette`, s `themeMode` z notifieru a se seznamem, ve kterém je [`AccentColorTile`](../mobile/vzhled-a-notifier.md#symbol-188eacb2a291e74e) a `const BigGlucoseReadout(value: 3.0)`. Podle výskytu jména ve zdroji ho používají 2 z 3 případů modulu (č. 2.1, 2.2).

<a id="symbol-398bf31239408966"></a>
#### `main`

**ID:** `SYMBOL-398bf31239408966` · **Umístění:** `48–108` · **Zmrazený rozsah (historie):** `48–107` · **Role:** registrační kořen

Registrační kořen; deklaruje `late` proměnnou `notifier`. Lokální `void main()` registruje `setUp` a 3 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-e6c480b863ba8fba"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-e6c480b863ba8fba` · **Volání:** ř. 51 · **Umístění:** `51–56` · **Role:** registrační kořen

Před každým případem: prázdné `SharedPreferences` a nový [`AppSettingsNotifier`](../mobile/vzhled-a-notifier.md#symbol-80d4ccac95a14137) s dvojníkem služby nastavení ze sdíleného helperu `createMockUserSettingsService` (mimo dávku, nečten).

## Modul 3: `statistiky_den_vyziva_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/statistiky_den_vyziva_2026_09_29_test.dart`

Skupina karty Výživa vkládá [`NutritionDayCard`](../mobile/karta-vyzivy-dne.md#symbol-7f3fa9f90ac17bd7) do obalu [`main.obal`](#symbol-14cd8d51fddce35f) a data dodává callbackem `nacist`: [`VyzivaDne.zeServeru`](../mobile/vyziva-jadro.md#symbol-bfa2cdcc548fe6cd) z mapy [`_denJson`](#symbol-91d7adf508dfed0f), [`vyzivaDneZeZaznamu`](../mobile/vyziva-jadro.md#symbol-ddc0df06918e9f17) bez záznamů, výjimka, nebo ručně složený [`VyzivaDne`](../mobile/vyziva-jadro.md#symbol-30504f05aff56895) se součty [`SoucetZiviny`](../mobile/vyziva-jadro.md#symbol-d22c820bbc4ecff6) a zdrojem [`ZdrojVyzivyDne`](../mobile/vyziva-jadro.md#symbol-cced16a9406bf410). Skupina Statistiky → Den vkládá [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6) nad databází v paměti; [`ApiClient`](../mobile/sitova-vrstva.md#symbol-c781aa91b6ca2af5) je atrapa [`_MockApiClient`](#symbol-35533ab200429be6) s `Dio`, jehož interceptor odpovídá místo serveru a zapisuje dotazované dny; očekávaný den skládá [`datumProServer`](../mobile/vyziva-jadro.md#symbol-2a6ed8f900ff304e). Doc komentář na ř. 1–9 před `library` popisuje záměr T2-C; věta „Dnes spadne“ je historická poznámka. Energie je v kcal, živiny v g.

### Dohledatelné test cases

<a id="symbol-83426c73466fd6b7"></a>
#### 3.1 Neúplná data dne: počet jídel s údaji, spodní mez kalorií a neznámé bílkoviny

**ID:** `SYMBOL-83426c73466fd6b7` · **Volání `testWidgets`:** ř. 59 · **Callback:** `60–80` · **Skupina:** [`main.@group:1`](#symbol-0663ac480e78ec6a) · **Původní název:** `⭐ 2 jídla, jedno bez kcal ⇒ „Z 2 jídel má údaje 1", „nejméně 300 kcal · 1 bez údaje", bílkoviny „nevím"`

**Příprava:** [`main.obal`](#symbol-14cd8d51fddce35f) kolem `NutritionDayCard` pro den 29. 9. 2026; `nacist` vrátí `VyzivaDne.zeServeru` z [`_denJson`](#symbol-91d7adf508dfed0f) se 2 jídly, z toho 1 úplné.

**Požadovaný assert contract:** Klíč `t2c_vyziva_neuplne` je jednou; text `Z 2 jídel má údaje 1.` jednou; text obsahující `nejméně 300 kcal` jednou; text obsahující `1 bez údaje` aspoň jednou; text `60 g` (sacharidy, úplné) jednou; text obsahující `nevím` jednou. Text `300 kcal` samotný ani text `0 g` nejsou (neúplný součet se nevydává za přesný a neznámé není 0).

**Meze:** Že `nevím` patří bílkovinám, je jen v názvu; aserce hledá text v celé kartě. Tuky a vláknina se samostatně nekontrolují. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-bd4485544ebad9b7"></a>
#### 3.2 Prázdný den ukáže „žádné jídlo“ místo nul a selhané načtení hlášku

**ID:** `SYMBOL-bd4485544ebad9b7` · **Volání `testWidgets`:** ř. 82 · **Callback:** `83–107` · **Skupina:** [`main.@group:1`](#symbol-0663ac480e78ec6a) · **Původní název:** `prázdný den ⇒ „žádné jídlo" (⛔ ne nuly); chyba ⇒ hláška`

**Příprava:** Karta pro den 29. 9. 2026, `nacist` vrátí `vyzivaDneZeZaznamu(d, const [])`; potom nová karta s `UniqueKey`, jejíž `nacist` vyhodí výjimku.

**Požadovaný assert contract:** Po prvním vložení je klíč `t2c_vyziva_zadne_jidlo` jednou a žádný text neobsahuje `0 kcal`; po druhém je klíč `t2c_vyziva_selhalo` jednou.

**Meze:** Text hlášky se nekontroluje, jen klíč; jiné nulové texty (například `0 g`) se u prázdného dne nehledají. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-3068011344df219e"></a>
#### 3.3 Dopočet výživy z telefonu je označený

**ID:** `SYMBOL-3068011344df219e` · **Volání `testWidgets`:** ř. 109 · **Callback:** `109–133` · **Skupina:** [`main.@group:1`](#symbol-0663ac480e78ec6a) · **Původní název:** `dopočet z telefonu je označený`

**Příprava:** Karta pro den 29. 9. 2026; `nacist` vrátí ručně složený `VyzivaDne` s 1 jídlem bez úplných údajů, sacharidy 20 g a zdrojem `ZdrojVyzivyDne.telefon`.

**Požadovaný assert contract:** Klíč `t2c_vyziva_z_telefonu` je jednou.

**Meze:** Text označení ani hodnoty živin se nekontrolují. Vazba: případ ověřuje jen štítek zdroje `telefon` u ručně složeného `VyzivaDne`; součty ani úplnost dne se tu nepočítají ani nekontrolují, takže vazba na CALC-NUTRITION-DAY (případy 3.1, 3.2 a 3.4) zde není.

<a id="symbol-ae86b1c0e1b1ba87"></a>
#### 3.4 Statistiky: výchozí rozsah není Den; Den ukáže výživu dneška, šipka zpět včerejšek a dopředu nejde

**ID:** `SYMBOL-ae86b1c0e1b1ba87` · **Volání `testWidgets`:** ř. 194 · **Callback:** `195–244` · **Skupina:** [`main.@group:2`](#symbol-e3e314f0b020d0c6) · **Původní název:** `⭐ výchozí je Týden; „Den" ⇒ karta Výživa za dnešek; ← ⇒ včera (nový dotaz), → dnes; do budoucna ⛔`

**Příprava:** Plocha 1200 × 4000 px s poměrem 1.0 (vrácení přes `addTearDown`); `MaterialApp` v češtině s `InsulinStatisticsPage`; po každém kroku [`main.@group:2.pumpni`](#symbol-61a5f4a0bdd265a8). Klepne na první text `Den`, potom na šipku `t2c_den_predchozi` a nakonec `t2c_den_dalsi`.

**Požadovaný assert contract:** Před volbou není klíč `t2c_statistiky_den`. Po volbě Den je jednou klíč `t2c_statistiky_den` a jednou `t2c_karta_vyziva`, popis `t2c_den_popis` je `Dnes`, poslední dotazovaný den je `datumProServer(DateTime.now())` a tlačítko `t2c_den_dalsi` nemá `onPressed`. Po šipce zpět je popis `Včera`, poslední dotazovaný den je předchozí kalendářní den a text `Z 2 jídel má údaje 1.` je jednou. Po šipce dopředu je popis znovu `Dnes`.

**Meze:** Výchozí rozsah Týden se dokládá jen nepřítomností klíče dne. Po návratu na dnešek se nový dotaz nekontroluje. Server nahrazuje interceptor `Dio` z registrace `setUp`. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

### Vlastní pomocné definice a registrace

<a id="symbol-35533ab200429be6"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-35533ab200429be6` · **Umístění:** `30` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující [`ApiClient`](../mobile/sitova-vrstva.md#symbol-c781aa91b6ca2af5). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@setUp:1`](#symbol-ec0fe6cb8bbcf3ae).

<a id="symbol-91d7adf508dfed0f"></a>
#### `_denJson`

**ID:** `SYMBOL-91d7adf508dfed0f` · **Umístění:** `32–45` · **Role:** pomocná definice

Vrátí mapu denní výživy ve tvaru serveru pro 2026-09-29 v pásmu Europe/Prague: `meal_count` = `jidel`, `fully_known_count` = `uplnych`, `is_complete` jen při shodě. Živiny: kcal součet 300 se známým 1 jídlem a `jidel − 1` neznámými; sacharidy součet 60 g se známými `jidel`; bílkoviny bez součtu (`null`) s neznámými `jidel`; tuky 5 g a vláknina 2 g s 1 známým a `jidel − 1` neznámými. Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 3.1); dále registrace [`main.@group:2.@setUp:1`](#symbol-ec0fe6cb8bbcf3ae).

<a id="symbol-d962f06f2cd2c564"></a>
#### `main`

**ID:** `SYMBOL-d962f06f2cd2c564` · **Umístění:** `47–246` · **Role:** registrační kořen

Registrační kořen; zavolá `TestWidgetsFlutterBinding.ensureInitialized` a vypne varování drift před více databázemi. Lokální `void main()` registruje 2 skupiny a definuje lokální funkci [`main.obal`](#symbol-14cd8d51fddce35f); volajícím je testovací framework.

<a id="symbol-14cd8d51fddce35f"></a>
#### `main.obal`

**ID:** `SYMBOL-14cd8d51fddce35f` · **Umístění:** `51–56` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-d962f06f2cd2c564)

Lokální funkce `main`: `MaterialApp` v češtině se `Scaffold`, jehož tělo je `SingleChildScrollView` kolem widgetu. Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 3.1, 3.2, 3.3).

<a id="symbol-0663ac480e78ec6a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-0663ac480e78ec6a` · **Volání:** ř. 58 · **Umístění:** `58–134` · **Role:** registrační kořen

Skupina `karta Výživa` registruje 3 případy (č. 3.1, 3.2, 3.3).

<a id="symbol-e3e314f0b020d0c6"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e3e314f0b020d0c6` · **Volání:** ř. 136 · **Umístění:** `136–245` · **Role:** registrační kořen

Skupina `Statistiky → Den` registruje `setUp`, `tearDown` a 1 případ (č. 3.4) a definuje lokální funkci [`main.@group:2.pumpni`](#symbol-61a5f4a0bdd265a8). Deklaruje `late` proměnné `db` a `dotazyNaDen`.

<a id="symbol-ec0fe6cb8bbcf3ae"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-ec0fe6cb8bbcf3ae` · **Volání:** ř. 140 · **Umístění:** `140–181` · **Role:** registrační kořen

Před každým případem skupiny: prázdné `SharedPreferences`; `AppDatabase.forTesting` nad `NativeDatabase.memory()`; prázdný seznam `dotazyNaDen`; `Dio` s interceptorem (closure `onRequest`); reset GetIt a registrace `AppDatabase`, `InsulinDoseDao` a `GlucoseReadingDao` nad touto databází; atrapa [`_MockApiClient`](#symbol-35533ab200429be6), jejíž getter `dio` vrací tento `Dio`, je registrovaná jako `ApiClient`.

<a id="symbol-d2bc8fca4c79cf91"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-d2bc8fca4c79cf91` · **Volání:** ř. 183 · **Umístění:** `183–186` · **Role:** registrační kořen

Po každém případu skupiny: reset GetIt a zavření databáze.

<a id="symbol-61a5f4a0bdd265a8"></a>
#### `main.@group:2.pumpni`

**ID:** `SYMBOL-61a5f4a0bdd265a8` · **Umístění:** `188–192` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-e3e314f0b020d0c6)

Lokální funkce skupiny: 8 snímků `pump` po 50 ms (místo `pumpAndSettle`). Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 3.4).

## Modul 4: `supplies_page_lifecycle_test.dart`

**Zdroj:** `mobile/test/presentation/supplies/supplies_page_lifecycle_test.dart`

Případy vkládají skutečnou [`SuppliesPage`](../mobile/zasoby-stranka.md#symbol-afc801a20dd1f24d) přes [`_app`](#symbol-49477dd694534760); [`SuppliesRepository`](../mobile/zasoby-tok.md#symbol-11733c8521b04768) nahrazuje atrapa [`MockSuppliesRepository`](#symbol-1dba3e7f5e4feb41) registrovaná v GetIt, jejíž [`SuppliesRepository.list`](../mobile/zasoby-tok.md#symbol-cbb2650cd81b831e) vrací [`_oneSupply`](#symbol-0ac494468cdcd7f8). Odpověď serveru na [`SuppliesRepository.consume`](../mobile/zasoby-tok.md#symbol-71b01d4a87a04bbf) nebo [`SuppliesRepository.delete`](../mobile/zasoby-tok.md#symbol-60705ba003af72f2) drží `Completer`, takže uživatel může stránku opustit dřív, než operace skončí. Hlavička na ř. 1–11 (obyčejné komentáře) popisuje hlídanou pojistku: `l10n` se má brát před `await` a `_snack` má mít kontrolu `mounted`; produkční stránka se nečetla, jde o tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-e82bd3b1f829c7e7"></a>
#### 4.1 Odchod ze stránky během odečtu jedné zásoby nezpůsobí výjimku

**ID:** `SYMBOL-e82bd3b1f829c7e7` · **Volání `testWidgets`:** ř. 67 · **Callback:** `68–93` · **Původní název:** `odchod ze stránky během „−1" nezpůsobí výjimku`

**Příprava:** Stub `consume` s libovolným id a klíčem idempotence vrátí `pending.future`; [`_app`](#symbol-49477dd694534760), klepnutí na ikonu `remove_circle_outline`, výměna stránky za prázdnou `MaterialApp` a potom `completeError` s výjimkou `offline`.

**Požadovaný assert contract:** `tester.takeException()` je `null`.

**Meze:** Že klepnutí opravdu zavolalo `consume`, se zde neověřuje, ani text případné hlášky. Komentář ř. 70 uvádí, že stránka posílá i klíč idempotence; stub ho přijme v libovolné podobě. Vazba: životní cyklus stránky zásob nemá CALC kartu; případ ověřuje jen nepřítomnost výjimky a volání repozitáře, ne zobrazení počtu nebo výdrže.

<a id="symbol-c9fd59ae671e50cb"></a>
#### 4.2 Odchod ze stránky během mazání nezpůsobí výjimku

**ID:** `SYMBOL-c9fd59ae671e50cb` · **Volání `testWidgets`:** ř. 95 · **Callback:** `96–113` · **Původní název:** `odchod ze stránky během mazání nezpůsobí výjimku`

**Příprava:** Stub `delete` s libovolným id vrátí `pending.future`; [`_app`](#symbol-49477dd694534760), klepnutí na ikonu `delete_outline`, výměna stránky za prázdnou a potom `completeError`.

**Požadovaný assert contract:** `tester.takeException()` je `null`.

**Meze:** Že klepnutí na ikonu opravdu zavolalo `delete` (a třeba neotevřelo jen potvrzovací dialog), případ neověřuje; kontroluje jen nepřítomnost výjimky. Vazba: životní cyklus stránky zásob nemá CALC kartu; případ ověřuje jen nepřítomnost výjimky a volání repozitáře, ne zobrazení počtu nebo výdrže.

<a id="symbol-6b9ba71f1ab8ad8a"></a>
#### 4.3 Úspěšný odečet jedné zásoby znovu načte seznam

**ID:** `SYMBOL-6b9ba71f1ab8ad8a` · **Volání `testWidgets`:** ř. 115 · **Callback:** `116–139` · **Původní název:** `happy path se nezměnil — po „−1" se seznam načte znovu`

**Příprava:** Stub `consume` vrátí mapu s `id` 1 a `quantity` 1; [`_app`](#symbol-49477dd694534760) a `pumpAndSettle`; klepnutí na `remove_circle_outline`.

**Požadovaný assert contract:** Po prvním vykreslení proběhl `repo.list()` právě jednou; po klepnutí proběhl `repo.consume(1, idempotencyKey: …)` právě jednou a `repo.list()` znovu právě jednou (komentář ř. 137: znovunačtení po úspěšné akci); `tester.takeException()` je `null`.

**Meze:** Nové zobrazené množství se nekontroluje. Vazba: životní cyklus stránky zásob nemá CALC kartu; případ ověřuje jen nepřítomnost výjimky a volání repozitáře, ne zobrazení počtu nebo výdrže.

### Vlastní pomocné definice a registrace

<a id="symbol-1dba3e7f5e4feb41"></a>
#### `MockSuppliesRepository`

**ID:** `SYMBOL-1dba3e7f5e4feb41` · **Umístění:** `24` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující [`SuppliesRepository`](../mobile/zasoby-tok.md#symbol-11733c8521b04768). Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-2de4a84e9fee9fe2), [`main.@setUp:1`](#symbol-bb3004cf90402dd5).

<a id="symbol-0ac494468cdcd7f8"></a>
#### `_oneSupply`

**ID:** `SYMBOL-0ac494468cdcd7f8` · **Umístění:** `26–35` · **Role:** pomocná definice

Doc komentář na ř. 26, deklarace na ř. 27: vrátí seznam s 1 zásobou inzulinu: `id` 1, `kind` `insulin`, `label` `Fiasp`, `quantity` 2 a `is_low` `false`. Že jde jen o klíče, které karta čte, tvrdí doc komentář; produkční stránka se nečetla. Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-bb3004cf90402dd5).

<a id="symbol-49477dd694534760"></a>
#### `_app`

**ID:** `SYMBOL-49477dd694534760` · **Umístění:** `37–42` · **Role:** pomocná definice

Konstantní `MaterialApp` v češtině s domovskou stránkou [`SuppliesPage`](../mobile/zasoby-stranka.md#symbol-afc801a20dd1f24d). Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-2de4a84e9fee9fe2"></a>
#### `main`

**ID:** `SYMBOL-2de4a84e9fee9fe2` · **Umístění:** `44–140` · **Role:** registrační kořen

Registrační kořen; zavolá `TestWidgetsFlutterBinding.ensureInitialized` a deklaruje `late` proměnnou `repo`. Lokální `void main()` registruje `setUp`, `tearDown` a 3 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-bb3004cf90402dd5"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-bb3004cf90402dd5` · **Volání:** ř. 49 · **Umístění:** `49–58` · **Role:** registrační kořen

Před každým případem: prázdné `SharedPreferences`, nová atrapa [`MockSuppliesRepository`](#symbol-1dba3e7f5e4feb41); v GetIt odregistruje případný starý `SuppliesRepository` a zaregistruje atrapu; stub `repo.list()` vrátí [`_oneSupply`](#symbol-0ac494468cdcd7f8).

<a id="symbol-4095c8e5ebf10ef9"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-4095c8e5ebf10ef9` · **Volání:** ř. 60 · **Umístění:** `60–65` · **Role:** registrační kořen

Po každém případu odregistruje `SuppliesRepository` z GetIt, je-li registrovaný.

## Modul 5: `t1a_zasoby_text_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/supplies/t1a_zasoby_text_2026_09_29_test.dart`

Jediný případ otevře naskladňovací dialog [`showSupplyStockPrompt`](../mobile/zasoby-tok.md#symbol-6434ff37bb19cf56) pro inzulin a porovná jeho texty s českou lokalizací. Doc komentář na ř. 1–12 před `library` uvádí důvod změny (tester textu nerozuměl) a mutaci, při které by případ našel starý text; jde o tvrzení autora testu, produkční dialog ani lokalizace se nečetly.

### Dohledatelné test cases

<a id="symbol-75559eb624c95494"></a>
#### 5.1 Naskladnění inzulinu ukáže nový srozumitelný text a ne starý „Počet per / náplní navíc“

**ID:** `SYMBOL-75559eb624c95494` · **Volání `testWidgets`:** ř. 22 · **Callback:** `23–54` · **Původní název:** `1) inzulín: nový text, ⛔ „Počet per / náplní navíc"`

**Příprava:** Plocha 1200 × 2400 px s poměrem 1.0 (vrácení přes `addTearDown`); `MaterialApp` v češtině s tlačítkem `otevřít`, které zavolá `showSupplyStockPrompt` s druhem `insulin`; klepnutí a `pumpAndSettle`; česká lokalizace načtená přes `AppLocalizations.delegate.load`.

**Požadovaný assert contract:** Texty `t1aSupplyStockInsulinQuestion` a `t1aSupplyStockInsulinQuantity` jsou každý jednou; text `Počet per / náplní navíc` není; otázka obsahuje `kromě`.

**Meze:** Úplné znění textů se neporovnává s literálem, jen s lokalizací a slovem `kromě`. Jiné druhy zásob se nezkoušejí. Vazba: [CALC-SUPPLIES-UI-FORM](../../technika/zasoby-tok.md#stock-prompt-member).

### Vlastní pomocné definice a registrace

<a id="symbol-1872512f91a342e2"></a>
#### `main`

**ID:** `SYMBOL-1872512f91a342e2` · **Umístění:** `21–55` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 případ na nejvyšší úrovni; volajícím je testovací framework.

## Modul 6: `t1a_menu_navigace_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/t1a_menu_navigace_2026_09_29_test.dart`

Registrace `setUp` staví skutečný `GoRouter` se `StatefulShellRoute.indexedStack` a 4 větvemi; spodní lištu kreslí obal [`_TestShell`](#symbol-c9e4f3b2195672e4), jehož tlačítka volají [`TabNavigace.onTabTapped`](../mobile/navigace-zalozek-a-navrat.md#symbol-440bd78ea22b3ff6) (statická metoda [`TabNavigace`](../mobile/navigace-zalozek-a-navrat.md#symbol-44a61fafdcc0e2aa)). Stránky větví jsou [`_Stranka`](#symbol-d959388112ea670e) a formulář [`_Formular`](#symbol-c868c51eaa5ac030). Případy používají lokální funkce [`main.start`](#symbol-a6acb2026eb4aa36), [`main.tab`](#symbol-402bc897221130d0) a [`main.push`](#symbol-9ed76b6be25b71a2); větev 0 je Přehled, 1 Deník, 2 Statistiky a 3 Menu. Doc komentář na ř. 1–27 před `library` popisuje záměr. Jeho seznam „CO SE HLÍDÁ“ na ř. 13–17 uvádí v bodu 3, že se z jiné záložky obnoví Deník i Statistiky; kód ale Statistiky nezkouší (FIND-D3-2020, u případu 6.4). Seznam mutací na ř. 22–24 je tvrzení autora testu o produkčním kódu, který se nečetl. Syntetické jméno předvyplněné ve formuláři se neopisuje.

### Dohledatelné test cases

<a id="symbol-92803d2b3bc49e1d"></a>
#### 6.1 Menu → Garmin → Přehled → Menu ukáže kořen Menu, ne stránku Garmin

**ID:** `SYMBOL-92803d2b3bc49e1d` · **Volání `testWidgets`:** ř. 201 · **Callback:** `202–214` · **Původní název:** `1) Menu → Garmin → Přehled → Menu ⇒ MENU, ne Garmin`

**Příprava:** [`main.start`](#symbol-a6acb2026eb4aa36); [`main.tab`](#symbol-402bc897221130d0) 3; [`main.push`](#symbol-9ed76b6be25b71a2) na `/garmin-pair`; [`main.tab`](#symbol-402bc897221130d0) 0; [`main.tab`](#symbol-402bc897221130d0) 3.

**Požadovaný assert contract:** Po vložení stránky je text `GARMIN` jednou; po záložce 0 je `PREHLED` jednou; po návratu na záložku 3 je `MENU` jednou a `GARMIN` není ani mimo obrazovku (`skipOffstage: false`).

**Meze:** Stránka Garmin má prázdné pole; komentář v metodě `_Stranka.build` uvádí, že prázdné pole nesmí návratu bránit, případ to dokládá jen pro tuto stránku. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-b0ec91fce2e87739"></a>
#### 6.2 Opětovné klepnutí na aktivní Menu vrátí kořen Menu

**ID:** `SYMBOL-b0ec91fce2e87739` · **Volání `testWidgets`:** ř. 216 · **Callback:** `217–224` · **Původní název:** `2a) opětovné ťuknutí na aktivní Menu ⇒ kořen Menu`

**Příprava:** [`main.start`](#symbol-a6acb2026eb4aa36); [`main.tab`](#symbol-402bc897221130d0) 3; [`main.push`](#symbol-9ed76b6be25b71a2) na `/garmin-pair`; znovu [`main.tab`](#symbol-402bc897221130d0) 3.

**Požadovaný assert contract:** Text `MENU` je jednou a `GARMIN` není ani mimo obrazovku.

**Meze:** Zkouší se jen 1 podstránka Menu. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-71b95efb7668bffe"></a>
#### 6.3 Opětovné klepnutí na aktivní Přehled vrátí kořen Přehledu

**ID:** `SYMBOL-71b95efb7668bffe` · **Volání `testWidgets`:** ř. 226 · **Callback:** `227–234` · **Původní název:** `2b) opětovné ťuknutí na aktivní Přehled ⇒ kořen Přehledu`

**Příprava:** [`main.start`](#symbol-a6acb2026eb4aa36); [`main.push`](#symbol-9ed76b6be25b71a2) na `/detail0`; [`main.tab`](#symbol-402bc897221130d0) 0.

**Požadovaný assert contract:** Po vložení je `DETAIL0` jednou; po klepnutí je `PREHLED` jednou a `DETAIL0` není ani mimo obrazovku.

**Meze:** Jen podstránka Přehledu otevřená přes `router.push`. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-a44f1a025f6917a1"></a>
#### 6.4 Deník se po návratu z jiné záložky obnoví na podstránce

**ID:** `SYMBOL-a44f1a025f6917a1` · **Volání `testWidgets`:** ř. 241 · **Callback:** `242–251` · **Původní název:** `3) Deník (ne Menu / Přehled) se obnoví jako dřív`

**Příprava:** [`main.start`](#symbol-a6acb2026eb4aa36); [`main.tab`](#symbol-402bc897221130d0) 1; [`main.push`](#symbol-9ed76b6be25b71a2) na `/detail1`; [`main.tab`](#symbol-402bc897221130d0) 0; [`main.tab`](#symbol-402bc897221130d0) 1.

**Požadovaný assert contract:** Po vložení je `DETAIL1` jednou; po záložce 0 je `PREHLED` jednou; po návratu na záložku 1 je `DETAIL1` znovu jednou.

**Meze:** Komentář ř. 236–240 je historická poznámka ke změně B7. Doc komentář souboru v seznamu „CO SE HLÍDÁ“ (viz úvod modulu) uvádí obnovení Deníku i Statistik; kód případu i modulu zkouší jen Deník (záložka 1, ř. 244, 249), na záložku 2 neklepne žádný případ a větev Statistiky nemá podstránku. Platí kód (FIND-D3-2020). Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-f48d69f4a0c6e264"></a>
#### 6.5 Přehled z jiné záložky se vrátí na hlavní stránku

**ID:** `SYMBOL-f48d69f4a0c6e264` · **Volání `testWidgets`:** ř. 253 · **Callback:** `254–262` · **Původní název:** `3b) ⭐ B7 (M4): Přehled z jiné záložky ⇒ hlavní stránka`

**Příprava:** [`main.start`](#symbol-a6acb2026eb4aa36); [`main.push`](#symbol-9ed76b6be25b71a2) na `/detail0`; [`main.tab`](#symbol-402bc897221130d0) 1; [`main.tab`](#symbol-402bc897221130d0) 0.

**Požadovaný assert contract:** Po záložce 1 je `DENIK` jednou; po záložce 0 je `PREHLED` jednou a `DETAIL0` není ani mimo obrazovku.

**Meze:** Jen podstránka Přehledu otevřená přes `router.push`. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-a8774a872fb2ec9a"></a>
#### 6.6 Vyplněný formulář se po návratu na Menu nezahodí

**ID:** `SYMBOL-a8774a872fb2ec9a` · **Volání `testWidgets`:** ř. 264 · **Callback:** `265–277` · **Původní název:** `4a) ⛔ vyplněný formulář se po návratu na Menu nezahodí`

**Příprava:** [`main.start`](#symbol-a6acb2026eb4aa36); [`main.tab`](#symbol-402bc897221130d0) 3; [`main.push`](#symbol-9ed76b6be25b71a2) na `/profile` (formulář s předvyplněným syntetickým jménem); [`main.tab`](#symbol-402bc897221130d0) 0; [`main.tab`](#symbol-402bc897221130d0) 3; potom znovu [`main.tab`](#symbol-402bc897221130d0) 3.

**Požadovaný assert contract:** Po návratu na Menu je text `PROFIL` jednou a předvyplněné jméno jednou; po opětovném klepnutí na Menu je jméno stále jednou.

**Meze:** Formulář je vyplněný už při vytvoření; psaní uživatele se nezkouší. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-f695a4398a50705e"></a>
#### 6.7 Stránka otevřená přes `Navigator.push` zůstane po návratu na Menu

**ID:** `SYMBOL-f695a4398a50705e` · **Volání `testWidgets`:** ř. 279 · **Callback:** `280–292` · **Původní název:** `4b) ⛔ stránka přes Navigator.push (průvodce perem) zůstane`

**Příprava:** [`main.start`](#symbol-a6acb2026eb4aa36); [`main.tab`](#symbol-402bc897221130d0) 3; na navigátor větve 3 se bez čekání vloží `MaterialPageRoute` se stránkou [`_Stranka`](#symbol-d959388112ea670e) `PRUVODCE`; `pumpAndSettle`; [`main.tab`](#symbol-402bc897221130d0) 0; [`main.tab`](#symbol-402bc897221130d0) 3.

**Požadovaný assert contract:** Text `PRUVODCE` je jednou.

**Meze:** Opětovné klepnutí na aktivní Menu s touto stránkou se nezkouší. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

<a id="symbol-484f01d1001d279a"></a>
#### 6.8 Stránka s `PopScope(canPop: false)` se při klepnutí na aktivní Menu chová jako u Zpět

**ID:** `SYMBOL-484f01d1001d279a` · **Volání `testWidgets`:** ř. 294 · **Callback:** `295–316` · **Původní název:** `4c) ⛔ PopScope(canPop: false) ⇒ jako Zpět, nic se nezahodí`

**Příprava:** Počítadlo `pokusy` = 0; [`main.start`](#symbol-a6acb2026eb4aa36); [`main.tab`](#symbol-402bc897221130d0) 3; na navigátor větve 3 se vloží `MaterialPageRoute` s `PopScope(canPop: false)` kolem [`_Stranka`](#symbol-d959388112ea670e) `HLIDANA`; `pumpAndSettle`; znovu [`main.tab`](#symbol-402bc897221130d0) 3.

**Požadovaný assert contract:** Text `HLIDANA` je jednou a `pokusy` je 1: obsluha `onPopInvokedWithResult` dostala nezdařený pokus o návrat.

**Meze:** Návrat z jiné záložky se s touto stránkou nezkouší. Vazba: [CALC-MOBILE-TAB-RESET-SCROLL](../../technika/zalozky-zpet-a-navrat-nahoru.md).

### Vlastní pomocné definice a registrace

<a id="symbol-d959388112ea670e"></a>
#### `_Stranka`

**ID:** `SYMBOL-d959388112ea670e` · **Umístění:** `38–54` · **Role:** atrapa nebo třída na oko

`StatelessWidget` stránky větve s textem `nazev` a volitelně prázdným `TextField` (`prazdnePole`). Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 6.7, 6.8); dále registrace [`main.@setUp:1`](#symbol-cae85f14c680dd7e).

<a id="symbol-14a5a94d856f559e"></a>
#### `_Stranka.new`

**ID:** `SYMBOL-14a5a94d856f559e` · **Umístění:** `39` · **Role:** konstruktor třídy · **Vlastník:** [`_Stranka`](#symbol-d959388112ea670e)

Konstantní konstruktor s povinným `nazev` a volitelným `prazdnePole` (výchozí `false`).

<a id="symbol-cfaa902b19153a94"></a>
#### `_Stranka.build`

**ID:** `SYMBOL-cfaa902b19153a94` · **Umístění:** `44–53` · **Role:** člen třídy · **Vlastník:** [`_Stranka`](#symbol-d959388112ea670e)

Vrátí `Scaffold` se sloupcem: `Text(nazev)` a při `prazdnePole` prázdný `TextField`. Komentář ř. 49: prázdné pole nesmí bránit návratu na Menu.

<a id="symbol-c868c51eaa5ac030"></a>
#### `_Formular`

**ID:** `SYMBOL-c868c51eaa5ac030` · **Umístění:** `56–62` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 56, deklarace na ř. 57: `StatefulWidget` stránky s vyplněným polem (podle komentáře jako profil, účet nebo tlak). Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používají ho helper [`_FormularState`](#symbol-f4611b80b37c2415), registrace [`main.@setUp:1`](#symbol-cae85f14c680dd7e).

<a id="symbol-f131f3a2f134567f"></a>
#### `_Formular.new`

**ID:** `SYMBOL-f131f3a2f134567f` · **Umístění:** `58` · **Role:** konstruktor třídy · **Vlastník:** [`_Formular`](#symbol-c868c51eaa5ac030)

Konstantní konstruktor bez parametrů.

<a id="symbol-e4d516541e73f43c"></a>
#### `_Formular.createState`

**ID:** `SYMBOL-e4d516541e73f43c` · **Umístění:** `60–61` · **Role:** člen třídy · **Vlastník:** [`_Formular`](#symbol-c868c51eaa5ac030)

Vrátí nový [`_FormularState`](#symbol-f4611b80b37c2415).

<a id="symbol-f4611b80b37c2415"></a>
#### `_FormularState`

**ID:** `SYMBOL-f4611b80b37c2415` · **Umístění:** `64–82` · **Role:** atrapa nebo třída na oko

Stav formuláře: pole `_ctrl` je `TextEditingController` předvyplněný syntetickým jménem (neopisuje se). Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho helper [`_Formular`](#symbol-c868c51eaa5ac030).

<a id="symbol-a1dabeac58735d2c"></a>
#### `_FormularState.dispose`

**ID:** `SYMBOL-a1dabeac58735d2c` · **Umístění:** `67–71` · **Role:** člen třídy · **Vlastník:** [`_FormularState`](#symbol-f4611b80b37c2415)

Uvolní `_ctrl` a zavolá `super.dispose()`.

<a id="symbol-a2a94621a0253133"></a>
#### `_FormularState.build`

**ID:** `SYMBOL-a2a94621a0253133` · **Umístění:** `73–81` · **Role:** člen třídy · **Vlastník:** [`_FormularState`](#symbol-f4611b80b37c2415)

Vrátí `Scaffold` se sloupcem: `Text('PROFIL')` a `TextField` s kontrolerem `_ctrl`.

<a id="symbol-c9e4f3b2195672e4"></a>
#### `_TestShell`

**ID:** `SYMBOL-c9e4f3b2195672e4` · **Umístění:** `84–110` · **Role:** atrapa nebo třída na oko

Testovací obal větví s poli `shell` (`StatefulNavigationShell`) a `keys` (klíče navigátorů větví). Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-cae85f14c680dd7e).

<a id="symbol-b7b119ed7841624e"></a>
#### `_TestShell.new`

**ID:** `SYMBOL-b7b119ed7841624e` · **Umístění:** `85` · **Role:** konstruktor třídy · **Vlastník:** [`_TestShell`](#symbol-c9e4f3b2195672e4)

Konstantní konstruktor s povinnými `shell` a `keys`.

<a id="symbol-a6d22cea37498fee"></a>
#### `_TestShell.build`

**ID:** `SYMBOL-a6d22cea37498fee` · **Umístění:** `90–109` · **Role:** člen třídy · **Vlastník:** [`_TestShell`](#symbol-c9e4f3b2195672e4)

Vrátí `Scaffold` s tělem `shell` a spodní lištou `Row` se 4 tlačítky `TextButton` s klíčem `tab$i` a popiskem `T$i`; `onPressed` volá [`TabNavigace.onTabTapped`](../mobile/navigace-zalozek-a-navrat.md#symbol-440bd78ea22b3ff6).

<a id="symbol-5271641b52867456"></a>
#### `main`

**ID:** `SYMBOL-5271641b52867456` · **Umístění:** `112–317` · **Role:** registrační kořen

Registrační kořen; deklaruje `late` proměnné `keys` a `router`. Lokální `void main()` registruje `setUp` a 8 případů na nejvyšší úrovni a definuje lokální funkce [`main.start`](#symbol-a6acb2026eb4aa36), [`main.tab`](#symbol-402bc897221130d0), [`main.push`](#symbol-9ed76b6be25b71a2); volajícím je testovací framework.

<a id="symbol-cae85f14c680dd7e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-cae85f14c680dd7e` · **Volání:** ř. 116 · **Umístění:** `116–184` · **Role:** registrační kořen

Před každým případem: 4 klíče navigátorů s popisky `b0` až `b3` a `GoRouter` s počáteční cestou `/dashboard` a `StatefulShellRoute.indexedStack` s obalem [`_TestShell`](#symbol-c9e4f3b2195672e4). Větev 0: `/dashboard` (`PREHLED`) a `/detail0`; větev 1: `/record-history` (`DENIK`) a `/detail1`; větev 2: jen `/insulin-statistics` (`STATISTIKY`); větev 3: `/menu` (`MENU`), `/garmin-pair` (`GARMIN` s prázdným polem) a `/profile` ([`_Formular`](#symbol-c868c51eaa5ac030)).

<a id="symbol-a6acb2026eb4aa36"></a>
#### `main.start`

**ID:** `SYMBOL-a6acb2026eb4aa36` · **Umístění:** `186–189` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-5271641b52867456)

Lokální funkce `main`: vloží `MaterialApp.router` s `router` a počká na `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá všech 8 případů modulu.

<a id="symbol-402bc897221130d0"></a>
#### `main.tab`

**ID:** `SYMBOL-402bc897221130d0` · **Umístění:** `191–194` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-5271641b52867456)

Lokální funkce `main`: klepne na tlačítko `tab$i` spodní lišty a počká na `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá všech 8 případů modulu.

<a id="symbol-9ed76b6be25b71a2"></a>
#### `main.push`

**ID:** `SYMBOL-9ed76b6be25b71a2` · **Umístění:** `196–199` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-5271641b52867456)

Lokální funkce `main`: bez čekání zavolá `router.push` na zadané místo a počká na `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6).

## Modul 7: `t2a_akcent_zalozka_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/t2a_akcent_zalozka_2026_09_30_test.dart`

Případy 7.1 a 7.2 vkládají spodní lištu [`V3NavBar`](../mobile/hlavni-ramec.md#symbol-ee6339681da3b65b) a kartu [`GarminCiqDashboardCard`](../mobile/garmin-token-ui-a-sloty.md#symbol-384b0dc69ea7953c) (s daty [`GarminCIQData`](../mobile/garmin-hc-modely.md#symbol-48542a003505062b)) do obalu [`_app`](#symbol-474699272cc05aa3), volitelně s rozšířením tématu [`AccentPalette`](../mobile/vzhled-a-notifier.md#symbol-889a42d623e62d32). Případ 7.3 čte jako text zdroje `lib/presentation/pages/dashboard/dashboard_page.dart` a `lib/presentation/widgets/main_scaffold.dart` (relativně k pracovnímu adresáři `mobile`). Doc komentář na ř. 1–12 před `library` uvádí záměr T2-A (barvy glykémie a IOB se s akcentem nemění), historickou poznámku „Dnes spadne“ a mutace; jde o tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-5d337b15352c61dc"></a>
#### 7.1 Aktivní záložka má barvu akcentu z tématu, neaktivní zůstává šedá

**ID:** `SYMBOL-5d337b15352c61dc` · **Volání `testWidgets`:** ř. 45 · **Callback:** `46–69` · **Původní název:** `1) ⭐ aktivní záložka = akcent z tématu, neaktivní šedá`

**Příprava:** [`_app`](#symbol-474699272cc05aa3) s `V3NavBar` (`currentIndex` 0, prázdné `onTap`, popisky z `main`) bez akcentu; potom totéž s `AccentPalette.teal` a `pumpAndSettle`. Barvy ikon čte [`_barvaIkony`](#symbol-357974dcb73b71ea).

**Požadovaný assert contract:** Bez akcentu má ikona `grid_view_rounded` barvu `DT.accent` a ikona `menu_book_outlined` `DT.text3`. S tyrkysovým akcentem má `grid_view_rounded` barvu `AccentPalette.teal.accent`, `menu_book_outlined` dál `DT.text3` a text `Přehled` barvu `AccentPalette.teal.accent`.

**Meze:** Zkouší se jen záložka 0 a 1 neaktivní ikona; jiné akcenty ne. Vazba: barva akcentu nemá vlastní CALC kartu; případ ověřuje jen barvy widgetu.

<a id="symbol-2ed873681853a90d"></a>
#### 7.2 Karta Garmin: měděná beze změny, jiný akcent mění rámeček na svůj nádech

**ID:** `SYMBOL-2ed873681853a90d` · **Volání `testWidgets`:** ř. 71 · **Callback:** `72–109` · **Původní název:** `2) Garmin karta: měděná 1:1 jako dřív, jiný akcent = jeho nádech`

**Příprava:** Čas 29. 9. 2026 12:00; `GarminCIQData` o 1 minutu starší s tepem 64; [`_app`](#symbol-474699272cc05aa3) s `GarminCiqDashboardCard` (hodiny vrací tento čas) bez akcentu, potom s `AccentPalette.rose` a `pumpAndSettle`. Dekoraci čte lokální funkce [`main.@testWidgets:2.dekorace`](#symbol-69f3795ba5940f2d).

**Požadovaný assert contract:** Bez akcentu má dekorace barvu `0xFF1A1208` a horní okraj rámečku `0xFF3A2A14`. S růžovým akcentem má horní okraj barvu `AccentPalette.rose.accentTint2`.

**Meze:** Výplň karty s růžovým akcentem se nekontroluje. Komentář ř. 101–103 zdůvodňuje `pumpAndSettle` animací tématu. Vazba: barva akcentu nemá vlastní CALC kartu; případ ověřuje jen barvy widgetu.

<a id="symbol-6125f77e88d85128"></a>
#### 7.3 Pevná měď v přehledu zůstává jen u povolených řádků dat inzulinu

**ID:** `SYMBOL-6125f77e88d85128` · **Volání `test`:** ř. 111 · **Callback:** `112–147` · **Zmrazený rozsah (historie):** `112–141` · **Původní název:** `3) ⛔ IOB a dávky inzulínu v grafu zůstávají pevné (data, ne akcent)`

**Příprava:** Řádky zdroje `dashboard_page.dart`, které obsahují `DT.accent` nebo `copper.accent` a po odsazení nezačínají `//`, oříznuté o mezery; text zdroje `main_scaffold.dart`.

**Požadovaný assert contract:** Takových řádků je přesně 4 a každý obsahuje `dashboardLegendInsulin`, `kPrimeDoseColor` nebo `dose.isPrime`, nebo se rovná `color: DT.accent,` či `color: context.gb.copper.accent,`. Text `main_scaffold.dart` neobsahuje `DT.accent`.

**Meze:** Jde o textovou kontrolu zdroje, ne o běh přehledu: řádek `color: DT.accent,` může stát kdekoli a IOB případ nerozlišuje. Blokové komentáře a komentáře za kódem filtr nevynechá. Komentář ř. 113–115 jmenuje mezi místy s pevnou mědí i kartu IOB, komentář ř. 127–128 uvádí, že hodnota IOB je nově neutrální; kód počítá jen řádky a povolené tvary. Vazba: textová kontrola zdroje; výpočet IOB ani dávky se nevolá a barva dat inzulinu nemá CALC kartu.

### Vlastní pomocné definice a registrace

<a id="symbol-474699272cc05aa3"></a>
#### `_app`

**ID:** `SYMBOL-474699272cc05aa3` · **Umístění:** `27–37` · **Role:** pomocná definice

`MaterialApp` v češtině s `ThemeData`, jehož rozšíření obsahuje zadaný akcent, je-li předán, a `Scaffold` s dítětem. Podle výskytu jména ve zdroji ho používají 2 z 3 případů modulu (č. 7.1, 7.2).

<a id="symbol-357974dcb73b71ea"></a>
#### `_barvaIkony`

**ID:** `SYMBOL-357974dcb73b71ea` · **Umístění:** `39–40` · **Role:** pomocná definice

Vrátí barvu widgetu `Icon` s danou ikonou. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 7.1).

<a id="symbol-f21839d4fef80cc8"></a>
#### `main`

**ID:** `SYMBOL-f21839d4fef80cc8` · **Umístění:** `42–148` · **Zmrazený rozsah (historie):** `42–142` · **Role:** registrační kořen

Registrační kořen; definuje konstantu `labels` s popisky Přehled, Deník, Statistiky a Menu. Lokální `void main()` registruje 3 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-69f3795ba5940f2d"></a>
#### `main.@testWidgets:2.dekorace`

**ID:** `SYMBOL-69f3795ba5940f2d` · **Umístění:** `78–87` · **Role:** lokální funkce případu · **Vlastník:** [`main.@testWidgets:2`](#symbol-2ed873681853a90d)

Lokální funkce případu 7.2: vrátí `BoxDecoration` prvního `Container` uvnitř `GarminCiqDashboardCard`; případ ji volá na ř. 92–93 a ř. 106.

## Modul 8: `texty_doplnek_2026_09_25_test.dart`

**Zdroj:** `mobile/test/presentation/texty_doplnek_2026_09_25_test.dart`

Skupiny hlídají konzistenci lokalizací `cs`, `en` a `sk` (soubory `lib/l10n/app_<kód>.arb` čte jako text funkce [`_arb`](#symbol-16d34b9f1720e8bc), relativně k pracovnímu adresáři `mobile`, a generované texty přes `lookupAppLocalizations`), větu „GlucoBite je doplněk“ v nastavení priority [`CgmSourcePrioritySection`](../mobile/priority-cgm-obrazovka.md#symbol-3bdc9b47c824faaa) a v kroku průvodce [`CgmSourceStep`](../mobile/pruvodce-cgm-volba-a-prvni-hodnota.md#symbol-3c139c0be8cfec55) nad [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf), texty bez slibu BLE a rozhodnutí o ztlumeném kanálu alarmu nízké glykémie v [`AlarmDndService`](../mobile/alarm-dnd.md#symbol-213427cafa029f9d) se dvojníky nativní strany [`_KanalPlatform`](#symbol-a16747c551f70535) a [`_StaraPlatform`](#symbol-1dbdf0527485dc71) a varování [`AlarmChannelMutedWarning`](../mobile/nastaveni-obrazovka.md#symbol-0ec37fef5022e28a). Konstanta `kVetaDoplnek` (ř. 56–58) drží podle doc komentáře ř. 53–55 doslovnou větu majitele ve vykání. Doc komentář na ř. 1–29 před `library` popisuje důvody NEW05, MCG04, M45 a zrušené M06; část „PROČ BY TO NA KÓDU PŘED 25. 9. SPADLO“ je historická poznámka. Komentář ř. 459–462 uvádí, že skupina M06 zanikla s mostem Juggluco a že jeho odstranění hlídá jiný testový modul. Případy nemění kanál ani alarmy; ověřují jen rozhodnutí a texty.

### Dohledatelné test cases

<a id="symbol-250db16048e17812"></a>
#### 8.1 Soubory lokalizací jsou platný JSON se stejnou sadou klíčů a obsahují nové klíče

**ID:** `SYMBOL-250db16048e17812` · **Volání `test`:** ř. 149 · **Callback:** `149–168` · **Skupina:** [`main.@group:1`](#symbol-04d2196de391b7b6) · **Původní název:** `ARB jsou validní JSON a mají STEJNÉ klice`

**Příprava:** Pro `cs`, `en` a `sk` množina klíčů z [`_arb`](#symbol-16d34b9f1720e8bc) bez klíčů začínajících `@`.

**Požadovaný assert contract:** Množina `en` i `sk` se rovná množině `cs`; `cs` obsahuje `cgmSupplementNote`, `alarmChannelMutedTitle`, `alarmNotificationsDisabledTitle`, `alarmChannelMutedBody` a `alarmChannelMutedOpen`.

**Meze:** Platnost JSON dokládá jen to, že `jsonDecode` nespadne. Hodnoty textů se neporovnávají. Komentář ř. 162–164 je historická poznámka ke zrušeným klíčům Juggluco. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-f1d8b4f40868e31d"></a>
#### 8.2 Generované lokalizace mají nové texty ve všech třech jazycích

**ID:** `SYMBOL-f1d8b4f40868e31d` · **Volání `test`:** ř. 170 · **Callback:** `171–187` · **Skupina:** [`main.@group:1`](#symbol-04d2196de391b7b6) · **Původní název:** `vygenerované AppLocalizations mají nové texty ve všech jazycích`

**Příprava:** Pro `cs`, `en` a `sk` `lookupAppLocalizations` a mapa z [`_arb`](#symbol-16d34b9f1720e8bc).

**Požadovaný assert contract:** Gettery `cgmSupplementNote`, `cgmPriorityAlarmsNote` a `alarmChannelMutedTitle` se rovnají hodnotám ARB; anglický `cgmSupplementNote` se liší od českého.

**Meze:** Ostatní klíče se zde nekontrolují; „přeloženo“ dokládá jen rozdíl `en` proti `cs`. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-4849cd2deb74b74e"></a>
#### 8.3 Poznámka k prioritě alarmů už neslibuje alarmy ze všech senzorů a říká „doplněk“

**ID:** `SYMBOL-4849cd2deb74b74e` · **Volání `test`:** ř. 192 · **Callback:** `192–205` · **Skupina:** [`main.@group:2`](#symbol-2d7051906cbde6be) · **Původní název:** `cgmPriorityAlarmsNote už neslibuje alarmy ze všech senzorů`

**Příprava:** `cgmPriorityAlarmsNote` v `cs`, `en` a `sk`.

**Požadovaný assert contract:** Česká verze neobsahuje `VŠECH`, anglická `ALL sensors`, slovenská `VŠETKÝCH`; obsahují `doplněk`, `add-on` a `doplnok`. Česká verze obsahuje `15 minut` a `druhým`.

**Meze:** Pravidlo priority a záložního senzoru se dokládá jen podřetězci textu; samotné přepínání alarmů se nevolá. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-b7d8500e0995cba4"></a>
#### 8.4 Věta pro průvodce je doslova věta majitele

**ID:** `SYMBOL-b7d8500e0995cba4` · **Volání `test`:** ř. 207 · **Callback:** `207–212` · **Skupina:** [`main.@group:2`](#symbol-2d7051906cbde6be) · **Původní název:** `věta pro průvodce je doslova věta majitele`

**Příprava:** Česká lokalizace.

**Požadovaný assert contract:** `cgmSupplementNote` se rovná konstantě `kVetaDoplnek`.

**Meze:** Jen čeština. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-2a91a514b9c8ac78"></a>
#### 8.5 Nastavení priority senzoru ukazuje „doplněk“, ne „ze VŠECH senzorů“

**ID:** `SYMBOL-2a91a514b9c8ac78` · **Volání `testWidgets`:** ř. 214 · **Callback:** `215–221` · **Skupina:** [`main.@group:2`](#symbol-2d7051906cbde6be) · **Původní název:** `Nastavení → priorita senzoru: je vidět „doplněk", ne „VŠECH"`

**Příprava:** [`_app`](#symbol-d9d509e6272fe7a5) s `const CgmSourcePrioritySection()` a `pumpAndSettle`.

**Požadovaný assert contract:** Text obsahující `doplněk` je jednou a text obsahující `ze VŠECH senzorů` není.

**Meze:** Jen čeština; zbytek sekce se nekontroluje. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-5495bd303216b9f4"></a>
#### 8.6 Krok průvodce s výběrem senzoru ukáže větu doplňku a neslibuje BLE

**ID:** `SYMBOL-5495bd303216b9f4` · **Volání `testWidgets`:** ř. 223 · **Callback:** `224–259` · **Skupina:** [`main.@group:2`](#symbol-2d7051906cbde6be) · **Původní název:** `průvodce — výběr senzoru ukáže větu „GlucoBite je doplněk"`

**Příprava:** Dvojník služby nastavení ze sdíleného helperu `createMockUserSettingsService` (mimo dávku, nečten), atrapy [`MockAppSettingsNotifier`](#symbol-123fd9bae70708c3) (stub `setLocale`) a [`MockProfileRepository`](#symbol-46d8f635739dcdd7) (`getProfile` vrátí `null`), `WizardCubit` s novou instancí [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd); [`_app`](#symbol-d9d509e6272fe7a5) s `BlocProvider` cubitu a `Builder`, který sestaví `const CgmSourceStep().build(context)`; potom `pump`.

**Požadovaný assert contract:** Text `kVetaDoplnek` je jednou; text `Libre přes LibreLinkUp (potřebuje internet)` je jednou; žádný text neobsahuje `BLE`. Potom se strom nahradí prázdným widgetem a cubit se zavře.

**Meze:** Krok se staví přímo voláním `build`, ne přes navigaci průvodce; jen čeština. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-b37fe5f282af0e6d"></a>
#### 8.7 Soubory lokalizací neslibují BLE, místo toho jmenují LibreLinkUp

**ID:** `SYMBOL-b37fe5f282af0e6d` · **Volání `test`:** ř. 271 · **Callback:** `271–284` · **Skupina:** [`main.@group:3`](#symbol-9b48f975d2e29343) · **Původní název:** `app_cs/en/sk.arb: žádné „BLE", místo toho LibreLinkUp`

**Příprava:** Pro `cs`, `en` a `sk` mapa z [`_arb`](#symbol-16d34b9f1720e8bc) a klíče z konstanty `klice` skupiny.

**Požadovaný assert contract:** U 4 klíčů v každém jazyce text neobsahuje `BLE` a obsahuje `LibreLinkUp`; český `wizardV2CgmLibreSub` je přesně `Libre přes LibreLinkUp (potřebuje internet)`.

**Meze:** Jiné klíče se neprocházejí; klíč `wizardSensorLibre2PlusBle` má BLE jen ve jménu, text se kontroluje stejně. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-7d1e1c7589796c83"></a>
#### 8.8 Generované české texty sedí s ARB a neslibují BLE

**ID:** `SYMBOL-7d1e1c7589796c83` · **Volání `test`:** ř. 286 · **Callback:** `286–292` · **Skupina:** [`main.@group:3`](#symbol-9b48f975d2e29343) · **Původní název:** `vygenerovaný Dart sedí s ARB (ne jen ARB)`

**Příprava:** Česká lokalizace.

**Požadovaný assert contract:** Gettery `wizardV2CgmLibreSub`, `wizardV2CgmConnectHow`, `wizardLluSubtitle` a `wizardSensorLibre2PlusBle` neobsahují `BLE`.

**Meze:** Shoda s ARB se tu přímo neporovnává (to dělá případ 8.7 jen pro ARB); jen čeština. Vazba: texty lokalizace nemají CALC kartu; případ ověřuje jen klíče a znění textů.

<a id="symbol-c9cece800dedbef8"></a>
#### 8.9 Kanál s nízkou důležitostí („Tichý“) nezazní

**ID:** `SYMBOL-c9cece800dedbef8` · **Volání `test`:** ř. 297 · **Callback:** `297–307` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `čisté rozhodnutí: LOW (Tichý) ⇒ nezazní`

**Příprava:** `AlarmDndService.evaluateChannelAudible` s povolenými oznámeními, existujícím kanálem, důležitostí 2 a zvukem.

**Požadovaný assert contract:** Výsledek je `false`.

**Meze:** Komentář ř. 302 přiřazuje hodnotu 2 k `IMPORTANCE_LOW`; konstanty Androidu se nečtou. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-ae88247a158f31fd"></a>
#### 8.10 Kanál s důležitostí HIGH nebo MAX a zvukem zazní

**ID:** `SYMBOL-ae88247a158f31fd` · **Volání `test`:** ř. 309 · **Callback:** `309–322` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `čisté rozhodnutí: HIGH/MAX se zvukem ⇒ zazní`

**Příprava:** `evaluateChannelAudible` s povolenými oznámeními, existujícím kanálem a zvukem pro důležitost 4 i 5.

**Požadovaný assert contract:** Výsledek je pro 4 i 5 `true`.

**Meze:** Jiné kombinace se tu nezkoušejí. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-2df963acc31d0630"></a>
#### 8.11 Bez zvuku, s vypnutými oznámeními nebo pod HIGH kanál nezazní

**ID:** `SYMBOL-2df963acc31d0630` · **Volání `test`:** ř. 324 · **Callback:** `325–353` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `čisté rozhodnutí: bez zvuku / vypnutá oznámení / pod HIGH ⇒ false`

**Příprava:** `evaluateChannelAudible`: důležitost 5 bez zvuku; vypnutá oznámení s neexistujícím kanálem, `importance` i `hasSound` `null`; důležitost 3 se zvukem.

**Požadovaný assert contract:** Výsledek je pokaždé `false`.

**Meze:** Komentář ř. 348 přiřazuje hodnotu 3 k `DEFAULT`. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-402a7f10c5f285c7"></a>
#### 8.12 Neznámý stav kanálu vrátí `null`, ne poruchu

**ID:** `SYMBOL-402a7f10c5f285c7` · **Volání `test`:** ř. 355 · **Callback:** `355–367` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `nevíme ⇒ null (⛔ netvrdit poruchu, kterou jsme nezjistili)`

**Příprava:** `evaluateChannelAudible` s povolenými oznámeními a neexistujícím kanálem bez důležitosti a zvuku; `channelAudibleFromFacts(null)`.

**Požadovaný assert contract:** Výsledky jsou `null`.

**Meze:** Komentář ř. 356 vysvětluje neexistující kanál tím, že ho plugin založí až při prvním alarmu; plugin se nečetl. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-73a3dd0eb9198d26"></a>
#### 8.13 Kanál přepnutý na „Tichý“: obnovení hlásí ztlumení a kanál alarmu se nemění

**ID:** `SYMBOL-73a3dd0eb9198d26` · **Volání `test`:** ř. 369 · **Callback:** `370–381` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `NOC: uživatel přepnul kanál na „Tichý" ⇒ refresh hlásí ztlumení a hypo alarm zůstává na stejném kanálu`

**Příprava:** `AlarmDndService.refresh` s dvojníkem [`_KanalPlatform`](#symbol-a16747c551f70535) s důležitostí 2.

**Požadovaný assert contract:** `channelAudible` je `false`, `channelMuted` `true`; dvojník byl dotázán právě na kanál `lowChannelId` stavu; `lowChannelId` je `AlarmDndService.bypassLowChannelId`; nastavení kanálu se neotevřelo (`otevreno` 0).

**Meze:** Že je volba kanálu stejná jako bez ztlumení, dokládá jen shoda s konstantou `bypassLowChannelId`; běh bez ztlumení se tu neporovnává. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-62f5175c6a9f7a7b"></a>
#### 8.14 Vrácení kanálu na „Vysoká“ je bez varování

**ID:** `SYMBOL-62f5175c6a9f7a7b` · **Volání `test`:** ř. 383 · **Callback:** `383–390` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `vrácení na „Vysoká" ⇒ bez varování (zelená)`

**Příprava:** `refresh` s [`_KanalPlatform`](#symbol-a16747c551f70535) s důležitostí 4.

**Požadovaný assert contract:** `channelAudible` je `true`, `channelMuted` `false` a `active` `true`.

**Meze:** Barva v Nastavení („zelená“ z názvu) se nekontroluje. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-2c8dc7f0a3a05105"></a>
#### 8.15 Stará platforma bez rozhraní kanálu znamená „nevíme“ bez falešného varování

**ID:** `SYMBOL-2c8dc7f0a3a05105` · **Volání `test`:** ř. 392 · **Callback:** `392–396` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `platforma bez M45 ⇒ „nevíme", žádné falešné varování`

**Příprava:** `refresh` s dvojníkem [`_StaraPlatform`](#symbol-1dbdf0527485dc71).

**Požadovaný assert contract:** `channelAudible` je `null` a `channelMuted` `false`.

**Meze:** Jen tato kombinace. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-e44e254dc9f5201b"></a>
#### 8.16 Vypnutá oznámení celé aplikace se hlásí zvlášť

**ID:** `SYMBOL-e44e254dc9f5201b` · **Volání `test`:** ř. 398 · **Callback:** `398–404` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `vypnutá oznámení celé appky se hlásí zvlášť`

**Příprava:** `refresh` s [`_KanalPlatform`](#symbol-a16747c551f70535) s důležitostí 4 a vypnutými oznámeními.

**Požadovaný assert contract:** `channelMuted` je `true` a `notificationsEnabled` `false`.

**Meze:** Text varování se zde nekontroluje (viz případ 8.19). Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-4d63e67d433bba7a"></a>
#### 8.17 Odkaz do nastavení kanálu jen otevře obrazovku

**ID:** `SYMBOL-4d63e67d433bba7a` · **Volání `test`:** ř. 406 · **Callback:** `406–422` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `odkaz do nastavení kanálu jen OTEVŘE obrazovku`

**Příprava:** `AlarmDndService.openLowChannelSettings` s `bypassLowChannelId` a dvojníkem [`_KanalPlatform`](#symbol-a16747c551f70535) s důležitostí 2; potom s `legacyLowChannelId` a [`_StaraPlatform`](#symbol-1dbdf0527485dc71).

**Požadovaný assert contract:** První volání vrátí `true` a dvojník zaznamená 1 otevření; druhé vrátí `false` bez pádu.

**Meze:** Že se kanál nemění, dokládá jen to, že dvojník kromě otevření nic jiného nezaznamenává. Vazba: pravidlo CALC-ALARM-CHANNEL-AUDIBILITY (případy 8.9–8.16) případ nevolá; ověřuje jen otevření nastavení kanálu přes dvojníka a návratovou hodnotu.

<a id="symbol-e0d7684428aac425"></a>
#### 8.18 Červené varování o ztlumeném kanálu je vidět a odkaz volá otevření nastavení

**ID:** `SYMBOL-e0d7684428aac425` · **Volání `testWidgets`:** ř. 424 · **Callback:** `425–441` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `červené varování je vidět a odkaz volá otevření nastavení`

**Příprava:** [`_app`](#symbol-d9d509e6272fe7a5) s `AlarmChannelMutedWarning` (`notificationsDisabled` `false`) a obsluhou, která počítá klepnutí; klepnutí na `Otevřít nastavení kanálu`.

**Požadovaný assert contract:** Text `Kanál hypo alarmu je v systému ztlumený` je jednou a počítadlo klepnutí je 1.

**Meze:** Červená barva z názvu se nekontroluje; jen čeština. Vazba: pravidlo CALC-ALARM-CHANNEL-AUDIBILITY (případy 8.9–8.16) případ nevolá; widget varování dostává příznak `notificationsDisabled` hotový a případ ověřuje jen text a klepnutí.

<a id="symbol-2e96dd30861c733e"></a>
#### 8.19 Vypnutá oznámení aplikace mají vlastní titulek

**ID:** `SYMBOL-2e96dd30861c733e` · **Volání `testWidgets`:** ř. 443 · **Callback:** `443–456` · **Skupina:** [`main.@group:4`](#symbol-4db86efc9019a2b2) · **Původní název:** `vypnutá oznámení appky mají vlastní titulek`

**Příprava:** [`_app`](#symbol-d9d509e6272fe7a5) s `AlarmChannelMutedWarning` (`notificationsDisabled` `true`) a prázdnou obsluhou.

**Požadovaný assert contract:** Text `Oznámení GlucoBite jsou v systému vypnutá` je jednou.

**Meze:** Jen čeština. Vazba: pravidlo CALC-ALARM-CHANNEL-AUDIBILITY (případy 8.9–8.16) případ nevolá; widget varování dostává příznak `notificationsDisabled` hotový a případ ověřuje jen titulek.

### Vlastní pomocné definice a registrace

<a id="symbol-16d34b9f1720e8bc"></a>
#### `_arb`

**ID:** `SYMBOL-16d34b9f1720e8bc` · **Umístění:** `62–64` · **Role:** pomocná definice

Načte `lib/l10n/app_<kód>.arb` jako text (relativně k pracovnímu adresáři `mobile`) a dekóduje ho jako mapu JSON. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 8.1, 8.2, 8.7).

<a id="symbol-d9d509e6272fe7a5"></a>
#### `_app`

**ID:** `SYMBOL-d9d509e6272fe7a5` · **Umístění:** `66–71` · **Role:** pomocná definice

`MaterialApp` s jazykem `locale` (výchozí `cs`) a `Scaffold`, jehož tělo je `SingleChildScrollView` kolem dítěte. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 8.5, 8.6, 8.18, 8.19).

<a id="symbol-123fd9bae70708c3"></a>
#### `MockAppSettingsNotifier`

**ID:** `SYMBOL-123fd9bae70708c3` · **Umístění:** `73` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující `AppSettingsNotifier`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 8.6).

<a id="symbol-46d8f635739dcdd7"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-46d8f635739dcdd7` · **Umístění:** `75` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující [`ProfileRepository`](../mobile/profil-klient-a-stav.md#symbol-37b3e54a23ffa480). Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 8.6).

<a id="symbol-a16747c551f70535"></a>
#### `_KanalPlatform`

**ID:** `SYMBOL-a16747c551f70535` · **Umístění:** `77–123` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 77, deklarace na ř. 78: dvojník nativní strany implementující [`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4) i [`AlarmChannelAudibilityPlatform`](../mobile/alarm-dnd.md#symbol-b3569e7b169ca42f). Zadává se `importance` a `notificationsEnabled` (výchozí `true`); `hasSound`, `exists` a `bypassReady` jsou pevně `true` (komentář ř. 87–88). Zapisuje dotazované kanály do `dotazaneKanaly` a počítá otevření nastavení v `otevreno`. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 8.13, 8.14, 8.16, 8.17).

<a id="symbol-c6f1a2fd9bebe24f"></a>
#### `_KanalPlatform.new`

**ID:** `SYMBOL-c6f1a2fd9bebe24f` · **Umístění:** `80–83` · **Role:** konstruktor třídy · **Vlastník:** [`_KanalPlatform`](#symbol-a16747c551f70535)

Konstruktor s povinným `importance` a volitelným `notificationsEnabled` (výchozí `true`).

<a id="symbol-b1e8147e610b206e"></a>
#### `_KanalPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-b1e8147e610b206e` · **Umístění:** `95–96` · **Role:** člen třídy · **Vlastník:** [`_KanalPlatform`](#symbol-a16747c551f70535)

Vrátí `true`.

<a id="symbol-c0f89ad46fb42081"></a>
#### `_KanalPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-c0f89ad46fb42081` · **Umístění:** `98–99` · **Role:** člen třídy · **Vlastník:** [`_KanalPlatform`](#symbol-a16747c551f70535)

Vrátí `true`.

<a id="symbol-972b05e17afb6e7f"></a>
#### `_KanalPlatform.ensureBypassChannel`

**ID:** `SYMBOL-972b05e17afb6e7f` · **Umístění:** `101–102` · **Role:** člen třídy · **Vlastník:** [`_KanalPlatform`](#symbol-a16747c551f70535)

Vrátí `bypassReady` (pevně `true`).

<a id="symbol-51726848968c246b"></a>
#### `_KanalPlatform.isBypassChannelReady`

**ID:** `SYMBOL-51726848968c246b` · **Umístění:** `104–105` · **Role:** člen třídy · **Vlastník:** [`_KanalPlatform`](#symbol-a16747c551f70535)

Vrátí `bypassReady` (pevně `true`).

<a id="symbol-52c574dc35089929"></a>
#### `_KanalPlatform.channelAudibility`

**ID:** `SYMBOL-52c574dc35089929` · **Umístění:** `107–116` · **Role:** člen třídy · **Vlastník:** [`_KanalPlatform`](#symbol-a16747c551f70535)

Zapíše `channelId` do `dotazaneKanaly` a vrátí mapu `notificationsEnabled`, `exists`, `importance` a `hasSound` z polí dvojníka.

<a id="symbol-bb1c4b90e268b5aa"></a>
#### `_KanalPlatform.openChannelSettings`

**ID:** `SYMBOL-bb1c4b90e268b5aa` · **Umístění:** `118–122` · **Role:** člen třídy · **Vlastník:** [`_KanalPlatform`](#symbol-a16747c551f70535)

Zvýší `otevreno` a vrátí `true`.

<a id="symbol-1dbdf0527485dc71"></a>
#### `_StaraPlatform`

**ID:** `SYMBOL-1dbdf0527485dc71` · **Umístění:** `125–138` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 125, deklarace na ř. 126: dvojník staré nativní strany, implementuje jen [`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4) bez rozhraní slyšitelnosti kanálu (podle doc komentáře stav kanálu nezná). Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 8.15, 8.17).

<a id="symbol-59170f5db6a0739a"></a>
#### `_StaraPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-59170f5db6a0739a` · **Umístění:** `127–128` · **Role:** člen třídy · **Vlastník:** [`_StaraPlatform`](#symbol-1dbdf0527485dc71)

Vrátí `true`.

<a id="symbol-1b384e8c5660ee76"></a>
#### `_StaraPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-1b384e8c5660ee76` · **Umístění:** `130–131` · **Role:** člen třídy · **Vlastník:** [`_StaraPlatform`](#symbol-1dbdf0527485dc71)

Vrátí `true`.

<a id="symbol-c72e0cd9670471bc"></a>
#### `_StaraPlatform.ensureBypassChannel`

**ID:** `SYMBOL-c72e0cd9670471bc` · **Umístění:** `133–134` · **Role:** člen třídy · **Vlastník:** [`_StaraPlatform`](#symbol-1dbdf0527485dc71)

Vrátí `true`.

<a id="symbol-38c0deb27d5659a1"></a>
#### `_StaraPlatform.isBypassChannelReady`

**ID:** `SYMBOL-38c0deb27d5659a1` · **Umístění:** `136–137` · **Role:** člen třídy · **Vlastník:** [`_StaraPlatform`](#symbol-1dbdf0527485dc71)

Vrátí `true`.

<a id="symbol-d4510c5ac2a7fc11"></a>
#### `main`

**ID:** `SYMBOL-d4510c5ac2a7fc11` · **Umístění:** `140–463` · **Role:** registrační kořen

Registrační kořen; zavolá `TestWidgetsFlutterBinding.ensureInitialized`. Komentář ř. 459–462 uvádí odstraněnou skupinu M06. Lokální `void main()` registruje `setUp` a 4 skupiny; volajícím je testovací framework.

<a id="symbol-a3370324a32b8db9"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-a3370324a32b8db9` · **Volání:** ř. 143 · **Umístění:** `143–145` · **Role:** registrační kořen

Před každým případem prázdné `SharedPreferences`.

<a id="symbol-04d2196de391b7b6"></a>
#### `main.@group:1`

**ID:** `SYMBOL-04d2196de391b7b6` · **Volání:** ř. 148 · **Umístění:** `148–188` · **Role:** registrační kořen

Skupina `l10n — cs/en/sk jsou konzistentní (V1-D je jediný, kdo je mění)` registruje 2 případy (č. 8.1, 8.2).

<a id="symbol-2d7051906cbde6be"></a>
#### `main.@group:2`

**ID:** `SYMBOL-2d7051906cbde6be` · **Volání:** ř. 191 · **Umístění:** `191–260` · **Role:** registrační kořen

Skupina `NEW05 — „GlucoBite je doplněk" (K2-1, K3-1, DK1)` registruje 4 případy (č. 8.3, 8.4, 8.5, 8.6).

<a id="symbol-9b48f975d2e29343"></a>
#### `main.@group:3`

**ID:** `SYMBOL-9b48f975d2e29343` · **Volání:** ř. 263 · **Umístění:** `263–293` · **Role:** registrační kořen

Skupina `MCG04 (Q17 A) — texty neslibují BLE` registruje 2 případy (č. 8.7, 8.8). Konstanta `klice` skupiny obsahuje klíče `wizardV2CgmLibreSub`, `wizardV2CgmConnectHow`, `wizardLluSubtitle` a `wizardSensorLibre2PlusBle` (počet 4).

<a id="symbol-4db86efc9019a2b2"></a>
#### `main.@group:4`

**ID:** `SYMBOL-4db86efc9019a2b2` · **Volání:** ř. 296 · **Umístění:** `296–457` · **Role:** registrační kořen

Skupina `M45 — ztlumený kanál hypo alarmu se UKÁŽE (⛔ nic se nemění)` registruje 11 případů (č. 8.9, 8.10, 8.11, 8.12, 8.13, 8.14, 8.15, 8.16, 8.17, 8.18, 8.19).

## Modul 9: `u14_b3_omezovac_hledani_2026_10_18_test.dart`

**Zdroj:** `mobile/test/presentation/u14_b3_omezovac_hledani_2026_10_18_test.dart`

Případy čtou [`FoodSearchResult.fromJson`](../mobile/potraviny-klient.md#symbol-8fd01d34937b984c) (výsledek [`FoodSearchResult`](../mobile/potraviny-klient.md#symbol-d5de6e969b28dfff)), volají [`textNedostupnostiHledani`](../mobile/hledani-potravin.md#symbol-26ad080411023b11) a vkládají [`FoodSearchPage`](../mobile/hledani-potravin.md#symbol-ceeb0e72cef5de0b) nad registracemi GetIt z [`_registruj`](#symbol-b20479fbda30cff1): atrapy [`FoodCacheDao`](../mobile/cache-potravin.md#symbol-8604219773d914d3) a [`ConnectivityService`](../mobile/platformni-pripravenost-a-polling.md#symbol-ece60a4be80c9280) a server na oko [`_FakeFoodApi`](#symbol-5e634ff41ee29b09) (podtřída [`FoodApiClient`](../mobile/potraviny-klient.md#symbol-ac292e93a20c2a87)). Hlavička na ř. 1–7 (obyčejné komentáře) popisuje chování B3 a historickou poznámku „Dnes spadne“; harness je podle ní převzatý z testu U12 (nečten).

### Dohledatelné test cases

<a id="symbol-aa65166a863b6af6"></a>
#### 9.1 Důvod nedostupnosti se z odpovědi čte navíc; když chybí, je `null`

**ID:** `SYMBOL-aa65166a863b6af6` · **Volání `test`:** ř. 75 · **Callback:** `75–88` · **Skupina:** [`main.@group:1`](#symbol-5eef790c308313ee) · **Původní název:** `reason se čte (aditivně); chybí ⇒ null`

**Příprava:** `FoodSearchResult.fromJson` s prázdnými výsledky, `source_unavailable` = `true` a `reason` = `off_rate_limited`; potom jen se `source_unavailable` = `true`.

**Požadovaný assert contract:** První výsledek má `sourceUnavailable` = `true` a `sourceUnavailableReason` rovné produkční konstantě `kDuvodOmezovacHledani`; druhý má `sourceUnavailableReason` = `null`.

**Meze:** Že konstanta má hodnotu `off_rate_limited`, se přímo neporovnává; plyne jen z rovnosti s načteným důvodem. Vazba: hledání potravin a hláška omezovače nemají CALC kartu; nejde o výpočet živin ani dávky.

<a id="symbol-8a3f8b9c92060962"></a>
#### 9.2 Text hlášky: omezovač dá „Příliš mnoho hledání…“, jiný nebo chybějící důvod text U12

**ID:** `SYMBOL-8a3f8b9c92060962` · **Volání `test`:** ř. 90 · **Callback:** `91–99` · **Skupina:** [`main.@group:1`](#symbol-5eef790c308313ee) · **Původní název:** `text: off_rate_limited ⇒ „Příliš mnoho hledání…"; jinak text U12`

**Příprava:** Česká lokalizace; `textNedostupnostiHledani` pro `off_rate_limited`, `off_unavailable` a `null`.

**Požadovaný assert contract:** Pro `off_rate_limited` je text `Příliš mnoho hledání najednou — zkuste to za minutu.`; pro `off_unavailable` i `null` je text `u12FoodSearchSourceUnavailable`.

**Meze:** Jen čeština a tyto vstupy. Vazba: hledání potravin a hláška omezovače nemají CALC kartu; nejde o výpočet živin ani dávky.

<a id="symbol-4a5a5b4ab7dae5cd"></a>
#### 9.3 Obrazovka při omezovači ukáže text U14, ne „Žádné výsledky“

**ID:** `SYMBOL-4a5a5b4ab7dae5cd` · **Volání `testWidgets`:** ř. 101 · **Callback:** `102–114` · **Skupina:** [`main.@group:1`](#symbol-5eef790c308313ee) · **Původní název:** `obrazovka: omezovač ⇒ text U14, ⛔ ne „Žádné výsledky"`

**Příprava:** [`_registruj`](#symbol-b20479fbda30cff1) s výsledkem `sourceUnavailable` = `true` a důvodem `off_rate_limited`; [`_hledej`](#symbol-f5db77f62d1bc60e) s dotazem `rohlik`; texty z [`_l10n`](#symbol-4e472751b146718d).

**Požadovaný assert contract:** Text `u14FoodSearchRateLimited` je jednou; text `u12FoodSearchSourceUnavailable` není; text `foodSearchNoResults('rohlik')` není.

**Meze:** Místní cache je prázdná a síť hlášená jako dostupná; jiné stavy se nezkoušejí. Vazba: hledání potravin a hláška omezovače nemají CALC kartu; nejde o výpočet živin ani dávky.

<a id="symbol-e6bd5bcd0fca4162"></a>
#### 9.4 Obrazovka při jiném důvodu ukáže text U12 beze změny

**ID:** `SYMBOL-e6bd5bcd0fca4162` · **Volání `testWidgets`:** ř. 116 · **Callback:** `116–127` · **Skupina:** [`main.@group:1`](#symbol-5eef790c308313ee) · **Původní název:** `obrazovka: jiný důvod ⇒ text U12 beze změny`

**Příprava:** [`_registruj`](#symbol-b20479fbda30cff1) s důvodem `off_unavailable`; [`_hledej`](#symbol-f5db77f62d1bc60e) s dotazem `rohlik`; texty z [`_l10n`](#symbol-4e472751b146718d).

**Požadovaný assert contract:** Text `u12FoodSearchSourceUnavailable` je jednou a text `u14FoodSearchRateLimited` není.

**Meze:** Jen tento důvod. Vazba: hledání potravin a hláška omezovače nemají CALC kartu; nejde o výpočet živin ani dávky.

### Vlastní pomocné definice a registrace

<a id="symbol-d76285e3d1546493"></a>
#### `_MockCache`

**ID:** `SYMBOL-d76285e3d1546493` · **Umístění:** `21` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující [`FoodCacheDao`](../mobile/cache-potravin.md#symbol-8604219773d914d3). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho helper [`_registruj`](#symbol-b20479fbda30cff1).

<a id="symbol-e06d49d51c9f6227"></a>
#### `_MockConnectivity`

**ID:** `SYMBOL-e06d49d51c9f6227` · **Umístění:** `23` · **Role:** atrapa nebo třída na oko

Atrapa `Mock` z mocktail implementující [`ConnectivityService`](../mobile/platformni-pripravenost-a-polling.md#symbol-ece60a4be80c9280). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho helper [`_registruj`](#symbol-b20479fbda30cff1).

<a id="symbol-5e634ff41ee29b09"></a>
#### `_FakeFoodApi`

**ID:** `SYMBOL-5e634ff41ee29b09` · **Umístění:** `25–33` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 25, deklarace na ř. 26: server na oko, podtřída [`FoodApiClient`](../mobile/potraviny-klient.md#symbol-ac292e93a20c2a87) s novým `Dio()`; drží připravenou odpověď `odpoved`. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho helper [`_registruj`](#symbol-b20479fbda30cff1).

<a id="symbol-472c9b15793858b7"></a>
#### `_FakeFoodApi.new`

**ID:** `SYMBOL-472c9b15793858b7` · **Umístění:** `27` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeFoodApi`](#symbol-5e634ff41ee29b09)

Konstruktor: uloží `odpoved` a nadtřídě předá nový `Dio()`.

<a id="symbol-8dd486a23fbcf18f"></a>
#### `_FakeFoodApi.searchFoods`

**ID:** `SYMBOL-8dd486a23fbcf18f` · **Umístění:** `30–32` · **Role:** člen třídy · **Vlastník:** [`_FakeFoodApi`](#symbol-5e634ff41ee29b09)

Přepisuje [`FoodApiClient.searchFoods`](../mobile/potraviny-klient.md#symbol-ccb5fb3fb39da7d9): pro libovolný dotaz a limit (výchozí 20) vrátí `odpoved`.

<a id="symbol-86ef34188b5cba1f"></a>
#### `_wrap`

**ID:** `SYMBOL-86ef34188b5cba1f` · **Umístění:** `35–40` · **Role:** pomocná definice

`MaterialApp` v češtině s domovskou stránkou `home`. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho helper [`_hledej`](#symbol-f5db77f62d1bc60e).

<a id="symbol-b20479fbda30cff1"></a>
#### `_registruj`

**ID:** `SYMBOL-b20479fbda30cff1` · **Umístění:** `42–55` · **Role:** pomocná definice

Asynchronní: vyresetuje GetIt; atrapa [`_MockCache`](#symbol-d76285e3d1546493) vrací pro `getRecent` i `searchByName` prázdný seznam; atrapa [`_MockConnectivity`](#symbol-e06d49d51c9f6227) hlásí `isOnline` = `true`; zaregistruje cache, konektivitu a [`_FakeFoodApi`](#symbol-5e634ff41ee29b09) se zadanou odpovědí. Podle výskytu jména ve zdroji ho používají 2 z 4 případů modulu (č. 9.3, 9.4).

<a id="symbol-f5db77f62d1bc60e"></a>
#### `_hledej`

**ID:** `SYMBOL-f5db77f62d1bc60e` · **Umístění:** `57–66` · **Role:** pomocná definice

Doc komentář na ř. 57–58, deklarace na ř. 59: vloží [`_wrap`](#symbol-86ef34188b5cba1f) se stránkou `FoodSearchPage`, zadá dotaz do `TextField` a posune čas o 600 ms a potom o 50 ms a 50 ms. Doc komentář uvádí debounce 500 ms a zdůvodňuje, proč ne `pumpAndSettle` (blikající kurzor). Podle výskytu jména ve zdroji ho používají 2 z 4 případů modulu (č. 9.3, 9.4).

<a id="symbol-4e472751b146718d"></a>
#### `_l10n`

**ID:** `SYMBOL-4e472751b146718d` · **Umístění:** `68–69` · **Role:** pomocná definice

Vrátí `AppLocalizations` z kontextu `FoodSearchPage`. Podle výskytu jména ve zdroji ho používají 2 z 4 případů modulu (č. 9.3, 9.4).

<a id="symbol-14b43001307c430b"></a>
#### `main`

**ID:** `SYMBOL-14b43001307c430b` · **Umístění:** `71–129` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje `tearDown` a 1 skupinu; volajícím je testovací framework.

<a id="symbol-7dc5562ab742d15e"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-7dc5562ab742d15e` · **Volání:** ř. 72 · **Umístění:** `72` · **Role:** registrační kořen

Po každém případu vyresetuje GetIt.

<a id="symbol-5eef790c308313ee"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5eef790c308313ee` · **Volání:** ř. 74 · **Umístění:** `74–128` · **Role:** registrační kořen

Skupina `U14 B3 — omezovač hledání (off_rate_limited)` registruje 4 případy (č. 9.1, 9.2, 9.3, 9.4).

## Modul 10: `u14_e5_hba1c_karta_pacienta_2026_10_18_test.dart`

**Zdroj:** `mobile/test/presentation/u14_e5_hba1c_karta_pacienta_2026_10_18_test.dart`

Případy volají [`nejnovejsiHba1c`](../mobile/nejnovejsi-hba1c.md#symbol-cc1a89d7fc40f564) nad laboratorními hodnotami Karty pacienta z [`_lab`](#symbol-3c77e34fc4e922ff) a HbA1c z Pacientského profilu z [`_profil`](#symbol-0fbd61a434e689e9), čtou zdroj [`ZdrojHba1c`](../mobile/nejnovejsi-hba1c.md#symbol-3ebe8e71e37d8763) a text [`textNejnovejsihoHba1c`](../mobile/nejnovejsi-hba1c.md#symbol-370fa5a1e1515092); případ 10.6 vkládá kartu [`NejnovejsiHba1cKarta`](../mobile/nejnovejsi-hba1c.md#symbol-2864892bdbdcacc8). Texty se porovnávají s českou lokalizací v proměnné modulu `_cs` (ř. 16). HbA1c je v % nebo v mmol/mol podle jednotky laboratoře, bez přepočtu. Hlavička na ř. 1–8 (obyčejné komentáře) uvádí rozhodnutí E5 A a historickou poznámku „Dnes (před U14) by padlo“.

### Dohledatelné test cases

<a id="symbol-e517c38f8215874f"></a>
#### 10.1 Jen HbA1c z profilu: karta ukáže hodnotu z profilu

**ID:** `SYMBOL-e517c38f8215874f` · **Volání `test`:** ř. 39 · **Callback:** `39–47` · **Původní název:** `jen profil (zkušebna B15) ⇒ ukáže HbA1c z profilu`

**Příprava:** Bez laboratorních hodnot; [`_profil`](#symbol-0fbd61a434e689e9) s 6.8 % změřeným 12. 9. 2026 ve 12:00.

**Požadovaný assert contract:** Zdroj je `ZdrojHba1c.profil` a text je `6,8 % · 12. 9. 2026 · z Pacientského profilu`.

**Meze:** Jen čeština. Vazba: výběr a text nejnovějšího HbA1c nemají přijatou CALC kartu; případ ověřuje výběr zdroje podle data a text, hodnotu nepřepočítává.

<a id="symbol-667c97d692a8b4e7"></a>
#### 10.2 Novější HbA1c z Karty pacienta má přednost před profilem; jiné markery se ignorují

**ID:** `SYMBOL-667c97d692a8b4e7` · **Volání `test`:** ř. 49 · **Callback:** `49–62` · **Původní název:** `karta novější než profil ⇒ karta (jiné markery se ignorují)`

**Příprava:** [`_lab`](#symbol-3c77e34fc4e922ff): LDL 2.1 mmol/l z 15. 10. 2026, HbA1c 7.1 % z 1. 10. 2026 a 7.4 % z 1. 6. 2026; [`_profil`](#symbol-0fbd61a434e689e9) s 6.8 % z 12. 9. 2026.

**Požadovaný assert contract:** Zdroj je `ZdrojHba1c.kartaPacienta`, hodnota 7.1 a text `7,1 % · 1. 10. 2026 · z Karty pacienta`.

**Meze:** Novější marker LDL výběr neovlivní; jiné markery se nezkoušejí. Vazba: výběr a text nejnovějšího HbA1c nemají přijatou CALC kartu; případ ověřuje výběr zdroje podle data a text, hodnotu nepřepočítává.

<a id="symbol-d674e1c80efaf661"></a>
#### 10.3 Novější profil má přednost; při shodě dne vyhraje Karta pacienta

**ID:** `SYMBOL-d674e1c80efaf661` · **Volání `test`:** ř. 64 · **Callback:** `64–75` · **Původní název:** `profil novější ⇒ profil; shoda dne ⇒ karta`

**Příprava:** HbA1c 7.1 % z [`_lab`](#symbol-3c77e34fc4e922ff) z 1. 10. 2026 ve 12:00 proti [`_profil`](#symbol-0fbd61a434e689e9) s 6.5 % z 10. 10. 2026 v 8:00; potom HbA1c 7.1 % z 10. 10. 2026 ve 12:00 proti profilu s 6.5 % z 10. 10. 2026 v 18:00.

**Požadovaný assert contract:** V prvním výběru je zdroj `ZdrojHba1c.profil`; ve druhém `ZdrojHba1c.kartaPacienta`, ačkoli profil je téhož dne později.

**Meze:** Text se nekontroluje. Vazba: výběr a text nejnovějšího HbA1c nemají přijatou CALC kartu; případ ověřuje výběr zdroje podle data a text, hodnotu nepřepočítává.

<a id="symbol-edac833567ac26e0"></a>
#### 10.4 Jednotka se nepřepočítává: mmol/mol zůstane

**ID:** `SYMBOL-edac833567ac26e0` · **Volání `test`:** ř. 77 · **Callback:** `77–82` · **Původní název:** `jednotka se nepřepočítává (mmol/mol zůstává)`

**Příprava:** [`_lab`](#symbol-3c77e34fc4e922ff) s HbA1c 53 mmol/mol z 1. 10. 2026, bez profilu.

**Požadovaný assert contract:** Text začíná `53 mmol/mol · `.

**Meze:** Datum a zdroj v textu se nekontrolují. Vazba: výběr a text nejnovějšího HbA1c nemají přijatou CALC kartu; případ ověřuje výběr zdroje podle data a text, hodnotu nepřepočítává.

<a id="symbol-bc9a12396bf38b9b"></a>
#### 10.5 Bez jakékoli hodnoty: pomlčka s důvodem, ne 0

**ID:** `SYMBOL-bc9a12396bf38b9b` · **Volání `test`:** ř. 84 · **Callback:** `84–91` · **Původní název:** `DK11: nikde nic ⇒ „—" + důvod, ⛔ ne 0`

**Příprava:** Bez laboratorních hodnot a bez profilu.

**Požadovaný assert contract:** Výsledek výběru je `null`; text začíná `—`, obsahuje `Zatím žádná hodnota HbA1c` a neobsahuje `0 %`.

**Meze:** Jen čeština. Vazba: výběr a text nejnovějšího HbA1c nemají přijatou CALC kartu; případ ověřuje výběr zdroje podle data a text, hodnotu nepřepočítává.

<a id="symbol-3a2ee2449eb6531a"></a>
#### 10.6 Karta při nečitelném profilu ukáže pomlčku a vysvětlení, ne „ani v profilu“

**ID:** `SYMBOL-3a2ee2449eb6531a` · **Volání `testWidgets`:** ř. 93 · **Callback:** `94–109` · **Původní název:** `karta: profil nešel přečíst ⇒ „—" a vysvětlení, ⛔ ne „ani v profilu"`

**Příprava:** `MaterialApp` v češtině s `NejnovejsiHba1cKarta` bez hodnoty a s `profilNedostupny` = `true`.

**Požadovaný assert contract:** Text `HbA1c — nejnovější hodnota` je jednou, `—` jednou, text `u14Hba1cProfilNedostupny` jednou a text obsahující `ani v Pacientském profilu` není.

**Meze:** Jen čeština. Vazba: výběr a text nejnovějšího HbA1c nemají přijatou CALC kartu; případ ověřuje výběr zdroje podle data a text, hodnotu nepřepočítává.

### Vlastní pomocné definice a registrace

<a id="symbol-0fbd61a434e689e9"></a>
#### `_profil`

**ID:** `SYMBOL-0fbd61a434e689e9` · **Umístění:** `18–27` · **Role:** pomocná definice

Vrátí řádek `Hba1cRow` z Pacientského profilu: `localId` a `userId` 1, `measuredAt` a časy vytvoření i úpravy `d`, hodnota `v`, syntetický klíč idempotence a stav `synced`. Podle výskytu jména ve zdroji ho používají 3 z 6 případů modulu (č. 10.1, 10.2, 10.3).

<a id="symbol-3c77e34fc4e922ff"></a>
#### `_lab`

**ID:** `SYMBOL-3c77e34fc4e922ff` · **Umístění:** `29–36` · **Role:** pomocná definice

Vrátí mapu laboratorní hodnoty Karty pacienta: `id` 1, `test_code`, `value`, `unit` a `taken_at` jako `toIso8601String()` data. Podle výskytu jména ve zdroji ho používají 3 z 6 případů modulu (č. 10.2, 10.3, 10.4).

<a id="symbol-ccf463abc9a8162b"></a>
#### `main`

**ID:** `SYMBOL-ccf463abc9a8162b` · **Umístění:** `38–110` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 6 případů na nejvyšší úrovni; volajícím je testovací framework.

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, jinak registrace; jiná closure vlastníkem není (closure uvnitř closure má vlastníka jako její nejbližší předek, který closure není; volání `blocTest` identitu nemá, jeho callbacky vlastní skupina). Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř bezprostředně obalující identity v kvalifikovaném jménu. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-b441aaa62e6fe0cf"></a>`SYMBOL-b441aaa62e6fe0cf` · 34 | `main.@setUp:1.@when:1`, stub `when` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Vybere volání `mockProfileRepo.updateProfile(any())`. |
| <a id="symbol-b46c901c1c3e51aa"></a>`SYMBOL-b46c901c1c3e51aa` · 35 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Vrátí prázdnou mapu `<String, dynamic>{}`. |
| <a id="symbol-6b0873e06feed062"></a>`SYMBOL-6b0873e06feed062` · 37 | `main.@setUp:1.@when:2`, stub `when` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Vybere volání `mockAuth.logout()`. |
| <a id="symbol-fc990d9c82be4df9"></a>`SYMBOL-fc990d9c82be4df9` · 37 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Dokončí se bez hodnoty (prázdné asynchronní tělo). |
| <a id="symbol-ac0b6102a3f570ab"></a>`SYMBOL-ac0b6102a3f570ab` · 40 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Dokončí se bez hodnoty (prázdné asynchronní tělo) pro stub `setLocale`. |
| <a id="symbol-c70ecb0172b8ce35"></a>`SYMBOL-c70ecb0172b8ce35` · 40 | `main.@setUp:1.@when:3`, stub `when` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Vybere volání `mockAppNotifier.setLocale(any())`. |
| <a id="symbol-04f942b368c066da"></a>`SYMBOL-04f942b368c066da` · 41 | `main.@setUp:1.@when:4`, stub `when` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Vybere volání `mockAppNotifier.setThemeMode(any())`. |
| <a id="symbol-6cef4ffc11d2d5f4"></a>`SYMBOL-6cef4ffc11d2d5f4` · 41 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-eea7f12c31fd4c02) | Dokončí se bez hodnoty (prázdné asynchronní tělo) pro stub `setThemeMode`. |
| <a id="symbol-079400d7560ce00c"></a>`SYMBOL-079400d7560ce00c` · 62 | `main.@group:1.@act:1`, akce `act` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.loadSettings()`. |
| <a id="symbol-99197259c5dbd1fd"></a>`SYMBOL-99197259c5dbd1fd` · 63–73 | `main.@group:1.@expect:1`, očekávané stavy `expect` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-7008f1660cb516f9"></a>`SYMBOL-7008f1660cb516f9` · 65 | `main.@group:1.@expect:1.@having:1`, výběr pole pro `having` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.isLoading`; `having` s popisem `isLoading` požaduje `true`. |
| <a id="symbol-00177e392622ffa7"></a>`SYMBOL-00177e392622ffa7` · 68 | `main.@group:1.@expect:1.@having:2`, výběr pole pro `having` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.isLoading`; `having` s popisem `isLoading` požaduje `false`. |
| <a id="symbol-8d92be1f64652d43"></a>`SYMBOL-8d92be1f64652d43` · 69 | `main.@group:1.@expect:1.@having:3`, výběr pole pro `having` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.language`; `having` s popisem `language` požaduje `cs`. |
| <a id="symbol-d0e7b7aefee0775d"></a>`SYMBOL-d0e7b7aefee0775d` · 70 | `main.@group:1.@expect:1.@having:4`, výběr pole pro `having` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.glucoseUnit`; `having` s popisem `glucoseUnit` požaduje `mmol/L`. |
| <a id="symbol-5507d3ea51d98b3e"></a>`SYMBOL-5507d3ea51d98b3e` · 71 | `main.@group:1.@expect:1.@having:5`, výběr pole pro `having` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.alarmHypoThreshold`; `having` s popisem `hypoThreshold` požaduje 3.9 (mmol/l). |
| <a id="symbol-c41f0b2666cb3927"></a>`SYMBOL-c41f0b2666cb3927` · 72 | `main.@group:1.@expect:1.@having:6`, výběr pole pro `having` (č. 1.B1) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.alarmHyperThreshold`; `having` s popisem `hyperThreshold` požaduje 10.0 (mmol/l). |
| <a id="symbol-ba2d4ef6ca025ba3"></a>`SYMBOL-ba2d4ef6ca025ba3` · 73 | `main.@group:1.@expect:1.@having:7`, vyřazená jednotka | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `df4793f62`. |
| <a id="symbol-69e18d2a468a702d"></a>`SYMBOL-69e18d2a468a702d` · 79 | `main.@group:1.@seed:1`, počáteční stav `seed` (č. 1.B2) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-fd593cdfc451205c"></a>`SYMBOL-fd593cdfc451205c` · 80 | `main.@group:1.@act:2`, akce `act` (č. 1.B2) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setLanguage('en')`. |
| <a id="symbol-8528690535d00ad1"></a>`SYMBOL-8528690535d00ad1` · 81–83 | `main.@group:1.@expect:2`, očekávané stavy `expect` (č. 1.B2) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-c3c0fd270d632368"></a>`SYMBOL-c3c0fd270d632368` · 82 | `main.@group:1.@expect:2.@having:1`, výběr pole pro `having` (č. 1.B2) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.language`; `having` s popisem `language` požaduje `en`. |
| <a id="symbol-7be469113de77650"></a>`SYMBOL-7be469113de77650` · 84–86 | `main.@group:1.@verify:1`, ověření `verify` (č. 1.B2) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Po akci spustí vnořený `verify(...)` s `.called(1)`. |
| <a id="symbol-680c66ae395d85ee"></a>`SYMBOL-680c66ae395d85ee` · 85 | `main.@group:1.@verify:1.@verify:1`, výběr volání pro `verify` (č. 1.B2) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere volání `mockAppNotifier.setLocale('en')`; `.called(1)` ho požaduje právě jednou. |
| <a id="symbol-658e961850e3fd36"></a>`SYMBOL-658e961850e3fd36` · 92 | `main.@group:1.@seed:2`, počáteční stav `seed` (č. 1.B3) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-35fbde2fbf324604"></a>`SYMBOL-35fbde2fbf324604` · 93 | `main.@group:1.@act:3`, akce `act` (č. 1.B3) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setThemeMode('dark')`. |
| <a id="symbol-e9f7de4f4010bdfa"></a>`SYMBOL-e9f7de4f4010bdfa` · 94–96 | `main.@group:1.@expect:3`, očekávané stavy `expect` (č. 1.B3) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-6eddfb093b49b3fb"></a>`SYMBOL-6eddfb093b49b3fb` · 95 | `main.@group:1.@expect:3.@having:1`, výběr pole pro `having` (č. 1.B3) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.themeMode`; `having` s popisem `themeMode` požaduje `dark`. |
| <a id="symbol-9c9428d89b5c0ec7"></a>`SYMBOL-9c9428d89b5c0ec7` · 97–99 | `main.@group:1.@verify:2`, ověření `verify` (č. 1.B3) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Po akci spustí vnořený `verify(...)` s `.called(1)`. |
| <a id="symbol-7f80b7758a361bfd"></a>`SYMBOL-7f80b7758a361bfd` · 98 | `main.@group:1.@verify:2.@verify:1`, výběr volání pro `verify` (č. 1.B3) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere volání `mockAppNotifier.setThemeMode('dark')`; `.called(1)` ho požaduje právě jednou. |
| <a id="symbol-de23be07192c06dc"></a>`SYMBOL-de23be07192c06dc` · 105 | `main.@group:1.@seed:3`, počáteční stav `seed` (č. 1.B4) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-61a71a411e49cf17"></a>`SYMBOL-61a71a411e49cf17` · 106 | `main.@group:1.@act:4`, akce `act` (č. 1.B4) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setAlarmHypoEnabled(false)`. |
| <a id="symbol-57225942dfe815de"></a>`SYMBOL-57225942dfe815de` · 107–110 | `main.@group:1.@expect:4`, očekávané stavy `expect` (č. 1.B4) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-9da62ce214f7b4e6"></a>`SYMBOL-9da62ce214f7b4e6` · 109 | `main.@group:1.@expect:4.@having:1`, výběr pole pro `having` (č. 1.B4) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.alarmHypoEnabled`; `having` s popisem `hypoEnabled` požaduje `false`. |
| <a id="symbol-c65e4b59b7303f63"></a>`SYMBOL-c65e4b59b7303f63` · 111–113 | `main.@group:1.@verify:3`, ověření `verify` (č. 1.B4) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Po akci spustí vnořený `verify(...)` s `.called(1)`. |
| <a id="symbol-44be1c55edba1277"></a>`SYMBOL-44be1c55edba1277` · 112 | `main.@group:1.@verify:3.@verify:1`, výběr volání pro `verify` (č. 1.B4) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere volání `mockSettings.setAlarmHypoEnabled(false)`; `.called(1)` ho požaduje právě jednou. |
| <a id="symbol-6eb3a3cac1cd76d9"></a>`SYMBOL-6eb3a3cac1cd76d9` · 119 | `main.@group:1.@seed:4`, počáteční stav `seed` (č. 1.B5) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-972466e28eed68a2"></a>`SYMBOL-972466e28eed68a2` · 120 | `main.@group:1.@act:5`, akce `act` (č. 1.B5) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setAlarmHypoThreshold(3.5)`. |
| <a id="symbol-e41966cede9853f2"></a>`SYMBOL-e41966cede9853f2` · 121–124 | `main.@group:1.@expect:5`, očekávané stavy `expect` (č. 1.B5) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-c56534e3b0b26f7d"></a>`SYMBOL-c56534e3b0b26f7d` · 123 | `main.@group:1.@expect:5.@having:1`, výběr pole pro `having` (č. 1.B5) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.alarmHypoThreshold`; `having` s popisem `hypoThreshold` požaduje 3.5 (mmol/l). |
| <a id="symbol-216970899601766a"></a>`SYMBOL-216970899601766a` · 130 | `main.@group:1.@seed:5`, počáteční stav `seed` (č. 1.B6) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-8b987b0c8b63d463"></a>`SYMBOL-8b987b0c8b63d463` · 131 | `main.@group:1.@act:6`, akce `act` (č. 1.B6) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setAlarmHyperThreshold(12.0)`. |
| <a id="symbol-9113fb11b85ea234"></a>`SYMBOL-9113fb11b85ea234` · 132–135 | `main.@group:1.@expect:6`, očekávané stavy `expect` (č. 1.B6) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-229e82f2dcadba4d"></a>`SYMBOL-229e82f2dcadba4d` · 134 | `main.@group:1.@expect:6.@having:1`, výběr pole pro `having` (č. 1.B6) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.alarmHyperThreshold`; `having` s popisem `hyperThreshold` požaduje 12.0 (mmol/l). |
| <a id="symbol-a4485e243830c667"></a>`SYMBOL-a4485e243830c667` · 145 | `main.@group:1.@seed:6`, počáteční stav `seed` (č. 1.B7) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-74eb35f82c4c24ae"></a>`SYMBOL-74eb35f82c4c24ae` · 146 | `main.@group:1.@act:7`, akce `act` (č. 1.B7) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setBiometricAuthEnabled(true)`. |
| <a id="symbol-c92b7bb633c969e5"></a>`SYMBOL-c92b7bb633c969e5` · 147–150 | `main.@group:1.@expect:7`, očekávané stavy `expect` (č. 1.B7) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-39c672d41e12c535"></a>`SYMBOL-39c672d41e12c535` · 149 | `main.@group:1.@expect:7.@having:1`, výběr pole pro `having` (č. 1.B7) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.biometricAuthEnabled`; `having` s popisem `biometricAuth` požaduje `true`. |
| <a id="symbol-8dcf638228ba62b5"></a>`SYMBOL-8dcf638228ba62b5` · 156 | `main.@group:1.@seed:7`, počáteční stav `seed` (č. 1.B8) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-7ca7f4273b84b757"></a>`SYMBOL-7ca7f4273b84b757` · 157 | `main.@group:1.@act:8`, akce `act` (č. 1.B8) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setSensorType('libre3')`. |
| <a id="symbol-f23198dd089caa1d"></a>`SYMBOL-f23198dd089caa1d` · 158–161 | `main.@group:1.@expect:8`, očekávané stavy `expect` (č. 1.B8) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-2d8ee2f722cbda59"></a>`SYMBOL-2d8ee2f722cbda59` · 160 | `main.@group:1.@expect:8.@having:1`, výběr pole pro `having` (č. 1.B8) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.sensorType`; `having` s popisem `sensorType` požaduje `libre3`. |
| <a id="symbol-fcba1234fd915ca3"></a>`SYMBOL-fcba1234fd915ca3` · 170 | `main.@group:1.@seed:8`, počáteční stav `seed` (č. 1.B9) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-04cffe5122151d58"></a>`SYMBOL-04cffe5122151d58` · 171 | `main.@group:1.@act:9`, akce `act` (č. 1.B9) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setPenType('novopen6')`. |
| <a id="symbol-594d3fd2d3f11483"></a>`SYMBOL-594d3fd2d3f11483` · 172–175 | `main.@group:1.@expect:9`, očekávané stavy `expect` (č. 1.B9) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-2a494e26dd50fcfd"></a>`SYMBOL-2a494e26dd50fcfd` · 174 | `main.@group:1.@expect:9.@having:1`, výběr pole pro `having` (č. 1.B9) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.penType`; `having` s popisem `penType` požaduje `novopen6`. |
| <a id="symbol-b63fe88fbe4c2814"></a>`SYMBOL-b63fe88fbe4c2814` · 162–164 | `main.@group:1.@verify:4`, ověření `verify` (č. 1.B8) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Po akci spustí vnořený `verify(...)` s `.called(1)`. |
| <a id="symbol-f1ea1f56f1709c8c"></a>`SYMBOL-f1ea1f56f1709c8c` · 163 | `main.@group:1.@verify:4.@verify:1`, výběr volání pro `verify` (č. 1.B8) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere volání `mockSettings.setSensorType('libre3')`; `.called(1)` ho požaduje právě jednou. |
| <a id="symbol-26abddfe07c3f1b5"></a>`SYMBOL-26abddfe07c3f1b5` · 181 | `main.@group:1.@seed:9`, počáteční stav `seed` (č. 1.B10) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-d00242ef86a57e51"></a>`SYMBOL-d00242ef86a57e51` · 182 | `main.@group:1.@act:10`, akce `act` (č. 1.B10) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setAlarmRapidRiseEnabled(false)`. |
| <a id="symbol-1706da7a633e6738"></a>`SYMBOL-1706da7a633e6738` · 183–186 | `main.@group:1.@expect:10`, očekávané stavy `expect` (č. 1.B10) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-6ee08e7e32b5d67d"></a>`SYMBOL-6ee08e7e32b5d67d` · 185 | `main.@group:1.@expect:10.@having:1`, výběr pole pro `having` (č. 1.B10) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.alarmRapidRiseEnabled`; `having` s popisem `rapidRise` požaduje `false`. |
| <a id="symbol-41605ad594d5c684"></a>`SYMBOL-41605ad594d5c684` · 192 | `main.@group:1.@seed:10`, počáteční stav `seed` (č. 1.B11) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí `const SettingsState(isLoading: false)`. |
| <a id="symbol-e0460cd0b85f9509"></a>`SYMBOL-e0460cd0b85f9509` · 193 | `main.@group:1.@act:11`, akce `act` (č. 1.B11) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Na předaném cubitu zavolá `cubit.setAlarmRapidFallEnabled(false)`. |
| <a id="symbol-dab949c6ce31625f"></a>`SYMBOL-dab949c6ce31625f` · 194–197 | `main.@group:1.@expect:11`, očekávané stavy `expect` (č. 1.B11) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vrátí seznam matcherů `isA<SettingsState>()` pro vydané stavy; jejich podmínky skládají closure `having` uvnitř. |
| <a id="symbol-40fe4503b631e20a"></a>`SYMBOL-40fe4503b631e20a` · 196 | `main.@group:1.@expect:11.@having:1`, výběr pole pro `having` (č. 1.B11) | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Vybere ze stavu `s.alarmRapidFallEnabled`; `having` s popisem `rapidFall` požaduje `false`. |
| <a id="symbol-b63de4ff4916370c"></a>`SYMBOL-b63de4ff4916370c` · 204 | `main.@group:1.@seed:11`, vyřazená jednotka | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `df4793f62`. |
| <a id="symbol-d6d688d052f9a28a"></a>`SYMBOL-d6d688d052f9a28a` · 205 | `main.@group:1.@act:12`, vyřazená jednotka | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `df4793f62`. |
| <a id="symbol-90f379f88a7c650c"></a>`SYMBOL-90f379f88a7c650c` · 206–209 | `main.@group:1.@expect:12`, vyřazená jednotka | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `df4793f62`. |
| <a id="symbol-17201d4e89066137"></a>`SYMBOL-17201d4e89066137` · 208 | `main.@group:1.@expect:12.@having:1`, vyřazená jednotka | [registrace `main.@group:1`](#symbol-d40030ef4c368992) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `df4793f62`. |
| <a id="symbol-8180a051a6c332b2"></a>`SYMBOL-8180a051a6c332b2` · 203 | `main.@group:1.@test:2.@verify:1`, výběr volání pro `verify` | [případ 1.2 `main.@group:1.@test:2`](#symbol-a761175ca5469d7a) | Vybere volání `mockAuth.logout()`; `.called(1)` ho požaduje právě jednou. |
| <a id="symbol-cd2c4899782fa67b"></a>`SYMBOL-cd2c4899782fa67b` · 210 | `main.@group:1.@test:3.@verify:1`, výběr volání pro `verify` | [případ 1.3 `main.@group:1.@test:3`](#symbol-53fa626e7dfefb5e) | Vybere volání `mockSettings.resetWizard()`; `.called(1)` ho požaduje právě jednou. |
| <a id="symbol-a165411dbbf9a0e1"></a>`SYMBOL-a165411dbbf9a0e1` · 30–45 | `_app.@builder:1`, `builder` widgetu `ListenableBuilder` | [helper `_app`](#symbol-ba49a72c301a0ff6) | Sestaví `MaterialApp` popsaný u helperu: jazyk `cs`, témata z akcentu notifieru, `themeMode` a seznam s dlaždicí a ukázkou glykémie. |
| <a id="symbol-e5690a3f4bb29681"></a>`SYMBOL-e5690a3f4bb29681` · 65–66 | `main.@group:1.@testWidgets:1.@nacist:1`, načtení `nacist` | [případ 3.1 `main.@group:1.@testWidgets:1`](#symbol-83426c73466fd6b7) | Pro den `d` vrátí `VyzivaDne.zeServeru` z [`_denJson`](#symbol-91d7adf508dfed0f) se 2 jídly, z toho 1 úplné. |
| <a id="symbol-9dcb638e42ea8d51"></a>`SYMBOL-9dcb638e42ea8d51` · 88 | `main.@group:1.@testWidgets:2.@nacist:1`, načtení `nacist` | [případ 3.2 `main.@group:1.@testWidgets:2`](#symbol-bd4485544ebad9b7) | Vrátí `vyzivaDneZeZaznamu(d, const [])`: den bez záznamů jídel. |
| <a id="symbol-fc3241d2611c8302"></a>`SYMBOL-fc3241d2611c8302` · 101 | `main.@group:1.@testWidgets:2.@nacist:2`, načtení `nacist` | [případ 3.2 `main.@group:1.@testWidgets:2`](#symbol-bd4485544ebad9b7) | Vyhodí `Exception` (selhané načtení). |
| <a id="symbol-9d438793801a5a9b"></a>`SYMBOL-9d438793801a5a9b` · 114–127 | `main.@group:1.@testWidgets:3.@nacist:1`, načtení `nacist` | [případ 3.3 `main.@group:1.@testWidgets:3`](#symbol-3068011344df219e) | Vrátí ručně složený `VyzivaDne`: 1 jídlo, 0 úplných; sacharidy 20 g s 1 známým; kcal, bílkoviny, tuky a vláknina bez součtu s 1 neznámým; zdroj `ZdrojVyzivyDne.telefon`. |
| <a id="symbol-32c8c7ccc3b76d80"></a>`SYMBOL-32c8c7ccc3b76d80` · 152–170 | `main.@group:2.@setUp:1.@onRequest:1`, obsluha `onRequest` interceptoru | [registrace `main.@group:2.@setUp:1`](#symbol-ec0fe6cb8bbcf3ae) | Požadavek s cestou končící `/statistics/nutrition/day` zapíše parametr `date` do `dotazyNaDen` a odpoví stavem 200 s tělem z [`_denJson`](#symbol-91d7adf508dfed0f) (2 jídla, 1 úplné); jiný požadavek odpoví stavem 200 a prázdným seznamem. |
| <a id="symbol-4cf7d6f56bdf39a8"></a>`SYMBOL-4cf7d6f56bdf39a8` · 179 | `main.@group:2.@setUp:1.@when:1`, stub `when` | [registrace `main.@group:2.@setUp:1`](#symbol-ec0fe6cb8bbcf3ae) | Vybere getter `api.dio` pro `thenReturn(dio)`. |
| <a id="symbol-93cb1383d4874e6d"></a>`SYMBOL-93cb1383d4874e6d` · 57 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-bb3004cf90402dd5) | Vrátí [`_oneSupply`](#symbol-0ac494468cdcd7f8). |
| <a id="symbol-13d41a676909d95d"></a>`SYMBOL-13d41a676909d95d` · 57 | `main.@setUp:1.@when:1`, stub `when` | [registrace `main.@setUp:1`](#symbol-bb3004cf90402dd5) | Vybere volání `repo.list()`. |
| <a id="symbol-fa7eac3cd57c3037"></a>`SYMBOL-fa7eac3cd57c3037` · 72–75 | `main.@testWidgets:1.@when:1`, stub `when` | [případ 4.1 `main.@testWidgets:1`](#symbol-e82bd3b1f829c7e7) | Vybere volání `repo.consume(any(), idempotencyKey: any(named: 'idempotencyKey'))`. |
| <a id="symbol-4ec84e559438af23"></a>`SYMBOL-4ec84e559438af23` · 76 | `main.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.1 `main.@testWidgets:1`](#symbol-e82bd3b1f829c7e7) | Vrátí `pending.future`: odpověď serveru, která se dokončí až později. |
| <a id="symbol-fd70e8cc215ed96c"></a>`SYMBOL-fd70e8cc215ed96c` · 98 | `main.@testWidgets:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.2 `main.@testWidgets:2`](#symbol-c9fd59ae671e50cb) | Vrátí `pending.future`. |
| <a id="symbol-253a76bf14bf6881"></a>`SYMBOL-253a76bf14bf6881` · 98 | `main.@testWidgets:2.@when:1`, stub `when` | [případ 4.2 `main.@testWidgets:2`](#symbol-c9fd59ae671e50cb) | Vybere volání `repo.delete(any())`. |
| <a id="symbol-a94a076b987e612d"></a>`SYMBOL-a94a076b987e612d` · 118–121 | `main.@testWidgets:3.@when:1`, stub `when` | [případ 4.3 `main.@testWidgets:3`](#symbol-6b9ba71f1ab8ad8a) | Vybere volání `repo.consume(any(), idempotencyKey: any(named: 'idempotencyKey'))`. |
| <a id="symbol-d2b10df3b2b559c4"></a>`SYMBOL-d2b10df3b2b559c4` · 122 | `main.@testWidgets:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.3 `main.@testWidgets:3`](#symbol-6b9ba71f1ab8ad8a) | Vrátí mapu s `id` 1 a `quantity` 1. |
| <a id="symbol-b18f739c2b4ac5fb"></a>`SYMBOL-b18f739c2b4ac5fb` · 126 | `main.@testWidgets:3.@verify:1`, výběr volání pro `verify` | [případ 4.3 `main.@testWidgets:3`](#symbol-6b9ba71f1ab8ad8a) | Vybere `repo.list()`; `.called(1)` po prvním vykreslení. |
| <a id="symbol-581c24f54df6dd66"></a>`SYMBOL-581c24f54df6dd66` · 132–135 | `main.@testWidgets:3.@verify:2`, výběr volání pro `verify` | [případ 4.3 `main.@testWidgets:3`](#symbol-6b9ba71f1ab8ad8a) | Vybere `repo.consume(1, idempotencyKey: any(named: 'idempotencyKey'))`; `.called(1)`. |
| <a id="symbol-4ffe688acf30f10b"></a>`SYMBOL-4ffe688acf30f10b` · 137 | `main.@testWidgets:3.@verify:3`, výběr volání pro `verify` | [případ 4.3 `main.@testWidgets:3`](#symbol-6b9ba71f1ab8ad8a) | Vybere `repo.list()`; `.called(1)` po klepnutí (znovunačtení). |
| <a id="symbol-b8a928a79e5fee46"></a>`SYMBOL-b8a928a79e5fee46` · 36–41 | `main.@testWidgets:1.@builder:1`, `builder` widgetu `Builder` | [případ 5.1 `main.@testWidgets:1`](#symbol-75559eb624c95494) | Vrátí `Center` s tlačítkem `otevřít`; jeho `onPressed` otevře dialog. |
| <a id="symbol-cb15237fda9efc0e"></a>`SYMBOL-cb15237fda9efc0e` · 38 | `main.@testWidgets:1.@builder:1.@onPressed:1`, obsluha `onPressed` | [případ 5.1 `main.@testWidgets:1`](#symbol-75559eb624c95494) | Zavolá `showSupplyStockPrompt(ctx, kind: 'insulin')`. |
| <a id="symbol-28d87be0fec76754"></a>`SYMBOL-28d87be0fec76754` · 99–103 | `_TestShell.build.@onPressed:1`, obsluha `onPressed` tlačítka záložky | [metoda `_TestShell.build`](#symbol-a6d22cea37498fee) | Zavolá `TabNavigace.onTabTapped` se `shell`, indexem `i` a `keys`. |
| <a id="symbol-50929d80d10058a8"></a>`SYMBOL-50929d80d10058a8` · 124–125 | `main.@setUp:1.@builder:1`, `builder` obalu větví | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_TestShell`](#symbol-c9e4f3b2195672e4) se `shell` a `keys`. |
| <a id="symbol-5fae6854883edf60"></a>`SYMBOL-5fae6854883edf60` · 132 | `main.@setUp:1.@builder:2`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `PREHLED`. |
| <a id="symbol-80dfa7d1a41ce34f"></a>`SYMBOL-80dfa7d1a41ce34f` · 136 | `main.@setUp:1.@builder:3`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `DETAIL0`. |
| <a id="symbol-90e46ea33635f825"></a>`SYMBOL-90e46ea33635f825` · 145 | `main.@setUp:1.@builder:4`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `DENIK`. |
| <a id="symbol-c73c3a31ee831d66"></a>`SYMBOL-c73c3a31ee831d66` · 149 | `main.@setUp:1.@builder:5`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `DETAIL1`. |
| <a id="symbol-33f351ca3ac58612"></a>`SYMBOL-33f351ca3ac58612` · 158 | `main.@setUp:1.@builder:6`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `STATISTIKY`. |
| <a id="symbol-10723194482c201d"></a>`SYMBOL-10723194482c201d` · 167 | `main.@setUp:1.@builder:7`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `MENU`. |
| <a id="symbol-76dc7bd35f68c412"></a>`SYMBOL-76dc7bd35f68c412` · 171–172 | `main.@setUp:1.@builder:8`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `GARMIN` s `prazdnePole: true`. |
| <a id="symbol-304643ef5404fcf9"></a>`SYMBOL-304643ef5404fcf9` · 176 | `main.@setUp:1.@builder:9`, `builder` trasy | [registrace `main.@setUp:1`](#symbol-cae85f14c680dd7e) | Vrátí [`_Formular`](#symbol-c868c51eaa5ac030). |
| <a id="symbol-4a15abe729c602f7"></a>`SYMBOL-4a15abe729c602f7` · 285 | `main.@testWidgets:7.@builder:1`, `builder` trasy `MaterialPageRoute` | [případ 6.7 `main.@testWidgets:7`](#symbol-f695a4398a50705e) | Vrátí [`_Stranka`](#symbol-d959388112ea670e) `PRUVODCE`. |
| <a id="symbol-8293f334f41bc6ea"></a>`SYMBOL-8293f334f41bc6ea` · 302–308 | `main.@testWidgets:8.@builder:1`, `builder` trasy `MaterialPageRoute` | [případ 6.8 `main.@testWidgets:8`](#symbol-484f01d1001d279a) | Vrátí `PopScope` s `canPop: false`, obsluhou `onPopInvokedWithResult` a dítětem [`_Stranka`](#symbol-d959388112ea670e) `HLIDANA`. |
| <a id="symbol-fa491e0d5279bcb2"></a>`SYMBOL-fa491e0d5279bcb2` · 304–306 | `main.@testWidgets:8.@builder:1.@onPopInvokedWithResult:1`, obsluha `onPopInvokedWithResult` | [případ 6.8 `main.@testWidgets:8`](#symbol-484f01d1001d279a) | Když návrat neproběhl (`didPop` je `false`), zvýší počítadlo `pokusy` případu. |
| <a id="symbol-3450f8f84c5a12e1"></a>`SYMBOL-3450f8f84c5a12e1` · 49 | `main.@testWidgets:1.@onTap:1`, obsluha `onTap` | [případ 7.1 `main.@testWidgets:1`](#symbol-5d337b15352c61dc) | Prázdná obsluha klepnutí na záložku (bez akcentu). |
| <a id="symbol-e4c97e3450c97dfe"></a>`SYMBOL-e4c97e3450c97dfe` · 57 | `main.@testWidgets:1.@onTap:2`, obsluha `onTap` | [případ 7.1 `main.@testWidgets:1`](#symbol-5d337b15352c61dc) | Prázdná obsluha klepnutí na záložku (s tyrkysovým akcentem). |
| <a id="symbol-628fe06402880c74"></a>`SYMBOL-628fe06402880c74` · 90 | `main.@testWidgets:2.@now:1`, hodiny `now` | [případ 7.2 `main.@testWidgets:2`](#symbol-2ed873681853a90d) | Vrátí čas `now` případu (bez akcentu). |
| <a id="symbol-fe239b66c16e36ea"></a>`SYMBOL-fe239b66c16e36ea` · 97 | `main.@testWidgets:2.@now:2`, hodiny `now` | [případ 7.2 `main.@testWidgets:2`](#symbol-2ed873681853a90d) | Vrátí čas `now` případu (s růžovým akcentem). |
| <a id="symbol-c71027f5f7057727"></a>`SYMBOL-c71027f5f7057727` · 152 | `main.@group:1.@test:1.@where:1`, filtr `where` | [případ 8.1 `main.@group:1.@test:1`](#symbol-250db16048e17812) | Ponechá klíče ARB, které nezačínají `@` (metadata). |
| <a id="symbol-bd1fc194a6ee003a"></a>`SYMBOL-bd1fc194a6ee003a` · 228 | `main.@group:2.@testWidgets:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.6 `main.@group:2.@testWidgets:2`](#symbol-5495bd303216b9f4) | Dokončí se bez hodnoty (stub `setLocale`). |
| <a id="symbol-ce97bf6e5b1ddccc"></a>`SYMBOL-ce97bf6e5b1ddccc` · 228 | `main.@group:2.@testWidgets:2.@when:1`, stub `when` | [případ 8.6 `main.@group:2.@testWidgets:2`](#symbol-5495bd303216b9f4) | Vybere volání `notifier.setLocale(any())`. |
| <a id="symbol-50394d62f6ce7dd6"></a>`SYMBOL-50394d62f6ce7dd6` · 229 | `main.@group:2.@testWidgets:2.@thenAnswer:2`, odpověď `thenAnswer` | [případ 8.6 `main.@group:2.@testWidgets:2`](#symbol-5495bd303216b9f4) | Vrátí `null` (stub `getProfile`). |
| <a id="symbol-afb894071c16c581"></a>`SYMBOL-afb894071c16c581` · 229 | `main.@group:2.@testWidgets:2.@when:2`, stub `when` | [případ 8.6 `main.@group:2.@testWidgets:2`](#symbol-5495bd303216b9f4) | Vybere volání `profile.getProfile()`. |
| <a id="symbol-256c84f1ddeffe85"></a>`SYMBOL-256c84f1ddeffe85` · 242 | `main.@group:2.@testWidgets:2.@builder:1`, `builder` widgetu `Builder` | [případ 8.6 `main.@group:2.@testWidgets:2`](#symbol-5495bd303216b9f4) | Vrátí výsledek `const CgmSourceStep().build(context)` v kontextu s `BlocProvider` cubitu. |
| <a id="symbol-2340263cebbba2de"></a>`SYMBOL-2340263cebbba2de` · 431 | `main.@group:4.@testWidgets:1.@onOpenSettings:1`, obsluha `onOpenSettings` | [případ 8.18 `main.@group:4.@testWidgets:1`](#symbol-e0d7684428aac425) | Zvýší počítadlo `klepnuto` případu. |
| <a id="symbol-29734e08d51e8d0b"></a>`SYMBOL-29734e08d51e8d0b` · 448 | `main.@group:4.@testWidgets:2.@onOpenSettings:1`, obsluha `onOpenSettings` | [případ 8.19 `main.@group:4.@testWidgets:2`](#symbol-2e96dd30861c733e) | Prázdná obsluha. |
| <a id="symbol-2f504a6dba693c5c"></a>`SYMBOL-2f504a6dba693c5c` · 45 | `_registruj.@when:1`, stub `when` | [helper `_registruj`](#symbol-b20479fbda30cff1) | Vybere volání `cache.getRecent(limit: any(named: 'limit'))`. |
| <a id="symbol-d8499164c50a14cd"></a>`SYMBOL-d8499164c50a14cd` · 46 | `_registruj.@thenAnswer:1`, odpověď `thenAnswer` | [helper `_registruj`](#symbol-b20479fbda30cff1) | Vrátí prázdný seznam `PublicFoodCacheRow`. |
| <a id="symbol-096cb344ef761d87"></a>`SYMBOL-096cb344ef761d87` · 47 | `_registruj.@when:2`, stub `when` | [helper `_registruj`](#symbol-b20479fbda30cff1) | Vybere volání `cache.searchByName(any(), limit: any(named: 'limit'))`. |
| <a id="symbol-c98e38944739002a"></a>`SYMBOL-c98e38944739002a` · 48 | `_registruj.@thenAnswer:2`, odpověď `thenAnswer` | [helper `_registruj`](#symbol-b20479fbda30cff1) | Vrátí prázdný seznam `PublicFoodCacheRow`. |
| <a id="symbol-eb1cd0476270b773"></a>`SYMBOL-eb1cd0476270b773` · 50 | `_registruj.@when:3`, stub `when` | [helper `_registruj`](#symbol-b20479fbda30cff1) | Vybere getter `net.isOnline` pro `thenReturn(true)`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „všechna pole“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje zdroj stránky Nastavení a přehledu a soubory lokalizací jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky a komentáře o rozhodnutích a stavu před opravou („Dnes spadne“, „PROČ BY TO NA KÓDU PŘED … SPADLO“, „dřív“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 2 a 7 se liší od zmrazeného pinu a oba mají posunuté rozsahy (zmrazený rozsah je u dotčených identit uveden jako historie); nový symbol mimo zmrazený inventář není. Přiřazení všech 260 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Volání `blocTest` v modulu 1 nemají identitu a nejsou klíči C1. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/presentation/pages/settings/settings_page.dart`, `lib/presentation/pages/dashboard/dashboard_page.dart`, `lib/presentation/widgets/main_scaffold.dart` a lokalizace `lib/l10n/app_cs.arb`, `app_en.arb` a `app_sk.arb`. Nečetl se ani sdílený testovací helper `test/helpers/mock_user_settings_service.dart` (moduly 1, 2 a 8) a testy zmíněné v komentářích (U12 B3, souhlasy Nastavení). Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
