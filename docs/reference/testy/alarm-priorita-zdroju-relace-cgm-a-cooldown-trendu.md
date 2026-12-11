# Testy alarmů: priorita zdrojů CGM, relace při změně účtu a cooldown trendu

**Vlastník oblasti:** vývoj / testy výběru zdroje CGM pro obrazovku a alarm, živosti zdrojů, relace a připojení Dexcom a LibreLinkUp při změně účtu a cooldownu trendového upozornění.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `cgm_pripojeni_zmena_uctu_2026_09_28_test.dart` a `cgm_z1_relogin_behem_pripojeni_2026_10_01_test.dart` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/services/cgm_pripojeni_zmena_uctu_2026_09_28_test.dart` | `8a94c0e4b6759c5c382710f20db7c87b12643460c9d05bc2bd8954793649222b` | 491 |
| `mobile/test/core/services/cgm_single_source_regression_test.dart` | `b5586925e7e802769ed1b6fc4a228e195690a1da34937e14f1e7cfb0b48b78a1` | 172 |
| `mobile/test/core/services/cgm_source_liveness_test.dart` | `9f7b9442f1c043d46e350e6399db9b0187fc72ab280e102dd9fbca663f477c7b` | 207 |
| `mobile/test/core/services/cgm_source_priority_test.dart` | `34bdd7175669f18234f84c131a035549c613a78ee3ed5383416cbf50e78ed2e8` | 506 |
| `mobile/test/core/services/cgm_z1_relogin_behem_pripojeni_2026_10_01_test.dart` | `6b8af7b422ab12e61c57c84f4780eb68cbe3f47e59cad8a3ea1c47028ca0f06c` | 457 |
| `mobile/test/core/services/cooldown_trendu_neumlci_hypo_test.dart` | `4d3f62d3cb6c43680fa2d098d70a5fc638f67673cd268f4850d4824775f47930` | 379 |
| `mobile/test/core/services/dexcom_z3_predbehnute_pripojeni_2026_10_01_test.dart` | `50263bae3204dd52e1c3442175513f4b85e865c829ad8b69ddb9919c1d308ab0` | 137 |
| `mobile/test/core/services/dexcom_z5_relogin_vypadek_site_2026_10_01_test.dart` | `34259ac73f3b0087f38c65cf35f36319f83b7315b5a545ca30a2f0b9ba5f4de1` | 162 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Adaptéry alarmu CGM](../../technika/cgm-alarm-adaptery.md) · [Start a stáří relace CGM](../../technika/cgm-relace-start-a-stari.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md) · [Testy priority CGM, reportu a Dexcom](alarm-cgm-priorita-report-a-dexcom.md) · [Testy glykémie, statistik a hypo rizika](alarm-glykemie-statistiky-hypo-riziko-a-libre.md) · [Testy nočního vzorce, archivu a souhlasů](alarm-nocni-vzorec-archiv-souhlas-a-zdroje.md)

Osm mobilních testových modulů pokrývá výběr zdroje CGM podle priority pro obrazovku i pro alarm (včetně režimu „oba čerstvé senzory“, výzvy k volbě hlavního senzoru a hlášení rozporu), registr a živost zdrojů, odolnost vůči rozbité preferenci, zahození čekajícího připojení nebo opakovaného přihlášení Dexcom a LibreLinkUp po změně účtu, odklad přihlášení po výpadku sítě a 30minutový cooldown trendového upozornění, který nesmí zasáhnout prahovou cestu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 218 evidovaných identit: 98 terminálních test cases, 49 vlastních pomocných definic (třídy na oko s členy, helpery a lokální funkce), 36 registračních kořenů (osm `main`, jejich skupiny a `setUp`) a 35 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (Dexcom na oko v modulu 5 v mg/dL s převodem děleným 18), stáří bodů a okna v minutách, čas jako pevný okamžik nebo skutečné hodiny podle testu. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (výběr zdroje pro alarm, vstupní brána prahové cesty, cooldown trendového upozornění, zahození dat starého účtu) stránka jen popisuje; prahy, okna čerstvosti, hranice rozporu ani lhůty odkladu nehodnotí.

- [CALC-ALARM](../../medicina/alarmy.md) — výběr zdroje a řady pro alarm (moduly 2 a 4), vstupní brána prahové cesty a cooldown trendového upozornění (modul 6); žádný test zde nespouští ani nedoručuje alarm.

Případy, které kontrolují jen text zdroje, registr a živost zdrojů, parsování preference, výběr zobrazené hodnoty, výzvu, rozpor, relaci služby CGM nebo rozhodnutí startu, vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře v testech uvádějí, z jakých situací a rozhodnutí majitele očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `cgm_pripojeni_zmena_uctu_2026_09_28_test.dart`

**Zdroj:** `mobile/test/core/services/cgm_pripojeni_zmena_uctu_2026_09_28_test.dart`

Mobilní modul (N5 / VINT-01, rozhodnutí majitele 28. 9. 2026, revize R1 29. 9.) hlídá, že čekající připojení Libre nebo Dexcom se nedokončí do nového účtu, když se během čekání zvedne generace účtu ([`AccountScope.bumpGeneration`](../mobile/ucet-scope.md#symbol-b11176d0f5419d17)), a že start aplikace zahodí přihlášení jen při zmizelých údajích spolu se změnou generace. Testuje [`connectWithResult`](../mobile/librelinkup-sluzba.md#symbol-3bf29df9ecb4b673), [`LibreLinkUpService.login`](../mobile/librelinkup-sluzba.md#symbol-20dc415d52dd6246), [`zahoditPoZmizelychUdajich`](../mobile/librelinkup-sluzba.md#symbol-677a5bc525b01a32), [`clearCredentials`](../mobile/librelinkup-sluzba.md#symbol-506c620ffa7614d8) a [`DexcomShareService.connect`](../mobile/dexcom-share-sluzba.md#symbol-b912df102b80f70a) a čisté funkce [`stavUlozenychUdajuLlu`](../mobile/cgm-relace-start-a-stari.md#symbol-f68795767f3da72a), [`stavUlozenychUdajuDexcom`](../mobile/cgm-relace-start-a-stari.md#symbol-9573e42ac466098f) a [`rozhodnoutStartCgm`](../mobile/cgm-relace-start-a-stari.md#symbol-00dfe7c75bc9f32e); poslední případ čte text `lib/injection.dart`. HTTP nahrazuje `_Http` s volitelným držením odpovědi, Abbott, Dexcom a server nahrazují `_abbott`, `_dexcom` a `_server`. `SharedPreferences` jsou v paměti; `setUp` generaci účtu nenuluje, případy pracují se změnou generace během čekání. Testovací e-maily, Account ID, tokeny a jméno pacienta se na stránce neopisují. Komentáře „Dnes: … SPADNE“ popisují stav před opravou; ten se zde neověřuje. Glykémii ani alarm modul nepoužívá.

### Dohledatelné test cases

<a id="symbol-7759ee63a2e58f8e"></a>
#### 1. Odhlášení a jiný účet během přihlašování Libre: accountChanged bez zrcadla a bez serveru

**ID:** `SYMBOL-7759ee63a2e58f8e` · **Volání:** ř. 170 · **Callback:** `172–197` · **Skupina:** [`main.@group:1`](#symbol-26885297d9cda214) · **Původní název:** `⭐ odhlášení + jiný účet během přihlašování ⇒ accountChanged, ⛔ poller, zrcadlo pro pozadí, člověk ani server`

**Příprava:** Abbott na oko (`_abbott`) drží odpověď na přihlášení; server na oko (`_server`); služba `LibreLinkUpService` s EU adresou a `serverDio`. Spustí [`connectWithResult`](../mobile/librelinkup-sluzba.md#symbol-3bf29df9ecb4b673) s testovacím e-mailem; po odeslání přihlášení [`AccountScope.bumpGeneration`](../mobile/ucet-scope.md#symbol-b11176d0f5419d17)(„test-prepnuti“) a [`clearCredentials`](../mobile/librelinkup-sluzba.md#symbol-506c620ffa7614d8); potom pustí odpověď, počká na výsledek a zastaví poller.

**Požadovaný assert contract:** Výsledek má `outcome == LluConnectOutcome.accountChanged` ([`LluConnectOutcome`](../mobile/librelinkup-sluzba.md#symbol-cdce2615858ad1e1)) a `ok == false`; služba není přihlášená; v prefs chybí token pro pozadí (`bg_llu_auth_token`) i ID pacienta pro pozadí (`LibreLinkUpService.prefBgPatientId`); server na oko nedostal žádné volání.

**Meze:** Název zmiňuje i poller a zvoleného člověka: běh polleru test nekontroluje (před asercemi ho sám zastaví) a zvoleného člověka kontroluje jen přes chybějící ID pacienta pro pozadí. Stav před opravou („SPADNE“) uvádí jen komentář. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-76f3af39531e54a6"></a>
#### 2. Stráž: bez změny účtu je Libre připojeno a POST na server nese generaci účtu

**ID:** `SYMBOL-76f3af39531e54a6` · **Volání:** ř. 199 · **Callback:** `200–218` · **Skupina:** [`main.@group:1`](#symbol-26885297d9cda214) · **Původní název:** `stráž: bez změny účtu ⇒ připojeno, POST nese generaci účtu`

**Příprava:** Generace `g0` z [`AccountScope.currentGeneration`](../mobile/ucet-scope.md#symbol-77aec6ef85aa58a1); Abbott a server bez držení; `connectWithResult`; uloží `isPolling` a zastaví poller.

**Požadovaný assert contract:** `outcome == LluConnectOutcome.connected`; poller běžel; server dostal právě jedno volání a jeho `extra[GeneraceUctuPozadavku.klic]` ([`GeneraceUctuPozadavku`](../mobile/sitova-vrstva.md#symbol-1f43ca4b6c4aadf3)) je `g0`; token pro pozadí v prefs je testovací token účtu A (hodnota se neopisuje).

**Meze:** Obsah požadavku na server se nekontroluje, jen počet volání a generace. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-7f284e9aac202474"></a>
#### 3. Změna účtu během POST na server: accountChanged, ale poller se nezastaví

**ID:** `SYMBOL-7f284e9aac202474` · **Volání:** ř. 220 · **Callback:** `222–239` · **Skupina:** [`main.@group:1`](#symbol-26885297d9cda214) · **Původní název:** `🪤 změna účtu během POSTu na server ⇒ accountChanged, ale poller se ⛔ nezastaví (GlucoBite nesmí zůstat bez CGM)`

**Příprava:** Server na oko drží odpověď na každou cestu obsahující `/` (`drzetCestu: '/'`); `connectWithResult`; po odeslání POST `bumpGeneration("test-relogin")`; puštění; uloží `isPolling`.

**Požadovaný assert contract:** `outcome == LluConnectOutcome.accountChanged` a poller po výsledku běží (důvod aserce: poller zastaví jen úklid účtu).

**Meze:** Držení funguje proto, že `_Http` porovnává cestu přes `contains`, ne podle konce cesty, jak říká jeho dokumentační komentář; platí kód (FIND-D3-1390 u `_Http`). Dovětek názvu o tom, že aplikace nesmí zůstat bez CGM, je zdůvodnění autora testu. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-80db772e56466ee7"></a>
#### 4. Start aplikace: zmizelé údaje zahodí zrcadlo i session Libre

**ID:** `SYMBOL-80db772e56466ee7` · **Volání:** ř. 241 · **Callback:** `242–261` · **Skupina:** [`main.@group:1`](#symbol-26885297d9cda214) · **Původní název:** `start aplikace: údaje zmizely ⇒ zrcadlo i session zahozeny`

**Příprava:** Abbott bez držení; nejprve `bumpGeneration("test-obnova-session")`, potom [`LibreLinkUpService.login`](../mobile/librelinkup-sluzba.md#symbol-20dc415d52dd6246) (aserce `true`) a kontrola, že token pro pozadí v prefs je testovací token A (důvod: start se generací nezastavuje). Potom [`zahoditPoZmizelychUdajich`](../mobile/librelinkup-sluzba.md#symbol-677a5bc525b01a32).

**Požadovaný assert contract:** Po úklidu služba není přihlášená a token pro pozadí v prefs je `null`.

**Meze:** Rozhodnutí o zahození tu nedělá helper `_startLluJakoInjection`; test volá úklid přímo. ID pacienta pro pozadí se nekontroluje. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-c5c7599fe0050e5e"></a>
#### 5. Dexcom: změna účtu během přihlašování neuloží údaje a nespustí poller ani server

**ID:** `SYMBOL-c5c7599fe0050e5e` · **Volání:** ř. 266 · **Callback:** `268–292` · **Skupina:** [`main.@group:2`](#symbol-97d08217b88ec786) · **Původní název:** `⭐ změna účtu během přihlašování ⇒ ⛔ údaje neuloženy, poller ani server`

**Příprava:** Dexcom na oko (`_dexcom`) drží odpověď na přihlášení `LoginPublisherAccountById`; server na oko; `DexcomShareService` s `credentialsSaver`, který jen počítá volání. [`DexcomShareService.connect`](../mobile/dexcom-share-sluzba.md#symbol-b912df102b80f70a) s testovacím Account ID; po odeslání `bumpGeneration("test-prepnuti")`; puštění.

**Požadovaný assert contract:** `connect` vrátí `false`; `lastError == DexcomShareService.chybaZmenaUctu`; ukladač údajů nebyl volán (0); [`isPolling`](../mobile/dexcom-share-sluzba.md#symbol-c96d5b268c171e4a) i `isLoggedIn` jsou `false`; server nedostal žádné volání.

**Meze:** Text chyby `chybaZmenaUctu` test nepíše. Stav před opravou uvádí jen komentář. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-a8e0a81b287cec96"></a>
#### 6. Dexcom: změna účtu během ukládání údajů nespustí poller ani server

**ID:** `SYMBOL-a8e0a81b287cec96` · **Volání:** ř. 294 · **Callback:** `294–310` · **Skupina:** [`main.@group:2`](#symbol-97d08217b88ec786) · **Původní název:** `změna účtu během ukládání údajů ⇒ ⛔ poller ani server`

**Příprava:** Dexcom bez držení; `credentialsSaver` během uložení zvedne generaci (`bumpGeneration("test-prepnuti-behem-ukladani")`); `connect`.

**Požadovaný assert contract:** `connect` vrátí `false`, `isPolling` je `false` a server nedostal žádné volání.

**Meze:** `isLoggedIn` ani `lastError` se tu nekontrolují. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-0310eb37d29af994"></a>
#### 7. Stav uložených údajů: chybějící nebo prázdné = zmizely, stejné = stejne, jiné = jine

**ID:** `SYMBOL-0310eb37d29af994` · **Volání:** ř. 314 · **Callback:** `315–384` · **Skupina:** [`main.@group:3`](#symbol-db3a884ea385c6c2) · **Původní název:** `údaje: null / prázdné ⇒ zmizely, stejné ⇒ stejne, jiné ⇒ jine`

**Příprava:** Synchronní případ. [`stavUlozenychUdajuLlu`](../mobile/cgm-relace-start-a-stari.md#symbol-f68795767f3da72a) s očekávaným testovacím e-mailem a heslem pro 5 dvojic (e-mail, heslo), kde aspoň jedna složka je `null` nebo prázdná, dále pro stejné údaje a pro jiný e-mail. [`stavUlozenychUdajuDexcom`](../mobile/cgm-relace-start-a-stari.md#symbol-9573e42ac466098f) pro nepřipojený účet, chybějícího uživatele, stejného a jiného uživatele.

**Požadovaný assert contract:** U 5 dvojic `StavUlozenychUdajuCgm.zmizely`, u stejných údajů `stejne`, u jiného e-mailu `jine` ([`StavUlozenychUdajuCgm`](../mobile/cgm-relace-start-a-stari.md#symbol-3e536072a6964b7e)). Dexcom: `pripojen: false` i chybějící uživatel ⇒ `zmizely`, stejný ⇒ `stejne`, jiný ⇒ `jine`.

**Meze:** Jiné heslo při stejném e-mailu ani prázdný uživatel Dexcom se nezkoušejí. Vazba: bez CALC karty (rozhodnutí startu služby CGM podle uložených údajů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-19c9cae7abc699f7"></a>
#### 8. Rozhodnutí startu: zmizelé údaje bez změny generace pokračují, se změnou zahodí

**ID:** `SYMBOL-19c9cae7abc699f7` · **Volání:** ř. 386 · **Callback:** `388–423` · **Skupina:** [`main.@group:3`](#symbol-db3a884ea385c6c2) · **Původní název:** `🪤 zmizely BEZ změny generace (= i chyba čtení) ⇒ pokračovat; zmizely + změna generace ⇒ zahodit`

**Příprava:** Synchronní případ. [`rozhodnoutStartCgm`](../mobile/cgm-relace-start-a-stari.md#symbol-00dfe7c75bc9f32e) pro `zmizely` bez a se změnou účtu; potom ve smyčce pro `stejne` a `jine` s oběma hodnotami `ucetSeZmenil`.

**Požadovaný assert contract:** `zmizely` + `false` ⇒ `RozhodnutiStartuCgm.pokracovat`; `zmizely` + `true` ⇒ `zahodit`; `stejne` ⇒ `pokracovat` a `jine` ⇒ `nechat` bez ohledu na změnu ([`RozhodnutiStartuCgm`](../mobile/cgm-relace-start-a-stari.md#symbol-5bc0bc333cf86fcc)).

**Meze:** Čistá funkce; komentář „Dnes (N5)“ popisuje dřívější stav. Vazba: bez CALC karty (rozhodnutí startu služby CGM podle uložených údajů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-bc49f3cfe3fbf41e"></a>
#### 9. Start LLU: čtení null bez změny generace nechá poller i zrcadlo

**ID:** `SYMBOL-bc49f3cfe3fbf41e` · **Volání:** ř. 425 · **Callback:** `427–449` · **Skupina:** [`main.@group:3`](#symbol-db3a884ea385c6c2) · **Původní název:** `🪤 LLU: čtení vrátí null BEZ změny generace ⇒ poller běží a zrcadlo pro pozadí zůstane`

**Příprava:** Helper `_startLluJakoInjection` s přečteným e-mailem i heslem `null` a bez přepnutí účtu; uloží `isPolling` a `isLoggedIn`, zastaví poller.

**Požadovaný assert contract:** Poller běžel, služba byla přihlášená a token pro pozadí v prefs je testovací token A. Helper navíc uvnitř požaduje úspěšné `login`.

**Meze:** Pořadí kroků startu napodobuje helper podle svého komentáře; `injection.dart` se zde nečetl. Volání serveru se nekontroluje. Vazba: bez CALC karty (rozhodnutí startu služby CGM podle uložených údajů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-7d1592d83f0c6cdf"></a>
#### 10. Start LLU: změna generace a zmizelé údaje zahodí zrcadlo i session

**ID:** `SYMBOL-7d1592d83f0c6cdf` · **Volání:** ř. 451 · **Callback:** `452–471` · **Skupina:** [`main.@group:3`](#symbol-db3a884ea385c6c2) · **Původní název:** `LLU: změna generace + údaje zmizely ⇒ zrcadlo i session zahozeny`

**Příprava:** `_startLluJakoInjection` s údaji `null` a se zvednutím generace hned po loginu.

**Požadovaný assert contract:** Poller neběžel, služba není přihlášená a token pro pozadí v prefs je `null`.

**Meze:** Podle kódu helperu se úklid spustí hned po loginu, takže `fetchConnections` se nezavolá; test to přímo nekontroluje. Vazba: bez CALC karty (rozhodnutí startu služby CGM podle uložených údajů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-bc4ea44883ac0628"></a>
#### 11. injection.dart zachytí generaci před přihlášením a rozhoduje přes rozhodnoutStartCgm

**ID:** `SYMBOL-bc4ea44883ac0628` · **Volání:** ř. 473 · **Callback:** `475–489` · **Skupina:** [`main.@group:3`](#symbol-db3a884ea385c6c2) · **Původní název:** `injection.dart: generace zachycená PŘED login, rozhoduje rozhodnoutStartCgm`

**Příprava:** Synchronní případ čte `lib/injection.dart` (relativně k pracovní složce testu).

**Požadovaný assert contract:** Text neobsahuje `_StavUlozenychUdaju`; `rozhodnoutStartCgm(` se v něm vyskytuje právě dvakrát (důvod aserce: LLU a Dexcom); zachycení `generaceStartuLlu` i `generaceStartuDex` je na pozici větší než 0 a před příslušným voláním `lluService.login(lluEmail` resp. `dexcomService.login(dexUser`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Pořadí textů nedokládá skutečný tok; `injection.dart` se zde nečetl. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

### Vlastní pomocné definice a lifecycle

<a id="symbol-8f44ebe79d83d42d"></a>
#### `_Http`

**ID:** `SYMBOL-8f44ebe79d83d42d` · **Umístění:** `40–75` · **Role:** třída na oko

HTTP adaptér na oko (`HttpClientAdapter`). Dokumentační komentář (ř. 40–41) říká, že se drží odpověď na cestu **končící** `drzetCestu`, dokud ji test nepustí. Kód (ř. 59) ale drží každý požadavek, jehož cesta `drzetCestu` **obsahuje** (`contains`); případ 1.3 na tom staví s hodnotou `/`. Platí kód (FIND-D3-1390). Pole: funkce `route` (vrací stav a tělo), volitelné `drzetCestu`, seznam `volani` a dvě `Completer` `drzenoOdeslano` a `pustit`. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 1, 2, 3, 4, 5, 6, 9, 10); dále helper [`_dio`](#symbol-d1592cd48c7d7b91).

<a id="symbol-750a750f3cba050f"></a>
#### `_Http.new`

**ID:** `SYMBOL-750a750f3cba050f` · **Umístění:** `43` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-8f44ebe79d83d42d)

Poziční `route` a pojmenovaný volitelný `drzetCestu`.

<a id="symbol-08a74bb8489eb4b3"></a>
#### `_Http.fetch`

**ID:** `SYMBOL-08a74bb8489eb4b3` · **Umístění:** `51–71` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-8f44ebe79d83d42d)

Zapíše požadavek do `volani`. Je-li `drzetCestu` nastavené a cesta ho obsahuje, dokončí `drzenoOdeslano` (jen poprvé) a počká na `pustit`. Potom vezme stav a tělo z `route` a vrátí `ResponseBody` s JSON (text těla beze změny, jinak `jsonEncode`) a hlavičkou `content-type` `application/json`.

<a id="symbol-72a43c98f97cd560"></a>
#### `_Http.close`

**ID:** `SYMBOL-72a43c98f97cd560` · **Umístění:** `73–74` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-8f44ebe79d83d42d)

Nedělá nic.

<a id="symbol-d1592cd48c7d7b91"></a>
#### `_dio`

**ID:** `SYMBOL-d1592cd48c7d7b91` · **Umístění:** `77–78` · **Role:** pomocná definice

Vrátí `Dio` s danou `baseUrl` a adaptérem `_Http`. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 1, 2, 3, 4, 5, 6, 9, 10).

<a id="symbol-6f9eb4ca96978322"></a>
#### `_abbott`

**ID:** `SYMBOL-6f9eb4ca96978322` · **Umístění:** `80–108` · **Role:** pomocná definice

Odpovědi Abbottu na oko (dokumentační komentář: přihlášení a jeden člověk, bez grafu, poller dostane 404). Cesta končící `/llu/auth/login` dá 200 s testovacím tokenem a ID uživatele účtu A; `/llu/connections` dá 200 s jedním pacientem (ID a jméno se neopisují); ostatní cesty 404. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 1, 2, 3, 4, 9, 10).

<a id="symbol-bfe3dc03de2aa8d5"></a>
#### `_server`

**ID:** `SYMBOL-bfe3dc03de2aa8d5` · **Umístění:** `110` · **Role:** pomocná definice

Server na oko: každá cesta 200 s prázdným objektem. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 1, 2, 3, 5, 6).

<a id="symbol-ba4a592917caf0d9"></a>
#### `_startLluJakoInjection`

**ID:** `SYMBOL-ba4a592917caf0d9` · **Umístění:** `112–151` · **Role:** pomocná definice

Asynchronní helper. Dokumentační komentář: totéž pořadí kroků jako start LLU v `injection.dart` (login, rozhodnutí, `fetchConnections`, rozhodnutí, poller); úložiště „přečte“ zadaný e-mail a heslo (`null` = chyba čtení nebo zmizelé údaje); `syncHistoryIfNeeded` se vynechává. Kód: uloží generaci `g0`, požaduje úspěšné [`LibreLinkUpService.login`](../mobile/librelinkup-sluzba.md#symbol-20dc415d52dd6246) (`expect`), volitelně zvedne generaci („test-prepnuti“); po loginu a znovu po [`fetchConnections`](../mobile/librelinkup-sluzba.md#symbol-3bc556882b10d690) vyhodnotí lokální `rozhodnuti`: `zahodit` ⇒ [`zahoditPoZmizelychUdajich`](../mobile/librelinkup-sluzba.md#symbol-677a5bc525b01a32) a konec, `nechat` ⇒ konec; nakonec spustí [`startPolling`](../mobile/librelinkup-sluzba.md#symbol-f2de5ed801d3d2d2) jen tehdy, když [`lluSpustitPollerPoStartu`](../mobile/librelinkup-sluzba.md#symbol-1ad5f560e0f545f3) pro výsledek spojení a `patientStatus` vrátí `true`. Helper sám obsahuje jednu aserci; `injection.dart` se zde nečetl. Podle výskytu jména ve zdroji ho používá 2 z 11 případů modulu (č. 9, 10).

<a id="symbol-e9dccbe2998d904f"></a>
#### `_startLluJakoInjection.rozhodnuti`

**ID:** `SYMBOL-e9dccbe2998d904f` · **Umístění:** `125–133` · **Role:** pomocná definice · **Vlastník:** [`_startLluJakoInjection`](#symbol-ba4a592917caf0d9)

Lokální funkce helperu: [`rozhodnoutStartCgm`](../mobile/cgm-relace-start-a-stari.md#symbol-00dfe7c75bc9f32e) nad [`stavUlozenychUdajuLlu`](../mobile/cgm-relace-start-a-stari.md#symbol-f68795767f3da72a) (přečtené údaje proti očekávanému testovacímu e-mailu a heslu) a příznakem změny účtu `!AccountScope.isCurrent(g0)` ([`AccountScope.isCurrent`](../mobile/ucet-scope.md#symbol-4b866e8ee37e122a)). Helper ji volá po loginu a po `fetchConnections`, pokaždé dvakrát (ř. 134, 138, 140 a 144).

<a id="symbol-d676ae731a34f80f"></a>
#### `_dexcom`

**ID:** `SYMBOL-d676ae731a34f80f` · **Umístění:** `153–159` · **Role:** pomocná definice

Odpovědi Dexcomu na oko (dokumentační komentář: přihlášení přes Account ID, krok 1 se přeskočí): cesta s `LoginPublisherAccountById` dá 200 s testovacím ID session, ostatní cesty 404 s prázdným tělem. Podle výskytu jména ve zdroji ho používá 2 z 11 případů modulu (č. 5, 6).

<a id="symbol-b06e2f72dee73a50"></a>
#### `main`

**ID:** `SYMBOL-b06e2f72dee73a50` · **Umístění:** `161–491` · **Role:** registrační kořen

Lokální `void main()`. Inicializuje `TestWidgetsFlutterBinding`, registruje `setUp` a tři skupiny. Volajícím je testovací framework.

<a id="symbol-6bcd8881d00f7ab4"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-6bcd8881d00f7ab4` · **Volání:** ř. 164 · **Umístění:** `164–166` · **Role:** registrační kořen

Lifecycle před případy modulu: prázdné počáteční hodnoty `SharedPreferences`. Generaci účtu nenuluje.

<a id="symbol-26885297d9cda214"></a>
#### `main.@group:1`

**ID:** `SYMBOL-26885297d9cda214` · **Volání:** ř. 169 · **Umístění:** `169–262` · **Role:** registrační kořen

Skupina „Libre (LibreLinkUp)“ se čtyřmi případy.

<a id="symbol-97d08217b88ec786"></a>
#### `main.@group:2`

**ID:** `SYMBOL-97d08217b88ec786` · **Volání:** ř. 265 · **Umístění:** `265–311` · **Role:** registrační kořen

Skupina „Dexcom Share“ se dvěma případy.

<a id="symbol-db3a884ea385c6c2"></a>
#### `main.@group:3`

**ID:** `SYMBOL-db3a884ea385c6c2` · **Volání:** ř. 313 · **Umístění:** `313–490` · **Role:** registrační kořen

Skupina „R1 — start aplikace: rozhodnutí po auto-loginu“ s pěti případy.

## Modul 2: `cgm_single_source_regression_test.dart`

**Zdroj:** `mobile/test/core/services/cgm_single_source_regression_test.dart`

Mobilní modul (30. 8. 2026, skupina 3 přepsána po rozhodnutí K2-1 / K3-1 25. 9. 2026) hlídá podle hlavičky, že preference zdroje CGM nesmí nic zastavit: prázdná, cizí nebo neexistující preference vede k výchozímu chování nebo k náhradnímu zdroji a alarm vždy dostane řadu. Testuje [`CgmSourcePreference.fromJson`](../mobile/priority-cgm.md#symbol-1a496187a05fa358), [`CgmSourceSelector.select`](../mobile/priority-cgm.md#symbol-4e693e96b8c3e736), [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648) a [`CgmSourceRegistry.forSourceValue`](../mobile/priority-sync-a-identita.md#symbol-b6e1fbae49bce9aa); jeden případ čte text `lib/core/services/background_cgm_service.dart`. Vstupy jsou body [`CgmRowLike`](../mobile/priority-cgm.md#symbol-e94c9bd1b168a743) z helperů `dex` a `lib` vůči pevnému času `t` = 30. 8. 2026 3:00 (místní čas, bez UTC); preference v režimu `prefer` ([`CgmPriorityMode`](../mobile/priority-cgm.md#symbol-7057dac24a77bac9)). Výběr vrací [`CgmSelection`](../mobile/priority-cgm.md#symbol-1633161473d5dabc) nebo pro alarm [`CgmAlarmSelection`](../mobile/priority-cgm.md#symbol-2d235734aa9cca6d). Alarm se nespouští ani nedoručuje; prahy stránka nehodnotí.

### Dohledatelné test cases

<a id="symbol-4d84c09a3766f377"></a>
#### 1. Chybějící klíč preference vede k výchozímu chování a hodnota se vybere

**ID:** `SYMBOL-4d84c09a3766f377` · **Volání:** ř. 41 · **Callback:** `41–51` · **Skupina:** [`main.@group:1`](#symbol-99c9a41afa4c9677) · **Původní název:** `chybějící klíč → výchozí chování, hodnota se VYBERE`

**Příprava:** `CgmSourcePreference.fromJson(null)`; potom `select` s jedním bodem Dexcom 3,1 mmol/l starým 2 min.

**Požadovaný assert contract:** Preference se rovná `CgmSourcePreference.defaults`; vybraná hodnota je 3,1.

**Meze:** Jen jeden bod; zdroj výběru se nekontroluje. Vazba: bez CALC karty (parsování a výchozí stav preference zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-cc236c226798fb8c"></a>
#### 2. Preference přepsaná cizími klíči vede k výchozímu chování

**ID:** `SYMBOL-cc236c226798fb8c` · **Volání:** ř. 53 · **Callback:** `53–66` · **Skupina:** [`main.@group:1`](#symbol-99c9a41afa4c9677) · **Původní název:** `přepsaná cizím obsahem (wearable klíče) → výchozí chování`

**Příprava:** `fromJson` s mapou dvou klíčů nositelných zařízení (kroky, spánek); `select` s bodem Dexcom 2,9 starým 1 min.

**Požadovaný assert contract:** Preference se rovná `defaults`; vybraná hodnota je 2,9.

**Meze:** Jen jedna podoba cizího obsahu. Vazba: bez CALC karty (parsování a výchozí stav preference zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-694db2561fb9dc68"></a>
#### 3. Preferovaný zdroj už neexistuje: výběr vybere Dexcom

**ID:** `SYMBOL-694db2561fb9dc68` · **Volání:** ř. 68 · **Callback:** `69–82` · **Skupina:** [`main.@group:1`](#symbol-99c9a41afa4c9677) · **Původní název:** `preferovaný zdroj UŽ NEEXISTUJE (Libre sundané) → nespadne, vybere Dexcom`

**Příprava:** Preference `prefer` se zdrojem `libre_linkup`; `select` s jediným bodem Dexcom 3,4 starým 3 min.

**Požadovaný assert contract:** Vybraná hodnota je 3,4; `fellBack` je `true` a `fellBackFrom == "libre_linkup"`.

**Meze:** „Nespadne“ z názvu znamená jen, že volání vrátí výsledek; výjimka se zvlášť nehlídá. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-3c8cb76613dca9c7"></a>
#### 4. Jediný Dexcom se vybere bez rozporu a bez náhrady

**ID:** `SYMBOL-3c8cb76613dca9c7` · **Volání:** ř. 86 · **Callback:** `86–92` · **Skupina:** [`main.@group:2`](#symbol-9a334d95c209968d) · **Původní název:** `jediný Dexcom → vybere se, žádný rozpor, žádný fallback`

**Příprava:** `select` s jediným bodem Dexcom 5,5 (teď), bez preference.

**Požadovaný assert contract:** Hodnota 5,5; `perSource` má jednu položku; `discrepancy` je `null`; `fellBack` je `false`.

**Meze:** Bez preference. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-248b513f69f54b76"></a>
#### 5. Přidání druhého zdroje nezmění vybranou hodnotu prvního

**ID:** `SYMBOL-248b513f69f54b76` · **Volání:** ř. 94 · **Callback:** `95–108` · **Skupina:** [`main.@group:2`](#symbol-9a334d95c209968d) · **Původní název:** `přidání druhého zdroje NEZMĚNÍ, co se stane s hodnotou z prvního`

**Příprava:** Preference `prefer` Dexcom; `select` jen s Dexcom 4,2 a potom s Dexcom 4,2 a Libre 4,4 (oba teď).

**Požadovaný assert contract:** Obě vybrané hodnoty se rovnají.

**Meze:** Zkouší se jedna dvojice hodnot s preferencí Dexcomu; bez preference ani s jinými rozdíly se nezkouší. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-62b633392488441c"></a>
#### 6. Dexcom jako jediný zdroj je v registru zdrojů

**ID:** `SYMBOL-62b633392488441c` · **Volání:** ř. 110 · **Callback:** `110–116` · **Skupina:** [`main.@group:2`](#symbol-9a334d95c209968d) · **Původní název:** `Dexcom jako JEDINÝ zdroj je pořád v registru (alarm ho pozná)`

**Příprava:** [`CgmSourceRegistry.forSourceValue`](../mobile/priority-sync-a-identita.md#symbol-b6e1fbae49bce9aa) pro hodnotu `dexcom_share`.

**Požadovaný assert contract:** Výsledek není `null` a jeho `id` je `dexcom_share`.

**Meze:** Důsledek pro cyklus na pozadí (větev `_legacy`) uvádí jen komentář. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-f0ce03a58fec92fa"></a>
#### 7. Cyklus na pozadí vybírá alarmovou řadu přes selectForAlarm

**ID:** `SYMBOL-f0ce03a58fec92fa` · **Volání:** ř. 126 · **Callback:** `126–139` · **Skupina:** [`main.@group:3`](#symbol-11639224085981cf) · **Původní název:** `background smyčka vybírá alarmovou řadu přes selectForAlarm`

**Příprava:** Synchronní případ čte `lib/core/services/background_cgm_service.dart` (relativně k pracovní složce testu).

**Požadovaný assert contract:** Soubor existuje; text obsahuje import `package:mobile/core/services/cgm_source_priority.dart`, volání `CgmSourceSelector.selectForAlarm(` a `selectAlarmSeries(`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Že `_bgSyncCGM` volá `selectAlarmSeries` a ten `selectForAlarm`, uvádějí jen důvody asercí; test hledá jen výskyt textu kdekoli v souboru. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-671c92d128b624cb"></a>
#### 8. Neexistující preferovaný zdroj neumlčí alarm: alarm dostane řadu Dexcomu

**ID:** `SYMBOL-671c92d128b624cb` · **Volání:** ř. 141 · **Callback:** `142–158` · **Skupina:** [`main.@group:3`](#symbol-11639224085981cf) · **Původní název:** `preferovaný zdroj NEEXISTUJE → alarm pořád dostane řadu Dexcomu`

**Příprava:** Preference `prefer` se zdrojem `libre_linkup`; [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648) se dvěma body Dexcom 3,1 (2 min) a 3,4 (7 min).

**Požadovaný assert contract:** `sourceId == "dexcom_share"`, nejnovější hodnota 3,1 a `fellBack` je `true`.

**Meze:** Výběr řady, ne vyhodnocení prahu; alarm se nespouští. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-78933e60780740c7"></a>
#### 9. Rozbitá preference: alarm dostane řadu

**ID:** `SYMBOL-78933e60780740c7` · **Volání:** ř. 160 · **Callback:** `160–170` · **Skupina:** [`main.@group:3`](#symbol-11639224085981cf) · **Původní název:** `rozbitá preference → alarm pořád dostane řadu`

**Příprava:** Preference z mapy cizích klíčů; `selectForAlarm` s bodem Dexcom 2,9 (1 min).

**Požadovaný assert contract:** Nejnovější hodnota výběru je 2,9.

**Meze:** Zdroj ani `fellBack` se nekontrolují; alarm se nespouští. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-b8bb472aea882188"></a>
#### `dex`

**ID:** `SYMBOL-b8bb472aea882188` · **Umístění:** `27–31` · **Role:** pomocná definice

Vrátí [`CgmRowLike`](../mobile/priority-cgm.md#symbol-e94c9bd1b168a743) se zdrojem `dexcom_share`, hodnotou v mmol/l a časem `t` minus `minutesAgo` minut (výchozí 0). Podle výskytu jména ve zdroji ho používá 7 z 9 případů modulu (č. 1, 2, 3, 4, 5, 8, 9).

<a id="symbol-118428341b148692"></a>
#### `lib`

**ID:** `SYMBOL-118428341b148692` · **Umístění:** `33–37` · **Role:** pomocná definice

Vrátí `CgmRowLike` se zdrojem `libre_api`, hodnotou v mmol/l a časem `t` minus `minutesAgo` minut (výchozí 0). Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 5).

<a id="symbol-63376b89de3a6da1"></a>
#### `main`

**ID:** `SYMBOL-63376b89de3a6da1` · **Umístění:** `39–172` · **Role:** registrační kořen

Lokální `void main()` se třemi skupinami; bez `setUp` a bez inicializace bindingu. Volajícím je testovací framework.

<a id="symbol-99c9a41afa4c9677"></a>
#### `main.@group:1`

**ID:** `SYMBOL-99c9a41afa4c9677` · **Volání:** ř. 40 · **Umístění:** `40–83` · **Role:** registrační kořen

Skupina o rozbité nebo vymazané preferenci `data_source_preferences["cgm"]` se třemi případy.

<a id="symbol-9a334d95c209968d"></a>
#### `main.@group:2`

**ID:** `SYMBOL-9a334d95c209968d` · **Volání:** ř. 85 · **Umístění:** `85–117` · **Role:** registrační kořen

Skupina „jeden zdroj se chová stejně jako dva“ se třemi případy.

<a id="symbol-11639224085981cf"></a>
#### `main.@group:3`

**ID:** `SYMBOL-11639224085981cf` · **Volání:** ř. 124 · **Umístění:** `125–171` · **Role:** registrační kořen

Skupina „alarmová cesta: priorita VYBÍRÁ zdroj, nikdy alarm nezastaví (K2-1)“ se třemi případy. Komentář (ř. 119–123) uvádí, že skupina byla po K2-1 přepsána a že dřívější test zakazoval import priority v cyklu na pozadí.

## Modul 3: `cgm_source_liveness_test.dart`

**Zdroj:** `mobile/test/core/services/cgm_source_liveness_test.dart`

Mobilní modul (8/2026) hlídá podle hlavičky invariant „aspoň jeden živý zdroj CGM“: bez živého zdroje musí naskočit varování a ztlumení připomínky výměny senzoru se na toto varování nesmí přelít. Testuje [`liveSourceLabels`](../mobile/priority-sync-a-identita.md#symbol-fb17fdffd36e8c8e), [`anyLive`](../mobile/priority-sync-a-identita.md#symbol-5b0b1558bb6f43a9) a [`allLabels`](../mobile/priority-sync-a-identita.md#symbol-ab77c18f7d9e464e) registru [`CgmSourceRegistry`](../mobile/priority-sync-a-identita.md#symbol-492c6f769fb0dff9) a funkce [`SensorSessionService.familyOfSourceId`](../mobile/senzorove-relace-sluzba.md#symbol-30a680d060340a00), [`familyOf`](../mobile/senzorove-relace-sluzba.md#symbol-d52ae9fe3b10da97), [`knownFamilies`](../mobile/senzorove-relace-sluzba.md#symbol-c6f0387f8dfc5748) a [`isSupersededByLiveSensor`](../mobile/senzorove-relace-sluzba.md#symbol-78cd246830b3e8c6) služby senzorových relací. Nastavení nahrazuje mock `MockUserSettingsService` z `test/helpers/mock_user_settings_service.dart` (mocktail); ten soubor se v tomto balíku nečetl a popis vychází jen z volání v testu. `SharedPreferences` jsou v paměti. Zobrazení banneru ani notifikace žádný případ nepokrývá.

### Dohledatelné test cases

<a id="symbol-36538c96c6c7660d"></a>
#### 1. Nic není přihlášené: invariant je porušen

**ID:** `SYMBOL-36538c96c6c7660d` · **Volání:** ř. 42 · **Callback:** `43–58` · **Skupina:** [`main.@group:1`](#symbol-cadcc59029378b49) · **Původní název:** `nic není přihlášené → porušeno (banner + notifikace MUSÍ naskočit)`

**Příprava:** Prázdné prefs; mock `isDexcomConnected` vrací `false`.

**Požadovaný assert contract:** `liveSourceLabels` vrátí prázdný seznam a `anyLive` vrátí `false`.

**Meze:** Banner a notifikaci z názvu test nezobrazuje ani nekontroluje. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-d95c762bb79b1fd7"></a>
#### 2. Přihlášené Libre: invariant platí

**ID:** `SYMBOL-d95c762bb79b1fd7` · **Volání:** ř. 60 · **Callback:** `60–74` · **Skupina:** [`main.@group:1`](#symbol-cadcc59029378b49) · **Původní název:** `přihlášené Libre → invariant platí`

**Příprava:** Prefs s klíči `BackgroundCgmService.prefLluTokenKey` a `prefLluPatientIdKey` (testovací hodnoty); Dexcom `false`.

**Požadovaný assert contract:** `liveSourceLabels` vrátí `["Libre"]`.

**Meze:** `anyLive` se tu nevolá. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-2399ab07d09523de"></a>
#### 3. Přihlášený Dexcom: invariant platí

**ID:** `SYMBOL-2399ab07d09523de` · **Volání:** ř. 76 · **Callback:** `76–87` · **Skupina:** [`main.@group:1`](#symbol-cadcc59029378b49) · **Původní název:** `přihlášený Dexcom → invariant platí`

**Příprava:** Prázdné prefs; Dexcom `true`.

**Požadovaný assert contract:** `liveSourceLabels` vrátí `["Dexcom"]`.

**Meze:** `anyLive` se tu nevolá. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-f737a1898cfed166"></a>
#### 4. Token Libre bez pacienta nestačí

**ID:** `SYMBOL-f737a1898cfed166` · **Volání:** ř. 89 · **Callback:** `89–99` · **Skupina:** [`main.@group:1`](#symbol-cadcc59029378b49) · **Původní název:** `půlka Libre přihlášení (token bez pacienta) NESTAČÍ`

**Příprava:** Prefs jen s klíčem tokenu LLU; Dexcom `false`.

**Požadovaný assert contract:** `anyLive` vrátí `false`.

**Meze:** Opačná půlka (pacient bez tokenu) se nezkouší. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-3f8cf7667b9608ab"></a>
#### 5. Chyba čtení stavu Dexcomu znamená neživý zdroj

**ID:** `SYMBOL-3f8cf7667b9608ab` · **Volání:** ř. 101 · **Callback:** `102–111` · **Skupina:** [`main.@group:1`](#symbol-cadcc59029378b49) · **Původní název:** `chyba čtení Dexcom stavu = NEŽIVÝ (fail-safe: radši varuj)`

**Příprava:** Prázdné prefs; `isDexcomConnected` vyhodí výjimku (`thenThrow`).

**Požadovaný assert contract:** `anyLive` vrátí `false`; výjimka se do testu nepropaguje.

**Meze:** Jen jeden druh výjimky. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-78e33879489f5903"></a>
#### 6. Text varování jmenuje známé zdroje z registru

**ID:** `SYMBOL-78e33879489f5903` · **Volání:** ř. 113 · **Callback:** `114–121` · **Zmrazený rozsah (historie):** `114–120` · **Skupina:** [`main.@group:1`](#symbol-cadcc59029378b49) · **Původní název:** `text varování jmenuje VŠECHNY známé zdroje (ze stejného registru)`

**Příprava:** Prázdné prefs; bez předpisu mocku.

**Požadovaný assert contract:** `allLabels` vrátí `["Libre", "Dexcom", "Syai"]`.

**Meze:** Název říká „všechny známé zdroje“; test porovnává pevný seznam tří jmen (komentář: třetí zdroj Syai doplněn 27. 10. 2026). Samotný text varování se nekontroluje. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-c70b9bd5b6ebd00d"></a>
#### 7. ID zdroje z registru má rodinu senzoru

**ID:** `SYMBOL-c70b9bd5b6ebd00d` · **Volání:** ř. 125 · **Callback:** `125–146` · **Zmrazený rozsah (historie):** `124–145` · **Skupina:** [`main.@group:2`](#symbol-6e4c1c8b68030120) · **Původní název:** `každé ID z registru má rodinu senzoru`

**Příprava:** Smyčka přes `CgmSourceRegistry.catalog`; potom čtyři pevné vstupy.

**Požadovaný assert contract:** Pro ID z katalogu vrátí [`SensorSessionService.familyOfSourceId`](../mobile/senzorove-relace-sluzba.md#symbol-30a680d060340a00) hodnotu různou od `null`; `libre_linkup` ⇒ `libre`, `dexcom_share` ⇒ `dexcom`, `manual` a `null` ⇒ `null`.

**Meze:** Počet zdrojů katalogu test nepíše. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-f757f2baad89241e"></a>
#### 8. Rodiny z registru a známé rodiny se kryjí

**ID:** `SYMBOL-f757f2baad89241e` · **Volání:** ř. 148 · **Callback:** `148–163` · **Zmrazený rozsah (historie):** `147–162` · **Skupina:** [`main.@group:2`](#symbol-6e4c1c8b68030120) · **Původní název:** `každá známá RODINA má v registru aspoň jeden zdroj (a naopak)`

**Příprava:** Rodiny z ID katalogu (`map`, `whereType<String>`, množina).

**Požadovaný assert contract:** Množina se rovná množině [`knownFamilies`](../mobile/senzorove-relace-sluzba.md#symbol-c6f0387f8dfc5748).

**Meze:** Podle komentáře drží v páru katalog a `familyPrefixes`; test porovnává jen množiny rodin. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-e62811f0e3363ddb"></a>
#### 9. Nic neměří: varování platí a připomínka výměny se neztlumí

**ID:** `SYMBOL-e62811f0e3363ddb` · **Volání:** ř. 165 · **Callback:** `166–193` · **Zmrazený rozsah (historie):** `165–192` · **Skupina:** [`main.@group:2`](#symbol-6e4c1c8b68030120) · **Původní název:** `⛔ nic neměří: varování PLATÍ a připomínka výměny se NEZTLUMÍ`

**Příprava:** Prázdné prefs; Dexcom `false`; relace senzoru [`SensorSession`](../mobile/senzorove-relace-sluzba.md#symbol-273adba8ec9dc02f) (typ `dexcom_one_plus`, start 1. 8. 2026, 10 dní); [`isSupersededByLiveSensor`](../mobile/senzorove-relace-sluzba.md#symbol-78cd246830b3e8c6) s prázdnou množinou živých rodin a `now` 20. 8. 2026.

**Požadovaný assert contract:** `anyLive` vrátí `false` a `isSupersededByLiveSensor` vrátí `false`.

**Meze:** Zobrazení varování ani připomínky se nekontroluje. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-7413e28efde1bf73"></a>
#### 10. Rodiny podle ID zdroje a podle typu senzoru se shodují

**ID:** `SYMBOL-7413e28efde1bf73` · **Volání:** ř. 195 · **Callback:** `195–205` · **Zmrazený rozsah (historie):** `194–204` · **Skupina:** [`main.@group:2`](#symbol-6e4c1c8b68030120) · **Původní název:** `rodiny sedí na to, co vrací familyOf(sensor_type)`

**Příprava:** `familyOfSourceId` proti [`familyOf`](../mobile/senzorove-relace-sluzba.md#symbol-d52ae9fe3b10da97) pro dvě dvojice.

**Požadovaný assert contract:** `libre_linkup` dá stejnou rodinu jako `libre2plus`; `dexcom_share` stejnou jako `dexcom_one_plus`.

**Meze:** Jen dva modely senzoru. Vazba: bez CALC karty (živost zdrojů a párování rodin senzorů, ne výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="symbol-17ae152f14f21527"></a>
#### `main`

**ID:** `SYMBOL-17ae152f14f21527` · **Umístění:** `27–207` · **Zmrazený rozsah (historie):** `27–206` · **Role:** registrační kořen

Lokální `void main()`. Inicializuje binding, deklaruje `late` mock `settings`, registruje `setUp`, lokální helper `prefsWith` a dvě skupiny. Volajícím je testovací framework.

<a id="symbol-c25f91e70bda30d4"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-c25f91e70bda30d4` · **Volání:** ř. 32 · **Umístění:** `32–34` · **Role:** registrační kořen

Lifecycle před případy modulu: nový mock nastavení z `createMockUserSettingsService()` (helper mimo modul, nečten).

<a id="symbol-b96efa22a0503072"></a>
#### `main.prefsWith`

**ID:** `SYMBOL-b96efa22a0503072` · **Umístění:** `36–39` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-17ae152f14f21527)

Lokální asynchronní helper v `main`: nastaví počáteční hodnoty `SharedPreferences` na zadanou mapu a vrátí instanci. Podle výskytu jména ve zdroji ho používá 7 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 9).

<a id="symbol-cadcc59029378b49"></a>
#### `main.@group:1`

**ID:** `SYMBOL-cadcc59029378b49` · **Volání:** ř. 41 · **Umístění:** `41–122` · **Zmrazený rozsah (historie):** `41–121` · **Role:** registrační kořen

Skupina o invariantu „aspoň jeden živý CGM zdroj“ se šesti případy.

<a id="symbol-6e4c1c8b68030120"></a>
#### `main.@group:2`

**ID:** `SYMBOL-6e4c1c8b68030120` · **Volání:** ř. 124 · **Umístění:** `124–206` · **Zmrazený rozsah (historie):** `123–205` · **Role:** registrační kořen

Skupina „most registr ↔ zaznamenaná session“ se čtyřmi případy.

## Modul 4: `cgm_source_priority_test.dart`

**Zdroj:** `mobile/test/core/services/cgm_source_priority_test.dart`

Mobilní modul (25. 8. 2026; skupina alarmů přepsána 25. 9. 2026 po rozhodnutí K2-1 / K3-1, skupiny 5 a 6 doplněny rozhodnutím O1 → c) hlídá arbitráž „která hodnota je aktuální“: registr zdrojů [`CgmSourceRegistry.forSourceValue`](../mobile/priority-sync-a-identita.md#symbol-b6e1fbae49bce9aa), bezpečné parsování preference [`CgmSourcePreference`](../mobile/priority-cgm.md#symbol-00cb4f71cd6b3151), výběr hodnoty [`CgmSourceSelector.select`](../mobile/priority-cgm.md#symbol-4e693e96b8c3e736), výběr pro alarm [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648) s výsledkem [`CgmAlarmSelection`](../mobile/priority-cgm.md#symbol-2d235734aa9cca6d), výzvu k volbě hlavního senzoru [`CgmPriorityPrompt.decide`](../mobile/priority-cgm.md#symbol-138ae63eed964b56) a hlášení rozporu [`CgmDiscrepancy`](../mobile/priority-cgm.md#symbol-ade6b50c5ad1a3a0). Vstupy jsou body [`CgmRowLike`](../mobile/priority-cgm.md#symbol-e94c9bd1b168a743) z helperů `libre` a `dexcom` vůči pevnému `now` = 25. 8. 2026 12:00 (místní čas) a modulové konstanty `preferDexcom` a `preferLibre` (režim `prefer`). Podle hlavičky alarm bere tentýž zdroj jako obrazovka včetně vědomého důsledku DK2 (prioritní Dexcom 5,0 a Libre 3,2 mmol/l ⇒ alarm podle Dexcomu). Alarm se nespouští; prahy, okna čerstvosti ani hranice rozporu stránka nehodnotí.

### Dohledatelné test cases

<a id="symbol-0d729aeae077370b"></a>
#### 1. Cesty Libre se mapují na jeden zdroj

**ID:** `SYMBOL-0d729aeae077370b` · **Volání:** ř. 43 · **Callback:** `43–48` · **Skupina:** [`main.@group:1`](#symbol-9834c4780af35d61) · **Původní název:** `mapuje všechny Libre cesty na jeden zdroj`

**Příprava:** [`CgmSourceRegistry.forSourceValue`](../mobile/priority-sync-a-identita.md#symbol-b6e1fbae49bce9aa) pro 4 hodnoty zdroje (`libre_api`, `ble`, `nfc`, `juggluco_bridge`).

**Požadovaný assert contract:** Pro každou vrátí zdroj s `id == "libre_linkup"`.

**Meze:** Název mluví o všech cestách Libre; test zkouší právě tyto čtyři hodnoty. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-bacf15ba273ac94c"></a>
#### 2. Dexcom je vlastní zdroj

**ID:** `SYMBOL-bacf15ba273ac94c` · **Volání:** ř. 50 · **Callback:** `50–53` · **Skupina:** [`main.@group:1`](#symbol-9834c4780af35d61) · **Původní název:** `Dexcom je vlastní zdroj`

**Příprava:** `forSourceValue("dexcom_share")`.

**Požadovaný assert contract:** Vrácený zdroj má `id == "dexcom_share"`.

**Meze:** Jen jedna hodnota. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-13a6bf38a86e3627"></a>
#### 3. Ruční zadání ani neznámý zdroj nejsou senzor

**ID:** `SYMBOL-13a6bf38a86e3627` · **Volání:** ř. 55 · **Callback:** `55–59` · **Skupina:** [`main.@group:1`](#symbol-9834c4780af35d61) · **Původní název:** `ruční zadání ani neznámý zdroj nejsou senzor`

**Příprava:** `forSourceValue` pro `manual`, `mock` a prázdný text.

**Požadovaný assert contract:** Tři volání vrátí `null`.

**Meze:** Jen tři hodnoty. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-408bd74bb882ecdb"></a>
#### 4. ID zdrojů katalogu odpovídají serverovému registru

**ID:** `SYMBOL-408bd74bb882ecdb` · **Volání:** ř. 61 · **Callback:** `61–70` · **Zmrazený rozsah (historie):** `61–69` · **Skupina:** [`main.@group:1`](#symbol-9834c4780af35d61) · **Původní název:** `ID zdrojů se shodují se serverovým registrem cgm_ingest_guard`

**Příprava:** ID z `CgmSourceRegistry.catalog` (`map`, seznam).

**Požadovaný assert contract:** Seznam je přesně `["libre_linkup", "dexcom_share", "syai"]`.

**Meze:** Serverový registr `cgm_ingest_guard` test nečte; shodu se serverem uvádí jen název a komentář (ID `syai` doplněno 27. 10. 2026). Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-add9db92b2f1192b"></a>
#### 5. Nesmyslná preference ze serveru vede k výchozímu chování

**ID:** `SYMBOL-add9db92b2f1192b` · **Volání:** ř. 74 · **Callback:** `74–86` · **Zmrazený rozsah (historie):** `73–85` · **Skupina:** [`main.@group:2`](#symbol-8187909f94e6a958) · **Původní název:** `nesmysl ze serveru → dnešní chování`

**Příprava:** [`CgmSourcePreference.fromJson`](../mobile/priority-cgm.md#symbol-1a496187a05fa358) pro 6 vstupů: `null`, text, prázdná mapa, `prefer` bez zdroje, `prefer` s neexistujícím zdrojem a neznámý režim.

**Požadovaný assert contract:** U každého vstupu je [`isLatest`](../mobile/priority-cgm.md#symbol-d94c02802d46da76) `true`.

**Meze:** Hodnota `preferredId` se nekontroluje. Vazba: bez CALC karty (parsování a výchozí stav preference zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-cc5219a5922c0821"></a>
#### 6. Platná preference projde a serializuje se zpět

**ID:** `SYMBOL-cc5219a5922c0821` · **Volání:** ř. 88 · **Callback:** `88–96` · **Zmrazený rozsah (historie):** `87–95` · **Skupina:** [`main.@group:2`](#symbol-8187909f94e6a958) · **Původní název:** `platná preference projde a serializuje se zpět`

**Příprava:** `fromJson` s mapou `mode: prefer` a `preferred: dexcom_share`.

**Požadovaný assert contract:** `isLatest` je `false`, `preferredId == "dexcom_share"`, `preferredLabel == "Dexcom"` a [`toJson`](../mobile/priority-cgm.md#symbol-1ee16f571d906144) vrátí stejnou mapu.

**Meze:** Jen Dexcom. Vazba: bez CALC karty (parsování a výchozí stav preference zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-87b21594b33aee46"></a>
#### 7. Výchozí preference se serializuje jako latest

**ID:** `SYMBOL-87b21594b33aee46` · **Volání:** ř. 98 · **Callback:** `98–100` · **Zmrazený rozsah (historie):** `97–99` · **Skupina:** [`main.@group:2`](#symbol-8187909f94e6a958) · **Původní název:** `výchozí se serializuje jako latest`

**Příprava:** `CgmSourcePreference.defaults.toJson()`.

**Požadovaný assert contract:** Výsledek je mapa s jediným klíčem `mode` = `latest`.

**Meze:** Bez dalších klíčů. Vazba: bez CALC karty (parsování a výchozí stav preference zdroje; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-ffe76839238bf024"></a>
#### 8. Bez nastavení vyhrává nejnovější hodnota

**ID:** `SYMBOL-ffe76839238bf024` · **Volání:** ř. 104 · **Callback:** `104–112` · **Zmrazený rozsah (historie):** `103–111` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `BEZ NASTAVENÍ je chování TOTOŽNÉ s dnešním (nejnovější vyhrává)`

**Příprava:** `select` s Libre 9,0 (teď) a Dexcom 5,0 (3 min), bez preference.

**Požadovaný assert contract:** Vybraný zdroj `libre_linkup`, hodnota 9,0, `fellBack` `false`.

**Meze:** Shodu s dřívějším chováním z názvu test dokládá jen touto jednou situací. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-158c4d80ef3a1453"></a>
#### 9. Opačně také vyhrává nejnovější

**ID:** `SYMBOL-158c4d80ef3a1453` · **Volání:** ř. 114 · **Callback:** `114–120` · **Zmrazený rozsah (historie):** `113–119` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `opačně taky — vyhrává prostě to nejnovější`

**Příprava:** Libre 9,0 (4 min), Dexcom 5,0 (teď), bez preference.

**Požadovaný assert contract:** Vybraný zdroj `dexcom_share`.

**Meze:** Hodnota se nekontroluje. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-6935c1077acb492a"></a>
#### 10. Preferovaný zdroj vyhraje i se starší hodnotou

**ID:** `SYMBOL-6935c1077acb492a` · **Volání:** ř. 122 · **Callback:** `122–133` · **Zmrazený rozsah (historie):** `121–132` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `PREFEROVANÝ zdroj vyhraje i se STARŠÍ hodnotou`

**Příprava:** Libre 9,0 (teď), Dexcom 5,0 (4 min), `preferDexcom`.

**Požadovaný assert contract:** Zdroj `dexcom_share`, hodnota 5,0, `fellBack` `false`.

**Meze:** Frekvenci měření zdrojů uvádí jen komentář. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d676ae9ecb968bdf"></a>
#### 11. Preferovaný zdroj na hraně 15 min ještě vyhrává

**ID:** `SYMBOL-d676ae9ecb968bdf` · **Volání:** ř. 135 · **Callback:** `135–142` · **Zmrazený rozsah (historie):** `134–141` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `preferovaný zdroj na hraně čerstvosti (15 min) ještě vyhrává`

**Příprava:** Libre 9,0 (teď), Dexcom 5,0 (15 min), `preferDexcom`.

**Požadovaný assert contract:** Zdroj `dexcom_share`.

**Meze:** Hranice čerstvosti je v testu jen jako stáří 15 min; hodnota produkční konstanty se nečte ani nehodnotí. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-b8725c067d244900"></a>
#### 12. Výpadek preferovaného zdroje vede k druhému zdroji

**ID:** `SYMBOL-b8725c067d244900` · **Volání:** ř. 144 · **Callback:** `144–153` · **Zmrazený rozsah (historie):** `143–152` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `VÝPADEK preferovaného → sáhne se na druhý zdroj`

**Příprava:** Libre 9,0 (1 min), Dexcom 5,0 (40 min), `preferDexcom`.

**Požadovaný assert contract:** Zdroj `libre_linkup`, `fellBack` `true`, `fellBackFromLabel == "Dexcom"`.

**Meze:** Hodnota se nekontroluje. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-8f70f5c43b51b334"></a>
#### 13. Preferovaný zdroj vůbec neměří: náhrada, ne prázdno

**ID:** `SYMBOL-8f70f5c43b51b334` · **Volání:** ř. 155 · **Callback:** `155–163` · **Zmrazený rozsah (historie):** `154–162` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `preferovaný zdroj vůbec neměří → fallback, ne prázdno`

**Příprava:** Jen Libre 9,0 (teď), `preferDexcom`.

**Požadovaný assert contract:** Hodnota 9,0 a `fellBack` `true`.

**Meze:** Zdroj se nekontroluje. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-38187fdf1fcd3a1d"></a>
#### 14. Kalibrace ani ruční zadání nepřebijí CGM

**ID:** `SYMBOL-38187fdf1fcd3a1d` · **Volání:** ř. 165 · **Callback:** `165–176` · **Zmrazený rozsah (historie):** `164–175` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `kalibrace ani ruční zadání nepřebijou CGM`

**Příprava:** Kalibrační bod Libre 9,0 (teď) a ruční `CgmRowLike` 3,0 (zdroj `manual`, teď), bez jiného bodu.

**Požadovaný assert contract:** `chosen` je `null`.

**Meze:** Kalibrace vedle platného bodu téhož zdroje je v dalším případu. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d6b4df3b16f6edcd"></a>
#### 15. Kalibrace nepřebije platné čtení téhož zdroje

**ID:** `SYMBOL-d6b4df3b16f6edcd` · **Volání:** ř. 178 · **Callback:** `178–184` · **Zmrazený rozsah (historie):** `177–183` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `kalibrace nepřebije platné CGM čtení téhož zdroje`

**Příprava:** Kalibrační Libre 3,0 (teď) a Libre 9,0 (2 min).

**Požadovaný assert contract:** Hodnota 9,0.

**Meze:** Jen Libre. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-591b7314ec02db1f"></a>
#### 16. Bez dat je výsledek prázdný

**ID:** `SYMBOL-591b7314ec02db1f` · **Volání:** ř. 186 · **Callback:** `186–190` · **Zmrazený rozsah (historie):** `185–189` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `bez dat je výsledek prázdný, ne výjimka`

**Příprava:** `select` s prázdným seznamem.

**Požadovaný assert contract:** `chosen` i `value` jsou `null`; volání nevyhodí výjimku.

**Meze:** Bez preference. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-09f90f78e64d2f85"></a>
#### 17. Hodnota po zdrojích se hlásí i pro nevybraný zdroj

**ID:** `SYMBOL-09f90f78e64d2f85` · **Volání:** ř. 192 · **Callback:** `192–199` · **Zmrazený rozsah (historie):** `191–198` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `per-source se hlásí i pro nevybraný zdroj (duální readout)`

**Příprava:** Libre 9,0 (teď), Dexcom 5,0 (2 min).

**Požadovaný assert contract:** ID zdrojů v `perSource` obsahují `libre_linkup` i `dexcom_share`.

**Meze:** Hodnoty položek se nekontrolují. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-45a70069e7376acb"></a>
#### 18. Pořadí po zdrojích nezávisí na pořadí vstupu

**ID:** `SYMBOL-45a70069e7376acb` · **Volání:** ř. 201 · **Callback:** `201–206` · **Zmrazený rozsah (historie):** `200–205` · **Skupina:** [`main.@group:3`](#symbol-68940ea5f5d2fca3) · **Původní název:** `pořadí per-source je stabilní (registr), ne dle času`

**Příprava:** Dva výběry se stejnými body Libre 9,0 a Dexcom 5,0 (oba teď) v opačném pořadí vstupu.

**Požadovaný assert contract:** Seznamy ID zdrojů v `perSource` jsou shodné.

**Meze:** Že pořadí určuje registr a ne čas, test nedokládá: oba body mají stejný čas a ověřuje se jen nezávislost na pořadí vstupu. Vazba: bez CALC karty (výběr zobrazené hodnoty a registr zdrojů; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-09b4935ff2abbd6b"></a>
#### 19. Prioritní čerstvý Dexcom 5,0 a Libre 3,2: alarm podle Dexcomu

**ID:** `SYMBOL-09b4935ff2abbd6b` · **Volání:** ř. 210 · **Callback:** `212–234` · **Zmrazený rozsah (historie):** `211–233` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `K2-1/K3-1 VĚDOMÝ DŮSLEDEK: prioritní Dexcom 5,0 (čerstvý) + Libre 3,2 ⇒ alarm podle Dexcomu`

**Příprava:** Body Libre 3,2 (teď) a Dexcom 5,0 (1 min), `preferDexcom`; `select` a `selectForAlarm` nad stejnými body.

**Požadovaný assert contract:** Zobrazená hodnota 5,0; zdroj alarmu `dexcom_share`, nejnovější hodnota 5,0; hodnoty řady alarmu neobsahují 3,2; `fellBack` `false`.

**Meze:** Vědomý důsledek K2-1 / K3-1 (hypo z neprioritního senzoru alarm neřídí) popisuje komentář; prahy se nehodnotí a alarm se nespouští. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-094eda2e121325c7"></a>
#### 20. Prioritní Libre 6,0: alarm podle Libre, ne podle Dexcomu 3,1

**ID:** `SYMBOL-094eda2e121325c7` · **Volání:** ř. 236 · **Callback:** `237–246` · **Zmrazený rozsah (historie):** `236–245` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `a naopak — prioritní Libre 6,0 ⇒ alarm podle Libre, ne Dexcom 3,1`

**Příprava:** Libre 6,0 (teď), Dexcom 3,1 (2 min), `preferLibre`; jen `selectForAlarm`.

**Požadovaný assert contract:** Zdroj `libre_linkup`, nejnovější hodnota 6,0.

**Meze:** Řada ani `fellBack` se nekontrolují. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-bef0bbb8fe6d60d8"></a>
#### 21. Prioritní mlčí přes 15 min: alarm podle druhého senzoru

**ID:** `SYMBOL-bef0bbb8fe6d60d8` · **Volání:** ř. 248 · **Callback:** `248–258` · **Zmrazený rozsah (historie):** `247–257` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `K3-1: prioritní mlčí > 15 min ⇒ alarm podle druhého senzoru`

**Příprava:** Libre 3,2 (1 min), Dexcom 5,0 (16 min), `preferDexcom`.

**Požadovaný assert contract:** Zdroj `libre_linkup`, nejnovější hodnota 3,2, `fellBack` `true`, `fellBackFromLabel == "Dexcom"`.

**Meze:** Hranici test zkouší jen stářím 16 min. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-f8a64a7ee29c5332"></a>
#### 22. Data jen z jednoho senzoru: alarm podle něj

**ID:** `SYMBOL-f8a64a7ee29c5332` · **Volání:** ř. 260 · **Callback:** `260–268` · **Zmrazený rozsah (historie):** `259–267` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `data jen z jednoho senzoru ⇒ ten jeden, bez ohledu na prioritu`

**Příprava:** Jen Libre 3,2 (teď), `preferDexcom`.

**Požadovaný assert contract:** Zdroj `libre_linkup`, nejnovější hodnota 3,2.

**Meze:** Jen Libre. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-0f8c4ee869f27893"></a>
#### 23. Výběr pro alarm se shoduje s výběrem obrazovky

**ID:** `SYMBOL-0f8c4ee869f27893` · **Volání:** ř. 270 · **Callback:** `271–296` · **Zmrazený rozsah (historie):** `270–295` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `výběr pro alarm == výběr obrazovky (jedno pravidlo, žádná kopie)`

**Příprava:** 4 sady bodů × 3 preference (`defaults`, `preferDexcom`, `preferLibre`); u každé kombinace `select` a `selectForAlarm`.

**Požadovaný assert contract:** U každé kombinace se zdroj alarmu rovná zdroji vybranému pro obrazovku a nejnovější hodnota alarmu vybrané hodnotě.

**Meze:** Shoda se kontroluje jen pro tyto kombinace; tvrzení „jedno pravidlo, žádná kopie“ z názvu test nedokládá čtením kódu. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-3418696fa936a9dc"></a>
#### 24. Řada pro trend je z jednoho zdroje, od nejnovějšího a bez duplicit

**ID:** `SYMBOL-3418696fa936a9dc` · **Volání:** ř. 298 · **Callback:** `299–312` · **Zmrazený rozsah (historie):** `298–311` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `řada pro trend je z JEDNOHO zdroje, od nejnovějšího, bez duplicit`

**Příprava:** Libre 5,0 (2 min), Dexcom 4,0 (3 min), dvakrát Libre 5,2 (1 min; komentář: tentýž bod z LLU i ze serveru) a kalibrační Libre 4,0 (teď); bez preference.

**Požadovaný assert contract:** Zdroj `libre_linkup`; hodnoty řady jsou přesně `[5.2, 5.0]`.

**Meze:** Podle čeho se duplicita pozná, test nepíše; ověřuje jen výslednou řadu. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-b8d59c33d01b1574"></a>
#### 25. Bez zdroje z registru alarm dostane původní řadu

**ID:** `SYMBOL-b8d59c33d01b1574` · **Volání:** ř. 314 · **Callback:** `314–329` · **Zmrazený rozsah (historie):** `313–328` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `bez CGM zdroje z registru ⇒ legacy řada (nic se neztiší)`

**Příprava:** Jediný bod se zdrojem `server` 3,0 (1 min), bez preference.

**Požadovaný assert contract:** `sourceId` je `null`, nejnovější hodnota 3,0 a [`drivesAlarm`](../mobile/priority-cgm.md#symbol-48d985621fd7b913) pro `libre_linkup` vrací `true` (důvod aserce: fail-open).

**Meze:** Jen jeden neznámý zdroj. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-6e39d0a18f85619f"></a>
#### 26. Řízení alarmu: jen vybraný zdroj

**ID:** `SYMBOL-6e39d0a18f85619f` · **Volání:** ř. 331 · **Callback:** `331–339` · **Zmrazený rozsah (historie):** `330–338` · **Skupina:** [`main.@group:4`](#symbol-1184ad50c086b7b0) · **Původní název:** `drivesAlarm: jen vybraný zdroj řídí alarm (pro pollery V1-B)`

**Příprava:** Libre 3,2 (teď), Dexcom 5,0 (1 min), `preferDexcom`.

**Požadovaný assert contract:** `drivesAlarm("dexcom_share")` je `true`, `drivesAlarm("libre_linkup")` je `false`.

**Meze:** Pollery V1-B z názvu se netestují. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-550466bc2f49f9e9"></a>
#### 27. Bez priority s dvěma čerstvými senzory řídí alarm oba

**ID:** `SYMBOL-550466bc2f49f9e9` · **Volání:** ř. 345 · **Callback:** `345–363` · **Zmrazený rozsah (historie):** `344–362` · **Skupina:** [`main.@group:5`](#symbol-bf04070149456b3d) · **Původní název:** `⭐ Libre 5,0 (1 min) + Dexcom 3,2 (4 min) ⇒ oba řídí alarm`

**Příprava:** Libre 5,0 (1 min), Dexcom 3,2 (4 min), bez preference.

**Požadovaný assert contract:** Zdroj výběru `libre_linkup`; [`evaluatesAll`](../mobile/priority-cgm.md#symbol-a2cba03014d04cb4) je `true`; `drivesAlarm` je `true` pro oba zdroje; [`seriesFor`](../mobile/priority-cgm.md#symbol-dfe71c18bc7419d2) vrací pro Dexcom `[3.2]` a pro Libre `[5.0]`; nejnovější hodnoty [`alarmTargets`](../mobile/priority-cgm.md#symbol-5711f25b953d1bed) jsou `[5.0, 3.2]` (důvod aserce: od nejvyšší k nejnižší).

**Meze:** Alarm se nespouští; důvod aserce o dřívějším propadnutí hypo je historický. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-5e0361b630fca177"></a>
#### 28. Jen jeden čerstvý senzor (Dexcom 16 min): jen Libre

**ID:** `SYMBOL-5e0361b630fca177` · **Volání:** ř. 365 · **Callback:** `365–373` · **Zmrazený rozsah (historie):** `364–372` · **Skupina:** [`main.@group:5`](#symbol-bf04070149456b3d) · **Původní název:** `jen jeden čerstvý (Dexcom 16 min) ⇒ jen Libre (DK2 bod 3)`

**Příprava:** Libre 5,0 (1 min), Dexcom 3,2 (16 min), bez preference.

**Požadovaný assert contract:** `evaluatesAll` je `false`, `drivesAlarm("dexcom_share")` je `false` a jediný cíl alarmu je `libre_linkup`.

**Meze:** Hranici test zkouší jen stářím 16 min. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-6e5c28d6dc602206"></a>
#### 29. S nastavenou prioritou beze změny

**ID:** `SYMBOL-6e5c28d6dc602206` · **Volání:** ř. 375 · **Callback:** `375–385` · **Zmrazený rozsah (historie):** `374–384` · **Skupina:** [`main.@group:5`](#symbol-bf04070149456b3d) · **Původní název:** `s NASTAVENOU prioritou beze změny (K2-1 / DK2)`

**Příprava:** Libre 3,2 (teď), Dexcom 5,5 (1 min), `preferDexcom`.

**Požadovaný assert contract:** `evaluatesAll` je `false`, `drivesAlarm("libre_linkup")` je `false` a `seriesFor("libre_linkup")` vrací řadu vybraného zdroje `[5.5]` (důvod aserce: mimo režim „oba“).

**Meze:** Jen preference Dexcomu. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-ce0bcd223f1044e3"></a>
#### 30. Bod z budoucnosti se do režimu „oba“ nedostane

**ID:** `SYMBOL-ce0bcd223f1044e3` · **Volání:** ř. 387 · **Callback:** `387–394` · **Zmrazený rozsah (historie):** `386–393` · **Skupina:** [`main.@group:5`](#symbol-bf04070149456b3d) · **Původní název:** `⭐ N1 zůstává: bod „z budoucnosti" se do režimu „oba" nedostane`

**Příprava:** Libre 5,0 (1 min) a Dexcom 3,2 s časem 60 min v budoucnosti, bez preference.

**Požadovaný assert contract:** `evaluatesAll` je `false` a `drivesAlarm("dexcom_share")` je `false`.

**Meze:** Jen jeden bod z budoucnosti. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-8c6d09189f31b704"></a>
#### 31. Dva čerstvé zdroje a nenastavená priorita: zeptat se

**ID:** `SYMBOL-8c6d09189f31b704` · **Volání:** ř. 400 · **Callback:** `400–409` · **Zmrazený rozsah (historie):** `399–408` · **Skupina:** [`main.@group:6`](#symbol-30ccb1c4d84a9733) · **Původní název:** `dva čerstvé + priorita nenastavená ⇒ zeptat se`

**Příprava:** [`CgmPriorityPrompt.decide`](../mobile/priority-cgm.md#symbol-138ae63eed964b56) s `defaults`, ID `oba` a `now`.

**Požadovaný assert contract:** Výsledek je `CgmPriorityPromptMode.ask` ([`CgmPriorityPromptMode`](../mobile/priority-cgm.md#symbol-448a9f284ab5ad7f)).

**Meze:** Zobrazení výzvy se netestuje. Vazba: bez CALC karty (výzva k volbě hlavního senzoru; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-dea1fe90cdb8c642"></a>
#### 32. Nastavená priorita: výzva se nezobrazí

**ID:** `SYMBOL-dea1fe90cdb8c642` · **Volání:** ř. 411 · **Callback:** `411–420` · **Zmrazený rozsah (historie):** `410–419` · **Skupina:** [`main.@group:6`](#symbol-30ccb1c4d84a9733) · **Původní název:** `priorita nastavená ⇒ nic`

**Příprava:** `decide` s `preferDexcom` a ID `oba`.

**Požadovaný assert contract:** Výsledek je `CgmPriorityPromptMode.hidden`.

**Meze:** Jen preference Dexcomu. Vazba: bez CALC karty (výzva k volbě hlavního senzoru; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d05c1a5ac67e5ca5"></a>
#### 33. Jeden čerstvý, neznámý zdroj, duplicita nebo nic: výzva se nezobrazí

**ID:** `SYMBOL-d05c1a5ac67e5ca5` · **Volání:** ř. 422 · **Callback:** `422–439` · **Zmrazený rozsah (historie):** `421–438` · **Skupina:** [`main.@group:6`](#symbol-30ccb1c4d84a9733) · **Původní název:** `jen jeden čerstvý / neznámé zdroje / duplicita ⇒ nic`

**Příprava:** `decide` s `defaults` pro 4 seznamy ID: jen Libre, dvakrát Libre, Libre a `mock`, prázdný seznam.

**Požadovaný assert contract:** U každého seznamu `hidden`.

**Meze:** Jen tyto seznamy. Vazba: bez CALC karty (výzva k volbě hlavního senzoru; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-44a191712fedd0a5"></a>
#### 34. „Později“: 24 h jen řádek, potom znovu otázka

**ID:** `SYMBOL-44a191712fedd0a5` · **Volání:** ř. 441 · **Callback:** `441–462` · **Zmrazený rozsah (historie):** `440–461` · **Skupina:** [`main.@group:6`](#symbol-30ccb1c4d84a9733) · **Původní název:** `„Později" ⇒ 24 h jen řádek, potom znovu otázka`

**Příprava:** `snoozedUntil` = `now` + `CgmPriorityPrompt.snoozeFor`; `decide` v čase `now` + 23 h 59 min a `now` + 24 h.

**Požadovaný assert contract:** `snoozeFor` je 24 h; první volání vrátí `reminder`, druhé `ask`.

**Meze:** Uložení odkladu a zobrazení řádku se netestuje. Vazba: bez CALC karty (výzva k volbě hlavního senzoru; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-fa5ef3e5adf9d122"></a>
#### 35. Běžný rozdíl dvou CGM se nehlásí

**ID:** `SYMBOL-fa5ef3e5adf9d122` · **Volání:** ř. 469 · **Callback:** `469–474` · **Zmrazený rozsah (historie):** `468–473` · **Skupina:** [`main.@group:7`](#symbol-c6eedb2b9c6cc1a5) · **Původní název:** `BĚŽNÝ rozdíl dvou CGM NEhlásí (jinak se hláška znecitliví)`

**Příprava:** `detect` pro Libre 7,0 (teď) a Dexcom 7,0 + rozdíl (1 min) pro 5 rozdílů 0,2; 0,6; 1,0; 1,4 a 1,6 mmol/l.

**Požadovaný assert contract:** U každého rozdílu je výsledek `null`.

**Meze:** Hranice rozporu stránka nehodnotí; zdůvodnění (znecitlivění hlášky) je v názvu. Vazba: bez CALC karty (hlášení rozporu mezi zdroji; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-c99117b1d8a05b88"></a>
#### 36. Libre 3,2 proti Dexcomu 5,0 se hlásí

**ID:** `SYMBOL-c99117b1d8a05b88` · **Volání:** ř. 476 · **Callback:** `476–484` · **Zmrazený rozsah (historie):** `475–483` · **Skupina:** [`main.@group:7`](#symbol-c6eedb2b9c6cc1a5) · **Původní název:** `Libre 3,2 vs Dexcom 5,0 (příklad ze zadání) SE hlásí`

**Příprava:** `detect` pro Libre 3,2 (teď) a Dexcom 5,0 (1 min).

**Požadovaný assert contract:** Rozpor existuje; nižší má štítek `Libre` a hodnotu 3,2, vyšší `Dexcom` a 5,0; `delta` je 1,8.

**Meze:** Jen jedna dvojice. Vazba: bez CALC karty (hlášení rozporu mezi zdroji; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-2c8c698cb0b22cc0"></a>
#### 37. Při vysokých hodnotách rozhoduje relativní práh

**ID:** `SYMBOL-2c8c698cb0b22cc0` · **Volání:** ř. 486 · **Callback:** `486–492` · **Zmrazený rozsah (historie):** `485–491` · **Skupina:** [`main.@group:7`](#symbol-c6eedb2b9c6cc1a5) · **Původní název:** `při vysokých hodnotách rozhoduje relativní práh`

**Příprava:** Libre 16,0 proti Dexcomu 18,2 a Libre 16,0 proti Dexcomu 20,0 (Dexcom 1 min).

**Požadovaný assert contract:** První dvojice dá `null`, druhá rozpor.

**Meze:** Podle komentáře je první rozdíl 2,2 mmol/l nad podlahou 1,7, ale jen 13,75 %, a druhý 25 %; prahy z produkce test nečte a stránka je nehodnotí. Vazba: bez CALC karty (hlášení rozporu mezi zdroji; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-4cab1eebc23599d8"></a>
#### 38. Měření daleko od sebe v čase nejsou rozpor

**ID:** `SYMBOL-4cab1eebc23599d8` · **Volání:** ř. 494 · **Callback:** `494–496` · **Zmrazený rozsah (historie):** `493–495` · **Skupina:** [`main.@group:7`](#symbol-c6eedb2b9c6cc1a5) · **Původní název:** `měření daleko od sebe v čase NENÍ rozpor (glykémie se pohnula)`

**Příprava:** Libre 3,2 (teď), Dexcom 5,0 (12 min).

**Požadovaný assert contract:** Výsledek `null`.

**Meze:** Časové okno párování se zkouší jen hodnotou 12 min. Vazba: bez CALC karty (hlášení rozporu mezi zdroji; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-c7ff6df126bcbc6f"></a>
#### 39. Zastaralý zdroj není rozpor

**ID:** `SYMBOL-c7ff6df126bcbc6f` · **Volání:** ř. 498 · **Callback:** `498–500` · **Zmrazený rozsah (historie):** `497–499` · **Skupina:** [`main.@group:7`](#symbol-c6eedb2b9c6cc1a5) · **Původní název:** `zastaralý zdroj NENÍ rozpor (ten jen nechodí)`

**Příprava:** Libre 3,2 (teď), Dexcom 9,0 (40 min).

**Požadovaný assert contract:** Výsledek `null`.

**Meze:** Jen jedna dvojice. Vazba: bez CALC karty (hlášení rozporu mezi zdroji; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-ed39cb0d15e70801"></a>
#### 40. Jediný zdroj rozpor nehlásí

**ID:** `SYMBOL-ed39cb0d15e70801` · **Volání:** ř. 502 · **Callback:** `502–504` · **Zmrazený rozsah (historie):** `501–503` · **Skupina:** [`main.@group:7`](#symbol-c6eedb2b9c6cc1a5) · **Původní název:** `jediný zdroj nikdy nehlásí rozpor`

**Příprava:** Libre 3,2 (teď) a Libre 9,0 (1 min).

**Požadovaný assert contract:** Výsledek `null`.

**Meze:** Název „nikdy“ je širší než jedna dvojice bodů. Vazba: bez CALC karty (hlášení rozporu mezi zdroji; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="symbol-27bacebe0b1c230e"></a>
#### `libre`

**ID:** `SYMBOL-27bacebe0b1c230e` · **Umístění:** `18–24` · **Role:** pomocná definice

Vrátí [`CgmRowLike`](../mobile/priority-cgm.md#symbol-e94c9bd1b168a743) se zdrojem `libre_api`, hodnotou v mmol/l, časem `now` minus `minutesAgo` minut (výchozí 0) a příznakem kalibrace (výchozí `false`). Podle výskytu jména ve zdroji ho používá 27 z 40 případů modulu (č. 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 19, 20, 21, 22, 23, 24, 26, 27, 28, 29, 30, 35, 36, 37, 38, 39, 40).

<a id="symbol-4107168c6d9e90bd"></a>
#### `dexcom`

**ID:** `SYMBOL-4107168c6d9e90bd` · **Umístění:** `26–30` · **Role:** pomocná definice

Vrátí `CgmRowLike` se zdrojem `dexcom_share`, hodnotou v mmol/l a časem `now` minus `minutesAgo` minut (výchozí 0), bez parametru kalibrace. Podle výskytu jména ve zdroji ho používá 22 z 40 případů modulu (č. 8, 9, 10, 11, 12, 17, 18, 19, 20, 21, 23, 24, 26, 27, 28, 29, 30, 35, 36, 37, 38, 39).

<a id="symbol-1b1218744c7df615"></a>
#### `main`

**ID:** `SYMBOL-1b1218744c7df615` · **Umístění:** `41–506` · **Zmrazený rozsah (historie):** `41–505` · **Role:** registrační kořen

Lokální `void main()` se sedmi skupinami; bez `setUp` a bez inicializace bindingu. Volajícím je testovací framework.

<a id="symbol-9834c4780af35d61"></a>
#### `main.@group:1`

**ID:** `SYMBOL-9834c4780af35d61` · **Volání:** ř. 42 · **Umístění:** `42–71` · **Zmrazený rozsah (historie):** `42–70` · **Role:** registrační kořen

Skupina „registr zdrojů“ se čtyřmi případy.

<a id="symbol-8187909f94e6a958"></a>
#### `main.@group:2`

**ID:** `SYMBOL-8187909f94e6a958` · **Volání:** ř. 73 · **Umístění:** `73–101` · **Zmrazený rozsah (historie):** `72–100` · **Role:** registrační kořen

Skupina „preference — parsování je fail-safe“ se třemi případy.

<a id="symbol-68940ea5f5d2fca3"></a>
#### `main.@group:3`

**ID:** `SYMBOL-68940ea5f5d2fca3` · **Volání:** ř. 103 · **Umístění:** `103–207` · **Zmrazený rozsah (historie):** `102–206` · **Role:** registrační kořen

Skupina „výběr hodnoty“ s jedenácti případy.

<a id="symbol-1184ad50c086b7b0"></a>
#### `main.@group:4`

**ID:** `SYMBOL-1184ad50c086b7b0` · **Volání:** ř. 209 · **Umístění:** `209–340` · **Zmrazený rozsah (historie):** `208–339` · **Role:** registrační kořen

Skupina „K2-1: ALARMY berou PRIORITNÍ senzor (selectForAlarm)“ s osmi případy.

<a id="symbol-bf04070149456b3d"></a>
#### `main.@group:5`

**ID:** `SYMBOL-bf04070149456b3d` · **Volání:** ř. 344 · **Umístění:** `344–395` · **Zmrazený rozsah (historie):** `343–394` · **Role:** registrační kořen

Skupina „O1 → c: priorita nenastavená + dva čerstvé senzory“ se čtyřmi případy. Komentář (ř. 342–343) uvádí rozhodnutí majitele z 25. 9. 2026.

<a id="symbol-30ccb1c4d84a9733"></a>
#### `main.@group:6`

**ID:** `SYMBOL-30ccb1c4d84a9733` · **Volání:** ř. 397 · **Umístění:** `397–463` · **Zmrazený rozsah (historie):** `396–462` · **Role:** registrační kořen

Skupina výzvy „který senzor je hlavní?“ se čtyřmi případy a konstantou `oba` (`libre_linkup`, `dexcom_share`).

<a id="symbol-c6eedb2b9c6cc1a5"></a>
#### `main.@group:7`

**ID:** `SYMBOL-c6eedb2b9c6cc1a5` · **Volání:** ř. 465 · **Umístění:** `465–505` · **Zmrazený rozsah (historie):** `464–504` · **Role:** registrační kořen

Skupina „rozpor mezi zdroji“ s lokálním helperem `detect` a šesti případy.

<a id="symbol-784b1f555607502b"></a>
#### `main.@group:7.detect`

**ID:** `SYMBOL-784b1f555607502b` · **Umístění:** `466–467` · **Zmrazený rozsah (historie):** `465–466` · **Role:** pomocná definice · **Vlastník:** [`main.@group:7`](#symbol-c6eedb2b9c6cc1a5)

Lokální helper skupiny 7: zavolá `select` nad zadanými body bez preference s časem `now` a vrátí jeho `discrepancy` ([`CgmDiscrepancy`](../mobile/priority-cgm.md#symbol-ade6b50c5ad1a3a0) nebo `null`). Podle výskytu jména ve zdroji ho používá 6 z 40 případů modulu (č. 35, 36, 37, 38, 39, 40).

## Modul 5: `cgm_z1_relogin_behem_pripojeni_2026_10_01_test.dart`

**Zdroj:** `mobile/test/core/services/cgm_z1_relogin_behem_pripojeni_2026_10_01_test.dart`

Mobilní modul (Z-1, rozhodnutí majitele 1. 10. 2026) hlídá, že automatický opakovaný login, který začne až během připojování jiného účtu CGM, nevrátí relaci na starý účet. Podle hlavičky po opravě čítač „připojení běží“ re-login během připojení vynechá a neúspěšné ani dvě souběžná připojení legitimní re-login nevyřadí (čítač se snižuje ve `finally`; produkční kód se zde nečetl). Testuje Dexcom Share ([`DexcomShareService.login`](../mobile/dexcom-share-sluzba.md#symbol-1c6058eb16e49682), [`DexcomShareService.connect`](../mobile/dexcom-share-sluzba.md#symbol-b912df102b80f70a), [`debugPollOnce`](../mobile/dexcom-share-sluzba.md#symbol-6252a00c40324b57), [`stopPolling`](../mobile/dexcom-share-sluzba.md#symbol-f5e45328d3acf160), [`DexcomShareService.isLoggedIn`](../mobile/dexcom-share-sluzba.md#symbol-b3a69e82ff12da15)) a LibreLinkUp ([`connectWithResult`](../mobile/librelinkup-sluzba.md#symbol-3bf29df9ecb4b673), [`debugPollOnce`](../mobile/librelinkup-sluzba.md#symbol-8c0058ec4fafc10b), [`stopPolling`](../mobile/librelinkup-sluzba.md#symbol-a6bf0271cbeaf4c2)). HTTP nahrazuje `_Http` s držením první odpovědi na danou cestu (komentář: zkopírováno z testu B8 změny účtu), cloud nahrazují `_DexcomNaOko` a `_AbbottNaOko`, lokální DB `_FakeDao` (rozhraní [`GlucoseReadingDao`](../mobile/glykemie-dao.md#symbol-6dbc882f192db601)) a záznamník alarmu `_zaznam`. Testovací Account ID, hesla, e-maily, tokeny a ID session se na stránce neopisují. Podle hlavičky proti kódu před opravou padají Z1-D a Z1-L; ostatní případy jsou pojistky.

### Dohledatelné test cases

<a id="symbol-8db67203e83ee73d"></a>
#### 1. Z1-D: re-login A začne během připojení B a doběhne po něm; do DB a alarmu jen glykémie B

**ID:** `SYMBOL-8db67203e83ee73d` · **Volání:** ř. 299 · **Callback:** `301–343` · **Skupina:** [`main.@group:1`](#symbol-a4e64b704908a341) · **Původní název:** `Z1-D ⭐ re-login A začne AŽ BĚHEM connect(B) a doběhne po B ⇒ do DB, streamu i alarmu jen glykémie B`

**Příprava:** Dexcom na oko, `_Http`, `_FakeDao` a záznamník alarmu; [`DexcomShareService.login`](../mobile/dexcom-share-sluzba.md#symbol-1c6058eb16e49682) A (aserce `true`). Držení přihlášení; [`DexcomShareService.connect`](../mobile/dexcom-share-sluzba.md#symbol-b912df102b80f70a) B a čekání na odeslání. Potom vyprší první session A, druhé držení přihlášení, tik [`debugPollOnce`](../mobile/dexcom-share-sluzba.md#symbol-6252a00c40324b57) a čekání přes `_prihlaseniNeboKonec`. Puštění B (aserce: `connect` vrátí `true`), puštění A, dokončení tiku, další tik a [`stopPolling`](../mobile/dexcom-share-sluzba.md#symbol-f5e45328d3acf160).

**Požadovaný assert contract:** Přihlášení jsou přesně `["A", "B"]`; hodnoty v DB nejsou prázdné a všechny jsou ≈ `_hodnotaB` (tolerance 1e-9); záznamník alarmu neobsahuje hodnotu ≈ `_hodnotaA`; poslední čtení nese session účtu B; služba je přihlášená.

**Meze:** Název zmiňuje i stream; ten se nekontroluje. Stav před opravou („SPADNE“) uvádí jen komentář. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-e91478b09a74aad0"></a>
#### 2. Z1-D2: neúspěšné připojení B nezablokuje re-login starého účtu

**ID:** `SYMBOL-e91478b09a74aad0` · **Volání:** ř. 345 · **Callback:** `347–367` · **Skupina:** [`main.@group:1`](#symbol-a4e64b704908a341) · **Původní název:** `Z1-D2 🪤 NEúspěšné připojení B ⇒ re-login starého účtu funguje hned při dalším tiku (čítač se uvolnil)`

**Příprava:** Přihlášení A; cloud odmítá a `connect` B se špatným heslem vrátí `false` (aserce); odmítání vypnuto; vyprší první session A; jeden tik a `stopPolling`.

**Požadovaný assert contract:** Poslední přihlášení patří A; služba je přihlášená; DB obsahuje právě jednu hodnotu ≈ `_hodnotaA`.

**Meze:** Čítač „připojení běží“ z názvu test nevidí, jen jeho důsledek. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-944deb2632f3b2b7"></a>
#### 3. Z1-D3: dvě souběžná připojení nezablokují re-login

**ID:** `SYMBOL-944deb2632f3b2b7` · **Volání:** ř. 369 · **Callback:** `371–400` · **Skupina:** [`main.@group:1`](#symbol-a4e64b704908a341) · **Původní název:** `Z1-D3 🪤 dvě současná připojení ⇒ po doběhnutí obou se vypršelá session znovu přihlásí (čítač ⛔ nezůstane viset)`

**Příprava:** Bez úvodního přihlášení. Držení přihlášení; první `connect` B čeká; druhé `connect` B projde (aserce `true`); puštění; první vrátí `false` (aserce: předběhnuté připojení). Spočítá přihlášení B, označí první session B za vypršelou, provede tik a `stopPolling`.

**Požadovaný assert contract:** Počet přihlášení B je větší než před tikem; služba je přihlášená; poslední čtení nese session B.

**Meze:** Komentář (ř. 389–392) vysvětluje, proč aserce není „o jedno víc“: první tik pollera po `connect` běží souběžně a může se přihlásit také. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-528e04acfa22463e"></a>
#### 4. Z1-L: re-login A z uložených údajů během připojení B; token a hlavička patří B

**ID:** `SYMBOL-528e04acfa22463e` · **Volání:** ř. 405 · **Callback:** `407–437` · **Skupina:** [`main.@group:2`](#symbol-77b5b5aae69fbc44) · **Původní název:** `Z1-L ⭐ re-login A (údaje z úložiště) začne AŽ BĚHEM připojení B a doběhne po B ⇒ token, hlavičky i zrcadlo patří B`

**Příprava:** LibreLinkUp na oko s EU adresou; poskytovatel údajů vrací údaje A (komentář: aplikace ukládá údaje B až po připojení). Držení přihlášení; [`connectWithResult`](../mobile/librelinkup-sluzba.md#symbol-3bf29df9ecb4b673) B čeká; druhé držení; tik [`debugPollOnce`](../mobile/librelinkup-sluzba.md#symbol-8c0058ec4fafc10b) bez tokenu (tichý re-login) a čekání přes `_prihlaseniNeboKonec`. Puštění B (aserce `ok`), puštění A, dokončení tiku, [`stopPolling`](../mobile/librelinkup-sluzba.md#symbol-a6bf0271cbeaf4c2).

**Požadovaný assert contract:** Seznam přihlášení obsahuje jen e-mail B; hlavička `authorization` v Dio je testovací token B s předponou `Bearer`; token pro pozadí v prefs (`LibreLinkUpService.prefBgAuthToken`) je token B; služba je přihlášená.

**Meze:** Název zmiňuje zrcadlo a hlavičky; test kontroluje jednu hlavičku a token pro pozadí, ID pacienta ne. Stav před opravou uvádí jen komentář. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-471d39f893fbaa79"></a>
#### 5. Z1-L2: po neúspěšném připojení B se další tik přihlásí uloženými údaji hned

**ID:** `SYMBOL-471d39f893fbaa79` · **Volání:** ř. 439 · **Callback:** `441–455` · **Skupina:** [`main.@group:2`](#symbol-77b5b5aae69fbc44) · **Původní název:** `Z1-L2 🪤 NEúspěšné připojení B ⇒ další tik se přihlásí uloženými údaji hned (⛔ bez 10min odkladu)`

**Příprava:** Abbott odmítá B (`odmitnoutB`); `connectWithResult` B se špatným heslem vrátí `ok == false` (aserce); jeden tik a `stopPolling`.

**Požadovaný assert contract:** Přihlášení jsou v pořadí e-mail B, e-mail A; hlavička `authorization` je testovací token A s předponou `Bearer`; služba je přihlášená.

**Meze:** 10minutový odklad z názvu se nesimuluje časem; „hned“ znamená následující tik. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="symbol-6c9526be479107ba"></a>
#### `_Drzeni`

**ID:** `SYMBOL-6c9526be479107ba` · **Umístění:** `38–46` · **Role:** třída na oko

Dokumentační komentář: jedno „držení“ odpovědi. Pole `cesta`, příznak `zachyceno` (výchozí `false`) a dvě `Completer` `odeslano` a `pustit`. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používají ho helpery [`_Http`](#symbol-0521eb6b5735d500), [`_prihlaseniNeboKonec`](#symbol-9e872ad3baddcd71).

<a id="symbol-1c4849987bd23786"></a>
#### `_Drzeni.new`

**ID:** `SYMBOL-1c4849987bd23786` · **Umístění:** `40` · **Role:** člen třídy · **Vlastník:** [`_Drzeni`](#symbol-6c9526be479107ba)

Poziční `cesta`.

<a id="symbol-0521eb6b5735d500"></a>
#### `_Http`

**ID:** `SYMBOL-0521eb6b5735d500` · **Umístění:** `48–88` · **Role:** třída na oko

HTTP adaptér na oko (`HttpClientAdapter`; komentář: zkopírováno z testu B8 změny účtu). Dokumentační komentář: `drzet` podrží odpověď na první následující požadavek, jehož cesta obsahuje danou část, dokud ji test nepustí. Pole funkce `route` a soukromý seznam držení. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu; dále helper [`_dio`](#symbol-cb7950f7b99a8350).

<a id="symbol-6db1e3c093414ff9"></a>
#### `_Http.new`

**ID:** `SYMBOL-6db1e3c093414ff9` · **Umístění:** `51` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-0521eb6b5735d500)

Poziční `route`.

<a id="symbol-d5f7806b88ceedd3"></a>
#### `_Http.drzet`

**ID:** `SYMBOL-d5f7806b88ceedd3` · **Umístění:** `56–60` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-0521eb6b5735d500)

Vytvoří `_Drzeni` pro část cesty, přidá ho do seznamu a vrátí.

<a id="symbol-683b2f2c22d3888c"></a>
#### `_Http.fetch`

**ID:** `SYMBOL-683b2f2c22d3888c` · **Umístění:** `62–84` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-0521eb6b5735d500)

Projde držení: první dosud nezachycené, jehož část cesta obsahuje, označí, dokončí `odeslano` a počká na `pustit`. Potom vezme stav a tělo z `route` a vrátí `ResponseBody` s JSON (text těla beze změny, jinak `jsonEncode`). Požadavky nezapisuje.

<a id="symbol-dc0a79d6f61c877d"></a>
#### `_Http.close`

**ID:** `SYMBOL-dc0a79d6f61c877d` · **Umístění:** `86–87` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-0521eb6b5735d500)

Nedělá nic.

<a id="symbol-cb7950f7b99a8350"></a>
#### `_dio`

**ID:** `SYMBOL-cb7950f7b99a8350` · **Umístění:** `90–91` · **Role:** pomocná definice

Vrátí `Dio` s danou `baseUrl` a adaptérem `_Http`. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-9e872ad3baddcd71"></a>
#### `_prihlaseniNeboKonec`

**ID:** `SYMBOL-9e872ad3baddcd71` · **Umístění:** `93–95` · **Role:** pomocná definice

Dokumentační komentář: počká, až tik buď pošle přihlášení (zachytí ho držení), nebo doběhne. Vrátí `Future.any` nad `odeslano` držení a předaným tikem. Podle výskytu jména ve zdroji ho používá 2 z 5 případů modulu (č. 1, 4).

<a id="symbol-792d08a7d7b01b4b"></a>
#### `_row`

**ID:** `SYMBOL-792d08a7d7b01b4b` · **Umístění:** `99–112` · **Role:** pomocná definice

Komentář oddílu: lokální DB na oko. Vytvoří `GlucoseReadingRow` se zdrojem, hodnotou, časem a povinným `userId`, `localId` 0, lokálním UUID ze zdroje a milisekund, bez kalibrace a smazání, stavem `synced` a časy vytvoření i změny rovnými času měření. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používá ho helper [`_FakeDao`](#symbol-3b4e28feda5074d9).

<a id="symbol-3b4e28feda5074d9"></a>
#### `_FakeDao`

**ID:** `SYMBOL-3b4e28feda5074d9` · **Umístění:** `114–160` · **Role:** třída na oko

DAO glykémie na oko (`Fake` implementující [`GlucoseReadingDao`](../mobile/glykemie-dao.md#symbol-6dbc882f192db601)). Seznamy `rows` a `inserted`. Podle výskytu jména ve zdroji ho používá 3 z 5 případů modulu (č. 1, 2, 3).

<a id="symbol-7bd82aab94d21480"></a>
#### `_FakeDao.hodnoty`

**ID:** `SYMBOL-7bd82aab94d21480` · **Umístění:** `119–121` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-3b4e28feda5074d9)

Hodnoty vložených záznamů v pořadí vložení.

<a id="symbol-e6e9b17aa2d58d15"></a>
#### `_FakeDao.existsByTimestamp`

**ID:** `SYMBOL-e6e9b17aa2d58d15` · **Umístění:** `123–125` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-3b4e28feda5074d9)

Vrátí, zda některý řádek má týž okamžik.

<a id="symbol-a05c8f97b21fa4b2"></a>
#### `_FakeDao.existsByTimestampAndSource`

**ID:** `SYMBOL-a05c8f97b21fa4b2` · **Umístění:** `127–134` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-3b4e28feda5074d9)

Vrátí, zda některý řádek má týž okamžik a zdroj.

<a id="symbol-5993b6825ebdfe64"></a>
#### `_FakeDao.insertReading`

**ID:** `SYMBOL-5993b6825ebdfe64` · **Umístění:** `136–148` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-3b4e28feda5074d9)

Zapíše záznam do `inserted` a řádek přes `_row` (zdroj, hodnota, čas a `userId` ze záznamu) do `rows`; vrátí počet vložených.

<a id="symbol-589807b118904864"></a>
#### `_FakeDao.getRecentForArbitration`

**ID:** `SYMBOL-589807b118904864` · **Umístění:** `150–159` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-3b4e28feda5074d9)

Vrátí řádky ne starší než `lookback` (výchozí 45 min) vůči skutečným hodinám, seřazené od nejnovějšího, nejvýš `limit` (výchozí 200).

<a id="symbol-dff7d01111f86f3e"></a>
#### `_zaznam`

**ID:** `SYMBOL-dff7d01111f86f3e` · **Umístění:** `162–170` · **Role:** pomocná definice

Dokumentační komentář: záznamník alarmu (jen hodnoty). Vrátí closure typu `CgmAlarmSink`, která hodnotu přidá do předaného seznamu; trend, čas a zdroj ignoruje. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-5de82330821bc86b"></a>
#### `_ted`

**ID:** `SYMBOL-5de82330821bc86b` · **Umístění:** `172–175` · **Role:** pomocná definice

Dokumentační komentář: „teď“ zaokrouhlené na celé sekundy (dolů) ze skutečných hodin. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používá ho helper [`_DexcomNaOko`](#symbol-1745c5eefc2a4d62).

<a id="symbol-1745c5eefc2a4d62"></a>
#### `_DexcomNaOko`

**ID:** `SYMBOL-1745c5eefc2a4d62` · **Umístění:** `186–239` · **Role:** třída na oko

Dexcom Share na oko pro dva účty, session podle účtu. Body podle účtu, čítač přihlášení podle účtu, seznam `prihlaseni` (A/B v pořadí odpovědí), množina `vyprsele` session, seznam `cteniSession` a příznak `odmitnout`. Modulové konstanty `_hodnotaA` = 54/18 a `_hodnotaB` = 126/18 mmol/l (komentář: A 54 mg/dL, 3,0 — hypo; B 126 mg/dL, 7,0). Testovací Account ID se neopisují. Podle výskytu jména ve zdroji ho používá 3 z 5 případů modulu (č. 1, 2, 3).

<a id="symbol-1c78c8407bdef260"></a>
#### `_DexcomNaOko.new`

**ID:** `SYMBOL-1c78c8407bdef260` · **Umístění:** `187–193` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-1745c5eefc2a4d62)

Nastaví body: A 54 mg/dL 2 min a B 126 mg/dL 1 min před `_ted()`.

<a id="symbol-1f3cea7b5ea79384"></a>
#### `_DexcomNaOko.route`

**ID:** `SYMBOL-1f3cea7b5ea79384` · **Umístění:** `210–238` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-1745c5eefc2a4d62)

Přihlášení (`LoginPublisherAccountById`): podle Account ID v těle zapíše A nebo B; s `odmitnout` vrátí nulové ID, jinak novou session složenou z účtu a pořadí jeho přihlášení. Čtení (`ReadPublisherLatestGlucoseValues`): zapíše session z dotazu; chybějící nebo vypršelá dá 500 `SessionIdNotFound`, jinak 200 s jedním bodem účtu podle session. Jinak 404.

<a id="symbol-0ba88b50231a10a8"></a>
#### `_AbbottNaOko`

**ID:** `SYMBOL-0ba88b50231a10a8` · **Umístění:** `247–288` · **Role:** třída na oko

LibreLinkUp na oko pro dva účty. Seznam `prihlaseni` (e-maily v pořadí odpovědí) a příznak `odmitnoutB` (přihlášení B selže stavem 401). Testovací e-maily a tokeny se neopisují. Podle výskytu jména ve zdroji ho používá 2 z 5 případů modulu (č. 4, 5).

<a id="symbol-855297ef28d09780"></a>
#### `_AbbottNaOko.route`

**ID:** `SYMBOL-855297ef28d09780` · **Umístění:** `254–287` · **Role:** člen třídy · **Vlastník:** [`_AbbottNaOko`](#symbol-0ba88b50231a10a8)

Přihlášení (cesta končí `/llu/auth/login`): zapíše e-mail; účet B s `odmitnoutB` dostane 401, jinak 200 s tokenem a ID uživatele podle účtu. Ostatní cesty rozliší účet podle hlavičky `authorization`; `/llu/connections` vrátí jednoho pacienta účtu, jinak 404.

<a id="symbol-697d4fc491f0e236"></a>
#### `main`

**ID:** `SYMBOL-697d4fc491f0e236` · **Umístění:** `290–457` · **Role:** registrační kořen

Lokální `void main()`. Inicializuje `TestWidgetsFlutterBinding`, registruje `setUp` a skupiny Dexcom Share a LibreLinkUp. Volajícím je testovací framework.

<a id="symbol-f7959dd781baaf10"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-f7959dd781baaf10` · **Volání:** ř. 293 · **Umístění:** `293–295` · **Role:** registrační kořen

Lifecycle před případy modulu: prázdné počáteční hodnoty `SharedPreferences`.

<a id="symbol-a4e64b704908a341"></a>
#### `main.@group:1`

**ID:** `SYMBOL-a4e64b704908a341` · **Volání:** ř. 298 · **Umístění:** `298–401` · **Role:** registrační kořen

Skupina „Dexcom Share“ se třemi případy (Z1-D, Z1-D2, Z1-D3).

<a id="symbol-77b5b5aae69fbc44"></a>
#### `main.@group:2`

**ID:** `SYMBOL-77b5b5aae69fbc44` · **Volání:** ř. 404 · **Umístění:** `404–456` · **Role:** registrační kořen

Skupina „LibreLinkUp“ se dvěma případy (Z1-L, Z1-L2).

## Modul 6: `cooldown_trendu_neumlci_hypo_test.dart`

**Zdroj:** `mobile/test/core/services/cooldown_trendu_neumlci_hypo_test.dart`

Mobilní modul (rozhodnutí majitele 22. 9. 2026) hlídá 30minutový cooldown trendového upozornění jen u „stoupá“ (id 6) a to, že cooldown trendu neumlčí prahový (hypo) alarm ani rychlý pokles. Podle hlavičky byl cooldown nejdřív i u „klesá“ (id 7) a po měření dopadu tam byl zrušen; čísla měření uvádí jen komentář a stránka je nehodnotí. Testuje pomocníka [`BackgroundCgmService.trendAlarmCooldownElapsed`](../mobile/alarm-prah-a-opakovani.md#symbol-35408cf187f125a0) s klíčem [`trendCooldownKey`](../mobile/alarm-prah-a-opakovani.md#symbol-9b1dca8a2753185a), konstantu `BackgroundCgmService.trendAlarmCooldown` a vstupní bránu prahové cesty [`BackgroundCgmService.acceptAlarmReading`](../mobile/alarm-prah-a-opakovani.md#symbol-32d000b115f839be). Má dvě vrstvy: chování pomocníka (oddíly 1–3) a kotvu ve zdroji `lib/core/services/background_cgm_service.dart` (oddíl 4, čtení textu včetně úseku [`_fireThresholdAlarm`](../mobile/alarm-prah-a-opakovani.md#symbol-332391cd09934548); produkční soubor se v tomto balíku nečetl). Čas je pevný `t0` = 22. 9. 2026 3:00 UTC, `SharedPreferences` jsou v paměti. Žádný případ nezobrazuje notifikaci; alarmovou cestu stránka jen popisuje.

### Dohledatelné test cases

<a id="symbol-152c4df0b67c95b3"></a>
#### 1. První „klesá“ projde vždy

**ID:** `SYMBOL-152c4df0b67c95b3` · **Volání:** ř. 71 · **Callback:** `72–74` · **Skupina:** [`main.@group:1`](#symbol-b98b157b8eac5a6d) · **Původní název:** `⭐ první „klesá" cinkne vždycky (⛔ žádné ticho na začátku)`

**Příprava:** `brana("falling", Duration.zero)`.

**Požadovaný assert contract:** Vrátí `true`.

**Meze:** Pomocník se testuje s druhem `falling`, přestože ho podle komentáře oddílu větev „klesá“ (id 7) od 22. 9. 2026 nevolá; kdo ho volá, hlídá oddíl 4. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-faaf5603691b79bd"></a>
#### 2. Druhé „klesá“ uvnitř 30 min neprojde

**ID:** `SYMBOL-faaf5603691b79bd` · **Volání:** ř. 76 · **Callback:** `76–85` · **Skupina:** [`main.@group:1`](#symbol-b98b157b8eac5a6d) · **Původní název:** `⛔ druhé „klesá" uvnitř 30 min ⛔ NEPROJDE`

**Příprava:** První volání v čase 0, potom 5 volání v minutách 5, 10, 15, 25 a 29.

**Požadovaný assert contract:** První vrátí `true`, každé další `false`.

**Meze:** Jen druh `falling`. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-bf08dd259ac924a8"></a>
#### 3. Po 30 minutách upozornění znovu projde

**ID:** `SYMBOL-bf08dd259ac924a8` · **Volání:** ř. 87 · **Callback:** `87–109` · **Skupina:** [`main.@group:1`](#symbol-b98b157b8eac5a6d) · **Původní název:** `⭐⭐ PO 30 MINUTÁCH NOTIFIKACE ZASE PŘIJDE`

**Příprava:** Volání v čase 0, 29 min 59 s, 30 min, 35 min a 60 min.

**Požadovaný assert contract:** Výsledky v tomto pořadí: `true`, `false`, `true`, `false`, `true` (důvod aserce: razítko se po průchodu posune).

**Meze:** Hranici test zkouší s přesností na sekundu jen před 30. minutou. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-b0061d65576850d9"></a>
#### 4. „Klesá“ a „stoupá“ mají vlastní razítko

**ID:** `SYMBOL-b0061d65576850d9` · **Volání:** ř. 111 · **Callback:** `111–121` · **Skupina:** [`main.@group:1`](#symbol-b98b157b8eac5a6d) · **Původní název:** `⭐ „klesá" a „stoupá" mají KAŽDÝ SVÉ razítko`

**Příprava:** `falling` v čase 0, `rising` v 1 min, `rising` ve 2 min, `falling` ve 3 min.

**Požadovaný assert contract:** Výsledky `true`, `true`, `false`, `false`.

**Meze:** Jen tyto dva druhy. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-99364c893dfd101f"></a>
#### 5. Hodiny couvly: pomocník propustí (fail-open)

**ID:** `SYMBOL-99364c893dfd101f` · **Volání:** ř. 123 · **Callback:** `123–131` · **Skupina:** [`main.@group:1`](#symbol-b98b157b8eac5a6d) · **Původní název:** `🪤 hodiny couvly (změna pásma / NTP) ⇒ FAIL-OPEN, cinkne`

**Příprava:** `falling` v čase `t0` + 5 h, potom v čase `t0`.

**Požadovaný assert contract:** Obě volání vrátí `true`.

**Meze:** Změnu pásma ani NTP z názvu test nesimuluje jinak než dřívějším časem. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-afb5e5d0902fa7a8"></a>
#### 6. Jiný druh než rising a falling je chyba programátora

**ID:** `SYMBOL-afb5e5d0902fa7a8` · **Volání:** ř. 133 · **Callback:** `134–143` · **Skupina:** [`main.@group:1`](#symbol-b98b157b8eac5a6d) · **Původní název:** `⛔ cooldown patří VÝHRADNĚ id 6/7 — jiný druh je chyba programátora`

**Příprava:** Přímé volání pomocníka s druhem `rapid_fall`.

**Požadovaný assert contract:** Volání selže chybou `AssertionError` (`expectLater`, `throwsA`).

**Meze:** Výsledek závisí na zapnutých `assert` v prostředí testu. Id 6/7 z názvu odpovídá podle komentáře druhům `rising` a `falling`. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-6892a793c7985ce2"></a>
#### 7. Okno cooldownu je 30 minut

**ID:** `SYMBOL-6892a793c7985ce2` · **Volání:** ř. 145 · **Callback:** `145–152` · **Skupina:** [`main.@group:1`](#symbol-b98b157b8eac5a6d) · **Původní název:** `⭐ okno je opravdu 30 minut (⛔ ne „nějaká" konstanta)`

**Příprava:** Konstanta `BackgroundCgmService.trendAlarmCooldown`.

**Požadovaný assert contract:** Rovná se `Duration(minutes: 30)`.

**Meze:** Důvod aserce označuje změnu za rozhodnutí majitele, ne refaktor; délku okna stránka nehodnotí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-89fa4efe7154e09d"></a>
#### 8. Razítko cooldownu leží v SharedPreferences

**ID:** `SYMBOL-89fa4efe7154e09d` · **Volání:** ř. 157 · **Callback:** `158–167` · **Skupina:** [`main.@group:2`](#symbol-d69132352320dcce) · **Původní název:** `⭐ razítko leží v SharedPreferences, ⛔ ne ve statické proměnné`

**Příprava:** `brana("falling", Duration.zero)` (aserce `true`); klíč [`trendCooldownKey`](../mobile/alarm-prah-a-opakovani.md#symbol-9b1dca8a2753185a) pro `falling`.

**Požadovaný assert contract:** `prefs.getInt(klic)` je `t0` v milisekundách.

**Meze:** Že nejde o statickou proměnnou, test dokládá jen přítomností hodnoty v prefs. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-d800089c997a61d8"></a>
#### 9. Po restartu (nová instance prefs) cooldown dál platí

**ID:** `SYMBOL-d800089c997a61d8` · **Volání:** ř. 169 · **Callback:** `170–199` · **Skupina:** [`main.@group:2`](#symbol-d69132352320dcce) · **Původní název:** `⭐⭐ po RESTARTU (nová instance prefs) cooldown POŘÁD platí`

**Příprava:** Průchod v čase 0; uložené razítko; nové počáteční hodnoty prefs jen s razítkem a nová instance (aserce: není identická s původní). Volání s novou instancí v 10 a 31 min.

**Požadovaný assert contract:** V 10 min `false`, v 31 min `true`.

**Meze:** Restart procesu napodobuje `setMockInitialValues`; komentář vysvětluje zahození nacachované instance. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-02ab4ab631620bd2"></a>
#### 10. Cooldown nesáhne na klíče prahové cesty

**ID:** `SYMBOL-02ab4ab631620bd2` · **Volání:** ř. 205 · **Callback:** `206–238` · **Skupina:** [`main.@group:3`](#symbol-1aaf4a55693c7f41) · **Původní název:** `⛔ cooldown ⛔ NESÁHNE na jediný klíč prahové (hypo/hyper) cesty`

**Příprava:** Prefs s 7 klíči prahové cesty (zobrazený nízký a vysoký alarm s časem a hodnotou, předchozí hodnota a poslední alarm zdroje `libre_linkup`, poslední výzva k záchraně); 20 volání pomocníka střídavě `falling` a `rising` po minutách.

**Požadovaný assert contract:** Hodnota každého z 7 klíčů se nezměnila.

**Meze:** Seznam klíčů prahové cesty je v testu pevný; jiné klíče se nehlídají. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-568bd22e3531a384"></a>
#### 11. Plný cooldown trendu nezavře bránu prahové cesty

**ID:** `SYMBOL-568bd22e3531a384` · **Volání:** ř. 240 · **Callback:** `241–261` · **Skupina:** [`main.@group:3`](#symbol-1aaf4a55693c7f41) · **Původní název:** `⭐⭐ „plný" cooldown trendu ⛔ NEZAVŘE bránu prahové cesty (hypo čtení projde dál)`

**Příprava:** `falling` a `rising` v čase 0 (aserce `true`) a `falling` v 1 min (aserce `false`); potom [`BackgroundCgmService.acceptAlarmReading`](../mobile/alarm-prah-a-opakovani.md#symbol-32d000b115f839be) pro `libre_linkup` s časem čtení i `now` = `t0` + 1 min.

**Požadovaný assert contract:** Brána prahové cesty vrátí `true`.

**Meze:** Hodnotu čtení (komentář: 2,9 mmol/l) test bráně nepředává; volání nese jen zdroj a časy. Vyhodnocení prahu ani zobrazení alarmu se netestuje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-73800220ddad58e5"></a>
#### 12. Klíč cooldownu se jmenuje jinak než klíče prahové cesty

**ID:** `SYMBOL-73800220ddad58e5` · **Volání:** ř. 263 · **Callback:** `263–279` · **Skupina:** [`main.@group:3`](#symbol-1aaf4a55693c7f41) · **Původní název:** `⛔ klíč cooldownu se jmenuje jinak než COKOLI z prahové cesty`

**Příprava:** Pro `rising` a `falling` klíč z `trendCooldownKey`.

**Požadovaný assert contract:** Klíč začíná `bgcgm_trend_shown_` a nezačíná `bgcgm_alarm_shown_`, `PrefKeys.cgmAlarmGateTsPrefix` ani `PrefKeys.cgmAlarmPrevValuePrefix`; klíče obou druhů se liší.

**Meze:** Název mluví o čemkoli z prahové cesty; test porovnává jen tyto tři předpony. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-1215041343ae1651"></a>
#### 13. Právě jedno volání cooldownu ve zdroji

**ID:** `SYMBOL-1215041343ae1651` · **Volání:** ř. 297 · **Callback:** `297–307` · **Skupina:** [`main.@group:4`](#symbol-c31e35fcaf51e3a8) · **Původní název:** `⭐⭐ PRÁVĚ JEDEN call-site — ⛔ ani o jeden víc`

**Příprava:** Text `src` ze `setUp` skupiny 4.

**Požadovaný assert contract:** Text `trendAlarmCooldownElapsed(` se v souboru vyskytuje právě dvakrát (podle důvodu aserce jedna definice a jedno volání pro id 6).

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Důvod aserce (ř. 301–305) tvrdí, že tři zbývající trendová upozornění včetně „rychlý vzestup“ mluví o klesající glykémii; kód testu (ř. 340) přiřazuje id 4 větvi `rapidRiseEnabled`. Platí kód (FIND-D3-1391); zda má id 4 cooldown mít, stránka nehodnotí. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-c86589f3d38489ae"></a>
#### 14. „Stoupá“ (id 6) má cooldown jako poslední podmínku

**ID:** `SYMBOL-c86589f3d38489ae` · **Volání:** ř. 309 · **Callback:** `309–318` · **Skupina:** [`main.@group:4`](#symbol-c31e35fcaf51e3a8) · **Původní název:** `⭐ „📈 stoupá" (id 6) cooldown MÁ — a je POSLEDNÍ podmínkou`

**Příprava:** Text `src`.

**Požadovaný assert contract:** Text obsahuje přesnou sekvenci: `await trendAlarmCooldownElapsed(prefs, kind: 'rising')) {`, nový řádek, `await _showNotification(`, nový řádek a `id: 6,` v pevném odsazení.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Shoda závisí na přesném odsazení; že je podmínka poslední, dokládá jen sousedství textu. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-18605adb51033ed8"></a>
#### 15. „Klesá“ (id 7) cooldown nemá

**ID:** `SYMBOL-18605adb51033ed8` · **Volání:** ř. 320 · **Callback:** `321–331` · **Skupina:** [`main.@group:4`](#symbol-c31e35fcaf51e3a8) · **Původní název:** `🔴🔴 „📉 klesá" (id 7) cooldown ⛔ NEMÁ — rozhodnutí majitele 22. 9. 2026`

**Příprava:** Text `src`.

**Požadovaný assert contract:** Text neobsahuje `kind: 'falling'`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Hledá se jen tento zápis argumentu; čísla měření v důvodu aserce stránka nehodnotí. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-f7de6453a7fbf725"></a>
#### 16. „Klesá“ (id 7), rychlý pokles (id 5) a rychlý vzestup (id 4) cooldown nemají

**ID:** `SYMBOL-f7de6453a7fbf725` · **Volání:** ř. 333 · **Callback:** `334–356` · **Skupina:** [`main.@group:4`](#symbol-c31e35fcaf51e3a8) · **Původní název:** `⛔⛔ „📉 klesá" (id 7), „⏬ rychlý pokles" (id 5) a „⏫ rychlý vzestup" (id 4) cooldown ⛔ NEMAJÍ`

**Příprava:** 3 větve vymezené textem začátku (`if (fallingEnabled`, `if (rapidRiseEnabled`, `else if (rapidFallEnabled`) a prvním následujícím `id: 7,`, `id: 4,` resp. `id: 5,`.

**Požadovaný assert contract:** Začátek i konec každé větve se najde (konec za začátkem) a úsek mezi nimi neobsahuje `trendAlarmCooldownElapsed`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Důvod aserce mluví u všech tří větví o varování a zhoršujícím se pádu, i u větve id 4 (`rapidRiseEnabled`); viz FIND-D3-1391 u případu 6.13. Úsek končí prvním výskytem `id: N,` za začátkem. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-6cbd7f1207d6cabe"></a>
#### 17. Prahová cesta je bez cooldownu trendu

**ID:** `SYMBOL-6cbd7f1207d6cabe` · **Volání:** ř. 358 · **Callback:** `359–377` · **Skupina:** [`main.@group:4`](#symbol-c31e35fcaf51e3a8) · **Původní název:** `⛔⛔ PRAHOVÁ cesta (_fireThresholdAlarm) je BEZE ZMĚNY a bez cooldownu trendu`

**Příprava:** Úsek od `static Future<void> _fireThresholdAlarm(` po první následující `_trendAlarmCooldown =`.

**Požadovaný assert contract:** Oba texty se najdou a úsek neobsahuje `trendAlarmCooldownElapsed`; celý soubor obsahuje `bgcgm_alarm_shown_` a `_crossSourceAlarmWindow = Duration(seconds: 90)`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. „Beze změny“ z názvu se nesrovnává s dřívější verzí. Komentář (ř. 370) říká, že vlastní dedup prahové cesty „tam pořád je“; oba texty dedupu test hledá v celém souboru, ne jen v úseku prahové cesty. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

### Vlastní pomocné definice a lifecycle

<a id="symbol-1c8e1a57cfe5d831"></a>
#### `main`

**ID:** `SYMBOL-1c8e1a57cfe5d831` · **Umístění:** `43–379` · **Role:** registrační kořen

Lokální `void main()`. Inicializuje binding, deklaruje `late` instanci `prefs` a pevný čas `t0` (komentář: noc), registruje `setUp`, lokální helper `brana` a čtyři skupiny. Volajícím je testovací framework.

<a id="symbol-d94afdc1be52963d"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d94afdc1be52963d` · **Volání:** ř. 50 · **Umístění:** `50–53` · **Role:** registrační kořen

Asynchronní lifecycle před případy modulu: prázdné `SharedPreferences` a uložení instance do `prefs`.

<a id="symbol-6446afa32e6731b4"></a>
#### `main.brana`

**ID:** `SYMBOL-6446afa32e6731b4` · **Umístění:** `55–60` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-1c8e1a57cfe5d831)

Lokální helper v `main`: zavolá [`BackgroundCgmService.trendAlarmCooldownElapsed`](../mobile/alarm-prah-a-opakovani.md#symbol-35408cf187f125a0) s instancí `p` (výchozí `prefs`), druhem (`rising` nebo `falling`) a časem `t0` + `po`; vrátí jeho výsledek (`true` = upozornění smí projít). Podle výskytu jména ve zdroji ho používá 8 z 17 případů modulu (č. 1, 2, 3, 4, 5, 8, 9, 11).

<a id="symbol-b98b157b8eac5a6d"></a>
#### `main.@group:1`

**ID:** `SYMBOL-b98b157b8eac5a6d` · **Volání:** ř. 70 · **Umístění:** `70–153` · **Role:** registrační kořen

Skupina „1. POMOCNÍK: cooldown tlumí — a po 30 minutách ZASE PUSTÍ“ se sedmi případy. Komentář (ř. 63–69) výslovně uvádí, že oddíl testuje pomocníka, ne to, kdo ho volá; to hlídá oddíl 4.

<a id="symbol-d69132352320dcce"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d69132352320dcce` · **Volání:** ř. 156 · **Umístění:** `156–200` · **Role:** registrační kořen

Skupina „2. cooldown přežije restart aplikace“ se dvěma případy.

<a id="symbol-1aaf4a55693c7f41"></a>
#### `main.@group:3`

**ID:** `SYMBOL-1aaf4a55693c7f41` · **Volání:** ř. 203 · **Umístění:** `204–280` · **Role:** registrační kořen

Skupina „3. cooldown trendu neumlčí hypo ani rychlý pád“ se třemi případy.

<a id="symbol-c31e35fcaf51e3a8"></a>
#### `main.@group:4`

**ID:** `SYMBOL-c31e35fcaf51e3a8` · **Volání:** ř. 287 · **Umístění:** `288–378` · **Role:** registrační kořen

Skupina „4. kotva ve zdrojáku“ s vlastním `setUp`, proměnnou `src` a pěti případy. Komentář (ř. 283–286) vysvětluje, že mutaci „cooldown i na id 5“ by behaviorální testy nezachytily.

<a id="symbol-057bdbd6daaa0ebc"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-057bdbd6daaa0ebc` · **Volání:** ř. 291 · **Umístění:** `291–295` · **Role:** registrační kořen

Lifecycle skupiny 4: ověří existenci `lib/core/services/background_cgm_service.dart` (aserce s důvodem „alarmová cesta zmizela?“), načte jeho text a sjednotí konce řádků na LF do `src`.

## Modul 7: `dexcom_z3_predbehnute_pripojeni_2026_10_01_test.dart`

**Zdroj:** `mobile/test/core/services/dexcom_z3_predbehnute_pripojeni_2026_10_01_test.dart`

Mobilní modul (Z-3, rozhodnutí majitele 1. 10. 2026) hlídá, že připojení Dexcomu předběhnuté změnou účtu ohlásí „předběhnuto“ přes zpětné volání `priPredbehnuti` metody [`DexcomShareService.connect`](../mobile/dexcom-share-sluzba.md#symbol-b912df102b80f70a), takže dialog neradí kontrolu Account ID; špatné údaje dál vedou na radu s Account ID. Třetí případ čte text `lib/presentation/widgets/dexcom_connection_tile.dart` (přijatá reference dialogu: [`_DexcomConnectDialogState._submit`](../mobile/dexcom-senzor-a-pripojeni.md#symbol-22d8d35ec1e85b88)). HTTP i Dexcom nahrazuje `_DexcomNaOko`. Podle hlavičky proti kódu před opravou padají Z3-1 a Z3-3; Z3-2 je pojistka. Testovací Account ID a hesla se neopisují. Glykémii ani alarm modul nepoužívá.

### Dohledatelné test cases

<a id="symbol-19b6c607a5d96e9c"></a>
#### 1. Z3-1: připojení předběhnuté přepnutím účtu vrátí false a ohlásí „předběhnuto“

**ID:** `SYMBOL-19b6c607a5d96e9c` · **Volání:** ř. 78 · **Callback:** `80–101` · **Původní název:** `Z3-1 ⭐ připojení předběhnuté přepnutím účtu ⇒ false + ohlásí „předběhnuto" (⛔ vypadá jako špatné údaje)`

**Příprava:** Dexcom na oko drží první přihlášení; `connect` s testovacím Account ID a zpětným voláním `priPredbehnuti`, které nastaví příznak. Po odeslání [`AccountScope.bumpGeneration`](../mobile/ucet-scope.md#symbol-b11176d0f5419d17)(„test-logout“) a [`clearCredentials`](../mobile/dexcom-share-sluzba.md#symbol-b8ab87d074b06fd3); puštění; `stopPolling`.

**Požadovaný assert contract:** `connect` vrátí `false` a příznak „předběhnuto“ je `true`.

**Meze:** Text dialogu se tu nekontroluje (viz Z3-3). Dovětek názvu o záměně se špatnými údaji popisuje stav před opravou. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-cfa9c66f9e805caa"></a>
#### 2. Z3-2: špatné údaje vrátí false bez „předběhnuto“

**ID:** `SYMBOL-cfa9c66f9e805caa` · **Volání:** ř. 103 · **Callback:** `105–121` · **Původní název:** `Z3-2 🪤 špatné údaje ⇒ false, ⛔ „předběhnuto" (dialog dál radí Account ID)`

**Příprava:** Dexcom odmítá; `connect` se špatným heslem a zpětným voláním.

**Požadovaný assert contract:** `connect` vrátí `false`, příznak je `false` a `lastError == "Bad credentials"`.

**Meze:** Že dialog dál radí Account ID, dokládá jen Z3-3 čtením textu. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-ed8e8f0b16e59448"></a>
#### 3. Z3-3: dialog Dexcomu vede „předběhnuto“ na hlášku o změně účtu dřív než na radu s Account ID

**ID:** `SYMBOL-ed8e8f0b16e59448` · **Volání:** ř. 123 · **Callback:** `125–136` · **Původní název:** `Z3-3 dialog Dexcomu: „předběhnuto" vede na hlášku o změně účtu DŘÍV než na radu s Account ID`

**Příprava:** Synchronní případ čte `lib/presentation/widgets/dexcom_connection_tile.dart` a hledá čtyři texty: zpětné volání `priPredbehnuti: () {`, větev `} else if (predbehnuto ||`, klíč `cgmConnectAccountChanged` a řetězec rady `'Přihlášení neprošlo. $_accountIdHint'`.

**Požadovaný assert contract:** Zpětné volání je na pozici větší než 0; větev je za ním, klíč hlášky za větví a rada za klíčem.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Pořadí textů nedokládá skutečný tok dialogu; soubor dialogu se zde nečetl. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

### Vlastní pomocné definice a lifecycle

<a id="symbol-28880d720febaf0f"></a>
#### `_DexcomNaOko`

**ID:** `SYMBOL-28880d720febaf0f` · **Umístění:** `31–69` · **Role:** třída na oko

HTTP adaptér na oko (`HttpClientAdapter`). Dokumentační komentář: umí podržet první přihlášení a odmítnout údaje. Příznaky `odmitnout` (neplatné ID) a `drzet` (první přihlášení se drží do `pustit`) a dvě `Completer` `odeslano` a `pustit`. Podle výskytu jména ve zdroji ho používá 2 z 3 případů modulu (č. 1, 2).

<a id="symbol-9b6b8f2cb6b66f16"></a>
#### `_DexcomNaOko.fetch`

**ID:** `SYMBOL-9b6b8f2cb6b66f16` · **Umístění:** `41–57` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-28880d720febaf0f)

Přihlášení (`LoginPublisherAccountById`): při `drzet` a dosud nedokončeném `odeslano` ho dokončí a počká na `pustit`; potom vrátí nulové ID při `odmitnout`, jinak testovací ID session. Ostatní cesty vrátí prázdný JSON seznam.

<a id="symbol-8938b8e00a50d769"></a>
#### `_DexcomNaOko._odpoved`

**ID:** `SYMBOL-8938b8e00a50d769` · **Umístění:** `59–65` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-28880d720febaf0f)

Vrátí `ResponseBody` se zadaným tělem, stavem 200 a hlavičkou `content-type` `application/json`.

<a id="symbol-d327068d1f189201"></a>
#### `_DexcomNaOko.close`

**ID:** `SYMBOL-d327068d1f189201` · **Umístění:** `67–68` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-28880d720febaf0f)

Nedělá nic.

<a id="symbol-ed1de1a6c428d857"></a>
#### `main`

**ID:** `SYMBOL-ed1de1a6c428d857` · **Umístění:** `71–137` · **Role:** registrační kořen

Lokální `void main()`. Inicializuje binding, registruje `setUp` a tři případy na nejvyšší úrovni (bez skupiny). Volajícím je testovací framework.

<a id="symbol-bffa3c93d779f540"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-bffa3c93d779f540` · **Volání:** ř. 74 · **Umístění:** `74–76` · **Role:** registrační kořen

Lifecycle před případy modulu: prázdné počáteční hodnoty `SharedPreferences`.

## Modul 8: `dexcom_z5_relogin_vypadek_site_2026_10_01_test.dart`

**Zdroj:** `mobile/test/core/services/dexcom_z5_relogin_vypadek_site_2026_10_01_test.dart`

Mobilní modul (Z-5, rozhodnutí majitele 1. 10. 2026) hlídá, že výpadek sítě při tichém opakovaném přihlášení Dexcomu nespustí 5minutový odklad určený pro špatné heslo: po návratu sítě se další tik přihlásí hned. Pojistky: když Dexcom odpoví a odmítne (neplatné ID nebo HTTP 500), odklad zůstává. Testuje [`DexcomShareService.login`](../mobile/dexcom-share-sluzba.md#symbol-1c6058eb16e49682), [`debugPollOnce`](../mobile/dexcom-share-sluzba.md#symbol-6252a00c40324b57), [`stopPolling`](../mobile/dexcom-share-sluzba.md#symbol-f5e45328d3acf160) a [`DexcomShareService.isLoggedIn`](../mobile/dexcom-share-sluzba.md#symbol-b3a69e82ff12da15). HTTP i Dexcom nahrazuje `_DexcomNaOko`; čas se nesimuluje, odklad se pozná jen podle počtu pokusů o přihlášení mezi dvěma tiky. Podle hlavičky proti kódu před opravou padá Z5-1. Testovací Account ID a hesla se neopisují.

### Dohledatelné test cases

<a id="symbol-02a38c6b83a56f82"></a>
#### 1. Z5-1: po výpadku sítě při re-loginu se další tik přihlásí hned

**ID:** `SYMBOL-02a38c6b83a56f82` · **Volání:** ř. 110 · **Callback:** `112–131` · **Původní název:** `Z5-1 ⭐ výpadek sítě při re-loginu ⇒ po návratu sítě se další tik přihlásí HNED (⛔ 5min odklad)`

**Příprava:** Přihlášená služba s vypršelou session (`_prihlasenySVyprselouSession`); síť dole; tik (aserce: služba není přihlášená); uloží počet pokusů; síť nahoře; další tik; `stopPolling`.

**Požadovaný assert contract:** Počet pokusů o přihlášení je větší než po výpadku a služba je přihlášená.

**Meze:** 5minutový odklad z názvu se nesimuluje časem; „hned“ znamená následující tik. Komentář „Dnes: … SPADNE“ popisuje stav před opravou. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-c02b78242361c5a7"></a>
#### 2. Z5-2: odmítnuté údaje (neplatné ID) ponechají odklad

**ID:** `SYMBOL-c02b78242361c5a7` · **Volání:** ř. 133 · **Callback:** `135–146` · **Původní název:** `Z5-2 🪤 Dexcom ODMÍTL údaje (neplatné ID) ⇒ 5min odklad zůstává (⛔ další pokus hned)`

**Příprava:** Přihlášená služba s vypršelou session; Dexcom odmítá; tik; uloží počet pokusů; další tik; `stopPolling`.

**Požadovaný assert contract:** Počet pokusů se druhým tikem nezměnil a služba není přihlášená.

**Meze:** Délka odkladu se nezkoumá. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-d4364f992e1e14d8"></a>
#### 3. Z5-3: HTTP 500 při přihlášení se počítá jako odmítnutí a odklad zůstává

**ID:** `SYMBOL-d4364f992e1e14d8` · **Volání:** ř. 148 · **Callback:** `150–161` · **Původní název:** `Z5-3 🪤 Dexcom odpověděl HTTP 500 (i tak hlásí špatné heslo) ⇒ počítá se jako odmítnutí, 5min odklad zůstává`

**Příprava:** Totéž jako Z5-2, ale Dexcom odpoví na přihlášení stavem 500 (`AccountPasswordInvalid`).

**Požadovaný assert contract:** Počet pokusů se druhým tikem nezměnil a služba není přihlášená.

**Meze:** Délka odkladu se nezkoumá. Vazba: bez CALC karty (relace, generace účtu a připojení služby CGM, ne výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="symbol-d7cd10130adc94d8"></a>
#### `_DexcomNaOko`

**ID:** `SYMBOL-d7cd10130adc94d8` · **Umístění:** `30–92` · **Role:** třída na oko

HTTP adaptér na oko pro jeden účet. Dokumentační komentář: umí vypnout síť jen pro přihlášení a vrátit „neplatné ID“ nebo HTTP 500. Příznaky `sitDole`, `odmitnout` a `chyba500`, čítač `pokusyLogin` (i pokusy, které síť nepustila), množina `vyprsele` session a soukromé pořadí session. Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používá ho helper [`_prihlasenySVyprselouSession`](#symbol-4b454b33befae340).

<a id="symbol-2c240cdfa378036a"></a>
#### `_DexcomNaOko.fetch`

**ID:** `SYMBOL-2c240cdfa378036a` · **Umístění:** `50–80` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-d7cd10130adc94d8)

Přihlášení: zvýší `pokusyLogin`; při `sitDole` vyhodí `DioException` typu `connectionError`; při `chyba500` vrátí 500 `AccountPasswordInvalid`; při `odmitnout` 200 s nulovým ID; jinak 200 s novou testovací session (pořadí roste). Čtení (`ReadPublisherLatestGlucoseValues`): chybějící nebo vypršelá session dá 500 `SessionIdNotFound`, jinak 200 s prázdným seznamem. Ostatní cesty 404.

<a id="symbol-fc713618d7a4a89e"></a>
#### `_DexcomNaOko._odpoved`

**ID:** `SYMBOL-fc713618d7a4a89e` · **Umístění:** `82–88` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-d7cd10130adc94d8)

Vrátí `ResponseBody` se zadaným stavem a tělem a hlavičkou `content-type` `application/json`.

<a id="symbol-b2febff11c8187fc"></a>
#### `_DexcomNaOko.close`

**ID:** `SYMBOL-b2febff11c8187fc` · **Umístění:** `90–91` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-d7cd10130adc94d8)

Nedělá nic.

<a id="symbol-4b454b33befae340"></a>
#### `_prihlasenySVyprselouSession`

**ID:** `SYMBOL-4b454b33befae340` · **Umístění:** `94–101` · **Role:** pomocná definice

Dokumentační komentář: přihlášený Dexcom, jehož session právě vypršela. Vytvoří `_DexcomNaOko` a službu `DexcomShareService`, ověří [`DexcomShareService.login`](../mobile/dexcom-share-sluzba.md#symbol-1c6058eb16e49682) (aserce `true`), označí první session za vypršelou a vrátí dvojici (služba, Dexcom na oko). Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-9dd5e04168a77200"></a>
#### `main`

**ID:** `SYMBOL-9dd5e04168a77200` · **Umístění:** `103–162` · **Role:** registrační kořen

Lokální `void main()`. Inicializuje binding, registruje `setUp` a tři případy na nejvyšší úrovni (bez skupiny). Volajícím je testovací framework.

<a id="symbol-278169c2b5c0dbfd"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-278169c2b5c0dbfd` · **Volání:** ř. 106 · **Umístění:** `106–108` · **Role:** registrační kořen

Lifecycle před případy modulu: prázdné počáteční hodnoty `SharedPreferences`.

## Dohledatelnost vnořených funkcí

Vnořené funkce, lambdy a closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` (Python) nebo `@štítek:N` (Dart; štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-155995109f5f914a"></a>`SYMBOL-155995109f5f914a` · 275–277 | `main.@group:2.@test:1.@callback:1`, přiřazení `credentialsSaver` | [případ 1.5 `main.@group:2.@test:1`](#symbol-c5c7599fe0050e5e) | Asynchronně zvýší počítadlo `ulozeno`; údaje ignoruje. |
| <a id="symbol-55f05d7a59c3b3b9"></a>`SYMBOL-55f05d7a59c3b3b9` · 300–302 | `main.@group:2.@test:2.@callback:1`, přiřazení `credentialsSaver` | [případ 1.6 `main.@group:2.@test:2`](#symbol-a8e0a81b287cec96) | Asynchronně zvedne generaci účtu (`bumpGeneration`); údaje ignoruje. |
| <a id="symbol-9cbc177b0239efc7"></a>`SYMBOL-9cbc177b0239efc7` · 45 | `main.@group:1.@test:1.@when:1`, předpis `when` | [případ 3.1 `main.@group:1.@test:1`](#symbol-36538c96c6c7660d) | Bez vstupů; zachytí volání `settings.isDexcomConnected()` pro předpis mocku. |
| <a id="symbol-aa01f01448f55a96"></a>`SYMBOL-aa01f01448f55a96` · 45 | `main.@group:1.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 3.1 `main.@group:1.@test:1`](#symbol-36538c96c6c7660d) | Ignoruje vstup a asynchronně vrátí `false`. |
| <a id="symbol-a15b923cbbcdbaa9"></a>`SYMBOL-a15b923cbbcdbaa9` · 65 | `main.@group:1.@test:2.@when:1`, předpis `when` | [případ 3.2 `main.@group:1.@test:2`](#symbol-d95c762bb79b1fd7) | Bez vstupů; zachytí volání `settings.isDexcomConnected()` pro předpis mocku. |
| <a id="symbol-f29060b4a11069be"></a>`SYMBOL-f29060b4a11069be` · 65 | `main.@group:1.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 3.2 `main.@group:1.@test:2`](#symbol-d95c762bb79b1fd7) | Ignoruje vstup a asynchronně vrátí `false`. |
| <a id="symbol-9119ba7e2d438309"></a>`SYMBOL-9119ba7e2d438309` · 78 | `main.@group:1.@test:3.@when:1`, předpis `when` | [případ 3.3 `main.@group:1.@test:3`](#symbol-2399ab07d09523de) | Bez vstupů; zachytí volání `settings.isDexcomConnected()` pro předpis mocku. |
| <a id="symbol-4d7718c7350276a9"></a>`SYMBOL-4d7718c7350276a9` · 78 | `main.@group:1.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 3.3 `main.@group:1.@test:3`](#symbol-2399ab07d09523de) | Ignoruje vstup a asynchronně vrátí `true`. |
| <a id="symbol-1899254dc3b5480e"></a>`SYMBOL-1899254dc3b5480e` · 93 | `main.@group:1.@test:4.@when:1`, předpis `when` | [případ 3.4 `main.@group:1.@test:4`](#symbol-f737a1898cfed166) | Bez vstupů; zachytí volání `settings.isDexcomConnected()` pro předpis mocku. |
| <a id="symbol-0d6bd53dbda41e5f"></a>`SYMBOL-0d6bd53dbda41e5f` · 93 | `main.@group:1.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 3.4 `main.@group:1.@test:4`](#symbol-f737a1898cfed166) | Ignoruje vstup a asynchronně vrátí `false`. |
| <a id="symbol-723a1e663467018e"></a>`SYMBOL-723a1e663467018e` · 104 | `main.@group:1.@test:5.@when:1`, předpis `when` | [případ 3.5 `main.@group:1.@test:5`](#symbol-3f8cf7667b9608ab) | Bez vstupů; zachytí volání `settings.isDexcomConnected()` pro předpis mocku. Odpověď je `thenThrow` s výjimkou, bez closure. |
| <a id="symbol-6ed886394b8ca5cc"></a>`SYMBOL-6ed886394b8ca5cc` · 155 | `main.@group:2.@test:2.@map:1`, projekce `map` | [případ 3.8 `main.@group:2.@test:2`](#symbol-f757f2baad89241e) | Popis zdroje převede na rodinu přes `familyOfSourceId` jeho ID. |
| <a id="symbol-e8956f73f717ed75"></a>`SYMBOL-e8956f73f717ed75` · 171 | `main.@group:2.@test:3.@when:1`, předpis `when` | [případ 3.9 `main.@group:2.@test:3`](#symbol-e62811f0e3363ddb) | Bez vstupů; zachytí volání `settings.isDexcomConnected()` pro předpis mocku. |
| <a id="symbol-9f5437c2a0ee88f7"></a>`SYMBOL-9f5437c2a0ee88f7` · 171 | `main.@group:2.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 3.9 `main.@group:2.@test:3`](#symbol-e62811f0e3363ddb) | Ignoruje vstup a asynchronně vrátí `false`. |
| <a id="symbol-4ee22ab8a0efddc7"></a>`SYMBOL-4ee22ab8a0efddc7` · 66 | `main.@group:1.@test:4.@map:1`, projekce `map` | [případ 4.4 `main.@group:1.@test:4`](#symbol-408bd74bb882ecdb) | Vrátí `id` popisu zdroje. |
| <a id="symbol-f2715e682fc23acb"></a>`SYMBOL-f2715e682fc23acb` · 197 | `main.@group:3.@test:10.@map:1`, projekce `map` | [případ 4.17 `main.@group:3.@test:10`](#symbol-09f90f78e64d2f85) | Vrátí `sourceId` položky `perSource`. |
| <a id="symbol-15a815f450312fa9"></a>`SYMBOL-15a815f450312fa9` · 204 | `main.@group:3.@test:11.@map:1`, projekce `map` | [případ 4.18 `main.@group:3.@test:11`](#symbol-45a70069e7376acb) | Vrátí `sourceId` položky `perSource` prvního výběru. |
| <a id="symbol-b6f9d650af254284"></a>`SYMBOL-b6f9d650af254284` · 205 | `main.@group:3.@test:11.@map:2`, projekce `map` | [případ 4.18 `main.@group:3.@test:11`](#symbol-45a70069e7376acb) | Vrátí `sourceId` položky `perSource` druhého výběru. |
| <a id="symbol-0c6c006b56f03ab0"></a>`SYMBOL-0c6c006b56f03ab0` · 231 | `main.@group:4.@test:1.@map:1`, projekce `map` | [případ 4.19 `main.@group:4.@test:1`](#symbol-09b4935ff2abbd6b) | Vrátí hodnotu bodu řady alarmu. |
| <a id="symbol-0ccef356c4f5bd21"></a>`SYMBOL-0ccef356c4f5bd21` · 311 | `main.@group:4.@test:6.@map:1`, projekce `map` | [případ 4.24 `main.@group:4.@test:6`](#symbol-3418696fa936a9dc) | Vrátí hodnotu bodu řady alarmu. |
| <a id="symbol-9dc50115702fd072"></a>`SYMBOL-9dc50115702fd072` · 356 | `main.@group:5.@test:1.@map:1`, projekce `map` | [případ 4.27 `main.@group:5.@test:1`](#symbol-550466bc2f49f9e9) | Vrátí hodnotu bodu řady Dexcomu (`seriesFor`). |
| <a id="symbol-13fd4b0669f341e3"></a>`SYMBOL-13fd4b0669f341e3` · 357 | `main.@group:5.@test:1.@map:2`, projekce `map` | [případ 4.27 `main.@group:5.@test:1`](#symbol-550466bc2f49f9e9) | Vrátí hodnotu bodu řady Libre (`seriesFor`). |
| <a id="symbol-0c1fcb039a83e45f"></a>`SYMBOL-0c1fcb039a83e45f` · 359 | `main.@group:5.@test:1.@map:3`, projekce `map` | [případ 4.27 `main.@group:5.@test:1`](#symbol-550466bc2f49f9e9) | Vrátí nejnovější hodnotu cíle alarmu (`newest!.value`). |
| <a id="symbol-047abedf26d871c8"></a>`SYMBOL-047abedf26d871c8` · 383 | `main.@group:5.@test:3.@map:1`, projekce `map` | [případ 4.29 `main.@group:5.@test:3`](#symbol-6e5c28d6dc602206) | Vrátí hodnotu bodu řady (`seriesFor` pro Libre). |
| <a id="symbol-d0d239872ce16f7c"></a>`SYMBOL-d0d239872ce16f7c` · 125 | `_FakeDao.existsByTimestamp.@any:1`, predikát `any` | [helper `_FakeDao.existsByTimestamp`](#symbol-e6e9b17aa2d58d15) | Řádek má týž okamžik. |
| <a id="symbol-5bc792440d46b2f7"></a>`SYMBOL-5bc792440d46b2f7` · 133 | `_FakeDao.existsByTimestampAndSource.@any:1`, predikát `any` | [helper `_FakeDao.existsByTimestampAndSource`](#symbol-a05c8f97b21fa4b2) | Řádek má týž okamžik a zdroj. |
| <a id="symbol-39ba02ad3ac4ae2c"></a>`SYMBOL-39ba02ad3ac4ae2c` · 156 | `_FakeDao.getRecentForArbitration.@where:1`, predikát `where` | [helper `_FakeDao.getRecentForArbitration`](#symbol-589807b118904864) | Řádek není starší než hranice. |
| <a id="symbol-b0b538d84df40362"></a>`SYMBOL-b0b538d84df40362` · 157 | `_FakeDao.getRecentForArbitration.@sort:1`, porovnání `sort` | [helper `_FakeDao.getRecentForArbitration`](#symbol-589807b118904864) | Řadí od nejnovějšího času. |
| <a id="symbol-284a78e5e11eb7b7"></a>`SYMBOL-284a78e5e11eb7b7` · 163–170 | `_zaznam.@callback:1`, vrácený záznamník alarmu | [helper `_zaznam`](#symbol-dff7d01111f86f3e) | Asynchronně přidá hodnotu do seznamu; pojmenované argumenty trend, čas a zdroj ignoruje. |
| <a id="symbol-689f8a12c283ff9b"></a>`SYMBOL-689f8a12c283ff9b` · 384 | `main.@group:1.@test:3.@where:1`, predikát `where` | [případ 5.3 `main.@group:1.@test:3`](#symbol-944deb2632f3b2b7) | Přihlášení patří účtu B (počet před tikem). |
| <a id="symbol-e4622e7e2ae8e02c"></a>`SYMBOL-e4622e7e2ae8e02c` · 394 | `main.@group:1.@test:3.@where:2`, predikát `where` | [případ 5.3 `main.@group:1.@test:3`](#symbol-944deb2632f3b2b7) | Přihlášení patří účtu B (počet po tiku). |
| <a id="symbol-d2fb013ea6e75083"></a>`SYMBOL-d2fb013ea6e75083` · 414 | `main.@group:2.@test:1.@callback:1`, přiřazení `credentialsProvider` | [případ 5.4 `main.@group:2.@test:1`](#symbol-528e04acfa22463e) | Asynchronně vrátí testovací údaje účtu A (neopisují se). |
| <a id="symbol-8d3f784df0b92d76"></a>`SYMBOL-8d3f784df0b92d76` · 446 | `main.@group:2.@test:2.@callback:1`, přiřazení `credentialsProvider` | [případ 5.5 `main.@group:2.@test:2`](#symbol-471d39f893fbaa79) | Asynchronně vrátí testovací údaje účtu A (neopisují se). |
| <a id="symbol-c26462bd9069a9e4"></a>`SYMBOL-c26462bd9069a9e4` · 88–90 | `main.@test:1.@priPredbehnuti:1`, pojmenovaný argument `priPredbehnuti:` | [případ 7.1 `main.@test:1`](#symbol-19b6c607a5d96e9c) | Nastaví lokální příznak `predbehnuto` na `true`. |
| <a id="symbol-4840ee7b10c3bb3d"></a>`SYMBOL-4840ee7b10c3bb3d` · 113–115 | `main.@test:2.@priPredbehnuti:1`, pojmenovaný argument `priPredbehnuti:` | [případ 7.2 `main.@test:2`](#symbol-cfa9c66f9e805caa) | Nastaví lokální příznak `predbehnuto` na `true`; případ požaduje, aby se nezavolal. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy jako „nikdy“, „nesmí“ nebo „noc“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, stavu před opravou („Dnes: … SPADNE“) a dřívějším kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Soubory `cgm_source_liveness_test.dart` a `cgm_source_priority_test.dart` mají jiný SHA než zmrazený pin 23. 10.; přibyl v nich jeden řádek uvnitř případu na ř. 114–121, resp. 61–70 (na obou místech je dnes komentář o zdroji Syai z 27. 10. 2026). Čerstvé rozsahy dotčených identit se proto od zmrazených liší o jeden řádek a zmrazený rozsah je u nich uveden jako historie. Soubor `cgm_pripojeni_zmena_uctu_2026_09_28_test.dart` má také jiný SHA než zmrazený pin, rozsahy všech jeho identit se ale shodují. Přiřazení všech 218 existujících identit k případům, pomocným definicím, registraci a vnořeným closure zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, databázi, HTTP klienta ani zařízení. Dart soubory jsem rozebral vlastním statickým výčtem tokenů, ne Dart SDK. Produkční soubory (služby priority a živosti zdrojů, senzorových relací, `BackgroundCgmService`, Dexcom Share, LibreLinkUp, rozhodnutí startu CGM, rozsah účtu), `lib/injection.dart`, `lib/presentation/widgets/dexcom_connection_tile.dart` a testový helper `test/helpers/mock_user_settings_service.dart` se zde nečetly; odkazy vedou na přijaté reference produkčního kódu. Hodnoty produkčních konstant (okna čerstvosti, hranice rozporu, lhůty odkladu, klíče prefs) tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
