# Testy mobilu: start aplikace, tep po dokončení průvodce a časové pásmo po návratu do popředí

**Vlastník oblasti:** vývoj / testy mobilní aplikace: vykreslení aplikace při startu, okamžitý tep dohledu po dokončení průvodce a synchronizace časového pásma profilu při startu a po návratu do popředí (brzda, potvrzení serverem, detekce zóny a textové kontroly napojení).  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/widget_test.dart` | `7defcd1b38c0a648252662381ff39dbc4aba29da5aa13019cc16fa46125ec838` | 62 |
| `mobile/test/wizard_tep_po_dokonceni_2026_09_21_test.dart` | `2d23b97469832b0c3035d7dbf1470b612617324136ba4fcff30fe7d03174ca32` | 136 |
| `mobile/test/zona_po_navratu_do_popredi_2026_09_23_test.dart` | `0fc0ea5a7482515a4ee1d05701cb1aa611f05846c1ad049c4ccb8d6ad79c62fb` | 280 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Synchronizace časového pásma](../mobile/synchronizace-casoveho-pasma.md) · [Časové pásmo telefonu a profilu](../../technika/casove-pasmo-telefon-profil.md) · [Sdílený cubit průvodce](../mobile/pruvodce-sdileny-cubit.md) · [Přihlášení](../mobile/prihlaseni.md)

Tři mobilní testové moduly hlídají vykreslení aplikace při startu, okamžitý tep dohledu po dokončení průvodce a srovnání časového pásma profilu po návratu aplikace do popředí (brzdu opakovaných kontrol, potvrzení zóny serverem, zrcadlo zóny pro Libre, detekci zóny a textové kontroly napojení). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které opouštějí telefon

Žádný z testů nedokládá ochranu soukromí obecně. S údaji, které telefon odesílá, souvisí jen několik asercí nad atrapou zápisu profilu v modulu časového pásma:

- [Modul 3, případ 3.1](#symbol-58c6aaad44a1e1f7): odeslaná mapa profilu obsahuje jen pole `timezone`.
- [Modul 3, případ 3.2](#symbol-3af7547ba88f9c80): beze změny zóny se neodešle nic.
- [Modul 3, případ 3.6](#symbol-eff6f1c105bb9e7c): nepřihlášený uživatel neodešle nic.

Moduly 1 a 2 data mimo telefon neověřují: tep po dokončení průvodce nahrazuje closure a jeho obsah se nekontroluje, start aplikace běží jen s atrapami. Testy neobsahují e-maily, hesla, tokeny ani sériová čísla.

V souborech je 60 evidovaných identit: 19 terminálních test cases, 8 vlastních pomocných definic (atrapy mocktail, falešné okolí služby časového pásma s metodou a lokální funkce `main`), 10 registračních kořenů (`main` modulů, jejich `setUp` a `tearDown` a skupiny) a 23 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Čas je v hodinách, minutách, sekundách nebo milisekundách podle testu (hodiny atrapy, výchozí interval kontrol 5 min, časový limit 2 s, čekání 100 ms); zóny jsou názvy IANA. Glykémie, dávky inzulinu ani sacharidy se v testech nevyskytují. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-TIMEZONE-OFFSET-FINGERPRINT](../../technika/casove-pasmo-telefon-profil.md#otisk-offsetu) — otisk offsetů a výběr kandidátní zóny (modul 3, případ 11).
- [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu) — brzda opakované kontroly při návratu do popředí (modul 3, případy 1–7).
- [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu) — potvrzení zóny serverem a zrcadlo zóny pro Libre (modul 3, případy 1–10).
- [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma) — rozhodnutí o upozornění na změnu pásma uvnitř `_sync`; případy ho pohánějí, upozornění ale nekontrolují (modul 3, případy 1–4 a 6–10).

Vazbu má každý případ, který spouští kód karty. Případy modulu 3, které volají `syncOnResume` nebo `syncAtStartup`, procházejí `_sync` (symbol karet potvrzení profilu a upozornění); vazbu na upozornění mají jen ty, v nichž `_sync` dojde za kontrolu prázdného názvu zóny. Při startu (`syncAtStartup`) se brzda návratu nepoužije. Moduly 1 a 2 (start aplikace, dokončení a přeskočení průvodce) a textové kontroly zdroje vlastní CALC vazbu nemají; u každého případu je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `widget_test.dart`

**Zdroj:** `mobile/test/widget_test.dart`

Výchozí widgetový test aplikace: vloží celou aplikaci [`GlucoBiteApp`](../mobile/aktualizace-obrazovky.md#symbol-3b2c9cf9dffdcfa5) a nechá ji vykreslit. Lifecycle připraví `GetIt` s atrapou [`AuthRepository`](../mobile/prihlaseni.md#symbol-5aec147b4b7bd10a) ([`AuthRepository.isAuthenticated`](../mobile/prihlaseni.md#symbol-53d8291996e8205f) i [`AuthRepository.tryAutoLogin`](../mobile/prihlaseni.md#symbol-76ea422f0a693b30) vrací `false`), skutečným [`AuthStorage`](../mobile/prihlaseni.md#symbol-00cb9db0325115b7) nad atrapou zabezpečeného úložiště, skutečným [`AppSettingsNotifier`](../mobile/app-settings-notifier.md#symbol-80d4ccac95a14137) a [`AuthStateNotifier`](../mobile/prihlaseni.md#symbol-881b9cf7e3ef3eb2) a atrapou [`UserSettingsService`](../mobile/mistni-nastaveni.md#symbol-9a14c3b6f142674a) z helperu `createMockUserSettingsService` (soubor `test/helpers/mock_user_settings_service.dart` se v tomto balíku nečetl; popis přípravy vychází jen z volání v testu). Komentáře v lifecycle a v případu (`LoginPage.initState`, `_tryAutoLogin`, AUDIT-FIX 2026-06 #5, záznam z 4. 8. 2026, proč ne `pumpAndSettle`) jsou tvrzení autora testu o produkčním kódu; přihlašovací obrazovku `LoginPage` (přijatá reference [Přihlašovací obrazovka](../mobile/prihlaseni-obrazovka.md)) modul neověřuje.

### Dohledatelné test cases

<a id="symbol-7bdf5a746ca55876"></a>
#### 1.1 Aplikace se vykreslí bez chyby

**ID:** `SYMBOL-7bdf5a746ca55876` · **Volání `testWidgets`:** ř. 53 · **Callback:** `53–61` · **Původní název:** `App renders without errors`

**Příprava:** Lifecycle [`main.@setUp:1`](#symbol-88f784e407d7ba2c). Případ vloží `const GlucoBiteApp()`, zavolá `pump()` a potom `pump` o 100 ms.

**Požadovaný assert contract:** Případ nemá vlastní `expect`. Požaduje jen, aby vložení aplikace a následné pumpování proběhly bez vyhozené výjimky; výjimka zachycená při vykreslení by případ v `testWidgets` shodila.

**Meze:** Obsah obrazovky se nekontroluje, ani to, že je zobrazena přihlašovací obrazovka. Čekání 100 ms nedokládá, že asynchronní přihlašovací logika doběhla; že ji `pumpAndSettle` nikdy neusadí, je tvrzení komentáře. Vazba: spuštění aplikace nic nepočítá; v `vypocty-vyznam.json` žádná přijatá karta nevede symbol `GlucoBiteApp`, `LoginPage`, `AppSettingsNotifier`, `AuthStateNotifier` ani `AuthStorage`.

### Vlastní pomocné definice a registrace

<a id="symbol-e81c478c5e3d1992"></a>
#### `MockAuthRepository`

**ID:** `SYMBOL-e81c478c5e3d1992` · **Umístění:** `15` · **Role:** atrapa nebo třída na oko

Atrapa mocktail (`Mock`) implementující [`AuthRepository`](../mobile/prihlaseni.md#symbol-5aec147b4b7bd10a). Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-88f784e407d7ba2c).

<a id="symbol-382f240f03e46614"></a>
#### `MockFlutterSecureStorage`

**ID:** `SYMBOL-382f240f03e46614` · **Umístění:** `17` · **Role:** atrapa nebo třída na oko

Atrapa mocktail (`Mock`) implementující `FlutterSecureStorage`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-88f784e407d7ba2c).

<a id="symbol-cc8240d284c639b3"></a>
#### `main`

**ID:** `SYMBOL-cc8240d284c639b3` · **Umístění:** `19–62` · **Role:** registrační kořen

Lokální `void main()` registruje `setUp`, `tearDown` a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-88f784e407d7ba2c"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-88f784e407d7ba2c` · **Volání:** ř. 20 · **Umístění:** `20–49` · **Role:** registrační kořen

Před každým případem resetuje `GetIt.instance`. Atrapa přihlášení [`MockAuthRepository`](#symbol-e81c478c5e3d1992) vrací pro `isAuthenticated` i `tryAutoLogin()` `false`; atrapa úložiště [`MockFlutterSecureStorage`](#symbol-382f240f03e46614) vrací pro `read` s libovolným `key` `null`. Nastavení je atrapa z `createMockUserSettingsService()`. Zaregistruje singletony `AuthRepository` (atrapa), `AuthStorage` nad atrapou úložiště, `AppSettingsNotifier` nad atrapou nastavení, nový `AuthStateNotifier` a `UserSettingsService` (atrapa).

<a id="symbol-06e230ddc0f2490c"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-06e230ddc0f2490c` · **Volání:** ř. 51 · **Umístění:** `51` · **Role:** registrační kořen

Po každém případu resetuje `GetIt.instance`.

## Modul 2: `wizard_tep_po_dokonceni_2026_09_21_test.dart`

**Zdroj:** `mobile/test/wizard_tep_po_dokonceni_2026_09_21_test.dart`

Mobilní modul (backlog, balíček B2, 21. 9. 2026) hlídá, že [`WizardCubit.completeWizard`](../mobile/pruvodce-sdileny-cubit.md#symbol-f362d32cb2cbc629) po zápisu přepínačů alarmů pošle okamžitý tep dohledu a že [`WizardCubit.v1SkipWizard`](../mobile/pruvodce-sdileny-cubit.md#symbol-976d94ce3d23b0c3) tep neposílá. Cubit [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf) vzniká přes [`WizardCubit.new`](../mobile/pruvodce-sdileny-cubit.md#symbol-5f1225a8c780ac0e) s atrapou [`AppSettingsNotifier`](../mobile/app-settings-notifier.md#symbol-80d4ccac95a14137), skutečnou [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd), atrapou [`ProfileRepository`](../mobile/profil-klient-a-stav.md#symbol-37b3e54a23ffa480) a atrapou nastavení `MockUserSettingsService` z helperu `createMockUserSettingsService` (soubor `test/helpers/mock_user_settings_service.dart` se v tomto balíku nečetl). Skutečný tep nahrazuje closure předaná jako `sendHeartbeatNow`; `BackgroundCgmService` ani `MonitorHeartbeatReporter` se nevolají. Hlavička vyjmenovává 4 hlídané body a 3 mutace, které podle autora test „zčervenaly“; to jsou tvrzení autora testu, mutace se zde nezkoušely. Přepínač dolního alarmu čte případ 2.2 přes [`PrefKeys`](../mobile/konfigurace-a-klice-predvoleb.md#symbol-35c1fe9f547b2e14).

### Dohledatelné test cases

<a id="symbol-177270b524a4c087"></a>
#### 2.1 Dokončení průvodce odešle tep právě jednou

**ID:** `SYMBOL-177270b524a4c087` · **Volání `test`:** ř. 78 · **Callback:** `78–88` · **Původní název:** `completeWizard pošle tep PRÁVĚ JEDNOU`

**Příprava:** [`main.cubit`](#symbol-0bc21ac350a25ec3) s tepem, který jen zvýší čítač `volani`. Případ zavolá `completeWizard()` a potom počká `Future.delayed(Duration.zero)` (komentář: mikrotaskům dát šanci doběhnout).

**Požadovaný assert contract:** `volani` je 1. Nakonec `close()` cubitu.

**Meze:** Obsah tepu ani jeho doručení se nekontroluje; skutečný tep nahrazuje closure. Vazba: dokončení a přeskočení průvodce nemá přijatou CALC kartu (žádná karta v `vypocty-vyznam.json` nevede symbol `WizardCubit`); převod jednotek `UserSettingsService.mgdlToMmol` z karty `CALC-LOCAL-GLUCOSE-CONVERSION` se při výchozí jednotce mmol/L stavu průvodce (`wizard_state.dart`) nevolá.

<a id="symbol-09d5f2148c972c6b"></a>
#### 2.2 Tep odchází až po zápisu přepínačů alarmů

**ID:** `SYMBOL-09d5f2148c972c6b` · **Volání `test`:** ř. 90 · **Callback:** `90–106` · **Původní název:** `tep odchází AŽ PO zápisu přepínačů alarmů`

**Příprava:** [`main.cubit`](#symbol-0bc21ac350a25ec3) s tepem, který v okamžiku volání přečte ze `SharedPreferences` hodnotu `PrefKeys.notifLowEnabled`. Potom `completeWizard()` a `Future.delayed(Duration.zero)`.

**Požadovaný assert contract:** Přečtená hodnota je `true` (důvod: kdyby tep odešel dřív, hlásil by serveru stav před průvodcem). Nakonec `close()`.

**Meze:** Ověřuje jen přepínač dolního alarmu; ostatní přepínače a prahy alarmů ani jejich hodnoty se nekontrolují. Vazba: dokončení a přeskočení průvodce nemá přijatou CALC kartu (žádná karta v `vypocty-vyznam.json` nevede symbol `WizardCubit`); převod jednotek `UserSettingsService.mgdlToMmol` z karty `CALC-LOCAL-GLUCOSE-CONVERSION` se při výchozí jednotce mmol/L stavu průvodce (`wizard_state.dart`) nevolá.

<a id="symbol-af0a74351a3ab80a"></a>
#### 2.3 Visící tep nezdrží dokončení průvodce

**ID:** `SYMBOL-af0a74351a3ab80a` · **Volání `test`:** ř. 108 · **Callback:** `108–124` · **Původní název:** `selhání tepu nezdrží ani neshodí dokončení průvodce`

**Příprava:** `Completer` `nikdy`, který se dokončí až na konci případu; [`main.cubit`](#symbol-0bc21ac350a25ec3) s tepem, který zvýší `volani` a vrátí `nikdy.future` (komentář: tep visí kvůli síti). `completeWizard()` s limitem `timeout` 2 s.

**Požadovaný assert contract:** `completeWizard` doběhne do 2 s (jinak `TimeoutException`), `volani` je 1, `state.isSaving` je `false` (důvod: průvodce se musí dokončit) a atrapa nastavení zaznamenala právě 1 volání `setWizardCompleted(true)` ([`UserSettingsService.setWizardCompleted`](../mobile/mistni-nastaveni.md#symbol-8735f84605a961b2)). Potom `close()` a dokončení `nikdy`.

**Meze:** Název mluví i o tom, že selhání tepu průvodce „neshodí“; případ ale tep jen nechá viset a tep, který vyhodí chybu, nezkouší. Vazba: dokončení a přeskočení průvodce nemá přijatou CALC kartu (žádná karta v `vypocty-vyznam.json` nevede symbol `WizardCubit`); převod jednotek `UserSettingsService.mgdlToMmol` z karty `CALC-LOCAL-GLUCOSE-CONVERSION` se při výchozí jednotce mmol/L stavu průvodce (`wizard_state.dart`) nevolá.

<a id="symbol-5037bcafb145f6ee"></a>
#### 2.4 Přeskočení průvodce V1 tep neposílá

**ID:** `SYMBOL-5037bcafb145f6ee` · **Volání `test`:** ř. 126 · **Callback:** `126–135` · **Původní název:** `v1SkipWizard tep neposílá (není co hlásit)`

**Příprava:** [`main.cubit`](#symbol-0bc21ac350a25ec3) s tepem, který zvýší `volani`; `v1SkipWizard()` a `Future.delayed(Duration.zero)`.

**Požadovaný assert contract:** `volani` je 0. Nakonec `close()`.

**Meze:** Že přeskočení nic nezapisuje („není co hlásit“), případ neověřuje. Vazba: dokončení a přeskočení průvodce nemá přijatou CALC kartu (žádná karta v `vypocty-vyznam.json` nevede symbol `WizardCubit`); převod jednotek `UserSettingsService.mgdlToMmol` z karty `CALC-LOCAL-GLUCOSE-CONVERSION` se při výchozí jednotce mmol/L stavu průvodce (`wizard_state.dart`) nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-af347f396d774546"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-af347f396d774546` · **Umístění:** `47` · **Role:** atrapa nebo třída na oko

Atrapa mocktail (`Mock`) implementující [`AppSettingsNotifier`](../mobile/app-settings-notifier.md#symbol-80d4ccac95a14137). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho helper [`main.cubit`](#symbol-0bc21ac350a25ec3).

<a id="symbol-f92625a867325477"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-f92625a867325477` · **Umístění:** `49` · **Role:** atrapa nebo třída na oko

Atrapa mocktail (`Mock`) implementující [`ProfileRepository`](../mobile/profil-klient-a-stav.md#symbol-37b3e54a23ffa480). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-34c418bfbbf3156b), [`main.@setUp:1`](#symbol-dfc8b338b5a361ce).

<a id="symbol-34c418bfbbf3156b"></a>
#### `main`

**ID:** `SYMBOL-34c418bfbbf3156b` · **Umístění:** `51–136` · **Role:** registrační kořen

Nejprve zavolá `TestWidgetsFlutterBinding.ensureInitialized()` a deklaruje pozdě přiřazované `settings` (atrapa nastavení) a `profile` (atrapa profilu). Lokální `void main()` registruje `setUp` a 4 případy na nejvyšší úrovni a definuje lokální funkci [`main.cubit`](#symbol-0bc21ac350a25ec3); volajícím je testovací framework.

<a id="symbol-dfc8b338b5a361ce"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-dfc8b338b5a361ce` · **Volání:** ř. 57 · **Umístění:** `57–64` · **Role:** registrační kořen

Před každým případem: prázdné `SharedPreferences` v paměti (`setMockInitialValues`), `settings` z `createMockUserSettingsService()` a `profile` = [`_MockProfileRepository`](#symbol-f92625a867325477); `getProfile()` vrací `null` a `updateProfile` s libovolnou mapou vrací prázdnou mapu.

<a id="symbol-0bc21ac350a25ec3"></a>
#### `main.cubit`

**ID:** `SYMBOL-0bc21ac350a25ec3` · **Umístění:** `66–76` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-34c418bfbbf3156b)

Lokální funkce `main`: vytvoří [`_MockAppSettingsNotifier`](#symbol-af347f396d774546) se stubem `setLocale` (libovolný argument, prázdná odpověď) a vrátí `WizardCubit` se `settings`, touto atrapou, skutečnou `LibreLinkUpService()`, `profile` a předaným `tep` jako `sendHeartbeatNow`. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

## Modul 3: `zona_po_navratu_do_popredi_2026_09_23_test.dart`

**Zdroj:** `mobile/test/zona_po_navratu_do_popredi_2026_09_23_test.dart`

Mobilní modul (backlog, 23. 9. 2026; podle hlavičky rozhodnutí majitele z 22. 9. 2026, že zóna pacienta má odpovídat jeho aktuální poloze) hlídá, že [`TimezoneSyncService`](../mobile/synchronizace-casoveho-pasma.md#symbol-7f3b548f06328006) srovná časové pásmo profilu i po návratu aplikace do popředí, ne jen při startu. Případy 3.1–3.10 sestaví službu přes [`TimezoneSyncService.new`](../mobile/synchronizace-casoveho-pasma.md#symbol-d925b511e24ebecb) s falešným okolím [`_Svet`](#symbol-d70570c92713268a) (detekce, zápis profilu, přihlášení, hodiny) a volají [`TimezoneSyncService.initAtStartup`](../mobile/synchronizace-casoveho-pasma.md#symbol-94ab1bc73110697d), [`TimezoneSyncService.syncOnResume`](../mobile/synchronizace-casoveho-pasma.md#symbol-6c760e7fba606090) nebo [`TimezoneSyncService.syncAtStartup`](../mobile/synchronizace-casoveho-pasma.md#symbol-2af99932efd951dd); výsledek je hodnota [`TimezoneSyncOutcome`](../mobile/synchronizace-casoveho-pasma.md#symbol-bec895320d8ea77d), případ 3.1 čte i [`TimezoneSyncService.detectedTimeZone`](../mobile/synchronizace-casoveho-pasma.md#symbol-ba4964fb46e01b89). Případ 3.11 volá skutečnou detekci [`detectIanaTimeZone`](../mobile/synchronizace-casoveho-pasma.md#symbol-9d1f60a7820c8c26) a případy 3.12–3.14 jen čtou soubory aplikace jako text. Potvrzenou zónu čtou případy z `SharedPreferences` pod klíčem `kProfileTimezoneSyncedKey`, zrcadlo pro Libre pod [`PrefKeys`](../mobile/konfigurace-a-klice-predvoleb.md#symbol-35c1fe9f547b2e14) `cgmLibreTimezone`. Hlavička vyjmenovává 10 hlídaných bodů; detekce v případu 3.11 mezi nimi není a body 8 a 9 pokrývá víc případů. Konstanty modulu jsou `praha` (`Europe/Prague`) a `newYork` (`America/New_York`).

### Dohledatelné test cases

<a id="symbol-58c6aaad44a1e1f7"></a>
#### 3.1 Po změně zóny se nová zóna odešle a uloží jako potvrzená

**ID:** `SYMBOL-58c6aaad44a1e1f7` · **Volání `test`:** ř. 85 · **Callback:** `86–104` · **Skupina:** [`main.@group:1`](#symbol-56788bb480a748ba) · **Původní název:** `1. po změně zóny se nová zóna odešle a uloží jako potvrzená`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) s potvrzenou zónou `Europe/Prague`; [`_Svet`](#symbol-d70570c92713268a) a služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) a `initAtStartup()` (komentář: start v Praze). Potom zóna `America/New_York` (komentář: přelet), hodiny +9 h a `syncOnResume()`.

**Požadovaný assert contract:** Výsledek je `TimezoneSyncOutcome.sent`; seznam odeslaných map je přesně jedna mapa `{timezone: America/New_York}`; ve `SharedPreferences` je `America/New_York` pod potvrzenou zónou i pod `PrefKeys.cgmLibreTimezone` (komentář AUD8-006: kanonická zóna pro naivní časy Abbott = zóna potvrzená serverem) a `detectedTimeZone` je `America/New_York`.

**Meze:** Server, síť ani skutečná detekce se nespouštějí; zónu i odpověď serveru dodává [`_Svet`](#symbol-d70570c92713268a). Upozornění na změnu pásma případ nekontroluje. Vazba: [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu), [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-3af7547ba88f9c80"></a>
#### 3.2 Beze změny zóny se nic neodešle

**ID:** `SYMBOL-3af7547ba88f9c80` · **Volání `test`:** ř. 106 · **Callback:** `106–117` · **Skupina:** [`main.@group:1`](#symbol-56788bb480a748ba) · **Původní název:** `2. beze změny zóny se ⛔ NIC neodešle`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) s potvrzenou zónou `Europe/Prague`; [`_Svet`](#symbol-d70570c92713268a) a služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) a `initAtStartup()`. Zóna beze změny, hodiny +1 h a `syncOnResume()`.

**Požadovaný assert contract:** Výsledek je `unchanged` a seznam odeslaných map je prázdný (důvod: zóna stejná, žádný request).

**Meze:** Že se služba neptala na přihlášení, případ nekontroluje. Vazba: [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu), [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-b6a7ae7e923402b6"></a>
#### 3.3 Chyba sítě nespadne a po intervalu se zkusí znovu

**ID:** `SYMBOL-b6a7ae7e923402b6` · **Volání `test`:** ř. 119 · **Callback:** `119–140` · **Skupina:** [`main.@group:1`](#symbol-56788bb480a748ba) · **Původní název:** `3. chyba sítě ⛔ nespadne a po intervalu se zkusí znovu`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) s potvrzenou zónou `Europe/Prague`; [`_Svet`](#symbol-d70570c92713268a) se `sitPada` (zápis profilu vyhodí `SocketException`) a služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) a `initAtStartup()`. Zóna `America/New_York`, hodiny +9 h a první `syncOnResume()`; potom síť zpět, hodiny +6 min a druhé `syncOnResume()`.

**Požadovaný assert contract:** První výsledek je `failed` a potvrzená zóna ve `SharedPreferences` zůstane `Europe/Prague` (důvod: neúspěch se nesmí tvářit jako sync). Druhý výsledek je `sent` a seznam odeslaných map je přesně `{timezone: America/New_York}`.

**Meze:** Interval kontrol je výchozích 5 min z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1); přesnou mez intervalu případ nezkouší (6 min je nad ní). Neúspěšný pokus se do seznamu odeslaných nezapíše, protože atrapa hází před zápisem. Vazba: [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu), [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-951823d3440de450"></a>
#### 3.4 Brzda: druhý návrat krátce po prvním ani nedetekuje

**ID:** `SYMBOL-951823d3440de450` · **Volání `test`:** ř. 142 · **Callback:** `142–165` · **Skupina:** [`main.@group:1`](#symbol-56788bb480a748ba) · **Původní název:** `4. brzda: druhý návrat krátce po prvním ⛔ ani nedetekuje`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) s potvrzenou zónou `Europe/Prague`; [`_Svet`](#symbol-d70570c92713268a) a služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) a `initAtStartup()`; uloží počet detekcí po startu. Hodiny +1 h a první `syncOnResume()`; potom zóna `America/New_York`, hodiny +30 s a druhé `syncOnResume()`; nakonec hodiny +5 min a třetí `syncOnResume()`.

**Požadovaný assert contract:** Po první kontrole přibyla právě 1 detekce. Druhý výsledek je `throttled`, počet detekcí se nezměnil (důvod: brzda = ani detekce) a seznam odeslaných map je prázdný. Třetí výsledek je `sent` a jediná odeslaná mapa má `timezone` `America/New_York`.

**Meze:** Přesnou mez intervalu případ nezkouší: třetí kontrola přichází 5 min 30 s po první. Vazba: [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu), [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-69b0729b928d3e99"></a>
#### 3.5 Selhaná detekce nic neposílá

**ID:** `SYMBOL-69b0729b928d3e99` · **Volání `test`:** ř. 167 · **Callback:** `168–182` · **Skupina:** [`main.@group:1`](#symbol-56788bb480a748ba) · **Původní název:** `5. detekce selže ⇒ ⛔ neposílá se nic (server zůstane na Praze)`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) bez potvrzené zóny; [`_Svet`](#symbol-d70570c92713268a) se zónou `null` a služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) a `initAtStartup()`. Hodiny +1 h a `syncOnResume()`.

**Požadovaný assert contract:** Výsledek je `detectionFailed`, seznam odeslaných map je prázdný a ve `SharedPreferences` chybí potvrzená zóna i `PrefKeys.cgmLibreTimezone` (důvod: bez potvrzení serverem se kanonická zóna Libre nemění).

**Meze:** Že server „zůstane na Praze“, je jen v názvu; server se nespouští. Upozornění na změnu pásma se v této větvi nepohání. Vazba: [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu), [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu).

<a id="symbol-eff6f1c105bb9e7c"></a>
#### 3.6 Nepřihlášený uživatel nic neodešle

**ID:** `SYMBOL-eff6f1c105bb9e7c` · **Volání `test`:** ř. 184 · **Callback:** `184–194` · **Skupina:** [`main.@group:1`](#symbol-56788bb480a748ba) · **Původní název:** `6. nepřihlášený uživatel ⇒ ⛔ žádný request`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) s potvrzenou zónou `Europe/Prague`; [`_Svet`](#symbol-d70570c92713268a) s `prihlasen` `false` a služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) a `initAtStartup()`. Zóna `America/New_York`, hodiny +1 h a `syncOnResume()`.

**Požadovaný assert contract:** Výsledek je `notAuthenticated` a seznam odeslaných map je prázdný.

**Meze:** Potvrzená zóna ani upozornění na změnu pásma se nekontrolují; že by request skončil chybou přihlášení, je jen v komentáři hlavičky. Vazba: [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu), [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-01eca8ba9e502927"></a>
#### 3.7 Nepotvrzená zóna se neuloží jako synchronizovaná

**ID:** `SYMBOL-01eca8ba9e502927` · **Volání `test`:** ř. 196 · **Callback:** `196–206` · **Skupina:** [`main.@group:1`](#symbol-56788bb480a748ba) · **Původní název:** `7. server nepotvrdí ⇒ neuloží se jako synchronizované`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) s potvrzenou zónou `Europe/Prague`; [`_Svet`](#symbol-d70570c92713268a) s `odpovedServeru`, která vrátí `null` (komentář: starý backend), a služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) a `initAtStartup()`. Zóna `America/New_York`, hodiny +1 h a `syncOnResume()`.

**Požadovaný assert contract:** Výsledek je `notConfirmed` a potvrzená zóna ve `SharedPreferences` zůstane `Europe/Prague`.

**Meze:** `PrefKeys.cgmLibreTimezone` ani obsah odeslané mapy se nekontrolují. Vazba: [CALC-TIMEZONE-RESUME-THROTTLE](../../technika/casove-pasmo-telefon-profil.md#brzda-navratu), [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-012321d9cca31ec3"></a>
#### 3.8 Při startu se zónou shodnou s potvrzenou se nic neodešle

**ID:** `SYMBOL-012321d9cca31ec3` · **Volání `test`:** ř. 210 · **Callback:** `210–217` · **Skupina:** [`main.@group:2`](#symbol-b589b151522af7dc) · **Původní název:** `8a. zóna shodná s potvrzenou ⇒ ⛔ žádný request`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) s potvrzenou zónou `Europe/Prague`; [`_Svet`](#symbol-d70570c92713268a), služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1), `initAtStartup()` a `syncAtStartup()`.

**Požadovaný assert contract:** Výsledek je `unchanged` a seznam odeslaných map je prázdný.

**Meze:** Že jde o chování z `main.dart` „beze změny“, je jen v názvu skupiny; `main.dart` se nespouští. Brzdu návratu případ nepohání. Vazba: [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-78f71529c98d46e6"></a>
#### 3.9 První start bez potvrzené zóny pošle detekovanou zónu

**ID:** `SYMBOL-78f71529c98d46e6` · **Volání `test`:** ř. 219 · **Callback:** `219–227` · **Skupina:** [`main.@group:2`](#symbol-b589b151522af7dc) · **Původní název:** `8b. první start (nic potvrzeno) ⇒ pošle detekovanou zónu`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) bez potvrzené zóny; [`_Svet`](#symbol-d70570c92713268a), služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1), `initAtStartup()` a `syncAtStartup()`.

**Požadovaný assert contract:** Výsledek je `sent`, jediná odeslaná mapa má `timezone` `Europe/Prague` a ta je ve `SharedPreferences` uložena jako potvrzená zóna.

**Meze:** Že první synchronizace nezakládá upozornění na změnu pásma, případ nekontroluje. Vazba: [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-41d669ebb87e3415"></a>
#### 3.10 Když server vrátí jinou zónu, platí pro Libre zóna serveru

**ID:** `SYMBOL-41d669ebb87e3415` · **Volání `test`:** ř. 229 · **Callback:** `230–238` · **Skupina:** [`main.@group:2`](#symbol-b589b151522af7dc) · **Původní název:** `8c. server normalizuje jinak ⇒ Libre zóna = pravda SERVERU`

**Příprava:** [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd) bez potvrzené zóny; [`_Svet`](#symbol-d70570c92713268a) s `odpovedServeru`, která vrátí `Europe/Berlin`, služba z [`_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1), `initAtStartup()` a `syncAtStartup()`.

**Požadovaný assert contract:** Výsledek je `notConfirmed`; `PrefKeys.cgmLibreTimezone` je `Europe/Berlin` a potvrzená zóna ve `SharedPreferences` chybí.

**Meze:** Odeslaná mapa se nekontroluje. Vazba: [CALC-TIMEZONE-PROFILE-CONFIRMATION](../../technika/casove-pasmo-telefon-profil.md#potvrzeni-profilu), [CALC-TIMEZONE-CHANGE-NOTICE](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma).

<a id="symbol-51d63da3aa9165bc"></a>
#### 3.11 Detekce vrátí název zóny nebo null

**ID:** `SYMBOL-51d63da3aa9165bc` · **Volání `test`:** ř. 242 · **Callback:** `242–250` · **Skupina:** [`main.@group:3`](#symbol-c5f23d3c198460e7) · **Původní název:** `vrátí IANA název nebo null, nikdy nevyhodí`

**Příprava:** `detectIanaTimeZone(setLocal: false)` bez falešného okolí.

**Požadovaný assert contract:** Výsledek je `null` nebo `String`; není-li `null`, nezačíná `+` ani `-`.

**Meze:** Výsledek závisí na zóně prostředí, ve kterém by test běžel, a konkrétní název se neověřuje. Že detekce „nikdy nevyhodí“, dokládá jen jediné volání. Komentář o UTC na CI je tvrzení autora testu. Vazba: [CALC-TIMEZONE-OFFSET-FINGERPRINT](../../technika/casove-pasmo-telefon-profil.md#otisk-offsetu).

<a id="symbol-b700d9b9986b8c30"></a>
#### 3.12 Hlavní rámec volá kontrolu zóny při návratu do popředí (textová kontrola)

**ID:** `SYMBOL-b700d9b9986b8c30` · **Volání `test`:** ř. 254 · **Callback:** `254–265` · **Skupina:** [`main.@group:4`](#symbol-daa365c72310584e) · **Původní název:** `` 9. MainScaffold volá syncOnResume při `resumed` ``

**Příprava:** Přečte `lib/presentation/widgets/main_scaffold.dart` jako text a vezme úsek od `void didChangeAppLifecycleState(` po `Future<void> _showPendingNotification`.

**Požadovaný assert contract:** Začátek úseku je na pozici větší než 0; úsek obsahuje `AppLifecycleState.resumed` a `TimezoneSyncService.instance.syncOnResume()` (důvod: bez toho se zóna srovná zase až po restartu aplikace).

**Meze:** Jen textová přítomnost řetězců v úseku; že volání leží ve větvi `resumed`, se neověřuje. Chybí-li konec úseku, `substring` vyhodí chybu. Metodu [`_MainScaffoldState.didChangeAppLifecycleState`](../mobile/hlavni-ramec.md#symbol-fadd837bb2f1d545) případ nespouští. Vazba: textová kontrola zdroje; kód karet časového pásma se nespouští ani nečte.

<a id="symbol-c26dbe15ef4af575"></a>
#### 3.13 `main.dart` při startu volá tutéž službu zóny (textová kontrola)

**ID:** `SYMBOL-c26dbe15ef4af575` · **Volání `test`:** ř. 267 · **Callback:** `267–273` · **Skupina:** [`main.@group:4`](#symbol-daa365c72310584e) · **Původní název:** `9b. main.dart při startu používá TÝŽ mechanismus (žádný druhý)`

**Příprava:** Přečte `lib/main.dart` jako text.

**Požadovaný assert contract:** Text obsahuje `TimezoneSyncService.instance.initAtStartup()` i `TimezoneSyncService.instance.syncAtStartup()` a neobsahuje `tzdata.initializeTimeZones()` (důvod: detekce žije jen v `timezone_sync_service.dart`).

**Meze:** Že jiný mechanismus nikde není, případ nedokládá; hledá jen tento zakázaný řetězec a jen v `main.dart`. Vazba: textová kontrola zdroje; kód karet časového pásma se nespouští ani nečte.

<a id="symbol-276c3370d79f3fc9"></a>
#### 3.14 Balík `flutter_timezone` není v `pubspec.yaml` (textová kontrola)

**ID:** `SYMBOL-276c3370d79f3fc9` · **Volání `test`:** ř. 275 · **Callback:** `275–278` · **Skupina:** [`main.@group:4`](#symbol-daa365c72310584e) · **Původní název:** `10. ⛔ flutter_timezone se nepřidal (KGP past)`

**Příprava:** Přečte `pubspec.yaml` jako text.

**Požadovaný assert contract:** Text neobsahuje `flutter_timezone`.

**Meze:** Hledá podřetězec kdekoli v souboru, i v komentáři. Důvod „KGP past“ je tvrzení autora testu. Vazba: textová kontrola zdroje; kód karet časového pásma se nespouští ani nečte.

### Vlastní pomocné definice a registrace

<a id="symbol-d70570c92713268a"></a>
#### `_Svet`

**ID:** `SYMBOL-d70570c92713268a` · **Umístění:** `44–71` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 44, deklarace na ř. 45: falešné okolí služby. Pole: detekovaná zóna `zona` (výchozí `Europe/Prague`), `prihlasen` (výchozí `true`), `sitPada` (výchozí `false`), volitelná funkce `odpovedServeru`, hodiny `ted` (23. 9. 2026 10:00), seznam odeslaných map `odeslano` a čítač detekcí `detekci`. Podle výskytu jména ve zdroji ho používá 10 z 14 případů modulu (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10).

<a id="symbol-d19b9f9cd9cfeba1"></a>
#### `_Svet.sluzba`

**ID:** `SYMBOL-d19b9f9cd9cfeba1` · **Umístění:** `54–70` · **Role:** člen třídy · **Vlastník:** [`_Svet`](#symbol-d70570c92713268a)

Vrátí `TimezoneSyncService` z konstruktoru s callbacky okolí: detekce, zápis profilu, přihlášení a hodiny; interval kontrol při návratu je předaný `interval`, jinak 5 min.

<a id="symbol-dcc9417fce02b550"></a>
#### `main`

**ID:** `SYMBOL-dcc9417fce02b550` · **Umístění:** `73–280` · **Role:** registrační kořen

Nejprve zavolá `TestWidgetsFlutterBinding.ensureInitialized()`. Lokální `void main()` registruje 4 skupiny a definuje lokální funkci [`main.prefsPotvrzeno`](#symbol-75ec06a0c7b021cd); volajícím je testovací framework.

<a id="symbol-75ec06a0c7b021cd"></a>
#### `main.prefsPotvrzeno`

**ID:** `SYMBOL-75ec06a0c7b021cd` · **Umístění:** `76–82` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-dcc9417fce02b550)

Lokální funkce `main`: nastaví počáteční `SharedPreferences` v paměti (pro `null` prázdné, jinak zónu pod `kProfileTimezoneSyncedKey`), zavolá `SharedPreferences.resetStatic()` a vrátí novou instanci. Podle výskytu jména ve zdroji ho používá 10 z 14 případů modulu (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10).

<a id="symbol-56788bb480a748ba"></a>
#### `main.@group:1`

**ID:** `SYMBOL-56788bb480a748ba` · **Volání:** ř. 84 · **Umístění:** `84–207` · **Role:** registrační kořen

Skupina `návrat do popředí` registruje 7 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7).

<a id="symbol-b589b151522af7dc"></a>
#### `main.@group:2`

**ID:** `SYMBOL-b589b151522af7dc` · **Volání:** ř. 209 · **Umístění:** `209–239` · **Role:** registrační kořen

Skupina `start appky (chování z main.dart beze změny)` registruje 3 případy (č. 3.8, 3.9, 3.10).

<a id="symbol-c5f23d3c198460e7"></a>
#### `main.@group:3`

**ID:** `SYMBOL-c5f23d3c198460e7` · **Volání:** ř. 241 · **Umístění:** `241–251` · **Role:** registrační kořen

Skupina `detekce zóny (otisk offsetu, ⛔ bez flutter_timezone)` registruje 1 případ (č. 3.11).

<a id="symbol-daa365c72310584e"></a>
#### `main.@group:4`

**ID:** `SYMBOL-daa365c72310584e` · **Volání:** ř. 253 · **Umístění:** `253–279` · **Role:** registrační kořen

Skupina `napojení` registruje 3 případy (č. 3.12, 3.13, 3.14).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-5dcd22bf3817f61c"></a>`SYMBOL-5dcd22bf3817f61c` · 25 | `main.@setUp:1.@when:1`, výběr `when` | [registrace `main.@setUp:1`](#symbol-88f784e407d7ba2c) | Vybere volání getteru `isAuthenticated` atrapy přihlášení. |
| <a id="symbol-d54128651ac761e7"></a>`SYMBOL-d54128651ac761e7` · 25 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-88f784e407d7ba2c) | Asynchronně vrátí `false`. |
| <a id="symbol-1db5e4ad85bfcbb6"></a>`SYMBOL-1db5e4ad85bfcbb6` · 29 | `main.@setUp:1.@when:2`, výběr `when` | [registrace `main.@setUp:1`](#symbol-88f784e407d7ba2c) | Vybere volání `tryAutoLogin()` atrapy přihlášení. |
| <a id="symbol-6e8bde0c0f899e6a"></a>`SYMBOL-6e8bde0c0f899e6a` · 29 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-88f784e407d7ba2c) | Asynchronně vrátí `false`. |
| <a id="symbol-b5b08f1ca8d8d45d"></a>`SYMBOL-b5b08f1ca8d8d45d` · 32 | `main.@setUp:1.@when:3`, výběr `when` | [registrace `main.@setUp:1`](#symbol-88f784e407d7ba2c) | Vybere volání `read` atrapy úložiště s libovolným pojmenovaným `key`. |
| <a id="symbol-1dff7f6c60006c0e"></a>`SYMBOL-1dff7f6c60006c0e` · 33 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-88f784e407d7ba2c) | Asynchronně vrátí `null`. |
| <a id="symbol-7c5a0c243ff559d6"></a>`SYMBOL-7c5a0c243ff559d6` · 61 | `main.@setUp:1.@when:1`, výběr `when` | [registrace `main.@setUp:1`](#symbol-dfc8b338b5a361ce) | Vybere volání `getProfile()` atrapy profilu. |
| <a id="symbol-9b015a412099247f"></a>`SYMBOL-9b015a412099247f` · 61 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dfc8b338b5a361ce) | Asynchronně vrátí `null`. |
| <a id="symbol-b18c0bc7a211f00b"></a>`SYMBOL-b18c0bc7a211f00b` · 62 | `main.@setUp:1.@when:2`, výběr `when` | [registrace `main.@setUp:1`](#symbol-dfc8b338b5a361ce) | Vybere volání `updateProfile` atrapy profilu s libovolným argumentem. |
| <a id="symbol-3a00dd791f703be1"></a>`SYMBOL-3a00dd791f703be1` · 63 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dfc8b338b5a361ce) | Asynchronně vrátí prázdnou mapu. |
| <a id="symbol-4b3594fc8e457e59"></a>`SYMBOL-4b3594fc8e457e59` · 68 | `main.cubit.@when:1`, výběr `when` | [helper `main.cubit`](#symbol-0bc21ac350a25ec3) | Vybere volání `setLocale` atrapy nastavení aplikace s libovolným argumentem. |
| <a id="symbol-538b169631af2349"></a>`SYMBOL-538b169631af2349` · 68 | `main.cubit.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.cubit`](#symbol-0bc21ac350a25ec3) | Asynchronní odpověď bez hodnoty. |
| <a id="symbol-1c8eda53615a0b6a"></a>`SYMBOL-1c8eda53615a0b6a` · 80 | `main.@test:1.@cubit:1`, tep předaný `cubit` | [případ 2.1 `main.@test:1`](#symbol-177270b524a4c087) | Zvýší `volani`. |
| <a id="symbol-2dca34f3ee5864da"></a>`SYMBOL-2dca34f3ee5864da` · 92–95 | `main.@test:2.@cubit:1`, tep předaný `cubit` | [případ 2.2 `main.@test:2`](#symbol-09d5f2148c972c6b) | Načte `SharedPreferences` a uloží hodnotu `PrefKeys.notifLowEnabled`. |
| <a id="symbol-3250c752de16246c"></a>`SYMBOL-3250c752de16246c` · 112–115 | `main.@test:3.@cubit:1`, tep předaný `cubit` | [případ 2.3 `main.@test:3`](#symbol-af0a74351a3ab80a) | Zvýší `volani` a vrátí `nikdy.future`, který se do konce případu nedokončí. |
| <a id="symbol-8697afe55c756af5"></a>`SYMBOL-8697afe55c756af5` · 121 | `main.@test:3.@verify:1`, výběr `verify` | [případ 2.3 `main.@test:3`](#symbol-af0a74351a3ab80a) | Vybere volání `setWizardCompleted(true)` atrapy nastavení. |
| <a id="symbol-6b03614ab04cce38"></a>`SYMBOL-6b03614ab04cce38` · 128 | `main.@test:4.@cubit:1`, tep předaný `cubit` | [případ 2.4 `main.@test:4`](#symbol-5037bcafb145f6ee) | Zvýší `volani`. |
| <a id="symbol-fc7f2f6e64591ca7"></a>`SYMBOL-fc7f2f6e64591ca7` · 55–58 | `_Svet.sluzba.@detect:1`, callback `detect` | [helper `_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) | Zvýší `detekci` a vrátí `zona`. |
| <a id="symbol-7cbc1d0d808b4273"></a>`SYMBOL-7cbc1d0d808b4273` · 59–66 | `_Svet.sluzba.@updateProfile:1`, callback `updateProfile` | [helper `_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) | Při `sitPada` vyhodí `SocketException`; jinak přidá kopii odeslané mapy do `odeslano` a vrátí mapu s `timezone`: výsledek `odpovedServeru` pro odeslanou zónu, nebo není-li funkce nastavena, odeslanou zónu. |
| <a id="symbol-018c6370bc510978"></a>`SYMBOL-018c6370bc510978` · 67 | `_Svet.sluzba.@isAuthenticated:1`, callback `isAuthenticated` | [helper `_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) | Asynchronně vrátí `prihlasen`. |
| <a id="symbol-beef1ab73b7ecf82"></a>`SYMBOL-beef1ab73b7ecf82` · 68 | `_Svet.sluzba.@now:1`, hodiny `now` | [helper `_Svet.sluzba`](#symbol-d19b9f9cd9cfeba1) | Vrátí `ted`. |
| <a id="symbol-5dea5a7df69f760a"></a>`SYMBOL-5dea5a7df69f760a` · 198 | `main.@group:1.@test:7.@callback:1`, funkce přiřazená do `odpovedServeru` | [případ 3.7 `main.@group:1.@test:7`](#symbol-01eca8ba9e502927) | Pro libovolnou zónu vrátí `null`. |
| <a id="symbol-2411f3dc32da51c1"></a>`SYMBOL-2411f3dc32da51c1` · 232 | `main.@group:2.@test:3.@callback:1`, funkce přiřazená do `odpovedServeru` | [případ 3.10 `main.@group:2.@test:3`](#symbol-41d669ebb87e3415) | Pro libovolnou zónu vrátí `Europe/Berlin`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „ani“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Případy 3.12–3.14 ověřují zdroj hlavního rámce, `main.dart` a `pubspec.yaml` jen textovou přítomností řetězců, ne během. Hlavičky o backlogu, rozhodnutí majitele, mutacích a stavu před opravou („do 21. 9.“, „běžel JEN při startu“) jsou historické poznámky, ne výsledek této reference. Rozpor komentáře nebo názvu s kódem, který by zakládal nález, jsem v těchto modulech nenašel; užší formulace jsou uvedeny v mezích.

Rozsahy řádků jsou čerstvé z revize `55b361347` a shodují se se zmrazeným inventářem; obsah všech modulů je shodný se zmrazeným pinem. Přiřazení všech 60 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť ani server. Helper `test/helpers/mock_user_settings_service.dart` se nečetl. Ze souborů, které případy 3.12–3.14 čtou za běhu (`lib/presentation/widgets/main_scaffold.dart`, `lib/main.dart`, `pubspec.yaml`), jsem jen vyhledal citované řetězce; výsledek těchto kontrol stránka neuvádí. Kvůli vazbám na výpočetní karty jsem přečetl části produkčních souborů `timezone_sync_service.dart` (`syncAtStartup`, `syncOnResume`, `_sync`, `_obnovNativni`), `wizard_cubit.dart` (`completeWizard`, `_saveDefaultNotifThresholds`, `v1SkipWizard`), `wizard_state.dart` (výchozí jednotka), `pref_keys.dart` a `app.dart`; jejich chování popisují přijaté reference, na které stránka odkazuje. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
