# Testy mobilu: opakovaný dotaz, hlášky chyb serveru, obnova prahů, varování o verzi, hlavičky LLU, pojistka monitoringu, odesílání podle značky a zdroje dat

**Vlastník oblasti:** vývoj / mobilní testy opakovaného ověření stavu, převodu chyb serveru na hlášky, obnovy a zálohy nastavení, neblokujícího varování o novější verzi, hlaviček požadavku LLU na pozadí, pojistky monitoringu, výběru bodů k odeslání, umlčení hlášek nositelných zdrojů a tichého kanálu a rozporu zdrojů dat.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `app_settings_sync_pull_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `5bc4eda02`). Odebrané registrace posunuly čítače `@…:N`: jméno, které na HEAD patří jiné registraci, popisuje registraci na HEAD a jména, která na HEAD neexistují, mají kartu „Vyřazená jednotka“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/poll_until_test.dart` | `fe3368272832387d0aa743b79f9384aeec3c81c7b238ece9fba7e815cca429e6` | 106 |
| `mobile/test/core/server_error_message_test.dart` | `f697399185e2836ca438a0d15316ce37ff55f7ab524094647469939930cb9933` | 254 |
| `mobile/test/core/services/app_settings_sync_pull_test.dart` | `5f72e3cd5dbd4f2841382f672a3723903a4bc279eec95f34b7be9a01ad9bbbd9` | 466 |
| `mobile/test/core/services/app_version_gate_newer_test.dart` | `4c9f90bb2389b8ef5aa02fece5be1ccb211dc8e8b13ae40fb46aa3be4399ee32` | 238 |
| `mobile/test/core/services/background_llu_headers_test.dart` | `accc4e38a697da072e49ffdde33a166d856c93fd75049cf4179fe635b28f48f4` | 57 |
| `mobile/test/core/services/background_monitor_watchdog_test.dart` | `51ae48145acf98028a4691104656f3718a20b0901ae1f13acaf169860a4c613b` | 167 |
| `mobile/test/core/services/background_push_highwater_test.dart` | `fb24d5677feeea3cd980d1fbded64ea67aecb6de705d5920089c00510165f9a4` | 173 |
| `mobile/test/core/services/background_wearable_intent_mute_test.dart` | `9aab26c44ff5d1ee99e0351377ce2242e6d861a8029e0110bf036bcdf3de4775` | 148 |
| `mobile/test/core/services/data_source_channel_test.dart` | `fd830918a81ad78942b2a211af3e9b90f60318eecc071c64cd1b0987edeb34b4` | 235 |
| `mobile/test/core/services/data_source_contradiction_policy_test.dart` | `eea9b0e21d2bb03bdcbb3a205db0fdbcecdb83b0f3fec53c51ef703bac5437b4` | 413 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Opakovaný dotaz](../mobile/platformni-pripravenost-a-polling.md) · [Chybové hlášky](../mobile/odhlaseni-a-chybove-hlasky.md) · [Obnova nastavení](../mobile/obnova-nastaveni.md) · [Verze a aktualizace](../mobile/verze-a-aktualizace.md) · [Hlavičky LLU](../mobile/cgm-pristup-a-llu.md) · [Pojistka monitoringu](../mobile/monitor-watchdog.md) · [Přenos a okna CGM](../mobile/cgm-prenos-a-okna.md) · [Provozní stav CGM](../mobile/cgm-provozni-stav.md) · [Zdroje upozornění](../mobile/zdroje-upozorneni.md)

Deset mobilních testových modulů hlídá opakované ověření stavu po přihlášení k službě, převod chyb serveru na české hlášky, obnovu prahů alarmu po přeinstalaci a brzdu zálohy, neblokující varování o novější verzi aplikace, hlavičky požadavku LLU ze služby na pozadí, pojistku monitoringu přes budík, výběr bodů CGM k odeslání podle značky, umlčení informativních hlášek podle záměru nositelného zdroje, tichý kanál „Zdroje dat“ a rozhodování o hlášce rozporu zdroje. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 244 evidovaných identit: 128 terminálních test cases, 20 vlastních pomocných definic (atrapy a brána na oko s členy, helpery a lokální funkce registrací), 42 registračních kořenů (deset mobilních `main`, jejich skupiny, `setUp` a `tearDown`) a 54 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (dolní práh, cílové meze a prahy hypo a hyper v modulu obnovy nastavení, hodnoty bodů v modulu odesílání). Dávky inzulinu (U) se v těchto testech nevyskytují. Čas je v mikrosekundách, milisekundách, sekundách, minutách, hodinách nebo dnech podle testu. Prahy alarmu se v modulu obnovy nastavení jen ukládají nebo stahují; nevyhodnocují se. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky) — plánování a posun pojistky monitoringu (modul 6, případy 1–7).
- [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani) — výběr bodů k odeslání podle značky (modul 7, případy 1–11).
- [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable) — umlčení informativních hlášek podle záměru nositelného zdroje (modul 8, případy 1–9).

Ostatní případy (opakovaný dotaz, hlášky chyb, obnova nastavení, varování o verzi, hlavičky LLU, kanál „Zdroje dat“ a rozpor zdroje) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `poll_until_test.dart`

**Zdroj:** `mobile/test/core/poll_until_test.dart`

Případy volají produkční [`pollUntil`](../mobile/platformni-pripravenost-a-polling.md#symbol-edd2fc5f615949e2) s callbackem `probe`, intervalem, stropem `timeout` a náhradou spánku [`main.fakeSleep`](#symbol-6f30fa8d35b03011), která délky čekání jen ukládá do seznamu `slept`; nic reálně nečeká a síť se nevolá. Hlavička souboru (ř. 1–6) popisuje nález E1 po návratu z Oura OAuth a jmenuje hlídané stop-podmínky pollingu; je to tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-2af0968c1a82ccbe"></a>
#### 1.1 Potvrzení při prvním pokusu skončí bez čekání

**ID:** `SYMBOL-2af0968c1a82ccbe` · **Volání `test`:** ř. 18 · **Callback:** `18–33` · **Původní název:** `potvrzení hned při 1. pokusu → žádné čekání`

**Příprava:** Počítadlo `calls`; `probe` ho zvýší a vrátí `true`. Interval 1 s, strop 15 s, spánek [`main.fakeSleep`](#symbol-6f30fa8d35b03011).

**Požadovaný assert contract:** `pollUntil` vrátí `true`, `probe` proběhne jednou (`calls` = 1) a seznam `slept` zůstane prázdný.

**Meze:** Skutečné čekání ani časovač se nezkouší; spánek je náhrada z testu. Vazba: obecný helper opakovaného dotazu nemá vlastní CALC kartu (přijatá reference ho výslovně nezakládá); případ ověřuje počet pokusů a čekání.

<a id="symbol-762eb3de83ccecfe"></a>
#### 1.2 Potvrzení až při 4. pokusu se dočká

**ID:** `SYMBOL-762eb3de83ccecfe` · **Volání `test`:** ř. 35 · **Callback:** `35–50` · **Původní název:** `pomalejší přihlášení: potvrdí se až na 4. pokus`

**Příprava:** `probe` vrací `true` až od 4. volání (`calls >= 4`). Interval 1 s, strop 15 s, spánek [`main.fakeSleep`](#symbol-6f30fa8d35b03011).

**Požadovaný assert contract:** Výsledek je `true` (důvod aserce: dřív by po 3 s hlásilo selhání), `calls` = 4 a `slept` má 3 položky.

**Meze:** Délky jednotlivých čekání se nekontrolují, jen jejich počet. Vazba: obecný helper opakovaného dotazu nemá vlastní CALC kartu (přijatá reference ho výslovně nezakládá); případ ověřuje počet pokusů a čekání.

<a id="symbol-d1fae74ef33dc3ab"></a>
#### 1.3 Výjimka v `probe` polling nezastaví

**ID:** `SYMBOL-d1fae74ef33dc3ab` · **Volání `test`:** ř. 52 · **Callback:** `52–67` · **Původní název:** `chyba během ověřování polling nezabije`

**Příprava:** `probe` při `calls < 3` vyhodí obecnou `Exception`, jinak vrátí `true`. Interval 1 ms, strop 15 s, spánek [`main.fakeSleep`](#symbol-6f30fa8d35b03011).

**Požadovaný assert contract:** Výsledek je `true` a `calls` = 3.

**Meze:** Seznam `slept` se zde nekontroluje. Výjimka je obecná `Exception`, ne síťová chyba, ačkoli hlavička mluví o chybě sítě. Vazba: obecný helper opakovaného dotazu nemá vlastní CALC kartu (přijatá reference ho výslovně nezakládá); případ ověřuje počet pokusů a čekání.

<a id="symbol-e453088ef02aa73c"></a>
#### 1.4 Po vypršení stropu vrátí `false` bez výjimky

**ID:** `SYMBOL-e453088ef02aa73c` · **Volání `test`:** ř. 69 · **Callback:** `69–85` · **Původní název:** `strop se dodrží a vrací se „nepotvrzeno" (ne výjimka)`

**Příprava:** `probe` vždy vrací `false`. Interval `Duration.zero`, strop záporný (−1 mikrosekunda; komentář ř. 77: strop v minulosti), spánek [`main.fakeSleep`](#symbol-6f30fa8d35b03011).

**Požadovaný assert contract:** Výsledek je `false`, `calls` = 1 a `slept` je prázdný (důvod aserce: po vypršení se už nečeká).

**Meze:** Zkouší se jen strop v minulosti, ne vypršení během čekání. Že se nevyhodí výjimka, plyne jen z doběhnutí `await`. Vazba: obecný helper opakovaného dotazu nemá vlastní CALC kartu (přijatá reference ho výslovně nezakládá); případ ověřuje počet pokusů a čekání.

<a id="symbol-7c5a8dfcb191bb15"></a>
#### 1.5 Po odpojení (`isActive` vrací `false`) se další dotaz neprovede

**ID:** `SYMBOL-7c5a8dfcb191bb15` · **Volání `test`:** ř. 87 · **Callback:** `87–105` · **Původní název:** `odpojený widget (isActive=false) se dál neptá`

**Příprava:** Proměnná `alive` začíná `true`; `probe` ji při prvním volání nastaví na `false` a vrátí `false`. `isActive` vrací `alive`. Interval 1 s, strop 15 s, spánek [`main.fakeSleep`](#symbol-6f30fa8d35b03011).

**Požadovaný assert contract:** Výsledek je `false`, `calls` = 1 a `slept` je prázdný.

**Meze:** Skutečný widget se nevytváří; odpojení simuluje proměnná testu. Vazba: obecný helper opakovaného dotazu nemá vlastní CALC kartu (přijatá reference ho výslovně nezakládá); případ ověřuje počet pokusů a čekání.

### Vlastní pomocné definice a registrace

<a id="symbol-aa3378eb0c760d1b"></a>
#### `main`

**ID:** `SYMBOL-aa3378eb0c760d1b` · **Umístění:** `11–106` · **Role:** registrační kořen

Registrační kořen: deklaruje seznam `slept` typu `List<Duration>` (`late`; komentář ř. 12: test nesmí reálně čekat). Lokální `void main()` registruje `setUp` a 5 případů na nejvyšší úrovni a definuje lokální funkci [`main.fakeSleep`](#symbol-6f30fa8d35b03011); volajícím je testovací framework.

<a id="symbol-6f30fa8d35b03011"></a>
#### `main.fakeSleep`

**ID:** `SYMBOL-6f30fa8d35b03011` · **Umístění:** `14` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-aa3378eb0c760d1b)

Lokální funkce `main`: zadanou délku přidá do seznamu `slept` a hned skončí. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-83adf17f37bf2fad"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-83adf17f37bf2fad` · **Volání:** ř. 16 · **Umístění:** `16` · **Role:** registrační kořen

Před každým případem nastaví `slept` na nový prázdný seznam.

## Modul 2: `server_error_message_test.dart`

**Zdroj:** `mobile/test/core/server_error_message_test.dart`

Případy volají produkční [`describeApiError`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-5ec7f15d4f404b1e) a [`serverMessageFrom`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-33ad32cbbcd064d5). Chyby `DioException` s odpovědí sestavuje helper [`_dioError`](#symbol-c682760b507faee2); nic neodchází do sítě. Hlavička souboru (ř. 1–6) popisuje bod E8 / UI-SAVE: česká hláška serveru se nemá nahradit technickým výpisem. Komentář nad skupinou [`main.@group:2`](#symbol-cdf7328124935625) (ř. 106–114) uvádí, že tvary těl odpovídají přebalení chyby serverem; je to tvrzení autora testu, server se nevolá.

### Dohledatelné test cases

<a id="symbol-c847d96b3442d3d7"></a>
#### 2.1 Při 422 vrátí českou hlášku ze serveru, ne technický výpis

**ID:** `SYMBOL-c847d96b3442d3d7` · **Volání `test`:** ř. 33 · **Callback:** `33–50` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `422 → česká hláška ze serveru (ne technický dump)`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 422 a tělem s `error`, `message` (věta o hodnotě HbA1c nad mezí), `field`, `constraint` a `limit`.

**Požadovaný assert contract:** Výsledek začíná `HbA1c: hodnota 30 je nad mezí` a neobsahuje `DioException`.

**Meze:** Kontroluje se jen začátek věty; pole `field`, `constraint` ani `limit` se ve výsledku nehledají. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-25bdca4565e938c4"></a>
#### 2.2 Z vnořeného `detail` vezme `message`

**ID:** `SYMBOL-25bdca4565e938c4` · **Volání `test`:** ř. 52 · **Callback:** `52–64` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `HTTPException s dict detailem → nested message`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 400; tělo `detail` je mapa s `error` a `message` (věta o rozsahu váhy).

**Požadovaný assert contract:** Výsledek se přesně rovná větě z `detail.message`.

**Meze:** Zkouší se jen tento tvar těla. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-66fe9a31b62d7a34"></a>
#### 2.3 Řetězcový `detail` se vrátí jako hláška

**ID:** `SYMBOL-66fe9a31b62d7a34` · **Volání `test`:** ř. 66 · **Callback:** `66–69` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `FastAPI default {"detail": "..."} → text detailu`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409; tělo `detail` je řetězec.

**Požadovaný assert contract:** Výsledek se rovná textu `detail`.

**Meze:** Zkouší se jen jeden stav (409). Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-c264cfa46c64bbc9"></a>
#### 2.4 Strojový kód z `error` se neukáže

**ID:** `SYMBOL-c264cfa46c64bbc9` · **Volání `test`:** ř. 71 · **Callback:** `71–76` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `` strojový kód v `error` se uživateli neukáže ``

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 422 a tělem jen s `error` = `VALIDATION_ERROR`.

**Požadovaný assert contract:** Výsledek neobsahuje `VALIDATION_ERROR` a obsahuje `neplatnou`.

**Meze:** Celé znění hlášky se nekontroluje. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-2c725b906c270839"></a>
#### 2.5 Při 422 bez těla hláška obsahuje „odmítl“

**ID:** `SYMBOL-2c725b906c270839` · **Volání `test`:** ř. 78 · **Callback:** `78–81` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `422 bez těla → aspoň řekne, že server hodnotu odmítl`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 422 bez těla.

**Požadovaný assert contract:** Výsledek obsahuje `odmítl`.

**Meze:** Celé znění hlášky se nekontroluje. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-f3210e699fefd455"></a>
#### 2.6 Bez připojení vrátí offline hlášku

**ID:** `SYMBOL-f3210e699fefd455` · **Volání `test`:** ř. 83 · **Callback:** `83–93` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `bez připojení → srozumitelná offline hláška`

**Příprava:** `DioException` typu `connectionError` bez odpovědi, sestavený přímo v případu (ne helperem).

**Požadovaný assert contract:** Výsledek obsahuje `Nejste připojeni`.

**Meze:** Celé znění hlášky se nekontroluje. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-86c12137b73f11c8"></a>
#### 2.7 Při 5xx hláška obsahuje „Server“

**ID:** `SYMBOL-86c12137b73f11c8` · **Volání `test`:** ř. 95 · **Callback:** `95–99` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `5xx → hláška o serveru, ne o uživateli`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 503 a tělem s HTML textem.

**Požadovaný assert contract:** Výsledek obsahuje `Server`.

**Meze:** Že hláška nemluví o uživateli (název), aserce nekontroluje; hlídá jen přítomnost slova `Server`. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-0be47f9378ef13e6"></a>
#### 2.8 Neznámá chyba vrátí náhradní text

**ID:** `SYMBOL-0be47f9378ef13e6` · **Volání `test`:** ř. 101 · **Callback:** `101–103` · **Skupina:** [`main.@group:1`](#symbol-f3a6fbe92fa60366) · **Původní název:** `neznámá chyba → fallback (nikdy netvrdí, že se uložilo)`

**Příprava:** Obecná `Exception`, ne `DioException`.

**Požadovaný assert contract:** Výsledek se rovná konstantě `fallback`.

**Meze:** Že text netvrdí uložení, plyne jen ze znění konstanty `fallback` („Změny se NEULOŽILY.“). Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-4ad8c47c57639a70"></a>
#### 2.9 U `consent_text_missing` v obalu `error` vrátí větu serveru

**ID:** `SYMBOL-4ad8c47c57639a70` · **Volání `test`:** ř. 116 · **Callback:** `116–138` · **Skupina:** [`main.@group:2`](#symbol-cdf7328124935625) · **Původní název:** `consent_text_missing → VĚTA SERVERU, ⛔ ne obecné 409`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409; tělo `error` je mapa s `code` = `consent_text_missing`, `purpose`, `duvod` a `zprava`, vedle ní `status_code` 409.

**Požadovaný assert contract:** Výsledek se rovná `zprava` a neobsahuje `mezitím změnil` ani `consent_text_missing`.

**Meze:** Komentář ř. 117–119 uvádí důvod (pro účel neexistuje znění souhlasu); tvar těla je převzatý podle komentáře skupiny, server se nevolá. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-5262375cad31369a"></a>
#### 2.10 Tentýž kód v holém `detail` dá také větu serveru

**ID:** `SYMBOL-5262375cad31369a` · **Volání `test`:** ř. 140 · **Callback:** `141–155` · **Skupina:** [`main.@group:2`](#symbol-cdf7328124935625) · **Původní název:** `` consent_text_missing i v holém `detail` (kdyby main.py přestal balit) ``

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409; tělo `detail` je mapa s `code`, `purpose` a `zprava`.

**Požadovaný assert contract:** Výsledek se rovná `zprava`.

**Meze:** Komentář ř. 142: rozhoduje `code`, ne jméno obalu. Zkouší se jen obaly `error` (případ 2.9) a `detail`. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-aa86c6c1fbaedf34"></a>
#### 2.11 Kód `consent_text_missing` bez věty dá náhradní větu o znění souhlasu

**ID:** `SYMBOL-aa86c6c1fbaedf34` · **Volání `test`:** ř. 157 · **Callback:** `157–169` · **Skupina:** [`main.@group:2`](#symbol-cdf7328124935625) · **Původní název:** `consent_text_missing BEZ věty → aspoň pravda o stavu`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409; tělo `error` je mapa jen s `code` a `purpose`.

**Požadovaný assert contract:** Výsledek obsahuje `znění souhlasu` a neobsahuje `mezitím změnil`.

**Meze:** Celé znění náhradní věty se nekontroluje. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-2377d81a6752d261"></a>
#### 2.12 Řetězec `text_hash_mismatch` v `detail` se uživateli neukáže

**ID:** `SYMBOL-2377d81a6752d261` · **Volání `test`:** ř. 171 · **Callback:** `171–189` · **Skupina:** [`main.@group:2`](#symbol-cdf7328124935625) · **Původní název:** `🪤 text_hash_mismatch ⛔ NESMÍ ukázat strojový řetězec`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409; `detail` je řetězec `consent_version_invalid:text_hash_mismatch:care_analytics`.

**Požadovaný assert contract:** Výsledek neobsahuje `consent_version_invalid` ani `text_hash_mismatch` a obsahuje `znění` a `znovu`.

**Meze:** Komentář ř. 172–176 popisuje past obecného čtení hlášky; pořadí větví v produkčním kódu test nečte, ověřuje jen výsledek. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-d125ab0c03b72755"></a>
#### 2.13 U `stale_or_unknown_version` hláška mluví o starší verzi

**ID:** `SYMBOL-d125ab0c03b72755` · **Volání `test`:** ř. 191 · **Callback:** `191–204` · **Skupina:** [`main.@group:2`](#symbol-cdf7328124935625) · **Původní název:** `stale_or_unknown_version → věta o starší verzi znění`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409; `error` je řetězec `consent_version_invalid:stale_or_unknown_version:care_analytics:3` a `status_code` 409.

**Požadovaný assert contract:** Výsledek obsahuje `starší verzi` a neobsahuje `consent_version_invalid`.

**Meze:** Komentář ř. 192–193 mluví o odlišení od rozešlého otisku; výsledek pro jiný důvod (případ 2.12) test s tímto neporovnává. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-ab469a088513da7f"></a>
#### 2.14 Jiné 409 (`DUPLICATE_KEY`) dál hlásí změnu záznamu

**ID:** `SYMBOL-ab469a088513da7f` · **Volání `test`:** ř. 206 · **Callback:** `206–213` · **Skupina:** [`main.@group:2`](#symbol-cdf7328124935625) · **Původní název:** `⛔ 409 odjinud (duplicitní jídlo) se tím NEZMĚNÍ`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409 a `error` = `DUPLICATE_KEY`.

**Požadovaný assert contract:** Výsledek obsahuje `mezitím změnil` a neobsahuje `souhlas`.

**Meze:** Zkouší se jen tento kód; že jde o duplicitní jídlo, uvádí jen název. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-8cb66fa3d6382a1c"></a>
#### 2.15 Strojový návod `potvrzuji_vypnuti_sberu` se do hlášky nedostane

**ID:** `SYMBOL-8cb66fa3d6382a1c` · **Volání `test`:** ř. 215 · **Callback:** `215–233` · **Skupina:** [`main.@group:2`](#symbol-cdf7328124935625) · **Původní název:** `⛔ 409 „zastaví se sběr" zůstává na DIALOGU, ⛔ ne v hlášce`

**Příprava:** Chyba z [`_dioError`](#symbol-c682760b507faee2) se stavem 409; `error` je mapa s `code` = `revoke_stops_data_collection`, `zastavi_se` a `zprava` končící JSON návodem s `potvrzuji_vypnuti_sberu`.

**Požadovaný assert contract:** Výsledek neobsahuje `potvrzuji_vypnuti_sberu`.

**Meze:** Že případ řeší dialog (název, komentář ř. 216–219), test neověřuje; kontroluje jen nepřítomnost strojového textu. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-8ed8191e35ac19a5"></a>
#### 2.16 Těla, která nejsou mapou, vrátí `null`

**ID:** `SYMBOL-8ed8191e35ac19a5` · **Volání `test`:** ř. 237 · **Callback:** `237–241` · **Skupina:** [`main.@group:3`](#symbol-1dd1455c7fa4ee2d) · **Původní název:** `nemapová těla nespadnou`

**Příprava:** `serverMessageFrom` s `null`, seznamem `[1, 2]` a řetězcem ze samých mezer.

**Požadovaný assert contract:** Pro každý z těchto vstupů vrátí `null`.

**Meze:** Že volání nespadne, plyne jen z doběhnutí. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

<a id="symbol-93659b680117e520"></a>
#### 2.17 Ze seznamu chyb Pydantic vezme `msg` první položky

**ID:** `SYMBOL-93659b680117e520` · **Volání `test`:** ř. 243 · **Callback:** `243–252` · **Skupina:** [`main.@group:3`](#symbol-1dd1455c7fa4ee2d) · **Původní název:** `seznam Pydantic chyb → první msg`

**Příprava:** Tělo `detail` je seznam s jedinou chybou (`loc`, `msg`).

**Požadovaný assert contract:** `serverMessageFrom` vrátí `Input should be ≥ 0.1`.

**Meze:** Seznam má jen jednu položku, takže výběr první položky se proti dalším nezkouší. Vazba: převod chyby serveru na hlášku nemá vlastní CALC kartu; případ ověřuje text hlášky.

### Vlastní pomocné definice a registrace

<a id="symbol-c682760b507faee2"></a>
#### `_dioError`

**ID:** `SYMBOL-c682760b507faee2` · **Umístění:** `12–27` · **Role:** pomocná definice

Sestaví `DioException` typu `badResponse` (volitelně jiného) s `RequestOptions` na cestu `/api/v1/profile` a odpovědí se zadaným `statusCode` a tělem `data`. Podle výskytu jména ve zdroji ho používá 13 z 17 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.7, 2.9, 2.10, 2.11, 2.12, 2.13, 2.14, 2.15).

<a id="symbol-c5073488814a572a"></a>
#### `main`

**ID:** `SYMBOL-c5073488814a572a` · **Umístění:** `29–254` · **Role:** registrační kořen

Registrační kořen: deklaruje konstantu `fallback` (`Změny se NEULOŽILY.`), kterou případy předávají do `describeApiError`. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-f3a6fbe92fa60366"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f3a6fbe92fa60366` · **Volání:** ř. 32 · **Umístění:** `32–104` · **Role:** registrační kořen

Skupina `describeApiError` registruje 8 případů (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8).

<a id="symbol-cdf7328124935625"></a>
#### `main.@group:2`

**ID:** `SYMBOL-cdf7328124935625` · **Volání:** ř. 115 · **Umístění:** `115–234` · **Role:** registrační kořen

Skupina `409 od souhlasů → věta ze serveru` registruje 7 případů (č. 2.9, 2.10, 2.11, 2.12, 2.13, 2.14, 2.15). Komentář ř. 106–114 uvádí rozhodnutí majitele z 18. 9. a tvrdí, že tvary těl odpovídají skutečnému přebalení chyby serverem.

<a id="symbol-1dd1455c7fa4ee2d"></a>
#### `main.@group:3`

**ID:** `SYMBOL-1dd1455c7fa4ee2d` · **Volání:** ř. 236 · **Umístění:** `236–253` · **Role:** registrační kořen

Skupina `serverMessageFrom` registruje 2 případy (č. 2.16, 2.17).

## Modul 3: `app_settings_sync_pull_test.dart`

**Zdroj:** `mobile/test/core/services/app_settings_sync_pull_test.dart`

Případy ověřují [`AppSettingsSyncService`](../mobile/obnova-nastaveni.md#symbol-ebc7a07c6fef831d) ([`AppSettingsSyncService.pull`](../mobile/obnova-nastaveni.md#symbol-0dd8c663025efac7), [`AppSettingsSyncService.push`](../mobile/obnova-nastaveni.md#symbol-cffbcb11e2a8d382), [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e), [`AppSettingsSyncService.errorCode`](../mobile/obnova-nastaveni.md#symbol-c7ea5e21323de610), [`AppSettingsSyncService.markSeededDefault`](../mobile/obnova-nastaveni.md#symbol-22b3985b2503c268), [`AppSettingsSyncService.markUserSet`](../mobile/obnova-nastaveni.md#symbol-387dea89280ccc52), [`AppSettingsSyncService.isSeededDefault`](../mobile/obnova-nastaveni.md#symbol-8109631b54f6e109) a [`AppSettingsSyncService.pullIfNeverRestored`](../mobile/obnova-nastaveni.md#symbol-ac8e2ac003f587b8)) s atrapou `Dio` [`_MockDio`](#symbol-b31717dc5acbdcc4) a atrapou `UserSettingsService` [`_MockUserSettings`](#symbol-ff5d59eb2a760b42) (`mocktail`) nad mockovanými předvolbami. Odpověď serveru `GET /api/v1/app-settings` podstrkuje lokální funkce [`main.stubServerSettings`](#symbol-857f7200c5451c04), chybu HTTP vytváří lokální funkce [`main.http`](#symbol-4788e932e62b5001). Doc komentář ř. 11–25 je formálně připojený ke třídě [`_MockDio`](#symbol-b31717dc5acbdcc4); obsahově je to hlavička souboru: popisuje obnovu nastavení po přeinstalaci a nález, že prahy rychlého vzestupu, poklesu a ztráty signálu se dřív při stažení nezapisovaly zpět. Komentář ř. 147–155 popisuje stav „víme OK / víme problém / nevíme“. Jde o historické poznámky autora testu. Dolní práh glykémie je v mmol/l (stub jednotky `mmol/L`); jednotky prahů rychlé změny test neuvádí.

### Dohledatelné test cases

<a id="symbol-c3d82056d721def8"></a>
#### 3.1 Na prázdný telefon stažení zapíše prahy rychlého vzestupu, poklesu a ztráty signálu

**ID:** `SYMBOL-c3d82056d721def8` · **Volání `test`:** ř. 67 · **Callback:** `68–86` · **Skupina:** [`main.@group:1`](#symbol-22d7309bd414f6f4) · **Původní název:** `obnoví rapid_rise / rapid_fall / signal_loss na prázdný telefon`

**Příprava:** Prázdné mockované předvolby; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí `notif_rapid_rise_threshold` 0,15, `notif_rapid_fall_threshold` 0,1 a `notif_signal_loss_minutes` 30.

**Požadovaný assert contract:** Po `pull()` jsou v předvolbách pod odpovídajícími klíči `PrefKeys` hodnoty 0,15 a 0,1 (`double`) a 30 (`int`) a `pull()` vrátí 3.

**Meze:** Komentář ř. 80–81 popisuje stav před opravou (výchozí 0,2 / 0,2 / 15); jde o historii, výchozí hodnoty se nečtou. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-2abf11721ac8bf86"></a>
#### 3.2 Stažení nepřepíše hodnoty, které telefon už má

**ID:** `SYMBOL-2abf11721ac8bf86` · **Volání `test`:** ř. 88 · **Callback:** `88–109` · **Skupina:** [`main.@group:1`](#symbol-22d7309bd414f6f4) · **Původní název:** `NEPŘEPÍŠE hodnotu, kterou už uživatel na telefonu má`

**Příprava:** Předvolby obsahují práh poklesu 0,05 a ztrátu signálu 45; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí 0,15, 0,3 a 15.

**Požadovaný assert contract:** Po `pull()` zůstanou 0,05 a 45, doplní se jen chybějící práh vzestupu 0,15 a `pull()` vrátí 1.

**Meze:** Komentář ř. 89–90 jmenuje pojistku `onlyMissing: true`; parametr produkčního kódu test přímo nevidí. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-078cf0d7c00f29c2"></a>
#### 3.3 Ztráta signálu přijatá jako `double` se uloží jako `int`

**ID:** `SYMBOL-078cf0d7c00f29c2` · **Volání `test`:** ř. 111 · **Callback:** `111–121` · **Skupina:** [`main.@group:1`](#symbol-22d7309bd414f6f4) · **Původní název:** `signal_loss přijatý jako JSON double se uloží jako int`

**Příprava:** Prázdné předvolby; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí `notif_signal_loss_minutes` 20.0.

**Požadovaný assert contract:** Předvolba přečtená přes `getInt` je 20.

**Meze:** Návratová hodnota `pull()` se nekontroluje. Komentář ř. 112–113 popisuje převod přes `num.toInt()`; jde o tvrzení o produkčním kódu. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-02d33936992c1261"></a>
#### 3.4 Klíče, které server neposlal, se nezapíší

**ID:** `SYMBOL-02d33936992c1261` · **Volání `test`:** ř. 123 · **Callback:** `124–134` · **Skupina:** [`main.@group:1`](#symbol-22d7309bd414f6f4) · **Původní název:** `chybějící klíče na serveru nic nezapíší (žádné falešné defaulty)`

**Příprava:** Prázdné předvolby; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí jen `notif_low_threshold` 3,5 mmol/l.

**Požadovaný assert contract:** Dolní práh je 3,5 a klíče prahu rychlého vzestupu a ztráty signálu v předvolbách nejsou.

**Meze:** Klíč prahu rychlého poklesu se nekontroluje. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-1db387600142d8c7"></a>
#### 3.5 Při výpadku sítě stažení vrátí 0

**ID:** `SYMBOL-1db387600142d8c7` · **Volání `test`:** ř. 136 · **Callback:** `136–144` · **Skupina:** [`main.@group:1`](#symbol-22d7309bd414f6f4) · **Původní název:** `výpadek sítě je fail-open — pull nehází a vrátí 0`

**Příprava:** Prázdné předvolby; stub `dio.get` vyhodí `DioException` bez odpovědi.

**Požadovaný assert contract:** `pull()` vrátí 0.

**Meze:** Že nevyhodí výjimku, plyne z doběhnutí `await`. Značka chyby se tu nekontroluje (viz případ 3.7). Komentář ř. 137 uvádí, že průvodce na volání čeká. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-424836551780c88f"></a>
#### 3.6 Bez pokusu o stažení je stav `unknown`

**ID:** `SYMBOL-424836551780c88f` · **Volání `test`:** ř. 167 · **Callback:** `167–175` · **Skupina:** [`main.@group:2`](#symbol-2d4994cc1fa6e40e) · **Původní název:** `čerstvá instalace bez pokusu = NEVÍME (ne OK)`

**Příprava:** Prázdné předvolby, `pull()` se nevolá.

**Požadovaný assert contract:** `readStatus` vrátí stav `unknown` a `isKnownGood` je `false`.

**Meze:** Zkouší se jen čerstvý stav předvoleb. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-90dd55712bfc2ecb"></a>
#### 3.7 Neúspěšné stažení zapíše stav `problem` s technickým kódem

**ID:** `SYMBOL-90dd55712bfc2ecb` · **Volání `test`:** ř. 177 · **Callback:** `177–194` · **Skupina:** [`main.@group:2`](#symbol-2d4994cc1fa6e40e) · **Původní název:** `neúspěšný pokus = VÍME PROBLÉM (s technickým kódem)`

**Příprava:** Prázdné předvolby; stub `dio.get` vyhodí `DioException` typu `connectionError`; pak `pull()`.

**Požadovaný assert contract:** `readStatus` vrátí stav `problem`, `isKnownGood` `false`, `lastErrorCode` `network` a `failures` 1.

**Meze:** Jiné typy chyb se tu nezkoušejí (viz případ 3.10). Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-7b9a9090911f3387"></a>
#### 3.8 Úspěšné stažení zapíše stav `ok`

**ID:** `SYMBOL-7b9a9090911f3387` · **Volání `test`:** ř. 196 · **Callback:** `196–207` · **Skupina:** [`main.@group:2`](#symbol-2d4994cc1fa6e40e) · **Původní název:** `úspěšný pull = VÍME OK`

**Příprava:** Prázdné předvolby; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí `notif_low_threshold` 3,5 mmol/l; `pull()`.

**Požadovaný assert contract:** `readStatus` vrátí stav `ok`.

**Meze:** Ostatní pole stavu se nekontrolují. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-38e8b61802c5b20f"></a>
#### 3.9 Odpověď 404 je platná a znamená prázdný server

**ID:** `SYMBOL-38e8b61802c5b20f` · **Volání `test`:** ř. 209 · **Callback:** `209–221` · **Skupina:** [`main.@group:2`](#symbol-2d4994cc1fa6e40e) · **Původní název:** `404 „server nic nemá" je platná odpověď, ne chyba`

**Příprava:** Prázdné předvolby; stub `dio.get` vyhodí chybu z [`main.http`](#symbol-4788e932e62b5001) se stavem 404.

**Požadovaný assert contract:** `pull()` vrátí 0, `readStatus` vrátí stav `ok` a `serverEmpty` je `true`.

**Meze:** Komentář ř. 210–211 popisuje důsledek pro zálohu; `push` se tu nevolá. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-71508e32578f535f"></a>
#### 3.10 Kód chyby je technický řetězec

**ID:** `SYMBOL-71508e32578f535f` · **Volání `test`:** ř. 223 · **Callback:** `223–236` · **Skupina:** [`main.@group:2`](#symbol-2d4994cc1fa6e40e) · **Původní název:** `kód chyby je technický, NIKDY text výjimky (může nést URL)`

**Příprava:** Statická `errorCode` pro chybu z [`main.http`](#symbol-4788e932e62b5001) se stavem 401, pro `DioException` typu `receiveTimeout` a pro `StateError`.

**Požadovaný assert contract:** Výsledky jsou `http_401`, `timeout` a `unknown_error`.

**Meze:** Výjimka s adresou nebo jiným textem ve zprávě se nezkouší; název („NIKDY text výjimky“) dokládají jen tyto vstupy. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-ace303c20b2c6259"></a>
#### 3.11 Výchozí hodnotu zapsanou průvodcem pozdější stažení doplní

**ID:** `SYMBOL-ace303c20b2c6259` · **Volání `test`:** ř. 240 · **Callback:** `240–265` · **Skupina:** [`main.@group:3`](#symbol-933633a28ff3576f) · **Původní název:** `zástupku pozdější pull DOPLNÍ (jinak by zůstala navždy)`

**Příprava:** Předvolby s výchozím prahem poklesu `PrefKeys.defaultRapidFallThreshold` označeným `markSeededDefault`; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí 0,1.

**Požadovaný assert contract:** Po `pull()` je práh 0,1, `pull()` vrátí 1 a `isSeededDefault` pro tento klíč vrátí `false`.

**Meze:** Hodnota výchozího prahu se nečte. Komentář ř. 241–242 popisuje stav po přeinstalaci s offline průvodcem. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-8c514703fdf9924b"></a>
#### 3.12 Vědomou změnu uživatele stažení nepřepíše

**ID:** `SYMBOL-8c514703fdf9924b` · **Volání `test`:** ř. 267 · **Callback:** `267–289` · **Skupina:** [`main.@group:3`](#symbol-933633a28ff3576f) · **Původní název:** `vědomá změna uživatele zástupku ruší → pull ji NEPŘEPÍŠE`

**Příprava:** Výchozí práh poklesu označený jako zástupka, pak `setDouble` 0,05 a `markUserSet`; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí 0,3.

**Požadovaný assert contract:** Po `pull()` zůstane 0,05 a `pull()` vrátí 0.

**Meze:** Značka zástupky se po změně nekontroluje. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-f78ca419d393855e"></a>
#### 3.13 Dokud se profil nestáhl a lokálně je zástupka, `PUT` neodejde

**ID:** `SYMBOL-f78ca419d393855e` · **Volání `test`:** ř. 333 · **Callback:** `334–348` · **Skupina:** [`main.@group:4`](#symbol-1f4762a640750f3b) · **Původní název:** `dokud profil nedorazil a lokálně jsou zástupky → PUT NEODEJDE`

**Příprava:** Stuby nastavené `setUp` skupiny [`main.@group:4`](#symbol-1f4762a640750f3b); výchozí práh poklesu označený jako zástupka, bez `pull()`; `push(force: true)`.

**Požadovaný assert contract:** `dio.put` se nezavolá (`verifyNever`).

**Meze:** Komentář ř. 335–336 popisuje nevratnou ztrátu zálohy; obsah těla `PUT` se nekontroluje. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-bafc8a3f43c567a7"></a>
#### 3.14 Po úspěšném stažení se `PUT` zase odešle

**ID:** `SYMBOL-bafc8a3f43c567a7` · **Volání `test`:** ř. 350 · **Callback:** `350–364` · **Skupina:** [`main.@group:4`](#symbol-1f4762a640750f3b) · **Původní název:** `po úspěšném pullu se push zase odešle`

**Příprava:** Stuby `setUp` skupiny; zástupka jako v případu 3.13; server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí práh poklesu 0,1; `pull()` a potom `push(force: true)`.

**Požadovaný assert contract:** `dio.put` se zavolá právě jednou.

**Meze:** Obsah těla `PUT` se nekontroluje. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-a09b31db3eb90430"></a>
#### 3.15 Starší instalace bez značek zástupek odesílá jako dřív

**ID:** `SYMBOL-a09b31db3eb90430` · **Volání `test`:** ř. 366 · **Callback:** `367–377` · **Skupina:** [`main.@group:4`](#symbol-1f4762a640750f3b) · **Původní název:** `dlouho běžící instalace bez zástupek pushuje jako dřív (bez regrese)`

**Příprava:** Stuby `setUp` skupiny; předvolby s prahem poklesu 0,05 bez značky zástupky; `push(force: true)`.

**Požadovaný assert contract:** `dio.put` se zavolá právě jednou.

**Meze:** Komentář ř. 368–369: značky ještě neexistují (stav „nevíme“). Obsah těla se nekontroluje. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-b4648f1c0d9abe0a"></a>
#### 3.16 Po úspěšném stažení je další pokus bez síťového volání

**ID:** `SYMBOL-b4648f1c0d9abe0a` · **Volání `test`:** ř. 381 · **Callback:** `381–389` · **Skupina:** [`main.@group:5`](#symbol-2497fb7f9d3dfcc1) · **Původní název:** `po úspěchu je to no-op (žádná síť navíc)`

**Příprava:** Úspěšný `pull()` se serverovým dolním prahem 3,5 mmol/l z [`main.stubServerSettings`](#symbol-857f7200c5451c04), pak `clearInteractions(dio)`.

**Požadovaný assert contract:** `pullIfNeverRestored()` vrátí 0 a `dio.get` se nezavolá.

**Meze:** Čas pokusu se nezadává. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-893fe96bababdd89"></a>
#### 3.17 Po neúspěchu pozdější pokus po intervalu prahy doplní

**ID:** `SYMBOL-893fe96bababdd89` · **Volání `test`:** ř. 391 · **Callback:** `391–420` · **Skupina:** [`main.@group:5`](#symbol-2497fb7f9d3dfcc1) · **Původní název:** `selhalo → pozdější pokus (po intervalu) prahy DOPLNÍ`

**Příprava:** Neúspěšný `pull()` (chyba `connectionError`), pak server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí práh poklesu 0,1 a ztrátu signálu 30; `pullIfNeverRestored` s `now` = teď + `retryInterval` + 1 min.

**Požadovaný assert contract:** Výsledek je 2, v předvolbách jsou 0,1 a 30 a `readStatus` vrátí stav `ok`.

**Meze:** Délka `retryInterval` se nečte; `now` vychází ze skutečných hodin prostředí. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-bd0eec7f6818306f"></a>
#### 3.18 Hned po neúspěchu další pokus server nevolá

**ID:** `SYMBOL-bd0eec7f6818306f` · **Volání `test`:** ř. 422 · **Callback:** `422–435` · **Skupina:** [`main.@group:5`](#symbol-2497fb7f9d3dfcc1) · **Původní název:** `hned po neúspěchu retry netluče na server (brzda)`

**Příprava:** Neúspěšný `pull()` (chyba `connectionError`), pak `clearInteractions(dio)`.

**Požadovaný assert contract:** `pullIfNeverRestored()` vrátí 0 a `dio.get` se nezavolá.

**Meze:** Délka brzdy se nezkouší, jen okamžik hned po neúspěchu. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

<a id="symbol-405551a1d9fe7720"></a>
#### 3.19 Čerstvá změna nastavení uživatelem odloží další pokus

**ID:** `SYMBOL-405551a1d9fe7720` · **Volání `test`:** ř. 437 · **Callback:** `437–464` · **Skupina:** [`main.@group:5`](#symbol-2497fb7f9d3dfcc1) · **Původní název:** `když uživatel právě mění nastavení, retry počká (souběh)`

**Příprava:** Neúspěšný `pull()`, pak server přes [`main.stubServerSettings`](#symbol-857f7200c5451c04) vrátí práh poklesu 0,3 a `clearInteractions(dio)`; `stamp` = teď + `retryInterval` + 1 min a do `prefLocalChangeAtMs` se zapíše `stamp` − 5000 ms.

**Požadovaný assert contract:** `pullIfNeverRestored(now: stamp)` vrátí 0 a `dio.get` se nezavolá.

**Meze:** Komentář ř. 450–451 mluví o zásahu uživatele před 5 vteřinami a o razítku z `markUserSet`; ten se tu nevolá, razítko se zapíše přímo. Vazba: obnova a záloha nastavení nemá vlastní CALC kartu; prahy alarmu se jen ukládají nebo stahují, nevyhodnocují se.

### Vlastní pomocné definice a registrace

<a id="symbol-b31717dc5acbdcc4"></a>
#### `_MockDio`

**ID:** `SYMBOL-b31717dc5acbdcc4` · **Umístění:** `11–26` · **Role:** atrapa nebo třída na oko

Doc komentář ř. 11–25 (obsahově hlavička souboru), deklarace na ř. 26: atrapa `mocktail` implementující `Dio`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-c672d58acee795ec), [`main.@setUp:1`](#symbol-717c150108ea30e0).

<a id="symbol-ff5d59eb2a760b42"></a>
#### `_MockUserSettings`

**ID:** `SYMBOL-ff5d59eb2a760b42` · **Umístění:** `28` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `UserSettingsService`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-c672d58acee795ec), [`main.@setUp:1`](#symbol-717c150108ea30e0).

<a id="symbol-c672d58acee795ec"></a>
#### `main`

**ID:** `SYMBOL-c672d58acee795ec` · **Umístění:** `30–466` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje atrapu `dio`, atrapu `settings` a službu `service` (`late`). Lokální `void main()` registruje `setUp` a 5 skupin a definuje lokální funkce [`main.stubServerSettings`](#symbol-857f7200c5451c04), [`main.http`](#symbol-4788e932e62b5001); volajícím je testovací framework.

<a id="symbol-857f7200c5451c04"></a>
#### `main.stubServerSettings`

**ID:** `SYMBOL-857f7200c5451c04` · **Umístění:** `39–47` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-c672d58acee795ec)

Lokální funkce `main` (doc komentář ř. 37–38 popisuje obal `settings` odpovědi serveru): nastaví stub `dio.get`, který vrátí odpověď 200 s tělem `{settings: s}` pro zadanou mapu. Podle výskytu jména ve zdroji ho používá 11 z 19 případů modulu (č. 3.1, 3.2, 3.3, 3.4, 3.8, 3.11, 3.12, 3.14, 3.16, 3.17, 3.19).

<a id="symbol-717c150108ea30e0"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-717c150108ea30e0` · **Volání:** ř. 49 · **Umístění:** `49–64` · **Role:** registrační kořen

Před každým případem založí atrapy `dio` a `settings`, nastaví stuby typu senzoru (`libre2plus`), typu pera (`novopen6`) a jednotky glykémie (`mmol/L`), a to ve variantě s výchozí hodnotou i ve variantě `Raw`, a založí `AppSettingsSyncService`. Komentář ř. 52–56 vysvětluje, proč se stubují i varianty `Raw`.

<a id="symbol-22d7309bd414f6f4"></a>
#### `main.@group:1`

**ID:** `SYMBOL-22d7309bd414f6f4` · **Volání:** ř. 66 · **Umístění:** `66–145` · **Role:** registrační kořen

Skupina `pull() po reinstalaci — prahy rychlé změny a ztráty signálu` registruje 5 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5).

<a id="symbol-4788e932e62b5001"></a>
#### `main.http`

**ID:** `SYMBOL-4788e932e62b5001` · **Umístění:** `157–164` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-c672d58acee795ec)

Lokální funkce `main`: vrátí `DioException` typu `badResponse` s odpovědí se zadaným stavovým kódem na cestě `/x`. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 3.9, 3.10).

<a id="symbol-2d4994cc1fa6e40e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-2d4994cc1fa6e40e` · **Volání:** ř. 166 · **Umístění:** `166–237` · **Role:** registrační kořen

Skupina `marker „profil se stáhl" — tři stavy, ne dva` registruje 5 případů (č. 3.6, 3.7, 3.8, 3.9, 3.10).

<a id="symbol-933633a28ff3576f"></a>
#### `main.@group:3`

**ID:** `SYMBOL-933633a28ff3576f` · **Volání:** ř. 239 · **Umístění:** `239–290` · **Role:** registrační kořen

Skupina `výchozí zástupka od průvodce vs. vědomá volba uživatele` registruje 2 případy (č. 3.11, 3.12).

<a id="symbol-1f4762a640750f3b"></a>
#### `main.@group:4`

**ID:** `SYMBOL-1f4762a640750f3b` · **Volání:** ř. 292 · **Umístění:** `292–378` · **Role:** registrační kořen

Skupina `push nesmí přemazat zálohu výchozími hodnotami` registruje 3 případy (č. 3.13, 3.14, 3.15) a definuje lokální funkci [`main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c). Lokální funkci registruje jako `setUp` předáním odkazu na ř. 331 (registrace bez vlastní identity).

<a id="symbol-0b420f28b003a08c"></a>
#### `main.@group:4.stubAllGetters`

**ID:** `SYMBOL-0b420f28b003a08c` · **Umístění:** `295–329` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-1f4762a640750f3b)

Lokální funkce skupiny (doc komentář ř. 293–294: stuby mají jen zabránit výjimce, test sleduje, zda `PUT` odejde): nastaví stuby čtení nastavení v atrapě `settings` (jazyk, motiv, rozsah grafu, vyhlazení, cílové meze 3,9 a 10,0 mmol/l, přepínače a prahy hypo 3,9 mmol/l a hyper 10,0 mmol/l, rychlé změny, prahy upozornění, notifikace, kontrola po jídle, hlášení pádů, biometrie, režim připojení, Dexcom a jeho region a seznam per) a stub `dio.put`, který vrátí odpověď 200. Komentáře ř. 310–312 a ř. 318–319 popisují odstraněné stuby smazaných getterů. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:4`](#symbol-1f4762a640750f3b).

<a id="symbol-2497fb7f9d3dfcc1"></a>
#### `main.@group:5`

**ID:** `SYMBOL-2497fb7f9d3dfcc1` · **Volání:** ř. 380 · **Umístění:** `380–465` · **Role:** registrační kořen

Skupina `opakovaný pokus mimo průvodce` registruje 4 případy (č. 3.16, 3.17, 3.18, 3.19).

## Modul 4: `app_version_gate_newer_test.dart`

**Zdroj:** `mobile/test/core/services/app_version_gate_newer_test.dart`

Případy ověřují singleton [`AppVersionGate`](../mobile/verze-a-aktualizace.md#symbol-0deeba0e40267ab4) přes [`AppVersionGate.applyVersionInfo`](../mobile/verze-a-aktualizace.md#symbol-4ad491a456512065) a [`AppVersionGate.checkAtStartup`](../mobile/verze-a-aktualizace.md#symbol-f93004dded4e113b) a jeho hodnoty `newerAvailable` (varování) a `updateRequired` (blokace). Widget testy skupiny [`main.@group:4`](#symbol-f6a0e4d285f1c73b) vykreslují [`NewerVersionTile`](../mobile/aktualizace-obrazovky.md#symbol-08a99c5addba9f2b) v české lokalizaci přes lokální funkci [`main.@group:4.wrap`](#symbol-7c1c8cb3d93fd2e0). Statické `currentVersion` a `currentBuild` nastavuje `setUp` a vrací `tearDown`. Čísla verzí v testu jsou syntetická a nejde o verze APK. Doc komentář ř. 7–13 před `main` uvádí rozhodnutí „varovat, nikdy neblokovat“ a tvrdí, že testy kromě vlastního tvrzení kontrolují i `updateRequired` rovné `null`; kód to nesplňuje, viz [`main`](#symbol-d25207af8c382dd5) a FIND-D3-1910.

### Dohledatelné test cases

<a id="symbol-68e6fe89bac95cd4"></a>
#### 4.1 Novější verze na serveru vyvolá varování bez blokace

**ID:** `SYMBOL-68e6fe89bac95cd4` · **Volání `test`:** ř. 32 · **Callback:** `32–42` · **Skupina:** [`main.@group:1`](#symbol-5932778a0b1c75ac) · **Původní název:** `server hlásí novější verzi → varování, ⛔ ŽÁDNÁ blokace`

**Příprava:** Odpověď s `min_supported_version` `1.0.0`, `latest_version` `1.0.2` a prázdnými `update_url` a `message`; vlastní verze `1.0.1` ze `setUp`.

**Požadovaný assert contract:** `newerAvailable` je `1.0.2` a `updateRequired` je `null`.

**Meze:** Odkaz ani zpráva se nezkoušejí (jsou prázdné). Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-576ace8bf4887c0c"></a>
#### 4.2 Při shodné verzi se nic nezobrazí

**ID:** `SYMBOL-576ace8bf4887c0c` · **Volání `test`:** ř. 44 · **Callback:** `44–52` · **Skupina:** [`main.@group:1`](#symbol-5932778a0b1c75ac) · **Původní název:** `jsme aktuální → nic se nezobrazí`

**Příprava:** Minimum `1.0.0`, `latest_version` `1.0.1` (shodná s vlastní).

**Požadovaný assert contract:** `newerAvailable` i `updateRequired` jsou `null`.

**Meze:** Zobrazení řádku se tu nezkouší, jen hodnoty brány. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-2cd87632736616ef"></a>
#### 4.3 Při novější vlastní verzi se nic nezobrazí

**ID:** `SYMBOL-2cd87632736616ef` · **Volání `test`:** ř. 54 · **Callback:** `54–62` · **Skupina:** [`main.@group:1`](#symbol-5932778a0b1c75ac) · **Původní název:** `jsme novější než server → nic se nezobrazí`

**Příprava:** Minimum `1.0.0`, `latest_version` `1.0.0`.

**Požadovaný assert contract:** `newerAvailable` i `updateRequired` jsou `null`.

**Meze:** Zobrazení řádku se tu nezkouší, jen hodnoty brány. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-bee945f4d728ba5f"></a>
#### 4.4 Číslo buildu se do porovnání nepočítá

**ID:** `SYMBOL-bee945f4d728ba5f` · **Volání `test`:** ř. 64 · **Callback:** `64–72` · **Skupina:** [`main.@group:1`](#symbol-5932778a0b1c75ac) · **Původní název:** `build číslo se do porovnání nepočítá (1.0.1+2 vs 1.0.1)`

**Příprava:** Vlastní verze `1.0.1` (build `2` ze `setUp`); odpověď s minimem `1.0.0` a `latest_version` `1.0.1+9`.

**Požadovaný assert contract:** `newerAvailable` je `null`.

**Meze:** Název uvádí srovnání `1.0.1+2` proti `1.0.1`; server ve skutečnosti hlásí `1.0.1+9`, build tedy nese i serverová strana. `updateRequired` se nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-43d43ca8622713b0"></a>
#### 4.5 Prázdné `min_supported_version` varování nespolkne

**ID:** `SYMBOL-43d43ca8622713b0` · **Volání `test`:** ř. 74 · **Callback:** `76–88` · **Skupina:** [`main.@group:1`](#symbol-5932778a0b1c75ac) · **Původní název:** `🪤 PAST: prázdné min_supported_version NESMÍ varování spolknout`

**Příprava:** Prázdné `min_supported_version`, `latest_version` `1.0.2`.

**Požadovaný assert contract:** `newerAvailable` je `1.0.2` a `updateRequired` je `null`.

**Meze:** Komentář ř. 77–80 popisuje doporučení příručky a důvod pasti; pořadí čtení v produkčním kódu test nečte. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-256a63d843aa1b09"></a>
#### 4.6 Opakovaná kontrola varování zase zruší

**ID:** `SYMBOL-256a63d843aa1b09` · **Volání `test`:** ř. 91 · **Callback:** `91–97` · **Skupina:** [`main.@group:1`](#symbol-5932778a0b1c75ac) · **Původní název:** `opakovaná kontrola varování zase sundá, když se přestane hlásit`

**Příprava:** Odpověď jen s `latest_version` `1.0.2`, potom jen s `1.0.1`.

**Požadovaný assert contract:** Po první odpovědi je `newerAvailable` `1.0.2`, po druhé `null`.

**Meze:** `updateRequired` se nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-d2918afda04f3aa1"></a>
#### 4.7 Prázdná odpověď nevyvolá varování ani blokaci

**ID:** `SYMBOL-d2918afda04f3aa1` · **Volání `test`:** ř. 101 · **Callback:** `101–106` · **Skupina:** [`main.@group:2`](#symbol-3443c23a85c88712) · **Původní název:** `prázdná odpověď serveru → žádné varování, žádná blokace`

**Příprava:** Prázdná mapa.

**Požadovaný assert contract:** `newerAvailable` i `updateRequired` jsou `null`.

**Meze:** Že se chování aplikace nezmění (název skupiny), se zkouší jen na hodnotách brány. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-462d3b00095e9ba8"></a>
#### 4.8 Číslo místo řetězce v `latest_version` nic nevyvolá

**ID:** `SYMBOL-462d3b00095e9ba8` · **Volání `test`:** ř. 108 · **Callback:** `108–116` · **Skupina:** [`main.@group:2`](#symbol-3443c23a85c88712) · **Původní název:** `latest_version je nesmysl (číslo místo řetězce) → nespadne`

**Příprava:** Minimum `1.0.0`, `latest_version` číslo 42.

**Požadovaný assert contract:** `newerAvailable` i `updateRequired` jsou `null`.

**Meze:** Že volání nespadne, plyne z doběhnutí. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-969a15bf6459c62c"></a>
#### 4.9 Nečitelné číslo verze nic nevyvolá

**ID:** `SYMBOL-969a15bf6459c62c` · **Volání `test`:** ř. 118 · **Callback:** `118–125` · **Skupina:** [`main.@group:2`](#symbol-3443c23a85c88712) · **Původní název:** `nečitelné číslo verze → radši nic netvrdit`

**Příprava:** `latest_version` `nightly-build`.

**Požadovaný assert contract:** `newerAvailable` i `updateRequired` jsou `null`.

**Meze:** Zkouší se jen tento tvar. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-c3d73289598a2134"></a>
#### 4.10 Bez známé vlastní verze se nevaruje

**ID:** `SYMBOL-c3d73289598a2134` · **Volání `test`:** ř. 127 · **Callback:** `127–133` · **Skupina:** [`main.@group:2`](#symbol-3443c23a85c88712) · **Původní název:** `vlastní verzi neznáme → ⛔ netvrdit „jsi starý"`

**Příprava:** Prázdná `currentVersion`, `latest_version` se smyšlenou verzí X.Y.Z.

**Požadovaný assert contract:** `newerAvailable` i `updateRequired` jsou `null`.

**Meze:** Zkouší se jen prázdná vlastní verze. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-3973382e74c81605"></a>
#### 4.11 `checkAtStartup` bez pluginu a sítě nic nevyvolá

**ID:** `SYMBOL-3973382e74c81605` · **Volání `test`:** ř. 135 · **Callback:** `137–145` · **Skupina:** [`main.@group:2`](#symbol-3443c23a85c88712) · **Původní název:** `checkAtStartup bez pluginu i bez sítě = appka jede beze změny`

**Příprava:** Inicializace testovací vazby, prázdná vlastní verze (komentář ř. 139: `package_info` v testu nedosáhne), `await checkAtStartup()`.

**Požadovaný assert contract:** `newerAvailable` i `updateRequired` jsou `null`.

**Meze:** Co `checkAtStartup` při prázdné verzi dělá (například zda vůbec zkouší síť), test neověřuje; kontroluje jen výsledné hodnoty. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-2113c9d1b2dc4ccd"></a>
#### 4.12 Verze pod minimem vyžádá aktualizaci

**ID:** `SYMBOL-2113c9d1b2dc4ccd` · **Volání `test`:** ř. 150 · **Callback:** `150–163` · **Skupina:** [`main.@group:3`](#symbol-64d3cd19b57e56ee) · **Původní název:** `pod minimem → force update (a varování se s tím neplete)`

**Příprava:** Vlastní verze `1.0.1`, odpověď s minimem `2.0.0`, syntetickou adresou aktualizace a zprávou.

**Požadovaný assert contract:** `updateRequired` není `null` a jeho `updateUrl` se rovná adrese z odpovědi.

**Meze:** Že se varování s blokací neplete (název), aserce nekontroluje: `newerAvailable` se nečte. Adresa je syntetická a neopisuje se. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-646460b4c80cd43c"></a>
#### 4.13 Verze nad minimem se neblokuje ani při mnohem novější verzi serveru

**ID:** `SYMBOL-646460b4c80cd43c` · **Volání `test`:** ř. 165 · **Callback:** `166–174` · **Skupina:** [`main.@group:3`](#symbol-64d3cd19b57e56ee) · **Původní název:** `nad minimem → ⛔ NIKDY neblokovat (přihlášení, sync, alarmy jedou)`

**Příprava:** Minimum `1.0.0`, `latest_version` `5.0.0`.

**Požadovaný assert contract:** `updateRequired` je `null` a `newerAvailable` je `5.0.0`.

**Meze:** Přihlášení, synchronizace ani alarmy z názvu se nezkoušejí; ověřují se jen hodnoty brány. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-4205f49cd187d4d4"></a>
#### 4.14 Rozbité minimum neblokuje

**ID:** `SYMBOL-4205f49cd187d4d4` · **Volání `test`:** ř. 176 · **Callback:** `176–182` · **Skupina:** [`main.@group:3`](#symbol-64d3cd19b57e56ee) · **Původní název:** `rozbité min_supported_version → fail-open, neblokuje`

**Příprava:** `min_supported_version` = `ROZBITO`.

**Požadovaný assert contract:** `updateRequired` je `null`.

**Meze:** `newerAvailable` se nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-2f8227a1faee52d5"></a>
#### 4.15 Bez varování se řádek nevykreslí

**ID:** `SYMBOL-2f8227a1faee52d5` · **Volání `testWidgets`:** ř. 193 · **Callback:** `194–200` · **Skupina:** [`main.@group:4`](#symbol-f6a0e4d285f1c73b) · **Původní název:** `bez varování je řádek neviditelný (nic nepřekrývá)`

**Příprava:** `newerAvailable` = `null`, vykreslení [`main.@group:4.wrap`](#symbol-7c1c8cb3d93fd2e0).

**Požadovaný assert contract:** Prvek s klíčem `settings_newer_version_tile` se nenajde a nenajde se ani žádný `ListTile`.

**Meze:** Že nic nepřekrývá (název), se dokládá jen nepřítomností prvku. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-a63f68e0c4667a89"></a>
#### 4.16 Při starší verzi se řádek zobrazí s textem a číslem verze

**ID:** `SYMBOL-a63f68e0c4667a89` · **Volání `testWidgets`:** ř. 202 · **Callback:** `203–224` · **Zmrazený rozsah (historie):** `203–222` · **Skupina:** [`main.@group:4`](#symbol-f6a0e4d285f1c73b) · **Původní název:** `při starší verzi se řádek zobrazí i s číslem verze`

**Příprava:** `newerAvailable` = `1.0.2`, vykreslení [`main.@group:4.wrap`](#symbol-7c1c8cb3d93fd2e0) a `pump`.

**Požadovaný assert contract:** Dlaždice s klíčem `settings_newer_version_tile`, text „Je k dispozici novější verze — řekněte si o nové APK správci svého serveru.“ a text „Nejnovější verze: 1.0.2“ se najdou po jednom; `Dialog`, `AlertDialog` ani `MaterialBanner` se nenajdou.

**Meze:** Komentáře ř. 210–212 popisují změny znění. Jiné jazyky se nezkoušejí. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

<a id="symbol-10860117efb40612"></a>
#### 4.17 Řádek se objeví i po pozdější změně hodnoty

**ID:** `SYMBOL-10860117efb40612` · **Volání `testWidgets`:** ř. 226 · **Callback:** `227–236` · **Zmrazený rozsah (historie):** `225–234` · **Skupina:** [`main.@group:4`](#symbol-f6a0e4d285f1c73b) · **Původní název:** `řádek reaguje živě (dorazí až po vykreslení obrazovky)`

**Příprava:** Vykreslení [`main.@group:4.wrap`](#symbol-7c1c8cb3d93fd2e0) s `null` a ověření, že dlaždice chybí; pak `newerAvailable` = `2.0.0` a `pump`.

**Požadovaný assert contract:** Dlaždice se potom najde jednou.

**Meze:** Text dlaždice se tu nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje varování, blokaci nebo zobrazení řádku.

### Vlastní pomocné definice a registrace

<a id="symbol-d25207af8c382dd5"></a>
#### `main`

**ID:** `SYMBOL-d25207af8c382dd5` · **Umístění:** `7–238` · **Zmrazený rozsah (historie):** `7–236` · **Role:** registrační kořen

Doc komentář ř. 7–13, deklarace na ř. 14. Registrační kořen: deklaruje `gate` = `AppVersionGate.instance`. Lokální `void main()` registruje `setUp`, `tearDown` a 4 skupiny; volajícím je testovací framework. Doc komentář tvrdí, že testy souboru kromě vlastního tvrzení kontrolují i, že `updateRequired` zůstalo `null`. **Platí kód:** případy 4.4, 4.6 a 4.15–4.17 `updateRequired` vůbec nekontrolují a případ 4.12 (regrese blokující větve) naopak požaduje hodnotu jinou než `null` – FIND-D3-1910.

<a id="symbol-9607cca63ebc60e0"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-9607cca63ebc60e0` · **Volání:** ř. 17 · **Umístění:** `17–22` · **Role:** registrační kořen

Před každým případem nastaví `currentVersion` na `1.0.1`, `currentBuild` na `2` a `newerAvailable` i `updateRequired` na `null`.

<a id="symbol-c8a5903098cc1617"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-c8a5903098cc1617` · **Volání:** ř. 24 · **Umístění:** `24–29` · **Role:** registrační kořen

Po každém případu vrátí `currentVersion` a `currentBuild` na prázdný řetězec a `newerAvailable` i `updateRequired` na `null`.

<a id="symbol-5932778a0b1c75ac"></a>
#### `main.@group:1`

**ID:** `SYMBOL-5932778a0b1c75ac` · **Volání:** ř. 31 · **Umístění:** `31–98` · **Role:** registrační kořen

Skupina `varování o novější verzi` registruje 6 případů (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6).

<a id="symbol-3443c23a85c88712"></a>
#### `main.@group:2`

**ID:** `SYMBOL-3443c23a85c88712` · **Volání:** ř. 100 · **Umístění:** `100–147` · **Role:** registrační kořen

Skupina `⭐ FAIL-OPEN — nedostupná / rozbitá verze = beze změny chování` registruje 5 případů (č. 4.7, 4.8, 4.9, 4.10, 4.11).

<a id="symbol-64d3cd19b57e56ee"></a>
#### `main.@group:3`

**ID:** `SYMBOL-64d3cd19b57e56ee` · **Volání:** ř. 149 · **Umístění:** `149–183` · **Role:** registrační kořen

Skupina `⛔ REGRESE: blokující větev se nezměnila` registruje 3 případy (č. 4.12, 4.13, 4.14).

<a id="symbol-f6a0e4d285f1c73b"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f6a0e4d285f1c73b` · **Volání:** ř. 185 · **Umístění:** `185–237` · **Zmrazený rozsah (historie):** `185–235` · **Role:** registrační kořen

Skupina `řádek v Nastavení` registruje 3 případy (č. 4.15, 4.16, 4.17) a definuje lokální funkci [`main.@group:4.wrap`](#symbol-7c1c8cb3d93fd2e0).

<a id="symbol-7c1c8cb3d93fd2e0"></a>
#### `main.@group:4.wrap`

**ID:** `SYMBOL-7c1c8cb3d93fd2e0` · **Umístění:** `186–191` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-f6a0e4d285f1c73b)

Lokální funkce skupiny: vrátí `MaterialApp` s českou lokalizací, delegáty a podporovanými jazyky `AppLocalizations` a obrazovkou se samotným `NewerVersionTile`. Podle výskytu jména ve zdroji ho používají 3 z 17 případů modulu (č. 4.15, 4.16, 4.17).

## Modul 5: `background_llu_headers_test.dart`

**Zdroj:** `mobile/test/core/services/background_llu_headers_test.dart`

Případy volají statickou [`BackgroundCgmService.lluGraphHeaders`](../mobile/cgm-pristup-a-llu.md#symbol-b306abc87c5c7cd8) a kontrolují vrácenou mapu hlaviček; síť se nevolá. Syntetický token a e-mail jsou literály testu a neopisují se. Doc komentář ř. 4–14 před `main` popisuje regresi `llu_http_400` (chybějící hlavička `account-id` na cestě služby na pozadí) a uvádí, že test hlídá tvar požadavku, ne HTTP.

### Dohledatelné test cases

<a id="symbol-31512eddcf5c8f13"></a>
#### 5.1 Mapa obsahuje `account-id`, `login-id` a `Authorization`

**ID:** `SYMBOL-31512eddcf5c8f13` · **Volání `test`:** ř. 17 · **Callback:** `17–27` · **Skupina:** [`main.@group:1`](#symbol-95d657cacb0be50d) · **Původní název:** `posílá account-id — bez něj Abbott vrací HTTP 400`

**Příprava:** Syntetický token, `accountId` z 64 znaků `a` a syntetický e-mail.

**Požadovaný assert contract:** Hlavička `account-id` je tento řetězec z 64 znaků, `login-id` je zadaný e-mail a `Authorization` je `Bearer` následovaný tokenem.

**Meze:** Odpověď Abbottu (HTTP 400 z názvu) se nezkouší; jde jen o tvar mapy. Výpočet `account-id` z identifikátoru uživatele se tu nevolá, hodnota je zadaná. Vazba: hlavičky požadavku LLU nemají vlastní CALC kartu; případ ověřuje tvar mapy hlaviček.

<a id="symbol-e337a515819291c3"></a>
#### 5.2 `product` a `User-Agent` hlásí tentýž klient iOS

**ID:** `SYMBOL-e337a515819291c3` · **Volání `test`:** ř. 29 · **Callback:** `29–39` · **Skupina:** [`main.@group:1`](#symbol-95d657cacb0be50d) · **Původní název:** `product i User-Agent hlásí TÉHOŽ klienta (iOS)`

**Příprava:** Jen syntetický token.

**Požadovaný assert contract:** `product` je `llu.ios`, `User-Agent` obsahuje `iPhone` a `4.16.0` a `version` je `4.16.0`.

**Meze:** Komentář ř. 36: verze má sedět s `LibreLinkUpService` a serverovým pollerem; ty test nečte. Komentář ř. 32–33 je historická poznámka. Vazba: hlavičky požadavku LLU nemají vlastní CALC kartu; případ ověřuje tvar mapy hlaviček.

<a id="symbol-67b129df11e1d820"></a>
#### 5.3 `User-Agent` neobsahuje `dart`

**ID:** `SYMBOL-67b129df11e1d820` · **Volání `test`:** ř. 41 · **Callback:** `41–44` · **Skupina:** [`main.@group:1`](#symbol-95d657cacb0be50d) · **Původní název:** `User-Agent NESMÍ prozradit Dart — Abbott by request odmítl`

**Příprava:** Jen syntetický token.

**Požadovaný assert contract:** Hodnota `User-Agent` převedená na malá písmena neobsahuje `dart`.

**Meze:** Že by Abbott požadavek odmítl, uvádí jen název. Vazba: hlavičky požadavku LLU nemají vlastní CALC kartu; případ ověřuje tvar mapy hlaviček.

<a id="symbol-a626a14cf7ad4924"></a>
#### 5.4 Prázdné a chybějící identifikátory se vynechají

**ID:** `SYMBOL-a626a14cf7ad4924` · **Volání `test`:** ř. 46 · **Callback:** `47–55` · **Skupina:** [`main.@group:1`](#symbol-95d657cacb0be50d) · **Původní název:** `chybějící/prázdné identifikátory se vynechají, ne posílají prázdné`

**Příprava:** Syntetický token, prázdný `accountId` a `loginId` `null`.

**Požadovaný assert contract:** Mapa neobsahuje klíče `account-id` ani `login-id`.

**Meze:** Ostatní hlavičky se nekontrolují. Vazba: hlavičky požadavku LLU nemají vlastní CALC kartu; případ ověřuje tvar mapy hlaviček.

### Vlastní pomocné definice a registrace

<a id="symbol-132db98f8f4f70e9"></a>
#### `main`

**ID:** `SYMBOL-132db98f8f4f70e9` · **Umístění:** `4–57` · **Role:** registrační kořen

Doc komentář ř. 4–14, deklarace na ř. 15. Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-95d657cacb0be50d"></a>
#### `main.@group:1`

**ID:** `SYMBOL-95d657cacb0be50d` · **Volání:** ř. 16 · **Umístění:** `16–56` · **Role:** registrační kořen

Skupina `lluGraphHeaders` registruje 4 případy (č. 5.1, 5.2, 5.3, 5.4).

## Modul 6: `background_monitor_watchdog_test.dart`

**Zdroj:** `mobile/test/core/services/background_monitor_watchdog_test.dart`

Případy volají statické funkce [`BackgroundMonitorWatchdog`](../mobile/monitor-watchdog.md#symbol-4b36828bc3f17172) ([`BackgroundMonitorWatchdog.heartbeat`](../mobile/monitor-watchdog.md#symbol-9464be677e8fa988), [`BackgroundMonitorWatchdog.disarm`](../mobile/monitor-watchdog.md#symbol-2fe67a88a012740c), [`BackgroundMonitorWatchdog.armedFor`](../mobile/monitor-watchdog.md#symbol-6c4abbbe8dee8589)) a čtou jeho konstanty `notifId`, `timeout` a `spec` nad mockovanými předvolbami a nad bránou na oko [`_FakeGateway`](#symbol-5acb115e8d4dd652), která plánování jen zapisuje do mapy. Výchozí čas `t0` je 30. 8. 2026 22:00 bez časové zóny. Doc komentář ř. 7–11 před `main` popisuje účel pojistky (upozornění cestou mimo zastavenou službu); skutečný budík operačního systému se nespouští.

### Dohledatelné test cases

<a id="symbol-3d2af7eb68b57676"></a>
#### 6.1 První cyklus naplánuje budík na `t0 + timeout`

**ID:** `SYMBOL-3d2af7eb68b57676` · **Volání `test`:** ř. 22 · **Callback:** `22–34` · **Původní název:** `cyklus nasadí budík přesně [timeout] dopředu`

**Příprava:** Brána [`_FakeGateway`](#symbol-5acb115e8d4dd652), `heartbeat` v čase `t0`.

**Požadovaný assert contract:** V mapě `scheduled` je pod `notifId` čas `t0 + timeout` a `armedFor` vrací tentýž čas.

**Meze:** Délka `timeout` se nečte; test porovnává s konstantou třídy. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky).

<a id="symbol-5f8dd23d820886c6"></a>
#### 6.2 Cyklus hned po předchozím budík nepřeplánuje

**ID:** `SYMBOL-5f8dd23d820886c6` · **Volání `test`:** ř. 36 · **Callback:** `37–51` · **Původní název:** `další cyklus hned po sobě budík NEpřenasazuje (šetří baterii)`

**Příprava:** Brána [`_FakeGateway`](#symbol-5acb115e8d4dd652), `heartbeat` v `t0` a znovu o 5 minut později.

**Požadovaný assert contract:** `scheduleCalls` = 1 a `armedFor` je stále `t0 + timeout`.

**Meze:** Komentář v názvu (šetří baterii) je záměr autora; spotřeba se nezkouší. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky).

<a id="symbol-7235ef44f749e84a"></a>
#### 6.3 Cyklus blízko termínu budík posune

**ID:** `SYMBOL-7235ef44f749e84a` · **Volání `test`:** ř. 53 · **Callback:** `53–66` · **Původní název:** `cyklus blízko výstřelu budík odsune dál`

**Příprava:** Brána [`_FakeGateway`](#symbol-5acb115e8d4dd652), `heartbeat` v `t0` a v `t0` + 30 minut.

**Požadovaný assert contract:** `scheduleCalls` = 2 a v `scheduled` je čas druhého cyklu + `timeout`.

**Meze:** Přesná hranice přeplánování se nezkouší; že je 30 minut blízko termínu, závisí na konstantách třídy, které test nečte. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky).

<a id="symbol-10ca1facdfb921dd"></a>
#### 6.4 Po posledním cyklu zůstane budík naplánovaný a text říká, že se nevyhodnocuje

**ID:** `SYMBOL-10ca1facdfb921dd` · **Volání `test`:** ř. 68 · **Callback:** `68–87` · **Původní název:** `když se smyčka zastaví, budík zůstane nasazený a vystřelí`

**Příprava:** Brána [`_FakeGateway`](#symbol-5acb115e8d4dd652), jediný `heartbeat` v `t0`.

**Požadovaný assert contract:** Čas pod `notifId` není `null` a je dřív než `t0` + 1 hodina (důvod aserce: upozornění do hodiny); text `spec.body` obsahuje `NEVYHODNOCUJÍ`.

**Meze:** Výstřel budíku se nesimuluje; ověřuje se jen naplánovaný čas a text oznámení. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky).

<a id="symbol-80f18ddc7aea7204"></a>
#### 6.5 Vypnutí monitoringu budík zruší

**ID:** `SYMBOL-80f18ddc7aea7204` · **Volání `test`:** ř. 89 · **Callback:** `89–98` · **Původní název:** `vypnutý monitoring → budík se sundá (žádný planý poplach)`

**Příprava:** Brána [`_FakeGateway`](#symbol-5acb115e8d4dd652), `heartbeat` v `t0`, potom `disarm`.

**Požadovaný assert contract:** Mapa `scheduled` je prázdná a `armedFor` je `null`.

**Meze:** Že nevznikne planý poplach (název), se dokládá jen prázdnou mapou brány. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky).

<a id="symbol-2197e6015dd5d053"></a>
#### 6.6 Nepovolený přesný budík nezapíše značku a příští cyklus to zkusí znovu

**ID:** `SYMBOL-2197e6015dd5d053` · **Volání `test`:** ř. 100 · **Callback:** `100–116` · **Původní název:** `nepovolený přesný budík → značka se NEzapíše (nelžeme si)`

**Příprava:** Brána [`_FakeGateway`](#symbol-5acb115e8d4dd652) s `canSchedule: false`, `heartbeat` v `t0`; potom nová brána a `heartbeat` v `t0` + 5 minut.

**Požadovaný assert contract:** Po prvním cyklu je `armedFor` `null`; nová brána má `scheduleCalls` = 1.

**Meze:** Druhý pokus jde přes jinou instanci brány; že tatáž brána zkusí plánovat znovu, se nezkouší. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky).

<a id="symbol-72a463f16cf967c3"></a>
#### 6.7 Selhání plánovače nevyhodí výjimku

**ID:** `SYMBOL-72a463f16cf967c3` · **Volání `test`:** ř. 118 · **Callback:** `118–125` · **Původní název:** `selhání plánovače nesmí vyhodit výjimku do smyčky`

**Příprava:** Brána [`_FakeGateway`](#symbol-5acb115e8d4dd652) s `throwOnSchedule: true`, `heartbeat` v `t0`.

**Požadovaný assert contract:** Volání doběhne bez výjimky a `armedFor` je `null`.

**Meze:** Že smyčka a alarmy běží dál (komentář ř. 122), se nezkouší; jde jen o jedno volání. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md#presun-pojistky).

<a id="symbol-9f6d16481b6d7c22"></a>
#### 6.8 Číslo oznámení pojistky se liší od 41, 42 a 3

**ID:** `SYMBOL-9f6d16481b6d7c22` · **Volání `test`:** ř. 127 · **Callback:** `127–131` · **Původní název:** `ID se nesmí srazit s jinou notifikací (41 CGM zdroj, 42 tlak)`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `notifId` není 41, 42 ani 3.

**Meze:** Jiná čísla se nekontrolují; význam 41, 42 a 3 uvádějí jen název a komentář ř. 130. Vazba: případ kontroluje jen kolizi čísla oznámení s jinými oznámeními; nejde o plánování.

### Vlastní pomocné definice a registrace

<a id="symbol-c2048ae510a244ee"></a>
#### `main`

**ID:** `SYMBOL-c2048ae510a244ee` · **Umístění:** `7–132` · **Role:** registrační kořen

Doc komentář ř. 7–11, deklarace na ř. 12. Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje čas `t0` (30. 8. 2026 22:00). Lokální `void main()` registruje `setUp` a 8 případů na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-cf7cc1ee3dd28a13"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-cf7cc1ee3dd28a13` · **Volání:** ř. 15 · **Umístění:** `15–18` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a zavolá `SharedPreferences.resetStatic`.

<a id="symbol-5acb115e8d4dd652"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-5acb115e8d4dd652` · **Umístění:** `134–167` · **Role:** atrapa nebo třída na oko

Brána na oko implementující [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db): volby `canSchedule` a `throwOnSchedule`, počítadlo `scheduleCalls`, mapa `scheduled` (číslo oznámení → čas) a seznam `shown`. Podle výskytu jména ve zdroji ho používá 7 z 8 případů modulu (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7).

<a id="symbol-36ac865a594658ea"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-36ac865a594658ea` · **Umístění:** `135` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-5acb115e8d4dd652)

Konstruktor s volitelnými `canSchedule` (výchozí `true`) a `throwOnSchedule` (výchozí `false`).

<a id="symbol-b9d772a46f9efca1"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-b9d772a46f9efca1` · **Umístění:** `144–145` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-5acb115e8d4dd652)

Přidá číslo oznámení do `shown`.

<a id="symbol-969a5384414f93d1"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-969a5384414f93d1` · **Umístění:** `147–158` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-5acb115e8d4dd652)

Při `throwOnSchedule` vyhodí `StateError`; jinak zvýší `scheduleCalls`, při `canSchedule` = `false` vrátí `false`, jinak uloží čas pod číslem oznámení do `scheduled` a vrátí `true`.

<a id="symbol-90b8a2fde887ac53"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-90b8a2fde887ac53` · **Umístění:** `160–163` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-5acb115e8d4dd652)

Odebere číslo oznámení z `scheduled`.

<a id="symbol-181c5f1b3e11f661"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-181c5f1b3e11f661` · **Umístění:** `165–166` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-5acb115e8d4dd652)

Vrátí množinu klíčů `scheduled`.

## Modul 7: `background_push_highwater_test.dart`

**Zdroj:** `mobile/test/core/services/background_push_highwater_test.dart`

Případy volají statickou [`BackgroundCgmService.selectReadingsToPush`](../mobile/cgm-prenos-a-okna.md#symbol-18d790929872f6ec) nad syntetickým oknem z lokální funkce [`main.window`](#symbol-40ad40802704c0c5) nebo nad ručně zapsanými body; časy značek počítá lokální funkce [`main.msAgo`](#symbol-9242a853fa067959). `now` je 26. 8. 2026 22:00 UTC. Nic se neodesílá. Doc komentář ř. 4–8 před `main` uvádí, že při jakékoli nejistotě má jít celé okno a testy hlídají hlavně to. Hodnoty bodů jsou glykémie v mmol/l (v testu bez jednotky); výběr je nečte.

### Dohledatelné test cases

<a id="symbol-972dab1a180ec4b0"></a>
#### 7.1 Bez značky se vybere celé okno

**ID:** `SYMBOL-972dab1a180ec4b0` · **Volání `test`:** ř. 28 · **Callback:** `28–36` · **Skupina:** [`main.@group:1`](#symbol-425b0bbd42f01d88) · **Původní název:** `chybí značka (čerstvá instalace / po aktualizaci)`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5), `hwmMs` `null`, poslední plný push před 5 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výsledek má délku celého okna.

**Meze:** Kontroluje se jen délka výsledku, ne pořadí ani totožnost bodů. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-8d280f1e30ff5858"></a>
#### 7.2 Bez značky posledního plného pushe se vybere celé okno

**ID:** `SYMBOL-8d280f1e30ff5858` · **Volání `test`:** ř. 38 · **Callback:** `38–47` · **Skupina:** [`main.@group:1`](#symbol-425b0bbd42f01d88) · **Původní název:** `chybí značka posledního plného pushe`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5), značka před 5 minutami ([`main.msAgo`](#symbol-9242a853fa067959)), `lastFullPushMs` `null`.

**Požadovaný assert contract:** Výsledek má délku celého okna.

**Meze:** Kontroluje se jen délka výsledku, ne pořadí ani totožnost bodů. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-0d5c8fa4d367ab4b"></a>
#### 7.3 Stará značka vybere celé okno

**ID:** `SYMBOL-0d5c8fa4d367ab4b` · **Volání `test`:** ř. 49 · **Callback:** `49–58` · **Skupina:** [`main.@group:1`](#symbol-425b0bbd42f01d88) · **Původní název:** `značka je stará (byl výpadek) → hoj díry celým oknem`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5), značka před 3 hodinami a poslední plný push před 5 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výsledek má délku celého okna.

**Meze:** Kontroluje se jen délka výsledku, ne pořadí ani totožnost bodů. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-9ba7bac5de8f93a5"></a>
#### 7.4 Plný push starší než hodinu vybere celé okno

**ID:** `SYMBOL-9ba7bac5de8f93a5` · **Volání `test`:** ř. 60 · **Callback:** `60–69` · **Skupina:** [`main.@group:1`](#symbol-425b0bbd42f01d88) · **Původní název:** `celé okno neslo déle než hodinu → pošli ho znovu`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5), značka před 5 minutami a poslední plný push před 2 hodinami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výsledek má délku celého okna.

**Meze:** Kontroluje se jen délka výsledku, ne pořadí ani totožnost bodů. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-e4861a2d8d78a340"></a>
#### 7.5 Značka z budoucnosti vybere celé okno

**ID:** `SYMBOL-e4861a2d8d78a340` · **Volání `test`:** ř. 71 · **Callback:** `71–80` · **Skupina:** [`main.@group:1`](#symbol-425b0bbd42f01d88) · **Původní název:** `značka z budoucnosti (přenastavené hodiny) → celé okno`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5), značka `now` + 1 hodina a poslední plný push před 5 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výsledek má délku celého okna.

**Meze:** Kontroluje se jen délka výsledku, ne pořadí ani totožnost bodů. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-4ac4f20a35beef85"></a>
#### 7.6 Nerozparsovatelný čas bodu vybere celé okno

**ID:** `SYMBOL-4ac4f20a35beef85` · **Volání `test`:** ř. 82 · **Callback:** `82–92` · **Skupina:** [`main.@group:1`](#symbol-425b0bbd42f01d88) · **Původní název:** `nerozparsovatelný timestamp → celé okno (nic se nezahodí)`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5) doplněné bodem s `value` 5,0 mmol/l a `timestamp` `nesmysl`; značka i plný push před 5 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výsledek má délku celého doplněného okna.

**Meze:** Kontroluje se jen délka výsledku, ne pořadí ani totožnost bodů. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-a469b7a680f83fe7"></a>
#### 7.7 Čas bodu jiného typu než řetězec vybere celé okno

**ID:** `SYMBOL-a469b7a680f83fe7` · **Volání `test`:** ř. 94 · **Callback:** `94–103` · **Skupina:** [`main.@group:1`](#symbol-425b0bbd42f01d88) · **Původní název:** `timestamp není string → celé okno`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5) doplněné bodem s `value` 5,0 mmol/l a `timestamp` 42; značka i plný push před 5 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výsledek má délku celého doplněného okna.

**Meze:** Kontroluje se jen délka výsledku, ne pořadí ani totožnost bodů. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-8fcc54879d328772"></a>
#### 7.8 V běžném provozu se vyberou jen body nad značkou s překryvem 15 minut

**ID:** `SYMBOL-8fcc54879d328772` · **Volání `test`:** ř. 107 · **Callback:** `107–128` · **Skupina:** [`main.@group:2`](#symbol-9b713da327b255a1) · **Původní název:** `posílá jen body nad značkou + 15min překryv`

**Příprava:** Okno z [`main.window`](#symbol-40ad40802704c0c5) (komentář: 140 bodů po 5 minutách), značka před 10 minutami a plný push před 20 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Vybere se 5 bodů; poslední vybraný má čas posledního bodu okna a nejstarší vybraný je novější než značka − 15 minut.

**Meze:** Komentář ř. 116–117 vysvětluje výběr bodů 20, 15, 10, 5 a 0 minut zpět; aserce kontroluje jen počet, poslední bod a dolní mez. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-f3e1a87dba9ff876"></a>
#### 7.9 Bod těsně pod značkou překryv zahrne

**ID:** `SYMBOL-f3e1a87dba9ff876` · **Volání `test`:** ř. 130 · **Callback:** `130–143` · **Skupina:** [`main.@group:2`](#symbol-9b713da327b255a1) · **Původní název:** `překryv zahrne i bod TĚSNĚ pod značkou (raději víc než míň)`

**Příprava:** Body 7 minut zpět (5,5 mmol/l) a v `now` (5,6 mmol/l); značka před 5 minutami, plný push před 30 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Vyberou se 2 body.

**Meze:** Které body to jsou, se nekontroluje, jen jejich počet. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-2fd89a0ebc0acd6c"></a>
#### 7.10 Bez nového bodu nad značkou je výběr prázdný

**ID:** `SYMBOL-2fd89a0ebc0acd6c` · **Volání `test`:** ř. 145 · **Callback:** `145–159` · **Skupina:** [`main.@group:2`](#symbol-9b713da327b255a1) · **Původní název:** `nic nového nad značkou → prázdný výběr (POST se přeskočí)`

**Příprava:** Jediný bod 40 minut zpět (5,5 mmol/l); značka před 5 minutami, plný push před 30 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výběr je prázdný.

**Meze:** Že se požadavek POST přeskočí (název), se nezkouší; odesílání se nevolá. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

<a id="symbol-9c9d9d0e5bddef03"></a>
#### 7.11 Prázdný vstup dá prázdný výběr

**ID:** `SYMBOL-9c9d9d0e5bddef03` · **Volání `test`:** ř. 161 · **Callback:** `161–171` · **Skupina:** [`main.@group:2`](#symbol-9b713da327b255a1) · **Původní název:** `prázdný vstup zůstane prázdný`

**Příprava:** Prázdný konstantní seznam; značka i plný push před 5 minutami ([`main.msAgo`](#symbol-9242a853fa067959)).

**Požadovaný assert contract:** Výběr je prázdný.

**Meze:** Zkouší se jen tento stav značek. Vazba: [CALC-CGM-PUSH-HWM](../../technika/cgm-prenos-a-okna.md#vyber-pro-odeslani).

### Vlastní pomocné definice a registrace

<a id="symbol-0bca225cd985851b"></a>
#### `main`

**ID:** `SYMBOL-0bca225cd985851b` · **Umístění:** `4–173` · **Role:** registrační kořen

Doc komentář ř. 4–8, deklarace na ř. 9. Registrační kořen: deklaruje `now` (26. 8. 2026 22:00 UTC). Lokální `void main()` registruje 2 skupiny a definuje lokální funkce [`main.window`](#symbol-40ad40802704c0c5), [`main.msAgo`](#symbol-9242a853fa067959); volajícím je testovací framework.

<a id="symbol-40ad40802704c0c5"></a>
#### `main.window`

**ID:** `SYMBOL-40ad40802704c0c5` · **Umístění:** `12–23` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-0bca225cd985851b)

Lokální funkce `main`: vrátí seznam `points` bodů (výchozí 140) po `stepMin` minutách (výchozí 5) od nejstaršího po nejnovější; poslední bod má čas `now`. Bod má `value` 6.0 (glykémie v mmol/l, v testu bez jednotky), `timestamp` v ISO 8601, `source` `libre_api` a `idempotency_key` složený ze zdroje a času v sekundách. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8).

<a id="symbol-9242a853fa067959"></a>
#### `main.msAgo`

**ID:** `SYMBOL-9242a853fa067959` · **Umístění:** `25` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-0bca225cd985851b)

Lokální funkce `main`: vrátí epochové milisekundy času `now` minus zadaná délka. Podle výskytu jména ve zdroji ho používá všech 11 případů modulu.

<a id="symbol-425b0bbd42f01d88"></a>
#### `main.@group:1`

**ID:** `SYMBOL-425b0bbd42f01d88` · **Volání:** ř. 27 · **Umístění:** `27–104` · **Role:** registrační kořen

Skupina `selectReadingsToPush — při nejistotě CELÉ okno` registruje 7 případů (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7).

<a id="symbol-9b713da327b255a1"></a>
#### `main.@group:2`

**ID:** `SYMBOL-9b713da327b255a1` · **Volání:** ř. 106 · **Umístění:** `106–172` · **Role:** registrační kořen

Skupina `selectReadingsToPush — běžný provoz` registruje 4 případy (č. 7.8, 7.9, 7.10, 7.11).

## Modul 8: `background_wearable_intent_mute_test.dart`

**Zdroj:** `mobile/test/core/services/background_wearable_intent_mute_test.dart`

Případy volají statické [`BackgroundCgmService.isWearableSourceMuted`](../mobile/cgm-provozni-stav.md#symbol-5dbe200433ab4175) a [`BackgroundCgmService.readWearableIntentsFailOpen`](../mobile/cgm-provozni-stav.md#symbol-fd795919e67164fb) nad mapou záměrů zdrojů nebo nad mockovanými předvolbami z lokální funkce [`main.prefsWith`](#symbol-a7d850d967ccc279). Hlavička souboru (ř. 1–9) popisuje bod W-2 (umlčení hlášek „data nepřicházejí“ a „data chybí“ u zdroje označeného „Nepoužívám“ nebo „Pozastavit“) a pravidlo fail-open: bez platné cache se nic neumlčí. Samotné hlášky ani jejich odesílání se tu nevolají.

### Dohledatelné test cases

<a id="symbol-23dc0d0b9aae9c60"></a>
#### 8.1 Umlčí se jen výslovné `dont_use` a `pause`

**ID:** `SYMBOL-23dc0d0b9aae9c60` · **Volání `test`:** ř. 27 · **Callback:** `27–41` · **Skupina:** [`main.@group:1`](#symbol-c3797bae929042d5) · **Původní název:** `umlčí JEN výslovné dont_use / pause`

**Příprava:** Mapa `garmin` → `dont_use`, `oura` → `pause`, `health_connect` → `use`.

**Požadovaný assert contract:** `isWearableSourceMuted` vrátí `true` pro `garmin` a `oura` a `false` pro `health_connect`.

**Meze:** Jiné zdroje se nezkoušejí. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-401d4ac218cdf314"></a>
#### 8.2 Chybějící klíč, prázdná mapa a neznámá hodnota neumlčí

**ID:** `SYMBOL-401d4ac218cdf314` · **Volání `test`:** ř. 43 · **Callback:** `43–64` · **Skupina:** [`main.@group:1`](#symbol-c3797bae929042d5) · **Původní název:** `chybějící klíč / prázdná mapa / neznámá hodnota ⇒ NEumlčet`

**Příprava:** Prázdná mapa; mapa jen s `oura`; hodnota `DONT_USE`; hodnota `paused` (vždy dotaz na `garmin`).

**Požadovaný assert contract:** Pro každý z těchto vstupů vrátí `false`.

**Meze:** Komentář ř. 53: neznámá hodnota (například budoucí záměr) má raději hlásit. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-1241bc78317a48c3"></a>
#### 8.3 Platná cache se načte; záměr `dont_use` se umlčí, `use` ne

**ID:** `SYMBOL-1241bc78317a48c3` · **Volání `test`:** ř. 68 · **Callback:** `68–86` · **Skupina:** [`main.@group:2`](#symbol-d3473c1284e63cb4) · **Původní název:** `platná cache (přesně to, co zapisuje DataSourcesApiClient)`

**Příprava:** Předvolby z [`main.prefsWith`](#symbol-a7d850d967ccc279) s `dataSourceIntentsCache` jako JSON: `garmin` → `use`, `oura` → `dont_use`, `health_connect` → `pause`.

**Požadovaný assert contract:** Načtená mapa se rovná zapsané; `oura` je umlčená a `garmin` ne.

**Meze:** Umlčení `health_connect` (`pause`) se tu nekontroluje. Že cache zapisuje `DataSourcesApiClient` (název), test neověřuje. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-d40614a02331cad9"></a>
#### 8.4 Bez cache je mapa prázdná a nic se neumlčí

**ID:** `SYMBOL-d40614a02331cad9` · **Volání `test`:** ř. 88 · **Callback:** `89–95` · **Skupina:** [`main.@group:2`](#symbol-d3473c1284e63cb4) · **Původní název:** `🔴 bez cache (čerstvá instalace) ⇒ prázdná mapa ⇒ nic se neumlčí`

**Příprava:** Prázdné předvolby z [`main.prefsWith`](#symbol-a7d850d967ccc279).

**Požadovaný assert contract:** Načtená mapa je prázdná a `garmin` není umlčený.

**Meze:** Zkouší se jen zdroj `garmin`. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-a9f17b5b3f63d280"></a>
#### 8.5 Prázdný řetězec v cache dá prázdnou mapu

**ID:** `SYMBOL-a9f17b5b3f63d280` · **Volání `test`:** ř. 97 · **Callback:** `97–102` · **Skupina:** [`main.@group:2`](#symbol-d3473c1284e63cb4) · **Původní název:** `🔴 prázdný řetězec ⇒ fail-open`

**Příprava:** Předvolby z [`main.prefsWith`](#symbol-a7d850d967ccc279) s prázdným řetězcem pod `dataSourceIntentsCache`.

**Požadovaný assert contract:** Načtená mapa je prázdná.

**Meze:** Umlčení se tu nekontroluje. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-6584ca995528e570"></a>
#### 8.6 Rozbitý JSON v cache nevyhodí výjimku a dá prázdnou mapu

**ID:** `SYMBOL-6584ca995528e570` · **Volání `test`:** ř. 104 · **Callback:** `104–113` · **Skupina:** [`main.@group:2`](#symbol-d3473c1284e63cb4) · **Původní název:** `🔴 rozbitý JSON ⇒ fail-open, nehází`

**Příprava:** Předvolby z [`main.prefsWith`](#symbol-a7d850d967ccc279) s neuzavřeným JSON `{"garmin":"dont_use"`.

**Požadovaný assert contract:** Čtení skončí bez výjimky (`returnsNormally`) a vrátí prázdnou mapu.

**Meze:** Že z cyklu služby nic neunikne, se dokládá jen tímto voláním; cyklus se nespouští. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-2f60f624f29be99d"></a>
#### 8.7 JSON se seznamem místo mapy dá prázdnou mapu

**ID:** `SYMBOL-2f60f624f29be99d` · **Volání `test`:** ř. 115 · **Callback:** `115–120` · **Skupina:** [`main.@group:2`](#symbol-d3473c1284e63cb4) · **Původní název:** `🔴 JSON správný, ale ne mapa (seznam) ⇒ fail-open`

**Příprava:** Předvolby z [`main.prefsWith`](#symbol-a7d850d967ccc279) s JSON seznamem `["garmin","dont_use"]`.

**Požadovaný assert contract:** Načtená mapa je prázdná.

**Meze:** Výjimka se tu výslovně nekontroluje. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-f32b6b892e9e1096"></a>
#### 8.8 Číslo pod klíčem cache nevyhodí výjimku a dá prázdnou mapu

**ID:** `SYMBOL-f32b6b892e9e1096` · **Volání `test`:** ř. 122 · **Callback:** `123–134` · **Skupina:** [`main.@group:2`](#symbol-d3473c1284e63cb4) · **Původní název:** `🔴 cizí typ pod klíčem (int místo String) ⇒ nehází, fail-open`

**Příprava:** Předvolby z [`main.prefsWith`](#symbol-a7d850d967ccc279) s hodnotou 42 (`int`) pod `dataSourceIntentsCache`.

**Požadovaný assert contract:** Čtení skončí bez výjimky (`returnsNormally`) a vrátí prázdnou mapu.

**Meze:** Komentář ř. 124–125 jmenuje `TypeError` z `getString`; typ chyby test nekontroluje. Že z cyklu služby nic neunikne, se dokládá jen tímto voláním; cyklus se nespouští. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

<a id="symbol-8da48acf0223fc91"></a>
#### 8.9 Hodnoty, které nejsou řetězcem, se vynechají

**ID:** `SYMBOL-8da48acf0223fc91` · **Volání `test`:** ř. 136 · **Callback:** `137–146` · **Skupina:** [`main.@group:2`](#symbol-d3473c1284e63cb4) · **Původní název:** `nestringové hodnoty v mapě se tiše vynechají (jako readCachedIntents)`

**Příprava:** Předvolby z [`main.prefsWith`](#symbol-a7d850d967ccc279) s JSON `garmin` → `dont_use`, `oura` → `null`, `health_connect` → 7.

**Požadovaný assert contract:** Načtená mapa obsahuje jen `garmin` → `dont_use` a `oura` není umlčená.

**Meze:** Shoda s `readCachedIntents` (název) se nezkouší; ta se tu nevolá. Vazba: [CALC-CGM-WEARABLE-INFO-MUTING](../../technika/cgm-provozni-stav.md#zamer-wearable).

### Vlastní pomocné definice a registrace

<a id="symbol-3d19980ce9fd2d44"></a>
#### `main`

**ID:** `SYMBOL-3d19980ce9fd2d44` · **Umístění:** `18–148` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 2 skupiny a definuje lokální funkci [`main.prefsWith`](#symbol-a7d850d967ccc279); volajícím je testovací framework.

<a id="symbol-a7d850d967ccc279"></a>
#### `main.prefsWith`

**ID:** `SYMBOL-a7d850d967ccc279` · **Umístění:** `21–24` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-3d19980ce9fd2d44)

Lokální funkce `main`: nastaví mockované předvolby na zadané hodnoty a vrátí instanci `SharedPreferences`. Podle výskytu jména ve zdroji ho používá 7 z 9 případů modulu (č. 8.3, 8.4, 8.5, 8.6, 8.7, 8.8, 8.9).

<a id="symbol-c3797bae929042d5"></a>
#### `main.@group:1`

**ID:** `SYMBOL-c3797bae929042d5` · **Volání:** ř. 26 · **Umístění:** `26–65` · **Role:** registrační kořen

Skupina `isWearableSourceMuted — čistá funkce, pozitivní detekce` registruje 2 případy (č. 8.1, 8.2).

<a id="symbol-d3473c1284e63cb4"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d3473c1284e63cb4` · **Volání:** ř. 67 · **Umístění:** `67–147` · **Role:** registrační kořen

Skupina `readWearableIntentsFailOpen — čtení cache z prefs` registruje 7 případů (č. 8.3, 8.4, 8.5, 8.6, 8.7, 8.8, 8.9).

## Modul 9: `data_source_channel_test.dart`

**Zdroj:** `mobile/test/core/services/data_source_channel_test.dart`

Skupina [`main.@group:1`](#symbol-a71ee804b2e7fb69) kontroluje konstanty a kanál [`DataSourceContradictionNotifier`](../mobile/zdroje-upozorneni.md#symbol-c638f89633d59ffb) (včetně [`DataSourceContradictionNotifier.ensureChannel`](../mobile/zdroje-upozorneni.md#symbol-6a8f1d6cafd96f4d)), množiny [`AlarmDndService`](../mobile/alarm-dnd.md#symbol-213427cafa029f9d) a štítky [`NotificationCenter.labelForType`](../mobile/historie-a-klepnuti.md#symbol-90253a72eb6b83b2). Skupina [`main.@group:2`](#symbol-a4a18683c60b2746) čte zdrojový soubor `lib/core/services/background_cgm_service.dart` jako text přes [`_readBgService`](#symbol-b8e80450a2bf78a6) a [`_findUp`](#symbol-613031c933bb6f6b) (hledání `pubspec.yaml` od pracovního adresáře nahoru); produkční kód se tím nespouští. Hlavička souboru (ř. 1–14) popisuje změnu M-03: hlášky o výpadku zdrojů jdou na sdílený tichý kanál „Zdroje dat“. Za nejdůležitější označuje „ten poslední“ test a popisuje ho jako výčet kanálů s ID a důležitostí v `initialize()` (ř. 9–12); to odpovídá skupině [`main.@group:2`](#symbol-a4a18683c60b2746) a jejímu předposlednímu případu, poslední případ souboru kontroluje volání helperu hlášek.

### Dohledatelné test cases

<a id="symbol-1116afac1514c3c7"></a>
#### 9.1 ID kanálu „Zdroje dat“ je `data_source_contradiction`

**ID:** `SYMBOL-1116afac1514c3c7` · **Volání `test`:** ř. 29 · **Callback:** `29–38` · **Skupina:** [`main.@group:1`](#symbol-a71ee804b2e7fb69) · **Původní název:** `ID je historické a NEZMĚNILO se (jinak by vznikl druhý kanál)`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `channelId` je `data_source_contradiction` a `channel.id` se mu rovná.

**Meze:** Že jinak vznikne druhý kanál (název), se nezkouší. Vazba: kanály oznámení a jejich důležitost nemají v této dávce CALC vazbu; případ ověřuje konstanty, množiny nebo štítky.

<a id="symbol-056c6f8707d5a824"></a>
#### 9.2 Kanál má nízkou důležitost, bez zvuku a bez vibrace

**ID:** `SYMBOL-056c6f8707d5a824` · **Volání `test`:** ř. 40 · **Callback:** `40–45` · **Skupina:** [`main.@group:1`](#symbol-a71ee804b2e7fb69) · **Původní název:** `⛔ Importance.low, bez zvuku, bez vibrace`

**Příprava:** Konstanta `channel`.

**Požadovaný assert contract:** `importance` je `Importance.low`, `playSound` i `enableVibration` jsou `false`.

**Meze:** Nastavení kanálu v zařízení se nezkouší. Vazba: kanály oznámení a jejich důležitost nemají v této dávce CALC vazbu; případ ověřuje konstanty, množiny nebo štítky.

<a id="symbol-ea149ed27ec1d6d3"></a>
#### 9.3 Název kanálu je `Zdroje dat`

**ID:** `SYMBOL-ea149ed27ec1d6d3` · **Volání `test`:** ř. 47 · **Callback:** `47–53` · **Skupina:** [`main.@group:1`](#symbol-a71ee804b2e7fb69) · **Původní název:** `název je společný pro výpadek i rozpor („Zdroje dat")`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `channelName` je `Zdroje dat` a `channel.name` se mu rovná.

**Meze:** Že název sdílí výpadek i rozpor (název), se nezkouší. Vazba: kanály oznámení a jejich důležitost nemají v této dávce CALC vazbu; případ ověřuje konstanty, množiny nebo štítky.

<a id="symbol-6ae10cdb56028b94"></a>
#### 9.4 Kanál není alarmový a nepřebíjí režim Nerušit

**ID:** `SYMBOL-6ae10cdb56028b94` · **Volání `test`:** ř. 55 · **Callback:** `55–64` · **Skupina:** [`main.@group:1`](#symbol-a71ee804b2e7fb69) · **Původní název:** `⛔ není to alarmový kanál a ⛔ nepřebíjí Nerušit`

**Příprava:** ID kanálu `data_source_contradiction`.

**Požadovaný assert contract:** ID není v `dndBypassChannels`, `isLowAlarmChannel` vrátí `false` a `dndBypassChannels` je přesně množina s `bypassLowChannelId` (důvod aserce: M-03 nesmělo množinu rozšířit).

**Meze:** Chování režimu Nerušit v zařízení se nezkouší. Vazba: kanály oznámení a jejich důležitost nemají v této dávce CALC vazbu; případ ověřuje konstanty, množiny nebo štítky.

<a id="symbol-2a3eb0b1be7a5cc1"></a>
#### 9.5 Historie oznámení zná štítek kanálu

**ID:** `SYMBOL-2a3eb0b1be7a5cc1` · **Volání `test`:** ř. 66 · **Callback:** `66–76` · **Skupina:** [`main.@group:1`](#symbol-a71ee804b2e7fb69) · **Původní název:** `historie notifikací zná štítek kanálu`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `labelForType` vrátí pro ID kanálu `Zdroje dat`, pro `cgm_foreground` `Upozornění` a pro `proactive_gentle` `Tip`.

**Meze:** Jiné typy se nezkoušejí. Vazba: kanály oznámení a jejich důležitost nemají v této dávce CALC vazbu; případ ověřuje konstanty, množiny nebo štítky.

<a id="symbol-26fb696dfc88901d"></a>
#### 9.6 `ensureChannel` bez nativní strany vrátí `false` bez výjimky

**ID:** `SYMBOL-26fb696dfc88901d` · **Volání `test`:** ř. 78 · **Callback:** `79–87` · **Skupina:** [`main.@group:1`](#symbol-a71ee804b2e7fb69) · **Původní název:** `ensureChannel bez nativní strany NEHÁZÍ a vrátí false (= fallback)`

**Příprava:** Nový `FlutterLocalNotificationsPlugin` na hostiteli testů.

**Požadovaný assert contract:** `ensureChannel` vrátí `false`.

**Meze:** Komentář ř. 80–82: na hostiteli se implementace Androidu nenajde a hláška má jít na původní kanál; zařízení ani odeslání hlášky se nezkouší. Vazba: kanály oznámení a jejich důležitost nemají v této dávce CALC vazbu; případ ověřuje konstanty, množiny nebo štítky.

<a id="symbol-7285d692dc7683ff"></a>
#### 9.7 Zdroj služby na pozadí obsahuje původní deklarace ID kanálů

**ID:** `SYMBOL-7285d692dc7683ff` · **Volání `test`:** ř. 91 · **Callback:** `91–125` · **Skupina:** [`main.@group:2`](#symbol-a4a18683c60b2746) · **Původní název:** `ID konstanty jsou přesně ty, co byly před M-03`

**Příprava:** Text souboru z [`_readBgService`](#symbol-b8e80450a2bf78a6); při `null` případ selže voláním `fail`.

**Požadovaný assert contract:** Text obsahuje 9 zadaných řádků deklarací ID kanálů (od `_foregroundChannelId` po `_proactiveHypoWindowChannelId`); `legacyLowChannelId` je `cgm_alarm_low`, `bypassLowChannelId` `cgm_alarm_low_dnd` a `hypoRiskChannelId` `hypo_prediction_alert`.

**Meze:** Kontroluje se textová přítomnost řádků ve zdroji, ne běh. Komentář ř. 92–98 popisuje dřívější `return` při nedostupném souboru; dnes případ selže. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-4413eb292ad95c6b"></a>
#### 9.8 Vytváření kanálů ve zdroji služby má přesně očekávané důležitosti

**ID:** `SYMBOL-4413eb292ad95c6b` · **Volání `test`:** ř. 127 · **Callback:** `128–163` · **Skupina:** [`main.@group:2`](#symbol-a4a18683c60b2746) · **Původní název:** `initialize() zakládá PŘESNĚ tyhle kanály s PŘESNĚ touhle důležitostí`

**Příprava:** Text souboru z [`_readBgService`](#symbol-b8e80450a2bf78a6) (při `null` selže); regulární výraz najde každý `AndroidNotificationChannel(` s prvním argumentem a nejbližším následujícím `importance:`.

**Požadovaný assert contract:** Mapa nálezů se přesně rovná očekávané mapě 12 kanálů s důležitostí (například `_alarmLowChannelId` → `Importance.max`, `_signalLostChannelId` → `Importance.defaultImportance`).

**Meze:** Název mluví o `initialize()`, výraz ale prohledá celý soubor (komentář ř. 135–137). Komentář ř. 145–147: kanál „Zdroje dat“ se zakládá až přes `ensureChannel`. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-2f11f9388d44b87c"></a>
#### 9.9 Hlášky o zdrojích jdou přes fail-open helper s původními záložními kanály

**ID:** `SYMBOL-2f11f9388d44b87c` · **Volání `test`:** ř. 165 · **Callback:** `166–209` · **Zmrazený rozsah (historie):** `166–200` · **Skupina:** [`main.@group:2`](#symbol-a4a18683c60b2746) · **Původní název:** `obě hlášky o zdrojích jdou přes fail-open helper, každá se SVÝM původním kanálem jako záchranou`

**Příprava:** Text souboru z [`_readBgService`](#symbol-b8e80450a2bf78a6) (při `null` selže).

**Požadovaný assert contract:** `_showDataSourceInfoNotification(` se v textu vyskytuje 5×; text obsahuje `id: syaiVarovaniNoticeId,`, `id: preferredFallbackNoticeId,`, předání záložních kanálů `_foregroundChannelId` a `_proactiveGentleChannelId`, texty hlášek „data nepřicházejí“ a „data chybí“ a výpočty čísel oznámení `300 + …` a `340 + …`.

**Meze:** Komentář ř. 173 uvádí „1 definice + 3 volání“; ř. 176–179 doplňují čtvrté volání a aserce čeká 5 výskytů. Kontroluje se jen text zdroje. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-997cae548a1762f8"></a>
#### `main`

**ID:** `SYMBOL-997cae548a1762f8` · **Umístění:** `25–211` · **Zmrazený rozsah (historie):** `25–202` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-a71ee804b2e7fb69"></a>
#### `main.@group:1`

**ID:** `SYMBOL-a71ee804b2e7fb69` · **Volání:** ř. 28 · **Umístění:** `28–88` · **Role:** registrační kořen

Skupina `kanál „Zdroje dat" (data_source_contradiction)` registruje 6 případů (č. 9.1, 9.2, 9.3, 9.4, 9.5, 9.6).

<a id="symbol-a4a18683c60b2746"></a>
#### `main.@group:2`

**ID:** `SYMBOL-a4a18683c60b2746` · **Volání:** ř. 90 · **Umístění:** `90–210` · **Zmrazený rozsah (historie):** `90–201` · **Role:** registrační kořen

Skupina `🔴 výčet existujících kanálů v BackgroundCgmService — beze změny` registruje 3 případy (č. 9.7, 9.8, 9.9).

<a id="symbol-b8e80450a2bf78a6"></a>
#### `_readBgService`

**ID:** `SYMBOL-b8e80450a2bf78a6` · **Umístění:** `213–222` · **Zmrazený rozsah (historie):** `204–213` · **Role:** pomocná definice

Najde `pubspec.yaml` přes [`_findUp`](#symbol-613031c933bb6f6b), složí cestu `lib/core/services/background_cgm_service.dart` s oddělovačem platformy a vrátí obsah souboru; když `pubspec.yaml` nebo soubor chybí, vrátí `null`. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 9.7, 9.8, 9.9).

<a id="symbol-613031c933bb6f6b"></a>
#### `_findUp`

**ID:** `SYMBOL-613031c933bb6f6b` · **Umístění:** `224–235` · **Zmrazený rozsah (historie):** `215–226` · **Role:** pomocná definice

Doc komentář na ř. 224, deklarace na ř. 225: od aktuálního adresáře hledá soubor zadaného jména nejvýš v 5 úrovních (přes rodiče, dokud se rodič liší) a vrátí ho, jinak `null`. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používá ho helper [`_readBgService`](#symbol-b8e80450a2bf78a6).

## Modul 10: `data_source_contradiction_policy_test.dart`

**Zdroj:** `mobile/test/core/services/data_source_contradiction_policy_test.dart`

Případy volají čisté funkce [`ContradictionPolicy`](../mobile/zdroje-upozorneni.md#symbol-8116a1062cc4d473) ([`ContradictionPolicy.isNight`](../mobile/zdroje-upozorneni.md#symbol-952f81ca12365526), [`ContradictionPolicy.decide`](../mobile/zdroje-upozorneni.md#symbol-3dc1c186316eaa53), [`ContradictionPolicy.acknowledge`](../mobile/zdroje-upozorneni.md#symbol-59d44d35e9f06091)), [`ContradictionSourceState`](../mobile/zdroje-upozorneni.md#symbol-44f056a6b1fbf92b) ([`ContradictionSourceState.fromJson`](../mobile/zdroje-upozorneni.md#symbol-145a779ee22a0963), `toJson`) a statické funkce [`DataSourceContradictionNotifier`](../mobile/zdroje-upozorneni.md#symbol-c638f89633d59ffb) ([`DataSourceContradictionNotifier.shouldCheckNow`](../mobile/zdroje-upozorneni.md#symbol-7504f4c200b84929), [`DataSourceContradictionNotifier.readStates`](../mobile/zdroje-upozorneni.md#symbol-1042ba80a9bbaf0f), [`DataSourceContradictionNotifier.writeStates`](../mobile/zdroje-upozorneni.md#symbol-3e3b4ad8fdabda4b), [`DataSourceContradictionNotifier.notifIdFor`](../mobile/zdroje-upozorneni.md#symbol-bdb40e414ae04058)). `decide` volají případy přes lokální funkci [`main.decide`](#symbol-490505abe2ee412f), která bez zadaného času dosadí denní čas `day` (10. 9. 2026 10:00); noční čas `night` je téhož dne 23:30. Hlavička souboru (ř. 1–12) jmenuje brzdy proti šumu: jednou za epizodu, strop 30 dní na zdroj a noc 22:00–8:00 s odložením; tvrzení, že pravidlo nezná glykémii, kanály ani pozadí, se týká produkčního kódu a test ho nekontroluje.

### Dohledatelné test cases

<a id="symbol-8cdba8cc69049b14"></a>
#### 10.1 Noc trvá od 22:00 do 7:59

**ID:** `SYMBOL-8cdba8cc69049b14` · **Volání `test`:** ř. 39 · **Callback:** `39–46` · **Skupina:** [`main.@group:1`](#symbol-1e341daf5679dd24) · **Původní název:** `22:00 a 7:59 je noc; 8:00 a 21:59 není`

**Příprava:** Časy 10. 9. 2026.

**Požadovaný assert contract:** `isNight` vrátí `true` pro 22:00, 23:59, 0:00 a 7:59 a `false` pro 8:00 a 21:59.

**Meze:** Jiné minuty se nezkoušejí; časová zóna se nenastavuje. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-66a928811fdf3b5d"></a>
#### 10.2 Bez rozporu se nic neděje a stav zůstane výchozí

**ID:** `SYMBOL-66a928811fdf3b5d` · **Volání `test`:** ř. 50 · **Callback:** `50–54` · **Skupina:** [`main.@group:2`](#symbol-f9e9280c66c718dd) · **Původní název:** `receiving_anyway=false ⇒ nic, stav prázdný`

**Příprava:** Rozpor `false`, výchozí stav, čas `day` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce je `none` a další stav se rovná výchozímu.

**Meze:** Zkouší se jen denní čas. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-5325ee4ed8fbecb0"></a>
#### 10.3 První rozpor ve dne vyvolá oznámení a zapíše strop

**ID:** `SYMBOL-5325ee4ed8fbecb0` · **Volání `test`:** ř. 56 · **Callback:** `56–63` · **Skupina:** [`main.@group:2`](#symbol-f9e9280c66c718dd) · **Původní název:** `první true (ve dne) ⇒ notifikace + epizoda oznámená + strop`

**Příprava:** Rozpor `true`, výchozí stav, čas `day` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `notify`; `episodeActive` a `episodeNotified` jsou `true`, `lastNotifiedAt` = `day` a `deferred` je `false`.

**Meze:** Odeslání oznámení se nezkouší; jde o rozhodnutí čisté funkce. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-1f93cf767493b148"></a>
#### 10.4 Druhý rozpor hned po prvním už nic nevyvolá

**ID:** `SYMBOL-1f93cf767493b148` · **Volání `test`:** ř. 65 · **Callback:** `65–77` · **Skupina:** [`main.@group:2`](#symbol-f9e9280c66c718dd) · **Původní název:** `druhé true hned po sobě ⇒ ⛔ NIC (táž epizoda)`

**Příprava:** První `true` v `day`, druhé o 5 minut později (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none`; epizoda je aktivní a oznámená a `lastNotifiedAt` zůstává `day`.

**Meze:** Zkouší se jen krátký odstup. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-96667861e7ea3550"></a>
#### 10.5 Trvající rozpor nevyvolá oznámení ani po 40 dnech

**ID:** `SYMBOL-96667861e7ea3550` · **Volání `test`:** ř. 79 · **Callback:** `79–88` · **Skupina:** [`main.@group:2`](#symbol-f9e9280c66c718dd) · **Původní název:** `true trvá 40 dní ⇒ pořád táž epizoda ⇒ ⛔ nic ani po stropu`

**Příprava:** První `true` v `day`, druhé o 40 dní později bez přerušení (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none` a `lastNotifiedAt` zůstává `day`.

**Meze:** Délka stropu se nečte. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-b80f09e685016a27"></a>
#### 10.6 Konec rozporu ukončí epizodu a zachová čas posledního oznámení

**ID:** `SYMBOL-b80f09e685016a27` · **Volání `test`:** ř. 90 · **Callback:** `90–102` · **Skupina:** [`main.@group:2`](#symbol-f9e9280c66c718dd) · **Původní název:** `true → false ⇒ epizoda končí, strop (lastNotifiedAt) PŘEŽÍVÁ`

**Příprava:** `true` v `day`, pak `false` o den později (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none`; `episodeActive`, `episodeNotified` i `deferred` jsou `false` a `lastNotifiedAt` je `day`.

**Meze:** Zkouší se jen tento odstup. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-fd4a53913bfc5eb8"></a>
#### 10.7 Nová epizoda za 2 dny pod stropem nic nevyvolá

**ID:** `SYMBOL-fd4a53913bfc5eb8` · **Volání `test`:** ř. 106 · **Callback:** `106–124` · **Skupina:** [`main.@group:3`](#symbol-fb1e7843886c7e8d) · **Původní název:** `true → false → true za 2 dny ⇒ nová epizoda, ALE strop ⇒ ⛔ nic`

**Příprava:** `true` v `day`, `false` o den později, `true` za 2 dny (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none`; epizoda je aktivní, ale neoznámená, a `lastNotifiedAt` zůstává `day`.

**Meze:** Komentář ř. 119–120: strop je brzda; že se po vypršení oznámí, ukazuje případ 10.8. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-b0dc23d92874be16"></a>
#### 10.8 Po vypršení stropu (31 dní) se trvající epizoda oznámí

**ID:** `SYMBOL-b0dc23d92874be16` · **Volání `test`:** ř. 126 · **Callback:** `126–144` · **Skupina:** [`main.@group:3`](#symbol-fb1e7843886c7e8d) · **Původní název:** `…a po vypršení stropu (31 dní) se táž trvající epizoda oznámí`

**Příprava:** Stav z předchozí posloupnosti (`true`, `false`, `true` za 2 dny), pak `true` v `t31` = `day` + 31 dní (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Za 2 dny akce `none`; v `t31` akce `notify`, epizoda oznámená a `lastNotifiedAt` = `t31`.

**Meze:** Přesná hranice se zkouší v případu 10.10. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-1834e8872a19be9a"></a>
#### 10.9 Nová epizoda po 31 dnech vyvolá oznámení

**ID:** `SYMBOL-1834e8872a19be9a` · **Volání `test`:** ř. 146 · **Callback:** `146–157` · **Skupina:** [`main.@group:3`](#symbol-fb1e7843886c7e8d) · **Původní název:** `true → false → true po 31 dnech ⇒ nová epizoda ⇒ notifikace`

**Příprava:** `true` v `day`, `false` o 10 dní později a `true` v `day` + 31 dní (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `notify` a `lastNotifiedAt` = `t31`.

**Meze:** Zkouší se jen tento odstup. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-5242000c5ae4ee0a"></a>
#### 10.10 Rozpor právě po délce stropu `cap` už oznámí

**ID:** `SYMBOL-5242000c5ae4ee0a` · **Volání `test`:** ř. 159 · **Callback:** `159–172` · **Skupina:** [`main.@group:3`](#symbol-fb1e7843886c7e8d) · **Původní název:** `přesně 30 dní ⇒ strop už NEDRŽÍ (< cap, ne <=)`

**Příprava:** `true` v `day`, `false` o den později a `true` v `day` + `ContradictionPolicy.cap` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `notify`.

**Meze:** Délku `cap` test nečte; že je 30 dní, uvádí jen název. Ostré porovnání (`<`, ne `<=`) aserce dokládá: od posledního oznámení v `day` uplyne přesně `cap` a rozpor se už oznámí. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-a50ab5e232a903fa"></a>
#### 10.11 Čas posledního oznámení v budoucnosti nic nevyvolá

**ID:** `SYMBOL-a50ab5e232a903fa` · **Volání `test`:** ř. 174 · **Callback:** `175–181` · **Skupina:** [`main.@group:3`](#symbol-fb1e7843886c7e8d) · **Původní název:** `🪤 hodiny posunuté ZPĚT (lastNotifiedAt v budoucnu) ⇒ bezpečná strana = nic`

**Příprava:** Předchozí stav s `lastNotifiedAt` = `day` + 3 dny, rozpor `true` v `day` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none`.

**Meze:** Že jde o hodiny posunuté zpět, uvádí jen název; další stav se nekontroluje. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-952ea9986a654e0a"></a>
#### 10.12 První rozpor v noci se odloží

**ID:** `SYMBOL-952ea9986a654e0a` · **Volání `test`:** ř. 185 · **Callback:** `185–192` · **Skupina:** [`main.@group:4`](#symbol-f1a827cf4564a887) · **Původní název:** `první true v noci ⇒ defer, epizoda NEoznámená, deferred=true`

**Příprava:** Rozpor `true`, výchozí stav, čas `night` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `defer`; epizoda aktivní, neoznámená, `deferred` je `true` a `lastNotifiedAt` je `null`.

**Meze:** Zkouší se jen noční čas `night`. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-7690096ee7fdf07e"></a>
#### 10.13 Odložený rozpor se ráno v 8:30 oznámí

**ID:** `SYMBOL-7690096ee7fdf07e` · **Volání `test`:** ř. 194 · **Callback:** `194–202` · **Skupina:** [`main.@group:4`](#symbol-f1a827cf4564a887) · **Původní název:** `odložená v noci → ráno (8:30) ⇒ notifikace`

**Příprava:** Odložení v `night`, pak `true` 11. 9. 2026 v 8:30 (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `notify`; `deferred` je `false`, epizoda oznámená a `lastNotifiedAt` je ranní čas.

**Meze:** Zkouší se jen 8:30, ne přesně 8:00. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-0a60be79787713f8"></a>
#### 10.14 Odložený rozpor, který do rána zmizel, nic nevyvolá

**ID:** `SYMBOL-0a60be79787713f8` · **Volání `test`:** ř. 204 · **Callback:** `204–213` · **Skupina:** [`main.@group:4`](#symbol-f1a827cf4564a887) · **Původní název:** `odložená v noci → rozpor do rána ZMIZEL ⇒ nic, bez stropu`

**Příprava:** Odložení v `night`, pak `false` 11. 9. 2026 v 8:30 (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none` a další stav je výchozí (bez stropu).

**Meze:** Zkouší se jen ranní čas. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-c5a0b5e406034b87"></a>
#### 10.15 Už oznámená epizoda se v noci neodkládá

**ID:** `SYMBOL-c5a0b5e406034b87` · **Volání `test`:** ř. 215 · **Callback:** `215–220` · **Skupina:** [`main.@group:4`](#symbol-f1a827cf4564a887) · **Původní název:** `už oznámená epizoda v noci ⇒ nic (ne defer)`

**Příprava:** `true` v `day`, pak `true` v `night` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none` a `deferred` je `false`.

**Meze:** Zkouší se jen tento sled. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-d20801b020fce909"></a>
#### 10.16 Strop má přednost před nocí

**ID:** `SYMBOL-d20801b020fce909` · **Volání `test`:** ř. 222 · **Callback:** `222–229` · **Skupina:** [`main.@group:4`](#symbol-f1a827cf4564a887) · **Původní název:** `strop má přednost před nocí (v noci + strop ⇒ nic, ne defer)`

**Příprava:** Předchozí stav s `lastNotifiedAt` = `night` − 5 dní, rozpor `true` v `night` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none` a `deferred` je `false`.

**Meze:** Délka stropu se nečte. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-65529f192d8a402d"></a>
#### 10.17 Rozpor viděný v přehledu označí epizodu jako oznámenou bez stropu

**ID:** `SYMBOL-65529f192d8a402d` · **Volání `test`:** ř. 233 · **Callback:** `233–242` · **Skupina:** [`main.@group:5`](#symbol-cb861fc0a08cd704) · **Původní název:** `rozpor viděný v hubu ⇒ epizoda oznámená BEZ stropu`

**Příprava:** `acknowledge` s rozporem `true` a výchozím stavem.

**Požadovaný assert contract:** `episodeActive` a `episodeNotified` jsou `true`, `lastNotifiedAt` je `null` a `deferred` je `false`.

**Meze:** Zobrazení v přehledu se nezkouší; jde o čistou funkci. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-adcccb46ee412465"></a>
#### 10.18 Po viděné epizodě další rozpor nic nevyvolá

**ID:** `SYMBOL-adcccb46ee412465` · **Volání `test`:** ř. 244 · **Callback:** `244–251` · **Skupina:** [`main.@group:5`](#symbol-cb861fc0a08cd704) · **Původní název:** `po viděné epizodě další true ⇒ ⛔ žádná notifikace`

**Příprava:** Stav z `acknowledge` s rozporem, pak `true` v `day` (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `none`.

**Meze:** Další stav se nekontroluje. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-382c623073449b97"></a>
#### 10.19 Po viděné epizodě, konci a novém rozporu přijde oznámení

**ID:** `SYMBOL-382c623073449b97` · **Volání `test`:** ř. 253 · **Callback:** `254–266` · **Skupina:** [`main.@group:5`](#symbol-cb861fc0a08cd704) · **Původní název:** `viděno → false → true ⇒ nová epizoda ⇒ notifikace (strop se nepočítal)`

**Příprava:** Stav z `acknowledge`, `false` v `day` a `true` o den později (přes [`main.decide`](#symbol-490505abe2ee412f)).

**Požadovaný assert contract:** Akce `notify`.

**Meze:** Že se strop nepočítal (název), plyne jen z výsledku; `lastNotifiedAt` se nekontroluje. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-a7b6c1a26942e625"></a>
#### 10.20 `acknowledge` bez rozporu stav vynuluje a zachová strop

**ID:** `SYMBOL-a7b6c1a26942e625` · **Volání `test`:** ř. 268 · **Callback:** `268–279` · **Skupina:** [`main.@group:5`](#symbol-cb861fc0a08cd704) · **Původní název:** `acknowledge bez rozporu ⇒ reset, strop přežívá`

**Příprava:** Předchozí stav s aktivní, oznámenou a odloženou epizodou a `lastNotifiedAt` = `day`; `acknowledge` s rozporem `false`.

**Požadovaný assert contract:** Výsledek se rovná stavu jen s `lastNotifiedAt` = `day`.

**Meze:** Zkouší se jen tato kombinace. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-bdf49b1308ecaa32"></a>
#### 10.21 `toJson` a `fromJson` zachovají stav

**ID:** `SYMBOL-bdf49b1308ecaa32` · **Volání `test`:** ř. 283 · **Callback:** `283–291` · **Skupina:** [`main.@group:6`](#symbol-c685dfdc95430b08) · **Původní název:** `toJson → fromJson zachová vše`

**Příprava:** Stav s aktivní, oznámenou a odloženou epizodou a `lastNotifiedAt` = `day`.

**Požadovaný assert contract:** `fromJson(toJson())` se rovná původnímu stavu.

**Meze:** Tvar JSON se nekontroluje. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-7028bb68267adb0c"></a>
#### 10.22 Poškozený záznam dá výchozí stav bez výjimky

**ID:** `SYMBOL-7028bb68267adb0c` · **Volání `test`:** ř. 293 · **Callback:** `293–309` · **Skupina:** [`main.@group:6`](#symbol-c685dfdc95430b08) · **Původní název:** `poškozený záznam ⇒ výchozí stav, ⛔ žádná výjimka`

**Příprava:** `fromJson` s řetězcem `nesmysl`, s `null` a s mapou, kde `episode_active` je řetězec a `last_notified_ms` text.

**Požadovaný assert contract:** Pro každý z těchto vstupů vrátí výchozí stav.

**Meze:** Že nevznikne výjimka, plyne z doběhnutí. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-c50354148d85fff4"></a>
#### 10.23 Kontrola, která nikdy neběžela, se provede

**ID:** `SYMBOL-c50354148d85fff4` · **Volání `test`:** ř. 313 · **Callback:** `313–322` · **Skupina:** [`main.@group:7`](#symbol-03269167762a7e49) · **Původní název:** `nikdy neběželo ⇒ ano`

**Příprava:** `shouldCheckNow` bez `lastCheckAt`, s prázdnými stavy, v `day`.

**Požadovaný assert contract:** Vrátí `true`.

**Meze:** Zkouší se jen denní čas. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-b662b6c8d47e425b"></a>
#### 10.24 Hodinu po kontrole se nekontroluje, po `checkInterval` ano

**ID:** `SYMBOL-b662b6c8d47e425b` · **Volání `test`:** ř. 324 · **Callback:** `324–341` · **Skupina:** [`main.@group:7`](#symbol-03269167762a7e49) · **Původní název:** `před 1 h ⇒ ne; před 6 h ⇒ ano`

**Příprava:** `lastCheckAt` = `day` − 1 hodina, potom `day` − `checkInterval`; prázdné stavy.

**Požadovaný assert contract:** Nejdřív `false`, potom `true`.

**Meze:** Druhý bod používá `checkInterval`, ne pevných 6 hodin z názvu; délku intervalu test nečte. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-36d5cf77552ddd96"></a>
#### 10.25 Odložená noční hláška obejde brzdu ve dne, v noci ne

**ID:** `SYMBOL-36d5cf77552ddd96` · **Volání `test`:** ř. 343 · **Callback:** `343–363` · **Skupina:** [`main.@group:7`](#symbol-03269167762a7e49) · **Původní název:** `odložená noční notifikace obejde brzdu ve dne, ⛔ ne v noci`

**Příprava:** Stav `oura` s aktivní odloženou epizodou; poslední kontrola 30 minut před `day`, resp. 30 minut před `night`.

**Požadovaný assert contract:** Ve dne `true`, v noci `false`.

**Meze:** Zkouší se jen zdroj `oura`. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-57502fb228b30aa6"></a>
#### 10.26 Poslední kontrola v budoucnosti kontrolu povolí

**ID:** `SYMBOL-57502fb228b30aa6` · **Volání `test`:** ř. 365 · **Callback:** `365–374` · **Skupina:** [`main.@group:7`](#symbol-03269167762a7e49) · **Původní název:** `🪤 hodiny posunuté zpět (lastCheckAt v budoucnu) ⇒ ano`

**Příprava:** `lastCheckAt` = `day` + 2 dny, prázdné stavy.

**Požadovaný assert contract:** Vrátí `true`.

**Meze:** Že jde o hodiny posunuté zpět, uvádí jen název. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-e7a8f3037b56c4f9"></a>
#### 10.27 Zápis a čtení stavů jedním klíčem v předvolbách

**ID:** `SYMBOL-e7a8f3037b56c4f9` · **Volání `test`:** ř. 378 · **Callback:** `378–396` · **Skupina:** [`main.@group:8`](#symbol-0091cf30d8b33f13) · **Původní název:** `round-trip přes SharedPreferences`

**Příprava:** Prázdné mockované předvolby; stav `garmin` (aktivní, oznámená epizoda, `lastNotifiedAt` = `day`); `writeStates`.

**Požadovaný assert contract:** Pod `dataSourceContradictionState` je řetězec, `readStates` vrátí tutéž mapu a v předvolbách je jen tento klíč.

**Meze:** Tvar JSON se nekontroluje. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-38205eaa166211de"></a>
#### 10.28 Poškozený JSON stavů dá prázdnou mapu

**ID:** `SYMBOL-38205eaa166211de` · **Volání `test`:** ř. 398 · **Callback:** `398–404` · **Skupina:** [`main.@group:8`](#symbol-0091cf30d8b33f13) · **Původní název:** `poškozený JSON ⇒ prázdná mapa, ⛔ žádná výjimka`

**Příprava:** Předvolby s textem `{nesmysl` pod `dataSourceContradictionState`.

**Požadovaný assert contract:** `readStates` vrátí prázdnou mapu.

**Meze:** Že nevznikne výjimka, plyne z doběhnutí. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

<a id="symbol-cc41aff271ace18c"></a>
#### 10.29 Číslo oznámení pro zdroj je stálé a v pásmu 5400–5499

**ID:** `SYMBOL-cc41aff271ace18c` · **Volání `test`:** ř. 407 · **Callback:** `407–412` · **Původní název:** `notifIdFor — deterministické, v pásmu 5400–5499`

**Příprava:** Zdroj `oura`.

**Požadovaný assert contract:** Opakované `notifIdFor` vrátí totéž číslo, které je nejméně 5400 a menší než 5500.

**Meze:** Zkouší se jen zdroj `oura`; kolize s jinými čísly oznámení se nezkouší. Vazba: tichá hláška o rozporu zdroje nemá vlastní CALC kartu; případ ověřuje rozhodnutí, stav nebo brzdu dotazu, ne glykémii.

### Vlastní pomocné definice a registrace

<a id="symbol-4a764c86b21280d5"></a>
#### `main`

**ID:** `SYMBOL-4a764c86b21280d5` · **Umístění:** `19–413` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje pevné časy `day` (10. 9. 2026 10:00) a `night` (10. 9. 2026 23:30); komentář ř. 22: testy nezávisí na hodině spuštění. Lokální `void main()` registruje 8 skupin a 1 případ na nejvyšší úrovni a definuje lokální funkci [`main.decide`](#symbol-490505abe2ee412f); volajícím je testovací framework.

<a id="symbol-490505abe2ee412f"></a>
#### `main.decide`

**ID:** `SYMBOL-490505abe2ee412f` · **Umístění:** `27–36` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-4a764c86b21280d5)

Lokální funkce `main`: zavolá `ContradictionPolicy.decide` se zadaným příznakem rozporu, předchozím stavem a časem `now`, jinak s `day`. Podle výskytu jména ve zdroji ho používá 17 z 29 případů modulu (č. 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 10.9, 10.10, 10.11, 10.12, 10.13, 10.14, 10.15, 10.16, 10.18, 10.19).

<a id="symbol-1e341daf5679dd24"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1e341daf5679dd24` · **Volání:** ř. 38 · **Umístění:** `38–47` · **Role:** registrační kořen

Skupina `isNight — okno 22:00–8:00` registruje 1 případ (č. 10.1).

<a id="symbol-f9e9280c66c718dd"></a>
#### `main.@group:2`

**ID:** `SYMBOL-f9e9280c66c718dd` · **Volání:** ř. 49 · **Umístění:** `49–103` · **Role:** registrační kořen

Skupina `decide — jednou za epizodu` registruje 5 případů (č. 10.2, 10.3, 10.4, 10.5, 10.6).

<a id="symbol-fb1e7843886c7e8d"></a>
#### `main.@group:3`

**ID:** `SYMBOL-fb1e7843886c7e8d` · **Volání:** ř. 105 · **Umístění:** `105–182` · **Role:** registrační kořen

Skupina `decide — strop 30 dní přes blikající epizody` registruje 5 případů (č. 10.7, 10.8, 10.9, 10.10, 10.11).

<a id="symbol-f1a827cf4564a887"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f1a827cf4564a887` · **Volání:** ř. 184 · **Umístění:** `184–230` · **Role:** registrační kořen

Skupina `decide — noc: odložit, ⛔ ne zahodit` registruje 5 případů (č. 10.12, 10.13, 10.14, 10.15, 10.16).

<a id="symbol-cb861fc0a08cd704"></a>
#### `main.@group:5`

**ID:** `SYMBOL-cb861fc0a08cd704` · **Volání:** ř. 232 · **Umístění:** `232–280` · **Role:** registrační kořen

Skupina `acknowledge — viděno v hubu` registruje 4 případy (č. 10.17, 10.18, 10.19, 10.20).

<a id="symbol-c685dfdc95430b08"></a>
#### `main.@group:6`

**ID:** `SYMBOL-c685dfdc95430b08` · **Volání:** ř. 282 · **Umístění:** `282–310` · **Role:** registrační kořen

Skupina `ContradictionSourceState — JSON round-trip, tolerantní čtení` registruje 2 případy (č. 10.21, 10.22).

<a id="symbol-03269167762a7e49"></a>
#### `main.@group:7`

**ID:** `SYMBOL-03269167762a7e49` · **Volání:** ř. 312 · **Umístění:** `312–375` · **Role:** registrační kořen

Skupina `shouldCheckNow — brzda GETu z dashboardu` registruje 4 případy (č. 10.23, 10.24, 10.25, 10.26).

<a id="symbol-0091cf30d8b33f13"></a>
#### `main.@group:8`

**ID:** `SYMBOL-0091cf30d8b33f13` · **Volání:** ř. 377 · **Umístění:** `377–405` · **Role:** registrační kořen

Skupina `readStates / writeStates — jeden JSON klíč v prefs` registruje 2 případy (č. 10.27, 10.28).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-4240d469ecf7420c"></a>`SYMBOL-4240d469ecf7420c` · 21–24 | `main.@test:1.@probe:1`, callback `probe` | [případ 1.1 `main.@test:1`](#symbol-2af0968c1a82ccbe) | Zvýší `calls` a vrátí `true`. |
| <a id="symbol-4018a33e0476e2cc"></a>`SYMBOL-4018a33e0476e2cc` · 38–41 | `main.@test:2.@probe:1`, callback `probe` | [případ 1.2 `main.@test:2`](#symbol-762eb3de83ccecfe) | Zvýší `calls` a vrátí, zda `calls >= 4`. |
| <a id="symbol-d4ae26c4ea1e9b6a"></a>`SYMBOL-d4ae26c4ea1e9b6a` · 55–59 | `main.@test:3.@probe:1`, callback `probe` | [případ 1.3 `main.@test:3`](#symbol-d1fae74ef33dc3ab) | Zvýší `calls`; při `calls < 3` vyhodí `Exception`, jinak vrátí `true`. |
| <a id="symbol-bd786223470f28fc"></a>`SYMBOL-bd786223470f28fc` · 72–75 | `main.@test:4.@probe:1`, callback `probe` | [případ 1.4 `main.@test:4`](#symbol-e453088ef02aa73c) | Zvýší `calls` a vrátí `false`. |
| <a id="symbol-cb21fbd3e3075db5"></a>`SYMBOL-cb21fbd3e3075db5` · 91–95 | `main.@test:5.@probe:1`, callback `probe` | [případ 1.5 `main.@test:5`](#symbol-7c5a8dfcb191bb15) | Zvýší `calls`, nastaví `alive` na `false` a vrátí `false`. |
| <a id="symbol-a1b02dbad3050e2a"></a>`SYMBOL-a1b02dbad3050e2a` · 98 | `main.@test:5.@isActive:1`, callback `isActive` | [případ 1.5 `main.@test:5`](#symbol-7c5a8dfcb191bb15) | Vrátí aktuální hodnotu `alive`. |
| <a id="symbol-4a1f14639f2746ee"></a>`SYMBOL-4a1f14639f2746ee` · 40 | `main.stubServerSettings.@when:1`, stub `when` | [helper `main.stubServerSettings`](#symbol-857f7200c5451c04) | Zachytí `dio.get` s libovolnou adresou. |
| <a id="symbol-89fba5c729ee09c0"></a>`SYMBOL-89fba5c729ee09c0` · 41–45 | `main.stubServerSettings.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.stubServerSettings`](#symbol-857f7200c5451c04) | Vrátí odpověď 200 s tělem `{settings: s}` na cestě `/api/v1/app-settings`. |
| <a id="symbol-9ad8ca6f6ae4deb5"></a>`SYMBOL-9ad8ca6f6ae4deb5` · 57 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-717c150108ea30e0) | `getSensorType` vrátí `libre2plus`. |
| <a id="symbol-19ac0a71d4e07cf0"></a>`SYMBOL-19ac0a71d4e07cf0` · 58 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-717c150108ea30e0) | `getPenType` vrátí `novopen6`. |
| <a id="symbol-f8df2d70c1bec89c"></a>`SYMBOL-f8df2d70c1bec89c` · 59 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-717c150108ea30e0) | `getGlucoseUnit` vrátí `mmol/L`. |
| <a id="symbol-a0279f2948cae4c8"></a>`SYMBOL-a0279f2948cae4c8` · 60 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-717c150108ea30e0) | `getSensorTypeRaw` vrátí `libre2plus`. |
| <a id="symbol-99aaac90eec22bff"></a>`SYMBOL-99aaac90eec22bff` · 61 | `main.@setUp:1.@thenAnswer:5`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-717c150108ea30e0) | `getPenTypeRaw` vrátí `novopen6`. |
| <a id="symbol-76a7f28e4916548d"></a>`SYMBOL-76a7f28e4916548d` · 62 | `main.@setUp:1.@thenAnswer:6`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-717c150108ea30e0) | `getGlucoseUnitRaw` vrátí `mmol/L`. |
| <a id="symbol-216b29489ec49d6d"></a>`SYMBOL-216b29489ec49d6d` · 139 | `main.@group:1.@test:5.@when:1`, stub `when` | [případ 3.5 `main.@group:1.@test:5`](#symbol-1db387600142d8c7) | Zachytí `dio.get`; stub pak vyhodí `DioException` bez odpovědi. |
| <a id="symbol-cb910bf72e4246e4"></a>`SYMBOL-cb910bf72e4246e4` · 179 | `main.@group:2.@test:2.@when:1`, stub `when` | [případ 3.7 `main.@group:2.@test:2`](#symbol-90dd55712bfc2ecb) | Zachytí `dio.get`; stub pak vyhodí `DioException` typu `connectionError`. |
| <a id="symbol-0089a568285427fa"></a>`SYMBOL-0089a568285427fa` · 213 | `main.@group:2.@test:4.@when:1`, stub `when` | [případ 3.9 `main.@group:2.@test:4`](#symbol-38e8b61802c5b20f) | Zachytí `dio.get`; stub pak vyhodí chybu z [`main.http`](#symbol-4788e932e62b5001) se stavem 404. |
| <a id="symbol-587065f620a0f678"></a>`SYMBOL-587065f620a0f678` · 296 | `main.@group:4.stubAllGetters.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getLanguage` vrátí `cs`. |
| <a id="symbol-f31fee49e7da25ba"></a>`SYMBOL-f31fee49e7da25ba` · 297 | `main.@group:4.stubAllGetters.@thenAnswer:2`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getThemeMode` vrátí `system`. |
| <a id="symbol-43c240bb7288ed8a"></a>`SYMBOL-43c240bb7288ed8a` · 298 | `main.@group:4.stubAllGetters.@thenAnswer:3`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getDefaultChartRangeHours` vrátí 6 (hodin podle jména). |
| <a id="symbol-d7f959729ee137d7"></a>`SYMBOL-d7f959729ee137d7` · 299 | `main.@group:4.stubAllGetters.@thenAnswer:4`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isCgmSmoothingEnabled` vrátí `false`. |
| <a id="symbol-e3dd888e64a01f4f"></a>`SYMBOL-e3dd888e64a01f4f` · 300 | `main.@group:4.stubAllGetters.@thenAnswer:5`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getGlucoseTargetLow` vrátí 3,9 mmol/l. |
| <a id="symbol-d456c5d585018534"></a>`SYMBOL-d456c5d585018534` · 301 | `main.@group:4.stubAllGetters.@thenAnswer:6`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getGlucoseTargetHigh` vrátí 10,0 mmol/l. |
| <a id="symbol-a154b044f0612073"></a>`SYMBOL-a154b044f0612073` · 302 | `main.@group:4.stubAllGetters.@thenAnswer:7`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isAlarmHypoEnabled` vrátí `true`. |
| <a id="symbol-f2d28b453c88ff04"></a>`SYMBOL-f2d28b453c88ff04` · 303 | `main.@group:4.stubAllGetters.@thenAnswer:8`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getAlarmHypoThreshold` vrátí 3,9 mmol/l. |
| <a id="symbol-306dd148470cdb75"></a>`SYMBOL-306dd148470cdb75` · 304 | `main.@group:4.stubAllGetters.@thenAnswer:9`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isAlarmHyperEnabled` vrátí `true`. |
| <a id="symbol-680464b77221877c"></a>`SYMBOL-680464b77221877c` · 305 | `main.@group:4.stubAllGetters.@thenAnswer:10`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getAlarmHyperThreshold` vrátí 10,0 mmol/l. |
| <a id="symbol-281dfda922b85e36"></a>`SYMBOL-281dfda922b85e36` · 306 | `main.@group:4.stubAllGetters.@thenAnswer:11`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isAlarmRapidRiseEnabled` vrátí `true`. |
| <a id="symbol-ef8ea7d3752db82e"></a>`SYMBOL-ef8ea7d3752db82e` · 307 | `main.@group:4.stubAllGetters.@thenAnswer:12`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isAlarmRapidFallEnabled` vrátí `true`. |
| <a id="symbol-78fa3e5b3cc48b58"></a>`SYMBOL-78fa3e5b3cc48b58` · 308 | `main.@group:4.stubAllGetters.@thenAnswer:13`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getAlertRisingThreshold` vrátí 6,5 (jednotku test neuvádí). |
| <a id="symbol-168d30e46ed6290a"></a>`SYMBOL-168d30e46ed6290a` · 309 | `main.@group:4.stubAllGetters.@thenAnswer:14`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getAlertFallingThreshold` vrátí 4,5 (jednotku test neuvádí). |
| <a id="symbol-c47e09ee165809c1"></a>`SYMBOL-c47e09ee165809c1` · 313 | `main.@group:4.stubAllGetters.@thenAnswer:15`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isNotificationsEnabled` vrátí `true`. |
| <a id="symbol-3534f3c76fa6f6da"></a>`SYMBOL-3534f3c76fa6f6da` · 314 | `main.@group:4.stubAllGetters.@thenAnswer:16`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isPostMealCheckEnabled` vrátí `true`. |
| <a id="symbol-6075e6dae754e098"></a>`SYMBOL-6075e6dae754e098` · 315 | `main.@group:4.stubAllGetters.@thenAnswer:17`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isCrashReportingEnabled` vrátí `false`. |
| <a id="symbol-03087b894843e6d1"></a>`SYMBOL-03087b894843e6d1` · 316 | `main.@group:4.stubAllGetters.@thenAnswer:18`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isBiometricAuthEnabled` vrátí `false`. |
| <a id="symbol-83b7b7e191f65883"></a>`SYMBOL-83b7b7e191f65883` · 317 | `main.@group:4.stubAllGetters.@thenAnswer:19`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getConnectionMode` vrátí `nfc`. |
| <a id="symbol-647e0c2515d0bdcf"></a>`SYMBOL-647e0c2515d0bdcf` · 320 | `main.@group:4.stubAllGetters.@thenAnswer:20`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `isDexcomConnected` vrátí `false`. |
| <a id="symbol-5da48a325b82cced"></a>`SYMBOL-5da48a325b82cced` · 321 | `main.@group:4.stubAllGetters.@thenAnswer:21`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getDexcomRegion` vrátí `eu`. |
| <a id="symbol-a0ce0eea6297a18d"></a>`SYMBOL-a0ce0eea6297a18d` · 322 | `main.@group:4.stubAllGetters.@thenAnswer:22`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | `getPenConfigs` vrátí prázdný seznam `PenConfig`. |
| <a id="symbol-e3a4accfef30409a"></a>`SYMBOL-e3a4accfef30409a` · 324–327 | `main.@group:4.stubAllGetters.@thenAnswer:23`, odpověď `thenAnswer` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | Vrátí odpověď 200 na cestě `/api/v1/app-settings`. |
| <a id="symbol-76cfba0749dfab4b"></a>`SYMBOL-76cfba0749dfab4b` · 323 | `main.@group:4.stubAllGetters.@when:1`, stub `when` | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | Zachytí `dio.put` s libovolnou adresou a tělem. |
| <a id="symbol-e19deb17ef4e9816"></a>`SYMBOL-e19deb17ef4e9816` · 325–328 | `main.@group:4.stubAllGetters.@thenAnswer:24`, vyřazená jednotka | [helper `main.@group:4.stubAllGetters`](#symbol-0b420f28b003a08c) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `b5333f1a1`. |
| <a id="symbol-21a0428242b2fe34"></a>`SYMBOL-21a0428242b2fe34` · 347 | `main.@group:4.@test:1.@verifyNever:1`, ověření `verifyNever` | [případ 3.13 `main.@group:4.@test:1`](#symbol-f78ca419d393855e) | Ověří, že `dio.put` se nezavolal. |
| <a id="symbol-479f431583e3fa6f"></a>`SYMBOL-479f431583e3fa6f` · 363 | `main.@group:4.@test:2.@verify:1`, ověření `verify` | [případ 3.14 `main.@group:4.@test:2`](#symbol-bafc8a3f43c567a7) | Ověří právě jedno volání `dio.put` (`called(1)`). |
| <a id="symbol-3ed1fc57867a27ae"></a>`SYMBOL-3ed1fc57867a27ae` · 376 | `main.@group:4.@test:3.@verify:1`, ověření `verify` | [případ 3.15 `main.@group:4.@test:3`](#symbol-a09b31db3eb90430) | Ověří právě jedno volání `dio.put` (`called(1)`). |
| <a id="symbol-a865e3e7710567fa"></a>`SYMBOL-a865e3e7710567fa` · 388 | `main.@group:5.@test:1.@verifyNever:1`, ověření `verifyNever` | [případ 3.16 `main.@group:5.@test:1`](#symbol-b4648f1c0d9abe0a) | Ověří, že `dio.get` se po vyčištění interakcí nezavolal. |
| <a id="symbol-b80a09ad1d989b1e"></a>`SYMBOL-b80a09ad1d989b1e` · 393 | `main.@group:5.@test:2.@when:1`, stub `when` | [případ 3.17 `main.@group:5.@test:2`](#symbol-893fe96bababdd89) | Zachytí `dio.get`; stub pak vyhodí `DioException` typu `connectionError`. |
| <a id="symbol-384fad30404f3e55"></a>`SYMBOL-384fad30404f3e55` · 424 | `main.@group:5.@test:3.@when:1`, stub `when` | [případ 3.18 `main.@group:5.@test:3`](#symbol-bd0eec7f6818306f) | Zachytí `dio.get`; stub pak vyhodí `DioException` typu `connectionError`. |
| <a id="symbol-8563b6ef0852c86e"></a>`SYMBOL-8563b6ef0852c86e` · 434 | `main.@group:5.@test:3.@verifyNever:1`, ověření `verifyNever` | [případ 3.18 `main.@group:5.@test:3`](#symbol-bd0eec7f6818306f) | Ověří, že `dio.get` se po vyčištění interakcí nezavolal. |
| <a id="symbol-8a44201010e37228"></a>`SYMBOL-8a44201010e37228` · 439 | `main.@group:5.@test:4.@when:1`, stub `when` | [případ 3.19 `main.@group:5.@test:4`](#symbol-405551a1d9fe7720) | Zachytí `dio.get`; stub pak vyhodí `DioException` typu `connectionError`. |
| <a id="symbol-920b357f4ec3ca2d"></a>`SYMBOL-920b357f4ec3ca2d` · 463 | `main.@group:5.@test:4.@verifyNever:1`, ověření `verifyNever` | [případ 3.19 `main.@group:5.@test:4`](#symbol-405551a1d9fe7720) | Ověří, že `dio.get` se po vyčištění interakcí nezavolal. |
| <a id="symbol-724c4b973593409c"></a>`SYMBOL-724c4b973593409c` · 14–22 | `main.window.@generate:1`, generátor `List.generate` | [helper `main.window`](#symbol-40ad40802704c0c5) | Pro index `i` spočítá čas `now` − (`points` − 1 − `i`) × `stepMin` minut a vrátí mapu bodu. |
| <a id="symbol-de56cc7de9f05e2a"></a>`SYMBOL-de56cc7de9f05e2a` · 109 | `main.@group:2.@test:4.@expect:1`, closure v `expect` | [případ 8.6 `main.@group:2.@test:4`](#symbol-6584ca995528e570) | Zavolá `readWearableIntentsFailOpen` nad předvolbami s rozbitým JSON; aserce na něj `returnsNormally`. |
| <a id="symbol-0cd763ee30c97806"></a>`SYMBOL-0cd763ee30c97806` · 130 | `main.@group:2.@test:6.@expect:1`, closure v `expect` | [případ 8.8 `main.@group:2.@test:6`](#symbol-f32b6b892e9e1096) | Zavolá `readWearableIntentsFailOpen` nad předvolbami s číslem pod klíčem cache; aserce na něj `returnsNormally`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „vždy“, „hned“ nebo „navždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Hlavičky a komentáře o incidentech, nálezech, rozhodnutích a stavu před opravou jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347` (testy shodné s `472c9978d`). U modulů 4 a 9 se zmrazený pin liší a rozsahy části identit jsou posunuté; zmrazený rozsah je u dotčených identit uveden jen jako historie. Přiřazení všech 244 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Registrace `setUp(stubAllGetters)` v modulu 3 (ř. 332) předává odkaz na lokální funkci a vlastní identitu nemá. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubor `lib/core/services/background_cgm_service.dart`, který případy modulu 9 čtou za běhu. Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
