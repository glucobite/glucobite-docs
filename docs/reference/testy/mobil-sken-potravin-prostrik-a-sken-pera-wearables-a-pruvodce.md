# Testy mobilu: sken potravin, prostřik a sken pera, denní přehled a záměr wearables, priorita zdrojů a průvodce

**Vlastník oblasti:** vývoj / testy mobilní prezentační vrstvy: přetížení databáze výrobků při skenu kódu, automatický prostřik pera a jeho odeslání, klíče a import skenu pera s rušením nativního čtení, denní přehled z náramků, záměr u zdrojů, priorita zdrojů wearables, popisek pera a verze souhlasu ve shrnutí průvodce a cubit průvodce.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/u7_sken_pretizeni_2026_10_15_test.dart` | `d6573625f7045fd39bed41eb2a56b3e83e6f1b61fd4bf61c5f7d50e2a93e8c19` | 150 |
| `mobile/test/presentation/utils/prostrik_auto_2026_09_29_test.dart` | `6952feb40e54eaeee925d67c329c202caf82f557d47ea615a5e5972c8560274c` | 857 |
| `mobile/test/presentation/utils/sken_pera_prostrik_2026_09_25_test.dart` | `1c4731a36b831d64ae008f6661cea2d29b80f2293c26375170f91bb334899a71` | 435 |
| `mobile/test/presentation/wearables/wearable_daily_section_test.dart` | `140341c6f5ca393ec98b3ab13d24e4e8733e3390ecdd2e2b8604f237baceb3b6` | 337 |
| `mobile/test/presentation/wearables/wearable_intent_gate_test.dart` | `41d26b9339c2fc7c04bf5f8dfcaceba0d8568ee88dff66d4df655712d3c89444` | 305 |
| `mobile/test/presentation/wearables/wearable_source_priority_test.dart` | `f4509a6b22901855cd3f23a0a1e16499a37989387a950ffb6c0f065eadd08b10` | 212 |
| `mobile/test/presentation/wizard/t2a_echo_plus_pruvodce_2026_09_30_test.dart` | `dbabf464c931999806b7788c84b3408d3c55186bb858da5cf0ed8b143bf2038c` | 48 |
| `mobile/test/presentation/wizard/wizard_cubit_test.dart` | `111fb22905a37f2cb96bdf8a162d841a19d22c9327997f844b1c835878b91c3b` | 324 |
| `mobile/test/presentation/wizard/wizard_souhlas_verze_2026_09_2x_test.dart` | `f14e7a06a3ad2be006cc65f9cf4162a360ad4379d3b95ff73038ace18f30b699` | 275 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Skener potravin](../mobile/skener-potravin.md) · [Prostřiky per](../mobile/pera-prostriky.md) · [Nastavení prostřiku](../mobile/nastaveni-prostriku.md) · [Import skenu pera](../mobile/pen-sken-import.md) · [Driver NovoPen](../mobile/novopen-nfc-driver.md) · [Denní přehled wearables](../mobile/denni-prehled-wearables.md) · [Mezipaměť záměru](../mobile/zdroje-cache-a-karty.md) · [Priorita zdrojů](../mobile/priority-ui.md) · [Shrnutí průvodce](../mobile/pruvodce-shrnuti.md) · [Cubit průvodce](../mobile/pruvodce-sdileny-cubit.md)

Devět mobilních testových modulů hlídá rozpoznání přetížené databáze výrobků při skenu čárového kódu, pravidlo automatického prostřiku pera (rozhodnutí, sken a import, IOB, odeslání `is_prime`, nastavení u pera a widget), klíče a import skenu pera s rušením nativního čtení, denní přehled z náramků (nula, neměřeno, zdroj a SpO₂), mezipaměť záměru u zdrojů, prioritu zdrojů wearables a průvodce (popisek pera, cubit a verze souhlasu). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které telefon odesílá nebo maže

Žádný z testů nedokládá ochranu soukromí obecně. S údaji, které telefon odesílá nebo po odhlášení maže, souvisí jen několik konkrétních asercí nad mocky a lokální databází v paměti:

- [Modul 2, případ 2.18](#symbol-52a7278661e68175): falešný server v mocku Dio dostane u nové dávky označené pravidlem `is_prime` `true` a `update_existing` `false`; skutečný server se nespouští.
- [Modul 5, případ 5.7](#symbol-60c84a38b684633d): vymazání mezipaměti záměru smaže paměť i předvolbu, takže stará volba se po dalším čtení nevrátí.
- [Modul 6, případ 6.10](#symbol-14c4ce9fb32a6487): volba priority se na server posílá jen pro dotčenou rodinu, bez podklíče `cgm` a bez ostatních rodin.
- [Modul 9, případ 9.6](#symbol-22ede86051984f81): udělení souhlasu z průvodce posílá účel, verzi a jazyk, otisk textu je `null`.

Ostatní moduly (sken potravin, sken pera, denní přehled, popisek pera a cubit průvodce) soukromí neověřují. Syntetická sériová čísla per a syntetický e-mail z testů se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je drží jen jako otisk SHA-256.

V souborech je 386 evidovaných identit: 113 terminálních test cases, 44 vlastních pomocných definic (atrapy a mocky tříd, funkce modulů, getter nejvyšší úrovně a lokální funkce `main`, skupin a jednoho případu), 53 registračních kořenů (mobilní `main`, jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 176 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Dávka inzulinu, prostřik a IOB jsou v U, glykémie a cíle v mmol/l (v jednom volání `blocTest` i v mg/dl), čas v sekundách, minutách a hodinách, délka paměti pera v záznamech. Hodnoty z náramků (kroky, tep, SpO₂, spánek) testy uvádějí bez jednotek a stránka je nedoplňuje. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md) — pravidlo automatického prostřiku, jeho použití po skenu a vrácení (modul 2, případy 1–9 a 11–19).
- [CALC-LOCAL-PRIME-NORMALIZATION](../../technika/mistni-nastaveni.md) — normalizace nastavení prostřiku (meze, výchozí vypnuto, čtení z úložiště a sekce pera) (modul 2, případy 10, 20–22 a 24–25).
- [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md) — import paměti pera a deduplikace proti dřívějším skenům (modul 2, případy 11–17; modul 3, případy 3–13).
- [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md) — mobilní výpočet IOB nad řádky dávek (modul 2, případy 11 a 16).
- [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state) — větve `InsulinDoseDao.setIsPrimeByPenRule` po označení prostřiku: dosud neodeslaný řádek změní jen příznak a první odeslání ho nese s `is_prime` a `update_existing` `false`; dříve odeslaný řádek přejde do stavu `InsulinDoseDao.stavCekaOprava` a odešle se jako oprava s `update_existing` `true` (modul 2, případy 15, 18 a 19).
- [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md) — zobrazení denního přehledu z náramků (naměřeno a neměřeno, zdroj, SpO₂, popisek dne, pozvánka) (modul 4, případy 1–16; modul 5, případy 17–18).
- [CALC-WIZARD-PS-FORMAT](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-format) — popisek pera ve shrnutí průvodce v2 (`wizardV2SummaryPenLabel`: NovoPen 6, NovoPen Echo Plus, jinak ruční zadávání) (modul 7, případ 1).
- [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version) — pořadí verze účelu, globální verze a `kConsentVersion` ve `verzeSouhlasuVPruvodci` a verze, kterou karta „Pomoct s laděním aplikace“ ve `SummaryStep` pošle v udělení souhlasu (modul 9, případy 1–8).

Karty `CALC-WIZARD-PS-FORMAT` a `CALC-WIZARD-PS-CONSENT-VERSION` jsou v evidenci výpočtů nezávisle zkontrolované; odkaz vede na kotvu karty na technické stránce průvodce, i když velké ID karty tam doslova uvedené není (rozhodnutí roota o CALC kotvách). Případ 7.2 (textová kontrola zdroje průvodce v1) kód karty nespouští a vazbu nemá. Převod cílů v jednom volání `blocTest` modulu 8 má vazbu [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md) u vnořené funkce, protože `blocTest` není samostatný případ. Ostatní případy (sken potravin, klíč pera, panel skenu, mezipaměť záměru, priorita zdrojů, stav kroků průvodce a značky výchozích zástupek) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `u7_sken_pretizeni_2026_10_15_test.dart`

**Zdroj:** `mobile/test/presentation/u7_sken_pretizeni_2026_10_15_test.dart`

Případy volají produkční [`jePretizeniDatabazeVyrobku`](../mobile/skener-potravin.md#symbol-43a3c0a80b5ec23d), [`najdiPotravinuPodleKodu`](../mobile/skener-potravin.md#symbol-9e492cdc492f9c08) (přes helper [`_najdi`](#symbol-f37b69c26b1e11d5) se zdroji ze closure místo serveru a telefonu) a [`textNenalezenehoKodu`](../mobile/skener-potravin.md#symbol-51b54924d686fe19) nad syntetickými chybami Dio z helperu [`_chyba`](#symbol-62bda8b2ed4e0e97). Hlavička (ř. 1–10) popisuje rozhodnutí majitele: odpověď 503 `off_rate_limited` se nesmí ukázat jako „nenalezeno“ ani „bez spojení“; věty o stavu před U7-1 jsou historické. Konstanta `_teloPretizeni` (ř. 33–39) je tělo odpovědi ve tvaru po globálním handleru serveru; serverový soubor se nečetl.

### Dohledatelné test cases

<a id="symbol-ff2dfd85fd70f436"></a>
#### 1.1 Kód `off_rate_limited` se pozná v tvaru po drátě i v holém tvaru FastAPI

**ID:** `SYMBOL-ff2dfd85fd70f436` · **Volání `test`:** ř. 54 · **Callback:** `54–64` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `rozpoznání kódu: tvar po drátě i holý FastAPI tvar`

**Příprava:** Chyby 503 z [`_chyba`](#symbol-62bda8b2ed4e0e97): s tělem `_teloPretizeni` (klíč `error` na nejvyšší úrovni) a s tělem, kde je `error` vnořený pod `detail`.

**Požadovaný assert contract:** [`jePretizeniDatabazeVyrobku`](../mobile/skener-potravin.md#symbol-43a3c0a80b5ec23d) vrátí `true` pro chybu s tělem `_teloPretizeni` i pro chybu s vnořeným `detail`.

**Meze:** Zkouší se jen stav 503; jiné stavy a kódy ukazuje případ 1.3. Vazba: rozpoznání odpovědi serveru o přetížení databáze výrobků a volba věty jsou pravidla chybového stavu skenu, ne výpočet; přijatá CALC karta pro sken potravin není.

<a id="symbol-e7c5542e9946b7f7"></a>
#### 1.2 Kód `off_unavailable` (Open Food Facts sám neodpověděl) se hlásí jako přetížení

**ID:** `SYMBOL-e7c5542e9946b7f7` · **Volání `test`:** ř. 69 · **Callback:** `69–80` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `U7-1b: 503 off_unavailable (OFF sám neodpověděl) ⇒ přetížení`

**Příprava:** Chyba 503 z [`_chyba`](#symbol-62bda8b2ed4e0e97) s tělem, kde `error` je `off_unavailable`; vyhledání přes [`_najdi`](#symbol-f37b69c26b1e11d5).

**Požadovaný assert contract:** [`jePretizeniDatabazeVyrobku`](../mobile/skener-potravin.md#symbol-43a3c0a80b5ec23d) vrátí `true`; výsledek [`_najdi`](#symbol-f37b69c26b1e11d5) má `pretizeno` `true` a `serverNenasel` `false`.

**Meze:** Věta pro uživatele se zde nekontroluje (dělá to případ 1.6). Komentář o kódu před U7-1b je historický. Vazba: rozpoznání odpovědi serveru o přetížení databáze výrobků a volba věty jsou pravidla chybového stavu skenu, ne výpočet; přijatá CALC karta pro sken potravin není.

<a id="symbol-75f6ddb592730214"></a>
#### 1.3 Jiná 503 (restart, nginx) ani stav 500 s tělem přetížení nejsou přetížení

**ID:** `SYMBOL-75f6ddb592730214` · **Volání `test`:** ř. 82 · **Callback:** `82–89` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `jiná 503 (restart, nginx) ani 429/500 ⛔ nejsou přetížení`

**Příprava:** Z [`_chyba`](#symbol-62bda8b2ed4e0e97): 503 s textovým tělem `Service Unavailable`, 503 s `error` `jine` a 500 s tělem `_teloPretizeni`.

**Požadovaný assert contract:** [`jePretizeniDatabazeVyrobku`](../mobile/skener-potravin.md#symbol-43a3c0a80b5ec23d) vrátí `false` u každé z nich.

**Meze:** Stav 429 je jen v názvu; nezkouší se. Vazba: rozpoznání odpovědi serveru o přetížení databáze výrobků a volba věty jsou pravidla chybového stavu skenu, ne výpočet; přijatá CALC karta pro sken potravin není.

<a id="symbol-b738a14f32fda52f"></a>
#### 1.4 Přetížení 503 dá `pretizeno`, ne „nenalezeno“

**ID:** `SYMBOL-b738a14f32fda52f` · **Volání `test`:** ř. 91 · **Callback:** `91–98` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `⭐ 503 přetížení ⇒ pretizeno, ⛔ ne „nenalezeno"`

**Příprava:** Vyhledání přes [`_najdi`](#symbol-f37b69c26b1e11d5) s chybou 503 z [`_chyba`](#symbol-62bda8b2ed4e0e97) s tělem `_teloPretizeni`.

**Požadovaný assert contract:** Výsledek má `food` `null`, `pretizeno` `true`, `serverNenasel` `false` a `offline` `true`.

**Meze:** Že se ostatní volající chovají jako při výpadku sítě, je komentář; dokládá ho jen příznak `offline`. Vazba: rozpoznání odpovědi serveru o přetížení databáze výrobků a volba věty jsou pravidla chybového stavu skenu, ne výpočet; přijatá CALC karta pro sken potravin není.

<a id="symbol-06116d93c4cc23a4"></a>
#### 1.5 Jiná chyba sítě (502) zůstane výpadkem, ne přetížením

**ID:** `SYMBOL-06116d93c4cc23a4` · **Volání `test`:** ř. 100 · **Callback:** `100–104` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `jiná chyba sítě ⇒ jako dřív offline, ne přetížení`

**Příprava:** Vyhledání přes [`_najdi`](#symbol-f37b69c26b1e11d5) s chybou 502 bez těla z [`_chyba`](#symbol-62bda8b2ed4e0e97).

**Požadovaný assert contract:** `pretizeno` je `false` a `offline` `true`.

**Meze:** Zkouší se jen stav 502 bez těla. Vazba: rozpoznání odpovědi serveru o přetížení databáze výrobků a volba věty jsou pravidla chybového stavu skenu, ne výpočet; přijatá CALC karta pro sken potravin není.

<a id="symbol-2a244aff21109984"></a>
#### 1.6 Věta pro přetížení, bez spojení a nenalezeno (vykání)

**ID:** `SYMBOL-2a244aff21109984` · **Volání `test`:** ř. 106 · **Callback:** `106–129` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `⭐ věta: přetížení / bez spojení / nenalezeno (vykání)`

**Příprava:** Česká lokalizace `cs` z registrace `main`, kód 8594001234561 a stavy `PotravinaPodleKodu`: offline s přetížením, jen offline a bez příznaků.

**Požadovaný assert contract:** [`textNenalezenehoKodu`](../mobile/skener-potravin.md#symbol-51b54924d686fe19) vrátí pro přetížení přesnou větu „Databáze výrobků je teď přetížená. Zkuste to prosím za minutu, nebo zadejte hodnoty ručně.“, pro samotné offline text `barcodeOfflineNotCached(kod)` a jinak `barcodeNotFound(kod)`.

**Meze:** Jen čeština; texty bez spojení a nenalezeno se porovnávají s lokalizací, ne s pevným textem. Vazba: rozpoznání odpovědi serveru o přetížení databáze výrobků a volba věty jsou pravidla chybového stavu skenu, ne výpočet; přijatá CALC karta pro sken potravin není.

<a id="symbol-290d5594ccc16d42"></a>
#### 1.7 Anglický a slovenský text přetížení existuje a liší se od „nenalezeno“

**ID:** `SYMBOL-290d5594ccc16d42` · **Volání `test`:** ř. 131 · **Callback:** `131–137` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `en / sk překlad existuje a liší se od „nenalezeno"`

**Příprava:** Lokalizace `en` a `sk`.

**Požadovaný assert contract:** `barcodeDatabaseBusy` není prázdný a liší se od `barcodeNotFound` s kódem `1`.

**Meze:** Obsah překladu se nekontroluje. Vazba: případ ověřuje jen lokalizační texty; nejde o výpočet.

<a id="symbol-cfc96758ca79c340"></a>
#### 1.8 Skener nabízí u přetížení akci „Zadat ručně“ (textová kontrola zdroje)

**ID:** `SYMBOL-cfc96758ca79c340` · **Volání `test`:** ř. 139 · **Callback:** `140–148` · **Skupina:** [`main.@group:1`](#symbol-798348549cd77d54) · **Původní název:** `skener nabízí u přetížení stejnou akci „Zadat ručně" (statická kontrola zdrojáku)`

**Příprava:** Text souboru `lib/presentation/pages/food/barcode_scanner_page.dart` čtený za běhu (v tomto balíku nečten).

**Požadovaný assert contract:** Zápis `textNenalezenehoKodu(l10n, vysledek, barcode)` je v textu na pozici větší než 0, za ním následuje `l10n.barcodeEnterManually` a jejich vzdálenost je menší než 1200 znaků.

**Meze:** Jen textová kontrola zdroje, ne běh SnackBaru; že jde o tutéž akci jako u nenalezeno, dokládá jen blízkost zápisů. Vazba: případ je textová kontrola zdroje obrazovky skeneru; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-62bda8b2ed4e0e97"></a>
#### `_chyba`

**ID:** `SYMBOL-62bda8b2ed4e0e97` · **Umístění:** `20–31` · **Role:** pomocná definice

Vrátí `DioException` typu `badResponse` s požadavkem na cestu skenu kódu 8594001234561 a odpovědí se zadaným stavovým kódem a tělem. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1.1, 1.2, 1.3, 1.4, 1.5).

<a id="symbol-f37b69c26b1e11d5"></a>
#### `_najdi`

**ID:** `SYMBOL-f37b69c26b1e11d5` · **Umístění:** `41–48` · **Role:** pomocná definice

Zavolá [`najdiPotravinuPodleKodu`](../mobile/skener-potravin.md#symbol-9e492cdc492f9c08) pro kód 8594001234561 v režimu online se zdroji ze closure: server vyhodí zadanou chybu, telefon kód uložený nemá a uložení do telefonu nic nedělá. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 1.2, 1.4, 1.5).

<a id="symbol-db4230e95b4c07ce"></a>
#### `main`

**ID:** `SYMBOL-db4230e95b4c07ce` · **Umístění:** `50–150` · **Role:** registrační kořen

Registrační kořen: načte českou lokalizaci `cs`. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-798348549cd77d54"></a>
#### `main.@group:1`

**ID:** `SYMBOL-798348549cd77d54` · **Volání:** ř. 53 · **Umístění:** `53–149` · **Role:** registrační kořen

Skupina `U7-1 — 503 off_rate_limited u skenu` registruje 8 případů (č. 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8).

## Modul 2: `prostrik_auto_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/utils/prostrik_auto_2026_09_29_test.dart`

Případy ověřují pravidlo automatického prostřiku [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) bez databáze (skupina A), celou cestu skenu pera s dvojníkem nativního kanálu, [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d) a [`applyAutoPrimeAfterScan`](../mobile/pera-prostriky.md#symbol-933c14cd65a8c4d9) nad lokální databází Drift v paměti (skupina B), odeslání `is_prime` přes [`SyncService.pushInsulinDosesForTest`](../mobile/synchronizacni-sluzba.md#symbol-038a77e3a92de717) proti falešnému serveru v mocku Dio (skupina C), uložení nastavení u pera přes [`UserSettingsService.getPenAutoPrimeSettings`](../mobile/mistni-nastaveni.md#symbol-3e8a34adde746b57) s atrapou trezoru (skupina D) a widget [`PenAutoPrimeSection`](../mobile/pera-prostriky.md#symbol-9e6c74465f432588) s hláškou [`showAutoPrimeSnackBar`](../mobile/pen-sken-pomocne.md#symbol-4a12dbe49d689d1b) (skupina E). Hlavička (ř. 1–24) cituje rozhodnutí majitele z 29. 9. 2026 (výchozí vypnuto, nastavitelné u pera, nejvýš 2 U a do 5 min) a modelovou situaci prostřiku 2 U a dávky 1,5 U, kdy by IOB počítalo 3,5 U místo 1,5 U; věty o kódu před opravou jsou historické. Syntetická sériová čísla per se neopisují; případy je uvádějí jménem konstant `_peroA` a `_peroB`. Mock nastavení pochází ze sdíleného helperu `createMockUserSettingsService` mimo tento modul.

### Dohledatelné test cases

<a id="symbol-bc57d07b3205554e"></a>
#### 2.1 Vypnuté pravidlo (výchozí stav pera) nic neoznačí

**ID:** `SYMBOL-bc57d07b3205554e` · **Volání `test`:** ř. 129 · **Callback:** `129–136` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `vypnuto (výchozí stav pera) ⇒ nic se neoznačí`

**Příprava:** Kandidáti z [`_k`](#symbol-21db074c5e67fb28) s časy z [`_t`](#symbol-67541da2d6dc8b28): 2 U v 12:59:00 a 1,5 U v 12:59:40; nastavení `PenAutoPrimeSettings.off`.

**Požadovaný assert contract:** `PenAutoPrimeSettings.off.enabled` je `false` a [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) vrátí prázdnou množinu.

**Meze:** Zkouší se jediný pár záznamů. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-8fab0b863372ffe9"></a>
#### 2.2 Zapnuté pravidlo: 2 U a po 40 s 1,5 U, první záznam je prostřik

**ID:** `SYMBOL-8fab0b863372ffe9` · **Volání `test`:** ř. 138 · **Callback:** `138–144` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `⭐ zapnuto: 2 U + 1,5 U po 40 s ⇒ první je prostřik`

**Příprava:** Tytéž kandidáti z [`_k`](#symbol-21db074c5e67fb28) a [`_t`](#symbol-67541da2d6dc8b28); nastavení `_zapnuto` (výchozí hodnoty 2 U a 5 min).

**Požadovaný assert contract:** [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) vrátí `{1}` (místní ID prvního záznamu).

**Meze:** Zkouší se jediný pár. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-0a67ebcb8d9d9f4e"></a>
#### 2.3 2,5 U nad stropem 2 U se neoznačí

**ID:** `SYMBOL-0a67ebcb8d9d9f4e` · **Volání `test`:** ř. 146 · **Callback:** `146–152` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `2,5 U (nad stropem 2 U) ⇒ ne`

**Příprava:** Kandidáti 2,5 U v 12:59:00 a 4 U v 12:59:40 z [`_k`](#symbol-21db074c5e67fb28) a [`_t`](#symbol-67541da2d6dc8b28); `_zapnuto`.

**Požadovaný assert contract:** [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) vrátí prázdnou množinu.

**Meze:** Hranice přesně 2 U se zde nezkouší; dokládá ji případ 2.2. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-2068d13ae32b3859"></a>
#### 2.4 Další dávka po 6 min se nezapočte, přesně po 5 min ano

**ID:** `SYMBOL-2068d13ae32b3859` · **Volání `test`:** ř. 154 · **Callback:** `154–169` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `další dávka po 6 min ⇒ ne; přesně po 5 min ⇒ ano`

**Příprava:** Páry 2 U ve 12:00:00 a 4 U ve 12:06:00, resp. ve 12:05:00, z [`_k`](#symbol-21db074c5e67fb28) a [`_t`](#symbol-67541da2d6dc8b28); `_zapnuto`.

**Požadovaný assert contract:** Pro odstup 6 min vrátí [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) prázdnou množinu, pro odstup přesně 5 min `{1}`.

**Meze:** Hranice se zkouší jen na celých minutách. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-1ba40589c176e6f8"></a>
#### 2.5 Poslední záznam bez následujícího se neoznačí

**ID:** `SYMBOL-1ba40589c176e6f8` · **Volání `test`:** ř. 171 · **Callback:** `171–184` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `⛔ poslední záznam, za kterým nic nenásleduje ⇒ ne`

**Příprava:** Samotný záznam 2 U ve 12:00:00; pak 2 U ve 12:00:00 a 1 U ve 12:00:40; vše z [`_k`](#symbol-21db074c5e67fb28) a [`_t`](#symbol-67541da2d6dc8b28) s `_zapnuto`.

**Požadovaný assert contract:** Samotný záznam dá prázdnou množinu; v páru se označí jen první (`{1}`) a druhý malý záznam zůstává dávkou.

**Meze:** Zkouší se jediné pořadí. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-7c38f789bdccce4e"></a>
#### 2.6 Prostřik, prostřik (bublina) a dávka: označí se první 2 záznamy

**ID:** `SYMBOL-7c38f789bdccce4e` · **Volání `test`:** ř. 186 · **Callback:** `186–196` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `prostřik, prostřik (bublina), dávka ⇒ oba první`

**Příprava:** 2 U ve 12:00:00, 2 U ve 12:00:30 a 6 U ve 12:01:10 z [`_k`](#symbol-21db074c5e67fb28) a [`_t`](#symbol-67541da2d6dc8b28); `_zapnuto`.

**Požadovaný assert contract:** [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) vrátí `{1, 2}`.

**Meze:** Řetěz se zkouší jen s 3 záznamy. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-004a5a251b88fd0c"></a>
#### 2.7 Starý pár z dřívějších skenů ani vrácená dávka se neoznačí

**ID:** `SYMBOL-004a5a251b88fd0c` · **Volání `test`:** ř. 198 · **Callback:** `198–219` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `stará dvojice (oba z dřívějších skenů) ani vrácená dávka ⇒ ne`

**Příprava:** Pár 2 U a 4 U po 40 s: nejprve záznamy s `isNew: false` z [`_k`](#symbol-21db074c5e67fb28), podruhé nové záznamy s `revertedUuids` obsahujícím `uuid-1`; časy z [`_t`](#symbol-67541da2d6dc8b28), `_zapnuto`.

**Požadovaný assert contract:** Výsledek [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) je pokaždé prázdná množina.

**Meze:** „Už nikdy znovu neoznačit“ je jen důvod aserce; zkouší se jediné volání. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-19e361d70409ba11"></a>
#### 2.8 „Čekající“: starý malý záznam a nová dávka do okna se označí

**ID:** `SYMBOL-19e361d70409ba11` · **Volání `test`:** ř. 221 · **Callback:** `221–230` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `„čekající": starý malý záznam + NOVÁ dávka do okna ⇒ ano`

**Příprava:** Starý záznam 2 U ve 12:00:00 (`isNew: false`) a nový 4 U ve 12:00:40 z [`_k`](#symbol-21db074c5e67fb28) a [`_t`](#symbol-67541da2d6dc8b28); `_zapnuto`.

**Požadovaný assert contract:** [`findAutoPrimeIds`](../mobile/pera-prostriky.md#symbol-8a5701bafe990840) vrátí `{1}`.

**Meze:** Zkouší se jen nová následující dávka, ne nový malý záznam se starou dávkou. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-e2d7650ed7dc3586"></a>
#### 2.9 Vlastní nastavení 1 U / 3 min

**ID:** `SYMBOL-e2d7650ed7dc3586` · **Volání `test`:** ř. 232 · **Callback:** `232–259` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `vlastní nastavení 1 U / 3 min`

**Příprava:** Nastavení zapnuto s `maxPrimeU: 1` a `windowMinutes: 3`; páry 1,5 U a 4 U po 40 s, 1 U a 4 U po 2 min a 1 U a 4 U po 4 min z [`_k`](#symbol-21db074c5e67fb28) a [`_t`](#symbol-67541da2d6dc8b28).

**Požadovaný assert contract:** Výsledky jsou postupně prázdná množina, `{1}` a prázdná množina.

**Meze:** Hranice přesně 3 min se nezkouší. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md).

<a id="symbol-203737195f8b164f"></a>
#### 2.10 Meze nastavení 0,5–4 U po 0,5 U a 1–10 min; tolerantní JSON

**ID:** `SYMBOL-203737195f8b164f` · **Volání `test`:** ř. 261 · **Callback:** `261–277` · **Skupina:** [`main.@group:1`](#symbol-06e91557aa969598) · **Původní název:** `meze nastavení: 0,5–4 U po 0,5, 1–10 min; JSON tolerantní`

**Příprava:** Bez přípravy; pro převod do JSON a zpět nastavení zapnuto s 1,5 U a 3 min.

**Požadovaný assert contract:** [`PenAutoPrimeSettings.clampMaxPrimeU`](../mobile/nastaveni-prostriku.md#symbol-9fed6967e15ac2ba) dá pro 0,1 hodnotu 0,5, pro 9 hodnotu 4,0 a pro 1,3 hodnotu 1,5; [`PenAutoPrimeSettings.clampWindowMinutes`](../mobile/nastaveni-prostriku.md#symbol-8fa17ece9846fc9d) dá pro 0 hodnotu 1 a pro 60 hodnotu 10; [`PenAutoPrimeSettings.fromJson`](../mobile/nastaveni-prostriku.md#symbol-761b413e3e8a76f2) z prázdné mapy dá `PenAutoPrimeSettings.off` a z výsledku `toJson()` totéž nastavení.

**Meze:** Zaokrouhlení na krok 0,5 U se zkouší jediným vstupem 1,3. Vazba: [CALC-LOCAL-PRIME-NORMALIZATION](../../technika/mistni-nastaveni.md).

<a id="symbol-d0ff28c58d2805cc"></a>
#### 2.11 Tester: 2 U a 1,5 U u zapnutého pera; prostřik je mimo IOB

**ID:** `SYMBOL-d0ff28c58d2805cc` · **Volání `test`:** ř. 375 · **Callback:** `375–417` · **Skupina:** [`main.@group:2`](#symbol-b473c89470ca03af) · **Původní název:** `⭐ tester: 2 U + 1,5 U, pero ZAPNUTO ⇒ prostřik mimo IOB`

**Příprava:** Pero `_peroA` s `_zapnuto`; sken paměti 2 U v 12:59:00 a 1,5 U v 12:59:40 přes [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf); řádky z [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6); čas výpočtu IOB `po10min` (13:09:40).

**Požadovaný assert contract:** Řádky jsou 2: první má množství 2,0, `isPrime` `true` a `syncStatus` `pending`, druhý `isPrime` `false`. Výsledek pravidla má 1 značku s UUID prvního řádku a `fromEarlierScan` `false`; značka v mapě je `PenAutoPrimeMark.auto`. [`IobCalculator.calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) ze všech řádků se rovná IOB jen z druhého řádku a je menší než IOB, kde by první řádek nebyl prostřik. [`textProstrikuDavky`](../mobile/denik-helpery.md#symbol-f81779734e52162c) dá pro první řádek „prostřik (automaticky)“ a pro druhý `null`.

**Meze:** IOB se porovnává jen v jediném čase a bez konkrétní hodnoty v U; že nová dávka odejde rovnou s `is_prime`, je jen důvod aserce (odeslání ověřuje skupina C). Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-500a24e6b41a294e"></a>
#### 2.12 Vypnuté pero nic neoznačí (chování jako dřív)

**ID:** `SYMBOL-500a24e6b41a294e` · **Volání `test`:** ř. 419 · **Callback:** `419–424` · **Skupina:** [`main.@group:2`](#symbol-b473c89470ca03af) · **Původní název:** `vypnuto (výchozí) ⇒ nic se neoznačí — chování jako dřív`

**Příprava:** Bez nastavení pera; sken 2 U a 1,5 U přes [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf).

**Požadovaný assert contract:** Výsledek pravidla je prázdný, mezi řádky z [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6) není prostřik a mapa značek je prázdná.

**Meze:** Zkouší se jediný sken. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-a83eabc4de2a9133"></a>
#### 2.13 Jiné pero se nepočítá ani jako prostřik, ani jako následující dávka

**ID:** `SYMBOL-a83eabc4de2a9133` · **Volání `test`:** ř. 426 · **Callback:** `427–434` · **Skupina:** [`main.@group:2`](#symbol-b473c89470ca03af) · **Původní název:** `jiné pero ⇒ ne (ani jako prostřik, ani jako následující dávka)`

**Příprava:** `_peroA` i `_peroB` zapnuté; sken 2 U ve 12:00:00 z `_peroA` a 4 U ve 12:00:40 z `_peroB`, vše přes [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf).

**Požadovaný assert contract:** Výsledek pravidla u druhého skenu je prázdný a mezi řádky z [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6) není prostřik.

**Meze:** Výsledek prvního skenu se nekontroluje. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-077db4e0e407c166"></a>
#### 2.14 Ruční dávka se neoznačí ani nepočítá jako následující

**ID:** `SYMBOL-077db4e0e407c166` · **Volání `test`:** ř. 436 · **Callback:** `437–445` · **Skupina:** [`main.@group:2`](#symbol-b473c89470ca03af) · **Původní název:** `ruční dávka ⇒ ne (neoznačí se, ani nepočítá jako následující)`

**Příprava:** `_peroA` zapnuté; ruční dávky z [`main.@group:2.vlozRucniDavku`](#symbol-c7c50865a9af1e13) 2 U v 11:00:00 a 4 U ve 12:00:30; skeny pera přes [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf) se 4 U v 11:00:40 a pak se 4 U v 11:00:40 a 2 U ve 12:00:00.

**Požadovaný assert contract:** Výsledek pravidla u druhého skenu je prázdný a mezi řádky z [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6) není prostřik.

**Meze:** Výsledek prvního skenu se nekontroluje. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-6c5b29d9dc4e2efc"></a>
#### 2.15 „Čekající“: prostřik z konce skenu 1 se označí až ve skenu 2 a odeslaný řádek čeká na opravu

**ID:** `SYMBOL-6c5b29d9dc4e2efc` · **Volání `test`:** ř. 447 · **Callback:** `450–468` · **Skupina:** [`main.@group:2`](#symbol-b473c89470ca03af) · **Původní název:** `⭐ „čekající": prostřik byl posledním záznamem skenu 1, dávka až ve skenu 2 ⇒ označí se při skenu 2 (odeslaný řádek jako oprava)`

**Příprava:** `_peroA` zapnuté; sken 1 přes [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf) s 2 U ve 12:00:00; řádek se pak označí jako odeslaný (`markSynced` se `serverId` 77); sken 2 s 2 U ve 12:00:01 a 4 U ve 12:00:40.

**Požadovaný assert contract:** Po skenu 1 je výsledek pravidla prázdný a jediný řádek není prostřik. Ve skenu 2 je `newCount` 1 a výsledek pravidla má 1 značku s `fromEarlierScan` `true`; první řádek z [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6) je prostřik se stavem `InsulinDoseDao.stavCekaOprava`, druhý ne.

**Meze:** Hodnota stavu opravy se neporovnává s pevným textem; odeslání na server se zde nespouští. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md), [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state).

<a id="symbol-cdf08aac626d2c04"></a>
#### 2.16 „Vrátit“: dávka se vrátí do IOB a další sken ji znovu neoznačí

**ID:** `SYMBOL-cdf08aac626d2c04` · **Volání `test`:** ř. 470 · **Callback:** `471–500` · **Skupina:** [`main.@group:2`](#symbol-b473c89470ca03af) · **Původní název:** `⭐ „Vrátit" ⇒ dávka zpět v IOB; ani další sken ji znovu neoznačí`

**Příprava:** `_peroA` zapnuté; sken 2 U a 1,5 U přes [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf); [`undoAutoPrime`](../mobile/pera-prostriky.md#symbol-3132d8daf780697a) s jedinou značkou; pak sken 2 U ve 12:59:01, 1,5 U ve 12:59:41 a 3 U ve 13:30:00.

**Požadovaný assert contract:** `undoAutoPrime` vrátí `true`; první řádek z [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6) už není prostřik, IOB ze všech řádků v čase `po10min` je větší než IOB jen z druhého řádku a značka je `PenAutoPrimeMark.reverted`. Výsledek druhého skenu je prázdný a mezi řádky není prostřik.

**Meze:** Komentář ř. 489–491 vysvětluje volbu času třetí dávky mimo okno; jiný čas se nezkouší. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-abdba019087e029d"></a>
#### 2.17 M09 zůstává: stejné záznamy do minuty dají hlášku i označení

**ID:** `SYMBOL-abdba019087e029d` · **Volání `test`:** ř. 502 · **Callback:** `502–511` · **Skupina:** [`main.@group:2`](#symbol-b473c89470ca03af) · **Původní název:** `M09 zůstává: dva stejné do minuty ⇒ hláška i pravidlo`

**Příprava:** `_peroA` zapnuté; sken 2 U v 7:15:03 a 2 U v 7:15:40 přes [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf).

**Požadovaný assert contract:** `newCount` je 2, `showPrimeHint` `true` a výsledek pravidla má 1 značku; první řádek z [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6) je prostřik, druhý ne.

**Meze:** Text hlášky se nekontroluje. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-52a7278661e68175"></a>
#### 2.18 Nová dávka označená pravidlem jde při prvním odeslání s `is_prime=true`

**ID:** `SYMBOL-52a7278661e68175` · **Volání `test`:** ř. 643 · **Callback:** `644–665` · **Skupina:** [`main.@group:3`](#symbol-4709dcf0e28ce152) · **Původní název:** `⭐ nová dávka označená pravidlem ⇒ první push nese is_prime=true`

**Příprava:** Dávky z pera z [`main.@group:3.vlozZPera`](#symbol-b389ef99cc84ebf7) s klíči `prostrik` (2 U v 12:59:00) a `davka` (1,5 U v 12:59:40); [`applyAutoPrimeAfterScan`](../mobile/pera-prostriky.md#symbol-933c14cd65a8c4d9) s nastavením `_zapnuto` z mocku a vloženými dávkami z [`main.@group:3.davka`](#symbol-056660e7bd716748); pak [`SyncService.pushInsulinDosesForTest`](../mobile/synchronizacni-sluzba.md#symbol-038a77e3a92de717).

**Požadovaný assert contract:** Pravidlo vrátí 1 značku. V prvním odeslání z [`main.@group:3.odeslano`](#symbol-5317d2ca5bef0b5b) má `prostrik` `is_prime` `true` a `update_existing` `false` a `davka` má `is_prime` `false`; falešný server uloží `prostrik` s `is_prime` `true` a lokální řádek má po odeslání stav `synced`.

**Meze:** Že by server bez opravy počítal prostřik do IOB, je jen důvod aserce; serverový výpočet se nespouští. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state).

<a id="symbol-206d152a7520bed4"></a>
#### 2.19 Dříve odeslaný záznam dostane opravu `is_prime`; „Vrátit“ pošle `false`

**ID:** `SYMBOL-206d152a7520bed4` · **Volání `test`:** ř. 667 · **Callback:** `668–692` · **Skupina:** [`main.@group:3`](#symbol-4709dcf0e28ce152) · **Původní název:** `odeslaný záznam z dřívějška ⇒ oprava is_prime; „Vrátit" ⇒ false`

**Příprava:** `prostrik` 2 U ve 12:00:00 z [`main.@group:3.vlozZPera`](#symbol-b389ef99cc84ebf7) a odeslání; pak `davka` 4 U ve 12:00:40, [`applyAutoPrimeAfterScan`](../mobile/pera-prostriky.md#symbol-933c14cd65a8c4d9) s dávkou z [`main.@group:3.davka`](#symbol-056660e7bd716748) a druhé odeslání; nakonec [`undoAutoPrime`](../mobile/pera-prostriky.md#symbol-3132d8daf780697a) a třetí odeslání.

**Požadovaný assert contract:** Po prvním odeslání má server `is_prime` `false`; značka má `fromEarlierScan` `true`. Ve druhém odeslání z [`main.@group:3.odeslano`](#symbol-5317d2ca5bef0b5b) má `prostrik` `is_prime` `true` a `update_existing` `true` a server `true`; ve třetím `is_prime` `false` a server `false`.

**Meze:** Že server dávku po vrácení zase počítá do IOB, je jen důvod aserce. Vazba: [CALC-PEN-AUTO-PRIME](../../medicina/prostriky.md), [CALC-INSULIN-LOCAL-STATE](../../technika/inzulinove-davky-dao.md#calc-insulin-local-state).

<a id="symbol-3f6dcd7d82edc10a"></a>
#### 2.20 Výchozí stav je vypnuto a nastavení se uloží jen pro dané pero

**ID:** `SYMBOL-3f6dcd7d82edc10a` · **Volání `test`:** ř. 725 · **Callback:** `725–732` · **Skupina:** [`main.@group:4`](#symbol-6cb19d10d97d89e9) · **Původní název:** `⛔ výchozí = vypnuto; uloží se jen pro dané pero`

**Příprava:** `UserSettingsService` s atrapou trezoru ze `setUp` skupiny.

**Požadovaný assert contract:** [`UserSettingsService.getPenAutoPrimeSettings`](../mobile/mistni-nastaveni.md#symbol-3e8a34adde746b57) vrátí pro `_peroA` nejdřív `PenAutoPrimeSettings.off` a po [`UserSettingsService.setPenAutoPrimeSettings`](../mobile/mistni-nastaveni.md#symbol-e0edf4085e081c89) `_zapnuto`; pro `_peroB` dál `off`; trezor nemá klíč `pen_configs`.

**Meze:** Tvar uloženého záznamu se nekontroluje. Vazba: [CALC-LOCAL-PRIME-NORMALIZATION](../../technika/mistni-nastaveni.md).

<a id="symbol-d36d761b7a4c1cd8"></a>
#### 2.21 Smazání pera zapomene i nastavení prostřiku

**ID:** `SYMBOL-d36d761b7a4c1cd8` · **Volání `test`:** ř. 734 · **Callback:** `734–741` · **Skupina:** [`main.@group:4`](#symbol-6cb19d10d97d89e9) · **Původní název:** `smazání pera zapomene i nastavení prostřiku`

**Příprava:** Pero `_peroA` s názvem Fiasp přes `setPenConfigs`, nastavení `_zapnuto` a pak [`UserSettingsService.removePenConfig`](../mobile/mistni-nastaveni.md#symbol-98a0970898ca187a).

**Požadovaný assert contract:** Čtení nastavení pro `_peroA` vrátí `PenAutoPrimeSettings.off`.

**Meze:** Selhání úklidu se nezkouší. Vazba: [CALC-LOCAL-PRIME-NORMALIZATION](../../technika/mistni-nastaveni.md).

<a id="symbol-4ee9bc571cff374c"></a>
#### 2.22 Poškozený záznam znamená vypnuto

**ID:** `SYMBOL-4ee9bc571cff374c` · **Volání `test`:** ř. 743 · **Callback:** `743–746` · **Skupina:** [`main.@group:4`](#symbol-6cb19d10d97d89e9) · **Původní název:** `poškozený záznam ⇒ vypnuto (bezpečný směr)`

**Příprava:** Trezor s klíčem `pen_auto_prime` a neplatným JSON `{nesmysl`.

**Požadovaný assert contract:** Čtení nastavení pro `_peroA` vrátí `PenAutoPrimeSettings.off`.

**Meze:** „Bezpečný směr“ je jen v názvu; zkouší se jediný tvar poškození. Vazba: [CALC-LOCAL-PRIME-NORMALIZATION](../../technika/mistni-nastaveni.md).

<a id="symbol-8b63b8e83a2a4658"></a>
#### 2.23 Značek dávek je nejvýš `PenAutoPrimeMark.maxEntries` a nejstarší odpadne

**ID:** `SYMBOL-8b63b8e83a2a4658` · **Volání `test`:** ř. 748 · **Callback:** `748–758` · **Skupina:** [`main.@group:4`](#symbol-6cb19d10d97d89e9) · **Původní název:** `značky dávek: nejvýš 500, nejstarší pryč`

**Příprava:** Postupně `maxEntries + 3` značek `auto` pro UUID `u0`, `u1` a další přes [`UserSettingsService.setPenAutoPrimeMark`](../mobile/mistni-nastaveni.md#symbol-58b27b08178b1a2e); nakonec smazání značky `u502` hodnotou `null`.

**Požadovaný assert contract:** [`UserSettingsService.getPenAutoPrimeMarks`](../mobile/mistni-nastaveni.md#symbol-aca9aa2f4a950d3e) vrátí přesně `maxEntries` značek bez `u0` a se značkou `auto` pro poslední UUID; po smazání `u502` mapa tento klíč nemá.

**Meze:** Že `maxEntries` je 500, uvádí jen název; aserce počítají s konstantou a jen smazání používá pevný klíč `u502`. Vazba: případ ověřuje strop počtu značek dávek v úložišti; karta normalizace popisuje jen nastavení pravidla, ne značky.

<a id="symbol-abc8afe58d21155a"></a>
#### 2.24 Sekce pera: vypnuto, zapnutí, 2 U / 5 min a tlačítka +/−

**ID:** `SYMBOL-abc8afe58d21155a` · **Volání `testWidgets`:** ř. 770 · **Callback:** `771–801` · **Skupina:** [`main.@group:5`](#symbol-a044aeda6f281cac) · **Původní název:** `sekce pera: vypnuto ⇒ zapnout ⇒ 2 U / 5 min, +/−`

**Příprava:** Widget [`PenAutoPrimeSection`](../mobile/pera-prostriky.md#symbol-9e6c74465f432588) v [`main.@group:5.app`](#symbol-a0c393dd9d4b09f2) uvnitř `StatefulBuilder`, výchozí hodnota `PenAutoPrimeSettings.off`; klepnutí na přepínač, na plus u limitu a na minus u okna.

**Požadovaný assert contract:** Na začátku je vidět text „Automaticky rozpoznat prostřik“ a pole limitu chybí. Po zapnutí je hodnota zapnutá a jsou vidět „2 U“ a „5 min“; po plus je limit 2,5 a text „2,5 U“; po minus je okno 4 a text „4 min“.

**Meze:** Zkouší se jen jeden krok u každého tlačítka; spodní meze se nezkoušejí. Vazba: [CALC-LOCAL-PRIME-NORMALIZATION](../../technika/mistni-nastaveni.md).

<a id="symbol-70e1060e238d248e"></a>
#### 2.25 Na mezi 4 U je tlačítko plus zakázané

**ID:** `SYMBOL-70e1060e238d248e` · **Volání `testWidgets`:** ř. 803 · **Callback:** `803–816` · **Skupina:** [`main.@group:5`](#symbol-a044aeda6f281cac) · **Původní název:** `sekce pera: na mezi 4 U je + zakázané`

**Příprava:** [`PenAutoPrimeSection`](../mobile/pera-prostriky.md#symbol-9e6c74465f432588) v [`main.@group:5.app`](#symbol-a0c393dd9d4b09f2) s nastavením zapnuto a `maxPrimeU: 4`.

**Požadovaný assert contract:** Tlačítko `pen_auto_prime_max_plus` má `onPressed` `null`.

**Meze:** Horní mez okna se nezkouší. Vazba: [CALC-LOCAL-PRIME-NORMALIZATION](../../technika/mistni-nastaveni.md).

<a id="symbol-db0b1b98df220470"></a>
#### 2.26 Hláška po skenu: text a tlačítko „Vrátit“

**ID:** `SYMBOL-db0b1b98df220470` · **Volání `testWidgets`:** ř. 818 · **Callback:** `818–848` · **Skupina:** [`main.@group:5`](#symbol-a044aeda6f281cac) · **Původní název:** `hláška po skenu: text + tlačítko „Vrátit"`

**Příprava:** Prázdná aplikace z [`main.@group:5.app`](#symbol-a0c393dd9d4b09f2); [`showAutoPrimeSnackBar`](../mobile/pen-sken-pomocne.md#symbol-4a12dbe49d689d1b) s jedinou značkou 2 U z 29. 9. 2026 12:59 pro `_peroA`.

**Požadovaný assert contract:** Je vidět text „První záznam (2 U, 12:59) označen jako prostřik.“ a tlačítko „Vrátit“; na konci se SnackBar odstraní.

**Meze:** Akce tlačítka „Vrátit“ se neklepne. Vazba: případ ověřuje jen text a formát hlášky; nejde o výpočet.

<a id="symbol-a5a9faeecbc3bcbb"></a>
#### 2.27 Formát množství: 2, 1,5 (cs a sk) a 1.5 (en)

**ID:** `SYMBOL-a5a9faeecbc3bcbb` · **Volání `test`:** ř. 850 · **Callback:** `850–855` · **Skupina:** [`main.@group:5`](#symbol-a044aeda6f281cac) · **Původní název:** `formát množství: 2 / 1,5 (cs) / 1.5 (en)`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** [`formatAutoPrimeUnits`](../mobile/pen-sken-pomocne.md#symbol-4d2e868da187671d) vrátí pro 2 v `cs` text `2`, pro 1,5 v `cs` i `sk` text `1,5` a v `en` text `1.5`.

**Meze:** Jiná množství se nezkoušejí. Vazba: případ ověřuje jen text a formát hlášky; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-cadf11d2e202ecde"></a>
#### `MockDio`

**ID:** `SYMBOL-cadf11d2e202ecde` · **Umístění:** `61` · **Role:** atrapa nebo třída na oko

Mock `Dio` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-4709dcf0e28ce152), [`main.@group:3.@setUp:1`](#symbol-9408247db875b78e).

<a id="symbol-1ebcad5c93df1e0d"></a>
#### `MockConnectivityService`

**ID:** `SYMBOL-1ebcad5c93df1e0d` · **Umístění:** `63` · **Role:** atrapa nebo třída na oko

Mock `ConnectivityService` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:3.@setUp:1`](#symbol-9408247db875b78e).

<a id="symbol-31e9e723fd68797c"></a>
#### `MockFlutterSecureStorage`

**ID:** `SYMBOL-31e9e723fd68797c` · **Umístění:** `65` · **Role:** atrapa nebo třída na oko

Mock `FlutterSecureStorage` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:4.@setUp:1`](#symbol-7c211e850d904e2a).

<a id="symbol-f172e4bca897751d"></a>
#### `FakeRequestOptions`

**ID:** `SYMBOL-f172e4bca897751d` · **Umístění:** `67` · **Role:** atrapa nebo třída na oko

Fake `RequestOptions` z mocktail, jen náhradní hodnota pro `registerFallbackValue`. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUpAll:1`](#symbol-82e1f9e3d5e486d5).

<a id="symbol-67541da2d6dc8b28"></a>
#### `_t`

**ID:** `SYMBOL-67541da2d6dc8b28` · **Umístění:** `75` · **Role:** pomocná definice

Vrátí čas UTC 29. 9. 2026 v zadané hodině, minutě a sekundě. Podle výskytu jména ve zdroji ho používá 18 z 27 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.11, 2.12, 2.13, 2.14, 2.15, 2.16, 2.17, 2.18, 2.19); dále registrace [`main.@group:2`](#symbol-b473c89470ca03af).

<a id="symbol-04a4fab610577478"></a>
#### `_pametPera`

**ID:** `SYMBOL-04a4fab610577478` · **Umístění:** `80–98` · **Role:** pomocná definice

Doc komentář na ř. 80, deklarace na ř. 81: složí JSON paměti pera ve tvaru nativního pluginu: model NovoPen Echo Plus, zadané sériové číslo a dávky seřazené od nejnovější (čas v milisekundách a množství v U). Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nepoužívá přímo; používají ho helper [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf), registrace [`main.@group:2.@setUp:1`](#symbol-059209a377f13dba).

<a id="symbol-fe6b521cedac16d9"></a>
#### `_messenger`

**ID:** `SYMBOL-fe6b521cedac16d9` · **Umístění:** `100–101` · **Role:** pomocná definice

Getter nejvyšší úrovně: vrátí testovací `defaultBinaryMessenger` vazby. Podle výskytu jména ve zdroji ho žádný z 27 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2.@setUp:1`](#symbol-059209a377f13dba), [`main.@group:2.@tearDown:1`](#symbol-f60765eb765eaf79).

<a id="symbol-21db074c5e67fb28"></a>
#### `_k`

**ID:** `SYMBOL-21db074c5e67fb28` · **Umístění:** `103–117` · **Role:** pomocná definice

Vrátí kandidáta [`PenPrimeCandidate`](../mobile/pera-prostriky.md#symbol-7830944027d14a71) se zadaným místním ID, UUID `uuid-$id`, časem a množstvím a s příznaky `isNew` (výchozí `true`) a `isPrime` (výchozí `false`). Podle výskytu jména ve zdroji ho používá 9 z 27 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9).

<a id="symbol-bc7a35f3d272aac8"></a>
#### `main`

**ID:** `SYMBOL-bc7a35f3d272aac8` · **Umístění:** `119–857` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a vypne varování Drift o více databázích. Lokální `void main()` registruje `setUpAll` a 5 skupin; volajícím je testovací framework.

<a id="symbol-82e1f9e3d5e486d5"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-82e1f9e3d5e486d5` · **Volání:** ř. 123 · **Umístění:** `123–125` · **Role:** registrační kořen

Jednou před případy zaregistruje náhradní hodnotu `FakeRequestOptions` pro mocktail.

<a id="symbol-06e91557aa969598"></a>
#### `main.@group:1`

**ID:** `SYMBOL-06e91557aa969598` · **Volání:** ř. 128 · **Umístění:** `128–278` · **Role:** registrační kořen

Skupina `A — pravidlo (bez DB)` registruje 10 případů (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10).

<a id="symbol-b473c89470ca03af"></a>
#### `main.@group:2`

**ID:** `SYMBOL-b473c89470ca03af` · **Volání:** ř. 281 · **Umístění:** `281–512` · **Role:** registrační kořen

Skupina `B — sken pera → import → pravidlo (in-memory Drift)` registruje `setUp`, `tearDown` a 7 případů (č. 2.11, 2.12, 2.13, 2.14, 2.15, 2.16, 2.17) a definuje lokální funkce [`main.@group:2.naskenuj`](#symbol-2eca4e18256deecf), [`main.@group:2.radky`](#symbol-1145bbbd5999c4e6), [`main.@group:2.vlozRucniDavku`](#symbol-c7c50865a9af1e13). Proměnná skupiny `po10min` (13:09:40 z [`_t`](#symbol-67541da2d6dc8b28)) je čas výpočtu IOB.

<a id="symbol-059209a377f13dba"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-059209a377f13dba` · **Volání:** ř. 289 · **Umístění:** `289–321` · **Role:** registrační kořen

Před každým případem skupiny otevře Drift v paměti, vezme DAO dávek, nastaví odpověď pera na prázdnou paměť `_peroA` z [`_pametPera`](#symbol-04a4fab610577478), přes [`_messenger`](#symbol-fe6b521cedac16d9) nasadí dvojníka kanálu `com.glucobite/novopen`, vynuluje mapy nastavení a značek a sestaví mock nastavení, jehož čtení a zápisy pracují s těmito mapami.

<a id="symbol-f60765eb765eaf79"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-f60765eb765eaf79` · **Volání:** ř. 323 · **Umístění:** `323–326` · **Role:** registrační kořen

Po každém případu odebere dvojníka kanálu přes [`_messenger`](#symbol-fe6b521cedac16d9) a zavře databázi.

<a id="symbol-2eca4e18256deecf"></a>
#### `main.@group:2.naskenuj`

**ID:** `SYMBOL-2eca4e18256deecf` · **Umístění:** `330–345` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-b473c89470ca03af)

Lokální funkce skupiny: nastaví odpověď pera na paměť z [`_pametPera`](#symbol-04a4fab610577478), přečte dávky přes [`NovoPen6NfcDriver.readDoses`](../mobile/novopen-nfc-driver.md#symbol-59e76afa465322db), vloží je [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d) pro uživatele 1 a na vložené použije [`applyAutoPrimeAfterScan`](../mobile/pera-prostriky.md#symbol-933c14cd65a8c4d9); vrátí výsledek importu a seznam značek. Doc komentář (ř. 328–329) cestu přirovnává k `_PenScanSheetState._startScan`; je to tvrzení autora testu. Podle výskytu jména ve zdroji ho používá 7 z 27 případů modulu (č. 2.11, 2.12, 2.13, 2.14, 2.15, 2.16, 2.17).

<a id="symbol-1145bbbd5999c4e6"></a>
#### `main.@group:2.radky`

**ID:** `SYMBOL-1145bbbd5999c4e6` · **Umístění:** `347–353` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-b473c89470ca03af)

Lokální funkce skupiny: vrátí řádky dávek z DAO od 28. 9. do 30. 9. 2026 seřazené podle času. Podle výskytu jména ve zdroji ho používá 7 z 27 případů modulu (č. 2.11, 2.12, 2.13, 2.14, 2.15, 2.16, 2.17).

<a id="symbol-c7c50865a9af1e13"></a>
#### `main.@group:2.vlozRucniDavku`

**ID:** `SYMBOL-c7c50865a9af1e13` · **Umístění:** `355–371` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-b473c89470ca03af)

Lokální funkce skupiny: vloží ruční dávku rychlého inzulinu NovoRapid (zdroj `manual`, stav `pending`) se zadaným časem a množstvím v U; UUID i klíč mají předponu `rucni-` a čas v milisekundách. Podle výskytu jména ve zdroji ho používá 1 z 27 případů modulu (č. 2.14).

<a id="symbol-4709dcf0e28ce152"></a>
#### `main.@group:3`

**ID:** `SYMBOL-4709dcf0e28ce152` · **Volání:** ř. 515 · **Umístění:** `515–693` · **Role:** registrační kořen

Skupina `C — sync posílá is_prime` registruje `setUp`, `tearDown` a 2 případy (č. 2.18, 2.19) a definuje lokální funkce [`main.@group:3.vlozZPera`](#symbol-b389ef99cc84ebf7), [`main.@group:3.davka`](#symbol-056660e7bd716748), [`main.@group:3.odeslano`](#symbol-5317d2ca5bef0b5b). Komentář ř. 542–543 popisuje kontrakt falešného serveru podle serverové služby dávek (serverový soubor se nečetl).

<a id="symbol-9408247db875b78e"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-9408247db875b78e` · **Volání:** ř. 524 · **Umístění:** `524–602` · **Role:** registrační kořen

Před každým případem skupiny vynuluje předvolby, otevře Drift v paměti, sestaví `InsulinDoseDao`, mock Dio, mock připojení (online, bez změn), falešný server (mapa podle klíče idempotence) a seznam odeslaných těl, mock nastavení s `_zapnuto` a nad nimi `SyncService`.

<a id="symbol-899f88e171dc952a"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-899f88e171dc952a` · **Volání:** ř. 604 · **Umístění:** `604–607` · **Role:** registrační kořen

Po každém případu ukončí `SyncService` a zavře databázi.

<a id="symbol-b389ef99cc84ebf7"></a>
#### `main.@group:3.vlozZPera`

**ID:** `SYMBOL-b389ef99cc84ebf7` · **Umístění:** `609–626` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-4709dcf0e28ce152)

Lokální funkce skupiny: vloží dávku z pera `novopen6` (`_peroA`, NovoRapid, stav `pending`) se zadaným klíčem, časem a množstvím; UUID je `uuid-` a klíč. Podle výskytu jména ve zdroji ho používají 2 z 27 případů modulu (č. 2.18, 2.19).

<a id="symbol-056660e7bd716748"></a>
#### `main.@group:3.davka`

**ID:** `SYMBOL-056660e7bd716748` · **Umístění:** `628–636` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-4709dcf0e28ce152)

Lokální funkce skupiny: vrátí `InsulinDose` z pera `novopen6` (`_peroA`, NovoRapid) se zadaným klíčem, časem a množstvím. Podle výskytu jména ve zdroji ho používají 2 z 27 případů modulu (č. 2.18, 2.19).

<a id="symbol-5317d2ca5bef0b5b"></a>
#### `main.@group:3.odeslano`

**ID:** `SYMBOL-5317d2ca5bef0b5b` · **Umístění:** `638–641` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-4709dcf0e28ce152)

Lokální funkce skupiny: z odeslaného těla se zadaným pořadím vrátí jedinou dávku se zadaným klíčem idempotence. Podle výskytu jména ve zdroji ho používají 2 z 27 případů modulu (č. 2.18, 2.19).

<a id="symbol-6cb19d10d97d89e9"></a>
#### `main.@group:4`

**ID:** `SYMBOL-6cb19d10d97d89e9` · **Volání:** ř. 696 · **Umístění:** `696–759` · **Role:** registrační kořen

Skupina `D — uložení nastavení per pero (secure storage)` registruje `setUp` a 4 případy (č. 2.20, 2.21, 2.22, 2.23).

<a id="symbol-7c211e850d904e2a"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-7c211e850d904e2a` · **Volání:** ř. 700 · **Umístění:** `700–723` · **Role:** registrační kořen

Před každým případem skupiny vytvoří prázdný trezor (mapa) a atrapu `FlutterSecureStorage`, jejíž čtení, zápis a mazání pracují s trezorem, a sestaví `UserSettingsService`.

<a id="symbol-a044aeda6f281cac"></a>
#### `main.@group:5`

**ID:** `SYMBOL-a044aeda6f281cac` · **Volání:** ř. 762 · **Umístění:** `762–856` · **Role:** registrační kořen

Skupina `E — UI: přepínač u pera a hláška s „Vrátit"` registruje 4 případy (č. 2.24, 2.25, 2.26, 2.27) a definuje lokální funkci [`main.@group:5.app`](#symbol-a0c393dd9d4b09f2).

<a id="symbol-a0c393dd9d4b09f2"></a>
#### `main.@group:5.app`

**ID:** `SYMBOL-a0c393dd9d4b09f2` · **Umístění:** `763–768` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-a044aeda6f281cac)

Lokální funkce skupiny: zabalí widget do `MaterialApp` s češtinou, lokalizacemi a posouvatelným `Scaffold`. Podle výskytu jména ve zdroji ho používají 3 z 27 případů modulu (č. 2.24, 2.25, 2.26).

## Modul 3: `sken_pera_prostrik_2026_09_25_test.dart`

**Zdroj:** `mobile/test/presentation/utils/sken_pera_prostrik_2026_09_25_test.dart`

Případy ověřují klíč dávky z pera [`NovoPen6NfcDriver.idempotencyKeyFor`](../mobile/novopen-nfc-driver.md#symbol-09edba280139e234) a [`NovoPen6NfcDriver.idempotencyKeysForScan`](../mobile/novopen-nfc-driver.md#symbol-5f985f333913e680) proti ručně přepsanému starému klíči [`_staryKlic`](#symbol-b6b4f1c7a95e7e48) (skupina A), celou cestu skenu s dvojníkem nativního kanálu přes [`NovoPen6NfcDriver.readDoses`](../mobile/novopen-nfc-driver.md#symbol-59e76afa465322db) a [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d) nad Drift v paměti (skupina B) a rušení nativního čtení panelem [`showPenScanSheet`](../mobile/pen-sken-panel.md#symbol-fef66617ec38c7ba) (skupina C). Hlavička (ř. 1–26) cituje rozhodnutí majitele Q7 B a K2-6 a záměr M16; věty o kódu před opravou (minutový klíč, zahození druhého záznamu, nezastavené nativní čtení) jsou historické. Syntetické sériové číslo pera se neopisuje; případy ho uvádějí jménem konstanty `_serial`. Mock nastavení ve skupině C pochází ze sdíleného helperu `createMockUserSettingsService` mimo tento modul.

### Dohledatelné test cases

<a id="symbol-0a5b15c9321d6feb"></a>
#### 3.1 První výskyt dávky má starý klíč (zpětná kompatibilita)

**ID:** `SYMBOL-0a5b15c9321d6feb` · **Volání `test`:** ř. 98 · **Callback:** `98–110` · **Skupina:** [`main.@group:1`](#symbol-e2350921fd2d4777) · **Původní název:** `1. výskyt má ⭐ STARÝ klíč (zpětná kompatibilita)`

**Příprava:** Čas 12:00:10 z [`_t`](#symbol-797ab43882e25d81), `_serial` a 2 U.

**Požadovaný assert contract:** [`NovoPen6NfcDriver.idempotencyKeyFor`](../mobile/novopen-nfc-driver.md#symbol-09edba280139e234) vrátí stejný klíč jako [`_staryKlic`](#symbol-b6b4f1c7a95e7e48) pro tytéž vstupy.

**Meze:** Zkouší se jediný čas; že by jiný klíč zdvojil dávky na serveru, je jen důvod aserce. Vazba: klíč idempotence skládá driver pera; žádná přijatá CALC karta tento výpočet klíče nepopisuje (karta importu klíč jen přebírá).

<a id="symbol-a27612c139f08375"></a>
#### 3.2 Prostřik a dávka 2 U v jedné minutě mají různé klíče; opakovaný sken dá tytéž

**ID:** `SYMBOL-a27612c139f08375` · **Volání `test`:** ř. 112 · **Callback:** `113–128` · **Skupina:** [`main.@group:1`](#symbol-e2350921fd2d4777) · **Původní název:** `prostřik a dávka 2 U v jedné minutě ⇒ RŮZNÉ klíče; re-sken ⇒ stejné`

**Příprava:** Sken s dávkami 2 U ve 12:00:50 a ve 12:00:10 (od nejnovější); opakovaný sken s posunem +1,5 s; časy z [`_t`](#symbol-797ab43882e25d81).

**Požadovaný assert contract:** Klíče prvního skenu se liší; starší záznam (12:00:10) má starý klíč z [`_staryKlic`](#symbol-b6b4f1c7a95e7e48); klíče opakovaného skenu se rovnají klíčům prvního.

**Meze:** Zkouší se jediný posun. Vazba: klíč idempotence skládá driver pera; žádná přijatá CALC karta tento výpočet klíče nepopisuje (karta importu klíč jen přebírá).

<a id="symbol-30b311b23d34e4c6"></a>
#### 3.3 M09: 2 U ve 12:00:10 a 2 U ve 12:00:50 dají 2 řádky a hlášku

**ID:** `SYMBOL-30b311b23d34e4c6` · **Volání `test`:** ř. 200 · **Callback:** `200–215` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `⭐ M09: [12:00:10 2 U, 12:00:50 2 U] ⇒ DVA řádky + hláška`

**Příprava:** Sken paměti přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** `newCount` je 2, řádků z [`main.@group:2.radky`](#symbol-7ab51b0b933eb568) je 2 a `showPrimeHint` je `true`; česká hláška `penScanPrimeHint` obsahuje „prostřik“.

**Meze:** Celé znění hlášky se nekontroluje. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-ba3f0405f98abf8d"></a>
#### 3.4 M09: opakovaný sken téže paměti s posunem 1–2 s nic nepřidá

**ID:** `SYMBOL-ba3f0405f98abf8d` · **Volání `test`:** ř. 217 · **Callback:** `217–228` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `⭐ M09: re-sken téže paměti s jitterem 1–2 s ⇒ nic nového`

**Příprava:** Sken 2 U ve 12:00:10 a 12:00:50; pak sken s posunem +1,5 s a sken s posunem −2 s (12:00:08 a 12:00:48); vše přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** Druhý sken má `newCount` 0 a `dupCount` 2, třetí `newCount` 0; řádků z [`main.@group:2.radky`](#symbol-7ab51b0b933eb568) je 2.

**Meze:** Výsledek prvního skenu se nekontroluje. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-6c21b9d1e3a2eb36"></a>
#### 3.5 M09: posun přes hranici minuty nic nepřidá

**ID:** `SYMBOL-6c21b9d1e3a2eb36` · **Volání `test`:** ř. 230 · **Callback:** `230–236` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `⭐ M09: jitter přes hranici minuty ⇒ nic nového`

**Příprava:** Sken 2 U ve 12:00:10 a 12:00:59, pak s posunem +2 s (12:00:12 a 12:01:01); vše přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** Druhý sken má `newCount` 0 a řádků z [`main.@group:2.radky`](#symbol-7ab51b0b933eb568) je 2.

**Meze:** Zkouší se jen posun +2 s. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-79710a2c10d7baf9"></a>
#### 3.6 K2-6: prostřiky 2 U do 30 s dají 2 záznamy

**ID:** `SYMBOL-79710a2c10d7baf9` · **Volání `test`:** ř. 238 · **Callback:** `239–243` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `⭐ K2-6 (bezpečný test z R1): dva prostřiky 2 U do 30 s ⇒ 2 záznamy`

**Příprava:** Sken 2 U v 7:15:03 a 2 U v 7:15:29 přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** `newCount` je 2 a řádků z [`main.@group:2.radky`](#symbol-7ab51b0b933eb568) je 2.

**Meze:** „Bezpečný test z R1“ je jen v názvu. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-fc20e34a6dee82ff"></a>
#### 3.7 Dávky uložené starým klíčem se nezdvojí

**ID:** `SYMBOL-fc20e34a6dee82ff` · **Volání `test`:** ř. 245 · **Callback:** `246–260` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `⭐ zpětná kompatibilita: dávky uložené STARÝM klíčem se nezdvojí`

**Příprava:** Staré řádky z [`main.@group:2.vlozStaryRadek`](#symbol-961e1f0462fb46ac) (8 U v 7:30:20, 2 U ve 12:00:50 a 5 U v 18:45:05) a opakovaný sken s posunem +1 s přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** `newCount` je 0 a řádků z [`main.@group:2.radky`](#symbol-7ab51b0b933eb568) je 3.

**Meze:** Zkouší se jen posun +1 s. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-dd31bf523157fe5b"></a>
#### 3.8 Prostřik spolknutý starým kódem se opakovaným skenem vrátí jako řádek, podruhé už nic

**ID:** `SYMBOL-dd31bf523157fe5b` · **Volání `test`:** ř. 262 · **Callback:** `264–276` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `starý kód prostřik „spolkl" ⇒ re-sken ho vrátí jako řádek (nic nezmizí potichu), re-sken podruhé už nic`

**Příprava:** Starý řádek 2 U ve 12:00:50 z [`main.@group:2.vlozStaryRadek`](#symbol-961e1f0462fb46ac); sken 2 U ve 12:00:10 a 12:00:51, pak ve 12:00:11 a 12:00:52; skeny přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** První sken má `newCount` 1 a `showPrimeHint` `true` a řádků z [`main.@group:2.radky`](#symbol-7ab51b0b933eb568) je 2; druhý sken má `newCount` 0 a řádků je dál 2.

**Meze:** „Nic nezmizí potichu“ je jen v názvu. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-55d3e2311e1d9e63"></a>
#### 3.9 Přírůstkový sken: dřívější prostřik a nová dávka 2 U se uloží

**ID:** `SYMBOL-55d3e2311e1d9e63` · **Volání `test`:** ř. 278 · **Callback:** `279–289` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `přírůstkový sken: prostřik z dřívějška + nová dávka 2 U ⇒ uloží se`

**Příprava:** Sken 2 U ve 12:00:10, pak sken 2 U ve 12:00:11 a 12:00:51; skeny přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** Druhý sken má `newCount` 1 a `showPrimeHint` `true`; řádků z [`main.@group:2.radky`](#symbol-7ab51b0b933eb568) je 2.

**Meze:** Komentář o hledání sousedů ±90 s popisuje kód před opravou. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-7a225855bf64a887"></a>
#### 3.10 Prostřik už označený jako `isPrime`: nová dávka bez hlášky

**ID:** `SYMBOL-7a225855bf64a887` · **Volání `test`:** ř. 291 · **Callback:** `291–296` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `prostřik už označený (isPrime) ⇒ nová dávka bez hlášky`

**Příprava:** Starý řádek 2 U ve 12:00:10 s příznakem prostřiku z [`main.@group:2.vlozStaryRadek`](#symbol-961e1f0462fb46ac); sken ve 12:00:11 a 12:00:51 přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** `newCount` je 1 a `showPrimeHint` `false`.

**Meze:** Řádky se nepočítají. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-62c8e90873406514"></a>
#### 3.11 Smazaná dávka (tombstone) se opakovaným skenem nevzkřísí

**ID:** `SYMBOL-62c8e90873406514` · **Volání `test`:** ř. 298 · **Callback:** `298–303` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `smazaná dávka (tombstone) se re-skenem NEvzkřísí`

**Příprava:** Smazaný starý řádek 4 U v 9:00:30 z [`main.@group:2.vlozStaryRadek`](#symbol-961e1f0462fb46ac); sken téže dávky přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** `newCount` je 0 a `dupCount` 1.

**Meze:** Že řádek zůstane smazaný, se nekontroluje. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-c71dd6833f8741c6"></a>
#### 3.12 Různá množství do minuty dají 2 řádky bez hlášky

**ID:** `SYMBOL-c71dd6833f8741c6` · **Volání `test`:** ř. 305 · **Callback:** `305–309` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `různé množství do minuty ⇒ 2 řádky bez hlášky (jako dřív)`

**Příprava:** Sken 2 U ve 12:00:10 a 6 U ve 12:00:40 přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** `newCount` je 2 a `showPrimeHint` `false`.

**Meze:** Řádky se nepočítají; „jako dřív“ je jen v názvu. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-8ce98ce667a91884"></a>
#### 3.13 M16 (záměr): po 5 známých záznamech za sebou čtení skončí

**ID:** `SYMBOL-8ce98ce667a91884` · **Volání `test`:** ř. 311 · **Callback:** `311–323` · **Skupina:** [`main.@group:2`](#symbol-3dbc638cf566da7a) · **Původní název:** `⛔ M16 (záměr): po 5 známých za sebou se skončí`

**Příprava:** Staré řádky 3 U ve 13:00 až 17:00 z [`main.@group:2.vlozStaryRadek`](#symbol-961e1f0462fb46ac); sken s nejstarší dávkou 7 U v 8:00 navíc přes [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90).

**Požadovaný assert contract:** `dupCount` je 5 a `newCount` 0 (nejstarší dávka se neuloží).

**Meze:** Že je to záměr majitele, je jen v názvu a důvodu aserce; zkouší se jediná délka paměti. Vazba: [CALC-PEN-IMPORT-DEDUP](../../medicina/import-pameti-pera.md).

<a id="symbol-378bf3a44e99700c"></a>
#### 3.14 Zavření panelu během čtení zavolá `stopNovoPenScan`

**ID:** `SYMBOL-378bf3a44e99700c` · **Volání `testWidgets`:** ř. 392 · **Callback:** `392–403` · **Skupina:** [`main.@group:3`](#symbol-bc6660fecabcc9f5) · **Původní název:** `zavření sheetu během čtení ⇒ stopNovoPenScan`

**Příprava:** Panel otevřený přes [`main.@group:3.otevriSken`](#symbol-e9b1483b4baf832b); dvojník kanálu ze `setUp` skupiny.

**Požadovaný assert contract:** Po otevření volání obsahují `startNovoPenScan` a ne `stopNovoPenScan`; po zavření panelu (`Navigator.pop`) a 1 s obsahují `stopNovoPenScan`.

**Meze:** Nativní plugin se nespouští; dvojník jen napodobuje `ALREADY_SCANNING` a `SCAN_CANCELLED`. Vazba: případ ověřuje volání kanálu panelu proti dvojníkovi nativního pluginu; nativní karty zrušení čtení se zde nespouštějí a jiná CALC karta pro panel není.

<a id="symbol-47ee5ae542f9bb27"></a>
#### 3.15 Po 90 s bez pera stop a žádný automatický nový start

**ID:** `SYMBOL-47ee5ae542f9bb27` · **Volání `testWidgets`:** ř. 408 · **Callback:** `409–433` · **Skupina:** [`main.@group:3`](#symbol-bc6660fecabcc9f5) · **Původní název:** `timeout 90 s bez pera ⇒ stop, ⛔ žádný automatický nový start`

**Příprava:** Panel přes [`main.@group:3.otevriSken`](#symbol-e9b1483b4baf832b); posun času o 45 s, o dalších 45 s a o 10 s.

**Požadovaný assert contract:** Po prvních 45 s je mezi voláními jen `startNovoPenScan`; po dalších 45 s `startNovoPenScan` a `stopNovoPenScan`; po dalších 10 s se nic nepřidá a je vidět tlačítko `pen_scan_retry`. Nakonec se panel zavře.

**Meze:** Tlačítko „Zkusit znovu“ se neklepne; komentář o smyčce po 45 s popisuje stav před balíkem P. Vazba: případ ověřuje volání kanálu panelu proti dvojníkovi nativního pluginu; nativní karty zrušení čtení se zde nespouštějí a jiná CALC karta pro panel není.

### Vlastní pomocné definice a registrace

<a id="symbol-b6b4f1c7a95e7e48"></a>
#### `_staryKlic`

**ID:** `SYMBOL-b6b4f1c7a95e7e48` · **Umístění:** `55–64` · **Role:** pomocná definice

Doc komentář na ř. 55–57, deklarace na ř. 58: ručně přepsaný starý klíč: čas zaokrouhlený dolů na minutu a UUID v5 z pevného jmenného prostoru a textu ze sériového čísla, času a množství; nezávisle na produkční funkci. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 3.1, 3.2); dále helper [`main.@group:2.vlozStaryRadek`](#symbol-961e1f0462fb46ac).

<a id="symbol-797ab43882e25d81"></a>
#### `_t`

**ID:** `SYMBOL-797ab43882e25d81` · **Umístění:** `66–67` · **Role:** pomocná definice

Vrátí čas UTC 25. 9. 2026 v zadané hodině, minutě, sekundě a volitelných milisekundách. Podle výskytu jména ve zdroji ho používá 13 z 15 případů modulu (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11, 3.12, 3.13).

<a id="symbol-8e55198705ae7926"></a>
#### `_pametPera`

**ID:** `SYMBOL-8e55198705ae7926` · **Umístění:** `69–87` · **Role:** pomocná definice

Doc komentář na ř. 69, deklarace na ř. 70: složí JSON paměti pera NovoPen 6 se sériovým číslem `_serial` a dávkami seřazenými od nejnovější (čas v milisekundách a množství v U). Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nepoužívá přímo; používají ho helper [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90), registrace [`main.@group:2.@setUp:1`](#symbol-37604228b60a522c).

<a id="symbol-f2c4ce69f1aaa2ed"></a>
#### `_messenger`

**ID:** `SYMBOL-f2c4ce69f1aaa2ed` · **Umístění:** `89–90` · **Role:** pomocná definice

Getter nejvyšší úrovně: vrátí testovací `defaultBinaryMessenger` vazby. Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2.@setUp:1`](#symbol-37604228b60a522c), [`main.@group:2.@tearDown:1`](#symbol-0c42eb42017bab41), [`main.@group:3.@setUp:1`](#symbol-696d2259cfaa08a6), [`main.@group:3.@tearDown:1`](#symbol-a67232d67d66ba2c).

<a id="symbol-6db1c6553a00b230"></a>
#### `main`

**ID:** `SYMBOL-6db1c6553a00b230` · **Umístění:** `92–435` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a vypne varování Drift o více databázích. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-e2350921fd2d4777"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e2350921fd2d4777` · **Volání:** ř. 97 · **Umístění:** `97–129` · **Role:** registrační kořen

Skupina `A — klíč dávky z pera` registruje 2 případy (č. 3.1, 3.2).

<a id="symbol-3dbc638cf566da7a"></a>
#### `main.@group:2`

**ID:** `SYMBOL-3dbc638cf566da7a` · **Volání:** ř. 132 · **Umístění:** `132–324` · **Role:** registrační kořen

Skupina `B — import skenu do DB (in-memory Drift)` registruje `setUp`, `tearDown` a 11 případů (č. 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11, 3.12, 3.13) a definuje lokální funkce [`main.@group:2.naskenuj`](#symbol-cca9c7386b784a90), [`main.@group:2.radky`](#symbol-7ab51b0b933eb568), [`main.@group:2.vlozStaryRadek`](#symbol-961e1f0462fb46ac).

<a id="symbol-37604228b60a522c"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-37604228b60a522c` · **Volání:** ř. 136 · **Umístění:** `136–148` · **Role:** registrační kořen

Před každým případem skupiny otevře Drift v paměti, nastaví odpověď pera na prázdnou paměť z [`_pametPera`](#symbol-8e55198705ae7926) a přes [`_messenger`](#symbol-f2c4ce69f1aaa2ed) nasadí dvojníka kanálu `com.glucobite/novopen`.

<a id="symbol-0c42eb42017bab41"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-0c42eb42017bab41` · **Volání:** ř. 150 · **Umístění:** `150–153` · **Role:** registrační kořen

Po každém případu odebere dvojníka kanálu přes [`_messenger`](#symbol-f2c4ce69f1aaa2ed) a zavře databázi.

<a id="symbol-cca9c7386b784a90"></a>
#### `main.@group:2.naskenuj`

**ID:** `SYMBOL-cca9c7386b784a90` · **Umístění:** `156–167` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-3dbc638cf566da7a)

Lokální funkce skupiny: nastaví odpověď pera na paměť z [`_pametPera`](#symbol-8e55198705ae7926), přečte dávky přes [`NovoPen6NfcDriver.readDoses`](../mobile/novopen-nfc-driver.md#symbol-59e76afa465322db), ověří, že driver nic nezahodil (počet dávek se rovná počtu záznamů paměti), a vrátí výsledek [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d) pro uživatele 1. Podle výskytu jména ve zdroji ho používá 11 z 15 případů modulu (č. 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11, 3.12, 3.13).

<a id="symbol-7ab51b0b933eb568"></a>
#### `main.@group:2.radky`

**ID:** `SYMBOL-7ab51b0b933eb568` · **Umístění:** `169–172` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-3dbc638cf566da7a)

Lokální funkce skupiny: vrátí řádky dávek z DAO od 24. 9. do 26. 9. 2026. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9).

<a id="symbol-961e1f0462fb46ac"></a>
#### `main.@group:2.vlozStaryRadek`

**ID:** `SYMBOL-961e1f0462fb46ac` · **Umístění:** `174–198` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-3dbc638cf566da7a)

Lokální funkce skupiny: vloží řádek z pera `novopen6` se sériovým číslem `_serial`, klíčem z [`_staryKlic`](#symbol-b6b4f1c7a95e7e48), stavem `synced` a volitelnými příznaky smazání a prostřiku. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 3.7, 3.8, 3.10, 3.11, 3.13).

<a id="symbol-bc6660fecabcc9f5"></a>
#### `main.@group:3`

**ID:** `SYMBOL-bc6660fecabcc9f5` · **Volání:** ř. 327 · **Umístění:** `327–434` · **Role:** registrační kořen

Skupina `C — M10: nativní sken se ruší` registruje `setUp`, `tearDown` a 2 případy (č. 3.14, 3.15) a definuje lokální funkci [`main.@group:3.otevriSken`](#symbol-e9b1483b4baf832b).

<a id="symbol-696d2259cfaa08a6"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-696d2259cfaa08a6` · **Volání:** ř. 331 · **Umístění:** `331–363` · **Role:** registrační kořen

Před každým případem skupiny vynuluje seznam volání a běžící čtení, vynuluje globální pauzu [`PenScanGate.reset`](../mobile/pen-sken-pomocne.md#symbol-a2b71eead5c4c4c0), zaregistruje do `GetIt` mock nastavení s jediným perem `_serial` a přes [`_messenger`](#symbol-f2c4ce69f1aaa2ed) nasadí dvojníka kanálu: start při běžícím čtení vyhodí `ALREADY_SCANNING` a stop ukončí běžící start chybou `SCAN_CANCELLED`.

<a id="symbol-a67232d67d66ba2c"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-a67232d67d66ba2c` · **Volání:** ř. 365 · **Umístění:** `365–368` · **Role:** registrační kořen

Po každém případu odebere dvojníka kanálu přes [`_messenger`](#symbol-f2c4ce69f1aaa2ed) a vynuluje `GetIt`.

<a id="symbol-e9b1483b4baf832b"></a>
#### `main.@group:3.otevriSken`

**ID:** `SYMBOL-e9b1483b4baf832b` · **Umístění:** `370–390` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-bc6660fecabcc9f5)

Lokální funkce skupiny: vykreslí `MaterialApp` s češtinou a tlačítkem „sken“, které otevře [`showPenScanSheet`](../mobile/pen-sken-panel.md#symbol-fef66617ec38c7ba), klepne na ně a posune čas o 500 ms. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 3.14, 3.15).

## Modul 4: `wearable_daily_section_test.dart`

**Zdroj:** `mobile/test/presentation/wearables/wearable_daily_section_test.dart`

Případy převádějí syntetickou odpověď serveru z helperu [`_response`](#symbol-38fa0ddb43522a8d) (přes [`WearableDailyResponse.fromJson`](../mobile/denni-wearables.md#symbol-23da45707c10dc85)) na model [`WearableDailyView.fromResponse`](../mobile/denni-prehled-wearables.md#symbol-1433df2729808b05) a vykreslují [`WearableDailyList`](../mobile/denni-prehled-wearables.md#symbol-43dd864a8debd640) v češtině přes [`_pump`](#symbol-0fd7dc67bb92a469); popisek dne hlídá [`formatWearableDayLabel`](../mobile/denni-prehled-wearables.md#symbol-0cd1f62c11cdddff). Hlavička (ř. 1–8) jmenuje hlídané zásady: nula se vykreslí jako nula, chybějící hodnota ani jako pomlčka, ani jako nula, a průměr SpO₂ nikdy bez informace o počtu měření.

### Dohledatelné test cases

<a id="symbol-97e01e9d9cebb2e9"></a>
#### 4.1 Nula se zobrazí jako nula (den v posteli má 0 kroků)

**ID:** `SYMBOL-97e01e9d9cebb2e9` · **Volání `test`:** ř. 58 · **Callback:** `58–72` · **Skupina:** [`main.@group:1`](#symbol-0820713f20de4300) · **Původní název:** `⭐ nula se ZOBRAZÍ jako nula (den v posteli má 0 kroků)`

**Příprava:** Odpověď z [`_response`](#symbol-38fa0ddb43522a8d) s kroky 0 z Garminu ([`_v`](#symbol-dddb03895dfbe5b6)) a zdrojem kroků `garmin` 1×.

**Požadovaný assert contract:** Řádek `steps` má `isMeasured` `true` a `valueText` `0`.

**Meze:** Zkouší se jen kroky. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-00132ca412c42271"></a>
#### 4.2 Metrika, kterou nikdo nedodává, se neukáže jako řádek

**ID:** `SYMBOL-00132ca412c42271` · **Volání `test`:** ř. 74 · **Callback:** `74–90` · **Skupina:** [`main.@group:1`](#symbol-0820713f20de4300) · **Původní název:** `⛔ metriku, kterou nikdo nedodává, NEUKÁŽE jako řádek`

**Příprava:** Kroky 4200 z [`_v`](#symbol-dddb03895dfbe5b6); `missing` obsahuje `hrv` a `readiness`; odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Mezi klíči řádků chybí `hrv` i `readiness`; `notMeasuredLabels` obsahuje „HRV (variabilita tepu)“ a „Připravenost“.

**Meze:** Pořadí popisků v patičce se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-999d0bf1f3f0c6d2"></a>
#### 4.3 Metrika, kterou zdroj běžně dodává, ale ten den ne, je „neměřeno“

**ID:** `SYMBOL-999d0bf1f3f0c6d2` · **Volání `test`:** ř. 92 · **Callback:** `93–110` · **Skupina:** [`main.@group:1`](#symbol-0820713f20de4300) · **Původní název:** `metrika, kterou zdroj běžně dodává, ale tenhle den ne → „neměřeno"`

**Příprava:** Kroky 4200 z [`_v`](#symbol-dddb03895dfbe5b6); zdroje kroků `garmin` 3× a klidového tepu `oura` 2×; odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Řádek `resting_hr` má `isMeasured` `false` a `valueText` `null`.

**Meze:** Text „neměřeno“ se v modelu nekontroluje; na obrazovce ho zkouší případ 4.12. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-b589301a66a4d486"></a>
#### 4.4 Skupina bez jediného řádku se nevykreslí

**ID:** `SYMBOL-b589301a66a4d486` · **Volání `test`:** ř. 112 · **Callback:** `112–131` · **Skupina:** [`main.@group:1`](#symbol-0820713f20de4300) · **Původní název:** `skupina bez jediného řádku se vůbec nevykreslí`

**Příprava:** Kroky 4200 z [`_v`](#symbol-dddb03895dfbe5b6); `missing` s ostatními metrikami seznamu (od `resting_hr` po `respiration_min`); odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Model má právě 1 skupinu.

**Meze:** Že jde o skupinu Pohyb, je jen komentář; jméno skupiny se nekontroluje (aserce `anything`). Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-79c7f67994df24bb"></a>
#### 4.5 Neznámou metriku aplikace nezamlčí a ukáže pod syrovým klíčem

**ID:** `SYMBOL-79c7f67994df24bb` · **Volání `test`:** ř. 133 · **Callback:** `133–144` · **Skupina:** [`main.@group:1`](#symbol-0820713f20de4300) · **Původní název:** `neznámou metriku appka nezamlčí — zobrazí ji pod syrovým klíčem`

**Příprava:** Metrika `nova_metrika` s hodnotou 7 z Garminu ([`_v`](#symbol-dddb03895dfbe5b6)); odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Řádek `nova_metrika` má `valueText` `7` a `source` `garmin`.

**Meze:** Popisek řádku se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-8f170a8449007c79"></a>
#### 4.6 Každá naměřená hodnota nese zdroj

**ID:** `SYMBOL-8f170a8449007c79` · **Volání `test`:** ř. 148 · **Callback:** `148–173` · **Skupina:** [`main.@group:2`](#symbol-12e99e0bba603e0d) · **Původní název:** `⭐ každá naměřená hodnota nese zdroj`

**Příprava:** Kroky 4200 z Garminu, `sleep_duration` 27720 a klidový tep 52 z Oury ([`_v`](#symbol-dddb03895dfbe5b6)); odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Naměřené řádky nejsou prázdné; každý má `source` a neprázdný `sourceLabel`; `sourceLabel` spánku je „Oura“.

**Meze:** Popisek Garminu se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-265a102aed174e1d"></a>
#### 4.7 S počtem měření se počet ukáže u průměru SpO₂

**ID:** `SYMBOL-265a102aed174e1d` · **Volání `test`:** ř. 177 · **Callback:** `177–192` · **Skupina:** [`main.@group:3`](#symbol-e1d9ec5f77eb557d) · **Původní název:** `⭐ s počtem měření se počet ukáže u průměru`

**Příprava:** Průměr SpO₂ 94,2 a počet měření 128 z Garminu ([`_v`](#symbol-dddb03895dfbe5b6)); odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Poznámka průměru obsahuje `128` a není varováním; samostatný řádek `spo2_measurements` chybí.

**Meze:** Celé znění poznámky se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-e67987af6116176b"></a>
#### 4.8 Bez počtu měření se průměr nezobrazí jako holé číslo

**ID:** `SYMBOL-e67987af6116176b` · **Volání `test`:** ř. 194 · **Callback:** `194–205` · **Skupina:** [`main.@group:3`](#symbol-e1d9ec5f77eb557d) · **Původní název:** `⛔ bez počtu měření se průměr NEZOBRAZÍ jako holé číslo`

**Příprava:** Jen průměr SpO₂ 94,2 z Garminu ([`_v`](#symbol-dddb03895dfbe5b6)); odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Poznámka průměru není `null` ani prázdná a je varováním (`noteIsWarning` `true`).

**Meze:** Znění varování se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-22a7fe764bd2a37f"></a>
#### 4.9 U Oury se místo počtu vysvětlí, proč ho nehlásí

**ID:** `SYMBOL-22a7fe764bd2a37f` · **Volání `test`:** ř. 207 · **Callback:** `207–215` · **Skupina:** [`main.@group:3`](#symbol-e1d9ec5f77eb557d) · **Původní název:** `u Oury se místo počtu vysvětlí, proč ho nehlásí`

**Příprava:** Průměr SpO₂ 96,0 z Oury ([`_v`](#symbol-dddb03895dfbe5b6)); odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Poznámka průměru obsahuje „Oura“.

**Meze:** Zda je poznámka varováním, se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-362ea86267b16cb5"></a>
#### 4.10 Počet měření 0 je platná hodnota a ukáže se

**ID:** `SYMBOL-362ea86267b16cb5` · **Volání `test`:** ř. 217 · **Callback:** `217–227` · **Skupina:** [`main.@group:3`](#symbol-e1d9ec5f77eb557d) · **Původní název:** `počet měření beze zbytku (0) je platná hodnota a ukáže se`

**Příprava:** Jen počet měření SpO₂ 0 z Garminu ([`_v`](#symbol-dddb03895dfbe5b6)); odpověď z [`_response`](#symbol-38fa0ddb43522a8d).

**Požadovaný assert contract:** Řádek `spo2_measurements` má `valueText` `0`.

**Meze:** Bez průměru; „beze zbytku“ je jen v názvu. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-e5bf55e21c0cb381"></a>
#### 4.11 Popisek dne: dnes, včera a datum

**ID:** `SYMBOL-e5bf55e21c0cb381` · **Volání `test`:** ř. 231 · **Callback:** `231–247` · **Skupina:** [`main.@group:4`](#symbol-f0d0aebbba8ba34c) · **Původní název:** `dnes / včera / datum`

**Příprava:** Česká lokalizace; čas `now` 27. 8. 2026 9:00.

**Požadovaný assert contract:** [`formatWearableDayLabel`](../mobile/denni-prehled-wearables.md#symbol-0cd1f62c11cdddff) dá pro 27. 8. text „dnes“, pro 26. 8. „včera“ a pro 20. 8. text „20. 8.“.

**Meze:** Jiné jazyky a přelom roku se nezkoušejí. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-1d56e0b1a16342c3"></a>
#### 4.12 Na obrazovce není pomlčka místo hodnoty

**ID:** `SYMBOL-1d56e0b1a16342c3` · **Volání `testWidgets`:** ř. 251 · **Callback:** `252–276` · **Skupina:** [`main.@group:5`](#symbol-e75951d11d563c19) · **Původní název:** `⛔ na obrazovce se nikde neobjeví pomlčka místo hodnoty`

**Příprava:** [`_pump`](#symbol-0fd7dc67bb92a469) s odpovědí z [`_response`](#symbol-38fa0ddb43522a8d): kroky 0 z Garminu, `sleep_duration` 27720 z Oury, `missing` `hrv` a zdroje kroků, spánku a klidového tepu.

**Požadovaný assert contract:** Žádný text není jen pomlčka `–`, `—` ani `-`; text `0` je vidět právě 1× a text „neměřeno“ aspoň 1×.

**Meze:** Hledají se jen celé texty rovné pomlčce; pomlčka uvnitř delšího textu by aserci neshodila. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-b76ddb4c8be04824"></a>
#### 4.13 Zdroj je u hodnoty vidět

**ID:** `SYMBOL-b76ddb4c8be04824` · **Volání `testWidgets`:** ř. 278 · **Callback:** `278–290` · **Skupina:** [`main.@group:5`](#symbol-e75951d11d563c19) · **Původní název:** `⭐ zdroj je u hodnoty vidět`

**Příprava:** [`_pump`](#symbol-0fd7dc67bb92a469) s kroky 4200 z Garminu a `sleep_duration` 27720 z Oury ([`_response`](#symbol-38fa0ddb43522a8d)).

**Požadovaný assert contract:** Texty „Garmin“ i „Oura“ jsou vidět.

**Meze:** Že je zdroj u správné hodnoty, se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-19d895683032feb6"></a>
#### 4.14 Klepnutí na hodnotu ukáže způsob výpočtu i rozpis zdrojů

**ID:** `SYMBOL-19d895683032feb6` · **Volání `testWidgets`:** ř. 292 · **Callback:** `293–313` · **Skupina:** [`main.@group:5`](#symbol-e75951d11d563c19) · **Původní název:** `klepnutí na hodnotu ukáže způsob výpočtu i rozpis zdrojů`

**Příprava:** [`_pump`](#symbol-0fd7dc67bb92a469) s kroky 4200, způsobem agregace „maximum kumulativního čítače za den“ a zdroji `garmin` 12× a `health_connect` 2× ([`_response`](#symbol-38fa0ddb43522a8d)); klepnutí na „Kroky“.

**Požadovaný assert contract:** Je vidět text způsobu agregace a texty obsahující „Garmin: 12“ a „Health Connect: 2“.

**Meze:** Zkouší se jen kroky. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-2ee9c5ee10cccee4"></a>
#### 4.15 Bez dat se ukáže vysvětlení, ne prázdná obrazovka

**ID:** `SYMBOL-2ee9c5ee10cccee4` · **Volání `testWidgets`:** ř. 315 · **Callback:** `316–319` · **Skupina:** [`main.@group:5`](#symbol-e75951d11d563c19) · **Původní název:** `bez dat se ukáže vysvětlení, ne prázdná obrazovka`

**Příprava:** [`_pump`](#symbol-0fd7dc67bb92a469) s `WearableDailyResponse.empty`.

**Požadovaný assert contract:** Text obsahující „Zatím žádná data“ je vidět 1×.

**Meze:** Pozvánka k připojení se zde nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-7ed99c99cbcc476b"></a>
#### 4.16 Metriky, které nikdo nedodává, jsou v patičce jednou větou

**ID:** `SYMBOL-7ed99c99cbcc476b` · **Volání `testWidgets`:** ř. 321 · **Callback:** `322–335` · **Skupina:** [`main.@group:5`](#symbol-e75951d11d563c19) · **Původní název:** `metriky, které nikdo nedodává, jsou v patičce jednou větou`

**Příprava:** [`_pump`](#symbol-0fd7dc67bb92a469) s kroky 4200 a `missing` `hrv` a `respiration_avg` ([`_response`](#symbol-38fa0ddb43522a8d)).

**Požadovaný assert contract:** Nadpis „Neměřeno“ je vidět 1× a text obsahující „HRV (variabilita tepu)“ 1×.

**Meze:** „Jednou větou“ dokládá jen jediný výskyt popisku HRV; popisek dechu se nekontroluje. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

### Vlastní pomocné definice a registrace

<a id="symbol-dddb03895dfbe5b6"></a>
#### `_v`

**ID:** `SYMBOL-dddb03895dfbe5b6` · **Umístění:** `16–20` · **Role:** pomocná definice

Vrátí mapu metriky s hodnotou, zdrojem a popiskem zdroje rovným zdroji. Podle výskytu jména ve zdroji ho používá 14 z 16 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 4.10, 4.12, 4.13, 4.14, 4.16).

<a id="symbol-38fa0ddb43522a8d"></a>
#### `_response`

**ID:** `SYMBOL-38fa0ddb43522a8d` · **Umístění:** `22–38` · **Role:** pomocná definice

Doc komentář na ř. 22, deklarace na ř. 23: složí odpověď serveru s jediným dnem (výchozí 2026-08-26) a zadanými metrikami, zdroji, způsoby agregace a chybějícími metrikami a převede ji přes [`WearableDailyResponse.fromJson`](../mobile/denni-wearables.md#symbol-23da45707c10dc85). Podle výskytu jména ve zdroji ho používá 14 z 16 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 4.10, 4.12, 4.13, 4.14, 4.16).

<a id="symbol-0fd7dc67bb92a469"></a>
#### `_pump`

**ID:** `SYMBOL-0fd7dc67bb92a469` · **Umístění:** `40–54` · **Role:** pomocná definice

Vykreslí [`WearableDailyList`](../mobile/denni-prehled-wearables.md#symbol-43dd864a8debd640) se zadanou odpovědí v `MaterialApp` s češtinou a posouvatelným `Scaffold` a jednou překreslí. Podle výskytu jména ve zdroji ho používá 5 z 16 případů modulu (č. 4.12, 4.13, 4.14, 4.15, 4.16).

<a id="symbol-993e279eaa065177"></a>
#### `main`

**ID:** `SYMBOL-993e279eaa065177` · **Umístění:** `56–337` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 5 skupin; volajícím je testovací framework.

<a id="symbol-0820713f20de4300"></a>
#### `main.@group:1`

**ID:** `SYMBOL-0820713f20de4300` · **Volání:** ř. 57 · **Umístění:** `57–145` · **Role:** registrační kořen

Skupina `view-model: nula versus „neměřeno"` registruje 5 případů (č. 4.1, 4.2, 4.3, 4.4, 4.5).

<a id="symbol-12e99e0bba603e0d"></a>
#### `main.@group:2`

**ID:** `SYMBOL-12e99e0bba603e0d` · **Volání:** ř. 147 · **Umístění:** `147–174` · **Role:** registrační kořen

Skupina `view-model: zdroj u každé hodnoty` registruje 1 případ (č. 4.6).

<a id="symbol-e1d9ec5f77eb557d"></a>
#### `main.@group:3`

**ID:** `SYMBOL-e1d9ec5f77eb557d` · **Volání:** ř. 176 · **Umístění:** `176–228` · **Role:** registrační kořen

Skupina `view-model: SpO₂ nikdy bez počtu měření` registruje 4 případy (č. 4.7, 4.8, 4.9, 4.10).

<a id="symbol-f0d0aebbba8ba34c"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f0d0aebbba8ba34c` · **Volání:** ř. 230 · **Umístění:** `230–248` · **Role:** registrační kořen

Skupina `popisek dne` registruje 1 případ (č. 4.11).

<a id="symbol-e75951d11d563c19"></a>
#### `main.@group:5`

**ID:** `SYMBOL-e75951d11d563c19` · **Volání:** ř. 250 · **Umístění:** `250–336` · **Role:** registrační kořen

Skupina `vykreslení` registruje 5 případů (č. 4.12, 4.13, 4.14, 4.15, 4.16).

## Modul 5: `wearable_intent_gate_test.dart`

**Zdroj:** `mobile/test/presentation/wearables/wearable_intent_gate_test.dart`

Případy ověřují mezipaměť záměru u zdrojů [`WearableIntentCache`](../mobile/zdroje-cache-a-karty.md#symbol-bf06d4e76116e39d) (tolerantní parser [`WearableIntentCache.parseIntents`](../mobile/zdroje-cache-a-karty.md#symbol-bf552c35e70c6f9b), vymazání [`WearableIntentCache.clear`](../mobile/zdroje-cache-a-karty.md#symbol-d321c99a205a0387), čtení přes [`WearableIntentCache.reload`](../mobile/zdroje-cache-a-karty.md#symbol-de37ca878049c066) a zápis [`WearableIntentCache.applyResponse`](../mobile/zdroje-cache-a-karty.md#symbol-ecc0182014848bad)), druhého čtenáře [`DataSourcesApiClient.readCachedIntents`](../mobile/zdroje-klient.md#symbol-82b20c593c71c08c), bránu [`WearableIntentGate`](../mobile/zdroje-cache-a-karty.md#symbol-c9d430bc4b93ae11) a pozvánku v [`WearableDailyList`](../mobile/denni-prehled-wearables.md#symbol-43dd864a8debd640). Předvolby jsou mockované a ve `setUp` registrace `main` se mezipaměť vynuluje. Hlavička (ř. 1–7) říká, že bez mezipaměti se vše chová jako dřív a nikdo nepřijde o kartu; dokládají to jen případy skupin fail-open a brány.

### Dohledatelné test cases

<a id="symbol-7a31cd803b646c66"></a>
#### 5.1 Parser přečte celé tělo odpovědi serveru

**ID:** `SYMBOL-7a31cd803b646c66` · **Volání `test`:** ř. 32 · **Callback:** `32–45` · **Skupina:** [`main.@group:1`](#symbol-994292b101a13b54) · **Původní název:** `a) celé tělo odpovědi serveru`

**Příprava:** Tělo se seznamem `sources`: `garmin` se záměrem `use`, `oura` s `null` a `health_connect` s `dont_use`.

**Požadovaný assert contract:** [`WearableIntentCache.parseIntents`](../mobile/zdroje-cache-a-karty.md#symbol-bf552c35e70c6f9b) vrátí mapu `garmin` → `use`, `oura` → `null` a `health_connect` → `dont_use`.

**Meze:** Pole `state` se nečte. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-2bb2525f4456cc69"></a>
#### 5.2 Parser přečte holý seznam

**ID:** `SYMBOL-2bb2525f4456cc69` · **Volání `test`:** ř. 47 · **Callback:** `47–52` · **Skupina:** [`main.@group:1`](#symbol-994292b101a13b54) · **Původní název:** `b) holý seznam`

**Příprava:** Seznam s položkou `garmin` a záměrem `pause`.

**Požadovaný assert contract:** Výsledek je `garmin` → `pause`.

**Meze:** Jediná položka. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-06ec52b9881aed04"></a>
#### 5.3 Parser přečte mapu klíč → záměr

**ID:** `SYMBOL-06ec52b9881aed04` · **Volání `test`:** ř. 54 · **Callback:** `54–60` · **Skupina:** [`main.@group:1`](#symbol-994292b101a13b54) · **Původní název:** `c) mapa klíč → intent`

**Příprava:** Mapa `garmin` → `use`, `oura` → `null`.

**Požadovaný assert contract:** Výsledek je stejná mapa.

**Meze:** Jen platné hodnoty. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-035df26f023a19c2"></a>
#### 5.4 Nesmyslný tvar vrátí `null` místo výjimky

**ID:** `SYMBOL-035df26f023a19c2` · **Volání `test`:** ř. 62 · **Callback:** `62–66` · **Skupina:** [`main.@group:1`](#symbol-994292b101a13b54) · **Původní název:** `⛔ nesmyslný TVAR = null (= cache není), ne výjimka`

**Příprava:** Vstupy text `garbage`, číslo 42 a `null`.

**Požadovaný assert contract:** Pro každý vstup vrátí parser `null`.

**Meze:** Že nevznikne výjimka, plyne jen z toho, že aserce doběhne. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-ca92522c77684d19"></a>
#### 5.5 Neznámá hodnota u jednoho klíče dá `null` jen u něj

**ID:** `SYMBOL-ca92522c77684d19` · **Volání `test`:** ř. 68 · **Callback:** `69–91` · **Skupina:** [`main.@group:1`](#symbol-994292b101a13b54) · **Původní název:** `neznámá HODNOTA u jednoho klíče = null u něj, zbytek se čte dál`

**Příprava:** Mapa s `garmin` → 1, `oura` → `snooze` a `health_connect` → `dont_use`; seznam s `garmin` → `snooze` a `oura` → `pause`.

**Požadovaný assert contract:** Z mapy vznikne `garmin` → `null`, `oura` → `null` a `health_connect` → `dont_use`; ze seznamu `garmin` → `null` a `oura` → `pause`.

**Meze:** Komentář o bezpečí (neznámá hodnota nesmí schovat kartu) je záměr autora; karta se zde nevykresluje. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-e499258e53b08e9b"></a>
#### 5.6 Druhý čtenář `readCachedIntents` dává věcně stejný výsledek

**ID:** `SYMBOL-e499258e53b08e9b` · **Volání `test`:** ř. 93 · **Callback:** `93–107` · **Skupina:** [`main.@group:1`](#symbol-994292b101a13b54) · **Původní název:** `readCachedIntents (druhý čtenář) dává STEJNÝ výsledek`

**Příprava:** Předvolba `PrefKeys.dataSourceIntentsCache` s JSON mapou `garmin` → 1, `oura` → `snooze` a `health_connect` → `dont_use`.

**Požadovaný assert contract:** [`DataSourcesApiClient.readCachedIntents`](../mobile/zdroje-klient.md#symbol-82b20c593c71c08c) vrátí jen `health_connect` → `dont_use`.

**Meze:** Název slibuje „STEJNÝ výsledek“; mapa se od výsledku parseru v případu 5.5 liší tvarem (klíče s neznámou hodnotou chybí, nejsou `null`) a komentář ř. 102 to vykládá jako „nevyjádřil se“. Výsledky čtenářů se přímo neporovnávají. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-60c84a38b684633d"></a>
#### 5.7 Vymazání při odhlášení smaže paměť i předvolbu

**ID:** `SYMBOL-60c84a38b684633d` · **Volání `test`:** ř. 111 · **Callback:** `111–129` · **Skupina:** [`main.@group:2`](#symbol-79e6ab17b8ca75a8) · **Původní název:** `vymaže paměť i klíč v prefs → fail-open pro další účet`

**Příprava:** Předvolba `kDataSourcesCachePrefKey` s `garmin` → `dont_use`; [`WearableIntentCache.reload`](../mobile/zdroje-cache-a-karty.md#symbol-de37ca878049c066) s `force: true`.

**Požadovaný assert contract:** Před vymazáním je `isDontUse(garmin)` `true`. Po [`WearableIntentCache.clear`](../mobile/zdroje-cache-a-karty.md#symbol-d321c99a205a0387) je `hasCache` `false`, `isDontUse(garmin)` `false` a předvolba je `null`; ani další `reload` mezipaměť nevrátí.

**Meze:** Přepnutí účtu se nesimuluje; účet B je jen v komentáři. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-47bff3d7a5f9c065"></a>
#### 5.8 `clear()` nehází ani při prázdné mezipaměti

**ID:** `SYMBOL-47bff3d7a5f9c065` · **Volání `test`:** ř. 131 · **Callback:** `131–134` · **Skupina:** [`main.@group:2`](#symbol-79e6ab17b8ca75a8) · **Původní název:** `clear() nehází, ani když je cache prázdná`

**Příprava:** Prázdná mezipaměť.

**Požadovaný assert contract:** Po `clear()` je `hasCache` `false`.

**Meze:** Výjimka se nesleduje jinak než doběhnutím. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-0ac337d2cf361b1b"></a>
#### 5.9 Bez mezipaměti je záměr `null` a pozvánka se ukazuje

**ID:** `SYMBOL-0ac337d2cf361b1b` · **Volání `test`:** ř. 138 · **Callback:** `138–144` · **Skupina:** [`main.@group:3`](#symbol-15be0154c353cd97) · **Původní název:** `bez cache je záměr null a pozvánka se ukazuje`

**Příprava:** Mezipaměť vynulovaná ve `setUp`.

**Požadovaný assert contract:** `hasCache` je `false`, `intentFor(garmin)` `null`, `isDontUse` i `isPaused` `false` a `wantsAnyWearable` `true`.

**Meze:** Pozvánka se nevykresluje; dokládá ji jen `wantsAnyWearable`. Vazba: případ ověřuje jen hodnotu `wantsAnyWearable` v mezipaměti; karta CALC-MOBILE-WEARABLE-DISPLAY popisuje zobrazení přehledu, které tento případ nevykresluje.

<a id="symbol-c8dd134693835ca0"></a>
#### 5.10 Rozbitý JSON v předvolbách je jako bez mezipaměti

**ID:** `SYMBOL-c8dd134693835ca0` · **Volání `test`:** ř. 146 · **Callback:** `146–153` · **Skupina:** [`main.@group:3`](#symbol-15be0154c353cd97) · **Původní název:** `rozbitý JSON v prefs = jako bez cache`

**Příprava:** Předvolba s textem `{not json` a `reload(force: true)`.

**Požadovaný assert contract:** `hasCache` je `false` a `intentFor(garmin)` `null`.

**Meze:** Jediný tvar poškození. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-a06a82ee25e97ca1"></a>
#### 5.11 Čtení odpovědi serveru z předvoleb odpoví na `dont_use` a `pause`

**ID:** `SYMBOL-a06a82ee25e97ca1` · **Volání `test`:** ř. 157 · **Callback:** `157–173` · **Skupina:** [`main.@group:4`](#symbol-f995ae5e0f20a1ff) · **Původní název:** `načte odpověď serveru a odpoví na dont_use / pause`

**Příprava:** Předvolba s tělem: `garmin` `dont_use`, `oura` `pause`, `health_connect` `use`; `reload(force: true)`.

**Požadovaný assert contract:** `hasCache` je `true`, `isDontUse(garmin)` a `isPaused(oura)` jsou `true`, `intentFor(health_connect)` je `WearableIntent.use` a `wantsAnyWearable` `true`.

**Meze:** Jiné kombinace se nezkoušejí. Vazba: případ ověřuje jen hodnotu `wantsAnyWearable` v mezipaměti; karta CALC-MOBILE-WEARABLE-DISPLAY popisuje zobrazení přehledu, které tento případ nevykresluje.

<a id="symbol-f057b8c50747a574"></a>
#### 5.12 Při `dont_use` u všech zdrojů nemá pozvánka smysl

**ID:** `SYMBOL-f057b8c50747a574` · **Volání `test`:** ř. 175 · **Callback:** `175–182` · **Skupina:** [`main.@group:4`](#symbol-f995ae5e0f20a1ff) · **Původní název:** `všechny tři dont_use → pozvánka „Připojte…" nemá smysl`

**Příprava:** Mezipaměť nastavená přes `debugSet` na `dont_use` u `garmin`, `oura` a `health_connect`.

**Požadovaný assert contract:** `wantsAnyWearable` je `false`.

**Meze:** Pozvánka se nevykresluje. Vazba: případ ověřuje jen hodnotu `wantsAnyWearable` v mezipaměti; karta CALC-MOBILE-WEARABLE-DISPLAY popisuje zobrazení přehledu, které tento případ nevykresluje.

<a id="symbol-2c47ae510db6d729"></a>
#### 5.13 `applyResponse` zapíše do předvoleb a hned se promítne

**ID:** `SYMBOL-2c47ae510db6d729` · **Volání `test`:** ř. 184 · **Callback:** `184–204` · **Skupina:** [`main.@group:4`](#symbol-f995ae5e0f20a1ff) · **Původní název:** `applyResponse zapíše do prefs a hned promítne`

**Příprava:** Lokální posluchač [`main.@group:4.@test:3.listener`](#symbol-d0cf0c44003aa957) počítá upozornění a odebere se v `addTearDown`; [`WearableIntentCache.applyResponse`](../mobile/zdroje-cache-a-karty.md#symbol-ecc0182014848bad) s tělem `garmin` → `use`.

**Požadovaný assert contract:** `intentFor(garmin)` je `WearableIntent.use`, posluchač je upozorněn 1× a [`DataSourcesApiClient.readCachedIntents`](../mobile/zdroje-klient.md#symbol-82b20c593c71c08c) z předvoleb vrátí `garmin` → `use`.

**Meze:** Tvar zápisu se kontroluje jen přes druhého čtenáře. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-8cb80a3cb3c3ce98"></a>
#### 5.14 Mezipaměť zapsaná klientem B1 ve tvaru klíč → záměr se přečte

**ID:** `SYMBOL-8cb80a3cb3c3ce98` · **Volání `test`:** ř. 206 · **Callback:** `206–214` · **Skupina:** [`main.@group:4`](#symbol-f995ae5e0f20a1ff) · **Původní název:** `` cache zapsaná klientem B1 (`{key: intent}`) se přečte ``

**Příprava:** Předvolba `PrefKeys.dataSourceIntentsCache` s `garmin` → `dont_use`; `reload(force: true)`.

**Požadovaný assert contract:** `isDontUse(garmin)` je `true` a `intentFor(oura)` `null`.

**Meze:** Jediný klíč. Vazba: případ ověřuje parser a mezipaměť záměru zdrojů; nejde o výpočet a přijatá CALC karta pro ně není.

<a id="symbol-3606df0af2f6e9d8"></a>
#### 5.15 Bez mezipaměti dostane builder `null` (kreslí jako dřív)

**ID:** `SYMBOL-3606df0af2f6e9d8` · **Volání `testWidgets`:** ř. 218 · **Callback:** `219–235` · **Skupina:** [`main.@group:5`](#symbol-5c0b1f8a17e7cab4) · **Původní název:** `bez cache dostane builder null (kresli jako dnes)`

**Příprava:** [`WearableIntentGate`](../mobile/zdroje-cache-a-karty.md#symbol-c9d430bc4b93ae11) pro `garmin` s builderem, který si zapamatuje záměr a vrátí text `card`.

**Požadovaný assert contract:** Builder dostane `null` a text `card` je vidět.

**Meze:** Jen jeden zdroj. Vazba: případ ověřuje bránu podle záměru; nejde o výpočet a přijatá CALC karta pro ni není.

<a id="symbol-fa649ce8bae81150"></a>
#### 5.16 Změna záměru bránu překreslí

**ID:** `SYMBOL-fa649ce8bae81150` · **Volání `testWidgets`:** ř. 237 · **Callback:** `237–254` · **Skupina:** [`main.@group:5`](#symbol-5c0b1f8a17e7cab4) · **Původní název:** `změna záměru překreslí bránu`

**Příprava:** [`WearableIntentGate`](../mobile/zdroje-cache-a-karty.md#symbol-c9d430bc4b93ae11) pro `garmin` s builderem, který při `dontUse` vrátí prázdný widget; pak `debugSet` s `garmin` → `dont_use`.

**Požadovaný assert contract:** Před změnou je `card` vidět, po změně a překreslení ne.

**Meze:** Návrat zpět se nezkouší. Vazba: případ ověřuje bránu podle záměru; nejde o výpočet a přijatá CALC karta pro ni není.

<a id="symbol-67fbf17b7d1a382c"></a>
#### 5.17 Bez pozvánky zůstane titulek i patička „Neměřeno“

**ID:** `SYMBOL-67fbf17b7d1a382c` · **Volání `testWidgets`:** ř. 258 · **Callback:** `259–286` · **Skupina:** [`main.@group:6`](#symbol-4e823771d7f03bc8) · **Původní název:** `bez pozvánky zůstane titulek i patička „Neměřeno"`

**Příprava:** [`WearableDailyList`](../mobile/denni-prehled-wearables.md#symbol-43dd864a8debd640) s prázdnou odpovědí, `missing` `hrv` a `showConnectInvite: false`, v češtině.

**Požadovaný assert contract:** Text obsahující „Zatím žádná data“ je vidět, text „Připojte hodinky“ ne a „Neměřeno“ je vidět právě jednou.

**Meze:** Záměr se z mezipaměti neplní; pozvánku řídí jen parametr. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

<a id="symbol-895660f0ee047fc8"></a>
#### 5.18 Výchozí stav ukáže pozvánku jako dřív

**ID:** `SYMBOL-895660f0ee047fc8` · **Volání `testWidgets`:** ř. 288 · **Callback:** `288–303` · **Skupina:** [`main.@group:6`](#symbol-4e823771d7f03bc8) · **Původní název:** `default = pozvánka jako dnes`

**Příprava:** [`WearableDailyList`](../mobile/denni-prehled-wearables.md#symbol-43dd864a8debd640) s `WearableDailyResponse.empty` bez parametru pozvánky.

**Požadovaný assert contract:** Text obsahující „Připojte hodinky“ je vidět právě jednou.

**Meze:** Bez dat a bez nastavené mezipaměti. Vazba: [CALC-MOBILE-WEARABLE-DISPLAY](../../technika/mobilni-denni-prehled.md).

### Vlastní pomocné definice a registrace

<a id="symbol-aaf40dff0ed83556"></a>
#### `main`

**ID:** `SYMBOL-aaf40dff0ed83556` · **Umístění:** `21–305` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a vezme jedinou instanci [`WearableIntentCache`](../mobile/zdroje-cache-a-karty.md#symbol-bf06d4e76116e39d). Lokální `void main()` registruje `setUp` a 6 skupin; volajícím je testovací framework.

<a id="symbol-591c12aef2c6d506"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-591c12aef2c6d506` · **Volání:** ř. 26 · **Umístění:** `26–29` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a mezipaměť vynuluje přes `debugSet(null)`.

<a id="symbol-994292b101a13b54"></a>
#### `main.@group:1`

**ID:** `SYMBOL-994292b101a13b54` · **Volání:** ř. 31 · **Umístění:** `31–108` · **Role:** registrační kořen

Skupina `parseIntents — tolerantní parser (kontrakt B1)` registruje 6 případů (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6).

<a id="symbol-79e6ab17b8ca75a8"></a>
#### `main.@group:2`

**ID:** `SYMBOL-79e6ab17b8ca75a8` · **Volání:** ř. 110 · **Umístění:** `110–135` · **Role:** registrační kořen

Skupina `🔴 W-5: clear() při odhlášení / přepnutí účtu` registruje 2 případy (č. 5.7, 5.8).

<a id="symbol-15be0154c353cd97"></a>
#### `main.@group:3`

**ID:** `SYMBOL-15be0154c353cd97` · **Volání:** ř. 137 · **Umístění:** `137–154` · **Role:** registrační kořen

Skupina `🔴 fail-open bez cache` registruje 2 případy (č. 5.9, 5.10).

<a id="symbol-f995ae5e0f20a1ff"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f995ae5e0f20a1ff` · **Volání:** ř. 156 · **Umístění:** `156–215` · **Role:** registrační kořen

Skupina `čtení z prefs` registruje 4 případy (č. 5.11, 5.12, 5.13, 5.14).

<a id="symbol-d0cf0c44003aa957"></a>
#### `main.@group:4.@test:3.listener`

**ID:** `SYMBOL-d0cf0c44003aa957` · **Umístění:** `186` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:4.@test:3`](#symbol-2c47ae510db6d729)

Lokální funkce případu 5.13: zvýší počítadlo upozornění. Na ř. 187 se předá `cache.addListener` a na ř. 188 v closure `addTearDown` `cache.removeListener`; sama se na těchto řádcích nevolá, volá ji mezipaměť při upozornění posluchačů (případ po `applyResponse` čeká 1 upozornění).

<a id="symbol-5c0b1f8a17e7cab4"></a>
#### `main.@group:5`

**ID:** `SYMBOL-5c0b1f8a17e7cab4` · **Volání:** ř. 217 · **Umístění:** `217–255` · **Role:** registrační kořen

Skupina `WearableIntentGate` registruje 2 případy (č. 5.15, 5.16).

<a id="symbol-4e823771d7f03bc8"></a>
#### `main.@group:6`

**ID:** `SYMBOL-4e823771d7f03bc8` · **Volání:** ř. 257 · **Umístění:** `257–304` · **Role:** registrační kořen

Skupina `WearableDailyList — pozvánka podle záměru (M-07)` registruje 2 případy (č. 5.17, 5.18).

## Modul 6: `wearable_source_priority_test.dart`

**Zdroj:** `mobile/test/presentation/wearables/wearable_source_priority_test.dart`

Případy ověřují mobilní registr rodin metrik `kWearableSourceFamilies` (přes helper [`_family`](#symbol-4d35a643ca943c3f)), lokální klíče předvoleb [`dataSourcePrefKeyFor`](../mobile/priority-ui.md#symbol-b1aca4c2569a6314) a obrazovku [`DataSourcePrioritySection`](../mobile/priority-ui.md#symbol-3e9e5914f3b52cfc) s mockem `ProfileRepository` v `GetIt` a mockovanými předvolbami. Hlavička (ř. 1–12) uvádí, že spánkové HRV umí jen Oura a že klíče musí odpovídat serverovému `PREF_KEY_MAP` ve `wearable_source_priority.py` (serverový soubor se nečetl); „shoda se serverem“ je v případech jen porovnání s pevnými hodnotami v testu.

### Dohledatelné test cases

<a id="symbol-4a3fb2feb70ba228"></a>
#### 6.1 Klíče rodin odpovídají seznamu serverových klíčů

**ID:** `SYMBOL-4a3fb2feb70ba228` · **Volání `test`:** ř. 37 · **Callback:** `37–44` · **Skupina:** [`main.@group:1`](#symbol-1ce6a7c662c3d0d9) · **Původní název:** `klíče rodin se shodují s PREF_KEY_MAP na serveru`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** Množina `prefKey` rodin je přesně `sleep`, `hrv`, `hr`, `steps`, `stress`, `bb`, `spo2` a `respiration`.

**Meze:** Serverový `PREF_KEY_MAP` se nečte; porovnává se s pevným seznamem v testu. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-e2eca029842742cf"></a>
#### 6.2 Jednozdrojové rodiny nenabízejí volbu a mají důvod

**ID:** `SYMBOL-e2eca029842742cf` · **Volání `test`:** ř. 46 · **Callback:** `46–53` · **Skupina:** [`main.@group:1`](#symbol-1ce6a7c662c3d0d9) · **Původní název:** `⛔ jednozdrojové rodiny nenabízejí volbu a MAJÍ důvod`

**Příprava:** Rodiny `hrv`, `stress`, `bb` a `respiration` z [`_family`](#symbol-4d35a643ca943c3f).

**Požadovaný assert contract:** Každá má `choosable` `false`, výchozí pořadí s 1 zdrojem a neprázdný `reason`.

**Meze:** Obsah důvodu se nekontroluje. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-2b89eb118962110e"></a>
#### 6.3 HRV zná jen Ouru a Garmin se do nabídky nesmí vrátit

**ID:** `SYMBOL-2b89eb118962110e` · **Volání `test`:** ř. 55 · **Callback:** `55–60` · **Skupina:** [`main.@group:1`](#symbol-1ce6a7c662c3d0d9) · **Původní název:** `⛔ HRV zná JEN Ouru — Garmin se do nabídky nesmí vrátit`

**Příprava:** Rodina `hrv` z [`_family`](#symbol-4d35a643ca943c3f).

**Požadovaný assert contract:** Výchozí pořadí je jen `WearableSourceIds.oura`, neobsahuje `WearableSourceIds.garmin` a důvod obsahuje „Connect IQ“.

**Meze:** „Nesmí vrátit“ je záměr; zkouší se jen výchozí pořadí. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-b8b61e2e58a4c3da"></a>
#### 6.4 Vícezdrojové rodiny mají výchozí pořadí jako serverový registr

**ID:** `SYMBOL-b8b61e2e58a4c3da` · **Volání `test`:** ř. 62 · **Callback:** `63–83` · **Skupina:** [`main.@group:1`](#symbol-1ce6a7c662c3d0d9) · **Původní název:** `vícezdrojové rodiny mají výchozí pořadí podle serverového registru`

**Příprava:** Rodiny `sleep`, `hr`, `steps` a `spo2` z [`_family`](#symbol-4d35a643ca943c3f).

**Požadovaný assert contract:** Spánek, tep a SpO₂ mají pořadí Oura, Garmin, Health Connect; kroky Garmin, Health Connect.

**Meze:** Serverový registr se nečte. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-77fab8f383e3da89"></a>
#### 6.5 Rodina „Pohyb“ zrcadlí volbu i do klíče kalorií

**ID:** `SYMBOL-77fab8f383e3da89` · **Volání `test`:** ř. 85 · **Callback:** `85–90` · **Skupina:** [`main.@group:1`](#symbol-1ce6a7c662c3d0d9) · **Původní název:** `rodina „Pohyb" zrcadlí volbu i do klíče kalorií`

**Příprava:** Rodina `steps` z [`_family`](#symbol-4d35a643ca943c3f).

**Požadovaný assert contract:** `mirrorPrefKeys` obsahuje `health_data_source_calories`.

**Meze:** Že by bez zrcadlení zůstaly kalorie na starém zdroji, je jen komentář. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-9bc9e24def2b30db"></a>
#### 6.6 Lokální klíč je předpona a serverový klíč

**ID:** `SYMBOL-9bc9e24def2b30db` · **Volání `test`:** ř. 92 · **Callback:** `92–95` · **Skupina:** [`main.@group:1`](#symbol-1ce6a7c662c3d0d9) · **Původní název:** `lokální klíč = prefix + serverový klíč`

**Příprava:** Rodiny `hr` a `bb` z [`_family`](#symbol-4d35a643ca943c3f).

**Požadovaný assert contract:** [`dataSourcePrefKeyFor`](../mobile/priority-ui.md#symbol-b1aca4c2569a6314) dá `health_data_source_hr` a `health_data_source_bb`.

**Meze:** Zkouší se jen tyto rodiny. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-8a0958c7c980f082"></a>
#### 6.7 U metriky s jediným možným zdrojem se volba nenabízí

**ID:** `SYMBOL-8a0958c7c980f082` · **Volání `testWidgets`:** ř. 129 · **Callback:** `130–141` · **Skupina:** [`main.@group:2`](#symbol-baec6a913170153e) · **Původní název:** `⛔ u metriky s jediným možným zdrojem se volba NENABÍZÍ`

**Příprava:** Obrazovka přes [`main.@group:2.pump`](#symbol-917a40a07ccf1859) s prázdným profilem.

**Požadovaný assert contract:** Text obsahující „Jediný možný zdroj:“ je vidět 4×, „Automaticky (výchozí)“ 4×, texty obsahující „Přednostně “ 11× a „Connect IQ“ právě jednou.

**Meze:** Které rodiny mají které texty, se nekontroluje; součet 11 rozpisuje jen komentář (3 + 3 + 2 + 3). Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-42659d63e3b2174a"></a>
#### 6.8 Je vidět, že volba zdroj jen upřednostní a nevypne

**ID:** `SYMBOL-42659d63e3b2174a` · **Volání `testWidgets`:** ř. 143 · **Callback:** `144–148` · **Skupina:** [`main.@group:2`](#symbol-baec6a913170153e) · **Původní název:** `⭐ je vidět, že volba zdroj jen upřednostní, ale nevypne`

**Příprava:** Obrazovka přes [`main.@group:2.pump`](#symbol-917a40a07ccf1859).

**Požadovaný assert contract:** Text obsahující „nevypne“ je vidět právě jednou a text obsahující „další“ aspoň jednou.

**Meze:** Celé znění se nekontroluje. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-19dac36002feb2e5"></a>
#### 6.9 Výchozí stav je „Automaticky“ s napsaným pořadím

**ID:** `SYMBOL-19dac36002feb2e5` · **Volání `testWidgets`:** ř. 150 · **Callback:** `151–161` · **Skupina:** [`main.@group:2`](#symbol-baec6a913170153e) · **Původní název:** `výchozí stav je „Automaticky" a je u něj napsané pořadí`

**Příprava:** Obrazovka přes [`main.@group:2.pump`](#symbol-917a40a07ccf1859).

**Požadovaný assert contract:** Text obsahující „Pořadí: Oura → Garmin → Health Connect“ je vidět 3× a „Pořadí: Garmin → Health Connect“ právě jednou.

**Meze:** Ke kterým rodinám texty patří, uvádí jen komentář. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-14c4ce9fb32a6487"></a>
#### 6.10 Volba se uloží lokálně i na server pod serverovým klíčem

**ID:** `SYMBOL-14c4ce9fb32a6487` · **Volání `testWidgets`:** ř. 163 · **Callback:** `164–184` · **Skupina:** [`main.@group:2`](#symbol-baec6a913170153e) · **Původní název:** `volba se uloží lokálně i na server pod serverovým klíčem`

**Příprava:** Obrazovka přes [`main.@group:2.pump`](#symbol-917a40a07ccf1859); klepnutí na první „Přednostně Garmin“.

**Požadovaný assert contract:** Předvolba `health_data_source_sleep` je `garmin_ciq`; poslední `updateProfile` posílá v `data_source_preferences` `sleep` → `garmin_ciq` a klíče `cgm` ani `hr` neobsahuje.

**Meze:** Že první „Přednostně Garmin“ patří spánku, je jen komentář; mělký merge na serveru se nezkouší. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-0d211a296104e51a"></a>
#### 6.11 Volba uložená na serveru se při otevření předvyplní

**ID:** `SYMBOL-0d211a296104e51a` · **Volání `testWidgets`:** ř. 186 · **Callback:** `187–204` · **Skupina:** [`main.@group:2`](#symbol-baec6a913170153e) · **Původní název:** `volba uložená na serveru se při otevření předvyplní`

**Příprava:** Profil s `hr` → `garmin_ciq` a nesmyslnou hodnotou u `spo2`; obrazovka přes [`main.@group:2.pump`](#symbol-917a40a07ccf1859).

**Požadovaný assert contract:** Text „Automaticky (výchozí)“ je vidět 4× a předvolba `health_data_source_hr` je `garmin_ciq`.

**Meze:** Komentář ř. 199–200 říká, že 3 karty zůstanou na „Automaticky“ a tep má vybraný Garmin; aserce počítá jen 4 popisky „Automaticky (výchozí)“ a vybranou volbu nekontroluje. Že nesmyslná hodnota u SpO₂ nic nerozbije, dokládá jen doběhnutí. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

<a id="symbol-571d708d49b76086"></a>
#### 6.12 Nedostupný server obrazovku neshodí

**ID:** `SYMBOL-571d708d49b76086` · **Volání `testWidgets`:** ř. 206 · **Callback:** `206–210` · **Skupina:** [`main.@group:2`](#symbol-baec6a913170153e) · **Původní název:** `nedostupný server obrazovku neshodí`

**Příprava:** `getProfile` vyhodí výjimku `offline`; obrazovka přes [`main.@group:2.pump`](#symbol-917a40a07ccf1859).

**Požadovaný assert contract:** Text „Automaticky (výchozí)“ je vidět 4×.

**Meze:** Hláška o chybě se nekontroluje. Vazba: mobilní katalog rodin a obrazovka priority nemají přijatou CALC kartu; serverová karta CALC-WEARABLE-SOURCE-RESOLUTION popisuje výběr zdroje na serveru, který případ nevolá.

### Vlastní pomocné definice a registrace

<a id="symbol-69a7506f412fadc3"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-69a7506f412fadc3` · **Umístění:** `24` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 12 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2`](#symbol-baec6a913170153e), [`main.@group:2.@setUp:1`](#symbol-9b98c7e525c9561e).

<a id="symbol-4d35a643ca943c3f"></a>
#### `_family`

**ID:** `SYMBOL-4d35a643ca943c3f` · **Umístění:** `26–27` · **Role:** pomocná definice

Vrátí první rodinu z `kWearableSourceFamilies` se zadaným `prefKey`. Podle výskytu jména ve zdroji ho používá 5 z 12 případů modulu (č. 6.2, 6.3, 6.4, 6.5, 6.6).

<a id="symbol-db30d980b0593e60"></a>
#### `main`

**ID:** `SYMBOL-db30d980b0593e60` · **Umístění:** `29–212` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu. Lokální `void main()` registruje `setUpAll` a 2 skupiny; volajícím je testovací framework.

<a id="symbol-224cc9a543dc12e6"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-224cc9a543dc12e6` · **Volání:** ř. 32 · **Umístění:** `32–34` · **Role:** registrační kořen

Jednou před případy zaregistruje náhradní hodnotu prázdné mapy pro mocktail.

<a id="symbol-1ce6a7c662c3d0d9"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1ce6a7c662c3d0d9` · **Volání:** ř. 36 · **Umístění:** `36–96` · **Role:** registrační kořen

Skupina `registr rodin zrcadlí server` registruje 6 případů (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6).

<a id="symbol-baec6a913170153e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-baec6a913170153e` · **Volání:** ř. 98 · **Umístění:** `98–211` · **Role:** registrační kořen

Skupina `obrazovka` registruje `setUp`, `tearDown` a 6 případů (č. 6.7, 6.8, 6.9, 6.10, 6.11, 6.12) a definuje lokální funkci [`main.@group:2.pump`](#symbol-917a40a07ccf1859).

<a id="symbol-9b98c7e525c9561e"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-9b98c7e525c9561e` · **Volání:** ř. 101 · **Umístění:** `101–109` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné předvolby, mock `ProfileRepository` s prázdným profilem a prázdnou odpovědí `updateProfile` a zaregistruje ho do `GetIt`.

<a id="symbol-e7fd1e81fa31ff57"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-e7fd1e81fa31ff57` · **Volání:** ř. 111 · **Umístění:** `111` · **Role:** registrační kořen

Po každém případu vynuluje `GetIt`.

<a id="symbol-917a40a07ccf1859"></a>
#### `main.@group:2.pump`

**ID:** `SYMBOL-917a40a07ccf1859` · **Umístění:** `113–127` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-baec6a913170153e)

Lokální funkce skupiny: vykreslí [`DataSourcePrioritySection`](../mobile/priority-ui.md#symbol-3e9e5914f3b52cfc) v `MaterialApp` s češtinou a počká na ustálení. Podle výskytu jména ve zdroji ho používá 6 z 12 případů modulu (č. 6.7, 6.8, 6.9, 6.10, 6.11, 6.12).

## Modul 7: `t2a_echo_plus_pruvodce_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/t2a_echo_plus_pruvodce_2026_09_30_test.dart`

Případy ověřují popisek pera ve shrnutí průvodce v2 [`wizardV2SummaryPenLabel`](../mobile/pruvodce-shrnuti.md#symbol-058e206a79d20fc7) a textovou přítomnost zápisů ve zdroji staršího průvodce v1. Hlavička (ř. 1–12) popisuje stav před opravou (shrnutí ukazovalo u Echo Plus „ručně“ a průvodce v1 měl „Podpora připravována“); je historická.

### Dohledatelné test cases

<a id="symbol-7e3d148e7571edec"></a>
#### 7.1 Shrnutí v2: Echo Plus má popisek „NovoPen Echo Plus“, ne „ručně“

**ID:** `SYMBOL-7e3d148e7571edec` · **Volání `test`:** ř. 27 · **Callback:** `27–38` · **Původní název:** `1) shrnutí v2: Echo Plus = „NovoPen Echo Plus", ne „ručně"`

**Příprava:** Česká lokalizace načtená přes `AppLocalizations.delegate`.

**Požadovaný assert contract:** [`wizardV2SummaryPenLabel`](../mobile/pruvodce-shrnuti.md#symbol-058e206a79d20fc7) vrátí pro `kPenTypeEchoPlus` „NovoPen Echo Plus“, pro `novopen6` „NovoPen 6“ a pro `none` text `wizardV2SummaryManual`.

**Meze:** Jen čeština; hodnota konstanty `kPenTypeEchoPlus` se nekontroluje. Vazba: [CALC-WIZARD-PS-FORMAT](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-summary-format).

<a id="symbol-4fb017fc40d71665"></a>
#### 7.2 Průvodce v1: Echo Plus volitelný, bez „Podpora připravována“ (textová kontrola zdroje)

**ID:** `SYMBOL-4fb017fc40d71665` · **Volání `test`:** ř. 40 · **Callback:** `40–47` · **Původní název:** `2) průvodce v1: Echo Plus volitelný, ⛔ „Podpora připravována"`

**Příprava:** Text souboru `lib/presentation/pages/wizard/wizard_page.dart` čtený za běhu (v tomto balíku nečten).

**Požadovaný assert contract:** Text neobsahuje `wizardPenEchoPlusComingSoon` a obsahuje `cubit.setPenType(kPenTypeEchoPlus)` i `penReadEchoPlusWarning`.

**Meze:** Jen přítomnost zápisů; že je volba klepnutelná, se nespouští. Vazba: případ je textová kontrola zdroje staršího průvodce; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-7fe965f7434b4c3a"></a>
#### `main`

**ID:** `SYMBOL-7fe965f7434b4c3a` · **Umístění:** `26–48` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 případy na nejvyšší úrovni; volajícím je testovací framework.

## Modul 8: `wizard_cubit_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_cubit_test.dart`

Případy a volání `blocTest` ověřují [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf) sestavený lokální funkcí [`main.createCubit`](#symbol-e9ba00c89f953d88) s mockem nastavení ze sdíleného helperu `createMockUserSettingsService` (mimo tento modul), mockem notifikátoru nastavení aplikace a mockem `ProfileRepository`, a stav [`WizardState`](../mobile/pruvodce-stav-a-rovnost.md#symbol-790f9c03e8eae578). Volání `blocTest` nejsou v evidenci samostatné test cases: jejich closure `build`, `act`, `seed`, `expect` a `verify` jsou vnořené funkce skupiny a popisuje je tabulka vnořených funkcí. Druhá skupina ověřuje značky výchozích zástupek prahů po [`WizardCubit.completeWizard`](../mobile/pruvodce-sdileny-cubit.md#symbol-f362d32cb2cbc629) přes [`AppSettingsSyncService.isSeededDefault`](../mobile/obnova-nastaveni.md#symbol-8109631b54f6e109) a [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e). Syntetický e-mail v jednom volání `blocTest` se neopisuje.

### Dohledatelné test cases

<a id="symbol-6facd525c25b9ce0"></a>
#### 8.1 Výchozí stav má krok 0

**ID:** `SYMBOL-6facd525c25b9ce0` · **Volání `test`:** ř. 59 · **Callback:** `59–64` · **Skupina:** [`main.@group:1`](#symbol-b277a699881fe89c) · **Původní název:** `initial state has step 0`

**Příprava:** Cubit z [`main.createCubit`](#symbol-e9ba00c89f953d88).

**Požadovaný assert contract:** `currentStep` je 0 a `isFirstStep` `true`; cubit se nakonec zavře.

**Meze:** Ostatní pole stavu se nekontrolují. Vazba: případ ověřuje stav kroků a jazyka průvodce; nejde o výpočet a přijatá CALC karta pro něj není.

<a id="symbol-6bf12785fca34102"></a>
#### 8.2 `detectLanguage` nastaví podporovaný jazyk

**ID:** `SYMBOL-6bf12785fca34102` · **Volání `test`:** ř. 218 · **Callback:** `218–223` · **Skupina:** [`main.@group:1`](#symbol-b277a699881fe89c) · **Původní název:** `detectLanguage sets supported locale`

**Příprava:** Cubit z [`main.createCubit`](#symbol-e9ba00c89f953d88); `detectLanguage` s lokalitou `sk`.

**Požadovaný assert contract:** `language` je `sk`.

**Meze:** Zkouší se jen slovenština. Vazba: případ ověřuje stav kroků a jazyka průvodce; nejde o výpočet a přijatá CALC karta pro něj není.

<a id="symbol-4f87ca9e8d890987"></a>
#### 8.3 `detectLanguage` ignoruje nepodporovaný jazyk

**ID:** `SYMBOL-4f87ca9e8d890987` · **Volání `test`:** ř. 225 · **Callback:** `225–230` · **Skupina:** [`main.@group:1`](#symbol-b277a699881fe89c) · **Původní název:** `detectLanguage ignores unsupported locale`

**Příprava:** Cubit z [`main.createCubit`](#symbol-e9ba00c89f953d88); `detectLanguage` s lokalitou `de`.

**Požadovaný assert contract:** `language` zůstane `cs`.

**Meze:** Zkouší se jen němčina. Vazba: případ ověřuje stav kroků a jazyka průvodce; nejde o výpočet a přijatá CALC karta pro něj není.

<a id="symbol-278ed6e3122bc55c"></a>
#### 8.4 `canSkip` je na kroku 0 nepravda, od kroku 1 pravda

**ID:** `SYMBOL-278ed6e3122bc55c` · **Volání `test`:** ř. 254 · **Callback:** `254–258` · **Skupina:** [`main.@group:1`](#symbol-b277a699881fe89c) · **Původní název:** `canSkip is false at step 0, true at step 1+`

**Příprava:** Stavy `WizardState` s kroky 0, 1 a 3.

**Požadovaný assert contract:** `canSkip` je postupně `false`, `true` a `true`.

**Meze:** Poslední krok se nezkouší. Vazba: případ ověřuje stav kroků a jazyka průvodce; nejde o výpočet a přijatá CALC karta pro něj není.

<a id="symbol-3f3c4b066a58ad77"></a>
#### 8.5 `isLastStep` platí jen na posledním kroku

**ID:** `SYMBOL-3f3c4b066a58ad77` · **Volání `test`:** ř. 260 · **Callback:** `260–266` · **Skupina:** [`main.@group:1`](#symbol-b277a699881fe89c) · **Původní název:** `isLastStep is true only at final step`

**Příprava:** Stavy s krokem `totalSteps - 1` a 0.

**Požadovaný assert contract:** `isLastStep` je `true` a `false`.

**Meze:** Hodnota `totalSteps` se nekontroluje. Vazba: případ ověřuje stav kroků a jazyka průvodce; nejde o výpočet a přijatá CALC karta pro něj není.

<a id="symbol-a151b2bcbebf94fb"></a>
#### 8.6 Prahy zapsané za uživatele jsou označené jako výchozí zástupky

**ID:** `SYMBOL-a151b2bcbebf94fb` · **Volání `test`:** ř. 276 · **Callback:** `276–300` · **Skupina:** [`main.@group:2`](#symbol-1fa8de04df62338e) · **Původní název:** `prahy zapsané za uživatele jsou označené jako zástupky`

**Příprava:** Prázdné předvolby; cubit z [`main.createCubit`](#symbol-e9ba00c89f953d88); [`WizardCubit.completeWizard`](../mobile/pruvodce-sdileny-cubit.md#symbol-f362d32cb2cbc629).

**Požadovaný assert contract:** [`AppSettingsSyncService.isSeededDefault`](../mobile/obnova-nastaveni.md#symbol-8109631b54f6e109) je `true` pro `notifRapidRiseThreshold`, `notifRapidFallThreshold` a `notifSignalLossMinutes`; [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e) má `thresholdsMayBeDefaults` `true`.

**Meze:** Hodnoty prahů se nekontrolují; že se pak nepushnou na server, je jen komentář. Vazba: případ ověřuje značky výchozích zástupek prahů v předvolbách; přijatá CALC karta pro ně není.

<a id="symbol-8310f776860c0d83"></a>
#### 8.7 Opakovaný průvodce nepřepíše uživatelovu ztrátu signálu

**ID:** `SYMBOL-8310f776860c0d83` · **Volání `test`:** ř. 302 · **Callback:** `302–322` · **Skupina:** [`main.@group:2`](#symbol-1fa8de04df62338e) · **Původní název:** `opakovaný průvodce NEPŘEPÍŠE uživatelovu ztrátu signálu`

**Příprava:** Předvolba `notifSignalLossMinutes` 30 min; cubit z [`main.createCubit`](#symbol-e9ba00c89f953d88); `completeWizard`.

**Požadovaný assert contract:** Předvolba zůstane 30 min a `isSeededDefault` pro ni je `false`.

**Meze:** Zkouší se jen tato předvolba; komentář o srážení na 15 min popisuje stav před opravou. Vazba: případ ověřuje značky výchozích zástupek prahů v předvolbách; přijatá CALC karta pro ně není.

### Vlastní pomocné definice a registrace

<a id="symbol-005a0e27ad4564ee"></a>
#### `MockAppSettingsNotifier`

**ID:** `SYMBOL-005a0e27ad4564ee` · **Umístění:** `18` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsNotifier` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-388d2ee0dc0e4af0), [`main.@setUp:1`](#symbol-49c11a51d202b736).

<a id="symbol-8d4454d0696f85d1"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-8d4454d0696f85d1` · **Umístění:** `20` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-388d2ee0dc0e4af0), [`main.@setUp:1`](#symbol-49c11a51d202b736).

<a id="symbol-388d2ee0dc0e4af0"></a>
#### `main`

**ID:** `SYMBOL-388d2ee0dc0e4af0` · **Umístění:** `22–324` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu (podle komentáře ř. 23–26 kvůli zápisu prahů do předvoleb při dokončení průvodce) a deklaruje pozdě nastavované mocky. Lokální `void main()` registruje `setUp` a 2 skupiny a definuje lokální funkci [`main.createCubit`](#symbol-e9ba00c89f953d88); volajícím je testovací framework.

<a id="symbol-49c11a51d202b736"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-49c11a51d202b736` · **Volání:** ř. 33 · **Umístění:** `33–49` · **Role:** registrační kořen

Před každým případem nastaví prázdné předvolby, mock nastavení ze sdíleného helperu, mock notifikátoru a mock profilu; `updateProfile` vrátí prázdnou mapu, `getProfile` `null` a `setLocale` i `setThemeMode` nic nevrátí.

<a id="symbol-e9ba00c89f953d88"></a>
#### `main.createCubit`

**ID:** `SYMBOL-e9ba00c89f953d88` · **Umístění:** `51–56` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-388d2ee0dc0e4af0)

Lokální funkce `main`: sestaví `WizardCubit` z mocků, nové `LibreLinkUpService` a mocku profilu. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 8.1, 8.2, 8.3, 8.6, 8.7); dále registrace [`main.@group:1`](#symbol-b277a699881fe89c).

<a id="symbol-b277a699881fe89c"></a>
#### `main.@group:1`

**ID:** `SYMBOL-b277a699881fe89c` · **Volání:** ř. 58 · **Umístění:** `58–267` · **Role:** registrační kořen

Skupina `WizardCubit` registruje 5 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5). Vedle případů obsahuje volání `blocTest`; jejich closure jsou ve vnořených funkcích.

<a id="symbol-1fa8de04df62338e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-1fa8de04df62338e` · **Volání:** ř. 275 · **Umístění:** `275–323` · **Role:** registrační kořen

Skupina `completeWizard × marker výchozích zástupek` registruje 2 případy (č. 8.6, 8.7). Komentář ř. 270–273 vysvětluje, proč se prahy zapsané průvodcem musí označit jako výchozí zástupky.

## Modul 9: `wizard_souhlas_verze_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/presentation/wizard/wizard_souhlas_verze_2026_09_2x_test.dart`

Případy ověřují výběr verze souhlasu v průvodci [`verzeSouhlasuVPruvodci`](../mobile/pruvodce-shrnuti.md#symbol-32809f5005f89bf7) (pořadí verze účelu, globální verze a `kConsentVersion`) nad katalogy z helperů [`_katalogPoUcelech`](#symbol-379c432818fdf07a) a [`_katalogStaryServer`](#symbol-74babdf84e2a6165) převedenými přes [`parseConsentTexts`](../mobile/souhlasy-data.md#symbol-2d94ace626e625d9) a kartu „Pomoct s laděním aplikace“ v [`SummaryStep`](../mobile/pruvodce-shrnuti.md#symbol-10d53f229cbd6464) s mockem `ConsentsRepository` v `GetIt`. Hlavička (ř. 1–20) popisuje nález V3-F a stav před V3-Z (průvodce posílal konstantu); je historická. Mock nastavení ve skupině karty pochází ze sdíleného helperu `createMockUserSettingsService` mimo tento modul.

### Dohledatelné test cases

<a id="symbol-09a38e4a5cb01816"></a>
#### 9.1 Server s verzí účelu: verze 6, ne globální 5

**ID:** `SYMBOL-09a38e4a5cb01816` · **Volání `test`:** ř. 101 · **Callback:** `101–106` · **Skupina:** [`main.@group:1`](#symbol-90d8922eb38a771a) · **Původní název:** `server s per-účel verzí ⇒ verze účelu 6, ⛔ ne globální 5`

**Příprava:** Mock `getTexts` vrátí katalog z [`_katalogPoUcelech`](#symbol-379c432818fdf07a) převedený přes `parseConsentTexts`.

**Požadovaný assert contract:** [`verzeSouhlasuVPruvodci`](../mobile/pruvodce-shrnuti.md#symbol-32809f5005f89bf7) pro `_ucel` a jazyk `cs` vrátí `6`.

**Meze:** Zkouší se jen účel `analytics_diagnostics`. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

<a id="symbol-89b0d832cc801ebb"></a>
#### 9.2 Starší server bez verze účelu: globální 5

**ID:** `SYMBOL-89b0d832cc801ebb` · **Volání `test`:** ř. 108 · **Callback:** `108–113` · **Skupina:** [`main.@group:1`](#symbol-90d8922eb38a771a) · **Původní název:** `starší server bez per-účel verze ⇒ globální 5`

**Příprava:** Mock `getTexts` vrátí katalog z [`_katalogStaryServer`](#symbol-74babdf84e2a6165) převedený přes `parseConsentTexts`.

**Požadovaný assert contract:** [`verzeSouhlasuVPruvodci`](../mobile/pruvodce-shrnuti.md#symbol-32809f5005f89bf7) vrátí `5`.

**Meze:** Jediný účel. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

<a id="symbol-5f1f59545a4ffe8c"></a>
#### 9.3 Texty nejdou načíst: `kConsentVersion` jako dosud

**ID:** `SYMBOL-5f1f59545a4ffe8c` · **Volání `test`:** ř. 115 · **Callback:** `116–124` · **Skupina:** [`main.@group:1`](#symbol-90d8922eb38a771a) · **Původní název:** `texty nejdou načíst ⇒ kConsentVersion jako dosud (⛔ nehází)`

**Příprava:** Mock `getTexts` vyhodí výjimku `offline`.

**Požadovaný assert contract:** [`verzeSouhlasuVPruvodci`](../mobile/pruvodce-shrnuti.md#symbol-32809f5005f89bf7) vrátí `kConsentVersion` a nevyhodí výjimku.

**Meze:** Hodnota konstanty se nekontroluje. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

<a id="symbol-b707bcc6b7b51a88"></a>
#### 9.4 Server texty nemá (`available: false`): `kConsentVersion`

**ID:** `SYMBOL-b707bcc6b7b51a88` · **Volání `test`:** ř. 126 · **Callback:** `126–135` · **Skupina:** [`main.@group:1`](#symbol-90d8922eb38a771a) · **Původní název:** `server texty nemá (available: false) ⇒ kConsentVersion`

**Příprava:** Mock `getTexts` vrátí `parseConsentTexts` z mapy s `available: false`.

**Požadovaný assert contract:** [`verzeSouhlasuVPruvodci`](../mobile/pruvodce-shrnuti.md#symbol-32809f5005f89bf7) vrátí `kConsentVersion`.

**Meze:** Jediný tvar odpovědi. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

<a id="symbol-7ad26934215c0570"></a>
#### 9.5 Jazyk se serveru předá

**ID:** `SYMBOL-7ad26934215c0570` · **Volání `test`:** ř. 137 · **Callback:** `138–145` · **Skupina:** [`main.@group:1`](#symbol-90d8922eb38a771a) · **Původní název:** `jazyk se serveru předá (texty v jazyce, ve kterém je člověk čte)`

**Příprava:** Katalog z [`_katalogPoUcelech`](#symbol-379c432818fdf07a); volání s jazykem `en`.

**Požadovaný assert contract:** `getTexts` se zavolá s `locale` `en` právě 1×.

**Meze:** Výsledná verze se nekontroluje. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

<a id="symbol-22ede86051984f81"></a>
#### 9.6 Server s verzí účelu: průvodce pošle 6 bez otisku

**ID:** `SYMBOL-22ede86051984f81` · **Volání `testWidgets`:** ř. 248 · **Callback:** `249–255` · **Skupina:** [`main.@group:2`](#symbol-4404442b851f3180) · **Původní název:** `⭐ server s per-účel verzí ⇒ průvodce posílá 6 (bez otisku)`

**Příprava:** Katalog z [`_katalogPoUcelech`](#symbol-379c432818fdf07a); přepínač zapnutý přes [`main.@group:2.zapniDiagnostiku`](#symbol-690820d082245598).

**Požadovaný assert contract:** Zachycené argumenty `grant` jsou `_ucel`, `6`, `cs` a `null` (otisk textu se neposílá).

**Meze:** Že průvodce ukazuje vlastní popisek místo právního textu, je jen komentář. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

<a id="symbol-b7840e030c72427d"></a>
#### 9.7 Starší server: průvodce pošle globální 5

**ID:** `SYMBOL-b7840e030c72427d` · **Volání `testWidgets`:** ř. 257 · **Callback:** `257–262` · **Skupina:** [`main.@group:2`](#symbol-4404442b851f3180) · **Původní název:** `starší server bez per-účel verze ⇒ globální 5`

**Příprava:** Katalog z [`_katalogStaryServer`](#symbol-74babdf84e2a6165); přepínač zapnutý přes [`main.@group:2.zapniDiagnostiku`](#symbol-690820d082245598).

**Požadovaný assert contract:** Zachycené argumenty `grant` jsou `_ucel`, `5`, `cs` a `null`.

**Meze:** Jediný účel. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

<a id="symbol-0851785f7f79a23a"></a>
#### 9.8 Texty nejdou načíst: průvodce pošle `kConsentVersion`

**ID:** `SYMBOL-0851785f7f79a23a` · **Volání `testWidgets`:** ř. 264 · **Callback:** `265–273` · **Skupina:** [`main.@group:2`](#symbol-4404442b851f3180) · **Původní název:** `texty nejdou načíst ⇒ kConsentVersion jako dosud`

**Příprava:** Mock `getTexts` vyhodí výjimku `offline`; přepínač zapnutý přes [`main.@group:2.zapniDiagnostiku`](#symbol-690820d082245598).

**Požadovaný assert contract:** Zachycené argumenty `grant` jsou `_ucel`, `kConsentVersion`, `cs` a `null`.

**Meze:** Hláška o chybě se nekontroluje. Vazba: [CALC-WIZARD-PS-CONSENT-VERSION](../../technika/pruvodce-profil-a-shrnuti.md#calc-wizard-diagnostics-version).

### Vlastní pomocné definice a registrace

<a id="symbol-9ca10032bd65982f"></a>
#### `_MockRepo`

**ID:** `SYMBOL-9ca10032bd65982f` · **Umístění:** `44` · **Role:** atrapa nebo třída na oko

Mock `ConsentsRepository` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:1`](#symbol-90d8922eb38a771a), [`main.@group:1.@setUp:1`](#symbol-d5e44763f8e1b746), [`main.@group:2`](#symbol-4404442b851f3180), [`main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18).

<a id="symbol-d01249cb8485ffe2"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-d01249cb8485ffe2` · **Umístění:** `46` · **Role:** atrapa nebo třída na oko

Mock `AppSettingsNotifier` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2`](#symbol-4404442b851f3180), [`main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18).

<a id="symbol-de2156dc29a76057"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-de2156dc29a76057` · **Umístění:** `48` · **Role:** atrapa nebo třída na oko

Mock `ProfileRepository` z mocktail bez vlastní logiky. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2`](#symbol-4404442b851f3180), [`main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18).

<a id="symbol-379c432818fdf07a"></a>
#### `_katalogPoUcelech`

**ID:** `SYMBOL-379c432818fdf07a` · **Umístění:** `52–72` · **Role:** pomocná definice

Doc komentář na ř. 52–53, deklarace na ř. 54: vrátí odpověď `/consents/texts` s globální verzí 5, jazykem `cs`, dostupnými texty a účely `analytics_diagnostics` ve verzi 6 (otisk `hash-v6`) a `care_analytics` ve verzi 5. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 9.1, 9.5, 9.6).

<a id="symbol-74babdf84e2a6165"></a>
#### `_katalogStaryServer`

**ID:** `SYMBOL-74babdf84e2a6165` · **Umístění:** `74–86` · **Role:** pomocná definice

Doc komentář na ř. 74, deklarace na ř. 75: vrátí odpověď s globální verzí 5 a účelem `analytics_diagnostics` bez vlastní verze (otisk `hash-v5`). Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 9.2, 9.7).

<a id="symbol-d45e87fa85848e2d"></a>
#### `main`

**ID:** `SYMBOL-d45e87fa85848e2d` · **Umístění:** `88–275` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-90d8922eb38a771a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-90d8922eb38a771a` · **Volání:** ř. 94 · **Umístění:** `94–146` · **Role:** registrační kořen

Skupina `verzeSouhlasuVPruvodci — stejné pořadí jako obrazovka souhlasů` registruje `setUp` a 5 případů (č. 9.1, 9.2, 9.3, 9.4, 9.5).

<a id="symbol-d5e44763f8e1b746"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-d5e44763f8e1b746` · **Volání:** ř. 97 · **Umístění:** `97–99` · **Role:** registrační kořen

Před každým případem skupiny vytvoří nový mock `ConsentsRepository`.

<a id="symbol-4404442b851f3180"></a>
#### `main.@group:2`

**ID:** `SYMBOL-4404442b851f3180` · **Volání:** ř. 151 · **Umístění:** `151–274` · **Role:** registrační kořen

Skupina `SummaryStep — karta „Pomoct s laděním aplikace" (grant)` registruje `setUp`, `tearDown` a 3 případy (č. 9.6, 9.7, 9.8) a definuje lokální funkce [`main.@group:2.cubit`](#symbol-077123c415968d6e), [`main.@group:2.loader`](#symbol-2295e2ab0d158ae8), [`main.@group:2.host`](#symbol-3c1b16e5c9837430), [`main.@group:2.zapniDiagnostiku`](#symbol-690820d082245598).

<a id="symbol-33b5db5aac46df18"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-33b5db5aac46df18` · **Volání:** ř. 157 · **Umístění:** `157–180` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné předvolby, mock nastavení, notifikátoru a profilu (`setLocale` nic nevrátí, `getProfile` vrátí `null`, `updateProfile` prázdnou mapu), mock `ConsentsRepository` s prázdnou mapou udělených souhlasů a tichým `grant`, vynuluje `GetIt` a mock do něj zaregistruje.

<a id="symbol-cb36fe08ad7784cb"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-cb36fe08ad7784cb` · **Volání:** ř. 182 · **Umístění:** `182–184` · **Role:** registrační kořen

Po každém případu vynuluje `GetIt`.

<a id="symbol-077123c415968d6e"></a>
#### `main.@group:2.cubit`

**ID:** `SYMBOL-077123c415968d6e` · **Umístění:** `186–191` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-4404442b851f3180)

Lokální funkce skupiny: sestaví `WizardCubit` z mocků skupiny a nové `LibreLinkUpService`. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho helper [`main.@group:2.zapniDiagnostiku`](#symbol-690820d082245598).

<a id="symbol-2295e2ab0d158ae8"></a>
#### `main.@group:2.loader`

**ID:** `SYMBOL-2295e2ab0d158ae8` · **Umístění:** `193–201` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-4404442b851f3180)

Lokální funkce skupiny: vrátí `WizardSetupStatus` se zadaným typem senzoru a se všemi příznaky nastavení `true`. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho helper [`main.@group:2.host`](#symbol-3c1b16e5c9837430).

<a id="symbol-3c1b16e5c9837430"></a>
#### `main.@group:2.host`

**ID:** `SYMBOL-3c1b16e5c9837430` · **Umístění:** `203–218` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-4404442b851f3180)

Lokální funkce skupiny: zabalí [`SummaryStep`](../mobile/pruvodce-shrnuti.md#symbol-10d53f229cbd6464) s loaderem [`main.@group:2.loader`](#symbol-2295e2ab0d158ae8) do `BlocProvider` se zadaným cubitem a do `MaterialApp` s češtinou. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho helper [`main.@group:2.zapniDiagnostiku`](#symbol-690820d082245598).

<a id="symbol-690820d082245598"></a>
#### `main.@group:2.zapniDiagnostiku`

**ID:** `SYMBOL-690820d082245598` · **Umístění:** `221–246` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-4404442b851f3180)

Lokální funkce skupiny (doc komentář ř. 220): vykreslí [`main.@group:2.host`](#symbol-3c1b16e5c9837430) s cubitem z [`main.@group:2.cubit`](#symbol-077123c415968d6e), ověří jediný přepínač „Pomoct s laděním aplikace“, posune se k němu a klepne; vrátí argumenty zachycené z `grant` (účel, verze, jazyk, otisk), pak vykreslí prázdný widget a cubit zavře. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 9.6, 9.7, 9.8).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper, metoda nebo lokální funkce, jinak registrace; jiná closure vlastníkem není (closure uvnitř closure má vlastníka jako její nejbližší předek, který closure není; volání `blocTest` identitu nemá, jeho callbacky včetně vnořených výběrů `having`, `when`, `thenAnswer`, `verify` a `verifyNever` vlastní skupina); u členů tříd je vlastníkem třída. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř bezprostředně obalující identity v kvalifikovaném jménu. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-9a76841c81b62ca2"></a>`SYMBOL-9a76841c81b62ca2` · 45 | `_najdi.@zeServeru:1`, callback `zeServeru` | [helper `_najdi`](#symbol-f37b69c26b1e11d5) | Asynchronně vyhodí chybu předanou helperu. |
| <a id="symbol-acefd9c048dba78b"></a>`SYMBOL-acefd9c048dba78b` · 46 | `_najdi.@zTelefonu:1`, callback `zTelefonu` | [helper `_najdi`](#symbol-f37b69c26b1e11d5) | Vrátí `null` (kód v telefonu uložený není). |
| <a id="symbol-98adac91f5912715"></a>`SYMBOL-98adac91f5912715` · 47 | `_najdi.@ulozDoTelefonu:1`, callback `ulozDoTelefonu` | [helper `_najdi`](#symbol-f37b69c26b1e11d5) | Nic neuloží. |
| <a id="symbol-a499b0ef44ae9bd9"></a>`SYMBOL-a499b0ef44ae9bd9` · 82 | `_pametPera.@sort:1`, komparátor `sort` | [helper `_pametPera`](#symbol-04a4fab610577478) | Řadí dávky sestupně podle času. |
| <a id="symbol-92ef804afe056947"></a>`SYMBOL-92ef804afe056947` · 298–301 | `main.@group:2.@setUp:1.@setMockMethodCallHandler:1`, obsluha kanálu `setMockMethodCallHandler` | [registrace `main.@group:2.@setUp:1`](#symbol-059209a377f13dba) | Na `startNovoPenScan` vrátí aktuální odpověď pera, jinak `null`. |
| <a id="symbol-b2e7d63ee14eb375"></a>`SYMBOL-b2e7d63ee14eb375` · 305 | `main.@group:2.@setUp:1.@when:1`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-059209a377f13dba) | Stub `getPenAutoPrimeSettings` s libovolným sériovým číslem. |
| <a id="symbol-5b7cc1df5b68aee9"></a>`SYMBOL-5b7cc1df5b68aee9` · 306–308 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-059209a377f13dba) | Vrátí nastavení z mapy podle sériového čísla, jinak `PenAutoPrimeSettings.off`. |
| <a id="symbol-60c594348e4d650a"></a>`SYMBOL-60c594348e4d650a` · 310 | `main.@group:2.@setUp:1.@when:2`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-059209a377f13dba) | Stub `getPenAutoPrimeMarks`. |
| <a id="symbol-c444267286e19f3f"></a>`SYMBOL-c444267286e19f3f` · 311 | `main.@group:2.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-059209a377f13dba) | Vrátí kopii mapy značek. |
| <a id="symbol-7ef2362bd4ff10de"></a>`SYMBOL-7ef2362bd4ff10de` · 312–320 | `main.@group:2.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-059209a377f13dba) | Zapíše značku pro UUID, při `null` ji smaže. |
| <a id="symbol-a4c3d3c2c470fe78"></a>`SYMBOL-a4c3d3c2c470fe78` · 312 | `main.@group:2.@setUp:1.@when:3`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-059209a377f13dba) | Stub `setPenAutoPrimeMark` s libovolnými argumenty. |
| <a id="symbol-dcf6408251b88182"></a>`SYMBOL-dcf6408251b88182` · 352 | `main.@group:2.radky.@sort:1`, komparátor `sort` | [helper `main.@group:2.radky`](#symbol-1145bbbd5999c4e6) | Řadí řádky vzestupně podle času. |
| <a id="symbol-9f62b46f7425266e"></a>`SYMBOL-9f62b46f7425266e` · 422 | `main.@group:2.@test:2.@where:1`, filtr `where` | [případ 2.12 `main.@group:2.@test:2`](#symbol-500a24e6b41a294e) | Ponechá řádky s `isPrime`. |
| <a id="symbol-be266ae874676977"></a>`SYMBOL-be266ae874676977` · 433 | `main.@group:2.@test:3.@where:1`, filtr `where` | [případ 2.13 `main.@group:2.@test:3`](#symbol-a83eabc4de2a9133) | Ponechá řádky s `isPrime`. |
| <a id="symbol-bb4649258821e077"></a>`SYMBOL-bb4649258821e077` · 444 | `main.@group:2.@test:4.@where:1`, filtr `where` | [případ 2.14 `main.@group:2.@test:4`](#symbol-077db4e0e407c166) | Ponechá řádky s `isPrime`. |
| <a id="symbol-3c56b826932bea63"></a>`SYMBOL-3c56b826932bea63` · 499 | `main.@group:2.@test:6.@where:1`, filtr `where` | [případ 2.16 `main.@group:2.@test:6`](#symbol-cdf08aac626d2c04) | Ponechá řádky s `isPrime`. |
| <a id="symbol-679f319659c33b9b"></a>`SYMBOL-679f319659c33b9b` · 536 | `main.@group:3.@setUp:1.@when:1`, výraz `when` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Stub `isOnline` mocku připojení. |
| <a id="symbol-a2da20f44cbd7ac6"></a>`SYMBOL-a2da20f44cbd7ac6` · 537 | `main.@group:3.@setUp:1.@when:2`, výraz `when` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Stub `onConnectivityChanged`. |
| <a id="symbol-f9b06728cf7c9509"></a>`SYMBOL-f9b06728cf7c9509` · 538 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Vrátí prázdný proud. |
| <a id="symbol-7e27f201998dee78"></a>`SYMBOL-7e27f201998dee78` · 545–549 | `main.@group:3.@setUp:1.@when:3`, výraz `when` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Stub `post` mocku Dio s libovolnou cestou, daty a volbami. |
| <a id="symbol-a519be0294c8365d"></a>`SYMBOL-a519be0294c8365d` · 550–579 | `main.@group:3.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Falešný server: zapíše tělo do seznamu odeslaných; novou dávku podle klíče idempotence uloží celou, u existující přepíše jen `is_prime`; vrátí odpověď 201 s počty přijatých a duplicitních dávek. |
| <a id="symbol-14705855277b30f8"></a>`SYMBOL-14705855277b30f8` · 581 | `main.@group:3.@setUp:1.@when:4`, výraz `when` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Stub `delete` mocku Dio. |
| <a id="symbol-af06bb55022a30da"></a>`SYMBOL-af06bb55022a30da` · 583–587 | `main.@group:3.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Vrátí odpověď 204 pro zadanou cestu. |
| <a id="symbol-adda9b8a783f7383"></a>`SYMBOL-adda9b8a783f7383` · 591 | `main.@group:3.@setUp:1.@when:5`, výraz `when` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Stub `getPenAutoPrimeSettings` s libovolným sériovým číslem. |
| <a id="symbol-189a57e7f7faebc9"></a>`SYMBOL-189a57e7f7faebc9` · 592 | `main.@group:3.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-9408247db875b78e) | Vrátí `_zapnuto`. |
| <a id="symbol-04e108bb36ed7ec2"></a>`SYMBOL-04e108bb36ed7ec2` · 641 | `main.@group:3.odeslano.@singleWhere:1`, filtr `singleWhere` | [helper `main.@group:3.odeslano`](#symbol-5317d2ca5bef0b5b) | Vybere dávku se shodným `idempotency_key`. |
| <a id="symbol-f459c37ed0f79541"></a>`SYMBOL-f459c37ed0f79541` · 703 | `main.@group:4.@setUp:1.@when:1`, výraz `when` | [registrace `main.@group:4.@setUp:1`](#symbol-7c211e850d904e2a) | Stub čtení trezoru s libovolným klíčem. |
| <a id="symbol-1dfeadd929a92fb9"></a>`SYMBOL-1dfeadd929a92fb9` · 704 | `main.@group:4.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-7c211e850d904e2a) | Vrátí hodnotu trezoru pro klíč. |
| <a id="symbol-8b9a0d06695b4cf3"></a>`SYMBOL-8b9a0d06695b4cf3` · 706–709 | `main.@group:4.@setUp:1.@when:2`, výraz `when` | [registrace `main.@group:4.@setUp:1`](#symbol-7c211e850d904e2a) | Stub zápisu do trezoru s libovolným klíčem a hodnotou. |
| <a id="symbol-7f0a00e3a2d3cd5c"></a>`SYMBOL-7f0a00e3a2d3cd5c` · 710–718 | `main.@group:4.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-7c211e850d904e2a) | Zapíše hodnotu, při `null` klíč smaže. |
| <a id="symbol-9e258b550a8c713e"></a>`SYMBOL-9e258b550a8c713e` · 719–721 | `main.@group:4.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-7c211e850d904e2a) | Smaže klíč z trezoru. |
| <a id="symbol-be04b4c4c043a908"></a>`SYMBOL-be04b4c4c043a908` · 719 | `main.@group:4.@setUp:1.@when:3`, výraz `when` | [registrace `main.@group:4.@setUp:1`](#symbol-7c211e850d904e2a) | Stub mazání z trezoru s libovolným klíčem. |
| <a id="symbol-4d45546fa5ff517d"></a>`SYMBOL-4d45546fa5ff517d` · 775–780 | `main.@group:5.@testWidgets:1.@builder:1`, builder `StatefulBuilder` | [případ 2.24 `main.@group:5.@testWidgets:1`](#symbol-abc8afe58d21155a) | Sestaví [`main.@group:5.app`](#symbol-a0c393dd9d4b09f2) se sekcí pera s aktuální hodnotou. |
| <a id="symbol-3ea1fdbd86efd98d"></a>`SYMBOL-3ea1fdbd86efd98d` · 778 | `main.@group:5.@testWidgets:1.@builder:1.@onChanged:1`, callback `onChanged` | [případ 2.24 `main.@group:5.@testWidgets:1`](#symbol-abc8afe58d21155a) | Uloží novou hodnotu přes `setState`. |
| <a id="symbol-2c46eeedd41c5ff1"></a>`SYMBOL-2c46eeedd41c5ff1` · 778 | `main.@group:5.@testWidgets:1.@builder:1.@onChanged:1.@setState:1`, callback `setState` | [případ 2.24 `main.@group:5.@testWidgets:1`](#symbol-abc8afe58d21155a) | Přepíše místní hodnotu. |
| <a id="symbol-55e76981c6f56e74"></a>`SYMBOL-55e76981c6f56e74` · 808 | `main.@group:5.@testWidgets:2.@onChanged:1`, callback `onChanged` | [případ 2.25 `main.@group:5.@testWidgets:2`](#symbol-70e1060e238d248e) | Nic nedělá. |
| <a id="symbol-8a0e7d255d1696ae"></a>`SYMBOL-8a0e7d255d1696ae` · 71 | `_pametPera.@sort:1`, komparátor `sort` | [helper `_pametPera`](#symbol-8e55198705ae7926) | Řadí dávky sestupně podle času. |
| <a id="symbol-52839c344c49ace4"></a>`SYMBOL-52839c344c49ace4` · 144–147 | `main.@group:2.@setUp:1.@setMockMethodCallHandler:1`, obsluha kanálu `setMockMethodCallHandler` | [registrace `main.@group:2.@setUp:1`](#symbol-37604228b60a522c) | Na `startNovoPenScan` vrátí aktuální odpověď pera, jinak `null`. |
| <a id="symbol-85188b4c324eb90e"></a>`SYMBOL-85188b4c324eb90e` · 337 | `main.@group:3.@setUp:1.@when:1`, výraz `when` | [registrace `main.@group:3.@setUp:1`](#symbol-696d2259cfaa08a6) | Stub `getPenConfigs`. |
| <a id="symbol-37bbff042d8ab7f3"></a>`SYMBOL-37bbff042d8ab7f3` · 338–340 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-696d2259cfaa08a6) | Vrátí jediné pero `_serial` s názvem „Rychlé“ a typem `rapid`. |
| <a id="symbol-7cefb32bda4c77ea"></a>`SYMBOL-7cefb32bda4c77ea` · 346–362 | `main.@group:3.@setUp:1.@setMockMethodCallHandler:1`, obsluha kanálu `setMockMethodCallHandler` | [registrace `main.@group:3.@setUp:1`](#symbol-696d2259cfaa08a6) | Zapíše volání; start při běžícím čtení vyhodí `ALREADY_SCANNING`, jinak vrátí budoucnost nového čtení; stop ukončí běžící čtení chybou `SCAN_CANCELLED`. |
| <a id="symbol-26bc7bea40f9d56b"></a>`SYMBOL-26bc7bea40f9d56b` · 377–382 | `main.@group:3.otevriSken.@builder:1`, builder `Builder` | [helper `main.@group:3.otevriSken`](#symbol-e9b1483b4baf832b) | Sestaví `Scaffold` s tlačítkem „sken“. |
| <a id="symbol-b1006e0c90f7af43"></a>`SYMBOL-b1006e0c90f7af43` · 379 | `main.@group:3.otevriSken.@builder:1.@onPressed:1`, callback `onPressed` | [helper `main.@group:3.otevriSken`](#symbol-e9b1483b4baf832b) | Otevře [`showPenScanSheet`](../mobile/pen-sken-panel.md#symbol-fef66617ec38c7ba). |
| <a id="symbol-5db25913f8878a02"></a>`SYMBOL-5db25913f8878a02` · 68 | `main.@group:1.@test:1.@expand:1`, rozbalení `expand` | [případ 4.1 `main.@group:1.@test:1`](#symbol-97e01e9d9cebb2e9) | Rozbalí řádky skupin modelu. |
| <a id="symbol-fc8f6ed6b11d75d0"></a>`SYMBOL-fc8f6ed6b11d75d0` · 69 | `main.@group:1.@test:1.@firstWhere:1`, filtr `firstWhere` | [případ 4.1 `main.@group:1.@test:1`](#symbol-97e01e9d9cebb2e9) | Najde řádek `steps`. |
| <a id="symbol-1f35d19b092413f9"></a>`SYMBOL-1f35d19b092413f9` · 84 | `main.@group:1.@test:2.@expand:1`, rozbalení `expand` | [případ 4.2 `main.@group:1.@test:2`](#symbol-00132ca412c42271) | Rozbalí řádky skupin modelu. |
| <a id="symbol-41ae21bd3c759250"></a>`SYMBOL-41ae21bd3c759250` · 84 | `main.@group:1.@test:2.@map:1`, projekce `map` | [případ 4.2 `main.@group:1.@test:2`](#symbol-00132ca412c42271) | Vezme klíč metriky řádku. |
| <a id="symbol-b64c8be0f804bd80"></a>`SYMBOL-b64c8be0f804bd80` · 105 | `main.@group:1.@test:3.@expand:1`, rozbalení `expand` | [případ 4.3 `main.@group:1.@test:3`](#symbol-999d0bf1f3f0c6d2) | Rozbalí řádky skupin modelu. |
| <a id="symbol-432d4cc5c648c5e5"></a>`SYMBOL-432d4cc5c648c5e5` · 106 | `main.@group:1.@test:3.@firstWhere:1`, filtr `firstWhere` | [případ 4.3 `main.@group:1.@test:3`](#symbol-999d0bf1f3f0c6d2) | Najde řádek `resting_hr`. |
| <a id="symbol-eec385482d26cc5d"></a>`SYMBOL-eec385482d26cc5d` · 127 | `main.@group:1.@test:4.@map:1`, projekce `map` | [případ 4.4 `main.@group:1.@test:4`](#symbol-b589301a66a4d486) | Vezme skupinu. |
| <a id="symbol-8fe2bbdf3bfc6fe7"></a>`SYMBOL-8fe2bbdf3bfc6fe7` · 140 | `main.@group:1.@test:5.@expand:1`, rozbalení `expand` | [případ 4.5 `main.@group:1.@test:5`](#symbol-79c7f67994df24bb) | Rozbalí řádky skupin modelu. |
| <a id="symbol-07edf799f69990d5"></a>`SYMBOL-07edf799f69990d5` · 141 | `main.@group:1.@test:5.@firstWhere:1`, filtr `firstWhere` | [případ 4.5 `main.@group:1.@test:5`](#symbol-79c7f67994df24bb) | Najde řádek `nova_metrika`. |
| <a id="symbol-a4f3986f8b5f482e"></a>`SYMBOL-a4f3986f8b5f482e` · 159 | `main.@group:2.@test:1.@where:1`, filtr `where` | [případ 4.6 `main.@group:2.@test:1`](#symbol-8f170a8449007c79) | Ponechá naměřené řádky. |
| <a id="symbol-db57f3d80a3d43ae"></a>`SYMBOL-db57f3d80a3d43ae` · 159 | `main.@group:2.@test:1.@expand:1`, rozbalení `expand` | [případ 4.6 `main.@group:2.@test:1`](#symbol-8f170a8449007c79) | Rozbalí řádky skupin modelu. |
| <a id="symbol-1b15ecf59645f88d"></a>`SYMBOL-1b15ecf59645f88d` · 168 | `main.@group:2.@test:1.@expand:2`, rozbalení `expand` | [případ 4.6 `main.@group:2.@test:1`](#symbol-8f170a8449007c79) | Rozbalí řádky skupin modelu. |
| <a id="symbol-ed7bc0fa2c6aee4f"></a>`SYMBOL-ed7bc0fa2c6aee4f` · 169 | `main.@group:2.@test:1.@firstWhere:1`, filtr `firstWhere` | [případ 4.6 `main.@group:2.@test:1`](#symbol-8f170a8449007c79) | Najde řádek `sleep_duration`. |
| <a id="symbol-871a5475a2c18b59"></a>`SYMBOL-871a5475a2c18b59` · 186 | `main.@group:3.@test:1.@expand:1`, rozbalení `expand` | [případ 4.7 `main.@group:3.@test:1`](#symbol-265a102aed174e1d) | Rozbalí řádky skupin modelu. |
| <a id="symbol-bc882c82ae4df3bc"></a>`SYMBOL-bc882c82ae4df3bc` · 187 | `main.@group:3.@test:1.@firstWhere:1`, filtr `firstWhere` | [případ 4.7 `main.@group:3.@test:1`](#symbol-265a102aed174e1d) | Najde řádek `spo2_avg`. |
| <a id="symbol-7f220da4882951bf"></a>`SYMBOL-7f220da4882951bf` · 191 | `main.@group:3.@test:1.@map:1`, projekce `map` | [případ 4.7 `main.@group:3.@test:1`](#symbol-265a102aed174e1d) | Vezme klíč metriky řádku. |
| <a id="symbol-b3c7ebbd433f3ba1"></a>`SYMBOL-b3c7ebbd433f3ba1` · 199 | `main.@group:3.@test:2.@expand:1`, rozbalení `expand` | [případ 4.8 `main.@group:3.@test:2`](#symbol-e67987af6116176b) | Rozbalí řádky skupin modelu. |
| <a id="symbol-48fceadd107b5f9b"></a>`SYMBOL-48fceadd107b5f9b` · 200 | `main.@group:3.@test:2.@firstWhere:1`, filtr `firstWhere` | [případ 4.8 `main.@group:3.@test:2`](#symbol-e67987af6116176b) | Najde řádek `spo2_avg`. |
| <a id="symbol-418e7241773d6a00"></a>`SYMBOL-418e7241773d6a00` · 212 | `main.@group:3.@test:3.@expand:1`, rozbalení `expand` | [případ 4.9 `main.@group:3.@test:3`](#symbol-22a7fe764bd2a37f) | Rozbalí řádky skupin modelu. |
| <a id="symbol-9f4a9bd70362ad71"></a>`SYMBOL-9f4a9bd70362ad71` · 213 | `main.@group:3.@test:3.@firstWhere:1`, filtr `firstWhere` | [případ 4.9 `main.@group:3.@test:3`](#symbol-22a7fe764bd2a37f) | Najde řádek `spo2_avg`. |
| <a id="symbol-f2fd210985145624"></a>`SYMBOL-f2fd210985145624` · 224 | `main.@group:3.@test:4.@expand:1`, rozbalení `expand` | [případ 4.10 `main.@group:3.@test:4`](#symbol-362ea86267b16cb5) | Rozbalí řádky skupin modelu. |
| <a id="symbol-689843c0f2d43580"></a>`SYMBOL-689843c0f2d43580` · 225 | `main.@group:3.@test:4.@firstWhere:1`, filtr `firstWhere` | [případ 4.10 `main.@group:3.@test:4`](#symbol-362ea86267b16cb5) | Najde řádek `spo2_measurements`. |
| <a id="symbol-9cf3514ba27c5511"></a>`SYMBOL-9cf3514ba27c5511` · 188 | `main.@group:4.@test:3.@addTearDown:1`, callback `addTearDown` | [případ 5.13 `main.@group:4.@test:3`](#symbol-2c47ae510db6d729) | Po případu odebere posluchače [`main.@group:4.@test:3.listener`](#symbol-d0cf0c44003aa957). |
| <a id="symbol-48ea1639127833ed"></a>`SYMBOL-48ea1639127833ed` · 225–228 | `main.@group:5.@testWidgets:1.@builder:1`, builder brány | [případ 5.15 `main.@group:5.@testWidgets:1`](#symbol-3606df0af2f6e9d8) | Zapamatuje si záměr a vrátí text `card`. |
| <a id="symbol-b448704ef02c78a4"></a>`SYMBOL-b448704ef02c78a4` · 242–244 | `main.@group:5.@testWidgets:2.@builder:1`, builder brány | [případ 5.16 `main.@group:5.@testWidgets:2`](#symbol-fa649ce8bae81150) | Při `WearableIntent.dontUse` vrátí prázdný widget, jinak text `card`. |
| <a id="symbol-7ed484cc17c86a2b"></a>`SYMBOL-7ed484cc17c86a2b` · 27 | `_family.@firstWhere:1`, filtr `firstWhere` | [helper `_family`](#symbol-4d35a643ca943c3f) | Shoda `prefKey` rodiny. |
| <a id="symbol-18228154db25110a"></a>`SYMBOL-18228154db25110a` · 40 | `main.@group:1.@test:1.@map:1`, projekce `map` | [případ 6.1 `main.@group:1.@test:1`](#symbol-4a3fb2feb70ba228) | Vezme `prefKey` rodiny. |
| <a id="symbol-15be3c3755955b4a"></a>`SYMBOL-15be3c3755955b4a` · 104 | `main.@group:2.@setUp:1.@when:1`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-9b98c7e525c9561e) | Stub `getProfile`. |
| <a id="symbol-2fe00d3239dea50c"></a>`SYMBOL-2fe00d3239dea50c` · 105 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-9b98c7e525c9561e) | Vrátí prázdný profil. |
| <a id="symbol-f79df98d8a109e23"></a>`SYMBOL-f79df98d8a109e23` · 106 | `main.@group:2.@setUp:1.@when:2`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-9b98c7e525c9561e) | Stub `updateProfile` s libovolnou mapou. |
| <a id="symbol-233c51befb09d095"></a>`SYMBOL-233c51befb09d095` · 107 | `main.@group:2.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-9b98c7e525c9561e) | Vrátí prázdnou mapu. |
| <a id="symbol-df1d230d39176205"></a>`SYMBOL-df1d230d39176205` · 174 | `main.@group:2.@testWidgets:4.@verify:1`, výraz `verify` | [případ 6.10 `main.@group:2.@testWidgets:4`](#symbol-14c4ce9fb32a6487) | Zachytí argument volání `updateProfile`. |
| <a id="symbol-1047d4ca9d4c340c"></a>`SYMBOL-1047d4ca9d4c340c` · 188 | `main.@group:2.@testWidgets:5.@when:1`, výraz `when` | [případ 6.11 `main.@group:2.@testWidgets:5`](#symbol-0d211a296104e51a) | Stub `getProfile`. |
| <a id="symbol-3bd192692af591d7"></a>`SYMBOL-3bd192692af591d7` · 189–195 | `main.@group:2.@testWidgets:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 6.11 `main.@group:2.@testWidgets:5`](#symbol-0d211a296104e51a) | Vrátí profil s předvolbami `hr` a `spo2`. |
| <a id="symbol-b9b3c3324cba4f7b"></a>`SYMBOL-b9b3c3324cba4f7b` · 207 | `main.@group:2.@testWidgets:6.@when:1`, výraz `when` | [případ 6.12 `main.@group:2.@testWidgets:6`](#symbol-571d708d49b76086) | Stub `getProfile`, který pak vyhodí výjimku (`thenThrow`). |
| <a id="symbol-e51b1491e17e87e8"></a>`SYMBOL-e51b1491e17e87e8` · 40 | `main.@setUp:1.@when:1`, výraz `when` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Stub `updateProfile` s libovolnou mapou. |
| <a id="symbol-7073a2848ae1401c"></a>`SYMBOL-7073a2848ae1401c` · 41 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Vrátí prázdnou mapu. |
| <a id="symbol-55955de3ab4cf9eb"></a>`SYMBOL-55955de3ab4cf9eb` · 44 | `main.@setUp:1.@when:2`, výraz `when` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Stub `getProfile`. |
| <a id="symbol-764412e2feb51220"></a>`SYMBOL-764412e2feb51220` · 44 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Vrátí `null` (profil není). |
| <a id="symbol-3f82b63c1de1981e"></a>`SYMBOL-3f82b63c1de1981e` · 47 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Nic nevrátí. |
| <a id="symbol-9909af5e1ca8398f"></a>`SYMBOL-9909af5e1ca8398f` · 47 | `main.@setUp:1.@when:3`, výraz `when` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Stub `setLocale` s libovolnou hodnotou. |
| <a id="symbol-700fe6f17ac1ad90"></a>`SYMBOL-700fe6f17ac1ad90` · 48 | `main.@setUp:1.@when:4`, výraz `when` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Stub `setThemeMode` s libovolnou hodnotou. |
| <a id="symbol-7391b2cd339d41cb"></a>`SYMBOL-7391b2cd339d41cb` · 48 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-49c11a51d202b736) | Nic nevrátí. |
| <a id="symbol-ba056238cffd55b8"></a>`SYMBOL-ba056238cffd55b8` · 68–73 | `main.@group:1.@build:1`, blocTest „loadExisting populates state from settings“, `build` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Nastaví mock nastavení: jazyk `en` a typ senzoru `libre3`; vrátí cubit z [`main.createCubit`](#symbol-e9ba00c89f953d88). |
| <a id="symbol-ab2d0ae28f088001"></a>`SYMBOL-ab2d0ae28f088001` · 69 | `main.@group:1.@build:1.@when:1`, výraz `when` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Stub `getLanguage`. |
| <a id="symbol-e059a64729fea9c9"></a>`SYMBOL-e059a64729fea9c9` · 69 | `main.@group:1.@build:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vrátí `en`. |
| <a id="symbol-6b775ad2e01670d8"></a>`SYMBOL-6b775ad2e01670d8` · 70 | `main.@group:1.@build:1.@when:2`, výraz `when` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Stub `getSensorType`. |
| <a id="symbol-1843a0cde4ac2244"></a>`SYMBOL-1843a0cde4ac2244` · 71 | `main.@group:1.@build:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vrátí `libre3`. |
| <a id="symbol-5a4f8c6cd9e3aae0"></a>`SYMBOL-5a4f8c6cd9e3aae0` · 74 | `main.@group:1.@act:1`, blocTest „loadExisting populates state from settings“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `loadExisting`. |
| <a id="symbol-f114a44487391bc4"></a>`SYMBOL-f114a44487391bc4` · 75–79 | `main.@group:1.@expect:1`, blocTest „loadExisting populates state from settings“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává jediný stav s jazykem `en` a typem senzoru `libre3`. |
| <a id="symbol-e5c132fde4fdc86d"></a>`SYMBOL-e5c132fde4fdc86d` · 77 | `main.@group:1.@expect:1.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `language` k porovnání. |
| <a id="symbol-5e4e6c2e155ee938"></a>`SYMBOL-5e4e6c2e155ee938` · 78 | `main.@group:1.@expect:1.@having:2`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `sensorType` k porovnání. |
| <a id="symbol-e767e61101abd8a8"></a>`SYMBOL-e767e61101abd8a8` · 85 | `main.@group:1.@act:2`, blocTest „v1NextStep increments currentStep“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `v1NextStep` na cubitu z `build: createCubit`. |
| <a id="symbol-13f7116a1cc9407f"></a>`SYMBOL-13f7116a1cc9407f` · 86–88 | `main.@group:1.@expect:2`, blocTest „v1NextStep increments currentStep“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává jediný stav s `currentStep` 1. |
| <a id="symbol-32aae19d452010d8"></a>`SYMBOL-32aae19d452010d8` · 87 | `main.@group:1.@expect:2.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `currentStep` k porovnání. |
| <a id="symbol-6515b8dc87ebb059"></a>`SYMBOL-6515b8dc87ebb059` · 94 | `main.@group:1.@seed:1`, blocTest „v1PreviousStep decrements currentStep“, `seed` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Výchozí stav s krokem 2. |
| <a id="symbol-0f331c6e02d4b1c3"></a>`SYMBOL-0f331c6e02d4b1c3` · 95 | `main.@group:1.@act:3`, blocTest „v1PreviousStep decrements currentStep“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `v1PreviousStep`. |
| <a id="symbol-e9fe0754a311031d"></a>`SYMBOL-e9fe0754a311031d` · 96–98 | `main.@group:1.@expect:3`, blocTest „v1PreviousStep decrements currentStep“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává jediný stav s `currentStep` 1. |
| <a id="symbol-54b21f8bd9d15955"></a>`SYMBOL-54b21f8bd9d15955` · 97 | `main.@group:1.@expect:3.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `currentStep` k porovnání. |
| <a id="symbol-a1b376a10119a6ef"></a>`SYMBOL-a1b376a10119a6ef` · 104 | `main.@group:1.@act:4`, blocTest „v1PreviousStep does nothing at step 0“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `v1PreviousStep` na kroku 0. |
| <a id="symbol-bc32c4dc4da434f9"></a>`SYMBOL-bc32c4dc4da434f9` · 105 | `main.@group:1.@expect:4`, blocTest „v1PreviousStep does nothing at step 0“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává prázdný seznam stavů (žádná změna). |
| <a id="symbol-569bd8d1e5b0800f"></a>`SYMBOL-569bd8d1e5b0800f` · 111 | `main.@group:1.@seed:2`, blocTest „v1NextStep does nothing at last step“, `seed` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Výchozí stav s posledním krokem `totalSteps - 1`. |
| <a id="symbol-231faf89e36fc9a2"></a>`SYMBOL-231faf89e36fc9a2` · 112 | `main.@group:1.@act:5`, blocTest „v1NextStep does nothing at last step“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `v1NextStep`. |
| <a id="symbol-b7244d39e76ec989"></a>`SYMBOL-b7244d39e76ec989` · 113 | `main.@group:1.@expect:5`, blocTest „v1NextStep does nothing at last step“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává prázdný seznam stavů. |
| <a id="symbol-c542e9c7483baaf5"></a>`SYMBOL-c542e9c7483baaf5` · 119 | `main.@group:1.@act:6`, blocTest „setLanguage updates state and persists“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `setLanguage` s `sk`. |
| <a id="symbol-5acd4195032e9e55"></a>`SYMBOL-5acd4195032e9e55` · 120–122 | `main.@group:1.@expect:6`, blocTest „setLanguage updates state and persists“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává jediný stav s jazykem `sk`. |
| <a id="symbol-aa6bf5ad486c0895"></a>`SYMBOL-aa6bf5ad486c0895` · 121 | `main.@group:1.@expect:6.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `language` k porovnání. |
| <a id="symbol-98eab3a145902ade"></a>`SYMBOL-98eab3a145902ade` · 123–125 | `main.@group:1.@verify:1`, blocTest „setLanguage updates state and persists“, `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Ověří volání notifikátoru. |
| <a id="symbol-113236afb88838ca"></a>`SYMBOL-113236afb88838ca` · 124 | `main.@group:1.@verify:1.@verify:1`, výraz `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Volání `setLocale` s `sk` právě 1×. |
| <a id="symbol-093662c9a6841c8d"></a>`SYMBOL-093662c9a6841c8d` · 131 | `main.@group:1.@act:7`, blocTest „setPenType updates state and persists“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `setPenType` s `novopen6`. |
| <a id="symbol-e99acf44130fafe8"></a>`SYMBOL-e99acf44130fafe8` · 132–134 | `main.@group:1.@expect:7`, blocTest „setPenType updates state and persists“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává jediný stav s typem pera `novopen6`. |
| <a id="symbol-9bc1744b53dda3b2"></a>`SYMBOL-9bc1744b53dda3b2` · 133 | `main.@group:1.@expect:7.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `penType` k porovnání. |
| <a id="symbol-1c2c978558c76dfb"></a>`SYMBOL-1c2c978558c76dfb` · 135–137 | `main.@group:1.@verify:2`, blocTest „setPenType updates state and persists“, `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Ověří uložení typu pera. |
| <a id="symbol-f34d9efb16a1ff6f"></a>`SYMBOL-f34d9efb16a1ff6f` · 136 | `main.@group:1.@verify:2.@verify:1`, výraz `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Volání `setPenType` s `novopen6` právě 1×. |
| <a id="symbol-5e1427389ae3c1db"></a>`SYMBOL-5e1427389ae3c1db` · 143 | `main.@group:1.@act:8`, blocTest „setSensorType updates state and persists“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `setSensorType` s `dexcom_g7`. |
| <a id="symbol-c9efe5f2cd3376cd"></a>`SYMBOL-c9efe5f2cd3376cd` · 144–147 | `main.@group:1.@expect:8`, blocTest „setSensorType updates state and persists“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává jediný stav s typem senzoru `dexcom_g7`. |
| <a id="symbol-be6b6ad2c8a86f5c"></a>`SYMBOL-be6b6ad2c8a86f5c` · 146 | `main.@group:1.@expect:8.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `sensorType` k porovnání. |
| <a id="symbol-a4af2ae4d0207025"></a>`SYMBOL-a4af2ae4d0207025` · 148–150 | `main.@group:1.@verify:3`, blocTest „setSensorType updates state and persists“, `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Ověří uložení typu senzoru. |
| <a id="symbol-51dec21a085e82b7"></a>`SYMBOL-51dec21a085e82b7` · 149 | `main.@group:1.@verify:3.@verify:1`, výraz `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Volání `setSensorType` s `dexcom_g7` právě 1×. |
| <a id="symbol-b3e1f1f14e8469cc"></a>`SYMBOL-b3e1f1f14e8469cc` · 156 | `main.@group:1.@act:9`, blocTest „completeWizard sets flag and emits saving states“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `completeWizard`. |
| <a id="symbol-8865e9c9d867a587"></a>`SYMBOL-8865e9c9d867a587` · 157–160 | `main.@group:1.@expect:9`, blocTest „completeWizard sets flag and emits saving states“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává stav s `isSaving` `true` a pak `false`. |
| <a id="symbol-192eb2aa836d06a0"></a>`SYMBOL-192eb2aa836d06a0` · 158 | `main.@group:1.@expect:9.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `isSaving` k porovnání. |
| <a id="symbol-e8ae26e47061bed8"></a>`SYMBOL-e8ae26e47061bed8` · 159 | `main.@group:1.@expect:9.@having:2`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `isSaving` k porovnání. |
| <a id="symbol-a840f31d9a352acf"></a>`SYMBOL-a840f31d9a352acf` · 161–163 | `main.@group:1.@verify:4`, blocTest „completeWizard sets flag and emits saving states“, `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Ověří uložení příznaku dokončení. |
| <a id="symbol-77b6116b29517817"></a>`SYMBOL-77b6116b29517817` · 162 | `main.@group:1.@verify:4.@verify:1`, výraz `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Volání `setWizardCompleted(true)` právě 1×. |
| <a id="symbol-97d609cdc9b7c3ac"></a>`SYMBOL-97d609cdc9b7c3ac` · 171 | `main.@group:1.@act:10`, blocTest „lluLogin s prázdnými poli ŘEKNE proč (nemlčí)“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `lluLogin` s prázdnými poli. |
| <a id="symbol-130b1124d440329a"></a>`SYMBOL-130b1124d440329a` · 172–180 | `main.@group:1.@expect:10`, blocTest „lluLogin s prázdnými poli ŘEKNE proč (nemlčí)“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává stav s `lluStatus` `LluLoginStatus.error` a `lluError` `WizardCubit.lluMissingCredentials`. Komentář o dřívějším holém `return` je historický. |
| <a id="symbol-8c2684017e40da47"></a>`SYMBOL-8c2684017e40da47` · 174 | `main.@group:1.@expect:10.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `lluStatus` k porovnání. |
| <a id="symbol-65992d5e27f2d627"></a>`SYMBOL-65992d5e27f2d627` · 176 | `main.@group:1.@expect:10.@having:2`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `lluError` k porovnání. |
| <a id="symbol-84c1632eb129ed1d"></a>`SYMBOL-84c1632eb129ed1d` · 181–185 | `main.@group:1.@verify:5`, blocTest „lluLogin s prázdnými poli ŘEKNE proč (nemlčí)“, `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Ověří, že se nic neuložilo. Komentář ř. 182 slibuje i to, že se nevolá síť; ověřuje se jen, že se nezavolá uložení e-mailu a hesla LibreLinkUp. |
| <a id="symbol-40d0e8e8a83d64c9"></a>`SYMBOL-40d0e8e8a83d64c9` · 183 | `main.@group:1.@verify:5.@verifyNever:1`, výraz `verifyNever` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | `setLluEmail` s libovolnou hodnotou se nezavolá. |
| <a id="symbol-20dbe9833e2343d9"></a>`SYMBOL-20dbe9833e2343d9` · 184 | `main.@group:1.@verify:5.@verifyNever:2`, výraz `verifyNever` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | `setLluPassword` s libovolnou hodnotou se nezavolá. |
| <a id="symbol-80d7d2668e2eaeaf"></a>`SYMBOL-80d7d2668e2eaeaf` · 191–194 | `main.@group:1.@act:11`, blocTest „lluLogin s vyplněným e-mailem, ale bez hesla → stejná hláška“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Nastaví syntetický e-mail (hodnota se neopisuje) a zavolá `lluLogin`. |
| <a id="symbol-9a367e1d63165244"></a>`SYMBOL-9a367e1d63165244` · 196–202 | `main.@group:1.@expect:11`, blocTest „lluLogin s vyplněným e-mailem, ale bez hesla → stejná hláška“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Se `skip: 1` (první stav je podle komentáře jen zápis e-mailu) očekává stav s `lluError` `WizardCubit.lluMissingCredentials`. |
| <a id="symbol-eac9437d1f1adf88"></a>`SYMBOL-eac9437d1f1adf88` · 198 | `main.@group:1.@expect:11.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `lluError` k porovnání. |
| <a id="symbol-27df524465dfd96e"></a>`SYMBOL-27df524465dfd96e` · 208 | `main.@group:1.@act:12`, blocTest „v1SkipWizard marks wizard as completed“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `v1SkipWizard`. |
| <a id="symbol-15bac762e73cebf6"></a>`SYMBOL-15bac762e73cebf6` · 209–212 | `main.@group:1.@expect:12`, blocTest „v1SkipWizard marks wizard as completed“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává stav s `isSaving` `true` a pak `false`. |
| <a id="symbol-d5f8b64555199d0b"></a>`SYMBOL-d5f8b64555199d0b` · 210 | `main.@group:1.@expect:12.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `isSaving` k porovnání. |
| <a id="symbol-4d0a345a85f212f4"></a>`SYMBOL-4d0a345a85f212f4` · 211 | `main.@group:1.@expect:12.@having:2`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `isSaving` k porovnání. |
| <a id="symbol-db2e3fa552604389"></a>`SYMBOL-db2e3fa552604389` · 213–215 | `main.@group:1.@verify:6`, blocTest „v1SkipWizard marks wizard as completed“, `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Ověří uložení příznaku dokončení. |
| <a id="symbol-e8b064cc8b0d7b62"></a>`SYMBOL-e8b064cc8b0d7b62` · 214 | `main.@group:1.@verify:6.@verify:1`, výraz `verify` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Volání `setWizardCompleted(true)` právě 1×. |
| <a id="symbol-74f57718e2847e40"></a>`SYMBOL-74f57718e2847e40` · 237 | `main.@group:1.@act:13`, blocTest „setGlucoseUnit switches to mg/dL and converts targets (Q2m)“, `act` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Zavolá `setGlucoseUnit` s `mg/dL`. |
| <a id="symbol-0b82805671775fff"></a>`SYMBOL-0b82805671775fff` · 238–251 | `main.@group:1.@expect:13`, blocTest „setGlucoseUnit switches to mg/dL and converts targets (Q2m)“, `expect` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Očekává stav s jednotkou `mg/dL` a cíli `WizardState.defaultLowMgDl` a `WizardState.defaultHighMgDl`. Komentář ř. 233–234 uvádí převod 3,8/7,8 mmol/l na 68/140 mg/dl a že se výchozí hodnoty shodují náhodou; aserce proto převod cílů od dosazení výchozích hodnot neodliší. Převod cílů: [CALC-LOCAL-GLUCOSE-CONVERSION](../../technika/mistni-nastaveni.md) (volání `blocTest` není samostatný případ). |
| <a id="symbol-98cd42de3dd86431"></a>`SYMBOL-98cd42de3dd86431` · 240 | `main.@group:1.@expect:13.@having:1`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `glucoseUnit` k porovnání. |
| <a id="symbol-38206d6403de18fb"></a>`SYMBOL-38206d6403de18fb` · 242 | `main.@group:1.@expect:13.@having:2`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `glucoseTargetLow` k porovnání. |
| <a id="symbol-2d8552376decde17"></a>`SYMBOL-2d8552376decde17` · 247 | `main.@group:1.@expect:13.@having:3`, výběr `having` | [registrace `main.@group:1`](#symbol-b277a699881fe89c) | Vybere ze stavu `glucoseTargetHigh` k porovnání. |
| <a id="symbol-4859b6c15ab7dc24"></a>`SYMBOL-4859b6c15ab7dc24` · 102 | `main.@group:1.@test:1.@when:1`, výraz `when` | [případ 9.1 `main.@group:1.@test:1`](#symbol-09a38e4a5cb01816) | Stub `getTexts` s libovolným jazykem. |
| <a id="symbol-55259af132af43fb"></a>`SYMBOL-55259af132af43fb` · 103 | `main.@group:1.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.1 `main.@group:1.@test:1`](#symbol-09a38e4a5cb01816) | Vrátí katalog z [`_katalogPoUcelech`](#symbol-379c432818fdf07a) přes `parseConsentTexts`. |
| <a id="symbol-548623ef659c1bca"></a>`SYMBOL-548623ef659c1bca` · 109 | `main.@group:1.@test:2.@when:1`, výraz `when` | [případ 9.2 `main.@group:1.@test:2`](#symbol-89b0d832cc801ebb) | Stub `getTexts` s libovolným jazykem. |
| <a id="symbol-b107cbf4705124ca"></a>`SYMBOL-b107cbf4705124ca` · 110 | `main.@group:1.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.2 `main.@group:1.@test:2`](#symbol-89b0d832cc801ebb) | Vrátí katalog z [`_katalogStaryServer`](#symbol-74babdf84e2a6165) přes `parseConsentTexts`. |
| <a id="symbol-3e9e13cb0498e252"></a>`SYMBOL-3e9e13cb0498e252` · 117 | `main.@group:1.@test:3.@when:1`, výraz `when` | [případ 9.3 `main.@group:1.@test:3`](#symbol-5f1f59545a4ffe8c) | Stub `getTexts` s libovolným jazykem, který pak vyhodí výjimku (`thenThrow`). |
| <a id="symbol-56bce3f3319ee51e"></a>`SYMBOL-56bce3f3319ee51e` · 127 | `main.@group:1.@test:4.@when:1`, výraz `when` | [případ 9.4 `main.@group:1.@test:4`](#symbol-b707bcc6b7b51a88) | Stub `getTexts` s libovolným jazykem. |
| <a id="symbol-11a58e77392dbb63"></a>`SYMBOL-11a58e77392dbb63` · 128 | `main.@group:1.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.4 `main.@group:1.@test:4`](#symbol-b707bcc6b7b51a88) | Vrátí `parseConsentTexts` z mapy s `available: false`. |
| <a id="symbol-4c8374a5c1215794"></a>`SYMBOL-4c8374a5c1215794` · 139 | `main.@group:1.@test:5.@when:1`, výraz `when` | [případ 9.5 `main.@group:1.@test:5`](#symbol-7ad26934215c0570) | Stub `getTexts` s libovolným jazykem. |
| <a id="symbol-9a3a9fb13bd70990"></a>`SYMBOL-9a3a9fb13bd70990` · 140 | `main.@group:1.@test:5.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.5 `main.@group:1.@test:5`](#symbol-7ad26934215c0570) | Vrátí katalog z [`_katalogPoUcelech`](#symbol-379c432818fdf07a) přes `parseConsentTexts`. |
| <a id="symbol-cb572974c0078e28"></a>`SYMBOL-cb572974c0078e28` · 144 | `main.@group:1.@test:5.@verify:1`, výraz `verify` | [případ 9.5 `main.@group:1.@test:5`](#symbol-7ad26934215c0570) | Volání `getTexts` s jazykem `en`. |
| <a id="symbol-6f437aed2f420623"></a>`SYMBOL-6f437aed2f420623` · 162 | `main.@group:2.@setUp:1.@when:1`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Stub `setLocale` s libovolnou hodnotou. |
| <a id="symbol-9f9a5daa924fccfd"></a>`SYMBOL-9f9a5daa924fccfd` · 162 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Nic nevrátí. |
| <a id="symbol-315967a432c9ecb1"></a>`SYMBOL-315967a432c9ecb1` · 163 | `main.@group:2.@setUp:1.@when:2`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Stub `getProfile`. |
| <a id="symbol-f8ebcb2d3fc79497"></a>`SYMBOL-f8ebcb2d3fc79497` · 163 | `main.@group:2.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Vrátí `null`. |
| <a id="symbol-1bc823a634d7182e"></a>`SYMBOL-1bc823a634d7182e` · 164 | `main.@group:2.@setUp:1.@when:3`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Stub `updateProfile` s libovolnou mapou. |
| <a id="symbol-fc23d3cbb09c0cdb"></a>`SYMBOL-fc23d3cbb09c0cdb` · 165 | `main.@group:2.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Vrátí prázdnou mapu. |
| <a id="symbol-5608a470caf5bb33"></a>`SYMBOL-5608a470caf5bb33` · 168 | `main.@group:2.@setUp:1.@when:4`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Stub `getGrantedMap`. |
| <a id="symbol-c9d7fb7f3a5e5f63"></a>`SYMBOL-c9d7fb7f3a5e5f63` · 169 | `main.@group:2.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Vrátí prázdnou mapu udělených souhlasů. |
| <a id="symbol-24287842d1d87b2b"></a>`SYMBOL-24287842d1d87b2b` · 171–176 | `main.@group:2.@setUp:1.@when:5`, výraz `when` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Stub `grant` s libovolným účelem, verzí, jazykem a otiskem. |
| <a id="symbol-9ca09c01c9cb6f7b"></a>`SYMBOL-9ca09c01c9cb6f7b` · 177 | `main.@group:2.@setUp:1.@thenAnswer:5`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-33b5db5aac46df18) | Nic nevrátí. |
| <a id="symbol-c41c1f1e10cf1973"></a>`SYMBOL-c41c1f1e10cf1973` · 212–213 | `main.@group:2.host.@builder:1`, builder `Builder` | [helper `main.@group:2.host`](#symbol-3c1b16e5c9837430) | Sestaví [`SummaryStep`](../mobile/pruvodce-shrnuti.md#symbol-10d53f229cbd6464) s loaderem [`main.@group:2.loader`](#symbol-2295e2ab0d158ae8) a zavolá jeho `build`. |
| <a id="symbol-cd14ead6a24b52f7"></a>`SYMBOL-cd14ead6a24b52f7` · 235–240 | `main.@group:2.zapniDiagnostiku.@verify:1`, výraz `verify` | [helper `main.@group:2.zapniDiagnostiku`](#symbol-690820d082245598) | Zachytí argumenty volání `grant` (účel, verze, jazyk, otisk). |
| <a id="symbol-2ba42991849ef302"></a>`SYMBOL-2ba42991849ef302` · 250 | `main.@group:2.@testWidgets:1.@when:1`, výraz `when` | [případ 9.6 `main.@group:2.@testWidgets:1`](#symbol-22ede86051984f81) | Stub `getTexts` s libovolným jazykem. |
| <a id="symbol-6dc05b6a54eee8de"></a>`SYMBOL-6dc05b6a54eee8de` · 251 | `main.@group:2.@testWidgets:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.6 `main.@group:2.@testWidgets:1`](#symbol-22ede86051984f81) | Vrátí katalog z [`_katalogPoUcelech`](#symbol-379c432818fdf07a) přes `parseConsentTexts`. |
| <a id="symbol-ec64b4c00a5b451b"></a>`SYMBOL-ec64b4c00a5b451b` · 258 | `main.@group:2.@testWidgets:2.@when:1`, výraz `when` | [případ 9.7 `main.@group:2.@testWidgets:2`](#symbol-b7840e030c72427d) | Stub `getTexts` s libovolným jazykem. |
| <a id="symbol-e0b7d34d4112b78c"></a>`SYMBOL-e0b7d34d4112b78c` · 259 | `main.@group:2.@testWidgets:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 9.7 `main.@group:2.@testWidgets:2`](#symbol-b7840e030c72427d) | Vrátí katalog z [`_katalogStaryServer`](#symbol-74babdf84e2a6165) přes `parseConsentTexts`. |
| <a id="symbol-5a98d7d0bd29cf76"></a>`SYMBOL-5a98d7d0bd29cf76` · 266 | `main.@group:2.@testWidgets:3.@when:1`, výraz `when` | [případ 9.8 `main.@group:2.@testWidgets:3`](#symbol-0851785f7f79a23a) | Stub `getTexts` s libovolným jazykem, který pak vyhodí výjimku (`thenThrow`). |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „bezpečný směr“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Případy 1.8 a 7.2 ověřují zdroj aplikace jen textovou přítomností zápisu v souboru, ne během. Hlavičky a komentáře o rozhodnutích a stavu před opravou („dnes“, „dřív“, „na kódu před … spadne“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`; obsah všech devíti modulů se shoduje se zmrazeným pinem a rozsahy se neposunuly. Přiřazení všech 386 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/presentation/pages/food/barcode_scanner_page.dart` a `lib/presentation/pages/wizard/wizard_page.dart`. Nečetl se sdílený testovací helper `test/helpers/mock_user_settings_service.dart`, nativní `NovoPenPlugin.kt` ani serverové soubory zmíněné v komentářích (`backend/main.py`, `backend/services/insulin_service.py`, `wearable_source_priority.py`). Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
