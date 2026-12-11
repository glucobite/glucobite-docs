# Reference stránky Zdraví & Aktivita

[Reference](../README.md) · [Načítání a grafy](../../technika/garmin-prehled.md) · [Návod](../../uzivatel/prehled-zdravi.md)

Celý modul má 70 karet. 63 kontrol provedlo původní řídicí metody, pomocníky a početní prefixy grafů s explicitními nosiči okolí. Widgetové stromy a vlastní vykreslování jsou doloženy staticky. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart`

<a id="symbol-602e1a1572d93644"></a>
### `GarminLiveIssue`

**ID:** `SYMBOL-602e1a1572d93644` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:27`

```dart
enum GarminLiveIssue
```

Příčina, proč poslední Garmin karta nemá údaj: neverSent nebo fetchFailed.

**Vstupy, výsledek, účinky a meze:** HTTP 404 má význam dosud žádného vzorku; ostatní chyby nedokládají stav hodinek. Enum nemá variantu pro null úspěšné tělo.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-d3bc3ab0a68d0a2c"></a>
### `classifyGarminLiveError`

**ID:** `SYMBOL-d3bc3ab0a68d0a2c` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:75`

```dart
GarminLiveIssue classifyGarminLiveError(Object error)
```

Rozliší DioException se statusem 404 od všech ostatních chyb.

**Vstupy, výsledek, účinky a meze:** 404 vrací neverSent; jiná HTTP chyba, chybějící Response i ne-Dio výjimka vrací fetchFailed. Nemění připojení.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-17a1329f2d388943"></a>
### `garminLiveIssueLabel`

**ID:** `SYMBOL-17a1329f2d388943` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:83`

```dart
String garminLiveIssueLabel(GarminLiveIssue? issue)
```

Připraví českou poznámku pod nedostupnou hodnotou.

**Vstupy, výsledek, účinky a meze:** Jen fetchFailed dostane text o neúspěšném načtení; neverSent i null dostávají výzvu spustit widget. Null proto není důkazem příčiny výpadku.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-d9a87c240464acd0"></a>
### `GarminDashboardPage`

**ID:** `SYMBOL-d9a87c240464acd0` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:94`

```dart
class GarminDashboardPage
```

Stránka Zdraví & Aktivita spojuje denní souhrn, živý Garmin, historii Garminu a místní tep.

**Vstupy, výsledek, účinky a meze:** Registrovaná route/garmin-dashboard je dostupná přes hub zdraví. Nepočítá dávku ani CGM alarm; HealthConnect chybějící sám stránku nezamyká.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-afa04324f0446674"></a>
### `GarminDashboardPage.new`

**ID:** `SYMBOL-afa04324f0446674` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:95`

```dart
const GarminDashboardPage({super.key})
```

Vytvoří konfiguraci stránky s volitelným Flutter key.

**Vstupy, výsledek, účinky a meze:** Žádný rozsah grafů nebo účet se konstruktoru nepředává, vlastní stav začíná se 24hodinovou historií.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-d3ada3b891c12262"></a>
### `GarminDashboardPage.createState`

**ID:** `SYMBOL-d3ada3b891c12262` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:97`

```dart
State<GarminDashboardPage> createState()
```

Vytvoří soukromý stav stránky.

**Vstupy, výsledek, účinky a meze:** Pole stavu ihned získává HC službu z GetIt; registrace této závislosti musí existovat.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-94627a4e6470877d"></a>
### `_GarminDashboardPageState`

**ID:** `SYMBOL-94627a4e6470877d` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:101`

```dart
class _GarminDashboardPageState
```

Vlastní HC dostupnost/oprávnění/data, poslední Garmin, historii, vybraný rozsah a příznaky načítání.

**Vstupy, výsledek, účinky a meze:** Denní část ovládá přes GlobalKey, data sdíleného klienta nevlastní. Žádný čítač pořadí historie nebo zrušení async operací zde není.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-d23f7eb3dc910a42"></a>
### `_GarminDashboardPageState._intents`

**ID:** `SYMBOL-d23f7eb3dc910a42` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:124`

```dart
WearableIntentCache get _intents
```

Vrací singleton cache uživatelských záměrů.

**Vstupy, výsledek, účinky a meze:** Build čte dont_use/pause pro jednotlivé Garmin/HC části. Listener zajišťuje překreslení, nikoli automatické nové dotazy.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-84486228cb3a347f"></a>
### `_GarminDashboardPageState.initState`

**ID:** `SYMBOL-84486228cb3a347f` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:130`

```dart
void initState()
```

Připojí listener záměrů a spustí _init bez čekání.

**Vstupy, výsledek, účinky a meze:** Inicializace může pokračovat souběžně s životním cyklem. Zachycení chyb a odstranění úvodního kolečka zajišťuje _init.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-8e3726cbe6949a6a"></a>
### `_GarminDashboardPageState.dispose`

**ID:** `SYMBOL-8e3726cbe6949a6a` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:137`

```dart
void dispose()
```

Odpojí listener a zavolá základní dispose.

**Vstupy, výsledek, účinky a meze:** Sítě, synchronizace, cache a běžící historie tím nejsou zrušeny; pozdější některé zápisy chrání mounted.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-e7dec201f1d92af7"></a>
### `_GarminDashboardPageState._onIntentsChanged`

**ID:** `SYMBOL-e7dec201f1d92af7` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:143`

```dart
void _onIntentsChanged()
```

U připojené stránky vyvolá překreslení po změně záměru.

**Vstupy, výsledek, účinky a meze:** Po odstranění stránky nic neprovede. Data z přístroje znovu nenačítá.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-3484bf7bd763f014"></a>
### `_GarminDashboardPageState._onIntentsChanged.@setState:1`

**ID:** `SYMBOL-3484bf7bd763f014` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:144`

```dart
()
```

Prázdným setState požádá o nový build.

**Vstupy, výsledek, účinky a meze:** Build znovu přečte záměry; callback nemění pole ani synchronizaci.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-1c817808b7a8bfd5"></a>
### `_GarminDashboardPageState._init`

**ID:** `SYMBOL-1c817808b7a8bfd5` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:147`

```dart
Future<void> _init()
```

Zapne úvodní načítání, vyčká _loadAll a v finally vypne kolečko u stále připojené stránky.

**Vstupy, výsledek, účinky a meze:** Chybu loguje do debugPrint a nepropaguje. Pokud selže časný HC krok, pozdější Garmin kroky v tomto průchodu neproběhnou; samostatnou společnou chybovou kartu _init nevytváří.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-3feb72421b058d42"></a>
### `_GarminDashboardPageState._init.@setState:1`

**ID:** `SYMBOL-3feb72421b058d42` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:150`

```dart
()
```

Před inicializací nastaví loading=true.

**Vstupy, výsledek, účinky a meze:** Start nemá vlastní kontrolu mounted; standardně jej vyvolává initState.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-9bf37b8a340837ea"></a>
### `_GarminDashboardPageState._init.@setState:2`

**ID:** `SYMBOL-9bf37b8a340837ea` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:156`

```dart
()
```

Ve finally odstraní úvodní loading.

**Vstupy, výsledek, účinky a meze:** Volá se po úspěchu i chybě jen při mounted; zbytek polí může zůstat částečně načtený.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-344529c1ab10c7ef"></a>
### `_GarminDashboardPageState._loadAll`

**ID:** `SYMBOL-344529c1ab10c7ef` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:160`

```dart
Future<void> _loadAll()
```

Postupně obnoví záměry, zjistí HC dostupnost/oprávnění, zkusí cache a čerstvá data, potom načte poslední Garmin a spustí historii.

**Vstupy, výsledek, účinky a meze:** Při nenulovém výsledku větve fetchTodayData spouští denní i tepovou synchronizaci bez čekání. První úspěšné getCachedData upload nespustí; fetchTodayData samo ale může vrátit náhradní cache, takže tato větev nemusí posílat nová data. Neznámá či částečná oprávnění dovolují čtení. Při nedostupném HC zůstává původní unknown a čtení se přesto může zkusit. Po HC kontroluje mounted; nenull Garmin v DashboardBloc má přednost před GET latest. Samostatná chyba latest se klasifikuje, historii neblokuje.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-1d6148020a8d157a"></a>
### `_GarminDashboardPageState._fetchGarminHistory`

**ID:** `SYMBOL-1d6148020a8d157a` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:207`

```dart
Future<void> _fetchGarminHistory({int hours = 24})
```

Přečte GET/garmin-ciq/history s hours, převede všechny body a nahradí historii u mounted stránky.

**Vstupy, výsledek, účinky a meze:** Default 24; null tělo je prázdný úspěch. Chyba sítě nebo jediného parseru ponechá starý seznam a nastaví historyFailed. Bez pořadového tokenu může pozdější starý dotaz přepsat novější rozsah.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-59c22143ada05ecc"></a>
### `_GarminDashboardPageState._fetchGarminHistory.@map:1`

**ID:** `SYMBOL-59c22143ada05ecc` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:213`

```dart
(j)
```

Převede každý prvek odpovědi na Map<String,dynamic> a GarminCIQReading.

**Vstupy, výsledek, účinky a meze:** Chybná mapa, datum nebo integer zastaví mapování celé odpovědi; body nefiltruje ani netřídí.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-7bf11b3ff703a087"></a>
### `_GarminDashboardPageState._fetchGarminHistory.@setState:1`

**ID:** `SYMBOL-7bf11b3ff703a087` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:216`

```dart
()
```

Nahradí seznam úspěšně parsovanými body a vymaže historyFailed.

**Vstupy, výsledek, účinky a meze:** Přijme i prázdný seznam a nekontroluje, zda hours stále odpovídá aktuálnímu přepínači.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-a21bf5363a796415"></a>
### `_GarminDashboardPageState._fetchGarminHistory.@setState:2`

**ID:** `SYMBOL-a21bf5363a796415` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:224`

```dart
()
```

Po chybě označí historyFailed=true.

**Vstupy, výsledek, účinky a meze:** Dosavadní body zachová; renderer je může dál zobrazovat bez textu chyby, pokud seznam není prázdný.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-f768ebf637cf6062"></a>
### `_GarminDashboardPageState._refresh`

**ID:** `SYMBOL-f768ebf637cf6062` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:228`

```dart
Future<void> _refresh()
```

Obnoví HC podle uloženého stavu oprávnění, vyčká jeho denní sync, spustí historii a vyčká nucené načtení denní sekce.

**Vstupy, výsledek, účinky a meze:** Novou kontrolu dostupnosti/oprávnění ani přímý GET latest neprovádí. Nenulové fetchTodayData může být také cache fallback. Bool denního uploadu nevyhodnocuje; běžná chyba POST zachycená ve službě dává false a další kroky pokračují. Tepový sync a historie běží bez čekání. Propagovaná výjimka před denní sekcí může tento krok přeskočit; catch jen loguje, finally při mounted vypne refreshing.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-d39aaefc18c7a6a6"></a>
### `_GarminDashboardPageState._refresh.@setState:1`

**ID:** `SYMBOL-d39aaefc18c7a6a6` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:229`

```dart
()
```

Při startu přepne spodní ovládání na stav obnovy.

**Vstupy, výsledek, účinky a meze:** Nehlídá už běžící obnovu; samotná metoda nemá zámek proti souběhu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-03eb81efa72f1b32"></a>
### `_GarminDashboardPageState._refresh.@setState:2`

**ID:** `SYMBOL-03eb81efa72f1b32` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:252`

```dart
()
```

Ve finally vypne refreshing u připojené stránky.

**Vstupy, výsledek, účinky a meze:** Neříká, že všechny části uspěly nebo že skončily nečekané úlohy na pozadí.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-a6633e8b49aac0e9"></a>
### `_GarminDashboardPageState._periodChip`

**ID:** `SYMBOL-a6633e8b49aac0e9` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:256`

```dart
Widget _periodChip(String label, int hours)
```

Vykreslí přepínač historie s barvou vybrané hodnoty.

**Vstupy, výsledek, účinky a meze:** Hours používá rodič jako 24 nebo 168; kliknutí není deaktivováno po dobu dotazu. Vybraný okraj bere akcent tématu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-3fbd6f0001ac3f34"></a>
### `_GarminDashboardPageState._periodChip.@onTap:1`

**ID:** `SYMBOL-3fbd6f0001ac3f34` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:257`

```dart
()
```

Ihned uloží nové hours a spustí načtení historie pro tento rozsah.

**Vstupy, výsledek, účinky a meze:** Nepočká na odpověď, nemaže staré body a nemění čtrnáctidenní sekci ani 24hodinový HC graf.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-251d1ebbbc2d0f40"></a>
### `_GarminDashboardPageState._periodChip.@onTap:1.@setState:1`

**ID:** `SYMBOL-251d1ebbbc2d0f40` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:258`

```dart
()
```

Přepíše historyHours na hours kliknutého přepínače.

**Vstupy, výsledek, účinky a meze:** Titulek a filtr grafu se změní dříve, než dorazí nová odpověď.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-c45d6ed751e9a800"></a>
### `_GarminDashboardPageState._buildGarminCIQCard`

**ID:** `SYMBOL-c45d6ed751e9a800` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:285`

```dart
Widget _buildGarminCIQCard(GarminCIQData? ciq, ThemeData theme)
```

Vykreslí poslední Body Battery/stres, jejich stáří a důvod nedostupnosti s respektem k pause.

**Vstupy, výsledek, účinky a meze:** Bez obou hodnot ukáže Nedostupné. Pause nahradí výzvy/časy textem hlídání pozastaveno a potlačí stale rámeček, ale barvy samotných hodnot zůstávají. Hlavička stáří používá timestamp, jednotlivé časy jen při 5min zpoždění. Dont_use řeší nadřazený build, tato metoda jej sama nekontroluje.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-725b2ed3c9b0521b"></a>
### `_GarminDashboardPageState.build`

**ID:** `SYMBOL-725b2ed3c9b0521b` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:423`

```dart
Widget build(BuildContext context)
```

Vytvoří Scaffold s tažením pro obnovu a vloží úvodní kolečko nebo obsah.

**Vstupy, výsledek, účinky a meze:** Pokud je dostupný DashboardBloc, obalí jej listenerem změn GarminCIQ; nenalezený Bloc pouze potlačí. Zdrojová kontrola neprokazuje fungování Flutter stromu nebo skutečnou navigaci.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-5bdf2fe7d60e93cb"></a>
### `_GarminDashboardPageState.build.@listenWhen:1`

**ID:** `SYMBOL-5bdf2fe7d60e93cb` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:449`

```dart
(prev, curr)
```

Porovná garminCIQ předchozího a nového Bloc stavu.

**Vstupy, výsledek, účinky a meze:** Reaguje na nerovnost objektů; nekontroluje hodnoty nebo čas jejich dat.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-d23b90714efa5da2"></a>
### `_GarminDashboardPageState.build.@listener:1`

**ID:** `SYMBOL-d23b90714efa5da2` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:450`

```dart
(_, state)
```

Při nenull nové GarminCIQ a mounted stránce předá hodnotu do lokálního stavu.

**Vstupy, výsledek, účinky a meze:** Null událost lokální starou hodnotu nemaže. Nepřenačítá historii ani denní souhrn.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-18ce4a8c27a651be"></a>
### `_GarminDashboardPageState.build.@listener:1.@setState:1`

**ID:** `SYMBOL-18ce4a8c27a651be` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:452`

```dart
()
```

Přepíše místní garminCIQ objektem přijatým z Bloc.

**Vstupy, výsledek, účinky a meze:** Nemění historyFailed ani liveIssue; vykreslené hodnoty však používají tuto novou instanci.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-f5d0473bff3a35d9"></a>
### `_GarminDashboardPageState._buildHealthConnectNotice`

**ID:** `SYMBOL-f5d0473bff3a35d9` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:464`

```dart
Widget _buildHealthConnectNotice(
      ThemeData theme, HealthConnectNotice notice,)
```

Převede stav HC a záměr na informaci, tichou poznámku nebo kartu nastavení.

**Vstupy, výsledek, účinky a meze:** None a dont_use nic nevykreslí. Pause ukáže tichý text bez akce; unknown text bez výzvy. Partial vypíše chybějící skupiny a Doplnit; noPermission/notInstalled mají kartu Nastavit. Slovo none se vyhodnotí ještě před pause.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-e3cd0c159f2594d2"></a>
### `_GarminDashboardPageState._buildHealthConnectNotice.@onPressed:1`

**ID:** `SYMBOL-e3cd0c159f2594d2` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:526`

```dart
()
```

Z částečného oprávnění otevře /garmin-setup.

**Vstupy, výsledek, účinky a meze:** Tlačítko Doplnit zde samo nevyvolá systémový dialog; předává navigaci.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-78b64faab39f341c"></a>
### `_GarminDashboardPageState._buildHealthConnectNotice.@onPressed:2`

**ID:** `SYMBOL-78b64faab39f341c` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:564`

```dart
()
```

Z karty nedostupného/neoprávněného HC otevře /garmin-setup.

**Vstupy, výsledek, účinky a meze:** Po návratu nemá callback vlastní znovunačtení oprávnění; další průchod musí posoudit životní cyklus stránky.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-10edc66242ec9681"></a>
### `_GarminDashboardPageState._buildDashboard`

**ID:** `SYMBOL-10edc66242ec9681` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:575`

```dart
Widget _buildDashboard(ThemeData theme)
```

Skládá denní sekci, prioritu, Garmin kartu, místní tep, historii, upozornění více zdrojů a HC stav.

**Vstupy, výsledek, účinky a meze:** Dont_use Garmin skrývá jeho kartu/grafy, pause skrývá chybu historie. HR graf vyžaduje původně více než 2 body. História chyba se ukáže jen bez starého seznamu. HC řada a varování více přispěvatelů nemají v této metodě filtr dont_use. Obnovovací ikonu při refreshing nahradí kolečko.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-58189ec0482af06e"></a>
### `_GarminDashboardPageState._buildDashboard.@onPressed:1`

**ID:** `SYMBOL-58189ec0482af06e` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:602`

```dart
()
```

Otevře nastavení priority denních zdrojů.

**Vstupy, výsledek, účinky a meze:** Používá /wearable-source-priority, nemění preferenci přímo ani nepřepíná zdroj živé karty.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-3475dd8cbd92f339"></a>
### `_bbColor`

**ID:** `SYMBOL-3475dd8cbd92f339` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:695`

```dart
Color _bbColor(int? bb)
```

Vybere barvu Body Battery: zelená od 75, žlutá od 50, oranžová od 25, níže červená.

**Vstupy, výsledek, účinky a meze:** Null je šedá; hodnoty mimo 0–100 neodmítá. Pravidlo je vizuální klasifikace aplikace.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-1b423693eb30d213"></a>
### `_stressColor`

**ID:** `SYMBOL-1b423693eb30d213` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:703`

```dart
Color _stressColor(int? stress)
```

Vybere barvu stresu: zelená do 25, žlutá do 50, oranžová do 75, výše červená.

**Vstupy, výsledek, účinky a meze:** Hranice jsou včetně, null šedá. Nemá klinickou validaci, záporné a nad 100 přijme.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-f2e17a183fdf7a20"></a>
### `_HRTimelineCard`

**ID:** `SYMBOL-f2e17a183fdf7a20` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:713`

```dart
class _HRTimelineCard
```

Karta místní časové řady tepu za posledních 24 hodin.

**Vstupy, výsledek, účinky a meze:** Vstup je seznam HRDataPoint; rodič ji vkládá až při více než 2 původních bodech. Karta sama po filtraci dovolí i jediný bod.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-6a73e3cd18deb6d5"></a>
### `_HRTimelineCard.new`

**ID:** `SYMBOL-6a73e3cd18deb6d5` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:715`

```dart
const _HRTimelineCard({required this.hrPoints})
```

Uloží seznam bodů tepu beze změny.

**Vstupy, výsledek, účinky a meze:** Nevlastní sběr ani cache a neřadí body při konstrukci.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-1bec693cf5e13a7f"></a>
### `_HRTimelineCard.build`

**ID:** `SYMBOL-1bec693cf5e13a7f` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:717`

```dart
Widget build(BuildContext context)
```

Vybere body přísně novější než now−24h, vytvoří minutové souřadnice a min/max a připraví červený graf.

**Vstupy, výsledek, účinky a meze:** Prázdný vstup či prázdný filtr vrátí shrink. Chybí horní mez now, třídění a deduplikace. MinY=(min−10) ořízne 30–200, maxY=(max+10) ořízne 50–220; délka grafu 100px. Hodnoty mimo rozsah se nevalidují. Křivka je vyhlazená bez bodových značek; arithmetic prefix vykonán, Flutter/fl_chart render pouze čten.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-7ab4d22deb2a881f"></a>
### `_HRTimelineCard.build.@where:1`

**ID:** `SYMBOL-7ab4d22deb2a881f` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:725`

```dart
(p)
```

Propustí bod přísně po startTime.

**Vstupy, výsledek, účinky a meze:** Bod přesně na počátku vypadne, budoucí bod projde; neprověřuje bpm.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-36e4e1fb8aeb1996"></a>
### `_HRTimelineCard.build.@map:1`

**ID:** `SYMBOL-36e4e1fb8aeb1996` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:726`

```dart
(p)
```

Převede čas na celé minuty od začátku okna a tep na double.

**Vstupy, výsledek, účinky a meze:** Rozdíl kratší nežminuta se zkrátí na 0; pořadí i stejné x více bodů zůstávají.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-854d423a3e3da45c"></a>
### `_HRTimelineCard.build.@map:2`

**ID:** `SYMBOL-854d423a3e3da45c` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:733`

```dart
(s)
```

Vybere y všech bodů pro maximum.

**Vstupy, výsledek, účinky a meze:** Bez další filtrace; předchozí podmínka zaručuje neprázdný seznam pro reduce.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-a66b3c1cf0745ef5"></a>
### `_HRTimelineCard.build.@reduce:1`

**ID:** `SYMBOL-a66b3c1cf0745ef5` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:733`

```dart
(a, b)
```

Vrátí větší hodnotu ze dvojice při výpočtu maxima tepu.

**Vstupy, výsledek, účinky a meze:** Je to maximum dodaných filtrovaných bodů, nikoli model skutečné fyziologické špičky mezi nimi.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-e2a1ddc654fd1441"></a>
### `_HRTimelineCard.build.@map:3`

**ID:** `SYMBOL-e2a1ddc654fd1441` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:734`

```dart
(s)
```

Vybere y všech bodů pro minimum.

**Vstupy, výsledek, účinky a meze:** Používá tentýž filtrovaný seznam jako maximum.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-481a4e6b43842dd5"></a>
### `_HRTimelineCard.build.@reduce:2`

**ID:** `SYMBOL-481a4e6b43842dd5` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:734`

```dart
(a, b)
```

Vrátí menší hodnotu ze dvojice při výpočtu minima tepu.

**Vstupy, výsledek, účinky a meze:** Neváží čas ani počet bodů, netlumí odlehlé hodnoty.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-726511e8a53c20b0"></a>
### `_HRTimelineCard.build.@getDrawingHorizontalLine:1`

**ID:** `SYMBOL-726511e8a53c20b0` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:761`

```dart
(_)
```

Vytvoří jemnou horizontální linku mřížky podle tématu.

**Vstupy, výsledek, účinky a meze:** Linky jsou po 20bpm; nejde o alarmové hranice. Callback ignoruje hodnotu osy.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-95d14005614fded4"></a>
### `_HRTimelineCard.build.@getTitlesWidget:1`

**ID:** `SYMBOL-95d14005614fded4` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:773`

```dart
(val, _)
```

Vypíše celočíselný popisek osy tepu.

**Vstupy, výsledek, účinky a meze:** Styl 9px a vyhrazená šířka 28; text neobsahuje samostatnou jednotku, ta je v rozsahu nad grafem.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-7f95a4f0eee80620"></a>
### `_HRTimelineCard.build.@getTitlesWidget:2`

**ID:** `SYMBOL-7f95a4f0eee80620` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:784`

```dart
(val, _)
```

Odvozuje čas popisku ze startTime a celých minut osy.

**Vstupy, výsledek, účinky a meze:** Text ukáže pouze hodinu s :00, i když startTime nemá nulové minuty. Interval 240min; jde o orientační hodinové popisky.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-e67f1f515f936dc5"></a>
### `_BodyBatteryChart`

**ID:** `SYMBOL-e67f1f515f936dc5` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:827`

```dart
class _BodyBatteryChart
```

Graf historie Body Battery za předané hours.

**Vstupy, výsledek, účinky a meze:** Vyžaduje alespoň 2 body po filtraci; barva čáry není stejná funkce jako barva posledního čísla.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-114771565c930fbb"></a>
### `_BodyBatteryChart.new`

**ID:** `SYMBOL-114771565c930fbb` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:831`

```dart
const _BodyBatteryChart({required this.readings, required this.hours})
```

Uloží seznam historie a délku časového okna v hodinách.

**Vstupy, výsledek, účinky a meze:** Nefiltruje ani neřadí; rodič běžně předává24nebo168.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-e25e94f9a70c3f52"></a>
### `_BodyBatteryChart.build`

**ID:** `SYMBOL-e25e94f9a70c3f52` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:833`

```dart
Widget build(BuildContext context)
```

Vybere nenull Body Battery po startu okna, sestaví minutové body a zobrazuje poslední bod vstupního pořadí.

**Vstupy, výsledek, účinky a meze:** Neřadí, neslučuje, neodmítá budoucnost ani hodnoty mimo 0–100. Y osa 0–100, zelená vyhlazená čára, jemná pásma 0–25/75–100. Méně než 2 body skryje kartu. Hodnota nahoře nemusí být chronologicky nejnovější při neuspořádaném vstupu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-fb8f64eb2f5af5e1"></a>
### `_BodyBatteryChart.build.@where:1`

**ID:** `SYMBOL-fb8f64eb2f5af5e1` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:837`

```dart
(r)
```

Propustí nenull bodyBattery a čas přísně po startTime.

**Vstupy, výsledek, účinky a meze:** Nula je platná, přesná levá hranice vypadne, horní časová hranice není.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-18a822399c79bb08"></a>
### `_BodyBatteryChart.build.@map:1`

**ID:** `SYMBOL-18a822399c79bb08` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:838`

```dart
(r)
```

Vytvoří FlSpot s celými minutami od počátku a číselným skóre.

**Vstupy, výsledek, účinky a meze:** Nenull je zaručeno předchozím filtrem. Zachová původní pořadí.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-ac1054c9f88bb7b0"></a>
### `_BodyBatteryChart.build.@getDrawingHorizontalLine:1`

**ID:** `SYMBOL-ac1054c9f88bb7b0` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:879`

```dart
(val)
```

Vytvoří jemnou horizontální linku mřížky po 25 v barvě okraje tématu (`context.gb.border`).

**Vstupy, výsledek, účinky a meze:** Nejde o vyhodnocení pásma, jen o styl grafu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-5aee761d210923e2"></a>
### `_BodyBatteryChart.build.@getTitlesWidget:1`

**ID:** `SYMBOL-5aee761d210923e2` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:889`

```dart
(val, _)
```

Vypíše celočíselný popisek osy skóre.

**Vstupy, výsledek, účinky a meze:** Interval 25, malý 8px text; znak procent zde není.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-242f73b1083de8e6"></a>
### `_BodyBatteryChart.build.@getTitlesWidget:2`

**ID:** `SYMBOL-242f73b1083de8e6` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:898`

```dart
(val, _)
```

Převede minutovou osu na hodinu nebo kalendářní datum.

**Vstupy, výsledek, účinky a meze:** Pro hours<=24 text hodin s :00, jinak den.měsíc. Interval je 240 pouze při hours==24, jinak 1440; jiné než rodičem používané hodnoty mohou mít odlišnou kombinaci intervalu a formátu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-b18d486799e889be"></a>
### `_BodyBatteryChart._bbChartColor`

**ID:** `SYMBOL-b18d486799e889be` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:945`

```dart
Color _bbChartColor(int bb)
```

Vybere barvu posledního číselného Body Battery podle hranic 75/50/25.

**Vstupy, výsledek, účinky a meze:** Totožné pořadí jako _bbColor pro nenull int; výstup mění jen číslo, zelenou čáru grafu nepřebarvuje.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-986b92459ff02eb1"></a>
### `_StressChart`

**ID:** `SYMBOL-986b92459ff02eb1` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:955`

```dart
class _StressChart
```

Graf historie stresu za předané hours s prostým průměrem bodů.

**Vstupy, výsledek, účinky a meze:** Nejde o časově vážený průměr ani denní agregaci jednotného wearables endpointu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-24b61bd13f10e9b0"></a>
### `_StressChart.new`

**ID:** `SYMBOL-24b61bd13f10e9b0` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:959`

```dart
const _StressChart({required this.readings, required this.hours})
```

Uloží historii a hours beze změny.

**Vstupy, výsledek, účinky a meze:** Síť ani řazení neprovádí; rodič může dočasně předat starý seznam pod novým hours.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-8f82d6d700e9cb3e"></a>
### `_StressChart.build`

**ID:** `SYMBOL-8f82d6d700e9cb3e` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:961`

```dart
Widget build(BuildContext context)
```

Vybere nenull stres po počátku okna, vytvoří body a aritmetický průměr y.

**Vstupy, výsledek, účinky a meze:** Méně než 2body skryje kartu. Nad grafem vypíše avgStress.toInt, tedy zkrácení k nule. Y0–100, oranžová vyhlazená čára, pásma 0–25zelené,50–75oranžové,75–100červené a legenda 4stavů. Bez časových vah, sortu, deduplikace, horní časové meze nebo validace rozsahu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-fc05930ac0b900b8"></a>
### `_StressChart.build.@where:1`

**ID:** `SYMBOL-fc05930ac0b900b8` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:965`

```dart
(r)
```

Propustí nenull stres a čas přísně novější než startTime.

**Vstupy, výsledek, účinky a meze:** Nulu ani zápornou hodnotu nevyřadí; budoucí body nejsou omezené.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-f5d58bcc442633bd"></a>
### `_StressChart.build.@map:1`

**ID:** `SYMBOL-f5d58bcc442633bd` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:966`

```dart
(r)
```

Vytvoří minutový bod grafu z času a nenull stresu.

**Vstupy, výsledek, účinky a meze:** Čas se zkrátí na celé minuty, pořadí se nemění.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-fcd379d4886ba828"></a>
### `_StressChart.build.@map:2`

**ID:** `SYMBOL-fcd379d4886ba828` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:975`

```dart
(s)
```

Vybere hodnoty y pro součet stresu.

**Vstupy, výsledek, účinky a meze:** Každý bod má stejnou váhu bez ohledu na délku předchozího nebo následujícího intervalu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-b19875ce343ff016"></a>
### `_StressChart.build.@reduce:1`

**ID:** `SYMBOL-b19875ce343ff016` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:975`

```dart
(a, b)
```

Sečte hodnoty filtrovaných stresových bodů.

**Vstupy, výsledek, účinky a meze:** Výsledek se dělí jejich počtem; nejméně 2 body jsou ověřeny předem.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-58769b1d1a125ec8"></a>
### `_StressChart.build.@getDrawingHorizontalLine:1`

**ID:** `SYMBOL-58769b1d1a125ec8` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:1005`

```dart
(val)
```

Vrátí jemnou linku horizontální mřížky v barvě okraje tématu (`context.gb.border`).

**Vstupy, výsledek, účinky a meze:** Interval 25, bez závislosti na aktuální hodnotě nebo klinickém prahu.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-e59e722a44bcac06"></a>
### `_StressChart.build.@getTitlesWidget:1`

**ID:** `SYMBOL-e59e722a44bcac06` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:1015`

```dart
(val, _)
```

Vypíše celočíselnou hodnotu svislé osy skóre.

**Vstupy, výsledek, účinky a meze:** Malý 8px text, interval 25; bez znaku procent.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-09a9111d399a7e8c"></a>
### `_StressChart.build.@getTitlesWidget:2`

**ID:** `SYMBOL-09a9111d399a7e8c` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:1024`

```dart
(val, _)
```

Odvodí hodinový nebo datový popisek z počátku okna a celých minut x.

**Vstupy, výsledek, účinky a meze:** Hours<=24 používá hodinu:00, jinak den.měsíc; interval 240 jen při hours==24, jinak 1440. Žádná lokalizace data ani roku.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.

<a id="symbol-6939cabd47628b1c"></a>
### `_StressChart._legendDot`

**ID:** `SYMBOL-6939cabd47628b1c` · **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_dashboard_page.dart:1085`

```dart
Widget _legendDot(BuildContext context, Color color, String label)
```

Vykreslí barevnou tečku a předaný český popisek legendy.

**Vstupy, výsledek, účinky a meze:** Vlastní hranice nepočítá; build předává Klidný/Nízký/Střední/Vysoký a barvy. Text má 9px v barvě `context.gb.text3`, proto metoda dostává i `BuildContext`. Přístupnost čeká na render.

**Souvislosti:** [Průchod stránkou](../../technika/garmin-prehled.md) vysvětluje HC, Bloc/GET latest, historii a samostatnou denní sekci. [Modely](../../technika/garmin-hc-modely.md) vlastní parsery/čas, [denní sekce](../../technika/mobilni-denni-prehled.md) tabulku a její načítání. Lokální stav přijímá služby přes GetIt a změny záměrů přes listener; renderer předává modely grafům.
