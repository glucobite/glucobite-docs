# Reference klienta veřejných potravin

[Reference](../README.md) · [Technický výklad](../../technika/potraviny-mobilni-kontrakt.md)

Původních 16 karet doplňují [dva helpery rozpoznání 503](skener-potravin.md); aktuální modul má 18 symbolů. Původní těla byla 15.10. porovnána se SHA-identifikovaným dříve ověřeným zdrojem a jsou beze změny mimo komentáře. Původní implementace s explicitními náhradami databázových typů a sítě; součást společného dokumentačního ověření s 93 Dart kontrolami. Dalších šest Python kontrol srovnává konkrétní rozdíly serveru.

## Modul `mobile/lib/data/remote/food_api_client.dart`

<a id="symbol-ac292e93a20c2a87"></a>
### `FoodApiClient`

**ID:** `SYMBOL-ac292e93a20c2a87` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:35`

```dart
class FoodApiClient
```

Přistupuje k serverové databázi veřejných potravin.

**Vstupy, výsledek, účinky a meze:** Tři GET operace s předaným Dio; sám neimplementuje cache, přihlášení ani retry. Cache a rozhodnutí o zdroji řeší okolní vrstva.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-622f6e76bb467b2e"></a>
### `FoodApiClient.new`

**ID:** `SYMBOL-622f6e76bb467b2e` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:37`

```dart
FoodApiClient({required this.dio})
```

Přijme nakonfigurovaný síťový klient.

**Vstupy, výsledek, účinky a meze:** Povinné Dio, bez vlastního přepsání autentizace či základníURL.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-ac5ab2275e822784"></a>
### `FoodApiClient.lookupBarcode`

**ID:** `SYMBOL-ac5ab2275e822784` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:41`

```dart
Future<PublicFood?> lookupBarcode(String barcode)
```

Vyhledá potravinu podle čárového kódu.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/foods/barcode/{barcode}, receiveTimeout15s. Barcode přímo interpoluje bez trimu či URIkódování v této vrstvě. Dio 404→null, ostatní chyby znovu vyhodí. Úspěšné nulltělo selže na povinném r.data!.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-ccb5fb3fb39da7d9"></a>
### `FoodApiClient.searchFoods`

**ID:** `SYMBOL-ccb5fb3fb39da7d9` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:59`

```dart
Future<FoodSearchResult> searchFoods(String query, {int limit = 20})
```

Vyhledá potraviny textem.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/foods/search, q předává beze změny, limit default 20 a bez vlastní validace. ReceiveTimeout15s, výsledek FoodSearchResult.404i další chyby se propagují; není to úspěšný prázdný seznam.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-5c8bd683899b7a66"></a>
### `FoodApiClient.getFoodDetail`

**ID:** `SYMBOL-5c8bd683899b7a66` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:69`

```dart
Future<PublicFood> getFoodDetail(int id)
```

Načte konkrétní veřejnou potravinu podle ID.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/foods/{id}; zde neudává vlastní timeout a zdědí konfiguraci Dio. Nekontroluje kladnost ID,404nepřevádí na null. Vrací parsovaný model.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-54894d9ad46d41f2"></a>
### `PublicFood`

**ID:** `SYMBOL-54894d9ad46d41f2` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:76`

```dart
class PublicFood
```

Nese výživové údaje veřejné potraviny na 100g a jejich původ.

**Vstupy, výsledek, účinky a meze:** ID, kód, názvy, značka, sedm výživových/porčních čísel, zdroj/důvěra/kategorie a příznaky vlákniny/obnovy. Serverové ID není ID vlastního katalogu. Konstruktor a aritmetické helpery samy nevalidují rozsahy.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-c48f27204d14a223"></a>
### `PublicFood.new`

**ID:** `SYMBOL-c48f27204d14a223` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:109`

```dart
const PublicFood({
    this.id,
    this.barcode,
    required this.name,
    this.nameCz,
    this.brand,
    this.carbsPer100g,
    this.fatPer100g,
    this.proteinPer100g,
    this.energyKcalPer100g,
    this.fiberPer100g,
    this.sugarPer100g,
    this.servingSizeG,
    this.servingDescription,
    this.source = 'off',
    this.sourceId,
    this.confidence = 'C',
    this.category,
    this.carbsIncludeFiber,
    this.carbsNote,
    this.needsRefresh = false,
  })
```

Sestaví model veřejné potraviny.

**Vstupy, výsledek, účinky a meze:** Name povinné, source defaultoff, confidenceC, needsRefreshfalse. Ostatní údaje nullable. Výslovné nameCz="" je přítomné a může vyhrát při zobrazení.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-70b530737a7f3f66"></a>
### `PublicFood.carbsForPortion`

**ID:** `SYMBOL-70b530737a7f3f66` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:132`

```dart
double? carbsForPortion(double grams)
```

Přepočte sacharidy na gramy jídla.

**Vstupy, výsledek, účinky a meze:** Známé carbsPer100g*grams/100, jinak null. Bez zaokrouhlení či validace kladnosti/konečnosti.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-6e775f3627228a85"></a>
### `PublicFood.macrosForPortion`

**ID:** `SYMBOL-6e775f3627228a85` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:136`

```dart
Map<String, double?> macrosForPortion(double grams)
```

Přepočte pět zobrazovaných živin na porci.

**Vstupy, výsledek, účinky a meze:** Stejný faktorgrams/100pro carbs,fat,protein,energy,fiber. Každé null zachová. sugarPer100g zde není součástí mapy; nevypočítává se odvozená energie.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-64b243bc4ec017d4"></a>
### `PublicFood.displayName`

**ID:** `SYMBOL-64b243bc4ec017d4` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:146`

```dart
String get displayName
```

Upřednostní český název.

**Vstupy, výsledek, účinky a meze:** nameCz??name. Prázdný český řetězec také vyhraje; jazyk rozhraní se nezkoumá.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-f8f0708b648497ac"></a>
### `PublicFood.fromJson`

**ID:** `SYMBOL-f8f0708b648497ac` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:149`

```dart
factory PublicFood.fromJson(Map<String, dynamic> json)
```

Přečte odpověď jedné potraviny.

**Vstupy, výsledek, účinky a meze:** IDint?, běžné textyString?, živinynum?→double. Defaultname?, sourceoff a confidenceC. Hlavní chybný typ vyhodí; pouze carbs_include_fiber a carbs_note tolerantně přijmou správný typ nebo null, needs_refresh platí jen==true. Nefinitní či záporné num neodmítá.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-d5de6e969b28dfff"></a>
### `FoodSearchResult`

**ID:** `SYMBOL-d5de6e969b28dfff` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:179`

```dart
class FoodSearchResult
```

Uchovává seznam výsledků, počet, zdroje a dostupnost vnějšího hledání.

**Vstupy, výsledek, účinky a meze:** Results je List\<PublicFood>, total celé číslo a sources seznam řetězců. SourceUnavailable označuje serverem přiznanou nedostupnost zdroje; není to totéž co chyba spojení telefonu se serverem nebo prázdný seznam. Výchozí false zahrnuje i starší server, který pole nezná. Klient uchovává i částečné výsledky; samotná hodnota true je nemaže. Serverový reason se do tohoto modelu nepřenáší. Model používá FoodApiClient.searchFoods a FoodSearchPage.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-5c449457578bec3e"></a>
### `FoodSearchResult.new`

**ID:** `SYMBOL-5c449457578bec3e` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:196`

```dart
const FoodSearchResult({
    this.results = const [],
    this.total = 0,
    this.sources = const [],
    this.sourceUnavailable = false,
    this.sourceUnavailableReason,
  })
```

Vytvoří výsledek hledání s bezpečnými prázdnými výchozími kontejnery.

**Vstupy, výsledek, účinky a meze:** Bez argumentů results=[], total=0, sources=[], sourceUnavailable=false a sourceUnavailableReason=null. Kontejner nepřepočítá total podle seznamu ani neodvozuje nedostupnost ze zdrojů. Lze tedy předat i částečný seznam s true a počtem odlišným od délky; význam určuje kontrakt serveru.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-8fd01d34937b984c"></a>
### `FoodSearchResult.fromJson`

**ID:** `SYMBOL-8fd01d34937b984c` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:204`

```dart
factory FoodSearchResult.fromJson(Map<String, dynamic> json)
```

Převede odpověď textového hledání a nový příznak nedostupnosti.

**Vstupy, výsledek, účinky a meze:** Results chybějící/null nahradí prázdným seznamem, jinak každý prvek přes Map<String,dynamic> předá PublicFood.fromJson. Total čte jako int? s výchozí nulou; sources převede přes toString a při absenci použije prázdné. SourceUnavailable je true výhradně při json[source_unavailable]==true; null, chybějící pole, řetězec true, číslo 1 i ostatní chybné typy znamenají false. Jiné strukturální typové chyby seznamu či total mohou vyhodit výjimku, tolerantní nový příznak z celého parseru nedělá obecně tolerantní parser. SourceUnavailableReason přijme reason jen při typu String, jinak null. Neprovádí trim ani kontrolu povolených kódů; důvod sám nenastavuje sourceUnavailable. Původní parser a předání stavové metodě byly izolovaně vykonány.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-c5772a7469381145"></a>
### `FoodSearchResult.fromJson.@map:1`

**ID:** `SYMBOL-c5772a7469381145` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:207`

```dart
(e)
```

Převede položku na PublicFood.

**Vstupy, výsledek, účinky a meze:** Přesný mapcast a původní továrna; nevalidní položku nevynechá, může odmítnout celé hledání.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-47894b7803960d4b"></a>
### `FoodSearchResult.fromJson.@map:2`

**ID:** `SYMBOL-47894b7803960d4b` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:212`

```dart
(e)
```

Převede označení zdroje na text.

**Vstupy, výsledek, účinky a meze:** Volá toString i pro null nebo číslo; nepoužívá seznam povolených zdrojů.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).


**Platnost dotčených modulů:** kompletní změněné zdroje byly porovnány 22. října 2026. Starší nezměněné větve mají zachovaný rozsah a důkazy; [nové cílené výsledky](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac) se nepovažují za celý Flutter ani úplný projektový test.
