# Testy soukromí: přepnutí a generace účtu, provozní tep, smazání senzoru, registrace, minimum hesla, období reportu a potvrzení sdílení

**Vlastník oblasti:** vývoj / testy úklidu nastavení a trezoru při přepnutí účtu, generace účtu, automatického přihlášení a ochrany staženého nastavení před cizím účtem, provozního tepu bez desetinných hodnot, smazání senzoru během zálohy, registrace a předvyplnění e-mailu, minimální délky hesla, období reportu a verze aplikace u potvrzení sdílení.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `t1a_registrace_2026_09_29_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/services/monitor_heartbeat_reporter_test.dart` | `a65515a2211486b82e4d20b2b1013f18fe4cc1c59adb5cc13201c4193716c531` | 225 |
| `mobile/test/core/services/senzor_smazani_soubeh_2026_09_28_test.dart` | `aabe9357fa9bfaf5285d1a68c85022fa06d1563e887ae70d6beb434f5720ec34` | 134 |
| `mobile/test/core/services/ucet_b_nedostane_prahy_uctu_a_test.dart` | `5efb7bd31dcb4b2da8b72de905b070b4dc7e380384bd419e1fa7c1c05ec45dfb` | 367 |
| `mobile/test/core/services/ucet_generace_2026_09_25_test.dart` | `79125ff2de7f02b83334b32c152ca6380749e6915b07164ab2d0453bdc117e71` | 507 |
| `mobile/test/export_obdobi_ze_serveru_2026_10_02_test.dart` | `a818bda991152a15ea3bf90e8b270fc159ae545e7355b77b10f34c9f33167646` | 96 |
| `mobile/test/presentation/auth/heslo_minimum_sedi_se_serverem_test.dart` | `2344bb76a1efee48b6c890c4679a4ca748f5e66e4407f75c150027e3fbb90cb1` | 141 |
| `mobile/test/presentation/auth/t1a_registrace_2026_09_29_test.dart` | `8092b11143b09102e4de120aadf85f1bb8786e768e0a10d5c732df3c3c32ea1f` | 230 |
| `mobile/test/presentation/export/kdo_potvrdil_sdileni_2026_09_23_test.dart` | `34c918a83afec7f71987b9ea77c1fa0b855b7c2bd202230ed8b6266adbf60626` | 107 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Úklid při přepnutí účtu](../mobile/uklid-uctu.md) · [Obnova nastavení](../mobile/obnova-nastaveni.md) · [Přihlášení v mobilu](../mobile/prihlaseni.md) · [Účet a generace](../mobile/ucet-scope.md) · [Provozní tep](../mobile/monitor-heartbeat-reporter.md) · [Senzorové relace](../mobile/senzorove-relace-sluzba.md) · [Exportní obrazovka](../mobile/export-obrazovka.md) · [Registrace](../mobile/registrace-a-reset.md) · [Přihlašovací obrazovka](../mobile/prihlaseni-obrazovka.md) · [Nepoužívané zdroje v reportu](../mobile/report-nepouzivane-zdroje.md)

Osm mobilních testových modulů hlídá úklid nastavení a trezoru po přepnutí účtu, generaci účtu a automatické přihlášení, stažení nastavení, které nesmí projít do jiného účtu, provozní tep bez desetinných hodnot s brzdou odesílání, pořadí smazání senzoru za běžící zálohou, registraci se zvacím kódem a předvyplněním e-mailu, minimální délku hesla proti serverovému souboru, období reportu ze serveru a verzi aplikace u potvrzení sdílení. Dávka je zařadila do domény soukromí. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o soukromí

Žádný z testů nedokládá ochranu soukromí obecně. S ochranou údajů souvisí jen několik konkrétních asercí, většinou nad atrapami nebo nad textem zdrojových souborů:

- [Modul 1, případ 1.1](#symbol-ebe997eb9fa1eb00): payload provozního tepu sestavený ze syntetického snímku neobsahuje žádnou hodnotu typu `double`; celá čísla ani texty aserce nehlídá.
- [Modul 1, případ 1.2](#symbol-b05f4506b278383e): klíče payloadu jsou podmnožinou pevného seznamu povolených, žádný klíč neobsahuje `threshold` a přepínač dolního alarmu je `bool`.
- [Modul 2, případ 2.1](#symbol-85a37ecbe865bc8c): senzor smazaný během blokované zálohy dostane `DELETE` až po `PUT` a v atrapě serveru nezůstane jako živý (atrapa API).
- [Modul 3, případ 3.1](#symbol-5eb8f8a349d3e45b): po skutečném úklidu přepnutí účtu nezůstanou v mockovaných předvolbách prahy alarmu ani brána stáří předchozího účtu; případy 3.2 a 3.3 totéž pro klíče předchozí hodnoty a časové brány alarmu a pro rozhodnutí o monitoringu.
- [Modul 3, případ 3.4](#symbol-8213f17046959b38): biometrický e-mail a heslo předchozího účtu v trezoru po úklidu nejsou; případ 3.5 totéž pro ostatní klíče trezoru z výčtu testu (trezor v paměti).
- [Modul 3, případ 3.10](#symbol-5c4a3edebcd752c6): hodnota každé konstanty `PrefKeys`, kterou zachytí vzor testu, je zařazená mezi osobní klíče, klíče zařízení nebo známé výjimky; jde o textovou kontrolu zdroje.
- [Modul 4, případ 4.6](#symbol-45fac7356be98672): pozdní odmítnutí obnovy po ručním přihlášení nesmaže přihlášení ani cookie a nový token se uloží; případ 4.7: pozdní úspěch obnovy neuloží starý token (atrapy API a úložiště).
- [Modul 4, případ 4.12](#symbol-711d7041753fc5e9): nastavení stažené pro účet 1 se po přepnutí na účet 2 nezapíše a další stažení zapíše hodnoty účtu 2 (atrapa `Dio`); případ 4.14: chyba takového stažení nezapíše značku chyby.
- [Modul 4, případ 4.16](#symbol-547390618a17213d): značka úspěšného stažení uložená pro účet 1 neplatí pro aktivní účet 2.
- [Modul 6, případ 6.2](#symbol-edb8c3151063c44d): žádná kontrola minimální délky hesla v přihlašovacích obrazovkách, kterou zachytí vzor testu, nepovolí kratší heslo než minimum ze serverového souboru (textová kontrola zdroje).
- [Modul 7, případ 7.1](#symbol-e75782b62c72d9d2): při chybě 422 kvůli zvacímu kódu se na stránce registrace neukáže syrový typ chyby, anglická zpráva ani začátek vloženého textu.
- [Modul 7, případ 7.6](#symbol-c551f2fe4033f6cb): předvyplněný e-mail se po převzetí přihlašovací stránkou ze schránky vyprázdní.
- [Modul 8, případ 8.2](#symbol-ef1c506df64bc7d0): neznámá verze aplikace se do těla potvrzení sdílení nepřidá jako náhradní hodnota a potvrzení zůstane; případ 8.1: známá verze se přidá.

Modul období reportu ověřuje jen text dialogu a fail-open dotaz na server, skupina časů v modulu provozního tepu převod času na UTC a skupina brzd šetrnost odesílání; soukromí neověřují a patří sem zařazením dávky. Testovací tokeny, hesla, e-maily atrap, zvací kódy, UID senzoru a identifikátory zařízení se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 230 evidovaných identit: 67 terminálních test cases, 35 vlastních pomocných definic (atrapy a třídy na oko s členy, helpery, lokální funkce registrací a případů), 32 registračních kořenů (osm mobilních `main`, jejich skupiny, `setUp` a `tearDown`) a 96 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, čas v minutách, milisekundách, hodinách nebo dnech podle testu. Prahy alarmu se v modulech přepnutí a generace účtu jen ukládají, mažou nebo stahují; nevyhodnocují se. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md) — payload provozního tepu a převod jeho času na UTC (modul 1, případy 1–5).
- [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md) — brzda odesílání tepu a otisk stavu (modul 1, případy 6–11).
- [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision) — tělo požadavku generování reportu s potvrzením sdílení (modul 8, případy 1–4).

Ostatní případy (úklid při přepnutí účtu, generace účtu a automatické přihlášení, stažení nastavení, smazání senzoru, období reportu, minimum hesla, registrace a textové kontroly zdroje) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `monitor_heartbeat_reporter_test.dart`

**Zdroj:** `mobile/test/core/services/monitor_heartbeat_reporter_test.dart`

Případy volají statické funkce [`MonitorHeartbeatReporter`](../mobile/monitor-heartbeat-reporter.md#symbol-71f96f0f8478e166) nad snímkem z helperu [`_snapshot`](#symbol-d71c10f5ad77feab) nebo nad prázdným `MonitorHeartbeatSnapshot`: sestavení payloadu provozního tepu (`buildPayload`), převod času na UTC (`isoUtc`), brzdu odesílání (`shouldSend`) a otisk stavu (`fingerprint`). Nic se neodesílá a nečtou se předvolby ani síť. Doc komentář souboru (ř. 1–11) jmenuje hlídané vlastnosti tepu: bez zdravotních dat, šetrnost k baterii a časy v UTC; co skutečně požadují aserce, uvádějí případy.

### Dohledatelné test cases

<a id="symbol-ebe997eb9fa1eb00"></a>
#### 1.1 V payloadu z plného snímku není žádná hodnota typu `double`

**ID:** `SYMBOL-ebe997eb9fa1eb00` · **Volání `test`:** ř. 67 · **Callback:** `67–81` · **Skupina:** [`main.@group:1`](#symbol-24abeff5a3b2040a) · **Původní název:** `v payloadu není jediné desetinné číslo`

**Příprava:** Snímek z [`_snapshot`](#symbol-d71c10f5ad77feab) s výchozími hodnotami, syntetický identifikátor zařízení (neopisuje se) a `now` 31. 8. 2026 2:00 UTC.

**Požadovaný assert contract:** Průchod [`_walk`](#symbol-07fce3f386d3e7be) přes mapy a seznamy payloadu z [`MonitorHeartbeatReporter.buildPayload`](../mobile/monitor-heartbeat-reporter.md#symbol-64f865a3ed8c11ac) nenajde žádnou hodnotu typu `double`; seznam cest k takovým hodnotám je prázdný.

**Meze:** Kontroluje se jen typ hodnot payloadu sestaveného z tohoto snímku. Komentář případu uvádí, že glykémie, sacharidy a dávky jsou v aplikaci `double`; to je tvrzení autora testu. Zdravotní údaj jako celé číslo nebo text by aserce nezachytila. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-b05f4506b278383e"></a>
#### 1.2 Klíče payloadu patří do pevného seznamu povolených a žádný neobsahuje `threshold`

**ID:** `SYMBOL-b05f4506b278383e` · **Volání `test`:** ř. 83 · **Callback:** `83–107` · **Skupina:** [`main.@group:1`](#symbol-24abeff5a3b2040a) · **Původní název:** `payload je uzavřený allowlist (žádné prahy v mmol/L)`

**Příprava:** Snímek z [`_snapshot`](#symbol-d71c10f5ad77feab), syntetický identifikátor zařízení, bez `now`. Množina `allowed` má 31 klíčů.

**Požadovaný assert contract:** Rozdíl množiny klíčů payloadu a `allowed` je prázdný, hodnota `alarm_low_enabled` je `bool` a žádný klíč neobsahuje podřetězec `threshold`.

**Meze:** Aserce připouští i podmnožinu povolených klíčů; přítomnost konkrétního klíče kromě `alarm_low_enabled` nevyžaduje. Název „žádné prahy v mmol/L“ dokládá jen chybějící klíč s `threshold` a typ `bool` u dolního alarmu. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-9fe94d65c47913d7"></a>
#### 1.3 Z prázdného snímku vznikne payload jen s `device_id` a `sent_at`

**ID:** `SYMBOL-9fe94d65c47913d7` · **Volání `test`:** ř. 109 · **Callback:** `109–117` · **Skupina:** [`main.@group:1`](#symbol-24abeff5a3b2040a) · **Původní název:** `nulová pole se vynechávají, nefabrikují se`

**Příprava:** Konstantní `MonitorHeartbeatSnapshot()` bez hodnot a syntetický identifikátor zařízení.

**Požadovaný assert contract:** Množina klíčů payloadu je přesně `{device_id, sent_at}`.

**Meze:** Hodnoty těchto klíčů se nekontrolují. Komentář, že „nevím“ se posílá jako chybějící pole, ne jako `false`, je záměr autora; pole s hodnotou `false` tento případ nezkouší. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-da1360b9038fe993"></a>
#### 1.4 Čas převedený `isoUtc` končí jediným `Z` a parsuje se jako UTC

**ID:** `SYMBOL-da1360b9038fe993` · **Volání `test`:** ř. 121 · **Callback:** `121–128` · **Skupina:** [`main.@group:2`](#symbol-598c4d0d25fd6b1a) · **Původní název:** `vždy UTC se Z (naivní razítko server odmítne)`

**Příprava:** Čas 31. 8. 2026 2:00 v UTC předaný [`MonitorHeartbeatReporter.isoUtc`](../mobile/monitor-heartbeat-reporter.md#symbol-1f271d5903ec7ed0).

**Požadovaný assert contract:** Výsledek končí `Z`, rozdělení podle `Z` dá 2 části (znak je v textu jednou) a `DateTime.parse` výsledku má `isUtc` rovné `true`.

**Meze:** Že server naivní razítko odmítne, uvádí jen název; server se nevolá. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-f70d149ae8187f13"></a>
#### 1.5 Lokální čas se převede na UTC beze změny okamžiku

**ID:** `SYMBOL-f70d149ae8187f13` · **Volání `test`:** ř. 130 · **Callback:** `130–134` · **Skupina:** [`main.@group:2`](#symbol-598c4d0d25fd6b1a) · **Původní název:** `lokální čas se převede, ne odsekne`

**Příprava:** Lokální `DateTime` 31. 8. 2026 4:00.

**Požadovaný assert contract:** Po `isoUtc` a zpětném `DateTime.parse(...).toLocal()` vyjde stejný okamžik jako vstup.

**Meze:** Výsledek závisí na časové zóně prostředí běhu, kterou test nenastavuje; v prostředí s UTC je převod triviální. Vazba: [CALC-MONITOR-HEARTBEAT-PAYLOAD](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-210855c181cb726c"></a>
#### 1.6 První tep se odešle vždy

**ID:** `SYMBOL-210855c181cb726c` · **Volání `test`:** ř. 142 · **Callback:** `142–152` · **Skupina:** [`main.@group:3`](#symbol-8dd4d91f4bc459fc) · **Původní název:** `první tep odejde vždycky`

**Příprava:** Čas `t0`, bez času posledního odeslání a bez posledního otisku, aktuální otisk `fingerprintA`.

**Požadovaný assert contract:** [`MonitorHeartbeatReporter.shouldSend`](../mobile/monitor-heartbeat-reporter.md#symbol-172b60438743d89c) vrátí `true`.

**Meze:** Interval se nezadává; použije se výchozí hodnota funkce, kterou test nečte. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-f40d1e55a3b953bd"></a>
#### 1.7 Při stejném otisku se tep odešle až po plném intervalu

**ID:** `SYMBOL-f40d1e55a3b953bd` · **Volání `test`:** ř. 154 · **Callback:** `154–164` · **Skupina:** [`main.@group:3`](#symbol-8dd4d91f4bc459fc) · **Původní název:** `stabilní stav mlčí až do plného intervalu`

**Příprava:** Lokální funkce [`main.@group:3.@test:2.at`](#symbol-269d2b3d545f063c) volá `shouldSend` s posledním odesláním v `t0` a se shodným posledním i aktuálním otiskem `fingerprintA`.

**Požadovaný assert contract:** Po 5 a 25 minutách vrátí `false`, po 30 minutách `true`.

**Meze:** Hranice se zkoušejí jen v těchto bodech. Komentář ř. 163 spojuje 30 minut s `defaultIntervalSeconds`; hodnotu konstanty test nečte. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-da7f2746c5821fcd"></a>
#### 1.8 Změna otisku prorazí interval, nejdříve po 5 minutách

**ID:** `SYMBOL-da7f2746c5821fcd` · **Volání `test`:** ř. 166 · **Callback:** `166–175` · **Skupina:** [`main.@group:3`](#symbol-8dd4d91f4bc459fc) · **Původní název:** `ZMĚNA stavu prorazí interval, ale ne častěji než po 5 minutách`

**Příprava:** Lokální funkce [`main.@group:3.@test:3.at`](#symbol-347a61abd609208b) s posledním odesláním v `t0`, posledním otiskem `fingerprintA` a aktuálním `fingerprintB`.

**Požadovaný assert contract:** Po 1 minutě vrátí `false`, po 5 minutách `true`.

**Meze:** Mezi 1 a 5 minutami se nezkouší. Komentář o odebraném oprávnění je záměr autora testu. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-b8d75a67da51a556"></a>
#### 1.9 Otisk se změní při odebraném oprávnění k oznámením, vypnutém monitoringu a vyplněném čase spuštění pojistky

**ID:** `SYMBOL-b8d75a67da51a556` · **Volání `test`:** ř. 177 · **Callback:** `177–193` · **Skupina:** [`main.@group:3`](#symbol-8dd4d91f4bc459fc) · **Původní název:** `otisk se mění na věcech, které rozhodují o alarmu`

**Příprava:** Otisk zdravého snímku z [`_snapshot`](#symbol-d71c10f5ad77feab) slouží jako srovnání.

**Požadovaný assert contract:** Otisk z [`MonitorHeartbeatReporter.fingerprint`](../mobile/monitor-heartbeat-reporter.md#symbol-42d2efdc7b866c96) pro snímek s `permNotifications: false`, pro snímek s `monitoringEnabled: false` a pro snímek s `watchdogLastFiredAt` 31. 8. 2026 1:00 UTC se od zdravého liší.

**Meze:** Ostatní pole snímku se na otisk nezkoušejí; „rozhodují o alarmu“ je jen v názvu. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-3a7e550967e06853"></a>
#### 1.10 Posun času cyklu a měření otisk nezmění

**ID:** `SYMBOL-3a7e550967e06853` · **Volání `test`:** ř. 195 · **Callback:** `195–211` · **Skupina:** [`main.@group:3`](#symbol-8dd4d91f4bc459fc) · **Původní název:** `otisk se NEmění při každém cyklu (jinak by brzda nefungovala)`

**Příprava:** Snímek `base` s `monitoringEnabled: true` a prázdným `lastCycleFgsAt`; snímek `moved` se stejným příznakem, časem cyklu 2:05 a časem měření 2:04 (31. 8. 2026, UTC).

**Požadovaný assert contract:** Otisk `moved` se rovná otisku `base`.

**Meze:** Zkoušejí se jen pole `lastCycleFgsAt` a `lastReadingMeasuredAt`; ostatní časy snímku ne. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-418a73184529a390"></a>
#### 1.11 Hodiny přestavené dozadu tep neumlčí

**ID:** `SYMBOL-418a73184529a390` · **Volání `test`:** ř. 213 · **Callback:** `213–223` · **Skupina:** [`main.@group:3`](#symbol-8dd4d91f4bc459fc) · **Původní název:** `přestavené hodiny dozadu tep neumlčí navždy`

**Příprava:** `nowMs` je hodinu před `t0`, poslední odeslání v `t0`, poslední i aktuální otisk `fingerprintA`.

**Požadovaný assert contract:** `shouldSend` vrátí `true`.

**Meze:** „Navždy“ je jen v názvu; zkouší se jediný bod. Vazba: [CALC-MONITOR-HEARTBEAT-SCHEDULE](../../technika/monitor-heartbeat-reporter.md).

### Vlastní pomocné definice a registrace

<a id="symbol-d71c10f5ad77feab"></a>
#### `_snapshot`

**ID:** `SYMBOL-d71c10f5ad77feab` · **Umístění:** `17–49` · **Role:** pomocná definice

Sestaví [`MonitorHeartbeatSnapshot`](../mobile/monitor-heartbeat-reporter.md#symbol-076efb2bbc3c477b) se syntetickými provozními údaji: verze aplikace, Android SDK 36, monitoring a služba v popředí běží, časy cyklů, měření a odeslání 31. 8. 2026 v UTC, zdroj `dexcom_g7`, nulový počet selhání a spuštění pojistky, oprávnění a přepínače alarmů zapnuté. Volitelně přepíše `monitoringEnabled` a `permNotifications` (výchozí `true`), `lastErrorCode` a `watchdogLastFiredAt` (výchozí `null`). Žádný předaný argument nemá typ `double`. Podle výskytu jména ve zdroji ho používají 3 z 11 případů modulu (č. 1.1, 1.2, 1.9).

<a id="symbol-07fce3f386d3e7be"></a>
#### `_walk`

**ID:** `SYMBOL-07fce3f386d3e7be` · **Umístění:** `51–63` · **Role:** pomocná definice

Generátor (`sync*`) projde hodnotu do hloubky: u mapy rekurzivně přes položky s cestou `$path.klíč`, u seznamu přes indexy, jinou hodnotu vydá jako záznam `MapEntry` cesta → hodnota. Výchozí cesta je `$`. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 1.1).

<a id="symbol-df09204d2cbc21ec"></a>
#### `main`

**ID:** `SYMBOL-df09204d2cbc21ec` · **Umístění:** `65–225` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-24abeff5a3b2040a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-24abeff5a3b2040a` · **Volání:** ř. 66 · **Umístění:** `66–118` · **Role:** registrační kořen

Skupina `⛔ tep neobsahuje zdravotní data` registruje 3 případy (č. 1.1, 1.2, 1.3).

<a id="symbol-598c4d0d25fd6b1a"></a>
#### `main.@group:2`

**ID:** `SYMBOL-598c4d0d25fd6b1a` · **Volání:** ř. 120 · **Umístění:** `120–135` · **Role:** registrační kořen

Skupina `časy` registruje 2 případy (č. 1.4, 1.5).

<a id="symbol-8dd4d91f4bc459fc"></a>
#### `main.@group:3`

**ID:** `SYMBOL-8dd4d91f4bc459fc` · **Volání:** ř. 137 · **Umístění:** `137–224` · **Role:** registrační kořen

Skupina `⛔ brzdy proti žrádlu baterie` registruje 6 případů (č. 1.6, 1.7, 1.8, 1.9, 1.10, 1.11). Deklaruje konstanty `fingerprintA`, `fingerprintB` a `t0` (milisekundy od epochy) pro případy brzdy.

<a id="symbol-269d2b3d545f063c"></a>
#### `main.@group:3.@test:2.at`

**ID:** `SYMBOL-269d2b3d545f063c` · **Umístění:** `155–160` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:3.@test:2`](#symbol-f40d1e55a3b953bd)

Lokální funkce případu 1.7: volá `shouldSend` s `nowMs` = `t0` + zadaný počet minut, posledním odesláním v `t0` a shodným posledním i aktuálním otiskem `fingerprintA`. Volá se na ř. 161–163.

<a id="symbol-347a61abd609208b"></a>
#### `main.@group:3.@test:3.at`

**ID:** `SYMBOL-347a61abd609208b` · **Umístění:** `167–172` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:3.@test:3`](#symbol-da7f2746c5821fcd)

Lokální funkce případu 1.8: volá `shouldSend` s `nowMs` = `t0` + zadaný počet minut, posledním odesláním v `t0`, posledním otiskem `fingerprintA` a aktuálním `fingerprintB`. Volá se na ř. 173–174.

## Modul 2: `senzor_smazani_soubeh_2026_09_28_test.dart`

**Zdroj:** `mobile/test/core/services/senzor_smazani_soubeh_2026_09_28_test.dart`

Případy ověřují [`SensorSessionService`](../mobile/senzorove-relace-sluzba.md#symbol-9e525ab17a57b588) s atrapou API [`_MockSensorApi`](#symbol-f45de3e5e40b498e) (`mocktail`) a mockovanými předvolbami. Atrapa modeluje server: `putAll` drží odpověď, dokud se nedokončí `Completer` `pustitPut`, pak označí odeslané relace jako živé a zapíše `PUT` do pořadí; `delete` označí relaci jako smazanou a zapíše `DELETE`. Doc komentář souboru (ř. 1–16) popisuje dřívější souběh smazání se zálohou a opravu jednou sériovou frontou; je to historická poznámka a tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-85a37ecbe865bc8c"></a>
#### 2.1 Senzor smazaný během běžící zálohy: `DELETE` odejde až po `PUT` a na atrapě serveru nezůstane živý

**ID:** `SYMBOL-85a37ecbe865bc8c` · **Volání `test`:** ř. 75 · **Callback:** `77–99` · **Původní název:** `⭐ senzor přidaný omylem a hned smazaný ⇒ DELETE až PO záloze, na serveru NEžije`

**Příprava:** [`SensorSessionService.addSensor`](../mobile/senzorove-relace-sluzba.md#symbol-34cd805e47d7e12a) (začátek před hodinou, 15 dní, typ `libre3`) spustí zálohu; případ počká, až atrapa `putAll` přijme volání (`putOdeslan`). Pak [`SensorSessionService.deleteSession`](../mobile/senzorove-relace-sluzba.md#symbol-2cd715b3d9d7ac64) a [`_dobehnout`](#symbol-482f4002eae43f91).

**Požadovaný assert contract:** Před uvolněním `PUT` je seznam pořadí prázdný. Po `pustitPut.complete()` a [`_dobehnout`](#symbol-482f4002eae43f91) je pořadí přesně `PUT`, `DELETE`, žádná relace atrapy serveru není živá a [`SensorSessionService.cekajiciSmazani`](../mobile/senzorove-relace-sluzba.md#symbol-33f87677a71d7a57) i `getAll()` vrátí prázdný seznam.

**Meze:** Pořadí se pozoruje jen na atrapě API, ne na skutečném serveru; čekání ve frontě dokládá jen to, že během blokovaného `PUT` neproběhne `DELETE`. Komentáře „Dnes: …“ (ř. 87–88, 94) popisují stav před opravou. Vazba: případ ověřuje pořadí volání API při smazání senzoru; nejde o výpočet.

<a id="symbol-1864af190019c345"></a>
#### 2.2 Bez běžící zálohy odejde smazání po dopumpování jako jediný `DELETE`

**ID:** `SYMBOL-1864af190019c345` · **Volání `test`:** ř. 101 · **Callback:** `101–115` · **Původní název:** `regrese: smazání bez běžící zálohy odejde hned (1× DELETE)`

**Příprava:** `pustitPut` je dokončený předem, takže atrapa `PUT` neblokuje; `addSensor` (začátek před hodinou, 15 dní, bez typu) a [`_dobehnout`](#symbol-482f4002eae43f91).

**Požadovaný assert contract:** Po přidání je pořadí `PUT`; po `deleteSession` a [`_dobehnout`](#symbol-482f4002eae43f91) je pořadí `PUT`, `DELETE` a `cekajiciSmazani()` je prázdné.

**Meze:** „Hned“ z názvu znamená po dopumpování odložených prací; čas se neměří. Vazba: případ ověřuje pořadí volání API při smazání senzoru; nejde o výpočet.

<a id="symbol-151a463d9b989904"></a>
#### 2.3 `push` během běžící zálohy nezablokuje a doběhne po ní bez dalšího `PUT`

**ID:** `SYMBOL-151a463d9b989904` · **Volání `test`:** ř. 117 · **Callback:** `117–133` · **Původní název:** `⛔ bez zablokování: push během běžící zálohy doběhne po ní`

**Příprava:** `addSensor` spustí zálohu; případ počká na `putOdeslan` a spustí [`SensorSessionService.push`](../mobile/senzorove-relace-sluzba.md#symbol-5bc44d131b8725d3) bez čekání (`unawaited`), dokončení zapíše do příznaku `hotovo`.

**Požadovaný assert contract:** Po [`_dobehnout`](#symbol-482f4002eae43f91) je `hotovo` `false`; po uvolnění `PUT` a dalším [`_dobehnout`](#symbol-482f4002eae43f91) je `hotovo` `true` a pořadí volání je jen `PUT`.

**Meze:** Důvod „push volá flush bez druhého zamčení“ (ř. 131) je tvrzení autora testu o produkčním kódu (viz přijatá reference [`SensorSessionService._serialne`](../mobile/senzorove-relace-sluzba.md#symbol-47acc3baac83ca20)); test dokládá jen to, že `push` doběhne a další volání `putAll` nevznikne. Vazba: případ ověřuje pořadí volání API při smazání senzoru; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-f45de3e5e40b498e"></a>
#### `_MockSensorApi`

**ID:** `SYMBOL-f45de3e5e40b498e` · **Umístění:** `28` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `SensorSessionsApiClient`. Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-91b0497a0df21f6d), [`main.@setUp:1`](#symbol-fa1b467d12e3c5cb).

<a id="symbol-482f4002eae43f91"></a>
#### `_dobehnout`

**ID:** `SYMBOL-482f4002eae43f91` · **Umístění:** `30–35` · **Role:** pomocná definice

Doc komentář na ř. 30, deklarace na ř. 31: asynchronně 20× počká na `Future.delayed(Duration.zero)`, aby doběhly odložené práce (fronta, předvolby, atrapy). Nic nevrací. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-91b0497a0df21f6d"></a>
#### `main`

**ID:** `SYMBOL-91b0497a0df21f6d` · **Umístění:** `37–134` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje atrapu, službu, mapu atrapy serveru (id → živá), seznam pořadí volání a `Completer` `pustitPut` a `putOdeslan`. Lokální `void main()` registruje `setUp` a 3 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-fa1b467d12e3c5cb"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-fa1b467d12e3c5cb` · **Volání:** ř. 48 · **Umístění:** `48–73` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby, založí atrapu, prázdnou mapu serveru a seznam pořadí, nové `Completer` a stuby `putAll` a `delete`; nakonec založí `SensorSessionService` nad atrapou.

## Modul 3: `ucet_b_nedostane_prahy_uctu_a_test.dart`

**Zdroj:** `mobile/test/core/services/ucet_b_nedostane_prahy_uctu_a_test.dart`

Případy volají skutečný [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) nad mockovanými předvolbami „telefonu účtu A“ z [`_prefsUctuA`](#symbol-481d11f6fe084ebb) a nad trezorem v paměti [`_TrezorVPameti`](#symbol-8515f4ad3697dc3a) naplněným z [`_trezorUctuA`](#symbol-44e6399c4e3774ea); stav synchronizace nastavení čtou přes [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e). Skupina [`main.@group:5`](#symbol-65e835e119ba721b) navíc porovnává seznamy úklidu s hodnotami konstant `PrefKeys`, které [`_vsechnyPrefKeys`](#symbol-8e6cd9be6110bd68) čte jako text s relativní cestou `lib/…`, tedy z pracovního adresáře `mobile`. Hlavička souboru (ř. 1–31) popisuje nález AUD-02 a pravidla, která test zamyká; výslovně uvádí, že nespouští `checkGlucoseAlarm()` ani nativní službu.

### Dohledatelné test cases

<a id="symbol-5eb8f8a349d3e45b"></a>
#### 3.1 Prahy hypo a hyper, legacy práh a brána stáří účtu A po přepnutí zmizí

**ID:** `SYMBOL-5eb8f8a349d3e45b` · **Volání `test`:** ř. 131 · **Callback:** `132–155` · **Skupina:** [`main.@group:1`](#symbol-12a3ca82262279da) · **Původní název:** `🔴🔴 hypo práh účtu A je PRYČ ⇒ platí výchozí, ⛔ ne cizí`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d) nad předvolbami z [`_prefsUctuA`](#symbol-481d11f6fe084ebb).

**Požadovaný assert contract:** `notifLowThreshold`, `notifHighThreshold` a `legacyBgcgmLowThreshold` čtené jako `double` a `notifSignalLossMinutes` čtené jako `int` jsou `null`.

**Meze:** Ověřuje se stav předvoleb, ne vyhodnocení alarmu; „platí výchozí“ uvádí jen název. Důvody asercí o `checkGlucoseAlarm()` (například 4,6 mmol/L účtu A) jsou tvrzení autora testu. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-3679667f6b7c7f5d"></a>
#### 3.2 Klíče předchozí hodnoty a časové brány alarmu účtu A po přepnutí zmizí

**ID:** `SYMBOL-3679667f6b7c7f5d` · **Volání `test`:** ř. 157 · **Callback:** `158–173` · **Skupina:** [`main.@group:1`](#symbol-12a3ca82262279da) · **Původní název:** `🔴🔴 naměřená data účtu A (základna + časová brána) jsou PRYČ`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d).

**Požadovaný assert contract:** Žádný klíč předvoleb nezačíná předponou `cgmAlarmPrevValuePrefix` ani `cgmAlarmGateTsPrefix`.

**Meze:** Kontroluje se jen předpona klíčů. Že takové klíče před úklidem existovaly, dokládá případ 3.12, a to jen pro předponu předchozí hodnoty. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-7382a5c6dec39601"></a>
#### 3.3 Rozhodnutí účtu A o monitoringu se nepřenese

**ID:** `SYMBOL-7382a5c6dec39601` · **Volání `test`:** ř. 175 · **Callback:** `175–192` · **Skupina:** [`main.@group:1`](#symbol-12a3ca82262279da) · **Původní název:** `⭐ rozhodnutí účtu A o monitoringu se ⛔ nedědí`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d).

**Požadovaný assert contract:** `BackgroundCgmService.prefKeyEnabled` i `prefKeyReenableAfterLogin` čtené jako `bool` jsou `null`.

**Meze:** Že `enableByDefaultIfUndecided()` pak monitoring zapne, uvádí jen důvod aserce; funkce se nevolá. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-8213f17046959b38"></a>
#### 3.4 Biometrické přihlašovací údaje účtu A v trezoru zmizí

**ID:** `SYMBOL-8213f17046959b38` · **Volání `test`:** ř. 196 · **Callback:** `196–206` · **Skupina:** [`main.@group:2`](#symbol-8384eb54a5e3c4de) · **Původní název:** `🔴 biometrické přihlášení účtu A je PRYČ`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d) s trezorem z [`_trezorUctuA`](#symbol-44e6399c4e3774ea).

**Požadovaný assert contract:** Klíče `biometric_email` a `biometric_password` v trezoru po úklidu nejsou.

**Meze:** Trezor je mapa v paměti; skutečné zabezpečené úložiště se nevolá. Tvrzení o dřívějším chybějícím volajícím `clearBiometricCredentials()` je historické. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-3118cecf1b104b7d"></a>
#### 3.5 Po přepnutí nezůstane v trezoru žádný klíč z výčtu účtu A

**ID:** `SYMBOL-3118cecf1b104b7d` · **Volání `test`:** ř. 208 · **Callback:** `208–218` · **Skupina:** [`main.@group:2`](#symbol-8384eb54a5e3c4de) · **Původní název:** `⭐ prahy, průvodce, senzor, pero i integrace jsou pryč`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d).

**Požadovaný assert contract:** Pro žádný klíč z [`_trezorUctuA`](#symbol-44e6399c4e3774ea) nezůstane v trezoru hodnota.

**Meze:** Klíče mimo tento výčet se nekontrolují; „prahy, průvodce, senzor, pero i integrace“ z názvu jsou právě klíče výčtu. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-481cd94d4dc6a288"></a>
#### 3.6 Značky zařízení přepnutí účtu přežijí

**ID:** `SYMBOL-481cd94d4dc6a288` · **Volání `test`:** ř. 222 · **Callback:** `223–239` · **Skupina:** [`main.@group:3`](#symbol-c8620a840a72c0e1) · **Původní název:** `🔴 značky ZAŘÍZENÍ přežijí (jinak zahodíme paměť o poruchách)`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d).

**Požadovaný assert contract:** `dbKeyCreatedAt` a `secureStorageResetAt` (`int`), `dbQuarantinePath` (`String`) a `thresholdsMigratedV1` (`bool`) nejsou `null`.

**Meze:** Hodnoty se neporovnávají s původními; ověřuje se jen přítomnost. Důvody (AUD-04, migrace prahů) jsou tvrzení autora testu. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-af2250bf7be2334a"></a>
#### 3.7 Značky posledního úspěšného stažení a lokální změny nastavení se vynulují

**ID:** `SYMBOL-af2250bf7be2334a` · **Volání `test`:** ř. 243 · **Callback:** `243–259` · **Skupina:** [`main.@group:4`](#symbol-30137469d98b4f51) · **Původní název:** `🪤 blokátory stažení jsou vynulované`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d).

**Požadovaný assert contract:** `AppSettingsSyncService.prefLastOkAtMs` a `prefLocalChangeAtMs` čtené jako `int` jsou `null`.

**Meze:** Že se pak nastavení účtu B opravdu stáhne, se nezkouší; [`AppSettingsSyncService.pullIfNeverRestored`](../mobile/obnova-nastaveni.md#symbol-ac8e2ac003f587b8) se nevolá. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-66d248620a6fe6e0"></a>
#### 3.8 Po přepnutí stav hlásí mezičas po přepnutí a možné výchozí prahy

**ID:** `SYMBOL-66d248620a6fe6e0` · **Volání `test`:** ř. 261 · **Callback:** `261–276` · **Skupina:** [`main.@group:4`](#symbol-30137469d98b4f51) · **Původní název:** `🔴🔴 push je ZAKÁZANÝ, dokud nastavení účtu B nedorazí`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d), pak [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e).

**Požadovaný assert contract:** `poPrepnutiUctu` a [`AppSettingsRestoreStatus.thresholdsMayBeDefaults`](../mobile/obnova-nastaveni.md#symbol-6b85499e84daf3c1) jsou `true`.

**Meze:** Že je push zakázaný, uvádí název a důvod aserce; `push` se nevolá. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-6a287a2ff260d2dd"></a>
#### 3.9 Po zápisu značky úspěšného stažení a odstranění příznaku přepnutí mezičas skončí

**ID:** `SYMBOL-6a287a2ff260d2dd` · **Volání `test`:** ř. 278 · **Callback:** `279–295` · **Skupina:** [`main.@group:4`](#symbol-30137469d98b4f51) · **Původní název:** `✅ po ÚSPĚŠNÉM stažení mezičas končí — banner zhasne, push se pustí`

**Příprava:** [`main.prepni`](#symbol-77b8a5806952087d); případ pak sám zapíše `prefLastOkAtMs` s aktuálním časem a odstraní `accountSwitchedAt` (komentář: simulace [`AppSettingsSyncService._markOk`](../mobile/obnova-nastaveni.md#symbol-27fbbd8952ab1664)).

**Požadovaný assert contract:** Nově načtený stav má [`AppSettingsRestoreStatus.isKnownGood`](../mobile/obnova-nastaveni.md#symbol-3a69eda6bf49a9e7) rovné `true` a `thresholdsMayBeDefaults` rovné `false`.

**Meze:** Skutečné stažení ani `_markOk` se nevolá; „banner zhasne“ je jen v názvu. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-5c4a3edebcd752c6"></a>
#### 3.10 Hodnoty konstant `PrefKeys` zachycené vzorem jsou zařazené mezi osobní, zařízení nebo známé výjimky

**ID:** `SYMBOL-5c4a3edebcd752c6` · **Volání `test`:** ř. 299 · **Callback:** `300–327` · **Skupina:** [`main.@group:5`](#symbol-65e835e119ba721b) · **Původní název:** `` ⭐⭐ KAŽDÝ klíč z `PrefKeys` je zařazený — osobní, nebo zařízení ``

**Příprava:** Množina zařazených = `AccountSwitchCleanup.prefsOsobni` ∪ `prefsZarizeni` ∪ `znameMimo` (předpony předchozí hodnoty a časové brány alarmu a `accountSwitchedAt`); hodnoty konstant čte [`_vsechnyPrefKeys`](#symbol-8e6cd9be6110bd68) ze zdrojového textu.

**Požadovaný assert contract:** Seznam hodnot z [`_vsechnyPrefKeys`](#symbol-8e6cd9be6110bd68), které v množině zařazených nejsou, je prázdný.

**Meze:** Úplnost závisí na regulárním výrazu [`_vsechnyPrefKeys`](#symbol-8e6cd9be6110bd68); soubor `pref_keys.dart` se v tomto balíku nečetl. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-94f836f16c204091"></a>
#### 3.11 Žádný klíč není zároveň osobní i klíč zařízení

**ID:** `SYMBOL-94f836f16c204091` · **Volání `test`:** ř. 329 · **Callback:** `329–335` · **Skupina:** [`main.@group:5`](#symbol-65e835e119ba721b) · **Původní název:** `⭐ klíč ⛔ nesmí být v obou seznamech zároveň`

**Příprava:** Seznamy `AccountSwitchCleanup.prefsOsobni` a `prefsZarizeni`.

**Požadovaný assert contract:** Průnik seznamů převedených na množiny je prázdný.

**Meze:** Obsah seznamů se v tomto balíku nečetl ani nevypisuje. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

<a id="symbol-38b3702bcca27fe9"></a>
#### 3.12 Výchozí stav testu opravdu obsahuje hodnoty účtu A

**ID:** `SYMBOL-38b3702bcca27fe9` · **Volání `test`:** ř. 337 · **Callback:** `337–349` · **Skupina:** [`main.@group:5`](#symbol-65e835e119ba721b) · **Původní název:** `⭐ výchozí stav testu OPRAVDU obsahuje cizí hodnoty`

**Příprava:** Bez přepnutí; předvolby a trezor ze `setUp`.

**Požadovaný assert contract:** Dolní práh je 4,6, v trezoru je `biometric_email` a v předvolbách existuje klíč s předponou předchozí hodnoty alarmu.

**Meze:** Kontrolují se jen tyto položky výchozího stavu. Vazba: případ ověřuje úklid předvoleb a trezoru při přepnutí účtu nebo zařazení klíčů; prahy se nevyhodnocují.

### Vlastní pomocné definice a registrace

<a id="symbol-8515f4ad3697dc3a"></a>
#### `_TrezorVPameti`

**ID:** `SYMBOL-8515f4ad3697dc3a` · **Umístění:** `43–73` · **Role:** atrapa nebo třída na oko

Trezor v paměti implementující `FlutterSecureStorage`: veřejná mapa `data`, čtení a mazání podle klíče; ostatní členy rozhraní propadnou do `noSuchMethod`. Podle výskytu jména ve zdroji ho žádný z 12 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-d04a67c410fe3fb0), [`main.@setUp:1`](#symbol-15be1f8c7424b37d).

<a id="symbol-27dc2d2abbc9784a"></a>
#### `_TrezorVPameti.read`

**ID:** `SYMBOL-27dc2d2abbc9784a` · **Umístění:** `46–56` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-8515f4ad3697dc3a)

Asynchronně vrátí hodnotu klíče z `data`, nebo `null`; volby platforem ignoruje.

<a id="symbol-089bd1109a06bec2"></a>
#### `_TrezorVPameti.delete`

**ID:** `SYMBOL-089bd1109a06bec2` · **Umístění:** `58–69` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-8515f4ad3697dc3a)

Asynchronně odstraní klíč z `data`; volby platforem ignoruje.

<a id="symbol-c079af977a63cfa0"></a>
#### `_TrezorVPameti.noSuchMethod`

**ID:** `SYMBOL-c079af977a63cfa0` · **Umístění:** `71–72` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-8515f4ad3697dc3a)

Předá nevyřešené volání `super.noSuchMethod`, takže volání jiného člena rozhraní za běhu skončí chybou `NoSuchMethodError`.

<a id="symbol-481d11f6fe084ebb"></a>
#### `_prefsUctuA`

**ID:** `SYMBOL-481d11f6fe084ebb` · **Umístění:** `75–101` · **Role:** pomocná definice

Doc komentář na ř. 75, deklarace na ř. 76: vrátí mapu předvoleb „telefonu účtu A“ s 18 položkami: prahy alarmu (dolní 4,6, horní 8,2, zapnutý dolní alarm, brána stáří 45 minut, legacy dolní práh 4,6), předchozí hodnoty alarmu pro `dexcom` a `libre` a časovou bránu pro `dexcom`, rozhodnutí o monitoringu, diagnostiku Dexcom a časové pásmo Libre, značky samoopravy synchronizace nastavení a značky zařízení `dbKeyCreatedAt`, `secureStorageResetAt`, `dbQuarantinePath` a `thresholdsMigratedV1`. Podle výskytu jména ve zdroji ho žádný z 12 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-15be1f8c7424b37d).

<a id="symbol-44e6399c4e3774ea"></a>
#### `_trezorUctuA`

**ID:** `SYMBOL-44e6399c4e3774ea` · **Umístění:** `103–113` · **Role:** pomocná definice

Vrátí mapu trezoru účtu A s 9 klíči: práh hypo, dokončený průvodce, biometrický e-mail a heslo, UID senzoru Libre 3, konfigurace per, adresa Nightscout, token InfluxDB a dolní cíl glykémie. Hodnoty e-mailu, hesla, UID, adresy a tokenu jsou syntetické a neopisují se. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 3.5); dále registrace [`main.@setUp:1`](#symbol-15be1f8c7424b37d).

<a id="symbol-d04a67c410fe3fb0"></a>
#### `main`

**ID:** `SYMBOL-d04a67c410fe3fb0` · **Umístění:** `115–351` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru a deklaruje trezor. Lokální `void main()` registruje `setUp` a 5 skupin a definuje lokální funkci [`main.prepni`](#symbol-77b8a5806952087d); volajícím je testovací framework.

<a id="symbol-15be1f8c7424b37d"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-15be1f8c7424b37d` · **Volání:** ř. 120 · **Umístění:** `120–123` · **Role:** registrační kořen

Před každým případem nastaví mockované předvolby z [`_prefsUctuA`](#symbol-481d11f6fe084ebb) a založí [`_TrezorVPameti`](#symbol-8515f4ad3697dc3a) naplněný z [`_trezorUctuA`](#symbol-44e6399c4e3774ea).

<a id="symbol-77b8a5806952087d"></a>
#### `main.prepni`

**ID:** `SYMBOL-77b8a5806952087d` · **Umístění:** `125–128` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-d04a67c410fe3fb0)

Lokální helper: zavolá [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/uklid-uctu.md#symbol-05312519c4234d7e) s trezorem a vrátí instanci `SharedPreferences`. Podle výskytu jména ve zdroji ho používá 9 z 12 případů modulu (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9).

<a id="symbol-12a3ca82262279da"></a>
#### `main.@group:1`

**ID:** `SYMBOL-12a3ca82262279da` · **Volání:** ř. 130 · **Umístění:** `130–193` · **Role:** registrační kořen

Skupina `🔴 prahy alarmu po přepnutí účtu` registruje 3 případy (č. 3.1, 3.2, 3.3).

<a id="symbol-8384eb54a5e3c4de"></a>
#### `main.@group:2`

**ID:** `SYMBOL-8384eb54a5e3c4de` · **Volání:** ř. 195 · **Umístění:** `195–219` · **Role:** registrační kořen

Skupina `🔒 trezor: nic osobního od účtu A nezůstane` registruje 2 případy (č. 3.4, 3.5).

<a id="symbol-c8620a840a72c0e1"></a>
#### `main.@group:3`

**ID:** `SYMBOL-c8620a840a72c0e1` · **Volání:** ř. 221 · **Umístění:** `221–240` · **Role:** registrační kořen

Skupina `🖥️ ⛔ co se mazat NESMÍ` registruje 1 případ (č. 3.6).

<a id="symbol-30137469d98b4f51"></a>
#### `main.@group:4`

**ID:** `SYMBOL-30137469d98b4f51` · **Volání:** ř. 242 · **Umístění:** `242–296` · **Role:** registrační kořen

Skupina `🔓 samooprava: nastavení účtu B se opravdu stáhne` registruje 3 případy (č. 3.7, 3.8, 3.9).

<a id="symbol-65e835e119ba721b"></a>
#### `main.@group:5`

**ID:** `SYMBOL-65e835e119ba721b` · **Volání:** ř. 298 · **Umístění:** `298–350` · **Role:** registrační kořen

Skupina `🪤 pojistky pod ostatními testy` registruje 3 případy (č. 3.10, 3.11, 3.12).

<a id="symbol-8e6cd9be6110bd68"></a>
#### `_vsechnyPrefKeys`

**ID:** `SYMBOL-8e6cd9be6110bd68` · **Umístění:** `353–367` · **Role:** pomocná definice

Doc komentář na ř. 353–354, deklarace na ř. 355: přečte `lib/core/constants/pref_keys.dart` relativně k pracovnímu adresáři, vynechá řádky začínající po odsazení `//` a regulárním výrazem vybere hodnoty literálů v apostrofech za `static const` s volitelným typem `String`, i s hodnotou na dalším řádku. Vrátí nerozšiřitelný seznam. Konstantu zapsanou jinak (např. s hodnotou v uvozovkách nebo složenou) by výraz nezachytil; zda taková existuje, se nečetlo. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 3.10).

## Modul 4: `ucet_generace_2026_09_25_test.dart`

**Zdroj:** `mobile/test/core/services/ucet_generace_2026_09_25_test.dart`

Případy ověřují [`AuthRepositoryImpl`](../mobile/prihlaseni.md#symbol-ad546b398f68c51d) s atrapami API, úložiště a cookie jaru, [`AccountScope`](../mobile/ucet-scope.md#symbol-6064875eea134722) a [`AppSettingsSyncService`](../mobile/obnova-nastaveni.md#symbol-ebc7a07c6fef831d) s atrapami `Dio` a `UserSettingsService`; předvolby jsou mockované. Doc komentář ř. 18–28 je formálně připojený ke třídě [`_MockAuthApi`](#symbol-244d05b5297b9bd7), obsahově je to hlavička souboru (V1-C, M28, M42). Konstanta `_okno` (ř. 39, 7 dní) nemá vlastní identitu; používá ji `setUp` skupiny M28. Syntetické e-maily, hesla a tokeny přihlášení jsou literály testu a neopisují se.

### Dohledatelné test cases

<a id="symbol-afcb71b8695032dd"></a>
#### 4.1 2× timeout obnovy: `tryAutoLogin` vrátí `false`, nezavolá `clearAll` ani `deleteAll` a nezapíše příznak zastaveného monitoringu

**ID:** `SYMBOL-afcb71b8695032dd` · **Volání `test`:** ř. 95 · **Callback:** `95–111` · **Skupina:** [`main.@group:1`](#symbol-a4b0cf427b9c7496) · **Původní název:** `⭐ 2× timeout ⇒ false, přihlášení i monitoring ZŮSTANOU`

**Příprava:** `refresh` atrapy API vždy vyhodí timeout z [`_timeout`](#symbol-b2d1afc1bf00f50c); stuby úložiště a cookie jaru jsou ze `setUp` skupiny.

**Požadovaný assert contract:** [`AuthRepositoryImpl.tryAutoLogin`](../mobile/prihlaseni.md#symbol-0a9afeb982ce68e3) vrátí `false`, `refresh` proběhl 2×, `clearAll` ani `deleteAll` se nevolaly a [`main.@group:1.monitoringZastaven`](#symbol-9ea7f2e8aaa5c6d8) vrátí `false`.

**Meze:** Komentář o modelové situaci a „dnes odhlášení“ (ř. 96–97) popisuje stav před opravou. Počet pokusů je jen počet volání atrapy. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-8c0e82c8e17beaf4"></a>
#### 4.2 2× odpověď 503: `false` bez úklidu

**ID:** `SYMBOL-8c0e82c8e17beaf4` · **Volání `test`:** ř. 113 · **Callback:** `113–121` · **Skupina:** [`main.@group:1`](#symbol-a4b0cf427b9c7496) · **Původní název:** `⭐ 2× 503 ⇒ false bez úklidu (5xx je dočasné)`

**Příprava:** `refresh` vždy vyhodí odmítnutí 503 z [`_odmitnuto`](#symbol-cbeb8786dcd6768d).

**Požadovaný assert contract:** `tryAutoLogin()` vrátí `false`; `clearAll` ani `deleteAll` se nevolaly.

**Meze:** Počet volání `refresh` ani stav monitoringu se nekontroluje. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-a52c88d0acf06884"></a>
#### 4.3 Odmítnutí 401 a pak timeout: bez úklidu

**ID:** `SYMBOL-a52c88d0acf06884` · **Volání `test`:** ř. 123 · **Callback:** `124–135` · **Skupina:** [`main.@group:1`](#symbol-a4b0cf427b9c7496) · **Původní název:** `⭐ 401 a pak timeout ⇒ bez úklidu (odmítnutí není prokázané 2×)`

**Příprava:** Stub `refresh` počítá volání: první vrátí chybu 401 z [`_odmitnuto`](#symbol-cbeb8786dcd6768d), další timeout z [`_timeout`](#symbol-b2d1afc1bf00f50c).

**Požadovaný assert contract:** `tryAutoLogin()` vrátí `false` a `clearAll` se nevolal.

**Meze:** `deleteAll` ani monitoring se nekontrolují. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-3f17b750166e802e"></a>
#### 4.4 2× odmítnutí 401: úklid proběhne (pozitivní kontrola)

**ID:** `SYMBOL-3f17b750166e802e` · **Volání `test`:** ř. 137 · **Callback:** `138–147` · **Skupina:** [`main.@group:1`](#symbol-a4b0cf427b9c7496) · **Původní název:** `2× 401 ⇒ úklid proběhne (pozitivní kontrola — měřidlo umí zčervenat)`

**Příprava:** `refresh` vždy vyhodí odmítnutí 401.

**Požadovaný assert contract:** `tryAutoLogin()` vrátí `false`; `clearAll` a `deleteAll` proběhly každý jednou a [`main.@group:1.monitoringZastaven`](#symbol-9ea7f2e8aaa5c6d8) vrátí `true`.

**Meze:** Skutečný `BackgroundCgmService` se nespouští; svědkem zastavení je jen klíč předvoleb. Viz přijatá reference [`AuthRepositoryImpl._forceCleanup`](../mobile/prihlaseni.md#symbol-4f33f81adfa2a68d). Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-89c139325537a116"></a>
#### 4.5 2× odmítnutí 403: úklid proběhne

**ID:** `SYMBOL-89c139325537a116` · **Volání `test`:** ř. 149 · **Callback:** `149–155` · **Skupina:** [`main.@group:1`](#symbol-a4b0cf427b9c7496) · **Původní název:** `2× 403 ⇒ úklid proběhne`

**Příprava:** `refresh` vždy vyhodí odmítnutí 403.

**Požadovaný assert contract:** `clearAll` proběhl jednou.

**Meze:** Návratová hodnota, cookie jar ani monitoring se nekontrolují. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-45fac7356be98672"></a>
#### 4.6 Pozdní 2× 401 po ručním přihlášení nezavolá `clearAll` ani `deleteAll` a nový token se uloží

**ID:** `SYMBOL-45fac7356be98672` · **Volání `test`:** ř. 157 · **Callback:** `158–188` · **Skupina:** [`main.@group:1`](#symbol-a4b0cf427b9c7496) · **Původní název:** `⭐ pozdní 2× 401 PO ručním přihlášení ⇒ nová session zůstane`

**Příprava:** První `refresh` dokončí `zavolano` a vrátí držený `Future`, další volání vrátí chybu 401. `login` atrapy API vrátí nový syntetický token. Případ spustí `tryAutoLogin()`, počká na první `refresh`, provede [`AuthRepositoryImpl.login`](../mobile/prihlaseni.md#symbol-6f20adf4559e0e04) se syntetickými údaji a pak držený `Future` ukončí chybou 401.

**Požadovaný assert contract:** Pokus vrátí `false`, `saveAccessToken` s novým tokenem proběhl jednou a `clearAll` ani `deleteAll` se nevolaly.

**Meze:** Komentář o `.timeout(10 s)` v přihlašovací obrazovce (ř. 159–160) je tvrzení autora testu; obrazovka se nespouští. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-186c0a927645d267"></a>
#### 4.7 Pozdní úspěch obnovy po ručním přihlášení neuloží starý token

**ID:** `SYMBOL-186c0a927645d267` · **Volání `test`:** ř. 190 · **Callback:** `191–212` · **Skupina:** [`main.@group:1`](#symbol-a4b0cf427b9c7496) · **Původní název:** `⭐ pozdní ÚSPĚCH obnovy po ručním přihlášení ⇒ ⛔ nepřepíše token`

**Příprava:** První `refresh` dokončí `zavolano` a vrátí držený `Future`; `login` vrátí nový syntetický token. Po ručním přihlášení se držený `Future` dokončí starým syntetickým tokenem.

**Požadovaný assert contract:** Pokus vrátí `false` a `saveAccessToken` se starým tokenem se nevolal.

**Meze:** Že nový token zůstal uložený, případ výslovně nekontroluje. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-ce06137fc522fcf1"></a>
#### 4.8 `login()` zvýší generaci účtu

**ID:** `SYMBOL-ce06137fc522fcf1` · **Volání `test`:** ř. 221 · **Callback:** `221–237` · **Skupina:** [`main.@group:2`](#symbol-d8a413bbf420b22b) · **Původní název:** `login() zvýší generaci`

**Příprava:** Nové atrapy API a úložiště; `login` se syntetickými údaji vrátí syntetický token a `saveAccessToken` s ním projde.

**Požadovaný assert contract:** `AccountScope.currentGeneration` je po `login` větší než před ním.

**Meze:** O kolik se generace zvýší, se nekontroluje. Viz přijatá reference [`AuthRepositoryImpl.login`](../mobile/prihlaseni.md#symbol-6f20adf4559e0e04). Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-4192e5cdc03c0f57"></a>
#### 4.9 `logout()` zvýší generaci účtu

**ID:** `SYMBOL-4192e5cdc03c0f57` · **Volání `test`:** ř. 239 · **Callback:** `239–255` · **Skupina:** [`main.@group:2`](#symbol-d8a413bbf420b22b) · **Původní název:** `logout() zvýší generaci`

**Příprava:** `getAccessToken` vrátí `null`, `clearAll` a `deleteAll` projdou.

**Požadovaný assert contract:** Generace je po `logout` větší než před ním.

**Meze:** O kolik se generace zvýší, se nekontroluje. Viz přijatá reference [`AuthRepositoryImpl.logout`](../mobile/prihlaseni.md#symbol-9ed4fb3f173aa78b). Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-9739bfccd9a9cfa4"></a>
#### 4.10 Přepnutí id účtu zvýší generaci, stejné id ne

**ID:** `SYMBOL-9739bfccd9a9cfa4` · **Volání `test`:** ř. 257 · **Callback:** `257–269` · **Skupina:** [`main.@group:2`](#symbol-d8a413bbf420b22b) · **Původní název:** `přepnutí id zvýší generaci, stejné id ne`

**Příprava:** Nový `AccountScope`, aktivní id 1.

**Požadovaný assert contract:** Opětovné nastavení id 1 generaci nezmění; id 2 ji zvýší přesně o 1, stará generace pak `isCurrentGeneration` nesplní a `AccountScope.isCurrent` nové generace platí.

**Meze:** Generace je statická a sdílená napříč případy; případ porovnává jen relativně. Viz přijatá reference [`AccountScope.setActiveAccountUserId`](../mobile/ucet-scope.md#symbol-6d4d4cb60fd954f7). Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-d56165d9a9f9c94e"></a>
#### 4.11 Generace je sdílená mezi instancemi a změnu ohlásí posluchači

**ID:** `SYMBOL-d56165d9a9f9c94e` · **Volání `test`:** ř. 271 · **Callback:** `271–287` · **Skupina:** [`main.@group:2`](#symbol-d8a413bbf420b22b) · **Původní název:** `generace je sdílená mezi instancemi a hlásí změnu posluchačům`

**Příprava:** Instance `AccountScope` `a` a `b`; lokální funkce [`main.@group:2.@test:4.posluchac`](#symbol-42e34a7473c53485) přidaná jako posluchač [`AccountScope.generationListenable`](../mobile/ucet-scope.md#symbol-19b563435c37d255) a odebíraná v `addTearDown`.

**Požadovaný assert contract:** Po [`AccountScope.bumpGeneration`](../mobile/ucet-scope.md#symbol-b11176d0f5419d17) mají `a.generation`, `b.generation` i `currentGeneration` novou hodnotu a posluchač byl zavolán právě jednou.

**Meze:** Případ nemá vlastní předvolby; spoléhá na prázdné mockované předvolby ze `setUp` skupiny. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-711d7041753fc5e9"></a>
#### 4.12 Nastavení stažené pro účet 1 se po přepnutí na účet 2 nezapíše; další stažení pro účet 2 proběhne

**ID:** `SYMBOL-711d7041753fc5e9` · **Volání `test`:** ř. 322 · **Callback:** `324–383` · **Skupina:** [`main.@group:3`](#symbol-7c6de431cfc01915) · **Původní název:** `⭐ Petrova odpověď dorazí po přepnutí na Janu ⇒ Janě se nic nezapíše, banner zůstane, další pull Jany proběhne`

**Příprava:** Mockované předvolby s aktivním účtem 1. První `dio.get` vrátí držený `Future` a dokončí `zavolano`, druhý vrátí nastavení se zapnutým dolním alarmem a prahem 4,2. Případ spustí [`AppSettingsSyncService.pull`](../mobile/obnova-nastaveni.md#symbol-0dd8c663025efac7), počká na první dotaz, zavolá [`main.@group:3.prepniNaJanu`](#symbol-bb22e1f94b6aa1c5) a držený dotaz dokončí nastavením s vypnutým dolním alarmem a prahem 3,0.

**Požadovaný assert contract:** První `pull` vrátí 0; `notifLowEnabled` a `notifLowThreshold` jsou `null`, `accountSwitchedAt` zůstane 111, `prefLastOkAtMs` je `null` a `thresholdsMayBeDefaults` je `true`. Druhý `pull` vrátí 2 a zapíše zapnutý dolní alarm a práh 4,2; `accountSwitchedAt` je pak `null`, `prefLastOkUserId` je 2 a `isKnownGood` je `true`.

**Meze:** Petr a Jana jsou jen jména účtů 1 a 2 v komentářích a názvu. Atrapa `UserSettingsService` ze `setUp` vrací typ senzoru, pera a jednotku; ty se nekontrolují. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-01290b78e509a763"></a>
#### 4.13 Visící stažení pro účet 1 neblokuje stažení pro účet 2

**ID:** `SYMBOL-01290b78e509a763` · **Volání `test`:** ř. 385 · **Callback:** `386–419` · **Skupina:** [`main.@group:3`](#symbol-7c6de431cfc01915) · **Původní název:** `⭐ visící pull Petra NEBLOKUJE pull Jany (single-flight per účet)`

**Příprava:** Jako případ 4.12, druhá odpověď nese jen práh 4,2; po přepnutí se spustí další `pull` dřív, než skončí první.

**Požadovaný assert contract:** Druhý `pull` vrátí 1. Po dokončení prvního dotazu prahem 3,0 vrátí první `pull` 0, práh zůstane 4,2, `prefLastOkUserId` je 2 a `dio.get` proběhl 2×.

**Meze:** Komentář „Dnes: …“ (ř. 406) popisuje stav před opravou. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-f37f7a3d16164685"></a>
#### 4.14 Chyba stažení pro účet 1 po přepnutí nezapíše účtu 2 značku chyby

**ID:** `SYMBOL-f37f7a3d16164685` · **Volání `test`:** ř. 421 · **Callback:** `422–447` · **Skupina:** [`main.@group:3`](#symbol-7c6de431cfc01915) · **Původní název:** `chyba Petrova pullu po přepnutí ⇒ ⛔ žádný marker chyby Janě`

**Příprava:** Jediný stub `dio.get` dokončí `zavolano` a vrátí držený `Future`; po přepnutí se dotaz ukončí chybou `receiveTimeout`.

**Požadovaný assert contract:** `pull` vrátí 0, `prefFailures` (`int`) a `prefLastErrorCode` (`String`) jsou `null`.

**Meze:** Zápis chyby pro aktivní účet se tu nezkouší. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-71f785adf47dba81"></a>
#### 4.15 Bez přepnutí účtu stažení zapisuje jako dřív

**ID:** `SYMBOL-71f785adf47dba81` · **Volání `test`:** ř. 449 · **Callback:** `450–464` · **Skupina:** [`main.@group:3`](#symbol-7c6de431cfc01915) · **Původní název:** `bez přepnutí účtu pull zapisuje jako dřív (kontrola, že guard neblokuje vše)`

**Příprava:** Aktivní účet 1; `dio.get` vrátí nastavení s prahem 3,5.

**Požadovaný assert contract:** `pull` vrátí 1, práh je 3,5 a `prefLastOkUserId` je 1.

**Meze:** Kontrolní případ, že ochrana proti cizímu účtu neblokuje vše. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-547390618a17213d"></a>
#### 4.16 Značka úspěšného stažení účtu 1 neplatí pro aktivní účet 2

**ID:** `SYMBOL-547390618a17213d` · **Volání `test`:** ř. 469 · **Callback:** `469–483` · **Skupina:** [`main.@group:4`](#symbol-9cb8a2da1b7df00d) · **Původní název:** `marker účtu 1 ⛔ neplatí pro aktivní účet 2`

**Příprava:** Předvolby: `prefLastOkAtMs` a `prefLastAttemptAtMs` 1000, `prefLastOkUserId` 1, aktivní účet 2.

**Požadovaný assert contract:** [`AppSettingsSyncService.readStatus`](../mobile/obnova-nastaveni.md#symbol-a5e8c3e36d9ee91e) vrátí `isKnownGood` rovné `false`, stav `AppSettingsRestoreState.problem` a `lastOkAt` `null`.

**Meze:** Čte se jen stav, nic se nestahuje. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-19dbd7e957f1117e"></a>
#### 4.17 Značka téhož účtu platí

**ID:** `SYMBOL-19dbd7e957f1117e` · **Volání `test`:** ř. 485 · **Callback:** `485–494` · **Skupina:** [`main.@group:4`](#symbol-9cb8a2da1b7df00d) · **Původní název:** `marker téhož účtu platí`

**Příprava:** `prefLastOkAtMs` 1000, `prefLastOkUserId` 2, aktivní účet 2.

**Požadovaný assert contract:** `isKnownGood` je `true`.

**Meze:** Ostatní pole stavu se nekontrolují. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

<a id="symbol-e520e703f34e8fb0"></a>
#### 4.18 Značka bez id účtu ze starší instalace platí

**ID:** `SYMBOL-e520e703f34e8fb0` · **Volání `test`:** ř. 496 · **Callback:** `497–505` · **Skupina:** [`main.@group:4`](#symbol-9cb8a2da1b7df00d) · **Původní název:** `starší instalace bez účtu u markeru ⇒ marker platí (kompatibilita)`

**Příprava:** `prefLastOkAtMs` 1000 bez `prefLastOkUserId`, aktivní účet 2.

**Požadovaný assert contract:** `isKnownGood` je `true`.

**Meze:** Kompatibilita se starší instalací je jen v názvu; zkouší se chybějící klíč id. Vazba: případ ověřuje úklid při automatickém přihlášení, generaci účtu nebo zápis staženého nastavení; prahy se nevyhodnocují.

### Vlastní pomocné definice a registrace

<a id="symbol-244d05b5297b9bd7"></a>
#### `_MockAuthApi`

**ID:** `SYMBOL-244d05b5297b9bd7` · **Umístění:** `18–29` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující [`AuthApi`](../mobile/prihlaseni.md#symbol-0b3ac7e143c1d853). Doc komentář na ř. 18–28 s hlavičkou souboru je formálně připojený k této třídě; deklarace je na ř. 29. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 4.8, 4.9); dále registrace [`main.@group:1`](#symbol-a4b0cf427b9c7496), [`main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c).

<a id="symbol-eb79412639fc726c"></a>
#### `_MockAuthStorage`

**ID:** `SYMBOL-eb79412639fc726c` · **Umístění:** `31` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující [`AuthStorage`](../mobile/prihlaseni.md#symbol-00cb9db0325115b7). Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 4.8, 4.9); dále registrace [`main.@group:1`](#symbol-a4b0cf427b9c7496), [`main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c).

<a id="symbol-742215da8604c744"></a>
#### `_MockCookieJar`

**ID:** `SYMBOL-742215da8604c744` · **Umístění:** `33` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `PersistCookieJar`. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 4.8, 4.9); dále registrace [`main.@group:1`](#symbol-a4b0cf427b9c7496), [`main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c).

<a id="symbol-9f0df2622e89c781"></a>
#### `_MockDio`

**ID:** `SYMBOL-9f0df2622e89c781` · **Umístění:** `35` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `Dio`. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-7c6de431cfc01915), [`main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06).

<a id="symbol-4a179716360486a6"></a>
#### `_MockUserSettings`

**ID:** `SYMBOL-4a179716360486a6` · **Umístění:** `37` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `UserSettingsService`. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-7c6de431cfc01915), [`main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06).

<a id="symbol-cbeb8786dcd6768d"></a>
#### `_odmitnuto`

**ID:** `SYMBOL-cbeb8786dcd6768d` · **Umístění:** `41–48` · **Role:** pomocná definice

Vrátí `DioException` typu `badResponse` pro cestu `/api/v1/auth/refresh` s odpovědí se zadaným stavovým kódem. Podle výskytu jména ve zdroji ho používá 5 z 18 případů modulu (č. 4.2, 4.3, 4.4, 4.5, 4.6).

<a id="symbol-b2d1afc1bf00f50c"></a>
#### `_timeout`

**ID:** `SYMBOL-b2d1afc1bf00f50c` · **Umístění:** `50–53` · **Role:** pomocná definice

Vrátí `DioException` typu `connectionTimeout` pro cestu `/api/v1/auth/refresh` bez odpovědi. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 4.1, 4.3).

<a id="symbol-c98a8a033ed72223"></a>
#### `_nastaveni`

**ID:** `SYMBOL-c98a8a033ed72223` · **Umístění:** `55–60` · **Role:** pomocná definice

Vrátí odpověď `Dio` se stavem 200 pro cestu `/api/v1/app-settings` a tělem `{"settings": s}`. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 4.12, 4.13, 4.15).

<a id="symbol-d18313795a5ef7bc"></a>
#### `main`

**ID:** `SYMBOL-d18313795a5ef7bc` · **Umístění:** `62–507` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-a4b0cf427b9c7496"></a>
#### `main.@group:1`

**ID:** `SYMBOL-a4b0cf427b9c7496` · **Volání:** ř. 66 · **Umístění:** `66–213` · **Role:** registrační kořen

Skupina `⭐ M28 — tryAutoLogin uklízí jen při 401/403` registruje `setUp` a 7 případů (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7) a definuje lokální funkci [`main.@group:1.monitoringZastaven`](#symbol-9ea7f2e8aaa5c6d8). Deklaruje atrapy API, úložiště a cookie jaru a repozitář.

<a id="symbol-cfa3ac0a9a4de44c"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-cfa3ac0a9a4de44c` · **Volání:** ř. 72 · **Umístění:** `72–86` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné mockované předvolby, založí atrapy a nad nimi [`AuthRepositoryImpl`](../mobile/prihlaseni.md#symbol-ad546b398f68c51d) a stubuje `isLoggedInWithin(_okno)` (vrátí `true`), `clearAll`, `saveAccessToken` a `deleteAll` cookie jaru.

<a id="symbol-9ea7f2e8aaa5c6d8"></a>
#### `main.@group:1.monitoringZastaven`

**ID:** `SYMBOL-9ea7f2e8aaa5c6d8` · **Umístění:** `90–93` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-a4b0cf427b9c7496)

Lokální helper skupiny s doc komentářem na ř. 88–89: vrátí, zda předvolby obsahují klíč `BackgroundCgmService.prefKeyReenableAfterLogin`. Že ho při úklidu zapisuje `_forceCleanup` přes `rememberEnabledAndStop`, uvádí doc komentář; je to tvrzení autora testu. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 4.1, 4.4).

<a id="symbol-d8a413bbf420b22b"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d8a413bbf420b22b` · **Volání:** ř. 216 · **Umístění:** `216–288` · **Role:** registrační kořen

Skupina `⭐ AccountScope.generation` registruje `setUp` a 4 případy (č. 4.8, 4.9, 4.10, 4.11).

<a id="symbol-5d5ea3108e838f82"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-5d5ea3108e838f82` · **Volání:** ř. 217 · **Umístění:** `217–219` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné mockované předvolby.

<a id="symbol-42e34a7473c53485"></a>
#### `main.@group:2.@test:4.posluchac`

**ID:** `SYMBOL-42e34a7473c53485` · **Umístění:** `275` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:2.@test:4`](#symbol-d56165d9a9f9c94e)

Lokální funkce případu 4.11: při každém volání zvýší počítadlo `hlaseni`. Přidává se jako posluchač na ř. 276 a odebírá v `addTearDown` na ř. 277–279.

<a id="symbol-7c6de431cfc01915"></a>
#### `main.@group:3`

**ID:** `SYMBOL-7c6de431cfc01915` · **Volání:** ř. 291 · **Umístění:** `291–465` · **Role:** registrační kořen

Skupina `⭐ M42 — pull nastavení neprojde do cizího účtu` registruje `setUp` a 4 případy (č. 4.12, 4.13, 4.14, 4.15) a definuje lokální funkci [`main.@group:3.prepniNaJanu`](#symbol-bb22e1f94b6aa1c5). Deklaruje atrapy `Dio` a `UserSettingsService` a službu.

<a id="symbol-e067b25a9a987c06"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-e067b25a9a987c06` · **Volání:** ř. 296 · **Umístění:** `296–310` · **Role:** registrační kořen

Před každým případem skupiny založí atrapy, u `UserSettingsService` stubuje typ senzoru, typ pera a jednotku glykémie ve variantě s výchozí hodnotou i ve variantě `Raw` (komentář ř. 299–302: `pull` čte varianty `Raw`, `push` ty s výchozí hodnotou) a založí [`AppSettingsSyncService`](../mobile/obnova-nastaveni.md#symbol-ebc7a07c6fef831d) nad atrapami.

<a id="symbol-bb22e1f94b6aa1c5"></a>
#### `main.@group:3.prepniNaJanu`

**ID:** `SYMBOL-bb22e1f94b6aa1c5` · **Umístění:** `315–320` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-7c6de431cfc01915)

Lokální helper skupiny s doc komentářem na ř. 312–314: zvýší generaci (`bumpGeneration`), zapíše `accountSwitchedAt` 111 a nastaví aktivní účet 2 přes nový `AccountScope`. Podle doc komentáře tak napodobuje přepnutí účtu v aplikaci. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 4.12, 4.13, 4.14).

<a id="symbol-9cb8a2da1b7df00d"></a>
#### `main.@group:4`

**ID:** `SYMBOL-9cb8a2da1b7df00d` · **Volání:** ř. 468 · **Umístění:** `468–506` · **Role:** registrační kořen

Skupina `⭐ M42 — marker „stáhlo se" platí jen pro svůj účet` registruje 3 případy (č. 4.16, 4.17, 4.18).

## Modul 5: `export_obdobi_ze_serveru_2026_10_02_test.dart`

**Zdroj:** `mobile/test/export_obdobi_ze_serveru_2026_10_02_test.dart`

Případy volají funkce exportní obrazovky [`reportPeriodText`](../mobile/export-obrazovka.md#symbol-0ee32fd871a5671b) a [`fetchReportPeriodFailOpen`](../mobile/export-obrazovka.md#symbol-f701b8608a73ab0e). Síťové případy používají skutečný `Dio` s interceptorem, který požadavek odmítne nebo zodpoví sám; nic neodchází do sítě. Hlavička souboru (ř. 1–21) popisuje opravu B31.4 a jmenuje hlídané body; věta „dnes spadne“ je historická poznámka.

### Dohledatelné test cases

<a id="symbol-bd9f83fe1d7dfa26"></a>
#### 5.1 Období ze serveru má přednost před datem telefonu

**ID:** `SYMBOL-bd9f83fe1d7dfa26` · **Volání `test`:** ř. 30 · **Callback:** `30–44` · **Původní název:** `obdobi_ze_serveru_ma_prednost_pred_telefonem_2026_10_02`

**Příprava:** Odpověď serveru: 14 dní, zóna `Europe/Prague`, od 2026-09-17 do 2026-09-30; telefon 2. 10. 2026 1:00, 14 dní.

**Požadovaný assert contract:** [`reportPeriodText`](../mobile/export-obrazovka.md#symbol-0ee32fd871a5671b) vrátí přesně `17.09.2026 – 30.09.2026` a text neobsahuje `orientačně`.

**Meze:** Zóna telefonu se v testu nenastavuje; jiný den telefonu dokládá jen čas `now` (komentář ř. 31). Vazba: období reportu nemá vlastní CALC kartu; případ ověřuje text dialogu nebo fail-open dotaz na server.

<a id="symbol-fcf2aaa5d7620831"></a>
#### 5.2 Bez serveru se použije datum telefonu s poznámkou

**ID:** `SYMBOL-fcf2aaa5d7620831` · **Volání `test`:** ř. 46 · **Callback:** `46–50` · **Původní název:** `bez_serveru_datum_z_telefonu_s_poznamkou_2026_10_02`

**Příprava:** `server: null`, telefon 2. 10. 2026 9:00, 14 dní.

**Požadovaný assert contract:** Text začíná `18.09.2026 – 01.10.2026` a obsahuje `orientačně podle data v telefonu`.

**Meze:** Zbytek věty se nekontroluje. Vazba: období reportu nemá vlastní CALC kartu; případ ověřuje text dialogu nebo fail-open dotaz na server.

<a id="symbol-7d7e7941b5b5f0c9"></a>
#### 5.3 Nesmyslná odpověď serveru se bere jako žádná

**ID:** `SYMBOL-7d7e7941b5b5f0c9` · **Volání `test`:** ř. 52 · **Callback:** `52–60` · **Původní název:** `nesmyslna_odpoved_serveru_je_jako_zadna_2026_10_02`

**Příprava:** Odpověď s `date_from` `xx` a `date_to` `null`; telefon 2. 10. 2026 9:00, 7 dní.

**Požadovaný assert contract:** Text začíná `25.09.2026 – 01.10.2026` a obsahuje `orientačně`.

**Meze:** Zkouší se jen tento tvar nesmyslné odpovědi. Vazba: období reportu nemá vlastní CALC kartu; případ ověřuje text dialogu nebo fail-open dotaz na server.

<a id="symbol-7105b8f8c9f7777b"></a>
#### 5.4 Záložní výpočet je kalendářní i přes změnu času

**ID:** `SYMBOL-7105b8f8c9f7777b` · **Volání `test`:** ř. 62 · **Callback:** `62–66` · **Původní název:** `zalozni_vypocet_kalendarni_pres_zmenu_casu_2026_10_02`

**Příprava:** `server: null`, telefon 27. 10. 2026 0:30, 14 dní.

**Požadovaný assert contract:** Text začíná `13.10.2026 – 26.10.2026`.

**Meze:** Komentář (ř. 63) uvádí změnu času 25. 10.; výsledek závisí na časové zóně prostředí běhu, kterou test nenastavuje. Vazba: období reportu nemá vlastní CALC kartu; případ ověřuje text dialogu nebo fail-open dotaz na server.

<a id="symbol-f11a6fefe11450c8"></a>
#### 5.5 Dotaz na období je při chybě sítě fail-open

**ID:** `SYMBOL-f11a6fefe11450c8` · **Volání `test`:** ř. 68 · **Callback:** `68–74` · **Původní název:** `fetch_je_fail_open_pri_chybe_site_2026_10_02`

**Příprava:** Interceptor každý požadavek odmítne `DioException`.

**Požadovaný assert contract:** [`fetchReportPeriodFailOpen`](../mobile/export-obrazovka.md#symbol-f701b8608a73ab0e) s `days: 14` vrátí `null` bez výjimky.

**Meze:** Zkouší se jen odmítnutí v interceptoru, ne timeout. Vazba: období reportu nemá vlastní CALC kartu; případ ověřuje text dialogu nebo fail-open dotaz na server.

<a id="symbol-49a24146ba8b1d2f"></a>
#### 5.6 Dotaz vrátí období ze serveru

**ID:** `SYMBOL-49a24146ba8b1d2f` · **Volání `test`:** ř. 76 · **Callback:** `76–95` · **Původní název:** `fetch_vrati_obdobi_ze_serveru_2026_10_02`

**Příprava:** Interceptor si zapamatuje cestu a parametr `days` a odpoví stavem 200 s `date_from` 2026-09-03 a `date_to` 2026-09-30.

**Požadovaný assert contract:** Cesta je `/api/v1/export/period`, `days` je 28 a výsledek má `date_from` `2026-09-03`.

**Meze:** `date_to` výsledku se nekontroluje. Vazba: období reportu nemá vlastní CALC kartu; případ ověřuje text dialogu nebo fail-open dotaz na server.

### Vlastní pomocné definice a registrace

<a id="symbol-4d66d1de2307c637"></a>
#### `main`

**ID:** `SYMBOL-4d66d1de2307c637` · **Umístění:** `29–96` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 6 případů na nejvyšší úrovni; volajícím je testovací framework.

## Modul 6: `heslo_minimum_sedi_se_serverem_test.dart`

**Zdroj:** `mobile/test/presentation/auth/heslo_minimum_sedi_se_serverem_test.dart`

Případy čtou zdrojové soubory repozitáře jako text, relativně k pracovnímu adresáři `mobile`: serverový `../backend/utils/password_policy.py` přes [`_serverMinimum`](#symbol-e654bc026b468327), přihlašovací obrazovky v `lib/presentation/pages/auth` přes [`_kontrolyVMobilu`](#symbol-b9804ee889f52805) a lokalizace `lib/l10n/app_cs.arb`, `app_en.arb` a `app_sk.arb`. Hodnota serverového minima v testu zapsaná není; čte se ze souboru. Hlavička souboru (ř. 1–26) popisuje nalezený rozdíl minimální délky hesla mezi registrací a resetem hesla a výslovně uvádí, že seznam zakázaných hesel test nehlídá.

### Dohledatelné test cases

<a id="symbol-094eb684f2934fc0"></a>
#### 6.1 Vzor najde v přihlašovacích obrazovkách mobilu aspoň 2 kontroly minimální délky hesla

**ID:** `SYMBOL-094eb684f2934fc0` · **Volání `test`:** ř. 76 · **Callback:** `76–93` · **Skupina:** [`main.@group:1`](#symbol-7a2b67119c42e5ca) · **Původní název:** `⭐ mobil vůbec nějakou kontrolu má`

**Příprava:** [`_kontrolyVMobilu`](#symbol-b9804ee889f52805).

**Požadovaný assert contract:** Seznam nálezů není prázdný a má aspoň 2 položky.

**Meze:** Že jde o registraci a reset hesla, uvádí jen důvod aserce; soubory se nerozlišují. Výsledek závisí na obsahu `lib/presentation/pages/auth`, který se v tomto balíku nečetl. Vazba: případ čte zdrojové soubory jako text a porovnává minimální délku hesla; nejde o výpočet.

<a id="symbol-edb8c3151063c44d"></a>
#### 6.2 Žádná kontrola zachycená vzorem nepovolí kratší heslo než serverové minimum

**ID:** `SYMBOL-edb8c3151063c44d` · **Volání `test`:** ř. 95 · **Callback:** `95–111` · **Skupina:** [`main.@group:1`](#symbol-7a2b67119c42e5ca) · **Původní název:** `⛔ žádná obrazovka nepovoluje kratší heslo, než vyžaduje server`

**Příprava:** Minimum z [`_serverMinimum`](#symbol-e654bc026b468327), nálezy z [`_kontrolyVMobilu`](#symbol-b9804ee889f52805).

**Požadovaný assert contract:** Žádný nález nemá číslo menší než serverové minimum; seznam mírnějších nálezů je prázdný.

**Meze:** Kontrolují se jen kontroly zapsané vzorem helperu; vyšší číslo než na serveru aserce připouští. Serverový soubor ani obrazovky se v tomto balíku nečetly. Vazba: případ čte zdrojové soubory jako text a porovnává minimální délku hesla; nejde o výpočet.

<a id="symbol-a11ea4dbeeea23f9"></a>
#### 6.3 Hlášky o minimální délce hesla, které uvádějí číslo, uvádějí i serverové minimum

**ID:** `SYMBOL-a11ea4dbeeea23f9` · **Volání `test`:** ř. 113 · **Callback:** `113–139` · **Skupina:** [`main.@group:1`](#symbol-7a2b67119c42e5ca) · **Původní název:** `⭐ a hlášky uživateli neříkají jiné číslo, než kolik se kontroluje`

**Příprava:** Minimum z [`_serverMinimum`](#symbol-e654bc026b468327); pro jazyky `cs`, `en` a `sk` se čte `lib/l10n/app_<jazyk>.arb`, pokud existuje.

**Požadovaný assert contract:** U žádného klíče končícího `PasswordMinLength`, jehož text obsahuje číslo, nechybí mezi čísly textu serverové minimum; seznam špatných textů je prázdný.

**Meze:** Chybějící soubor `.arb` se přeskočí bez chyby a text bez čísla projde. Text, který vedle minima uvádí i jiné číslo, aserce také připustí. Vygenerované soubory `app_localizations_*.dart` zmíněné v důvodu se nekontrolují. Vazba: případ čte zdrojové soubory jako text a porovnává minimální délku hesla; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-e654bc026b468327"></a>
#### `_serverMinimum`

**ID:** `SYMBOL-e654bc026b468327` · **Umístění:** `31–53` · **Role:** pomocná definice

Doc komentář na ř. 31–34, deklarace na ř. 35: ověří, že `../backend/utils/password_policy.py` existuje, najde řádek začínající `MIN_PASSWORD_LENGTH = <číslo>` a vrátí číslo; když soubor nebo řádek chybí, selže aserce s důvodem. Podle doc komentáře se minimum schválně nepíše do testu jako konstanta. Podle výskytu jména ve zdroji ho používají 2 z 3 případů modulu (č. 6.2, 6.3).

<a id="symbol-b9804ee889f52805"></a>
#### `_kontrolyVMobilu`

**ID:** `SYMBOL-b9804ee889f52805` · **Umístění:** `55–72` · **Role:** pomocná definice

Doc komentář na ř. 55, deklarace na ř. 56: ověří existenci `lib/presentation/pages/auth`, rekurzivně projde soubory `.dart` a vybere čísla z výrazů `.length < N) return l10n.…PasswordMinLength`. Vrátí seznam záznamů (soubor, číslo). Doc komentář mluví o kontrolách délky hesla obecně; jiný zápis validátoru by vzor nezachytil, na což upozorňuje komentář ř. 61–63. Podle výskytu jména ve zdroji ho používají 2 z 3 případů modulu (č. 6.1, 6.2).

<a id="symbol-4dada6656fbec6f5"></a>
#### `main`

**ID:** `SYMBOL-4dada6656fbec6f5` · **Umístění:** `74–141` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-7a2b67119c42e5ca"></a>
#### `main.@group:1`

**ID:** `SYMBOL-7a2b67119c42e5ca` · **Volání:** ř. 75 · **Umístění:** `75–140` · **Role:** registrační kořen

Skupina `minimální délka hesla` registruje 3 případy (č. 6.1, 6.2, 6.3).

## Modul 7: `t1a_registrace_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/auth/t1a_registrace_2026_09_29_test.dart`

Widget testy otevírají skutečné [`RegisterPage`](../mobile/registrace-a-reset.md#symbol-b490d666a8ad3c02) a [`LoginPage`](../mobile/prihlaseni-obrazovka.md#symbol-dece77eeafaa67ae) v české lokalizaci přes [`_host`](#symbol-3283bce1de72a60c); API registrace je atrapa [`_MockAuthApi`](#symbol-cd063b57977c7993) zaregistrovaná v `GetIt`. Případ 7.4 volá čistou funkci [`vycistitZvaciKod`](../mobile/registrace-a-reset.md#symbol-696b8edf090abee3). Konstanta `_tooLongCs` (ř. 47) drží očekávanou českou větu o obvyklé délce zvacího kódu 16 znaků. Syntetický e-mail, heslo a zvací kódy jsou literály testu a neopisují se. Hlavička souboru (ř. 1–24) popisuje nálezy T1-14 a T1-15, hlídané body a mutace; poznámky „dnes“ jsou historické.

### Dohledatelné test cases

<a id="symbol-e75782b62c72d9d2"></a>
#### 7.1 Chyba 422 kvůli zvacímu kódu ukáže českou větu bez syrového seznamu chyb

**ID:** `SYMBOL-e75782b62c72d9d2` · **Volání `testWidgets`:** ř. 104 · **Callback:** `105–130` · **Původní název:** `1) 422 kvůli zvacímu kódu ⇒ česky, bez syrového seznamu`

**Příprava:** [`main.registerOdpovi`](#symbol-d59e4a043d5b02c1) nastaví, aby registrace vyhodila odpověď 422 z [`_chyba`](#symbol-202be8db19bdfed1) s chybou `VALIDATION_ERROR`, seznamem `detail` (typ `string_too_long`, pole `invite_code`, anglická zpráva o maximu 64 znaků, vložený text) a českou zprávou `message` s ozvěnou vloženého textu. [`main.vyplnitAOdeslat`](#symbol-4e0cdf76e473cfa4) vyplní formulář se syntetickým zvacím kódem.

**Požadovaný assert contract:** Text `_tooLongCs` je na stránce právě jednou a nikde se nevyskytuje `string_too_long`, `at most 64` ani začátek vloženého textu.

**Meze:** Server se nevolá; odpověď je simulovaná atrapou. Viz přijatá reference [`RegisterPage`](../mobile/registrace-a-reset.md#symbol-b490d666a8ad3c02). Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

<a id="symbol-a37a5fc31b8ca24c"></a>
#### 7.2 Odmítnutí 403 s neplatným kódem ukáže větu ze serveru

**ID:** `SYMBOL-a37a5fc31b8ca24c` · **Volání `testWidgets`:** ř. 132 · **Callback:** `132–143` · **Původní název:** `2) 403 neplatný kód ⇒ věta ze serveru`

**Příprava:** Registrace vyhodí 403 z [`_chyba`](#symbol-202be8db19bdfed1) s chybovou větou o neplatném nebo použitém zvacím kódu a `status_code` 403.

**Požadovaný assert contract:** Text `Neplatný nebo použitý zvací kód.` je na stránce právě jednou.

**Meze:** Ověřuje se převzetí věty ze serveru; jiný tvar odpovědi se nezkouší. Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

<a id="symbol-1c23b49ef01d8e65"></a>
#### 7.3 Kód delší než 64 znaků ukáže lokální hlášku a registrace se nezavolá

**ID:** `SYMBOL-1c23b49ef01d8e65` · **Volání `testWidgets`:** ř. 145 · **Callback:** `146–159` · **Původní název:** `3) kód delší než 64 znaků ⇒ lokální hláška, ⛔ žádný request`

**Příprava:** Registrace stubovaná na úspěch; kód má 80 opakování jednoho znaku.

**Požadovaný assert contract:** Text `_tooLongCs` je na stránce právě jednou a `register` atrapy API se nezavolalo.

**Meze:** Zkouší se jen délka 80, ne hranice. Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

<a id="symbol-8fd12487b40efa31"></a>
#### 7.4 Čištění zvacího kódu odstraní okolní mezery, konce řádků a uvozovky

**ID:** `SYMBOL-8fd12487b40efa31` · **Volání `test`:** ř. 161 · **Callback:** `161–167` · **Původní název:** `4) vycistitZvaciKod ořeže mezery, konce řádků a uvozovky`

**Příprava:** Čistá funkce [`vycistitZvaciKod`](../mobile/registrace-a-reset.md#symbol-696b8edf090abee3) nad syntetickými kódy.

**Požadovaný assert contract:** Okolní mezery s typografickými uvozovkami se odstraní, stejně jako ASCII uvozovky s koncem řádku; kód v apostrofech ztratí apostrofy i vnitřní mezeru; prázdný vstup dá prázdný výstup a kód bez ozdob zůstane beze změny.

**Meze:** Odstranění vnitřní mezery jde nad hlavičku souboru, která mluví jen o mezerách a uvozovkách kolem kódu; hlavička je užší, kódu neodporuje. Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

<a id="symbol-3c7b34578613eb2a"></a>
#### 7.5 Odešle se vyčištěný kód a e-mail čeká na přihlašovací stránce

**ID:** `SYMBOL-3c7b34578613eb2a` · **Volání `testWidgets`:** ř. 169 · **Callback:** `170–183` · **Původní název:** `4b) posílá se vyčištěný kód + 5) e-mail čeká na přihlášení`

**Příprava:** Registrace stubovaná na úspěch; kód obklopený mezerami a typografickými uvozovkami.

**Požadovaný assert contract:** `register` proběhl jednou se syntetickým e-mailem, heslem a vyčištěným kódem a `LoginEmailPrefill.vyzvednout()` vrátí tento e-mail.

**Meze:** Navigace na přihlašovací stránku se nesleduje. Viz přijatá reference [`LoginEmailPrefill`](../mobile/prihlaseni-obrazovka.md#symbol-04c4391faf503ead). Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

<a id="symbol-c551f2fe4033f6cb"></a>
#### 7.6 Nově otevřená přihlašovací stránka převezme e-mail a schránku vyprázdní

**ID:** `SYMBOL-c551f2fe4033f6cb` · **Volání `testWidgets`:** ř. 202 · **Callback:** `202–210` · **Skupina:** [`main.@group:1`](#symbol-90eb83c014a2f912) · **Původní název:** `nově otevřená stránka`

**Příprava:** `LoginEmailPrefill.nastav` se syntetickým e-mailem obklopeným mezerami, pak `LoginPage` a [`main.@group:1.usadit`](#symbol-f4ebc2ddb691728d).

**Požadovaný assert contract:** Oříznutý e-mail je na stránce právě jednou a `vyzvednout()` pak vrátí `null`.

**Meze:** Že je e-mail přímo v poli formuláře, se ověřuje jen nálezem textu. Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

<a id="symbol-21ebd33b616257f2"></a>
#### 7.7 Už otevřená přihlašovací stránka převezme e-mail nastavený později

**ID:** `SYMBOL-21ebd33b616257f2` · **Volání `testWidgets`:** ř. 212 · **Callback:** `212–221` · **Skupina:** [`main.@group:1`](#symbol-90eb83c014a2f912) · **Původní název:** `už otevřená stránka (návrat z registrace)`

**Příprava:** `LoginPage` a [`main.@group:1.usadit`](#symbol-f4ebc2ddb691728d) bez e-mailu, pak `nastav` a `pump`.

**Požadovaný assert contract:** Před nastavením syntetický e-mail na stránce není, po něm je právě jednou.

**Meze:** Návrat z registrace přes `go('/login')` uvádí jen název a hlavička; router se nespouští. Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

<a id="symbol-1b47d354347ef305"></a>
#### 7.8 Bez registrace se nic nepředvyplní

**ID:** `SYMBOL-1b47d354347ef305` · **Volání `testWidgets`:** ř. 223 · **Callback:** `223–228` · **Skupina:** [`main.@group:1`](#symbol-90eb83c014a2f912) · **Původní název:** `bez registrace se nic nepředvyplní`

**Příprava:** `LoginPage` a [`main.@group:1.usadit`](#symbol-f4ebc2ddb691728d) bez nastaveného e-mailu.

**Požadovaný assert contract:** První `TextFormField` má prázdný text kontroléru, nebo kontrolér chybí.

**Meze:** Kontroluje se jen první pole formuláře. Vazba: případ ověřuje hlášky a odeslání formuláře registrace nebo předvyplnění e-mailu; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-cd063b57977c7993"></a>
#### `_MockAuthApi`

**ID:** `SYMBOL-cd063b57977c7993` · **Umístění:** `43` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující [`AuthApi`](../mobile/prihlaseni.md#symbol-0b3ac7e143c1d853). Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-4de32e0b1194a45c), [`main.@setUp:1`](#symbol-178fc9672c32bf3c).

<a id="symbol-161edc7261de7feb"></a>
#### `_MockAuthRepository`

**ID:** `SYMBOL-161edc7261de7feb` · **Umístění:** `45` · **Role:** atrapa nebo třída na oko

Atrapa `mocktail` implementující `AuthRepository`. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:1.@setUp:1`](#symbol-9a2821f80f2edf55).

<a id="symbol-202be8db19bdfed1"></a>
#### `_chyba`

**ID:** `SYMBOL-202be8db19bdfed1` · **Umístění:** `49–60` · **Role:** pomocná definice

Vrátí `DioException` typu `badResponse` pro cestu `/api/v1/auth/register` s odpovědí se zadaným stavem a daty. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 7.1, 7.2).

<a id="symbol-3283bce1de72a60c"></a>
#### `_host`

**ID:** `SYMBOL-3283bce1de72a60c` · **Umístění:** `62–67` · **Role:** pomocná definice

Obalí widget do `MaterialApp` s českou lokalizací a delegáty `AppLocalizations`. Podle výskytu jména ve zdroji ho používá 7 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.5, 7.6, 7.7, 7.8).

<a id="symbol-4de32e0b1194a45c"></a>
#### `main`

**ID:** `SYMBOL-4de32e0b1194a45c` · **Umístění:** `69–230` · **Role:** registrační kořen

Registrační kořen: deklaruje atrapu API. Lokální `void main()` registruje `setUp`, `tearDown`, 1 skupinu a 5 případů na nejvyšší úrovni a definuje lokální funkce [`main.registerOdpovi`](#symbol-d59e4a043d5b02c1), [`main.vyplnitAOdeslat`](#symbol-4e0cdf76e473cfa4); volajícím je testovací framework.

<a id="symbol-178fc9672c32bf3c"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-178fc9672c32bf3c` · **Volání:** ř. 72 · **Umístění:** `72–78` · **Role:** registrační kořen

Před každým případem vynuluje `GetIt`, založí [`_MockAuthApi`](#symbol-cd063b57977c7993), zaregistruje ji jako `AuthApi` a vyprázdní statickou schránku voláním `LoginEmailPrefill.vyzvednout()`.

<a id="symbol-4e9d80b48b183379"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-4e9d80b48b183379` · **Volání:** ř. 80 · **Umístění:** `80` · **Role:** registrační kořen

Po každém případu vynuluje `GetIt`.

<a id="symbol-d59e4a043d5b02c1"></a>
#### `main.registerOdpovi`

**ID:** `SYMBOL-d59e4a043d5b02c1` · **Umístění:** `82–90` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-4de32e0b1194a45c)

Lokální helper: stubuje `register` atrapy API s libovolným e-mailem, heslem a zvacím kódem tak, že vrátí výsledek předané funkce. Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.5).

<a id="symbol-4e0cdf76e473cfa4"></a>
#### `main.vyplnitAOdeslat`

**ID:** `SYMBOL-4e0cdf76e473cfa4` · **Umístění:** `92–102` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-4de32e0b1194a45c)

Lokální helper: do polí formuláře podle pořadí vepíše syntetický e-mail, syntetické heslo do pole hesla i potvrzení a předaný kód (výchozí prázdný), posune tlačítko `Vytvořit účet` do viditelné oblasti, klepne a počká na `pumpAndSettle`. Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.5).

<a id="symbol-90eb83c014a2f912"></a>
#### `main.@group:1`

**ID:** `SYMBOL-90eb83c014a2f912` · **Volání:** ř. 185 · **Umístění:** `185–229` · **Role:** registrační kořen

Skupina `6) přihlašovací stránka převezme e-mail` registruje `setUp` a 3 případy (č. 7.6, 7.7, 7.8) a definuje lokální funkci [`main.@group:1.usadit`](#symbol-f4ebc2ddb691728d).

<a id="symbol-9a2821f80f2edf55"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-9a2821f80f2edf55` · **Volání:** ř. 186 · **Umístění:** `186–195` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné mockované předvolby, zaregistruje atrapu [`_MockAuthRepository`](#symbol-161edc7261de7feb) se stuby `tryAutoLogin` a `isAuthenticated` vracejícími `false` a `UserSettingsService` z `createMockUserSettingsService()` (sdílený testový pomocník, v tomto balíku nečtený).

<a id="symbol-f4ebc2ddb691728d"></a>
#### `main.@group:1.usadit`

**ID:** `SYMBOL-f4ebc2ddb691728d` · **Umístění:** `197–200` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-90eb83c014a2f912)

Lokální helper skupiny: zavolá `pump` a pak `pump` se 100 ms. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 7.6, 7.7, 7.8).

## Modul 8: `kdo_potvrdil_sdileni_2026_09_23_test.dart`

**Zdroj:** `mobile/test/presentation/export/kdo_potvrdil_sdileni_2026_09_23_test.dart`

Skupina [`main.@group:1`](#symbol-a108b8d8811bb132) volá čistou funkci [`buildGenerateBodyForDecision`](../mobile/report-nepouzivane-zdroje.md#symbol-7e13de4d161d7af0) s rozhodnutím `include`, prázdným seznamem a potvrzeným sdílením; skupina [`main.@group:2`](#symbol-5fc20d2e56bddd6b) čte zdrojové soubory aplikace jako text přes [`_kodBezKomentaru`](#symbol-611e68358bce7cee) relativně k pracovnímu adresáři `mobile`. Hlavička souboru (ř. 1–19) popisuje, proč tělo `POST /export/generate` nese verzi aplikace u potvrzení sdílení.

### Dohledatelné test cases

<a id="symbol-a058aea7799edfd8"></a>
#### 8.1 Verze aplikace jde s potvrzením sdílení

**ID:** `SYMBOL-a058aea7799edfd8` · **Volání `test`:** ř. 33 · **Callback:** `33–42` · **Skupina:** [`main.@group:1`](#symbol-a108b8d8811bb132) · **Původní název:** `verze appky jde s potvrzením`

**Příprava:** Verze klienta `1.9.2+17`.

**Požadovaný assert contract:** `sharing_acknowledged` je `true` a `sharing_ack_client` je `1.9.2+17`.

**Meze:** Odkud aplikace verzi bere, se zde nezkouší; textovou kontrolu zdroje dělá skupina [`main.@group:2`](#symbol-5fc20d2e56bddd6b). Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-ef1c506df64bc7d0"></a>
#### 8.2 Neznámá verze: pole se vynechá a potvrzení zůstane

**ID:** `SYMBOL-ef1c506df64bc7d0` · **Volání `test`:** ř. 44 · **Callback:** `44–56` · **Skupina:** [`main.@group:1`](#symbol-a108b8d8811bb132) · **Původní název:** `neznámá verze ⇒ pole se VYNECHÁ, ⛔ ne „unknown"`

**Příprava:** `clientVersion: null`.

**Požadovaný assert contract:** Tělo neobsahuje `sharing_ack_client` a `sharing_acknowledged` je `true`.

**Meze:** Že server z chybějícího pole udělá NULL, uvádí jen komentář; server se nevolá. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-c75381ef5e757951"></a>
#### 8.3 Prázdná verze: pole se vynechá

**ID:** `SYMBOL-c75381ef5e757951` · **Volání `test`:** ř. 58 · **Callback:** `58–69` · **Skupina:** [`main.@group:1`](#symbol-a108b8d8811bb132) · **Původní název:** `prázdná verze ⇒ pole se VYNECHÁ`

**Příprava:** Cyklus přes verzi jako prázdný řetězec a jako řetězec jen z mezer.

**Požadovaný assert contract:** V žádném průchodu tělo neobsahuje `sharing_ack_client`.

**Meze:** Jiné neplatné tvary verze se nezkoušejí. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-7992a84515165b0b"></a>
#### 8.4 Bez parametru verze je tělo jako dřív

**ID:** `SYMBOL-7992a84515165b0b` · **Volání `test`:** ř. 71 · **Callback:** `71–78` · **Skupina:** [`main.@group:1`](#symbol-a108b8d8811bb132) · **Původní název:** `bez parametru je tělo na drátě jako dřív (zpětná kompatibilita)`

**Příprava:** Volání bez `clientVersion`.

**Požadovaný assert contract:** Seznam klíčů těla je přesně `[sharing_acknowledged]`.

**Meze:** Zpětná kompatibilita se serverem se neověřuje. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-90709beec195557b"></a>
#### 8.5 Text zdroje exportní obrazovky obsahuje `DeviceContext.instance.resolve()`, `app_version` a `clientVersion:`

**ID:** `SYMBOL-90709beec195557b` · **Volání `test`:** ř. 82 · **Callback:** `82–94` · **Skupina:** [`main.@group:2`](#symbol-5fc20d2e56bddd6b) · **Původní název:** `export_page bere verzi z DeviceContext.instance.resolve()`

**Příprava:** [`_kodBezKomentaru`](#symbol-611e68358bce7cee) nad `lib/presentation/pages/export/export_page.dart`.

**Požadovaný assert contract:** Text obsahuje `DeviceContext.instance.resolve()`, `device?['app_version']` a `clientVersion:`.

**Meze:** Textová kontrola zdroje, ne běh; že se verze skutečně předá do těla, se neověřuje. Podle přijaté reference [`_ExportPageState._generateReport`](../mobile/export-obrazovka.md#symbol-64e466ff31005118) obrazovka čeká na `DeviceContext` a předá řetězcovou `app_version`. Hlavička souboru jmenuje jako zdroj verze [`DeviceContext.knownAppVersion`](../mobile/kontext-zarizeni.md#symbol-17e26a501234f872), aserce ale hledají [`DeviceContext.resolve`](../mobile/kontext-zarizeni.md#symbol-c040d132ef7028a5) přes `instance`; platí kód (FIND-D3-1530). Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

<a id="symbol-ad0ac3ac587c7096"></a>
#### 8.6 Text zdroje služby na pozadí obsahuje `DeviceContext.instance.resolve()` a předání `app_version` do tepu

**ID:** `SYMBOL-ad0ac3ac587c7096` · **Volání `test`:** ř. 96 · **Callback:** `96–105` · **Skupina:** [`main.@group:2`](#symbol-5fc20d2e56bddd6b) · **Původní název:** `heartbeat používá tentýž zdroj (vzor, ze kterého export čerpá)`

**Příprava:** [`_kodBezKomentaru`](#symbol-611e68358bce7cee) nad `lib/core/services/background_cgm_service.dart`.

**Požadovaný assert contract:** Text obsahuje `DeviceContext.instance.resolve()` a `appVersion: typed<String>(device?['app_version'])`.

**Meze:** Textová kontrola zdroje; že jde za běhu o tentýž řetězec, se neověřuje. Vazba: případ čte zdrojový soubor jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-611e68358bce7cee"></a>
#### `_kodBezKomentaru`

**ID:** `SYMBOL-611e68358bce7cee` · **Umístění:** `25–29` · **Role:** pomocná definice

Přečte soubor s relativní cestou a vrátí text bez řádků, které po odsazení začínají `//`. Komentáře za kódem na řádku ani blokové komentáře neodstraňuje. Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 8.5, 8.6).

<a id="symbol-867bb4d283433932"></a>
#### `main`

**ID:** `SYMBOL-867bb4d283433932` · **Umístění:** `31–107` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-a108b8d8811bb132"></a>
#### `main.@group:1`

**ID:** `SYMBOL-a108b8d8811bb132` · **Volání:** ř. 32 · **Umístění:** `32–79` · **Role:** registrační kořen

Skupina `sharing_ack_client v těle požadavku` registruje 4 případy (č. 8.1, 8.2, 8.3, 8.4).

<a id="symbol-5fc20d2e56bddd6b"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5fc20d2e56bddd6b` · **Volání:** ř. 81 · **Umístění:** `81–106` · **Role:** registrační kořen

Skupina `⭐ tentýž zdroj verze jako heartbeat` registruje 2 případy (č. 8.5, 8.6).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-83f3dafe34b79faf"></a>`SYMBOL-83f3dafe34b79faf` · 77 | `main.@group:1.@test:1.@where:1`, filtr `where` | [případ 1.1 `main.@group:1.@test:1`](#symbol-ebe997eb9fa1eb00) | Ponechá záznamy z [`_walk`](#symbol-07fce3f386d3e7be), jejichž hodnota je `double`. |
| <a id="symbol-554124de847eddfb"></a>`SYMBOL-554124de847eddfb` · 78 | `main.@group:1.@test:1.@map:1`, projekce `map` | [případ 1.1 `main.@group:1.@test:1`](#symbol-ebe997eb9fa1eb00) | Ze záznamu vezme cestu (klíč). |
| <a id="symbol-9b496e86876290c3"></a>`SYMBOL-9b496e86876290c3` · 104 | `main.@group:1.@test:2.@where:1`, filtr `where` | [případ 1.2 `main.@group:1.@test:2`](#symbol-b05f4506b278383e) | Ponechá klíče payloadu, které obsahují `threshold`. |
| <a id="symbol-5472488395c62c3e"></a>`SYMBOL-5472488395c62c3e` · 55 | `main.@setUp:1.@when:1`, stub `when` | [registrace `main.@setUp:1`](#symbol-fa1b467d12e3c5cb) | Zachytí `putAll` s libovolnou sadou. |
| <a id="symbol-cbebfd5b3d0fb7fd"></a>`SYMBOL-cbebfd5b3d0fb7fd` · 55–67 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-fa1b467d12e3c5cb) | Zkopíruje sadu z prvního argumentu, poprvé dokončí `putOdeslan`, počká na `pustitPut`, každou relaci podle `client_session_id` označí jako živou, přidá `PUT` do pořadí a vrátí prázdný seznam. |
| <a id="symbol-ef948befc1f3ad55"></a>`SYMBOL-ef948befc1f3ad55` · 68 | `main.@setUp:1.@when:2`, stub `when` | [registrace `main.@setUp:1`](#symbol-fa1b467d12e3c5cb) | Zachytí `delete` s libovolným id. |
| <a id="symbol-cfb3702457540fac"></a>`SYMBOL-cfb3702457540fac` · 68–71 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-fa1b467d12e3c5cb) | Označí relaci s předaným id jako smazanou a přidá `DELETE` do pořadí. |
| <a id="symbol-bbe96029358d936b"></a>`SYMBOL-bbe96029358d936b` · 96 | `main.@test:1.@where:1`, filtr `where` | [případ 2.1 `main.@test:1`](#symbol-85a37ecbe865bc8c) | Ponechá hodnoty atrapy serveru, které značí živou relaci. |
| <a id="symbol-269cb5464a45f138"></a>`SYMBOL-269cb5464a45f138` · 125 | `main.@test:3.@then:1`, pokračování `then` | [případ 2.3 `main.@test:3`](#symbol-151a463d9b989904) | Po dokončení `push()` nastaví `hotovo` na `true`. |
| <a id="symbol-bb0280d3155b623a"></a>`SYMBOL-bb0280d3155b623a` · 318 | `main.@group:5.@test:1.@where:1`, filtr `where` | [případ 3.10 `main.@group:5.@test:1`](#symbol-5c4a3edebcd752c6) | Ponechá hodnoty klíčů, které nejsou v množině zařazených. |
| <a id="symbol-33eb53c2d702c67a"></a>`SYMBOL-33eb53c2d702c67a` · 345 | `main.@group:5.@test:3.@where:1`, filtr `where` | [případ 3.12 `main.@group:5.@test:3`](#symbol-38b3702bcca27fe9) | Ponechá klíče začínající předponou předchozí hodnoty alarmu. |
| <a id="symbol-2d44d85ed6cacea5"></a>`SYMBOL-2d44d85ed6cacea5` · 360 | `_vsechnyPrefKeys.@where:1`, filtr `where` | [helper `_vsechnyPrefKeys`](#symbol-8e6cd9be6110bd68) | Ponechá řádky, které po odsazení nezačínají `//`. |
| <a id="symbol-4c619c7e35bed4bd"></a>`SYMBOL-4c619c7e35bed4bd` · 365 | `_vsechnyPrefKeys.@map:1`, projekce `map` | [helper `_vsechnyPrefKeys`](#symbol-8e6cd9be6110bd68) | Ze shody vezme první skupinu, tedy hodnotu literálu. |
| <a id="symbol-83142606653d46ff"></a>`SYMBOL-83142606653d46ff` · 82 | `main.@group:1.@setUp:1.@when:1`, stub `when` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Zachytí `isLoggedInWithin(_okno)` atrapy úložiště. |
| <a id="symbol-a00fd9fb5066b3b3"></a>`SYMBOL-a00fd9fb5066b3b3` · 82 | `main.@group:1.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Asynchronně vrátí `true`. |
| <a id="symbol-7d64af4ca491f877"></a>`SYMBOL-7d64af4ca491f877` · 83 | `main.@group:1.@setUp:1.@when:2`, stub `when` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Zachytí `clearAll` atrapy úložiště. |
| <a id="symbol-3958f819f8cfa2f4"></a>`SYMBOL-3958f819f8cfa2f4` · 83 | `main.@group:1.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-594f62802c1aa05c"></a>`SYMBOL-594f62802c1aa05c` · 84 | `main.@group:1.@setUp:1.@when:3`, stub `when` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Zachytí `saveAccessToken` s libovolným tokenem. |
| <a id="symbol-351934f7939bd002"></a>`SYMBOL-351934f7939bd002` · 84 | `main.@group:1.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-80b8073738ceb4a4"></a>`SYMBOL-80b8073738ceb4a4` · 85 | `main.@group:1.@setUp:1.@when:4`, stub `when` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Zachytí `deleteAll` atrapy cookie jaru. |
| <a id="symbol-34fe5d9a7e95fef8"></a>`SYMBOL-34fe5d9a7e95fef8` · 85 | `main.@group:1.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-cfa3ac0a9a4de44c) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-f9a95e3bbb674e49"></a>`SYMBOL-f9a95e3bbb674e49` · 98 | `main.@group:1.@test:1.@when:1`, stub `when` | [případ 4.1 `main.@group:1.@test:1`](#symbol-afcb71b8695032dd) | Zachytí `refresh`; stub pak vyhodí timeout z [`_timeout`](#symbol-b2d1afc1bf00f50c). |
| <a id="symbol-585bb6078411c031"></a>`SYMBOL-585bb6078411c031` · 103 | `main.@group:1.@test:1.@verify:1`, ověření `verify` | [případ 4.1 `main.@group:1.@test:1`](#symbol-afcb71b8695032dd) | Volání `refresh` (počet 2). |
| <a id="symbol-525b0a82380d2e65"></a>`SYMBOL-525b0a82380d2e65` · 104 | `main.@group:1.@test:1.@verifyNever:1`, ověření `verifyNever` | [případ 4.1 `main.@group:1.@test:1`](#symbol-afcb71b8695032dd) | `clearAll` se nevolal. |
| <a id="symbol-ddeb6f4dc53c0b38"></a>`SYMBOL-ddeb6f4dc53c0b38` · 105 | `main.@group:1.@test:1.@verifyNever:2`, ověření `verifyNever` | [případ 4.1 `main.@group:1.@test:1`](#symbol-afcb71b8695032dd) | `deleteAll` se nevolal. |
| <a id="symbol-9e20e4b19a1883b6"></a>`SYMBOL-9e20e4b19a1883b6` · 114 | `main.@group:1.@test:2.@when:1`, stub `when` | [případ 4.2 `main.@group:1.@test:2`](#symbol-8c0e82c8e17beaf4) | Zachytí `refresh`; stub pak vyhodí odmítnutí 503. |
| <a id="symbol-9fdc41226b5a9101"></a>`SYMBOL-9fdc41226b5a9101` · 119 | `main.@group:1.@test:2.@verifyNever:1`, ověření `verifyNever` | [případ 4.2 `main.@group:1.@test:2`](#symbol-8c0e82c8e17beaf4) | `clearAll` se nevolal. |
| <a id="symbol-10523dc5ac2ab112"></a>`SYMBOL-10523dc5ac2ab112` · 120 | `main.@group:1.@test:2.@verifyNever:2`, ověření `verifyNever` | [případ 4.2 `main.@group:1.@test:2`](#symbol-8c0e82c8e17beaf4) | `deleteAll` se nevolal. |
| <a id="symbol-18cc7d4ead0614b3"></a>`SYMBOL-18cc7d4ead0614b3` · 126 | `main.@group:1.@test:3.@when:1`, stub `when` | [případ 4.3 `main.@group:1.@test:3`](#symbol-a52c88d0acf06884) | Zachytí `refresh`. |
| <a id="symbol-1ae53205876706ce"></a>`SYMBOL-1ae53205876706ce` · 126–129 | `main.@group:1.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.3 `main.@group:1.@test:3`](#symbol-a52c88d0acf06884) | Zvýší počítadlo volání a vrátí chybový `Future`: při prvním volání odmítnutí 401, jinak timeout. |
| <a id="symbol-8154889ff47934e5"></a>`SYMBOL-8154889ff47934e5` · 134 | `main.@group:1.@test:3.@verifyNever:1`, ověření `verifyNever` | [případ 4.3 `main.@group:1.@test:3`](#symbol-a52c88d0acf06884) | `clearAll` se nevolal. |
| <a id="symbol-fa455f6dc9f5c99f"></a>`SYMBOL-fa455f6dc9f5c99f` · 139 | `main.@group:1.@test:4.@when:1`, stub `when` | [případ 4.4 `main.@group:1.@test:4`](#symbol-3f17b750166e802e) | Zachytí `refresh`; stub pak vyhodí odmítnutí 401. |
| <a id="symbol-951b3929fc0e3d6f"></a>`SYMBOL-951b3929fc0e3d6f` · 144 | `main.@group:1.@test:4.@verify:1`, ověření `verify` | [případ 4.4 `main.@group:1.@test:4`](#symbol-3f17b750166e802e) | Volání `clearAll` (počet 1). |
| <a id="symbol-7cccb22411d70d86"></a>`SYMBOL-7cccb22411d70d86` · 145 | `main.@group:1.@test:4.@verify:2`, ověření `verify` | [případ 4.4 `main.@group:1.@test:4`](#symbol-3f17b750166e802e) | Volání `deleteAll` (počet 1). |
| <a id="symbol-e68208a44c9134d9"></a>`SYMBOL-e68208a44c9134d9` · 150 | `main.@group:1.@test:5.@when:1`, stub `when` | [případ 4.5 `main.@group:1.@test:5`](#symbol-89c139325537a116) | Zachytí `refresh`; stub pak vyhodí odmítnutí 403. |
| <a id="symbol-0eaa7f70c56877e7"></a>`SYMBOL-0eaa7f70c56877e7` · 154 | `main.@group:1.@test:5.@verify:1`, ověření `verify` | [případ 4.5 `main.@group:1.@test:5`](#symbol-89c139325537a116) | Volání `clearAll` (počet 1). |
| <a id="symbol-7b266fef3d86dab7"></a>`SYMBOL-7b266fef3d86dab7` · 164 | `main.@group:1.@test:6.@when:1`, stub `when` | [případ 4.6 `main.@group:1.@test:6`](#symbol-45fac7356be98672) | Zachytí `refresh`. |
| <a id="symbol-1f174b59b9e6a4d1"></a>`SYMBOL-1f174b59b9e6a4d1` · 164–171 | `main.@group:1.@test:6.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.6 `main.@group:1.@test:6`](#symbol-45fac7356be98672) | Zvýší počítadlo; při prvním volání dokončí `zavolano` a vrátí držený `Future`, jinak chybu 401. |
| <a id="symbol-6ca0604e1e4db6d8"></a>`SYMBOL-6ca0604e1e4db6d8` · 173–176 | `main.@group:1.@test:6.@when:2`, stub `when` | [případ 4.6 `main.@group:1.@test:6`](#symbol-45fac7356be98672) | Zachytí `login` atrapy API s libovolným e-mailem a heslem. |
| <a id="symbol-8c01ff08e099ddbe"></a>`SYMBOL-8c01ff08e099ddbe` · 177 | `main.@group:1.@test:6.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.6 `main.@group:1.@test:6`](#symbol-45fac7356be98672) | Asynchronně vrátí nový syntetický token (neopisuje se). |
| <a id="symbol-906bb1a57e21444f"></a>`SYMBOL-906bb1a57e21444f` · 185 | `main.@group:1.@test:6.@verify:1`, ověření `verify` | [případ 4.6 `main.@group:1.@test:6`](#symbol-45fac7356be98672) | Volání `saveAccessToken` s novým tokenem (počet 1). |
| <a id="symbol-b3d2c351c29e3e65"></a>`SYMBOL-b3d2c351c29e3e65` · 186 | `main.@group:1.@test:6.@verifyNever:1`, ověření `verifyNever` | [případ 4.6 `main.@group:1.@test:6`](#symbol-45fac7356be98672) | `clearAll` se nevolal. |
| <a id="symbol-a992d4b5560bf918"></a>`SYMBOL-a992d4b5560bf918` · 187 | `main.@group:1.@test:6.@verifyNever:2`, ověření `verifyNever` | [případ 4.6 `main.@group:1.@test:6`](#symbol-45fac7356be98672) | `deleteAll` se nevolal. |
| <a id="symbol-5f9e81f30888e56b"></a>`SYMBOL-5f9e81f30888e56b` · 194 | `main.@group:1.@test:7.@when:1`, stub `when` | [případ 4.7 `main.@group:1.@test:7`](#symbol-186c0a927645d267) | Zachytí `refresh`. |
| <a id="symbol-04bfacadaa33739a"></a>`SYMBOL-04bfacadaa33739a` · 194–197 | `main.@group:1.@test:7.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.7 `main.@group:1.@test:7`](#symbol-186c0a927645d267) | Dokončí `zavolano` a vrátí držený `Future`. |
| <a id="symbol-d7c63b456e9d4d1f"></a>`SYMBOL-d7c63b456e9d4d1f` · 199–202 | `main.@group:1.@test:7.@when:2`, stub `when` | [případ 4.7 `main.@group:1.@test:7`](#symbol-186c0a927645d267) | Zachytí `login` atrapy API s libovolným e-mailem a heslem. |
| <a id="symbol-2632653c4125b1e6"></a>`SYMBOL-2632653c4125b1e6` · 203 | `main.@group:1.@test:7.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.7 `main.@group:1.@test:7`](#symbol-186c0a927645d267) | Asynchronně vrátí nový syntetický token (neopisuje se). |
| <a id="symbol-1ea32f75d306c2da"></a>`SYMBOL-1ea32f75d306c2da` · 211 | `main.@group:1.@test:7.@verifyNever:1`, ověření `verifyNever` | [případ 4.7 `main.@group:1.@test:7`](#symbol-186c0a927645d267) | `saveAccessToken` se starým syntetickým tokenem se nevolal. |
| <a id="symbol-4bb12b4b960fb5ac"></a>`SYMBOL-4bb12b4b960fb5ac` · 229 | `main.@group:2.@test:1.@when:1`, stub `when` | [případ 4.8 `main.@group:2.@test:1`](#symbol-ce06137fc522fcf1) | Zachytí `login` se syntetickým e-mailem a heslem (neopisují se). |
| <a id="symbol-6f22ca92cba9a4ec"></a>`SYMBOL-6f22ca92cba9a4ec` · 230 | `main.@group:2.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.8 `main.@group:2.@test:1`](#symbol-ce06137fc522fcf1) | Asynchronně vrátí syntetický token. |
| <a id="symbol-fcf348a402d3670d"></a>`SYMBOL-fcf348a402d3670d` · 231 | `main.@group:2.@test:1.@when:2`, stub `when` | [případ 4.8 `main.@group:2.@test:1`](#symbol-ce06137fc522fcf1) | Zachytí `saveAccessToken` s tímto tokenem. |
| <a id="symbol-f962911581ef4a6d"></a>`SYMBOL-f962911581ef4a6d` · 231 | `main.@group:2.@test:1.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.8 `main.@group:2.@test:1`](#symbol-ce06137fc522fcf1) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-6e82d349c451e256"></a>`SYMBOL-6e82d349c451e256` · 247 | `main.@group:2.@test:2.@when:1`, stub `when` | [případ 4.9 `main.@group:2.@test:2`](#symbol-4192e5cdc03c0f57) | Zachytí `getAccessToken`. |
| <a id="symbol-6f3a5511ac422ed6"></a>`SYMBOL-6f3a5511ac422ed6` · 247 | `main.@group:2.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.9 `main.@group:2.@test:2`](#symbol-4192e5cdc03c0f57) | Asynchronně vrátí `null`. |
| <a id="symbol-27132dd757d71a58"></a>`SYMBOL-27132dd757d71a58` · 248 | `main.@group:2.@test:2.@when:2`, stub `when` | [případ 4.9 `main.@group:2.@test:2`](#symbol-4192e5cdc03c0f57) | Zachytí `clearAll`. |
| <a id="symbol-e8576748efe7f764"></a>`SYMBOL-e8576748efe7f764` · 248 | `main.@group:2.@test:2.@thenAnswer:2`, odpověď `thenAnswer` | [případ 4.9 `main.@group:2.@test:2`](#symbol-4192e5cdc03c0f57) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-de47ab0bd1802d78"></a>`SYMBOL-de47ab0bd1802d78` · 249 | `main.@group:2.@test:2.@when:3`, stub `when` | [případ 4.9 `main.@group:2.@test:2`](#symbol-4192e5cdc03c0f57) | Zachytí `deleteAll` cookie jaru. |
| <a id="symbol-c5b76caf5f5723db"></a>`SYMBOL-c5b76caf5f5723db` · 249 | `main.@group:2.@test:2.@thenAnswer:3`, odpověď `thenAnswer` | [případ 4.9 `main.@group:2.@test:2`](#symbol-4192e5cdc03c0f57) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-7749bbaf79d6d3c8"></a>`SYMBOL-7749bbaf79d6d3c8` · 278 | `main.@group:2.@test:4.@addTearDown:1`, úklid `addTearDown` | [případ 4.11 `main.@group:2.@test:4`](#symbol-d56165d9a9f9c94e) | Odebere posluchače [`main.@group:2.@test:4.posluchac`](#symbol-42e34a7473c53485) z `generationListenable`. |
| <a id="symbol-388e8bf36149f13f"></a>`SYMBOL-388e8bf36149f13f` · 303 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` ke stubu `getSensorType` | [registrace `main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06) | Asynchronně vrátí typ senzoru `libre2plus`. |
| <a id="symbol-04067f870052d573"></a>`SYMBOL-04067f870052d573` · 304 | `main.@group:3.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` ke stubu `getPenType` | [registrace `main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06) | Asynchronně vrátí typ pera `novopen6`. |
| <a id="symbol-0e2c27183df00759"></a>`SYMBOL-0e2c27183df00759` · 305 | `main.@group:3.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` ke stubu `getGlucoseUnit` | [registrace `main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06) | Asynchronně vrátí jednotku `mmol/L`. |
| <a id="symbol-1ceb17830b87bddc"></a>`SYMBOL-1ceb17830b87bddc` · 306 | `main.@group:3.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` ke stubu `getSensorTypeRaw` | [registrace `main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06) | Asynchronně vrátí typ senzoru `libre2plus`. |
| <a id="symbol-3253788cd553bc72"></a>`SYMBOL-3253788cd553bc72` · 307 | `main.@group:3.@setUp:1.@thenAnswer:5`, odpověď `thenAnswer` ke stubu `getPenTypeRaw` | [registrace `main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06) | Asynchronně vrátí typ pera `novopen6`. |
| <a id="symbol-ee9f0d37311bcd91"></a>`SYMBOL-ee9f0d37311bcd91` · 308 | `main.@group:3.@setUp:1.@thenAnswer:6`, odpověď `thenAnswer` ke stubu `getGlucoseUnitRaw` | [registrace `main.@group:3.@setUp:1`](#symbol-e067b25a9a987c06) | Asynchronně vrátí jednotku `mmol/L`. |
| <a id="symbol-3332b52c8e067594"></a>`SYMBOL-3332b52c8e067594` · 332–335 | `main.@group:3.@test:1.@callback:1`, položka seznamu odpovědí | [případ 4.12 `main.@group:3.@test:1`](#symbol-711d7041753fc5e9) | První odpověď: dokončí `zavolano` a vrátí držený `Future`. |
| <a id="symbol-dddf8290a2c29966"></a>`SYMBOL-dddf8290a2c29966` · 336–339 | `main.@group:3.@test:1.@callback:2`, položka seznamu odpovědí | [případ 4.12 `main.@group:3.@test:1`](#symbol-711d7041753fc5e9) | Druhá odpověď: asynchronně vrátí nastavení z [`_nastaveni`](#symbol-c98a8a033ed72223) se zapnutým dolním alarmem a prahem 4,2. |
| <a id="symbol-cfe9edc59b59a8ba"></a>`SYMBOL-cfe9edc59b59a8ba` · 341 | `main.@group:3.@test:1.@when:1`, stub `when` | [případ 4.12 `main.@group:3.@test:1`](#symbol-711d7041753fc5e9) | Zachytí `dio.get` s libovolnou cestou. |
| <a id="symbol-3d41734e4bd416c6"></a>`SYMBOL-3d41734e4bd416c6` · 342 | `main.@group:3.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.12 `main.@group:3.@test:1`](#symbol-711d7041753fc5e9) | Odebere ze seznamu první zbývající odpověď a zavolá ji. |
| <a id="symbol-2d6775c377c0023c"></a>`SYMBOL-2d6775c377c0023c` · 393–396 | `main.@group:3.@test:2.@callback:1`, položka seznamu odpovědí | [případ 4.13 `main.@group:3.@test:2`](#symbol-01290b78e509a763) | První odpověď: dokončí `zavolano` a vrátí držený `Future`. |
| <a id="symbol-19df5c75a66db2ec"></a>`SYMBOL-19df5c75a66db2ec` · 397 | `main.@group:3.@test:2.@callback:2`, položka seznamu odpovědí | [případ 4.13 `main.@group:3.@test:2`](#symbol-01290b78e509a763) | Druhá odpověď: asynchronně vrátí nastavení z [`_nastaveni`](#symbol-c98a8a033ed72223) s prahem 4,2. |
| <a id="symbol-7f8d2b7ba2792bad"></a>`SYMBOL-7f8d2b7ba2792bad` · 399 | `main.@group:3.@test:2.@when:1`, stub `when` | [případ 4.13 `main.@group:3.@test:2`](#symbol-01290b78e509a763) | Zachytí `dio.get` s libovolnou cestou. |
| <a id="symbol-90705a90a4d15fdf"></a>`SYMBOL-90705a90a4d15fdf` · 400 | `main.@group:3.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.13 `main.@group:3.@test:2`](#symbol-01290b78e509a763) | Odebere ze seznamu první zbývající odpověď a zavolá ji. |
| <a id="symbol-b398d607650911c9"></a>`SYMBOL-b398d607650911c9` · 418 | `main.@group:3.@test:2.@verify:1`, ověření `verify` | [případ 4.13 `main.@group:3.@test:2`](#symbol-01290b78e509a763) | Volání `dio.get` (počet 2). |
| <a id="symbol-c906b43e7f3b8743"></a>`SYMBOL-c906b43e7f3b8743` · 428 | `main.@group:3.@test:3.@when:1`, stub `when` | [případ 4.14 `main.@group:3.@test:3`](#symbol-f37f7a3d16164685) | Zachytí `dio.get` s libovolnou cestou. |
| <a id="symbol-c59b7553f88ffe9c"></a>`SYMBOL-c59b7553f88ffe9c` · 428–431 | `main.@group:3.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.14 `main.@group:3.@test:3`](#symbol-f37f7a3d16164685) | Dokončí `zavolano` a vrátí držený `Future`. |
| <a id="symbol-7fc67f6c76b74800"></a>`SYMBOL-7fc67f6c76b74800` · 454 | `main.@group:3.@test:4.@when:1`, stub `when` | [případ 4.15 `main.@group:3.@test:4`](#symbol-71f785adf47dba81) | Zachytí `dio.get` s libovolnou cestou. |
| <a id="symbol-f5b483d8e8b038d5"></a>`SYMBOL-f5b483d8e8b038d5` · 455 | `main.@group:3.@test:4.@thenAnswer:1`, odpověď `thenAnswer` | [případ 4.15 `main.@group:3.@test:4`](#symbol-71f785adf47dba81) | Asynchronně vrátí nastavení z [`_nastaveni`](#symbol-c98a8a033ed72223) s prahem 3,5. |
| <a id="symbol-38bb8e847196f9ef"></a>`SYMBOL-38bb8e847196f9ef` · 71 | `main.@test:5.@onRequest:1`, interceptor `onRequest` | [případ 5.5 `main.@test:5`](#symbol-f11a6fefe11450c8) | Odmítne požadavek výjimkou `DioException` s jeho volbami. |
| <a id="symbol-43d25e5363748398"></a>`SYMBOL-43d25e5363748398` · 81–89 | `main.@test:6.@onRequest:1`, interceptor `onRequest` | [případ 5.6 `main.@test:6`](#symbol-49a24146ba8b1d2f) | Uloží cestu a parametr `days` a vyřeší požadavek odpovědí 200 s obdobím. |
| <a id="symbol-c2c54ac4d9ff1c97"></a>`SYMBOL-c2c54ac4d9ff1c97` · 97 | `main.@group:1.@test:2.@where:1`, filtr `where` | [případ 6.2 `main.@group:1.@test:2`](#symbol-edb8c3151063c44d) | Ponechá nálezy s číslem menším než serverové minimum. |
| <a id="symbol-0178369efd2cb4fb"></a>`SYMBOL-0178369efd2cb4fb` · 102 | `main.@group:1.@test:2.@map:1`, projekce `map` v interpolaci důvodu | [případ 6.2 `main.@group:1.@test:2`](#symbol-edb8c3151063c44d) | Z nálezu sestaví řádek se souborem a číslem pro text důvodu selhání. |
| <a id="symbol-bbca6ca8bbdaa9d5"></a>`SYMBOL-bbca6ca8bbdaa9d5` · 125 | `main.@group:1.@test:3.@map:1`, projekce `map` | [případ 6.3 `main.@group:1.@test:3`](#symbol-a11ea4dbeeea23f9) | Ze shody čísla vezme celý text čísla. |
| <a id="symbol-292b87f239293b0a"></a>`SYMBOL-292b87f239293b0a` · 84–88 | `main.registerOdpovi.@when:1`, stub `when` | [helper `main.registerOdpovi`](#symbol-d59e4a043d5b02c1) | Zachytí `register` atrapy API s libovolnými pojmenovanými argumenty. |
| <a id="symbol-802985314d19cb63"></a>`SYMBOL-802985314d19cb63` · 89 | `main.registerOdpovi.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.registerOdpovi`](#symbol-d59e4a043d5b02c1) | Zavolá předanou funkci odpovědi. |
| <a id="symbol-779cb18263e099be"></a>`SYMBOL-779cb18263e099be` · 108–121 | `main.@testWidgets:1.@registerOdpovi:1`, odpověď předaná `registerOdpovi` | [případ 7.1 `main.@testWidgets:1`](#symbol-e75782b62c72d9d2) | Asynchronně vyhodí chybu 422 z [`_chyba`](#symbol-202be8db19bdfed1) s tělem popsaným v přípravě. |
| <a id="symbol-fce872c80ce8a33f"></a>`SYMBOL-fce872c80ce8a33f` · 134–137 | `main.@testWidgets:2.@registerOdpovi:1`, odpověď předaná `registerOdpovi` | [případ 7.2 `main.@testWidgets:2`](#symbol-a37a5fc31b8ca24c) | Asynchronně vyhodí chybu 403 z [`_chyba`](#symbol-202be8db19bdfed1) s větou o neplatném kódu. |
| <a id="symbol-afd796d1147fde01"></a>`SYMBOL-afd796d1147fde01` · 147 | `main.@testWidgets:3.@registerOdpovi:1`, odpověď předaná `registerOdpovi` | [případ 7.3 `main.@testWidgets:3`](#symbol-1c23b49ef01d8e65) | Asynchronně skončí bez chyby. |
| <a id="symbol-52f485374b1e63c7"></a>`SYMBOL-52f485374b1e63c7` · 153–157 | `main.@testWidgets:3.@verifyNever:1`, ověření `verifyNever` | [případ 7.3 `main.@testWidgets:3`](#symbol-1c23b49ef01d8e65) | `register` s libovolnými argumenty se nevolal. |
| <a id="symbol-8cc6a2c01c68adfc"></a>`SYMBOL-8cc6a2c01c68adfc` · 171 | `main.@testWidgets:4.@registerOdpovi:1`, odpověď předaná `registerOdpovi` | [případ 7.5 `main.@testWidgets:4`](#symbol-3c7b34578613eb2a) | Asynchronně skončí bez chyby. |
| <a id="symbol-cb4ae78e44c25e61"></a>`SYMBOL-cb4ae78e44c25e61` · 176–180 | `main.@testWidgets:4.@verify:1`, ověření `verify` | [případ 7.5 `main.@testWidgets:4`](#symbol-3c7b34578613eb2a) | Volání `register` se syntetickým e-mailem, heslem a vyčištěným kódem (počet 1). |
| <a id="symbol-92d7c9a1bc22ea1f"></a>`SYMBOL-92d7c9a1bc22ea1f` · 189 | `main.@group:1.@setUp:1.@when:1`, stub `when` | [registrace `main.@group:1.@setUp:1`](#symbol-9a2821f80f2edf55) | Zachytí `tryAutoLogin` atrapy repozitáře. |
| <a id="symbol-7c8c4b9eb3a5e67f"></a>`SYMBOL-7c8c4b9eb3a5e67f` · 189 | `main.@group:1.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-9a2821f80f2edf55) | Asynchronně vrátí `false`. |
| <a id="symbol-a63a4af62d486bc1"></a>`SYMBOL-a63a4af62d486bc1` · 190 | `main.@group:1.@setUp:1.@when:2`, stub `when` | [registrace `main.@group:1.@setUp:1`](#symbol-9a2821f80f2edf55) | Zachytí `isAuthenticated` atrapy repozitáře. |
| <a id="symbol-bb4fb489d5421a1f"></a>`SYMBOL-bb4fb489d5421a1f` · 190 | `main.@group:1.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-9a2821f80f2edf55) | Asynchronně vrátí `false`. |
| <a id="symbol-e56aa267de86e28c"></a>`SYMBOL-e56aa267de86e28c` · 28 | `_kodBezKomentaru.@where:1`, filtr `where` | [helper `_kodBezKomentaru`](#symbol-611e68358bce7cee) | Ponechá řádky, které po odsazení nezačínají `//`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „vždy“, „hned“ nebo „navždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Hlavičky a komentáře o incidentech, auditech, rozhodnutích a stavu před opravou („Dnes: …“, „dnes spadne“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `472c9978d` a u všech osmi souborů se shodují se zmrazeným pinem. Přiřazení všech 230 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/core/constants/pref_keys.dart`, `backend/utils/password_policy.py`, obrazovky v `lib/presentation/pages/auth`, lokalizace `lib/l10n/app_*.arb`, `export_page.dart` a `background_cgm_service.dart`. Nečetl se ani sdílený pomocník `test/helpers/mock_user_settings_service.dart`. Produkční moduly a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
