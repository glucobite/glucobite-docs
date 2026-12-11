# Reference mobilních UI testů U12

[Reference](../README.md) · [Výklad UI testů](../../vyvoj/testy-mobilu-u12-ui.md)

75 karet tří úplných modulů včetně vlastních fixture a callbacků. Statický významový rozbor; nová Flutter sada ani skutečný telefon nebyly spuštěny.

## Modul `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart`

<a id="symbol-af9c5f36666b19ec"></a>
### `_MockCache`

**ID:** `SYMBOL-af9c5f36666b19ec` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:29`

```dart
class _MockCache
```

Poskytne mocktail náhradu katalogové cache.

**Vstupy, výsledek, účinky a meze:** Prázdná třída Mock implements FoodCacheDao; chování metod musí připravit _registruj. Nemá skutečnou databázi ani vlastní cache pravidla. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-7ce5931d60c2c2c2"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-7ce5931d60c2c2c2` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:31`

```dart
class _MockConnectivity
```

Poskytne mocktail náhradu dostupnosti sítě.

**Vstupy, výsledek, účinky a meze:** Prázdná třída Mock implements ConnectivityService. Fixture nastavuje pouze isOnline true, nikoli skutečný systémový stav. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-98a4830baf1e682a"></a>
### `_FakeFoodApi`

**ID:** `SYMBOL-98a4830baf1e682a` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:33`

```dart
class _FakeFoodApi
```

Vrací obrazovce jednu připravenou odpověď hledání.

**Vstupy, výsledek, účinky a meze:** Podtřída FoodApiClient se skutečným konstruktorem nad novým Dio, ale přepsaným searchFoods. Neprovádí serverový kontrakt nebo síť. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-c33b85471d50ea5d"></a>
### `_FakeFoodApi.new`

**ID:** `SYMBOL-c33b85471d50ea5d` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:35`

```dart
_FakeFoodApi(this.odpoved) : super(dio: Dio())
```

Připojí připravenou odpověď a základní klientskou konstrukci.

**Vstupy, výsledek, účinky a meze:** Uloží odpoved a super(dio:Dio()). Žádný požadavek se konstruktorem neposílá. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-de0141bdabb31ed0"></a>
### `_FakeFoodApi.searchFoods`

**ID:** `SYMBOL-de0141bdabb31ed0` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:38`

```dart
Future<FoodSearchResult> searchFoods(String query, {int limit = 20})
```

Vrátí stejný FoodSearchResult pro každý dotaz.

**Vstupy, výsledek, účinky a meze:** Query i limit default 20 ignoruje; výsledky/kódy chyby tedy neodvozuje od hledaného textu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-b4b29801630c2a04"></a>
### `_wrap`

**ID:** `SYMBOL-b4b29801630c2a04` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:43`

```dart
Widget _wrap(Widget home)
```

Zabalí obrazovku do české MaterialApp.

**Vstupy, výsledek, účinky a meze:** Předané home, Locale cs, aplikační localization delegates a supportedLocales. Nezavádí skutečnou navigaci celé aplikace, přihlášení nebo službu na pozadí. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-84473981da0bcde2"></a>
### `_registruj`

**ID:** `SYMBOL-84473981da0bcde2` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:50`

```dart
Future<void> _registruj(FoodSearchResult odpoved)
```

Připraví GetIt s online sítí, prázdnou cache a fake API.

**Vstupy, výsledek, účinky a meze:** Await reset globálního GetIt; mock getRecent/searchByName vracejí prázdno, isOnline true. Registruje tři singletony. Nezastupuje výpadek sítě, zápis do cache nebo izolaci účtu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-baa8c1b880aa066b"></a>
### `_registruj.@when:1`

**ID:** `SYMBOL-baa8c1b880aa066b` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:53`

```dart
()
```

Vybere mock volání posledních potravin.

**Vstupy, výsledek, účinky a meze:** getRecent s libovolným pojmenovaným limit; slouží nastavení odpovědi, ne reálnému čtení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-4d9221631649bfe5"></a>
### `_registruj.@thenAnswer:1`

**ID:** `SYMBOL-4d9221631649bfe5` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:54`

```dart
(_)
```

Vrátí prázdný seznam posledních položek.

**Vstupy, výsledek, účinky a meze:** Argument invocation ignoruje, async nový List\<PublicFoodCacheRow>. Žádné IO. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-04074834c716e2dd"></a>
### `_registruj.@when:2`

**ID:** `SYMBOL-04074834c716e2dd` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:55`

```dart
()
```

Vybere mock hledání cache podle názvu.

**Vstupy, výsledek, účinky a meze:** Libovolný text a limit, bez posouzení jejich hodnot. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-0c2b43d225e3dd18"></a>
### `_registruj.@thenAnswer:2`

**ID:** `SYMBOL-0c2b43d225e3dd18` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:56`

```dart
(_)
```

Vrátí prázdné výsledky z cache.

**Vstupy, výsledek, účinky a meze:** Async prázdný list, invocation ignoruje. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-b42a013592d9ff85"></a>
### `_registruj.@when:3`

**ID:** `SYMBOL-b42a013592d9ff85` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:58`

```dart
()
```

Vybere getter online stavu pro mock.

**Vstupy, výsledek, účinky a meze:** Vrací net.isOnline v registraci when, následná thenReturn true je stav testu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-df8df970f5a52fcf"></a>
### `_hledej`

**ID:** `SYMBOL-df8df970f5a52fcf` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:65`

```dart
Future<void> _hledej(WidgetTester tester, String dotaz)
```

Vykreslí hledání a nechá uplynout testový debounce.

**Vstupy, výsledek, účinky a meze:** PumpWidget zabalené FoodSearchPage, pump, enterText do nalezeného TextField, pump 600ms a dvakrát 50ms. Nepoužívá pumpAndSettle kvůli kurzoru; jde o řízené widget snímky, ne reálnou odezvu serveru. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-9ca29172689a3aa3"></a>
### `_l10n`

**ID:** `SYMBOL-9ca29172689a3aa3` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:76`

```dart
AppLocalizations _l10n(WidgetTester tester)
```

Načte české texty z testované stránky.

**Vstupy, výsledek, účinky a meze:** AppLocalizations.of přes element FoodSearchPage s nonnull assert; chybějící stránka/lokalizace způsobí chybu testu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-ab16e4a5dcf585bc"></a>
### `main`

**ID:** `SYMBOL-ab16e4a5dcf585bc` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:79`

```dart
void main()
```

Zaregistruje úklid a čtyři testy nedostupného zdroje.

**Vstupy, výsledek, účinky a meze:** Jeden modelový test a tři widgetové. Teardown resetuje GetIt, standardní síť nebo lokální DB nejsou součástí scénářů. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-71c3bc39e5ef4ab0"></a>
### `main.@tearDown:1`

**ID:** `SYMBOL-71c3bc39e5ef4ab0` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:80`

```dart
()
```

Odstraní testové singletony po scénáři.

**Vstupy, výsledek, účinky a meze:** Async GetIt.instance.reset; vlastní closing DB zde není, protože se nevytváří. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-2eb3ade1b5751707"></a>
### `main.@group:1`

**ID:** `SYMBOL-2eb3ade1b5751707` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:82`

```dart
()
```

Spojí modelový flag a tři podoby obrazovky hledání.

**Vstupy, výsledek, účinky a meze:** Rozlišuje prázdný výpadek, prázdný úspěch a částečné výsledky; neobsahuje offline scénář nebo poškozenou cache. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-9ef442dfd77a4780"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-9ef442dfd77a4780` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:83`

```dart
()
```

Požaduje pravý JSON bool pro příznak nedostupnosti.

**Vstupy, výsledek, účinky a meze:** true→true, nepřítomné pole→false, řetězec true→false. Přestože komentář zmiňuje 1, číselná 1 není v tomto testu předána. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-35ec9ea862ea2f17"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-35ec9ea862ea2f17` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:108`

```dart
(tester)
```

Požaduje hlášku nedostupnosti místo žádných výsledků.

**Vstupy, výsledek, účinky a meze:** Online/prázdná cache/fake sourceUnavailable true; dotaz rohlik, jeden key food_search_zdroj_nedostupny a český text, žádný text NoResults. Neověřuje skutečný timeout OFF. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-f4c03749a84f68b2"></a>
### `main.@group:1.@testWidgets:2`

**ID:** `SYMBOL-f4c03749a84f68b2` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:123`

```dart
(tester)
```

Zachová běžný prázdný stav při dostupném zdroji.

**Vstupy, výsledek, účinky a meze:** FoodSearchResult bez flagu, dotaz rohlik; NoResults jednou a text nedostupnosti nikdy. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-2be06cc9af17823a"></a>
### `main.@group:1.@testWidgets:3`

**ID:** `SYMBOL-2be06cc9af17823a` · **Umístění:** `mobile/test/presentation/u12_b3_databaze_potravin_nedostupna_2026_10_18_test.dart:134`

```dart
(tester)
```

Požaduje současně částečný výsledek a informaci o výpadku.

**Vstupy, výsledek, účinky a meze:** Fake USDA rohlík s čárovým kódem a55g sacharidů/100g, flagtrue; očekává název položky a key informačního pruhu. Barcode volí cestu bez cache write; neověřuje ukládání ani všechny lokální/síťové kombinace. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

## Modul `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart`

<a id="symbol-71e49831b07d9f1a"></a>
### `MockBolusApi`

**ID:** `SYMBOL-71e49831b07d9f1a` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:33`

```dart
class MockBolusApi
```

Poskytne mocktail rozhraní pro návrh a potvrzení.

**Vstupy, výsledek, účinky a meze:** Prázdná třída implementující BolusCalculatorApiClient. Odpovědi i úspěch confirm jsou nastavené fixture, nikoli skutečný výpočet serveru. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-ecfa197ba1a659f7"></a>
### `_naPero`

**ID:** `SYMBOL-ecfa197ba1a659f7` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:35`

```dart
Map<String, dynamic> _naPero({
  required double celkem,
  required String stav,
  double? davka,
  String text = 'Na pero: 2 U',
})
```

Sestaví syntetický řádek zobrazení dávky na peru.

**Vstupy, výsledek, účinky a meze:** Povinné celkem/stav, volitelná davka a text; krok1U,dolu false. Nezaokrouhluje a neověřuje soulad textu a čísel, všechny hodnoty jsou testové U. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-ef87c503113275d2"></a>
### `_json`

**ID:** `SYMBOL-ef87c503113275d2` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:50`

```dart
Map<String, dynamic> _json({Map<String, dynamic>? naPero})
```

Připraví odpověď návrhu s15min platností a volitelným na_pero.

**Vstupy, výsledek, účinky a meze:** ID4242, dávka 1,5U z15g při ICR10, confidence high, prázdná warnings a pevné nulové korekce/IOB/trend, cíl 6mmol/L. Generated/expires vznikají z aktuálního místního DateTime.now. Na_pero přidá pouze při nenull vstupu. Není výstupem skutečné kalkulačky. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-0bd3b1dfc75a2f1a"></a>
### `_odpoved`

**ID:** `SYMBOL-0bd3b1dfc75a2f1a` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:81`

```dart
BolusSuggestionResponse _odpoved({Map<String, dynamic>? naPero})
```

Převede připravený JSON původním parserem odpovědi návrhu.

**Vstupy, výsledek, účinky a meze:** Volitelné naPero předá _json a BolusSuggestionResponse.fromJson; bez HTTP nebo databáze. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-a83fbbb2f8ebc103"></a>
### `main`

**ID:** `SYMBOL-a83fbbb2f8ebc103` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:84`

```dart
void main()
```

Zaregistruje výběr předvyplnění, cestu z karty a samostatný formulář.

**Vstupy, výsledek, účinky a meze:** Tři skupiny; pouze prostřední má vlastní in-memory DB fixture a mock confirm. Žádný test zde nekliká na finální Uložit skutečné dávky. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-c908564823a68615"></a>
### `main.@group:1`

**ID:** `SYMBOL-c908564823a68615` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:85`

```dart
()
```

Spojí tři čisté testy volby částky do ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Zadaná čísla nepředstavují léčebné doporučení; zkouší výběr existujícího řádku, fallback a skrytí. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-74af5cad5f6df962"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-74af5cad5f6df962` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:86`

```dart
()
```

Požaduje předvyplnění 2U při odpovídajícím řádku na pero.

**Vstupy, výsledek, účinky a meze:** Návrh 1,5U, řádek celkem 1,5/stavdavka/davka2; helper vrací 2. Nezkouší toleranci shody nebo více řádků. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-be7d733430dbfd30"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-be7d733430dbfd30` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:93`

```dart
()
```

Požaduje původní zobrazené číslo bez odpovídajícího řádku.

**Vstupy, výsledek, účinky a meze:** Bez na_pero vrací 1,5; s řádkem k1,5 ale ruční volbou 3 vrací 3. Žádný nový výpočet dávky. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-1f0a21c795ef418e"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-1f0a21c795ef418e` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:103`

```dart
()
```

Odmítá nabídku pro méně než krok a malé/nulové číslo.

**Vstupy, výsledek, účinky a meze:** Stav mene_nez_krok s celkem 0,4 vrací null; bez řádku i0 a0,04 vrací null. Netestuje přesně 0,05 nebo neplatné NaN/nekonečno. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-9d2fa416f8942dcc"></a>
### `main.@group:2`

**ID:** `SYMBOL-9d2fa416f8942dcc` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:117`

```dart
()
```

Připraví widgetový průchod z karty do existujícího zápisu.

**Vstupy, výsledek, účinky a meze:** Vlastní in-memory Drift, mock API, dočasné SharedPreferences a registrace DAO; zkoumá otevření/předvyplnění bez uložení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-7321240e3685afd3"></a>
### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-7321240e3685afd3` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:121`

```dart
()
```

Připraví syntetickou databázi a odpovědi pro kartu dávky.

**Vstupy, výsledek, účinky a meze:** Mock SharedPreferences prázdné; AppDatabase.forTesting(NativeDatabase.memory), mock suggest 1,5U/na_pero2U a confirm no-op. Reset GetIt, registruje DB a RescueEventDao, vloží CGM7,8mmol/L uživatele 1 před 2min ze dexcom_share. Jde o RAM zápis, ne telefonní konfiguraci. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-2c6b80cde4785e35"></a>
### `main.@group:2.@setUp:1.@when:1`

**ID:** `SYMBOL-2c6b80cde4785e35` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:125`

```dart
()
```

Zachytí volání suggest se všemi uvedenými pojmenovanými parametry.

**Vstupy, výsledek, účinky a meze:** Match any pro jídlo, porci, CGM/IOB/trend, sacharidy, čerstvost a klientské součty dávek. Neověřuje konkrétní hodnoty těchto parametrů. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-61492b7d85bcddc5"></a>
### `main.@group:2.@setUp:1.@thenAnswer:1`

**ID:** `SYMBOL-61492b7d85bcddc5` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:139`

```dart
(_)
```

Vrátí syntetický návrh s částkou na pero.

**Vstupy, výsledek, účinky a meze:** Invocation ignoruje a async vrátí _odpoved s celkem 1,5/stavdavka/davka2U. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-07686a449476c653"></a>
### `main.@group:2.@setUp:1.@when:2`

**ID:** `SYMBOL-07686a449476c653` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:143`

```dart
()
```

Zachytí confirmSuggestion se sadou libovolných argumentů.

**Vstupy, výsledek, účinky a meze:** Match any pro ID,actualDose,jídlo a aktuální CGM/čas/IOB; není assert správnosti actualDose. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-12dab9b57b2acd30"></a>
### `main.@group:2.@setUp:1.@thenAnswer:2`

**ID:** `SYMBOL-12dab9b57b2acd30` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:150`

```dart
(_)
```

Napodobí úspěšné potvrzení návrhu bez účinku.

**Vstupy, výsledek, účinky a meze:** Async prázdné tělo, neuloží dávku ani serverový řádek. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-61d6f233f37bf54c"></a>
### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-61d6f233f37bf54c` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:170`

```dart
()
```

Uklidí singletony a paměťovou DB.

**Vstupy, výsledek, účinky a meze:** Nejdřív await GetIt.reset, potom db.close. Pokud první operace vyhodí, druhá nemá finally pojistku. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-29ce6b0b044a5f6c"></a>
### `main.@group:2.dokresli`

**ID:** `SYMBOL-29ce6b0b044a5f6c` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:175`

```dart
Future<void> dokresli(WidgetTester tester)
```

Posune widgetové snímky po otevření panelu.

**Vstupy, výsledek, účinky a meze:** Pump,50ms,pump,300ms; pevné kroky nejsou obecné čekání na veškeré síťové úlohy. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-be805a602204e0cb"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-be805a602204e0cb` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:184`

```dart
(tester)
```

Požaduje ruční formulář 2U a žádnou dávku při jeho pouhém otevření.

**Vstupy, výsledek, účinky a meze:** Načte Cubit, otevře kartu přes testové tlačítko, vyžaduje ruční akci/hint i stávající Přijmout. Po stisku čeká na mock confirm. Callback má dostat 1,5, InsulinEntryPage ukazuje 2U a označení z karty; poslední dávky 24h prázdné a pending suggestion ID4242. Cubit na konci zavře. Neověřuje stisk Uložit, zrušení, skutečný server ani NFC. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-bd6f4d88ac7b9d0e"></a>
### `main.@group:2.@testWidgets:1.@runAsync:1`

**ID:** `SYMBOL-bd6f4d88ac7b9d0e` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:191`

```dart
()
```

Načte návrh přes testový Cubit.

**Vstupy, výsledek, účinky a meze:** Volá loadSuggestion(mealId1,portions1,carbsGrams15); výsledkem je fakeAPI odpověď. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-3c3ff0fe09a7f493"></a>
### `main.@group:2.@testWidgets:1.@builder:1`

**ID:** `SYMBOL-3c3ff0fe09a7f493` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:203`

```dart
(ctx)
```

Sestaví tlačítko pro otevření karty v dostupném kontextu.

**Vstupy, výsledek, účinky a meze:** Vrátí TextButton s key otevrit_kartu a navázanou akcí. Tento obal není skutečná cesta z uživatelské navigace. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-b7ea82a40617ab46"></a>
### `main.@group:2.@testWidgets:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-b7ea82a40617ab46` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:205`

```dart
()
```

Otevře původní panel karty z testového tlačítka.

**Vstupy, výsledek, účinky a meze:** MealInsightCard.otevritList\<void> s ctx a callbackem obsahu, bez samostatného uložení dávky. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-f0b6a170cc2690a9"></a>
### `main.@group:2.@testWidgets:1.@builder:1.@onPressed:1.@otevritList:1`

**ID:** `SYMBOL-f0b6a170cc2690a9` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:207`

```dart
(_)
```

Dodá kartě existující Cubit a callback potvrzení.

**Vstupy, výsledek, účinky a meze:** BlocProvider.value zachová Cubit; jídlo 1/Rohlík/porce1, onConfirm přidává do potvrzeno, onCancel no-op. Neprokazuje skutečné uložení jídla. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-b8cf6be24df1b1f6"></a>
### `main.@group:2.@testWidgets:1.@builder:1.@onPressed:1.@otevritList:1.@onCancel:1`

**ID:** `SYMBOL-b8cf6be24df1b1f6` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:214`

```dart
()
```

Pohltí zrušení testové karty.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo, tento test výsledné zrušení nevyhodnocuje. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-c2b9125e79b31778"></a>
### `main.@group:2.@testWidgets:1.@runAsync:2`

**ID:** `SYMBOL-c2b9125e79b31778` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:237`

```dart
()
```

Stiskne ruční akci a vyčká na mock potvrzení.

**Vstupy, výsledek, účinky a meze:** Await tester.tap,untilCalled(confirm s any parametry),potom 200ms delay. Nedokládá reálnou serverovou odpověď nebo přesnou dobu UX. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-b9dd1e5345eb4a4a"></a>
### `main.@group:2.@testWidgets:1.@runAsync:2.@untilCalled:1`

**ID:** `SYMBOL-b9dd1e5345eb4a4a` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:239`

```dart
()
```

Vymezí očekávané potvrzovací volání pro čekání.

**Vstupy, výsledek, účinky a meze:** Mocktail match všech vyjmenovaných parametrů any; nesrovnává jejich konkrétní obsah. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-94e37cbabd3a4c88"></a>
### `main.@group:2.@testWidgets:1.@runAsync:3`

**ID:** `SYMBOL-94e37cbabd3a4c88` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:266`

```dart
()
```

Přečte nedávné dávky z testové RAM databáze.

**Vstupy, výsledek, účinky a meze:** getRecentForIob(hoursBack24), výsledek má být prázdný. Neprokazuje absenci zápisů mimo tuto query nebo jiný účet. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-3c0cff08fd38336e"></a>
### `main.@group:3`

**ID:** `SYMBOL-3c0cff08fd38336e` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:277`

```dart
()
```

Zaregistruje výchozí formulář bez předvyplnění.

**Vstupy, výsledek, účinky a meze:** Jeden widgetový test mimo předchozí DB fixture; neprovádí jeho uložení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-a11e723667bba3f0"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-a11e723667bba3f0` · **Umístění:** `mobile/test/presentation/u12_b4_zapsat_davku_rucne_2026_10_18_test.dart:279`

```dart
(tester)
```

Požaduje 1U a žádnou poznámku z karty při samostatném otevření.

**Vstupy, výsledek, účinky a meze:** Reset GetIt, česká MaterialApp s InsulinEntryPage, pump; key amount má text 1U, key z_karty chybí. Nezkouší validaci jiných hodnot, výběr pera ani uložení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

## Modul `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart`

<a id="symbol-f1593b5e5edcb67c"></a>
### `_src`

**ID:** `SYMBOL-f1593b5e5edcb67c` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:35`

```dart
String _src(String cesta)
```

Načte text mobilního zdroje pro jednoduché kontroly.

**Vstupy, výsledek, účinky a meze:** File(cesta).readAsStringSync relativně k mobile, IO chyba propaguje; nic neparsuje ani nevykresluje. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-4f348238403f18c2"></a>
### `main`

**ID:** `SYMBOL-4f348238403f18c2` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:37`

```dart
void main()
```

Připraví tři jazyky a šest tematických skupin drobných změn UI.

**Vstupy, výsledek, účinky a meze:** Lookup cs/en/sk a registrace exportu, přehledu, voleb zařízení, per, většího písma a záměru zdroje. Jen dva případy skutečně používají testWidgets; ostatní volají helpery nebo čtou text. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-2b2dbadb39c7ccd6"></a>
### `main.@group:1`

**ID:** `SYMBOL-2b2dbadb39c7ccd6` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:42`

```dart
()
```

Zaregistruje český plurál a vybrané texty exportu.

**Vstupy, výsledek, účinky a meze:** Dva případy, bez vytvoření reportu nebo skutečného exportu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-a57c592e60f24e29"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-a57c592e60f24e29` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:43`

```dart
()
```

Požaduje české tvary pro šest počtů dnů.

**Vstupy, výsledek, účinky a meze:** 1den,2/4dny,5/14/0dní; nezkouší záporné nebo desetinné vstupy. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-ab5b03efa9a99fbd"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-ab5b03efa9a99fbd` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:52`

```dart
()
```

Hlídá diakritiku a vybrané řetězce exportní stránky.

**Vstupy, výsledek, účinky a meze:** Odmítá seznam starých textů a požaduje nové včetně pocetDniCesky(zbyva.inDays). Jde o celý zdroj, některé shody mohou být i v komentáři; není kontrola vykreslené lokalizace celé stránky. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-9e48d9445ff067f1"></a>
### `main.@group:2`

**ID:** `SYMBOL-9e48d9445ff067f1` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:88`

```dart
()
```

Zaregistruje nadpis a stáří synchronizace v Přehledu.

**Vstupy, výsledek, účinky a meze:** Dva testy zdrojových fragmentů a přímého lookup textů bez vykreslení stránky. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-2c499dcedba9c02b"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-2c499dcedba9c02b` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:89`

```dart
()
```

Požaduje nadpis podle názvu záložky.

**Vstupy, výsledek, účinky a meze:** Ve zdroji navOverview místo dashboardTitle, přímo EN Overview a CS Přehled. Neověřuje všechny jazyky nebo layout titulku. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-32029696d69f4a69"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-32029696d69f4a69` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:97`

```dart
()
```

Požaduje lokalizaci minut, hodin a dnů čipu.

**Vstupy, výsledek, účinky a meze:** Hledá tři l10n volání a absenci českého literálu; ověřuje EN3min/2h/4d,CS2h,SK4d. Nezkouší časové hranice volby větve ani budoucí čas. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-399ba238caede777"></a>
### `main.@group:3`

**ID:** `SYMBOL-399ba238caede777` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:111`

```dart
()
```

Zaregistruje rady podle zvolených zařízení a veřejný reportový odkaz.

**Vstupy, výsledek, účinky a meze:** Čtyři případy helperů a zdroje; bez návštěvy celého průvodce a bez vytvoření sdílení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-93f08f7a3b4f641d"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-93f08f7a3b4f641d` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:112`

```dart
()
```

Požaduje změněné rady při none senzoru i pera.

**Vstupy, výsledek, účinky a meze:** WizardState none/none, řádky 0/2 nové texty, spojený seznam nemá staré sliby senzoru/NFC. Neověřuje všechny pole a persistence průvodce. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-963a9ef35b9f3b64"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-963a9ef35b9f3b64` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:123`

```dart
()
```

Zachová původní čtyři rady pro zvolené zařízení.

**Vstupy, výsledek, účinky a meze:** Dexcom/novopen6 přesně čtyři původní lokalizované řádky, při null stavu první původní řádek. Null tedy není tvrzení o skutečně dostupném zařízení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-2facdbb00fbd2378"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-2facdbb00fbd2378` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:139`

```dart
()
```

Porovná podmínky rady o peru a Garminu.

**Vstupy, výsledek, účinky a meze:** None/0/bez záměru falsefalse;novopen6/1/Garminuse truetrue;none/2/Garminpause truefalse;null typ/0 má pero true. Jde o přesné softwarové fallbacky, ne potvrzení připojení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-c926368580e7710f"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-c926368580e7710f` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:176`

```dart
()
```

Hlídá zapojení podmíněných rad a text veřejného odkazu.

**Vstupy, výsledek, účinky a meze:** Zdroj obsahuje if(rady.pero),if(rady.garmin) a _dialogSection s veřejným odkazem. Pouhá přítomnost nedokládá nepodmíněnou dostupnost ve všech větvích ani samotné sdílení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-7b12af7768da580c"></a>
### `main.@group:4`

**ID:** `SYMBOL-7b12af7768da580c` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:185`

```dart
()
```

Zaregistruje zdrojovou pojistku druhého tlačítka přidání pera.

**Vstupy, výsledek, účinky a meze:** Jeden textový test, ne vykreslení prázdného nebo naplněného seznamu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-f428ed3d740c3994"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-f428ed3d740c3994` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:186`

```dart
()
```

Požaduje podmínku neprázdných per před druhým tlačítkem.

**Vstupy, výsledek, účinky a meze:** Najde key insulin_pens_pridat, v200znacích před ním hledá isNotEmpty a vcelém zdroji key insulin_pens_empty. Neparsuje skutečné scope a nepočítá viditelná tlačítka. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-e7b08751662e077d"></a>
### `main.@group:5`

**ID:** `SYMBOL-e7b08751662e077d` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:197`

```dart
()
```

Zaregistruje safe area a dvě rozložení nabídky při velikosti písma.

**Vstupy, výsledek, účinky a meze:** První případ jen zdroj, další dva widgetové s umělými titulky a syntetickým viewportem. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-3eb59f9ba10094c7"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-3eb59f9ba10094c7` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:198`

```dart
()
```

Hlídá přítomnost zapnuté safe area v MainScaffold.

**Vstupy, výsledek, účinky a meze:** V celém souboru hledá useSafeArea:true; neověřuje konkrétní call site ani skutečný systémový stavový řádek. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-25901ac25d85477f"></a>
### `main.@group:5.pumpList`

**ID:** `SYMBOL-25901ac25d85477f` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:203`

```dart
Future<void> pumpList(WidgetTester tester, double meritko)
```

Připraví syntetickou nabídku akcí pro měření souřadnic.

**Vstupy, výsledek, účinky a meze:** Nastaví view 1200×6000 fyzických px aDPR3, registruje obnovení obou hodnot. Česká MaterialApp, MediaQuery s TextScaler.linear(meritko), FabAkceSheet pro výchozí ID. Umělé titulky T-ID a stejný popisek hypoglykémie; pump po sestavení. Není to skutečný telefon nebo úplný popisek každé akce. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-c5f7d23acb8f1169"></a>
### `main.@group:5.pumpList.@builder:1`

**ID:** `SYMBOL-c5f7d23acb8f1169` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:214`

```dart
(c)
```

Dodá nabídce řízenou velikost písma a umělé akce.

**Vstupy, výsledek, účinky a meze:** CopyWith textScaler, Scaffold/FabAkceSheet, červené ikony a prázdné onTap/onZmena. Ostatní MediaQuery údaje přebírá z testového kontextu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-9a794379c00a052c"></a>
### `main.@group:5.pumpList.@builder:1.@onTap:1`

**ID:** `SYMBOL-9a794379c00a052c` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:229`

```dart
()
```

Pohltí stisk testové dlaždice.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo; scénáře neověřují skutečné otevření funkcí. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-f67ce32cab4bfe84"></a>
### `main.@group:5.pumpList.@builder:1.@onZmena:1`

**ID:** `SYMBOL-f67ce32cab4bfe84` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:233`

```dart
(_)
```

Pohltí změnu pořadí nabídky.

**Vstupy, výsledek, účinky a meze:** Argument ignoruje, nic neukládá; netestuje drag/persistence. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-28edf01a59788980"></a>
### `main.@group:5.@testWidgets:1`

**ID:** `SYMBOL-28edf01a59788980` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:244`

```dart
(tester)
```

Požaduje svislé umístění dvou vybraných titulů při 200%.

**Vstupy, výsledek, účinky a meze:** PumpList2; tlak má větší y než hypo a rozdíl x<1 logický px. Neposuzuje všechny dlaždice, overflow, skutečné texty nebo použitelnost obrazovky telefonu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-0de72006d50829f5"></a>
### `main.@group:5.@testWidgets:2`

**ID:** `SYMBOL-0de72006d50829f5` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:253`

```dart
(tester)
```

Požaduje vodorovné umístění stejných titulů při 100%.

**Vstupy, výsledek, účinky a meze:** PumpList1; rozdíl y<1 a tlak.x>hypo.x. Neověřuje přesnou hranici přepnutí ani rozměry ostatních zařízení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-a92521cd303a6021"></a>
### `main.@group:6`

**ID:** `SYMBOL-a92521cd303a6021` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:262`

```dart
()
```

Zaregistruje text nepřipojeného zdroje podle záměru.

**Vstupy, výsledek, účinky a meze:** Jeden datový helper a jeden test, bez celé obrazovky Zdraví. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-4430438ff23814cd"></a>
### `main.@group:6.zdroj`

**ID:** `SYMBOL-4430438ff23814cd` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:263`

```dart
DataSource zdroj(DataSourceIntent? intent)
```

Připraví nepřipojenou Ouru s určeným záměrem.

**Vstupy, výsledek, účinky a meze:** DataSource keyoura,labelOura,state notConnected,connectedfalse a dodaný nullable intent. Nečte server ani skutečné připojení. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

<a id="symbol-389fa0b2122f3736"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-389fa0b2122f3736` · **Umístění:** `mobile/test/presentation/u12_texty_a_drobnosti_2026_10_18_test.dart:271`

```dart
()
```

Požaduje tvrzení používáte pouze pro záměr use.

**Vstupy, výsledek, účinky a meze:** Helper nad null/pause→false,use→true; český neutrální text Nepřipojeno a původní aktivní text obsahuje Používáte. Nezkouší všechny stavy ani celý přepínač intentu. Přezkoumáno proti původnímu zdroji; test se při tvorbě dokumentace nevykonával.

**Souvislosti:** [Rozsah UI testů](../../vyvoj/testy-mobilu-u12-ui.md), [ruční zápis](../../technika/rucni-zapis-davky.md) a [hledání potravin](../../technika/hledani-potravin-mobil.md).

