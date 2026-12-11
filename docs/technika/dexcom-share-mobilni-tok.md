# Dexcom Share v telefonu: datový tok a hranice stavu

[Technická příručka](README.md) · [Všech 45 jednotek služby](../reference/mobile/dexcom-share-sluzba.md) · [Obrazovka připojení](dexcom-senzor-a-pripojeni.md) · [Postup pro uživatele](../uzivatel/dexcom.md)

Vlastník: mobilní CGM. Platnost: přečtený zdroj služby a připojených míst 26. října 2026, nikoli nový průchod telefonu nebo ověření vzdáleného rozhraní Dexcom. Doložení sestavení, instalace a nasazení je v [matici vydání](../zmeny/vydani.md).

Telefon může stahovat hodnoty přímo z cloudu Dexcom Share. Oddělená serverová cesta může stahovat pro stejný účet GlucoBite, i když telefonní poller neběží. Telefonní služba proto rozlišuje svůj timer, cloudovou session, uložený příznak připojení a odpověď serveru. Jeden zelený příznak neprokazuje úspěch všech těchto cest.

Tato služba popisuje popředí. Oddělené [přímé čtení Share na pozadí](dexcom-prime-cteni-na-pozadi.md) používá statické rozhraní s vlastní session izolátu; HTTP klient _bgClient vlastní a předává BackgroundCgmService; sdílejí odklad loginu, ale mají odlišnou session, ukládání a návaznosti. Výpadek vlastního serveru a výpadek Share jsou různé stavy.

## Od připojení k hodnotě a alarmu

`configureDependencies` vytvoří singleton, předá místní DAO a autentizovaný backendový klient a doplní callbacky pro čtení, uložení a vymazání údajů. Po startu se uložená telefonní cesta obnovuje jen při příznaku připojení a neprázdných údajích. Přímá akce připojení volá connect, zatímco startovní cesta používá login a samostatně rozhodne o polleru.

```mermaid
flowchart TD
    UI["Připojení v telefonu"] --> LOGIN["Cloudový login; epocha relace"]
    LOGIN --> SAVE["Uložení přes callback; generace účtu"]
    SAVE --> POLL["Telefonní poll: ihned a každých 60 s"]
    SAVE --> BE["Best-effort předání vlastnímu backendu"]
    POLL --> SHARE["Dexcom Share latest values"]
    SHARE --> PARSE["Typy, převod Value a WT"]
    PARSE --> GUARD["Polling a generace účtu"]
    GUARD --> DB["Místní deduplikace a pending řádky"]
    DB --> STREAM["lastReading a stream; odlišná epocha bodu"]
    STREAM --> SELECT["Výběr alarmového zdroje a trendu"]
    SELECT --> SINK["Delegovaná alarmová akce, pokud drives=true"]
```

Přihlášení přijímá jméno nebo text ve tvaru UUID Account ID. UUID přeskočí první autentizační požadavek, ale stále musí projít druhým loginem a kontrolou neprázdného nenulového ID. Host se vybírá podle us/jp, jiný řetězec vede na OUS. Jde o implementovaný výběr adres, nikoli prohlášení, že se dokumentátor přihlásil nebo že služba výrobce tento postup právě přijímá.

Fetch požaduje minutes=1440 a maxCount=288; sám délku přijatého pole dodatečně nezkracuje. Ne-map prvky přeskočí. Value musí mít číselný typ, nejprve se ořízne přes toInt a potom dělí 18. Přijímaný filtr je 0,5–40 mmol/L včetně obou hran; není to osobní cílové pásmo ani potvrzení klinické validity měření. Chybný číselný typ může naopak ukončit zpracování celé odpovědi výjimkou, kterou safeFetch převede na prázdný výsledek s chybou.

WT parser získá milisekundy z první skupiny Date(...) nebo z čistého celého textu. Následuje celočíselné ms~/1000 s ořezem k nule a lokální DateTime téhož okamžiku na celé sekundy. Komentář o podlaze nepopisuje zápornou syntetickou hranu přesně. Parser nekontroluje budoucí datum ani úplné uzavření formátu. Zobrazení logu na dvě desetinná místa neznamená, že uloženou glykémii stejně zaokrouhluje.

Před zápisy poll ověřuje aktivní stav a generaci účtu a dotazuje se AccountSession. Deduplikace dotazu do DAO používá timestamp a source; insert má navíc deterministický localUuid=dexcom_{epochSeconds}, aktivní userId a syncStatus=pending. Chyba insertu sama neprokazuje kolizi a je logována; dotaz na existenci má odlišnou, zde netlumenou chybovou hranici. Bez DAO může paměťová emise i alarmové rozhodování pokračovat.

Stream a lastReading se mění před alarmovým rozhodnutím. Porovnání lastEmitted odmítá pouze stejnou epochu, nikoli všechny starší epochy. Stejný bod se po odmítnutém nebo neúspěšném alarmovém kroku touto cestou znovu nevynutí. ForegroundCgmAlarm načte dostupné DB body a preference, při jejich chybě použije body a defaulty podle svého kontraktu, vybere alarmový zdroj a trend z řady příslušného senzoru. Teprve drives=true dovolí zavolat alarmSink. Dokončení metody není důkaz doručení ani slyšitelnosti upozornění.

## Čtyři rozdílné stavy

| Údaj | Co skutečně znamená | Co jím nelze potvrdit |
| --- | --- | --- |
| isLoggedIn / isConnected | V paměti je sessionId odlišné od null a nulového UUID | Platná cloudová session právě teď, čerstvá glykémie, serverové stahování |
| isPolling | Existuje objekt Timer | Úspěšný tick, čerstvá data, doručený alarm; debugPollOnce může běžet bez Timeru |
| Uložený connected flag | Injection/UserSettings zachovávají záměr místního připojení | Stav serverového napojení ani výsledek posledního fetchu |
| fetchServerStatus | Null znamená neznámý výsledek; jinak DTO connected vychází z doslovného data.connected==true | Stav telefonního polleru; nesprávný typ nebo chybějící connected není samostatně validované celé schema |

## Přihlášení, souběh a opakování

Epocha se mění při explicitním connect, clearCredentials, disconnect a zahoditRelaciVPameti. Přihlášení kontroluje zachycenou epochu před mutací a po síťových await. Generace účtu GlucoBite je jiný čítač: poll a účetní backendový POST mají vlastní kontroly. Pouhé stopPolling epochu nezvýší a neruší odeslané HTTP.

Timer nespouští další tick až po dokončení předchozího. Pomalé operace se mohou překrýt a služba nemá mutex přes celý poll. Ani epocha přihlášení není obecným zrušením každého probíhajícího fetchu: safeFetch nemá stejný epochový guard a poll sám kontroluje polling/generaci, nikoli zachycenou epochu CGM relace. Proto zde nelze slíbit univerzální atomické přepnutí všech rozběhlých cloudových odpovědí.

Pokud starý fetch odpoví chybou až po novém připojení CGM, _safeFetch změní společný lastError a při chybě session také vymaže _sessionId ještě před datovým guardem pollu. Novější relace tak může být ovlivněna i tehdy, když by pozdější guard odmítl zápis dat. U starého úspěšného payloadu naopak stále musí projít aktivní polling, přihlášená relace GlucoBite, shodná generace a příslušné deduplikační či alarmové brány. Toto je podmíněná hranice kódu, nikoli záznam skutečného incidentu.

Auto-relogin během explicitního connectu nezačne. Po chybějících údajích vrátí false. Pětiminutový cooldown blokuje další pokus při rozdílu menším než 5 min; na přesné hraně je pokus povolen. Úspěch timestamp smaže. Odmítnutí s odpovědí a generic catch zakládají nový timestamp; Dio bez odpovědi nezaloží nový cooldown. Čtení provideru ale probíhá před tímto try/catch a jeho chyba může propagovat. Poll může obnovit session před prvním fetch a navíc po null výsledku provést jeden relogin a jeden opakovaný fetch; není tu neomezená retry smyčka.

## Zastavení telefonu a odpojení serveru

| Operace | Telefon a paměť | Uložené místní údaje | Server |
| --- | --- | --- | --- |
| stopPolling | Zakáže guard a zruší Timer; relaci si ponechá | Nemění | Nekontaktuje |
| zahoditRelaciVPameti | Nová epocha, stop a reset; lastError ponechá | Nemění | Nekontaktuje |
| clearCredentials | Nová epocha, stop a reset včetně lastError | Best-effort cleaner | Záměrně nekontaktuje |
| disconnect | Nová epocha, stop a reset | Best-effort cleaner | Pokusí se o DELETE, ale návrat je void |
| stopServerConnection | Nemění telefonní poller | Nemění | DELETE právě přihlášeného účtu; 404 znamená splněný cíl akce |
| dispose | Stop a close obou controllerů bez await | Nemění | Nekontaktuje |

Běžné odhlášení téhož účtu a skutečné přepnutí na jiný účet používají odlišný úklid. Automatické mazání serverového připojení předchozího účtu by po přepnutí mohlo pracovat s tokenem nového účtu; tato služba proto lokální clearCredentials nespojuje se serverovým DELETE. Dlaždice po akci znovu načítá status. Samotný log Odpojeno ani dokončený `Future<void>` neznamenají potvrzené vypnutí serveru.

<a id="parametry-jednotlivych-volani"></a>

## Parametry jednotlivých volání

Následujících 38 parametrů tvoří vstupní kontrakt, nikoli 38 dalších funkcí. Nullable a nepovinný parametr nejsou stejný pojem. Významná čísla mají uvedenou jednotku; skutečné přihlašovací hodnoty zde nejsou.

| Symbol a parametr | Typ | Povinnost; default | Význam a jednotka |
| --- | --- | --- | --- |
| `DexcomShareService.new.dio` | `Dio?` | nepovinný; null | Klient cloudu; při null vznikne vlastní klient s deklarovanými timeouty/hlavičkami. Předanému klientu se tento default nevynucuje. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.new.glucoseDao` | `GlucoseReadingDao?` | nepovinný; null | Místní ukládání a čtení pro deduplikaci/alarmovou arbitráž; null ponechá paměťovou cestu. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.new.serverDio` | `Dio?` | nepovinný; null | Autentizovaný klient backendu; null znamená nemožnost obsloužit server z této instance, nikoli vypnutý server. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.new.accountScope` | `AccountScope?` | nepovinný; null | Zdroj lokálního userId; null deleguje výběr na activeCgmUserId/GetIt a nakonec fallback. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.epochaPlati.zachycena` | `int` | povinný; bez defaultu | Dříve zachycený čítač explicitních změn CGM relace; ne čas ani generace účtu. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._log.msg` | `String` | povinný; bez defaultu | Text přidaný do paměťové historie, streamu a debug konzole; logger sám nesanitizuje obsah. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._hostForRegion.region` | `String` | povinný; bez defaultu | us a jp mají vlastní host, jiný řetězec vede na host OUS. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.login.username` | `String` | povinný; bez defaultu | Jméno nebo Account ID ve tvaru UUID; UUID tvar přeskočí první cloudový autentizační krok. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.login.password` | `String` | povinný; bez defaultu | Přihlašovací heslo předané loginu nebo backendu; sem se nesmí doplnit skutečná hodnota. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.login.region` | `String` | nepovinný; ous | Region pro výběr hostu: us/jp, ostatní vedou na OUS. Samotný helper nerozhoduje, kde byl účet založen. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.prihlasit.username` | `String` | povinný; bez defaultu | Jméno nebo Account ID ve tvaru UUID; UUID tvar přeskočí první cloudový autentizační krok. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.prihlasit.password` | `String` | povinný; bez defaultu | Přihlašovací heslo předané loginu nebo backendu; sem se nesmí doplnit skutečná hodnota. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.prihlasit.region` | `String` | nepovinný; ous | Region pro výběr hostu: us/jp, ostatní vedou na OUS. Samotný helper nerozhoduje, kde byl účet založen. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.prihlasit.epocha` | `int?` | nepovinný; null | Pokud je předaná, brání i přihlášení začatému až po dřívějším await callera; null zachytí současnou epochu při vstupu. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.prihlasit.priVypadkuSite` | `void Function()?` | nepovinný; null | Per-call oznámení DioException bez HTTP response po platné epochové kontrole. Nejde o sdílený stav služby. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.connect.username` | `String` | povinný; bez defaultu | Jméno nebo Account ID ve tvaru UUID; UUID tvar přeskočí první cloudový autentizační krok. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.connect.password` | `String` | povinný; bez defaultu | Přihlašovací heslo předané loginu nebo backendu; sem se nesmí doplnit skutečná hodnota. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.connect.region` | `String` | nepovinný; ous | Region pro výběr hostu: us/jp, ostatní vedou na OUS. Samotný helper nerozhoduje, kde byl účet založen. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService.connect.priPredbehnuti` | `void Function()?` | nepovinný; null | Per-call oznámení, že novější akce předběhla connect; nepřepisuje se tím lastError nové relace. Výjimka callbacku není lokálně tlumená. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pripojit.username` | `String` | povinný; bez defaultu | Jméno nebo Account ID ve tvaru UUID; UUID tvar přeskočí první cloudový autentizační krok. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pripojit.password` | `String` | povinný; bez defaultu | Přihlašovací heslo předané loginu nebo backendu; sem se nesmí doplnit skutečná hodnota. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pripojit.region` | `String` | povinný; bez defaultu | Region pro výběr hostu: us/jp, ostatní vedou na OUS. Samotný helper nerozhoduje, kde byl účet založen. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pripojit.priPredbehnuti` | `void Function()?` | nepovinný; null | Per-call oznámení, že novější akce předběhla connect; nepřepisuje se tím lastError nové relace. Výjimka callbacku není lokálně tlumená. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pushCredentialsToServer.username` | `String` | povinný; bez defaultu | Identifikátor předaný backendu beze změny. Tato metoda sama nerozpoznává UUID a neprovádí cloudový autentizační krok. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pushCredentialsToServer.password` | `String` | povinný; bez defaultu | Přihlašovací heslo předané loginu nebo backendu; sem se nesmí doplnit skutečná hodnota. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pushCredentialsToServer.region` | `String` | povinný; bez defaultu | Region pro výběr hostu: us/jp, ostatní vedou na OUS. Samotný helper nerozhoduje, kde byl účet založen. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._pushCredentialsToServer.generace` | `int?` | nepovinný; null | Zachycená generace účtu pro guard a Options.extra požadavku; null znamená neoznačenou větev. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._unquote.raw` | `String?` | povinný; bez defaultu | Syrová plain odpověď s případnou jednou obalovou dvojicí uvozovek; null zůstane null. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._isSessionError.status` | `int?` | povinný; bez defaultu | HTTP stav nebo null; 401 a prázdná 500 jsou explicitní větve. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._isSessionError.body` | `String` | povinný; bez defaultu | Text odpovědi pro trim a case-insensitive substringy sessionid; není parse JSON pole Code. Jednotka: bez fyzikální jednotky. |
| `DexcomShareService._parseWtMillis.wt` | `String?` | povinný; bez defaultu | WT text Date(...) nebo čisté celé číslo. Offset v Date suffixu se nepoužívá. Jednotka: milisekundy od Unix epochy, pokud se podaří parse. |
| `DexcomShareService.startPolling.@periodic:1._` | `Timer` | povinný; bez defaultu | Objekt časovače předaný knihovnou, který tělo ignoruje; callback zahájí _pollAndSave bez čekání na jeho Future. Jednotka: bez fyzikální jednotky. |
| `DexcomServerStatus.new.connected` | `bool` | povinný; bez defaultu | Backendové connected z doslovného true; není stav telefonního Timeru. Jednotka: bez fyzikální jednotky. |
| `DexcomServerStatus.new.region` | `String?` | nepovinný; null | Volitelný region z odpovědi backendu. Jednotka: bez fyzikální jednotky. |
| `DexcomServerStatus.new.lastSync` | `DateTime?` | nepovinný; null | Parsovaný čas last_sync, bez dalšího výpočtu čerstvosti. Jednotka: časový okamžik; podle zapsaného pásma odpovědi. |
| `_DexReading.new.timestamp` | `DateTime` | povinný; bez defaultu | Lokální DateTime téhož epochového okamžiku zaokrouhleného ořezem milisekund. Jednotka: časový okamžik. |
| `_DexReading.new.valueMmol` | `double` | povinný; bez defaultu | Převedená glykémie Value.toInt()/18, bez dodatečného zaokrouhlení této uložené hodnoty. Jednotka: mmol/L. |
| `_DexReading.new.epochSeconds` | `int` | povinný; bez defaultu | Celé sekundy ms ~/1000; určí deterministický klíč i porovnání nejnovějšího bodu. Jednotka: sekundy od Unix epochy. |

## Stavová pole a konstanty

Třicet devět deklarací níže není dalším seznamem funkcí. Paměťová reference na callback bezpečného úložiště sama není důkaz jeho úspěšného čtení nebo zápisu. Hosty a pevný identifikátor protokolu pocházejí z kódu; nečetly se skutečné účty, tokeny ani preference.

| Pole | Typ | Význam | Uložení a deklarovaný počátek |
| --- | --- | --- | --- |
| `DexcomShareService.alarmSourceId` | `const String` | Identita zdroje pro sdílenou alarmovou vrstvu. Jednotka: bez fyzikální jednotky. | statická deklarace; dexcom_share |
| `DexcomShareService._hostOus` | `const String` | Implementovaný host OUS. Jednotka: bez fyzikální jednotky. | statická deklarace; https://shareous1.dexcom.com |
| `DexcomShareService._hostUs` | `const String` | Implementovaný host US. Jednotka: bez fyzikální jednotky. | statická deklarace; https://share2.dexcom.com |
| `DexcomShareService._hostJp` | `const String` | Implementovaný host JP. Jednotka: bez fyzikální jednotky. | statická deklarace; https://share.dexcom.jp |
| `DexcomShareService._basePath` | `const String` | Společná cesta Dexcom služby. Jednotka: bez fyzikální jednotky. | statická deklarace; /ShareWebServices/Services |
| `DexcomShareService._applicationId` | `const String` | Pevný aplikační identifikátor veřejného protokolu; není přihlašovací heslo nebo uživatelův klíč. Jednotka: bez fyzikální jednotky. | statická deklarace; pevná veřejná protokolová hodnota ze zdroje |
| `DexcomShareService._invalidId` | `const String` | Nulové UUID klasifikované jako odmítnuté ID. Jednotka: bez fyzikální jednotky. | statická deklarace; 00000000-0000-0000-0000-000000000000 |
| `DexcomShareService._accountIdRe` | `static final RegExp` | Rozpoznání přesného UUID tvaru jména, bez trim samotné služby. Jednotka: bez fyzikální jednotky. | statická deklarace; regex 8-4-4-4-12 hex |
| `DexcomShareService._source` | `const String` | Zdrojová hodnota ukládaná do místní DB. Jednotka: bez fyzikální jednotky. | statická deklarace; dexcom_share |
| `DexcomShareService._defaultHeaders` | `const Map<String,String>` | JSON content/accept a protokolový User-Agent používaný vlastním Dio. Jednotka: bez fyzikální jednotky. | statická deklarace; deklarace hlaviček, žádné skutečné tokeny |
| `DexcomShareService._accountScope` | `AccountScope?` | Volitelný zdroj příslušnosti lokálního zápisu. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; konstruktor |
| `DexcomShareService.alarmSink` | `CgmAlarmSink` | Delegovaná alarmová akce; test může nahradit, dokumentátor ji nespouští. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; BackgroundCgmService.checkGlucoseAlarm |
| `DexcomShareService._dio` | `Dio` | Klient cloudu s měnitelnou baseUrl. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; injected nebo vlastní Dio |
| `DexcomShareService._glucoseDao` | `GlucoseReadingDao?` | Lokální DB accessor; chybějící dovoluje paměťovou cestu. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; konstruktor |
| `DexcomShareService._serverDio` | `Dio?` | Backendový klient vázaný na autentizaci okolí. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; konstruktor |
| `DexcomShareService._sessionId` | `String?` | Cloudová session; getter nekontroluje serverovou platnost. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService._username` | `String?` | Paměťové jméno pro relogin, nikoli jeho persistentní zdroj. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService._password` | `String?` | Paměťové heslo pro relogin; skutečná hodnota se při dokumentování nečte. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService._region` | `String` | Paměťově zvolený region. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; ous |
| `DexcomShareService._pollTimer` | `Timer?` | Existence určuje isPolling; neříká úspěch posledního ticku. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService._pollingActive` | `bool` | Synchronní write guard, který debugPollOnce zapíná i bez Timeru. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; false |
| `DexcomShareService._lastEmittedEpoch` | `int?` | Rovnost potlačí opakovanou emisi, není monotónní maximum všech minulých odpovědí. Jednotka: sekundy od Unix epochy. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService.credentialsProvider` | `Future<(String,String,String)?> Function()?` | Callback čtení uložených údajů, injection napojuje UserSettings. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService.credentialsSaver` | `Future<void> Function(String,String,String)?` | Callback uložení username/password/region a connected flagu v injection. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService.credentialsCleaner` | `Future<void> Function()?` | Callback vymazání uložených lokálních údajů a flagu. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService._lastFailedRelogin` | `DateTime?` | Počátek čekacího okna po neúspěchu, nikoli každé expiraci session. Jednotka: časový okamžik. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService._epocha` | `EpochaRelaceCgm` | Čítač explicitních akcí connect/clear/disconnect/drop; stopPolling jej nemění. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; nová instance, hodnota 0 |
| `DexcomShareService._pripojeniBezi` | `int` | Počet probíhajících explicitních connect, blokuje vstup auto-reloginu. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; 0 |
| `DexcomShareService._glucoseController` | `StreamController<GlucoseReading>` | Broadcast bez replay poslední hodnoty. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; broadcast |
| `DexcomShareService._logController` | `StreamController<String>` | Broadcast diagnostických zpráv bez replay historie. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; broadcast |
| `DexcomShareService.logHistory` | `List<String>` | Úplný paměťový seznam vlastních logů bez stropu. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; prázdný seznam |
| `DexcomShareService.lastReading` | `GlucoseReading?` | Poslední emitovaný bod, nikoli nutně časově největší bod za celý život služby. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomShareService.lastError` | `String?` | Paměťový popis chyby; úspěšný fetch jej sám nemaže. Detail Dexcomu ho v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) v řádku Poslední chyba převádí na větu pro člověka (`DexcomChybaText`); samotná hodnota se nemění. Jednotka: bez fyzikální jednotky. | paměť instance, není samotné trvalé úložiště; null |
| `DexcomServerStatus.connected` | `bool` | Doslovně přečtený backendový stav. Jednotka: bez fyzikální jednotky. | final pole DTO; předáno konstruktorem |
| `DexcomServerStatus.region` | `String?` | Region odpovědi. Jednotka: bez fyzikální jednotky. | final pole DTO; předáno konstruktorem |
| `DexcomServerStatus.lastSync` | `DateTime?` | Parsovaný backendový last_sync. Jednotka: časový okamžik. | final pole DTO; předáno konstruktorem |
| `_DexReading.timestamp` | `DateTime` | Čas převedený z WT na celé sekundy. Jednotka: časový okamžik. | final pole DTO; předáno konstruktorem |
| `_DexReading.valueMmol` | `double` | Value.toInt()/18 po implementovaném filtru. Jednotka: mmol/L. | final pole DTO; předáno konstruktorem |
| `_DexReading.epochSeconds` | `int` | WT ms ~/1000. Jednotka: sekundy od Unix epochy. | final pole DTO; předáno konstruktorem |

## Třicet syntetických příkladů — neprovedeno

Vstupy i očekávání jsou ručně odvozené ze zdroje. **NOT_EXECUTED:** žádný z těchto příkladů není nový výsledek vykonání parseru aplikace, SQL, HTTP nebo alarmu.

| Příklad | Syntetický vstup | Očekávání a mez |
| --- | --- | --- |
| 1 | {"username": "syntetické UUID mimo nulové UUID", "password": "zástupný řetězec"} | Regex přijme UUID a přeskočí AuthenticatePublisherAccount; pro dokončení se stále volá LoginPublisherAccountById. Není to doklad platného vzdáleného účtu nebo úspěšného loginu. |
| 2 | {"username": "00000000-0000-0000-0000-000000000000"} | První HTTP krok se přeskočí, ale nulové accountId vede k selhalo před druhým HTTP. Pouze zdrojová větev. |
| 3 | {"epocha_zachycena": 4, "epocha_soucasna": 5} | prihlasit vrátí zahozeno před změnou regionu a HTTP; helper přesto zapíše diagnostický log. Zahození není zcela bez vedlejších účinků. |
| 4 | {"Authenticate_response": "prázdné ID"} | selhalo a Bad credentials, bez druhého login POST. Prázdný řetězec není null a musí projít explicitní kontrolou. |
| 5 | {"login_exception": "DioException bez response"} | Při platné epoše se zavolá priVypadkuSite; auto-relogin nezaloží nový pětiminutový cooldown. Nejde o chybným heslem potvrzenou odpověď; starý timestamp se automaticky nemaže. |
| 6 | {"login_response_status": 500} | Login s HTTP response není síťový výpadek callbacku; odmítnutí může založit cooldown. Fetch má samostatnou heuristiku session error, nelze oba callery zaměnit. |
| 7 | {"cooldown_elapsed_seconds": 299} | Auto-relogin vrátí false před loginem. Existující hodiny a timestamp jsou syntetické. |
| 8 | {"cooldown_elapsed_seconds": 300} | Podmínka <5 min už další pokus neblokuje. Ostatní guardy a dostupnost údajů stále platí. |
| 9 | {"Value": 180, "WT": "Date(1700000000123)"} | valueMmol=10, epochSeconds=1700000000, klíč dexcom_1700000000. Výsledek ručně odvozen; logování na 2 desetinná místa nemění DB hodnotu. |
| 10 | {"Value": 180.9} | toInt dá 180 a až pak dělení 18 dá 10; není to přímé 180.9/18. Pravidlo konkrétního parseru, nikoli klinické doporučení. |
| 11 | {"Value": 9} | 0,5 mmol/L je na dolní hraně přijato. Za předpokladu platného WT. |
| 12 | {"Value": 720} | 40 mmol/L je na horní hraně přijato. Jde o filtr software, ne o potvrzení fyzické validity senzoru. |
| 13 | {"Value": [8, 721]} | Oba samostatné body se svými převody vypadnou mimo 0,5…40. Neoznačuje se jako uživatelský cílový rozsah. |
| 14 | {"Value": "180 jako String"} | Cast na num může vyhodit chybu místo přeskočení bodu; _safeFetch ji převede na[] a lastError. Může zahodit i další jinak validní body dané dávky. |
| 15 | {"WT": "Date(-1500)"} | ~/1000 dá −1 sekundu, timestamp odpovídá −1000 ms; matematická podlaha by byla −2 a nepopisovala by tento kód. Pouze syntetická záporná hrana epochy. |
| 16 | {"WT": "prefix Date(1234+0000) suffix"} | Regex najde 1234 a suffix neověřuje; následné sekundy jsou 1. Parser regex není úplná validace formátu WT. |
| 17 | {"body": "{}"} | Dekódovaný objekt není List => []. Prázdno samo nerozliší chybné schema od žádných dat. |
| 18 | {"body": "synteticky neplatný JSON"} | jsonDecode vyhodí chybu; safeFetch vrátí[] se záznamem chyby. Žádný parser aplikace nebyl při dokumentování zavolán. |
| 19 | {"fetch_status": 401, "body": "libovolný"} | Session error=>session=null a návratnull, což poll může jednou řešit reloginem a opakovaným fetch. Není zde neomezená retry smyčka. |
| 20 | {"fetch_status": 500, "body": "   "} | Session error i bez substringu. Jiný status s textem sessionid může uspět přes širokou substringovou větev. |
| 21 | {"last_emitted_epoch": 200, "newest_in_response": 200} | Po lokálním zpracování se opakovaná emise a alarm přeskočí. Deduplikace DB a deduplikace emise jsou různé kroky. |
| 22 | {"last_emitted_epoch": 200, "newest_in_response": 100} | Nerovnost sama emisi neblokuje; není tu podmínka newest>lastEmitted. Nejde o zjištění skutečné regrese časů na cloudovém účtu. |
| 23 | {"dao": null, "valid_active_session": true, "newest": "validní"} | Paměťová emise a alarmová arbitráž mohou pokračovat bez lokálního insertu. Skutečnou akci alarmu stále řídí drives a další vrstvy. |
| 24 | {"dao_insert": "vyhodí výjimku"} | Chyba inserta je logována a loop pokračuje; sama nedokládá úspěšné uložení ani neblokuje pozdější emisi. existsByTimestampAndSource má samostatnou netlumenou chybu mimo tento catch. |
| 25 | {"decision_drives": false} | lastReading/stream už byly nastavené, ale alarmSink se nevolá. Výběr priorit nedokládá technické doručení notifikace. |
| 26 | {"alarmSink": "vyhodí výjimku", "same_epoch_next_tick": true} | Alarmový catch chybu tlumí a lastEmitted zůstává; opakovaný bod s touž epochou touto cestou nový pokus nevynutí. Žádný skutečný alarm nebyl spuštěn. |
| 27 | {"disconnect_server_result": false} | disconnect může dokončit `Future<void>` a log Odpojeno; caller pro pravdivý serverový stav následně načítá GET. Dokončení není potvrzení serverového odpojení. |
| 28 | {"stop_server_exception_status": 404} | stopServerConnection vrátí true a telefonní Timer nemění. Je to výsledek akce pro právě přihlášený účet. |
| 29 | {"status_payload": {"connected": "true"}} | String true není doslovné bool true, takže DTO connected=false. Chybně typovaný region/last_sync může naopak vést k celkovému null přes catch. |
| 30 | {"clearCredentials_cleaner": "vyhodí výjimku"} | Paměťový reset už proběhl; chyba se loguje a serverDELETE se touto metodou vůbec neposílá. Trvalé vymazání údajů není po chybě cleaneru zaručené. |
