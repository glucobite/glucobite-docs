# Testy mobilu: zbytky V5-Z1, hláška o záloze CGM, akcent a kontrast, souběh testů přehledu, fotky katalogu, metriky Garmin a mock synchronizace

**Vlastník oblasti:** vývoj / mobilní testy drobných oprav V5-Z1 (polling LLU, opakované přihlášení, slot klíče DB, úklid při přepnutí účtu, katalog léčby hypa, exporty, prázdné dny Health Connect, fronta synchronizace), čerstvosti zálohy CGM v informativní hlášce, akcentní barvy a kontrastu, souběhu testů přehledu, synchronizace fotek katalogu, stáří metrik Garmin a sdíleného mocku synchronizace.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/services/v5_z1_zbytky_2026_09_26_test.dart` | `7c6eddbc0c6f5eda93cb011b8f6e75a32cc288ad006542ca4ed5e9e5943186a5` | 577 |
| `mobile/test/core/services/zaloha_hlaska_cerstvost_2026_09_28_test.dart` | `511313f2a0c507119fb1b75f664965695ae0ecf83ec5a4af44be2b2ae06447e6` | 125 |
| `mobile/test/core/theme/akcent_2026_09_30_test.dart` | `2cb5c08d3058509d8c1e35677747611ada35a661b570613bee7d1aa5c11ced16` | 378 |
| `mobile/test/core/theme/kontrast_2026_09_2x_test.dart` | `b7fdcd2db4168a1b6c809fb608276dd20fcb0e909e00a96a2834fcd103b01cc2` | 168 |
| `mobile/test/core/theme/u14_e7_kontrast_2026_10_18_test.dart` | `837a9359d1dc180cbf76b6375e5470ff997708e96cbc0cab1c89bf196c3e462a` | 128 |
| `mobile/test/dashboard_bloc_soubeh_2026_09_21c_test.dart` | `67aa305a21b0361ec94150c4b6f67011328d771efb5effba4b6c08e21c74b9f8` | 272 |
| `mobile/test/dashboard_bloc_soubeh_oprava_2026_09_21c_test.dart` | `c1f6d188762b2a2955458110b1de6e2e4fc151be39217a803811326b4a5abf1c` | 182 |
| `mobile/test/fotka_katalogu_sync_2026_09_23_test.dart` | `88ad7035b1ed4354ba36acad8e53af26927a097cd189b4fccdf13fbcf6557d7f` | 606 |
| `mobile/test/garmin_latest_metrics_2026_09_21_test.dart` | `6b4bbd690ccd7833fcedf5ce962f5fd5b231b6166b965380315867eb88c844c9` | 190 |
| `mobile/test/helpers/mock_sync_service.dart` | `67b80f8c814748f78b0563911d05faa4e0061a059a2dea193c47d4b37aac1f8b` | 40 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Úklid účtu](../mobile/uklid-uctu.md) · [Databázový klíč](../mobile/databazovy-klic.md) · [Health Connect v popředí](../mobile/health-connect-popredi.md) · [Fronta synchronizace](../mobile/fronta-synchronizace.md) · [Adaptéry alarmu CGM](../mobile/cgm-alarm-adaptery.md) · [Vzhled a notifier](../mobile/vzhled-a-notifier.md) · [Téma a design tokeny](../mobile/tema-a-design-tokeny.md) · [Dashboard bloc](../mobile/dashboard-bloc.md) · [Fotografie](../mobile/fotografie.md) · [Modely Garmin a HC](../mobile/garmin-hc-modely.md) · [Synchronizační služba](../mobile/synchronizacni-sluzba.md)

Deset mobilních modulů: devět testových souborů a sdílený mock synchronizace. Testy hlídají drobné opravy V5-Z1 (polling LLU po startu, nabídku „Zkusit znovu“, nový slot klíče DB, zrušení připomínek a katalogu hypa při přepnutí účtu, úklid exportů, prázdné dny Health Connect a frontu, která vyžaduje pozornost), informativní hlášku o náhradním zdroji CGM jen při čerstvé záloze, akcentní barvu bez vlivu na barvy glykémie a kontrast barev podle WCAG, deterministickou reprodukci a opravu souběhu testů přehledu, synchronizaci fotek položek katalogu a poctivé stáří metrik Garmin. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 298 evidovaných identit: 87 terminálních test cases, 59 vlastních pomocných definic (atrapy a brána na oko s členy, helpery a lokální funkce registrací), 44 registračních kořenů (devět mobilních `main`, jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 108 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (body CGM v modulu 2, barvy zón a hodnoty `BigGlucoseReadout` v modulech 3 a 5). Dávky inzulinu (U), IOB ani korekce se v této dávce nepočítají; modul 5 jen čte text produkčního bloku barvy IOB. Kontrastní poměry jsou bezrozměrné (WCAG 2.x), rozměry v logických pixelech (dp). Čas je v milisekundách, sekundách, minutách, hodinách nebo dnech podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-LOCALDB-KEY-SLOT-SELECTION](../../technika/mistni-db-klic-a-obnova.md#calc-localdb-key-slot-selection) — volba slotu klíče místní databáze (modul 1, případ 5).
- [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state) — stav katalogu léčby hypa a vlastník (modul 1, případy 8–9).
- [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress) — postup markeru doplňování Health Connect (modul 1, případy 12–13).
- [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha) — informativní hláška o náhradním zdroji CGM (modul 2, případy 1–7).
- [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation) — barva zón glykémie, přepsaná barva a symbol nad cílem (modul 3, případy 10–14; modul 5, případy 5 a 7).
- [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md) — text stáří zpožděné metriky Garmin (modul 9, případy 5–9).

Ostatní případy (rozhodnutí o pollingu a přihlášení, textové kontroly produkčních souborů, úklid připomínek, fronta synchronizace, volba akcentu, kontrast, cíl klepnutí, souběh testů přehledu, fotky katalogu a čtení bloku `metrics`) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `v5_z1_zbytky_2026_09_26_test.dart`

**Zdroj:** `mobile/test/core/services/v5_z1_zbytky_2026_09_26_test.dart`

Modul sdružuje drobné opravy V5-Z1 z 26. 9. 2026. Hlavička souboru (ř. 1–24, `///` před `library`) vyjmenovává skupiny P2, P14, P16, V4O-1, V4O-2, V5-E, O-V4O-1 a O-V4O-2 s V2b-8; věty ř. 15–21 („dnes neexistuje, nezkompiluje se“) popisují stav před opravou a jsou historické. Případy volají produkční [`lluSpustitPollerPoStartu`](../mobile/librelinkup-sluzba.md#symbol-1ad5f560e0f545f3), [`loginNabidnoutZkusitZnovu`](../mobile/prihlaseni-obrazovka.md#symbol-61b16ac23f031859), [`DbEncryptionService`](../mobile/databazovy-klic.md#symbol-55ad321b50855e99), [`AccountSwitchCleanup.idPripominekPer`](../mobile/uklid-uctu.md#symbol-a69ece0ad381703b), [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e), [`RescueCatalogService`](../mobile/katalog-lecby-hypo.md#symbol-4c6d240a61d55680), [`HealthConnectForegroundSync`](../mobile/health-connect-popredi.md#symbol-a22421fce8337651), [`SyncQueueDao.watchVyzadujePozornost`](../mobile/fronta-synchronizace.md#symbol-42e262a711cd5c94) a [`SyncPozornost`](../mobile/sync-pozornost.md#symbol-53abb9c7dbe801d5); několik případů jen hledá zápis v textu produkčních souborů. Atrapy jsou trezor v paměti [`_Trezor`](#symbol-7b8410c0d413cf21), notifikační brána [`_Brana`](#symbol-baf14b979278f51e) a serverový katalog léčby hypa [`_RescueApi`](#symbol-a93edae247848e1a); konstanta `_tableta` (ř. 162–167, glukózová tableta po 5 g) je položka katalogu a vlastní identitu nemá. Syntetická hodnota uloženého klíče DB je literál testu a neopisuje se.

### Dohledatelné test cases

<a id="symbol-e1d40fdda7552662"></a>
#### 1.1 Polling LLU po startu běží se spojením nebo u zmizelého člověka, při výběru ani bez spojení ne

**ID:** `SYMBOL-e1d40fdda7552662` · **Volání `test`:** ř. 183 · **Callback:** `183–212` · **Skupina:** [`main.@group:1`](#symbol-f218232fe8a0e035) · **Původní název:** `missing ⇒ poller běží (5min kontrola), výběr/nic ⇒ ne`

**Příprava:** Volání [`lluSpustitPollerPoStartu`](../mobile/librelinkup-sluzba.md#symbol-1ad5f560e0f545f3) s parametry `maSpojeni` a `stav` (výčet `LluPatientStatus`).

**Požadovaný assert contract:** Výsledek je `true` pro `maSpojeni: true` se stavem `ok` a pro `maSpojeni: false` se stavem `missing`; pro `maSpojeni: false` se stavy `selectionRequired`, `noConnections`, `notFound` a `unknown` je `false`.

**Meze:** Kombinace `maSpojeni: true` s jinými stavy než `ok` se nezkouší. Komentář ř. 191–192 popisuje stav před opravou. Pětiminutovou kontrolu z názvu test neověřuje. Vazba: rozhodnutí o spuštění pollingu LLU po startu nemá vlastní CALC kartu; případ ověřuje návratovou hodnotu pro stavy výběru člověka.

<a id="symbol-bd15e116c341844d"></a>
#### 1.2 Start aplikace rozhoduje o pollingu přes `lluSpustitPollerPoStartu`

**ID:** `SYMBOL-bd15e116c341844d` · **Volání `test`:** ř. 214 · **Callback:** `214–218` · **Skupina:** [`main.@group:1`](#symbol-f218232fe8a0e035) · **Původní název:** `injection.dart rozhoduje přes lluSpustitPollerPoStartu`

**Příprava:** Přečte text souboru `lib/injection.dart`.

**Požadovaný assert contract:** Text obsahuje `lluSpustitPollerPoStartu(` a `stav: lluService.patientStatus`.

**Meze:** Jen textová přítomnost zápisu; běh startu se nezkouší. Vazba: případ čte zdrojový text produkčního souboru, nic nepočítá.

<a id="symbol-6526d7fb546dc308"></a>
#### 1.3 Nabídka „Zkusit znovu“ jen při ponechaném přihlášení bez vynuceného odhlášení

**ID:** `SYMBOL-6526d7fb546dc308` · **Volání `test`:** ř. 223 · **Callback:** `223–258` · **Skupina:** [`main.@group:2`](#symbol-e7b63bad20dd0caf) · **Původní název:** `rozhodnutí: jen když přihlášení zůstalo a neodhlásil server`

**Příprava:** Volání [`loginNabidnoutZkusitZnovu`](../mobile/prihlaseni-obrazovka.md#symbol-61b16ac23f031859) s kombinacemi `autoLoginOk`, `prihlaseniZustalo` a `vynuceneOdhlaseni`.

**Požadovaný assert contract:** Výsledek je `true` jen pro `autoLoginOk: false`, `prihlaseniZustalo: true`, `vynuceneOdhlaseni: false`. Při vynuceném odhlášení, při uklizeném přihlášení a při úspěšném automatickém přihlášení je `false`.

**Meze:** Zkouší se jen uvedené kombinace, ne všechny možné. Komentáře ř. 232 a ř. 241 jmenují důvody (AUD-03, 401/403); kódy HTTP se tu nevolají. Vazba: nabídka opakovaného přihlášení je stav obrazovky, ne výpočet; CALC karta pro ni není.

<a id="symbol-a00793c948eb74e4"></a>
#### 1.4 Přihlašovací obrazovka má tlačítko „Zkusit znovu“, které znovu spustí automatické přihlášení

**ID:** `SYMBOL-a00793c948eb74e4` · **Volání `test`:** ř. 260 · **Callback:** `260–272` · **Skupina:** [`main.@group:2`](#symbol-e7b63bad20dd0caf) · **Původní název:** `obrazovka má tlačítko, které znovu zkusí automatické přihlášení`

**Příprava:** Přečte text `lib/presentation/pages/auth/login_page.dart` a české texty `lib/l10n/app_cs.arb`.

**Požadovaný assert contract:** Stránka obsahuje `label: Text(l10n.loginRetry)` a `onPressed: _zkousimZnovu ? null : _zkusitZnovu`; v ARB je `loginRetry` = `Zkusit znovu`; deklarace `Future<void> _zkusitZnovu()` leží za začátkem souboru (index větší než 0) a v následujících 900 znacích je `_autoLoginSLimitem(authRepo)`.

**Meze:** Jen textová přítomnost zápisu; tlačítko se nevykresluje a nemačká. Vazba: případ čte zdrojový text produkčního souboru, nic nepočítá.

<a id="symbol-afbd01bf5fdba3a1"></a>
#### 1.5 Nečitelný formát klíče ve slotu 1 vede ke klíči ve slotu 2, slot 1 zůstane beze změny

**ID:** `SYMBOL-afbd01bf5fdba3a1` · **Volání `test`:** ř. 277 · **Callback:** `278–308` · **Skupina:** [`main.@group:3`](#symbol-31cbf8cea4f164c2) · **Původní název:** `slot 1 nečitelný formát ⇒ klíč do slotu 2, slot 1 BEZE ZMĚNY`

**Příprava:** Předvolba `PrefKeys.dbKeyCreatedAt` = 1750000000000; trezor [`_Trezor`](#symbol-7b8410c0d413cf21) má pod `db_sqlcipher_key` syntetickou nečitelnou hodnotu (neopisuje se). [`DbEncryptionService`](../mobile/databazovy-klic.md#symbol-55ad321b50855e99) s tímto trezorem a `pauzaMeziPokusy: Duration.zero`.

**Požadovaný assert contract:** [`DbEncryptionService.getOrCreateKeyHex`](../mobile/databazovy-klic.md#symbol-4dc474d166523fbb) vrátí 64 malých hexadecimálních znaků; hodnota pod `db_sqlcipher_key` se nezmění a klíč `db_sqlcipher_key` není mezi zapsanými; pod `db_sqlcipher_key_v2` je vrácený klíč a `klicBylZtracen` je `true`. Nová instance služby nad týmž trezorem vrátí stejný klíč, počet zápisů do trezoru se nezmění a `klicBylZtracen` je `false`.

**Meze:** Karanténa staré databáze z textu důvodu se tu nezkouší, jen příznak. Komentář ř. 279 popisuje stav před opravou. Vazba: [CALC-LOCALDB-KEY-SLOT-SELECTION](../../technika/mistni-db-klic-a-obnova.md#calc-localdb-key-slot-selection).

<a id="symbol-5ef8478a899f6a85"></a>
#### 1.6 Čísla připomínek náplně a jehly se počítají stejně jako ve službě připomínek kazety

**ID:** `SYMBOL-5ef8478a899f6a85` · **Volání `test`:** ř. 318 · **Callback:** `318–333` · **Skupina:** [`main.@group:4`](#symbol-1ae481a4b6b74b94) · **Původní název:** `ID se počítají stejně jako v InsulinCartridgeReminderService`

**Příprava:** JSON `pera` ze skupiny (ř. 313–316) se pery `pero-rapid` a `pero-basal`.

**Požadovaný assert contract:** [`AccountSwitchCleanup.idPripominekPer`](../mobile/uklid-uctu.md#symbol-a69ece0ad381703b) vrátí seznam obsahující `notifIdFor` a `notifIdForNeedle` per `pero-rapid` i `pero-basal` ze služby `InsulinCartridgeReminderService`; pro `null`, prázdný řetězec a nečitelný JSON vrátí prázdný seznam.

**Meze:** Že se nevyhodí výjimka, plyne jen z doběhnutí volání. Ověřuje se `containsAll`, ne přesný počet čísel. Vazba: čísla oznámení náplně a jehly a úklid trezoru nejsou výpočet s CALC kartou; případ ověřuje rušená čísla.

<a id="symbol-78b6cf03016c366c"></a>
#### 1.7 Smazání osobního nastavení zruší připomínky per účtu A

**ID:** `SYMBOL-78b6cf03016c366c` · **Volání `test`:** ř. 335 · **Callback:** `336–358` · **Skupina:** [`main.@group:4`](#symbol-1ae481a4b6b74b94) · **Původní název:** `smazOsobniNastaveni zruší připomínky per účtu A (před smazáním trezoru)`

**Příprava:** Trezor [`_Trezor`](#symbol-7b8410c0d413cf21) s `pen_configs` = JSON `pera`, brána [`_Brana`](#symbol-baf14b979278f51e); `PizzaEffectReminderService.gatewayOverride` nastaví na bránu a v `addTearDown` vrátí na `null`.

**Požadovaný assert contract:** Po [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) obsahuje seznam zrušených čísel brány `notifIdFor('pero-rapid')` a `notifIdForNeedle('pero-basal')` a trezor už nemá klíč `pen_configs`.

**Meze:** Pořadí „před smazáním trezoru“ z názvu se neověřuje; kontroluje se jen výsledný stav. Komentář ř. 337–338 popisuje stav před opravou. Vazba: čísla oznámení náplně a jehly a úklid trezoru nejsou výpočet s CALC kartou; případ ověřuje rušená čísla.

<a id="symbol-3abb0bce7a5d5e51"></a>
#### 1.8 Přepnutí účtu mezi zápisem katalogu a označením vlastníka zápis zahodí

**ID:** `SYMBOL-3abb0bce7a5d5e51` · **Volání `test`:** ř. 365 · **Callback:** `366–384` · **Skupina:** [`main.@group:5`](#symbol-63b5581158456755) · **Původní název:** `⭐ účet se přepne mezi zápisem a _setOwner ⇒ zápis A zahozen, vlastník ⛔ není B`

**Příprava:** `AccountScope` s účtem 1; [`_RescueApi`](#symbol-a93edae247848e1a) vrací položku `_tableta`; [`RescueCatalogService`](../mobile/katalog-lecby-hypo.md#symbol-4c6d240a61d55680) s touto atrapou. Ladicí háček `RescueCatalogService.debugPoZapisuPolozek` přepne účet na 2.

**Požadovaný assert contract:** [`RescueCatalogService.refresh`](../mobile/katalog-lecby-hypo.md#symbol-55fdda6ceb5028be) s `force: true` vrátí `false`; předvolba `rescue_catalog_owner_user_id` není 2, `rescue_catalog_items` je `null` a `items()` je prázdný.

**Meze:** Že vlastník zůstal 1, se nekontroluje, jen že není 2. Háček nuluje `tearDown` skupiny. Vazba: [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-a3d37d0f296a1fa9"></a>
#### 1.9 Bez přepnutí účtu se katalog uloží a označí vlastníkem

**ID:** `SYMBOL-a3d37d0f296a1fa9` · **Volání `test`:** ř. 386 · **Callback:** `387–398` · **Skupina:** [`main.@group:5`](#symbol-63b5581158456755) · **Původní název:** `bez přepnutí se katalog uloží a označí vlastníkem (pojistka)`

**Příprava:** `AccountScope` s účtem 1; [`_RescueApi`](#symbol-a93edae247848e1a) vrací položku `_tableta`; [`RescueCatalogService`](../mobile/katalog-lecby-hypo.md#symbol-4c6d240a61d55680) bez háčku.

**Požadovaný assert contract:** [`RescueCatalogService.refresh`](../mobile/katalog-lecby-hypo.md#symbol-55fdda6ceb5028be) s `force: true` vrátí `true`, vlastník v předvolbách je 1 a `items()` má 1 položku.

**Meze:** Obsah položky se nekontroluje, jen počet. Vazba: [CALC-RESCUE-CATALOG-STATE](../../technika/katalog-lecby-hypo.md#calc-rescue-catalog-state).

<a id="symbol-663cddee0dd95059"></a>
#### 1.10 Smazání účtu (`purgeLocalAccountData`) maže exporty

**ID:** `SYMBOL-663cddee0dd95059` · **Volání `test`:** ř. 403 · **Callback:** `403–414` · **Skupina:** [`main.@group:6`](#symbol-041eafa54dae1a8d) · **Původní název:** `smazání účtu (purgeLocalAccountData) maže všechny exporty`

**Příprava:** Přečte text `lib/data/repositories/auth_repository_impl.dart`.

**Požadovaný assert contract:** Za deklarací `Future<void> purgeLocalAccountData()` (index větší než 0) a před následujícím `await _forceCleanup();` je zápis `await AccountSwitchCleanup.smazExporty();`.

**Meze:** Jen textová přítomnost zápisu; mazání souborů se nezkouší. Odkaz na produkční [`AccountSwitchCleanup.smazExporty`](../mobile/uklid-uctu.md#symbol-5a5f1345a2947495). Vazba: případ čte zdrojový text produkčního souboru, nic nepočítá.

<a id="symbol-4526cb996505db9b"></a>
#### 1.11 Start aplikace uklidí exporty starší než lhůta

**ID:** `SYMBOL-4526cb996505db9b` · **Volání `test`:** ř. 416 · **Callback:** `416–420` · **Skupina:** [`main.@group:6`](#symbol-041eafa54dae1a8d) · **Původní název:** `start appky uklidí exporty starší než lhůta`

**Příprava:** Přečte text `lib/main.dart`.

**Požadovaný assert contract:** Text obsahuje `AccountSwitchCleanup.smazExporty(` a `starsiNez: AccountSwitchCleanup.exportyLhuta`.

**Meze:** Jen textová přítomnost zápisu; délka lhůty se nečte. Vazba: případ čte zdrojový text produkčního souboru, nic nepočítá.

<a id="symbol-0102a1a16e6dffcd"></a>
#### 1.12 Den bez dat Health Connect drží marker 2 pokusy, při 3. ho pustí dál

**ID:** `SYMBOL-0102a1a16e6dffcd` · **Volání `test`:** ř. 425 · **Callback:** `426–461` · **Skupina:** [`main.@group:7`](#symbol-efcf7ff295bbde7c) · **Původní název:** `⭐ D-3 prázdný: 1.–2. doplnění marker drží, 3. ho pustí dál`

**Příprava:** Hodiny `now` = 7. 9. 2026 10:00; marker `PrefKeys.hcBackfilledThroughDay` = `2026-09-03`. [`HealthConnectForegroundSync`](../mobile/health-connect-popredi.md#symbol-a22421fce8337651) se zástupci: `fetchDay` vrací pro `2026-09-04` den bez metrik, jinak 1000 kroků; nahrání denních dat i tepu vrací `true`.

**Požadovaný assert contract:** Po 1. a 2. [`HealthConnectForegroundSync.maybeSync`](../mobile/health-connect-popredi.md#symbol-7297624603d524f6) (mezi nimi posun o 6 h 1 min) zůstává marker `2026-09-03`. Po 3. volání (další posun o 6 h 1 min) je `HealthConnectForegroundSync.prazdnyDenPokusu` = 3 a marker je `2026-09-06`.

**Meze:** Komentář ř. 427–428 popisuje stav před opravou. Počet čtení dnů se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-462f310e461f1873"></a>
#### 1.13 Den, který mezitím data dostal, se zbaví počítadla prázdných pokusů

**ID:** `SYMBOL-462f310e461f1873` · **Volání `test`:** ř. 463 · **Callback:** `463–498` · **Skupina:** [`main.@group:7`](#symbol-efcf7ff295bbde7c) · **Původní název:** `den, který mezitím data dostal, se počítadla zbaví`

**Příprava:** Hodiny `now` = 7. 9. 2026 10:00; marker `2026-09-03`; přepínač `prazdny` = `true`. `fetchDay` vrací pro `2026-09-04` den bez metrik, dokud platí `prazdny`, jinak 500 kroků; `uploadDaily` přidá datum do seznamu `nahrano` (přes [`_iso`](#symbol-c39cf2027f7c9c5c)).

**Požadovaný assert contract:** Po 1. [`HealthConnectForegroundSync.maybeSync`](../mobile/health-connect-popredi.md#symbol-7297624603d524f6) obsahuje předvolba `PrefKeys.hcEmptyDayAttempts` text `"2026-09-04"`. Po přepnutí `prazdny` na `false` a posunu o 6 h 1 min je `2026-09-04` v `nahrano` a předvolba počítadla je `null`.

**Meze:** Marker se v tomto případě nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-2a5e1ea5de4c4651"></a>
#### 1.14 Položka odmítaná déle než 7 dní se hlásí jako „nejde odeslat“ a nesmaže se

**ID:** `SYMBOL-2a5e1ea5de4c4651` · **Volání `test`:** ř. 518 · **Callback:** `519–565` · **Skupina:** [`main.@group:8`](#symbol-065b94b3a0093d5e) · **Původní název:** `⭐ položka odmítaná > 7 dní ⇒ „nejde odeslat" (⛔ nesmazaná)`

**Příprava:** Databáze v paměti ze `setUp` skupiny. Do fronty jdou jídlo `jidlo-500` s neúspěšným pokusem `HTTP 500`, rozdíl katalogu (`SyncService.frontaRozdilKatalogu`) přesunutý do dead-letter a čerstvé jídlo `nova`.

**Požadovaný assert contract:** Pro čas za 8 dní [`SyncQueueDao.watchVyzadujePozornost`](../mobile/fronta-synchronizace.md#symbol-42e262a711cd5c94) a [`SyncPozornost.z`](../mobile/sync-pozornost.md#symbol-565fdbbe5e80e931) dají `nejdeOdeslat` 1, `katalog` 1 a `historie` 0; český popis obsahuje `Nejde odeslat` a `Nic se nemaže`. Pro čas za 1 den je `nejdeOdeslat` 0 a `katalog` 1. `getAllQueued` dál obsahuje `jidlo-500` i `nova` a `SyncQueueDao.nejdeOdeslatPo` je 7 dní.

**Meze:** Čas se bere z `DateTime.now()` testu. Komentář ř. 520 popisuje stav před opravou. Vazba: stav fronty synchronizace a souhrn „vyžaduje pozornost“ nemají vlastní CALC kartu; případ ověřuje počty souhrnu nad testovací databází.

<a id="symbol-9d0714672722b56e"></a>
#### 1.15 Panel pozornosti odkazuje do katalogu i historie

**ID:** `SYMBOL-9d0714672722b56e` · **Volání `test`:** ř. 567 · **Callback:** `567–575` · **Skupina:** [`main.@group:8`](#symbol-065b94b3a0093d5e) · **Původní název:** `V2b-8: panel odkazuje do katalogu i historie (ne jen sync)`

**Příprava:** Přečte texty `lib/presentation/widgets/pending_sync_indicator.dart` a `lib/presentation/pages/dashboard/dashboard_page.dart`.

**Požadovaný assert contract:** Indikátor obsahuje `jdi('meals-catalog')` a `jdi('record-history')`; přehled obsahuje `const SyncPozornostIkona()`.

**Meze:** Jen textová přítomnost zápisu; panel se nevykresluje. Vazba: případ čte zdrojový text produkčního souboru, nic nepočítá.

### Vlastní pomocné definice a registrace

<a id="symbol-7b8410c0d413cf21"></a>
#### `_Trezor`

**ID:** `SYMBOL-7b8410c0d413cf21` · **Umístění:** `57–108` · **Role:** atrapa nebo třída na oko

Doc komentář ř. 57, deklarace na ř. 58: trezor v paměti implementující `FlutterSecureStorage` s mapou `data` a seznamem zapsaných klíčů `zapsaneKlice`. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 1.5, 1.7).

<a id="symbol-37605b5da1b1a230"></a>
#### `_Trezor.read`

**ID:** `SYMBOL-37605b5da1b1a230` · **Umístění:** `62–72` · **Role:** člen třídy · **Vlastník:** [`_Trezor`](#symbol-7b8410c0d413cf21)

Anotace `@override` ř. 62, deklarace ř. 63: vrátí hodnotu z `data` pod klíčem.

<a id="symbol-ae3622deac2a894d"></a>
#### `_Trezor.write`

**ID:** `SYMBOL-ae3622deac2a894d` · **Umístění:** `74–91` · **Role:** člen třídy · **Vlastník:** [`_Trezor`](#symbol-7b8410c0d413cf21)

Anotace `@override` ř. 74, deklarace ř. 75: přidá klíč do `zapsaneKlice`; hodnotu `null` z `data` odebere, jinak ji uloží.

<a id="symbol-46281b3c0601dc84"></a>
#### `_Trezor.delete`

**ID:** `SYMBOL-46281b3c0601dc84` · **Umístění:** `93–104` · **Role:** člen třídy · **Vlastník:** [`_Trezor`](#symbol-7b8410c0d413cf21)

Anotace `@override` ř. 93, deklarace ř. 94: odebere klíč z `data` (do `zapsaneKlice` nepřidá).

<a id="symbol-31b96210cfada737"></a>
#### `_Trezor.noSuchMethod`

**ID:** `SYMBOL-31b96210cfada737` · **Umístění:** `106–107` · **Role:** člen třídy · **Vlastník:** [`_Trezor`](#symbol-7b8410c0d413cf21)

Anotace `@override` ř. 106, deklarace ř. 107: ostatní členy rozhraní předá výchozímu `noSuchMethod`.

<a id="symbol-baf14b979278f51e"></a>
#### `_Brana`

**ID:** `SYMBOL-baf14b979278f51e` · **Umístění:** `110–135` · **Role:** atrapa nebo třída na oko

Doc komentář ř. 110, deklarace na ř. 111: notifikační brána implementující `NotificationGateway`, která jen zapisuje rušená čísla do `zruseno`. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 1.7).

<a id="symbol-ffd84561f76708e8"></a>
#### `_Brana.cancel`

**ID:** `SYMBOL-ffd84561f76708e8` · **Umístění:** `114–117` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-baf14b979278f51e)

Anotace `@override` ř. 114, deklarace ř. 115: přidá číslo oznámení do `zruseno`.

<a id="symbol-fc381dff63cf38c4"></a>
#### `_Brana.show`

**ID:** `SYMBOL-fc381dff63cf38c4` · **Umístění:** `119–120` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-baf14b979278f51e)

Anotace `@override` ř. 119, deklarace ř. 120: nic nedělá.

<a id="symbol-a63b4564b5e3fce1"></a>
#### `_Brana.scheduleExact`

**ID:** `SYMBOL-a63b4564b5e3fce1` · **Umístění:** `122–128` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-baf14b979278f51e)

Anotace `@override` ř. 122, deklarace ř. 123: vrátí `false`.

<a id="symbol-c4e35199e958fa98"></a>
#### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-c4e35199e958fa98` · **Umístění:** `130–131` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-baf14b979278f51e)

Anotace `@override` ř. 130, deklarace ř. 131: vrátí prázdnou množinu.

<a id="symbol-dcf4ee14eaae944d"></a>
#### `_Brana.noSuchMethod`

**ID:** `SYMBOL-dcf4ee14eaae944d` · **Umístění:** `133–134` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-baf14b979278f51e)

Anotace `@override` ř. 133, deklarace ř. 134: ostatní členy předá výchozímu `noSuchMethod`.

<a id="symbol-a93edae247848e1a"></a>
#### `_RescueApi`

**ID:** `SYMBOL-a93edae247848e1a` · **Umístění:** `137–160` · **Role:** atrapa nebo třída na oko

Doc komentář ř. 137, deklarace na ř. 138: serverový katalog léčby hypa na oko implementující `RescueItemsApiClient`, se seznamem `serverItems`. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 1.8, 1.9).

<a id="symbol-dc0fa3f993841601"></a>
#### `_RescueApi.list`

**ID:** `SYMBOL-dc0fa3f993841601` · **Umístění:** `141–150` · **Role:** člen třídy · **Vlastník:** [`_RescueApi`](#symbol-a93edae247848e1a)

Anotace `@override` ř. 141, deklarace ř. 142: vrátí záznam s `items` = `serverItems` a prázdnými `suggestions`.

<a id="symbol-43a396c6c1ecd383"></a>
#### `_RescueApi.putAll`

**ID:** `SYMBOL-43a396c6c1ecd383` · **Umístění:** `152–156` · **Role:** člen třídy · **Vlastník:** [`_RescueApi`](#symbol-a93edae247848e1a)

Anotace `@override` ř. 152, deklarace ř. 153: vrátí prázdný seznam.

<a id="symbol-3aa95e83c18aaa88"></a>
#### `_RescueApi.noSuchMethod`

**ID:** `SYMBOL-3aa95e83c18aaa88` · **Umístění:** `158–159` · **Role:** člen třídy · **Vlastník:** [`_RescueApi`](#symbol-a93edae247848e1a)

Anotace `@override` ř. 158, deklarace ř. 159: ostatní členy předá výchozímu `noSuchMethod`.

<a id="symbol-c39cf2027f7c9c5c"></a>
#### `_iso`

**ID:** `SYMBOL-c39cf2027f7c9c5c` · **Umístění:** `169–171` · **Role:** pomocná definice

Převede datum na text `RRRR-MM-DD` s doplněním nul. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 1.12, 1.13).

<a id="symbol-55bfda6e582176a9"></a>
#### `main`

**ID:** `SYMBOL-55bfda6e582176a9` · **Umístění:** `173–577` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje `setUp` a 8 skupin; volajícím je testovací framework.

<a id="symbol-0264af87becac907"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-0264af87becac907` · **Volání:** ř. 176 · **Umístění:** `176–179` · **Role:** registrační kořen

Před každým případem vynuluje statický stav `SharedPreferences` a nastaví prázdné mockované předvolby.

<a id="symbol-f218232fe8a0e035"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f218232fe8a0e035` · **Volání:** ř. 182 · **Umístění:** `182–219` · **Role:** registrační kořen

Skupina `P2 — LLU poller po startu i při zmizelém člověku` registruje 2 případy (č. 1.1, 1.2).

<a id="symbol-e7b63bad20dd0caf"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e7b63bad20dd0caf` · **Volání:** ř. 222 · **Umístění:** `222–273` · **Role:** registrační kořen

Skupina `P14 — „Zkusit znovu" po dočasné chybě přihlášení` registruje 2 případy (č. 1.3, 1.4).

<a id="symbol-31cbf8cea4f164c2"></a>
#### `main.@group:3`

**ID:** `SYMBOL-31cbf8cea4f164c2` · **Volání:** ř. 276 · **Umístění:** `276–309` · **Role:** registrační kořen

Skupina `P16 — neplatný formát klíče DB ⇒ nový slot, ⛔ žádný pád` registruje 1 případ (č. 1.5).

<a id="symbol-1ae481a4b6b74b94"></a>
#### `main.@group:4`

**ID:** `SYMBOL-1ae481a4b6b74b94` · **Volání:** ř. 312 · **Umístění:** `312–359` · **Role:** registrační kořen

Na úrovni skupiny připraví JSON `pera` se pery `pero-rapid` (Fiasp) a `pero-basal` (Tresiba) na ř. 313–316. Skupina `V4O-1 — přepnutí účtu ruší náplň a jehlu účtu A` registruje 2 případy (č. 1.6, 1.7).

<a id="symbol-63b5581158456755"></a>
#### `main.@group:5`

**ID:** `SYMBOL-63b5581158456755` · **Volání:** ř. 362 · **Umístění:** `362–399` · **Role:** registrační kořen

Skupina `V4O-2 — katalog hypa: přepnutí účtu během zápisu` registruje `tearDown` a 2 případy (č. 1.8, 1.9).

<a id="symbol-8e0d24ab8b5e707f"></a>
#### `main.@group:5.@tearDown:1`

**ID:** `SYMBOL-8e0d24ab8b5e707f` · **Volání:** ř. 363 · **Umístění:** `363` · **Role:** registrační kořen

Po každém případu skupiny nastaví `RescueCatalogService.debugPoZapisuPolozek` na `null`.

<a id="symbol-041eafa54dae1a8d"></a>
#### `main.@group:6`

**ID:** `SYMBOL-041eafa54dae1a8d` · **Volání:** ř. 402 · **Umístění:** `402–421` · **Role:** registrační kořen

Skupina `V5-E Předat 1–2 — úklid exportů` registruje 2 případy (č. 1.10, 1.11).

<a id="symbol-efcf7ff295bbde7c"></a>
#### `main.@group:7`

**ID:** `SYMBOL-efcf7ff295bbde7c` · **Volání:** ř. 424 · **Umístění:** `424–499` · **Role:** registrační kořen

Skupina `O-V4O-1 → B — HC den prázdný 3× ⇒ opravdu prázdný` registruje 2 případy (č. 1.12, 1.13).

<a id="symbol-065b94b3a0093d5e"></a>
#### `main.@group:8`

**ID:** `SYMBOL-065b94b3a0093d5e` · **Volání:** ř. 502 · **Umístění:** `502–576` · **Role:** registrační kořen

Deklaruje `late AppDatabase db`. Skupina `O-V4O-2 → B + V2b-8 — fronta: co vyžaduje pozornost` registruje `setUp`, `tearDown` a 2 případy (č. 1.14, 1.15).

<a id="symbol-3ece603a5f0dca2f"></a>
#### `main.@group:8.@setUp:1`

**ID:** `SYMBOL-3ece603a5f0dca2f` · **Volání:** ř. 505 · **Umístění:** `505–512` · **Role:** registrační kořen

Před každým případem skupiny vytvoří `AppDatabase.forTesting` nad `NativeDatabase.memory()` s `closeStreamsSynchronously: true`.

<a id="symbol-f6c650cf712ebbc0"></a>
#### `main.@group:8.@tearDown:1`

**ID:** `SYMBOL-f6c650cf712ebbc0` · **Volání:** ř. 514 · **Umístění:** `514–516` · **Role:** registrační kořen

Po každém případu skupiny zavře databázi.

## Modul 2: `zaloha_hlaska_cerstvost_2026_09_28_test.dart`

**Zdroj:** `mobile/test/core/services/zaloha_hlaska_cerstvost_2026_09_28_test.dart`

Případy ověřují tichou hlášku „hlídám podle zálohy“ [`BackgroundCgmService.preferredFallbackNoticeAction`](../mobile/cgm-alarm-adaptery.md#symbol-5cc42c8acd6cbd1e), výběr řady pro alarm [`BackgroundCgmService.selectAlarmSeries`](../mobile/cgm-alarm-adaptery.md#symbol-13a733f2d896300a), délku v textu [`BackgroundCgmService.minutyHlasky`](../mobile/cgm-alarm-adaptery.md#symbol-ab8d9b4194eeb729) a text hlášky [`BackgroundCgmService.preferredFallbackNotice`](../mobile/cgm-alarm-adaptery.md#symbol-8e8b801e7e452212). Pevný čas `now` je 28. 9. 2026 03:00 UTC a preferovaný zdroj je Dexcom (`preferDexcom`, režim `prefer`). Bod CGM vytváří [`bod`](#symbol-589a8ff7dae77fc0), výběr řady [`vyber`](#symbol-cc375f7945752b44) (Dexcom 5,8 mmol/l a Libre 3,4 mmol/l s danými minutami stáří) a rozhodnutí o hlášce [`akce`](#symbol-1ef9aabce3c1c054). Hlavička ř. 1–17 popisuje noční situaci (Dexcom mlčí 30 min, Libre 20 min) a opravu: hláška jen při čerstvé záloze se stejným prahem jako brána stáří alarmu, jinak se ukázaná hláška stáhne. Jde o tvrzení autora testu; prahy alarmů se zde nevyhodnocují.

### Dohledatelné test cases

<a id="symbol-f14bb8bc08bc8b3b"></a>
#### 2.1 V noci s Dexcomem 30 min a Libre 20 min hláška „hlídám podle Libre“ nepřijde

**ID:** `SYMBOL-f14bb8bc08bc8b3b` · **Volání `test`:** ř. 65 · **Callback:** `67–74` · **Původní název:** `⭐ NOC: Dexcom 30 min + Libre 20 min ⇒ hláška „hlídám podle Libre" ⛔ NEPŘIJDE`

**Příprava:** Výběr [`vyber`](#symbol-cc375f7945752b44) pro Dexcom 30 min a Libre 20 min; rozhodnutí [`akce`](#symbol-1ef9aabce3c1c054) s `ukazano: false` a výchozím prahem `PrefKeys.defaultSignalLossMinutes`.

**Požadovaný assert contract:** Výběr pro alarm má `sourceId` `libre_linkup` a `fellBack` `true`; rozhodnutí je `PreferredFallbackNoticeAction.none`.

**Meze:** Hodnota výchozího prahu se v testu nečte, jen se předá. Komentář ř. 72 popisuje stav před opravou (`show`). Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha).

<a id="symbol-f29e2f371434f807"></a>
#### 2.2 Ukázaná hláška se stáhne, když zestárne i záloha

**ID:** `SYMBOL-f29e2f371434f807` · **Volání `test`:** ř. 76 · **Callback:** `76–82` · **Původní název:** `⭐ ukázaná hláška + zestárne i záloha ⇒ hláška se stáhne (reset)`

**Příprava:** Výběr [`vyber`](#symbol-cc375f7945752b44) pro Dexcom 30 min a Libre 20 min, rozhodnutí [`akce`](#symbol-1ef9aabce3c1c054) s `ukazano: true` a výchozím prahem.

**Požadovaný assert contract:** Rozhodnutí je `PreferredFallbackNoticeAction.reset`.

**Meze:** Samotné stažení oznámení se nezkouší, jen akce. Komentář ř. 77 popisuje stav před opravou. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha).

<a id="symbol-718eba3e9f4fbe9e"></a>
#### 2.3 S čerstvou zálohou (Libre 2 min) hláška přijde jako dřív

**ID:** `SYMBOL-718eba3e9f4fbe9e` · **Volání `test`:** ř. 84 · **Callback:** `84–87` · **Původní název:** `stráž: Dexcom 30 min + Libre 2 min ⇒ hláška přijde (beze změny)`

**Příprava:** Výběr [`vyber`](#symbol-cc375f7945752b44) pro Dexcom 30 min a Libre 2 min; rozhodnutí [`akce`](#symbol-1ef9aabce3c1c054) s výchozím prahem.

**Požadovaný assert contract:** Pro `ukazano: false` je výsledek `show`, pro `ukazano: true` `none`.

**Meze:** Výběr pro alarm se zde nekontroluje. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha).

<a id="symbol-cf936ad4cf66c560"></a>
#### 2.4 Hranice čerstvosti: Libre 15 min ještě čerstvé, 16 min už ne

**ID:** `SYMBOL-cf936ad4cf66c560` · **Volání `test`:** ř. 89 · **Callback:** `89–92` · **Původní název:** `hranice = brána alarmu: 15 min ještě čerstvé, 16 min už ne`

**Příprava:** Výběr [`vyber`](#symbol-cc375f7945752b44) pro Dexcom 30 min a Libre 15 nebo 16 min; rozhodnutí [`akce`](#symbol-1ef9aabce3c1c054) s `ukazano: false` a výchozím prahem.

**Požadovaný assert contract:** Pro 15 min je výsledek `show`, pro 16 min `none`.

**Meze:** Že jde o stejnou mez jako brána stáří alarmu, uvádí jen název a hlavička; výchozí práh se v testu nečte. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha).

<a id="symbol-3b1c54f270f2ca0b"></a>
#### 2.5 Při nastaveném prahu ztráty signálu 30 min je Libre 20 min čerstvé

**ID:** `SYMBOL-3b1c54f270f2ca0b` · **Volání `test`:** ř. 94 · **Callback:** `94–99` · **Původní název:** `nastavený práh ztráty signálu 30 min ⇒ Libre 20 min je čerstvé`

**Příprava:** Výběr [`vyber`](#symbol-cc375f7945752b44) pro Dexcom 40 min a Libre 20 min; rozhodnutí [`akce`](#symbol-1ef9aabce3c1c054) s `ukazano: false` a `prah: 30`.

**Požadovaný assert contract:** Výsledek je `show`.

**Meze:** Jiné nastavené prahy se nezkoušejí. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha).

<a id="symbol-c5f51d98855c1a95"></a>
#### 2.6 Když se záloha vrátí, po stažení hláška přijde znovu

**ID:** `SYMBOL-c5f51d98855c1a95` · **Volání `test`:** ř. 101 · **Callback:** `101–107` · **Původní název:** `záloha se vrátí (znovu čerstvá) ⇒ po resetu hláška přijde znovu`

**Příprava:** Nejprve [`vyber`](#symbol-cc375f7945752b44) pro Dexcom 30 min a Libre 20 min s `ukazano: true`, pak pro Dexcom 35 min a Libre 1 min s `ukazano: false`; [`akce`](#symbol-1ef9aabce3c1c054) s výchozím prahem.

**Požadovaný assert contract:** První rozhodnutí je `reset`, druhé `show`.

**Meze:** Volání jsou nezávislá; stav „ukázáno“ předává jen parametr `ukazano`, žádná služba si ho nepamatuje. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha).

<a id="symbol-bf32e472e328ce35"></a>
#### 2.7 Minuty v textu hlášky podle prahu, nejvýš práh ústupu

**ID:** `SYMBOL-bf32e472e328ce35` · **Volání `test`:** ř. 109 · **Callback:** `109–124` · **Původní název:** `text: minuty z nastaveného prahu, nikdy víc než práh ústupu (15)`

**Příprava:** Volání [`BackgroundCgmService.minutyHlasky`](../mobile/cgm-alarm-adaptery.md#symbol-ab8d9b4194eeb729) s 10, 15 a 30 a [`BackgroundCgmService.preferredFallbackNotice`](../mobile/cgm-alarm-adaptery.md#symbol-8e8b801e7e452212) s popisky `Dexcom`, `Libre` a `minuty: 10`.

**Požadovaný assert contract:** `minutyHlasky` vrátí 10, 15 a pro 30 hodnotu `kCgmPreferredStaleAfter.inMinutes`; titulek hlášky je `Dexcom neměří 10 min — hlídám podle Libre` a tělo obsahuje `novější než 10 minut`.

**Meze:** Hodnota `kCgmPreferredStaleAfter` (15 min podle názvu a textu důvodu ř. 115) se v testu nečte, porovnává se jen s ní. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md#informace-zaloha).

### Vlastní pomocné definice a registrace

<a id="symbol-589a8ff7dae77fc0"></a>
#### `bod`

**ID:** `SYMBOL-589a8ff7dae77fc0` · **Umístění:** `34–42` · **Role:** pomocná definice

Vytvoří mapu bodu CGM: `value` (mmol/l), `timestamp` = `now` minus zadané minuty, `source` a `idempotency_key` ze zdroje a času v sekundách. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho helper [`vyber`](#symbol-cc375f7945752b44).

<a id="symbol-cc375f7945752b44"></a>
#### `vyber`

**ID:** `SYMBOL-cc375f7945752b44` · **Umístění:** `44–49` · **Role:** pomocná definice

Zavolá [`BackgroundCgmService.selectAlarmSeries`](../mobile/cgm-alarm-adaptery.md#symbol-13a733f2d896300a) s body z [`bod`](#symbol-589a8ff7dae77fc0) (Dexcom 5,8 mmol/l a Libre 3,4 mmol/l se zadanými minutami stáří), preferencí `preferDexcom` a časem `now`. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6).

<a id="symbol-1ef9aabce3c1c054"></a>
#### `akce`

**ID:** `SYMBOL-1ef9aabce3c1c054` · **Umístění:** `51–62` · **Role:** pomocná definice

Zavolá [`BackgroundCgmService.preferredFallbackNoticeAction`](../mobile/cgm-alarm-adaptery.md#symbol-5cc42c8acd6cbd1e) s preferencí `preferDexcom`, zadaným výběrem, příznakem `ukazano`, časem `now` a prahem `prah` (výchozí `PrefKeys.defaultSignalLossMinutes`). Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6).

<a id="symbol-1cb3566ebd72a671"></a>
#### `main`

**ID:** `SYMBOL-1cb3566ebd72a671` · **Umístění:** `64–125` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 7 případů na nejvyšší úrovni; volajícím je testovací framework.

## Modul 3: `akcent_2026_09_30_test.dart`

**Zdroj:** `mobile/test/core/theme/akcent_2026_09_30_test.dart`

Modul hlídá akcentní barvu a skrytý světlý režim (T1-F, noc 29.–30. 9. 2026). Případy ověřují [`AccentPreset`](../mobile/vzhled-a-notifier.md#symbol-8811a56b9a432bc0), [`AccentPalette`](../mobile/vzhled-a-notifier.md#symbol-889a42d623e62d32), [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4), [`AppTheme.light`](../mobile/tema-a-design-tokeny.md#symbol-6e2e50cc99217fa6), [`AppSettingsNotifier`](../mobile/vzhled-a-notifier.md#symbol-80d4ccac95a14137) ([`AppSettingsNotifier.setAccent`](../mobile/vzhled-a-notifier.md#symbol-326f62d9f36ba81f), [`AppSettingsNotifier.effectiveThemeMode`](../mobile/vzhled-a-notifier.md#symbol-c9cd42760fc47c78)), [`glucoseColor`](../mobile/tema-a-design-tokeny.md#symbol-08ef3bce7db35cc8), [`BigGlucoseReadout`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-a97bde2554269f7f) a [`AppButton`](../mobile/sdilene-ovladace-a-radky.md#symbol-d807bbe7cd311a53). Hlavička ř. 1–14 jmenuje hlídané body 1–4; věty ř. 11–14 („dnes spadne“) jsou historické. Konstanty modulu: tmavé plochy `_plochy` (`bg`, `surface`, `surface2`, `surface3`), meze `_wcagAaMalyText` 4,5 a `_wcagNetextovyPrvek` 3,0 a mapa pevných barev `_pevneBarvy` (ř. 51–62) opsaná natvrdo; nemají vlastní identitu. Příprava závisí na sdíleném helperu `createMockUserSettingsService` z `mobile/test/helpers/mock_user_settings_service.dart`; ten patří do jiné dávky a v tomto balíku se nečetl. Glykémie v `glucoseColor` a `BigGlucoseReadout` je v mmol/l.

### Dohledatelné test cases

<a id="symbol-d5f95da6a417a891"></a>
#### 3.1 Výchozí předvolba je měděná s přesnými dnešními hodnotami

**ID:** `SYMBOL-d5f95da6a417a891` · **Volání `test`:** ř. 76 · **Callback:** `76–88` · **Zmrazený rozsah (historie):** `74–86` · **Skupina:** [`main.@group:1`](#symbol-ac76450d341e4989) · **Původní název:** `výchozí předvolba je měděná a má PŘESNĚ dnešní hodnoty`

**Příprava:** Konstanta `AccentPalette.copper` a tokeny [`DT`](../mobile/tema-a-design-tokeny.md#symbol-ca074adae9f28f4d).

**Požadovaný assert contract:** `AccentPreset.defaultPreset` je `copper`; paleta má `accent` 0xFFE0954E, `accentStrong` 0xFFEBA45E, `accentPress` 0xFFC47F3E, `accentTint` 0x24E0954E, `accentTint2` 0x38E0954E a `onAccent` 0xFF221604; `DT.accent` a `DT.onAccent` mají tytéž hodnoty.

**Meze:** Jiné předvolby se zde nekontrolují. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-73da5d00b6d019c4"></a>
#### 3.2 `AppTheme.dark()` bez parametru je dnešní měděné téma

**ID:** `SYMBOL-73da5d00b6d019c4` · **Volání `test`:** ř. 90 · **Callback:** `90–104` · **Zmrazený rozsah (historie):** `88–102` · **Skupina:** [`main.@group:1`](#symbol-ac76450d341e4989) · **Původní název:** `AppTheme.dark() bez parametru = dnešní téma (měděná)`

**Příprava:** Téma [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) bez parametru.

**Požadovaný assert contract:** Jas je tmavý; `primary` = `DT.accent`, `onPrimary` = `DT.onAccent`, rozšíření `AccentPalette` = `copper`; barva ukazatele průběhu, ikon řádků seznamu, vybrané položky spodní lišty a pozadí plného tlačítka je `DT.accent` a indikátor navigační lišty `DT.accentTint`.

**Meze:** Ostatní části tématu se nekontrolují. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-81ceb415228c1d44"></a>
#### 3.3 Neznámá nebo chybějící uložená hodnota akcentu vede na měděnou

**ID:** `SYMBOL-81ceb415228c1d44` · **Volání `test`:** ř. 106 · **Callback:** `107–114` · **Zmrazený rozsah (historie):** `105–112` · **Skupina:** [`main.@group:1`](#symbol-ac76450d341e4989) · **Původní název:** `neznámá / chybějící uložená hodnota ⇒ měděná (⛔ žádná výjimka)`

**Příprava:** Hodnoty `null`, prázdný řetězec, `light`, `COPPER` a `fialova`; pak `id` každé předvolby.

**Požadovaný assert contract:** `AccentPreset.fromId` vrátí pro neplatné hodnoty `copper` a pro `id` předvolby tutéž předvolbu.

**Meze:** Že se nevyhodí výjimka, plyne jen z doběhnutí. Rozlišení velkých písmen dokládá jen vstup `COPPER`. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-481c2a9b380e0d9d"></a>
#### 3.4 Předvoleb je 4 až 6, s jedinečným `id` i barvou

**ID:** `SYMBOL-481c2a9b380e0d9d` · **Volání `test`:** ř. 116 · **Callback:** `116–122` · **Zmrazený rozsah (historie):** `114–120` · **Skupina:** [`main.@group:1`](#symbol-ac76450d341e4989) · **Původní název:** `4–6 předvoleb, unikátní id i barvy`

**Příprava:** Výčet `AccentPreset.values`.

**Požadovaný assert contract:** Počet předvoleb je v rozsahu 4–6; množina `id` i množina barev `palette.accent` mají stejný počet prvků jako výčet.

**Meze:** Konkrétní předvolby se nejmenují. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-65cb29be6b8809c0"></a>
#### 3.5 `AppButton` bez tématu (holý `MaterialApp`) je měděný

**ID:** `SYMBOL-65cb29be6b8809c0` · **Volání `testWidgets`:** ř. 124 · **Callback:** `125–140` · **Zmrazený rozsah (historie):** `123–138` · **Skupina:** [`main.@group:1`](#symbol-ac76450d341e4989) · **Původní název:** `AppButton / ikona bez tématu (holý MaterialApp) = měděná`

**Příprava:** Vykreslí `MaterialApp` bez tématu se `Scaffold` a [`AppButton`](../mobile/sdilene-ovladace-a-radky.md#symbol-d807bbe7cd311a53) s popiskem `OK`.

**Požadovaný assert contract:** První `Material` uvnitř tlačítka má barvu `DT.accent`.

**Meze:** Ikonu z názvu test nevykresluje. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-7d48fa824959e5a5"></a>
#### 3.6 Bez uložené hodnoty je akcent měděný

**ID:** `SYMBOL-7d48fa824959e5a5` · **Volání `test`:** ř. 146 · **Callback:** `146–153` · **Zmrazený rozsah (historie):** `144–151` · **Skupina:** [`main.@group:2`](#symbol-9785619f9c55668f) · **Původní název:** `nic uloženo ⇒ měděná`

**Příprava:** Prázdné mockované předvolby ze `setUp` skupiny; [`AppSettingsNotifier`](../mobile/vzhled-a-notifier.md#symbol-80d4ccac95a14137) se sdílenou atrapou nastavení.

**Požadovaný assert contract:** Akcent je `copper` před `load()` i po něm.

**Meze:** Uložení na server se nezkouší; podle názvu skupiny jde jen o lokální uložení. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-da40a0fe673ef3cc"></a>
#### 3.7 Uložená „teal“ se načte, poškozená hodnota vede na měděnou

**ID:** `SYMBOL-da40a0fe673ef3cc` · **Volání `test`:** ř. 155 · **Callback:** `155–173` · **Zmrazený rozsah (historie):** `153–171` · **Skupina:** [`main.@group:2`](#symbol-9785619f9c55668f) · **Původní název:** `uložená „teal" se načte; poškozená hodnota ⇒ měděná`

**Příprava:** Předvolby s `AccentStore.prefKey` = `teal`, pak nové předvolby s `###`; pokaždé nový notifier a `load()`.

**Požadovaný assert contract:** První notifier má akcent `teal`, druhý `copper`.

**Meze:** Jiné poškozené hodnoty se nezkoušejí. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-4a4d33e9a9272cf0"></a>
#### 3.8 `setAccent` uloží, upozorní posluchače a vydrží „restart“

**ID:** `SYMBOL-4a4d33e9a9272cf0` · **Volání `test`:** ř. 175 · **Callback:** `175–192` · **Zmrazený rozsah (historie):** `173–190` · **Skupina:** [`main.@group:2`](#symbol-9785619f9c55668f) · **Původní název:** `setAccent uloží, upozorní posluchače a přežije „restart"`

**Příprava:** Notifier s posluchačem, který počítá upozornění; [`AppSettingsNotifier.setAccent`](../mobile/vzhled-a-notifier.md#symbol-326f62d9f36ba81f) s `rose`.

**Požadovaný assert contract:** Akcent je `rose`, posluchač je upozorněn 1×, předvolba `AccentStore.prefKey` je `rose` a nový notifier po `load()` má `rose`.

**Meze:** Restart je jen nová instance nad týmiž mockovanými předvolbami. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-04905236a55c5e91"></a>
#### 3.9 `setAccent` se stejnou hodnotou nic nepřekreslí

**ID:** `SYMBOL-04905236a55c5e91` · **Volání `test`:** ř. 194 · **Callback:** `194–202` · **Zmrazený rozsah (historie):** `192–200` · **Skupina:** [`main.@group:2`](#symbol-9785619f9c55668f) · **Původní název:** `setAccent se stejnou hodnotou nic nepřekresluje`

**Příprava:** Nový notifier s posluchačem; `setAccent` s `copper`.

**Požadovaný assert contract:** Posluchač není upozorněn (počet 0).

**Meze:** Uložení do předvoleb se nekontroluje. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-4d9f9506d348511b"></a>
#### 3.10 Tokeny glykémie a stavů mají pevné hodnoty

**ID:** `SYMBOL-4d9f9506d348511b` · **Volání `test`:** ř. 206 · **Callback:** `206–208` · **Zmrazený rozsah (historie):** `204–206` · **Skupina:** [`main.@group:3`](#symbol-6b0d34d0eaf173fc) · **Původní název:** `tokeny glykémie a stavů mají pevné hodnoty`

**Příprava:** Mapa [`_aktualniPevne`](#symbol-4930144d82a7d75d) z tokenů `DT` a opsaná mapa `_pevneBarvy`.

**Požadovaný assert contract:** Mapy jsou shodné.

**Meze:** Kontroluje jen hodnoty tokenů, ne jejich použití. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-2482cb493d6415c9"></a>
#### 3.11 Pro každou předvolbu nechá téma barvy glykémie a alarmů beze změny

**ID:** `SYMBOL-2482cb493d6415c9` · **Volání `test`:** ř. 211 · **Callback:** `211–225` · **Zmrazený rozsah (historie):** `209–223` · **Skupina:** [`main.@group:3`](#symbol-6b0d34d0eaf173fc) · **Původní název:** `${preset.id}: téma nechává glykémii/alarmy beze změny`

**Příprava:** Případ registrovaný v cyklu přes `AccentPreset.values`; téma [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) s paletou předvolby.

**Požadovaný assert contract:** `primary` je akcent předvolby a rozšíření je její paleta; `secondary` 0xFF5BC97C, `error` 0xFFEA6C64 a `tertiary` 0xFF5AA6E0; [`glucoseColor`](../mobile/tema-a-design-tokeny.md#symbol-08ef3bce7db35cc8) dá pro 3,0 mmol/l 0xFFEA6C64, pro 6,0 mmol/l 0xFF5BC97C a pro 12,0 mmol/l 0xFFF2D35B; [`_aktualniPevne`](#symbol-4930144d82a7d75d) se rovná `_pevneBarvy`.

**Meze:** `glucoseColor` na tématu nezávisí, takže jeho kontrola je pro každou předvolbu stejná. Jedno ID pokrývá případy všech předvoleb. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-08e6b48d58b0c947"></a>
#### 3.12 Akcent žádné předvolby není barvou glykémie ani alarmu

**ID:** `SYMBOL-08e6b48d58b0c947` · **Volání `test`:** ř. 227 · **Callback:** `227–233` · **Zmrazený rozsah (historie):** `225–231` · **Skupina:** [`main.@group:3`](#symbol-6b0d34d0eaf173fc) · **Původní název:** `${preset.id}: akcent není žádná z barev glykémie / alarmů`

**Příprava:** Případ registrovaný v cyklu přes `AccentPreset.values`; položky `_pevneBarvy`.

**Požadovaný assert contract:** `accent`, `accentStrong` ani `accentPress` předvolby se nerovnají žádné pevné barvě.

**Meze:** Porovnává se přesná shoda barev, ne vizuální podobnost. Jedno ID pokrývá případy všech předvoleb. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-7c647d9060a584a8"></a>
#### 3.13 `BigGlucoseReadout` má stejné barvy zón pod každým akcentem

**ID:** `SYMBOL-7c647d9060a584a8` · **Volání `testWidgets`:** ř. 236 · **Callback:** `238–260` · **Zmrazený rozsah (historie):** `236–258` · **Skupina:** [`main.@group:3`](#symbol-6b0d34d0eaf173fc) · **Původní název:** `BigGlucoseReadout má stejné barvy zón pod měděnou i jiným akcentem`

**Příprava:** Lokální funkce [`main.@group:3.@testWidgets:1.barva`](#symbol-2b59d88a247012d5) vykreslí [`BigGlucoseReadout`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-a97bde2554269f7f) v tématu předvolby a vrátí barvu textu hodnoty.

**Požadovaný assert contract:** Pro každou předvolbu je barva pro 3,0 mmol/l 0xFFEA6C64, pro 6,0 mmol/l 0xFF5BC97C a pro 12,0 mmol/l 0xFFF2D35B.

**Meze:** Ověřuje se jen barva textu hodnoty, ne ostatní prvky. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-9feee525641cb9b5"></a>
#### 3.14 `AppButton` s barvou hypo akce zůstane `gluLow`

**ID:** `SYMBOL-9feee525641cb9b5` · **Volání `testWidgets`:** ř. 262 · **Callback:** `263–281` · **Zmrazený rozsah (historie):** `261–279` · **Skupina:** [`main.@group:3`](#symbol-6b0d34d0eaf173fc) · **Původní název:** `AppButton s override barvou (hypo akce) zůstává gluLow`

**Příprava:** Téma [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) s paletou `AccentPalette.teal`; [`AppButton`](../mobile/sdilene-ovladace-a-radky.md#symbol-d807bbe7cd311a53) s popiskem `Hypo` a `color: DT.gluLow`.

**Požadovaný assert contract:** První `Material` tlačítka má barvu 0xFFEA6C64.

**Meze:** Jiná přepsaná barva se nezkouší. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-0a9d6e064f9afa87"></a>
#### 3.15 `AppButton` bez přepsané barvy bere akcent z tématu

**ID:** `SYMBOL-0a9d6e064f9afa87` · **Volání `testWidgets`:** ř. 283 · **Callback:** `283–299` · **Zmrazený rozsah (historie):** `281–297` · **Skupina:** [`main.@group:3`](#symbol-6b0d34d0eaf173fc) · **Původní název:** `AppButton bez override bere akcent z tématu`

**Příprava:** Téma s paletou `AccentPalette.teal`; tlačítko s popiskem `OK`.

**Požadovaný assert contract:** První `Material` tlačítka má barvu `AccentPalette.teal.accent`.

**Meze:** Jiné předvolby se nezkoušejí. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-ce956031858c86ea"></a>
#### 3.16 Uložené `light`, `system` i neznámé hodnoty vedou na tmavý režim

**ID:** `SYMBOL-ce956031858c86ea` · **Volání `test`:** ř. 303 · **Callback:** `303–311` · **Zmrazený rozsah (historie):** `301–309` · **Skupina:** [`main.@group:4`](#symbol-371db2ef84dc3d7f) · **Původní název:** `uložené light / system / neznámé ⇒ tmavý režim`

**Příprava:** Hodnoty `light`, `system`, `dark`, prázdný řetězec a `nesmysl`.

**Požadovaný assert contract:** [`AppSettingsNotifier.effectiveThemeMode`](../mobile/vzhled-a-notifier.md#symbol-c9cd42760fc47c78) vrátí pro ně `ThemeMode.dark`.

**Meze:** Hodnota `null` se nezkouší. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-f323d611a5982e37"></a>
#### 3.17 Notifier s uloženým „light“ načte tmavý režim

**ID:** `SYMBOL-f323d611a5982e37` · **Volání `test`:** ř. 313 · **Callback:** `313–322` · **Zmrazený rozsah (historie):** `311–320` · **Skupina:** [`main.@group:4`](#symbol-371db2ef84dc3d7f) · **Původní název:** `notifier s uloženým „light" načte tmavý režim (bez pádu)`

**Příprava:** Prázdné mockované předvolby; sdílená atrapa nastavení se stubem `getThemeMode` = `light`.

**Požadovaný assert contract:** Po `load()` je `themeMode` `ThemeMode.dark` a `setThemeMode` se nevolá (`verifyNever`).

**Meze:** Že nedojde k pádu, plyne jen z doběhnutí `load()`. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-4690d058ef1f7508"></a>
#### 3.18 `AppTheme.light()` je světlé téma se světlou variantou akcentu

**ID:** `SYMBOL-4690d058ef1f7508` · **Volání `test`:** ř. 328 · **Callback:** `328–337` · **Zmrazený rozsah (historie):** `322–328` · **Skupina:** [`main.@group:4`](#symbol-371db2ef84dc3d7f) · **Původní název:** `AppTheme.light() = světlé téma se světlou variantou akcentu`

**Příprava:** Téma [`AppTheme.light`](../mobile/tema-a-design-tokeny.md#symbol-6e2e50cc99217fa6) s paletou `AccentPalette.lavender` a bez parametru.

**Požadovaný assert contract:** Jas je světlý, pozadí `Scaffold` není `DT.bg`, `primary` je `AccentPalette.lavenderLight.accent`; bez parametru je `primary` `AccentPalette.copperLight.accent`.

**Meze:** Komentář ř. 324–327: uživatel světlé téma zatím nedostane, protože `effectiveThemeMode` vrací tmavý režim (případ 3.16). Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

<a id="symbol-35638e97cfd41920"></a>
#### 3.19 Akcent a `accentStrong` jako text mají kontrast aspoň 4,5 : 1 na tmavých plochách

**ID:** `SYMBOL-35638e97cfd41920` · **Volání `test`:** ř. 343 · **Callback:** `343–352` · **Zmrazený rozsah (historie):** `334–343` · **Skupina:** [`main.@group:5`](#symbol-9688745da14cafc6) · **Původní název:** `${preset.id}: akcent a akcentStrong jako text ≥ 4,5 : 1`

**Příprava:** Případ registrovaný v cyklu přes `AccentPreset.values`; `_plochy` a helper [`_kontrast`](#symbol-0e1aced070d26bcf).

**Požadovaný assert contract:** Pro každou plochu je kontrast `accent` i `accentStrong` vůči ní nejméně `_wcagAaMalyText` (4,5).

**Meze:** Jedno ID pokrývá případy všech předvoleb. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_kontrast`), vlastní CALC karta pro něj není.

<a id="symbol-4a0de24561c899a2"></a>
#### 3.20 Text na akcentu má kontrast aspoň 4,5 : 1

**ID:** `SYMBOL-4a0de24561c899a2` · **Volání `test`:** ř. 354 · **Callback:** `354–360` · **Zmrazený rozsah (historie):** `345–351` · **Skupina:** [`main.@group:5`](#symbol-9688745da14cafc6) · **Původní název:** `${preset.id}: text na akcentu (tlačítko) ≥ 4,5 : 1`

**Příprava:** Případ registrovaný v cyklu; pozadí `accent`, `accentStrong` a `accentPress` předvolby; helper [`_kontrast`](#symbol-0e1aced070d26bcf).

**Požadovaný assert contract:** Kontrast `onAccent` vůči každému z těchto pozadí je nejméně 4,5.

**Meze:** Jedno ID pokrývá případy všech předvoleb. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_kontrast`), vlastní CALC karta pro něj není.

<a id="symbol-76444394d56c7bf7"></a>
#### 3.21 Akcent na podkladu `accentTint2` má kontrast aspoň 3 : 1

**ID:** `SYMBOL-76444394d56c7bf7` · **Volání `test`:** ř. 362 · **Callback:** `363–370` · **Zmrazený rozsah (historie):** `354–361` · **Skupina:** [`main.@group:5`](#symbol-9688745da14cafc6) · **Původní název:** `${preset.id}: akcent na podkladu tint2 ≥ 3 : 1 (netextový prvek)`

**Příprava:** Případ registrovaný v cyklu; podklad = `accentTint2` předvolby smíchaný (`Color.alphaBlend`) s `DT.bg`, `DT.surface` a `DT.surface2`; helper [`_kontrast`](#symbol-0e1aced070d26bcf).

**Požadovaný assert contract:** Kontrast `accent` vůči každému podkladu je nejméně `_wcagNetextovyPrvek` (3,0).

**Meze:** Plocha `surface3` se zde nezkouší, ačkoli název skupiny mluví o tmavých plochách. Jedno ID pokrývá případy všech předvoleb. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_kontrast`), vlastní CALC karta pro něj není.

<a id="symbol-9297a1e21dd2ec53"></a>
#### 3.22 Tinty každé předvolby mají stejnou průhlednost jako měděná

**ID:** `SYMBOL-9297a1e21dd2ec53` · **Volání `test`:** ř. 372 · **Callback:** `372–375` · **Zmrazený rozsah (historie):** `363–366` · **Skupina:** [`main.@group:5`](#symbol-9688745da14cafc6) · **Původní název:** `${preset.id}: tinty mají stejnou průhlednost jako měděná`

**Příprava:** Případ registrovaný v cyklu; `accentTint` a `accentTint2` předvolby a tokeny `DT`.

**Požadovaný assert contract:** Průhlednost `a` tintů `accentTint` i `accentTint2` se od `DT.accentTint` a `DT.accentTint2` liší nejvýš o 0,001.

**Meze:** Barevná složka tintů se nekontroluje. Jedno ID pokrývá případy všech předvoleb. Vazba: volba akcentní barvy a režimu vzhledu je prezentační nastavení bez CALC karty; případ ověřuje hodnoty barev a stav notifieru.

### Vlastní pomocné definice a registrace

<a id="symbol-0e1aced070d26bcf"></a>
#### `_kontrast`

**ID:** `SYMBOL-0e1aced070d26bcf` · **Umístění:** `30–37` · **Role:** pomocná definice

Doc komentář ř. 30, deklarace na ř. 31: kontrastní poměr WCAG 2.x barev `a` a `b`, (jas světlejší + 0,05) / (jas tmavší + 0,05). Doc komentář uvádí, že výpočet je stejný jako v `kontrast_2026_09_2x_test`; tamní helper `_kontrast` má shodný vzorec. Podle výskytu jména ve zdroji ho používají 3 z 22 případů modulu (č. 3.19, 3.20, 3.21).

<a id="symbol-4930144d82a7d75d"></a>
#### `_aktualniPevne`

**ID:** `SYMBOL-4930144d82a7d75d` · **Umístění:** `64–72` · **Zmrazený rozsah (historie):** `62–70` · **Role:** pomocná definice

Vrátí mapu aktuálních tokenů `DT` pro `gluIn`, `gluLow`, `gluHigh`, `good`, `warn`, `bad` a `info` k porovnání s `_pevneBarvy`. Podle výskytu jména ve zdroji ho používají 2 z 22 případů modulu (č. 3.10, 3.11).

<a id="symbol-2e87a9e0fb1dfa5d"></a>
#### `main`

**ID:** `SYMBOL-2e87a9e0fb1dfa5d` · **Umístění:** `74–378` · **Zmrazený rozsah (historie):** `72–369` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 5 skupin; volajícím je testovací framework.

<a id="symbol-ac76450d341e4989"></a>
#### `main.@group:1`

**ID:** `SYMBOL-ac76450d341e4989` · **Volání:** ř. 75 · **Umístění:** `75–141` · **Zmrazený rozsah (historie):** `73–139` · **Role:** registrační kořen

Skupina `1 — výchozí akcent = dnešní měděná` registruje 5 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5).

<a id="symbol-9785619f9c55668f"></a>
#### `main.@group:2`

**ID:** `SYMBOL-9785619f9c55668f` · **Volání:** ř. 143 · **Umístění:** `143–203` · **Zmrazený rozsah (historie):** `141–201` · **Role:** registrační kořen

Skupina `1b — uložení (jen lokálně) a notifier` registruje `setUp` a 4 případy (č. 3.6, 3.7, 3.8, 3.9).

<a id="symbol-bb1e142103681fa9"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-bb1e142103681fa9` · **Volání:** ř. 144 · **Umístění:** `144` · **Zmrazený rozsah (historie):** `142` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné mockované předvolby.

<a id="symbol-6b0d34d0eaf173fc"></a>
#### `main.@group:3`

**ID:** `SYMBOL-6b0d34d0eaf173fc` · **Volání:** ř. 205 · **Umístění:** `205–300` · **Zmrazený rozsah (historie):** `203–298` · **Role:** registrační kořen

Případy 3.11 a 3.12 registruje v cyklu přes `AccentPreset.values` (ř. 210–234), takže každé z jejich ID nese případ pro každou předvolbu. Skupina `2 — akcent ⛔ NEMĚNÍ barvy glykémie / alarmů / stavů` registruje 6 případů (č. 3.10, 3.11, 3.12, 3.13, 3.14, 3.15).

<a id="symbol-2b59d88a247012d5"></a>
#### `main.@group:3.@testWidgets:1.barva`

**ID:** `SYMBOL-2b59d88a247012d5` · **Umístění:** `239–250` · **Zmrazený rozsah (historie):** `237–248` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:3.@testWidgets:1`](#symbol-7c647d9060a584a8)

Lokální funkce případu 3.13: vykreslí `MaterialApp` s tématem [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) zadané předvolby a [`BigGlucoseReadout`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-a97bde2554269f7f) se zadanou glykémií v mmol/l a vrátí barvu textu s hodnotou na 1 desetinné místo. Případ ji volá na ř. 253–257.

<a id="symbol-371db2ef84dc3d7f"></a>
#### `main.@group:4`

**ID:** `SYMBOL-371db2ef84dc3d7f` · **Volání:** ř. 302 · **Umístění:** `302–338` · **Zmrazený rozsah (historie):** `300–329` · **Role:** registrační kořen

Skupina `3 — skrytý „Světlý" režim (O7b = B)` registruje 3 případy (č. 3.16, 3.17, 3.18).

<a id="symbol-9688745da14cafc6"></a>
#### `main.@group:5`

**ID:** `SYMBOL-9688745da14cafc6` · **Volání:** ř. 340 · **Umístění:** `340–377` · **Zmrazený rozsah (historie):** `331–368` · **Role:** registrační kořen

Své případy registruje v cyklu přes `AccentPreset.values` (ř. 341–376) s `p = preset.palette`; každé ID nese případ pro každou předvolbu. Skupina `4 — kontrast (WCAG) každé předvolby na tmavých plochách` registruje 4 případy (č. 3.19, 3.20, 3.21, 3.22).

## Modul 4: `kontrast_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/core/theme/kontrast_2026_09_2x_test.dart`

Modul hlídá přístupnost A11Y01 a A11Y02 (audit 23. 9. 2026, vlna V6-E): kontrast textových tokenů [`DT`](../mobile/tema-a-design-tokeny.md#symbol-ca074adae9f28f4d) na tmavých plochách a cíl klepnutí a popisek [`InfoButton`](../mobile/napoveda-a-statisticke-dlazdice.md#symbol-c3009c42ae5882c9); jeden případ vykreslí [`StatTile`](../mobile/napoveda-a-statisticke-dlazdice.md#symbol-c4a4f56037961ccf). Konstanty modulu `_plochy` (`bg`, `surface`, `surface2`, `surface3`) a `_wcagAaMalyText` 4,5 nemají vlastní identitu. Hlavička ř. 1–9 uvádí cílové hodnoty (4,5 : 1, 48×48 dp) a stav před opravou (`#82766A`, 18×18 dp bez popisku); stav před opravou je historický. Texty ani chování dialogu se podle hlavičky nemění.

### Dohledatelné test cases

<a id="symbol-94386cb1580b9e09"></a>
#### 4.1 `text3` má vůči tmavým plochám kontrast aspoň 4,5 : 1

**ID:** `SYMBOL-94386cb1580b9e09` · **Volání `test`:** ř. 45 · **Callback:** `46–55` · **Skupina:** [`main.@group:1`](#symbol-682a91e59ba627fb) · **Původní název:** `text3 má vůči bg / surface / surface2 / surface3 kontrast ≥ 4,5 : 1`

**Příprava:** Pro každou plochu z `_plochy` kontrast `DT.text3` přes [`_kontrast`](#symbol-1d4cbb7e919b2184).

**Požadovaný assert contract:** Každý poměr je nejméně `_wcagAaMalyText` (4,5); text důvodu uvádí poměr na 2 desetinná místa.

**Meze:** Konkrétní hodnota `DT.text3` se nečte. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_kontrast`), vlastní CALC karta pro něj není.

<a id="symbol-8936af2b56d8998d"></a>
#### 4.2 `text` a `text2` splňují 4,5 : 1 na tmavých plochách

**ID:** `SYMBOL-8936af2b56d8998d` · **Volání `test`:** ř. 57 · **Callback:** `57–70` · **Skupina:** [`main.@group:1`](#symbol-682a91e59ba627fb) · **Původní název:** `text a text2 splňují 4,5 : 1 na všech plochách (regrese)`

**Příprava:** Pro každou plochu z `_plochy` kontrast `DT.text` a `DT.text2` přes [`_kontrast`](#symbol-1d4cbb7e919b2184).

**Požadovaný assert contract:** Poměry `text` i `text2` jsou nejméně 4,5.

**Meze:** Jde o regresní pojistku; hodnoty tokenů se nečtou. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_kontrast`), vlastní CALC karta pro něj není.

<a id="symbol-65e339dc1bdcfb04"></a>
#### 4.3 Hierarchie textu zůstává: `text3` je tlumenější než `text2` a `text`

**ID:** `SYMBOL-65e339dc1bdcfb04` · **Volání `test`:** ř. 72 · **Callback:** `72–81` · **Skupina:** [`main.@group:1`](#symbol-682a91e59ba627fb) · **Původní název:** `hierarchie textu zůstává: text3 je tlumenější než text2 a text`

**Příprava:** Relativní jas `computeLuminance` tokenů `DT.text3`, `DT.text2` a `DT.text`.

**Požadovaný assert contract:** Jas `text3` je menší než jas `text2` a jas `text2` menší než jas `text`.

**Meze:** Kontrast se tu nepočítá, jen pořadí jasu. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_kontrast`), vlastní CALC karta pro něj není.

<a id="symbol-82bd0ca6df189b03"></a>
#### 4.4 Popisek `StatTile` na ploše `surface` splní `textContrastGuideline`

**ID:** `SYMBOL-82bd0ca6df189b03` · **Volání `testWidgets`:** ř. 83 · **Callback:** `85–99` · **Skupina:** [`main.@group:1`](#symbol-682a91e59ba627fb) · **Původní název:** `StatTile: popisek 11 px v text3 na surface splní textContrastGuideline`

**Příprava:** Zapnuté sémantiky; `MaterialApp` se `Scaffold` na pozadí `DT.surface` a [`StatTile`](../mobile/napoveda-a-statisticke-dlazdice.md#symbol-c4a4f56037961ccf) s popiskem `Průměr` a hodnotou `7,2`.

**Požadovaný assert contract:** Stránka splní `meetsGuideline(textContrastGuideline)`.

**Meze:** Velikost písma 11 px z názvu test nenastavuje ani nekontroluje; barvu popisku určuje `StatTile`, který se zde nečetl. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_kontrast`), vlastní CALC karta pro něj není.

<a id="symbol-e5a46db9e3fafea3"></a>
#### 4.5 Cíl klepnutí `InfoButton` je aspoň 48×48 dp

**ID:** `SYMBOL-e5a46db9e3fafea3` · **Volání `testWidgets`:** ř. 106 · **Callback:** `106–113` · **Skupina:** [`main.@group:2`](#symbol-52c7d3373b13e427) · **Původní název:** `cíl klepnutí je aspoň 48×48 dp`

**Příprava:** [`InfoButton`](../mobile/napoveda-a-statisticke-dlazdice.md#symbol-c3009c42ae5882c9) s titulkem a popisem skupiny v obalu [`_obal`](#symbol-6120611fb1e7a282).

**Požadovaný assert contract:** Šířka i výška `InfoButton` jsou nejméně 48.

**Meze:** Jednotka dp plyne z logických pixelů testovacího prostředí. Vazba: velikost cíle klepnutí a popisek pro čtečku obrazovky jsou vlastnosti ovládacího prvku, ne výpočet s CALC kartou.

<a id="symbol-aac1c68eb24707ac"></a>
#### 4.6 Viditelný kroužek zůstává 18×18

**ID:** `SYMBOL-aac1c68eb24707ac` · **Volání `testWidgets`:** ř. 115 · **Callback:** `116–125` · **Skupina:** [`main.@group:2`](#symbol-52c7d3373b13e427) · **Původní název:** `viditelný kroužek zůstává 18×18 (jen vzhled se nemění)`

**Příprava:** `InfoButton` v obalu [`_obal`](#symbol-6120611fb1e7a282); `DecoratedBox` uvnitř tlačítka.

**Požadovaný assert contract:** Velikost `DecoratedBox` je `Size(18, 18)`.

**Meze:** Barva a tvar kroužku se nekontrolují. Vazba: velikost cíle klepnutí a popisek pro čtečku obrazovky jsou vlastnosti ovládacího prvku, ne výpočet s CALC kartou.

<a id="symbol-fa2e25abf1cbcb9f"></a>
#### 4.7 Klepnutí na okraj cíle mimo kroužek otevře vysvětlení

**ID:** `SYMBOL-fa2e25abf1cbcb9f` · **Volání `testWidgets`:** ř. 127 · **Callback:** `128–138` · **Skupina:** [`main.@group:2`](#symbol-52c7d3373b13e427) · **Původní název:** `klepnutí na okraj cíle (mimo kroužek) otevře vysvětlení`

**Příprava:** `InfoButton` v obalu [`_obal`](#symbol-6120611fb1e7a282); klepnutí na levý horní roh cíle posunutý o (2, 2) a `pumpAndSettle`.

**Požadovaný assert contract:** Na obrazovce je právě jednou popis i titulek.

**Meze:** Komentář ř. 133 popisuje stav před opravou. Typ dialogu se nekontroluje, jen texty. Vazba: velikost cíle klepnutí a popisek pro čtečku obrazovky jsou vlastnosti ovládacího prvku, ne výpočet s CALC kartou.

<a id="symbol-635005757b65047c"></a>
#### 4.8 Čtečka obrazovky vidí tlačítko s popiskem „Vysvětlení: …“

**ID:** `SYMBOL-635005757b65047c` · **Volání `testWidgets`:** ř. 140 · **Callback:** `141–155` · **Skupina:** [`main.@group:2`](#symbol-52c7d3373b13e427) · **Původní název:** `čtečka obrazovky: tlačítko s popiskem „Vysvětlení: …"`

**Příprava:** Zapnuté sémantiky; `InfoButton` v obalu [`_obal`](#symbol-6120611fb1e7a282) s českou lokalizací.

**Požadovaný assert contract:** Sémantika `InfoButton` má popisek `Vysvětlení: Test metrika`, je tlačítko a má akci klepnutí.

**Meze:** Popisek pochází z ARB podle komentáře u helperu [`_obal`](#symbol-6120611fb1e7a282); jiné lokalizace se nezkoušejí. Vazba: velikost cíle klepnutí a popisek pro čtečku obrazovky jsou vlastnosti ovládacího prvku, ne výpočet s CALC kartou.

<a id="symbol-e62e2660af4a7bd9"></a>
#### 4.9 `InfoButton` splní `androidTapTargetGuideline` a `labeledTapTargetGuideline`

**ID:** `SYMBOL-e62e2660af4a7bd9` · **Volání `testWidgets`:** ř. 157 · **Callback:** `158–166` · **Skupina:** [`main.@group:2`](#symbol-52c7d3373b13e427) · **Původní název:** `splňuje androidTapTargetGuideline a labeledTapTargetGuideline`

**Příprava:** Zapnuté sémantiky; `InfoButton` v obalu [`_obal`](#symbol-6120611fb1e7a282).

**Požadovaný assert contract:** Stránka splní každé z uvedených pravidel `meetsGuideline`.

**Meze:** Pravidla iOS se nezkoušejí. Vazba: velikost cíle klepnutí a popisek pro čtečku obrazovky jsou vlastnosti ovládacího prvku, ne výpočet s CALC kartou.

### Vlastní pomocné definice a registrace

<a id="symbol-1d4cbb7e919b2184"></a>
#### `_kontrast`

**ID:** `SYMBOL-1d4cbb7e919b2184` · **Umístění:** `17–24` · **Role:** pomocná definice

Doc komentář ř. 17, deklarace na ř. 18: kontrastní poměr WCAG 2.x barev `a` a `b`, (jas světlejší + 0,05) / (jas tmavší + 0,05). Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 4.1, 4.2).

<a id="symbol-6120611fb1e7a282"></a>
#### `_obal`

**ID:** `SYMBOL-6120611fb1e7a282` · **Umístění:** `36–41` · **Role:** pomocná definice

Zabalí widget do `MaterialApp` s českou lokalizací (`Locale('cs')`), delegáty a podporovanými lokalizacemi `AppLocalizations` a `Scaffold` s `Center`. Komentář ř. 35: popisek pro čtečku se bere z ARB. Podle výskytu jména ve zdroji ho používá 5 z 9 případů modulu (č. 4.5, 4.6, 4.7, 4.8, 4.9).

<a id="symbol-651672e57da15166"></a>
#### `main`

**ID:** `SYMBOL-651672e57da15166` · **Umístění:** `43–168` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-682a91e59ba627fb"></a>
#### `main.@group:1`

**ID:** `SYMBOL-682a91e59ba627fb` · **Volání:** ř. 44 · **Umístění:** `44–100` · **Role:** registrační kořen

Skupina `A11Y01 — kontrast textových tokenů` registruje 4 případy (č. 4.1, 4.2, 4.3, 4.4).

<a id="symbol-52c7d3373b13e427"></a>
#### `main.@group:2`

**ID:** `SYMBOL-52c7d3373b13e427` · **Volání:** ř. 102 · **Umístění:** `102–167` · **Role:** registrační kořen

Na úrovni skupiny deklaruje konstanty `titulek` (`Test metrika`) a `popis` (`Popis metriky pro test.`). Skupina `A11Y02 — InfoButton: cíl klepnutí a popisek` registruje 5 případů (č. 4.5, 4.6, 4.7, 4.8, 4.9).

## Modul 5: `u14_e7_kontrast_2026_10_18_test.dart`

**Zdroj:** `mobile/test/core/theme/u14_e7_kontrast_2026_10_18_test.dart`

Modul hlídá kontrast U14 / E7 C (majitel 18. 10. 2026): kartu dávky (UX1), vybraný čip (UX2), barvu „vysoko“ a neutrální IOB (UX4) a modré info pruhy (UX6). Případy čtou téma [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) každé předvolby [`AccentPreset`](../mobile/vzhled-a-notifier.md#symbol-8811a56b9a432bc0), tokeny [`DT`](../mobile/tema-a-design-tokeny.md#symbol-ca074adae9f28f4d) a vykreslují [`BigGlucoseReadout`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-a97bde2554269f7f) a [`AppChip`](../mobile/sdilene-ovladace-a-radky.md#symbol-41b9edbf70c37b1d); jeden případ čte text produkčního souboru přehledu. Hlavička ř. 1–10 uvádí, že se mění jen barvy a styly (čísla, pořadí a rozpis dávky beze změny), a ř. 7–9 popisují stav před U14; je to tvrzení autora testu. Glykémie v `BigGlucoseReadout` je v mmol/l; dávky inzulinu (U) se zde nepočítají ani nezobrazují.

### Dohledatelné test cases

<a id="symbol-b516b99f6eb59ff4"></a>
#### 5.1 Karta dávky: text na `primaryContainer` má kontrast aspoň 4,5

**ID:** `SYMBOL-b516b99f6eb59ff4` · **Volání `test`:** ř. 35 · **Callback:** `35–43` · **Původní název:** `UX1 ${preset.id}: karta dávky — text na primaryContainer ≥ 4,5`

**Příprava:** Případ registrovaný v cyklu `main` přes `AccentPreset.values`; barevné schéma tématu předvolby a helper [`_k`](#symbol-dc888fbc6586be29).

**Požadovaný assert contract:** `primaryContainer` se liší od `primary`; kontrast `onPrimaryContainer`, `DT.text` i `DT.text2` vůči `primaryContainer` je nejméně 4,5 a kontrast `primary` vůči němu nejméně 3,0.

**Meze:** Kartu dávky test nevykresluje, ověřuje jen barvy schématu. Jedno ID pokrývá případy všech předvoleb. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_k`), vlastní CALC karta pro něj není.

<a id="symbol-0d91fa65b1cc9b9b"></a>
#### 5.2 Vybraný čip: text i ✓ na akcentu mají kontrast aspoň 4,5

**ID:** `SYMBOL-0d91fa65b1cc9b9b` · **Volání `test`:** ř. 45 · **Callback:** `45–59` · **Původní název:** `UX2 ${preset.id}: vybraný čip — text i ✓ na akcentu ≥ 4,5`

**Příprava:** Případ registrovaný v cyklu; `chipTheme` tématu předvolby, barva popisku vyřešená pro stav `selected` a bez stavu; helper [`_k`](#symbol-dc888fbc6586be29).

**Požadovaný assert contract:** Kontrast vybraného popisku i `checkmarkColor` vůči `selectedColor` je nejméně 4,5, `showCheckmark` je `true` a kontrast nevybraného popisku vůči `backgroundColor` je nejméně 4,5.

**Meze:** Jedno ID pokrývá případy všech předvoleb. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_k`), vlastní CALC karta pro něj není.

<a id="symbol-d9131942d8c6b5b8"></a>
#### 5.3 Info pruh (`tertiaryContainer`) má kontrast aspoň 4,5

**ID:** `SYMBOL-d9131942d8c6b5b8` · **Volání `test`:** ř. 61 · **Callback:** `61–67` · **Původní název:** `UX6 ${preset.id}: info pruh (tertiaryContainer) ≥ 4,5`

**Příprava:** Případ registrovaný v cyklu; schéma tématu předvolby a helper [`_k`](#symbol-dc888fbc6586be29).

**Požadovaný assert contract:** Kontrast `onTertiaryContainer`, `DT.text` i `Colors.white` vůči `tertiaryContainer` je nejméně 4,5.

**Meze:** Jedno ID pokrývá případy všech předvoleb. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_k`), vlastní CALC karta pro něj není.

<a id="symbol-5963d81c2222234b"></a>
#### 5.4 Tokeny info pruhu mají kontrast aspoň 4,5

**ID:** `SYMBOL-5963d81c2222234b` · **Volání `test`:** ř. 70 · **Callback:** `70–73` · **Původní název:** `UX6: tokeny info pruhu`

**Příprava:** Tokeny `DT.infoText`, `DT.infoLine` a `DT.infoBg`; helper [`_k`](#symbol-dc888fbc6586be29).

**Požadovaný assert contract:** Kontrast `infoText` i `infoLine` vůči `infoBg` je nejméně 4,5.

**Meze:** Hodnoty tokenů se nečtou. Vazba: kontrastní poměr WCAG je zde jen pomocný výpočet testu (helper `_k`), vlastní CALC karta pro něj není.

<a id="symbol-e429c006142e1716"></a>
#### 5.5 Barva „vysoko“ je žlutá, čitelná a odlišná od mědi

**ID:** `SYMBOL-e429c006142e1716` · **Volání `test`:** ř. 75 · **Callback:** `75–82` · **Původní název:** `UX4: „vysoko" = žlutá, čitelná a odlišná od mědi`

**Příprava:** Token `DT.gluHigh`, plochy `DT.bg`, `DT.surface`, `DT.surface2`, `DT.surface3` a `DT.accent`; helper [`_k`](#symbol-dc888fbc6586be29).

**Požadovaný assert contract:** `DT.gluHigh` je 0xFFF2D35B; kontrast vůči každé ploše je nejméně 4,5 a vůči `DT.accent` větší než 1,5.

**Meze:** Text důvodu (1,18 : 1) popisuje stav před opravou. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-c1f086737f435628"></a>
#### 5.6 IOB na přehledu je neutrální (bez mědi a bez zelené „v cíli“)

**ID:** `SYMBOL-c1f086737f435628` · **Volání `test`:** ř. 84 · **Callback:** `84–96` · **Zmrazený rozsah (historie):** `84–94` · **Původní název:** `UX4: IOB neutrálně (⛔ měď, ⛔ zelená „v cíli")`

**Příprava:** Přečte text `lib/presentation/pages/dashboard/dashboard_page.dart` (CRLF převedené na LF) a vezme blok od `Color _valueColor(BuildContext context) {` po první `}`.

**Požadovaný assert contract:** Blok neobsahuje `accent` ani `gluIn` a obsahuje `return context.gb.text;`; kontrast `DT.text` vůči `DT.surface` je nejméně 4,5.

**Meze:** Jen textová přítomnost zápisu; že blok patří k IOB, plyne z názvu a komentáře ř. 88–89, ne z kódu testu. IOB se nepočítá. Vazba: případ čte zdrojový text a jeden kontrast, výpočet IOB ani jeho CALC karta se nedotýká.

<a id="symbol-7d327722610b4ef6"></a>
#### 5.7 Hodnota nad cílem má ▲, hodnota v cíli ani stará ne

**ID:** `SYMBOL-7d327722610b4ef6` · **Volání `testWidgets`:** ř. 98 · **Callback:** `99–111` · **Zmrazený rozsah (historie):** `97–109` · **Původní název:** `UX4: hodnota nad cílem má ▲, v cíli ani stará ne`

**Příprava:** Lokální funkce [`main.@testWidgets:1.ukaz`](#symbol-7b18e40c862154a9) vykreslí [`BigGlucoseReadout`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-a97bde2554269f7f) s hodnotou 12,4 mmol/l, 6,0 mmol/l a 12,4 mmol/l s barvou `DT.text3`.

**Požadovaný assert contract:** Klíč `u14_readout_nad_cilem` je právě jednou pro 12,4 mmol/l bez barvy a chybí pro 6,0 mmol/l i pro 12,4 mmol/l s barvou `DT.text3`.

**Meze:** Že barva `DT.text3` znamená starou hodnotu, plyne jen z názvu; mez „nad cílem“ se v testu nečte. Vazba: [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation).

<a id="symbol-3342dfe99cbf9487"></a>
#### 5.8 `AppChip`: vybraný má ✓, nevybraný ne

**ID:** `SYMBOL-3342dfe99cbf9487` · **Volání `testWidgets`:** ř. 113 · **Callback:** `113–127` · **Zmrazený rozsah (historie):** `111–125` · **Původní název:** `UX2: AppChip — vybraný má ✓, nevybraný ne`

**Příprava:** Řádek s [`AppChip`](../mobile/sdilene-ovladace-a-radky.md#symbol-41b9edbf70c37b1d) `Inzulin` (`active: true`) a `Jídla`.

**Požadovaný assert contract:** Ikona `Icons.check` je na obrazovce právě jednou.

**Meze:** Ke kterému čipu ikona patří, se nekontroluje, jen počet. Vazba: výběr čipu je stav ovládacího prvku bez CALC karty.

### Vlastní pomocné definice a registrace

<a id="symbol-dc888fbc6586be29"></a>
#### `_k`

**ID:** `SYMBOL-dc888fbc6586be29` · **Umístění:** `22–28` · **Role:** pomocná definice

Kontrastní poměr WCAG barev `a` a `b`, (jas vyšší + 0,05) / (jas nižší + 0,05). Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6).

<a id="symbol-a69adb5ed78dd5fe"></a>
#### `main`

**ID:** `SYMBOL-a69adb5ed78dd5fe` · **Umístění:** `30–128` · **Zmrazený rozsah (historie):** `30–126` · **Role:** registrační kořen

Registrační kořen: v cyklu přes `AccentPreset.values` (ř. 31–68) vytvoří téma [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) s paletou předvolby a jeho schéma `cs` a registruje případy 5.1–5.3 pro každou předvolbu. Lokální `void main()` registruje 8 případů na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-7b18e40c862154a9"></a>
#### `main.@testWidgets:1.ukaz`

**ID:** `SYMBOL-7b18e40c862154a9` · **Umístění:** `100–104` · **Zmrazený rozsah (historie):** `98–102` · **Role:** lokální funkce případu · **Vlastník:** [`main.@testWidgets:1`](#symbol-7d327722610b4ef6)

Lokální funkce případu 5.7: vykreslí `MaterialApp` se `Scaffold` a [`BigGlucoseReadout`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-a97bde2554269f7f) se zadanou hodnotou (mmol/l) a volitelnou barvou. Případ ji volá na ř. 105–109.

## Modul 6: `dashboard_bloc_soubeh_2026_09_21c_test.dart`

**Zdroj:** `mobile/test/dashboard_bloc_soubeh_2026_09_21c_test.dart`

Modul deterministicky reprodukuje souběh testů [`DashboardBloc`](../mobile/dashboard-bloc.md#symbol-a27957f9dbb17ba4) z 21. 9. 2026 (B2-e, dávka c) a hlídá opravu harnessu v `dashboard_bloc_test.dart`. Hlavička ř. 1–64 (`///` před `library`) popisuje příčinu: nemockované předvolby šly na platformní kanál, chyba `MissingPluginException` se mezi error-zónami po sobě jdoucích testů nedoručila a druhý test čekal do vypršení. Jde o diagnózu autora testu, ne výsledek této reference. Druhá polovina (oprava) je v následujícím modulu. Konstanty `_prefsKanal` (kanál `plugins.flutter.io/shared_preferences`) a `_zpozdeniKanalu` (150 ms) nemají vlastní identitu. Atrapu nastavení dává sdílený helper `createMockUserSettingsService` z `mobile/test/helpers/mock_user_settings_service.dart` (jiná dávka, v tomto balíku nečtený); atrapu synchronizace dává [`createMockSyncService`](#symbol-e73e216b5ac0c25f) z modulu 10 této stránky.

### Dohledatelné test cases

<a id="symbol-17b537c3aac39cdc"></a>
#### 6.1 Reprodukce: bez mocku předvoleb a s pomalým kanálem druhý bloc nedojde do `loaded`

**ID:** `SYMBOL-17b537c3aac39cdc` · **Volání `test`:** ř. 233 · **Callback:** `236–245` · **Původní název:** `` 1. REPRODUKCE: bez mocku prefs + pomalý kanál ⇒ druhý bloc ⛔ NIKDY nedojde do `loaded` (chyba se mezi error-zónami ztratí) ``

**Příprava:** Lokální funkce [`main.pomalyKanalBezPluginu`](#symbol-48cec49674f5fe86) nastaví kanál, který po `_zpozdeniKanalu` vyhodí `MissingPluginException`; pak [`main.dvaBlocyZaSebou`](#symbol-08bbb6db68611316) spustí 2 blocy po sobě, každý ve vlastní error-zóně. Strop případu je 20 s.

**Požadovaný assert contract:** Výsledek `bDosel` je `false`.

**Meze:** Komentář důvodu ř. 242–244: když případ projde opačně, souběh zmizel upstream. Strop čekání druhého blocu je 2 s, ne „nikdy“ z názvu. Výsledek závisí na pořadí platformních zpráv testovacího prostředí. Vazba: souběh testovacího harnessu není výpočet; CALC karta pro něj není.

<a id="symbol-37b9c7ab98589c52"></a>
#### 6.2 Hlídač: `dashboard_bloc_test.dart` drží opravu harnessu

**ID:** `SYMBOL-37b9c7ab98589c52` · **Volání `test`:** ř. 247 · **Callback:** `247–271` · **Původní název:** `3. HLÍDAČ: dashboard_bloc_test.dart drží opravu harnessu`

**Příprava:** Přečte text `test/presentation/dashboard/dashboard_bloc_test.dart`.

**Požadovaný assert contract:** Tělo prvního `setUp(() {` až po první `});` obsahuje `SharedPreferences.setMockInitialValues(`; soubor neobsahuje `dio: Dio()`; úsek od prvního `tearDown(` po další `});` obsahuje `platformMessagesFinished`.

**Meze:** Jen textová přítomnost zápisu v jiném testovém souboru; ten se nespouští. Název uvádí pořadí 3 z hlavičky, ve zdroji jde o 2. případ. Vazba: souběh testovacího harnessu není výpočet; CALC karta pro něj není.

### Vlastní pomocné definice a registrace

<a id="symbol-fde060f54755b579"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-fde060f54755b579` · **Umístění:** `90` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ProfileRepository`. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-6775bb724c4d39da).

<a id="symbol-1d4845c68dfd3258"></a>
#### `MockMealEventRepository`

**ID:** `SYMBOL-1d4845c68dfd3258` · **Umístění:** `92` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `MealEventRepository`. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-6775bb724c4d39da).

<a id="symbol-9bb09c7e31fc60d0"></a>
#### `MockConnectivityService`

**ID:** `SYMBOL-9bb09c7e31fc60d0` · **Umístění:** `94` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ConnectivityService`. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-6775bb724c4d39da).

<a id="symbol-bebaeabe616b0329"></a>
#### `MockGlucoseReadingDao`

**ID:** `SYMBOL-bebaeabe616b0329` · **Umístění:** `96` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `GlucoseReadingDao`. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-6775bb724c4d39da).

<a id="symbol-77107013d62196d6"></a>
#### `MockInsulinDoseDao`

**ID:** `SYMBOL-77107013d62196d6` · **Umístění:** `98` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `InsulinDoseDao`. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-6775bb724c4d39da).

<a id="symbol-d9b74e68e756b122"></a>
#### `_offlineDio`

**ID:** `SYMBOL-d9b74e68e756b122` · **Umístění:** `107–120` · **Role:** pomocná definice

Doc komentář ř. 107, deklarace na ř. 108: `Dio` bez sítě; interceptor jakýkoli požadavek hned odmítne odpovědí 404. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-6775bb724c4d39da).

<a id="symbol-eeabd74ddedf410a"></a>
#### `vErrorZone`

**ID:** `SYMBOL-eeabd74ddedf410a` · **Umístění:** `122–136` · **Role:** pomocná definice

Doc komentář ř. 122–123, deklarace na ř. 124: spustí zadané tělo v `runZonedGuarded` (vlastní error-zóna jako `blocTest`) a vrátí budoucnost, která se dokončí po těle, nebo chybou zachycenou zónou. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.dvaBlocyZaSebou`](#symbol-08bbb6db68611316).

<a id="symbol-918060e46c221975"></a>
#### `main`

**ID:** `SYMBOL-918060e46c221975` · **Umístění:** `138–272` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a vezme výchozí `messenger` testovací vazby. Lokální `void main()` registruje `tearDown` a 2 případy na nejvyšší úrovni a definuje lokální funkce [`main.pomalyKanalBezPluginu`](#symbol-48cec49674f5fe86), [`main.vytvorBloc`](#symbol-6775bb724c4d39da), [`main.startAWait`](#symbol-96684be21ab4d060), [`main.dvaBlocyZaSebou`](#symbol-08bbb6db68611316); volajícím je testovací framework.

<a id="symbol-48cec49674f5fe86"></a>
#### `main.pomalyKanalBezPluginu`

**ID:** `SYMBOL-48cec49674f5fe86` · **Umístění:** `147–153` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-918060e46c221975)

Lokální funkce `main` (doc komentář ř. 143–146): vynuluje statický stav `SharedPreferences` a na kanál `_prefsKanal` nastaví obsluhu, která počká `_zpozdeniKanalu` a vyhodí `MissingPluginException`. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 6.1).

<a id="symbol-6775bb724c4d39da"></a>
#### `main.vytvorBloc`

**ID:** `SYMBOL-6775bb724c4d39da` · **Umístění:** `155–189` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-918060e46c221975)

Lokální funkce `main`: vytvoří atrapy DAO, repozitářů a připojení, nastaví stuby (vnořené closure níže) a vrátí [`DashboardBloc`](../mobile/dashboard-bloc.md#symbol-a27957f9dbb17ba4) s atrapou synchronizace z [`createMockSyncService`](#symbol-e73e216b5ac0c25f), `LibreLinkUpService` a `dio` z [`_offlineDio`](#symbol-d9b74e68e756b122) a sdílenou atrapou nastavení. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.dvaBlocyZaSebou`](#symbol-08bbb6db68611316).

<a id="symbol-96684be21ab4d060"></a>
#### `main.startAWait`

**ID:** `SYMBOL-96684be21ab4d060` · **Umístění:** `192–198` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-918060e46c221975)

Lokální funkce `main` (doc komentář ř. 191): nejdřív se přihlásí k proudu stavů blocu na první stav `loaded` se stropem, pak přidá `DashboardStarted` a vrátí budoucnost odběru. Podle výskytu jména ve zdroji ho žádný z 2 případů modulu nepoužívá přímo; používá ho helper [`main.dvaBlocyZaSebou`](#symbol-08bbb6db68611316).

<a id="symbol-08bbb6db68611316"></a>
#### `main.dvaBlocyZaSebou`

**ID:** `SYMBOL-08bbb6db68611316` · **Umístění:** `203–222` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-918060e46c221975)

Lokální funkce `main` (doc komentář ř. 200–202): v první error-zóně ([`vErrorZone`](#symbol-eeabd74ddedf410a)) vytvoří bloc A ([`main.vytvorBloc`](#symbol-6775bb724c4d39da)), počká na `loaded` přes [`main.startAWait`](#symbol-96684be21ab4d060) se stropem 5 s a zavře ho; ve druhé zóně počká na bloc B se stropem 2 s a při `TimeoutException` vrátí `false`, jinak `true`; bloc B vždy zavře. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 6.1).

<a id="symbol-5177a100bc53e922"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-5177a100bc53e922` · **Volání:** ř. 224 · **Umístění:** `224–231` · **Role:** registrační kořen

Po každém případu zruší obsluhu kanálu `_prefsKanal` a počká na `platformMessagesFinished` nejvýš 3 s; chybu čekání spolkne.

## Modul 7: `dashboard_bloc_soubeh_oprava_2026_09_21c_test.dart`

**Zdroj:** `mobile/test/dashboard_bloc_soubeh_oprava_2026_09_21c_test.dart`

Druhá polovina předchozího modulu: oprava harnessu souběh ruší. Hlavička ř. 1–25 (`///` před `library`) vysvětluje samostatný soubor: jakmile se v izolátu zavolá `SharedPreferences.setMockInitialValues`, kanál předvoleb se obejde a reprodukce ze stejného izolátu by už nešla. Atrapy, `Dio` bez sítě a lokální funkce jsou kopií předchozího modulu; konstanty `_prefsKanal` a `_zpozdeniKanalu` (150 ms) nemají vlastní identitu. Atrapu nastavení dává sdílený helper `createMockUserSettingsService` z `mobile/test/helpers/mock_user_settings_service.dart` (jiná dávka, nečtený), atrapu synchronizace sdílený mock [`createMockSyncService`](#symbol-e73e216b5ac0c25f) (poslední modul stránky).

### Dohledatelné test cases

<a id="symbol-d5bb68514450e8ab"></a>
#### 7.1 Oprava: s `setMockInitialValues({})` druhý bloc dojde do `loaded`

**ID:** `SYMBOL-d5bb68514450e8ab` · **Volání `test`:** ř. 149 · **Callback:** `152–181` · **Původní název:** `` OPRAVA: s `setMockInitialValues({})` druhý bloc dojde do `loaded` hned — bez kanálu není chyba, která by se mezi error-zónami mohla ztratit ``

**Příprava:** Na kanál `_prefsKanal` nastaví obsluhu, která po `_zpozdeniKanalu` vyhodí `MissingPluginException`, a pak `SharedPreferences.setMockInitialValues` s prázdnou mapou. V první error-zóně ([`vErrorZone`](#symbol-62270a2cf1c08ed5)) vytvoří bloc A ([`main.vytvorBloc`](#symbol-f3d0861315fc602c)), počká na `loaded` přes [`main.startAWait`](#symbol-94d3501b8acc4c1d) se stropem 5 s a zavře ho; ve druhé zóně totéž s blocem B se stropem 2 s. Strop případu je 20 s.

**Požadovaný assert contract:** Výsledek `bDosel` je `true`.

**Meze:** Že obsluha kanálu nebyla volána, se nekontroluje; dokládá se jen doběhnutí blocu B. „Hned“ z názvu znamená do 2 s. Vazba: souběh testovacího harnessu není výpočet; CALC karta pro něj není.

### Vlastní pomocné definice a registrace

<a id="symbol-f790184dba8f01dc"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-f790184dba8f01dc` · **Umístění:** `50` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ProfileRepository`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-f3d0861315fc602c).

<a id="symbol-545c5b69a5770ea2"></a>
#### `MockMealEventRepository`

**ID:** `SYMBOL-545c5b69a5770ea2` · **Umístění:** `52` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `MealEventRepository`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-f3d0861315fc602c).

<a id="symbol-6db0a7f4a9fff7d3"></a>
#### `MockConnectivityService`

**ID:** `SYMBOL-6db0a7f4a9fff7d3` · **Umístění:** `54` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ConnectivityService`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-f3d0861315fc602c).

<a id="symbol-247cadc56b6704fe"></a>
#### `MockGlucoseReadingDao`

**ID:** `SYMBOL-247cadc56b6704fe` · **Umístění:** `56` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `GlucoseReadingDao`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-f3d0861315fc602c).

<a id="symbol-e427d70ed43f99a5"></a>
#### `MockInsulinDoseDao`

**ID:** `SYMBOL-e427d70ed43f99a5` · **Umístění:** `58` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `InsulinDoseDao`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-f3d0861315fc602c).

<a id="symbol-883a318d8aa0ca8f"></a>
#### `_offlineDio`

**ID:** `SYMBOL-883a318d8aa0ca8f` · **Umístění:** `63–75` · **Role:** pomocná definice

`Dio` bez sítě; interceptor jakýkoli požadavek hned odmítne odpovědí 404. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho helper [`main.vytvorBloc`](#symbol-f3d0861315fc602c).

<a id="symbol-62270a2cf1c08ed5"></a>
#### `vErrorZone`

**ID:** `SYMBOL-62270a2cf1c08ed5` · **Umístění:** `77–90` · **Role:** pomocná definice

Doc komentář ř. 77, deklarace na ř. 78: spustí zadané tělo v `runZonedGuarded` (vlastní error-zóna jako `blocTest`) a vrátí budoucnost, která se dokončí po těle, nebo chybou zachycenou zónou. Podle výskytu jména ve zdroji ho používá jediný případ modulu.

<a id="symbol-776cbbfc426cd684"></a>
#### `main`

**ID:** `SYMBOL-776cbbfc426cd684` · **Umístění:** `92–182` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a vezme výchozí `messenger` testovací vazby. Lokální `void main()` registruje `tearDown` a 1 případ na nejvyšší úrovni a definuje lokální funkce [`main.vytvorBloc`](#symbol-f3d0861315fc602c), [`main.startAWait`](#symbol-94d3501b8acc4c1d); volajícím je testovací framework.

<a id="symbol-f3d0861315fc602c"></a>
#### `main.vytvorBloc`

**ID:** `SYMBOL-f3d0861315fc602c` · **Umístění:** `97–131` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-776cbbfc426cd684)

Lokální funkce `main`: vytvoří atrapy DAO, repozitářů a připojení, nastaví stuby (vnořené closure níže) a vrátí [`DashboardBloc`](../mobile/dashboard-bloc.md#symbol-a27957f9dbb17ba4) s atrapou synchronizace z [`createMockSyncService`](#symbol-e73e216b5ac0c25f), `LibreLinkUpService` a `dio` z [`_offlineDio`](#symbol-883a318d8aa0ca8f) a sdílenou atrapou nastavení. Podle výskytu jména ve zdroji ho používá jediný případ modulu.

<a id="symbol-94d3501b8acc4c1d"></a>
#### `main.startAWait`

**ID:** `SYMBOL-94d3501b8acc4c1d` · **Umístění:** `133–139` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-776cbbfc426cd684)

Lokální funkce `main`: nejdřív se přihlásí k proudu stavů blocu na první stav `loaded` se stropem, pak přidá `DashboardStarted` a vrátí budoucnost odběru. Podle výskytu jména ve zdroji ho používá jediný případ modulu.

<a id="symbol-fe528662e8fedf69"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-fe528662e8fedf69` · **Volání:** ř. 141 · **Umístění:** `141–147` · **Role:** registrační kořen

Po každém případu zruší obsluhu kanálu `_prefsKanal` a počká na `platformMessagesFinished` nejvýš 3 s; chybu čekání spolkne.

## Modul 8: `fotka_katalogu_sync_2026_09_23_test.dart`

**Zdroj:** `mobile/test/fotka_katalogu_sync_2026_09_23_test.dart`

Modul hlídá synchronizaci fotek položek katalogu jídel (23. 9. 2026) přes [`MealCatalogPhotoSyncService`](../mobile/fotografie.md#symbol-23fcb6e6fe13725b) napojenou na [`SyncService`](../mobile/synchronizacni-sluzba.md#symbol-0b58f76847110b97) ([`SyncService.sync`](../mobile/synchronizacni-sluzba.md#symbol-ffcfa612858b1ba9)). Server nahrazuje atrapa [`MockDio`](#symbol-669ea925c54faaaa) nastavená lokální funkcí [`main.setupDio`](#symbol-c94abb4662633e71): `GET` katalogu vrací data podle mapy `getResponses`, `GET`, `POST` a `DELETE` na cestě fotky `/api/v1/meals/{id}/photo` se počítají do map `photoGets`, `photoPosts` a `photoDeletes` a chybu uploadu nebo stažení řídí proměnné `photoUploadError` a `photoDownloadError`. Telefon (databáze v paměti, fotky v dočasné složce, fronta v paměti) vytváří [`main.novyTelefon`](#symbol-166139a703e724df). Hlavička ř. 1–33 jmenuje body A–H; idempotenci stažení řadí k bodu F, ve zdroji je případem skupiny A (případ 8.2). Konstanta `kWebpBytes` (minimální hlavička WebP, ř. 64–68) nemá vlastní identitu. Atrapu nastavení dává sdílený helper `createMockUserSettingsService` z `mobile/test/helpers/mock_user_settings_service.dart` (jiná dávka, nečtený).

### Dohledatelné test cases

<a id="symbol-21ad7b86b55bda93"></a>
#### 8.1 Telefon 1 fotku nahraje, nový telefon ji po přihlášení stáhne

**ID:** `SYMBOL-21ad7b86b55bda93` · **Volání `test`:** ř. 294 · **Callback:** `294–336` · **Skupina:** [`main.@group:1`](#symbol-94a1fce2fccfebbd) · **Původní název:** `telefon 1 nahraje, nový telefon stáhne`

**Příprava:** Jídlo `Svíčková` s fotkou z [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8) a `sync()`; pak `clearAll`, zavření databáze, nový telefon z [`main.novyTelefon`](#symbol-166139a703e724df) a vynulované `photoPosts`. Server přes [`main.serverKatalog`](#symbol-dc40e197426f6dcf) hlásí jídlo s `photo_path`.

**Požadovaný assert contract:** Po 1. `sync()` má jídlo `serverId`, `photoPosts` pro něj je 1 a fronta uploadů je prázdná. Nový telefon nemá lokální fotku. Po 2. `sync()` je položka v databázi, `photoGets` je 1, lokální fotka existuje a má bajty `kWebpBytes` a `photoPosts` pro `serverId` je `null`.

**Meze:** Odhlášení je jen simulace z testu (komentář ř. 305–306); skutečné `FoodPhotoService` ani `wipeAllHealthData` se nevolají. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-c5ee15e396c8e33f"></a>
#### 8.2 Už stažená fotka se znovu nestahuje

**ID:** `SYMBOL-c5ee15e396c8e33f` · **Volání `test`:** ř. 338 · **Callback:** `338–351` · **Skupina:** [`main.@group:1`](#symbol-94a1fce2fccfebbd) · **Původní název:** `už stažená fotka se ⛔ nestahuje znovu (idempotence)`

**Příprava:** Server přes [`main.serverKatalog`](#symbol-dc40e197426f6dcf) hlásí jídlo 600 s `photo_path`; `sync()` opakovaně za sebou (ř. 347–349).

**Požadovaný assert contract:** `photoGets` pro 600 je 1.

**Meze:** Hlavička řadí idempotenci k bodu F; zde je ve skupině A. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-2575866199625731"></a>
#### 8.3 Jídlo bez `photo_path` nevede na `GET` fotky

**ID:** `SYMBOL-2575866199625731` · **Volání `test`:** ř. 353 · **Callback:** `353–360` · **Skupina:** [`main.@group:1`](#symbol-94a1fce2fccfebbd) · **Původní název:** `jídlo bez photo_path ⇒ žádný GET fotky`

**Příprava:** Server přes [`main.serverKatalog`](#symbol-dc40e197426f6dcf) hlásí jídlo 601 bez `photo_path`; `sync()`.

**Požadovaný assert contract:** `photoGets` je prázdná a jídlo 601 je v databázi.

**Meze:** Jiné podoby chybějící cesty (prázdný řetězec, `null`) se nezkoušejí. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-8c80a840d81802b6"></a>
#### 8.4 Chyba 500 při uploadu neshodí sync a fotka čeká na opakování

**ID:** `SYMBOL-8c80a840d81802b6` · **Volání `test`:** ř. 364 · **Callback:** `364–384` · **Skupina:** [`main.@group:2`](#symbol-5ae466767e93ac46) · **Původní název:** `500 ⇒ jídlo má serverId, sync doběhl, fotka čeká (retry)`

**Příprava:** Jídlo `Rizoto` s fotkou z [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8); `photoUploadError` = 500; `sync()`, pak `photoUploadError` = `null` a další `sync()`.

**Požadovaný assert contract:** První výsledek má `error` `null`, jídlo má `serverId`, `photoPosts` je 1, jídlo je ve frontě uploadů a lokální soubor fotky existuje. Po 2. `sync()` je `photoPosts` 2 a fronta je prázdná.

**Meze:** Prodleva opakování se nezkouší; opakuje se při dalším `sync()`. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-9fe9e527928963b1"></a>
#### 8.5 Chyba 415 (poškozený obrázek) odstraní fotku z fronty, jídlo i fotka zůstanou

**ID:** `SYMBOL-9fe9e527928963b1` · **Volání `test`:** ř. 386 · **Callback:** `387–405` · **Skupina:** [`main.@group:2`](#symbol-5ae466767e93ac46) · **Původní název:** `415 (poškozený obrázek) ⇒ z fronty pryč, jídlo i fotka zůstávají`

**Příprava:** Jídlo `Kaše` s fotkou z [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8); `photoUploadError` = 415; `sync()` a pak další `sync()`.

**Požadovaný assert contract:** Výsledek má `error` `null`; jídlo existuje, je aktivní a má `serverId`; fronta uploadů je prázdná a lokální soubor existuje. Po 2. `sync()` je `photoPosts` stále 1.

**Meze:** Jiné trvalé kódy chyb se nezkoušejí. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-95fc6db25b0952e1"></a>
#### 8.6 Výjimka mimo Dio při uploadu sync neshodí

**ID:** `SYMBOL-95fc6db25b0952e1` · **Volání `test`:** ř. 407 · **Callback:** `407–425` · **Skupina:** [`main.@group:2`](#symbol-5ae466767e93ac46) · **Původní název:** `upload vyhodí NE-Dio výjimku ⇒ sync přesto doběhne`

**Příprava:** Jídlo `Polévka` s fotkou z [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8); stub `POST` v případu: na cestě fotky vyhodí `StateError`, jinak vrátí 201 s `id` 900.

**Požadovaný assert contract:** Výsledek `sync()` má `error` `null`, jídlo má `serverId` 900 a zůstává ve frontě uploadů.

**Meze:** Text chyby se nekontroluje. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-2045347476cba62a"></a>
#### 8.7 Offline se nic neposílá a záměr čeká; po připojení se fotka nahraje

**ID:** `SYMBOL-2045347476cba62a` · **Volání `test`:** ř. 429 · **Callback:** `429–449` · **Skupina:** [`main.@group:3`](#symbol-c30580fcb9c9c175) · **Původní název:** `offline: nic se neposílá, záměr čeká; online: nahraje se`

**Příprava:** Stub `isOnline` = `false`; jídlo `Palačinky` s fotkou z [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8); `sync()`; pak `isOnline` = `true` a další `sync()`.

**Požadovaný assert contract:** Offline výsledek má `error` `offline`, `photoPosts` je prázdná, fronta má pod jídlem cestu fotky a jídlo je v databázi. Online má jídlo `serverId`, `photoPosts` je 1 a fronta je prázdná.

**Meze:** Událost změny připojení se nesimuluje; online sync se volá ručně. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-aa1b4edcfc7de6e3"></a>
#### 8.8 Fotka jídla bez `serverId`, jehož push selže, zůstane ve frontě

**ID:** `SYMBOL-aa1b4edcfc7de6e3` · **Volání `test`:** ř. 453 · **Callback:** `454–468` · **Skupina:** [`main.@group:4`](#symbol-57788eb5a8487b9f) · **Původní název:** `jídlo bez serverId, jehož push selže ⇒ fotka zůstává ve frontě`

**Příprava:** Jídlo `Knedlík` s fotkou z [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8); stub `POST` v případu vyhodí `DioException` typu `connectionTimeout`; `sync()`.

**Požadovaný assert contract:** Jídlo nemá `serverId`, `photoPosts` je prázdná a jídlo je ve frontě uploadů.

**Meze:** Výsledek `sync()` se nekontroluje. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-d7b3d80900b3f9f4"></a>
#### 8.9 `processPending` bez `serverId` nic nenahraje, po doplnění `serverId` ano

**ID:** `SYMBOL-d7b3d80900b3f9f4` · **Volání `test`:** ř. 470 · **Callback:** `471–483` · **Skupina:** [`main.@group:4`](#symbol-57788eb5a8487b9f) · **Původní název:** `processPending sám: bez serverId ⇒ nic, po serverId ⇒ upload`

**Příprava:** Jídlo `Buchty` s fotkou z [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8); `processPending` nad `db.mealDao`; pak `updateByLocalId` se `serverId` 321 a znovu `processPending`.

**Požadovaný assert contract:** První volání vrátí 0 a `photoPosts` je prázdná; druhé vrátí 1, `photoPosts` pro 321 je 1 a fronta je prázdná.

**Meze:** Sync jídla se zde nevolá; `serverId` se zapisuje přímo. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-0a1f22e8162f78f6"></a>
#### 8.10 Když `GET` fotky spadne, jídlo se přesto vloží

**ID:** `SYMBOL-0a1f22e8162f78f6` · **Volání `test`:** ř. 487 · **Callback:** `487–510` · **Skupina:** [`main.@group:5`](#symbol-077a06544c36944c) · **Původní název:** `GET fotky spadne ⇒ jídlo se přesto vloží`

**Příprava:** `photoDownloadError` = 503; server přes [`main.serverKatalog`](#symbol-dc40e197426f6dcf) hlásí jídlo 700 `Špagety` s `photo_path`; `sync()`; pak `photoDownloadError` = `null` a další `sync()`.

**Požadovaný assert contract:** Výsledek má `error` `null`, jídlo 700 je v databázi se jménem `Špagety` a nemá lokální fotku; po dalším `sync()` lokální fotku má.

**Meze:** Jiné kódy chyb stažení se nezkoušejí. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-5c2fec486df72d3c"></a>
#### 8.11 Čekající `DELETE` fotky zabrání jejímu stažení zpět

**ID:** `SYMBOL-5c2fec486df72d3c` · **Volání `test`:** ř. 514 · **Callback:** `514–558` · **Skupina:** [`main.@group:6`](#symbol-0c3ffdc73903bda0) · **Původní název:** `DELETE odejde a pull fotku mezitím ⛔ nestáhne zpět`

**Příprava:** Jídlo `Bramborák` se `serverId` 800 vložené přímo; `registerPendingDelete`; server přes [`main.serverKatalog`](#symbol-dc40e197426f6dcf) hlásí jídlo 800 s `photo_path`; stub `DELETE` v případu vyhodí `DioException` `connectionTimeout`; `sync()`. Pak nové stuby přes [`main.setupDio`](#symbol-c94abb4662633e71), nová služba fotek nad touž frontou a `processPending`.

**Požadovaný assert contract:** Po `sync()` je jídlo ve frontě mazání, `photoGets` pro 800 je `null` a lokální fotka chybí. `processPending` vrátí 0, `photoDeletes` pro 800 je 1 a fronta mazání je prázdná.

**Meze:** Návratová hodnota 0 při úspěšném `DELETE` se nevysvětluje; kontroluje se jen. Komentář ř. 524 předpokládá, že `FoodPhotoService.removePhoto` už proběhlo; to se nevolá. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-12bd52496a3944e2"></a>
#### 8.12 Nová fotka ruší čekající mazání a naopak

**ID:** `SYMBOL-12bd52496a3944e2` · **Volání `test`:** ř. 560 · **Callback:** `560–568` · **Skupina:** [`main.@group:6`](#symbol-0c3ffdc73903bda0) · **Původní název:** `nová fotka ruší čekající mazání a naopak`

**Příprava:** Pro místní jídlo 5: `registerPendingDelete`, `registerPendingUpload` s cestou `/x.jpg` a znovu `registerPendingDelete`.

**Požadovaný assert contract:** Po uploadu je fronta mazání prázdná a fronta uploadů má `/x.jpg`; po dalším mazání je fronta uploadů prázdná a fronta mazání je `{5}`.

**Meze:** Jídlo v databázi se nevytváří; pracuje se jen s frontou. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-b791f48184dfacde"></a>
#### 8.13 Lokální fotka bez záznamu ve frontě se jednou nahraje

**ID:** `SYMBOL-b791f48184dfacde` · **Volání `test`:** ř. 572 · **Callback:** `573–594` · **Skupina:** [`main.@group:7`](#symbol-8b3a5e19c9f7f003) · **Původní název:** `lokální fotka bez záznamu ve frontě se jednorázově nahraje`

**Příprava:** Jídlo `Lečo` se `serverId` 850 vložené přímo; soubor fotky v dočasné složce zapsaný do `files.paths` bez fronty.

**Požadovaný assert contract:** Fronta uploadů je předem prázdná; první `processPending` vrátí 1 a `photoPosts` pro 850 je 1; druhé vrátí 0 a `photoPosts` zůstane 1.

**Meze:** Komentář ř. 591 připisuje druhý výsledek příznaku backfillu; příznak se přímo nečte. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

<a id="symbol-c569da4c9108f21b"></a>
#### 8.14 `clearAll` vyprázdní fronty

**ID:** `SYMBOL-c569da4c9108f21b` · **Volání `test`:** ř. 598 · **Callback:** `598–604` · **Skupina:** [`main.@group:8`](#symbol-3980b3550be2bf14) · **Původní název:** `clearAll vyprázdní fronty`

**Příprava:** `registerPendingUpload` pro jídlo 1 s `/a.jpg`, `registerPendingDelete` pro jídlo 2; `clearAll`.

**Požadovaný assert contract:** Fronta uploadů i fronta mazání jsou prázdné.

**Meze:** Mazání lokálních fotek při odhlášení se zde nekontroluje. Vazba: synchronizace fotek katalogu je přenos souborů a fronta, ne výpočet; CALC karta pro ni není.

### Vlastní pomocné definice a registrace

<a id="symbol-669ea925c54faaaa"></a>
#### `MockDio`

**ID:** `SYMBOL-669ea925c54faaaa` · **Umístění:** `57` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `Dio`. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používají ho helper [`main.setupDio`](#symbol-c94abb4662633e71), registrace [`main`](#symbol-1dc202e6ff6bcb6b).

<a id="symbol-7b87a8fe87c3ef2a"></a>
#### `MockConnectivityService`

**ID:** `SYMBOL-7b87a8fe87c3ef2a` · **Umístění:** `59` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ConnectivityService`. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používají ho helper [`main.setupDio`](#symbol-c94abb4662633e71), registrace [`main`](#symbol-1dc202e6ff6bcb6b).

<a id="symbol-4c8ae7412f574f69"></a>
#### `FakeRequestOptions`

**ID:** `SYMBOL-4c8ae7412f574f69` · **Umístění:** `61` · **Role:** atrapa nebo třída na oko

`Fake` implementující `RequestOptions`, záložní hodnota pro `any()`. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUpAll:1`](#symbol-eda0aa4ac6427917).

<a id="symbol-1dc202e6ff6bcb6b"></a>
#### `main`

**ID:** `SYMBOL-1dc202e6ff6bcb6b` · **Umístění:** `70–606` · **Role:** registrační kořen

Registrační kořen: vypne varování driftu o více databázích, deklaruje `late` proměnné testu (databáze, atrapy, dočasná složka, fronta, soubory, služba fotek, `SyncService`, mapy odpovědí a počítadel) a regulární výraz cesty fotky `photoPathRe`. Lokální `void main()` registruje `setUpAll`, `setUp`, `tearDown` a 8 skupin a definuje lokální funkce [`main.httpError`](#symbol-cbb419fa4f8233e2), [`main.setupDio`](#symbol-c94abb4662633e71), [`main.novyTelefon`](#symbol-166139a703e724df), [`main.jidloSFotkou`](#symbol-cddad3ba70b072f8), [`main.serverKatalog`](#symbol-dc40e197426f6dcf); volajícím je testovací framework.

<a id="symbol-eda0aa4ac6427917"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-eda0aa4ac6427917` · **Volání:** ř. 103 · **Umístění:** `103–106` · **Role:** registrační kořen

Jednou před případy zaregistruje záložní hodnoty `FakeRequestOptions` a `Options` pro `any()`.

<a id="symbol-cbb419fa4f8233e2"></a>
#### `main.httpError`

**ID:** `SYMBOL-cbb419fa4f8233e2` · **Umístění:** `108–116` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-1dc202e6ff6bcb6b)

Lokální funkce `main`: vytvoří `DioException` typu `badResponse` s odpovědí se zadaným stavem a tělem `{error, status_code}`. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používá ho helper [`main.setupDio`](#symbol-c94abb4662633e71).

<a id="symbol-c94abb4662633e71"></a>
#### `main.setupDio`

**ID:** `SYMBOL-c94abb4662633e71` · **Umístění:** `118–221` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-1dc202e6ff6bcb6b)

Lokální funkce `main`: vytvoří [`MockDio`](#symbol-669ea925c54faaaa) a atrapu připojení (online), vynuluje `getResponses`, počítadla a chyby a nastaví stuby `GET` katalogu přes lokální funkci [`main.setupDio.fakeGet`](#symbol-d0aa58adee066e83), `GET` fotky, `POST` a `DELETE`. Na `POST` cesty fotky zvýší `photoPosts` a při `photoUploadError` vyhodí chybu z [`main.httpError`](#symbol-cbb419fa4f8233e2), jinak vrátí 200 s `photo_path`; na `POST` jiné cesty než fotky a katalogu vrací 200 s prázdným tělem; na `POST` katalogu zvýší `nextServerId` (začíná na 500) a vrátí ho jako nové `id`. Komentář ř. 150–151 popisuje párování `options` (NEW-MOB-01). Podle výskytu jména ve zdroji ho používá 1 z 14 případů modulu (č. 8.11); dále registrace [`main.@setUp:1`](#symbol-6253f40e7e96ffe1).

<a id="symbol-d0aa58adee066e83"></a>
#### `main.setupDio.fakeGet`

**ID:** `SYMBOL-d0aa58adee066e83` · **Umístění:** `132–142` · **Role:** lokální funkce helperu · **Vlastník:** [`main.setupDio`](#symbol-c94abb4662633e71)

Lokální funkce `setupDio`: z volání vezme cestu a `queryParameters` a vrátí odpověď 200 s daty z obsluhy `getResponses` pro tuto cestu, jinak s prázdným seznamem. Předává se jako odkaz do `thenAnswer` na ř. 144 a ř. 147.

<a id="symbol-166139a703e724df"></a>
#### `main.novyTelefon`

**ID:** `SYMBOL-166139a703e724df` · **Umístění:** `224–253` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-1dc202e6ff6bcb6b)

Lokální funkce `main` (doc komentář ř. 223): vytvoří databázi v paměti, frontu a soubory fotek v paměti nad dočasnou složkou, službu [`MealCatalogPhotoSyncService`](../mobile/fotografie.md#symbol-23fcb6e6fe13725b), sdílenou atrapu nastavení a `SyncService` se skutečnými DAO a `MealRestoreDecisionService`. Podle výskytu jména ve zdroji ho používá 1 z 14 případů modulu (č. 8.1); dále registrace [`main.@setUp:1`](#symbol-6253f40e7e96ffe1).

<a id="symbol-6253f40e7e96ffe1"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-6253f40e7e96ffe1` · **Volání:** ř. 255 · **Umístění:** `255–259` · **Role:** registrační kořen

Před každým případem vytvoří dočasnou složku `gb_catalog_photo_` a zavolá [`main.setupDio`](#symbol-c94abb4662633e71) a [`main.novyTelefon`](#symbol-166139a703e724df).

<a id="symbol-c3590ec9f30998a6"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-c3590ec9f30998a6` · **Volání:** ř. 261 · **Umístění:** `261–265` · **Role:** registrační kořen

Po každém případu uvolní `SyncService`, zavře databázi a smaže dočasnou složku.

<a id="symbol-cddad3ba70b072f8"></a>
#### `main.jidloSFotkou`

**ID:** `SYMBOL-cddad3ba70b072f8` · **Umístění:** `269–283` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-1dc202e6ff6bcb6b)

Lokální funkce `main` (doc komentář ř. 267–268): vloží jídlo se zadaným názvem bez `serverId`, zapíše malý soubor fotky do dočasné složky, uloží cestu do `files.paths`, zaregistruje upload a vrátí místní ID a cestu. Podle výskytu jména ve zdroji ho používá 7 z 14 případů modulu (č. 8.1, 8.4, 8.5, 8.6, 8.7, 8.8, 8.9).

<a id="symbol-dc40e197426f6dcf"></a>
#### `main.serverKatalog`

**ID:** `SYMBOL-dc40e197426f6dcf` · **Umístění:** `286–291` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-1dc202e6ff6bcb6b)

Lokální funkce `main` (doc komentář ř. 285): nastaví odpověď `GET` katalogu jídel na `items` se zadanými položkami a `total`. Podle výskytu jména ve zdroji ho používá 5 z 14 případů modulu (č. 8.1, 8.2, 8.3, 8.10, 8.11).

<a id="symbol-94a1fce2fccfebbd"></a>
#### `main.@group:1`

**ID:** `SYMBOL-94a1fce2fccfebbd` · **Volání:** ř. 293 · **Umístění:** `293–361` · **Role:** registrační kořen

Skupina `A. Fotka přežije odhlášení/přihlášení` registruje 3 případy (č. 8.1, 8.2, 8.3).

<a id="symbol-5ae466767e93ac46"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5ae466767e93ac46` · **Volání:** ř. 363 · **Umístění:** `363–426` · **Role:** registrační kořen

Skupina `B. Selhání uploadu ⛔ neshodí sync` registruje 3 případy (č. 8.4, 8.5, 8.6).

<a id="symbol-c30580fcb9c9c175"></a>
#### `main.@group:3`

**ID:** `SYMBOL-c30580fcb9c9c175` · **Volání:** ř. 428 · **Umístění:** `428–450` · **Role:** registrační kořen

Skupina `C. Offline ⇒ fronta` registruje 1 případ (č. 8.7).

<a id="symbol-57788eb5a8487b9f"></a>
#### `main.@group:4`

**ID:** `SYMBOL-57788eb5a8487b9f` · **Volání:** ř. 452 · **Umístění:** `452–484` · **Role:** registrační kořen

Skupina `D. Fotka čeká na serverId` registruje 2 případy (č. 8.8, 8.9).

<a id="symbol-077a06544c36944c"></a>
#### `main.@group:5`

**ID:** `SYMBOL-077a06544c36944c` · **Volání:** ř. 486 · **Umístění:** `486–511` · **Role:** registrační kořen

Skupina `E. Selhání stažení ⛔ neztratí položku` registruje 1 případ (č. 8.10).

<a id="symbol-0c3ffdc73903bda0"></a>
#### `main.@group:6`

**ID:** `SYMBOL-0c3ffdc73903bda0` · **Volání:** ř. 513 · **Umístění:** `513–569` · **Role:** registrační kořen

Skupina `F. Odebrání fotky` registruje 2 případy (č. 8.11, 8.12).

<a id="symbol-8b3a5e19c9f7f003"></a>
#### `main.@group:7`

**ID:** `SYMBOL-8b3a5e19c9f7f003` · **Volání:** ř. 571 · **Umístění:** `571–595` · **Role:** registrační kořen

Skupina `G. Backfill fotek z dob před sync` registruje 1 případ (č. 8.13).

<a id="symbol-3980b3550be2bf14"></a>
#### `main.@group:8`

**ID:** `SYMBOL-3980b3550be2bf14` · **Volání:** ř. 597 · **Umístění:** `597–605` · **Role:** registrační kořen

Skupina `H. Logout` registruje 1 případ (č. 8.14).

## Modul 9: `garmin_latest_metrics_2026_09_21_test.dart`

**Zdroj:** `mobile/test/garmin_latest_metrics_2026_09_21_test.dart`

Modul hlídá, že mobilní model [`GarminCIQData`](../mobile/garmin-hc-modely.md#symbol-48542a003505062b) čte z odpovědi `/latest` blok `metrics` s časem každé metriky ([`GarminCIQData.fromJson`](../mobile/garmin-hc-modely.md#symbol-6d4b287b3b37d136)) a že [`GarminCIQData.metricAgeLabel`](../mobile/garmin-hc-modely.md#symbol-494bce1885cc1e9e) ukáže poctivé stáří metriky. Pevný čas hlavičky `newest` je 21. 9. 2026 10:00 UTC; čas převádí na text lokální funkce [`main.iso`](#symbol-066f52ca8c555c7c). Hlavička ř. 1–33 (`///` před `library`) popisuje nález z backlogu (B2) a uvádí body 1–5 a mutace; tvrzení o serveru (`get_latest_ciq` ořezává ploché klíče) se zde neověřuje a backend se nečetl.

### Dohledatelné test cases

<a id="symbol-6c7faa7fae750cb1"></a>
#### 9.1 Blok `metrics` má přednost a nese čas každé metriky zvlášť

**ID:** `SYMBOL-6c7faa7fae750cb1` · **Volání `test`:** ř. 45 · **Callback:** `45–83` · **Skupina:** [`main.@group:1`](#symbol-f9fe1a8385126a58) · **Původní název:** `blok má přednost a nese čas KAŽDÉ metriky zvlášť`

**Příprava:** JSON s `timestamp` = `newest`, plochými klíči (`heart_rate` 64, `body_battery` `null`, `stress` 30, `steps` `null`) a blokem `metrics` (tep 64 v `newest`, body battery 55 o 47 min starší, stres 31 o 1 min starší, kroky 4210 o 3 h starší).

**Požadovaný assert contract:** Model má `timestamp` = `newest`; tep 64 s časem `newest`, body battery 55 s časem o 47 min dřív, stres 31 (z bloku, ne plochých 30) s časem o 1 min dřív a kroky 4210 s časem o 3 h dřív.

**Meze:** Komentář ř. 61: hodnota stresu se od plochého klíče liší záměrně, aby byl poznat zdroj. Vazba: čtení bloku `metrics` je převod formátu odpovědi, vlastní CALC karta pro něj není; stáří metrik pokrývá karta u skupiny metricAgeLabel.

<a id="symbol-eba15c27c91378dd"></a>
#### 9.2 Bez bloku (starší server) se čtou ploché klíče a čas metriky je `null`

**ID:** `SYMBOL-eba15c27c91378dd` · **Volání `test`:** ř. 85 · **Callback:** `85–103` · **Skupina:** [`main.@group:1`](#symbol-f9fe1a8385126a58) · **Původní název:** `bez bloku (starší server) čte ploché klíče, čas metriky je null`

**Příprava:** JSON s `timestamp` = `newest` a plochými klíči `heart_rate` 70, `body_battery` 80, `stress` `null`, `steps` 100, bez `metrics`.

**Požadovaný assert contract:** Tep 70, body battery 80, stres `null` a kroky 100; `heartRateAt`, `bodyBatteryAt` a `stepsAt` jsou `null`.

**Meze:** `stressAt` se nekontroluje. Vazba: čtení bloku `metrics` je převod formátu odpovědi, vlastní CALC karta pro něj není; stáří metrik pokrývá karta u skupiny metricAgeLabel.

<a id="symbol-4e9fafd0cc6c2f40"></a>
#### 9.3 Blok bez některé metriky: pro ni se použije plochý klíč

**ID:** `SYMBOL-4e9fafd0cc6c2f40` · **Volání `test`:** ř. 105 · **Callback:** `105–120` · **Skupina:** [`main.@group:1`](#symbol-f9fe1a8385126a58) · **Původní název:** `blok bez některé metriky ⇒ pro ni fallback na plochý klíč`

**Příprava:** JSON s plochým `heart_rate` 72 a blokem `metrics` jen s kroky 9 v čase `newest`.

**Požadovaný assert contract:** Kroky 9 s časem `newest`; tep 72 a `heartRateAt` `null`.

**Meze:** Ostatní metriky se nekontrolují. Vazba: čtení bloku `metrics` je převod formátu odpovědi, vlastní CALC karta pro něj není; stáří metrik pokrývá karta u skupiny metricAgeLabel.

<a id="symbol-30f590b19f40e5ae"></a>
#### 9.4 Poškozený blok nevyhodí výjimku a chová se, jako by chyběl

**ID:** `SYMBOL-30f590b19f40e5ae` · **Volání `test`:** ř. 122 · **Callback:** `122–140` · **Skupina:** [`main.@group:1`](#symbol-f9fe1a8385126a58) · **Původní název:** `poškozený blok neshodí kartu`

**Příprava:** JSON s plochým `heart_rate` 60 a blokem: tep jako řetězec, body battery s nečíselnou hodnotou a nečitelným časem, stres 20.0 s časem 12345.

**Požadovaný assert contract:** `fromJson` doběhne bez výjimky (`returnsNormally`); tep 60 z plochého klíče, body battery a její čas `null`, stres 20 (`double` přijatý jako `int`) a jeho čas `null`.

**Meze:** Jiné druhy poškození se nezkoušejí. Vazba: čtení bloku `metrics` je převod formátu odpovědi, vlastní CALC karta pro něj není; stáří metrik pokrývá karta u skupiny metricAgeLabel.

<a id="symbol-bb4f282024f1f893"></a>
#### 9.5 Bez razítka metriky se stáří neukáže

**ID:** `SYMBOL-bb4f282024f1f893` · **Volání `test`:** ř. 147 · **Callback:** `147–149` · **Skupina:** [`main.@group:2`](#symbol-fb02fd20bb856459) · **Původní název:** `bez razítka ⇒ nic (čas se nevymýšlí)`

**Příprava:** Model `d` s `timestamp` = `newest`, `now` = `newest` + 2 min; `metricAgeLabel(null)`.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** Jen vstup `null`. Vazba: [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md).

<a id="symbol-2ed3c3cc9cba96cc"></a>
#### 9.6 Metrika přibližně stejně stará jako hlavička nic neukáže

**ID:** `SYMBOL-2ed3c3cc9cba96cc` · **Volání `test`:** ř. 151 · **Callback:** `151–157` · **Skupina:** [`main.@group:2`](#symbol-fb02fd20bb856459) · **Původní název:** `metrika ≈ stejně stará jako hlavička ⇒ nic (neruší)`

**Příprava:** `metricAgeLabel` pro metriku v čase `newest` a o 4 min starší; `now` = `newest` + 2 min.

**Požadovaný assert contract:** Výsledky jsou `null`.

**Meze:** Mez 5 min z hlavičky dokládá spolu s případem 9.7 jen hodnoty 4 a 5 min. Vazba: [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md).

<a id="symbol-1a03347425c02798"></a>
#### 9.7 Výrazně starší metrika ukáže „před Xmin“

**ID:** `SYMBOL-1a03347425c02798` · **Volání `test`:** ř. 159 · **Callback:** `159–168` · **Skupina:** [`main.@group:2`](#symbol-fb02fd20bb856459) · **Původní název:** `výrazně starší metrika ⇒ „před Xmin"`

**Příprava:** Metrika o 5 min a o 47 min starší než `newest`; `now` = `newest` + 2 min.

**Požadovaný assert contract:** Výsledky jsou `před 7min` a `před 49min` (stáří proti `now`).

**Meze:** Zaokrouhlení minut se nezkouší. Vazba: [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md).

<a id="symbol-a969f7141de63b37"></a>
#### 9.8 Starší metrika ukáže hodiny a dny

**ID:** `SYMBOL-a969f7141de63b37` · **Volání `test`:** ř. 170 · **Callback:** `170–179` · **Skupina:** [`main.@group:2`](#symbol-fb02fd20bb856459) · **Původní název:** `hodiny a dny`

**Příprava:** Metrika o 3 h a o 3 dny starší než `newest`; `now` = `newest` + 2 min.

**Požadovaný assert contract:** Výsledky jsou `před 3h` a `před 3d`.

**Meze:** Hranice mezi minutami, hodinami a dny se nezkoušejí. Vazba: [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md).

<a id="symbol-916e682fc4c79bf3"></a>
#### 9.9 Metrika v budoucnosti (hodinky napřed) nic neukáže

**ID:** `SYMBOL-916e682fc4c79bf3` · **Volání `test`:** ř. 181 · **Callback:** `181–188` · **Skupina:** [`main.@group:2`](#symbol-fb02fd20bb856459) · **Původní název:** `čas v budoucnosti (hodinky napřed) ⇒ nic`

**Příprava:** Model s `timestamp` = `newest` + 2 h; metrika v čase `newest` + 30 min; `now` = `newest`.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** Komentář ř. 185 uvádí, že metrika je o 2 h starší než hlavička; podle kódu je starší jen o rozdíl 2 h minus 30 min. Platí kód (FIND-D3-1950). Závěr komentáře, že metrika je proti `now` v budoucnosti, kódu odpovídá. Vazba: [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md).

### Vlastní pomocné definice a registrace

<a id="symbol-fbc4f76e72b72b85"></a>
#### `main`

**ID:** `SYMBOL-fbc4f76e72b72b85` · **Umístění:** `40–190` · **Role:** registrační kořen

Registrační kořen: deklaruje pevný čas `newest` (21. 9. 2026 10:00 UTC). Lokální `void main()` registruje 2 skupiny a definuje lokální funkci [`main.iso`](#symbol-066f52ca8c555c7c); volajícím je testovací framework.

<a id="symbol-066f52ca8c555c7c"></a>
#### `main.iso`

**ID:** `SYMBOL-066f52ca8c555c7c` · **Umístění:** `42` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-fbc4f76e72b72b85)

Lokální funkce `main`: převede čas na text ISO přes `toIso8601String`. Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 9.1, 9.2, 9.3, 9.4).

<a id="symbol-f9fe1a8385126a58"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f9fe1a8385126a58` · **Volání:** ř. 44 · **Umístění:** `44–141` · **Role:** registrační kořen

Skupina `fromJson — blok metrics` registruje 4 případy (č. 9.1, 9.2, 9.3, 9.4).

<a id="symbol-fb02fd20bb856459"></a>
#### `main.@group:2`

**ID:** `SYMBOL-fb02fd20bb856459` · **Volání:** ř. 143 · **Umístění:** `143–189` · **Role:** registrační kořen

Na úrovni skupiny vytvoří model `d` s `timestamp` = `newest` a čas `now` = `newest` + 2 min. Skupina `metricAgeLabel — poctivé stáří per metrika` registruje 5 případů (č. 9.5, 9.6, 9.7, 9.8, 9.9).

## Modul 10: `mock_sync_service.dart`

**Zdroj:** `mobile/test/helpers/mock_sync_service.dart`

Sdílený testovací helper bez `main` a bez vlastních případů: atrapa [`SyncService`](../mobile/synchronizacni-sluzba.md#symbol-0b58f76847110b97) s výchozími odpověďmi „sync nikdy neběžel, nic nevisí“. Doc komentář ř. 6–13 u třídy [`MockSyncService`](#symbol-f255e079a0a46e15) uvádí důvod (nový getter nebo proud `SyncService` dřív rozbil naráz víc testů) a pravidlo, že nový veřejný getter nebo proud se má doplnit sem. Uživatele v této dávce uvádějí strojové věty u jednotlivých definic; další testové soubory mimo dávku se zde nevyčíslují.

### Dohledatelné test cases

Modul je sdílený testovací helper bez `main` a bez vlastních test cases.

### Vlastní pomocné definice a registrace

<a id="symbol-f255e079a0a46e15"></a>
#### `MockSyncService`

**ID:** `SYMBOL-f255e079a0a46e15` · **Umístění:** `6–14` · **Role:** atrapa nebo třída na oko

Doc komentář ř. 6–13, deklarace na ř. 14: atrapa `mocktail` implementující [`SyncService`](../mobile/synchronizacni-sluzba.md#symbol-0b58f76847110b97). Modul nemá vlastní případy. Podle výskytu jména ve zdroji ho v modulu používají helper [`createMockSyncService`](#symbol-e73e216b5ac0c25f), helper [`stubSyncServiceDefaults`](#symbol-c72611383bea4ef5). V ostatních souborech této dávky se jeho jméno nevyskytuje.

<a id="symbol-e73e216b5ac0c25f"></a>
#### `createMockSyncService`

**ID:** `SYMBOL-e73e216b5ac0c25f` · **Umístění:** `16–21` · **Role:** pomocná definice

Doc komentář ř. 16, deklarace na ř. 17: vytvoří [`MockSyncService`](#symbol-f255e079a0a46e15), nastaví mu výchozí odpovědi přes [`stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) a vrátí ho. Modul nemá vlastní případy. V modulu ho podle výskytu jména ve zdroji nic dalšího nepoužívá. V ostatních souborech této dávky ho volají helper [`main.vytvorBloc`](#symbol-6775bb724c4d39da) (modul 6), helper [`main.vytvorBloc`](#symbol-f3d0861315fc602c) (modul 7).

<a id="symbol-c72611383bea4ef5"></a>
#### `stubSyncServiceDefaults`

**ID:** `SYMBOL-c72611383bea4ef5` · **Umístění:** `23–40` · **Role:** pomocná definice

Na zadané atrapě nastaví výchozí odpovědi getterů, proudů, `loadLastSync` a `sync` (vnořené closure níže). Komentář ř. 35–36: `startListening()` a `dispose()` vracejí `void`, proto stub nepotřebují; jde o tvrzení o produkčním `SyncService`, které se zde neověřuje. Modul nemá vlastní případy. Podle výskytu jména ve zdroji ho v modulu používá helper [`createMockSyncService`](#symbol-e73e216b5ac0c25f). V ostatních souborech této dávky se jeho jméno nevyskytuje.

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-375ffb057844cdd9"></a>`SYMBOL-375ffb057844cdd9` · 342 | `main.@group:4.@test:2.@addTearDown:1`, úklid `addTearDown` | [případ 1.7 `main.@group:4.@test:2`](#symbol-78b6cf03016c366c) | Vrátí `PizzaEffectReminderService.gatewayOverride` na `null`. |
| <a id="symbol-4e3afa0445c13358"></a>`SYMBOL-4e3afa0445c13358` · 372–374 | `main.@group:5.@test:1.@callback:1`, ladicí háček přiřazený do `debugPoZapisuPolozek` | [případ 1.8 `main.@group:5.@test:1`](#symbol-3abb0bce7a5d5e51) | Přepne aktivní účet `AccountScope` na 2. |
| <a id="symbol-63e3190c434da625"></a>`SYMBOL-63e3190c434da625` · 435–439 | `main.@group:7.@test:1.@fetchDay:1`, zástupce `fetchDay` | [případ 1.12 `main.@group:7.@test:1`](#symbol-0102a1a16e6dffcd) | Pro den `2026-09-04` (přes [`_iso`](#symbol-c39cf2027f7c9c5c)) vrátí `HealthConnectData` bez metrik, jinak se 1000 kroky. |
| <a id="symbol-0fb594a02cb485cd"></a>`SYMBOL-0fb594a02cb485cd` · 440 | `main.@group:7.@test:1.@uploadDaily:1`, zástupce `uploadDaily` | [případ 1.12 `main.@group:7.@test:1`](#symbol-0102a1a16e6dffcd) | Vrátí `true`. |
| <a id="symbol-a8edb855ddf77b25"></a>`SYMBOL-a8edb855ddf77b25` · 441 | `main.@group:7.@test:1.@uploadHr:1`, zástupce `uploadHr` | [případ 1.12 `main.@group:7.@test:1`](#symbol-0102a1a16e6dffcd) | Vrátí `true`. |
| <a id="symbol-12e78aef8a55eb7b"></a>`SYMBOL-12e78aef8a55eb7b` · 442 | `main.@group:7.@test:1.@clock:1`, hodiny `clock` | [případ 1.12 `main.@group:7.@test:1`](#symbol-0102a1a16e6dffcd) | Vrátí aktuální hodnotu proměnné `now`. |
| <a id="symbol-b7292a7ec1b92fbd"></a>`SYMBOL-b7292a7ec1b92fbd` · 471–477 | `main.@group:7.@test:2.@fetchDay:1`, zástupce `fetchDay` | [případ 1.13 `main.@group:7.@test:2`](#symbol-462f310e461f1873) | Dokud platí `prazdny`, vrátí pro den `2026-09-04` (přes [`_iso`](#symbol-c39cf2027f7c9c5c)) `HealthConnectData` bez metrik, jinak s 500 kroky. |
| <a id="symbol-320501f086d31c59"></a>`SYMBOL-320501f086d31c59` · 478–481 | `main.@group:7.@test:2.@uploadDaily:1`, zástupce `uploadDaily` | [případ 1.13 `main.@group:7.@test:2`](#symbol-462f310e461f1873) | Přidá datum dat (přes [`_iso`](#symbol-c39cf2027f7c9c5c)) do `nahrano` a vrátí `true`. |
| <a id="symbol-ddd9825cbb038a17"></a>`SYMBOL-ddd9825cbb038a17` · 482 | `main.@group:7.@test:2.@uploadHr:1`, zástupce `uploadHr` | [případ 1.13 `main.@group:7.@test:2`](#symbol-462f310e461f1873) | Vrátí `true`. |
| <a id="symbol-ebb4ede9eef6eebe"></a>`SYMBOL-ebb4ede9eef6eebe` · 483 | `main.@group:7.@test:2.@clock:1`, hodiny `clock` | [případ 1.13 `main.@group:7.@test:2`](#symbol-462f310e461f1873) | Vrátí aktuální hodnotu proměnné `now`. |
| <a id="symbol-5cb70fd460a59d18"></a>`SYMBOL-5cb70fd460a59d18` · 561 | `main.@group:8.@test:1.@map:1`, převod `map` | [případ 1.14 `main.@group:8.@test:1`](#symbol-2a5e1ea5de4c4651) | Z řádku fronty vezme `entityLocalUuid`. |
| <a id="symbol-71c12fd1822ad14f"></a>`SYMBOL-71c12fd1822ad14f` · 118 | `main.@group:1.@test:4.@map:1`, převod `map` | [případ 3.4 `main.@group:1.@test:4`](#symbol-481c2a9b380e0d9d) | Z předvolby vezme `id`. |
| <a id="symbol-d58067757f068184"></a>`SYMBOL-d58067757f068184` · 120 | `main.@group:1.@test:4.@map:2`, převod `map` | [případ 3.4 `main.@group:1.@test:4`](#symbol-481c2a9b380e0d9d) | Z předvolby vezme `palette.accent`. |
| <a id="symbol-53ed2d4ad79478b4"></a>`SYMBOL-53ed2d4ad79478b4` · 180 | `main.@group:2.@test:3.@addListener:1`, posluchač `addListener` | [případ 3.8 `main.@group:2.@test:3`](#symbol-4a4d33e9a9272cf0) | Zvýší počítadlo `pinged`. |
| <a id="symbol-3d1503a8487cbd07"></a>`SYMBOL-3d1503a8487cbd07` · 199 | `main.@group:2.@test:4.@addListener:1`, posluchač `addListener` | [případ 3.9 `main.@group:2.@test:4`](#symbol-04905236a55c5e91) | Zvýší počítadlo `pinged`. |
| <a id="symbol-bb42cf419588995f"></a>`SYMBOL-bb42cf419588995f` · 316 | `main.@group:4.@test:2.@when:1`, stub `when` | [případ 3.17 `main.@group:4.@test:2`](#symbol-f323d611a5982e37) | Vybere volání `getThemeMode` atrapy nastavení. |
| <a id="symbol-43e4fde4310d980e"></a>`SYMBOL-43e4fde4310d980e` · 316 | `main.@group:4.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 3.17 `main.@group:4.@test:2`](#symbol-f323d611a5982e37) | Vrátí `light`. |
| <a id="symbol-f3a3a7498e3c4c70"></a>`SYMBOL-f3a3a7498e3c4c70` · 321 | `main.@group:4.@test:2.@verifyNever:1`, ověření `verifyNever` | [případ 3.17 `main.@group:4.@test:2`](#symbol-f323d611a5982e37) | Vybere volání `setThemeMode` s libovolnou hodnotou. |
| <a id="symbol-ee0bfe1cb7e2666c"></a>`SYMBOL-ee0bfe1cb7e2666c` · 344–351 | `main.@group:5.@test:1.@forEach:1`, průchod `forEach` | [případ 3.19 `main.@group:5.@test:1`](#symbol-35638e97cfd41920) | Pro plochu ověří kontrast `accent` a `accentStrong` přes [`_kontrast`](#symbol-0e1aced070d26bcf) proti `_wcagAaMalyText`. |
| <a id="symbol-d8a2cb5ca9ac3a50"></a>`SYMBOL-d8a2cb5ca9ac3a50` · 47–54 | `main.@group:1.@test:1.@forEach:1`, průchod `forEach` | [případ 4.1 `main.@group:1.@test:1`](#symbol-94386cb1580b9e09) | Pro plochu spočte kontrast `DT.text3` přes [`_kontrast`](#symbol-1d4cbb7e919b2184) a ověří mez `_wcagAaMalyText`. |
| <a id="symbol-5f4ece77e7147345"></a>`SYMBOL-5f4ece77e7147345` · 58–69 | `main.@group:1.@test:2.@forEach:1`, průchod `forEach` | [případ 4.2 `main.@group:1.@test:2`](#symbol-8936af2b56d8998d) | Pro plochu ověří kontrast `DT.text` a `DT.text2` přes [`_kontrast`](#symbol-1d4cbb7e919b2184) proti `_wcagAaMalyText`. |
| <a id="symbol-ceac971f540d7d85"></a>`SYMBOL-ceac971f540d7d85` · 111–118 | `_offlineDio.@onRequest:1`, interceptor `onRequest` | [helper `_offlineDio`](#symbol-d9b74e68e756b122) | Odmítne požadavek `DioException.badResponse` se stavem 404. |
| <a id="symbol-7ced109da07667b0"></a>`SYMBOL-7ced109da07667b0` · 127–130 | `vErrorZone.@runZonedGuarded:1`, tělo zóny | [helper `vErrorZone`](#symbol-eeabd74ddedf410a) | Počká na tělo a dokončí budoucnost, pokud ještě není dokončená. |
| <a id="symbol-ec10971761518a11"></a>`SYMBOL-ec10971761518a11` · 131–133 | `vErrorZone.@runZonedGuarded:2`, obsluha chyb zóny | [helper `vErrorZone`](#symbol-eeabd74ddedf410a) | Dokončí budoucnost chybou, pokud ještě není dokončená. |
| <a id="symbol-c65d16ff9508a843"></a>`SYMBOL-c65d16ff9508a843` · 149–152 | `main.pomalyKanalBezPluginu.@setMockMethodCallHandler:1`, obsluha kanálu | [helper `main.pomalyKanalBezPluginu`](#symbol-48cec49674f5fe86) | Počká `_zpozdeniKanalu` a vyhodí `MissingPluginException`. |
| <a id="symbol-f39a579c7cc7b25b"></a>`SYMBOL-f39a579c7cc7b25b` · 161 | `main.vytvorBloc.@when:1`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `profileRepo.getProfile`. |
| <a id="symbol-b7362e82b9bc04b1"></a>`SYMBOL-b7362e82b9bc04b1` · 161 | `main.vytvorBloc.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí `null`. |
| <a id="symbol-0d3c631679f19714"></a>`SYMBOL-0d3c631679f19714` · 162 | `main.vytvorBloc.@when:2`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `mealEventRepo.watchRecent` s libovolným `limit`. |
| <a id="symbol-adedaa313c33b330"></a>`SYMBOL-adedaa313c33b330` · 163 | `main.vytvorBloc.@thenAnswer:2`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí proud s prázdným seznamem. |
| <a id="symbol-4033f9d7cdcade01"></a>`SYMBOL-4033f9d7cdcade01` · 164 | `main.vytvorBloc.@when:3`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `connectivity.onConnectivityChanged`. |
| <a id="symbol-c9a2eee4c155c340"></a>`SYMBOL-c9a2eee4c155c340` · 165 | `main.vytvorBloc.@thenAnswer:3`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí prázdný proud. |
| <a id="symbol-f5b3ec339633ca22"></a>`SYMBOL-f5b3ec339633ca22` · 166 | `main.vytvorBloc.@when:4`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `connectivity.isOnline` (odpověď `thenReturn(true)`). |
| <a id="symbol-b60aedcbe886fc96"></a>`SYMBOL-b60aedcbe886fc96` · 167 | `main.vytvorBloc.@when:5`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `glucoseDao.watchLastHours` s libovolným argumentem. |
| <a id="symbol-ed7a8b44aeeb2039"></a>`SYMBOL-ed7a8b44aeeb2039` · 168 | `main.vytvorBloc.@thenAnswer:4`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí proud s prázdným seznamem glykémií. |
| <a id="symbol-7821930703b453d4"></a>`SYMBOL-7821930703b453d4` · 169 | `main.vytvorBloc.@when:6`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `glucoseDao.getLastReading`. |
| <a id="symbol-16c2ff458bcc80d6"></a>`SYMBOL-16c2ff458bcc80d6` · 169 | `main.vytvorBloc.@thenAnswer:5`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí `null`. |
| <a id="symbol-ac56a6e8235f8e22"></a>`SYMBOL-ac56a6e8235f8e22` · 170 | `main.vytvorBloc.@when:7`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `glucoseDao.getRecentForArbitration`. |
| <a id="symbol-2717e9f629518d4b"></a>`SYMBOL-2717e9f629518d4b` · 171 | `main.vytvorBloc.@thenAnswer:6`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí prázdný seznam glykémií. |
| <a id="symbol-4ae47dcdd249b1c6"></a>`SYMBOL-4ae47dcdd249b1c6` · 172 | `main.vytvorBloc.@when:8`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `insulinDao.watchRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-22896ae26573d086"></a>`SYMBOL-22896ae26573d086` · 173 | `main.vytvorBloc.@thenAnswer:7`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí proud s prázdným seznamem dávek. |
| <a id="symbol-8d5fac09ae537d0c"></a>`SYMBOL-8d5fac09ae537d0c` · 174 | `main.vytvorBloc.@when:9`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `insulinDao.getRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-e4640d2e888fc210"></a>`SYMBOL-e4640d2e888fc210` · 175 | `main.vytvorBloc.@thenAnswer:8`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí prázdný seznam dávek. |
| <a id="symbol-9e02a5f88d24762d"></a>`SYMBOL-9e02a5f88d24762d` · 176 | `main.vytvorBloc.@when:10`, stub `when` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vybere volání `insulinDao.watchRecent` s libovolným `limit`. |
| <a id="symbol-b13af156b9c65d68"></a>`SYMBOL-b13af156b9c65d68` · 177 | `main.vytvorBloc.@thenAnswer:9`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-6775bb724c4d39da) | Vrátí proud s prázdným seznamem dávek. |
| <a id="symbol-a5a5cd99c75cf366"></a>`SYMBOL-a5a5cd99c75cf366` · 194 | `main.startAWait.@firstWhere:1`, podmínka `firstWhere` | [helper `main.startAWait`](#symbol-96684be21ab4d060) | Vybere stav se `status` `DashboardStatus.loaded`. |
| <a id="symbol-df24508715b7039e"></a>`SYMBOL-df24508715b7039e` · 204–208 | `main.dvaBlocyZaSebou.@vErrorZone:1`, tělo první zóny | [helper `main.dvaBlocyZaSebou`](#symbol-08bbb6db68611316) | Vytvoří bloc A, počká na `loaded` se stropem 5 s a zavře ho. |
| <a id="symbol-e5a907d5a75e3f9b"></a>`SYMBOL-e5a907d5a75e3f9b` · 210–220 | `main.dvaBlocyZaSebou.@vErrorZone:2`, tělo druhé zóny | [helper `main.dvaBlocyZaSebou`](#symbol-08bbb6db68611316) | Vytvoří bloc B; při dosažení `loaded` do 2 s nastaví `bDosel` na `true`, při `TimeoutException` na `false` a bloc v `finally` zavře. |
| <a id="symbol-bda95dbf1a8b65c6"></a>`SYMBOL-bda95dbf1a8b65c6` · 66–73 | `_offlineDio.@onRequest:1`, interceptor `onRequest` | [helper `_offlineDio`](#symbol-883a318d8aa0ca8f) | Odmítne požadavek `DioException.badResponse` se stavem 404. |
| <a id="symbol-0a9f4c2decff813f"></a>`SYMBOL-0a9f4c2decff813f` · 81–84 | `vErrorZone.@runZonedGuarded:1`, tělo zóny | [helper `vErrorZone`](#symbol-62270a2cf1c08ed5) | Počká na tělo a dokončí budoucnost, pokud ještě není dokončená. |
| <a id="symbol-0f34219a27bb439e"></a>`SYMBOL-0f34219a27bb439e` · 85–87 | `vErrorZone.@runZonedGuarded:2`, obsluha chyb zóny | [helper `vErrorZone`](#symbol-62270a2cf1c08ed5) | Dokončí budoucnost chybou, pokud ještě není dokončená. |
| <a id="symbol-352fc1d2ec9c48b5"></a>`SYMBOL-352fc1d2ec9c48b5` · 103 | `main.vytvorBloc.@when:1`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `profileRepo.getProfile`. |
| <a id="symbol-ad6d11099afe7d62"></a>`SYMBOL-ad6d11099afe7d62` · 103 | `main.vytvorBloc.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí `null`. |
| <a id="symbol-8e6b386ae564cf44"></a>`SYMBOL-8e6b386ae564cf44` · 104 | `main.vytvorBloc.@when:2`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `mealEventRepo.watchRecent` s libovolným `limit`. |
| <a id="symbol-c9c3594af8345014"></a>`SYMBOL-c9c3594af8345014` · 105 | `main.vytvorBloc.@thenAnswer:2`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí proud s prázdným seznamem. |
| <a id="symbol-2a720f632ac5c5b0"></a>`SYMBOL-2a720f632ac5c5b0` · 106 | `main.vytvorBloc.@when:3`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `connectivity.onConnectivityChanged`. |
| <a id="symbol-49ccfee9da025b60"></a>`SYMBOL-49ccfee9da025b60` · 107 | `main.vytvorBloc.@thenAnswer:3`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí prázdný proud. |
| <a id="symbol-e70a5727e2dc98e0"></a>`SYMBOL-e70a5727e2dc98e0` · 108 | `main.vytvorBloc.@when:4`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `connectivity.isOnline` (odpověď `thenReturn(true)`). |
| <a id="symbol-fd3c559b17eb3b54"></a>`SYMBOL-fd3c559b17eb3b54` · 109 | `main.vytvorBloc.@when:5`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `glucoseDao.watchLastHours` s libovolným argumentem. |
| <a id="symbol-e4a713eba3ebeba8"></a>`SYMBOL-e4a713eba3ebeba8` · 110 | `main.vytvorBloc.@thenAnswer:4`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí proud s prázdným seznamem glykémií. |
| <a id="symbol-7ebdb1bcde756a0c"></a>`SYMBOL-7ebdb1bcde756a0c` · 111 | `main.vytvorBloc.@when:6`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `glucoseDao.getLastReading`. |
| <a id="symbol-c9da8124be361d3e"></a>`SYMBOL-c9da8124be361d3e` · 111 | `main.vytvorBloc.@thenAnswer:5`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí `null`. |
| <a id="symbol-b736e69508f2d39b"></a>`SYMBOL-b736e69508f2d39b` · 112 | `main.vytvorBloc.@when:7`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `glucoseDao.getRecentForArbitration`. |
| <a id="symbol-d4c6e855a8ffdde8"></a>`SYMBOL-d4c6e855a8ffdde8` · 113 | `main.vytvorBloc.@thenAnswer:6`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí prázdný seznam glykémií. |
| <a id="symbol-baf3e247a598f5d7"></a>`SYMBOL-baf3e247a598f5d7` · 114 | `main.vytvorBloc.@when:8`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `insulinDao.watchRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-b115d9e0598dc495"></a>`SYMBOL-b115d9e0598dc495` · 115 | `main.vytvorBloc.@thenAnswer:7`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí proud s prázdným seznamem dávek. |
| <a id="symbol-ae397397a31fc651"></a>`SYMBOL-ae397397a31fc651` · 116 | `main.vytvorBloc.@when:9`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `insulinDao.getRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-96008cb5d87d0795"></a>`SYMBOL-96008cb5d87d0795` · 117 | `main.vytvorBloc.@thenAnswer:8`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí prázdný seznam dávek. |
| <a id="symbol-4a861e2340e51de7"></a>`SYMBOL-4a861e2340e51de7` · 118 | `main.vytvorBloc.@when:10`, stub `when` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vybere volání `insulinDao.watchRecent` s libovolným `limit`. |
| <a id="symbol-964a469f53e176ce"></a>`SYMBOL-964a469f53e176ce` · 119 | `main.vytvorBloc.@thenAnswer:9`, odpověď `thenAnswer` | [helper `main.vytvorBloc`](#symbol-f3d0861315fc602c) | Vrátí proud s prázdným seznamem dávek. |
| <a id="symbol-ebc0564d733abf7a"></a>`SYMBOL-ebc0564d733abf7a` · 135 | `main.startAWait.@firstWhere:1`, podmínka `firstWhere` | [helper `main.startAWait`](#symbol-94d3501b8acc4c1d) | Vybere stav se `status` `DashboardStatus.loaded`. |
| <a id="symbol-33824390408ea33d"></a>`SYMBOL-33824390408ea33d` · 154–157 | `main.@test:1.@setMockMethodCallHandler:1`, obsluha kanálu | [případ 7.1 `main.@test:1`](#symbol-d5bb68514450e8ab) | Počká `_zpozdeniKanalu` a vyhodí `MissingPluginException`. |
| <a id="symbol-07764b3bf5c214b3"></a>`SYMBOL-07764b3bf5c214b3` · 161–165 | `main.@test:1.@vErrorZone:1`, tělo první zóny | [případ 7.1 `main.@test:1`](#symbol-d5bb68514450e8ab) | Vytvoří bloc A, počká na `loaded` se stropem 5 s a zavře ho. |
| <a id="symbol-0ba8c92d7bbe41dc"></a>`SYMBOL-0ba8c92d7bbe41dc` · 168–178 | `main.@test:1.@vErrorZone:2`, tělo druhé zóny | [případ 7.1 `main.@test:1`](#symbol-d5bb68514450e8ab) | Vytvoří bloc B; při dosažení `loaded` do 2 s nastaví `bDosel` na `true`, při `TimeoutException` na `false` a bloc v `finally` zavře. |
| <a id="symbol-db757156e6086be0"></a>`SYMBOL-db757156e6086be0` · 121 | `main.setupDio.@when:1`, stub `when` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vybere `mockConnectivity.isOnline` (odpověď `thenReturn(true)`). |
| <a id="symbol-fe571373b4e27adc"></a>`SYMBOL-fe571373b4e27adc` · 122 | `main.setupDio.@when:2`, stub `when` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vybere `mockConnectivity.onConnectivityChanged`. |
| <a id="symbol-37e4f2d5be062c47"></a>`SYMBOL-37e4f2d5be062c47` · 123 | `main.setupDio.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vrátí prázdný proud. |
| <a id="symbol-3d1b30dc884b3c2b"></a>`SYMBOL-3d1b30dc884b3c2b` · 144 | `main.setupDio.@when:3`, stub `when` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vybere `mockDio.get` s libovolnou cestou (odpověď odkazem na [`main.setupDio.fakeGet`](#symbol-d0aa58adee066e83)). |
| <a id="symbol-2986b9a9befc2f7b"></a>`SYMBOL-2986b9a9befc2f7b` · 146 | `main.setupDio.@when:4`, stub `when` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vybere `mockDio.get` s libovolnou cestou a `queryParameters` (odpověď na ř. 147 odkazem na lokální funkci `fakeGet`). |
| <a id="symbol-a2ec9fcaee1e61b5"></a>`SYMBOL-a2ec9fcaee1e61b5` · 153 | `main.setupDio.@when:5`, stub `when` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vybere `mockDio.get<List<int>>` s libovolnými `options` (stažení fotky). |
| <a id="symbol-94656e95cf4378f0"></a>`SYMBOL-94656e95cf4378f0` · 154–173 | `main.setupDio.@thenAnswer:2`, odpověď `thenAnswer` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Pro cestu mimo fotku vrátí 404 s prázdnými daty; pro cestu fotky zvýší `photoGets`, při `photoDownloadError` vyhodí chybu z [`main.httpError`](#symbol-cbb419fa4f8233e2), jinak vrátí 200 s bajty `kWebpBytes`. |
| <a id="symbol-2898fcf2fc2f3bef"></a>`SYMBOL-2898fcf2fc2f3bef` · 177 | `main.setupDio.@when:6`, stub `when` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vybere `mockDio.post` s libovolnými `data` a `options`. |
| <a id="symbol-2cb96bc269f1c490"></a>`SYMBOL-2cb96bc269f1c490` · 178–206 | `main.setupDio.@thenAnswer:3`, odpověď `thenAnswer` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Na cestě fotky zvýší `photoPosts`, při `photoUploadError` vyhodí chybu z [`main.httpError`](#symbol-cbb419fa4f8233e2), jinak vrátí 200 s `photo_path`; na cestě katalogu jídel zvýší `nextServerId` a vrátí 201 s novým `id`; jinak 200 s prázdným tělem. |
| <a id="symbol-51c087fa4df6a0a3"></a>`SYMBOL-51c087fa4df6a0a3` · 209 | `main.setupDio.@when:7`, stub `when` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Vybere `mockDio.delete` s libovolnými `options`. |
| <a id="symbol-ed13d04911236411"></a>`SYMBOL-ed13d04911236411` · 209–220 | `main.setupDio.@thenAnswer:4`, odpověď `thenAnswer` | [helper `main.setupDio`](#symbol-c94abb4662633e71) | Na cestě fotky zvýší `photoDeletes`; vždy vrátí 204. |
| <a id="symbol-ff5815c1be139fdd"></a>`SYMBOL-ff5815c1be139fdd` · 287–290 | `main.serverKatalog.@callback:1`, obsluha v `getResponses` | [helper `main.serverKatalog`](#symbol-dc40e197426f6dcf) | Vrátí mapu `items` a `total` (počet položek). |
| <a id="symbol-5ff7b2972eb7bca0"></a>`SYMBOL-5ff7b2972eb7bca0` · 409 | `main.@group:2.@test:3.@when:1`, stub `when` | [případ 8.6 `main.@group:2.@test:3`](#symbol-95fc6db25b0952e1) | Vybere `mockDio.post` s libovolnými `data` a `options`. |
| <a id="symbol-606d63b6a3c0aeaf"></a>`SYMBOL-606d63b6a3c0aeaf` · 410–418 | `main.@group:2.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 8.6 `main.@group:2.@test:3`](#symbol-95fc6db25b0952e1) | Na cestě fotky vyhodí `StateError`, jinak vrátí 201 s `id` 900. |
| <a id="symbol-a2cdbbbe41de1fd4"></a>`SYMBOL-a2cdbbbe41de1fd4` · 430 | `main.@group:3.@test:1.@when:1`, stub `when` | [případ 8.7 `main.@group:3.@test:1`](#symbol-2045347476cba62a) | Vybere `mockConnectivity.isOnline` (odpověď `thenReturn(false)`). |
| <a id="symbol-f78bc29485d2ca1f"></a>`SYMBOL-f78bc29485d2ca1f` · 442 | `main.@group:3.@test:1.@when:2`, stub `when` | [případ 8.7 `main.@group:3.@test:1`](#symbol-2045347476cba62a) | Vybere `mockConnectivity.isOnline` (odpověď `thenReturn(true)`). |
| <a id="symbol-bbfc7b909eb5c968"></a>`SYMBOL-bbfc7b909eb5c968` · 456 | `main.@group:4.@test:1.@when:1`, stub `when` | [případ 8.8 `main.@group:4.@test:1`](#symbol-aa1b4edcfc7de6e3) | Vybere `mockDio.post` (odpověď `thenThrow` s `DioException` `connectionTimeout`). |
| <a id="symbol-83e8b26ada795d8e"></a>`SYMBOL-83e8b26ada795d8e` · 537 | `main.@group:6.@test:1.@when:1`, stub `when` | [případ 8.11 `main.@group:6.@test:1`](#symbol-5c2fec486df72d3c) | Vybere `mockDio.delete` (odpověď `thenThrow` s `DioException` `connectionTimeout`). |
| <a id="symbol-2b0c10f1fc9d0e51"></a>`SYMBOL-2b0c10f1fc9d0e51` · 134 | `main.@group:1.@test:4.@expect:1`, closure pro `returnsNormally` | [případ 9.4 `main.@group:1.@test:4`](#symbol-30f590b19f40e5ae) | Přiřadí do `d` výsledek `GarminCIQData.fromJson` s poškozeným blokem. |
| <a id="symbol-b5ceaea451120425"></a>`SYMBOL-b5ceaea451120425` · 24 | `stubSyncServiceDefaults.@when:1`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `isSyncing` (odpověď `thenReturn(false)`). |
| <a id="symbol-20cb77cfee8dd4b2"></a>`SYMBOL-20cb77cfee8dd4b2` · 25 | `stubSyncServiceDefaults.@when:2`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `syncingStream`. |
| <a id="symbol-c6b77103685a7865"></a>`SYMBOL-c6b77103685a7865` · 25 | `stubSyncServiceDefaults.@thenAnswer:1`, odpověď `thenAnswer` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vrátí prázdný proud `Stream<bool>`. |
| <a id="symbol-a8bc7afb4da5b4a7"></a>`SYMBOL-a8bc7afb4da5b4a7` · 26 | `stubSyncServiceDefaults.@when:3`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `lastSyncTime` (odpověď `thenReturn(null)`). |
| <a id="symbol-4dd4c3225e189ead"></a>`SYMBOL-4dd4c3225e189ead` · 27 | `stubSyncServiceDefaults.@when:4`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `lastSyncStream`. |
| <a id="symbol-b00bc21acfa6eff2"></a>`SYMBOL-b00bc21acfa6eff2` · 28 | `stubSyncServiceDefaults.@thenAnswer:2`, odpověď `thenAnswer` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vrátí prázdný proud `Stream<DateTime?>`. |
| <a id="symbol-a65421fcf81002ac"></a>`SYMBOL-a65421fcf81002ac` · 29 | `stubSyncServiceDefaults.@when:5`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `lastSyncAttempt` (odpověď `thenReturn(null)`). |
| <a id="symbol-185ad83d87fe45bf"></a>`SYMBOL-185ad83d87fe45bf` · 30 | `stubSyncServiceDefaults.@when:6`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `lastCompletedWasPartial` (odpověď `thenReturn(false)`). |
| <a id="symbol-a8418fb00fb1e72d"></a>`SYMBOL-a8418fb00fb1e72d` · 31 | `stubSyncServiceDefaults.@when:7`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `lastOutcome` (odpověď `thenReturn(null)`). |
| <a id="symbol-c13afd1fa96092af"></a>`SYMBOL-c13afd1fa96092af` · 32 | `stubSyncServiceDefaults.@when:8`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `serverSupportsChangeFeedV2` (odpověď `thenReturn(null)`). |
| <a id="symbol-c96f5e8e6c1722bd"></a>`SYMBOL-c96f5e8e6c1722bd` · 33 | `stubSyncServiceDefaults.@when:9`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `outcomeStream`. |
| <a id="symbol-272c6e2fdf1884f6"></a>`SYMBOL-272c6e2fdf1884f6` · 34 | `stubSyncServiceDefaults.@thenAnswer:3`, odpověď `thenAnswer` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vrátí prázdný proud `Stream<SyncOutcome>`. |
| <a id="symbol-14ab93dd0af9638b"></a>`SYMBOL-14ab93dd0af9638b` · 37 | `stubSyncServiceDefaults.@when:10`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `loadLastSync()`. |
| <a id="symbol-ad21557018219a83"></a>`SYMBOL-ad21557018219a83` · 37 | `stubSyncServiceDefaults.@thenAnswer:4`, odpověď `thenAnswer` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vrátí dokončenou budoucnost bez hodnoty. |
| <a id="symbol-e32c9af2e80af0dd"></a>`SYMBOL-e32c9af2e80af0dd` · 38 | `stubSyncServiceDefaults.@when:11`, stub `when` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vybere `sync` s libovolným `glucoseLookback`. |
| <a id="symbol-ab61fd870963c973"></a>`SYMBOL-ab61fd870963c973` · 39 | `stubSyncServiceDefaults.@thenAnswer:5`, odpověď `thenAnswer` | [helper `stubSyncServiceDefaults`](#symbol-c72611383bea4ef5) | Vrátí `const SyncResult()`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „vždy“, „hned“ nebo „navždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Hlavičky a komentáře o incidentech, nálezech, rozhodnutích a stavu před opravou jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347` (testy shodné s `472c9978d`). U modulů 3 a 5 se zmrazený pin liší a rozsahy části identit jsou posunuté; zmrazený rozsah je u dotčených identit uveden jen jako historie. Přiřazení všech 298 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Případy registrované v cyklu přes předvolby akcentu (moduly 3 a 5) mají jedno ID za celý cyklus. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu jako text (`lib/injection.dart`, `lib/main.dart`, přihlašovací stránka, `app_cs.arb`, repozitář přihlášení, indikátor synchronizace, stránka přehledu a `test/presentation/dashboard/dashboard_bloc_test.dart`). Sdílený helper `mobile/test/helpers/mock_user_settings_service.dart` patří do jiné dávky a nečetl se. Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
