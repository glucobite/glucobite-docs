# Síťové požadavky, přihlášení a změna účtu

[Technická příručka](README.md) · [Přihlášení](prihlaseni-mobilu.md) · [Synchronizace](synchronizace.md) · [Úplná reference](../reference/mobile/sitova-vrstva.md)

Síťová vrstva připojuje k požadavkům klientů dostupné přihlašovací údaje a rozlišuje selhání jednoho požadavku od ukončení celé relace. Odhlášení zastavuje místní sběr na pozadí a vyvolává širší úklid. Jednotlivá chyba sítě proto neznamená automaticky odhlášený účet.

## Čtyři cesty požadavku

| Cesta | Konstrukce a použití | Co přidává |
|---|---|---|
| Běžné API | `ApiClient.create`, registrace v `injection.dart` | Runtime adresa serveru, trvalá cookie jar, autentizace, diagnostická telemetrie |
| Přihlášení / obnova | Samostatné Dio v `injection.dart` pro `AuthApi` | Stejná runtime adresa a cookie jar, žádný AuthInterceptor |
| Retry po obnově | Nové Dio uvnitř `AuthInterceptor.onError` | Původní options s novým Bearer tokenem; žádné explicitně přidané interceptory |
| Dotaz na verze | Samostatné Dio v `AppVersionGate.checkAtStartup` | Veřejný GET s 6s connect/receive timeoutem; [vlastní výklad](verze-mobilu.md) |

Běžný klient vytvoří v aplikačním dokumentovém adresáři `.cookies/` a používá `PersistCookieJar(FileStorage(...))`. Pořadí je `CookieManager → AuthInterceptor → ErrorTelemetryInterceptor`. Základní adresu čte z aktuálního `ServerConfig.baseUrlProDio`; connect i receive timeout činí 15 s a výchozí content type je JSON. Timeout jedné fáze není celkovou horní mezí operace s obnovou a opakováním.

Dosažitelný start v `main` čeká na `configureDependencies`. DI nejprve načte AccountScope a `ServerConfig.nacti`, teprve potom vytvoří běžný klient. `ApiClient.create` i oddělené authDio volají `ServerConfig.pripojDio`; oběma se při pozdější změně origin přepíše základní adresa. Sdílejí jednu cookie jar, authDio však nemá hlavní AuthInterceptor. Samotná create konfiguraci nenačítá, neověřuje hosta a neposílá přihlašovací požadavek.

Při neznámém origin dává konfigurace prázdný baseUrl. Tato hodnota není potvrzená platná adresa a sama nezakazuje všechny případné absolutní URL jiných klientů. Zápis do BaseOptions také není zámek účtu, zrušení rozběhnutého požadavku nebo důkaz atomického přesměrování celého IO. Úplné ověření DI, platformního úložiště a skutečných requestů se zde neprovedlo; [aktuální karta create](../reference/mobile/sitova-vrstva.md#symbol-d708e32c3463e72b) přesně vymezuje vlastní jednotku.

Oddělené AuthApi brání tomu, aby obnovovací požadavek vstoupil do právě běžícího vlastního interceptoru. Callback obnovy volá `AuthApi.refresh`, callback konečného odmítnutí `AuthRepositoryImpl.forceLogout`: místní úklid bez dalšího serverového logout požadavku. `createForTest` pouze zabalí dodané objekty, produkční interceptory ani parametry nepřipojí.

## Před odesláním

1. Kromě **přesné** konstanty login/refresh se načte token. Nenulová hodnota přepíše `Authorization`; i prázdný řetězec vytvoří `Bearer `.
2. Do `extra.gb_generace_tokenu` se uloží aktuální generace po dokončení čtení. Chyba zápisu do neměnné mapy se ignoruje.
3. Známá verze se doplní do `X-App-Version`.
4. Celočíselná neplatná `extra.gb_generace` způsobí lokální `cancel` s důvodem `ZmenaUctuBehemPozadavku`; jinak požadavek pokračuje.

Vynechání přidání hlavičky nemaže hlavičku, kterou požadavek už obsahoval. Platí to pro login/refresh, nenalezený token i neznámou verzi. Výjimka cest nenormalizuje lomítko, absolutní URL ani query. Skutečné AuthApi má samostatného klienta; zde jde o pravidla interceptoru, pokud k němu taková cesta přijde.

## Dvě různé generace

| Značka | Vznik | Význam |
|---|---|---|
| `gb_generace` | Výslovně volající přes `GeneraceUctuPozadavku.oznacit` | Ve které relaci vznikla data; zastarání zabrání odeslání |
| `gb_generace_tokenu` | Interceptor po čtení tokenu | Snímek generace pro řešení 401; sama nezakazuje první odeslání |

Generace jsou celá čísla procesu spravovaná [AccountScope](../reference/mobile/ucet-scope.md), nikoli ID uživatele nebo JWT claimy. String či double v `gb_generace` se považují za chybějící vazbu. `oznacit` kopíruje extra, zachová ostatní volby a vstupní mapu nemění.

Ochrana se zapíná po jednotlivých voláních. Vybrané větve SyncService předávají generaci do options a rozpoznávají lokální zrušení; trvalost položky fronty musí zajistit daná synchronizační větev. Pomůcka sama nemá databázi, CancelToken ani posluchač.

Kontroly jsou opakované porovnání, nikoli atomický zámek. Izolovaný scénář doložil, že změna generace uvnitř započatého zápisu nového tokenu nezruší zápis, přestože následné retry zastaví. Jiný scénář vrátil starší syntetický token z opožděného čtení: nevázaný požadavek dostal novou značku a pokračoval, vázaný byl odmítnut. To vymezuje záruku kódu; samo to nedokládá skutečný únik dat mezi účty na telefonu.

## Rozhodování při chybě

```mermaid
flowchart TD
    A[Chyba běžného požadavku] --> B{HTTP 426?}
    B -->|ano| C[Nastavit povinnou aktualizaci a předat chybu]
    B -->|ne| D{401 a běžná cesta?}
    D -->|ne| E[Předat původní chybu]
    D -->|ano| F{Token přítomen a generace platí?}
    F -->|ne| E
    F -->|ano| G[Obnovit přes samostatné AuthApi]
    G --> H{Výsledek obnovy}
    H -->|dočasná nebo neznámá chyba| E
    H -->|první odmítnutí 401 nebo 403| I[Po 2 s ověřit účet a obnovit podruhé]
    I --> H
    H -->|druhé odmítnutí| J[Při stejné generaci místní forceLogout]
    J --> E
    H -->|nový token| K[Ověřit generaci a uložit token]
    K --> L[Ověřit generaci a zopakovat původní request]
    L -->|úspěch| M[Předat novou odpověď]
    L -->|Dio chyba| E
```

| Situace | Výsledek |
|---|---|
| Původní 403 nebo 5xx | Bez refresh; původní chyba dál |
| 401 login/refresh nebo chybějící místní token | Bez další obnovy |
| Zastaralá generace | Původní chyba; žádná obnova ani odhlášení nového účtu |
| Refresh timeout, síť, cancel, unknown, certifikát | Původní 401; žádné odhlášení ani druhý pokus |
| Refresh badResponse kromě 401/403 | Stejně dočasná chyba, včetně 429/5xx |
| Refresh badResponse 401/403 | Druhý pokus po 2 s; dvojí odmítnutí stejné relace vede k místnímu logout |
| Úspěšný refresh, Dio chyba retry | Token zůstává; vrátí se původní 401 bez dalšího refresh |
| 426 | Globální povinná výzva ještě před kontrolou tokenu/generace |

Auto-login v repository se liší: může provést druhý pokus i po dočasné Dio chybě a pro odmítnutí posuzuje status bez podmínky typu badResponse. Počty pokusů nelze mezi cestami zaměňovat.

## Opakování a meze chybových cest

Retry používá původní RequestOptions: metodu, tělo, query, další hlavičky i extra; přepisuje Authorization. Novému Dio předá base URL a dva timeouty, ale nepřidá CookieManager, AuthInterceptor ani ErrorTelemetryInterceptor. Existující cookie hlavička může být v options; to není důkaz přítomnosti cookie manageru ani uložení Set-Cookie z retry.

Volající při Dio chybě retry dostane původní 401 místo konečné chyby druhého pokusu. Idempotenci opakovaného zápisu musí zajistit konkrétní endpoint a jeho klíče.

Výjimka z onLogout, ne-Dio chyba retry nebo chybný typ polí 426 mohou ukončit metodu bez next/resolve. Stejně může uniknout chyba čtení tokenu v onRequest. Ověřeno bylo nedokončení našeho zaznamenávajícího handleru; nebylo tím prokázáno zamrznutí skutečné fronty Dio.

## Konstanty cest

Koncová lomítka jsou součástí klientského kontraktu. Seznam není úplným inventářem serverových endpointů.

| Skupina | Konstanty a hodnoty |
|---|---|
| Přihlášení | `loginPath=/api/v1/auth/login`, `registerPath=/api/v1/auth/register`, `refreshPath=/api/v1/auth/refresh`, `logoutPath=/api/v1/auth/logout`, `mePath=/api/v1/auth/me` |
| Heslo | `requestResetPath=/api/v1/auth/request-reset`, `resetPasswordPath=/api/v1/auth/reset-password`, `changePasswordPath=/api/v1/auth/change-password` |
| Jídla | `mealEventsPath=/api/v1/meal-events/`, `mealsPath=/api/v1/meals/`, `mealCategoriesPath=/api/v1/meal-categories/` |
| Měření a dávky | `glucoseReadingsPath=/api/v1/glucose/readings/`, `insulinDosesPath=/api/v1/insulin/doses/` |
| Čtení změn | `syncPullPath=/api/v1/sync/pull/`, `syncPullV2Path=/api/v1/sync/pull/v2` |
| Diagnostika | `crashReportPath=/api/v1/crash-report`, `appErrorsPath=/api/v1/app-errors`, `monitorHeartbeatPath=/api/v1/monitor-heartbeat` |
| Dexcom | `dexcomConnectPath=/api/v1/dexcom/connect`, `dexcomDisconnectPath=/api/v1/dexcom/disconnect`, `dexcomStatusPath=/api/v1/dexcom/status` |
| Libre | `libreConnectPath=/api/v1/libre/connect`, `libreDisconnectPath=/api/v1/libre/disconnect`, `libreStatusPath=/api/v1/libre/status` |

Používaná konstanta obecného sync push není přítomná; mobil posílá entity na přímé endpointy. Skutečná adresa konkrétní instance není veřejný příklad pro dalšího provozovatele. Dokumentace používá nefunkční `https://synthetic.invalid`.

## Důkazy

Sedm původních modulů prošlo 87/87 izolovanými kontrolami. Dio, handlery, úložiště, generace, cookie jar, adresáře, platforma a telemetrie byly výslovně nahrazené v paměti; požadované 2s čekání bylo zaznamenáno a zkráceno. Neproběhl skutečný HTTP požadavek, zásah do cookies telefonu ani odhlášení účtu. [Telemetrie](http-telemetrie.md), [verze](verze-mobilu.md) a [evidence vydání](../zmeny/vydani.md) vymezují návaznosti. Současná změna runtime adresy a registrace create je navíc přezkoumaná staticky z 29. 10. 2026. Dřívějších 87 kontrol není novým vykonáním této změny; bounded DI wiring není individuálním uzavřením všech registrací.

Běžný klient a authDio používají runtime adresu ze ServerConfig; nezískávají ji přímo jako neměnnou ApiConstants.baseUrl. Vstup z buildu `GB_API_BASE_URL` má svou roli při výchozí konfiguraci a migraci, není celým současným směrováním telefonu. Podmínky vlastní adresy, priority pozadí, prázdné hodnoty a debug/release rozlišuje přijatá kapitola [adresa serveru a ladicí mobil](adresa-serveru-a-ladici-mobil.md). Její ServerConfig a další klienty tato úzká kontrola nepřebírá znovu.