# NovoPen: NFC driver, konfigurace pera a identita dávek

[Rozcestník reference](../README.md) · [Skenovací panel](pen-sken-panel.md) · [Import a párování](pen-sken-import.md) · [Nativní plugin](../android/novopen-plugin.md) · [Relace NFC](../android/novopen-session.md)

`mobile/lib/core/drivers/novopen6_nfc_driver.dart` propojuje výsledek čtení pera se zbytkem mobilní aplikace. Tento soubor sám nepřidává dávku do databáze. Z platformního JSON vytvoří seznam známých dávek, samostatné záznamy bez známého množství a stav skenu. Teprve volající rozhoduje o přiřazení konfigurace, importu, párování, zásobách a odeslání. Reference obsahuje 36 samostatných deklarací a callbacků a dvě pojmenované konstanty kroku; běžná datová pole jsou úplně popsána u svých vlastníků.

## Průchod od přiložení po import

Skenovací panel vytvoří `NovoPen6NfcDriver` s místním nastavením a původem logu `sheet`. Průvodce přidáním pera si vytváří vlastní instanci s původem `wizard` a ladicí stránka instanci bez služby nastavení. Sestavení závislostí registruje také singleton stejné třídy, který se ale v `mobile/lib` nikde nevyzvedává. Jde o odlišné instance se společným statickým kanálem a posluchačem. [Sestavení závislostí](sestaveni-zavislosti.md) nemění jejich stav na jediný společný pokus.

Pozor na podobný název staré třídy: `PenRegistry.getDriver` pro NovoPen 6 vrací `NovoPen6Driver`, jehož `readDoses` stále vyhazuje `UnimplementedError`. Skutečný panel používá `NovoPen6NfcDriver` přímo. Obal `NovoPenEchoPlusDriver` deleguje na NFC driver; bez předané instance jej vytvoří bez služby nastavení. Nelze proto z obecné továrny odvodit, že každá cesta má stejné konfigurace či přírůstkové čtení.

Při `readDoses` se smaže poslední výsledek a důvod zrušení, nainstaluje se příjem události `onNovoPenTransferStarted` a načtou se watermarky. Mapa `serial → epochové ms` se předá Androidu v `startNovoPenScan`. Prázdná mapa může znamenat první čtení, chybějící službu i chybu načtení; nativní strana pak nemá tuto hranici pro zkrácení přenosu. Driver watermark sám neposouvá.

Nativní plugin obsluhuje relaci pomocí vlastní `NovoPenSession` a transportu `NfcDataReader`. Při přiložení posílá událost začátku přenosu; panel pak chrání probíhající přenos před svým čekacím timeoutem. Samotný Dart driver nemá vlastní časový limit ani zámek generace. Nativní `ALREADY_SCANNING` odmítá další start, ale nedává několika Dart instancím samostatné posluchače. `finally` čistí listener jen podle totožnosti callbacku; to není jedinečný token pokusu.

JSON se převádí na známé dávky a na záznamy bez velikosti. `timestamp_ms` je epochový čas v milisekundách a v driveru vzniká `DateTime` s `isUtc: true`; `units` se pouze převede na `double`, zde se znovu nedělí deseti. Záznam bez velikosti **není dávka 0 U**. Známé dávky se nefiltrují podle minimálního množství a driver je neoznačuje jako prostřik.

Podle celkového sériového čísla skenu se hledá první přesně shodná `PenConfig`. Její typ, název a subtype tvoří snímek inzulinu všech známých dávek. Při neshodě vyplní nenullovatelná pole placeholder `rapid / NovoRapid`, ale zároveň nastaví `serialMatchedConfig=false`: tato kombinace se nesmí vykládat jako rozpoznání rychlého inzulinu. Vlastní `pen_serial` jednotlivého záznamu může být jiný; lookup se přesto řídí celkovým serialem skenu.

Panel čte `lastScanResult` po dokončení a kontroluje svou generaci. Záznamy bez velikosti ukládá odděleně i u neznámého pera. Nenulový seznam dávek s `serialMatchedConfig=false` předá do průvodce přidáním pera místo běžného importu jako rapid. [Importér](pen-sken-import.md) má vlastní porovnání dřívějších řádků, obsazených klíčů a přiřazení návrhu; driver tyto kroky neprovádí. Teprve navazující zpracování řeší IOB, frontu, náplň či připomínky. [Úložiště neznámých záznamů](pero-nezname-davky.md) je samostatný kontrakt.

## Klíče nejsou úplná deduplikace

`_keyMaterial` zachová sériové číslo a množství, ale čas skládá z číselných složek do **lokálního** `DateTime` na celou minutu. Nevolá `toUtc` ani `toLocal` a nepřenáší příznak UTC. Jde o stávající formát identity, nikoli o tvrzení, že pero fyzicky měří jen na minuty.

`idempotencyKeyFor` vytvoří UUIDv5. První výskyt, ale i `occurrence <= 0`, používá základ; další výskyty mají příponu `#2`, `#3` atd. Pro celý sken se výskyty počítají od nejstaršího času, při shodě podle vstupního indexu, a klíče se vrátí v původním pořadí. Dvě stejné dávky v jedné minutě tím zůstanou dvěma záznamy. Posun času přes hranici minuty nebo jiná přírůstková množina ovšem mohou klíč změnit. Skutečné párování proti dřívějším skenům proto zůstává povinností importéru.

## Konfigurace a krok pera

`PenConfig` má 17 final polí. Konstruktor je nevaliduje; `final` zde znamená zákaz přiřazení jiné hodnoty do téhož pole, nikoli správnost inzulinového typu či údaje o zásobě. `copyWith` považuje `null` za zachování původní hodnoty, takže jím nelze vymazat již vyplněné nullable pole. Místní `toJson` a serverový `PenConfigSyncService.toWire` jsou odlišné formáty: přítomnost pole v místním JSON nedokládá jeho obnovení ze serveru. [Místní nastavení](mistni-nastaveni.md) a [záloha per](pera-zaloha.md) popisují persistence samostatně.

| Pole `PenConfig` | Typ a výchozí hodnota konstruktoru | Význam a mez |
|---|---|---|
| `penId` | required `String` | Sériový identifikátor pro přesnou rovnost; konstruktor neověřuje neprázdnost. |
| `name` | required `String` | Uživatelský název, zde bez trim či validace. |
| `insulinType` | required `String` | Kód typu inzulinu; pouze přesné `rapid` vybere helper výchozího pera. |
| `color` | `String`, `none` | Prezentační volba, nikoli identifikace modelu. |
| `insulinSubtype` | `String?`, null | Snímek podtypu při tvorbě dávky; zde bez ověření katalogu. |
| `cartridgeFullU` | `double?`, null | U plné náplně; žádný automatický objem se zde nedoplní. |
| `cartridgeRemainingU` | `double?`, null | Místní zbývající U; odečet provádí jiná služba. |
| `lowThresholdU` | `double?`, null | Místní práh upozornění v U; třída žádný práh nevnucuje. |
| `cartridgeChangedAt` | `DateTime?`, null | Čas výměny náplně. |
| `trackingEnabled` | `bool`, false | Zapnutí sledování náplně; samo nic neodečte. |
| `needleInjectionCount` | `int`, 0 | Místní počítadlo vpichů; konstruktor nehlídá nezápornost. |
| `needleChangedAt` | `DateTime?`, null | Čas výměny jehly. |
| `needleMaxInjections` | `int?`, null | Volitelné nastavení upozornění; doporučení a default jiné služby nejsou defaultem tohoto konstruktoru. |
| `needleTrackingEnabled` | `bool`, false | Zapnutí sledování jehly; zde bez notifikace. |
| `model` | `String?`, null | Místní kód `novopen6` nebo `echo_plus`; přímý konstruktor propustí i jiný kód. |
| `modelRaw` | `String?`, null | Původní text modelu z pera, diagnostický údaj. |
| `doseStepU` | `double?`, null | Vlastní krok v U. Getter přijme jen kladnou konečnou hodnotu; jinak použije fallback. |

Pro přesný model `echo_plus` je softwarový default kroku **0,5 U**, pro ostatní a neznámé pero **1,0 U**. Vlastní kladný konečný krok má přednost a není zde omezen jen na tyto dvě hodnoty. `krokVychozihoPera` hledá poslední sériové číslo mezi přesnými `rapid` konfiguracemi, jinak první rapid, jinak vrátí 1,0 U. [Kalkulátor](kalkulacka-rizeni.md) tento údaj načítá pro [cestu Na pero](../../technika/na-pero-cesta-vystupu.md) a existující `CALC-NA-PERO`. Jedná se o kontrakt kroku zobrazení, nikoli nový návrh léčebné dávky.

## Stav driveru a výsledek

| Vlastník / pole | Kontrakt |
|---|---|
| Driver `_channel` | Jeden statický `MethodChannel('com.glucobite/novopen')`. |
| Driver `_uuid`, `_uuidNamespace` | Sdílený UUID generátor a namespace pro deterministické v5 klíče. |
| Driver `_settingsService` | Nullable závislost instance; bez ní helpery vracejí prázdné konfigurace a watermarky. |
| Driver `logSource` | `String`, default `other`; původ trvalého logu, ne ověřený katalog. |
| Driver `_cancelReason` | Nullable důvod posledního požadavku cancel; resetuje jej nový `readDoses`. |
| Driver `_transferStartedListener` | Statický nullable void callback; není to seznam odběratelů ani generation lock. |
| Driver `_lastScanResult` | Nullable poslední výsledek instance; getter nevrací kopii. |
| `PenUnknownRecord.penSerial` | Required `String`; nezaručuje shodu uložené konfigurace. |
| `PenUnknownRecord.timestamp` | Required `DateTime`; driver jej vytváří v UTC, konstruktor UTC nevynucuje. |

| Pole `NovoPenScanResult` | Typ / default | Význam |
|---|---|---|
| `tagType` | `String?` / null | Při úspěchu text `nvplib (model)`; není to nová detekce technologie tagu v Dartu. |
| `tagId` | `String?` / null | Volitelné diagnostické pole; současný driver jej ve svých větvích nevyplňuje. |
| `penId` | `String?` / null | Celkový serial skenu; při úspěchu může být fallback `unknown`. |
| `dosesFound` | `int` / 0 | Driver při úspěchu nastaví délku seznamu; konstruktor soulad nevynucuje. |
| `doses` | `List<InsulinDose>` / const[] | Známé velikosti v U; předaný seznam se nekopíruje. |
| `parseResult` | `String?` / null | Prezentační zpráva o počtu, nikoli potvrzení DB importu. |
| `error` | `String?` / null | Null ve vytvořené úspěšné větvi, text v chybové větvi. |
| `rawFirstPacketHex` | `String?` / null | Volitelné diagnostické pole; tento driver jej nenastavuje. |
| `log` | `List<String>` / const[] | Diagnostický souhrn, v debug větvi i přesné časy; bez kopie seznamu. |
| `serialMatchedConfig` | `bool?` / null | True = nalezená konfigurace, false = neshoda, null = obvykle chybový či nezadaný stav. Není to důkaz fyzické identity. |
| `errorCode` | `String?` / null | Kód PlatformException; obecná chyba či NULL_RESULT jej nemusí mít. |
| `model` | `String?` / null | Původní neprázdný text modelu, ne automaticky normalizovaný kód. |
| `unknownSizeDoses` | `List<PenUnknownRecord>` / const[] | Záznamy bez množství, odděleně od dávek. |

## Chyby, diagnostika a zrušení

`[]` z `readDoses` může znamenat úspěšně prázdný sken, platformní chybu i vadný JSON. `NULL_RESULT` je kód trvalého logu vlastní null větve; `lastScanResult.errorCode` vyplňuje platformní větev, nikoli každá chyba. Od revize `1d4fc0e26` (jen v repozitáři) sem patří i `NFC_UNAVAILABLE` a `NFC_DISABLED` z nativního startu. Driver je zpracuje beze změny jako ostatní platformní kódy: prázdný seznam, žádná dávka a `PenReadLog` s výsledkem `error` a tímto kódem. Vadný nenull typ uvnitř známé dávky může ukončit zpracování celého skenu. Nejde o import s přeskočením jednotlivých špatných řádků.

`cancelScan` nejprve uloží důvod a pak požádá Android o stop. Vrácené `Future<void>` není potvrzení dokončení původního skenu. Nativní stop při běžícím přenosu nastaví požadavek zrušení; při čekání uvolní reader a vyřeší čekající výsledek jako `SCAN_CANCELLED`. Panel si zvlášť chrání starší výsledek generací. Z chybového textu nelze odvodit, že se všechny záznamy bezpečně uložily.

Úspěšný Dart výpis a souhrn používají `maskSerial`; plný serial je nadále součástí dávkových dat a výsledku. V `kDebugMode` se přidávají přesné časy známých dávek. Výpisy textů výjimek tímto tělem neprocházejí plošnou redakcí. Trvalý `PenReadLog` má vlastní whitelist a zachytávání chyb zápisu; úspěšný log není potvrzení pozdějšího DB či serverového kroku.

## Samostatné jednotky

Signatury jsou ručně vyjádřený současný kontrakt; u callbacků jde o pojmenování role, nikoli nově spuštěný AST výstup. Čísla řádků a ID slouží k dohledání. Přesné otisky zdrojů jsou pouze v pracovním manifestu. Následující popis vychází z textového čtení; nový NFC pokus, běh aplikace, test ani klinické schválení se netvrdí.


<a id="symbol-f229fbb921120a6c"></a>

### `NovoPen6NfcDriver`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:18–434`. ID: `SYMBOL-f229fbb921120a6c`.

```dart
class NovoPen6NfcDriver extends InsulinPenDriver
```

**Účel:** Překládá sken NFC z kanálu Androidu do seznamu InsulinDose a podrobného výsledku; sám neukládá dávku do databáze.

**Vstupy a výchozí hodnoty:** Volitelná UserSettingsService a logSource; sdílený MethodChannel com.glucobite/novopen, UUIDv5 a statický callback přenosu. Stav a datové formáty jsou rozepsané v tabulkách této reference.

**Výstup:** readDoses vrací `Future<List<InsulinDose>>`, lastScanResult nese úspěch i chybu. type je legacy PenType.novopen6, nikoli novější PenType.novoPen6.

**Postup a jednotky:** Inicializuje handler, čte watermarky, volá startNovoPenScan, dekóduje JSON, vyhledá konfiguraci, vytvoří klíče a dávky a uloží diagnostický souhrn. Detaily protokolu patří vlastní nativní NovoPenSession, nikoli tomuto Dart obalu.

**Stav a vedlejší účinky:** Sdílený handler/listener, výsledek instance, log čtení; žádné DB insert, účetní identita nebo automatické označení prostřiku.

**Chyby a hranice:** Driver nemá vlastní zámek pokusu. Několik instancí sdílí kanál a listener. Nativní odmítnutí souběžného startu neznamená izolaci Dart stavu. Kód není doklad fyzicky otestovaného pera.

**Volající a návaznosti:** Skutečný driver vytvářejí přímo skenovací panel (logSource sheet), průvodce přidáním pera (logSource wizard), ladicí stránka (bez nastavení) a sestavení závislostí; singleton z DI se v mobile/lib nikde nevyzvedává. PenRegistry pro NovoPen6 stále vrací jinou třídu NovoPen6Driver se stubem UnimplementedError; Echo Plus obal deleguje na tento driver.

**Čas a souběh:** Asynchronní sken, bez vlastního časového limitu na přiložení. Timeout a generation guard řeší sheet; doba měřená Stopwatch zahrnuje čekání na platformu.


<a id="symbol-f923677acc2670c4"></a>

### `NovoPen6NfcDriver.new`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:19–22`. ID: `SYMBOL-f923677acc2670c4`.

```dart
NovoPen6NfcDriver({UserSettingsService? settingsService, String logSource = 'other'})
```

**Účel:** Uloží závislost a původ logu bez zahájení NFC.

**Vstupy a výchozí hodnoty:** settingsService: UserSettingsService? default null; logSource: String default other. Hodnotu logSource nekontroluje proti katalogu.

**Výstup:** Nová instance, jejíž lastScanResult a cancelReason jsou zpočátku null.

**Postup a jednotky:** Pouze inicializace _settingsService a logSource; statický kanál a UUID patří třídě.

**Stav a vedlejší účinky:** Nevyvolá čtení nastavení, handler ani platformní start.

**Chyby a hranice:** Null služba povede později k prázdným konfiguracím a watermarkům; není to důkaz, že nejsou uložená pera.

**Volající a návaznosti:** DI předává UserSettingsService; sheet navíc logSource=sheet a průvodce logSource=wizard; ladicí stránka a Echo Plus obal bez explicitního driveru vytvářejí instanci bez nastavení.

**Čas a souběh:** Synchronní konstrukce; Future zde nevzniká.


<a id="symbol-76b4cc783a8f2e78"></a>

### `NovoPen6NfcDriver._ensureHandler`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:41–48`. ID: `SYMBOL-76b4cc783a8f2e78`.

```dart
static void _ensureHandler()
```

**Účel:** Nainstaluje přijímač události začátku přenosu na sdíleném kanálu.

**Vstupy a výchozí hodnoty:** Bez parametrů; používá statický _channel a aktuální statický listener.

**Výstup:** void; instalace handleru není potvrzení přiloženého pera.

**Postup a jednotky:** setMethodCallHandler dostane jeden asynchronní callback. Každé volání přepisuje obsluhu na témže kanálu.

**Stav a vedlejší účinky:** Mění registraci handleru sdílenou všemi instancemi.

**Chyby a hranice:** Nemá catch. readDoses jej volá před vlastním try, takže chyba instalace není jeho obecnou chybovou větví převedena na prázdný seznam.

**Volající a návaznosti:** Volá readDoses; nativní onTagDiscovered posílá onNovoPenTransferStarted.

**Čas a souběh:** Synchronní instalace před await watermarků; pozdější callback běží samostatně.


<a id="symbol-345023048e7a6c15"></a>

### `NovoPen6NfcDriver._ensureHandler.@setMethodCallHandler:1`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:42–47`. ID: `SYMBOL-345023048e7a6c15`.

```dart
Future<dynamic> callback(MethodCall call) async
```

**Účel:** Předá pouze známou událost přenosu aktuálnímu posluchači.

**Vstupy a výchozí hodnoty:** MethodCall call; přesný název onNovoPenTransferStarted, žádné zpracování arguments.

**Výstup:** Asynchronní výsledek null pro známé i jiné metody, pokud callback nevyhodí chybu.

**Postup a jednotky:** Přesná rovnost názvu: při shodě zavolá listener, pokud není null; potom return null.

**Stav a vedlejší účinky:** Vykoná předaný void callback; sám nemění stav skenu.

**Chyby a hranice:** Bez catch kolem listeneru. Void callback není awaitovaný; chyba nepatří automaticky do try hlavní čekající readDoses.

**Volající a návaznosti:** Handler vlastní _ensureHandler; sheet posluchačem ukončuje čekací timeout po začátku přenosu.

**Čas a souběh:** Spouští jej zpráva z nativní strany, nikoli samotná registrace.


<a id="symbol-256973651311b3f4"></a>

### `NovoPen6NfcDriver.lastScanResult`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:58–58`. ID: `SYMBOL-256973651311b3f4`.

```dart
NovoPenScanResult? get lastScanResult
```

**Účel:** Zpřístupní poslední podrobný výsledek instance včetně chyb.

**Vstupy a výchozí hodnoty:** Bez parametrů, čte nullable _lastScanResult.

**Výstup:** NovoPenScanResult? bez kopie; null před dokončením či hned po resetu.

**Postup a jednotky:** Vrátí referenci přímo.

**Stav a vedlejší účinky:** Žádný zápis, opakovaný sken se tím nespouští.

**Chyby a hranice:** Prázdné doses nelze rozlišit jako úspěch/chybu bez kontroly error; výsledek není neměnná kopie seznamů.

**Volající a návaznosti:** readDoses jej nastavuje, sheet jej po čekání čte a kontroluje generation/mounted.

**Čas a souběh:** Synchronní čtení; nezaručuje dokončení aktuálního skenu.


<a id="symbol-547d16590d0fa2e9"></a>

### `NovoPen6NfcDriver.type`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:61–61`. ID: `SYMBOL-547d16590d0fa2e9`.

```dart
PenType get type
```

**Účel:** Vrací typovou identitu konkrétního driveru.

**Vstupy a výchozí hodnoty:** Bez parametrů a bez nastavení.

**Výstup:** Přesně PenType.novopen6, tedy legacy položka enumu.

**Postup a jednotky:** Jediný výraz vrací konstantu; nezjišťuje fyzický model.

**Stav a vedlejší účinky:** Bez vedlejších účinků.

**Chyby a hranice:** Nezaměňovat s PenType.novoPen6 nebo výsledkem detectModel. Echo Plus obal má vlastní type getter.

**Volající a návaznosti:** Implementuje rozhraní InsulinPenDriver; totožnost modelu v JSON je samostatný údaj.

**Čas a souběh:** Synchronní.


<a id="symbol-59e76afa465322db"></a>

### `NovoPen6NfcDriver.readDoses`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:66–285`. ID: `SYMBOL-59e76afa465322db`.

```dart
Future<List<InsulinDose>> readDoses({void Function()? onTransferStarted}) async
```

**Účel:** Přečte platformní výsledek a připraví dávky i diagnostický výsledek pro následný import.

**Vstupy a výchozí hodnoty:** Nepovinný void onTransferStarted, default null. JSON model/serial/doses/unknown_doses/read_log; timestamp_ms je num převedené toInt na epochové ms, units num převedené toDouble bez dělení či zaokrouhlení.

**Výstup:** Future seznamu dávek v pořadí JSON; úspěšný výsledek může být prázdný. Chyba po vstupu do try zpravidla vrací [] a uloží lastScanResult.error. Unknown-size záznamy nejsou v seznamu InsulinDose.

**Postup a jednotky:** Resetuje stav a spustí Stopwatch; před try instaluje handler a listener. V try načte watermarky a await startNovoPenScan. Null vytvoří NULL_RESULT. JSON castuje na mapu; prázdný model má zobrazovací fallback „NovoPen 6“, chybějící serial unknown. Unknown záznamy bere jen z Map s číselným timestampem. Vyhledá první konfiguraci podle celkového serialu; při absenci použije rapid/NovoRapid jen jako placeholder a nastaví serialMatchedConfig=false. Ze všech známých dávek bez minima sestaví raw záznamy, klíče a InsulinDose s source novopen6 a snímkem subtype. Souhrn diagnostiky obsahuje maskSerial; detaily časů jen v kDebugMode. Uloží scan a success log a vrátí dávky.

**Stav a vedlejší účinky:** Mění _lastScanResult, _cancelReason a statický listener; volá platformu, nastavení a PenReadLog.append. Sériové číslo zůstává v dose/scan datech, maskuje se zde pouze explicitní úspěšný diagnostický výpis a souhrn.

**Chyby a hranice:** Vadný JSON, typ či num převod způsobí obecnou chybu celého skenu, nikoli přeskočení vadné známé dávky. PlatformException zachová code/message, SCAN_CANCELLED použije cancelReason nebo cancel. Obecná chyba má runtimeType v logu a bez errorCode. Před-try handler chyba se šíří. finally čistí listener jen při identical s předaným callbackem, bez jedinečné generace. Libovolný text výjimky není tímto tělem plošně redigován. Serial jednotlivé dávky může být odlišný od celkového serialu, podle něhož byla vybrána konfigurace. Prvek unknown_doses, který není Map nebo nemá číselné timestamp_ms, se vynechá bez záznamu v log, lastScanResult i v Dart počtu; rozdíl je vidět jen proti nativnímu unknown_count v PenReadLog. Současný plugin timestamp_ms vždy vyplňuje.

**Volající a návaznosti:** Sheet samostatně ukládá unknown záznamy, u false a neprázdných dávek otevře průvodce; importPenScanDoses zajišťuje DB/párování a následné IOB/sync/náplň kroky. PenReadLog vlastní chyby zápisu zachytává. Android plugin vytváří JSON a spravuje NovoPenSession.

**Čas a souběh:** Není zde timeout ani automatický retry. Stopwatch pokrývá načítání watermarků, přenos i zpracování až k logu. Úspěšné dokončení NFC není totožné s uložením nebo serverovým odesláním dávky.


<a id="symbol-c5a381825868393d"></a>

### `NovoPen6NfcDriver.readDoses.@sort:1`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:216–216`. ID: `SYMBOL-c5a381825868393d`.

```dart
int comparator(InsulinDose a, InsulinDose b)
```

**Účel:** Seřadí kopii dávek jen pro diagnostický nejstarší a nejnovější čas.

**Vstupy a výchozí hodnoty:** Dvě InsulinDose, porovnává jejich timestamp.

**Výstup:** int z DateTime.compareTo.

**Postup a jednotky:** Vzestupné porovnání času bez tie-breaku a bez zaokrouhlení.

**Stav a vedlejší účinky:** Sort mění novou kopii allDoses pouze v debug větvi; samotné vracené allDoses nemění.

**Chyby a hranice:** Nejde o řazení importu nebo o výpočet klíčů; rovné časy vrací 0.

**Volající a návaznosti:** readDoses, větev kDebugMode a allDoses.isNotEmpty.

**Čas a souběh:** Synchronně po parsování, jen pro sestavení debug logu.


<a id="symbol-85ac2f8fe14c229e"></a>

### `NovoPen6NfcDriver.detectModel`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:291–300`. ID: `SYMBOL-85ac2f8fe14c229e`.

```dart
static String? detectModel({String? rawModel, Iterable<double> units = const []})
```

**Účel:** Odhadne model z textu a desetinného kroku známých dávek.

**Vstupy a výchozí hodnoty:** rawModel: String? default null; units: `Iterable<double>` default const[].

**Výstup:** PenModel.echoPlus, PenModel.novoPen6 nebo null.

**Postup a jednotky:** Text převede na lower bez trim. Obsah echo má přednost; potom každé u: tenths=(u*10).round, zbytek modulo 10 různý od 0 znamená Echo Plus; pak regex novopen\s*6 znamená NovoPen6; jinak null.

**Stav a vedlejší účinky:** Pouze čte iterable, nic neukládá.

**Chyby a hranice:** Je to heuristika, ne fyzická identifikace. Podmínka není přesně jen 0,5 U: může zachytit i jiné desetiny po zaokrouhlení. Nekontroluje kladnost/konečnost; chyby iterace či round se šíří.

**Volající a návaznosti:** updatePenModelAfterScan a průvodce mohou použít výsledek při aktualizaci konfigurace; PenModel.normalize je přísnější katalogový filtr.

**Čas a souběh:** Synchronní průchod, skončí na prvním důkazu Echo Plus.


<a id="symbol-b261eba2be2610b6"></a>

### `NovoPen6NfcDriver._keyMaterial`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:310–320`. ID: `SYMBOL-b261eba2be2610b6`.

```dart
static String _keyMaterial(String penSerial, DateTime timestamp, double units)
```

**Účel:** Vytvoří zpětně kompatibilní textový základ identity dávky.

**Vstupy a výchozí hodnoty:** penSerial:String, timestamp:DateTime, units:double; bez defaultů.

**Výstup:** String serial:datum-na-minuty:units, ještě bez UUID.

**Postup a jednotky:** Sestrojí lokální DateTime z číselných year/month/day/hour/minute timestampu, tedy s nulovými sekundami a bez isUtc=true, a spojí serial, toIso8601String a běžný text double.

**Stav a vedlejší účinky:** Bez zápisu a bez změny vstupního timestampu.

**Chyby a hranice:** Neprovádí toUtc/toLocal ani skutečnou konverzi zóny; UTC příznak vstupu se nepřenáší. Nekontroluje serial ani U. Posun přes minutu změní materiál, takže komentář o jitteru není univerzální záruka stejného klíče. Minutu, která v místní zóně telefonu neexistuje (jarní posun času), Dart při sestavení lokálního DateTime normalizuje, takže materiál se může posunout o hodinu a splynout se sousední hodinou; zdrojový komentář to vede jako záměrně ponechané M21.

**Volající a návaznosti:** Používají idempotencyKeyFor a skupiny idempotencyKeysForScan; změna formátu by zasáhla již používané identity.

**Čas a souběh:** Synchronní; přesnost materiálu je minuta, nikoli potvrzení přesnosti paměti pera.


<a id="symbol-09edba280139e234"></a>

### `NovoPen6NfcDriver.idempotencyKeyFor`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:329–340`. ID: `SYMBOL-09edba280139e234`.

```dart
static String idempotencyKeyFor({required String penSerial, required DateTime timestamp, required double units, int occurrence = 1})
```

**Účel:** Odvodí deterministický UUIDv5 pro jeden výskyt dávky.

**Vstupy a výchozí hodnoty:** Povinné penSerial, timestamp, units; occurrence: int default 1.

**Výstup:** String UUIDv5 ve stálém namespace 6ba7b811-9dad-11d1-80b4-00c04fd430c8.

**Postup a jednotky:** Sestaví _keyMaterial. occurrence<=1 použije základ; >1 přidá #occurrence. UUIDv5 vytvoří z namespace a tohoto textu.

**Stav a vedlejší účinky:** Bez úložiště nebo kontroly unikátnosti v DB.

**Chyby a hranice:** 0 a záporná occurrence mají stejný základ jako 1. Klíč sám nerozpozná dvojí čtení při jiné minutě či jiné množině výskytů. Nevaliduje klinickou hodnotu dávky.

**Volající a návaznosti:** idempotencyKeysForScan počítá occurrence uvnitř skenu; _nextFreePenKey v importéru hledá volné #2 až #50 a může přejít na UUIDv4.

**Čas a souběh:** Synchronní, bez časového okna pro párování jiných skenů.


<a id="symbol-5f985f333913e680"></a>

### `NovoPen6NfcDriver.idempotencyKeysForScan`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:348–371`. ID: `SYMBOL-5f985f333913e680`.

```dart
static List<String> idempotencyKeysForScan(List<({String penSerial, DateTime timestamp, double units})> doses)
```

**Účel:** Rozliší více shodných pero/minuta/U záznamů uvnitř jednoho skenu a zachová jejich vstupní pořadí.

**Vstupy a výchozí hodnoty:** List záznamů s required penSerial, timestamp a units; prázdný seznam je povolen.

**Výstup:** `List<String>` stejné délky a stejného pořadí jako vstup.

**Postup a jednotky:** Vygeneruje indexy, seřadí je vzestupně podle času a při shodě podle indexu. Map seen počítá výskyty _keyMaterial. Pro každý index v tomto pořadí zvýší počet a uloží idempotencyKeyFor do jeho původní pozice.

**Stav a vedlejší účinky:** Mění jen nové místní seznamy a mapu; vstupní dávky nepřerovnává.

**Chyby a hranice:** Pořadí výskytu je stabilní pro stejné vstupy, nikoli obecně po jitteru přes minutu nebo při neúplném přírůstkovém skenu. Klíče uvnitř skenu nejsou DB deduplikace. Neověřuje kladnost/finite U.

**Volající a návaznosti:** readDoses vytváří raw seznam; importPenScanDoses má vlastní párování proti dřívějším řádkům a řešení obsazeného klíče.

**Čas a souběh:** Synchronní řazení a průchod celým seznamem; žádná síť ani časový limit.


<a id="symbol-0dfdb8fc6e58c6da"></a>

### `NovoPen6NfcDriver.idempotencyKeysForScan.@callback:1`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:351–351`. ID: `SYMBOL-0dfdb8fc6e58c6da`.

```dart
int callback(int i)
```

**Účel:** Vytvoří původní index každé dávky.

**Vstupy a výchozí hodnoty:** int i z List.generate v rozsahu 0 až délka − 1.

**Výstup:** Stejné int i.

**Postup a jednotky:** Identita indexu bez čtení obsahu dávky.

**Stav a vedlejší účinky:** Plní nový seznam order, nemění doses.

**Chyby a hranice:** Prázdný vstup callback nespustí. Index není idempotency key.

**Volající a návaznosti:** Vlastní jej idempotencyKeysForScan; následný sort určí pořadí číslování výskytů.

**Čas a souběh:** Synchronně při generování indexů.


<a id="symbol-382208f0506cc89a"></a>

### `NovoPen6NfcDriver.idempotencyKeysForScan.@sort:1`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:352–355`. ID: `SYMBOL-382208f0506cc89a`.

```dart
int comparator(int a, int b)
```

**Účel:** Určí nejstarší výskyt a jednoznačné pořadí při shodném čase.

**Vstupy a výchozí hodnoty:** Indexy a,b do uzavřeného doses.

**Výstup:** int compareTo času nebo int compareTo indexů.

**Postup a jednotky:** Při rozdílném čase vrátí vzestupné porovnání, jinak a.compareTo(b).

**Stav a vedlejší účinky:** Přerovnává seznam indexů, nikoli vstupní záznamy.

**Chyby a hranice:** Nezohledňuje množství ani serial; skupinování následuje zvlášť. Stejný čas se nerozlišuje údajným pořadím fyzických injekcí, ale vstupním indexem.

**Volající a návaznosti:** idempotencyKeysForScan a následná mapa seen.

**Čas a souběh:** Synchronně během sort.


<a id="symbol-80769603f1812a37"></a>

### `NovoPen6NfcDriver.cancelScan`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:379–386`. ID: `SYMBOL-80769603f1812a37`.

```dart
Future<void> cancelScan({String reason = 'cancel'}) async
```

**Účel:** Požádá platformu o zastavení a zapamatuje důvod pro log.

**Vstupy a výchozí hodnoty:** reason:String default cancel; tělo neomezuje hodnotu na cancel/timeout.

**Výstup:** `Future<void>`; ani úspěšný návrat nepotvrzuje dokončení původní Future readDoses.

**Postup a jednotky:** Nejprve nastaví _cancelReason, potom await stopNovoPenScan. Výjimku zachytí a vypíše.

**Stav a vedlejší účinky:** Mění místní důvod a žádá nativní zásah. Samo nemaže lastScanResult ani listener.

**Chyby a hranice:** Chyba stopu se nešíří. Nativní běžící relace jen nastaví cancelRequested; nečekající reader se uvolní a pending scan dostane SCAN_CANCELLED. Žádný pevný čas dokončení se negarantuje.

**Volající a návaznosti:** Sheet volá při dispose bez await a při timeoutu s reason=timeout; native stopScan je samostatná autorita ukončení relace.

**Čas a souběh:** Asynchronní požadavek bez vlastního timeoutu; source argument není důkaz výsledku.


<a id="symbol-78db429e84a3fde6"></a>

### `NovoPen6NfcDriver._loadPenConfigs`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:389–396`. ID: `SYMBOL-78db429e84a3fde6`.

```dart
Future<List<PenConfig>> _loadPenConfigs() async
```

**Účel:** Získá konfigurace per s prázdným fallbackem.

**Vstupy a výchozí hodnoty:** Bez parametrů; nullable _settingsService.

**Výstup:** `Future<List<PenConfig>>`, [] při chybě nebo bez služby.

**Postup a jednotky:** Null vrátí []; jinak await getPenConfigs v try, catch vrátí [].

**Stav a vedlejší účinky:** Delegované čtení nastavení, bez zápisu.

**Chyby a hranice:** Nerozliší skutečně žádná pera od chyby čtení. Služba sama může spolknout nečitelný JSON. Následná neshoda serialu nesmí být důkazem rychlého inzulinu.

**Volající a návaznosti:** readDoses a _lookupInsulin, samostatná reference UserSettingsService.getPenConfigs.

**Čas a souběh:** Čeká na službu bez vlastního timeoutu.


<a id="symbol-d9da6365f7959845"></a>

### `NovoPen6NfcDriver._loadDoseWatermarks`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:401–409`. ID: `SYMBOL-d9da6365f7959845`.

```dart
Future<Map<String, int>> _loadDoseWatermarks() async
```

**Účel:** Načte hranice předchozího importu pro přírůstkové nativní čtení.

**Vstupy a výchozí hodnoty:** Bez parametrů; nullable UserSettingsService, mapa serial→epochové ms.

**Výstup:** Future<Map<String,int>>, const{} bez služby či po výjimce.

**Postup a jednotky:** Zachytí službu do svc; null vrátí {}; jinak await getPenDoseWatermarks v catch obálce.

**Stav a vedlejší účinky:** Pouze čtení nastavení, watermark zde neposouvá.

**Chyby a hranice:** Prázdná mapa nerozliší chybu od žádných známých per. Přenos ani jeho úplnost není z této mapy ověřena; native stop podmínka ji používá samostatně.

**Volající a návaznosti:** readDoses předává mapu startNovoPenScan. Sheet ji aktualizuje až ve vlastní importní větvi, ne tento helper.

**Čas a souběh:** Hodnoty jsou absolutní epochové ms, nikoli stáří v minutách.


<a id="symbol-bd1cd42eb05802f8"></a>

### `NovoPen6NfcDriver._lookupInsulin`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:417–433`. ID: `SYMBOL-bd1cd42eb05802f8`.

```dart
({String type, String name, String? subtype})? _lookupInsulin(List<PenConfig> configs, String? serial)
```

**Účel:** Vybere snímek inzulinových údajů první konfigurace se shodným serialem.

**Vstupy a výchozí hodnoty:** configs: `List<PenConfig>`, serial:String?; bez defaultů.

**Výstup:** Nullable record type/name/subtype; null při null serialu či absenci shody.

**Postup a jednotky:** Pro nenull serial projde seznam v pořadí a použije přesné c.penId==serial; vrátí první shodu.

**Stav a vedlejší účinky:** Nemění konfigurace, nepřistupuje k úložišti.

**Chyby a hranice:** Bez trim/lower; prázdný serial může shodovat prázdné penId. Neukládá důkaz fyzické identity. Údaje konfigurace nevaliduje.

**Volající a návaznosti:** readDoses z nenull záznamu vytvoří serialMatchedConfig=true a snímek všech dávek skenu.

**Čas a souběh:** Synchronní lineární lookup.


<a id="symbol-2bb8f2a0b8df6823"></a>

### `PenConfig`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:437–666`. ID: `SYMBOL-2bb8f2a0b8df6823`.

```dart
class PenConfig
```

**Účel:** Sdružuje místní konfiguraci pera, inzulinu a volitelných počítadel.

**Vstupy a výchozí hodnoty:** 17 final polí: identita/jméno/typ, color/subtype, náplň a její tracking, jehla a její tracking, model/modelRaw/doseStepU. Úplné defaulty a jednotky uvádí tabulka.

**Výstup:** Místní JSON, kopie, hodnotová rovnost/hash a krok pera; nevytváří InsulinDose.

**Postup a jednotky:** Konstruuje přenosový objekt, serializuje místní formát, deserializuje s defaulty, copyWith zachovává null argumentem původní hodnotu.

**Stav a vedlejší účinky:** Objekt sám nemá DB/secure-storage/HTTP účinek; ukládá jej UserSettingsService a serverový přenos používá vlastní toWire.

**Chyby a hranice:** Final není validace ani klinické schválení. Záporné počty, neznámý typ/model a nekonečná volitelná čísla konstruktor neodmítá. Jediné cílené ověření kroku dělá getter krokPeraU.

**Volající a návaznosti:** Driver používá penId/type/name/subtype; cartridge/needle služby vlastní spotřebu a připomínky. PenConfigSyncService má jiný wire kontrakt.

**Čas a souběh:** Timestampy náplně a jehly jsou metadata místních událostí, bez automatického určení stáří v této třídě.


<a id="symbol-4fe50dd716ce48be"></a>

### `PenConfig.new`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:438–460`. ID: `SYMBOL-4fe50dd716ce48be`.

```dart
const PenConfig({required String penId, required String name, required String insulinType, String color = 'none', String? insulinSubtype, double? cartridgeFullU, double? cartridgeRemainingU, double? lowThresholdU, DateTime? cartridgeChangedAt, bool trackingEnabled = false, int needleInjectionCount = 0, DateTime? needleChangedAt, int? needleMaxInjections, bool needleTrackingEnabled = false, String? model, String? modelRaw, double? doseStepU})
```

**Účel:** Uloží všechna předaná pole konfigurace bez validace.

**Vstupy a výchozí hodnoty:** Required penId/name/insulinType; color=none, trackingEnabled=false, needleInjectionCount=0, needleTrackingEnabled=false. Všechna ostatní volitelná pole default null.

**Výstup:** Konstantně konstruovatelný PenConfig; const není potvrzení platnosti vstupů.

**Postup a jednotky:** Pouze field-formal inicializace všech 17 polí.

**Stav a vedlejší účinky:** Bez persistence a bez změny skladových zásob.

**Chyby a hranice:** Nenormalizuje model, nekontroluje sériové číslo, jednotky ani rozsahy. Nullable znamená nezadanou hodnotu, nikoli automaticky nulu.

**Volající a návaznosti:** Volají wizard, editor, fromJson a copyWith; úplné pole/defaulty v tabulce této reference.

**Čas a souběh:** Synchronní.


<a id="symbol-c254cb39780ece5e"></a>

### `PenConfig.isEchoPlus`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:516–516`. ID: `SYMBOL-c254cb39780ece5e`.

```dart
bool get isEchoPlus
```

**Účel:** Určí, zda uložený kód modelu přesně označuje Echo Plus.

**Vstupy a výchozí hodnoty:** Bez parametrů; model:String?.

**Výstup:** bool.

**Postup a jednotky:** Pouze model==PenModel.echoPlus.

**Stav a vedlejší účinky:** Bez účinků.

**Chyby a hranice:** Null, jiné velikosti písmen či display text dávají false; nejde o opětovný odhad z dávek.

**Volající a návaznosti:** krokPeraU a zobrazení/editor konfigurace.

**Čas a souběh:** Synchronní.


<a id="symbol-25e3c2589a70ac44"></a>

### `PenConfig.krokPeraU`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:527–531`. ID: `SYMBOL-25e3c2589a70ac44`.

```dart
double get krokPeraU
```

**Účel:** Vrátí platný uložený krok nebo modelový softwarový default.

**Vstupy a výchozí hodnoty:** doseStepU:double?; model určuje isEchoPlus. Jednotka U.

**Výstup:** double: kladný konečný vlastní krok; jinak 0,5 pro přesný echo_plus, jinak 1,0.

**Postup a jednotky:** Nenull k přijme jen při k>0 a isFinite; jinak vybere jednu ze dvou policy konstant.

**Stav a vedlejší účinky:** Nastavení neopravuje ani nezapisuje.

**Chyby a hranice:** Neomezuje vlastní kladný konečný krok na 0,5 či 1,0 ani na konkrétní fyzický model. Není to léčebný výpočet nebo nová doporučená dávka. Editor per nabízí jen 0,5 a 1,0 U a serverová záloha i požadavek /suggest přijímají jen 0 < krok ≤ 5; vyšší místní hodnota (jen z ručně změněného JSON) by vedla k odmítnutí požadavku serverem.

**Volající a návaznosti:** krokVychozihoPera a caller BolusCalculatorCubit._krokVychozihoPera, existující výklad řádku Na pero. Kalkulátor posílá vybraný krok jako pen_step_u v /suggest i v korekčním požadavku.

**Čas a souběh:** Synchronní; hodnota je krok zobrazení, nikoli časová událost.


<a id="symbol-7af6182e388d4143"></a>

### `PenConfig.toJson`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:533–555`. ID: `SYMBOL-7af6182e388d4143`.

```dart
Map<String, dynamic> toJson()
```

**Účel:** Převede místní konfiguraci do JSON-kompatibilní mapy.

**Vstupy a výchozí hodnoty:** Všech 17 polí instance.

**Výstup:** Map<String,dynamic>; datumy jsou ISO8601 stringy, nullable položky jsou vynechané.

**Postup a jednotky:** Vždy zapíše penId,name,insulinType,color,trackingEnabled,needleInjectionCount,needleTrackingEnabled. Ostatní pole přidá při nenull; datumy přes toIso8601String.

**Stav a vedlejší účinky:** Vytvoří novou mapu, sama ji neukládá ani neposílá.

**Chyby a hranice:** Neověřuje hodnoty pro JSON encode ani fyzický typ pera. Místní model/modelRaw/doseStepU zde mohou být přítomné, což neznamená přenos všech těchto polí serverovým toWire.

**Volající a návaznosti:** UserSettingsService.setPenConfigs a samostatná serverová PenConfigSyncService.

**Čas a souběh:** Synchronní, bez konverze datumů na jinou zónu.


<a id="symbol-58012900581acdc4"></a>

### `PenConfig.fromJson`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:557–581`. ID: `SYMBOL-58012900581acdc4`.

```dart
factory PenConfig.fromJson(Map<String, dynamic> json)
```

**Účel:** Obnoví místní konfiguraci s konkrétními fallbacky a modelovou normalizací.

**Vstupy a výchozí hodnoty:** Map<String,dynamic>; chybějící stringy penId/name→prázdné, type→rapid,color→none; bool trackingy→false, počet jehly→0. Num volitelná pole toDouble, počet jehly toInt.

**Výstup:** Nový PenConfig; neúspěšné DateTime.tryParse je null.

**Postup a jednotky:** Castuje jednotlivé hodnoty na deklarované typy. Datumy z nenull položek castuje na String a tryParse. model propustí jen přes PenModel.normalize, ostatní předá konstruktoru.

**Stav a vedlejší účinky:** Bez úložiště; nepřepisuje původní mapu.

**Chyby a hranice:** Chybný nenull typ může vyhodit chybu; tryParse nechrání chybný typ vstupu. Neukládá modelRaw jako záruku identifikace a nevaliduje kladnost čísel. Getter kroku až později ošetří neplatný doseStepU.

**Volající a návaznosti:** UserSettingsService.getPenConfigs může chybu celé deserializace převést na [] a skrýt rozdíl od žádných per.

**Čas a souběh:** Synchronní; časové stringy se čtou tak, jak určují svůj offset.


<a id="symbol-e948302590a54464"></a>

### `PenConfig.copyWith`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:583–622`. ID: `SYMBOL-e948302590a54464`.

```dart
PenConfig copyWith({String? penId, String? name, String? insulinType, String? color, String? insulinSubtype, double? cartridgeFullU, double? cartridgeRemainingU, double? lowThresholdU, DateTime? cartridgeChangedAt, bool? trackingEnabled, int? needleInjectionCount, DateTime? needleChangedAt, int? needleMaxInjections, bool? needleTrackingEnabled, String? model, String? modelRaw, double? doseStepU})
```

**Účel:** Vytvoří konfiguraci s vybranými nahrazenými nenull hodnotami.

**Vstupy a výchozí hodnoty:** 17 nullable pojmenovaných parametrů, všechny default null; bool false a číselná 0 jsou nenull.

**Výstup:** Nový PenConfig.

**Postup a jednotky:** U každého pole použije parametr??this.pole, včetně nullable subtype/model/časů a doseStepU.

**Stav a vedlejší účinky:** Nemění původní instanci ani storage.

**Chyby a hranice:** Null zde znamená zachovat. Tímto API nelze vynulovat již nenull nullable pole. Nekontroluje rozsahy ani soulad jednotlivých trackerů.

**Volající a návaznosti:** Editor konfigurace a cartridge/needle služby; k uložení je nutný samostatný setPenConfigs.

**Čas a souběh:** Synchronní.


<a id="symbol-0a66a679dfcea1fe"></a>

### `PenConfig.==`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:625–644`. ID: `SYMBOL-0a66a679dfcea1fe`.

```dart
bool operator ==(Object other)
```

**Účel:** Porovná konfigurace podle všech 17 hodnot.

**Vstupy a výchozí hodnoty:** Object other; this PenConfig.

**Výstup:** bool.

**Postup a jednotky:** Nejprve identical, jinak typ PenConfig a řetězec rovností všech 17 polí ve stejném rozsahu jako hashCode.

**Stav a vedlejší účinky:** Bez účinků.

**Chyby a hranice:** Stejné penId samo nestačí, jiný zůstatek či model znamená nerovnost. Nejde o fyzické porovnání per nebo databázový klíč.

**Volající a návaznosti:** Hodnotové porovnání UI/stavu, hashCode musí zůstat konzistentní s rovností.

**Čas a souběh:** Synchronní.


<a id="symbol-330e2d7e449b6b28"></a>

### `PenConfig.hashCode`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:647–665`. ID: `SYMBOL-330e2d7e449b6b28`.

```dart
int get hashCode
```

**Účel:** Sestaví hash pro hodnotovou rovnost konfigurace.

**Vstupy a výchozí hodnoty:** Všech 17 polí ve stejném pořadí uvedeném v těle.

**Výstup:** int přes Object.hashAll.

**Postup a jednotky:** Vytvoří seznam 17 hodnot a předá hashAll.

**Stav a vedlejší účinky:** Bez persistence.

**Chyby a hranice:** Hash není trvalé ID pera, kryptografický otisk ani garance absence kolizí; shodný hash nedokazuje rovnost.

**Volající a návaznosti:** Společný kontrakt s operator== pro kolekce a UI.

**Čas a souběh:** Synchronní; není vhodné jej vydávat za stabilní serverovou identitu.


<a id="symbol-1417b8da4c74c40f"></a>

### `krokVychozihoPera`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:680–692`. ID: `SYMBOL-1417b8da4c74c40f`.

```dart
double krokVychozihoPera(List<PenConfig> pera, String? posledniRychlePeroSerial)
```

**Účel:** Vybere krok posledního rychlého pera, jinak prvního rychlého, jinak default.

**Vstupy a výchozí hodnoty:** `List<PenConfig>` pera a nullable posledniRychlePeroSerial; jednotka výstupu U.

**Výstup:** double z vybrané PenConfig.krokPeraU, nebo 1,0.

**Postup a jednotky:** Zachová pořadí konfigurací s přesným insulinType==rapid. Je-li poslední serial nenull, první shoda penId má přednost. Jinak první rapid, nebo kKrokPeraVychoziU.

**Stav a vedlejší účinky:** Pouze nový filtrovaný seznam; nic neukládá.

**Chyby a hranice:** Long/mixed/neznámý typ nepoužije; nerovná velikost písmen není rapid. Nenalezený serial není chyba, vede k prvnímu rapid. Nevybírá množství inzulinu.

**Volající a návaznosti:** BolusCalculatorCubit načte konfigurace a poslední rapid serial a deleguje; jeho catch může vrátit null serverovému calleru. Existující CALC-NA-PERO má samostatný výklad zobrazení. Výsledek se posílá v /suggest i v korekčním požadavku.

**Čas a souběh:** Synchronní výběr bez nového časového okna pro poslední dávku.


<a id="symbol-248f9aed7e17799c"></a>

### `krokVychozihoPera.@where:1`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:684–684`. ID: `SYMBOL-248f9aed7e17799c`.

```dart
bool predicate(PenConfig p)
```

**Účel:** Vybere pouze konfigurace označené přesným rychlým typem.

**Vstupy a výchozí hodnoty:** PenConfig p.

**Výstup:** bool p.insulinType==rapid.

**Postup a jednotky:** Přímá case-sensitive rovnost, bez normalizace.

**Stav a vedlejší účinky:** Pouze filtr pro nový seznam.

**Chyby a hranice:** Neodvozuje rychlost z názvu inzulinu ani modelu pera.

**Volající a návaznosti:** krokVychozihoPera před hledáním serialu.

**Čas a souběh:** Synchronní vyhodnocení při toList.


<a id="symbol-1a4cdfc987b80552"></a>

### `PenModel`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:695–708`. ID: `SYMBOL-1a4cdfc987b80552`.

```dart
abstract final class PenModel
```

**Účel:** Definuje dva známé místní kódy modelu a jejich prezentační názvy.

**Vstupy a výchozí hodnoty:** Konstanty novoPen6=novopen6 a echoPlus=echo_plus, nullable text pro helpery.

**Výstup:** Normalizovaný známý kód nebo display text.

**Postup a jednotky:** Abstract final utility třída; normalize dělá přesnou rovnost, displayName switch s fallbackem NovoPen.

**Stav a vedlejší účinky:** Bez persistence a NFC.

**Chyby a hranice:** Katalogový kód není výsledek fyzického měření. Neznámý text normalize zahodí; display fallback neznamená konkrétní model.

**Volající a návaznosti:** PenConfig.fromJson/isEchoPlus a detectModel.

**Čas a souběh:** Synchronní.


<a id="symbol-6cadf4ec169c8b36"></a>

### `PenModel.normalize`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:700–701`. ID: `SYMBOL-6cadf4ec169c8b36`.

```dart
static String? normalize(String? v)
```

**Účel:** Propustí pouze dva přesné uložené kódy.

**Vstupy a výchozí hodnoty:** String? v bez defaultu.

**Výstup:** Stejný v pro novopen6/echo_plus, jinak null.

**Postup a jednotky:** Dvě rovnosti spojené OR a ternární návrat.

**Stav a vedlejší účinky:** Bez účinků.

**Chyby a hranice:** Bez trim, lower či rozpoznání display názvu. Echo Plus ani NOVOPEN6 proto nejsou platný kód.

**Volající a návaznosti:** PenConfig.fromJson a jiné místní obnovy modelu.

**Čas a souběh:** Synchronní.


<a id="symbol-7bb402605a0bb0b2"></a>

### `PenModel.displayName`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:703–707`. ID: `SYMBOL-7bb402605a0bb0b2`.

```dart
static String displayName(String? v)
```

**Účel:** Přeloží známý kód na jméno modelu pro zobrazení.

**Vstupy a výchozí hodnoty:** String? v.

**Výstup:** NovoPen Echo Plus pro echo_plus; „NovoPen 6“ pro novopen6; jinak NovoPen.

**Postup a jednotky:** Switch podle přesných konstant.

**Stav a vedlejší účinky:** Bez účinků.

**Chyby a hranice:** Fallback nepředstírá poznaný model; funkce není lokalizační služba ani detektor NFC.

**Volající a návaznosti:** UI seznamu/průvodce a uložený PenConfig.model.

**Čas a souběh:** Synchronní.


<a id="symbol-2c99ed9a82319c3e"></a>

### `PenUnknownRecord`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:712–719`. ID: `SYMBOL-2c99ed9a82319c3e`.

```dart
class PenUnknownRecord
```

**Účel:** Nese identitu pera a čas záznamu bez známé velikosti.

**Vstupy a výchozí hodnoty:** Final penSerial:String a timestamp:DateTime.

**Výstup:** Datový objekt bez amount/U pole.

**Postup a jednotky:** Pouze konstruktor se dvěma required poli.

**Stav a vedlejší účinky:** Sám nic neukládá.

**Chyby a hranice:** Není to InsulinDose ani 0 U. Třída sama nevynucuje UTC, přestože readDoses vytvoří timestamp isUtc=true.

**Volající a návaznosti:** readDoses.unknownSizeDoses → sheet → PenUnknownDoseStore, oddělené od známých dávek a watermarku.

**Čas a souběh:** Čas je zachovaná událost záznamu, velikost není dopočítána.


<a id="symbol-d832c4fa80977ee5"></a>

### `PenUnknownRecord.new`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:713–713`. ID: `SYMBOL-d832c4fa80977ee5`.

```dart
const PenUnknownRecord({required String penSerial, required DateTime timestamp})
```

**Účel:** Uloží předané pero a čas neznámého záznamu.

**Vstupy a výchozí hodnoty:** Required penSerial:String, timestamp:DateTime.

**Výstup:** Konstantně konstruovatelný PenUnknownRecord.

**Postup a jednotky:** Field-formal přiřazení obou hodnot.

**Stav a vedlejší účinky:** Bez úložiště a detekce modelu.

**Chyby a hranice:** Nevynucuje neprázdné serial ani časovou zónu/rozsah. Nevymýšlí velikost dávky.

**Volající a návaznosti:** readDoses jej vytváří jen z unknown Map s číselným timestamp_ms.

**Čas a souběh:** Synchronní.


<a id="symbol-30370ecad331c4e1"></a>

### `NovoPenScanResult`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:722–764`. ID: `SYMBOL-30370ecad331c4e1`.

```dart
class NovoPenScanResult
```

**Účel:** Sdružuje úspěšný či chybový výsledek skenu a podklady pro caller.

**Vstupy a výchozí hodnoty:** 13 final polí s metadaty, dávkami, logem, error/errorCode, modelem, serialMatchedConfig a unknownSizeDoses; úplná tabulka níže.

**Výstup:** Datový obal, nikoli potvrzení importu nebo synchronizace.

**Postup a jednotky:** Konstruktor ukládá hodnoty; žádné vlastní odvozování počtu, validace serialu či kopie kolekcí.

**Stav a vedlejší účinky:** Nemá vedlejší účinky.

**Chyby a hranice:** Final List neznamená neměnnou kopii. dosesFound může obecně nesouhlasit s doses.length, error a další pole nejsou navzájem automaticky vyloučená. Flag true je shoda konfigurace, ne ověření fyzické identity.

**Volající a návaznosti:** readDoses nastavuje výsledek; sheet rozlišuje chybu, neznámé pero a importovatelné dávky.

**Čas a souběh:** Snapshot na konci skenu, nezaručuje dokončení pozdějších async kroků.


<a id="symbol-c2353c55e58eed98"></a>

### `NovoPenScanResult.new`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:749–763`. ID: `SYMBOL-c2353c55e58eed98`.

```dart
const NovoPenScanResult({String? tagType, String? tagId, String? penId, int dosesFound = 0, List<InsulinDose> doses = const [], String? parseResult, String? error, String? rawFirstPacketHex, List<String> log = const [], bool? serialMatchedConfig, String? errorCode, String? model, List<PenUnknownRecord> unknownSizeDoses = const []})
```

**Účel:** Uloží předané části výsledku s prázdnými kolekcemi jako defaultem.

**Vstupy a výchozí hodnoty:** Všechny parametry nepovinné; dosesFound=0, doses/log/unknownSizeDoses=const[], ostatní nullable default null.

**Výstup:** Konstantně konstruovatelný NovoPenScanResult.

**Postup a jednotky:** Přímé přiřazení všech 13 polí bez odvození a bez kopie.

**Stav a vedlejší účinky:** Bez účinků.

**Chyby a hranice:** Předaný měnitelný seznam zůstává sdílený. Konstruktor sám nezaručí soulad počtu a dávkového seznamu nebo platnost kombinace chyb a úspěchu.

**Volající a návaznosti:** Úspěšná větev readDoses a null/platform/generic error větve mají vlastní sady vyplněných polí.

**Čas a souběh:** Synchronní konstrukce.


<a id="symbol-74eae53e408738b2"></a>

### `kKrokPeraVychoziU`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:669–669`. ID: `SYMBOL-74eae53e408738b2`.

```dart
const double kKrokPeraVychoziU = 1.0;
```

**Účel:** Definuje výchozí softwarový krok ne-Echo a neznámého pera.

**Vstupy a výchozí hodnoty:** Žádné parametry; konstantní double 1.0 v U.

**Výstup:** 1,0 U jako default kroku.

**Postup a jednotky:** Datový literál 1.0.

**Stav a vedlejší účinky:** Bez účinků.

**Chyby a hranice:** Není to doporučené léčebné množství ani validace vlastního pera. Uložený kladný konečný doseStepU má přednost.

**Volající a návaznosti:** PenConfig.krokPeraU a krokVychozihoPera, doložený caller kalkulátoru pro zobrazení Na pero.

**Čas a souběh:** Konstanta, bez časového okna.


<a id="symbol-4c132706d197c32d"></a>

### `kKrokPeraEchoPlusU`

Umístění: `mobile/lib/core/drivers/novopen6_nfc_driver.dart:672–672`. ID: `SYMBOL-4c132706d197c32d`.

```dart
const double kKrokPeraEchoPlusU = 0.5;
```

**Účel:** Definuje výchozí softwarový krok přesně označeného Echo Plus.

**Vstupy a výchozí hodnoty:** Žádné parametry; konstantní double 0.5 v U.

**Výstup:** 0,5 U jako default kroku.

**Postup a jednotky:** Datový literál 0.5.

**Stav a vedlejší účinky:** Bez účinků.

**Chyby a hranice:** Není to nová doporučená dávka nebo doklad fyzické podpory. Vlastní kladný konečný doseStepU je přijat před tímto fallbackem.

**Volající a návaznosti:** PenConfig.krokPeraU při isEchoPlus=true.

**Čas a souběh:** Konstanta, bez časového okna.

[Zpět na rozcestník reference](../README.md) · [Párování importu](pen-sken-import.md) · [Na pero](../../technika/na-pero-cesta-vystupu.md)
