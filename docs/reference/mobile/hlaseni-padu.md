# Mobilní hlášení pádů

[Reference](../README.md) · [Diagnostické cesty](../../technika/diagnostika-mobil.md) · [Hlášení pádu](../../technika/hlaseni-padu.md)

Úplné karty uvedených modulů. Celé dokumentační ověření:95symbolů,104mobilních kontrol a20kontrol původního serverového handleru. Vybrané UI metody běžely s paměťovými nosiči; widgetový strom je statický. Žádná skutečná síť,e-mail,účet ani sdílení.

## Modul `mobile/lib/core/services/crash_reporter.dart`

<a id="symbol-f2c85868271a9883"></a>
### `CrashReporter`

**ID:** `SYMBOL-f2c85868271a9883` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:17`

```dart
class CrashReporter
```

Automatická hlášení vybraných pádů přes samostatný crash-report endpoint.

**Vstupy, výsledek, účinky a meze:** Po místním souhlasu zkusí odeslat hned; neúspěch uloží do fronty 20. Tato cesta je zapojena v hlavních Flutter/zone handlerech a při startu, nevyžaduje další ruční stisk. Má vlastní slabší textový filtr a může odesílat bez tokenu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-c4c27dc20eca1c6b"></a>
### `CrashReporter.new`

**ID:** `SYMBOL-c4c27dc20eca1c6b` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:51`

```dart
CrashReporter({
    UserSettingsService? settings,
    http.Client? client,
    Future<String?> Function()? accessToken,
  })  : _settings = settings ?? UserSettingsService(),
        _client = client,
        _accessTokenReader = accessToken
```

Přijme volitelné nastavení,HTTP klienta a reader přístupového tokenu.

**Vstupy, výsledek, účinky a meze:** Bez předaných závislostí vytvoří běžné nastavení, použije statické http.post a secure storage. Konstruktor neodesílá zprávu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-bbf83a397b321f55"></a>
### `CrashReporter.recordFlutterError`

**ID:** `SYMBOL-bbf83a397b321f55` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:92`

```dart
Future<void> recordFlutterError(FlutterErrorDetails details)
```

Předá text,stack a context chyby Flutteru do _report se source flutter_error.

**Vstupy, výsledek, účinky a meze:** Odeslání nebo frontu řídí souhlasová kontrola _report. Není to uživatelský náhled zprávy před odesláním.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-4f67bf2170d04213"></a>
### `CrashReporter.recordZoneError`

**ID:** `SYMBOL-4f67bf2170d04213` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:102`

```dart
Future<void> recordZoneError(Object error, StackTrace stack)
```

Předá chybu a stack z globální zóny do _report.

**Vstupy, výsledek, účinky a meze:** Source zone_error, bez samostatného uživatelského potvrzení. Volající main používá unawaited.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-405f4da4d5ad7525"></a>
### `CrashReporter.recordError`

**ID:** `SYMBOL-405f4da4d5ad7525` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:111`

```dart
Future<void> recordError(
    Object error,
    StackTrace? stack, {
    String source = 'manual',
    String? context,
  })
```

Umožní další části aplikace hlásit chybu se zadaným source/context.

**Vstupy, výsledek, účinky a meze:** Výchozí manual je klasifikační řetězec; neznamená automaticky ruční akci člověka. Volání awaituje _report.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-eb7df07705e252e3"></a>
### `CrashReporter.flushQueue`

**ID:** `SYMBOL-eb7df07705e252e3` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:127`

```dart
Future<void> flushQueue()
```

Pokusí se postupně odeslat čekající crash zprávy a odstraňuje každou dokončenou z aktuální fronty.

**Vstupy, výsledek, účinky a meze:** Instanční guard brání souběhu stejné instance. Souhlas čte před smyčkou i před každým řádkem; odmítnutí maže celou frontu. Poškozený JSON zahodí, validní hodnoty převede na String. První neúspěšný send zastaví další. Finally uvolní guard; bez intervalového backoffu v této třídě.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-f82871c8c660ec3b"></a>
### `CrashReporter.flushQueue.@map:1`

**ID:** `SYMBOL-f82871c8c660ec3b` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:153`

```dart
(k, v)
```

Převede hodnoty dekódované zprávy na String pro _send.

**Vstupy, výsledek, účinky a meze:** Zachová klíče, null bude text null. Nevaliduje jednotlivá povolená pole ani jejich význam; serverový model je následná hranice.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-de3b9531b271a116"></a>
### `CrashReporter.updateConsent`

**ID:** `SYMBOL-de3b9531b271a116` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:174`

```dart
Future<void> updateConsent(bool granted)
```

Pokusí se přepsat místní souhlasové nastavení; při false nezávisle vymaže crash frontu.

**Vstupy, výsledek, účinky a meze:** Chyba zápisu nastavení nezabrání pokusu o výmaz. Pokud zápis selže, stará kladná hodnota může zůstat povolená i po vyprázdnění fronty. Oba bloky chyby logují; metoda neodvolává serverový souhlas.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-9aa00af072d7d689"></a>
### `CrashReporter._report`

**ID:** `SYMBOL-9aa00af072d7d689` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:196`

```dart
Future<void> _report({
    required String error,
    String? stack,
    required String source,
    String? context,
  })
```

Ověří místní souhlas, sestaví zprávu a zkusí okamžitý přenos; neúspěšný přenos zařadí.

**Vstupy, výsledek, účinky a meze:** Bez souhlasu ani nesestaví payload. Chyby zachytí a loguje. Kontrola souhlasu není znovu po každém awaitu uvnitř jedné zprávy; dlouhá síťová větev se liší od prostého zápisu ErrorTelemetry.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-2f626fecf726abf6"></a>
### `CrashReporter._consentGranted`

**ID:** `SYMBOL-2f626fecf726abf6` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:223`

```dart
Future<bool> _consentGranted()
```

Načte boolean z UserSettingsService, při jakékoli chybě false.

**Vstupy, výsledek, účinky a meze:** Skutečné nastavení přijme jen přesnou značku souhlas_crash_reports_v1. Tato metoda nemá TTL ani živý serverový dotaz; úklid/obnova cache jsou navazující odpovědnosti.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-f337024b6cbdccba"></a>
### `CrashReporter._buildPayload`

**ID:** `SYMBOL-f337024b6cbdccba` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:233`

```dart
Future<Map<String, String>> _buildPayload({
    required String error,
    String? stack,
    required String source,
    String? context,
  })
```

Vytvoří verzi/platformu/device,error,stack_trace a JSON extra s UTC časem,source a lokálním pseudonymem.

**Vstupy, výsledek, účinky a meze:** Limity error 2000,stack 5000,extra 1000,device 100,context 200. Extra se ořízne až po JSON serializaci, proto nemusí po řezu zůstat platným JSON; server jej přijímá jako String. Pseudonym je místně stabilní, ne doklad anonymity.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-7b0cffbeb78cc1d2"></a>
### `CrashReporter._sanitize`

**ID:** `SYMBOL-7b0cffbeb78cc1d2` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:262`

```dart
static String _sanitize(String input, int max)
```

Maskuje vybrané tokeny,Bearer/JWT,hesla a e-maily a nakonec ořízne délku.

**Vstupy, výsledek, účinky a meze:** Nepoužívá společný redactTechnical. Klinické klíče a jednotky,serial nebo libovolný pacientský text tímto filtrem nemusí zmizet. Kontrola se syntetickým glucose=5.2;serial=ABCD1234 je ponechala. Tvrzení o úplném odstranění zdravotních dat není doloženo.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-9ae32dc2083a7fd8"></a>
### `CrashReporter._sanitize.@replaceAllMapped:1`

**ID:** `SYMBOL-9ae32dc2083a7fd8` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:287`

```dart
(m)
```

U rozpoznaného tajného páru zachová název klíče a nahradí hodnotu.

**Vstupy, výsledek, účinky a meze:** Regex má vlastní seznam klíčů; nejde o obecné parsování libovolných strukturovaných dat. Následně proběhnou další pravidla.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-d8bfa26ac55bcf0f"></a>
### `CrashReporter._sanitize.@replaceAllMapped:2`

**ID:** `SYMBOL-d8bfa26ac55bcf0f` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:295`

```dart
(m)
```

U vybraného query parametru nahradí jeho hodnotu značkou redakce.

**Vstupy, výsledek, účinky a meze:** Neodstraní všechny neznámé query parametry nebo cestu URL. Používá úzce vyjmenované názvy.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-51118b509be718e6"></a>
### `CrashReporter._clip`

**ID:** `SYMBOL-51118b509be718e6` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:305`

```dart
static String _clip(String s, int max)
```

Vrátí původní String nebo prefix zadané délky.

**Vstupy, výsledek, účinky a meze:** Počítá jednotky délky Dart String; bez značky ořezu a bez zachování JSON hranic. Volající předávají nezáporné konstanty.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-0c50b39938d66a19"></a>
### `CrashReporter._appVersion`

**ID:** `SYMBOL-0c50b39938d66a19` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:310`

```dart
static String get _appVersion
```

Přečte AppBuildInfo.display pro identifikaci sestavení.

**Vstupy, výsledek, účinky a meze:** Synchronní hodnota sestavení, nikoli pluginový dotaz nebo důkaz nasazení backendu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-b8389d68e13dfa26"></a>
### `CrashReporter._platform`

**ID:** `SYMBOL-b8389d68e13dfa26` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:316`

```dart
static String get _platform
```

Přečte operační systém nebo unknown při chybě.

**Vstupy, výsledek, účinky a meze:** Bez síťových a úložných účinků.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-ddce6dcb7d479788"></a>
### `CrashReporter._device`

**ID:** `SYMBOL-ddce6dcb7d479788` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:324`

```dart
static String get _device
```

Přečte operatingSystemVersion nebo unknown.

**Vstupy, výsledek, účinky a meze:** Jde o text verze OS, ne uživatelské jméno telefonu. Délku následně omezuje _buildPayload.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-c830d9a03a187390"></a>
### `CrashReporter._pseudonym`

**ID:** `SYMBOL-c830d9a03a187390` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:332`

```dart
Future<String> _pseudonym()
```

Použije existující crash_reporter_pseudonym v preferencích, jinak vygeneruje a uloží UUID.

**Vstupy, výsledek, účinky a meze:** Prázdná hodnota se nahradí, chyba vede na anon. Identifikátor není v této metodě navázán na účet a stabilita umožňuje korelaci hlášení; nelze slibovat absolutní anonymitu.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-2e0cc519b799c33f"></a>
### `CrashReporter._token`

**ID:** `SYMBOL-2e0cc519b799c33f` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:350`

```dart
Future<String?> _token()
```

Pokusí se načíst token přes předaný reader nebo secure storage.

**Vstupy, výsledek, účinky a meze:** Neprázdný String přijme bez trimu, chybu převede na null. Na rozdíl od ErrorTelemetry není null překážkou přenosu; jen se vynechá Authorization.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-ca2bdd46b6729238"></a>
### `CrashReporter._send`

**ID:** `SYMBOL-ca2bdd46b6729238` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:364`

```dart
Future<bool> _send(Map<String, String> payload)
```

Pošle JSON na crash-report endpoint s volitelným Bearer tokenem a timeoutem 10s.

**Vstupy, výsledek, účinky a meze:** Každé 2xx je true a pokusí se zapsat last_crash_sent_at. Ostatní kódy včetně 403 a všechny výjimky jsou false. Nekontroluje message odpovědi, takže serverové potlačení nebo selhání SMTP s2xx považuje za dokončeno. Timeout neprokazuje nedoručení původního požadavku.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-f033b6064dca05d8"></a>
### `CrashReporter._odeberZFronty`

**ID:** `SYMBOL-f033b6064dca05d8` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:399`

```dart
Future<void> _odeberZFronty(SharedPreferences prefs, String raw)
```

Z aktuální místní fronty odstraní první přesně shodný raw řádek.

**Vstupy, výsledek, účinky a meze:** Zachovává řádky přidané mezitím v témže aktuálním úložišti. Při vyprázdnění maže klíč, jinak přepisuje list. Není to atomický zámek napříč isoláty; bez shody nic nemění.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

<a id="symbol-591868359b3c8f37"></a>
### `CrashReporter._enqueue`

**ID:** `SYMBOL-591868359b3c8f37` · **Umístění:** `mobile/lib/core/services/crash_reporter.dart:418`

```dart
Future<void> _enqueue(Map<String, String> payload)
```

Přidá serializovanou zprávu do preferenční FIFO a ponechá posledních 20.

**Vstupy, výsledek, účinky a meze:** Neprovádí deduplikaci ani vlastní souhlasovou kontrolu. Chyby loguje; fronta není klinická historie a nemá zde čítač odhozených zpráv.

**Souvislosti:** [Ruční a dávková diagnostika](../../technika/diagnostika-mobil.md), [samostatná crash cesta](../../technika/hlaseni-padu.md), [uživatelský postup](../../uzivatel/diagnostika.md) a [serverové úložiště](../../technika/diagnostika-vymaz.md) rozlišují vznik,frontu,přijetí,výmaz a doručení.

