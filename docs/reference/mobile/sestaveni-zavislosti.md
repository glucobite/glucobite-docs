# Sestavení závislostí mobilu — funkce a callbacky

[Technický průchod](../../technika/sestaveni-zavislosti-mobilu.md) · [Reference](../README.md) · [Vydání](../../zmeny/vydani.md)

Modul `mobile/lib/injection.dart` vlastní skládání procesových služeb telefonu. Globální `getIt` odkazuje na `GetIt.instance`. Reference zachovává původní identitu všech třinácti vlastních funkcí a callbacků; význam anonymních funkcí určuje pojmenovaná událost, nikoli jejich pořadové číslo nebo číslo řádku.

Stav kontroly: současný zdroj byl přečten staticky. Neběžel Dart/Flutter, plugin, skutečný přenos, přihlášení ani nový test. Volání v `main` a generovaný vstup jsou samostatný omezený kontext; nejde o uzavření všech funkcí `main.dart` nebo každé implementace zaregistrované služby.

## Funkce a události

<a id="symbol-symbol-f58840b05bf2cdbd"></a>
### `_initGenerated`

**ID:** `SYMBOL-f58840b05bf2cdbd` · **Událost:** `generated-registration-entry`

**Umístění a aktuální deklarace:** `mobile/lib/injection.dart`, `void _initGenerated()`; vymezené řádky 93–94.

**Účel:** Deleguje vstup do vygenerované konfigurace stejného registru getIt.

**Vstupy:** Bez argumentů; implicitním vstupem je globální GetIt.instance a import rozšíření GetItInjectableX.

**Výsledek:** void; návrat getIt.init se nevrací volajícímu jako hodnota a nečeká se na asynchronní práci.

**Postup:** Jediné volání getIt.init. Současná vygenerovaná implementace vytvoří GetItHelper, nezaregistruje konkrétní vlastní službu a vrátí this.

**Vedlejší účinky:** Předá existující kontejner knihovnímu helperu; konkrétní ruční registrace následují v configureDependencies.

**Chyby a zotavení:** Nezachycuje výjimky. Obsah budoucí regenerace nelze odvodit z této anotace.

**Volající a návaznosti:** První příkaz configureDependencies.

**Čas, stav a souběh:** Při každém zavolání startovní funkce; není to samostatné spuštění aplikace ani validace úplnosti DI.

<a id="symbol-symbol-839d282f7bcc27ae"></a>
### `configureDependencies`

**ID:** `SYMBOL-839d282f7bcc27ae` · **Událost:** `application-dependency-composition`

**Umístění a aktuální deklarace:** `mobile/lib/injection.dart`, `Future<void> configureDependencies()`; vymezené řádky 96–747.

**Účel:** Sestaví ručně sdílené služby telefonu a jejich vazby před vykreslením hlavní aplikace.

**Vstupy:** Bez parametrů; používá globální getIt, lokální databázi a úložiště, uložený účet a server, systémovou konektivitu a plugin oznámení.

**Výsledek:** Future\<void> dokončené po poslední líné registraci. Neobsahuje výsledek přihlášení CGM, přenosu dat ani dokončeného načtení všech databázových tabulek.

**Postup:** Generovaný vstup; databáze a repository jídel; místní služby a sdílené diagnostické instance; await AccountScope.load; await ServerConfig.nacti; migrace nastavení a načtení vzhledu; tokenový signal a dva Dio; repository auth; konektivita a oznámení (`NotificationService` se od commitu `5bc4eda02`, APK 1.48.0+64, vytváří bez parametru nastavení); DAO/klienti; samostatná pokračování přihlášení Libre/Dexcom; Health Connect a fotografie; startListening a await loadLastSync před registrací SyncService; profil, zásoby, souhlasy, pera a senzory; dvě líné AI registrace.

**Vedlejší účinky:** Vytváří a registruje singletony, načítá a migruje nastavení, připojuje klienty ke změně serveru, zahajuje posluchač synchronizace a může zahájit síťové přihlášení CGM. Připojuje dva statické hooky změn konfigurace per. Ukázkový katalog se neseeduje.

**Chyby a zotavení:** Není společný rollback, reset, idempotence ani celkový timeout. Výjimka čekaného kroku se propaguje do main; dříve spuštěné zdroje nejsou zde uklizeny. Nečekaná chyba samostatného CGM pokračování není tímto Future souhrnně zachycena.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `injection.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): `AuthApi` dostává `jazykAplikace`: kód jazyka z `AppSettingsNotifier.locale`, je-li notifier registrován, jinak null.

**Volající a návaznosti:** main čeká na funkci v bloku s AppVersionGate.loadCurrentVersion a při selhání spustí minimalistickou chybovou aplikaci. Následní uživatelé získávají objekty přes getIt nebo konstruktorové parametry.

**Čas, stav a souběh:** Start hlavního izolátu. Dvě přihlášení CGM nejsou awaitovaná; dokončují se nezávisle. Registrace služby neznamená aktivní zařízení, povolení nebo přihlášení. Opakování v témže registru není chráněno.

<a id="symbol-symbol-9d8be73088baa985"></a>
### `configureDependencies.@onRefresh:1`

**ID:** `SYMBOL-9d8be73088baa985` · **Událost:** `auth-interceptor-refresh`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<String> Function()`; vymezené řádky 189–192. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Pro obnovu přístupu vyhledá AuthApi ve společném registru a předá jeho Future refresh.

**Vstupy:** Žádné explicitní argumenty; AuthApi se získává až při vyvolání callbacku.

**Výsledek:** Future\<String> s přístupovým tokenem nebo chybou AuthApi.refresh; tento obal token sám neukládá a nepřevádí výsledek na bool.

**Postup:** getIt\<AuthApi>(), poté return authApi.refresh(). AuthApi je zapojené na samostatné authDio se sdíleným cookie jar.

**Vedlejší účinky:** Delegovaný obnovovací požadavek; samotná instalace callbacku požadavek nevykoná.

**Chyby a zotavení:** Nezachycuje chybějící registraci ani chybu obnovy; řešení výsledku vlastní AuthInterceptor.

**Volající a návaznosti:** AuthInterceptor obdržel tento callback při vytvoření před ApiClient.create.

**Čas, stav a souběh:** Líné vyhledání umožní rozpojit konstrukční kruh Dio–interceptor–AuthApi. Callback sám žádný zámek ani ochranu generace účtu nepřidává.

<a id="symbol-symbol-51bff30e14f5288b"></a>
### `configureDependencies.@onLogout:1`

**ID:** `SYMBOL-51bff30e14f5288b` · **Událost:** `auth-interceptor-local-logout`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<void> Function()`; vymezené řádky 193–201. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Předá vynucené odhlášení z interceptoru místnímu úklidu repository.

**Vstupy:** Bez argumentů; uzavírá late final authRepo přiřazené po sestavení AuthApi.

**Výsledek:** Future\<void> čekající na authRepo.forceLogout; nevrací stav serverového odvolání.

**Postup:** Jediný await authRepo.forceLogout, bez volání authRepo.logout.

**Vedlejší účinky:** Místní úklid a změna auth signálu podle delegované metody. Tento obal neprovádí samostatný serverový logout požadavek.

**Chyby a zotavení:** Nezachycuje chybu delegace. Předčasné vyvolání před přiřazením late proměnné nemá v tomto callbacku vlastní ochranu.

**Volající a návaznosti:** AuthInterceptor při nutnosti ukončit neobnovitelnou relaci; repository se registruje jako AuthRepository.

**Čas, stav a souběh:** Přímá místní cesta brání tomu, aby se serverový logout přidal do stejné čekající interceptorové fronty. Nejde o runtime důkaz, že neexistuje jiné frontování nebo souběh.

<a id="symbol-symbol-c06068aa740a0884"></a>
### `configureDependencies.@callback:1`

**ID:** `SYMBOL-c06068aa740a0884` · **Událost:** `libre-credentials-provider`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<(String, String)?> Function()`; vymezené řádky 374–382. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Dodá Libre službě uložený e-mail a heslo pro opětovné přihlášení.

**Vstupy:** Bez argumentů; sekvenčně čeká na userSettings.getLluEmail a getLluPassword.

**Výsledek:** Future<(String, String)?>: null, pokud je některá hodnota null nebo prázdná; jinak dvojice (email, password). Neprovádí trim ani validaci formátu adresy.

**Postup:** Načte obě hodnoty, otestuje jejich přítomnost a vrátí dvojici v pořadí e-mail, heslo.

**Vedlejší účinky:** Čtení úložiště přes UserSettingsService; sama nic neukládá a neposílá přihlášení.

**Chyby a zotavení:** Nezachycuje novou chybu nad rámec chování getterů. null z getteru není důkaz fyzického odstranění údaje.

**Volající a návaznosti:** LibreLinkUpService.credentialsProvider; credentialsCleaner je zvlášť napojen přímo na clearLluCredentials.

**Čas, stav a souběh:** Hodnoty se načtou při vyvolání; obal nemá vlastní snapshot účtu, generaci, cache ani souběžnou transakci obou čtení.

<a id="symbol-symbol-86753d880f714751"></a>
### `configureDependencies.lluRozhodnuti`

**ID:** `SYMBOL-86753d880f714751` · **Událost:** `libre-start-identity-decision`

**Umístění a aktuální deklarace:** `mobile/lib/injection.dart`, `Future<RozhodnutiStartuCgm> lluRozhodnuti()`; vymezené řádky 414–430.

**Účel:** Znovu posoudí, zda smí pokračovat startovní Libre přihlášení vůči uloženým údajům a generaci účtu.

**Vstupy:** Uzavřené lluEmail, lluPassword a generaceStartuLlu, aktuální dva gettery nastavení a AccountScope.currentGeneration.

**Výsledek:** Future\<RozhodnutiStartuCgm> s výsledkem rozhodnoutStartCgm; nikoli bool vyjadřující úspěšnost přihlášení.

**Postup:** Výchozí stav stejné; v try načte aktuální e-mail a heslo a zavolá stavUlozenychUdajuLlu. Výjimku tohoto posouzení spolkne a ponechá stejné. Vrátí rozhodnoutStartCgm se stavem a negací AccountScope.isCurrent(generaceStartuLlu).

**Vedlejší účinky:** Pouze čtení v tomto helperu. O zahození nebo spuštění polleru rozhoduje následně caller.

**Chyby a zotavení:** Chyba čtení v try se považuje za výchozí stav stejné; výsledný fallback je záměrně pokračovat, ne automaticky zablokovat CGM.

**Volající a návaznosti:** Libre startovní .then po přihlášení a znovu po fetchConnections. Samostatný helper cgm_start_po_prihlaseni určuje trojstavovou politiku.

**Čas, stav a souběh:** Zachycená generace předchází login. Jednotlivé await nejsou atomická transakce údajů a generace.

<a id="symbol-symbol-f91ad6b470a1f174"></a>
### `configureDependencies.@then:1`

**ID:** `SYMBOL-f91ad6b470a1f174` · **Událost:** `libre-start-login-completed`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<void> Function(bool success)`; vymezené řádky 433–457. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Po dokončení startovního Libre loginu rozhodne o zachování relace, spojení, doplnění historie a startu polleru.

**Vstupy:** success z loginu a uzavřené lluService/lluRozhodnuti. Callback je vytvořen pouze při neprázdných uložených údajích.

**Výsledek:** Future\<void>; při false success okamžitý návrat. Výsledek není awaitován configureDependencies.

**Postup:** Při úspěchu čeká na lluRozhodnuti; zahodit → await zahoditPoZmizelychUdajich a návrat, nechat → návrat. Jinak await fetchConnections a stejné rozhodnutí zopakuje. Při hasConn bez await zahájí syncHistoryIfNeeded. lluSpustitPollerPoStartu dostane hasConn a patientStatus a při true spustí startPolling.

**Vedlejší účinky:** Delegovaná síť a změna relace, případné doplnění historie a poller. Větev zahodit uklízí právě získaný startovní stav podle služby.

**Chyby a zotavení:** V tomto callbacku není společné try/catch ani .catchError. Návrat z hlavní DI funkce nezachycuje všechny pozdější chyby tohoto pokračování.

**Volající a návaznosti:** lluService.login(lluEmail, lluPassword).then; login se zde zahájí samostatně bez await před pokračováním ostatních registrací.

**Čas, stav a souběh:** Dvojí posouzení chrání dvě asynchronní mezery. false hasConn samo není úplným pravidlem zákazu polleru: rozhoduje i stav pacienta v delegovaném helperu.

<a id="symbol-symbol-5354fa22053c3d30"></a>
### `configureDependencies.@callback:2`

**ID:** `SYMBOL-5354fa22053c3d30` · **Událost:** `dexcom-credentials-provider`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<(String, String, String)?> Function()`; vymezené řádky 470–476. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Na požádání dodá Dexcom službě uložené přihlašovací údaje a region.

**Vstupy:** Gettery getDexcomUsername a getDexcomPassword; region se načte až když jsou oba údaje přítomné.

**Výsledek:** Future<(String, String, String)?>: null při null/prázdném uživateli nebo heslu, jinak trojice (u, p, r). Region je String a tento obal jej nevaliduje.

**Postup:** Sekvenční dvě čtení, guard neprázdnosti, třetí čtení regionu, návrat trojice.

**Vedlejší účinky:** Čtení nastavení; žádný login, síťový zápis ani nastavení connected příznaku.

**Chyby a zotavení:** Bez vlastního catch; chování bezpečných getterů zůstává jejich odpovědností. Prázdné a null jsou zde stejný důvod neposkytnout trojici.

**Volající a návaznosti:** DexcomShareService.credentialsProvider, samostatně od startovní connected brány.

**Čas, stav a souběh:** Čte hodnoty v čase volání; nezachycuje generaci účtu a tři čtení nejsou jedna atomická operace.

<a id="symbol-symbol-80661dcfa90eae54"></a>
### `configureDependencies.@callback:3`

**ID:** `SYMBOL-80661dcfa90eae54` · **Událost:** `dexcom-credentials-saver`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<void> Function(String u, String p, String r)`; vymezené řádky 479–484. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Předá údaje z připojení Dexcomu do místních nastavení a následně nastaví příznak připojení.

**Vstupy:** Tři kontextově typované argumenty String u, String p a String r podle credentialsSaver. Tento obal je nevaliduje ani nenormalizuje.

**Výsledek:** Future\<void> po sekvenci čtyř await setterů; není to potvrzení úspěšného serverového loginu ani trvalosti každého zápisu.

**Postup:** setDexcomUsername(u), setDexcomPassword(p), setDexcomRegion(r), setDexcomConnected(true), vždy v uvedeném pořadí.

**Vedlejší účinky:** Místní zápisy přes službu nastavení. Čtyři kroky nejsou v tomto místě obalené společnou transakcí.

**Chyby a zotavení:** Neprovádí rollback předchozích setterů. Chyba propagovaná některým setterem ukončí sekvenci; chybu vnitřně spolknutou setterem callback sám nezjistí.

**Volající a návaznosti:** DexcomShareService.credentialsSaver; credentialsCleaner je samostatná přímá reference clearDexcomCredentials.

**Čas, stav a souběh:** Connected se zapisuje poslední. Bez vlastní ochrany generace, zámku nebo opakovaného čtení uložených hodnot.

<a id="symbol-symbol-235e0df5e2663ced"></a>
### `configureDependencies.@then:2`

**ID:** `SYMBOL-235e0df5e2663ced` · **Událost:** `dexcom-start-login-completed`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<void> Function(bool ok)`; vymezené řádky 505–560. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Zpracuje výsledek startovního Dexcom loginu a jeho vztah k novější relaci, polleru a příznaku chyby.

**Vstupy:** ok, zachycená generaceStartuDex a epochaStartuDex, dexUser, služba, aktuální connected a username z nastavení.

**Výsledek:** Future\<void>, které hlavní DI nečeká. Jednotlivé return znamenají konec obsluhy tohoto výsledku, ne potvrzení přenosu CGM.

**Postup:** Neúspěch a neplatná epocha → debug log a návrat bez banneru. Úspěch → výchozí stav stejné, v try čtení příznaku a uživatele a stavUlozenychUdajuDexcom; chyba ponechá stejné. rozhodnoutStartCgm dostane i změnu generace: zahodit → zahoditRelaciVPameti; nechat → návrat; jinak startPolling a best-effort remove dexcomLoginFailedAt. Ostatní neúspěch → debug a best-effort setInt tohoto klíče na aktuální epochu v milisekundách.

**Vedlejší účinky:** Možný start polleru, zahození relace v paměti, log a preference časového příznaku. Heslo ani region se zde znovu neporovnávají.

**Chyby a zotavení:** Try bloky úzce chrání posouzení údajů a zápisy příznaku. Celý callback ani původní login nemají zde společný catch; po startPolling případná chyba není automaticky převedena na příznak selhání.

**Volající a návaznosti:** dexcomService.login(dexUser, dexPass, region: dexRegion).then, pouze po connected bráně a neprázdných údajích.

**Čas, stav a souběh:** Epocha je pro explicitní akce relace, generace pro změnu účtu; nejsou zaměnitelné. Aktuální DateTime.now zapisuje čas pozorování neúspěchu, nikoli čas CGM měření.

<a id="symbol-symbol-ab227041d14e871f"></a>
### `configureDependencies.@uploadDaily:1`

**ID:** `SYMBOL-ab227041d14e871f` · **Událost:** `health-connect-upload-day`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<bool> Function(HealthConnectData data)`; vymezené řádky 599–600. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Propojí foreground synchronizátor s odesláním denních dat ze stejné Health Connect služby.

**Vstupy:** HealthConnectData data podle HcDailyUploader; uzavírá healthConnectService a apiClient.dio. Nejde o dynamický nepojmenovaný objekt ani další implicitní parametr.

**Výsledek:** Přímo Future\<bool> ze syncDailyToServer(data, apiClient.dio), bez await nebo převodu v tomto arrow obalu. Význam bool a chyby určuje cílová služba.

**Postup:** Jednovýrazová delegace bez transformace dat a bez přidání vlastní normalizace.

**Vedlejší účinky:** Až při vyvolání může delegace odeslat síťový požadavek. Registrace callbacku sama nic nečte ani neposílá.

**Chyby a zotavení:** Bez vlastního catch či retry; tyto podmínky vlastní foreground synchronizátor a cílová služba.

**Volající a návaznosti:** HealthConnectForegroundSync.uploadDaily; fetchDay ve stejné konstrukci odkazuje přímo na fetchDayData.

**Čas, stav a souběh:** Tento obal nemá časový kurzor, souhlas ani vlastní účetní guard; jejich přesná implementace je v navazujících službách. Registrace není povolení pozadí.

<a id="symbol-symbol-227f13b5ab9a8932"></a>
### `configureDependencies.@uploadHr:1`

**ID:** `SYMBOL-227f13b5ab9a8932` · **Událost:** `health-connect-upload-heart-rate`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `Future<bool> Function(List<HRDataPoint> points)`; vymezené řádky 601–602. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Propojí foreground synchronizátor s odesláním časových bodů tepu přes sdílené autentizované Dio.

**Vstupy:** List\<HRDataPoint> points podle HcHrUploader; uzavírá healthConnectService a apiClient.dio. Jednotky a serializaci bodů zde obal neurčuje.

**Výsledek:** Přímo Future\<bool> ze syncHRTimelineToServer(points, apiClient.dio), nikoli void, počet bodů ani denní průměr. Přečtená cílová větev při prázdném seznamu vrací true bez HTTP, takže samotné true není vždy doklad přenosu.

**Postup:** Jediná delegace se stejným points objektem; tento obal body nefiltruje ani nededuplikuje.

**Vedlejší účinky:** Delegovaný upload při skutečném vyvolání; nic při pouhé instalaci callbacku.

**Chyby a zotavení:** Bez vlastní validace, záchytu chyby nebo opakování.

**Volající a návaznosti:** HealthConnectForegroundSync.uploadHr, oddělený od uploadDaily a přímé reference fetchDayData.

**Čas, stav a souběh:** Sdílí síťový klient s ostatním API. Nezavádí vlastní pozadí, zámek ani nezávislé přihlášení.

<a id="symbol-symbol-0bd4ff68efcdb8da"></a>
### `configureDependencies.@registerLazySingleton:1`

**ID:** `SYMBOL-0bd4ff68efcdb8da` · **Událost:** `catalog-assistant-lazy-factory`

**Umístění a aktuální kontextový typ callbacku:** `mobile/lib/injection.dart`, `AsistentKatalogu Function()`; vymezené řádky 745–745. Typ je ručně odvozený z deklarovaného přijímajícího callbacku a návratu delegace, nikoli nová anotace ve zdroji nebo výsledek analyzeru.

**Účel:** Při prvním vyžádání vytvoří AsistentKatalogu s líně získanou SiwcSluzba.

**Vstupy:** Bez argumentů; v těle vyhledá getIt\<SiwcSluzba>(). Předchozí registrace používá konstruktorový tear-off SiwcSluzba.new.

**Výsledek:** Nový AsistentKatalogu, který registr následně uchová jako lazy singleton podle GetIt.

**Postup:** AsistentKatalogu(siwc: getIt\<SiwcSluzba>()), bez dalších příkazů v tomto callbacku.

**Vedlejší účinky:** Delegovaná konstrukce objektů při prvním lookup. Toto tělo nevolá přihlášení, AI dotaz ani ukládání jídla.

**Chyby a zotavení:** Chybějící registrace či chyba konstruktoru se zde nezachytí. Přítomnost factory nedokládá dostupnost externího předplatného nebo produktu.

**Volající a návaznosti:** getIt.registerLazySingleton\<AsistentKatalogu>; vyvolání řídí první uživatel typu v registru.

**Čas, stav a souběh:** Registrace na konci startu, konstrukce později. Zdejší obal nezaměňuje vlastní přihlášení GlucoBite za oprávnění externí služby.

<a id="cgm"></a>
## Rozhodnutí startovního CGM

Následující příklady jsou odvozené čtením rozhodovacího pomocníka a jeho zdejšího zapojení. Nebyly při této práci spuštěny jako testy. Stavy popisují platnost startovní obsluhy, nikoli naměřenou glykémii.

| Vstupní situace | Očekávané zdejší pokračování |
|---|---|
| Libre nemá oba neprázdné údaje | Startovní login se zde nevyvolá. |
| Uložené údaje se liší od startovní dvojice | Rozhodnutí `nechat`; novější připojení má zůstat vlastníkem služby. |
| Údaje zmizely a generace účtu se změnila | Rozhodnutí `zahodit`; příslušný caller uklidí startovní relaci. |
| Údaje zmizely bez změny generace | Rozhodnutí `pokracovat`; null samo může pocházet z chyby čtení. |
| Údaje jsou stejné, i když generace vzrostla | Rozhodnutí `pokracovat`; samotná generace start nezakazuje. |
| Libre vrátí neúspěch loginu | `.then` ihned skončí, bez volání fetchConnections. |
| Dexcom vrátí neúspěch a epocha už není platná | Výsledek se zahodí bez zápisu času chybového banneru. |
| Dexcom vrátí běžný neúspěch pro platnou epochu | Best-effort zápis času selhání; žádný start polleru v této větvi. |
| Dexcom uspěje a rozhodnutí je pokračovat | Start polleru, poté best-effort odstranění času selhání. |

<a id="registrace"></a>
## Úplná tabulka zdejších registrací

Všechny následující typy jsou registrované právě jednou v ručním modulu. `singleton` označuje již předanou instanci; `lazy_singleton` odloženou factory. Tabulka je seznam zapojení, nikoli důkaz, že všechny služby prošly inicializací nebo že je uživatel může aktuálně použít.

| Oblast | Typ | Životnost |
|---|---|---|
| Databáze, místní data a nastavení | `AppDatabase` | `singleton` |
| Databáze, místní data a nastavení | `MealRepository` | `singleton` |
| Databáze, místní data a nastavení | `MealEventRepository` | `singleton` |
| Databáze, místní data a nastavení | `UserSettingsService` | `singleton` |
| Databáze, místní data a nastavení | `AccountScope` | `singleton` |
| Databáze, místní data a nastavení | `AppSettingsNotifier` | `singleton` |
| Databáze, místní data a nastavení | `GlucoseReadingDao` | `singleton` |
| Databáze, místní data a nastavení | `InsulinDoseDao` | `singleton` |
| Databáze, místní data a nastavení | `MealDao` | `singleton` |
| Databáze, místní data a nastavení | `MealEventDao` | `singleton` |
| Databáze, místní data a nastavení | `RescueEventDao` | `singleton` |
| Databáze, místní data a nastavení | `AppEventLogDao` | `singleton` |
| Databáze, místní data a nastavení | `AppEventLogger` | `singleton` |
| Databáze, místní data a nastavení | `BloodPressureDao` | `singleton` |
| Databáze, místní data a nastavení | `Hba1cDao` | `singleton` |
| Databáze, místní data a nastavení | `WeightDao` | `singleton` |
| Databáze, místní data a nastavení | `FoodCacheDao` | `singleton` |
| Diagnostika | `CrashReporter` | `singleton` |
| Diagnostika | `DiagnosticsService` | `singleton` |
| Diagnostika | `ErrorTelemetry` | `singleton` |
| Přihlášení a síť | `AuthStorage` | `singleton` |
| Přihlášení a síť | `AuthStateNotifier` | `singleton` |
| Přihlášení a síť | `ApiClient` | `singleton` |
| Přihlášení a síť | `AuthApi` | `singleton` |
| Přihlášení a síť | `AuthRepository` | `singleton` |
| Přihlášení a síť | `ConnectivityService` | `singleton` |
| Oznámení, pero a připomínky | `NotificationService` | `singleton` |
| Oznámení, pero a připomínky | `PostMealCheckService` | `singleton` |
| Oznámení, pero a připomínky | `InsulinCartridgeService` | `singleton` |
| Oznámení, pero a připomínky | `InsulinCartridgeReminderService` | `singleton` |
| Oznámení, pero a připomínky | `InsulinDoseReminderService` | `singleton` |
| Oznámení, pero a připomínky | `PermissionService` | `singleton` |
| Oznámení, pero a připomínky | `NovoPen6NfcDriver` | `singleton` |
| CGM a zkušební ovladače | `MockCgmService` | `singleton` |
| CGM a zkušební ovladače | `LibreLinkUpService` | `singleton` |
| CGM a zkušební ovladače | `DexcomShareService` | `singleton` |
| CGM a zkušební ovladače | `MockCgmDriver` | `singleton` |
| CGM a zkušební ovladače | `MockNfcPenDriver` | `singleton` |
| API, integrace a sdílené fronty | `BolusCalculatorApiClient` | `singleton` |
| API, integrace a sdílené fronty | `OuraApiClient` | `singleton` |
| API, integrace a sdílené fronty | `GarminPairApiClient` | `singleton` |
| API, integrace a sdílené fronty | `WearablesApiClient` | `singleton` |
| API, integrace a sdílené fronty | `DataSourcesApiClient` | `singleton` |
| API, integrace a sdílené fronty | `ProactiveAlertsApiClient` | `singleton` |
| API, integrace a sdílené fronty | `FoodApiClient` | `singleton` |
| API, integrace a sdílené fronty | `GarminTokenService` | `singleton` |
| API, integrace a sdílené fronty | `HealthConnectService` | `singleton` |
| API, integrace a sdílené fronty | `HealthConnectForegroundSync` | `singleton` |
| API, integrace a sdílené fronty | `MealPhotoUploadService` | `singleton` |
| API, integrace a sdílené fronty | `MealRestoreDecisionService` | `singleton` |
| API, integrace a sdílené fronty | `MealCatalogPhotoSyncService` | `singleton` |
| API, integrace a sdílené fronty | `SyncService` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `ProfileApiClient` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `ProfileRepository` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `AccountApiClient` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `SuppliesApiClient` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `SuppliesRepository` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `LabsApiClient` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `LabsRepository` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `ConsentsApiClient` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `ConsentsRepository` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `DataSubjectApiClient` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `DonationApiClient` | `singleton` |
| Profil, zásoby, laboratoř a souhlasy | `AppSettingsSyncService` | `singleton` |
| Zálohy per a relace senzorů | `RescueItemsApiClient` | `singleton` |
| Zálohy per a relace senzorů | `RescueCatalogService` | `singleton` |
| Zálohy per a relace senzorů | `PenConfigsApiClient` | `singleton` |
| Zálohy per a relace senzorů | `PenConfigSyncService` | `singleton` |
| Zálohy per a relace senzorů | `SensorSessionsApiClient` | `singleton` |
| Zálohy per a relace senzorů | `SensorSessionService` | `singleton` |
| Zálohy per a relace senzorů | `SensorReminderService` | `singleton` |
| Líné služby AI | `SiwcSluzba` | `lazy_singleton` |
| Líné služby AI | `AsistentKatalogu` | `lazy_singleton` |

## Nepřímé reference a vlastnictví

`AuthStorage.getBackgroundRefreshToken`, `clearLluCredentials`, `clearDexcomCredentials`, `HealthConnectService.fetchDayData`, `PenConfigSyncService.onLocalChange` a `onLocalRemove` jsou předané reference již existujících metod. Nejde o nové kopie jejich implementace. Podobně `SiwcSluzba.new` je tear-off existujícího konstruktoru; samostatný vlastní callback s tělem je až factory `AsistentKatalogu` uvedená výše.

Generované `GetItInjectableX.init` se eviduje skupinově jako kontext k ručnímu vstupu: v současném souboru obsahuje knihovní `GetItHelper` a návrat téhož registru, nikoli vlastní produktové pravidlo. Případné pozdější ruční změny nebo nové generované registrace vyžadují novou klasifikaci.

## Související moduly

[Místní databáze](mistni-databaze.md) · [Přihlášení](prihlaseni-navaznosti.md) · [Síťová vrstva](sitova-vrstva.md) · [Synchronizační služba](synchronizacni-sluzba.md) · [Health Connect v popředí](health-connect-popredi.md) · [Záloha per](pera-zaloha.md)
