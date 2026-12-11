# Testy mobilu: kontakt, riziko hypo a odmítnuté glykémie, rychlé akce, texty podle jazyka, téma, asistent ChatGPT, FAB a zásoba pera

**Vlastník oblasti:** vývoj / testy mobilního uživatelského rozhraní: kontakt ze serveru, text rizika hypo a potvrzení odmítnutých glykémií, rovnice pod dávkou a import katalogu, rychlé akce pod „+“ a texty notifikací, texty a data podle jazyka, vykání, čitelnost tématu, asistent ChatGPT s fotkou, FAB nad klávesnicí a podstránkami a výběr zásoby pro odečet náplně.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/u14_e6_kontakt_ze_serveru_2026_10_18_test.dart` | `9dfa2ebfb4f3e7380026874b8d593a9cda8b530d754d0fc35e0b031286823a0e` | 140 |
| `mobile/test/presentation/u15_b4_b6_b9_2026_10_19_test.dart` | `d004009a1d76e342e4629573ab22f4a9da02b321d9976de474c72a3e58b28449` | 387 |
| `mobile/test/presentation/u15_rizika_drobnosti_2026_10_19_test.dart` | `5a3a51d6282410eb04962c5645a0f87f4c2c7481532059c85f3c35bae9482e14` | 255 |
| `mobile/test/presentation/u3_3_texty_podle_jazyka_2026_10_08_test.dart` | `16f3bd3f314550dfe1abb234311d728856a03533cc8020551b8cddbcc3a1f6ea` | 219 |
| `mobile/test/presentation/u3_4_seda_v_tmavem_rezimu_2026_10_08_test.dart` | `2a928d3e104a872f928d1946a1ea0dc6674152399e621226eff95c12e2c3289f` | 141 |
| `mobile/test/presentation/u4_vykani_data_tema_2026_10_11_test.dart` | `be7682f1b6a3124c8bb1cdb42442480dffb7759b7e74bce278bd9f5f0017c7eb` | 416 |
| `mobile/test/presentation/u5_asistent_ui_2026_10_12_test.dart` | `18bd88b22e1a7d9fefd6bd98870fbb09bebc053b4967721d2ce39b298c3cb824` | 839 |
| `mobile/test/presentation/u6_asistent_fotka_ui_2026_10_13_test.dart` | `8257b2b6da978cf0a5b2c73ca7315a9ed5ba241ea4d8b98535aa287332cedba0` | 437 |
| `mobile/test/presentation/u6_fab_a_logo_2026_10_13_test.dart` | `572842cba97f6c32a0e69006aceb2aed373d614a47cdd94c0cc511e02232eed8` | 384 |
| `mobile/test/presentation/u7_pa4_retry_vymeny_pera_2026_10_15_test.dart` | `87591fba6c8f8c21bfa87473cb3a98e22f92bcdb27b7a243ce019e482a4c2162` | 57 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Kontakt](../mobile/kontakt.md) · [Texty alarmů](../mobile/texty-alarmu.md) · [Odmítnuté glykémie](../mobile/odmitnute-glykemie.md) · [Karta návrhu](../mobile/karta-navrhu.md) · [Formát katalogu](../mobile/katalog-format.md) · [Nabídka akcí](../mobile/nabidka-akci.md) · [Texty U4](../mobile/u4-texty-a-import.md) · [Téma](../mobile/tema-a-design-tokeny.md) · [ChatGPT](../mobile/chatgpt-ui.md) · [Obrazovka asistenta](../mobile/asistent-obrazovka.md) · [Stránka per](../mobile/inzulinova-pera-stranka.md)

Deset mobilních testových modulů z `mobile/test/presentation` hlídá kontakt projektu načtený ze serveru, text rizika hypoglykémie se stářím dat, potvrzení trvale odmítnutých glykémií, rovnici pod dávkou a odmítnutí importu s více bloky kódu, definice rychlých akcí pod „+“, texty notifikací s desetinnou čárkou, texty, data a vykání podle jazyka, čitelnost tlumeného textu tématu, asistenta ChatGPT (přihlášení, uvítání, konverzace, limity a fotka), FAB nad klávesnicí a podstránkami a výběr zásoby pro opakovaný odečet náplně. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které opouštějí telefon

Žádný z testů nedokládá ochranu soukromí obecně. S údaji, které telefon zobrazuje nebo posílá, souvisí jen několik konkrétních asercí nad atrapami, texty lokalizací a textem zdrojových souborů:

- [Modul 1, případ 1.8](#symbol-66224aa46dee54d0): žádný soubor `.dart` pod `lib` nemá natvrdo odkaz `mailto:` s adresou a Nastavení používá řádek kontaktu načítaný ze serveru (textová kontrola zdroje).
- [Modul 8, případ 8.3](#symbol-98081433d90cd3f4): po dotazu s fotkou jde další dotaz atrapě asistenta bez fotky a v historii je místo fotky jen zástupný text `(fotka jídla)`.
- [Modul 8, případ 8.9](#symbol-f3b1dcfc3c01813c): texty soukromí v Nastavení, v uvítání a v úvodu asistenta zmiňují fotku a texty Nastavení a uvítání slibují jen jídlo nebo obal a nikdy glykémii; jde o kontrolu textu, ne odesílání.

Ostatní moduly soukromí neověřují; patří sem jako testy mobilního rozhraní téže dávky. Syntetické e-maily z testů se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je drží jen jako otisk SHA-256.

V souborech je 308 evidovaných identit: 101 terminálních test cases, 85 vlastních pomocných definic (atrapy služeb, API, adaptéru Dio a plátna s konstruktory a metodami, funkce modulu a lokální funkce `main` a skupin), 52 registračních kořenů (mobilní `main`, jejich skupiny včetně jedné vnořené, `setUp` a `tearDown`) a 70 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (v textech aplikace zapsaná jako mmol/L), dávka inzulinu v U, sacharidy v g, čas v ms, s, min, h nebo dnech podle testu a kontrast jako poměr jasností. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) — text rovnice pod dávkou na kartě návrhu (modul 2, případ 6) a mez kroků rovnice `> 0.049` v `_equationLine`, kterou případ 7 hlídá jen textovou kontrolou zdroje (modul 2, případy 6–7).
- [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md) — výběr glykémie a trendu při načtení návrhu v kubitu kalkulačky (modul 2, případ 6).
- [CALC-CGM-SMART-NOTIFICATION-GATES](../../technika/cgm-navazujici-upozorneni.md#chytre-brany) — brána notifikace rizikového skóre ve službě pozadí (přepínač `hypo_risk_notifications` s výchozí hodnotou `true`, skóre aspoň 70, odstup 30 min, ID 11) a předání stáří dat jen textovému helperu; jen textová kontrola zdroje, podmínka se nevyhodnocuje (modul 2, případ 2).
- [CALC-HISTORY-TIMING](../../medicina/denik-zvyrazneni.md) — časování dávky vůči jídlu v deníku (modul 4, případ 4).
- [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision) — dialog nevyužitých zdrojů před exportem, u něhož případ hlídá jen barvu textů (modul 5, případ 3).
- [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md#obsah) — text připomínky dávky a verze obsahu (modul 6, případy 4–5).
- [CALC-AI-WAIT-DISPLAY](../../technika/asistent-obrazovka.md) — doba do dalšího dotazu asistenta (modul 7, případy 6 a 16).

Ostatní případy (kontakt, texty notifikací, odmítnuté glykémie, rychlé akce, popisky a data podle jazyka, kontrast, asistent a fotka, FAB, výběr zásoby a textové kontroly zdroje) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `u14_e6_kontakt_ze_serveru_2026_10_18_test.dart`

**Zdroj:** `mobile/test/presentation/u14_e6_kontakt_ze_serveru_2026_10_18_test.dart`

Hlavička souboru (ř. 1–8) popisuje rozhodnutí U14 / E6: kontakt v Nastavení se čte ze serveru (`GET /api/v1/app/kontakt`), ne natvrdo; věta o stavu před U14 je historická. Skupina klienta volá [`KontaktApiClient.nacti`](../mobile/kontakt.md#symbol-304a1a64272a40b8) nad klientem z [`_klient`](#symbol-9f69580b324f5417) s atrapou Dio [`_Adapter`](#symbol-a347d4fcc742d756); skupina řádku zobrazuje [`KontaktTile`](../mobile/kontakt.md#symbol-52bcf71f63ed220f) s vlastní funkcí načtení. Test používá jen vymyšlenou syntetickou adresu (konstanta `_vymyslena`); hodnota se na stránce neopisuje.

### Dohledatelné test cases

<a id="symbol-a1c35543efd3f7c2"></a>
#### 1.1 Platná adresa ze serveru dá stav „nastaven“ a tutéž adresu

**ID:** `SYMBOL-a1c35543efd3f7c2` · **Volání `test`:** ř. 68 · **Callback:** `68–72` · **Skupina:** [`main.@group:1`](#symbol-e072577661cf5542) · **Původní název:** `e-mail ⇒ nastaven`

**Příprava:** Klient z [`_klient`](#symbol-9f69580b324f5417) se stavem 200 a tělem JSON, kde `email` je syntetická adresa; volá se `nacti()`.

**Požadovaný assert contract:** Výsledek má stav `KontaktStav.nastaven` a `email` rovný téže adrese.

**Meze:** Zkouší se jediný platný tvar adresy; odpověď dává atrapa Dio, ne skutečný server. Vazba: kontakt projektu nemá CALC kartu; případ ověřuje jen stav a text načtení kontaktu.

<a id="symbol-d981cb36c2adae2d"></a>
#### 1.2 Hodnota `null`, prázdná adresa, nesmysl nebo chybějící klíč dají stav „nenastaven“

**ID:** `SYMBOL-d981cb36c2adae2d` · **Volání `test`:** ř. 74 · **Callback:** `74–84` · **Skupina:** [`main.@group:1`](#symbol-e072577661cf5542) · **Původní název:** `null / prázdný / nesmysl ⇒ nenastaven`

**Příprava:** Klient z [`_klient`](#symbol-9f69580b324f5417) se stavem 200 postupně pro tělo s `email` = `null`, s prázdným řetězcem, s řetězcem `neni-to-adresa` a pro prázdný objekt `{}`.

**Požadovaný assert contract:** Pro každé tělo má výsledek `nacti()` stav `KontaktStav.nenastaven` (důvod aserce je tělo).

**Meze:** Jiné neplatné tvary adresy se nezkoušejí. Vazba: kontakt projektu nemá CALC kartu; případ ověřuje jen stav a text načtení kontaktu.

<a id="symbol-41ec5c761b038f11"></a>
#### 1.3 Odpověď 404 dá stav „nenastaven“

**ID:** `SYMBOL-41ec5c761b038f11` · **Volání `test`:** ř. 86 · **Callback:** `86–89` · **Skupina:** [`main.@group:1`](#symbol-e072577661cf5542) · **Původní název:** `404 (starší backend) ⇒ nenastaven`

**Příprava:** Klient z [`_klient`](#symbol-9f69580b324f5417) se stavem 404 a tělem `{"detail":"Not Found"}`.

**Požadovaný assert contract:** Stav výsledku je `KontaktStav.nenastaven`.

**Meze:** Že jde o starší backend, je jen v názvu. Vazba: kontakt projektu nemá CALC kartu; případ ověřuje jen stav a text načtení kontaktu.

<a id="symbol-104d3edd2bb4db28"></a>
#### 1.4 Bez spojení je kontakt „nedostupný“, ne „nenastaven“

**ID:** `SYMBOL-104d3edd2bb4db28` · **Volání `test`:** ř. 91 · **Callback:** `91–93` · **Skupina:** [`main.@group:1`](#symbol-e072577661cf5542) · **Původní název:** `bez spojení ⇒ nedostupný (⛔ netvrdit „není nastaven")`

**Příprava:** Klient z [`_klient`](#symbol-9f69580b324f5417) se stavem 0, pro který atrapa vyhodí chybu spojení.

**Požadovaný assert contract:** Stav výsledku je `KontaktStav.nedostupny`.

**Meze:** Text řádku se tu nekontroluje (ten hlídá případ 1.7). Vazba: kontakt projektu nemá CALC kartu; případ ověřuje jen stav a text načtení kontaktu.

<a id="symbol-7d16769f8f111bbd"></a>
#### 1.5 Stav „nastaven“ ukáže adresu ze serveru

**ID:** `SYMBOL-7d16769f8f111bbd` · **Volání `testWidgets`:** ř. 97 · **Callback:** `97–104` · **Skupina:** [`main.@group:2`](#symbol-b747b629f6f26f43) · **Původní název:** `nastaven ⇒ ukáže adresu ze serveru`

**Příprava:** [`_wrap`](#symbol-384fab27aab7abf4) s `KontaktTile`, jehož funkce `nacti` vrátí stav `nastaven` se syntetickou adresou; jedna pumpa.

**Požadovaný assert contract:** Text adresy je ve stromu právě jednou.

**Meze:** Načtení ze serveru se tu nevolá; funkci načtení dodává případ. Vazba: kontakt projektu nemá CALC kartu; případ ověřuje jen stav a text načtení kontaktu.

<a id="symbol-0ae0f8fc7d77936a"></a>
#### 1.6 Stav „nenastaven“ ukáže „Kontakt není nastaven“ a řádek nejde klepnout

**ID:** `SYMBOL-0ae0f8fc7d77936a` · **Volání `testWidgets`:** ř. 106 · **Callback:** `107–115` · **Skupina:** [`main.@group:2`](#symbol-b747b629f6f26f43) · **Původní název:** `nenastaven ⇒ „Kontakt není nastaven", nelze klepnout`

**Příprava:** [`_wrap`](#symbol-384fab27aab7abf4) s `KontaktTile`, jehož funkce `nacti` vrátí stav `nenastaven`; jedna pumpa.

**Požadovaný assert contract:** Text `Kontakt není nastaven` je jednou a `ListTile.onTap` je `null`.

**Meze:** Kontroluje se jen český text. Vazba: kontakt projektu nemá CALC kartu; případ ověřuje jen stav a text načtení kontaktu.

<a id="symbol-015571d588ff391e"></a>
#### 1.7 Bez spojení řádek řekne, že kontakt teď nejde načíst

**ID:** `SYMBOL-015571d588ff391e` · **Volání `testWidgets`:** ř. 117 · **Callback:** `117–123` · **Skupina:** [`main.@group:2`](#symbol-b747b629f6f26f43) · **Původní název:** `bez spojení ⇒ „Kontakt teď nejde načíst…"`

**Příprava:** [`_wrap`](#symbol-384fab27aab7abf4) s `KontaktTile`, jehož funkce `nacti` vrátí stav `nedostupny`; jedna pumpa.

**Požadovaný assert contract:** Právě jeden text obsahuje `Kontakt teď nejde načíst`.

**Meze:** Zbytek věty a klepnutí se nekontrolují. Vazba: kontakt projektu nemá CALC kartu; případ ověřuje jen stav a text načtení kontaktu.

<a id="symbol-66224aa46dee54d0"></a>
#### 1.8 V kódu mobilu není natvrdo žádný odkaz `mailto:` s adresou

**ID:** `SYMBOL-66224aa46dee54d0` · **Volání `test`:** ř. 126 · **Callback:** `126–139` · **Původní název:** `⛔ v kódu mobilu už není natvrdo žádný mailto: s adresou`

**Příprava:** Rekurzivní výčet `Directory('lib')`, soubory s příponou `.dart` (filtr `where`); regulární výraz `mailto:` následovaný znaky adresy a `@`.

**Požadovaný assert contract:** Žádný soubor nemá shodu (důvod aserce je cesta) a `lib/presentation/pages/settings/settings_page.dart` obsahuje `const KontaktTile()`.

**Meze:** Textová kontrola zdroje; adresa bez předpony `mailto:` ani soubory jiné než `.dart` se nehledají. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-a347d4fcc742d756"></a>
#### `_Adapter`

**ID:** `SYMBOL-a347d4fcc742d756` · **Umístění:** `22–51` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 22, deklarace na ř. 23: atrapa `HttpClientAdapter` pro Dio s pevným stavem HTTP a tělem odpovědi. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nepoužívá přímo; používá ho helper [`_klient`](#symbol-9f69580b324f5417).

<a id="symbol-83de9ef2ff88e5da"></a>
#### `_Adapter.new`

**ID:** `SYMBOL-83de9ef2ff88e5da` · **Umístění:** `24` · **Role:** konstruktor třídy · **Vlastník:** [`_Adapter`](#symbol-a347d4fcc742d756)

Konstruktor uloží stav a tělo.

<a id="symbol-99ae57cb8ec7c06d"></a>
#### `_Adapter.fetch`

**ID:** `SYMBOL-99ae57cb8ec7c06d` · **Umístění:** `28–47` · **Role:** člen třídy · **Vlastník:** [`_Adapter`](#symbol-a347d4fcc742d756)

Pro stav 0 vyhodí `DioException.connectionError` s důvodem `offline`; jinak vrátí `ResponseBody.fromString` s tělem, stavem a hlavičkou `application/json`.

<a id="symbol-037b7fee9046d6a6"></a>
#### `_Adapter.close`

**ID:** `SYMBOL-037b7fee9046d6a6` · **Umístění:** `49–50` · **Role:** člen třídy · **Vlastník:** [`_Adapter`](#symbol-a347d4fcc742d756)

Prázdná implementace.

<a id="symbol-9f69580b324f5417"></a>
#### `_klient`

**ID:** `SYMBOL-9f69580b324f5417` · **Umístění:** `53–57` · **Role:** pomocná definice

Sestaví `Dio` se základní adresou `https://server.invalid` a adaptérem [`_Adapter`](#symbol-a347d4fcc742d756) a vrátí nad ním [`KontaktApiClient`](../mobile/kontakt.md#symbol-1fee92f06761addc). Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 1.1, 1.2, 1.3, 1.4).

<a id="symbol-384fab27aab7abf4"></a>
#### `_wrap`

**ID:** `SYMBOL-384fab27aab7abf4` · **Umístění:** `59–64` · **Role:** pomocná definice

Obalí widget do `MaterialApp` v češtině s delegáty lokalizací a `Scaffold`. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 1.5, 1.6, 1.7).

<a id="symbol-fc9aa064152ffeaf"></a>
#### `main`

**ID:** `SYMBOL-fc9aa064152ffeaf` · **Umístění:** `66–140` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-e072577661cf5542"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e072577661cf5542` · **Volání:** ř. 67 · **Umístění:** `67–94` · **Role:** registrační kořen

Skupina `klient GET /api/v1/app/kontakt` registruje 4 případy (č. 1.1, 1.2, 1.3, 1.4).

<a id="symbol-b747b629f6f26f43"></a>
#### `main.@group:2`

**ID:** `SYMBOL-b747b629f6f26f43` · **Volání:** ř. 96 · **Umístění:** `96–124` · **Role:** registrační kořen

Skupina `řádek v Nastavení` registruje 3 případy (č. 1.5, 1.6, 1.7).

## Modul 2: `u15_b4_b6_b9_2026_10_19_test.dart`

**Zdroj:** `mobile/test/presentation/u15_b4_b6_b9_2026_10_19_test.dart`

Hlavička souboru (ř. 1–20) shrnuje doplněk U15 podle rozhodnutí majitele (B4, B6, B9); věty o tom, co na starším kódu „spadne“, jsou historické. Podle hlavičky testy hlídají jen text, zobrazení a upozornění; výpočet dávky, IOB ani podmínky alarmů se nemění. Skupina B4 volá [`TextyAlarmu.rizikoHypoTelo`](../mobile/texty-alarmu.md#symbol-a84878c30f9e4890) a čte zdroj služby pozadí přes [`_src`](#symbol-280157188b7c7282). Skupina B6 zapisuje přes [`_vlozGlykemii`](#symbol-476b208832b09f50) do databáze Drift v paměti z [`_novaDb`](#symbol-2f9431ab2ac92810) a volá [`GlucoseReadingDao.markRejectedIfPending`](../mobile/glykemie-dao.md#symbol-5e13992bf073711a), [`GlucoseReadingDao.watchKliceOdmitnutych`](../mobile/glykemie-dao.md#symbol-cdc39cd32ebb84b8) a [`OdmitnuteGlykemiePotvrzeni`](../mobile/odmitnute-glykemie.md#symbol-340f88b4d1017f22). Skupina B9 (1) staví [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) nad stavem kubitu po [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5) s atrapou [`MockBolusApi`](#symbol-b9c1c3a6dca40c68); skupina B9 (2) volá [`pocetBlokuKodu`](../mobile/katalog-format.md#symbol-a9de730078d81d20), [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) a [`textChybySouboru`](../mobile/import-obrazovka.md#symbol-2a2b7d2100153e14).

### Dohledatelné test cases

<a id="symbol-c3a64cdc4b9798d8"></a>
#### 2.1 Text „Riziko hypoglykémie“ ukáže stáří dat od 5 min

**ID:** `SYMBOL-c3a64cdc4b9798d8` · **Volání `test`:** ř. 79 · **Callback:** `79–95` · **Skupina:** [`main.@group:1`](#symbol-1d9babfa915becae) · **Původní název:** `test_riziko_hypo_stari_dat_v_textu_2026_10_19`

**Příprava:** `TextyAlarmu.rizikoHypoTelo` se skóre 82 a stářím dat 17,4 min, 2 min, bez stáří, 4,9 min a 5 min.

**Požadovaný assert contract:** Pro 17,4 min je text přesně „Skóre 82/100. Sledujte glykémii. (data 17 min stará)“, nový řádek a „Toto není lékařský nástroj.“; pro 2 min, bez stáří a pro 4,9 min je text bez údaje o stáří; pro 5 min text obsahuje „(data 5 min stará)“.

**Meze:** Hranice se zkouší jen hodnotami 4,9 a 5 min, zaokrouhlení jen vstupem 17,4 min. Skóre ani podmínka notifikace se tu nepočítají. Vazba: text rizikové notifikace nemá v registru výpočtů vlastní CALC kartu; případ ověřuje jen skládání textu, ne skóre ani podmínku alarmu.

<a id="symbol-fafd28ca452107c1"></a>
#### 2.2 Služba pozadí čte stáří dat a podmínka, ID i kanál notifikace rizika zůstávají

**ID:** `SYMBOL-fafd28ca452107c1` · **Volání `test`:** ř. 97 · **Callback:** `98–114` · **Skupina:** [`main.@group:1`](#symbol-1d9babfa915becae) · **Původní název:** `test_riziko_hypo_jen_text_podminka_id_kanal_beze_zmeny_2026_10_19`

**Příprava:** Čte se `lib/core/services/background_cgm_service.dart` přes [`_src`](#symbol-280157188b7c7282).

**Požadovaný assert contract:** Text obsahuje přesný zápis čtení `cgm_age_min` do `cgmAgeMin`, volání `TextyAlarmu.rizikoHypoTelo(`, podmínku s přepínačem `hypo_risk_notifications` (výchozí `true`) a skóre aspoň 70, odstup `30 * 60 * 1000` ms od poslední notifikace, regulárním výrazem `id: 11` s kanálem `hypoRiskChannelId` a nadpis `⚠️ Riziko hypoglykémie (${riskScore}b)`.

**Meze:** Textová kontrola zdroje; že stáří dat v podmínce není, dokládá jen přítomnost nezměněného zápisu podmínky, ne nepřítomnost jiného použití. Notifikace se nespouští. Vazba: [CALC-CGM-SMART-NOTIFICATION-GATES](../../technika/cgm-navazujici-upozorneni.md#chytre-brany).

<a id="symbol-08f830e383d6f5e3"></a>
#### 2.3 „Beru na vědomí“ skryje jen současná odmítnutí; nové odmítnutí upozornění vrátí a nic se nesmaže

**ID:** `SYMBOL-08f830e383d6f5e3` · **Volání `test`:** ř. 131 · **Callback:** `131–173` · **Skupina:** [`main.@group:2`](#symbol-91a2c0d857afddce) · **Původní název:** `test_potvrzeni_skryje_jen_soucasna_odmitnuti_2026_10_19`

**Příprava:** [`_vlozGlykemii`](#symbol-476b208832b09f50) vloží řádky `g1` a `g2` s hodnotami glykémie 50 a 45 (syntetické hodnoty pole `value`; podle reference [`GlucoseReadingDao`](../mobile/glykemie-dao.md#symbol-6dbc882f192db601) je pole v mmol/l); předvolby z `setUp` skupiny.

**Požadovaný assert contract:** `markRejectedIfPending('g1')` vrátí 1; `watchKliceOdmitnutych` dá 1 klíč a [`OdmitnuteGlykemiePotvrzeni.nepotvrzenych`](../mobile/odmitnute-glykemie.md#symbol-444dc7adeb129710) s načtenými potvrzenými vrátí 1; po [`OdmitnuteGlykemiePotvrzeni.potvrd`](../mobile/odmitnute-glykemie.md#symbol-02431a4bf5c8504e) vrátí 0 a [`OdmitnuteGlykemiePotvrzeni.nacti`](../mobile/odmitnute-glykemie.md#symbol-19f024f8be8cd6c4) vrátí totéž (uloženo v předvolbách); po prodlevě 5 ms `markRejectedIfPending('g2')` vrátí 1, klíče jsou 2 a nepotvrzený 1; řádek `g1` existuje, `isDeleted` je `false`, `syncStatus` je `GlucoseReadingDao.stavOdmitnuto` a `value` 50; [`GlucoseReadingDao.watchPocetOdmitnutych`](../mobile/glykemie-dao.md#symbol-06052aeac7bace4b) dá 2.

**Meze:** Zkouší se jen 2 řádky v jedné posloupnosti. Ikona ani obrazovka se nespouští. Vazba: potvrzení odmítnutých glykémií nemá CALC kartu; případ ověřuje lokální stav databáze a předvoleb, ne výpočet nad glykémií.

<a id="symbol-15f418e402a93af1"></a>
#### 2.4 Klíč potvrzení je mezi osobními předvolbami mazanými při přepnutí účtu

**ID:** `SYMBOL-15f418e402a93af1` · **Volání `test`:** ř. 175 · **Callback:** `176–185` · **Skupina:** [`main.@group:2`](#symbol-91a2c0d857afddce) · **Původní název:** `test_potvrzeni_maze_prepnuti_uctu_a_klic_je_v_prefkeys_2026_10_19`

**Příprava:** Bez přípravy kromě `setUp` skupiny.

**Požadovaný assert contract:** `AccountSwitchCleanup.prefsOsobni` obsahuje `PrefKeys.odmitnuteGlykemiePotvrzeno` a ten má hodnotu `odmitnute_glykemie_potvrzeno_v1`.

**Meze:** Mazání při přepnutí účtu se nespouští; ověřuje se jen členství v seznamu. Vazba: seznam osobních klíčů předvoleb; nejde o výpočet.

<a id="symbol-73c6a6ade339ddbe"></a>
#### 2.5 Ikona synchronizace počítá jen nepotvrzená odmítnutí a nabízí „Beru na vědomí“

**ID:** `SYMBOL-73c6a6ade339ddbe` · **Volání `test`:** ř. 190 · **Callback:** `191–221` · **Skupina:** [`main.@group:2`](#symbol-91a2c0d857afddce) · **Původní název:** `test_ikona_pocita_jen_nepotvrzene_a_nabizi_beru_na_vedomi_2026_10_19`

**Příprava:** Čte se `lib/presentation/widgets/pending_sync_indicator.dart` přes [`_src`](#symbol-280157188b7c7282); klíče `a@1` a `b@2` a jejich množina jako potvrzené.

**Požadovaný assert contract:** Text obsahuje `glucoseReadingDao.watchKliceOdmitnutych()`, `OdmitnuteGlykemiePotvrzeni.nepotvrzenych(`, klíč `sync-pozornost-beru-na-vedomi`, volání `_beruNaVedomi(odmitnuteGlykemie)` a nadpis z `l10n.u15RejectedGlucoseAck`; neobsahuje `deleteReading` ani `.delete(`. [`SyncPozornost.z`](../mobile/sync-pozornost.md#symbol-565fdbbe5e80e931) s prázdnou frontou a 0 nepotvrzenými dá `celkem` 0; s přidaným klíčem `c@3` dá `glykemie` 1.

**Meze:** Napojení ikony se hlídá jen textem zdroje (komentář ř. 187–189 uvádí, že widgetový test s živou databází visel); že se ikona nekreslí, je jen odvozeno z `celkem` 0. Vazba: počítání nepotvrzených odmítnutí a textová kontrola ikony; nejde o výpočet.

<a id="symbol-2f65401ac6eff9e7"></a>
#### 2.6 Rovnice pod dávkou nemá kroky „±0,0“ a dávka zůstává 6,2 U

**ID:** `SYMBOL-2f65401ac6eff9e7` · **Volání `testWidgets`:** ř. 304 · **Callback:** `305–348` · **Zmrazený rozsah (historie):** `305–346` · **Skupina:** [`main.@group:3`](#symbol-e5eb80a5759ded51) · **Původní název:** `test_rovnice_bez_nulovych_kroku_davka_beze_zmeny_2026_10_19`

**Příprava:** Příprava skupiny (`setUp`): atrapa API vrací odpověď z lokální funkce `json` (dávka 6,2 U, korekce 0,04 U, úprava IOB −0,03 U, trend −0,8 U) a v databázi je glykémie 7,4 mmol/l ze zdroje `dexcom_share` před 2 min. Případ: `BolusCalculatorCubit` s atrapou a DAO, `loadSuggestion` s jídlem 1, 1 porcí a 70 g sacharidů v `runAsync`; [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) (jídlo `Oběd`) v tmavém tématu a češtině; pumpy po 50 a 300 ms.

**Požadovaný assert contract:** Text `= 7,0 -0,8 = 6,2 U` je jednou; žádný text neobsahuje `-0.0`, `+0.0`, `-0,0` ani `+0,0`; `editedDose` ve stavu `BolusCalcReady` je 6,2 U.

**Meze:** Kroky pod mezí se zkouší jen hodnotami 0,04 a −0,03 U z pevné odpovědi. Že se dávka nemění, dokládá jen rovnost 6,2 U s dávkou z atrapy; výpočet na serveru se nevolá. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-55a28e25d81575e3"></a>
#### 2.7 Mez kroků rovnice je ve zdroji 0,049, ne 0,001

**ID:** `SYMBOL-55a28e25d81575e3` · **Volání `test`:** ř. 350 · **Callback:** `350–356` · **Zmrazený rozsah (historie):** `348–354` · **Skupina:** [`main.@group:3`](#symbol-e5eb80a5759ded51) · **Původní název:** `test_mez_kroku_rovnice_0_049_ve_zdroji_2026_10_19`

**Příprava:** Čte se `lib/presentation/widgets/meal_insight_card.dart` přes [`_src`](#symbol-280157188b7c7282).

**Požadovaný assert contract:** Text neobsahuje `correction.abs() > 0.001`, `trendAdj.abs() > 0.001` ani `iobAdj.abs() > 0.001` a obsahuje `if (iobAdj.abs() > 0.049) {`.

**Meze:** Textová kontrola; mez 0,049 se pozitivně hledá jen u IOB, u korekce a trendu jen nepřítomnost staré meze. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-178ef35b6b18b3d5"></a>
#### 2.8 Import katalogu s více bloky kódu se odmítne s vysvětlující větou

**ID:** `SYMBOL-178ef35b6b18b3d5` · **Volání `test`:** ř. 364 · **Callback:** `364–380` · **Zmrazený rozsah (historie):** `362–378` · **Skupina:** [`main.@group:4`](#symbol-9cd75f6205119129) · **Původní název:** `test_vice_bloku_kodu_odmitnuto_s_vetou_2026_10_19`

**Příprava:** Text konverzace se 2 bloky `json` s obálkou katalogu (konstanta skupiny `blok`); české lokalizace.

**Požadovaný assert contract:** [`pocetBlokuKodu`](../mobile/katalog-format.md#symbol-a9de730078d81d20) vrátí 2; `nacistJsonText` vyhodí `ChybaSouboruKatalogu` s kódem `multiple_code_blocks`; `textChybySouboru` dá „Vložte jen odpověď AI (bez celé konverzace).“

**Meze:** Zkouší se jen 2 shodné bloky; různý obsah bloků ne. Vazba: rozpoznání bloků kódu a chybová hláška importu nemají vlastní CALC kartu; případ ověřuje jen kód chyby a text.

<a id="symbol-9ec22c6c2ba7e873"></a>
#### 2.9 Jeden blok kódu i samotný JSON se dál načtou

**ID:** `SYMBOL-9ec22c6c2ba7e873` · **Volání `test`:** ř. 382 · **Callback:** `382–385` · **Zmrazený rozsah (historie):** `380–383` · **Skupina:** [`main.@group:4`](#symbol-9cd75f6205119129) · **Původní název:** `test_jeden_blok_dal_projde_2026_10_19`

**Příprava:** Text s jedním blokem `json` a samotná obálka `blok`.

**Požadovaný assert contract:** [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) vrátí pro každý z textů mapu (`isA<Map>`).

**Meze:** Obsah mapy se nekontroluje. Vazba: rozpoznání bloků kódu a chybová hláška importu nemají vlastní CALC kartu; případ ověřuje jen kód chyby a text.

### Vlastní pomocné definice a registrace

<a id="symbol-b9c1c3a6dca40c68"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-b9c1c3a6dca40c68` · **Umístění:** `50` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-e5eb80a5759ded51), [`main.@group:3.@setUp:1`](#symbol-68a692881257c02b).

<a id="symbol-280157188b7c7282"></a>
#### `_src`

**ID:** `SYMBOL-280157188b7c7282` · **Umístění:** `52` · **Role:** pomocná definice

Přečte soubor relativně k pracovnímu adresáři jako text. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 2.2, 2.5, 2.7).

<a id="symbol-2f9431ab2ac92810"></a>
#### `_novaDb`

**ID:** `SYMBOL-2f9431ab2ac92810` · **Umístění:** `54–59` · **Role:** pomocná definice

Vrátí `AppDatabase.forTesting` nad SQLite v paměti (`NativeDatabase.memory()`) se synchronním zavíráním proudů. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@setUp:1`](#symbol-da635dc7abb9d8dd).

<a id="symbol-476b208832b09f50"></a>
#### `_vlozGlykemii`

**ID:** `SYMBOL-476b208832b09f50` · **Umístění:** `61–74` · **Role:** pomocná definice

Vloží přes `insertReading` řádek s daným místním klíčem, uživatelem 1, hodnotou `value`, časem před 5 min, zdrojem `libre_api` a časy vytvoření a změny `now`. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 2.3).

<a id="symbol-d7494be4f2606db8"></a>
#### `main`

**ID:** `SYMBOL-d7494be4f2606db8` · **Umístění:** `76–387` · **Zmrazený rozsah (historie):** `76–385` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-1d9babfa915becae"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1d9babfa915becae` · **Volání:** ř. 78 · **Umístění:** `78–115` · **Role:** registrační kořen

Skupina `B4 B — „Riziko hypoglykémie" ukazuje stáří dat` registruje 2 případy (č. 2.1, 2.2).

<a id="symbol-91a2c0d857afddce"></a>
#### `main.@group:2`

**ID:** `SYMBOL-91a2c0d857afddce` · **Volání:** ř. 118 · **Umístění:** `118–222` · **Role:** registrační kořen

Skupina `B6 B — trvale odmítnuté glykémie: Beru na vědomí` registruje `setUp`, `tearDown` a 3 případy (č. 2.3, 2.4, 2.5). Deklaruje pozdě nastavovanou databázi.

<a id="symbol-da635dc7abb9d8dd"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-da635dc7abb9d8dd` · **Volání:** ř. 121 · **Umístění:** `121–124` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné mockované předvolby a založí databázi přes [`_novaDb`](#symbol-2f9431ab2ac92810).

<a id="symbol-a9818e23a8288a07"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-a9818e23a8288a07` · **Volání:** ř. 126 · **Umístění:** `126–129` · **Role:** registrační kořen

Po každém případu skupiny resetuje `GetIt` a zavře databázi.

<a id="symbol-e5eb80a5759ded51"></a>
#### `main.@group:3`

**ID:** `SYMBOL-e5eb80a5759ded51` · **Volání:** ř. 225 · **Umístění:** `225–357` · **Zmrazený rozsah (historie):** `225–355` · **Role:** registrační kořen

Skupina `B9 B — rovnice pod dávkou bez kroků < 0,05 U` registruje `setUp`, `tearDown` a 2 případy (č. 2.6, 2.7) a definuje lokální funkci [`main.@group:3.json`](#symbol-09d82d3ba985209e). Deklaruje pozdě nastavovanou databázi a atrapu API.

<a id="symbol-09d82d3ba985209e"></a>
#### `main.@group:3.json`

**ID:** `SYMBOL-09d82d3ba985209e` · **Umístění:** `229–258` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-e5eb80a5759ded51)

Lokální funkce skupiny: vrátí odpověď kalkulačky jako JSON: návrh 915, dávka 6,2 U, zdroj `icr`, důvěra `high`, předstih 10 min, platnost 15 min od teď, `icr` 10,0 pro 70,0 g sacharidů a rozpis (jídlo 7,0 U, korekce 0,04 U, IOB −0,03 U, trend −0,8 U, cíl 6,0 mmol/l, ISF 1,7 a zdroj ISF `blok`). Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:3.@setUp:1`](#symbol-68a692881257c02b).

<a id="symbol-68a692881257c02b"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-68a692881257c02b` · **Volání:** ř. 260 · **Umístění:** `260–296` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné předvolby, zapne `RozpisVypoctuStore.zobrazitAutomaticky`, založí databázi v paměti a atrapu [`MockBolusApi`](#symbol-b9c1c3a6dca40c68), jejíž `suggest` s libovolnými pojmenovanými argumenty vrátí `BolusSuggestionResponse.fromJson` z [`main.@group:3.json`](#symbol-09d82d3ba985209e); resetuje `GetIt`, zaregistruje databázi a `RescueEventDao` a vloží glykémii 7,4 mmol/l ze zdroje `dexcom_share` s časem před 2 min.

<a id="symbol-d586729786aee0dc"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-d586729786aee0dc` · **Volání:** ř. 298 · **Umístění:** `298–302` · **Role:** registrační kořen

Po každém případu skupiny vypne `RozpisVypoctuStore.zobrazitAutomaticky`, resetuje `GetIt` a zavře databázi.

<a id="symbol-9cd75f6205119129"></a>
#### `main.@group:4`

**ID:** `SYMBOL-9cd75f6205119129` · **Volání:** ř. 360 · **Umístění:** `360–386` · **Zmrazený rozsah (historie):** `358–384` · **Role:** registrační kořen

Skupina `B9 B — import katalogu: víc bloků kódu ⇒ odmítnout` registruje 2 případy (č. 2.8, 2.9). Deklaruje konstantu `blok` s obálkou katalogu `glucobite-meal-catalog` verze 1 bez položek.

## Modul 3: `u15_rizika_drobnosti_2026_10_19_test.dart`

**Zdroj:** `mobile/test/presentation/u15_rizika_drobnosti_2026_10_19_test.dart`

Hlavička souboru (ř. 1–18) shrnuje rizika a drobnosti U15 (K-U10-1, K-U14-2, K-U14-3, U3); věty o tom, co na starším kódu „spadne“, jsou historické. Podle hlavičky testy nesahají na výpočet dávky, IOB ani podmínky alarmů. Skupina dlaždic bere definice z produkční [`fabAkceDefinice`](../mobile/definice-rychlych-akci.md#symbol-a5be35065827b657) přes [`_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) a list [`FabAkceSheet`](../mobile/nabidka-akci.md#symbol-505bcae44510c767) staví přes [`_pumpSheet`](#symbol-93e5427ae76016a9); skupina notifikací volá [`TextyAlarmu.rizikoveOkno`](../mobile/texty-alarmu.md#symbol-4c3e599216f5854a), [`TextyAlarmu.poJidleTelo`](../mobile/texty-alarmu.md#symbol-36238bdcab87d20b) a [`hodinyCarkou`](../mobile/texty-alarmu.md#symbol-107bbb07f12d9624); ostatní skupiny čtou soubory repozitáře jako text přes [`_src`](#symbol-52b08142466cc41d) relativně k pracovnímu adresáři `mobile`.

### Dohledatelné test cases

<a id="symbol-8d2194e86ddde4d7"></a>
#### 3.1 ID definic dlaždic odpovídají výchozímu pořadí a obsahují Hypo

**ID:** `SYMBOL-8d2194e86ddde4d7` · **Volání `test`:** ř. 73 · **Callback:** `73–77` · **Skupina:** [`main.@group:1`](#symbol-a43178c05770e950) · **Původní název:** `test_id_definic_odpovidaji_vychozimu_poradi_2026_10_19`

**Příprava:** [`_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) s prázdným záznamem; projekce na `id` (`map`).

**Požadovaný assert contract:** Seznam ID je roven `FabAkceIds.vychoziPoradi` a obsahuje `FabAkceIds.hypo`.

**Meze:** Porovnává se s konstantou výchozího pořadí, ne s pořadím uloženým uživatelem. Vazba: definice rychlých akcí nemají CALC kartu; případ ověřuje jen ID, cíle a zobrazení dlaždic.

<a id="symbol-889d74ee44cc95e8"></a>
#### 3.2 Každá dlaždice zavře list a otevře svůj cíl

**ID:** `SYMBOL-889d74ee44cc95e8` · **Volání `test`:** ř. 79 · **Callback:** `80–100` · **Skupina:** [`main.@group:1`](#symbol-a43178c05770e950) · **Původní název:** `test_kazda_dlazdice_zavre_list_a_otevre_svuj_cil_2026_10_19`

**Příprava:** Pro každou položku tabulky ID ⇒ cíl nový záznam, [`_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2), výběr definice přes `firstWhere`, `onTap` a `Future.delayed(Duration.zero)`.

**Požadovaný assert contract:** Záznam je přesně `zavri` a očekávaný cíl: `hypo`, `pero`, nebo `trasa:` s cestou `/blood-pressure`, `/manual-glucose`, `/insulin-entry`, `/korekce`, `/quick-add`, `/meal-ai` a `/meal-manual` (podle ID tlaku, glykémie, inzulinu, korekce, jídla, jídla AI a ručního jídla).

**Meze:** Srovnání se starší tabulkou z komentáře se neprovádí; cíle jsou jen zapsané řetězce, navigace se nespouští. Vazba: definice rychlých akcí nemají CALC kartu; případ ověřuje jen ID, cíle a zobrazení dlaždic.

<a id="symbol-31878d7a01a9fce5"></a>
#### 3.3 Hlavní obrazovka bere definice z funkce a list nemá `defs[id]!`

**ID:** `SYMBOL-31878d7a01a9fce5` · **Volání `test`:** ř. 102 · **Callback:** `102–117` · **Skupina:** [`main.@group:1`](#symbol-a43178c05770e950) · **Původní název:** `test_main_scaffold_bere_definice_z_funkce_2026_10_19`

**Příprava:** Čte se `lib/presentation/widgets/main_scaffold.dart` a `lib/presentation/widgets/fab_akce_sheet.dart` přes [`_src`](#symbol-52b08142466cc41d).

**Požadovaný assert contract:** Text hlavní obrazovky obsahuje `fabAkceDefinice(`, `zavriList: () => Navigator.pop(ctx)`, `otevriHypo: () => RescueDialog.show(context, cgmValue: null)` a `otevriPero: () => showPenScanSheet(context)` a neobsahuje `FabAkceDef(`; text listu neobsahuje `defs[id]!`.

**Meze:** Textová kontrola zdroje; zápis `otevriTrasu` se nehledá. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-6800c5e7f87737af"></a>
#### 3.4 Bez některých definic se list otevře a Hypo v něm je

**ID:** `SYMBOL-6800c5e7f87737af` · **Volání `testWidgets`:** ř. 119 · **Callback:** `121–145` · **Skupina:** [`main.@group:1`](#symbol-a43178c05770e950) · **Původní název:** `test_chybejici_definice_list_se_otevre_a_hypo_je_tam_2026_10_19`

**Příprava:** Definice z [`_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) bez tlaku a korekce (filtr `where`); [`_pumpSheet`](#symbol-93e5427ae76016a9); pak klepnutí na `fab_upravit`.

**Požadovaný assert contract:** Bez výjimky; dlaždice `fab_akce_hypo` a `fab_akce_glykemie` jsou jednou, `fab_akce_tlak` a `fab_akce_korekce` nejsou; po klepnutí bez výjimky a se zámkem `fab_uprava_zamek_hypo` jednou.

**Meze:** Chybí jen definice tlaku a korekce; jiné kombinace se nezkoušejí. Hlavní obrazovka se nestaví. Vazba: definice rychlých akcí nemají CALC kartu; případ ověřuje jen ID, cíle a zobrazení dlaždic.

<a id="symbol-c40f017dacf0e119"></a>
#### 3.5 Klepnutí na Hypo v listu zavolá akci Hypo

**ID:** `SYMBOL-c40f017dacf0e119` · **Volání `testWidgets`:** ř. 147 · **Callback:** `148–154` · **Skupina:** [`main.@group:1`](#symbol-a43178c05770e950) · **Původní název:** `test_hypo_klepnuti_vola_hypo_akci_v_listu_2026_10_19`

**Příprava:** [`_pumpSheet`](#symbol-93e5427ae76016a9) s definicemi z [`_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) se záznamem; klepnutí na `fab_akce_hypo`.

**Požadovaný assert contract:** Záznam je přesně `zavri` a `hypo`.

**Meze:** Dialog léčby hypo se neotevírá; akce jen zapisuje do záznamu. Vazba: definice rychlých akcí nemají CALC kartu; případ ověřuje jen ID, cíle a zobrazení dlaždic.

<a id="symbol-6a066561352942b1"></a>
#### 3.6 Rizikové okno pro hypo píše glykémii s desetinnou čárkou

**ID:** `SYMBOL-6a066561352942b1` · **Volání `test`:** ř. 159 · **Callback:** `159–167` · **Skupina:** [`main.@group:2`](#symbol-80fafba099875a0e) · **Původní název:** `test_rizikove_okno_s_carkou_2026_10_19`

**Příprava:** `TextyAlarmu.rizikoveOkno` s glykémií 4,6 mmol/l.

**Požadovaný assert contract:** Nadpis je `🕐 Rizikové okno pro hypo`; tělo je přesně „Jste v rizikovém okně pro hypo a glykémie klesá (4,6 mmol/L) — mrkněte na to. (Orientační signál, ne lékařská rada.)“

**Meze:** Zkouší se jedna hodnota v češtině. Vazba: skládání textu notifikace nemá CALC kartu; podmínka a čas rizikového okna ani notifikace po jídle se zde nevyhodnocují.

<a id="symbol-005f93fed0b61263"></a>
#### 3.7 Notifikace po jídle píše CGM s čárkou a hodiny s čárkou

**ID:** `SYMBOL-005f93fed0b61263` · **Volání `test`:** ř. 169 · **Callback:** `169–176` · **Skupina:** [`main.@group:2`](#symbol-80fafba099875a0e) · **Původní název:** `test_po_jidle_cgm_s_carkou_2026_10_19`

**Příprava:** `TextyAlarmu.poJidleTelo` s jídlem `Rohlík` a CGM 9,43 mmol/l, totéž bez CGM; [`hodinyCarkou`](../mobile/texty-alarmu.md#symbol-107bbb07f12d9624) pro 90 min.

**Požadovaný assert contract:** Text s CGM je `Jídlo: Rohlík | CGM: 9,4 mmol/L`, bez CGM `Jídlo: Rohlík`; `hodinyCarkou(90)` dá `1,5 h`.

**Meze:** Zaokrouhlení na desetiny jen jedním vstupem. Vazba: skládání textu notifikace nemá CALC kartu; podmínka a čas rizikového okna ani notifikace po jídle se zde nevyhodnocují.

<a id="symbol-2422f548df3b3b5e"></a>
#### 3.8 Služba pozadí skládá texty přes nové funkce a ID i kanál rizikového okna zůstávají

**ID:** `SYMBOL-2422f548df3b3b5e` · **Volání `test`:** ř. 178 · **Callback:** `178–192` · **Skupina:** [`main.@group:2`](#symbol-80fafba099875a0e) · **Původní název:** `test_zdroj_pozadi_bez_tecky_id_a_kanal_beze_zmeny_2026_10_19`

**Příprava:** Čte se `lib/core/services/background_cgm_service.dart` přes [`_src`](#symbol-52b08142466cc41d).

**Požadovaný assert contract:** Text neobsahuje `toStringAsFixed(1)} mmol/L`, obsahuje `TextyAlarmu.rizikoveOkno(value: value)` a `TextyAlarmu.poJidleTelo(mealName: mealName, cgm: cgm)` a regulární výraz najde `id: 33` s kanálem `_proactiveHypoWindowChannelId`.

**Meze:** Textová kontrola zdroje; notifikace se nespouští. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-1d1777cdc9eae4d0"></a>
#### 3.9 Větve pluralu v generovaných lokalizacích nejsou delší než 80 znaků

**ID:** `SYMBOL-1d1777cdc9eae4d0` · **Volání `test`:** ř. 200 · **Callback:** `200–211` · **Skupina:** [`main.@group:3`](#symbol-00d00ddff62d3039) · **Původní název:** `test_vetve_pluralu_jsou_zalomene_jako_dart_format_2026_10_19`

**Příprava:** Pro `cs`, `en` a `sk` se přes [`_src`](#symbol-52b08142466cc41d) čte `lib/l10n/app_localizations_$loc.dart` po řádcích; řádek větve pluralu pozná regulární výraz (odsazení, `zero` až `other` a `: '`).

**Požadovaný assert contract:** Každý řádek větve má nejvýš 80 znaků (důvod aserce je jazyk a řádek); `tool/l10n_gen.py` obsahuje `def dart_len(line):`.

**Meze:** Komentář ř. 197–199 uvádí, že skript s volbou `--check` se tu spustit nedá; ověřuje se jen délka těchto řádků, ne celý formát. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-ff5a87ee645aafbd"></a>
#### 3.10 Česká tlačítka a texty zásob jsou bez rodu

**ID:** `SYMBOL-ff5a87ee645aafbd` · **Volání `test`:** ř. 219 · **Callback:** `219–231` · **Skupina:** [`main.@group:4`](#symbol-740bcf6d66c52028) · **Původní název:** `test_tlacitka_bez_rodu_cs_2026_10_19`

**Příprava:** [`main.@group:4.arb`](#symbol-e7b3589e13d7c98c) pro `cs`.

**Požadovaný assert contract:** `insulinPensCartridgeChanged` je `Náplň vyměněna`, `insulinPensNeedleChanged` `Jehla vyměněna`, `suppliesRestockButton` `Doplněno`, `suppliesRestockTitle` `Doplnění zásob`, `supplyUsedOne` `−1 · Vyměněno`, `rescueItemGramsVerify` `Gramáž ověřena na obalu` a `insulinPensTrackingOffHint` obsahuje `„Náplň vyměněna"`.

**Meze:** Jen vybrané klíče češtiny. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-412019fab9c6831c"></a>
#### 3.11 Žádný český ani slovenský text nemá tvar „…l(a)“ ani samostatné „jsem“ nebo „som“

**ID:** `SYMBOL-412019fab9c6831c` · **Volání `test`:** ř. 233 · **Callback:** `233–247` · **Skupina:** [`main.@group:4`](#symbol-740bcf6d66c52028) · **Původní název:** `test_zadny_text_cs_sk_s_rodem_a_ani_jsem_som_2026_10_19`

**Příprava:** [`main.@group:4.arb`](#symbol-e7b3589e13d7c98c) pro `cs` a `sk`; procházejí se položky s textovou hodnotou, jejichž klíč nezačíná `@`.

**Požadovaný assert contract:** Žádná hodnota nemá shodu s regulárním výrazem písmeno + `l(a)` ani samostatné slovo `jsem` nebo `som`.

**Meze:** Jiné rodové tvary se nehledají. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-3ba3ca8d1067fe51"></a>
#### 3.12 Hláška o smazané léčbě v synchronizaci je bez rodu

**ID:** `SYMBOL-3ba3ca8d1067fe51` · **Volání `test`:** ř. 249 · **Callback:** `249–253` · **Skupina:** [`main.@group:4`](#symbol-740bcf6d66c52028) · **Původní název:** `test_sync_smazana_lecba_bez_rodu_2026_10_19`

**Příprava:** Čte se `lib/data/remote/sync_service.dart` přes [`_src`](#symbol-52b08142466cc41d).

**Požadovaný assert contract:** Text neobsahuje `nechtěl(a)` a obsahuje `'nebyl váš záměr, zapište léčbu znovu.'`.

**Meze:** Textová kontrola zdroje. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-52b08142466cc41d"></a>
#### `_src`

**ID:** `SYMBOL-52b08142466cc41d` · **Umístění:** `32` · **Role:** pomocná definice

Přečte soubor relativně k pracovnímu adresáři jako text. Podle výskytu jména ve zdroji ho používají 4 z 12 případů modulu (č. 3.3, 3.8, 3.9, 3.12); dále helper [`main.@group:4.arb`](#symbol-e7b3589e13d7c98c).

<a id="symbol-91ba5fc2d17dcdd2"></a>
#### `_skutecneDefinice`

**ID:** `SYMBOL-91ba5fc2d17dcdd2` · **Umístění:** `34–42` · **Role:** pomocná definice

Doc komentář na ř. 34, deklarace na ř. 35: vrátí definice dlaždic z produkční [`fabAkceDefinice`](../mobile/definice-rychlych-akci.md#symbol-a5be35065827b657) s češtinou, akcentem `AccentPalette.copper` a akcemi, které zapisují do předaného záznamu (`zavri`, `hypo`, `pero` a `trasa:` s cestou). Podle výskytu jména ve zdroji ho používají 4 z 12 případů modulu (č. 3.1, 3.2, 3.4, 3.5).

<a id="symbol-93e5427ae76016a9"></a>
#### `_pumpSheet`

**ID:** `SYMBOL-93e5427ae76016a9` · **Umístění:** `44–68` · **Role:** pomocná definice

Nastaví fyzickou plochu 1200 × 3000 s poměrem pixelů 3 (vrácení v `addTearDown`), postaví `MaterialApp` v češtině se `Scaffold` a `FabAkceSheet` s definicemi, rozvržením (výchozí `FabAkceRozvrzeni.vychozi`) a prázdným `onZmena` a jednou pumpne. Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 3.4, 3.5).

<a id="symbol-3baf3bec3803b475"></a>
#### `main`

**ID:** `SYMBOL-3baf3bec3803b475` · **Umístění:** `70–255` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-a43178c05770e950"></a>
#### `main.@group:1`

**ID:** `SYMBOL-a43178c05770e950` · **Volání:** ř. 72 · **Umístění:** `72–155` · **Role:** registrační kořen

Skupina `🔴 K-U10-1 — definice dlaždic na jednom místě` registruje 5 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5).

<a id="symbol-80fafba099875a0e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-80fafba099875a0e` · **Volání:** ř. 158 · **Umístění:** `158–193` · **Role:** registrační kořen

Skupina `🟡 K-U14-2 — notifikace s desetinnou čárkou` registruje 3 případy (č. 3.6, 3.7, 3.8).

<a id="symbol-00d00ddff62d3039"></a>
#### `main.@group:3`

**ID:** `SYMBOL-00d00ddff62d3039` · **Volání:** ř. 196 · **Umístění:** `196–212` · **Role:** registrační kořen

Skupina `🟡 K-U14-3 — generované l10n ve tvaru dart format` registruje 1 případ (č. 3.9).

<a id="symbol-740bcf6d66c52028"></a>
#### `main.@group:4`

**ID:** `SYMBOL-740bcf6d66c52028` · **Volání:** ř. 215 · **Umístění:** `215–254` · **Role:** registrační kořen

Skupina `🟡 U3 — bez rodových tvarů` registruje 3 případy (č. 3.10, 3.11, 3.12) a definuje lokální funkci [`main.@group:4.arb`](#symbol-e7b3589e13d7c98c).

<a id="symbol-e7b3589e13d7c98c"></a>
#### `main.@group:4.arb`

**ID:** `SYMBOL-e7b3589e13d7c98c` · **Umístění:** `216–217` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-740bcf6d66c52028)

Lokální funkce skupiny: přečte `lib/l10n/app_$loc.arb` přes [`_src`](#symbol-52b08142466cc41d) a dekóduje JSON jako mapu. Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 3.10, 3.11).

## Modul 4: `u3_3_texty_podle_jazyka_2026_10_08_test.dart`

**Zdroj:** `mobile/test/presentation/u3_3_texty_podle_jazyka_2026_10_08_test.dart`

Hlavička souboru (ř. 1–26) popisuje U3-3 / PA-5 a PA-6: texty, které se nepřekládaly (body A až E); věty „dnes padá“ a „dřív“ jsou historické. Podle hlavičky se čísla statistik nemění. `main` vytvoří lokalizace `cs`, `en` a `sk`; případy volají čisté funkce [`addPenThresholdHintText`](../mobile/rucni-glykemie-a-texty.md#symbol-d4f01be815c0714a), [`textCasovaniDavkyUJidla`](../mobile/rucni-glykemie-a-texty.md#symbol-bde2fb9fb9eb9f7a), [`textTypuDavkyUJidla`](../mobile/rucni-glykemie-a-texty.md#symbol-37a83c732d07a552), [`tirBarStatistik`](../mobile/rucni-glykemie-a-texty.md#symbol-52bae3ecea6265a9) a [`textDneNasazeniSenzoru`](../mobile/rucni-glykemie-a-texty.md#symbol-d773f5fc72428bdc) a statické kontroly čtou soubory aplikace jako text přes [`main.zdroj`](#symbol-e649f4e3f98d63e3).

### Dohledatelné test cases

<a id="symbol-4893788fa6d109ae"></a>
#### 4.1 Nápověda pod prahem v průvodci perem se překládá podle jazyka

**ID:** `SYMBOL-4893788fa6d109ae` · **Volání `test`:** ř. 47 · **Callback:** `47–61` · **Skupina:** [`main.@group:1`](#symbol-ed1a32a064811342) · **Původní název:** `napoveda_prahu_se_preklada_podle_jazyka_2026_10_08`

**Příprava:** `addPenThresholdHintText` se stavem `AddPenThresholdHint.lowData` pro `cs` a `en`, se stavem `error` pro `en` a s `null`.

**Požadovaný assert contract:** Pro `lowData` je text roven `addPenThresholdHintLowData` daného jazyka a anglický se liší od českého; pro `error` je `addPenThresholdHintError`; pro `null` vrátí `null`.

**Meze:** Slovenština se u této funkce nezkouší. Vazba: text podle jazyka; nejde o výpočet a funkce nemá CALC kartu.

<a id="symbol-94e577c32d62d177"></a>
#### 4.2 Ve stavu průvodce se drží důvod nápovědy, ne přeložený text

**ID:** `SYMBOL-94e577c32d62d177` · **Volání `test`:** ř. 63 · **Callback:** `63–72` · **Skupina:** [`main.@group:1`](#symbol-ed1a32a064811342) · **Původní název:** `ve_stavu_pruvodce_neni_prelozeny_text_2026_10_08`

**Příprava:** Čte se `lib/presentation/pages/insulin/add_pen_wizard_page.dart` přes [`main.zdroj`](#symbol-e649f4e3f98d63e3).

**Požadovaný assert contract:** Text obsahuje `AddPenThresholdHint? _thresholdHint;`, neobsahuje `String? _thresholdHint`, regulární výraz `_thresholdHint\s*=\s*l10n\.` nemá shodu a text obsahuje `helperText: addPenThresholdHintText(l10n, _thresholdHint)`.

**Meze:** Textová kontrola zdroje. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-beb3371f002f71bd"></a>
#### 4.3 Po přepnutí jazyka je nápověda v novém jazyce

**ID:** `SYMBOL-beb3371f002f71bd` · **Volání `testWidgets`:** ř. 74 · **Callback:** `75–105` · **Skupina:** [`main.@group:1`](#symbol-ed1a32a064811342) · **Původní název:** `napoveda_po_prepnuti_jazyka_v_novem_jazyce_2026_10_08`

**Příprava:** `ValueNotifier` s jazykem `cs`; `ValueListenableBuilder` staví `MaterialApp` s aktuálním jazykem a textem z `addPenThresholdHintText` pro `lowData`; pak přepnutí na `en` a další pumpy.

**Požadovaný assert contract:** Nejdřív je český text jednou; po přepnutí je anglický text jednou a český žádný.

**Meze:** Zkouší se čistá funkce v `Builder`, ne obrazovka průvodce; že stav drží důvod, dokládá jen textová kontrola v případu 4.2. Vazba: text podle jazyka; nejde o výpočet a funkce nemá CALC kartu.

<a id="symbol-d96db78f30685b98"></a>
#### 4.4 Časování dávky u jídla v deníku je podle jazyka

**ID:** `SYMBOL-d96db78f30685b98` · **Volání `test`:** ř. 109 · **Callback:** `109–120` · **Skupina:** [`main.@group:2`](#symbol-cb366dd7a0820125) · **Původní název:** `casovani_davky_v_anglictine_2026_10_08`

**Příprava:** `textCasovaniDavkyUJidla` s posunem v minutách pro `en`, `cs` a `sk`.

**Požadovaný assert contract:** Anglicky: −15 min dá `en.mealDetailPreBolus(15)`, tedy přesně `pre-bolus 15 min before the meal`; 0, 5 a −5 min dají `with the meal`; 20 min dá `+20 min`. Česky 0 min dá `při jídle` a −10 min `pre-bolus 10 min před jídlem`; slovensky 0 min dá `pri jedle`.

**Meze:** Hranice se zkouší jen hodnotami 5 a −5 min; sousední hodnoty ne. Vazba: [CALC-HISTORY-TIMING](../../medicina/denik-zvyrazneni.md).

<a id="symbol-2900bc6640750a3c"></a>
#### 4.5 Typ dávky v deníku je podle jazyka a neznámý typ nezmizí

**ID:** `SYMBOL-2900bc6640750a3c` · **Volání `test`:** ř. 122 · **Callback:** `122–128` · **Skupina:** [`main.@group:2`](#symbol-cb366dd7a0820125) · **Původní název:** `typ_davky_v_anglictine_a_neznamy_nezmizi_2026_10_08`

**Příprava:** `textTypuDavkyUJidla` pro `rapid`, `long` a `mixed`.

**Požadovaný assert contract:** Anglicky `rapid` dá `Rapid` a `long` `Long-acting`; česky `Rychlý` a `Pomalý`; neznámý `mixed` dá v angličtině `mixed` (DK11).

**Meze:** Jiné neznámé typy se nezkoušejí. Vazba: text podle jazyka; nejde o výpočet a funkce nemá CALC kartu.

<a id="symbol-8ac6febebf7631a0"></a>
#### 4.6 V deníku už nejsou české texty natvrdo

**ID:** `SYMBOL-8ac6febebf7631a0` · **Volání `test`:** ř. 130 · **Callback:** `130–138` · **Skupina:** [`main.@group:2`](#symbol-cb366dd7a0820125) · **Původní název:** `v_deniku_uz_neni_natvrdo_cesky_2026_10_08`

**Příprava:** Čte se `lib/presentation/pages/record_history/record_history_page.dart` přes [`main.zdroj`](#symbol-e649f4e3f98d63e3).

**Požadovaný assert contract:** Text neobsahuje literály `'při jídle'`, `'Rychlý'`, `'Pomalý'` ani začátek `'pre-bolus `.

**Meze:** Textová kontrola; zápis v uvozovkách se nehledá. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-cc768d8c6be25e2c"></a>
#### 4.7 Popisky pruhu času v rozmezí jsou anglicky

**ID:** `SYMBOL-cc768d8c6be25e2c` · **Volání `testWidgets`:** ř. 169 · **Callback:** `169–175` · **Skupina:** [`main.@group:3`](#symbol-a4d5ab1e48018523) · **Původní název:** `popisky_pruhu_anglicky_2026_10_08`

**Příprava:** [`main.@group:3.pumpni`](#symbol-9f11d1a9f7cf4e57) s jazykem `en` a statistikami skupiny.

**Požadovaný assert contract:** Texty `In range 75%`, `Below target 3%` a `Above 22%` jsou jednou; žádný text neobsahuje `cíl`.

**Meze:** Čísla pocházejí z pevného `CGMStats`; jejich výpočet se nezkouší. Vazba: zobrazení pevných procent z `CGMStats`; nic se nepřepočítává a `tirBarStatistik` nemá vlastní CALC kartu.

<a id="symbol-728b6f386e8515ad"></a>
#### 4.8 Popisky pruhu česky nemají zdvojené procento

**ID:** `SYMBOL-728b6f386e8515ad` · **Volání `testWidgets`:** ř. 177 · **Callback:** `178–184` · **Skupina:** [`main.@group:3`](#symbol-a4d5ab1e48018523) · **Původní název:** `popisky_pruhu_cesky_bez_dvojiho_procenta_2026_10_08`

**Příprava:** [`main.@group:3.pumpni`](#symbol-9f11d1a9f7cf4e57) s jazykem `cs`.

**Požadovaný assert contract:** Texty `V cíli 75%`, `Pod cílem 3%` a `Nad 22%` jsou jednou; text `V cíli 75% 75%` není.

**Meze:** Čísla pocházejí z pevného `CGMStats`. Vazba: zobrazení pevných procent z `CGMStats`; nic se nepřepočítává a `tirBarStatistik` nemá vlastní CALC kartu.

<a id="symbol-20dfe2e8280bc899"></a>
#### 4.9 Stránka statistik nemá české popisky pruhu natvrdo

**ID:** `SYMBOL-20dfe2e8280bc899` · **Volání `test`:** ř. 186 · **Callback:** `186–191` · **Skupina:** [`main.@group:3`](#symbol-a4d5ab1e48018523) · **Původní název:** `statistiky_bez_natvrdo_ceskych_popisku_pruhu_2026_10_08`

**Příprava:** Čte se `lib/presentation/pages/insulin/insulin_statistics_page.dart` přes [`main.zdroj`](#symbol-e649f4e3f98d63e3).

**Požadovaný assert contract:** Text neobsahuje `'V cíli ${`, `'Pod cílem ${` ani `'Nad ${`.

**Meze:** Textová kontrola zdroje. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-8baa39fed12d4586"></a>
#### 4.10 Den nasazení senzoru je podle jazyka

**ID:** `SYMBOL-8baa39fed12d4586` · **Volání `test`:** ř. 195 · **Callback:** `195–202` · **Skupina:** [`main.@group:4`](#symbol-39d636a9d133f9a7) · **Původní název:** `den_nasazeni_senzoru_podle_jazyka_2026_10_08`

**Příprava:** Datum 3. 10. 2026 14:05; `textDneNasazeniSenzoru` pro `en`, `cs` a `sk`; čte se `lib/presentation/pages/dashboard/sensor_status_card.dart` přes [`main.zdroj`](#symbol-e649f4e3f98d63e3).

**Požadovaný assert contract:** Anglicky `3/10`, česky i slovensky `3. 10.`; text karty neobsahuje `'${d.day}. ${d.month}.'`.

**Meze:** Zkouší se jedno datum. Vazba: formát data podle jazyka; nejde o výpočet a funkce nemá CALC kartu.

<a id="symbol-39bd5107ca99a0e2"></a>
#### 4.11 Komentář o neúspěšném přihlášení k LLU je u hlášky, ne nad třídou formuláře

**ID:** `SYMBOL-39bd5107ca99a0e2` · **Volání `test`:** ř. 206 · **Callback:** `206–217` · **Skupina:** [`main.@group:5`](#symbol-f1fc5fb16d1aef74) · **Původní název:** `komentar_pa_p5_u_hlasky_ne_nad_tridou_2026_10_08`

**Příprava:** Čte se `lib/presentation/pages/cgm/sensor_libre_page.dart` přes [`main.zdroj`](#symbol-e649f4e3f98d63e3); hledá se pozice `class _LluLoginForm extends`.

**Požadovaný assert contract:** Pozice je větší než 0; 200 znaků před ní neobsahuje `přihlášení k LLU spadlo výjimkou`; komentář je až za začátkem třídy, `l10n.sensorLibreLoginFailed` je za komentářem a vzdálenost je menší než 400 znaků.

**Meze:** Textová kontrola pozic v souboru; přihlášení se nespouští. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-507e4dd35dc54225"></a>
#### `main`

**ID:** `SYMBOL-507e4dd35dc54225` · **Umístění:** `39–219` · **Role:** registrační kořen

Registrační kořen; na začátku vytvoří lokalizace `cs`, `en` a `sk` přes `lookupAppLocalizations`. Lokální `void main()` registruje 5 skupin a definuje lokální funkci [`main.zdroj`](#symbol-e649f4e3f98d63e3); volajícím je testovací framework.

<a id="symbol-e649f4e3f98d63e3"></a>
#### `main.zdroj`

**ID:** `SYMBOL-e649f4e3f98d63e3` · **Umístění:** `44` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-507e4dd35dc54225)

Lokální funkce `main`: přečte soubor relativně k pracovnímu adresáři jako text. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 4.2, 4.6, 4.9, 4.10, 4.11).

<a id="symbol-ed1a32a064811342"></a>
#### `main.@group:1`

**ID:** `SYMBOL-ed1a32a064811342` · **Volání:** ř. 46 · **Umístění:** `46–106` · **Role:** registrační kořen

Skupina `A. průvodce perem — nápověda pod prahem` registruje 3 případy (č. 4.1, 4.2, 4.3).

<a id="symbol-cb366dd7a0820125"></a>
#### `main.@group:2`

**ID:** `SYMBOL-cb366dd7a0820125` · **Volání:** ř. 108 · **Umístění:** `108–139` · **Role:** registrační kořen

Skupina `B. Deník — dávka pod jídlem` registruje 3 případy (č. 4.4, 4.5, 4.6).

<a id="symbol-a4d5ab1e48018523"></a>
#### `main.@group:3`

**ID:** `SYMBOL-a4d5ab1e48018523` · **Volání:** ř. 141 · **Umístění:** `141–192` · **Role:** registrační kořen

Skupina `C. Statistiky — pruh Čas v rozmezí` registruje 3 případy (č. 4.7, 4.8, 4.9) a definuje lokální funkci [`main.@group:3.pumpni`](#symbol-9f11d1a9f7cf4e57). Deklaruje konstantní `CGMStats` za 14 dní (mimo jiné `tirPercent` 75, `tbr1Percent` 4, `tbr2Percent` 1, `tar1Percent` 22, `tar2Percent` 5 a `belowTargetPercent` 3).

<a id="symbol-9f11d1a9f7cf4e57"></a>
#### `main.@group:3.pumpni`

**ID:** `SYMBOL-9f11d1a9f7cf4e57` · **Umístění:** `149–167` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-a4d5ab1e48018523)

Lokální funkce skupiny: postaví `MaterialApp` s daným jazykem a `Builder`, který vrátí [`tirBarStatistik`](../mobile/rucni-glykemie-a-texty.md#symbol-52bae3ecea6265a9) se statistikami skupiny, `null` a lokalizacemi z kontextu; jednou pumpne. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 4.7, 4.8).

<a id="symbol-39d636a9d133f9a7"></a>
#### `main.@group:4`

**ID:** `SYMBOL-39d636a9d133f9a7` · **Volání:** ř. 194 · **Umístění:** `194–203` · **Role:** registrační kořen

Skupina `D. karta senzoru — datum podle jazyka` registruje 1 případ (č. 4.10).

<a id="symbol-f1fc5fb16d1aef74"></a>
#### `main.@group:5`

**ID:** `SYMBOL-f1fc5fb16d1aef74` · **Volání:** ř. 205 · **Umístění:** `205–218` · **Role:** registrační kořen

Skupina `E. sirotčí komentář LLU` registruje 1 případ (č. 4.11).

## Modul 5: `u3_4_seda_v_tmavem_rezimu_2026_10_08_test.dart`

**Zdroj:** `mobile/test/presentation/u3_4_seda_v_tmavem_rezimu_2026_10_08_test.dart`

Hlavička souboru (ř. 1–17) popisuje U3-4: poslední natvrdo použitá šedá `Colors.grey.shade700` byla v tmavém tématu špatně čitelná; teď se používá `colorScheme.onSurfaceVariant`. Věty „dnes padá“ jsou historické. `main` vytvoří mapu témat [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) a [`AppTheme.light`](../mobile/tema-a-design-tokeny.md#symbol-6e2e50cc99217fa6); kontrast počítá [`_kontrast`](#symbol-e6d4cb1af6299143). Případ dialogu staví [`ExportUnusedSourcesDialog`](../mobile/report-nepouzivane-zdroje.md#symbol-6b3112ef8ad1fecc).

### Dohledatelné test cases

<a id="symbol-3df1850288fbb36b"></a>
#### 5.1 Stará šedá byla v tmavém tématu pod hranicí čitelnosti

**ID:** `SYMBOL-3df1850288fbb36b` · **Volání `test`:** ř. 41 · **Callback:** `41–49` · **Původní název:** `stara_seda_byla_v_tmavem_nectitelna_2026_10_08`

**Příprava:** [`_kontrast`](#symbol-e6d4cb1af6299143) barvy `Colors.grey.shade700` vůči `surface` a `surfaceContainerHigh` tmavého tématu.

**Požadovaný assert contract:** Kontrast vůči `surface` i `surfaceContainerHigh` je menší než 4,5.

**Meze:** Záporná kontrola jen pro tuto barvu a tmavé téma. Vazba: kontrast barev tématu; nejde o výpočet nad zdravotními daty a téma nemá CALC kartu.

<a id="symbol-76e6b9e0895b9b05"></a>
#### 5.2 Barva `onSurfaceVariant` je čitelná v tmavém i světlém tématu

**ID:** `SYMBOL-76e6b9e0895b9b05` · **Volání `test`:** ř. 52 · **Callback:** `52–64` · **Původní název:** `on_surface_variant_kontrast_${e.key}_2026_10_08`

**Příprava:** Pro každé téma z mapy `temata` (registrace ve smyčce `main`, jedna identita): [`_kontrast`](#symbol-e6d4cb1af6299143) `onSurfaceVariant` vůči `surface` a `surfaceContainerHigh`.

**Požadovaný assert contract:** Kontrast vůči `surface` i `surfaceContainerHigh` je nejméně 4,5 (důvod aserce je téma a místo).

**Meze:** Jiné kombinace barev tématu se nekontrolují. Vazba: kontrast barev tématu; nejde o výpočet nad zdravotními daty a téma nemá CALC kartu.

<a id="symbol-7766191ed3fb6860"></a>
#### 5.3 Dialog nevyužitých zdrojů má čitelné poznámky

**ID:** `SYMBOL-7766191ed3fb6860` · **Volání `testWidgets`:** ř. 66 · **Callback:** `67–108` · **Původní název:** `dialog_nevyuzitych_zdroju_citelny_${e.key}_2026_10_08`

**Příprava:** Pro každé téma (registrace ve smyčce): `MaterialApp` s tématem jako světlým i tmavým, češtinou a `ExportUnusedSourcesDialog` s jediným zdrojem `garmin` (`dont_use`, 3 dny s daty); jedna pumpa.

**Požadovaný assert contract:** U textů `exportUnusedSourcesNote` a `exportUnusedSourcesHint` je barva nastavená, není `Colors.grey.shade700` a [`_kontrast`](#symbol-e6d4cb1af6299143) vůči pozadí dialogu (`dialogTheme.backgroundColor`, jinak `surfaceContainerHigh`) je nejméně 4,5.

**Meze:** Hlídá se jen barva textů poznámky a nápovědy; volba zahrnutí nebo vynechání zdroje (pravidlo CALC karty) se nespouští. Vazba: [CALC-EXPORT-UNUSED-SOURCES-DECISION](../../medicina/export-stavy-a-volby.md#calc-export-unused-sources-decision).

<a id="symbol-de140775421a7f80"></a>
#### 5.4 V `lib` není natvrdo `Colors.grey.shade700`

**ID:** `SYMBOL-de140775421a7f80` · **Volání `test`:** ř. 111 · **Callback:** `111–126` · **Původní název:** `v_lib_neni_natvrdo_grey_shade700_2026_10_08`

**Příprava:** Rekurzivně soubory `.dart` pod `lib`, po řádcích; kód je část řádku před prvním `//`.

**Požadovaný assert contract:** Seznam nálezů s `Colors.grey.shade700` je prázdný.

**Meze:** Řez u prvního `//` vynechá i text za `//` uvnitř řetězce; blokové komentáře v prohledávaném textu zůstanou. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-7717c2faa87c29ed"></a>
#### 5.5 Místa z hlavičky mají barvu z tématu

**ID:** `SYMBOL-7717c2faa87c29ed` · **Volání `test`:** ř. 128 · **Callback:** `128–140` · **Původní název:** `tri_mista_maji_barvu_z_tematu_2026_10_08`

**Příprava:** Čtou se `export_page.dart`, `add_pen_wizard_page.dart` a `export_unused_sources_dialog.dart` pod `lib/presentation`.

**Požadovaný assert contract:** Každý soubor obsahuje `colorScheme.onSurfaceVariant` (důvod aserce je cesta).

**Meze:** Jen přítomnost zápisu v souboru, ne na konkrétních místech z hlavičky. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-e6d4cb1af6299143"></a>
#### `_kontrast`

**ID:** `SYMBOL-e6d4cb1af6299143` · **Umístění:** `27–33` · **Role:** pomocná definice

Vrátí kontrastní poměr barev podle relativní jasnosti: (světlejší + 0,05) / (tmavší + 0,05). Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 5.1, 5.2, 5.3).

<a id="symbol-102d5b2491cf148a"></a>
#### `main`

**ID:** `SYMBOL-102d5b2491cf148a` · **Umístění:** `35–141` · **Role:** registrační kořen

Registrační kořen; vytvoří mapu témat `tmavé` a `světlé`; případy 5.2 a 5.3 registruje ve smyčce pro každé téma. Lokální `void main()` registruje 5 případů na nejvyšší úrovni; volajícím je testovací framework.

## Modul 6: `u4_vykani_data_tema_2026_10_11_test.dart`

**Zdroj:** `mobile/test/presentation/u4_vykani_data_tema_2026_10_11_test.dart`

Hlavička souboru (ř. 1–38) popisuje U4: vykání v natvrdo psaných textech a drobnosti z U3 (body A až F); věty „dnes padá“ a „dřív“ jsou historické. Podle hlavičky se záměrně nemění alarmy a jejich notifikace, cesta dávky, synchronizace ani prompt AI. Sken tykání dělá [`_nalezy`](#symbol-55f5243e04a2dc73) nad seznamem `_prevedeneSoubory`, kontrast počítá [`_kontrast`](#symbol-2aaaa532890b1a2b); případy dále volají [`InsulinDoseReminderService.textPripominky`](../mobile/denni-pripominka-plan.md#symbol-6e97f98ef7bc0918), [`isfBlokPopisek`](../mobile/u4-texty-a-import.md#symbol-142444f669f0a46c), [`isfSpolehlivostPopisek`](../mobile/u4-texty-a-import.md#symbol-7620f319f6514062), [`ISFCard`](../mobile/inzulinove-statistiky-ui.md#symbol-9f663d23ec7f1685), [`textZTohoPod39`](../mobile/u4-texty-a-import.md#symbol-b61133985c8074c1), [`textDatumCasuSenzoru`](../mobile/u4-texty-a-import.md#symbol-19c686ee26f535c9) a [`textDneZdrojeDat`](../mobile/u4-texty-a-import.md#symbol-bbee05a3665402e2) a čtou soubory aplikace přes [`main.zdroj`](#symbol-a27a2eb3dd76cd10).

### Dohledatelné test cases

<a id="symbol-2c92f8bddc175bec"></a>
#### 6.1 Převedené soubory nemají tykání ani rodové tvary

**ID:** `SYMBOL-2c92f8bddc175bec` · **Volání `test`:** ř. 166 · **Callback:** `166–171` · **Zmrazený rozsah (historie):** `165–170` · **Skupina:** [`main.@group:1`](#symbol-7f48073ae6fa7dcf) · **Původní název:** `prevedene_soubory_bez_tykani_a_rodu_2026_10_11`

**Příprava:** [`_nalezy`](#symbol-55f5243e04a2dc73) pro každý soubor ze seznamu `_prevedeneSoubory`.

**Požadovaný assert contract:** Spojený seznam nálezů je prázdný (důvod aserce je výpis nálezů).

**Meze:** Sken hledá jen v jednořádkových literálech vybraná slova tykání, tvary druhé osoby, rodové tvary a „jste … l“; jiné tvary a soubory mimo seznam nedokládá. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-22086b3fbdb5f9fb"></a>
#### 6.2 Sken tykání najde staré věty (záporná kontrola)

**ID:** `SYMBOL-22086b3fbdb5f9fb` · **Volání `test`:** ř. 173 · **Callback:** `173–191` · **Zmrazený rozsah (historie):** `172–190` · **Skupina:** [`main.@group:1`](#symbol-7f48073ae6fa7dcf) · **Původní název:** `sken_umi_najit_tykani_zaporna_kontrola_2026_10_11`

**Příprava:** Dočasný soubor se 4 řádky s literály (tykání, rodový tvar, „jste vyřídil“, „máš“) a řádkem komentáře se slovem tykání; [`_nalezy`](#symbol-55f5243e04a2dc73) nad ním; soubor se nakonec smaže.

**Požadovaný assert contract:** Nálezů je přesně 4 (řádek komentáře se nezapočítá).

**Meze:** Záporná kontrola jen pro tyto věty; komentář za kódem na témže řádku se nezkouší. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-db0c4ad38475fc32"></a>
#### 6.3 Vybrané věty v aplikaci vykají

**ID:** `SYMBOL-db0c4ad38475fc32` · **Volání `test`:** ř. 193 · **Callback:** `193–205` · **Zmrazený rozsah (historie):** `192–204` · **Skupina:** [`main.@group:1`](#symbol-7f48073ae6fa7dcf) · **Původní název:** `vybrane_vety_vykaji_2026_10_11`

**Příprava:** Přes [`main.zdroj`](#symbol-a27a2eb3dd76cd10) se čtou `reconsent_page.dart`, `garmin_setup_page.dart` a `iob_nabeh_karta.dart` pod `lib/presentation/pages`.

**Požadovaný assert contract:** Souhlasy obsahují `na který jste kdysi kývli` a `Hotovo — vše jste vyřídili.`; Garmin `Otevřete nastavení Health Connectu`; karta náběhu IOB `Hodnoty jste si nastavili sami`.

**Meze:** Textová kontrola vybraných vět. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-fa1434f0be8c957b"></a>
#### 6.4 Připomínka dávky vyká česky a slovensky, angličtina zůstává

**ID:** `SYMBOL-fa1434f0be8c957b` · **Volání `test`:** ř. 209 · **Callback:** `209–232` · **Zmrazený rozsah (historie):** `208–231` · **Skupina:** [`main.@group:2`](#symbol-da882c77c0608623) · **Původní název:** `pripominka_vyka_cs_sk_en_beze_zmeny_2026_10_11`

**Příprava:** `InsulinDoseReminderService.textPripominky` s 10 U a typem `long`, výchozí jazyk, `sk` a `en`.

**Požadovaný assert contract:** Česky nadpis `💉 Připomínka: 10 U pomalého inzulinu` a tělo přesně „Pokud jste si dnešní dávku už píchli, nic dalšího nepíchejte — jen ji zapište nebo naskenujte pero. Pokud ne, je čas.“; slovensky tělo začíná `Ak ste si dnešnú dávku už pichli`; anglicky obsahuje `do not inject anything more`.

**Meze:** Jen dávka 10 U a typ `long`; slovenské a anglické tělo se kontroluje jen částečně. Vazba: [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md#obsah).

<a id="symbol-68c130f69579ef43"></a>
#### 6.5 Nová verze obsahu připomínky má přenasadit budíky

**ID:** `SYMBOL-68c130f69579ef43` · **Volání `test`:** ř. 234 · **Callback:** `234–238` · **Zmrazený rozsah (historie):** `233–237` · **Skupina:** [`main.@group:2`](#symbol-da882c77c0608623) · **Původní název:** `nova_verze_obsahu_prenasadi_budiky_2026_10_11`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `InsulinDoseReminderService.specVersion` je `u4-vykani-1`.

**Meze:** Že se naplánované budíky přenasadí, je jen komentář autora (ř. 235–236) a název; přenasazení se nespouští. Vazba: [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md#obsah).

<a id="symbol-06b0376656bef95e"></a>
#### 6.6 Popisky bloků a spolehlivosti karty ISF jsou z lokalizací s diakritikou

**ID:** `SYMBOL-06b0376656bef95e` · **Volání `test`:** ř. 242 · **Callback:** `242–254` · **Zmrazený rozsah (historie):** `241–253` · **Skupina:** [`main.@group:3`](#symbol-abb034f9a17ee40e) · **Původní název:** `popisky_bloku_a_spolehlivosti_z_arb_2026_10_11`

**Příprava:** `isfBlokPopisek` a `isfSpolehlivostPopisek` pro `cs`, `en` a `sk`.

**Požadovaný assert contract:** Bloky: `rano` česky `Ráno (6–12 h)`, `vecer` `Večer (18–24 h)`, `odpoledne` anglicky `Afternoon (12–18 h)` a slovensky `Popoludnie (12–18 h)`, neznámý `svitani` dá `svitani` (DK11). Spolehlivost: `low` česky `nízká`, `medium` `střední`, `high` anglicky `high`, `null` prázdný text. `isfCardDisclaimer` česky obsahuje `Konzultujte s lékařem`.

**Meze:** Jen vybrané kombinace bloků a jazyků. Vazba: popisky bloků a spolehlivosti ISF; hodnota ISF se jen zobrazuje, nepočítá se a funkce nemají CALC kartu.

<a id="symbol-0d3004df2ca50fa0"></a>
#### 6.7 Kód stránky statistik nemá staré texty bez diakritiky

**ID:** `SYMBOL-0d3004df2ca50fa0` · **Volání `test`:** ř. 256 · **Callback:** `256–274` · **Zmrazený rozsah (historie):** `255–273` · **Skupina:** [`main.@group:3`](#symbol-abb034f9a17ee40e) · **Původní název:** `zdrojak_bez_textu_bez_diakritiky_2026_10_11`

**Příprava:** Čte se `lib/presentation/pages/insulin/insulin_statistics_page.dart` přes [`main.zdroj`](#symbol-a27a2eb3dd76cd10); filtr `where` vynechá řádky, které po odsazení začínají `//`.

**Požadovaný assert contract:** Text neobsahuje `Rano (6-12h)`, `Vecer (18-24h)`, `Orientacni`, `malo dat`, `'vysoka'`, `'stredni'`, `'nizka'` ani `glykem po` (důvod aserce je hledaný text).

**Meze:** Komentář ř. 257 uvádí „jen kód“; filtr ale vynechá jen celé řádky začínající `//`, takže blokové komentáře a komentáře za kódem na témže řádku v prohledávaném textu zůstanou. Platí kód (FIND-D3-2031). Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-9be462e4dbf6ade3"></a>
#### 6.8 Karta ISF česky s diakritikou a beze změny hodnoty

**ID:** `SYMBOL-9be462e4dbf6ade3` · **Volání `testWidgets`:** ř. 300 · **Callback:** `300–310` · **Zmrazený rozsah (historie):** `299–309` · **Skupina:** [`main.@group:3`](#symbol-abb034f9a17ee40e) · **Původní název:** `karta_cesky_s_diakritikou_2026_10_11`

**Příprava:** [`main.@group:3.karta`](#symbol-8e37af590ecb7d50) s jazykem `cs`.

**Požadovaný assert contract:** Texty `Ráno (6–12 h)` a `vysoká` jsou jednou, `— (málo dat)` 3× (bloky bez dat), `isfCardDisclaimer` a `isfCardSubtitle` jednou a hodnota `2,50 mmol/L/U` jednou.

**Meze:** Hodnota ISF se jen zobrazuje; že bloky bez dat nemají nulu, dokládá jen text „málo dat“ (DK11). Vazba: popisky bloků a spolehlivosti ISF; hodnota ISF se jen zobrazuje, nepočítá se a funkce nemají CALC kartu.

<a id="symbol-c36ae6292465d17a"></a>
#### 6.9 Karta ISF anglicky

**ID:** `SYMBOL-c36ae6292465d17a` · **Volání `testWidgets`:** ř. 312 · **Callback:** `312–319` · **Zmrazený rozsah (historie):** `311–318` · **Skupina:** [`main.@group:3`](#symbol-abb034f9a17ee40e) · **Původní název:** `karta_anglicky_2026_10_11`

**Příprava:** [`main.@group:3.karta`](#symbol-8e37af590ecb7d50) s jazykem `en`.

**Požadovaný assert contract:** Texty `Morning (6–12 h)` a `high` jsou jednou, `— (not enough data)` 3×; žádný text neobsahuje `Rano` ani `Ráno`.

**Meze:** Hodnota ISF se v angličtině nekontroluje. Vazba: popisky bloků a spolehlivosti ISF; hodnota ISF se jen zobrazuje, nepočítá se a funkce nemají CALC kartu.

<a id="symbol-25b38d5d980b84e9"></a>
#### 6.10 Údaj „z toho pod 3,9“ je podle jazyka a číslo se nemění

**ID:** `SYMBOL-25b38d5d980b84e9` · **Volání `test`:** ř. 330 · **Callback:** `330–336` · **Zmrazený rozsah (historie):** `329–335` · **Skupina:** [`main.@group:4`](#symbol-7a5217080c8c2cd6) · **Původní název:** `pod_3_9_podle_jazyka_cislo_beze_zmeny_2026_10_11`

**Příprava:** `textZTohoPod39` se statistikami skupiny pro `cs`, `en` a bez jazyka.

**Požadovaný assert contract:** Česky i bez jazyka `z toho pod 3,9: 4,0 %`, anglicky `of which below 3.9: 4.0 %`; `statsTirCardTitle` anglicky `Time in range` a česky `Čas v rozmezí`.

**Meze:** Číslo pochází z pevného `CGMStats` (`tbr1Percent` 4); nic se nepřepočítává. Vazba: formát podílu pod 3,9 mmol/l z pevného `CGMStats`; nic se nepřepočítává a funkce nemá CALC kartu.

<a id="symbol-664f61be93f37bac"></a>
#### 6.11 Nadpis karty času v rozmezí není natvrdo

**ID:** `SYMBOL-664f61be93f37bac` · **Volání `test`:** ř. 338 · **Callback:** `338–343` · **Zmrazený rozsah (historie):** `337–342` · **Skupina:** [`main.@group:4`](#symbol-7a5217080c8c2cd6) · **Původní název:** `nadpis_neni_natvrdo_2026_10_11`

**Příprava:** Čte se `lib/presentation/pages/insulin/insulin_statistics_page.dart` přes [`main.zdroj`](#symbol-a27a2eb3dd76cd10).

**Požadovaný assert contract:** Text neobsahuje `Text('Čas v rozmezí'` ani `'z toho pod 3,9:` a obsahuje `.statsTirCardTitle`.

**Meze:** Textová kontrola zdroje. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-fefb2748716661e5"></a>
#### 6.12 Datum a čas senzoru a Dexcomu jsou podle jazyka

**ID:** `SYMBOL-fefb2748716661e5` · **Volání `test`:** ř. 349 · **Callback:** `349–353` · **Zmrazený rozsah (historie):** `348–352` · **Skupina:** [`main.@group:5`](#symbol-039396154bdf40ef) · **Původní název:** `karta_senzoru_a_dexcom_datum_cas_2026_10_11`

**Příprava:** `textDatumCasuSenzoru` s datem skupiny pro `cs`, `sk` a `en`.

**Požadovaný assert contract:** Česky i slovensky `6. 9. 2026 08:05`, anglicky `6/9/2026 08:05`.

**Meze:** Zkouší se jedno datum. Vazba: formát data podle jazyka; nejde o výpočet.

<a id="symbol-7295dbfab6495e9b"></a>
#### 6.13 Den ve zdrojích dat je podle jazyka a chybějící čas dá pomlčku

**ID:** `SYMBOL-7295dbfab6495e9b` · **Volání `test`:** ř. 355 · **Callback:** `355–360` · **Zmrazený rozsah (historie):** `354–359` · **Skupina:** [`main.@group:5`](#symbol-039396154bdf40ef) · **Původní název:** `zdroje_dat_den_2026_10_11`

**Příprava:** `textDneZdrojeDat` s datem skupiny pro `cs` a `en` a s `null`.

**Požadovaný assert contract:** Česky `6. 9.`, anglicky `6/9`; pro `null` vrátí `—` (DK11).

**Meze:** Chybějící čas se zkouší jen v angličtině. Vazba: formát data podle jazyka; nejde o výpočet.

<a id="symbol-fa4a97d835169655"></a>
#### 6.14 Zdrojáky nemají natvrdo český formát data

**ID:** `SYMBOL-fa4a97d835169655` · **Volání `test`:** ř. 362 · **Callback:** `362–378` · **Zmrazený rozsah (historie):** `361–377` · **Skupina:** [`main.@group:5`](#symbol-039396154bdf40ef) · **Původní název:** `zdrojaky_bez_natvrdo_ceskeho_data_2026_10_11`

**Příprava:** Přes [`main.zdroj`](#symbol-a27a2eb3dd76cd10) se čtou `sensor_session_card.dart`, `sensor_dexcom_page.dart` a `health_hub_page.dart` pod `lib/presentation/pages`.

**Požadovaný assert contract:** Karta relace neobsahuje `'${d.day}. ${d.month}. ${d.year}`, stránka Dexcomu `'${local.day}.${local.month}.${local.year}` a centrum zdraví `return DateFormat('d. M.')`.

**Meze:** Textová kontrola zdroje. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-3a844398d89dcf46"></a>
#### 6.15 Tlumený text tématu je odlišný od plného a čitelný

**ID:** `SYMBOL-3a844398d89dcf46` · **Volání `test`:** ř. 386 · **Callback:** `386–413` · **Zmrazený rozsah (historie):** `385–404` · **Skupina:** [`main.@group:6`](#symbol-0399cd8b07c838ea) · **Původní název:** `on_surface_variant_tlumeny_a_citelny_${e.key}_2026_10_11`

**Příprava:** Pro tmavé a světlé téma (registrace ve smyčce skupiny, jedna identita): barvy `colorScheme`; [`_kontrast`](#symbol-2aaaa532890b1a2b).

**Požadovaný assert contract:** `onSurfaceVariant` se liší od `onSurface`; kontrast `onSurfaceVariant` vůči `surface` je menší než kontrast `onSurface` vůči `surface` a nejméně 4,5; vůči `surfaceContainerHigh` také nejméně 4,5. Tmavé téma má `onSurface` `0xFFF4EEE6` a `surface` `0xFF1E1810`; světlé `onSurface` `0xFF1E1810` a `surface` `0xFFFFFFFF`.

**Meze:** Komentář ř. 403–405 popisuje vědomou změnu světlého tématu; „ostatní barvy beze změny“ dokládají jen `onSurface` a `surface`. Vazba: kontrast barev tématu; nejde o výpočet nad zdravotními daty.

### Vlastní pomocné definice a registrace

<a id="symbol-55f5243e04a2dc73"></a>
#### `_nalezy`

**ID:** `SYMBOL-55f5243e04a2dc73` · **Umístění:** `127–148` · **Zmrazený rozsah (historie):** `126–147` · **Role:** pomocná definice

Vrátí nálezy tykání a rodu v souboru: přečte řádky, vynechá řádky, které po odsazení začínají `//`, a v literálech nalezených regulárním výrazem `_literal` (jednořádkový literál v apostrofech nebo uvozovkách) hledá slova ze seznamů `_tykaniCs` a `_tykaniSk`, tvary druhé osoby (bez výjimek `_vyjimky2os`), rodové tvary a „jste … l“; nález zapíše jako cestu, řádek a seznam shod. Doc komentář regulárního výrazu na ř. 124 i hlavička souboru (bod A) uvádějí sken literálů mimo komentáře; kód ale vynechá jen celé řádky komentáře, takže literál v komentáři za kódem nebo v blokovém komentáři se prohledá. Platí kód (FIND-D3-2030). Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 6.1, 6.2).

<a id="symbol-2aaaa532890b1a2b"></a>
#### `_kontrast`

**ID:** `SYMBOL-2aaaa532890b1a2b` · **Umístění:** `150–156` · **Zmrazený rozsah (historie):** `149–155` · **Role:** pomocná definice

Vrátí kontrastní poměr barev podle relativní jasnosti: (světlejší + 0,05) / (tmavší + 0,05). Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 6.15).

<a id="symbol-b99066e93cc1fae7"></a>
#### `main`

**ID:** `SYMBOL-b99066e93cc1fae7` · **Umístění:** `158–416` · **Zmrazený rozsah (historie):** `157–407` · **Role:** registrační kořen

Registrační kořen; na začátku vytvoří lokalizace `cs`, `en` a `sk`. Lokální `void main()` registruje 6 skupin a definuje lokální funkci [`main.zdroj`](#symbol-a27a2eb3dd76cd10); volajícím je testovací framework.

<a id="symbol-a27a2eb3dd76cd10"></a>
#### `main.zdroj`

**ID:** `SYMBOL-a27a2eb3dd76cd10` · **Umístění:** `163` · **Zmrazený rozsah (historie):** `162` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-b99066e93cc1fae7)

Lokální funkce `main`: přečte soubor relativně k pracovnímu adresáři jako text. Podle výskytu jména ve zdroji ho používají 4 z 15 případů modulu (č. 6.3, 6.7, 6.11, 6.14).

<a id="symbol-7f48073ae6fa7dcf"></a>
#### `main.@group:1`

**ID:** `SYMBOL-7f48073ae6fa7dcf` · **Volání:** ř. 165 · **Umístění:** `165–206` · **Zmrazený rozsah (historie):** `164–205` · **Role:** registrační kořen

Skupina `A. natvrdo psané texty vykají` registruje 3 případy (č. 6.1, 6.2, 6.3).

<a id="symbol-da882c77c0608623"></a>
#### `main.@group:2`

**ID:** `SYMBOL-da882c77c0608623` · **Volání:** ř. 208 · **Umístění:** `208–239` · **Zmrazený rozsah (historie):** `207–238` · **Role:** registrační kořen

Skupina `B. připomínka dávky` registruje 2 případy (č. 6.4, 6.5).

<a id="symbol-abb034f9a17ee40e"></a>
#### `main.@group:3`

**ID:** `SYMBOL-abb034f9a17ee40e` · **Volání:** ř. 241 · **Umístění:** `241–320` · **Zmrazený rozsah (historie):** `240–319` · **Role:** registrační kořen

Skupina `C. karta ISF ve Statistikách` registruje 4 případy (č. 6.6, 6.7, 6.8, 6.9) a definuje lokální funkci [`main.@group:3.karta`](#symbol-8e37af590ecb7d50).

<a id="symbol-8e37af590ecb7d50"></a>
#### `main.@group:3.karta`

**ID:** `SYMBOL-8e37af590ecb7d50` · **Umístění:** `276–298` · **Zmrazený rozsah (historie):** `275–297` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-abb034f9a17ee40e)

Lokální funkce skupiny: postaví `MaterialApp` s daným jazykem a v posuvném kontejneru [`ISFCard`](../mobile/inzulinove-statistiky-ui.md#symbol-9f663d23ec7f1685) s jediným odhadem (blok `rano`, `isf_value` 2,5, spolehlivost `high`); jednou pumpne. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 6.8, 6.9).

<a id="symbol-7a5217080c8c2cd6"></a>
#### `main.@group:4`

**ID:** `SYMBOL-7a5217080c8c2cd6` · **Volání:** ř. 322 · **Umístění:** `322–344` · **Zmrazený rozsah (historie):** `321–343` · **Role:** registrační kořen

Skupina `D. Statistiky — čas v rozmezí` registruje 2 případy (č. 6.10, 6.11). Deklaruje konstantní `CGMStats` za 14 dní (mimo jiné `tirPercent` 83 a `tbr1Percent` 4).

<a id="symbol-039396154bdf40ef"></a>
#### `main.@group:5`

**ID:** `SYMBOL-039396154bdf40ef` · **Volání:** ř. 346 · **Umístění:** `346–379` · **Zmrazený rozsah (historie):** `345–378` · **Role:** registrační kořen

Skupina `E. datum podle jazyka` registruje 3 případy (č. 6.12, 6.13, 6.14). Deklaruje datum 6. 9. 2026 8:05.

<a id="symbol-0399cd8b07c838ea"></a>
#### `main.@group:6`

**ID:** `SYMBOL-0399cd8b07c838ea` · **Volání:** ř. 381 · **Umístění:** `381–415` · **Zmrazený rozsah (historie):** `380–406` · **Role:** registrační kořen

Skupina `F. tmavé téma — tlumený text` registruje 1 případ (č. 6.15). Případ registruje ve smyčce pro tmavé a světlé téma.

## Modul 7: `u5_asistent_ui_2026_10_12_test.dart`

**Zdroj:** `mobile/test/presentation/u5_asistent_ui_2026_10_12_test.dart`

Doc komentář knihovny (ř. 1–22 před `library;`) popisuje U5-7: UI AI asistenta katalogu s přihlášením přes ChatGPT a modelovou situaci (dotaz „Snickers“, návrh 1 položky, náhled importu se štítkem AI, „Zrušit“ zpět do konverzace); věty o tom, co „dnes padá“, jsou historické. Případy staví [`ChatGptLogo`](../mobile/chatgpt-ui.md#symbol-e9793cbbdcf57b00), [`ChatGptSekce`](../mobile/chatgpt-ui.md#symbol-a16537fda66e3522), [`AsistentPage`](../mobile/asistent-obrazovka.md#symbol-8be2b16369c0f329) a [`MealsCatalogPage`](../mobile/katalog-obrazovka.md#symbol-0a9a38bf27313489) nad atrapami [`_FakeSiwc`](#symbol-14c32e4535e901f0) a [`_FakeAsistent`](#symbol-5248f9fcfd441ef6) a volají [`chatGptLogoPath`](../mobile/chatgpt-ui.md#symbol-a84b09d874ec2819), [`textSiwcDuvodu`](../mobile/chatgpt-ui.md#symbol-d11e0957d4b28502), [`textAsistentDuvodu`](../mobile/asistent-obrazovka.md#symbol-3d8d83e56ff97c3d), [`textDoby`](../mobile/asistent-obrazovka.md#symbol-51f30a84cf7bb98e) a [`ukazatUvitaniJednou`](../mobile/chatgpt-ui.md#symbol-a6e3e53474119476). Syntetický e-mail přihlášeného uživatele (konstanta `_prihlasen`) se na stránce neopisuje.

### Dohledatelné test cases

<a id="symbol-8f76c6e1b231637b"></a>
#### 7.1 Cesta loga ChatGPT leží v rámečku 21 × 21

**ID:** `SYMBOL-8f76c6e1b231637b` · **Volání `test`:** ř. 241 · **Callback:** `241–251` · **Skupina:** [`main.@group:1`](#symbol-45094d65a6b1082f) · **Původní název:** `logo_cesta_v_ramci_viewboxu_21x21_2026_10_12`

**Příprava:** `chatGptLogoPath()` a jeho `getBounds()`.

**Požadovaný assert contract:** `kChatGptLogoViewBox` je 21; levý a horní okraj nejméně 0, pravý a dolní nejvýš 21; šířka 17,48 ± 0,2 a výška 17,33 ± 0,2.

**Meze:** Komentář o oficiálním glyfu (ř. 248) je tvrzení autora; tvar cesty se neporovnává. Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

<a id="symbol-ebc3710ffe925f07"></a>
#### 7.2 Logo se vykreslí

**ID:** `SYMBOL-ebc3710ffe925f07` · **Volání `testWidgets`:** ř. 253 · **Callback:** `253–271` · **Skupina:** [`main.@group:1`](#symbol-45094d65a6b1082f) · **Původní název:** `logo_se_vykresli_2026_10_12`

**Příprava:** [`_wrap`](#symbol-2db8048f7f6bd6b0) se `Scaffold` a bílým `ChatGptLogo` uprostřed.

**Požadovaný assert contract:** Velikost loga je 21 × 21, uvnitř je jeden `CustomPaint` a nevznikla výjimka.

**Meze:** Obsah kresby se nekontroluje. Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

<a id="symbol-6b4a843132f329d9"></a>
#### 7.3 Každý důvod přihlášení má vlastní neprázdnou větu

**ID:** `SYMBOL-6b4a843132f329d9` · **Volání `test`:** ř. 277 · **Callback:** `277–288` · **Skupina:** [`main.@group:2`](#symbol-2930cb47ffbd88c3) · **Původní název:** `kazdy_siwc_duvod_ma_text_${loc}_2026_10_12`

**Příprava:** Pro jazyk ze smyčky skupiny (`cs`, `en`, `sk`; jedna identita): `textSiwcDuvodu` pro hodnoty `SiwcDuvod.values`.

**Požadovaný assert contract:** Každý text je po ořezu neprázdný a různých textů je tolik jako důvodů (důvod aserce jmenuje jazyk a důvod).

**Meze:** Obsah vět se nekontroluje. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-bc3e0c25836def82"></a>
#### 7.4 Každý důvod chyby asistenta má vlastní neprázdnou větu

**ID:** `SYMBOL-bc3e0c25836def82` · **Volání `test`:** ř. 290 · **Callback:** `290–301` · **Skupina:** [`main.@group:2`](#symbol-2930cb47ffbd88c3) · **Původní název:** `kazdy_asistent_duvod_ma_text_${loc}_2026_10_12`

**Příprava:** Pro jazyk ze smyčky skupiny: `textAsistentDuvodu` pro hodnoty `AsistentDuvod.values`.

**Požadovaný assert contract:** Každý text je po ořezu neprázdný a různých textů je tolik jako důvodů.

**Meze:** Obsah vět se nekontroluje. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-5e56ba5c2ff17899"></a>
#### 7.5 Text tlačítka „Continue with ChatGPT“ se nepřekládá

**ID:** `SYMBOL-5e56ba5c2ff17899` · **Volání `test`:** ř. 304 · **Callback:** `304–312` · **Skupina:** [`main.@group:2`](#symbol-2930cb47ffbd88c3) · **Původní název:** `tlacitko_continue_with_chatgpt_neprelozene_2026_10_12`

**Příprava:** Lokalizace `cs`, `en` a `sk`.

**Požadovaný assert contract:** `u5ContinueWithChatgpt` je ve všech jazycích přesně `Continue with ChatGPT`.

**Meze:** Pravidla OpenAI jsou jen v textu důvodu aserce. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-44d5c27804c066d6"></a>
#### 7.6 Doba do dalšího dotazu se píše v hodinách a minutách

**ID:** `SYMBOL-44d5c27804c066d6` · **Volání `test`:** ř. 314 · **Callback:** `314–319` · **Skupina:** [`main.@group:2`](#symbol-2930cb47ffbd88c3) · **Původní název:** `doba_do_dalsiho_dotazu_2026_10_12`

**Příprava:** `textDoby` s českými lokalizacemi z [`_cs`](#symbol-396b671bdc9b0c03) pro 2 h 5 min, 61 s a nulu.

**Požadovaný assert contract:** Výsledky jsou `2 h 5 min`, `2 min` a `1 min`.

**Meze:** Jiné doby se nezkoušejí. Vazba: [CALC-AI-WAIT-DISPLAY](../../technika/asistent-obrazovka.md).

<a id="symbol-bbd62039fd79d1c3"></a>
#### 7.7 Nepřihlášený uživatel vidí tlačítko s logem a vysvětlení

**ID:** `SYMBOL-bbd62039fd79d1c3` · **Volání `testWidgets`:** ř. 324 · **Callback:** `325–345` · **Skupina:** [`main.@group:3`](#symbol-745c5b8d2b7cde8b) · **Původní název:** `neprihlasen_tlacitko_logo_vysvetleni_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) ve výchozím stavu; [`_wrap`](#symbol-2db8048f7f6bd6b0) se `ChatGptSekce` v `ListView`; [`_pumpPar`](#symbol-46547e36f2bc3ea6).

**Požadovaný assert contract:** Tlačítko `u5_continue_with_chatgpt` je jednou s textem `Continue with ChatGPT` a s `ChatGptLogo` uvnitř; vysvětlení `u5SettingsExplain` z [`_cs`](#symbol-396b671bdc9b0c03) je jednou; tlačítko `u5_odhlasit` není.

**Meze:** Klepnutí se nezkouší. Vazba: sekce přihlášení ChatGPT v Nastavení; nejde o výpočet.

<a id="symbol-382728cf5611bd8f"></a>
#### 7.8 Přihlášený uživatel vidí e-mail a plán a může se odhlásit

**ID:** `SYMBOL-382728cf5611bd8f` · **Volání `testWidgets`:** ř. 347 · **Callback:** `347–365` · **Skupina:** [`main.@group:3`](#symbol-745c5b8d2b7cde8b) · **Původní název:** `prihlasen_email_plan_odhlasit_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) se stavem `_prihlasen` (asistent povolen, syntetický e-mail, plán `plus`); [`_wrap`](#symbol-2db8048f7f6bd6b0) se `ChatGptSekce`; [`_pumpPar`](#symbol-46547e36f2bc3ea6).

**Požadovaný assert contract:** Texty `u5SignedInAs` s e-mailem, `u5PlanLabel('plus')` a `u5UsingChatgptPlan` jsou jednou a přihlašovací tlačítko není; po klepnutí na `u5_odhlasit` je `odhlasenoKrat` 1, přihlašovací tlačítko je zpět a `u5SignOutDone` jednou.

**Meze:** Odvolání u poskytovatele dodává atrapa; síť se nevolá. Vazba: sekce přihlášení ChatGPT v Nastavení; nejde o výpočet.

<a id="symbol-1e0a17c2b65c40ff"></a>
#### 7.9 Přihlášený bez oprávnění k asistentovi vidí, proč nejde použít

**ID:** `SYMBOL-1e0a17c2b65c40ff` · **Volání `testWidgets`:** ř. 367 · **Callback:** `368–378` · **Skupina:** [`main.@group:3`](#symbol-745c5b8d2b7cde8b) · **Původní název:** `prihlasen_bez_opravneni_rekne_proc_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) se stavem přihlášen a `asistentPovolen: false`; [`_wrap`](#symbol-2db8048f7f6bd6b0) se `ChatGptSekce`; [`_pumpPar`](#symbol-46547e36f2bc3ea6).

**Požadovaný assert contract:** Prvek `u5_chybi_opravneni` je jednou a přihlašovací tlačítko je jednou.

**Meze:** Text vysvětlení se nekontroluje. Vazba: sekce přihlášení ChatGPT v Nastavení; nejde o výpočet.

<a id="symbol-340014e5205bb40e"></a>
#### 7.10 Zrušené přihlašování ukáže důvod

**ID:** `SYMBOL-340014e5205bb40e` · **Volání `testWidgets`:** ř. 380 · **Callback:** `380–399` · **Skupina:** [`main.@group:3`](#symbol-745c5b8d2b7cde8b) · **Původní název:** `prihlasovani_zrusit_ukaze_duvod_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) ve výchozím stavu; [`_wrap`](#symbol-2db8048f7f6bd6b0) se `ChatGptSekce`; klepnutí na přihlášení a pak na `u5_prihlaseni_zrusit`; [`_pumpPar`](#symbol-46547e36f2bc3ea6).

**Požadovaný assert contract:** Během přihlašování je `u5SignInWaiting` jednou; po zrušení je `zrusenoKrat` 1, `u5SiwcZrusenoVAplikaci` jednou (DK11) a přihlašovací tlačítko zpět.

**Meze:** Přihlášení přes prohlížeč se nespouští; čekající přihlášení i jeho zrušení obstarává atrapa. Vazba: sekce přihlášení ChatGPT v Nastavení; nejde o výpočet.

<a id="symbol-b0c2c6c73db9b16a"></a>
#### 7.11 Po přihlášení se ukáže uvítání

**ID:** `SYMBOL-b0c2c6c73db9b16a` · **Volání `testWidgets`:** ř. 401 · **Callback:** `401–438` · **Skupina:** [`main.@group:3`](#symbol-745c5b8d2b7cde8b) · **Původní název:** `po_prihlaseni_uvitani_jednou_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) s nastavením `uvitaniZobrazeno: false`; [`_wrap`](#symbol-2db8048f7f6bd6b0) se `ChatGptSekce` a funkcí `otevritOdkaz`, která vrátí `true`; klepnutí na přihlášení; čekající přihlášení se dokončí profilem `SiwcProfil` (syntetický e-mail, testovací tokeny, scope `SiwcKonstanty.scopeDirect`).

**Požadovaný assert contract:** Okno `u5_uvitani` je jednou; po `u5_uvitani_ok` zmizí, `nastaveni.uvitaniZobrazeno` je `true` a `u5_odhlasit` je jednou.

**Meze:** Že se uvítání znovu neukáže, tento případ nezkouší (hlídá to případ 7.12). Vazba: sekce přihlášení ChatGPT v Nastavení; nejde o výpočet.

<a id="symbol-26495a52302bb05b"></a>
#### 7.12 Uvítací okno se ukáže jen jednou

**ID:** `SYMBOL-26495a52302bb05b` · **Volání `testWidgets`:** ř. 443 · **Callback:** `443–491` · **Skupina:** [`main.@group:4`](#symbol-51dc96dacd4bdd40) · **Původní název:** `uvitani_jen_jednou_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) s nastavením `uvitaniZobrazeno: false`; [`_wrap`](#symbol-2db8048f7f6bd6b0) s tlačítkem `spoustec` v `Builder`, které zapíše výsledek `ukazatUvitaniJednou` s funkcí `otevrit` zapisující adresy.

**Požadovaný assert contract:** Po prvním klepnutí je okno `u5_uvitani`; `u5_uvitani_vyuziti` otevře jedinou adresu `AsistentKonstanty.spravovatVyuzitiUrl`; po `u5_uvitani_ok` je `ulozenoUvitani` 1; po druhém klepnutí se okno neukáže a výsledky volání jsou `[true, false]`.

**Meze:** Otevření adresy dělá funkce případu; prohlížeč se nespouští. Vazba: sekce přihlášení ChatGPT v Nastavení; nejde o výpočet.

<a id="symbol-01e714d4dc80e9d4"></a>
#### 7.13 Nepřihlášenému asistent vysvětlí důvod a vede do nastavení

**ID:** `SYMBOL-01e714d4dc80e9d4` · **Volání `testWidgets`:** ř. 496 · **Callback:** `497–527` · **Skupina:** [`main.@group:5`](#symbol-7f3578a336c7f14a) · **Původní název:** `neprihlasen_vysvetli_a_vede_do_nastaveni_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) nepřihlášený s důvodem `relaceVyprsela`; [`_FakeAsistent`](#symbol-5248f9fcfd441ef6) s odpovědí z [`_navrh`](#symbol-667473126096c51a) (položka `X`); [`_wrap`](#symbol-2db8048f7f6bd6b0) s `AsistentPage` a `otevritPrihlaseni`, které zvýší počítadlo a nastaví stav přihlášen.

**Požadovaný assert contract:** Prvek `u5_asistent_neprihlasen`, texty `u5AssistantNeedsSignIn` a `u5SiwcRelaceVyprsela` jsou jednou; po klepnutí na `u5_asistent_do_nastaveni` je počítadlo 1 a konverzace `u5_asistent_konverzace` jednou.

**Meze:** Skutečné Nastavení se neotevírá; přihlášení nahrazuje funkce případu. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-1464791734d6c159"></a>
#### 7.14 Odeslaný dotaz s návrhem otevře náhled a další dotaz nese historii

**ID:** `SYMBOL-1464791734d6c159` · **Volání `testWidgets`:** ř. 529 · **Callback:** `529–575` · **Skupina:** [`main.@group:5`](#symbol-7f3578a336c7f14a) · **Původní název:** `odeslat_navrh_otevre_nahled_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) se stavem `_prihlasen`; [`_FakeAsistent`](#symbol-5248f9fcfd441ef6), který zavolá `priTextu` s textem `Hledám…` a vrátí [`_navrh`](#symbol-667473126096c51a) `Snickers`; `otevritNahled` zapisuje návrhy; [`_wrap`](#symbol-2db8048f7f6bd6b0) s `AsistentPage`.

**Požadovaný assert contract:** Po zadání `Snickers` a odeslání jsou dotazy `['Snickers']`, je 1 náhled a jeho jediná položka má `name` `Snickers`; texty `u5ReviewItems(1)` a `Tady je návrh.` jsou jednou; po druhém dotazu `a rohlík` má poslední historie 2 tahy a první z nich je od uživatele s textem `Snickers`.

**Meze:** Náhled je jen zapsaný návrh (funkce případu); stránka importu se neotevírá. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-7cd4ba6eb37ed3ce"></a>
#### 7.15 Tlačítko Zastavit zruší dotaz

**ID:** `SYMBOL-7cd4ba6eb37ed3ce` · **Volání `testWidgets`:** ř. 577 · **Callback:** `577–604` · **Skupina:** [`main.@group:5`](#symbol-7f3578a336c7f14a) · **Původní název:** `zastavit_zrusi_dotaz_2026_10_12`

**Příprava:** [`_FakeSiwc`](#symbol-14c32e4535e901f0) se stavem `_prihlasen`; [`_FakeAsistent`](#symbol-5248f9fcfd441ef6), který zavolá `priTextu`, počká na zrušení a vyhodí `AsistentChyba` s důvodem `zruseno`; [`_wrap`](#symbol-2db8048f7f6bd6b0) s `AsistentPage`; dotaz `Snickers`.

**Požadovaný assert contract:** Během dotazu jsou `u5_asistent_zastavit`, `u5_asistent_ziva` a text `Hledám…` jednou; po klepnutí na zastavit tlačítko zmizí, `u5_asistent_odeslat` je zpět a `u5ErrZruseno` z [`_cs`](#symbol-396b671bdc9b0c03) jednou.

**Meze:** Zrušení u poskytovatele se nezkouší. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-2a97eec942e79cc3"></a>
#### 7.16 Vyčerpaný limit ukáže zbývající dotazy a dobu do dalšího a nedovolí odeslat

**ID:** `SYMBOL-2a97eec942e79cc3` · **Volání `testWidgets`:** ř. 606 · **Callback:** `606–629` · **Skupina:** [`main.@group:5`](#symbol-7f3578a336c7f14a) · **Původní název:** `limit_zbyva_a_cas_do_dalsiho_2026_10_12`

**Příprava:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6) s odpovědí z [`_navrh`](#symbol-667473126096c51a), `zbyva` 0 a `cas` 2 h 5 min; [`_FakeSiwc`](#symbol-14c32e4535e901f0) se stavem `_prihlasen`; [`_wrap`](#symbol-2db8048f7f6bd6b0) s `AsistentPage`.

**Požadovaný assert contract:** Text `u5_asistent_limit` obsahuje `u5RemainingQueries(0, AsistentKonstanty.maxDotazu)` a `u5NextQueryIn('2 h 5 min')`; `onPressed` tlačítka `u5_asistent_odeslat` je `null`.

**Meze:** Text doby `2 h 5 min` odpovídá pravidlu karty doby čekání; případ ho čte z widgetu a zkouší jen tuto dobu. Vazba: [CALC-AI-WAIT-DISPLAY](../../technika/asistent-obrazovka.md).

<a id="symbol-05e0ae9672b12c03"></a>
#### 7.17 Limit plánu nabídne správu využití a ruční „Zkusit znovu“

**ID:** `SYMBOL-05e0ae9672b12c03` · **Volání `testWidgets`:** ř. 631 · **Callback:** `632–678` · **Skupina:** [`main.@group:5`](#symbol-7f3578a336c7f14a) · **Původní název:** `limit_planu_spravovat_vyuziti_a_znovu_2026_10_12`

**Příprava:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6), který při prvním pokusu vyhodí `AsistentChyba` s důvodem `limitPlanu` a ID požadavku `req_123` a pak vrátí odpověď `Upřesněte porci.`; `otevritOdkaz` zapisuje odkazy; dotaz `Snickers`.

**Požadovaný assert contract:** Texty `u5ErrLimitPlanu` a `u5RequestId('req_123')` jsou jednou; `u5_chyba_vyuziti_1` otevře jediný odkaz `AsistentKonstanty.spravovatVyuzitiUrl`; po `u5_chyba_znovu_1` je `obnovenoPoLimitu` 1, dotazy jsou `['Snickers', 'Snickers']` a odpověď `Upřesněte porci.` jednou.

**Meze:** Opakování je ruční; automatické opakování se nezkouší. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-a37e8e2bb167db8c"></a>
#### 7.18 Neplatné přihlášení nabídne přihlásit znovu, ne opakovat dotaz

**ID:** `SYMBOL-a37e8e2bb167db8c` · **Volání `testWidgets`:** ř. 680 · **Callback:** `681–709` · **Skupina:** [`main.@group:5`](#symbol-7f3578a336c7f14a) · **Původní název:** `prihlaseni_neplati_nabidne_prihlasit_znovu_2026_10_12`

**Příprava:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6), který vyhodí `AsistentChyba` s důvodem `prihlaseniNeplati`; `otevritPrihlaseni` počítá volání; dotaz `Snickers`.

**Požadovaný assert contract:** Text `u5ErrPrihlaseniNeplati` z [`_cs`](#symbol-396b671bdc9b0c03) je jednou, `u5_chyba_znovu_1` není; po klepnutí na `u5_chyba_prihlasit_1` je počítadlo 1.

**Meze:** Samotné přihlášení se nespouští. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-9736d09b4214b934"></a>
#### 7.19 Nedostupné hledání na webu se oznámí jen jednou

**ID:** `SYMBOL-9736d09b4214b934` · **Volání `testWidgets`:** ř. 711 · **Callback:** `712–731` · **Skupina:** [`main.@group:5`](#symbol-7f3578a336c7f14a) · **Původní název:** `web_search_nedostupny_oznamit_jednou_2026_10_12`

**Příprava:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6) s odpovědí `Jakou porci?` a příznakem `webSearchNedostupny`; dotazy `Snickers` a `50 g`.

**Požadovaný assert contract:** Prvek `u5_web_nedostupny` je po dotazech jednou.

**Meze:** Zkouší se jen tyto dotazy po sobě; obsah oznámení se nekontroluje. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-536fb3f3d0c7ee9e"></a>
#### 7.20 Tlačítko „Zeptat se ChatGPT“ v katalogu je vždy vidět a nepřihlášeného vede do nastavení

**ID:** `SYMBOL-536fb3f3d0c7ee9e` · **Volání `testWidgets`:** ř. 757 · **Callback:** `758–780` · **Skupina:** [`main.@group:6`](#symbol-13b3c27263be9716) · **Původní název:** `tlacitko_vzdy_videt_neprihlasen_vede_do_nastaveni_2026_10_12`

**Příprava:** Příprava skupiny (`setUp`); do `GetIt` [`_FakeSiwc`](#symbol-14c32e4535e901f0) ve výchozím stavu a [`_FakeAsistent`](#symbol-5248f9fcfd441ef6) s návrhem z [`_navrh`](#symbol-667473126096c51a); [`_wrap`](#symbol-2db8048f7f6bd6b0) s `MealsCatalogPage`.

**Požadovaný assert contract:** Tlačítko `u5_katalog_zeptat_chatgpt` je jednou s textem `u5AskChatgptButton`; po klepnutí je `AsistentPage` a `u5_asistent_neprihlasen`; po `u5_asistent_do_nastaveni` je [`ChatGptNastaveniPage`](../mobile/chatgpt-ui.md#symbol-e9e5beb90354b34e) a přihlašovací tlačítko.

**Meze:** Že je asistent ve výchozím stavu zapnutý, dokládá jen viditelné tlačítko. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-aea90a7b632aa07d"></a>
#### 7.21 Návrh z katalogu otevře náhled se zdrojem AI a Zpět vrátí do konverzace

**ID:** `SYMBOL-aea90a7b632aa07d` · **Volání `testWidgets`:** ř. 782 · **Callback:** `783–822` · **Skupina:** [`main.@group:6`](#symbol-13b3c27263be9716) · **Původní název:** `navrh_otevre_nahled_zdroj_ai_a_zpet_do_konverzace_2026_10_12`

**Příprava:** Příprava skupiny (`setUp`); do `GetIt` [`_FakeSiwc`](#symbol-14c32e4535e901f0) se stavem `_prihlasen` a [`_FakeAsistent`](#symbol-5248f9fcfd441ef6) s návrhem `Snickers`; katalog, asistent, dotaz `Snickers`; `runAsync` se skutečnou prodlevou 100 ms.

**Požadovaný assert contract:** Stránka [`MealCatalogImportPage`](../mobile/import-obrazovka.md#symbol-63a7de8ff7103959) má `zdroj` `ZdrojImportu.ai`; prvky `t2c_import_nahled` a `u5_nahled_ai_pruh` jsou jednou a text `u5SaveToCatalogButton('1')` jednou; po `t2c_nahled_zrusit` a 15 pumpách stránka importu zmizí a konverzace je jednou.

**Meze:** Že se nic neuložilo, případ nekontroluje. Vazba: obrazovka a texty asistenta ChatGPT; nejde o výpočet a volaný kód (atrapy služby a asistenta) nemá CALC kartu.

<a id="symbol-e781d6c332467faf"></a>
#### 7.22 Manifest má dotaz na službu Custom Tabs

**ID:** `SYMBOL-e781d6c332467faf` · **Volání `test`:** ř. 826 · **Callback:** `826–838` · **Původní název:** `manifest_custom_tabs_query_2026_10_12`

**Příprava:** Čte se `android/app/src/main/AndroidManifest.xml`; regulární výraz najde blok `queries`.

**Požadovaný assert contract:** Blok existuje a obsahuje `android:name="android.support.customtabs.action.CustomTabsService"`.

**Meze:** Textová kontrola manifestu; chování na Androidu 11+ se nezkouší. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-5ec663a78dfd7dee"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-5ec663a78dfd7dee` · **Umístění:** `58` · **Role:** atrapa nebo třída na oko

Atrapa `ApiClient` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 22 případů modulu nepoužívá přímo; používá ho helper [`_prazdneApi`](#symbol-14346b167d9e95ee).

<a id="symbol-14c32e4535e901f0"></a>
#### `_FakeSiwc`

**ID:** `SYMBOL-14c32e4535e901f0` · **Umístění:** `62–127` · **Role:** atrapa nebo třída na oko

Atrapa služby přihlášení `SiwcSluzba` s nastavitelným stavem a nastavením asistenta, čekajícím přihlášením a počítadly zrušení, odhlášení a uložení uvítání; ostatní členy rozhraní přes `noSuchMethod`. Podle výskytu jména ve zdroji ho používá 15 z 22 případů modulu (č. 7.7, 7.8, 7.9, 7.10, 7.11, 7.12, 7.13, 7.14, 7.15, 7.16, 7.17, 7.18, 7.19, 7.20, 7.21).

<a id="symbol-96b7c7f104935611"></a>
#### `_FakeSiwc.new`

**ID:** `SYMBOL-96b7c7f104935611` · **Umístění:** `63–69` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Konstruktor s volitelným stavem (výchozí nepřihlášeno) a nastavením (výchozí `webSearch` `nevime` a uvítání zobrazeno).

<a id="symbol-e02b719ea0185288"></a>
#### `_FakeSiwc.stav`

**ID:** `SYMBOL-e02b719ea0185288` · **Umístění:** `78–79` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Vrátí nastavený stav.

<a id="symbol-9237cedee99c5ed8"></a>
#### `_FakeSiwc.nastaveniAsistenta`

**ID:** `SYMBOL-9237cedee99c5ed8` · **Umístění:** `81–82` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Vrátí nastavení asistenta.

<a id="symbol-e1d2c694cd294c25"></a>
#### `_FakeSiwc.ulozitNastaveniAsistenta`

**ID:** `SYMBOL-e1d2c694cd294c25` · **Umístění:** `84–98` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Bez nastavení nic neudělá; jinak při předaném `uvitaniZobrazeno` zvýší `ulozenoUvitani` a uloží nové nastavení s předanými nebo dosavadními hodnotami `webSearch` a `uvitaniZobrazeno`.

<a id="symbol-39510ecba0882d3d"></a>
#### `_FakeSiwc.prihlasit`

**ID:** `SYMBOL-39510ecba0882d3d` · **Umístění:** `100–107` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Založí a uloží nový `Completer` přihlášení a vrátí jeho budoucnost; dokončuje ho až případ.

<a id="symbol-aa84a5eddc05022b"></a>
#### `_FakeSiwc.zrusitPrihlaseni`

**ID:** `SYMBOL-aa84a5eddc05022b` · **Umístění:** `109–116` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Zvýší `zrusenoKrat` a nedokončené přihlášení dokončí chybou `SiwcChyba` s důvodem `zrusenoVAplikaci`.

<a id="symbol-a5e60a5e57a01bd3"></a>
#### `_FakeSiwc.odhlasit`

**ID:** `SYMBOL-a5e60a5e57a01bd3` · **Umístění:** `118–123` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Zvýší `odhlasenoKrat`, nastaví stav nepřihlášeno a vrátí výsledek s potvrzeným odvoláním.

<a id="symbol-5f63f2765cf014de"></a>
#### `_FakeSiwc.noSuchMethod`

**ID:** `SYMBOL-5f63f2765cf014de` · **Umístění:** `125–126` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-14c32e4535e901f0)

Předá ostatní členy rozhraní `super.noSuchMethod`.

<a id="symbol-5248f9fcfd441ef6"></a>
#### `_FakeAsistent`

**ID:** `SYMBOL-5248f9fcfd441ef6` · **Umístění:** `135–168` · **Role:** atrapa nebo třída na oko

Atrapa `AsistentKatalogu` s funkcí odpovědí `odpovidac`, zbývajícími dotazy (výchozí `AsistentKonstanty.maxDotazu`), dobou do dalšího dotazu, záznamem textů dotazů a historií a počítadlem obnovení po limitu; ostatní členy přes `noSuchMethod`. Podle výskytu jména ve zdroji ho používá 9 z 22 případů modulu (č. 7.13, 7.14, 7.15, 7.16, 7.17, 7.18, 7.19, 7.20, 7.21).

<a id="symbol-4061d26f728a123b"></a>
#### `_FakeAsistent.new`

**ID:** `SYMBOL-4061d26f728a123b` · **Umístění:** `136` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6)

Konstruktor s funkcí odpovědí.

<a id="symbol-83b181320f0cd335"></a>
#### `_FakeAsistent.zeptatSe`

**ID:** `SYMBOL-83b181320f0cd335` · **Umístění:** `145–155` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6)

Zapíše text a historii a vrátí výsledek `odpovidac` s předaným nebo novým `ZruseniDotazu` a callbackem `priTextu`.

<a id="symbol-c57da2b0ae5e5c8c"></a>
#### `_FakeAsistent.zbyvaDotazu`

**ID:** `SYMBOL-c57da2b0ae5e5c8c` · **Umístění:** `157–158` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6)

Vrátí `zbyva`.

<a id="symbol-9f40b9d99551d2ed"></a>
#### `_FakeAsistent.casDoDalsihoDotazu`

**ID:** `SYMBOL-9f40b9d99551d2ed` · **Umístění:** `160–161` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6)

Vrátí `cas`.

<a id="symbol-cbe6bbc2db92d95d"></a>
#### `_FakeAsistent.obnovitPoLimitu`

**ID:** `SYMBOL-cbe6bbc2db92d95d` · **Umístění:** `163–164` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6)

Zvýší `obnovenoPoLimitu`.

<a id="symbol-c5ca0b590b95f35e"></a>
#### `_FakeAsistent.noSuchMethod`

**ID:** `SYMBOL-c5ca0b590b95f35e` · **Umístění:** `166–167` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-5248f9fcfd441ef6)

Předá ostatní členy rozhraní `super.noSuchMethod`.

<a id="symbol-cfc9840c0f6f7f5c"></a>
#### `_obalka`

**ID:** `SYMBOL-cfc9840c0f6f7f5c` · **Umístění:** `170–183` · **Role:** pomocná definice

Vrátí obálku katalogu (`kFormatKatalogu`, `kVerzeKatalogu`) s položkou pro zadané názvy: porce 1 `ks`, 50 g a 30 g sacharidů. Podle výskytu jména ve zdroji ho žádný z 22 případů modulu nepoužívá přímo; používá ho helper [`_navrh`](#symbol-667473126096c51a).

<a id="symbol-667473126096c51a"></a>
#### `_navrh`

**ID:** `SYMBOL-667473126096c51a` · **Umístění:** `185–193` · **Role:** pomocná definice

Vrátí `AsistentOdpoved` modelu `gpt-test` s textem `Tady je návrh.` a návrhem z [`_obalka`](#symbol-cfc9840c0f6f7f5c); celkový počet je předaný, jinak počet názvů. Podle výskytu jména ve zdroji ho používá 5 z 22 případů modulu (č. 7.13, 7.14, 7.16, 7.20, 7.21).

<a id="symbol-2db8048f7f6bd6b0"></a>
#### `_wrap`

**ID:** `SYMBOL-2db8048f7f6bd6b0` · **Umístění:** `201–206` · **Role:** pomocná definice

Obalí stránku do `MaterialApp` s jazykem (výchozí čeština) a delegáty lokalizací. Podle výskytu jména ve zdroji ho používá 16 z 22 případů modulu (č. 7.2, 7.7, 7.8, 7.9, 7.10, 7.11, 7.12, 7.13, 7.14, 7.15, 7.16, 7.17, 7.18, 7.19, 7.20, 7.21).

<a id="symbol-46547e36f2bc3ea6"></a>
#### `_pumpPar`

**ID:** `SYMBOL-46547e36f2bc3ea6` · **Umístění:** `208–213` · **Role:** pomocná definice

Doc komentář na ř. 208, deklarace na ř. 209: pumpne zadaný počet snímků (výchozí 5) po 60 ms místo `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 15 z 22 případů modulu (č. 7.7, 7.8, 7.9, 7.10, 7.11, 7.12, 7.13, 7.14, 7.15, 7.16, 7.17, 7.18, 7.19, 7.20, 7.21).

<a id="symbol-396b671bdc9b0c03"></a>
#### `_cs`

**ID:** `SYMBOL-396b671bdc9b0c03` · **Umístění:** `215` · **Role:** pomocná definice

Vrátí české lokalizace. Podle výskytu jména ve zdroji ho používá 12 z 22 případů modulu (č. 7.6, 7.7, 7.8, 7.10, 7.13, 7.14, 7.15, 7.16, 7.17, 7.18, 7.20, 7.21).

<a id="symbol-14346b167d9e95ee"></a>
#### `_prazdneApi`

**ID:** `SYMBOL-14346b167d9e95ee` · **Umístění:** `217–233` · **Role:** pomocná definice

Vrátí atrapu [`_MockApiClient`](#symbol-5ec663a78dfd7dee), jejíž `dio` má interceptor, který na požadavky odpoví stavem 200 a prázdným seznamem. Podle výskytu jména ve zdroji ho žádný z 22 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:6.@setUp:1`](#symbol-8ba8735dc422b87c).

<a id="symbol-fcdc101a8060564e"></a>
#### `main`

**ID:** `SYMBOL-fcdc101a8060564e` · **Umístění:** `235–839` · **Role:** registrační kořen

Registrační kořen; inicializuje testovací binding a vypne varování Drift o více databázích. Lokální `void main()` registruje 6 skupin a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-45094d65a6b1082f"></a>
#### `main.@group:1`

**ID:** `SYMBOL-45094d65a6b1082f` · **Volání:** ř. 240 · **Umístění:** `240–272` · **Role:** registrační kořen

Skupina `U5-7 logo ChatGPT` registruje 2 případy (č. 7.1, 7.2).

<a id="symbol-2930cb47ffbd88c3"></a>
#### `main.@group:2`

**ID:** `SYMBOL-2930cb47ffbd88c3` · **Volání:** ř. 275 · **Umístění:** `275–320` · **Role:** registrační kořen

Skupina `U5-7 texty DK11 (cs / en / sk)` registruje 4 případy (č. 7.3, 7.4, 7.5, 7.6). Případy 7.3 a 7.4 registruje ve smyčce pro `cs`, `en` a `sk`.

<a id="symbol-745c5b8d2b7cde8b"></a>
#### `main.@group:3`

**ID:** `SYMBOL-745c5b8d2b7cde8b` · **Volání:** ř. 323 · **Umístění:** `323–439` · **Role:** registrační kořen

Skupina `U5-7 Nastavení → ChatGPT` registruje 5 případů (č. 7.7, 7.8, 7.9, 7.10, 7.11).

<a id="symbol-51dc96dacd4bdd40"></a>
#### `main.@group:4`

**ID:** `SYMBOL-51dc96dacd4bdd40` · **Volání:** ř. 442 · **Umístění:** `442–492` · **Role:** registrační kořen

Skupina `U5-7 uvítací okno` registruje 1 případ (č. 7.12).

<a id="symbol-7f3578a336c7f14a"></a>
#### `main.@group:5`

**ID:** `SYMBOL-7f3578a336c7f14a` · **Volání:** ř. 495 · **Umístění:** `495–732` · **Role:** registrační kořen

Skupina `U5-7 obrazovka Asistent` registruje 7 případů (č. 7.13, 7.14, 7.15, 7.16, 7.17, 7.18, 7.19).

<a id="symbol-13b3c27263be9716"></a>
#### `main.@group:6`

**ID:** `SYMBOL-13b3c27263be9716` · **Volání:** ř. 735 · **Umístění:** `735–823` · **Role:** registrační kořen

Skupina `U5-7 Katalog jídel → Zeptat se ChatGPT` registruje `setUp`, `tearDown` a 2 případy (č. 7.20, 7.21). Deklaruje pozdě nastavovanou databázi.

<a id="symbol-8ba8735dc422b87c"></a>
#### `main.@group:6.@setUp:1`

**ID:** `SYMBOL-8ba8735dc422b87c` · **Volání:** ř. 738 · **Umístění:** `738–750` · **Role:** registrační kořen

Před každým případem skupiny nastaví prázdné předvolby, založí databázi v paměti se synchronním zavíráním proudů, resetuje `GetIt` a zaregistruje databázi a [`_prazdneApi`](#symbol-14346b167d9e95ee) jako `ApiClient`.

<a id="symbol-b59afa8ecf693e8f"></a>
#### `main.@group:6.@tearDown:1`

**ID:** `SYMBOL-b59afa8ecf693e8f` · **Volání:** ř. 752 · **Umístění:** `752–755` · **Role:** registrační kořen

Po každém případu skupiny resetuje `GetIt` a zavře databázi.

## Modul 8: `u6_asistent_fotka_ui_2026_10_13_test.dart`

**Zdroj:** `mobile/test/presentation/u6_asistent_fotka_ui_2026_10_13_test.dart`

Doc komentář knihovny (ř. 1–14 před `library;`) popisuje U6-5: fotku v asistentovi katalogu a modelovou situaci (galerie, miniatura s volbou etiketa nebo talíř, odeslání bez textu, další dotaz bez fotky); věty o tom, co „dnes padá“, jsou historické. Případy staví [`AsistentPage`](../mobile/asistent-obrazovka.md#symbol-8be2b16369c0f329) s atrapami [`_FakeAsistent`](#symbol-f46a327479601685) a [`_FakeSiwc`](#symbol-15ba65de91f5aeb1) a s funkcemi `vybratFotku` a `prevestFotku` z případu; výběr z galerie obstarává [`_vybratZGalerie`](#symbol-02e8ea7841869339). Skupina textů volá `lookupAppLocalizations` a [`textAsistentDuvodu`](../mobile/asistent-obrazovka.md#symbol-3d8d83e56ff97c3d). Syntetický e-mail atrapy se na stránce neopisuje.

### Dohledatelné test cases

<a id="symbol-fa348b24ce7eb3b3"></a>
#### 8.1 Tlačítko fotky nabídne fotoaparát a galerii; zrušený výběr nic nepřiloží

**ID:** `SYMBOL-fa348b24ce7eb3b3` · **Volání `testWidgets`:** ř. 142 · **Callback:** `143–172` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `foto_tlacitko_nabidne_fotoaparat_a_galerii_2026_10_13`

**Příprava:** [`_wrap`](#symbol-4368dae518bf19e7) s `AsistentPage`, [`_FakeAsistent`](#symbol-f46a327479601685), [`_FakeSiwc`](#symbol-15ba65de91f5aeb1) a `vybratFotku`, která zapíše zdroj a vrátí `null`; klepnutí na `u6_asistent_foto`, pak na `u6_foto_fotoaparat`; [`_pumpPar`](#symbol-516282f8a0c42cea).

**Požadovaný assert contract:** Volba `u6_foto_volba` je jednou s texty `u6PhotoCamera`, `u6PhotoGallery` a `u6PhotoSheetNote` z [`_cs`](#symbol-1651fcc09881c365); zdroje jsou `[ImageSource.camera]` a náhled `u6_foto_nahled` není.

**Meze:** Galerie se v tomto případu nevybírá. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-dabbc4f4ed6dade1"></a>
#### 8.2 Miniatura se ukáže s volbou záměru a jde odebrat

**ID:** `SYMBOL-dabbc4f4ed6dade1` · **Volání `testWidgets`:** ř. 174 · **Callback:** `174–202` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `miniatura_se_ukaze_a_jde_odebrat_2026_10_13`

**Příprava:** `vybratFotku` vrátí [`_jpeg`](#symbol-524770de4a8e4c86); [`_wrap`](#symbol-4368dae518bf19e7) s `AsistentPage`; [`_vybratZGalerie`](#symbol-02e8ea7841869339); pak klepnutí na `u6_foto_odebrat`.

**Požadovaný assert contract:** Miniatura `u6_foto_miniatura`, volby `u6_zamer_etiketa` a `u6_zamer_talir` jsou jednou a etiketa je vybraná (`ChoiceChip.selected`); po odebrání miniatura ani náhled nejsou.

**Meze:** Obsah miniatury se nekontroluje. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-98081433d90cd3f4"></a>
#### 8.3 Odeslání bez textu předá fotku službě a další dotaz jde bez fotky

**ID:** `SYMBOL-98081433d90cd3f4` · **Volání `testWidgets`:** ř. 204 · **Callback:** `205–248` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `odeslani_bez_textu_preda_fotku_sluzbe_2026_10_13`

**Příprava:** Bajty `foto` z [`_jpeg`](#symbol-524770de4a8e4c86); [`_vybratZGalerie`](#symbol-02e8ea7841869339), volba `u6_zamer_talir` a odeslání bez textu; pak dotaz `rohlík`.

**Požadovaný assert contract:** Po prvním odeslání je 1 dotaz s prázdným textem, fotkou s bajty `foto` a záměrem `ZamerFotky.talir`; bublina `u6PhotoBubbleDish` je jednou a miniatura u pole není. Po druhém odeslání jsou 2 dotazy; poslední je bez fotky s textem `rohlík` a první tah jeho historie je od uživatele s textem `(fotka jídla)`.

**Meze:** Služba je atrapa; co se skutečně odešle poskytovateli, se nezkouší. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-60a53062f1bc207d"></a>
#### 8.4 Bez fotky a bez textu se nic neodešle

**ID:** `SYMBOL-60a53062f1bc207d` · **Volání `testWidgets`:** ř. 250 · **Callback:** `251–260` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `bez_fotky_a_bez_textu_se_nic_neodesle_2026_10_13`

**Příprava:** [`_wrap`](#symbol-4368dae518bf19e7) s `AsistentPage` bez `vybratFotku`; klepnutí na `u5_asistent_odeslat`.

**Požadovaný assert contract:** Seznam dotazů atrapy je prázdný.

**Meze:** Stav tlačítka se nekontroluje. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-c96c0b81f0a5dd5f"></a>
#### 8.5 Snímek v PNG se přiloží bez převodu

**ID:** `SYMBOL-c96c0b81f0a5dd5f` · **Volání `testWidgets`:** ř. 264 · **Callback:** `264–285` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `png_se_prilozi_bez_prevodu_2026_10_13`

**Příprava:** `vybratFotku` vrátí bajty PNG, `prevestFotku` počítá převody a vrátí `null`; [`_vybratZGalerie`](#symbol-02e8ea7841869339).

**Požadovaný assert contract:** Miniatura je jednou, `u6_foto_vada` není a počet převodů je 0.

**Meze:** Hlavička souboru uvádí, že snímek v PNG se nepřiloží a ukáže se důvod; kód případu i komentář ř. 262–263 požadují opak, PNG se přiloží bez převodu. Platí kód (FIND-D3-2032). Odeslání PNG se v tomto případu nezkouší. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-b7a5744129a52406"></a>
#### 8.6 Fotka HEIC se převede a odešle jako PNG

**ID:** `SYMBOL-b7a5744129a52406` · **Volání `testWidgets`:** ř. 289 · **Callback:** `290–324` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `heic_se_prevede_a_odesle_jako_png_2026_10_13`

**Příprava:** Bajty HEIC (`ftypheic`); `prevestFotku` ověří vstup, zapíše požadovanou stranu a vrátí bajty PNG; [`_vybratZGalerie`](#symbol-02e8ea7841869339) a odeslání.

**Požadovaný assert contract:** Strany jsou `[1280]`, miniatura je jednou a `u6_foto_vada` není; po odeslání má fotka dotazu bajty PNG a `dataUrl` začíná `data:image/png;base64,`.

**Meze:** Převod dodává funkce případu; skutečný převod HEIC se nezkouší. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-7e6e565585f8a423"></a>
#### 8.7 Nečitelný obrázek ukáže důvod a nic se neodešle

**ID:** `SYMBOL-7e6e565585f8a423` · **Volání `testWidgets`:** ř. 329 · **Callback:** `330–357` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `neprectitelny_obrazek_ukaze_duvod_a_neodesle_2026_10_13`

**Příprava:** `vybratFotku` vrátí bajty, které nejsou obrázkem, `prevestFotku` vrátí `null`; [`_vybratZGalerie`](#symbol-02e8ea7841869339) a odeslání.

**Požadovaný assert contract:** Miniatura není; text `u6_foto_vada` je `u6ErrFotkaFormat` z [`_cs`](#symbol-1651fcc09881c365) a přesně „Tento formát obrázku nejde přečíst — zkuste jinou fotku nebo snímek obrazovky.“ a neobsahuje `JPEG`; dotazy jsou prázdné.

**Meze:** Kontroluje se jen čeština. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-8e1890037241e50d"></a>
#### 8.8 Chyba výběru fotky ukáže důvod

**ID:** `SYMBOL-8e1890037241e50d` · **Volání `testWidgets`:** ř. 359 · **Callback:** `359–376` · **Skupina:** [`main.@group:1`](#symbol-826f13dac2e659c4) · **Původní název:** `chyba_vyberu_ukaze_duvod_2026_10_13`

**Příprava:** `vybratFotku` vyhodí `PlatformException` s kódem `camera_access_denied`; [`_vybratZGalerie`](#symbol-02e8ea7841869339).

**Požadovaný assert contract:** Text `u6_foto_vada` je `u6ErrFotkaNenactena` z [`_cs`](#symbol-1651fcc09881c365).

**Meze:** Jiné kódy chyb se nezkoušejí. Vazba: přiložení fotky v obrazovce asistenta; nejde o výpočet a atrapa nevrací dobu čekání.

<a id="symbol-f3b1dcfc3c01813c"></a>
#### 8.9 Texty soukromí zmiňují fotku a slibují jen jídlo nebo obal

**ID:** `SYMBOL-f3b1dcfc3c01813c` · **Volání `test`:** ř. 381 · **Callback:** `381–412` · **Skupina:** [`main.@group:2`](#symbol-5d7c245b8e7c4bfc) · **Původní název:** `texty_soukromi_zminuji_fotku_${loc}_2026_10_13`

**Příprava:** Pro jazyk ze smyčky skupiny (`cs`, `en`, `sk`; jedna identita): texty `u5SettingsExplain`, `u5WelcomeBody` a `u5AssistantIntro` malými písmeny.

**Požadovaný assert contract:** Žádný z textů neobsahuje starý slib o názvu potraviny a porci (česky, anglicky ani slovensky) a obsahuje `photo` (angličtina) nebo `fotk`; `u5SettingsExplain` a `u5WelcomeBody` obsahují `food or packaging only`, `len jedlo alebo obal` nebo `jen jídlo nebo obal` podle jazyka a `never glucose` nebo `nikdy glykémie`.

**Meze:** Kontroluje se jen text; co aplikace skutečně posílá, se nezkouší. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

<a id="symbol-2299fde77c30de6c"></a>
#### 8.10 Každý důvod chyby fotky má vlastní text a limit 1,5 MB odpovídá konstantě

**ID:** `SYMBOL-2299fde77c30de6c` · **Volání `test`:** ř. 415 · **Callback:** `415–435` · **Skupina:** [`main.@group:2`](#symbol-5d7c245b8e7c4bfc) · **Původní název:** `kazdy_duvod_fotky_ma_vlastni_text_2026_10_13`

**Příprava:** Pro `cs`, `en` a `sk`: `textAsistentDuvodu` pro důvody `fotkaFormat`, `fotkaVelka`, `fotkaNenactena` a `fotkaNepodporovana`.

**Požadovaný assert contract:** Texty jsou 4 různé; `AsistentKonstanty.maxBajtuFotky` je 1500000 a text `fotkaVelka` obsahuje `1.5 MB` (angličtina) nebo `1,5 MB`.

**Meze:** Ostatní důvody se nekontrolují. Vazba: případ ověřuje texty lokalizací; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-15ba65de91f5aeb1"></a>
#### `_FakeSiwc`

**ID:** `SYMBOL-15ba65de91f5aeb1` · **Umístění:** `35–57` · **Role:** atrapa nebo třída na oko

Atrapa `SiwcSluzba`: vždy přihlášený stav a nastavení asistenta s uvítáním zobrazeným; ukládání nastavení nic nedělá; ostatní členy přes `noSuchMethod`. Podle výskytu jména ve zdroji ho používá 8 z 10 případů modulu (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8).

<a id="symbol-6eaf278371603568"></a>
#### `_FakeSiwc.stav`

**ID:** `SYMBOL-6eaf278371603568` · **Umístění:** `36–41` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-15ba65de91f5aeb1)

Vrátí stav přihlášen s povoleným asistentem, syntetickým e-mailem a plánem `plus`.

<a id="symbol-f198f6eda642aec8"></a>
#### `_FakeSiwc.nastaveniAsistenta`

**ID:** `SYMBOL-f198f6eda642aec8` · **Umístění:** `43–45` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-15ba65de91f5aeb1)

Vrátí nastavení (`webSearch` `nevime`, uvítání zobrazeno).

<a id="symbol-758927d5df4fa0ea"></a>
#### `_FakeSiwc.ulozitNastaveniAsistenta`

**ID:** `SYMBOL-758927d5df4fa0ea` · **Umístění:** `47–53` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-15ba65de91f5aeb1)

Nic neuloží.

<a id="symbol-86f10a2b9435369f"></a>
#### `_FakeSiwc.noSuchMethod`

**ID:** `SYMBOL-86f10a2b9435369f` · **Umístění:** `55–56` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-15ba65de91f5aeb1)

Předá ostatní členy rozhraní `super.noSuchMethod`.

<a id="symbol-61809bdc7849028e"></a>
#### `_Dotaz`

**ID:** `SYMBOL-61809bdc7849028e` · **Umístění:** `59–66` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 59, deklarace na ř. 60: záznam jednoho dotazu (text, fotka nebo `null`, historie). Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používá ho helper [`_FakeAsistent`](#symbol-f46a327479601685).

<a id="symbol-b3616472a709d987"></a>
#### `_Dotaz.new`

**ID:** `SYMBOL-b3616472a709d987` · **Umístění:** `61` · **Role:** konstruktor třídy · **Vlastník:** [`_Dotaz`](#symbol-61809bdc7849028e)

Konstruktor s textem, fotkou a historií.

<a id="symbol-f46a327479601685"></a>
#### `_FakeAsistent`

**ID:** `SYMBOL-f46a327479601685` · **Umístění:** `68–105` · **Role:** atrapa nebo třída na oko

Atrapa `AsistentKatalogu`, která zapisuje dotazy jako [`_Dotaz`](#symbol-61809bdc7849028e) a odpovídá stále stejnou otázkou; ostatní členy přes `noSuchMethod`. Podle výskytu jména ve zdroji ho používá 8 z 10 případů modulu (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8).

<a id="symbol-4c46281b6bd545de"></a>
#### `_FakeAsistent._odpoved`

**ID:** `SYMBOL-4c46281b6bd545de` · **Umístění:** `71–72` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-f46a327479601685)

Vrátí odpověď modelu `gpt-test` s textem `Jak velká byla porce?`.

<a id="symbol-5b0dd2b4bf3c8b9b"></a>
#### `_FakeAsistent.zeptatSe`

**ID:** `SYMBOL-5b0dd2b4bf3c8b9b` · **Umístění:** `74–83` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-f46a327479601685)

Zapíše [`_Dotaz`](#symbol-61809bdc7849028e) bez fotky a vrátí odpověď `_odpoved`.

<a id="symbol-1e57801236cfcd58"></a>
#### `_FakeAsistent.zeptatSeSFotkou`

**ID:** `SYMBOL-1e57801236cfcd58` · **Umístění:** `85–95` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-f46a327479601685)

Zapíše [`_Dotaz`](#symbol-61809bdc7849028e) s fotkou a vrátí odpověď `_odpoved`.

<a id="symbol-c13ce65f68f07bcf"></a>
#### `_FakeAsistent.zbyvaDotazu`

**ID:** `SYMBOL-c13ce65f68f07bcf` · **Umístění:** `97–98` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-f46a327479601685)

Vrátí `AsistentKonstanty.maxDotazu`.

<a id="symbol-89cc666942296d52"></a>
#### `_FakeAsistent.casDoDalsihoDotazu`

**ID:** `SYMBOL-89cc666942296d52` · **Umístění:** `100–101` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-f46a327479601685)

Vrátí `null`.

<a id="symbol-39be358af086423d"></a>
#### `_FakeAsistent.noSuchMethod`

**ID:** `SYMBOL-39be358af086423d` · **Umístění:** `103–104` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-f46a327479601685)

Předá ostatní členy rozhraní `super.noSuchMethod`.

<a id="symbol-524770de4a8e4c86"></a>
#### `_jpeg`

**ID:** `SYMBOL-524770de4a8e4c86` · **Umístění:** `107–113` · **Role:** pomocná definice

Vrátí 32 bajtů se začátkem JPEG (`0xFF`, `0xD8`, `0xFF`) a nulami. Podle výskytu jména ve zdroji ho používají 2 z 10 případů modulu (č. 8.2, 8.3).

<a id="symbol-4368dae518bf19e7"></a>
#### `_wrap`

**ID:** `SYMBOL-4368dae518bf19e7` · **Umístění:** `115–120` · **Role:** pomocná definice

Obalí stránku do `MaterialApp` v češtině s delegáty lokalizací. Podle výskytu jména ve zdroji ho používá 8 z 10 případů modulu (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8).

<a id="symbol-516282f8a0c42cea"></a>
#### `_pumpPar`

**ID:** `SYMBOL-516282f8a0c42cea` · **Umístění:** `122–127` · **Role:** pomocná definice

Doc komentář na ř. 122, deklarace na ř. 123: pumpne zadaný počet snímků (výchozí 8) po 60 ms místo `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 8 z 10 případů modulu (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8); dále helper [`_vybratZGalerie`](#symbol-02e8ea7841869339).

<a id="symbol-1651fcc09881c365"></a>
#### `_cs`

**ID:** `SYMBOL-1651fcc09881c365` · **Umístění:** `129` · **Role:** pomocná definice

Vrátí české lokalizace. Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 8.1, 8.3, 8.7, 8.8).

<a id="symbol-02e8ea7841869339"></a>
#### `_vybratZGalerie`

**ID:** `SYMBOL-02e8ea7841869339` · **Umístění:** `131–136` · **Role:** pomocná definice

Klepne na `u6_asistent_foto`, pumpne přes [`_pumpPar`](#symbol-516282f8a0c42cea), klepne na `u6_foto_galerie` a znovu pumpne. Podle výskytu jména ve zdroji ho používá 6 z 10 případů modulu (č. 8.2, 8.3, 8.5, 8.6, 8.7, 8.8).

<a id="symbol-bcf69ce9f26520a0"></a>
#### `main`

**ID:** `SYMBOL-bcf69ce9f26520a0` · **Umístění:** `138–437` · **Role:** registrační kořen

Registrační kořen; inicializuje testovací binding. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-826f13dac2e659c4"></a>
#### `main.@group:1`

**ID:** `SYMBOL-826f13dac2e659c4` · **Volání:** ř. 141 · **Umístění:** `141–377` · **Role:** registrační kořen

Skupina `U6-5 přiložení fotky` registruje 8 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8).

<a id="symbol-5d7c245b8e7c4bfc"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5d7c245b8e7c4bfc` · **Volání:** ř. 379 · **Umístění:** `379–436` · **Role:** registrační kořen

Skupina `U6-5 texty` registruje 2 případy (č. 8.9, 8.10). Případ 8.9 registruje ve smyčce pro `cs`, `en` a `sk`.

## Modul 9: `u6_fab_a_logo_2026_10_13_test.dart`

**Zdroj:** `mobile/test/presentation/u6_fab_a_logo_2026_10_13_test.dart`

Doc komentář knihovny (ř. 1–18 před `library;`) popisuje přejímací test majitele U6-1 a U6-2: centrální „+“ (FAB) překrýval obsah s otevřenou klávesnicí a podstránky z katalogu ležely pod lištou; logo ChatGPT v uvítacím okně bylo roztažené. Věty o stavu před opravou jsou historické. Shell podle komentáře napodobuje aplikaci: [`_shell`](#symbol-1d90b4ec016cff56) staví vnější `Scaffold` s FAB přes [`fabMimoKlavesnici`](../mobile/chatgpt-ui.md#symbol-eb228b21a35f360e), spodní lištou a vlastním navigátorem. Případy dále volají [`otevritPresCelouObrazovku`](../mobile/chatgpt-ui.md#symbol-064ed6da259c2403), [`ukazatUvitaniJednou`](../mobile/chatgpt-ui.md#symbol-a6e3e53474119476) a [`ChatGptLogoPainter`](../mobile/chatgpt-ui.md#symbol-8998fd45de37a867) a staví [`MealsCatalogPage`](../mobile/katalog-obrazovka.md#symbol-0a9a38bf27313489) s atrapami v `GetIt`.

### Dohledatelné test cases

<a id="symbol-d795b626d719287e"></a>
#### 9.1 FAB je schovaný, když je otevřená klávesnice

**ID:** `SYMBOL-d795b626d719287e` · **Volání `testWidgets`:** ř. 166 · **Callback:** `167–185` · **Skupina:** [`main.@group:1`](#symbol-03ccc54cfebfa686) · **Původní název:** `fab_schovany_kdyz_je_otevrena_klavesnice_2026_10_13`

**Příprava:** `addTearDown(tester.view.reset)`; [`_shell`](#symbol-1d90b4ec016cff56) se `Scaffold` s `TextField`; [`_pumpPar`](#symbol-33316cb75bf7de7a) po 3 snímcích; pak spodní odsazení pohledu 900 (klávesnice) a později `resetViewInsets`, vždy 10 snímků.

**Požadovaný assert contract:** Bez klávesnice je FAB (`u6_test_fab`) jednou; s klávesnicí není; po zavření je zase jednou.

**Meze:** Klávesnice je jen nastavené odsazení pohledu; skutečná hlavní obrazovka se nestaví (shell je napodobenina). Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

<a id="symbol-51be8da785d0b1bd"></a>
#### 9.2 Podstránka přes celou obrazovku zakryje FAB i lištu a vrátí výsledek

**ID:** `SYMBOL-51be8da785d0b1bd` · **Volání `testWidgets`:** ř. 190 · **Callback:** `191–228` · **Skupina:** [`main.@group:2`](#symbol-8e6b27a78a755cf4) · **Původní název:** `otevrit_pres_celou_obrazovku_zakryje_fab_a_vrati_vysledek_2026_10_13`

**Příprava:** [`_shell`](#symbol-1d90b4ec016cff56) se `Scaffold` s tlačítkem `otevrit`, které otevře podstránku přes `otevritPresCelouObrazovku` a uloží výsledek; podstránka má tlačítko `zavrit` s výsledkem `ulozeno`; [`_pumpPar`](#symbol-33316cb75bf7de7a).

**Požadovaný assert contract:** Po otevření je text `PODSTRANKA` jednou a FAB ani lišta (`u6_test_lista`) nejsou; po zavření je výsledek `ulozeno`, text `KOREN` jednou a FAB jednou.

**Meze:** Zkouší se jedna podstránka s textovým výsledkem. Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

<a id="symbol-cf072313022ad08c"></a>
#### 9.3 Asistent a nastavení otevřené z katalogu překryjí FAB; systémové Zpět vrací po krocích

**ID:** `SYMBOL-cf072313022ad08c` · **Volání `testWidgets`:** ř. 254 · **Callback:** `255–281` · **Skupina:** [`main.@group:2.@group:1`](#symbol-1af900cc368920ab) · **Původní název:** `asistent_a_nastaveni_prekryji_fab_2026_10_13`

**Příprava:** Příprava vnořené skupiny (`setUp`); [`_shell`](#symbol-1d90b4ec016cff56) s `MealsCatalogPage`; [`_pumpPar`](#symbol-33316cb75bf7de7a); klepnutí na `u5_katalog_zeptat_chatgpt` a `u5_asistent_do_nastaveni`; pak `handlePopRoute` po sobě.

**Požadovaný assert contract:** Nejdřív je FAB jednou; s asistentem je `AsistentPage` jednou a FAB ani lišta nejsou; v nastavení je [`ChatGptNastaveniPage`](../mobile/chatgpt-ui.md#symbol-e9e5beb90354b34e) a FAB není; po prvním Zpět nastavení zmizí a asistent je; po dalším Zpět asistent zmizí, katalog je jednou a FAB jednou.

**Meze:** Systémové Zpět simuluje binding testu; tlačítko zařízení se nepoužívá. Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

<a id="symbol-0ae6b6d561a64d73"></a>
#### 9.4 Import z AI otevřený z katalogu překryje FAB

**ID:** `SYMBOL-0ae6b6d561a64d73` · **Volání `testWidgets`:** ř. 283 · **Callback:** `283–292` · **Skupina:** [`main.@group:2.@group:1`](#symbol-1af900cc368920ab) · **Původní název:** `import_z_ai_prekryje_fab_2026_10_13`

**Příprava:** Příprava vnořené skupiny (`setUp`); [`_shell`](#symbol-1d90b4ec016cff56) s `MealsCatalogPage`; [`_pumpPar`](#symbol-33316cb75bf7de7a); klepnutí na `t2c_katalog_menu` a `t2c_menu_import`.

**Požadovaný assert contract:** [`MealCatalogImportPage`](../mobile/import-obrazovka.md#symbol-63a7de8ff7103959) je jednou a FAB není.

**Meze:** Lišta se v tomto případu nekontroluje. Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

<a id="symbol-1981d4c3ad4f5cb9"></a>
#### 9.5 Podstránky katalogu, asistenta a rychlého přidání jdou přes celou obrazovku

**ID:** `SYMBOL-1981d4c3ad4f5cb9` · **Volání `test`:** ř. 295 · **Callback:** `296–327` · **Skupina:** [`main.@group:2`](#symbol-8e6b27a78a755cf4) · **Původní název:** `vsechny_podstranky_katalogu_jdou_pres_celou_obrazovku_2026_10_13`

**Příprava:** Čtou se `meals_catalog_page.dart`, `asistent_page.dart`, `quick_add_page.dart` a `main_scaffold.dart` pod `lib/presentation`.

**Požadovaný assert contract:** Katalog neobsahuje `Navigator.push<` a obsahuje přesné zápisy `otevritPresCelouObrazovku<void>(` s detailem `FoodDetailPage` a `otevritPresCelouObrazovku<dynamic>(` s `const FoodSearchPage()` (včetně odsazení); asistent a rychlé přidání neobsahují `Navigator.push<`; hlavní obrazovka obsahuje `fabMimoKlavesnici(context, _Fab(`.

**Meze:** Textová kontrola se závislostí na odsazení; komentář ř. 297–298 uvádí, proč se detail a hledání hlídají jen zdrojem. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

<a id="symbol-64391b6ae28ea618"></a>
#### 9.6 Logo v uvítacím okně je čtverec 32 × 32

**ID:** `SYMBOL-64391b6ae28ea618` · **Volání `testWidgets`:** ř. 332 · **Callback:** `333–368` · **Skupina:** [`main.@group:3`](#symbol-0f6073b7f251b163) · **Původní název:** `logo_v_uvitacim_okne_je_ctverec_32_2026_10_13`

**Příprava:** [`_FakeSiwc`](#symbol-09c9a1e59c0a1ca8) s nastavením `uvitaniZobrazeno: false`; `MaterialApp` v češtině s tlačítkem `ukazat`, které zavolá `ukazatUvitaniJednou`; [`_pumpPar`](#symbol-33316cb75bf7de7a).

**Požadovaný assert contract:** Okno `u5_uvitani` je jednou; uvnitř [`ChatGptLogo`](../mobile/chatgpt-ui.md#symbol-e9793cbbdcf57b00) je jeden `CustomPaint` velikosti 32 × 32; nevznikla výjimka; po `u5_uvitani_ok` okno zmizí.

**Meze:** Kontroluje se velikost plátna, ne vykreslený tvar. Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

<a id="symbol-1598d2c8f3f9702c"></a>
#### 9.7 Painter loga má stejné měřítko ve vodorovné i svislé ose a je na středu

**ID:** `SYMBOL-1598d2c8f3f9702c` · **Volání `test`:** ř. 370 · **Callback:** `370–382` · **Skupina:** [`main.@group:3`](#symbol-0f6073b7f251b163) · **Původní název:** `painter_meritko_stejne_v_obou_osach_a_na_stred_2026_10_13`

**Příprava:** [`_ZaznamCanvas`](#symbol-f7b7793f6772ddea); `ChatGptLogoPainter` s černou barvou kreslí na plochu 64 × 32.

**Požadovaný assert contract:** Měřítko je zapsané jednou a jeho `dx` i `dy` je 32 / `kChatGptLogoViewBox` (tolerance 1e-9); součet posunů (`fold`) má `dx` 16 a `dy` 0 (tolerance 1e-9).

**Meze:** Kreslení cesty se nezaznamenává (`drawPath` nic nedělá). Vazba: případ ověřuje prvky uživatelského rozhraní a jejich rozložení; nejde o výpočet a volaný kód nemá CALC kartu.

### Vlastní pomocné definice a registrace

<a id="symbol-919479c5ce16a3c5"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-919479c5ce16a3c5` · **Umístění:** `46` · **Role:** atrapa nebo třída na oko

Atrapa `ApiClient` z balíku mocktail. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho helper [`_prazdneApi`](#symbol-d0d8407ee0a286ca).

<a id="symbol-09c9a1e59c0a1ca8"></a>
#### `_FakeSiwc`

**ID:** `SYMBOL-09c9a1e59c0a1ca8` · **Umístění:** `48–67` · **Role:** atrapa nebo třída na oko

Atrapa `SiwcSluzba`: stav vždy nepřihlášeno, nastavení asistenta v poli `nastaveni`, ukládání nic nedělá; ostatní členy přes `noSuchMethod`. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 9.6); dále registrace [`main.@group:2.@group:1.@setUp:1`](#symbol-89eb21a507177f03).

<a id="symbol-57fef04bd47c2580"></a>
#### `_FakeSiwc.stav`

**ID:** `SYMBOL-57fef04bd47c2580` · **Umístění:** `51–52` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-09c9a1e59c0a1ca8)

Vrátí stav nepřihlášeno.

<a id="symbol-8352328a3e963c65"></a>
#### `_FakeSiwc.nastaveniAsistenta`

**ID:** `SYMBOL-8352328a3e963c65` · **Umístění:** `54–55` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-09c9a1e59c0a1ca8)

Vrátí pole `nastaveni`.

<a id="symbol-1f7496751c24eddf"></a>
#### `_FakeSiwc.ulozitNastaveniAsistenta`

**ID:** `SYMBOL-1f7496751c24eddf` · **Umístění:** `57–63` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-09c9a1e59c0a1ca8)

Nic neuloží.

<a id="symbol-19288d5feca2a65d"></a>
#### `_FakeSiwc.noSuchMethod`

**ID:** `SYMBOL-19288d5feca2a65d` · **Umístění:** `65–66` · **Role:** člen třídy · **Vlastník:** [`_FakeSiwc`](#symbol-09c9a1e59c0a1ca8)

Předá ostatní členy rozhraní `super.noSuchMethod`.

<a id="symbol-50279268f23e06f8"></a>
#### `_FakeAsistent`

**ID:** `SYMBOL-50279268f23e06f8` · **Umístění:** `69–78` · **Role:** atrapa nebo třída na oko

Atrapa `AsistentKatalogu`: zbývá 300 dotazů, doba do dalšího dotazu `null`; ostatní členy přes `noSuchMethod`. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@group:1.@setUp:1`](#symbol-89eb21a507177f03).

<a id="symbol-370e91837dcd68ba"></a>
#### `_FakeAsistent.zbyvaDotazu`

**ID:** `SYMBOL-370e91837dcd68ba` · **Umístění:** `70–71` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-50279268f23e06f8)

Vrátí 300.

<a id="symbol-befd7168a0b0b8ff"></a>
#### `_FakeAsistent.casDoDalsihoDotazu`

**ID:** `SYMBOL-befd7168a0b0b8ff` · **Umístění:** `73–74` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-50279268f23e06f8)

Vrátí `null`.

<a id="symbol-93b884505841c25e"></a>
#### `_FakeAsistent.noSuchMethod`

**ID:** `SYMBOL-93b884505841c25e` · **Umístění:** `76–77` · **Role:** člen třídy · **Vlastník:** [`_FakeAsistent`](#symbol-50279268f23e06f8)

Předá ostatní členy rozhraní `super.noSuchMethod`.

<a id="symbol-d0d8407ee0a286ca"></a>
#### `_prazdneApi`

**ID:** `SYMBOL-d0d8407ee0a286ca` · **Umístění:** `80–96` · **Role:** pomocná definice

Vrátí atrapu [`_MockApiClient`](#symbol-919479c5ce16a3c5), jejíž `dio` má interceptor, který na požadavky odpoví stavem 200 a prázdným seznamem. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@group:1.@setUp:1`](#symbol-89eb21a507177f03).

<a id="symbol-1d90b4ec016cff56"></a>
#### `_shell`

**ID:** `SYMBOL-1d90b4ec016cff56` · **Umístění:** `101–130` · **Role:** pomocná definice

Doc komentář na ř. 101–102, deklarace na ř. 103: podle komentáře shell jako `MainScaffold`; postaví `MaterialApp` v češtině se `Scaffold`, jehož tělo je vlastní `Navigator` s kořenovou stránkou, FAB `u6_test_fab` je obalený přes [`fabMimoKlavesnici`](../mobile/chatgpt-ui.md#symbol-eb228b21a35f360e), umístění `centerDocked` a spodní lišta `u6_test_lista` má výšku 64. Podle výskytu jména ve zdroji ho používají 4 z 7 případů modulu (č. 9.1, 9.2, 9.3, 9.4).

<a id="symbol-33316cb75bf7de7a"></a>
#### `_pumpPar`

**ID:** `SYMBOL-33316cb75bf7de7a` · **Umístění:** `132–137` · **Role:** pomocná definice

Doc komentář na ř. 132, deklarace na ř. 133: pumpne zadaný počet snímků (výchozí 15) po 60 ms místo `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 9.1, 9.2, 9.3, 9.4, 9.6).

<a id="symbol-f7b7793f6772ddea"></a>
#### `_ZaznamCanvas`

**ID:** `SYMBOL-f7b7793f6772ddea` · **Umístění:** `139–161` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 139, deklarace na ř. 140: `Canvas`, který zapisuje posuny z `translate` a měřítka ze `scale`; `save`, `restore` a `drawPath` nic nedělají; ostatní přes `noSuchMethod`. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 9.7).

<a id="symbol-c0b8d07ba1cf50a1"></a>
#### `_ZaznamCanvas.translate`

**ID:** `SYMBOL-c0b8d07ba1cf50a1` · **Umístění:** `144–145` · **Role:** člen třídy · **Vlastník:** [`_ZaznamCanvas`](#symbol-f7b7793f6772ddea)

Zapíše posun.

<a id="symbol-9789c7dfc2c68a76"></a>
#### `_ZaznamCanvas.scale`

**ID:** `SYMBOL-9789c7dfc2c68a76` · **Umístění:** `147–148` · **Role:** člen třídy · **Vlastník:** [`_ZaznamCanvas`](#symbol-f7b7793f6772ddea)

Zapíše měřítko; bez svislé hodnoty použije vodorovnou.

<a id="symbol-1d5a06a346c406a7"></a>
#### `_ZaznamCanvas.save`

**ID:** `SYMBOL-1d5a06a346c406a7` · **Umístění:** `150–151` · **Role:** člen třídy · **Vlastník:** [`_ZaznamCanvas`](#symbol-f7b7793f6772ddea)

Nic nedělá.

<a id="symbol-03a5e374c9a0b8c2"></a>
#### `_ZaznamCanvas.restore`

**ID:** `SYMBOL-03a5e374c9a0b8c2` · **Umístění:** `153–154` · **Role:** člen třídy · **Vlastník:** [`_ZaznamCanvas`](#symbol-f7b7793f6772ddea)

Nic nedělá.

<a id="symbol-a5eb20804b358961"></a>
#### `_ZaznamCanvas.drawPath`

**ID:** `SYMBOL-a5eb20804b358961` · **Umístění:** `156–157` · **Role:** člen třídy · **Vlastník:** [`_ZaznamCanvas`](#symbol-f7b7793f6772ddea)

Nic nedělá.

<a id="symbol-c1d6f48b5501152a"></a>
#### `_ZaznamCanvas.noSuchMethod`

**ID:** `SYMBOL-c1d6f48b5501152a` · **Umístění:** `159–160` · **Role:** člen třídy · **Vlastník:** [`_ZaznamCanvas`](#symbol-f7b7793f6772ddea)

Předá ostatní členy rozhraní `super.noSuchMethod`.

<a id="symbol-758f05bc4aec0e82"></a>
#### `main`

**ID:** `SYMBOL-758f05bc4aec0e82` · **Umístění:** `163–384` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-03ccc54cfebfa686"></a>
#### `main.@group:1`

**ID:** `SYMBOL-03ccc54cfebfa686` · **Volání:** ř. 165 · **Umístění:** `165–186` · **Role:** registrační kořen

Skupina `U6-1 FAB a klávesnice` registruje 1 případ (č. 9.1).

<a id="symbol-8e6b27a78a755cf4"></a>
#### `main.@group:2`

**ID:** `SYMBOL-8e6b27a78a755cf4` · **Volání:** ř. 189 · **Umístění:** `189–328` · **Role:** registrační kořen

Skupina `U6-1 podstránky nad lištou a FABem` registruje 2 případy (č. 9.2, 9.5) a vnořenou skupinu [`z katalogu jídel`](#symbol-1af900cc368920ab).

<a id="symbol-1af900cc368920ab"></a>
#### `main.@group:2.@group:1`

**ID:** `SYMBOL-1af900cc368920ab` · **Volání:** ř. 230 · **Umístění:** `230–293` · **Role:** registrační kořen

Skupina `z katalogu jídel` registruje `setUp`, `tearDown` a 2 případy (č. 9.3, 9.4). Deklaruje pozdě nastavovanou databázi.

<a id="symbol-89eb21a507177f03"></a>
#### `main.@group:2.@group:1.@setUp:1`

**ID:** `SYMBOL-89eb21a507177f03` · **Volání:** ř. 233 · **Umístění:** `233–247` · **Role:** registrační kořen

Před každým případem vnořené skupiny nastaví prázdné předvolby, založí databázi v paměti, resetuje `GetIt` a zaregistruje databázi, [`_prazdneApi`](#symbol-d0d8407ee0a286ca) jako `ApiClient`, [`_FakeSiwc`](#symbol-09c9a1e59c0a1ca8) a [`_FakeAsistent`](#symbol-50279268f23e06f8).

<a id="symbol-6e922678fd2eb1e4"></a>
#### `main.@group:2.@group:1.@tearDown:1`

**ID:** `SYMBOL-6e922678fd2eb1e4` · **Volání:** ř. 249 · **Umístění:** `249–252` · **Role:** registrační kořen

Po každém případu vnořené skupiny resetuje `GetIt` a zavře databázi.

<a id="symbol-0f6073b7f251b163"></a>
#### `main.@group:3`

**ID:** `SYMBOL-0f6073b7f251b163` · **Volání:** ř. 331 · **Umístění:** `331–383` · **Role:** registrační kořen

Skupina `U6-2 logo ChatGPT nezkreslené` registruje 2 případy (č. 9.6, 9.7).

## Modul 10: `u7_pa4_retry_vymeny_pera_2026_10_15_test.dart`

**Zdroj:** `mobile/test/presentation/u7_pa4_retry_vymeny_pera_2026_10_15_test.dart`

Hlavička souboru (ř. 1–12) popisuje PA-4 / U7-3: „Zkusit znovu“ po selhaném odečtu náplně ze zásob má odečíst stejnou zásobu jako první pokus; věty o stavu „dřív“ a „dnes“ jsou historické. Podle hlavičky se dávka ani výpočet nemění, jen odečet zásob. Případ výběru volá čistou funkci [`zasobaProOdecetNaplne`](../mobile/inzulinova-pera-stranka.md#symbol-59a66d60bff770ad); statická kontrola čte zdroj stránky per přes [`_zdroj`](#symbol-a1ab1a8ad9d6974d).

### Dohledatelné test cases

<a id="symbol-fde9181079d77fa9"></a>
#### 10.1 Pro odečet náplně se vybere první zásoba inzulinu stejného typu

**ID:** `SYMBOL-fde9181079d77fa9` · **Volání `test`:** ř. 24 · **Callback:** `24–35` · **Skupina:** [`main.@group:1`](#symbol-84d682e00babd7ff) · **Původní název:** `první zásoba inzulinu se stejným typem`

**Příprava:** Zásoby: jehly (ID 5), inzulin `long` (ID 7) a inzulin `rapid` (ID 11 a 12).

**Požadovaný assert contract:** `zasobaProOdecetNaplne` vrátí pro `rapid` 11, pro `long` 7, pro `mix` `null` a pro prázdný seznam `null`.

**Meze:** Pořadí zásob je pevné; změna seznamu mezi pokusy z hlavičky se tu nezkouší. Vazba: výběr zásoby pro odečet náplně; přijaté karty stránky per (uložení úpravy, zobrazení náplně) tento symbol nepokrývají a dávka se nepočítá.

<a id="symbol-619d78ffa221b7d1"></a>
#### 10.2 Opakovaný odečet nese ID zásoby z prvního pokusu (statická kontrola)

**ID:** `SYMBOL-619d78ffa221b7d1` · **Volání `test`:** ř. 37 · **Callback:** `38–55` · **Skupina:** [`main.@group:1`](#symbol-84d682e00babd7ff) · **Původní název:** `⭐ retry nese supplyId z prvního pokusu (statická kontrola zdrojáku)`

**Příprava:** Čte se `lib/presentation/pages/insulin/insulin_pens_page.dart` přes [`_zdroj`](#symbol-a1ab1a8ad9d6974d); najde se pozice `label: l10n.suppliesRetry`.

**Požadovaný assert contract:** Pozice je větší než 0 a následujících 500 znaků obsahuje `klic: idempotencyKey,` a `supplyId: odecitanaZasoba,`; text obsahuje výběr `odecitanaZasoba ??` a na dalším řádku `zasobaProOdecetNaplne(await repo.list(), insulinType)` (včetně odsazení) a neobsahuje `candidates.first`.

**Meze:** Textová kontrola v okně pevné délky; opakování se nespouští a server se nevolá. Vazba: případ čte zdrojový soubor jako text; kód se nevolá a nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-a1ab1a8ad9d6974d"></a>
#### `_zdroj`

**ID:** `SYMBOL-a1ab1a8ad9d6974d` · **Umístění:** `18–20` · **Role:** pomocná definice

Doc komentář na ř. 18, deklarace na ř. 19: přečte soubor po řádcích, ořízne je vpravo a spojí znakem nového řádku (nezávisle na koncích řádků). Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 10.2).

<a id="symbol-00ba8895e28e53ff"></a>
#### `main`

**ID:** `SYMBOL-00ba8895e28e53ff` · **Umístění:** `22–57` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-84d682e00babd7ff"></a>
#### `main.@group:1`

**ID:** `SYMBOL-84d682e00babd7ff` · **Volání:** ř. 23 · **Umístění:** `23–56` · **Role:** registrační kořen

Skupina `PA-4 — výběr zásoby pro odečet náplně` registruje 2 případy (č. 10.1, 10.2).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, jinak registrace; jiná closure vlastníkem není (closure uvnitř closure má vlastníka jako její nejbližší předek, který closure není). Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř bezprostředně obalující identity v kvalifikovaném jménu. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-11615dc99060960c"></a>`SYMBOL-11615dc99060960c` · 99–100 | `main.@group:2.@testWidgets:1.@nacti:1`, funkce `nacti` | [případ 1.5 `main.@group:2.@testWidgets:1`](#symbol-7d16769f8f111bbd) | Vrátí `KontaktVysledek` se stavem `nastaven` a syntetickou adresou. |
| <a id="symbol-1111266ea3d7eaa1"></a>`SYMBOL-1111266ea3d7eaa1` · 109 | `main.@group:2.@testWidgets:2.@nacti:1`, funkce `nacti` | [případ 1.6 `main.@group:2.@testWidgets:2`](#symbol-0ae0f8fc7d77936a) | Vrátí `KontaktVysledek` se stavem `nenastaven`. |
| <a id="symbol-ca2cd232cdf88e12"></a>`SYMBOL-ca2cd232cdf88e12` · 119 | `main.@group:2.@testWidgets:3.@nacti:1`, funkce `nacti` | [případ 1.7 `main.@group:2.@testWidgets:3`](#symbol-015571d588ff391e) | Vrátí `KontaktVysledek` se stavem `nedostupny`. |
| <a id="symbol-676d0f34f7bce4bb"></a>`SYMBOL-676d0f34f7bce4bb` · 130 | `main.@test:1.@where:1`, filtr `where` | [případ 1.8 `main.@test:1`](#symbol-66224aa46dee54d0) | Ponechá soubory, jejichž cesta končí `.dart`. |
| <a id="symbol-d23e889dfd896076"></a>`SYMBOL-d23e889dfd896076` · 266–279 | `main.@group:3.@setUp:1.@when:1`, callback `when` | [registrace `main.@group:3.@setUp:1`](#symbol-68a692881257c02b) | Volání `api.suggest` se všemi pojmenovanými argumenty jako `any(named: …)`. |
| <a id="symbol-3b1f981cf29eb6b1"></a>`SYMBOL-3b1f981cf29eb6b1` · 280 | `main.@group:3.@setUp:1.@thenAnswer:1`, callback `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-68a692881257c02b) | Vrátí `BolusSuggestionResponse.fromJson` z [`main.@group:3.json`](#symbol-09d82d3ba985209e). |
| <a id="symbol-2aafd89879bb1f45"></a>`SYMBOL-2aafd89879bb1f45` · 312 | `main.@group:3.@testWidgets:1.@runAsync:1`, callback `runAsync` | [případ 2.6 `main.@group:3.@testWidgets:1`](#symbol-2f65401ac6eff9e7) | Spustí `cubit.loadSuggestion` s jídlem 1, 1 porcí a 70 g sacharidů. |
| <a id="symbol-205402e110263e8c"></a>`SYMBOL-205402e110263e8c` · 327 | `main.@group:3.@testWidgets:1.@onConfirm:1`, callback `onConfirm` | [případ 2.6 `main.@group:3.@testWidgets:1`](#symbol-2f65401ac6eff9e7) | Prázdné potvrzení karty. |
| <a id="symbol-2acf382a12849c8e"></a>`SYMBOL-2acf382a12849c8e` · 328 | `main.@group:3.@testWidgets:1.@onCancel:1`, callback `onCancel` | [případ 2.6 `main.@group:3.@testWidgets:1`](#symbol-2f65401ac6eff9e7) | Prázdné zrušení karty. |
| <a id="symbol-76abfde759b6d067"></a>`SYMBOL-76abfde759b6d067` · 38 | `_skutecneDefinice.@zavriList:1`, callback `zavriList` | [helper `_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) | Zapíše `zavri`. |
| <a id="symbol-cbb23cc621ef5250"></a>`SYMBOL-cbb23cc621ef5250` · 39 | `_skutecneDefinice.@otevriHypo:1`, callback `otevriHypo` | [helper `_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) | Asynchronně zapíše `hypo`. |
| <a id="symbol-b16a9fbb58765277"></a>`SYMBOL-b16a9fbb58765277` · 40 | `_skutecneDefinice.@otevriPero:1`, callback `otevriPero` | [helper `_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) | Asynchronně zapíše `pero`. |
| <a id="symbol-80bc52fbb3f4f3af"></a>`SYMBOL-80bc52fbb3f4f3af` · 41 | `_skutecneDefinice.@otevriTrasu:1`, callback `otevriTrasu` | [helper `_skutecneDefinice`](#symbol-91ba5fc2d17dcdd2) | Zapíše `trasa:` a předanou cestu. |
| <a id="symbol-8554f4070dc05a05"></a>`SYMBOL-8554f4070dc05a05` · 62 | `_pumpSheet.@onZmena:1`, callback `onZmena` | [helper `_pumpSheet`](#symbol-93e5427ae76016a9) | Prázdná reakce na změnu rozvržení. |
| <a id="symbol-f4629a4f0f45f703"></a>`SYMBOL-f4629a4f0f45f703` · 74 | `main.@group:1.@test:1.@map:1`, projekce `map` | [případ 3.1 `main.@group:1.@test:1`](#symbol-8d2194e86ddde4d7) | Z definice vezme `id`. |
| <a id="symbol-a4d2fab92f4d6647"></a>`SYMBOL-a4d2fab92f4d6647` · 95 | `main.@group:1.@test:2.@firstWhere:1`, hledání `firstWhere` | [případ 3.2 `main.@group:1.@test:2`](#symbol-889d74ee44cc95e8) | Najde definici s ID z tabulky. |
| <a id="symbol-61953aabb3c5a05a"></a>`SYMBOL-61953aabb3c5a05a` · 124 | `main.@group:1.@testWidgets:1.@where:1`, filtr `where` | [případ 3.4 `main.@group:1.@testWidgets:1`](#symbol-6800c5e7f87737af) | Vynechá definice tlaku a korekce. |
| <a id="symbol-0feae9ff8f0ae3a1"></a>`SYMBOL-0feae9ff8f0ae3a1` · 80–95 | `main.@group:1.@testWidgets:1.@builder:1`, callback `builder` | [případ 4.3 `main.@group:1.@testWidgets:1`](#symbol-beb3371f002f71bd) | Postaví `MaterialApp` s aktuálním jazykem z `ValueNotifier`, delegáty lokalizací a `Scaffold` s `Builder`. |
| <a id="symbol-b6739a6ee489793f"></a>`SYMBOL-b6739a6ee489793f` · 86–92 | `main.@group:1.@testWidgets:1.@builder:1.@builder:1`, callback `builder` | [případ 4.3 `main.@group:1.@testWidgets:1`](#symbol-beb3371f002f71bd) | Vrátí `Text` s nápovědou `addPenThresholdHintText` pro `lowData` a lokalizace z kontextu, jinak prázdný text. |
| <a id="symbol-1a48ea5a48b43a1e"></a>`SYMBOL-1a48ea5a48b43a1e` · 157–161 | `main.@group:3.pumpni.@builder:1`, callback `builder` | [helper `main.@group:3.pumpni`](#symbol-9f11d1a9f7cf4e57) | Vrátí `tirBarStatistik` se statistikami skupiny, `null` a lokalizacemi z kontextu. |
| <a id="symbol-430d6a381e80b382"></a>`SYMBOL-430d6a381e80b382` · 136 | `_nalezy.@map:1`, projekce `map` | [helper `_nalezy`](#symbol-55f5243e04a2dc73) | Z nálezu slova tykání vezme text shody. |
| <a id="symbol-e70746cbd53671f5"></a>`SYMBOL-e70746cbd53671f5` · 139 | `_nalezy.@map:2`, projekce `map` | [helper `_nalezy`](#symbol-55f5243e04a2dc73) | Z nálezu tvaru druhé osoby vezme text shody. |
| <a id="symbol-640b9209d6c2e773"></a>`SYMBOL-640b9209d6c2e773` · 140 | `_nalezy.@where:1`, filtr `where` | [helper `_nalezy`](#symbol-55f5243e04a2dc73) | Vynechá výjimky ze seznamu `_vyjimky2os` (porovnání malými písmeny). |
| <a id="symbol-2f8d0d93fc744d59"></a>`SYMBOL-2f8d0d93fc744d59` · 141 | `_nalezy.@map:3`, projekce `map` | [helper `_nalezy`](#symbol-55f5243e04a2dc73) | Z rodového tvaru vezme text shody. |
| <a id="symbol-af4b0540330824ba"></a>`SYMBOL-af4b0540330824ba` · 142 | `_nalezy.@map:4`, projekce `map` | [helper `_nalezy`](#symbol-55f5243e04a2dc73) | Z tvaru „jste … l“ vezme text shody. |
| <a id="symbol-e50be8995280e7e3"></a>`SYMBOL-e50be8995280e7e3` · 260 | `main.@group:3.@test:2.@where:1`, filtr `where` | [případ 6.7 `main.@group:3.@test:2`](#symbol-0d3004df2ca50fa0) | Ponechá řádky, které po odsazení nezačínají `//`. |
| <a id="symbol-46b250703c5110df"></a>`SYMBOL-46b250703c5110df` · 221–227 | `_prazdneApi.@onRequest:1`, callback `onRequest` | [helper `_prazdneApi`](#symbol-14346b167d9e95ee) | Na požadavek odpoví `Response` se stavem 200 a prázdným seznamem. |
| <a id="symbol-08d02bf0238e9d55"></a>`SYMBOL-08d02bf0238e9d55` · 231 | `_prazdneApi.@when:1`, callback `when` | [helper `_prazdneApi`](#symbol-14346b167d9e95ee) | Volání `api.dio` pro nastavení odpovědi atrapy. |
| <a id="symbol-b5d4f0ca4235d414"></a>`SYMBOL-b5d4f0ca4235d414` · 413 | `main.@group:3.@testWidgets:5.@otevritOdkaz:1`, funkce `otevritOdkaz` | [případ 7.11 `main.@group:3.@testWidgets:5`](#symbol-b0c2c6c73db9b16a) | Vrátí `true`. |
| <a id="symbol-b213bae4960709ae"></a>`SYMBOL-b213bae4960709ae` · 456–469 | `main.@group:4.@testWidgets:1.@builder:1`, callback `builder` | [případ 7.12 `main.@group:4.@testWidgets:1`](#symbol-26495a52302bb05b) | Postaví `TextButton` s klíčem `spoustec`. |
| <a id="symbol-4472e3e6e690922b"></a>`SYMBOL-4472e3e6e690922b` · 458–467 | `main.@group:4.@testWidgets:1.@builder:1.@onPressed:1`, callback `onPressed` | [případ 7.12 `main.@group:4.@testWidgets:1`](#symbol-26495a52302bb05b) | Zapíše do výsledků návratovou hodnotu `ukazatUvitaniJednou` s kontextem, atrapou a funkcí `otevrit`. |
| <a id="symbol-9ddd11c940db3334"></a>`SYMBOL-9ddd11c940db3334` · 462–465 | `main.@group:4.@testWidgets:1.@builder:1.@onPressed:1.@otevrit:1`, funkce `otevrit` | [případ 7.12 `main.@group:4.@testWidgets:1`](#symbol-26495a52302bb05b) | Zapíše adresu a vrátí `true`. |
| <a id="symbol-2be1824778da9dc7"></a>`SYMBOL-2be1824778da9dc7` · 501 | `main.@group:5.@testWidgets:1.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.13 `main.@group:5.@testWidgets:1`](#symbol-01e714d4dc80e9d4) | Vrátí [`_navrh`](#symbol-667473126096c51a) s položkou `X`. |
| <a id="symbol-eecbd8b433dbc025"></a>`SYMBOL-eecbd8b433dbc025` · 508–511 | `main.@group:5.@testWidgets:1.@otevritPrihlaseni:1`, funkce `otevritPrihlaseni` | [případ 7.13 `main.@group:5.@testWidgets:1`](#symbol-01e714d4dc80e9d4) | Zvýší počítadlo a nastaví stav atrapy na `_prihlasen`. |
| <a id="symbol-231131c63efa1ea1"></a>`SYMBOL-231131c63efa1ea1` · 531–534 | `main.@group:5.@testWidgets:2.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.14 `main.@group:5.@testWidgets:2`](#symbol-1464791734d6c159) | Zavolá `priTextu` s textem `Hledám…` a vrátí [`_navrh`](#symbol-667473126096c51a) `Snickers`. |
| <a id="symbol-c24e5373c07c9f3a"></a>`SYMBOL-c24e5373c07c9f3a` · 541 | `main.@group:5.@testWidgets:2.@otevritNahled:1`, funkce `otevritNahled` | [případ 7.14 `main.@group:5.@testWidgets:2`](#symbol-1464791734d6c159) | Zapíše předaný návrh do seznamu náhledů. |
| <a id="symbol-045b5296b4363156"></a>`SYMBOL-045b5296b4363156` · 579–583 | `main.@group:5.@testWidgets:3.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.15 `main.@group:5.@testWidgets:3`](#symbol-7cd4ba6eb37ed3ce) | Zavolá `priTextu`, počká na zrušení a vyhodí `AsistentChyba` s důvodem `zruseno`. |
| <a id="symbol-c2691c61664b18f7"></a>`SYMBOL-c2691c61664b18f7` · 608 | `main.@group:5.@testWidgets:4.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.16 `main.@group:5.@testWidgets:4`](#symbol-2a97eec942e79cc3) | Vrátí [`_navrh`](#symbol-667473126096c51a) s položkou `X`. |
| <a id="symbol-94396f9f5816890d"></a>`SYMBOL-94396f9f5816890d` · 635–644 | `main.@group:5.@testWidgets:5.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.17 `main.@group:5.@testWidgets:5`](#symbol-05e0ae9672b12c03) | Při prvním pokusu vyhodí `AsistentChyba` s důvodem `limitPlanu` a ID požadavku, jinak vrátí odpověď `Upřesněte porci.` |
| <a id="symbol-491e7d4497f15afa"></a>`SYMBOL-491e7d4497f15afa` · 651–654 | `main.@group:5.@testWidgets:5.@otevritOdkaz:1`, funkce `otevritOdkaz` | [případ 7.17 `main.@group:5.@testWidgets:5`](#symbol-05e0ae9672b12c03) | Zapíše adresu a vrátí `true`. |
| <a id="symbol-947af90b3e79c1ac"></a>`SYMBOL-947af90b3e79c1ac` · 684–685 | `main.@group:5.@testWidgets:6.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.18 `main.@group:5.@testWidgets:6`](#symbol-a37e8e2bb167db8c) | Vyhodí `AsistentChyba` s důvodem `prihlaseniNeplati`. |
| <a id="symbol-6e8adfa0e8905288"></a>`SYMBOL-6e8adfa0e8905288` · 693 | `main.@group:5.@testWidgets:6.@otevritPrihlaseni:1`, funkce `otevritPrihlaseni` | [případ 7.18 `main.@group:5.@testWidgets:6`](#symbol-a37e8e2bb167db8c) | Zvýší počítadlo přihlášení. |
| <a id="symbol-07da6e36dd0472ca"></a>`SYMBOL-07da6e36dd0472ca` · 715–719 | `main.@group:5.@testWidgets:7.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.19 `main.@group:5.@testWidgets:7`](#symbol-9736d09b4214b934) | Vrátí odpověď `Jakou porci?` s příznakem `webSearchNedostupny`. |
| <a id="symbol-471088e6230022b8"></a>`SYMBOL-471088e6230022b8` · 762 | `main.@group:6.@testWidgets:1.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.20 `main.@group:6.@testWidgets:1`](#symbol-536fb3f3d0c7ee9e) | Vrátí [`_navrh`](#symbol-667473126096c51a) s položkou `X`. |
| <a id="symbol-fab1372aad7e217c"></a>`SYMBOL-fab1372aad7e217c` · 787 | `main.@group:6.@testWidgets:2.@_FakeAsistent:1`, funkce odpovědí pro `_FakeAsistent` | [případ 7.21 `main.@group:6.@testWidgets:2`](#symbol-aea90a7b632aa07d) | Vrátí [`_navrh`](#symbol-667473126096c51a) `Snickers`. |
| <a id="symbol-de598cdb224a0b34"></a>`SYMBOL-de598cdb224a0b34` · 801 | `main.@group:6.@testWidgets:2.@runAsync:1`, callback `runAsync` | [případ 7.21 `main.@group:6.@testWidgets:2`](#symbol-aea90a7b632aa07d) | Počká skutečných 100 ms. |
| <a id="symbol-d97f47c349701f0c"></a>`SYMBOL-d97f47c349701f0c` · 150–153 | `main.@group:1.@testWidgets:1.@vybratFotku:1`, funkce `vybratFotku` | [případ 8.1 `main.@group:1.@testWidgets:1`](#symbol-fa348b24ce7eb3b3) | Zapíše zdroj a vrátí `null` (zrušený výběr). |
| <a id="symbol-4531741312059ec4"></a>`SYMBOL-4531741312059ec4` · 180 | `main.@group:1.@testWidgets:2.@vybratFotku:1`, funkce `vybratFotku` | [případ 8.2 `main.@group:1.@testWidgets:2`](#symbol-dabbc4f4ed6dade1) | Vrátí [`_jpeg`](#symbol-524770de4a8e4c86). |
| <a id="symbol-d4c370d787d68c99"></a>`SYMBOL-d4c370d787d68c99` · 213 | `main.@group:1.@testWidgets:3.@vybratFotku:1`, funkce `vybratFotku` | [případ 8.3 `main.@group:1.@testWidgets:3`](#symbol-98081433d90cd3f4) | Vrátí připravené bajty `foto`. |
| <a id="symbol-070f39e2d14112ea"></a>`SYMBOL-070f39e2d14112ea` · 272 | `main.@group:1.@testWidgets:5.@vybratFotku:1`, funkce `vybratFotku` | [případ 8.5 `main.@group:1.@testWidgets:5`](#symbol-c96c0b81f0a5dd5f) | Vrátí bajty PNG. |
| <a id="symbol-5e49240d6b57d959"></a>`SYMBOL-5e49240d6b57d959` · 273–276 | `main.@group:1.@testWidgets:5.@prevestFotku:1`, funkce `prevestFotku` | [případ 8.5 `main.@group:1.@testWidgets:5`](#symbol-c96c0b81f0a5dd5f) | Zvýší počet převodů a vrátí `null`. |
| <a id="symbol-4f4e906086d7938c"></a>`SYMBOL-4f4e906086d7938c` · 304 | `main.@group:1.@testWidgets:6.@vybratFotku:1`, funkce `vybratFotku` | [případ 8.6 `main.@group:1.@testWidgets:6`](#symbol-b7a5744129a52406) | Vrátí bajty HEIC. |
| <a id="symbol-c8cfb4a158e86a28"></a>`SYMBOL-c8cfb4a158e86a28` · 305–309 | `main.@group:1.@testWidgets:6.@prevestFotku:1`, funkce `prevestFotku` | [případ 8.6 `main.@group:1.@testWidgets:6`](#symbol-b7a5744129a52406) | Ověří, že dostala bajty HEIC, zapíše požadovanou stranu a vrátí bajty PNG. |
| <a id="symbol-006352c9e5065762"></a>`SYMBOL-006352c9e5065762` · 337 | `main.@group:1.@testWidgets:7.@vybratFotku:1`, funkce `vybratFotku` | [případ 8.7 `main.@group:1.@testWidgets:7`](#symbol-7e6e565585f8a423) | Vrátí 4 bajty, které nejsou obrázkem. |
| <a id="symbol-6d0f296659173f17"></a>`SYMBOL-6d0f296659173f17` · 338 | `main.@group:1.@testWidgets:7.@prevestFotku:1`, funkce `prevestFotku` | [případ 8.7 `main.@group:1.@testWidgets:7`](#symbol-7e6e565585f8a423) | Vrátí `null` (převod selhal). |
| <a id="symbol-e8b62ddee50c7ef0"></a>`SYMBOL-e8b62ddee50c7ef0` · 365–366 | `main.@group:1.@testWidgets:8.@vybratFotku:1`, funkce `vybratFotku` | [případ 8.8 `main.@group:1.@testWidgets:8`](#symbol-8e1890037241e50d) | Vyhodí `PlatformException` s kódem `camera_access_denied`. |
| <a id="symbol-6cb1671f8954dd2f"></a>`SYMBOL-6cb1671f8954dd2f` · 84–90 | `_prazdneApi.@onRequest:1`, callback `onRequest` | [helper `_prazdneApi`](#symbol-d0d8407ee0a286ca) | Na požadavek odpoví `Response` se stavem 200 a prázdným seznamem. |
| <a id="symbol-2638dac72392bc95"></a>`SYMBOL-2638dac72392bc95` · 94 | `_prazdneApi.@when:1`, callback `when` | [helper `_prazdneApi`](#symbol-d0d8407ee0a286ca) | Volání `api.dio` pro nastavení odpovědi atrapy. |
| <a id="symbol-cd2533bbab9a7f07"></a>`SYMBOL-cd2533bbab9a7f07` · 108–128 | `_shell.@builder:1`, callback `builder` | [helper `_shell`](#symbol-1d90b4ec016cff56) | Postaví `Scaffold` s vlastním navigátorem, FAB a spodní lištou. |
| <a id="symbol-6b7c89a2840529f3"></a>`SYMBOL-6b7c89a2840529f3` · 110–111 | `_shell.@builder:1.@onGenerateRoute:1`, callback `onGenerateRoute` | [helper `_shell`](#symbol-1d90b4ec016cff56) | Vrátí `MaterialPageRoute` s kořenovou stránkou. |
| <a id="symbol-133ce21eb79089a8"></a>`SYMBOL-133ce21eb79089a8` · 111 | `_shell.@builder:1.@onGenerateRoute:1.@builder:1`, callback `builder` | [helper `_shell`](#symbol-1d90b4ec016cff56) | Vrátí kořenovou stránku. |
| <a id="symbol-0b0ed8a49de895e5"></a>`SYMBOL-0b0ed8a49de895e5` · 117 | `_shell.@builder:1.@onPressed:1`, callback `onPressed` | [helper `_shell`](#symbol-1d90b4ec016cff56) | Prázdná akce FAB. |
| <a id="symbol-1d53bd30749db9b1"></a>`SYMBOL-1d53bd30749db9b1` · 197–212 | `main.@group:2.@testWidgets:1.@builder:1`, callback `builder` | [případ 9.2 `main.@group:2.@testWidgets:1`](#symbol-51be8da785d0b1bd) | Postaví tlačítko `otevrit`. |
| <a id="symbol-edcb432e5ac25ae5"></a>`SYMBOL-edcb432e5ac25ae5` · 199–210 | `main.@group:2.@testWidgets:1.@builder:1.@onPressed:1`, callback `onPressed` | [případ 9.2 `main.@group:2.@testWidgets:1`](#symbol-51be8da785d0b1bd) | Otevře podstránku přes `otevritPresCelouObrazovku` a uloží výsledek. |
| <a id="symbol-f010172623dd2209"></a>`SYMBOL-f010172623dd2209` · 202–208 | `main.@group:2.@testWidgets:1.@builder:1.@onPressed:1.@otevritPresCelouObrazovku:1`, stavitel podstránky pro `otevritPresCelouObrazovku` | [případ 9.2 `main.@group:2.@testWidgets:1`](#symbol-51be8da785d0b1bd) | Postaví podstránku s tlačítkem `zavrit`. |
| <a id="symbol-99d629f82e7656d5"></a>`SYMBOL-99d629f82e7656d5` · 205 | `main.@group:2.@testWidgets:1.@builder:1.@onPressed:1.@otevritPresCelouObrazovku:1.@onPressed:1`, callback `onPressed` | [případ 9.2 `main.@group:2.@testWidgets:1`](#symbol-51be8da785d0b1bd) | Zavře podstránku s výsledkem `ulozeno`. |
| <a id="symbol-7a3302d9a10ddfb5"></a>`SYMBOL-7a3302d9a10ddfb5` · 345–351 | `main.@group:3.@testWidgets:1.@builder:1`, callback `builder` | [případ 9.6 `main.@group:3.@testWidgets:1`](#symbol-64391b6ae28ea618) | Postaví `Scaffold` s tlačítkem `ukazat`. |
| <a id="symbol-68dc5ac90c3f457d"></a>`SYMBOL-68dc5ac90c3f457d` · 348 | `main.@group:3.@testWidgets:1.@builder:1.@onPressed:1`, callback `onPressed` | [případ 9.6 `main.@group:3.@testWidgets:1`](#symbol-64391b6ae28ea618) | Zavolá `ukazatUvitaniJednou` s kontextem a atrapou. |
| <a id="symbol-0b73af7b61c4b7cc"></a>`SYMBOL-0b73af7b61c4b7cc` · 379 | `main.@group:3.@test:1.@fold:1`, akumulace `fold` | [případ 9.7 `main.@group:3.@test:1`](#symbol-1598d2c8f3f9702c) | Sečte posuny. |
| <a id="symbol-7f249ea617461072"></a>`SYMBOL-7f249ea617461072` · 20 | `_zdroj.@map:1`, projekce `map` | [helper `_zdroj`](#symbol-a1ab1a8ad9d6974d) | Ořízne bílé znaky na konci řádku. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „beze změny“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů ověřuje zdroj aplikace, lokalizace, manifest a skript jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky a komentáře o rozhodnutích a stavu před opravou („dnes padá“, „dřív“, „spadne“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 2, 6, 7 a 8 se liší od zmrazeného pinu; posunuté rozsahy mají jen moduly 2 a 6 (zmrazený rozsah je u dotčených identit uveden jako historie). Přiřazení všech 308 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: soubory pod `lib/` (výčty v případech 1.8 a 5.4 a jednotlivé soubory statických kontrol), lokalizace `lib/l10n`, `tool/l10n_gen.py` a `android/app/src/main/AndroidManifest.xml`. Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference (jen pro rozhodnutí o vazbě CALC se ověřilo, že `loadSuggestion` volá výběr glykémie a obrazovka asistenta skládá dobu čekání přes `textDoby`). Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
