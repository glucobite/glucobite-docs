# Vlastní nativní části forku health

[Údržba forku](../../vyvoj/health-fork.md) · [Převzatá knihovna](health-upstream.md) · [Chybová cesta](../../technika/health-fork-chybove-vetve.md) · [Použití Health Connect](../../uzivatel/health-connect.md)

Vlastník: mobilní a nativní integrace. Platnost: [jediná matice vydání](../../zmeny/vydani.md). Každá níže uvedená jednotka byla čtena v celém aktuálním zdroji; kontrola je statická, bez nového běhu Androidu, Gradle či zdravotních dat. Přesné otisky a původ jsou v pracovní evidenci. Tři sekundární deklarace nejsou další tři funkce.

## Jak číst tuto referenci

Požadavek prochází cestou Flutter `Health` → `flutter_health` → `HealthPlugin` → helper → Android Health Connect → odpověď → služba aplikace. Vlastní části upravují zacházení s chybou; nezměněné helpery zůstávají [převzatou skupinou](health-upstream.md). API přítomné v knihovně není automaticky dosažitelná obrazovka GlucoBite.

<a id="symbol-65cc979f06e0860b"></a>

## glucoBiteCoroutineExceptionHandler.@callback:uncaughtException

ID: `SYMBOL-65cc979f06e0860b`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/GlucoBiteSafety.kt`, řádky 58–65 tohoto snímku.

```kotlin
(CoroutineContext, Throwable) -> Unit
```

**Účel.** Zaznamená nezachycenou chybu korutiny pluginu, která dorazila do handleru scope.

**Vstupy.** Kontext korutiny se ignoruje; throwable je nenulový Throwable, jeho třída, zpráva a stack trace. Nejde o měření.

**Výsledek.** Unit; nevytvoří odpověď MethodChannel.Result ani náhradní zdravotní hodnotu.

**Postup.** Dvakrát zavolá Log.e: nejprve třída a zpráva, potom stackTraceToString. Neprovádí restart ani opakování.

**Vedlejší účinky.** Zapisuje diagnostiku pod FLUTTER_HEALTH::GLUCOBITE. Text může obsahovat údaje dodané původní výjimkou.

**Chyby a zotavení.** Nemá vlastní try/catch pro logování; neobnovuje již selhanou korutinu a není globální ochranou všech vláken.

**Volající a návaznosti.** CoroutineExceptionHandler uložený v glucoBiteCoroutineExceptionHandler, připojený v HealthPlugin.onAttachedToEngine; může obsloužit i Error z jinak převzatých helperů.

**Životní cyklus a souběh.** Volá jej korutinová infrastruktura po nezachyceném selhání; SupervisorJob odděluje chyby dětí. Čekající Dart Future tím sám neskončí.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-b931a5450f3d41a7"></a>

## safeReplyError

ID: `SYMBOL-b931a5450f3d41a7`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/GlucoBiteSafety.kt`, řádky 67–84 tohoto snímku.

```kotlin
internal fun safeReplyError(result: MethodChannel.Result, where: String, e: Throwable): Unit
```

**Účel.** Pokusí se doručit zachycené nativní selhání jako chybovou odpověď konkrétnímu Dart volání.

**Vstupy.** result je callback původního požadavku, where je název operace a e původní nenulový Throwable; žádná jednotka zdravotní hodnoty.

**Výsledek.** Unit; při doručení vznikne v Dartu PlatformException s code HEALTH_CONNECT_NATIVE, zprávou where: SimpleName: message a details=null.

**Postup.** Nejprve loguje úplné jméno třídy, zprávu a stack trace; až potom uvnitř try volá result.error. Throwable při této odpovědi zachytí a zapíše Log.w.

**Vedlejší účinky.** Loguje chybu a pokouší se dokončit již existující odpověď. Nic nezapisuje do zdravotní databáze a nespouští další čtení.

**Chyby a zotavení.** Vnitřní catch kryje result.error, ne předchozí sestavení textu a dvě Log.e. Při už odeslané či zaniklé odpovědi jen varuje; doručení negarantuje.

**Volající a návaznosti.** Šest chybových větví oprávnění/dostupnosti v HealthDataOperations a HealthDataReader.getData; revokePermissions tento helper nepoužívá.

**Životní cyklus a souběh.** Běží v kontextu volajícího catch. Nevede čítač odpovědí, zámek, časový limit ani retry; opakované volání může pouze narazit na již odeslanou odpověď.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-4588b78a0d869d4e"></a>

## HealthDataOperations

ID: `SYMBOL-4588b78a0d869d4e`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 17–410 tohoto snímku.

```kotlin
class HealthDataOperations(private val healthConnectClient: HealthConnectClient, private val scope: CoroutineScope, private val healthConnectStatus: Int, private val healthConnectAvailable: Boolean)
```

**Účel.** Vlastní nativní administrativní rozhraní Health Connect a přidává lokální ošetření sedmi korutin.

**Vstupy.** Konstruktor přebírá klienta, sdílený scope a dva snapshoty dostupnosti. Jednotlivé metody přijímají MethodCall a konkrétní Result.

**Výsledek.** Instance, která vrací stav oprávnění, dostupnosti nebo výsledky administrativních operací. Vlastní změna nevytváří nová měření.

**Postup.** HealthPlugin.initializeHelpers ji vytvoří po dostupném klientovi; onMethodCall směruje metody. Sedm upravených launch těl zachytí Throwable; převzaté mazací operace mají jinou smlouvu.

**Vedlejší účinky.** Volá systémového poskytovatele, zapisuje logy a může odebrat oprávnění nebo přes převzaté metody mazat zdravotní záznamy. Fork nemění úspěšnou větev těchto operací.

**Chyby a zotavení.** Argumentové casty a příprava seznamu oprávnění mohou selhat před launch. Historické komentáře o „nikdy nevyhodí“ nejsou úplným kontraktem. Stav bez inicializace helperu nechrání tato třída.

**Volající a návaznosti.** HealthPlugin.initializeHelpers a HealthPlugin.onMethodCall; závisí na HealthPermission, HealthConstants, CoroutineScope a safeReplyError.

**Životní cyklus a souběh.** Instance sdílí scope pluginu a nemá vlastní mutex ani frontu. Scope se ruší při odpojení enginu; místní catch Throwable nerozlišuje CancellationException.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-7f681ace01f60a4e"></a>

## HealthDataOperations.hasPermissions

ID: `SYMBOL-7f681ace01f60a4e`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 39–72 tohoto snímku.

```kotlin
fun hasPermissions(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Ověří, zda již přidělená systémová oprávnění pokrývají požadované typy a úrovně přístupu; dialog neotevírá.

**Vstupy.** call.arguments se castuje na HashMap; types musí být ArrayList obsahující String a permissions ArrayList obsahující Int. Filtrace odstraňuje jiné prvky; odpovídající délky nativní metoda sama neověří.

**Výsledek.** Unit; result.success(false) při null připraveném seznamu, jinak asynchronní Boolean containsAll nebo chybová odpověď.

**Postup.** Přečte a převede argumenty, zavolá preparePermissionsListInternal; null vrátí false. Jinak spustí jedinou korutinu pro getGrantedPermissions a porovnání celé permList.

**Vedlejší účinky.** Čte stav systémových oprávnění a odesílá odpověď, případně diagnostiku; přístup neuděluje.

**Chyby a zotavení.** Nativní cast, !!, kratší permissions nebo neplatná příprava mohou selhat před vnitřním try. V těle korutiny se Throwable včetně chyby result.success předá safeReplyError.

**Volající a návaznosti.** HealthPlugin.onMethodCall pro hasPermissions; převzaté Dart Health.hasPermissions připravuje typy a kontroluje délku nepovinné permissions. App má i samostatný vlastní permission bridge.

**Životní cyklus a souběh.** Metoda nečeká na dokončení launch. Bez časového limitu a opakování; více žádostí používá oddělené result, ale sdílený scope.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-b96d2cd189a8a4db"></a>

## HealthDataOperations.hasPermissions.@callback:healthCoroutine

ID: `SYMBOL-b96d2cd189a8a4db`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 60–71 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Provede odloženou část ověření celé připravené množiny oprávnění.

**Vstupy.** Uzavírá healthConnectClient, result a permList vytvořený synchronní částí hasPermissions; neposuzuje znovu originální argumenty.

**Výsledek.** Unit; true pokud getGrantedPermissions obsahuje všechny permList, jinak false. Prázdný požadavek odpovídá containsAll prázdné množiny.

**Postup.** Uvnitř try získá přidělená oprávnění, vyhodnotí containsAll a odešle success; catch Throwable volá safeReplyError s where=hasPermissions.

**Vedlejší účinky.** Systémové čtení, odpověď do kanálu a při chybě log. Žádná změna udělených oprávnění.

**Chyby a zotavení.** Zachytí i chybu odpovědi a zrušení vzniklé uvnitř try; nezpracuje chybu dřívější přípravy. Selhání helperu může doputovat k záložnímu handleru.

**Volající a návaznosti.** scope.launch v hasPermissions; navazuje na permissionController a safeReplyError.

**Životní cyklus a souběh.** Událost health.permissions.check; scope je Main + SupervisorJob + společný handler. Požadavek může být zastaralý již při pozdější systémové změně oprávnění.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-7374200872ac6bf6"></a>

## HealthDataOperations.revokePermissions

ID: `SYMBOL-7374200872ac6bf6`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 91–112 tohoto snímku.

```kotlin
fun revokePermissions(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Zahájí odebrání všech oprávnění aplikace v Health Connectu se zachovanou převzatou okamžitou odpovědí.

**Vstupy.** call se nepoužívá; klient a scope z konstruktoru, result původního volání.

**Výsledek.** Unit; result.success(true) mimo launch znamená zahájení cesty, nikoli potvrzení dokončeného revokeAllPermissions.

**Postup.** Spustí korutinu s lokálním Throwable catch, poté synchronně odešle true. Korutina volá revokeAllPermissions a při chybě pouze loguje.

**Vedlejší účinky.** Může odebrat systémová oprávnění aplikace; nemaže tím přijatá místní nebo serverová data. Odpověď se neposílá znovu.

**Chyby a zotavení.** Asynchronní selhání odebrání není přeneseno do již zodpovězeného volání. Synchronous result.success neleží uvnitř místního try.

**Volající a návaznosti.** HealthPlugin.onMethodCall; převzaté Dart Health.revokePermissions návratový Boolean nevyužívá a vlastní chybovou větev loguje.

**Životní cyklus a souběh.** Dokončení a okamžitá odpověď nejsou synchronizované. K ověření skutečného odebrání je potřeba nové čtení oprávnění; bez automatického retry.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-505cf16d1c801349"></a>

## HealthDataOperations.revokePermissions.@callback:healthCoroutine

ID: `SYMBOL-505cf16d1c801349`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 102–110 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Provede samotný pokus o odebrání všech Health Connect oprávnění.

**Vstupy.** Uzavírá klienta a scope; nepoužívá result ani call. Cíl je aplikace identifikovaná systémovým klientem.

**Výsledek.** Unit; žádná nová odpověď do Dartu. Úspěch není samostatně signalizován.

**Postup.** Zapíše informaci o odebrání, zavolá permissionController.revokeAllPermissions; Throwable zachytí a dvakrát zaloguje.

**Vedlejší účinky.** Mění systémová oprávnění a log. Nemění historii měření a neprovádí rollback.

**Chyby a zotavení.** Catch zahrnuje systémové volání i úvodní log, ale chybové Log.e uvnitř catch nejsou dalším try chráněné. Žádný safeReplyError, protože by hrozila druhá odpověď.

**Volající a návaznosti.** scope.launch v revokePermissions; příjemce je permissionController.

**Životní cyklus a souběh.** Událost health.permissions.revoke; po zrušení scope může být pokus nedokončený. Zachycená CancellationException se jen zaloguje.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-99b03354c9c92c84"></a>

## HealthDataOperations.isHealthDataHistoryAvailable

ID: `SYMBOL-99b03354c9c92c84`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 114–134 tohoto snímku.

```kotlin
fun isHealthDataHistoryAvailable(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Zahájí nativní dotaz na možnost čtení starší historie.

**Vstupy.** call se nepoužívá; result nese konkrétní odpověď a healthConnectClient přichází z inicializovaného helperu.

**Výsledek.** Unit; asynchronní Boolean přes result.success, při selhání pokus o result.error s HEALTH_CONNECT_NATIVE. Dostupnost funkce není udělené oprávnění ani existence měření.

**Postup.** Spustí jednu korutinu a v lokálním try vyhodnotí features.getFeatureStatus(HealthConnectFeatures.FEATURE_READ_HEALTH_DATA_HISTORY) == FEATURE_STATUS_AVAILABLE.

**Vedlejší účinky.** Čte systémový stav a odpovídá, při chybě loguje. Nic neuděluje ani nevytváří zdravotní záznam.

**Chyby a zotavení.** Throwable z těla korutiny předá safeReplyError. Převzatá Dart metoda isHealthDataHistoryAvailable zachycuje chybu a vrací false; nativní chybový kód proto nemusí být viditelný jejímu volajícímu.

**Volající a návaznosti.** HealthPlugin.onMethodCall pro isHealthDataHistoryAvailable a stejnojmenná převzatá Dart metoda Health; Historické okno a požadavek na oprávnění řeší jiná cesta; dotaz sám okno neprodlouží.

**Životní cyklus a souběh.** Metoda jen plánuje launch ve společném scope; nemá timeout, retry ani atomické spojení s pozdějším čtením. Stav se může později změnit.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-16971ee4e4c61c42"></a>

## HealthDataOperations.isHealthDataHistoryAvailable.@callback:healthCoroutine

ID: `SYMBOL-16971ee4e4c61c42`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 123–133 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Vyhodnotí možnost čtení starší historie a doručí právě výsledek tohoto dotazu.

**Vstupy.** Uzavírá konkrétní result a klienta; vlastní call argumenty nepoužívá. Kontrolovaný klíč je FEATURE_READ_HEALTH_DATA_HISTORY.

**Výsledek.** Unit; Boolean z rovnosti se FEATURE_STATUS_AVAILABLE. Dostupnost funkce není udělené oprávnění ani existence měření.

**Postup.** V try provede features.getFeatureStatus(HealthConnectFeatures.FEATURE_READ_HEALTH_DATA_HISTORY) == FEATURE_STATUS_AVAILABLE a result.success; při Throwable předá helperu místo isHealthDataHistoryAvailable.

**Vedlejší účinky.** Systémové čtení a odpověď; při selhání diagnostika a pokus o chybovou odpověď. Bez změny oprávnění.

**Chyby a zotavení.** Zahrnuje i selhání result.success a zrušení uvnitř try. Helper může nezvládnout doručení; záložní handler nemá vazbu na tento result.

**Volající a návaznosti.** scope.launch v isHealthDataHistoryAvailable; závisí na HealthConnectFeatures. Historické okno a požadavek na oprávnění řeší jiná cesta; dotaz sám okno neprodlouží.

**Životní cyklus a souběh.** Stabilní událost health.isHealthDataHistoryAvailable; stejný sdílený Main scope, nezávislá odpověď bez vlastní fronty nebo zámku.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-c154d25a5db9ce6d"></a>

## HealthDataOperations.isHealthDataHistoryAuthorized

ID: `SYMBOL-c154d25a5db9ce6d`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 136–157 tohoto snímku.

```kotlin
fun isHealthDataHistoryAuthorized(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Zahájí nativní dotaz na udělené oprávnění ke čtení historie.

**Vstupy.** call se nepoužívá; result nese konkrétní odpověď a healthConnectClient přichází z inicializovaného helperu.

**Výsledek.** Unit; asynchronní Boolean přes result.success, při selhání pokus o result.error s HEALTH_CONNECT_NATIVE. Přítomnost oprávnění není potvrzení úspěšného čtení či zápisu na server.

**Postup.** Spustí jednu korutinu a v lokálním try vyhodnotí permissionController.getGrantedPermissions().containsAll(listOf(PERMISSION_READ_HEALTH_DATA_HISTORY)).

**Vedlejší účinky.** Čte systémový stav a odpovídá, při chybě loguje. Nic neuděluje ani nevytváří zdravotní záznam.

**Chyby a zotavení.** Throwable z těla korutiny předá safeReplyError. Převzatá Dart metoda isHealthDataHistoryAuthorized zachycuje chybu a vrací false; nativní chybový kód proto nemusí být viditelný jejímu volajícímu.

**Volající a návaznosti.** HealthPlugin.onMethodCall pro isHealthDataHistoryAuthorized a stejnojmenná převzatá Dart metoda Health; Historické okno a požadavek na oprávnění řeší jiná cesta; dotaz sám okno neprodlouží.

**Životní cyklus a souběh.** Metoda jen plánuje launch ve společném scope; nemá timeout, retry ani atomické spojení s pozdějším čtením. Stav se může později změnit.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-d3af8cf4433dfbcf"></a>

## HealthDataOperations.isHealthDataHistoryAuthorized.@callback:healthCoroutine

ID: `SYMBOL-d3af8cf4433dfbcf`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 145–156 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Vyhodnotí udělené oprávnění ke čtení historie a doručí právě výsledek tohoto dotazu.

**Vstupy.** Uzavírá konkrétní result a klienta; vlastní call argumenty nepoužívá. Kontrolovaný klíč je PERMISSION_READ_HEALTH_DATA_HISTORY.

**Výsledek.** Unit; Boolean z členství požadovaného systémového permission řetězce. Přítomnost oprávnění není potvrzení úspěšného čtení či zápisu na server.

**Postup.** V try provede permissionController.getGrantedPermissions().containsAll(listOf(PERMISSION_READ_HEALTH_DATA_HISTORY)) a result.success; při Throwable předá helperu místo isHealthDataHistoryAuthorized.

**Vedlejší účinky.** Systémové čtení a odpověď; při selhání diagnostika a pokus o chybovou odpověď. Bez změny oprávnění.

**Chyby a zotavení.** Zahrnuje i selhání result.success a zrušení uvnitř try. Helper může nezvládnout doručení; záložní handler nemá vazbu na tento result.

**Volající a návaznosti.** scope.launch v isHealthDataHistoryAuthorized; závisí na HealthPermission a permissionController. Historické okno a požadavek na oprávnění řeší jiná cesta; dotaz sám okno neprodlouží.

**Životní cyklus a souběh.** Stabilní událost health.isHealthDataHistoryAuthorized; stejný sdílený Main scope, nezávislá odpověď bez vlastní fronty nebo zámku.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-6b2459f0e4d521fe"></a>

## HealthDataOperations.isHealthDataInBackgroundAvailable

ID: `SYMBOL-6b2459f0e4d521fe`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 159–179 tohoto snímku.

```kotlin
fun isHealthDataInBackgroundAvailable(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Zahájí nativní dotaz na možnost čtení na pozadí.

**Vstupy.** call se nepoužívá; result nese konkrétní odpověď a healthConnectClient přichází z inicializovaného helperu.

**Výsledek.** Unit; asynchronní Boolean přes result.success, při selhání pokus o result.error s HEALTH_CONNECT_NATIVE. Dostupnost funkce není udělené oprávnění ani existence měření.

**Postup.** Spustí jednu korutinu a v lokálním try vyhodnotí features.getFeatureStatus(HealthConnectFeatures.FEATURE_READ_HEALTH_DATA_IN_BACKGROUND) == FEATURE_STATUS_AVAILABLE.

**Vedlejší účinky.** Čte systémový stav a odpovídá, při chybě loguje. Nic neuděluje ani nevytváří zdravotní záznam.

**Chyby a zotavení.** Throwable z těla korutiny předá safeReplyError. Převzatá Dart metoda isHealthDataInBackgroundAvailable zachycuje chybu a vrací false; nativní chybový kód proto nemusí být viditelný jejímu volajícímu.

**Volající a návaznosti.** HealthPlugin.onMethodCall pro isHealthDataInBackgroundAvailable a stejnojmenná převzatá Dart metoda Health; GlucoBite tímto dotazem nezískává automatické pozadí; jeho synchronizační plán má vlastní smlouvu.

**Životní cyklus a souběh.** Metoda jen plánuje launch ve společném scope; nemá timeout, retry ani atomické spojení s pozdějším čtením. Stav se může později změnit.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-9cac216ae1f12730"></a>

## HealthDataOperations.isHealthDataInBackgroundAvailable.@callback:healthCoroutine

ID: `SYMBOL-9cac216ae1f12730`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 168–178 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Vyhodnotí možnost čtení na pozadí a doručí právě výsledek tohoto dotazu.

**Vstupy.** Uzavírá konkrétní result a klienta; vlastní call argumenty nepoužívá. Kontrolovaný klíč je FEATURE_READ_HEALTH_DATA_IN_BACKGROUND.

**Výsledek.** Unit; Boolean z rovnosti se FEATURE_STATUS_AVAILABLE. Dostupnost funkce není udělené oprávnění ani existence měření.

**Postup.** V try provede features.getFeatureStatus(HealthConnectFeatures.FEATURE_READ_HEALTH_DATA_IN_BACKGROUND) == FEATURE_STATUS_AVAILABLE a result.success; při Throwable předá helperu místo isHealthDataInBackgroundAvailable.

**Vedlejší účinky.** Systémové čtení a odpověď; při selhání diagnostika a pokus o chybovou odpověď. Bez změny oprávnění.

**Chyby a zotavení.** Zahrnuje i selhání result.success a zrušení uvnitř try. Helper může nezvládnout doručení; záložní handler nemá vazbu na tento result.

**Volající a návaznosti.** scope.launch v isHealthDataInBackgroundAvailable; závisí na HealthConnectFeatures. GlucoBite tímto dotazem nezískává automatické pozadí; jeho synchronizační plán má vlastní smlouvu.

**Životní cyklus a souběh.** Stabilní událost health.isHealthDataInBackgroundAvailable; stejný sdílený Main scope, nezávislá odpověď bez vlastní fronty nebo zámku.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-82bb39da7612cf61"></a>

## HealthDataOperations.isHealthDataInBackgroundAuthorized

ID: `SYMBOL-82bb39da7612cf61`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 181–202 tohoto snímku.

```kotlin
fun isHealthDataInBackgroundAuthorized(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Zahájí nativní dotaz na udělené oprávnění ke čtení na pozadí.

**Vstupy.** call se nepoužívá; result nese konkrétní odpověď a healthConnectClient přichází z inicializovaného helperu.

**Výsledek.** Unit; asynchronní Boolean přes result.success, při selhání pokus o result.error s HEALTH_CONNECT_NATIVE. Přítomnost oprávnění není potvrzení úspěšného čtení či zápisu na server.

**Postup.** Spustí jednu korutinu a v lokálním try vyhodnotí permissionController.getGrantedPermissions().containsAll(listOf(PERMISSION_READ_HEALTH_DATA_IN_BACKGROUND)).

**Vedlejší účinky.** Čte systémový stav a odpovídá, při chybě loguje. Nic neuděluje ani nevytváří zdravotní záznam.

**Chyby a zotavení.** Throwable z těla korutiny předá safeReplyError. Převzatá Dart metoda isHealthDataInBackgroundAuthorized zachycuje chybu a vrací false; nativní chybový kód proto nemusí být viditelný jejímu volajícímu.

**Volající a návaznosti.** HealthPlugin.onMethodCall pro isHealthDataInBackgroundAuthorized a stejnojmenná převzatá Dart metoda Health; GlucoBite tímto dotazem nezískává automatické pozadí; jeho synchronizační plán má vlastní smlouvu.

**Životní cyklus a souběh.** Metoda jen plánuje launch ve společném scope; nemá timeout, retry ani atomické spojení s pozdějším čtením. Stav se může později změnit.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-09bd948691afc935"></a>

## HealthDataOperations.isHealthDataInBackgroundAuthorized.@callback:healthCoroutine

ID: `SYMBOL-09bd948691afc935`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 190–201 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Vyhodnotí udělené oprávnění ke čtení na pozadí a doručí právě výsledek tohoto dotazu.

**Vstupy.** Uzavírá konkrétní result a klienta; vlastní call argumenty nepoužívá. Kontrolovaný klíč je PERMISSION_READ_HEALTH_DATA_IN_BACKGROUND.

**Výsledek.** Unit; Boolean z členství požadovaného systémového permission řetězce. Přítomnost oprávnění není potvrzení úspěšného čtení či zápisu na server.

**Postup.** V try provede permissionController.getGrantedPermissions().containsAll(listOf(PERMISSION_READ_HEALTH_DATA_IN_BACKGROUND)) a result.success; při Throwable předá helperu místo isHealthDataInBackgroundAuthorized.

**Vedlejší účinky.** Systémové čtení a odpověď; při selhání diagnostika a pokus o chybovou odpověď. Bez změny oprávnění.

**Chyby a zotavení.** Zahrnuje i selhání result.success a zrušení uvnitř try. Helper může nezvládnout doručení; záložní handler nemá vazbu na tento result.

**Volající a návaznosti.** scope.launch v isHealthDataInBackgroundAuthorized; závisí na HealthPermission a permissionController. GlucoBite tímto dotazem nezískává automatické pozadí; jeho synchronizační plán má vlastní smlouvu.

**Životní cyklus a souběh.** Stabilní událost health.isHealthDataInBackgroundAuthorized; stejný sdílený Main scope, nezávislá odpověď bez vlastní fronty nebo zámku.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-aa7ea0256994ac6a"></a>

## HealthDataOperations.isSkinTemperatureAvailable

ID: `SYMBOL-aa7ea0256994ac6a`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 204–224 tohoto snímku.

```kotlin
fun isSkinTemperatureAvailable(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Zahájí nativní dotaz na dostupnost systémové funkce teploty kůže.

**Vstupy.** call se nepoužívá; result nese konkrétní odpověď a healthConnectClient přichází z inicializovaného helperu.

**Výsledek.** Unit; asynchronní Boolean přes result.success, při selhání pokus o result.error s HEALTH_CONNECT_NATIVE. Dostupnost funkce není udělené oprávnění ani existence měření.

**Postup.** Spustí jednu korutinu a v lokálním try vyhodnotí features.getFeatureStatus(HealthConnectFeatures.FEATURE_SKIN_TEMPERATURE) == FEATURE_STATUS_AVAILABLE.

**Vedlejší účinky.** Čte systémový stav a odpovídá, při chybě loguje. Nic neuděluje ani nevytváří zdravotní záznam.

**Chyby a zotavení.** Throwable z těla korutiny předá safeReplyError. Převzatá Dart metoda isSkinTemperatureAvailable zachycuje chybu a vrací false; nativní chybový kód proto nemusí být viditelný jejímu volajícímu.

**Volající a návaznosti.** HealthPlugin.onMethodCall pro isSkinTemperatureAvailable a stejnojmenná převzatá Dart metoda Health; Existence teplotního API sama nedokládá uživatelskou funkci GlucoBite.

**Životní cyklus a souběh.** Metoda jen plánuje launch ve společném scope; nemá timeout, retry ani atomické spojení s pozdějším čtením. Stav se může později změnit.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-18f240083ddd310a"></a>

## HealthDataOperations.isSkinTemperatureAvailable.@callback:healthCoroutine

ID: `SYMBOL-18f240083ddd310a`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataOperations.kt`, řádky 213–223 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Vyhodnotí dostupnost systémové funkce teploty kůže a doručí právě výsledek tohoto dotazu.

**Vstupy.** Uzavírá konkrétní result a klienta; vlastní call argumenty nepoužívá. Kontrolovaný klíč je FEATURE_SKIN_TEMPERATURE.

**Výsledek.** Unit; Boolean z rovnosti se FEATURE_STATUS_AVAILABLE. Dostupnost funkce není udělené oprávnění ani existence měření.

**Postup.** V try provede features.getFeatureStatus(HealthConnectFeatures.FEATURE_SKIN_TEMPERATURE) == FEATURE_STATUS_AVAILABLE a result.success; při Throwable předá helperu místo isSkinTemperatureAvailable.

**Vedlejší účinky.** Systémové čtení a odpověď; při selhání diagnostika a pokus o chybovou odpověď. Bez změny oprávnění.

**Chyby a zotavení.** Zahrnuje i selhání result.success a zrušení uvnitř try. Helper může nezvládnout doručení; záložní handler nemá vazbu na tento result.

**Volající a návaznosti.** scope.launch v isSkinTemperatureAvailable; závisí na HealthConnectFeatures. Existence teplotního API sama nedokládá uživatelskou funkci GlucoBite.

**Životní cyklus a souběh.** Stabilní událost health.isSkinTemperatureAvailable; stejný sdílený Main scope, nezávislá odpověď bez vlastní fronty nebo zámku.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-07fb4c323be41614"></a>

## HealthDataReader

ID: `SYMBOL-07fb4c323be41614`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt`, řádky 25–737 tohoto snímku.

```kotlin
class HealthDataReader(private val healthConnectClient: HealthConnectClient, private val scope: CoroutineScope, private val context: Context, private val dataConverter: HealthDataConverter)
```

**Účel.** Překládá nativní čtení Health Connect do datového rozhraní knihovny; vlastní změna se týká selhání getData.

**Vstupy.** Klient, sdílený scope, Android Context a převodník; recordingFilter vlastní instance. Jednotlivé dotazy nesou typ, interval nebo UUID a Result.

**Výsledek.** Seznamy/mapy/hodnoty podle volané převzaté metody; getData navíc rozlišuje zachycenou chybu od úspěšného prázdného seznamu.

**Postup.** HealthPlugin.initializeHelpers vytvoří reader; dispatcher volá odpovídající metody. getData čte oprávnění, stránkuje a převádí. Ostatní čtecí, agregující, spánkové a tréninkové helpery jsou oproti základu nezměněné.

**Vedlejší účinky.** Čte osobní zdravotní záznamy a zapisuje diagnostiku; v tomto readeru neprovádí zápis do Health Connect ani serverovou synchronizaci.

**Chyby a zotavení.** Ne všechny metody mají smlouvu getData: převzaté metody zachytávají Exception a vracejí např. null. Nelze rozšířit vlastní Throwable→PlatformException na celý reader.

**Volající a návaznosti.** HealthPlugin.onMethodCall; HealthDataConverter, HealthRecordingFilter, HealthConstants a Android HealthConnectClient. Dart Health přebírá mapy.

**Životní cyklus a souběh.** Scope vlastní plugin, ne reader; souběžná volání mají lokální seznamy, bez vlastního mutexu. Zrušení enginu ruší scope, nikoli garantovaně všechny odpovědi kanálu.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-4081f67f82b76692"></a>

## HealthDataReader.getData

ID: `SYMBOL-4081f67f82b76692`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt`, řádky 37–145 tohoto snímku.

```kotlin
fun getData(call: MethodCall, result: MethodChannel.Result): Unit
```

**Účel.** Zahájí přečtení jednoho typu za časový interval a při zachycené chybě nepředstírá platný prázdný výsledek.

**Vstupy.** dataTypeKey:String povinný, dataUnitKey:String? volitelný; startTime/endTime:Long milisekundy Unix epoch a recordingMethodsToFilter:List\<Int> povinné. Klient/scope/context/converter jsou implicitní.

**Výsledek.** Unit; result.success(List<Map<String,Any?>>), i []; zachycené Throwable vede k error HEALTH_CONNECT_NATIVE s místem getData(\<TYP>), bez částečného úspěšného seznamu.

**Postup.** Před launch čte argumenty, vytvoří Instant a seznam, loguje; v korutině získá oprávnění. Route má zvláštní větev; jinak filtruje povolené typy, stránkuje všechny tokeny a převádí workout/sleep/ostatní záznamy.

**Vedlejší účinky.** Čtení osobních dat ze systémového poskytovatele, logy a odpověď. Nevkládá data do serveru; tento krok následuje až v app službě.

**Chyby a zotavení.** Cast, !!, Instant a log před launch nejsou v jeho try. Typ bez oprávnění nebo neznámý klíč může vrátit [] bez chyby. Chyba pozdější stránky/konverze přeruší celý tento dotaz.

**Volající a návaznosti.** HealthPlugin.onMethodCall(getData) → reader; převzaté Dart _dataQuery → _prepareQuery → getHealthDataFromTypes; aplikace HealthConnectService._readGroup sleduje chyby po skupinách.

**Životní cyklus a souběh.** Každý dotaz má vlastní list, stránkování je postupné a bez vlastního limitu počtu stran/paměti/času. Handler(context.mainLooper).run je okamžitý blok, nikoli Handler.post; scope je od pluginu Main.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-3bd131fbc7dd790c"></a>

## HealthDataReader.getData.@callback:healthCoroutine

ID: `SYMBOL-3bd131fbc7dd790c`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt`, řádky 58–144 tohoto snímku.

```kotlin
suspend CoroutineScope.() -> Unit
```

**Účel.** Provede systémové čtení a převod jednoho typu a odliší úspěšný seznam od chybové odpovědi.

**Vstupy.** Uzavírá dataType, dataUnit?, Instant startTime/endTime, recordingMethodsToFilter, lokální healthConnectData a result. Časy jsou již připravené před spuštěním.

**Výsledek.** Unit; buď kompletní seznam převedených záznamů, nebo error přes safeReplyError. Prázdný seznam stále nerozlišuje všechna vysvětlení absence.

**Postup.** Získá grantedPermissions. WORKOUT_ROUTE deleguje a odpoví s return@launch; jinak vytváří authorizedTypeMap. Přečte první a další stránky do records, poté specializuje workout/sleep nebo filtruje a convertRecord; odešle success.

**Vedlejší účinky.** Opakované provider dotazy, dočasné seznamy v paměti a log/chybová odpověď. Záznamy se v tomto místě neukládají do databáze.

**Chyby a zotavení.** Catch Throwable pokrývá systémová čtení, převody i success; volá safeReplyError(result,getData(\<TYP>),e). I zrušení uvnitř try se zachytí; žádné automatické opakování nebo doručení při selhání samotného helperu.

**Volající a návaznosti.** scope.launch v getData; HealthPermission, HealthConstants, recordingFilter, handleWorkoutRouteData, handleWorkoutData, handleSleepData a converter. Jediná skupina spánku může zahrnout více po sobě volaných typů v Dartu.

**Životní cyklus a souběh.** Událost health.data.read; všechna pageToken čtení jsou sekvenční. Souběžné jiné dotazy nejsou blokované; po chybě se částečně nasbíraná data jako úspěch neodešlou.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-308dabed7d55e876"></a>

## HealthPlugin

ID: `SYMBOL-308dabed7d55e876`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt`, řádky 24–381 tohoto snímku.

```kotlin
class HealthPlugin(private var channel: MethodChannel? = null): MethodCallHandler, ActivityResultListener, MethodChannel.Result, ActivityAware, FlutterPlugin
```

**Účel.** Vlastní životní cyklus Android pluginu, sdílený korutinový scope a směrování kanálu flutter_health.

**Vstupy.** Volitelný počáteční channel a lifecycle binding enginu/aktivity; MethodCall s jeho Result. Kontext, Activity, klient a helpery vznikají při připojení.

**Výsledek.** Registrovaná instance pluginu; vlastní změna přidává handler do scope používaného všemi helpery.

**Postup.** Připojení enginu inicializuje scope, channel, context a dostupnost; při dostupném poskytovateli vytvoří helpery. onMethodCall deleguje, activity lifecycle spravuje permission launcher. Odpojení enginu ruší scope.

**Vedlejší účinky.** Registruje nativní kanál, čte stav poskytovatele, může otevírat systémové dialogy/Play a přes helpery číst/zapisovat/mazat data.

**Chyby a zotavení.** Handler scope nechrání synchronní dispatcher, !!, inicializaci, cast Activity ani jiné vlákno. Helpery jsou lateinit a mimo dostupný stav je nelze považovat za vždy připravené. MResult/isReplySubmitted se týkají permission dialogu, ne všech Result.

**Volající a návaznosti.** Flutter plugin registrace z pubspec.yaml; Dart MethodChannel flutter_health. initializeHelpers sdílí jediný klient/scope s reader/writer/operations/changes.

**Životní cyklus a souběh.** Životní cyklus enginu a aktivity je oddělený. Scope SupervisorJob/Main se ruší při detach; mResult je jedna sdílená pozice pro žádost o dialog, nikoli fronta. Fork nepřidává serializaci volání.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

<a id="symbol-c6fe32eb515bf80e"></a>

## HealthPlugin.onAttachedToEngine

ID: `SYMBOL-c6fe32eb515bf80e`. Umístění: `mobile/third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthPlugin.kt`, řádky 56–81 tohoto snímku.

```kotlin
override fun onAttachedToEngine(@NonNull flutterPluginBinding: FlutterPlugin.FlutterPluginBinding): Unit
```

**Účel.** Při připojení enginu založí komunikaci a sdílený scope s vlastním handlerem nativních chyb.

**Vstupy.** Nenulový FlutterPluginBinding poskytuje binaryMessenger a applicationContext; dostupnost Health Connect je zjištěna z aktuálního prostředí.

**Výsledek.** Unit; nastaví scope, channel, context, handler a dostupnost. Klient a helpery se vytvoří jen při healthConnectAvailable.

**Postup.** Vytvoří CoroutineScope(SupervisorJob()+Dispatchers.Main+glucoBiteCoroutineExceptionHandler), zaregistruje MethodChannel a this handler, nastaví context/Handler, checkAvailability; pak podmíněně getOrCreate a initializeHelpers.

**Vedlejší účinky.** Registrace kanálu a vytvoření systémového klienta/helperů. Neotevírá žádost o oprávnění a nezahajuje import měření.

**Chyby a zotavení.** Metoda nemá vlastní try/catch; coroutine handler nezachytává synchronní chybu této inicializace. Nedostupný provider nechává helpery bez inicializace.

**Volající a návaznosti.** Flutter engine plugin lifecycle; navazuje na checkAvailability, initializeHelpers a glucoBiteCoroutineExceptionHandler. G6 jen textově hledá jméno handleru.

**Životní cyklus a souběh.** Připravuje scope pro následující launch. onDetachedFromEngine ruší scope; nové připojení vytváří nový. Handler není zárukou právě jedné odpovědi ani přežití všech chyb procesu.

Kontrola: osobní porovnání celého těla a okolní třídy; modelové větve jsou vypsány v [technickém kontraktu](../../technika/health-fork-chybove-vetve.md). Číslo řádku je navigační údaj, stabilní identitu určuje ID a role operace.

## Tři vlastní sekundární deklarace

| Deklarace | Typ / hodnota | Význam a hranice |
|---|---|---|
| `GLUCOBITE_TAG` | `String` / `FLUTTER_HEALTH::GLUCOBITE` | Tag diagnostiky, nikoli signalizace čerstvého měření. Log.e/Log.w obsahují text původní výjimky; při sdílení sanitizovat zprávu a stack. |
| `GLUCOBITE_ERROR_CODE` | `String` / `HEALTH_CONNECT_NATIVE` | Kód chybové odpovědi MethodChannel, nikoli stav oprávnění. Text zprávy je where: SimpleName: message, details=null; Dart vyšší obal může chybu zachytit a vrátit false. |
| `glucoBiteCoroutineExceptionHandler` | `CoroutineExceptionHandler` / `CoroutineExceptionHandler { _, throwable -> … }` | Záložní handler sdíleného scope. Neobnovuje selhanou korutinu a nemá Result, tedy nedoručuje odpověď čekajícímu volání; logování nemá vlastní catch. |

Konstruktorové reference klient/scope/context/converter a převzaté stavy pluginu jsou popsané u odpovědnosti tříd. Neoznačují se nově za vlastní změny nebo uživatelskou konfiguraci.
