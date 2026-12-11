# Health Connect: úplná čtecí služba a stavové modely

Zdrojový přezkum celých 1 222 řádků, 73 individuálních meaning8 (584 polí) a 22 stabilních callback rolí. [Technické souvislosti](../../technika/health-connect-sluzba.md). Jde o source-only evidenci, bez vykonání aplikace, platformy nebo skutečných dat. Foreground synchronizace a knihovna deduplikace mají samostatný výklad. 31. 10. 2026 doplněna změna N19 (den bez jediné hodnoty, současný kód repozitáře, [v původní evidenci run5 nevydáno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026) a jedna nová definice `denMaNejakouHodnotu`.

Inventurní ID, původní názvy, řádky, signatury a source spany se zachovávají. Některé původní inventurní podpisy obsahují i komentáře; jejich text sám není dodatečným potvrzením popsaného chování. Samostatná metadata udávají skutečný declaration start bez úvodních docs/anotací.

<a id="symbol-e21dd6d802598c63"></a>
## HealthPermissionGroup

`SYMBOL-e21dd6d802598c63` · `enum` · zdrojové řádky 19–47 · skutečná deklarace ř. 28

```dart
enum HealthPermissionGroup
```

**Účel:** Vymezuje šest skutečně posuzovaných oprávnění pro data Health Connect: kroky, spánek, tep, klidový tep, saturace a kalorie.

**Vstupy:** Pevné položky steps/sleep/heartRate/restingHeartRate/oxygenSaturation/caloriesBurned; každá nese Android permission řetězec a český label.

**Výstup:** Enum hodnoty s androidPermission a label; čtyři čtené typy spánku patří k jedné skupině sleep.

**Postup:** Katalog deklaruje přesná READ_* oprávnění. READ_EXERCISE do šestice nepatří, ačkoli nativní dialog žádá i je.

**Účinky:** Samotná deklarace nic nežádá ani nečte ze systému.

**Chyby a meze:** Neověřuje dostupnost zařízení nebo udělení; seznam není výsledek systémového dotazu.

**Skutečné vazby:** fromAndroidPermissions/coarse, missingLabels; GarminSetupPage kreslí jednotlivé řádky; MainActivity.hcReadPermissions zrcadlí šestici.

**Čas a souběh:** Stálé enum pořadí určuje průchod továrny. Žádný účet, datum, timeout ani cache.

<a id="symbol-e7230fde770b4583"></a>
## HealthPermissionGroup.new

`SYMBOL-e7230fde770b4583` · `constructor` · zdrojové řádky 40–40 · skutečná deklarace ř. 40

```dart
const HealthPermissionGroup(this.androidPermission, this.label)
```

**Účel:** Přiřadí jedné katalogové položce její Android identifikátor a uživatelský popisek.

**Vstupy:** Dva poziční String: androidPermission a label z pevné deklarace enumu.

**Výstup:** Konstantní HealthPermissionGroup s oběma final poli.

**Postup:** Konstruktor přímo uloží oba parametry; neprovádí normalizaci, kontrolu platnosti nebo překlad.

**Účinky:** Žádný systémový dialog, úložiště či síť.

**Chyby a meze:** Nemá vlastní výjimkovou větev ani kontrolu proti nativnímu katalogu.

**Skutečné vazby:** Šest položek HealthPermissionGroup při definici; jejich pole následně používá permission parser a nastavení.

**Čas a souběh:** Konstantní konstrukce; nemá životní cyklus oprávnění ani vazbu na účet.

<a id="symbol-0b6f6839b4dd2125"></a>
## HealthConnectPermissionState

`SYMBOL-0b6f6839b4dd2125` · `enum` · zdrojové řádky 49–54 · skutečná deklarace ř. 54

```dart
enum HealthConnectPermissionState
```

**Účel:** Rozliší známé plné udělení, známé neúplné/neexistující udělení a neznámý výsledek.

**Vstupy:** Pevné hodnoty granted, denied a unknown.

**Výstup:** Stavová hodnota pro HealthConnectPermissionStatus.

**Postup:** Denied zahrnuje i částečné udělení; unknown není další synonymum pro denied ani granted.

**Účinky:** Deklarace sama nemění oprávnění.

**Chyby a meze:** Stav neurčuje fyzickou dostupnost HC nebo přítomnost měření; to jsou jiné informace.

**Skutečné vazby:** Továrny statusu, jeho gettery, healthConnectNotice, heartbeatValue a request feedback.

**Čas a souběh:** Bez času a cache; stáří výsledku musí posoudit okolní čtení či most.

<a id="symbol-7d0e7563ce7f08e1"></a>
## HealthConnectPermissionStatus

`SYMBOL-7d0e7563ce7f08e1` · `class` · zdrojové řádky 56–143 · skutečná deklarace ř. 57

```dart
class HealthConnectPermissionStatus
```

**Účel:** Nese výsledek permission kontroly včetně udělených a chybějících skupin a diagnostiky.

**Vstupy:** State, dvě množiny HealthPermissionGroup a volitelný diagnostic.

**Výstup:** Objekt s gettery pro UI/read gate a tříhodnotový provozní tep.

**Postup:** Přímý konstruktor pouze přijímá data; továrna z Android názvů dělí šestici, coarse tvoří vše/nic a unknown nechává množiny prázdné.

**Účinky:** Objekt sám systém nekontroluje a nemá vlastní perzistenci.

**Chyby a meze:** Přímý konstruktor nevynucuje soulad state/množin a nedělá jejich obrannou kopii. Sada není automaticky neměnná jen proto, že pole je final.

**Skutečné vazby:** checkPermissions, _readPermissionStatusUnguarded; Garmin setup/dashboard, DashboardBloc.hasPermissions větev a heartbeat probe.

**Čas a souběh:** Je to snapshot bez timestampu, účtu či expirace. Synchronní gettery čtou právě uložený stav a množiny.

<a id="symbol-04b218e573522c95"></a>
## HealthConnectPermissionStatus.new

`SYMBOL-04b218e573522c95` · `constructor` · zdrojové řádky 58–63 · skutečná deklarace ř. 58

```dart
const HealthConnectPermissionStatus({
    required this.state,
    this.granted = const <HealthPermissionGroup>{},
    this.missing = const <HealthPermissionGroup>{},
    this.diagnostic,
  })
```

**Účel:** Vytvoří obecný status s přesně předanou klasifikací a množinami.

**Vstupy:** Povinný state; granted/missing implicitně prázdné konstantní množiny; diagnostic implicitně null.

**Výstup:** HealthConnectPermissionStatus se stejnými referencemi a hodnotami.

**Postup:** Inicializační parametry přímo přiřadí final polím, bez dopočtu missing nebo state.

**Účinky:** Žádný dotaz do Androidu ani zápis.

**Chyby a meze:** Neodmítne nekonzistentní kombinaci, například granted state s neprázdným missing. Nevytváří unmodifiable kopii předané sady.

**Skutečné vazby:** Vlastní fromAndroidPermissions, unknown, coarse a případné konstrukce v izolovaných podkladech.

**Čas a souběh:** Synchronní/const konstrukce bez epochy, času a invalidace.

<a id="symbol-83211568cdaf7506"></a>
## HealthConnectPermissionStatus.fromAndroidPermissions

`SYMBOL-83211568cdaf7506` · `constructor` · zdrojové řádky 65–84 · skutečná deklarace ř. 66

```dart
/// Systém odpověděl a víme přesně, co je udělené.
  factory HealthConnectPermissionStatus.fromAndroidPermissions(
      Set<String> grantedPermissionNames,)
```

**Účel:** Převede odpověď nativního dotazu na přesnou šestici známých udělených a chybějících skupin.

**Vstupy:** Set\<String> grantedPermissionNames vrácený z nativní permission cesty po whereType\<String>().toSet().

**Výstup:** Granted jen pokud nic z šestice nechybí; jinak denied s oddělenými granted/missing.

**Postup:** V enum pořadí testuje contains(g.androidPermission), přidá skupinu do jedné ze dvou nových sad a klasifikuje missing.isEmpty.

**Účinky:** Pouze vytváří status; žádná žádost o oprávnění.

**Chyby a meze:** Cizí či duplicitní názvy do katalogu nepřidává. Prázdná platná odpověď znamená denied se všemi šesti missing, nikoli unknown.

**Skutečné vazby:** _readPermissionStatusUnguarded při nenull Android odpovědi.

**Čas a souběh:** Čistý převod jedné odpovědi, bez TTL. Nové množiny mají enum pořadí a zůstávají mutable.

<a id="symbol-2dde23b060eac2d8"></a>
## HealthConnectPermissionStatus.unknown

`SYMBOL-2dde23b060eac2d8` · `constructor` · zdrojové řádky 86–91 · skutečná deklarace ř. 87

```dart
/// Nevíme. [reason] je jen pro log/diagnostiku, ⛔ ne pro výzvu k akci.
  factory HealthConnectPermissionStatus.unknown(String reason)
```

Značky z komentářů kódu jsou v citacích vynechané; kde značka stála místo slova, je nahrazená slovem v lomených závorkách ⟨ ⟩.

**Účel:** Vytvoří výsledek, když se permission stav nepodařilo zjistit.

**Vstupy:** String reason vysvětlující guard, kanál, plugin či dosud neprovedené zjištění.

**Výstup:** State unknown, diagnostic reason, granted i missing prázdné.

**Postup:** Zavolá obecný konstruktor s unknown a diagnostikou. Chybějící skupiny nedovozuje z chyby.

**Účinky:** Bez systému, sítě nebo ukládání.

**Chyby a meze:** Prázdné granted zde neznamená prokázané nulové oprávnění; gettery a heartbeat zachovají unknown.

**Skutečné vazby:** _checkPermissionsUncached.blocked, _readPermissionStatusUnguarded chybové větve, počáteční UI statusy Garmin stránek.

**Čas a souběh:** Synchronní konstrukce; reason nemá vlastní čas ani automatické odstranění.

<a id="symbol-a86bd9f26979f1fa"></a>
## HealthConnectPermissionStatus.coarse

`SYMBOL-a86bd9f26979f1fa` · `constructor` · zdrojové řádky 93–105 · skutečná deklarace ř. 94

```dart
/// Odpověď typu „všechno / nic" (Android ≤ 13, kde per-oprávnění dotaz nemáme).
  factory HealthConnectPermissionStatus.coarse(bool all, {String? diagnostic})
```

**Účel:** Zabalí starší pluginovou odpověď vše/nic, když není per-oprávnění Android dotaz dostupný.

**Vstupy:** Bool all a volitelná diagnostika; produkčně jen fallback HC_UNSUPPORTED_SDK.

**Výstup:** Při true granted se všemi skupinami; při false denied se všemi missing a prázdným granted.

**Postup:** Podle all vybere jeden ze dvou konstruktorů; HealthPermissionGroup.values.toSet() naplní odpovídající množinu.

**Účinky:** Žádné vlastní čtení nebo žádost; pouze modelování odpovědi.

**Chyby a meze:** Částečná skutečnost se z boolu neodvodí. Null pluginový výsledek sem nepatří, volající jej mění na unknown.

**Skutečné vazby:** _readPermissionStatusUnguarded po health.hasPermissions(_types) u Android ≤13 fallbacku.

**Čas a souběh:** Čistá synchronní továrna bez cache, stáří a účtu.

<a id="symbol-41d06b877c782e4b"></a>
## HealthConnectPermissionStatus.isGranted

`SYMBOL-41d06b877c782e4b` · `getter` · zdrojové řádky 112–112 · skutečná deklarace ř. 112

```dart
bool get isGranted
```

**Účel:** Zpřístupní, zda status nese klasifikaci plně uděleno.

**Vstupy:** Pole state tohoto statusu.

**Výstup:** Bool state==HealthConnectPermissionState.granted.

**Postup:** Jediné porovnání enumu; znovu nepočítá velikost sad.

**Účinky:** Žádné efekty.

**Chyby a meze:** Nevynucuje konzistenci ručně konstruovaného statusu a neposkytuje nový systémový důkaz.

**Skutečné vazby:** healthConnectNotice, heartbeatValue, request result/systemWontAskAgain, requestFeedbackMessage a UI.

**Čas a souběh:** Bez await/TTL; odpovídá stavu objektu, ne automaticky nynějším oprávněním.

<a id="symbol-7669e48032ef98a9"></a>
## HealthConnectPermissionStatus.isDenied

`SYMBOL-7669e48032ef98a9` · `getter` · zdrojové řádky 113–113 · skutečná deklarace ř. 113

```dart
bool get isDenied
```

**Účel:** Určí, že systémový snapshot je klasifikovaný jako neúplně udělený.

**Vstupy:** State statusu.

**Výstup:** Bool state==denied.

**Postup:** Porovnání enumu; neodlišuje žádné oprávnění od částečného.

**Účinky:** Žádný zápis ani systémový dotaz.

**Chyby a meze:** True samo neříká, že chybí všech šest; použijí se granted/missing či isPartial.

**Skutečné vazby:** isPartial, canAttemptRead a shouldAskForPermissions.

**Čas a souběh:** Synchronní pohled na snapshot bez obnovy.

<a id="symbol-8e4c8640fb2b2d63"></a>
## HealthConnectPermissionStatus.isUnknown

`SYMBOL-8e4c8640fb2b2d63` · `getter` · zdrojové řádky 114–114 · skutečná deklarace ř. 114

```dart
bool get isUnknown
```

**Účel:** Rozliší nezjištěný permission stav od známého odmítnutí.

**Vstupy:** State statusu.

**Výstup:** Bool state==unknown.

**Postup:** Přímé porovnání třetího enum stavu.

**Účinky:** Žádné efekty.

**Chyby a meze:** Neznámo není důkaz instalace, přístupu nebo absence dat.

**Skutečné vazby:** healthConnectNotice, heartbeatValue, request feedback, systemWontAskAgain a UI unknown větev.

**Čas a souběh:** Bez timeoutu či obnovy; časové meze nastavuje metoda, která snapshot získala.

<a id="symbol-fe2ed7976f8c09a1"></a>
## HealthConnectPermissionStatus.isPartial

`SYMBOL-fe2ed7976f8c09a1` · `getter` · zdrojové řádky 116–117 · skutečná deklarace ř. 117

```dart
/// Něco udělené je, něco chybí.
  bool get isPartial
```

**Účel:** Rozpozná známý neúplný přístup s alespoň jednou udělenou skupinou.

**Vstupy:** State přes isDenied a množina granted.

**Výstup:** True pouze isDenied&&granted.isNotEmpty.

**Postup:** Nečte missing; rozhoduje klasifikace a neprázdná granted.

**Účinky:** Žádné účinky.

**Chyby a meze:** U ručně nekonzistentního objektu nevypočítá systémový stav. Není záruka úspěšného čtení povolených typů.

**Skutečné vazby:** GarminSetupPage ve větvi _status.isPartial (ř. 381); healthConnectNotice používá vlastní neprázdnost po prioritních větvích.

**Čas a souběh:** Synchronní getter; mutable předaná sada může výsledek změnit bez nového permission dotazu.

<a id="symbol-76481b5f601df7e4"></a>
## HealthConnectPermissionStatus.canAttemptRead

`SYMBOL-76481b5f601df7e4` · `getter` · zdrojové řádky 119–121 · skutečná deklarace ř. 121

```dart
/// ⭐ Při ⟨nevíme⟩ i při částečném udělení se data ZKUSÍ přečíst — dotaz zadarmo
  /// neublíží a plugin typy bez oprávnění sám přeskočí.
  bool get canAttemptRead
```

**Účel:** Rozhodne, zda má smysl pokusit se o čtení doplňkových dat HC.

**Vstupy:** IsDenied a granted.isNotEmpty.

**Výstup:** Bool !isDenied||granted.isNotEmpty: true pro granted, unknown i partial, false pro denied bez granted.

**Postup:** Je to gate pokusu, nikoli potvrzení, že všechna oprávnění jsou udělena.

**Účinky:** Žádné přímé čtení.

**Chyby a meze:** True nezaručuje, že plugin vrátí data; unknown je úmyslně propustné. Při denied bez granted se čtení v těchto callerech nezkusí.

**Skutečné vazby:** HealthConnectService.hasPermissions, GarminSetupPage po requestu, GarminDashboardPage při load/refresh.

**Čas a souběh:** Bez cache a vlastního čekání; samotná služba fetchDay neprovádí tento getter jako předběžnou gate.

<a id="symbol-5cd3ab1a49aa4954"></a>
## HealthConnectPermissionStatus.shouldAskForPermissions

`SYMBOL-5cd3ab1a49aa4954` · `getter` · zdrojové řádky 123–124 · skutečná deklarace ř. 124

```dart
/// ⛔ Výzva „udělte oprávnění" jen tehdy, když PROKAZATELNĚ nemáme nic.
  bool get shouldAskForPermissions
```

**Účel:** Vypočítá stav určený pro výzvu při známě nulovém přístupu.

**Vstupy:** IsDenied a granted.isEmpty.

**Výstup:** True pouze denied a žádná udělená skupina.

**Postup:** Unknown ani partial výzvu touto podmínkou nespustí; missing sadu přímo netestuje.

**Účinky:** Žádný dialog sám neotevře.

**Chyby a meze:** Je jen pomůcka; neověřuje USER_FIXED ani možnost systémového dialogu.

**Skutečné vazby:** Veřejný modelový getter; v aktuálním mobile/lib nebyl nalezen přímý produkční caller tohoto konkrétního getteru, notice používá vlastní pořadí.

**Čas a souběh:** Synchronní snapshotový výpočet bez timeoutu nebo nové systémové kontroly.

<a id="symbol-0d8abf84bd70ad41"></a>
## HealthConnectPermissionStatus.missingLabels

`SYMBOL-0d8abf84bd70ad41` · `getter` · zdrojové řádky 126–128 · skutečná deklarace ř. 127

```dart
/// Lidský výčet chybějících položek („Klidový tep, Spálené kalorie").
  String get missingLabels
```

**Účel:** Vytvoří čitelný seznam chybějících skupin pro vysvětlení v nastavení.

**Vstupy:** Množina missing tohoto statusu.

**Výstup:** String českých labelů spojených čárkou a mezerou; pro prázdnou sadu prázdný řetězec.

**Postup:** Missing.map(g=>g.label).join(", "); samostatně neřadí ani nelokalizuje přes ARB.

**Účinky:** Žádné účinky mimo sestavení textu.

**Chyby a meze:** Pořadí je pořadí sady; u výroby z Android názvů enum pořadí. Text sám není seznam aktuálně nově měřených hodnot.

**Skutečné vazby:** requestFeedbackMessage a UI permission vysvětlení v Garmin/Health Connect stránkách.

**Čas a souběh:** Synchronní; výsledek se neukládá, každé čtení vychází z aktuálního obsahu sady.

<a id="symbol-34cac151539618d5"></a>
## HealthConnectPermissionStatus.missingLabels.@map:1

`SYMBOL-34cac151539618d5` · `callback` · zdrojové řádky 128–128 · skutečná deklarace ř. 128

```dart
(g)
```

Stabilní callback role: `hc.permission.missing-label`.

**Účel:** Převede jednu chybějící permission skupinu na její zobrazovaný název.

**Vstupy:** HealthPermissionGroup g při iteraci missing.

**Výstup:** String g.label.

**Postup:** Přímé čtení pevného českého pole; pořadí a oddělovač řeší nadřazený getter.

**Účinky:** Žádné efekty.

**Chyby a meze:** Neprovádí kontrolu, zda oprávnění stále chybí; je pouze projekcí předané skupiny.

**Skutečné vazby:** Výhradně missingLabels.map; stabilní role hc.permission.missing-label.

**Čas a souběh:** Synchronní callback bez vlastního stavu, času nebo async hranice.

<a id="symbol-85b7ab5d42f66a79"></a>
## HealthConnectPermissionStatus.heartbeatValue

`SYMBOL-85b7ab5d42f66a79` · `getter` · zdrojové řádky 130–137 · skutečná deklarace ř. 137

```dart
/// 🩺 Hodnota pro provozní tep (`hc_permissions_granted`, B2-a 2026-09-21).
  ///
  /// ⭐ TŘI STAVY, ⛔ ne dva: `true` = všech šest uděleno · `false` = systém
  /// odpověděl a něco chybí (i částečné udělení — ten typ dat nechodí a
  /// dohled má znát příčinu) · `null` = [isUnknown] — kanál neodpověděl,
  /// pojistka po pádu HC, background isolát. ⛔ `null` NENÍ `false`: reporter
  /// klíč s `null` vůbec nepošle a dohled ukáže ⟨otazník⟩, ⛔ ne „nemá oprávnění".
  bool? get heartbeatValue
```

**Účel:** Převede plný permission status na tri-state hodnotu provozního tepu.

**Vstupy:** IsUnknown a isGranted tohoto objektu.

**Výstup:** Null pro unknown, true pro granted a false pro denied včetně partial.

**Postup:** Ternární isUnknown?null:isGranted; nikoli canAttemptRead.

**Účinky:** Getter sám nic neukládá. CheckPermissions předává hodnotu reporterovému cache helperu, který null maže.

**Chyby a meze:** False neznamená nulový přístup a true nepotvrzuje příjem dat nebo běh alarmu. Hodnota neobsahuje stáří.

**Skutečné vazby:** checkPermissions→MonitorHeartbeatReporter.cacheHealthConnectState a BackgroundCgmService UI probe.

**Čas a souběh:** Čistý synchronní převod; běžná cache mostu a její čas jsou samostatné účinky callera.

<a id="symbol-545dc7f88b3ec3b1"></a>
## HealthConnectPermissionStatus.toString

`SYMBOL-545dc7f88b3ec3b1` · `method` · zdrojové řádky 139–142 · skutečná deklarace ř. 140

```dart
@override
  String toString()
```

**Účel:** Vytvoří stručnou diagnostiku stavu a počtu udělených skupin.

**Vstupy:** State, granted.length, počet enum hodnot a volitelný diagnostic.

**Výstup:** Text HC[stav granted=N/6] s diagnostikou v závorkách, pokud není null.

**Postup:** Řetězcová interpolace; missing se nevypisuje jednotlivě a prázdná nenull diagnostika vytvoří prázdné závorky.

**Účinky:** Nic neloguje samo; volající text používají v debugPrint.

**Chyby a meze:** Není uživatelská doručenka ani nový permission dotaz. Počet není ověřen proti state.

**Skutečné vazby:** Permission čtení a requestPermissions debug výpisy; debugger.

**Čas a souběh:** Synchronní stavový popis bez timestampu a bez perzistence.

<a id="symbol-10f6036757708447"></a>
## HealthConnectNotice

`SYMBOL-10f6036757708447` · `enum` · zdrojové řádky 145–162 · skutečná deklarace ř. 147

```dart
enum HealthConnectNotice
```

**Účel:** Pojmenuje pět prezentačních větví dostupnosti a oprávnění HC.

**Vstupy:** Pevné hodnoty none/notInstalled/noPermission/partial/unknown.

**Výstup:** Enum pro volbu informace nebo výzvy na stránce Zdraví.

**Postup:** Význam větve se vybírá funkcí healthConnectNotice; enum sám nic nezjišťuje.

**Účinky:** Žádné efekty.

**Chyby a meze:** NotInstalled je název UI větve vybrané available=false; availability chyba může mít také false. Není samostatný důkaz odinstalace.

**Skutečné vazby:** healthConnectNotice a GarminDashboardPage._buildHealthConnectNotice.

**Čas a souběh:** Konstantní katalog bez času, účtu a cache.

<a id="symbol-b216121b506aa06b"></a>
## healthConnectNotice

`SYMBOL-b216121b506aa06b` · `function` · zdrojové řádky 164–173 · skutečná deklarace ř. 164

```dart
HealthConnectNotice healthConnectNotice({
  required bool available,
  required HealthConnectPermissionStatus status,
})
```

**Účel:** Zvolí UI větev podle dostupnosti a permission statusu v přesném pořadí.

**Vstupy:** Povinný bool available a HealthConnectPermissionStatus status.

**Výstup:** NotInstalled, unknown, none, partial nebo noPermission.

**Postup:** Nejdřív !available→notInstalled, pak unknown, pak granted→none, pak neprázdné granted→partial, jinak noPermission.

**Účinky:** Neotevírá dialog, nečte systém ani nezapisuje.

**Chyby a meze:** False availability má přednost i před unknown statusem. Neověřuje soulad předaných sad ani původ false availability.

**Skutečné vazby:** GarminDashboardPage při sestavení health notice; rozhodnutí je oddělené od čtení dat a serverového denního přehledu.

**Čas a souběh:** Čistá synchronní funkce bez debounce, časového okna a cache.

<a id="symbol-59148933dcb19dfe"></a>
## HealthConnectRequestResult

`SYMBOL-59148933dcb19dfe` · `class` · zdrojové řádky 175–198 · skutečná deklarace ř. 179

```dart
class HealthConnectRequestResult
```

**Účel:** Nese výsledek uživatelské žádosti o permission přístup a následné nové kontroly.

**Vstupy:** Status po requestu, changed a dialogUnavailable.

**Výstup:** Objekt se třemi final poli a odvozeným systemWontAskAgain.

**Postup:** Služba nevěří délce vráceného native seznamu jako důkazu udělení; stav znovu čte. Changed je pouze nárůst počtu granted.

**Účinky:** Model sám systémový dialog nevyvolává.

**Chyby a meze:** Přímá konstrukce neověřuje konzistenci. SystemWontAskAgain je heuristika UI, nikoli dotaz na Android USER_FIXED flag.

**Skutečné vazby:** HealthConnectService.requestPermissions, GarminSetupPage._requestPermissions a requestFeedbackMessage.

**Čas a souběh:** Snapshot jednoho requestu bez timestampu. Tříminutový timeout patří službě a neruší podkladový native request.

<a id="symbol-1962af1d6c27141c"></a>
## HealthConnectRequestResult.new

`SYMBOL-1962af1d6c27141c` · `constructor` · zdrojové řádky 180–184 · skutečná deklarace ř. 180

```dart
const HealthConnectRequestResult({
    required this.status,
    required this.changed,
    required this.dialogUnavailable,
  })
```

**Účel:** Zabalí hodnoty dokončené žádosti bez další interpretace.

**Vstupy:** Povinné status, changed a dialogUnavailable.

**Výstup:** HealthConnectRequestResult se stejným status objektem a dvěma booly.

**Postup:** Přímo přiřadí final pole; nepočítá změnu sám.

**Účinky:** Žádné další systémové nebo síťové volání.

**Chyby a meze:** Nepotvrzuje, že se dialog fyzicky ukázal, a nevaliduje kombinace vstupů.

**Skutečné vazby:** RequestPermissions po předchozí a následné kontrole.

**Čas a souběh:** Synchronní/const konstruktor bez vlastní doby platnosti.

<a id="symbol-f36cd3615ad883da"></a>
## HealthConnectRequestResult.systemWontAskAgain

`SYMBOL-f36cd3615ad883da` · `getter` · zdrojové řádky 194–197 · skutečná deklarace ř. 196

```dart
/// 🔁 Android už se neptá (USER_FIXED) — dialog „proběhl", ale nezměnil nic
  /// a pořád nám něco chybí. Jediná cesta ven je nastavení Health Connectu.
  bool get systemWontAskAgain
```

**Účel:** Poskytne UI heuristiku pro vysvětlení, že další žádost nejspíš nic nepřinese.

**Vstupy:** Changed, dialogUnavailable a status.isGranted/isUnknown.

**Výstup:** True pro !changed&&!dialogUnavailable&&!isGranted&&!isUnknown.

**Postup:** Nevyžaduje nulové granted; i partial bez čistého nárůstu počtu splní podmínku.

**Účinky:** Nic neotevírá; requestFeedbackMessage podle true nabídne nastavení.

**Chyby a meze:** Kód nečte USER_FIXED ani neprokazuje dvě odmítnutí. Nezměněný počet může nastat i jinak, např. prostým zamítnutím či výměnou povolené skupiny.

**Skutečné vazby:** GarminSetupPage.requestFeedbackMessage před dialogUnavailable větví, po granted a unknown.

**Čas a souběh:** Čistý synchronní výpočet jednoho výsledku; není trvalá systémová informace.

<a id="symbol-8a82c750e63b6577"></a>
## HealthConnectService

`SYMBOL-8a82c750e63b6577` · `class` · zdrojové řádky 209–1193 · skutečná deklarace ř. 242

```dart
class HealthConnectService
```

**Účel:** Spojuje místní čtení HC, modelování oprávnění, ochrannou obálku, agregaci, dočasnou cache a dva uploady do backendu.

**Vstupy:** Native MethodChannel com.glucobite.mobile/health_connect, health plugin, SharedPreferences pro guard/preference, secure storage pro denní cache; uploadům předává caller Dio.

**Výstup:** Permission modely, HealthConnectData? a bool výsledky HTTP; vlastní stream nepublikuje.

**Postup:** Šest permission skupin a devět typů; read per šest skupin, dedup a parser; dnes fallback cache, historie null bez cache; serverové requesty jsou samostatné.

**Účinky:** Metody mohou žádat Android dialog, otevírat nastavení, číst HC, měnit guard/cache/heartbeat bridge a odesílat payloady. Samotné vytvoření instance tyto operace nespustí.

**Chyby a meze:** Neobsahuje vlastní AccountScope/epoch, validaci fyziologických rozsahů ani garanci nikdy-throw. Cache neobnoví hrTimeline a readFailed ponechá s výchozí prázdnou sadou a nerozlišuje uživatele ve vlastním klíči.

**Skutečné vazby:** Injection singleton a foreground sync; Garmin setup/dashboard; DashboardBloc ad hoc instance; UI heartbeat probe s pěti sekundami.

**Čas a souběh:** Static token/counter/clock/debugReader se sdílí jen uvnitř isolate, _uiIsolateReachable je instanční. Guard2 strikes/6h, cache >30 celých minut; žádný vlastní periodický timer, stránkování uploadu ani zámek celého čtení.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `health_connect_service.dart` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): `syncDailyToServer` neodešle den bez jediné hodnoty: `denMaNejakouHodnotu` (kroky, tep, SpO2, kalorie, spánek nebo časová řada tepu) vrátí false, metoda zaloguje „den bez hodnot ⇒ neodesláno“ a vrátí false bez HTTP.

<a id="symbol-c434cf3a0edfe562"></a>
## HealthConnectService._newGuardToken

`SYMBOL-c434cf3a0edfe562` · `method` · zdrojové řádky 311–313 · skutečná deklarace ř. 311

```dart
static String _newGuardToken()
```

**Účel:** Vytvoří identifikátor jednoho běhu isolate pro rozlišení staré inflight značky od souběžného živého volání.

**Vstupy:** Skutečné DateTime.now().microsecondsSinceEpoch a Random().nextInt(1<<32); nepoužívá testovací clock.

**Výstup:** String epochových mikrosekund, pomlčky a náhodného čísla.

**Postup:** Interpoluje dvě hodnoty. Nejde o uživatelský identifikátor, permission token ani kryptografický credential.

**Účinky:** Čte hodiny a generátor náhody, ale nic nepersistuje.

**Chyby a meze:** Nemá vlastní catch či garanci jedinečnosti mezi procesy; identita je praktická značka pro guard.

**Skutečné vazby:** Static inicializace _guardProcessToken a debugResetGuardProcess.

**Čas a souběh:** Vznik při inicializaci statiku nebo testovém resetu; všechny instance téhož isolate sdílejí uložený token.

<a id="symbol-71a38980b6b00396"></a>
## HealthConnectService.debugResetGuardProcess

`SYMBOL-71a38980b6b00396` · `method` · zdrojové řádky 315–320 · skutečná deklarace ř. 317

```dart
/// Test: „appka se spustila znovu" — nový token běhu, žádné běžící volání.
  @visibleForTesting
  static void debugResetGuardProcess()
```

**Účel:** Poskytne testovací reset paměťové identity guardu jako při novém běhu.

**Vstupy:** Žádné parametry; použije _newGuardToken.

**Výstup:** Void; nový _guardProcessToken a _guardActiveCalls=0.

**Postup:** Vytvoří token a vynuluje pouze počítadlo aktivních volání.

**Účinky:** Mění dvě static hodnoty; nemaže reálné guard klíče, breaker, secure cache, clock ani debugTypesReader.

**Chyby a meze:** Nemá catch a při souběhu by přepsal počítadlo. V tomto source-only bloku se nevykonává.

**Skutečné vazby:** VisibleForTesting šev; v aktuálním mobile/lib není produkční volání.

**Čas a souběh:** Synchronní reset bez await; neřeší rozběhnuté Futures ani instanční _uiIsolateReachable.

<a id="symbol-9164f419fc4eee8f"></a>
## HealthConnectService._isUiIsolate

`SYMBOL-9164f419fc4eee8f` · `method` · zdrojové řádky 338–354 · skutečná deklarace ř. 339

```dart
/// Projde jen tehdy, když jsme v isolate, kde žije `MainActivity` (UI).
  Future<bool> _isUiIsolate()
```

**Účel:** Ověří dosažitelnost vlastního nativního kanálu, aby plugin nebyl osloven z isolate bez jeho registrace.

**Vstupy:** Instanční nullable _uiIsolateReachable a invokeMethod\<bool>(isAvailable).

**Výstup:** Future\<bool>: cached hodnota, true po odpovědi i jiné chybě než MissingPluginException, false při MissingPluginException.

**Postup:** Nenull cache vrátí rovnou; jinak zavolá native availability a výsledek bool neinterpretuje jako dosažitelnost HC. MissingPlugin znamená nedosažitelný kanál.

**Účinky:** Jedno počáteční platformní volání a zápis instanční cache; debugPrint při nedosažitelnosti.

**Chyby a meze:** Kanálová chyba odlišná od MissingPlugin nastaví true; nejde o ověření HC instalace nebo bezpečnosti všech nativních operací.

**Skutečné vazby:** _guarded před jakýmkoli vstupem do chráněného těla; isAvailable a _readPermissionStatusUnguarded mohou cache při MissingPlugin nastavit false.

**Čas a souběh:** Cache nemá TTL, invalidaci při návratu ani vlastní single-flight. Dvě první souběžné kontroly mohou obě poslat dotaz.

<a id="symbol-307f8146842c43d9"></a>
## HealthConnectService._guarded

`SYMBOL-307f8146842c43d9` · `method` · zdrojové řádky 356–428 · skutečná deklarace ř. 358

```dart
/// Spustí [body] jen tehdy, když je bezpečné do Health Connectu vstoupit.
  /// Jinak vrátí [blocked] s důvodem. ⛔ Nikdy nevyhazuje.
  Future<T> _guarded<T>({
    required String op,
    required Future<T> Function() body,
    required T Function(String reason) blocked,
  })
```

**Účel:** Obalí HC operaci dosažitelností kanálu a persistovaným circuit breakerem podle nedokončených dřívějších běhů.

**Vstupy:** Op pro diagnostiku, async body, synchronní blocked(reason); UI kanál, clock(), SharedPreferences, static token/počet aktivních volání.

**Výstup:** Future\<T> z body nebo náhradní hodnota blocked. Výjimka může propagovat.

**Postup:** Ne-UI nebo nedostupné prefs→blocked; breakerUntil>nowMs→blocked. Inflight s cizím/chybějícím tokenem zvedne strike a odstraní staré značky; při strike>=2 nastaví šestihodinový breaker a strikes 0. Jinak zvýší počet aktivních volání, zapíše timestamp+token, await body, resetuje strikes; finally sníží counter a při posledním volání smaže obě inflight značky.

**Účinky:** Čte/mění globální prefs guardu a static počet volání; body může dělat další IO. Výsledky bool z prefs zápisů se nevyhodnocují.

**Chyby a meze:** Komentář „nikdy nevyhazuje“ není obecná garance: catch kryje jen získání prefs; chyby body, následných get/set/remove či finally mohou uniknout. Cleanup chyba může překrýt původní výsledek. Cizí značka je inference nedokončeného běhu, nikoli důkaz konkrétního nativního pádu.

**Skutečné vazby:** Plugin fallback isAvailable, _checkPermissionsUncached, fetchTodayData a historická fetchDayData.

**Čas a souběh:** Static token/counter sdílejí instance jen v jednom isolate; chráněná těla se neserializují. Future.wait dvojice není transakce. Žádný timeout body, kontrola účtu ani stáří inflight timestampu; breaker se řídí clock a přesnou > mezí.

<a id="symbol-d1986fadaf572e59"></a>
## HealthConnectService.isAvailable

`SYMBOL-d1986fadaf572e59` · `method` · zdrojové řádky 450–481 · skutečná deklarace ř. 451

```dart
/// Check if Health Connect is available on this device.
  Future<bool> isAvailable()
```

**Účel:** Zjistí dostupnost HC nativní cestou a při neúspěšné/neurčité odpovědi dovolí chráněný plugin fallback.

**Vstupy:** Native channel isAvailable; při fallbacku nový Health, configure a getHealthConnectSdkStatus.

**Výstup:** Future\<bool>, true jen pro native true nebo plugin sdkAvailable.

**Postup:** Nenull native bool vrátí přímo. MissingPlugin nastaví _uiIsolateReachable=false a vrátí false. Jinou chybu zaloguje nebo null nechá dojít do _guarded; blocked vrací false, pluginové tělo zachytí chybu a vrátí false.

**Účinky:** Platformní dotaz; fallback může konfigurací vstoupit do pluginu a měnit guard značky.

**Chyby a meze:** False nerozlišuje chybějící HC, MissingPlugin, breaker a pluginovou chybu. Native MainActivity při vlastním Throwable vrací false. Samotné guard/prefs chyby mohou uniknout mimo vnitřní plugin catch.

**Skutečné vazby:** GarminSetupPage._checkStatus, GarminDashboardPage._loadAll; _isUiIsolate používá stejnou native metodu samostatně.

**Čas a souběh:** Bez vlastní availability TTL či timeoutu; přímá native odpověď neprochází breakerem, fallback ano.

<a id="symbol-86fafa841bea63f3"></a>
## HealthConnectService.isAvailable.@blocked:1

`SYMBOL-86fafa841bea63f3` · `callback` · zdrojové řádky 467–467 · skutečná deklarace ř. 467

```dart
(_)
```

Stabilní callback role: `hc.availability.guard-blocked`.

**Účel:** Převede zablokovaný pluginový fallback dostupnosti na záporný výsledek.

**Vstupy:** Reason z _guarded; parametr _ se nepoužije.

**Výstup:** False.

**Postup:** Konstantní výraz bez dalšího dotazu.

**Účinky:** Žádné vlastní efekty.

**Chyby a meze:** Ztratí důvod blokace pro bool API; false samo nedokazuje neinstalovaný HC.

**Skutečné vazby:** IsAvailable při blocked fallbacku; role hc.availability.guard-blocked.

**Čas a souběh:** Synchronní callback; čas breakeru řešíguard.

<a id="symbol-614f7c8d4adda9bc"></a>
## HealthConnectService.isAvailable.@body:1

`SYMBOL-614f7c8d4adda9bc` · `callback` · zdrojové řádky 468–479 · skutečná deklarace ř. 468

```dart
()
```

Stabilní callback role: `hc.availability.plugin-fallback`.

**Účel:** Provede pluginový SDK fallback dostupnosti, když native cesta nedala nenull bool.

**Vstupy:** Bez argumentů; nový Health objekt.

**Výstup:** Future\<bool> status==sdkAvailable nebo false při zachycené chybě.

**Postup:** Configure→getHealthConnectSdkStatus→enum porovnání; catch debugPrint/false.

**Účinky:** Vstup do pluginové konfigurace a SDK dotazu; okolníguard obslouží značky.

**Chyby a meze:** Vlastní pluginové chyby zachytí. Není všeobecný catch okolních prefs/guard chyb.

**Skutečné vazby:** IsAvailable._guarded body; role hc.availability.plugin-fallback.

**Čas a souběh:** Awaituje dvě pluginové operace; beztimeoutu neboavailabilitycache.

<a id="symbol-a6de6005eb0f9895"></a>
## HealthConnectService.requestPermissions

`SYMBOL-a6de6005eb0f9895` · `method` · zdrojové řádky 483–532 · skutečná deklarace ř. 497

```dart
/// Vyvolá systémový dialog Health Connectu a pak **znovu přečte skutečný
  /// stav**.
  ///
  /// ⭐ Proč se nevěří výsledku dialogu: Android dialog VŮBEC neotevře, pokud
  /// je kterékoli žádané oprávnění „dvakrát odmítnuto" (USER_FIXED) — a přesto
  /// vrátí množinu už dřív udělených oprávnění. Původní `granted.isNotEmpty()`
  /// z toho dělalo „Oprávnění uděleno ✅", takže appka hlásila úspěch pokaždé,
  /// i když se nic nestalo, a při dalším otevření zase „Oprávnění potřeba".
  ///
  /// ⛔ Fallback na `health.requestAuthorization` je ZÁMĚRNĚ pryč: plugin má
  /// tutéž chybu („aspoň jedno = úspěch", `HealthPlugin.kt:284–296`), spouštěl
  /// druhý dialog po každém neúplném udělení a je to nechráněná nativní cesta
  /// (viz pojistka výš). Když se dialog nepodaří vyvolat, posíláme uživatele
  /// do nastavení Health Connectu — což je i oficiální doporučení Googlu.
  Future<HealthConnectRequestResult> requestPermissions()
```

**Účel:** Vyžádá nativní permission dialog a po něm znovu načte skutečný stav pro UI.

**Vstupy:** Žádné parametry; checkPermissions před/po, native requestPermissions vracející seznam nebo null.

**Výstup:** Future\<HealthConnectRequestResult> se stavem after, changed a dialogUnavailable.

**Postup:** Nejprve await before; nativní request má timeout 3min s null. Null/MissingPlugin/jiná native chyba nastaví dialogUnavailable, samotný obsah seznamu slouží jen debug výpisu. Potom await after; changed je after.granted.length>before.granted.length, nikoli rozdíl identit množin.

**Účinky:** Aktivně žádá Android dialog; obě kontroly mohou zapsat heartbeat bridge/guard. MissingPlugin mění instanční dosažitelnost.

**Chyby a meze:** Předchozí a následná checkPermissions jsou mimo native try/catch a mohou metodu ukončit výjimkou. Timeout nezruší nativní request. Stejný počet jiných skupin není changed; dialogUnavailable neříká, že se dialog nikdy fyzicky neukázal.

**Skutečné vazby:** GarminSetupPage._requestPermissions; nativní MainActivity žádá šest čtených skupin a Exercise navíc.

**Čas a souběh:** Tři minuty omezují jen čekání na native žádost, ne obě status kontroly či celou metodu. Nemá Dart busy zámek, native HC_BUSY ošetřuje další souběžný request.

<a id="symbol-205d5317a19ac0a3"></a>
## HealthConnectService.requestPermissions.@onTimeout:1

`SYMBOL-205d5317a19ac0a3` · `callback` · zdrojové řádky 507–507 · skutečná deklarace ř. 507

```dart
()
```

Stabilní callback role: `hc.permission.request-timeout`.

**Účel:** Ukončí čekání na native permission request po třech minutách neurčitou odpovědí.

**Vstupy:** Bez argumentů; Future.timeout tříminutového requestu.

**Výstup:** Null místo List<Object?>.

**Postup:** Konstantní null; nadřazenámetoda následně nastaví dialogUnavailable a znovu čte status.

**Účinky:** Žádné zrušení systémovéžádosti ani změna oprávnění.

**Chyby a meze:** Neříká, že uživatel odmítl nebo že se dialog neukázal. Podkladový Future dál může dokončit.

**Skutečné vazby:** RequestPermissions native timeout; role hc.permission.request-timeout.

**Čas a souběh:** Tři minuty jsou jen čekáníjednécesty, necelámetoda včetně before/after.

<a id="symbol-89c40be7420ad1bf"></a>
## HealthConnectService.openSettings

`SYMBOL-89c40be7420ad1bf` · `method` · zdrojové řádky 534–554 · skutečná deklarace ř. 536

```dart
/// Open Health Connect system settings directly.
  /// User can manually grant permissions there.
  Future<void> openSettings()
```

**Účel:** Pokusí se otevřít systémové nastavení HC a při nedostupném intentu stránku aplikace v Obchodě Play.

**Vstupy:** Pevné intent URI HEALTH_HOME_SETTINGS; záložní https Play Store package com.google.android.apps.healthdata.

**Výstup:** Future\<void>; návrat neobsahuje úspěch otevření ani změnu oprávnění.

**Postup:** CanLaunchUrl(intent) true→await launchUrl(intent); false→launchUrl(PlayStore, externalApplication). Celý pokus zachytí a jen loguje.

**Účinky:** Může předat řízení externí aplikaci nebo systémové stránce. Neuděluje oprávnění sám.

**Chyby a meze:** Návratový bool launchUrl ignoruje. Při launchUrl false po canLaunch true nezkusí Play Store. Catch neinformuje UI o neúspěchu.

**Skutečné vazby:** Tlačítko nastavení HC v GarminSetupPage; další permission ověření se dělá samostatným callerem.

**Čas a souběh:** Žádná vlastní kontrola po návratu, timeout ani debounce.

<a id="symbol-b38115896d71234f"></a>
## HealthConnectService.checkPermissions

`SYMBOL-b38115896d71234f` · `method` · zdrojové řádky 556–586 · skutečná deklarace ř. 574

```dart
/// ⭐ Kontrola oprávnění se třemi stavy a výčtem toho, CO chybí.
  ///
  /// Původní verze vracela `bool` a **jakoukoli chybu vydávala za „oprávnění
  /// nemáme"** (`catch → false`, `result ?? false`). Protože se ptáme hned při
  /// startu appky (dashboard), stačila jediná přechodná chyba (plugin ještě
  /// nezaregistrovaný, `configure()` si sahá pro `device_info`) a uživatel
  /// dostal výzvu „udělte znovu oprávnění", přestože měl v Health Connectu
  /// zaškrtnuté všechno.
  ///
  /// Nově: Android 14+ → náš nativní kanál, per-oprávnění, deterministicky.
  /// Cokoli jiného než odpověď systému ⇒ `unknown`, ⛔ nikdy `denied`.
  ///
  /// 🩺 2026-09-21 (B2-a): výsledek se navíc uloží do mostu pro provozní tep
  /// (`mh_hc_permissions_granted`, viz
  /// [MonitorHeartbeatReporter.cacheHealthConnectState]). Tohle je JEDINÉ
  /// místo, které stav zjišťuje — stejný vzor jako `AlarmDndService.refresh`
  /// → `cacheDndState`. Background isolát HC kanál nemá, čte jen ten klíč.
  /// Zápis je best-effort: když selže, výsledek kontroly se vrátí stejně.
  Future<HealthConnectPermissionStatus> checkPermissions()
```

**Účel:** Načte tri-state oprávnění a best effort dorovná HC položku mostu provozního tepu.

**Vstupy:** Žádné parametry; _checkPermissionsUncached a SharedPreferences pro reporter.

**Výstup:** Future\<HealthConnectPermissionStatus> se stejným statusem jako podkladové čtení.

**Postup:** Await status; v samostatném try získá prefs a cacheHealthConnectState(granted:status.heartbeatValue), potom status vrátí.

**Účinky:** Guard/native/plugin podle podkladové metody; aktualizace pouze HC klíče a společného času reporterové cache, null znamená odstranění klíče.

**Chyby a meze:** Chyba mostu je zachycena a status zůstane. Chyba podkladového guardu je před try a může uniknout. Nevytváří permission cache v této službě ani neodesílá tep na server.

**Skutečné vazby:** hasPermissions, requestPermissions před/po; Garmin setup/dashboard a BackgroundCgmService UI probe.

**Čas a souběh:** Každé volání zjišťuje stav znovu; bez permission TTL a vlastního timeoutu. Sonda callera může skončit po 5s, původní Future ale může později dorovnat most.

<a id="symbol-cc330424ea5142d1"></a>
## HealthConnectService._checkPermissionsUncached

`SYMBOL-cc330424ea5142d1` · `method` · zdrojové řádky 588–594 · skutečná deklarace ř. 588

```dart
Future<HealthConnectPermissionStatus> _checkPermissionsUncached()
```

**Účel:** Zajistí společný guard okolo skutečného čtení permission statusu.

**Vstupy:** Žádné parametry; _guarded s op checkPermissions.

**Výstup:** Future\<HealthConnectPermissionStatus> z _readPermissionStatusUnguarded nebo unknown(reason) při blocked.

**Postup:** Předá tear-off HealthConnectPermissionStatus.unknown jako blocked a _readPermissionStatusUnguarded jako body.

**Účinky:** Vlastní tělo jen deleguje; guard může měnit prefs a body volá platformu.

**Chyby a meze:** Nezachytí dodatečně chyby _guarded; ne všechny technické chyby se tedy nutně změní na unknown.

**Skutečné vazby:** Výhradně checkPermissions. Stejné unguarded čtení uvnitř denního fetch se používá bez vnořeného guardu.

**Čas a souběh:** Bez vlastní cache, časové meze nebo mutexu; guard token neznamená serializaci.

<a id="symbol-bb094103bd0c0d0c"></a>
## HealthConnectService._readPermissionStatusUnguarded

`SYMBOL-bb094103bd0c0d0c` · `method` · zdrojové řádky 596–645 · skutečná deklarace ř. 599

```dart
/// Samotný dotaz na oprávnění — ⚠️ BEZ pojistky, volat jen zevnitř
  /// [_guarded] (z [_checkPermissionsUncached] nebo z [_fetchDayUnguarded]).
  /// ⛔ Nikdy nevyhazuje; cokoli jiného než odpověď systému ⇒ `unknown`.
  Future<HealthConnectPermissionStatus> _readPermissionStatusUnguarded()
```

**Účel:** Přečte permission stav bez dalšího guardu: Android14+ nativně po skupinách, starší SDK přes hrubý plugin bool.

**Vstupy:** Native getGrantedPermissions; při přesném PlatformException.code HC_UNSUPPORTED_SDK Health.configure a hasPermissions(_types).

**Výstup:** Future status: nenull seznam→fromAndroidPermissions, null/chyba→unknown; starší bool→coarse.

**Postup:** Z native seznamu ponechá jen String a deduplikuje. MissingPlugin nastaví dosažitelnostfalse. Jiný PlatformException než unsupported vrátí unknown; pouze unsupported přejde do pluginu. Pluginnull a jeho výjimka jsou unknown.

**Účinky:** Čte platformu/plugin; může změnit _uiIsolateReachable a loguje diagnostiku. Sama nezapisuje heartbeat bridge.

**Chyby a meze:** Prázdný platný list znamená denied 0/6, null znamená unknown. Fallback nerozliší konkrétní chybějící skupiny. Chyby obou čtecích větví zachytává zde, ochranný obal kolem ní má samostatné meze.

**Skutečné vazby:** _checkPermissionsUncached jako chráněné body a _fetchDayUnguarded při ověřování READ_STEPS po načtení skupin.

**Čas a souběh:** Žádný vlastní timeout nebo permission TTL. Je určena pro volání uvnitř již zavedeného guardu, ne pro druhé vnořené počítadlo.

<a id="symbol-a18338037ff6187c"></a>
## HealthConnectService.hasPermissions

`SYMBOL-a18338037ff6187c` · `method` · zdrojové řádky 647–654 · skutečná deklarace ř. 653

```dart
/// ⚠️ Smí se z Health Connectu ZKUSIT číst?
  ///
  /// ⛔ NENÍ to „máme oprávnění" — při „nevíme" vrací `true` schválně:
  /// dotaz na data zadarmo neublíží (plugin typy bez oprávnění sám přeskočí)
  /// a je lepší přinést data než na základě nejistoty mlčet. Pro rozhodování
  /// o tom, co ukázat uživateli, se používá [checkPermissions].
  Future<bool> hasPermissions()
```

**Účel:** Poskytne historicky bool API pro rozhodnutí, zda se data smějí zkusit načíst.

**Vstupy:** Nový status z checkPermissions.

**Výstup:** Future\<bool> status.canAttemptRead, nikoli status.isGranted.

**Postup:** Await permission kontrola a okamžitá projekce: unknown i partial mohou vrátit true.

**Účinky:** Účinky checkPermissions včetně guardu a best effort heartbeat mostu.

**Chyby a meze:** True není důkaz plného oprávnění; chybějící grant pro jednu skupinu se může projevit prázdnou odpovědí. Propaguje chybu předané kontroly.

**Skutečné vazby:** DashboardBloc._loadHRTimeline před čtením cache nebo dnešního fetch.

**Čas a souběh:** Bez vlastního čekacího limitu, memoizace nebo nové policy nad podkladovým statusem.

<a id="symbol-7ae1089863b9b7e3"></a>
## HealthConnectService.fetchTodayData

`SYMBOL-7ae1089863b9b7e3` · `method` · zdrojové řádky 656–672 · skutečná deklarace ř. 662

```dart
/// M138a: Fetch today's health data with correct time ranges per type.
  ///
  /// ⚠️ Tohle je JEDINÉ místo, kde se pořád vstupuje do nativní části balíčku
  /// `health` — proto jde přes pojistku (viz komentář u `_guarded`). Když je
  /// pojistka zavřená, vrátí se poslední známá data z cache, ⛔ do Health
  /// Connectu se nesahá.
  Future<HealthConnectData?> fetchTodayData()
```

**Účel:** Pokusí se načíst dnešní den přes guard a při null výsledku nabídne secure cache.

**Vstupy:** Žádné parametry; _startOfToday z clock, _fetchDayUnguarded(isToday:true), getCachedData.

**Výstup:** Future<HealthConnectData?>: nový/částečný výsledek nebo přijatelná cache, jinak null.

**Postup:** _guarded body načítá dnešek; blocked jen loguje a vrátí null. Potom fresh??await getCachedData. Vnitřní fetch může cache vrátit sám, takže nemusí jít o nový read.

**Účinky:** HC čtení a při úspěchu cache zápis; guard a prefs preference. Samotná metoda neposílá denní souhrn na server.

**Chyby a meze:** Nenull výsledek nenese flag fresh/cache; cache nemá kontrolu vůči dnešnímu datu. Guard nebo secure storage read chyby mohou propagovat; null fallback se neuplatní při výjimce guardu.

**Skutečné vazby:** GarminSetupPage po requestu, GarminDashboardPage init/refresh, DashboardBloc fallback; fetchDayData pro dnešek a budoucnost.

**Čas a souběh:** Žádný vlastní poller ani timeout. Dnešní půlnoc a konec se mohou získat v různých clock okamžicích, čtení skupin je postupné.

<a id="symbol-1ae0f94870f6acce"></a>
## HealthConnectService.fetchTodayData.@blocked:1

`SYMBOL-1ae0f94870f6acce` · `callback` · zdrojové řádky 665–668 · skutečná deklarace ř. 665

```dart
(reason)
```

Stabilní callback role: `hc.today.guard-blocked`.

**Účel:** Vrátí prázdný výsledek chráněného dnešního čtení při blokaci.

**Vstupy:** String reason od guardu.

**Výstup:** Null pro HealthConnectData?.

**Postup:** Zaloguje důvod a vrátí null; vnější fetchTodayData pak může číst cache.

**Účinky:** Pouze debugPrint.

**Chyby a meze:** Null není prokázaný den bez měření a neznamená, že cache neexistuje.

**Skutečné vazby:** FetchTodayData._guarded blocked; role hc.today.guard-blocked.

**Čas a souběh:** Synchronní; neposouvá čas cache ani breaker.

<a id="symbol-9197abc6a2d824ac"></a>
## HealthConnectService.fetchTodayData.@body:1

`SYMBOL-9197abc6a2d824ac` · `callback` · zdrojové řádky 669–669 · skutečná deklarace ř. 669

```dart
()
```

Stabilní callback role: `hc.today.read-day`.

**Účel:** Naváže chráněnou dnešní operaci na společné denní čtení.

**Vstupy:** Bez argumentů; _startOfToday odclock při spuštěníbody.

**Výstup:** Future<HealthConnectData?> z _fetchDayUnguarded(isToday:true).

**Postup:** Určí dnešní půlnoc a přímo předá future společného fetch.

**Účinky:** Účinky čtecí metody včetně dnešní cache, nikoli vlastní upload.

**Chyby a meze:** Nemá další catch; fallback řešíspolečný fetch a vnější metoda, chyba guardu je oddělená.

**Skutečné vazby:** FetchTodayData._guarded body; role hc.today.read-day.

**Čas a souběh:** Datum se určí až po průchodu guardem; není vlastní snapshot sdílený s ostatními voláními.

<a id="symbol-239a38909375681f"></a>
## HealthConnectService._startOfToday

`SYMBOL-239a38909375681f` · `method` · zdrojové řádky 674–678 · skutečná deklarace ř. 675

```dart
/// Začátek DNEŠNÍHO dne v lokální zóně. Přes [clock], ať jde testovat.
  DateTime _startOfToday()
```

**Účel:** Odvodí místní kalendářní půlnoc pro aktuální den čtecí služby.

**Vstupy:** Static clock(), produkčně DateTime.now.

**Výstup:** DateTime(now.year, now.month, now.day).

**Postup:** Vezme kalendářní složky clock a vytvoří lokální DateTime bez hodin.

**Účinky:** Pouze čte čas.

**Chyby a meze:** Neprovádí převod do pacientského serverového pásma. Při podstrčeném UTC clock používá jeho složky k vytvoření lokálního data.

**Skutečné vazby:** fetchTodayData body a fetchDayData pro porovnání historického dne.

**Čas a souběh:** Žádná cache; při přechodu půlnoci může další volání dát jiný den. Kalendářní konstrukce respektuje lokální časové pásmo.

<a id="symbol-ee692f14ef1a4cdb"></a>
## HealthConnectService.fetchDayData

`SYMBOL-ee692f14ef1a4cdb` · `method` · zdrojové řádky 680–702 · skutečná deklarace ř. 691

```dart
/// ⭐ Načte JEDEN KONKRÉTNÍ (už uzavřený) DEN — 00:00 až 24:00 lokálně.
  ///
  /// PROČ to existuje (2026-09-07): [fetchTodayData] umí VÝHRADNĚ dnešek, takže
  /// den, kdy uživatel appku neotevřel, na server nikdy nedorazil a v datech
  /// zůstala díra. Doplňování mezer potřebuje umět říct „a teď mi dej pátek".
  ///
  /// ⛔ CACHE SE TÝKÁ VÝHRADNĚ DNEŠKA. U minulého dne se ani nečte (vrátila by
  /// dnešek jako včerejšek), ani nezapisuje (přepsala by dnešek starým dnem).
  /// Když se den načíst nepodaří, vrací `null` — ⛔ NIKDY náhradní data.
  ///
  /// Datum v budoucnosti nebo dnešek → chová se jako [fetchTodayData].
  Future<HealthConnectData?> fetchDayData(DateTime day)
```

**Účel:** Načte konkrétní uzavřený místní den pro doplnění historie, s oddělením od dnešní cache.

**Vstupy:** DateTime day; používá pouze year/month/day a vlastní _startOfToday.

**Výstup:** Future<HealthConnectData?>; historická chyba/guardblocked→null, dnešek či budoucnost→fetchTodayData.

**Postup:** Normalizuje day na místní půlnoc; pokud není před dnešní půlnocí, deleguje dnešek. Jinak _guarded body zavolá _fetchDayUnguarded(dayStart, isToday:false).

**Účinky:** Historické HC čtení a guard; vlastní větev secure cache nečte ani nezapisuje.

**Chyby a meze:** Budoucí datum neodmítne, nýbrž nahradí dneškem. Vstup s jiným pásmem nepřevádí podle instantu, používá jeho kalendářní složky. Technická guard chyba může uniknout.

**Skutečné vazby:** Injection předává tear-off HealthConnectForegroundSync.fetchDay pro dnešek a nejvýše týden zpětného doplnění.

**Čas a souběh:** Historický konec je kalendářní další půlnoc, nikoli +24h. Metoda sama nestanoví počet dní, retry, marker ani interval doplnění; to řeší foreground caller.

<a id="symbol-60b68b634a696daa"></a>
## HealthConnectService.fetchDayData.@blocked:1

`SYMBOL-60b68b634a696daa` · `callback` · zdrojové řádky 696–699 · skutečná deklarace ř. 696

```dart
(reason)
```

Stabilní callback role: `hc.history.guard-blocked`.

**Účel:** Zachová prázdný výsledek historického dne při guard blokaci.

**Vstupy:** Reason a uzavřený dayStart.

**Výstup:** Null pro HealthConnectData?.

**Postup:** DebugPrint s konkrétním dnem a důvodem, return null.

**Účinky:** Jen diagnostika, žádná cache.

**Chyby a meze:** Nenahrazuje historický den dnešní cache; není potvrzení úspěšného prázdného čtení.

**Skutečné vazby:** Historická fetchDayData._guarded blocked; role hc.history.guard-blocked.

**Čas a souběh:** Synchronní výsledek bez nového razítka; retry/marker řídíforeground caller.

<a id="symbol-fc8a674603bc7883"></a>
## HealthConnectService.fetchDayData.@body:1

`SYMBOL-fc8a674603bc7883` · `callback` · zdrojové řádky 700–700 · skutečná deklarace ř. 700

```dart
()
```

Stabilní callback role: `hc.history.read-day`.

**Účel:** Předá historický místní den společnému fetch bez dnešní cache.

**Vstupy:** Zachycený dayStart z fetchDayData.

**Výstup:** Future<HealthConnectData?> s isToday:false.

**Postup:** Jednoduše volá _fetchDayUnguarded(dayStart, isToday:false).

**Účinky:** Čtení HC a parser závislosti; žádný vlastnícache/upload.

**Chyby a meze:** Chyba dne se ve vnitřním fetch běžně změní na null; callback sám nic nezachytává.

**Skutečné vazby:** FetchDayData._guarded body; role hc.history.read-day.

**Čas a souběh:** Den zůstává zachycený i při půlnoci; končí následující kalendářní půlnocí.

<a id="symbol-adc780ec46700586"></a>
## HealthConnectService._fetchDayUnguarded

`SYMBOL-adc780ec46700586` · `method` · zdrojové řádky 704–846 · skutečná deklarace ř. 707

```dart
/// [dayStart] = půlnoc požadovaného dne v lokální zóně.
  /// [isToday] rozhoduje o dvou věcech, a jen o nich: kde okno končí (teď vs.
  /// půlnoc) a jestli se sahá na cache.
  Future<HealthConnectData?> _fetchDayUnguarded(
    DateTime dayStart, {
    required bool isToday,
  })
```

**Účel:** Provede šest skupin HC čtení, deduplikaci, stavbu HR řady a agregaci jednoho dne uvnitř již zavedeného guardu.

**Vstupy:** DayStart a povinný isToday; optional static debugTypesReader místo Health.configure/read; prefs priority a druhé unguarded permission čtení pro kroky.

**Výstup:** Future HealthConnectData? včetně částečných readFailed metadat; při všech selháních nebo celkové chybě dnes cache, historicky null.

**Postup:** Denní okno je půlnoc→clock dnes nebo příští kalendářní půlnoc historie; spánek je předchozí den 18→zvolený den 14 i když dnes 14 ještě nenastalo. Postupně čte steps, sleep 4 typy, HR, RHR, SpO2, cal. Šest failure→fallback. Plugin bitové duplicity odstraní; HR/SpO2 navíc instantdedup. HR timeline HEART_RATE, toInt, starttimestamp, sortASC. Teprve potom prefs/READ_STEPS status a parseData; pouze isToday ukládá cache.

**Účinky:** Native/plugin čtení všech skupin před preference filtrem, prefs čtení, debug výpisy a secure cache dnes. Debug reader přeskočí configure, nikoli okolní guard/permission logiku.

**Chyby a meze:** Chyba skupiny se zaznamená a ostatní pokračují; široký catch kryje konfiguraci, cast, prefs, parser i cache write. Cachewrite chyba tak může zahodit jinak vypočtený nový výsledek ve prospěch fallbacku. Chyba storage ve fallbacku může uniknout. Neověřuje fyziologický rozsah, finite hodnoty nebo účet.

**Skutečné vazby:** Jen fetchTodayData a historická fetchDayData uvnitř _guarded. ParseData není externí čtení ani stream.

**Čas a souběh:** Skupiny se čtou sériově, nikoli ve společné transakci; odhad data není atomický s midnight rollover. Historie nemá fallback na dnešní data; cache se může vrátit pouze větvi isToday. Žádné vlastní native read timeouty.

<a id="symbol-a870e8b4feb69f15"></a>
## HealthConnectService._fetchDayUnguarded.@where:1

`SYMBOL-a870e8b4feb69f15` · `callback` · zdrojové řádky 808–808 · skutečná deklarace ř. 808

```dart
(p)
```

Stabilní callback role: `hc.timeline.only-heart-rate`.

**Účel:** Ponechá v grafové tepové řadě jen běžný HEART_RATE typ.

**Vstupy:** Jeden deduplikovaný HealthDataPoint p ze společné HR/RHR sady.

**Výstup:** Bool p.type==HealthDataType.HEART_RATE.

**Postup:** Přímé enum porovnání; RESTING_HEART_RATE nevstupuje do timeline.

**Účinky:** Žádné účinky.

**Chyby a meze:** Filtruje pouze typ; neověřuje hodnotu, rozsah bpm ani čerstvost.

**Skutečné vazby:** HR timeline.where v _fetchDayUnguarded; role hc.timeline.only-heart-rate.

**Čas a souběh:** Synchronní před map a vzestupným sort.

<a id="symbol-22692edd153b55ad"></a>
## HealthConnectService._fetchDayUnguarded.@map:1

`SYMBOL-22692edd153b55ad` · `callback` · zdrojové řádky 809–814 · skutečná deklarace ř. 809

```dart
(p)
```

Stabilní callback role: `hc.timeline.numeric-point`.

**Účel:** Převede jeden vybraný tepový bod na model HRDataPoint pro graf a upload.

**Vstupy:** HEART_RATE HealthDataPoint p po where.

**Výstup:** HRDataPoint(timestamp:p.dateFrom, heartRate:numericValue.toInt(), source:p.sourceName).

**Postup:** Provede NumericHealthValue cast, toInt a přenese začátek a sourceName; zóna se zde nemění.

**Účinky:** Alokuje nový model.

**Chyby a meze:** Cast nebo převod nonfinite čísla může vyhodit; bez místníbpmvalidace. Široký catch fetch pak volí cache/null.

**Skutečné vazby:** HR timeline.map před sort; role hc.timeline.numeric-point.

**Čas a souběh:** Synchronní; čas je originální dateFrom, ne čas stahování; UTC serializaci dělá až toJson.

<a id="symbol-a82282e26f6cddc2"></a>
## HealthConnectService._fetchDayUnguarded.@sort:1

`SYMBOL-a82282e26f6cddc2` · `callback` · zdrojové řádky 816–816 · skutečná deklarace ř. 816

```dart
(a, b)
```

Stabilní callback role: `hc.timeline.ascending-timestamp`.

**Účel:** Seřadí vytvořenou tepovou řadu od nejstaršího bodu.

**Vstupy:** Dva HRDataPoint a, b.

**Výstup:** Int a.timestamp.compareTo(b.timestamp).

**Postup:** Přímé DateTime porovnání; neporovnává source nebo hodnotu.

**Účinky:** Callback sám nemění data; List.sort mění nově sestavený seznam.

**Chyby a meze:** Neprovádí další dedup ani validaci; stejné časy vracejí 0.

**Skutečné vazby:** HR timeline sort v _fetchDayUnguarded; role hc.timeline.ascending-timestamp.

**Čas a souběh:** Časové řazení instants, bez zónydaybucket nebo jittertolerance.

<a id="symbol-e081e8b91fc1cc2a"></a>
## HealthConnectService._readGroup

`SYMBOL-e081e8b91fc1cc2a` · `method` · zdrojové řádky 848–868 · skutečná deklarace ř. 853

```dart
/// ⭐ PA-P2: přečte JEDNU skupinu typů. Selhání (výjimka z nativní vrstvy,
  /// typicky `PlatformException(HEALTH_CONNECT_NATIVE)`) ⇒ skupina do
  /// [failed] a prázdný seznam, ⛔ ale ten prázdný seznam NENÍ „nic nebylo" —
  /// `parseData` podle [failed] nechá hodnoty `null` (neznámo), ⛔ nikdy 0.
  /// ⛔ Nikdy nevyhazuje.
  Future<List<HealthDataPoint>> _readGroup(
    HcTypesReader read,
    HcReadGroup group,
    Set<HcReadGroup> failed, {
    required DateTime from,
    required DateTime to,
    required List<HealthDataType> types,
  })
```

**Účel:** Izoluje chybu čtení jedné skupiny od zbývajících metrik dne.

**Vstupy:** Read callback, HcReadGroup group, mutable failed set, from/to a přesný seznam typů.

**Výstup:** Future seznam bodů; při výjimce prázdný konstantní seznam a group přidaná do failed.

**Postup:** Await read(types, startTime:from, endTime:to). Catch zaloguje, failed.add(group), vrátí []. Úspěšný prázdný seznam failure nepřidává.

**Účinky:** Mutuje předanou failure sadu a loguje; vlastní reader vykoná native nebo testovací čtení.

**Chyby a meze:** Rozlišuje výjimku a úspěšné prázdno. Plugin bez oprávnění může vrátit úspěšné prázdno; u kroků se proto oprávnění ověřuje ještě zvlášť. Čtyři typy spánku tvoří jedinou skupinu: chyba jednoho z jejich postupných čtení může zahodit celou její odpověď.

**Skutečné vazby:** _fetchDayUnguarded šestkrát s novou mutable sadou pro každý fetch.

**Čas a souběh:** Bez timeoutu/retry; čtení skupin je awaitované postupně. Sada se připojí výsledku až parserem přes hcWithReadFailures.

<a id="symbol-4b65a08ea78df7d3"></a>
## HealthConnectService.parseData

`SYMBOL-4b65a08ea78df7d3` · `method` · zdrojové řádky 870–1080 · skutečná deklarace ř. 878

```dart
/// M138a+M145b: Parse fetched data with correct sleep logic + source filtering.
  ///
  /// ⚠️ 18. 9. 2026 ZVEŘEJNĚNO POUZE KVŮLI TESTŮM (`@visibleForTesting`).
  /// Produkční kód ji volá z jediného místa — `_fetchDayUnguarded` výš. Bez
  /// toho se ⭐ „nula kroků je naměřená hodnota" nedá ověřit jinak než živým
  /// Health Connectem na telefonu, a přesně proto ta větev vyšla v 1.9.0+15
  /// ⛔ bez jediného testu. Chování metody se ⛔ NEMĚNÍ.
  @visibleForTesting
  HealthConnectData parseData({
    required List<HealthDataPoint> steps,
    required List<HealthDataPoint> sleep,
    required List<HealthDataPoint> hr,
    required List<HealthDataPoint> spo2,
    required List<HealthDataPoint> cal,
    required DateTime date,
    List<HRDataPoint> hrTimeline = const [],
    SharedPreferences? prefs,
    // ⚠️ Výchozí `true` jen kvůli starším testům „nuly kroků" (volají parser
    // bez oprávnění). Produkce (`_fetchDayUnguarded`) ho předává VŽDY
    // výslovně podle skutečného stavu READ_STEPS.
    bool stepsReadGranted = true,
    // ⭐ PA-P2: skupiny, jejichž čtení SELHALO (ne „nic nebylo"). Výsledek
    // je nese dál (`hcReadFailures`), foreground sync podle nich drží marker.
    Set<HcReadGroup> readFailed = const <HcReadGroup>{},
  })
```

**Účel:** Sestaví denní souhrn z již načtených a produkční cestou deduplikovaných skupin; odliší známou nulu kroků od neznáma a zachová částečné selhání.

**Vstupy:** Povinné steps/sleep/hr/spo2/cal seznamy HealthDataPoint a date; hrTimeline default[], prefs defaultnull, stepsReadGranted defaulttrue pro starší izolované vstupy, readFailed defaultprázdná sada.

**Výstup:** HealthConnectData se steps, spánkem v sekundách, RHR/HR v celočíselném bpm, průměrem SpO2, kaloriemi, zdroji a původní timeline; readFailed je polem vrácené kopie modelu z hcWithReadFailures/withReadFailed.

**Postup:** Zdroje sbírá jen z steps/sleep/hr, bez trim a bez vítězné provenance. Garmin preference potlačí steps a HR průměry a calories; sleep/SpO2/timeline ne. Steps je proporční nepřekryvový zaokrouhlený součet; selhání kroků→null, kladný součet→číslo, jinak 0 jen pokud neGarmin+READ_STEPS+bezfailure a nějaké steps/hr/timeline, jinaknull. Spánkové fáze DEEP/REM/LIGHT sdílejí prioritní coverage; celkovýspánek má druhé sjednocení ASLEEP+fází. HR/RHR rozdělené bodové průměry round, SpO2 bodový průměr bezround. Nulové/nekladné calories a spánkové části→null. Připojí failuremetadata.

**Účinky:** Čte preference ze zadaného prefs, debugPrint a vrátí kopii sestaveného modelu s readFailed; původní mezivýsledek nemutuje. Systém ani HTTP nevolá.

**Chyby a meze:** Bez vlastního catch. NumericHealthValue cast, round nekonečné/NaN hodnoty nebo chybné datové objekty mohou vyhodit. Datum ani rozsahy/vzorkovéjednotky nevaliduje a seznamy znovu neřeže časovým oknem. U jiných failed skupin spoléhá na prázdnéprodukční vstupy, neprovádí univerzální nulování každého předaného pole. Nula kroků je vlastní inference aplikace, nikoli potvrzení fyzické nehybnosti.

**Skutečné vazby:** Jediný produkční caller _fetchDayUnguarded po šesti čteních. Veřejnost a defaultstepsReadGranted slouží i izolovaným stávajícím podkladům; zde se nevykonávají.

**Čas a souběh:** Synchronní parser bez vlastního now, timeoutu, cache či účtu; date jen přebírá. Timeline si ponechá jako referenci. Pole readFailed není součást modelového JSON/cache, takže deserializace vrátí prázdnou výchozí sadu, která není důkazem kompletního čtení.

<a id="symbol-4eeeae76e4375801"></a>
## HealthConnectService.parseData.addSources

`SYMBOL-4eeeae76e4375801` · `function` · zdrojové řádky 896–900 · skutečná deklarace ř. 896

```dart
void addSources(List<HealthDataPoint> pts)
```

**Účel:** Přidá názvy nalezených zdrojů jedné skupiny do denního seznamu provenance.

**Vstupy:** List\<HealthDataPoint> pts a uzavřená lokální Set\<String> sources.

**Výstup:** Void; do sources přibudou neprázdná sourceName.

**Postup:** Projde body a pokud sourceName.isNotEmpty, přidá řetězec doSet. Nezkracuje mezery a nedělá abecední řazení.

**Účinky:** Mění jen lokální sadu parseru; nevykoná preference ani síť.

**Chyby a meze:** Názvy neříkají, která data po dedupu či potlačení preference opravdu vyhrála. Samostatné SpO2/cal skupiny se tímto helperem v parseru neprocházejí.

**Skutečné vazby:** ParseData jej třikrát volá pro steps, sleep a hr; výsledné sources.toList() vloží do modelu.

**Čas a souběh:** Synchronní průchod; pořadí první přítomnosti v těchto třech skupinách určuje pořadí výsledných zdrojů.

<a id="symbol-5c6ead9d71161267"></a>
## HealthConnectService.parseData.@where:1

`SYMBOL-5c6ead9d71161267` · `callback` · zdrojové řádky 978–978 · skutečná deklarace ř. 978

```dart
(s)
```

Stabilní callback role: `hc.sleep.only-phase`.

**Účel:** Vybere jen konkrétní spánkové fáze pro sdílenou phaseCoverage.

**Vstupy:** HealthDataPoint s ze sleep.

**Výstup:** Bool _isSleepPhase(s.type).

**Postup:** Deleguje klasifikaci DEEP/REM/LIGHT; ASLEEP se vyloučí z množiny fází.

**Účinky:** Žádné efekty.

**Chyby a meze:** Neříká, zda interval je validní nebo zda pokrývá noc; timewindow se zde neřeže.

**Skutečné vazby:** ParseData phasesOnly.where; role hc.sleep.only-phase.

**Čas a souběh:** Synchronní; pozdější prioritizace acoverage řešípřekryvy.

<a id="symbol-74652c2f22b39dd4"></a>
## HealthConnectService.parseData.@reduce:1

`SYMBOL-74652c2f22b39dd4` · `callback` · zdrojové řádky 1023–1023 · skutečná deklarace ř. 1023

```dart
(a, b)
```

Stabilní callback role: `hc.resting-heart-rate.sum`.

**Účel:** Sečte numerické klidové tepové hodnoty pro jejich bodový průměr.

**Vstupy:** Dvě num a, b z restingHrValues.

**Výstup:** Num a+b.

**Postup:** Pouze součet; dělení počtem a round dělá vnější výraz.

**Účinky:** Žádné účinky.

**Chyby a meze:** Nevyřazuje NaN/Infinity/nefyziologické hodnoty. Reduce se volá jen při neprázdném seznamu, tedy prázdno řeší vnější ternární větev.

**Skutečné vazby:** ParseData restingHrValues.reduce; role hc.resting-heart-rate.sum.

**Čas a souběh:** Synchronní, bodový součet bez časových vah.

<a id="symbol-508f3aa1d0c1493c"></a>
## HealthConnectService.parseData.@reduce:2

`SYMBOL-508f3aa1d0c1493c` · `callback` · zdrojové řádky 1025–1025 · skutečná deklarace ř. 1025

```dart
(a, b)
```

Stabilní callback role: `hc.heart-rate.sum`.

**Účel:** Sečte běžné tepové hodnoty pro denní bodový průměr.

**Vstupy:** Dvě num a, b z hrValues.

**Výstup:** Num a+b.

**Postup:** Součetbezprůměrování; vně se dělí hrValues.length a round.

**Účinky:** Žádné účinky.

**Chyby a meze:** Žádná kontrola rozsahu nebo konečnosti ani časové váhy. Prázdnou řadu před reduce zachytí vnější větev.

**Skutečné vazby:** ParseData hrValues.reduce; role hc.heart-rate.sum.

**Čas a souběh:** Synchronní; nejde o časově vážený průměr pokrytí dne.

<a id="symbol-3405130cf6653010"></a>
## HealthConnectService.parseData.@map:1

`SYMBOL-3405130cf6653010` · `callback` · zdrojové řádky 1033–1033 · skutečná deklarace ř. 1033

```dart
(s)
```

Stabilní callback role: `hc.spo2.numeric-value`.

**Účel:** Vytáhne numerické hodnoty saturace pro průměr.

**Vstupy:** HealthDataPoint s ze spo2.

**Výstup:** NumericHealthValue.numericValue jako num.

**Postup:** Přímý cast s.value na NumericHealthValue a čtení číselné hodnoty.

**Účinky:** Bez efektů mimo projekci seznamu.

**Chyby a meze:** Cast může vyhodit; není škálování ani převod jednotek, limit nebo finite filtr.

**Skutečné vazby:** ParseData spo2.map; role hc.spo2.numeric-value.

**Čas a souběh:** Synchronní; vzorky neváží délkou intervalu.

<a id="symbol-55e5b8cf507e84d6"></a>
## HealthConnectService.parseData.@reduce:3

`SYMBOL-55e5b8cf507e84d6` · `callback` · zdrojové řádky 1036–1036 · skutečná deklarace ř. 1036

```dart
(a, b)
```

Stabilní callback role: `hc.spo2.sum`.

**Účel:** Sečte numerické SpO2 hodnoty pro obyčejný bodový průměr.

**Vstupy:** Dvě num a, b ze spo2Values.

**Výstup:** Num a+b.

**Postup:** Vnější výraz dělí součet počtem bez round; prázdná řada vrátí modelový údaj null před reduce.

**Účinky:** Žádné účinky.

**Chyby a meze:** Neprovádí validaci jednotek nebo finite hodnot. Není párování s jiným zdrojem ve stejné minutě.

**Skutečné vazby:** ParseData spo2Values.reduce; role hc.spo2.sum.

**Čas a souběh:** Synchronní; v produkci již po přesném instant dedupu, žádné dalšíčasové váhy.

<a id="symbol-e468cc3d89684a43"></a>
## HealthConnectService.parseData.@map:2

`SYMBOL-e468cc3d89684a43` · `callback` · zdrojové řádky 1077–1077 · skutečná deklarace ř. 1077

```dart
(g)
```

Stabilní callback role: `hc.failed-group.name`.

**Účel:** Získá názvy selhaných čtecích skupin pro diagnostický výpis neúplného dne.

**Vstupy:** HcReadGroup g při iteraci readFailed.

**Výstup:** String g.name.

**Postup:** Přímá enumname projekce; join dělá vnější debug výraz.

**Účinky:** Callback sám neloguje; připravuje text.

**Chyby a meze:** Nemění modelové nully ani failuremetadata; úspěšné logování není důkaz opravy dne.

**Skutečné vazby:** ParseData faileddebug map; role hc.failed-group.name.

**Čas a souběh:** Synchronní, po sestavení modelu; pořadí podle failure sady.

<a id="symbol-dc4563b1a753843a"></a>
## HealthConnectService.denMaNejakouHodnotu

`SYMBOL-dc4563b1a753843a` · `method` · zdrojové řádky 1084–1096 · skutečná deklarace ř. 1086 (HEAD `87bf6015`)

```dart
static bool denMaNejakouHodnotu(HealthConnectData d)
```

**Účel:** Rozhodne, zda denní model nese aspoň jednu naměřenou hodnotu, než ho syncDailyToServer odešle. Přibyla po starším APK 1.41.0+55, které ji nemá (N19, [v původní evidenci run5 nevydáno](../../zmeny/vydani.md#run5-nenasazeno)); je poprvé ve vydaném APK 1.42.0+56, i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026.

**Vstupy:** HealthConnectData d.

**Výstup:** bool true při nenull steps, restingHeartRate, avgHeartRate, avgSpo2, calories, kterémkoli ze čtyř spánkových polí nebo neprázdné hrTimeline. Nula je hodnota, null ne.

**Postup:** Statická arrow funkce s OR týchž deseti podmínek jako [`hcDayHasAnyMeasurement`](health-connect-popredi.md#symbol-0fc8a906b2c33366).

**Účinky:** Žádné.

**Chyby a meze:** Je to kopie seznamu polí, nikoli volání; shodu obou funkcí deklaruje jen komentář. Neprázdná hrTimeline stačí, i když ji denní POST nepřenáší, takže den jen s řadou tepu odešle souhrn se samými null.

**Skutečné vazby:** Volá ji jen syncDailyToServer.

**Čas a souběh:** Synchronní, bez stavu a hodin.

<a id="symbol-418996acd7eb7772"></a>
## HealthConnectService.syncDailyToServer

`SYMBOL-418996acd7eb7772` · `method` · zdrojové řádky 1098–1136 · skutečná deklarace ř. 1102 (HEAD `87bf6015`)

```dart
/// M138b: Sync daily HC data to backend (non-blocking).
  Future<bool> syncDailyToServer(HealthConnectData data, Dio backendDio)
```

**Účel:** Odešle předaný denní HC souhrn přes autentizaci a nastavení předaného Dio.

**Vstupy:** HealthConnectData data a Dio backendDio; date z data, nullable denní metriky, zdroje.

**Výstup:** `Future<bool>`: true po dokončeném await post, false po zachycené výjimce. V současném kódu repozitáře také false bez HTTP, když den nemá jedinou hodnotu podle denMaNejakouHodnotu; volající oba druhy false nerozliší.

**Postup:** V současném kódu repozitáře (N19, [v původní evidenci run5 nevydáno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026) nejdříve vrátí false bez požadavku, pokud model nemá jedinou hodnotu; starší APK 1.41.0+55 tuto kontrolu nemá. Jinak sestaví YYYY-MM-DD z data.date bez dalšího převodu zóny. POST /api/v1/health-connect/daily obsahuje kroky, spánek/fáze, HR/RHR, SpO2, kalorie, zdroje spojené čárkou a source=health_connect. Odpověďní body nečte, takže serverové `saved` a `empty` nerozliší.

**Účinky:** HTTP požadavek a debug výpis. Nedělá vlastní místní frontu, cache ani označení dne jako odeslaného.

**Chyby a meze:** Žádná místní finite/rozsahová validace. Catch vrátífalse i po případném serverový commit následovaném response chybou. True znamená Dio post bezvýjimky, ne kontrolu jednotlivých metrik. Server má consent/auth a denní COALESCE upsert; to není algoritmus této metody.

**Skutečné vazby:** Injection uploadDaily callback pro foregroundsync; GarminDashboardPage při prvním fetch a refresh. Čekání či unawaited rozhoduje caller. Garmin stránka návratovou hodnotu nečte; ruční obnova při prázdném dni jen neodešle souhrn a serverový denní přehled načte stejně. Foreground synchronizace prázdný den odfiltruje už sama.

**Čas a souběh:** Metoda awaituje request navzdory komentáři non-blocking. Nemá vlastní timeout, retry, throttle, účetní epoch nebo kontrolu změny uživatele; použije aktuální předané Dio.

<a id="symbol-6141fe354b233558"></a>
## HealthConnectService.syncHRTimelineToServer

`SYMBOL-6141fe354b233558` · `method` · zdrojové řádky 1138–1164 · skutečná deklarace ř. 1118

```dart
/// M139: Sync HR timeline points to backend (non-blocking).
  Future<bool> syncHRTimelineToServer(
      List<HRDataPoint> points, Dio backendDio,)
```

**Účel:** Odešle předané tepové body jedním batch requestem; samotná metoda nedělí velkou řadu.

**Vstupy:** List\<HRDataPoint> points a Dio backendDio.

**Výstup:** Future\<bool>; prázdná řada true bezHTTP, jinak true po dokončení post, false na zachycenou chybu.

**Postup:** Z reálného DateTime.now sestaví dnešní YYYY-MM-DD i pro historické body. POST /api/v1/health-connect/heart-rate-batch vloží points.map(toJson).toList(). HRDataPoint.toJson serializuje každé timestamp doUTC; server ukládá podle bodovýchčasů, datum tohoto payloadu v aktuálním save_hr_batch nepoužívá.

**Účinky:** Jediný HTTP request pro celý vstup a debug výpis; žádná místní cache ani ack každéhobodu.

**Chyby a meze:** Nemá vlastní strop 2000, sort, dedup, rozsah 20–300 bpm, epoch nebo parse saved/skipped/conflicts. Přes 2000 body server schema odmítá; foreground caller stránkuje, přímý UI caller ne. True může znamenat všechny body přeskočené; chyba neprokazuje neprovedený commit.

**Skutečné vazby:** ForegroundSync uploadHr callback dostává dávky nejvýše 2000; GarminDashboardPage init/refresh odesílá celé data.hrTimeline.

**Čas a souběh:** Awaitovanýrequest, unawaited volí některécallery. Datum je čas zařízení, ne staticclock ani den nejstaršího bodu. Žádné vlastní opakování nebo timeout.

<a id="symbol-c71b54cef10c8cf7"></a>
## HealthConnectService.syncHRTimelineToServer.@map:1

`SYMBOL-c71b54cef10c8cf7` · `callback` · zdrojové řádky 1154–1154 · skutečná deklarace ř. 1154

```dart
(p)
```

Stabilní callback role: `hc.upload.timeline-point-json`.

**Účel:** Serializuje jeden tepový bod do HTTP payloadu.

**Vstupy:** HRDataPoint p z předanépoints.

**Výstup:** Map<String, dynamic> p.toJson().

**Postup:** Deleguje modelu:timestamp.toUtc().toIso8601String, heart_rate a source.

**Účinky:** Vytváří mapu; HTTP posílá ažnadřazenámetoda.

**Chyby a meze:** Nepřidává strop bodů ani validaci jednotlivých bodů; chyby serializace v nadřazeném try vedou k false.

**Skutečné vazby:** SyncHRTimelineToServer.points.map; role hc.upload.timeline-point-json.

**Čas a souběh:** Synchronní před await HTTP; UTC čas vyjadřuje původní měření, ne dnešní date pole payloadu.

<a id="symbol-2dff59e105f2b76d"></a>
## HealthConnectService.getCachedData

`SYMBOL-2dff59e105f2b76d` · `method` · zdrojové řádky 1168–1185 · skutečná deklarace ř. 1168

```dart
Future<HealthConnectData?> getCachedData()
```

**Účel:** Přečte dočasně uložený denní souhrn pro náhradní zobrazení při nenačtení HC.

**Vstupy:** Securestorage String klíče health_connect_cache a health_connect_cache_time; skutečné DateTime.now.

**Výstup:** Future<HealthConnectData?>; null pro chybějící/neparsovatelné nebo expirované data, model při přijetí.

**Postup:** Postupně přečte oba klíče; null→null. DateTime.tryParse času; pak odmítne difference.inMinutes>30. JSON dekódování a HealthConnectData.fromJson jsou uvnitř catch→null.

**Účinky:** Dvě securestorage read operace; žádný zápis ani native HC dotaz.

**Chyby a meze:** Storage read chyby jsou předtry a mohou uniknout. TTL porovnává celé minuty:30 min 59 s ještě přijme, 31 min odmítne; budoucí razítko projde. Nekontroluje data.date proti dnešku, účtu nebo preferencím. ModelovýJSON nemá hrTimeline ani readFailed, takže obojí po obnově chybí.

**Skutečné vazby:** FetchTodayData a jeho vnitřní fallback; GarminSetupPage seznamzdrojů; GarminDashboardPage init aDashboardBloc timeline větev.

**Čas a souběh:** Bez clock švu, epoch a zámku mezi čteními. Cache z předchozího dne může krátce po půlnoci projít, neboť datum se nekontroluje; nejde o důkaz nového čtení.

<a id="symbol-a8147e9e5216cb57"></a>
## HealthConnectService._saveCache

`SYMBOL-a8147e9e5216cb57` · `method` · zdrojové řádky 1187–1192 · skutečná deklarace ř. 1187

```dart
Future<void> _saveCache(HealthConnectData data)
```

**Účel:** Uloží aktuálně sestavený denní souhrn a oddělenou časovou značku do securestorage.

**Vstupy:** HealthConnectData data po dnešním parseData.

**Výstup:** Future\<void> po obou postupných write.

**Postup:** Nejprve zapíše jsonEncode(data.toJson()) do health_connect_cache, potom reálný DateTime.now ISO do health_connect_cache_time.

**Účinky:** Dva securestorage zápisy s pevnými neúčtovými klíči. Nezapisuje HR timeline, bodyBattery/stress ani pole readFailed, které modelový JSON neobsahuje.

**Chyby a meze:** Bez catch, chyba druhého zápisu nevrací první. Souběžný čtenář může vidět nový obsah se starým časem. Volající fetchchytí chybu a zkusí fallback; úspěch lokální cache není serverACK.

**Skutečné vazby:** Pouze _fetchDayUnguarded při isToday=true; historický fetch cache nepřepisuje.

**Čas a souběh:** Zápisy nejsou transakční a nemají generationcheck; timestamp měří uložení, nikoli poslední fyzické měření. Používá DateTime.now, ne testovací clock.

<a id="symbol-8367eb88eb88740e"></a>
## _toSamples

`SYMBOL-8367eb88eb88740e` · `function` · zdrojové řádky 1201–1219 · skutečná deklarace ř. 1182

```dart
/// Převede body z Health Connectu na vstup dedup logiky. `tag` drží původní
/// bod, aby se dal po deduplikaci vrátit zpátky.
List<SourceSample> _toSamples(List<HealthDataPoint> points)
```

**Účel:** Převede pluginové body na jednoduché zdrojové vzorky pro samostatnou dedup knihovnu.

**Vstupy:** List\<HealthDataPoint> points.

**Výstup:** Nový List\<SourceSample> ve stejném pořadí, původní bod v tag.

**Postup:** Každému bodu přenese sourceName, dateFrom/dateTo, type.toString jako metric. NumericHealthValue převádí numericValue.toDouble, jiný typ dostane 0.0; tag drží původníHealthDataPoint.

**Účinky:** Pouze alokuje nové obaly; nemění původníbody ani úložiště.

**Chyby a meze:** Nevynucuje finite/kladné hodnoty, směr intervalu nebo datum. Nenumerický obsah neodmítá, ale dává mu nulu; pro vratné mapy se tag cast očekává jako HealthDataPoint.

**Skutečné vazby:** _bySourcePriority, _sumWithoutOverlap a _dedupInstantPoints.

**Čas a souběh:** Synchronní lineární převod bez vlastního časového řezu a vazby na účet; DateTime objekty zachová.

<a id="symbol-cba5547133ed5dfe"></a>
## _isSleepPhase

`SYMBOL-cba5547133ed5dfe` · `function` · zdrojové řádky 1221–1224 · skutečná deklarace ř. 1221

```dart
bool _isSleepPhase(HealthDataType type)
```

**Účel:** Rozliší tři konkrétní spánkové fáze pro dílčí i celkovou coverage.

**Vstupy:** HealthDataType type.

**Výstup:** Bool pro SLEEP_DEEP nebo SLEEP_REM nebo SLEEP_LIGHT.

**Postup:** Tři explicitní enum porovnání spojená OR.

**Účinky:** Žádné účinky.

**Chyby a meze:** SLEEP_ASLEEP není fáze, dostává samostatný příspěvek jen do celku. Awake/session/jiné typy neprojdou.

**Skutečné vazby:** ParseData phasesOnly.where a totalCoverage smyčka při uznání celkového spánku.

**Čas a souběh:** Čistá synchronní klasifikace bez časového okna.

<a id="symbol-e6e8c92feba778ec"></a>
## _sourceNames

`SYMBOL-e6e8c92feba778ec` · `function` · zdrojové řádky 1226–1227 · skutečná deklarace ř. 1226

```dart
Set<String> _sourceNames(List<HealthDataPoint> points)
```

**Účel:** Vytvoří sadu neprázdných názvů zdrojů pro diagnostiku počtu zdrojů kroků a kalorií.

**Vstupy:** List\<HealthDataPoint> points.

**Výstup:** Set\<String> sourceName bez přesně prázdných řetězců a duplicit.

**Postup:** Mapuje sourceName, where isNotEmpty, toSet; netrimuje a neřadí.

**Účinky:** Pouze alokace; nikoli preference nebo provenance vítězů.

**Chyby a meze:** Řetězec obsahující jen mezery zůstane. Sada není výsledný dataSources seznam parseru, ten sbírá jiné 3 skupiny.

**Skutečné vazby:** ParseData debugPrint ve větvích nepřekryvového součtu steps/calories.

**Čas a souběh:** Synchronní; pořadí vychází z prvního výskytu, není cache.

<a id="symbol-62340bb12e609ff9"></a>
## _sourceNames.@map:1

`SYMBOL-62340bb12e609ff9` · `callback` · zdrojové řádky 1227–1227 · skutečná deklarace ř. 1227

```dart
(p)
```

Stabilní callback role: `hc.sources.name`.

**Účel:** Promítne bod na jeho zdrojový název pro diagnostickou sadu.

**Vstupy:** HealthDataPoint p.

**Výstup:** String p.sourceName.

**Postup:** Přímé čtení pole.

**Účinky:** Žádné účinky.

**Chyby a meze:** Bez trimu nebo normalizace; prázdné vyřadí až následující where.

**Skutečné vazby:** _sourceNames.map; role hc.sources.name.

**Čas a souběh:** Synchronní projekce bez cache.

<a id="symbol-cec7ecaa095d5eea"></a>
## _sourceNames.@where:1

`SYMBOL-cec7ecaa095d5eea` · `callback` · zdrojové řádky 1227–1227 · skutečná deklarace ř. 1227

```dart
(n)
```

Stabilní callback role: `hc.sources.nonempty`.

**Účel:** Vynechá přesně prázdné názvy zdrojů z diagnostické sady.

**Vstupy:** String n z projekce sourceName.

**Výstup:** Bool n.isNotEmpty.

**Postup:** Přímý test délky řetězce, nedělá trim.

**Účinky:** Žádné účinky.

**Chyby a meze:** Whitespace-only název projde; není validace aplikace či výrobce.

**Skutečné vazby:** _sourceNames.where; role hc.sources.nonempty.

**Čas a souběh:** Synchronní filtr před toSet; bez časové logiky.

<a id="symbol-9bb1a63bc5e29a75"></a>
## _bySourcePriority

`SYMBOL-9bb1a63bc5e29a75` · `function` · zdrojové řádky 1229–1233 · skutečná deklarace ř. 1209

```dart
/// Body seřazené podle priority zdroje (viz `orderBySourcePriority`).
List<HealthDataPoint> _bySourcePriority(List<HealthDataPoint> points)
```

**Účel:** Seřadí původní pluginové body podle pravidla samostatné knihovny pro zpracování spánkových fází.

**Vstupy:** List\<HealthDataPoint> points.

**Výstup:** Nový List\<HealthDataPoint> podle priority zdrojů a časů.

**Postup:** _toSamples→orderBySourcePriority→map tag as HealthDataPoint. Knihovna řadí podle součtu kladných délek zdroje DESC, pak počtu DESC, jména ASC, from ASC, to ASC; délka priority není sjednocené pokrytí.

**Účinky:** Nevstupuje do native vrstvy ani nemění originální seznam; nový seznam obalů/mapování.

**Chyby a meze:** Nevybírá automaticky konkrétní HW ani klinicky nejlepší zdroj. Shodné source/from/to nemají další value tie-break; map vyžaduje nenull správný tag.

**Skutečné vazby:** ParseData před sdílenou phaseCoverage.

**Čas a souběh:** Synchronní sort; DateTime zůstávají, zóna se pro řazení nepřepisuje. Nemá účetní nebo časové TTL.

<a id="symbol-9073d13fa05036bb"></a>
## _bySourcePriority.@map:1

`SYMBOL-9073d13fa05036bb` · `callback` · zdrojové řádky 1232–1232 · skutečná deklarace ř. 1232

```dart
(s)
```

Stabilní callback role: `hc.priority.restore-original-point`.

**Účel:** Obnoví původní pluginový bod po prioritním řazení SourceSample obalů.

**Vstupy:** SourceSample s z orderBySourcePriority(_toSamples(points)).

**Výstup:** HealthDataPoint ze s.tag!.

**Postup:** Kontrola nenull a cast tag na HealthDataPoint.

**Účinky:** Pouze projekce nového výsledného seznamu; originální bod zachová.

**Chyby a meze:** Tag null nebo jiný typ by vyhodil; vlastní _toSamples produkčně ukládá původní správný bod.

**Skutečné vazby:** _bySourcePriority.map; role hc.priority.restore-original-point.

**Čas a souběh:** Synchronní, zachovává prioritní pořadí dependency.

<a id="symbol-90d59ee562b29255"></a>
## _sumWithoutOverlap

`SYMBOL-90d59ee562b29255` · `function` · zdrojové řádky 1235–1237 · skutečná deklarace ř. 1215

```dart
/// Součet bez dvojího započtení překrývajících se intervalů.
int _sumWithoutOverlap(List<HealthDataPoint> points)
```

**Účel:** Vrátí celočíselný součet kroků nebo kalorií po odečtení překryvů mezi vzorky.

**Vstupy:** List\<HealthDataPoint> points, produkčně jedna metrická skupina.

**Výstup:** Int z helperu sumWithoutOverlap.

**Postup:** Převede _toSamples a deleguje:priorita zdrojů, polootevřené intervaly, jen nepokrytá poměrná část hodnoty; nekladná délka si zabere bod 1 ms. Celkový double se nakonec round zaokrouhlí.

**Účinky:** Pouze nové vzorky a lokální coverage v dependency; žádná původní data nebo preference se nemění.

**Chyby a meze:** Žádná zdejší validace konečnosti/negativních čísel či jednotek; nenumerický pluginový value dostane 0. Výsledek null/0 pro model určuje až parseData.

**Skutečné vazby:** ParseData steps a calories když jejich preference není Garmin CIQ.

**Čas a souběh:** Synchronní výpočet, žádný clamp do dne:počítá přesně předané intervaly. Pořadí a meze shod jsou v dedup knihovně.

<a id="symbol-4e44a3d1637df889"></a>
## _dedupInstantPoints

`SYMBOL-4e44a3d1637df889` · `function` · zdrojové řádky 1239–1243 · skutečná deklarace ř. 1219

```dart
/// Dedup okamžitých vzorků (tep, SpO2) na (typ metriky, přesný čas).
List<HealthDataPoint> _dedupInstantPoints(List<HealthDataPoint> points)
```

**Účel:** Odstraní duplicitní okamžité body stejné metriky a přesného času před průměry a timeline.

**Vstupy:** List\<HealthDataPoint> points, produkčně HR/RHR nebo SpO2 po pluginovém setdedupu.

**Výstup:** List původních HealthDataPoint tagů z vítězných SourceSample, časově vzestupný.

**Postup:** _toSamples→dedupInstant. Klíč je type.toString plus UTC microsecondsSinceEpoch dateFrom; prioritně seřazenýprvnívyhraje, jiný typ/čas zůstane. Mapuje tagy zpět.

**Účinky:** Jen alokace a výběr, nemění ani neslučuje hodnoty a neodesílá.

**Chyby a meze:** Nejde o bucket na minutu nebo časovou toleranci. Nevaliduje hodnotu ani klinickou shodu; stejný zdroj/čas bez dalšího hodnotového tie-breaku nemá univerzální pořadovou nezávislost.

**Skutečné vazby:** _fetchDayUnguarded pro spo2 a spojený hr; timeline se staví až z takto vybraných bodů.

**Čas a souběh:** Synchronní selekce s pořadím časů; dateTo se netvoří do dedup klíče a není vlastní denní okno.

<a id="symbol-b9a03c4161c88745"></a>
## _dedupInstantPoints.@map:1

`SYMBOL-b9a03c4161c88745` · `callback` · zdrojové řádky 1242–1242 · skutečná deklarace ř. 1242

```dart
(s)
```

Stabilní callback role: `hc.instant-dedup.restore-original-point`.

**Účel:** Vrátí původní pluginový bod pro každý vybraný vítězný okamžitý vzorek.

**Vstupy:** SourceSample s z dedupInstant.

**Výstup:** HealthDataPoint s.tag!.

**Postup:** Kontrola nenull a cast; neprovádí nový výpočet metriky.

**Účinky:** Jen projekce výběru do nového seznamu.

**Chyby a meze:** Závisí na správném tagu z _toSamples; jiný typ nebo null selže. Hodnotu dalším průměrem nemění.

**Skutečné vazby:** _dedupInstantPoints.map; role hc.instant-dedup.restore-original-point.

**Čas a souběh:** Synchronní, zachovává vzestupné časové pořadí dedup výstupu.
