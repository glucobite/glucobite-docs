# Diagnostická stránka: LibreLinkUp a životnost

Cesta `/debug` má vlastní routerovou bránu `kDebugMode`; mimo debug režim přesměruje na `/`. Tato omezená kontrola neobnovuje celý router ani jeho další brány.

Tato reference popisuje pět metod a jedenáct callbacků diagnostické stránky. Jde o vývojářskou cestu připojení; běžné připojování CGM a vnitřní algoritmy služby mají vlastní [referenci LibreLinkUp](librelinkup-sluzba.md). [Technický průchod](../../technika/debug-librelinkup-a-zivotnost.md) vysvětluje pořadí kroků a asynchronní hranice.

Čtený zdroj: `mobile/lib/presentation/pages/debug/debug_page.dart`, ručně ověřené vlastní rozsahy 93–111 a 530–616 dne 5. listopadu 2026. Kontext UI je omezen na řádky 1850–1898. Tím se neobnovuje posudek celé třídy ani její metody `build`. Příklady níže jsou očekávání z kódu a nebyly spuštěny.

## Stav, který propojuje jednotlivé funkce

| Pole | Typ | Počáteční stav a význam |
|---|---|---|
| `_lluService` | `LibreLinkUpService?` | null: Přímá instance vlastněná diagnostickou stránkou; může se při každém login nahradit. |
| `_lluStatus` | `String` | Not connected: Text poslední zde zapsané fáze; není strojový enum ani samotný důkaz dostupného měření. |
| `_lluLog` | `String` | empty: Spojená historie z instance služby; není samostatná redakční či per-account cache. |
| `_lluEmailController` | `TextEditingController` | TextEditingController(): Pracovní text emailu, obnovitelný při prázdném poli a zrušený v dispose. |
| `_lluPasswordController` | `TextEditingController` | TextEditingController(): Pracovní text hesla; obscureText mění vykreslení pole, nikoli existenci textu v paměti. |

Související úklid se týká také kontroleru přepisu účtu, kontroleru ruční MAC adresy a dvou BLE driverů. Jejich algoritmy se zde znovu nepřejímají. Žádné skutečné přihlašovací údaje ani logy nebyly otevřeny.

<a id="symbol-8f8a3dfeb881003a"></a>

## _DebugPageState.dispose

```dart
void dispose()
```

Metoda vrací `void` a nečeká na dokončení zahájených asynchronních operací.

**Účel:** Postupně zruší čtyři textové kontrolery, LLU službu a L2P driver, zahájí odpojení L3 bez čekání na dokončení a zavolá super.

**Vstupy a zachycený stav:** Žádný parametr; čte pole kontrolerů a nullable instancí třídy.

**Výstup:** Synchronní návrat void. Odpojení L3 je zahájeno přes unawaited, není součástí dokončeného návratu.

**Průchod:** Postupně zruší čtyři textové kontrolery, LLU službu a L2P driver, zahájí odpojení L3 bez čekání na dokončení a zavolá super. Nemá vlastní catch ani čekání na dokončení všech Future.

**Vedlejší účinky:** Ruší kontrolery, volá dispose služeb/driveru, zahajuje odpojení a volá super.dispose.

**Chyby a meze:** Nemá vlastní catch. Synchronní výjimka v předchozím kroku zabrání následujícím voláním; chyby zahájených asynchronních operací se zde nezpracují.

**Čas, souběh a životnost:** Je to Flutter lifecycle callback. Nevytváří explicitní await-all ani vlastní seznam StreamSubscription.

**Skutečné volání:** Flutter State lifecycle; nejde o tlačítko uživatele.

**Příklad DLLU16-01 — NOT_EXECUTED:** Při existujících službách se zavolá úklid v tomto pořadí; Future odpojení může ještě pokračovat po návratu.

Doslovný vlastní výřez, řádky 95–106:

```dart
  void dispose() {
    _accountIdController.dispose();
    _l2pMacController.dispose(); // M118
    _lluEmailController.dispose();
    _lluPasswordController.dispose();
    _lluService?.dispose();
    // T1.1 (baterie): ukliď BLE drivery (debug-only spike) — jinak GATT spojení
    // + subscriptiony visí po odchodu ze stránky (drží rádio + blokují Libre app).
    _l2pBleDriver?.dispose();
    unawaited(_bleDriver?.disconnectMultiReceiver());
    super.dispose();
  }
```

<a id="symbol-a660c153315e6a91"></a>

## _DebugPageState.initState

```dart
void initState()
```

Metoda vrací `void` a nečeká na dokončení zahájených asynchronních operací.

**Účel:** Po super.initState zahájí _loadCounts a _lluLoadSavedCredentials bez await, společného catch nebo automatického LLU přihlášení.

**Vstupy a zachycený stav:** Žádné parametry; využívá závislosti uvnitř _loadCounts a _lluLoadSavedCredentials.

**Výstup:** void bez čekání na dva spuštěné Future.

**Průchod:** Po super.initState zahájí _loadCounts a _lluLoadSavedCredentials bez await, společného catch nebo automatického LLU přihlášení.

**Vedlejší účinky:** Zahájí načítání počtů a obnovu kontrolerů po super.initState.

**Chyby a meze:** Nemá vlastní catch pro synchronní ani pozdější asynchronní selhání.

**Čas, souběh a životnost:** Oba procesy běží bez společného pořadového čekání; žádná automatická LLU relace.

**Skutečné volání:** Flutter State lifecycle; přijatý algoritmus _loadCounts je jen závislost.

**Příklad DLLU16-02 — NOT_EXECUTED:** Při pomalém načítání počtů se přesto hned zahájí obnova textových polí; žádné přihlášení tím nevznikne.

Doslovný vlastní výřez, řádky 109–113:

```dart
  void initState() {
    super.initState();
    _loadCounts();
    _lluLoadSavedCredentials();
  }
```

<a id="symbol-04d82bb406edc9e0"></a>

## _DebugPageState._lluLogin

```dart
Future<void> _lluLogin()
```

Signatura odpovídá vlastní deklaraci; návratový `Future` neznamená, že na něj UI či lifecycle čeká.

**Účel:** Ořízne oba vstupy, odmítne prázdno, nahradí službu přímým konstruktorem a registruje log listener.

**Vstupy a zachycený stav:** Bez parametrů. Čte text emailu a hesla ze dvou kontrolerů; oba trimuje, vyžaduje neprázdnost.

**Výstup:** `Future<void>`; stavy a logy jsou výstupy v polích stránky, nikoli návratový výsledek.

**Průchod:** Ořízne oba vstupy, odmítne prázdno, nahradí službu přímým konstruktorem a registruje log listener. Await login; po úspěchu postupně uloží email a heslo, fetchConnections a případně startPolling+glucose listener. Nemá vlastní try/catch, busy/generation ani úplné mounted kontroly po uložení.

**Vedlejší účinky:** Likvidace staré a konstrukce nové služby, dva listen odběry, volání login/fetch/poll a sekvenční persistence přes UserSettingsService.

**Chyby a meze:** Není zde try/catch. False login/fetch mají vlastní UI větev, výjimka ze služby, DI nebo storage se místně nepřekládá.

**Čas, souběh a životnost:** Mounted je po login a fetch i v listen tělech, ale chybí po obou storage await před Fetching connections. Neexistuje busy/generation; pokračování a callbacky čtou proměnlivé _lluService.

**Skutečné volání:** UI onPressed na řádku1878. Je dostupný, pokud _lluService?.isLoggedIn není true; samotná metoda tuto podmínku znovu neověřuje.

**Příklad DLLU16-03 — NOT_EXECUTED:** Dvojí rychlé stisknutí může nahradit službu; pozdější pokračování čte proměnlivé pole služby. Po chybě zápisu hesla může být email již uložen, fetch se nezahájí.

Doslovný vlastní výřez, řádky 532–594:

```dart
  Future<void> _lluLogin() async {
    final email = _lluEmailController.text.trim();
    final password = _lluPasswordController.text.trim();
    if (email.isEmpty || password.isEmpty) {
      setState(() => _lluStatus = 'Enter email and password');
      return;
    }

    _lluService?.dispose();
    _lluService = LibreLinkUpService();

    // Listen to log updates
    _lluService!.logStream.listen((entry) {
      if (!mounted) return;
      setState(() {
        _lluLog = _lluService!.logHistory.join('\n');
      });
    });

    setState(() => _lluStatus = 'Logging in...');

    final ok = await _lluService!.login(email, password);
    if (!mounted) return;

    if (!ok) {
      setState(() {
        _lluStatus = 'Login failed: ${_lluService!.lastError}';
        _lluLog = _lluService!.logHistory.join('\n');
      });
      return;
    }

    // Save credentials
    final settings = getIt<UserSettingsService>();
    await settings.setLluEmail(email);
    await settings.setLluPassword(password);

    // Fetch connections
    setState(() => _lluStatus = 'Fetching connections...');
    final connected = await _lluService!.fetchConnections();
    if (!mounted) return;

    if (connected) {
      setState(() => _lluStatus = 'Connected ✅');
      // Start polling
      _lluService!.startPolling();
      // Update status on new readings
      _lluService!.glucoseStream.listen((reading) {
        if (!mounted) return;
        setState(() {
          _lluStatus =
              '${reading.value.toStringAsFixed(2)} mmol/L '
              '(${reading.timestamp.toIso8601String().substring(11, 19)})';
          _lluLog = _lluService!.logHistory.join('\n');
        });
      });
    } else {
      setState(() {
        _lluStatus = 'No connections: ${_lluService!.lastError}';
        _lluLog = _lluService!.logHistory.join('\n');
      });
    }
  }
```

<a id="symbol-adc6decf81e618de"></a>

## _DebugPageState._lluLogin.@setState:1

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Synchronně nastaví status prázdného vstupu.

**Vstupy a zachycený stav:** Bez parametrů; cílová synchronní closure pro State.setState.

**Výstup:** void; výsledkem je nový text _lluStatus.

**Průchod:** Synchronně nastaví status prázdného vstupu.

**Vedlejší účinky:** Přiřazení textu Enter email and password.

**Chyby a meze:** Callback nemá catch ani vlastní mounted guard; volá jej synchronní začátek login metody.

**Čas, souběh a životnost:** Nevytváří await ani odloženou úlohu.

**Skutečné volání:** _lluLogin při prázdném oříznutém vstupu.

**Příklad DLLU16-04 — NOT_EXECUTED:** Bílými znaky tvořené heslo se ořízne na prázdno a zobrazí se výzva.

Doslovný vlastní výřez, řádky 536–536:

```dart
      setState(() => _lluStatus = 'Enter email and password');
```

<a id="symbol-22656bf0e53bf936"></a>

## _DebugPageState._lluLogin.@listen:1

```dart
void Function(String entry)
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Každá log událost kontroluje mounted; samotné entry nepoužívá a čte historii nynějšího pole _lluService.

**Vstupy a zachycený stav:** Parametr entry typu `String` z `Stream<String>`; obsah entry se přímo nepoužije.

**Výstup:** Synchronní callback vrací void; nevytváří návratovou hodnotu ani Future. Při !mounted se okamžitě vrátí.

**Průchod:** Každá log událost kontroluje mounted; samotné entry nepoužívá a čte historii nynějšího pole _lluService. Subscription si stránka neukládá.

**Vedlejší účinky:** Vyvolá setState pro aktualizaci _lluLog z celé aktuální historie.

**Chyby a meze:** Nemá onError/onDone ani uložený StreamSubscription; assertion _lluService! je nad polem, nikoli zachyceným původním objektem.

**Čas, souběh a životnost:** Událost je asynchronní vůči login toku; při nahrazení služby není v callbacku kontrola identity/generace.

**Skutečné volání:** logStream.listen nově vytvořené LibreLinkUpService v _lluLogin.

**Příklad DLLU16-05 — NOT_EXECUTED:** Po odpojení widgetu se událost ignoruje; při nahrazení služby callback nezachycuje původní instanci.

Doslovný vlastní výřez, řádky 544–549:

```dart
    _lluService!.logStream.listen((entry) {
      if (!mounted) return;
      setState(() {
        _lluLog = _lluService!.logHistory.join('\n');
      });
    });
```

<a id="symbol-293073b7b114ccdc"></a>

## _DebugPageState._lluLogin.@listen:1.@setState:1

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Při vyvolání setState přepíše _lluLog spojením celé aktuální historie LF.

**Vstupy a zachycený stav:** Bez parametrů; uzavírá stav stránky a čte aktuální _lluService!.logHistory.

**Výstup:** void; uložený String vzniká join s LF oddělovačem.

**Průchod:** Při vyvolání setState přepíše _lluLog spojením celé aktuální historie LF.

**Vedlejší účinky:** Přepíše _lluLog, neappenduje samostatné entry.

**Chyby a meze:** Neprovádí společný maskovací filtr ani catch.

**Čas, souběh a životnost:** Synchronní tělo setState uvnitř mounted chráněného log listeneru.

**Skutečné volání:** Tento synchronní callback přímo vyvolává tělo _lluLogin.@listen:1.

**Příklad DLLU16-06 — NOT_EXECUTED:** Dvě položky historie se zobrazí na dvou řádcích; nejde o společný redakční filtr.

Doslovný vlastní výřez, řádky 546–548:

```dart
      setState(() {
        _lluLog = _lluService!.logHistory.join('\n');
      });
```

<a id="symbol-ad3722febc7874b3"></a>

## _DebugPageState._lluLogin.@setState:2

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Před await login nastaví Logging in.

**Vstupy a zachycený stav:** Bez parametrů; uzavírá _lluStatus.

**Výstup:** Synchronní callback vrací void; nevytváří návratovou hodnotu ani Future.

**Průchod:** Před await login nastaví Logging in.

**Vedlejší účinky:** Nastaví Logging in... před čekáním na login.

**Chyby a meze:** Není zde vlastní catch ani kontrola výsledku; výsledek login ještě neexistuje.

**Čas, souběh a životnost:** Synchronní setState není zámek; nevypíná sám tlačítko zvláštním busy příznakem.

**Skutečné volání:** _lluLogin po registraci log listeneru.

**Příklad DLLU16-07 — NOT_EXECUTED:** Status se změní před dokončením přihlášení; není z něj busy zámek.

Doslovný vlastní výřez, řádky 551–551:

```dart
    setState(() => _lluStatus = 'Logging in...');
```

<a id="symbol-3ae534eafaa55747"></a>

## _DebugPageState._lluLogin.@setState:3

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Po false login zapíše lastError a celou historii nynější služby.

**Vstupy a zachycený stav:** Bez parametrů; čte nullable lastError a historii nynější služby.

**Výstup:** void; text Login failed s interpolací lastError.

**Průchod:** Po false login zapíše lastError a celou historii nynější služby.

**Vedlejší účinky:** Přepíše status a celý log.

**Chyby a meze:** Null lastError se interpoluje jako text; tato větev zpracovává false, nikoli výjimku.

**Čas, souběh a životnost:** Po await login jej chrání předchozí mounted kontrola, nikoli identita instance.

**Skutečné volání:** _lluLogin při ok == false.

**Příklad DLLU16-08 — NOT_EXECUTED:** False bez lastError může interpolovat null; následné ukládání údajů se neprovede.

Doslovný vlastní výřez, řádky 557–560:

```dart
      setState(() {
        _lluStatus = 'Login failed: ${_lluService!.lastError}';
        _lluLog = _lluService!.logHistory.join('\n');
      });
```

<a id="symbol-a659cf461dfd9e14"></a>

## _DebugPageState._lluLogin.@setState:4

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Po obou zápisech údajů přepne status na Fetching connections.

**Vstupy a zachycený stav:** Bez parametrů; pracuje s _lluStatus po uložení emailu a hesla.

**Výstup:** Synchronní callback vrací void; nevytváří návratovou hodnotu ani Future.

**Průchod:** Po obou zápisech údajů přepne status na Fetching connections.

**Vedlejší účinky:** Nastaví Fetching connections... bez dalšího uložení.

**Chyby a meze:** Nemá vlastní mounted kontrolu po dvou storage await.

**Čas, souběh a životnost:** Status update může být po ukončení životnosti stránky; chybí guard v tomto místě.

**Skutečné volání:** _lluLogin před await fetchConnections.

**Příklad DLLU16-09 — NOT_EXECUTED:** Odchod ze stránky během zápisu nemá v tomto místě novou mounted bránu.

Doslovný vlastní výřez, řádky 570–570:

```dart
    setState(() => _lluStatus = 'Fetching connections...');
```

<a id="symbol-01f574559dc2a817"></a>

## _DebugPageState._lluLogin.@setState:5

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Při true fetchConnections nastaví Connected před zahájením pollingu.

**Vstupy a zachycený stav:** Bez parametrů; uzavírá _lluStatus.

**Výstup:** Synchronní callback vrací void; nevytváří návratovou hodnotu ani Future.

**Průchod:** Při true fetchConnections nastaví Connected před zahájením pollingu.

**Vedlejší účinky:** Nastaví Connected před startPolling a před registrací glucose listeneru.

**Chyby a meze:** True fetch zde není důkaz doručeného nového měření ani klinické použitelnosti dat.

**Čas, souběh a životnost:** Před callbackem je mounted kontrola po fetch.

**Skutečné volání:** _lluLogin při connected == true.

**Příklad DLLU16-10 — NOT_EXECUTED:** Connected text není samostatný důkaz již přijaté hodnoty glukózy.

Doslovný vlastní výřez, řádky 575–575:

```dart
      setState(() => _lluStatus = 'Connected ✅');
```

<a id="symbol-f7efb1b01d03d765"></a>

## _DebugPageState._lluLogin.@listen:2

```dart
void Function(GlucoseReading reading)
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Po události měření zkontroluje mounted a provede vlastní synchronní setState; subscription se neukládá.

**Vstupy a zachycený stav:** Parametr reading je GlucoseReading; dále se používá value a timestamp.

**Výstup:** void, nebo okamžitý návrat při !mounted.

**Průchod:** Po události měření zkontroluje mounted a provede vlastní synchronní setState; subscription se neukládá.

**Vedlejší účinky:** Vyvolá setState pro status a log. Sám neukládá měření do DB a neprovádí alarm.

**Chyby a meze:** Nemá onError/onDone ani vlastní try/catch pro formátování.

**Čas, souběh a životnost:** Subscription se neukládá do pole a callback neověřuje identitu služby/účtu; mounted chrání existenci widgetu.

**Skutečné volání:** glucoseStream.listen po startPolling v úspěšné login větvi.

**Příklad DLLU16-11 — NOT_EXECUTED:** Po dispose se přijatá událost ignoruje; callback sám měření neukládá do DB ani nevaliduje.

Doslovný vlastní výřez, řádky 579–587:

```dart
      _lluService!.glucoseStream.listen((reading) {
        if (!mounted) return;
        setState(() {
          _lluStatus =
              '${reading.value.toStringAsFixed(2)} mmol/L '
              '(${reading.timestamp.toIso8601String().substring(11, 19)})';
          _lluLog = _lluService!.logHistory.join('\n');
        });
      });
```

<a id="symbol-7f2583b7ced33760"></a>

## _DebugPageState._lluLogin.@listen:2.@setState:1

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Formátuje value na dvě desetinná místa s mmol/L a timestamp přímo ISO podřetězcem 11–19, bez toLocal či vlastního freshness filtru; obnoví historii.

**Vstupy a zachycený stav:** Bez parametrů; zachycuje reading typu GlucoseReading z vnějšího callbacku.

**Výstup:** void; _lluStatus dostane String s hodnotou a časem, _lluLog celou historii.

**Průchod:** Formátuje value na dvě desetinná místa s mmol/L a timestamp přímo ISO podřetězcem 11–19, bez toLocal či vlastního freshness filtru; obnoví historii.

**Vedlejší účinky:** Formát value.toStringAsFixed(2), doslovná jednotka mmol/L, ISO timestamp.substring(11,19), join logu.

**Chyby a meze:** Bez toLocal, vlastní kontroly stáří či filtrovaní neplatných hodnot. Ostatní validace ve službě se touto kartou nepřejímají.

**Čas, souběh a životnost:** Synchronní setState v mounted chráněném glucose listeneru.

**Skutečné volání:** Tento synchronní callback přímo vyvolává tělo _lluLogin.@listen:2.

**Příklad DLLU16-12 — NOT_EXECUTED:** UTC timestamp se zde nepřevádí na místní čas; jde o výřez jeho ISO reprezentace.

Doslovný vlastní výřez, řádky 581–586:

```dart
        setState(() {
          _lluStatus =
              '${reading.value.toStringAsFixed(2)} mmol/L '
              '(${reading.timestamp.toIso8601String().substring(11, 19)})';
          _lluLog = _lluService!.logHistory.join('\n');
        });
```

<a id="symbol-4077f59c9dfce13a"></a>

## _DebugPageState._lluLogin.@setState:6

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Po false fetchConnections zobrazí No connections s lastError a historií; samo nevolá logout.

**Vstupy a zachycený stav:** Bez parametrů; čte lastError a historii nynější služby.

**Výstup:** Synchronní callback vrací void; nevytváří návratovou hodnotu ani Future.

**Průchod:** Po false fetchConnections zobrazí No connections s lastError a historií; samo nevolá logout.

**Vedlejší účinky:** Nastaví No connections a log, bez logout/clear.

**Chyby a meze:** False fetch a výjimka jsou různé výsledky; výjimka se zde neobslouží.

**Čas, souběh a životnost:** Větev je po mounted kontrole fetch; nepřepisuje login token ani vlastní busy stav.

**Skutečné volání:** _lluLogin při connected == false.

**Příklad DLLU16-13 — NOT_EXECUTED:** Po úspěšném login a neúspěšném fetch může isLoggedIn stále řídit UI jako přihlášené.

Doslovný vlastní výřez, řádky 589–592:

```dart
      setState(() {
        _lluStatus = 'No connections: ${_lluService!.lastError}';
        _lluLog = _lluService!.logHistory.join('\n');
      });
```

<a id="symbol-db0c3026c8482ac6"></a>

## _DebugPageState._lluLogout

```dart
Future<void> _lluLogout()
```

Signatura odpovídá vlastní deklaraci; návratový `Future` neznamená, že na něj UI či lifecycle čeká.

**Účel:** Synchronně volá službový logout, poté await smaže obě uložené LLU položky a jen při mounted aktualizuje stav; nemaže textové kontrolery a službu nenuluje.

**Vstupy a zachycený stav:** Bez parametrů; nullable _lluService a DI UserSettingsService.

**Výstup:** `Future<void>`; po clearLluCredentials může aktualizovat UI.

**Průchod:** Synchronně volá službový logout, poté await smaže obě uložené LLU položky a jen při mounted aktualizuje stav; nemaže textové kontrolery a službu nenuluje.

**Vedlejší účinky:** Volá službový logout, potom postupně smaže dvě secure-storage položky. TextField hodnoty ani pole služby se nenulují.

**Chyby a meze:** Chyby logout/DI/storage nejsou místně zachyceny; při chybě není dokončený UI update.

**Čas, souběh a životnost:** Po await clear je mounted kontrola. Nevytváří generační snapshot celé stránky a může běžet proti rozpracovanému login toku.

**Skutečné volání:** UI onPressed na řádku1890, renderovaný jen při isLoggedIn == true; metoda sama nepřidává další gate.

**Příklad DLLU16-14 — NOT_EXECUTED:** Email a heslo mohou zůstat v polích po úspěšném odhlášení; chyba storage přeruší status update.

Doslovný vlastní výřez, řádky 596–606:

```dart
  Future<void> _lluLogout() async {
    _lluService?.logout();
    final settings = getIt<UserSettingsService>();
    await settings.clearLluCredentials();
    if (mounted) {
      setState(() {
        _lluStatus = 'Logged out';
        _lluLog = _lluService?.logHistory.join('\n') ?? '';
      });
    }
  }
```

<a id="symbol-a0dfdfa5f8571f1c"></a>

## _DebugPageState._lluLogout.@setState:1

```dart
void Function()
```

Toto je cílový typ synchronního callbacku; doslovná closure je níže.

**Účel:** Nastaví Logged out a historii služby; null služba dává prázdný log.

**Vstupy a zachycený stav:** Bez parametrů; nullable služba pro historii.

**Výstup:** Synchronní callback vrací void; nevytváří návratovou hodnotu ani Future.

**Průchod:** Nastaví Logged out a historii služby; null služba dává prázdný log.

**Vedlejší účinky:** Nastaví Logged out a join historie, nebo prázdný String při null službě.

**Chyby a meze:** Nevolá dispose služby ani nečistí kontrolery.

**Čas, souběh a životnost:** Synchronní callback chráněný mounted testem nadřazené logout metody.

**Skutečné volání:** _lluLogout po úspěšném clearLluCredentials.

**Příklad DLLU16-15 — NOT_EXECUTED:** Při null službě nastaví status odhlášeno a prázdný log, nikoli vymazání vstupů.

Doslovný vlastní výřez, řádky 601–604:

```dart
      setState(() {
        _lluStatus = 'Logged out';
        _lluLog = _lluService?.logHistory.join('\n') ?? '';
      });
```

<a id="symbol-fc69da44da077426"></a>

## _DebugPageState._lluLoadSavedCredentials

```dart
Future<void> _lluLoadSavedCredentials()
```

Signatura odpovídá vlastní deklaraci; návratový `Future` neznamená, že na něj UI či lifecycle čeká.

**Účel:** Sekvenčně čte email a heslo a po obou await vyplní každý controller jen při nenull hodnotě a aktuálně prázdném textu.

**Vstupy a zachycený stav:** Bez parametrů. Sekvenčně načítá nullable String email a password přes UserSettingsService.

**Výstup:** `Future<void>`; případným výstupem jsou texty kontrolerů.

**Průchod:** Sekvenčně čte email a heslo a po obou await vyplní každý controller jen při nenull hodnotě a aktuálně prázdném textu. Bez mounted, catch, automatického login nebo generace.

**Vedlejší účinky:** Přiřadí nenull uložené texty jen tehdy, když je příslušný controller v době kontroly prázdný.

**Chyby a meze:** Nemá catch ani mounted guard; null znamená nepřiřadit, prázdný nenull String je přípustný.

**Čas, souběh a životnost:** Kontrola prázdnosti je po obou čteních, nikoli snapshot při spuštění. Zápis do controlleru po dispose není místně blokován.

**Skutečné volání:** initState bez await; nikdy zde nevolá login ani startPolling.

**Příklad DLLU16-16 — NOT_EXECUTED:** Pokud uživatel mezitím vyplní email, nenahradí se; prázdný řetězec ze storage se může přiřadit. Odchod během čtení není místně ošetřen.

Doslovný vlastní výřez, řádky 608–618:

```dart
  Future<void> _lluLoadSavedCredentials() async {
    final settings = getIt<UserSettingsService>();
    final email = await settings.getLluEmail();
    final password = await settings.getLluPassword();
    if (email != null && _lluEmailController.text.isEmpty) {
      _lluEmailController.text = email;
    }
    if (password != null && _lluPasswordController.text.isEmpty) {
      _lluPasswordController.text = password;
    }
  }
```
