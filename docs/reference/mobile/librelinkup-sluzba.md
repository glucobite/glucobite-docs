# LibreLinkUp: úplná telefonní služba a sdílené foreground alarmové helpery

[Technické souvislosti](../../technika/librelinkup-sluzba.md) vysvětlují celý tok. Následuje úplná reference vlastních definic služby včetně pomocných modelů, výběru člověka a sdíleného alarmového adaptéru. Je ověřena čtením aktuálního kódu a nezávislým přezkumem; žádný skutečný login, request, aplikace, úložiště ani databáze se tím nevykonaly.

U každé definice je uvedena čistá deklarace, účel, vstupy, výstup, postup, účinky, chyby, skutečné vazby a časové souvislosti. Podrobné zdrojové identifikátory se vedou v jednotné evidenci dokumentace.

<a id="symbol-dba32f079860fb66"></a>
## maskLluEmail

`SYMBOL-dba32f079860fb66` · `function` · inventurní zdrojové řádky 26–51 · skutečná deklarace ř. 33

```dart
String maskLluEmail(String email)
```

**Účel:** Připraví omezeně zakrytý text e-mailu pro řádek login pokusu.

**Vstupy:** String email, včetně prázdného nebo neplatného formátu.

**Výstup:** Prázdný po trim → (prázdný e-mail); bez @ → ***; jinak maskovaná lokální a doménová část.

**Postup:** Použije první @, před ním nechá první dva znaky jen při délce alespoň 4. Z domény ponechá první znak a případně suffix od poslední tečky; prázdná doména je ***.

**Účinky:** Pouze nový řetězec; sama nic neloguje.

**Chyby a meze:** Není validátor ani univerzální anonymizace všech logů. Doménový suffix zůstává a znaky jsou indexovány podle Dart String, nikoli grapheme. Nevolá rizikový replaceRange s neověřeným @.

**Skutečné vazby:** prihlasit před prvním HTTP try a sensor_libre_page.dart:591 při sestavení popisku připojeného účtu.

**Čas a souběh:** Synchronní funkce bez hodin, účtu, cache nebo uložení.

<a id="symbol-75b75f0d7cba61cd"></a>
## LibreLinkUpService

`SYMBOL-75b75f0d7cba61cd` · `class` · inventurní zdrojové řádky 53–1638 · skutečná deklarace ř. 68

```dart
class LibreLinkUpService
```

**Účel:** Řídí telefonní LLU cloud cestu: přihlášení, výběr člověka, aktuální body, historii, lokální zápis a předání kandidáta alarmům; odděleně provisionuje serverovou zálohu.

**Vstupy:** Volitelný Dio, GlucoseReadingDao, AccountScope; injektované provider/cleaner, serverDio a alarmSink.

**Výstup:** Stavy a dva broadcast streamy, connect výsledky, čtecí metody a polling lifecycle.

**Postup:** Má oddělený token/patient stav, instanční epochu explicitní relace a účetní generaci dodanou některými operacemi. Poller60s ukládá pending body a používá sdílenou arbitráž/alarmový trend.

**Účinky:** Při vykonání může volat Abbott a server, číst/zapisovat prefs, volat cleaner/DAO a alarmSink; autor dokumentace nic z toho nespouští.

**Chyby a meze:** Není zde fallback přepínač podmíněný nedostupností BLE ani garantovaná cloud latence. Stavy nonnull nejsou validita přihlášení. Kontroly mají konkrétní místa, ne plošnou cancellation/transakci.

**Skutečné vazby:** injection singleton; Settings/Wizard connect; Dashboard stream/historie; SyncService gap fill; Libre detail; AuthRepository stop/clear. ForegroundCgmAlarm z této knihovny sdílí i Dexcom.

**Čas a souběh:** Timer 60 s bez single-flight; auto login 10min, missing recheck 5min, stale historie přes 15min. Wall-clock a fallbacktimezone skutečného zařízení, žádný nový časový serverový kontrakt.

<a id="symbol-a3db9fac61c4d6da"></a>
## LibreLinkUpService.new

`SYMBOL-a3db9fac61c4d6da` · `constructor` · inventurní zdrojové řádky 68–80 · skutečná deklarace ř. 69

```dart
LibreLinkUpService({
    Dio? dio,
    GlucoseReadingDao? glucoseDao,
    AccountScope? accountScope,
  })  : _dio = dio ??
            Dio(BaseOptions(
              baseUrl: _baseUrlEu,
              connectTimeout: const Duration(seconds: 15),
              receiveTimeout: const Duration(seconds: 15),
              headers: _defaultHeaders,
            ),),
        _glucoseDao = glucoseDao,
        _accountScope = accountScope
```

**Účel:** Sestaví instanci a případně vlastní přednastavený Abbott Dio.

**Vstupy:** Optional dio, glucoseDao, accountScope.

**Výstup:** Nová služba s prázdným přihlašovacím stavem, timeremnull a broadcast controllery.

**Postup:** Při chybějícím dio vytvoří BaseOptions EU host, 15s connect/receive timeout a pevné _defaultHeaders s verzí 4.16.0. Předaný Dio přijme jako celek bez přidávání těchto defaultů.

**Účinky:** Jen konstrukce objektů; žádný login nebo polling se tu nezahájí.

**Chyby a meze:** DAO je optional, takže služba může publikovat body bez lokální DB. Konfigurace verze/User-Agent popisuje kód, ne ověřené dnešní požadavky Abbottu.

**Skutečné vazby:** injection předává skutečný GlucoseReadingDao, provider/cleaner/serverDio nastaví až potom. DebugPage vytváří samostatnou instanci bez tohoto DAO.

**Čas a souběh:** Každá instance má vlastní timer, epochu, cooldowny a controllery.15s jsou dvě timeout hodnoty, ne maximální doba celého connect toku.

<a id="symbol-462c93fc2d4266df"></a>
## LibreLinkUpService._refreshCanonicalTz

`SYMBOL-462c93fc2d4266df` · `method` · inventurní zdrojové řádky 185–196 · skutečná deklarace ř. 188

```dart
Future<void> _refreshCanonicalTz()
```

**Účel:** Obnoví jméno kanonické IANA zóny používané při interpretaci naivních Abbott časů.

**Vstupy:** Bez argumentů; PrefKeys.cgmLibreTimezone ve SharedPreferences.

**Výstup:** Future\<void>, aktualizované _canonicalTz.

**Postup:** Získá prefs; neprázdný String uloží, jinak nastaví null. Při zachycené chybě ponechá předchozí hodnotu.

**Účinky:** Read preference a změna paměťového pole.

**Chyby a meze:** Na rozdíl od obecného komentáře není chyba vždy přechod na null. Jméno zde nevaliduje; neznámou zónu řeší sdílený parser fallbackem. Nemá účetní/epoch kontrolu po await.

**Skutečné vazby:** fetchCurrentGlucose, fetchAndSaveHistory, _pollAndSave; poll cestou může dojít ke dvěma refreshům před jedním fetch.

**Čas a souběh:** Hodnota je mezi cykly zachovaná, i při logout ji tento modul nemaže. Nečte ani nemění skutečné systémové pásmo.

<a id="symbol-bc0cf039dc022cdd"></a>
## LibreLinkUpService.glucoseStream

`SYMBOL-bc0cf039dc022cdd` · `getter` · inventurní zdrojové řádky 201–202 · skutečná deklarace ř. 202

```dart
Stream<GlucoseReading> get glucoseStream
```

**Účel:** Zpřístupní broadcast události úspěšně parsovaného aktuálního LLU bodu.

**Vstupy:** Bez argumentů; _glucoseController.

**Výstup:** Stream\<GlucoseReading>.

**Postup:** Vrátí controller.stream; nepublikuje při přihlášení subscriberu lastReading.

**Účinky:** Samotný getter bez IO či nového čtení.

**Chyby a meze:** Událost není důkaz DB insertu nebo server ACK:_parseGlucoseMeasurement ji emituje před poll write-guardem. Bez posluchače není zajištěn pozdější replay.

**Skutečné vazby:** DashboardBloc.listen přidává DashboardCgmUpdated; DebugPage odebírá vlastní instanci. Body přidává parser aktuálního measurement v connections/current/history.

**Čas a souběh:** Broadcast životnost do dispose; stopPolling stream nezavírá a sám neblokuje pozdní publikaci rozběhnutého fetch.

<a id="symbol-1af468468b73540c"></a>
## LibreLinkUpService.logStream

`SYMBOL-1af468468b73540c` · `getter` · inventurní zdrojové řádky 204–205 · skutečná deklarace ř. 205

```dart
Stream<String> get logStream
```

**Účel:** Zpřístupní broadcast nové diagnostické řádky služby.

**Vstupy:** Bez argumentů; _logController.

**Výstup:** Stream\<String>.

**Postup:** Vrací controller.stream bez přehrání logHistory.

**Účinky:** Pouze přístup ke streamu.

**Chyby a meze:** Není to filtrovaný nebo anonymizovaný auditní export. Texty vytváří _log ze svých callerů a mohou obsahovat jména, ID a response body; žádné skutečné logy tento přezkum nečetl.

**Skutečné vazby:** DebugPage odebírá diagnostiku; _log přidává nové řádky.

**Čas a souběh:** Stream se zavře v dispose, logout ani stopPolling jej nezavřou.

<a id="symbol-051d771df43709ff"></a>
## LibreLinkUpService.isLoggedIn

`SYMBOL-051d771df43709ff` · `getter` · inventurní zdrojové řádky 245–246 · skutečná deklarace ř. 246

```dart
bool get isLoggedIn
```

**Účel:** Vyjádří, pokud je v paměti nenull LLU token.

**Vstupy:** _authToken:String?.

**Výstup:** bool _authToken!=null.

**Postup:** Žádný požadavek, expirační čas nebo token validace.

**Účinky:** Čistý getter.

**Chyby a meze:** Prázdný String dává true, protože login odmítá jen null. Není to GlucoBite session ani potvrzená autorizace dalšího requestu.

**Skutečné vazby:** fetchConnections/current/history, poller, connect callery, Dashboard/Sync/Libre status a supplies detekce napojení.

**Čas a souběh:** Momentální paměťový stav; 401 current fetch ho nuluje, ale bez testu serveru.

<a id="symbol-915f3c255231b40b"></a>
## LibreLinkUpService.isConnected

`SYMBOL-915f3c255231b40b` · `getter` · inventurní zdrojové řádky 248–249 · skutečná deklarace ř. 249

```dart
bool get isConnected
```

**Účel:** Vyjádří nenull místní patient ID pro grafový endpoint.

**Vstupy:** _patientId:String?.

**Výstup:** bool _patientId!=null.

**Postup:** Nečte patientStatus, confirmationNeeded, token ani senzorový bod.

**Účinky:** Čistý getter.

**Chyby a meze:** Prázdné ID dává true. Některé chybové branches noConnections/notFound staré _patientId nemažou, proto nejde o univerzální potvrzení aktuálního výběru.

**Skutečné vazby:** fetchCurrentGlucose/history, poller/auto login, Dashboard a SyncService gate; connect ok má ještě vlastní výsledek.

**Čas a souběh:** Bez freshness nebo TTL; hodnota se mění v fetchConnections a logout.

<a id="symbol-42556919edc46b69"></a>
## LibreLinkUpService.isPolling

`SYMBOL-42556919edc46b69` · `getter` · inventurní zdrojové řádky 251–252 · skutečná deklarace ř. 252

```dart
bool get isPolling
```

**Účel:** Zpřístupní existenci periodického timeru LLU instance.

**Vstupy:** _pollTimer:Timer?.

**Výstup:** bool _pollTimer!=null.

**Postup:** Nečte _pollingActive a nepočítá rozběhnuté Future.

**Účinky:** Čistý getter.

**Chyby a meze:** False může být i při aktivním debugPollOnce nebo doběhu starého fetch; true není důkaz nových dat či DB zápisu.

**Skutečné vazby:** Libre detail zobrazuje Aktivní/Zastaveno podle lokalizovaných sensorPolling textů; debug status.

**Čas a souběh:** Timer se ruší stopPolling; žádný vlastní reálný lifecycle foreground detector.

<a id="symbol-3222626c74c0892f"></a>
## LibreLinkUpService._log

`SYMBOL-3222626c74c0892f` · `method` · inventurní zdrojové řádky 254–260 · skutečná deklarace ř. 254

```dart
void _log(String msg)
```

**Účel:** Přidá diagnostickou zprávu do historie, streamu i debugPrint.

**Vstupy:** String msg bez automatické sanitace.

**Výstup:** void; entry ve tvaru [HH:mm:ss] LLU: msg.

**Postup:** Z DateTime.now ISO vyřízne hodinu, minutu, sekundu; sestaví entry, append logHistory, controller.add a debugPrint.

**Účinky:** Roste veřejný logHistory seznam bez zdejšího stropu nebo čištění; vysílá stream a debug výstup.

**Chyby a meze:** Nezakrývá obsah obecně. Po zavření controlleru může add vyhodit; historie už přitom může mít řádek přidaný. Není garantované never-throws API.

**Skutečné vazby:** Většina auth/fetch/cleanup/poll metod; maskLluEmail se používá jen na konkrétní login pokus, ne na všechna pole.

**Čas a souběh:** Používá místní wall-clock bez offsetu v entry; pořadí přidání je pořadí volání, nikoli serverový audit timestamp.

<a id="symbol-20dc415d52dd6246"></a>
## LibreLinkUpService.login

`SYMBOL-20dc415d52dd6246` · `method` · inventurní zdrojové řádky 264–280 · skutečná deklarace ř. 278

```dart
Future<bool> login(String email, String password, {int? generace})
```

**Účel:** Poskytne kompatibilní bool wrapper tri-state přihlášení.

**Vstupy:** email, password; optional generace:int?.

**Výstup:** Future\<bool>; true pouze při VysledekPrihlaseniCgm.ok, zahozeno i selhalo →false.

**Postup:** Awaituje prihlasit se stejnými údaji/generací a porovná enum. Nezačíná novou epochu.

**Účinky:** Přenechá všechny auth/IO efekty prihlasit; nevolá výběr člověka ani timer.

**Chyby a meze:** False nerozlišuje špatné údaje, síť nebo předběhnutou relaci. Wrapper sám nezajišťuje rollback nebo catch výjimky mimo podřízené catches.

**Skutečné vazby:** injection startup úmyslně bez generace; DebugPage ruční login. Explicitní connect používá přímo tri-state prihlasit přes _pripojit.

**Čas a souběh:** Epocha se uvnitř zachytí jako současná; dobrovolná generace je odlišná ochrana konkrétního calleru.

<a id="symbol-651fafe0e78f4e5a"></a>
## LibreLinkUpService.prihlasit

`SYMBOL-651fafe0e78f4e5a` · `method` · inventurní zdrojové řádky 282–453 · skutečná deklarace ř. 297

```dart
Future<VysledekPrihlaseniCgm> prihlasit(
    String email,
    String password, {
    int? generace,
    int? epocha,
    void Function()? priVypadkuSite,
  })
```

**Účel:** Provede Abbott login, případné regionální přesměrování a nastaví telefonní token/hlavičky i background zrcadla s konkrétními guardy.

**Vstupy:** email/password; optional účetní generace, již zachycená epocha a callback priVypadkuSite.

**Výstup:** Future<ok|selhalo|zahozeno>. Ok znamená přijatý nenull token a dokončený tok, i při spolknuté mirror chybě; neznamená výběr člověka.

**Postup:** Zachytí epochu a plati; loguje maskovaný pokus a header názvy. POST /llu/auth/login s JSON. Po odpovědi kontroluje epochu a optional generaci. Redirect+region přepíše baseURL a rekurzivně opakuje stejnou epochu. Ticket tokennonnull uloží, login-id=email, nenulový userID SHA256 UTF8 do account-id. Poté získá prefs a s dalšími konkrétními kontrolami zapisuje token/account-id/region z lokálních kopií.

**Účinky:** Síť, mutace tokenu/hlaviček/baseURL, lastError a mirror preferences. Zápisy nejsou transakce a bool výsledky se ignorují.

**Chyby a meze:** Bez hop limitu redirectu, bez kontroly prázdného tokenu či expiračních údajů. Chybějící userId nemaže starý _accountId. State může být změněný před mirror await; neexistuje rollback. Poslední mirror await nemusí následovat další epoch check. Dio error po platné epoše nastaví lastError a jen connectionError/Timeout volá callback; jde o klasifikaci Dio, ne dokázané nezapočtení pokusu u dodavatele. Log/callback výjimka může uniknout lokálnímu catch.

**Skutečné vazby:** login wrapper, _pripojit s explicitní epochou/generací a _tryAutoRelogin s epochou; server credential POST je jiný request v jiné metodě.

**Čas a souběh:** Epocha explicitní relace je per instance, účetní generace per isolate a optional. StopPolling epochu nezvyšuje. Kontroly nejsou zrušení již odeslaného requestu nebo právě zapisované preference.

<a id="symbol-32cf62e669ced924"></a>
## LibreLinkUpService.prihlasit.plati

`SYMBOL-32cf62e669ced924` · `function` · inventurní zdrojové řádky 305–305 · skutečná deklarace ř. 305

```dart
bool plati()
```

**Účel:** Ověří, že se během tohoto login pokusu nezměnila explicitní relace služby.

**Vstupy:** Uzavřená hodnota zachycena =argument epocha nebo aktuální _epocha.hodnota.

**Výstup:** bool _epocha.plati(zachycena).

**Postup:** Přímo porovná uložené číslo s aktuální instanční epochou.

**Účinky:** Pouze paměťové čtení.

**Chyby a meze:** Nekontroluje account generation, _pollingActive, platnost tokenu nebo dokončení zápisů.

**Skutečné vazby:** Lokální brány prihlasit před requestem, po odpovědi a mezi některými mirror zápisy.

**Čas a souběh:** Synchronní snapshot porovnání; nemění epochu a neruší čekající Future.

<a id="symbol-78f97c50dc92262e"></a>
## LibreLinkUpService._prihlaseniZahozeno

`SYMBOL-78f97c50dc92262e` · `method` · inventurní zdrojové řádky 455–460 · skutečná deklarace ř. 456

```dart
VysledekPrihlaseniCgm _prihlaseniZahozeno()
```

**Účel:** Vrátí zvláštní výsledek předběhnutého loginu bez další změny auth polí.

**Vstupy:** Bez argumentů; zjištěnou neplatnost epochy vyhodnotil caller.

**Výstup:** VysledekPrihlaseniCgm.zahozeno.

**Postup:** Zapíše jeden vysvětlující log a vrátí enum; nenuluje token, lastError nebo hlavičky.

**Účinky:** LogHistory/logStream/debugPrint se mění i u zahozeného pokusu.

**Chyby a meze:** Neodvolává dřívější request ani předchozí zápisy v témže pokusu. Pojem bez stavu se týká auth polí, nikoli skutečně nulových vedlejších účinků.

**Skutečné vazby:** prihlasit v konkrétních neplatných epoch větvích; auto relogin takový výsledek rozpozná pro cooldown.

**Čas a souběh:** Synchronní vrácení stavu po již nastalém předběhnutí; log může při disposed controlleru vyhodit.

<a id="symbol-3bc556882b10d690"></a>
## LibreLinkUpService.fetchConnections

`SYMBOL-3bc556882b10d690` · `method` · inventurní zdrojové řádky 464–670 · skutečná deklarace ř. 487

```dart
Future<bool> fetchConnections({
    String? patientId,
    bool useStoredChoice = true,
    int? generace,
  })
```

**Účel:** Načte sledované lidi, vybere přípustného a aktualizuje telefonní metadata i background patient zrcadlo.

**Vstupy:** Optional patientId, useStoredChoice defaulttrue, generace; potřebuje nenull token.

**Výstup:** Future\<bool>; true po vybrané connection větvi, false při chybě/nevybrání/předběhnutí. patientOptions/status nesou detail.

**Postup:** GET /llu/connections; po odpovědi epoch/generation brány. Filtruje jen Map<String, dynamic>, patientOptions jen s neprázdným ID. Po best-effort prefs čtení vezme případnou paměťovou nebo uloženou volbu a pickLluConnection. SelectionRequired/missing nulují _patientId; notFound/noConnections jej nenulují. Texty lastError pro nutný výběr, nenalezeného a chybějícího člověka bere v APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) z lokalizace `l10nBezKontextu` (klíče `lluSelectionRequiredError`, `lluPatientNotFoundError`, `lluPatientMissingError`); česká hláška výběru odkazuje na Menu → Senzor → Libre. V APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou texty pevně české a hláška výběru odkazuje na Senzory → Libre. Při ok uloží vybranýID, zrcadlí ho, odstraní missingflag, potvrdí explicitní či jedinou volbu, určí confirmationNeeded. Přečte sensor metadata a případné currentmeasurement, pak lastError=null.

**Účinky:** Síť, logy, mutace seznamu/stavů/sensorInfo/ID, preference zápisy a případná publikace aktuálního bodu.

**Chyby a meze:** Konkrétní epoch brány nejsou rollback: patientOptions se může změnit před prefs await. Žádné zrušení requestu; mirror bool se ignorují, chyby se polykají. Při jediné chybné mapě může být true i s null/emptyID. Chybějící sensor map nemaže starý sensorInfo. Množství pro volbu/confirmation je počet connection map, včetně těch bez použitelnéhoID.

**Skutečné vazby:** _pripojit useStoredChoicefalse a generace; startup/auto login/poll missing recheck výchozí volba. Parser current se zde volá bez generation parametru po lokálních epoch branách.

**Čas a souběh:** Zachytí instanční epochu po login gate; generation je optional. Rozsah kontrol je před odpovědí zpracováním a mezi konkrétními mirror kroky; již spuštěné zápisy mohou doběhnout.

<a id="symbol-56781fc24a453c45"></a>
## LibreLinkUpService.fetchConnections.zahozeno

`SYMBOL-56781fc24a453c45` · `function` · inventurní zdrojové řádky 500–504 · skutečná deklarace ř. 500

```dart
bool zahozeno()
```

**Účel:** Rozpozná novější explicitní relaci během dotazu na seznam lidí.

**Vstupy:** Uzavřená epocha zachycená na začátku fetchConnections.

**Výstup:** false pokud epocha stále platí, jinak log a true.

**Postup:** Porovná _epocha.plati(epocha), při neshodě připraví vysvětlující řádek.

**Účinky:** Jen diagnostika při zahození; nenuluje auth nebo patient stav.

**Chyby a meze:** Neověřuje volitelnou generaci a neodvolává předchozí mutace či právě dokončený write. _log může při zavřeném controlleru vyhodit.

**Skutečné vazby:** Lokální guardy fetchConnections v odpovědi, prefs/mirror částech a error catches.

**Čas a souběh:** Synchronní porovnání jedné instance, bez timeru nebo clock.

<a id="symbol-dcecf9b52c006d8c"></a>
## LibreLinkUpService.fetchCurrentGlucose

`SYMBOL-dcecf9b52c006d8c` · `method` · inventurní zdrojové řádky 674–730 · skutečná deklarace ř. 680

```dart
Future<GlucoseReading?> fetchCurrentGlucose({int? generation})
```

**Účel:** Načte aktuální measurement z grafové odpovědi vybraného člověka.

**Vstupy:** Optional generation; vyžaduje isLoggedIn a isConnected.

**Výstup:** Future<GlucoseReading?>; nenull parser výsledek, jinak null.

**Postup:** Po gate obnoví canonicalTZ, pak GET /llu/connections/$_patientId/graph. Čte data.connection.glucoseMeasurement a předá parseru generation. Chybějící obálka/measurement dá null. Dio 401 nuluje token a nastaví Token expired, ostatní chyby lastError.

**Účinky:** HTTP, prefs čtení a případná změna lastReading/glucoseStream přes parser; chybové logy a token/lastError.

**Chyby a meze:** Nezachytí explicitní sessionepoch, pouze předá volitelnou účetní generation pro publikaci. Chybové 401 branches tuto generaci/epochu samy neověřují. Nenull výsledek neznamená DB insert nebo alarm; úspěšný parse sám nemaže dřívější lastError.

**Skutečné vazby:** Volá _pollAndSave se zachycenou generation, případně jednou znovu po úspěšném auto-reloginu.

**Čas a souběh:** Request endpoint sestaví po await timezone refresh z tehdejšího _patientId. Parser odmítá jakýkoli čas po vlastním DateTime.now, ale nemá spodní mez stáří.

<a id="symbol-70252f81b1eea998"></a>
## LibreLinkUpService._parseGlucoseMeasurement

`SYMBOL-70252f81b1eea998` · `method` · inventurní zdrojové řádky 732–783 · skutečná deklarace ř. 737

```dart
GlucoseReading? _parseGlucoseMeasurement(
    Map<String, dynamic> measurement, {
    int? generation,
  })
```

**Účel:** Spojí hodnotu a čas jedné API measurement do aktuálního modelu a streamu.

**Vstupy:** Map measurement a optional generation.

**Výstup:** GlucoseReading?; null při neplatné hodnotě/čase/generaci nebo zachycené chybě.

**Postup:** Deleguje jednotky/finite/meze společnému LibreLinkUpGlucoseParser. Čte int TrendArrow, String Timestamp, sdílený časový parser; null nebo budoucnost odmítne. Sestaví GlucoseReading, ověří optional generaci, přiřadí lastReading, add do streamu a log s jednotkami/šipkou.

**Účinky:** Paměťový lastReading, broadcast a log; žádný DB insert, HTTP ani alarm.

**Chyby a meze:** Starší bod se stále přijme: žádné maximum stáří. Neplatný payload nemaže starý lastReading. Closedstream/log může způsobit chybu i po přiřazení pole. TrendArrow slouží logu, není výpočet alarmového trendu. Kontrola účetní generace není kontrola explicitní LLU epochy.

**Skutečné vazby:** fetchConnections bez generation, fetchCurrentGlucose s optional generation a fetchAndSaveHistory s capturedgeneration.

**Čas a souběh:** Hodnota i timestamp pocházejí z téže measurement; žádný náhradní čas nyní. Budoucnost je strict timestamp>now, odlišná od 2min toleranceselectoru nebo 5min serverové větve.

<a id="symbol-26d6c330fb11160c"></a>
## LibreLinkUpService._parseAbbottTimestamp

`SYMBOL-26d6c330fb11160c` · `method` · inventurní zdrojové řádky 785–793 · skutečná deklarace ř. 792

```dart
DateTime? _parseAbbottTimestamp(String ts)
```

**Účel:** Deleguje Abbott timestamp na společný parser s aktuálně uloženou kanonickou zónou.

**Vstupy:** String ts a vlastní _canonicalTz.

**Výstup:** DateTime? z LibreAbbottTimestamp.parse.

**Postup:** Pouze parse(ts, zoneName:_canonicalTz); ISO s offsetem zachovává absolutní okamžik, naivní wall-clock řeší závislost.

**Účinky:** Samotná delegace bez IO; sdílený parser může inicializovat paměťovou timezone databázi/cache.

**Chyby a meze:** Není zde náhrada neparsovatelného času za now. Neznámá/prázdná zóna může ve sdíleném parseru přejít na zónu zařízení; hodnota _canonicalTz se při chybě refresh může zachovat.

**Skutečné vazby:** _parseGlucoseMeasurement a grafové položky fetchAndSaveHistory.

**Čas a souběh:** Předanou zónu neodvozuje z tokenu, ID nebo okamžitého profilu; caller ji načítá z preference.

<a id="symbol-0f3ee07ffb1f22c9"></a>
## LibreLinkUpService.fetchAndSaveHistory

`SYMBOL-0f3ee07ffb1f22c9` · `method` · inventurní zdrojové řádky 797–966 · skutečná deklarace ř. 809

```dart
Future<int> fetchAndSaveHistory()
```

**Účel:** Uloží dostupné body jedné LLU grafové odpovědi do místní pending fronty, odděleně od aktuálního streamu.

**Vstupy:** Bez argumentů; token, patient ID, DAO, AccountSession a zachycená generace.

**Výstup:** Future\<int> počet úspěšně dokončených insertů v běžném průchodu; časné 0 může znamenat skip, chybu nebo již publikovaný current bez DB.

**Postup:** Gate login/connection/DAO a session; zachytí generaci, refreshTZ, GETgraph. Current parsuje hned. Null/prázdné graphData nebo nečíselné envelope GlucoseUnits vrací 0 před jeho uložením. Jednotlivé Map položky filtruje časově, přes existsByTimestamp a generaci, parsuje vlastníunits nebo fallback obálky. Insertuje libre_api_\<epochSeconds>, aktivní userID, source libre_api, statuspending a lokální časy. Per-insertcatch pokračuje. Nakonec obdobně vloží právě parsovaný current, když ještě neexistuje.

**Účinky:** HTTP, prefs čtení, případný currentstream a více jednotlivých DAO insertů bez společné transakce.

**Chyby a meze:** Exists dotaz nerozlišuje zdroj, isDeleted ani user_id. Neparsuje/neřadí dlouhou stránkovanou historii; bere jediný graph. Typová/DAO/HTTP chyba ve vnějším try může po dřívějších úspěšných insertech vrátit 0 bez rollback. Insert catch log dup? není důkaz skutečné duplicity. Není kontrola LLU sessionepoch ani pollingActive, proto stopPolling tuto metodu neruší.

**Skutečné vazby:** Settings/Wizard po connect; injection stale start; Dashboard init/refresh a SyncService gap fill. Skutečný server push pending bodů je samostatný SyncService.

**Čas a souběh:** Vstupní pořadí grafu se zachová, bez časového spodního cutoffu nebo limitu počtu. Future časy odmítá striktně. AccountScope generation se kontroluje po existsawait před konkrétním insertem; rozběhnutý DAO write není zpětně zrušen.

<a id="symbol-e7c3beaee522b276"></a>
## LibreLinkUpService.syncHistoryIfNeeded

`SYMBOL-e7c3beaee522b276` · `method` · inventurní zdrojové řádky 968–983 · skutečná deklarace ř. 969

```dart
Future<void> syncHistoryIfNeeded()
```

**Účel:** Podle posledního libovolného místního bodu rozhodne, očekává-li telefon doplnění LLU historie.

**Vstupy:** Bez argumentů; optionalDAO.

**Výstup:** Future\<void>; bezDAO bez práce, jinak případně await fetchAndSaveHistory.

**Postup:** getLastReading newest nondeleted bez ohledu na source. Null nahradí now−24h. Pokud timestamp.isBefore(now−15min) a login/connectiontrue, fetch historie.

**Účinky:** Jeden DAO read a případný podřízený fetch/insert.

**Chyby a meze:** Nemá vlastní catch. Čerstvý bod jiného zdroje může LLU backfill vynechat. Odlišný SyncService gap helper prázdnou DB přeskočí a používá gap.inMinutes>15, takže nejde o přesně tutéž hranici.

**Skutečné vazby:** injection startup a DashboardBloc při načítání přehledu.

**Čas a souběh:** Strict celé DateTime porovnání vůči novému now−15min, ne zaokrouhlené minuty. Nemá cooldown nebo vlastní single-flight.

<a id="symbol-90d39ed809be6ed1"></a>
## LibreLinkUpService._trendSymbol

`SYMBOL-90d39ed809be6ed1` · `method` · inventurní zdrojové řádky 985–992 · skutečná deklarace ř. 985

```dart
static String _trendSymbol(int arrow)
```

**Účel:** Převede API TrendArrow na diagnostickou šipku.

**Vstupy:** int arrow.

**Výstup:** 1↓↓, 2↓, 3→, 4↑, 5↑↑, jinak?.

**Postup:** Switch bez výpočtu rychlosti.

**Účinky:** Čistá řetězcová projekce.

**Chyby a meze:** Tato šipka není podkladem rozhodnutí ForegroundCgmAlarm.trend; alarmový trend se počítá ze zdrojové řady.

**Skutečné vazby:** _parseGlucoseMeasurement pouze pro log přijatého bodu.

**Čas a souběh:** Bez času, zpětné historie nebo IO.

<a id="symbol-f2de5ed801d3d2d2"></a>
## LibreLinkUpService.startPolling

`SYMBOL-f2de5ed801d3d2d2` · `method` · inventurní zdrojové řádky 996–1012 · skutečná deklarace ř. 998

```dart
void startPolling()
```

**Účel:** Povolí lokální write-guard a založí okamžitý i periodický LLU pokus.

**Vstupy:** Bez argumentů.

**Výstup:** void; při existujícím timeru ihned návrat.

**Postup:** Nastaví _pollingActive=true, loguje, zavolá _pollAndSave bez await, potom založí Timer.periodic60s.

**Účinky:** Příznak, timer a podřízené async čtení/ukládání/alarmování.

**Chyby a meze:** Neověřuje login/connection/session samo a nemá single-flight; tiky se mohou překrýt. Neobsluhuje chybovou Future okamžitého pokusu. Nevytváří detekci skutečného OS popředí.

**Skutečné vazby:** _pripojit po místním výběru, injection startup a DebugPage ruční ovládání.

**Čas a souběh:** Příznak se nastaví před prvním fetch; perioda je 60s, nikoli záruka dostupnosti či kadence nových měření.

<a id="symbol-a5ccaa63df0695ab"></a>
## LibreLinkUpService.startPolling.@periodic:1

`SYMBOL-a5ccaa63df0695ab` · `callback` · inventurní zdrojové řádky 1010–1010 · skutečná deklarace ř. 1010

```dart
(_)
```

Stabilní role: `llu.poll.timer.tick`.

**Účel:** Spustí další pollovací Future po tiku timeru.

**Vstupy:** Ignorovaný Timer argument.

**Výstup:** Future\<void> vrácená _pollAndSave do void timer callback kontextu; Timer ji neawaituje.

**Postup:** Jednovýrazově zavolá _pollAndSave, bez nových parametrů.

**Účinky:** Nepřímo rozběhne všechny jeho účinky.

**Chyby a meze:** Nezachytává chybu a nezamyká souběh s minulým tikem. Zrušení timeru nezruší již vydanou Future.

**Skutečné vazby:** startPolling; stabilní role llu.poll.timer.tick.

**Čas a souběh:** Pevných 60s mezi plánovanými tiky; skutečný výsledek a délka requestu mohou být jiné.

<a id="symbol-299c80c3563c5f18"></a>
## LibreLinkUpService._tryAutoRelogin

`SYMBOL-299c80c3563c5f18` · `method` · inventurní zdrojové řádky 1017–1082 · skutečná deklarace ř. 1017

```dart
Future<bool> _tryAutoRelogin()
```

**Účel:** Pokusí se obnovit LLU token z injektovaného provideru s cooldownem a ochranou explicitní relace.

**Vstupy:** Bez argumentů; credentialsProvider, _pripojeniBezi, _epocha a poslední pokus.

**Výstup:** Future\<bool>; true při úspěšném tri-state loginu a nenull patient ID po případném fetchConnections.

**Postup:** Bez provideru nebo při běžícím explicitního connect vrátífalse před razítkem. Pokud od posledního pokusu<10min skip. Uloží nynější stamp, získá creds, ověříepochu, pri null false. Prihlasitse zachycenouepochou a callbackflag. Zahozeno nebo selhalo+connectionflag obnoví starý stamp helperemzahodit. Po ok a nullpatient ID načte connections, pak znovu epochu a ok&&isConnected.

**Účinky:** Provider read, auth a případně connections IO, stav/cooldown/log.

**Chyby a meze:** Nullcreds, providerexception a běžné odmítnutí loginu spotřebují cooldown. ConnectionError/Timeout je klasifikace, ne externí důkaz že request dodavatel neviděl. Neověřuje účetní generaci; explicitní epoch plní jinou roli. Catch log sám může selhat.

**Skutečné vazby:** _pollAndSave před fetch při token=null a jeden retry po 401. Provider nastavuje injection z UserSettingsService, skutečné údaje přezkum nečetl.

**Čas a souběh:** Wall-clock now a10min Duration, rovnost 10min pokus dovolí; posun hodin dozadu může brzdu prodloužit. Zahazovací návrat obnoví předchozí stamp jen, pokud se mezitím nezměnil.

<a id="symbol-0866cc6bf5a37095"></a>
## LibreLinkUpService._tryAutoRelogin.zahodit

`SYMBOL-0866cc6bf5a37095` · `function` · inventurní zdrojové řádky 1040–1045 · skutečná deklarace ř. 1040

```dart
bool zahodit()
```

**Účel:** Vrátí cooldown do předchozího stavu pro bezpečně zahozený nebo klasifikovaný connection-failure pokus.

**Vstupy:** Uzavřené now a predchoziPokus.

**Výstup:** Vždy false, což přímo použije návrat _tryAutoRelogin.

**Postup:** Pouze když _lastAutoReloginAttempt==now, přiřadí předchozí nullable razítko.

**Účinky:** Mutuje cooldown v paměti.

**Chyby a meze:** Nemaže novější odlišný stamp ani token či lastError; není obecné odpuštění všech síťových timeoutů.

**Skutečné vazby:** Auto relogin po invalidní epoše, zahozeném loginu nebo selhalo s vypadekSiteflag.

**Čas a souběh:** Synchronní podmíněná obnova; porovnává konkrétní DateTime hodnotu, ne generaci účtu.

<a id="symbol-733e9abcb77b466e"></a>
## LibreLinkUpService._tryAutoRelogin.@priVypadkuSite:1

`SYMBOL-733e9abcb77b466e` · `callback` · inventurní zdrojové řádky 1057–1059 · skutečná deklarace ř. 1057

```dart
()
```

Stabilní role: `llu.relogin.unestablished-connection.flag`.

**Účel:** Poznačí lokální síťovou klasifikaci pro rozhodnutí o odkladu dalšího automatického loginu.

**Vstupy:** Bez argumentů; uzavřený bool vypadekSite.

**Výstup:** void.

**Postup:** Nastaví vypadekSite=true.

**Účinky:** Pouze změna lokálního flagu.

**Chyby a meze:** Nerestartuje timer ani sám nevrací cooldown. Oprávněnost klasifikace vychází z type DioException v prihlasit.

**Skutečné vazby:** Argument priVypadkuSite při auto relogin; stabilní role llu.relogin.unestablished-connection.flag.

**Čas a souběh:** Synchronní callback uvnitř dokončení loginu; zachycený flag se čte po jeho await.

<a id="symbol-8c0058ec4fafc10b"></a>
## LibreLinkUpService.debugPollOnce

`SYMBOL-8c0058ec4fafc10b` · `method` · inventurní zdrojové řádky 1084–1090 · skutečná deklarace ř. 1087

```dart
Future<void> debugPollOnce()
```

**Účel:** Umožní jeden awaitovatelný pollovací cyklus bez timeru.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<void> přímo z _pollAndSave.

**Postup:** Nastaví _pollingActive=true a vrátí Future podřízené metody.

**Účinky:** Může způsobit stejné síťové/DAO/alarm účinky jako běžný poll, nevytváří Timer.

**Chyby a meze:** Anotace visibleForTesting nečiní metodu čistou. Nespouštěna tímto přezkumem. Aktivní flag sama po dokončení nevracífalse; isPolling přitom může zůstatfalse.

**Skutečné vazby:** Zdrojové testové callery; produkční timer používá startPolling.

**Čas a souběh:** Bez plánování 60s, stále stejné generační a session kontroly v _pollAndSave.

<a id="symbol-f8425e9bc72ec5bf"></a>
## LibreLinkUpService._activeUserId

`SYMBOL-f8425e9bc72ec5bf` · `method` · inventurní zdrojové řádky 1092–1092 · skutečná deklarace ř. 1092

```dart
int _activeUserId()
```

**Účel:** Předá instance-injektovaný scope společnému CGM userID helperu.

**Vstupy:** Vlastní AccountScope? _accountScope.

**Výstup:** int activeCgmUserId(_accountScope).

**Postup:** Jednovýrazová delegace.

**Účinky:** Jen čtení paměti/DI přes helper.

**Chyby a meze:** Nepotvrzuje aktivní session, nečeká na load a může vrátitfallback 1; caller musí před lokálním zápisem řešit aktuálnost účtu.

**Skutečné vazby:** Tři insert větve: historické body, historický current a pollovaný aktuální bod.

**Čas a souběh:** ID se zjišťuje až při sestavení konkrétního insertu, nikoli jednou při vytvoření služby.

<a id="symbol-5ef2daedaa80cdf6"></a>
## LibreLinkUpService._pollAndSave

`SYMBOL-5ef2daedaa80cdf6` · `method` · inventurní zdrojové řádky 1094–1230 · skutečná deklarace ř. 1094

```dart
Future<void> _pollAndSave()
```

**Účel:** Provede jeden telefonní LLU cyklus včetně případného reloginu, DB pokusu a podmíněného alarmového vyhodnocení.

**Vstupy:** Bez argumentů; zachytí AccountScope.currentGeneration a lokální helper porad.

**Výstup:** Future\<void> s mnoha časnými návraty, bez návratové potvrzenky o insertech nebo alarmu.

**Postup:** RefreshTZ; token=null→auto relogin; connection=null→nejvýše po 5 min fetchConnections. Zachytí prevReading, pak current fetch s generací; po 401 zkusí relogin a current fetch jednou navíc. Při reading/DAOmissing skončí. Guard porad+AccountSession, pak existsByTimestamp; neexistující bod po další bráně porad insert pending deterministickéhoUUID. Bez ohledu na existenci či zachycenou insertchybu awaituje ForegroundCgmAlarm.evaluate, znovu porad, drivesgate, pak alarmSink s trendem/časem/source.

**Účinky:** Síť, prefs, stream již v parseru, DB insert/log, případná alarmová funkce.

**Chyby a meze:** Bez celé vnější catch a bez single-flight; existsByTimestamp chyba může uniknout. Current stream předchází write guardu a při stopPolling není automaticky blokován. Chyba insertu se polyká a nevylučuje alarm; existující bod rovněž může být znovu vyhodnocen. Přes stop a změnu účtu chrání konkrétní brány porad, ne rollback už spuštěného DAO/alarmu.

**Skutečné vazby:** Okamžitý startPolling, timer callback a debugPollOnce. Vyhodnocení notifikace není důkaz jejího skutečného doručení.

**Čas a souběh:** Generace zachycena předawait, porad kontroluje _pollingActive a tutéž generaci. Chybějící člověk recheck 5min, auto login 10min. Nezachytí samostatnou LLU sessionepoch; stopPolling neruší již vydané requesty.

<a id="symbol-5322b342b68499fc"></a>
## LibreLinkUpService._pollAndSave.porad

`SYMBOL-5322b342b68499fc` · `function` · inventurní zdrojové řádky 1100–1100 · skutečná deklarace ř. 1100

```dart
bool porad()
```

**Účel:** Ověří, že poller zůstává aktivní a účetní generace se nezměnila.

**Vstupy:** Uzavřená generace a pole _pollingActive.

**Výstup:** bool _pollingActive&&AccountScope.isCurrent(generace).

**Postup:** Dvě synchronní podmínky, bez token lookup.

**Účinky:** Čisté čtení.

**Chyby a meze:** Není to kontrola _epocha explicitní cloud relace nebo skutečného tokenu; AccountSession se vyhodnocuje odděleně pouze v jednom místě cyklu.

**Skutečné vazby:** _pollAndSave před session/DB, před insertem po exists a po evaluate před alarmSink.

**Čas a souběh:** Platí jen v aktuálním isolate a dané instanci polleru; neruší již čekající Future.

<a id="symbol-a6bf0271cbeaf4c2"></a>
## LibreLinkUpService.stopPolling

`SYMBOL-a6bf0271cbeaf4c2` · `method` · inventurní zdrojové řádky 1232–1240 · skutečná deklarace ř. 1233

```dart
void stopPolling()
```

**Účel:** Shodí writeguard a zruší budoucí timer tiky.

**Vstupy:** Bez argumentů.

**Výstup:** void; _pollingActive=false, _pollTimer=null.

**Postup:** Nejdříve activefalse, pak cancel timer, pak null a log.

**Účinky:** Změna dvou polí a diagnostika.

**Chyby a meze:** Nerotuje sessionepoch, nenuluje cloudtoken/ID, nečistí prefs a neruší běžící Future. Opakované volání je stavově bezpečné, ale _log po dispose může vyhodit.

**Skutečné vazby:** AuthRepository stop všech pollerů, logout, dispose a ruční debugovládání.

**Čas a souběh:** Synchronní pořadí flag před cancel je podkladem pozdějších writeguardů; dříve zahájené čtení/stream se může ještě dokončit.

<a id="symbol-51f51edfda557809"></a>
## LibreLinkUpService.connect

`SYMBOL-51f51edfda557809` · `method` · inventurní zdrojové řádky 1244–1276 · skutečná deklarace ř. 1264

```dart
Future<bool> connect(
    String email,
    String password, {
    String? region,
    String? patientId,
  })
```

**Účel:** Zjednoduší detailní výsledek výslovného připojení na bool telefonní cesty.

**Vstupy:** email, password; optional region, patientId.

**Výstup:** Future\<bool> podle LluConnectResult.ok.

**Postup:** Awaituje connectWithResult se všemi stejnými argumenty a vrátí pouze ok.

**Účinky:** Všechny efekty podřízeného connect toku; žádná samostatná perzistence secure údajů.

**Chyby a meze:** True může mít serverError nebo zcela přeskočený server push. False skryje podrobnosti volby/předběhnutí; wrapper sám nepřidá catch.

**Skutečné vazby:** Kompatibilní veřejné API; aktuální Settings/Wizard používají podrobnější connectWithResult.

**Čas a souběh:** Nepřidává vlastní timeout nebo zámek; epoch/counter vznikají v podřízeném toku.

<a id="symbol-3bf29df9ecb4b673"></a>
## LibreLinkUpService.connectWithResult

`SYMBOL-3bf29df9ecb4b673` · `method` · inventurní zdrojové řádky 1278–1306 · skutečná deklarace ř. 1289

```dart
Future<LluConnectResult> connectWithResult(
    String email,
    String password, {
    String? region,
    String? patientId,
  })
```

**Účel:** Udržuje příznak běžícího explicitního připojení a vrátí detailní výsledek.

**Vstupy:** email, password; optional region, patientId.

**Výstup:** Future\<LluConnectResult>, případně propagovaná výjimka z nechráněné části _pripojit.

**Postup:** Před await zvýší _pripojeniBezi; try await _pripojit; finally vždy počet sníží.

**Účinky:** Změna čítače a všechny podřízené auth/connection/server účinky.

**Chyby a meze:** Čítač brání zahájení auto reloginu, není mutex dvou explicitních connectů. Výjimku sám nepřevádí na outcomeerror.

**Skutečné vazby:** SettingsCubit.lluLogin/lluChoosePatient, WizardCubit.lluLogin a connect wrapper.

**Čas a souběh:** Čítač platí pro celou délku explicitního toku jedné instance. Novější explicitní akce zneplatní starší pomocí epochy v _pripojit.

<a id="symbol-3038cd2b28bb83a1"></a>
## LibreLinkUpService._pripojit

`SYMBOL-3038cd2b28bb83a1` · `method` · inventurní zdrojové řádky 1308–1403 · skutečná deklarace ř. 1308

```dart
Future<LluConnectResult> _pripojit(
    String email,
    String password, {
    required String? region,
    required String? patientId,
  })
```

**Účel:** Provede telefonní login, výběr sledovaného člověka, start polleru a následný best-effort server push.

**Vstupy:** email, password; required nullable region a patientId.

**Výstup:** LluConnectResult loginFailed, výběrový stav, error, accountChanged nebo connected s volitelným serverError.

**Postup:** Začne novou epochu a zachytí accountgeneration. Await prihlasit s oběma; zahozeno vrátí _connectPredbehnut, změnagenerace _prerusenoZmenouUctu, selhání loginFailed. Await fetchConnections(useStoredChoicefalse); poté epoch/generation brány a mapování patientStatus. Při true startPolling, pak await server POST s vybranýmID/označenougenerací. Po POST kontroluje epochu i generaci; connected vrací patientOptions a lastServerPushError.

**Účinky:** Token/hlavičky/mirror přes login, případná patient perzistence, spuštění timeru a server požadavek.

**Chyby a meze:** Neprovádí předem logout ani stop již běžícího polleru. Bez výběru se nespustí nový start/server POST, ale login již mohl zapsat auth mirror a stávající timer může běžet. Generační větev má jiné cleanup než předběhnutá epocha. Po prihlasit rozpozná jeho zahozeno; samostatný epoch check před fetchConnections zde není. Výsledek zahozený až po POST neodvolá dříve odeslaný požadavek.

**Skutečné vazby:** connectWithResult; persistenci email/hesla zajišťují až caller cubity. Region argument mění server payload, nikoli předem login baseURL.

**Čas a souběh:** Kontroly jsou konkrétní poawait brány, ne garance nulových efektů po každém předběhnutí. Po změně generace během server POST pouze vrací accountChanged bez dalšího stop, protože skutečný účetní cleanup řídí AuthRepository.

<a id="symbol-e90251b891abc3e6"></a>
## LibreLinkUpService.disconnect

`SYMBOL-e90251b891abc3e6` · `method` · inventurní zdrojové řádky 1405–1425 · skutečná deklarace ř. 1417

```dart
Future<bool> disconnect()
```

**Účel:** Výslovně odpojí telefonní stav a pokusí se odpojit i serverovou LLU zálohu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<bool> z _deleteCredentialsFromServer; true i při serverDio=null.

**Postup:** Synchronní logout, poté await _clearLocalMirror, await serverDELETE, log podle bool a návrat.

**Účinky:** Nová epocha, zastavení timeru, úklid paměti a šesti mirror/selection prefs, případný server požadavek.

**Chyby a meze:** Sama nemaže secure email/heslo, to udělá SettingsCubit. Mirror cleanup je best-effort a bool false preference se neověřuje. Server false neznamená místní rollback; telefon již odpojen. Celý tok nemá vlastní účetní generaci pro DELETE.

**Skutečné vazby:** SettingsCubit.lluLogout přes Libre/settings UI; od běžného logout nebo přepnutí účtu jde o jiný úmysl.

**Čas a souběh:** Nerestartuje poller při chybě serveru. Běžící requesty nejsou zrušeny; logout zvýší epochu pro některé auth/connection odpovědi.

<a id="symbol-032b9d01bd521854"></a>
## LibreLinkUpService.retryServerDisconnect

`SYMBOL-032b9d01bd521854` · `method` · inventurní zdrojové řádky 1427–1428 · skutečná deklarace ř. 1428

```dart
Future<bool> retryServerDisconnect()
```

**Účel:** Zopakuje pouze odpojení serverové cesty po neúspěšném explicitním disconnect.

**Vstupy:** Bez argumentů; aktuální serverDio.

**Výstup:** Future\<bool> ze serverDELETE helperu.

**Postup:** Jednovýrazově deleguje _deleteCredentialsFromServer.

**Účinky:** Případný HTTPDELETE a diagnostika, žádný nový lokální logout/mirror úklid.

**Chyby a meze:** Při serverDio=null true bez requestu. Použije aktuální auth kontext, nezachycuje generaci původního disconnect.

**Skutečné vazby:** SettingsCubit.lluRetryServerDisconnect a snackbar akce Zkusit znovu v Libre UI.

**Čas a souběh:** Žádný vlastní cooldown, počet opakování nebo návrat k telefonnímu připojení.

<a id="symbol-6c119991296d74d8"></a>
## LibreLinkUpService._pushCredentialsToServer

`SYMBOL-6c119991296d74d8` · `method` · inventurní zdrojové řádky 1430–1475 · skutečná deklarace ř. 1436

```dart
Future<void> _pushCredentialsToServer(
    String email,
    String password,
    String region, {
    String? patientId,
    int? generace,
  })
```

**Účel:** Pokusí se provisionovat serverové LLU spojení bez změny úspěchu telefonního připojení.

**Vstupy:** email, password, region; optional patientId, generace a vlastní serverDio.

**Výstup:** Future\<void>; výsledek značí lastServerPushError, nevrací bool.

**Postup:** Nejprve lastServerPushErrornull. Bez serverDio skončí. Při staré volitelnou generaci uloží account_changed a neskusíPOST. Jinak POST ApiConstants.libreConnectPath s údaji/regionem a neprázdným patient_id; označí generation Options. Diochyba rozpozná body.error nebo HTTPstatus, jiná chyba error.

**Účinky:** Server požadavek a diagnostika, mutace lastServerPushError. Telefonní timer se při chybě nezastaví.

**Chyby a meze:** Tělo úspěšné odpovědi nečte, log 24/7aktivní není měření skutečného budoucího sběru. Neověřuje epochu nebo generaci po odpovědi, samotné error pole může změnit i pozdě dokončený push. Předaný serverDio mimo skutečnou injection nemusí mít AuthInterceptor.

**Skutečné vazby:** _pripojit po startPolling; ApiClient.dio z injection má generaci opt-in kontrolovanou v AuthInterceptor po token lookup.

**Čas a souběh:** ServerPOST je awaitován; není paralelní druhá větev ukončená okamžitým návratem. Kontrola před odesláním/na interceptoru nenabízí zpětné zrušení již přijatého serverového zápisu.

<a id="symbol-0dd94d64b565f4e7"></a>
## LibreLinkUpService._deleteCredentialsFromServer

`SYMBOL-0dd94d64b565f4e7` · `method` · inventurní zdrojové řádky 1477–1494 · skutečná deklarace ř. 1480

```dart
Future<bool> _deleteCredentialsFromServer()
```

**Účel:** Vrátí úspěch jednoho pokusu o serverové odpojení.

**Vstupy:** Aktuální serverDio nebo null.

**Výstup:** Future\<bool>; true bez serverDio nebo po dokončeném DioDELETE, false po zachycené chybě.

**Postup:** DELETE ApiConstants.libreDisconnectPath; nečte responsebody. Dio a ostatní chyby loguje a vracífalse.

**Účinky:** HTTPDELETE a diagnostika; lokální token/prefs nemění.

**Chyby a meze:** Není zde Options s capturedgeneration a neváže akci k původnímu účtu žádného dřívějšího dialogu. True s nulovým serverDio je přeskočení, ne pozorovaný serverový stav.

**Skutečné vazby:** disconnect a retryServerDisconnect. Backend route vrací 204 po service.disconnect aktuálního autentizovaného user_id.

**Čas a souběh:** Žádný vlastní retry, timeout či cooldown; platí konfigurace serverDio a jeho autentizačního interceptoru.

<a id="symbol-a170e38ee6c78357"></a>
## LibreLinkUpService.fetchServerPatientStatus

`SYMBOL-a170e38ee6c78357` · `method` · inventurní zdrojové řádky 1496–1513 · skutečná deklarace ř. 1500

```dart
Future<String?> fetchServerPatientStatus()
```

**Účel:** Načte pouze serverový textový stav sledovaného člověka pro warning UI.

**Vstupy:** Vlastní serverDio, bez argumentů.

**Výstup:** Future<String?>; String patient_status z Map, ostatní tvary/chyby/nullDio→null.

**Postup:** GET ApiConstants.libreStatusPath; ověří jen Map a String typ pole.

**Účinky:** Read-only HTTP, žádná změna místního patientStatus nebo patientOptions.

**Chyby a meze:** Nevaliduje známý enum String a nevrací connected, last_sync, počet lidí nebo senzorová metadata. Null slučuje neověřený stav, nedostupnost i nesprávný tvar. Není zde explicitní generation označení nebo postawait guard.

**Skutečné vazby:** SensorLibrePage._loadServerPatientStatus; UI následně porovnává dva konkrétní chybové texty.

**Čas a souběh:** Oddělený await od _loadData, takže pomalý status neblokuje zbytek load. Bez cache nebo vlastní TTL v metodě.

<a id="symbol-0b0f8f9534d4b1db"></a>
## LibreLinkUpService._currentRegionHost

`SYMBOL-0b0f8f9534d4b1db` · `method` · inventurní zdrojové řádky 1515–1525 · skutečná deklarace ř. 1518

```dart
String _currentRegionHost()
```

**Účel:** Připraví host aktuálního Abbott baseURL pro serverové connect payload.

**Vstupy:** _dio.options.baseUrl.

**Výstup:** Uri.host nebo fallback api-eu.libreview.io.

**Postup:** Uri.parse, prázdný host fallback; jakákoli chyba takéfallback.

**Účinky:** Čistá projekce řetězce bez requestu.

**Chyby a meze:** Není host allowlist nebo ověření regionové dostupnosti. Pokud caller zadal region explicitně, _pripojit tento helper pro payload nevolá. Backend má samostatný validační pattern.

**Skutečné vazby:** _pripojit po loginu, který mohl změnit baseURL redirectem.

**Čas a souběh:** Použije současnou hodnotu v okamžiku volání, ne původní konstruktorovou konfiguraci.

<a id="symbol-8cb9f4388571c715"></a>
## LibreLinkUpService._ucetSeZmenil

`SYMBOL-8cb9f4388571c715` · `method` · inventurní zdrojové řádky 1533–1535 · skutečná deklarace ř. 1534

```dart
static bool _ucetSeZmenil(int? generace)
```

**Účel:** Vyhodnotí volitelnou generační vazbu operace k účtu/session.

**Vstupy:** Nullable int generace.

**Výstup:** true právě při nenull generaci, která není AccountScope.isCurrent.

**Postup:** Null znamená opt-outfalse; ostatní deleguje statické generaci.

**Účinky:** Čisté čtení paměti.

**Chyby a meze:** Nezkoumá user_id, token, epocha ani typ změny. Změna generace může znamenat i novou session téhož účtu.

**Skutečné vazby:** prihlasit, fetchConnections, _pripojit, _pushCredentialsToServer.

**Čas a souběh:** Generace je per isolate; neslouží jako zámek proti ostatním background isolatům.

<a id="symbol-909ed4b88971ca4e"></a>
## LibreLinkUpService._prerusenoZmenouUctu

`SYMBOL-909ed4b88971ca4e` · `method` · inventurní zdrojové řádky 1537–1548 · skutečná deklarace ř. 1540

```dart
LluConnectResult _prerusenoZmenouUctu()
```

**Účel:** Vyčistí paměť služby pro generačně přerušené připojení a vrátí strojový kód pro UI.

**Vstupy:** Bez argumentů; caller zjistil změnu generace.

**Výstup:** Konstantní LluConnectResult accountChanged/message account_changed.

**Postup:** Log, logout, znovu lastError=account_changed, pak návrat výsledku.

**Účinky:** Zvýší epochu, zruší timer a nuluje přihlašovací paměť přes logout.

**Chyby a meze:** Nečistí prefs/secure/server; tyto úlohy patří účetnímu cleanup. Nesmí se zaměnit s _connectPredbehnut, který na novou paměťovou relaci nesahá.

**Skutečné vazby:** _pripojit po login/fetchConnections generační kontrole; poPOST změně má odlišnou větev bez tohoto logout.

**Čas a souběh:** Synchronní změna relace; neodvolá již spuštěný request nebo preference write.

<a id="symbol-9ce99276577afc72"></a>
## LibreLinkUpService._connectPredbehnut

`SYMBOL-9ce99276577afc72` · `method` · inventurní zdrojové řádky 1550–1559 · skutečná deklarace ř. 1553

```dart
LluConnectResult _connectPredbehnut()
```

**Účel:** Oznámí calleru, že připojení předběhla novější explicitní akce, s uchováním jejího stavu.

**Vstupy:** Bez argumentů; neplatná epocha rozpoznaná _pripojit.

**Výstup:** Konstantní LluConnectResult accountChanged/message account_changed.

**Postup:** Loguje a vrátí výsledek, nevolá logout ani neplní lastError.

**Účinky:** Pouze diagnostika a vytvoření návratového modelu.

**Chyby a meze:** AccountChanged zde neprokazuje jiného uživatele. Výsledek není rollback dřívějších auth/mirror/server účinků starého toku.

**Skutečné vazby:** _pripojit při prihlasit zahozeno nebo pozdější neplatné epoše.

**Čas a souběh:** Synchronní, nezvyšuje epochu a nezastaví timer novější relace.

<a id="symbol-677a5bc525b01a32"></a>
## LibreLinkUpService.zahoditPoZmizelychUdajich

`SYMBOL-677a5bc525b01a32` · `method` · inventurní zdrojové řádky 1561–1569 · skutečná deklarace ř. 1565

```dart
Future<void> zahoditPoZmizelychUdajich()
```

**Účel:** Zahodí startup přihlášení, když jeho caller rozhodl, že uložené údaje mezitím zmizely v kontextu změny účtu.

**Vstupy:** Bez argumentů; podmínku vyhodnotí injection přes rozhodnoutStartCgm.

**Výstup:** Future\<void>.

**Postup:** Log, logout, pak await _clearLocalMirror.

**Účinky:** Paměť/epoch/timer a místní mirror/selection úklid.

**Chyby a meze:** Nečte ani nemaže secure email/heslo a neodpojuje server. Samotná metoda nerozlišuje chybu čtení údajů od skutečného smažení; rozlišení je caller rozhodnutí.

**Skutečné vazby:** injection startup po loginu či fetchConnections, pokud rozhodnutí==zahodit.

**Čas a souběh:** Await cleanup není atomický s původním loginem; novější explicitní akci má caller odlišit jako nechat.

<a id="symbol-ffcead5e953fa6d4"></a>
## LibreLinkUpService.logout

`SYMBOL-ffcead5e953fa6d4` · `method` · inventurní zdrojové řádky 1571–1590 · skutečná deklarace ř. 1576

```dart
void logout()
```

**Účel:** Zruší explicitní LLU relaci v paměti a zastaví telefonní polling.

**Vstupy:** Bez argumentů.

**Výstup:** void.

**Postup:** Zvýší _epocha, pak stopPolling; vynuluje authToken/accountId/userId/loginEmail/patientId, lastReading, lastError; odstraní tři authheader a loguje.

**Účinky:** Paměťové mutace, timer cancel a diagnostika.

**Chyby a meze:** Nemaže mirror/secure/server ani nevyčistí vše: uvnitř zůstává sensorInfo, patientOptions/status/confirmation, baseURL, canonicalTZ, cooldowny, logHistory a lastServerPushError. Vyšší cleanup metody část z toho řeší zvlášť. Controllerstreamy nezavírá.

**Skutečné vazby:** disconnect, clearCredentials, _prerusenoZmenouUctu, zahoditPoZmizelychUdajich a debuglogout.

**Čas a souběh:** Nová epocha chrání některé auth/connection odpovědi; neruší Future současného current/history fetch a nepřidává jejich vlastní epoch check.

<a id="symbol-506c620ffa7614d8"></a>
## LibreLinkUpService.clearCredentials

`SYMBOL-506c620ffa7614d8` · `method` · inventurní zdrojové řádky 1592–1610 · skutečná deklarace ř. 1602

```dart
Future<void> clearCredentials()
```

**Účel:** Při účetním přepnutí best-effort vyčistí telefonní LLU přihlášení, mirror i callerem zpřístupněné secure údaje.

**Vstupy:** Optional credentialsCleaner funkce nastavená injection.

**Výstup:** Future\<void>, secure chybu cleaneru loguje a nepředává jako bool.

**Postup:** logout, await _clearLocalMirror, pak try await credentialsCleaner?.call.

**Účinky:** Paměť/epoch/timer, prefsremove a optionalsecure cleanup přes injektovaný callback.

**Chyby a meze:** Neslibuje úspěšnou perzistentní očistu při spolknutých chybách a neodpojuje server. Samotný logout/_log může vyhodit mimo poslední catch. CredentialsCleaner null znamená tuto část přeskočit.

**Skutečné vazby:** AuthRepository._clearCgmCredentials při změně user_id; běžný logout stejného účtu tuto větev záměrně nevolá.

**Čas a souběh:** Kroky jsou sériové a bez transakce; již rozběhnuté requesty nejsou zrušeny, pouze některé výsledky epochou zneplatněny.

<a id="symbol-12d796612ea26949"></a>
## LibreLinkUpService._clearLocalMirror

`SYMBOL-12d796612ea26949` · `method` · inventurní zdrojové řádky 1612–1630 · skutečná deklarace ř. 1615

```dart
Future<void> _clearLocalMirror()
```

**Účel:** Vyčistí místní výběrový stav a šest background/selection preference klíčů.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<void>, zachycenou chybu pouze loguje.

**Postup:** Nejprve patientOptions prázdno, patientStatusunknown, confirmationfalse. Potom prefsremove postupně authToken, region, patient ID, backgroundaccountID, confirmedpatient ID, missingflag.

**Účinky:** Změna tří polí a šest serializovaných remove pokusů.

**Chyby a meze:** Jedna výjimka přeskočí pozdějšíremove; bool false se ignorují. Není transakce ani capturedgeneration/epochguard pro tento úklid. Nemaže sensorInfo, cooldowny, secure email/heslo nebo server.

**Skutečné vazby:** clearCredentials, disconnect, zahoditPoZmizelychUdajich.

**Čas a souběh:** Paměťový reset nastane před prvním await; pozdější dokončení preference operací nemusí být souběžně svázané s aktuální relací.

<a id="symbol-f6cc47b098eab65c"></a>
## LibreLinkUpService.dispose

`SYMBOL-f6cc47b098eab65c` · `method` · inventurní zdrojové řádky 1632–1637 · skutečná deklarace ř. 1633

```dart
void dispose()
```

**Účel:** Zastaví timer a zahájí uzavření obou broadcast controllerů.

**Vstupy:** Bez argumentů.

**Výstup:** void; controller close futures se neawaitují.

**Postup:** stopPolling, pak close glucose a log controller.

**Účinky:** Timer/pollingflag, uzavírání streamů.

**Chyby a meze:** Nerotuje epochu, nenuluje token/patient, prefs či secure údaje. Neruší běžící Future a pozdní add/log může narazit na zavřený controller. Další bezpečné znovupoužití služby nezajišťuje.

**Skutečné vazby:** DebugPage při úklidu své instance; singleton v běžné injection nemá v uvedené registraci explicitní dispose callback.

**Čas a souběh:** Synchronní zahájení uzavření, nikoli čekání na dokončení všech starších čtení a streamových událostí.

<a id="symbol-4f96e173eaf45d14"></a>
## LluSensorInfo

`SYMBOL-4f96e173eaf45d14` · `class` · inventurní zdrojové řádky 1640–1699 · skutečná deklarace ř. 1641

```dart
class LluSensorInfo
```

**Účel:** Nese metadata senzoru z vybrané LibreLinkUp connection a odhaduje modelovou expiraci.

**Vstupy:** serialNumber, activatedAt, lifetimeDays a productType z konstruktoru.

**Výstup:** Datový objekt s pěti odvozenými gettery; raw lifetimeDays se pro expiraci nepoužije.

**Postup:** Typ převede na katalogový klíč a načte délku ze SensorSessionService. Expirace vychází z aktivace plus takto zvolená Duration, remaining ji porovná s aktuálním časem.

**Účinky:** Jen objekt a odvozené hodnoty v paměti.

**Chyby a meze:** Metadata nejsou záznam SensorSession, skutečně živý senzor nebo potvrzení identity. Při odpovědi bez sensor mapy a při logout může dřívější sensorInfo ve službě zůstat.

**Skutečné vazby:** fetchConnections sestaví ze sensor.sn/s, a, w, pt; sensor_libre_page a sensor_session_card používají metadata jako fallback vedle samostatně vedené session.

**Čas a souběh:** activatedAt vzniká z API epoch sekund. Zbývající čas se dopočítává při getteru, bez timeru či streamu.

<a id="symbol-1c0bca12f44fef8f"></a>
## LluSensorInfo.new

`SYMBOL-1c0bca12f44fef8f` · `constructor` · inventurní zdrojové řádky 1642–1647 · skutečná deklarace ř. 1642

```dart
const LluSensorInfo({
    required this.serialNumber,
    this.activatedAt,
    this.lifetimeDays = 14,
    this.productType = 0,
  })
```

**Účel:** Sestaví přenosný model senzorových metadat.

**Vstupy:** required serialNumber; activatedAt:null, lifetimeDays:14, productType:0 default.

**Výstup:** const-kompatibilní LluSensorInfo s přesnými final poli.

**Postup:** Přiřadí argumenty, žádné odvozené datum při konstrukci nepočítá.

**Účinky:** Pouze alokace datového objektu.

**Chyby a meze:** Nevaliduje serial, aktivaci, délku ani productType. Hodnota lifetimeDays je raw diagnostické w a není vynucenou životností.

**Skutečné vazby:** fetchConnections převádí a×1000 na epoch milisekundy a chybějící w/pt nahrazuje 14/0.

**Čas a souběh:** Ponechá předaný DateTime, nečte DateTime.now a nepropojuje účet.

<a id="symbol-7fcd9c7198df9a6d"></a>
## LluSensorInfo.sensorTypeKey

`SYMBOL-7fcd9c7198df9a6d` · `getter` · inventurní zdrojové řádky 1661–1670 · skutečná deklarace ř. 1666

```dart
String get sensorTypeKey
```

**Účel:** Mapuje číselný productType na klíč existujícího katalogu délky.

**Vstupy:** Vlastní productType:int.

**Výstup:** 3 → libre2plus; 4 a všechny ostatní → libre3.

**Postup:** Použije switch se dvěma explicitními a jednou fallback větví.

**Účinky:** Čistý getter.

**Chyby a meze:** Neznámý typ se výslovně nezařadí jako unknown; vrací libre3 pro kratší katalogový default. Je to vlastní aplikační fallback, nikoli potvrzení typu od výrobce.

**Skutečné vazby:** Getter modelLifetimeDays v téže třídě při dotazu do katalogu životností.

**Čas a souběh:** Bez času; nezjišťuje skutečný připojený nebo živý senzor.

<a id="symbol-908aa0e87b3e3138"></a>
## LluSensorInfo.modelLifetimeDays

`SYMBOL-908aa0e87b3e3138` · `getter` · inventurní zdrojové řádky 1672–1677 · skutečná deklarace ř. 1676

```dart
int get modelLifetimeDays
```

**Účel:** Převezme modelovou délku ze společného katalogu senzorových relací.

**Vstupy:** sensorTypeKey odvozený z productType.

**Výstup:** int ze SensorSessionService.defaultDurationFor; aktuálně libre2plus 15 a libre3 14 dnů.

**Postup:** Pouze deleguje katalogovému helperu; raw lifetimeDays ignoruje.

**Účinky:** Čisté čtení statického aplikačního pravidla.

**Chyby a meze:** Není individuální nastavená délka uživatelovy SensorSession ani záruka skutečné doby měření. Případný katalogový fallback určuje závislost.

**Skutečné vazby:** expiresAt a sensor detail; odkaz na již samostatně popsaný katalog namísto nové kopie pravidla.

**Čas a souběh:** Hodnota v dnech je později použita jako elapsed Duration, nikoli kalendářní přepočet zóny.

<a id="symbol-52a8f6fef91a5e46"></a>
## LluSensorInfo.expiresAt

`SYMBOL-52a8f6fef91a5e46` · `getter` · inventurní zdrojové řádky 1679–1683 · skutečná deklarace ř. 1680

```dart
DateTime? get expiresAt
```

**Účel:** Vypočte odhad konce z aktivačního času a modelové délky.

**Vstupy:** activatedAt a modelLifetimeDays.

**Výstup:** DateTime?; při chybějící aktivaci null, jinak activatedAt+Duration(days:modelLifetimeDays).

**Postup:** Přičte pevné násobky 24 hodin k předanému okamžiku.

**Účinky:** Nová časová hodnota bez IO.

**Chyby a meze:** Nevychází z raw w, ručně upravené relace ani skutečného konce měření. Přes změnu letního času nemusí mít stejnou nástěnnou hodinu.

**Skutečné vazby:** remaining a SensorLibrePage při zobrazení odhadovaného konce senzoru.

**Čas a souběh:** Nepoužívá now; zóna/okamžik vychází z activatedAt.

<a id="symbol-a454b4d7c624ad9e"></a>
## LluSensorInfo.remaining

`SYMBOL-a454b4d7c624ad9e` · `getter` · inventurní zdrojové řádky 1685–1691 · skutečná deklarace ř. 1686

```dart
Duration? get remaining
```

**Účel:** Vyjádří nezáporný zbytek modelové délky k okamžiku čtení getteru.

**Vstupy:** Odvozené expiresAt.

**Výstup:** Duration?; null bez expirace, po expiraci Duration.zero.

**Postup:** Od expiresAt odečte DateTime.now; záporný výsledek ořízne na nulu, ostatní ponechá.

**Účinky:** Pouze přečtení systémového času.

**Chyby a meze:** Nula nerozlišuje právě dosaženou a dávno minulou expiraci. Není to údaj o ukončení senzoru ani živosti a sám neobnovuje UI.

**Skutečné vazby:** SensorLibrePage v podmínce a parametru _RemainingBar (ř. 326–329).

**Čas a souběh:** Každé čtení má nový now; hodiny mohou ovlivnit výsledek, žádné vlastní tikání.

<a id="symbol-f3f5fd88222b3236"></a>
## LluSensorInfo.modelName

`SYMBOL-f3f5fd88222b3236` · `getter` · inventurní zdrojové řádky 1693–1698 · skutečná deklarace ř. 1694

```dart
String get modelName
```

**Účel:** Vrátí lidský název z productType.

**Vstupy:** productType:int.

**Výstup:** 3 → FreeStyle Libre 2 Plus; 4 → FreeStyle Libre 3; ostatní → FreeStyle Libre.

**Postup:** Jednoduchý switch, nezávislý na raw serial a w.

**Účinky:** Čistý getter bez IO.

**Chyby a meze:** Fallback názvu je obecný, zatímco sensorTypeKey téhož neznámého typu vrací libre3; nelze je chápat jako dvě potvrzení stejné přesné identity.

**Skutečné vazby:** Sensor Libre detail a související metadata zobrazení.

**Čas a souběh:** Bez času nebo účtu.

<a id="symbol-0b5774fe6058afb1"></a>
## LluPatientStatus

`SYMBOL-0b5774fe6058afb1` · `enum` · inventurní zdrojové řádky 1705–1724 · skutečná deklarace ř. 1706

```dart
enum LluPatientStatus
```

**Účel:** Rozlišuje místní výsledek výběru sledovaného člověka.

**Vstupy:** Enum unknown, ok, selectionRequired, missing, notFound, noConnections.

**Výstup:** Stav v LluPatientPick a v patientStatus služby.

**Postup:** Unknown je výchozí/neověřený stav; ok vybraný záznam; multiple bez volby selectionRequired; zmizelý uložený missing; chybějící explicitní notFound; prázdný seznam noConnections.

**Účinky:** Samotná enum neprovádí IO.

**Chyby a meze:** Není to serverové patient_status String ani validita tokenu. Část chyb ponechává předchozí patientStatus; starý stav nemusí být důkazem právě dokončeného dotazu.

**Skutečné vazby:** pickLluConnection, fetchConnections, _pripojit, lluSpustitPollerPoStartu, SettingsCubit a Libre warning UI.

**Čas a souběh:** Stav patří instanci a posledním změnám, nemá timestamp nebo TTL.

<a id="symbol-dd43edf506982f09"></a>
## LluPatientOption

`SYMBOL-dd43edf506982f09` · `class` · inventurní zdrojové řádky 1726–1764 · skutečná deklarace ř. 1728

```dart
class LluPatientOption
```

**Účel:** Přenáší jednu volbu člověka do dialogu.

**Vstupy:** patientId, initials, displayName; dvě factory pro Abbott connection a serverový error seznam.

**Výstup:** Final pole a label s prioritou celého displayName.

**Postup:** fromConnection skládá jméno i iniciály, fromServer pouze ID/iniciály; label dává jméno, pokud není prázdné.

**Účinky:** Pouze paměťový model, sám nic neodesílá ani neukládá.

**Chyby a meze:** @immutable nevaliduje neprázdné ID. Celé jméno zůstává v modelu a ve službě se samostatně objevují log řádky; model není globální anonymizační mechanismus.

**Skutečné vazby:** fetchConnections vytváří patientOptions; showLluPatientChoiceDialog ukazuje p.label a při jménu i iniciály.

**Čas a souběh:** Bez časové expirace nebo vlastníka účtu; caller drží seznam pro konkrétní výběr.

<a id="symbol-2131e9e2bb5fc973"></a>
## LluPatientOption.new

`SYMBOL-2131e9e2bb5fc973` · `constructor` · inventurní zdrojové řádky 1729–1733 · skutečná deklarace ř. 1729

```dart
const LluPatientOption({
    required this.patientId,
    required this.initials,
    this.displayName = '',
  })
```

**Účel:** Sestaví jednu volbu bez parsování mapy.

**Vstupy:** required patientId a initials; displayName default prázdný text.

**Výstup:** const-kompatibilní LluPatientOption.

**Postup:** Přiřadí tři String pole bez trim nebo kontroly.

**Účinky:** Pouze alokace.

**Chyby a meze:** Povolí i prázdné ID či iniciály; následný label jen řeší zobrazení, nikoli validitu volby.

**Skutečné vazby:** Obě factory fromConnection/fromServer a samostatní konstruktéři v source testech.

**Čas a souběh:** Bez času, IO a změny přihlášení.

<a id="symbol-cad310fa22edec44"></a>
## LluPatientOption.fromConnection

`SYMBOL-cad310fa22edec44` · `constructor` · inventurní zdrojové řádky 1735–1744 · skutečná deklarace ř. 1736

```dart
factory LluPatientOption.fromConnection(Map<String, dynamic> c)
```

**Účel:** Převede Abbott connection na místní jmennou volbu.

**Vstupy:** Map<String, dynamic> c s patientId, firstName, lastName.

**Výstup:** LluPatientOption; chybějící ID prázdné, jména trimovaná, iniciály přes lluInitials.

**Postup:** Vezme toString jmen s fallback prázdno, trim; displayName spojí neprázdné first/last mezerou.

**Účinky:** Nový model; neukládá výběr ani zrcadlo.

**Chyby a meze:** Neověřuje ID a neodstraňuje interní whitespace ve jméně. Produkční patientOptions filtr vynechá emptyID před voláním, ale samostatná factory tuto podmínku nemá.

**Skutečné vazby:** fetchConnections sestavuje seznam v pořadí Abbott odpovědi; callback where vybírá neprázdné části jména.

**Čas a souběh:** Synchronní projekce přijaté mapy, žádný nový čas nebo síť.

<a id="symbol-c3418f6b62c46b9c"></a>
## LluPatientOption.fromConnection.@where:1

`SYMBOL-c3418f6b62c46b9c` · `callback` · inventurní zdrojové řádky 1742–1742 · skutečná deklarace ř. 1742

```dart
(s)
```

Stabilní role: `llu.patient.display-name.nonempty`.

**Účel:** Zachová neprázdné části celého jména.

**Vstupy:** String s z dvou již trimovaných jmen.

**Výstup:** bool s.isNotEmpty.

**Postup:** Nevyhodnocuje ID ani formát jména, pouze délku řetězce.

**Účinky:** Sám bez efektů; okolní where/join sestaví displayName.

**Chyby a meze:** Nevaliduje osobu, anonymitu ani oprávnění sledování.

**Skutečné vazby:** fromConnection; stabilní role llu.patient.display-name.nonempty.

**Čas a souběh:** Synchronní callback bez uloženého stavu.

<a id="symbol-b65c69a968afcc4d"></a>
## LluPatientOption.fromServer

`SYMBOL-b65c69a968afcc4d` · `constructor` · inventurní zdrojové řádky 1746–1751 · skutečná deklarace ř. 1747

```dart
factory LluPatientOption.fromServer(Map<String, dynamic> p)
```

**Účel:** Převede stručnou položku serverového seznamu lidí na místní volbu.

**Vstupy:** Map p s patient_id a initials.

**Výstup:** LluPatientOption s ID toString nebo prázdno, initials toString nebo ?, displayName default prázdno.

**Postup:** Jednovýrazově zavolá konstruktor; data od serveru nepřevádí na celé jméno.

**Účinky:** Pouze nový objekt.

**Chyby a meze:** Nevaliduje typ nebo neprázdnost textu a nečte případné jméno. Přímý produkční caller této factory nebyl při hledání nalezen; služba serverError seznam sama nepřeklopí na patientOptions.

**Skutečné vazby:** Veřejná factory pro kontrakt serverových chyb; aktuální místní UI čerpá pacienty především z connectWithResult/Abbott connections.

**Čas a souběh:** Bez času nebo IO.

<a id="symbol-25a9c2e6ec922f28"></a>
## LluPatientOption.label

`SYMBOL-25a9c2e6ec922f28` · `getter` · inventurní zdrojové řádky 1762–1763 · skutečná deklarace ř. 1763

```dart
String get label
```

**Účel:** Vybere text pro řádek volby člověka.

**Vstupy:** displayName a initials instance.

**Výstup:** Neprázdný displayName, jinak initials.

**Postup:** Pouze isNotEmpty ternární větev; další maskování se neprovádí.

**Účinky:** Čistý getter.

**Chyby a meze:** Whitespace-only jméno z přímého konstruktoru je neprázdné. Nezajišťuje jedinečný popisek dvou lidí ani anonymizaci.

**Skutečné vazby:** LluPatientChoiceDialog title Text(p.label); subtitle může zvlášť zobrazit iniciály.

**Čas a souběh:** Bez času, řazení či vedlejšího výběru.

<a id="symbol-19428f56bb90c518"></a>
## lluInitials

`SYMBOL-19428f56bb90c518` · `function` · inventurní zdrojové řádky 1766–1773 · skutečná deklarace ř. 1767

```dart
String lluInitials(String firstName, String lastName)
```

**Účel:** Složí z dodaného jména a příjmení stručné iniciály.

**Vstupy:** firstName a lastName jako String.

**Výstup:** První trimovaný znak každé neprázdné části velkým písmem s tečkou, spojený mezerou; při obou prázdných ?.

**Postup:** Každé jméno trimuje, vezme index 0, toUpperCase a doplní tečku.

**Účinky:** Pouze nový řetězec.

**Chyby a meze:** Pracuje s prvním Dart String code unit, nikoli celým grapheme; není validace totožnosti ani záruka jedinečných iniciál.

**Skutečné vazby:** LluPatientOption.fromConnection; server má vlastní nezávislou tvorbu iniciál.

**Čas a souběh:** Synchronní čistá funkce bez účtu či hodin.

<a id="symbol-cee523e7db396295"></a>
## LluPatientPick

`SYMBOL-cee523e7db396295` · `class` · inventurní zdrojové řádky 1775–1784 · skutečná deklarace ř. 1777

```dart
class LluPatientPick
```

**Účel:** Nese výsledek čistého výběru a případnou původní mapu connection.

**Vstupy:** status:LluPatientStatus a nullable connection z konstruktoru.

**Výstup:** Dvě final pole; connection je obvykle jen u ok.

**Postup:** Sama nemá další logiku nebo IO; výběr provádí pickLluConnection.

**Účinky:** Uchovává původní Map odkaz bez kopie.

**Chyby a meze:** Anotace immutable nečiní předanou mapu hluboce neměnnou a nevynucuje vazbu ok↔nonnullconnection.

**Skutečné vazby:** pickLluConnection vytvoří, fetchConnections následně čte pick.status a pick.connection!.

**Čas a souběh:** Bez času; obsah může odpovídat pouze konkrétní odpovědi calleru.

<a id="symbol-8fd8a80afdd24449"></a>
## LluPatientPick.new

`SYMBOL-8fd8a80afdd24449` · `constructor` · inventurní zdrojové řádky 1778–1778 · skutečná deklarace ř. 1778

```dart
const LluPatientPick(this.status, [this.connection])
```

**Účel:** Sestaví konkrétní výsledek selekce.

**Vstupy:** Povinný poziční status a nepovinná nullable connection.

**Výstup:** const-kompatibilní LluPatientPick.

**Postup:** Přímo přiřadí pole bez kontrol.

**Účinky:** Pouze alokace či const hodnota.

**Chyby a meze:** Přímý caller může vytvořit ok bez mapy nebo chybový status s mapou; produkční selector běžně tuto nekonzistenci nevytváří.

**Skutečné vazby:** pickLluConnection vrací stavy a vybranou původní connection.

**Čas a souběh:** Synchronní bez IO a epoch kontroly.

<a id="symbol-af5e74c10752cf41"></a>
## pickLluConnection

`SYMBOL-af5e74c10752cf41` · `function` · inventurní zdrojové řádky 1786–1823 · skutečná deklarace ř. 1792

```dart
LluPatientPick pickLluConnection(
  List<Map<String, dynamic>> connections, {
  String? explicitPatientId,
  String? storedPatientId,
})
```

**Účel:** Vybere jediný přípustný connection z explicitní, uložené nebo jediné dostupné volby.

**Vstupy:** List<Map<String, dynamic>> connections; optional explicitPatientId, storedPatientId.

**Výstup:** LluPatientPick ok+původnímapa, nebo noConnections/notFound/missing/selectionRequired bez mapy.

**Postup:** Prázdný seznam má přednost noConnections. Neprázdné explicitní ID hledá jako první a při nenalezení notFound; jinak neprázdné storedID a missing; bez obou jeden záznam automaticky, více vyžaduje výběr.

**Účinky:** Čistá funkce; nic nepřepisuje ani nepersistuje.

**Chyby a meze:** ID netrimuje a nevaliduje. Jediná mapa může mít chybějící/prázdným patientId a přesto dostat ok; filtrované patientOptions a úplný seznam connection jsou rozdílné množiny. Při duplicitním ID vítězí první.

**Skutečné vazby:** fetchConnections; oddělit od serverového selectoru a od UI potvrzení/persistování.

**Čas a souběh:** Pořadí seznamu neovlivní nalezení jedinečného uloženého ID; při duplicitách ano. Žádná síť, prefs nebo účetní generace.

<a id="symbol-c68830909117c420"></a>
## pickLluConnection.find

`SYMBOL-c68830909117c420` · `function` · inventurní zdrojové řádky 1800–1805 · skutečná deklarace ř. 1800

```dart
Map<String, dynamic>? find(String id)
```

**Účel:** Najde první connection se shodným převedeným patientId.

**Vstupy:** String id a uzavřený seznam connections.

**Výstup:** Původní Map nebo null.

**Postup:** Lineárně porovnává c[patientId]?.toString()==id, končí prvním úspěchem.

**Účinky:** Pouze čtení vstupních map.

**Chyby a meze:** Neřeší duplicity, whitespace, prázdnost ani typ původního ID mimo toString.

**Skutečné vazby:** Lokálně explicitní a uložená větev pickLluConnection.

**Čas a souběh:** Synchronní průchod v původním pořadí, bez změn voleb.

<a id="symbol-1ad5f560e0f545f3"></a>
## lluSpustitPollerPoStartu

`SYMBOL-1ad5f560e0f545f3` · `function` · inventurní zdrojové řádky 1825–1836 · skutečná deklarace ř. 1832

```dart
bool lluSpustitPollerPoStartu({
  required bool maSpojeni,
  required LluPatientStatus stav,
})
```

**Účel:** Určí startup podmínku timeru i pro návrat zmizelého uloženého člověka.

**Vstupy:** required maSpojeni:bool a stav:LluPatientStatus.

**Výstup:** true při maSpojeni nebo stav==missing, jinak false.

**Postup:** Pouhé OR; ostatní stavy samy poller nepovolují, ale při maSpojeni=true už výsledek=true bez ohledu na stav.

**Účinky:** Sám timer nezakládá.

**Chyby a meze:** Nekontroluje login, session, platnost ID nebo chybějícího člověka. Není to přímý pětiminutový scheduler; recheck je až v _pollAndSave.

**Skutečné vazby:** injection startup po login/fetchConnections a caller rozhodnutí o stále stejných uložených údajích.

**Čas a souběh:** Synchronní rozhodnutí při startu; samotný poller tiká60s a absence connection má vlastní 5min throttle.

<a id="symbol-cdce2615858ad1e1"></a>
## LluConnectOutcome

`SYMBOL-cdce2615858ad1e1` · `enum` · inventurní zdrojové řádky 1838–1850 · skutečná deklarace ř. 1839

```dart
enum LluConnectOutcome
```

**Účel:** Rozlišuje výsledek výslovného připojení telefonní LLU cesty.

**Vstupy:** connected, loginFailed, noConnections, selectionRequired, patientNotFound, error, accountChanged.

**Výstup:** Enum v LluConnectResult.

**Postup:** _pripojit mapuje login a výběr člověka; novější epochu i změnu účetní generace hlásí stejným accountChanged.

**Účinky:** Bez vlastní IO.

**Chyby a meze:** connected může nést serverError nebo přeskočený server push; není důkaz serverového sběru nebo nového bodu. accountChanged nemusí znamenat jiný user_id, může jít o novější akci stejné relace.

**Skutečné vazby:** connectWithResult, SettingsCubit, WizardCubit a _chooseAndConnect.

**Čas a souběh:** Výsledek jedné operace, bez vlastního časového razítka.

<a id="symbol-01b0aadf90f3efb3"></a>
## LluConnectResult

`SYMBOL-01b0aadf90f3efb3` · `class` · inventurní zdrojové řádky 1852–1878 · skutečná deklarace ř. 1853

```dart
class LluConnectResult
```

**Účel:** Přenáší výsledek připojení společně se seznamem voleb a oddělenou serverovou chybou.

**Vstupy:** outcome, patients, message, serverError.

**Výstup:** Model se čtyřmi final poli a gettery ok/needsPatientChoice.

**Postup:** Neprovádí připojení; souhrn stavů vytvoří _pripojit nebo přerušovací helpery.

**Účinky:** Uchová seznam, bez defenzivní kopie.

**Chyby a meze:** Final list odkaz není hluboká neměnnost. Žádná validace souladu outcome a errors; serverError neovlivňuje ok.

**Skutečné vazby:** SettingsCubit.lluLogin a WizardCubit rozhodují o volbě, ukládání údajů a zobrazení stavu; connect vrací pouze ok.

**Čas a souběh:** Bez času nebo automatického zneplatnění; caller musí řešit aktuálnost výsledku.

<a id="symbol-bb6b36ff148caf4b"></a>
## LluConnectResult.new

`SYMBOL-bb6b36ff148caf4b` · `constructor` · inventurní zdrojové řádky 1854–1859 · skutečná deklarace ř. 1854

```dart
const LluConnectResult({
    required this.outcome,
    this.patients = const <LluPatientOption>[],
    this.message,
    this.serverError,
  })
```

**Účel:** Sestaví výsledek LLU connect včetně optional diagnostiky.

**Vstupy:** required outcome; patients default const prázdný seznam, message/serverError null.

**Výstup:** const-kompatibilní LluConnectResult.

**Postup:** Přiřadí čtyři argumenty bez transformace.

**Účinky:** Pouze datový objekt.

**Chyby a meze:** Nevynucuje neprázdné patients při potřebě volby ani nepřítomnost serverError při connected.

**Skutečné vazby:** _pripojit, accountChanged helpery a cubit caller chyby.

**Čas a souběh:** Synchronní konstrukce bez IO.

<a id="symbol-db5904e3d7eb3a23"></a>
## LluConnectResult.ok

`SYMBOL-db5904e3d7eb3a23` · `getter` · inventurní zdrojové řádky 1872–1872 · skutečná deklarace ř. 1872

```dart
bool get ok
```

**Účel:** Poskytne kompatibilní úspěch telefonního připojení.

**Vstupy:** Vlastní outcome.

**Výstup:** bool outcome==connected.

**Postup:** Nekontroluje žádné jiné pole ani aktuální stav služby.

**Účinky:** Čistý getter.

**Chyby a meze:** true neznamená server push bez chyby, platný příští fetch nebo dostupnost všech dat.

**Skutečné vazby:** connect wrapper, SettingsCubit.lluLogin, WizardCubit.lluLogin.

**Čas a souběh:** Bez čerstvosti či epoch ověření; hodnotí uložený výsledek.

<a id="symbol-2139d7e15ed7a96e"></a>
## LluConnectResult.needsPatientChoice

`SYMBOL-2139d7e15ed7a96e` · `getter` · inventurní zdrojové řádky 1874–1877 · skutečná deklarace ř. 1875

```dart
bool get needsPatientChoice
```

**Účel:** Určí, zda caller má vyžádat nebo zopakovat výběr člověka.

**Vstupy:** outcome.

**Výstup:** true pro selectionRequired nebo patientNotFound.

**Postup:** OR dvou enum porovnání; pro noConnections, error a accountChanged false.

**Účinky:** Čistý getter.

**Chyby a meze:** Sám neotevře dialog, neověřuje seznam patients a neřeší serverError typu LLU_MULTIPLE_PATIENTS.

**Skutečné vazby:** SettingsCubit drží pending údaje; Wizard a _chooseAndConnect opakují connect po konkrétní volbě.

**Čas a souběh:** Synchronní rozhodnutí bez vlastní smyčky nebo IO.

<a id="symbol-407d6902ec01b409"></a>
## lluServerErrorCode

`SYMBOL-407d6902ec01b409` · `function` · inventurní zdrojové řádky 1880–1903 · skutečná deklarace ř. 1884

```dart
String? lluServerErrorCode(Object? body)
```

**Účel:** Rozpozná strojový error kód v přímé nebo detail obálce serverové chyby.

**Vstupy:** Object? body, případně JSON string.

**Výstup:** Neprázdný String error z kořene, jinak z detail Map, jinak null.

**Postup:** String nejprve jsonDecode s catch. U Map má přednost root error; poté detail.error. Ostatní tvary ignoruje.

**Účinky:** Pouze parsování v paměti.

**Chyby a meze:** Text netrimuje, takže whitespace-onlyerror je neprázdný. Nerozhoduje podle HTTPstatus, nevaliduje známé kódy a neparsuje patients seznam.

**Skutečné vazby:** _pushCredentialsToServer při DioException; obecné 422 se bez takového pole nestává chybou výběru člověka.

**Čas a souběh:** Synchronní bez účtu, epochy nebo uloženého stavu.

<a id="symbol-3ab5a910fd1d60f7"></a>
## activeCgmUserId

`SYMBOL-3ab5a910fd1d60f7` · `function` · inventurní zdrojové řádky 1918–1929 · skutečná deklarace ř. 1920

```dart
int activeCgmUserId(AccountScope? scope)
```

**Účel:** Dodá synchronní user_id pro lokální CGM insert z explicitního nebo DI scope.

**Vstupy:** AccountScope? scope.

**Výstup:** scope.userId, pak GetIt AccountScope.userId, jinak fallback 1.

**Postup:** Explicitní scope se čte přímo; DI vyhledání je v try/catch a neúspěch vrací 1.

**Účinky:** Čte pouze paměťový scope/registraci GetIt; nečte prefs nebo token sám.

**Chyby a meze:** Fallback není důkaz přihlášeného uživatele. Explicitní scope getter není obalen zdejším catch. Řízení session/generace je v calleru.

**Skutečné vazby:** LibreLinkUpService._activeUserId a také DexcomShareService lokální zápis.

**Čas a souběh:** Žádný zachycený snapshot; id se čte až při konkrétním volání, proto caller před insertem kontroluje generaci.

<a id="symbol-1d2bdf47319bbf3e"></a>
## ForegroundAlarmDecision

`SYMBOL-1d2bdf47319bbf3e` · `class` · inventurní zdrojové řádky 1931–1948 · skutečná deklarace ř. 1933

```dart
class ForegroundAlarmDecision
```

**Účel:** Nese oddělené rozhodnutí, zda konkrétní foreground poller smí předat bod alarmové cestě a s jakým trendem.

**Vstupy:** drives:bool, selection:CgmAlarmSelection a optional trend:double?.

**Výstup:** Final pole drives, selection, trend; bez vlastního alarmování.

**Postup:** Výsledky sestaví decide na základě sdíleného selectoru a trendové řady pollerova zdroje.

**Účinky:** Pouze paměťový datový objekt.

**Chyby a meze:** Neznamená skutečně doručenou notifikaci ani klinické posouzení hodnoty. Přímý konstruktor může vytvořit nekonzistentní drives/selection.

**Skutečné vazby:** ForegroundCgmAlarm.decide/evaluate; Libre a Dexcom pollery čtou drives/trend a až potom volají své alarmSink.

**Čas a souběh:** Neobsahuje timestamp rozhodnutí nebo účetní epochu; caller po await evaluate kontroluje aktuálnost své práce.

<a id="symbol-287b27b6602a9221"></a>
## ForegroundAlarmDecision.new

`SYMBOL-287b27b6602a9221` · `constructor` · inventurní zdrojové řádky 1934–1938 · skutečná deklarace ř. 1934

```dart
const ForegroundAlarmDecision({
    required this.drives,
    required this.selection,
    this.trend,
  })
```

**Účel:** Sestaví návratový model pro jeden alarmový pokus.

**Vstupy:** required drives a selection; trend default null.

**Výstup:** const-kompatibilní ForegroundAlarmDecision.

**Postup:** Přiřadí tři pole bez ověření shody zdroje nebo trendu.

**Účinky:** Pouze alokace.

**Chyby a meze:** Neověřuje konečnost trendu ani vztah drives k výběru. Decide odvozuje drives pomocí selectoru, ale ani následná trendová delegace neobsahuje obecnou kontrolu konečnosti.

**Skutečné vazby:** decide vrací při potlačení drives=false bez trendu, jinak drives=true s výsledkem trendFromSeries.

**Čas a souběh:** Synchronní konstrukce bez IO nebo hodin.

<a id="symbol-dd481332b4455e8d"></a>
## ForegroundCgmAlarm

`SYMBOL-dd481332b4455e8d` · `class` · inventurní zdrojové řádky 1950–2065 · skutečná deklarace ř. 1958

```dart
class ForegroundCgmAlarm
```

**Účel:** Sdílí adaptaci dat pro alarmy z Libre a Dexcom foreground pollerů.

**Vstupy:** Statické decide, trendFromSeries, evaluate a limit maxTrendPoints 40.

**Výstup:** ForegroundAlarmDecision; instanční použití se soukromým konstruktorem nepředpokládá.

**Postup:** Decide skládá aktuální bod před ostatní, delegate source výběru a trendu. Evaluate doplní lokální DAO a preference; trendFromSeries ořízne vlastní řadu u kotvy.

**Účinky:** Evaluate čte DAO/prefs; ostatní výpočty jsou paměťové. Žádná tato metoda sama neplánuje nebo nedoručuje notifikaci.

**Chyby a meze:** Není druhý algoritmus priorit či sklonu. Nezajišťuje účetní guard; read failures volí fallback a výsledek nemusí znamenat správnost měření.

**Skutečné vazby:** LibreLinkUpService._pollAndSave i DexcomShareService používají evaluate; sdílená politika je v CgmSourceSelector a trendRateForAlarm.

**Čas a souběh:** Limit 40 je počet bodů po anchoru, nikoli 40 minut. Hodiny jsou optional parametrem, jen evaluate defaultuje now až po svých await.

<a id="symbol-f0c9a5c0a4af41e1"></a>
## ForegroundCgmAlarm._

`SYMBOL-f0c9a5c0a4af41e1` · `constructor` · inventurní zdrojové řádky 1961–1961 · skutečná deklarace ř. 1959

```dart
const ForegroundCgmAlarm._()
```

**Účel:** Uzavírá instancování statické pomocné třídy mimo její knihovnu.

**Vstupy:** Bez argumentů.

**Výstup:** Privátní const konstruktor instance bez polí.

**Postup:** Prázdné tělo, žádná inicializace služeb.

**Účinky:** Případná alokace bez IO.

**Chyby a meze:** Nevytváří singleton ani runtime ochranu; statické metody se používají přímo.

**Skutečné vazby:** V aktuálních produkčních zdrojích nebyl přímý caller konstruktoru nalezen.

**Čas a souběh:** Bez času, souběhu nebo lifecycle.

<a id="symbol-311fbd8c3153a30f"></a>
## ForegroundCgmAlarm.decide

`SYMBOL-311fbd8c3153a30f` · `method` · inventurní zdrojové řádky 1964–1999 · skutečná deklarace ř. 1965

```dart
static ForegroundAlarmDecision decide({
    required String pollerSourceId,
    required String pollerSourceValue,
    required double readingValue,
    required DateTime readingTimestamp,
    Iterable<CgmRowLike> recentRows = const <CgmRowLike>[],
    CgmSourcePreference preference = CgmSourcePreference.defaults,
    DateTime? now,
  })
```

**Účel:** Rozhodne pro konkrétní poller pomocí stejného source selectoru jako ostatní alarmové cesty.

**Vstupy:** pollerSourceId, pollerSourceValue, readingValue, readingTimestamp; optional recentRows, preference defaults a now.

**Výstup:** ForegroundAlarmDecision drives=false+výběr při nepovoleném zdroji, jinak drives=true a optional trend.

**Postup:** Přidá právě stažený bod jako první CgmRowLike, pak recentRows. Zavolá selectForAlarm; drivesAlarm určí právo polleru. Při true počítá trend ze selection.seriesFor(pollerSourceId) u readingTimestamp.

**Účinky:** Pouze nové lokální seznamy/modely; bez IO nebo alarmSink.

**Chyby a meze:** Sama nevaliduje měření ani řadu. drivesAlarm při selection.sourceId=null vrací true, proto drives=true není univerzální potvrzení známého/čerstvého zdroje. V režimu bez konkrétní priority mohou alarmovat oba čerstvé známé zdroje; label výběru není vždy zdroj právě vyhodnocovaného polleru.

**Skutečné vazby:** evaluate; source selector má vlastní již dokumentovanou politiku 15min/fallback/2min budoucnosti a source dedup. Netvoří novou kopii této politiky.

**Čas a souběh:** Synchronní; optionalnow předává selectoru. Čerstvý bod první určuje přednost při jeho kolizi se stejným zdrojem/razítkem v následné source řadě.

<a id="symbol-38eb09fa43f8b8fe"></a>
## ForegroundCgmAlarm.trendFromSeries

`SYMBOL-38eb09fa43f8b8fe` · `method` · inventurní zdrojové řádky 2001–2017 · skutečná deklarace ř. 2003

```dart
static double? trendFromSeries(List<CgmRowLike> series, DateTime anchor)
```

**Účel:** Vybere nejvýše 40bodovou část pollerovy řady od konkrétního anchoru a deleguje výpočet alarmového trendu.

**Vstupy:** List\<CgmRowLike> series předpokládaný newest-first a DateTime anchor.

**Výstup:** double? od trendRateForAlarm; null při nenalezené kotvě nebo méně než 2 zbylých bodech.

**Postup:** Najde první timestamp<=anchor; end=min(length, start+40). V původním pořadí vytvoří times/values a zavolá sdílený trendRateForAlarm.

**Účinky:** Lokální dva seznamy, bez IO.

**Chyby a meze:** Sama netřídí, nededuplikuje ani neověřuje konečnost či stáří bodů. Minimum 2 bodů zde nezaručuje nenull trend; sdílený výpočet může odmítnout intervaly. Čtyřicet je cap bodů, ne pevné časové okno.

**Skutečné vazby:** decide s seriesFor konkrétního polleru; trendRateForAlarm obsahuje jednotný výpočet a starší dvoubodovou fallback pojistku.

**Čas a souběh:** Anchor se porovnává jako DateTime okamžik včetně rovnosti; žádný now nebo účetní guard.

<a id="symbol-fda9b5f3ed314e7e"></a>
## ForegroundCgmAlarm.trendFromSeries.@indexWhere:1

`SYMBOL-fda9b5f3ed314e7e` · `callback` · inventurní zdrojové řádky 2004–2004 · skutečná deklarace ř. 2004

```dart
(r)
```

Stabilní role: `cgm.foreground.trend.anchor-start`.

**Účel:** Najde první bod, který není novější než anchor.

**Vstupy:** CgmRowLike r a uzavřený anchor.

**Výstup:** bool !r.timestamp.isAfter(anchor).

**Postup:** Povolí rovnost a starší okamžiky; List.indexWhere končí první shodou.

**Účinky:** Callback pouze čte, okolí určí index začátku.

**Chyby a meze:** Nekontroluje monotonicitu celého seznamu nebo pozdější body. U neuspořádané řady samotný predicate správné okno nezaručí.

**Skutečné vazby:** trendFromSeries; stabilní role cgm.foreground.trend.anchor-start.

**Čas a souběh:** Synchronní porovnání bez časové tolerance nebo aktuálních hodin.

<a id="symbol-2d346922beef653d"></a>
## ForegroundCgmAlarm.evaluate

`SYMBOL-2d346922beef653d` · `method` · inventurní zdrojové řádky 2019–2064 · skutečná deklarace ř. 2023

```dart
static Future<ForegroundAlarmDecision> evaluate({
    required String pollerSourceId,
    required String pollerSourceValue,
    required double readingValue,
    required DateTime readingTimestamp,
    Iterable<CgmRowLike> inMemoryRows = const <CgmRowLike>[],
    GlucoseReadingDao? dao,
    DateTime? now,
  })
```

**Účel:** Doplní foreground bod o dostupné DB kandidáty a uživatelskou prioritu pro sdílené decide.

**Vstupy:** Povinná identita polleru/hodnota/čas; optional inMemoryRows, dao a now.

**Výstup:** Future\<ForegroundAlarmDecision>.

**Postup:** Při dao čte getRecentForArbitration a z řádků kopíruje source, value, timestamp, isCalibration. Chyba této části dá prázdné dbRows. Odděleně load preference s fallback defaults. Do decide předá nejdříve inMemoryRows, pak dbRows; aktuální bod vloží decide ještě před ně.

**Účinky:** Read-only dotaz DAO a preference čtení, alokace seznamů.

**Chyby a meze:** DAO default má 45minutový lookback, 200 řádků, isDeleted=false, newest-first; není to limit 40 pro každou síťovou odpověď. Bez DAO či při chybě lze rozhodovat z pollerových dat. Catch neobaluje závěrečný decide ani vnější iteraci dodaného inMemoryRows. Účetní generaci musí hlídat caller.

**Skutečné vazby:** _pollAndSave v Libre a Dexcomu; obě cesty po await rozhodují, zda smějí volat alarmSink.

**Čas a souběh:** Async pořadí DAO→preference→decide; default now=DateTime.now až při závěrečném volání. Injektovaný now nemění vlastní skutečný čas DAO cutoffu.
