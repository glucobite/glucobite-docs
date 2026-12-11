# Inzulinové statistiky: individuální reference

Celý aktuální zdroj má 113 definic: 109 nově popsaných a čtyři zachované vlastní helpery. Níže má každá nová definice vlastní meaning8; callbacky také stabilní roli. Přesné UTF-16 offsety a SHA jsou v samostatné evidenci. Source-only bez Flutter, aplikace, DB nebo HTTP běhu.

[Technická souvislost](../../technika/inzulinove-statistiky-ui.md)

## Zachované vlastní helpery

| ID | Definice | Stávající karta |
|---|---|---|
| SYMBOL-52bae3ecea6265a9 | `tirBarStatistik` | [Zachovaný význam](rucni-glykemie-a-texty.md#symbol-52bae3ecea6265a9) |
| SYMBOL-b61133985c8074c1 | `textZTohoPod39` | [Zachovaný význam](u4-texty-a-import.md#symbol-b61133985c8074c1) |
| SYMBOL-142444f669f0a46c | `isfBlokPopisek` | [Zachovaný význam](u4-texty-a-import.md#symbol-142444f669f0a46c) |
| SYMBOL-7620f319f6514062 | `isfSpolehlivostPopisek` | [Zachovaný význam](u4-texty-a-import.md#symbol-7620f319f6514062) |

Tyto čtyři karty ani jejich runtime evidence se nemění a nepočítají jako nové. Aktuální sourceSHA odpovídá jejich poslednímu statickému review.

## Již popsané konkrétní závislosti

| ID | Definice | Karta |
|---|---|---|
| SYMBOL-884963dbe065431a | `StatsOutcome` | [Původní význam](statistiky-klient.md) |
| SYMBOL-5302fda8c396b58e | `StatsResult` | [Původní význam](statistiky-klient.md) |
| SYMBOL-e1b0d8c76f996bf8 | `StatsResult.empty` | [Původní význam](statistiky-klient.md) |
| SYMBOL-2296e088acfe0ffa | `StatsResult.failed` | [Původní význam](statistiky-klient.md) |
| SYMBOL-eecaa1fa4445a422 | `StatisticsService._query` | [Původní význam](statistiky-klient.md) |
| SYMBOL-3a698af4691c0e87 | `StatisticsService.getCGMStats` | [Původní význam](statistiky-klient.md) |
| SYMBOL-21e837e960039d4f | `StatisticsService.getDailyTIR` | [Původní význam](statistiky-klient.md) |
| SYMBOL-563470de58f90615 | `StatisticsService.getIOBCGMOverlay` | [Původní význam](statistiky-klient.md) |
| SYMBOL-c6ea21088ebd19a5 | `StatisticsService.getStressCGM` | [Původní význam](statistiky-klient.md) |
| SYMBOL-a21a69f59a4f6531 | `StatisticsService.getMealDoseStats` | [Původní význam](statistiky-klient.md) |
| SYMBOL-5d73f301540849a5 | `StatisticsService.getISFEstimates` | [Původní význam](statistiky-klient.md) |
| SYMBOL-977ab36c29942dcc | `CGMStats.gmiText` | [Původní význam](statistiky-klient.md) |
| SYMBOL-11fab1ca380a011e | `CGMStats.gmiPoznamka` | [Původní význam](statistiky-klient.md) |
| SYMBOL-66202cbd84c65483 | `CGMStats.belowTargetForBar` | [Původní význam](statistiky-klient.md) |
| SYMBOL-698f6581b2d47078 | `CGMStats.tirRangeLabel` | [Původní význam](statistiky-klient.md) |
| SYMBOL-66d7674378a9484a | `IOBCGMPoint.fromJson` | [Původní význam](statistiky-klient.md) |
| SYMBOL-6e7b29c2188fbf18 | `StressCGMPoint.fromJson` | [Původní význam](statistiky-klient.md) |
| SYMBOL-17bbdfdb2135c7e2 | `MealDoseStats.fromJson` | [Původní význam](statistiky-klient.md) |
| SYMBOL-82971e11b1f7ea8d | `NutritionDayCard.new` | [Původní význam](karta-vyzivy-dne.md#symbol-82971e11b1f7ea8d) |
| SYMBOL-0120e7b574e5c9e2 | `_NutritionDayCardState.didUpdateWidget` | [Původní význam](karta-vyzivy-dne.md#symbol-0120e7b574e5c9e2) |
| SYMBOL-1a1e795afbf8b79f | `_NutritionDayCardState._nacist` | [Původní význam](karta-vyzivy-dne.md#symbol-1a1e795afbf8b79f) |
| SYMBOL-5d7d2245584c7b14 | `InsulinDoseDao.getForStatistics` | [Původní význam](inzulinove-davky-dao.md#symbol-5d7d2245584c7b14) |

<a id="symbol-4ae0552895dc3fc6"></a>

## InsulinStatisticsPage

`SYMBOL-4ae0552895dc3fc6` · class · zdrojové řádky 23–29

```dart
class InsulinStatisticsPage extends StatefulWidget
```

**Účel:** Veřejný StatefulWidget pro třetí navigační větev Statistiky.

**Vstupy:** Volitelný key; žádný route argument, datum, účet ani období.

**Výstup:** Widget typu InsulinStatisticsPage.

**Postup:** _InsulinStatisticsPageState s default week a dnešním lokálním dnem.

**Vedlejší účinky:** Konstrukce nečte DB ani server; vlastní initState zahájí dva načítací toky.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _InsulinStatisticsPageState.build.

**Volající a návaznosti:** AppRouter builder /insulin-statistics.

**Čas a souběh:** State se při zachování shell větve může zachovat; nemá vlastní lifecycle refresh.

<a id="symbol-2a97e8facbd1cf5a"></a>

## InsulinStatisticsPage.new

`SYMBOL-2a97e8facbd1cf5a` · constructor · zdrojové řádky 25–25

```dart
const InsulinStatisticsPage({super.key})
```

**Účel:** Sestaví InsulinStatisticsPage s konkrétními předanými fields.

**Vstupy:** Volitelný key; žádný route argument, datum, účet ani období.

**Výstup:** InsulinStatisticsPage instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: _InsulinStatisticsPageState s default week a dnešním lokálním dnem.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Konstrukce nečte DB ani server; vlastní initState zahájí dva načítací toky.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: AppRouter builder /insulin-statistics.

**Čas a souběh:** State se při zachování shell větve může zachovat; nemá vlastní lifecycle refresh.

<a id="symbol-ac449b0027193ae7"></a>

## InsulinStatisticsPage.createState

`SYMBOL-ac449b0027193ae7` · method · zdrojové řádky 27–28

```dart
State<InsulinStatisticsPage> createState()
```

**Účel:** Vytvoří vlastní instanci stavu přehledu.

**Vstupy:** Žádný parametr; instance widgetu.

**Výstup:** State\<InsulinStatisticsPage> typu _InsulinStatisticsPageState.

**Postup:** Vrátí nový State; fields mají default week a den vytvořený z DateTime.now.

**Vedlejší účinky:** Založení state neprovádí HTTP; teprve initState sestaví service a volá _nactiVse.

**Chyby a meze:** Žádný catch; DI zde ještě neprobíhá.

**Volající a návaznosti:** Flutter StatefulWidget lifecycle.

**Čas a souběh:** Nová instance resetuje výběr; zachovaná shell instance může zůstat se starými snapshoty.

<a id="symbol-1f7f28f23803fe1e"></a>

## _InsulinStatisticsPageState

`SYMBOL-1f7f28f23803fe1e` · class · zdrojové řádky 31–602

```dart
class _InsulinStatisticsPageState extends State<InsulinStatisticsPage>
```

**Účel:** Udržuje období, kalendářní den, lokální dávky a šest serverových StatsResult.

**Vstupy:** State rámec pro InsulinStatisticsPage; _range week, _den dateOnly(now), _loading true, šest empty.

**Výstup:** Stav s requestGen a StatisticsService vytvořeným při initState.

**Postup:** _nactiVse zvýší společnou generaci; Den vypne loading, jinak paralelně zahájí lokální i serverovou větev.

**Vedlejší účinky:** Čte DAO a server jen z metod, nikoli samotnou deklarací.

**Chyby a meze:** Nemá vlastní dispose, observer, account generation nebo společný catch lokální větve.

**Volající a návaznosti:** InsulinStatisticsPage.createState; vlastní lifecycle/build.

**Čas a souběh:** RequestGen chrání pozdní výsledky novějšího požadavku; není zrušení HTTP/DB ani hlídání změny účtu.

<a id="symbol-a765f3b91bcdd1eb"></a>

## _InsulinStatisticsPageState.initState

`SYMBOL-a765f3b91bcdd1eb` · method · zdrojové řádky 70–76

```dart
void initState()
```

**Účel:** Inicializuje serverový wrapper a zahájí první přehled.

**Vstupy:** State lifecycle; GetIt.instance\<ApiClient>().dio.

**Výstup:** void; nastaví late _statsService a spustí _nactiVse.

**Postup:** super.initState, pak StatisticsService(dio:sharedApiDio), pak _nactiVse.

**Vedlejší účinky:** GetIt lookup a následné lokální/serverové čtení.

**Chyby a meze:** Nezachytí chybějící DI; neawaituje oba Future loaderů.

**Volající a návaznosti:** Flutter při prvním připojení state.

**Čas a souběh:** Neopakuje se pouhým návratem do zachované shell větve; žádný lifecycle refresh zde není.

<a id="symbol-90b17c4e8f443498"></a>

## _InsulinStatisticsPageState._nactiVse

`SYMBOL-90b17c4e8f443498` · method · zdrojové řádky 78–90

```dart
void _nactiVse()
```

**Účel:** Přidělí jeden požadavek oběma zdrojům a vyřeší denní režim.

**Vstupy:** Aktuální _range a inkrementovaný _requestGen.

**Výstup:** void; nové gen, nebo denní _loading=false.

**Postup:** ++requestGen; day→setState false a return; jinak _loadData(gen) a _loadStats(gen) bez await.

**Vedlejší účinky:** Spouští DAO i server souběžně; Den je nespustí.

**Chyby a meze:** Lokální Future nemá zde catch; nečeká na společné dokončení.

**Volající a návaznosti:** initState a callback _rangeSelector.onChanged.

**Čas a souběh:** Každé volání zneplatní staré výsledky obou větví; staré operace dál běží, denní NutritionDayCard má vlastní generaci.

<a id="symbol-fff56607a8f9ab04"></a>

## _InsulinStatisticsPageState._nactiVse.@setState:1

`SYMBOL-fff56607a8f9ab04` · callback · zdrojové řádky 85–85

```dart
()
```

Stabilní role: `insulin-statistics.load.day-stop-spinner`.

**Účel:** Vypne loading při přepnutí na Den.

**Vstupy:** Closure bez parametrů; _loading field.

**Výstup:** void; _loading=false.

**Postup:** Pouze nastaví false a caller poté vrátí z _nactiVse.

**Vedlejší účinky:** Mění UI field uvnitř setState; nespouští DAO/server.

**Chyby a meze:** Nemá vlastní mounted guard; caller běží synchronně při init/volbě.

**Volající a návaznosti:** _nactiVse větev day.

**Čas a souběh:** RequestGen byl zvýšen před closure; staré výsledky se tím zneplatní.

<a id="symbol-155c67a4d0881a14"></a>

## _InsulinStatisticsPageState._platne

`SYMBOL-155c67a4d0881a14` · method · zdrojové řádky 92–94

```dart
bool _platne(int gen)
```

**Účel:** Určí, zda smí konkrétní generace přepsat state.

**Vstupy:** int gen a aktuální mounted/_requestGen.

**Výstup:** bool mounted && gen==_requestGen.

**Postup:** Krátce spojí životnost widgetu s rovností posledního request ID.

**Vedlejší účinky:** Neprovádí setState ani zrušení požadavku.

**Chyby a meze:** Nekontroluje uživatele, čas odpovědi nebo range řetězec mimo gen.

**Volající a návaznosti:** Po await v _loadData a obou větvích _loadStats.

**Čas a souběh:** Guard se vyhodnocuje při commitu; sám nebrání již proběhlému čtení nebo HTTP.

<a id="symbol-7205f3e1b46dfd7a"></a>

## _InsulinStatisticsPageState._loadData

`SYMBOL-7205f3e1b46dfd7a` · method · zdrojové řádky 96–113

```dart
Future<void> _loadData(int gen)
```

**Účel:** Načte lokální dávky pro zvolené časové okno.

**Vstupy:** int gen; snapshot _selectedDays, DateTime.now, getIt\<InsulinDoseDao>.

**Výstup:** Future\<void>; při platném gen _doses a _loading=false.

**Postup:** Synchronně setState loading=true; from=lokální dnešní půlnoc−Duration(days), to=now; await getForStatistics; commit jen _platne.

**Vedlejší účinky:** DAO čtení; skutečný DAO filtr isDeleted=false, isPrime=false, obě časové meze inclusive, řazení timestamp desc.

**Chyby a meze:** Nemá vlastní try/catch/finally. Chyba DAO ponechá _loading=true a propaguje neawaitovanou Future; serverový catch toto neopraví.

**Volající a návaznosti:** _nactiVse pro week/month/3months.

**Čas a souběh:** Days/now se zachytí před await; úvodní loading není guarded gen. Window zahrne dnešní část dne, kterou render dávkových součtů později vyloučí; Duration není kalendářní konstruktér přes DST.

<a id="symbol-dd598ee13c1ae02d"></a>

## _InsulinStatisticsPageState._loadData.@setState:1

`SYMBOL-dd598ee13c1ae02d` · callback · zdrojové řádky 97–97

```dart
()
```

Stabilní role: `insulin-statistics.load.doses-spinner`.

**Účel:** Zobrazí spinner lokální dávkové větve.

**Vstupy:** Closure bez parametrů; _loading.

**Výstup:** void; _loading=true.

**Postup:** První synchronní operace _loadData nastaví true.

**Vedlejší účinky:** Změna field a následný rebuild.

**Chyby a meze:** Tento úvodní commit nekontroluje _platne(gen); chyba následného DAO nemá finallyfalse.

**Volající a návaznosti:** _loadData před DAO await.

**Čas a souběh:** Spouští se před prvním await, nikoli až po serverových statistikách.

<a id="symbol-7d7eb0bfc6b1ed92"></a>

## _InsulinStatisticsPageState._loadData.@setState:2

`SYMBOL-7d7eb0bfc6b1ed92` · callback · zdrojové řádky 108–111

```dart
()
```

Stabilní role: `insulin-statistics.load.commit-doses`.

**Účel:** Převezme nové lokální dávky a schová spinner.

**Vstupy:** Zachycený doses List\<InsulinDoseRow>.

**Výstup:** void; _doses=doses, _loading=false.

**Postup:** Dvě přiřazení v jednom setState.

**Vedlejší účinky:** Mění pouze lokální snapshot, žádné dávky v DB.

**Chyby a meze:** Platnost hlídá vnější _platne(gen), closure nevaliduje rows.

**Volající a návaznosti:** _loadData po DAO.

**Čas a souběh:** Commit jen po mounted+nejnovější gen; serverová větev může pořád běžet.

<a id="symbol-d6f480a82569a325"></a>

## _InsulinStatisticsPageState._selectedDays

`SYMBOL-d6f480a82569a325` · getter · zdrojové řádky 115–121

```dart
int get _selectedDays
```

**Účel:** Převede rozsah na délku požadavku.

**Vstupy:** String _range.

**Výstup:** int day 1, week 7, month 30, jinak 90.

**Postup:** Vnořené ternární porovnání tří známých hodnot; default pro 3months i neznámý řetězec je 90.

**Vedlejší účinky:** Pouze čtení field, bez I/O.

**Chyby a meze:** Nevaliduje neznámý range; month není kalendářní měsíc.

**Volající a návaznosti:** _loadData, _loadStats a popisky kratších sekcí v build.

**Čas a souběh:** Vyhodnocuje aktuální field při zavolání; oba loadery si délku zachytí před await.

<a id="symbol-d6f5a3a251f92295"></a>

## _InsulinStatisticsPageState._loadStats

`SYMBOL-d6f5a3a251f92295` · method · zdrojové řádky 123–180

```dart
Future<void> _loadStats(int gen)
```

**Účel:** Načte šest serverových sekcí a uloží je pod společným gen.

**Vstupy:** int gen; days=_selectedDays; již vytvořená StatisticsService.

**Výstup:** Future\<void>; šest StatsResult fields nebo šest failed při vnější chybě.

**Postup:** Spustí CGM, TIR, IOB min(days×24, 168), stres min(days, 30) Future před čekáním; awaituje v tomto pořadí; až potom samostatně await ISF a mealDose(days). Commit všech šesti najednou jen _platne.

**Vedlejší účinky:** Šest GET přes sdílený Dio; nic neposílá o dávce. ISF nemá range parametr.

**Chyby a meze:** Service _query převádí Dio/parse do failed; vnější catch loguje a při platném gen nastaví všech šest failed(load:e). Neovlivňuje _loading lokální DB větve.

**Volající a návaznosti:** _nactiVse mimo Den.

**Čas a souběh:** První čtyři requesty jsou souběžné, ISF a mealDose následují sériově. Starý gen se mezi await nekontroluje, takže staré navazující GET mohou stále odejít. Jediný commit vznikne až po všech šesti. Odpovědi nejsou společný serverový snapshot.

<a id="symbol-62e11eaa82da12c9"></a>

## _InsulinStatisticsPageState._loadStats.@setState:1

`SYMBOL-62e11eaa82da12c9` · callback · zdrojové řádky 155–162

```dart
()
```

Stabilní role: `insulin-statistics.load.commit-six-server-sections`.

**Účel:** Převezme šest samostatných výsledků serveru.

**Vstupy:** Zachycené cgm, tir, iob, stress, isf, mealDose typu StatsResult.

**Výstup:** void; šest fields aktualizováno.

**Postup:** Přiřadí všech šest až po posledním await mealDose.

**Vedlejší účinky:** UI snapshot šesti sekcí, bez dosewrite.

**Chyby a meze:** Jednotlivý failed zůstane výsledkem, nepropaguje výjimku; outerguard_ platne již prošel.

**Volající a návaznosti:** _loadStats normální dokončení.

**Čas a souběh:** Společný commit nenutí šest endpointů sdílet čas dotazu nebo serverovou transakci.

<a id="symbol-21aeb3ba325160d5"></a>

## _InsulinStatisticsPageState._loadStats.@setState:2

`SYMBOL-21aeb3ba325160d5` · callback · zdrojové řádky 169–177

```dart
()
```

Stabilní role: `insulin-statistics.load.commit-all-failed`.

**Účel:** Označí všechny serverové sekce jako nenačtené při vnější chybě.

**Vstupy:** Zachycené e; failed string load:e.

**Výstup:** void; 6 StatsResult.failed.

**Postup:** Sestaví jeden diagnostický důvod a přiřadí každému poli failed.

**Vedlejší účinky:** Změna UI, nikoli uložená chyba DB; debugPrint je už v outercatch.

**Chyby a meze:** _loading lokální dávkové větve zde nemění; nepřidává Retry.

**Volající a návaznosti:** _loadStats catch po _platne guardu.

**Čas a souběh:** Stará generace sem nemůže commitnout přes guard; neznamená zrušené requesty.

<a id="symbol-a734b9f334cb6ec8"></a>

## _InsulinStatisticsPageState.build

`SYMBOL-a734b9f334cb6ec8` · method · zdrojové řádky 182–484

```dart
Widget build(BuildContext context)
```

**Účel:** Složí lokální inzulínové karty a podmíněné serverové přehledy.

**Vstupy:** BuildContext, l10n, theme, _loading, _range, _doses a šest StatsResult.

**Výstup:** Scaffold: spinner, nebo Den s NutritionDayCard, nebo periodický ListView.

**Postup:** CGM přehled jen isOk; ostatní listy z data??[]; TIR>0, IOB>=5, stres>=10, ISF>0, meal categories>0. Zvlášť filtruje přesné rapid/long; na konci skládá společnou chybějící kartu ze stavů a počtů.

**Vedlejší účinky:** Vytvoří SuppliesStatsCard/NutritionDayCard s jejich vlastním lifecycle; InfoButton otevírá vlastní nápovědy až akcí. Zde žádný přímý dose write.

**Chyby a meze:** AppLocalizations! vyžaduje provider. Načítací spinner řídí jen DAO; staré serverové fields se před novým load nemažou, proto mohou být do dokončení nového serverového gen staré.

**Volající a návaznosti:** Flutter rebuild po load/volbě období.

**Čas a souběh:** Den skryje všechny ostatní statistiky; změna dne nevolá tento serverový loader. CGM empty může nést data prahů pro TIR popisek, aniž se CGM card kreslí. Nejsou vlastní refresh/retry, timer nebo auth gate.

<a id="symbol-9ea2548b03b81ac2"></a>

## _InsulinStatisticsPageState.build.@where:1

`SYMBOL-9ea2548b03b81ac2` · callback · zdrojové řádky 239–239

```dart
(d)
```

Stabilní role: `insulin-statistics.filter.dose-type.rapid`.

**Účel:** Vybere přesný typ rapid pro vlastní dávkovou kartu.

**Vstupy:** InsulinDoseRow d z _doses.

**Výstup:** bool d.insulinType==rapid.

**Postup:** Rovnost řetězce; ne rapid!=long ani fallback.

**Vedlejší účinky:** Bez zápisu; caller vytvoří nový seznam toList.

**Chyby a meze:** Neznámé typy ani null se sem nepřičtou; prime/deleted už řeší DAO.

**Volající a návaznosti:** State.build→_InsulinTypeSection rapid.

**Čas a souběh:** Zachovává pořadí DAO; časový filtr dneška dělá child později.

<a id="symbol-88fe5c447fc75ad0"></a>

## _InsulinStatisticsPageState.build.@where:2

`SYMBOL-88fe5c447fc75ad0` · callback · zdrojové řádky 248–248

```dart
(d)
```

Stabilní role: `insulin-statistics.filter.dose-type.long`.

**Účel:** Vybere přesný typ long pro vlastní dávkovou kartu.

**Vstupy:** InsulinDoseRow d z _doses.

**Výstup:** bool d.insulinType==long.

**Postup:** Rovnost řetězce; ne rapid!=long ani fallback.

**Vedlejší účinky:** Bez zápisu; caller vytvoří nový seznam toList.

**Chyby a meze:** Neznámé typy ani null se sem nepřičtou; prime/deleted už řeší DAO.

**Volající a návaznosti:** State.build→_InsulinTypeSection long.

**Čas a souběh:** Zachovává pořadí DAO; časový filtr dneška dělá child později.

<a id="symbol-5f545626f442480c"></a>

## _InsulinStatisticsPageState._sekce

`SYMBOL-5f545626f442480c` · method · zdrojové řádky 486–488

```dart
static StavSekce _sekce(StatsResult<Object?> r, int pocet)
```

**Účel:** Předá výsledek sekce a počet do rozhodovacího helperu.

**Vstupy:** StatsResult<Object?> r a int pocet spočtený callerem.

**Výstup:** StavSekce record (vysledek:r.outcome, pocet:pocet).

**Postup:** Nemění počet podle isOk; zachová outcome i předaný počet.

**Vedlejší účinky:** Bez I/O a změny state.

**Chyby a meze:** Nevaliduje nezápornost nebo konzistenci outcome/data.

**Volající a návaznosti:** State.build šestkrát pro chybejiciSekceStatistik.

**Čas a souběh:** Čistá projekce aktuálního snapshotu; žádné čekání.

<a id="symbol-1d33744e1c9f854c"></a>

## _InsulinStatisticsPageState._rangeSelector

`SYMBOL-1d33744e1c9f854c` · method · zdrojové řádky 490–502

```dart
Widget _rangeSelector(AppLocalizations l10n)
```

**Účel:** Napojí čtyři lokalizované názvy na vlastní výběr rozsahu.

**Vstupy:** AppLocalizations l10n a aktuální _range.

**Výstup:** _RangeSelector s day/week/month/3months labels a callbackem.

**Postup:** Sestaví pevně 4 labels a předá aktuální hodnotu; onChanged zvlášť nastaví field a volá _nactiVse.

**Vedlejší účinky:** Pouhé sestavení nic nenačte; akce callbacku spustí nový gen.

**Chyby a meze:** Nevynucuje validní range mimo UI; _RangeSelector potřebuje čtyři labels.

**Volající a návaznosti:** build a _denView.

**Čas a souběh:** Selector zůstává v obou režimech, pokud ho právě neschovává _loading spinner.

<a id="symbol-c02115e9f92db1d7"></a>

## _InsulinStatisticsPageState._rangeSelector.@onChanged:1

`SYMBOL-c02115e9f92db1d7` · callback · zdrojové řádky 498–501

```dart
(v)
```

Stabilní role: `insulin-statistics.range.choose`.

**Účel:** Přepne rozsah a zahájí nový společný request.

**Vstupy:** String v z selectoru.

**Výstup:** void; _range=v, potom _nactiVse.

**Postup:** setState closure změní range a ihned následuje generace/reload.

**Vedlejší účinky:** Nový load nebo denní vypnutí spinneru; nepersistuje preference.

**Chyby a meze:** Neověřuje v proti čtyřem možnostem; opakovaný klik také zahájí load.

**Volající a návaznosti:** _RangeSelector onChanged.

**Čas a souběh:** Dvě synchronní operace před await loaderů; staré výsledky odřízne nový gen.

<a id="symbol-a0b2aac2af182618"></a>

## _InsulinStatisticsPageState._rangeSelector.@onChanged:1.@setState:1

`SYMBOL-a0b2aac2af182618` · callback · zdrojové řádky 499–499

```dart
()
```

Stabilní role: `insulin-statistics.range.commit`.

**Účel:** Zapíše právě vybraný řetězec rozsahu.

**Vstupy:** Zachycené v.

**Výstup:** void; _range=v.

**Postup:** Jedno přiřazení uvnitř setState.

**Vedlejší účinky:** Lokální UI field bez prefs.

**Chyby a meze:** Nekontroluje platnost řetězce; _selectedDays mádefault 90.

**Volající a návaznosti:** Parent onChanged těsně před_nactiVse.

**Čas a souběh:** Samotná closure nemění requestGen; to udělá bezprostřední caller.

<a id="symbol-ad46450138c6eddb"></a>

## _InsulinStatisticsPageState._denView

`SYMBOL-ad46450138c6eddb` · method · zdrojové řádky 504–585

```dart
Widget _denView(AppLocalizations l10n)
```

**Účel:** Zobrazí kalendářní den a pouze výživovou kartu.

**Vstupy:** l10n, _den; dnes=dateOnly(DateTime.now) zachycené při build.

**Výstup:** ListView se selector, šipkami, klikacím datem, NutritionDayCard(den:_den) a poznámkou.

**Postup:** jeDnes=!_den.isBefore(dnes); pravá šipka null při dnes/budoucnosti; levá vždyaktivní; datum otevírá picker.

**Vedlejší účinky:** Změnou dne aktualizuje parametr child; child má didUpdateWidget reload. Žádné přímé CGM/ISF/DAOstat požadavky.

**Chyby a meze:** Levá šipka nemádva roky spodní mez; omezenídva roky platí pro picker, nikoli celý denní režim.

**Volající a návaznosti:** build při day.

**Čas a souběh:** Dnes se samo o půlnoci timerem neobnoví; closure šipek používají zachycené dnes. Konstrukce kalendářního posunu se liší od Duration aritmetiky grafu.

<a id="symbol-f9f1532f1052024c"></a>

## _InsulinStatisticsPageState._denView.@onPressed:1

`SYMBOL-f9f1532f1052024c` · callback · zdrojové řádky 526–528

```dart
()
```

Stabilní role: `insulin-statistics.day.previous`.

**Účel:** Posune denní výživu o den zpět.

**Vstupy:** Klik; zachycené dnes a aktuální _den.

**Výstup:** void přes setState.

**Postup:** Vnořená closure zavolá posunDne(_den, -1, dnes:dnes).

**Vedlejší účinky:** Změní parametr NutritionDayCard a tím její vlastní reload.

**Chyby a meze:** Levá šipka má vždy callback, žádná spodní dvouletá mez.

**Volající a návaznosti:** Předchozí den IconButton.

**Čas a souběh:** Používá dnešek z posledního build, ne nový now při kliknutí.

<a id="symbol-a30a3e90d64d5852"></a>

## _InsulinStatisticsPageState._denView.@onPressed:1.@setState:1

`SYMBOL-a30a3e90d64d5852` · callback · zdrojové řádky 527–527

```dart
()
```

Stabilní role: `insulin-statistics.day.commit-previous`.

**Účel:** Zapíše předchozí kalendářní den.

**Vstupy:** _den a zachycené dnes.

**Výstup:** void; _den=posunDne(_den, -1, ...).

**Postup:** Použije kalendářní DateTime konstruktér v helperu.

**Vedlejší účinky:** Lokální state bez přímého statsGET.

**Chyby a meze:** Nemá vlastní date min; pickerrozsah neaplikuje.

**Volající a návaznosti:** Previous button setState.

**Čas a souběh:** Nový den může být starší neždva roky; futureclamp chrání jenhornímez.

<a id="symbol-c86c2f61c8ca9e4d"></a>

## _InsulinStatisticsPageState._denView.@onTap:1

`SYMBOL-c86c2f61c8ca9e4d` · callback · zdrojové řádky 538–538

```dart
()
```

Stabilní role: `insulin-statistics.day.open-calendar`.

**Účel:** Zahájí asynchronní výběr dne z klikacího data.

**Vstupy:** Tap; context, _den, l10n.

**Výstup:** void přes unawaited Future.

**Postup:** Volá unawaited(_vybratDenVKalendari(l10n)).

**Vedlejší účinky:** Otevře date picker z helperu.

**Chyby a meze:** Nemá busyguard/catch, případná chyba helperFuture není zde awaitovaná.

**Volající a návaznosti:** InkWell data.

**Čas a souběh:** Nečeká v UI handleru; helper kontroluje mounted až po dialogu.

<a id="symbol-4942c10ee7860733"></a>

## _InsulinStatisticsPageState._denView.@callback:1

`SYMBOL-4942c10ee7860733` · callback · zdrojové řádky 570–572

```dart
()
```

Stabilní role: `insulin-statistics.day.next`.

**Účel:** Posune den dopředu jen když ho build povolil.

**Vstupy:** Klik; zachycené dnes, _den.

**Výstup:** void přes setState.

**Postup:** Callback je ternární onPressed jeDnes?null:closure; uvnitř posunDne +1.

**Vedlejší účinky:** Změna NutritionDayCard dne, žádný vlastní serverový statistik load.

**Chyby a meze:** Closure sama znovu neověří jeDnes; helper má futureclamp.

**Volající a návaznosti:** Další den IconButton, jen když _den<dnes při build.

**Čas a souběh:** Canonical rawname @callback:1 zachováno; AST jej označí @onPressed:2, stejný přesný span.

<a id="symbol-2b878a11d0361be2"></a>

## _InsulinStatisticsPageState._denView.@callback:1.@setState:1

`SYMBOL-2b878a11d0361be2` · callback · zdrojové řádky 571–571

```dart
()
```

Stabilní role: `insulin-statistics.day.commit-next`.

**Účel:** Zapíše následující den s horním limitem dnes.

**Vstupy:** _den, zachycené dnes.

**Výstup:** void; _den=posunDne(_den, 1, ...).

**Postup:** Kalendářní helper přidá 1 do day a clampuje proti dnes.

**Vedlejší účinky:** Lokální state.

**Chyby a meze:** Nekontroluje spodní dvouletou mez; žádné storage.

**Volající a návaznosti:** Next button setState.

**Čas a souběh:** Canonical i parent@callback identity zachována přes stejný sourceoffset.

<a id="symbol-ad28068b88c7b7fa"></a>

## _InsulinStatisticsPageState._vybratDenVKalendari

`SYMBOL-ad28068b88c7b7fa` · method · zdrojové řádky 587–601

```dart
Future<void> _vybratDenVKalendari(AppLocalizations l10n)
```

**Účel:** Otevře ohraničený date picker pro denní výživu.

**Vstupy:** l10n, _den, context a dateOnly(now).

**Výstup:** Future\<void>; při platném výběru změní _den.

**Postup:** Vytvoří rozsahdva kalendářní roky..dnes; initialDate clamp; await showDatePicker; null nebo !mounted return; jinak commit clamp se stejným zachyceným rozsahem.

**Vedlejší účinky:** Navigační modal date picker; žádné ruční serverové čtení.

**Chyby a meze:** Nemá catch nebo busy guard; několik pickerů může doběhnout v jiném pořadí.

**Volající a návaznosti:** unawaited _denView.onTap.

**Čas a souběh:** Mounted kontrola po dialogu chrání commit, range/dnes se po čekání neobnoví; nepotlačuje starší dialog jen novým requestGen.

<a id="ui-e9e5d17f71a5bfab"></a>
**Otevření dialogu `UI-e9e5d17f71a5bfab`** (`showDatePicker`, `insulin_statistics_page.dart:592`, vlastník `_InsulinStatisticsPageState._vybratDenVKalendari`): Kalendář dne ve statistikách inzulínu (`showDatePicker`, nápověda `b7DayPickHelp`). Rozsah dává `rozsahKalendareDne`: dva roky zpět až dnešek; výchozí den se do něj ořízne přes `omezDenNaRozsah`. Vybraný den se ořízne stejně a nastaví jako `_den`; zrušení nic nemění.

<a id="symbol-223e46d406c371c8"></a>

## _InsulinStatisticsPageState._vybratDenVKalendari.@setState:1

`SYMBOL-223e46d406c371c8` · callback · zdrojové řádky 600–600

```dart
()
```

Stabilní role: `insulin-statistics.day.commit-picker`.

**Účel:** Převezme den vrácený date pickerem.

**Vstupy:** Nenull vybrany a zachycený rozsah.

**Výstup:** void; _den=omezDenNaRozsah(vybrany, rozsah).

**Postup:** Před commit helper již zkontroloval mounted.

**Vedlejší účinky:** Změní day child parametr, žádný dosewrite.

**Chyby a meze:** Žádný generační guard mezi několika picker odpověďmi.

**Volající a návaznosti:** _vybratDenVKalendari po await.

**Čas a souběh:** Použije rozsah spočtený před otevřením, půlnoc během dialogu jej nerozšíří.

<a id="symbol-ef50ac1cdcc4db79"></a>

## rozsahKalendareDne

`SYMBOL-ef50ac1cdcc4db79` · function · zdrojové řádky 604–610

```dart
DateTimeRange rozsahKalendareDne(DateTime dnes)
```

**Účel:** Sestaví kalendářní meze pickeru v lokálním dni.

**Vstupy:** DateTime dnes; převod přes DateUtils.dateOnly.

**Výstup:** DateTimeRange(start:DateTime(year−2, month, day), end:d).

**Postup:** Odečte 2 od roku v konstruktéru, nikoli 730 dnů; vrací dateOnly horní konec.

**Vedlejší účinky:** Bez I/O; nový range.

**Chyby a meze:** Nehlídá původní zónu; DateUtils.dateOnly vytváří lokální datum. Neexistující datum 29.2 se normalizuje Dart konstruktérem.

**Volající a návaznosti:** _vybratDenVKalendari.

**Čas a souběh:** Čistý výsledek vůči explicitnímu dnes; žádné DateTime.now uvnitř.

<a id="symbol-92b2dd1c6383c383"></a>

## omezDenNaRozsah

`SYMBOL-92b2dd1c6383c383` · function · zdrojové řádky 612–620

```dart
DateTime omezDenNaRozsah(DateTime den, DateTimeRange rozsah)
```

**Účel:** Ořízne vybraný den do mezí pickeru.

**Vstupy:** DateTime den, DateTimeRange rozsah.

**Výstup:** Lokální dateOnly den nebo přesná start/end hodnota.

**Postup:** Před start→start; za end→end; jinak d.

**Vedlejší účinky:** Bez zápisu nebo widgetu.

**Chyby a meze:** Neprovádí vlastní normalizaci range.start/end nebo ověření jeho konzistence.

**Volající a návaznosti:** Picker initialDate a pozdní commit vybraného data.

**Čas a souběh:** Porovnává časové instanty dateOnly s předaným rozsahem; běžný caller předá lokální půlnoci.

<a id="symbol-7f7ad1383ff613e2"></a>

## posunDne

`SYMBOL-7f7ad1383ff613e2` · function · zdrojové řádky 622–629

```dart
DateTime posunDne(DateTime den, int o, {required DateTime dnes})
```

**Účel:** Posune datum po kalendářních složkách a omezí budoucnost.

**Vstupy:** DateTime den, int o, required DateTime dnes.

**Výstup:** DateTime(den.year, den.month, den.day+o), nejvýš dateOnly(dnes).

**Postup:** Konstruktér normalizuje přetečení měsíce; pokud novy>dnesDen vrátí dnesDen.

**Vedlejší účinky:** Bez I/O; nepřidává Duration hodin.

**Chyby a meze:** Žádná spodní 2letá mez ani omezení velikosti o. Vstupní čas/zónový flag se nekopíruje.

**Volající a návaznosti:** Levá/pravá šipka _denView.

**Čas a souběh:** Používá explicitní dnes z closure; výsledek lokální kalendářní půlnoc, nikoli posun instantu o24h.

<a id="symbol-8e2bacee1f2659ba"></a>

## popisDne

`SYMBOL-8e2bacee1f2659ba` · function · zdrojové řádky 631–639

```dart
String popisDne(AppLocalizations l10n, DateTime den, {required DateTime dnes})
```

**Účel:** Vrátí Dnes, Včera nebo ručně sestavené datum.

**Vstupy:** l10n, DateTime den, required DateTime dnes.

**Výstup:** String l10n.t2cDayToday, t2cDayYesterday nebo d. m. rok.

**Postup:** Oba vstupy dateOnly; rovnost s t nebo DateTime(t.year, t.month, t.day−1); jinak složky data.

**Vedlejší účinky:** Jen text, žádný Intl formatter a žádné I/O.

**Chyby a meze:** Ostatní data mají stejný numerický pořádek bez locale formátu; nezahrne zónu.

**Volající a návaznosti:** Klikací datum v _denView.

**Čas a souběh:** Dnes/Včera vztaženo k explicitnímu zachycenému dnes, ne k serverovému času.

<a id="symbol-126ee93e8741ff59"></a>

## popisekZkracenehoObdobi

`SYMBOL-126ee93e8741ff59` · function · zdrojové řádky 641–652

```dart
String? popisekZkracenehoObdobi(
  AppLocalizations l10n,
  int vybraneDny,
  int maxDny,
)
```

**Účel:** Přizná, když sekce načítá kratší okno než selector.

**Vstupy:** l10n, int vybraneDny, int maxDny.

**Výstup:** Lokalizovaný insulinStatsShortenedPeriod(maxDny) při vybraneDny>maxDny, jinak null.

**Postup:** Jedno striktní porovnání; nevypočítává skutečný nejstarší bod.

**Vedlejší účinky:** Bez requestu; jen vysvětlující string.

**Chyby a meze:** Nekontroluje kladnost nebo skutečné pokrytí dat; není to měření freshness.

**Volající a návaznosti:** State.build pro IOB max 168/24=7 a stres max 30.

**Čas a souběh:** Vybrané 1/7/30/90 a statická mez; nepřevádí kalendářní měsíce.

<a id="symbol-52d7e9a82ce80614"></a>

## chybejiciSekceStatistik

`SYMBOL-52d7e9a82ce80614` · function · zdrojové řádky 664–747

```dart
List<(String, String)> chybejiciSekceStatistik({
  required StavSekce cgmStats,
  required StavSekce dailyTir,
  required StavSekce iobCgm,
  required StavSekce stressCgm,
  required StavSekce isf,
  required StavSekce mealDose,
})
```

**Účel:** Sestaví šest konkrétních přiznání chybějících sekcí.

**Vstupy:** Šest named StavSekce recordů CGM, TIR, IOB, stres, ISF, mealDose.

**Výstup:** List<(String, String)> v pevném pořadí nebo jeden společný all failed řádek.

**Postup:** Nejprve every failed→společný text; jinak radek:failed má přednost, pak počet==0 u4sekcí, <5IOB, <10stres; nenull rows zachová.

**Vedlejší účinky:** Čisté rozhodnutí bez widgetů, DB nebo endpointů.

**Chyby a meze:** Empty outcome s nadprahovým počtem se samo nevypíše; pomocník nevaliduje kontradikci. Text offline nebo chyba je obecná UI kategorie, ne diagnóza sítě.

**Volající a návaznosti:** State.build→_ChybejiciSekce.

**Čas a souběh:** Počty a outcome jsou snapshotšesti výsledků; při novém load mohou ještě pocházet z předchozího období.

<a id="symbol-d2e1e57bb93e91a4"></a>

## chybejiciSekceStatistik.@every:1

`SYMBOL-d2e1e57bb93e91a4` · callback · zdrojové řádky 686–686

```dart
(s)
```

Stabilní role: `insulin-statistics.missing.all-failed-predicate`.

**Účel:** Testuje, zda konkrétní sekce selhala.

**Vstupy:** StavSekce s.

**Výstup:** bool s.vysledek==StatsOutcome.failed.

**Postup:** Každý record vyhodnotí přes every v pevném seznamušesti sekcí.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Počet s.pocet ignoruje; empty není failed.

**Volající a návaznosti:** chybejiciSekceStatistik all failed brána.

**Čas a souběh:** Synchronní short-circuit every; všech šestifailed dává jeden řádek.

<a id="symbol-821093225faa07da"></a>

## chybejiciSekceStatistik.radek

`SYMBOL-821093225faa07da` · function · zdrojové řádky 697–706

```dart
(String, String)? radek(
    String nazev,
    StavSekce s, {
    required bool Function(int pocet) chybi,
    required String Function(int pocet) prazdno,
  })
```

**Účel:** Rozhodne jeden failed/nízký počet řádek.

**Vstupy:** nazev, StavSekce s, required chybi(int) a prazdno(int).

**Výstup:** Dvojice názvu/důvodu nebo null.

**Postup:** failed→_nenacetloSe bez volání count callbacků; jinak chybi(pocet), při true prazdno(pocet); jinak null.

**Vedlejší účinky:** Volá pouze dodané čisté lokální callbacky.

**Chyby a meze:** Bez catch callbacků a bez zvláštního empty porovnání; neodvozuje důvod z failure stringu.

**Volající a návaznosti:** Šest volání z chybejiciSekceStatistik.

**Čas a souběh:** Synchronní priorita failed před counts; žádné asynchronní zotavení.

<a id="symbol-09c77e0fc70950e6"></a>

## chybejiciSekceStatistik.@chybi:1

`SYMBOL-09c77e0fc70950e6` · callback · zdrojové řádky 712–712

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.cgm.count-predicate`.

**Účel:** Určí chybějící počet pro sekci cgm.

**Vstupy:** int n, počet této sekce.

**Výstup:** bool n == 0.

**Postup:** Použije přesně n == 0; failed už má v radek přednost.

**Vedlejší účinky:** Čistý predicate bez načítání.

**Chyby a meze:** Nevaliduje nezápornost a nededukuje outcome z počtu.

**Volající a návaznosti:** radek pro cgm v chybejiciSekceStatistik.

**Čas a souběh:** Vyhodnocen jen pokud outcome není failed; práh odpovídá běžné viditelnosti této sekce.

<a id="symbol-ef67076ad25ffd05"></a>

## chybejiciSekceStatistik.@prazdno:1

`SYMBOL-ef67076ad25ffd05` · callback · zdrojové řádky 713–713

```dart
(_)
```

Stabilní role: `insulin-statistics.missing.cgm.reason-text`.

**Účel:** Sestaví konkrétní důvod nedostatku dat cgm.

**Vstupy:** int n; ucgm ignorován v pevném textu.

**Výstup:** String: za vybrané období nejsou žádná CGM data

**Postup:** Vrátí aktuální hardcoded českou větu; nevytváří skutečný serverový dotaz.

**Vedlejší účinky:** Bez I/O nebo léčebné akce.

**Chyby a meze:** Jde o text obecné UI kategorie, ne nově ověřenou příčinu chybějících dat.

**Volající a návaznosti:** radek jen pro nenfailed count pod prahem n == 0.

**Čas a souběh:** Text patří k aktuálnímu předanému count snapshotu; nepředpovídá kdy data přibudou.

<a id="symbol-29415840028b63c4"></a>

## chybejiciSekceStatistik.@chybi:2

`SYMBOL-29415840028b63c4` · callback · zdrojové řádky 718–718

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.daily-tir.count-predicate`.

**Účel:** Určí chybějící počet pro sekci daily-tir.

**Vstupy:** int n, počet této sekce.

**Výstup:** bool n == 0.

**Postup:** Použije přesně n == 0; failed už má v radek přednost.

**Vedlejší účinky:** Čistý predicate bez načítání.

**Chyby a meze:** Nevaliduje nezápornost a nededukuje outcome z počtu.

**Volající a návaznosti:** radek pro daily-tir v chybejiciSekceStatistik.

**Čas a souběh:** Vyhodnocen jen pokud outcome není failed; práh odpovídá běžné viditelnosti této sekce.

<a id="symbol-587324ff4da3ccb7"></a>

## chybejiciSekceStatistik.@prazdno:2

`SYMBOL-587324ff4da3ccb7` · callback · zdrojové řádky 719–719

```dart
(_)
```

Stabilní role: `insulin-statistics.missing.daily-tir.reason-text`.

**Účel:** Sestaví konkrétní důvod nedostatku dat daily-tir.

**Vstupy:** int n; udaily-tir ignorován v pevném textu.

**Výstup:** String: zatím není ani jeden celý den s CGM daty

**Postup:** Vrátí aktuální hardcoded českou větu; nevytváří skutečný serverový dotaz.

**Vedlejší účinky:** Bez I/O nebo léčebné akce.

**Chyby a meze:** Jde o text obecné UI kategorie, ne nově ověřenou příčinu chybějících dat.

**Volající a návaznosti:** radek jen pro nenfailed count pod prahem n == 0.

**Čas a souběh:** Text patří k aktuálnímu předanému count snapshotu; nepředpovídá kdy data přibudou.

<a id="symbol-5d45d64de45e7e41"></a>

## chybejiciSekceStatistik.@chybi:3

`SYMBOL-5d45d64de45e7e41` · callback · zdrojové řádky 724–724

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.iob-cgm.count-predicate`.

**Účel:** Určí chybějící počet pro sekci iob-cgm.

**Vstupy:** int n, počet této sekce.

**Výstup:** bool n < 5.

**Postup:** Použije přesně n < 5; failed už má v radek přednost.

**Vedlejší účinky:** Čistý predicate bez načítání.

**Chyby a meze:** Nevaliduje nezápornost a nededukuje outcome z počtu.

**Volající a návaznosti:** radek pro iob-cgm v chybejiciSekceStatistik.

**Čas a souběh:** Vyhodnocen jen pokud outcome není failed; práh odpovídá běžné viditelnosti této sekce.

<a id="symbol-7bc6a97b9e0b35a9"></a>

## chybejiciSekceStatistik.@prazdno:3

`SYMBOL-7bc6a97b9e0b35a9` · callback · zdrojové řádky 725–725

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.iob-cgm.reason-text`.

**Účel:** Sestaví konkrétní důvod nedostatku dat iob-cgm.

**Vstupy:** int n; uiob-cgm vložen do textu.

**Výstup:** String: potřebuje aspoň 5 bodů, zatím jich je $n

**Postup:** Vrátí aktuální hardcoded českou větu; nevytváří skutečný serverový dotaz.

**Vedlejší účinky:** Bez I/O nebo léčebné akce.

**Chyby a meze:** Jde o text obecné UI kategorie, ne nově ověřenou příčinu chybějících dat.

**Volající a návaznosti:** radek jen pro nenfailed count pod prahem n < 5.

**Čas a souběh:** Text patří k aktuálnímu předanému count snapshotu; nepředpovídá kdy data přibudou.

<a id="symbol-0abc747b24ed889f"></a>

## chybejiciSekceStatistik.@chybi:4

`SYMBOL-0abc747b24ed889f` · callback · zdrojové řádky 730–730

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.stress-cgm.count-predicate`.

**Účel:** Určí chybějící počet pro sekci stress-cgm.

**Vstupy:** int n, počet této sekce.

**Výstup:** bool n < 10.

**Postup:** Použije přesně n < 10; failed už má v radek přednost.

**Vedlejší účinky:** Čistý predicate bez načítání.

**Chyby a meze:** Nevaliduje nezápornost a nededukuje outcome z počtu.

**Volající a návaznosti:** radek pro stress-cgm v chybejiciSekceStatistik.

**Čas a souběh:** Vyhodnocen jen pokud outcome není failed; práh odpovídá běžné viditelnosti této sekce.

<a id="symbol-cfc6be9f7c379834"></a>

## chybejiciSekceStatistik.@prazdno:4

`SYMBOL-cfc6be9f7c379834` · callback · zdrojové řádky 731–731

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.stress-cgm.reason-text`.

**Účel:** Sestaví konkrétní důvod nedostatku dat stress-cgm.

**Vstupy:** int n; ustress-cgm vložen do textu.

**Výstup:** String: potřebuje aspoň 10 párování s Garminem, zatím jich je $n

**Postup:** Vrátí aktuální hardcoded českou větu; nevytváří skutečný serverový dotaz.

**Vedlejší účinky:** Bez I/O nebo léčebné akce.

**Chyby a meze:** Jde o text obecné UI kategorie, ne nově ověřenou příčinu chybějících dat.

**Volající a návaznosti:** radek jen pro nenfailed count pod prahem n < 10.

**Čas a souběh:** Text patří k aktuálnímu předanému count snapshotu; nepředpovídá kdy data přibudou.

<a id="symbol-be923ce2e9b8cfbf"></a>

## chybejiciSekceStatistik.@chybi:5

`SYMBOL-be923ce2e9b8cfbf` · callback · zdrojové řádky 736–736

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.isf.count-predicate`.

**Účel:** Určí chybějící počet pro sekci isf.

**Vstupy:** int n, počet této sekce.

**Výstup:** bool n == 0.

**Postup:** Použije přesně n == 0; failed už má v radek přednost.

**Vedlejší účinky:** Čistý predicate bez načítání.

**Chyby a meze:** Nevaliduje nezápornost a nededukuje outcome z počtu.

**Volající a návaznosti:** radek pro isf v chybejiciSekceStatistik.

**Čas a souběh:** Vyhodnocen jen pokud outcome není failed; práh odpovídá běžné viditelnosti této sekce.

<a id="symbol-d7c8654ac4474b99"></a>

## chybejiciSekceStatistik.@prazdno:5

`SYMBOL-d7c8654ac4474b99` · callback · zdrojové řádky 737–738

```dart
(_)
```

Stabilní role: `insulin-statistics.missing.isf.reason-text`.

**Účel:** Sestaví konkrétní důvod nedostatku dat isf.

**Vstupy:** int n; uisf ignorován v pevném textu.

**Výstup:** String: zatím žádná izolovaná korekční dávka (bez jídla ±2 h), ze které by šla spočítat

**Postup:** Vrátí aktuální hardcoded českou větu; nevytváří skutečný serverový dotaz.

**Vedlejší účinky:** Bez I/O nebo léčebné akce.

**Chyby a meze:** Jde o text obecné UI kategorie, ne nově ověřenou příčinu chybějících dat.

**Volající a návaznosti:** radek jen pro nenfailed count pod prahem n == 0.

**Čas a souběh:** Text patří k aktuálnímu předanému count snapshotu; nepředpovídá kdy data přibudou.

<a id="symbol-67324e737462d0ac"></a>

## chybejiciSekceStatistik.@chybi:6

`SYMBOL-67324e737462d0ac` · callback · zdrojové řádky 743–743

```dart
(n)
```

Stabilní role: `insulin-statistics.missing.meal-dose.count-predicate`.

**Účel:** Určí chybějící počet pro sekci meal-dose.

**Vstupy:** int n, počet této sekce.

**Výstup:** bool n == 0.

**Postup:** Použije přesně n == 0; failed už má v radek přednost.

**Vedlejší účinky:** Čistý predicate bez načítání.

**Chyby a meze:** Nevaliduje nezápornost a nededukuje outcome z počtu.

**Volající a návaznosti:** radek pro meal-dose v chybejiciSekceStatistik.

**Čas a souběh:** Vyhodnocen jen pokud outcome není failed; práh odpovídá běžné viditelnosti této sekce.

<a id="symbol-21df7f546b917869"></a>

## chybejiciSekceStatistik.@prazdno:6

`SYMBOL-21df7f546b917869` · callback · zdrojové řádky 744–744

```dart
(_)
```

Stabilní role: `insulin-statistics.missing.meal-dose.reason-text`.

**Účel:** Sestaví konkrétní důvod nedostatku dat meal-dose.

**Vstupy:** int n; umeal-dose ignorován v pevném textu.

**Výstup:** String: zatím žádná dávka spárovaná s jídlem, které má kategorii

**Postup:** Vrátí aktuální hardcoded českou větu; nevytváří skutečný serverový dotaz.

**Vedlejší účinky:** Bez I/O nebo léčebné akce.

**Chyby a meze:** Jde o text obecné UI kategorie, ne nově ověřenou příčinu chybějících dat.

**Volající a návaznosti:** radek jen pro nenfailed count pod prahem n == 0.

**Čas a souběh:** Text patří k aktuálnímu předanému count snapshotu; nepředpovídá kdy data přibudou.

<a id="symbol-665119800f51d734"></a>

## _RangeSelector

`SYMBOL-665119800f51d734` · class · zdrojové řádky 751–804

```dart
class _RangeSelector extends StatelessWidget
```

**Účel:** Čtyřpoložkový vizuální přepínač Den/Týden/Měsíc/3 měsíce.

**Vstupy:** required range String, labels List\<String> a ValueChanged\<String> onChanged.

**Výstup:** Widget typu _RangeSelector.

**Postup:** Pill Row pro pevné hodnoty day, week, month, 3months v tomto pořadí.

**Vedlejší účinky:** Žádné vlastní DB/HTTP; onTap předává zvolenou hodnotu ven.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _RangeSelector.build.

**Volající a návaznosti:** State._rangeSelector ve všech rozsazích.

**Čas a souběh:** Neukládá volbu; čtyři labels se indexují přímo, bez length guardu.

<a id="symbol-176daa98a876dd2f"></a>

## _RangeSelector.new

`SYMBOL-176daa98a876dd2f` · constructor · zdrojové řádky 752–756

```dart
const _RangeSelector({
    required this.range,
    required this.labels,
    required this.onChanged,
  })
```

**Účel:** Sestaví _RangeSelector s konkrétními předanými fields.

**Vstupy:** required range String, labels List\<String> a ValueChanged\<String> onChanged.

**Výstup:** _RangeSelector instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Pill Row pro pevné hodnoty day, week, month, 3months v tomto pořadí.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Žádné vlastní DB/HTTP; onTap předává zvolenou hodnotu ven.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State._rangeSelector ve všech rozsazích.

**Čas a souběh:** Neukládá volbu; čtyři labels se indexují přímo, bez length guardu.

<a id="symbol-076d6aea60171946"></a>

## _RangeSelector.build

`SYMBOL-076d6aea60171946` · method · zdrojové řádky 764–803

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí a připojíčtyři volby rozsahu.

**Vstupy:** context; range, labels, onChanged.

**Výstup:** Container s Row čtyř Expanded GestureDetector.

**Postup:** for i0..3; vybraný porovná range==_values[i]; onTap předá hodnotu na indexu.

**Vedlejší účinky:** Kliknutí volá parent ValueChanged, build samotný neukládá.

**Chyby a meze:** Labels indexuje bez length guardu; neznámý range nevybere žádnou pill.

**Volající a návaznosti:** State._rangeSelector.

**Čas a souběh:** Closure zachytí konkrétní i dané iterace; ani opakovaný klik na zvolenou hodnotu není zablokován.

<a id="symbol-ce5929c10327c65b"></a>

## _RangeSelector.build.@onTap:1

`SYMBOL-ce5929c10327c65b` · callback · zdrojové řádky 779–779

```dart
()
```

Stabilní role: `insulin-statistics.range.emit-item`.

**Účel:** Odešle hodnotu kliknuté pill do parentu.

**Vstupy:** Zachycený indexi a ValueChanged\<String> onChanged.

**Výstup:** void; onChanged(_values[i]).

**Postup:** Index čtyřčlenné smyčky mapuje přímo na day/week/month/3months.

**Vedlejší účinky:** Vyvolá parent callback, který přepne range a reload.

**Chyby a meze:** Sám neověřuje odlišnost od aktuálního range.

**Volající a návaznosti:** GestureDetector pro každou zečtyři pills.

**Čas a souběh:** Jedna syntaxclosure vytváří čtyři konkrétní UI instance; stabilní role popisuje tuto zdrojovou definici.

<a id="symbol-4a0d35b605ba2a7e"></a>

## _CGMStatsCard

`SYMBOL-4a0d35b605ba2a7e` · class · zdrojové řádky 808–859

```dart
class _CGMStatsCard extends StatelessWidget
```

**Účel:** Šest dlaždic serverového CGM přehledu a volitelné vysvětlení GMI.

**Vstupy:** required CGMStats stats.

**Výstup:** Widget typu _CGMStatsCard.

**Postup:** Průměr, GMI, CV, SD, Měření, Aktivita; barvy CV/aktivity a modelový GMI text.

**Vedlejší účinky:** Nevypočítává TIR/GMI ze surových měření a neposílá HTTP.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _CGMStatsCard.build.

**Volající a návaznosti:** State.build jen při _cgmStats.isOk a data nenull.

**Čas a souběh:** Čísla jsou snapshot odpovědi; barva není nové klinické posouzení.

<a id="symbol-e052acd20a91c7db"></a>

## _CGMStatsCard.new

`SYMBOL-e052acd20a91c7db` · constructor · zdrojové řádky 810–810

```dart
const _CGMStatsCard({required this.stats})
```

**Účel:** Sestaví _CGMStatsCard s konkrétními předanými fields.

**Vstupy:** required CGMStats stats.

**Výstup:** _CGMStatsCard instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Průměr, GMI, CV, SD, Měření, Aktivita; barvy CV/aktivity a modelový GMI text.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Nevypočítává TIR/GMI ze surových měření a neposílá HTTP.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build jen při _cgmStats.isOk a data nenull.

**Čas a souběh:** Čísla jsou snapshot odpovědi; barva není nové klinické posouzení.

<a id="symbol-d1064fb090654792"></a>

## _CGMStatsCard.build

`SYMBOL-d1064fb090654792` · method · zdrojové řádky 812–858

```dart
Widget build(BuildContext context)
```

**Účel:** Formátuje serverový CGM přehled a vlastní barevné prahy.

**Vstupy:** context a CGMStats.

**Výstup:** AppCard se dvěma řádky tří StatTile a volitelným gmiPoznamka.

**Postup:** Průměr/SD fixed1, CV fixed0; cv<=36→gluIn jinak gluHigh; aktivita>=70→gluIn jinak gluHigh; GMI přes gmiText bez explicitní valueColor. Volání glucoseColor(avgGlucose) nepředává osobní tirLow/tirHigh: používá theme default 3.9/10.0.

**Vedlejší účinky:** Volá glucoseColor pro průměr a modelové gettery, ne statistický server.

**Chyby a meze:** Nevyřazuje NaN/outofrange; model může mít backward defaults. Zdravotní prahy jsou vlastní aktuální kód, nikoli nové klinické schválení.

**Volající a návaznosti:** State.build při ok CGM.

**Čas a souběh:** Přehled stojí na jedné serverové odpovědi; GMI nedostatek dat určuje gmiStav modelu, nikoli zde nový počet dní.

<a id="symbol-75d848b4834bc3b5"></a>

## _TIRBarWidget

`SYMBOL-75d848b4834bc3b5` · class · zdrojové řádky 904–939

```dart
class _TIRBarWidget extends StatelessWidget
```

**Účel:** Obaluje existující lokalizovaný TirBar a samostatný text pod 3.9.

**Vstupy:** required CGMStats stats; nullable titrPercent default null.

**Výstup:** Widget typu _TIRBarWidget.

**Postup:** AppCard s nadpisem, pruhem a textZTohoPod39.

**Vedlejší účinky:** Používá čtyři stávající helper/model kontrakty, nepřepočítává serverová procenta.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _TIRBarWidget.build.

**Volající a návaznosti:** State.build při nenull ok CGM stats.

**Čas a souběh:** Null TITR se předává do TirBar; vlastní raw CGM historie se nečte.

<a id="symbol-62d95a21e36a71b4"></a>

## _TIRBarWidget.new

`SYMBOL-62d95a21e36a71b4` · constructor · zdrojové řádky 909–909

```dart
const _TIRBarWidget({required this.stats, this.titrPercent})
```

**Účel:** Sestaví _TIRBarWidget s konkrétními předanými fields.

**Vstupy:** required CGMStats stats; nullable titrPercent default null.

**Výstup:** _TIRBarWidget instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: AppCard s nadpisem, pruhem a textZTohoPod39.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Používá čtyři stávající helper/model kontrakty, nepřepočítává serverová procenta.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build při nenull ok CGM stats.

**Čas a souběh:** Null TITR se předává do TirBar; vlastní raw CGM historie se nečte.

<a id="symbol-f790e57217f30a44"></a>

## _TIRBarWidget.build

`SYMBOL-f790e57217f30a44` · method · zdrojové řádky 911–938

```dart
Widget build(BuildContext context)
```

**Účel:** Předá procenta do existujícího pruhu a odliší podcílový/fixní údaj.

**Vstupy:** context, stats, titrPercent.

**Výstup:** Lokalizovaný nadpis a tirBarStatistik plus textZTohoPod39.

**Postup:** Pruh používá stats.belowTargetForBar z osobního cíle; text pod 3.9 bere tbr1Percent samostatně; TITR je serverové nullable číslo.

**Vedlejší účinky:** Jen widget composition; žádný lokální CGM dotaz.

**Chyby a meze:** Nezaručuje raw procenta 100; TirBar má vlastní flex/legend kontrakt. Čtyři staré helper/model identity se nepřepisují.

**Volající a návaznosti:** State.build při cgmStats nenull.

**Čas a souběh:** TITR null znamená modelově chybějící pole; build sám neověří verzi serveru nebo klinický cíl.

<a id="symbol-4eb10e3ab24c3b31"></a>

## _ChybejiciSekce

`SYMBOL-4eb10e3ab24c3b31` · class · zdrojové řádky 957–1005

```dart
class _ChybejiciSekce extends StatelessWidget
```

**Účel:** Společná přiznávací karta chybějících/nenačtených serverových sekcí.

**Vstupy:** required List<(String, String)> chybi v pořadí dodaném callerem.

**Výstup:** Widget typu _ChybejiciSekce.

**Postup:** Karta Co tu zatím není nebo SizedBox.shrink pro [].

**Vedlejší účinky:** Vykresluje názvy a důvody, nevolá Retry ani endpoint.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _ChybejiciSekce.build.

**Volající a návaznosti:** State.build s chybejiciSekceStatistik.

**Čas a souběh:** Rozhodnutí failed/empty vzniká o patro výš; samotný seznam stavy nerozpozná.

<a id="symbol-2742de3c8c100060"></a>

## _ChybejiciSekce.new

`SYMBOL-2742de3c8c100060` · constructor · zdrojové řádky 960–960

```dart
const _ChybejiciSekce({required this.chybi})
```

**Účel:** Sestaví _ChybejiciSekce s konkrétními předanými fields.

**Vstupy:** required List<(String, String)> chybi v pořadí dodaném callerem.

**Výstup:** _ChybejiciSekce instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Karta Co tu zatím není nebo SizedBox.shrink pro [].

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Vykresluje názvy a důvody, nevolá Retry ani endpoint.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build s chybejiciSekceStatistik.

**Čas a souběh:** Rozhodnutí failed/empty vzniká o patro výš; samotný seznam stavy nerozpozná.

<a id="symbol-c75f5666b603fbc2"></a>

## _ChybejiciSekce.build

`SYMBOL-c75f5666b603fbc2` · method · zdrojové řádky 962–1004

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí dodané názvy a důvody bez zavádějícího prázdna.

**Vstupy:** context a chybi seznam dvojic.

**Výstup:** SizedBox.shrink při[], jinak AppCard Co tu zatím není s RichText řádky.

**Postup:** Zachová pořadí; název tučně a důvod za pomlčkou; nevkládá tlačítko.

**Vedlejší účinky:** Bez nového načítání nebo navigace.

**Chyby a meze:** Nedokáže odvodit failed/empty sama; důvěřuje již připraveným stringům.

**Volající a návaznosti:** State.build po chybejiciSekceStatistik.

**Čas a souběh:** Zobrazí aktuální seznam při rebuild; neplánuje automatický Retry navzdory textu zkuste později.

<a id="symbol-222e8db7a397e707"></a>

## _TIRTrendChart

`SYMBOL-222e8db7a397e707` · class · zdrojové řádky 1029–1093

```dart
class _TIRTrendChart extends StatelessWidget
```

**Účel:** Sloupcový graf denních serverových TIR procent.

**Vstupy:** required List\<DailyTIR> data.

**Výstup:** Widget typu _TIRTrendChart.

**Postup:** Sloupce v pořadí seznamu, osa 0..100 a řídké denní popisky.

**Vedlejší účinky:** Neagreguje měření a nesortuje dny; obsluhuje čtyři vlastní callbacky grafu.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _TIRTrendChart.build.

**Volající a návaznosti:** State.build jen pro neprázdný dailyTIR.

**Čas a souběh:** Prázdno má debug assert a release shrink; stav failed vysvětluje společná karta.

<a id="symbol-4e94a55c1fba25ea"></a>

## _TIRTrendChart.new

`SYMBOL-4e94a55c1fba25ea` · constructor · zdrojové řádky 1031–1031

```dart
const _TIRTrendChart({required this.data})
```

**Účel:** Sestaví _TIRTrendChart s konkrétními předanými fields.

**Vstupy:** required List\<DailyTIR> data.

**Výstup:** _TIRTrendChart instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Sloupce v pořadí seznamu, osa 0..100 a řídké denní popisky.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Neagreguje měření a nesortuje dny; obsluhuje čtyři vlastní callbacky grafu.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build jen pro neprázdný dailyTIR.

**Čas a souběh:** Prázdno má debug assert a release shrink; stav failed vysvětluje společná karta.

<a id="symbol-916c403084557c4e"></a>

## _TIRTrendChart.build

`SYMBOL-916c403084557c4e` · method · zdrojové řádky 1033–1092

```dart
Widget build(BuildContext context)
```

**Účel:** Přeloží denní TIR na sloupce a osy.

**Vstupy:** context a data v serverovém pořadí.

**Výstup:** AppCard BarChart výška 150, osaY0..100, sloupcešířka8.

**Postup:** Assert neprázdno, pak release shrink; asMap index→x; barva>=70green, >=50gluHigh, jinakgluLow; grid interval 25 a callback zvlášťval==70; popisek data na každém 3indexu.

**Vedlejší účinky:** Pouze konstrukce fl_chart dat, bez výpočtu denního TIR.

**Chyby a meze:** Nesortuje, neclampuje raw percent; komentář/nápověda o cílové 70čáře není záruka jejího vykreslení: aktuální grid 25 běžně předá 25/50/75, nikoli 70.

**Volající a návaznosti:** State.build při dailyTIR neprázdný.

**Čas a souběh:** Pořadí a datum jsou z modelu; osaindex není rovnoměrná kalendářní vzdálenost při chybějícím dni. Ověřeno source lokální fl_chart0.69.2, ne vykresleným testem.

<a id="symbol-e6c19ba197f0fa87"></a>

## _TIRTrendChart.build.@map:1

`SYMBOL-e6c19ba197f0fa87` · callback · zdrojové řádky 1051–1063

```dart
(e)
```

Stabilní role: `insulin-statistics.tir.bar-from-day`.

**Účel:** Vytvoří sloupec jedné denní serverové hodnoty.

**Vstupy:** MapEntry<int, DailyTIR> e.

**Výstup:** BarChartGroupData x=e.key, jedenrodtoY=tirPercent.

**Postup:** Barva>=70gluIn, jinak>=50gluHigh, jinakgluLow; šířka 8, zaoblení 3.

**Vedlejší účinky:** Pouze chartdata.

**Chyby a meze:** Neclampuje procento; nesortuje datum. Prahy jsou vlastní prezentační kód.

**Volající a návaznosti:** data.asMap.entries.map v trendbuild.

**Čas a souběh:** X je index vresponse, ne počet dní odkotvy; chybějící dny nezískají 0 sloupec.

<a id="symbol-ca2b95df6fe10d76"></a>

## _TIRTrendChart.build.@getDrawingHorizontalLine:1

`SYMBOL-ca2b95df6fe10d76` · callback · zdrojové řádky 1068–1071

```dart
(val)
```

Stabilní role: `insulin-statistics.tir.grid-line-style`.

**Účel:** Vybere styl již vyžádané mřížkové čáry.

**Vstupy:** double val z fl_chart.

**Výstup:** FlLine; val==70 zelenáalpha0.4, šířka 1.5, dash 5, 3; jinakborder0.5.

**Postup:** Přesná rovnost 70, nedefinuje novou ExtraHorizontalLine.

**Vedlejší účinky:** Nemění seznam ypozic gridu.

**Chyby a meze:** Grid máinterval25 aY0..100, vpřečtené0.69.2iteraci25/50/75 tudíž val 70 běžně nevznikne. Nápověda o 70 čáře nesmí být převzata jako rendering důkaz.

**Volající a návaznosti:** FlGridData.getDrawingHorizontalLine v trendu.

**Čas a souběh:** Knihovní painter volá callback jen pro iterované pozice; ověřeno source bez vykreslení.

<a id="symbol-e48d6d374a699e4d"></a>

## _TIRTrendChart.build.@getTitlesWidget:1

`SYMBOL-e48d6d374a699e4d` · callback · zdrojové řádky 1076–1076

```dart
(v, _)
```

Stabilní role: `insulin-statistics.tir.y-percent-label`.

**Účel:** Formátuje svislý procentní tick.

**Vstupy:** double v a ignorované meta.

**Výstup:** Text v.toInt()+% font 8.

**Postup:** Odřízne desetinnou část, toInt a připojí%.

**Vedlejší účinky:** Jen text.

**Chyby a meze:** Nevztahuje se k naměřené hodnotě konkrétního sloupce; nevaliduje rozsah.

**Volající a návaznosti:** Left side title callback, interval 25.

**Čas a souběh:** Synchronní render hodnoty osy.

<a id="symbol-4a711c12b5aa161f"></a>

## _TIRTrendChart.build.@getTitlesWidget:2

`SYMBOL-4a711c12b5aa161f` · callback · zdrojové řádky 1078–1083

```dart
(v, _)
```

Stabilní role: `insulin-statistics.tir.x-day-label`.

**Účel:** Zobrazí datum jen pro každý třetí index.

**Vstupy:** double v, ignorované meta, data seznam.

**Výstup:** Shrink mimoindex/ne3násobek, jinak Text day.month.

**Postup:** i=v.toInt; 0<=i<len a i%3==0; date=data[i].date.

**Vedlejší účinky:** Bez I/O; nemění pořadí.

**Chyby a meze:** Neukáže rok/zónu a nerozlišuje chybějící kalendářní dny.

**Volající a návaznosti:** Bottom side titles trendu.

**Čas a souběh:** Datum je modelový parsed date, ne lokální nyní.

<a id="symbol-4b6e1a0adeb85c77"></a>

## _IOBCGMChart

`SYMBOL-4b6e1a0adeb85c77` · class · zdrojové řádky 1097–1153

```dart
class _IOBCGMChart extends StatelessWidget
```

**Účel:** Dvě spojnicové řady CGM a graficky zvětšeného IOB.

**Vstupy:** required List\<IOBCGMPoint> points.

**Výstup:** Widget typu _IOBCGMChart.

**Postup:** CGM mmol/L a přerušovaná IOB U×2 proti minutám od prvního bodu.

**Vedlejší účinky:** Nedopočítává fyziologické IOB a nepáruje CGM; používá serverové body.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _IOBCGMChart.build.

**Volající a návaznosti:** State.build při aspoň 5 bodech.

**Čas a souběh:** Pořadí bodů přebírá beze změny; počáteční kotva points.first, nikoli minimum času.

<a id="symbol-f64f465976c1882e"></a>

## _IOBCGMChart.new

`SYMBOL-f64f465976c1882e` · constructor · zdrojové řádky 1099–1099

```dart
const _IOBCGMChart({required this.points})
```

**Účel:** Sestaví _IOBCGMChart s konkrétními předanými fields.

**Vstupy:** required List\<IOBCGMPoint> points.

**Výstup:** _IOBCGMChart instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: CGM mmol/L a přerušovaná IOB U×2 proti minutám od prvního bodu.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Nedopočítává fyziologické IOB a nepáruje CGM; používá serverové body.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build při aspoň 5 bodech.

**Čas a souběh:** Pořadí bodů přebírá beze změny; počáteční kotva points.first, nikoli minimum času.

<a id="symbol-1dc8de9d350662d4"></a>

## _IOBCGMChart.build

`SYMBOL-1dc8de9d350662d4` · method · zdrojové řádky 1101–1147

```dart
Widget build(BuildContext context)
```

**Účel:** Vytvoří CGM a IOB×2 overlay s relativní časovou osou.

**Vstupy:** context, points; min 5 celkových bodů, CGMnullable.

**Výstup:** Shrink při <5, jinak LineChart a dvě legendy.

**Postup:** start=points.first.timestamp; CGM jen nenull; oběx=difference(start).inMinutes.toDouble; IOB y=iobValue×2; CGM curved green, IOB curved gluHigh dashed4, 2; bottom/top/right titles hidden.

**Vedlejší účinky:** Žádný výpočet aktivního inzulínu ani dávky; grafická násobná škála je explicitně v legendě.

**Chyby a meze:** Počet>=5 neznamená 5 CGM; nesortuje, neodmítne zápornýx nebo nonfinite. Souběžná čára sama neprokazuje kauzalitu/rezistenci z nápovědy.

**Volající a návaznosti:** State.build při >=5 points.

**Čas a souběh:** Kotva první dodaný bod; inMinutes zahodí podminutové zbytky. IOBCGMPoint.fromJson převádí timestamp.toLocal.

<a id="symbol-2a0cd3df0f2bd8ea"></a>

## _IOBCGMChart.build.@where:1

`SYMBOL-2a0cd3df0f2bd8ea` · callback · zdrojové řádky 1107–1107

```dart
(p)
```

Stabilní role: `insulin-statistics.iob.cgm-present`.

**Účel:** Vyřadí body bez známé CGM pro zelenou řadu.

**Vstupy:** IOBCGMPoint p.

**Výstup:** bool p.cgmValue!=null.

**Postup:** Jediný null check, žádná freshness nebo kvalita.

**Vedlejší účinky:** Bez zápisu; IOBřada tento filtr nepoužívá.

**Chyby a meze:** Nenull nonfinite hodnota projde; minimum 5 hlídá caller pro celý list.

**Volající a návaznosti:** CGM spot pipeline.

**Čas a souběh:** Zachovápořadí; nepřibližuje časy CGM.

<a id="symbol-480bec40ae7e40c8"></a>

## _IOBCGMChart.build.@map:1

`SYMBOL-480bec40ae7e40c8` · callback · zdrojové řádky 1108–1108

```dart
(p)
```

Stabilní role: `insulin-statistics.iob.cgm-spot`.

**Účel:** Převede nenull CGM na grafový bod.

**Vstupy:** p po where; start timestamp prvního bodu.

**Výstup:** FlSpot(x:inMinutes difference, y:p.cgmValue!).

**Postup:** X double celé minuty od start; YCGMbezeškály.

**Vedlejší účinky:** Jen chartobjekt.

**Chyby a meze:** Force unwrap spoléhá na předchozí filtr; pořadí neopraví a čas nerovná.

**Volající a návaznosti:** cgmSpots.map.

**Čas a souběh:** Podminutové zbytky zahodí; negativní difference ponechá.

<a id="symbol-7877dc9717916ab8"></a>

## _IOBCGMChart.build.@map:2

`SYMBOL-7877dc9717916ab8` · callback · zdrojové řádky 1111–1111

```dart
(p)
```

Stabilní role: `insulin-statistics.iob.insulin-spot-times-two`.

**Účel:** Převede každý IOB bod na grafovou škálu×2.

**Vstupy:** IOBCGMPoint p, zachycený start.

**Výstup:** FlSpot(x:celé minuty od start, y:p.iobValue*2).

**Postup:** Násobí jen Y kvůli společnému grafu; nepřepočítává skutečné U.

**Vedlejší účinky:** Jen chartobjekt, nikolivpodání dávky.

**Chyby a meze:** Neprovádí nonfinite/negativní filtr; nejde o korekční formuli.

**Volající a návaznosti:** iobSpots.map pro všechnybody.

**Čas a souběh:** Stejná minutová kotva jako CGM, bezsortu.

<a id="symbol-8ab4bc830346c4bb"></a>

## _IOBCGMChart._leg

`SYMBOL-8ab4bc830346c4bb` · method · zdrojové řádky 1149–1152

```dart
Widget _leg(BuildContext context, Color c, String t)
```

**Účel:** Sestaví malou legendu dané grafové řady.

**Vstupy:** BuildContext (barva textu z tématu), Color c, String t.

**Výstup:** Row s 14×2 barevnou čárou a9pt textem.

**Postup:** Zobrazí dodaný t bez změny hodnot nebo jednotek.

**Vedlejší účinky:** Bez I/O a klikací akce.

**Chyby a meze:** Neprovádí převod U×2; ten vznikl už při mapování FlSpot.

**Volající a návaznosti:** _IOBCGMChart.build pro CGM aIOB.

**Čas a souběh:** Statický popisek snapshotu, bez závislosti na čase.

<a id="symbol-898dc379bf6805d8"></a>

## _StressCGMScatter

`SYMBOL-898dc379bf6805d8` · class · zdrojové řádky 1157–1211

```dart
class _StressCGMScatter extends StatelessWidget
```

**Účel:** Bodový graf dodaných párů stres/CGM.

**Vstupy:** required List\<StressCGMPoint> points.

**Výstup:** Widget typu _StressCGMScatter.

**Postup:** Scatter stress 0..100, CGM2..15, počítadlo párování a barevné body.

**Vedlejší účinky:** Nepáruje timestamps, nepočítá korelační koeficient a neprokazuje kauzalitu.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _StressCGMScatter.build.

**Volající a návaznosti:** State.build při aspoň 10 bodech.

**Čas a souběh:** Sémantika ±7.5min je převzatý UI popisek a stávající serverová autorita.

<a id="symbol-8ab96c85a3aef92c"></a>

## _StressCGMScatter.new

`SYMBOL-8ab96c85a3aef92c` · constructor · zdrojové řádky 1159–1159

```dart
const _StressCGMScatter({required this.points})
```

**Účel:** Sestaví _StressCGMScatter s konkrétními předanými fields.

**Vstupy:** required List\<StressCGMPoint> points.

**Výstup:** _StressCGMScatter instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Scatter stress 0..100, CGM2..15, počítadlo párování a barevné body.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Nepáruje timestamps, nepočítá korelační koeficient a neprokazuje kauzalitu.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build při aspoň 10 bodech.

**Čas a souběh:** Sémantika ±7.5min je převzatý UI popisek a stávající serverová autorita.

<a id="symbol-32cf5bdd57a8783d"></a>

## _StressCGMScatter.build

`SYMBOL-32cf5bdd57a8783d` · method · zdrojové řádky 1161–1203

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí dodaná párování stresu a CGM.

**Vstupy:** context, points.

**Výstup:** Shrink při <10, jinak 160 vysoký ScatterChart a počet párování.

**Postup:** Každýbodx=stress.toDouble, y=cgmValue, color=_sc alpha 0.6, radius 3; osyX0..100Y2..15, osa X interval 25.

**Vedlejší účinky:** Pouze renderer; žádný Pearson r, matching ±7.5min nebo kauzální model.

**Chyby a meze:** Popisek/nápověda má více barevných skupin, ale _sc sdílí gluHigh pro 26..75. Body mimo osy se zde nefiltrují, barevné prahy nevalidují klinickýstav.

**Volající a návaznosti:** State.build při stress>=10.

**Čas a souběh:** Neřadí podle timestamp a timestamp ani nedává na osu; velikost seznamu je počet párů, nikoli unikátních dnů/osob.

<a id="symbol-c1402422671e5666"></a>

## _StressCGMScatter.build.@map:1

`SYMBOL-c1402422671e5666` · callback · zdrojové řádky 1165–1169

```dart
(p)
```

Stabilní role: `insulin-statistics.stress.pair-spot`.

**Účel:** Přeloží jeden serverový pár na scatter bod.

**Vstupy:** StressCGMPoint p.

**Výstup:** ScatterSpot(stress.toDouble, cgmValue) s painter radius 3.

**Postup:** _sc(stress) vrátítoken, pakalpha0.6; strokeWidth0.

**Vedlejší účinky:** Pouze graph data.

**Chyby a meze:** Žádný koeficient r nebo ověření ±7.5 min; timestamp se nezobrazí.

**Volající a návaznosti:** points.map ve scatterbuild.

**Čas a souběh:** Každý pár je jeden bod; pořadí nevytváří časovou osu.

<a id="symbol-7530675ba753225b"></a>

## _StressCGMScatter.build.@getTitlesWidget:1

`SYMBOL-7530675ba753225b` · callback · zdrojové řádky 1187–1187

```dart
(v, _)
```

Stabilní role: `insulin-statistics.stress.y-glucose-label`.

**Účel:** Formátuje tick CGM osy.

**Vstupy:** double v, ignorované meta.

**Výstup:** Text v.toStringAsFixed(0), font 8.

**Postup:** Zaokrouhlí číslo osy na celé v textu.

**Vedlejší účinky:** Žádné zaokrouhlení raw CGM dat.

**Chyby a meze:** Jednotka v odděleném statickém popisku; žádná range validace.

**Volající a návaznosti:** Scatter lefttitles.

**Čas a souběh:** Čistý render ticku.

<a id="symbol-499ef12ef626bb00"></a>

## _StressCGMScatter.build.@getTitlesWidget:2

`SYMBOL-499ef12ef626bb00` · callback · zdrojové řádky 1189–1189

```dart
(v, _)
```

Stabilní role: `insulin-statistics.stress.x-stress-label`.

**Účel:** Formátuje tick stresové osy.

**Vstupy:** double v, ignorované meta.

**Výstup:** Text v.toInt(), font 8.

**Postup:** Odřízne desetiny; intervalosy25.

**Vedlejší účinky:** Pouzetext.

**Chyby a meze:** Žádný výpočet Garmin stresu, kategorie nebo interpretace.

**Volající a návaznosti:** Scatter bottomtitles.

**Čas a souběh:** Čistý render ticku.

<a id="symbol-c00e2452cde328d5"></a>

## _StressCGMScatter._sc

`SYMBOL-c00e2452cde328d5` · method · zdrojové řádky 1205–1210

```dart
Color _sc(BuildContext context, int s)
```

**Účel:** Vybere barevný token podle stresového čísla.

**Vstupy:** BuildContext (paleta `context.gb`) a int s.

**Výstup:** `gb.gluIn` pro <=25; `gb.gluHigh` pro 26..50 i 51..75; `gb.gluLow` pro >75 (barvy z tématu).

**Postup:** Tři if horní meze; prostřední dvě větve vracejí stejný token.

**Vedlejší účinky:** Bez I/O; aktuální token gluHigh je ve theme žlutý.

**Chyby a meze:** Bezclampu0..100; záporné s je green, >100red. Nápověda low/střední se tím barevně nerozliší.

**Volající a návaznosti:** Scatter body map.

**Čas a souběh:** Čistá prezentační klasifikace, ne příčina zvýšené glykémie.

<a id="symbol-7164b6a6ed449ce3"></a>

## _InsulinTypeSection

`SYMBOL-7164b6a6ed449ce3` · class · zdrojové řádky 1213–1422

```dart
class _InsulinTypeSection extends StatelessWidget
```

**Účel:** Přehled jednoho callerem vyfiltrovaného typu inzulínu.

**Vstupy:** required title String, doses List\<InsulinDoseRow>, color Color, range String.

**Výstup:** Widget typu _InsulinTypeSection.

**Postup:** Denní součty do včerejška, sloupcový graf, průměr U/den a součet U.

**Vedlejší účinky:** Lokální výpočet z dodaných rows; neprovádí změny dávek.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _InsulinTypeSection.build.

**Volající a návaznosti:** State.build zvlášť pro přesné rapid a long.

**Čas a souběh:** Own DateTime.now se bere při build a znovu v grafu; kalendářní komentář není záruka DST aritmetiky.

<a id="symbol-57d134a345c3c5f8"></a>

## _InsulinTypeSection.new

`SYMBOL-57d134a345c3c5f8` · constructor · zdrojové řádky 1214–1219

```dart
const _InsulinTypeSection({
    required this.title,
    required this.doses,
    required this.color,
    required this.range,
  })
```

**Účel:** Sestaví _InsulinTypeSection s konkrétními předanými fields.

**Vstupy:** required title String, doses List\<InsulinDoseRow>, color Color, range String.

**Výstup:** _InsulinTypeSection instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Denní součty do včerejška, sloupcový graf, průměr U/den a součet U.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Lokální výpočet z dodaných rows; neprovádí změny dávek.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build zvlášť pro přesné rapid a long.

**Čas a souběh:** Own DateTime.now se bere při build a znovu v grafu; kalendářní komentář není záruka DST aritmetiky.

<a id="symbol-375ea1052393443e"></a>

## _InsulinTypeSection.build

`SYMBOL-375ea1052393443e` · method · zdrojové řádky 1226–1322

```dart
Widget build(BuildContext context)
```

**Účel:** Spočítá lokální viditelné součty a průměr bez dneška.

**Vstupy:** context, l10n, callerem filtrované doses, title, color, range.

**Výstup:** AppCard no-data nebo graf a dva StatChip.

**Postup:** todayMidnight; visible timestamp<today; seskupí lokální year/month/day a sčítáamount; totalfold; první minimum day; calendarDays=todayMidnight.difference(first).inDays; avg=total/days při >0, jinak 0; range 7/30/jinak90.

**Vedlejší účinky:** Čistá agregace rows, žádný zápis dávky nebo skutečné podání.

**Chyby a meze:** Neověřuje ownrows dolnímez, typ, prime/deleted/toLocal; běžnýcaller už použilDAO+přesnýtyp. Komentář o kalendářních dnech aavg<=max není univerzální důkaz při Duration/DST nebo nesouhlasném vstupu.

**Volající a návaznosti:** State.build zvlášť rapid/long.

**Čas a souběh:** Dnešek vyřazen; den bez dávky od prvního datového dne do dneška je ve jmenovateli jako 24h inDays. Čas now se negeneruje jako společný snapshot s loaderem/grafem.

<a id="symbol-9c7c53515bc1bcd5"></a>

## _InsulinTypeSection.build.@where:1

`SYMBOL-9c7c53515bc1bcd5` · callback · zdrojové řádky 1243–1243

```dart
(d)
```

Stabilní role: `insulin-statistics.dose.exclude-today`.

**Účel:** Vyřadí dnešní a budoucí dávky z agregace typu.

**Vstupy:** InsulinDoseRow d, zachycené todayMidnight.

**Výstup:** bool timestamp.isBefore(todayMidnight).

**Postup:** Striktní instantové porovnání bez toLocal v closure.

**Vedlejší účinky:** Bez DB změny; toList uchová pořadí.

**Chyby a meze:** Dolní mez tady neověří, isPrime/typ neřeší; zajišťuje běžný caller DAO+build.

**Volající a návaznosti:** visibleDoses pipeline.

**Čas a souběh:** Dnešní půlnoc se neukáže; nezaručuje kalendářní zónu vstupního row.

<a id="symbol-e8b52858a928c0ce"></a>

## _InsulinTypeSection.build.@fold:1

`SYMBOL-e8b52858a928c0ce` · callback · zdrojové řádky 1258–1258

```dart
(sum, d)
```

Stabilní role: `insulin-statistics.dose.sum-visible-units`.

**Účel:** Sečte skutečně viditelné amounts typu.

**Vstupy:** double sum, InsulinDoseRow d.

**Výstup:** sum+d.amount.

**Postup:** Fold začíná 0 a akumuluje všechny visible rows.

**Vedlejší účinky:** Bez zaokrouhlení před agregací, bezwrites.

**Chyby a meze:** Nevaliduje záporné/NaN amounts nebo hlášení skutečného podání.

**Volající a návaznosti:** totalUnits visibleDoses.fold.

**Čas a souběh:** Stejný vstupní seznam jako dailyTotals, který žádný nový čas nečte.

<a id="symbol-fda25f544d6e5ae1"></a>

## _InsulinTypeSection._buildBarChart

`SYMBOL-fda25f544d6e5ae1` · method · zdrojové řádky 1324–1421

```dart
Widget _buildBarChart(
    BuildContext context,
    Map<DateTime, double> dailyTotals,
    int days,
  )
```

**Účel:** Vytvoří pevný počet sloupců a tooltipy dávkových součtů.

**Vstupy:** context, Map<DateTime, double> dailyTotals, int days; barva zwidgetu.

**Výstup:** BarChart sdays sloupci a horní škálou ceil(max(5, maxvals)×1.2).

**Postup:** startDay=lokální půlnoc−Duration(days); i0..<days→start.add(Duration(days:i)); dayKeyze složek; chybějícíden 0; šířka 24 pro <=7, 6 pro <=30, jinak 2; maxY sledován i ve smyčce.

**Vedlejší účinky:** Jen chartdata; nemění mapu a neukládá preference.

**Chyby a meze:** Calendar iteration používá 24h Duration, proto přes DST nelze bez dalšího slíbit jedenunikátní sloupec na každý kalendářní den. Nevaliduje záporné/nonfinite hodnoty nebo days.

**Volající a návaznosti:** _InsulinTypeSection.build neprázdnámapa.

**Čas a souběh:** Bere vlastní DateTime.now odděleně od parentbuild; dolní labelsjen<=7; tooltipfixed1 pouze nenulovétoY.

<a id="symbol-10986d93fb77e0e3"></a>

## _InsulinTypeSection._buildBarChart.@fold:1

`SYMBOL-10986d93fb77e0e3` · callback · zdrojové řádky 1336–1336

```dart
(m, v)
```

Stabilní role: `insulin-statistics.dose.chart-maximum`.

**Účel:** Najde horní skutečný součet před minimální škálou.

**Vstupy:** m, v doubles z dailyTotals.values.

**Výstup:** v>m?v:m.

**Postup:** Seed0, potom následuje minimum 5 a headroom ×1.2.

**Vedlejší účinky:** Žádná map mutation.

**Chyby a meze:** Negativní hodnoty nemohou zvětšit seed 0; nonfinite bez validace.

**Volající a návaznosti:** Chart dailyTotals.values.fold.

**Čas a souběh:** Nezaručuje, že maximum z mapy se v Duration iteraci vůbec ukáže jako sloupec.

<a id="symbol-027f498fcb560f52"></a>

## _InsulinTypeSection._buildBarChart.@getTitlesWidget:1

`SYMBOL-027f498fcb560f52` · callback · zdrojové řádky 1378–1386

```dart
(value, meta)
```

Stabilní role: `insulin-statistics.dose.chart-x-date`.

**Účel:** Zobrazí denní tick týdenního sloupcového grafu.

**Vstupy:** double value, meta; days, startDay, context.

**Výstup:** Shrink mimo index, jinak Text day.month.

**Postup:** i=value.toInt; day=startDay.add(Duration(days:i)); bezroku.

**Vedlejší účinky:** JenText.

**Chyby a meze:** Parent showTitles jen days<=7; Duration může přes DST opakovat/přeskočit kalendářní den.

**Volající a návaznosti:** BarChart bottom titles.

**Čas a souběh:** Používá stejný startDay jako smyčka, pak již nečte now.

<a id="symbol-ff1828839b5c1b94"></a>

## _InsulinTypeSection._buildBarChart.@getTitlesWidget:2

`SYMBOL-ff1828839b5c1b94` · callback · zdrojové řádky 1394–1399

```dart
(value, meta)
```

Stabilní role: `insulin-statistics.dose.chart-y-units`.

**Účel:** Formátuje tick jednotek dávkového grafu.

**Vstupy:** double value, ignorované meta, context.

**Výstup:** Text value.toInt().toString.

**Postup:** Usekne desetinyticku, theme.labelSmall.

**Vedlejší účinky:** BezI/O.

**Chyby a meze:** Nezaokrouhluje amounts dávek; jednotka U jen v okolním stat/tooltip.

**Volající a návaznosti:** BarChart left titles, interval 10 pokud maxY>20, jinak 5.

**Čas a souběh:** Render osy beze změny dat.

<a id="symbol-ea112de229173968"></a>

## _InsulinTypeSection._buildBarChart.@getTooltipItem:1

`SYMBOL-ea112de229173968` · callback · zdrojové řádky 1406–1416

```dart
(group, groupIndex, rod, rodIndex)
```

Stabilní role: `insulin-statistics.dose.chart-tooltip`.

**Účel:** Ukáže hodnotu nenulového sloupce v U.

**Vstupy:** group, groupIndex, rod, rodIndex; barva.

**Výstup:** Nullkdyžrod.toY==0, jinak BarTooltipItem fixed1U.

**Postup:** Rovnost 0 skrývá tooltip; záporná nenula byTextdostala.

**Vedlejší účinky:** Pouze tooltip, neotevírá denní záznamy nebo edit dávky.

**Chyby a meze:** Bez validace jiných hodnot, neobsahuje datum.

**Volající a návaznosti:** BarTouchTooltipData pro dosechart.

**Čas a souběh:** Zobrazuje aktuální rod staticky, pouze touch trigger.

<a id="symbol-fc5ed8b9329c43f3"></a>

## _StatChip

`SYMBOL-fc5ed8b9329c43f3` · class · zdrojové řádky 1424–1451

```dart
class _StatChip extends StatelessWidget
```

**Účel:** Dvouřádková textová dlaždice hodnoty v inzulínové sekci.

**Vstupy:** required label String a value String již formátované callerem.

**Výstup:** Widget typu _StatChip.

**Postup:** Column label + zvýrazněná value.

**Vedlejší účinky:** Žádný výpočet nebo nové čtení; jen theme a text.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _StatChip.build.

**Volající a návaznosti:** _InsulinTypeSection.build pro průměr a součet.

**Čas a souběh:** Zobrazuje předaný snapshot, bez vlastního timeru nebo refresh.

<a id="symbol-af83c3e30e6c6079"></a>

## _StatChip.new

`SYMBOL-af83c3e30e6c6079` · constructor · zdrojové řádky 1425–1425

```dart
const _StatChip({required this.label, required this.value})
```

**Účel:** Sestaví _StatChip s konkrétními předanými fields.

**Vstupy:** required label String a value String již formátované callerem.

**Výstup:** _StatChip instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Column label + zvýrazněná value.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Žádný výpočet nebo nové čtení; jen theme a text.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: _InsulinTypeSection.build pro průměr a součet.

**Čas a souběh:** Zobrazuje předaný snapshot, bez vlastního timeru nebo refresh.

<a id="symbol-e121287492796884"></a>

## _StatChip.build

`SYMBOL-e121287492796884` · method · zdrojové řádky 1430–1450

```dart
Widget build(BuildContext context)
```

**Účel:** Formátuje vzhled již předaného label/value.

**Vstupy:** context, label, value strings.

**Výstup:** Column setheme bodySmall a tučným bodyMedium.

**Postup:** Labelalpha0.6, value fontWeight bold; samotný text nezmění.

**Vedlejší účinky:** Bez výpočtu průměru/zaokrouhlení, I/O nebo navigace.

**Chyby a meze:** Formát a jednotky důvěřují callerovi, nevaliduje číslo.

**Volající a návaznosti:** _InsulinTypeSection.build dvakrát.

**Čas a souběh:** Vykreslení snapshotu při rebuild, žádný timer.

<a id="symbol-9f663d23ec7f1685"></a>

## ISFCard

`SYMBOL-9f663d23ec7f1685` · class · zdrojové řádky 1479–1570

```dart
class ISFCard extends StatelessWidget
```

**Účel:** Čtyřřádkový přehled serverových odhadů podle pevného bloku dne.

**Vstupy:** Volitelný key; required List<Map<String, dynamic>> estimates.

**Výstup:** Widget typu ISFCard.

**Postup:** Ráno/odpoledne/večer/noc s první shodou a lokalizovaným disclaimerem.

**Vedlejší účinky:** Nelze z její konstrukce odvodit změnu osobního ISF nebo dávkování.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v ISFCard.build.

**Volající a návaznosti:** State.build při neprázdném seznamu; veřejná také kvůli existujícím testům.

**Čas a souběh:** Pořadí fixní _blocks; duplicitní serverový blok vybírá firstWhere, ne nejnovější čas.

<a id="symbol-e003ff2f1724fb04"></a>

## ISFCard.new

`SYMBOL-e003ff2f1724fb04` · constructor · zdrojové řádky 1482–1482

```dart
const ISFCard({super.key, required this.estimates})
```

**Účel:** Sestaví ISFCard s konkrétními předanými fields.

**Vstupy:** Volitelný key; required List<Map<String, dynamic>> estimates.

**Výstup:** ISFCard instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Ráno/odpoledne/večer/noc s první shodou a lokalizovaným disclaimerem.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Nelze z její konstrukce odvodit změnu osobního ISF nebo dávkování.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build při neprázdném seznamu; veřejná také kvůli existujícím testům.

**Čas a souběh:** Pořadí fixní _blocks; duplicitní serverový blok vybírá firstWhere, ne nejnovější čas.

<a id="symbol-27c67f8137865be9"></a>

## ISFCard.build

`SYMBOL-27c67f8137865be9` · method · zdrojové řádky 1487–1526

```dart
Widget build(BuildContext context)
```

**Účel:** Sestavíčtyři bloky a vezme první serverový odhad pro každý.

**Vstupy:** context, l10n, estimates seznam dynamic map.

**Výstup:** AppCard subtitle, čtyři řádky, _row a disclaimer.

**Postup:** _blocks rano/odpoledne/vecer/noc.map; firstWhere time_block==blok, orElse{}; prázdno → null isf/conf; jinak isf_value as num?→double, confidence as String?.

**Vedlejší účinky:** Pouze render, nepřepisuje skutečný UserSettings ISF.

**Chyby a meze:** Typové casty mohou hodit při nečíselnémisf/neStringconf; bez catch ve widgetu. Neznámé bloky se vůbecnemapují, duplicity berou první.

**Volající a návaznosti:** State.build při estimates neprázdný.

**Čas a souběh:** Neodvozuje odhad z aktuálního času; bloky zobrazí všechny, bez lastupdated/freshness kontroly.

<a id="symbol-3eabc23839f675bc"></a>

## ISFCard.build.@map:1

`SYMBOL-3eabc23839f675bc` · callback · zdrojové řádky 1503–1514

```dart
(blok)
```

Stabilní role: `insulin-statistics.isf.block-row`.

**Účel:** Sestaví řádek pro jeden pevný blok dne.

**Vstupy:** String blok z _blocks, estimates, l10n, context.

**Výstup:** Widget _row se shodnýmdata nebo popisem nedostatku.

**Postup:** Lokalizuje popisek, firstWhere shoda bloku, {}fallback; isf num?/conf String? casty.

**Vedlejší účinky:** Jen render bez settings write.

**Chyby a meze:** Nesprávný typ isf/confhodív build; neznámé serverové bloky se ignorují.

**Volající a návaznosti:** ISFCard._blocks.map.

**Čas a souběh:** Pořadírano/odpoledne/vecer/noc, první duplicita vyhrává.

<a id="symbol-fed514c60e7512e4"></a>

## ISFCard.build.@map:1.@firstWhere:1

`SYMBOL-fed514c60e7512e4` · callback · zdrojové řádky 1506–1506

```dart
(est)
```

Stabilní role: `insulin-statistics.isf.match-time-block`.

**Účel:** Najde záznam pro přesný klíč time_block.

**Vstupy:** Map est, zachycenýblok.

**Výstup:** bool est[time_block]==blok.

**Postup:** Přesná rovnost serverového klíče, nelokalizovaného názvu.

**Vedlejší účinky:** Bezmutation.

**Chyby a meze:** Nehlídádatum/početvzorků/důvěryhodnost; firstWhere vrátí první shodu.

**Volající a návaznosti:** Blokový row builder.

**Čas a souběh:** Průchod v response pořadí, bezsortu.

<a id="symbol-af8408a661b72adc"></a>

## ISFCard.build.@map:1.@orElse:1

`SYMBOL-af8408a661b72adc` · callback · zdrojové řádky 1507–1507

```dart
()
```

Stabilní role: `insulin-statistics.isf.missing-block-map`.

**Účel:** Dodá sentinel chybějícího ISF bloku.

**Vstupy:** Žádnýparametr.

**Výstup:** Nová prázdná <String, dynamic>map.

**Postup:** firstWhere bez shody zavolá closure, parent isEmpty vybere isf/conf null.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** NevytváříISF0; dostane vlastní lokalizovaný text NotEnoughData.

**Volající a návaznosti:** firstWhere.orElse vISFCard.

**Čas a souběh:** Synchronní fallback jednoho bloku, neníretry.

<a id="symbol-7c57f291f80d7041"></a>

## ISFCard._row

`SYMBOL-7c57f291f80d7041` · method · zdrojové řádky 1528–1569

```dart
Widget _row(
    BuildContext ctx,
    AppLocalizations l10n,
    String label,
    double? isf,
    String? conf,
  )
```

**Účel:** Přeloží jednu hodnotu ISF a confidence na řádek.

**Vstupy:** ctx, l10n, label, double? isf, String? conf.

**Výstup:** Label, ISFfixed2mmol/L/U nebo lokalizované notEnoughData; confidence textjen conf!=null.

**Postup:** confhigh→gluIn, medium→gluHigh, low→gluLow, jinaktext3; label přes starý isfSpolehlivostPopisek.

**Vedlejší účinky:** Bez změny dávky/ISF a bez dotazu.

**Chyby a meze:** Nenull neznámá conf vytvoří prázdný Text, nikoli skrytí podmínkou. Nefinite/nevalidní ISF zde nekontroluje.

**Volající a návaznosti:** ISFCard.buildčtyřikrát.

**Čas a souběh:** Confidence barva je serverový štítek, ne nověověřená přesnost nebo aktuálnost modelu.

<a id="symbol-ba1bd90aa9242231"></a>

## _MealDoseStatsCard

`SYMBOL-ba1bd90aa9242231` · class · zdrojové řádky 1574–1703

```dart
class _MealDoseStatsCard extends StatelessWidget
```

**Účel:** Tabulka serverových souhrnů dávek podle kategorie jídla.

**Vstupy:** required MealDoseStats stats.

**Výstup:** Widget typu _MealDoseStatsCard.

**Postup:** Kategorie, počet, průměr, min/max a serverové celkové footer hodnoty.

**Vedlejší účinky:** Neprovádí párování jídlo–dávka ani přepočet statistik z DB.

**Chyby a meze:** Konstrukce sama neověřuje rozsah/úplnost dodaných dat; konkrétní render hranice jsou v _MealDoseStatsCard.build.

**Volající a návaznosti:** State.build při nenull stats a neprázdných categories.

**Čas a souběh:** Pořadí kategorií zachovává z response; periodDays je ze serveru, ne znovu odvozené z _range.

<a id="symbol-c51eb91504c574b5"></a>

## _MealDoseStatsCard.new

`SYMBOL-c51eb91504c574b5` · constructor · zdrojové řádky 1576–1576

```dart
const _MealDoseStatsCard({required this.stats})
```

**Účel:** Sestaví _MealDoseStatsCard s konkrétními předanými fields.

**Vstupy:** required MealDoseStats stats.

**Výstup:** _MealDoseStatsCard instance; const konstruktor v aktuálním zdroji.

**Postup:** Přiřadí deklarované parametry beze čtení zdrojů; následný render: Kategorie, počet, průměr, min/max a serverové celkové footer hodnoty.

**Vedlejší účinky:** Konstruktor nemá vlastní DB, HTTP nebo navigační volání. Neprovádí párování jídlo–dávka ani přepočet statistik z DB.

**Chyby a meze:** Chybějící required argument je statický kontrakt; tělo nepřidává runtime kontrolu hodnot.

**Volající a návaznosti:** Volání: State.build při nenull stats a neprázdných categories.

**Čas a souběh:** Pořadí kategorií zachovává z response; periodDays je ze serveru, ne znovu odvozené z _range.

<a id="symbol-b7c6d7028b115bab"></a>

## _MealDoseStatsCard.build

`SYMBOL-b7c6d7028b115bab` · method · zdrojové řádky 1578–1654

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí kategorie a footer serverového dávkového souhrnu.

**Vstupy:** context a stats.

**Výstup:** AppCard se čtyřmi sloupci, Kategorie/Počet/Průměr/MinMax, footer počet jídel/periodDays/totalU.

**Postup:** categories.map→_rowFor v response pořadí; totalInsulinU fixed1, počet a periodDays doslova.

**Vedlejší účinky:** Nevypočítává vlastní průměr ani matching dávky.

**Chyby a meze:** Nekontroluje součet kategorií protifooteru, serverové periodDays proti selectoru nebo empty interně. Parent prázdné kategorie vůbec nevykreslí.

**Volající a návaznosti:** State.build když stats je nenull a categories neprázdný.

**Čas a souběh:** Je jedna HTTP odpověď; serverová mean individual dose versus distinct meal count má staré CALC, nikoli nové mobilní pravidlo.

<a id="symbol-5e6a28a8e89be70e"></a>

## _MealDoseStatsCard.build.@map:1

`SYMBOL-5e6a28a8e89be70e` · callback · zdrojové řádky 1631–1631

```dart
(c)
```

Stabilní role: `insulin-statistics.meal-dose.category-row`.

**Účel:** Předá konkrétní category souhrn do jeho řádku.

**Vstupy:** MealDoseCategoryStat c, context.

**Výstup:** Widget _rowFor(context, c).

**Postup:** Přímé delegování beze změny souhrnu.

**Vedlejší účinky:** Žádnýmatching, HTTP nebo dose write.

**Chyby a meze:** Nevyřazuje prázdnou názvovou kategorii nebo count 0.

**Volající a návaznosti:** stats.categories.map.

**Čas a souběh:** Zachová pořadí response, neseřazuje průměrem ani abecedou.

<a id="symbol-f481ae296fab3b79"></a>

## _MealDoseStatsCard._rowFor

`SYMBOL-f481ae296fab3b79` · method · zdrojové řádky 1656–1702

```dart
Widget _rowFor(BuildContext context, MealDoseCategoryStat c)
```

**Účel:** Formátuje jeden category souhrn.

**Vstupy:** context, MealDoseCategoryStat c.

**Výstup:** Row:category ellipsis, mealCount×, avgDose fixed1 U, min/max fixed1 bez opakovaného U.

**Postup:** Pevnéšířky44/60/74 a categoryflex3; neurčuje barvu podle dávky.

**Vedlejší účinky:** Žádný dosewrite nebo výpočet z jednotlivých dávek.

**Chyby a meze:** Nevaliduje avg v min/max nebo count; nepoužitý c.totalInsulin se tu neukáže.

**Volající a návaznosti:** _MealDoseStatsCard.build.map.

**Čas a souběh:** Pořadí sloupců pevné; řádky neřadí ani časově nefiltruje.
