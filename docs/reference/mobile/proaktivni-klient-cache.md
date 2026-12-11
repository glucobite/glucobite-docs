# Reference mobilního klienta regenerace a sdílené cache

[Reference](../README.md) · [Cache](../../technika/mobilni-cache.md) · [Proaktivní cesta](../../technika/proaktivni-signaly.md)

Vlastník: mobilní datová vrstva. Dva celé moduly, 17 karet a 48 kontrol skutečných Dart těl. Importované Dio/AccountScope a jediný hodinový vstup byly explicitní nosiče, původní Future a typový systém běžely. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/utils/async_cache.dart`

<a id="symbol-ceab23b635d5e395"></a>
### `AsyncTtlCache`

**ID:** `SYMBOL-ceab23b635d5e395` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:5`

```dart
class AsyncTtlCache
```

Sdílí výsledky a rozběhnuté požadavky podle textového klíče v jednom isolate.

**Vstupy, výsledek, účinky a meze:** Statická mapa vlastní Future, čas začátku a generaci účtu. Run vrací platný záznam, invalidate/clear jej odstraňují. Není diskovou cache ani zrušením síťových operací. Používají Oura, wearables, rescue a proaktivní klient; úklid účtu ji vyprazdňuje.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-e78e6704d271a15c"></a>
### `AsyncTtlCache._`

**ID:** `SYMBOL-e78e6704d271a15c` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:32`

```dart
AsyncTtlCache._()
```

Brání běžnému vytváření instancí statické cache.

**Vstupy, výsledek, účinky a meze:** Soukromý prázdný konstruktor. Třída má sdílené statické rozhraní, nevytváří per-client úložiště ani spojení.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-3ad986cea23b51d2"></a>
### `AsyncTtlCache.run`

**ID:** `SYMBOL-3ad986cea23b51d2` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:36`

```dart
static Future<T> run<T>(
    String key,
    Duration ttl,
    Future<T> Function() fetch,
  )
```

Vrátí platný Future stejného klíče a generace, jinak spustí nový fetch.

**Vstupy, výsledek, účinky a meze:** Key, TTL a funkce Future\<T>. Při shodné generaci a rozdílu nyní−createdAt přísně menším než TTL přetypuje existující Future\<T>. Jinak zavolá fetch, uloží záznam s časem před fetch a naváže úklid chyby. TTL měří od startu a používá hodnotu aktuálního calleru. Expirace dovolí nový fetch i při stále běžícím starém. Chybný společný generický typ může vyvolat TypeError. Synchronní chyba fetch se šíří před vytvořením entry.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-3d2356b85fcc40b0"></a>
### `AsyncTtlCache.run.@then:1`

**ID:** `SYMBOL-3d2356b85fcc40b0` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:57`

```dart
(_)
```

Přijme úspěšné dokončení sledovaného Future bez další změny.

**Vstupy, výsledek, účinky a meze:** Prázdný callback then. Neobnovuje TTL, nepřepisuje novější položku a neověřuje znovu generaci. Původní Future zůstává návratem run.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-a4782b2123f0af28"></a>
### `AsyncTtlCache.run.@onError:1`

**ID:** `SYMBOL-a4782b2123f0af28` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:58`

```dart
(Object _, StackTrace __)
```

Po chybě odstraní pouze položku vytvořenou příslušným požadavkem.

**Vstupy, výsledek, účinky a meze:** Object a StackTrace pro pomocnou větev then. Před remove vyžaduje identical aktuálního a původního entry. Stará chyba nesmaže novější výsledek. Původní čekatelé chybu stále obdrží; další run může spustit nový fetch.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-e7cd619874f88540"></a>
### `AsyncTtlCache.invalidate`

**ID:** `SYMBOL-e7cd619874f88540` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:66`

```dart
static void invalidate([String? key])
```

Zruší uložení jednoho klíče nebo všech položek.

**Vstupy, výsledek, účinky a meze:** Volitelný key; null vyprázdní mapu, jinak remove konkrétního klíče. Nezruší probíhající Future ani odpověď původnímu calleru. Další run může začít souběžnou novou práci.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-d636b30f7b4108df"></a>
### `AsyncTtlCache.clear`

**ID:** `SYMBOL-d636b30f7b4108df` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:75`

```dart
static void clear()
```

Vyprázdní celé sdílené úložiště cache.

**Vstupy, výsledek, účinky a meze:** Stejný účinek jako invalidate bez argumentu. Používá úklid účtu. Neruší síť a neposkytuje samo kontrolu účtu před následným zápisem calleru do UI.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-0b2b76121162b526"></a>
### `_CacheEntry`

**ID:** `SYMBOL-0b2b76121162b526` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:81`

```dart
class _CacheEntry
```

Uchovává Future a metadata jeho platnosti.

**Vstupy, výsledek, účinky a meze:** Future<Object?>, createdAt DateTime a generace int jsou final. Entry nemá TTL, identitu klienta, URL nebo token. Platnost posuzuje run při dalším čtení; není aktivně odstraňován časovačem.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-2376e866d3fc42a7"></a>
### `_CacheEntry.new`

**ID:** `SYMBOL-2376e866d3fc42a7` · **Umístění:** `mobile/lib/core/utils/async_cache.dart:82`

```dart
_CacheEntry(this.future, this.createdAt, this.generace)
```

Vytvoří neměnný obal výsledku požadavku.

**Vstupy, výsledek, účinky a meze:** Poziční future, createdAt a generace se přiřadí bez validace. Používá run po úspěšném synchronním zavolání fetch.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

## Modul `mobile/lib/data/remote/proactive_alerts_api_client.dart`

<a id="symbol-96eebdefdbeda441"></a>
### `ProactiveAlertsApiClient`

**ID:** `SYMBOL-96eebdefdbeda441` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:5`

```dart
class ProactiveAlertsApiClient
```

Načítá regeneraci pro informativní část kalkulačky.

**Vstupy, výsledek, účinky a meze:** Instanční autentizované Dio dodává injection; sdílená cache má klíč proactive:recovery a TTL 90 s. Čte celý endpoint, používá pouze recovery. Není klientem BG notifikací.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-307970f338f1157b"></a>
### `ProactiveAlertsApiClient.new`

**ID:** `SYMBOL-307970f338f1157b` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:16`

```dart
ProactiveAlertsApiClient({required this.dio})
```

Přijme síťového klienta použitý pro načítání.

**Vstupy, výsledek, účinky a meze:** Povinné named dio. Konstruktor neautentizuje, nevolá síť a nevytváří vlastní cache; účty a tokeny jsou odpovědností klienta a generace.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-5cc52b5677c2400e"></a>
### `ProactiveAlertsApiClient.getRecoveryStatus`

**ID:** `SYMBOL-5cc52b5677c2400e` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:24`

```dart
Future<RecoveryStatus> getRecoveryStatus()
```

Vrátí cachovanou nebo nově načtenou regeneraci.

**Vstupy, výsledek, účinky a meze:** Bez argumentů, Future\<RecoveryStatus>. Konstantní klíč a TTL 90 s předává do AsyncTtlCache.run. Síťové a typové chyby se šíří. Dva klienti stejné generace sdílejí klíč i při různém Dio; izolace jiného serveru není v klíči. Volá bolusový cubit.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-13fe4ecf60cdd9a9"></a>
### `ProactiveAlertsApiClient.getRecoveryStatus.@run:1`

**ID:** `SYMBOL-13fe4ecf60cdd9a9` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:27`

```dart
()
```

Provede GET a převede recovery_status.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/alerts/proactive s receiveTimeout 6 s. Null data i chybějící/null recovery nahradí prázdnou mapou. Chybný nenulový typ selže. Předá RecoveryStatus.fromJson. Nemění dávku, autentizaci očekává od Dio.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-a940fed7978717c0"></a>
### `RecoveryStatus`

**ID:** `SYMBOL-a940fed7978717c0` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:41`

```dart
class RecoveryStatus
```

Nese mobilní podmnožinu regenerace pro banner.

**Vstupy, výsledek, účinky a meze:** Final status, available a čtyři volitelná čísla HRV/readiness a baseline. Neuchovává as_of/stale. isLow je dostupnost a přesný stav low; bez sítě a proměnlivého stavu.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-e9ccbd08f3a7122c"></a>
### `RecoveryStatus.new`

**ID:** `SYMBOL-e9ccbd08f3a7122c` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:50`

```dart
const RecoveryStatus({
    this.status = 'normal',
    this.available = false,
    this.hrvToday,
    this.hrvBaseline,
    this.readinessToday,
    this.readinessBaseline,
  })
```

Sestaví lokální hodnotu regenerace.

**Vstupy, výsledek, účinky a meze:** Výchozí normal, available False a číselná null. Named parametry se přiřadí bez validace rozsahů nebo vazeb. Může nést libovolný status string.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-640a3f6269288c74"></a>
### `RecoveryStatus.isLow`

**ID:** `SYMBOL-640a3f6269288c74` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:59`

```dart
bool get isLow
```

Rozhodne, zda má dostupná regenerace přesný stav low.

**Vstupy, výsledek, účinky a meze:** Available && status == low. Low bez dostupnosti i neznámý stav vracejí False. Datum/stale neověřuje, model je nepřebírá. Používá cubit před zobrazením banneru.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

<a id="symbol-cdeef5b543b3b886"></a>
### `RecoveryStatus.fromJson`

**ID:** `SYMBOL-cdeef5b543b3b886` · **Umístění:** `mobile/lib/data/remote/proactive_alerts_api_client.dart:62`

```dart
factory RecoveryStatus.fromJson(Map<String, dynamic> json)
```

Převede odpověď na mobilní datový objekt.

**Vstupy, výsledek, účinky a meze:** Status String s fallback normal, available bool s fallback False, čtyři hodnoty num na double. Chybějící/null čísla zůstávají null. Číselný řetězec nebo string místo bool vyvolá TypeError. Neznámý status String je přijat, ostatní serverová pole ignorována.

**Souvislosti:** [Výklad cache](../../technika/mobilni-cache.md) vysvětluje TTL, chyby, generaci a původního čekatele. [Proaktivní tok](../../technika/proaktivni-signaly.md) propojuje klienta s API a bannerem. [Scope účtu](ucet-scope.md) vlastní změny generace; ty byly v této sadě simulovány.

