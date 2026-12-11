# Záměry zdrojů — cache a předání kartám

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/wearable-zdroje.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Celý modul má 29 symbolů; původní cache část prošla 44 izolovanými kontrolami. [Pravidla zdrojů](../../technika/wearable-zdroje.md).

## `mobile/lib/presentation/widgets/wearable_intent_gate.dart` — celý modul

<a id="symbol-4e1c3f8c5cc2d938"></a>

### `WearableIntent`

Identita `SYMBOL-4e1c3f8c5cc2d938`.

```dart
class WearableIntent
```

Pojmenovává známé záměry use, dont_use a pause pro pohledové rozhodování.

**Účinky, chyby a čas:** Konstanty nemění CGM, bolus ani IOB.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-a38d47ec4dccca0e"></a>

### `WearableIntent.normalize`

Identita `SYMBOL-a38d47ec4dccca0e`.

```dart
/// ⭐ SJEDNOCENÝ PŘEKLAD surové hodnoty z cache na známý záměr (2026-09).
  ///
  /// Dřív se dva čtenáři téže cache lišili: `DataSourcesApiClient
  /// .readCachedIntents` neznámé hodnoty zahazoval, tenhle parser je
  /// propouštěl dál. Sjednoceno na variantu **„neznámá hodnota = `null`
  /// (nevyjádřil se)"**, protože je zároveň:
  ///   • TOLERANTNĚJŠÍ — jeden podivný záznam (novější server, ne-řetězec,
  ///     překlep) nezneplatní celou cache ani nic nevyhodí; ostatní klíče se
  ///     čtou dál,
  ///   • BEZPEČNĚJŠÍ — kartu smí schovat / umlčet JEN prokazatelně známé
  ///     `dont_use` / `pause`. Hodnota, které nerozumíme, se nikdy nesmí
  ///     stát důvodem, proč někdo přijde o kartu (`null` = kresli jako
  ///     dnes = fail-open). Stejné pravidlo má model
  ///     ([DataSourceIntent.fromWire]) — „nikdy se z toho nedomýšlí `use`",
  ///     a stejně tak ani `dont_use`.
  static String? normalize(Object? raw)
```

Přes DataSourceIntent.fromWire převede přesně známý text na wire, jinak null.

**Účinky, chyby a čas:** Neznámá hodnota nesmí sama skrýt kartu; neprovádí trim ani odhad.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-bf06d4e76116e39d"></a>

### `WearableIntentCache`

Identita `SYMBOL-bf06d4e76116e39d`.

```dart
class WearableIntentCache
```

Singleton v rámci isolate držící přečtené záměry, dostupnost cache, čas posledního čtení a generaci vyčištění.

**Účinky, chyby a čas:** Pracuje s jedním JSON preference klíčem. Nejde o cache glykémie ani sdílenou paměť více isolate.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-afe8bd726b4830cb"></a>

### `WearableIntentCache._`

Identita `SYMBOL-afe8bd726b4830cb`.

```dart
WearableIntentCache._()
```

Soukromý konstruktor pro jedinou zveřejněnou instanci.

**Účinky, chyby a čas:** Výchozí cache není známá, generace je 0; nevykoná I/O.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-49e162c8522d989f"></a>

### `WearableIntentCache.hasCache`

Identita `SYMBOL-49e162c8522d989f`.

```dart
bool get hasCache
```

Rozliší úspěšně rozpoznaný tvar cache od chybějícího/nečitelného.

**Účinky, chyby a čas:** Prázdná platná mapa je hasCache=true; jednotlivé záměry přesto zůstávají neznámé.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-ecfadc73fd65c460"></a>

### `WearableIntentCache.generation`

Identita `SYMBOL-ecfadc73fd65c460`.

```dart
/// Aktuální generace — zachytit PŘED síťovým požadavkem, viz [applyResponse].
  int get generation
```

Vrátí vlastní generaci cache zvyšovanou clear.

**Účinky, chyby a čas:** Není totožná s AccountScope.currentGeneration; volající musí předat správnou generaci této cache.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-77a21398aa4f5154"></a>

### `WearableIntentCache.intentFor`

Identita `SYMBOL-77a21398aa4f5154`.

```dart
/// Záměr u zdroje, nebo `null` = nevíme / nevyjádřil se → chovej se jako
  /// dnes. 🔴 Jediná otázka, kterou karty smějí pokládat.
  String? intentFor(String sourceKey)
```

Vrátí záměr klíče jen při hasCache; jinak null.

**Účinky, chyby a čas:** Neznámý klíč také vrátí null. Nikdy automaticky nevytváří dont_use.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-a0e16a9b31313839"></a>

### `WearableIntentCache.isDontUse`

Identita `SYMBOL-a0e16a9b31313839`.

```dart
/// „Nemá to" → karta se nekreslí, nic se neřeší.
  bool isDontUse(String sourceKey)
```

Vrátí true pouze při přesně známém dont_use.

**Účinky, chyby a čas:** Neznámá cache ani neznámý záměr tuto bránu nezapnou.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-51015fa44e2f0028"></a>

### `WearableIntentCache.isPaused`

Identita `SYMBOL-51015fa44e2f0028`.

```dart
/// „Dočasně nehlídat" → karta zůstává, ale bez červené a bez varování.
  bool isPaused(String sourceKey)
```

Vrátí true pro známé pause.

**Účinky, chyby a čas:** V pohledové politice má karta zůstat, ale bez varovného zvýraznění. Konkrétní vykreslení provádí volající.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-6b536ea6fa44284c"></a>

### `WearableIntentCache.wantsAnyWearable`

Identita `SYMBOL-6b536ea6fa44284c`.

```dart
/// Chce uživatel ASPOŇ JEDEN wearable zdroj? Řídí pozvánku „Připojte
  /// hodinky nebo prsten": ta má smysl jen pro někoho, kdo zdroj chce.
  /// Bez cache = `true` (fail-open — pozvánka jako dnes).
  bool get wantsAnyWearable
```

Bez cache vrátí true. S cache zjišťuje, zda aspoň jeden z Garmin/Oura/Health Connect není dont_use.

**Účinky, chyby a čas:** False je pouze při výslovném dont_use u všech tří. Pause i neznámý záměr ponechají pozvánku možnou. Nový serverový klíč není součástí tohoto pevného testu.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-2fc71ead1235e47b"></a>

### `WearableIntentCache.wantsAnyWearable.@any:1`

Identita `SYMBOL-2fc71ead1235e47b`.

```dart
(k)
```

Pro každý ze tří známých klíčů zkouší negaci isDontUse.

**Účinky, chyby a čas:** Vyhodnocení skončí na první možnosti používat/pozastavit/neznámo.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-de37ca878049c066"></a>

### `WearableIntentCache.reload`

Identita `SYMBOL-de37ca878049c066`.

```dart
/// Načte cache z prefs. Fail-open: jakákoli výjimka = „cache není".
  /// Souběžná volání sdílejí jeden běh; [force] obejde throttle.
  Future<void> reload({bool force = false})
```

Sdílí právě běžící čtení; jinak čtení přeskočí, pokud od jeho začátku uplynulo méně než pět sekund, ledaže force=true.

**Účinky, chyby a čas:** Force obchází časovou brzdu, nikoli už běžící Future. Brzda se týká pokusů, ne jen úspěšných čtení; záporný rozdíl času také vyhoví podmínce méně než pět sekund.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-f37a99853872517f"></a>

### `WearableIntentCache.reload.@whenComplete:1`

Identita `SYMBOL-f37a99853872517f`.

```dart
()
```

Po dokončení čtení uvolní _inFlight.

**Účinky, chyby a čas:** Umožní další pokus podle časové brzdy; nevynuluje poslední čas ani cache.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-000f4dd7eccf4dba"></a>

### `WearableIntentCache._reloadImpl`

Identita `SYMBOL-000f4dd7eccf4dba`.

```dart
Future<void> _reloadImpl()
```

Zapíše čas začátku, načte jediný JSON klíč, rozparsuje rozpoznaný tvar a předá ho _apply.

**Účinky, chyby a čas:** Chybějící/prázdný text, neplatný JSON či chyba preferences znamenají parsed=null a chování bez známého záměru. Při výjimce se předchozí skrytí neponechá jako nepochybná pravda.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-ecc0182014848bad"></a>

### `WearableIntentCache.applyResponse`

Identita `SYMBOL-ecc0182014848bad`.

```dart
/// Uloží odpověď serveru (`GET`/`PUT /data-sources`) do cache a hned
  /// promítne do paměti. Volá wizard po úspěšném PUT (`set_by=wizard`).
  ///
  /// ⭐ Zapisuje se ve STEJNÉM tvaru jako `DataSourcesApiClient.cacheIntents`
  /// (`{key: intent}` bez `null` záměrů), aby oba zapisovatelé byli zaměnitelní
  /// a background čtenář (`readCachedIntents`) nedostal nic neznámého.
  /// 🪤 Zapisuje se JEN tenhle jeden klíč — nikdy celá mapa prefs.
  /// Fail-open: selhání zápisu se jen zaloguje.
  ///
  /// ⭐ WST04: [generation] = hodnota [generation] zachycená PŘED požadavkem.
  /// Liší-li se od dnešní (mezitím proběhl [clear] = jiný účet), odpověď se
  /// ⛔ nezapíše ani do prefs, ani do paměti. `null` = bez kontroly (starší
  /// volající a testy). Vrací `true`, když se odpověď opravdu zapsala.
  Future<bool> applyResponse(Object? responseJson, {int? generation})
```

Z odpovědi vytvoří mapu, uloží nenulové záměry do kompaktního JSON a promítne parsed do paměti.

**Účinky, chyby a čas:** Odmítne nerozpoznaný tvar nebo starou předanou generaci. Kontroluje generaci před zápisem i po něm; při clear během zápisu ještě odstraní preference klíč. Null generation vypne počáteční ochranu starého požadavku. Při výjimce setString nebo jeho false výsledku může přesto aplikovat paměť a vrátit true; není to potvrzení trvalého zápisu.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-30a7c693ad1f9c7d"></a>

### `WearableIntentCache._apply`

Identita `SYMBOL-30a7c693ad1f9c7d`.

```dart
void _apply(Map<String, String?>? parsed)
```

Promítne mapu do immutable paměťové kopie a nastaví hasCache podle toho, zda parsed je null.

**Účinky, chyby a čas:** Při stejné dostupnosti i obsahu nic neoznamuje; při změně notifyListeners. Null vyprázdní známou cache a umožní výchozí zobrazení.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-d321c99a205a0387"></a>

### `WearableIntentCache.clear`

Identita `SYMBOL-d321c99a205a0387`.

```dart
/// ⭐ W-5 (audit 2026-09): ÚKLID PŘI ODHLÁŠENÍ / PŘEPNUTÍ ÚČTU.
  ///
  /// Cache záměrů je vázaná na ÚČET, ale ležela v prefs + v tomhle singletonu
  /// napříč účty → účet B na stejném telefonu zdědil `dont_use` účtu A a
  /// přišel o Garmin kartu. 🔴 To je v tomhle projektu zakázané: nikdo nesmí
  /// přijít o kartu kvůli cizímu záměru.
  ///
  /// Vymaže PAMĚŤ i KLÍČ v prefs. Pořadí:
  ///   1. paměť → „cache není" (= fail-open všude, HNED, i kdyby prefs
  ///      selhaly),
  ///   2. smaže klíč v prefs (🪤 jen TENHLE klíč — nikdy celou mapu prefs),
  ///   3. 🪤 souběh: čtení z prefs rozběhnuté PŘED smazáním klíče
  ///      (`reload` z `build` brány) by starou hodnotu vrátilo do paměti až
  ///      PO nás = tichá resurekce → počká na něj a paměť vynuluje znovu.
  /// Fail-open: selhání prefs se jen zaloguje; paměť je stejně vyčištěná.
  /// ⛔ Nikdy nehází — volá se z přihlašovací cesty (`auth_repository_impl`),
  ///    kterou nesmí shodit.
  Future<void> clear()
```

Zvýší generaci a ihned vyčistí paměť. Pokusí se smazat jen klíč záměrů, vyčká případné staré _inFlight čtení a paměť vyčistí znovu.

**Účinky, chyby a čas:** Zruší časovou brzdu prvního následného čtení. Výjimky úložiště a čekání potlačí; nepoužívá SharedPreferences.clear a nemaže jiné nastavení. Při chybě fyzického remove není garantováno vymazání trvalého klíče, pouze paměťový výsledek.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-48b47f679d307a83"></a>

### `WearableIntentCache.debugSet`

Identita `SYMBOL-48b47f679d307a83`.

```dart
/// Jen pro testy: nastaví stav bez prefs.
  @visibleForTesting
  void debugSet(Map<String, String?>? intents)
```

Testovací vstup do _apply bez preferences.

**Účinky, chyby a čas:** Neprovádí normalizaci ani perzistenci; dodaná mapa určuje testovací stav přímo.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-bf552c35e70c6f9b"></a>

### `WearableIntentCache.parseIntents`

Identita `SYMBOL-bf552c35e70c6f9b`.

```dart
/// Tolerantní parser. Přijme:
  ///   a) mapu `{"garmin":"use",…}` (= tvar cache `DataSourcesApiClient`),
  ///   b) celé tělo odpovědi serveru `{"sources":[{"key":…,"intent":…},…]}`,
  ///   c) holý seznam `[{"key":…,"intent":…},…]`.
  /// `null` = nerozpoznaný TVAR (= „cache není"). Čistá funkce — testuje se
  /// přímo.
  ///
  /// ⭐ Hodnoty záměru procházejí [WearableIntent.normalize]: neznámá /
  /// ne-řetězcová hodnota u JEDNOHO klíče ⇒ `null` u toho klíče („nevyjádřil
  /// se" = kresli jako dnes), ⛔ NE zahození celé cache (dřív tvar a) při
  /// jediné podivné hodnotě vracel `null` a tvar b)/c) ji propouštěl —
  /// dva různé výsledky pro tutéž věc). Proč zrovna tahle varianta — viz
  /// [WearableIntent.normalize].
  static Map<String, String?>? parseIntents(Object? json)
```

Rozpozná mapu klíč→záměr, objekt se sources seznamem nebo holý seznam řádků key/intent.

**Účinky, chyby a čas:** Neznámý typ vrací null. Ve známém tvaru přeskočí ne-String/prázdné klíče, neznámé hodnoty zachová jako null. Klíče netrimuje, pozdější duplicita přepíše dřívější. Objekt sources s ne-list hodnotou je obyčejná mapa a může vytvořit klíč sources s null.

**Návaznosti a ověření:** Původní celé rozhodovací a cache třídy mají 44 izolovaných kontrol včetně řízeného clear během čtení/zápisu. Preferences/notifier jsou výslovné paměťové náhrady.

<a id="symbol-c9d430bc4b93ae11"></a>

### `WearableIntentGate`

Identita `SYMBOL-c9d430bc4b93ae11`.

```dart
class WearableIntentGate
```

Stavový widget předává builderu záměr jednoho klíče a reaguje na změny singleton cache.

**Účinky, chyby a čas:** Sám neurčuje, zda kartu skrýt nebo jak ji obarvit; je nosičem rozhodovacího podkladu.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-2244cde914dae8f4"></a>

### `WearableIntentGate.new`

Identita `SYMBOL-2244cde914dae8f4`.

```dart
const WearableIntentGate({
    super.key,
    required this.sourceKey,
    required this.builder,
  })
```

Převezme sourceKey, builder a volitelný widget key.

**Účinky, chyby a čas:** Žádné přihlášení, čtení dat nebo síť v konstruktoru.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-5e1a8bdc4fae95d8"></a>

### `WearableIntentGate.createState`

Identita `SYMBOL-5e1a8bdc4fae95d8`.

```dart
@override
  State<WearableIntentGate> createState()
```

Vytvoří _WearableIntentGateState.

**Účinky, chyby a čas:** Připojení posluchače nastane až při initState.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-dc5a5eaae632d06a"></a>

### `_WearableIntentGateState`

Identita `SYMBOL-dc5a5eaae632d06a`.

```dart
class _WearableIntentGateState
```

Spravuje přihlášení a odhlášení widgetu k notifikacím singleton cache.

**Účinky, chyby a čas:** Životní cyklus widgetu nevyčistí sdílenou cache účtu.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-243c83148ae0b1ca"></a>

### `_WearableIntentGateState._cache`

Identita `SYMBOL-243c83148ae0b1ca`.

```dart
WearableIntentCache get _cache
```

Vrátí WearableIntentCache.instance.

**Účinky, chyby a čas:** Nepoužívá GetIt a nevytváří další instanci.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-17e8bd948b483f92"></a>

### `_WearableIntentGateState.initState`

Identita `SYMBOL-17e8bd948b483f92`.

```dart
@override
  void initState()
```

Po základní inicializaci přidá _onChanged a bez čekání spustí reload.

**Účinky, chyby a čas:** Cache používá vlastní brzdu a potlačení chyb; zobrazení může do načtení využít neznámý záměr.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-429c6d9984af26e4"></a>

### `_WearableIntentGateState.dispose`

Identita `SYMBOL-429c6d9984af26e4`.

```dart
@override
  void dispose()
```

Odpojí posluchače a zavolá základní dispose.

**Účinky, chyby a čas:** Neruší sdílené _inFlight a nemaže preferences; jiný widget cache dál používá.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-9cb5d82654813bc2"></a>

### `_WearableIntentGateState._onChanged`

Identita `SYMBOL-9cb5d82654813bc2`.

```dart
void _onChanged()
```

Vyžádá překreslení pouze pokud je widget mounted.

**Účinky, chyby a čas:** Neprovádí vlastní síťový dotaz ani výpočet záměru.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-c1a6b04bf82f13f7"></a>

### `_WearableIntentGateState._onChanged.@setState:1`

Identita `SYMBOL-c1a6b04bf82f13f7`.

```dart
()
```

Prázdný callback setState označí widget k překreslení.

**Účinky, chyby a čas:** Data už změnila cache; callback sám nic nezapisuje.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.

<a id="symbol-145142fb3a1d4498"></a>

### `_WearableIntentGateState.build`

Identita `SYMBOL-145142fb3a1d4498`.

```dart
@override
  Widget build(BuildContext context)
```

Bez čekání požádá cache o throttlovaný reload a ihned zavolá builder s aktuálním intentFor.

**Účinky, chyby a čas:** První vykreslení může předběhnout čtení, následná změna posluchačem obnoví UI. Pět sekund je minimum mezi pokusy při dalších build událostech, nikoli automatický periodický timer.

**Návaznosti a ověření:** Úplné statické čtení widgetu; jeho init/build/dispose ani skutečný Flutter nebyly při tvorbě dokumentace spuštěny.
