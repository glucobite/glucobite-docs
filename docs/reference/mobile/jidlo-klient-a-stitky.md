# Jídelní klient, repository a štítky dávky

[Technický tok hranic](../../technika/jidlo-klient-a-stitky.md) · [Reference](../README.md) · [Katalogová implementace repository](katalog-jidel-repository.md) · [Pizza dotaz a volba](pizza-dotaz-a-volba.md)

Tato reference popisuje 26 vlastních jednotek tří souborů. `MealCatalogApiClient` převádí požadavky katalogu a denní výživy na HTTP; `MealRepository` je abstraktní doménové rozhraní; `PizzaLabelApiClient` převádí čtení a změnu štítku dávky. Součástí jsou dva DTO a jejich parsery. Jde o různé hranice, nikoli jednu společnou transakci.

Zdroje byly přečteny 5. listopadu 2026. Příklady mají stav **NOT_EXECUTED**. Nebyl spuštěn import, export, HTTP, databáze ani aplikace; nevznikl soubor se skutečnými daty. Dřívější serverové API, DAO, UI a nutriční algoritmy slouží jen jako omezené návaznosti, jejich celý přezkum se zde neobnovuje. Komentáře o léčebných účincích štítku nejsou novým klinickým posouzením.

## Pole a typy

Všech deset polí je final a všechna mají povinný konstruktorový argument. `PizzaDotaz.mealName` má přesto nullable hodnotu: argument je nutné předat, může však být null. `List` výsledků importu se v konstruktoru nekopíruje.

| Pole | Typ | Nullable hodnota |
| --- | --- | --- |
| `VysledekImportu.dryRun` | `bool` | ne |
| `VysledekImportu.polozky` | `List<VysledekPolozky>` | ne |
| `MealCatalogApiClient._dio` | `Dio` | ne |
| `PizzaDotaz.doseId` | `int` | ne |
| `PizzaDotaz.amount` | `double` | ne |
| `PizzaDotaz.timestamp` | `DateTime` | ne |
| `PizzaDotaz.mealEventId` | `int` | ne |
| `PizzaDotaz.mealName` | `String?` | ano |
| `PizzaDotaz.mealTimestamp` | `DateTime` | ne |
| `PizzaLabelApiClient.dio` | `Dio` | ne |

Konstanty `kZdrojImportu` a `kZdrojImportuAi` dávají řetězce `import` a `ai`. Tři katalogové endpointové cesty a pizza base jsou vypsané v [technické mapě](../../technika/jidlo-klient-a-stitky.md). Konstanty nejsou nové vykonávané funkce ani záruka podpory konkrétního běžícího serveru.

## Jednotky

- [`VysledekImportu`](#symbol-cfddf4bda6c0dca3)
- [`VysledekImportu.new`](#symbol-32b69b0cc07ebbc6)
- [`VysledekImportu.zeServeru`](#symbol-10e9cb271c7b9b9d)
- [`VysledekImportu.zeServeru.@map:1`](#symbol-2843b4da285e1d97)
- [`MealCatalogApiClient`](#symbol-9f7e27a489431699)
- [`MealCatalogApiClient.new`](#symbol-d930ce66f18d7d69)
- [`MealCatalogApiClient.importovat`](#symbol-03dfe98522dd2605)
- [`MealCatalogApiClient.exportovat`](#symbol-5b5cf75e6339170b)
- [`MealCatalogApiClient.vyzivaDne`](#symbol-ca0333a7c8cb0c5e)
- [`MealCatalogApiClient._chyba`](#symbol-9df7c3bfbbeee8b5)
- [`PizzaDotaz`](#symbol-5a8c0270a40d5491)
- [`PizzaDotaz.new`](#symbol-bd59b3f5360ac2e8)
- [`PizzaDotaz.fromJson`](#symbol-7ace5234559c7371)
- [`PizzaLabelApiClient`](#symbol-72e179415843cac7)
- [`PizzaLabelApiClient.new`](#symbol-a80492aaafe824f0)
- [`PizzaLabelApiClient.dotazy`](#symbol-5069668bbc0e24e4)
- [`PizzaLabelApiClient.label`](#symbol-f3b11cd591750fd8)
- [`PizzaLabelApiClient.nastav`](#symbol-159b25eff5c99773)
- [`MealRepository`](#symbol-6707b6229ce0cf5a)
- [`MealRepository.watchMeals`](#symbol-7f23d4ac990c2ed8)
- [`MealRepository.watchByCategory`](#symbol-f705a6945a68e9e4)
- [`MealRepository.watchFavorites`](#symbol-0a7d4da06c18a3b5)
- [`MealRepository.getById`](#symbol-32e02f84720211da)
- [`MealRepository.watchCategories`](#symbol-c9f9aadb657e8387)
- [`MealRepository.getCategories`](#symbol-59ccccc2185f73dc)
- [`MealRepository.seedIfEmpty`](#symbol-1c93487403ce8101)

<a id="symbol-cfddf4bda6c0dca3"></a>

## `VysledekImportu`

**Identita:** `SYMBOL-cfddf4bda6c0dca3`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:9–29`.

**Deklarace:** `class VysledekImportu`

**Vstupy a typy.** Dvě final pole: `bool` dryRun a `List<VysledekPolozky>` polozky.

**Účel.** Nese výsledek importního požadavku.

**Průběh.** Explicitní konstruktor ukládá reference; zeServeru samostatně parsuje obálku.

**Výsledek.** DTO, nikoli potvrzení lokálního importu.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Final list není hluboce neměnný. Počet výsledků nemusí odpovídat vstupu.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** `MealCatalogApiClient`.importovat a importní/AI callery.

**Ruční příklad MEALCL26-01 — NOT_EXECUTED.** Prázdný výsledek při dryRun=false neprokazuje nulové serverové účinky.

Kompozitní karta navazuje na pole výše a vlastní členské jednotky níže. Celé opakované tělo je uchováno v pracovní zdrojové evidenci.

<a id="symbol-32b69b0cc07ebbc6"></a>

## `VysledekImportu.new`

**Identita:** `SYMBOL-32b69b0cc07ebbc6`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:10–10`.

**Deklarace:** `const VysledekImportu({required this.dryRun, required this.polozky});`

**Vstupy a typy.** Required `bool` dryRun a `List<VysledekPolozky>` polozky.

**Účel.** Uloží již sestavená data.

**Průběh.** Field-formal přiřazení bez kopie listu.

**Výsledek.** `VysledekImportu`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Nevaliduje stavy ani shodu výsledku s requestem.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** zeServeru nebo explicitní caller.

**Ruční příklad MEALCL26-02 — NOT_EXECUTED.** Změna původního mutable listu se může projevit přes final referenci.

Doslovný výřez jednotky:

```dart
  const VysledekImportu({required this.dryRun, required this.polozky});
```

<a id="symbol-10e9cb271c7b9b9d"></a>

## `VysledekImportu.zeServeru`

**Identita:** `SYMBOL-10e9cb271c7b9b9d`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:12–25`.

**Deklarace:** `factory VysledekImportu.zeServeru(Object? raw)`

**Vstupy a typy.** `Object?` raw; očekává `Map` a items typu `List`.

**Účel.** Parsuje výsledkovou obálku.

**Průběh.** Jiný raw/items vyhodí server_invalid. DryRun je true jen při raw[dry_run]==true. Items projdou `whereType<Map>`, převodem mapových klíčů a parserem `VysledekPolozky`.

**Výsledek.** `VysledekImportu` s novým listem.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Non-map prvky se tiše přeskočí. Jiné cast/parse chyby nemají vlastní catch a mohou ukončit celé parsování.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** Po dokončeném POST v importovat.

**Ruční příklad MEALCL26-03 — NOT_EXECUTED.** Jedna platná mapa a jeden ne-map prvek mohou vytvořit jediný výsledek.

Doslovný výřez jednotky:

```dart
  factory VysledekImportu.zeServeru(Object? raw) {
    if (raw is! Map) {
      throw const ChybaSouboruKatalogu('server_invalid');
    }
    final items = raw['items'];
    if (items is! List) throw const ChybaSouboruKatalogu('server_invalid');
    return VysledekImportu(
      dryRun: raw['dry_run'] == true,
      polozky: items
          .whereType<Map>()
          .map((m) => VysledekPolozky.zeServeru(Map<String, dynamic>.from(m)))
          .toList(),
    );
  }
```

<a id="symbol-2843b4da285e1d97"></a>

## `VysledekImportu.zeServeru.@map:1`

**Identita:** `SYMBOL-2843b4da285e1d97`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:22–22`.

**Deklarace:** `(m) => VysledekPolozky.zeServeru(Map<String, dynamic>.from(m))`

**Typ callbacku:** `VysledekPolozky Function(Map<dynamic, dynamic> m)`.

**Vstupy a typy.** `VysledekPolozky Function(Map<dynamic, dynamic> m)`.

**Účel.** Převede jednu mapovou položku.

**Průběh.** Nejprve `Map<String,dynamic>`.from(m), potom existující parser `VysledekPolozky`.

**Výsledek.** `VysledekPolozky`.

**Vedlejší účinky.** Nová mapa bez IO.

**Chyby a omezení.** `WhereType<Map>` nezaručuje `String` klíče. Výjimka nevede k rejected výsledku, ale může přerušit celé toList.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** `Map` callback ve factory zeServeru.

**Ruční příklad MEALCL26-04 — NOT_EXECUTED.** Neřetězcový klíč může selhat ještě před vnitřním parserem.

Doslovný výřez jednotky:

```dart
          .map((m) => VysledekPolozky.zeServeru(Map<String, dynamic>.from(m)))
```

<a id="symbol-9f7e27a489431699"></a>

## `MealCatalogApiClient`

**Identita:** `SYMBOL-9f7e27a489431699`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:45–132`.

**Deklarace:** `class MealCatalogApiClient`

**Vstupy a typy.** Required `Dio` v konstruktoru a tři pevné cesty.

**Účel.** Sdružuje klientské hranice katalogu a denní výživy.

**Průběh.** Import posílá JSON text, export vrací text a denní výživa vrací `VyzivaDne`.

**Výsledek.** Klient, nikoli samostatná persistence nebo UI.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Nevytváří vlastní auth nebo baseURL a neověřuje serverové algoritmy.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** Importní UI, rychlé AI jídlo a výživová karta.

**Ruční příklad MEALCL26-05 — NOT_EXECUTED.** Konstrukce klienta sama neodešle request.

Kompozitní karta navazuje na pole výše a vlastní členské jednotky níže. Celé opakované tělo je uchováno v pracovní zdrojové evidenci.

<a id="symbol-d930ce66f18d7d69"></a>

## `MealCatalogApiClient.new`

**Identita:** `SYMBOL-d930ce66f18d7d69`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:46–46`.

**Deklarace:** `MealCatalogApiClient({required Dio dio}) : _dio = dio;`

**Vstupy a typy.** Required `Dio` dio.

**Účel.** Uloží transportní závislost.

**Průběh.** Drží stejnou referenci v final _dio, bez GetIt lookupu nebo kopie.

**Výsledek.** `MealCatalogApiClient`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Nevyhodnocuje přihlášení nebo platnost serveru.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** Callery obvykle předávají ApiClient.dio.

**Ruční příklad MEALCL26-06 — NOT_EXECUTED.** Dva wrappery nad jedním `Dio` nemusí být oddělená auth prostředí.

Doslovný výřez jednotky:

```dart
  MealCatalogApiClient({required Dio dio}) : _dio = dio;
```

<a id="symbol-03dfe98522dd2605"></a>

## `MealCatalogApiClient.importovat`

**Identita:** `SYMBOL-03dfe98522dd2605`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:61–89`.

**Deklarace:** `Future<VysledekImportu> importovat(Map<String, Object?> soubor, {required bool dryRun, List<int> doplnit = const [], String zdroj = kZdrojImportu})`

**Vstupy a typy.** `Map<String,Object?>` soubor; required `bool` dryRun; `List<int>` doplnit default []; `String` zdroj default import.

**Účel.** Odešle import nebo požadavek kontroly.

**Průběh.** Před try provede jsonEncode a UTF-8 limit přes 1024×1024 bajtů. POST importPath s JSON textem, dry_run jako řetězec, neprázdné fill_empty jako list, source jen při hodnotě jiné než import. Options nastaví JSON a ListFormat.multi, pak parsuje `VysledekImportu`.

**Výsledek.** `Future<VysledekImportu>`.

**Vedlejší účinky.** HTTP; serverové účinky nejsou lokální transakcí klienta.

**Chyby a omezení.** Catch jen `DioException`→_chyba. Encoding a jiné parse/cast chyby se nepřemapují. Zdroj ani indexy doplnit nemají zde vlastní whitelist/rozsah.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** UI nejprve dryRun=true a pak false; AI wrapper může přímo false se source=ai.

**Ruční příklad MEALCL26-07 — NOT_EXECUTED.** Přesně 1 MiB vyhoví délkovému guardu, více ne; obsah tím ještě není validní katalog.

Doslovný výřez jednotky:

```dart
  Future<VysledekImportu> importovat(
    Map<String, Object?> soubor, {
    required bool dryRun,
    List<int> doplnit = const [],
    String zdroj = kZdrojImportu,
  }) async {
    final telo = jsonEncode(soubor);
    if (utf8.encode(telo).length > kMaxBajtu) {
      throw const ChybaSouboruKatalogu('payload_too_large');
    }
    try {
      final r = await _dio.post<Object?>(
        importPath,
        data: telo,
        queryParameters: <String, Object?>{
          'dry_run': dryRun ? 'true' : 'false',
          if (doplnit.isNotEmpty) 'fill_empty': doplnit,
          if (zdroj != kZdrojImportu) 'source': zdroj,
        },
        options: Options(
          contentType: Headers.jsonContentType,
          listFormat: ListFormat.multi,
        ),
      );
      return VysledekImportu.zeServeru(r.data);
    } on DioException catch (e) {
      throw _chyba(e);
    }
  }
```

<a id="symbol-5b5cf75e6339170b"></a>

## `MealCatalogApiClient.exportovat`

**Identita:** `SYMBOL-5b5cf75e6339170b`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:92–103`.

**Deklarace:** `Future<String> exportovat()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Načte katalog do textu.

**Průběh.** GET exportPath; musí přijít `Map` s format==glucobite-meal-catalog, pak JsonEncoder.withIndent se dvěma mezerami.

**Výsledek.** `Future<String>`.

**Vedlejší účinky.** HTTP čtení; zde nevzniká File nebo share.

**Chyby a omezení.** Ověřuje jen uvedenou obálku, nikoli version/items/celý formát. Catch jen `DioException`, jiné chyby projdou.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** Import/export UI následně ukládá dočasný soubor a sdílí.

**Ruční příklad MEALCL26-08 — NOT_EXECUTED.** Správný format bez items se touto metodou ještě neodmítá.

Doslovný výřez jednotky:

```dart
  Future<String> exportovat() async {
    try {
      final r = await _dio.get<Object?>(exportPath);
      final data = r.data;
      if (data is! Map || data['format'] != kFormatKatalogu) {
        throw const ChybaSouboruKatalogu('server_invalid');
      }
      return const JsonEncoder.withIndent('  ').convert(data);
    } on DioException catch (e) {
      throw _chyba(e);
    }
  }
```

<a id="symbol-ca0333a7c8cb0c5e"></a>

## `MealCatalogApiClient.vyzivaDne`

**Identita:** `SYMBOL-ca0333a7c8cb0c5e`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:107–113`.

**Deklarace:** `Future<VyzivaDne> vyzivaDne(DateTime den)`

**Vstupy a typy.** `DateTime` den.

**Účel.** Vyžádá denní souhrn výživy.

**Průběh.** GET vyzivaDnePath s date z datumProServer(den), potom `VyzivaDne`.zeServeru. Datum helper skládá year/month/day argumentu bez vlastního toLocal/toUtc.

**Výsledek.** `Future<VyzivaDne>`.

**Vedlejší účinky.** HTTP čtení.

**Chyby a omezení.** Nemá _chyba catch ani lokální fallback. `Dio` a parserové chyby předává výše; význam serverového dne má samostatný API kontrakt.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** NutritionDayCard přes nacistVyzivuDne; lokální dopočet je vyšší vrstva.

**Ruční příklad MEALCL26-09 — NOT_EXECUTED.** Jiná kalendářní reprezentace stejného okamžiku se zde automaticky nepřevádí do pacientovy zóny.

Doslovný výřez jednotky:

```dart
  Future<VyzivaDne> vyzivaDne(DateTime den) async {
    final r = await _dio.get<Object?>(
      vyzivaDnePath,
      queryParameters: <String, Object?>{'date': datumProServer(den)},
    );
    return VyzivaDne.zeServeru(r.data, den);
  }
```

<a id="symbol-9df7c3bfbbeee8b5"></a>

## `MealCatalogApiClient._chyba`

**Identita:** `SYMBOL-9df7c3bfbbeee8b5`. **Umístění:** `mobile/lib/data/remote/meal_catalog_api_client.dart:115–131`.

**Deklarace:** `static ChybaSouboruKatalogu _chyba(DioException e)`

**Vstupy a typy.** `DioException` e.

**Účel.** Přeloží vybrané chyby na katalogový kód.

**Průběh.** Bez statusu offline; 413 payload_too_large; 429 rate_limited; 404/405 server_old; 422 `String` error z mapy nebo format_invalid; ostatní server_error s detail statusem.

**Výsledek.** `ChybaSouboruKatalogu`.

**Vedlejší účinky.** Bez IO a retry.

**Chyby a omezení.** Offline/server_old jsou štítky, nikoli jistá diagnóza příčiny. Error `String` při 422 není zde whitelistován.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** `DioException` catch importovat/exportovat.

**Ruční příklad MEALCL26-10 — NOT_EXECUTED.** Receive timeout bez response statusu může skončit offline.

Doslovný výřez jednotky:

```dart
  static ChybaSouboruKatalogu _chyba(DioException e) {
    final kod = e.response?.statusCode;
    if (kod == null) return const ChybaSouboruKatalogu('offline');
    if (kod == 413) return const ChybaSouboruKatalogu('payload_too_large');
    if (kod == 429) return const ChybaSouboruKatalogu('rate_limited');
    if (kod == 404 || kod == 405) {
      return const ChybaSouboruKatalogu('server_old');
    }
    if (kod == 422) {
      final data = e.response?.data;
      final serverKod = data is Map && data['error'] is String
          ? data['error'] as String
          : 'format_invalid';
      return ChybaSouboruKatalogu(serverKod);
    }
    return ChybaSouboruKatalogu('server_error', detail: '$kod');
  }
```

<a id="symbol-5a8c0270a40d5491"></a>

## `PizzaDotaz`

**Identita:** `SYMBOL-5a8c0270a40d5491`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:10–48`.

**Deklarace:** `class PizzaDotaz`

**Vstupy a typy.** Šest final polí, všech šest constructor parametrů required; mealName je `String?`.

**Účel.** Nese dotaz ke štítku dávky a jídlu.

**Průběh.** Konstruktor ukládá data; fromJson má oddělené částečně obranné parsování.

**Výsledek.** DTO, nikoli dávkový výpočet.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Komentářový šestihodinový serverový výběr a systémové účinky na IOB nejsou tímto klientem znovu ověřeny.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** `PizzaLabelApiClient`.dotazy a dříve popsané UI.

**Ruční příklad MEALCL26-11 — NOT_EXECUTED.** mealName může být null, ale argument se musí předat.

Kompozitní karta navazuje na pole výše a vlastní členské jednotky níže. Celé opakované tělo je uchováno v pracovní zdrojové evidenci.

<a id="symbol-bd59b3f5360ac2e8"></a>

## `PizzaDotaz.new`

**Identita:** `SYMBOL-bd59b3f5360ac2e8`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:19–26`.

**Deklarace:** `const PizzaDotaz({required this.doseId, required this.amount, required this.timestamp, required this.mealEventId, required this.mealName, required this.mealTimestamp,});`

**Vstupy a typy.** Required `int` doseId, `double` amount, `DateTime` timestamp, `int` mealEventId, `String?` mealName, `DateTime` mealTimestamp.

**Účel.** Uloží šest hodnot.

**Průběh.** Přímé field-formal přiřazení bez validace nebo konverze.

**Výsledek.** `PizzaDotaz`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Required nullable argument nelze vynechat; může být null. Bez kontroly kladnosti, finite a časů.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** fromJson nebo explicitní caller.

**Ruční příklad MEALCL26-12 — NOT_EXECUTED.** Záporné ID konstruktor samo neodmítne, ale tím není platné na serveru.

Doslovný výřez jednotky:

```dart
  const PizzaDotaz({
    required this.doseId,
    required this.amount,
    required this.timestamp,
    required this.mealEventId,
    required this.mealName,
    required this.mealTimestamp,
  });
```

<a id="symbol-7ace5234559c7371"></a>

## `PizzaDotaz.fromJson`

**Identita:** `SYMBOL-7ace5234559c7371`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:29–47`.

**Deklarace:** `static PizzaDotaz? fromJson(Object? raw)`

**Vstupy a typy.** `Object?` raw.

**Účel.** Převede část položek nebo vrátí null.

**Průběh.** Raw musí být `Map`, obě ID `int`, amount `num` a oba interpolované časové texty parsovatelné. Jinak null. Amount toDouble, oba časy toLocal; meal_name se nakonec castuje `String?`.

**Výsledek.** `PizzaDotaz?`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** meal_name cast může vyhodit TypeError bez catch, tedy ne každá vadná položka se přeskočí. ID/amount nemají pozitivní/finite guard.

**Souběh a životní cyklus.** Synchronní jednotka bez vlastní cache, timeru nebo zámku.

**Návaznosti.** `Map` tear-off v dotazy.

**Ruční příklad MEALCL26-13 — NOT_EXECUTED.** Jinak čitelná položka s meal_name=123 může přerušit celý seznam.

Doslovný výřez jednotky:

```dart
  static PizzaDotaz? fromJson(Object? raw) {
    if (raw is! Map) return null;
    final id = raw['dose_id'];
    final amount = raw['amount'];
    final ts = DateTime.tryParse('${raw['timestamp']}');
    final me = raw['meal_event_id'];
    final mts = DateTime.tryParse('${raw['meal_timestamp']}');
    if (id is! int || amount is! num || ts == null || me is! int || mts == null) {
      return null;
    }
    return PizzaDotaz(
      doseId: id,
      amount: amount.toDouble(),
      timestamp: ts.toLocal(),
      mealEventId: me,
      mealName: raw['meal_name'] as String?,
      mealTimestamp: mts.toLocal(),
    );
  }
```

<a id="symbol-72e179415843cac7"></a>

## `PizzaLabelApiClient`

**Identita:** `SYMBOL-72e179415843cac7`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:50–85`.

**Deklarace:** `class PizzaLabelApiClient`

**Vstupy a typy.** Required `Dio` a base /api/v1/insulin.

**Účel.** Odděluje tři HTTP operace od UI.

**Průběh.** Dotazy vrací list, label `String?` a nastav odesílá nullable odpověď.

**Výsledek.** Klientská hranice.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Bez vlastní DB/cache, label whitelistu nebo auth implementace. Serverové a klinické algoritmy se nepřejímají znovu.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** PizzaDavkaDotazKarta a volba u dávky.

**Ruční příklad MEALCL26-14 — NOT_EXECUTED.** Konstrukce automaticky nenačte aktuální štítek.

Kompozitní karta navazuje na pole výše a vlastní členské jednotky níže. Celé opakované tělo je uchováno v pracovní zdrojové evidenci.

<a id="symbol-a80492aaafe824f0"></a>

## `PizzaLabelApiClient.new`

**Identita:** `SYMBOL-a80492aaafe824f0`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:53–53`.

**Deklarace:** `const PizzaLabelApiClient({required this.dio});`

**Vstupy a typy.** Required `Dio` dio.

**Účel.** Uloží závislost.

**Průběh.** Final reference bez lookupu nebo změny konfigurace.

**Výsledek.** `PizzaLabelApiClient`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Nenahrazuje správně nakonfigurovaný ApiClient.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** UI _client použije override nebo ApiClient.dio.

**Ruční příklad MEALCL26-15 — NOT_EXECUTED.** Chybějící GetIt registraci řeší UI, nikoli tento constructor.

Doslovný výřez jednotky:

```dart
  const PizzaLabelApiClient({required this.dio});
```

<a id="symbol-5069668bbc0e24e4"></a>

## `PizzaLabelApiClient.dotazy`

**Identita:** `SYMBOL-5069668bbc0e24e4`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:59–67`.

**Deklarace:** `Future<List<PizzaDotaz>> dotazy({Duration? timeout})`

**Vstupy a typy.** Optional Duration? timeout.

**Účel.** Načte serverové dotazy.

**Průběh.** GET base/pizza-dotazy s Options(receiveTimeout:timeout). Ne-`List` items→prázdný const list, jinak map fromJson, `whereType<PizzaDotaz>` a toList.

**Výsledek.** `Future<List<PizzaDotaz>>`.

**Vedlejší účinky.** HTTP čtení.

**Chyby a omezení.** ReceiveTimeout není celkový deadline. Null nepřidá override baseDio. Null parser výsledky se filtrují, výjimka ale může přerušit vše.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** Dotazová karta přidává receive timeout 8 s a vnější `Future`.timeout 10 s.

**Ruční příklad MEALCL26-16 — NOT_EXECUTED.** Ne-`List` items dá prázdný výsledek, nikoli důkaz serverového výběru bez dotazů.

Doslovný výřez jednotky:

```dart
  Future<List<PizzaDotaz>> dotazy({Duration? timeout}) async {
    final r = await dio.get<Map<String, dynamic>>(
      '$_base/pizza-dotazy',
      options: Options(receiveTimeout: timeout),
    );
    final items = r.data?['items'];
    if (items is! List) return const <PizzaDotaz>[];
    return items.map(PizzaDotaz.fromJson).whereType<PizzaDotaz>().toList();
  }
```

<a id="symbol-f3b11cd591750fd8"></a>

## `PizzaLabelApiClient.label`

**Identita:** `SYMBOL-f3b11cd591750fd8`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:70–76`.

**Deklarace:** `Future<String?> label(int serverDoseId)`

**Vstupy a typy.** `int` serverDoseId.

**Účel.** Přečte štítek dávky.

**Průběh.** GET base/doses/{id}/pizza-label; libovolný `String` pizza_label vrátí, jinak null.

**Výsledek.** `Future<String?>`.

**Vedlejší účinky.** HTTP čtení.

**Chyby a omezení.** Bez positive ID guardu a whitelistu ano/ne. Null nerozlišuje chybějící pole a neřetězcový obsah. `Dio`/typové chyby se propagují.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** Volba štítku u dávky přidává svůj timeout.

**Ruční příklad MEALCL26-17 — NOT_EXECUTED.** Neznámý `String` se automaticky nezmění na null nebo ne.

Doslovný výřez jednotky:

```dart
  Future<String?> label(int serverDoseId) async {
    final r = await dio.get<Map<String, dynamic>>(
      '$_base/doses/$serverDoseId/pizza-label',
    );
    final v = r.data?['pizza_label'];
    return v is String ? v : null;
  }
```

<a id="symbol-159b25eff5c99773"></a>

## `PizzaLabelApiClient.nastav`

**Identita:** `SYMBOL-159b25eff5c99773`. **Umístění:** `mobile/lib/data/remote/pizza_label_api_client.dart:79–84`.

**Deklarace:** `Future<void> nastav(int serverDoseId, String? label)`

**Vstupy a typy.** `int` serverDoseId a `String?` label.

**Účel.** Odešle změnu nebo vrácení označení.

**Průběh.** PATCH base/doses/{id}/pizza-label s mapou pizza_label:label, await response; tělo výsledku nevyhodnotí.

**Výsledek.** `Future<void>`, bez následného GET.

**Vedlejší účinky.** HTTP požadavek serverové změny; bez vlastní lokální DB.

**Chyby a omezení.** Bez whitelistu/positive ID guardu a catch. Timeout nezaručuje nulové serverové účinky. Null se posílá jako explicitní hodnota.

**Souběh a životní cyklus.** Klient nepřidává vlastní serializaci, retry, cancel token nebo account-generation guard. Další podmínky může určit sdílené `Dio` a vyšší caller.

**Návaznosti.** Obě UI cesty přidávají timeout 10 s a vlastní reakci.

**Ruční příklad MEALCL26-18 — NOT_EXECUTED.** Dokončené await není nový ověřovací GET ani důkaz lokálního uložení.

Doslovný výřez jednotky:

```dart
  Future<void> nastav(int serverDoseId, String? label) async {
    await dio.patch<Map<String, dynamic>>(
      '$_base/doses/$serverDoseId/pizza-label',
      data: <String, dynamic>{'pizza_label': label},
    );
  }
```

<a id="symbol-6707b6229ce0cf5a"></a>

## `MealRepository`

**Identita:** `SYMBOL-6707b6229ce0cf5a`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:4–16`.

**Deklarace:** `abstract class MealRepository`

**Vstupy a typy.** Sedm `Stream`/Future metod nad doménovými entitami.

**Účel.** Určuje doménovou hranici katalogu.

**Průběh.** Pouze abstraktní deklarace; SQL/mapování/seed jsou v jiné implementaci.

**Výsledek.** Rozhraní, nikoli přímo instanciovatelná služba.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Nezaručuje cache, účet, transakci ani error recovery nad rámec typů.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** GetIt registruje MealRepositoryImpl; QuickAdd a AI callery přijímají abstraktní typ.

**Ruční příklad MEALCL26-19 — NOT_EXECUTED.** Samotné rozhraní neurčuje fyzický zdroj dat.

Kompozitní karta navazuje na pole výše a vlastní členské jednotky níže. Celé opakované tělo je uchováno v pracovní zdrojové evidenci.

<a id="symbol-7f23d4ac990c2ed8"></a>

## `MealRepository.watchMeals`

**Identita:** `SYMBOL-7f23d4ac990c2ed8`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:7–7`.

**Deklarace:** `Stream<List<MealEntity>> watchMeals({int? limit});`

**Vstupy a typy.** Optional `int?` limit=null.

**Účel.** Deklaruje stream jídel.

**Průběh.** Bez těla; null limit nemá původní pevný default 100.

**Výsledek.** `Stream<List<MealEntity>>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Filtry, řazení, validace a chyby určuje implementace.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** MealRepositoryImpl deleguje do přijatého MealDao.

**Ruční příklad MEALCL26-20 — NOT_EXECUTED.** Vynechaný limit není explicitních 50.

Doslovný výřez jednotky:

```dart
  Stream<List<MealEntity>> watchMeals({int? limit});
```

<a id="symbol-f705a6945a68e9e4"></a>

## `MealRepository.watchByCategory`

**Identita:** `SYMBOL-f705a6945a68e9e4`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:8–8`.

**Deklarace:** `Stream<List<MealEntity>> watchByCategory(int categoryId, {int? limit});`

**Vstupy a typy.** `int` categoryId a optional `int?` limit=null.

**Účel.** Deklaruje výběr podle kategorie.

**Průběh.** Bez SQL nebo canonicalizace ID v této deklaraci.

**Výsledek.** `Stream<List<MealEntity>>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Neověřuje existenci/kladnost kategorie nebo owner.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** MealRepositoryImpl a katalog/QuickAdd.

**Ruční příklad MEALCL26-21 — NOT_EXECUTED.** ID 0 lze typově předat, není tím doložena skutečná kategorie.

Doslovný výřez jednotky:

```dart
  Stream<List<MealEntity>> watchByCategory(int categoryId, {int? limit});
```

<a id="symbol-0a7d4da06c18a3b5"></a>

## `MealRepository.watchFavorites`

**Identita:** `SYMBOL-0a7d4da06c18a3b5`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:9–9`.

**Deklarace:** `Stream<List<MealEntity>> watchFavorites({int limit = 50});`

**Vstupy a typy.** Optional nonnull `int` limit=50.

**Účel.** Deklaruje stream oblíbených.

**Průběh.** Default 50 se liší od nullable limitů dvou dalších watch metod; algoritmus filtru je v DAO.

**Výsledek.** `Stream<List<MealEntity>>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Nepřidává limit guard nebo fallback.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** MealRepositoryImpl a odběratelé katalogu.

**Ruční příklad MEALCL26-22 — NOT_EXECUTED.** Bez argumentu platí kontrakt 50, nikoli automaticky neomezený seznam.

Doslovný výřez jednotky:

```dart
  Stream<List<MealEntity>> watchFavorites({int limit = 50});
```

<a id="symbol-32e02f84720211da"></a>

## `MealRepository.getById`

**Identita:** `SYMBOL-32e02f84720211da`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:10–10`.

**Deklarace:** `Future<MealEntity?> getById(int id);`

**Vstupy a typy.** `int` id.

**Účel.** Deklaruje nullable jednorázové čtení.

**Průběh.** Pouze signatura; lookup a filtry určuje implementace.

**Výsledek.** `Future<MealEntity?>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Null není automaticky HTTP404 nebo výjimka, žádný positive ID guard.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** MealRepositoryImpl mapuje nullable DAO výsledek.

**Ruční příklad MEALCL26-23 — NOT_EXECUTED.** Null nenalezeného řádku je jiný stav než chybový `Future`.

Doslovný výřez jednotky:

```dart
  Future<MealEntity?> getById(int id);
```

<a id="symbol-c9f9aadb657e8387"></a>

## `MealRepository.watchCategories`

**Identita:** `SYMBOL-c9f9aadb657e8387`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:12–12`.

**Deklarace:** `Stream<List<MealCategoryEntity>> watchCategories();`

**Vstupy a typy.** Bez argumentů.

**Účel.** Deklaruje stream kategorií.

**Průběh.** Bez vlastního řazení/mapování nebo garantovaného počátečního seedu.

**Výsledek.** `Stream<List<MealCategoryEntity>>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Neimplementuje jednotné zachycení chyb.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** MealRepositoryImpl deleguje do MealCategoryDao.

**Ruční příklad MEALCL26-24 — NOT_EXECUTED.** Prázdný list může být datová událost, nikoli chyba.

Doslovný výřez jednotky:

```dart
  Stream<List<MealCategoryEntity>> watchCategories();
```

<a id="symbol-59ccccc2185f73dc"></a>

## `MealRepository.getCategories`

**Identita:** `SYMBOL-59ccccc2185f73dc`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:13–13`.

**Deklarace:** `Future<List<MealCategoryEntity>> getCategories();`

**Vstupy a typy.** Bez argumentů.

**Účel.** Deklaruje jednorázové čtení kategorií.

**Průběh.** Bez vykonaného těla.

**Výsledek.** `Future<List<MealCategoryEntity>>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Úspěšný prázdný seznam se nezaměňuje s chybou nebo nedokončením.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** MealRepositoryImpl a doménoví calleri.

**Ruční příklad MEALCL26-25 — NOT_EXECUTED.** `Future` s [] je jiný stav než `Future`, který nedoběhl.

Doslovný výřez jednotky:

```dart
  Future<List<MealCategoryEntity>> getCategories();
```

<a id="symbol-1c93487403ce8101"></a>

## `MealRepository.seedIfEmpty`

**Identita:** `SYMBOL-1c93487403ce8101`. **Umístění:** `mobile/lib/domain/repositories/meal_repository.dart:15–15`.

**Deklarace:** `Future<void> seedIfEmpty();`

**Vstupy a typy.** Bez argumentů.

**Účel.** Deklaruje založení výchozího katalogu.

**Průběh.** Samotný název nevykoná test prázdnosti; bounded implementace kontroluje kategorie a má vlastní transakční tělo. Celý starý algoritmus se neobnovuje.

**Výsledek.** `Future<void>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nemá IO, síťový ani databázový zápis.

**Chyby a omezení.** Void není potvrzení konkrétního počtu vložených jídel, deklarace neobsahuje mutex nebo retry.

**Souběh a životní cyklus.** Pouze deklarace; životnost, subscription a případné souběhy řeší konkrétní implementace a odběratel.

**Návaznosti.** Implementaci deklaruje `MealRepositoryImpl`; obvyklé startup volání v `injection.dart` je zakomentované, takže přítomnost metody nedokládá automatický seed při startu.

**Ruční příklad MEALCL26-26 — NOT_EXECUTED.** Signatura nedokládá, že již existující jídla byla nahrazena.

Doslovný výřez jednotky:

```dart
  Future<void> seedIfEmpty();
```
