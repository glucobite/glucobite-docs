# Testy mobilu: zrušené klíče nastavení, souhlasy a záloha, pizza připomínka, pollery a LibreLinkUp, přepnutí účtu a rychlost glykémie

**Vlastník oblasti:** vývoj / testy zálohy nastavení bez zrušených klíčů, offline priority zdrojů, obnovy nastavení, vynuceného provozního tepu, souhlasu s hlášením pádů a pravidel zálohy, pizza připomínky druhé dávky, pollerů Libre a Dexcom s prioritou a výběrem člověka v LibreLinkUp, úklidu při přepnutí účtu a historie záznamů a výpočtu rychlosti změny glykémie.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `nastaveni_bez_mrtvych_klicu_2026_10_03_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `5bc4eda02`). Odebrané registrace posunuly čítače `@…:N`: jméno, které na HEAD patří jiné registraci, popisuje registraci na HEAD a jména, která na HEAD neexistují, mají kartu „Vyřazená jednotka“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/services/nastaveni_bez_mrtvych_klicu_2026_10_03_test.dart` | `fc70f81ce6abe20aa4681283810cbf145cbd60de7c034d0b8068471e115789a6` | 103 |
| `mobile/test/core/services/nastaveni_souhlasy_2026_09_2x_test.dart` | `09e1c84ad1bdd92642be665373cee6d0426e73d98bd5c444578ef923a895dea4` | 729 |
| `mobile/test/core/services/pizza_effect_reminder_service_test.dart` | `16560487dc72078bdc4503031beed630b19bc69b07b74dac06896313f9a8835d` | 722 |
| `mobile/test/core/services/pollery_priorita_llu_2026_09_25_test.dart` | `90c0aa0ec2c16c1c60385bbd3e2ba6f63cc9c5b9021e53e84cec2165a8477236` | 1080 |
| `mobile/test/core/services/prepnuti_uctu_2026_09_2x_test.dart` | `c8383b8ebf9f7a625a48b985ad48c596e03d6ed231a8c8714e0253999aceb8f7` | 813 |
| `mobile/test/core/services/rychlost_nedeli_malym_dt_test.dart` | `4d725ad61d98b96f94676b70766fdd36d03ace061e4212b3ca63e18cfe9ca37b` | 195 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Obnova nastavení](../mobile/obnova-nastaveni.md) · [Priority a synchronizace](../mobile/priority-sync-a-identita.md) · [Hlášení pádů](../mobile/hlaseni-padu.md) · [Pizza připomínky](../mobile/pizza-pripominky.md) · [LibreLinkUp](../mobile/librelinkup-sluzba.md) · [Dexcom Share](../mobile/dexcom-share-sluzba.md) · [Úklid účtu](../mobile/uklid-uctu.md) · [Deník](../mobile/denik-cubit.md) · [Rychlost glykémie](../mobile/cgm-rychlost.md)

Šest mobilních testových modulů hlídá zálohu nastavení bez zrušených klíčů rychlosti, offline volbu priority zdrojů, obnovu nastavení ze serveru, vynucený provozní tep, souhlas s hlášením pádů a pravidla zálohy Androidu, pizza připomínku druhé dávky po změně jídla, pollery Libre a Dexcom s prioritou zdroje, generací účtu a výběrem člověka v LibreLinkUp, úklid po přepnutí účtu a historii záznamů a výpočet rychlosti změny glykémie. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 357 evidovaných identit: 113 terminálních test cases, 80 vlastních pomocných definic (atrapy a třídy na oko s členy, helpery, lokální funkce registrací a případů), 52 registračních kořenů (šest mobilních `main`, jejich skupiny, `setUp` a `tearDown`) a 112 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (Dexcom Share v testu v mg/dl, převod dělitelem 18,0), rychlost změny v mmol/l/min, dávky inzulinu v U, čas v sekundách, minutách, hodinách nebo dnech podle testu. Prahy alarmu se v modulech jen ukládají, vybírají nebo porovnávají s pevnou hodnotou v testu; výši dávky pizza připomínky moduly jen přebírají z parametru nebo z atrapy serveru. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md) — brzda a souběh odesílání provozního tepu (modul 2, případy 13–15).
- [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md) — čas spuštění pizza připomínky od času jídla (modul 3, případy 1–4, 6 a 23).
- [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md) — změna porce a dotaz na číslo druhé dávky (modul 3, případy 7 a 10–20).
- [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md#alarmova-pojistka) — rychlost pro alarm v popředí a na pozadí (modul 4, případy 2 a 4).
- [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost) — rychlost změny glykémie rozdílem průměrů skupin (modul 6, případy 2–13).

Ostatní případy (zrušené klíče zálohy, priority zdrojů, obnova nastavení, souhlas s pády, pravidla zálohy, výběr zdroje a člověka, generace účtu, úklid po přepnutí účtu, katalog a cache, historie záznamů a textové kontroly zdroje) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `nastaveni_bez_mrtvych_klicu_2026_10_03_test.dart`

**Zdroj:** `mobile/test/core/services/nastaveni_bez_mrtvych_klicu_2026_10_03_test.dart`

Případ volá [`AppSettingsSyncService.push`](../mobile/obnova-nastaveni.md#symbol-cffbcb11e2a8d382) nad atrapami `Dio` a `UserSettingsService` a zachytí tělo požadavku `PUT /api/v1/app-settings`. Hlavička souboru (ř. 1–14) popisuje smazání nepoužívaných nastavení `rapid_rise_rate` a `slow_rise_rate`; věty „Dnes spadne“ a „Po opravě projde“ (ř. 6–8) jsou historické. Podle hlavičky (ř. 10–13, commit `5bc4eda02`) je `alarm_snooze_minutes` jako nastavení smazané, ale v `PUT` zůstává s pevnou hodnotou 15, a `notif_rapid_rise_threshold` se posílat musí; obojí případ kontroluje.

### Dohledatelné test cases

<a id="symbol-b90f80db783ff174"></a>
#### 1.1 Záloha nastavení neobsahuje smazané klíče rychlosti vzestupu a nese práh rychlého vzestupu

**ID:** `SYMBOL-b90f80db783ff174` · **Volání `test`:** ř. 73 · **Callback:** `73–102` · **Původní název:** `test_nastaveni_bez_mrtvych_klicu_2026_10_03`

**Příprava:** Mockované předvolby s `notifRapidFallThreshold` 0,05 a `notifRapidRiseThreshold` 0,15 (komentář ř. 74–75 odkazuje na jiný test kvůli tomu, proč push odejde); [`AppSettingsSyncService.push`](../mobile/obnova-nastaveni.md#symbol-cffbcb11e2a8d382) s `force: true`.

**Požadovaný assert contract:** Ověření `dio.put` na `/api/v1/app-settings` zachytí právě 1 tělo; jeho mapa `settings` neobsahuje klíče `rapid_rise_rate` ani `slow_rise_rate`, hodnota `notif_rapid_rise_threshold` je 0,15, klíč `alarm_rapid_rise_enabled` v ní je a `alarm_snooze_minutes` má hodnotu 15.

**Meze:** Kontroluje se jen přítomnost nebo nepřítomnost vyjmenovaných klíčů a dvě hodnoty; ostatní obsah zálohy se nekontroluje. Vazba: případ ověřuje obsah zálohy nastavení odesílané na server; prahy se nevyhodnocují.

### Vlastní pomocné definice a registrace

<a id="symbol-3d513ebcb6effa97"></a>
#### `_MockDio`

**ID:** `SYMBOL-3d513ebcb6effa97` · **Umístění:** `25` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `Dio`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-662c41caa24a9de5), [`main.@setUp:1`](#symbol-d6b8e5838d1500e3).

<a id="symbol-dd33d1757de0c867"></a>
#### `_MockUserSettings`

**ID:** `SYMBOL-dd33d1757de0c867` · **Umístění:** `27` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `UserSettingsService`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-662c41caa24a9de5), [`main.@setUp:1`](#symbol-d6b8e5838d1500e3).

<a id="symbol-662c41caa24a9de5"></a>
#### `main`

**ID:** `SYMBOL-662c41caa24a9de5` · **Umístění:** `29–103` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje atrapu `Dio`, atrapu nastavení a službu [`AppSettingsSyncService`](../mobile/obnova-nastaveni.md#symbol-ebc7a07c6fef831d). Lokální `void main()` registruje `setUp` a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-d6b8e5838d1500e3"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d6b8e5838d1500e3` · **Volání:** ř. 36 · **Umístění:** `36–71` · **Role:** registrační kořen

Před každým případem založí atrapy a nastaví stuby getterů nastavení (ř. 39–63): mimo jiné typ senzoru `libre2plus`, pero `novopen6`, jednotku `mmol/L`, cíle glykémie 3,9 a 10,0 mmol/l, prahy alarmu hypo 3,9 a hyper 10,0 mmol/l, `getAlertRisingThreshold` 6,5, `getAlertFallingThreshold` 4,5 a prázdný seznam per. Potom nastaví stub `dio.put` s odpovědí 200 a založí `AppSettingsSyncService` nad atrapami.

## Modul 2: `nastaveni_souhlasy_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/core/services/nastaveni_souhlasy_2026_09_2x_test.dart`

Skupiny ověřují offline priority zdrojů ([`CgmPriorityServerSync`](../mobile/priority-sync-a-identita.md#symbol-b704f4382e19983a), [`WearablePriorityServerSync`](../mobile/priority-sync-a-identita.md#symbol-cf9047bdeb9a7581) a [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648)), obnovu nastavení [`AppSettingsSyncService.pull`](../mobile/obnova-nastaveni.md#symbol-0dd8c663025efac7) se skutečným `UserSettingsService` nad trezorem z [`_trezor`](#symbol-38d7526efdd2d3fe), vynucený provozní tep [`MonitorHeartbeatReporter.reportIfDue`](../mobile/monitor-heartbeat-reporter.md#symbol-1cf5817f728c3632) s náhradním HTTP klientem, souhlas s hlášením pádů ([`CrashReporter`](../mobile/hlaseni-padu.md#symbol-f2c85868271a9883) a [`ConsentsRepository`](../mobile/souhlasy-data.md#symbol-df1db247180b8dc2) s atrapou API) a textem zdrojových souborů `settings_page.dart`, `background_cgm_service.dart`, `data_extraction_rules.xml` a `AndroidManifest.xml` relativně k pracovnímu adresáři `mobile`. Hlavička souboru (ř. 1–9) uvádí, že každý test označený hvězdičkou by na neopraveném kódu spadl a důvod je napsaný u testu; poznámky „Dnes by spadl“ jsou historické. Syntetické přístupové tokeny se neopisují.

### Dohledatelné test cases

<a id="symbol-d20beff6e056233c"></a>
#### 2.1 Offline volba Libre přežije otevření se serverovou volbou Dexcom a výběr pro alarm vezme Libre 3,2 mmol/l

**ID:** `SYMBOL-d20beff6e056233c` · **Volání `test`:** ř. 101 · **Callback:** `103–157` · **Skupina:** [`main.@group:1`](#symbol-5e08a4d6f13d773c) · **Původní název:** `⭐ NOC: offline přepnu na Libre, server má Dexcom ⇒ po otevření s internetem zůstane Libre a hypo 3,2 z Libre alarmuje`

**Příprava:** Předvolby s aktivním účtem 7 a uloženou volbou Dexcom. [`CgmPriorityServerSync.saveAndPush`](../mobile/priority-sync-a-identita.md#symbol-e70c6f4101939021) volby Libre s odesláním z [`_offline`](#symbol-52aebb38e8a9c518); potom [`CgmPriorityServerSync.hydrate`](../mobile/priority-sync-a-identita.md#symbol-058b335f4ad171e3) se serverovým profilem Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956) a odesláním, které tělo uloží do seznamu. Nakonec [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648) nad řádky `libre_api` 3,2 mmol/l (před 2 minutami) a `dexcom_share` 5,5 mmol/l (před 1 minutou) s načtenou volbou a časem 26. 9. 2026 3:00 UTC.

**Požadovaný assert contract:** První odeslání vrátí `false`, volba čeká a uložená je Libre. `hydrate` vrátí Libre, uložená volba zůstane Libre, serveru se odešle právě 1 tělo rovné profilu Libre a příznak čekání zmizí. Výběr pro alarm má zdroj `libre_linkup` a první hodnota jeho řady je 3,2.

**Meze:** Výběr pro alarm se volá přímo; alarm se nespouští a pozadí aplikace se neúčastní. Komentář „Dnes by spadl“ (ř. 104–107) popisuje stav před opravou. Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-9c9846fe73f5585c"></a>
#### 2.2 Stále offline: volba Libre i příznak čekání zůstanou a profil ze serveru se nečte

**ID:** `SYMBOL-9c9846fe73f5585c` · **Volání `test`:** ř. 159 · **Callback:** `160–178` · **Skupina:** [`main.@group:1`](#symbol-5e08a4d6f13d773c) · **Původní název:** `pořád offline ⇒ volba i příznak zůstanou, server se ani nečte`

**Příprava:** `saveAndPush` volby Libre s odesláním z [`_offline`](#symbol-52aebb38e8a9c518); `hydrate` s počítadlem čtení profilu a odesláním z [`_offline`](#symbol-52aebb38e8a9c518).

**Požadovaný assert contract:** `hydrate` vrátí Libre, uložená volba je Libre, příznak čekání trvá a počítadlo čtení serveru je 0.

**Meze:** Že se server „ani nečte“, dokládá jen nulové počítadlo `getProfile` této atrapy. Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-b2344c5a116cff07"></a>
#### 2.3 Bez čekající volby se převezme serverová volba Dexcom

**ID:** `SYMBOL-b2344c5a116cff07` · **Volání `test`:** ř. 180 · **Callback:** `181–193` · **Skupina:** [`main.@group:1`](#symbol-5e08a4d6f13d773c) · **Původní název:** `bez čekající volby se serverová volba převezme (napříč telefony)`

**Příprava:** Uložená volba Libre bez příznaku čekání; `hydrate` s profilem Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956) a odesláním z [`_offline`](#symbol-52aebb38e8a9c518).

**Požadovaný assert contract:** `hydrate` vrátí Dexcom a uložená volba je Dexcom.

**Meze:** „Napříč telefony“ je jen v názvu; jiný telefon se nesimuluje. Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-82ec0744b33d5d05"></a>
#### 2.4 Čekající volba jiného účtu neplatí: převezme se server nového účtu a nic se neodešle

**ID:** `SYMBOL-82ec0744b33d5d05` · **Volání `test`:** ř. 195 · **Callback:** `196–212` · **Skupina:** [`main.@group:1`](#symbol-5e08a4d6f13d773c) · **Původní název:** `příznak jiného účtu neplatí ⇒ převezme se server nového účtu`

**Příprava:** `saveAndPush` volby Libre s odesláním z [`_offline`](#symbol-52aebb38e8a9c518) pod účtem 7, potom aktivní účet 8 v předvolbách; `hydrate` s profilem Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956) a odesláním do seznamu.

**Požadovaný assert contract:** `hydrate` vrátí Dexcom, seznam odeslaných těl je prázdný a klíč `CgmPriorityServerSync.prefKeyPending` je `null`.

**Meze:** Přepnutí účtu je jen změna ID v předvolbách; úklid při přepnutí se nevolá (komentář ř. 199). Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-2828c2fd267a9047"></a>
#### 2.5 Volba během čekání na server nepřebije serverová odpověď

**ID:** `SYMBOL-2828c2fd267a9047` · **Volání `test`:** ř. 214 · **Callback:** `215–231` · **Skupina:** [`main.@group:1`](#symbol-5e08a4d6f13d773c) · **Původní název:** `zvolím během čekání na server ⇒ serverová odpověď volbu nepřebije`

**Příprava:** Uložená volba Dexcom; `hydrate`, jehož `getProfile` nejdřív uloží volbu Libre přes `saveAndPush` s odesláním z [`_offline`](#symbol-52aebb38e8a9c518) a pak vrátí profil Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956); odeslání z [`_offline`](#symbol-52aebb38e8a9c518).

**Požadovaný assert contract:** `hydrate` vrátí Libre a uložená volba je Libre.

**Meze:** Souběh se modeluje vnořeným voláním uvnitř `getProfile`, ne skutečným paralelním během. Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-33b9298f250169f3"></a>
#### 2.6 Pozdě doběhnuté starší odeslání nezruší čekání novější volby

**ID:** `SYMBOL-33b9298f250169f3` · **Volání `test`:** ř. 233 · **Callback:** `234–257` · **Skupina:** [`main.@group:1`](#symbol-5e08a4d6f13d773c) · **Původní název:** `dva rychlé ťuky: starší PUT doběhne pozdě ⇒ novější volba čeká dál`

**Příprava:** `saveAndPush` volby Dexcom, jehož odeslání během čekání uloží volbu Libre; potom `hydrate` s profilem Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956) a odesláním do seznamu.

**Požadovaný assert contract:** První odeslání vrátí `true` a příznak čekání přesto trvá; `hydrate` odešle jediné tělo rovné profilu Libre a uložená volba je Libre.

**Meze:** Souběh se modeluje uložením uvnitř odesílací funkce; skutečné pořadí síťových odpovědí se nesimuluje. Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-3c2cde5ea317e62e"></a>
#### 2.7 Selhané odeslání priority spánku čeká a příště se pošle aktuální lokální hodnota

**ID:** `SYMBOL-3c2cde5ea317e62e` · **Volání `test`:** ř. 267 · **Callback:** `268–292` · **Skupina:** [`main.@group:2`](#symbol-e57bb7251128b7b3) · **Původní název:** `⭐ PUT selže ⇒ klíč čeká; příště se pošle aktuální lokální hodnota`

**Příprava:** Předvolba `health_data_source_sleep` = `garmin_ciq`; [`WearablePriorityServerSync.push`](../mobile/priority-sync-a-identita.md#symbol-1b70090ce690c086) pro `sleep` s odesláním z [`_offline`](#symbol-52aebb38e8a9c518), potom [`WearablePriorityServerSync.flushPending`](../mobile/priority-sync-a-identita.md#symbol-ec053768f8c22c4c) s odesláním do seznamu.

**Požadovaný assert contract:** `push` vrátí `false` a čekající klíče jsou přesně `sleep`; `flushPending` vrátí prázdnou množinu, jediné odeslané tělo je `data_source_preferences` se `sleep` = `garmin_ciq` a předvolba zůstane `garmin_ciq`.

**Meze:** Lokální hodnota se mezi pokusy nemění, takže „aktuální“ hodnota je shodná s původní. Komentář ř. 269–270 je historický. Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-358690368ea6a03d"></a>
#### 2.8 Čekající klíč jiného účtu se neodešle

**ID:** `SYMBOL-358690368ea6a03d` · **Volání `test`:** ř. 294 · **Callback:** `294–316` · **Skupina:** [`main.@group:2`](#symbol-e57bb7251128b7b3) · **Původní název:** `čekající klíč jiného účtu se nepošle`

**Příprava:** Předvolba `health_data_source_hr` = `oura_ring`, `push` pro `hr` s odesláním z [`_offline`](#symbol-52aebb38e8a9c518) pod účtem 7, potom aktivní účet 8 a `flushPending` s odesláním do seznamu.

**Požadovaný assert contract:** `flushPending` vrátí prázdnou množinu, nic se neodešle a předvolba `WearablePriorityServerSync.prefKeyPending` je `null`.

**Meze:** Přepnutí účtu je jen změna ID v předvolbách. Vazba: případ ověřuje uchování volby priority zdroje a její odeslání; prahy alarmu se nevyhodnocují.

<a id="symbol-aa4c1fde8c5243e8"></a>
#### 2.9 Prázdný trezor a server s typem senzoru, pera a jednotkou: obnova zapíše 3 hodnoty a stav je OK

**ID:** `SYMBOL-aa4c1fde8c5243e8` · **Volání `test`:** ř. 340 · **Callback:** `342–366` · **Skupina:** [`main.@group:3`](#symbol-049cc7f602ed5819) · **Původní název:** `⭐ přeinstalace: prázdný trezor + server {dexcom, novopen6, mg/dL} ⇒ applied = 3 a obnova OK`

**Příprava:** Skutečný `UserSettingsService` nad prázdným trezorem z [`_trezor`](#symbol-38d7526efdd2d3fe); [`main.@group:3.serverMa`](#symbol-94ad9fec909928e7) se senzorem `dexcom`, perem `novopen6` a jednotkou `mg/dL`; [`AppSettingsSyncService.pull`](../mobile/obnova-nastaveni.md#symbol-0dd8c663025efac7).

**Požadovaný assert contract:** `pull` vrátí 3, gettery vrátí `dexcom`, `novopen6` a `mg/dL` a stav z [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e) je `ok`.

**Meze:** Atrapa `Dio` odpovídá na libovolnou cestu; adresa dotazu se nekontroluje. Komentář ř. 343–345 popisuje stav před opravou. Vazba: případ ověřuje obnovu nastavení ze serveru a stav obnovy; prahy se nevyhodnocují.

<a id="symbol-9662aadff262ed0c"></a>
#### 2.10 Selhaný zápis do trezoru se neohlásí jako úspěch obnovy

**ID:** `SYMBOL-9662aadff262ed0c` · **Volání `test`:** ř. 368 · **Callback:** `369–386` · **Skupina:** [`main.@group:3`](#symbol-049cc7f602ed5819) · **Původní název:** `⭐ zápis do trezoru selže ⇒ úspěch se NEOHLÁSÍ (restore_incomplete)`

**Příprava:** Trezor z [`_trezor`](#symbol-38d7526efdd2d3fe), jehož zápis klíče `sensor_type` selže; [`main.@group:3.serverMa`](#symbol-94ad9fec909928e7) se senzorem `dexcom`; `pull`.

**Požadovaný assert contract:** Stav obnovy není `ok`, `lastErrorCode` je `restore_incomplete` a `isKnownGood` je `false`.

**Meze:** Že „další pokus přijde“, dokládá jen `isKnownGood` rovné `false`; další pokus se nespouští. Vazba: případ ověřuje obnovu nastavení ze serveru a stav obnovy; prahy se nevyhodnocují.

<a id="symbol-d113680c5330606d"></a>
#### 2.11 Hodnotu, kterou telefon má, obnova nepřepíše

**ID:** `SYMBOL-d113680c5330606d` · **Volání `test`:** ř. 388 · **Callback:** `388–400` · **Skupina:** [`main.@group:3`](#symbol-049cc7f602ed5819) · **Původní název:** `hodnotu, kterou telefon má, obnova nepřepíše`

**Příprava:** Trezor z [`_trezor`](#symbol-38d7526efdd2d3fe) se senzorem `libre3`; [`main.@group:3.serverMa`](#symbol-94ad9fec909928e7) se senzorem `dexcom`; `pull`.

**Požadovaný assert contract:** `pull` vrátí 0, v trezoru zůstane `libre3` a `isKnownGood` je `true`.

**Meze:** Zkouší se jen klíč `sensor_type`. Vazba: případ ověřuje obnovu nastavení ze serveru a stav obnovy; prahy se nevyhodnocují.

<a id="symbol-9b7abf4d0c5f6286"></a>
#### 2.12 Bez klíče na serveru se nic nezapíše a obnova je OK

**ID:** `SYMBOL-9b7abf4d0c5f6286` · **Volání `test`:** ř. 402 · **Callback:** `402–413` · **Skupina:** [`main.@group:3`](#symbol-049cc7f602ed5819) · **Původní název:** `server klíč nemá ⇒ nic se nezapíše a obnova je OK`

**Příprava:** Prázdný trezor z [`_trezor`](#symbol-38d7526efdd2d3fe); [`main.@group:3.serverMa`](#symbol-94ad9fec909928e7) jen s `notif_low_threshold` 3,5 mmol/l; `pull`.

**Požadovaný assert contract:** Trezor nemá klíč `sensor_type` a `isKnownGood` je `true`.

**Meze:** Co se stane s prahem 3,5 mmol/l, se nekontroluje. Vazba: případ ověřuje obnovu nastavení ze serveru a stav obnovy; prahy se nevyhodnocují.

<a id="symbol-15c8a2d11809f58c"></a>
#### 2.13 Vynucený tep „vypnuto“ během běžícího „zapnuto“ odejde a poslední otisk je „vypnuto“

**ID:** `SYMBOL-15c8a2d11809f58c` · **Volání `test`:** ř. 448 · **Callback:** `450–477` · **Skupina:** [`main.@group:4`](#symbol-1bddece8a1d4d6b6) · **Původní název:** `⭐ force ZAPNUTO běží, přijde force VYPNUTO ⇒ odejdou oba, poslední otisk = VYPNUTO`

**Příprava:** První [`MonitorHeartbeatReporter.reportIfDue`](../mobile/monitor-heartbeat-reporter.md#symbol-1cf5817f728c3632) se snímkem `zapnuto` a `force: true`; po příchodu prvního požadavku druhé volání se snímkem `vypnuto` a `force: true`; potom se uvolní `drzPrvni`.

**Požadovaný assert contract:** Odejdou 2 požadavky, první s `monitoring_enabled` rovným `true`, poslední s `false`; uložený poslední otisk se rovná otisku snímku `vypnuto`.

**Meze:** Požadavky přijímá náhradní `MockClient`; nic neodchází do sítě. Komentář ř. 451–452 popisuje stav před opravou. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-f6139efd77a6ffe1"></a>
#### 2.14 Vypnutí a hned zapnutí odešle jen nejnovější stav

**ID:** `SYMBOL-f6139efd77a6ffe1` · **Volání `test`:** ř. 479 · **Callback:** `480–508` · **Skupina:** [`main.@group:4`](#symbol-1bddece8a1d4d6b6) · **Původní název:** `vypnu a hned zase zapnu ⇒ odejde jen nejnovější stav (ne planý „vypnuto")`

**Příprava:** Jako v případu 2.13, navíc třetí vynucené volání se snímkem `zapnuto` před uvolněním `drzPrvni`.

**Požadovaný assert contract:** Odejdou 2 požadavky, poslední s `monitoring_enabled` rovným `true`, a uložený otisk se rovná otisku snímku `zapnuto`.

**Meze:** Že mezistav „vypnuto“ neodejde, plyne jen z počtu požadavků; obsah prvního se nekontroluje. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-dfc38c5856e5e99d"></a>
#### 2.15 Běžný nevynucený tep při souběhu se zahodí

**ID:** `SYMBOL-dfc38c5856e5e99d` · **Volání `test`:** ř. 510 · **Callback:** `511–525` · **Skupina:** [`main.@group:4`](#symbol-1bddece8a1d4d6b6) · **Původní název:** `běžný (nevynucený) tep při souběhu se dál zahodí (baterie)`

**Příprava:** První vynucené volání se snímkem `zapnuto`; po příchodu prvního požadavku nevynucené volání se snímkem `vypnuto`, na které se čeká; potom uvolnění.

**Požadovaný assert contract:** Odejde jen 1 požadavek.

**Meze:** Důvod „baterie“ je jen v názvu. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-87e33356c106e936"></a>
#### 2.16 Odvolání souhlasu s hlášením pádů zastaví odeslání i zařazení dalšího pádu do fronty

**ID:** `SYMBOL-87e33356c106e936` · **Volání `test`:** ř. 568 · **Callback:** `570–589` · **Skupina:** [`main.@group:5`](#symbol-2c9478b65041ba63) · **Původní název:** `⭐ odvolám „Hlášení chyb a pádů" v Souhlasech ⇒ další pád se NEPOŠLE ani nezafrontí`

**Příprava:** Reporter z [`main.@group:5.reporter`](#symbol-53c1a91d165c0748); [`ConsentsRepository`](../mobile/souhlasy-data.md#symbol-df1db247180b8dc2) s atrapou API a zrcadlem souhlasu `updateConsent`. Udělení `crash_reports` (verze 5), chyba přes [`CrashReporter.recordError`](../mobile/hlaseni-padu.md#symbol-405f4da4d5ad7525), odvolání, další chyba a [`CrashReporter.flushQueue`](../mobile/hlaseni-padu.md#symbol-eb7df07705e252e3).

**Požadovaný assert contract:** Po udělení odejde 1 požadavek; po odvolání a dalším pádu zůstává počet 1 a předvolba `crash_report_queue` je `null`.

**Meze:** Volání `grant` a `revoke` jdou na atrapu API; server souhlasů se neúčastní. Komentář ř. 571–572 je historický. Vazba: případ ověřuje souhlas s hlášením pádů a odesílání hlášení; nejde o výpočet.

<a id="symbol-e1a3709ca94ffdca"></a>
#### 2.17 Hlášení přihlášeného nese hlavičku `Bearer` s přístupovým tokenem

**ID:** `SYMBOL-e1a3709ca94ffdca` · **Volání `test`:** ř. 591 · **Callback:** `592–601` · **Skupina:** [`main.@group:5`](#symbol-2c9478b65041ba63) · **Původní název:** `⭐ přihlášený ⇒ hlášení nese Bearer token (server ověří souhlas)`

**Příprava:** Reporter z [`main.@group:5.reporter`](#symbol-53c1a91d165c0748), `updateConsent(true)` a jedna chyba.

**Požadovaný assert contract:** Hlavička `authorization` jediného požadavku je `Bearer` se syntetickým tokenem reporteru (hodnota se neopisuje).

**Meze:** Že server souhlas ověří, uvádí jen název; server se nevolá. Vazba: případ ověřuje souhlas s hlášením pádů a odesílání hlášení; nejde o výpočet.

<a id="symbol-f38fd126a5a90bbe"></a>
#### 2.18 Stará textová hodnota `true` zrušeného přepínače v trezoru není souhlas

**ID:** `SYMBOL-f38fd126a5a90bbe` · **Volání `test`:** ř. 603 · **Callback:** `605–613` · **Skupina:** [`main.@group:5`](#symbol-2c9478b65041ba63) · **Původní název:** `⭐ stará hodnota zrušeného přepínače v Nastavení ('true') NENÍ souhlas`

**Příprava:** Trezor s klíčem `crash_reporting_enabled` = `true` (text), reporter z [`main.@group:5.reporter`](#symbol-53c1a91d165c0748) bez `updateConsent` a jedna chyba.

**Požadovaný assert contract:** Žádný požadavek neodejde.

**Meze:** Zkouší se jen tento klíč trezoru. Vazba: případ ověřuje souhlas s hlášením pádů a odesílání hlášení; nejde o výpočet.

<a id="symbol-a15af4e69ea1060d"></a>
#### 2.19 Odvolání načtené ze serveru vypne lokální kopii souhlasu

**ID:** `SYMBOL-a15af4e69ea1060d` · **Volání `test`:** ř. 615 · **Callback:** `616–635` · **Skupina:** [`main.@group:5`](#symbol-2c9478b65041ba63) · **Původní název:** `načtení souhlasů: server říká „odvoláno" ⇒ lokální kopie vypnuta`

**Příprava:** Reporter z [`main.@group:5.reporter`](#symbol-53c1a91d165c0748) s `updateConsent(true)`; stub `getStates` vrací souhlas `crash_reports` ve stavu `revoked`; `getSnapshot` repozitáře souhlasů a jedna chyba.

**Požadovaný assert contract:** Žádný požadavek neodejde.

**Meze:** Že zrcadlo volá právě `getSnapshot`, dokládá jen výsledek. Vazba: případ ověřuje souhlas s hlášením pádů a odesílání hlášení; nejde o výpočet.

<a id="symbol-ec8901ed31472967"></a>
#### 2.20 Odvolání během odesílání fronty zastaví zbytek fronty

**ID:** `SYMBOL-ec8901ed31472967` · **Volání `test`:** ř. 637 · **Callback:** `638–661` · **Skupina:** [`main.@group:5`](#symbol-2c9478b65041ba63) · **Původní název:** `⭐ odvolání během odesílání fronty zastaví i zbytek fronty`

**Příprava:** Fronta `crash_report_queue` se 3 shodnými položkami v předvolbách; reporter z [`main.@group:5.reporter`](#symbol-53c1a91d165c0748), jehož `priOdeslani` zavolá `updateConsent(false)`; `updateConsent(true)` a `flushQueue`.

**Požadovaný assert contract:** Odejde 1 požadavek a fronta v předvolbách je `null`.

**Meze:** Že se zbytek fronty zahodí, nikoli odloží, plyne jen z hodnoty `null` předvolby. Komentář ř. 639–640 je historický. Vazba: případ ověřuje souhlas s hlášením pádů a odesílání hlášení; nejde o výpočet.

<a id="symbol-d58c680403f43970"></a>
#### 2.21 Zdroj stránky Nastavení neobsahuje přepínač hlášení pádů

**ID:** `SYMBOL-d58c680403f43970` · **Volání `test`:** ř. 663 · **Callback:** `663–672` · **Skupina:** [`main.@group:5`](#symbol-2c9478b65041ba63) · **Původní název:** `⭐ Nastavení už přepínač hlášení pádů nemá (Q19 B)`

**Příprava:** Text `lib/presentation/pages/settings/settings_page.dart` relativně k pracovnímu adresáři, bez komentářů přes [`_bezKomentaru`](#symbol-21e2786ca96b50c9).

**Požadovaný assert contract:** Soubor existuje, text obsahuje `_BiometricAuthTile` a neobsahuje `settingsCrashReporting` ani `setCrashReportingEnabled`.

**Meze:** Textová kontrola zdroje; obrazovka se nevykresluje. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-a2e545f1cf82a66b"></a>
#### 2.22 Zdroj služby na pozadí s výběrem pro alarm neobsahuje odkazy na souhlas s pády

**ID:** `SYMBOL-a2e545f1cf82a66b` · **Volání `test`:** ř. 674 · **Callback:** `674–682` · **Skupina:** [`main.@group:5`](#symbol-2c9478b65041ba63) · **Původní název:** `⛔ alarmová cesta na souhlasu s pády nezávisí (DK11)`

**Příprava:** Text `lib/core/services/background_cgm_service.dart` bez komentářů přes [`_bezKomentaru`](#symbol-21e2786ca96b50c9).

**Požadovaný assert contract:** Soubor existuje, obsahuje `selectForAlarm` a neobsahuje `isCrashReportingEnabled`, `crash_reports` ani `CrashReporter`.

**Meze:** Textová kontrola jednoho souboru; nepřímá závislost přes jiný soubor by se nezachytila. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-c488a1d06df2cfb2"></a>
#### 2.23 Bloky `cloud-backup` i `device-transfer` vylučují domény `root`, `file`, `database`, `sharedpref` a `external` a nic nezahrnují

**ID:** `SYMBOL-c488a1d06df2cfb2` · **Volání `test`:** ř. 689 · **Callback:** `689–717` · **Skupina:** [`main.@group:6`](#symbol-04ca8526abcdd3cc) · **Původní název:** `⭐ cloud-backup i device-transfer vylučují všechny domény`

**Příprava:** Text `android/app/src/main/res/xml/data_extraction_rules.xml` bez XML komentářů.

**Požadovaný assert contract:** Soubor existuje; pro každý z bloků regulární výraz najde jeho obsah, ten obsahuje značku `exclude` s `path` rovným tečce pro každou z vyjmenovaných domén a neobsahuje `include`.

**Meze:** Textová kontrola: hledá se přesný zápis značky včetně mezer a pořadí atributů a vždy první výskyt bloku; jinak zapsaný ekvivalent by neprošel. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-93d5e121c50d1100"></a>
#### 2.24 Manifest zakazuje zálohu a odkazuje na pravidla extrakce dat

**ID:** `SYMBOL-93d5e121c50d1100` · **Volání `test`:** ř. 719 · **Callback:** `719–727` · **Skupina:** [`main.@group:6`](#symbol-04ca8526abcdd3cc) · **Původní název:** `manifest dál odkazuje na pravidla a má allowBackup=false`

**Příprava:** Text `android/app/src/main/AndroidManifest.xml` relativně k pracovnímu adresáři.

**Požadovaný assert contract:** Text obsahuje zápis `android:allowBackup` s hodnotou `false` a `android:dataExtractionRules` s odkazem `@xml/data_extraction_rules`.

**Meze:** Existence souboru se zvlášť nekontroluje a komentáře se neodstraňují, takže by prošel i zakomentovaný zápis. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-605751c8fea0df55"></a>
#### `_MockDio`

**ID:** `SYMBOL-605751c8fea0df55` · **Umístění:** `33` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `Dio`. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-049cc7f602ed5819), [`main.@group:3.@setUp:1`](#symbol-2e39acfbbde1e12f).

<a id="symbol-414a7615ea36abdf"></a>
#### `_MockSecureStorage`

**ID:** `SYMBOL-414a7615ea36abdf` · **Umístění:** `35` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `FlutterSecureStorage`. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nepoužívá přímo; používá ho helper [`_trezor`](#symbol-38d7526efdd2d3fe).

<a id="symbol-719eefdf33cb6eb2"></a>
#### `_MockConsentsApi`

**ID:** `SYMBOL-719eefdf33cb6eb2` · **Umístění:** `37` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ConsentsApiClient`. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:5`](#symbol-2c9478b65041ba63), [`main.@group:5.@setUp:1`](#symbol-e0cc725f1e9f4284).

<a id="symbol-38d7526efdd2d3fe"></a>
#### `_trezor`

**ID:** `SYMBOL-38d7526efdd2d3fe` · **Umístění:** `39–64` · **Role:** pomocná definice

Doc komentář na ř. 39, deklarace na ř. 40: založí [`_MockSecureStorage`](#symbol-414a7615ea36abdf) nad předanou mapou `store`. Stub `read` vrací hodnotu klíče z mapy, stub `write` hodnotu uloží (při `null` klíč odstraní) a pro klíč z množiny `selhaniZapisu` vyhodí výjimku, stub `delete` klíč odstraní. Výchozí `selhaniZapisu` je prázdná množina. Podle výskytu jména ve zdroji ho používají 4 z 24 případů modulu (č. 2.9, 2.10, 2.11, 2.12); dále helper [`main.@group:5.reporter`](#symbol-53c1a91d165c0748).

<a id="symbol-e519aa8e41ae8956"></a>
#### `_profilSPrioritou`

**ID:** `SYMBOL-e519aa8e41ae8956` · **Umístění:** `75–78` · **Role:** pomocná definice

Vrátí mapu profilu `data_source_preferences` → `cgm` s JSON tvarem předané volby priority CGM. Podle výskytu jména ve zdroji ho používá 6 z 24 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6).

<a id="symbol-52aebb38e8a9c518"></a>
#### `_offline`

**ID:** `SYMBOL-52aebb38e8a9c518` · **Umístění:** `80–82` · **Role:** pomocná definice

Simuluje nedostupný server: asynchronně vyhodí výjimku `offline` bez ohledu na tělo požadavku. Podle výskytu jména ve zdroji ho používá 7 z 24 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.7, 2.8).

<a id="symbol-21e2786ca96b50c9"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-21e2786ca96b50c9` · **Umístění:** `84–86` · **Role:** pomocná definice

Z textu odstraní blokové komentáře a vše od `//` do konce řádku a obojí nahradí mezerou. Text obsahující `//` uvnitř řetězce (například adresu) by se tím zkrátil také. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 2.21, 2.22).

<a id="symbol-5c7aa60ffea81374"></a>
#### `main`

**ID:** `SYMBOL-5c7aa60ffea81374` · **Umístění:** `88–729` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 6 skupin; volajícím je testovací framework.

<a id="symbol-5e08a4d6f13d773c"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5e08a4d6f13d773c` · **Volání:** ř. 94 · **Umístění:** `94–258` · **Role:** registrační kořen

Skupina `M33 — priorita CGM offline` registruje `setUp` a 6 případů (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6).

<a id="symbol-b0c1bf993e94a181"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-b0c1bf993e94a181` · **Volání:** ř. 95 · **Umístění:** `95–99` · **Role:** registrační kořen

Před každým případem skupiny nastaví mockované předvolby s aktivním účtem 7.

<a id="symbol-e57bb7251128b7b3"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e57bb7251128b7b3` · **Volání:** ř. 260 · **Umístění:** `260–317` · **Role:** registrační kořen

Skupina `M33 — priorita zdrojů wearables offline` registruje `setUp` a 2 případy (č. 2.7, 2.8).

<a id="symbol-2c5f67966b7f7d9e"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-2c5f67966b7f7d9e` · **Volání:** ř. 261 · **Umístění:** `261–265` · **Role:** registrační kořen

Před každým případem skupiny nastaví mockované předvolby s aktivním účtem 7.

<a id="symbol-049cc7f602ed5819"></a>
#### `main.@group:3`

**ID:** `SYMBOL-049cc7f602ed5819` · **Volání:** ř. 322 · **Umístění:** `322–414` · **Role:** registrační kořen

Skupina `M41 — obnova nastavení ze serveru` registruje `setUp` a 4 případy (č. 2.9, 2.10, 2.11, 2.12) a definuje lokální funkci [`main.@group:3.serverMa`](#symbol-94ad9fec909928e7). Deklaruje atrapu `Dio`.

<a id="symbol-94ad9fec909928e7"></a>
#### `main.@group:3.serverMa`

**ID:** `SYMBOL-94ad9fec909928e7` · **Umístění:** `325–333` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-049cc7f602ed5819)

Lokální helper skupiny: nastaví stub `dio.get`, který pro libovolnou cestu asynchronně vrátí odpověď 200 s tělem `settings` rovným předané mapě. Podle výskytu jména ve zdroji ho používají 4 z 24 případů modulu (č. 2.9, 2.10, 2.11, 2.12).

<a id="symbol-2e39acfbbde1e12f"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-2e39acfbbde1e12f` · **Volání:** ř. 335 · **Umístění:** `335–338` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné mockované předvolby a založí [`_MockDio`](#symbol-605751c8fea0df55).

<a id="symbol-1bddece8a1d4d6b6"></a>
#### `main.@group:4`

**ID:** `SYMBOL-1bddece8a1d4d6b6` · **Volání:** ř. 419 · **Umístění:** `419–526` · **Role:** registrační kořen

Skupina `M43 — vynucený tep při souběhu` registruje `setUp`, `tearDown` a 3 případy (č. 2.13, 2.14, 2.15). Deklaruje konstantní snímky `zapnuto` a `vypnuto` (monitoring zapnutý, vypnutý), seznam požadavků a `Completer` `drzPrvni` a `prvniDorazil`.

<a id="symbol-0b60f6c4b946e773"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-0b60f6c4b946e773` · **Volání:** ř. 427 · **Umístění:** `427–441` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné předvolby, prázdný seznam požadavků a nové `Completer`; [`MonitorHeartbeatReporter`](../mobile/monitor-heartbeat-reporter.md#symbol-71f96f0f8478e166) dostane `debugAccessToken` se syntetickým tokenem (neopisuje se) a `debugClient` = `MockClient`, který tělo požadavku dekóduje do seznamu, u prvního požadavku dokončí `prvniDorazil` a počká na `drzPrvni` a vrátí odpověď 200.

<a id="symbol-af76a933e3527fbb"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-af76a933e3527fbb` · **Volání:** ř. 443 · **Umístění:** `443–446` · **Role:** registrační kořen

Po každém případu skupiny vrátí `debugAccessToken` a `debugClient` na `null`.

<a id="symbol-2c9478b65041ba63"></a>
#### `main.@group:5`

**ID:** `SYMBOL-2c9478b65041ba63` · **Volání:** ř. 531 · **Umístění:** `531–683` · **Role:** registrační kořen

Skupina `M57 — souhlas s hlášením pádů` registruje `setUp` a 7 případů (č. 2.16, 2.17, 2.18, 2.19, 2.20, 2.21, 2.22) a definuje lokální funkci [`main.@group:5.reporter`](#symbol-53c1a91d165c0748). Deklaruje mapu trezoru, seznam požadavků a atrapu API souhlasů.

<a id="symbol-53c1a91d165c0748"></a>
#### `main.@group:5.reporter`

**ID:** `SYMBOL-53c1a91d165c0748` · **Umístění:** `536–545` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-2c9478b65041ba63)

Lokální helper skupiny: založí [`CrashReporter`](../mobile/hlaseni-padu.md#symbol-f2c85868271a9883) s `UserSettingsService` nad trezorem z [`_trezor`](#symbol-38d7526efdd2d3fe), klientem `MockClient`, který požadavek uloží do seznamu, volitelně počká na `priOdeslani` a vrátí odpověď 200, a s přístupovým tokenem (syntetická hodnota, neopisuje se). Podle výskytu jména ve zdroji ho používá 5 z 24 případů modulu (č. 2.16, 2.17, 2.18, 2.19, 2.20).

<a id="symbol-e0cc725f1e9f4284"></a>
#### `main.@group:5.@setUp:1`

**ID:** `SYMBOL-e0cc725f1e9f4284` · **Volání:** ř. 547 · **Umístění:** `547–566` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné předvolby, prázdný trezor a seznam požadavků, založí [`_MockConsentsApi`](#symbol-719eefdf33cb6eb2) a nastaví stuby `grant` a `revoke` s libovolnými argumenty, které asynchronně skončí bez chyby.

<a id="symbol-04ca8526abcdd3cc"></a>
#### `main.@group:6`

**ID:** `SYMBOL-04ca8526abcdd3cc` · **Volání:** ř. 688 · **Umístění:** `688–728` · **Role:** registrační kořen

Skupina `M66 — data_extraction_rules.xml` registruje 2 případy (č. 2.23, 2.24).

## Modul 3: `pizza_effect_reminder_service_test.dart`

**Zdroj:** `mobile/test/core/services/pizza_effect_reminder_service_test.dart`

Případy volají statické funkce [`PizzaEffectReminderService`](../mobile/pizza-pripominky.md#symbol-17ad543c9bf9b5b8) s náhradní notifikační bránou [`_FakeGateway`](#symbol-12c8bfb5df501119) (přes `gatewayOverride`) a mockovanými předvolbami; dotaz na server po změně porce nahrazuje `secondDoseLookupOverride`. Frontu naplánovaných oznámení ([`ScheduledNotificationQueue`](../mobile/fronta-planovanych-oznameni.md#symbol-b96962a73b265df5)) čte lokální funkce [`main.queue`](#symbol-72a1f6e1c44b2342). Doc komentář před `main` (ř. 11–22) popisuje podezření majitele (kotva času připomínky a vazba na záznam jídla) a obsahuje tvrzení o kontrole výše dávky, ke kterému je níže nález. Komentář bloku ř. 240–251 jmenuje pojistky skupiny dotazu na server. Konstanty klíčů předvoleb (ř. 26–32) a časy `meal0` (zítra 12:00 místního času) a `now0` (o 40 minut později) nemají vlastní identitu. Výši dávky stránka nehodnotí; hodnoty v U jsou literály testu nebo atrapy serveru.

### Dohledatelné test cases

<a id="symbol-51564ba87bc7255e"></a>
#### 3.1 Termín připomínky se počítá od času jídla, ne od „teď“

**ID:** `SYMBOL-51564ba87bc7255e` · **Volání `test`:** ř. 68 · **Callback:** `68–78` · **Skupina:** [`main.@group:1`](#symbol-01fbd4a4df7d26a5) · **Původní název:** `od času jídla, ne od „teď"`

**Příprava:** [`PizzaEffectReminderService.computeFireAt`](../mobile/pizza-pripominky.md#symbol-acf3ad29dc61e19b) s časem jídla `meal0`, zpožděním 60 minut a `now` rovným `now0`.

**Požadovaný assert contract:** Výsledek je `meal0` + 60 minut a rozdíl od času jídla je 60 minut.

**Meze:** Zkouší se jediné zpoždění; komentář ř. 75 uvádí příklad 12:00 + 60 minut při potvrzení ve 12:40. Vazba: [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md).

<a id="symbol-a8adb1337d8f79a3"></a>
#### 3.2 Bez času jídla se termín počítá od „teď“

**ID:** `SYMBOL-a8adb1337d8f79a3` · **Volání `test`:** ř. 80 · **Callback:** `80–87` · **Skupina:** [`main.@group:1`](#symbol-01fbd4a4df7d26a5) · **Původní název:** `bez času jídla → od „teď" (chování jako dřív)`

**Příprava:** `computeFireAt` bez času jídla, se zpožděním 45 minut a `now` rovným `now0`.

**Požadovaný assert contract:** Výsledek je `now` + 45 minut.

**Meze:** „Jako dřív“ je jen v názvu. Vazba: [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md).

<a id="symbol-3067b01a81c2e0c9"></a>
#### 3.3 Uplynulý termín u zpětně zadaného jídla vyjde co nejdřív

**ID:** `SYMBOL-3067b01a81c2e0c9` · **Volání `test`:** ř. 89 · **Callback:** `89–97` · **Skupina:** [`main.@group:1`](#symbol-01fbd4a4df7d26a5) · **Původní název:** `termín už uplynul (jídlo zpětně) → co nejdřív, ne nikdy`

**Příprava:** `computeFireAt` s jídlem 50 minut před `now` a zpožděním 30 minut.

**Požadovaný assert contract:** Výsledek je `now` + `PizzaEffectReminderService.minLead`.

**Meze:** Hodnotu `minLead` test nečte. Vazba: [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md).

<a id="symbol-9561534afe9f6456"></a>
#### 3.4 Naplánování uloží stav, jedinou položku fronty s ID 30 a budík

**ID:** `SYMBOL-9561534afe9f6456` · **Volání `test`:** ř. 101 · **Callback:** `102–127` · **Skupina:** [`main.@group:2`](#symbol-a0d798bc09b54b3f) · **Původní název:** `fireAt = jídlo + zpoždění; jedna položka id 30; budík nasazený`

**Příprava:** [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) s dávkou 2,5 U, zpožděním 60 minut, jídlem `meal0`, časem `now0`, vazbou `uuid-A`, porcí 1,0 a zdrojem `declared`.

**Požadovaný assert contract:** Předvolby: čas spuštění = `meal0` + 60 minut v milisekundách, zpoždění 60, dávka 2,5 a vazba `uuid-A`. Fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku s ID 30 a týmž časem a brána má pro ID 30 naplánovaný týž okamžik.

**Meze:** Text a titulek položky se nekontrolují. Vazba: [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md).

<a id="symbol-19ac85ecc091a166"></a>
#### 3.5 Úprava jiného jídla nic nezmění

**ID:** `SYMBOL-19ac85ecc091a166` · **Volání `test`:** ř. 141 · **Callback:** `141–153` · **Skupina:** [`main.@group:3`](#symbol-59bed4416517132c) · **Původní název:** `jiné jídlo → nic se nemění`

**Příprava:** [`main.@group:3.planA`](#symbol-d1e332c9889698ea), potom [`PizzaEffectReminderService.onMealEventEdited`](../mobile/pizza-pripominky.md#symbol-223a30108a233b4d) pro vazbu `uuid-JINE` s časem o hodinu později a porcí 3,0.

**Požadovaný assert contract:** Čas spuštění se nezmění, dávka zůstane 2,5 a fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku.

**Meze:** Zkouší se jediná cizí vazba. Vazba: případ ověřuje vazbu připomínky na záznam jídla; výše dávky se nehodnotí.

<a id="symbol-f01140a45af38a4a"></a>
#### 3.6 Změna času jídla přeplánuje termín od nového času a ponechá jedinou položku

**ID:** `SYMBOL-f01140a45af38a4a` · **Volání `test`:** ř. 155 · **Callback:** `156–182` · **Skupina:** [`main.@group:3`](#symbol-59bed4416517132c) · **Původní název:** `změna ČASU → nový termín od nového času jídla, stále JEDNA položka`

**Příprava:** [`main.@group:3.planA`](#symbol-d1e332c9889698ea), potom úprava vazby `uuid-A` na čas `meal0` + 20 minut s porcí 1,0.

**Požadovaný assert contract:** Čas spuštění = nový čas jídla + 60 minut; fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku s tímto časem, brána má 1 naplánovaný budík a pro ID 30 týž okamžik, dávka zůstane 2,5, příznak změny porce je `null` a text položky obsahuje `2,5 U`.

**Meze:** Text se kontroluje jen na podřetězec s dávkou; komentář ř. 180 o české desetinné čárce je historická poznámka. Vazba: [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md).

<a id="symbol-06f6cb29d1a1f615"></a>
#### 3.7 Změna porce zahodí číslo dávky a text vyzve ke kontrole; termín zůstane

**ID:** `SYMBOL-06f6cb29d1a1f615` · **Volání `test`:** ř. 184 · **Callback:** `185–206` · **Skupina:** [`main.@group:3`](#symbol-59bed4416517132c) · **Původní název:** `změna PORCE → číslo se ZAHODÍ, text říká „ověřte", termín stejný`

**Příprava:** [`main.@group:3.planA`](#symbol-d1e332c9889698ea), potom úprava vazby `uuid-A` se stejným časem a porcí 2,0, bez `mealId`.

**Požadovaný assert contract:** Čas spuštění se nezmění, dávka je `null`, příznak změny porce je `true` a fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku; titulek obsahuje `Pizza dávka`, text neobsahuje `Obvyklá druhá dávka` ani jednotku `U` za mezerou na konci řádku a obsahuje `Porce jídla se po naplánování změnila`.

**Meze:** Že se text ptá „ověřte“, uvádí jen název; aserce hledají jen uvedené podřetězce. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-26b23e7797ccbeed"></a>
#### 3.8 Po termínu úprava jídla nic nepřeplánuje

**ID:** `SYMBOL-26b23e7797ccbeed` · **Volání `test`:** ř. 208 · **Callback:** `208–228` · **Skupina:** [`main.@group:3`](#symbol-59bed4416517132c) · **Původní název:** `po termínu (už doručeno) → úprava jídla nic nepřeplánuje`

**Příprava:** [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) s časem jídla i `now` 3 hodiny před skutečným časem (dávka 2,5 U, zpoždění 60 minut, vazba `uuid-A`, porce 1,0); potom úprava vazby `uuid-A` na `DateTime.now()` s porcí 5,0.

**Požadovaný assert contract:** Čas spuštění se nezmění a dávka zůstane 2,5.

**Meze:** Doc komentář ř. 36–37 tvrdí, že všechna data testu leží v budoucnu, protože brána odmítá minulost; tento případ ale záměrně plánuje do minulosti (ř. 210–215). Platí kód (FIND-D3-1931). Že připomínka byla „už doručena“, se nekontroluje; náhradní brána minulý čas jen odmítne. Vazba: případ ověřuje vazbu připomínky na záznam jídla; výše dávky se nehodnotí.

<a id="symbol-caf17f461c076ead"></a>
#### 3.9 Odklad nepřepíše zpoždění od jídla ani vazbu

**ID:** `SYMBOL-caf17f461c076ead` · **Volání `test`:** ř. 230 · **Callback:** `230–237` · **Skupina:** [`main.@group:3`](#symbol-59bed4416517132c) · **Původní název:** `odklad (snooze) nepřepíše zpoždění od jídla`

**Příprava:** [`main.@group:3.planA`](#symbol-d1e332c9889698ea), potom [`PizzaEffectReminderService.snooze`](../mobile/pizza-pripominky.md#symbol-3fec70c49247b455).

**Požadovaný assert contract:** Zpoždění v předvolbách zůstane 60, vazba `uuid-A` zůstane a fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku.

**Meze:** Nový čas spuštění po odkladu se nekontroluje. Vazba: případ ověřuje vazbu připomínky na záznam jídla; výše dávky se nehodnotí.

<a id="symbol-1ebd1150c286b15f"></a>
#### 3.10 Bez odpovědi serveru po změně porce zůstane připomínka bez čísla a s výzvou ke kontrole

**ID:** `SYMBOL-1ebd1150c286b15f` · **Volání `test`:** ř. 303 · **Callback:** `304–332` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⭐ POJISTKA 1 — server NEODPOVĚDĚL ⇒ v připomínce NENÍ žádné číslo a stojí tam „ověřte dávku"`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) s chybou `offline`; úprava vazby `uuid-A` na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Server se zeptal na porci 2,0; dávka je `null`, příznak změny porce `true` a příznak přepočtu `null`; fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku s titulkem obsahujícím `Pizza dávka`, text neobsahuje `Obvyklá druhá dávka`, obsahuje `Porce jídla se po naplánování změnila` a `Rozhodněte podle glykémie` a neobsahuje mezeru následovanou `U` ani `2,5` či `2.5`.

**Meze:** Že „neodpověděl“, se modeluje výjimkou z náhradního dotazu. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-7d48daa9481b6cd7"></a>
#### 3.11 Pozdní odpověď serveru se nepoužije a připomínka zůstane bez čísla

**ID:** `SYMBOL-7d48daa9481b6cd7` · **Volání `test`:** ř. 334 · **Callback:** `335–360` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⚠️ POJISTKA 2 — timeout (pomalá odpověď) ⇒ nespadne to a připomínka zůstává naplánovaná bez čísla`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) vrátí přepočtený výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) s dávkou 5,0 U až po 600 ms (čekání na server je zkrácené v `setUp`); úprava na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Server se zeptal jednou; dávka je `null`, fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku s časem rovným uloženému času spuštění, titulek obsahuje `Pizza dávka` a text neobsahuje `Obvyklá druhá dávka`.

**Meze:** Že „nespadne“, dokládá jen doběhnutí bez výjimky. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-cb595f15b17f73eb"></a>
#### 3.12 Připomínka je ve frontě dřív, než se jde na server

**ID:** `SYMBOL-cb595f15b17f73eb` · **Volání `test`:** ř. 362 · **Callback:** `363–397` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⛔ POJISTKA 3 — připomínka je ve frontě UŽ PŘED dotazem na server (notifikace na síť nečeká)`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) s přepočteným výsledkem 5,0 U a s `onCall`, který znovu načte předvolby a uloží si frontu a dávku v okamžiku dotazu; úprava na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Server se zeptal jednou; v okamžiku dotazu má fronta 1 položku s ID 30, titulkem s `Pizza dávka` a textem bez `Obvyklá druhá dávka` a dávka je `null`.

**Meze:** Stav se pozoruje uvnitř náhradního dotazu, ne na skutečné síti. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-45181f3d0bed7b32"></a>
#### 3.13 Nepřepočtený průměr ze serveru se nepřijme

**ID:** `SYMBOL-45181f3d0bed7b32` · **Volání `test`:** ř. 399 · **Callback:** `400–417` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⛔ server vrátí NEPŘEPOČTENÝ průměr (unscaled_*) ⇒ číslo se NEPŘIJME`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) vrátí výsledek se základem `noPortionContext` a dávkou 2,5 U; úprava na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Dávka je `null` a text položky z [`main.queue`](#symbol-72a1f6e1c44b2342) neobsahuje `2.5` ani `2,5`.

**Meze:** Že jde o „unscaled_*“, uvádí jen název; hodnotu konstanty `SecondDoseBasis.noPortionContext` test nečte. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-0f4e92ea284b1b8f"></a>
#### 3.14 Číslo, které server vědomě nevydal, se nepřijme

**ID:** `SYMBOL-0f4e92ea284b1b8f` · **Volání `test`:** ř. 419 · **Callback:** `420–448` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⛔ server číslo VĚDOMĚ nevydal (hidden_*) ⇒ zůstává bez čísla`

**Příprava:** Pro každý ze základů `outOfMeasuredRange`, `aboveAbsoluteMax` a `belowMinimum`: nové předvolby a brána, [`main.@group:4.planA`](#symbol-5803ffaeac074c56), [`main.@group:4.spy`](#symbol-14602baf3859ee3a) s dávkou 9,9 U a úprava na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Pro každý základ je dávka `null` a text položky neobsahuje `9.9` ani `9,9`.

**Meze:** Že tyto základy odpovídají „hidden_*“, uvádí jen název. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-010a9b4c20fa84a6"></a>
#### 3.15 Číslo přepočtené pro novou porci nahradí prázdno a text uvede přepočet

**ID:** `SYMBOL-010a9b4c20fa84a6` · **Volání `test`:** ř. 450 · **Callback:** `451–484` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⭐ server vydal číslo PRO TUHLE porci ⇒ nahradí prázdno a řekne, že je přepočtené`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) vrátí základ `scaledToPortion` s dávkou 5,0 U; úprava na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Server se zeptal pro jídlo 77 a porci 2,0; dávka je 5,0, příznak změny porce `null`, příznak přepočtu `true`, vazba `uuid-A` a porce 2,0; fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku s titulkem `Pizza dávka` a textem s `Obvyklá druhá dávka: 5,0 U`, bez `Doporučeno` a s `přepočteno`; brána má 1 budík a pro ID 30 uložený čas spuštění.

**Meze:** Výši dávky stránka nehodnotí; 5,0 U je hodnota atrapy serveru, kterou případ jen převezme. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-a25dd12fb758f557"></a>
#### 3.16 Přepočtené číslo nad obvyklým maximem se přijme a text upozorní

**ID:** `SYMBOL-a25dd12fb758f557` · **Volání `test`:** ř. 486 · **Callback:** `487–516` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⭐ B8.4 (2026-10-02): číslo NAD osobním maximem (scaled_above_usual_max) je přepočtené ⇒ přijme se a text upozorní`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) vrátí [`DelayedAbsorptionInfo.fromJson`](../mobile/pozdni-vzestup-model-klient.md#symbol-5c249a131a9cd3be) se základem `aboveUsualMax`, dávkou 5,0 U, 4 vzorky, obvyklým maximem 4,0 U a příznakem nad maximem; úprava na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Dávka je 5,0; text položky obsahuje `Obvyklá druhá dávka: 5,0 U (z 4 jídel).` a `(max. 4,0 U)`.

**Meze:** Výši dávky ani maxima stránka nehodnotí. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-44b4c3148b00bc3e"></a>
#### 3.17 Jen posun času bez změny porce se serveru neptá

**ID:** `SYMBOL-44b4c3148b00bc3e` · **Volání `test`:** ř. 518 · **Callback:** `518–534` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⛔ jen posun ČASU (porce stejná) ⇒ server se NEPTÁ`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) s přepočteným výsledkem 5,0 U; úprava na čas `meal0` + 20 minut se stejnou porcí 1,0 a ID jídla 77.

**Požadovaný assert contract:** Server se nezeptal a dávka zůstane 2,5.

**Meze:** Nový čas spuštění se zde nekontroluje. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-04bec882538e2c64"></a>
#### 3.18 Bez ID jídla se číslo jen zahodí a server se neptá

**ID:** `SYMBOL-04bec882538e2c64` · **Volání `test`:** ř. 536 · **Callback:** `536–552` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⛔ bez mealId ⇒ chování jako do 2026-09-22 (jen se zahodí)`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) s přepočteným výsledkem 5,0 U; úprava na porci 2,0 bez `mealId`.

**Požadovaný assert contract:** Server se nezeptal, dávka je `null` a příznak změny porce `true`.

**Meze:** „Jako do 2026-09-22“ je jen v názvu. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-425d8cd5b6d89129"></a>
#### 3.19 Odpověď na starou porci se zahodí, když se porce mezitím změní znovu

**ID:** `SYMBOL-425d8cd5b6d89129` · **Volání `test`:** ř. 554 · **Callback:** `555–583` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⛔ mezitím se porce změnila ZNOVU ⇒ odpověď na starou porci se zahodí`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); `secondDoseLookupOverride` během dotazu uloží další úpravu na porci 3,0 bez ID jídla a pak vrátí přepočtený výsledek s dávkou 5,0 U; úprava na porci 2,0 s ID jídla 77.

**Požadovaný assert contract:** Porce v předvolbách je 3,0, dávka `null` a text položky neobsahuje `5.0` ani `5,0`.

**Meze:** Souběh se modeluje vnořenou úpravou uvnitř náhradního dotazu. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-8df2f061ce35b6d6"></a>
#### 3.20 Přepočtené číslo i vysvětlení přežijí restart bez dalšího dotazu

**ID:** `SYMBOL-8df2f061ce35b6d6` · **Volání `test`:** ř. 585 · **Callback:** `586–607` · **Skupina:** [`main.@group:4`](#symbol-80d07e5796a6f60b) · **Původní název:** `⛔ číslo přežije restart appky i s vysvětlením (bez dalšího dotazu)`

**Příprava:** [`main.@group:4.planA`](#symbol-5803ffaeac074c56); [`main.@group:4.spy`](#symbol-14602baf3859ee3a) s přepočteným výsledkem 5,0 U; úprava na porci 2,0 s ID jídla 77; potom [`PizzaEffectReminderService.checkPendingOnStartup`](../mobile/pizza-pripominky.md#symbol-d0c094653c2db95a).

**Požadovaný assert contract:** Server se zeptal jednou; fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku s textem obsahujícím `5,0 U` a `přepočteno`.

**Meze:** „Restart“ je jen volání `checkPendingOnStartup` ve stejném procesu. Vazba: [CALC-PIZZA-PORTION-REFRESH](../../technika/pizza-pripominky.md).

<a id="symbol-f9ab3417a45a0b9c"></a>
#### 3.21 Smazání jídla zruší stav, frontu i budík

**ID:** `SYMBOL-f9ab3417a45a0b9c` · **Volání `test`:** ř. 611 · **Callback:** `611–629` · **Skupina:** [`main.@group:5`](#symbol-b6c89cfd489c9691) · **Původní název:** `smazané jídlo → stav pryč, fronta prázdná, budík zrušený`

**Příprava:** [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) (2,5 U, 60 minut, jídlo `meal0`, `now` o 5 minut později, vazba `uuid-A`, porce 1,0), potom [`PizzaEffectReminderService.onMealEventDeleted`](../mobile/pizza-pripominky.md#symbol-b4c91201eed9b0f0) pro `uuid-A`.

**Požadovaný assert contract:** Čas spuštění, dávka i vazba jsou `null`, fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) je prázdná, brána nemá naplánovaný budík, mezi zrušenými je ID 30 a předvolba `ExactAlarmScheduler.armedPrefix` + 30 je `null`.

**Meze:** Zkouší se jediné naplánované jídlo. Vazba: případ ověřuje vazbu připomínky na záznam jídla; výše dávky se nehodnotí.

<a id="symbol-4985feebd0d41f9d"></a>
#### 3.22 Smazání jiného jídla připomínku ponechá

**ID:** `SYMBOL-4985feebd0d41f9d` · **Volání `test`:** ř. 631 · **Callback:** `631–645` · **Skupina:** [`main.@group:5`](#symbol-b6c89cfd489c9691) · **Původní název:** `smazání JINÉHO jídla → připomínka zůstává`

**Příprava:** Totéž naplánování a smazání vazby `uuid-B`.

**Požadovaný assert contract:** Čas spuštění zůstane, fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku a seznam zrušených je prázdný.

**Meze:** Obsah položky se nekontroluje. Vazba: případ ověřuje vazbu připomínky na záznam jídla; výše dávky se nehodnotí.

<a id="symbol-8d885e8a30aed893"></a>
#### 3.23 Opakované naplánování téhož jídla dá jedinou položku a jediný budík

**ID:** `SYMBOL-8d885e8a30aed893` · **Volání `test`:** ř. 649 · **Callback:** `650–664` · **Skupina:** [`main.@group:6`](#symbol-eb735b840f652c62) · **Původní název:** `dvojí naplánování téhož jídla = jedna položka (id 30 se nahradí)`

**Příprava:** [`PizzaEffectReminderService.scheduleForTest`](../mobile/pizza-pripominky.md#symbol-7badf964b1a55c0a) opakovaně se stejnými parametry (2,5 U, 60 minut, jídlo `meal0`, `now` o 5 minut později, vazba `uuid-A`, porce 1,0).

**Požadovaný assert contract:** Fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku a brána 1 naplánovaný budík.

**Meze:** Že se nahradí právě ID 30, uvádí jen název. Vazba: [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md).

<a id="symbol-284453d895350293"></a>
#### 3.24 Pizza připomínka nesahá na cizí položku fronty s ID 42

**ID:** `SYMBOL-284453d895350293` · **Volání `test`:** ř. 666 · **Callback:** `666–690` · **Skupina:** [`main.@group:6`](#symbol-eb735b840f652c62) · **Původní název:** `pizza fronta nesahá na nic jiného než id 30`

**Příprava:** [`ScheduledNotificationQueue.enqueue`](../mobile/fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518) s cizí položkou ID 42 (tlak, o 20 hodin později, náhradní brána), potom `scheduleForTest` bez dávky pro `uuid-A` a jeho smazání.

**Požadovaný assert contract:** Fronta z [`main.queue`](#symbol-72a1f6e1c44b2342) má 1 položku s ID 42 a brána má naplánované jen ID 42.

**Meze:** Zkouší se jediná cizí položka. Vazba: případ ověřuje vazbu připomínky na záznam jídla; výše dávky se nehodnotí.

### Vlastní pomocné definice a registrace

<a id="symbol-509cf7ec3629cdb7"></a>
#### `main`

**ID:** `SYMBOL-509cf7ec3629cdb7` · **Umístění:** `11–692` · **Role:** registrační kořen

Doc komentář na ř. 11–22, deklarace na ř. 23. Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje konstanty klíčů předvoleb, náhradní bránu a časy `meal0` a `now0`. Lokální `void main()` registruje `setUp`, `tearDown` a 6 skupin a definuje lokální funkci [`main.queue`](#symbol-72a1f6e1c44b2342); volajícím je testovací framework. Doc komentář (ř. 21–22) tvrdí, že ani jeden test nekontroluje výši dávky; aserce případů 3.4–3.6, 3.8, 3.15–3.17 a 3.20 přitom požadují konkrétní uloženou hodnotu dávky v U nebo text oznámení s ní (ř. 119, 151, 178, 181, 227, 467, 479, 512, 514, 515, 533, 604). Platí kód (FIND-D3-1930). Druhá část komentáře, že soubor číslo nepřepočítává, kódu odpovídá: hodnoty pocházejí z parametru plánu nebo z atrapy serveru.

<a id="symbol-98ce7adb7fb06788"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-98ce7adb7fb06788` · **Volání:** ř. 42 · **Umístění:** `42–50` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby, zruší jejich statickou instanci, založí [`_FakeGateway`](#symbol-12c8bfb5df501119) a nastaví ji jako `gatewayOverride`; čekání na server zkrátí na 120 ms (`serverLookupTimeout`).

<a id="symbol-41ea748a8e2ef36f"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-41ea748a8e2ef36f` · **Volání:** ř. 52 · **Umístění:** `52–57` · **Role:** registrační kořen

Po každém případu vrátí `gatewayOverride` a `secondDoseLookupOverride` na `null` a `serverLookupTimeout` na `defaultServerLookupTimeout`.

<a id="symbol-72a1f6e1c44b2342"></a>
#### `main.queue`

**ID:** `SYMBOL-72a1f6e1c44b2342` · **Umístění:** `59–63` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-509cf7ec3629cdb7)

Lokální helper: přečte z předvoleb frontu naplánovaných oznámení (`ScheduledNotificationQueue.kQueueKey`) a vrátí ji jako seznam map; chybějící nebo prázdný text dá prázdný seznam. Podle výskytu jména ve zdroji ho používá 18 z 24 případů modulu (č. 3.4, 3.5, 3.6, 3.7, 3.9, 3.10, 3.11, 3.12, 3.13, 3.14, 3.15, 3.16, 3.19, 3.20, 3.21, 3.22, 3.23, 3.24).

<a id="symbol-01fbd4a4df7d26a5"></a>
#### `main.@group:1`

**ID:** `SYMBOL-01fbd4a4df7d26a5` · **Volání:** ř. 65 · **Umístění:** `65–98` · **Role:** registrační kořen

Skupina `computeFireAt — kotva je čas JÍDLA, jednotky minuty` registruje 3 případy (č. 3.1, 3.2, 3.3). Deklaruje `now` rovné `now0`.

<a id="symbol-a0d798bc09b54b3f"></a>
#### `main.@group:2`

**ID:** `SYMBOL-a0d798bc09b54b3f` · **Volání:** ř. 100 · **Umístění:** `100–128` · **Role:** registrační kořen

Skupina `naplánování — stav + fronta + budík` registruje 1 případ (č. 3.4).

<a id="symbol-59bed4416517132c"></a>
#### `main.@group:3`

**ID:** `SYMBOL-59bed4416517132c` · **Volání:** ř. 130 · **Umístění:** `130–238` · **Role:** registrační kořen

Skupina `úprava jídla → přeplánování` registruje 5 případů (č. 3.5, 3.6, 3.7, 3.8, 3.9) a definuje lokální funkci [`main.@group:3.planA`](#symbol-d1e332c9889698ea).

<a id="symbol-d1e332c9889698ea"></a>
#### `main.@group:3.planA`

**ID:** `SYMBOL-d1e332c9889698ea` · **Umístění:** `131–139` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-59bed4416517132c)

Lokální helper skupiny: naplánuje přes `scheduleForTest` připomínku s dávkou 2,5 U, zpožděním 60 minut, časem jídla `meal0`, časem `now0`, vazbou `uuid-A`, porcí 1,0 a zdrojem `detected`. Podle výskytu jména ve zdroji ho používají 4 z 24 případů modulu (č. 3.5, 3.6, 3.7, 3.9).

<a id="symbol-80d07e5796a6f60b"></a>
#### `main.@group:4`

**ID:** `SYMBOL-80d07e5796a6f60b` · **Volání:** ř. 253 · **Umístění:** `253–608` · **Role:** registrační kořen

Skupina `změna porce → dotaz na server` registruje 11 případů (č. 3.10, 3.11, 3.12, 3.13, 3.14, 3.15, 3.16, 3.17, 3.18, 3.19, 3.20) a definuje lokální funkce [`main.@group:4.view`](#symbol-c49ffe263d70162a), [`main.@group:4.planA`](#symbol-5803ffaeac074c56), [`main.@group:4.spy`](#symbol-14602baf3859ee3a). Komentář bloku před skupinou (ř. 241–251) jmenuje pojistky, které skupina hlídá.

<a id="symbol-c49ffe263d70162a"></a>
#### `main.@group:4.view`

**ID:** `SYMBOL-c49ffe263d70162a` · **Umístění:** `256–267` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-80d07e5796a6f60b)

Doc komentář na ř. 254–255 (před rozsahem identity): sestaví [`DelayedAbsorptionInfo.fromJson`](../mobile/pozdni-vzestup-model-klient.md#symbol-5c249a131a9cd3be) z mapy odpovědi serveru s příznakem detekce, zpožděním 60 minut, zdrojem `detected`, předanou dávkou (`avg_second_dose`) a základem (`second_dose_basis`), 4 vzorky a násobkem porce 2,0. Podle výskytu jména ve zdroji ho používá 9 z 24 případů modulu (č. 3.11, 3.12, 3.13, 3.14, 3.15, 3.17, 3.18, 3.19, 3.20).

<a id="symbol-5803ffaeac074c56"></a>
#### `main.@group:4.planA`

**ID:** `SYMBOL-5803ffaeac074c56` · **Umístění:** `269–277` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-80d07e5796a6f60b)

Lokální helper skupiny se stejným naplánováním jako ve skupině 3: dávka 2,5 U, zpoždění 60 minut, jídlo `meal0`, čas `now0`, vazba `uuid-A`, porce 1,0 a zdroj `detected`. Podle výskytu jména ve zdroji ho používá 11 z 24 případů modulu (č. 3.10, 3.11, 3.12, 3.13, 3.14, 3.15, 3.16, 3.17, 3.18, 3.19, 3.20).

<a id="symbol-14602baf3859ee3a"></a>
#### `main.@group:4.spy`

**ID:** `SYMBOL-14602baf3859ee3a` · **Umístění:** `280–301` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-80d07e5796a6f60b)

Doc komentář na ř. 279 (před rozsahem identity): nastaví `secondDoseLookupOverride` na funkci, která zapíše porci a ID jídla, volitelně zavolá `onCall`, při kladném `delay` počká, při zadaném `failWith` vyhodí chybu a jinak vrátí výsledek `answer()`. Vrátí záznam se seznamy `portions` a `mealIds`. Podle výskytu jména ve zdroji ho používá 10 z 24 případů modulu (č. 3.10, 3.11, 3.12, 3.13, 3.14, 3.15, 3.16, 3.17, 3.18, 3.20).

<a id="symbol-b6c89cfd489c9691"></a>
#### `main.@group:5`

**ID:** `SYMBOL-b6c89cfd489c9691` · **Volání:** ř. 610 · **Umístění:** `610–646` · **Role:** registrační kořen

Skupina `smazání jídla → zrušení` registruje 2 případy (č. 3.21, 3.22).

<a id="symbol-eb735b840f652c62"></a>
#### `main.@group:6`

**ID:** `SYMBOL-eb735b840f652c62` · **Volání:** ř. 648 · **Umístění:** `648–691` · **Role:** registrační kořen

Skupina `regrese — dedup a alarmová cesta` registruje 2 případy (č. 3.23, 3.24).

<a id="symbol-12c8bfb5df501119"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-12c8bfb5df501119` · **Umístění:** `694–722` · **Role:** atrapa nebo třída na oko

Náhradní notifikační brána implementující `NotificationGateway`: seznam zobrazených ID, mapa naplánovaných časů podle ID a seznam zrušených ID. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 3.14); dále registrace [`main`](#symbol-509cf7ec3629cdb7), [`main.@setUp:1`](#symbol-98ce7adb7fb06788).

<a id="symbol-e7a46aa20f582e36"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-e7a46aa20f582e36` · **Umístění:** `699–700` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-12c8bfb5df501119)

Zapíše ID do seznamu zobrazených.

<a id="symbol-2dd7407e35019455"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-2dd7407e35019455` · **Umístění:** `702–712` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-12c8bfb5df501119)

Čas, který není po `DateTime.now()`, odmítne (`false`); jinak ho uloží pod ID a vrátí `true`.

<a id="symbol-6d0fcd2d7176baad"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-6d0fcd2d7176baad` · **Umístění:** `714–718` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-12c8bfb5df501119)

Odstraní ID z naplánovaných a zapíše ho mezi zrušená.

<a id="symbol-c93c83789cff5dad"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-c93c83789cff5dad` · **Umístění:** `720–721` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-12c8bfb5df501119)

Vrátí množinu klíčů naplánovaných.

## Modul 4: `pollery_priorita_llu_2026_09_25_test.dart`

**Zdroj:** `mobile/test/core/services/pollery_priorita_llu_2026_09_25_test.dart`

Případy ověřují [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) a [`DexcomShareService`](../mobile/dexcom-share-sluzba.md#symbol-78065ff0a6aca23e) s náhradním HTTP adaptérem [`_FakeHttp`](#symbol-a6d6afc849e6162a) (odpovědi Abbott z [`_abbott`](#symbol-815704c5df34fceb), Dexcom z [`_dexcom`](#symbol-085b063e139cda54) nebo vlastní funkce) a lokální databází na oko [`_FakeDao`](#symbol-bdca1112b7293973); volání alarmu zapisuje [`_recorder`](#symbol-c0a7a8c25d636570). Dále volají [`ForegroundCgmAlarm.decide`](../mobile/librelinkup-sluzba.md#symbol-311fbd8c3153a30f), [`trendRateForAlarm`](../mobile/cgm-rychlost.md#symbol-ea995ef2b0fe03d7), [`pickLluConnection`](../mobile/librelinkup-sluzba.md#symbol-af5e74c10752cf41) a další funkce LibreLinkUp a `SettingsCubit` s atrapami. Konstanty `_graphRe`, `_email`, `_ty`, `_kamarad` a `_dexAccount` (ř. 224–271) a řada `_pokles` (ř. 309–321: od nejnovějšího 5,0, 5,0, 5,3 až 7,1 mmol/l po 60 s) nemají vlastní identitu. Přihlašovací e-mail, hesla, ID účtu Dexcom, ID relace a tokeny jsou syntetické a neopisují se; jména lidí v účtu LibreLinkUp jsou syntetická a stránka je neuvádí. Sdílený pomocník `createMockUserSettingsService` z `test/helpers/mock_user_settings_service.dart` se v této dávce nečetl. Hlavička souboru (ř. 1–25) jmenuje nálezy a odkazuje na záznam, který se nečetl.

### Dohledatelné test cases

<a id="symbol-130e191aafb0d118"></a>
#### 4.1 Kontrola testu: dvoubodový vzorec nad nejnovějšími body řady vyjde jako „pomalu“

**ID:** `SYMBOL-130e191aafb0d118` · **Volání `test`:** ř. 332 · **Callback:** `333–338` · **Skupina:** [`main.@group:1`](#symbol-a9126a6d13f3f284) · **Původní název:** `kontrola testu: dvoubodový výpočet (do 25. 9.) o tomtéž poklesu mlčí`

**Příprava:** Rozdíl nejnovějšího a druhého bodu řady `_pokles` dělený 1 minutou.

**Požadovaný assert contract:** [`_kategorie`](#symbol-ac2a0cf1b495e1fb) výsledku je `pomalu`.

**Meze:** Vzorec je zapsaný přímo v testu (ř. 334–336); produkční kód se nevolá. Vazba: případ počítá dvoubodový rozdíl přímo v testu; produkční výpočet se nevolá.

<a id="symbol-28d45e6dbc984f74"></a>
#### 4.2 Tentýž pokles dá v popředí i na pozadí stejnou rychlost a kategorii „rychlý pokles“

**ID:** `SYMBOL-28d45e6dbc984f74` · **Volání `test`:** ř. 340 · **Callback:** `341–373` · **Skupina:** [`main.@group:1`](#symbol-a9126a6d13f3f284) · **Původní název:** `⭐ tentýž pokles v popředí i na pozadí ⇒ ⏬ rychlý pokles v obou`

**Příprava:** Časy řady `_pokles` po 1 minutě od `t0` (čas z [`_ted`](#symbol-902aa12fff70c648) mínus 30 s). Pozadí: [`trendRateForAlarm`](../mobile/cgm-rychlost.md#symbol-ea995ef2b0fe03d7) nad celou řadou. Popředí: [`ForegroundCgmAlarm.decide`](../mobile/librelinkup-sluzba.md#symbol-311fbd8c3153a30f) pro zdroj LibreLinkUp s nejnovějším bodem jako právě staženým, ostatními body jako nedávnými řádky a `now` = `t0` + 30 s.

**Požadovaný assert contract:** Popředí řídí alarm (`drives`), rychlost pozadí není `null`, rychlosti se shodují s tolerancí 1e-9 a kategorie z [`_kategorie`](#symbol-ac2a0cf1b495e1fb) je pro popředí i pozadí `rychlý pokles`.

**Meze:** Výchozí prahy kategorií test nečte; alarm se nespouští. Vazba: [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md#alarmova-pojistka).

<a id="symbol-ee8d44e18fb060bb"></a>
#### 4.3 Čerstvě spuštěný poller Libre předá alarmu trend z řady v databázi

**ID:** `SYMBOL-ee8d44e18fb060bb` · **Volání `test`:** ř. 375 · **Callback:** `376–400` · **Skupina:** [`main.@group:1`](#symbol-a9126a6d13f3f284) · **Původní název:** `⭐ NOC/popředí: Libre poller (čerstvě spuštěný) ⇒ alarm dostane rychlost „3 proti 3" z řady v DB`

**Příprava:** [`_FakeDao`](#symbol-bdca1112b7293973) se staršími body `_pokles` jako řádky `libre_api` po 1 minutě; atrapa Abbott z [`_abbott`](#symbol-815704c5df34fceb) s jediným člověkem a nejnovějším bodem v `t0`; služba LibreLinkUp nad [`_dio`](#symbol-c5076295a6518a00) s alarmem do [`_recorder`](#symbol-c0a7a8c25d636570); přihlášení se syntetickými údaji, načtení lidí, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Přihlášení i načtení lidí vrátí `true`; zapíše se právě 1 alarm s trendem, který není `null`, v kategorii `rychlý pokles` z [`_kategorie`](#symbol-ac2a0cf1b495e1fb) a se zdrojem `libre_linkup`.

**Meze:** „3 proti 3“ je jen v názvu; způsob výpočtu trendu se z výsledku nepozná. Vazba: případ ověřuje, že poller předá alarmu trend; způsob výpočtu se z výsledku neověřuje.

<a id="symbol-4a4380f0d5f7b4af"></a>
#### 4.4 Dexcom s body po 5 minutách: popředí a pozadí dají stejnou rychlost

**ID:** `SYMBOL-4a4380f0d5f7b4af` · **Volání `test`:** ř. 402 · **Callback:** `402–427` · **Skupina:** [`main.@group:1`](#symbol-a9126a6d13f3f284) · **Původní název:** `Dexcom (řídký, 5 min): popředí = pozadí`

**Příprava:** Hodnoty 4,5, 6,0 a 7,5 mmol/l od nejnovější po 5 minutách od `t0` (čas z [`_ted`](#symbol-902aa12fff70c648) mínus 1 minuta); `trendRateForAlarm` a `ForegroundCgmAlarm.decide` pro zdroj Dexcom.

**Požadovaný assert contract:** Rychlosti se shodují s tolerancí 1e-9 a kategorie popředí z [`_kategorie`](#symbol-ac2a0cf1b495e1fb) je `rychlý pokles`.

**Meze:** Že rychlost pozadí není `null`, se zde zvlášť nekontroluje; operátor `!` by jinak skončil chybou. Vazba: [CALC-CGM-TREND-ALARM-FALLBACK](../../medicina/cgm-rychlost.md#alarmova-pojistka).

<a id="symbol-012c825c4fa78bbc"></a>
#### 4.5 Při prioritě Dexcom se hodnota 3,2 mmol/l z Libre uloží, ale nealarmuje

**ID:** `SYMBOL-012c825c4fa78bbc` · **Volání `test`:** ř. 439 · **Callback:** `440–461` · **Skupina:** [`main.@group:2`](#symbol-c01532baa1399bbb) · **Původní název:** `⭐ priorita Dexcom (5,5 před 2 min), Libre poller dostane 3,2 ⇒ z Libre alarm NEVZNIKNE (vědomý důsledek K3-1)`

**Příprava:** [`main.@group:2.prioritaDexcom`](#symbol-5c7e5f1b5a851988); [`_FakeDao`](#symbol-bdca1112b7293973) s řádkem `dexcom_share` 5,5 mmol/l o 1 minutu starším než `t0`; Abbott z [`_abbott`](#symbol-815704c5df34fceb) s jediným člověkem a 3,2 mmol/l; poller Libre s alarmem do [`_recorder`](#symbol-c0a7a8c25d636570); přihlášení se syntetickými údaji, načtení lidí, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Vloží se právě hodnota 3,2 a žádný alarm se nezapíše.

**Meze:** Že jde o „vědomý důsledek K3-1“, uvádí jen název. Vazba: případ ověřuje výběr zdroje pro alarm podle priority a dostupnosti dat; prahy alarmu se nevyhodnocují.

<a id="symbol-1b2019da8147f3fd"></a>
#### 4.6 Při prioritě Dexcom alarmuje poller Dexcom s hodnotou 58 mg/dl

**ID:** `SYMBOL-1b2019da8147f3fd` · **Volání `test`:** ř. 463 · **Callback:** `464–491` · **Skupina:** [`main.@group:2`](#symbol-c01532baa1399bbb) · **Původní název:** `⭐ priorita Dexcom, Dexcom poller dostane 3,2 ⇒ alarm (dexcom_share)`

**Příprava:** [`main.@group:2.prioritaDexcom`](#symbol-5c7e5f1b5a851988); [`_FakeDao`](#symbol-bdca1112b7293973) s novějším řádkem `libre_api` 6,0 mmol/l; atrapa Dexcom z [`_dexcom`](#symbol-085b063e139cda54) s body 58 a 62 mg/dl; služba Dexcom nad [`_dio`](#symbol-c5076295a6518a00) s prázdnou základní adresou; přihlášení, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Přihlášení vrátí `true`; zapíše se 1 alarm s hodnotou 58 / 18,0 mmol/l (tolerance 1e-9) a se zdrojem `dexcom_share`.

**Meze:** Komentář ř. 473 uvádí 3,2 mmol/l pro 58 mg/dl; aserce převod počítá stejným dělitelem 18,0. Vazba: případ ověřuje výběr zdroje pro alarm podle priority a dostupnosti dat; prahy alarmu se nevyhodnocují.

<a id="symbol-1c0104df1d6b8c81"></a>
#### 4.7 Mlčí-li prioritní Dexcom 40 minut, Libre 3,2 mmol/l alarmuje

**ID:** `SYMBOL-1c0104df1d6b8c81` · **Volání `test`:** ř. 493 · **Callback:** `494–515` · **Skupina:** [`main.@group:2`](#symbol-c01532baa1399bbb) · **Původní název:** `⭐ DK5 NOC: priorita Dexcom, ale Dexcom 40 min mlčí ⇒ Libre 3,2 ALARMUJE (K3-1)`

**Příprava:** [`main.@group:2.prioritaDexcom`](#symbol-5c7e5f1b5a851988); [`_FakeDao`](#symbol-bdca1112b7293973) s řádkem `dexcom_share` 5,5 mmol/l starým 40 minut; Abbott z [`_abbott`](#symbol-815704c5df34fceb) s 3,2 mmol/l; poller Libre; přihlášení se syntetickými údaji, načtení lidí, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Zapíše se 1 alarm s hodnotou 3,2 a zdrojem `libre_linkup`.

**Meze:** Hranice stáří prioritního zdroje se zkouší jen bodem 40 minut. Vazba: případ ověřuje výběr zdroje pro alarm podle priority a dostupnosti dat; prahy alarmu se nevyhodnocují.

<a id="symbol-90bba187916d01bd"></a>
#### 4.8 Libre jako jediný zdroj s daty alarmuje i při prioritě Dexcom

**ID:** `SYMBOL-90bba187916d01bd` · **Volání `test`:** ř. 517 · **Callback:** `518–535` · **Skupina:** [`main.@group:2`](#symbol-c01532baa1399bbb) · **Původní název:** `⭐ DK5: Libre je JEDINÝ zdroj (priorita Dexcom nastavená, Dexcom nikdy nic) ⇒ Libre 3,2 alarmuje`

**Příprava:** [`main.@group:2.prioritaDexcom`](#symbol-5c7e5f1b5a851988); prázdná [`_FakeDao`](#symbol-bdca1112b7293973); Abbott z [`_abbott`](#symbol-815704c5df34fceb) s 3,2 mmol/l; poller Libre; přihlášení se syntetickými údaji, načtení lidí, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Zapsané alarmy mají jedinou hodnotu 3,2.

**Meze:** Zdroj alarmu se zde nekontroluje. Vazba: případ ověřuje výběr zdroje pro alarm podle priority a dostupnosti dat; prahy alarmu se nevyhodnocují.

<a id="symbol-1a0062ef8913910f"></a>
#### 4.9 Dexcom jako jediný zdroj alarmuje i při prioritě Libre

**ID:** `SYMBOL-1a0062ef8913910f` · **Volání `test`:** ř. 537 · **Callback:** `538–559` · **Skupina:** [`main.@group:2`](#symbol-c01532baa1399bbb) · **Původní název:** `⭐ DK5: Dexcom jediný zdroj, priorita Libre ⇒ Dexcom alarmuje`

**Příprava:** Předvolby s režimem `prefer` a zdrojem `libre_linkup`; prázdná [`_FakeDao`](#symbol-bdca1112b7293973); Dexcom z [`_dexcom`](#symbol-085b063e139cda54) s bodem 58 mg/dl; přihlášení, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Zapíše se 1 alarm se zdrojem `dexcom_share`.

**Meze:** Hodnota alarmu se zde nekontroluje. Vazba: případ ověřuje výběr zdroje pro alarm podle priority a dostupnosti dat; prahy alarmu se nevyhodnocují.

<a id="symbol-f9048d258d5a6dab"></a>
#### 4.10 Bez řádků z databáze rozhodne výběr jen z bodu pollera a alarm řídí

**ID:** `SYMBOL-f9048d258d5a6dab` · **Volání `test`:** ř. 561 · **Callback:** `561–575` · **Skupina:** [`main.@group:2`](#symbol-c01532baa1399bbb) · **Původní název:** `fail-open: rozbitá DB ⇒ výběr jen z bodu pollera ⇒ alarmuje`

**Příprava:** `ForegroundCgmAlarm.decide` pro zdroj LibreLinkUp s hodnotou 3,2 mmol/l, časem `t0` z [`_ted`](#symbol-902aa12fff70c648), preferencí Dexcom a bez nedávných řádků.

**Požadovaný assert contract:** `drives` je `true`.

**Meze:** „Rozbitá DB“ se modeluje vynecháním nedávných řádků; chyba databáze se nesimuluje. Vazba: případ ověřuje výběr zdroje pro alarm podle priority a dostupnosti dat; prahy alarmu se nevyhodnocují.

<a id="symbol-4870c8c4014505e8"></a>
#### 4.11 Přepnutí účtu po 5. vložení u Dexcom zastaví zbytek zápisu, stream i alarm

**ID:** `SYMBOL-4870c8c4014505e8` · **Volání `test`:** ř. 580 · **Callback:** `581–608` · **Skupina:** [`main.@group:3`](#symbol-2041af9229404689) · **Původní název:** `⭐ Dexcom: přepnutí účtu po 5. insertu ⇒ zbytek se nezapíše, stream ani alarm se nespustí`

**Příprava:** 8 bodů Dexcom po 5 minutách (od 100 mg/dl výš); [`_FakeDao`](#symbol-bdca1112b7293973), jejíž `onInsert` po 5. vložení zavolá [`AccountScope.bumpGeneration`](../mobile/ucet-scope.md#symbol-b11176d0f5419d17); služba Dexcom s alarmem do [`_recorder`](#symbol-c0a7a8c25d636570) a odběrem `glucoseStream`.

**Požadovaný assert contract:** Vloží se právě 5 záznamů, žádný alarm se nezapíše a stream nic nevydá.

**Meze:** Generace se mění jen voláním `bumpGeneration` uprostřed zápisu. Vazba: případ ověřuje zápis pod aktivním účtem a generaci účtu; nejde o výpočet.

<a id="symbol-1350ba951307d486"></a>
#### 4.12 Přepnutí účtu mezi stažením a vložením u Libre nic nezapíše ani nespustí alarm

**ID:** `SYMBOL-1350ba951307d486` · **Volání `test`:** ř. 610 · **Callback:** `611–633` · **Skupina:** [`main.@group:3`](#symbol-2041af9229404689) · **Původní název:** `⭐ Libre: přepnutí účtu mezi fetchem a insertem ⇒ nic se nezapíše a nealarmuje`

**Příprava:** [`_FakeDao`](#symbol-bdca1112b7293973), jejíž `onExists` zavolá `bumpGeneration`; Abbott z [`_abbott`](#symbol-815704c5df34fceb) s 3,2 mmol/l; poller Libre; přihlášení se syntetickými údaji, načtení lidí, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Nic se nevloží a žádný alarm se nezapíše.

**Meze:** Okamžik přepnutí je dotaz na existenci řádku. Vazba: případ ověřuje zápis pod aktivním účtem a generaci účtu; nejde o výpočet.

<a id="symbol-ddba4b70b45ecc10"></a>
#### 4.13 Zápis nese ID aktivního účtu, ne pevnou hodnotu

**ID:** `SYMBOL-ddba4b70b45ecc10` · **Volání `test`:** ř. 635 · **Callback:** `635–668` · **Skupina:** [`main.@group:3`](#symbol-2041af9229404689) · **Původní název:** `⭐ zápis nese userId AKTIVNÍHO účtu (ne natvrdo 1)`

**Příprava:** `AccountScope` s aktivním účtem 42; poller Libre (Abbott z [`_abbott`](#symbol-815704c5df34fceb), 7,0 mmol/l) a potom Dexcom (z [`_dexcom`](#symbol-085b063e139cda54), 120 mg/dl) s týmž `accountScope` a společnou [`_FakeDao`](#symbol-bdca1112b7293973).

**Požadovaný assert contract:** Vložený řádek Libre i poslední vložený řádek Dexcom mají `userId` 42.

**Meze:** Zdroj ID uživatele mimo předaný `accountScope` se nezkouší. Vazba: případ ověřuje zápis pod aktivním účtem a generaci účtu; nejde o výpočet.

<a id="symbol-e541b89554b4b632"></a>
#### 4.14 `pickLluConnection` volí podle uloženého člověka, ne podle pořadí

**ID:** `SYMBOL-e541b89554b4b632` · **Volání `test`:** ř. 673 · **Callback:** `673–698` · **Skupina:** [`main.@group:4`](#symbol-aeaa50ddc92da7ca) · **Původní název:** `pickLluConnection: pořadí nerozhoduje, zmizelý se nenahradí`

**Příprava:** Seznam lidí z [`_conn`](#symbol-166c51c0cdb32503): kamarád 3,2 mmol/l a ty 9,0 mmol/l.

**Požadovaný assert contract:** S uloženým `_ty` stav `ok` a spojení `_ty`; s neznámým uloženým ID stav `missing`; bez uloženého ID `selectionRequired`; s výslovným neznámým ID `notFound`; s jediným člověkem jeho spojení; [`lluInitials`](../mobile/librelinkup-sluzba.md#symbol-19428f56bb90c518) vrátí iniciály jména a příjmení s tečkami a pro prázdné jméno a příjmení `?`.

**Meze:** Čisté funkce bez sítě a bez databáze. Vazba: případ ověřuje výběr člověka v účtu LibreLinkUp a práci s ním; nejde o výpočet.

<a id="symbol-6a33a9b99bb9f37a"></a>
#### 4.15 Při uloženém člověku v účtu s více lidmi se uloží jen jeho 9,0 mmol/l, hypo alarm nevznikne a ID se nepřepíše

**ID:** `SYMBOL-6a33a9b99bb9f37a` · **Volání `test`:** ř. 700 · **Callback:** `701–728` · **Skupina:** [`main.@group:4`](#symbol-aeaa50ddc92da7ca) · **Původní název:** `⭐ NOC: Abbott vrátí [kamarád 3,2, ty 9,0], uložený jsi ty ⇒ uloží se 9,0, žádný hypo alarm, uložené ID se nepřepíše`

**Příprava:** Předvolba `prefBgPatientId` = `_ty`; Abbott z [`_abbott`](#symbol-815704c5df34fceb) s kamarádem 3,2 a tebou 9,0 mmol/l; poller Libre; přihlášení se syntetickými údaji, načtení lidí, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Načtení lidí vrátí `true`; vloží se jen hodnota 9,0; žádný zapsaný alarm nemá hodnotu pod 3,9; žádné volání nemíří na ID kamaráda; uložené ID zůstane `_ty` a poslední čtení je 9,0.

**Meze:** Hranice 3,9 mmol/l je zapsaná v testu, ne čtená z prahu aplikace. Vazba: případ ověřuje výběr člověka v účtu LibreLinkUp a práci s ním; nejde o výpočet.

<a id="symbol-9f15257585a22653"></a>
#### 4.16 Chybí-li uložený člověk v účtu, nic se neuloží a Libre není živý zdroj

**ID:** `SYMBOL-9f15257585a22653` · **Volání `test`:** ř. 730 · **Callback:** `731–764` · **Skupina:** [`main.@group:4`](#symbol-aeaa50ddc92da7ca) · **Původní název:** `⭐ uložený člověk v účtu chybí ⇒ nic se neuloží, stav „chybí", ID se nepřepíše, Libre není živý zdroj`

**Příprava:** Uložené neznámé ID člověka; Abbott z [`_abbott`](#symbol-815704c5df34fceb) s kamarádem a tebou; poller Libre; přihlášení se syntetickými údaji, načtení lidí, `debugPollOnce` a zastavení.

**Požadovaný assert contract:** Načtení lidí vrátí `false` a stav `missing`; nic se nevloží, žádný alarm, žádné volání `/graph`; uložené ID se nezmění, příznak `prefLluPatientMissingKey` je `true` a [`CgmSourceRegistry.liveSourceLabels`](../mobile/priority-sync-a-identita.md#symbol-fb17fdffd36e8c8e) neobsahuje `Libre`.

**Meze:** Živé zdroje se počítají se sdíleným `createMockUserSettingsService` (nečteno). Vazba: případ ověřuje výběr člověka v účtu LibreLinkUp a práci s ním; nejde o výpočet.

<a id="symbol-ea4cb2abc4249706"></a>
#### 4.17 Připojení účtu s více lidmi bez volby vyžaduje výběr a nic neuloží ani neodešle

**ID:** `SYMBOL-ea4cb2abc4249706` · **Volání `test`:** ř. 766 · **Callback:** `767–789` · **Skupina:** [`main.@group:4`](#symbol-aeaa50ddc92da7ca) · **Původní název:** `⭐ připojení účtu se 2 lidmi bez volby ⇒ výběr, NIC se neuloží ani nepošle na server`

**Příprava:** Abbott z [`_abbott`](#symbol-815704c5df34fceb) s kamarádem a tebou; server na oko přes [`_FakeHttp`](#symbol-a6d6afc849e6162a) odpoví 200; `connectWithResult` se syntetickými údaji.

**Požadovaný assert contract:** Výsledek je `selectionRequired`, `needsPatientChoice` je `true`, ID lidí jsou v pořadí kamarád a ty a mají své iniciály; služba nepolluje, server nedostal žádné volání a uložené ID je `null`.

**Meze:** Pořadí v nabídce odpovídá pořadí atrapy. Vazba: případ ověřuje výběr člověka v účtu LibreLinkUp a práci s ním; nejde o výpočet.

<a id="symbol-462fec39b661c561"></a>
#### 4.18 Připojení se zvoleným člověkem uloží jen jeho a pošle `patient_id` na server

**ID:** `SYMBOL-462fec39b661c561` · **Volání `test`:** ř. 791 · **Callback:** `792–814` · **Skupina:** [`main.@group:4`](#symbol-aeaa50ddc92da7ca) · **Původní název:** `⭐ připojení se zvoleným člověkem ⇒ jen on + patient_id na server`

**Příprava:** Abbott z [`_abbott`](#symbol-815704c5df34fceb) s kamarádem a tebou; server na oko přes [`_FakeHttp`](#symbol-a6d6afc849e6162a) odpoví 200; `connectWithResult` se syntetickými údaji a `patientId` = `_ty`.

**Požadovaný assert contract:** `ok` je `true`; uložené i potvrzené ID je `_ty`; první tělo pro server má `patient_id` = `_ty` a poslední čtení je 9,0 mmol/l.

**Meze:** Že se uloží „jen on“, dokládá uložené ID a poslední čtení; vložené řádky se nekontrolují. Vazba: případ ověřuje výběr člověka v účtu LibreLinkUp a práci s ním; nejde o výpočet.

<a id="symbol-f9054ea6c4699d53"></a>
#### 4.19 Chybový kód serveru LLU se pozná z těla, ne z HTTP stavu

**ID:** `SYMBOL-f9054ea6c4699d53` · **Volání `test`:** ř. 816 · **Callback:** `817–841` · **Skupina:** [`main.@group:4`](#symbol-aeaa50ddc92da7ca) · **Původní název:** `server 409 LLU_MULTIPLE_PATIENTS se pozná podle body.error, ne podle HTTP kódu`

**Příprava:** Čisté funkce bez sítě.

**Požadovaný assert contract:** [`lluServerErrorCode`](../mobile/librelinkup-sluzba.md#symbol-407d6902ec01b409) vrátí `LLU_MULTIPLE_PATIENTS` z mapy s polem `error`, `VALIDATION_ERROR` z textu JSON, `LLU_PATIENT_NOT_FOUND` z vnořeného `detail` a `null` pro text HTML; [`LluPatientOption.fromServer`](../mobile/librelinkup-sluzba.md#symbol-b65c69a968afcc4d) dá popisek z iniciál.

**Meze:** Stav 409 je jen pole uvnitř mapy; HTTP odpověď se nevytváří. Vazba: případ ověřuje výběr člověka v účtu LibreLinkUp a práci s ním; nejde o výpočet.

<a id="symbol-8d68e83fe8909da7"></a>
#### 4.20 V Nastavení se bez výběru neuloží e-mail ani heslo; po výběru se uloží e-mail a zvolený člověk

**ID:** `SYMBOL-8d68e83fe8909da7` · **Volání `test`:** ř. 843 · **Callback:** `844–880` · **Skupina:** [`main.@group:4`](#symbol-aeaa50ddc92da7ca) · **Původní název:** `⭐ Nastavení: bez výběru se NEULOŽÍ ani e-mail/heslo; po výběru ano a jen zvolený člověk`

**Příprava:** Služba LibreLinkUp nad Abbott z [`_abbott`](#symbol-815704c5df34fceb) s kamarádem a tebou; `SettingsCubit` se sdíleným `createMockUserSettingsService`, atrapami [`_MockAuthRepository`](#symbol-b3a6b74319bcc023), [`_MockAppSettingsNotifier`](#symbol-a5415b34c128ce4a) a [`_MockProfileRepository`](#symbol-99437525cf2b1c9c) (stub `updateProfile`) a se službou; [`SettingsCubit.lluLogin`](../mobile/nastaveni-stav.md#symbol-5dce3e8da41224d0) se syntetickými údaji, potom `lluChoosePatient` pro `_ty`.

**Požadovaný assert contract:** Po přihlášení je `needsPatientChoice` `true` a `setLluEmail` ani `setLluPassword` se nevolaly; po výběru je `ok` `true`, `setLluEmail` se syntetickým e-mailem se volal jednou a uložené ID je `_ty`.

**Meze:** Název slibuje po výběru uložení i hesla; aserce ověřuje jen e-mail. Vazba: případ ověřuje výběr člověka v účtu LibreLinkUp a práci s ním; nejde o výpočet.

<a id="symbol-18ed44600f0f1f13"></a>
#### 4.21 Odpojení smaže zrcadlo `bg_llu_*` a Libre přestane být živý zdroj

**ID:** `SYMBOL-18ed44600f0f1f13` · **Volání `test`:** ř. 901 · **Callback:** `901–923` · **Skupina:** [`main.@group:5`](#symbol-2bd01a2e5a53f22d) · **Původní název:** `⭐ disconnect ⇒ všechny bg_llu_* pryč, Libre není živý`

**Příprava:** [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876) se serverem na oko přes [`_FakeHttp`](#symbol-a6d6afc849e6162a), který odpoví 200; [`LibreLinkUpService.disconnect`](../mobile/librelinkup-sluzba.md#symbol-e90251b891abc3e6).

**Požadovaný assert contract:** Před odpojením je v předvolbách token LLU a `bg_llu_patient_id` je `_ty`; `disconnect` vrátí `true`, klíče `bg_llu_auth_token`, `bg_llu_region`, `bg_llu_patient_id` a klíč ID účtu LLU zmizí a živé zdroje neobsahují `Libre`.

**Meze:** Z názvu „všechny bg_llu_*“ se kontrolují jen vyjmenované klíče. Vazba: případ ověřuje odpojení a úklid předvoleb; nejde o výpočet.

<a id="symbol-9445b8932089f758"></a>
#### 4.22 Selhání odpojení na serveru vrátí `false` a opakování po nápravě `true`

**ID:** `SYMBOL-9445b8932089f758` · **Volání `test`:** ř. 925 · **Callback:** `926–934` · **Skupina:** [`main.@group:5`](#symbol-2bd01a2e5a53f22d) · **Původní název:** `⭐ server DELETE 500 ⇒ disconnect vrátí false; znovu OK ⇒ true`

**Příprava:** [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876) se serverem na oko přes [`_FakeHttp`](#symbol-a6d6afc849e6162a), který odpovídá stavem z proměnné (nejprve 500, potom 200).

**Požadovaný assert contract:** `disconnect` vrátí `false`, `retryServerDisconnect` po změně na 200 vrátí `true`.

**Meze:** Že jde o `DELETE`, uvádí jen název; metoda volání se nekontroluje. Vazba: případ ověřuje odpojení a úklid předvoleb; nejde o výpočet.

<a id="symbol-ff6b134e7f8b6d28"></a>
#### 4.23 Připojení LibreLinkUp ukáže upozornění „jeden účet = jeden člověk“ a volbu BLE nenabízí

**ID:** `SYMBOL-ff6b134e7f8b6d28` · **Volání `testWidgets`:** ř. 954 · **Callback:** `955–982` · **Skupina:** [`main.@group:6`](#symbol-99533db2794a7bc2) · **Původní název:** `⭐ připojování: upozornění „jeden účet = jeden člověk", volba BLE není`

**Příprava:** [`main.@group:6.cubitPro`](#symbol-6da49bb76f8d6f2a) s novou službou, `loadSettings`, `LibreConnectionSection` v [`main.@group:6.app`](#symbol-bfe03ff79620fd9a).

**Požadovaný assert contract:** Text `sensorLibreOnePersonWarning` české lokalizace je na obrazovce právě jednou, žádný text neobsahuje `BLE` a text `Libre přes LibreLinkUp (potřebuje internet)` je právě jednou.

**Meze:** Lokalizace a widget se nečetly; zkouší se jen česká lokalizace. Vazba: widget test obrazovky nebo dialogu; nejde o výpočet.

<a id="symbol-cdcbfbba57c0ca90"></a>
#### 4.24 Dialog výběru člověka: bez volby nejde potvrdit, zrušení dá `null`, volba dá ID

**ID:** `SYMBOL-cdcbfbba57c0ca90` · **Volání `testWidgets`:** ř. 984 · **Callback:** `985–1037` · **Skupina:** [`main.@group:6`](#symbol-99533db2794a7bc2) · **Původní název:** `⭐ výběr člověka: bez volby nejde potvrdit, zrušit = null, volba = patientId`

**Příprava:** Tlačítko `otevřít` v [`main.@group:6.app`](#symbol-bfe03ff79620fd9a), které otevře [`showLluPatientChoiceDialog`](../mobile/libre-senzor-stranka.md#symbol-4a6619c8a7b01654) s kamarádem a tebou a výsledek uloží.

**Požadovaný assert contract:** Dialog ukáže upozornění a jméno kamaráda; klepnutí na `Sledovat` bez volby dialog nezavře; `Zrušit` dá `null`; po volbě položky s klíčem `llu_patient_` a ID `_ty` a klepnutí na `Sledovat` je výsledek `_ty`.

**Meze:** Že je tlačítko „vypnuté“, se dokládá jen tím, že dialog po klepnutí zůstane. Vazba: widget test obrazovky nebo dialogu; nejde o výpočet.

<a id="symbol-ad98f0edea0f6312"></a>
#### 4.25 Nepodařené odpojení na serveru ukáže hlášku a tlačítko Zkusit znovu

**ID:** `SYMBOL-ad98f0edea0f6312` · **Volání `testWidgets`:** ř. 1039 · **Callback:** `1040–1078` · **Skupina:** [`main.@group:6`](#symbol-99533db2794a7bc2) · **Původní název:** `⭐ MCG02: server se nepodaří odpojit ⇒ hláška + Zkusit znovu`

**Příprava:** Služba LibreLinkUp nad Abbott z [`_abbott`](#symbol-815704c5df34fceb) se serverem na oko přes [`_FakeHttp`](#symbol-a6d6afc849e6162a), který odpoví 500, přihlášená v `runAsync`; [`main.@group:6.cubitPro`](#symbol-6da49bb76f8d6f2a), `loadSettings` a `LibreConnectionSection` v [`main.@group:6.app`](#symbol-bfe03ff79620fd9a); klepnutí na text odhlášení z lokalizace.

**Požadovaný assert contract:** Texty `sensorLibreServerDisconnectFailed` a `sensorLibreRetry` české lokalizace jsou na obrazovce právě jednou.

**Meze:** Nakonec se widget nahradí a čas se posune o 11 s, aby doběhly časovače. Vazba: widget test obrazovky nebo dialogu; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-902aa12fff70c648"></a>
#### `_ted`

**ID:** `SYMBOL-902aa12fff70c648` · **Umístění:** `58–61` · **Role:** pomocná definice

Doc komentář na ř. 58, deklarace na ř. 59: vrátí aktuální čas zaokrouhlený dolů na celé sekundy. Podle výskytu jména ve zdroji ho používá 19 z 25 případů modulu (č. 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 4.10, 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.20, 4.25); dále helper [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876).

<a id="symbol-9c3a3a7b21740d25"></a>
#### `_row`

**ID:** `SYMBOL-9c3a3a7b21740d25` · **Umístění:** `63–81` · **Role:** pomocná definice

Sestaví `GlucoseReadingRow` se zdrojem, hodnotou v mmol/l a časem, s `localUuid` ze zdroje a času, `userId` (výchozí 1), bez kalibrace a smazání a se stavem `synced`. Podle výskytu jména ve zdroji ho používají 4 z 25 případů modulu (č. 4.3, 4.5, 4.6, 4.7); dále helper [`_FakeDao`](#symbol-bdca1112b7293973).

<a id="symbol-bdca1112b7293973"></a>
#### `_FakeDao`

**ID:** `SYMBOL-bdca1112b7293973` · **Umístění:** `83–140` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 83, deklarace na ř. 84: lokální databáze glykémií na oko (`Fake` implementující `GlucoseReadingDao`) se seznamem řádků, seznamem vložených záznamů a volitelnými zpětnými voláními `onInsert` (po n-tém vložení) a `onExists` (při dotazu na existenci). Podle výskytu jména ve zdroji ho používá 11 z 25 případů modulu (č. 4.3, 4.5, 4.6, 4.7, 4.8, 4.9, 4.11, 4.12, 4.13, 4.15, 4.16).

<a id="symbol-7e6f848584eeadd2"></a>
#### `_FakeDao.new`

**ID:** `SYMBOL-7e6f848584eeadd2` · **Umístění:** `85–86` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-bdca1112b7293973)

Konstruktor: zkopíruje volitelný počáteční seznam řádků.

<a id="symbol-07036d1c019dbd7c"></a>
#### `_FakeDao.existsByTimestamp`

**ID:** `SYMBOL-07036d1c019dbd7c` · **Umístění:** `98–102` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-bdca1112b7293973)

Zavolá `onExists` a vrátí, zda některý řádek má týž okamžik.

<a id="symbol-de8e181b371850fb"></a>
#### `_FakeDao.existsByTimestampAndSource`

**ID:** `SYMBOL-de8e181b371850fb` · **Umístění:** `104–113` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-bdca1112b7293973)

Zavolá `onExists` a vrátí, zda některý řádek má týž okamžik i zdroj.

<a id="symbol-c1232802f295223b"></a>
#### `_FakeDao.insertReading`

**ID:** `SYMBOL-c1232802f295223b` · **Umístění:** `115–128` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-bdca1112b7293973)

Uloží záznam mezi vložené, přidá odpovídající řádek z [`_row`](#symbol-9c3a3a7b21740d25) s ID uživatele záznamu, zavolá `onInsert` s počtem vložených a tento počet vrátí.

<a id="symbol-65751e5eb8649648"></a>
#### `_FakeDao.getRecentForArbitration`

**ID:** `SYMBOL-65751e5eb8649648` · **Umístění:** `130–139` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-bdca1112b7293973)

Vrátí řádky ne starší než `lookback` (výchozí 45 minut) od `DateTime.now()`, seřazené od nejnovějšího, nejvýše `limit` (výchozí 200).

<a id="symbol-a6d6afc849e6162a"></a>
#### `_FakeHttp`

**ID:** `SYMBOL-a6d6afc849e6162a` · **Umístění:** `144–173` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 144, deklarace na ř. 145: náhradní `HttpClientAdapter` s funkcí `route`, seznamem volání (metoda a cesta) a seznamem těl požadavků. Podle výskytu jména ve zdroji ho používá 17 z 25 případů modulu (č. 4.3, 4.5, 4.6, 4.7, 4.8, 4.9, 4.11, 4.12, 4.13, 4.15, 4.16, 4.17, 4.18, 4.20, 4.21, 4.22, 4.25); dále helpery [`_dio`](#symbol-c5076295a6518a00), [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876).

<a id="symbol-7c2524499e15555e"></a>
#### `_FakeHttp.new`

**ID:** `SYMBOL-7c2524499e15555e` · **Umístění:** `146` · **Role:** člen třídy · **Vlastník:** [`_FakeHttp`](#symbol-a6d6afc849e6162a)

Konstruktor: uloží funkci `route`.

<a id="symbol-5f22be6d364c800f"></a>
#### `_FakeHttp.fetch`

**ID:** `SYMBOL-5f22be6d364c800f` · **Umístění:** `152–169` · **Role:** člen třídy · **Vlastník:** [`_FakeHttp`](#symbol-a6d6afc849e6162a)

Zapíše metodu s cestou a tělo, zavolá `route` a vrátí jeho stav s textem (řetězec beze změny, jinak JSON) a hlavičkou `application/json`.

<a id="symbol-f6ca02e3d12824e9"></a>
#### `_FakeHttp.close`

**ID:** `SYMBOL-f6ca02e3d12824e9` · **Umístění:** `171–172` · **Role:** člen třídy · **Vlastník:** [`_FakeHttp`](#symbol-a6d6afc849e6162a)

Nic nedělá.

<a id="symbol-c5076295a6518a00"></a>
#### `_dio`

**ID:** `SYMBOL-c5076295a6518a00` · **Umístění:** `175–179` · **Role:** pomocná definice

Založí `Dio` se zadanou základní adresou (výchozí adresa LibreView EU) a náhradním adaptérem. Podle výskytu jména ve zdroji ho používá 15 z 25 případů modulu (č. 4.3, 4.5, 4.6, 4.7, 4.8, 4.9, 4.11, 4.12, 4.13, 4.15, 4.16, 4.17, 4.18, 4.20, 4.25); dále helper [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876).

<a id="symbol-470d77dfff4f54cd"></a>
#### `_Alarm`

**ID:** `SYMBOL-470d77dfff4f54cd` · **Umístění:** `181–188` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 181, deklarace na ř. 182: záznam volání alarmu s hodnotou, trendem, časem a zdrojem. Podle výskytu jména ve zdroji ho používá 11 z 25 případů modulu (č. 4.3, 4.5, 4.6, 4.7, 4.8, 4.9, 4.11, 4.12, 4.13, 4.15, 4.16); dále helper [`_recorder`](#symbol-c0a7a8c25d636570).

<a id="symbol-2fc5e93d5c7d0801"></a>
#### `_Alarm.new`

**ID:** `SYMBOL-2fc5e93d5c7d0801` · **Umístění:** `183` · **Role:** člen třídy · **Vlastník:** [`_Alarm`](#symbol-470d77dfff4f54cd)

Konstruktor uloží hodnotu, trend, čas a zdroj.

<a id="symbol-c0a7a8c25d636570"></a>
#### `_recorder`

**ID:** `SYMBOL-c0a7a8c25d636570` · **Umístění:** `190–197` · **Role:** pomocná definice

Vrátí `CgmAlarmSink`, který volání alarmu zapíše jako [`_Alarm`](#symbol-470d77dfff4f54cd) do předaného seznamu. Podle výskytu jména ve zdroji ho používá 11 z 25 případů modulu (č. 4.3, 4.5, 4.6, 4.7, 4.8, 4.9, 4.11, 4.12, 4.13, 4.15, 4.16).

<a id="symbol-bc1e41a9e7c5ef76"></a>
#### `_gm`

**ID:** `SYMBOL-bc1e41a9e7c5ef76` · **Umístění:** `201–208` · **Role:** pomocná definice

Sestaví měření Abbott: jednotky 0, hodnota v mmol/l, hodnota v mg/dl jako mmol/l × 18,0, čas v UTC ISO a šipka trendu 3. Podle výskytu jména ve zdroji ho žádný z 25 případů modulu nepoužívá přímo; používá ho helper [`_conn`](#symbol-166c51c0cdb32503).

<a id="symbol-166c51c0cdb32503"></a>
#### `_conn`

**ID:** `SYMBOL-166c51c0cdb32503` · **Umístění:** `210–222` · **Role:** pomocná definice

Sestaví záznam člověka v účtu LibreLinkUp: `patientId`, jméno, příjmení a měření z [`_gm`](#symbol-bc1e41a9e7c5ef76). Podle výskytu jména ve zdroji ho používá 13 z 25 případů modulu (č. 4.3, 4.5, 4.7, 4.8, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.20, 4.25); dále helper [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876).

<a id="symbol-815704c5df34fceb"></a>
#### `_abbott`

**ID:** `SYMBOL-815704c5df34fceb` · **Umístění:** `226–263` · **Role:** pomocná definice

Doc komentář na ř. 226, deklarace na ř. 227: vrátí směrovací funkci atrapy Abbott. Přihlášení odpoví 200 se syntetickým tokenem a ID uživatele, seznam lidí odpoví předanými záznamy, graf podle `patientId` odpoví měřením daného člověka a prázdným grafem, neznámý člověk i ostatní cesty 404. Podle výskytu jména ve zdroji ho používá 12 z 25 případů modulu (č. 4.3, 4.5, 4.7, 4.8, 4.12, 4.13, 4.15, 4.16, 4.17, 4.18, 4.20, 4.25); dále helper [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876).

<a id="symbol-085b063e139cda54"></a>
#### `_dexcom`

**ID:** `SYMBOL-085b063e139cda54` · **Umístění:** `273–290` · **Role:** pomocná definice

Vrátí směrovací funkci atrapy Dexcom Share: přihlášení odpoví 200 se syntetickým ID relace, čtení posledních hodnot odpoví seznamem bodů v JSON (`WT` z milisekund času, `Value` v mg/dl) a ostatní cesty 404. Podle výskytu jména ve zdroji ho používají 4 z 25 případů modulu (č. 4.6, 4.9, 4.11, 4.13).

<a id="symbol-b3a6b74319bcc023"></a>
#### `_MockAuthRepository`

**ID:** `SYMBOL-b3a6b74319bcc023` · **Umístění:** `294` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `AuthRepository`. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 4.20); dále helper [`main.@group:6.cubitPro`](#symbol-6da49bb76f8d6f2a).

<a id="symbol-a5415b34c128ce4a"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-a5415b34c128ce4a` · **Umístění:** `296` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `AppSettingsNotifier`. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 4.20); dále helper [`main.@group:6.cubitPro`](#symbol-6da49bb76f8d6f2a).

<a id="symbol-99437525cf2b1c9c"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-99437525cf2b1c9c` · **Umístění:** `298` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ProfileRepository`. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 4.20); dále helper [`main.@group:6.cubitPro`](#symbol-6da49bb76f8d6f2a).

<a id="symbol-ac2a0cf1b495e1fb"></a>
#### `_kategorie`

**ID:** `SYMBOL-ac2a0cf1b495e1fb` · **Umístění:** `300–307` · **Role:** pomocná definice

Doc komentář na ř. 300–301, deklarace na ř. 302: zařadí rychlost v mmol/l/min: `null` je `nic`, nad `PrefKeys.defaultRapidRiseThreshold` `rychlý vzestup`, pod zápornou hodnotou `PrefKeys.defaultRapidFallThreshold` `rychlý pokles`, jinak `pomalu`. Hodnoty výchozích prahů test nečte. Podle výskytu jména ve zdroji ho používají 4 z 25 případů modulu (č. 4.1, 4.2, 4.3, 4.4).

<a id="symbol-5a09d559c2aaf958"></a>
#### `main`

**ID:** `SYMBOL-5a09d559c2aaf958` · **Umístění:** `323–1080` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje `setUp` a 6 skupin; volajícím je testovací framework.

<a id="symbol-769c0ffb89a1b9d2"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-769c0ffb89a1b9d2` · **Volání:** ř. 326 · **Umístění:** `326–328` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby.

<a id="symbol-a9126a6d13f3f284"></a>
#### `main.@group:1`

**ID:** `SYMBOL-a9126a6d13f3f284` · **Volání:** ř. 331 · **Umístění:** `331–428` · **Role:** registrační kořen

Skupina `M04 (Q0 A) — popředí počítá rychlost stejně jako pozadí` registruje 4 případy (č. 4.1, 4.2, 4.3, 4.4).

<a id="symbol-c01532baa1399bbb"></a>
#### `main.@group:2`

**ID:** `SYMBOL-c01532baa1399bbb` · **Volání:** ř. 431 · **Umístění:** `431–576` · **Role:** registrační kořen

Skupina `K2-1 / K3-1 / DK2 — poller alarmuje jen za vybraný senzor` registruje 6 případů (č. 4.5, 4.6, 4.7, 4.8, 4.9, 4.10) a definuje lokální funkci [`main.@group:2.prioritaDexcom`](#symbol-5c7e5f1b5a851988).

<a id="symbol-5c7e5f1b5a851988"></a>
#### `main.@group:2.prioritaDexcom`

**ID:** `SYMBOL-5c7e5f1b5a851988` · **Umístění:** `432–437` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-c01532baa1399bbb)

Lokální helper skupiny: nastaví mockované předvolby s režimem priority `prefer` a preferovaným zdrojem `dexcom_share`. Podle výskytu jména ve zdroji ho používají 4 z 25 případů modulu (č. 4.5, 4.6, 4.7, 4.8).

<a id="symbol-2041af9229404689"></a>
#### `main.@group:3`

**ID:** `SYMBOL-2041af9229404689` · **Volání:** ř. 579 · **Umístění:** `579–669` · **Role:** registrační kořen

Skupina `M12 — generace účtu a userId` registruje 3 případy (č. 4.11, 4.12, 4.13).

<a id="symbol-aeaa50ddc92da7ca"></a>
#### `main.@group:4`

**ID:** `SYMBOL-aeaa50ddc92da7ca` · **Volání:** ř. 672 · **Umístění:** `672–881` · **Role:** registrační kořen

Skupina `INT01 (Q16 B) — jeden LLU účet = jeden člověk` registruje 7 případů (č. 4.14, 4.15, 4.16, 4.17, 4.18, 4.19, 4.20).

<a id="symbol-2bd01a2e5a53f22d"></a>
#### `main.@group:5`

**ID:** `SYMBOL-2bd01a2e5a53f22d` · **Volání:** ř. 884 · **Umístění:** `884–935` · **Role:** registrační kořen

Skupina `MCG02 — odpojení uklidí zrcadlo a řekne pravdu o serveru` registruje 2 případy (č. 4.21, 4.22) a definuje lokální funkci [`main.@group:5.pripojeny`](#symbol-e42c6477ce486876).

<a id="symbol-e42c6477ce486876"></a>
#### `main.@group:5.pripojeny`

**ID:** `SYMBOL-e42c6477ce486876` · **Umístění:** `885–899` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-2bd01a2e5a53f22d)

Lokální helper skupiny: založí LibreLinkUp službu nad atrapou Abbott z [`_abbott`](#symbol-815704c5df34fceb) s jediným člověkem (7,0 mmol/l) a s předaným serverem na adrese `https://server.test`, přihlásí se syntetickými údaji, načte seznam lidí, uloží do předvoleb syntetické ID účtu LLU a službu vrátí. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.21, 4.22).

<a id="symbol-99533db2794a7bc2"></a>
#### `main.@group:6`

**ID:** `SYMBOL-99533db2794a7bc2` · **Volání:** ř. 938 · **Umístění:** `938–1079` · **Role:** registrační kořen

Skupina `UI — MCG04 + NEW06 + výběr člověka + MCG02` registruje 3 případy (č. 4.23, 4.24, 4.25) a definuje lokální funkce [`main.@group:6.app`](#symbol-bfe03ff79620fd9a), [`main.@group:6.cubitPro`](#symbol-6da49bb76f8d6f2a).

<a id="symbol-bfe03ff79620fd9a"></a>
#### `main.@group:6.app`

**ID:** `SYMBOL-bfe03ff79620fd9a` · **Umístění:** `939–944` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:6`](#symbol-99533db2794a7bc2)

Lokální helper skupiny: obalí widget do `MaterialApp` s českou lokalizací, `Scaffold` a posuvným tělem. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 4.23, 4.24, 4.25).

<a id="symbol-6da49bb76f8d6f2a"></a>
#### `main.@group:6.cubitPro`

**ID:** `SYMBOL-6da49bb76f8d6f2a` · **Umístění:** `946–952` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:6`](#symbol-99533db2794a7bc2)

Lokální helper skupiny: založí `SettingsCubit` s nastavením ze sdíleného `createMockUserSettingsService`, atrapami [`_MockAuthRepository`](#symbol-b3a6b74319bcc023), [`_MockAppSettingsNotifier`](#symbol-a5415b34c128ce4a) a [`_MockProfileRepository`](#symbol-99437525cf2b1c9c) a s předanou službou LibreLinkUp. Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 4.23, 4.25).

## Modul 5: `prepnuti_uctu_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/core/services/prepnuti_uctu_2026_09_2x_test.dart`

Případy volají skutečný [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) nad mockovanými předvolbami „telefonu účtu A“ z [`_prefsUctuA`](#symbol-916a46a7d7bf8adc), trezorem v paměti [`_TrezorVPameti`](#symbol-42181c84ff0a5f5a) naplněným z [`_trezorUctuA`](#symbol-3d688191dd8472ed) a notifikační bránou na oko [`_Brana`](#symbol-6a8853bf496015be); dále [`RescueCatalogService`](../mobile/katalog-lecby-hypo.md#symbol-4c6d240a61d55680) s katalogem na oko [`_RescueApi`](#symbol-86e48b6528cb44e0), [`AsyncTtlCache`](../mobile/proaktivni-klient-cache.md#symbol-ceab23b635d5e395) a [`RecordHistoryCubit`](../mobile/denik-cubit.md#symbol-f3cc9a22719a25ae) nad databází v paměti s HTTP adaptérem [`_DrzeneHttp`](#symbol-d3e276d902a35579). Hlavička souboru (ř. 1–13) uvádí, že každý test popisuje správné chování a u každého je napsáno, proč by na kódu před opravou spadl, a že pojistky klíče databáze a ID alarmů zůstávají zelené; poznámky „Dnes by spadl“ jsou historické a u několika dalších případů chybějí. Sdílený `createMockSyncService` z `test/helpers/mock_sync_service.dart` se nečetl. Syntetický e-mail a hodnoty klíčů databáze v trezoru se neopisují.

### Dohledatelné test cases

<a id="symbol-9d4212e56cad1c4d"></a>
#### 5.1 Připomínka dávky účtu A: budíky 4500 a 7001–7007 se zruší a žádný klíč `insulin_dose_*` nezůstane

**ID:** `SYMBOL-9d4212e56cad1c4d` · **Volání `test`:** ř. 281 · **Callback:** `283–306` · **Skupina:** [`main.@group:1`](#symbol-ff4e3dc790420330) · **Původní název:** `⭐ připomínka dávky „10 U ve 20:00" účtu A: budíky 4500 + 7001–7007 zrušené a žádný klíč insulin_dose_* nezůstal`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58) nad předvolbami účtu A s připomínkou dávky 10 U ve 20:00.

**Požadovaný assert contract:** Žádný klíč předvoleb nezačíná `insulin_dose_` a zrušená ID brány obsahují `InsulinDoseReminderService.notifId` a 7001 až 7007.

**Meze:** Hodnotu `notifId` test nečte; že je 4500, uvádí název a výčet v případu 5.3. Komentář ř. 284–286 popisuje stav před opravou. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-92984daf6ecd4911"></a>
#### 5.2 Připomínky tlaku (42), kontroly u lékaře (50, 51) a pizza (30) se zruší

**ID:** `SYMBOL-92984daf6ecd4911` · **Volání `test`:** ř. 308 · **Callback:** `309–326` · **Skupina:** [`main.@group:1`](#symbol-ff4e3dc790420330) · **Původní název:** `⭐ tlak (42), kontrola u lékaře (50, 51) a pizza (30) zrušené`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58).

**Požadovaný assert contract:** Zrušená ID obsahují 42, 50, 51 a 30 a žádný klíč předvoleb nezačíná `pizza_pending_` ani `bp_reminder_`.

**Meze:** Komentář ř. 310–312 popisuje stav před opravou. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-be7150771f7a1c4e"></a>
#### 5.3 Úklid neruší nic jiného než vyjmenované připomínky

**ID:** `SYMBOL-be7150771f7a1c4e` · **Volání `test`:** ř. 328 · **Callback:** `328–336` · **Skupina:** [`main.@group:1`](#symbol-ff4e3dc790420330) · **Původní název:** `⛔ úklid neruší NIC jiného — alarmy glykémie mají jiná ID`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58).

**Požadovaný assert contract:** Množina zrušených ID je přesně 4500, 7001–7007, 42, 50, 51 a 30.

**Meze:** Že alarmy glykémie mají jiná ID, se z výčtu jen vyvozuje; ID alarmů test nečte. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-e65b375734ca2993"></a>
#### 5.4 Neodeslaný práh po jídle 7,5 mmol/l účtu A se po přepnutí smaže

**ID:** `SYMBOL-e65b375734ca2993` · **Volání `test`:** ř. 341 · **Callback:** `342–352` · **Skupina:** [`main.@group:2`](#symbol-50c8a571cde0d7af) · **Původní název:** `⭐ neodeslaný práh 7,5 účtu A se ⛔ neodešle do profilu účtu B`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58) nad předvolbami s prahem po jídle 7,5 mmol/l a příznakem neodeslání.

**Požadovaný assert contract:** Práh po jídle je `null` a `UserSettingsService.isPostMealThresholdPending` vrátí `false`.

**Meze:** Že by se práh jinak odeslal do profilu účtu B, uvádí jen komentář ř. 343–345; odeslání se nezkouší. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-e6fd9a319fb1ea38"></a>
#### 5.5 Kotva připomínky tlaku účtu A zmizí

**ID:** `SYMBOL-e6fd9a319fb1ea38` · **Volání `test`:** ř. 357 · **Callback:** `358–369` · **Skupina:** [`main.@group:3`](#symbol-67c778185b64ac13) · **Původní název:** `⭐ kotva připomínky tlaku účtu A (bp_reminder_enabled_at_ms) je pryč`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58).

**Požadovaný assert contract:** Klíč `BpReminderService.kEnabledAtMs` začíná prefixem `AccountSwitchCleanup.kPrefixPripominkyTlaku` a po úklidu v předvolbách není.

**Meze:** Komentář ř. 359–362 vysvětluje, proč se kontroluje i prefix. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-04a039986da31c65"></a>
#### 5.6 Čekající volby priority CGM i náramků účtu A zmizí

**ID:** `SYMBOL-04a039986da31c65` · **Volání `test`:** ř. 371 · **Callback:** `372–381` · **Skupina:** [`main.@group:3`](#symbol-67c778185b64ac13) · **Původní název:** `⭐ čekající volba priority účtu A (CGM i náramky) je pryč`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58).

**Požadovaný assert contract:** Předvolby nemají klíč čekání `CgmPriorityServerSync.prefKeyPending` ani `WearablePriorityServerSync.prefKeyPending`.

**Meze:** Komentář ř. 373–374 je historický. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-064e893e618a4687"></a>
#### 5.7 Opsaná jména klíčů úklidu se shodují s konstantami služeb

**ID:** `SYMBOL-064e893e618a4687` · **Volání `test`:** ř. 383 · **Callback:** `384–400` · **Skupina:** [`main.@group:3`](#symbol-67c778185b64ac13) · **Původní název:** `🪤 opsaná jména klíčů sedí se službami (přejmenování nerozpojí)`

**Příprava:** Jen konstanty, bez úklidu.

**Požadovaný assert contract:** `AccountSwitchCleanup.kCgmPriorityPendingPush` a `kWearablePriorityPendingPush` se rovnají `prefKeyPending` příslušných služeb a seznam `AccountSwitchCleanup.prefsOsobni` tyto klíče obsahuje.

**Meze:** Kontroluje se jen shoda konstant, ne úklid. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-4f3023f8230c2dba"></a>
#### 5.8 Úklid příznaků nesahá na klíče databáze ani na alarmová ID

**ID:** `SYMBOL-4f3023f8230c2dba` · **Volání `test`:** ř. 402 · **Callback:** `402–415` · **Skupina:** [`main.@group:3`](#symbol-67c778185b64ac13) · **Původní název:** `⛔ úklid příznaků nesahá na klíč DB ani na alarmová ID`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58).

**Požadovaný assert contract:** Klíče databáze v trezoru mají původní syntetické hodnoty (neopisují se), `prefsOsobni` nemá klíč začínající `db_sqlcipher_key` a množina zrušených ID je přesně jako v případu 5.3.

**Meze:** ID alarmů glykémie test nečte. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-c49844b867b55cd2"></a>
#### 5.9 Klíč šifrované databáze i aktivní slot přežijí úklid

**ID:** `SYMBOL-c49844b867b55cd2` · **Volání `test`:** ř. 419 · **Callback:** `419–433` · **Skupina:** [`main.@group:4`](#symbol-a7066d40b0d9fb5c) · **Původní název:** `db_sqlcipher_key i sloty _v<n> + aktivní slot přežijí`

**Příprava:** [`main.prepni`](#symbol-09617bc1880fdb58).

**Požadovaný assert contract:** Klíče databáze v trezoru zůstanou, předvolby mají `PrefKeys.dbKeyActiveSlot` a `PrefKeys.dbKeyCreatedAt`, `AccountSwitchCleanup.trezorOsobni` nemá klíč začínající `db_sqlcipher_key` a biometrický e-mail i čas příští kontroly z trezoru zmizí.

**Meze:** „Nikdy“ z názvu skupiny dokládá jen tento úklid. Vazba: případ ověřuje úklid připomínek, předvoleb a trezoru při přepnutí účtu; výše dávky ani prahy se nehodnotí.

<a id="symbol-4d47d8545e8f3d40"></a>
#### 5.10 Účet B neuvidí tabletu 5 g z paměti služby katalogu účtu A

**ID:** `SYMBOL-4d47d8545e8f3d40` · **Volání `test`:** ř. 438 · **Callback:** `438–462` · **Skupina:** [`main.@group:5`](#symbol-350019dc31de6cdf) · **Původní název:** `⭐ účet B ⛔ neuvidí tabletu 5 g účtu A (paměť služby)`

**Příprava:** Aktivní účet 1; [`RescueCatalogService`](../mobile/katalog-lecby-hypo.md#symbol-4c6d240a61d55680) s [`_RescueApi`](#symbol-86e48b6528cb44e0) uloží tabletu 5 g; potom nová generace ([`AccountScope.bumpGeneration`](../mobile/ucet-scope.md#symbol-b11176d0f5419d17)), úklid s trezorem a bránou a aktivní účet 2.

**Požadovaný assert contract:** Před přepnutím má katalog 1 položku; po přepnutí je prázdný a předvolby nemají žádný klíč z `RescueCatalogService.klicePrefs`.

**Meze:** Komentář ř. 439–440 popisuje stav před opravou. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-f04a1689f367fddb"></a>
#### 5.11 Změna účtu bez úklidu stačí k zahození paměti katalogu

**ID:** `SYMBOL-f04a1689f367fddb` · **Volání `test`:** ř. 464 · **Callback:** `464–474` · **Skupina:** [`main.@group:5`](#symbol-350019dc31de6cdf) · **Původní název:** `⭐ i BEZ úklidu stačí změna účtu — paměť se zahodí`

**Příprava:** Aktivní účet 1, katalog s [`_RescueApi`](#symbol-86e48b6528cb44e0) uloží tabletu 5 g, potom aktivní účet 2.

**Požadovaný assert contract:** Katalog je prázdný.

**Meze:** Že změna účtu „bumpne generaci“, uvádí jen komentář ř. 471. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-920cda42f6b1ae00"></a>
#### 5.12 Odpověď serveru účtu A, která dorazí po přepnutí, se do katalogu nezapíše

**ID:** `SYMBOL-920cda42f6b1ae00` · **Volání `test`:** ř. 476 · **Callback:** `477–498` · **Skupina:** [`main.@group:5`](#symbol-350019dc31de6cdf) · **Původní název:** `⭐ odpověď serveru účtu A, která dorazí PO přepnutí, se nezapíše`

**Příprava:** Prázdné předvolby, aktivní účet 1, [`_RescueApi`](#symbol-86e48b6528cb44e0) se serverovou tabletou a podrženým `list`; `refresh(force: true)`, po zavolání `list` přepnutí na účet 2 a uvolnění.

**Požadovaný assert contract:** Katalog je prázdný a vlastník katalogu v předvolbách není 2.

**Meze:** Komentář ř. 478–479 popisuje stav před opravou. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-383758685f58905c"></a>
#### 5.13 Rychlé úpravy katalogu: na server dojde poslední a příznak `dirty` zmizí až potom

**ID:** `SYMBOL-383758685f58905c` · **Volání `test`:** ř. 503 · **Callback:** `504–523` · **Skupina:** [`main.@group:6`](#symbol-391225f364ae7f55) · **Původní název:** `save(5 g) → během PUT save(4 g) → druhý PUT se 4 g, dirty až pak`

**Příprava:** Prázdné předvolby, [`_RescueApi`](#symbol-86e48b6528cb44e0) s podrženým `putAll`; uložení tablety 5 g, během prvního `putAll` uložení tablety 4 g, uvolnění.

**Požadovaný assert contract:** Odejdou 2 volání `putAll`, poslední nese právě jednu položku s `grams_per_unit` 4,0 a `rescue_catalog_dirty` je `false`.

**Meze:** Komentář ř. 505–507 popisuje stav před opravou. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-d6e86f6b287e15d5"></a>
#### 5.14 Bez souběhu odejde jediné volání `putAll`

**ID:** `SYMBOL-d6e86f6b287e15d5` · **Volání `test`:** ř. 525 · **Callback:** `525–531` · **Skupina:** [`main.@group:6`](#symbol-391225f364ae7f55) · **Původní název:** `⛔ bez souběhu jen jeden PUT (žádné zbytečné opakování)`

**Příprava:** Prázdné předvolby, [`_RescueApi`](#symbol-86e48b6528cb44e0) bez podržení a uložení tablety 5 g.

**Požadovaný assert contract:** Seznam odeslaných má 1 položku.

**Meze:** Zkouší se jediné uložení. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-653c5aeef95b42a7"></a>
#### 5.15 Cache odpovědí: po nové generaci účtu se odpověď účtu A nevrátí

**ID:** `SYMBOL-653c5aeef95b42a7` · **Volání `test`:** ř. 536 · **Callback:** `537–552` · **Skupina:** [`main.@group:7`](#symbol-d926098eddb62cc5) · **Původní název:** `⭐ léčby hypo účtu A z cache ⛔ nedostane účet B (generace)`

**Příprava:** Klíč `rescue:list:-:-`, TTL 30 s a načítání přes [`main.@group:7.@test:1.nacti`](#symbol-745d6c64d742ba6a); [`AsyncTtlCache.run`](../mobile/proaktivni-klient-cache.md#symbol-3ad986cea23b51d2) pro `A`, `bumpGeneration`, znovu pro `B`.

**Požadovaný assert contract:** První volání vrátí `A`, druhé `B` a načítalo se 2×.

**Meze:** Komentář ř. 538–539 popisuje stav před opravou. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-b8283934d6ae145e"></a>
#### 5.16 Úklid při přepnutí vyprázdní cache

**ID:** `SYMBOL-b8283934d6ae145e` · **Volání `test`:** ř. 554 · **Callback:** `555–565` · **Skupina:** [`main.@group:7`](#symbol-d926098eddb62cc5) · **Původní název:** `⭐ úklid při přepnutí cache vyprázdní (AsyncTtlCache.clear)`

**Příprava:** Klíč `oura:latest`, TTL 5 minut a načítání přes [`main.@group:7.@test:2.nacti`](#symbol-fdba66c22619fbea); volání, [`main.prepni`](#symbol-09617bc1880fdb58) a nové volání.

**Požadovaný assert contract:** Načítalo se 2×.

**Meze:** Že cache vyprázdní právě `AsyncTtlCache.clear`, uvádí jen název. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-26f37638721638c2"></a>
#### 5.17 Bez přepnutí cache dál funguje

**ID:** `SYMBOL-26f37638721638c2` · **Volání `test`:** ř. 567 · **Callback:** `567–575` · **Skupina:** [`main.@group:7`](#symbol-d926098eddb62cc5) · **Původní název:** `⛔ bez přepnutí cache dál funguje (1 požadavek)`

**Příprava:** Klíč `proactive:recovery`, TTL 5 minut a načítání přes [`main.@group:7.@test:3.nacti`](#symbol-9d958ba1153c3aa2); opakované volání bez přepnutí.

**Požadovaný assert contract:** Načítalo se jednou.

**Meze:** Vypršení TTL se nezkouší. Vazba: případ ověřuje katalog léčby hypo nebo cache při změně účtu; nejde o výpočet.

<a id="symbol-0a9b46d4f446e3e6"></a>
#### 5.18 Hledání účtu A doběhnuvší po zavření cubitu a přepnutí účtu nic nevloží

**ID:** `SYMBOL-0a9b46d4f446e3e6` · **Volání `test`:** ř. 624 · **Callback:** `626–641` · **Skupina:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2) · **Původní název:** `🔒 M35: hledání účtu A doběhne až po zavření + přepnutí ⇒ 0 vložených řádků`

**Příprava:** Cubit z [`main.@group:8.cubitS`](#symbol-8f4b326bfd734d98) nad [`main.@group:8.dioS`](#symbol-ec30c83c40478e64) s adaptérem [`_DrzeneHttp`](#symbol-d3e276d902a35579), který drží odpověď s jídlem z [`main.@group:8.jidloZeServeru`](#symbol-b4b8301fd4b0f818) (účet 1); čekání přes [`main.@group:8.ustal`](#symbol-2244ecd945ffa64c); `searchServerForTest` s výrazem `pizza`, po zavolání `bumpGeneration`, zavření cubitu a uvolnění odpovědi.

**Požadovaný assert contract:** Jídlo se serverovým ID 9001 v databázi není.

**Meze:** Čekání `ustal` je pevných 50 ms. Komentář ř. 627–628 popisuje stav před opravou. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-1ac676fe22c835cb"></a>
#### 5.19 Přepnutí účtu během hledání při otevřené obrazovce nic nevloží

**ID:** `SYMBOL-1ac676fe22c835cb` · **Volání `test`:** ř. 643 · **Callback:** `644–658` · **Skupina:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2) · **Původní název:** `🔒 M35: přepnutí účtu během hledání (obrazovka otevřená) ⇒ nic`

**Příprava:** Cubit z [`main.@group:8.cubitS`](#symbol-8f4b326bfd734d98) nad [`main.@group:8.dioS`](#symbol-ec30c83c40478e64) s adaptérem [`_DrzeneHttp`](#symbol-d3e276d902a35579) a jídlem z [`main.@group:8.jidloZeServeru`](#symbol-b4b8301fd4b0f818) (účet 1); hledání, po zavolání `bumpGeneration` a uvolnění odpovědi; cubit se zavře až nakonec.

**Požadovaný assert contract:** Jídlo 9001 v databázi není.

**Meze:** Čekání `ustal` je pevných 50 ms. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-0848c61518af123d"></a>
#### 5.20 Řádek s cizím `user_id` se nevloží, řádek bez něj dostane aktivní účet

**ID:** `SYMBOL-0848c61518af123d` · **Volání `test`:** ř. 660 · **Callback:** `661–689` · **Skupina:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2) · **Původní název:** `🔒 M35: řádek s cizím user_id se nevloží; bez user_id = aktivní účet`

**Příprava:** `AccountScope` s aktivním účtem 2 registrovaný v `GetIt`; hledání s jídlem z [`main.@group:8.jidloZeServeru`](#symbol-b4b8301fd4b0f818) pro účet 1, potom hledání s jídlem bez `user_id`, obojí přes [`main.@group:8.cubitS`](#symbol-8f4b326bfd734d98).

**Požadovaný assert contract:** Po prvním hledání jídlo 9001 v databázi není; po druhém je a má `userId` 2.

**Meze:** Komentář ř. 662–663 popisuje stav před opravou. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-d44d85db72c219ab"></a>
#### 5.21 Vlastní rozsah od 20. 9. do 21. 9. obsahuje oběd 21. 9. ve 12:00

**ID:** `SYMBOL-d44d85db72c219ab` · **Volání `test`:** ř. 691 · **Callback:** `691–721` · **Skupina:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2) · **Původní název:** `⭐ M36: rozsah 20.–21. 9. obsahuje oběd 21. 9. ve 12:00`

**Příprava:** Jídlo `obed-21-9` v databázi s časem 21. 9. 2026 12:00; cubit z [`main.@group:8.cubitS`](#symbol-8f4b326bfd734d98) s výchozím `Dio()` bez podvrženého adaptéru a `setCustomRange` od 20. 9. 2026 do 21. 9. 2026.

**Požadovaný assert contract:** Položky stavu obsahují `obed-21-9` a `dateTo` je poslední milisekunda 21. 9. 2026.

**Meze:** Komentář ř. 692–693 popisuje stav před opravou. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-13e150e6bd346fcd"></a>
#### 5.22 Po hledání se vrátí vlastní rozsah

**ID:** `SYMBOL-13e150e6bd346fcd` · **Volání `test`:** ř. 723 · **Callback:** `724–739` · **Skupina:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2) · **Původní název:** `⭐ M36: po hledání se vrátí VLASTNÍ rozsah (ne „od r. 2000")`

**Příprava:** Cubit z [`main.@group:8.cubitS`](#symbol-8f4b326bfd734d98); `setCustomRange` od 1. 9. 2026 do 3. 9. 2026, `setSearching(true)` a `setSearching(false)`.

**Požadovaný assert contract:** Během hledání začíná rozsah rokem 2000; po něm začíná 1. 9. 2026, končí poslední milisekundou 3. 9. 2026 a `presetDays` je 0.

**Meze:** Komentář ř. 725–727 popisuje stav před opravou. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-8e7a67502919b171"></a>
#### 5.23 Čip „Dnes“ v 0:30 začíná dnešní půlnocí

**ID:** `SYMBOL-8e7a67502919b171` · **Volání `test`:** ř. 741 · **Callback:** `742–753` · **Skupina:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2) · **Původní název:** `⭐ M36: čip „Dnes" v 0:30 = od dnešní půlnoci (ne včerejší večer)`

**Příprava:** [`rozsahPresetu`](../mobile/denik-cubit.md#symbol-14d86a5bf306b52f) pro 1 den v 26. 9. 2026 0:30 a pro 7 dní v 26. 9. 2026 10:00.

**Požadovaný assert contract:** Rozsah 1 dne začíná 26. 9. 2026 0:00 a končí poslední milisekundou dne; rozsah 7 dní začíná 19. 9. 2026 10:00.

**Meze:** Komentář ř. 743–744 popisuje stav před opravou. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-a2dbc67e15a97c3c"></a>
#### 5.24 Počáteční rozsah kalendáře leží uvnitř jeho mezí

**ID:** `SYMBOL-a2dbc67e15a97c3c` · **Volání `test`:** ř. 755 · **Callback:** `755–776` · **Skupina:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2) · **Původní název:** `M36: kalendář dostane počáteční rozsah vždy uvnitř svých mezí`

**Příprava:** [`pocatecniRozsahKalendare`](../mobile/denik-helpery.md#symbol-3db112410c2aae17) s počátkem v roce 2000, koncem 26. 9. 2026 a mezemi od 365 dní před 26. 9. 2026 10:00 do tohoto času.

**Požadovaný assert contract:** Výsledek začíná prvním dnem mezí a končí 26. 9. 2026; pro rozsah 2000 až 2001 zcela mimo meze je `null`.

**Meze:** Zkouší se jediný stav mezí. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-08b6f05aa68970b9"></a>
#### 5.25 Čas jídla o 10 minut v budoucnu vrátí hlášku

**ID:** `SYMBOL-08b6f05aa68970b9` · **Volání `test`:** ř. 781 · **Callback:** `781–791` · **Skupina:** [`main.@group:9`](#symbol-6fe7a9e2ffa14308) · **Původní název:** `⭐ +10 min ⇒ hláška (server by úpravu odmítl 422 a visela by)`

**Příprava:** [`chybaCasuJidla`](../mobile/denik-helpery.md#symbol-f1b5c14c0b32bd3a) s českou lokalizací a `now` 26. 9. 2026 12:00.

**Požadovaný assert contract:** Výsledek není `null`.

**Meze:** Text hlášky se nekontroluje; že by server úpravu odmítl stavem 422, uvádí jen název. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

<a id="symbol-defa86bec3c144dc"></a>
#### 5.26 Čas o 4 minuty v budoucnu i 3 hodiny v minulosti je v pořádku

**ID:** `SYMBOL-defa86bec3c144dc` · **Volání `test`:** ř. 793 · **Callback:** `793–811` · **Skupina:** [`main.@group:9`](#symbol-6fe7a9e2ffa14308) · **Původní název:** `+4 min i minulost ⇒ v pořádku`

**Příprava:** `chybaCasuJidla` s českou lokalizací a `now` 26. 9. 2026 12:00.

**Požadovaný assert contract:** Výsledek je pro každý zkoušený čas `null`.

**Meze:** Hranice mezi 4 a 10 minutami se nezkouší. Vazba: případ ověřuje historii záznamů a rozsah dat; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-42181c84ff0a5f5a"></a>
#### `_TrezorVPameti`

**ID:** `SYMBOL-42181c84ff0a5f5a` · **Umístění:** `52–82` · **Role:** atrapa nebo třída na oko

Trezor v paměti implementující `FlutterSecureStorage`: veřejná mapa `data`, čtení a mazání podle klíče; ostatní členy rozhraní propadnou do `noSuchMethod`. Podle výskytu jména ve zdroji ho žádný z 26 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-ee46ecc539b373fc), [`main.@setUp:1`](#symbol-1304e85b46b238d0).

<a id="symbol-cbe2c41ecd05a854"></a>
#### `_TrezorVPameti.read`

**ID:** `SYMBOL-cbe2c41ecd05a854` · **Umístění:** `55–65` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-42181c84ff0a5f5a)

Asynchronně vrátí hodnotu klíče z `data`, nebo `null`; volby platforem ignoruje.

<a id="symbol-61b89f6eaaa93391"></a>
#### `_TrezorVPameti.delete`

**ID:** `SYMBOL-61b89f6eaaa93391` · **Umístění:** `67–78` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-42181c84ff0a5f5a)

Asynchronně odstraní klíč z `data`; volby platforem ignoruje.

<a id="symbol-c3327c960d44bb68"></a>
#### `_TrezorVPameti.noSuchMethod`

**ID:** `SYMBOL-c3327c960d44bb68` · **Umístění:** `80–81` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-42181c84ff0a5f5a)

Předá nevyřešené volání `super.noSuchMethod`, takže volání jiného člena rozhraní za běhu skončí chybou.

<a id="symbol-6a8853bf496015be"></a>
#### `_Brana`

**ID:** `SYMBOL-6a8853bf496015be` · **Umístění:** `84–110` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 84, deklarace na ř. 85: notifikační brána na oko implementující `NotificationGateway`; zapisuje jen zrušená ID do seznamu `zruseno`. Podle výskytu jména ve zdroji ho žádný z 26 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-ee46ecc539b373fc), [`main.@setUp:1`](#symbol-1304e85b46b238d0).

<a id="symbol-880a362ac37625a0"></a>
#### `_Brana.cancel`

**ID:** `SYMBOL-880a362ac37625a0` · **Umístění:** `88–91` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-6a8853bf496015be)

Zapíše ID do seznamu `zruseno`.

<a id="symbol-69a551dceabdfea5"></a>
#### `_Brana.show`

**ID:** `SYMBOL-69a551dceabdfea5` · **Umístění:** `93–94` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-6a8853bf496015be)

Nic nedělá.

<a id="symbol-e1abf71f1bbffd3a"></a>
#### `_Brana.scheduleExact`

**ID:** `SYMBOL-e1abf71f1bbffd3a` · **Umístění:** `96–102` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-6a8853bf496015be)

Vrátí `false`; nic neplánuje.

<a id="symbol-c6548f160f0668d0"></a>
#### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-c6548f160f0668d0` · **Umístění:** `104–105` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-6a8853bf496015be)

Vrátí prázdnou množinu.

<a id="symbol-15da25339a338790"></a>
#### `_Brana.noSuchMethod`

**ID:** `SYMBOL-15da25339a338790` · **Umístění:** `108–109` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-6a8853bf496015be)

Předá nevyřešené volání `super.noSuchMethod`; komentář ř. 107 to zdůvodňuje možným rozšířením rozhraní jiným balíkem.

<a id="symbol-86e48b6528cb44e0"></a>
#### `_RescueApi`

**ID:** `SYMBOL-86e48b6528cb44e0` · **Umístění:** `112–160` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 112, deklarace na ř. 113: serverový katalog léčby hypo na oko implementující `RescueItemsApiClient`: položky serveru, seznam odeslaných `putAll`, volitelné `Completer` pro podržení `list` a `putAll` a značky `listZavolan` a `putZavolan`. Podle výskytu jména ve zdroji ho používá 5 z 26 případů modulu (č. 5.10, 5.11, 5.12, 5.13, 5.14).

<a id="symbol-5645d655824102fa"></a>
#### `_RescueApi.list`

**ID:** `SYMBOL-5645d655824102fa` · **Umístění:** `123–139` · **Role:** člen třídy · **Vlastník:** [`_RescueApi`](#symbol-86e48b6528cb44e0)

Dokončí `listZavolan`, pokud ještě není dokončený; je-li nastavené `drzList`, vynuluje ho a počká na něj; vrátí položky serveru a prázdné návrhy.

<a id="symbol-6c31207f4e8501ac"></a>
#### `_RescueApi.putAll`

**ID:** `SYMBOL-6c31207f4e8501ac` · **Umístění:** `141–153` · **Role:** člen třídy · **Vlastník:** [`_RescueApi`](#symbol-86e48b6528cb44e0)

Zapíše odeslané položky a dokončí `putZavolan`, pokud ještě není dokončený; je-li nastavené `drzPut`, vynuluje ho a počká na něj; vrátí prázdný seznam.

<a id="symbol-4129066e5be06dcb"></a>
#### `_RescueApi.delete`

**ID:** `SYMBOL-4129066e5be06dcb` · **Umístění:** `155–156` · **Role:** člen třídy · **Vlastník:** [`_RescueApi`](#symbol-86e48b6528cb44e0)

Nic nedělá.

<a id="symbol-0943eb93bc5c2860"></a>
#### `_RescueApi.noSuchMethod`

**ID:** `SYMBOL-0943eb93bc5c2860` · **Umístění:** `158–159` · **Role:** člen třídy · **Vlastník:** [`_RescueApi`](#symbol-86e48b6528cb44e0)

Předá nevyřešené volání `super.noSuchMethod`.

<a id="symbol-ad499a1401855580"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-ad499a1401855580` · **Umístění:** `162` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `ApiClient`. Podle výskytu jména ve zdroji ho žádný z 26 případů modulu nepoužívá přímo; používá ho helper [`main.@group:8.cubitS`](#symbol-8f4b326bfd734d98).

<a id="symbol-d3e276d902a35579"></a>
#### `_DrzeneHttp`

**ID:** `SYMBOL-d3e276d902a35579` · **Umístění:** `164–191` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 164, deklarace na ř. 165: HTTP adaptér na oko pro hledání v Deníku; drží odpověď s předaným tělem, dokud test nedokončí `pustit`. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 5.18, 5.19, 5.20); dále helper [`main.@group:8.dioS`](#symbol-ec30c83c40478e64).

<a id="symbol-db0e29d5f8e3bb5c"></a>
#### `_DrzeneHttp.new`

**ID:** `SYMBOL-db0e29d5f8e3bb5c` · **Umístění:** `166` · **Role:** člen třídy · **Vlastník:** [`_DrzeneHttp`](#symbol-d3e276d902a35579)

Konstruktor: uloží tělo odpovědi.

<a id="symbol-9d9cde1bbf04f850"></a>
#### `_DrzeneHttp.fetch`

**ID:** `SYMBOL-9d9cde1bbf04f850` · **Umístění:** `172–187` · **Role:** člen třídy · **Vlastník:** [`_DrzeneHttp`](#symbol-d3e276d902a35579)

Dokončí `zavolano`, pokud ještě není dokončené, počká na `pustit` a vrátí tělo jako JSON se stavem 200 a hlavičkou `application/json`.

<a id="symbol-648df76a42fe9116"></a>
#### `_DrzeneHttp.close`

**ID:** `SYMBOL-648df76a42fe9116` · **Umístění:** `189–190` · **Role:** člen třídy · **Vlastník:** [`_DrzeneHttp`](#symbol-d3e276d902a35579)

Nic nedělá.

<a id="symbol-916a46a7d7bf8adc"></a>
#### `_prefsUctuA`

**ID:** `SYMBOL-916a46a7d7bf8adc` · **Umístění:** `209–241` · **Role:** pomocná definice

Doc komentář na ř. 209, deklarace na ř. 210: vrátí mapu s 20 předvolbami „telefonu účtu A“: připomínku dávky (zapnutá, 20:00, 10 U, typ `long`, čekající uložení), připomínku tlaku (zapnutá, interval 14, kotva zapnutí), čekající pizza dávku 2,0 U s názvem jídla, čekající volby priority CGM a náramků, neodeslaný práh po jídle 7,5 mmol/l, katalog léčby hypo s tabletou 5 g (vlastník 1, neodeslaný) a značky zařízení `dbKeyActiveSlot` a `dbKeyCreatedAt`. Podle výskytu jména ve zdroji ho žádný z 26 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-1304e85b46b238d0).

<a id="symbol-3d688191dd8472ed"></a>
#### `_trezorUctuA`

**ID:** `SYMBOL-3d688191dd8472ed` · **Umístění:** `243–249` · **Role:** pomocná definice

Vrátí mapu trezoru účtu A se 4 klíči: biometrický e-mail (syntetický, neopisuje se), čas příští kontroly a klíče databáze `db_sqlcipher_key` a `db_sqlcipher_key_v2` (syntetické hodnoty, neopisují se). Podle výskytu jména ve zdroji ho žádný z 26 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-1304e85b46b238d0).

<a id="symbol-ee46ecc539b373fc"></a>
#### `main`

**ID:** `SYMBOL-ee46ecc539b373fc` · **Umístění:** `251–813` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje trezor a bránu. Lokální `void main()` registruje `setUp`, `tearDown` a 9 skupin a definuje lokální funkci [`main.prepni`](#symbol-09617bc1880fdb58); volajícím je testovací framework.

<a id="symbol-1304e85b46b238d0"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-1304e85b46b238d0` · **Volání:** ř. 257 · **Umístění:** `257–263` · **Role:** registrační kořen

Před každým případem nastaví mockované předvolby z [`_prefsUctuA`](#symbol-916a46a7d7bf8adc), založí [`_TrezorVPameti`](#symbol-42181c84ff0a5f5a) naplněný z [`_trezorUctuA`](#symbol-3d688191dd8472ed) a [`_Brana`](#symbol-6a8853bf496015be), nastaví bránu jako `gatewayOverride` pizza připomínek a vyprázdní [`AsyncTtlCache`](../mobile/proaktivni-klient-cache.md#symbol-ceab23b635d5e395).

<a id="symbol-67507ae116b31015"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-67507ae116b31015` · **Volání:** ř. 265 · **Umístění:** `265–269` · **Role:** registrační kořen

Po každém případu vrátí `gatewayOverride` na `null`, vyprázdní cache a resetuje `GetIt`.

<a id="symbol-09617bc1880fdb58"></a>
#### `main.prepni`

**ID:** `SYMBOL-09617bc1880fdb58` · **Umístění:** `271–277` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-ee46ecc539b373fc)

Lokální helper: zavolá [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) s trezorem a bránou a vrátí instanci `SharedPreferences`. Podle výskytu jména ve zdroji ho používá 9 z 26 případů modulu (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.8, 5.9, 5.16).

<a id="symbol-ff4e3dc790420330"></a>
#### `main.@group:1`

**ID:** `SYMBOL-ff4e3dc790420330` · **Volání:** ř. 280 · **Umístění:** `280–337` · **Role:** registrační kořen

Skupina `⭐ M07: připomínky účtu A po přepnutí ⛔ nepřijdou` registruje 3 případy (č. 5.1, 5.2, 5.3).

<a id="symbol-50c8a571cde0d7af"></a>
#### `main.@group:2`

**ID:** `SYMBOL-50c8a571cde0d7af` · **Volání:** ř. 340 · **Umístění:** `340–353` · **Role:** registrační kořen

Skupina `PŘEDAT P3: práh kontroly po jídle` registruje 1 případ (č. 5.4).

<a id="symbol-67c778185b64ac13"></a>
#### `main.@group:3`

**ID:** `SYMBOL-67c778185b64ac13` · **Volání:** ř. 356 · **Umístění:** `356–416` · **Role:** registrační kořen

Skupina `V4-Z: nové osobní příznaky z V4-A a V4-F2` registruje 4 případy (č. 5.5, 5.6, 5.7, 5.8).

<a id="symbol-a7066d40b0d9fb5c"></a>
#### `main.@group:4`

**ID:** `SYMBOL-a7066d40b0d9fb5c` · **Volání:** ř. 418 · **Umístění:** `418–434` · **Role:** registrační kořen

Skupina `🔴🔴 ⛔ klíč šifrované databáze se NIKDY nemaže (AUD-04)` registruje 1 případ (č. 5.9).

<a id="symbol-350019dc31de6cdf"></a>
#### `main.@group:5`

**ID:** `SYMBOL-350019dc31de6cdf` · **Volání:** ř. 437 · **Umístění:** `437–499` · **Role:** registrační kořen

Skupina `🔒 M50: katalog „Čím léčím hypo" účtu A po přepnutí` registruje 3 případy (č. 5.10, 5.11, 5.12).

<a id="symbol-391225f364ae7f55"></a>
#### `main.@group:6`

**ID:** `SYMBOL-391225f364ae7f55` · **Volání:** ř. 502 · **Umístění:** `502–532` · **Role:** registrační kořen

Skupina `⭐ M51: dvě rychlé úpravy katalogu ⇒ na server dojde ta druhá` registruje 2 případy (č. 5.13, 5.14).

<a id="symbol-d926098eddb62cc5"></a>
#### `main.@group:7`

**ID:** `SYMBOL-d926098eddb62cc5` · **Volání:** ř. 535 · **Umístění:** `535–576` · **Role:** registrační kořen

Skupina `🔒 M64: cache odpovědí serveru po přepnutí účtu` registruje 3 případy (č. 5.15, 5.16, 5.17).

<a id="symbol-745d6c64d742ba6a"></a>
#### `main.@group:7.@test:1.nacti`

**ID:** `SYMBOL-745d6c64d742ba6a` · **Umístění:** `541–544` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:7.@test:1`](#symbol-653c5aeef95b42a7)

Lokální funkce případu 5.15: zvýší počítadlo volání a vrátí předaný řetězec. Volá se na ř. 548 a ř. 550.

<a id="symbol-fdba66c22619fbea"></a>
#### `main.@group:7.@test:2.nacti`

**ID:** `SYMBOL-fdba66c22619fbea` · **Umístění:** `557` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:7.@test:2`](#symbol-b8283934d6ae145e)

Lokální funkce případu 5.16: zvýší počítadlo a vrátí jeho novou hodnotu. Předává se jako načítací funkce na ř. 561 a ř. 563.

<a id="symbol-9d958ba1153c3aa2"></a>
#### `main.@group:7.@test:3.nacti`

**ID:** `SYMBOL-9d958ba1153c3aa2` · **Umístění:** `569` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:7.@test:3`](#symbol-26f37638721638c2)

Lokální funkce případu 5.17: zvýší počítadlo a vrátí jeho novou hodnotu. Předává se jako načítací funkce na ř. 572 a ř. 573.

<a id="symbol-a4e8e96b6cb897f2"></a>
#### `main.@group:8`

**ID:** `SYMBOL-a4e8e96b6cb897f2` · **Volání:** ř. 579 · **Umístění:** `579–777` · **Role:** registrační kořen

Skupina `Historie záznamů (M35, M36)` registruje `setUp`, `tearDown` a 7 případů (č. 5.18, 5.19, 5.20, 5.21, 5.22, 5.23, 5.24) a definuje lokální funkce [`main.@group:8.cubitS`](#symbol-8f4b326bfd734d98), [`main.@group:8.jidloZeServeru`](#symbol-b4b8301fd4b0f818), [`main.@group:8.ustal`](#symbol-2244ecd945ffa64c), [`main.@group:8.dioS`](#symbol-ec30c83c40478e64). Deklaruje databázi.

<a id="symbol-3374a88805d331e3"></a>
#### `main.@group:8.@setUp:1`

**ID:** `SYMBOL-3374a88805d331e3` · **Volání:** ř. 582 · **Umístění:** `582–584` · **Role:** registrační kořen

Před každým případem skupiny založí `AppDatabase` v paměti.

<a id="symbol-6155443d0cc56f10"></a>
#### `main.@group:8.@tearDown:1`

**ID:** `SYMBOL-6155443d0cc56f10` · **Volání:** ř. 586 · **Umístění:** `586–588` · **Role:** registrační kořen

Po každém případu skupiny databázi zavře.

<a id="symbol-8f4b326bfd734d98"></a>
#### `main.@group:8.cubitS`

**ID:** `SYMBOL-8f4b326bfd734d98` · **Umístění:** `590–603` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2)

Lokální helper skupiny: založí [`RecordHistoryCubit`](../mobile/denik-cubit.md#symbol-f3cc9a22719a25ae) nad DAO databáze v paměti, se sdíleným `createMockSyncService` a s atrapou [`_MockApiClient`](#symbol-ad499a1401855580), jejíž `dio` vrací předaný `Dio`. Podle výskytu jména ve zdroji ho používá 5 z 26 případů modulu (č. 5.18, 5.19, 5.20, 5.21, 5.22).

<a id="symbol-b4b8301fd4b0f818"></a>
#### `main.@group:8.jidloZeServeru`

**ID:** `SYMBOL-b4b8301fd4b0f818` · **Umístění:** `605–613` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2)

Lokální helper skupiny: vrátí serverový záznam jídla s ID 9001, volitelným `user_id`, jídlem 5, názvem, porcí 1,0 `ks` a časem 20. 9. 2026 12:00. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 5.18, 5.19, 5.20).

<a id="symbol-2244ecd945ffa64c"></a>
#### `main.@group:8.ustal`

**ID:** `SYMBOL-2244ecd945ffa64c` · **Umístění:** `617–618` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2)

Lokální helper skupiny: počká 50 ms, aby doběhlo asynchronní načítání cubitu (komentář ř. 615–616). Podle výskytu jména ve zdroji ho používá 5 z 26 případů modulu (č. 5.18, 5.19, 5.20, 5.21, 5.22).

<a id="symbol-ec30c83c40478e64"></a>
#### `main.@group:8.dioS`

**ID:** `SYMBOL-ec30c83c40478e64` · **Umístění:** `620–622` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:8`](#symbol-a4e8e96b6cb897f2)

Lokální helper skupiny: založí `Dio` s adresou `https://test.local` a předaným adaptérem. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 5.18, 5.19, 5.20).

<a id="symbol-6fe7a9e2ffa14308"></a>
#### `main.@group:9`

**ID:** `SYMBOL-6fe7a9e2ffa14308` · **Volání:** ř. 780 · **Umístění:** `780–812` · **Role:** registrační kořen

Skupina `V2b-5 / O62: čas jídla v budoucnu` registruje 2 případy (č. 5.25, 5.26).

## Modul 6: `rychlost_nedeli_malym_dt_test.dart`

**Zdroj:** `mobile/test/core/services/rychlost_nedeli_malym_dt_test.dart`

Případy volají [`trendRateMmolPerMin`](../mobile/cgm-rychlost.md#symbol-2d86eb50d4595340) nad řadami z [`_rada`](#symbol-cfb63a06106cb0f6) a v jednom případu porovnávají konstanty výpočtu rychlosti. Hlavička souboru (ř. 1–27) popisuje přechod od textové kontroly zdroje k volání funkce a uvádí čísla ze simulace nad historickými daty; jsou to tvrzení autora testu, zde neověřená. Glykémie je v mmol/l, rychlost v mmol/l/min.

### Dohledatelné test cases

<a id="symbol-370033e7ffae778f"></a>
#### 6.1 Pomocná řada jde od nejnovějšího bodu k nejstaršímu

**ID:** `SYMBOL-370033e7ffae778f` · **Volání `test`:** ř. 50 · **Callback:** `50–54` · **Skupina:** [`main.@group:1`](#symbol-b83cc37a54a36532) · **Původní název:** `⭐ pomocník opravdu vyrábí řadu NEJNOVĚJŠÍ → NEJSTARŠÍ`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 60 s s hodnotami 5, 6 a 7 mmol/l.

**Požadovaný assert contract:** První čas je po druhém a druhý po třetím.

**Meze:** Kontroluje se jen pořadí časů, ne rozteč. Vazba: případ kontroluje pomocníka testu; nejde o výpočet rychlosti.

<a id="symbol-3b97bd99d92ed563"></a>
#### 6.2 Konstanty výpočtu rychlosti drží vzájemné vztahy

**ID:** `SYMBOL-3b97bd99d92ed563` · **Volání `test`:** ř. 56 · **Callback:** `56–71` · **Skupina:** [`main.@group:1`](#symbol-b83cc37a54a36532) · **Původní název:** `⭐ konstanty drží pohromadě — ⛔ nová metoda POHLCUJE starou mez`

**Příprava:** Konstanty `kTrendTargetSpanMin`, `kMinRateGapSeconds`, `kTrendMaxSpanMin` a `kDenseSourceMaxGapSeconds`; jejich hodnoty test nečte.

**Požadovaný assert contract:** `kTrendTargetSpanMin` × 60 je alespoň `kMinRateGapSeconds`, `kTrendMaxSpanMin` je větší než `kTrendTargetSpanMin` a `kDenseSourceMaxGapSeconds` leží v rozsahu 61 až 300 včetně.

**Meze:** Kontroluje se jen vztah konstant, ne jejich hodnoty. Komentář ř. 57 jmenuje dolní mez 30 s; hodnotu `kMinRateGapSeconds` test nečte. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-9b95514b69e92c07"></a>
#### 6.3 Rovnoměrný pád 0,1 mmol/l za minutu vyjde jako −0,1 mmol/l/min

**ID:** `SYMBOL-9b95514b69e92c07` · **Volání `test`:** ř. 75 · **Callback:** `75–84` · **Skupina:** [`main.@group:2`](#symbol-849dba7243b5b89b) · **Původní název:** `✅ rovnoměrný pád se spočítá správně`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 60 s s hodnotami od 6,0 do 6,7 mmol/l od nejnovější.

**Požadovaný assert contract:** Výsledek je −0,1 s tolerancí 0,0001.

**Meze:** Komentář ř. 76–77 uvádí odstup těžišť 5 minut; ten se z výsledku jen vyvozuje. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-9693c7fee4736a65"></a>
#### 6.4 Jediný ustřelený nejnovější bod pohne výsledkem méně než o 0,5 mmol/l/min

**ID:** `SYMBOL-9693c7fee4736a65` · **Volání `test`:** ř. 86 · **Callback:** `86–112` · **Skupina:** [`main.@group:2`](#symbol-849dba7243b5b89b) · **Původní název:** `⭐⭐ JEDEN ustřelený bod pohne výsledkem 3× MÍŇ než dřív`

**Příprava:** Řada z [`_rada`](#symbol-cfb63a06106cb0f6) jako v případu 6.3 a táž řada s nejnovějším bodem 4,5 místo 6,0 mmol/l.

**Požadovaný assert contract:** Absolutní rozdíl výsledků je menší než 0,5 a větší než 0.

**Meze:** Název „3× MÍŇ“ aserce dokládá jen horní mezí 0,5, tedy třetinou skoku 1,5 mmol/l, o kterém mluví komentář ř. 102–103. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-42350143e54205a2"></a>
#### 6.5 Málo bodů dá `null`, ne nulu

**ID:** `SYMBOL-42350143e54205a2` · **Volání `test`:** ř. 114 · **Callback:** `114–119` · **Skupina:** [`main.@group:2`](#symbol-849dba7243b5b89b) · **Původní název:** `⛔ málo bodů ⇒ „nevíme" (null), ⛔ NIKDY nula`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 60 s s hodnotami 6,0, 6,1 a 6,2 mmol/l.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** Kolik bodů stačí, test nezkouší. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-26683e9c564076a1"></a>
#### 6.6 Řídká řada po 300 s: z bodů 6,0 a 6,5 mmol/l vyjde −0,1 mmol/l/min

**ID:** `SYMBOL-26683e9c564076a1` · **Volání `test`:** ř. 127 · **Callback:** `127–133` · **Skupina:** [`main.@group:3`](#symbol-7e91b2f37c86b7cc) · **Původní název:** `✅ dva body à 5 min stačí — ⛔ nečeká se na šest`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 300 s s hodnotami 6,0 a 6,5 mmol/l od nejnovější.

**Požadovaný assert contract:** Výsledek je −0,1 s tolerancí 0,0001.

**Meze:** Komentář skupiny o neměřeném Dexcom (ř. 123–126) je tvrzení autora testu. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-4d7a8497557f658a"></a>
#### 6.7 Řídká řada se neprůměruje: z bodů 4,5 a 6,5 mmol/l vyjde −0,4 mmol/l/min

**ID:** `SYMBOL-4d7a8497557f658a` · **Volání `test`:** ř. 135 · **Callback:** `135–140` · **Skupina:** [`main.@group:3`](#symbol-7e91b2f37c86b7cc) · **Původní název:** `⛔ neprůměruje se (jinak by varování chodilo o 10 min později)`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 300 s s hodnotami 4,5 a 6,5 mmol/l od nejnovější.

**Požadovaný assert contract:** Výsledek je −0,4 s tolerancí 0,0001.

**Meze:** Že by se varování jinak zpozdilo o 10 minut, uvádí jen název. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-840fbceab0fdf5fa"></a>
#### 6.8 Rozestupy 9 s pod dolní mezí dají `null`

**ID:** `SYMBOL-840fbceab0fdf5fa` · **Volání `test`:** ř. 144 · **Callback:** `144–154` · **Skupina:** [`main.@group:4`](#symbol-2ab6b213ce02e1b4) · **Původní název:** `🔴 rozestupy pod dolní mezí (vada senzoru) ⇒ null`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 9 s s nejnovějším bodem 4,4 a dalšími body od 6,0 do 6,3 mmol/l.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** Hodnotu dolní meze test nečte; že jde o vadu senzoru, uvádí název a komentář. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-c24b84bc635f940c"></a>
#### 6.9 Rozestup 1200 s (20 minut) dá `null`

**ID:** `SYMBOL-c24b84bc635f940c` · **Volání `test`:** ř. 156 · **Callback:** `156–160` · **Skupina:** [`main.@group:4`](#symbol-2ab6b213ce02e1b4) · **Původní název:** `🔴 příliš stará dvojice (výpadek signálu) ⇒ null`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 1200 s s hodnotami 6,0 a 8,0 mmol/l.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** Mezní stáří se nezkouší. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-cee512a16ff934e4"></a>
#### 6.10 Nestejně dlouhé seznamy dají `null`, ne výjimku

**ID:** `SYMBOL-cee512a16ff934e4` · **Volání `test`:** ř. 162 · **Callback:** `162–168` · **Skupina:** [`main.@group:4`](#symbol-2ab6b213ce02e1b4) · **Původní název:** `⛔ nestejně dlouhé seznamy ⇒ null (⛔ ne výjimka)`

**Příprava:** Časy z [`_rada`](#symbol-cfb63a06106cb0f6) po 60 s s jedinou hodnotou 6,0 mmol/l; dále prázdné seznamy.

**Požadovaný assert contract:** Výsledek je pro každé volání `null`.

**Meze:** Že výjimka by shodila smyčku alarmů, uvádí jen komentář ř. 163–164. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-31832f18640df314"></a>
#### 6.11 Shodné časy dají `null`, ne dělení nulou

**ID:** `SYMBOL-31832f18640df314` · **Volání `test`:** ř. 170 · **Callback:** `170–173` · **Skupina:** [`main.@group:4`](#symbol-2ab6b213ce02e1b4) · **Původní název:** `⭐ shodné časy (duplicitní zápis) ⇒ null, ⛔ ne dělení nulou`

**Příprava:** Stejný čas 17. 9. 2026 12:00 UTC opakovaný pro hodnoty 6,0, 6,1 a 6,2 mmol/l.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** Řada se netvoří přes `_rada`. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-ba41d0e45b75a24c"></a>
#### 6.12 Klesající glykémie dá zápornou rychlost

**ID:** `SYMBOL-ba41d0e45b75a24c` · **Volání `test`:** ř. 177 · **Callback:** `177–185` · **Skupina:** [`main.@group:5`](#symbol-dffe9a6033f71402) · **Původní název:** `🔴 KLESAJÍCÍ glykémie ⇒ ZÁPORNÁ rychlost`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 60 s s hodnotami od 5,0 do 6,4 mmol/l od nejnovější.

**Požadovaný assert contract:** Výsledek je menší než 0.

**Meze:** Velikost rychlosti se nekontroluje. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

<a id="symbol-8cd532ae7295b552"></a>
#### 6.13 Stoupající glykémie dá kladnou rychlost

**ID:** `SYMBOL-8cd532ae7295b552` · **Volání `test`:** ř. 187 · **Callback:** `187–193` · **Skupina:** [`main.@group:5`](#symbol-dffe9a6033f71402) · **Původní název:** `✅ STOUPAJÍCÍ glykémie ⇒ KLADNÁ rychlost`

**Příprava:** [`_rada`](#symbol-cfb63a06106cb0f6) po 60 s s hodnotami od 6,4 do 5,0 mmol/l od nejnovější.

**Požadovaný assert contract:** Výsledek je větší než 0.

**Meze:** Velikost rychlosti se nekontroluje. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost).

### Vlastní pomocné definice a registrace

<a id="symbol-cfb63a06106cb0f6"></a>
#### `_rada`

**ID:** `SYMBOL-cfb63a06106cb0f6` · **Umístění:** `32–46` · **Role:** pomocná definice

Doc komentář na ř. 32–33, deklarace na ř. 34: vyrobí řadu časů od 17. 9. 2026 12:00 UTC směrem do minulosti po `gapSeconds` sekundách a k ní předané hodnoty od nejnovější. Podle výskytu jména ve zdroji ho používá 11 z 13 případů modulu (č. 6.1, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 6.9, 6.10, 6.12, 6.13).

<a id="symbol-ecff8cc4120227af"></a>
#### `main`

**ID:** `SYMBOL-ecff8cc4120227af` · **Umístění:** `48–195` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 5 skupin; volajícím je testovací framework.

<a id="symbol-b83cc37a54a36532"></a>
#### `main.@group:1`

**ID:** `SYMBOL-b83cc37a54a36532` · **Volání:** ř. 49 · **Umístění:** `49–72` · **Role:** registrační kořen

Skupina `🪤 pojistky pod ostatními testy` registruje 2 případy (č. 6.1, 6.2).

<a id="symbol-849dba7243b5b89b"></a>
#### `main.@group:2`

**ID:** `SYMBOL-849dba7243b5b89b` · **Volání:** ř. 74 · **Umístění:** `74–120` · **Role:** registrační kořen

Skupina `📉 Libre (hustý zdroj, 60 s) — ⭐ průměruje se 3 proti 3` registruje 3 případy (č. 6.3, 6.4, 6.5).

<a id="symbol-7e91b2f37c86b7cc"></a>
#### `main.@group:3`

**ID:** `SYMBOL-7e91b2f37c86b7cc` · **Volání:** ř. 122 · **Umístění:** `122–141` · **Role:** registrační kořen

Skupina `📡 Dexcom (řídký zdroj, ~300 s) — ⛔ chování se NEMĚNÍ` registruje 2 případy (č. 6.6, 6.7). Komentář skupiny (ř. 123–126) vysvětluje, proč se průměrování na Dexcom nepouští.

<a id="symbol-2ab6b213ce02e1b4"></a>
#### `main.@group:4`

**ID:** `SYMBOL-2ab6b213ce02e1b4` · **Volání:** ř. 143 · **Umístění:** `143–174` · **Role:** registrační kořen

Skupina `🔴 vadné vstupy — ⭐ raději ticho než vymyšlené číslo` registruje 4 případy (č. 6.8, 6.9, 6.10, 6.11).

<a id="symbol-dffe9a6033f71402"></a>
#### `main.@group:5`

**ID:** `SYMBOL-dffe9a6033f71402` · **Volání:** ř. 176 · **Umístění:** `176–194` · **Role:** registrační kořen

Skupina `📈 směr znaménka — ⛔ ať se to nepřehodí při refaktoru` registruje 2 případy (č. 6.12, 6.13).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-028563cf48f440eb"></a>`SYMBOL-028563cf48f440eb` · 39 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` stubu getteru `getSensorType` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `'libre2plus'` (ř. 39). |
| <a id="symbol-05864cefbdfe5671"></a>`SYMBOL-05864cefbdfe5671` · 40 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` stubu getteru `getPenType` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `'novopen6'` (ř. 40). |
| <a id="symbol-0892fd732321bd43"></a>`SYMBOL-0892fd732321bd43` · 41 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` stubu getteru `getGlucoseUnit` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `'mmol/L'` (ř. 41). |
| <a id="symbol-8854cdb8376a4e6d"></a>`SYMBOL-8854cdb8376a4e6d` · 42 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` stubu getteru `getLanguage` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `'cs'` (ř. 42). |
| <a id="symbol-faead10abe487a4b"></a>`SYMBOL-faead10abe487a4b` · 43 | `main.@setUp:1.@thenAnswer:5`, odpověď `thenAnswer` stubu getteru `getThemeMode` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `'system'` (ř. 43). |
| <a id="symbol-00ee8102be50d968"></a>`SYMBOL-00ee8102be50d968` · 44 | `main.@setUp:1.@thenAnswer:6`, odpověď `thenAnswer` stubu getteru `getDefaultChartRangeHours` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `6` (ř. 44). |
| <a id="symbol-d51eb165d7a38411"></a>`SYMBOL-d51eb165d7a38411` · 45 | `main.@setUp:1.@thenAnswer:7`, odpověď `thenAnswer` stubu getteru `isCgmSmoothingEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `false` (ř. 45). |
| <a id="symbol-867b474ae64c08f6"></a>`SYMBOL-867b474ae64c08f6` · 46 | `main.@setUp:1.@thenAnswer:8`, odpověď `thenAnswer` stubu getteru `getGlucoseTargetLow` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `3.9` (ř. 46). |
| <a id="symbol-5a351d0c4e119ab5"></a>`SYMBOL-5a351d0c4e119ab5` · 47 | `main.@setUp:1.@thenAnswer:9`, odpověď `thenAnswer` stubu getteru `getGlucoseTargetHigh` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `10.0` (ř. 47). |
| <a id="symbol-3a4861432ed5449d"></a>`SYMBOL-3a4861432ed5449d` · 48 | `main.@setUp:1.@thenAnswer:10`, odpověď `thenAnswer` stubu getteru `isAlarmHypoEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `true` (ř. 48). |
| <a id="symbol-e7ac55a10f275517"></a>`SYMBOL-e7ac55a10f275517` · 49 | `main.@setUp:1.@thenAnswer:11`, odpověď `thenAnswer` stubu getteru `getAlarmHypoThreshold` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `3.9` (ř. 49). |
| <a id="symbol-33a9ce2c303d9764"></a>`SYMBOL-33a9ce2c303d9764` · 50 | `main.@setUp:1.@thenAnswer:12`, odpověď `thenAnswer` stubu getteru `isAlarmHyperEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `true` (ř. 50). |
| <a id="symbol-a013e2fade4c9c34"></a>`SYMBOL-a013e2fade4c9c34` · 51 | `main.@setUp:1.@thenAnswer:13`, odpověď `thenAnswer` stubu getteru `getAlarmHyperThreshold` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `10.0` (ř. 51). |
| <a id="symbol-0d38f8b691947342"></a>`SYMBOL-0d38f8b691947342` · 52 | `main.@setUp:1.@thenAnswer:14`, odpověď `thenAnswer` stubu getteru `isAlarmRapidRiseEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `true` (ř. 52). |
| <a id="symbol-0d85a819d6720f24"></a>`SYMBOL-0d85a819d6720f24` · 53 | `main.@setUp:1.@thenAnswer:15`, odpověď `thenAnswer` stubu getteru `isAlarmRapidFallEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `true` (ř. 53). |
| <a id="symbol-e6add11d2b862d89"></a>`SYMBOL-e6add11d2b862d89` · 54 | `main.@setUp:1.@thenAnswer:16`, odpověď `thenAnswer` stubu getteru `getAlertRisingThreshold` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `6.5` (ř. 54). |
| <a id="symbol-36db6c4a517c8861"></a>`SYMBOL-36db6c4a517c8861` · 55 | `main.@setUp:1.@thenAnswer:17`, odpověď `thenAnswer` stubu getteru `getAlertFallingThreshold` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `4.5` (ř. 55). |
| <a id="symbol-767910f0016d6d23"></a>`SYMBOL-767910f0016d6d23` · 56 | `main.@setUp:1.@thenAnswer:18`, odpověď `thenAnswer` stubu getteru `isNotificationsEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `true` (ř. 56). |
| <a id="symbol-11cc5c10645ee272"></a>`SYMBOL-11cc5c10645ee272` · 57 | `main.@setUp:1.@thenAnswer:19`, odpověď `thenAnswer` stubu getteru `isPostMealCheckEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `true` (ř. 57). |
| <a id="symbol-a93f2e750f8e85b4"></a>`SYMBOL-a93f2e750f8e85b4` · 58 | `main.@setUp:1.@thenAnswer:20`, odpověď `thenAnswer` stubu getteru `isCrashReportingEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `false` (ř. 58). |
| <a id="symbol-77d3c3dfec808d16"></a>`SYMBOL-77d3c3dfec808d16` · 59 | `main.@setUp:1.@thenAnswer:21`, odpověď `thenAnswer` stubu getteru `isBiometricAuthEnabled` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `false` (ř. 59). |
| <a id="symbol-cd8f23c74f94e387"></a>`SYMBOL-cd8f23c74f94e387` · 60 | `main.@setUp:1.@thenAnswer:22`, odpověď `thenAnswer` stubu getteru `getConnectionMode` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `'nfc'` (ř. 60). |
| <a id="symbol-b62b3f3f6eeb3ec0"></a>`SYMBOL-b62b3f3f6eeb3ec0` · 61 | `main.@setUp:1.@thenAnswer:23`, odpověď `thenAnswer` stubu getteru `isDexcomConnected` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `false` (ř. 61). |
| <a id="symbol-4be027abad153e91"></a>`SYMBOL-4be027abad153e91` · 62 | `main.@setUp:1.@thenAnswer:24`, odpověď `thenAnswer` stubu getteru `getDexcomRegion` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `'eu'` (ř. 62). |
| <a id="symbol-dff1b8d725a0f017"></a>`SYMBOL-dff1b8d725a0f017` · 63 | `main.@setUp:1.@thenAnswer:25`, odpověď `thenAnswer` stubu getteru `getPenConfigs` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `<PenConfig>[]` (ř. 63). |
| <a id="symbol-7bc66fe7255593b6"></a>`SYMBOL-7bc66fe7255593b6` · 65–68 | `main.@setUp:1.@thenAnswer:26`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Asynchronně vrátí `Response` se stavem 200 a cestou `/api/v1/app-settings`. |
| <a id="symbol-4a722770241bd716"></a>`SYMBOL-4a722770241bd716` · 64 | `main.@setUp:1.@when:1`, stub `when` | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Zachytí `dio.put` s libovolnou cestou a libovolným pojmenovaným argumentem `data`. |
| <a id="symbol-55410f6d549086f9"></a>`SYMBOL-55410f6d549086f9` · 64–67 | `main.@setUp:1.@thenAnswer:27`, vyřazená jednotka | [registrace `main.@setUp:1`](#symbol-d6b8e5838d1500e3) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `b5333f1a1`. |
| <a id="symbol-75c29007b8cdcb3a"></a>`SYMBOL-75c29007b8cdcb3a` · 84–87 | `main.@test:1.@verify:1`, ověření `verify` | [případ 1.1 `main.@test:1`](#symbol-b90f80db783ff174) | Volání `dio.put` na `/api/v1/app-settings` se zachyceným pojmenovaným argumentem `data`. |
| <a id="symbol-d9731674ab92655b"></a>`SYMBOL-d9731674ab92655b` · 45 | `_trezor.@when:1`, stub `when` | [helper `_trezor`](#symbol-38d7526efdd2d3fe) | Zachytí `read` s libovolným klíčem. |
| <a id="symbol-12b7750f214e28b4"></a>`SYMBOL-12b7750f214e28b4` · 46 | `_trezor.@thenAnswer:1`, odpověď `thenAnswer` | [helper `_trezor`](#symbol-38d7526efdd2d3fe) | Asynchronně vrátí hodnotu klíče z mapy `store`. |
| <a id="symbol-1791a8eb4979cf4f"></a>`SYMBOL-1791a8eb4979cf4f` · 49 | `_trezor.@when:2`, stub `when` | [helper `_trezor`](#symbol-38d7526efdd2d3fe) | Zachytí `write` s libovolným klíčem a hodnotou. |
| <a id="symbol-c53ee939eb38f592"></a>`SYMBOL-c53ee939eb38f592` · 50–59 | `_trezor.@thenAnswer:2`, odpověď `thenAnswer` | [helper `_trezor`](#symbol-38d7526efdd2d3fe) | Pro klíč z `selhaniZapisu` vyhodí výjimku; hodnotu `null` z mapy odstraní, jinou uloží. |
| <a id="symbol-313d3d1a9a1b2780"></a>`SYMBOL-313d3d1a9a1b2780` · 60 | `_trezor.@when:3`, stub `when` | [helper `_trezor`](#symbol-38d7526efdd2d3fe) | Zachytí `delete` s libovolným klíčem. |
| <a id="symbol-447ce699ff0c653b"></a>`SYMBOL-447ce699ff0c653b` · 60–62 | `_trezor.@thenAnswer:3`, odpověď `thenAnswer` | [helper `_trezor`](#symbol-38d7526efdd2d3fe) | Asynchronně odstraní klíč z mapy. |
| <a id="symbol-9b22f8f7a78f9652"></a>`SYMBOL-9b22f8f7a78f9652` · 125 | `main.@group:1.@test:1.@getProfile:1`, čtení profilu `getProfile` | [případ 2.1 `main.@group:1.@test:1`](#symbol-d20beff6e056233c) | Asynchronně vrátí profil Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956). |
| <a id="symbol-1192fa3d0ed9321a"></a>`SYMBOL-1192fa3d0ed9321a` · 126 | `main.@group:1.@test:1.@put:1`, odeslání `put` | [případ 2.1 `main.@group:1.@test:1`](#symbol-d20beff6e056233c) | Uloží tělo do seznamu odeslaných. |
| <a id="symbol-bc194c47f83f5dde"></a>`SYMBOL-bc194c47f83f5dde` · 167–170 | `main.@group:1.@test:2.@getProfile:1`, čtení profilu `getProfile` | [případ 2.2 `main.@group:1.@test:2`](#symbol-9c9846fe73f5585c) | Zvýší počítadlo čtení a vrátí profil Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956). |
| <a id="symbol-eaa55d5da020098d"></a>`SYMBOL-eaa55d5da020098d` · 187 | `main.@group:1.@test:3.@getProfile:1`, čtení profilu `getProfile` | [případ 2.3 `main.@group:1.@test:3`](#symbol-b2344c5a116cff07) | Asynchronně vrátí profil Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956). |
| <a id="symbol-778c5fcbc9fb67a7"></a>`SYMBOL-778c5fcbc9fb67a7` · 205 | `main.@group:1.@test:4.@getProfile:1`, čtení profilu `getProfile` | [případ 2.4 `main.@group:1.@test:4`](#symbol-82ec0744b33d5d05) | Asynchronně vrátí profil Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956). |
| <a id="symbol-3d0baab04fd3724f"></a>`SYMBOL-3d0baab04fd3724f` · 206 | `main.@group:1.@test:4.@put:1`, odeslání `put` | [případ 2.4 `main.@group:1.@test:4`](#symbol-82ec0744b33d5d05) | Uloží tělo do seznamu odeslaných. |
| <a id="symbol-88186b331a71018d"></a>`SYMBOL-88186b331a71018d` · 221–225 | `main.@group:1.@test:5.@getProfile:1`, čtení profilu `getProfile` | [případ 2.5 `main.@group:1.@test:5`](#symbol-2828c2fd267a9047) | Uloží volbu Libre přes `saveAndPush` s odesláním z [`_offline`](#symbol-52aebb38e8a9c518) a vrátí profil Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956). |
| <a id="symbol-664ab44f52072ece"></a>`SYMBOL-664ab44f52072ece` · 240–243 | `main.@group:1.@test:6.@put:1`, odeslání `put` volby Dexcom | [případ 2.6 `main.@group:1.@test:6`](#symbol-33b9298f250169f3) | Během odesílání uloží volbu Libre. |
| <a id="symbol-98265e4369e78d40"></a>`SYMBOL-98265e4369e78d40` · 252 | `main.@group:1.@test:6.@getProfile:1`, čtení profilu `getProfile` | [případ 2.6 `main.@group:1.@test:6`](#symbol-33b9298f250169f3) | Asynchronně vrátí profil Dexcom z [`_profilSPrioritou`](#symbol-e519aa8e41ae8956). |
| <a id="symbol-55bf33cd7de24a39"></a>`SYMBOL-55bf33cd7de24a39` · 253 | `main.@group:1.@test:6.@put:2`, odeslání `put` při `hydrate` | [případ 2.6 `main.@group:1.@test:6`](#symbol-33b9298f250169f3) | Uloží tělo do seznamu odeslaných. |
| <a id="symbol-305cd4714d307da1"></a>`SYMBOL-305cd4714d307da1` · 285 | `main.@group:2.@test:1.@put:1`, odeslání `put` | [případ 2.7 `main.@group:2.@test:1`](#symbol-3c2cde5ea317e62e) | Uloží tělo do seznamu odeslaných. |
| <a id="symbol-94b92a496097785d"></a>`SYMBOL-94b92a496097785d` · 307 | `main.@group:2.@test:2.@put:1`, odeslání `put` | [případ 2.8 `main.@group:2.@test:2`](#symbol-358690368ea6a03d) | Uloží tělo do seznamu odeslaných. |
| <a id="symbol-d3d43ea0c2ca83fe"></a>`SYMBOL-d3d43ea0c2ca83fe` · 326 | `main.@group:3.serverMa.@when:1`, stub `when` | [helper `main.@group:3.serverMa`](#symbol-94ad9fec909928e7) | Zachytí `dio.get` s libovolnou cestou. |
| <a id="symbol-afc9d79f79c79318"></a>`SYMBOL-afc9d79f79c79318` · 327–331 | `main.@group:3.serverMa.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.@group:3.serverMa`](#symbol-94ad9fec909928e7) | Asynchronně vrátí odpověď 200 s tělem `settings` rovným předané mapě. |
| <a id="symbol-98049356d6d3d90c"></a>`SYMBOL-98049356d6d3d90c` · 432 | `main.@group:4.@setUp:1.@callback:1`, funkce přiřazená `debugAccessToken` | [registrace `main.@group:4.@setUp:1`](#symbol-0b60f6c4b946e773) | Asynchronně vrátí syntetický přístupový token (hodnota se neopisuje). |
| <a id="symbol-21dce9ffef3f3040"></a>`SYMBOL-21dce9ffef3f3040` · 433–440 | `main.@group:4.@setUp:1.@MockClient:1`, obsluha `MockClient` | [registrace `main.@group:4.@setUp:1`](#symbol-0b60f6c4b946e773) | Dekóduje tělo požadavku do seznamu; u prvního požadavku dokončí `prvniDorazil` a počká na `drzPrvni`; vrátí odpověď 200 s prázdným JSON. |
| <a id="symbol-681e55dec35d628d"></a>`SYMBOL-681e55dec35d628d` · 539–543 | `main.@group:5.reporter.@MockClient:1`, obsluha `MockClient` | [helper `main.@group:5.reporter`](#symbol-53c1a91d165c0748) | Uloží požadavek, volitelně počká na `priOdeslani` a vrátí odpověď 200. |
| <a id="symbol-bcf9e8cbc49fe838"></a>`SYMBOL-bcf9e8cbc49fe838` · 544 | `main.@group:5.reporter.@accessToken:1`, parametr `accessToken` | [helper `main.@group:5.reporter`](#symbol-53c1a91d165c0748) | Asynchronně vrátí syntetický přístupový token (hodnota se neopisuje). |
| <a id="symbol-f6d8fec5f93d6dc4"></a>`SYMBOL-f6d8fec5f93d6dc4` · 553–558 | `main.@group:5.@setUp:1.@when:1`, stub `when` | [registrace `main.@group:5.@setUp:1`](#symbol-e0cc725f1e9f4284) | Zachytí `grant` s libovolným účelem, verzí, jazykem a otiskem textu. |
| <a id="symbol-e73771c6ed231dd8"></a>`SYMBOL-e73771c6ed231dd8` · 559 | `main.@group:5.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-e0cc725f1e9f4284) | Asynchronně skončí bez chyby. |
| <a id="symbol-f43ee844540ab0c2"></a>`SYMBOL-f43ee844540ab0c2` · 561–564 | `main.@group:5.@setUp:1.@when:2`, stub `when` | [registrace `main.@group:5.@setUp:1`](#symbol-e0cc725f1e9f4284) | Zachytí `revoke` s libovolným účelem a příznakem potvrzení vypnutí sběru. |
| <a id="symbol-786023ca97ceaf91"></a>`SYMBOL-786023ca97ceaf91` · 565 | `main.@group:5.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-e0cc725f1e9f4284) | Asynchronně skončí bez chyby. |
| <a id="symbol-cbf329783b01e48a"></a>`SYMBOL-cbf329783b01e48a` · 619 | `main.@group:5.@test:4.@when:1`, stub `when` | [případ 2.19 `main.@group:5.@test:4`](#symbol-a15af4e69ea1060d) | Zachytí `getStates` atrapy API. |
| <a id="symbol-f4f2dc95a92286d4"></a>`SYMBOL-f4f2dc95a92286d4` · 620–624 | `main.@group:5.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 2.19 `main.@group:5.@test:4`](#symbol-a15af4e69ea1060d) | Asynchronně vrátí seznam souhlasů s `crash_reports` ve stavu `revoked`. |
| <a id="symbol-d62408b392f14927"></a>`SYMBOL-d62408b392f14927` · 653 | `main.@group:5.@test:5.@priOdeslani:1`, parametr `priOdeslani` | [případ 2.20 `main.@group:5.@test:5`](#symbol-ec8901ed31472967) | Zavolá `updateConsent(false)` na reporteru. |
| <a id="symbol-aa22012c3ce4cc5c"></a>`SYMBOL-aa22012c3ce4cc5c` · 288–299 | `main.@group:4.spy.@callback:1`, funkce přiřazená `secondDoseLookupOverride` | [helper `main.@group:4.spy`](#symbol-14602baf3859ee3a) | Zapíše porci a ID jídla, volitelně zavolá `onCall`, při kladném zpoždění počká, při zadané chybě ji vyhodí a jinak vrátí `answer()`. |
| <a id="symbol-96f73e0628ff89a2"></a>`SYMBOL-96f73e0628ff89a2` · 306 | `main.@group:4.@test:1.@spy:1`, odpověď předaná `spy` | [případ 3.10 `main.@group:4.@test:1`](#symbol-1ebd1150c286b15f) | Vrátí `null`; použije se jen, kdyby dotaz neskončil chybou. |
| <a id="symbol-cb4b941ef9dead9b"></a>`SYMBOL-cb4b941ef9dead9b` · 339 | `main.@group:4.@test:2.@spy:1`, odpověď předaná `spy` | [případ 3.11 `main.@group:4.@test:2`](#symbol-7d48daa9481b6cd7) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `scaledToPortion` a dávkou 5,0 U. |
| <a id="symbol-67711eadc953dfd8"></a>`SYMBOL-67711eadc953dfd8` · 368 | `main.@group:4.@test:3.@spy:1`, odpověď předaná `spy` | [případ 3.12 `main.@group:4.@test:3`](#symbol-cb595f15b17f73eb) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `scaledToPortion` a dávkou 5,0 U. |
| <a id="symbol-a87a0a84152c99c6"></a>`SYMBOL-a87a0a84152c99c6` · 369–375 | `main.@group:4.@test:3.@onCall:1`, parametr `onCall` | [případ 3.12 `main.@group:4.@test:3`](#symbol-cb595f15b17f73eb) | Znovu načte předvolby a uloží frontu z [`main.queue`](#symbol-72a1f6e1c44b2342) a dávku v okamžiku dotazu. |
| <a id="symbol-997f47e0246b8dbf"></a>`SYMBOL-997f47e0246b8dbf` · 404 | `main.@group:4.@test:4.@spy:1`, odpověď předaná `spy` | [případ 3.13 `main.@group:4.@test:4`](#symbol-45181f3d0bed7b32) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `noPortionContext` a dávkou 2,5 U. |
| <a id="symbol-ff192af4a86f663d"></a>`SYMBOL-ff192af4a86f663d` · 433 | `main.@group:4.@test:5.@spy:1`, odpověď předaná `spy` | [případ 3.14 `main.@group:4.@test:5`](#symbol-0f4e92ea284b1b8f) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) s právě zkoušeným základem a dávkou 9,9 U. |
| <a id="symbol-4831277bebd81d3a"></a>`SYMBOL-4831277bebd81d3a` · 454 | `main.@group:4.@test:6.@spy:1`, odpověď předaná `spy` | [případ 3.15 `main.@group:4.@test:6`](#symbol-010a9b4c20fa84a6) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `scaledToPortion` a dávkou 5,0 U. |
| <a id="symbol-de3c37281b0c8e3d"></a>`SYMBOL-de3c37281b0c8e3d` · 490–501 | `main.@group:4.@test:7.@spy:1`, odpověď předaná `spy` | [případ 3.16 `main.@group:4.@test:7`](#symbol-a25dd12fb758f557) | Vrátí `DelayedAbsorptionInfo.fromJson` se základem `aboveUsualMax`, dávkou 5,0 U, obvyklým maximem 4,0 U a příznakem nad maximem. |
| <a id="symbol-e3dd0fbc8ae806ff"></a>`SYMBOL-e3dd0fbc8ae806ff` · 521 | `main.@group:4.@test:8.@spy:1`, odpověď předaná `spy` | [případ 3.17 `main.@group:4.@test:8`](#symbol-44b4c3148b00bc3e) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `scaledToPortion` a dávkou 5,0 U. |
| <a id="symbol-49a861be557fbd41"></a>`SYMBOL-49a861be557fbd41` · 539 | `main.@group:4.@test:9.@spy:1`, odpověď předaná `spy` | [případ 3.18 `main.@group:4.@test:9`](#symbol-04bec882538e2c64) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `scaledToPortion` a dávkou 5,0 U. |
| <a id="symbol-d50f85d1492a0434"></a>`SYMBOL-d50f85d1492a0434` · 557–568 | `main.@group:4.@test:10.@callback:1`, funkce přiřazená `secondDoseLookupOverride` | [případ 3.19 `main.@group:4.@test:10`](#symbol-425d8cd5b6d89129) | Během dotazu uloží úpravu vazby `uuid-A` na porci 3,0 bez ID jídla a vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `scaledToPortion` a dávkou 5,0 U. |
| <a id="symbol-3b7ca22fa16d8067"></a>`SYMBOL-3b7ca22fa16d8067` · 589 | `main.@group:4.@test:11.@spy:1`, odpověď předaná `spy` | [případ 3.20 `main.@group:4.@test:11`](#symbol-8df2f061ce35b6d6) | Vrátí výsledek z [`main.@group:4.view`](#symbol-c49ffe263d70162a) se základem `scaledToPortion` a dávkou 5,0 U. |
| <a id="symbol-f8c5d3ce6099c667"></a>`SYMBOL-f8c5d3ce6099c667` · 101 | `_FakeDao.existsByTimestamp.@any:1`, predikát `any` | [helper `_FakeDao.existsByTimestamp`](#symbol-07036d1c019dbd7c) | Řádek má týž okamžik jako dotaz. |
| <a id="symbol-194d61c5045f4d7e"></a>`SYMBOL-194d61c5045f4d7e` · 111 | `_FakeDao.existsByTimestampAndSource.@any:1`, predikát `any` | [helper `_FakeDao.existsByTimestampAndSource`](#symbol-de8e181b371850fb) | Řádek má týž okamžik i zdroj jako dotaz. |
| <a id="symbol-5c22733dc34abfdf"></a>`SYMBOL-5c22733dc34abfdf` · 136 | `_FakeDao.getRecentForArbitration.@where:1`, filtr `where` | [helper `_FakeDao.getRecentForArbitration`](#symbol-65751e5eb8649648) | Ponechá řádky, jejichž čas není před hranicí. |
| <a id="symbol-88c5f21ff7762cb2"></a>`SYMBOL-88c5f21ff7762cb2` · 137 | `_FakeDao.getRecentForArbitration.@sort:1`, porovnání `sort` | [helper `_FakeDao.getRecentForArbitration`](#symbol-65751e5eb8649648) | Řadí od nejnovějšího času. |
| <a id="symbol-54e417807004a69e"></a>`SYMBOL-54e417807004a69e` · 190–197 | `_recorder.@callback:1`, vrácený `CgmAlarmSink` | [helper `_recorder`](#symbol-c0a7a8c25d636570) | Zapíše hodnotu, trend, čas a zdroj volání jako [`_Alarm`](#symbol-470d77dfff4f54cd). |
| <a id="symbol-b706dd0d752b0f4b"></a>`SYMBOL-b706dd0d752b0f4b` · 227–263 | `_abbott.@callback:1`, směrovací funkce `_Route` | [helper `_abbott`](#symbol-815704c5df34fceb) | Podle cesty odpoví přihlášením se syntetickým tokenem, seznamem lidí, grafem podle `patientId` nebo stavem 404. |
| <a id="symbol-9e39561b3223c9c2"></a>`SYMBOL-9e39561b3223c9c2` · 273–290 | `_dexcom.@callback:1`, směrovací funkce `_Route` | [helper `_dexcom`](#symbol-085b063e139cda54) | Podle cesty odpoví syntetickým ID relace, seznamem bodů v JSON nebo stavem 404. |
| <a id="symbol-b93893ef09a54e40"></a>`SYMBOL-b93893ef09a54e40` · 459 | `main.@group:2.@test:1.@map:1`, projekce `map` | [případ 4.5 `main.@group:2.@test:1`](#symbol-012c825c4fa78bbc) | Vezme hodnotu vloženého záznamu. |
| <a id="symbol-2be0cbf4aef9dcc8"></a>`SYMBOL-2be0cbf4aef9dcc8` · 534 | `main.@group:2.@test:4.@map:1`, projekce `map` | [případ 4.8 `main.@group:2.@test:4`](#symbol-90bba187916d01bd) | Vezme hodnotu zapsaného alarmu. |
| <a id="symbol-5b44a48c558dfe23"></a>`SYMBOL-5b44a48c558dfe23` · 588–590 | `main.@group:3.@test:1.@callback:1`, zpětné volání `onInsert` | [případ 4.11 `main.@group:3.@test:1`](#symbol-4870c8c4014505e8) | Po 5. vložení zavolá `bumpGeneration`. |
| <a id="symbol-5249012a7e395e56"></a>`SYMBOL-5249012a7e395e56` · 598 | `main.@group:3.@test:1.@listen:1`, odběr `listen` | [případ 4.11 `main.@group:3.@test:1`](#symbol-4870c8c4014505e8) | Přidá hodnotu čtení do seznamu streamu. |
| <a id="symbol-39dd1b0162f8ebfa"></a>`SYMBOL-39dd1b0162f8ebfa` · 614 | `main.@group:3.@test:2.@callback:1`, zpětné volání `onExists` | [případ 4.12 `main.@group:3.@test:2`](#symbol-1350ba951307d486) | Zavolá `bumpGeneration`. |
| <a id="symbol-1ab05f8f33045e2e"></a>`SYMBOL-1ab05f8f33045e2e` · 722 | `main.@group:4.@test:2.@map:1`, projekce `map` | [případ 4.15 `main.@group:4.@test:2`](#symbol-6a33a9b99bb9f37a) | Vezme hodnotu vloženého záznamu. |
| <a id="symbol-fcb0a82c278a6323"></a>`SYMBOL-fcb0a82c278a6323` · 723 | `main.@group:4.@test:2.@where:1`, filtr `where` | [případ 4.15 `main.@group:4.@test:2`](#symbol-6a33a9b99bb9f37a) | Ponechá alarmy s hodnotou pod 3,9. |
| <a id="symbol-41909fa4bb0b2a76"></a>`SYMBOL-41909fa4bb0b2a76` · 724 | `main.@group:4.@test:2.@where:2`, filtr `where` | [případ 4.15 `main.@group:4.@test:2`](#symbol-6a33a9b99bb9f37a) | Ponechá volání, jejichž text obsahuje ID kamaráda. |
| <a id="symbol-3a0153bf90b7dc1a"></a>`SYMBOL-3a0153bf90b7dc1a` · 755 | `main.@group:4.@test:3.@where:1`, filtr `where` | [případ 4.16 `main.@group:4.@test:3`](#symbol-9f15257585a22653) | Ponechá volání obsahující `/graph`. |
| <a id="symbol-ed7968d7b5287327"></a>`SYMBOL-ed7968d7b5287327` · 775 | `main.@group:4.@test:4.@_FakeHttp:1`, směrovací funkce serveru na oko | [případ 4.17 `main.@group:4.@test:4`](#symbol-ea4cb2abc4249706) | Odpoví 200 s prázdnou mapou. |
| <a id="symbol-7f5fe384500b35ad"></a>`SYMBOL-7f5fe384500b35ad` · 783 | `main.@group:4.@test:4.@map:1`, projekce `map` | [případ 4.17 `main.@group:4.@test:4`](#symbol-ea4cb2abc4249706) | Vezme `patientId` nabídnuté možnosti. |
| <a id="symbol-457c46e0ea2de547"></a>`SYMBOL-457c46e0ea2de547` · 784 | `main.@group:4.@test:4.@map:2`, projekce `map` | [případ 4.17 `main.@group:4.@test:4`](#symbol-ea4cb2abc4249706) | Vezme iniciály nabídnuté možnosti. |
| <a id="symbol-f4730796d3a69316"></a>`SYMBOL-f4730796d3a69316` · 800 | `main.@group:4.@test:5.@_FakeHttp:1`, směrovací funkce serveru na oko | [případ 4.18 `main.@group:4.@test:5`](#symbol-462fec39b661c561) | Odpoví 200 s prázdnou mapou. |
| <a id="symbol-5907da3368209fd1"></a>`SYMBOL-5907da3368209fd1` · 858 | `main.@group:4.@test:7.@when:1`, stub `when` | [případ 4.20 `main.@group:4.@test:7`](#symbol-8d68e83fe8909da7) | Zachytí `updateProfile` s libovolným argumentem. |
| <a id="symbol-d0ef1ea819a62861"></a>`SYMBOL-d0ef1ea819a62861` · 859 | `main.@group:4.@test:7.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.20 `main.@group:4.@test:7`](#symbol-8d68e83fe8909da7) | Asynchronně vrátí prázdnou mapu. |
| <a id="symbol-53b7a9f0e3ebb8da"></a>`SYMBOL-53b7a9f0e3ebb8da` · 870 | `main.@group:4.@test:7.@verifyNever:1`, ověření `verifyNever` | [případ 4.20 `main.@group:4.@test:7`](#symbol-8d68e83fe8909da7) | `setLluEmail` s libovolným argumentem se nevolal. |
| <a id="symbol-f09e7d4d58b52093"></a>`SYMBOL-f09e7d4d58b52093` · 871 | `main.@group:4.@test:7.@verifyNever:2`, ověření `verifyNever` | [případ 4.20 `main.@group:4.@test:7`](#symbol-8d68e83fe8909da7) | `setLluPassword` s libovolným argumentem se nevolal. |
| <a id="symbol-f51b95731d06dff9"></a>`SYMBOL-f51b95731d06dff9` · 876 | `main.@group:4.@test:7.@verify:1`, ověření `verify` | [případ 4.20 `main.@group:4.@test:7`](#symbol-8d68e83fe8909da7) | `setLluEmail` se syntetickým e-mailem se volal (počet 1). |
| <a id="symbol-a2c818f9b430ca9a"></a>`SYMBOL-a2c818f9b430ca9a` · 902 | `main.@group:5.@test:1.@_FakeHttp:1`, směrovací funkce serveru na oko | [případ 4.21 `main.@group:5.@test:1`](#symbol-18ed44600f0f1f13) | Odpoví 200 s prázdnou mapou. |
| <a id="symbol-9773f823b1b930cb"></a>`SYMBOL-9773f823b1b930cb` · 929 | `main.@group:5.@test:2.@_FakeHttp:1`, směrovací funkce serveru na oko | [případ 4.22 `main.@group:5.@test:2`](#symbol-9445b8932089f758) | Odpoví stavem z proměnné `kod` a mapou s chybou `X`. |
| <a id="symbol-0a3a5193e6c730ca"></a>`SYMBOL-0a3a5193e6c730ca` · 1002–1007 | `main.@group:6.@testWidgets:2.@builder:1`, parametr `builder` | [případ 4.24 `main.@group:6.@testWidgets:2`](#symbol-cdcbfbba57c0ca90) | Postaví tlačítko `otevřít`, jehož stisk otevře dialog výběru. |
| <a id="symbol-acb30a0e24ab6406"></a>`SYMBOL-acb30a0e24ab6406` · 1003–1005 | `main.@group:6.@testWidgets:2.@builder:1.@onPressed:1`, obsluha `onPressed` | [vnořená closure `main.@group:6.@testWidgets:2.@builder:1`](#symbol-0a3a5193e6c730ca) | Zavolá `showLluPatientChoiceDialog` a výsledek uloží do `vysledek`. |
| <a id="symbol-311a2b85fd01fb78"></a>`SYMBOL-311a2b85fd01fb78` · 1049 | `main.@group:6.@testWidgets:3.@_FakeHttp:1`, směrovací funkce serveru na oko | [případ 4.25 `main.@group:6.@testWidgets:3`](#symbol-ad98f0edea0f6312) | Odpoví 500 a mapou s chybou `X`. |
| <a id="symbol-27760a7ba9cc8d12"></a>`SYMBOL-27760a7ba9cc8d12` · 1052 | `main.@group:6.@testWidgets:3.@runAsync:1`, funkce pro `runAsync` | [případ 4.25 `main.@group:6.@testWidgets:3`](#symbol-ad98f0edea0f6312) | Přihlásí službu se syntetickými údaji. |
| <a id="symbol-9ad41256023fce53"></a>`SYMBOL-9ad41256023fce53` · 291 | `main.@group:1.@test:1.@where:1`, filtr `where` | [případ 5.1 `main.@group:1.@test:1`](#symbol-9d4212e56cad1c4d) | Ponechá klíče začínající `insulin_dose_`. |
| <a id="symbol-f64a7f94a7e956ad"></a>`SYMBOL-f64a7f94a7e956ad` · 318–320 | `main.@group:1.@test:2.@where:1`, filtr `where` | [případ 5.2 `main.@group:1.@test:2`](#symbol-92984daf6ecd4911) | Ponechá klíče začínající `pizza_pending_` nebo `bp_reminder_`. |
| <a id="symbol-942e47f82d3f5fd4"></a>`SYMBOL-942e47f82d3f5fd4` · 408 | `main.@group:3.@test:4.@where:1`, filtr `where` | [případ 5.8 `main.@group:3.@test:4`](#symbol-4f3023f8230c2dba) | Ponechá klíče `prefsOsobni` začínající `db_sqlcipher_key`. |
| <a id="symbol-c3f55f1bb3711b1f"></a>`SYMBOL-c3f55f1bb3711b1f` · 427 | `main.@group:4.@test:1.@where:1`, filtr `where` | [případ 5.9 `main.@group:4.@test:1`](#symbol-c49844b867b55cd2) | Ponechá klíče `trezorOsobni` začínající `db_sqlcipher_key`. |
| <a id="symbol-923c5631eb97dd71"></a>`SYMBOL-923c5631eb97dd71` · 548 | `main.@group:7.@test:1.@run:1`, načítací funkce pro `AsyncTtlCache.run` | [případ 5.15 `main.@group:7.@test:1`](#symbol-653c5aeef95b42a7) | Zavolá `nacti` s hodnotou `A`. |
| <a id="symbol-fe3b73b8cd0ad0ae"></a>`SYMBOL-fe3b73b8cd0ad0ae` · 550 | `main.@group:7.@test:1.@run:2`, načítací funkce pro `AsyncTtlCache.run` | [případ 5.15 `main.@group:7.@test:1`](#symbol-653c5aeef95b42a7) | Zavolá `nacti` s hodnotou `B`. |
| <a id="symbol-f0dd34c8f1df13b8"></a>`SYMBOL-f0dd34c8f1df13b8` · 592 | `main.@group:8.cubitS.@when:1`, stub `when` | [helper `main.@group:8.cubitS`](#symbol-8f4b326bfd734d98) | Zachytí getter `dio` atrapy API. |
| <a id="symbol-4ac8f9e0a1da301f"></a>`SYMBOL-4ac8f9e0a1da301f` · 715 | `main.@group:8.@test:4.@map:1`, projekce `map` | [případ 5.21 `main.@group:8.@test:4`](#symbol-d44d85db72c219ab) | Vezme `localUuid` jídla z položky stavu. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „vždy“, „hned“ nebo „navždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Hlavičky a komentáře o nálezech, auditech, rozhodnutích a stavu před opravou („Dnes by spadl“, „Dnes spadne“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347` a u všech šesti souborů se shodují se zmrazeným rozsahem; u `pollery_priorita_llu_2026_09_25_test.dart` se od zmrazeného pinu liší jen otisk souboru. Přiřazení všech 357 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu (`settings_page.dart`, `background_cgm_service.dart`, `data_extraction_rules.xml`, `AndroidManifest.xml`) nebo které jen volají (lokalizace `lib/l10n`). Nečetli se ani sdílení pomocníci `test/helpers/mock_user_settings_service.dart` a `test/helpers/mock_sync_service.dart`. Produkční moduly a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
