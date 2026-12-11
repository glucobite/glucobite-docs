# Připojovací obsah Oura Ring — úplná reference

[Uživatelský postup](../../uzivatel/oura.md) · [Technický tok mobilního obsahu](../../technika/oura-pripojeni-v-mobilu.md) · [Klientské datové kontrakty](oura-klient.md) · [Reference](../README.md)

Celý vlastní zdroj `mobile/lib/presentation/widgets/oura_connection_tile.dart`, SHA-256 `545ce04fcd90d021124d6dce1500ac9aa0923262ff7dedb69c26fcd83f0cab96`, má v převzaté inventuře 38 jednotek. Patří sem 2 třídy, 1 konstruktor, 15 metod, 19 již započítaných callbacků a 1 top-level funkce. Čtrnáct deklarací a devět parametrů nezvyšují počet funkcí. Čistá signatura zachovává extends/mixin; callback typ je výslovně odvozený z použití.

**Důkazní hranice:** source-only, bez aplikace, HTTP, OAuth, skutečných klíčů, účtu, testu nebo telefonu. NOT_EXECUTED je stav důkazu, nikoli náhrada skutečných účinků při volání. [Sestavení a instalace](../../zmeny/vydani.md) mají oddělenou evidenci.

## Jednotky

- [`OuraConnectionTile`](#symbol-8e87eaecb67512bc)
- [`OuraConnectionTile.new`](#symbol-27a0796b3da1153a)
- [`OuraConnectionTile.createState`](#symbol-779af9ab51e78c8a)
- [`_OuraConnectionTileState`](#symbol-40db357dd07736bc)
- [`_OuraConnectionTileState.initState`](#symbol-124e33292704d3a2)
- [`_OuraConnectionTileState.dispose`](#symbol-1d571ee741feba00)
- [`_OuraConnectionTileState.didChangeAppLifecycleState`](#symbol-c5377c16ddc6b3fa)
- [`_OuraConnectionTileState._loadStatus`](#symbol-d9a86aecad2124ba)
- [`_OuraConnectionTileState._loadStatus.@setState:1`](#symbol-07d1440874368e90)
- [`_OuraConnectionTileState._loadStatus.@setState:2`](#symbol-5c49709f92dee167)
- [`_OuraConnectionTileState._scopeLabel`](#symbol-de40744b0521e1be)
- [`_OuraConnectionTileState._connect`](#symbol-fc53789097ef4a0d)
- [`_OuraConnectionTileState._connect.@setState:1`](#symbol-807d6a753f7e3dcc)
- [`_OuraConnectionTileState._connect.@setState:2`](#symbol-3d77bc4f6d6599c0)
- [`_OuraConnectionTileState._connect.@setState:3`](#symbol-bff08419b6d0a669)
- [`_OuraConnectionTileState._connect.@setState:4`](#symbol-1959a983dde0c52e)
- [`_OuraConnectionTileState._connect.@setState:5`](#symbol-c48ab01c1e2bac60)
- [`_OuraConnectionTileState._connect.@setState:6`](#symbol-95855b8689213b90)
- [`_OuraConnectionTileState._connect.@setState:7`](#symbol-a902794c3311e24a)
- [`_OuraConnectionTileState._pollUntilConnected`](#symbol-eccd1b017c9eb433)
- [`_OuraConnectionTileState._pollUntilConnected.@probe:1`](#symbol-56c87b60c8f3d387)
- [`_OuraConnectionTileState._pollUntilConnected.@isActive:1`](#symbol-0c4f269714516774)
- [`_OuraConnectionTileState._refreshStatus`](#symbol-64b3db8eae2031ef)
- [`_OuraConnectionTileState._refreshStatus.@setState:1`](#symbol-b9001f8f942d486e)
- [`_OuraConnectionTileState._refreshStatus.@setState:2`](#symbol-fc9912a54250f8aa)
- [`_OuraConnectionTileState._sync`](#symbol-9ee6c649cf6e3893)
- [`_OuraConnectionTileState._sync.@setState:1`](#symbol-76634a278f5c5a0b)
- [`_OuraConnectionTileState._sync.@map:1`](#symbol-b778af4c4583e826)
- [`_OuraConnectionTileState._sync.@setState:2`](#symbol-131ec146f95837ce)
- [`_OuraConnectionTileState._sync.@setState:3`](#symbol-a1029cc491494acb)
- [`_OuraConnectionTileState._sync.@setState:4`](#symbol-34221210bbdb37af)
- [`_OuraConnectionTileState._disconnect`](#symbol-3fb05837ced0651b)
- [`_OuraConnectionTileState._disconnect.@setState:1`](#symbol-800062a38677b127)
- [`_OuraConnectionTileState._mrtveSpojeni`](#symbol-440b40a3aa41fe97)
- [`_OuraConnectionTileState._stavNeznamy`](#symbol-40dfab3a2bcb4e95)
- [`_OuraConnectionTileState._poznamkaPripojeni`](#symbol-85d1c0261493c4d6)
- [`_OuraConnectionTileState.build`](#symbol-a150c787a67a6c58)
- [`ouraPripojeniPotvrzeno`](#symbol-30b178da3a4272e0)

<a id="symbol-8e87eaecb67512bc"></a>

## `OuraConnectionTile`

`SYMBOL-8e87eaecb67512bc` · class · deklarace ř. 59; původní rozsah 55–64 včetně případného úvodního komentáře.

```dart
class OuraConnectionTile extends StatefulWidget
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vloží do Hubu obsah připojení, ruční synchronizace a odpojení Oury. |
| Vstupy | Nepovinný zděděný Key; klienta později získává State přes GetIt, nikoli parametr widgetu. |
| Výstup | StatefulWidget bez vlastní vnější Card a nadpisu; obal poskytuje HealthHubPage. |
| Postup a větve | Jeho createState vytvoří vlastní stav s observerem a stavovými akcemi. O tom, zda dítě vůbec vstoupí do stromu, rozhoduje rozbalovací parent. |
| Možné účinky při volání | Samotná konstrukce nic nenačítá. Připojený State může následně volat backend, spustit externí URL a měnit UI. |
| Chyby a meze | Není ovladačem fyzického prstenu ani místem uložení OAuth access/refresh tokenů. Const widget nezaručuje zachování State po sbalení. |
| Volající a souvislosti | HealthHubPage jej předává jako dítě _ExpandableMenuTile pro Oura Ring; selected HUB01 widget test jej umí vložit přímo. |
| Čas a souběh | Životnost začíná vložením dítěte při rozbalení. Sbalení jej z větve stromu odstraní; při dalším rozbalení vzniká nový State a nové načtení. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-01).

<a id="symbol-27a0796b3da1153a"></a>

## `OuraConnectionTile.new`

`SYMBOL-27a0796b3da1153a` · constructor · deklarace ř. 60; původní rozsah 60–60 včetně případného úvodního komentáře.

```dart
const OuraConnectionTile({super.key})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zkonstruuje neměnnou konfiguraci obsahu Oura. |
| Vstupy | Nepovinný Key? key přes super.key, default null. |
| Výstup | Const OuraConnectionTile s předaným klíčem pro identitu ve stromu. |
| Postup a větve | Jen deleguje key do StatefulWidget; nevytváří OuraApiClient ani nevolá initState. |
| Možné účinky při volání | Pouze vytvoření nebo opětovné použití const objektu widgetu. |
| Chyby a meze | Nedokládá dostupnost backendu, registraci GetIt ani dokončené OAuth připojení. |
| Volající a souvislosti | Const child v HealthHubPage a přímé konstrukce podpůrných testových zdrojů. |
| Čas a souběh | Synchronní const konstruktor bez await; skutečný State vytváří framework až při vložení do stromu. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `key` | `Key?`, nepovinný pojmenovaný | `null` | Zděděný klíč identity widgetu ve stromu. Žádný vlastní rozsah; null je běžný default super.key. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-02).

<a id="symbol-779af9ab51e78c8a"></a>

## `OuraConnectionTile.createState`

`SYMBOL-779af9ab51e78c8a` · method · deklarace ř. 63; původní rozsah 62–63 včetně případného úvodního komentáře.

```dart
State<OuraConnectionTile> createState()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Poskytne frameworku nový stav obsahu Oura. |
| Vstupy | Bez parametrů; typ vlastní konfigurace OuraConnectionTile. |
| Výstup | `State<OuraConnectionTile>`, konkrétně nová _OuraConnectionTileState. |
| Postup a větve | Vytvoří a vrátí instanci vlastní State třídy s výchozími poli. |
| Možné účinky při volání | Alokuje State; samotná metoda nespouští síť ani observer. |
| Chyby a meze | Není opětovným použitím posledních RAM poznámek dříve odstraněného State. |
| Volající a souvislosti | Flutter StatefulWidget lifecycle při vložení OuraConnectionTile. |
| Čas a souběh | Synchronní vytvoření bez await; registrace observeru a první GET nastávají až v initState. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-03).

<a id="symbol-40db357dd07736bc"></a>

## `_OuraConnectionTileState`

`SYMBOL-40db357dd07736bc` · class · deklarace ř. 66; původní rozsah 66–707 včetně případného úvodního komentáře.

```dart
class _OuraConnectionTileState extends State<OuraConnectionTile> with WidgetsBindingObserver
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spravuje paměťový stav a události připojovacího obsahu Oura. |
| Vstupy | `State<OuraConnectionTile>`, WidgetsBindingObserver, GetIt OuraApiClient a BuildContext; vlastní stavové a konstantní deklarace včetně příznaku `_nenastavenaChybou` (VV-S7: server při připojení odpověděl, že Oura na něm není nastavená). |
| Výstup | Builduje načítání, odpojený, připojený nebo reconnect obsah a umožní stavové/sync akce. |
| Postup a větve | Odděluje GET status, OAuth spuštění/poll, přímý refresh, ruční sync a disconnect; výsledky propojí jen vlastními RAM poli. Odpojená větev rozliší i Ouru nenastavenou na serveru a připojení pak nenabídne. |
| Možné účinky při volání | Volané metody mohou provést HTTP na backend, otevřít externí URL, registrovat observer, měnit State a ukazovat snackbary. Deklarace třídy nic takového nespouští. |
| Chyby a meze | Nemá společný mutex, account-generation token ani poslední-požadavek-wins ochranu. Stavové příznaky nejsou jedním globálním busy lockem. |
| Volající a souvislosti | OuraConnectionTile.createState; framework volá lifecycle/build a tlačítka jednotlivé akce. |
| Čas a souběh | Více async akcí se může překrývat, mounted ověřuje jen životnost State. Dispose nezruší už odeslané HTTP nebo serverové OAuth zpracování. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-04).

<a id="symbol-124e33292704d3a2"></a>

## `_OuraConnectionTileState.initState`

`SYMBOL-124e33292704d3a2` · method · deklarace ř. 105; původní rozsah 104–109 včetně případného úvodního komentáře.

```dart
void initState()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Při vložení State zapojí lifecycle observer a začne načítat stav Oury. |
| Vstupy | Bez parametrů; tento State a WidgetsBinding.instance. |
| Výstup | void po registraci a spuštění _loadStatus Future bez čekání. |
| Postup a větve | Zavolá super.initState, addObserver(this) a potom _loadStatus(). |
| Možné účinky při volání | Mění observer registraci a začne backend GET prostřednictvím vlastní async metody. |
| Chyby a meze | Nečeká, až stav dorazí. Chyby GET řeší _loadStatus; samotná registrace nebo volání super má jiné hranice. |
| Volající a souvislosti | Flutter při prvním vložení State do stromu. |
| Čas a souběh | Synchronní lifecycle metoda; první GET běží dál asynchronně. Při novém State po opětovném rozbalení se opakuje. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-05).

<a id="symbol-1d571ee741feba00"></a>

## `_OuraConnectionTileState.dispose`

`SYMBOL-1d571ee741feba00` · method · deklarace ř. 112; původní rozsah 111–115 včetně případného úvodního komentáře.

```dart
void dispose()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odhlásí State z příjmu aplikačních lifecycle událostí. |
| Vstupy | Bez parametrů; zaregistrovaný observer this. |
| Výstup | void po removeObserver a super.dispose. |
| Postup a větve | Nejdřív odstraní observer, pak zavolá předka. |
| Možné účinky při volání | Mění registraci frameworku a ukončuje životnost State. |
| Chyby a meze | Nevysílá cancel Dio, neruší serverovou synchronizaci ani OAuth, nesmaže serverová data. Probíhající Future může později doběhnout a musí respektovat mounted. Konkrétně pending login-url může po dispose pokračovat k launchUrl, protože před ním chybí mounted guard; úspěšně doběhlý sync POST může ještě zahájit status GET. |
| Volající a souvislosti | Flutter při odstranění dítěte z rozbalené větve nebo opuštění stránky. |
| Čas a souběh | Synchronní ukončení bez await; budoucí UI mutace mají vlastní mounted kontroly, nikoli společné zrušení všech účinků. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-06).

<a id="symbol-c5377c16ddc6b3fa"></a>

## `_OuraConnectionTileState.didChangeAppLifecycleState`

`SYMBOL-c5377c16ddc6b3fa` · method · deklarace ř. 120; původní rozsah 117–124 včetně případného úvodního komentáře.

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Po návratu aplikace zkusí ověřit dříve nepotvrzené připojení. |
| Vstupy | Povinný AppLifecycleState state a aktuální mounted/connecting/connectNoteWarn. |
| Výstup | void; jen ve vyhovující větvi začne _refreshStatus. |
| Postup a větve | Ignoruje vše kromě resumed; dále skončí při !mounted, connecting nebo bez warningu. Jinak zavolá refresh bez await. |
| Možné účinky při volání | Může spustit jeden stavový GET a změny poznámky přes delegovaný refresh. |
| Chyby a meze | Není pravidelným sběrem dat ani ověřením při každém resumed. Nemá refreshing flag, který by sloučil několik rychlých událostí. |
| Volající a souvislosti | WidgetsBinding observer callback po registraci v initState. |
| Čas a souběh | Synchronní guardy, potom async refresh spuštěný bez await. Connecting guard brání tomuto vstupu během příslušného flagu, ne všem jiným přímým voláním refresh. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `state` | `AppLifecycleState`, povinný poziční | Bez defaultu | Nová událost aplikačního lifecycle. Reaguje jen na resumed a další místní guardy. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-07).

<a id="symbol-d9a86aecad2124ba"></a>

## `_OuraConnectionTileState._loadStatus`

`SYMBOL-d9a86aecad2124ba` · method · deklarace ř. 126; původní rozsah 126–146 včetně případného úvodního komentáře.

```dart
Future<void> _loadStatus()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Načte serverový diagnostický stav a rozliší neznámo od jistého odpojení. |
| Vstupy | Bez parametrů; `GetIt.instance<OuraApiClient>`() a tento State. |
| Výstup | `Future<void>`; běžné výjimky v try jsou zachycené, případný stav se zapisuje jen při mounted. |
| Postup a větve | Awaituje api.getStatus. Úspěšná closure přepíše status/connected, zruší unknown a loading. Catch closure nastaví pouze unknown a loading, starý status/connected ponechá. |
| Možné účinky při volání | GET /api/v1/oura/status a možné RAM změny s naplánováním buildu. Znovu nezapíná loading=true. getStatus zde provede přímý nový GET, nepoužívá devadesátisekundovou dashboard cache jiných metod klienta. |
| Chyby a meze | Chyba je potlačená včetně chyb získání klienta/parsu v try. Unknown neznamená serverové odpojení. Případná chyba samotné catch UI není krytá dalším catch. |
| Volající a souvislosti | initState, poll probe, _refreshStatus a try větev _sync po získání a interpretaci výsledku POST, včetně status=error/skipped/partial. Po výjimce z POST tato poslední cesta následný load neprovede. |
| Čas a souběh | Každý caller čeká jinak; helper nemá in-flight dedupe ani číslo odpovědi. Starší pozdní GET může přepsat novější RAM stav, pokud je tentýž State stále mounted. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-08).

<a id="symbol-07d1440874368e90"></a>

## `_OuraConnectionTileState._loadStatus.@setState:1`

`SYMBOL-07d1440874368e90` · callback · deklarace ř. 131; původní rozsah 131–136 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přenese úspěšný výsledek GET do paměťového stavu. |
| Vstupy | Bez parametrů; zachycený OuraStatus status a instance State. |
| Výstup | VoidCallback kontrakt setState; žádná vlastní Future. |
| Postup a větve | Přiřadí _status=status, _connected=status.connected, _statusUnknown=false a _loading=false. |
| Možné účinky při volání | Mění čtyři RAM pole; vnější setState pak naplánuje build. |
| Chyby a meze | Sama neověřuje mounted nebo account generation; mounted kontroluje bezprostředně vnější úspěšná větev. |
| Volající a souvislosti | setState v _loadStatus po úspěšném await api.getStatus. |
| Čas a souběh | Synchronní callback celý proběhne před návratem setState, bez dalšího await mezi přiřazeními. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-09).

<a id="symbol-5c49709f92dee167"></a>

## `_OuraConnectionTileState._loadStatus.@setState:2`

`SYMBOL-5c49709f92dee167` · callback · deklarace ř. 140; původní rozsah 140–143 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označí neznámý stav po chybě status GET bez přepsání dřívějšího spojení. |
| Vstupy | Bez parametrů; zachycuje State, nepotřebuje text chyby. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Nastaví _statusUnknown=true a _loading=false; _status ani _connected nemění. |
| Možné účinky při volání | Dvě RAM mutace a navazující naplánování buildu ve vnějším setState. |
| Chyby a meze | Nevysvětluje konkrétní příčinu chyby a nepotvrzuje nepřítomnost tokenu. Vnější catch kontroluje mounted. |
| Volající a souvislosti | Catch větev _loadStatus. |
| Čas a souběh | Synchronní callback až po zachyceném selhání; starý stav může zůstat zobrazený s varováním. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-10).

<a id="symbol-de40744b0521e1be"></a>

## `_OuraConnectionTileState._scopeLabel`

`SYMBOL-de40744b0521e1be` · method · deklarace ř. 164; původní rozsah 164–167 včetně případného úvodního komentáře.

```dart
static String _scopeLabel(String scope)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Převede známý scope nebo kategorii sync chyby na český popisek. |
| Vstupy | Povinný String scope; statická mapa _scopeLabels. |
| Výstup | String přeloženého názvu nebo původního suffixu neznámého klíče. |
| Postup a větve | Je-li ve vstupu dvojtečka, vezme poslední split část. Pro lookup ji převede na lowercase; při nenalezení vrátí bare bez lowercase úpravy. |
| Možné účinky při volání | Jen vytváří a čte řetězce, neprovádí I/O. |
| Chyby a meze | Netrimuje whitespace ani nekontroluje platnost scope; prázdný suffix vrátí jako prázdný. Popisek sám neuděluje oprávnění. |
| Volající a souvislosti | Build seznamu grantedScopes a map callback dílčích sync chyb. |
| Čas a souběh | Synchronní čistý převod při sestavování textu; bez await nebo časové závislosti. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `scope` | `String`, povinný poziční | Bez defaultu | Scope nebo klíč kategorie chyby. Poslední suffix za dvojtečkou, lowercase pro lookup; žádný trim. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-11).

<a id="symbol-fc53789097ef4a0d"></a>

## `_OuraConnectionTileState._connect`

`SYMBOL-fc53789097ef4a0d` · method · deklarace ř. 169; původní rozsah 169–261 včetně případného úvodního komentáře.

```dart
Future<void> _connect()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spustí nové OAuth připojení nebo obnovení oprávnění a následně je ověřuje. |
| Vstupy | Bez parametrů; paměťové connected/status, registrovaný klient, URI a platformní launchUrl. |
| Výstup | `Future<void>` po pokusu, případné poznámce/snackbaru a finally cleanup flagu, pokud je State mounted. |
| Postup a větve | Před try zachytí wasConnected a predOAuth, nastaví connecting a vyčistí note/warn. Awaituje login-url a launch externalApplication. False launch nastaví warning a vrátí se bez pollu. True ukáže ověřování a awaituje poll. Potvrzení smaže snapshot/note a jen při původním disconnected ukáže zelenou zprávu; false nastaví nepotvrzenou radu. Catch nejdřív pozná chybu „Oura na tomto serveru není nastavená“ (`jeChybaOuraNenastavena`): nastaví `_nenastavenaChybou`, smaže note a warn a skončí bez obecné chybové hlášky. Ostatní chyby ukáže; finally ruší connecting při mounted. |
| Možné účinky při volání | POST login-url, otevření externí adresy, opakované status GET, RAM mutace a snackbary. Tyto kroky nejsou jednou vratnou transakcí. |
| Chyby a meze | Metoda nemá vstupní reentry guard a úvodní setState je mimo try. Úspěšné launch není dokončené OAuth. Timeout/poll false není důkaz selhání na serveru; chybové UI může obsahovat text výjimky. Po await createLoginUrl následuje launchUrl bez mounted guardu: při mezitím sbaleném dítěti se tak externí spuštění může teprve zahájit po dispose. |
| Volající a souvislosti | Připojit Oura Ring, Připojit znovu a Znovu udělit oprávnění; jejich enable stav čte connecting. |
| Čas a souběh | Pořadí await je login URL → launch → poll. Snapshot je z počátku této metody; jiné současné GET/akce mohou RAM změnit. Mounted omezuje UI po await, nikoli již spuštěné vnější účinky. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-12).

<a id="symbol-807d6a753f7e3dcc"></a>

## `_OuraConnectionTileState._connect.@setState:1`

`SYMBOL-807d6a753f7e3dcc` · callback · deklarace ř. 174; původní rozsah 174–178 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označí začátek připojovacího pokusu. |
| Vstupy | Bez parametrů; instance State, snapshot predOAuth už předtím nastavil rodič. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Nastaví connecting=true, connectNote=null a connectNoteWarn=false. |
| Možné účinky při volání | Tři RAM změny; vnější setState plánuje build a navázané zákazy tlačítek. |
| Chyby a meze | Sama nezachytí výjimku ani nezíská mutex; je před try rodiče. |
| Volající a souvislosti | První setState v _connect před HTTP. |
| Čas a souběh | Synchronní callback před prvním await; nečeká na skutečné otevření prohlížeče. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-13).

<a id="symbol-3d77bc4f6d6599c0"></a>

## `_OuraConnectionTileState._connect.@setState:2`

`SYMBOL-3d77bc4f6d6599c0` · callback · deklarace ř. 189; původní rozsah 189–193 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vysvětlí výslovně neúspěšné spuštění prohlížeče. |
| Vstupy | Bez parametrů; rodič vyhodnotil launchUrl=false. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Uloží větu o nepodařeném otevření prohlížeče a nastaví warning=true. |
| Možné účinky při volání | Změní note a warn; umožní zobrazit příslušný obnovovací text. |
| Chyby a meze | Netvrdí, že server zrušil původní spojení. Vnější větev kontroluje mounted a následně skončí bez pollu. |
| Volající a souvislosti | _connect v launch false větvi. |
| Čas a souběh | Synchronní callback po await launch; finally pak samostatně ruší connecting. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-14).

<a id="symbol-bff08419b6d0a669"></a>

## `_OuraConnectionTileState._connect.@setState:3`

`SYMBOL-bff08419b6d0a669` · callback · deklarace ř. 202; původní rozsah 202–205 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zobrazí průběh ověřování po spuštění URL. |
| Vstupy | Bez parametrů; instance State. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Nastaví note na Ověřuji připojení… a warn=false. |
| Možné účinky při volání | RAM poznámka a následný build; sama žádný GET neposílá. |
| Chyby a meze | Není důkazem dokončeného provider přihlášení ani potvrzeného propojení. |
| Volající a souvislosti | _connect mezi úspěšným launch a _pollUntilConnected, při mounted. |
| Čas a souběh | Synchronní mutace před await poll; nezavádí vlastní časovač. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-15).

<a id="symbol-1959a983dde0c52e"></a>

## `_OuraConnectionTileState._connect.@setState:4`

`SYMBOL-1959a983dde0c52e` · callback · deklarace ř. 215; původní rozsah 215–218 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vyčistí poznámku po potvrzeném připojovacím pokusu. |
| Vstupy | Bez parametrů; rodič už dostal confirmed=true a smazal predOAuth. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Nastaví note=null a warn=false. |
| Možné účinky při volání | Dvě RAM změny, samotný snackbar řeší rodič pod další podmínkou. |
| Chyby a meze | Neprovádí synchronizaci dat a sama neověřuje serverový stav znovu. |
| Volající a souvislosti | Úspěšná confirmed větev _connect po mounted kontrole. |
| Čas a souběh | Synchronní callback po await poll a před případným zeleným snackbarem. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-16).

<a id="symbol-c48ab01c1e2bac60"></a>

## `_OuraConnectionTileState._connect.@setState:5`

`SYMBOL-c48ab01c1e2bac60` · callback · deklarace ř. 230; původní rozsah 230–234 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Ponechá srozumitelný nepotvrzený stav po neúspěšném pollu. |
| Vstupy | Bez parametrů; State, confirmed=false z rodiče. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Nastaví radu dokončit OAuth a obnovit za chvíli; warn=true. |
| Možné účinky při volání | RAM poznámka zůstane ve State a vyvolá zobrazení obnovovacího tlačítka po skončení connecting. |
| Chyby a meze | Neodpojuje server, nesmaže snapshot a netvrdí definitivní selhání autorizace. |
| Volající a souvislosti | False větev _connect po poll a mounted kontrole. |
| Čas a souběh | Synchronní callback; finally později uvolní connecting, teprve pak se vázaná akce může povolit. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-17).

<a id="symbol-95855b8689213b90"></a>

## `_OuraConnectionTileState._connect.@setState:6`

`SYMBOL-95855b8689213b90` · callback · deklarace ř. 250; původní rozsah 250–253 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uloží výjimkovou zprávu o zahájení/pokusu připojení. |
| Vstupy | Bez parametrů; zachycený catch objekt e a State. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Interpoluje e do textu Připojení se nepovedlo spustit a nastaví warn=true. |
| Možné účinky při volání | Změna poznámky a flagu; rodič potom samostatně ukáže snackbar. |
| Chyby a meze | Neověřuje, zda některý vnější krok před chybou už uspěl; text e tím není sanitizován. |
| Volající a souvislosti | Catch _connect při mounted. |
| Čas a souběh | Synchronní callback až po výjimce try těla, před snackbarem a finally cleanup. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-18).

<a id="symbol-a902794c3311e24a"></a>

## `_OuraConnectionTileState._connect.@setState:7`

`SYMBOL-a902794c3311e24a` · callback · deklarace ř. 259; původní rozsah 259–259 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uvolní připojovací flag po pokusu. |
| Vstupy | Bez parametrů; State. |
| Výstup | VoidCallback kontrakt; případná hodnota assignment výrazu je v tomto použití ignorovaná. |
| Postup a větve | Přiřadí _connecting=false. |
| Možné účinky při volání | Jedna RAM změna, vnější setState naplánuje build. |
| Chyby a meze | Nemaže warning ani snapshot a nezaručuje, že jiný překrývající se connect už skončil. |
| Volající a souvislosti | Finally _connect při mounted, i po launch=false nebo zachycené chybě. |
| Čas a souběh | Synchronní callback na konci dané Future; není početníkem několika současných pokusů. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-19).

<a id="symbol-eccd1b017c9eb433"></a>

## `_OuraConnectionTileState._pollUntilConnected`

`SYMBOL-eccd1b017c9eb433` · method · deklarace ř. 267; původní rozsah 263–278 včetně případného úvodního komentáře.

```dart
Future<bool> _pollUntilConnected()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Opakuje stavové ověření s konkrétními Oura podmínkami potvrzení. |
| Vstupy | Bez parametrů; interval 1s, timeout 15s, async probe a mounted predicate. |
| Výstup | `Future<bool>` z pollUntil: true pro přijaté potvrzení, false při neaktivitě nebo neúspěšném doběhu. |
| Postup a větve | Deleguje na pollUntil se dvěma vlastními callbacky. Probe odmítá unknown/null, pak používá ouraPripojeniPotvrzeno; helper řídí opakování a wall-clock deadline. |
| Možné účinky při volání | Může opakovaně volat backend GET a aktualizovat RAM přes _loadStatus. |
| Chyby a meze | 15s není timeout každého GET ani maximální doba Future; úspěšná probe se vyhodnotí před deadline. Nejde o background automatický datový sync. Celý delay 1 s se nezkracuje k deadlinu a následující hlavička smyčky kontroluje jen isActive; další probe proto může začít i po překročení 15 s. |
| Volající a souvislosti | _connect po launchUrl=true. |
| Čas a souběh | První probe je hned, další až po době práce a intervalu. Aktivita se ověřuje před i po probe; probíhající HTTP se tím nezruší. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-20).

<a id="symbol-56c87b60c8f3d387"></a>

## `_OuraConnectionTileState._pollUntilConnected.@probe:1`

`SYMBOL-56c87b60c8f3d387` · callback · deklarace ř. 268; původní rozsah 268–274 včetně případného úvodního komentáře.

```dart
Future<bool> Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Načte jeden aktuální stav a rozhodne, zda dokládá připojovací změnu. |
| Vstupy | Bez parametrů; zachycený State včetně _status, _statusUnknown a _predOAuth. |
| Výstup | `Future<bool>`; false při unknown/null, jinak čistý potvrzovací výsledek. |
| Postup a větve | Awaituje _loadStatus, vezme aktuální _status, provede guardy a zavolá ouraPripojeniPotvrzeno. |
| Možné účinky při volání | Jeden status GET a jeho případné RAM změny, samotné porovnání je bez I/O. |
| Chyby a meze | Status se čte z RAM po await; jiná souběžná akce jej může ovlivnit. Potlačená GET chyba se díky unknown nepovažuje za potvrzení starého stavu. |
| Volající a souvislosti | probe callback předaný _pollUntilConnected do pollUntil. |
| Čas a souběh | Jeden await; neukládá návratový status přímo do lokální proměnné před cizími State změnami a nemá vlastní per-probe timeout. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-21).

<a id="symbol-0c4f269714516774"></a>

## `_OuraConnectionTileState._pollUntilConnected.@isActive:1`

`SYMBOL-0c4f269714516774` · callback · deklarace ř. 277; původní rozsah 277–277 včetně případného úvodního komentáře.

```dart
bool Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Řekne poll helperu, zda je State ještě přítomný ve stromu. |
| Vstupy | Bez parametrů; čte mounted z framework State. |
| Výstup | bool mounted. |
| Postup a větve | Vrátí aktuální mounted bez dalších podmínek. |
| Možné účinky při volání | Pouhé čtení životnosti, bez I/O nebo mutace. |
| Chyby a meze | Neověřuje přihlášený účet, síť, připojení Oury ani stisk tlačítka. |
| Volající a souvislosti | isActive callback pollUntil. |
| Čas a souběh | Synchronní predicate před a po probe podle helperu; není zrušením už běžícího requestu. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-22).

<a id="symbol-64b3db8eae2031ef"></a>

## `_OuraConnectionTileState._refreshStatus`

`SYMBOL-64b3db8eae2031ef` · method · deklarace ř. 281; původní rozsah 280–300 včetně případného úvodního komentáře.

```dart
Future<void> _refreshStatus()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Jednorázově obnoví diagnostický stav a poznámku připojení. |
| Vstupy | Bez parametrů; State a případný _predOAuth snapshot. |
| Výstup | `Future<void>` po jednom status GET a následném vyhodnocení, je-li ještě mounted. |
| Postup a větve | Úvodní setState nastaví ověřování a zruší warn; awaituje _loadStatus. Po mounted vyžaduje !unknown a nonnull status a porovná snapshot. Při potvrzení smaže predOAuth; závěrečná closure podle bool nastaví note/warn. |
| Možné účinky při volání | Jeden GET, RAM poznámky a případně smazání paměťového snapshotu. Žádný POST sync ani nové otevření browseru. |
| Chyby a meze | Úvodní setState je mimo vlastní try; metoda nemá refreshing flag či in-flight dedupe. Unknown GET může být běžným false výsledkem bez propagace ze _loadStatus. |
| Volající a souvislosti | Obnovit stav z připojené/odpojené poznámky a resumed observer za jeho podmínek. |
| Čas a souběh | Pořadí je úvodní RAM změna → await GET → mounted → porovnání → konečná RAM změna. Několik vyvolání může doběhnout v jiném pořadí. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-23).

<a id="symbol-b9001f8f942d486e"></a>

## `_OuraConnectionTileState._refreshStatus.@setState:1`

`SYMBOL-b9001f8f942d486e` · callback · deklarace ř. 282; původní rozsah 282–285 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označí právě zahájené jednorázové ověření. |
| Vstupy | Bez parametrů; State. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Nastaví note Ověřuji připojení… a warn=false. |
| Možné účinky při volání | Dvě RAM změny; nemění connected nebo syncing. |
| Chyby a meze | Nevytváří refreshing zámek a není příslib úspěchu serveru. |
| Volající a souvislosti | Úvodní setState _refreshStatus. |
| Čas a souběh | Synchronně před await GET, bez vlastní mounted kontroly uvnitř callbacku. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-24).

<a id="symbol-fc9912a54250f8aa"></a>

## `_OuraConnectionTileState._refreshStatus.@setState:2`

`SYMBOL-fc9912a54250f8aa` · callback · deklarace ř. 293; původní rozsah 293–299 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zobrazí výsledek jednorázového ověření připojení. |
| Vstupy | Bez parametrů; zachycený bool potvrzeno a State. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Při true nastaví note=null, jinak výzvu dokončit přihlášení a obnovit; warn je negace potvrzeno. |
| Možné účinky při volání | Mění RAM text a warning, nemění serverové spojení. |
| Chyby a meze | Sama nevolá potvrzovací helper a nemaže predOAuth; to dělá rodič před callbackem. |
| Volající a souvislosti | Závěrečný setState _refreshStatus po mounted. |
| Čas a souběh | Synchronní vyhodnocení zachyceného bool po await; další překryvný refresh může text později znovu změnit. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-25).

<a id="symbol-9ee6c649cf6e3893"></a>

## `_OuraConnectionTileState._sync`

`SYMBOL-9ee6c649cf6e3893` · method · deklarace ř. 302; původní rozsah 302–359 včetně případného úvodního komentáře.

```dart
Future<void> _sync()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vyžádá ruční serverové stažení a vysvětlí celkový nebo dílčí výsledek. |
| Vstupy | Bez parametrů; registrovaný OuraApiClient a OuraSyncResult s počty/status/errors/message. |
| Výstup | `Future<void>` po pokusu, poznámce a obvyklém resetu syncing; úspěšný návrat není novým měřením. |
| Postup a větve | Před try zapne syncing. Awaituje triggerSync, sestaví čtyři počty a v pořadí error/skipped/partial/ostatní volí note a ok. Při mounted zapíše note/ok a ukáže snackbar 4s nebo 8s; potom načte status. Catch zapíše selhání a snackbar. Za try/catch při mounted vypne syncing. |
| Možné účinky při volání | POST /sync může způsobit serverový import, následný GET zjišťuje stav; RAM změny a snackbar. Widget sám neinvaliduje cache Přehledu ani neprovádí místní import DB. |
| Chyby a meze | Nemá method-level mutex, používá isError/isSkipped/isPartial a nikoli isFullSuccess. Neznámý status s prázdnými errors spadne do obecného OK. Chyba samotného catch UI může přeskočit reset, protože nejde o finally. Počty nezaručují čerstvost všech měření. |
| Volající a souvislosti | Synchronizovat v běžné připojené větvi; tlačítko se vypne jen podle syncing. |
| Čas a souběh | Await POST → zpracování RAM/UI → await GET → reset syncing. Disconnect/connect mohou mít jiné flagy a překrývat se. GET chyba může přidat unknown při zachované sync poznámce. Následný _loadStatus je mimo mounted blok: při dispose během čekajícího POST může po jeho úspěšném návratu začít další GET; jeho UI zápis je pak přeskočen. Výjimka z POST přejde do catch bez tohoto následného GET. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-26).

<a id="symbol-76634a278f5c5a0b"></a>

## `_OuraConnectionTileState._sync.@setState:1`

`SYMBOL-76634a278f5c5a0b` · callback · deklarace ř. 303; původní rozsah 303–303 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označí ruční sync jako rozpracovaný. |
| Vstupy | Bez parametrů; State. |
| Výstup | VoidCallback; případná hodnota přiřazení se v tomto použití ignoruje. |
| Postup a větve | Přiřadí syncing=true. |
| Možné účinky při volání | RAM změna a build se zakázáním vlastního sync tlačítka. |
| Chyby a meze | Nezakáže všechen connect/disconnect a neposkytuje atomickou ochranu přímého druhého volání. |
| Volající a souvislosti | První setState v _sync, před try. |
| Čas a souběh | Synchronní callback před POST; bez vlastního await nebo kontroly serverového cooldownu. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-27).

<a id="symbol-b778af4c4583e826"></a>

## `_OuraConnectionTileState._sync.@map:1`

`SYMBOL-b778af4c4583e826` · callback · deklarace ř. 323; původní rozsah 323–323 včetně případného úvodního komentáře.

```dart
String Function(MapEntry<String, String> e)
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví jeden položkový popis dílčí sync chyby. |
| Vstupy | `MapEntry<String,String>` e z result.errors.entries. |
| Výstup | String český-popisek (původní důvod). |
| Postup a větve | Zavolá _scopeLabel(e.key) a vloží e.value do závorek; rodič výsledky spojí čárkou. |
| Možné účinky při volání | Pouze textový převod; žádné další HTTP, zápis nebo log. |
| Chyby a meze | Neznámý klíč zůstane jako suffix a text chyby se nepřekládá ani nesanitizuje. |
| Volající a souvislosti | Iterable.map v partial větvi _sync. |
| Čas a souběh | Synchronní callback při skládání failed textu po dokončení POST. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `e` | `MapEntry<String, String>`, poziční, typ odvozený | Bez defaultu | Jedna kategorie a její chybový text ze serverového výsledku. Klient obě strany převedl na text; callback dál hodnotu nevaliduje. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-28).

<a id="symbol-131ec146f95837ce"></a>

## `_OuraConnectionTileState._sync.@setState:2`

`SYMBOL-131ec146f95837ce` · callback · deklarace ř. 333; původní rozsah 333–336 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uchová zpracovaný výsledek syncu v této instanci karty. |
| Vstupy | Bez parametrů; zachycené String note a bool ok. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Přiřadí lastSyncNote=note a lastSyncOk=ok. |
| Možné účinky při volání | Dvě RAM mutace; poznámka přežije snackbar, ale jen do zániku State. |
| Chyby a meze | Není trvalým synchronizačním logem ani potvrzením stáří dat. Vnější metoda kontroluje mounted. |
| Volající a souvislosti | Úspěšná odpověď _sync před zobrazením snackbar. |
| Čas a souběh | Synchronní callback po POST, před následným status GET. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-29).

<a id="symbol-a1029cc491494acb"></a>

## `_OuraConnectionTileState._sync.@setState:3`

`SYMBOL-a1029cc491494acb` · callback · deklarace ř. 349; původní rozsah 349–352 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uchová chybový výsledek ručního syncu. |
| Vstupy | Bez parametrů; zachycený error e a State. |
| Výstup | VoidCallback pro setState. |
| Postup a větve | Nastaví lastSyncNote na Sync selhal s e a lastSyncOk=false. |
| Možné účinky při volání | Mění RAM poznámku a barvu; rodič samostatně ukáže snackbar. |
| Chyby a meze | Nedokládá rollback serverového importu před chybou. Chybový text může být původní výjimka. |
| Volající a souvislosti | Catch _sync při mounted. |
| Čas a souběh | Synchronní callback po chybě, před snackbarem a pozdějším resetem syncing za catch. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-30).

<a id="symbol-34221210bbdb37af"></a>

## `_OuraConnectionTileState._sync.@setState:4`

`SYMBOL-34221210bbdb37af` · callback · deklarace ř. 358; původní rozsah 358–358 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uvolní lokální flag ručního syncu. |
| Vstupy | Bez parametrů; State. |
| Výstup | VoidCallback; hodnota assignment je pro setState ignorovaná. |
| Postup a větve | Přiřadí syncing=false. |
| Možné účinky při volání | Jedna RAM změna a možnost znovu použít sync tlačítko. |
| Chyby a meze | Není umístěno ve finally; výjimka v samotném catch UI může zabránit dosažení tohoto místa. Nejde o counter několika volání. |
| Volající a souvislosti | _sync za try/catch při mounted. |
| Čas a souběh | Synchronně po dokončení běžné větve nebo zachycené chyby; není zárukou dokončení libovolného jiného syncu. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-31).

<a id="symbol-3fb05837ced0651b"></a>

## `_OuraConnectionTileState._disconnect`

`SYMBOL-3fb05837ced0651b` · method · deklarace ř. 361; původní rozsah 361–367 včetně případného úvodního komentáře.

```dart
Future<void> _disconnect()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Požádá server o odstranění připojení Oury a přepne lokální větev na odpojenou. |
| Vstupy | Bez parametrů; registrovaný OuraApiClient a State. |
| Výstup | `Future<void>`; běžné chyby jsou potlačené bez vlastní zprávy. |
| Postup a větve | V try získá klienta, awaituje disconnect a při mounted nastaví connected=false. Catch nedělá nic dalšího. |
| Možné účinky při volání | POST /disconnect může odstranit serverový tokenový řádek; následně mění jen RAM connected. Nemaže historii ani další RAM poznámky/status. |
| Chyby a meze | Nemá potvrzovací dialog nebo busy flag. Samotné klepnutí nepotvrzuje úspěch; jiný běžící GET může potom znovu přepsat connected. Neodvolává prokazatelně vzdálenou provider session. |
| Volající a souvislosti | Odpojit v mrtvé i běžné připojené větvi; pravidla disabled se mezi nimi liší. |
| Čas a souběh | Jeden await POST, pak mounted UI změna. Metoda se může překrývat se sync/connect/status a nemá generation ani pořadový guard. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-32).

<a id="symbol-800062a38677b127"></a>

## `_OuraConnectionTileState._disconnect.@setState:1`

`SYMBOL-800062a38677b127` · callback · deklarace ř. 365; původní rozsah 365–365 včetně případného úvodního komentáře.

```dart
void Function()
```

Jde o odvozený kontrakt konkrétní anonymní role, nikoli samostatně pojmenovanou deklaraci v souboru. Role už patří do 38. U VoidCallback je případná hodnota assignment ignorovaná kontraktem setState.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zobrazí odpojenou větev po úspěšné serverové odpovědi. |
| Vstupy | Bez parametrů; State. |
| Výstup | VoidCallback pro setState, assignment hodnota se v tomto použití ignoruje. |
| Postup a větve | Přiřadí pouze connected=false. |
| Možné účinky při volání | Jedna RAM změna, bez smazání status, snapshotu nebo poznámek. |
| Chyby a meze | Neověří stav novým GET a nemaže serverové zdravotní záznamy. Vnější caller kontroluje mounted. |
| Volající a souvislosti | _disconnect po await api.disconnect. |
| Čas a souběh | Synchronní callback po serverové odpovědi; pozdní jiný stavový request může connected znovu změnit. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-33).

<a id="symbol-440b40a3aa41fe97"></a>

## `_OuraConnectionTileState._mrtveSpojeni`

`SYMBOL-440b40a3aa41fe97` · method · deklarace ř. 379; původní rozsah 369–426 včetně případného úvodního komentáře.

```dart
Widget _mrtveSpojeni(BuildContext context)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví výstražný obsah pro serverem indikované potřebné opětovné připojení. |
| Vstupy | Povinný BuildContext context, který tělo této metody nepoužívá; čte connecting flag. Samotný status není jejím parametrem. |
| Výstup | Widget Column s Připojení vypršelo, vysvětlením a akcemi Odpojit/Připojit znovu. |
| Postup a větve | Sestaví červený badge, pevný český text a dvě tlačítka v daném pořadí. Obě během connecting vypne; samotný sync zde nevytváří. |
| Možné účinky při volání | Jen vytváří widget konfigurace a ukládá callback odkazy, při buildu neposílá disconnect ani connect. |
| Chyby a meze | Volbu větve zajišťuje build přes connected a needsReconnect==true. Pevný text není nová diagnostika příčiny; backend bit je časový indikátor podle zvláštní karty. |
| Volající a souvislosti | Connected mrtvá větev build, dále obalená unknown a connect poznámkou. |
| Čas a souběh | Synchronní builder bez await. Tlačítkové efekty nastanou teprve při pozdějším stisku podle tehdejšího State. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `context` | `BuildContext`, povinný poziční | Bez defaultu | Povinný BuildContext předaný builderu; aktuální tělo této metody jej vůbec nepoužívá. Sám nezajišťuje aktuálnost síťového stavu ani account generation. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-34).

<a id="symbol-40dfab3a2bcb4e95"></a>

## `_OuraConnectionTileState._stavNeznamy`

`SYMBOL-40dfab3a2bcb4e95` · method · deklarace ř. 429; původní rozsah 428–436 včetně případného úvodního komentáře.

```dart
List<Widget> _stavNeznamy()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví varování, že poslední diagnostický stav nebyl získán. |
| Vstupy | Bez parametrů; pevný český text a barva. |
| Výstup | `List<Widget>` obsahující text a mezeru. |
| Postup a větve | Vrátí varování o neodpovídajícím serveru a možném stáří zobrazeného stavu. |
| Možné účinky při volání | Pouze vytváří widgety; neprovádí GET ani odpojení. |
| Chyby a meze | Text nerozlišuje konkrétní příčinu výjimky; samo varování nezpřístupňuje tlačítko refresh. |
| Volající a souvislosti | Build ve všech relevantních větvích při statusUnknown. |
| Čas a souběh | Synchronní tvorba při buildu, bez vlastního timeru nebo obnovení. |

**Parametry:** žádné explicitní; zachycený stav a callback proměnné jsou uvedené ve vstupech.

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-35).

<a id="symbol-85d1c0261493c4d6"></a>

## `_OuraConnectionTileState._poznamkaPripojeni`

`SYMBOL-85d1c0261493c4d6` · method · deklarace ř. 441; původní rozsah 438–464 včetně případného úvodního komentáře.

```dart
List<Widget> _poznamkaPripojeni(BuildContext context)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví průběžnou či varovnou poznámku připojení pro připojené větve. |
| Vstupy | Povinný BuildContext context, aktuální connectNote a connectNoteWarn/connecting. |
| Výstup | `List<Widget>`; při note=null prázdný seznam, jinak text a případně Obnovit stav. |
| Postup a větve | Lokálně vezme note; vybere oranžovou nebo neutrální barvu. Při warningu přidá refresh tlačítko zakázané jen během connecting. |
| Možné účinky při volání | Vytváří konfigurace widgetů a callback odkaz; GET vznikne až při stisku. |
| Chyby a meze | Není všeobecné refresh tlačítko pro libovolný unknown status. Refresh flag samostatně neexistuje. |
| Volající a souvislosti | Build v připojené běžné i needsReconnect větvi; odpojená větev má obdobný vlastní inline blok. |
| Čas a souběh | Synchronní snapshot note pro daný build. Callback po pozdějším stisku čte aktuální State. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `context` | `BuildContext`, povinný poziční | Bez defaultu | Kontext widgetového stromu pro builder a jeho theme. Sám nezajišťuje aktuálnost síťového stavu ani account generation. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-36).

<a id="symbol-a150c787a67a6c58"></a>

## `_OuraConnectionTileState.build`

`SYMBOL-a150c787a67a6c58` · method · deklarace ř. 467; původní rozsah 466–641 včetně případného úvodního komentáře.

```dart
Widget build(BuildContext context)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Podle známého RAM stavu vytvoří skutečně dostupný obsah a akce Oura. |
| Vstupy | Povinný BuildContext context a State pole/konstanty; status může být null nebo dřívější. |
| Výstup | Widget pro loading, připojenou běžnou/reconnect nebo odpojenou větev. |
| Postup a větve | Nejdřív loading vrací ukazatel. Při connected má needsReconnect=true přednost; jinak odvodí scope badge, výčet, chybějící SpO2, poznámku a sync výsledek, pak sync/disconnect. Odpojená větev je `ValueListenableBuilder` nad `ServerConfig.moduly`: při `_nenastavenaChybou` nebo `ouraNenastavenaNaServeru(moduly: moduly)` ukáže jen případné varování neznámého stavu a lokalizovaný text `ouraNotConfiguredOnServer` v barvě `context.gb.warn` a připojení nenabídne. Jinak `_nepripojeno(context)` vykreslí popis, connect a případnou note/refresh. Unknown přidává varování bez smazání staré větve. |
| Možné účinky při volání | Vytváří widgety a callback odkazy; samo nevykonává HTTP nebo launchUrl. Po změně State ovlivní povolení tlačítek. |
| Chyby a meze | Zelený badge není důkaz nových měření, null reconnect nezakáže běžnou větev. Stav sync tlačítka řídí jen syncing, běžný disconnect nemá busy guard. Vnitřní texty jsou pevně české kromě věty o nenastavené Ouře, která jde z lokalizace. |
| Volající a souvislosti | Flutter build při vložení a změnách State či zděděného kontextu. |
| Čas a souběh | Synchronní sestavení z okamžitých RAM hodnot. Neawaituje síť a neplánuje interval sám; při odstranění dítěte parentem zaniká tato State session. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `context` | `BuildContext`, povinný poziční | Bez defaultu | Kontext widgetového stromu pro builder a jeho theme. Sám nezajišťuje aktuálnost síťového stavu ani account generation. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-37).

<a id="symbol-30b178da3a4272e0"></a>

## `ouraPripojeniPotvrzeno`

`SYMBOL-30b178da3a4272e0` · function · deklarace ř. 725; původní rozsah 709–737 včetně případného úvodního komentáře.

```dart
bool ouraPripojeniPotvrzeno({ required OuraStatus? pred, required OuraStatus ted, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Posoudí, zda nový status postačuje k potvrzení připojovacího pokusu. |
| Vstupy | Povinné pojmenované OuraStatus? pred a OuraStatus ted; nullable pred se musí výslovně předat. |
| Výstup | bool dle stavu spojení a změn vybraných polí. |
| Postup a větve | Odmítne ted.connected=false a ted.needsReconnect=true. Pred=null nebo pred.connected=false pak ihned přijme. Jinak vyžaduje OR: ted.expiresAt nenull a jiný text; pred.needsReconnect=true; nebo pred.spo2Authorized=false a ted.spo2Authorized=true. |
| Možné účinky při volání | Čisté čtení objektů a textové porovnání, bez HTTP, hodin nebo mutace. |
| Chyby a meze | Neověřuje OAuth kód/token podpis, účtovou totožnost ani chronologický vzestup expiry. Null reconnect není blokace; pro první připojení není změna expiry nutná a dříve mrtvý pred dovolí i současný reconnect=null. Ani prázdný expiresAt není null a při textovém rozdílu může projít; helper nevyžaduje scopesKnown ani úplné grants. Prázdný řetězec je zde fault/legacy DTO scénář, ne tvrzení o aktuálním isoformat výstupu backendu. |
| Volající a souvislosti | Poll probe a _refreshStatus; selected HUB01 testy odkazují přímo. |
| Čas a souběh | Synchronní čistá funkce nad předanými snapshoty. Změna textového formátu expiry může dát rozdíl i pro stejný okamžik; sama neřeší pořadí odpovědí. |

### Parametry

| Parametr | Typ a povinnost | Default | Význam a validace |
|---|---|---|---|
| `pred` | `OuraStatus?`, povinný pojmenovaný | Bez defaultu | Snapshot před připojovacím pokusem; null odpovídá bez známého dřívějšího connected stavu. Povinně předávaný nullable parametr; pred=null má vlastní early-true větev po kontrolách ted. Jednotka se nevztahuje. |
| `ted` | `OuraStatus`, povinný pojmenovaný | Bez defaultu | Posuzovaný nový stav po status GET. Connected musí být true a needsReconnect nesmí být true; ostatní přesné OR větve jsou v kartě. Jednotka se nevztahuje. |

[Konkrétní neprovedený příklad](../../technika/oura-pripojeni-v-mobilu.md#oura38-ex-38).

## Pole a konstanty

Každá následující deklarace je sekundární položka, **nikoli nová funkce**. Její čtení a pozdější účinek volající metody jsou odlišené.

### `_loading`

Ř. 68 · typ `bool` · počáteční/konstantní definice `true`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Řídí pouze úvodní načítací větev. |
| Vstupy | bool; počáteční nebo konstantní definice true |
| Výstup | True před prvním dokončeným load, false po jeho úspěchu nebo catch. |
| Postup a větve | _loadStatus nastaví false v obou setState větvích; další reload jej nevrací true. |
| Možné účinky při volání | _loadStatus nastaví false v obou setState větvích; další reload jej nevrací true. |
| Chyby a meze | False není potvrzení dostupného serveru; catch současně zapne unknown. |
| Volající a souvislosti | build jej vyhodnocuje jako první guard. |
| Čas a souběh | RAM jednoho State; první GET není awaitován initState a po novém State začne znovu true. |

### `_connected`

Ř. 69 · typ `bool` · počáteční/konstantní definice `false`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určuje větev integrace podle posledního přijatého statusu nebo lokálního disconnect úspěchu. |
| Vstupy | bool; počáteční nebo konstantní definice false |
| Výstup | Bool posledního úspěšného status.connected; po disconnect false. |
| Postup a větve | _loadStatus úspěch přepíše hodnotou serveru, _disconnect úspěch nastaví false; load catch ji ponechá. |
| Možné účinky při volání | _loadStatus úspěch přepíše hodnotou serveru, _disconnect úspěch nastaví false; load catch ji ponechá. |
| Chyby a meze | Není důkaz platného tokenu nebo čerstvých dat; needsReconnect a unknown jsou oddělené. |
| Volající a souvislosti | build, _connect snapshot a wasConnected. |
| Čas a souběh | Není chráněn sekvencí odpovědí; pozdní GET jej může přepsat po jiné akci. |

### `_syncing`

Ř. 70 · typ `bool` · počáteční/konstantní definice `false`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označuje rozpracovanost konkrétního ručního sync volání pro tlačítko. |
| Vstupy | bool; počáteční nebo konstantní definice false |
| Výstup | True mezi úvodním a dosaženým závěrečným setState _sync. |
| Postup a větve | _sync nastaví true před try a obvykle false až za try/catch. |
| Možné účinky při volání | _sync nastaví true před try a obvykle false až za try/catch. |
| Chyby a meze | Není celkový busy ani counter; výjimka uvnitř catch UI může přeskočit reset mimo finally. |
| Volající a souvislosti | build vypíná Synchronizovat a mění ikonu. |
| Čas a souběh | RAM flag bez method-level mutexu, jiný druh akcí může běžet současně. |

### `_connecting`

Ř. 71 · typ `bool` · počáteční/konstantní definice `false`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označuje připojovací pokus a řídí část zákazů ovládání. |
| Vstupy | bool; počáteční nebo konstantní definice false |
| Výstup | True po začátku _connect, false po jeho mounted finally. |
| Postup a větve | _connect jej nastavuje v první a poslední closure. |
| Možné účinky při volání | _connect jej nastavuje v první a poslední closure. |
| Chyby a meze | Normální disconnect a sync nemají stejný guard; nejde o in-flight zámek více _connect. |
| Volající a souvislosti | Connect/regrant tlačítka, expired disconnect, refresh tlačítko a resumed guard. |
| Čas a souběh | Žije během login-url/launch/poll; u zaniklého State se závěrečná UI mutace přeskočí. |

### `_status`

Ř. 74 · typ `OuraStatus?` · počáteční/konstantní definice `null`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uchová celou poslední úspěšnou serverovou diagnostiku včetně scopes. |
| Vstupy | OuraStatus?; počáteční nebo konstantní definice null |
| Výstup | OuraStatus nebo null před prvním úspěchem. |
| Postup a větve | Pouze úspěšný _loadStatus jej přepíše; catch a disconnect jej nemažou. |
| Možné účinky při volání | Pouze úspěšný _loadStatus jej přepíše; catch a disconnect jej nemažou. |
| Chyby a meze | Může být starý nebo nepatřit k pořadí poslední vyvolané akce; unknown jej explicitně nečistí. |
| Volající a souvislosti | Build scope/reconnect, _connect předchozí snapshot, poll a refresh potvrzení. |
| Čas a souběh | RAM snapshot s final modelovými poli; bez pořadového/účtového guardu v tomto widgetu. |

### `_lastSyncNote`

Ř. 78 · typ `String?` · počáteční/konstantní definice `null`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Ponechá poslední text ručního syncu i po doběhnutí snackbar. |
| Vstupy | String?; počáteční nebo konstantní definice null |
| Výstup | Null nebo zpráva výsledku/chyby v této State session. |
| Postup a větve | _sync zapisuje sestavené note nebo catch text; disconnect je nemaže. |
| Možné účinky při volání | _sync zapisuje sestavené note nebo catch text; disconnect je nemaže. |
| Chyby a meze | Není trvalý log, čas posledního měření ani záruka nových dat. V mrtvé/odpojené větvi může být uložená a nezobrazená. |
| Volající a souvislosti | Build zobrazuje jen v běžné connected větvi při nonnull. |
| Čas a souběh | Zánik State při sbalení nebo odchodu poznámku ukončí; nová instance začíná null. |

### `_lastSyncOk`

Ř. 79 · typ `bool` · počáteční/konstantní definice `true`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určí neutrální či oranžový styl poslední sync poznámky. |
| Vstupy | bool; počáteční nebo konstantní definice true |
| Výstup | Bool podle error/skipped/partial/ostatní klasifikace, default true bez note. |
| Postup a větve | _sync uloží lokální ok nebo v catch false. |
| Možné účinky při volání | _sync uloží lokální ok nebo v catch false. |
| Chyby a meze | True samotné není důkaz completed ani přítomných měření; skipped má také true. |
| Volající a souvislosti | Build barví lastSyncNote; snackbar používá zachycený lokální ok. |
| Čas a souběh | RAM společně zapisovaná s note v jedné synchronní closure, bez vazby na trvalou serverovou stopu. |

### `_statusUnknown`

Ř. 83 · typ `bool` · počáteční/konstantní definice `false`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rozliší chybu posledního load od dřívějšího připojovacího stavu. |
| Vstupy | bool; počáteční nebo konstantní definice false |
| Výstup | True po zachyceném load selhání, false po úspěšném load. |
| Postup a větve | _loadStatus jej v úspěšné/catch closure přepíná; disconnect ani sync catch jej přímo neřeší. |
| Možné účinky při volání | _loadStatus jej v úspěšné/catch closure přepíná; disconnect ani sync catch jej přímo neřeší. |
| Chyby a meze | Je to neznámo, nikoli connected=false nebo důkaz chyby samotného Oura cloudu. |
| Volající a souvislosti | Build warning a probe/refresh odmítnutí potvrzení. |
| Čas a souběh | Může souběžně existovat se starým zeleným badge; trvá do dalšího úspěšného load nebo zániku State. |

### `_connectNote`

Ř. 87 · typ `String?` · počáteční/konstantní definice `null`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Nese průběh a nepotvrzený/chybový výsledek připojovacího pokusu. |
| Vstupy | String?; počáteční nebo konstantní definice null |
| Výstup | Null bez poznámky, jinak pevný text nebo text s výjimkou. |
| Postup a větve | _connect a _refreshStatus mění na ověřování, radu/chybu nebo null při potvrzení. |
| Možné účinky při volání | _connect a _refreshStatus mění na ověřování, radu/chybu nebo null při potvrzení. |
| Chyby a meze | Disconnect ji nemaže a nejde o serverový trvalý stav ani prokázanou chybu OAuth. |
| Volající a souvislosti | _poznamkaPripojeni v connected větvích a inline disconnected build. |
| Čas a souběh | RAM jedné instance; překryvné refresh/load/connect může později změnit pozorovanou kombinaci. |

### `_connectNoteWarn`

Ř. 90 · typ `bool` · počáteční/konstantní definice `false`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určí varovnou barvu, Obnovit stav a podmínku resumed refresh. |
| Vstupy | bool; počáteční nebo konstantní definice false |
| Výstup | True při nepotvrzení/launch false/chybě; false při začátku ověření nebo potvrzení. |
| Postup a větve | Píšou jej _connect a _refreshStatus v konkrétních synchronních closures. |
| Možné účinky při volání | Píšou jej _connect a _refreshStatus v konkrétních synchronních closures. |
| Chyby a meze | Není roven statusUnknown; unknown bez poznámky nemusí zobrazit Obnovit stav. |
| Volající a souvislosti | Build poznámky a didChangeAppLifecycleState. |
| Čas a souběh | Resumed se dotazuje jen při true a !connecting; začátek refresh jej synchronně vymaže. |

### `_connectPollInterval`

Ř. 94 · typ `Duration` · počáteční/konstantní definice `Duration(seconds: 1)`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určí prodlevu mezi neúspěšnými Oura probe. |
| Vstupy | Duration; počáteční nebo konstantní definice Duration(seconds: 1) |
| Výstup | Konstantní Duration jedné sekundy. |
| Postup a větve | Pouze čtení konstanty; delay provádí delegovaný pollUntil až po práci probe a deadline kontrole. |
| Možné účinky při volání | Pouze čtení konstanty; delay provádí delegovaný pollUntil až po práci probe a deadline kontrole. |
| Chyby a meze | Neznamená přesně jeden request za sekundu, protože se přičítá práce a platformní plánování. |
| Volající a souvislosti | _pollUntilConnected parametr interval. |
| Čas a souběh | První probe nečeká; další pause následuje jen po neúspěchu před deadline. |

### `_connectPollTimeout`

Ř. 95 · typ `Duration` · počáteční/konstantní definice `Duration(seconds: 15)`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určí wall-clock deadline opakovacího helperu. |
| Vstupy | Duration; počáteční nebo konstantní definice Duration(seconds: 15) |
| Výstup | Konstantní Duration patnácti sekund. |
| Postup a větve | Pouze čtení; pollUntil z ní vytvoří DateTime.now().add(timeout). |
| Možné účinky při volání | Pouze čtení; pollUntil z ní vytvoří DateTime.now().add(timeout). |
| Chyby a meze | Není tvrdý timeout HTTP; po await probe se true vyhodnotí před deadline. Posun hodin může ovlivnit skutečnou dobu. |
| Volající a souvislosti | _pollUntilConnected parametr timeout. |
| Čas a souběh | Deadline vzniká při spuštění pollu po launch Future, nikoli až po dokončení OAuth nebo povinně po návratu do mobilu. |

### `_predOAuth`

Ř. 99 · typ `OuraStatus?` · počáteční/konstantní definice `null`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uchová porovnávací stav před zahájením připojovacího pokusu. |
| Vstupy | OuraStatus?; počáteční nebo konstantní definice null |
| Výstup | Předchozí status pouze když _connected bylo true; jinak null. |
| Postup a větve | _connect nastaví snapshot, potvrzený _connect nebo _refreshStatus jej smaže; neúspěch a disconnect jej ponechají. |
| Možné účinky při volání | _connect nastaví snapshot, potvrzený _connect nebo _refreshStatus jej smaže; neúspěch a disconnect jej ponechají. |
| Chyby a meze | Null může znamenat neznámý předchozí status a dovoluje early-true; není serverový nonce nebo přímé ověření nového tokenu. |
| Volající a souvislosti | ouraPripojeniPotvrzeno přes probe/refresh. |
| Čas a souběh | Snapshot z počátku metody; je RAM State bez account-generation tagu a zanikne s kartou. |

### `_scopeLabels`

Ř. 149 · typ `Map<String, String>` · počáteční/konstantní definice `const mapa10: daily/heartrate/personal/spo2/workout/session/tag/daily_sleep/sleep/readiness`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Překládá známé povolené kategorie a klíče dílčích chyb. |
| Vstupy | `Map<String, String>`; počáteční nebo konstantní definice const mapa10: daily/heartrate/personal/spo2/workout/session/tag/daily_sleep/sleep/readiness |
| Výstup | České labely; lookup mimo mapu se vrací jako bare suffix v helperu. |
| Postup a větve | Neměnná mapa, sama nemá I/O nebo stavový algoritmus. |
| Možné účinky při volání | Neměnná mapa, sama nemá I/O nebo stavový algoritmus. |
| Chyby a meze | Popisek není validační allowlist ani důkaz uděleného scope. Nepoužívá ARB lokalizaci. |
| Volající a souvislosti | _scopeLabel; nepřímí callers build a sync map. |
| Čas a souběh | Synchronní statická deklarace, bez prodlevy a závislosti na datu. |

### Přesná mapa popisků

| Klíč | Český popisek |
|---|---|
| `daily` | denní souhrny (spánek, readiness) |
| `heartrate` | tepová frekvence |
| `personal` | základní profil |
| `spo2` | okysličení krve (SpO2) |
| `workout` | tréninky |
| `session` | relaxace |
| `tag` | štítky |
| `daily_sleep` | skóre spánku |
| `sleep` | spánek |
| `readiness` | připravenost |
