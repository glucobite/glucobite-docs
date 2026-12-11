# Reference nastavení Health Connectu

[Technický výklad](../../technika/health-connect-nastaveni.md) · [Postup pro uživatele](../../uzivatel/health-connect.md)

Zdroj: `mobile/lib/presentation/pages/garmin/garmin_setup_page.dart`. Celý soubor, všech 19 vlastních definic včetně čtyř callbacků. Raw ID/signatury/ranges se zachovávají; níže je přesný doplňkový začátek deklarace bez úvodních komentářů a anotací. Offsety v důkazech jsou jednotky UTF-16 Dart, konce exclusive. Jediný nový parser nic neimportoval z aplikace ani nerozlišoval runtime.

<a id="symbol-854cc149189318b6"></a>
## requestFeedbackMessage

**ID:** `SYMBOL-854cc149189318b6`. Raw rozsah 16–37; deklarace od řádku 21.

```dart
String requestFeedbackMessage(HealthConnectRequestResult r)
```

**Účel:** Vybere jedinou českou zpětnou vazbu po žádosti o oprávnění podle výsledného modelu, bez vlastního systémového dotazu.

**Vstupy:** Nenulový HealthConnectRequestResult r; čte status.isGranted/isUnknown/missingLabels a odvozené systemWontAskAgain/dialogUnavailable. changed nepoužívá přímo.

**Výstup:** String jedné z pěti vět: uděleno; neověřeno; Android už dialog nezobrazí + chybějící skupiny; dialog nešel otevřít + skupiny; Chybí ještě + skupiny.

**Postup:** Pořadí priorit: granted → unknown → systemWontAskAgain → dialogUnavailable → běžně chybí. První splněná větev vyhrává, také při rozporném injektovaném modelu. Seznam skupin jen interpoluje.

**Vedlejší účinky:** Žádný I/O ani změna stavu. Funkce neověřuje oprávnění, datové čtení, Android flags ani skutečné zobrazení dialogu.

**Chyby a meze:** Nemá catch ani vlastní validaci modelu. systemWontAskAgain je vlastní úsudek služby z nulového růstu počtu granted a dvou příznaků, nikoli měření počtu odmítnutí; text není nezávislý platformový důkaz.

**Skuteční volající:** _GarminSetupPageState._requestPermissions po dokončení případného fetch; zdejší ostatní metody helper nevolají.

**Čas a souběh:** Synchronní čistý výběr; stav je snímek dodaného výsledku. Pozdější odvolání oprávnění ani úspěch načtení dat se z věty nedají odvodit.

<a id="symbol-83ef4dcebb7e660c"></a>
## GarminSetupPage

**ID:** `SYMBOL-83ef4dcebb7e660c`. Raw rozsah 39–65; deklarace od řádku 54.

```dart
class GarminSetupPage extends StatefulWidget
```

**Účel:** Veřejný StatefulWidget obrazovky Nastavení zdraví pro místní Health Connect; historický název Garmin neznamená Garmin SSO nebo párování hodinek.

**Vstupy:** Volitelné závislosti HealthConnectService? healthConnect a UrlOpener? openUrl plus widget key.

**Výstup:** Widget vytvářející _GarminSetupPageState; vlastní obsah se sestavuje až v build stavu.

**Postup:** Uchová dvě final vstřikované závislosti a deleguje vytvoření stavu. Žádné pole pro přihlašovací údaje nebo výběr priority zdrojů.

**Vedlejší účinky:** V samotném konstrukčním obalu žádný I/O; následný životní cyklus stavu zjišťuje dostupnost, oprávnění a cache.

**Chyby a meze:** Bez validační vrstvy. Null znamená použít GetIt a url_launcher, nikoli chybějící připojení.

**Skuteční volající:** Aktivní GoRoute /garmin-setup v app_router.dart; přímý řádek Health Connect v HealthHubPage i podmíněné Připojit pro health_connect míří na tuto route.

**Čas a souběh:** Každá instance dostane nový State; widget nedrží singleton stav oprávnění. Chování skutečné instalované verze zde nebylo spuštěno.

<a id="symbol-ceeb3a8ec7136078"></a>
## GarminSetupPage.new

**ID:** `SYMBOL-ceeb3a8ec7136078`. Raw rozsah 55–55; deklarace od řádku 55.

```dart
const GarminSetupPage({super.key, this.healthConnect, this.openUrl})
```

**Účel:** Konstantní pojmenovanými argumenty řízený konstruktor stránky, umožňující nahradit službu a otevírání URL.

**Vstupy:** super.key, nullable healthConnect, nullable openUrl; všechny bez required a s výchozím null.

**Výstup:** GarminSetupPage s přesně uloženými final referencemi.

**Postup:** Pouze přiřazení field formals a předání key rodiči; žádné připojování Garminu ani automatické oprávnění.

**Vedlejší účinky:** Žádný I/O, preferences ani systémový dialog v konstruktoru.

**Chyby a meze:** Žádný assert nebo sanitizace URL openeru. Chování injekce a její chyby se projeví až při volání stavu.

**Skuteční volající:** GoRoute builder vytváří const GarminSetupPage() s výchozími produkčními závislostmi; žádná druhá aktivní konstrukce v lib nenalezena.

**Čas a souběh:** Konstantní widget není potvrzení dřívějšího systémového stavu; initState provádí nové asynchronní zjišťování.

<a id="symbol-b06e55ea51039883"></a>
## GarminSetupPage.createState

**ID:** `SYMBOL-b06e55ea51039883`. Raw rozsah 63–64; deklarace od řádku 64.

```dart
State<GarminSetupPage> createState()
```

**Účel:** Vytvoří interní stav vlastní obrazovky Health Connect.

**Vstupy:** Bez parametrů; instance veřejného widgetu.

**Výstup:** Nový _GarminSetupPageState typu State\<GarminSetupPage>.

**Postup:** Přímý výrazový návrat konstrukce stavu; nepředává kopii oprávnění ani dat.

**Vedlejší účinky:** V této metodě žádný nativní dotaz nebo navigace.

**Chyby a meze:** Bez catch; platí kontrakt Flutter vytvoření State.

**Skuteční volající:** Flutter při vložení GarminSetupPage do stromu.

**Čas a souběh:** Vytvoření stavu předchází initState a jeho kontrole; nejde o sdílený cache servis.

<a id="symbol-e0e982ce88616d26"></a>
## _GarminSetupPageState

**ID:** `SYMBOL-e0e982ce88616d26`. Raw rozsah 67–431; deklarace od řádku 67.

```dart
class _GarminSetupPageState extends State<GarminSetupPage>
```

**Účel:** Drží dostupnost, tříhodnotový stav oprávnění, seznam zdrojů a chybu pouze pro jednu otevřenou stránku.

**Vstupy:** widget.healthConnect/openUrl; jinak _hc lazy final z GetIt. Výchozí loading=true, available=false, status unknown(zatím nezjištěno), zdroje prázdné, chyba null.

**Výstup:** Stavová obrazovka a akce požádání/otevření systému; seznam zdrojů jsou texty dodané službou.

**Postup:** initState zavolá kontrolu. Getter unknown spojuje výjimku kontroly s unknown při dostupnosti; connected kontroluje pouze error null a granted. Build má vlastní pořadí větví pro dostupnost a akce.

**Vedlejší účinky:** Delegované čtení cache/oprávnění, možný fetch dnešních dat, externí URL/HC settings a SnackBar. Sama stránka nevolá uploadDaily/uploadHr ani nemění záměr nebo prioritu zdrojů.

**Chyby a meze:** Výjimky kontroly/žádosti/PlayStore jsou řešeny různě; settings nemá vlastní catch. GetIt lookup patří do lazy _hc, nikoli do konstruktoru. Chybějící registrace může být zachycena v check/request, nikoli zaručeně ve všech cestách.

**Skuteční volající:** GarminSetupPage.createState; injekce HealthConnectService v injection.dart; route a HealthHubPage.

**Čas a souběh:** Žádný busy flag pro žádost ani generace/CAS kontroly, žádný WidgetsBindingObserver pro refresh této stránky při resumed. mounted brání pozdnímu setState, ale neřadí dokončení souběžných běhů ani neruší jejich práci.

<a id="symbol-c7037fcbab4bc031"></a>
## _GarminSetupPageState._unknown

**ID:** `SYMBOL-c7037fcbab4bc031`. Raw rozsah 83–86; deklarace od řádku 85.

```dart
bool get _unknown
```

**Účel:** Určí, zda se má stav stránky prezentovat jako neověřený.

**Vstupy:** _statusError, _available a _status.isUnknown.

**Výstup:** bool: error != null OR (available AND status.isUnknown).

**Postup:** Výjimka kontroly má prioritu bez ohledu na available. Prostá nedostupnost s unknown výchozím modelem sama unknown nevytváří.

**Vedlejší účinky:** Bez I/O nebo změny modelu.

**Chyby a meze:** Nenahrazuje odmítnutí oprávnění ani důkaz nedostupnosti. Bez lokálního catch, hodnoty jsou součást stavu.

**Skuteční volající:** build: ikona, hlavní text/barva, vysvětlení, Zkusit znovu, otazníky skupin a větev nastavení.

**Čas a souběh:** Synchronní odvození z momentálního stavu; nemá expiraci snímku ani systémový refresh.

<a id="symbol-d5b3b4ea8238f09d"></a>
## _GarminSetupPageState._connected

**ID:** `SYMBOL-d5b3b4ea8238f09d`. Raw rozsah 87–87; deklarace od řádku 87.

```dart
bool get _connected
```

**Účel:** Určí zelené zobrazení úplně uděleného stavu bez chyby kontroly.

**Vstupy:** _statusError a _status.isGranted; _available v tomto výrazu není.

**Výstup:** bool přesně error == null AND status.isGranted.

**Postup:** Přímá konjunkce. Nezjišťuje, zda dorazila měření, zda byla odeslána na server ani zda fungují hodinky.

**Vedlejší účinky:** Bez I/O a bez změny stavu.

**Chyby a meze:** Zelené Připojeno není potvrzení čerstvých dat nebo CGM. Model grant předpokládá šest skupin podle služby; getter je znovu nepřepočítává.

**Skuteční volající:** build: hlavní ikona/barva/text a větev Aktualizovat oprávnění, pokud předchozí akční větve nevyhrály.

**Čas a souběh:** Čte poslední model stránky; může zestárnout po změně oprávnění jinde.

<a id="symbol-7824e9a03788eaac"></a>
## _GarminSetupPageState.initState

**ID:** `SYMBOL-7824e9a03788eaac`. Raw rozsah 89–93; deklarace od řádku 90.

```dart
void initState()
```

**Účel:** Po inicializaci Flutter State odstartuje první kontrolu stavu.

**Vstupy:** Bez parametrů; nově vytvořený stav.

**Výstup:** void; Future _checkStatus neawaituje a nevrací volajícímu.

**Postup:** Nejprve super.initState(), poté _checkStatus(). Výchozí _loading už je true, kontrola jej znovu nastaví.

**Vedlejší účinky:** Zahájí asynchronní dostupnost/oprávnění/cache přes kontrolu.

**Chyby a meze:** Nemá vlastní catch nebo čekání. Zachycení běžné chyby služby je v _checkStatus; pro neukončený Future nemá stránka vlastní deadline.

**Skuteční volající:** Flutter životní cyklus po createState.

**Čas a souběh:** Jednou na život State. Nenahrazuje resumed listener; po návratu ze systémových nastavení se samotné initState neopakuje, pokud stránka zůstala živá.

<a id="symbol-92214d4c30e999be"></a>
## _GarminSetupPageState._checkStatus

**ID:** `SYMBOL-92214d4c30e999be`. Raw rozsah 95–129; deklarace od řádku 95.

```dart
Future<void> _checkStatus()
```

**Účel:** Obnoví dostupnost, oprávnění a textový seznam zdrojů z cache a vyvede dokončený pokus z loading stavu.

**Vstupy:** _hc; bez parametrů. Lokální výchozí available=false, unknown status, empty sources a error null.

**Výstup:** Future\<void>; publikuje available/status/sources/error/loading do stavu, pouze je-li stránka ještě mounted.

**Postup:** Začátek loading=true/error=null; await isAvailable; jen při true checkPermissions; potom vždy getCachedData (i při unavailable). V jediném catch nastaví obecný český error. Před závěrečným setState mounted guard.

**Vedlejší účinky:** Čte službu a její cache; checkPermissions může best-effort aktualizovat heartbeat bridge. Sama nevolá fetchTodayData, neodesílá souhrn a nemění oprávnění.

**Chyby a meze:** Běžnou výjimku v libovolném kroku loguje a ukáže Stav Health Connectu se nepodařilo zjistit. Zkuste to prosím znovu. Také chyba cache po úspěšném permission dotazu vyvolá celkový error. Část již získaných lokálních hodnot se při chybě uchová.

**Skuteční volající:** initState, Zkusit znovu v unknown UI a _openHealthConnectSettings po dokončení openSettings.

**Čas a souběh:** Žádný lokální timeout/serializace/generation. Dokončený zachycený pokus vypne loading, neukončená závislost jej může držet. Překryté kontroly mohou dokončit v opačném pořadí. mounted pouze zabrání závěrečnému zápisu po zrušení stránky.

<a id="symbol-21c85d277d460d7e"></a>
## _GarminSetupPageState._checkStatus.@setState:1

**ID:** `SYMBOL-21c85d277d460d7e`. Raw rozsah 96–99; deklarace od řádku 96.

```dart
()
```

**Stálá role callbacku:** `status_check_started`; původní raw jméno a ID se nemění.

**Účel:** Označí začátek kontroly zobrazením loading a odstraněním předchozí chyby.

**Vstupy:** Uzavřený State; žádné argumenty callbacku.

**Výstup:** void; _loading=true a _statusError=null.

**Postup:** Dvě synchronní přiřazení v setState před prvním await. Starý status, available a seznam zdrojů se zde nemažou.

**Vedlejší účinky:** Požádá Flutter o obnovu; build při loading skryje obsah za indikátor.

**Chyby a meze:** Bez vlastního catch; volající před tímto úvodním setState nekontroluje mounted.

**Skuteční volající:** _checkStatus přes první setState.

**Čas a souběh:** Role status_check_started; neznamená nový výsledek ani vynulování oprávnění.

<a id="symbol-6875b14112fe5025"></a>
## _GarminSetupPageState._checkStatus.@setState:2

**ID:** `SYMBOL-6875b14112fe5025`. Raw rozsah 122–128; deklarace od řádku 122.

```dart
()
```

**Stálá role callbacku:** `status_check_published`; původní raw jméno a ID se nemění.

**Účel:** Zveřejní lokální výsledek dokončené kontroly a ukončí loading.

**Vstupy:** Captured available, status, sources, error vytvořené v _checkStatus.

**Výstup:** void; přiřadí pět polí včetně _loading=false.

**Postup:** Bez dalšího systémového ověřování kopíruje čtyři výsledkové hodnoty a vypíná indikátor. Provede se až po mounted guard.

**Vedlejší účinky:** Jediná společná publikace úspěchu i zachycené chyby kontroly.

**Chyby a meze:** error může být neprázdný i při available=true a granted statusu, např. po selhání cache; _connected jej správně blokuje. Žádná validace pořadí dokončení.

**Skuteční volající:** _checkStatus přes druhý setState.

**Čas a souběh:** Role status_check_published; mounted guard nepředstavuje generační ochranu proti staršímu souběžnému výsledku.

<a id="symbol-68c292442bf0d91f"></a>
## _GarminSetupPageState._requestPermissions

**ID:** `SYMBOL-68c292442bf0d91f`. Raw rozsah 131–171; deklarace od řádku 138.

```dart
Future<void> _requestPermissions()
```

**Účel:** Vyžádá oprávnění přes službu, převezme následně zjištěný status a podle něj zkusí načíst dnešní data pro seznam zdrojů.

**Vstupy:** _hc.requestPermissions; výsledek HealthConnectRequestResult. Bez parametrů, dostupnost stránky předem znovu nezjišťuje.

**Výstup:** Future\<void>; status/error, případně sources a závěrečný SnackBar s requestFeedbackMessage, zelený pouze při status.isGranted.

**Postup:** Catch žádosti → chybový SnackBar jen mounted a return. Po výsledku mounted guard, status=result.status/error=null. Při canAttemptRead await fetchTodayData; jen data!=null a mounted mění seznam. Fetch výjimku pouze loguje. Poslední mounted guard a feedback.

**Vedlejší účinky:** Může otevřít nativní permission dialog; služba před/po kontroluje stav, následné čtení může použít cache fallback. Stránka sama neodesílá data na server a nemění available ani loading.

**Chyby a meze:** Výjimka žádosti: Oprávnění se nepodařilo vyžádat. Zkuste to prosím znovu. Chyba/null fetch nemění permission výsledek, může zůstat starý seznam zdrojů. Zelená hláška tak nepotvrzuje úspěšný fetch nebo upload.

**Skuteční volající:** build: Povolit přístup, Zkusit systémový dialog a Aktualizovat oprávnění; pouze příslušné stavy je zobrazují.

**Čas a souběh:** Žádný busy/debounce nebo disable při pending žádosti; překryv řeší nativní HC_BUSY a služba, nikoli tato stránka. Feedback čeká i na pokus fetch. Zrušení stránky po žádosti zabrání UI zápisům, nikoli zrušení už rozběhnuté služby.

<a id="symbol-133cb85b1918e424"></a>
## _GarminSetupPageState._requestPermissions.@setState:1

**ID:** `SYMBOL-133cb85b1918e424`. Raw rozsah 151–154; deklarace od řádku 151.

```dart
()
```

**Stálá role callbacku:** `permission_status_received`; původní raw jméno a ID se nemění.

**Účel:** Převezme status vrácený službou po permission request a odstraní předchozí chybu kontroly.

**Vstupy:** Captured result.status.

**Výstup:** void; _status=result.status a _statusError=null.

**Postup:** Dvě synchronní přiřazení po mounted guard žádosti; neodvozuje úspěch z neprázdné množiny raw dialogu.

**Vedlejší účinky:** Rebuild výsledného permission stavu ještě před případným dokončením fetch.

**Chyby a meze:** Nekontroluje ani neobnovuje _available a nevymaže _dataSources; neznámý výsledek se smí zachovat jako unknown.

**Skuteční volající:** _requestPermissions první setState.

**Čas a souběh:** Role permission_status_received; nejde o potvrzení nových dat, server ACK nebo ukončení všech následných čtení.

<a id="symbol-76d7deb8b751f319"></a>
## _GarminSetupPageState._requestPermissions.@setState:2

**ID:** `SYMBOL-76d7deb8b751f319`. Raw rozsah 162–162; deklarace od řádku 162.

```dart
()
```

**Stálá role callbacku:** `data_sources_refreshed`; původní raw jméno a ID se nemění.

**Účel:** Zaktualizuje pouze názvy zdrojů po nenulovém výsledku fetchTodayData.

**Vstupy:** Captured nenulová data a data.dataSources; volající kontroluje mounted.

**Výstup:** Výraz přiřazení seznamu _dataSources; pro VoidCallback se návrat seznamu nepoužije.

**Postup:** Přímé přiřazení reference seznamu, bez místního třídění/dedupu nebo ověření čerstvosti.

**Vedlejší účinky:** Rebuild seznamu Zdroje dat; prázdný nový seznam sekci skryje.

**Chyby a meze:** Nenulové data mohou být cache fallback. Callback nedokládá nové systémové čtení; neobnovuje status ani available.

**Skuteční volající:** _requestPermissions v podmínce data != null && mounted.

**Čas a souběh:** Role data_sources_refreshed; při null/chybě fetch se callback neprovede a původní seznam zůstane.

<a id="symbol-1fc493b27f0c7d34"></a>
## _GarminSetupPageState._launch

**ID:** `SYMBOL-1fc493b27f0c7d34`. Raw rozsah 173–178; deklarace od řádku 174.

```dart
Future<bool> _launch(Uri url)
```

**Účel:** Vybere vstřikované otevření URL nebo produkční url_launcher pro externí aplikaci.

**Vstupy:** Uri url a widget.openUrl.

**Výstup:** Future\<bool> z opener(url) nebo launchUrl(url, mode: externalApplication).

**Postup:** Je-li opener nenulový, vrací jeho Future přímo; jinak použije explicitní LaunchMode.externalApplication. Bez canLaunchUrl a bez vlastní změny URL.

**Vedlejší účinky:** Může otevřít cizí aplikaci/prohlížeč/obchod; v tomto bloku nevykonáno.

**Chyby a meze:** Výjimky ani false nezachytává. Volající _openPlayStore řeší obě; true je výsledek launcheru, nikoli důkaz instalace nebo udělení oprávnění.

**Skuteční volající:** _openPlayStore; _openHealthConnectSettings používá vlastní službu a tuto injekci nevolá.

**Čas a souběh:** Vrácený Future není obecný signál, že se uživatel vrátil z externí aplikace. Žádné ověřování následné instalace.

<a id="symbol-0b89a91efb4e5b38"></a>
## _GarminSetupPageState._openPlayStore

**ID:** `SYMBOL-0b89a91efb4e5b38`. Raw rozsah 180–193; deklarace od řádku 182.

```dart
Future<void> _openPlayStore()
```

**Účel:** Otevře pevnou stránku Health Connectu v Google Play a při neúspěšném pokusu ukáže česky další postup.

**Vstupy:** Konstanta kHealthConnectPlayStoreUrl s package com.google.android.apps.healthdata; _launch injekce/produkce.

**Výstup:** Future\<void>; úspěšné opened=true bez SnackBar, jinak mounted hláška s názvem Health Connect.

**Postup:** opened=false, await _launch(Uri.parse(const URL)); jakákoli zachycená chyba se loguje a drží false. Pokud unmounted nebo opened, return; jinak _snack s doslovnou chybou.

**Vedlejší účinky:** Externí navigace na Play stránku; neinstaluje aplikaci a neprovádí refresh stavu po instalaci.

**Chyby a meze:** Obchod Play se nepodařilo otevřít. Health Connect v něm najdete pod názvem „Health Connect". Nenulový launcher výsledek sám nedokládá dostupnost HC, není zde potvrzovací dialog nebo alternativní URL.

**Skuteční volající:** build: pouze Nainstalovat Health Connect v případě statusError==null a available==false.

**Čas a souběh:** Nečeká na dokončení instalace/návrat uživatele a nevolá _checkStatus; pro nové ověření znovu otevřít tuto stránku.

<a id="symbol-0c0e46af37d128aa"></a>
## _GarminSetupPageState._openHealthConnectSettings

**ID:** `SYMBOL-0c0e46af37d128aa`. Raw rozsah 195–199; deklarace od řádku 196.

```dart
Future<void> _openHealthConnectSettings()
```

**Účel:** Požádá službu o otevření systémových nastavení HC a po dokončení jejího Future znovu zkontroluje stav stránky.

**Vstupy:** _hc.openSettings a následně _checkStatus; bez parametrů.

**Výstup:** Future\<void>; může následovat změna loading a výsledku kontroly, nikoli vlastní hláška úspěchu otevření.

**Postup:** Sekvenční dva await: openSettings, _checkStatus. Produkční služba zkouší intent a jinak PlayStore; vlastní chybu loguje a potlačuje.

**Vedlejší účinky:** Externí navigace a další čtení dostupnosti/oprávnění/cache. Nepoužívá widget.openUrl, nevytváří vlastní permission request.

**Chyby a meze:** Zde žádný catch ani mounted guard mezi await. Injektovaná služba může vyhodit; u produkční potlačené chyby nelze z pokračování usoudit, že se settings otevřelo. Při zrušení stránky před návratem Future může následný úvodní setState _checkStatus narazit na disposed State.

**Skuteční volající:** build: Otevřít Health Connect nastavení při available/unknown, granted, partial i denied-empty, nikoli při statusError nebo unavailable.

**Čas a souběh:** Dokončení launch Future není doložený návrat uživatele ze systému; tato stránka nemá resumed listener. Žádná stránková serializace nebo záruka pořadí vůči dalším kontrolám.

<a id="symbol-5a59e04e17f3117b"></a>
## _GarminSetupPageState._snack

**ID:** `SYMBOL-5a59e04e17f3117b`. Raw rozsah 201–208; deklarace od řádku 201.

```dart
void _snack(String message, {bool good = false})
```

**Účel:** Zobrazí krátkou textovou zpětnou vazbu ve ScaffoldMessenger aktuální stránky.

**Vstupy:** String message a pojmenované bool good=false.

**Výstup:** void; SnackBar s Text(message), zeleným backgroundColor při good, jinak null pro výchozí styl.

**Postup:** Přímé ScaffoldMessenger.of(context).showSnackBar, bez vlastního překladu, logiky nebo clear předchozí fronty.

**Vedlejší účinky:** Přidá SnackBar do UI; nejde o systémové oznámení, serverový záznam ani potvrzení uložení.

**Chyby a meze:** Nemá mounted check nebo catch. Request/PlayStore volající běžně kontrolují mounted před zobrazením; platný kontext/messenger se předpokládá.

**Skuteční volající:** _requestPermissions při zachycené chybě i normálním výsledku; _openPlayStore při false/výjimce.

**Čas a souběh:** Neřídí vlastní délku zobrazení ani frontu opakovaných zpráv; opakované kliknutí může přidat další feedback.

<a id="symbol-37e0dd3169903ab3"></a>
## _GarminSetupPageState.build

**ID:** `SYMBOL-37e0dd3169903ab3`. Raw rozsah 210–430; deklarace od řádku 211.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví celou obrazovku Nastavení zdraví: loading, stav HC, zdroje, šest skupin oprávnění a podmíněné akce.

**Vstupy:** BuildContext pro Theme/Scaffold a pole _loading/_available/_status/_statusError/_dataSources plus oba odvozené gettery.

**Výstup:** Scaffold s titulkem Nastavení zdraví, hlavičkou Android Health Connect a při loading pouze indikátorem v body.

**Postup:** Obsahový stav: unknown → Stav se nepodařilo ověřit; jinak connected → Připojeno ✅; jinak available → Oprávnění potřeba nebo Chybí: ...; jinak Health Connect není k dispozici. Unknown přidá vysvětlení a Zkusit znovu. Každá permission skupina má otazník při unknown, jinak grant check nebo pomlčku. Akce: statusError→žádná další; !available→instalace; unknown→settings; connected→aktualizovat+settings; partial→chybějící text+settings+systémový dialog; jinak povolit+settings.

**Vedlejší účinky:** Při sestavení nic samo nečte ani neotevírá; předává tear-offy metod do onPressed. Zdroje z neprázdného seznamu jen vypíše, bez interaktivního výběru. Dole uvádí Body Battery/Stres jako touto cestou nečtené.

**Chyby a meze:** Nepředpokládat stejné chování unknown ze statusError a ze služby: první skryje settings, druhé je nabízí. Seznam zdrojů a zelené skupiny nejsou důkaz čerstvých dat. Hardcoded české texty nejsou ARB překlad; názvy systémových obrazovek se mohou lišit.

**Skuteční volající:** Flutter rebuild po lifecycle/setState; datazdrojů/grupy jsou collection for, nikoli nové vlastní callbacky. Akční tear-offy míří na existující metody a nepřidávají raw definice.

**Čas a souběh:** Žádný busy/loading přepínač při request; tlačítka zůstávají podle stavu. Samotný build neposkytuje pravidelný refresh nebo záruku dokončení externího dialogu.

Zdrojové rozlišení oprávnění navazuje na [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions). Žádné nové runtime případy, systémové dialogy, preferences nebo účty nebyly použity.
