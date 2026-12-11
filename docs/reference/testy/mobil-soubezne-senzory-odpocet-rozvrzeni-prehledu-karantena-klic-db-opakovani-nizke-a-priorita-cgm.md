# Mobilní testy: souběžné senzory a odpočet, rozvržení přehledu, telemetrie a karanténa, klíč databáze, opakování nízkého alarmu, nastavení a priorita CGM

**Vlastník oblasti:** vývoj / testy evidence souběžných senzorů a odpočtu životnosti, rozvržení přehledu a jeho úklidu při přepnutí účtu, fronty hlášení pádů a telemetrie chyb, karantény databáze a exportů, klíče databáze a obnovy trezoru, opakování nízkého prahového alarmu, výchozích hodnot nastavení, cíle klepnutí na pizza připomínku, ranní predikce, priority zdroje CGM a stropu neúplné obnovy nastavení.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `user_settings_service_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `5bc4eda02`). Odebrané registrace posunuly čítače `@…:N`: jméno, které na HEAD patří jiné registraci, popisuje registraci na HEAD a jména, která na HEAD neexistují, mají kartu „Vyřazená jednotka“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/services/sensor_multi_session_test.dart` | `d0ffa42bfef27d61cdd1287d587a38967f60bb609ee79c7ec5bd8f6997e20dca` | 611 |
| `mobile/test/core/services/sensor_session_service_test.dart` | `01a158af0e3ec92d3e6a8722a70209678022d296b3fd5afd6501ec8129eeef2e` | 511 |
| `mobile/test/core/services/t2a_prehled_rozvrzeni_2026_09_30_test.dart` | `a62c713732dfee7bc1ad9500ba4ace61728e12ada57877cd4f9230abbd7de5ac` | 363 |
| `mobile/test/core/services/telemetrie_karantena_2026_09_2x_test.dart` | `0736b0ebf0d05fb0b1f040b62b7359796e89062d4331c80d539dfba989d4153b` | 583 |
| `mobile/test/core/services/trezor_klic_2026_09_25_test.dart` | `c4825a7a97daec42020cf55aef3889273d2a87492d70e95589067cd1185b37a9` | 361 |
| `mobile/test/core/services/u14_e3_opakovani_nizke_2026_10_18_test.dart` | `b1481471977e47d2540eeec9799a354985e613b96ae409f2a93f90a56d2397d8` | 272 |
| `mobile/test/core/services/user_settings_service_test.dart` | `b374ca6841bdbd74186f0e1dd76e2fd1cd576862f2cc67fac83117394db69dbd` | 239 |
| `mobile/test/core/services/v4_20_rozhodnuti_2026_09_26_test.dart` | `6dd4bae4df80c0d04ad581f959a82684474bdd836a2589b5b88c2e9c4b2274f8` | 256 |
| `mobile/test/core/services/v4_opravy_nastaveni_2026_09_26_test.dart` | `6e1830cbd3fc0962226d6665ebe9bb605422aa4543caba67cc200ba21ecc539c` | 378 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Senzorové relace](../mobile/senzorove-relace-sluzba.md) · [Rozvržení přehledu](../mobile/prehled-rozlozeni-model-a-uloziste.md) · [Telemetrie chyb](../mobile/telemetrie-chyb.md) · [Karanténa databáze](../mobile/databazova-karantena.md) · [Klíč databáze](../mobile/databazovy-klic.md) · [Prahový alarm](../mobile/alarm-prah-a-opakovani.md) · [Místní nastavení](../mobile/mistni-nastaveni.md) · [Obnova nastavení](../mobile/obnova-nastaveni.md) · [Synchronizace priorit](../mobile/priority-sync-a-identita.md)

Devět mobilních testových modulů hlídá evidenci souběžných senzorů, jejich rodiny, odpočet životnosti a ID připomínek, rozvržení karet přehledu a jeho úklid při přepnutí účtu, frontu hlášení pádů a telemetrie chyb, karanténu databáze a mazání exportů, klíč databáze a obnovu trezoru, opakování nízkého prahového alarmu, výchozí hodnoty nastavení, cíl klepnutí na pizza připomínku, zobrazení ranní predikce, odeslání priority zdroje CGM a strop neúplné obnovy nastavení. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Data, trezor a alarmová cesta

Žádný z testů nedokládá ochranu dat ani doručení alarmu obecně. S nimi souvisí jen několik konkrétních asercí, většinou nad atrapami trezoru, dočasnými adresáři nebo podvrženým kanálem pluginu oznámení:


- [Modul 5, případ 5.2](#symbol-bc597a3d0e9f1b5a): klíč databáze ve slotu, jehož čtení stále selhává, se nepřepíše a nový klíč jde do dalšího slotu (trezor v paměti); případy 5.1 a 5.3–5.6 doplňují další stavy slotů.
- [Modul 5, případ 5.7](#symbol-1f010ac8233ab663): selhání úklidu zkušebního klíče nevede k `deleteAll`; případ 5.9 naopak při selhání zápisu `deleteAll` vyžaduje.
- [Modul 4, případ 4.8](#symbol-74b77a20e69d4fc6): karanténní databáze se maže od postranních souborů a hlavní soubor zůstane, dokud nejde smazat vše; případy 4.9–4.12 hlídají lhůtu a živou databázi.
- [Modul 4, případ 4.13](#symbol-c538cecdba9fff05): přepnutí účtu smaže soubor exportu v adresáři exportů a jiný soubor mezipaměti ponechá.
- [Modul 4, případ 4.17](#symbol-c0c48676e5a960b6): text účelu hlášení pádů v souboru obrazovky souhlasů neobsahuje slovo s kmenem `anonym` (textová kontrola zdroje).
- [Modul 3, případ 3.9](#symbol-ada37ae7644d7b2b): přepnutí účtu smaže z trezoru rozvržení přehledu, sloty Garmin a dávky pera bez velikosti.
- [Modul 6, případ 6.7](#symbol-f827357edd713e8b): nízký alarm se po 15 minutách zopakuje se stejným ID, kanálem a kategorií `alarm` (podvržený kanál pluginu); případy 6.8–6.12 hlídají Nerušit, hranu, stáří, souběh a vypnutí.
- [Modul 9, případ 9.1](#symbol-aa39e741a714964f): volba Libre ťuknutá během stažení profilu zůstane a výběr zdroje pro alarm vrátí Libre s hodnotou 3,2 mmol/l.

Zvuk, režim Nerušit, doručení oznámení ani skutečný Keystore se nikde nezkoušejí. Syntetické klíče databáze, heslo LibreLinkUp a token telemetrie z testů se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 387 evidovaných identit: 160 terminálních test cases, 73 vlastních pomocných definic (atrapy trezoru, brány oznámení, úložiště rozvržení, `Dio` a souhlasu i s jejich členy, továrny služeb, pomocné funkce měření a lokální funkce skupin), 62 registračních kořenů (devět mobilních `main`, jejich skupiny včetně vnořených, `setUp` a `tearDown`) a 92 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie a prahy jsou v mmol/l, dávka v pizza připomínce v jednotkách inzulinu (U), čas v minutách, hodinách, dnech nebo milisekundách podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; u alarmových případů jen popisuje, co test požaduje. Vazby na výpočetní karty:

- [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2) — výchozí délky senzorů, předvyplnění a omezení délky (mobilní člen pravidla) (případy 1.3; 2.1–2.7).
- [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1) — odpočet, stav, konec životnosti a texty stavu (mobilní člen pravidla) (případy 1.6, 1.21–1.22, 1.24 a 1.27; 2.8–2.31).
- [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-sluzba.md#mobilni-clen-3) — shoda aktivace senzoru podle sériového čísla, rodiny a času (mobilní člen pravidla) (případy 1.9–1.10).
- [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md) — opakování nízkého prahového alarmu (případy 6.1–6.12).
- [CALC-SENSOR-REMINDER-SLOTS](../../technika/pripominky-zivotni-cyklus.md#senzory) — ID připomínek senzorových slotů přes `notifIdFor` (případy 1.28–1.31).
- [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize) — načtení a doplnění uloženého rozvržení (případy 3.1–3.4, 3.6 a 3.7).
- [CALC-DASH-LAYOUT-MOVE](../../technika/prehled-rozlozeni.md#calc-dash-layout-move) — přesun karty a převod indexů (případ 3.4).
- [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render) — skrytí karty a režim vykreslení (případy 3.1, 3.2 a 3.5).
- [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots) — sloty metrik Garmin (případy 3.6–3.8).
- [CALC-LOCAL-TARGET-HEURISTIC](../../technika/mistni-nastaveni.md) — cílová hranice vrácená místním getterem (případy 7.7, 7.8, 7.14 a 7.15).
- [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md#cile-a-start) — cíl klepnutí podle payloadu a starší pizza větve (případy 8.1–8.4); [CALC-NOTIF-TAP-STATE](../../technika/historie-a-klepnuti.md#cekajici-klepnuti) — čekající klepnutí (případ 8.4); [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md#planovany-cas) — plánovaný čas pizza připomínky (případ 8.2).
- [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md) — výběr zdroje CGM pro alarm (případ 9.1).

Ostatní případy (tlumení připomínky živým senzorem, úklid při přepnutí účtu, fronty hlášení a telemetrie, karanténa a exporty, klíč databáze a trezor, ostatní nastavení, ranní predikce, odeslání priority a obnova nastavení) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `sensor_multi_session_test.dart`

**Zdroj:** `mobile/test/core/services/sensor_multi_session_test.dart`

Případy pracují se skutečnou službou [`SensorSessionService`](../mobile/senzorove-relace-sluzba.md#symbol-9e525ab17a57b588) instancovanou přímo bez `GetIt` a bez API; úložiště jsou mockované předvolby, které `setUp` před každým případem vyprázdní. Skupina ID připomínek volá statické členy [`SensorReminderService`](../mobile/pripominky-zivotni-cyklus.md#symbol-b6270a232205f235). Texty stavu čte případ v české lokalizaci přes proměnnou `_cs` (ř. 9–10), která nemá vlastní identitu. Výchozí čas `t0` je 24. 8. 2026 v 17 h místního času (ř. 34). Doc komentář před `main` (ř. 12–23) popisuje, co soubor hlídá; co skutečně požadují aserce, uvádějí případy.

### Dohledatelné test cases

<a id="symbol-3a60e2b410cedbd9"></a>
#### 1.1 Typ senzoru `libre*` patří do rodiny `libre`, `dexcom*` do `dexcom`, ostatní do žádné

**ID:** `SYMBOL-3a60e2b410cedbd9` · **Volání `test`:** ř. 37 · **Callback:** `37–47` · **Skupina:** [`main.@group:1`](#symbol-993c08b2ff09b5e2) · **Původní název:** `libre* → libre, dexcom* → dexcom, zbytek → null`

**Příprava:** Statické volání `SensorSessionService.familyOf` s typy `libre2plus`, `libre3`, `LIBRE2`, `dexcom_one_plus` a `dexcom_g7` s mezerami na okrajích a s hodnotami `null`, prázdný text, `none` a `nesmysl`.

**Požadovaný assert contract:** První 3 typy vrátí `libre`, další 2 `dexcom`; `null`, prázdný text, `none` a `nesmysl` vrátí `null`.

**Meze:** Velikost písmen a okrajové mezery se zkoušejí jen u uvedených hodnot. Jiné předpony než `libre` a `dexcom` tento případ nezkouší. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-635bdb7352d96af0"></a>
#### 1.2 Rodiny jsou v jediném seznamu; typ modelu i ID zdroje se zařazují stejným pravidlem

**ID:** `SYMBOL-635bdb7352d96af0` · **Volání `test`:** ř. 49 · **Callback:** `50–64` · **Zmrazený rozsah (historie):** `50–63` · **Skupina:** [`main.@group:1`](#symbol-993c08b2ff09b5e2) · **Původní název:** `rodiny bydlí v JEDNOM seznamu — model i ID zdroje jedním pravidlem`

**Příprava:** Statický seznam `SensorSessionService.knownFamilies`; pro každou rodinu text `rodina_neco`.

**Požadovaný assert contract:** `knownFamilies` je přesně `[libre, dexcom, syai]`. Pro každou rodinu vrátí `familyOf` i `familyOfSourceId` pro text s její předponou tuto rodinu. Pro `nightscout` vrátí `null` `familyOf` i `familyOfSourceId`.

**Meze:** Že jde o „jednu tabulku“, dokládá jen shoda výsledků `familyOf` a `familyOfSourceId` na těchto vstupech; vnitřní uspořádání kódu případ nečte. Komentář ř. 51–55 je historie změny a tvrzení autora testu. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-68eddd23f6e21709"></a>
#### 1.3 Každá známá rodina má v mapě výchozích délek aspoň jeden model a každý takový model má název

**ID:** `SYMBOL-68eddd23f6e21709` · **Volání `test`:** ř. 66 · **Callback:** `66–86` · **Zmrazený rozsah (historie):** `65–85` · **Skupina:** [`main.@group:1`](#symbol-993c08b2ff09b5e2) · **Původní název:** `každá známá rodina má vlastní životnost i názvy modelů`

**Příprava:** Pro každou rodinu z `knownFamilies` filtr [`main.@group:1.@test:3.@where:1`](#symbol-ebd5db54ff3e2f44) vybere klíče mapy `SensorSessionService.defaultDurationDays`, jejichž rodina je tato rodina.

**Požadovaný assert contract:** Seznam modelů rodiny není prázdný a `labelFor` žádného z nich nevrátí obecný text `Senzor`.

**Meze:** Konkrétní délky ani názvy se tu nekontrolují. Komentář ř. 67–68 o fallbacku 14 dní a o 4 dnech navíc pro Dexcom je tvrzení autora testu; hodnotu fallbacku případ nečte. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-4167d3a6efc6b729"></a>
#### 1.4 Názvy modelů pocházejí z jednoho katalogu

**ID:** `SYMBOL-4167d3a6efc6b729` · **Volání `test`:** ř. 88 · **Callback:** `88–96` · **Zmrazený rozsah (historie):** `87–95` · **Skupina:** [`main.@group:1`](#symbol-993c08b2ff09b5e2) · **Původní název:** `názvy modelů mají jeden katalog (UI i notifikace berou odsud)`

**Příprava:** Statické volání `SensorSessionService.labelFor` s `dexcom_one_plus`, `libre2plus`, `null` a `nesmysl`.

**Požadovaný assert contract:** Výsledky jsou `Dexcom ONE+`, `FreeStyle Libre 2 Plus`, `Senzor` a `Senzor`.

**Meze:** Že tyto názvy berou UI i notifikace, je jen v názvu případu; volající v aplikaci případ nečte. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-4312346bb1258520"></a>
#### 1.5 Přidání druhého senzoru neukončí první

**ID:** `SYMBOL-4312346bb1258520` · **Volání `test`:** ř. 100 · **Callback:** `100–118` · **Zmrazený rozsah (historie):** `99–117` · **Skupina:** [`main.@group:2`](#symbol-99bc715c5e394b1c) · **Původní název:** `přidání druhého NEUKONČÍ první — oba běží`

**Příprava:** `replaceSensor` s `libre2plus` na 15 dní od `t0`, pak `addSensor` s `dexcom_one_plus` na 10 dní od `t0` + 2 h.

**Požadovaný assert contract:** `getActive()` vrátí 2 relace a množina jejich typů z projekce [`main.@group:2.@test:1.@map:1`](#symbol-4ca34b5f5d9b22d6) je přesně `{libre2plus, dexcom_one_plus}`.

**Meze:** Pořadí aktivních relací ani jejich data se nekontrolují. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-8c1592c8cad762ba"></a>
#### 1.6 Každý ze souběžných senzorů má vlastní odpočet

**ID:** `SYMBOL-8c1592c8cad762ba` · **Volání `test`:** ř. 120 · **Callback:** `120–147` · **Zmrazený rozsah (historie):** `119–146` · **Skupina:** [`main.@group:2`](#symbol-99bc715c5e394b1c) · **Původní název:** `každý má VLASTNÍ odpočet (15 vs 10 dní od svého nasazení)`

**Příprava:** Libre (`replaceSensor`, 15 dní od `t0`) a Dexcom (`addSensor`, 10 dní od `t0` + 3 dny); relace se najdou filtry [`main.@group:2.@test:2.@firstWhere:1`](#symbol-c4967a936e9e958a) a [`main.@group:2.@test:2.@firstWhere:2`](#symbol-71aa7b8f5b350f97). Čas hodnocení je `t0` + 5 dní.

**Požadovaný assert contract:** `SensorSessionService.evaluate` dá Libre `remainingDays` 10 a konec `t0` + 15 dní, Dexcomu `remainingDays` 8 a konec `t0` + 13 dní; konce se liší.

**Meze:** Zkouší se jediný čas hodnocení. Komentář ř. 144–145 o kartě je tvrzení autora testu; kartu případ nespouští. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-7f1f0cfa7a789cb8"></a>
#### 1.7 Výměna jednoho senzoru neukončí druhý

**ID:** `SYMBOL-7f1f0cfa7a789cb8` · **Volání `test`:** ř. 149 · **Callback:** `149–179` · **Zmrazený rozsah (historie):** `148–178` · **Skupina:** [`main.@group:2`](#symbol-99bc715c5e394b1c) · **Původní název:** `výměna JEDNOHO senzoru neukončí ten druhý`

**Příprava:** Libre (`replaceSensor`, 15 dní od `t0`, vrácená relace se uloží) a Dexcom (`addSensor`, 10 dní od `t0`). Pak `replaceSensor` s Libre od `t0` + 15 dní a `replacesSessionId` původní relace Libre.

**Požadovaný assert contract:** `getActive()` vrátí 2 relace; Dexcom z filtru [`main.@group:2.@test:3.@firstWhere:1`](#symbol-3f56cf129d131c99) má start `t0` a `endedAt` `null`. V `getAll()` má původní relace Libre z filtru [`main.@group:2.@test:3.@firstWhere:2`](#symbol-dae53cb2023e639a) vyplněné `endedAt`.

**Meze:** Čas ukončení staré relace se nekontroluje, jen že je vyplněný. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-3e2eb5affbedb76e"></a>
#### 1.8 `activeForFamily` vrátí senzor podle rodiny zdroje

**ID:** `SYMBOL-3e2eb5affbedb76e` · **Volání `test`:** ř. 181 · **Callback:** `181–195` · **Zmrazený rozsah (historie):** `180–194` · **Skupina:** [`main.@group:2`](#symbol-99bc715c5e394b1c) · **Původní název:** `activeForFamily vrátí správný senzor podle zdroje`

**Příprava:** Libre `libre2plus` (`replaceSensor`, 15 dní od `t0`) a `dexcom_g7` (`addSensor`, 10 dní od `t0` + 1 h).

**Požadovaný assert contract:** `activeForFamily(libre)` vrátí relaci typu `libre2plus` a `activeForFamily(dexcom)` relaci typu `dexcom_g7`.

**Meze:** Zkouší se jen 2 známé rodiny s jedním aktivním senzorem každá. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-3e30d4c03315c828"></a>
#### 1.9 Detekci Libre neumlčí Dexcom nasazený o pár hodin dřív

**ID:** `SYMBOL-3e30d4c03315c828` · **Volání `test`:** ř. 197 · **Callback:** `198–221` · **Zmrazený rozsah (historie):** `197–220` · **Skupina:** [`main.@group:2`](#symbol-99bc715c5e394b1c) · **Původní název:** `detekce Libre se neumlčí Dexcomem nasazeným pár hodin předtím`

**Příprava:** `replaceSensor` s `dexcom_one_plus` na 10 dní od `t0`; aktivace Libre v `t0` + 3 h.

**Požadovaný assert contract:** `isActivationTracked` s rodinou `libre` vrátí `false`; bez rodiny vrátí `true`.

**Meze:** Okno 12 h a banner LibreLinkUp zmiňuje jen komentář ř. 199–201; případ banner nespouští a šířku okna nemění. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-sluzba.md#mobilni-clen-3).

<a id="symbol-d895d60e919db351"></a>
#### 1.10 Shoda sériového čísla platí bez ohledu na rodinu i čas

**ID:** `SYMBOL-d895d60e919db351` · **Volání `test`:** ř. 223 · **Callback:** `223–238` · **Zmrazený rozsah (historie):** `222–237` · **Skupina:** [`main.@group:2`](#symbol-99bc715c5e394b1c) · **Původní název:** `sérium přebije rodinu (dedup podle SN platí vždycky)`

**Příprava:** `replaceSensor` s `libre2plus` na 15 dní od `t0` se sériovým číslem `SN-1`.

**Požadovaný assert contract:** `isActivationTracked` se sériovým číslem `SN-1`, aktivací 30 dní před `t0` a rodinou `libre` vrátí `true`.

**Meze:** Shoda sériového čísla s jinou rodinou se nezkouší, ačkoli název mluví o přebití rodiny. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-sluzba.md#mobilni-clen-3).

<a id="symbol-5e96336a43d5a433"></a>
#### 1.11 Ořez historie nezahodí běžící starý senzor

**ID:** `SYMBOL-5e96336a43d5a433` · **Volání `test`:** ř. 240 · **Callback:** `240–270` · **Zmrazený rozsah (historie):** `239–269` · **Skupina:** [`main.@group:2`](#symbol-99bc715c5e394b1c) · **Původní název:** `ořez historie NIKDY nezahodí běžící senzor`

**Příprava:** `addSensor` s `dexcom_one_plus` na 10 dní od 1. 1. 2026, `addSensor` s `libre2plus` na 15 dní od 1. 6. 2026 a 25 výměn Libre ve smyčce (`replaceSensor` s `replacesSessionId` předchozí relace, vždy o den později).

**Požadovaný assert contract:** `getAll()` má délku `SensorSessionService.maxStoredSessions`, `getActive()` vrátí 2 relace a mezi nimi je podle [`main.@group:2.@test:7.@any:1`](#symbol-9de36ffa62fa4c98) relace `dexcom_one_plus`.

**Meze:** Hodnotu `maxStoredSessions` případ nečte. Že je Dexcom „přeteklý“, plyne jen z dat; jeho stav se nevyhodnocuje. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-79b663b144f7cf71"></a>
#### 1.12 `getCurrent()` vrací běžící relaci

**ID:** `SYMBOL-79b663b144f7cf71` · **Volání `test`:** ř. 274 · **Callback:** `274–282` · **Zmrazený rozsah (historie):** `273–281` · **Skupina:** [`main.@group:3`](#symbol-83c9ee35a32eb41e) · **Původní název:** `getCurrent() dál vrací běžící session`

**Příprava:** Prázdné úložiště, pak `replaceSensor` s `libre2plus` na 15 dní od `t0`.

**Požadovaný assert contract:** Před přidáním vrátí `getCurrent()` `null`, po přidání relaci se stejným `id` jako vrácená relace.

**Meze:** Zkouší se jediný senzor; chování `getCurrent()` při souběžných senzorech tento případ neřeší. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-8a94f1957463104d"></a>
#### 1.13 `replaceSensor` bez `replacesSessionId` ukončí všechny běžící relace

**ID:** `SYMBOL-8a94f1957463104d` · **Volání `test`:** ř. 284 · **Callback:** `285–303` · **Zmrazený rozsah (historie):** `284–302` · **Skupina:** [`main.@group:3`](#symbol-83c9ee35a32eb41e) · **Původní název:** `replaceSensor bez replacesSessionId ukončí všechny běžící (jako dřív)`

**Příprava:** `replaceSensor` Libre na 15 dní od `t0`, `addSensor` Dexcom na 10 dní od `t0`, pak `replaceSensor` Libre od `t0` + 1 den bez `replacesSessionId`.

**Požadovaný assert contract:** `getActive()` vrátí právě 1 relaci.

**Meze:** Která relace zůstala, se nekontroluje. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-ecdecb110e939f39"></a>
#### 1.14 `activeForFamily` vezme i relaci bez určeného typu

**ID:** `SYMBOL-ecdecb110e939f39` · **Volání `test`:** ř. 305 · **Callback:** `306–310` · **Zmrazený rozsah (historie):** `305–309` · **Skupina:** [`main.@group:3`](#symbol-83c9ee35a32eb41e) · **Původní název:** `activeForFamily bere i session bez určeného typu (starší data)`

**Příprava:** `replaceSensor` od `t0` na 14 dní bez typu senzoru.

**Požadovaný assert contract:** `activeForFamily(libre)` i `activeForFamily(dexcom)` vrátí relaci (ne `null`).

**Meze:** Že jde o „starší data“, uvádí jen název; zdroj takových záznamů se nezkouší. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-33ab60db4b9d8b77"></a>
#### 1.15 Běží-li jen jiná známá rodina, `activeForFamily` vrátí `null`

**ID:** `SYMBOL-33ab60db4b9d8b77` · **Volání `test`:** ř. 312 · **Callback:** `312–319` · **Zmrazený rozsah (historie):** `311–318` · **Skupina:** [`main.@group:3`](#symbol-83c9ee35a32eb41e) · **Původní název:** `běží-li jen JINÁ známá rodina, activeForFamily mlčí`

**Příprava:** `replaceSensor` s `dexcom_one_plus` na 10 dní od `t0`.

**Požadovaný assert contract:** `activeForFamily(libre)` vrátí `null`.

**Meze:** Opačný směr (jen Libre, dotaz na Dexcom) se nezkouší. Vazba: případ ověřuje evidenci souběžných senzorů, rodiny nebo ID připomínek; výpočet životnosti ani glykémie se neprovádí.

<a id="symbol-cc346c2858f7bdd4"></a>
#### 1.16 Vypršelý senzor se neupomíná, když měří jiná rodina

**ID:** `SYMBOL-cc346c2858f7bdd4` · **Volání `test`:** ř. 345 · **Callback:** `346–357` · **Zmrazený rozsah (historie):** `345–356` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `dva senzory, jeden vypršel, druhý POSÍLÁ DATA → žádná připomínka`

**Příprava:** Relace Libre z [`main.@group:4.libreSession`](#symbol-276f30792edbf477); živé rodiny `{dexcom}`, čas `long`.

**Požadovaný assert contract:** `SensorSessionService.isSupersededByLiveSensor` vrátí `true`.

**Meze:** Že Dexcom „posílá data“, představuje jen množina živých rodin; příjem dat se nesimuluje. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-ab6f97a5f08d647a"></a>
#### 1.17 Opačný směr: vypršel Dexcom a měří Libre

**ID:** `SYMBOL-ab6f97a5f08d647a` · **Volání `test`:** ř. 359 · **Callback:** `360–372` · **Zmrazený rozsah (historie):** `359–371` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `OPAČNÝ SMĚR: Dexcom vypršel, LIBRE posílá data → žádná připomínka`

**Příprava:** Relace Dexcom z [`main.@group:4.dexcomSession`](#symbol-0c2e1c195b88dcf9); živé rodiny `{libre}`, čas `long`.

**Požadovaný assert contract:** `isSupersededByLiveSensor` vrátí `true`.

**Meze:** Komentář ř. 361–362, že ve výpočtu není jméno senzoru, je tvrzení autora testu; kód výpočtu případ nečte. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-84262cb95ae30f16"></a>
#### 1.18 Měří-li senzor téže rodiny, připomínka zůstane

**ID:** `SYMBOL-84262cb95ae30f16` · **Volání `test`:** ř. 374 · **Callback:** `374–385` · **Zmrazený rozsah (historie):** `373–384` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `měří-li DEXCOM téže rodiny, jeho připomínka zůstane`

**Příprava:** Relace Dexcom z [`main.@group:4.dexcomSession`](#symbol-0c2e1c195b88dcf9); živé rodiny `{dexcom}`, čas `long`.

**Požadovaný assert contract:** `isSupersededByLiveSensor` vrátí `false`.

**Meze:** Že se čidlo vyměnilo a jen se nezapsalo, je výklad v textu důvodu aserce. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-67c3f26ae895d066"></a>
#### 1.19 Měří-li třetí neznámý zdroj, tlumí se vypršelá relace Libre i Dexcom

**ID:** `SYMBOL-67c3f26ae895d066` · **Volání `test`:** ř. 387 · **Callback:** `388–405` · **Zmrazený rozsah (historie):** `387–404` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `TŘI zdroje: dvě rodiny vypršely, měří TŘETÍ → ticho u obou`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477) a [`main.@group:4.dexcomSession`](#symbol-0c2e1c195b88dcf9); živé rodiny `{nightscout}`, čas `long`.

**Požadovaný assert contract:** Pro relaci Libre i Dexcom vrátí `isSupersededByLiveSensor` `true`.

**Meze:** Rodina `nightscout` je jen text v množině; komentář ř. 389–391 o dalších zdrojích je záměr autora testu. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-9e662ca1a9c3033e"></a>
#### 1.20 Měří-li jedna z vypršelých rodin, tlumí se jen ta druhá

**ID:** `SYMBOL-9e662ca1a9c3033e` · **Volání `test`:** ř. 407 · **Callback:** `408–429` · **Zmrazený rozsah (historie):** `407–428` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `TŘI rodiny, dvě vypršely, jedna z NICH měří → ticho jen u té druhé`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477) a [`main.@group:4.dexcomSession`](#symbol-0c2e1c195b88dcf9); živé rodiny `{dexcom, nightscout}`, čas `long`.

**Požadovaný assert contract:** Pro Libre vrátí `isSupersededByLiveSensor` `true`, pro Dexcom `false`.

**Meze:** Zkouší se jediná kombinace živých rodin. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-d67046f938625e19"></a>
#### 1.21 Bez živého zdroje se netlumí nic, ani u relace bez typu

**ID:** `SYMBOL-d67046f938625e19` · **Volání `test`:** ř. 431 · **Callback:** `432–455` · **Zmrazený rozsah (historie):** `431–454` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `⛔ REGRESE: bez živého zdroje se neztlumí NIC (ani u tří session)`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477), [`main.@group:4.dexcomSession`](#symbol-0c2e1c195b88dcf9) a starší relace bez typu (`addSensor` od `t0` na 14 dní); prázdná množina živých rodin, čas `long`.

**Požadovaný assert contract:** Pro každou z těchto relací vrátí `isSupersededByLiveSensor` `false` a český `statusText` nad `evaluate` v čase `long` obsahuje `zapomněl`.

**Meze:** Text stavu se kontroluje jen na podřetězec `zapomněl`; celé znění ne. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-8fdcdec53207a316"></a>
#### 1.22 Jediný vypršelý senzor bez dat dostane připomínku

**ID:** `SYMBOL-8fdcdec53207a316` · **Volání `test`:** ř. 457 · **Callback:** `457–474` · **Zmrazený rozsah (historie):** `456–473` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `jeden senzor, vypršel, NIKDO nic neposílá → připomínka JE`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477); prázdná množina živých rodin, čas `long`.

**Požadovaný assert contract:** `isSupersededByLiveSensor` vrátí `false` a `statusText` nad `evaluate` obsahuje `zapomněl`.

**Meze:** Že „nikdo nic neposílá“, představuje jen prázdná množina; příjem dat se nesimuluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-f9d922769de272da"></a>
#### 1.23 Souběžné vypršelé senzory bez dat dostanou připomínku každý

**ID:** `SYMBOL-f9d922769de272da` · **Volání `test`:** ř. 476 · **Callback:** `477–491` · **Zmrazený rozsah (historie):** `476–490` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `dva senzory, OBA vypršely a nic neměří → připomínka u obou`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477) a [`main.@group:4.dexcomSession`](#symbol-0c2e1c195b88dcf9); prázdná množina živých rodin, čas `long`.

**Požadovaný assert contract:** Pro relaci Libre i Dexcom vrátí `isSupersededByLiveSensor` `false`.

**Meze:** Text stavu se tu nekontroluje. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-23bf27010295340c"></a>
#### 1.24 Platná životnost bez dat se nepočítá za živý senzor

**ID:** `SYMBOL-23bf27010295340c` · **Volání `test`:** ř. 493 · **Callback:** `493–518` · **Zmrazený rozsah (historie):** `492–517` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `platná životnost BEZ dat se nepočítá za „aktivní senzor"`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477); Dexcom přes `addSensor` na 10 dní od `t0` + 18 dní, z `getActive()` vybraný filtrem [`main.@group:4.@test:9.@firstWhere:1`](#symbol-6fed4999747e5bd1). Prázdná množina živých rodin, čas `long`.

**Požadovaný assert contract:** `evaluate` Dexcomu v čase `long` má `isOverdue` `false` (kontrola předpokladu) a `isSupersededByLiveSensor` pro Libre vrátí `false`.

**Meze:** Případ dokládá jen, že funkce nečte evidenci Dexcomu; dostává jen relaci Libre a množinu živých rodin. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-2e8f475edaa16b2d"></a>
#### 1.25 Měří-li senzor téže rodiny, připomínka Libre zůstane

**ID:** `SYMBOL-2e8f475edaa16b2d` · **Volání `test`:** ř. 520 · **Callback:** `521–532` · **Zmrazený rozsah (historie):** `520–531` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `měří-li senzor TÉŽE rodiny, připomínka zůstane (fakt zapomenutá výměna)`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477); živé rodiny `{libre, dexcom}`, čas `long`.

**Požadovaný assert contract:** `isSupersededByLiveSensor` vrátí `false`.

**Meze:** Že jde o „fakt zapomenutou výměnu“, je výklad názvu a důvodu aserce. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-ab1a43ee80011ac4"></a>
#### 1.26 Senzor v životnosti se netlumí

**ID:** `SYMBOL-ab1a43ee80011ac4` · **Volání `test`:** ř. 534 · **Callback:** `534–544` · **Zmrazený rozsah (historie):** `533–543` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `senzor V ŽIVOTNOSTI se netlumí nikdy (netýká se ho to)`

**Příprava:** Relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477); živé rodiny `{dexcom}`, čas `t0` + 5 dní.

**Požadovaný assert contract:** `isSupersededByLiveSensor` vrátí `false`.

**Meze:** „Nikdy“ z názvu dokládá jediný čas uvnitř životnosti. Vazba: pravidlo tlumení připomínky živým senzorem nemá vlastní CALC kartu; případ ověřuje rozhodnutí nad evidencí a množinou živých rodin.

<a id="symbol-1e23b728a679765e"></a>
#### 1.27 Utlumená připomínka jen konstatuje konec, nevyzývá

**ID:** `SYMBOL-1e23b728a679765e` · **Volání `test`:** ř. 546 · **Callback:** `546–560` · **Zmrazený rozsah (historie):** `545–559` · **Skupina:** [`main.@group:4`](#symbol-e7ac9c0834e9965f) · **Původní název:** `ztlumená připomínka = KONSTATOVÁNÍ, ne výzva k akci`

**Příprava:** `evaluate` relace z [`main.@group:4.libreSession`](#symbol-276f30792edbf477) v čase `long`.

**Požadovaný assert contract:** `statusText` s `supersededByLiveSensor: true` neobsahuje `zapomněl` a obsahuje `vypršela`; `statusText` bez příznaku obsahuje `zapomněl`.

**Meze:** Kontrolují se jen podřetězce; celé znění textu ne. Komentář ř. 558 o starých volajících je tvrzení autora testu. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-83e2c114ea09afb9"></a>
#### 1.28 Slot 0 dává původní ID 6101 a 6102

**ID:** `SYMBOL-83e2c114ea09afb9` · **Volání `test`:** ř. 568 · **Callback:** `569–573` · **Zmrazený rozsah (historie):** `568–572` · **Skupina:** [`main.@group:5`](#symbol-f2fa41967abf9700) · **Původní název:** `slot 0 = původní ID 6101/6102 (kdo má senzor jeden, nepozná rozdíl)`

**Příprava:** Statické volání `SensorReminderService.notifIdFor` s předstihem 1 a 2 dny bez slotu a s předstihem 1 dne a `slot: 0`.

**Požadovaný assert contract:** Výsledky jsou 6101, 6102 a 6101.

**Meze:** Jiné předstihy ani sloty tento případ nezkouší. Vazba: [CALC-SENSOR-REMINDER-SLOTS](../../technika/pripominky-zivotni-cyklus.md#senzory).

<a id="symbol-1b69bb76f566d092"></a>
#### 1.29 Souběžné senzory nikdy nedostanou stejné ID

**ID:** `SYMBOL-1b69bb76f566d092` · **Volání `test`:** ř. 575 · **Callback:** `575–590` · **Zmrazený rozsah (historie):** `574–589` · **Skupina:** [`main.@group:5`](#symbol-f2fa41967abf9700) · **Původní název:** `dva souběžné senzory NIKDY nedostanou stejné ID`

**Příprava:** Pro každý slot od 0 do `SensorReminderService.maxTrackedSensors` (bez něj) a každý předstih z `SensorSessionService.notifyDaysBefore` se spočte `notifIdFor`.

**Požadovaný assert contract:** Každé ID se do množiny přidá poprvé (žádný duplikát) a velikost množiny je `maxTrackedSensors` × délka `notifyDaysBefore`.

**Meze:** Hodnoty `maxTrackedSensors` a `notifyDaysBefore` případ nečte; dokládá unikátnost jen v rozsahu slotů a předstihů, které služba sama deklaruje. Vazba: [CALC-SENSOR-REMINDER-SLOTS](../../technika/pripominky-zivotni-cyklus.md#senzory).

<a id="symbol-73661cb91b7f774f"></a>
#### 1.30 Rozestup slotů je větší než největší předstih

**ID:** `SYMBOL-73661cb91b7f774f` · **Volání `test`:** ř. 592 · **Callback:** `593–597` · **Zmrazený rozsah (historie):** `592–596` · **Skupina:** [`main.@group:5`](#symbol-f2fa41967abf9700) · **Původní název:** `rozestup slotů je větší než největší práh (jinak by ID splynula)`

**Příprava:** Největší předstih z `notifyDaysBefore` spočtený přes [`main.@group:5.@test:3.@reduce:1`](#symbol-0c6b11a6f04fe751).

**Požadovaný assert contract:** `SensorReminderService.slotStride` je větší než tento předstih.

**Meze:** Hodnoty se nečtou; jde jen o vztah `slotStride` a největšího předstihu. Vazba: [CALC-SENSOR-REMINDER-SLOTS](../../technika/pripominky-zivotni-cyklus.md#senzory).

<a id="symbol-1e4d8081e131f1d0"></a>
#### 1.31 Celé pásmo ID zůstává v 6100–6999

**ID:** `SYMBOL-1e4d8081e131f1d0` · **Volání `test`:** ř. 599 · **Callback:** `599–609` · **Zmrazený rozsah (historie):** `598–608` · **Skupina:** [`main.@group:5`](#symbol-f2fa41967abf9700) · **Původní název:** `celé pásmo zůstává v 6100–6999 (mimo 4000+/5000+/7000+)`

**Příprava:** Stejný průchod sloty a předstihy jako v případu 1.29.

**Požadovaný assert contract:** Každé ID je aspoň 6100 a menší než 7000.

**Meze:** Že pásmo nekoliduje s ID 4000+, 5000+ a 7000+ jiných připomínek, plyne jen z hranic; jiné služby se nečtou. Vazba: [CALC-SENSOR-REMINDER-SLOTS](../../technika/pripominky-zivotni-cyklus.md#senzory).

### Vlastní pomocné definice a registrace

<a id="symbol-13609513990edf7c"></a>
#### `main`

**ID:** `SYMBOL-13609513990edf7c` · **Umístění:** `12–611` · **Zmrazený rozsah (historie):** `12–610` · **Role:** registrační kořen

Doc komentář na ř. 12–23, deklarace na ř. 24. Registrační kořen: inicializuje testovací vazbu Flutteru, deklaruje službu `svc` a čas `t0`. Lokální `void main()` registruje `setUp` a 5 skupin; volajícím je testovací framework.

<a id="symbol-25718f955bc3b708"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-25718f955bc3b708` · **Volání:** ř. 29 · **Umístění:** `29–32` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a založí novou `SensorSessionService` bez argumentů.

<a id="symbol-993c08b2ff09b5e2"></a>
#### `main.@group:1`

**ID:** `SYMBOL-993c08b2ff09b5e2` · **Volání:** ř. 36 · **Umístění:** `36–97` · **Zmrazený rozsah (historie):** `36–96` · **Role:** registrační kořen

Skupina `rodina senzoru (podle čeho se souběžné senzory rozlišují)` registruje 4 případy (č. 1.1, 1.2, 1.3, 1.4).

<a id="symbol-99bc715c5e394b1c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-99bc715c5e394b1c` · **Volání:** ř. 99 · **Umístění:** `99–271` · **Zmrazený rozsah (historie):** `98–270` · **Role:** registrační kořen

Skupina `dva souběžné senzory` registruje 7 případů (č. 1.5, 1.6, 1.7, 1.8, 1.9, 1.10, 1.11).

<a id="symbol-83c9ee35a32eb41e"></a>
#### `main.@group:3`

**ID:** `SYMBOL-83c9ee35a32eb41e` · **Volání:** ř. 273 · **Umístění:** `273–320` · **Zmrazený rozsah (historie):** `272–319` · **Role:** registrační kořen

Skupina `zpětná kompatibilita — jeden senzor` registruje 4 případy (č. 1.12, 1.13, 1.14, 1.15).

<a id="symbol-e7ac9c0834e9965f"></a>
#### `main.@group:4`

**ID:** `SYMBOL-e7ac9c0834e9965f` · **Volání:** ř. 330 · **Umístění:** `330–561` · **Zmrazený rozsah (historie):** `329–560` · **Role:** registrační kořen

Skupina `přeteklá session vs jiný ŽIVÝ senzor` registruje 12 případů (č. 1.16, 1.17, 1.18, 1.19, 1.20, 1.21, 1.22, 1.23, 1.24, 1.25, 1.26, 1.27) a definuje lokální funkce [`main.@group:4.libreSession`](#symbol-276f30792edbf477), [`main.@group:4.dexcomSession`](#symbol-0c2e1c195b88dcf9). Deklaruje čas `long` = `t0` + 20 dní, kdy jsou podle komentáře ř. 331 Libre (15 dní) i Dexcom (10 dní) po životnosti. Komentář před skupinou (ř. 322–329) popisuje provozní nález a pravidlo pozitivní detekce.

<a id="symbol-276f30792edbf477"></a>
#### `main.@group:4.libreSession`

**ID:** `SYMBOL-276f30792edbf477` · **Umístění:** `334–338` · **Zmrazený rozsah (historie):** `333–337` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-e7ac9c0834e9965f)

Lokální funkce skupiny: `svc.addSensor` s `libre2plus` na 15 dní od `t0`; vrací vytvořenou relaci. Podle výskytu jména ve zdroji ho používá 10 z 31 případů modulu (č. 1.16, 1.19, 1.20, 1.21, 1.22, 1.23, 1.24, 1.25, 1.26, 1.27).

<a id="symbol-0c2e1c195b88dcf9"></a>
#### `main.@group:4.dexcomSession`

**ID:** `SYMBOL-0c2e1c195b88dcf9` · **Umístění:** `339–343` · **Zmrazený rozsah (historie):** `338–342` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-e7ac9c0834e9965f)

Lokální funkce skupiny: `svc.addSensor` s `dexcom_one_plus` na 10 dní od `t0`; vrací vytvořenou relaci. Podle výskytu jména ve zdroji ho používá 6 z 31 případů modulu (č. 1.17, 1.18, 1.19, 1.20, 1.21, 1.23).

<a id="symbol-f2fa41967abf9700"></a>
#### `main.@group:5`

**ID:** `SYMBOL-f2fa41967abf9700` · **Volání:** ř. 567 · **Umístění:** `567–610` · **Zmrazený rozsah (historie):** `566–609` · **Role:** registrační kořen

Skupina `ID připomínek senzoru` registruje 4 případy (č. 1.28, 1.29, 1.30, 1.31). Komentář před skupinou (ř. 563–566) zdůvodňuje oddělená ID kolizí u náplně pera; to je tvrzení autora testu.

## Modul 2: `sensor_session_service_test.dart`

**Zdroj:** `mobile/test/core/services/sensor_session_service_test.dart`

Případy volají statické funkce [`SensorSessionService`](../mobile/senzorove-relace-sluzba.md#symbol-9e525ab17a57b588) a datovou třídu `SensorSession` bez `GetIt` a bez předvoleb. Relace pro odpočet vytváří lokální funkce [`main.session`](#symbol-b00daf2d02736816); pevný čas hodnocení `now` je 1. 8. 2026 ve 12 h místního času (ř. 16). Texty stavu a konce čtou případy v české lokalizaci přes proměnnou `_cs` (ř. 6–7), která nemá vlastní identitu. Doc komentář před `main` (ř. 9–14) označuje soubor za mobilní dvojník serverového testu životnosti senzoru; shodu se serverem tento soubor sám neověřuje.

### Dohledatelné test cases

<a id="symbol-9a7125d377acba1b"></a>
#### 2.1 Výchozí délky: Libre 2 Plus 15 dní, Libre 3 14 dní, Dexcom ONE+ 10 dní

**ID:** `SYMBOL-9a7125d377acba1b` · **Volání `test`:** ř. 33 · **Callback:** `33–37` · **Skupina:** [`main.@group:1`](#symbol-8c4e267db4465bc7) · **Původní název:** `Libre 2 Plus 15 / Libre 3 14 / Dexcom ONE+ 10`

**Příprava:** Statické volání `defaultDurationFor` s `libre2plus`, `libre3` a `dexcom_one_plus`.

**Požadovaný assert contract:** Výsledky jsou 15, 14 a 10.

**Meze:** Jiné modely se tu nezkoušejí. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-94be7ba2eb7e9321"></a>
#### 2.2 Neznámý typ dostane záložní délku

**ID:** `SYMBOL-94be7ba2eb7e9321` · **Volání `test`:** ř. 39 · **Callback:** `39–48` · **Skupina:** [`main.@group:1`](#symbol-8c4e267db4465bc7) · **Původní název:** `neznámý typ padá na fallback`

**Příprava:** `defaultDurationFor` s `nesmysl` a s `null`.

**Požadovaný assert contract:** Každý z výsledků se rovná `SensorSessionService.fallbackDurationDays`.

**Meze:** Hodnotu záložní délky případ nečte. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-22fe60e37b09b8b5"></a>
#### 2.3 Předvyplnění podle typu senzoru z průvodce

**ID:** `SYMBOL-22fe60e37b09b8b5` · **Volání `test`:** ř. 50 · **Callback:** `50–60` · **Skupina:** [`main.@group:1`](#symbol-8c4e267db4465bc7) · **Původní název:** `prefill podle sensor_type z wizardu`

**Příprava:** `presetForWizardSensorType` s `libre2`, `dexcom` a `none`.

**Požadovaný assert contract:** Výsledky jsou `libre2plus`, `dexcom_one_plus` a `null`.

**Meze:** Průvodce se nespouští; zkoušejí se jen tyto vstupy. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-66f54edb5f488480"></a>
#### 2.4 Předvyplnění přijme i konkrétní model

**ID:** `SYMBOL-66f54edb5f488480` · **Volání `test`:** ř. 62 · **Callback:** `62–76` · **Skupina:** [`main.@group:1`](#symbol-8c4e267db4465bc7) · **Původní název:** `prefill bere i KONKRÉTNÍ model (z poslední session / ze serveru)`

**Příprava:** `presetForWizardSensorType` s `dexcom_g7`, `DEXCOM_ONE_PLUS` velkými písmeny s mezerami na okrajích, prázdným textem a `nesmysl`.

**Požadovaný assert contract:** Výsledky jsou `dexcom_g7`, `dexcom_one_plus`, `null` a `null`.

**Meze:** Komentář ř. 63–65 o dřívějším pádu na záložní délku 14 dní je historie a tvrzení autora testu. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-28db441ae7a80142"></a>
#### 2.5 Dexcom nikdy nedostane délku Libre

**ID:** `SYMBOL-28db441ae7a80142` · **Volání `test`:** ř. 78 · **Callback:** `78–89` · **Skupina:** [`main.@group:1`](#symbol-8c4e267db4465bc7) · **Původní název:** `Dexcom NIKDY nedostane Libre životnost (rozdíl 4–5 dní)`

**Příprava:** Smyčka přes `dexcom`, `dexcom_one_plus`, `dexcom_g6` a `dexcom_g7`; pak `libre2plus` a `libre3`.

**Požadovaný assert contract:** Každý typ Dexcom dá `defaultDurationFor` 10; `libre2plus` dá 15 a `libre3` 14.

**Meze:** „Nikdy“ dokládají jen vyjmenované typy. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-69baf0659f49c9c9"></a>
#### 2.6 Délka nikdy není 0 ani záporná

**ID:** `SYMBOL-69baf0659f49c9c9` · **Volání `test`:** ř. 93 · **Callback:** `93–98` · **Skupina:** [`main.@group:2`](#symbol-6d260fe23ffeaaca) · **Původní název:** `nikdy 0 ani záporná (to by znamenalo konec v okamžiku nasazení)`

**Příprava:** `clampDuration` s 0 a s -3.

**Požadovaný assert contract:** Každý z výsledků se rovná `SensorSessionService.minDurationDays`.

**Meze:** Hodnotu minima případ nečte. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-934a9e0f60acf36e"></a>
#### 2.7 Horní strop a chybějící délka

**ID:** `SYMBOL-934a9e0f60acf36e` · **Volání `test`:** ř. 100 · **Callback:** `100–105` · **Skupina:** [`main.@group:2`](#symbol-6d260fe23ffeaaca) · **Původní název:** `strop a null`

**Příprava:** `clampDuration` s 9999 a s `null`.

**Požadovaný assert contract:** Výsledky se rovnají `maxDurationDays` a `fallbackDurationDays`.

**Meze:** Hodnoty konstant případ nečte. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-sluzba.md#mobilni-clen-2).

<a id="symbol-385b833caec30d3a"></a>
#### 2.8 Běžný odpočet

**ID:** `SYMBOL-385b833caec30d3a` · **Volání `test`:** ř. 109 · **Callback:** `109–118` · **Skupina:** [`main.@group:3`](#symbol-ad838f9e91e70ac4) · **Původní název:** `normální běh`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) s výchozí délkou a typem nasazená 3 dny před `now`.

**Požadovaný assert contract:** `evaluate` dá `remainingDays` 12, `overdueDays` 0, stav `SensorState.ok` a `isOverdue` `false`.

**Meze:** Zkouší se jediný čas. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-2d686039e2d45925"></a>
#### 2.9 Odpočet zaokrouhluje dolů

**ID:** `SYMBOL-2d686039e2d45925` · **Volání `test`:** ř. 120 · **Callback:** `120–126` · **Skupina:** [`main.@group:3`](#symbol-ad838f9e91e70ac4) · **Původní název:** `zaokrouhluje DOLŮ (podle toho se balí náhradní senzor)`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 3 dny a 2 h před `now`.

**Požadovaný assert contract:** `remainingDays` je 11.

**Meze:** Důvod v názvu (balení náhradního senzoru) je tvrzení autora testu. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-86bb9ecbf1a13f62"></a>
#### 2.10 Nejvýše 2 dny před koncem je stav „blíží se konec“

**ID:** `SYMBOL-86bb9ecbf1a13f62` · **Volání `test`:** ř. 128 · **Callback:** `128–135` · **Skupina:** [`main.@group:3`](#symbol-ad838f9e91e70ac4) · **Původní název:** `≤ 2 dny = „blíží se konec"`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 13 dní před `now`.

**Požadovaný assert contract:** `remainingDays` se rovná `SensorSessionService.warnDays` a stav je `SensorState.ending`.

**Meze:** Hodnotu `warnDays` případ nečte; zkouší se jediný bod. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-1b6c4f94926e3b5f"></a>
#### 2.11 V posledních hodinách je stav stále „ending“

**ID:** `SYMBOL-1b6c4f94926e3b5f` · **Volání `test`:** ř. 137 · **Callback:** `137–145` · **Skupina:** [`main.@group:3`](#symbol-ad838f9e91e70ac4) · **Původní název:** `poslední hodiny — dny 0, ale pořád „ending", ne „overdue"`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 14 dní a 20 h před `now`.

**Požadovaný assert contract:** `remainingDays` je 0, stav `SensorState.ending` a `remaining.inHours` 4.

**Meze:** Zkouší se jediný bod. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-c31a83a1e12c346a"></a>
#### 2.12 Zpětně zadaná výměna se počítá od zadaného času

**ID:** `SYMBOL-c31a83a1e12c346a` · **Volání `test`:** ř. 147 · **Callback:** `147–153` · **Skupina:** [`main.@group:3`](#symbol-ad838f9e91e70ac4) · **Původní název:** `zpětné zadání výměny se počítá od zadaného času`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) na 10 dní nasazená 1 den před `now`.

**Požadovaný assert contract:** `remainingDays` je 9.

**Meze:** Zadání výměny v UI se nespouští. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-95bfa8532345c507"></a>
#### 2.13 Senzor po konci životnosti je „overdue“ s počtem dní navíc

**ID:** `SYMBOL-95bfa8532345c507` · **Volání `test`:** ř. 157 · **Callback:** `157–167` · **Skupina:** [`main.@group:4`](#symbol-739bae04fc023657) · **Původní název:** `senzor běží déle, než měl → overdue + počet dní navíc`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) (15 dní) nasazená 18 dní před `now`.

**Požadovaný assert contract:** Stav `SensorState.overdue`, `isOverdue` `true`, `remainingDays` 0, `overdueDays` 3 a `remaining` je záporné.

**Meze:** Zkouší se jediný bod. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-1e430ad9e047e80d"></a>
#### 2.14 Hodinu po konci je stav už „overdue“

**ID:** `SYMBOL-1e430ad9e047e80d` · **Volání `test`:** ř. 169 · **Callback:** `169–176` · **Skupina:** [`main.@group:4`](#symbol-739bae04fc023657) · **Původní název:** `hodinu po expiraci už je overdue (radši dřív než později)`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 15 dní a 1 h před `now`.

**Požadovaný assert contract:** Stav `SensorState.overdue` a `overdueDays` 1.

**Meze:** Přesný okamžik konce se nezkouší. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-e450cc5dde530bac"></a>
#### 2.15 Ukazatel průběhu se po konci zastaví na 1,0

**ID:** `SYMBOL-e450cc5dde530bac` · **Volání `test`:** ř. 178 · **Callback:** `178–182` · **Skupina:** [`main.@group:4`](#symbol-739bae04fc023657) · **Původní název:** `progress ukazatel se u přetečení zastaví na 1.0 (nepřeteče graf)`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 40 dní před `now`.

**Požadovaný assert contract:** `progress(durationDays)` je 1,0.

**Meze:** Graf se nevykresluje; kontroluje se jen číslo. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-400c37d6938dc2ab"></a>
#### 2.16 Čerstvý senzor má zbývající podíl skoro plný

**ID:** `SYMBOL-400c37d6938dc2ab` · **Volání `test`:** ř. 188 · **Callback:** `188–192` · **Skupina:** [`main.@group:4.@group:1`](#symbol-3415184f384295dc) · **Původní název:** `čerstvý senzor = skoro plno`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 1 minutu před `now`.

**Požadovaný assert contract:** `remainingFraction(durationDays)` je větší než 0,99.

**Meze:** Zkouší se jediný bod. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-6270c64ac026444e"></a>
#### 2.17 V polovině životnosti zbývá zhruba polovina

**ID:** `SYMBOL-6270c64ac026444e` · **Volání `test`:** ř. 194 · **Callback:** `194–198` · **Skupina:** [`main.@group:4.@group:1`](#symbol-3415184f384295dc) · **Původní název:** `v polovině životnosti = zhruba polovina`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) s výchozí délkou nasazená 7 dní před `now`.

**Požadovaný assert contract:** `remainingFraction` je 0,5 s tolerancí 0,05.

**Meze:** Přesná polovina výchozí délky neleží na celém dni; tolerance to pokrývá. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-d770d6c1ea2caaf4"></a>
#### 2.18 Přetečený senzor má podíl 0 a nejde do záporu

**ID:** `SYMBOL-d770d6c1ea2caaf4` · **Volání `test`:** ř. 200 · **Callback:** `200–204` · **Skupina:** [`main.@group:4.@group:1`](#symbol-3415184f384295dc) · **Původní název:** `přetečený senzor = prázdno (a NEjde do záporu)`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 40 dní před `now`.

**Požadovaný assert contract:** `remainingFraction` je přesně 0,0.

**Meze:** Zkouší se jediný bod. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-e10ffcf883e3d3bf"></a>
#### 2.19 Zbývající podíl je přesný doplněk průběhu

**ID:** `SYMBOL-e10ffcf883e3d3bf` · **Volání `test`:** ř. 206 · **Callback:** `206–216` · **Skupina:** [`main.@group:4.@group:1`](#symbol-3415184f384295dc) · **Původní název:** `je to přesně doplněk progressu`

**Příprava:** Smyčka přes stáří 0, 3, 7, 13, 14 a 20 dní; relace z [`main.session`](#symbol-b00daf2d02736816) s výchozí délkou.

**Požadovaný assert contract:** Pro každé stáří je součet `remainingFraction` a `progress` 1,0 s tolerancí `1e-9`.

**Meze:** Zkoušejí se jen uvedená stáří. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-d1d08897a361d97e"></a>
#### 2.20 Odpočet nikdy nevrátí záporný počet zbývajících dní

**ID:** `SYMBOL-d1d08897a361d97e` · **Volání `test`:** ř. 219 · **Callback:** `219–227` · **Skupina:** [`main.@group:4`](#symbol-739bae04fc023657) · **Původní název:** `text stavu přiznává nejistotu místo záporného odpočtu`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) nasazená 30 dní před `now`.

**Požadovaný assert contract:** `remainingDays` je nezáporné.

**Meze:** Název mluví o textu stavu, ale případ text nečte; komentář ř. 220–221 sám uvádí, že formulaci hlídá UI. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-6de30410419e4e02"></a>
#### 2.21 Zbývá 1,5 dne: počet dní 1 a text s hodinami

**ID:** `SYMBOL-6de30410419e4e02` · **Volání `test`:** ř. 237 · **Callback:** `237–248` · **Skupina:** [`main.@group:5`](#symbol-53d0a926cf210454) · **Původní název:** `zbývá 1,5 dne → 1 den (dolů), text řekne i hodiny`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) (10 dní, `dexcom_one_plus`) nasazená 8 dní a 12 h před `now`.

**Požadovaný assert contract:** `remainingDays` 1, `remaining.inHours` 36 a český `statusText` je přesně „Senzoru zbývá 1 den a 12 h“.

**Meze:** Jiné jazyky se nezkoušejí. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-617fd12545d7d07f"></a>
#### 2.22 Zbývá 1 den a 22 h

**ID:** `SYMBOL-617fd12545d7d07f` · **Volání `test`:** ř. 250 · **Callback:** `250–259` · **Skupina:** [`main.@group:5`](#symbol-53d0a926cf210454) · **Původní název:** `zbývá 1 d 22 h — přesně ten případ z hlášení`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) (10 dní, `dexcom_one_plus`) nasazená 8 dní a 2 h před `now`.

**Požadovaný assert contract:** `remainingDays` 1, `remaining.inHours` 46 a `statusText` „Senzoru zbývá 1 den a 22 h“.

**Meze:** Že jde o případ z hlášení uživatele, uvádí jen název. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-89d493f1672afdcf"></a>
#### 2.23 Zbývá půl dne: 0 dní, text v hodinách, stav „ending“

**ID:** `SYMBOL-89d493f1672afdcf` · **Volání `test`:** ř. 261 · **Callback:** `261–270` · **Skupina:** [`main.@group:5`](#symbol-53d0a926cf210454) · **Původní název:** `zbývá 0,5 dne → 0 dní, hodiny, pořád „ending" (ne overdue)`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) (10 dní, `dexcom_one_plus`) nasazená 9 dní a 12 h před `now`.

**Požadovaný assert contract:** `remainingDays` 0, stav `SensorState.ending` a `statusText` „Senzoru zbývá 12 h“.

**Meze:** Zkouší se jediný bod. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-9c2d0b8abd49e956"></a>
#### 2.24 Přesně 2 dny bez dovětku „a 0 h“

**ID:** `SYMBOL-9c2d0b8abd49e956` · **Volání `test`:** ř. 272 · **Callback:** `272–279` · **Skupina:** [`main.@group:5`](#symbol-53d0a926cf210454) · **Původní název:** `přesně 2 dny → bez zbytečného „a 0 h"`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) na 10 dní nasazená 8 dní před `now`.

**Požadovaný assert contract:** `statusText` je „Senzoru zbývají přesně 2 dny“.

**Meze:** Počet dní se tu zvlášť nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-97421e1d923a4803"></a>
#### 2.25 Nad 3 dny stačí počet dní

**ID:** `SYMBOL-97421e1d923a4803` · **Volání `test`:** ř. 281 · **Callback:** `281–289` · **Skupina:** [`main.@group:5`](#symbol-53d0a926cf210454) · **Původní název:** `nad 3 dny stačí dny (rozhoduje se až v posledních dnech)`

**Příprava:** Relace z [`main.session`](#symbol-b00daf2d02736816) na 10 dní nasazená 2 dny a 5 h před `now`.

**Požadovaný assert contract:** `remainingDays` 7 a `statusText` „Senzoru zbývá 7 dní“.

**Meze:** Hranice 3 dnů se nezkouší přímo. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-e4382a5269889b0a"></a>
#### 2.26 Odpočet nikdy nezaokrouhluje nahoru

**ID:** `SYMBOL-e4382a5269889b0a` · **Volání `test`:** ř. 291 · **Callback:** `291–303` · **Skupina:** [`main.@group:5`](#symbol-53d0a926cf210454) · **Původní název:** `odpočet NIKDY nezaokrouhluje nahoru`

**Příprava:** Smyčka přes `h` od 1 do méně než 24; relace na 10 dní nasazená 7 dní a `24 - h` hodin před `now`.

**Požadovaný assert contract:** Pro každé `h` je `remainingDays` 2.

**Meze:** Zkoušejí se jen celé hodiny v jednom dni. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-4d47aff5f06d7f8a"></a>
#### 2.27 Konec se ukazuje i s hodinou

**ID:** `SYMBOL-4d47aff5f06d7f8a` · **Volání `test`:** ř. 307 · **Callback:** `307–323` · **Skupina:** [`main.@group:6`](#symbol-2b21b060592c80d7) · **Původní název:** `konec se ukazuje VČETNĚ HODINY (jinak se počítá podle kalendáře)`

**Příprava:** Relace na 10 dní (`dexcom_one_plus`) od 6. 8. 2026 21:30, hodnocená 14. 8. 2026 ve 23 h.

**Požadovaný assert contract:** `endsText` v české lokalizaci je „končí 16. 8. v 21:30“ a `statusText` „Senzoru zbývá 1 den a 22 h“.

**Meze:** Komentář ř. 320–321 o kartě je tvrzení autora testu; karta se nevykresluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-27f5f24d5048da81"></a>
#### 2.28 Senzor nasazený těsně před půlnocí končí také před půlnocí

**ID:** `SYMBOL-27f5f24d5048da81` · **Volání `test`:** ř. 325 · **Callback:** `325–342` · **Skupina:** [`main.@group:6`](#symbol-2b21b060592c80d7) · **Původní název:** `senzor nasazený těsně před půlnocí končí taky před půlnocí`

**Příprava:** Relace na 10 dní (`dexcom_one_plus`) od 6. 8. 2026 23:40, hodnocená 16. 8. 2026 ve 20 h.

**Požadovaný assert contract:** `endsText` je „končí 16. 8. v 23:40“, `remainingDays` 0 a `statusText` „Senzoru zbývá 3 h“.

**Meze:** Zkouší se jediný bod. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-c572115f70177199"></a>
#### 2.29 Po konci se místo záporného odpočtu ukáže přesný konec

**ID:** `SYMBOL-c572115f70177199` · **Volání `test`:** ř. 344 · **Callback:** `345–362` · **Skupina:** [`main.@group:6`](#symbol-2b21b060592c80d7) · **Původní název:** `přetečení: místo záporného odpočtu přesný konec + přiznaná nejistota`

**Příprava:** Relace na 10 dní (`dexcom_one_plus`) od 1. 8. 2026 7:05, hodnocená 14. 8. 2026 ve 12 h.

**Požadovaný assert contract:** `isOverdue` `true`, `endsText` „životnost skončila 11. 8. v 07:05“ a `statusText` obsahuje `vypršela` a neobsahuje `zbývá`.

**Meze:** Celé znění `statusText` se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-7cb3b3d1d2eb95d1"></a>
#### 2.30 Konec je start plus N × 24 h

**ID:** `SYMBOL-7cb3b3d1d2eb95d1` · **Volání `test`:** ř. 366 · **Callback:** `366–376` · **Skupina:** [`main.@group:7`](#symbol-f4040ad4a5c3beca) · **Původní název:** `konec = start + N × 24 h (ne kalendářní přičtení dnů)`

**Příprava:** Relace na 10 dní (`dexcom_one_plus`) od 20. 10. 2026 0:30, hodnocená v okamžiku startu.

**Požadovaný assert contract:** Rozdíl `endsAt` a startu je přesně 10 dní a 240 h.

**Meze:** Komentář ř. 367–368 o podzimním přechodu je zdůvodnění autora testu. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-71dc143d3c2bdbad"></a>
#### 2.31 Přes přechod letního času se konec liší od kalendářního přičtení

**ID:** `SYMBOL-71dc143d3c2bdbad` · **Volání `test`:** ř. 378 · **Callback:** `379–402` · **Skupina:** [`main.@group:7`](#symbol-f4040ad4a5c3beca) · **Původní název:** `přes přechod letního času se konec ROZEJDE s „+10 dní v kalendáři"`

**Příprava:** Stejná relace a čas jako v případu 2.30; kalendářní přičtení `naiveCalendarAdd` je stejná hodina o 10 dní později.

**Požadovaný assert contract:** `remaining` je 10 dní. Liší-li se posun pásma konce od startu, `endsAt` se nerovná kalendářnímu přičtení; jinak se mu rovná.

**Meze:** Kterou větev test projde, závisí na časové zóně prostředí běhu, kterou test nenastavuje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-sluzba.md#mobilni-clen-1).

<a id="symbol-19da878c18f34e80"></a>
#### 2.32 `toJson` a `fromJson` zachovají všechna pole

**ID:** `SYMBOL-19da878c18f34e80` · **Volání `test`:** ř. 406 · **Callback:** `406–425` · **Skupina:** [`main.@group:8`](#symbol-4765559eed888245) · **Původní název:** `toJson → fromJson zachová všechna pole`

**Příprava:** Relace `abc` od 30. 7. 2026 8:12 na 15 dní, `libre2plus`, zdroj `auto_llu`, sériové číslo `SN-1` a `supplyDeducted` `true`.

**Požadovaný assert contract:** Po `SensorSession.fromJson(s.toJson())` je výsledek ne-`null` a `id`, start, délka, typ, zdroj, sériové číslo i `supplyDeducted` se shodují.

**Meze:** `endedAt` se v tomto případu nezkouší. Vazba: případ ověřuje převod relace do JSON nebo do serverového tvaru a zpět; nejde o výpočet životnosti.

<a id="symbol-bbdec006af688673"></a>
#### 2.33 Poškozený JSON vrátí prázdný seznam

**ID:** `SYMBOL-bbdec006af688673` · **Volání `test`:** ř. 427 · **Callback:** `427–431` · **Skupina:** [`main.@group:8`](#symbol-4765559eed888245) · **Původní název:** `poškozený JSON nikdy neshodí appku`

**Příprava:** `decodeList` s rozbitým textem, s `null` a s `[]`.

**Požadovaný assert contract:** Výsledek je pokaždé prázdný.

**Meze:** Že to „nikdy neshodí appku“, dokládají jen tyto vstupy. Vazba: případ ověřuje převod relace do JSON nebo do serverového tvaru a zpět; nejde o výpočet životnosti.

<a id="symbol-05163217de9ee55e"></a>
#### 2.34 Řádek bez `id` se zahodí, zbytek přežije

**ID:** `SYMBOL-05163217de9ee55e` · **Volání `test`:** ř. 433 · **Callback:** `433–441` · **Skupina:** [`main.@group:8`](#symbol-4765559eed888245) · **Původní název:** `řádek bez id / bez času se zahodí, zbytek přežije`

**Příprava:** JSON seznam: první řádek s prázdným `id`, druhý s `id` `ok`.

**Požadovaný assert contract:** `decodeList` vrátí 1 relaci s `id` `ok`.

**Meze:** Řádek bez času, zmíněný v názvu, tento případ nezkouší. Vazba: případ ověřuje převod relace do JSON nebo do serverového tvaru a zpět; nejde o výpočet životnosti.

<a id="symbol-42b81db655c87d40"></a>
#### 2.35 `toWire` posílá časy v UTC a klíče ve snake_case

**ID:** `SYMBOL-42b81db655c87d40` · **Volání `test`:** ř. 445 · **Callback:** `445–462` · **Skupina:** [`main.@group:9`](#symbol-345d64376ccb7f52) · **Původní název:** `toWire posílá časy v UTC a snake_case klíče`

**Příprava:** Relace `abc` od 30. 7. 2026 8:12 na 15 dní, `libre3`.

**Požadovaný assert contract:** Serverový tvar má `client_session_id` `abc`, `expected_duration_days` 15, `sensor_type` `libre3`, `source` `manual`; `started_at` končí `Z` a po převodu do místního času se rovná startu.

**Meze:** Ostatní klíče serverového tvaru se nekontrolují. Vazba: případ ověřuje převod relace do JSON nebo do serverového tvaru a zpět; nejde o výpočet životnosti.

<a id="symbol-831da71de7ace719"></a>
#### 2.36 `fromWire` je inverzní k `toWire`

**ID:** `SYMBOL-831da71de7ace719` · **Volání `test`:** ř. 464 · **Callback:** `464–482` · **Skupina:** [`main.@group:9`](#symbol-345d64376ccb7f52) · **Původní název:** `fromWire je inverzní (round-trip přes server)`

**Příprava:** Relace `abc` od 30. 7. 2026 8:12 na 10 dní, `dexcom_one_plus`, `auto_llu`, `SN-9`, `supplyDeducted` `true`.

**Požadovaný assert contract:** Po `fromWire(toWire(s))` je výsledek ne-`null` a `id`, start, délka 10, zdroj `auto_llu`, sériové číslo `SN-9` a `supplyDeducted` `true` se shodují.

**Meze:** Typ senzoru se po zpětném převodu nekontroluje. Vazba: případ ověřuje převod relace do JSON nebo do serverového tvaru a zpět; nejde o výpočet životnosti.

<a id="symbol-412cddabbd40a9d5"></a>
#### 2.37 `fromWire` zahodí řádek bez `id` nebo s nečitelným časem

**ID:** `SYMBOL-412cddabbd40a9d5` · **Volání `test`:** ř. 484 · **Callback:** `484–499` · **Skupina:** [`main.@group:9`](#symbol-345d64376ccb7f52) · **Původní název:** `fromWire zahodí řádek bez id nebo s nečitelným časem`

**Příprava:** Serverový tvar s prázdným `client_session_id` a platným časem; druhý s `id` `x` a časem `nesmysl`.

**Požadovaný assert contract:** Každý z převodů vrátí `null`.

**Meze:** Chybějící délka nebo jiné klíče se nezkoušejí. Vazba: případ ověřuje převod relace do JSON nebo do serverového tvaru a zpět; nejde o výpočet životnosti.

<a id="symbol-e502ff6ca90dcfde"></a>
#### 2.38 Neznámý zdroj ze serveru se převede na `manual`

**ID:** `SYMBOL-e502ff6ca90dcfde` · **Volání `test`:** ř. 501 · **Callback:** `501–509` · **Skupina:** [`main.@group:9`](#symbol-345d64376ccb7f52) · **Původní název:** `neznámý source ze serveru se normalizuje na manual`

**Příprava:** Serverový tvar s `id` `x`, platným časem, délkou 15 a zdrojem `z_budoucnosti`.

**Požadovaný assert contract:** `source` výsledku je `manual`.

**Meze:** Zkouší se jediná neznámá hodnota. Vazba: případ ověřuje převod relace do JSON nebo do serverového tvaru a zpět; nejde o výpočet životnosti.

### Vlastní pomocné definice a registrace

<a id="symbol-936f72bfa0c2c3af"></a>
#### `main`

**ID:** `SYMBOL-936f72bfa0c2c3af` · **Umístění:** `9–511` · **Role:** registrační kořen

Doc komentář na ř. 9–14, deklarace na ř. 15. Registrační kořen: deklaruje pevný čas `now`. Lokální `void main()` registruje 9 skupin a definuje lokální funkci [`main.session`](#symbol-b00daf2d02736816); volajícím je testovací framework.

<a id="symbol-b00daf2d02736816"></a>
#### `main.session`

**ID:** `SYMBOL-b00daf2d02736816` · **Umístění:** `18–30` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-936f72bfa0c2c3af)

Lokální funkce `main`: vytvoří `SensorSession` s `id` `test-id`, zadaným startem, délkou (výchozí 15 dní), typem (výchozí `libre2plus`) a volitelným `endedAt`. Podle výskytu jména ve zdroji ho používá 24 z 38 případů modulu (č. 2.8, 2.9, 2.10, 2.11, 2.12, 2.13, 2.14, 2.15, 2.16, 2.17, 2.18, 2.19, 2.20, 2.21, 2.22, 2.23, 2.24, 2.25, 2.26, 2.27, 2.28, 2.29, 2.30, 2.31).

<a id="symbol-8c4e267db4465bc7"></a>
#### `main.@group:1`

**ID:** `SYMBOL-8c4e267db4465bc7` · **Volání:** ř. 32 · **Umístění:** `32–90` · **Role:** registrační kořen

Skupina `výchozí délky (návrh §4)` registruje 5 případů (č. 2.1, 2.2, 2.3, 2.4, 2.5).

<a id="symbol-6d260fe23ffeaaca"></a>
#### `main.@group:2`

**ID:** `SYMBOL-6d260fe23ffeaaca` · **Volání:** ř. 92 · **Umístění:** `92–106` · **Role:** registrační kořen

Skupina `clamp délky` registruje 2 případy (č. 2.6, 2.7).

<a id="symbol-ad838f9e91e70ac4"></a>
#### `main.@group:3`

**ID:** `SYMBOL-ad838f9e91e70ac4` · **Volání:** ř. 108 · **Umístění:** `108–154` · **Role:** registrační kořen

Skupina `odpočet` registruje 5 případů (č. 2.8, 2.9, 2.10, 2.11, 2.12).

<a id="symbol-739bae04fc023657"></a>
#### `main.@group:4`

**ID:** `SYMBOL-739bae04fc023657` · **Volání:** ř. 156 · **Umístění:** `156–228` · **Role:** registrační kořen

Skupina `PŘETEČENÍ — stav nesmí zmizet` registruje 4 případy (č. 2.13, 2.14, 2.15, 2.20) a vnořenou skupinu [`main.@group:4.@group:1`](#symbol-3415184f384295dc).

<a id="symbol-3415184f384295dc"></a>
#### `main.@group:4.@group:1`

**ID:** `SYMBOL-3415184f384295dc` · **Volání:** ř. 187 · **Umístění:** `187–217` · **Role:** registrační kořen

Skupina `remainingFraction — ukazatel UBÝVÁ` registruje 4 případy (č. 2.16, 2.17, 2.18, 2.19). Komentář před skupinou (ř. 184–186) popisuje změnu směru ukazatele; to je historie a tvrzení autora testu.

<a id="symbol-53d0a926cf210454"></a>
#### `main.@group:5`

**ID:** `SYMBOL-53d0a926cf210454` · **Volání:** ř. 236 · **Umístění:** `236–304` · **Role:** registrační kořen

Skupina `rozdíl o den — hraniční případy odpočtu` registruje 6 případů (č. 2.21, 2.22, 2.23, 2.24, 2.25, 2.26). Komentář před skupinou (ř. 230–235) popisuje hlášení rozdílu o den a co skupina hlídá.

<a id="symbol-2b21b060592c80d7"></a>
#### `main.@group:6`

**ID:** `SYMBOL-2b21b060592c80d7` · **Volání:** ř. 306 · **Umístění:** `306–363` · **Role:** registrační kořen

Skupina `rozdíl o den — text konce životnosti` registruje 3 případy (č. 2.27, 2.28, 2.29).

<a id="symbol-f4040ad4a5c3beca"></a>
#### `main.@group:7`

**ID:** `SYMBOL-f4040ad4a5c3beca` · **Volání:** ř. 365 · **Umístění:** `365–403` · **Role:** registrační kořen

Skupina `letní čas / absolutní běh` registruje 2 případy (č. 2.30, 2.31).

<a id="symbol-4765559eed888245"></a>
#### `main.@group:8`

**ID:** `SYMBOL-4765559eed888245` · **Volání:** ř. 405 · **Umístění:** `405–442` · **Role:** registrační kořen

Skupina `(de)serializace` registruje 3 případy (č. 2.32, 2.33, 2.34).

<a id="symbol-345d64376ccb7f52"></a>
#### `main.@group:9`

**ID:** `SYMBOL-345d64376ccb7f52` · **Volání:** ř. 444 · **Umístění:** `444–510` · **Role:** registrační kořen

Skupina `sync (wire formát)` registruje 4 případy (č. 2.35, 2.36, 2.37, 2.38).

## Modul 3: `t2a_prehled_rozvrzeni_2026_09_30_test.dart`

**Zdroj:** `mobile/test/core/services/t2a_prehled_rozvrzeni_2026_09_30_test.dart`

Případy volají [`DashboardLayout`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-4e8c0e83a1443bb8), [`DashboardCardIds`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-72283da9895b17c8), [`DashboardLayoutStore`](../mobile/prehled-rozlozeni-model-a-uloziste.md#symbol-77039100be1ef907) a `GarminMetricKeys`; úložiště rozvržení je atrapa [`PametovyBackend`](#symbol-621c758f37c565e2). Skupina přepnutí účtu volá skutečný [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) nad trezorem v paměti [`_TrezorVPameti`](#symbol-f1387eae5d6903bb) a bránou oznámení [`_Brana`](#symbol-c4608c8a0321ccbf) a čte konstanty `PrefKeys`, `AccentStore`, `UserSettingsService` a `PenUnknownDoseStore`. Hlavičkový doc komentář souboru (ř. 1–17, připojený k `library;`) popisuje úkol T2-A, uvádí, že testy dnes spadnou, a mapuje mutace na čísla testů; věta „Dnes spadne“ je historická poznámka.

### Dohledatelné test cases

<a id="symbol-c285a5f6f1b5db2b"></a>
#### 3.1 Výchozí pořadí karet odpovídá dosavadnímu a nic není skryté

**ID:** `SYMBOL-c285a5f6f1b5db2b` · **Volání `test`:** ř. 118 · **Callback:** `118–146` · **Skupina:** [`main.@group:1`](#symbol-f8bc5332cb4150de) · **Původní název:** `1) ⭐ výchozí pořadí = DNEŠNÍ pořadí karet, nic skryté`

**Příprava:** Statické `DashboardLayout.defaults`; `DashboardLayout.decode` s `null`, s rozbitým textem a s JSON polem `[1,2]`.

**Požadovaný assert contract:** Pořadí je přesně `iob`, `cartridge`, `sensor`, `supplies`, `garmin`, `oura`, `morning_strain`, `tir`, `appointment`, `recent`; množina skrytých je prázdná, `isDefault` je `true` a `renderOf` každé karty vrátí `DashboardCardRender.normal`. Každé z těchto dekódování vrátí `DashboardLayout.defaults`.

**Meze:** Že jde o pořadí z `dashboard_page.dart` před T2-A, uvádí jen komentář ř. 119–121; obrazovku případ nečte. Vazba: [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize), [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render).

<a id="symbol-b4f1cee5f9e74da0"></a>
#### 3.2 Pevné karty nahoře nejdou skrýt ani přesunout

**ID:** `SYMBOL-b4f1cee5f9e74da0` · **Volání `test`:** ř. 148 · **Callback:** `148–167` · **Skupina:** [`main.@group:1`](#symbol-f8bc5332cb4150de) · **Původní název:** `2) ⛔ pevné karty (glykémie, hypo, pruh, nemoc) nejdou skrýt`

**Příprava:** `DashboardCardIds.fixedTop`; pro každou pevnou kartu `canHide` a `setHidden(hide: true)` nad výchozím rozvržením. Pak dekódování JSON, který pevné karty přesouvá a skrývá.

**Požadovaný assert contract:** `fixedTop` je přesně `cgm`, `app_not_running`, `rescue`, `sick_day`; `canHide` každé vrátí `false`, po `setHidden` je množina skrytých prázdná a výchozí pořadí kartu neobsahuje. Dekódované rozvržení nemá nic skrytého a jeho pořadí neobsahuje `cgm`.

**Meze:** Vykreslení pevných karet na přehledu se nezkouší. Vazba: [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render), [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize).

<a id="symbol-307a62e762401d43"></a>
#### 3.3 Neznámé ID se ignoruje a chybějící známé se doplní

**ID:** `SYMBOL-307a62e762401d43` · **Volání `test`:** ř. 169 · **Callback:** `169–186` · **Skupina:** [`main.@group:1`](#symbol-f8bc5332cb4150de) · **Původní název:** `3) neznámé ID se ignoruje, chybějící známé se doplní (DK11)`

**Příprava:** JSON starší verze bez `supplies`, s neznámým `foo` a s duplicitním `iob`; skryté `foo` a `oura`.

**Požadovaný assert contract:** Pořadí neobsahuje `foo`, nemá duplicity a má délku `DashboardCardIds.defaultOrder`; `supplies` stojí hned za `sensor`, první zůstane `tir` a množina skrytých je přesně `{oura}`.

**Meze:** Hlavička souboru přiřazuje tomuto testu mutaci `fromJson`; případ volá `DashboardLayout.decode` a vztah k `fromJson` se zde nečetl. Vazba: [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize).

<a id="symbol-1430223442e62cde"></a>
#### 3.4 Přesun karty má sémantiku `ReorderableListView.onReorder`

**ID:** `SYMBOL-1430223442e62cde` · **Volání `test`:** ř. 188 · **Callback:** `188–199` · **Skupina:** [`main.@group:1`](#symbol-f8bc5332cb4150de) · **Původní název:** `4) přesun má sémantiku ReorderableListView.onReorder`

**Příprava:** Výchozí rozvržení; `move(4, 0)`, pak `move(1, délka pořadí)`.

**Požadovaný assert contract:** Po prvním přesunu jsou první 2 karty `garmin`, `iob`; po druhém je poslední `iob`, délka pořadí se nezmění a `decode(encode())` vrátí stejné rozvržení.

**Meze:** Widget `ReorderableListView` se nespouští; sémantiku indexů dokládají jen tyto 2 přesuny. Vazba: [CALC-DASH-LAYOUT-MOVE](../../technika/prehled-rozlozeni.md#calc-dash-layout-move), [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize).

<a id="symbol-48d7abf2c530b81f"></a>
#### 3.5 Skrytá karta s možným varováním se ukáže jen při varování, jiná vůbec

**ID:** `SYMBOL-48d7abf2c530b81f` · **Volání `test`:** ř. 201 · **Callback:** `202–225` · **Skupina:** [`main.@group:1`](#symbol-f8bc5332cb4150de) · **Původní název:** `5) O2b A: skrytá karta s varováním ⇒ onlyWhenWarning, jiná ⇒ none`

**Příprava:** Výchozí rozvržení se `setHidden(hide: true)` pro každou kartu z `defaultOrder`; pak `setHidden(tir, hide: false)`.

**Požadovaný assert contract:** `hiddenCount` je délka `defaultOrder`; `renderOf` vrátí `onlyWhenWarning` pro `iob`, `cartridge`, `sensor`, `supplies` a `none` pro `garmin`, `oura`, `morning_strain`, `tir`, `appointment`, `recent`. Po zobrazení `tir` je jeho `renderOf` `normal` a `hiddenCount` o 1 menší.

**Meze:** Kdy karta varuje, se tu nezkouší; jde jen o režim vykreslení skryté karty. Vazba: [CALC-DASH-LAYOUT-RENDER](../../technika/prehled-rozlozeni.md#calc-dash-layout-render).

<a id="symbol-b395ac45b003785d"></a>
#### 3.6 Uložené rozvržení a sloty Garmin přežijí restart

**ID:** `SYMBOL-b395ac45b003785d` · **Volání `test`:** ř. 229 · **Callback:** `229–256` · **Skupina:** [`main.@group:2`](#symbol-2d7c22f697a9cecb) · **Původní název:** `6) uložit ⇒ nová instance (restart) načte totéž`

**Příprava:** Atrapa [`PametovyBackend`](#symbol-621c758f37c565e2); úložiště `a` nad ní po `ensureLoaded` uloží rozvržení po `move(4, 0)` a skrytí `oura` a sloty `resting_heart_rate`, `body_battery`, `floors`, `steps`. Nové úložiště `b` nad stejnou atrapou zavolá `ensureLoaded`.

**Požadovaný assert contract:** Před uložením má `a` výchozí rozvržení a `GarminMetricKeys.defaultSlots`; `b` načte přesně uložené rozvržení i sloty.

**Meze:** „Restart“ představuje nová instance nad stejnou atrapou; skutečné úložiště zařízení se nepoužívá. Vazba: [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize), [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots).

<a id="symbol-2a51071c8a028894"></a>
#### 3.7 Obnovení výchozího stavu a vynulování paměti

**ID:** `SYMBOL-2a51071c8a028894` · **Volání `test`:** ř. 258 · **Callback:** `258–273` · **Skupina:** [`main.@group:2`](#symbol-2d7c22f697a9cecb) · **Původní název:** `7) obnovit výchozí + úklid paměti při přepnutí účtu`

**Příprava:** Úložiště nad [`PametovyBackend`](#symbol-621c758f37c565e2) uloží výchozí rozvržení se skrytým `tir`; pak `resetInMemory`, `ensureLoaded` a `resetToDefaults`.

**Požadovaný assert contract:** Po `resetInMemory` je v paměti výchozí rozvržení, po `ensureLoaded` je `tir` znovu skryté, po `resetToDefaults` je výchozí rozvržení v paměti i v atrapě a sloty v atrapě se dekódují na výchozí.

**Meze:** Název zmiňuje úklid při přepnutí účtu, ale případ volá jen `resetInMemory`; samotný úklid přepnutí účtu zkouší případ 3.9. Vazba: [CALC-DASH-LAYOUT-NORMALIZE](../../technika/prehled-rozlozeni.md#calc-dash-layout-normalize), [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots).

<a id="symbol-9bd8f73ff88f9f8b"></a>
#### 3.8 Výchozí sloty Garmin a oprava nesmyslných hodnot

**ID:** `SYMBOL-9bd8f73ff88f9f8b` · **Volání `test`:** ř. 275 · **Callback:** `275–291` · **Skupina:** [`main.@group:2`](#symbol-2d7c22f697a9cecb) · **Původní název:** `8) Garmin sloty: výchozí = dnešní 4, nesmysl ⇒ výchozí slotu`

**Příprava:** Konstanty `GarminMetricKeys`; `decodeGarminSlots` s polem `spo2`, `xyz`, `7` a s textem, který není JSON.

**Požadovaný assert contract:** `defaultSlots` jsou `heart_rate`, `body_battery`, `stress`, `steps`; `GarminMetricKeys.all` má délku 11. První dekódování dá `spo2`, `body_battery`, `stress`, `steps`, druhé výchozí sloty.

**Meze:** Jiné délky vstupního pole případ nezkouší. Vazba: [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots).

<a id="symbol-ada37ae7644d7b2b"></a>
#### 3.9 Přepnutí účtu smaže rozvržení a dávky bez velikosti, akcent zůstane

**ID:** `SYMBOL-ada37ae7644d7b2b` · **Volání `test`:** ř. 318 · **Callback:** `319–344` · **Skupina:** [`main.@group:3`](#symbol-f383099f1219f9d7) · **Původní název:** `9) rozvržení + dávky „bez velikosti" pryč, akcent (vzhled) zůstává`

**Příprava:** Globální `DashboardLayoutStore.instance` přepnuté na novou atrapu [`PametovyBackend`](#symbol-621c758f37c565e2) uloží rozvržení se skrytým `iob`; pak `smazOsobniNastaveni` s trezorem a bránou ze `setUp`.

**Požadovaný assert contract:** V trezoru chybí klíč rozvržení, klíč slotů Garmin i `PenUnknownDoseStore.storageKey`; rozvržení v paměti je výchozí a předvolba akcentu má dál hodnotu `teal`.

**Meze:** Důvody v textech asercí (dávky pera účtu A, paměť přehledu) jsou tvrzení autora testu. Ostatní klíče úklidu se tu nekontrolují. Vazba: úklid klíčů při přepnutí účtu nemá CALC kartu; případ ověřuje, co úklid smaže a co ponechá, ne výpočet nad glykémií.

<a id="symbol-e11306305a6bcffe"></a>
#### 3.10 Klíč akcentu patří mezi klíče zařízení

**ID:** `SYMBOL-e11306305a6bcffe` · **Volání `test`:** ř. 346 · **Callback:** `346–361` · **Skupina:** [`main.@group:3`](#symbol-f383099f1219f9d7) · **Původní název:** `10) klíč akcentu = AccentStore.prefKey a je zařazený (zařízení)`

**Příprava:** Konstanty `PrefKeys.appAccentColor`, `AccentStore.prefKey` a seznamy [`AccountSwitchCleanup`](../mobile/uklid-uctu.md#symbol-327889e982dbf565).

**Požadovaný assert contract:** `appAccentColor` se rovná `AccentStore.prefKey`; `prefsZarizeni` obsahuje `app_accent_color`, `prefsOsobni` ho neobsahuje a `trezorOsobni` obsahuje `pen_unknown_doses`, `dashboard_layout_v1` a `dashboard_garmin_slots_v1`.

**Meze:** Jde o kontrolu obsahu seznamů; úklid se tu nespouští. Vazba: úklid klíčů při přepnutí účtu nemá CALC kartu; případ ověřuje obsah seznamů klíčů úklidu, ne výpočet nad glykémií.

### Vlastní pomocné definice a registrace

<a id="symbol-621c758f37c565e2"></a>
#### `PametovyBackend`

**ID:** `SYMBOL-621c758f37c565e2` · **Umístění:** `35–58` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 35, deklarace na ř. 36. Atrapa `DashboardLayoutBackend` v paměti: pole `layout`, `slots` a počítadlo zápisů `zapisu`; nová instance úložiště nad stejnou atrapou představuje restart. Podle výskytu jména ve zdroji ho používají 3 z 10 případů modulu (č. 3.6, 3.7, 3.9).

<a id="symbol-92fed420416800f5"></a>
#### `PametovyBackend.readLayout`

**ID:** `SYMBOL-92fed420416800f5` · **Umístění:** `41–42` · **Role:** člen třídy

Vrátí uložený text rozvržení `layout`.

<a id="symbol-b1e8001b5283c68e"></a>
#### `PametovyBackend.writeLayout`

**ID:** `SYMBOL-b1e8001b5283c68e` · **Umístění:** `44–48` · **Role:** člen třídy

Uloží text rozvržení a zvýší `zapisu`.

<a id="symbol-5eb753f0027502bf"></a>
#### `PametovyBackend.readGarminSlots`

**ID:** `SYMBOL-5eb753f0027502bf` · **Umístění:** `50–51` · **Role:** člen třídy

Vrátí uložený text slotů `slots`.

<a id="symbol-149e655e17eea54c"></a>
#### `PametovyBackend.writeGarminSlots`

**ID:** `SYMBOL-149e655e17eea54c` · **Umístění:** `53–57` · **Role:** člen třídy

Uloží text slotů a zvýší `zapisu`.

<a id="symbol-f1387eae5d6903bb"></a>
#### `_TrezorVPameti`

**ID:** `SYMBOL-f1387eae5d6903bb` · **Umístění:** `60–90` · **Role:** atrapa nebo třída na oko

Trezor v paměti implementující `FlutterSecureStorage` s mapou `data`; ostatní členy předává `noSuchMethod`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-f383099f1219f9d7), [`main.@group:3.@setUp:1`](#symbol-bf7dee5188dbe139).

<a id="symbol-a83e1d8bae821670"></a>
#### `_TrezorVPameti.read`

**ID:** `SYMBOL-a83e1d8bae821670` · **Umístění:** `63–73` · **Role:** člen třídy

Vrátí hodnotu z `data` podle klíče; volby platforem ignoruje.

<a id="symbol-6339a2105499f024"></a>
#### `_TrezorVPameti.delete`

**ID:** `SYMBOL-6339a2105499f024` · **Umístění:** `75–86` · **Role:** člen třídy

Odebere klíč z `data`.

<a id="symbol-afd0ca24ee6a92a4"></a>
#### `_TrezorVPameti.noSuchMethod`

**ID:** `SYMBOL-afd0ca24ee6a92a4` · **Umístění:** `88–89` · **Role:** člen třídy

Předá neimplementovaný člen nadřazenému `noSuchMethod`, který vyhodí chybu.

<a id="symbol-c4608c8a0321ccbf"></a>
#### `_Brana`

**ID:** `SYMBOL-c4608c8a0321ccbf` · **Umístění:** `92–112` · **Role:** atrapa nebo třída na oko

Atrapa `NotificationGateway`, která nic neukazuje ani neplánuje. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-f383099f1219f9d7), [`main.@group:3.@setUp:1`](#symbol-bf7dee5188dbe139).

<a id="symbol-8b4db8cb5cd8b611"></a>
#### `_Brana.cancel`

**ID:** `SYMBOL-8b4db8cb5cd8b611` · **Umístění:** `93–94` · **Role:** člen třídy

Nic nedělá.

<a id="symbol-7ac473d8564c139e"></a>
#### `_Brana.show`

**ID:** `SYMBOL-7ac473d8564c139e` · **Umístění:** `96–97` · **Role:** člen třídy

Nic nedělá.

<a id="symbol-545e7a92f51b4ee1"></a>
#### `_Brana.scheduleExact`

**ID:** `SYMBOL-545e7a92f51b4ee1` · **Umístění:** `99–105` · **Role:** člen třídy

Vrátí `false` (budík se nenaplánoval).

<a id="symbol-2e8d8eb94c28824a"></a>
#### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-2e8d8eb94c28824a` · **Umístění:** `107–108` · **Role:** člen třídy

Vrátí prázdnou množinu.

<a id="symbol-c18ca3ef0798994e"></a>
#### `_Brana.noSuchMethod`

**ID:** `SYMBOL-c18ca3ef0798994e` · **Umístění:** `110–111` · **Role:** člen třídy

Předá neimplementovaný člen nadřazenému `noSuchMethod`.

<a id="symbol-21dceb77431c420c"></a>
#### `main`

**ID:** `SYMBOL-21dceb77431c420c` · **Umístění:** `114–363` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-f8bc5332cb4150de"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f8bc5332cb4150de` · **Volání:** ř. 117 · **Umístění:** `117–226` · **Role:** registrační kořen

Skupina `DashboardLayout — výchozí stav a pravidla O2 A` registruje 5 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5).

<a id="symbol-2d7c22f697a9cecb"></a>
#### `main.@group:2`

**ID:** `SYMBOL-2d7c22f697a9cecb` · **Volání:** ř. 228 · **Umístění:** `228–292` · **Role:** registrační kořen

Skupina `DashboardLayoutStore — uložení přežije restart` registruje 3 případy (č. 3.6, 3.7, 3.8).

<a id="symbol-f383099f1219f9d7"></a>
#### `main.@group:3`

**ID:** `SYMBOL-f383099f1219f9d7` · **Volání:** ř. 294 · **Umístění:** `294–362` · **Role:** registrační kořen

Skupina `přepnutí účtu (AccountSwitchCleanup)` registruje `setUp`, `tearDown` a 2 případy (č. 3.9, 3.10). Deklaruje trezor [`_TrezorVPameti`](#symbol-f1387eae5d6903bb) a bránu [`_Brana`](#symbol-c4608c8a0321ccbf) pro případy.

<a id="symbol-bf7dee5188dbe139"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-bf7dee5188dbe139` · **Volání:** ř. 298 · **Umístění:** `298–310` · **Role:** registrační kořen

Před každým případem skupiny nastaví mockované předvolby s akcentem `teal`, naplní trezor klíčem rozvržení, slotů Garmin a dávek bez velikosti, založí bránu a nastaví ji jako `PizzaEffectReminderService.gatewayOverride`.

<a id="symbol-ec0afc0a87aa7296"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-ec0afc0a87aa7296` · **Volání:** ř. 312 · **Umístění:** `312–316` · **Role:** registrační kořen

Po každém případu skupiny zruší náhradu brány pizza připomínek, vrátí `DashboardLayoutStore.instance` k výchozímu úložišti a resetuje `GetIt`.

## Modul 4: `telemetrie_karantena_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/core/services/telemetrie_karantena_2026_09_2x_test.dart`

Případy ověřují [`CrashReporter`](../mobile/hlaseni-padu.md#symbol-f2c85868271a9883) a [`ErrorTelemetry`](../mobile/telemetrie-chyb.md#symbol-9a4dabfe2d5c12c8) s atrapou HTTP `MockClient`, [`KarantenaDb`](../mobile/databazova-karantena.md#symbol-e3a3ef2e95457c39) a [`AccountSwitchCleanup`](../mobile/uklid-uctu.md#symbol-327889e982dbf565) nad dočasnými adresáři systému a souhlas přes atrapu [`_Souhlas`](#symbol-8d33fc45321c7382). Předvolby jsou mockované; nic neodchází do sítě. Konstanta `_ted` (ř. 108–109, 26. 9. 2026 ve 12 h UTC) nemá vlastní identitu a slouží karanténě jako pevný čas. Případy 4.16 a 4.17 čtou zdrojové soubory aplikace jako text relativně k pracovnímu adresáři `mobile` přes [`_bezKomentaru`](#symbol-e556e17fb267b40f). Hlavičkový komentář souboru (ř. 1–17) jmenuje nálezy M44, M58, M56, M59 a V4-6 a uvádí, že u každého testu je napsáno, proč by dříve spadl; takovou poznámku ale nemají případy 4.2–4.5, 4.7, 4.10, 4.12, 4.14 a 4.15. Hlavička tu kódu odporuje; platí kód (FIND-D3-1940). Obsah poznámek „Dnes by spadl“ je historie.

### Dohledatelné test cases

<a id="symbol-ee417d120cfcabd8"></a>
#### 4.1 Nové hlášení pádu vzniklé během odesílání fronty ve frontě zůstane, odeslané zmizí

**ID:** `SYMBOL-ee417d120cfcabd8` · **Volání `test`:** ř. 121 · **Callback:** `123–171` · **Skupina:** [`main.@group:1`](#symbol-8c3122227aeb42c1) · **Původní název:** `⭐ během odesílání starého hlášení spadne appka znovu ⇒ nové hlášení ve frontě ZŮSTANE, odeslané zmizí`

**Příprava:** Fronta `crash_report_queue` se starým hlášením `STARY PAD`; `CrashReporter` se souhlasem z [`_Souhlas`](#symbol-8d33fc45321c7382), bez tokenu z [`main.@group:1.@test:1.@accessToken:1`](#symbol-75cca036320b7c60) a s atrapou HTTP [`main.@group:1.@test:1.@MockClient:1`](#symbol-ce8e0389e184a961), která první požadavek podrží do dokončení `drz` a další odmítne kódem 503. Během podrženého `flushQueue` se zavolá `recordError` s chybou `NOVY PAD`, pak se odeslání pustí.

**Požadovaný assert contract:** Po doběhnutí má fronta právě 1 položku; ta obsahuje `NOVY PAD` a neobsahuje `STARY PAD`.

**Meze:** Souběh se modeluje jen podrženou atrapou HTTP; komentář ř. 124–126 o dřívějším přepsání fronty je historie. Vazba: fronta hlášení pádů nemá CALC kartu; případ ověřuje obsah fronty v předvolbách po odeslání přes atrapu HTTP.

<a id="symbol-5f2634f6f79d6249"></a>
#### 4.2 Odeslaná fronta se vyprázdní a klíč zmizí

**ID:** `SYMBOL-5f2634f6f79d6249` · **Volání `test`:** ř. 173 · **Callback:** `173–188` · **Skupina:** [`main.@group:1`](#symbol-8c3122227aeb42c1) · **Původní název:** `odeslaná fronta se vyprázdní (klíč zmizí)`

**Příprava:** Fronta s platnou položkou a s poškozeným textem; atrapa [`main.@group:1.@test:2.@MockClient:1`](#symbol-3636dcf03ab2c4c0) odpoví 200, souhlas udělený, bez tokenu.

**Požadovaný assert contract:** Po `flushQueue` vrátí `getStringList(crash_report_queue)` `null`.

**Meze:** Co se stalo s poškozenou položkou, se zvlášť nekontroluje; zmizí celý klíč. Vazba: fronta hlášení pádů nemá CALC kartu; případ ověřuje obsah fronty v předvolbách po odeslání přes atrapu HTTP.

<a id="symbol-6fcb713408048df7"></a>
#### 4.3 Při výpadku sítě neodeslané položky ve frontě zůstanou

**ID:** `SYMBOL-6fcb713408048df7` · **Volání `test`:** ř. 190 · **Callback:** `190–206` · **Skupina:** [`main.@group:1`](#symbol-8c3122227aeb42c1) · **Původní název:** `⛔ výpadek sítě: neodeslané položky ve frontě zůstanou`

**Příprava:** Fronta s položkami `A` a `B`; atrapa [`main.@group:1.@test:3.@MockClient:1`](#symbol-9e8f0d60ffcfcff4) odpoví 503, souhlas udělený.

**Požadovaný assert contract:** Po `flushQueue` je fronta přesně `[A, B]` beze změny pořadí.

**Meze:** Výpadek představuje jen odpověď 503; síťová výjimka se nezkouší. Vazba: fronta hlášení pádů nemá CALC kartu; případ ověřuje obsah fronty v předvolbách po odeslání přes atrapu HTTP.

<a id="symbol-11946b9f66d38430"></a>
#### 4.4 Bez souhlasu se fronta neodešle a zahodí

**ID:** `SYMBOL-11946b9f66d38430` · **Volání `test`:** ř. 208 · **Callback:** `208–227` · **Skupina:** [`main.@group:1`](#symbol-8c3122227aeb42c1) · **Původní název:** `⛔ M57 drží: bez souhlasu se fronta neodesílá a zahodí`

**Příprava:** Fronta s 1 prázdnou položkou; souhlas z [`_Souhlas`](#symbol-8d33fc45321c7382) neudělený; atrapa [`main.@group:1.@test:4.@MockClient:1`](#symbol-ad659960d45281f0) zapisuje požadavky.

**Požadovaný assert contract:** Po `flushQueue` nepřišel žádný požadavek a klíč fronty je `null`.

**Meze:** Souhlas představuje jen atrapa; skutečné úložiště souhlasu ani token se nezkoušejí. Pravidlo M57 hlídá podle hlavičky jiný testový soubor. Vazba: fronta hlášení pádů nemá CALC kartu; případ ověřuje obsah fronty v předvolbách po odeslání přes atrapu HTTP.

<a id="symbol-4554f252a88ffced"></a>
#### 4.5 Čistá funkce: zvýšený počet výskytů zůstane jako rozdíl s novým klíčem

**ID:** `SYMBOL-4554f252a88ffced` · **Volání `test`:** ř. 239 · **Callback:** `240–258` · **Skupina:** [`main.@group:2`](#symbol-66078b727a08369e) · **Původní název:** `čistá funkce: počet mezitím vzrostl ⇒ zůstane ROZDÍL s NOVÝM klíčem`

**Příprava:** `ErrorTelemetry.zbytekFrontyPoOdeslani` s řádky z [`main.@group:2.radek`](#symbol-22e61dfc2d2a0401) (`k1` 5×, `k2` 2×, `k3` 1×) a poškozeným textem, odeslanými počty `k1` 2 a `k2` 2 a generátorem klíče [`main.@group:2.@test:1.@novyKlic:1`](#symbol-6aa05b9636cf50cb).

**Požadovaný assert contract:** Zbytek má 2 řádky: první má `occurrence_count` 3 a `idempotency_key` `NOVY`, druhý se rovná původnímu řádku `k3` s 1 výskytem.

**Meze:** Že server pod starým klíčem druhé odeslání zahodí, je zdůvodnění v textu aserce; server se nevolá. Vazba: případ ověřuje počet výskytů a klíč idempotence ve frontě telemetrie chyb; nejde o výpočet nad glykémií.

<a id="symbol-32cdac92a79a493e"></a>
#### 4.6 Výskyt přidaný během odesílání ve frontě zůstane

**ID:** `SYMBOL-32cdac92a79a493e` · **Volání `test`:** ř. 289 · **Callback:** `291–321` · **Skupina:** [`main.@group:2.@group:1`](#symbol-4434cb5c404931c1) · **Původní název:** `⭐ chyba 2× ⇒ odesílá se; mezitím se stane potřetí ⇒ po úspěchu ve frontě zůstane 1 výskyt (ne 0)`

**Příprava:** `ErrorTelemetry.instance` zaznamená chybu s kódem `m44` 2×, spustí `flush`, po příchodu prvního požadavku zaznamená třetí výskyt a pak odeslání pustí (atrapa ze `setUp` skupiny).

**Požadovaný assert contract:** Odeslané tělo má jedinou chybu s `occurrence_count` 2; fronta pak má 1 řádek s `occurrence_count` 1 a jiným `idempotency_key`, než měl odeslaný řádek.

**Meze:** Souběh modeluje podržená atrapa HTTP. Komentář ř. 292–294 o dřívějším zahození je historie. Vazba: případ ověřuje počet výskytů a klíč idempotence ve frontě telemetrie chyb; nejde o výpočet nad glykémií.

<a id="symbol-dee656023537cf2e"></a>
#### 4.7 Bez souběhu odeslaný řádek z fronty zmizí celý

**ID:** `SYMBOL-dee656023537cf2e` · **Volání `test`:** ř. 323 · **Callback:** `323–332` · **Skupina:** [`main.@group:2.@group:1`](#symbol-4434cb5c404931c1) · **Původní název:** `bez souběhu: odeslaný řádek z fronty zmizí celý`

**Příprava:** Jediný záznam chyby s kódem `m44b`; odeslání se pustí předem a pak `flush`.

**Požadovaný assert contract:** Fronta `ErrorTelemetry.kQueueKey` je prázdný seznam.

**Meze:** Obsah odeslaného těla se tu nekontroluje. Vazba: případ ověřuje počet výskytů a klíč idempotence ve frontě telemetrie chyb; nejde o výpočet nad glykémií.

<a id="symbol-74b77a20e69d4fc6"></a>
#### 4.8 Nesmazatelný `-wal` ponechá hlavní soubor a další pokus úklid dokončí

**ID:** `SYMBOL-74b77a20e69d4fc6` · **Volání `test`:** ř. 362 · **Callback:** `364–398` · **Skupina:** [`main.@group:3`](#symbol-385b1da1c4875005) · **Původní název:** `` ⭐ `-wal` smazat nejde ⇒ hlavní soubor ZŮSTANE a příští pokus dokončí ``

**Příprava:** Karanténní hlavní soubor z [`main.@group:3.zakladKaranteny`](#symbol-a8e9732e06cb1411) a `-shm` z [`main.@group:3.polozCast`](#symbol-6851209ad1a56bcd) staré 45 dní; místo `-wal` neprázdný adresář téhož jména. Pak `smazNaZadostUzivatele`, smazání adresáře `-wal` a druhé `smazNaZadostUzivatele`.

**Požadovaný assert contract:** První pokus vrátí 0 a hlavní soubor existuje dál; druhý vrátí 1 a hlavní soubor ani `-shm` už neexistují.

**Meze:** Nesmazatelnost modeluje adresář místo souboru; oprávnění souborového systému se nezkoušejí. Komentář ř. 365–366 je historie. Vazba: karanténa databáze nemá CALC kartu; případ ověřuje, které soubory v dočasném adresáři zůstanou nebo zmizí.

<a id="symbol-142e242712c9ee6a"></a>
#### 4.9 Osiřelý `-wal` se započítá do velikosti a po lhůtě se smaže

**ID:** `SYMBOL-142e242712c9ee6a` · **Volání `test`:** ř. 400 · **Callback:** `402–423` · **Skupina:** [`main.@group:3`](#symbol-385b1da1c4875005) · **Původní název:** `` ⭐ osiřelý `-wal` (hlavní už není) se ZAPOČÍTÁ do velikosti a po lhůtě se smaže ``

**Příprava:** Jen `-wal` (8 bajtů) z [`main.@group:3.polozCast`](#symbol-6851209ad1a56bcd) u základu starého 45 dní; `uklidPoLhute` s časem `_ted`.

**Požadovaný assert contract:** `velikostBajtu` je 8; úklid vrátí 1, `-wal` neexistuje a historie oznámení obsahuje podle [`main.@group:3.@test:2.@where:1`](#symbol-b05e183542cff7c2) aspoň 1 záznam typu `KarantenaDb.typStopy`.

**Meze:** Délku lhůty případ nečte; dokládá jen, že 45 dní stačí. Vazba: karanténa databáze nemá CALC kartu; případ ověřuje, které soubory v dočasném adresáři zůstanou nebo zmizí.

<a id="symbol-1546bda3914b8c81"></a>
#### 4.10 Osiřelý `-wal` před lhůtou zůstane

**ID:** `SYMBOL-1546bda3914b8c81` · **Volání `test`:** ř. 425 · **Callback:** `425–436` · **Skupina:** [`main.@group:3`](#symbol-385b1da1c4875005) · **Původní název:** `` ⛔ osiřelý `-wal` PŘED lhůtou zůstává ``

**Příprava:** Jen `-wal` z [`main.@group:3.polozCast`](#symbol-6851209ad1a56bcd) u základu starého 3 dny; `uklidPoLhute` s časem `_ted`.

**Požadovaný assert contract:** Úklid vrátí 0 a `-wal` existuje.

**Meze:** Délku lhůty případ nečte; dokládá jen, že 3 dny nestačí. Vazba: karanténa databáze nemá CALC kartu; případ ověřuje, které soubory v dočasném adresáři zůstanou nebo zmizí.

<a id="symbol-dcaf5c4b2ab483d8"></a>
#### 4.11 Stará karanténa s čerstvě zapsaným `-wal` se nemaže

**ID:** `SYMBOL-dcaf5c4b2ab483d8` · **Volání `test`:** ř. 438 · **Callback:** `440–455` · **Skupina:** [`main.@group:3`](#symbol-385b1da1c4875005) · **Původní název:** `` 🪤 stará karanténa, ale ČERSTVĚ zapsaný `-wal` (obnova ze zálohy) ⇒ ⛔ nemazat nic ``

**Příprava:** Hlavní soubor starý 45 dní a `-wal` změněný před 1 dnem; `uklidPoLhute` s časem `_ted`.

**Požadovaný assert contract:** Úklid vrátí 0 a hlavní soubor i `-wal` existují.

**Meze:** Že jde o obnovu ze zálohy, uvádí jen název; komentář ř. 441–442 je historie. Vazba: karanténa databáze nemá CALC kartu; případ ověřuje, které soubory v dočasném adresáři zůstanou nebo zmizí.

<a id="symbol-3ccd798b7206eb73"></a>
#### 4.12 Úklid se živé databáze a jejího `-wal` nedotkne

**ID:** `SYMBOL-3ccd798b7206eb73` · **Volání `test`:** ř. 457 · **Callback:** `457–470` · **Skupina:** [`main.@group:3`](#symbol-385b1da1c4875005) · **Původní název:** `` ⛔ živé databáze a jejich `-wal` se úklid nedotkne ``

**Příprava:** Soubor `glucobite.sqlite` a jeho `-wal` staré 400 dní; `uklidPoLhute` a `smazNaZadostUzivatele`.

**Požadovaný assert contract:** Živá databáze i její `-wal` existují a `velikostBajtu` je 0.

**Meze:** Jiná jména souborů v adresáři se nezkoušejí. Vazba: karanténa databáze nemá CALC kartu; případ ověřuje, které soubory v dočasném adresáři zůstanou nebo zmizí.

<a id="symbol-c538cecdba9fff05"></a>
#### 4.13 Přepnutí účtu smaže export a nic jiného z mezipaměti

**ID:** `SYMBOL-c538cecdba9fff05` · **Volání `test`:** ř. 499 · **Callback:** `500–521` · **Skupina:** [`main.@group:4`](#symbol-aa1c31d778b11c1a) · **Původní název:** `⭐ přepnutí účtu smaže export účtu A (a nic jiného z mezipaměti)`

**Příprava:** Soubor exportu z [`main.@group:4.polozExport`](#symbol-5e2a13c489466d86) a cizí soubor v kořeni dočasného adresáře; atrapa brány [`_Brana`](#symbol-121c2e540092f44c) jako náhrada brány pizza připomínek; [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) s trezorem [`_TrezorVPameti`](#symbol-aed01f629663cab5), bránou a `tempAdresar`.

**Požadovaný assert contract:** Soubor exportu neexistuje a cizí soubor existuje.

**Meze:** Ostatní účinky úklidu se nekontrolují. Komentář ř. 501–502 je historie. Vazba: případ ověřuje mazání souborů exportu nebo text zdrojového souboru; nejde o výpočet.

<a id="symbol-d877e45375d032a0"></a>
#### 4.14 Mazání exportů bez lhůty smaže vše, se lhůtou jen starší

**ID:** `SYMBOL-d877e45375d032a0` · **Volání `test`:** ř. 523 · **Callback:** `523–545` · **Skupina:** [`main.@group:4`](#symbol-aa1c31d778b11c1a) · **Původní název:** `bez lhůty smaže všechny exporty; se lhůtou jen starší`

**Příprava:** Export `stary.zip` starý 2 h a čerstvý export z [`main.@group:4.polozExport`](#symbol-5e2a13c489466d86); `smazExporty` s lhůtou `AccountSwitchCleanup.exportyLhuta`, pak bez lhůty.

**Požadovaný assert contract:** Se lhůtou se smaže 1 soubor (starý) a čerstvý zůstane; bez lhůty se smaže 1 soubor (čerstvý).

**Meze:** Délku `exportyLhuta` případ nečte; dokládá jen, že 2 h jsou nad ní a čerstvý soubor pod ní. Vazba: případ ověřuje mazání souborů exportu nebo text zdrojového souboru; nejde o výpočet.

<a id="symbol-66fb53043b7062c5"></a>
#### 4.15 Bez adresáře exportů vrátí mazání 0

**ID:** `SYMBOL-66fb53043b7062c5` · **Volání `test`:** ř. 547 · **Callback:** `547–549` · **Skupina:** [`main.@group:4`](#symbol-aa1c31d778b11c1a) · **Původní název:** `bez adresáře exportů ⇒ 0, nic nevyhodí`

**Příprava:** Prázdný dočasný adresář bez podadresáře exportů.

**Požadovaný assert contract:** `smazExporty` vrátí 0 bez výjimky.

**Meze:** Zkouší se jediný stav. Vazba: případ ověřuje mazání souborů exportu nebo text zdrojového souboru; nejde o výpočet.

<a id="symbol-a75444ccbc720efd"></a>
#### 4.16 „Moje data“ zapisuje export do adresáře exportů a po smazání účtu ho uklidí

**ID:** `SYMBOL-a75444ccbc720efd` · **Volání `test`:** ř. 551 · **Callback:** `552–563` · **Skupina:** [`main.@group:4`](#symbol-aa1c31d778b11c1a) · **Původní název:** `` ⭐ „Moje data" zapisuje export do `<temp>/exports` a po smazání účtu ho uklidí ``

**Příprava:** Soubor `lib/presentation/pages/settings/my_data_page.dart` čtený jako text bez řádků komentářů přes [`_bezKomentaru`](#symbol-e556e17fb267b40f).

**Požadovaný assert contract:** Soubor existuje; kód obsahuje `purgeLocalAccountData()` a `AccountSwitchCleanup.adresarExportu()`, neobsahuje `getTemporaryDirectory()` a za prvním výskytem `purgeLocalAccountData()` obsahuje `AccountSwitchCleanup.smazExporty()`.

**Meze:** Jde o textovou kontrolu zdroje, ne o běh obrazovky; komentáře za kódem na stejném řádku [`_bezKomentaru`](#symbol-e556e17fb267b40f) neodstraní. Vazba: případ ověřuje mazání souborů exportu nebo text zdrojového souboru; nejde o výpočet.

<a id="symbol-c0c48676e5a960b6"></a>
#### 4.17 Popis účelu „Hlášení chyb a pádů“ neslibuje anonymitu

**ID:** `SYMBOL-c0c48676e5a960b6` · **Volání `test`:** ř. 568 · **Callback:** `568–581` · **Skupina:** [`main.@group:5`](#symbol-2fd199682227740a) · **Původní název:** `⭐ popis NEslibuje anonymitu (přihlášený posílá token)`

**Příprava:** Soubor `lib/presentation/pages/consents/consents_page.dart` jako text přes [`_bezKomentaru`](#symbol-e556e17fb267b40f); blok od `key: 'crash_reports'` po další `_ConsentPurpose(`.

**Požadovaný assert contract:** Soubor i začátek bloku existují; blok obsahuje „Hlášení chyb a pádů“ a „Neobsahují vaše zdravotní data“ a po převodu na malá písmena neobsahuje `anonym`.

**Meze:** Textová kontrola zdroje; obrazovka se nespouští a lokalizace mimo tento soubor se nečtou. Vazba: případ ověřuje mazání souborů exportu nebo text zdrojového souboru; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-8d33fc45321c7382"></a>
#### `_Souhlas`

**ID:** `SYMBOL-8d33fc45321c7382` · **Umístění:** `39–52` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 39, deklarace na ř. 40. Náhrada `UserSettingsService` (`Fake`) jen se souhlasem s hlášením pádů v poli `udelen`. Podle výskytu jména ve zdroji ho používají 4 z 17 případů modulu (č. 4.1, 4.2, 4.3, 4.4).

<a id="symbol-65e0d7574fe4e689"></a>
#### `_Souhlas.new`

**ID:** `SYMBOL-65e0d7574fe4e689` · **Umístění:** `41` · **Role:** konstruktor třídy

Konstruktor s povinným `udelen`.

<a id="symbol-d51cdccc206c611d"></a>
#### `_Souhlas.isCrashReportingEnabled`

**ID:** `SYMBOL-d51cdccc206c611d` · **Umístění:** `45–46` · **Role:** člen třídy

Vrátí `udelen`.

<a id="symbol-25fc3373c88bdef6"></a>
#### `_Souhlas.setCrashReportingEnabled`

**ID:** `SYMBOL-25fc3373c88bdef6` · **Umístění:** `48–51` · **Role:** člen třídy

Nastaví `udelen` na předanou hodnotu.

<a id="symbol-aed01f629663cab5"></a>
#### `_TrezorVPameti`

**ID:** `SYMBOL-aed01f629663cab5` · **Umístění:** `54–84` · **Role:** atrapa nebo třída na oko

Trezor v paměti implementující `FlutterSecureStorage` s mapou `data`. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 4.13).

<a id="symbol-b0fbb3bcf2db417c"></a>
#### `_TrezorVPameti.read`

**ID:** `SYMBOL-b0fbb3bcf2db417c` · **Umístění:** `57–67` · **Role:** člen třídy

Vrátí hodnotu z `data` podle klíče.

<a id="symbol-6c4479e124136a8d"></a>
#### `_TrezorVPameti.delete`

**ID:** `SYMBOL-6c4479e124136a8d` · **Umístění:** `69–80` · **Role:** člen třídy

Odebere klíč z `data`.

<a id="symbol-20fc1db0a3c19f79"></a>
#### `_TrezorVPameti.noSuchMethod`

**ID:** `SYMBOL-20fc1db0a3c19f79` · **Umístění:** `82–83` · **Role:** člen třídy

Předá neimplementovaný člen nadřazenému `noSuchMethod`.

<a id="symbol-121c2e540092f44c"></a>
#### `_Brana`

**ID:** `SYMBOL-121c2e540092f44c` · **Umístění:** `86–106` · **Role:** atrapa nebo třída na oko

Atrapa `NotificationGateway`, která nic neukazuje ani neplánuje. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 4.13).

<a id="symbol-6a409ff3557f7cd9"></a>
#### `_Brana.cancel`

**ID:** `SYMBOL-6a409ff3557f7cd9` · **Umístění:** `87–88` · **Role:** člen třídy

Nic nedělá.

<a id="symbol-f943a13beff7b069"></a>
#### `_Brana.show`

**ID:** `SYMBOL-f943a13beff7b069` · **Umístění:** `90–91` · **Role:** člen třídy

Nic nedělá.

<a id="symbol-b73461672e25d07c"></a>
#### `_Brana.scheduleExact`

**ID:** `SYMBOL-b73461672e25d07c` · **Umístění:** `93–99` · **Role:** člen třídy

Vrátí `false`.

<a id="symbol-d87ddd51bc986470"></a>
#### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-d87ddd51bc986470` · **Umístění:** `101–102` · **Role:** člen třídy

Vrátí prázdnou množinu.

<a id="symbol-42155ed3d87f3a3c"></a>
#### `_Brana.noSuchMethod`

**ID:** `SYMBOL-42155ed3d87f3a3c` · **Umístění:** `104–105` · **Role:** člen třídy

Předá neimplementovaný člen nadřazenému `noSuchMethod`.

<a id="symbol-e556e17fb267b40f"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-e556e17fb267b40f` · **Umístění:** `111–114` · **Role:** pomocná definice

Rozdělí text na řádky, filtrem [`_bezKomentaru.@where:1`](#symbol-d49db24bee497316) vynechá řádky, které po odsazení začínají `//`, a zbytek spojí. Komentáře za kódem na stejném řádku ani blokové komentáře neodstraní. Podle výskytu jména ve zdroji ho používají 2 z 17 případů modulu (č. 4.16, 4.17).

<a id="symbol-2d13728f02488e4f"></a>
#### `main`

**ID:** `SYMBOL-2d13728f02488e4f` · **Umístění:** `116–583` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 5 skupin; volajícím je testovací framework. Hlavičkový komentář souboru (ř. 7–8) tvrdí, že u každého testu je napsáno, proč by na kódu před V5-E spadl. **Platí kód:** poznámku „Dnes by spadl“ má jen 8 ze 17 případů (4.1, 4.6, 4.8, 4.9, 4.11, 4.13, 4.16 a 4.17); případy 4.2–4.5, 4.7, 4.10, 4.12, 4.14 a 4.15 ji nemají – FIND-D3-1940.

<a id="symbol-8c3122227aeb42c1"></a>
#### `main.@group:1`

**ID:** `SYMBOL-8c3122227aeb42c1` · **Volání:** ř. 120 · **Umístění:** `120–228` · **Role:** registrační kořen

Skupina `⭐ M58 — hlášení pádu vzniklé během odesílání fronty se neztratí` registruje 4 případy (č. 4.1, 4.2, 4.3, 4.4).

<a id="symbol-66078b727a08369e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-66078b727a08369e` · **Volání:** ř. 231 · **Umístění:** `231–334` · **Role:** registrační kořen

Skupina `⭐ M44 — odeslaný počet opakování se odečte jen jednou` registruje 1 případ (č. 4.5) a vnořenou skupinu [`main.@group:2.@group:1`](#symbol-4434cb5c404931c1) a definuje lokální funkci [`main.@group:2.radek`](#symbol-22e61dfc2d2a0401).

<a id="symbol-22e61dfc2d2a0401"></a>
#### `main.@group:2.radek`

**ID:** `SYMBOL-22e61dfc2d2a0401` · **Umístění:** `232–237` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-66078b727a08369e)

Lokální funkce skupiny: JSON řádek fronty telemetrie s druhem `StateError`, pevným časem výskytu, zadaným počtem `occurrence_count` a klíčem `idempotency_key`. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 4.5).

<a id="symbol-4434cb5c404931c1"></a>
#### `main.@group:2.@group:1`

**ID:** `SYMBOL-4434cb5c404931c1` · **Volání:** ř. 260 · **Umístění:** `260–333` · **Role:** registrační kořen

Skupina `flush s podrženým odesláním` registruje `setUp`, `tearDown` a 2 případy (č. 4.6, 4.7). Deklaruje `Completer` `prvniDorazil` a `drz` a seznam těl `tela`.

<a id="symbol-2374b27d3eafaee4"></a>
#### `main.@group:2.@group:1.@setUp:1`

**ID:** `SYMBOL-2374b27d3eafaee4` · **Volání:** ř. 265 · **Umístění:** `265–282` · **Role:** registrační kořen

Před každým případem nastaví předvolby s uděleným souhlasem telemetrie a časem kontroly souhlasu, vymaže aktuální obrazovku, založí nové `Completer` a prázdný seznam těl, nastaví `ErrorTelemetry.debugAccessToken` na [`main.@group:2.@group:1.@setUp:1.@callback:1`](#symbol-a4688d565ba5c439) a `debugClient` na atrapu [`main.@group:2.@group:1.@setUp:1.@MockClient:1`](#symbol-a64f6192935c8abf).

<a id="symbol-06f11130b19d720c"></a>
#### `main.@group:2.@group:1.@tearDown:1`

**ID:** `SYMBOL-06f11130b19d720c` · **Volání:** ř. 284 · **Umístění:** `284–287` · **Role:** registrační kořen

Po každém případu vrátí `debugAccessToken` a `debugClient` na `null`.

<a id="symbol-385b1da1c4875005"></a>
#### `main.@group:3`

**ID:** `SYMBOL-385b1da1c4875005` · **Volání:** ř. 337 · **Umístění:** `338–471` · **Role:** registrační kořen

Skupina `⭐ M56 — karanténa DB: postranní soubory první, nic nezůstane neviditelné` registruje `setUp`, `tearDown` a 5 případů (č. 4.8, 4.9, 4.10, 4.11, 4.12) a definuje lokální funkce [`main.@group:3.zakladKaranteny`](#symbol-a8e9732e06cb1411), [`main.@group:3.polozCast`](#symbol-6851209ad1a56bcd). Deklaruje dočasný adresář `adresar`.

<a id="symbol-41b9cc480350029f"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-41b9cc480350029f` · **Volání:** ř. 341 · **Umístění:** `341–344` · **Role:** registrační kořen

Nastaví prázdné mockované předvolby a založí nový dočasný adresář s předponou `glucobite_m56`.

<a id="symbol-ffd00354ac427cfe"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-ffd00354ac427cfe` · **Volání:** ř. 346 · **Umístění:** `346–348` · **Role:** registrační kořen

Existuje-li dočasný adresář, smaže ho rekurzivně.

<a id="symbol-a8e9732e06cb1411"></a>
#### `main.@group:3.zakladKaranteny`

**ID:** `SYMBOL-a8e9732e06cb1411` · **Umístění:** `350–354` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-385b1da1c4875005)

Lokální funkce skupiny: cesta karanténního souboru `glucobite.sqlite.necitelna-<ms>.bak` v dočasném adresáři s razítkem `_ted` minus zadaný počet dní. Podle výskytu jména ve zdroji ho používají 4 z 17 případů modulu (č. 4.8, 4.9, 4.10, 4.11).

<a id="symbol-6851209ad1a56bcd"></a>
#### `main.@group:3.polozCast`

**ID:** `SYMBOL-6851209ad1a56bcd` · **Umístění:** `356–360` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-385b1da1c4875005)

Lokální funkce skupiny: zapíše na zadanou cestu 8 znaků `x` a nastaví čas změny na `_ted` minus zadaný počet dní; vrátí soubor. Podle výskytu jména ve zdroji ho používá 5 z 17 případů modulu (č. 4.8, 4.9, 4.10, 4.11, 4.12).

<a id="symbol-aa1c31d778b11c1a"></a>
#### `main.@group:4`

**ID:** `SYMBOL-aa1c31d778b11c1a` · **Volání:** ř. 474 · **Umístění:** `474–564` · **Role:** registrační kořen

Skupina `M59 — export všech dat nezůstane v mezipaměti` registruje `setUp`, `tearDown` a 4 případy (č. 4.13, 4.14, 4.15, 4.16) a definuje lokální funkci [`main.@group:4.polozExport`](#symbol-5e2a13c489466d86). Deklaruje dočasný adresář `temp`.

<a id="symbol-7819f8f84c041afe"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-7819f8f84c041afe` · **Volání:** ř. 477 · **Umístění:** `477–480` · **Role:** registrační kořen

Nastaví prázdné mockované předvolby a založí nový dočasný adresář s předponou `glucobite_m59`.

<a id="symbol-a892f7cc6d94ee1f"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-a892f7cc6d94ee1f` · **Volání:** ř. 482 · **Umístění:** `482–485` · **Role:** registrační kořen

Zruší náhradu brány pizza připomínek a smaže dočasný adresář, pokud existuje.

<a id="symbol-5e2a13c489466d86"></a>
#### `main.@group:4.polozExport`

**ID:** `SYMBOL-5e2a13c489466d86` · **Umístění:** `487–497` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-aa1c31d778b11c1a)

Lokální funkce skupiny: v adresáři z `AccountSwitchCleanup.adresarExportu` (vytvoří ho) zapíše soubor se zadaným jménem a obsahem `ZIP` a nastaví mu čas změny na teď minus zadané stáří. Podle výskytu jména ve zdroji ho používají 2 z 17 případů modulu (č. 4.13, 4.14).

<a id="symbol-2fd199682227740a"></a>
#### `main.@group:5`

**ID:** `SYMBOL-2fd199682227740a` · **Volání:** ř. 567 · **Umístění:** `567–582` · **Role:** registrační kořen

Skupina `PŘEDAT V4-6 — popis účelu „Hlášení chyb a pádů" nelže` registruje 1 případ (č. 4.17).

## Modul 5: `trezor_klic_2026_09_25_test.dart`

**Zdroj:** `mobile/test/core/services/trezor_klic_2026_09_25_test.dart`

Případy volají [`DbEncryptionService.getOrCreateKeyHex`](../mobile/databazovy-klic.md#symbol-4dc474d166523fbb) přes továrnu [`_sluzba`](#symbol-11272fa0b48a4f9b) a [`SecureStorageRecovery.zkontrolujAObnov`](../mobile/obnova-zabezpeceneho-uloziste.md#symbol-31ad1e05b674493a) přes továrnu [`_obnova`](#symbol-883894693cf76359); služba i obnova dostávají trezor v paměti [`_Trezor`](#symbol-906b85c8682f7578), který umí vyhodit výjimku při čtení, zápisu nebo mazání, a nulovou pauzu mezi pokusy. Předvolby jsou mockované. Syntetické klíče databáze `_stary` a `_novejsi` (ř. 37–40) a jména slotů `_slot1` až `_slot3` (ř. 42–44) jsou konstanty bez vlastní identity; hodnoty klíčů se neopisují. Hlavičkový komentář souboru (ř. 1–26) popisuje nálezy M15 a M62 a výslovně uvádí, že test nesahá na skutečný Keystore ani SQLCipher a měří jen rozhodnutí: co se čte, kam se píše a co se maže.

### Dohledatelné test cases

<a id="symbol-a53c3b2807d0b734"></a>
#### 5.1 První čtení selže, druhé projde: použije se starý klíč a nic se nezapíše

**ID:** `SYMBOL-a53c3b2807d0b734` · **Volání `test`:** ř. 154 · **Callback:** `154–176` · **Skupina:** [`main.@group:1`](#symbol-2f68d3ef6a522ee1) · **Původní název:** `⭐ 1. čtení hodí, 2. projde ⇒ starý klíč, ⛔ žádný zápis`

**Příprava:** Trezor se starým klíčem ve slotu `db_sqlcipher_key`; čtení tohoto slotu poprvé vyhodí výjimku (`zbyvaChybCteni` 1). Služba z [`_sluzba`](#symbol-11272fa0b48a4f9b).

**Požadovaný assert contract:** `getOrCreateKeyHex` vrátí starý klíč, seznam zapsaných klíčů je prázdný, `klicBylZtracen` je `false` a předvolba `PrefKeys.dbKeyLostAt` chybí.

**Meze:** Výjimku modeluje atrapa; skutečný Keystore se nevolá. Počet pokusů čtení se tu nekontroluje. Vazba: klíč databáze nemá CALC kartu; případ ověřuje, který slot trezoru se čte a zapisuje a co se uloží do předvoleb.

<a id="symbol-bc597a3d0e9f1b5a"></a>
#### 5.2 Čtení selhává stále: starý slot zůstane beze změny, nový klíč jde do nového slotu

**ID:** `SYMBOL-bc597a3d0e9f1b5a` · **Volání `test`:** ř. 178 · **Callback:** `180–215` · **Skupina:** [`main.@group:1`](#symbol-2f68d3ef6a522ee1) · **Původní název:** `⭐ čtení hází pořád ⇒ starý slot BEZE ZMĚNY, nový slot, appka startuje`

**Příprava:** Trezor se starým klíčem ve slotu 1, jehož čtení vždy vyhodí výjimku. Služba z [`_sluzba`](#symbol-11272fa0b48a4f9b).

**Požadovaný assert contract:** `getOrCreateKeyHex` nevyhodí výjimku a vrátí 64znakový klíč odlišný od starého; slot 1 drží starý klíč a do něj se nezapisovalo; slot 2 (`db_sqlcipher_key_v2`) drží nový klíč; počet čtení slotu 1 se rovná `DbEncryptionService.pocetPokusu`; `klicBylZtracen` je `true`, `dbKeyLostAt` je vyplněné a aktivní slot v předvolbách je 2.

**Meze:** Že stará databáze půjde do karantény, je zdůvodnění v textu aserce; karanténa se tu nespouští. Hodnotu `pocetPokusu` případ nečte. Vazba: klíč databáze nemá CALC kartu; případ ověřuje, který slot trezoru se čte a zapisuje a co se uloží do předvoleb.

<a id="symbol-7034d26d8ad1da9a"></a>
#### 5.3 Další start se zdravým trezorem použije klíč z nového slotu

**ID:** `SYMBOL-7034d26d8ad1da9a` · **Volání `test`:** ř. 217 · **Callback:** `217–236` · **Skupina:** [`main.@group:1`](#symbol-2f68d3ef6a522ee1) · **Původní název:** `⭐ další start (Keystore už zdravý) ⇒ klíč z NOVÉHO slotu`

**Příprava:** Jako v případu 5.2 vznikne klíč po ztrátě; pak se výjimky čtení vypnou a založí se nová služba.

**Požadovaný assert contract:** Nová služba vrátí klíč z nového slotu, počet zápisů se nezmění, `klicBylZtracen` je `false` a slot 1 drží dál starý klíč.

**Meze:** Restart telefonu představuje jen nová instance služby nad stejným trezorem. Vazba: klíč databáze nemá CALC kartu; případ ověřuje, který slot trezoru se čte a zapisuje a co se uloží do předvoleb.

<a id="symbol-e9bca7060413ed9b"></a>
#### 5.4 Chybí-li ukazatel na slot, použije se nejvyšší obsazený slot

**ID:** `SYMBOL-e9bca7060413ed9b` · **Volání `test`:** ř. 238 · **Callback:** `239–250` · **Skupina:** [`main.@group:1`](#symbol-2f68d3ef6a522ee1) · **Původní název:** `⭐ ukazatel na slot chybí ⇒ najde se nejvyšší obsazený slot`

**Příprava:** Trezor se starým klíčem ve slotu 1 a novějším ve slotu 2; předvolba aktivního slotu chybí.

**Požadovaný assert contract:** `getOrCreateKeyHex` vrátí novější klíč, nic se nezapíše a aktivní slot v předvolbách je 2.

**Meze:** Zkoušejí se jen sloty 1 a 2. Vazba: klíč databáze nemá CALC kartu; případ ověřuje, který slot trezoru se čte a zapisuje a co se uloží do předvoleb.

<a id="symbol-1d43ee70d5d58b39"></a>
#### 5.5 Selhává-li aktivní slot, nevrací se ke staršímu a založí další slot

**ID:** `SYMBOL-1d43ee70d5d58b39` · **Volání `test`:** ř. 252 · **Callback:** `253–271` · **Skupina:** [`main.@group:1`](#symbol-2f68d3ef6a522ee1) · **Původní název:** `🔴 aktivní slot hází ⇒ ⛔ nikdy zpět do staršího, další nový slot`

**Příprava:** Předvolby s časem vzniku klíče a aktivním slotem 2; trezor se starým klíčem ve slotu 1 a novějším ve slotu 2, čtení slotu 2 vždy vyhodí výjimku.

**Požadovaný assert contract:** Vrácený klíč není starý ani novější; sloty 1 a 2 drží původní klíče, slot 3 (`db_sqlcipher_key_v3`) drží nový klíč a seznam zapsaných klíčů je přesně `[db_sqlcipher_key_v3]`.

**Meze:** „Nikdy“ z názvu dokládá jediný průběh. Vazba: klíč databáze nemá CALC kartu; případ ověřuje, který slot trezoru se čte a zapisuje a co se uloží do předvoleb.

<a id="symbol-b8d3e4fe40e4f364"></a>
#### 5.6 Čerstvá instalace použije slot 1 bez poplachu

**ID:** `SYMBOL-b8d3e4fe40e4f364` · **Volání `test`:** ř. 273 · **Callback:** `274–287` · **Skupina:** [`main.@group:1`](#symbol-2f68d3ef6a522ee1) · **Původní název:** `⭐ čerstvá instalace ⇒ slot 1 jako dřív, ⛔ žádný poplach`

**Příprava:** Prázdné předvolby a prázdný trezor.

**Požadovaný assert contract:** Nový klíč je ve slotu 1 a seznam zapsaných klíčů je přesně `[db_sqlcipher_key]`; `klicBylZtracen` je `false`, předvolba aktivního slotu i `dbKeyLostAt` chybí.

**Meze:** Délka ani tvar nového klíče se tu nekontrolují. Vazba: klíč databáze nemá CALC kartu; případ ověřuje, který slot trezoru se čte a zapisuje a co se uloží do předvoleb.

<a id="symbol-1f010ac8233ab663"></a>
#### 5.7 Zápis i čtení fungují, selže jen úklid zkušebního klíče: trezor se nemaže

**ID:** `SYMBOL-1f010ac8233ab663` · **Volání `test`:** ř. 300 · **Callback:** `302–320` · **Skupina:** [`main.@group:2`](#symbol-5b4b3042332e7fec) · **Původní název:** `⭐ zápis+čtení OK, jen úklid zkušebního klíče hodí ⇒ ⛔ žádné deleteAll`

**Příprava:** Trezor z [`main.@group:2.naplnTrezor`](#symbol-0671adff9dc88366); čtení `SecureStorageRecovery.klicZkousky` vždy vyhodí výjimku a mazání vyhodí výjimku. Obnova z [`_obnova`](#symbol-883894693cf76359).

**Požadovaný assert contract:** `zkontrolujAObnov` vrátí `true`, `deleteAll` se nevolal a v trezoru zůstal klíč databáze, syntetické heslo LibreLinkUp i práh `alarm_hypo_threshold` s textem 3,9 (mmol/l).

**Meze:** Podle přípravy zkušební klíč nejde přečíst vůbec; název a text aserce mluví o funkčním čtení. Případ dokládá jen výsledek nad touto atrapou. Vazba: obnova trezoru nemá CALC kartu; případ ověřuje, zda se trezor maže, a obsah trezoru a předvoleb po kontrole.

<a id="symbol-e87711e53509b3fc"></a>
#### 5.8 Kontrolní čtení selže jednou, podruhé projde: žádný úklid

**ID:** `SYMBOL-e87711e53509b3fc` · **Volání `test`:** ř. 322 · **Callback:** `323–344` · **Skupina:** [`main.@group:2`](#symbol-5b4b3042332e7fec) · **Původní název:** `⭐ kontrolní čtení hodí jednou, podruhé projde ⇒ ⛔ žádný úklid`

**Příprava:** Trezor z [`main.@group:2.naplnTrezor`](#symbol-0671adff9dc88366); čtení zkušebního klíče poprvé vyhodí výjimku. Kopie obsahu trezoru před kontrolou.

**Požadovaný assert contract:** `zkontrolujAObnov` vrátí `true`, obsah trezoru se rovná kopii, `deleteAll` se nevolal, počet čtení zkušebního klíče se rovná `SecureStorageRecovery.pocetKontrolnichCteni` a předvolba `PrefKeys.secureStorageResetAt` chybí.

**Meze:** Hodnotu `pocetKontrolnichCteni` případ nečte. Vazba: obnova trezoru nemá CALC kartu; případ ověřuje, zda se trezor maže, a obsah trezoru a předvoleb po kontrole.

<a id="symbol-0582233f9f6f9ebc"></a>
#### 5.9 Opravdu nefunkční zápis vede k úklidu `deleteAll`

**ID:** `SYMBOL-0582233f9f6f9ebc` · **Volání `test`:** ř. 346 · **Callback:** `347–359` · **Skupina:** [`main.@group:2`](#symbol-5b4b3042332e7fec) · **Původní název:** `⚠️ zápis opravdu nefunguje ⇒ dosavadní postup (deleteAll nakonec)`

**Příprava:** Trezor z [`main.@group:2.naplnTrezor`](#symbol-0671adff9dc88366); čtení zkušebního klíče vždy vyhodí výjimku a zápis vyhodí výjimku.

**Požadovaný assert contract:** `zkontrolujAObnov` vrátí `false`, `deleteAll` se volal právě 1× a předvolba `secureStorageResetAt` je vyplněná.

**Meze:** Obsah trezoru po úklidu se nekontroluje. Vazba: obnova trezoru nemá CALC kartu; případ ověřuje, zda se trezor maže, a obsah trezoru a předvoleb po kontrole.

### Vlastní pomocné definice a registrace

<a id="symbol-906b85c8682f7578"></a>
#### `_Trezor`

**ID:** `SYMBOL-906b85c8682f7578` · **Umístění:** `46–135` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 46, deklarace na ř. 47. Trezor v paměti implementující `FlutterSecureStorage`: mapa `data`, počty zbývajících chyb čtení podle klíče, množina klíčů, jejichž čtení vždy selže, přepínače `zapisHazi` a `mazaniHazi`, seznam zapsaných klíčů, počty čtení a počet volání `deleteAll`. Podle výskytu jména ve zdroji ho používá všech 9 případů modulu; dále helpery [`_sluzba`](#symbol-11272fa0b48a4f9b), [`_obnova`](#symbol-883894693cf76359), [`main.@group:2.naplnTrezor`](#symbol-0671adff9dc88366).

<a id="symbol-0f3d81d210ae00ac"></a>
#### `_Trezor._chyba`

**ID:** `SYMBOL-0f3d81d210ae00ac` · **Umístění:** `63–64` · **Role:** člen třídy

Vytvoří `PlatformException` s kódem `BadPaddingException`.

<a id="symbol-c25da2aeee691540"></a>
#### `_Trezor.read`

**ID:** `SYMBOL-c25da2aeee691540` · **Umístění:** `66–84` · **Role:** člen třídy

Zvýší počet čtení klíče; je-li klíč mezi vždy selhávajícími nebo mu zbývá chyba, vyhodí `_chyba` (a sníží zbývající počet); jinak vrátí hodnotu z `data`.

<a id="symbol-02602a21968402a6"></a>
#### `_Trezor.write`

**ID:** `SYMBOL-02602a21968402a6` · **Umístění:** `86–104` · **Role:** člen třídy

Při `zapisHazi` vyhodí `_chyba`; jinak přidá klíč do seznamu zapsaných a uloží hodnotu, nebo klíč odebere při `null`.

<a id="symbol-6ec5c3e835c678d7"></a>
#### `_Trezor.delete`

**ID:** `SYMBOL-6ec5c3e835c678d7` · **Umístění:** `106–118` · **Role:** člen třídy

Při `mazaniHazi` vyhodí `_chyba`; jinak klíč odebere.

<a id="symbol-335f649655ec62a4"></a>
#### `_Trezor.deleteAll`

**ID:** `SYMBOL-335f649655ec62a4` · **Umístění:** `120–131` · **Role:** člen třídy

Zvýší počet volání `deleteAll` a vyprázdní `data`.

<a id="symbol-929a9cc6b42594d1"></a>
#### `_Trezor.noSuchMethod`

**ID:** `SYMBOL-929a9cc6b42594d1` · **Umístění:** `133–134` · **Role:** člen třídy

Předá neimplementovaný člen nadřazenému `noSuchMethod`.

<a id="symbol-11272fa0b48a4f9b"></a>
#### `_sluzba`

**ID:** `SYMBOL-11272fa0b48a4f9b` · **Umístění:** `137–138` · **Role:** pomocná definice

Vytvoří `DbEncryptionService` nad předaným [`_Trezor`](#symbol-906b85c8682f7578) s nulovou pauzou mezi pokusy. Podle výskytu jména ve zdroji ho používá 6 z 9 případů modulu (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6).

<a id="symbol-883894693cf76359"></a>
#### `_obnova`

**ID:** `SYMBOL-883894693cf76359` · **Umístění:** `140–141` · **Role:** pomocná definice

Vytvoří `SecureStorageRecovery` nad předaným [`_Trezor`](#symbol-906b85c8682f7578) s nulovou pauzou mezi pokusy. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 5.7, 5.8, 5.9).

<a id="symbol-562afa0d35a77aaa"></a>
#### `main`

**ID:** `SYMBOL-562afa0d35a77aaa` · **Umístění:** `143–361` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje `setUp` a 2 skupiny; volajícím je testovací framework.

<a id="symbol-700c3df7966ad19e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-700c3df7966ad19e` · **Volání:** ř. 146 · **Umístění:** `147–150` · **Role:** registrační kořen

Před každým případem nastaví mockované předvolby s časem vzniku klíče `PrefKeys.dbKeyCreatedAt` (existující instalace podle komentáře ř. 148).

<a id="symbol-2f68d3ef6a522ee1"></a>
#### `main.@group:1`

**ID:** `SYMBOL-2f68d3ef6a522ee1` · **Volání:** ř. 153 · **Umístění:** `153–288` · **Role:** registrační kořen

Skupina `🔴 M15: klíč DB se ⛔ nikdy nepřepíše` registruje 6 případů (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6).

<a id="symbol-5b4b3042332e7fec"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5b4b3042332e7fec` · **Volání:** ř. 290 · **Umístění:** `290–360` · **Role:** registrační kořen

Skupina `🔴 M62: trezor se ⛔ nemaže kvůli nejistotě` registruje 3 případy (č. 5.7, 5.8, 5.9) a definuje lokální funkci [`main.@group:2.naplnTrezor`](#symbol-0671adff9dc88366).

<a id="symbol-0671adff9dc88366"></a>
#### `main.@group:2.naplnTrezor`

**ID:** `SYMBOL-0671adff9dc88366` · **Umístění:** `291–298` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-5b4b3042332e7fec)

Lokální funkce skupiny: do trezoru vloží starý klíč databáze do slotu 1, syntetické heslo `llu_password` (neopisuje se), práh `alarm_hypo_threshold` jako text 3,9 a ke klíčům z `AuthSecureKeys.vsechnyAuthKlice` zástupnou hodnotu. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 5.7, 5.8, 5.9).

## Modul 6: `u14_e3_opakovani_nizke_2026_10_18_test.dart`

**Zdroj:** `mobile/test/core/services/u14_e3_opakovani_nizke_2026_10_18_test.dart`

Skupina 1 volá čistou funkci [`BackgroundCgmService.lowAlarmRepeatDue`](../mobile/alarm-prah-a-opakovani.md#symbol-83797f1340bd3c36) přes lokální funkci [`main.@group:1.due`](#symbol-5a6cd46532763d93); skupina 2 volá skutečný [`BackgroundCgmService.checkGlucoseAlarm`](../mobile/alarm-prah-a-opakovani.md#symbol-8cb0b93d9815dfe8) přes [`_mereni`](#symbol-a09630d8b6197476) a sleduje, co by se ukázalo, přes podvržený kanál pluginu notifikací `dexterous.com/flutter/local_notifications` (konstanta `_kanalPluginu`, ř. 24–25), jehož obsluha zapisuje volání `show` do seznamu `_ukazano` (ř. 31). Konstanty `_zdroj` (`libre_linkup`), `_prah` 4,0 mmol/l a `_vysokyPrah` 10,0 mmol/l (ř. 27–29) nemají vlastní identitu. Uplynulý čas simuluje [`_posunCas`](#symbol-24146f66cf43bef4) zápisem razítka posledního nízkého alarmu do předvoleb. Hlavičkový komentář (ř. 1–15) popisuje rozhodnutí o opakování nízkého alarmu po 15 minutách a uvádí, že výpočet dávky ani prahy se tu nemění; poznámka „Dnes (před U14)“ je historie. Popisuje jen kód testu; zda alarm na telefonu skutečně zazní, test nedokládá.

### Dohledatelné test cases

<a id="symbol-0ab58b3039f8088e"></a>
#### 6.1 Interval opakování je přesně 15 minut

**ID:** `SYMBOL-0ab58b3039f8088e` · **Volání `test`:** ř. 106 · **Callback:** `106–109` · **Skupina:** [`main.@group:1`](#symbol-0402a376ba035d2a) · **Původní název:** `interval je přesně 15 min (majitel 18. 10.)`

**Příprava:** Statická konstanta `BackgroundCgmService.lowAlarmRepeatInterval`.

**Požadovaný assert contract:** Rovná se 15 minutám.

**Meze:** Jde o hodnotu konstanty; použití intervalu zkoušejí další případy. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-7a7a97741c6bda1f"></a>
#### 6.2 Po 14 minutách se neopakuje, po 15 ano

**ID:** `SYMBOL-7a7a97741c6bda1f` · **Volání `test`:** ř. 111 · **Callback:** `111–114` · **Skupina:** [`main.@group:1`](#symbol-0402a376ba035d2a) · **Původní název:** `14 min ⇒ NE; 15 min ⇒ ANO`

**Příprava:** [`main.@group:1.due`](#symbol-5a6cd46532763d93) s výchozí předchozí hodnotou 3,8 mmol/l, hodnotou 3,6 mmol/l, čerstvým měřením a posledním alarmem před 14, resp. 15 minutami.

**Požadovaný assert contract:** Při 14 minutách vrátí `false`, při 15 minutách `true`.

**Meze:** Mezilehlé časy se nezkoušejí. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-779920e80963ac15"></a>
#### 6.3 Hodnota přesně na prahu se dál opakuje

**ID:** `SYMBOL-779920e80963ac15` · **Volání `test`:** ř. 116 · **Callback:** `116–118` · **Skupina:** [`main.@group:1`](#symbol-0402a376ba035d2a) · **Původní název:** `hodnota přesně na prahu (≤ jako první alarm) ⇒ dál opakuje`

**Příprava:** [`main.@group:1.due`](#symbol-5a6cd46532763d93) s předchozí i aktuální hodnotou 4,0 mmol/l (rovno prahu `_prah`), posledním alarmem před 15 minutami.

**Požadovaný assert contract:** Vrátí `true`.

**Meze:** Srovnání „≤ jako první alarm“ je v názvu; první alarm tu nespouští. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-fccfea6faa216c1a"></a>
#### 6.4 Nad prahem ani při překročení se neopakuje

**ID:** `SYMBOL-fccfea6faa216c1a` · **Volání `test`:** ř. 120 · **Callback:** `121–124` · **Skupina:** [`main.@group:1`](#symbol-0402a376ba035d2a) · **Původní název:** `hodnota nad prahem ⇒ NE; překročení (prev nad prahem) ⇒ NE (hrana)`

**Příprava:** [`main.@group:1.due`](#symbol-5a6cd46532763d93) s hodnotou 4,1 mmol/l; zvlášť s předchozí hodnotou 4,5 mmol/l nad prahem.

**Požadovaný assert contract:** Každé z volání vrátí `false`.

**Meze:** Případ dokládá jen rozhodnutí o opakování; zda se při překročení ukáže první alarm, zkoušejí případy 6.7–6.14. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-feb3f385445c13a9"></a>
#### 6.5 Stará nebo chybějící hodnota se neopakuje

**ID:** `SYMBOL-feb3f385445c13a9` · **Volání `test`:** ř. 126 · **Callback:** `126–130` · **Skupina:** [`main.@group:1`](#symbol-0402a376ba035d2a) · **Původní název:** `stará (> 15 min) / chybějící hodnota ⇒ NE`

**Příprava:** [`main.@group:1.due`](#symbol-5a6cd46532763d93) s měřením starým 20 minut, s chybějícím časem měření a s měřením starým 15 minut.

**Požadovaný assert contract:** Měření staré 20 minut i chybějící čas dají `false`; měření staré 15 minut dá `true`.

**Meze:** Hranice stáří mezi 15 a 20 minutami se nezkouší. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-89eb89cfcdb13436"></a>
#### 6.6 Bez předchozího alarmu se neopakuje

**ID:** `SYMBOL-89eb89cfcdb13436` · **Volání `test`:** ř. 132 · **Callback:** `132–144` · **Skupina:** [`main.@group:1`](#symbol-0402a376ba035d2a) · **Původní název:** `nikdy necinklo ⇒ NE (opakuje se jen alarm, který zazněl)`

**Příprava:** Přímé volání `lowAlarmRepeatDue` s hodnotami 3,8 a 3,6 mmol/l, prahem `_prah`, časem posledního alarmu 0 a měřením v čase `ted`.

**Požadovaný assert contract:** Vrátí `false`.

**Meze:** Hodnota 0 představuje „nikdy necinklo“; jiné neplatné časy se nezkoušejí. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-f827357edd713e8b"></a>
#### 6.7 První nízký alarm, po 5 minutách nic, po 15 minutách opakování se stejným kanálem

**ID:** `SYMBOL-f827357edd713e8b` · **Volání `test`:** ř. 148 · **Callback:** `149–175` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `4,0 ⇒ alarm; 5 min potom 3,6 ⇒ NIC; 15 min potom 3,6 ⇒ 2. alarm se stejným id, kanálem a kategorií`

**Příprava:** Předvolby ze [`_zaklad`](#symbol-a313a469e2fbb300) s předchozí hodnotou 4,6 mmol/l pro `_zdroj`; kanál nízkého alarmu z `AlarmDndService.lowAlarmChannelId`. Měření z [`_mereni`](#symbol-a09630d8b6197476): 4,0 mmol/l, po [`_posunCas`](#symbol-24146f66cf43bef4) o 5 minut 3,6 mmol/l a po posunu o 15 minut znovu 3,6 mmol/l.

**Požadovaný assert contract:** Po prvním měření je v [`_sId`](#symbol-958c72b4daaa490e) pro ID 2 právě 1 oznámení s textem „Aktuální hodnota: 4,0 mmol/L (práh 4,0)“; po 5 minutách stále 1; po 15 minutách 2. Druhé má titulek „⬇️ Nízká glykémie“, text „Aktuální hodnota: 3,6 mmol/L (práh 4,0)“, kanál Androidu shodný s kanálem nízkého alarmu a kategorii `alarm`.

**Meze:** Pozoruje se jen volání podvrženého kanálu pluginu; zvuk, režim Nerušit ani doručení na zařízení se nezkoušejí. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-ab34ac3f6a14cc43"></a>
#### 6.8 V režimu Nerušit jde opakování přes stejný obchvatný kanál

**ID:** `SYMBOL-ab34ac3f6a14cc43` · **Volání `test`:** ř. 177 · **Callback:** `177–188` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `Nerušit: opakování jde přes TENTÝŽ bypass kanál`

**Příprava:** Předvolby s předchozí hodnotou 3,8 mmol/l, posledním nízkým alarmem před 20 minutami a kanálem nízkého alarmu nastaveným na `AlarmDndService.bypassLowChannelId`; měření 3,5 mmol/l.

**Požadovaný assert contract:** Ukáže se právě 1 oznámení s ID 2 a jeho kanál Androidu je `bypassLowChannelId`.

**Meze:** Obchvat režimu Nerušit na zařízení se nezkouší; jde jen o ID kanálu v argumentech. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-ea57f2e3e48d8b72"></a>
#### 6.9 Hodnota nad prahem opakování zruší; další pokles je nové překročení

**ID:** `SYMBOL-ea57f2e3e48d8b72` · **Volání `test`:** ř. 190 · **Callback:** `191–203` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `4,5 ⇒ reset; další pokles = nové překročení HNED (i 5 min po posledním alarmu)`

**Příprava:** Předvolby s předchozí hodnotou 3,6 mmol/l a posledním nízkým alarmem před 30 minutami; měření 4,5 mmol/l, posun o 5 minut a měření 3,7 mmol/l.

**Požadovaný assert contract:** Po 4,5 mmol/l není žádné oznámení s ID 2; po 3,7 mmol/l je právě 1.

**Meze:** Jde o hranu překročení, ne o interval opakování. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-27b4c9ff9c93d687"></a>
#### 6.10 Hodnota stará 20 minut alarm nespustí

**ID:** `SYMBOL-27b4c9ff9c93d687` · **Volání `test`:** ř. 205 · **Callback:** `205–214` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `hodnota 20 min stará ⇒ NIC`

**Příprava:** Předvolby s předchozí hodnotou 3,6 mmol/l a posledním alarmem před 30 minutami; měření 3,4 mmol/l staré 20 minut.

**Požadovaný assert contract:** Žádné oznámení s ID 2.

**Meze:** Zkouší se jediné stáří. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-99d839e5f54b7e7f"></a>
#### 6.11 Souběžné volání z více izolátů dá jediný alarm

**ID:** `SYMBOL-99d839e5f54b7e7f` · **Volání `test`:** ř. 216 · **Callback:** `217–231` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `dva isoláty těsně po sobě (FGS + WorkManager / popředí) ⇒ 1 alarm`

**Příprava:** Předvolby s předchozí hodnotou 3,6 mmol/l pro `_zdroj` i `dexcom_share` a posledním alarmem před 16 minutami; měření 3,5 mmol/l, za 5 ms 3,5 mmol/l ze zdroje `dexcom_share` a za dalších 5 ms 3,4 mmol/l.

**Požadovaný assert contract:** Celkem je právě 1 oznámení s ID 2.

**Meze:** Izoláty FGS, WorkManager a popředí z názvu se nespouštějí; volání jdou postupně v jednom izolátu. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-9ba763fa61b10d75"></a>
#### 6.12 Vypnutý nízký alarm nic neukáže

**ID:** `SYMBOL-9ba763fa61b10d75` · **Volání `test`:** ř. 233 · **Callback:** `233–243` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `lowEnabled = false ⇒ NIC`

**Příprava:** Předvolby ze [`_zaklad`](#symbol-a313a469e2fbb300) s `nizkaZapnuta: false`, předchozí hodnotou 3,6 mmol/l a posledním alarmem před 40 minutami; měření 3,1 mmol/l.

**Požadovaný assert contract:** Žádné oznámení s ID 2.

**Meze:** Ostatní ID oznámení se nekontrolují. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md).

<a id="symbol-973b455325cab016"></a>
#### 6.13 Vysoká glykémie se neopakuje

**ID:** `SYMBOL-973b455325cab016` · **Volání `test`:** ř. 245 · **Callback:** `245–255` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `⛔ VYSOKÁ glykémie se NEopakuje (trvale nad prahem 30 min)`

**Příprava:** Předvolby s předchozí hodnotou 12,0 mmol/l a posledním vysokým alarmem `bgcgm_alarm_shown_high_ts` před 30 minutami; měření 12,4 mmol/l.

**Požadovaný assert contract:** Žádné oznámení s ID 1 ani s ID 2.

**Meze:** „Trvale nad prahem 30 min“ představuje jen razítko posledního vysokého alarmu a předchozí hodnota; zkouší se jediné měření. Vazba: karta opakování se týká nízkého prahového alarmu; případ jen dokládá chování vysokého alarmu nad stejnou cestou, výpočet ani prahy nehodnotí.

<a id="symbol-de5080ebc8ebbe61"></a>
#### 6.14 Překročení vysokého prahu se ukáže jako dosud

**ID:** `SYMBOL-de5080ebc8ebbe61` · **Volání `test`:** ř. 257 · **Callback:** `257–270` · **Skupina:** [`main.@group:2`](#symbol-d4f7ff3f3af0220c) · **Původní název:** `vysoká glykémie: překročení cinkne jako dřív (beze změny)`

**Příprava:** Předvolby s předchozí hodnotou 9,5 mmol/l; měření 10,6 mmol/l.

**Požadovaný assert contract:** Právě 1 oznámení s ID 1, titulek „⬆️ Vysoká glykémie“, text „Aktuální hodnota: 10,6 mmol/L (práh 10,0)“, kanál `cgm_alarm_high` a bez kategorie (`null`).

**Meze:** Jde o pozorování argumentů pluginu, ne o zvuk na zařízení. Vazba: karta opakování se týká nízkého prahového alarmu; případ jen dokládá chování vysokého alarmu nad stejnou cestou, výpočet ani prahy nehodnotí.

### Vlastní pomocné definice a registrace

<a id="symbol-958c72b4daaa490e"></a>
#### `_sId`

**ID:** `SYMBOL-958c72b4daaa490e` · **Umístění:** `33–34` · **Role:** pomocná definice

Vrátí z `_ukazano` přes filtr [`_sId.@where:1`](#symbol-b7c668e82e1dfef2) seznam zaznamenaných oznámení se zadaným ID. Podle výskytu jména ve zdroji ho používá 8 z 14 případů modulu (č. 6.7, 6.8, 6.9, 6.10, 6.11, 6.12, 6.13, 6.14).

<a id="symbol-7fb78814e644eb5c"></a>
#### `_predMin`

**ID:** `SYMBOL-7fb78814e644eb5c` · **Umístění:** `36–38` · **Role:** pomocná definice

Vrátí čas v milisekundách od epochy, který je zadaný počet minut před aktuálním časem. Podle výskytu jména ve zdroji ho používá 6 z 14 případů modulu (č. 6.8, 6.9, 6.10, 6.11, 6.12, 6.13); dále helper [`_posunCas`](#symbol-24146f66cf43bef4).

<a id="symbol-a313a469e2fbb300"></a>
#### `_zaklad`

**ID:** `SYMBOL-a313a469e2fbb300` · **Umístění:** `40–52` · **Role:** pomocná definice

Vrátí mapu předvoleb: dolní práh `_prah`, horní práh `_vysokyPrah`, zapnutí nízkého alarmu (výchozí `true`), razítko výzvy k léčbě `bgcgm_last_rescue_prompt_ts` na aktuální čas a doplňkové položky `navic`. Komentář ř. 48–49 uvádí, že výzva k léčbě s ID 21 je tím utlumená. Podle výskytu jména ve zdroji ho používá 8 z 14 případů modulu (č. 6.7, 6.8, 6.9, 6.10, 6.11, 6.12, 6.13, 6.14).

<a id="symbol-a09630d8b6197476"></a>
#### `_mereni`

**ID:** `SYMBOL-a09630d8b6197476` · **Umístění:** `54–59` · **Role:** pomocná definice

Zavolá `BackgroundCgmService.checkGlucoseAlarm` se zadanou hodnotou, časem měření zadaný počet minut před aktuálním časem (výchozí 0) a zdrojem (výchozí `_zdroj`). Podle výskytu jména ve zdroji ho používá 8 z 14 případů modulu (č. 6.7, 6.8, 6.9, 6.10, 6.11, 6.12, 6.13, 6.14).

<a id="symbol-24146f66cf43bef4"></a>
#### `_posunCas`

**ID:** `SYMBOL-24146f66cf43bef4` · **Umístění:** `61–67` · **Role:** pomocná definice

Doc komentář na ř. 61, deklarace na ř. 62. Zapíše do předvoleb `BackgroundCgmService.lowAlarmShownTsKey` čas z [`_predMin`](#symbol-7fb78814e644eb5c) a počká 5 ms, aby další čas měření byl novější (komentář ř. 65). Podle výskytu jména ve zdroji ho používají 2 z 14 případů modulu (č. 6.7, 6.9).

<a id="symbol-ef37127ff900d514"></a>
#### `main`

**ID:** `SYMBOL-ef37127ff900d514` · **Umístění:** `69–272` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje `setUp`, `tearDown` a 2 skupiny; volajícím je testovací framework.

<a id="symbol-f70730828442714d"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-f70730828442714d` · **Volání:** ř. 72 · **Umístění:** `72–81` · **Role:** registrační kořen

Před každým případem vyprázdní `_ukazano` a nastaví na kanálu pluginu obsluhu [`main.@setUp:1.@setMockMethodCallHandler:1`](#symbol-69d89699eef4fb72).

<a id="symbol-64d7ff28653dca5a"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-64d7ff28653dca5a` · **Volání:** ř. 83 · **Umístění:** `83–86` · **Role:** registrační kořen

Po každém případu obsluhu kanálu pluginu zruší.

<a id="symbol-0402a376ba035d2a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-0402a376ba035d2a` · **Volání:** ř. 88 · **Umístění:** `88–145` · **Role:** registrační kořen

Skupina `⭐ E3 B — čisté rozhodnutí lowAlarmRepeatDue` registruje 6 případů (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6) a definuje lokální funkce [`main.@group:1.pred`](#symbol-faa78abb6ee80d63), [`main.@group:1.due`](#symbol-5a6cd46532763d93). Deklaruje pevný čas `ted` (18. 10. 2026 ve 3 h místního času v milisekundách).

<a id="symbol-faa78abb6ee80d63"></a>
#### `main.@group:1.pred`

**ID:** `SYMBOL-faa78abb6ee80d63` · **Umístění:** `90` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-0402a376ba035d2a)

Lokální funkce skupiny: `ted` minus zadaný počet minut v milisekundách. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používá ho helper [`main.@group:1.due`](#symbol-5a6cd46532763d93).

<a id="symbol-5a6cd46532763d93"></a>
#### `main.@group:1.due`

**ID:** `SYMBOL-5a6cd46532763d93` · **Umístění:** `91–104` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-0402a376ba035d2a)

Lokální funkce skupiny: zavolá `lowAlarmRepeatDue` s předchozí hodnotou (výchozí 3,8 mmol/l), hodnotou (výchozí 3,6 mmol/l), prahem `_prah`, posledním alarmem před zadaným počtem minut (výchozí 15) z [`main.@group:1.pred`](#symbol-faa78abb6ee80d63), časem `ted` a časem měření (výchozí 0 minut zpět, `null` = chybí). Podle výskytu jména ve zdroji ho používají 4 z 14 případů modulu (č. 6.2, 6.3, 6.4, 6.5).

<a id="symbol-d4f7ff3f3af0220c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d4f7ff3f3af0220c` · **Volání:** ř. 147 · **Umístění:** `147–271` · **Role:** registrační kořen

Skupina `⭐ E3 B — skutečný checkGlucoseAlarm (podmínky auditora)` registruje 8 případů (č. 6.7, 6.8, 6.9, 6.10, 6.11, 6.12, 6.13, 6.14).

## Modul 7: `user_settings_service_test.dart`

**Zdroj:** `mobile/test/core/services/user_settings_service_test.dart`

Případy volají [`UserSettingsService`](../mobile/mistni-nastaveni.md#symbol-9a14c3b6f142674a) nad atrapou trezoru [`MockFlutterSecureStorage`](#symbol-9a40ccd396c98b66) (`mocktail`), kterou `setUp` založí před každým případem. Každý případ nastaví stub čtení, zápisu nebo mazání jednoho klíče a ověří vrácenou hodnotu nebo volání atrapy. Prahy glykémie jsou v mmol/l; nic se nevyhodnocuje. Komentář ř. 74–80 zdůvodňuje výchozí cílové pásmo 3,9–10,0 mmol/l mezinárodním konsenzem a uvádí, že očekávání jsou schválně zapsaná číslem; komentář ř. 228–230 zdůvodňuje výchozí tmavý motiv. Obojí je tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-0b68fe24d3a7f4ed"></a>
#### 7.1 Bez uložené hodnoty není průvodce dokončený

**ID:** `SYMBOL-0b68fe24d3a7f4ed` · **Volání `test`:** ř. 20 · **Callback:** `20–25` · **Skupina:** [`main.@group:1.@group:1`](#symbol-e3432c9a084b0fb1) · **Původní název:** `returns false when not set`

**Příprava:** Stub [`main.@group:1.@group:1.@test:1.@when:1`](#symbol-6b84a835e3feeaf2) čtení `wizard_completed` s odpovědí `null`.

**Požadovaný assert contract:** `isWizardCompleted()` vrátí `false`.

**Meze:** Jiné uložené texty než `true` se nezkoušejí. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-57a5c5570ce71e1c"></a>
#### 7.2 Uložené `true` znamená dokončený průvodce

**ID:** `SYMBOL-57a5c5570ce71e1c` · **Volání `test`:** ř. 27 · **Callback:** `27–32` · **Skupina:** [`main.@group:1.@group:1`](#symbol-e3432c9a084b0fb1) · **Původní název:** `returns true when set to true`

**Příprava:** Stub čtení `wizard_completed` s odpovědí `true`.

**Požadovaný assert contract:** `isWizardCompleted()` vrátí `true`.

**Meze:** Zkouší se jediná hodnota. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-cee54df6bef93905"></a>
#### 7.3 `setWizardCompleted` zapíše příznak do trezoru

**ID:** `SYMBOL-cee54df6bef93905` · **Volání `test`:** ř. 34 · **Callback:** `34–47` · **Skupina:** [`main.@group:1.@group:1`](#symbol-e3432c9a084b0fb1) · **Původní název:** `setWizardCompleted writes to storage`

**Příprava:** Stub zápisu libovolného klíče a hodnoty; `setWizardCompleted(true)`.

**Požadovaný assert contract:** Ověření [`main.@group:1.@group:1.@test:3.@verify:1`](#symbol-8be104fbd5528447): zápis `wizard_completed` s hodnotou `true` proběhl právě 1×.

**Meze:** Zápis hodnoty `false` se nezkouší. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-d25975ae5a0a4bf0"></a>
#### 7.4 `resetWizard` smaže příznak

**ID:** `SYMBOL-d25975ae5a0a4bf0` · **Volání `test`:** ř. 49 · **Callback:** `49–56` · **Skupina:** [`main.@group:1.@group:1`](#symbol-e3432c9a084b0fb1) · **Původní název:** `resetWizard deletes the flag`

**Příprava:** Stub mazání libovolného klíče; `resetWizard()`.

**Požadovaný assert contract:** Mazání `wizard_completed` proběhlo právě 1×.

**Meze:** Jiné účinky resetu se nekontrolují. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-45308ed5a2856bda"></a>
#### 7.5 Výchozí jazyk je `cs`

**ID:** `SYMBOL-45308ed5a2856bda` · **Volání `test`:** ř. 60 · **Callback:** `60–65` · **Skupina:** [`main.@group:1.@group:2`](#symbol-4b8a78e7ed7f5fe3) · **Původní název:** `language defaults to cs`

**Příprava:** Stub čtení `user_language` s odpovědí `null`.

**Požadovaný assert contract:** `getLanguage()` vrátí `cs`.

**Meze:** Jazyk zařízení se nečte. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-4f6d7c178bdc73ee"></a>
#### 7.6 Výchozí jednotka glykémie je `mmol/L`

**ID:** `SYMBOL-4f6d7c178bdc73ee` · **Volání `test`:** ř. 67 · **Callback:** `67–72` · **Skupina:** [`main.@group:1.@group:2`](#symbol-4b8a78e7ed7f5fe3) · **Původní název:** `glucose unit defaults to mmol/L`

**Příprava:** Stub čtení `glucose_unit` s odpovědí `null`.

**Požadovaný assert contract:** `getGlucoseUnit()` vrátí `mmol/L`.

**Meze:** Převod jednotek se nezkouší. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-f61ee8d03955c596"></a>
#### 7.7 Výchozí dolní hranice cílového pásma je 3,9 mmol/l a shoduje se s prahem hypo alarmu

**ID:** `SYMBOL-f61ee8d03955c596` · **Volání `test`:** ř. 81 · **Callback:** `81–92` · **Skupina:** [`main.@group:1.@group:2`](#symbol-4b8a78e7ed7f5fe3) · **Původní název:** `glucose target low defaults to 3.9 (TIR konsenzus)`

**Příprava:** Stub čtení `glucose_target_low` s odpovědí `null`.

**Požadovaný assert contract:** `getGlucoseTargetLow()` vrátí 3,9 mmol/l; konstanta `UserSettingsService.defaultGlucoseTargetLow` je 3,9 mmol/l a `defaultAlarmHypoThreshold` se jí rovná.

**Meze:** Že `PrefKeys.defaultLowThreshold` je jediné místo, odkud hodnota pochází, uvádí jen komentář; případ `PrefKeys` nečte. Vazba: [CALC-LOCAL-TARGET-HEURISTIC](../../technika/mistni-nastaveni.md).

<a id="symbol-4e1336d901112f44"></a>
#### 7.8 Výchozí horní hranice cílového pásma je 10,0 mmol/l a shoduje se s prahem hyper alarmu

**ID:** `SYMBOL-4e1336d901112f44` · **Volání `test`:** ř. 94 · **Callback:** `94–104` · **Skupina:** [`main.@group:1.@group:2`](#symbol-4b8a78e7ed7f5fe3) · **Původní název:** `glucose target high defaults to 10.0 (TIR konsenzus)`

**Příprava:** Stub čtení `glucose_target_high` s odpovědí `null`.

**Požadovaný assert contract:** `getGlucoseTargetHigh()` vrátí 10,0 mmol/l; `defaultGlucoseTargetHigh` je 10,0 mmol/l a `defaultAlarmHyperThreshold` se jí rovná.

**Meze:** Jako v případu 7.7 se `PrefKeys` nečte. Vazba: [CALC-LOCAL-TARGET-HEURISTIC](../../technika/mistni-nastaveni.md).

<a id="symbol-4629ec00ec4f5372"></a>
#### 7.9 Výchozí typ pera je `none`

**ID:** `SYMBOL-4629ec00ec4f5372` · **Volání `test`:** ř. 106 · **Callback:** `106–111` · **Skupina:** [`main.@group:1.@group:2`](#symbol-4b8a78e7ed7f5fe3) · **Původní název:** `pen type defaults to none`

**Příprava:** Stub čtení `pen_type` s odpovědí `null`.

**Požadovaný assert contract:** `getPenType()` vrátí `none`.

**Meze:** Zkouší se jediný stav. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-c9ab6a3dece350d9"></a>
#### 7.10 Výchozí typ senzoru je `none`

**ID:** `SYMBOL-c9ab6a3dece350d9` · **Volání `test`:** ř. 113 · **Callback:** `113–118` · **Skupina:** [`main.@group:1.@group:2`](#symbol-4b8a78e7ed7f5fe3) · **Původní název:** `sensor type defaults to none`

**Příprava:** Stub čtení `sensor_type` s odpovědí `null`.

**Požadovaný assert contract:** `getSensorType()` vrátí `none`.

**Meze:** Zkouší se jediný stav. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-8263b561949cf73f"></a>
#### 7.11 `setLanguage` zapíše jazyk do trezoru

**ID:** `SYMBOL-8263b561949cf73f` · **Volání `test`:** ř. 122 · **Callback:** `122–135` · **Skupina:** [`main.@group:1.@group:3`](#symbol-8ccb8379c1231d17) · **Původní název:** `setLanguage writes to storage`

**Příprava:** Stub zápisu libovolného klíče; `setLanguage(en)`.

**Požadovaný assert contract:** Zápis `user_language` s hodnotou `en` proběhl právě 1×.

**Meze:** Jiné jazyky se nezkoušejí. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-6881468c44933c54"></a>
#### 7.12 `setSensorType` zapíše typ senzoru

**ID:** `SYMBOL-6881468c44933c54` · **Volání `test`:** ř. 137 · **Callback:** `137–150` · **Skupina:** [`main.@group:1.@group:3`](#symbol-8ccb8379c1231d17) · **Původní název:** `setSensorType writes to storage`

**Příprava:** Stub zápisu libovolného klíče; `setSensorType(libre3)`.

**Požadovaný assert contract:** Zápis `sensor_type` s hodnotou `libre3` proběhl právě 1×.

**Meze:** Zkouší se jediný typ. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-1ce67c2f6c0e51c2"></a>
#### 7.13 `setGlucoseTargetLow` zapíše hranici jako text

**ID:** `SYMBOL-1ce67c2f6c0e51c2` · **Volání `test`:** ř. 152 · **Callback:** `152–165` · **Skupina:** [`main.@group:1.@group:3`](#symbol-8ccb8379c1231d17) · **Původní název:** `setGlucoseTargetLow writes to storage`

**Příprava:** Stub zápisu libovolného klíče; `setGlucoseTargetLow(4.0)` (mmol/l).

**Požadovaný assert contract:** Zápis `glucose_target_low` s textem `4.0` proběhl právě 1×.

**Meze:** Formát jiných čísel se nezkouší. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-c014a36f6c7c1ede"></a>
#### 7.14 Uložená hranice se načte jako číslo

**ID:** `SYMBOL-c014a36f6c7c1ede` · **Volání `test`:** ř. 167 · **Callback:** `167–172` · **Skupina:** [`main.@group:1.@group:3`](#symbol-8ccb8379c1231d17) · **Původní název:** `getGlucoseTargetLow parses stored value`

**Příprava:** Stub čtení `glucose_target_low` s odpovědí `4.2`.

**Požadovaný assert contract:** `getGlucoseTargetLow()` vrátí 4,2 (mmol/l).

**Meze:** Zkouší se jediná hodnota. Vazba: [CALC-LOCAL-TARGET-HEURISTIC](../../technika/mistni-nastaveni.md).

<a id="symbol-aefab724d421712c"></a>
#### 7.15 Nečitelná hodnota hranice dá výchozí hodnotu

**ID:** `SYMBOL-aefab724d421712c` · **Volání `test`:** ř. 174 · **Callback:** `174–182` · **Skupina:** [`main.@group:1.@group:3`](#symbol-8ccb8379c1231d17) · **Původní název:** `getGlucoseTargetLow returns default for invalid string`

**Příprava:** Stub čtení `glucose_target_low` s odpovědí `not_a_number`.

**Požadovaný assert contract:** `getGlucoseTargetLow()` vrátí `defaultGlucoseTargetLow`.

**Meze:** Hodnota konstanty se tu nečte; je v případu 7.7. Vazba: [CALC-LOCAL-TARGET-HEURISTIC](../../technika/mistni-nastaveni.md).

<a id="symbol-04ff7f9bf96a7eed"></a>
#### 7.16 Hypo alarm je bez uložené hodnoty zapnutý

**ID:** `SYMBOL-04ff7f9bf96a7eed` · **Volání `test`:** ř. 186 · **Callback:** `186–191` · **Skupina:** [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7) · **Původní název:** `alarm hypo enabled defaults to true (null = on)`

**Příprava:** Stub čtení `alarm_hypo_enabled` s odpovědí `null`.

**Požadovaný assert contract:** `isAlarmHypoEnabled()` vrátí `true`.

**Meze:** Zkouší se jen chybějící hodnota. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-820e3872ea7ee505"></a>
#### 7.17 Uložené `false` hypo alarm vypne

**ID:** `SYMBOL-820e3872ea7ee505` · **Volání `test`:** ř. 193 · **Callback:** `193–198` · **Skupina:** [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7) · **Původní název:** `alarm hypo enabled returns false when stored`

**Příprava:** Stub čtení `alarm_hypo_enabled` s odpovědí `false`.

**Požadovaný assert contract:** `isAlarmHypoEnabled()` vrátí `false`.

**Meze:** Jiné texty se nezkoušejí. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-1574e42839efade9"></a>
#### 7.18 Výchozí práh hypo alarmu je 3,9 mmol/l

**ID:** `SYMBOL-1574e42839efade9` · **Volání `test`:** ř. 200 · **Callback:** `200–205` · **Skupina:** [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7) · **Původní název:** `alarm hypo threshold defaults to 3.9`

**Příprava:** Stub čtení `alarm_hypo_threshold` s odpovědí `null`.

**Požadovaný assert contract:** `getAlarmHypoThreshold()` vrátí 3,9 mmol/l.

**Meze:** Alarm se nespouští. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-0fa236cd9cb7d180"></a>
#### 7.19 Výchozí práh hyper alarmu je 10,0 mmol/l

**ID:** `SYMBOL-0fa236cd9cb7d180` · **Volání `test`:** ř. 207 · **Callback:** `207–212` · **Skupina:** [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7) · **Původní název:** `alarm hyper threshold defaults to 10.0`

**Příprava:** Stub čtení `alarm_hyper_threshold` s odpovědí `null`.

**Požadovaný assert contract:** `getAlarmHyperThreshold()` vrátí 10,0 mmol/l.

**Meze:** Alarm se nespouští. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-53a63a6b0f21882c"></a>
#### 7.20 Hlášení pádů je ve výchozím stavu vypnuté

**ID:** `SYMBOL-53a63a6b0f21882c` · **Volání `test`:** ř. 214 · **Callback:** `214–219` · **Skupina:** [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7) · **Původní název:** `crash reporting defaults to false`

**Příprava:** Stub čtení `crash_reporting_enabled` s odpovědí `null`.

**Požadovaný assert contract:** `isCrashReportingEnabled()` vrátí `false`.

**Meze:** Souhlas na obrazovce se nezkouší. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-bf59180ae7e954fe"></a>
#### 7.21 Biometrické přihlášení je ve výchozím stavu vypnuté

**ID:** `SYMBOL-bf59180ae7e954fe` · **Volání `test`:** ř. 221 · **Callback:** `221–226` · **Skupina:** [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7) · **Původní název:** `biometric auth defaults to false`

**Příprava:** Stub čtení `biometric_auth_enabled` s odpovědí `null`.

**Požadovaný assert contract:** `isBiometricAuthEnabled()` vrátí `false`.

**Meze:** Zkouší se jediný stav. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-f1ea5b6767b67e65"></a>
#### 7.22 Výchozí motiv je tmavý

**ID:** `SYMBOL-f1ea5b6767b67e65` · **Volání `test`:** ř. 231 · **Callback:** `231–236` · **Skupina:** [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7) · **Původní název:** `theme mode defaults to dark (dark-first design)`

**Příprava:** Stub čtení `theme_mode` s odpovědí `null`.

**Požadovaný assert contract:** `getThemeMode()` vrátí `dark`.

**Meze:** Odkaz komentáře na `UserSettingsService.defaultThemeMode` případ nečte. Vazba: případ ověřuje čtení, zápis nebo výchozí hodnotu jednoho nastavení přes atrapu trezoru; prahy se jen čtou, nevyhodnocují.

<a id="symbol-6cc93f4ad8ff60e6"></a>
#### 7.23 Vyřazená jednotka

**ID:** `SYMBOL-6cc93f4ad8ff60e6` · **Poslední poloha:** `238–243` (revize `70257056e`) · **Jméno:** `main.@group:1.@group:4.@test:8`

Jednotka s tímto jménem na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral ze souboru registraci téhož druhu a následující registrace se posunuly o jedno jméno níž. Identita zůstává kvůli stabilním odkazům; poloha platí pro revizi `70257056e`.

### Vlastní pomocné definice a registrace

<a id="symbol-9a40ccd396c98b66"></a>
#### `MockFlutterSecureStorage`

**ID:** `SYMBOL-9a40ccd396c98b66` · **Umístění:** `7` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `FlutterSecureStorage`. Podle výskytu jména ve zdroji ho žádný z 22 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-66c92113ada1bcf1), [`main.@setUp:1`](#symbol-698c7ef293c46961).

<a id="symbol-66c92113ada1bcf1"></a>
#### `main`

**ID:** `SYMBOL-66c92113ada1bcf1` · **Umístění:** `9–239` · **Role:** registrační kořen

Registrační kořen: deklaruje atrapu `mockStorage` a službu `service`. Lokální `void main()` registruje `setUp` a 1 skupinu; volajícím je testovací framework.

<a id="symbol-698c7ef293c46961"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-698c7ef293c46961` · **Volání:** ř. 13 · **Umístění:** `13–16` · **Role:** registrační kořen

Před každým případem založí novou atrapu [`MockFlutterSecureStorage`](#symbol-9a40ccd396c98b66) a `UserSettingsService` nad ní.

<a id="symbol-730b4bc4d2a3e312"></a>
#### `main.@group:1`

**ID:** `SYMBOL-730b4bc4d2a3e312` · **Volání:** ř. 18 · **Umístění:** `18–238` · **Role:** registrační kořen

Skupina `UserSettingsService` registruje vnořené skupiny [`main.@group:1.@group:1`](#symbol-e3432c9a084b0fb1), [`main.@group:1.@group:2`](#symbol-4b8a78e7ed7f5fe3), [`main.@group:1.@group:3`](#symbol-8ccb8379c1231d17), [`main.@group:1.@group:4`](#symbol-0ce1a2ee1130a8d7).

<a id="symbol-e3432c9a084b0fb1"></a>
#### `main.@group:1.@group:1`

**ID:** `SYMBOL-e3432c9a084b0fb1` · **Volání:** ř. 19 · **Umístění:** `19–57` · **Role:** registrační kořen

Skupina `wizard completed flag` registruje 4 případy (č. 7.1, 7.2, 7.3, 7.4).

<a id="symbol-4b8a78e7ed7f5fe3"></a>
#### `main.@group:1.@group:2`

**ID:** `SYMBOL-4b8a78e7ed7f5fe3` · **Volání:** ř. 59 · **Umístění:** `59–119` · **Role:** registrační kořen

Skupina `default values` registruje 6 případů (č. 7.5, 7.6, 7.7, 7.8, 7.9, 7.10). Před případem 7.7 je komentář ř. 74–80 o výchozím cílovém pásmu.

<a id="symbol-8ccb8379c1231d17"></a>
#### `main.@group:1.@group:3`

**ID:** `SYMBOL-8ccb8379c1231d17` · **Volání:** ř. 121 · **Umístění:** `121–183` · **Role:** registrační kořen

Skupina `save and load` registruje 5 případů (č. 7.11, 7.12, 7.13, 7.14, 7.15).

<a id="symbol-0ce1a2ee1130a8d7"></a>
#### `main.@group:1.@group:4`

**ID:** `SYMBOL-0ce1a2ee1130a8d7` · **Volání:** ř. 185 · **Umístění:** `185–237` · **Role:** registrační kořen

Skupina `alarm defaults` registruje 7 případů (č. 7.16, 7.17, 7.18, 7.19, 7.20, 7.21, 7.22). Před posledním případem je komentář ř. 228–230 o výchozím motivu.

## Modul 8: `v4_20_rozhodnuti_2026_09_26_test.dart`

**Zdroj:** `mobile/test/core/services/v4_20_rozhodnuti_2026_09_26_test.dart`

Skupina 1 volá [`NotificationCenter.tapTargetFor`](../mobile/prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) a `tapTargetForType`, plánuje pizza připomínku přes [`PizzaEffectReminderService`](../mobile/pizza-pripominky.md#symbol-17ad543c9bf9b5b8) s atrapou brány [`_FakeGateway`](#symbol-9db4fe9b5a6825a3) a doručuje ji frontou `ScheduledNotificationQueue`. Skupina 2 vykresluje widget [`MorningStrainBadgeView`](../mobile/prehled-oura-a-iob.md#symbol-d91205b125455899) v české lokalizaci nad výsledkem `MorningStrainResult.fromJson`. Předvolby jsou mockované. Soubor importuje sdílený pomocník `test/helpers/mock_user_settings_service.dart` mimo tuto dávku a z něj registruje fallbacky přes `setUpAll`. Doc komentář před `main` (ř. 18–32) popisuje rozhodnutí O105 a O110 a uvádí, že dávka se z oznámení sama neuloží ani nepředvyplní. Tvrdí také, že každý test by na kódu před V4-20 spadl a proč, je u testu; takovou poznámku ale nemají případy 8.6, 8.7 a 8.8 (případy 8.2 a 8.3 kryje komentář ř. 74–75 nad lokální funkcí `naplanovat`). Hlavička tu kódu odporuje; platí kód (FIND-D3-1941). Obsah poznámek „Dnes by spadl“ je historie.

### Dohledatelné test cases

<a id="symbol-9354b8f124745ade"></a>
#### 8.1 Payload pizza připomínky vede na zápis dávky, i v režimu dávky přes NFC

**ID:** `SYMBOL-9354b8f124745ade` · **Volání `test`:** ř. 56 · **Callback:** `56–72` · **Skupina:** [`main.@group:1`](#symbol-69ec6ebd302579db) · **Původní název:** `payload pizza ⇒ zápis dávky (i v režimu „dávka přes NFC")`

**Příprava:** Payload z [`main.@group:1.p`](#symbol-0867088fb5a1bedf) s `kind` `pizza_effect`; zvlášť s `doseAfter: nfc`. Pro srovnání payload `post_meal` a typ kanálu `glucose_alerts`.

**Požadovaný assert contract:** `tapTargetFor` vrátí pro pizzu bez režimu i s režimem NFC `NotifTapTarget.zapisDavky`; pro `post_meal` vrátí `null` a `tapTargetForType(glucose_alerts)` vrátí `null`.

**Meze:** Otevření obrazovky zápisu dávky se nespouští; jde jen o vrácený cíl. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md#cile-a-start).

<a id="symbol-7778be8d0ff84a89"></a>
#### 8.2 Budík operačního systému nese `kind` a klepnutí vede na zápis dávky

**ID:** `SYMBOL-7778be8d0ff84a89` · **Volání `test`:** ř. 90 · **Callback:** `90–98` · **Skupina:** [`main.@group:1`](#symbol-69ec6ebd302579db) · **Původní název:** `OS budík nese kind ⇒ klepnutí vede na zápis dávky`

**Příprava:** Atrapa [`_FakeGateway`](#symbol-9db4fe9b5a6825a3) s povolenými budíky; [`main.@group:1.naplanovat`](#symbol-c852b95ab512a135) naplánuje pizza připomínku.

**Požadovaný assert contract:** Budík s ID 30 je naplánovaný na čas vrácený plánováním a `tapTargetFor` jeho payloadu vrátí `zapisDavky`.

**Meze:** ID 30 je hodnota pozorovaná na atrapě; zda je to jediné ID pizza budíku, případ nečte. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md#cile-a-start), [CALC-PIZZA-PLAN-TIME](../../technika/pizza-pripominky.md#planovany-cas).

<a id="symbol-71d326ba750723c0"></a>
#### 8.3 Bez oprávnění k budíku doručí připomínku fronta a i ta nese `kind`

**ID:** `SYMBOL-71d326ba750723c0` · **Volání `test`:** ř. 100 · **Callback:** `101–117` · **Skupina:** [`main.@group:1`](#symbol-69ec6ebd302579db) · **Původní název:** `bez budíku (chybí oprávnění) doručí smyčka — i ta nese kind`

**Příprava:** Atrapa [`_FakeGateway`](#symbol-9db4fe9b5a6825a3) s `canSchedule: false`; [`main.@group:1.naplanovat`](#symbol-c852b95ab512a135), pak `ScheduledNotificationQueue.drain` s časem 1 minutu po plánovaném času.

**Požadovaný assert contract:** Žádný budík se nenaplánoval, ukázalo se oznámení s ID 30 a `tapTargetFor` jeho payloadu vrátí `zapisDavky`.

**Meze:** Fronta se spouští přímo s pevným časem; skutečná periodická obsluha se nezkouší. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md#cile-a-start).

<a id="symbol-3be89d62c3bc2a2b"></a>
#### 8.4 Pizza ze staršího buildu bez `kind` vede podle kanálu také na zápis dávky

**ID:** `SYMBOL-3be89d62c3bc2a2b` · **Volání `test`:** ř. 121 · **Callback:** `122–147` · **Skupina:** [`main.@group:1`](#symbol-69ec6ebd302579db) · **Původní název:** `pizza ze STARŠÍHO buildu (payload bez kind) ⇒ podle kanálu také zápis dávky`

**Příprava:** Předvolby s historií oznámení: záznam `h-pizza` typu `pizza_effect_reminder` s textem „Doporučeno: 4.0 U“ a payloadem jen s `histId`; čekající klepnutí na tento záznam s aktuálním časem.

**Požadovaný assert contract:** `NotificationCenter.consumePendingTap()` vrátí klepnutí s cílem `zapisDavky` a `tapTargetForType(pizza_effect_reminder)` vrátí `zapisDavky`.

**Meze:** Dávka 4,0 U je jen text v historii; nic se nepočítá ani nepředvyplňuje. Vazba: [CALC-NOTIF-TAP-ROUTE](../../technika/historie-a-klepnuti.md#cile-a-start), [CALC-NOTIF-TAP-STATE](../../technika/historie-a-klepnuti.md#cekajici-klepnuti).

<a id="symbol-47ca0ff7c7c5e4bf"></a>
#### 8.5 Starší server pošle skóre se 2 chybějícími složkami a odznak se neukáže

**ID:** `SYMBOL-47ca0ff7c7c5e4bf` · **Volání `testWidgets`:** ř. 175 · **Callback:** `176–186` · **Skupina:** [`main.@group:2`](#symbol-e5d8abec947763e1) · **Původní název:** `starší server pošle skóre se 2 chybějícími ⇒ badge není`

**Příprava:** Widget z [`main.@group:2.app`](#symbol-13f13ce287ba27eb) nad výsledkem z [`main.@group:2.vysledek`](#symbol-9d77baacd37f0762) s chybějícími složkami `temperature` a `readiness`.

**Požadovaný assert contract:** Nenajde se žádný text obsahující „Ranní predikce“ ani „25/100“.

**Meze:** Zkouší se jen 2 chybějící složky. Vazba: případ ověřuje zobrazení odznaku ranní predikce podle počtu chybějících složek; skóre se tu nepočítá.

<a id="symbol-de647f136cbbc73d"></a>
#### 8.6 S 1 chybějící složkou se odznak ukáže s poznámkou

**ID:** `SYMBOL-de647f136cbbc73d` · **Volání `testWidgets`:** ř. 188 · **Callback:** `189–199` · **Skupina:** [`main.@group:2`](#symbol-e5d8abec947763e1) · **Původní název:** `jedna chybějící složka ⇒ badge + „Chybí: teplota"`

**Příprava:** Widget z [`main.@group:2.app`](#symbol-13f13ce287ba27eb) nad výsledkem z [`main.@group:2.vysledek`](#symbol-9d77baacd37f0762) s chybějící složkou `temperature`.

**Požadovaný assert contract:** Právě 1 widget s textem „Ranní predikce: 25/100“ a 1 s textem „Chybí: teplota“.

**Meze:** Jiné názvy složek se nezkoušejí. Vazba: případ ověřuje zobrazení odznaku ranní predikce podle počtu chybějících složek; skóre se tu nepočítá.

<a id="symbol-c8196ba4f17754d0"></a>
#### 8.7 Nový server pošle `available: false` a odznak se neukáže

**ID:** `SYMBOL-c8196ba4f17754d0` · **Volání `testWidgets`:** ř. 201 · **Callback:** `202–213` · **Skupina:** [`main.@group:2`](#symbol-e5d8abec947763e1) · **Původní název:** `nový server: available false + too_many_unknown_components ⇒ badge není, nic nespadne`

**Příprava:** Výsledek `MorningStrainResult.fromJson` s `available: false`, důvodem `too_many_unknown_components` a 2 chybějícími složkami.

**Požadovaný assert contract:** `reason` je `too_many_unknown_components`, `score` je `null` a po vykreslení se nenajde text s „Ranní predikce“.

**Meze:** Že „nic nespadne“, dokládá jen doběhnutí vykreslení. Vazba: případ ověřuje zobrazení odznaku ranní predikce podle počtu chybějících složek; skóre se tu nepočítá.

<a id="symbol-2958f9ed01f6bc4b"></a>
#### 8.8 Práh je 1 chybějící složka

**ID:** `SYMBOL-2958f9ed01f6bc4b` · **Volání `test`:** ř. 215 · **Callback:** `215–217` · **Skupina:** [`main.@group:2`](#symbol-e5d8abec947763e1) · **Původní název:** `práh je jedna složka`

**Příprava:** Konstanta `kMorningStrainMaxUnknown`.

**Požadovaný assert contract:** Rovná se 1.

**Meze:** Použití konstanty ve widgetu zkoušejí případy 8.5–8.7. Vazba: případ ověřuje zobrazení odznaku ranní predikce podle počtu chybějících složek; skóre se tu nepočítá.

### Vlastní pomocné definice a registrace

<a id="symbol-cd900685193a9a9d"></a>
#### `main`

**ID:** `SYMBOL-cd900685193a9a9d` · **Umístění:** `18–219` · **Role:** registrační kořen

Doc komentář na ř. 18–32, deklarace na ř. 33. Registrační kořen: inicializuje testovací vazbu Flutteru a předá `setUpAll` funkci `registerUserSettingsFallbacks` ze sdíleného pomocníka (registrace bez vlastní identity). Lokální `void main()` registruje `setUp`, `tearDown` a 2 skupiny; volajícím je testovací framework. Doc komentář (ř. 30–31) tvrdí, že každý test na kódu před V4-20 spadne a důvod je u testu. **Platí kód:** poznámku „Dnes by spadl“ nemají případy 8.6, 8.7 a 8.8; případy 8.2 a 8.3 kryje komentář ř. 74–75 nad `naplanovat` – FIND-D3-1941.

<a id="symbol-c6cb51df86131797"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-c6cb51df86131797` · **Volání:** ř. 38 · **Umístění:** `38–41` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a vynuluje jejich statickou instanci.

<a id="symbol-79546e88625ada9e"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-79546e88625ada9e` · **Volání:** ř. 43 · **Umístění:** `43–46` · **Role:** registrační kořen

Po každém případu zruší náhradu brány pizza připomínek a resetuje `GetIt`.

<a id="symbol-69ec6ebd302579db"></a>
#### `main.@group:1`

**ID:** `SYMBOL-69ec6ebd302579db` · **Volání:** ř. 51 · **Umístění:** `51–148` · **Role:** registrační kořen

Skupina `⭐ O105 — klepnutí na pizza notifikaci ⇒ zápis dávky` registruje 4 případy (č. 8.1, 8.2, 8.3, 8.4) a definuje lokální funkce [`main.@group:1.p`](#symbol-0867088fb5a1bedf), [`main.@group:1.naplanovat`](#symbol-c852b95ab512a135).

<a id="symbol-0867088fb5a1bedf"></a>
#### `main.@group:1.p`

**ID:** `SYMBOL-0867088fb5a1bedf` · **Umístění:** `52` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-69ec6ebd302579db)

Lokální funkce skupiny: zakóduje mapu do JSON payloadu. Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 8.1).

<a id="symbol-c852b95ab512a135"></a>
#### `main.@group:1.naplanovat`

**ID:** `SYMBOL-c852b95ab512a135` · **Umístění:** `76–88` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-69ec6ebd302579db)

Lokální funkce skupiny: nastaví předanou atrapu jako náhradu brány pizza připomínek a zavolá `PizzaEffectReminderService.scheduleForTest` s dávkou 4,0 U, odstupem 90 minut, jídlem `Pizza` zítra ve 20 h a časem teď hodinu před jídlem. Vrátí očekávaný čas připomínky zítra ve 21:30. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 8.2, 8.3).

<a id="symbol-e5d8abec947763e1"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e5d8abec947763e1` · **Volání:** ř. 156 · **Umístění:** `156–218` · **Role:** registrační kořen

Skupina `⭐ O110 — ranní predikce z půlky dat` registruje 4 případy (č. 8.5, 8.6, 8.7, 8.8) a definuje lokální funkce [`main.@group:2.vysledek`](#symbol-9d77baacd37f0762), [`main.@group:2.app`](#symbol-13f13ce287ba27eb). Deklaruje pevný čas `now` (26. 9. 2026 v 8:15). Komentář před skupinou (ř. 150–155) popisuje modelovou situaci a dřívější zobrazení.

<a id="symbol-9d77baacd37f0762"></a>
#### `main.@group:2.vysledek`

**ID:** `SYMBOL-9d77baacd37f0762` · **Umístění:** `159–165` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-e5d8abec947763e1)

Lokální funkce skupiny: mapa výsledku ranní predikce s `available: true`, skóre 25, rizikem `mild`, datem a zadaným seznamem chybějících složek. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 8.5, 8.6).

<a id="symbol-13f13ce287ba27eb"></a>
#### `main.@group:2.app`

**ID:** `SYMBOL-13f13ce287ba27eb` · **Umístění:** `167–172` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-e5d8abec947763e1)

Lokální funkce skupiny: `MaterialApp` v české lokalizaci se `Scaffold`, jehož tělem je `MorningStrainBadgeView` s předanými daty a časem `now`. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 8.5, 8.6, 8.7).

<a id="symbol-9db4fe9b5a6825a3"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-9db4fe9b5a6825a3` · **Umístění:** `221–256` · **Role:** atrapa nebo třída na oko

Atrapa `NotificationGateway`: seznam ukázaných ID, mapy ukázaných a naplánovaných specifikací a mapa časů budíků; přepínač `canSchedule` (výchozí `true`). Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 8.2, 8.3); dále helper [`main.@group:1.naplanovat`](#symbol-c852b95ab512a135).

<a id="symbol-30ac5a93b6286621"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-30ac5a93b6286621` · **Umístění:** `222` · **Role:** konstruktor třídy

Konstruktor s volitelným `canSchedule`.

<a id="symbol-c91ec4fcec0e7a8a"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-c91ec4fcec0e7a8a` · **Umístění:** `230–234` · **Role:** člen třídy

Přidá ID do ukázaných a uloží specifikaci.

<a id="symbol-ba957b4dd072cf24"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-ba957b4dd072cf24` · **Umístění:** `236–246` · **Role:** člen třídy

Bez `canSchedule` vrátí `false`; jinak uloží čas a specifikaci budíku a vrátí `true`.

<a id="symbol-fd2697dd774f74e7"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-fd2697dd774f74e7` · **Umístění:** `248–252` · **Role:** člen třídy

Odebere čas i specifikaci budíku s daným ID.

<a id="symbol-0e04fda536321981"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-0e04fda536321981` · **Umístění:** `254–255` · **Role:** člen třídy

Vrátí množinu ID naplánovaných budíků.

## Modul 9: `v4_opravy_nastaveni_2026_09_26_test.dart`

**Zdroj:** `mobile/test/core/services/v4_opravy_nastaveni_2026_09_26_test.dart`

Skupina 1 volá [`CgmPriorityServerSync`](../mobile/priority-sync-a-identita.md#symbol-b704f4382e19983a), [`WearablePriorityServerSync`](../mobile/priority-sync-a-identita.md#symbol-cf9047bdeb9a7581), `CgmSourcePreference` a [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648) nad mockovanými předvolbami a [`AppSettingsSyncService`](../mobile/obnova-nastaveni.md#symbol-ebc7a07c6fef831d) s atrapou `Dio` [`_MockDio`](#symbol-6ce5cac9088a9286). Skupina 2 volá `AppSettingsSyncService.pull`, `push` a [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e) s trezorem z [`_trezor`](#symbol-7284db6f31013fb5), jehož zápis vybraného klíče selže. Odeslání profilu, které selže, představuje [`_offline`](#symbol-b0d0455c1e462257). Konstanty `_libre` a `_dexcom` (ř. 51–58) jsou volby priority `prefer` se zdrojem `libre_linkup`, resp. `dexcom_share`, a nemají vlastní identitu. Hlavičkový komentář (ř. 1–6) jmenuje nález 2 (priorita zdrojů offline) a nález 5 (strop neúplné obnovy) a uvádí, že testy označené hvězdičkou na kódu před opravou spadnou; to je historie. Prahy glykémie jsou v mmol/l a jen se ukládají, stahují nebo odesílají.

### Dohledatelné test cases

<a id="symbol-aa39e741a714964f"></a>
#### 9.1 Volba Libre ťuknutá během stažení profilu zůstane a hypo 3,2 mmol/l z Libre vybere alarm

**ID:** `SYMBOL-aa39e741a714964f` · **Volání `test`:** ř. 96 · **Callback:** `98–142` · **Skupina:** [`main.@group:1`](#symbol-5ae3fd7e1c41fe61) · **Původní název:** `⭐ NOC: ťuknu na Libre PRÁVĚ když Senzory dostaly odpověď serveru (Dexcom) ⇒ zůstane Libre a hypo 3,2 z Libre alarmuje`

**Příprava:** Předvolby s uloženou volbou `_dexcom`. `CgmPriorityServerSync.hydrate` s `getProfile` [`main.@group:1.@test:1.@getProfile:1`](#symbol-33c3647ca0ba1c45), který uprostřed spustí [`CgmPriorityServerSync.saveAndPush`](../mobile/priority-sync-a-identita.md#symbol-e70c6f4101939021) s `_libre` a odesláním z [`_offline`](#symbol-b0d0455c1e462257) (bez čekání) a vrátí profil z [`_profilSPrioritou`](#symbol-d76305556ae020ba) s `_dexcom`. Pak se dokončí uložení volby.

**Požadovaný assert contract:** Uložená volba je `_libre` a `isPending` je `true`. `selectForAlarm` nad řádky `libre_api` 3,2 mmol/l (před 2 min) a `dexcom_share` 5,5 mmol/l (před 1 min) v čase 26. 9. 2026 ve 3 h UTC s uloženou volbou vrátí zdroj `libre_linkup` a první hodnota řady je 3,2 mmol/l.

**Meze:** Alarm se nespouští; „hypo z Libre alarmuje“ znamená jen výběr zdroje funkcí `selectForAlarm`. Souběh modeluje volání uvnitř atrapy `getProfile`. Komentář ř. 99–103 je historie. Vazba: [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md).

<a id="symbol-edca40baadd1134c"></a>
#### 9.2 Příznak čekání se zapíše dřív, než se volba uloží

**ID:** `SYMBOL-edca40baadd1134c` · **Volání `test`:** ř. 144 · **Callback:** `145–153` · **Skupina:** [`main.@group:1`](#symbol-5ae3fd7e1c41fe61) · **Původní název:** `příznak „čeká" je zapsaný dřív, než se volba uloží lokálně`

**Příprava:** `saveAndPush` s `_libre` a odesláním z [`_offline`](#symbol-b0d0455c1e462257); před čekáním na jeho výsledek se čte `isPending`.

**Požadovaný assert contract:** `isPending` je `true` ještě před dokončením.

**Meze:** Případ dokládá jen synchronní část volání do prvního `await`. Vazba: odeslání volby priority a příznak čekání nemají CALC kartu (výběr zdroje CGM popisuje CALC-CGM-MOBILE-SELECTION, tento případ ho nevolá); případ ověřuje uloženou volbu, příznak čekání a volání atrapy Dio, ne výpočet glykémie.

<a id="symbol-bf50abdd3a221104"></a>
#### 9.3 Čekající volba se dopošle při synchronizaci nastavení

**ID:** `SYMBOL-bf50abdd3a221104` · **Volání `test`:** ř. 155 · **Callback:** `157–190` · **Skupina:** [`main.@group:1`](#symbol-5ae3fd7e1c41fe61) · **Původní název:** `⭐ čekající volba se dopošle i MIMO Senzory — při syncu nastavení (AppSettingsSyncService.push)`

**Příprava:** `saveAndPush` s `_libre` a odesláním z [`_offline`](#symbol-b0d0455c1e462257); seznam `AppSettingsSyncService.prefSeededKeys` s `PrefKeys.notifLowThreshold` (záloha prahů zablokovaná); [`main.putVzdyOk`](#symbol-82eb62f5ffe54b2e); služba s atrapou `Dio` a `UserSettingsService` nad [`_trezor`](#symbol-7284db6f31013fb5). `push(force: true)`.

**Požadovaný assert contract:** Ověření [`main.@group:1.@test:3.@verify:1`](#symbol-71df0e5cc696a3c8): `PUT /api/v1/profile` s tělem `CgmPriorityServerSync.body(_libre)` proběhl právě 1×; `isPending` je pak `false` a podle [`main.@group:1.@test:3.@verifyNever:1`](#symbol-8f4a910921b6d1ab) se nevolal `PUT /api/v1/app-settings`.

**Meze:** Obrazovka Senzory se neotevírá; server je atrapa. Vazba: odeslání volby priority a příznak čekání nemají CALC kartu (výběr zdroje CGM popisuje CALC-CGM-MOBILE-SELECTION, tento případ ho nevolá); případ ověřuje uloženou volbu, příznak čekání a volání atrapy Dio, ne výpočet glykémie.

<a id="symbol-0db0f17a1f8ce8fd"></a>
#### 9.4 Nic nečeká, synchronizace priority nic neposílá

**ID:** `SYMBOL-0db0f17a1f8ce8fd` · **Volání `test`:** ř. 192 · **Callback:** `193–208` · **Skupina:** [`main.@group:1`](#symbol-5ae3fd7e1c41fe61) · **Původní název:** `nic nečeká ⇒ sync priority nic neposílá (žádná síť navíc)`

**Příprava:** Zablokovaná záloha prahů jako v případu 9.3, [`main.putVzdyOk`](#symbol-82eb62f5ffe54b2e) a služba nad [`_trezor`](#symbol-7284db6f31013fb5); `push(force: true)` bez čekající volby.

**Požadovaný assert contract:** Podle [`main.@group:1.@test:4.@verifyNever:1`](#symbol-86d8120395de3f67) se nevolal `PUT /api/v1/profile`.

**Meze:** Ostatní volání atrapy se nekontrolují. Vazba: odeslání volby priority a příznak čekání nemají CALC kartu (výběr zdroje CGM popisuje CALC-CGM-MOBILE-SELECTION, tento případ ho nevolá); případ ověřuje uloženou volbu, příznak čekání a volání atrapy Dio, ne výpočet glykémie.

<a id="symbol-95493f8665001077"></a>
#### 9.5 Čekající volba jiného účtu se při synchronizaci nepošle

**ID:** `SYMBOL-95493f8665001077` · **Volání `test`:** ř. 210 · **Callback:** `210–224` · **Skupina:** [`main.@group:1`](#symbol-5ae3fd7e1c41fe61) · **Původní název:** `čekající volba JINÉHO účtu se při syncu ⛔ nepošle`

**Příprava:** `saveAndPush` s `_libre` pro aktivní účet ze `setUp`, pak změna aktivního účtu na 8 a `flushPending` s odesláním [`main.@group:1.@test:5.@put:1`](#symbol-da91d8a032e6fc9e), které těla jen sbírá.

**Požadovaný assert contract:** `flushPending` vrátí `true`, nic se neodeslalo a klíč `prefKeyPending` je `null`.

**Meze:** Případ volá `flushPending` přímo, ne přes `AppSettingsSyncService.push`. Vazba: odeslání volby priority a příznak čekání nemají CALC kartu (výběr zdroje CGM popisuje CALC-CGM-MOBILE-SELECTION, tento případ ho nevolá); případ ověřuje uloženou volbu, příznak čekání a volání atrapy Dio, ne výpočet glykémie.

<a id="symbol-a538fda3de1c7950"></a>
#### 9.6 Čekající priorita wearables se dopošle při synchronizaci nastavení

**ID:** `SYMBOL-a538fda3de1c7950` · **Volání `test`:** ř. 226 · **Callback:** `227–257` · **Skupina:** [`main.@group:1`](#symbol-5ae3fd7e1c41fe61) · **Původní název:** `⭐ wearables: čekající klíč se dopošle při syncu nastavení`

**Příprava:** Uložená volba `sleep` = `garmin_ciq` a `WearablePriorityServerSync.push` s odesláním z [`_offline`](#symbol-b0d0455c1e462257); zablokovaná záloha prahů, [`main.putVzdyOk`](#symbol-82eb62f5ffe54b2e), služba nad [`_trezor`](#symbol-7284db6f31013fb5) a `push(force: true)`.

**Požadovaný assert contract:** Ověření [`main.@group:1.@test:6.@verify:1`](#symbol-6c3bc5e248a2404e): `PUT /api/v1/profile` s `data_source_preferences` `{sleep: garmin_ciq}` proběhl právě 1×; `pendingKeys` je prázdná.

**Meze:** Jiné druhy dat než `sleep` se nezkoušejí. Vazba: odeslání volby priority a příznak čekání nemají CALC kartu (výběr zdroje CGM popisuje CALC-CGM-MOBILE-SELECTION, tento případ ho nevolá); případ ověřuje uloženou volbu, příznak čekání a volání atrapy Dio, ne výpočet glykémie.

<a id="symbol-f0d8d2c691a3812d"></a>
#### 9.7 Klíč wearables jde označit jako čekající před lokálním zápisem

**ID:** `SYMBOL-f0d8d2c691a3812d` · **Volání `test`:** ř. 259 · **Callback:** `260–270` · **Skupina:** [`main.@group:1`](#symbol-5ae3fd7e1c41fe61) · **Původní název:** `wearables: klíč jde označit jako čekající PŘED lokálním zápisem`

**Příprava:** `WearablePriorityServerSync.oznacitCekajici` s klíči `hr` a `steps`.

**Požadovaný assert contract:** `pendingKeys` je přesně `{hr, steps}`.

**Meze:** Lokální zápis volby se tu nezkouší. Vazba: odeslání volby priority a příznak čekání nemají CALC kartu (výběr zdroje CGM popisuje CALC-CGM-MOBILE-SELECTION, tento případ ho nevolá); případ ověřuje uloženou volbu, příznak čekání a volání atrapy Dio, ne výpočet glykémie.

<a id="symbol-306ddef8ea48093a"></a>
#### 9.8 Po dosažení stropu neúplných obnov se prahy uvolní, nový práh se zálohuje a typ senzoru se nepřepíše

**ID:** `SYMBOL-306ddef8ea48093a` · **Volání `test`:** ř. 308 · **Callback:** `311–345` · **Skupina:** [`main.@group:2`](#symbol-69f69180e8b7b703) · **Původní název:** `⭐ Keystore trvale rozbitý: po 3 neúplných obnovách se prahy uvolní, nový práh se zálohuje a typ senzoru ze zálohy se ⛔ nepřepíše výchozím`

**Příprava:** Služba z [`main.@group:2.rozbityTrezor`](#symbol-c26f61d02703722d); `pull` tolikrát, kolik je `AppSettingsSyncService.maxNeuplnychObnov`. Pak uložení dolního prahu 4,0 mmol/l a `push(force: true)`.

**Požadovaný assert contract:** Stav z `readStatus` má `thresholdsMayBeDefaults` `false`, `isKnownGood` `true` a `trezorNeobnoven` přesně `[sensor_type]`; dolní práh v předvolbách je 3,5 mmol/l. Zachycené tělo `PUT /api/v1/app-settings` z [`main.@group:2.@test:1.@verify:1`](#symbol-d222bf16dcad1f30) má v `settings` práh 4,0 mmol/l a `sensor_type` `dexcom`.

**Meze:** Název uvádí 3 obnovy; případ používá hodnotu `maxNeuplnychObnov`, kterou nečte. Že `push` nahrazuje celý blob, je zdůvodnění v textu aserce. Vazba: strop neúplné obnovy nemá CALC kartu; případ ověřuje stav obnovy, uložený práh a obsah odeslané zálohy, práh se nevyhodnocuje.

<a id="symbol-bd8b0eab3b84ea14"></a>
#### 9.9 Před stropem zůstává záloha prahů zablokovaná

**ID:** `SYMBOL-bd8b0eab3b84ea14` · **Volání `test`:** ř. 347 · **Callback:** `348–358` · **Skupina:** [`main.@group:2`](#symbol-69f69180e8b7b703) · **Původní název:** `před stropem (2 neúplné obnovy) zůstává push prahů zablokovaný`

**Příprava:** Služba z [`main.@group:2.rozbityTrezor`](#symbol-c26f61d02703722d); `pull` o 1 méněkrát než `maxNeuplnychObnov`.

**Požadovaný assert contract:** `thresholdsMayBeDefaults` je `true`, `lastErrorCode` je `restore_incomplete` a `trezorNeobnoven` je prázdný.

**Meze:** Název uvádí 2 obnovy; skutečný počet plyne z konstanty, kterou případ nečte. Odeslání se tu nezkouší. Vazba: strop neúplné obnovy nemá CALC kartu; případ ověřuje stav obnovy, uložený práh a obsah odeslané zálohy, práh se nevyhodnocuje.

<a id="symbol-de33de0a670ef8b1"></a>
#### 9.10 Pozdější úplná obnova zruší hlasitý stav

**ID:** `SYMBOL-de33de0a670ef8b1` · **Volání `test`:** ř. 360 · **Callback:** `360–376` · **Skupina:** [`main.@group:2`](#symbol-69f69180e8b7b703) · **Původní název:** `úplná obnova později hlasitý stav zhasne`

**Příprava:** Služba z [`main.@group:2.rozbityTrezor`](#symbol-c26f61d02703722d) a `pull` do stropu; pak nová služba nad zdravým [`_trezor`](#symbol-7284db6f31013fb5) a jeden `pull`.

**Požadovaný assert contract:** `isKnownGood` je `true`, `trezorNeobnoven` je prázdný a předvolba `AppSettingsSyncService.prefNeuplneObnovy` chybí.

**Meze:** Banner aplikace se nevykresluje. Vazba: strop neúplné obnovy nemá CALC kartu; případ ověřuje stav obnovy, uložený práh a obsah odeslané zálohy, práh se nevyhodnocuje.

### Vlastní pomocné definice a registrace

<a id="symbol-6ce5cac9088a9286"></a>
#### `_MockDio`

**ID:** `SYMBOL-6ce5cac9088a9286` · **Umístění:** `20` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `Dio`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-fb9a6e6cfe9e5d19), [`main.@setUp:1`](#symbol-f477c05fadc2b45f).

<a id="symbol-c8895b323550f02c"></a>
#### `_MockSecureStorage`

**ID:** `SYMBOL-c8895b323550f02c` · **Umístění:** `22` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `FlutterSecureStorage`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používá ho helper [`_trezor`](#symbol-7284db6f31013fb5).

<a id="symbol-7284db6f31013fb5"></a>
#### `_trezor`

**ID:** `SYMBOL-7284db6f31013fb5` · **Umístění:** `24–49` · **Role:** pomocná definice

Doc komentář na ř. 24, deklarace na ř. 25. Vytvoří [`_MockSecureStorage`](#symbol-c8895b323550f02c) nad předanou mapou: čtení vrací hodnotu z mapy, zápis vybraného klíče z `selhaniZapisu` vyhodí výjimku, jinak hodnotu uloží (nebo při `null` klíč odebere), mazání klíč odebere. Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 9.3, 9.4, 9.6, 9.10); dále helper [`main.@group:2.rozbityTrezor`](#symbol-c26f61d02703722d).

<a id="symbol-d76305556ae020ba"></a>
#### `_profilSPrioritou`

**ID:** `SYMBOL-d76305556ae020ba` · **Umístění:** `60–63` · **Role:** pomocná definice

Vrátí profil s `data_source_preferences` → `cgm` = JSON předané volby priority. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 9.1).

<a id="symbol-b0d0455c1e462257"></a>
#### `_offline`

**ID:** `SYMBOL-b0d0455c1e462257` · **Umístění:** `65–67` · **Role:** pomocná definice

Náhrada odeslání profilu, která vždy vyhodí výjimku `offline`. Podle výskytu jména ve zdroji ho používá 5 z 10 případů modulu (č. 9.1, 9.2, 9.3, 9.5, 9.6).

<a id="symbol-fb9a6e6cfe9e5d19"></a>
#### `main`

**ID:** `SYMBOL-fb9a6e6cfe9e5d19` · **Umístění:** `69–378` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru, deklaruje atrapu `dio` a lokální funkci [`main.putVzdyOk`](#symbol-82eb62f5ffe54b2e). Lokální `void main()` registruje `setUp` a 2 skupiny a definuje lokální funkci [`main.putVzdyOk`](#symbol-82eb62f5ffe54b2e); volajícím je testovací framework.

<a id="symbol-82eb62f5ffe54b2e"></a>
#### `main.putVzdyOk`

**ID:** `SYMBOL-82eb62f5ffe54b2e` · **Umístění:** `74–82` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-fb9a6e6cfe9e5d19)

Lokální funkce `main`: stub `dio.put` s libovolnou cestou a daty, který odpoví 200 s cestou požadavku. Podle výskytu jména ve zdroji ho používají 3 z 10 případů modulu (č. 9.3, 9.4, 9.6); dále helper [`main.@group:2.rozbityTrezor`](#symbol-c26f61d02703722d).

<a id="symbol-f477c05fadc2b45f"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-f477c05fadc2b45f` · **Volání:** ř. 84 · **Umístění:** `84–90` · **Role:** registrační kořen

Před každým případem nastaví mockované předvolby s aktivním účtem 7, vynuluje jejich statickou instanci a založí novou [`_MockDio`](#symbol-6ce5cac9088a9286).

<a id="symbol-5ae3fd7e1c41fe61"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5ae3fd7e1c41fe61` · **Volání:** ř. 95 · **Umístění:** `95–271` · **Role:** registrační kořen

Skupina `nález 2 — priorita CGM: souběh a dopočet mimo obrazovku` registruje 7 případů (č. 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 9.7).

<a id="symbol-69f69180e8b7b703"></a>
#### `main.@group:2`

**ID:** `SYMBOL-69f69180e8b7b703` · **Volání:** ř. 276 · **Umístění:** `276–377` · **Role:** registrační kořen

Skupina `nález 5 — strop neúplné obnovy (restore_incomplete)` registruje 3 případy (č. 9.8, 9.9, 9.10) a definuje lokální funkce [`main.@group:2.serverMa`](#symbol-51d08d4ae5d124d9), [`main.@group:2.rozbityTrezor`](#symbol-c26f61d02703722d).

<a id="symbol-51d08d4ae5d124d9"></a>
#### `main.@group:2.serverMa`

**ID:** `SYMBOL-51d08d4ae5d124d9` · **Umístění:** `277–285` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-69f69180e8b7b703)

Lokální funkce skupiny: stub `dio.get`, který odpoví 200 s tělem `settings` = předaná mapa. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používá ho helper [`main.@group:2.rozbityTrezor`](#symbol-c26f61d02703722d).

<a id="symbol-c26f61d02703722d"></a>
#### `main.@group:2.rozbityTrezor`

**ID:** `SYMBOL-c26f61d02703722d` · **Umístění:** `287–306` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-69f69180e8b7b703)

Lokální funkce skupiny: nastaví `PrefKeys.accountSwitchedAt` (záloha prahů zablokovaná až do stažení profilu, komentář ř. 289–290), přes [`main.@group:2.serverMa`](#symbol-51d08d4ae5d124d9) nastaví server s prahem 3,5 mmol/l a typem senzoru `dexcom`, zavolá [`main.putVzdyOk`](#symbol-82eb62f5ffe54b2e) a vrátí službu nad [`_trezor`](#symbol-7284db6f31013fb5), jehož zápis `sensor_type` selže. Podle výskytu jména ve zdroji ho používají 3 z 10 případů modulu (č. 9.8, 9.9, 9.10).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-ebd5db54ff3e2f44"></a>`SYMBOL-ebd5db54ff3e2f44` · 71 | `main.@group:1.@test:3.@where:1`, filtr `where` | [případ 1.3 `main.@group:1.@test:3`](#symbol-68eddd23f6e21709) | Ponechá klíče mapy výchozích délek, jejichž rodina je právě procházená rodina. |
| <a id="symbol-4ca34b5f5d9b22d6"></a>`SYMBOL-4ca34b5f5d9b22d6` · 115 | `main.@group:2.@test:1.@map:1`, projekce `map` | [případ 1.5 `main.@group:2.@test:1`](#symbol-4312346bb1258520) | Z relace vezme typ senzoru. |
| <a id="symbol-c4967a936e9e958a"></a>`SYMBOL-c4967a936e9e958a` · 133 | `main.@group:2.@test:2.@firstWhere:1`, hledání `firstWhere` | [případ 1.6 `main.@group:2.@test:2`](#symbol-8c1592c8cad762ba) | Najde aktivní relaci typu `libre2plus`. |
| <a id="symbol-71aa7b8f5b350f97"></a>`SYMBOL-71aa7b8f5b350f97` · 134 | `main.@group:2.@test:2.@firstWhere:2`, hledání `firstWhere` | [případ 1.6 `main.@group:2.@test:2`](#symbol-8c1592c8cad762ba) | Najde aktivní relaci typu `dexcom_one_plus`. |
| <a id="symbol-3f56cf129d131c99"></a>`SYMBOL-3f56cf129d131c99` · 172 | `main.@group:2.@test:3.@firstWhere:1`, hledání `firstWhere` | [případ 1.7 `main.@group:2.@test:3`](#symbol-7f1f0cfa7a789cb8) | Najde aktivní relaci typu `dexcom_one_plus`. |
| <a id="symbol-dae53cb2023e639a"></a>`SYMBOL-dae53cb2023e639a` · 177 | `main.@group:2.@test:3.@firstWhere:2`, hledání `firstWhere` | [případ 1.7 `main.@group:2.@test:3`](#symbol-7f1f0cfa7a789cb8) | Najde ve všech relacích tu s `id` původní relace Libre. |
| <a id="symbol-9de36ffa62fa4c98"></a>`SYMBOL-9de36ffa62fa4c98` · 266 | `main.@group:2.@test:7.@any:1`, test `any` | [případ 1.11 `main.@group:2.@test:7`](#symbol-5e96336a43d5a433) | Je pravda, má-li některá aktivní relace typ `dexcom_one_plus`. |
| <a id="symbol-6fed4999747e5bd1"></a>`SYMBOL-6fed4999747e5bd1` · 503 | `main.@group:4.@test:9.@firstWhere:1`, hledání `firstWhere` | [případ 1.24 `main.@group:4.@test:9`](#symbol-23bf27010295340c) | Najde aktivní relaci typu `dexcom_one_plus`. |
| <a id="symbol-0c6b11a6f04fe751"></a>`SYMBOL-0c6b11a6f04fe751` · 595 | `main.@group:5.@test:3.@reduce:1`, redukce `reduce` | [případ 1.30 `main.@group:5.@test:3`](#symbol-73661cb91b7f774f) | Ze sousedních hodnot `a` a `b` vrátí větší; výsledkem je největší předstih. |
| <a id="symbol-d49db24bee497316"></a>`SYMBOL-d49db24bee497316` · 113 | `_bezKomentaru.@where:1`, filtr `where` | [helper `_bezKomentaru`](#symbol-e556e17fb267b40f) | Ponechá řádky, které po odsazení nezačínají `//`. |
| <a id="symbol-ce8e0389e184a961"></a>`SYMBOL-ce8e0389e184a961` · 143–152 | `main.@group:1.@test:1.@MockClient:1`, obsluha atrapy `MockClient` | [případ 4.1 `main.@group:1.@test:1`](#symbol-ee417d120cfcabd8) | Zapíše požadavek; první požadavek dokončí `prvniDorazil`, počká na `drz` a odpoví 200, další odpoví 503. |
| <a id="symbol-75cca036320b7c60"></a>`SYMBOL-75cca036320b7c60` · 153 | `main.@group:1.@test:1.@accessToken:1`, zdroj tokenu `accessToken` | [případ 4.1 `main.@group:1.@test:1`](#symbol-ee417d120cfcabd8) | Vrátí `null`. |
| <a id="symbol-3636dcf03ab2c4c0"></a>`SYMBOL-3636dcf03ab2c4c0` · 180 | `main.@group:1.@test:2.@MockClient:1`, obsluha atrapy `MockClient` | [případ 4.2 `main.@group:1.@test:2`](#symbol-5f2634f6f79d6249) | Odpoví 200. |
| <a id="symbol-2aadea0e4d671d09"></a>`SYMBOL-2aadea0e4d671d09` · 181 | `main.@group:1.@test:2.@accessToken:1`, zdroj tokenu `accessToken` | [případ 4.2 `main.@group:1.@test:2`](#symbol-5f2634f6f79d6249) | Vrátí `null`. |
| <a id="symbol-9e8f0d60ffcfcff4"></a>`SYMBOL-9e8f0d60ffcfcff4` · 198 | `main.@group:1.@test:3.@MockClient:1`, obsluha atrapy `MockClient` | [případ 4.3 `main.@group:1.@test:3`](#symbol-6fcb713408048df7) | Odpoví 503. |
| <a id="symbol-7be8851cfa343434"></a>`SYMBOL-7be8851cfa343434` · 199 | `main.@group:1.@test:3.@accessToken:1`, zdroj tokenu `accessToken` | [případ 4.3 `main.@group:1.@test:3`](#symbol-6fcb713408048df7) | Vrátí `null`. |
| <a id="symbol-ad659960d45281f0"></a>`SYMBOL-ad659960d45281f0` · 215–218 | `main.@group:1.@test:4.@MockClient:1`, obsluha atrapy `MockClient` | [případ 4.4 `main.@group:1.@test:4`](#symbol-11946b9f66d38430) | Zapíše požadavek a odpoví 200. |
| <a id="symbol-acc1b62ddedb5741"></a>`SYMBOL-acc1b62ddedb5741` · 219 | `main.@group:1.@test:4.@accessToken:1`, zdroj tokenu `accessToken` | [případ 4.4 `main.@group:1.@test:4`](#symbol-11946b9f66d38430) | Vrátí `null`. |
| <a id="symbol-6aa05b9636cf50cb"></a>`SYMBOL-6aa05b9636cf50cb` · 244 | `main.@group:2.@test:1.@novyKlic:1`, generátor klíče `novyKlic` | [případ 4.5 `main.@group:2.@test:1`](#symbol-4554f252a88ffced) | Vrátí `NOVY`. |
| <a id="symbol-a4688d565ba5c439"></a>`SYMBOL-a4688d565ba5c439` · 275 | `main.@group:2.@group:1.@setUp:1.@callback:1`, přiřazený zdroj tokenu | [registrace `main.@group:2.@group:1.@setUp:1`](#symbol-2374b27d3eafaee4) | Vrátí syntetický token (neopisuje se). |
| <a id="symbol-a64f6192935c8abf"></a>`SYMBOL-a64f6192935c8abf` · 276–281 | `main.@group:2.@group:1.@setUp:1.@MockClient:1`, obsluha atrapy `MockClient` | [registrace `main.@group:2.@group:1.@setUp:1`](#symbol-2374b27d3eafaee4) | Dekóduje tělo požadavku do seznamu `tela`, poprvé dokončí `prvniDorazil`, počká na `drz` a odpoví 200. |
| <a id="symbol-b05e183542cff7c2"></a>`SYMBOL-b05e183542cff7c2` · 419 | `main.@group:3.@test:2.@where:1`, filtr `where` | [případ 4.9 `main.@group:3.@test:2`](#symbol-142e242712c9ee6a) | Ponechá záznamy historie s typem `KarantenaDb.typStopy`. |
| <a id="symbol-b7c668e82e1dfef2"></a>`SYMBOL-b7c668e82e1dfef2` · 34 | `_sId.@where:1`, filtr `where` | [helper `_sId`](#symbol-958c72b4daaa490e) | Ponechá záznamy, jejichž `id` je zadané ID. |
| <a id="symbol-69d89699eef4fb72"></a>`SYMBOL-69d89699eef4fb72` · 75–80 | `main.@setUp:1.@setMockMethodCallHandler:1`, obsluha kanálu `setMockMethodCallHandler` | [registrace `main.@setUp:1`](#symbol-f70730828442714d) | Při metodě `show` zkopíruje argumenty volání do `_ukazano`; vždy vrátí `null`. |
| <a id="symbol-6b84a835e3feeaf2"></a>`SYMBOL-6b84a835e3feeaf2` · 21 | `main.@group:1.@group:1.@test:1.@when:1`, stub `when` | [případ 7.1 `main.@group:1.@group:1.@test:1`](#symbol-0b68fe24d3a7f4ed) | Zachytí čtení klíče `wizard_completed` z atrapy. |
| <a id="symbol-f6737db65d9b30c6"></a>`SYMBOL-f6737db65d9b30c6` · 22 | `main.@group:1.@group:1.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.1 `main.@group:1.@group:1.@test:1`](#symbol-0b68fe24d3a7f4ed) | Asynchronně vrátí `null`. |
| <a id="symbol-cba9a7270489d28f"></a>`SYMBOL-cba9a7270489d28f` · 28 | `main.@group:1.@group:1.@test:2.@when:1`, stub `when` | [případ 7.2 `main.@group:1.@group:1.@test:2`](#symbol-57a5c5570ce71e1c) | Zachytí čtení klíče `wizard_completed` z atrapy. |
| <a id="symbol-4c18daab5d81db8f"></a>`SYMBOL-4c18daab5d81db8f` · 29 | `main.@group:1.@group:1.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.2 `main.@group:1.@group:1.@test:2`](#symbol-57a5c5570ce71e1c) | Asynchronně vrátí text `true`. |
| <a id="symbol-a89e55ef414642c5"></a>`SYMBOL-a89e55ef414642c5` · 36–39 | `main.@group:1.@group:1.@test:3.@when:1`, stub `when` | [případ 7.3 `main.@group:1.@group:1.@test:3`](#symbol-cee54df6bef93905) | Zachytí zápis libovolného klíče s libovolnou hodnotou. |
| <a id="symbol-e0e0e1cba5fdb3d9"></a>`SYMBOL-e0e0e1cba5fdb3d9` · 40 | `main.@group:1.@group:1.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.3 `main.@group:1.@group:1.@test:3`](#symbol-cee54df6bef93905) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-8be104fbd5528447"></a>`SYMBOL-8be104fbd5528447` · 45 | `main.@group:1.@group:1.@test:3.@verify:1`, ověření `verify` | [případ 7.3 `main.@group:1.@group:1.@test:3`](#symbol-cee54df6bef93905) | Zápis klíče `wizard_completed` s hodnotou `true` (počet 1). |
| <a id="symbol-3306544f430afc3f"></a>`SYMBOL-3306544f430afc3f` · 50 | `main.@group:1.@group:1.@test:4.@when:1`, stub `when` | [případ 7.4 `main.@group:1.@group:1.@test:4`](#symbol-d25975ae5a0a4bf0) | Zachytí mazání libovolného klíče. |
| <a id="symbol-417c20704a503249"></a>`SYMBOL-417c20704a503249` · 51 | `main.@group:1.@group:1.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.4 `main.@group:1.@group:1.@test:4`](#symbol-d25975ae5a0a4bf0) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-201f2a0ac95d727d"></a>`SYMBOL-201f2a0ac95d727d` · 55 | `main.@group:1.@group:1.@test:4.@verify:1`, ověření `verify` | [případ 7.4 `main.@group:1.@group:1.@test:4`](#symbol-d25975ae5a0a4bf0) | Mazání klíče `wizard_completed` (počet 1). |
| <a id="symbol-d0475b5f907fa661"></a>`SYMBOL-d0475b5f907fa661` · 61 | `main.@group:1.@group:2.@test:1.@when:1`, stub `when` | [případ 7.5 `main.@group:1.@group:2.@test:1`](#symbol-45308ed5a2856bda) | Zachytí čtení klíče `user_language` z atrapy. |
| <a id="symbol-09f7ad3177e3463f"></a>`SYMBOL-09f7ad3177e3463f` · 62 | `main.@group:1.@group:2.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.5 `main.@group:1.@group:2.@test:1`](#symbol-45308ed5a2856bda) | Asynchronně vrátí `null`. |
| <a id="symbol-de77438f9a4cc859"></a>`SYMBOL-de77438f9a4cc859` · 68 | `main.@group:1.@group:2.@test:2.@when:1`, stub `when` | [případ 7.6 `main.@group:1.@group:2.@test:2`](#symbol-4f6d7c178bdc73ee) | Zachytí čtení klíče `glucose_unit` z atrapy. |
| <a id="symbol-a8ad860db41c3f4c"></a>`SYMBOL-a8ad860db41c3f4c` · 69 | `main.@group:1.@group:2.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.6 `main.@group:1.@group:2.@test:2`](#symbol-4f6d7c178bdc73ee) | Asynchronně vrátí `null`. |
| <a id="symbol-523c61ea2019004a"></a>`SYMBOL-523c61ea2019004a` · 82 | `main.@group:1.@group:2.@test:3.@when:1`, stub `when` | [případ 7.7 `main.@group:1.@group:2.@test:3`](#symbol-f61ee8d03955c596) | Zachytí čtení klíče `glucose_target_low` z atrapy. |
| <a id="symbol-372cff375b4d929f"></a>`SYMBOL-372cff375b4d929f` · 83 | `main.@group:1.@group:2.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.7 `main.@group:1.@group:2.@test:3`](#symbol-f61ee8d03955c596) | Asynchronně vrátí `null`. |
| <a id="symbol-ac24cdbd4e83cadf"></a>`SYMBOL-ac24cdbd4e83cadf` · 95 | `main.@group:1.@group:2.@test:4.@when:1`, stub `when` | [případ 7.8 `main.@group:1.@group:2.@test:4`](#symbol-4e1336d901112f44) | Zachytí čtení klíče `glucose_target_high` z atrapy. |
| <a id="symbol-8c2b1bade7c136a3"></a>`SYMBOL-8c2b1bade7c136a3` · 96 | `main.@group:1.@group:2.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.8 `main.@group:1.@group:2.@test:4`](#symbol-4e1336d901112f44) | Asynchronně vrátí `null`. |
| <a id="symbol-da471ae4b431d06b"></a>`SYMBOL-da471ae4b431d06b` · 107 | `main.@group:1.@group:2.@test:5.@when:1`, stub `when` | [případ 7.9 `main.@group:1.@group:2.@test:5`](#symbol-4629ec00ec4f5372) | Zachytí čtení klíče `pen_type` z atrapy. |
| <a id="symbol-f04bd050d95822f4"></a>`SYMBOL-f04bd050d95822f4` · 108 | `main.@group:1.@group:2.@test:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.9 `main.@group:1.@group:2.@test:5`](#symbol-4629ec00ec4f5372) | Asynchronně vrátí `null`. |
| <a id="symbol-b89f17f1e57e7817"></a>`SYMBOL-b89f17f1e57e7817` · 114 | `main.@group:1.@group:2.@test:6.@when:1`, stub `when` | [případ 7.10 `main.@group:1.@group:2.@test:6`](#symbol-c9ab6a3dece350d9) | Zachytí čtení klíče `sensor_type` z atrapy. |
| <a id="symbol-46b0f8cb4bdb248b"></a>`SYMBOL-46b0f8cb4bdb248b` · 115 | `main.@group:1.@group:2.@test:6.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.10 `main.@group:1.@group:2.@test:6`](#symbol-c9ab6a3dece350d9) | Asynchronně vrátí `null`. |
| <a id="symbol-19a218f5fd452b9f"></a>`SYMBOL-19a218f5fd452b9f` · 124–127 | `main.@group:1.@group:3.@test:1.@when:1`, stub `when` | [případ 7.11 `main.@group:1.@group:3.@test:1`](#symbol-8263b561949cf73f) | Zachytí zápis libovolného klíče s libovolnou hodnotou. |
| <a id="symbol-2a6364a8d2f33205"></a>`SYMBOL-2a6364a8d2f33205` · 128 | `main.@group:1.@group:3.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.11 `main.@group:1.@group:3.@test:1`](#symbol-8263b561949cf73f) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-a34f20c964eecd29"></a>`SYMBOL-a34f20c964eecd29` · 133 | `main.@group:1.@group:3.@test:1.@verify:1`, ověření `verify` | [případ 7.11 `main.@group:1.@group:3.@test:1`](#symbol-8263b561949cf73f) | Zápis klíče `user_language` s hodnotou `en` (počet 1). |
| <a id="symbol-85cef4c9d3aca909"></a>`SYMBOL-85cef4c9d3aca909` · 139–142 | `main.@group:1.@group:3.@test:2.@when:1`, stub `when` | [případ 7.12 `main.@group:1.@group:3.@test:2`](#symbol-6881468c44933c54) | Zachytí zápis libovolného klíče s libovolnou hodnotou. |
| <a id="symbol-25a7e2aa31eaf933"></a>`SYMBOL-25a7e2aa31eaf933` · 143 | `main.@group:1.@group:3.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.12 `main.@group:1.@group:3.@test:2`](#symbol-6881468c44933c54) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-4339b269095e3362"></a>`SYMBOL-4339b269095e3362` · 148 | `main.@group:1.@group:3.@test:2.@verify:1`, ověření `verify` | [případ 7.12 `main.@group:1.@group:3.@test:2`](#symbol-6881468c44933c54) | Zápis klíče `sensor_type` s hodnotou `libre3` (počet 1). |
| <a id="symbol-8c622079801ac4f4"></a>`SYMBOL-8c622079801ac4f4` · 154–157 | `main.@group:1.@group:3.@test:3.@when:1`, stub `when` | [případ 7.13 `main.@group:1.@group:3.@test:3`](#symbol-1ce67c2f6c0e51c2) | Zachytí zápis libovolného klíče s libovolnou hodnotou. |
| <a id="symbol-d89ffc25a03e8707"></a>`SYMBOL-d89ffc25a03e8707` · 158 | `main.@group:1.@group:3.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.13 `main.@group:1.@group:3.@test:3`](#symbol-1ce67c2f6c0e51c2) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-417e5222cc095851"></a>`SYMBOL-417e5222cc095851` · 163 | `main.@group:1.@group:3.@test:3.@verify:1`, ověření `verify` | [případ 7.13 `main.@group:1.@group:3.@test:3`](#symbol-1ce67c2f6c0e51c2) | Zápis klíče `glucose_target_low` s hodnotou `4.0` (počet 1). |
| <a id="symbol-4dcbd5c1526f204c"></a>`SYMBOL-4dcbd5c1526f204c` · 168 | `main.@group:1.@group:3.@test:4.@when:1`, stub `when` | [případ 7.14 `main.@group:1.@group:3.@test:4`](#symbol-c014a36f6c7c1ede) | Zachytí čtení klíče `glucose_target_low` z atrapy. |
| <a id="symbol-34bec1bbff9b6384"></a>`SYMBOL-34bec1bbff9b6384` · 169 | `main.@group:1.@group:3.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.14 `main.@group:1.@group:3.@test:4`](#symbol-c014a36f6c7c1ede) | Asynchronně vrátí text `4.2`. |
| <a id="symbol-7f0a5e76998a9764"></a>`SYMBOL-7f0a5e76998a9764` · 175 | `main.@group:1.@group:3.@test:5.@when:1`, stub `when` | [případ 7.15 `main.@group:1.@group:3.@test:5`](#symbol-aefab724d421712c) | Zachytí čtení klíče `glucose_target_low` z atrapy. |
| <a id="symbol-b67681b284f8ba7a"></a>`SYMBOL-b67681b284f8ba7a` · 176 | `main.@group:1.@group:3.@test:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.15 `main.@group:1.@group:3.@test:5`](#symbol-aefab724d421712c) | Asynchronně vrátí text `not_a_number`. |
| <a id="symbol-84e15942cbf62f94"></a>`SYMBOL-84e15942cbf62f94` · 187 | `main.@group:1.@group:4.@test:1.@when:1`, stub `when` | [případ 7.16 `main.@group:1.@group:4.@test:1`](#symbol-04ff7f9bf96a7eed) | Zachytí čtení klíče `alarm_hypo_enabled` z atrapy. |
| <a id="symbol-a39b9da5b6fed630"></a>`SYMBOL-a39b9da5b6fed630` · 188 | `main.@group:1.@group:4.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.16 `main.@group:1.@group:4.@test:1`](#symbol-04ff7f9bf96a7eed) | Asynchronně vrátí `null`. |
| <a id="symbol-606b592996b33e4e"></a>`SYMBOL-606b592996b33e4e` · 194 | `main.@group:1.@group:4.@test:2.@when:1`, stub `when` | [případ 7.17 `main.@group:1.@group:4.@test:2`](#symbol-820e3872ea7ee505) | Zachytí čtení klíče `alarm_hypo_enabled` z atrapy. |
| <a id="symbol-ab11f441c331faa1"></a>`SYMBOL-ab11f441c331faa1` · 195 | `main.@group:1.@group:4.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.17 `main.@group:1.@group:4.@test:2`](#symbol-820e3872ea7ee505) | Asynchronně vrátí text `false`. |
| <a id="symbol-b773a4ff2c8bd992"></a>`SYMBOL-b773a4ff2c8bd992` · 201 | `main.@group:1.@group:4.@test:3.@when:1`, stub `when` | [případ 7.18 `main.@group:1.@group:4.@test:3`](#symbol-1574e42839efade9) | Zachytí čtení klíče `alarm_hypo_threshold` z atrapy. |
| <a id="symbol-23eeabb910687f0c"></a>`SYMBOL-23eeabb910687f0c` · 202 | `main.@group:1.@group:4.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.18 `main.@group:1.@group:4.@test:3`](#symbol-1574e42839efade9) | Asynchronně vrátí `null`. |
| <a id="symbol-7924837710b10d87"></a>`SYMBOL-7924837710b10d87` · 208 | `main.@group:1.@group:4.@test:4.@when:1`, stub `when` | [případ 7.19 `main.@group:1.@group:4.@test:4`](#symbol-0fa236cd9cb7d180) | Zachytí čtení klíče `alarm_hyper_threshold` z atrapy. |
| <a id="symbol-c9cc76d1cf974070"></a>`SYMBOL-c9cc76d1cf974070` · 209 | `main.@group:1.@group:4.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.19 `main.@group:1.@group:4.@test:4`](#symbol-0fa236cd9cb7d180) | Asynchronně vrátí `null`. |
| <a id="symbol-7bb0a03054c9f813"></a>`SYMBOL-7bb0a03054c9f813` · 215 | `main.@group:1.@group:4.@test:5.@when:1`, stub `when` | [případ 7.20 `main.@group:1.@group:4.@test:5`](#symbol-53a63a6b0f21882c) | Zachytí čtení klíče `crash_reporting_enabled` z atrapy. |
| <a id="symbol-940e6857674e9f2b"></a>`SYMBOL-940e6857674e9f2b` · 216 | `main.@group:1.@group:4.@test:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.20 `main.@group:1.@group:4.@test:5`](#symbol-53a63a6b0f21882c) | Asynchronně vrátí `null`. |
| <a id="symbol-3d0a6a7ec49104ce"></a>`SYMBOL-3d0a6a7ec49104ce` · 222 | `main.@group:1.@group:4.@test:6.@when:1`, stub `when` | [případ 7.21 `main.@group:1.@group:4.@test:6`](#symbol-bf59180ae7e954fe) | Zachytí čtení klíče `biometric_auth_enabled` z atrapy. |
| <a id="symbol-22a0291fbde974cb"></a>`SYMBOL-22a0291fbde974cb` · 223 | `main.@group:1.@group:4.@test:6.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.21 `main.@group:1.@group:4.@test:6`](#symbol-bf59180ae7e954fe) | Asynchronně vrátí `null`. |
| <a id="symbol-42e6f915f8e31896"></a>`SYMBOL-42e6f915f8e31896` · 232 | `main.@group:1.@group:4.@test:7.@when:1`, stub `when` | [případ 7.22 `main.@group:1.@group:4.@test:7`](#symbol-f1ea5b6767b67e65) | Zachytí čtení klíče `theme_mode` z atrapy. |
| <a id="symbol-df5dd5ef86029c47"></a>`SYMBOL-df5dd5ef86029c47` · 233 | `main.@group:1.@group:4.@test:7.@thenAnswer:1`, odpověď `thenAnswer` | [případ 7.22 `main.@group:1.@group:4.@test:7`](#symbol-f1ea5b6767b67e65) | Asynchronně vrátí `null`. |
| <a id="symbol-f5dfc07a0b07d672"></a>`SYMBOL-f5dfc07a0b07d672` · 239 | `main.@group:1.@group:4.@test:8.@when:1`, vyřazená jednotka | [případ 7.23 `main.@group:1.@group:4.@test:8`](#symbol-6cc93f4ad8ff60e6) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `70257056e`. |
| <a id="symbol-05303c6ac9629353"></a>`SYMBOL-05303c6ac9629353` · 240 | `main.@group:1.@group:4.@test:8.@thenAnswer:1`, vyřazená jednotka | [případ 7.23 `main.@group:1.@group:4.@test:8`](#symbol-6cc93f4ad8ff60e6) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `70257056e`. |
| <a id="symbol-7774056f98f1d749"></a>`SYMBOL-7774056f98f1d749` · 30 | `_trezor.@when:1`, stub `when` | [helper `_trezor`](#symbol-7284db6f31013fb5) | Zachytí čtení libovolného klíče. |
| <a id="symbol-140c23aa08240c24"></a>`SYMBOL-140c23aa08240c24` · 31 | `_trezor.@thenAnswer:1`, odpověď `thenAnswer` | [helper `_trezor`](#symbol-7284db6f31013fb5) | Vrátí hodnotu z mapy podle klíče. |
| <a id="symbol-6ff4e91e66479984"></a>`SYMBOL-6ff4e91e66479984` · 34 | `_trezor.@when:2`, stub `when` | [helper `_trezor`](#symbol-7284db6f31013fb5) | Zachytí zápis libovolného klíče s libovolnou hodnotou. |
| <a id="symbol-aab9c827859faf9d"></a>`SYMBOL-aab9c827859faf9d` · 35–44 | `_trezor.@thenAnswer:2`, odpověď `thenAnswer` | [helper `_trezor`](#symbol-7284db6f31013fb5) | Je-li klíč v `selhaniZapisu`, vyhodí výjimku; jinak hodnotu uloží, nebo klíč při `null` odebere. |
| <a id="symbol-24ca86575bad61c9"></a>`SYMBOL-24ca86575bad61c9` · 45 | `_trezor.@when:3`, stub `when` | [helper `_trezor`](#symbol-7284db6f31013fb5) | Zachytí mazání libovolného klíče. |
| <a id="symbol-d33ecb5b4e175091"></a>`SYMBOL-d33ecb5b4e175091` · 45–47 | `_trezor.@thenAnswer:3`, odpověď `thenAnswer` | [helper `_trezor`](#symbol-7284db6f31013fb5) | Odebere klíč z mapy. |
| <a id="symbol-8712c7ed1c39d4b2"></a>`SYMBOL-8712c7ed1c39d4b2` · 75 | `main.putVzdyOk.@when:1`, stub `when` | [helper `main.putVzdyOk`](#symbol-82eb62f5ffe54b2e) | Zachytí `dio.put` s libovolnou cestou a daty. |
| <a id="symbol-c848d1a04235c101"></a>`SYMBOL-c848d1a04235c101` · 76–80 | `main.putVzdyOk.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.putVzdyOk`](#symbol-82eb62f5ffe54b2e) | Vrátí odpověď 200 s cestou z prvního argumentu. |
| <a id="symbol-33c3647ca0ba1c45"></a>`SYMBOL-33c3647ca0ba1c45` · 110–114 | `main.@group:1.@test:1.@getProfile:1`, náhrada `getProfile` | [případ 9.1 `main.@group:1.@test:1`](#symbol-aa39e741a714964f) | Spustí `saveAndPush` s `_libre` bez čekání a vrátí profil s `_dexcom`. |
| <a id="symbol-71df0e5cc696a3c8"></a>`SYMBOL-71df0e5cc696a3c8` · 177–180 | `main.@group:1.@test:3.@verify:1`, ověření `verify` | [případ 9.3 `main.@group:1.@test:3`](#symbol-bf50abdd3a221104) | `PUT /api/v1/profile` s tělem priority `_libre` (počet 1). |
| <a id="symbol-8f4a910921b6d1ab"></a>`SYMBOL-8f4a910921b6d1ab` · 185–188 | `main.@group:1.@test:3.@verifyNever:1`, ověření `verifyNever` | [případ 9.3 `main.@group:1.@test:3`](#symbol-bf50abdd3a221104) | `PUT /api/v1/app-settings` s libovolnými daty se nevolal. |
| <a id="symbol-86d8120395de3f67"></a>`SYMBOL-86d8120395de3f67` · 206 | `main.@group:1.@test:4.@verifyNever:1`, ověření `verifyNever` | [případ 9.4 `main.@group:1.@test:4`](#symbol-0db0f17a1f8ce8fd) | `PUT /api/v1/profile` s libovolnými daty se nevolal. |
| <a id="symbol-da91d8a032e6fc9e"></a>`SYMBOL-da91d8a032e6fc9e` · 218 | `main.@group:1.@test:5.@put:1`, náhrada odeslání `put` | [případ 9.5 `main.@group:1.@test:5`](#symbol-95493f8665001077) | Přidá tělo do seznamu `poslano`. |
| <a id="symbol-6c3bc5e248a2404e"></a>`SYMBOL-6c3bc5e248a2404e` · 249–254 | `main.@group:1.@test:6.@verify:1`, ověření `verify` | [případ 9.6 `main.@group:1.@test:6`](#symbol-a538fda3de1c7950) | `PUT /api/v1/profile` s prioritou `sleep` = `garmin_ciq` (počet 1). |
| <a id="symbol-f4193e3fb1e8a8dc"></a>`SYMBOL-f4193e3fb1e8a8dc` · 278 | `main.@group:2.serverMa.@when:1`, stub `when` | [helper `main.@group:2.serverMa`](#symbol-51d08d4ae5d124d9) | Zachytí `dio.get` s libovolnou cestou. |
| <a id="symbol-b01fe1d48299fe8b"></a>`SYMBOL-b01fe1d48299fe8b` · 279–283 | `main.@group:2.serverMa.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.@group:2.serverMa`](#symbol-51d08d4ae5d124d9) | Vrátí odpověď 200 s cestou `/api/v1/app-settings` a tělem `settings`. |
| <a id="symbol-d222bf16dcad1f30"></a>`SYMBOL-d222bf16dcad1f30` · 332–335 | `main.@group:2.@test:1.@verify:1`, ověření `verify` | [případ 9.8 `main.@group:2.@test:1`](#symbol-306ddef8ea48093a) | `PUT /api/v1/app-settings` se zachycením dat; případ z něj vezme jediné tělo. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „opravdu“, „hned“ nebo „dnes by spadl“ popisují záměr autora testu nebo stav před opravou; co test opravdu požaduje, uvádí vždy assert contract a meze. Případy 4.16 a 4.17 ověřují produkční kód jen textovou přítomností nebo nepřítomností zápisu ve zdrojovém souboru, ne jeho během.

Rozsahy řádků jsou čerstvé z revize `55b361347` (testy shodné s `472c9978d`). U `sensor_multi_session_test.dart` se obsah liší od zmrazeného pinu: od případu 1.2 dál mají identity konec a od případu 1.3 i začátek posunutý o 1 řádek (týká se i `main` a skupin, které případ 1.2 obalují); zmrazený rozsah je u dotčených identit uveden jen jako historie. Ostatních 8 souborů se se zmrazeným pinem shoduje. Přiřazení všech 387 existujících identit k případům, pomocným definicím, registracím a vnořeným closure zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/presentation/pages/settings/my_data_page.dart` a `lib/presentation/pages/consents/consents_page.dart`. Nečetl se ani sdílený pomocník `test/helpers/mock_user_settings_service.dart` (jiná dávka). Produkční moduly a hodnoty jejich konstant (například záložní délka senzoru, počet pokusů čtení klíče, lhůty karantény a exportů, strop neúplných obnov) se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
