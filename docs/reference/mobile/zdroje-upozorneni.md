# Zdroje dat — pravidla tichých upozornění

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/zdroje-upozorneni.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Úplných 32 symbolů; 66 kontrol původních pravidel a koordinace s náhradami prostředí. [Pravidla](../../technika/zdroje-upozorneni.md).

## `mobile/lib/core/services/data_source_contradiction_notifier.dart` — celý modul

<a id="symbol-0675386e625bf17d"></a>

### `ContradictionAction`

Identita `SYMBOL-0675386e625bf17d`.

```dart
enum ContradictionAction
```

Výsledek rozhodnutí pro jeden zdroj: none nic neodesílá, notify žádá tiché oznámení, defer ponechá epizodu k pozdějšímu dennímu vyhodnocení.

**Účinky, chyby a čas:** Akce není sama systémová notifikace ani naplánovaný budík.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-44f056a6b1fbf92b"></a>

### `ContradictionSourceState`

Identita `SYMBOL-44f056a6b1fbf92b`.

```dart
class ContradictionSourceState
```

Uchovává aktivitu epizody, její oznámení, čas posledního oznámení a noční odklad.

**Účinky, chyby a čas:** LastNotifiedAt představuje kotvu omezení opakování; epizoda a třicetidenní omezení mají různý životní cyklus.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-04b7d249bdf5a36a"></a>

### `ContradictionSourceState.new`

Identita `SYMBOL-04b7d249bdf5a36a`.

```dart
const ContradictionSourceState({
    this.episodeActive = false,
    this.episodeNotified = false,
    this.lastNotifiedAt,
    this.deferred = false,
  })
```

Sestaví stav se všemi příznaky false a bez času, pokud je volající nedodá.

**Účinky, chyby a čas:** Neprovádí perzistenci ani kontrolu konzistence kombinace příznaků.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-594e2343cfa5def9"></a>

### `ContradictionSourceState.copyWith`

Identita `SYMBOL-594e2343cfa5def9`.

```dart
ContradictionSourceState copyWith({
    bool? episodeActive,
    bool? episodeNotified,
    DateTime? lastNotifiedAt,
    bool? deferred,
  })
```

Vrátí kopii se zadanými nenulovými parametry.

**Účinky, chyby a čas:** Pomocí null nelze vymazat lastNotifiedAt, protože používá ??; pro odstranění času je nutný nový explicitní stav.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-418f81ebea46b2ce"></a>

### `ContradictionSourceState.toJson`

Identita `SYMBOL-418f81ebea46b2ce`.

```dart
Map<String, dynamic> toJson()
```

Převede příznaky a poslední čas v epochových milisekundách na mapu.

**Účinky, chyby a čas:** Chybějící čas zůstává null, časové pásmo se jako samostatné pole neukládá.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-145a779ee22a0963"></a>

### `ContradictionSourceState.fromJson`

Identita `SYMBOL-145a779ee22a0963`.

```dart
/// ⭐ Tolerantně: cokoli, co není přesně očekávaný typ, se bere jako
  /// „nevíme" = výchozí hodnota. ⛔ Nikdy výjimka — poškozený záznam v prefs
  /// nesmí shodit dashboard.
  factory ContradictionSourceState.fromJson(Object? raw)
```

Ne-map vstup převede na prázdný stav, booleany uzná pouze jako true a číselný čas převede na DateTime.

**Účinky, chyby a čas:** Neinteger num zkrátí přes toInt. Převod příliš velkého času může vyhodit výjimku; komentář nikdy výjimka není úplně platný. Nadřazený readStates ji zachytí jako chybu celé mapy.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-8c38de7988584547"></a>

### `ContradictionSourceState.==`

Identita `SYMBOL-8c38de7988584547`.

```dart
@override
  bool operator ==(Object other)
```

Porovná všechny čtyři části stavu s druhou instancí stejného typu.

**Účinky, chyby a čas:** Nesrovnává identitu objektu ani JSON řetězec.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-bf99edacfc296757"></a>

### `ContradictionSourceState.hashCode`

Identita `SYMBOL-bf99edacfc296757`.

```dart
@override
  int get hashCode
```

Odvodí hash ze stejných čtyř polí jako rovnost.

**Účinky, chyby a čas:** Hodnota slouží pro hashované kolekce, ne jako stabilní identifikátor záznamu mezi spuštěními.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-0ea2e1637d796a34"></a>

### `ContradictionSourceState.toString`

Identita `SYMBOL-0ea2e1637d796a34`.

```dart
@override
  String toString()
```

Vytvoří diagnostický text příznaků a kotvy posledního oznámení.

**Účinky, chyby a čas:** Text není určený jako lokalizovaná uživatelská zpráva ani formát persistence.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-a2b1e76825ac65db"></a>

### `ContradictionDecision`

Identita `SYMBOL-a2b1e76825ac65db`.

```dart
class ContradictionDecision
```

Spojuje rozhodnutou akci a navržený následný stav.

**Účinky, chyby a čas:** Odděluje čisté rozhodnutí od skutečného pokusu o zobrazení, který může selhat.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-6bcfe20ac6c2d5e4"></a>

### `ContradictionDecision.new`

Identita `SYMBOL-6bcfe20ac6c2d5e4`.

```dart
const ContradictionDecision(this.action, this.next)
```

Uloží akci a next stav.

**Účinky, chyby a čas:** Neprovádí I/O ani zobrazení.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-8116a1062cc4d473"></a>

### `ContradictionPolicy`

Identita `SYMBOL-8116a1062cc4d473`.

```dart
class ContradictionPolicy
```

Čistá pravidla jedné epizody, třicetidenního omezení a nočního odkladu.

**Účinky, chyby a čas:** Noční okno je 22:00 až před 8:00 podle hour předaného času; cap je Duration 30×24 hodin, nikoli kalendářní měsíc.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-90666e6abeb16448"></a>

### `ContradictionPolicy._`

Identita `SYMBOL-90666e6abeb16448`.

```dart
ContradictionPolicy._()
```

Soukromý konstruktor třídy se statickými pravidly.

**Účinky, chyby a čas:** Žádný volající nepotřebuje instanci; v ověření nebyl vyvolán.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-952f81ca12365526"></a>

### `ContradictionPolicy.isNight`

Identita `SYMBOL-952f81ca12365526`.

```dart
/// `true` mezi 22:00 a 7:59:59 místního času.
  static bool isNight(DateTime now)
```

Vrátí true pro hour≥22 nebo hour<8.

**Účinky, chyby a čas:** Sám nepřevádí UTC na místní čas; volající má dodat čas v požadovaném pásmu. Hranice 8:00 je den a 22:00 noc.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-3dc1c186316eaa53"></a>

### `ContradictionPolicy.decide`

Identita `SYMBOL-3dc1c186316eaa53`.

```dart
/// Rozhodni pro jeden zdroj.
  ///
  /// [contradiction] = server poslal `receiving_anyway=true` A appka rozumí
  /// záměru (`dont_use`/`pause`) — tedy přesně to, co hub kreslí
  /// (`DataSourceReceivingNotice.forSource(...) != none`).
  static ContradictionDecision decide({
    required bool contradiction,
    required ContradictionSourceState prev,
    required DateTime now,
  })
```

Nejprve zruší neexistující rozpor se zachováním posledního času. Trvající již oznámenou epizodu ponechá tichou. Pak uplatní 30denní cap, noc a případné notify.

**Účinky, chyby a čas:** Cap nepovažuje epizodu za oznámenou; negativní časový rozdíl cap také blokuje. Noc nastaví deferred bez oznámení. Notify nastaví aktivní a oznámenou epizodu s časem now. Pořadí je důležité: již oznámená epizoda se neopakuje ani po uplynutí cap.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-59d44d35e9f06091"></a>

### `ContradictionPolicy.acknowledge`

Identita `SYMBOL-59d44d35e9f06091`.

```dart
/// Uživatel rozpor VIDĚL v hubu (řádek `_ReceivingAnywayNotice`) ⇒ epizoda
  /// se označí za oznámenou BEZ notifikace. ⭐ `lastNotifiedAt` se nemění —
  /// strop se počítá jen ze skutečně odeslaných notifikací.
  static ContradictionSourceState acknowledge({
    required bool contradiction,
    required ContradictionSourceState prev,
  })
```

Zaznamená, že rozpor už byl vidět v hubu: aktivní epizoda je oznámená a odklad vypnutý.

**Účinky, chyby a čas:** Nemění lastNotifiedAt, protože neposlala notifikaci. Při zaniklém rozporu vytvoří neaktivní stav se zachovanou kotvou cap.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-c638f89633d59ffb"></a>

### `DataSourceContradictionNotifier`

Identita `SYMBOL-c638f89633d59ffb`.

```dart
class DataSourceContradictionNotifier
```

Koordinuje kontrolu serveru, vyhodnocení, tichý kanál, historii a perzistenci epizod.

**Účinky, chyby a čas:** Používá vlastní kanál Zdroje dat a řízený interval kontroly. Veřejné hlavní asynchronní vstupy zachycují chyby; samostatné pomocníky pro čtení/zápis nemusí být bezvýjimečné.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-9568b1b5ae943f56"></a>

### `DataSourceContradictionNotifier._`

Identita `SYMBOL-9568b1b5ae943f56`.

```dart
DataSourceContradictionNotifier._()
```

Soukromý konstruktor statické koordinační služby.

**Účinky, chyby a čas:** V dokumentačním ověření není vyvolán; pracuje se statickými vstupy.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-bdb40e414ae04058"></a>

### `DataSourceContradictionNotifier.notifIdFor`

Identita `SYMBOL-bdb40e414ae04058`.

```dart
/// Notif ID pro zdroj [key] — deterministické (Dart `String.hashCode` je
  /// stabilní napříč běhy), takže druhá notifikace téhož zdroje nahradí tile.
  @visibleForTesting
  static int notifIdFor(String key)
```

Vypočte 5400 + abs(String.hashCode) modulo 100.

**Účinky, chyby a čas:** Výsledkem je ID v rozsahu 5400–5499. Dva různé klíče mohou mít stejné ID; test našel kolizi mezi smyšlenými klíči. Komentář o zaručené stabilitě mezi běhy není API záruka Dartu.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-88e87b4a4b3560d6"></a>

### `DataSourceContradictionNotifier.checkFromServer`

Identita `SYMBOL-88e87b4a4b3560d6`.

```dart
/// Zavolat z popředí (dashboard). Brzda 6 h, GET přímo přes Dio (⭐ schválně
  /// ⛔ ne přes `DataSourcesApiClient.fetchDataSources`, která po úspěchu VŽDY
  /// přepíše cache záměrů — a to je race N-3 s PUTem z wizardu; tahle služba
  /// cache záměrů nepotřebuje a nemá na ni sahat). Nikdy nehází.
  static Future<void> checkFromServer({
    FlutterLocalNotificationsPlugin? plugin,
    DateTime? now,
  })
```

Při registrovaném ApiClient načte preferences, ověří časovou brzdu a před GET uloží čas pokusu. Odpověď rozparsuje přímo a předá evaluate.

**Účinky, chyby a čas:** Nevolá DataSourcesApiClient, tedy sám nezapisuje cache záměrů. Chybu potlačí. Běžně i neúspěšný GET zavede šestihodinovou brzdu; denní deferred stav ji však může obejít i při opakovaných chybách. V tomto těle není kontrola generace účtu.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-7504f4c200b84929"></a>

### `DataSourceContradictionNotifier.shouldCheckNow`

Identita `SYMBOL-7504f4c200b84929`.

```dart
/// Čistá brzda: běžet, když nikdy neběželo, nebo uplynulo ≥ 6 h, nebo
  /// existuje odložená (noční) notifikace a teď už není noc.
  @visibleForTesting
  static bool shouldCheckNow({
    required DateTime? lastCheckAt,
    required Map<String, ContradictionSourceState> states,
    required DateTime now,
  })
```

Dovolí první kontrolu, uplynulých alespoň šest hodin, zpětný posun hodin nebo denní běh s některým odloženým stavem.

**Účinky, chyby a čas:** Při menším nezáporném intervalu bez denního odkladu vrátí false. Jde o podmínku při příštím volání, ne automatický šestihodinový plánovač.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-cfba7cfaba96fb9f"></a>

### `DataSourceContradictionNotifier.shouldCheckNow.@any:1`

Identita `SYMBOL-cfba7cfaba96fb9f`.

```dart
(s)
```

Hledá jakýkoli příznak deferred v uložených zdrojích.

**Účinky, chyby a čas:** Podmínka nekontroluje čerstvost této epizody ani přítomnost zdroje v nově staženém seznamu.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-dffc59f0e1760a48"></a>

### `DataSourceContradictionNotifier.acknowledgeSeen`

Identita `SYMBOL-dffc59f0e1760a48`.

```dart
/// Hub po úspěšném GET/PUT: rozpor, který uživatel právě vidí, se označí
  /// za oznámený (⛔ bez notifikace). Nikdy nehází.
  static Future<void> acknowledgeSeen(List<DataSource> sources)
```

Obnoví preferences, načte dosavadní mapu, pro každý zobrazený zdroj použije acknowledge a uloží pročištěnou mapu.

**Účinky, chyby a čas:** Bez zobrazení notifikace. Klíče, které ve vstupním seznamu nejsou, z dosavadní mapy automaticky nezruší; pruning je založený na jejich stavu. Chybu zachytí.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-8348c92288410930"></a>

### `DataSourceContradictionNotifier.evaluate`

Identita `SYMBOL-8348c92288410930`.

```dart
/// Vyhodnoť seznam zdrojů: rozhodni per zdroj, pošli, ulož stav.
  /// Nikdy nehází.
  static Future<void> evaluate(
    List<DataSource> sources, {
    FlutterLocalNotificationsPlugin? plugin,
    DateTime? now,
  })
```

Pro každý vstupní zdroj vypočte rozhodnutí. Notify skupině připraví kanál, vybere jazyk a postupně zkusí _show; poté uloží stavy.

**Účinky, chyby a čas:** Při _show=false vytvoří neoznámenou aktivní epizodu s původním cap časem. Skutečné oprávnění Androidu ani čtení uživatelem metoda přímo neověřuje. Selhání přípravy/jazyka/persistence může skončit v celkovém catch.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-b27e2dbc6ea8238e"></a>

### `DataSourceContradictionNotifier._isContradiction`

Identita `SYMBOL-b27e2dbc6ea8238e`.

```dart
/// Stejná brána jako řádek v hubu: `receiving_anyway=true` A záměr
  /// `dont_use`/`pause`. `use`/`null` ⇒ žádný rozpor (nemá smysl říkat „máte
  /// to vypnuté", když nevíme, že to je vypnuté).
  static bool _isContradiction(DataSource s)
```

Použije modelový receivingNotice a uzná rozpor jen při výsledku odlišném od none.

**Účinky, chyby a čas:** Musí současně platit receivingAnyway a známý pause/dont_use; samotný příchod dat s use/null není rozpor.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-69f3d4acfe9bf194"></a>

### `DataSourceContradictionNotifier._pruneEnded`

Identita `SYMBOL-69f3d4acfe9bf194`.

```dart
/// Zdroje bez epizody a bez stropu se z mapy vyhodí, ať prefs nerostou
  /// (klíče zdrojů přicházejí ze serveru a mohou přibývat/mizet).
  static Map<String, ContradictionSourceState> _pruneEnded(
    Map<String, ContradictionSourceState> m,
  )
```

Ponechá položky s aktivní epizodou, posledním časem notifikace nebo odkladem.

**Účinky, chyby a čas:** Prázdné ukončené epizody odstraní. Starý nenulový lastNotifiedAt zde neexpiruje, takže takový klíč zůstává i po 30 dnech.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-da2696b9ba8e47e1"></a>

### `DataSourceContradictionNotifier._show`

Identita `SYMBOL-da2696b9ba8e47e1`.

```dart
static Future<bool> _show(
    FlutterLocalNotificationsPlugin notifications,
    AppLocalizations l10n,
    DataSource s,
  )
```

Sestaví lokalizovanou zprávu, nové ID historie a payload kind/source_key. Nejprve požádá plugin o tiché oznámení, pak je zapíše do NotificationCenter historie.

**Účinky, chyby a čas:** True znamená úspěšné dokončení obou volání v tomto těle, nikoli přečtení zprávy. Pokud historie selže až po úspěšném show, vrací false a evaluate umožní další pokus; opakované volání pluginu bylo doloženo s náhradami.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-c5b0aa4872f36d98"></a>

### `DataSourceContradictionNotifier._l10n`

Identita `SYMBOL-c5b0aa4872f36d98`.

```dart
/// Jazyk bez BuildContextu — stejný vzor jako `SupplyMonitorService`:
  /// `UserSettingsService` (hlavní isolát), fallback zrcadlo v prefs, pak 'cs'.
  static Future<AppLocalizations> _l10n(SharedPreferences prefs)
```

Pokusí se načíst jazyk z UserSettingsService, při chybě použije zrcadlo preferences a pak cs.

**Účinky, chyby a čas:** Podporuje přesně cs/en/sk; jiná hodnota vede k cs. Případná výjimka při fallback čtení preferences se může dostat k nadřazenému catch evaluate.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-6a8f1d6cafd96f4d"></a>

### `DataSourceContradictionNotifier.ensureChannel`

Identita `SYMBOL-6a8f1d6cafd96f4d`.

```dart
/// Idempotentní založení kanálu (Android `createNotificationChannel` je
  /// upsert; u existujícího kanálu se aktualizuje jen název/popis, důležitost
  /// ani zvuk ne). ⛔ Nesahá na žádný jiný kanál. ⛔ Nikdy nehází.
  ///
  /// Vrací `true`, když kanál na Androidu PROKAZATELNĚ existuje (volání
  /// prošlo). `false` = iOS / plugin bez Android implementace / výjimka.
  /// ⭐ M-03: `BackgroundCgmService` podle toho rozhoduje fail-open — když
  /// kanál nejde založit, hláška o výpadku odejde na kanálu jako dosud,
  /// ⛔ nesmí zmizet. Volající tady v popředí návratovou hodnotu ignorují
  /// (chování beze změny).
  static Future<bool> ensureChannel(
    FlutterLocalNotificationsPlugin plugin,
  )
```

Přes dostupnou Android implementaci pluginu požádá o vytvoření/aktualizaci kanálu a vrátí true po úspěšném volání.

**Účinky, chyby a čas:** Bez Android implementace nebo při výjimce vrací false. Návrat není kontrola povolení doručení; evaluate jej ignoruje a pokračuje. Definice požaduje low, bez zvuku a vibrace.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-1042ba80a9bbaf0f"></a>

### `DataSourceContradictionNotifier.readStates`

Identita `SYMBOL-1042ba80a9bbaf0f`.

```dart
/// `{key: stateJson}`. Poškozený JSON ⇒ prázdná mapa (⭐ = „nevíme" ⇒ chová
  /// se jako první běh: notifikuje nejvýš jednou a strop se začne počítat).
  @visibleForTesting
  static Map<String, ContradictionSourceState> readStates(
    SharedPreferences prefs,
  )
```

Načte JSON mapu stavů; prázdné/neplatné JSON nebo ne-map tvar vrací prázdnou mapu.

**Účinky, chyby a čas:** Zachytí i výjimku jednoho fromJson uvnitř smyčky, ale zahodí tak celý rozpracovaný výsledek. Počáteční getString je mimo try; jeho chyba se šíří volajícímu.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-3e3b4ad8fdabda4b"></a>

### `DataSourceContradictionNotifier.writeStates`

Identita `SYMBOL-3e3b4ad8fdabda4b`.

```dart
@visibleForTesting
  static Future<void> writeStates(
    SharedPreferences prefs,
    Map<String, ContradictionSourceState> states,
  )
```

Převede každý stav na JSON a uloží jednu mapu do data_source_contradiction_state.

**Účinky, chyby a čas:** Výjimku samo nepotlačuje a bool výsledek setString nekontroluje. Hlavní vstupy mají vlastní catch.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.

<a id="symbol-1944441534f5f617"></a>

### `DataSourceContradictionNotifier._readLastCheck`

Identita `SYMBOL-1944441534f5f617`.

```dart
static DateTime? _readLastCheck(SharedPreferences prefs)
```

Přečte epochové milisekundy data_source_contradiction_last_check a převede je na místní DateTime, při null vrátí null.

**Účinky, chyby a čas:** Nevaliduje extrémní číslo ani nezachytává chybu preferences; checkFromServer ji zachytí na vyšší úrovni.

**Návaznosti a ověření:** Celý modul přečten. Dokumentační ověření s 66 kontrolami vykonalo původní politiku a koordinační metody s výslovně náhradní sítí, preferences, pluginem a historií. Bez skutečného Android oznámení, účtu, serveru nebo klinického převzetí.
