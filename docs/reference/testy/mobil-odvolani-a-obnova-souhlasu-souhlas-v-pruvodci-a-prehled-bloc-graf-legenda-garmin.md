# Testy mobilu: odvolání a obnova souhlasů, souhlas s propojením v průvodci a přehled (bloc, graf bez prostřiku, legenda vyhlazení, Garmin sloty)

**Vlastník oblasti:** vývoj / testy mobilních souhlasů a přehledu: rozpoznání odmítnutí odvolání ze serveru, potvrzení zastavení sběru, jediná cesta odvolání v UI, obnova souhlasů po změně znění, souhlas s propojením v kroku průvodce, stav přehledu v blocu, graf bez prostřiku, legenda vyhlazení s plochou dotyku a Garmin sloty na přehledu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/consents/odvolani_409_projde_celym_diem_test.dart` | `58ab4baf079a910b4b6893ba6548196c6ed3d56a1519199df081844875c3132f` | 205 |
| `mobile/test/presentation/consents/odvolani_integraci_varuje_predem_test.dart` | `a296ca65420ae537486f29726448353aa13848bb4b969c48753dc0cb4d100a8b` | 155 |
| `mobile/test/presentation/consents/odvolani_ma_jednu_cestu_test.dart` | `1592c30ad38fbba3de1736526853207bc03dacd301413131ca64fdc28f0b3bed` | 174 |
| `mobile/test/presentation/consents/reconsent_test.dart` | `82b8fa5e00c5e5ed87513aa90020e58b9a8699ca7cbeea3a1bac2660348c8287` | 347 |
| `mobile/test/presentation/consents/t1a_souhlas_propojeni_2026_09_29_test.dart` | `436f51ae94828a65e3344eceb42333043b3cfeacddf91561ee7cc014df4080bd` | 338 |
| `mobile/test/presentation/dashboard/b7_graf_bez_prostriku_2026_09_30_test.dart` | `70cee8ddb2ee16a72bbd80a748d5c5983eb9d837c35159ad1d5ff7c5a7e2bb07` | 95 |
| `mobile/test/presentation/dashboard/dashboard_bloc_test.dart` | `aa4c3a5d995897b72e5e767dd2d2629d81f2fb713ae9a3da85353df45e1c171d` | 408 |
| `mobile/test/presentation/dashboard/t1a_legenda_vyhlazeni_2026_09_29_test.dart` | `c03c53d74227d536b2ab083c86fc72a7fce518ef0a9d090fa5fa286b8e3b21bf` | 68 |
| `mobile/test/presentation/dashboard/t2a_garmin_sloty_2026_09_30_test.dart` | `0590e2e8b93e056ab6063f2cb39c7f0f18f139af6d134aba4c518e910f8dcf4f` | 303 |
| `mobile/test/presentation/dashboard/t2a_legenda_48dp_2026_09_30_test.dart` | `83a739ca2af6126969fa12ef2b23e3966eb970b3e7e4068f36e746cb14220c2b` | 129 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Data souhlasů](../mobile/souhlasy-data.md) · [Odvolání souhlasu](../mobile/souhlasy-odvolani.md) · [Obnova souhlasů](../mobile/souhlasy-obnoveni.md) · [Obrazovky souhlasů](../mobile/souhlasy-obrazovky.md) · [Sdílený cubit průvodce](../mobile/pruvodce-sdileny-cubit.md) · [Bloc přehledu](../mobile/dashboard-bloc.md) · [Události a stav přehledu](../mobile/dashboard-udalosti-a-stav.md) · [Karta CGM a graf](../mobile/prehled-cgm-a-graf.md) · [Legenda a TIR](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md) · [Garmin sloty](../mobile/garmin-token-ui-a-sloty.md) · [Garmin modely](../mobile/garmin-hc-modely.md)

Deset mobilních testových modulů hlídá odvolání souhlasu (rozpoznání odmítnutí ze serveru přes skutečné `Dio`, potvrzení zastavení sběru jen na výslovný pokyn, jedinou cestu odvolání v UI a větu pro člověka), obnovu souhlasů po změně znění, souhlas s propojením v kroku průvodce a první udělení, stav přehledu v blocu, graf bez prostřiku pera, legendu vyhlazení s plochou dotyku a Garmin sloty na přehledu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o souhlasech, které telefon posílá serveru

Žádný z testů nedokládá ochranu soukromí obecně ani chování serveru. S tím, co telefon při udělení a odvolání souhlasu odesílá, souvisí jen několik konkrétních asercí nad testovacími dvojníky `Dio` nebo repozitáře:

- [Modul 2, případ 2.1](#symbol-933822b50a66a39b): výchozí odvolání `third_party_integrations` pošle požadavek bez těla, tedy bez potvrzení `potvrzuji_vypnuti_sberu`.
- [Modul 2, případ 2.2](#symbol-11efbcdaee7d3d79): potvrzení odejde jen jako tělo `{'potvrzuji_vypnuti_sberu': true}` při výslovném `potvrzujiVypnutiSberu: true`.
- [Modul 4, případ 4.11](#symbol-c516cbff9848adf1): souhlas z obrazovky nového znění pošle účel, verzi, jazyk a otisk textu, které přišly s textem souhlasu.
- [Modul 4, případ 4.12](#symbol-1fb30c47799f9619): odvolání z téže obrazovky proběhne až po potvrzení v dialogu a souhlas se přitom nepošle.
- [Modul 5, případ 5.1](#symbol-ebd9deb13c421eea): v průvodci políčko souhlasu s propojením není předem zaškrtnuté a souhlas se pošle až po zaškrtnutí, s verzí, jazykem a otiskem textu.
- [Modul 5, případ 5.2](#symbol-cb98099290e79671): již udělený souhlas se znovu neposílá.

Ostatní moduly (rozpoznání odmítnutí, obnova souhlasů bez odeslání, stav přehledu, graf, legenda a Garmin sloty) odesílání neověřují. Žádný test nevolá skutečný server; odpovědi serveru jsou v testech jen konstanty nebo atrapy. Zdroje dávky neobsahují e-maily, hesla, tokeny ani sériová čísla.

V souborech je 283 evidovaných identit: 58 terminálních test cases, 45 vlastních pomocných definic (atrapy a testovací dvojníci včetně adaptéru a špeha `Dio` s členy, funkce modulu a lokální funkce `main`, skupin a jednoho případu), 30 registračních kořenů (mobilní `main`, jejich skupiny, `setUp` a `tearDown`) a 150 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, dávky inzulinu v U, tep v tepech za minutu, kalorie v kcal, vzdálenost v m a km, čas v sekundách, minutách, hodinách nebo dnech podle testu a rozměry obrazovky v logických pixelech. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-WIZARD-CGM-CONSENT-STATE](../../technika/pruvodce-senzory-nositelnosti-pravidla.md) — brána souhlasu s propojením před připojením CGM v kroku průvodce: dlaždice nebo přihlášení až po souhlasu, udělení s verzí, jazykem a otiskem textu, hláška při selhání (modul 5, případy 1–4).
- [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md), [CALC-CGM-MOBILE-DISCREPANCY](../../medicina/volba-cgm.md) a [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md#calc-cgm-zone-order) — výběr aktuální glykémie ze dvou zdrojů, rozpor senzorů a zóna glykémie v požadavcích registrací `blocTest` (modul 7; registrace nemají vlastní identitu případu, požadavky nesou vnořené closure `verify` a `expect`).
- [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots) — výchozí sloty Garmin karty na přehledu (modul 9, případ 1).
- [CALC-GARMIN-SLOT-DAY-VIEW](../../technika/garmin-token-ui-a-sloty.md#calc-garmin-slot-day-view) — rozhodnutí jednoho slotu: chybějící hodnota, včerejší denní součet a stáří hodnoty proti hlavičce (modul 9, případy 1–3).
- [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md) — stáří hodnoty z modelu metriky, z něhož vzniká poznámka o stáří u slotu (modul 9, případ 1).

Ostatní případy (odvolání a obnova souhlasů, první udělení, počáteční stav přehledu, graf bez prostřiku, legenda vyhlazení a plocha dotyku, záložní a poškozené položky Garmin a varování hlavičky) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `odvolani_409_projde_celym_diem_test.dart`

**Zdroj:** `mobile/test/presentation/consents/odvolani_409_projde_celym_diem_test.dart`

Případy posílají odvolání souhlasu přes produkční [`ConsentsApiClient`](../mobile/souhlasy-data.md#symbol-49e9cba4220e7042) a [`ConsentsApiClient.revoke`](../mobile/souhlasy-data.md#symbol-db773d950edc4b28) nad skutečným `Dio` s testovacím adaptérem a odmítnutí rozebírají přes [`jeZastaveniSberu`](../mobile/souhlasy-odvolani.md#symbol-45f6cbe41d98143e) a [`rozeberDopad`](../mobile/souhlasy-odvolani.md#symbol-16146ad0f8e881b7); konstanta `kKodZastaveniSberu` je z téhož produkčního modulu. Hlavička souboru popisuje vznik testu (odmítnutí ze serveru, které telefon nepoznal) a pravidlo, že test, který si vstup vyrobí sám, neověřuje cestu. Těla odpovědí jsou konstanty modulu, ne identity: `_teloZeServeru` s obalem `error` a záložní `_teloBezPrebaleni` ve tvaru `detail`; doc komentáře je uvádějí jako tělo z `routers/consents.py` a holý tvar FastAPI (serverové soubory nečteny). Server se nevolá.

### Dohledatelné test cases

<a id="symbol-062b31196d34cfaf"></a>
#### 1.1 Odmítnutí 409 přes skutečné `Dio` klient pozná jako zastavení sběru

**ID:** `SYMBOL-062b31196d34cfaf` · **Volání `test`:** ř. 91 · **Callback:** `91–113` · **Skupina:** [`main.@group:1`](#symbol-005682df3f0abbda) · **Původní název:** `🔴 TA ZKOUŠKA: appka odmítnutí POZNÁ`

**Příprava:** `ConsentsApiClient` nad `Dio` z [`_dio`](#symbol-1b410b97e9c7861c) s adaptérem [`_ServerNaOko`](#symbol-2256151ded01d97a) (stav 409, tělo `_teloZeServeru`); volání `revoke('third_party_integrations')`.

**Požadovaný assert contract:** Volání vyhodí `DioException` (zachycená výjimka není `null`) a `jeZastaveniSberu` nad ní vrátí `true`.

**Meze:** Tělo a hlavička jsou konstanty testu; že jde o tvar, který server opravdu posílá, je tvrzení komentáře. Dialog ani obrazovka se nespouští. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odpovědi klientem a rozbor jejího těla.

<a id="symbol-a5930f6c2d07cf19"></a>
#### 1.2 Z odmítnutí se přečte konkrétní zastavený zdroj

**ID:** `SYMBOL-a5930f6c2d07cf19` · **Volání `test`:** ř. 115 · **Callback:** `115–127` · **Skupina:** [`main.@group:1`](#symbol-005682df3f0abbda) · **Původní název:** `⭐ a přečte z něj KONKRÉTNÍ zdroj`

**Příprava:** Stejný klient nad [`_dio`](#symbol-1b410b97e9c7861c) a [`_ServerNaOko`](#symbol-2256151ded01d97a) (stav 409, tělo `_teloZeServeru`); `revoke('third_party_integrations')`.

**Požadovaný assert contract:** Volání musí vyhodit `DioException` (jinak `fail`); `rozeberDopad` nad ní dá `zastaviSe` přesně [`Dexcom`] a `popis` obsahuje `Dexcom`.

**Meze:** Celé znění věty `popis` se nekontroluje. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odpovědi klientem a rozbor jejího těla.

<a id="symbol-b5b0369da5dd89b7"></a>
#### 1.3 Tělo bez hlavičky `application/json`: rozpoznání se ověřuje jen u nedekódovaného těla

**ID:** `SYMBOL-b5b0369da5dd89b7` · **Volání `test`:** ř. 129 · **Callback:** `129–154` · **Skupina:** [`main.@group:1`](#symbol-005682df3f0abbda) · **Původní název:** `🪤 tělo bez hlavičky application/json — Dio ho NEDEKÓDUJE`

**Příprava:** Adaptér [`_ServerNaOko`](#symbol-2256151ded01d97a) se stavem 409, tělem `_teloZeServeru` a `contentType: null`, klient nad [`_dio`](#symbol-1b410b97e9c7861c); `revoke('third_party_integrations')`.

**Požadovaný assert contract:** Volání musí vyhodit `DioException` (jinak `fail`). Jen když `response.data` není `Map`, požaduje `jeZastaveniSberu` = `false`.

**Meze:** Název tvrdí, že `Dio` tělo nedekóduje; případ to neověřuje. Když `Dio` tělo jako mapu přesto dekóduje, žádná aserce o rozpoznání neproběhne. Jde o mez testu, ne o rozpor komentáře s kódem. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odpovědi klientem a rozbor jejího těla.

<a id="symbol-0cc41974f7c69008"></a>
#### 1.4 Odmítnutí 409 z jiného důvodu se za zastavení sběru nevydává

**ID:** `SYMBOL-0cc41974f7c69008` · **Volání `test`:** ř. 156 · **Callback:** `156–169` · **Skupina:** [`main.@group:1`](#symbol-005682df3f0abbda) · **Původní název:** `⛔ 409 z JINÉHO důvodu se za tohle nevydává`

**Příprava:** Adaptér [`_ServerNaOko`](#symbol-2256151ded01d97a) se stavem 409 a tělem `{"detail":"consent_version_invalid:stale"}`, klient nad [`_dio`](#symbol-1b410b97e9c7861c); `revoke('care_analytics')`.

**Požadovaný assert contract:** Volání musí vyhodit `DioException` (jinak `fail`) a `jeZastaveniSberu` vrátí `false`.

**Meze:** Zkouší se jediný jiný kód. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odpovědi klientem a rozbor jejího těla.

<a id="symbol-9c05961bd15a5190"></a>
#### 1.5 Klient zvládne i tělo bez serverového obalu

**ID:** `SYMBOL-9c05961bd15a5190` · **Volání `test`:** ř. 171 · **Callback:** `172–183` · **Skupina:** [`main.@group:1`](#symbol-005682df3f0abbda) · **Původní název:** `⭐ appka zvládne i tvar BEZ přebalení (kdyby rutina zmizela)`

**Příprava:** Adaptér [`_ServerNaOko`](#symbol-2256151ded01d97a) se stavem 409 a tělem `_teloBezPrebaleni` (tvar `detail`), klient nad [`_dio`](#symbol-1b410b97e9c7861c); `revoke('third_party_integrations')`.

**Požadovaný assert contract:** Volání musí vyhodit `DioException` (jinak `fail`); `jeZastaveniSberu` vrátí `true` a `rozeberDopad` dá `zastaviSe` přesně [`Dexcom`].

**Meze:** Že by obslužná rutina na serveru mohla zmizet, je jen zdůvodnění komentáře. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odpovědi klientem a rozbor jejího těla.

<a id="symbol-33cfa419bb9df35b"></a>
#### 1.6 Potvrzené odvolání se stavem 200 doběhne bez výjimky

**ID:** `SYMBOL-33cfa419bb9df35b` · **Volání `test`:** ř. 185 · **Callback:** `185–194` · **Skupina:** [`main.@group:1`](#symbol-005682df3f0abbda) · **Původní název:** `⭐ potvrzené odvolání projde (200) a ⛔ nic se neptá`

**Příprava:** Adaptér [`_ServerNaOko`](#symbol-2256151ded01d97a) se stavem 200 a tělem `{"purpose":"x"}`, klient nad [`_dio`](#symbol-1b410b97e9c7861c); `revoke('third_party_integrations', potvrzujiVypnutiSberu: true)`.

**Požadovaný assert contract:** Volání doběhne bez výjimky; jinou aserci případ nemá.

**Meze:** Že se aplikace „nic neptá“, je jen v názvu; dialog se nespouští a odeslané tělo se nekontroluje. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odpovědi klientem a rozbor jejího těla.

<a id="symbol-0be3935b56eab6b8"></a>
#### 1.7 Testovací tělo je platný JSON se serverovým obalem

**ID:** `SYMBOL-0be3935b56eab6b8` · **Volání `test`:** ř. 198 · **Callback:** `198–203` · **Skupina:** [`main.@group:2`](#symbol-6fadad9c44c9b352) · **Původní název:** `tělo v testu je opravdu platný JSON serverového tvaru`

**Příprava:** `jsonDecode` konstanty `_teloZeServeru`.

**Požadovaný assert contract:** Blok `error` má `code` rovný `kKodZastaveniSberu` a `zastavi_se` je seznam.

**Meze:** Ověřuje jen vnitřní konzistenci konstanty testu; shodu se skutečnou odpovědí serveru nekontroluje. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odpovědi klientem a rozbor jejího těla.

### Vlastní pomocné definice a registrace

<a id="symbol-2256151ded01d97a"></a>
#### `_ServerNaOko`

**ID:** `SYMBOL-2256151ded01d97a` · **Umístění:** `45–76` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 45–46, deklarace na ř. 47: testovací adaptér `HttpClientAdapter`, který na jakýkoli požadavek vrátí zadaný stav a tělo a hlavičku content type jen tehdy, když není `null`. Hlavička souboru tvrdí, že adaptér vrací bajt po bajtu tvar `{"detail": {…}}`, který posílá FastAPI; hlavní tělo `_teloZeServeru`, které dostávají případy 1.1–1.3, má ale obal `{"error": {…}, "status_code": 409}` a tvar `detail` nese jen záložní `_teloBezPrebaleni` (případ 1.5). Platí kód (FIND-D3-1980). Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 1.1, 1.2, 1.3, 1.4, 1.5, 1.6); dále helper [`_dio`](#symbol-1b410b97e9c7861c).

<a id="symbol-96fc18755716ef52"></a>
#### `_ServerNaOko.new`

**ID:** `SYMBOL-96fc18755716ef52` · **Umístění:** `48–52` · **Role:** konstruktor třídy · **Vlastník:** [`_ServerNaOko`](#symbol-2256151ded01d97a)

Konstruktor: povinné `stav` a `telo`, volitelný `contentType` s výchozí hodnotou `application/json`; hodnota `null` hlavičku vynechá.

<a id="symbol-1c6fb21d3642d2f5"></a>
#### `_ServerNaOko.fetch`

**ID:** `SYMBOL-1c6fb21d3642d2f5` · **Umístění:** `58–72` · **Role:** člen třídy · **Vlastník:** [`_ServerNaOko`](#symbol-2256151ded01d97a)

Vrátí `ResponseBody.fromString(telo, stav)` s hlavičkou content type, je-li zadaná; požadavek ani jeho tělo nečte.

<a id="symbol-a2892bfc6bf561f7"></a>
#### `_ServerNaOko.close`

**ID:** `SYMBOL-a2892bfc6bf561f7` · **Umístění:** `74–75` · **Role:** člen třídy · **Vlastník:** [`_ServerNaOko`](#symbol-2256151ded01d97a)

Prázdná implementace rozhraní; nic nezavírá.

<a id="symbol-1b410b97e9c7861c"></a>
#### `_dio`

**ID:** `SYMBOL-1b410b97e9c7861c` · **Umístění:** `78–87` · **Role:** pomocná definice

Vytvoří `Dio` s `BaseOptions` (základní adresa `https://example.invalid`, content type `application/json`) a nastaví zadaný adaptér. Komentář uvádí, že jde záměrně o stejné `BaseOptions` jako `ApiClient.create`; produkční soubor se nečetl a test shodu nekontroluje. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 1.1, 1.2, 1.3, 1.4, 1.5, 1.6).

<a id="symbol-cac8f0de0a27bfb9"></a>
#### `main`

**ID:** `SYMBOL-cac8f0de0a27bfb9` · **Umístění:** `89–205` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-005682df3f0abbda"></a>
#### `main.@group:1`

**ID:** `SYMBOL-005682df3f0abbda` · **Volání:** ř. 90 · **Umístění:** `90–195` · **Role:** registrační kořen

Skupina `🔬 409 ze serveru projde celým Diem` registruje 6 případů (č. 1.1, 1.2, 1.3, 1.4, 1.5, 1.6).

<a id="symbol-6fadad9c44c9b352"></a>
#### `main.@group:2`

**ID:** `SYMBOL-6fadad9c44c9b352` · **Volání:** ř. 197 · **Umístění:** `197–204` · **Role:** registrační kořen

Skupina `🪤 pojistka pod tímhle testem` registruje 1 případ (č. 1.7).

## Modul 2: `odvolani_integraci_varuje_predem_test.dart`

**Zdroj:** `mobile/test/presentation/consents/odvolani_integraci_varuje_predem_test.dart`

Případy volají produkční [`ConsentsApiClient.revoke`](../mobile/souhlasy-data.md#symbol-db773d950edc4b28) přes [`ConsentsApiClient`](../mobile/souhlasy-data.md#symbol-49e9cba4220e7042) nad testovacím špehem `Dio`, který si pamatuje cestu a tělo každého `post`; nic nejde na síť. Hlavička souboru (AUD-07) zdůvodňuje, proč klient příznak `potvrzuji_vypnuti_sberu` nesmí posílat sám: u uživatele jen s Dexcomem by odvolání bez varování vypnulo i noční alarmy, protože serverový sběr je podle citovaného komentáře z `background_cgm_service.dart` jejich jediným zdrojem. To je tvrzení komentáře; mobilní služby CGM ani server se nečetly.

### Dohledatelné test cases

<a id="symbol-933822b50a66a39b"></a>
#### 2.1 Výchozí odvolání integrací potvrzení neposílá

**ID:** `SYMBOL-933822b50a66a39b` · **Volání `test`:** ř. 87 · **Callback:** `87–99` · **Skupina:** [`main.@group:1`](#symbol-d815200a06cc4c13) · **Původní název:** `🔴🔴 výchozí odvolání ⛔ NEPOSÍLÁ potvrzení`

**Příprava:** Klient z [`main.@setUp:1`](#symbol-35b14b7cd481705a) (`ConsentsApiClient` nad špehem `_SpyDio`); `revoke('third_party_integrations')` bez potvrzení.

**Požadovaný assert contract:** Špeh zaznamenal právě 1 požadavek a jeho tělo je `null`.

**Meze:** Server se nevolá; odpověď špeha je prázdná `Response`. Že by klient jinak vypnul noční alarmy bez varování, je zdůvodnění v textu `reason`. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen tělo požadavku nebo tvar odmítnutí.

<a id="symbol-11efbcdaee7d3d79"></a>
#### 2.2 S potvrzením se příznak pošle

**ID:** `SYMBOL-11efbcdaee7d3d79` · **Volání `test`:** ř. 101 · **Callback:** `102–115` · **Skupina:** [`main.@group:1`](#symbol-d815200a06cc4c13) · **Původní název:** `✅ s potvrzením se příznak pošle (jinak by odvolání nešlo nikdy)`

**Příprava:** Klient z [`main.@setUp:1`](#symbol-35b14b7cd481705a); `revoke('third_party_integrations', potvrzujiVypnutiSberu: true)`.

**Požadovaný assert contract:** Tělo jediného požadavku je přesně mapa `{'potvrzuji_vypnuti_sberu': true}`.

**Meze:** Cesta požadavku se nekontroluje. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen tělo požadavku nebo tvar odmítnutí.

<a id="symbol-8a0f786835c5696d"></a>
#### 2.3 Jiný účel odvolání se posílá bez těla

**ID:** `SYMBOL-8a0f786835c5696d` · **Volání `test`:** ř. 117 · **Callback:** `117–125` · **Skupina:** [`main.@group:1`](#symbol-d815200a06cc4c13) · **Původní název:** `⭐ ostatní účely se chovají beze změny`

**Příprava:** Klient z [`main.@setUp:1`](#symbol-35b14b7cd481705a); `revoke('analytics_diagnostics')`.

**Požadovaný assert contract:** Tělo jediného požadavku je `null`.

**Meze:** Zkouší se jen tento další účel. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen tělo požadavku nebo tvar odmítnutí.

<a id="symbol-84878122fb0de440"></a>
#### 2.4 Odmítnutí 409 se dostane k volajícímu

**ID:** `SYMBOL-84878122fb0de440` · **Volání `test`:** ř. 129 · **Callback:** `129–139` · **Skupina:** [`main.@group:2`](#symbol-f9718bdbee3b3a2b) · **Původní název:** `⭐ odmítnutí 409 se OPRAVDU dostane k volajícímu`

**Příprava:** Špeh z [`main.@setUp:1`](#symbol-35b14b7cd481705a) má v `odpovedChyba` výjimku z [`_odmitnuti409`](#symbol-076b076ba7dd0ea6).

**Požadovaný assert contract:** `revoke('third_party_integrations')` skončí výjimkou typu `DioException` (`throwsA`).

**Meze:** Výjimku vyhodí sám špeh; případ ověřuje jen, že ji klient nespolkne. Volání se nečeká přes `await`, aserci drží asynchronní matcher. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen tělo požadavku nebo tvar odmítnutí.

<a id="symbol-62d3c115f05145e7"></a>
#### 2.5 Tělo testovacího odmítnutí nese kód a mapu aktivních integrací

**ID:** `SYMBOL-62d3c115f05145e7` · **Volání `test`:** ř. 141 · **Callback:** `141–153` · **Skupina:** [`main.@group:2`](#symbol-f9718bdbee3b3a2b) · **Původní název:** `⭐ tělo odmítnutí nese, CO se vypne (jinak nejde napsat dialog)`

**Příprava:** Tělo odpovědi výjimky z [`_odmitnuti409`](#symbol-076b076ba7dd0ea6), blok `detail`.

**Požadovaný assert contract:** `code` je `revoke_stops_data_collection` a `aktivni_integrace` je `Map`.

**Meze:** Kontroluje jen tvar těla, které si test sám sestavil; skutečnou odpověď serveru ani text dialogu nekontroluje. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen tělo požadavku nebo tvar odmítnutí.

### Vlastní pomocné definice a registrace

<a id="symbol-65cb58d56744935c"></a>
#### `_SpyDio`

**ID:** `SYMBOL-65cb58d56744935c` · **Umístění:** `34–59` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 34, deklarace na ř. 35: testovací dvojník `Dio` (`implements Dio`), který do seznamu `pozadavky` ukládá cestu a tělo každého `post` a volitelně místo odpovědi vyhodí výjimku z pole `odpovedChyba`. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-383dc118c834d434), [`main.@setUp:1`](#symbol-35b14b7cd481705a).

<a id="symbol-306f373b8091be3d"></a>
#### `_SpyDio.post`

**ID:** `SYMBOL-306f373b8091be3d` · **Umístění:** `42–55` · **Role:** člen třídy · **Vlastník:** [`_SpyDio`](#symbol-65cb58d56744935c)

Zapíše cestu a tělo do `pozadavky`; je-li nastavené `odpovedChyba`, vyhodí ji, jinak vrátí prázdnou `Response` s cestou požadavku.

<a id="symbol-ef78f04963c92bd0"></a>
#### `_SpyDio.noSuchMethod`

**ID:** `SYMBOL-ef78f04963c92bd0` · **Umístění:** `57–58` · **Role:** člen třídy · **Vlastník:** [`_SpyDio`](#symbol-65cb58d56744935c)

Ostatní členy `Dio` předá `super.noSuchMethod`; jejich volání by v testu skončilo chybou.

<a id="symbol-076b076ba7dd0ea6"></a>
#### `_odmitnuti409`

**ID:** `SYMBOL-076b076ba7dd0ea6` · **Umístění:** `61–75` · **Role:** pomocná definice

Sestaví `DioException` typu `badResponse` s odpovědí 409 a tělem `detail`: kód `revoke_stops_data_collection`, `aktivni_integrace` (`dexcom` 1, `libre` 0) a zpráva. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 2.4, 2.5).

<a id="symbol-383dc118c834d434"></a>
#### `main`

**ID:** `SYMBOL-383dc118c834d434` · **Umístění:** `77–155` · **Role:** registrační kořen

Registrační kořen; deklaruje sdílený špeh a klienta. Lokální `void main()` registruje `setUp` a 2 skupiny; volajícím je testovací framework.

<a id="symbol-35b14b7cd481705a"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-35b14b7cd481705a` · **Volání:** ř. 81 · **Umístění:** `81–84` · **Role:** registrační kořen

Před každým případem vytvoří nový špeh `_SpyDio` a `ConsentsApiClient` nad ním.

<a id="symbol-d815200a06cc4c13"></a>
#### `main.@group:1`

**ID:** `SYMBOL-d815200a06cc4c13` · **Volání:** ř. 86 · **Umístění:** `86–126` · **Role:** registrační kořen

Skupina `🔴 klient ⛔ NEPOTVRZUJE sám za uživatele` registruje 3 případy (č. 2.1, 2.2, 2.3).

<a id="symbol-f9718bdbee3b3a2b"></a>
#### `main.@group:2`

**ID:** `SYMBOL-f9718bdbee3b3a2b` · **Volání:** ř. 128 · **Umístění:** `128–154` · **Role:** registrační kořen

Skupina `🪤 pojistky pod ostatními testy` registruje 2 případy (č. 2.4, 2.5).

## Modul 3: `odvolani_ma_jednu_cestu_test.dart`

**Zdroj:** `mobile/test/presentation/consents/odvolani_ma_jednu_cestu_test.dart`

Hlavička souboru (nález z 15. 9. 2026) popisuje, že dialog o zastavení sběru byl jen v `consents_page.dart`, zatímco `reconsent_page.dart` volala odvolání napřímo, a že mobil dřív překládal jméno zdroje sám. Případy 3.1–3.3 proto textově prohledávají zdroj aplikace pod `lib/presentation` (cesty relativní k pracovnímu adresáři `mobile`) s výjimkami v konstantě modulu `vyjimky`; případy 3.4–3.10 volají produkční [`jeZastaveniSberu`](../mobile/souhlasy-odvolani.md#symbol-45f6cbe41d98143e) a [`rozeberDopad`](../mobile/souhlasy-odvolani.md#symbol-16146ad0f8e881b7) nad výjimkou z helperu [`_konflikt`](#symbol-bc99986bf03f1bf3) a případ 3.11 čte jako text zdroj `odvolani_s_potvrzenim.dart`. Funkci `odvolejSPotvrzenim` z téhož zdroje modul nevolá; jmenuje ji jen text `reason` v případu 3.1. Konstanta `kKodZastaveniSberu` je z produkčního modulu.

### Dohledatelné test cases

<a id="symbol-c5cb938886ca09a7"></a>
#### 3.1 Žádný jiný soubor `lib/presentation` nevolá odvolání přímo

**ID:** `SYMBOL-c5cb938886ca09a7` · **Volání `test`:** ř. 50 · **Callback:** `50–71` · **Skupina:** [`main.@group:1`](#symbol-54e68a04d5b61112) · **Původní název:** `zadna jina obrazovka nevola revoke primo`

**Příprava:** Rekurzivní výpis `lib/presentation`; u každého souboru `.dart`, jehož jméno není klíčem mapy `vyjimky`, se hledá text `.revoke(`.

**Požadovaný assert contract:** Adresář existuje a seznam souborů s `.revoke(` je prázdný.

**Meze:** Textová kontrola zdroje, ne běh. Hledá jen přesný řetězec `.revoke(` a výjimky porovnává jen podle jména souboru bez cesty. Doc komentář mapy mluví o `repo.revoke(`; hledaný řetězec je obecnější. Vazba: textová kontrola zdroje aplikace nemá CALC kartu.

<a id="symbol-a67d9f8165d6a70e"></a>
#### 3.2 Měřidlo umí zčervenat: vyjmutý soubor řetězec obsahuje

**ID:** `SYMBOL-a67d9f8165d6a70e` · **Volání `test`:** ř. 73 · **Callback:** `73–81` · **Skupina:** [`main.@group:1`](#symbol-54e68a04d5b61112) · **Původní název:** `meridlo umi zcervenat (pozitivni kontrola)`

**Příprava:** Soubor `lib/presentation/pages/consents/odvolani_s_potvrzenim.dart`.

**Požadovaný assert contract:** Soubor existuje a jeho text obsahuje `.revoke(`.

**Meze:** Pozitivní kontrola měřidla jen pro tento soubor. Vazba: textová kontrola zdroje aplikace nemá CALC kartu.

<a id="symbol-44a3ac848bfc54fe"></a>
#### 3.3 Každá výjimka má důvod aspoň 30 znaků

**ID:** `SYMBOL-44a3ac848bfc54fe` · **Volání `test`:** ř. 83 · **Callback:** `83–88` · **Skupina:** [`main.@group:1`](#symbol-54e68a04d5b61112) · **Původní název:** `kazda vyjimka ma poradny duvod`

**Příprava:** Položky mapy `vyjimky`.

**Požadovaný assert contract:** Oříznutý důvod každé položky má aspoň 30 znaků.

**Meze:** Obsah důvodu se nehodnotí, jen délka. Vazba: textová kontrola zdroje aplikace nemá CALC kartu.

<a id="symbol-56f68dc90c013d2a"></a>
#### 3.4 Rozhoduje kód v těle, ne stavový kód

**ID:** `SYMBOL-56f68dc90c013d2a` · **Volání `test`:** ř. 92 · **Callback:** `92–97` · **Skupina:** [`main.@group:2`](#symbol-e3d7164d3b4163fa) · **Původní název:** `rozhoduje KOD, ne stavovy kod`

**Příprava:** Výjimky z [`_konflikt`](#symbol-bc99986bf03f1bf3) s kódem `text_hash_mismatch` a s kódem `kKodZastaveniSberu`.

**Požadovaný assert contract:** `jeZastaveniSberu` vrátí `false` pro `text_hash_mismatch` a `true` pro `kKodZastaveniSberu`.

**Meze:** Stavový kód je u výjimek stejný a pochází z helperu; jiné kódy než tyto se nezkouší. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odmítnutí nebo větu pro člověka.

<a id="symbol-fdf1f6ed11f25b3a"></a>
#### 3.5 Chyba spojení bez odpovědi není zastavení sběru

**ID:** `SYMBOL-fdf1f6ed11f25b3a` · **Volání `test`:** ř. 99 · **Callback:** `99–105` · **Skupina:** [`main.@group:2`](#symbol-e3d7164d3b4163fa) · **Původní název:** `jina chyba nez 409 to neni`

**Příprava:** `DioException` typu `connectionError` bez odpovědi.

**Požadovaný assert contract:** `jeZastaveniSberu` vrátí `false`.

**Meze:** Jiné typy chyb se nezkouší. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odmítnutí nebo větu pro člověka.

<a id="symbol-de0b539f06d88b35"></a>
#### 3.6 Věta pro člověka použije jména zdrojů ze serveru

**ID:** `SYMBOL-de0b539f06d88b35` · **Volání `test`:** ř. 109 · **Callback:** `109–119` · **Skupina:** [`main.@group:3`](#symbol-f0710bd4b29b958d) · **Původní název:** `pouzije jmena ze SERVERU`

**Příprava:** Výjimka z [`_konflikt`](#symbol-bc99986bf03f1bf3) s `zastavi_se` [`Dexcom`, `Garmin Connect`] a prázdným `nejiste`.

**Požadovaný assert contract:** `rozeberDopad` dá `zastaviSe` přesně [`Dexcom`, `Garmin Connect`]; `popis` obsahuje `Garmin Connect` a neobsahuje `FreeStyle Libre`.

**Meze:** Jména jsou z těla testu; server se nevolá. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odmítnutí nebo větu pro člověka.

<a id="symbol-335c0a5020262ee7"></a>
#### 3.7 Nejisté zdroje věta uvede jako nejistotu

**ID:** `SYMBOL-335c0a5020262ee7` · **Volání `test`:** ř. 121 · **Callback:** `121–130` · **Skupina:** [`main.@group:3`](#symbol-f0710bd4b29b958d) · **Původní název:** `nejiste zdroje rekne jako nejistotu, ⛔ ne jako jistotu`

**Příprava:** Výjimka z [`_konflikt`](#symbol-bc99986bf03f1bf3) s `zastavi_se` [`Dexcom`] a `nejiste` [`Oura Ring`].

**Požadovaný assert contract:** `popis` obsahuje `Zastaví se sběr dat z: Dexcom.`, `se nepodařilo zjistit` a `Oura Ring`.

**Meze:** Celá věta se nekontroluje, jen tyto části. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odmítnutí nebo větu pro člověka.

<a id="symbol-b3bbf9ec433046c8"></a>
#### 3.8 Starší tvar odpovědi jen s počty dál funguje

**ID:** `SYMBOL-b3bbf9ec433046c8` · **Volání `test`:** ř. 132 · **Callback:** `132–147` · **Skupina:** [`main.@group:3`](#symbol-f0710bd4b29b958d) · **Původní název:** `starsi server (jen pocty) porad funguje`

**Příprava:** Výjimka z [`_konflikt`](#symbol-bc99986bf03f1bf3) jen s `aktivni_integrace`: `dexcom` 1, `libre` 0, `garmin` 2 a `oura` záporný počet.

**Požadovaný assert contract:** `zastaviSe` obsahuje `Dexcom` i `Garmin Connect`, neobsahuje `FreeStyle Libre`; `nejiste` je přesně [`Oura Ring`].

**Meze:** Že záporný počet znamená nejistý zdroj, plyne jen z očekávání; komentář pouze uvádí, že nula do varování nepatří. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odmítnutí nebo větu pro člověka.

<a id="symbol-d236379eeff01c36"></a>
#### 3.9 Neznámý klíč integrace se ukáže pod svým jménem

**ID:** `SYMBOL-d236379eeff01c36` · **Volání `test`:** ř. 149 · **Callback:** `149–156` · **Skupina:** [`main.@group:3`](#symbol-f0710bd4b29b958d) · **Původní název:** `neznamy klic se ukaze, ⛔ nezmizi a ⛔ nedostane cizi jmeno`

**Příprava:** Výjimka z [`_konflikt`](#symbol-bc99986bf03f1bf3) s `aktivni_integrace` {`novy_senzor`: 3}.

**Požadovaný assert contract:** `zastaviSe` je přesně [`novy_senzor`] a neobsahuje `FreeStyle Libre`.

**Meze:** Zkouší se jediný neznámý klíč. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odmítnutí nebo větu pro člověka.

<a id="symbol-2c818d41815985c2"></a>
#### 3.10 Prázdná odpověď dál varuje obecnou větou

**ID:** `SYMBOL-2c818d41815985c2` · **Volání `test`:** ř. 158 · **Callback:** `158–164` · **Skupina:** [`main.@group:3`](#symbol-f0710bd4b29b958d) · **Původní název:** `prazdna odpoved nikdy netvrdi, ze se nic nestane`

**Příprava:** Výjimka z [`_konflikt`](#symbol-bc99986bf03f1bf3) jen s kódem `kKodZastaveniSberu`.

**Požadovaný assert contract:** `zastaviSe` i `nejiste` jsou prázdné a `popis` obsahuje `Zastaví se sběr dat`.

**Meze:** Celé znění obecné věty se nekontroluje. Vazba: odvolání souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozpoznání odmítnutí nebo větu pro člověka.

<a id="symbol-e7873cca3fb7c704"></a>
#### 3.11 Věta o alarmech je v textu zdroje dialogu

**ID:** `SYMBOL-e7873cca3fb7c704` · **Volání `test`:** ř. 166 · **Callback:** `166–172` · **Skupina:** [`main.@group:3`](#symbol-f0710bd4b29b958d) · **Původní název:** `veta o alarmech je soucasti dialogu, ⛔ ne volitelna`

**Příprava:** Text souboru `lib/presentation/pages/consents/odvolani_s_potvrzenim.dart`.

**Požadovaný assert contract:** Text obsahuje `přestanou se ` a `vyhodnocovat i noční alarmy`.

**Meze:** Textová kontrola zdroje, ne běh dialogu; že věta je v dialogu povinná, případ během nedokládá. Vazba: textová kontrola zdroje aplikace nemá CALC kartu.

### Vlastní pomocné definice a registrace

<a id="symbol-bc99986bf03f1bf3"></a>
#### `_konflikt`

**ID:** `SYMBOL-bc99986bf03f1bf3` · **Umístění:** `37–46` · **Role:** pomocná definice

Sestaví `DioException` typu `badResponse` se stavem 409 a tělem `{'error': detail, 'status_code': 409}` pro zadaný `detail`. Komentář na ř. 42 uvádí tento obal jako skutečný tvar serveru (`main.py`, nečteno). Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 3.4, 3.6, 3.7, 3.8, 3.9, 3.10).

<a id="symbol-c409a9a83bc242d8"></a>
#### `main`

**ID:** `SYMBOL-c409a9a83bc242d8` · **Umístění:** `48–174` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-54e68a04d5b61112"></a>
#### `main.@group:1`

**ID:** `SYMBOL-54e68a04d5b61112` · **Volání:** ř. 49 · **Umístění:** `49–89` · **Role:** registrační kořen

Skupina `jedna cesta ven` registruje 3 případy (č. 3.1, 3.2, 3.3).

<a id="symbol-e3d7164d3b4163fa"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e3d7164d3b4163fa` · **Volání:** ř. 91 · **Umístění:** `91–106` · **Role:** registrační kořen

Skupina `poznani 409` registruje 2 případy (č. 3.4, 3.5).

<a id="symbol-f0710bd4b29b958d"></a>
#### `main.@group:3`

**ID:** `SYMBOL-f0710bd4b29b958d` · **Volání:** ř. 108 · **Umístění:** `108–173` · **Role:** registrační kořen

Skupina `veta pro cloveka` registruje 6 případů (č. 3.6, 3.7, 3.8, 3.9, 3.10, 3.11).

## Modul 4: `reconsent_test.dart`

**Zdroj:** `mobile/test/presentation/consents/reconsent_test.dart`

Skupina `ReconsentService.check` volá produkční [`ReconsentService`](../mobile/souhlasy-obnoveni.md#symbol-c048a21b6b582d0f) ([`ReconsentService.check`](../mobile/souhlasy-obnoveni.md#symbol-1a91da96cefd4fa8), [`ReconsentService.markDecided`](../mobile/souhlasy-obnoveni.md#symbol-60d59a925a49ab19), [`ReconsentService.markShown`](../mobile/souhlasy-obnoveni.md#symbol-c1a0f17d4f79b9dc)) nad atrapou [`ConsentsRepository`](../mobile/souhlasy-data.md#symbol-df1db247180b8dc2), která vrací [`ConsentSnapshot`](../mobile/souhlasy-data.md#symbol-2d36fc6c420066e2) a texty souhlasů; skupina `ReconsentPage` otevírá produkční obrazovku [`ReconsentPage`](../mobile/souhlasy-obrazovky.md#symbol-cec5f6942371c05b) s dotazem [`ReconsentPrompt`](../mobile/souhlasy-obnoveni.md#symbol-2d7c228d8f438800) a klepá na její tlačítka. Doc komentář na ř. 11–19 je formálně připojený k atrapě repozitáře a popisuje celý modul (re-consent D-01). `SharedPreferences` jsou v paměti; server ani síť se nevolají.

### Dohledatelné test cases

<a id="symbol-6c1b8335d61e0313"></a>
#### 4.1 Účel s novým zněním vrátí dotaz s textem z repozitáře

**ID:** `SYMBOL-6c1b8335d61e0313` · **Volání `test`:** ř. 81 · **Callback:** `81–96` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `needs_reconsent=true → vrátí dotaz s textem ze SERVERU`

**Příprava:** Atrapa vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6) (`care_analytics` udělený ve verzi 2 s `needsReconsent`, `model_training` neudělený) a texty z [`_texts`](#symbol-e4a76aa7e660885e) (verze 3); služba z [`main.service`](#symbol-92bc796bcb102d35).

**Požadovaný assert contract:** `check()` vrátí dotaz s verzí 3 a právě 1 položkou: účel `care_analytics`, tělo textu `Nové znění souhlasu ze serveru.` a `grantedVersion` 2.

**Meze:** Text pochází z atrapy repozitáře; „ze serveru“ znamená z repozitáře, ne ze sítě. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-ac6f54081b261b5e"></a>
#### 4.2 Bez nového znění dotaz není a texty se nečtou

**ID:** `SYMBOL-ac6f54081b261b5e` · **Volání `test`:** ř. 98 · **Callback:** `98–109` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `needs_reconsent=false → nic (a texty se ani netahají)`

**Příprava:** Atrapa vrátí snímek z [`_snapshot`](#symbol-a2011b9949b5215d): `care_analytics` udělený ve verzi 3 bez `needsReconsent` a neudělený `model_training`; texty z [`_texts`](#symbol-e4a76aa7e660885e); služba z [`main.service`](#symbol-92bc796bcb102d35).

**Požadovaný assert contract:** `check()` vrátí `null` a `getTexts` se nezavolá (`verifyNever`).

**Meze:** Zkouší se jen tento snímek. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-ff7ca275fb13ef93"></a>
#### 4.3 Nedostupný snímek nic neblokuje

**ID:** `SYMBOL-ff7ca275fb13ef93` · **Volání `test`:** ř. 111 · **Callback:** `111–116` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `server nedostupný → null a NIC se neblokuje`

**Příprava:** `getSnapshot` vyhodí výjimku `offline`; služba z [`main.service`](#symbol-92bc796bcb102d35).

**Požadovaný assert contract:** `check()` vrátí `null` a `getTexts` se nezavolá.

**Meze:** Že se „nic neblokuje“, dokládá jen návratová hodnota `null`; obrazovka se nespouští. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-16e507fd6d833107"></a>
#### 4.4 Nedostupné texty: služba se neptá

**ID:** `SYMBOL-16e507fd6d833107` · **Volání `test`:** ř. 118 · **Callback:** `118–125` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `texty ze serveru nedostupné → radši se neptáme`

**Příprava:** Snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6), `getTexts` vyhodí výjimku `offline`; služba z [`main.service`](#symbol-92bc796bcb102d35).

**Požadovaný assert contract:** `check()` vrátí `null`.

**Meze:** Jen výjimka při čtení textů. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-e09a2c423b70ba89"></a>
#### 4.5 Prázdné texty: služba se neptá

**ID:** `SYMBOL-e09a2c423b70ba89` · **Volání `test`:** ř. 127 · **Callback:** `127–134` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `server texty nemá (available=false) → neptáme se`

**Příprava:** Snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6), `getTexts` vrátí `ConsentTexts.empty`; služba z [`main.service`](#symbol-92bc796bcb102d35).

**Požadovaný assert contract:** `check()` vrátí `null`.

**Meze:** Že prázdné texty odpovídají stavu `available=false`, je jen v názvu. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-2523e817fec4ddba"></a>
#### 4.6 Rozhodnutý účel se pro tutéž verzi znovu nenabídne

**ID:** `SYMBOL-2523e817fec4ddba` · **Volání `test`:** ř. 136 · **Callback:** `136–146` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `už rozhodnutý účel se pro tu verzi znovu nenabídne`

**Příprava:** Snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6), texty z [`_texts`](#symbol-e4a76aa7e660885e); služba z [`main.service`](#symbol-92bc796bcb102d35) a `markDecided(3, 'care_analytics')`.

**Požadovaný assert contract:** `check()` téže služby vrátí `null`.

**Meze:** Jiná verze ani jiný účel se nezkouší. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-e7236bbeb529fdba"></a>
#### 4.7 Po vyčerpání stropu zobrazení služba mlčí

**ID:** `SYMBOL-e7236bbeb529fdba` · **Volání `test`:** ř. 148 · **Callback:** `148–165` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `frekvenční strop: po 3 zobrazeních už mlčí`

**Příprava:** Snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6), texty z [`_texts`](#symbol-e4a76aa7e660885e); služba z [`main.service`](#symbol-92bc796bcb102d35) s hodinami [`main.@group:1.@test:7.clock`](#symbol-c26a91742bba4cd6) (4. 8. 2026 plus `day` dní). Smyčka `ReconsentService.maxPromptsPerVersion`-krát: `check()`, `markShown(3)` a posun o den.

**Požadovaný assert contract:** V každém průchodu `check()` vrátí dotaz; po smyčce vrátí `null`.

**Meze:** Název uvádí strop 3 zobrazení; počet průchodů bere z produkční konstanty `maxPromptsPerVersion` a její hodnotu případ nekontroluje (3 v `markShown(3)` je verze). Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-88c2b6bb1d25b4bb"></a>
#### 4.8 Dotaz od uživatele obejde strop i rozhodnutí

**ID:** `SYMBOL-88c2b6bb1d25b4bb` · **Volání `test`:** ř. 167 · **Callback:** `167–181` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `userInitiated ignoruje strop i „už rozhodnuto"`

**Příprava:** Snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6), texty z [`_texts`](#symbol-e4a76aa7e660885e); služba z [`main.service`](#symbol-92bc796bcb102d35) s pevnými hodinami 4. 8. 2026 12:00 UTC, `markDecided(3, …)` a `markShown(3)` `maxPromptsPerVersion`-krát.

**Požadovaný assert contract:** `check()` vrátí `null` a `check(userInitiated: true)` vrátí dotaz.

**Meze:** Obsah dotazu se nekontroluje. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-9171c6910cabe801"></a>
#### 4.9 Hned po zobrazení se služba znovu neptá

**ID:** `SYMBOL-9171c6910cabe801` · **Volání `test`:** ř. 183 · **Callback:** `183–193` · **Skupina:** [`main.@group:1`](#symbol-1aa5f3fca08d5c15) · **Původní název:** `krátce po zobrazení se neptá znovu (odstup)`

**Příprava:** Snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6), texty z [`_texts`](#symbol-e4a76aa7e660885e); služba z [`main.service`](#symbol-92bc796bcb102d35) s pevnými hodinami 4. 8. 2026 12:00 UTC.

**Požadovaný assert contract:** První `check()` vrátí dotaz; po `markShown(3)` vrátí další `check()` ve stejném okamžiku `null`.

**Meze:** Délka minimálního odstupu se nezkouší; čas se mezi dotazy neposouvá. Vazba: obnova souhlasu nemá vlastní CALC kartu; případ ověřuje jen rozhodnutí služby, zda se uživatele zeptat.

<a id="symbol-0a8dd941ff8bc1d4"></a>
#### 4.10 Obrazovka ukáže nové znění a nabídku voleb

**ID:** `SYMBOL-0a8dd941ff8bc1d4` · **Volání `testWidgets`:** ř. 237 · **Callback:** `237–246` · **Skupina:** [`main.@group:2`](#symbol-2c7981aad2adcdff) · **Původní název:** `ukáže nové znění ze serveru`

**Příprava:** Dotaz ze `setUp` skupiny; obrazovka otevřená přes [`main.@group:2.open`](#symbol-ee58b28ecab51d66).

**Požadovaný assert contract:** Texty `Souhlasy se změnily`, `Zpracování dat pro péči`, `Nové znění souhlasu ze serveru.`, `Souhlasím s novým zněním`, `Odvolat souhlas` a `Rozhodnu se později` jsou vidět, každý právě jednou.

**Meze:** Rozložení ani pořadí voleb se nekontroluje. Vazba: obrazovka nového znění souhlasu nemá CALC kartu; případ ověřuje jen texty a volání repozitáře.

<a id="symbol-c516cbff9848adf1"></a>
#### 4.11 Souhlas pošle účel, verzi, jazyk a otisk textu

**ID:** `SYMBOL-c516cbff9848adf1` · **Volání `testWidgets`:** ř. 248 · **Callback:** `248–264` · **Skupina:** [`main.@group:2`](#symbol-2c7981aad2adcdff) · **Původní název:** `souhlas pošle verzi i otisk textu ze serveru`

**Příprava:** Obrazovka přes [`main.@group:2.open`](#symbol-ee58b28ecab51d66), klepnutí na `Souhlasím s novým zněním`.

**Požadovaný assert contract:** Zachycené argumenty `grant` jsou [`care_analytics`, `3`, `cs`, `hash-care`] (verze jako řetězec) a po zavření obrazovky je vidět tlačítko `dashboard`.

**Meze:** Potom případ jen nechá 5 s doběhnout hlášku; její text se nekontroluje. Vazba: obrazovka nového znění souhlasu nemá CALC kartu; případ ověřuje jen texty a volání repozitáře.

<a id="symbol-1fb30c47799f9619"></a>
#### 4.12 Odvolání se zeptá dialogem, pak odvolá a pro tuto verzi se už neptá

**ID:** `SYMBOL-1fb30c47799f9619` · **Volání `testWidgets`:** ř. 266 · **Callback:** `267–310` · **Skupina:** [`main.@group:2`](#symbol-2c7981aad2adcdff) · **Původní název:** `ODMÍTNUTÍ: odvolá souhlas, jde pokračovat a už se neptá`

**Příprava:** Obrazovka přes [`main.@group:2.open`](#symbol-ee58b28ecab51d66), klepnutí na `Odvolat souhlas`.

**Požadovaný assert contract:** Je vidět dialog s klíčem `odvolani_obecny_dialog` a `revoke` zatím neproběhl; po klepnutí na `odvolani_obecny_potvrdit` proběhne právě 1× `revoke('care_analytics')`, `grant` nikdy, je vidět `dashboard` a `svc.check()` vrátí `null`.

**Meze:** Text dialogu se nekontroluje, jen jeho klíč. Dlouhý komentář o dialogu u každého účelu je zdůvodnění autora; produkční obrazovka se nečetla. Vazba: obrazovka nového znění souhlasu nemá CALC kartu; případ ověřuje jen texty a volání repozitáře.

<a id="symbol-fd25608a6bce3bf5"></a>
#### 4.13 Neúspěšný souhlas nechá volbu otevřenou

**ID:** `SYMBOL-fd25608a6bce3bf5` · **Volání `testWidgets`:** ř. 312 · **Callback:** `312–329` · **Skupina:** [`main.@group:2`](#symbol-2c7981aad2adcdff) · **Původní název:** `neúspěšné uložení nechá volbu otevřenou`

**Příprava:** `grant` vyhodí výjimku `offline`; obrazovka přes [`main.@group:2.open`](#symbol-ee58b28ecab51d66), klepnutí na `Souhlasím s novým zněním`.

**Požadovaný assert contract:** Tlačítko `Souhlasím s novým zněním` je dál vidět, text obsahující `nepodařilo uložit` právě jednou a po 5 s vrátí `svc.check()` dotaz.

**Meze:** Úplné znění hlášky se nekontroluje. Vazba: obrazovka nového znění souhlasu nemá CALC kartu; případ ověřuje jen texty a volání repozitáře.

<a id="symbol-8ec50c9971530d79"></a>
#### 4.14 Odložení zavře obrazovku bez zápisu

**ID:** `SYMBOL-8ec50c9971530d79` · **Volání `testWidgets`:** ř. 331 · **Callback:** `332–345` · **Skupina:** [`main.@group:2`](#symbol-2c7981aad2adcdff) · **Původní název:** `„Rozhodnu se později" zavře obrazovku bez zápisu`

**Příprava:** Obrazovka přes [`main.@group:2.open`](#symbol-ee58b28ecab51d66), klepnutí na `Rozhodnu se později`.

**Požadovaný assert contract:** Je vidět `dashboard` a `revoke` ani `grant` se nezavolaly.

**Meze:** Zda se dotaz znovu zobrazí později, se nekontroluje. Vazba: obrazovka nového znění souhlasu nemá CALC kartu; případ ověřuje jen texty a volání repozitáře.

### Vlastní pomocné definice a registrace

<a id="symbol-3a3e8d72eebf9442"></a>
#### `MockConsentsRepository`

**ID:** `SYMBOL-3a3e8d72eebf9442` · **Umístění:** `11–20` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 11–19 popisuje celý modul (re-consent D-01, hlídané vlastnosti a příkaz ke spuštění), deklarace na ř. 20: atrapa `ConsentsRepository` z `mocktail`. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-71693df6a7b72e62), [`main.@setUp:1`](#symbol-147da6a5e9b7e4ce).

<a id="symbol-e4a76aa7e660885e"></a>
#### `_texts`

**ID:** `SYMBOL-e4a76aa7e660885e` · **Umístění:** `22–33` · **Role:** pomocná definice

Vrátí `ConsentTexts` zadané verze (výchozí 3) v jazyce `cs` s jediným textem pro `care_analytics`: titulek `Zpracování dat pro péči`, tělo `Nové znění souhlasu ze serveru.`, otisk `hash-care`. Podle výskytu jména ve zdroji ho používá 6 z 14 případů modulu (č. 4.1, 4.2, 4.6, 4.7, 4.8, 4.9); dále registrace [`main.@group:2.@setUp:1`](#symbol-37687a67ce5ebf26).

<a id="symbol-a2011b9949b5215d"></a>
#### `_snapshot`

**ID:** `SYMBOL-a2011b9949b5215d` · **Umístění:** `35–42` · **Role:** pomocná definice

Doc komentář na ř. 35–37, deklarace na ř. 38: obalí zadané stavy do `ConsentSnapshot` bez zastavených účelů a se zadanou lhůtou (výchozí prázdná `LhutaObnoveni`). Komentář vysvětluje, že služba čte `getSnapshot()`. Podle výskytu jména ve zdroji ho používá 1 z 14 případů modulu (č. 4.2); dále helper [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6).

<a id="symbol-eefba8fc331d20f6"></a>
#### `_statesNeedingReconsent`

**ID:** `SYMBOL-eefba8fc331d20f6` · **Umístění:** `44–58` · **Role:** pomocná definice

Přes [`_snapshot`](#symbol-a2011b9949b5215d) vrátí snímek: `care_analytics` udělený ve verzi 2 s `needsReconsent` a neudělený `model_training`, se zadanou lhůtou. Podle výskytu jména ve zdroji ho používá 7 z 14 případů modulu (č. 4.1, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9); dále registrace [`main.@group:2.@setUp:1`](#symbol-37687a67ce5ebf26).

<a id="symbol-71693df6a7b72e62"></a>
#### `main`

**ID:** `SYMBOL-71693df6a7b72e62` · **Umístění:** `60–347` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru. Lokální `void main()` registruje `setUp` a 2 skupiny a definuje lokální funkci [`main.service`](#symbol-92bc796bcb102d35); volajícím je testovací framework.

<a id="symbol-147da6a5e9b7e4ce"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-147da6a5e9b7e4ce` · **Volání:** ř. 65 · **Umístění:** `65–75` · **Role:** registrační kořen

Před každým případem nastaví prázdné `SharedPreferences`, vytvoří atrapu repozitáře a nastaví `grant` i `revoke` na úspěšné dokončení.

<a id="symbol-92bc796bcb102d35"></a>
#### `main.service`

**ID:** `SYMBOL-92bc796bcb102d35` · **Umístění:** `77–78` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-71693df6a7b72e62)

Lokální funkce `main`: vytvoří `ReconsentService` nad atrapou repozitáře s volitelnými hodinami `now`. Podle výskytu jména ve zdroji ho používá 9 z 14 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9); dále registrace [`main.@group:2.@setUp:1`](#symbol-37687a67ce5ebf26).

<a id="symbol-1aa5f3fca08d5c15"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1aa5f3fca08d5c15` · **Volání:** ř. 80 · **Umístění:** `80–194` · **Role:** registrační kořen

Skupina `ReconsentService.check` registruje 9 případů (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9).

<a id="symbol-c26a91742bba4cd6"></a>
#### `main.@group:1.@test:7.clock`

**ID:** `SYMBOL-c26a91742bba4cd6` · **Umístění:** `156` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:1.@test:7`](#symbol-e7236bbeb529fdba)

Lokální funkce případu 4.7: vrátí 4. 8. 2026 UTC posunuté o `day` dní; případ ji předává službě na ř. 157.

<a id="symbol-2c7981aad2adcdff"></a>
#### `main.@group:2`

**ID:** `SYMBOL-2c7981aad2adcdff` · **Volání:** ř. 196 · **Umístění:** `196–346` · **Role:** registrační kořen

Skupina `ReconsentPage` registruje `setUp` a 5 případů (č. 4.10, 4.11, 4.12, 4.13, 4.14) a definuje lokální funkci [`main.@group:2.open`](#symbol-ee58b28ecab51d66).

<a id="symbol-37687a67ce5ebf26"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-37687a67ce5ebf26` · **Volání:** ř. 200 · **Umístění:** `200–207` · **Role:** registrační kořen

Před každým případem skupiny nastaví snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6) a texty z [`_texts`](#symbol-e4a76aa7e660885e), vytvoří službu přes [`main.service`](#symbol-92bc796bcb102d35) a uloží dotaz z `check()`.

<a id="symbol-ee58b28ecab51d66"></a>
#### `main.@group:2.open`

**ID:** `SYMBOL-ee58b28ecab51d66` · **Umístění:** `209–235` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-2c7981aad2adcdff)

Lokální funkce skupiny: nastaví plátno 1200 × 3000 s poměrem pixelů 1,0 (s vrácením po testu), vykreslí `MaterialApp` s tlačítkem `dashboard`, které otevře `ReconsentPage` s dotazem, atrapou a službou ze `setUp`, tlačítko stiskne a počká na ustálení. Podle výskytu jména ve zdroji ho používá 5 z 14 případů modulu (č. 4.10, 4.11, 4.12, 4.13, 4.14).

## Modul 5: `t1a_souhlas_propojeni_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/consents/t1a_souhlas_propojeni_2026_09_29_test.dart`

Hlavička souboru (T1-16 / O8 A) popisuje, proč vznikl souhlas s propojením v kroku „Připojení senzoru“: nový uživatel s Dexcomem viděl po průvodci text o změně souhlasu, který nikdy neudělil. Skupina průvodce vykresluje krok `CgmConnectStep` s produkčním [`WizardCubit`](../mobile/pruvodce-sdileny-cubit.md#symbol-1b512ea70b698bcf) (typ senzoru přes [`WizardCubit.setSensorType`](../mobile/pruvodce-sdileny-cubit.md#symbol-5b22de6b74103bc6), skutečná [`LibreLinkUpService`](../mobile/librelinkup-sluzba.md#symbol-75b75f0d7cba61cd) bez přihlášení) a hledá dlaždici [`DexcomConnectionTile`](../mobile/dexcom-senzor-a-pripojeni.md#symbol-79626b736702c8b9); skupina obrazovky souhlasů volá [`ReconsentService.check`](../mobile/souhlasy-obnoveni.md#symbol-1a91da96cefd4fa8) a otevírá [`ReconsentPage`](../mobile/souhlasy-obrazovky.md#symbol-cec5f6942371c05b) s ručně sestaveným [`ReconsentPrompt`](../mobile/souhlasy-obnoveni.md#symbol-2d7c228d8f438800). Atrapa [`ConsentsRepository`](../mobile/souhlasy-data.md#symbol-df1db247180b8dc2) je zaregistrovaná v `GetIt`. Konstanta modulu `_ucel` je `third_party_integrations`. Sdílený helper `createMockUserSettingsService` je mimo modul (nečten).

### Dohledatelné test cases

<a id="symbol-ebd9deb13c421eea"></a>
#### 5.1 Bez souhlasu dlaždice chybí; zaškrtnutí udělí souhlas s údaji textu a dlaždici ukáže

**ID:** `SYMBOL-ebd9deb13c421eea` · **Volání `testWidgets`:** ř. 143 · **Callback:** `144–182` · **Skupina:** [`main.@group:1`](#symbol-c4efb7ec9d64affa) · **Původní název:** `A) bez souhlasu ⛔ dlaždice; zaškrtnutí ⇒ grant ze serveru`

**Příprava:** `getGrantedMap` vrátí prázdnou mapu; cubit z [`main.@group:1.cubit`](#symbol-bb4fe6f57e1781d4) s typem senzoru `dexcom`, krok vykreslený přes [`main.@group:1.host`](#symbol-ea55384307da8c56) a ustálený přes [`_settle`](#symbol-2fc1ea4805cd1d23).

**Požadovaný assert contract:** Dlaždice `DexcomConnectionTile` není vidět, blok s klíčem `t1a_cgm_souhlas` je vidět a políčko `t1a_cgm_souhlas_zaskrtnout` má hodnotu `false`. Po klepnutí na `Celé znění souhlasu` je vidět `PRÁVNÍ ZNĚNÍ ZE SERVERU.`. Po zaškrtnutí proběhne právě 1× `grant(_ucel, version: '3', locale: 'cs', textHash: 'hash-3p')` a dlaždice je vidět.

**Meze:** Verze v `grant` je verze textu účelu z atrapy, ne verze celé sady textů. Text dlaždice ani připojení k Dexcomu se nekontroluje. Vazba: [CALC-WIZARD-CGM-CONSENT-STATE](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-cb98099290e79671"></a>
#### 5.2 Udělený souhlas ukáže dlaždici hned a znovu se neuděluje

**ID:** `SYMBOL-cb98099290e79671` · **Volání `testWidgets`:** ř. 184 · **Callback:** `185–206` · **Skupina:** [`main.@group:1`](#symbol-c4efb7ec9d64affa) · **Původní název:** `B) souhlas už udělený ⇒ dlaždice rovnou, ⛔ grant`

**Příprava:** `getGrantedMap` vrátí udělený `_ucel`; cubit z [`main.@group:1.cubit`](#symbol-bb4fe6f57e1781d4) s typem `dexcom`, krok přes [`main.@group:1.host`](#symbol-ea55384307da8c56) a [`_settle`](#symbol-2fc1ea4805cd1d23).

**Požadovaný assert contract:** Dlaždice je vidět, blok `t1a_cgm_souhlas` ne a `grant` se nezavolá.

**Meze:** Jen tento typ senzoru. Vazba: [CALC-WIZARD-CGM-CONSENT-STATE](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-4b05cf716de1d1c9"></a>
#### 5.3 Selhané udělení nechá dlaždici skrytou a ukáže hlášku

**ID:** `SYMBOL-4b05cf716de1d1c9` · **Volání `testWidgets`:** ř. 208 · **Callback:** `209–236` · **Skupina:** [`main.@group:1`](#symbol-c4efb7ec9d64affa) · **Původní název:** `C) udělení selže ⇒ dlaždice skrytá + hláška`

**Příprava:** `getGrantedMap` vrátí prázdnou mapu a `grant` vyhodí výjimku `offline`; cubit z [`main.@group:1.cubit`](#symbol-bb4fe6f57e1781d4) s typem `dexcom`, krok přes [`main.@group:1.host`](#symbol-ea55384307da8c56) a [`_settle`](#symbol-2fc1ea4805cd1d23); zaškrtnutí políčka.

**Požadovaný assert contract:** Dlaždice není vidět a je vidět `SnackBar` (`findsOneWidget`).

**Meze:** Text hlášky se nekontroluje. Vazba: [CALC-WIZARD-CGM-CONSENT-STATE](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-815bbd8eb8b4c622"></a>
#### 5.4 U Libre se přihlášení k LibreLinkUp ukáže až po souhlasu

**ID:** `SYMBOL-815bbd8eb8b4c622` · **Volání `testWidgets`:** ř. 238 · **Callback:** `239–257` · **Skupina:** [`main.@group:1`](#symbol-c4efb7ec9d64affa) · **Původní název:** `D) Libre: přihlášení k LibreLinkUp až po souhlasu`

**Příprava:** `getGrantedMap` vrátí prázdnou mapu; cubit z [`main.@group:1.cubit`](#symbol-bb4fe6f57e1781d4) s typem `libre2`, krok přes [`main.@group:1.host`](#symbol-ea55384307da8c56) a [`_settle`](#symbol-2fc1ea4805cd1d23).

**Požadovaný assert contract:** Text `Přihlásit k LibreLinkUp` před zaškrtnutím chybí a po zaškrtnutí je vidět.

**Meze:** Přihlášení se nespouští; kontroluje se jen text tlačítka. Vazba: [CALC-WIZARD-CGM-CONSENT-STATE](../../technika/pruvodce-senzory-nositelnosti-pravidla.md).

<a id="symbol-66f0c7d2c344ef97"></a>
#### 5.5 Chybějící souhlas dá položku s `currentlyGranted = false`

**ID:** `SYMBOL-66f0c7d2c344ef97` · **Volání `test`:** ř. 267 · **Callback:** `267–281` · **Skupina:** [`main.@group:2`](#symbol-dee214912a17b0c6) · **Původní název:** `E) chybějící souhlas ⇒ currentlyGranted = false`

**Příprava:** Atrapa vrátí snímek z [`main.@group:2.snapshot`](#symbol-c60794712a27a57f) s neuděleným `_ucel` a `needsReconsent`; `ReconsentService(repository: repo).check()` s texty ze `setUp`.

**Požadovaný assert contract:** Dotaz není `null`, jediná položka má účel `_ucel` a `currentlyGranted` je `false`.

**Meze:** Verze ani text položky se nekontrolují. Vazba: obnova a první udělení souhlasu nemají vlastní CALC kartu; případ ověřuje jen položku dotazu nebo texty obrazovky.

<a id="symbol-4671103473512315"></a>
#### 5.6 Nový uživatel nevidí text o změně souhlasu

**ID:** `SYMBOL-4671103473512315` · **Volání `testWidgets`:** ř. 313 · **Callback:** `314–325` · **Skupina:** [`main.@group:2`](#symbol-dee214912a17b0c6) · **Původní název:** `F) nový uživatel ⛔ „kdysi kývl(a)", ⛔ „se změnily"`

**Příprava:** Obrazovka přes [`main.@group:2.otevri`](#symbol-5ce356988cf15533) s dotazem z [`main.@group:2.prompt`](#symbol-b110148b4a153311) (`udeleno: false`).

**Požadovaný assert contract:** Žádný text s `kdysi`, chybí `Souhlasy se změnily`, `Odvolat souhlas` a text s `Nové znění`; vidět je `Potřebujeme váš souhlas`, text s `zatím nemáme platný souhlas`, `Souhlasím` a `Nesouhlasím`.

**Meze:** Celé znění obrazovky se nekontroluje. Vazba: obnova a první udělení souhlasu nemají vlastní CALC kartu; případ ověřuje jen položku dotazu nebo texty obrazovky.

<a id="symbol-c1b4ef77d5881d0a"></a>
#### 5.7 Klasická obnova souhlasu zůstane beze změny

**ID:** `SYMBOL-c1b4ef77d5881d0a` · **Volání `testWidgets`:** ř. 327 · **Callback:** `328–336` · **Skupina:** [`main.@group:2`](#symbol-dee214912a17b0c6) · **Původní název:** `F2) klasický re-consent (udělený, starší znění) beze změny`

**Příprava:** Obrazovka přes [`main.@group:2.otevri`](#symbol-5ce356988cf15533) s dotazem z [`main.@group:2.prompt`](#symbol-b110148b4a153311) (`udeleno: true`).

**Požadovaný assert contract:** Vidět je `Souhlasy se změnily`, text s `kdysi kývli`, `Souhlasím s novým zněním` a `Odvolat souhlas`.

**Meze:** Že jde o vykání v množném čísle bez rodu, uvádí komentář; tlačítko `Rozhodnu se později` se nekontroluje. Vazba: obnova a první udělení souhlasu nemají vlastní CALC kartu; případ ověřuje jen položku dotazu nebo texty obrazovky.

### Vlastní pomocné definice a registrace

<a id="symbol-6bfbcf4a0ced687e"></a>
#### `_MockRepo`

**ID:** `SYMBOL-6bfbcf4a0ced687e` · **Umístění:** `51` · **Role:** atrapa nebo třída na oko

Atrapa `ConsentsRepository` z `mocktail`. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-b16759ab85b06cd5), [`main.@setUp:1`](#symbol-614aa172da388eb9).

<a id="symbol-af2ed2d537c606e7"></a>
#### `_MockAppSettingsNotifier`

**ID:** `SYMBOL-af2ed2d537c606e7` · **Umístění:** `53` · **Role:** atrapa nebo třída na oko

Atrapa `AppSettingsNotifier` z `mocktail`. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:1`](#symbol-c4efb7ec9d64affa), [`main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e).

<a id="symbol-103ccf042da359a1"></a>
#### `_MockProfileRepository`

**ID:** `SYMBOL-103ccf042da359a1` · **Umístění:** `55` · **Role:** atrapa nebo třída na oko

Atrapa `ProfileRepository` z `mocktail`. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:1`](#symbol-c4efb7ec9d64affa), [`main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e).

<a id="symbol-36141794332bffe6"></a>
#### `_texty`

**ID:** `SYMBOL-36141794332bffe6` · **Umístění:** `59–71` · **Role:** pomocná definice

Vrátí konstantní `ConsentTexts` verze 5 v jazyce `cs` s jediným textem pro `_ucel`: titulek `Propojení se službami třetích stran`, tělo `PRÁVNÍ ZNĚNÍ ZE SERVERU.`, otisk `hash-3p` a verze textu 3. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho helper [`main.@group:2.prompt`](#symbol-b110148b4a153311), registrace [`main.@setUp:1`](#symbol-614aa172da388eb9).

<a id="symbol-2fc1ea4805cd1d23"></a>
#### `_settle`

**ID:** `SYMBOL-2fc1ea4805cd1d23` · **Umístění:** `73–79` · **Role:** pomocná definice

Doc komentář na ř. 73–74, deklarace na ř. 75: místo `pumpAndSettle` (živá karta podle komentáře točí indikátor) provede `pump` a pak `pump` o 350 ms a ještě jednou o 350 ms. Podle výskytu jména ve zdroji ho používají 4 z 7 případů modulu (č. 5.1, 5.2, 5.3, 5.4).

<a id="symbol-b16759ab85b06cd5"></a>
#### `main`

**ID:** `SYMBOL-b16759ab85b06cd5` · **Umístění:** `81–338` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru. Lokální `void main()` registruje `setUp`, `tearDown` a 2 skupiny; volajícím je testovací framework.

<a id="symbol-614aa172da388eb9"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-614aa172da388eb9` · **Volání:** ř. 86 · **Umístění:** `86–101` · **Role:** registrační kořen

Před každým případem nastaví prázdné `SharedPreferences`, vytvoří atrapu repozitáře (`getTexts` vrátí [`_texty`](#symbol-36141794332bffe6), `grant` uspěje), resetuje `GetIt` a zaregistruje atrapu jako `ConsentsRepository`.

<a id="symbol-206b74e98ff24dd2"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-206b74e98ff24dd2` · **Volání:** ř. 103 · **Umístění:** `103` · **Role:** registrační kořen

Po každém případu resetuje `GetIt`.

<a id="symbol-c4efb7ec9d64affa"></a>
#### `main.@group:1`

**ID:** `SYMBOL-c4efb7ec9d64affa` · **Volání:** ř. 105 · **Umístění:** `105–258` · **Role:** registrační kořen

Skupina `Průvodce — krok „Připojení senzoru"` registruje `setUp` a 4 případy (č. 5.1, 5.2, 5.3, 5.4) a definuje lokální funkce [`main.@group:1.cubit`](#symbol-bb4fe6f57e1781d4), [`main.@group:1.host`](#symbol-ea55384307da8c56).

<a id="symbol-233c3038c3df0d2e"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-233c3038c3df0d2e` · **Volání:** ř. 110 · **Umístění:** `110–118` · **Role:** registrační kořen

Před každým případem skupiny vytvoří nastavení přes `createMockUserSettingsService` a atrapy notifikátoru a profilu; `setLocale` a `updateProfile` uspějí, `getProfile` vrátí `null`.

<a id="symbol-bb4fe6f57e1781d4"></a>
#### `main.@group:1.cubit`

**ID:** `SYMBOL-bb4fe6f57e1781d4` · **Umístění:** `120–125` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-c4efb7ec9d64affa)

Lokální funkce skupiny: vytvoří `WizardCubit` s nastavením, notifikátorem, novou `LibreLinkUpService` a atrapou profilu. Podle výskytu jména ve zdroji ho používají 4 z 7 případů modulu (č. 5.1, 5.2, 5.3, 5.4).

<a id="symbol-ea55384307da8c56"></a>
#### `main.@group:1.host`

**ID:** `SYMBOL-ea55384307da8c56` · **Umístění:** `127–141` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-c4efb7ec9d64affa)

Lokální funkce skupiny: `MaterialApp` v češtině s lokalizacemi aplikace, `BlocProvider` se zadaným cubitem a krokem `CgmConnectStep` sestaveným voláním `build` v `Builder` uvnitř posuvné plochy. Podle výskytu jména ve zdroji ho používají 4 z 7 případů modulu (č. 5.1, 5.2, 5.3, 5.4).

<a id="symbol-dee214912a17b0c6"></a>
#### `main.@group:2`

**ID:** `SYMBOL-dee214912a17b0c6` · **Volání:** ř. 260 · **Umístění:** `260–337` · **Role:** registrační kořen

Skupina `Obrazovka souhlasů — první udělení` registruje 3 případy (č. 5.5, 5.6, 5.7) a definuje lokální funkce [`main.@group:2.snapshot`](#symbol-c60794712a27a57f), [`main.@group:2.otevri`](#symbol-5ce356988cf15533), [`main.@group:2.prompt`](#symbol-b110148b4a153311).

<a id="symbol-c60794712a27a57f"></a>
#### `main.@group:2.snapshot`

**ID:** `SYMBOL-c60794712a27a57f` · **Umístění:** `261–265` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-dee214912a17b0c6)

Lokální funkce skupiny: obalí jediný stav do `ConsentSnapshot` bez zastavených účelů a s prázdnou lhůtou. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 5.5).

<a id="symbol-5ce356988cf15533"></a>
#### `main.@group:2.otevri`

**ID:** `SYMBOL-5ce356988cf15533` · **Umístění:** `283–298` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-dee214912a17b0c6)

Lokální funkce skupiny: plátno 1200 × 3000 s poměrem pixelů 1,0 (s vrácením po testu), vykreslí `ReconsentPage` se zadaným dotazem, atrapou a novou `ReconsentService` a počká na ustálení. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 5.6, 5.7).

<a id="symbol-b110148b4a153311"></a>
#### `main.@group:2.prompt`

**ID:** `SYMBOL-b110148b4a153311` · **Umístění:** `300–311` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-dee214912a17b0c6)

Lokální funkce skupiny: `ReconsentPrompt` verze 5 v jazyce `cs` s jedinou položkou `_ucel` a textem z [`_texty`](#symbol-36141794332bffe6); při `udeleno` je `grantedVersion` 2 a `currentlyGranted` `true`, jinak `null` a `false`. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 5.6, 5.7).

## Modul 6: `b7_graf_bez_prostriku_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/b7_graf_bez_prostriku_2026_09_30_test.dart`

Případ 6.1 volá čistou funkci [`dashboardChartDoses`](../mobile/prehled-oura-a-iob.md#symbol-1c4a8b68281f9ca2); případ 6.2 vykreslí skutečnou kartu [`CgmCombinedCard`](../mobile/prehled-cgm-a-graf.md#symbol-227185b0fded7d32) ze stavu [`DashboardState`](../mobile/dashboard-udalosti-a-stav.md#symbol-d3033614a9234f10) a čte svislé čáry dávek přímo z vykresleného grafu `LineChart`. Hlavička souboru (B7) uvádí přání majitele, aby se prostřik pera v grafu nekreslil, a historickou poznámku o dřívějším šedém popisku prostřiku; to jsou tvrzení komentáře. Glykémie je v mmol/l, dávky inzulinu v U; všechny hodnoty jsou syntetické.

### Dohledatelné test cases

<a id="symbol-415ce65da7a7e218"></a>
#### 6.1 Výběr dávek pro graf vyřadí prostřik a ponechá skutečnou dávku

**ID:** `SYMBOL-415ce65da7a7e218` · **Volání `test`:** ř. 47 · **Callback:** `47–54` · **Původní název:** `dashboardChartDoses: prostřik ven, skutečné dávky zůstávají`

**Příprava:** Z [`_davka`](#symbol-8a2ccff7a6ee4067) dávka 2 U označená jako prostřik a dávka 6 U se stejným časem 30. 9. 2026 8:00.

**Požadovaný assert contract:** `dashboardChartDoses` vrátí jen dávku s `localId` 2.

**Meze:** Jiné stavy dávky (smazaná, nesynchronizovaná) se nezkouší. Vazba: výběr dávek do grafu nemá vlastní CALC kartu; případ ověřuje jen vyřazení prostřiku ze zobrazení, ne výpočet dávky ani IOB.

<a id="symbol-f9f4da8034f61bee"></a>
#### 6.2 V grafu je svislá čára jen skutečné dávky 6 U

**ID:** `SYMBOL-f9f4da8034f61bee` · **Volání `testWidgets`:** ř. 56 · **Callback:** `57–94` · **Původní název:** `⭐ v grafu je čára jen skutečné dávky (6U), prostřik ⛔`

**Příprava:** `DashboardState` ve stavu `loaded` s aktuální glykémií 6,1 mmol/l, zdrojem `libre_api`, řadou glykémií po 5 minutách za posledních 150 minut a dávkami z [`_davka`](#symbol-8a2ccff7a6ee4067): prostřik 2 U před 40 min a dávka 6 U před 38 min; karta `CgmCombinedCard` v `MaterialApp` v češtině, jeden `pump`.

**Požadovaný assert contract:** Svislé čáry `extraLinesData` grafu jsou právě 1, popisek té čáry je `6U` a žádný popisek neobsahuje `test průtoku`.

**Meze:** Barva, poloha ani čas čáry se nekontrolují. Čas je skutečné „teď“ testu, ne pevný okamžik. Vazba: výběr dávek do grafu nemá vlastní CALC kartu; případ ověřuje jen vyřazení prostřiku ze zobrazení, ne výpočet dávky ani IOB.

### Vlastní pomocné definice a registrace

<a id="symbol-8a2ccff7a6ee4067"></a>
#### `_davka`

**ID:** `SYMBOL-8a2ccff7a6ee4067` · **Umístění:** `27–44` · **Role:** pomocná definice

Sestaví `InsulinDoseRow` se zadaným ID, množstvím v U a časem: typ `rapid`, inzulin `NovoRapid`, zdroj `novopen6`, synchronizovaný a nesmazaný; `isPrime` podle parametru `prostrik` (výchozí `false`). Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

<a id="symbol-15ac85f64b43a1af"></a>
#### `main`

**ID:** `SYMBOL-15ac85f64b43a1af` · **Umístění:** `46–95` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 případy na nejvyšší úrovni; volajícím je testovací framework.

## Modul 7: `dashboard_bloc_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/dashboard_bloc_test.dart`

Modul zkouší produkční [`DashboardBloc`](../mobile/dashboard-bloc.md#symbol-a27957f9dbb17ba4) a jeho stav [`DashboardState`](../mobile/dashboard-udalosti-a-stav.md#symbol-d3033614a9234f10) nad atrapami DAO glykémií a dávek, repozitářů, konektivity a sdílenými atrapami synchronizace a nastavení (`createMockSyncService`, `createMockUserSettingsService`, mimo modul, nečteny). V inventáři má vlastní identitu případu jen `test` na začátku skupiny; registrace `blocTest` identitu nemají a jejich closure `build`, `act`, `verify`, `seed` a `expect` jsou vnořené closure s vlastníkem skupina (tabulka vnořených closure níže popisuje, co každá registrace požaduje). Požadavky registrací `DashboardStarted načte poslední glykémii z lokální DB` a `výchozí chování se dvěma zdroji = nejnovější vyhrává (beze změny)` na aktuální glykémii se vážou na [CALC-CGM-MOBILE-SELECTION](../../medicina/volba-cgm.md), požadavky na zónu (táž první registrace a `DashboardCgmUpdated updates glucose and recalculates zone`) na [CALC-CGM-ZONE-ORDER](../../technika/synteticky-cgm-a-sdilene-typy.md#calc-cgm-zone-order) a požadavky registrací `výrazný rozpor mezi senzory se propíše do stavu` a `běžný rozdíl mezi senzory rozpor NEHLÁSÍ` na [CALC-CGM-MOBILE-DISCREPANCY](../../medicina/volba-cgm.md); výběr, prahy ani zóny tato stránka nehodnotí. Hlavička souboru (B2-e) popisuje příčinu dřívějšího občasného selhání a opravu v testu: prázdné `SharedPreferences` v `setUp`, `Dio` bez sítě z [`offlineDio`](#symbol-271cbbb81c1b5d27) a čekání na platformní zprávy v `tearDown`; komentář nad [`main.startAndAwaitLoaded`](#symbol-2c9654acaf754041) vysvětluje čekání na výsledek místo pevné prodlevy. Přijatá stránka [Testy mobilu: zbytky V5 a souběh přehledu](mobil-zbytky-v5-zaloha-cgm-akcent-kontrast-soubeh-prehledu-fotky-katalogu-a-garmin-metriky.md) popisuje jiný test, který tento soubor čte jako text a hlídá v něm opravu harnessu. Glykémie je v mmol/l; hodnoty jsou syntetické.

### Dohledatelné test cases

<a id="symbol-eb82147299def2e7"></a>
#### 7.1 Počáteční stav blocu je načítání

**ID:** `SYMBOL-eb82147299def2e7` · **Volání `test`:** ř. 232 · **Callback:** `232–236` · **Skupina:** [`main.@group:1`](#symbol-851fd06b27adcfd8) · **Původní název:** `initial state is loading`

**Příprava:** Bloc z [`main.createBloc`](#symbol-3ab25615be6713d5) s atrapami ze `setUp`.

**Požadovaný assert contract:** `state.status` je hned po vytvoření `DashboardStatus.loading`.

**Meze:** Žádná událost se nepřidá; bloc se po kontrole zavře bez čekání. Vazba: počáteční stav přehledu nemá CALC kartu; případ ověřuje jen výchozí hodnotu stavu.

### Vlastní pomocné definice a registrace

<a id="symbol-2a818a62a84c7406"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-2a818a62a84c7406` · **Umístění:** `55` · **Role:** atrapa nebo třída na oko

Atrapa `ProfileRepository` z `mocktail`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-751a49c7a0c7b3fc), [`main.@setUp:1`](#symbol-d10de18db30d6cd7).

<a id="symbol-ce6b760633d1706d"></a>
#### `MockMealEventRepository`

**ID:** `SYMBOL-ce6b760633d1706d` · **Umístění:** `57` · **Role:** atrapa nebo třída na oko

Atrapa `MealEventRepository` z `mocktail`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-751a49c7a0c7b3fc), [`main.@setUp:1`](#symbol-d10de18db30d6cd7).

<a id="symbol-dcb1972a677baa7a"></a>
#### `MockConnectivityService`

**ID:** `SYMBOL-dcb1972a677baa7a` · **Umístění:** `59` · **Role:** atrapa nebo třída na oko

Atrapa `ConnectivityService` z `mocktail`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-751a49c7a0c7b3fc), [`main.@setUp:1`](#symbol-d10de18db30d6cd7).

<a id="symbol-81ef4a3e987dddfa"></a>
#### `MockGlucoseReadingDao`

**ID:** `SYMBOL-81ef4a3e987dddfa` · **Umístění:** `61` · **Role:** atrapa nebo třída na oko

Atrapa `GlucoseReadingDao` z `mocktail`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-751a49c7a0c7b3fc), [`main.@setUp:1`](#symbol-d10de18db30d6cd7).

<a id="symbol-2b948e3728a4753e"></a>
#### `MockInsulinDoseDao`

**ID:** `SYMBOL-2b948e3728a4753e` · **Umístění:** `63` · **Role:** atrapa nebo třída na oko

Atrapa `InsulinDoseDao` z `mocktail`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-751a49c7a0c7b3fc), [`main.@setUp:1`](#symbol-d10de18db30d6cd7).

<a id="symbol-271cbbb81c1b5d27"></a>
#### `offlineDio`

**ID:** `SYMBOL-271cbbb81c1b5d27` · **Umístění:** `65–80` · **Role:** pomocná definice

Doc komentář na ř. 65–67, deklarace na ř. 68: `Dio` s interceptorem, který jakýkoli požadavek hned odmítne jako odpověď 404; podle komentáře to `_onGarminCIQRefresh` tiše ignoruje (produkční kód nečten). Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho helper [`main.createBloc`](#symbol-3ab25615be6713d5).

<a id="symbol-751a49c7a0c7b3fc"></a>
#### `main`

**ID:** `SYMBOL-751a49c7a0c7b3fc` · **Umístění:** `82–408` · **Role:** registrační kořen

Registrační kořen; nejdřív inicializuje testovací binding Flutteru a deklaruje sdílené atrapy. Lokální `void main()` registruje `setUp`, `tearDown` a 1 skupinu a definuje lokální funkce [`main.createBloc`](#symbol-3ab25615be6713d5), [`main.reading`](#symbol-c95aff2c96d73098), [`main.sourceReading`](#symbol-0540e4256bdc94c0), [`main.startAndAwaitLoaded`](#symbol-2c9654acaf754041); volajícím je testovací framework.

<a id="symbol-d10de18db30d6cd7"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d10de18db30d6cd7` · **Volání:** ř. 97 · **Umístění:** `97–136` · **Role:** registrační kořen

Před každým případem nastaví prázdné `SharedPreferences`, vytvoří atrapy DAO glykémií a dávek, repozitáře jídel, konektivity a profilu, skutečnou `LibreLinkUpService` a sdílené atrapy synchronizace a nastavení. Výchozí odpovědi: profil `null`, prázdné streamy jídel, glykémií a dávek, konektivita online, žádné poslední čtení a prázdné seznamy pro výběr aktuální glykémie a pro IOB.

<a id="symbol-146e2c06e59a743b"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-146e2c06e59a743b` · **Volání:** ř. 138 · **Umístění:** `138–147` · **Role:** registrační kořen

Po každém případu počká nejvýš 5 s na dokončení rozběhnutých platformních zpráv; chybu čekání spolkne.

<a id="symbol-3ab25615be6713d5"></a>
#### `main.createBloc`

**ID:** `SYMBOL-3ab25615be6713d5` · **Umístění:** `149–159` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-751a49c7a0c7b3fc)

Lokální funkce `main`: `DashboardBloc` se všemi atrapami, skutečnou `LibreLinkUpService` a `Dio` z [`offlineDio`](#symbol-271cbbb81c1b5d27). Podle výskytu jména ve zdroji ho používá jediný případ modulu; dále registrace [`main.@group:1`](#symbol-851fd06b27adcfd8).

<a id="symbol-c95aff2c96d73098"></a>
#### `main.reading`

**ID:** `SYMBOL-c95aff2c96d73098` · **Umístění:** `161–173` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-751a49c7a0c7b3fc)

Lokální funkce `main`: řádek `GlucoseReadingRow` se zadanou hodnotou v mmol/l, časem teď a zdrojem `libre_api`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho registrace [`main.@group:1`](#symbol-851fd06b27adcfd8).

<a id="symbol-0540e4256bdc94c0"></a>
#### `main.sourceReading`

**ID:** `SYMBOL-0540e4256bdc94c0` · **Umístění:** `176–193` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-751a49c7a0c7b3fc)

Lokální funkce `main` (doc komentář na ř. 175 nad deklarací): řádek se zadanou hodnotou v mmol/l a zdrojem, starý `minutesAgo` minut; `localId` je `hashCode` hodnoty. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho registrace [`main.@group:1`](#symbol-851fd06b27adcfd8).

<a id="symbol-2c9654acaf754041"></a>
#### `main.startAndAwaitLoaded`

**ID:** `SYMBOL-2c9654acaf754041` · **Umístění:** `223–229` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-751a49c7a0c7b3fc)

Lokální funkce `main`: nejdřív se přihlásí k odběru stavu a čeká na `loaded` s limitem 10 s, potom přidá `DashboardStarted` a vrátí čekání. Registrace `blocTest` ji předávají jako `act`. Podle výskytu jména ve zdroji ho jediný případ modulu nepoužívá přímo; používá ho registrace [`main.@group:1`](#symbol-851fd06b27adcfd8).

<a id="symbol-851fd06b27adcfd8"></a>
#### `main.@group:1`

**ID:** `SYMBOL-851fd06b27adcfd8` · **Volání:** ř. 231 · **Umístění:** `231–407` · **Role:** registrační kořen

Skupina `DashboardBloc` registruje 1 případ (č. 7.1). Dále registruje `blocTest` bez vlastní identity; jejich closure jsou v tabulce vnořených closure.

## Modul 8: `t1a_legenda_vyhlazeni_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/t1a_legenda_vyhlazeni_2026_09_29_test.dart`

Případy vykreslují produkční legendu [`ChartSmoothingLegend`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-b6c82f5933f0de33) přes lokální funkci [`main.host`](#symbol-ebf848dc158d5e30) a čtou texty lokalizací `AppLocalizations`. Hlavička souboru (T1-24) uvádí důvod: tester se ptal, co znamená „vyhlazeno“ vedle cílového rozmezí. Tvrzení hlavičky, že data, statistiky i upozornění pracují s naměřenými hodnotami, je tvrzení komentáře; produkční výpočty se nečetly. Cílové rozmezí v textu popisku je glykémie v mmol/l.

### Dohledatelné test cases

<a id="symbol-d8464efc8edaffb3"></a>
#### 8.1 Popisek zůstane a klepnutí ukáže vysvětlení

**ID:** `SYMBOL-d8464efc8edaffb3` · **Volání `testWidgets`:** ř. 37 · **Callback:** `37–55` · **Původní název:** `1) popisek zůstal a ťuknutí ukáže vysvětlení`

**Příprava:** Legenda přes [`main.host`](#symbol-ebf848dc158d5e30) v jazyce `cs` s textem `Cíl 3.9–10.0 · Vyhlazeno` (písmo 11, šedé).

**Požadovaný assert contract:** Text `Cíl 3.9–10.0 · Vyhlazeno` a ikona `Icons.info_outline` jsou vidět; po klepnutí na klíč `t1a_legenda_vyhlazeni` je vidět `AlertDialog` s textem obsahujícím `jen pro oko` a text obsahující `naměřenými hodnotami`; po klepnutí na `TextButton` dialog zmizí.

**Meze:** Celé znění vysvětlení se nekontroluje; text popisku dodává test, cílové rozmezí v mmol/l je jen jeho součástí. Vazba: vysvětlení vyhlazení grafu je text a ovládání legendy, ne výpočet; vlastní CALC karta není.

<a id="symbol-e262d871933eb22e"></a>
#### 8.2 Vysvětlení je v češtině, angličtině i slovenštině neprázdné a liší se od češtiny

**ID:** `SYMBOL-e262d871933eb22e` · **Volání `test`:** ř. 57 · **Callback:** `57–67` · **Původní název:** `2) EN / CS / SK: vysvětlení neprázdné a různé`

**Příprava:** Lokalizace `cs`, `en` a `sk` načtené přes `AppLocalizations.delegate.load`.

**Požadovaný assert contract:** Titulek i tělo vysvětlení jsou u každého jazyka po oříznutí neprázdné; tělo `en` i tělo `sk` se liší od těla `cs`.

**Meze:** Rozdíl angličtiny proti slovenštině ani věcný obsah překladů se nekontroluje. Vazba: vysvětlení vyhlazení grafu je text a ovládání legendy, ne výpočet; vlastní CALC karta není.

### Vlastní pomocné definice a registrace

<a id="symbol-263cb715beb88e24"></a>
#### `main`

**ID:** `SYMBOL-263cb715beb88e24` · **Umístění:** `22–68` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 případy na nejvyšší úrovni a definuje lokální funkci [`main.host`](#symbol-ebf848dc158d5e30); volajícím je testovací framework.

<a id="symbol-ebf848dc158d5e30"></a>
#### `main.host`

**ID:** `SYMBOL-ebf848dc158d5e30` · **Umístění:** `23–35` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-263cb715beb88e24)

Lokální funkce `main`: `MaterialApp` v zadaném jazyce s lokalizacemi aplikace a uprostřed legenda `ChartSmoothingLegend` s textem `Cíl 3.9–10.0 · Vyhlazeno` a šedým písmem velikosti 11. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 8.1).

## Modul 9: `t2a_garmin_sloty_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/t2a_garmin_sloty_2026_09_30_test.dart`

Případy skládají odpověď serveru přes [`_novyServer`](#symbol-56babac4d6aaec65) a [`_m`](#symbol-a06191d2ffc30099), převádějí ji přes [`GarminCIQData.fromJson`](../mobile/garmin-hc-modely.md#symbol-6d4b287b3b37d136) (helper [`_data`](#symbol-b478434aee359b9b)) do [`GarminCIQData`](../mobile/garmin-hc-modely.md#symbol-48542a003505062b) a vykreslují kartu [`GarminCiqDashboardCard`](../mobile/garmin-token-ui-a-sloty.md#symbol-384b0dc69ea7953c) přes [`_host`](#symbol-7c45c8daeb6a3ffd); případ 9.4 čte i [`GarminCIQData.metric`](../mobile/garmin-hc-modely.md#symbol-7845a0535583346c) a případ 9.7 volá přímo [`GarminMetricValue.fromJson`](../mobile/garmin-hc-modely.md#symbol-aed14e125f624f2f). „Teď“ je pevné místní `_now` 29. 9. 2026 12:00 (proměnná modulu, ne identita), takže časy nezávisí na časovém pásmu stroje. Hlavička odkazuje na kontrakt `KONTRAKT-GARMIN-METRIKY.md` (nečten) a vyjmenovává mutace, které mají případy zachytit. Tep je v tepech za minutu, kalorie v kcal, vzdálenost v m a km.

### Dohledatelné test cases

<a id="symbol-26c9cbc781af8522"></a>
#### 9.1 Výchozí sloty ukážou tep, Body Battery, stres a kroky se stářím

**ID:** `SYMBOL-26c9cbc781af8522` · **Volání `testWidgets`:** ř. 115 · **Callback:** `116–134` · **Původní název:** `1) ⭐ výchozí 4 sloty = dnešní TF, Body Battery, stres, kroky`

**Příprava:** Karta z [`_host`](#symbol-7c45c8daeb6a3ffd) s výchozími sloty a daty z [`_data`](#symbol-b478434aee359b9b) nad [`_novyServer`](#symbol-56babac4d6aaec65) (nejnovější data před 2 min, Body Battery před 90 min).

**Požadovaný assert contract:** Vidět jsou texty obsahující `TF (tep)`, `Body Battery (energie těla)`, `Stres` a `Kroky`; hodnoty `64 bpm`, `55` (index bez procent), `22 (Klidný)` a `8123`; žádný text s ikonou baterie; u Body Battery stáří `před 1 h` a v hlavičce `před 2 min`.

**Meze:** Barvy ani pořadí slotů se nekontrolují. Že stáří u hodnoty plyne z rozdílu 88 min proti hlavičce, uvádí komentář. Vazba: [CALC-DASH-GARMIN-SLOTS](../../technika/prehled-rozlozeni.md#calc-dash-garmin-slots), [CALC-GARMIN-SLOT-DAY-VIEW](../../technika/garmin-token-ui-a-sloty.md#calc-garmin-slot-day-view), [CALC-MOBILE-GARMIN-METRIC-AGE](../../technika/garmin-hc-modely.md).

<a id="symbol-ecef42687625e3d1"></a>
#### 9.2 Chybějící hodnota je pomlčka, naměřená nula je nula

**ID:** `SYMBOL-ecef42687625e3d1` · **Volání `testWidgets`:** ř. 136 · **Callback:** `137–159` · **Původní název:** `2) ⛔ chybějící hodnota = „—", naměřená 0 = „0"`

**Příprava:** Karta z [`_host`](#symbol-7c45c8daeb6a3ffd) se sloty `spo2`, `floors`, `respiration` a `distance` nad daty z [`_data`](#symbol-b478434aee359b9b) a [`_novyServer`](#symbol-56babac4d6aaec65).

**Požadovaný assert contract:** Ve slotu `garmin_slot_spo2` je `—`, žádný text neobsahuje `0 %`, ve slotu `garmin_slot_floors` je `0` a vidět jsou `14,5 /min` a `6,1 km`.

**Meze:** Formát ostatních jednotek se nezkouší. Vazba: [CALC-GARMIN-SLOT-DAY-VIEW](../../technika/garmin-token-ui-a-sloty.md#calc-garmin-slot-day-view).

<a id="symbol-27393a1c63760eaa"></a>
#### 9.3 Včerejší denní součet kroků se nevydává za dnešní

**ID:** `SYMBOL-27393a1c63760eaa` · **Volání `testWidgets`:** ř. 161 · **Callback:** `161–189` · **Původní název:** `3) ⛔ včerejší day_total se nevydává za dnešní`

**Příprava:** Data z [`_novyServer`](#symbol-56babac4d6aaec65) s kroky z [`_m`](#symbol-a06191d2ffc30099) naměřenými včera ve 22:30 (`day_total`, 8123); karta z [`_host`](#symbol-7c45c8daeb6a3ffd) nad [`_data`](#symbol-b478434aee359b9b).

**Požadovaný assert contract:** Ve slotu `garmin_slot_steps` není `8123`, je tam `—` a `včera`.

**Meze:** Jiné denní součty než kroky se nezkouší. Vazba: [CALC-GARMIN-SLOT-DAY-VIEW](../../technika/garmin-token-ui-a-sloty.md#calc-garmin-slot-day-view).

<a id="symbol-ff317394e1089ad1"></a>
#### 9.4 Starý tvar odpovědi bez `dashboard_metrics` použije ploché klíče

**ID:** `SYMBOL-ff317394e1089ad1` · **Volání `testWidgets`:** ř. 191 · **Callback:** `192–234` · **Původní název:** `4) starý backend bez dashboard_metrics ⇒ ploché klíče, zbytek —`

**Příprava:** JSON bez `dashboard_metrics` s časovou značkou před 3 min, plochými klíči (`heart_rate` 64, `stress` 22, `steps` 8123, `body_battery` `null`) a blokem `metrics` s Body Battery 55 před 90 min; převod přes [`_data`](#symbol-b478434aee359b9b).

**Požadovaný assert contract:** `hasDashboardMetrics` je `false`; `metric` dá `heart_rate` 64 a `body_battery` 55 a u `resting_heart_rate` hlásí chybějící hodnotu. Na kartě z [`_host`](#symbol-7c45c8daeb6a3ffd) se sloty `heart_rate`, `body_battery`, `resting_heart_rate` a `steps` jsou vidět `64 bpm`, `55` a `8123` a ve slotu `garmin_slot_resting_heart_rate` je `—`.

**Meze:** Stáří hodnot ze starého tvaru se nekontroluje. Vazba: záložní čtení starého tvaru odpovědi nemá vlastní CALC kartu; případ ověřuje jen převod plochých klíčů.

<a id="symbol-69e3a9a4f2e68d52"></a>
#### 9.5 Poškozená položka kartu neshodí a počítá se jako chybějící

**ID:** `SYMBOL-69e3a9a4f2e68d52` · **Volání `testWidgets`:** ř. 236 · **Callback:** `237–259` · **Původní název:** `5) poškozená položka ⛔ neshodí kartu (= chybí)`

**Příprava:** Data z [`_novyServer`](#symbol-56babac4d6aaec65) s `heart_rate` přepsaným na řetězec `nesmysl` a `stress` s časem `včera odpoledne`; převod přes [`_data`](#symbol-b478434aee359b9b), karta z [`_host`](#symbol-7c45c8daeb6a3ffd).

**Požadovaný assert contract:** `metric` hlásí chybějící hodnotu u `heart_rate`, `stress` i `neznama_budouci_metrika`; vykreslení proběhne bez výjimky (`takeException` je `null`) a na kartě jsou právě 2 texty `—`.

**Meze:** Proč neznámá metrika chybí, případ nevysvětluje; jen to požaduje. Vazba: odolnost převodu vůči poškozené položce nemá vlastní CALC kartu.

<a id="symbol-c7d03bb4cd25760c"></a>
#### 9.6 Hodinky mlčí 54 min: karta řekne proč, při pozastavení ne

**ID:** `SYMBOL-c7d03bb4cd25760c` · **Volání `testWidgets`:** ř. 261 · **Callback:** `262–282` · **Původní název:** `6) T1-07: hodinky 54 min mlčí ⇒ řekne proč, ne „před 54min"`

**Příprava:** Karta z [`_host`](#symbol-7c45c8daeb6a3ffd) nad [`_data`](#symbol-b478434aee359b9b) a [`_novyServer`](#symbol-56babac4d6aaec65) s nejnovějšími daty před 54 min; potom totéž s `paused: true`.

**Požadovaný assert contract:** Nejdřív je vidět text obsahující `hodinky neposlaly data 54 min` a `nejsou na ruce?`; s `paused: true` text `hodinky neposlaly data` chybí.

**Meze:** Mez stáří, od které se varování ukáže, se nezkouší; jen 54 min. Vazba: varování v hlavičce karty nemá vlastní CALC kotvu; případ ověřuje jen text podle stáří dat.

<a id="symbol-14f6faf6e06d1afc"></a>
#### 9.7 Záporné stáří se ořízne na nulu, hodnota bez času chybí

**ID:** `SYMBOL-14f6faf6e06d1afc` · **Volání `test`:** ř. 284 · **Callback:** `284–302` · **Původní název:** `7) záporné / chybějící stáří: nikdy záporné, bez času ⇒ chybí`

**Příprava:** `GarminMetricValue.fromJson` pro `heart_rate` 70 s časem `_now` a záporným `age_seconds` a pro `floors` 3 bez času i stáří (`day_total`).

**Požadovaný assert contract:** `ageSeconds` první hodnoty je 0; druhá má `isMissing` `true` a `kind` `day_total`.

**Meze:** Jiné záporné hodnoty se nezkouší. Vazba: ořez stáří patří modelu metriky; vlastní CALC kotva v přijatých stránkách není.

### Vlastní pomocné definice a registrace

<a id="symbol-e0b81abd31a7071f"></a>
#### `_iso`

**ID:** `SYMBOL-e0b81abd31a7071f` · **Umístění:** `32` · **Role:** pomocná definice

Převede místní čas na řetězec ISO v UTC. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 9.4, 9.7); dále helpery [`_m`](#symbol-a06191d2ffc30099), [`_novyServer`](#symbol-56babac4d6aaec65).

<a id="symbol-a06191d2ffc30099"></a>
#### `_m`

**ID:** `SYMBOL-a06191d2ffc30099` · **Umístění:** `34–50` · **Role:** pomocná definice

Položka metriky: hodnota, `measured_at` a `age_seconds` odvozené od `_now` minus `ago` (výchozí 2 min) nebo od `at`; při chybějící hodnotě jsou `measured_at` i `age_seconds` `null`. Dále jednotka a druh (výchozí `sample`). Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 9.3); dále helper [`_novyServer`](#symbol-56babac4d6aaec65).

<a id="symbol-56babac4d6aaec65"></a>
#### `_novyServer`

**ID:** `SYMBOL-56babac4d6aaec65` · **Umístění:** `52–87` · **Role:** pomocná definice

Doc komentář na ř. 52, deklarace na ř. 53: odpověď nového serveru podle kontraktu (kap. 7) s blokem `dashboard_metrics`: tep 64 bpm, Body Battery 55 před 90 min, stres 22 před 12 min, kroky 8123 za den, klidový tep 52 jako průměr `avg_7d`, kalorie 1834 kcal, patra 0, aktivní minuty 42, dech 14,5 za minutu, SpO2 bez hodnoty, vzdálenost 6120 m a neznámá budoucí metrika; volitelné přepsání položek, ploché klíče a časová značka `_now` minus `newest` (výchozí 2 min). Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 9.1, 9.2, 9.3, 9.5, 9.6).

<a id="symbol-b478434aee359b9b"></a>
#### `_data`

**ID:** `SYMBOL-b478434aee359b9b` · **Umístění:** `89–90` · **Role:** pomocná definice

Převede JSON přes `GarminCIQData.fromJson` s časem přijetí `_now`. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 9.1, 9.2, 9.3, 9.4, 9.5, 9.6).

<a id="symbol-7c45c8daeb6a3ffd"></a>
#### `_host`

**ID:** `SYMBOL-7c45c8daeb6a3ffd` · **Umístění:** `92–112` · **Role:** pomocná definice

Karta `GarminCiqDashboardCard` v `MaterialApp` v češtině s odsazením 16, zadanými daty, sloty (výchozí `GarminMetricKeys.defaultSlots`), příznakem `paused` a hodinami vracejícími `_now`. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 9.1, 9.2, 9.3, 9.4, 9.5, 9.6).

<a id="symbol-28e677d7942fef16"></a>
#### `main`

**ID:** `SYMBOL-28e677d7942fef16` · **Umístění:** `114–303` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 7 případů na nejvyšší úrovni; volajícím je testovací framework.

## Modul 10: `t2a_legenda_48dp_2026_09_30_test.dart`

**Zdroj:** `mobile/test/presentation/dashboard/t2a_legenda_48dp_2026_09_30_test.dart`

Případy vykreslí kartu z lokální funkce modulu [`_karta`](#symbol-b32304c672d5dab0) s produkční legendou [`ChartSmoothingLegend`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-b6c82f5933f0de33) a obalem [`ExpandedHitArea`](../mobile/prehled-ui-legenda-tir-hodnota-stitek.md#symbol-35573724e2b5edb1) a zkoušejí plochu dotyku legendy pod grafem. Hlavička souboru (T2-A) popisuje požadavek na plochu dotyku 48 dp bez zmenšení grafu, mutace, které mají případy zachytit, a historickou poznámku „dnes spadne“. Konstanty `_grafKey` a `_legendaRadek` jsou klíče modulu, ne identity. Cílové rozmezí v textu popisku je glykémie v mmol/l.

### Dohledatelné test cases

<a id="symbol-93203280c58112ed"></a>
#### 10.1 Klepnutí nad i pod legendu otevře vysvětlení, klepnutí nad legendu inzulinu a jídla ne

**ID:** `SYMBOL-93203280c58112ed` · **Volání `testWidgets`:** ř. 74 · **Callback:** `75–101` · **Původní název:** `1) ťuknutí 15 px NAD popiskem (pás osy X) otevře vysvětlení`

**Příprava:** Karta z [`_karta`](#symbol-b32304c672d5dab0) s `rozsireno: true`.

**Požadovaný assert contract:** Klepnutí 15 px nad střed legendy s klíčem `t1a_legenda_vyhlazeni` otevře `AlertDialog`; po zavření klepnutí 6 px pod spodní hranu legendy dialog otevře znovu; klepnutí 10 px od levého okraje a 15 px nad řádkem legendy (nad `IgnorePointer` s texty inzulinu a jídla) dialog neotevře.

**Meze:** Že dotyk v posledním bodě dostane graf, se nekontroluje; jen to, že dialog chybí. Výška plochy se tu neměří (případ 10.2). Vazba: rozšíření plochy dotyku je rozložení obrazovky bez výpočtu; vlastní CALC karta není.

<a id="symbol-d3b8524c2f71c7be"></a>
#### 10.2 Graf má s rozšířením i bez něj stejnou velikost a bod nad řádkem patří legendě

**ID:** `SYMBOL-d3b8524c2f71c7be` · **Volání `testWidgets`:** ř. 103 · **Callback:** `104–128` · **Původní název:** `2) ⛔ graf má stejnou výšku s rozšířením i bez něj`

**Příprava:** Karta z [`_karta`](#symbol-b32304c672d5dab0) nejdřív bez rozšíření, potom s rozšířením.

**Požadovaný assert contract:** Velikost grafu s klíčem `_grafKey` je s rozšířením i bez něj stejná; výška řádku `_legendaRadek` je menší než 48; `hitTest` render objektu `ExpandedHitArea` v bodě 20 px od pravého okraje a `nahoru - 1` px nad řádkem, kde `nahoru` je 48 minus výška řádku minus 10, vrátí `true`.

**Meze:** Komentář na ř. 119 uvádí pevných 20 px nad řádkem; skutečný odstup `nahoru - 1` závisí na výšce řádku v testovacím písmu a případ ho s pevným číslem neporovnává. Plochu 48 dp dokládá jediným bodem. Vazba: rozšíření plochy dotyku je rozložení obrazovky bez výpočtu; vlastní CALC karta není.

### Vlastní pomocné definice a registrace

<a id="symbol-b32304c672d5dab0"></a>
#### `_karta`

**ID:** `SYMBOL-b32304c672d5dab0` · **Umístění:** `25–71` · **Role:** pomocná definice

Doc komentář na ř. 25–26, deklarace na ř. 27: `MaterialApp` v češtině s pevným sloupcem 780 × 312. Nahoře graf `Expanded` s prázdným `onTap` a klíčem `_grafKey`, pod ním mezera 4, řádek legendy (`IgnorePointer` s texty inzulinu a jídla, mezera a `ChartSmoothingLegend` s textem `Cíl 3.9–10.0 · Vyhlazeno`) podle `rozsireno` v obalu `ExpandedHitArea` s `extendBelow` 10 nebo bez něj a spodní okraj 10. Komentář uvádí, že jde o stejnou stavbu jako v `CgmCombinedCard` (produkční soubor nečten). Podle výskytu jména ve zdroji ho používají všechny 2 případy modulu.

<a id="symbol-e53522c92712118a"></a>
#### `main`

**ID:** `SYMBOL-e53522c92712118a` · **Umístění:** `73–129` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 případy na nejvyšší úrovni; volajícím je testovací framework.

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-2e36c3e70fea8df4"></a>`SYMBOL-2e36c3e70fea8df4` · 136 | `main.@group:2.@test:1.@expect:1`, closure `expect` | [případ 2.4 `main.@group:2.@test:1`](#symbol-84878122fb0de440) | Odložené volání `klient.revoke('third_party_integrations')`, které matcher `throwsA` spustí a čeká jeho výjimku. |
| <a id="symbol-84c3b919248287f1"></a>`SYMBOL-84c3b919248287f1` · 68–73 | `main.@setUp:1.@when:1`, closure `when` | [registrace `main.@setUp:1`](#symbol-147da6a5e9b7e4ce) | Výběr volání `repo.grant` s libovolným účelem, verzí, jazykem a otiskem. |
| <a id="symbol-2c68b821d067f088"></a>`SYMBOL-2c68b821d067f088` · 73 | `main.@setUp:1.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-147da6a5e9b7e4ce) | Odpověď: úspěšné dokončení. |
| <a id="symbol-41e1930c14c42d08"></a>`SYMBOL-41e1930c14c42d08` · 74 | `main.@setUp:1.@when:2`, closure `when` | [registrace `main.@setUp:1`](#symbol-147da6a5e9b7e4ce) | Výběr volání `repo.revoke` s libovolným účelem. |
| <a id="symbol-b7563605a815c100"></a>`SYMBOL-b7563605a815c100` · 74 | `main.@setUp:1.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-147da6a5e9b7e4ce) | Odpověď: úspěšné dokončení. |
| <a id="symbol-23055afefab9a39a"></a>`SYMBOL-23055afefab9a39a` · 82 | `main.@group:1.@test:1.@when:1`, closure `when` | [případ 4.1 `main.@group:1.@test:1`](#symbol-6c1b8335d61e0313) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-a52b610fdeaec380"></a>`SYMBOL-a52b610fdeaec380` · 83 | `main.@group:1.@test:1.@thenAnswer:1`, closure `thenAnswer` | [případ 4.1 `main.@group:1.@test:1`](#symbol-6c1b8335d61e0313) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-8f159ba034daeba4"></a>`SYMBOL-8f159ba034daeba4` · 84 | `main.@group:1.@test:1.@when:2`, closure `when` | [případ 4.1 `main.@group:1.@test:1`](#symbol-6c1b8335d61e0313) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-f73fb58f3690f47d"></a>`SYMBOL-f73fb58f3690f47d` · 85 | `main.@group:1.@test:1.@thenAnswer:2`, closure `thenAnswer` | [případ 4.1 `main.@group:1.@test:1`](#symbol-6c1b8335d61e0313) | Vrátí texty z [`_texts`](#symbol-e4a76aa7e660885e). |
| <a id="symbol-d17971968f2a3561"></a>`SYMBOL-d17971968f2a3561` · 99–103 | `main.@group:1.@test:2.@thenAnswer:1`, closure `thenAnswer` | [případ 4.2 `main.@group:1.@test:2`](#symbol-ac6f54081b261b5e) | Vrátí snímek z [`_snapshot`](#symbol-a2011b9949b5215d): `care_analytics` udělený ve verzi 3, `model_training` neudělený. |
| <a id="symbol-e78a2924cf209291"></a>`SYMBOL-e78a2924cf209291` · 99 | `main.@group:1.@test:2.@when:1`, closure `when` | [případ 4.2 `main.@group:1.@test:2`](#symbol-ac6f54081b261b5e) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-18db7aaf7a906068"></a>`SYMBOL-18db7aaf7a906068` · 104 | `main.@group:1.@test:2.@when:2`, closure `when` | [případ 4.2 `main.@group:1.@test:2`](#symbol-ac6f54081b261b5e) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-dfcdec4995dc21d0"></a>`SYMBOL-dfcdec4995dc21d0` · 105 | `main.@group:1.@test:2.@thenAnswer:2`, closure `thenAnswer` | [případ 4.2 `main.@group:1.@test:2`](#symbol-ac6f54081b261b5e) | Vrátí texty z [`_texts`](#symbol-e4a76aa7e660885e). |
| <a id="symbol-684338382246edc1"></a>`SYMBOL-684338382246edc1` · 108 | `main.@group:1.@test:2.@verifyNever:1`, closure `verifyNever` | [případ 4.2 `main.@group:1.@test:2`](#symbol-ac6f54081b261b5e) | Volání `repo.getTexts`, které nesmí proběhnout. |
| <a id="symbol-e108338d30a5f8eb"></a>`SYMBOL-e108338d30a5f8eb` · 112 | `main.@group:1.@test:3.@when:1`, closure `when` | [případ 4.3 `main.@group:1.@test:3`](#symbol-ff7ca275fb13ef93) | Výběr volání `repo.getSnapshot()`. Odpověď nastaví `thenThrow` s výjimkou `offline`. |
| <a id="symbol-e1931a6d91ee56cc"></a>`SYMBOL-e1931a6d91ee56cc` · 115 | `main.@group:1.@test:3.@verifyNever:1`, closure `verifyNever` | [případ 4.3 `main.@group:1.@test:3`](#symbol-ff7ca275fb13ef93) | Volání `repo.getTexts`, které nesmí proběhnout. |
| <a id="symbol-703a3d0e44dac7f6"></a>`SYMBOL-703a3d0e44dac7f6` · 119 | `main.@group:1.@test:4.@when:1`, closure `when` | [případ 4.4 `main.@group:1.@test:4`](#symbol-16e507fd6d833107) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-cfc1786706239e52"></a>`SYMBOL-cfc1786706239e52` · 120 | `main.@group:1.@test:4.@thenAnswer:1`, closure `thenAnswer` | [případ 4.4 `main.@group:1.@test:4`](#symbol-16e507fd6d833107) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-ecca0e82d36b7530"></a>`SYMBOL-ecca0e82d36b7530` · 121 | `main.@group:1.@test:4.@when:2`, closure `when` | [případ 4.4 `main.@group:1.@test:4`](#symbol-16e507fd6d833107) | Výběr volání `repo.getTexts` s libovolným jazykem. Odpověď nastaví `thenThrow` s výjimkou `offline`. |
| <a id="symbol-111a5fe6559577eb"></a>`SYMBOL-111a5fe6559577eb` · 128 | `main.@group:1.@test:5.@when:1`, closure `when` | [případ 4.5 `main.@group:1.@test:5`](#symbol-e09a2c423b70ba89) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-4d284baba9a58602"></a>`SYMBOL-4d284baba9a58602` · 129 | `main.@group:1.@test:5.@thenAnswer:1`, closure `thenAnswer` | [případ 4.5 `main.@group:1.@test:5`](#symbol-e09a2c423b70ba89) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-717a586737d4c362"></a>`SYMBOL-717a586737d4c362` · 130 | `main.@group:1.@test:5.@when:2`, closure `when` | [případ 4.5 `main.@group:1.@test:5`](#symbol-e09a2c423b70ba89) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-6697edd332530b3c"></a>`SYMBOL-6697edd332530b3c` · 131 | `main.@group:1.@test:5.@thenAnswer:2`, closure `thenAnswer` | [případ 4.5 `main.@group:1.@test:5`](#symbol-e09a2c423b70ba89) | Vrátí `ConsentTexts.empty`. |
| <a id="symbol-004a87c9bba2a3d2"></a>`SYMBOL-004a87c9bba2a3d2` · 137 | `main.@group:1.@test:6.@when:1`, closure `when` | [případ 4.6 `main.@group:1.@test:6`](#symbol-2523e817fec4ddba) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-56ff91eef50bf563"></a>`SYMBOL-56ff91eef50bf563` · 138 | `main.@group:1.@test:6.@thenAnswer:1`, closure `thenAnswer` | [případ 4.6 `main.@group:1.@test:6`](#symbol-2523e817fec4ddba) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-83bf7567b35c4632"></a>`SYMBOL-83bf7567b35c4632` · 139 | `main.@group:1.@test:6.@when:2`, closure `when` | [případ 4.6 `main.@group:1.@test:6`](#symbol-2523e817fec4ddba) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-27ebafb6ce2ff482"></a>`SYMBOL-27ebafb6ce2ff482` · 140 | `main.@group:1.@test:6.@thenAnswer:2`, closure `thenAnswer` | [případ 4.6 `main.@group:1.@test:6`](#symbol-2523e817fec4ddba) | Vrátí texty z [`_texts`](#symbol-e4a76aa7e660885e). |
| <a id="symbol-5661454a694efd0e"></a>`SYMBOL-5661454a694efd0e` · 149 | `main.@group:1.@test:7.@when:1`, closure `when` | [případ 4.7 `main.@group:1.@test:7`](#symbol-e7236bbeb529fdba) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-f6e2bdd83c9630ee"></a>`SYMBOL-f6e2bdd83c9630ee` · 150 | `main.@group:1.@test:7.@thenAnswer:1`, closure `thenAnswer` | [případ 4.7 `main.@group:1.@test:7`](#symbol-e7236bbeb529fdba) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-49b5d50d8643d0c6"></a>`SYMBOL-49b5d50d8643d0c6` · 151 | `main.@group:1.@test:7.@when:2`, closure `when` | [případ 4.7 `main.@group:1.@test:7`](#symbol-e7236bbeb529fdba) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-bd033f661f4c8c55"></a>`SYMBOL-bd033f661f4c8c55` · 152 | `main.@group:1.@test:7.@thenAnswer:2`, closure `thenAnswer` | [případ 4.7 `main.@group:1.@test:7`](#symbol-e7236bbeb529fdba) | Vrátí texty z [`_texts`](#symbol-e4a76aa7e660885e). |
| <a id="symbol-69a1ca40e269e83b"></a>`SYMBOL-69a1ca40e269e83b` · 168 | `main.@group:1.@test:8.@when:1`, closure `when` | [případ 4.8 `main.@group:1.@test:8`](#symbol-88c2b6bb1d25b4bb) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-f47f6c169b60616d"></a>`SYMBOL-f47f6c169b60616d` · 169 | `main.@group:1.@test:8.@thenAnswer:1`, closure `thenAnswer` | [případ 4.8 `main.@group:1.@test:8`](#symbol-88c2b6bb1d25b4bb) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-b12413438a342b14"></a>`SYMBOL-b12413438a342b14` · 170 | `main.@group:1.@test:8.@when:2`, closure `when` | [případ 4.8 `main.@group:1.@test:8`](#symbol-88c2b6bb1d25b4bb) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-10eac180a6d0ef7a"></a>`SYMBOL-10eac180a6d0ef7a` · 171 | `main.@group:1.@test:8.@thenAnswer:2`, closure `thenAnswer` | [případ 4.8 `main.@group:1.@test:8`](#symbol-88c2b6bb1d25b4bb) | Vrátí texty z [`_texts`](#symbol-e4a76aa7e660885e). |
| <a id="symbol-becbd80345364b9a"></a>`SYMBOL-becbd80345364b9a` · 173 | `main.@group:1.@test:8.@now:1`, closure `now` | [případ 4.8 `main.@group:1.@test:8`](#symbol-88c2b6bb1d25b4bb) | Hodiny služby: pevně 4. 8. 2026 12:00 UTC. |
| <a id="symbol-a31c9467825dd735"></a>`SYMBOL-a31c9467825dd735` · 184 | `main.@group:1.@test:9.@when:1`, closure `when` | [případ 4.9 `main.@group:1.@test:9`](#symbol-9171c6910cabe801) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-4f77ff243e3fcf9d"></a>`SYMBOL-4f77ff243e3fcf9d` · 185 | `main.@group:1.@test:9.@thenAnswer:1`, closure `thenAnswer` | [případ 4.9 `main.@group:1.@test:9`](#symbol-9171c6910cabe801) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-c5eba0d4d53509b1"></a>`SYMBOL-c5eba0d4d53509b1` · 186 | `main.@group:1.@test:9.@when:2`, closure `when` | [případ 4.9 `main.@group:1.@test:9`](#symbol-9171c6910cabe801) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-f76c565c8e8022b2"></a>`SYMBOL-f76c565c8e8022b2` · 187 | `main.@group:1.@test:9.@thenAnswer:2`, closure `thenAnswer` | [případ 4.9 `main.@group:1.@test:9`](#symbol-9171c6910cabe801) | Vrátí texty z [`_texts`](#symbol-e4a76aa7e660885e). |
| <a id="symbol-482fd5b4806e5061"></a>`SYMBOL-482fd5b4806e5061` · 189 | `main.@group:1.@test:9.@now:1`, closure `now` | [případ 4.9 `main.@group:1.@test:9`](#symbol-9171c6910cabe801) | Hodiny služby: pevně 4. 8. 2026 12:00 UTC. |
| <a id="symbol-57ab933ddc128bb5"></a>`SYMBOL-57ab933ddc128bb5` · 201 | `main.@group:2.@setUp:1.@when:1`, closure `when` | [registrace `main.@group:2.@setUp:1`](#symbol-37687a67ce5ebf26) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-905f8d0eaf155ecc"></a>`SYMBOL-905f8d0eaf155ecc` · 202 | `main.@group:2.@setUp:1.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-37687a67ce5ebf26) | Vrátí snímek z [`_statesNeedingReconsent`](#symbol-eefba8fc331d20f6). |
| <a id="symbol-3fedd197d0900541"></a>`SYMBOL-3fedd197d0900541` · 203 | `main.@group:2.@setUp:1.@when:2`, closure `when` | [registrace `main.@group:2.@setUp:1`](#symbol-37687a67ce5ebf26) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-7abfd947654663d5"></a>`SYMBOL-7abfd947654663d5` · 204 | `main.@group:2.@setUp:1.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-37687a67ce5ebf26) | Vrátí texty z [`_texts`](#symbol-e4a76aa7e660885e). |
| <a id="symbol-9e0497fbe27ae2b9"></a>`SYMBOL-9e0497fbe27ae2b9` · 219–229 | `main.@group:2.open.@builder:1`, closure `builder` | [helper `main.@group:2.open`](#symbol-ee58b28ecab51d66) | Sestaví `Center` s tlačítkem `dashboard`. |
| <a id="symbol-b4aa9c7cc0098d4b"></a>`SYMBOL-b4aa9c7cc0098d4b` · 221–226 | `main.@group:2.open.@builder:1.@onPressed:1`, closure `onPressed` | [helper `main.@group:2.open`](#symbol-ee58b28ecab51d66) | Stisk tlačítka: `Navigator.push` s `MaterialPageRoute` na obrazovku nového znění. |
| <a id="symbol-9cfd85d14fe043fa"></a>`SYMBOL-9cfd85d14fe043fa` · 223–224 | `main.@group:2.open.@builder:1.@onPressed:1.@builder:1`, closure `builder` | [helper `main.@group:2.open`](#symbol-ee58b28ecab51d66) | Sestaví `ReconsentPage` s dotazem, atrapou repozitáře a službou ze `setUp` skupiny. |
| <a id="symbol-4c607d8712d7bdaa"></a>`SYMBOL-4c607d8712d7bdaa` · 253–258 | `main.@group:2.@testWidgets:2.@verify:1`, closure `verify` | [případ 4.11 `main.@group:2.@testWidgets:2`](#symbol-c516cbff9848adf1) | Ověřované volání `repo.grant` se zachycením účelu, verze, jazyka a otisku. |
| <a id="symbol-1702777c0b97dd9c"></a>`SYMBOL-1702777c0b97dd9c` · 293 | `main.@group:2.@testWidgets:3.@verifyNever:1`, closure `verifyNever` | [případ 4.12 `main.@group:2.@testWidgets:3`](#symbol-1fb30c47799f9619) | Volání `repo.revoke` s libovolným účelem, které před potvrzením dialogu nesmí proběhnout. |
| <a id="symbol-daeef5eea58c497e"></a>`SYMBOL-daeef5eea58c497e` · 297 | `main.@group:2.@testWidgets:3.@verify:1`, closure `verify` | [případ 4.12 `main.@group:2.@testWidgets:3`](#symbol-1fb30c47799f9619) | Volání `repo.revoke('care_analytics')`, které musí proběhnout právě 1×. |
| <a id="symbol-3654ad7b7b4de400"></a>`SYMBOL-3654ad7b7b4de400` · 298–303 | `main.@group:2.@testWidgets:3.@verifyNever:2`, closure `verifyNever` | [případ 4.12 `main.@group:2.@testWidgets:3`](#symbol-1fb30c47799f9619) | Volání `repo.grant` s libovolnými argumenty, které nesmí proběhnout. |
| <a id="symbol-cb0377d3beb99f61"></a>`SYMBOL-cb0377d3beb99f61` · 313–318 | `main.@group:2.@testWidgets:4.@when:1`, closure `when` | [případ 4.13 `main.@group:2.@testWidgets:4`](#symbol-fd25608a6bce3bf5) | Výběr volání `repo.grant` s libovolnými argumenty; odpověď nastaví `thenThrow` s výjimkou `offline`. |
| <a id="symbol-b275d25339afbc24"></a>`SYMBOL-b275d25339afbc24` · 338 | `main.@group:2.@testWidgets:5.@verifyNever:1`, closure `verifyNever` | [případ 4.14 `main.@group:2.@testWidgets:5`](#symbol-8ec50c9971530d79) | Volání `repo.revoke` s libovolným účelem, které nesmí proběhnout. |
| <a id="symbol-20b45021e7ec48e5"></a>`SYMBOL-20b45021e7ec48e5` · 339–344 | `main.@group:2.@testWidgets:5.@verifyNever:2`, closure `verifyNever` | [případ 4.14 `main.@group:2.@testWidgets:5`](#symbol-8ec50c9971530d79) | Volání `repo.grant` s libovolnými argumenty, které nesmí proběhnout. |
| <a id="symbol-646b4a241f452964"></a>`SYMBOL-646b4a241f452964` · 89 | `main.@setUp:1.@when:1`, closure `when` | [registrace `main.@setUp:1`](#symbol-614aa172da388eb9) | Výběr volání `repo.getTexts` s libovolným jazykem. |
| <a id="symbol-ba14a1517a699528"></a>`SYMBOL-ba14a1517a699528` · 90 | `main.@setUp:1.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-614aa172da388eb9) | Vrátí texty z [`_texty`](#symbol-36141794332bffe6). |
| <a id="symbol-f8dabc64d0b7d916"></a>`SYMBOL-f8dabc64d0b7d916` · 92–97 | `main.@setUp:1.@when:2`, closure `when` | [registrace `main.@setUp:1`](#symbol-614aa172da388eb9) | Výběr volání `repo.grant` s libovolnými argumenty. |
| <a id="symbol-57d9f26bc5847452"></a>`SYMBOL-57d9f26bc5847452` · 98 | `main.@setUp:1.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-614aa172da388eb9) | Odpověď: úspěšné dokončení. |
| <a id="symbol-a66933346c54a72c"></a>`SYMBOL-a66933346c54a72c` · 114 | `main.@group:1.@setUp:1.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e) | Odpověď na `setLocale`: úspěšné dokončení. |
| <a id="symbol-fb899dd36e233f29"></a>`SYMBOL-fb899dd36e233f29` · 114 | `main.@group:1.@setUp:1.@when:1`, closure `when` | [registrace `main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e) | Výběr volání `notifier.setLocale` s libovolným jazykem. |
| <a id="symbol-3daad884accf6347"></a>`SYMBOL-3daad884accf6347` · 115 | `main.@group:1.@setUp:1.@when:2`, closure `when` | [registrace `main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e) | Výběr volání `profile.getProfile()`. |
| <a id="symbol-e4ba5055c5969f98"></a>`SYMBOL-e4ba5055c5969f98` · 115 | `main.@group:1.@setUp:1.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e) | Vrátí `null`. |
| <a id="symbol-f759a65f5a3454ee"></a>`SYMBOL-f759a65f5a3454ee` · 116 | `main.@group:1.@setUp:1.@when:3`, closure `when` | [registrace `main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e) | Výběr volání `profile.updateProfile` s libovolným profilem. |
| <a id="symbol-750021b6d6bcb226"></a>`SYMBOL-750021b6d6bcb226` · 117 | `main.@group:1.@setUp:1.@thenAnswer:3`, closure `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-233c3038c3df0d2e) | Vrátí prázdnou mapu. |
| <a id="symbol-1b6720794f8f9931"></a>`SYMBOL-1b6720794f8f9931` · 136 | `main.@group:1.host.@builder:1`, closure `builder` | [helper `main.@group:1.host`](#symbol-ea55384307da8c56) | Sestaví krok `CgmConnectStep` voláním `build(context)`. |
| <a id="symbol-3f754746e271eed4"></a>`SYMBOL-3f754746e271eed4` · 145 | `main.@group:1.@testWidgets:1.@when:1`, closure `when` | [případ 5.1 `main.@group:1.@testWidgets:1`](#symbol-ebd9deb13c421eea) | Výběr volání `repo.getGrantedMap()`. |
| <a id="symbol-0936096cbc9935c2"></a>`SYMBOL-0936096cbc9935c2` · 146 | `main.@group:1.@testWidgets:1.@thenAnswer:1`, closure `thenAnswer` | [případ 5.1 `main.@group:1.@testWidgets:1`](#symbol-ebd9deb13c421eea) | Vrátí prázdnou mapu. |
| <a id="symbol-f4a1eb0bf051ea76"></a>`SYMBOL-f4a1eb0bf051ea76` · 171–176 | `main.@group:1.@testWidgets:1.@verify:1`, closure `verify` | [případ 5.1 `main.@group:1.@testWidgets:1`](#symbol-ebd9deb13c421eea) | Ověřované volání `repo.grant(_ucel, version: '3', locale: 'cs', textHash: 'hash-3p')`. |
| <a id="symbol-dc0088e4fee24ce7"></a>`SYMBOL-dc0088e4fee24ce7` · 186 | `main.@group:1.@testWidgets:2.@when:1`, closure `when` | [případ 5.2 `main.@group:1.@testWidgets:2`](#symbol-cb98099290e79671) | Výběr volání `repo.getGrantedMap()`. |
| <a id="symbol-7937223f8f48a258"></a>`SYMBOL-7937223f8f48a258` · 187 | `main.@group:1.@testWidgets:2.@thenAnswer:1`, closure `thenAnswer` | [případ 5.2 `main.@group:1.@testWidgets:2`](#symbol-cb98099290e79671) | Vrátí mapu s uděleným `_ucel`. |
| <a id="symbol-c2348c83eacc1309"></a>`SYMBOL-c2348c83eacc1309` · 196–201 | `main.@group:1.@testWidgets:2.@verifyNever:1`, closure `verifyNever` | [případ 5.2 `main.@group:1.@testWidgets:2`](#symbol-cb98099290e79671) | Volání `repo.grant` s libovolnými argumenty, které nesmí proběhnout. |
| <a id="symbol-1462252ad4b0942a"></a>`SYMBOL-1462252ad4b0942a` · 210 | `main.@group:1.@testWidgets:3.@when:1`, closure `when` | [případ 5.3 `main.@group:1.@testWidgets:3`](#symbol-4b05cf716de1d1c9) | Výběr volání `repo.getGrantedMap()`. |
| <a id="symbol-133c76b7d2d88bb8"></a>`SYMBOL-133c76b7d2d88bb8` · 211 | `main.@group:1.@testWidgets:3.@thenAnswer:1`, closure `thenAnswer` | [případ 5.3 `main.@group:1.@testWidgets:3`](#symbol-4b05cf716de1d1c9) | Vrátí prázdnou mapu. |
| <a id="symbol-c9310c03f18863b7"></a>`SYMBOL-c9310c03f18863b7` · 213–218 | `main.@group:1.@testWidgets:3.@when:2`, closure `when` | [případ 5.3 `main.@group:1.@testWidgets:3`](#symbol-4b05cf716de1d1c9) | Výběr volání `repo.grant` s libovolnými argumenty; odpověď nastaví `thenThrow` s výjimkou `offline`. |
| <a id="symbol-79a638304b9072c5"></a>`SYMBOL-79a638304b9072c5` · 240 | `main.@group:1.@testWidgets:4.@when:1`, closure `when` | [případ 5.4 `main.@group:1.@testWidgets:4`](#symbol-815bbd8eb8b4c622) | Výběr volání `repo.getGrantedMap()`. |
| <a id="symbol-21e4a6c981b3f07b"></a>`SYMBOL-21e4a6c981b3f07b` · 241 | `main.@group:1.@testWidgets:4.@thenAnswer:1`, closure `thenAnswer` | [případ 5.4 `main.@group:1.@testWidgets:4`](#symbol-815bbd8eb8b4c622) | Vrátí prázdnou mapu. |
| <a id="symbol-61401c5df6a22908"></a>`SYMBOL-61401c5df6a22908` · 268 | `main.@group:2.@test:1.@when:1`, closure `when` | [případ 5.5 `main.@group:2.@test:1`](#symbol-66f0c7d2c344ef97) | Výběr volání `repo.getSnapshot()`. |
| <a id="symbol-acb4560e9794e4b0"></a>`SYMBOL-acb4560e9794e4b0` · 269–275 | `main.@group:2.@test:1.@thenAnswer:1`, closure `thenAnswer` | [případ 5.5 `main.@group:2.@test:1`](#symbol-66f0c7d2c344ef97) | Vrátí snímek z [`main.@group:2.snapshot`](#symbol-c60794712a27a57f) s neuděleným `_ucel` a `needsReconsent`. |
| <a id="symbol-2b37c3d9631bea3f"></a>`SYMBOL-2b37c3d9631bea3f` · 53 | `main.@test:1.@map:1`, closure `map` | [případ 6.1 `main.@test:1`](#symbol-415ce65da7a7e218) | Převede každou vrácenou dávku na její `localId` pro porovnání se seznamem. |
| <a id="symbol-e4246fa4d3559d8c"></a>`SYMBOL-e4246fa4d3559d8c` · 71–78 | `offlineDio.@onRequest:1`, closure `onRequest` | [helper `offlineDio`](#symbol-271cbbb81c1b5d27) | Jakýkoli požadavek odmítne přes `DioException.badResponse` se stavem 404. |
| <a id="symbol-547fabce0ef69c50"></a>`SYMBOL-547fabce0ef69c50` · 113 | `main.@setUp:1.@when:1`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `profileRepo.getProfile()`. |
| <a id="symbol-9b7df03ad700b98c"></a>`SYMBOL-9b7df03ad700b98c` · 113 | `main.@setUp:1.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí `null`. |
| <a id="symbol-ad91bf0e08a99f1d"></a>`SYMBOL-ad91bf0e08a99f1d` · 114 | `main.@setUp:1.@when:2`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `mealEventRepo.watchRecent` s libovolným limitem. |
| <a id="symbol-be2eb40afc7509ba"></a>`SYMBOL-be2eb40afc7509ba` · 115 | `main.@setUp:1.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí stream s prázdným seznamem. |
| <a id="symbol-705bed9e84e9cc59"></a>`SYMBOL-705bed9e84e9cc59` · 116 | `main.@setUp:1.@when:3`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr getteru `connectivityService.onConnectivityChanged`. |
| <a id="symbol-31641cd199623928"></a>`SYMBOL-31641cd199623928` · 117 | `main.@setUp:1.@thenAnswer:3`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí prázdný stream. |
| <a id="symbol-adebe5b20a7ed77f"></a>`SYMBOL-adebe5b20a7ed77f` · 118 | `main.@setUp:1.@when:4`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr getteru `connectivityService.isOnline` (odpověď `thenReturn(true)`). |
| <a id="symbol-100355fbeace8de4"></a>`SYMBOL-100355fbeace8de4` · 121 | `main.@setUp:1.@when:5`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `glucoseDao.watchLastHours`. |
| <a id="symbol-b2ee92464a528e60"></a>`SYMBOL-b2ee92464a528e60` · 122 | `main.@setUp:1.@thenAnswer:4`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí stream s prázdným seznamem glykémií. |
| <a id="symbol-235cf71200f23e6b"></a>`SYMBOL-235cf71200f23e6b` · 123 | `main.@setUp:1.@thenAnswer:5`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí `null` (žádné poslední čtení). |
| <a id="symbol-3ce452a10c5af2a2"></a>`SYMBOL-3ce452a10c5af2a2` · 123 | `main.@setUp:1.@when:6`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `glucoseDao.getLastReading()`. |
| <a id="symbol-2716da2623c69969"></a>`SYMBOL-2716da2623c69969` · 126 | `main.@setUp:1.@when:7`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `glucoseDao.getRecentForArbitration()`. |
| <a id="symbol-398fbcd7033c2685"></a>`SYMBOL-398fbcd7033c2685` · 126 | `main.@setUp:1.@thenAnswer:6`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí prázdný seznam. |
| <a id="symbol-5fcd54e61ac7bd72"></a>`SYMBOL-5fcd54e61ac7bd72` · 129 | `main.@setUp:1.@when:8`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `insulinDao.watchRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-67ea650d31990ba3"></a>`SYMBOL-67ea650d31990ba3` · 130 | `main.@setUp:1.@thenAnswer:7`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí stream s prázdným seznamem dávek. |
| <a id="symbol-69d4d0cb74271b8e"></a>`SYMBOL-69d4d0cb74271b8e` · 131 | `main.@setUp:1.@when:9`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `insulinDao.getRecentForIob` s libovolným `hoursBack`. |
| <a id="symbol-011143c9c20f508f"></a>`SYMBOL-011143c9c20f508f` · 132 | `main.@setUp:1.@thenAnswer:8`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí prázdný seznam dávek. |
| <a id="symbol-b5ec28af816940e1"></a>`SYMBOL-b5ec28af816940e1` · 134 | `main.@setUp:1.@when:10`, closure `when` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Výběr volání `insulinDao.watchRecent` s libovolným limitem. |
| <a id="symbol-a2f394aec3a9d015"></a>`SYMBOL-a2f394aec3a9d015` · 135 | `main.@setUp:1.@thenAnswer:9`, closure `thenAnswer` | [registrace `main.@setUp:1`](#symbol-d10de18db30d6cd7) | Vrátí stream s prázdným seznamem dávek. |
| <a id="symbol-ea484f16c4b693bc"></a>`SYMBOL-ea484f16c4b693bc` · 225 | `main.startAndAwaitLoaded.@firstWhere:1`, closure `firstWhere` | [helper `main.startAndAwaitLoaded`](#symbol-2c9654acaf754041) | Podmínka čekání: stav se `status` `loaded`. |
| <a id="symbol-7b323740fd6b6963"></a>`SYMBOL-7b323740fd6b6963` · 242–244 | `main.@group:1.@verify:1`, closure `verify` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `emits loaded state after DashboardStarted` (bloc ze `createBloc`, `act` je `startAndAwaitLoaded`): po zavření blocu je `state.status` `loaded`. |
| <a id="symbol-55e3c1617f6689c0"></a>`SYMBOL-55e3c1617f6689c0` · 255–262 | `main.@group:1.@build:1`, closure `build` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `DashboardStarted načte poslední glykémii z lokální DB`: řádek 7,5 mmol/l z [`main.reading`](#symbol-c95aff2c96d73098); poslední čtení, výběr aktuální glykémie i stream posledních hodin vrátí tento řádek; bloc z [`main.createBloc`](#symbol-3ab25615be6713d5). |
| <a id="symbol-0e285b98a04a96c4"></a>`SYMBOL-0e285b98a04a96c4` · 257 | `main.@group:1.@build:1.@when:1`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.getLastReading()`. |
| <a id="symbol-64658ec54bb8ca8b"></a>`SYMBOL-64658ec54bb8ca8b` · 257 | `main.@group:1.@build:1.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí připravený řádek. |
| <a id="symbol-40a44978a4aad19e"></a>`SYMBOL-40a44978a4aad19e` · 258 | `main.@group:1.@build:1.@when:2`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.getRecentForArbitration()`. |
| <a id="symbol-bdbb52d1b06b52d6"></a>`SYMBOL-bdbb52d1b06b52d6` · 258 | `main.@group:1.@build:1.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí seznam s připraveným řádkem. |
| <a id="symbol-b7178fecc905a0e1"></a>`SYMBOL-b7178fecc905a0e1` · 259 | `main.@group:1.@build:1.@when:3`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.watchLastHours`. |
| <a id="symbol-d2c72886170bf4ec"></a>`SYMBOL-d2c72886170bf4ec` · 260 | `main.@group:1.@build:1.@thenAnswer:3`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí stream se seznamem s připraveným řádkem. |
| <a id="symbol-e8a1f53ae07ef85e"></a>`SYMBOL-e8a1f53ae07ef85e` · 264–269 | `main.@group:1.@verify:2`, closure `verify` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Kontrola téhož `blocTest`: aktuální glykémie 7,5 mmol/l, zóna `GlucoseZone.inRange`, `isMockMode` `false` a `hasAnyData` `true`. Cílové rozmezí pro zónu je z atrapy nastavení mimo modul. |
| <a id="symbol-772debc3b29c6ac6"></a>`SYMBOL-772debc3b29c6ac6` · 276–285 | `main.@group:1.@build:2`, closure `build` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `výchozí chování se dvěma zdroji = nejnovější vyhrává (beze změny)`: řádky z [`main.sourceReading`](#symbol-0540e4256bdc94c0) 9,0 mmol/l ze zdroje `libre_api` teď a 5,0 mmol/l z `dexcom_share` před 3 min; výběr aktuální glykémie i stream vrátí tyto řádky; bloc z [`main.createBloc`](#symbol-3ab25615be6713d5). |
| <a id="symbol-08a3c398797b5007"></a>`SYMBOL-08a3c398797b5007` · 281 | `main.@group:1.@build:2.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí připravené řádky. |
| <a id="symbol-fbec8b49ca8d513e"></a>`SYMBOL-fbec8b49ca8d513e` · 281 | `main.@group:1.@build:2.@when:1`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.getRecentForArbitration()`. |
| <a id="symbol-5a50c1a14263433f"></a>`SYMBOL-5a50c1a14263433f` · 282 | `main.@group:1.@build:2.@when:2`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.watchLastHours`. |
| <a id="symbol-9c2e5e7bc34301b9"></a>`SYMBOL-9c2e5e7bc34301b9` · 283 | `main.@group:1.@build:2.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí stream s připravenými řádky. |
| <a id="symbol-9ffb1c4b9f399b37"></a>`SYMBOL-9ffb1c4b9f399b37` · 287–290 | `main.@group:1.@verify:3`, closure `verify` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Kontrola: aktuální glykémie 9,0 mmol/l a `cgmSource` `libre_api` (vyhraje nejnovější hodnota bez nastavené priority). |
| <a id="symbol-d3e21838773b30f3"></a>`SYMBOL-d3e21838773b30f3` · 297–306 | `main.@group:1.@build:3`, closure `build` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `výrazný rozpor mezi senzory se propíše do stavu`: řádky z [`main.sourceReading`](#symbol-0540e4256bdc94c0) 3,2 mmol/l z `libre_api` teď a 5,0 mmol/l z `dexcom_share` před 1 min; bloc z [`main.createBloc`](#symbol-3ab25615be6713d5). |
| <a id="symbol-33b097d458a6530a"></a>`SYMBOL-33b097d458a6530a` · 302 | `main.@group:1.@build:3.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí připravené řádky. |
| <a id="symbol-f136b6a30b835145"></a>`SYMBOL-f136b6a30b835145` · 302 | `main.@group:1.@build:3.@when:1`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.getRecentForArbitration()`. |
| <a id="symbol-ddca0d94226085ad"></a>`SYMBOL-ddca0d94226085ad` · 303 | `main.@group:1.@build:3.@when:2`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.watchLastHours`. |
| <a id="symbol-742cac8716809f65"></a>`SYMBOL-742cac8716809f65` · 304 | `main.@group:1.@build:3.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí stream s připravenými řádky. |
| <a id="symbol-961b93a15b8b46d7"></a>`SYMBOL-961b93a15b8b46d7` · 308–312 | `main.@group:1.@verify:4`, closure `verify` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Kontrola: `cgmDiscrepancy` není `null`, nižší hodnota je 3,2 mmol/l a vyšší 5,0 mmol/l. |
| <a id="symbol-8df47801489a2aba"></a>`SYMBOL-8df47801489a2aba` · 318–327 | `main.@group:1.@build:4`, closure `build` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `běžný rozdíl mezi senzory rozpor NEHLÁSÍ`: řádky z [`main.sourceReading`](#symbol-0540e4256bdc94c0) 7,0 mmol/l z `libre_api` teď a 8,0 mmol/l z `dexcom_share` před 1 min; bloc z [`main.createBloc`](#symbol-3ab25615be6713d5). |
| <a id="symbol-9fd63579f52a1f4b"></a>`SYMBOL-9fd63579f52a1f4b` · 323 | `main.@group:1.@build:4.@thenAnswer:1`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí připravené řádky. |
| <a id="symbol-c65b3e16676a006b"></a>`SYMBOL-c65b3e16676a006b` · 323 | `main.@group:1.@build:4.@when:1`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.getRecentForArbitration()`. |
| <a id="symbol-2ac8da20ae4a03c8"></a>`SYMBOL-2ac8da20ae4a03c8` · 324 | `main.@group:1.@build:4.@when:2`, closure `when` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr volání `glucoseDao.watchLastHours`. |
| <a id="symbol-eb47cd4d005eea52"></a>`SYMBOL-eb47cd4d005eea52` · 325 | `main.@group:1.@build:4.@thenAnswer:2`, closure `thenAnswer` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Vrátí stream s připravenými řádky. |
| <a id="symbol-89956cad08944ddf"></a>`SYMBOL-89956cad08944ddf` · 329–331 | `main.@group:1.@verify:5`, closure `verify` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Kontrola: `cgmDiscrepancy` je `null`. Mez, od které se rozpor hlásí, se nezkouší; komentář jmenuje běžný rozdíl do zhruba 1,5 mmol/l. |
| <a id="symbol-563ec8f4ca1ef3d4"></a>`SYMBOL-563ec8f4ca1ef3d4` · 337 | `main.@group:1.@seed:1`, closure `seed` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `DashboardMealsUpdated updates recent meals`: výchozí stav `loaded`. |
| <a id="symbol-1174404a631c7c7c"></a>`SYMBOL-1174404a631c7c7c` · 338–353 | `main.@group:1.@act:1`, closure `act` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Přidá `DashboardMealsUpdated` s 1 jídlem `Test Meal` (porce 1,0). |
| <a id="symbol-0bb7e6ba0d3049df"></a>`SYMBOL-0bb7e6ba0d3049df` · 354–357 | `main.@group:1.@expect:1`, closure `expect` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Očekává jediný emitovaný stav s 1 jídlem v `recentMeals`. |
| <a id="symbol-618b6689f7402a28"></a>`SYMBOL-618b6689f7402a28` · 356 | `main.@group:1.@expect:1.@having:1`, closure `having` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr počtu `recentMeals`. |
| <a id="symbol-3184115343e810e1"></a>`SYMBOL-3184115343e810e1` · 363 | `main.@group:1.@seed:2`, closure `seed` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `DashboardSyncStatusChanged updates isSyncing`: výchozí stav `loaded`. |
| <a id="symbol-cc9721874f2b1b67"></a>`SYMBOL-cc9721874f2b1b67` · 364 | `main.@group:1.@act:2`, closure `act` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Přidá `DashboardSyncStatusChanged(true)`. |
| <a id="symbol-631893d4eac48ec0"></a>`SYMBOL-631893d4eac48ec0` · 365–367 | `main.@group:1.@expect:2`, closure `expect` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Očekává jediný emitovaný stav s `isSyncing` `true`. |
| <a id="symbol-1ce147d86c55fb69"></a>`SYMBOL-1ce147d86c55fb69` · 366 | `main.@group:1.@expect:2.@having:1`, closure `having` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr `isSyncing`. |
| <a id="symbol-a52a017802ccbb95"></a>`SYMBOL-a52a017802ccbb95` · 373 | `main.@group:1.@seed:3`, closure `seed` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `DashboardConnectivityChanged updates isOnline`: výchozí stav `loaded`. |
| <a id="symbol-650a644b6a2c620b"></a>`SYMBOL-650a644b6a2c620b` · 374 | `main.@group:1.@act:3`, closure `act` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Přidá `DashboardConnectivityChanged(false)`. |
| <a id="symbol-d45fb6cc40b3b6ec"></a>`SYMBOL-d45fb6cc40b3b6ec` · 375–377 | `main.@group:1.@expect:3`, closure `expect` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Očekává jediný emitovaný stav s `isOnline` `false`. |
| <a id="symbol-9648b42d6460996e"></a>`SYMBOL-9648b42d6460996e` · 376 | `main.@group:1.@expect:3.@having:1`, closure `having` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr `isOnline`. |
| <a id="symbol-c31a0acd04470b76"></a>`SYMBOL-c31a0acd04470b76` · 383 | `main.@group:1.@seed:4`, closure `seed` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `DashboardCgmUpdated updates glucose and recalculates zone`: výchozí stav `loaded`. |
| <a id="symbol-597b4c92337c774b"></a>`SYMBOL-597b4c92337c774b` · 384–386 | `main.@group:1.@act:4`, closure `act` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Přidá `DashboardCgmUpdated` s glykémií 7,5 mmol/l v čase teď. |
| <a id="symbol-f6dbf5f7a7839482"></a>`SYMBOL-f6dbf5f7a7839482` · 387–391 | `main.@group:1.@expect:4`, closure `expect` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Očekává jediný emitovaný stav s glykémií 7,5 mmol/l a zónou `GlucoseZone.inRange`. |
| <a id="symbol-294d46b07be06792"></a>`SYMBOL-294d46b07be06792` · 389 | `main.@group:1.@expect:4.@having:1`, closure `having` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr hodnoty aktuální glykémie. |
| <a id="symbol-5cfd9e8265e88b1f"></a>`SYMBOL-5cfd9e8265e88b1f` · 390 | `main.@group:1.@expect:4.@having:2`, closure `having` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Výběr zóny. |
| <a id="symbol-f658155bf576f1f0"></a>`SYMBOL-f658155bf576f1f0` · 403 | `main.@group:1.@seed:5`, closure `seed` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | `blocTest` s názvem `DashboardRefreshRequested bez LLU nic neemituje (dnešní chování)`: výchozí stav `loaded`. |
| <a id="symbol-b4ad1d49d6228464"></a>`SYMBOL-b4ad1d49d6228464` · 404 | `main.@group:1.@act:5`, closure `act` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Přidá `DashboardRefreshRequested`. |
| <a id="symbol-e6afe887422d881f"></a>`SYMBOL-e6afe887422d881f` · 405 | `main.@group:1.@expect:5`, closure `expect` | [registrace `main.@group:1`](#symbol-851fd06b27adcfd8) | Očekává prázdný seznam emitovaných stavů. Komentář nad registrací to popisuje jako dnešní chování bez přihlášeného LibreLinkUp a nález k rozhodnutí. |
| <a id="symbol-4a70958ead522ad9"></a>`SYMBOL-4a70958ead522ad9` · 108 | `_host.@now:1`, closure `now` | [helper `_host`](#symbol-7c45c8daeb6a3ffd) | Hodiny karty: vždy vrátí `_now`. |
| <a id="symbol-afbd9b15a0c89853"></a>`SYMBOL-afbd9b15a0c89853` · 55 | `_karta.@onTap:1`, closure `onTap` | [helper `_karta`](#symbol-b32304c672d5dab0) | Prázdná obsluha klepnutí na graf; s chováním `opaque` graf přijímá dotyky. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „potichu“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje zdroj aplikace jen textovou přítomností řetězce v souboru, ne během; meze to uvádějí. Registrace `blocTest` v modulu 7 nemají vlastní identitu; jejich požadavky jsou popsané u vnořených closure. Hlavičky a komentáře o nálezech, rozhodnutích a stavu před opravou („dnes spadne“, „do dneška“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah všech modulů je shodný se zmrazeným pinem a rozsahy se proti němu neposunuly. Přiřazení všech 283 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: soubory pod `lib/presentation` a `lib/presentation/pages/consents/odvolani_s_potvrzenim.dart` (modul 3) a lokalizace `AppLocalizations`. Nečetly se ani sdílené testovací helpery `test/helpers/mock_user_settings_service.dart` a `test/helpers/mock_sync_service.dart`, balík `bloc_test`, testy zmíněné v komentářích, serverové soubory `routers/consents.py` a `main.py` ani kontrakt Garmin metrik. Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
