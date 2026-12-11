# Start mobilní aplikace a obsluhy chyb

[Reference implementace](../README.md) · [Architektura](../../technika/architektura.md) · [Přihlášení](prihlaseni.md) · [Časové pásmo](synchronizace-casoveho-pasma.md) · [Diagnostika](diagnostika.md)

Vlastník oblasti: správce mobilního klienta. Dokumentovaný stav: [zdrojový snímek a evidence vydání](../../zmeny/vydani.md). Ověření: ruční čtení konkrétní implementace; nové sestavení, instalace a průchod na telefonu nejsou provedené.

Soubor `mobile/lib/main.dart` je vstup mobilní aplikace. Připraví prostředí Flutteru, nastaví obsluhy chyb a spustí služby i hlavní obrazovku. Některé kroky dokončí před pokračováním, jiné pouze naplánuje. Proto zobrazená aplikace sama nepotvrzuje dokončený přenos dat, úklid nebo funkční sledování na pozadí.

Tato reference podrobně vysvětluje čtrnáct funkcí a callbacků. Patnáctá dosavadní inventární identita je [callback příchozího odkazu](../../technika/mobilni-domacnost-a-pozvanky.md#symbol-e9b379c68e41fcd4); jeho dříve přijatý výklad je zachovaný a zde se neopakuje. DI registrace mají vlastní [referenci sestavení závislostí](sestaveni-zavislosti.md) a [technický průchod](../../technika/sestaveni-zavislosti-mobilu.md); konkrétní vnitřní kontrakty služeb zůstávají jejich vlastními kapitolami. Jde o čtení současného zdroje, bez nového spuštění mobilu, testů nebo zařízení.

## Pořadí, které rozhoduje o startu

1. `main` inicializuje Flutter binding a zaregistruje líný zdroj fontové licence. Text licence se v této chvíli ještě nečte.
2. Pokusí se přesměrovat `debugPrint` do diagnostického bufferu, připraví místní časové pásmo, nastaví Flutter a platformní handlery a vzhled systémových lišt. Tato fáze je před vlastní startup error zónou.
3. Počká na pokus o kontrolu a obnovu zabezpečeného úložiště. Zachycenou chybu pouze vypíše a pokračuje; podrobná pravidla obnovy patří [službě obnovy](obnova-zabezpeceneho-uloziste.md).
4. Ve společném `try` počká na `configureDependencies()` i načtení aktuální verze aplikace. Výjimka z kteréhokoli z obou kroků vede na minimální obrazovku `Init error: …` a `return`. Text logu „DI init FAILED“ proto sám nerozlišuje selhání DI od následného načtení verze.
5. Počká na načtení IOB parametrů z cache. Potom bez čekání spustí přípravu kontextu zařízení, úklid databázové karantény a úklid starých exportů. Jejich časová pravidla určuje [karanténa](databazova-karantena.md), [úklid účtu](uklid-uctu.md) a [IOB klient/cache](iob-klienti-cache.md); zde nevzniká nový výpočet dávky.
6. Počká na inicializaci `BackgroundCgmService`. I po její zachycené chybě pokračuje k UI. Pouhý úspěšný start UI tedy nepotvrzuje fungující background monitorování.
7. Až nyní vytvoří `runZonedGuarded`. Jeho první callback je synchronní: registruje observer odkazů před routerovým UI, spustí `GlucoBiteApp`, naplánuje kontrolu verze, flush crash fronty a přihlašovací mikroúlohu.

```mermaid
flowchart TD
  A[Binding, licence a diagnostické handlery] --> B[Secure storage: zachycená chyba neblokuje]
  B --> C[DI a načtení verze ve společném try]
  C -->|výjimka| E[Minimální Init error UI a konec startupu]
  C -->|normální dokončení| F[IOB cache a souběžné kontextové či úklidové úlohy]
  F --> G[Pokus o background inicializaci]
  G --> H[Vlastní error zóna a hlavní UI]
  H --> I[Pozdější čekání na přihlášení a sync]
```

Diagram popisuje řízení tohoto vstupu. Neznamená ověřené doručení alarmu nebo síťového požadavku. `unawaited` znamená, že tato cesta na Future nečeká; samo nepřidává catch, opakování ani rušení.

## První synchronizace nemá patnáctisekundový timeout

Mikroúloha provede nejvýše patnáct iterací. Každá nejdřív čeká jednu sekundu a potom může čekat na getter přihlášení a na `sync()`. Celková doba tedy může být delší než patnáct sekund; vlastní timeout těchto await tu není. Zprávy `at ${i}s` a `after 15s` jsou texty odvozené od indexu smyčky, nikoli měření wall-clock času.

Při zjištěném přihlášení se časové pásmo, jazyk, IOB obnova, kontrola nové verze serveru (v repozitáři a od APK 1.45.0+59 / 1.46.0+60; APK 1.46.0+60 bylo u majitele nainstalované od 12. 11. 2026, dnes je u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) a diagnostický obal spouštějí bez čekání. Hlavní sync se naopak awaituje. Každý normální návrat `SyncResult` ukončí smyčku bez testu `success`. Výjimka ze sync dovolí další iteraci; již spuštěné úlohy se neruší a mohou se opakovat nebo překrývat. Tento vstup sám nekontroluje generaci účtu po každém await.

## Jazyk, souhlasy a zachytávání chyb

Jazyk OS se normalizuje na první malými písmeny psanou část před `_` nebo `-`. Nezjištěný jazyk znamená žádný profilový požadavek; slovenština `sk` vede na `cs` a jiný neprázdný jazyk než `cs`/`en` na `en` (RUN8 B1, je i ve vydaném APK 1.44.0+58). Místní `profile_locale_synced` je značka posledního potvrzeného zápisu používaná touto funkcí. Shoda značky ukončí pokus před dotazem na server; není to nové ověření současného serverového profilu.

Diagnostický obal má dva samostatné `try`: pokus obnovit souhlasy a potom pokus o `flush`. I po zachycené chybě prvního kroku následuje druhý. Samotné pořadí tedy není garancí nově ověřeného souhlasu. O povolení odeslání podle dostupné cache rozhoduje [telemetrická služba](diagnostika.md), nikoli tento obal.

Flutter handler, platformní handler a callback vlastní zóny jsou různé vstupy. Platformní handler při normálním dokončení vrací `false`, tedy „nezpracováno“. Zachycení chyby není obnovení přerušené operace. Vnější `try` při instalaci volitelného handleru nechrání automaticky všechna pozdější vykonání jeho těla.

## Jednotlivé funkce a callbacky

<a id="symbol-00e0dea4e830c030"></a>
## Příprava místního časového pásma

`void _initLocalTimeZone()` · `SYMBOL-00e0dea4e830c030`

Zdroj: `mobile/lib/main.dart`, řádky 48–48. Současná role: `_initLocalTimeZone`.

**Účel:** Předá přípravu lokálního časového pásma službě TimezoneSyncService ještě před inicializací sledování na pozadí.

**Vstupy a výchozí hodnoty:** Žádné parametry ani vlastní výchozí hodnoty. Používá sdílenou TimezoneSyncService.instance.

**Výstup:** void; nevrací detekovanou zónu, výsledek sítě ani potvrzení úspěchu.

**Postup a jednotky:** Jediný výraz zavolá initAtStartup(). Zde se neprovádí detekce IANA názvu, porovnání s profilem ani přepočet času.

**Stav a vedlejší účinky:** Vlastní vedlejší účinky provádí volaná služba; tento obal sám neotevírá úložiště ani síť.

**Chyby a meze:** Nemá vlastní try/catch ani návratový stav. Případné ošetření uvnitř služby není obsahem této jednořádkové funkce; neočekávaná propagovaná chyba zde není zachycena.

**Volající a souvislosti:** Volá jej main před BackgroundCgmService.initialize. Podrobná samostatná reference TimezoneSyncService popisuje start i návrat do popředí.

**Čas a souběh:** Synchronní volání v počáteční fázi main před runZonedGuarded. Není to čekání na pozdější síťovou synchronizaci profilu.

<a id="symbol-494a4c2c19ee371c"></a>
## Odeslání časového pásma do profilu

`Future<void> _syncTimezoneToProfile()` · `SYMBOL-494a4c2c19ee371c`

Zdroj: `mobile/lib/main.dart`, řádky 54–57. Současná role: `_syncTimezoneToProfile`.

**Účel:** Spustí profilovou synchronizaci časového pásma prostřednictvím její vlastní služby a zaloguje výsledek.

**Vstupy a výchozí hodnoty:** Bez parametrů. Používá TimezoneSyncService.instance a pojmenovaný výsledek syncAtStartup().

**Výstup:** `Future<void>`; po dokončení zapíše outcome.name do diagnostického výpisu. Výsledek neposkytuje calleru jako hodnotu.

**Postup a jednotky:** Čeká na syncAtStartup a potom sestaví zprávu timezone sync at startup. Samotný obal neimplementuje cache, HTTP PUT ani pravidlo změny zóny.

**Stav a vedlejší účinky:** Delegované účinky služby a jeden debugPrint. Nezavádí další vlastní značku posledního odeslání.

**Chyby a meze:** Nemá vlastní catch. Pokud služba vrátí chybovou Future, pokračování s výpisem se neprovede; tento obal sám z chyby nedělá úspěch.

**Volající a souvislosti:** Čekací mikroúloha po zjištění přihlášení jej spouští přes unawaited. Je souběžným doplňkem prvního SyncService.sync, nikoli jeho předpokladem.

**Čas a souběh:** Asynchronní delegace; caller na ni nečeká. Při opakované iteraci po výjimce synchronizace může vzniknout další spuštění obalu.

<a id="symbol-0ff9ec3e606a6baf"></a>
## Zjištění základního jazyka telefonu

`String? _detectOsLocaleBase()` · `SYMBOL-0ff9ec3e606a6baf`

Zdroj: `mobile/lib/main.dart`, řádky 66–76. Současná role: `_detectOsLocaleBase`.

**Účel:** Získá a normalizuje základní kód jazyka pro pozdější volbu serverem podporovaného locale.

**Vstupy a výchozí hodnoty:** Žádné parametry. Nejdřív čte platformDispatcher.locale.languageCode; jen při prázdném řetězci použije Platform.localeName.

**Výstup:** Neprázdný normalizovaný String, nebo null při prázdném výsledku či zachycené chybě. Tato funkce sama nevybírá cs/en.

**Postup a jednotky:** Rozdělí text podle podtržítka nebo pomlčky, vezme první část, ořízne mezery a převede ji na malá písmena. cs_CZ i cs-CZ proto vedou na cs.

**Stav a vedlejší účinky:** Pouze čtení prostředí; při chybě diagnostický výpis. Nic neukládá a neodesílá.

**Chyby a meze:** Try zachytí chyby čtení a normalizace a vrátí null. Nejde o validaci všech jazykových tagů: libovolný neprázdný první díl může projít do následné volby.

**Volající a souvislosti:** Přímo jej volá _syncLocaleToProfile. Neznámý neprázdný jazyk a nezjištěný jazyk mají v calleru odlišné důsledky.

**Čas a souběh:** Synchronní odečet právě dostupné locale hodnoty; sám nemá cache ani odběr pozdější změny jazyka.

<a id="symbol-9c544e980c0ad00d"></a>
## Zápis jazyka telefonu do serverového profilu

`Future<void> _syncLocaleToProfile()` · `SYMBOL-9c544e980c0ad00d`

Zdroj: `mobile/lib/main.dart`, řádky 86–106. Současná role: `_syncLocaleToProfile`.

**Účel:** Pokusí se sladit jazyk serverového profilu s jazykem telefonu bez opakovaného požadavku při shodě místní značky.

**Vstupy a výchozí hodnoty:** Bez parametrů. Hodnotu pro profil určí `jazykProfiluProServer` (`core/utils/jazyk_profilu.dart`): `cs` a `en` beze změny, slovenština `sk` na `cs` (RUN8 B1, je i ve vydaném APK 1.44.0+58) a jiný neprázdný kód na `en`. Nezjištěný základ null znamená konec bez požadavku.

**Výstup:** `Future<void>`. Nic nevrací jako potvrzení calleru. Místní značku zapisuje pouze při přesné shodě updated[locale] s odeslanou hodnotou.

**Postup a jednotky:** Detekuje jazyk, vybere cs/en, načte SharedPreferences a klíč profile_locale_synced. Při stejné hodnotě skončí. Jinak zavolá ProfileRepository.updateProfile s mapou locale a značku uloží jen při odpovídající serverové návratové hodnotě.

**Stav a vedlejší účinky:** Čte a případně zapisuje preferences, může odeslat změnu profilu a píše diagnostiku. Klíč v této funkci nemá suffix identity účtu; případné čištění při změně účtu patří jiné službě.

**Chyby a meze:** Chyby uvnitř try se zachytí a zalogují. Chybějící či odlišné pole odpovědi značku nepotvrdí. Shoda lokální značky neprověřuje znovu aktuální hodnotu na serveru ani nedokládá dokončení synchronizace jiných dat. Návratovou hodnotu setString nevyhodnocuje; normální dokončení await není samostatným důkazem trvalosti preference.

**Volající a souvislosti:** Spouští jej přihlašovací mikroúloha přes unawaited vedle časového pásma, IOB a diagnostiky. ProfileRepository a SharedPreferences zůstávají jeho vlastními závislostmi.

**Čas a souběh:** Asynchronní best-effort pokus bez vlastní periodické obnovy, zámku nebo generace účtu. Po vyhozené chybě hlavního sync může být v další iteraci znovu spuštěn.

<a id="symbol-ceb1fc20c9734700"></a>
## Obnovení souhlasů a následný pokus o odeslání chyb

`Future<void> _refreshDiagnosticsConsentAndFlush()` · `SYMBOL-ceb1fc20c9734700`

Zdroj: `mobile/lib/main.dart`, řádky 119–130. Současná role: `_refreshDiagnosticsConsentAndFlush`.

**Účel:** Seřadí pokus o obnovení souhlasů před pokus o flush diagnostické fronty.

**Vstupy a výchozí hodnoty:** Bez parametrů. Používá registrovaný ConsentsRepository a singleton ErrorTelemetry; návratovou mapu souhlasů zde sám nevyhodnocuje.

**Výstup:** `Future<void>`; neposkytuje výsledek souhlasu, počet odeslaných chyb ani potvrzení doručení.

**Postup a jednotky:** První samostatný try čeká na getGrantedMap. Po úspěchu i po zachycené chybě následuje druhý samostatný try s await ErrorTelemetry.instance.flush().

**Stav a vedlejší účinky:** Deleguje obnovení souhlasové cache a případné odeslání fronty; při každé zachycené chybě vypíše vlastní diagnostickou zprávu.

**Chyby a meze:** Selhání refresh samo neblokuje flush. Tento obal tedy negarantuje nově ověřený souhlas před odesíláním. Rozhodnutí, zda je podle dostupného stavu dovoleno cokoli odeslat, patří ErrorTelemetry; nelze je nahradit komentářem o pořadí.

**Volající a souvislosti:** Volá jej přihlašovací mikroúloha přes unawaited. Podrobnosti souhlasů a telemetrie jsou v samostatných příručkách; zde se nově nepřezkoumávají jejich celé implementace.

**Čas a souběh:** Uvnitř jedné invokace jsou pokusy sériové. Caller na celý obal nečeká, takže jiné startup úlohy i případná další invokace mohou probíhat souběžně.

<a id="symbol-f19ffb93380c7905"></a>
## Registrace zdroje licence přibaleného fontu

`void _registerBundledFontLicense()` · `SYMBOL-f19ffb93380c7905`

Zdroj: `mobile/lib/main.dart`, řádky 136–141. Současná role: `_registerBundledFontLicense`.

**Účel:** Přidá do Flutter LicenseRegistry poskytovatele textu licence přibaleného fontu.

**Vstupy a výchozí hodnoty:** Žádné parametry. Pevně registruje vlastní async generator, který odkazuje na asset assets/fonts/OFL.txt a značku Hanken Grotesk.

**Výstup:** void; při registraci nevrací text licence ani informaci, že se asset podařilo přečíst.

**Postup a jednotky:** Zavolá LicenseRegistry.addLicense s callbackem popsaným samostatně. Registrace callbacku sama není jeho iterace a nenačítá text assetu.

**Stav a vedlejší účinky:** Mění registr poskytovatelů licencí. Tato funkce nepublikuje licenci mimo aplikaci ani nemění registr fontů.

**Chyby a meze:** Nemá vlastní catch. Chyba pozdějšího načtení assetu patří budoucí iteraci callbacku, nikoli úspěšnému průchodu tímto registračním řádkem. Záznam není právním schválením celého produktu.

**Volající a souvislosti:** Volá ji main hned po WidgetsFlutterBinding.ensureInitialized; obsah poskytuje _registerBundledFontLicense.@addLicense:1.

**Čas a souběh:** Synchronní registrace před vytvořením vlastní error zóny. Čtení textu je odložené až na spotřebu generátoru.

<a id="symbol-14c836270b6d7c11"></a>
## Líné čtení textu fontové licence

`() async* -> Stream<LicenseEntry>` · `SYMBOL-14c836270b6d7c11`

Zdroj: `mobile/lib/main.dart`, řádky 137–140. Současná role: `_registerBundledFontLicense.@font_license_loader`.

**Účel:** Dodá registru jednu položku s úplným textem přibalené fontové licence.

**Vstupy a výchozí hodnoty:** Žádné parametry ani vlastní defaulty. Čte pevnou asset cestu assets/fonts/OFL.txt přes rootBundle.

**Výstup:** Asynchronní proud s jedním LicenseEntryWithLineBreaks pro balíček Hanken Grotesk, pokud čtení uspěje.

**Postup a jednotky:** Při iteraci async* čeká na loadString a potom yieldne vytvořenou položku. Neanalyzuje znění licence a nepřidává vlastní textová pravidla.

**Stav a vedlejší účinky:** Asynchronní čtení z asset bundle. Nemá síťový požadavek, DB zápis ani vlastní diskovou cache.

**Chyby a meze:** Nemá catch ani náhradní text. Chyba chybějícího či nečitelného assetu se může projevit při spotřebě proudu. Samotná registrace tak chybu nedokládá ani nevylučuje.

**Volající a souvislosti:** Je předán LicenseRegistry.addLicense registračním obalem. Zobrazení a spotřebu řídí Flutterův licenční mechanismus.

**Čas a souběh:** async* znamená odložené vykonání při iteraci, ne načtení už při startu. Zde není vlastní zámek ani garance jednorázového čtení za život aplikace.

<a id="symbol-93c599d471b7fac2"></a>
## Hlavní vstup a pořadí startu

`void main() async` · `SYMBOL-93c599d471b7fac2`

Zdroj: `mobile/lib/main.dart`, řádky 144–373. Současná role: `main`.

**Účel:** Připraví Flutter prostředí, obsluhy chyb a služby a potom spustí běžnou aplikaci nebo minimální chybovou obrazovku.

**Vstupy a výchozí hodnoty:** Žádné parametry. Používá systémové prostředí, singletony a závislosti getIt. Účet ani token nepřebírá jako argument.

**Výstup:** Asynchronní void vstup s vedlejším účinkem runApp. Při chybě společného DI/verzovacího bloku spustí MaterialApp s textem Init error a vrátí se před zbytkem startupu.

**Postup a jednotky:** Postupně: binding a licence; instalace debugPrint; lokální zóna; Flutter a platform handler; edge-to-edge; zachycený pokus obnovy secure storage; společné await configureDependencies a loadCurrentVersion; await IOB cache; tři úklidové/kontextové Future spuštěné bez čekání; zachycené await inicializace background CGM; až potom runZonedGuarded se samostatně popsanými callbacky.

**Stav a vedlejší účinky:** Instaluje globální callbacky, upraví styl systémových lišt a spouští služby, UI, úklid a pozdější síťové pokusy. Nečeká na DeviceContext.prime, úklid karantény ani exportů. DI registrace jsou vlastním modulem, nikoli znovu rozebrané tady.

**Chyby a meze:** Catch s výpisem DI init FAILED zahrnuje i loadCurrentVersion: stejná chybová obrazovka může nastat i po úspěšném configureDependencies. Chyba secure storage nebo background init má vlastní catch a pokračuje se. Celý main nemá jediný obalový catch a rané fáze nejsou uvnitř později vytvořené zóny.

**Volající a souvislosti:** Spouští lokální obaly a jejich callbacky. Vazby: AppVersionGate, SecureStorageRecovery, IobParametryService, BackgroundCgmService, AccountSwitchCleanup a KarantenaDb mají vlastní pravidla. Úspěšné runApp nepotvrzuje síťový přenos, dokončený úklid ani funkční background monitoring.

**Čas a souběh:** Některé kroky jsou await a jiné fire-and-forget. Main nečeká na dokončení přihlašovací mikroúlohy. Vlastní error zóna vzniká teprve po DI, IOB cache i pokusu background inicializace, proto neobaluje celý start. Výsledek volání setEnabledSystemUIMode zde také není awaitován.

<a id="symbol-7fabd7a2accefa25"></a>
## Zrcadlení debugPrint do diagnostiky

`(String? message, {int? wrapWidth}) -> void` · `SYMBOL-7fabd7a2accefa25`

Zdroj: `mobile/lib/main.dart`, řádky 157–162. Současná role: `main.@debug_print_capture`.

**Účel:** Přidá nenulovou zprávu do diagnostického bufferu a zachová předání původnímu debugPrint.

**Vstupy a výchozí hodnoty:** message je povinný poziční nullable String; wrapWidth je volitelný nullable pojmenovaný parametr, při vynechání null, bez explicitního výchozího inicializátoru. Uzavírá originalDebugPrint zachycený před přepsáním.

**Výstup:** void. Návratovou hodnotu bufferu ani původního tisku nevyhodnocuje.

**Postup a jednotky:** Je-li message různá od null, zavolá DiagnosticsService.instance.add(message). Potom vždy předá message a wrapWidth původní funkci, tedy i při null zprávě.

**Stav a vedlejší účinky:** Zápis diagnostického textu a původní tisk. Přímé volání zachyceného originalDebugPrint nevolá znovu samo sebe.

**Chyby a meze:** Try v main chrání instalaci callbacku, nikoli všechna jeho pozdější vykonání. Tělo callbacku nemá vlastní catch; nelze z něj samotného odvodit, že jakákoli chyba závislosti bude neškodná nebo že je každý log bezpečně uložen.

**Volající a souvislosti:** Main jej přiřadí globálnímu debugPrint. Obsah, kapacitu a redakci bufferu řeší DiagnosticsService, tento obal je znovu neimplementuje.

**Čas a souběh:** Synchronní callback při pozdějších výpisech, instalovaný před DI a zónou. Nemá vlastní frontu, await ani synchronizační zámek.

<a id="symbol-56993917dae0f546"></a>
## Zpracování chyby Flutter frameworku

`(FlutterErrorDetails details) -> void` · `SYMBOL-56993917dae0f546`

Zdroj: `mobile/lib/main.dart`, řádky 173–187. Současná role: `main.@flutter_error_handler`.

**Účel:** Vypíše stručnou Flutter chybu, předá ji dvěma diagnostickým službám a zachová standardní prezentaci chyby.

**Vstupy a výchozí hodnoty:** Jeden FlutterErrorDetails details bez defaultu. Pro text používá exception a případný stack; předává celý details oběma službám.

**Výstup:** void; nevrací úspěch odeslání ani rozhodnutí, zda byla chyba opravena.

**Postup a jednotky:** Vypíše rámec, exception a nejvýše prvních pět řádků stacku. Přes unawaited spustí CrashReporter.recordFlutterError a ErrorTelemetry.recordFlutterError. Nakonec zavolá FlutterError.presentError(details).

**Stav a vedlejší účinky:** Diagnostické výpisy, dva nečekané diagnostické pokusy a standardní prezentace. Samotné tělo neposkytuje souhlasové či redakční pravidlo těchto služeb.

**Chyby a meze:** Nemá vlastní catch a na diagnostické Future nečeká. Zachycení framework chyby není restart operace ani potvrzení, že aplikace zůstává funkční; presentError není vlastní opravný mechanismus.

**Volající a souvislosti:** Main jej přiřadí FlutterError.onError. CrashReporter a ErrorTelemetry mají samostatné fronty a zásady; nevydává se jejich celé aktuální ověření.

**Čas a souběh:** Pozdější synchronní callback frameworku, jehož diagnostické Future mohou doběhnout odděleně. Instalace je ještě před vlastní runZonedGuarded zónou.

<a id="symbol-4de9c4e98b87873c"></a>
## Obsluha PlatformDispatcher chyby

`(error, stack) -> bool` · `SYMBOL-4de9c4e98b87873c`

Zdroj: `mobile/lib/main.dart`, řádky 194–201. Současná role: `main.@platform_error_handler`.

**Účel:** Přidá diagnostický záznam o chybě předané platformním dispatcherem a výslovně ji neoznačí za zpracovanou.

**Vstupy a výchozí hodnoty:** Dva callback parametry error a stack bez explicitních typových anotací/defaultů v tomto literálu. Předává je ErrorTelemetry.recordUncaught se zdrojem platform_dispatcher.

**Výstup:** Vždy false při normálním dokončení těla, tedy signál nezpracováno. Není to výsledek telemetrického přenosu.

**Postup a jednotky:** Vypíše záhlaví a error, bez čekání spustí recordUncaught a vrátí false. Na rozdíl od Flutter handleru zde nevolá CrashReporter ani FlutterError.presentError.

**Stav a vedlejší účinky:** Diagnostický výpis a předání do telemetrické služby. Nevytváří vlastní síťový transport.

**Chyby a meze:** Vnější try v main pokrývá přiřazení handleru; samotné pozdější tělo nemá catch. False není potlačení původního chybového chování ani záruka, že zachytí všechny chyby z ostatních asynchronních cest.

**Volající a souvislosti:** Přiřazen přes WidgetsBinding.instance.platformDispatcher.onError. Vedle něj existují samostatné Flutter a zonové handlery.

**Čas a souběh:** Callback se vykoná až při příslušné platformní chybě. Future telemetrie není await; tento handler nemá vlastní retry ani čekání.

<a id="symbol-3ebd8c400e6f6e0c"></a>
## Synchronní tělo startup error zóny

`() -> void (synchronous callback)` · `SYMBOL-3ebd8c400e6f6e0c`

Zdroj: `mobile/lib/main.dart`, řádky 303–359. Současná role: `main.@startup_zone_body`.

**Účel:** Spustí kořen UI a naplánuje další startup činnosti už uvnitř vlastní error zóny.

**Vstupy a výchozí hodnoty:** Bez parametrů a explicitních defaultů. Čte singleton router a služby; přes getIt pracuje až v pozdější mikroúloze.

**Výstup:** Synchronní void callback, nikoli async funkce. Nevrací Future dokončeného startu ani prvního sync.

**Postup a jednotky:** Před runApp přidá PrichoziOdkazObserver s již samostatně popsaným callbackem. Spustí GlucoBiteApp, přes unawaited kontrolu verze a crash flush a poté naplánuje Future.microtask s přihlašovacím cyklem.

**Stav a vedlejší účinky:** Registruje observer, spustí UI a několik asynchronních úloh. Dokončení funkce neznamená dokončení těchto úloh; observer se zde nikde neodregistruje.

**Chyby a meze:** Nemá v těle vlastní catch. Chyby spadající do vytvořené zóny předává runZonedGuarded druhému callbacku, avšak rané kroky main před touto zónou sem nepatří. Samostatná async mikroúloha je teprve vnořená uvnitř tohoto synchronního těla; samotný callback na její dokončení nečeká.

**Současný kód** (HEAD `c11ab06b7`; není ve vydaném APK 1.44.0+58, je až od APK 1.45.0+59 a v 1.46.0+60): Po potvrzeném přihlášení mikroúloha navíc bez čekání volá `AppVersionGate.instance.checkServerRelease(getIt<ApiClient>().dio)` (P3 RUN9b): zjistí novější verzi vlastního serveru, chyba nic neblokuje a výsledkem je jen proužek.

**Volající a souvislosti:** Je prvním argumentem runZonedGuarded. Deep-link callback SYMBOL-e9b379c68e41fcd4 zůstává původní přijatou autoritou; nevzniká jeho druhá karta ani změna záznamu.

**Čas a souběh:** Synchronní tělo vytvoří pozdější asynchronní práci. Nečeká na verzi, crash frontu ani mikroúlohu a nepřidává vlastní zámek či rušení startupu.

<a id="symbol-30a811b01ff22d42"></a>
## Čekání na přihlášení a první synchronizace

`() async -> Future<void>` · `SYMBOL-30a811b01ff22d42`

Zdroj: `mobile/lib/main.dart`, řádky 322–358. Současná role: `main.@startup_auth_microtask`.

**Účel:** V omezeném počtu pokusů vyčká na přihlášení a po jeho zjištění zkusí první synchronizaci.

**Vstupy a výchozí hodnoty:** Žádné callback parametry. Čte AuthRepository.isAuthenticated a SyncService přes getIt. Pevná smyčka i=1 až 15, před každým pokusem čeká Duration(seconds:1).

**Výstup:** `Future<void>`, kterou plánující tělo samo neawaituje. Normální návrat ze sync ukončí celý cyklus bez testu result.success.

**Postup a jednotky:** Po delay v try čeká na isAuthenticated. Při false vypíše stav a pokračuje. Při true spustí pět unawaited úloh: časovou zónu, locale, obnovu IOB parametrů, kontrolu nové verze serveru `AppVersionGate.checkServerRelease` a souhlasy/flush. Kontrola verze serveru je v repozitáři a od APK 1.45.0+59 / 1.46.0+60 (APK 1.46.0+60 bylo u majitele nainstalované od 12. 11. 2026, dnes je u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62); předchozí APK 1.44.0+58 spouští jen první tři a souhlasy/flush, tedy čtyři úlohy. Potom await sync, vypíše result a return. Výjimku getteru či sync zachytí a pokračuje další iterací. Po vyčerpání všech 15 vypíše vzdání čekání.

**Stav a vedlejší účinky:** Může spouštět profilové zápisy, IOB/diagnostické pokusy a hlavní sync. Jestliže sync vyhodí chybu, již spuštěné úlohy se neruší a další úspěšné zjištění auth je může spustit znovu.

**Chyby a meze:** Normálně vrácený neúspěšný SyncResult není důvodem opakování v tomto kódu. Neexistuje vlastní timeout await getteru ani sync, cancellation či kontrola generace účtu. Řetězce `at ${i}s` a `after 15s` vypisují index pokusu, nikoli změřenou celkovou dobu.

**Volající a souvislosti:** Je naplánován zone body pomocí Future.microtask. Konkrétní přenosy, zámky a souhlasové rozhodování zůstávají odpovědností služeb. isAuthenticated je odečet pro větev, nikoli garance stále stejného přihlášení po všech await.

**Čas a souběh:** Maximum je 15 iterací s nejméně 1 s čekáním každé zahájené iterace plus čekání na getter/sync, nikoli 15 s wall-clock limit. Tyto fire-and-forget úlohy mohou běžet současně s hlavním sync i s dalšími iteracemi.

<a id="symbol-9cb6fcb605dc1a0b"></a>
## Obsluha neodchycené chyby startup zóny

`(Object error, StackTrace stack) -> void` · `SYMBOL-9cb6fcb605dc1a0b`

Zdroj: `mobile/lib/main.dart`, řádky 360–371. Současná role: `main.@startup_zone_error`.

**Účel:** Zaznamená neodchycenou chybu zachycenou vlastní startup zónou do dvou diagnostických systémů.

**Vstupy a výchozí hodnoty:** Povinné callback argumenty Object error a StackTrace stack bez defaultů. Celou dvojici předává dále; pro lidský výpis krátí jen stack.

**Výstup:** void; nemá návratové potvrzení doručení a výslovně neprovádí nový throw, restart nebo opakování původní operace.

**Postup a jednotky:** Vypíše error a prvních pět řádků stacku, potom přes unawaited spustí CrashReporter.recordZoneError a ErrorTelemetry.recordUncaught.

**Stav a vedlejší účinky:** Diagnostické výpisy a dva předávací pokusy bez čekání. Souhlas, redakci, frontu a případnou síť řeší tyto služby.

**Chyby a meze:** Vlastní tělo nemá catch ani await diagnostických Future. Rozsah zachytávání určuje vytvořená zóna; chyba v rané DI či background inicializaci se tím zpětně neobalí. Přítomnost handleru nedokládá zotavení UI ani bezeztrátový zápis chyby.

**Volající a souvislosti:** Je druhým argumentem runZonedGuarded, odděleným od prvního synchronního zone body a od Flutter/PlatformDispatcher handlerů.

**Čas a souběh:** Pozdější callback pro chybu příslušné zóny. Není novým časovačem ani zámkem, na dokončení reportovacích úloh nečeká.

## Konkrétní příklady řízení

Všechny následující příklady mají stav **NOT_EXECUTED**. Očekávání jsou ručně odvozená ze zdroje; nejde o test Flutteru, služeb, sítě nebo telefonu.

| Příklad a funkce | Syntetická situace | Očekávaná větev |
|---|---|---|
| [MAIN14-01](#symbol-00e0dea4e830c030) | Služba initAtStartup normálně skončí. | Obal jednou deleguje a vrací void; sám nečeká na profilový síťový zápis. |
| [MAIN14-02](#symbol-494a4c2c19ee371c) | syncAtStartup normálně vrátí outcome failed. | Obal vypíše jeho jméno a normálně dokončí Future\<void>; nevyrobí další vlastní potvrzovací hodnotu. |
| [MAIN14-03](#symbol-0ff9ec3e606a6baf) | OS zdroj poskytne cs_CZ. | Normalizovaný základ je cs. Při prázdném Flutter languageCode se nejdřív použije Platform.localeName. |
| [MAIN14-04](#symbol-0ff9ec3e606a6baf) | Čtení locale vyhodí chybu nebo po normalizaci zůstane prázdný text. | Zachycená chyba či prázdný výsledek vede na null, nikoli na automatické cs nebo en. |
| [MAIN14-05](#symbol-9c544e980c0ad00d) | Základ je de a místní značka neodpovídá en. | Vybere en a zkusí updateProfile. Pouze přesná návratová hodnota locale=en dovolí pokus o zápis značky. |
| [MAIN14-06](#symbol-9c544e980c0ad00d) | Základ je null, anebo značka už odpovídá vybranému locale. | V prvním případě končí před preferences; ve druhém před updateProfile. Nejde o nové čtení serverového profilu. |
| [MAIN14-07](#symbol-9c544e980c0ad00d) | Server normálně vrátí mapu bez locale nebo s odlišnou hodnotou. | Potvrzovací značka se v této větvi nezapisuje; další spuštění proto může pokus zopakovat. |
| [MAIN14-08](#symbol-ceb1fc20c9734700) | getGrantedMap vyhodí zachycenou chybu. | Po diagnostickém výpisu následuje samostatný pokus flush; o povolení odesílání rozhoduje telemetrická služba. |
| [MAIN14-09](#symbol-f19ffb93380c7905) | main zaregistruje poskytovatele licence, ale nikdo jeho proud neiteruje. | Registrovaný callback zatím nečte OFL.txt; registrace není potvrzené načtení licence. |
| [MAIN14-10](#symbol-14c836270b6d7c11) | Spotřebitel iteruje proud a loadString uspěje. | Proud vydá jednu položku s textem a názvem Hanken Grotesk. Při chybě čtení zde není náhradní text. |
| [MAIN14-11](#symbol-93c599d471b7fac2) | DI uspěje, ale loadCurrentVersion ve stejném try vyhodí chybu. | Zobrazí se minimální Init error UI a startup se vrátí před IOB cache, background inicializací i vlastní zónou. |
| [MAIN14-12](#symbol-93c599d471b7fac2) | BackgroundCgmService.initialize vyhodí zachycenou chybu. | Vypíše se varování a pokračuje se k hlavnímu UI. Tento průchod nepotvrzuje funkční background monitorování. |
| [MAIN14-13](#symbol-7fabd7a2accefa25) | Callback dostane message=null. | Nepřidává zprávu do DiagnosticsService, ale pořád předá null i wrapWidth původnímu debugPrint. |
| [MAIN14-14](#symbol-56993917dae0f546) | Flutter details obsahuje deset řádků stacku. | Krátký výpis použije nejvýše prvních pět; diagnostickým službám se předá celý details a pak se volá presentError. |
| [MAIN14-15](#symbol-4de9c4e98b87873c) | Platformní callback normálně dokončí tělo. | Vrátí false bez čekání na diagnostickou Future; neprohlásí chybu za zpracovanou. |
| [MAIN14-16](#symbol-3ebd8c400e6f6e0c) | První callback runZonedGuarded proběhne normálně. | Spustí UI a naplánuje asynchronní práci; jeho vlastní synchronní návrat nečeká na první sync. |
| [MAIN14-17](#symbol-30a811b01ff22d42) | Všech patnáct odečtů isAuthenticated vrátí false. | Proběhne patnáct zahájených iterací s vlastními delay a await; závěrečný text „after 15s“ není změřený timeout. |
| [MAIN14-18](#symbol-30a811b01ff22d42) | Auth je true a sync normálně vrátí SyncResult s success=false. | Výsledek se vypíše a return ukončí smyčku. Tato větev netestuje success a nepokračuje dalším pokusem. |
| [MAIN14-19](#symbol-30a811b01ff22d42) | Auth je true, doplňkové úlohy byly spuštěny a await sync vyhodí chybu. | Catch dovolí další iteraci; již spuštěné doplňky se neruší a při dalším true se mohou spustit znovu. |
| [MAIN14-20](#symbol-9cb6fcb605dc1a0b) | Vlastní zóna předá chybu svému druhému callbacku. | Zaloguje se zkrácený stack a naplánují dva reportovací pokusy. Není to restart, retry původní operace ani důkaz doručení reportů. |

## Meze a dohledatelnost

Stabilní callbackové identity jsou propojené s pojmenovanými rolemi a vlastním místem definice. `main.@runZonedGuarded:1` označuje synchronní tělo na řádcích 300–351; vlastní async mikroúloha je samostatnou rolí na 319–350. Signatury a rozsahy zde odpovídají ručnímu čtení zdroje.

Podrobné zdrojové otisky, doslovné předobrazy a kontrola kompozice jsou v pracovním manifestu. Tato reference nezahrnuje nový test na telefonu, síťový přenos, bezpečnostní či klinické schválení nebo novou úplnou kontrolu všech volaných služeb.
