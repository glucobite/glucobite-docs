# Jak se v telefonu sestaví sdílené služby

[Technická příručka](README.md) · [Architektura](architektura.md) · [Reference jednotlivých funkcí](../reference/mobile/sestaveni-zavislosti.md)

Při startu GlucoBite nejprve připraví společné objekty pro místní data, přihlášení, komunikaci, oznámení a připojená zařízení. Obrazovky tak mohou používat stejnou databázi, stejné připojení k serveru a stejný stav účtu. Místo, které tyto objekty vytváří a propojuje, je `mobile/lib/injection.dart`. Registr `getIt` zprostředkuje jejich nalezení podle typu; nevytváří tím automaticky novou instanci při každém použití.

Kapitola popisuje současnou implementaci startu. [Evidence vydání](../zmeny/vydani.md) samostatně rozlišuje stav zdrojů, sestavení a instalace. Přítomnost služby v registru sama nepotvrzuje její úspěšné připojení, přihlášení nebo běh na pozadí.

## Pořadí startu

`main` čeká na `configureDependencies`. Ještě před ním nastavuje záchyt diagnostiky, časové pásmo a provádí kontrolu zabezpečeného úložiště. Po jeho úspěchu pokračuje načtením verze aplikace, cache parametrů IOB a přípravou dalších služeb. Hlavní aplikace se vykreslí až následně.

```mermaid
flowchart TD
    A[main: základ Flutteru, diagnostika a kontrola úložiště] --> B[configureDependencies]
    B --> C[Databáze, repository a základní místní služby]
    C --> D[Načtení účtu a adresy serveru]
    D --> E[Migrace nastavení a vzhled aplikace]
    E --> F[Dva síťové klienty a repository přihlášení]
    F --> G[Konektivita, oznámení, DAO a klienti integrací]
    G --> H[Zahájení samostatných přihlášení Libre a Dexcom]
    H --> I[Health Connect, fotografie a synchronizační služba]
    I --> J[Profil, souhlasy, zásoby, pera a relace senzoru]
    J --> K[Registrace líných služeb AI]
    K --> L[Návrat Future: další příprava v main a vykreslení]
    H -. dokončení nezávislé na návratu DI .-> M[Poller, ponechání novější relace nebo odmítnutí starého výsledku]
    B -. chyba čekané inicializace .-> N[Minimalistická obrazovka Init error]
```

Vygenerovaný `injection.config.dart` dnes pouze vytvoří `GetItHelper` a vrátí předaný registr. Konkrétní zde popsané služby registruje ruční `configureDependencies`. Anotace `@InjectableInit` sama nedokládá, že je všechny vytváří generátor.

## Databáze, účet a adresa serveru

Start vytvoří jeden `AppDatabase` a předá jej dvěma repository jídel. Dále registruje `UserSettingsService` a stávající procesové instance `CrashReporter.instance`, `DiagnosticsService.instance` a `ErrorTelemetry.instance`. Zpřístupnění týchž instancí v registru nenahrazuje jejich vnitřní pravidla souhlasů nebo sanitizace.

`AccountScope.load` musí skončit před registrací načteného scope. Poté se čeká na `ServerConfig.nacti`, tedy na přípravu adresy a související identity serveru. Teprve následně vznikají oba klienty Dio. Výchozí identita účtu a načtená adresa jsou dvě související vrstvy; kontrolu přihlášení či definitivní změnu účtu dokončuje [repository přihlášení](prihlaseni-mobilu.md).

Následuje migrace starých notifikačních klíčů a načtení `AppSettingsNotifier`. Vytvoření databázového objektu v tomto modulu není dokladem, že již byly otevřeny a prověřeny všechny jeho tabulky. Volání `mealRepo.seedIfEmpty` je zakomentované: tento start nevkládá ukázkový katalog jídel.

## Dvě síťové cesty a obnova relace

`ApiClient.create` dostane `AuthInterceptor` pro běžné požadavky. Samostatný `authDio` používá stejný `CookieJar`, adresu `ServerConfig.baseUrlProDio` a stejné připojovací a přijímací timeouty, ale nemá tento interceptor. Přidává pouze `CookieManager`. Oba klienty se připojí k mechanismu změny adresy serveru.

Oddělená cesta umožní, aby callback interceptoru zavolal `AuthApi.refresh`, aniž by obnovovací požadavek čekal ve stejné frontě interceptoru na dokončení právě probíhající obsluhy chyby. Callback odhlášení deleguje na `authRepo.forceLogout`; v tomto místě nepoužívá plné serverové `logout`.

`AuthApi` navíc dostává čtečku zabezpečeného zrcadla obnovovacího tokenu. Samotné předání callbacku token nečte ani neposílá. Inicializace `AuthStateNotifier` používá jen podmínku „uložený přístupový token není null“; tento krok neověřuje platnost JWT, serverovou session ani shodu aktuálního účtu. Podrobnosti řeší [síťová vrstva](sitova-vrstva.md) a [platnost přihlášení](../reference/mobile/platnost-prihlaseni.md).

## Připojení CGM se dokončuje souběžně

Libre může zahájit startovní přihlášení, pokud jsou uložený e-mail a heslo oba nenull a neprázdné. Dexcom navíc vyžaduje uložený příznak připojení a neprázdné uživatelské jméno a heslo. DI zde nečeká na dokončení těchto přihlášení. Úspěšný návrat `configureDependencies` proto neznamená, že již existují čerstvá data CGM.

U Libre se před přihlášením zachytí generace účtu. Po úspěchu se znovu posoudí uložené údaje a generace, poté se načtou spojení a posouzení se opakuje. Výsledek může vyžadovat zahození právě získané relace, ponechání novějšího ručního připojení nebo pokračování. Samotná změna generace není dostatečným důvodem k zastavení; rozhodující je kombinace se stavem uložených údajů. Po připojení se historie může doplňovat samostatně. O startu polleru rozhoduje `lluSpustitPollerPoStartu` i tehdy, když obvyklé spojení není dostupné.

Dexcom zachytí také epochu relace služby. Neúspěšný výsledek pro již neplatnou epochu pouze zahodí a nevytvoří hlášení neúspěšného přihlášení. Při úspěchu posoudí uložený příznak, uživatele a generaci účtu: může relaci zahodit v paměti, ponechat novější stav nebo spustit poller. Po pokračování odstraňuje čas příznaku neúspěšného přihlášení. Běžný neúspěch naopak zapíše aktuální čas do `PrefKeys.dexcomLoginFailedAt`; zápis i odstranění příznaku mají vlastní zachycení chyby.

Callbacky neposkytují globální zámek celého startu. U Dexcom zdejší následné porovnání pracuje s příznakem připojení a uživatelským jménem, nikoli s opětovným porovnáním všech polí hesla a regionu. Čtení zabezpečeného úložiště má své vlastní fallbacky. Přesný význam stavů a ochrany poskytují [reference přihlášení CGM](../reference/mobile/sestaveni-zavislosti.md#cgm) a [životní cyklus zdrojů](cgm-zivotni-cyklus.md).

## Které objekty se sdílejí

Základní DAO používají společnou databázi. Klienti profilu, zásob, laboratoře, souhlasů, potravin, výzkumného darování a zařízení dostávají stejný autentizovaný `apiClient.dio`. Samostatná instance síťového klienta tak nevzniká pro každou obrazovku. Přesné typy všech registrací jsou v [referenční tabulce](../reference/mobile/sestaveni-zavislosti.md#registrace).

Fotografie, čekárna obnovení katalogového jídla a jeho fotografická fronta se registrují před synchronizační službou. `SyncService` přebírá databázi, konektivitu, nastavení, DAO a sdílené služby katalogu. V této funkci se nejprve zavolá `startListening`, pak se čeká na `loadLastSync` a až poté se synchronizační služba zaregistruje. Samotné nastavení posluchače není potvrzením dokončeného přenosu.

`HealthConnectForegroundSync` dostane čtečku dne a dva odesílací callbacky nad stejným `HealthConnectService`. Denní callback má kontextový typ `Future<bool> Function(HealthConnectData)`, tepový `Future<bool> Function(List<HRDataPoint>)`. Oba přímo vracejí Future delegované metody; nejde o void obaly ani výpočet nového souhrnu. Tato registrace sama nečte zdravotní data ani nespouští Health Connect v pozadí. Události popředí a jejich brzdy popisuje [samostatná reference](../reference/mobile/health-connect-popredi.md).

Pera a relace senzoru dostávají také `AccountScope`. Statické hooky `UserSettingsService.onPenConfigsChanged` a `onPenConfigRemoved` se připojí k téže instanci `PenConfigSyncService`. Nastavení hooku samo neznamená odeslání dat; teprve pozdější událost vyvolá příslušnou metodu. Registrace služeb připomínek podobně není jejich naplánováním.

`SiwcSluzba` a `AsistentKatalogu` jsou líné registrace. První lookup může vytvořit jejich instanci; tato funkce nevyvolává jejich přihlášení ani AI požadavek. Popis produktové dostupnosti asistenta má vlastní [kapitolu](../uzivatel/asistent-katalogu.md); samotná registrace neřeší stav jeho přepracování nebo dostupnost externí služby.

## Selhání a opakované spuštění

Funkce nemá vlastní společný `try/finally`, rollback registrací ani reset registru. Selhání čekaného kroku přeruší zbývající start, přičemž dříve vytvořené instance, posluchače a již zahájené asynchronní přihlášení mohou existovat dál. `main` zachytí chybu DI ve společném bloku s načtením verze a ukáže jednoduchou aplikaci s textem `Init error: …`; hlavní `GlucoBiteApp` v této větvi nespustí.

To není automatický opravný průvodce. Tentýž proces nemůže bezpečně opakovat celou funkci jen proto, že první pokus skončil chybou: kód nepřeskakuje existující registrace ani nepřiděluje nový izolovaný kontejner. Také nemá celkový časový limit všech čekaných inicializací. Dvě CGM pokračování mají vlastní čas dokončení a jejich chyby zde nejsou obalené společným `.catchError`.

## Jak byl popis zkontrolován

Pořadí a třináct vlastních funkcí či callbacků jsou doložené statickým čtením ručního modulu. Vygenerovaný vstup a vymezené místo volání v `main` slouží jako kontext. Služby mají samostatné reference; tento popis nepřebírá jako nově provedené jejich starší testy a nepotvrzuje běh konektivity, skutečné frontování Dio, doručení oznámení ani připojení přístroje.
