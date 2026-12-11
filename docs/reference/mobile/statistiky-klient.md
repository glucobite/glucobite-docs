# Mobilní statistiky: HTTP služba a datové modely

[Systém](../../zacatek/prehled.md) · [Uživatelský scénář](../../uzivatel/statistiky.md) · [Výpočty](../../medicina/statistiky.md) · [API kontrakty](../../api/README.md)

Modul `MOD-MOBILE-STATISTICS` odděluje načtení serverových výsledků od jejich vykreslení. Obrazovka vlastní vybrané období a generaci požadavků; služba vlastní jen předané Dio. Zdejší modely nekalkulují IOB ani klinické statistiky ze surových měření. Řídí převod formátu a několik zobrazovacích pravidel.

## Cesta výsledku a stav

`InsulinStatisticsPage._loadStats` → `StatisticsService.get…` → `_query`/`_list` → `ApiClient.dio` → registrovaný serverový endpoint → datový model → `StatsResult` → karta/graf nebo „Co tu zatím není“. První čtyři dotazy jsou zahájeny před čekáním na výsledky; ISF a jídla následují. Generaci odpovědi hlídá stránka, nikoli služba. Zrušení navigace zde samo neruší HTTP požadavek.

`empty` je úspěšná odpověď bez podkladů, `failed` chyba přenosu nebo převodu. Nullable pole nejsou univerzálně nuly: u CGM nové doplňky zůstávají null, zatímco parser kategorií jídel některé chybějící hodnoty nulou nahrazuje. Chyby typů z většiny parserů zachytí `_query`; ISF zůstává surová mapa a konkrétní typy se používají až v UI.

## Datový slovník společný kartám

| Pole/skupina | Význam a jednotka |
|---|---|
| periodDays | Počet dní požadovaného období; není datum první použitelné hodnoty |
| avgGlucose, sdGlucose, tirLow, tirHigh, cgmValue | mmol/l; průměr, SD, osobní meze nebo konkrétní CGM bod |
| cvPercent, tirPercent, tbr1/2Percent, tar1/2Percent, belowTargetPercent, titrPercent, sensorActivePercent | Procenta; konkrétní pásma/časovou metodu určuje serverová karta statistik |
| gmiPercent, gmiMmolmol | Dvě reprezentace odhadu GMI, už vypočtené serverem |
| totalReadings, readingCount, daysWithData | Počet měření nebo dostatečně pokrytých dní; nejsou zaměnitelné |
| gmiStav | ok/orientacni/malo_dat, nullable pro kompatibilitu; neznámý text nemá speciální větev |
| iobValue | Aktivní inzulín v U; vykreslovací násobení ×2 není změna této hodnoty |
| stress | Celé skóre zdroje; parser sám nehlídá rozsah 0–100 |
| dávkové avg/min/max/total | Jednotky inzulínu U; počty jídel mají jiný jmenovatel než průměr jednotlivých dávek |

## Úplná reference symbolů obou souborů

Vstupy a signatury níže jsou propojené s explicitně přečteným významem. Umístění je relativní ke kořeni zdrojového projektu, nikoli veřejná adresa soukromého repozitáře. Anonymní operace mají identitu podle nadřazené události. Bez výslovné poznámky jde o čistý převod/přístup k datům bez zápisu. Statická kontrola není průchod skutečným telefonem ani síťovou integrací.


### `StatsOutcome`

Identita: `SYMBOL-884963dbe065431a`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
enum StatsOutcome
```

Rozlišuje úspěšný, prázdný a neúspěšný dotaz, aby chyba spojení nebyla vydávána za absenci měření.

**Vstupy, výsledek a chyby:** Tři hodnoty ok/empty/failed; bez parametrů a vedlejších účinků.

**Vazby:** Používají StatsResult a rozhodování chybejiciSekceStatistik.


### `StatsResult`

Identita: `SYMBOL-5302fda8c396b58e`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
class StatsResult
```

Drží výsledek jednoho asynchronního dotazu společně s jeho stavem.

**Vstupy, výsledek a chyby:** Neměnná pole outcome, nullable data a nullable failure; data mohou být přítomna i ve stavu empty. Nevlastní síť ani cache.

**Vazby:** Vytváří StatisticsService, uchovává InsulinStatisticsPage; po přepnutí období je nahrazen novým výsledkem.


### `StatsResult.ok`

Identita: `SYMBOL-227ad9849e06f317`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
const StatsResult.ok(T this.data)
      : outcome = StatsOutcome.ok,
        failure = null
```

Zabalí úspěšně získaný obsah, aniž by sama kontrolovala jeho počet nebo platnost.

**Vstupy, výsledek a chyby:** Vstup data typu T; výstup outcome=ok a failure=null. Bez I/O.

**Vazby:** Volají větve služby po vlastním rozhodnutí, zda data existují.


### `StatsResult.empty`

Identita: `SYMBOL-e1b0d8c76f996bf8`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
const StatsResult.empty([this.data])
      : outcome = StatsOutcome.empty,
        failure = null
```

Označí platnou prázdnou odpověď a může zachovat její doprovodná pole.

**Vstupy, výsledek a chyby:** Nepovinná data; výstup empty, failure=null. Například zachová cílové meze při nulovém počtu CGM. Bez I/O.

**Vazby:** Služba i počáteční stav stránky; nejde o chybové hlášení.


### `StatsResult.failed`

Identita: `SYMBOL-2296e088acfe0ffa`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
const StatsResult.failed(String this.failure)
      : outcome = StatsOutcome.failed,
        data = null
```

Zabalí selhání s diagnostickým důvodem místo dat.

**Vstupy, výsledek a chyby:** Vstup failure jako text; výstup failed, data=null. Bez I/O. Text není přímo uživatelskou zprávou.

**Vazby:** Volá _query a záchytná větev celé stránky.


### `StatsResult.isOk`

Identita: `SYMBOL-a0bb4cba4b4c1399`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
bool get isOk
```

Umožňuje kreslit kartu pouze pro úspěšný stav.

**Vstupy, výsledek a chyby:** Bez argumentů; porovná outcome s ok, vrací bool. Neověřuje obsah data.

**Vazby:** Používá InsulinStatisticsPage pro CGM kartu.


### `StatsResult.isEmpty`

Identita: `SYMBOL-76b814a579630d64`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
bool get isEmpty
```

Pojmenuje prázdný stav výsledku.

**Vstupy, výsledek a chyby:** Bez argumentů; bool outcome==empty, bez účinků.

**Vazby:** Ve čtené produkční stránce není samostatný přímý volající; veřejná pomůcka a testy, ne zvláštní uživatelská funkce.


### `StatsResult.isFailed`

Identita: `SYMBOL-69b7ba8271521b0f`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
bool get isFailed
```

Pojmenuje stav selhání dotazu.

**Vstupy, výsledek a chyby:** Bez argumentů; bool outcome==failed, bez účinků.

**Vazby:** Stránka rozhoduje také přes outcome; samostatný produkční volající tohoto getteru nebyl nalezen.


### `StatsResult.toString`

Identita: `SYMBOL-ed017864b576f943`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
@override
  String toString()
```

Vytvoří stručný diagnostický popis typu a výsledku.

**Vstupy, výsledek a chyby:** Bez argumentů; text s typem T, outcome a případně failure; data se nevypisují. Samo neloguje ani nerediguje důvod.

**Vazby:** Volitelné diagnostické zobrazení objektu; automatické volání toString.


### `StatisticsService`

Identita: `SYMBOL-146aad732771dc5f`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
class StatisticsService
```

Překládá šest serverových statistických dotazů do jednotného tří-stavového výsledku.

**Vstupy, výsledek a chyby:** Vlastní referenci na předané Dio, nikoli přihlášení nebo výpočet statistik. Nemá persistentní stav, vlastní cache, retry ani dispose.

**Vazby:** InsulinStatisticsPage vytvoří službu z ApiClient.dio; odpovědi předá modelům a vykreslení.


### `StatisticsService.new`

Identita: `SYMBOL-169fda8cc9c4288a`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
StatisticsService({required Dio dio}) : _dio = dio
```

Převezme již nastaveného HTTP klienta sdílejícího přístup aplikace.

**Vstupy, výsledek a chyby:** Povinný dio; uloží referenci do _dio, žádný požadavek ještě nevzniká.

**Vazby:** Volá initState stránky Statistiky.


### `StatisticsService._query`

Identita: `SYMBOL-eecaa1fa4445a422`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<T>> _query<T>(
    String label,
    Future<StatsResult<T>> Function() body,
  )
```

Izoluje chybu jednoho dotazu, aby ostatní statistické oddíly mohly uspět.

**Vstupy, výsledek a chyby:** label identifikuje log; body je asynchronní operace. Vrátí její StatsResult. DioException převádí na failed(http_kód nebo typ chyby), jiné chyby na failed(parse: …); současně debugPrint. Neopakuje požadavek.

**Vazby:** Společný obal _list, getCGMStats a getMealDoseStats. Chyby parsování zde nevypadávají ven jako běžná výjimka do UI.


### `StatisticsService._list`

Identita: `SYMBOL-3fd8ccf8ac83fcf3`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<List<T>>> _list<T>(
    String label,
    String path,
    T Function(Map<String, dynamic>) fromJson, {
    Map<String, dynamic>? query,
  })
```

Zajišťuje společnou cestu pro endpointy vracející seznam.

**Vstupy, výsledek a chyby:** label, path, převodník fromJson a nepovinné query; výsledek Future<StatsResult<List\<T>>>. Přes _query zachytí HTTP i typové chyby.

**Vazby:** Delegují getDailyTIR, getIOBCGMOverlay, getStressCGM a getISFEstimates.


### `StatisticsService._list.@_query:1`

Identita: `SYMBOL-54e3b75388e4d4e0`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
()
```

Po spuštění obalu odešle GET a rozhodne o prázdném seznamu.

**Vstupy, výsledek a chyby:** Zachytává _dio/path/query/fromJson; null tělo seznamu nahradí prázdným seznamem. Každou položku převede; prázdno vrátí empty bez data, jinak ok(items).

**Vazby:** Anonymní operace události _list → _query; síť a chyby pod kontrolou _query.


### `StatisticsService._list.@_query:1.@map:1`

Identita: `SYMBOL-6bacf06be37e944e`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
(j)
```

Převede jednu položku seznamové odpovědi na konkrétní model.

**Vstupy, výsledek a chyby:** j musí být Map<String,dynamic>; jinak typová chyba. Výstup dodá fromJson, selhání jediné položky označí celý dotaz za failed.

**Vazby:** Callback map uvnitř seznamové operace; žádné přeskočení vadné položky.


### `StatisticsService.getCGMStats`

Identita: `SYMBOL-3a698af4691c0e87`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<CGMStats>> getCGMStats({int days = 14})
```

Načte souhrn CGM za počet dní, včetně osobních mezí a stavu GMI.

**Vstupy, výsledek a chyby:** days výchozí 14, neomezuje se v klientu; GET /api/v1/statistics/cgm-stats přes _query. Výstup StatsResult\<CGMStats>.

**Vazby:** Volá _loadStats; kladný totalReadings rozhoduje o kreslení, nikoli hodnota TIR.


### `StatisticsService.getCGMStats.@_query:1`

Identita: `SYMBOL-e08ca32638bfb3f0`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
()
```

Zpracuje objekt CGM a zachová prahy i při nulovém počtu měření.

**Vstupy, výsledek a chyby:** Vyžaduje nenulovou mapu, volá CGMStats.fromJson; >0 měření → ok, jinak empty(stats). HTTP/parse výjimku převádí nadřazený _query.

**Vazby:** Callback operace getCGMStats; doprovodné meze může použít popisek denního TIR.


### `StatisticsService.getDailyTIR`

Identita: `SYMBOL-21e837e960039d4f`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<List<DailyTIR>>> getDailyTIR({int days = 14})
```

Načte denní body trendu TIR.

**Vstupy, výsledek a chyby:** days=14 bez místního ořezu; GET /api/v1/statistics/daily-tir, DailyTIR.fromJson. Prázdný seznam → empty, chyby → failed.

**Vazby:** _loadStats → _TIRTrendChart; služba nepřepočítává denní procenta.


### `StatisticsService.getIOBCGMOverlay`

Identita: `SYMBOL-563470de58f90615`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<List<IOBCGMPoint>>> getIOBCGMOverlay({int hours = 24})
```

Načte uložený souběh aktivního inzulínu a CGM s omezenou délkou historie.

**Vstupy, výsledek a chyby:** hours=24 se ořeže na 1–168; GET /api/v1/statistics/iob-cgm-overlay, IOBCGMPoint.fromJson. IOB v U, CGM v mmol/l; chyby přes _list.

**Vazby:** _loadStats → _IOBCGMChart. Volající musí oznámit zkrácené období; zde se IOB ještě nenásobí dvěma.


### `StatisticsService.getStressCGM`

Identita: `SYMBOL-c6ea21088ebd19a5`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<List<StressCGMPoint>>> getStressCGM({int days = 7})
```

Načte časově spárované body stresu a CGM.

**Vstupy, výsledek a chyby:** days=7 se ořeže na 1–30; GET /api/v1/statistics/stress-cgm, StressCGMPoint.fromJson. Stres jako skóre, CGM mmol/l; chyby přes _list.

**Vazby:** _loadStats → _StressCGMScatter. Služba neurčuje příčinnou souvislost ani koeficient korelace.


### `StatisticsService.getMealDoseStats`

Identita: `SYMBOL-a21a69f59a4f6531`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<MealDoseStats>> getMealDoseStats({int days = 30})
```

Načte dávky agregované podle kategorií spárovaných jídel.

**Vstupy, výsledek a chyby:** days=30 bez místního ořezu; GET /api/v1/statistics/meal-dose-stats, výstup StatsResult\<MealDoseStats>.

**Vazby:** _loadStats → _MealDoseStatsCard; časové a agregační pravidlo vlastní server.


### `StatisticsService.getMealDoseStats.@_query:1`

Identita: `SYMBOL-31a88049e757642d`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
()
```

Vyhodnotí, zda odpověď obsahuje alespoň jednu kategorii.

**Vstupy, výsledek a chyby:** Z GET mapy vytvoří MealDoseStats; prázdné categories → empty bez přiloženého modelu, jinak ok. Výjimky zachytí _query.

**Vazby:** Callback getMealDoseStats; samotný nenulový celkový součet nerozhoduje o úspěšné kartě.


### `StatisticsService.getISFEstimates`

Identita: `SYMBOL-5d73f301540849a5`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
Future<StatsResult<List<Map<String, dynamic>>>> getISFEstimates()
```

Načte uložené odhady citlivosti bez vyžádání nového výpočtu.

**Vstupy, výsledek a chyby:** Bez vstupů; GET /api/v1/statistics/isf-estimates přes _list; seznam map bez typovaného ISF modelu. Žádný parametr vybraného období.

**Vazby:** _loadStats → _ISFCard, která vybírá první záznam každého časového bloku v serverovém pořadí.


### `StatisticsService.getISFEstimates.@_list:1`

Identita: `SYMBOL-4d02132c06800f24`. Soubor: `mobile/lib/core/services/statistics_service.dart`.

```dart
(j)
```

Propustí mapu ISF beze změny do výsledného seznamu.

**Vstupy, výsledek a chyby:** j je mapa již ověřená obalem _list; výstup stejná mapa, bez kopie a kontroly isf_value/confidence_score.

**Vazby:** Callback převodníku getISFEstimates. Vadný typ konkrétního pole se tak může projevit až při kreslení karty.


### `CGMStats`

Identita: `SYMBOL-ae4bca196439a6ab`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
class CGMStats
```

Nese serverový souhrn CGM a poskytuje jeho zobrazovací interpretace.

**Vstupy, výsledek a chyby:** Neměnné číselné a nullable doplňkové vlastnosti; jednotky v datovém slovníku níže. Nevlastní zdrojová měření ani výpočet TIR.

**Vazby:** StatisticsService → _CGMStatsCard, _TIRBarWidget a popisek trendu.


### `CGMStats.new`

Identita: `SYMBOL-408e164b01b77ba7`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
const CGMStats({
    required this.periodDays, required this.avgGlucose,
    required this.sdGlucose, required this.cvPercent,
    required this.gmiPercent, required this.gmiMmolmol,
    required this.tirPercent, required this.tbr1Percent,
    required this.tbr2Percent, required this.tar1Percent,
    required this.tar2Percent, required this.totalReadings,
    required this.sensorActivePercent,
    this.tirLow = 3.9, this.tirHigh = 10.0,
    this.belowTargetPercent,
    this.titrPercent,
    this.daysWithData,
    this.gmiStav,
  })
```

Sestaví souhrn z již připravených hodnot.

**Vstupy, výsledek a chyby:** Povinná základní pole; tirLow=3.9, tirHigh=10.0 jako kompatibilní default, doplňky nullable. Neověřuje rozsah, součet procent ani konečnost.

**Vazby:** Volá fromJson nebo syntetické testy; žádná síť ani DB.


### `CGMStats.gmiSkryte`

Identita: `SYMBOL-849c652fc4160f8b`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
bool get gmiSkryte
```

Rozhodne, zda má GMI nahradit pomlčka.

**Vstupy, výsledek a chyby:** Bez vstupu; true pouze pro gmiStav==malo_dat. Null nebo neznámý stav vrací false.

**Vazby:** Používá gmiText; absence stavu staršího serveru tedy číslo neskryje.


### `CGMStats.gmiText`

Identita: `SYMBOL-977ab36c29942dcc`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
String get gmiText
```

Vytvoří hlavní text dlaždice GMI.

**Vstupy, výsledek a chyby:** Pomlčka při gmiSkryte, jinak gmiPercent na jedno desetinné místo a %. Bez přepočtu mmol/mol.

**Vazby:** _CGMStatsCard; čisté formátování.


### `CGMStats.gmiPoznamka`

Identita: `SYMBOL-11fab1ca380a011e`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
String? get gmiPoznamka
```

Doplní kvalitu podkladů a druhou jednotku k zobrazenému GMI.

**Vstupy, výsledek a chyby:** malo_dat: hranice 10 dní a případný daysWithData; orientacni: méně než 14 dní; ok: text odhadu a porovnání cíle. Ostatní stavy/null → null. Procenta na 1, mmol/mol na 0 desetinných míst.

**Vazby:** _CGMStatsCard. Používá již poslaný přepočet, neprovádí vlastní klinické hodnocení.


### `CGMStats.belowTargetForBar`

Identita: `SYMBOL-66202cbd84c65483`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
double get belowTargetForBar
```

Vrátí podíl pod osobní mezí pro nepřekrývající se pruh.

**Vstupy, výsledek a chyby:** Je-li belowTargetPercent zadán, vrátí ho beze změny. Jinak při totalReadings<=0 nula; jinak max(0,100−tirPercent−tar1Percent), zaokrouhleno na 1 místo. Horní omezení 100 zde není.

**Vazby:** _TIRBarWidget; kompatibilní větev staršího serveru, nesmí použít standardní TBR pod 3,9.


### `CGMStats.tirRangeLabel`

Identita: `SYMBOL-698f6581b2d47078`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
String get tirRangeLabel
```

Vysloví skutečné meze osobního pásma spolu s jednotkou.

**Vstupy, výsledek a chyby:** tirLow/tirHigh na 1 desetinné místo, spojeno pomlčkou a mmol/L. Nenormuje obrácené meze.

**Vazby:** Nápověda trendu a pruh TIR; čistý getter.


### `CGMStats.fromJson`

Identita: `SYMBOL-3b49c9bc6f63fab4`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
factory CGMStats.fromJson(Map<String, dynamic> j)
```

Přeloží serverová pole do mobilního souhrnu a zachová kompatibilní nepovinná pole.

**Vstupy, výsledek a chyby:** j musí obsahovat základní čísla; period_days/total_readings jsou int. Číselné metriky převádí num→double; chybějící meze mají 3.9/10.0, ostatní doplňky zůstávají null. Typové chyby nezachytává.

**Vazby:** Volá StatisticsService, jehož _query je převede na failed.


### `CGMStats.cvInterpretation`

Identita: `SYMBOL-ffd432f29b5d6f33`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
String get cvInterpretation
```

Pojmenuje kolísání podle hranice 36 %.

**Vstupy, výsledek a chyby:** cvPercent<=36 → Stabilní, jinak Vyšší kolísání; bez kontroly NaN a bez účinků.

**Vazby:** Ve čtené stránce se barva vyhodnocuje zvlášť a tento getter nemá nalezeného přímého produkčního volajícího; užívají jej testy.


### `DailyTIR`

Identita: `SYMBOL-b6937469dfc9e43e`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
class DailyTIR
```

Uchovává jeden den trendu TIR, jeho průměr a počet měření.

**Vstupy, výsledek a chyby:** date, tirPercent (%), avgGlucose (mmol/l), readingCount (počet). Bez vlastního životního cyklu mimo seznam výsledku.

**Vazby:** StatisticsService.getDailyTIR → _TIRTrendChart.


### `DailyTIR.new`

Identita: `SYMBOL-9a1192e0827ebffd`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
const DailyTIR({
    required this.date, required this.tirPercent,
    required this.avgGlucose, required this.readingCount,
  })
```

Vytvoří denní bod z předaných hodnot.

**Vstupy, výsledek a chyby:** Všechny čtyři hodnoty povinné; žádná validace procent, dne ani počtu. Bez účinků.

**Vazby:** fromJson a testovací příklady.


### `DailyTIR.fromJson`

Identita: `SYMBOL-264112851600e91b`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
factory DailyTIR.fromJson(Map<String, dynamic> j)
```

Parsuje jeden den serverového trendu.

**Vstupy, výsledek a chyby:** date přes DateTime.parse bez toLocal; tir_percent/avg_glucose přes num→double, reading_count jako int. Neplatné datum/typ vyvolá chybu.

**Vazby:** Převodník _list; není zde přepočet do jiného časového pásma.


### `IOBCGMPoint`

Identita: `SYMBOL-7901983e775d6689`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
class IOBCGMPoint
```

Uchovává časový bod aktivního inzulínu s volitelně dostupnou glykémií.

**Vstupy, výsledek a chyby:** timestamp, iobValue v U, cgmValue v mmol/l nebo null. Chybějící CGM nevyřadí IOB bod.

**Vazby:** StatisticsService.getIOBCGMOverlay → _IOBCGMChart.


### `IOBCGMPoint.new`

Identita: `SYMBOL-0d70bb7588b5227c`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
const IOBCGMPoint({
    required this.timestamp, required this.iobValue, this.cgmValue,
  })
```

Vytvoří bod souběhu s povinným IOB a volitelnou CGM.

**Vstupy, výsledek a chyby:** timestamp a iobValue povinné, cgmValue default null. Žádná validace kladnosti či čerstvosti.

**Vazby:** fromJson; bez vedlejších účinků.


### `IOBCGMPoint.fromJson`

Identita: `SYMBOL-66d7674378a9484a`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
factory IOBCGMPoint.fromJson(Map<String, dynamic> j)
```

Převede čas souběhu do lokálního času telefonu a číselné hodnoty do double.

**Vstupy, výsledek a chyby:** timestamp parse().toLocal(), iob_value povinné num, cgm_value chybějící/null zůstane null; nula se v mobilním parseru zachová. Chyby přebírá _query.

**Vazby:** Převodník _list; násobení IOB pro kreslení patří až do grafu.


### `StressCGMPoint`

Identita: `SYMBOL-aae73f3b0ffd80db`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
class StressCGMPoint
```

Uchovává jedno serverem spárované skóre stresu a glykémii.

**Vstupy, výsledek a chyby:** timestamp, stress celé skóre, cgmValue mmol/l. Nemá pole koeficientu korelace.

**Vazby:** StatisticsService.getStressCGM → _StressCGMScatter.


### `StressCGMPoint.new`

Identita: `SYMBOL-deb3f37e96d055a7`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
const StressCGMPoint({
    required this.timestamp, required this.stress, required this.cgmValue,
  })
```

Vytvoří spárovaný bod bez dalšího párování nebo kontroly mezí.

**Vstupy, výsledek a chyby:** Všechny tři argumenty povinné; bez vedlejších účinků a bez tolerance času vyhodnocované v klientu.

**Vazby:** fromJson a testy.


### `StressCGMPoint.fromJson`

Identita: `SYMBOL-6e7b29c2188fbf18`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
factory StressCGMPoint.fromJson(Map<String, dynamic> j)
```

Parsuje serverový čas a hodnoty bodu stresu.

**Vstupy, výsledek a chyby:** timestamp parse().toLocal(); stress musí být int, cgm_value num. Chybějící/vadná data vyvolají chybu místo bodu s nulami.

**Vazby:** Převodník _list; jediný vadný bod způsobí failed celé sekce.


### `MealDoseCategoryStat`

Identita: `SYMBOL-b7782e1bbd8ea8fa`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
class MealDoseCategoryStat
```

Nese řádek dávkování přiřazeného ke kategorii jídel.

**Vstupy, výsledek a chyby:** category název, mealCount počet odlišných jídel, avgDose/minDose/maxDose/totalInsulin v U. Průměr patří dávkám, nikoli součtu na jídlo.

**Vazby:** MealDoseStats → _MealDoseStatsCard a _rowFor.


### `MealDoseCategoryStat.new`

Identita: `SYMBOL-f5cf2036359c5713`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
const MealDoseCategoryStat({
    required this.category,
    required this.mealCount,
    required this.avgDose,
    required this.minDose,
    required this.maxDose,
    required this.totalInsulin,
  })
```

Vytvoří řádek kategorie z již agregovaných hodnot.

**Vstupy, výsledek a chyby:** Všech sedm polí povinných; neověřuje min<=avg<=max ani shodu s počtem jídel.

**Vazby:** fromJson; čistý datový konstruktor.


### `MealDoseCategoryStat.fromJson`

Identita: `SYMBOL-b2acba37bd71f8ee`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
factory MealDoseCategoryStat.fromJson(Map<String, dynamic> j)
```

Převede kategoriální souhrn s tolerantními defaulty pro chybějící údaje.

**Vstupy, výsledek a chyby:** Chybějící category → Ostatní; chybějící/null číselná pole → 0, meal_count přes toInt. Nečíselný přítomný typ stále selže.

**Vazby:** Převodník uvnitř MealDoseStats; tolerance může skrýt chybějící číslo jako nulu.


### `MealDoseStats`

Identita: `SYMBOL-27eb963092edc6ed`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
class MealDoseStats
```

Nese celé období kategoriálních souhrnů dávek a jejich součet.

**Vstupy, výsledek a chyby:** periodDays, categories, totalMealsWithDose a totalInsulinU (U). Pole jsou final, ale předaný seznam není obecně hluboce neměnný.

**Vazby:** StatisticsService.getMealDoseStats → _MealDoseStatsCard.


### `MealDoseStats.new`

Identita: `SYMBOL-7fc374a607fe7c08`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
const MealDoseStats({
    required this.periodDays,
    required this.categories,
    required this.totalMealsWithDose,
    required this.totalInsulinU,
  })
```

Sestaví výsledek z připraveného seznamu a souhrnů.

**Vstupy, výsledek a chyby:** Čtyři povinné argumenty; bez přepočtu součtu z kategorií, bez validace a bez I/O.

**Vazby:** fromJson nebo testy; vlastník seznamu musí hlídat případnou mutaci.


### `MealDoseStats.fromJson`

Identita: `SYMBOL-17bbdfdb2135c7e2`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
factory MealDoseStats.fromJson(Map<String, dynamic> j)
```

Převede objekt kategoriálních statistik včetně vnořených řádků.

**Vstupy, výsledek a chyby:** Chybějící/null číselná pole → 0; chybějící categories → prázdný seznam. Výsledný seznam je pevné délky (growable:false), nikoli immutable. Přítomné vadné typy/řádek selžou.

**Vazby:** getMealDoseStats; prázdné categories rozhodují o empty nezávisle na souhrnných číslech.


### `MealDoseStats.fromJson.@map:1`

Identita: `SYMBOL-4a722488737f451f`. Soubor: `mobile/lib/data/models/statistics_models.dart`.

```dart
(e)
```

Zpracuje jedinou vnořenou kategorii při převodu odpovědi.

**Vstupy, výsledek a chyby:** e musí být Map s textovými klíči; cast<String,dynamic> a MealDoseCategoryStat.fromJson. Chyba nezpůsobí přeskočení řádku, ale selhání převodu.

**Vazby:** Callback map v konstruktoru MealDoseStats.fromJson; bez dalších účinků.


## Ověření a meze

Významová kontrola obou celých souborů a produkčních volajících byla provedena 7. října 2026. Existující testy zahrnují `b19_statistiky_2026_10_02_test.dart`, `statistiky_tri_stavy_2026_09_21c_test.dart`, `statistiky_prazdno_neni_ok_2026_09_21_test.dart` a `insulin_statistics_tir_popisek_test.dart`; jejich existence není tvrzením, že byl nyní spuštěn celý Flutter suite. Kvalita odborného pravidla se posuzuje odděleně v matematické příručce.


**Aktualizace U4, 11. října 2026:** změny zdroje jsou srovnané s předchozím snímkem. Nové izolované kontroly pokrývají vybrané textové a datumové funkce; starší běhy zůstávají důkazem původní revize. Nejde o nové vykonání celých obrazovek. [Souvislosti U4](../../technika/zmeny-u4.md).
