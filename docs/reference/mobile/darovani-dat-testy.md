# Zdrojové testy mobilního darování

[Uživatelský postup](../../uzivatel/darovani-dat.md) · [Technický tok](../../technika/darovani-dat-mobil.md)

Tato reference popisuje 139 jednotlivých definic a 28 doplňkových polí. Přesné hlavičky pocházejí z jediného pasivního AST průchodu. Všechny významy vznikly čtením celých zdrojů; žádný zdroj aplikace nebo test nebyl při tvorbě dokumentace vykonán. Pole mají vlastní místní FIELD identitu a nepočítají se znovu jako raw definice.

- [Datové modely a REST klient darování](darovani-dat-modely-a-api.md)
- [Řízení stavu a trezor odvolacího kódu](darovani-dat-rizeni.md)
- [Hlavní stránka a změna nastavení darování](darovani-dat-stranka.md)
- [Sedmikrokový průvodce darováním](darovani-dat-pruvodce.md)
- [Texty, kategorie a karta odvolacího kódu](darovani-dat-komponenty.md)

Aktualizace 26. října 2026 se týká pouze celého souboru odvolání (32 jednotek, osm scénářů, osm polí). Změna helperu používá scrollUntilVisible; staré výsledky se na nový SHA nepřenášejí. Ostatní testové moduly této reference se nepřebírají znovu.

Od 13. 11. 2026 přibylo 42 definic testu přijímací schránky `darovani_schranka_2026_10_25_test.dart` (oddíl Test přijímací schránky a dokumentů níže); reference tak popisuje 187 jednotlivých definic. Commit `f438c1f66` (13. 11. 2026; v revizi zdroje vydaného APK 1.46.1+61) přidal test odeslaného balíčku `darovani_odeslany_balicek_2026_11_13_test.dart` se šesti identitami (oddíl Test odeslaného balíčku níže) a upravil [`darovani_metadata_2026_10_25_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-65fd9e424143cfb6): balíček `sent` podle něj už není ke stažení. Test metadat v této referenci vlastní identity nemá. Nový test RUN10 `run10_darovani_menu_bez_fabu_2026_11_13_test.dart` (16 identit, darování v Menu a průvodce bez plovoucího tlačítka) má karty na stránce [vazeb darování](darovani-dat-vazby.md#symbol-2e33243ee83276c9).

## Jednotlivé definice

<a id="symbol-b16eb126137fc7e8"></a>
### `_Http`

**ID:** `SYMBOL-b16eb126137fc7e8` · **Druh:** class · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:20–50`

```dart
class _Http implements HttpClientAdapter
```

**Účel:** Nahradí Dio HTTP transport scénářovou funkcí.

**Vstupy:** route a seznam volani.

**Výstup:** HttpClientAdapter.

**Postup:** Fetch zaznamená RequestOptions a z trojice vyrobí ResponseBody; close je prázdné.

**Vedlejší účinky:** Při případném spuštění mění pouze výslovně popsanou testovací náhradu.

**Chyby a meze:** Náhrada v testu nedokazuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka daného testového souboru.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-7961cbdd35452abf"></a>
### `_Http.new`

**ID:** `SYMBOL-7961cbdd35452abf` · **Druh:** constructor · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:21–21`

```dart
_Http(this.route)
```

**Účel:** Převezme konkrétní trasovací funkci transportu.

**Vstupy:** route.

**Výstup:** _Http.

**Postup:** Přiřadí route; volani začíná prázdné.

**Vedlejší účinky:** Při případném spuštění mění pouze výslovně popsanou testovací náhradu.

**Chyby a meze:** Náhrada v testu nedokazuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka daného testového souboru.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-d5597873dbe02efd"></a>
### `_Http.fetch`

**ID:** `SYMBOL-d5597873dbe02efd` · **Druh:** method · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:27–46`

```dart
Future<ResponseBody> fetch(
    RequestOptions options,
    Stream<Uint8List>? requestStream,
    Future<void>? cancelFuture,
  )
```

**Účel:** Simuluje odpověď transportu a zaznamená požadavek.

**Vstupy:** options, requestStream?, cancelFuture?.

**Výstup:** `Future<ResponseBody>`.

**Postup:** Přidá options, zavolá route; `List<int>` vrátí jako bytes, jiný tvar jako String nebo jsonEncode s application/json; vlastní headers mají přednost.

**Vedlejší účinky:** Při případném spuštění mění pouze výslovně popsanou testovací náhradu.

**Chyby a meze:** Ignoruje requestStream i cancelFuture; neověřuje reálný přenos. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka daného testového souboru.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-13c7aac4952a45fe"></a>
### `_Http.close`

**ID:** `SYMBOL-13c7aac4952a45fe` · **Druh:** method · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:48–49`

```dart
void close({bool force = false})
```

**Účel:** Splní rozhraní uzavření falešného transportu.

**Vstupy:** force=false.

**Výstup:** Bez návratové hodnoty.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné účinky.

**Chyby a meze:** Neruší nic a neověřuje zavření socketu. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Dio adapter lifecycle.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-08c0591d69f4739d"></a>
### `_Rozbite`

**ID:** `SYMBOL-08c0591d69f4739d` · **Druh:** class · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:52–67`

```dart
class _Rozbite implements HttpClientAdapter
```

**Účel:** Simuluje nedostupné spojení bez HTTP odpovědi.

**Vstupy:** HttpClientAdapter rozhraní.

**Výstup:** Transport vyhazující DioException.

**Postup:** Fetch vždy vytvoří connectionError; close je prázdné.

**Vedlejší účinky:** Při případném spuštění mění pouze výslovně popsanou testovací náhradu.

**Chyby a meze:** Náhrada v testu nedokazuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka daného testového souboru.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-9eeebbd7c683e581"></a>
### `_Rozbite.fetch`

**ID:** `SYMBOL-9eeebbd7c683e581` · **Druh:** method · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:53–63`

```dart
Future<ResponseBody> fetch(
    RequestOptions options,
    Stream<Uint8List>? requestStream,
    Future<void>? cancelFuture,
  )
```

**Účel:** Vyvolá syntetickou chybu spojení.

**Vstupy:** RequestOptions a ignorované stream/cancelFuture.

**Výstup:** Future, která vyhodí DioException.connectionError.

**Postup:** Připojí requestOptions a reason test: server nedostupny.

**Vedlejší účinky:** Při případném spuštění mění pouze výslovně popsanou testovací náhradu.

**Chyby a meze:** Není skutečný výpadek sítě. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka daného testového souboru.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-db29eebace6f0a5b"></a>
### `_Rozbite.close`

**ID:** `SYMBOL-db29eebace6f0a5b` · **Druh:** method · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:65–66`

```dart
void close({bool force = false})
```

**Účel:** Uzavře rozhraní bez práce.

**Vstupy:** force=false.

**Výstup:** Bez návratové hodnoty.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje rušení spojení. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Dio lifecycle.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-a1e25c267c6ab590"></a>
### `_klient`

**ID:** `SYMBOL-a1e25c267c6ab590` · **Druh:** function · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:69–75`

```dart
(DonationApiClient, _Http) _klient(
  (int, Object?, Map<String, List<String>>) Function(RequestOptions o) route,
)
```

**Účel:** Sestaví klienta s paměťovým transportem.

**Vstupy:** Funkce RequestOptions→trojice odpovědi.

**Výstup:** Record (DonationApiClient,_Http).

**Postup:** Dio má baseUrl http://test a httpClientAdapter=_Http(route); vrátí klienta i záznamník.

**Vedlejší účinky:** Při případném spuštění mění pouze výslovně popsanou testovací náhradu.

**Chyby a meze:** Chybí produkční autentizační interceptory. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka daného testového souboru.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-fd81cf5355efd4e7"></a>
### `main`

**ID:** `SYMBOL-fd81cf5355efd4e7` · **Druh:** function · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:114–374`

```dart
void main()
```

**Účel:** Registruje třináct scénářů REST klienta a modelů.

**Vstupy:** Fixture _plnyStav a adaptéry.

**Výstup:** Registrace test.

**Postup:** Definuje jednotlivé async test callbacky; samotná registrace není jejich úspěšný běh.

**Vedlejší účinky:** Registrace pouze při případném importu test runnerem.

**Chyby a meze:** Staré TDD záhlaví Dnes spadne není výsledek současného běhu. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Testovací runner.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-8921e6cd1db55e42"></a>
### `main.@test:1`

**ID:** `SYMBOL-8921e6cd1db55e42` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:115–127`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.cely-status-se-spravne-parsuje`

**Účel:** Celý status se správně parsuje.

**Vstupy:** 200 _plnyStav.

**Výstup:** Požadované expect podmínky: status cesta; available=true; reason ok; consentVersion5; příjemce/8kategorií; garmin.hasData false vs insulin null; interval 30.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: status cesta; available=true; reason ok; consentVersion5; příjemce/8kategorií; garmin.hasData false vs insulin null; interval 30.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Fixture neobsahuje celé šestiprvkové jádro.

**Volající a návaznosti:** Registrace main.@test:1 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-5d509ad803854cbf"></a>
### `main.@test:1.@_klient:1`

**ID:** `SYMBOL-5d509ad803854cbf` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:116–116`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 _plnyStav. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-43a04a51ab397504"></a>
### `main.@test:1.@firstWhere:1`

**ID:** `SYMBOL-43a04a51ab397504` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:124–124`

```dart
(c)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vybere-katalogovou-polozku-garmin-pro-nasledne-tvrzeni`

**Účel:** Vybere katalogovou položku garmin pro následné tvrzení.

**Vstupy:** DonationCategory c.

**Výstup:** Bool c.key==garmin.

**Postup:** Přímá rovnost klíče.

**Vedlejší účinky:** Žádná mutace.

**Chyby a meze:** firstWhere vyhodí, pokud položka chybí. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Konkrétní test katalogu.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-8f353e01194f769e"></a>
### `main.@test:1.@firstWhere:2`

**ID:** `SYMBOL-8f353e01194f769e` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:125–125`

```dart
(c)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vybere-katalogovou-polozku-insulin-pro-nasledne-tvrzeni`

**Účel:** Vybere katalogovou položku insulin pro následné tvrzení.

**Vstupy:** DonationCategory c.

**Výstup:** Bool c.key==insulin.

**Postup:** Přímá rovnost klíče.

**Vedlejší účinky:** Žádná mutace.

**Chyby a meze:** firstWhere vyhodí, pokud položka chybí. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Konkrétní test katalogu.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-f6f10a9fae166e62"></a>
### `main.@test:2`

**ID:** `SYMBOL-f6f10a9fae166e62` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:130–140`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.chybejici-pole-nezapnou-darovani`

**Účel:** Chybějící pole nezapnou darování.

**Vstupy:** 200 prázdná mapa.

**Výstup:** Požadované expect podmínky: available/enabled false; reason/consent/lastPackage null; katalog prázdný; vychoziInterval rovný kDonationDefaultInterval (dnes 1 den).

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: available/enabled false; reason/consent/lastPackage null; katalog prázdný; vychoziInterval rovný kDonationDefaultInterval (dnes 1 den).

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Některé výchozí hodnoty jsou false/[] a ne všechno null.

**Volající a návaznosti:** Registrace main.@test:2 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-10e06bb374982fd9"></a>
### `main.@test:2.@_klient:1`

**ID:** `SYMBOL-10e06bb374982fd9` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:131–131`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.10e06b`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 prázdná mapa. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-80464dd24a337a1f"></a>
### `main.@test:3`

**ID:** `SYMBOL-80464dd24a337a1f` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:143–158`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.zname-volitelne-kategorie-zustanou-vychozi-vypnute`

**Účel:** Známé volitelné kategorie zůstanou výchozí vypnuté.

**Vstupy:** 200 _plnyStav.

**Výstup:** Požadované expect podmínky: glucose/insulin true; garmin/oura/macros/bolus_suggestions/alerts/body false.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: glucose/insulin true; garmin/oura/macros/bolus_suggestions/alerts/body false.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Neověřuje uložené true nebo neznámou budoucí kategorii.

**Volající a návaznosti:** Registrace main.@test:3 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-3d3f6984620de2cb"></a>
### `main.@test:3.@_klient:1`

**ID:** `SYMBOL-3d3f6984620de2cb` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:144–144`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.3d3f69`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 _plnyStav. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-7bd14f636dcecf87"></a>
### `main.@test:4`

**ID:** `SYMBOL-7bd14f636dcecf87` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:161–178`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.ulozeny-vyber-zachova-volitelne-true-jadro-vynuti-true`

**Účel:** Uložený výběr zachová volitelné true, jádro vynutí true.

**Vstupy:** 200 upravený settings.

**Výstup:** Požadované expect podmínky: garmin true; glucose true i přes uložené false; povinnost glucose vs garmin; interval 1.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: garmin true; glucose true i přes uložené false; povinnost glucose vs garmin; interval 1.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Neověřuje uživatelské vypnutí celého darování.

**Volající a návaznosti:** Registrace main.@test:4 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-dafe328200df930e"></a>
### `main.@test:4.@_klient:1`

**ID:** `SYMBOL-dafe328200df930e` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:169–169`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.dafe32`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 upravený settings. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-a3eeb74c7f464e94"></a>
### `main.@test:4.@firstWhere:1`

**ID:** `SYMBOL-a3eeb74c7f464e94` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:175–175`

```dart
(c)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vybere-katalogovou-polozku-glucose-pro-nasledne-tvrzeni`

**Účel:** Vybere katalogovou položku glucose pro následné tvrzení.

**Vstupy:** DonationCategory c.

**Výstup:** Bool c.key==glucose.

**Postup:** Přímá rovnost klíče.

**Vedlejší účinky:** Žádná mutace.

**Chyby a meze:** firstWhere vyhodí, pokud položka chybí. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Konkrétní test katalogu.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-618c9b299e75fa0e"></a>
### `main.@test:4.@firstWhere:2`

**ID:** `SYMBOL-618c9b299e75fa0e` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:176–176`

```dart
(c)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vybere-katalogovou-polozku-garmin-pro-nasledne-tvrzeni.618c9b`

**Účel:** Vybere katalogovou položku garmin pro následné tvrzení.

**Vstupy:** DonationCategory c.

**Výstup:** Bool c.key==garmin.

**Postup:** Přímá rovnost klíče.

**Vedlejší účinky:** Žádná mutace.

**Chyby a meze:** firstWhere vyhodí, pokud položka chybí. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Konkrétní test katalogu.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-d0ec8881a511bee0"></a>
### `main.@test:5`

**ID:** `SYMBOL-d0ec8881a511bee0` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:181–196`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.status404-ma-zvlastni-klasifikaci`

**Účel:** Status 404 má zvláštní klasifikaci.

**Vstupy:** 404 error Not Found.

**Výstup:** Požadované expect podmínky: proStav→server_unsupported; běžný kodDuvodu→nevime.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: proStav→server_unsupported; běžný kodDuvodu→nevime.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Jde o klientské pravidlo, nikoli důkaz konkrétní verze serveru.

**Volající a návaznosti:** Registrace main.@test:5 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-e49b5bd0e210a62c"></a>
### `main.@test:5.@_klient:1`

**ID:** `SYMBOL-e49b5bd0e210a62c` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:183–183`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.e49b5b`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 404 error Not Found. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-0247a0a9c75e5a61"></a>
### `main.@test:6`

**ID:** `SYMBOL-0247a0a9c75e5a61` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:198–219`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.konkretni-reason-ma-prednost-pred-obecnym409code`

**Účel:** Konkrétní reason má přednost před obecným 409code.

**Vstupy:** 409 error donation_unavailable/reason server_disabled.

**Výstup:** Požadované expect podmínky: buildPackage vyhodí a důvod je server_disabled.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: buildPackage vyhodí a důvod je server_disabled.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Syntetická odpověď neověřuje skutečný ENV flag.

**Volající a návaznosti:** Registrace main.@test:6 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-356259dc2a157570"></a>
### `main.@test:6.@_klient:1`

**ID:** `SYMBOL-356259dc2a157570` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:200–211`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.356259`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 409 error donation_unavailable/reason server_disabled. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-86d87899d666b330"></a>
### `main.@test:7`

**ID:** `SYMBOL-86d87899d666b330` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:222–242`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.detail-code-consent-missing-se-rozpozna`

**Účel:** Detail code consent_missing se rozpozná.

**Vstupy:** 409 detail code consent_missing.

**Výstup:** Požadované expect podmínky: enable vyhodí; kodDuvodu consent_missing.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: enable vyhodí; kodDuvodu consent_missing.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Nepotvrzuje skutečné udělení nebo chybění souhlasu.

**Volající a návaznosti:** Registrace main.@test:7 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-a9df6caf578ee030"></a>
### `main.@test:7.@_klient:1`

**ID:** `SYMBOL-a9df6caf578ee030` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:224–230`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.a9df6c`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 409 detail code consent_missing. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-c27553c3886d119b"></a>
### `main.@test:8`

**ID:** `SYMBOL-c27553c3886d119b` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:244–256`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.dio-bez-response-znamena-chybu-spojeni`

**Účel:** Dio bez response znamená chybu spojení.

**Vstupy:** _Rozbite adapter.

**Výstup:** Požadované expect podmínky: proStav vrátí kDonationConnection.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: proStav vrátí kDonationConnection.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Není síťový test.

**Volající a návaznosti:** Registrace main.@test:8 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-6c54e9c41323c45b"></a>
### `main.@test:9`

**ID:** `SYMBOL-6c54e9c41323c45b` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:258–285`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.enable-odesila-vyslovne-potvrzeni-a-verzi`

**Účel:** Enable odesílá výslovné potvrzení a verzi.

**Vstupy:** 200 enabled=true a syntetický kód.

**Výstup:** Požadované expect podmínky: path enable; adult_and_own_data true; version 5; interval 7; zadané kategorie; vrácený kód a UTC datum.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: path enable; adult_and_own_data true; version 5; interval 7; zadané kategorie; vrácený kód a UTC datum.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Klient neověřuje checkboxy; ty jsou v průvodci.

**Volající a návaznosti:** Registrace main.@test:9 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-764a5c4589a5a6ac"></a>
### `main.@test:9.@_klient:1`

**ID:** `SYMBOL-764a5c4589a5a6ac` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:260–270`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.764a5c`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 enabled=true a syntetický kód. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-11b4bc6f05f5acbf"></a>
### `main.@test:10`

**ID:** `SYMBOL-11b4bc6f05f5acbf` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:287–306`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.preview-prenese-pocty-a-posunute-obdobi`

**Účel:** Preview přenese počty a posunuté období.

**Vstupy:** 200 counts 288/12, period, removed a text.

**Výstup:** Požadované expect podmínky: entries 288; from 2019-05-01; removed note/meal_name; preview text.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: entries 288; from 2019-05-01; removed note/meal_name; preview text.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. removed meal_name je stará transportní fixture. Současné skutečné názvy jídel jsou zahrnuty, tento test není autorita rozsahu exportu.

**Volající a návaznosti:** Registrace main.@test:10 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-d06aae3701c08ec7"></a>
### `main.@test:10.@_klient:1`

**ID:** `SYMBOL-d06aae3701c08ec7` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:289–299`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.d06aae`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 counts 288/12, period, removed a text. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-8503eeb6548d0084"></a>
### `main.@test:11`

**ID:** `SYMBOL-8503eeb6548d0084` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:308–330`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.nazev-downloadu-se-sanitizuje`

**Účel:** Název downloadu se sanitizuje.

**Vstupy:** 200 bytes 1,2,3 a hlavička ../../etc/x y.gbdonation.

**Výstup:** Požadované expect podmínky: bytes shodné; název bez / a s příponou; fallback uuid-3.gbrevoke.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: bytes shodné; název bez / a s příponou; fallback uuid-3.gbrevoke.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Neověřuje veškeré platformní názvy, kolize ani obsah šifrování.

**Volající a návaznosti:** Registrace main.@test:11 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-38a2093dd3727298"></a>
### `main.@test:11.@_klient:1`

**ID:** `SYMBOL-38a2093dd3727298` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:310–318`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.38a209`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 bytes 1,2,3 a hlavička ../../etc/x y.gbdonation. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-9aef2c434c8b8cc4"></a>
### `main.@test:12`

**ID:** `SYMBOL-9aef2c434c8b8cc4` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:333–354`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.revoke-bez-prijemcu-prenese-rucni-udaje`

**Účel:** Revoke bez příjemců přenese ruční údaje.

**Vstupy:** 200 revoked/deleted2/no_recipients/donor/kód.

**Výstup:** Požadované expect podmínky: confirm true; null revocationPackage; důvod,počet,kód.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: confirm true; null revocationPackage; důvod,počet,kód.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Neodesílá revokační zprávu příjemci.

**Volající a návaznosti:** Registrace main.@test:12 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-c5f5ea02637c2bf7"></a>
### `main.@test:12.@_klient:1`

**ID:** `SYMBOL-c5f5ea02637c2bf7` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:335–346`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.c5f5ea`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 revoked/deleted2/no_recipients/donor/kód. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-48401e05e103b6df"></a>
### `main.@test:13`

**ID:** `SYMBOL-48401e05e103b6df` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:357–373`

```dart
()
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.seznam-balicku-zachova-neznamou-velikost`

**Účel:** Seznam balíčků zachová neznámou velikost.

**Vstupy:** 200 ready a failed timeout záznam.

**Výstup:** Požadované expect podmínky: délka 2; první size null a ready; poslední timeout.

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: délka 2; první size null a ready; poslední timeout.

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Neověřuje dostupnost samotného souboru.

**Volající a návaznosti:** Registrace main.@test:13 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-d8b08c731eb93865"></a>
### `main.@test:13.@_klient:1`

**ID:** `SYMBOL-d8b08c731eb93865` · **Druh:** callback · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:359–366`

```dart
(o)
```

**Stálá role callbacku:** `donation.test.donation-api-client-2026-10-23-test.vrati-syntetickou-odpoved-konkretniho-transportniho-scenare.d8b08c`

**Účel:** Vrátí syntetickou odpověď konkrétního transportního scénáře.

**Vstupy:** RequestOptions o.

**Výstup:** Trojice HTTP status, tělo a hlavičky.

**Postup:** Vrátí pro tento scénář 200 ready a failed timeout záznam. Parametr o nepoužije.

**Vedlejší účinky:** Vrácená hodnota zůstává v paměťovém adaptéru.

**Chyby a meze:** Obchází skutečnou síť, JWT i serverovou autorizaci. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _klient route přes _Http.fetch.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-00836ee88495f49b"></a>
### `_souboryF9`

**ID:** `SYMBOL-00836ee88495f49b` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_nesaha_na_alarmy_2026_10_23_test.dart:27–46`

```dart
List<File> _souboryF9()
```

**Účel:** Vyhledá zdrojové soubory pro statickou kontrolu importů.

**Vstupy:** Relativní cesty pod mobile cwd.

**Výstup:** `List<File>`.

**Postup:** Rekurzivně vybere Dart v darovani a přidá existující klient/modely.

**Vedlejší účinky:** Při případném běhu čte adresářová metadata, nic nezapisuje.

**Chyby a meze:** Při jiném cwd nemusí najít zdroje; neposuzuje transitive dependency. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka daného testového souboru.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-87c9cadaa0bca9e5"></a>
### `_souboryF9.@where:1`

**ID:** `SYMBOL-87c9cadaa0bca9e5` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_nesaha_na_alarmy_2026_10_23_test.dart:35–35`

```dart
(f)
```

**Stálá role callbacku:** `donation.test.darovani-nesaha-na-alarmy-2026-10-23-test.ponecha-jen-soubory-s-priponou-dart`

**Účel:** Ponechá jen soubory s příponou Dart.

**Vstupy:** File f.

**Výstup:** Bool endsWith(.dart).

**Postup:** Přímý test cesty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Case-sensitive suffix; neověřuje obsah. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** where po `whereType<File>`.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-291d600e34aa794c"></a>
### `main`

**ID:** `SYMBOL-291d600e34aa794c` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_nesaha_na_alarmy_2026_10_23_test.dart:48–74`

```dart
void main()
```

**Účel:** Registruje dvě statické kontroly rozsahu a importů F9.

**Vstupy:** _zakazane a _souboryF9.

**Výstup:** Registrace testů.

**Postup:** Jedna kontrola brání prázdnému rozsahu; druhá skenuje přímé import/export řádky.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** Nejde o analýzu skutečné běhové izolace. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Test runner.

**Čas a souběh:** Časování je pouze smlouva zdrojového testu; žádné měření běhu.

<a id="symbol-cf3cb46f59d23e89"></a>
### `main.@test:1`

**ID:** `SYMBOL-cf3cb46f59d23e89` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_nesaha_na_alarmy_2026_10_23_test.dart:49–56`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-nesaha-na-alarmy-2026-10-23-test.kontrola-nesmi-projit-nad-prazdnym-adresarem`

**Účel:** Kontrola nesmí projít nad prázdným adresářem.

**Vstupy:** _souboryF9.

**Výstup:** Požadované expect podmínky: alespoň 8 souborů

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: alespoň 8 souborů

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Zjištění počtu není důkaz úplného dnešního desetisouborového inventáře.

**Volající a návaznosti:** Registrace main.@test:1 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-2983100a4dc5a291"></a>
### `main.@test:2`

**ID:** `SYMBOL-2983100a4dc5a291` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_nesaha_na_alarmy_2026_10_23_test.dart:58–73`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-nesaha-na-alarmy-2026-10-23-test.prime-importy-f9-nemaji-alarmove-nebo-databazove-nazvy`

**Účel:** Přímé importy F9 nemají alarmové nebo databázové názvy.

**Vstupy:** Regex import/export a seznam zakázaných fragmentů.

**Výstup:** Požadované expect podmínky: nalezy prázdné

**Postup:** Sestaví syntetické závislosti, provede popsané úkony a porovná: nalezy prázdné

**Vedlejší účinky:** Při případném běhu jen účinky konkrétních náhrad a testovacího UI; v tomto běhu nic provedeno.

**Chyby a meze:** Není důkaz průchodu. Kontroluje text cest po řádcích, nikoli transitive závislosti; AccountSwitchCleanup je povolen a jeho smazExporty se reálně používá.

**Volající a návaznosti:** Registrace main.@test:2 v main příslušného souboru.

**Čas a souběh:** Asynchronní či synchronní podle přesné deklarace; test nebyl spuštěn.

<a id="symbol-a35b26872dee61ea"></a>

### `_Uloziste`

**ID:** `SYMBOL-a35b26872dee61ea` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:29–44` · **Současný běh:** NEPROVEDENO.

```dart
class _Uloziste extends OdvolaciKodUloziste
```

**Účel:** Nahradí trezor sledovaným bool a počtem smazání.

**Vstupy a předpoklady:** ulozen=true, smazano=0.

**Výstup:** Paměťová náhrada.

**Postup a rozhodování:** Uloz nastaví true, čtení vrací pevný kód nebo null, smaz zvýší čítač a vypne ulozen.

**Vedlejší účinky:** Při případném použití mění pouze vlastní paměťová pole ulozen a smazano; žádný SecureStorage plugin.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Konstrukce náhrady v uvedených testových scénářích main a předání jako ulozisteKodu do DarovaniCubit.

**Čas a souběh:** Instance vznikne synchronně s ulozen=true a smazano=0. Její asynchronní přepisy nemají umělé prodlevy ani skutečné storage I/O; paměťový stav se mění v pořadí jejich volání.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `502dee92e7dcefcfde0b80ee51cec1a328c98e311968dd90943014c6fe2eb728`.

<a id="symbol-ee0094e5375a24d2"></a>

### `_Uloziste.uloz`

**ID:** `SYMBOL-ee0094e5375a24d2` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:34–34` · **Současný běh:** NEPROVEDENO.

```dart
Future<bool> uloz(String kod)
```

**Účel:** Simuluje úspěšné uložení.

**Vstupy a předpoklady:** String kod, obsah ignorován.

**Výstup:** `Future<bool>` true.

**Postup a rozhodování:** ulozen=true.

**Vedlejší účinky:** Nastaví ulozen=true, obsah parametru kod neuchová.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** V osmi zde registrovaných scénářích nemá skutečného volajícího; přepis pouze doplňuje rozhraní OdvolaciKodUloziste. Aktuální nacti/odvolat/kodZTelefonu tuto metodu nepoužívají.

**Čas a souběh:** Async metoda bez await: v těle nastaví ulozen=true a vrátí dokončení `Future<bool>`. Mezi zápisem a návratovou hodnotou není čekání; žádný obsah kódu se na později neukládá.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `b9f6134fe749480cbc289a738c4188cc471741eeeb2c2b57d8fd42902f5eb043`.

<a id="symbol-64c71d3cd85205f2"></a>

### `_Uloziste.jeUlozen`

**ID:** `SYMBOL-64c71d3cd85205f2` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:36–36` · **Současný běh:** NEPROVEDENO.

```dart
Future<bool> jeUlozen()
```

**Účel:** Vrátí paměťovou přítomnost kódu.

**Vstupy a předpoklady:** ulozen.

**Výstup:** `Future<bool>`.

**Postup a rozhodování:** Vrátí ulozen.

**Vedlejší účinky:** Pouze čte ulozen; žádný zápis.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit.nacti volá ulozisteKodu.jeUlozen při načtení stránky nebo po úspěšné akci.

**Čas a souběh:** Async metoda bez await čte aktuální ulozen a vrátí jej jako `Future<bool>`. Nečeká na plugin, soubor nebo změnu stavu a výsledek není průběžně aktualizovaný odběr.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `a4ca56feabc013a92bcf3c59f7cfa18010a4abd4b7253d72436473323bba0acb`.

<a id="symbol-f9d2250d9ee7d24d"></a>

### `_Uloziste.nacti`

**ID:** `SYMBOL-f9d2250d9ee7d24d` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:38–38` · **Současný běh:** NEPROVEDENO.

```dart
Future<String?> nacti()
```

**Účel:** Simuluje načtení uloženého kódu.

**Vstupy a předpoklady:** ulozen.

**Výstup:** `Future<String?>`.

**Postup a rozhodování:** Při true KOD-Z-TELEFONU, jinak null.

**Vedlejší účinky:** Pouze čte ulozen a vrací pevný syntetický kód nebo null.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Čtvrtý widgetový scénář klepne na zobrazení kódu: DarovaniPage._zobrazitKod → DarovaniCubit.kodZTelefonu → ulozisteKodu.nacti.

**Čas a souběh:** Async metoda bez await podle aktuálního ulozen vybere pevný testový kód nebo null. Nečeká na trezor a pozdější smazání již vybranou návratovou hodnotu nezmění.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `2dd64fcecc22ec90d5f9de12cc2446e1d9048f13f87ecf1a8d30901a722cb389`.

<a id="symbol-fa964ad890ce19c3"></a>

### `_Uloziste.smaz`

**ID:** `SYMBOL-fa964ad890ce19c3` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:40–43` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> smaz()
```

**Účel:** Sleduje odstraňování místního kódu.

**Vstupy a předpoklady:** Bez parametrů.

**Výstup:** `Future<void>`.

**Postup a rozhodování:** smazano++; ulozen=false.

**Vedlejší účinky:** Zvýší smazano a nastaví ulozen=false.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit.odvolat po úspěšném návratu API volá ulozisteKodu.smaz; první dva widgetové scénáře předávají tuto náhradu.

**Čas a souběh:** Async metoda bez await zvýší smazano a nastaví ulozen=false před dokončením Future. Dvě paměťové změny nemají mezi sebou asynchronní čekání; nejde o čekání na bezpečný fyzický výmaz.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `87fa0a9bf77d3a526cfab4d34f15a1d4bf0a3275aeb8e048ecbc1a60790af8ec`.

<a id="symbol-eeb4ebbb60b6dcea"></a>

### `_Api`

**ID:** `SYMBOL-eeb4ebbb60b6dcea` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:46–87` · **Současný běh:** NEPROVEDENO.

```dart
class _Api extends DonationApiClient
```

**Účel:** Nahradí status, odvolání, pauzu a download.

**Vstupy a předpoklady:** stav,odvolani,odvolaniChyba,volani.

**Výstup:** Falešný DonationApiClient.

**Postup a rozhodování:** Metody vracejí předem zadaný stav/výsledek a zaznamenávají jména akcí.

**Vedlejší účinky:** Přepsané metody mění vlastní stav/volani podle jednotlivých karet; neověřují úplné rozhraní zděděného klienta.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Sedm scénářů main konstruuje _Api a předává ji do DarovaniCubit; scénář statického členství úklidového klíče API nepotřebuje.

**Čas a souběh:** Náhradní API vzniká synchronně a jeho stav i seznam volani přetrvávají po dobu instance. Přepsané metody neobsahují síťové čekání ani prodlevu; nemají společný zámek a jejich výsledek určuje pořadí volání.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `3231a0c46755b5b8a46f2a01aa797ee6a9a3d43f100844e6f1e86529f9b3c743`.

<a id="symbol-ecc4b324973d12ac"></a>

### `_Api.new`

**ID:** `SYMBOL-ecc4b324973d12ac` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:47–51` · **Současný běh:** NEPROVEDENO.

```dart
_Api({
    required this.stav,
    this.odvolani,
    this.odvolaniChyba,
  }) : super(dio: Dio())
```

**Účel:** Předá náhradě status a případný výsledek/chybu.

**Vstupy a předpoklady:** required stav, odvolani?, odvolaniChyba?.

**Výstup:** _Api.

**Postup a rozhodování:** Super dostane obyčejné Dio, přepsané metody je neposílají na síť.

**Vedlejší účinky:** Konstruuje běžné Dio pro super; konstruktor sám požadavek neodesílá a zde používané metody jsou přepsané.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Sedm konstrukcí _Api v main, následně injekce do DarovaniCubit.

**Čas a souběh:** Synchronní konstruktor inicializuje zadaná pole a vytvoří Dio předané do super. Celá inicializace doběhne bez await; samotný konstruktor neodesílá požadavek a pozdější volání přepsaných metod pracují s touto instancí.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `9c1a88a54e075cc3b3076d3780f84c8724fa854f3d34b1d0a670576407fcf9c2`.

<a id="symbol-ad193c7394559aab"></a>

### `_Api.getStatus`

**ID:** `SYMBOL-ad193c7394559aab` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:60–63` · **Současný běh:** NEPROVEDENO.

```dart
Future<DonationStatus> getStatus()
```

**Účel:** Zaznamená a vrátí současný testovací status.

**Vstupy a předpoklady:** stav a volani.

**Výstup:** `Future<DonationStatus>`.

**Postup a rozhodování:** Přidá status a vrátí stav.

**Vedlejší účinky:** Přidá řetězec status do volani.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit.nacti volá api.getStatus při úvodním načtení a při opakovaném načtení po úspěšné akci.

**Čas a souběh:** Async metoda bez await nejprve doplní status do volani a vrátí aktuální stav. Nevkládá síťovou latenci ani obnovu jiného procesu; čte stav při vlastním volání.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `99f5d5286feb159623dda9993b84cef1c8d1eb77e976740354b67ee5edd571a3`.

<a id="symbol-50ed9ac77275f363"></a>

### `_Api.listPackages`

**ID:** `SYMBOL-50ed9ac77275f363` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:66–66` · **Současný běh:** NEPROVEDENO.

```dart
Future<List<DonationPackage>> listPackages()
```

**Účel:** Vrátí prázdnou fixture seznamu.

**Vstupy a předpoklady:** balicky const [].

**Výstup:** `Future<List<DonationPackage>>`.

**Postup a rozhodování:** Přímý návrat balicky.

**Vedlejší účinky:** Žádný zápis, ani do volani; vrátí připravený seznam.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit.nacti volá api.listPackages; tato náhrada nezapisuje název listPackages do volani.

**Čas a souběh:** Async expresní metoda bez await vrátí předem připravený const seznam. Nečeká na server a nevytváří záznam listPackages v pořadí volani.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `3c7e888bf5907dd51ec7f2c770e92716c54367d225333aca5265cf35edb5200b`.

<a id="symbol-a4e73c691217955b"></a>

### `_Api.revoke`

**ID:** `SYMBOL-a4e73c691217955b` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:69–74` · **Současný běh:** NEPROVEDENO.

```dart
Future<DonationRevokeResult> revoke()
```

**Účel:** Simuluje odvolání nebo jeho výjimku.

**Vstupy a předpoklady:** odvolaniChyba a odvolani.

**Výstup:** `Future<DonationRevokeResult>`.

**Postup a rozhodování:** Přidá revoke; chyba→throw, jinak status revoked a odvolani!.

**Vedlejší účinky:** Přidá revoke do volani. Injektovaná výjimka předchází změně stavu; bez ní nastaví revoked stav před vyhodnocením odvolani!.

**Chyby a meze:** Při odvolaniChyba vyhodí tuto syntetickou chybu; jinak vyžaduje nenull odvolani!, nastaví připravený revoked stav. Neověřuje žádné skutečné serverové odvolání.

**Volající a návaznosti:** DarovaniCubit.odvolat volá api.revoke; první tři widgetové scénáře vyvolávají tuto cestu přes _odvolatPresUi.

**Čas a souběh:** Async metoda bez await nejprve zapíše revoke do volani. Injektovaná chyba ukončí tělo před změnou stavu; jinak nastaví revoked stav a až potom vyhodnotí odvolani!. I při selhání nenull požadavku tak může zůstat změněný paměťový stav.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `593accda4e0c8a2ed3b267adc18d1ed70313ff800d6ec9dd88a0f4b46ec102a9`.

<a id="symbol-d802f8723a6745fd"></a>

### `_Api.disable`

**ID:** `SYMBOL-d802f8723a6745fd` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:77–80` · **Současný běh:** NEPROVEDENO.

```dart
Future<DonationStatus> disable()
```

**Účel:** Zaznamená samotnou pauzu.

**Vstupy a předpoklady:** stav.

**Výstup:** `Future<DonationStatus>`.

**Postup a rozhodování:** Přidá disable a vrátí nezměněný stav.

**Vedlejší účinky:** Přidá disable do volani; připravený stav nezmění.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit.pozastavit předává api.disable do _akce v posledním běžném scénáři.

**Čas a souběh:** Async metoda bez await zapíše disable a vrátí dosavadní stav. Žádná následná asynchronní větev této náhrady sama enabled nepřepne; případné znovunačtení čte tentýž stav.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `c7081eccdcc6f009002775740c0fb1c72026fa516e6a755202f76665cad778b5`.

<a id="symbol-9039f0bb4b505140"></a>

### `_Api.downloadPackage`

**ID:** `SYMBOL-9039f0bb4b505140` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:83–86` · **Současný běh:** NEPROVEDENO.

```dart
Future<DonationFile> downloadPackage(DonationPackage p)
```

**Účel:** Vrátí pevné bajty revokačního souboru.

**Vstupy a předpoklady:** DonationPackage p.

**Výstup:** DonationFile bajty 7, 8, 9, uuid-9.gbrevoke.

**Postup a rozhodování:** Přidá download:p.id a vrátí fixture.

**Vedlejší účinky:** Přidá download:\<id> do volani; vrátí pouze pevnou bajtovou fixture.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit.stahnoutASdilet volá api.downloadPackage po ověření nenull ID, ve scénáři stažení souboru.

**Čas a souběh:** Async metoda bez await zaznamená download:\<id> a vrátí pevné bajty a název souboru. Neprovádí přenos ani zápis na disk; na zápis čeká až vyšší Cubit.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `3f9fa3a71ac4bf40eeeccb335d27dd5dbe06f30f64f07a1e82ada4765059fe5e`.

<a id="symbol-645a3a382e9510ef"></a>

### `_app`

**ID:** `SYMBOL-645a3a382e9510ef` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:96–101` · **Současný běh:** NEPROVEDENO.

```dart
Widget _app(Widget child)
```

**Účel:** Obalí testované UI českou lokalizací.

**Vstupy a předpoklady:** Widget child.

**Výstup:** MaterialApp.

**Postup a rozhodování:** Nastaví cs, delegáty, supportedLocales a home.

**Vedlejší účinky:** Konstruuje MaterialApp s lokalizačními delegáty; sám UI nevykreslí, to by provedl až tester.pumpWidget.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Čtyři testWidgets callbacky v main předávají do _app svůj DarovaniPage a výsledek do tester.pumpWidget.

**Čas a souběh:** Synchronně vytvoří MaterialApp s předaným child a lokalizací. Vykreslování, lifecycle dítěte a rozběhnutí jeho obsluh nastanou až při testovacím pumpWidget; helper sám nečeká na snímek.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `93c95f55d83a7bdac162ac59e3cc2c4db3fa34d0b513cd5b7af958bb60e4429f`.

<a id="symbol-f21450313191756d"></a>

### `_pumpuj`

**ID:** `SYMBOL-f21450313191756d` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:103–107` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> _pumpuj(WidgetTester tester)
```

**Účel:** Pustí omezený počet testovacích snímků.

**Vstupy a předpoklady:** WidgetTester.

**Výstup:** `Future<void>`.

**Postup a rozhodování:** 6× pump po 20 ms.

**Vedlejší účinky:** Při případném běhu šestkrát posune testovací hodiny a sestaví snímek přes tester.pump; nejde o měření telefonu.

**Chyby a meze:** Šest pump po 20 ms není obecné čekání na dokončení všech asynchronních operací a není měření skutečného telefonu.

**Volající a návaznosti:** Čtyři testWidgets callbacky a helper _odvolatPresUi; vždy pevně šest volání tester.pump po 20 ms.

**Čas a souběh:** Postupně šestkrát awaituje tester.pump s Duration 20 ms. Jde o šest posunů testovacího času po 20 ms, nikoli měření reálných 120 ms nebo obecné pumpAndSettle. Práce přesahující tyto pumpy může zůstat rozběhnutá.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `cdcbd5883b15f37cd52095de0474a652245bf2eb54779aba5108f6338bac09ba`.

<a id="symbol-6a82c1f9840f54d4"></a>

### `_odvolatPresUi`

**ID:** `SYMBOL-6a82c1f9840f54d4` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:109–125` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> _odvolatPresUi(WidgetTester tester)
```

**Účel:** Projde potvrzením odvolání v testovaném UI.

**Vstupy a předpoklady:** WidgetTester.

**Výstup:** `Future<void>`.

**Postup a rozhodování:** Najde f9_odvolat, scrollUntilVisible krokem 200 v prvním Scrollable, pump, tap odvolat, šest pump po 20 ms, tap potvrdit a dalších šest pump po 20 ms.

**Vedlejší účinky:** Při případném běhu posouvá testovací Scrollable, klepe na dvě tlačítka a pumpuje snímky.

**Chyby a meze:** Konkrétní první Scrollable a limitované pumpy nejsou důkaz všech rozměrů UI nebo libovolně pomalé operace. Nejde o skutečnou síť, secure storage ani nové vykonání testu.

**Volající a návaznosti:** První, druhý a třetí testWidgets callback v main po úvodním pumpWidget a _pumpuj.

**Čas a souběh:** V pořadí awaituje scrollUntilVisible v prvním Scrollable, pump, tap na odvolání, _pumpuj, tap na potvrzení a znovu _pumpuj. Každá sada _pumpuj má šest kroků po 20 ms; scrollování přidává další proměnlivé kroky. Nenahrazuje čekání na libovolně pomalý backend.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `0bb30507768dd996f0ca4960bd35b2958588288eb48bd55f49841047add4f8a1`.

<a id="symbol-3ebf150565157559"></a>

### `main`

**ID:** `SYMBOL-3ebf150565157559` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:127–301` · **Současný běh:** NEPROVEDENO.

```dart
void main()
```

**Účel:** Registruje scénáře odvolání, souboru, kódu a pauzy.

**Vstupy a předpoklady:** Flutter test binding a cs lokalizace.

**Výstup:** Registrace testů.

**Postup a rozhodování:** Inicializuje binding; definuje 4 widgetové a 4 běžné testy.

**Vedlejší účinky:** Při případném načtení inicializuje testovací binding a registruje čtyři testWidgets a čtyři test callbacky; nejedná se o skutečný telefonní průchod.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Vstupní funkce spuštěná Flutter test runnerem při případném načtení tohoto testového modulu; registruje callbacky a sama je tím ještě nevykonává.

**Čas a souběh:** Synchronně inicializuje testovací binding a registruje čtyři testWidgets a čtyři test callbacky. Registrace ještě těla scénářů nevykonává; jejich async dokončení řídí případný test runner.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `2b38884bccebdab8a4bd8e566e23c429767ff94c7df8a383f0168ab5a7d47dd4`.

<a id="symbol-dba6afcca2d2150e"></a>

### `main.@testWidgets:1`

**ID:** `SYMBOL-dba6afcca2d2150e` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:132–167` · **Současný běh:** NEPROVEDENO.

```dart
(tester)
```

**Účel:** Odvolání zůstane dosažitelné při disabled serveru.

**Vstupy a předpoklady:** available=false, identita/souhlas true; no_recipients výsledek.

**Výstup:** Požadované podmínky: revoke zavoláno; ruční donor/kód/důvod; bez share tlačítka; smazano 1.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: revoke zavoláno; ruční donor/kód/důvod; bez share tlačítka; smazano 1.

**Vedlejší účinky:** Při vykonání vytvoří a pumpuje testované widgety, posouvá testovací seznam a klepe na potvrzení odvolání. Náhradní API zaznamená revoke a změní svůj paměťový status; Cubit zavolá paměťové smaz úložiště a znovu načte náhrady. Ověřují se texty a čítač, nikoli skutečný server nebo SecureStorage.

**Chyby a meze:** Není důkaz průchodu. Nevykonává reálné serverové odvolání.

**Volající a návaznosti:** Registrace main.@testWidgets:1 v main.

**Čas a souběh:** Async widgetový scénář čeká na pumpWidget, šest pump a potom celý _odvolatPresUi. Teprve po návratu helperu provádí assertions o dialogu a čítači; žádné další neomezené čekání na ustálení nepřidává.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `ed080c3a9e2c844a5975d231a1b09c7ac126f8a9f9b1f71791fcfeca324359d5`.

<a id="symbol-8ab2cc0b20441adc"></a>

### `main.@testWidgets:1.@vytvorCubit:1`

**ID:** `SYMBOL-8ab2cc0b20441adc` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:147–147` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Vytvoří řadič s náhradami konkrétního UI scénáře.

**Vstupy a předpoklady:** Zachycené api a uloziste.

**Výstup:** DarovaniCubit.

**Postup a rozhodování:** Předá api a trezor; ostatní výchozí závislosti se v tomto UI scénáři neaktivují.

**Vedlejší účinky:** Konstrukce náhrady.

**Chyby a meze:** Nejde o produkční DI. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniPage.vytvorCubit.

**Čas a souběh:** Synchronní factory při vyžádání vytvoří DarovaniCubit se zachyceným api a uloziste. Konstrukci neawaituje a nezavádí prodlevu; načtení testované stránky a pozdější volání náhrad mají vlastní Future.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `78d02dc7196bac7e68a5fcf3750caa5a63e14ca35a11c4e461c41cd84b9074c2`.

<a id="symbol-d243b1b169d5b86c"></a>

### `main.@testWidgets:2`

**ID:** `SYMBOL-d243b1b169d5b86c` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:170–197` · **Současný běh:** NEPROVEDENO.

```dart
(tester)
```

**Účel:** Ready revokační zpráva nabízí sdílení.

**Vstupy a předpoklady:** enabled=true, deleted 3 a ready revocationPackage 9.

**Výstup:** Požadované podmínky: počet 3; share existuje; ruční větev není.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: počet 3; share existuje; ruční větev není.

**Vedlejší účinky:** Při vykonání sestaví widgety a provede potvrzení odvolání přes testovací interakce. Náhradní revoke změní svůj status, úložiště simuluje smazání a UI zobrazí počet 3 i tlačítko sdílení. Na share tlačítko tento scénář neťuká; žádné sdílení nebo doručení tím neověřuje.

**Chyby a meze:** Není důkaz průchodu. Neťuká na sdílení a nedokazuje doručení.

**Volající a návaznosti:** Registrace main.@testWidgets:2 v main.

**Čas a souběh:** Async widgetový scénář v pořadí čeká na pumpWidget, _pumpuj a _odvolatPresUi, potom ověří počet a přítomnost share tlačítka. Samotné sdílení ani jeho dokončení do časové osy tohoto scénáře nevstupuje.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `0ff88ff38960fcb40a988c473a12a532bbced5480bf6bf2c0278161dd142aeb9`.

<a id="symbol-e6a5f07d41ba2f69"></a>

### `main.@testWidgets:2.@vytvorCubit:1`

**ID:** `SYMBOL-e6a5f07d41ba2f69` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:188–188` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Vytvoří řadič s náhradami konkrétního UI scénáře.

**Vstupy a předpoklady:** Zachycené api a _Uloziste().

**Výstup:** DarovaniCubit.

**Postup a rozhodování:** Předá api a trezor; ostatní výchozí závislosti se v tomto UI scénáři neaktivují.

**Vedlejší účinky:** Konstrukce náhrady.

**Chyby a meze:** Nejde o produkční DI. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniPage.vytvorCubit.

**Čas a souběh:** Synchronní factory vytvoří nový Cubit se zachyceným api a novou _Uloziste. V těle není await; výsledek konstrukce neznamená dokončené načtení stránky.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `19b49ccea519de979417851818dc37d3425b13d742d2dd0c299f3f3bc0b96a3e`.

<a id="symbol-bb4bda4a5fd299a6"></a>

### `main.@testWidgets:3`

**ID:** `SYMBOL-bb4bda4a5fd299a6` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:199–229` · **Současný běh:** NEPROVEDENO.

```dart
(tester)
```

**Účel:** Chyba odvolání ukáže konkrétní důvod.

**Vstupy a předpoklady:** syntetický stav 500 / error outbox_unwritable.

**Výstup:** Požadované podmínky: chybový snackbar; žádný success dialog.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: chybový snackbar; žádný success dialog.

**Vedlejší účinky:** Při vykonání sestaví widgety a klepne na potvrzení odvolání. Náhradní API zapíše revoke do volani a vyhodí připravenou DioException před změnou svého statusu; UI zobrazí chybový snackbar. Nevytváří skutečnou chybu serverového disku ani úspěšný odvolací dialog.

**Chyby a meze:** Není důkaz průchodu. Zadání chyby náhradou není skutečná disková chyba.

**Volající a návaznosti:** Registrace main.@testWidgets:3 v main.

**Čas a souběh:** Async widgetový scénář čeká na pumpWidget, _pumpuj a odvolací helper, při kterém náhrada vrátí chybu. Následně ověří snackbar a absenci úspěšného dialogu v právě vypumpovaném stavu; obecné ustálení všech Future nevynucuje.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `35404e5f202e2f141c2a044c7c9df0d88bf6415dc6102e630d66393f7783efdd`.

<a id="symbol-bb8e50928b9ec0f0"></a>

### `main.@testWidgets:3.@vytvorCubit:1`

**ID:** `SYMBOL-bb8e50928b9ec0f0` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:218–218` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Vytvoří řadič s náhradami konkrétního UI scénáře.

**Vstupy a předpoklady:** Zachycené api a _Uloziste().

**Výstup:** DarovaniCubit.

**Postup a rozhodování:** Předá api a trezor; ostatní výchozí závislosti se v tomto UI scénáři neaktivují.

**Vedlejší účinky:** Konstrukce náhrady.

**Chyby a meze:** Nejde o produkční DI. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniPage.vytvorCubit.

**Čas a souběh:** Synchronní factory vytvoří Cubit a novou paměťovou náhradu úložiště nad zachyceným chybovým api. Sama nečeká na budoucí revoke ani na vykreslení výsledku.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `19b49ccea519de979417851818dc37d3425b13d742d2dd0c299f3f3bc0b96a3e`.

<a id="symbol-f5c4dde11c9f218e"></a>

### `main.@test:1`

**ID:** `SYMBOL-f5c4dde11c9f218e` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:231–252` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Stažení zapisuje a předává stejné bajty.

**Vstupy a předpoklady:** Dočasný adresář, bajty 7, 8, 9 a injektované share sbírající cestu.

**Výstup:** Požadované podmínky: jeOk; download 9; přípona; přečtené bajty 7, 8, 9.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: jeOk; download 9; přípona; přečtené bajty 7, 8, 9.

**Vedlejší účinky:** Při vykonání vytvoří systémový tmp, registruje jeho pozdější rekurzivní smazání a close Cubitu. Volání stahnoutASdilet navíc zkusí statický úklid starých systémových exportů ještě před testovou injekcí adresáře; náhradní download pak vede ke skutečnému zápisu souboru do tmp, zaznamenání sdílené cesty a opětovnému čtení bajtů. Share plugin je nahrazen paměťovým callbackem; doručení se neověřuje.

**Chyby a meze:** Není důkaz průchodu. Při případném běhu vytváří testový tmp a soubor. Injektované adresar a sdilej nenahrazují dřívější statické AccountSwitchCleanup.smazExporty(starsiNez: exportyLhuta): to může získat systémový exportní adresář a mazat staré soubory; jeho chyby se zachycují. Neověřuje plugin sdílení ani doručení. Zde nevykonáno.

**Volající a návaznosti:** Registrace main.@test:1 v main.

**Čas a souběh:** Nejprve awaituje vytvoření systémového tmp a zaregistruje jeho teardown, potom sestaví náhrady a zaregistruje close Cubitu. Čeká na stahnoutASdilet: před injektovaným adresářem proběhne statický pokus úklidu exportů, dále download, vytvoření adresáře/zápis, náhradní sdílení a načtení stavu. Nakonec awaituje čtení zapsaných bajtů. Teardown je odložený do ukončení scénáře.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `551c6c354e73d1e462534cf0bf5bed3599c16764ec4c641b7e296a9061529bdd`.

<a id="symbol-d0b690971c6da315"></a>

### `main.@test:1.@addTearDown:1`

**ID:** `SYMBOL-d0b690971c6da315` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:233–233` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Odstraní testový adresář při spuštění registrovaného teardown callbacku.

**Vstupy a předpoklady:** Zachycený tmp.

**Výstup:** `Future<FileSystemEntity>`.

**Postup a rozhodování:** tmp.delete(recursive:true).

**Vedlejší účinky:** Při běhu by smazal vlastní testový temp.

**Chyby a meze:** Je to skutečná filesystem mutace pouze při testovém běhu; zde nevykonáno. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** addTearDown.

**Čas a souběh:** Callback se nevykoná při registraci addTearDown, ale až při vyvolání teardownu. Zavolá rekurzivní delete a vrátí jeho `Future<FileSystemEntity>`; skutečné dokončení mazání je asynchronní.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `16c40fce8e4272f7cfa462e83c2183c3a9c19c21540bbc0cb4cdab4cd30a5fa7`.

<a id="symbol-fb03015f5c833bd8"></a>

### `main.@test:1.@adresar:1`

**ID:** `SYMBOL-fb03015f5c833bd8` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:241–241` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Vrátí připravený testovací adresář pro následný zápis staženého souboru.

**Vstupy a předpoklady:** Zachycený tmp.

**Výstup:** `Future<Directory>`.

**Postup a rozhodování:** Přímý návrat tmp.

**Vedlejší účinky:** Pouze vrátí zachycený tmp; soubor vytvoří až pozdější kód Cubitu.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit.stahnoutASdilet volá injektované _adresar až po statickém AccountSwitchCleanup.smazExporty a po downloadPackage.

**Čas a souběh:** Async expresní callback bez await okamžitě vybere zachycený tmp a vrátí jej jako `Future<Directory>`. Cubit jej vyžádá až po statickém cleanup pokusu a downloadu; tento callback sám adresář nevytváří ani nemaže.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `44dacae7d1243620da9de2db319f7c591f9e052b2072ea1e0f3e8193a6ee0a09`.

<a id="symbol-42e11d7926383643"></a>

### `main.@test:1.@sdilej:1`

**ID:** `SYMBOL-42e11d7926383643` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:242–242` · **Současný běh:** NEPROVEDENO.

```dart
(cesta)
```

**Účel:** Zaznamená cestu místo otevření pluginu.

**Vstupy a předpoklady:** String cesta.

**Výstup:** `Future<void>`.

**Postup a rozhodování:** sdileno.add(cesta).

**Vedlejší účinky:** Mění seznam v RAM.

**Chyby a meze:** Nečte výsledek skutečného sdílení. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniCubit._sdilej.

**Čas a souběh:** Async expresní callback bez await přidá předanou cestu do sdileno před dokončením Future. Simuluje jen návrat sdílecí obsluhy; nečeká na systémový dialog, jinou aplikaci ani příjemce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `9f9312f06fd29dfa674bec2e5db528c2d5ca40cc1c7b87696ea08348849fad42`.

<a id="symbol-7aa20b5339775b7b"></a>

### `main.@test:2`

**ID:** `SYMBOL-7aa20b5339775b7b` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:254–262` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Balíček bez ID nic nestahuje.

**Vstupy a předpoklady:** DonationPackage(id:null).

**Výstup:** Požadované podmínky: jeOk false, nevime, žádné download volání.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: jeOk false, nevime, žádné download volání.

**Vedlejší účinky:** Při vykonání vytvoří Cubit, zaregistruje jeho close a požádá o stažení s chybějícím ID. Očekávaná větev vrátí chybu před downloadem i systémovým exportním cleanupem. Scénář čte a filtruje seznam volani; nezapisuje exportní soubor a nespouští share plugin.

**Chyby a meze:** Není důkaz průchodu. Neověřuje kladnost nenulového ID.

**Volající a návaznosti:** Registrace main.@test:2 v main.

**Čas a souběh:** Async scénář zaregistruje close a awaituje stahnoutASdilet s id=null. Cubit v této větvi vrátí chybu před downloadem a statickým exportním cleanupem; potom scénář synchronně vyhodnotí očekávání a filtr seznamu volání.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `9282e52b5c408a49d9747aaebd58b0de396a9d8b8b42628cbbf2fca970ce4636`.

<a id="symbol-dbb42f72cb1badd4"></a>

### `main.@test:2.@where:1`

**ID:** `SYMBOL-dbb42f72cb1badd4` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:261–261` · **Současný běh:** NEPROVEDENO.

```dart
(c)
```

**Účel:** Vybere záznamy download pro tvrzení o absenci.

**Vstupy a předpoklady:** String c.

**Výstup:** Bool startsWith(download).

**Postup a rozhodování:** Přímý prefixový test.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Seznam je záznam náhrady. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** api.volani.where.

**Čas a souběh:** Synchronní predikát startsWith(download) při průchodu lazy where iterací. Tělo se vyhodnocuje až při spotřebování iterable v assertion, ne při samotném vytvoření where; neobsahuje await ani I/O.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `59743fd292b8725b0f61de8b46c85abb25c5f89cab3667243e3282f2227cf40f`.

<a id="symbol-b19b53234e05751e"></a>

### `main.@test:3`

**ID:** `SYMBOL-b19b53234e05751e` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:264–269` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Kód patří do osobního úklidu účtu.

**Vstupy a předpoklady:** Statické seznamy klíčů.

**Výstup:** Požadované podmínky: trezorOsobni contains OdvolaciKodUloziste.klic.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: trezorOsobni contains OdvolaciKodUloziste.klic.

**Vedlejší účinky:** Při vykonání pouze přečte AccountSwitchCleanup.trezorOsobni a ověří přítomnost klíče OdvolaciKodUloziste.klic. Nevolá vlastní úklid, přepnutí účtu, delete ani secure storage; jde o kontrolu členství, nikoli o důkaz výmazu.

**Chyby a meze:** Pouze členství klíče v seznamu. Neprovádí přepnutí účtu, secure storage výmaz ani kontrolu souběžného pozdního zápisu. NOT_EXECUTED.

**Volající a návaznosti:** Registrace main.@test:3 v main.

**Čas a souběh:** Synchronní scénář přečte statický seznam klíčů a provede expect contains. Nemá await, nepřepíná účet a nečeká na žádné mazání nebo zabezpečené úložiště.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `3dcc834db0ea3b6910cb0ae968ad99174bd0a59e0728abd874597dccce0db811`.

<a id="symbol-87814fd73126525e"></a>

### `main.@testWidgets:4`

**ID:** `SYMBOL-87814fd73126525e` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:272–288` · **Současný běh:** NEPROVEDENO.

```dart
(tester)
```

**Účel:** Místně uložený kód jde zobrazit.

**Vstupy a předpoklady:** enabled status a _Uloziste.

**Výstup:** Požadované podmínky: text kód v telefonu, po klepnutí KOD-Z-TELEFONU.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: text kód v telefonu, po klepnutí KOD-Z-TELEFONU.

**Vedlejší účinky:** Při vykonání vytvoří a pumpuje stránku, jejíž Cubit čte stav a přítomnost kódu z náhrad. Klepnutí na zobrazení vyvolá DarovaniPage._zobrazitKod → Cubit.kodZTelefonu → paměťové nacti; vytvoří se dialog se syntetickým kódem. Nečte skutečný SecureStorage ani neodesílá kód na server.

**Chyby a meze:** Není důkaz průchodu. Nevykonává SecureStorage.

**Volající a návaznosti:** Registrace main.@testWidgets:4 v main.

**Čas a souběh:** Async widgetový scénář čeká na pumpWidget a šest pump, ověří text dostupného kódu, awaituje tap na jeho zobrazení a dalších šest pump. Potom hledá pevný kód vrácený náhradou; nejde o čekání na skutečný SecureStorage plugin.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `c0e4c569ac718604122c455190a372526373fc827ddccb2be07c2327c10788a6`.

<a id="symbol-75cb73ec9d156893"></a>

### `main.@testWidgets:4.@vytvorCubit:1`

**ID:** `SYMBOL-75cb73ec9d156893` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:279–279` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Vytvoří řadič s náhradami konkrétního UI scénáře.

**Vstupy a předpoklady:** Zachycené api a _Uloziste().

**Výstup:** DarovaniCubit.

**Postup a rozhodování:** Předá api a trezor; ostatní výchozí závislosti se v tomto UI scénáři neaktivují.

**Vedlejší účinky:** Konstrukce náhrady.

**Chyby a meze:** Nejde o produkční DI. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** DarovaniPage.vytvorCubit.

**Čas a souběh:** Synchronní factory vytvoří Cubit se zachyceným api a novou _Uloziste s počátečním ulozen=true. Vlastní načtení a zobrazení kódu proběhne až následnými asynchronními voláními testované stránky.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `19b49ccea519de979417851818dc37d3425b13d742d2dd0c299f3f3bc0b96a3e`.

<a id="symbol-b439e4b6e232893f"></a>

### `main.@test:4`

**ID:** `SYMBOL-b439e4b6e232893f` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:290–300` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Pauza je oddělena od revoke.

**Vstupy a předpoklady:** Falešný enabled status.

**Výstup:** Požadované podmínky: jeOk; disable voláno; revoke nevoláno.

**Postup a rozhodování:** Sestaví scénář, provede popsané interakce a expect: jeOk; disable voláno; revoke nevoláno.

**Vedlejší účinky:** Při vykonání vytvoří Cubit a zaregistruje close. pozastavit zavolá náhradní disable, který zapíše jméno do volani a vrátí nezměněný status; následné nacti čte další náhrady. Scénář neodvolává grant, nemaže kód a neprokazuje skutečné vypnutí serverového enabled.

**Chyby a meze:** Není důkaz průchodu. Sleduje jména metod, ne skutečnou serverovou odpověď.

**Volající a návaznosti:** Registrace main.@test:4 v main.

**Čas a souběh:** Async scénář zaregistruje close Cubitu a čeká na pozastavit. Vyšší řízení čeká na náhradní disable a následné nacti; pak scénář ověří jeOk a jména volání. Náhrada nevkládá prodlevu ani skutečnou změnu serveru.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

SHA-256 přesného segmentu: `32780b82b635f44c953521664ad0866fea50524fc637a4fda9f35bb5e19d9486`.

<a id="symbol-197a89f38544128b"></a>
### `_Api`

**ID:** `SYMBOL-197a89f38544128b` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:54–96`

```dart
class _Api extends DonationApiClient
```

**Účel:** Nahradí server průvodce a zachytí enable parametry.

**Vstupy:** kod,uzUkazan,enableChyba a čítač náhledů.

**Výstup:** Falešný DonationApiClient.

**Postup:** Status a preview fixture; enable zachytí kategorii/verzi nebo vyhodí.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-45195d96ba2112c0"></a>
### `_Api.new`

**ID:** `SYMBOL-45195d96ba2112c0` · **Druh:** constructor · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:55–56`

```dart
_Api({this.kod = 'ABCD-EFGH-IJKL', this.uzUkazan = false, this.enableChyba})
      : super(dio: Dio())
```

**Účel:** Nastaví kód a variantu enable.

**Vstupy:** kod výchozí ABCD-EFGH-IJKL, uzUkazan=false, enableChyba?.

**Výstup:** _Api.

**Postup:** Uloží pole a předá Dio superkonstruktoru.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-f08b3462ec355d07"></a>
### `_Api.getStatus`

**ID:** `SYMBOL-f08b3462ec355d07` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:65–66`

```dart
Future<DonationStatus> getStatus()
```

**Účel:** Vrátí dostupný fixture status.

**Vstupy:** _stav.

**Výstup:** `Future<DonationStatus>`.

**Postup:** Přímý návrat konstantního _stav.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-fc4fe5800d62f64f"></a>
### `_Api.preview`

**ID:** `SYMBOL-fc4fe5800d62f64f` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:68–78`

```dart
Future<DonationPreview> preview({
    Map<String, bool>? categories,
    int? intervalDays,
  })
```

**Účel:** Zaznamená počet náhledů a vrátí malou ukázku.

**Vstupy:** categories?, intervalDays? ignorované.

**Výstup:** DonationPreview counts entries 288 a textUKAZKA.

**Postup:** nahledy++ a pevný výsledek.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-8537e50328f6722a"></a>
### `_Api.enable`

**ID:** `SYMBOL-8537e50328f6722a` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:80–95`

```dart
Future<DonationEnableResult> enable({
    required Map<String, bool> categories,
    required int intervalDays,
    required String consentVersion,
  })
```

**Účel:** Zachytí volbu a simuluje výsledek zapnutí.

**Vstupy:** categories, intervalDays, consentVersion.

**Výstup:** DonationEnableResult nebo výjimka.

**Postup:** Při enableChyba throw; uloží kategorie/verzi; vrátí enabled true, donor d-1, kód a uzUkazan.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-3adface68f52b883"></a>
### `_Souhlasy`

**ID:** `SYMBOL-3adface68f52b883` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:98–135`

```dart
class _Souhlasy extends ConsentsRepository
```

**Účel:** Nahradí texty souhlasu a záznam udělení.

**Vstupy:** sTextem a RAMudeleno/verze/otisk.

**Výstup:** Falešné repository.

**Postup:** Vrací text 5/hash-1 nebo prázdnou mapu a uchovává grant argumenty.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-331e79d52881e7a9"></a>
### `_Souhlasy.new`

**ID:** `SYMBOL-331e79d52881e7a9` · **Druh:** constructor · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:99–100`

```dart
_Souhlasy({this.sTextem = true})
      : super(apiClient: ConsentsApiClient(dio: Dio()))
```

**Účel:** Zvolí přítomnost darovacího textu.

**Vstupy:** sTextem=true.

**Výstup:** _Souhlasy.

**Postup:** Uloží flag, super dostane ConsentsApiClient(Dio).

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-860136e3ec952639"></a>
### `_Souhlasy.getTexts`

**ID:** `SYMBOL-860136e3ec952639` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:107–122`

```dart
Future<ConsentTexts> getTexts({String locale = 'cs'})
```

**Účel:** Vrátí pracovní text nebo chybějící purpose.

**Vstupy:** locale=cs, obsah ignorován.

**Výstup:** ConsentTexts version 5 locale cs.

**Postup:** Podle sTextem vloží data_donation se title/body/hash-1/version 5, jinak {}.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-b6a1688fc60a18a3"></a>
### `_Souhlasy.grant`

**ID:** `SYMBOL-b6a1688fc60a18a3` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:124–134`

```dart
Future<void> grant(
    String purpose, {
    required String version,
    String? locale,
    String? textHash,
  })
```

**Účel:** Zapamatuje udělení pro ověření UI.

**Vstupy:** purpose,version,locale?,textHash?.

**Výstup:** `Future<void>`.

**Postup:** Přidá purpose do udeleno a zachytí version/textHash; locale neukládá.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-4d303c528498d5ac"></a>
### `_Uloziste`

**ID:** `SYMBOL-4d303c528498d5ac` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:137–153`

```dart
class _Uloziste extends OdvolaciKodUloziste
```

**Účel:** Simuluje úspěch nebo neúspěch uložení kódu.

**Vstupy:** povede a String? ulozeno.

**Výstup:** Falešný trezor.

**Postup:** Pouze při povede zapíše RAM hodnotu; jeUlozen odvozeno z !=null.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-3b6e790cd8c294b9"></a>
### `_Uloziste.new`

**ID:** `SYMBOL-3b6e790cd8c294b9` · **Druh:** constructor · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:138–138`

```dart
_Uloziste({this.povede = true})
```

**Účel:** Nastaví výsledek budoucího zápisu.

**Vstupy:** povede=true.

**Výstup:** _Uloziste.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-738b344fe08fb840"></a>
### `_Uloziste.uloz`

**ID:** `SYMBOL-738b344fe08fb840` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:143–147`

```dart
Future<bool> uloz(String kod)
```

**Účel:** Podmíněně uchová kód v RAM.

**Vstupy:** String kod.

**Výstup:** `Future<bool>` povede.

**Postup:** Pokud povede, ulozeno=kod; vrátí povede.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-5e2810d4967620fc"></a>
### `_Uloziste.jeUlozen`

**ID:** `SYMBOL-5e2810d4967620fc` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:149–150`

```dart
Future<bool> jeUlozen()
```

**Účel:** Zkontroluje paměťovou kopii.

**Vstupy:** ulozeno.

**Výstup:** `Future<bool>`.

**Postup:** ulozeno!=null.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-46902a03595b0b22"></a>
### `_Uloziste.smaz`

**ID:** `SYMBOL-46902a03595b0b22` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:151–152`

```dart
Future<void> smaz()
```

**Účel:** Splní rozhraní bez změny náhrady.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<void>`.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-9cd2d04ce4a408b3"></a>
### `_pumpuj`

**ID:** `SYMBOL-9cd2d04ce4a408b3` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:155–159`

```dart
Future<void> _pumpuj(WidgetTester tester)
```

**Účel:** Provede omezené čekání testovacího UI.

**Vstupy:** WidgetTester.

**Výstup:** `Future<void>`.

**Postup:** 5×pump 20ms místo pumpAndSettle.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-e64156736fad2bfe"></a>
### `_otevri`

**ID:** `SYMBOL-e64156736fad2bfe` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:161–184`

```dart
Future<void> _otevri(
  WidgetTester tester,
  _Api api,
  _Souhlasy souhlasy, {
  _Uloziste? uloziste,
})
```

**Účel:** Otevře průvodce s explicitními náhradami.

**Vstupy:** Tester,api,souhlasy a volitelné uloziste.

**Výstup:** `Future<void>`.

**Postup:** Nastaví view 1080×2400,pixelRatio2,tearDown reset; MaterialApp cs, průvodce s náhradami a no-op share; pump.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-03a0adf8839607e8"></a>
### `_otevri.@sdilejText:1`

**ID:** `SYMBOL-03a0adf8839607e8` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:179–179`

```dart
(_, __)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.potlaci-systemove-sdileni-kodu-v-testu`

**Účel:** Potlačí systémové sdílení kódu v testu.

**Vstupy:** Dva ignorované řetězce.

**Výstup:** `Future<void>`.

**Postup:** Prázdné async tělo.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-8e2edef8d6c1c1d6"></a>
### `_dale`

**ID:** `SYMBOL-8e2edef8d6c1c1d6` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:186–189`

```dart
Future<void> _dale(WidgetTester tester)
```

**Účel:** Klepne na Pokračovat a posune testovací snímky.

**Vstupy:** WidgetTester.

**Výstup:** `Future<void>`.

**Postup:** Tap f9_dale, pak _pumpuj.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-f517ad6b141b662f"></a>
### `_prepinac`

**ID:** `SYMBOL-f517ad6b141b662f` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:191–193`

```dart
bool _prepinac(WidgetTester tester, String klic)
```

**Účel:** Přečte zapnutí konkrétního kategorijního přepínače.

**Vstupy:** Tester a String klic.

**Výstup:** Bool value.

**Postup:** Vyhledá SwitchListTile klíčem f9_kategorie_klic a vrátí value.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-63c89b78aab4c21f"></a>
### `_naSouhlas`

**ID:** `SYMBOL-63c89b78aab4c21f` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:195–201`

```dart
Future<void> _naSouhlas(WidgetTester tester)
```

**Účel:** Projede první čtyři přechody průvodce.

**Vstupy:** WidgetTester.

**Výstup:** `Future<void>`.

**Postup:** 4×await _dale: kategorie,interval,náhled,souhlas.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-10fc4c6818082d59"></a>
### `_zaskrtni`

**ID:** `SYMBOL-10fc4c6818082d59` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:203–208`

```dart
Future<void> _zaskrtni(WidgetTester tester, String klic)
```

**Účel:** Najde a přepne jedno potvrzení.

**Vstupy:** Tester a klíč.

**Výstup:** `Future<void>`.

**Postup:** ensureVisible, tap, _pumpuj.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-c82ee66b10fe629e"></a>
### `_lzeZapnout`

**ID:** `SYMBOL-c82ee66b10fe629e` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:210–212`

```dart
bool _lzeZapnout(WidgetTester tester)
```

**Účel:** Přečte dostupnost zapínacího tlačítka.

**Vstupy:** WidgetTester.

**Výstup:** Bool onPressed!=null.

**Postup:** Najde FilledButton f9_zapnout a zkontroluje handler.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-1d6a2d44f5877b4d"></a>
### `main`

**ID:** `SYMBOL-1d6a2d44f5877b4d` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:214–393`

```dart
void main()
```

**Účel:** Registruje devět průchodů průvodce.

**Vstupy:** Česká lokalizace a náhrady.

**Výstup:** Registrace testWidgets.

**Postup:** Každý callback nastaví vlastní scénář a tvrzení.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-355b5fb9883e572c"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-355b5fb9883e572c` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:218–237`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.volitelne-zustanou-vypnute-a-nazvy-jidel-jsou-videt`

**Účel:** Volitelné zůstanou vypnuté a názvy jídel jsou vidět.

**Vstupy:** _Api/_Souhlasy a krok kategorií.

**Výstup:** Požadované podmínky: glucose/insulin true; šest volitelných false; nikdy neodchází a názvy jídel viditelné.

**Postup:** Sestaví scénář, provede popsané interakce a expect: glucose/insulin true; šest volitelných false; nikdy neodchází a názvy jídel viditelné.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Fixture má osm kategorií včetně deklarovaného body; není úplným současným katalogem třinácti serverových kategorií, v němž body chybí.

**Volající a návaznosti:** Registrace main.@testWidgets:1 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-9664d707ce6009e9"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-9664d707ce6009e9` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:240–254`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.jadro-je-zamcene`

**Účel:** Jádro je zamčené.

**Vstupy:** Krok kategorií.

**Výstup:** Požadované podmínky: glucose/insulin true a onChanged null; Garmin měnitelný; vysvětlení a názvy viditelné.

**Postup:** Sestaví scénář, provede popsané interakce a expect: glucose/insulin true a onChanged null; Garmin měnitelný; vysvětlení a názvy viditelné.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Neověřuje backend strict validátor.

**Volající a návaznosti:** Registrace main.@testWidgets:2 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-5b4da87bc96c79be"></a>
### `main.@testWidgets:3`

**ID:** `SYMBOL-5b4da87bc96c79be` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:257–281`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.souhlas-vyzaduje-obe-potvrzeni-a-skutecnou-verzi-hash`

**Účel:** Obě potvrzení otevřou souhlasovou bránu a udělení převezme fixture verzi a otisk.

**Vstupy:** Průchod na souhlas; postupné checkboxy; Zapnout.

**Výstup:** Požadované podmínky: nahledy 1; pracovní text; brána false/false/true; grant purpose/version 5/hash-1; enable version 5 a výběr.

**Postup:** Sestaví scénář, provede popsané interakce a expect: nahledy 1; pracovní text; brána false/false/true; grant purpose/version 5/hash-1; enable version 5 a výběr.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Hash je fixture, ne skutečný DB seed.

**Volající a návaznosti:** Registrace main.@testWidgets:3 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-e0dd3b33b5890c2f"></a>
### `main.@testWidgets:4`

**ID:** `SYMBOL-e0dd3b33b5890c2f` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:284–304`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.kod-se-automaticky-ulozi-a-po-pokracovani-zmizi-z-kroku`

**Účel:** Kód se automaticky uloží a po pokračování zmizí z kroku.

**Vstupy:** Úspěšný enable a _Uloziste.

**Výstup:** Požadované podmínky: kód viditelný i uložený v RAM; bez ručního tlačítka; po Dále zmizí; Hotovo bez Zpět.

**Postup:** Sestaví scénář, provede popsané interakce a expect: kód viditelný i uložený v RAM; bez ručního tlačítka; po Dále zmizí; Hotovo bez Zpět.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Není test návratu po neúspěšném uložení.

**Volající a návaznosti:** Registrace main.@testWidgets:4 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-10afa26d3ec0329e"></a>
### `main.@testWidgets:5`

**ID:** `SYMBOL-10afa26d3ec0329e` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:307–322`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.neuspesne-ulozeni-kodu-je-priznano`

**Účel:** Neúspěšné uložení kódu je přiznáno.

**Vstupy:** povede=false.

**Výstup:** Požadované podmínky: kód stále viditelný, chyba a Uložit tlačítko.

**Postup:** Sestaví scénář, provede popsané interakce a expect: kód stále viditelný, chyba a Uložit tlačítko.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Nepřezkouší úspěšné ruční opakování a rodičovský flag.

**Volající a návaznosti:** Registrace main.@testWidgets:5 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-8398f7731274b182"></a>
### `main.@testWidgets:6`

**ID:** `SYMBOL-8398f7731274b182` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:324–333`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.jiz-ukazany-kod-se-nezobrazuje-znovu`

**Účel:** Již ukázaný kód se nezobrazuje znovu.

**Vstupy:** kod=null,uzUkazan=true.

**Výstup:** Požadované podmínky: věta alreadyShown; žádný kódový text.

**Postup:** Sestaví scénář, provede popsané interakce a expect: věta alreadyShown; žádný kódový text.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Neověřuje ztracenou reálnou HTTP odpověď.

**Volající a návaznosti:** Registrace main.@testWidgets:6 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-b07458bc26033cef"></a>
### `main.@testWidgets:7`

**ID:** `SYMBOL-b07458bc26033cef` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:336–342`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.bez-darovaciho-textu-zapnout-nejde`

**Účel:** Bez darovacího textu zapnout nejde.

**Vstupy:** sTextem=false.

**Výstup:** Požadované podmínky: chybějící text,bez checkboxu,tlačítko disabled.

**Postup:** Sestaví scénář, provede popsané interakce a expect: chybějící text,bez checkboxu,tlačítko disabled.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Neověřuje malformed ale nenulový body/hash.

**Volající a návaznosti:** Registrace main.@testWidgets:7 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-b86772a68c3d9735"></a>
### `main.@testWidgets:8`

**ID:** `SYMBOL-b86772a68c3d9735` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:345–373`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.409-zachova-souhlasovy-krok-a-konkretni-duvod`

**Účel:** 409 zachová souhlasový krok a konkrétní důvod.

**Vstupy:** enableChyba409donation_unavailable/no_recipients.

**Výstup:** Požadované podmínky: konkrétní chyba; žádný kód.

**Postup:** Sestaví scénář, provede popsané interakce a expect: konkrétní chyba; žádný kód.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Nesleduje rollback již provedeného grant, který implementace nemá.

**Volající a návaznosti:** Registrace main.@testWidgets:8 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-067b9d96bf326f9d"></a>
### `main.@testWidgets:9`

**ID:** `SYMBOL-067b9d96bf326f9d` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:376–392`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-pruvodce-2026-10-23-test.nedostupnost-vysvetli-pricinu-a-blokuje-postup`

**Účel:** Nedostupnost vysvětlí příčinu a blokuje postup.

**Vstupy:** _ApiNedostupne.

**Výstup:** Požadované podmínky: průvodce důvod server_disabled;bez Dále.

**Postup:** Sestaví scénář, provede popsané interakce a expect: průvodce důvod server_disabled;bez Dále.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Serverový ENV se nečte.

**Volající a návaznosti:** Registrace main.@testWidgets:9 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-c48f46a30e2c97f2"></a>
### `_ApiNedostupne`

**ID:** `SYMBOL-c48f46a30e2c97f2` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:395–403`

```dart
class _ApiNedostupne extends DonationApiClient
```

**Účel:** Nahradí stav serveru disabled větví.

**Vstupy:** Žádná data účtu.

**Výstup:** Falešný klient.

**Postup:** getStatus vrací available=false,server_disabled.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-a73b42c7531e6dc3"></a>
### `_ApiNedostupne.new`

**ID:** `SYMBOL-a73b42c7531e6dc3` · **Druh:** constructor · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:396–396`

```dart
_ApiNedostupne() : super(dio: Dio())
```

**Účel:** Vytvoří klienta nedostupného scénáře.

**Vstupy:** Bez parametrů.

**Výstup:** _ApiNedostupne.

**Postup:** Super s Dio; síťové volání je přepsáno.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-f7399b0966cbbcd1"></a>
### `_ApiNedostupne.getStatus`

**ID:** `SYMBOL-f7399b0966cbbcd1` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:398–402`

```dart
Future<DonationStatus> getStatus()
```

**Účel:** Vrátí nedostupnost jako řádnou odpověď.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<DonationStatus>`.

**Postup:** Const available false a reason server_disabled.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-ec0a5622d07b63ec"></a>
### `_Uloziste`

**ID:** `SYMBOL-ec0a5622d07b63ec` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:27–34`

```dart
class _Uloziste extends OdvolaciKodUloziste
```

**Účel:** Nahradí trezor scénářů stavu bez uloženého kódu.

**Vstupy:** Žádné soukromé hodnoty.

**Výstup:** Falešný trezor.

**Postup:** uloz true, jeUlozen false, smaz no-op.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-0eee4cb774da8be9"></a>
### `_Uloziste.uloz`

**ID:** `SYMBOL-0eee4cb774da8be9` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:28–29`

```dart
Future<bool> uloz(String kod)
```

**Účel:** Simuluje úspěšné uložení bez uchování.

**Vstupy:** String kod ignorován.

**Výstup:** `Future<bool>`true.

**Postup:** Přímý návrat true.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-7ed51c0c70be1fd9"></a>
### `_Uloziste.jeUlozen`

**ID:** `SYMBOL-7ed51c0c70be1fd9` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:30–31`

```dart
Future<bool> jeUlozen()
```

**Účel:** Vrací nepřítomný místní kód.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<bool>`false.

**Postup:** Přímý návrat false.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-cbd69b6d46b780cb"></a>
### `_Uloziste.smaz`

**ID:** `SYMBOL-cbd69b6d46b780cb` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:32–33`

```dart
Future<void> smaz()
```

**Účel:** Potlačí pluginové mazání.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<void>`.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-75052c39e7b0e487"></a>
### `_Api`

**ID:** `SYMBOL-75052c39e7b0e487` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:36–46`

```dart
class _Api extends DonationApiClient
```

**Účel:** Deleguje status na zadanou scénářovou funkci.

**Vstupy:** `Future<DonationStatus>` Function() stav.

**Výstup:** Falešný klient s prázdným seznamem.

**Postup:** getStatus volá stav; listPackages vrací [].

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-fbd50b2271b73524"></a>
### `_Api.new`

**ID:** `SYMBOL-fbd50b2271b73524` · **Druh:** constructor · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:37–37`

```dart
_Api(this.stav) : super(dio: Dio())
```

**Účel:** Převezme scénář statusu.

**Vstupy:** Funkce stav.

**Výstup:** _Api.

**Postup:** Uloží callback a super Dio.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-feed0351e9da05bf"></a>
### `_Api.getStatus`

**ID:** `SYMBOL-feed0351e9da05bf` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:41–42`

```dart
Future<DonationStatus> getStatus()
```

**Účel:** Vyvolá stav nebo chybu zadaného scénáře.

**Vstupy:** stav callback.

**Výstup:** Jeho `Future<DonationStatus>`.

**Postup:** Přímé stav().

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-2050ec4eb39a49de"></a>
### `_Api.listPackages`

**ID:** `SYMBOL-2050ec4eb39a49de` · **Druh:** method · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:44–45`

```dart
Future<List<DonationPackage>> listPackages()
```

**Účel:** Potlačí další serverové balíčky.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<List<DonationPackage>`>[].

**Postup:** Přímý prázdný seznam.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-c5529dd9a0e05534"></a>
### `_http`

**ID:** `SYMBOL-c5529dd9a0e05534` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:48–55`

```dart
DioException _http(int status, Object? data)
```

**Účel:** Vytvoří syntetickou HTTP chybu status endpointu.

**Vstupy:** int status,Object? data.

**Výstup:** DioException.badResponse.

**Postup:** RequestOptions statusPath a Response se zadaným statusCode/data.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-6888673f16d03fbb"></a>
### `_app`

**ID:** `SYMBOL-6888673f16d03fbb` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:57–62`

```dart
Widget _app(Widget child)
```

**Účel:** Obalí testovanou stránku českou lokalizací.

**Vstupy:** Widget child.

**Výstup:** MaterialApp.

**Postup:** cs,delegáty,supportedLocales,home.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-63dc8516f36d9890"></a>
### `_pumpStranku`

**ID:** `SYMBOL-63dc8516f36d9890` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:64–79`

```dart
Future<void> _pumpStranku(
  WidgetTester tester,
  Future<DonationStatus> Function() stav,
)
```

**Účel:** Otevře stavovou stránku s podvrženým statusem.

**Vstupy:** Tester a callback stav.

**Výstup:** `Future<void>`.

**Postup:** Pump _app(DarovaniPage) s továrnou;5×pump 20ms.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-0841fbb4f07bf3b2"></a>
### `_pumpStranku.@vytvorCubit:1`

**ID:** `SYMBOL-0841fbb4f07bf3b2` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:71–71`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.doda-strance-radic-s-falesnym-klientem`

**Účel:** Dodá stránce řadič s falešným klientem.

**Vstupy:** Zachycený stav callback.

**Výstup:** DarovaniCubit.

**Postup:** _Api(stav) a _Uloziste.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-c0639569403dc59a"></a>
### `main`

**ID:** `SYMBOL-c0639569403dc59a` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:81–216`

```dart
void main()
```

**Účel:** Registruje textové a UI scénáře pravidla DK11.

**Vstupy:** cs/en/sk a náhrady.

**Výstup:** Dvě group registrace.

**Postup:** A+B důvody/formátování, C stav stránky.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-c29ec811d06ddfc2"></a>
### `main.@group:1`

**ID:** `SYMBOL-c29ec811d06ddfc2` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:82–133`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.sdruzuje-smlouvy-prekladu-a-formatovani`

**Účel:** Sdružuje smlouvy překladů a formátování.

**Vstupy:** Jazyky cs/en/sk.

**Výstup:** Registrace testů.

**Postup:** Jeden test definovaný v cyklu jazyků a další 3 testy.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-7d977849b53fe683"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-7d977849b53fe683` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:84–105`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.kazdy-znamy-duvod-ma-odlisny-text`

**Účel:** Každý známý důvod má odlišný text.

**Vstupy:** cs/en/sk, kDonationReasonCodes.

**Výstup:** Požadované podmínky: neprázdné,ne fallback,unikátní texty; zvlášť server_unsupported/spojeni.

**Postup:** Sestaví scénář, provede popsané interakce a expect: neprázdné,ne fallback,unikátní texty; zvlášť server_unsupported/spojeni.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Zdrojový test neověřuje jazykovou kvalitu nebo právní správnost.

**Volající a návaznosti:** Registrace main.@group:1.@test:1 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-9a520166c3627a19"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-9a520166c3627a19` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:108–115`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.neznamy-kod-i-null-maji-vysvetleni`

**Účel:** Neznámý kód i null mají vysvětlení.

**Vstupy:** budoucí kód,null,prázdno.

**Výstup:** Požadované podmínky: Neznámý obsahuje Nevíme proč i kód; null/prázdno f9DuvodNevime.

**Postup:** Sestaví scénář, provede popsané interakce a expect: Neznámý obsahuje Nevíme proč i kód; null/prázdno f9DuvodNevime.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Není validace libovolného serverového řetězce.

**Volající a návaznosti:** Registrace main.@group:1.@test:2 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-139bc31ed5763618"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-139bc31ed5763618` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:119–125`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.disabled-text-vysvetluje-pravni-posouzeni`

**Účel:** Text důvodu server_disabled říká, že darování zapíná provozovatel serveru.

**Vstupy:** cs server_disabled.

**Výstup:** Požadované podmínky: text obsahuje provozovatel serveru, neobsahuje slovo právní a obsahuje neodesílá.

**Postup:** Sestaví scénář, provede popsané interakce a expect: obsahuje provozovatel serveru, neobsahuje právní, obsahuje neodesílá.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Text sám není doklad aktuálního skutečného ENV. Do 9. 11. 2026 (R6, cecc8cf35) test vyžadoval zmínku o právním posouzení.

**Volající a návaznosti:** Registrace main.@group:1.@test:3 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-2d81f5ea66f914a3"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-2d81f5ea66f914a3` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:127–132`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.formatovani-respektuje-desetinny-oddelovac-a-datum`

**Účel:** Formátování respektuje desetinný oddělovač a datum.

**Vstupy:** 2500000 a DateTime2026-10-23.

**Výstup:** Požadované podmínky: cs/sk2,5MB;en 2.5MB;cs 23.10.2026 s mezerami.

**Postup:** Sestaví scénář, provede popsané interakce a expect: cs/sk2,5MB;en 2.5MB;cs 23.10.2026 s mezerami.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Neověřuje všechny hranice jednotek a časová pásma.

**Volající a návaznosti:** Registrace main.@group:1.@test:4 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-d328efaa4b3fbd96"></a>
### `main.@group:2`

**ID:** `SYMBOL-d328efaa4b3fbd96` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:135–215`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.sdruzuje-pet-zobrazeni-stranky-stavu`

**Účel:** Sdružuje pět zobrazení stránky stavu.

**Vstupy:** Náhrady serverových stavů.

**Výstup:** Registrace testWidgets.

**Postup:** Definuje disabled,unknown,404,connection a enabled scénáře.

**Vedlejší účinky:** Při případném spuštění jen popsané testovací účinky.

**Chyby a meze:** Náhrada neověřuje skutečný server, trezor nebo plugin. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** Pomocná jednotka tohoto testového souboru.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-e01d08c61c7775e4"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-e01d08c61c7775e4` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:137–157`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.disabled-stav-ukaze-duvod-a-sede-zapnout`

**Účel:** Disabled stav ukáže důvod a šedé Zapnout.

**Vstupy:** available=false,server_disabled.

**Výstup:** Požadované podmínky: Nedostupné,důvod;onPressed null;bez Odvolat.

**Postup:** Sestaví scénář, provede popsané interakce a expect: Nedostupné,důvod;onPressed null;bez Odvolat.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Nepotvrzuje skutečnou konfiguraci serveru.

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:1 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-c1a748767ad606f6"></a>
### `main.@group:2.@testWidgets:1.@_pumpStranku:1`

**ID:** `SYMBOL-c1a748767ad606f6` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:140–143`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.doda-konkretni-statusovy-scenar-1`

**Účel:** Dodá konkrétní statusový scénář 1.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<DonationStatus>` nebo výjimka.

**Postup:** Synteticky available=false,server_disabled.

**Vedlejší účinky:** Žádná skutečná síť.

**Chyby a meze:** Nepotvrzuje skutečnou konfiguraci serveru. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _pumpStranku → _Api.getStatus.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-6b5dc7e94759222a"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-6b5dc7e94759222a` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:160–170`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.chybejici-duvod-nezustane-prazdny`

**Účel:** Chybějící důvod nezůstane prázdný.

**Vstupy:** available=false bez reason.

**Výstup:** Požadované podmínky: Proč Nevíme proč.

**Postup:** Sestaví scénář, provede popsané interakce a expect: Proč Nevíme proč.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Neodlišuje všechny síťové příčiny.

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:2 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-0e6af2ba0c439440"></a>
### `main.@group:2.@testWidgets:2.@_pumpStranku:1`

**ID:** `SYMBOL-0e6af2ba0c439440` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:163–163`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.doda-konkretni-statusovy-scenar-2`

**Účel:** Dodá konkrétní statusový scénář 2.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<DonationStatus>` nebo výjimka.

**Postup:** Synteticky available=false bez reason.

**Vedlejší účinky:** Žádná skutečná síť.

**Chyby a meze:** Neodlišuje všechny síťové příčiny. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _pumpStranku → _Api.getStatus.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-d2ae4b6e9fb2ec8a"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-d2ae4b6e9fb2ec8a` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:173–180`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.status404-se-vysvetli-jako-nepodporovany-server`

**Účel:** Status 404 se vysvětlí jako nepodporovaný server.

**Vstupy:** throw _http404.

**Výstup:** Požadované podmínky: f9ServerNezna.

**Postup:** Sestaví scénář, provede popsané interakce a expect: f9ServerNezna.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Jde o klientskou klasifikaci 404.

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:3 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-8f86c6c41216f2da"></a>
### `main.@group:2.@testWidgets:3.@_pumpStranku:1`

**ID:** `SYMBOL-8f86c6c41216f2da` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:176–176`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.doda-konkretni-statusovy-scenar-3`

**Účel:** Dodá konkrétní statusový scénář 3.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<DonationStatus>` nebo výjimka.

**Postup:** Synteticky throw _http404.

**Vedlejší účinky:** Žádná skutečná síť.

**Chyby a meze:** Jde o klientskou klasifikaci 404. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _pumpStranku → _Api.getStatus.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-85097b6eec87ffc6"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-85097b6eec87ffc6` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:183–194`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.chyba-spojeni-ma-vlastni-text-a-opakovani`

**Účel:** Chyba spojení má vlastní text a opakování.

**Vstupy:** Dio connectionError.

**Výstup:** Požadované podmínky: f9DuvodSpojeni a Zkusit znovu.

**Postup:** Sestaví scénář, provede popsané interakce a expect: f9DuvodSpojeni a Zkusit znovu.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Bez skutečného socketu.

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:4 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-933587c7390b836b"></a>
### `main.@group:2.@testWidgets:4.@_pumpStranku:1`

**ID:** `SYMBOL-933587c7390b836b` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:186–189`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.doda-konkretni-statusovy-scenar-4`

**Účel:** Dodá konkrétní statusový scénář 4.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<DonationStatus>` nebo výjimka.

**Postup:** Synteticky Dio connectionError.

**Vedlejší účinky:** Žádná skutečná síť.

**Chyby a meze:** Bez skutečného socketu. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _pumpStranku → _Api.getStatus.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-1e9219ea8eae0c7d"></a>
### `main.@group:2.@testWidgets:5`

**ID:** `SYMBOL-1e9219ea8eae0c7d` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:197–214`

```dart
(tester)
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.zapnuty-stav-ukaze-pauzu-a-datum`

**Účel:** Zapnutý stav ukáže pauzu a datum.

**Vstupy:** available/enabled/identity true, nextDue30.10..

**Výstup:** Požadované podmínky: Zapnuto,pauza,datum;bez Proč pro ok.

**Postup:** Sestaví scénář, provede popsané interakce a expect: Zapnuto,pauza,datum;bez Proč pro ok.

**Vedlejší účinky:** V tomto běhu žádné UI, soubor, síť nebo plugin nevykonán.

**Chyby a meze:** Není důkaz průchodu. Není termínovou garancí plánovače.

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:5 v main.

**Čas a souběh:** Testovací callback podle své přesné deklarace; nebyl spuštěn.

<a id="symbol-7dbd51daa0e568f3"></a>
### `main.@group:2.@testWidgets:5.@_pumpStranku:1`

**ID:** `SYMBOL-7dbd51daa0e568f3` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:200–206`

```dart
()
```

**Stálá role callbacku:** `donation.test.darovani-stav-dk11-2026-10-23-test.doda-konkretni-statusovy-scenar-5`

**Účel:** Dodá konkrétní statusový scénář 5.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<DonationStatus>` nebo výjimka.

**Postup:** Synteticky available/enabled/identity true, nextDue30.10..

**Vedlejší účinky:** Žádná skutečná síť.

**Chyby a meze:** Není termínovou garancí plánovače. V tomto dokumentačním běhu nevykonáno.

**Volající a návaznosti:** _pumpStranku → _Api.getStatus.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

## Test přijímací schránky a dokumentů

Soubor `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart` přidal F9-S (`0671f3be6`, 25. 10. 2026). RUN10 `e430febf5` (13. 11. 2026, v revizi zdroje vydaného APK 1.46.1+61) přejmenoval skupinu C na „C dokumenty“ a její první test a ve třech testech obrátil tvrzení o NÁVRH: stránka dokumentů ani dialog před výmazem pruh či poznámku NÁVRH neukazují. V revizi zdroje APK 1.46.0+60 (`2aef011b2`) testy pruh NÁVRH ještě vyžadovaly; testy samy nejsou součástí APK. Soubor má 42 jednotek: deset deklarací nejvyšší úrovně, šest skupin a 26 registrací testů. Skupiny jsou ve zdroji v pořadí A, B, C, D, F, E, proto má skupina F číslo 5 a skupina E číslo 6. Lokální funkce `spust` ve skupině D a `setUp`/`tearDown` skupiny E nemají vlastní identitu; popisují je karty skupin. Commit `700456a50` (19. 11. 2026) nahradil ve skupině F smyšlené e-mailové adresy adresami na vyhrazené doméně `example.com`; tvrzení testů se nezměnila. Dokumentace testy jen přečetla, nespustila (NOT_EXECUTED).

<a id="symbol-f027f2fe623a09c0"></a>
### `_Uloziste`

**ID:** `SYMBOL-f027f2fe623a09c0` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:38–47`

```dart
class _Uloziste extends OdvolaciKodUloziste
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Náhrada trezoru odvolacího kódu bez platformního úložiště.

**Vstupy:** Žádné.

**Výstup:** Instance OdvolaciKodUloziste.

**Postup:** uloz vrátí true, jeUlozen false, nacti null, smaz nic.

**Vedlejší účinky:** Žádné; kód se nikam neukládá.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _stranka (DarovaniCubit), spust ve skupině D a test D „Odeslat do schránky“ (nabidnoutOdvolaniPredVymazem).

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-b44cb7da953b7001"></a>
### `_chyba`

**ID:** `SYMBOL-b44cb7da953b7001` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:49–56`

```dart
DioException _chyba(String path, int kod, [dynamic data])
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Vyrobí DioException typu badResponse se zadaným stavovým kódem a tělem.

**Vstupy:** path (cesta požadavku), kod (HTTP stav), volitelné data (tělo odpovědi).

**Výstup:** DioException s Response.

**Postup:** Sestaví RequestOptions(path) a Response se statusCode a data.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jen syntetická chyba; skutečné hlavičky ani síť nejsou. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy skupin A, B, C, D a E (chyby 404, 409 a 502).

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-f403c9a9ac3f1b28"></a>
### `_Api`

**ID:** `SYMBOL-f403c9a9ac3f1b28` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:58–121`

```dart
class _Api extends DonationApiClient
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Náhrada klienta darování: scénářové odpovědi a záznam volání.

**Vstupy:** Povinný stav (DonationStatus); volitelné balicky, odeslaniChyba, stavChyba, odvolani, dokumenty, dokumentyChyba.

**Výstup:** DonationApiClient s Dio() bez sítě.

**Postup:** Každá přepsaná metoda zapíše do seznamu volani značku (`status`, `send:<id>`, `revocation_send`, `revoke`, `documents:<jazyk>`). getStatus vyhodí stavChyba, jinak vrátí stav; listPackages vrátí balicky; sendPackage a sendRevocation vyhodí odeslaniChyba, jinak vrátí úspěch (sendPackage se sentAt 25. 10. 2026); revoke přepne stav na revoked se schránkou a vrátí odvolani; getDocuments vyhodí dokumentyChyba, jinak vrátí dokumenty.

**Vedlejší účinky:** Mění jen vlastní stav (stav po revoke) a seznam volani.

**Chyby a meze:** revoke bez nastaveného odvolani a getDocuments bez dokumentů skončí chybou null check. Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Všechny skupiny kromě čistě modelových testů.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-931661b82b18df9c"></a>
### `_app`

**ID:** `SYMBOL-931661b82b18df9c` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:123–128`

```dart
Widget _app(Widget child)
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Obalí widget do MaterialApp s českou lokalizací.

**Vstupy:** child.

**Výstup:** MaterialApp.

**Postup:** locale cs, delegáti a podporované jazyky z AppLocalizations, home: child.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _stranka, testy skupin C, D a F.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-bf5c1dbc45d2c7ed"></a>
### `_pumpuj`

**ID:** `SYMBOL-bf5c1dbc45d2c7ed` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:132–136`

```dart
Future<void> _pumpuj(WidgetTester tester) async
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Posune čas widgetového testu o 12 × 50 ms.

**Vstupy:** WidgetTester.

**Výstup:** `Future<void>`.

**Postup:** Dvanáctkrát tester.pump(50 ms). Podle komentáře místo pumpAndSettle, protože stránka má spinner; dialogy stihnou animaci zavření.

**Vedlejší účinky:** Jen čas testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Většina widgetových testů souboru.

**Čas a souběh:** Celkem 600 ms simulovaného času.

<a id="symbol-c517526ec63b459b"></a>
### `_vysokaPlocha`

**ID:** `SYMBOL-c517526ec63b459b` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:139–143`

```dart
void _vysokaPlocha(WidgetTester tester)
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Nastaví plochu 800 × 3000 px, aby ListView postavil všechny karty.

**Vstupy:** WidgetTester.

**Výstup:** void.

**Postup:** physicalSize 800×3000, devicePixelRatio 1, addTearDown(tester.view.reset).

**Vedlejší účinky:** Změní pohled testu do konce testu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _stranka.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-fbe5f95bb8cde62a"></a>
### `_stranka`

**ID:** `SYMBOL-fbe5f95bb8cde62a` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:145–155`

```dart
Future<void> _stranka(WidgetTester tester, _Api api) async
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Postaví stránku darování s náhradním klientem a trezorem.

**Vstupy:** WidgetTester, _Api.

**Výstup:** `Future<void>`.

**Postup:** _vysokaPlocha, pumpWidget(_app(DarovaniPage(vytvorCubit: DarovaniCubit(api, _Uloziste())))), _pumpuj.

**Vedlejší účinky:** Widgetový strom testu.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy skupiny B a test F „stav: zapnuté volby…“.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-3b6fce1fabec49db"></a>
### `_pripraveny`

**ID:** `SYMBOL-3b6fce1fabec49db` · **Druh:** constant · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:157–157`

```dart
const _pripraveny = DonationPackage(id: 5, kind: 'data', status: 'ready')
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Připravený datový balíček 5 pro testy odeslání.

**Vstupy:** Žádné.

**Výstup:** DonationPackage.

**Postup:** Konstanta.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testy skupiny B s klíčem f9_odeslat_5.

**Čas a souběh:** Konstanta kompilace.

<a id="symbol-bc75f1c8f2eb0b1c"></a>
### `main`

**ID:** `SYMBOL-bc75f1c8f2eb0b1c` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:159–843`

```dart
void main()
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je i v revizi zdroje APK 1.46.0+60 (`2aef011b2`, ř. 159–839), ale RUN10 `e430febf5` (13. 11. 2026, v revizi zdroje vydaného APK 1.46.1+61) v jejím těle změnil skupinu C a test D:3; popis platí pro repozitář.

**Účel:** Registruje šest skupin testů přijímací schránky (A, B, C, D, F, E v pořadí zdroje).

**Vstupy:** Žádné.

**Výstup:** Registrace group a testů.

**Postup:** ensureInitialized, česká lokalizace l10n pro očekávané texty, šest group(...).

**Vedlejší účinky:** Žádné při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** flutter_test runner.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-2f2735cee4b05e6a"></a>
### `main.@group:1`

**ID:** `SYMBOL-2f2735cee4b05e6a` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:163–236`

```dart
()
```

**Název testu:** `A modely a chyby`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Skupina A: převody JSON modelů darování a kód důvodu chyby.

**Vstupy:** Žádné parametry.

**Výstup:** Registrace testů skupiny.

**Postup:** Tři test(...).

**Vedlejší účinky:** Žádné při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:1 v main.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-4cff6c4d0e4806da"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-4cff6c4d0e4806da` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:164–182`

```dart
()
```

**Název testu:** `status čte dropbox_configured a last_sent_at; chybí ⇒ null_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Stav darování čte schránku a poslední odeslání; starší server dá null.

**Vstupy:** Žádné parametry; syntetické JSON nebo náhrady.

**Výstup:** Výsledek expect.

**Postup:** DonationStatus.fromJson s dropbox_configured true a last_sent_at ⇒ dropboxConfigured true, lastSentAt 24. 10. 2026 3:00 UTC, odesilaAutomaticky true. Bez polí ⇒ obě null a odesilaAutomaticky false.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:1.@test:1 v main.@group:1.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-fe79a006f7e1ae25"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-fe79a006f7e1ae25` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:184–214`

```dart
()
```

**Název testu:** `balíček čte sent_at / send_error; výsledek odeslání; dokumenty_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Balíček, výsledek odeslání a dokumenty čtou nová pole.

**Vstupy:** Žádné parametry; syntetické JSON nebo náhrady.

**Výstup:** Výsledek expect.

**Postup:** DonationPackage.fromJson se sent_at a send_error ⇒ jeOdeslan true a sendError dropbox_unreachable. DonationSendResult se status already_sent ⇒ uzDrive true. DonationDocuments se status draft ⇒ jeNavrh true a z dokumentů zůstane jen platný objekt (souhlas); prázdný JSON ⇒ jeNavrh true (neznámý stav se bere jako návrh).

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:1.@test:2 v main.@group:1.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-f68d9981c962d33d"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-f68d9981c962d33d` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:216–235`

```dart
()
```

**Název testu:** `404 bez kódu na nové cestě ⇒ server_unsupported; s kódem ⇒ kód_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Kód důvodu chyby rozliší starší server a kód ze serveru.

**Vstupy:** Žádné parametry; syntetické JSON nebo náhrady.

**Výstup:** Výsledek expect.

**Postup:** DonationApiChyba.z(404 bez kódu).kodDuvodu(noveRozhrani: true) = kDonationServerUnsupported, bez noveRozhrani = nevime. 409 s reason_code dropbox_not_configured ⇒ tento kód.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:1.@test:3 v main.@group:1.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-ebb8783121e5f85a"></a>
### `main.@group:2`

**ID:** `SYMBOL-ebb8783121e5f85a` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:238–415`

```dart
()
```

**Název testu:** `B stránka darování`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Skupina B: stav schránky na stránce darování, Odeslat teď a odvolání do schránky.

**Vstupy:** Žádné parametry.

**Výstup:** Registrace testů skupiny.

**Postup:** Osm testWidgets(...).

**Vedlejší účinky:** Žádné při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2 v main.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-3a77d08654b9750d"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-3a77d08654b9750d` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:239–258`

```dart
(tester)
```

**Název testu:** `zapnuto + schránka ⇒ „automaticky 1× denně" + poslední odeslání_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Zapnuté darování se schránkou ukáže automatické odesílání a datum posledního odeslání.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Stav enabled, dropboxConfigured, lastSentAt 24. 10. 2026 12:00 ⇒ text f9SchrankaAutomaticky, f9PosledniOdeslani(24. 10. 2026) a vypínač f9_pauza.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:1 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-1f29c56b00476f23"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-1f29c56b00476f23` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:260–271`

```dart
(tester)
```

**Název testu:** `zapnuto + schránka, nic neodesláno ⇒ „Zatím nic"_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Bez odeslání ukáže „Zatím nic“.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Stav enabled a dropboxConfigured bez lastSentAt ⇒ text f9ZatimNeodeslano.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:2 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-68b0d1a74753263d"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-68b0d1a74753263d` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:273–287`

```dart
(tester)
```

**Název testu:** `schránka nenastavená ⇒ věta proč, ⛔ „Odeslat teď"_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Nenastavená schránka: věta proč, bez Odeslat teď.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** dropboxConfigured false a připravený balíček 5 ⇒ klíč f9_schranka_nenastavena, žádný f9_odeslat_5 ani f9_schranka_auto.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:3 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-0598fc43e7550fd1"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-0598fc43e7550fd1` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:289–298`

```dart
(tester)
```

**Název testu:** `starší server (bez pole) ⇒ „server to zatím neumí", ⛔ tlačítko_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Starší server bez pole schránky: „server to zatím neumí“, bez tlačítka.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Stav bez dropboxConfigured ⇒ text f9SchrankaServerNeumi, žádný f9_odeslat_5.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:4 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-c9d0443aa2853337"></a>
### `main.@group:2.@testWidgets:5`

**ID:** `SYMBOL-c9d0443aa2853337` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:300–321`

```dart
(tester)
```

**Název testu:** `„Odeslat teď" jen po potvrzení dialogu_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Odeslat teď jde až po potvrzení dialogu.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Klepnutí na f9_odeslat_5 otevře f9_odeslat_dialog a send:5 ještě není ve volani; po f9_odeslat_potvrdit je send:5 ve volani a text f9SchrankaOdeslano.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:5 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-f23fce56aeee5886"></a>
### `main.@group:2.@testWidgets:6`

**ID:** `SYMBOL-f23fce56aeee5886` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:323–349`

```dart
(tester)
```

**Název testu:** `chyba odeslání ⇒ konkrétní důvod_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Chyba odeslání ukáže konkrétní důvod.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** sendPackage vyhodí 502 s reason_code dropbox_unreachable ⇒ po potvrzení text f9ChybaAkce(f9DuvodDropboxUnreachable).

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:6 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-b02d7a685dcdefc6"></a>
### `main.@group:2.@testWidgets:7`

**ID:** `SYMBOL-b02d7a685dcdefc6` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:351–382`

```dart
(tester)
```

**Název testu:** `odeslaný balíček ⇒ datum, ⛔ tlačítko; send_error ⇒ důvod_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Odeslaný balíček ukáže datum bez tlačítka, balíček s chybou důvod a tlačítko.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Balíček 6 se sentAt 25. 10. 2026 ⇒ f9BalicekOdeslan(25. 10. 2026) a žádný f9_odeslat_6; balíček 7 se sendError dropbox_rejected ⇒ f9BalicekOdeslaniChyba(f9DuvodDropboxRejected) a f9_odeslat_7.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:7 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-197adf0fbf650496"></a>
### `main.@group:2.@testWidgets:8`

**ID:** `SYMBOL-197adf0fbf650496` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:384–414`

```dart
(tester)
```

**Název testu:** `po odvolání nabídne „Odeslat odvolání do schránky"_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Po odvolání nabídne odeslání odvolání do schránky.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** f9_odvolat a f9_odvolat_potvrdit ⇒ f9_odvolani_do_schranky a f9_odvolani_sdilet; klepnutí ⇒ revocation_send ve volani a text f9OdvolaniOdeslano.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:2.@testWidgets:8 v main.@group:2.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-8b40590a24d0a40f"></a>
### `main.@group:3`

**ID:** `SYMBOL-8b40590a24d0a40f` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:419–466`

```dart
()
```

**Název testu:** `C dokumenty`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotku změnil RUN10 `e430febf5` (13. 11. 2026, v revizi zdroje vydaného APK 1.46.1+61); popis platí pro repozitář.

**Účel:** Skupina C: dokumenty darování bez pruhu NÁVRH, starší server a jednoduchý markdown.

**Vstupy:** Žádné parametry.

**Výstup:** Registrace testů skupiny.

**Postup:** Dva testWidgets(...) a jeden test(...). V revizi zdroje APK 1.46.0+60 (`2aef011b2`) se skupina jmenovala „C dokumenty (NÁVRH)“ a hlídala pruh NÁVRH; RUN10 `e430febf5` ji přejmenoval.

**Vedlejší účinky:** Žádné při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:3 v main.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-ae54c758febc1c92"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-ae54c758febc1c92` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:420–445`

```dart
(tester)
```

**Název testu:** `bez pruhu NÁVRH + seznam v jazyce appky_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotku změnil RUN10 `e430febf5` (13. 11. 2026, v revizi zdroje vydaného APK 1.46.1+61); popis platí pro repozitář.

**Účel:** Dokumenty se ukážou bez pruhu NÁVRH v jazyce aplikace.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** DarovaniDokumentyPage(nacti: api.getDocuments) se stavem draft ⇒ volání documents:cs, žádný klíč f9_dokumenty_navrh ani text obsahující NÁVRH, název Souhlas s darováním a f9DokumentyVerze(v-test). V revizi zdroje APK 1.46.0+60 (`2aef011b2`) se test jmenoval „pruh NÁVRH + seznam v jazyce appky_2026_10_25“ a pruh f9DokumentyNavrhPruh naopak vyžadoval.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:3.@testWidgets:1 v main.@group:3.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-6c8bcbb000a9b45e"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-6c8bcbb000a9b45e` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:447–459`

```dart
(tester)
```

**Název testu:** `starší server 404 ⇒ „zatím neumí", ⛔ pád_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotku změnil RUN10 `e430febf5` (13. 11. 2026, v revizi zdroje vydaného APK 1.46.1+61); popis platí pro repozitář.

**Účel:** Starší server bez dokumentů: věta „zatím neumí“, žádný pád.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** getDocuments vyhodí 404 ⇒ text f9DokumentyServerNeumi a žádný f9_dokumenty_navrh. V revizi zdroje APK 1.46.0+60 (`2aef011b2`) test naopak vyžadoval pruh f9DokumentyNavrhPruh.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:3.@testWidgets:2 v main.@group:3.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-aa581c65df2f6baa"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-aa581c65df2f6baa` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:461–465`

```dart
()
```

**Název testu:** `markdown: tučné úseky, ⛔ hvězdičky v textu_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Jednoduchý markdown převede `**text**` na tučný úsek bez hvězdiček.

**Vstupy:** Žádné parametry; syntetické JSON nebo náhrady.

**Výstup:** Výsledek expect.

**Postup:** `ProstyMarkdown.radekNaUseky('a **b** c', null)` ⇒ spojený text `a b c` a druhý úsek s FontWeight.w700.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:3.@test:1 v main.@group:3.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-1fa1c2938f3dc225"></a>
### `main.@group:4`

**ID:** `SYMBOL-1fa1c2938f3dc225` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:468–634`

```dart
()
```

**Název testu:** `D výmaz účtu — nabídka odvolání (K-F9-1)`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je i v revizi zdroje APK 1.46.0+60 (`2aef011b2`, ř. 465–630), ale RUN10 `e430febf5` (13. 11. 2026, v revizi zdroje vydaného APK 1.46.1+61) v ní změnil test D:3 (poznámka f9_vymaz_navrh); popis platí pro repozitář.

**Účel:** Skupina D: nabídka odvolání před výmazem účtu (nabidnoutOdvolaniPredVymazem).

**Vstupy:** Žádné parametry.

**Výstup:** Registrace testů skupiny.

**Postup:** Lokální funkce spust a šest testWidgets(...). spust(tester, api) postaví tlačítko SPUSTIT, které zavolá nabidnoutOdvolaniPredVymazem(context, api, _Uloziste()), klepne na něj, posune čas a vrátí výsledek (null, dokud dialog čeká).

**Vedlejší účinky:** Žádné při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:4 v main.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-03418544710f5baa"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-03418544710f5baa` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:494–503`

```dart
(tester)
```

**Název testu:** `starší server 404 ⇒ výmaz pokračuje bez dialogu_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Starší server (404 na stav) nevyvolá dialog; výmaz pokračuje.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** getStatus vyhodí 404 ⇒ spust vrátí true a dialog f9_vymaz_odvolani_dialog chybí.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:4.@testWidgets:1 v main.@group:4.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-eae8d8383e42c636"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-eae8d8383e42c636` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:505–509`

```dart
(tester)
```

**Název testu:** `bez darování ⇒ bez dialogu_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Bez darování žádný dialog.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Stav available false ⇒ spust vrátí true a dialog chybí.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:4.@testWidgets:2 v main.@group:4.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-66a3955a2adf6c4c"></a>
### `main.@group:4.@testWidgets:3`

**ID:** `SYMBOL-66a3955a2adf6c4c` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:511–529`

```dart
(tester)
```

**Název testu:** `darování ⇒ dialog; „Zpět" ⇒ výmaz se nespustí_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotku změnil RUN10 `e430febf5` (13. 11. 2026, v revizi zdroje vydaného APK 1.46.1+61); popis platí pro repozitář.

**Účel:** Dárce dostane dialog; Zpět výmaz nespustí ani neodvolá.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Zapnuté darování se schránkou ⇒ f9_vymaz_odvolani_dialog, žádná poznámka f9_vymaz_navrh, tlačítko f9_vymaz_do_schranky; f9_vymaz_zpet dialog zavře a revoke ve volani není. V revizi zdroje APK 1.46.0+60 (`2aef011b2`) test poznámku f9_vymaz_navrh naopak vyžadoval; RUN10 `e430febf5` ji odstranil.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:4.@testWidgets:3 v main.@group:4.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-914368052b25a011"></a>
### `main.@group:4.@testWidgets:4`

**ID:** `SYMBOL-914368052b25a011` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:531–571`

```dart
(tester)
```

**Název testu:** `„Odeslat do schránky" ⇒ odvolá + odešle, pak pokračuje_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Odeslat do schránky odvolá, odešle odvolání a výmaz pokračuje.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Vlastní tlačítko SPUSTIT; f9_vymaz_do_schranky ⇒ volání revoke a revocation_send v tomto pořadí, výsledek true a text f9OdvolaniOdeslano.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:4.@testWidgets:4 v main.@group:4.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-02b92f68aa4dc9a8"></a>
### `main.@group:4.@testWidgets:5`

**ID:** `SYMBOL-02b92f68aa4dc9a8` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:573–613`

```dart
(tester)
```

**Název testu:** `odeslání selže ⇒ důvod + kód, nabídka znovu (⛔ tiché selhání)_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Selhání odeslání odvolání ukáže důvod a kód a nabídne dialog znovu.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** sendRevocation vyhodí 502 dropbox_unreachable ⇒ f9OdvolaniOdeslaniChyba(f9DuvodDropboxUnreachable) a f9OdvolaniKod(KOD-1234); po Zavřít znovu dialog; f9_vymaz_bez ⇒ revoke ve volani jen jednou.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:4.@testWidgets:5 v main.@group:4.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-a924fe606bb64bf5"></a>
### `main.@group:4.@testWidgets:6`

**ID:** `SYMBOL-a924fe606bb64bf5` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:615–633`

```dart
(tester)
```

**Název testu:** `už odvolané, neodeslané ⇒ nabídne odeslat bez revoke_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Už odvolané a neodeslané: nabídne odeslání bez nového odvolání.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Stav revoked s balíčkem odvolání 9 ⇒ spust vrátí null (čeká dialog); f9_vymaz_do_schranky ⇒ revocation_send, ale ne revoke.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:4.@testWidgets:6 v main.@group:4.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-72f269a58cf16c5b"></a>
### `main.@group:5`

**ID:** `SYMBOL-72f269a58cf16c5b` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:636–767`

```dart
()
```

**Název testu:** `F volitelný kontakt a domácnost`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Skupina F: volitelný kontakt a sdílení domácnosti (modely, PUT /settings, KontaktVolby, karta stavu).

**Vstupy:** Žádné parametry.

**Výstup:** Registrace testů skupiny.

**Postup:** Dva test(...) a dva testWidgets(...).

**Vedlejší účinky:** Žádné při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:5 v main.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-6b605e759e084ba7"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-6b605e759e084ba7` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:637–662`

```dart
()
```

**Název testu:** `settings čte volby; chybí ⇒ null; kořen statusu jako záloha_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Volby kontaktu a domácnosti se čtou ze settings, záložně z kořene; chybějící jsou null.

**Vstupy:** Žádné parametry; syntetické JSON nebo náhrady.

**Výstup:** Výsledek expect.

**Postup:** settings s contact_opt_in, contact_email a share_household ⇒ hodnoty v DonationStatus.settings; tytéž klíče v kořeni ⇒ contactOptIn false; bez klíčů ⇒ null. jePlatnyEmail přijme adresu s doménou a odmítne neúplnou a bez zavináče.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:5.@test:1 v main.@group:5.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-b167877179c56d1a"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-b167877179c56d1a` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:664–699`

```dart
()
```

**Název testu:** `PUT /settings: vypnutý kontakt ⇒ e-mail null (smazat); starší volání bez nových klíčů_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** PUT /settings pošle při vypnutém kontaktu e-mail null; volání bez nových parametrů nové klíče neposílá.

**Vstupy:** Žádné parametry; syntetické JSON nebo náhrady.

**Výstup:** Výsledek expect.

**Postup:** Skutečný DonationApiClient s Dio, jehož interceptor zachytí tělo a vrátí 200. První putSettings (contactOptIn false, e-mail, shareHousehold true) ⇒ contact_opt_in false, klíč contact_email s hodnotou null, share_household true. Druhé volání jen s kategoriemi a intervalem ⇒ bez contact_opt_in a share_household.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:5.@test:2 v main.@group:5.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-bda9255dd9753515"></a>
### `main.@group:5.@testWidgets:1`

**ID:** `SYMBOL-bda9255dd9753515` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:701–745`

```dart
(tester)
```

**Název testu:** `volby: starší server ⇒ nic; zapnutý kontakt ⇒ varování a kontrola e-mailu_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** KontaktVolby: na starším serveru nic, se zapnutým kontaktem varování a kontrola e-mailu.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** ukaz false ⇒ žádný f9_kontakt_volby. ukaz true ⇒ f9KontaktVarovani a f9DomacnostVolba, pole e-mailu skryté; po přepnutí f9_kontakt_prepinac kontakt true, chyba f9KontaktEmailChyba a emailOk false; po zadání platné adresy chyba zmizí a emailOk true.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:5.@testWidgets:1 v main.@group:5.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-5e3f3a8e4e590885"></a>
### `main.@group:5.@testWidgets:2`

**ID:** `SYMBOL-5e3f3a8e4e590885` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:747–766`

```dart
(tester)
```

**Název testu:** `stav: zapnuté volby jsou vidět na kartě_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Zapnuté volby jsou vidět na kartě stavu.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Stav s contactOptIn, contactEmail a shareHousehold ⇒ texty f9KontaktStav(adresa) a f9DomacnostStav.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:5.@testWidgets:2 v main.@group:5.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-f36f3a48d1531183"></a>
### `main.@group:6`

**ID:** `SYMBOL-f36f3a48d1531183` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:769–842`

```dart
()
```

**Název testu:** `E výmaz účtu v Moje data`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Skupina E: výmaz účtu v Moje data s nabídkou odvolání.

**Vstupy:** Žádné parametry.

**Výstup:** Registrace testů skupiny.

**Postup:** setUp, tearDown a dva testWidgets(...). setUp vynuluje GetIt a zaregistruje DataSubjectApiClient (Dio bez sítě), _Auth a nové _Api se stavem darování zapnuto; tearDown GetIt vynuluje.

**Vedlejší účinky:** GetIt jen ve skupině E.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:6 v main.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-be6acd8c3791ecc6"></a>
### `main.@group:6.@testWidgets:1`

**ID:** `SYMBOL-be6acd8c3791ecc6` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:786–811`

```dart
(tester)
```

**Název testu:** `dárce: nejdřív nabídka odvolání, „bez" ⇒ dál varování o výmazu_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Dárce v Moje data dostane nejdřív nabídku odvolání, po „bez“ varování o výmazu.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** GoRouter s /my-data a MyDataPage; my_data_delete_account ⇒ f9_vymaz_odvolani_dialog bez f9_vymaz_do_schranky (stav bez schránky); f9_vymaz_bez ⇒ delete_warning_dialog.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:6.@testWidgets:1 v main.@group:6.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-1fe69b29027fd8b2"></a>
### `main.@group:6.@testWidgets:2`

**ID:** `SYMBOL-1fe69b29027fd8b2` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:813–841`

```dart
(tester)
```

**Název testu:** `server darování nezná ⇒ rovnou varování (⛔ blok)_2026_10_25`

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Server bez darování: rovnou varování o výmazu, nic neblokuje.

**Vstupy:** WidgetTester a náhrady _Api/_Uloziste.

**Výstup:** Výsledek expect.

**Postup:** Přeregistrovaný _Api s 404 na stav; my_data_delete_account ⇒ žádný dialog odvolání, rovnou delete_warning_dialog.

**Vedlejší účinky:** Widgetový strom a seznam volani náhrady; žádná síť.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Registrace main.@group:6.@testWidgets:2 v main.@group:6.

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

<a id="symbol-0c4f7e6ee50b48d3"></a>
### `_Auth`

**ID:** `SYMBOL-0c4f7e6ee50b48d3` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_schranka_2026_10_25_test.dart:845–858`

```dart
class _Auth implements AuthRepository
```

**Platnost:** Testový kód repozitáře (soubor od `0671f3be6`, F9-S); testy nejsou součástí APK. Jednotka je v revizi zdroje APK 1.46.0+60 (`2aef011b2`), vydaného APK 1.46.1+61 (`e0aa438f1`) i na HEAD shodná.

**Účel:** Náhrada AuthRepository pro GetIt ve skupině E.

**Vstupy:** Žádné.

**Výstup:** Instance AuthRepository.

**Postup:** purgeLocalAccountData, forceLogout, logout a login nic nedělají; tryAutoLogin vrátí false; isAuthenticated true.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Náhrada neověřuje skutečný server, schránku ani trezor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:6 (setUp registruje _Auth).

**Čas a souběh:** Časování vyplývá ze zdrojového testu; žádné měření běhu.

## Test odeslaného balíčku

Soubor `mobile/test/presentation/darovani/darovani_odeslany_balicek_2026_11_13_test.dart` (111 řádků, SHA-256 `6dc1f48a7bca…`) přidal commit `f438c1f66`. Ověřuje, že odeslaný datový balíček nemá tlačítka [Náhled, Stáhnout a sdílet ani Smazat](darovani-dat-stranka.md#symbol-075f7d19295f2599), má vysvětlující větu a období bez času, a že připravený balíček tlačítka má. Klient darování i trezor odvolacího kódu jsou náhradní, server ani telefon se nepoužívají. Testy jsou jen přečtené, ne spuštěné.

<a id="symbol-da764b7e6695cda8"></a>
### `_Uloziste`

**ID:** `SYMBOL-da764b7e6695cda8` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_odeslany_balicek_2026_11_13_test.dart:15–24`

```dart
class _Uloziste extends OdvolaciKodUloziste
```

**Platnost:** Testový kód repozitáře od `f438c1f66` (13. 11. 2026); testy nejsou součástí APK. Chování, které test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); starší APK 1.46.0+60 (zdroj `2aef011b2`) ho ještě nemá.

**Účel:** Náhradní trezor odvolacího kódu, který vždy hlásí uložený kód.

**Vstupy:** Žádné.

**Výstup:** Instance OdvolaciKodUloziste pro DarovaniCubit.

**Postup:** uloz a jeUlozen vrátí true, nacti vrátí null, smaz nic nedělá.

**Vedlejší účinky:** Žádné; skutečné zabezpečené úložiště telefonu se nepoužívá.

**Chyby a meze:** Nesimuluje chybu ani skutečný plugin. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _stranka (DarovaniCubit(api: …, uloziste: _Uloziste())).

**Čas a souběh:** Asynchronní metody vracejí hned.

<a id="symbol-9f7bdc184a10c1ff"></a>
### `_Api`

**ID:** `SYMBOL-9f7bdc184a10c1ff` · **Druh:** class · **Zdroj:** `mobile/test/presentation/darovani/darovani_odeslany_balicek_2026_11_13_test.dart:26–41`

```dart
class _Api extends DonationApiClient
```

**Platnost:** Testový kód repozitáře od `f438c1f66` (13. 11. 2026); testy nejsou součástí APK. Chování, které test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); starší APK 1.46.0+60 (zdroj `2aef011b2`) ho ještě nemá.

**Účel:** Náhradní klient darování se zapnutým darováním a pevným seznamem balíčků.

**Vstupy:** balicky: seznam DonationPackage pro listPackages; nadřazený klient dostane Dio() bez serveru.

**Výstup:** Instance DonationApiClient pro DarovaniCubit.

**Postup:** getStatus vrátí DonationStatus(available, enabled, consentGranted, identityExists a dropboxConfigured = true); listPackages vrátí balicky. Ostatní metody klienta nepřepisuje.

**Vedlejší účinky:** Žádné HTTP; Dio se jen vytvoří.

**Chyby a meze:** Nepřepsané metody by šly na skutečné Dio bez serveru; oba testy je podle zdroje nevolají. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** _stranka.

**Čas a souběh:** Asynchronní metody vracejí hned.

<a id="symbol-4697ecd6151d037a"></a>
### `_stranka`

**ID:** `SYMBOL-4697ecd6151d037a` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_odeslany_balicek_2026_11_13_test.dart:43–61`

```dart
Future<void> _stranka(WidgetTester tester, List<DonationPackage> b) async
```

**Platnost:** Testový kód repozitáře od `f438c1f66` (13. 11. 2026); testy nejsou součástí APK. Chování, které test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); starší APK 1.46.0+60 (zdroj `2aef011b2`) ho ještě nemá.

**Účel:** Postaví stránku darování v češtině s náhradním klientem a danými balíčky.

**Vstupy:** WidgetTester a seznam balíčků b.

**Výstup:** `Future<void>`.

**Postup:** Nastaví plochu 800 × 3000 a poměr pixelů 1 (reset v addTearDown), pumpWidget(MaterialApp(locale cs, delegáty AppLocalizations, home DarovaniPage(vytvorCubit: DarovaniCubit(api: _Api(b), uloziste: _Uloziste())))) a dvanáctkrát pump po 50 ms.

**Vedlejší účinky:** Widgetový strom testu a velikost testovací plochy.

**Chyby a meze:** Pevný počet pump místo pumpAndSettle; server, telefon ani skutečné úložiště se nepoužívají. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@testWidgets:1 a main.@testWidgets:2.

**Čas a souběh:** Asynchronní; čeká jen na testovací pump.

<a id="symbol-26402259fa5b3e85"></a>
### `main`

**ID:** `SYMBOL-26402259fa5b3e85` · **Druh:** function · **Zdroj:** `mobile/test/presentation/darovani/darovani_odeslany_balicek_2026_11_13_test.dart:63–111`

```dart
void main()
```

**Platnost:** Testový kód repozitáře od `f438c1f66` (13. 11. 2026); testy nejsou součástí APK. Chování, které test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); starší APK 1.46.0+60 (zdroj `2aef011b2`) ho ještě nemá.

**Účel:** Registruje dva widgetové testy karty balíčku na stránce darování.

**Vstupy:** Žádné.

**Výstup:** void; registrace testů.

**Postup:** Načte české texty lookupAppLocalizations(cs) do l10n a zaregistruje dva testWidgets. V obou je lokální pomocná funkce v(text), která hledá text jen uvnitř karty balíčku (klíč `f9_balicek_<id>`).

**Vedlejší účinky:** Registrace testů v rámci flutter_test.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Spouštěč flutter test.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-da223e8d0abb1d76"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-da223e8d0abb1d76` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_odeslany_balicek_2026_11_13_test.dart:66–97`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f438c1f66` (13. 11. 2026); testy nejsou součástí APK. Chování, které test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); starší APK 1.46.0+60 (zdroj `2aef011b2`) ho ještě nemá.

**Jméno testu:** „odeslaný balíček: bez Náhledu / Stáhnout / Smazat, s vysvětlením_2026_11_13“

**Účel:** Widgetový test: odeslaný datový balíček nemá Náhled, Stáhnout a sdílet ani Smazat, má vysvětlující větu a období bez času.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Balíček id 7, kind data, status sent, sentAt 13. 11. 2026 14:00, periodFrom 2017-02-24T17:00:00.000+00:00 a periodTo 2018-01-26T06:31:28.000+00:00. Karta f9_balicek_7 existuje právě jednou; uvnitř je právě jednou f9BalicekOdeslanNaServeruNeni a není f9BalicekNahled, f9BalicekSdilet ani f9BalicekSmazat. Žádný text karty neobsahuje „T17:00:00“ a právě jeden obsahuje „2017“.

**Vedlejší účinky:** Widgetový strom testu.

**Chyby a meze:** Kontrola „2017“ předpokládá, že místní datum okraje období leží v roce 2017 (platí pro běžná časová pásma). Odvolací zprávu ve stavu sent test nezkouší. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

<a id="symbol-a30d5676b1516c6c"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-a30d5676b1516c6c` · **Druh:** callback · **Zdroj:** `mobile/test/presentation/darovani/darovani_odeslany_balicek_2026_11_13_test.dart:99–110`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f438c1f66` (13. 11. 2026); testy nejsou součástí APK. Chování, které test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); starší APK 1.46.0+60 (zdroj `2aef011b2`) ho ještě nemá.

**Jméno testu:** „připravený balíček má Náhled, Stáhnout i Smazat_2026_11_13“

**Účel:** Widgetový test: připravený datový balíček má Náhled, Stáhnout a sdílet i Smazat a nemá vysvětlující větu.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Balíček id 8, kind data, status ready. Uvnitř karty f9_balicek_8 je právě jednou f9BalicekNahled, f9BalicekSdilet a f9BalicekSmazat; f9BalicekOdeslanNaServeruNeni chybí.

**Vedlejší účinky:** Widgetový strom testu.

**Chyby a meze:** Tlačítko Odeslat teď test nekontroluje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

## Doplňkové kontrakty polí

<a id="field-b14ffccc51ab0c3e"></a>
### `_Http.route`

**Místní ID:** `FIELD-b14ffccc51ab0c3e` · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:23–24`

```dart
final (int, Object?, Map<String, List<String>>) Function(RequestOptions o)
      route;
```

**Účel:** Určuje syntetickou HTTP odpověď.

**Vstupy:** Typ (int, Object?, `Map<String, List<String>`>) Function(RequestOptions o). Required funkce vracející status/body/headers.

**Výstup:** Hodnota _Http.route.

**Postup:** Required funkce vracející status/body/headers.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Bez skutečného transportu.

**Volající a návaznosti:** _Http.fetch.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-cb1dd3e02ecd3f7a"></a>
### `_Http.volani`

**Místní ID:** `FIELD-cb1dd3e02ecd3f7a` · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:25–25`

```dart
final List<RequestOptions> volani = <RequestOptions>[];
```

**Účel:** Zaznamenává RequestOptions pro expect.

**Vstupy:** Typ `List<RequestOptions>`. Počáteční [].

**Výstup:** Hodnota _Http.volani.

**Postup:** Počáteční [].

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Nejde o serverový audit.

**Volající a návaznosti:** _Http.fetch a testy cest/těl.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-664eecaf52c4c8a5"></a>
### `_bez`

**Místní ID:** `FIELD-664eecaf52c4c8a5` · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:77–77`

```dart
const Map<String, List<String>> _bez = <String, List<String>>{};
```

**Účel:** Prázdné hlavičky transportní fixture.

**Vstupy:** Typ `Map<String, List<String>`>. Const {}.

**Výstup:** Hodnota _bez.

**Postup:** Const {}.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Nevyjadřují produkční HTTP hlavičky.

**Volající a návaznosti:** Route odpovědi.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-989e405b10b6a48d"></a>
### `_plnyStav`

**Místní ID:** `FIELD-989e405b10b6a48d` · **Zdroj:** `mobile/test/data/donation_api_client_2026_10_23_test.dart:79–112`

```dart
final Map<String, Object?> _plnyStav = <String, Object?>{
  'available': true,
  'reason_code': 'ok',
  'enabled': false,
  'consent': {'granted': false, 'version': 5},
  'identity': {
    'exists': false,
    'donor_id_short': null,
    'revocation_code_shown': false,
  },
  'settings': {
    'enabled': false,
    'categories': <String, bool>{},
    'interval_days': 30,
  },
  'last_package': null,
  'next_due_at': null,
  'recipients': [
    {'label': 'hlavni', 'fingerprint_short': 'ab12 cd34 ef56 7890'},
  ],
  'recipients_overridden_by_env': false,
  'format_version': '1.0.0',
  'categories_catalog': [
    {'key': 'glucose', 'default': true, 'risk': 'medium', 'has_data': true},
    {'key': 'insulin', 'default': true, 'risk': 'low'},
    // ⚠️ Server tu schválně tvrdí „výchozí zapnuto" — appka ⛔ nesmí.
    {'key': 'garmin', 'default': true, 'risk': 'high', 'has_data': false},
    {'key': 'oura', 'default': true, 'risk': 'high'},
    {'key': 'macros', 'default': false, 'risk': 'low'},
    {'key': 'bolus_suggestions', 'default': true, 'risk': 'low'},
    {'key': 'alerts', 'default': true, 'risk': 'low'},
    {'key': 'body', 'default': true, 'risk': 'high'},
  ],
};
```

**Účel:** Kompletnější syntetický status se záměrnými defaulty.

**Vstupy:** Typ `Map<String, Object?>`. Mapa availabletrue, interval 30, 8 kategorií.

**Výstup:** Hodnota _plnyStav.

**Postup:** Mapa availabletrue, interval 30, 8 kategorií.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Není celý skutečný katalog nebo účet.

**Volající a návaznosti:** Transportní testy 1,3,4.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-5fd7471570873ec6"></a>
### `_zakazane`

**Místní ID:** `FIELD-5fd7471570873ec6` · **Zdroj:** `mobile/test/presentation/darovani/darovani_nesaha_na_alarmy_2026_10_23_test.dart:16–25`

```dart
const List<String> _zakazane = <String>[
  'background_',
  'notification',
  'notifikac',
  'bolus',
  'iob',
  'alarm',
  'app_database',
  'drift',
];
```

**Účel:** Fragmenty přímých importních cest kontrolované testem.

**Vstupy:** Typ `List<String>`. Osm konstantních fragmentů.

**Výstup:** Hodnota _zakazane.

**Postup:** Osm konstantních fragmentů.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Neřeší transitive dependency.

**Volající a návaznosti:** Statický test importů.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-7e920c52c64d3644"></a>

### `_Uloziste.ulozen`

**ID:** `FIELD-7e920c52c64d3644` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:30–30` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Paměťová přítomnost kódu v náhradě trezoru.

**Vstupy a předpoklady:** bool; Počáteční true.

**Výstup:** Hodnota _Uloziste.ulozen.

**Postup a rozhodování:** Počáteční true.

**Vedlejší účinky:** uloz/smaz zapisují, nacti/jeUlozen čtou.

**Chyby a meze:** Není skutečný SecureStorage ani uchovaný obsah kod.

**Volající a návaznosti:** uloz/smaz zapisují, nacti/jeUlozen čtou.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-601d2f91800318e6"></a>

### `_Uloziste.smazano`

**ID:** `FIELD-601d2f91800318e6` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:31–31` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Čítač volání mazání náhrady.

**Vstupy a předpoklady:** int; Počáteční 0.

**Výstup:** Hodnota _Uloziste.smazano.

**Postup a rozhodování:** Počáteční 0.

**Vedlejší účinky:** smaz jej zvýší, scénář očekává 1.

**Chyby a meze:** Počet není doklad fyzického výmazu zařízení.

**Volající a návaznosti:** smaz jej zvýší, scénář očekává 1.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-2d5d0f4f84059f22"></a>

### `_Api.stav`

**ID:** `FIELD-2d5d0f4f84059f22` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:53–53` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Připravený status náhradního API.

**Vstupy a předpoklady:** DonationStatus; Povinný konstruktorový DonationStatus.

**Výstup:** Hodnota _Api.stav.

**Postup a rozhodování:** Povinný konstruktorový DonationStatus.

**Vedlejší účinky:** getStatus a disable vracejí; revoke přepíše.

**Chyby a meze:** Disable v náhradě nemusí vypnout enabled.

**Volající a návaznosti:** getStatus a disable vracejí; revoke přepíše.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-02e8b9c6979ddffd"></a>

### `_Api.odvolani`

**ID:** `FIELD-02e8b9c6979ddffd` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:54–54` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Připravený výsledek revokace.

**Vstupy a předpoklady:** DonationRevokeResult?; Nullable DonationRevokeResult.

**Výstup:** Hodnota _Api.odvolani.

**Postup a rozhodování:** Nullable DonationRevokeResult.

**Vedlejší účinky:** Samotné připravené nullable pole nic nevykonává; revoke jej čte až po změně paměťového stavu.

**Chyby a meze:** Při null a bez odvolaniChyba by assertion nenull selhala.

**Volající a návaznosti:** revoke používá odvolani!.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-d26519514c34523b"></a>

### `_Api.odvolaniChyba`

**ID:** `FIELD-d26519514c34523b` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:55–55` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Injektovaná chyba revokace.

**Vstupy a předpoklady:** DioException?; Nullable DioException.

**Výstup:** Hodnota _Api.odvolaniChyba.

**Postup a rozhodování:** Nullable DioException.

**Vedlejší účinky:** Samotná připravená výjimka nic nevyhodí; throw provede až revoke.

**Chyby a meze:** Je to syntetický scénář, nikoli skutečná chyba serverového disku.

**Volající a návaznosti:** revoke ji přednostně vyhodí.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-ef4f6648038750e1"></a>

### `_Api.balicky`

**ID:** `FIELD-ef4f6648038750e1` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:56–56` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Prázdný neměnný seznam balíčků náhrady.

**Vstupy a předpoklady:** `List<DonationPackage>`; Final odkaz na const [].

**Výstup:** Hodnota _Api.balicky.

**Postup a rozhodování:** Final odkaz na const [].

**Vedlejší účinky:** Final odkaz na const seznam, bez vlastních zápisů; listPackages jej pouze vrátí.

**Chyby a meze:** Nepokrývá skutečný seznam nebo přechody package statusů.

**Volající a návaznosti:** listPackages vrací bez sítě.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-8fd663ab7428629b"></a>

### `_Api.volani`

**ID:** `FIELD-8fd663ab7428629b` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:57–57` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Paměťový seznam jmen API akcí.

**Vstupy a předpoklady:** `List<String>`; Final odkaz na měnitelný [].

**Výstup:** Hodnota _Api.volani.

**Postup a rozhodování:** Final odkaz na měnitelný [].

**Vedlejší účinky:** getStatus/revoke/disable/download doplňují, expect čte.

**Chyby a meze:** Není produkční log a chybějící jméno není obecný zákaz všech I/O.

**Volající a návaznosti:** getStatus/revoke/disable/download doplňují, expect čte.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-2a6cf7df67ac0715"></a>

### `_vypnutyServerSIdentitou`

**ID:** `FIELD-2a6cf7df67ac0715` · **Zdroj:** `mobile/test/presentation/darovani/darovani_odvolani_2026_10_23_test.dart:89–94` · **Současný běh:** NEPROVEDENO.

Doplňková deklarace; není další funkce. Přesný výchozí výraz a rozsah uchovávají metadata pole.

**Účel:** Syntetický stav vypnutého serveru se starším souhlasem.

**Vstupy a předpoklady:** Typ se odvozuje jako DonationStatus z const konstruktoru; ve zdroji není výslovná anotace. available=false, reasonCode=server_disabled, identityExists=true a consentGranted=true.

**Výstup:** Hodnota _vypnutyServerSIdentitou.

**Postup a rozhodování:** Const available false, server_disabled, identityExists/consentGranted true.

**Vedlejší účinky:** Konstantní syntetická hodnota bez vlastní změny serveru či účtu.

**Chyby a meze:** Není skutečná konfigurace nebo účet.

**Volající a návaznosti:** Scénáře odvolání a jeho chyby.

**Čas a souběh:** Platí pro tento snímek; mutace při případném běhu uvádějí karty vlastníka. Není další raw funkce.

SHA-256 celého zdroje: `0a181792c0270877d8e27edd1dbb8a228e062b32cbacde735876682945dcf233`.

<a id="field-20cd129d2b2eb9eb"></a>
### `_katalog`

**Místní ID:** `FIELD-20cd129d2b2eb9eb` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:32–45`

```dart
const _katalog = <DonationCategory>[
  DonationCategory(key: 'glucose', defaultOn: true, risk: DonationRisk.stredni),
  DonationCategory(key: 'insulin', defaultOn: true, risk: DonationRisk.nizke),
  DonationCategory(key: 'garmin', defaultOn: true, risk: DonationRisk.vysoke),
  DonationCategory(key: 'oura', defaultOn: true, risk: DonationRisk.vysoke),
  DonationCategory(key: 'macros', defaultOn: true, risk: DonationRisk.nizke),
  DonationCategory(
    key: 'bolus_suggestions',
    defaultOn: true,
    risk: DonationRisk.nizke,
  ),
  DonationCategory(key: 'alerts', defaultOn: true, risk: DonationRisk.nizke),
  DonationCategory(key: 'body', defaultOn: true, risk: DonationRisk.vysoke),
];
```

**Účel:** Záměrně zapnuté katalogové defaulty pro test ochrany opt-in.

**Vstupy:** Typ odvozený. Osm konstantních kategorií.

**Výstup:** Hodnota _katalog.

**Postup:** Osm konstantních kategorií.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Neobsahuje všech třináct současných serverových kategorií; naopak obsahuje mobilu známý klíč body, který server nyní nenabízí.

**Volající a návaznosti:** _stav a průvodcovy testy.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-2c6cf718dbc19dd2"></a>
### `_stav`

**Místní ID:** `FIELD-2c6cf718dbc19dd2` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:47–52`

```dart
const _stav = DonationStatus(
  available: true,
  reasonCode: 'ok',
  recipients: [DonationRecipient(label: 'hlavni', fingerprint: 'ab12 cd34')],
  catalog: _katalog,
);
```

**Účel:** Dostupný fixture status průvodce.

**Vstupy:** Typ odvozený. Const availabletrue,ok,příjemce a _katalog.

**Výstup:** Hodnota _stav.

**Postup:** Const availabletrue,ok,příjemce a _katalog.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Nejde o skutečné příjemce.

**Volající a návaznosti:** _Api.getStatus.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-a4280ca0d41e40c1"></a>
### `_Api.kod`

**Místní ID:** `FIELD-a4280ca0d41e40c1` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:58–58`

```dart
final String? kod;
```

**Účel:** Předem zadaný kód enable odpovědi.

**Vstupy:** Typ String?. Výchozí syntetický ABCD-EFGH-IJKL nebo null.

**Výstup:** Hodnota _Api.kod.

**Postup:** Výchozí syntetický ABCD-EFGH-IJKL nebo null.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Není pravý tajný kód.

**Volající a návaznosti:** _Api.enable.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-a82bc7acf9efd95c"></a>
### `_Api.uzUkazan`

**Místní ID:** `FIELD-a82bc7acf9efd95c` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:59–59`

```dart
final bool uzUkazan;
```

**Účel:** Simuluje již vydaný kód.

**Vstupy:** Typ bool. Výchozí false.

**Výstup:** Hodnota _Api.uzUkazan.

**Postup:** Výchozí false.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Není záznam skutečného doručení.

**Volající a návaznosti:** _Api.enable.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-124516207e57c41a"></a>
### `_Api.enableChyba`

**Místní ID:** `FIELD-124516207e57c41a` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:60–60`

```dart
final DioException? enableChyba;
```

**Účel:** Syntetická chyba zapnutí.

**Vstupy:** Typ DioException?. Nullable DioException.

**Výstup:** Hodnota _Api.enableChyba.

**Postup:** Nullable DioException.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Nepotvrzuje stav reálného serveru.

**Volající a návaznosti:** _Api.enable.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-03086d81cd34f15b"></a>
### `_Api.zapnuteKategorie`

**Místní ID:** `FIELD-03086d81cd34f15b` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:61–61`

```dart
Map<String, bool>? zapnuteKategorie;
```

**Účel:** Zachycené enable kategorie.

**Vstupy:** Typ `Map<String, bool>`?. Počáteční null, reference argumentu.

**Výstup:** Hodnota _Api.zapnuteKategorie.

**Postup:** Počáteční null, reference argumentu.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Není serverem uložený výběr.

**Volající a návaznosti:** _Api.enable a expect.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-fa6023372701a6a2"></a>
### `_Api.zapnutaVerze`

**Místní ID:** `FIELD-fa6023372701a6a2` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:62–62`

```dart
String? zapnutaVerze;
```

**Účel:** Zachycená enable verze.

**Vstupy:** Typ String?. Počáteční null.

**Výstup:** Hodnota _Api.zapnutaVerze.

**Postup:** Počáteční null.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Není DB grant.

**Volající a návaznosti:** _Api.enable a expect.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-90b6268d5563bf77"></a>
### `_Api.nahledy`

**Místní ID:** `FIELD-90b6268d5563bf77` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:63–63`

```dart
int nahledy = 0;
```

**Účel:** Počet volání preview náhrady.

**Vstupy:** Typ int. Počáteční 0.

**Výstup:** Hodnota _Api.nahledy.

**Postup:** Počáteční 0.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Neověřuje serverovou tvorbu náhledu.

**Volající a návaznosti:** _Api.preview a expect.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-74841f25b06fc3cf"></a>
### `_Souhlasy.sTextem`

**Místní ID:** `FIELD-74841f25b06fc3cf` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:102–102`

```dart
final bool sTextem;
```

**Účel:** Přepíná dostupnost pracovní darovací položky.

**Vstupy:** Typ bool. Výchozí true.

**Výstup:** Hodnota _Souhlasy.sTextem.

**Postup:** Výchozí true.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Nevyjadřuje produkční seed.

**Volající a návaznosti:** getTexts.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-0cc083a92775d259"></a>
### `_Souhlasy.udeleno`

**Místní ID:** `FIELD-0cc083a92775d259` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:103–103`

```dart
final List<String> udeleno = [];
```

**Účel:** Záznam udělených purpose v náhradě.

**Vstupy:** Typ `List<String>`. Počáteční[].

**Výstup:** Hodnota _Souhlasy.udeleno.

**Postup:** Počáteční[].

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Není trvalý souhlasový audit.

**Volající a návaznosti:** grant a expect.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-ecdf9525b1ef799b"></a>
### `_Souhlasy.verze`

**Místní ID:** `FIELD-ecdf9525b1ef799b` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:104–104`

```dart
String? verze;
```

**Účel:** Zachycená grant verze.

**Vstupy:** Typ String?. Počáteční null.

**Výstup:** Hodnota _Souhlasy.verze.

**Postup:** Počáteční null.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Není ověření serverové verze.

**Volající a návaznosti:** grant a expect.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-baf9dee6a3bb2301"></a>
### `_Souhlasy.otisk`

**Místní ID:** `FIELD-baf9dee6a3bb2301` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:105–105`

```dart
String? otisk;
```

**Účel:** Zachycený textHash grant.

**Vstupy:** Typ String?. Počáteční null.

**Výstup:** Hodnota _Souhlasy.otisk.

**Postup:** Počáteční null.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Používá fixture hash-1.

**Volající a návaznosti:** grant a expect.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-5e14f0763bd9ac55"></a>
### `_Uloziste.povede`

**Místní ID:** `FIELD-5e14f0763bd9ac55` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:140–140`

```dart
final bool povede;
```

**Účel:** Nastaví výsledek falešného uložení.

**Vstupy:** Typ bool. Výchozí true.

**Výstup:** Hodnota _Uloziste.povede.

**Postup:** Výchozí true.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Neprověřuje skutečnou dostupnost trezoru.

**Volající a návaznosti:** uloz.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-30e76594698fa78c"></a>
### `_Uloziste.ulozeno`

**Místní ID:** `FIELD-30e76594698fa78c` · **Zdroj:** `mobile/test/presentation/darovani/darovani_pruvodce_2026_10_23_test.dart:141–141`

```dart
String? ulozeno;
```

**Účel:** Paměťová kopie uloženého syntetického kódu.

**Vstupy:** Typ String?. Počáteční null.

**Výstup:** Hodnota _Uloziste.ulozeno.

**Postup:** Počáteční null.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** smaz této náhrady je prázdné, nesimuluje úplný plugin.

**Volající a návaznosti:** uloz/jeUlozen a expect.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.

<a id="field-48080cb74c3ae9fa"></a>
### `_Api.stav`

**Místní ID:** `FIELD-48080cb74c3ae9fa` · **Zdroj:** `mobile/test/presentation/darovani/darovani_stav_dk11_2026_10_23_test.dart:39–39`

```dart
final Future<DonationStatus> Function() stav;
```

**Účel:** Dodá konkrétní status nebo funkci statusu.

**Vstupy:** Typ `Future<DonationStatus>` Function(). Required constructor hodnota DonationStatus v odvolání; v DK11 Future funkce.

**Výstup:** Hodnota _Api.stav.

**Postup:** Required constructor hodnota DonationStatus v odvolání; v DK11 Future funkce.

**Vedlejší účinky:** Pouze účinky testové náhrady při případném běhu; nyní nevykonáno.

**Chyby a meze:** Obě stejně pojmenovaná pole jsou v oddělených testových knihovnách; nejsou skutečný účet.

**Volající a návaznosti:** getStatus.

**Čas a souběh:** Testy nebyly spuštěny; pole samo neprokazuje průchod scénáře.
