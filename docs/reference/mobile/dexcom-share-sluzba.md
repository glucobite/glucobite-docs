# Telefonní služba Dexcom Share: všech 45 jednotek

[Reference](../README.md) · [Souvislosti, parametry a příklady](../../technika/dexcom-share-mobilni-tok.md) · [Obrazovka a připojení Dexcom](dexcom-senzor-a-pripojeni.md) · [Návod pro uživatele](../../uzivatel/dexcom.md)

Vlastník: mobilní datová vrstva CGM. Stav kontroly: zdrojově ověřeno nezávislým čtením celé služby, relevantní historie a popsaných volajících míst 26. října 2026. Síť, skutečné údaje, databáze, alarmy ani aplikace se při tomto ověření nespouštěly. **NOT_EXECUTED** není vlastnost funkce, ale mez provedeného ověření.

Služba propojuje cloud Dexcom Share s telefonem. Místní DAO je rozhraní pro přístup k databázi; serverDio je odlišný klient pro vlastní backend GlucoBite. Čítač epochy chrání přihlášení před starší odpovědí, generace účtu chrání příslušnost probíhající práce k účtu GlucoBite. Tyto čítače nejsou měřené časy ani jedna společná ochrana všech požadavků.

Níže je všech 45 zachovaných identit: tři třídy, tři konstruktory, šest getterů, 28 metod, tři lokální funkce a dva callbacky. Callbacky mají vlastní popis skutečného spouštěče; jejich role se nepřičítají znovu. Zdrojové rozsahy mohou začínat komentářem, proto je čistý prototyp uveden zvlášť. Stav nasazení konkrétní sestavy určuje [matice vydání](../../zmeny/vydani.md), nikoli přítomnost této reference.

<a id="symbol-78065ff0a6aca23e"></a>

## `DexcomShareService`

**ID:** `SYMBOL-78065ff0a6aca23e` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 23–1018.

```dart
class DexcomShareService
```

**Účel:** Vlastní telefonní relaci Dexcom Share a cestu od stažených hodnot k místní DB a alarmovému rozhodnutí.

**Vstupy a jednotky:** Volitelné Dio pro cloud a server, DAO, AccountScope; údaje přes callbacky; hodiny a stav relace.

**Výsledek:** Stavová služba se streamy, připojením a kontrolou serverové cesty.

**Postup a větve:** Odděluje login, parsování, 60 s polling, účet/generaci a best-effort serverové akce.

**Vedlejší účinky:** Její metody mohou provést HTTP, zápis DB, bezpečné uložení přes injektované callbacky, stream a alarm.

**Chyby a meze:** Pouhá instance, sessionId ani Timer nedokládají zdravou integraci nebo doručený alarm.

**Volající a návaznosti:** injection registruje singleton; dlaždice připojení, detail senzoru, wizard, úklid účtu.

**Čas a souběh:** Žije do dispose; nemá celkový zámek proti překryvu async ticků. Epocha relace a generace účtu jsou různé ochrany.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-62e92bda538b3704"></a>

## `DexcomShareService.new`

**ID:** `SYMBOL-62e92bda538b3704` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 45–58.

```dart
DexcomShareService({Dio? dio, GlucoseReadingDao? glucoseDao, Dio? serverDio, AccountScope? accountScope})
```

**Účel:** Naváže závislosti služby bez přihlášení.

**Vstupy a jednotky:** Nullable Dio/cloud, DAO, serverDio, AccountScope.

**Výsledek:** Nová DexcomShareService s prázdnou relací.

**Postup a větve:** Při chybějícím Dio vytvoří Dio s 15 s connect/receive timeouty a vlastními hlavičkami; ostatní reference jen uloží.

**Vedlejší účinky:** Vzniknou stavové objekty/controllery a případně klient Dio; žádný požadavek ani SQL.

**Chyby a meze:** Chybějící DAO nebrání paměťové cestě; chybějící serverDio znamená nepřístupnou serverovou obsluhu, ne potvrzení vypnutí serveru.

**Volající a návaznosti:** injection.configureDependencies, konstrukce izolovaných testových instancí.

**Čas a souběh:** Synchronní konstrukce; injected Dio si ponechá vlastní nastavení, neprovede se mu defaultní reset.

**Jednotlivé parametry:** `dio`: `Dio?`, `glucoseDao`: `GlucoseReadingDao?`, `serverDio`: `Dio?`, `accountScope`: `AccountScope?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-154baa1d636bf868"></a>

## `DexcomShareService.epochaRelace`

**ID:** `SYMBOL-154baa1d636bf868` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 167–169.

```dart
int get epochaRelace
```

**Účel:** Zpřístupní aktuální čítač explicitních akcí relace.

**Vstupy a jednotky:** Implicitní stav dané instance.

**Výsledek:** int aktuální epochy.

**Postup a větve:** Vrátí _epocha.hodnota.

**Vedlejší účinky:** Žádné I/O ani změna stavu.

**Chyby a meze:** Není generací účtu ani časem.

**Volající a návaznosti:** startovní login v injection

**Čas a souběh:** Synchronní okamžitý snímek; getter nečeká na běžící operace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-34ff989747fb8e09"></a>

## `DexcomShareService.epochaPlati`

**ID:** `SYMBOL-34ff989747fb8e09` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 171–173.

```dart
bool epochaPlati(int zachycena)
```

**Účel:** Ověří, zda od zachycení epochy neproběhla explicitní akce relace.

**Vstupy a jednotky:** int zachycena.

**Výsledek:** bool rovnosti s aktuální epochou.

**Postup a větve:** Deleguje EpochaRelaceCgm.plati.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nevyhodnocuje generaci účtu nebo zastavení polleru.

**Volající a návaznosti:** startovní login v injection.

**Čas a souběh:** Synchronní kontrola, platnost se může po dalším await změnit.

**Jednotlivé parametry:** `zachycena`: `int`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-daff1d686e97bd5d"></a>

## `DexcomShareService.glucoseStream`

**ID:** `SYMBOL-daff1d686e97bd5d` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 178–179.

```dart
Stream<GlucoseReading> get glucoseStream
```

**Účel:** Nabídne odběr nově emitovaných paměťových hodnot.

**Vstupy a jednotky:** Implicitní stav dané instance.

**Výsledek:** Broadcast `Stream<GlucoseReading>`.

**Postup a větve:** Vrátí stream _glucoseController.

**Vedlejší účinky:** Žádné I/O ani změna stavu.

**Chyby a meze:** Nový odběr nereplayuje lastReading a neprovádí fetch.

**Volající a návaznosti:** potenciální odběratelé služby, start k odběru nic nepřipojuje

**Čas a souběh:** Synchronní okamžitý snímek; getter nečeká na běžící operace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-897a54beaceec882"></a>

## `DexcomShareService.logStream`

**ID:** `SYMBOL-897a54beaceec882` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 181–182.

```dart
Stream<String> get logStream
```

**Účel:** Nabídne odběr nových diagnostických zpráv.

**Vstupy a jednotky:** Implicitní stav dané instance.

**Výsledek:** Broadcast `Stream<String>`.

**Postup a větve:** Vrátí stream _logController.

**Vedlejší účinky:** Žádné I/O ani změna stavu.

**Chyby a meze:** Nereplayuje seznam logHistory; po dispose je stream uzavřený.

**Volající a návaznosti:** diagnostičtí odběratelé služby

**Čas a souběh:** Synchronní okamžitý snímek; getter nečeká na běžící operace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-b3a69e82ff12da15"></a>

## `DexcomShareService.isLoggedIn`

**ID:** `SYMBOL-b3a69e82ff12da15` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 193–194.

```dart
bool get isLoggedIn
```

**Účel:** Označí přítomnost použitelné hodnoty sessionId v paměti.

**Vstupy a jednotky:** Implicitní stav dané instance.

**Výsledek:** bool podle nenull sessionId a odlišnosti od nulového UUID.

**Postup a větve:** Porovná _sessionId != null && _sessionId != _invalidId.

**Vedlejší účinky:** Žádné I/O ani změna stavu.

**Chyby a meze:** Neověřuje expiraci, aktuální dostupnost cloudu ani GlucoBite token; samotný predikát nekontroluje prázdný řetězec.

**Volající a návaznosti:** isConnected, _safeFetch, _pollAndSave

**Čas a souběh:** Synchronní okamžitý snímek; getter nečeká na běžící operace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-454e3b0a9693855f"></a>

## `DexcomShareService.isConnected`

**ID:** `SYMBOL-454e3b0a9693855f` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 196–197.

```dart
bool get isConnected
```

**Účel:** Použije stejný lokální stav jako isLoggedIn.

**Vstupy a jednotky:** Implicitní stav dané instance.

**Výsledek:** bool z isLoggedIn.

**Postup a větve:** Pouhá delegace getteru.

**Vedlejší účinky:** Žádné I/O ani změna stavu.

**Chyby a meze:** Není trvalým connected příznakem UserSettings ani serverovým stavem.

**Volající a návaznosti:** wizard_setup_status a UI/diagnostika

**Čas a souběh:** Synchronní okamžitý snímek; getter nečeká na běžící operace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-c96d5b268c171e4a"></a>

## `DexcomShareService.isPolling`

**ID:** `SYMBOL-c96d5b268c171e4a` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 199–200.

```dart
bool get isPolling
```

**Účel:** Řekne, zda služba drží objekt časovače.

**Vstupy a jednotky:** Implicitní stav dané instance.

**Výsledek:** bool _pollTimer != null.

**Postup a větve:** Porovná timer s null.

**Vedlejší účinky:** Žádné I/O ani změna stavu.

**Chyby a meze:** Neprokazuje úspěšný tick, čerstvou hodnotu nebo aktivní zápis; debugPollOnce může běžet s tímto getterem false.

**Volající a návaznosti:** detail senzoru a diagnostické UI

**Čas a souběh:** Synchronní okamžitý snímek; getter nečeká na běžící operace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-575af561749be0f8"></a>

## `DexcomShareService._log`

**ID:** `SYMBOL-575af561749be0f8` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 202–208.

```dart
void _log(String msg)
```

**Účel:** Zaznamená diagnostickou zprávu se značkou DEXCOM.

**Vstupy a jednotky:** msg jako text; místní DateTime.now.

**Výsledek:** void.

**Postup a větve:** Vyřízne HH:mm:ss, přidá prefix, uloží do seznamu, přidá do streamu a debugPrint.

**Vedlejší účinky:** Paměťový logHistory, log stream a debug konzole.

**Chyby a meze:** Historie nemá strop; nepřidává sanitizaci msg nebo výjimek. Zápis do zavřeného controlleru může selhat.

**Volající a návaznosti:** Metody této služby.

**Čas a souběh:** Synchronně při každém volání; čas je lokální text bez data a pásma.

**Jednotlivé parametry:** `msg`: `String`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-81d40feda62e0bf8"></a>

## `DexcomShareService._hostForRegion`

**ID:** `SYMBOL-81d40feda62e0bf8` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 210–214.

```dart
static String _hostForRegion(String region)
```

**Účel:** Vybere implementovaný cloudový host podle regionu.

**Vstupy a jednotky:** String region.

**Výsledek:** String hostu pro us, jp, jinakOUS.

**Postup a větve:** Switch rozpozná přesně us a jp; ostatní hodnoty spadnou do OUS.

**Vedlejší účinky:** Žádné I/O.

**Chyby a meze:** Nevaliduje seznam hodnot ani faktickou funkčnost vzdáleného API.

**Volající a návaznosti:** prihlasit při nastavení baseUrl.

**Čas a souběh:** Synchronní bez stavu.

**Jednotlivé parametry:** `region`: `String`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-1c6058eb16e49682"></a>

## `DexcomShareService.login`

**ID:** `SYMBOL-1c6058eb16e49682` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 218–226.

```dart
Future<bool> login(String username, String password, {String region = 'ous'})
```

**Účel:** Převede tříhodnotový login na původní booleovské rozhraní.

**Vstupy a jednotky:** username, password, region default ous.

**Výsledek:** `Future<bool>`, true jen VysledekPrihlaseniCgm.ok.

**Postup a větve:** Await prihlasit a porovnání výsledku; zahozeno i selhalo jsou false.

**Vedlejší účinky:** Všechny účinky deleguje prihlasit, nic nepersistuje samo.

**Chyby a meze:** False nerozliší změnu relace od chybného přihlášení.

**Volající a návaznosti:** injection při startu.

**Čas a souběh:** Async wrapper; sám nezvyšuje epochu a nekontroluje generaci.

**Jednotlivé parametry:** `username`: `String`, `password`: `String`, `region`: `String`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-2547e05211b5fee6"></a>

## `DexcomShareService.prihlasit`

**ID:** `SYMBOL-2547e05211b5fee6` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 228–332.

```dart
Future<VysledekPrihlaseniCgm> prihlasit(String username, String password, {String region = 'ous', int? epocha, void Function()? priVypadkuSite})
```

**Účel:** Získá cloudovou session s ochranou před starou odpovědí jiné relace.

**Vstupy a jednotky:** username/password, region ous, volitelná zachycená epocha, per-call priVypadkuSite.

**Výsledek:** `Future<VysledekPrihlaseniCgm>`: ok/selhalo/zahozeno.

**Postup a větve:** Zachytí epochu, kontroluje ji před mutací a po každém HTTP await; UUID jméno přeskočí Authenticate, jinak dvoukrokový login; neplatný/prázdný ID odmítne.

**Vedlejší účinky:** Mění region a baseUrl ještě před HTTP; po úspěchu session, jméno, heslo v paměti, lastError; loguje.

**Chyby a meze:** Dio bez response vyvolá priVypadkuSite; HTTP odpověď je jiná větev. Zastaralá odpověď neladí nový lastError. Selhání samo nevymaže předchozí session; nejde o secure-storage persistenci.

**Volající a návaznosti:** login, _tryAutoRelogin, _pripojit.

**Čas a souběh:** Žádný login mutex; epochu zvyšují explicitní akce jinde. Řetězce hesla jsou jen předané argumenty, nejsou zde šifrovaným úložištěm.

**Jednotlivé parametry:** `username`: `String`, `password`: `String`, `region`: `String`, `epocha`: `int?`, `priVypadkuSite`: `void Function()?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-12d42ff902dee226"></a>

## `DexcomShareService.prihlasit.plati`

**ID:** `SYMBOL-12d42ff902dee226` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 249–249.

```dart
bool plati()
```

**Účel:** Znovu otestuje epochu zachycenou konkrétním přihlášením.

**Vstupy a jednotky:** Uzavřená zachycena a instance _epocha.

**Výsledek:** bool.

**Postup a větve:** Vrátí _epocha.plati(zachycena).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není kontrolou serverové session ani generace účtu.

**Volající a návaznosti:** prihlasit před HTTP a po odpovědích/chybách.

**Čas a souběh:** Synchronně při každé hranici, zachycena se v closure nemění.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-b94e5ef0704013b5"></a>

## `DexcomShareService._prihlaseniZahozeno`

**ID:** `SYMBOL-b94e5ef0704013b5` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 334–339.

```dart
VysledekPrihlaseniCgm _prihlaseniZahozeno()
```

**Účel:** Vrátí výsledek zastaralého přihlášení bez přepsání relace.

**Vstupy a jednotky:** Žádný explicitní parametr.

**Výsledek:** VysledekPrihlaseniCgm.zahozeno.

**Postup a větve:** Zapíše informaci do diagnostického logu a vrátí enum.

**Vedlejší účinky:** LogHistory/log stream/debug výstup; není zcela bez účinků.

**Chyby a meze:** Nemění session ani lastError; selhání samotného logování není zde catchováno.

**Volající a návaznosti:** prihlasit v epochových větvích.

**Čas a souběh:** Synchronně; žádné zrušení už odeslaného HTTP.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-e399a2ae89404163"></a>

## `DexcomShareService._unquote`

**ID:** `SYMBOL-e399a2ae89404163` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 341–350.

```dart
static String? _unquote(String? raw)
```

**Účel:** Odstraní obalové uvozovky ID odpovědi.

**Vstupy a jednotky:** Nullable raw String.

**Výsledek:** Nullable String, null jen při raw null.

**Postup a větve:** Trim; při délce>=2 a uvozovkách na obou koncích odstraní jednu dvojici, pak trim.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není JSON dekodér ani validátor UUID; escape sekvence nerozbaluje. Prázdný výsledek odmítá až caller.

**Volající a návaznosti:** prihlasit pro account/session ID.

**Čas a souběh:** Synchronní čistá transformace.

**Jednotlivé parametry:** `raw`: `String?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-a2eda9a061537d39"></a>

## `DexcomShareService._fetchRaw`

**ID:** `SYMBOL-a2eda9a061537d39` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 354–400.

```dart
Future<List<_DexReading>> _fetchRaw()
```

**Účel:** Stáhne a převede kandidáty glykémie z cloudové odpovědi.

**Vstupy a jednotky:** Paměťová session; HTTP parametry minutes 1440, maxCount 288.

**Výsledek:** `Future<List<_DexReading>>`.

**Postup a větve:** POST, plain JSON; nelistové/prázdné tělo vede k[]; skip non-map, null/nekladné Value; num.toInt/`kMgdlNaMmol` (18.0); pustí 0.5…40 včetně, parsuje WT ms a ~/1000, vytvoří lokální DateTime téhož okamžiku.

**Vedlejší účinky:** HTTP do zvoleného Dexcom hostu; bez DB/streamu/alarmu.

**Chyby a meze:** Nečíselný Value může vyhodit cast, chybný JSON parsování; výjimka může zrušit celou dávku. Neřadí/dedupuje ani nefiltroje budoucí/staré WT. Trend field nečte.

**Volající a návaznosti:** _safeFetch.

**Čas a souběh:** Async HTTP; ~/ u záporných ms je ořez k nule, nikoli matematická podlaha. Samotná metoda nehlídá epochu při návratu.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-6fec927ba636e5c2"></a>

## `DexcomShareService._safeFetch`

**ID:** `SYMBOL-6fec927ba636e5c2` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 402–425.

```dart
Future<List<_DexReading>?> _safeFetch()
```

**Účel:** Rozliší potřebu přihlášení od prázdného/neúspěšného fetchu.

**Vstupy a jednotky:** Stav isLoggedIn; případná chyba HTTP/parse.

**Výsledek:** `Future<List<_DexReading>?>`; null pro nepřihlášeno/session error, [] pro ostatní selhání nebo prázdná data.

**Postup a větve:** Není session=>null; jinak await _fetchRaw; session error vynuluje session a nastaví lastError, ostatní chyby vrátí[].

**Vedlejší účinky:** HTTP přes delegaci, logování a případná mutace session/lastError.

**Chyby a meze:** Úspěšný fetch sám nemaže starý lastError. Nemá vlastní epochový guard a nechytá jen autentizační chyby.

**Volající a návaznosti:** _pollAndSave.

**Čas a souběh:** Async; [] není důkaz, že cloud nemá měření, může značit chybu.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-d2d3863ad51b5776"></a>

## `DexcomShareService._isSessionError`

**ID:** `SYMBOL-d2d3863ad51b5776` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 427–437.

```dart
static bool _isSessionError(int? status, String body)
```

**Účel:** Klasifikuje chybu odpovědi pro opětovné přihlášení.

**Vstupy a jednotky:** Nullable status, int; body String.

**Výsledek:** bool.

**Postup a větve:** True pro 401 nebo 500+trim prázdné; jinak case-insensitive substring sessionidnotfound/sessionnotvalid/invalidsession/sessionid.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Substring sessionid je široká heuristika bez vazby na status; neslibuje přesnou diagnózu libovolné odpovědi.

**Volající a návaznosti:** _safeFetch při DioException.

**Čas a souběh:** Synchronní čistý predikát.

**Jednotlivé parametry:** `status`: `int?`, `body`: `String`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-ec17fc9190b13046"></a>

## `DexcomShareService._parseWtMillis`

**ID:** `SYMBOL-ec17fc9190b13046` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 439–447.

```dart
static int? _parseWtMillis(String? wt)
```

**Účel:** Získá celé milisekundy WT bez použití lokálního pásma.

**Vstupy a jednotky:** Nullable text WT.

**Výsledek:** int? milisekund.

**Postup a větve:** Null=>null; první Date\((-?\d+) kdekoli v textu; jinak int.tryParse trim.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje uzavírací závorku ani suffix; offset ignoruje; nevaliduje fyzické stáří. Neúspěch=>null.

**Volající a návaznosti:** _fetchRaw.

**Čas a souběh:** Synchronně; epoch sekundy a DateTime vytváří až caller.

**Jednotlivé parametry:** `wt`: `String?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-adb72f8442c79cd7"></a>

## `DexcomShareService.startPolling`

**ID:** `SYMBOL-adb72f8442c79cd7` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 451–463.

```dart
void startPolling()
```

**Účel:** Zapne opakované telefonní stahování.

**Vstupy a jednotky:** Aktuální timer a stav instance.

**Výsledek:** void; async první tick se nečeká.

**Postup a větve:** Je-li timer nonnull nic; jinak _pollingActive=true, log, okamžitý _pollAndSave a Timer.periodic 60 s.

**Vedlejší účinky:** Změna guardu, timeru a zahájení fetchu/DB/alarmové práce.

**Chyby a meze:** Start sám neověřuje login ani úspěšnost prvního ticku; nechycuje jeho Future chyby.

**Volající a návaznosti:** connect/_pripojit, injection start.

**Čas a souběh:** Bez serializace; pokud tick trvá déle než interval, další může začít dřív, než předchozí skončí.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-304d8660e7d4ee58"></a>

## `DexcomShareService.startPolling.@periodic:1`

**ID:** `SYMBOL-304d8660e7d4ee58` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 461–461.

```dart
(_)
```

**Účel:** Vyvolá další poll při události Timeru.

**Vstupy a jednotky:** Timer _ je ignorován, zachycená instance služby.

**Výsledek:** Timer výsledek nepoužívá; tělo zavolá _pollAndSave.

**Postup a větve:** Přímá delegace bez await, testu stavu nebo dalšího catch.

**Vedlejší účinky:** Spustí async tick se všemi jeho účinky.

**Chyby a meze:** Nezaručuje dokončení/úspěch pollu a Timer nečeká Future.

**Volající a návaznosti:** Timer.periodic vytvořený startPolling.

**Čas a souběh:** Po 60 s intervalech, nikoli 60 s po dokončení předchozího ticku.

**Jednotlivé parametry:** `_`: `Timer`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-f5e45328d3acf160"></a>

## `DexcomShareService.stopPolling`

**ID:** `SYMBOL-f5e45328d3acf160` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 465–472.

```dart
void stopPolling()
```

**Účel:** Zakáže budoucí zápisy a zruší časovač.

**Vstupy a jednotky:** Aktuální guard a timer.

**Výsledek:** void.

**Postup a větve:** Nejprve pollingActive=false, pak cancel, timer=null, log.

**Vedlejší účinky:** Mění stav služby a ruší Timer.

**Chyby a meze:** Neodpojuje cloud/server, nemaže credentials, neposouvá epochu a neruší již probíhající HTTP/Future.

**Volající a návaznosti:** Úklid účtu, disconnect, clearCredentials, zahoditRelaciVPameti, dispose.

**Čas a souběh:** Synchronně; opakované cancel bezpečné, in-flight práce doběhne k dalším guardům.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-33fe552c5629ea10"></a>

## `DexcomShareService._tryAutoRelogin`

**ID:** `SYMBOL-33fe552c5629ea10` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 474–552.

```dart
Future<bool> _tryAutoRelogin()
```

**Účel:** Pokusí se tiše obnovit cloudovou session.

**Vstupy a jednotky:** Paměťové údaje nebo nullable async provider, _pripojeniBezi, epocha, hodiny, lastFailed.

**Výsledek:** `Future<bool>`.

**Postup a větve:** Během connect=>false; zachytí epochu před providerem; chybějící údaje=>false; při cooldown<5 min=>false; při sdíleném odkladu (`DexcomOdklad.jeVOdkladuTed`)=>false bez loginu; prihlasit s callbackem; ok maže cooldown i sdílený odklad (`DexcomOdklad.vynulujTed`, bez čekání), zahozeno/síť bezresponse nezakládá nový cooldown, odmítnutí ano.

**Vedlejší účinky:** Může číst bezpečné úložiště přes callback, provést login, změnit cooldown a log.

**Chyby a meze:** Provider await je před try/catch, jeho chyba může propagovat. Síťová větev nemaže případný dřívější timestamp. Generic catch v login části zakládá cooldown.

**Volající a návaznosti:** _pollAndSave před prvním fetch a po expiraci.

**Čas a souběh:** Cooldown používá now zachycené před loginem, hrana 5 min je povolená; není zde vlastní retry smyčka ani čekání 5 min.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-8aeb646312669ad3"></a>

## `DexcomShareService._tryAutoRelogin.@priVypadkuSite:1`

**ID:** `SYMBOL-8aeb646312669ad3` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 523–525.

```dart
()
```

**Účel:** Označí síťovou větev právě probíhajícího reloginu.

**Vstupy a jednotky:** Uzavřený lokální bool vypadekSite.

**Výsledek:** void.

**Postup a větve:** Nastaví vypadekSite=true.

**Vedlejší účinky:** Jen lokální flag tohoto volání.

**Chyby a meze:** Nejde o sdílený lastError ani samotný síťový probe.

**Volající a návaznosti:** prihlasit přes per-call priVypadkuSite v DioException bez response.

**Čas a souběh:** Synchronní callback po konkrétní chybě loginu; používá se po await při rozhodnutí cooldownu.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-6252a00c40324b57"></a>

## `DexcomShareService.debugPollOnce`

**ID:** `SYMBOL-6252a00c40324b57` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 554–560.

```dart
Future<void> debugPollOnce()
```

**Účel:** Umožní jeden awaitovatelný tick bez Timeru.

**Vstupy a jednotky:** Stav služby, žádný parametr.

**Výsledek:** `Future<void>` z _pollAndSave.

**Postup a větve:** Nastaví pollingActive=true a deleguje.

**Vedlejší účinky:** Může spustit skutečné HTTP, DB, stream, alarm; visibleForTesting není simulace.

**Chyby a meze:** Samo nenastavuje Timer ani nevrací guard zpět; chyby delegace propagují.

**Volající a návaznosti:** Izolované testové callery; není běžná uživatelská akce.

**Čas a souběh:** Caller může await dokončení; bez další serializace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-186198286c866673"></a>

## `DexcomShareService._pollAndSave`

**ID:** `SYMBOL-186198286c866673` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 562–709.

```dart
Future<void> _pollAndSave()
```

**Účel:** Zpracuje jedno stažení pod zachycenou generací účtu.

**Vstupy a jednotky:** Stav pollingu, session, DAO, activeCgmUserId, vrácené hodnoty, alarmSink.

**Výsledek:** `Future<void>`; případné streamové čtení a lokální pending řádky.

**Postup a větve:** Zachytí generaci; potřebný relogin; safeFetch a nejvýše jeden retry po null; guard/session; deduplikace podle zdroje a času; insert s dexcom_epoch; najde maximum epoch; odfiltruje jen rovnost lastEmitted; aktualizuje lastReading/stream; evaluate priorit a teprve při drives=true volá alarmSink.

**Vedlejší účinky:** HTTP, selektivní DBinsert, paměťový stav, stream, diagnostickýlog a volání alarmové vrstvy.

**Chyby a meze:** Bez DAO může přesto emitovat/alarmovat. Insert chyby se logují a další body pokračují; exists query chyby nejsou v tom catchi. Alarmový blok chyby tlumí. DB zápis není důkaz serverového přenosu; stejná epoch není totéž jako jen novější.

**Volající a návaznosti:** startPolling timer/první tick, debugPollOnce.

**Čas a souběh:** Async bez in-flight mutexu; generace se testuje před inserty i streamem a po evaluate. lastEmitted se nastaví před evaluate, takže neúspěšný alarm se stejnou epochou tímto kanálem znovu nevynutí.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-e2ddb41b0416c2f7"></a>

## `DexcomShareService._pollAndSave.porad`

**ID:** `SYMBOL-e2ddb41b0416c2f7` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 568–568.

```dart
bool porad()
```

**Účel:** Zkontroluje zápisovou příslušnost konkrétního ticku.

**Vstupy a jednotky:** Zachycená generace, _pollingActive.

**Výsledek:** bool.

**Postup a větve:** AND pollingActive s AccountScope.isCurrent(generace).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není kontrolou sessionId, token expiry nebo epochy CGM relace.

**Volající a návaznosti:** Guardy uvnitř _pollAndSave.

**Čas a souběh:** Synchronní test při více async hranicích; úspěch není rezervací na pozdější dobu.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-b912df102b80f70a"></a>

## `DexcomShareService.connect`

**ID:** `SYMBOL-b912df102b80f70a` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 713–758.

```dart
Future<bool> connect(String username, String password, {String region = 'ous', void Function()? priPredbehnuti})
```

**Účel:** Obalí explicitní připojení blokací souběžného auto-reloginu.

**Vstupy a jednotky:** username, password, region ous, per-call priPredbehnuti.

**Výsledek:** `Future<bool>` delegovaný z _pripojit.

**Postup a větve:** Zvýší početconnect; await helper; ve finally vždy sníží čítač.

**Vedlejší účinky:** Účinky připojení plus čítač běžících připojení.

**Chyby a meze:** Neserializuje dvě explicitní connect, pouze blokuje vstup do auto-reloginu; true neprokazuje serverovou zálohu.

**Volající a návaznosti:** DexcomConnectDialog._submit.

**Čas a souběh:** Čítač platí po celé await trvání i při výjimce/předběhnutí.

**Jednotlivé parametry:** `username`: `String`, `password`: `String`, `region`: `String`, `priPredbehnuti`: `void Function()?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-9db8ea7247f81a9a"></a>

## `DexcomShareService._pripojit`

**ID:** `SYMBOL-9db8ea7247f81a9a` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 760–823.

```dart
Future<bool> _pripojit(String username, String password, {required String region, void Function()? priPredbehnuti})
```

**Účel:** Připojí telefonní cestu a pokusí se provisionovat server.

**Vstupy a jednotky:** credentials, required region, optional callback; aktuální generace.

**Výsledek:** `Future<bool>`; true jen dokončený telefonní postup bez zachycené změny.

**Postup a větve:** Nová epocha, login; rozliší zahozeno/generaci/selhání; po úspěchu bez čekání vynuluje sdílený odklad (`DexcomOdklad.vynulujTed`); saver best-effort; kontrola epochy a generace; startPolling; await odeslání serveru; znovu kontroly; true.

**Vedlejší účinky:** Mění relaci, persistuje přes saver, zapnetimer a může poslat heslo autentizovanému backendu.

**Chyby a meze:** Saver/push chyby nejsou nutně false; předběhnutí nesmí uklidit novou relaci. Změna generace po serverPOST jen nastaví lastError a vrátífalse, poller sama nezastaví.

**Volající a návaznosti:** connect.

**Čas a souběh:** Epocha a generace zachycené před prvním await; žádný multi-step atomický commit mezi secure storage a serverem.

**Jednotlivé parametry:** `username`: `String`, `password`: `String`, `region`: `String`, `priPredbehnuti`: `void Function()?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-28f2f9b5a063de13"></a>

## `DexcomShareService._pripojit.predbehnut`

**ID:** `SYMBOL-28f2f9b5a063de13` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 762–765.

```dart
bool predbehnut()
```

**Účel:** Oznámí předběhnutí novější explicitní akcí.

**Vstupy a jednotky:** Uzavřený nullable priPredbehnuti.

**Výsledek:** bool false z _connectPredbehnut.

**Postup a větve:** Vyvolá callback a vrátí helper.

**Vedlejší účinky:** Callback může změnit stav callera; následně log.

**Chyby a meze:** Výjimka callbacku není lokálně tlumená, takže může propagovat místo false.

**Volající a návaznosti:** _pripojit na epochových hranicích.

**Čas a souběh:** Synchronně při zjištění předběhnutí; žádné mazání novější relace.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-98ec9480d978cc6f"></a>

## `DexcomShareService._prerusenoZmenouUctu`

**ID:** `SYMBOL-98ec9480d978cc6f` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 828–835.

```dart
bool _prerusenoZmenouUctu()
```

**Účel:** Zahodí paměťovou relaci starého připojování při změně generace.

**Vstupy a jednotky:** Stav instance.

**Výsledek:** bool false.

**Postup a větve:** Log, zahoditRelaciVPameti, lastError=account_changed, false.

**Vedlejší účinky:** Nová epocha, zastavení časovače, reset paměti a chybový kód přes delegaci.

**Chyby a meze:** Nečistí úložiště ani server; nezaměňovat s _connectPredbehnut.

**Volající a návaznosti:** _pripojit při zjištění generace před některými kroky.

**Čas a souběh:** Synchronní, nečeká běžící HTTP.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-e4d9a6792da38a5c"></a>

## `DexcomShareService._connectPredbehnut`

**ID:** `SYMBOL-e4d9a6792da38a5c` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 837–842.

```dart
bool _connectPredbehnut()
```

**Účel:** Vrátí odmítnutí starého připojení bez zásahu do nové relace.

**Vstupy a jednotky:** Žádné explicitní vstupy.

**Výsledek:** bool false.

**Postup a větve:** Jen log a false.

**Vedlejší účinky:** Diagnostický log.

**Chyby a meze:** Nezmění session, timer, lastError ani uložené údaje.

**Volající a návaznosti:** _pripojit.predbehnut.

**Čas a souběh:** Synchronní; už odeslané požadavky neodvolá.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-dafd854327b7f0ba"></a>

## `DexcomShareService.zahoditRelaciVPameti`

**ID:** `SYMBOL-dafd854327b7f0ba` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 844–859.

```dart
void zahoditRelaciVPameti()
```

**Účel:** Zapomene místní relaci bez odpojení uložené/serverové cesty.

**Vstupy a jednotky:** Paměť instance.

**Výsledek:** void.

**Postup a větve:** Nová epocha, stopPolling, session/jméno/heslo/lastEmitted/cooldown/lastReading=null.

**Vedlejší účinky:** Reset paměti a časovače, log.

**Chyby a meze:** lastError záměrně nemaže; bezpečné úložiště ani server nekontaktuje.

**Volající a návaznosti:** _prerusenoZmenouUctu, injection startovní rozhodnutí.

**Čas a souběh:** Synchronní; starší login později neprojde epochou, probíhající fetch samotný se neruší.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-be72b4f00a169e55"></a>

## `DexcomShareService.disconnect`

**ID:** `SYMBOL-be72b4f00a169e55` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 861–882.

```dart
Future<void> disconnect()
```

**Účel:** Zastaví telefonní relaci a pokusí se smazat údaje i serverové napojení.

**Vstupy a jednotky:** Cleaner callback a volitelný serverDio.

**Výsledek:** `Future<void>`; nevrací booleovské potvrzení serverového úspěchu.

**Postup a větve:** Nová epocha, zastavení a reset včetně lastError; cleaner s catch; čeká na delegované odpojení serveru; log Odpojeno.

**Vedlejší účinky:** Paměť/timer, volitelné bezpečné úložiště a HTTP DELETE.

**Chyby a meze:** Serverový false se ve wrapperu zahodí; samotné dokončení a log Odpojeno neprokazují odpojený server. UI se doptá statusu.

**Volající a návaznosti:** DexcomConnectionTile._disconnect.

**Čas a souběh:** Asynchronní čistič předchází serverovému DELETE. Tento DELETE nenese značku generace; probíhající fetch se přímo neruší.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-df06daf856c0a6c0"></a>

## `DexcomShareService._pushCredentialsToServer`

**ID:** `SYMBOL-df06daf856c0a6c0` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 884–917.

```dart
Future<void> _pushCredentialsToServer(String username, String password, String region, {int? generace})
```

**Účel:** Pošle údaje backendu pro nezávislou serverovou cestu.

**Vstupy a jednotky:** username, password, region, optional generace; serverDio.

**Výsledek:** `Future<void>`, best-effort, bez vrácení serverového stavu.

**Postup a větve:** Chybějící Dio či zastaralá generace=>return; POST /api/v 1/dexcom/connect; volitelně označí generaci; loguje úspěch či chybu.

**Vedlejší účinky:** Autentizovaný HTTP se zadaným heslem; log bez explicitního hesla v textu této metody.

**Chyby a meze:** Všechny zachycené chyby tlumí; úspěšný request není měření běžícího záložního polleru.

**Volající a návaznosti:** _pripojit po startPolling.

**Čas a souběh:** Async, značka generace v extra kontrolována AuthInterceptorem při odeslání; bez generace jde běžná neoznačená cesta.

**Jednotlivé parametry:** `username`: `String`, `password`: `String`, `region`: `String`, `generace`: `int?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-3b5e78d1f33f0f31"></a>

## `DexcomShareService._deleteCredentialsFromServer`

**ID:** `SYMBOL-3b5e78d1f33f0f31` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 919–921.

```dart
Future<void> _deleteCredentialsFromServer()
```

**Účel:** Deleguje serverové odpojení a zahodí boolean výsledek.

**Vstupy a jednotky:** Stav serverDio.

**Výsledek:** `Future<void>`.

**Postup a větve:** Await stopServerConnection bez zpracování vráceného bool.

**Vedlejší účinky:** Případné HTTP a logování z delegace.

**Chyby a meze:** False se netransformuje na výjimku nebo stav UI.

**Volající a návaznosti:** disconnect.

**Čas a souběh:** Async, dokončení není potvrzený serverový úspěch.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-55bb7996f9fccc6e"></a>

## `DexcomShareService.stopServerConnection`

**ID:** `SYMBOL-55bb7996f9fccc6e` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 923–953.

```dart
Future<bool> stopServerConnection()
```

**Účel:** Požádá o zrušení serverového napojení právě autentizovaného účtu.

**Vstupy a jednotky:** Volitelný serverDio s aktuálním JWT.

**Výsledek:** `Future<bool>`:true při dokončeném DELETE nebo chybě s HTTP 404; false v ostatních chybách nebo při chybějícím Dio.

**Postup a větve:** DELETE /api/v 1/dexcom/disconnect; větev chyby 404 považuje cíl za splněný; ostatní chyby loguje a vrátí false.

**Vedlejší účinky:** HTTP a diagnostické logy; nemění telefonní poller ani úložiště.

**Chyby a meze:** Neřeší předchozí účet po přepnutí, neoznačuje generaci. Dlaždice ověřuje aktuální stav následným GET.

**Volající a návaznosti:** Akce zastavení serveru v UI a _deleteCredentialsFromServer.

**Čas a souběh:** Async vůči právě přihlášenému účtu klienta; není transakcí s výměnou lokálního účtu.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-9e47c6e66258af75"></a>

## `DexcomShareService.fetchServerStatus`

**ID:** `SYMBOL-9e47c6e66258af75` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 955–980.

```dart
Future<DexcomServerStatus?> fetchServerStatus()
```

**Účel:** Získá tříhodnotovou informaci o serverovém napojení.

**Vstupy a jednotky:** Volitelný serverDio, JSON Map z GET status.

**Výsledek:** `Future<DexcomServerStatus?>`; null znamená neznámý stav, jinak DTO obsahuje connected=true/false.

**Postup a větve:** GET; není-li tělo Map, vrátí null; connected jen doslovná hodnota true; region String?, last_sync převede přes DateTime.tryParse nebo null; catch=>null.

**Vedlejší účinky:** HTTP bez změny místního polleru nebo přihlašovacích údajů.

**Chyby a meze:** Chybné typy region nebo last_sync mohou skončit v catch jako null; null neznamená odpojeno. Datum není upraveno na now ani čerstvost.

**Volající a návaznosti:** DexcomConnectionTile._loadStatus/_disconnect/_stopServerConnection.

**Čas a souběh:** Jednorázový asynchronní snímek, nikoli reaktivní stream; lastSync není čas telefonu načtené glykémie.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-b8ab87d074b06fd3"></a>

## `DexcomShareService.clearCredentials`

**ID:** `SYMBOL-b8ab87d074b06fd3` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 984–1010.

```dart
Future<void> clearCredentials()
```

**Účel:** Odstraní místní napojení při změně účtu.

**Vstupy a jednotky:** Cleaner callback a paměť služby.

**Výsledek:** `Future<void>`.

**Postup a větve:** Nová epocha, zastavení časovače, reset včetně lastError; čeká na cleaner a případnou chybu zachytí.

**Vedlejší účinky:** Paměť/timer a lokální persistované údaje přes callback.

**Chyby a meze:** Záměrně žádný serverový DELETE; nenaznačuje serverové odpojení. Selhání cleaneru zachytí a loguje.

**Volající a návaznosti:** AuthRepositoryImpl._clearCgmCredentials při přepnutí účtu, nikoli při běžném odhlášení téhož účtu.

**Čas a souběh:** Asynchronní čistič bez závislosti na serveru; starší přihlášení se ověří vůči nové epoše.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-0451d633b7794a19"></a>

## `DexcomShareService.dispose`

**ID:** `SYMBOL-0451d633b7794a19` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 1012–1017.

```dart
void dispose()
```

**Účel:** Uvolní časovač a uzavře oba streamové controllery.

**Vstupy a jednotky:** Stav instance.

**Výsledek:** void; Future z close se zde nečekají.

**Postup a větve:** stopPolling, glucoseController.close, logController.close.

**Vedlejší účinky:** Ukončení streamů a timeru.

**Chyby a meze:** Nemění epochu, nečeká na probíhající poll nebo login, nemaže údaje a neodpojuje server. Přeživší logování nemá obecnou kontrolu isClosed.

**Volající a návaznosti:** Vlastník životního cyklu služby; přímý produkční caller dispose nebyl v omezeném hledání doložen.

**Čas a souběh:** Synchronní rozhraní nečeká na asynchronní close; nezaručuje, že ostatní operace už doběhly.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-a876f37783c5c9bb"></a>

## `DexcomServerStatus`

**ID:** `SYMBOL-a876f37783c5c9bb` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 1020–1034.

```dart
class DexcomServerStatus
```

**Účel:** Nese přečtený stav backendového Dexcom napojení.

**Vstupy a jednotky:** connected jako bool, region jako String?, lastSync jako DateTime?.

**Výsledek:** Immutable DTO.

**Postup a větve:** Tři final pole, bez vlastní logiky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenahrazuje null z celého GET, nevyhodnocuje čerstvost ani stav telefonu.

**Volající a návaznosti:** fetchServerStatus a dlaždice.

**Čas a souběh:** Snímek konkrétní odpovědi bez aktualizačního časovače.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-74e3c160af2f7b1b"></a>

## `DexcomServerStatus.new`

**ID:** `SYMBOL-74e3c160af2f7b1b` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 1025–1029.

```dart
const DexcomServerStatus({required this.connected, this.region, this.lastSync})
```

**Účel:** Vytvoří stavový DTO serveru.

**Vstupy a jednotky:** Povinný connected; nullable region a lastSync.

**Výsledek:** DexcomServerStatus.

**Postup a větve:** Pouze inicializace final polí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádná validace data nebo logické vazby connected/lastSync.

**Volající a návaznosti:** fetchServerStatus.

**Čas a souběh:** Synchronní const konstruktor.

**Jednotlivé parametry:** `connected`: `bool`, `region`: `String?`, `lastSync`: `DateTime?`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-09ec48b717354d64"></a>

## `_DexReading`

**ID:** `SYMBOL-09ec48b717354d64` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 1036–1047.

```dart
class _DexReading
```

**Účel:** Nese interně převedenou cloudovou hodnotu.

**Vstupy a jednotky:** timestamp, valueMmol, epochSeconds.

**Výsledek:** Immutable privátní DTO.

**Postup a větve:** Tři final pole; obsah připraví _fetchRaw.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez vlastní validace; nenese trend.

**Volající a návaznosti:** _fetchRaw vytváří, _pollAndSave zpracovává.

**Čas a souběh:** Čas měření se liší od času přijetí a připojení.

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

<a id="symbol-339643c93269dcdb"></a>

## `_DexReading.new`

**ID:** `SYMBOL-339643c93269dcdb` · **Zdroj:** `mobile/lib/core/services/dexcom_share_service.dart`, řádky 1038–1042.

```dart
const _DexReading({required this.timestamp, required this.valueMmol, required this.epochSeconds})
```

**Účel:** Zkonstruuje interní hodnotu bez dalšího přepočtu.

**Vstupy a jednotky:** Povinné DateTime timestamp, double valueMmol a int epochSeconds.

**Výsledek:** _DexReading.

**Postup a větve:** Přiřadí pole v const konstruktoru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje vzájemnou shodu timestamp a epochSeconds ani rozsah hodnoty; za vstupy odpovídá caller.

**Volající a návaznosti:** _fetchRaw.

**Čas a souběh:** Synchronní; příprava timestamp už proběhla u callera.

**Jednotlivé parametry:** `timestamp`: `DateTime`, `valueMmol`: `double`, `epochSeconds`: `int`. Jejich povinnost, default, význam a jednotky uvádí [společný kontrakt](../../technika/dexcom-share-mobilni-tok.md#parametry-jednotlivych-volani).

**Ověření:** čtení zdrojů; bez nového spuštění dané operace. [Systémový kontext a syntetické příklady](../../technika/dexcom-share-mobilni-tok.md).

