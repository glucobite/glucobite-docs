# Automatická technická telemetrie

[Reference](../README.md) · [Diagnostické cesty](../../technika/diagnostika-mobil.md) · [Hlášení pádu](../../technika/hlaseni-padu.md)

Úplné karty uvedených modulů. Celé dokumentační ověření:95symbolů,104mobilních kontrol a20kontrol původního serverového handleru. Vybrané UI metody běžely s paměťovými nosiči; widgetový strom je statický. Žádná skutečná síť,e-mail,účet ani sdílení.

## Modul `mobile/lib/core/services/error_telemetry.dart`

<a id="symbol-9a4dabfe2d5c12c8"></a>
### `ErrorTelemetry`

**ID:** `SYMBOL-9a4dabfe2d5c12c8` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:16`

```dart
class ErrorTelemetry
```

Dávková automatická telemetrie technických chyb se samostatnou preferenční frontou a souhlasem analytics_diagnostics.

**Vstupy, výsledek, účinky a meze:** Zápis a odesílání jsou oddělené. Zápis může nastat bez souhlasu; odesílání vyžaduje čerstvou místní cache a token. Singleton a _flushing patří jednomu isolátu, nikoli transakčnímu zámku všech procesů. Nejde o ruční export nebo e-mailovou crash větev.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-dfd2b43804c518f7"></a>
### `ErrorTelemetry._`

**ID:** `SYMBOL-dfd2b43804c518f7` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:61`

```dart
ErrorTelemetry._()
```

Vytvoří soukromou instanci používanou statickým singletonem.

**Vstupy, výsledek, účinky a meze:** Bez načtení účtu nebo preferencí. HTTP klient je samostatné statické pole; konstruktor sám neodesílá požadavek.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-3712817def70a68e"></a>
### `ErrorTelemetry.setCurrentScreen`

**ID:** `SYMBOL-3712817def70a68e` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:136`

```dart
static void setCurrentScreen(String? screen)
```

Převede cestu obrazovky na krátký technický identifikátor pro následující události.

**Vstupy, výsledek, účinky a meze:** Null/prázdno maže stav. Lowercase, lomítka na segmenty, číselné a dlouhé hex segmenty na id, nepovolené znaky na podtržítka, spojení a limit 60. Neodstraňuje libovolné textové osobní segmenty; přímý screen v record tuto funkci obchází.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-c4236ef641b5630b"></a>
### `ErrorTelemetry.setCurrentScreen.@where:1`

**ID:** `SYMBOL-c4236ef641b5630b` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:148`

```dart
(s)
```

Vynechá prázdné segmenty cesty po rozdělení lomítkem.

**Vstupy, výsledek, účinky a meze:** Bez trimu jednotlivého segmentu; zbytek mapování provádí následující callback.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-d1597a8a2e904a57"></a>
### `ErrorTelemetry.setCurrentScreen.@map:1`

**ID:** `SYMBOL-d1597a8a2e904a57` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:149`

```dart
(s)
```

Nahradí identifikátor segmentu nebo normalizuje povolené znaky.

**Vstupy, výsledek, účinky a meze:** Čísla a řetězce tvořené hex znaky/pomlčkou délky 16+ přejdou na id; jiná slova zůstávají po nahrazení znaků. Nejde o univerzální anonymizaci URL.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-ef399b7f1eb7b514"></a>
### `ErrorTelemetry.currentScreen`

**ID:** `SYMBOL-ef399b7f1eb7b514` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:160`

```dart
static String? get currentScreen
```

Vrátí současný místní slug obrazovky.

**Vstupy, výsledek, účinky a meze:** Čte statické pole; žádné HTTP, historie navigace ani ověření čerstvosti.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-17954079ec6b99ab"></a>
### `ErrorTelemetry.recordFlutterError`

**ID:** `SYMBOL-17954079ec6b99ab` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:164`

```dart
Future<void> recordFlutterError(FlutterErrorDetails details)
```

Předá výjimku Flutteru do běžné fronty se source flutter_error a severity fatal.

**Vstupy, výsledek, účinky a meze:** Přebírá typ, text, stack a kontext. Fatal je pevné označení této cesty, ne nový důkaz, že proces skutečně skončil.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-181af8629832253b"></a>
### `ErrorTelemetry.recordUncaught`

**ID:** `SYMBOL-181af8629832253b` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:174`

```dart
Future<void> recordUncaught(
    Object error,
    StackTrace? stack, {
    String source = 'zone_error',
  })
```

Předá nezachycenou chybu do fronty jako fatal, obvykle zone_error.

**Vstupy, výsledek, účinky a meze:** Volající může změnit source, například platform_dispatcher; stack může chybět. Neodesílá síť sám, vrací Future record.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-8b5572a71e541388"></a>
### `ErrorTelemetry.recordBackgroundFailure`

**ID:** `SYMBOL-8b5572a71e541388` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:188`

```dart
Future<void> recordBackgroundFailure(
    String code, {
    Object? error,
    StackTrace? stack,
    String? context,
    String severity = 'error',
  })
```

Zabalí provozní problém služby na pozadí se source background a pojmenovaným kódem.

**Vstupy, výsledek, účinky a meze:** Bez exception používá code také jako error_kind; jinak runtimeType. Severity lze předat, výchozí error. Context prochází společnou textovou redakcí.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-21960a6d6b414b9a"></a>
### `ErrorTelemetry.recordHttpError`

**ID:** `SYMBOL-21960a6d6b414b9a` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:209`

```dart
Future<void> recordHttpError({
    required String errorKind,
    required String method,
    required String endpoint,
    int? statusCode,
    String? message,
    String? responseBody,
    String? stack,
    String? errorCode,
    String? severity,
  })
```

Z HTTP chyby připraví technickou událost s metodou, šablonou cesty a případnými podrobnostmi.

**Vstupy, výsledek, účinky a meze:** Pokud volající nepředá severity, status>=500 dává error, ostatní včetně null warning. Výchozí error_code je http_N, při chybějícím statusu není. Tělo odpovědi může být předáno k redakci; nejde o opakování původního požadavku.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-2acda3f7285895c8"></a>
### `ErrorTelemetry.recordError`

**ID:** `SYMBOL-2acda3f7285895c8` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:245`

```dart
Future<void> recordError(
    Object error,
    StackTrace? stack, {
    String source = 'manual',
    String? code,
    String? context,
  })
```

Zabalí obecnou chybu do události severity error, ve výchozím stavu source manual.

**Vstupy, výsledek, účinky a meze:** Manual je název zdroje volání a neprokazuje vědomé odeslání uživatelem. Přebírá typ, text, stack a volitelný code/context, následně record.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-d68680d41e86b51d"></a>
### `ErrorTelemetry.record`

**ID:** `SYMBOL-d68680d41e86b51d` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:265`

```dart
Future<void> record({
    required String source,
    required String errorKind,
    String severity = 'error',
    String? errorCode,
    int? httpStatus,
    String? httpMethod,
    String? endpoint,
    String? screen,
    String? message,
    String? stack,
    String? responseBody,
    String? context,
  })
```

Sestaví položku a awaituje její uložení do místní fronty; při neplatném prázdném druhu nic nepřidá.

**Vstupy, výsledek, účinky a meze:** Vlastní chyby zachytí a vypíše do debug logu. Nevolá síť ani neověřuje souhlas. Mnozí volající tento Future nečekají, ale tělo samo není bez asynchronních zápisů a bez možného zdržení preferencemi.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-c1504aa9e820fc9a"></a>
### `ErrorTelemetry._buildEntry`

**ID:** `SYMBOL-c1504aa9e820fc9a` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:306`

```dart
Map<String, dynamic>? _buildEntry({
    required String source,
    required String errorKind,
    required String severity,
    String? errorCode,
    int? httpStatus,
    String? httpMethod,
    String? endpoint,
    String? screen,
    String? message,
    String? stack,
    String? responseBody,
    String? context,
  })
```

Vytvoří technický záznam s UTC časem, UUID idempotence, počtem 1 a povolenými poli podrobností.

**Vstupy, výsledek, účinky a meze:** První řádek errorKind rediguje/omezuje80; message 600,stack 4000,response 600,context 300,code 60. Prázdný kind vrací null. Metodu mění na uppercase, endpoint šablonuje. Source/severity/přímý screen nepoužívají tuto textovou redakci; verze z DeviceContext se přidá jen je-li známá. Žádný důkaz úplného odstranění každého citlivého vstupu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-5681e0e9a6d6586f"></a>
### `ErrorTelemetry._buildEntry.put`

**ID:** `SYMBOL-5681e0e9a6d6586f` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:326`

```dart
void put(String key, String? value, int max)
```

Rediguje jeden volný text, omezí délku a neprázdný výsledek vloží do detail.

**Vstupy, výsledek, účinky a meze:** Prázdný nebo null výsledek se vynechá. Klíče a stropy zadává nadřazená funkce; společný filtr má známé vzorové meze.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-a3d25a06ea895bce"></a>
### `ErrorTelemetry._enqueue`

**ID:** `SYMBOL-a3d25a06ea895bce` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:370`

```dart
Future<void> _enqueue(Map<String, dynamic> entry)
```

Načte/reloaduje preferenční frontu a sloučí shodnou chybu v desetiminutovém okně nebo přidá nový řádek.

**Vstupy, výsledek, účinky a meze:** Otisk nezahrnuje message ani severity. Při sloučení ponechá první čas/detail/UUID a zvýší počet. Budoucí čas také projde; neparsovatelný nebo příliš starý shodný čas ukončí hledání. Poškozený řádek přeskočí. Nový řádek nad 200 odsune nejstarší a zvýší dropped. Zápisy nejsou transakcí napříč isoláty.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-4a70ffa0d7d9c259"></a>
### `ErrorTelemetry._fingerprint`

**ID:** `SYMBOL-4a70ffa0d7d9c259` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:417`

```dart
static String _fingerprint(Map<String, dynamic> e)
```

Spojí druh,kód,HTTP status,endpoint,screen a source do slučovacího klíče.

**Vstupy, výsledek, účinky a meze:** Neobsahuje severity,HTTP metodu,text chyby ani stack. Oddělovač je prosté |, nikoli kryptografický hash; hodnoty null se stanou textem null.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-d63e4eeb66b9b89f"></a>
### `ErrorTelemetry._pocetVyskytu`

**ID:** `SYMBOL-d63e4eeb66b9b89f` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:423`

```dart
static int _pocetVyskytu(Map<String, dynamic> e)
```

Vrátí kladný celočíselný occurrence_count, jinak 1.

**Vstupy, výsledek, účinky a meze:** Zero,záporné,double,řetězec a null mají fallback 1. Používá vyúčtování odeslaných výskytů, nikoli počet databázových řádků.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-17f488589c81fe7a"></a>
### `ErrorTelemetry.zbytekFrontyPoOdeslani`

**ID:** `SYMBOL-17f488589c81fe7a` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:428`

```dart
static List<String> zbytekFrontyPoOdeslani(
    List<String> current,
    Map<String, int> odeslano, {
    required String Function() novyKlic,
  })
```

Z čerstvé fronty odečte potvrzené počty podle idempotency_key a zachová neodeslané nebo nově přibytné výskyty.

**Vstupy, výsledek, účinky a meze:** Celý odeslaný záznam odstraní. Pokud nynější počet vzrostl, ponechá rozdíl a vytvoří nový klíč, aby jej server neodmítl jako již přijatý. Neodeslaný validní řádek ponechá doslova, poškozený zahodí. Validní objekt bez klíče proto může zůstat i po HTTP úspěchu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-a5777fda7e57b5b9"></a>
### `ErrorTelemetry.flushIfDue`

**ID:** `SYMBOL-a5777fda7e57b5b9` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:470`

```dart
Future<void> flushIfDue()
```

Spustí flush, jestliže od posledního pokusu uplynulo alespoň 15 minut.

**Vstupy, výsledek, účinky a meze:** Čte kLastFlushAtKey; budoucí čas pokus odloží. Chyby loguje. LastFlush je pokus i tehdy, kdy flush skončil bez souhlasu,tokenů nebo fronty; nové povolení tedy nemusí automaticky obejít interval.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-e7cdd91bcae27e66"></a>
### `ErrorTelemetry.flush`

**ID:** `SYMBOL-e7cdd91bcae27e66` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:488`

```dart
Future<void> flush()
```

Provede chráněný pokus o vyprázdnění fronty po nejvýše 50 řádcích na HTTP dávku.

**Vstupy, výsledek, účinky a meze:** Zapíše čas pokusu před kontrolami. Revoked maže frontu,unknown ji drží; dále brání nextAttempt a chybějící token. Souhlas se ověří jen před smyčkou.403 nastaví false/čas a frontu smaže. Po dávkách reloaduje frontu a odečte potvrzené počty. Jakýkoli posun včetně 400/422 či dávky poškozených řádků resetuje failures a zapíše lastSent; při nulovém posunu vytvoří backoff. Chyby loguje, finally odemkne. Nejde o potvrzení uložení každého záznamu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-bf102eb2e065bce4"></a>
### `ErrorTelemetry._send`

**ID:** `SYMBOL-bf102eb2e065bce4` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:612`

```dart
Future<_SendResult> _send(
    List<Map<String, dynamic>> errors,
    String token,
    Map<String, Object?>? device,
  )
```

Předá JSON errors a případný device kontext HTTP klientovi s Bearer tokenem a timeoutem 12s.

**Vstupy, výsledek, účinky a meze:** 2xx je ok;403 consentDenied;400/422 také ok, aby se odmítnutá dávka odstranila; ostatní kódy a výjimky retryLater. Tělo odpovědi nevyhodnocuje. Debug klient je volitelná testovací náhrada. Kladný interní výsledek může znamenat zahození vadné dávky.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-05fa900598a3705a"></a>
### `ErrorTelemetry._backoff`

**ID:** `SYMBOL-05fa900598a3705a` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:652`

```dart
Future<void> _backoff(SharedPreferences prefs)
```

Zvýší failures a zapíše nejbližší další pokus podle exponenciálního odkladu.

**Vstupy, výsledek, účinky a meze:** Pro failures 1–8 odklady 1,2,4,8,16,32,64,128min; od 9 přímo 360min. Není jitter ani samostatný timer; termín zkontroluje další flush. Chyba zápisu propaguje do jeho obálky.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-7f228e0edec72e0c"></a>
### `ErrorTelemetry.updateConsentCache`

**ID:** `SYMBOL-7f228e0edec72e0c` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:667`

```dart
Future<void> updateConsentCache(bool granted)
```

Zapíše boolean udělení a současný UTC čas kontroly; při false odstraní čekající frontu.

**Vstupy, výsledek, účinky a meze:** Zápisy jsou sekvenční, ne atomické. Chybu loguje a nevyhodí. Nemění serverový souhlas ani již odeslané dávky; volá repository po snapshotu/rozhodnutí.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-494632709158655e"></a>
### `ErrorTelemetry.purgeServerSide`

**ID:** `SYMBOL-494632709158655e` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:686`

```dart
Future<void> purgeServerSide()
```

Pokusí se o DELETE vlastní serverové diagnostiky s tokenem a timeoutem 12s.

**Vstupy, výsledek, účinky a meze:** Bez tokenu nic neodešle. Používá pevný klient, nikoli debugClient, a nekontroluje HTTP status;500 odpověď tedy sama nevyvolá chybu. Výjimku loguje. Není důkazem smazání historie ani odvoláním souhlasu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-749f7a5b8f92d107"></a>
### `ErrorTelemetry.updateConsentCacheFromMap`

**ID:** `SYMBOL-749f7a5b8f92d107` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:709`

```dart
Future<void> updateConsentCacheFromMap(Map<String, bool> granted)
```

Převede přesnou true hodnotu analytics_diagnostics z mapy na místní cache.

**Vstupy, výsledek, účinky a meze:** Chybějící účel je false. Žádná obnova serverového stavu v tomto helperu; deleguje účinky updateConsentCache.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-f4e260162607a620"></a>
### `ErrorTelemetry._consentState`

**ID:** `SYMBOL-f4e260162607a620` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:714`

```dart
_Consent _consentState(SharedPreferences prefs)
```

Rozliší revoked,unknown a granted podle cache.

**Vstupy, výsledek, účinky a meze:** False je revoked bez kontroly času. Pro true musí existovat parsovatelný checkedAt a stáří nejvýše 45 dnů; budoucí čas přijme. Výjimka/absence vrací unknown. Unknown drží frontu, ale nepovolí její odeslání.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-7fbf70ff02412628"></a>
### `ErrorTelemetry.healthSnapshot`

**ID:** `SYMBOL-7fbf70ff02412628` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:733`

```dart
Future<Map<String, Object?>> healthSnapshot()
```

Vrátí počet čekajících řádků,stav cache,lastSent,failures a dropped.

**Vstupy, výsledek, účinky a meze:** Reload je best effort; chyba celého bloku vrátí prázdnou mapu. Queued počítá řádky, ne součet occurrence_count; lastSent má širší interní význam než úspěšné serverové uložení. Používá ruční diagnostický souhrn.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-cf38617fc174d26a"></a>
### `ErrorTelemetry._accessToken`

**ID:** `SYMBOL-cf38617fc174d26a` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:754`

```dart
Future<String?> _accessToken(SharedPreferences prefs)
```

Načte přístupový token z testovacího readeru nebo zabezpečeného úložiště.

**Vstupy, výsledek, účinky a meze:** Vrací neprázdný String bez trimu; při chybě/null/prázdnu null. Nepoužívá předané preference pro legacy token, nepřihlašuje ani neobnovuje token. Automatická telemetrie bez tokenu neposílá.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-a27ebdce4680de3d"></a>
### `ErrorTelemetry._kindOf`

**ID:** `SYMBOL-a27ebdce4680de3d` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:773`

```dart
static String _kindOf(Object? error)
```

Vrátí runtimeType chyby, případně unknown.

**Vstupy, výsledek, účinky a meze:** Nečte obsah výjimky pro název druhu, takže celé tělo chyby neplní klasifikační pole. Text patří zvlášť do detail.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-3cd70359755502fd"></a>
### `ErrorTelemetry._templatePath`

**ID:** `SYMBOL-3cd70359755502fd` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:779`

```dart
static String _templatePath(String raw)
```

Odstraní schéma/doménu,query a fragment a nahradí číselné či dlouhé hex segmenty za {id}.

**Vstupy, výsledek, účinky a meze:** Doplní počáteční lomítko, délku omezí 120. Neprovádí URLdecode a jiné textové segmenty zachová; výsledek není univerzálně anonymní cesta.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-f1beaaea43abbc40"></a>
### `ErrorTelemetry._templatePath.@map:1`

**ID:** `SYMBOL-f1beaaea43abbc40` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:792`

```dart
(seg)
```

Převede číselný nebo 16+hex/pomlčkový segment na {id}, jiné ponechá.

**Vstupy, výsledek, účinky a meze:** Prázdné segmenty zachovává, tedy neslučuje opakovaná lomítka. Lokální čistý callback bez I/O.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-020179a9a37367c5"></a>
### `ErrorTelemetry.appVersion`

**ID:** `SYMBOL-020179a9a37367c5` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:802`

```dart
static String? get appVersion
```

Vrátí již známou verzi z DeviceContext nebo null.

**Vstupy, výsledek, účinky a meze:** Nespouští zjišťování pluginem a nemá ruční náhradní číslo. Neznámá verze není vydávána za konkrétní APK.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-ccccf49151928ad9"></a>
### `ErrorTelemetry._platform`

**ID:** `SYMBOL-ccccf49151928ad9` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:812`

```dart
static String get _platform
```

Vrátí operační systém z Platform, při chybě unknown.

**Vstupy, výsledek, účinky a meze:** Není identifikátor telefonu. Kategorický kontext celé dávky se zjišťuje samostatně.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-35f14877850b4464"></a>
### `_Consent`

**ID:** `SYMBOL-35f14877850b4464` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:830`

```dart
enum _Consent
```

Tři místní stavy cache pro rozhodování o odeslání.

**Vstupy, výsledek, účinky a meze:** Granted dovolí další kontroly,revoked odstraní frontu,unknown ji ponechá. Enum není serverová historie souhlasů.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-c651c66c503443ed"></a>
### `_SendResult`

**ID:** `SYMBOL-c651c66c503443ed` · **Umístění:** `mobile/lib/core/services/error_telemetry.dart:832`

```dart
enum _SendResult
```

Interní trojice výsledků dávkového HTTP přenosu.

**Vstupy, výsledek, účinky a meze:** Ok zahrnuje 2xx i odmítnutí 400/422; retryLater ponechá zbytek; consentDenied odvolá místní cache. Název ok se nesmí prezentovat jako záruka uložení.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

