# Reference serverového přenosu a oken CGM

[Reference](../README.md) · [Přenos a potvrzení](../../technika/cgm-prenos-a-okna.md) · [Řízení monitorování](../../technika/cgm-monitoring-rizeni.md) · [Alarmy](../../medicina/alarmy.md)

Devět původních definic: výběr pro push, značky, parser a URI, serverové stažení/fallback a lokální POST. Celkem 64 nových případů vykonalo přesná těla a vymezený okolní push blok revize `acea272d` s RAM hranicemi. Ve vydaných APK 1.41.0+55 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (těla obou funkcí jsou shodná) mají `fetchServerInto` a `doPush` doplněné brány adresy a tokenu; ty byly přečteny, ne vykonány. Celý servisní cyklus ani skutečný server tím nejsou převzaté. Dvě karty na konci stránky (push měření Syai a podpora Syai na serveru) popisují definice přidané do vydaného APK 1.41.0+55, shodné v APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře; jsou přečtené ze zdroje, ne vykonané.

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-18d790929872f6ec"></a>
### `BackgroundCgmService.selectReadingsToPush`

**ID:** `SYMBOL-18d790929872f6ec` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1962`

```dart
static List<Map<String, dynamic>> selectReadingsToPush(
    List<Map<String, dynamic>> readings, {
    required int? hwmMs,
    required int? lastFullPushMs,
    required DateTime now,
  })
```

Vybere překrývající se konec řady pro opakované odesílání nebo celé okno při nejistotě.

**Vstupy, výsledek, účinky a meze:** `readings` je seznam map, `hwmMs` a `lastFullPushMs` jsou místní značky v epochových milisekundách nebo `null`; `now` určuje čas rozhodnutí. HWM znamená nejnovější čas použitý při předchozím odesílání. Při prázdném vstupu nebo nejistotě vrátí původní seznam: HWM chybí či není kladná, leží více než 2 minuty v budoucnosti, je více než 2 hodiny stará, značka plného odeslání chybí či není kladná nebo je alespoň hodinu stará. Totéž nastane při neřetězcovém či neparsovatelném čase kterékoli položky. Jinak vrátí nový seznam bodů s časem přísně větším než HWM − 15 minut, ve stejném pořadí a se stejnými objekty položek. Výsledek může být prázdný. Vstup nemění, neověřuje hodnotu ani zdroj a samostatně neodmítá budoucí značku plného odeslání. Používá ji závěrečná větev odesílání LLU po alarmovém průchodu. HWM sama nepotvrzuje uložení každého bodu; omezení volajícího popisuje FIND-D3-675.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-282db40b610a36e9"></a>
### `BackgroundCgmService._recordPushHighWaterMark`

**ID:** `SYMBOL-282db40b610a36e9` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2006`

```dart
static Future<void> _recordPushHighWaterMark(
    SharedPreferences prefs,
    List<Map<String, dynamic>> pushed, {
    required bool fullPush,
    required DateTime now,
  })
```

Posune místní optimalizační značku na nejnovější odeslaný čas a případně označí plný průchod.

**Vstupy, výsledek, účinky a meze:** Přebírá úložiště `prefs`, seznam odeslaných map `pushed`, příznak `fullPush` a čas `now`. Pomocí `_newestReadingTs` najde nejnovější použitelný čas. Značku HWM zapíše, jen pokud jeho epochové milisekundy převyšují dosavadní značku, případně výchozí nulu. Při `fullPush` navíc zapíše `now` jako čas plného odeslání, i když seznam neobsahuje použitelný čas. Jediný blok `try/catch` chybu pohltí: předchozí zápis se nevrací a chyba prvního zápisu může přeskočit druhý. Nejde o atomickou operaci při souběhu. Funkce neověřuje zdroj, stáří ani položkové potvrzení. Volající ji spouští po HTTP 200/201 bez vyhodnocení `rejected_items`.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-3618ec01eb6fa0ed"></a>
### `BackgroundCgmService._newestReadingTs`

**ID:** `SYMBOL-3618ec01eb6fa0ed` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2033`

```dart
static DateTime? _newestReadingTs(List<Map<String, dynamic>> readings)
```

Najde nejnovější parseovatelný čas měření v seznamu map.

**Vstupy, výsledek, účinky a meze:** V seznamu `readings` zkouší `timestamp`, pouze pokud je řetězcem a `DateTime.tryParse` uspěje. Neplatné položky přeskočí; při shodném nejnovějším čase ponechá první nalezený výsledek. Prázdný seznam či absence použitelných časů vrací `null`. Hodnotu, zdroj, budoucnost ani absolutní stáří neověřuje. Výsledek používá zápis HWM i provozní evidence CGM. Funkce seznam nemění a nevytváří měření.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-a8f8f362f2e0fd3f"></a>
### `BackgroundCgmService._bgParseServerReadings`

**ID:** `SYMBOL-a8f8f362f2e0fd3f` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2977`

```dart
static int _bgParseServerReadings(
    String body,
    List<Map<String, dynamic>> out,
  )
```

Převede odpověď seznamu serverových glykémií na čtyřpolové mapy pozadí.

**Vstupy, výsledek, účinky a meze:** Přebírá tělo odpovědi `body` a doplňovaný seznam `out`. Očekává objekt JSON s polem `items`. Položky bez číselné `value` nebo parsovatelného řetězcového `timestamp` přeskočí. Přidává čtyři pole: hodnotu jako `double`, ISO čas v UTC, řetězcový `source` s náhradou `server` a řetězcový `idempotency_key` s náhradou `server_<epochové sekundy>`. Pole `sensor_serial`, `raw_value` a `is_calibration` nepřenáší. Neprovádí kontrolu fyziologického rozsahu ani konečnosti čísla. Nesprávný typ zdroje nebo idempotentního klíče může přejít do společného `catch`: funkce skončí s nulovým počtem, ale již přidané položky v `out` zůstanou. Takový negativní příklad porušuje dnešní typový serverový kontrakt. Funkci volá `fetchServerInto`; návrat nuly proto obecně nezaručuje nezměněný seznam.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-00b81e146f511c79"></a>
### `BackgroundCgmService.serverReadingsUris`

**ID:** `SYMBOL-00b81e146f511c79` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3048`

```dart
static List<Uri> serverReadingsUris(String backendUrl, DateTime now)
```

Připraví dvě adresy pro aktuální serverové okno a starší zálohu.

**Vstupy, výsledek, účinky a meze:** Přebírá základní adresu `backendUrl` a `now`. Připojuje cestu `/api/v1/glucose/readings/`, aniž normalizuje koncové lomítko základní adresy. První URI má `since` rovné času v UTC minus 20 minut, `newest_first=true` a `limit=200`. Druhé má pouze `limit=3` a `newest_first=true`. Sama neposílá požadavek, neověřuje přístup ani čerstvost odpovědi a nestránkuje. Používá ji `fetchServerInto`. Dvě stě bodů nemusí pokrýt libovolně husté celé okno; tři záložní body mohou být staré.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-72aa15dd1277d035"></a>
### `BackgroundCgmService._bgSyncCGM.fetchServerInto`

**ID:** `SYMBOL-72aa15dd1277d035` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3699`

```dart
Future<String?> fetchServerInto(List<Map<String, dynamic>> out)
```

Zkusí serverové okno a po prázdném výsledku tříbodovou zálohu.

**Vstupy, výsledek, účinky a meze:** Doplňuje parametr `out`; ze svého okolí přebírá adresu serveru, měnitelný `serverToken`, klienta a obnovu přístupu. Bez adresy vrací `no_server_configured` a bez tokenu `no_backend_token`, v obou případech bez požadavku; současní volající ji však bez tokenu nevolají. Pro každou připravenou adresu odešle GET s Bearer tokenem a časovým limitem 15 sekund. Po 401/403 smí jednou obnovit token a zopakovat danou adresu; nový token zachová i pro následující požadavky. Jiný status než 200 ihned vrací jako `server_http_N`. Kladný počet z parseru znamená úspěch vyjádřený `null`; při nule zkusí další adresu a po vyčerpání vrací `server_no_readings`. Výjimku převádí na `server_pull_exception`. Seznam nečistí, takže parserova částečná mutace může zůstat i při chybě. Volají ji primární a záložní serverová větev i doplnění `alarmExtra`. Ověření používalo klienta v RAM.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-a8b9394a509d6c1c"></a>
### `BackgroundCgmService._bgSyncCGM.pullFromServer`

**ID:** `SYMBOL-a8b9394a509d6c1c` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3737`

```dart
Future<bool> pullFromServer()
```

Vyhodnotí výsledek serverového stažení a označí získaná měření.

**Vstupy, výsledek, účinky a meze:** Bez přímých parametrů používá zachycené `readings`, `prefs` a `fetchServerInto`. Chybový kód odlišný od `server_no_readings` zaznamená jako selhání a vrátí `false`. Prázdný seznam rovněž skončí zaznamenáním `server_no_readings` a výsledkem `false`. Jinak zaznamená získání CGM podle zdroje první položky, s náhradou `server`, a nejnovějšího času z `_newestReadingTs`; vrátí `true`. Kód `server_no_readings` tedy nebrání úspěchu, pokud seznam již obsahuje částečná data. Úspěch nezaručuje čerstvost ani vyhodnocení či doručení alarmů. Funkci volá serverová i záložní větev `_bgSyncCGM`.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-5357c3a8556fc78a"></a>
### `BackgroundCgmService._bgSyncCGM.fallbackToServer`

**ID:** `SYMBOL-5357c3a8556fc78a` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3776`

```dart
Future<bool> fallbackToServer(String reason)
```

Přepne po selhání LLU na server a oddělí částečné LLU výsledky.

**Vstupy, výsledek, účinky a meze:** Důvod `reason` uloží do `lluFallbackCode`, nastaví `fromServer=true`, vyprázdní `readings` a vrátí výsledek `pullFromServer`. Tím oddělí částečné LLU výsledky od serverového pokusu. Příznak přepnutí i důvod zůstanou nastavené, i když serverový pokus selže. Funkce nepřihlašuje účet ani nevyhodnocuje alarmy. Používá ji záchranná LLU větev; při izolovaném ověření byly zachycené proměnné výslovnými poli nosiče v RAM.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-79139d61f94e4f17"></a>
### `BackgroundCgmService._bgSyncCGM.doPush`

**ID:** `SYMBOL-79139d61f94e4f17` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:4931`

```dart
Future<http.Response> doPush(String token)
```

Sestaví jeden dávkový HTTPpožadavek na odeslání vybraných glykémií.

**Vstupy, výsledek, účinky a meze:** Přebírá `token` a z okolí používá adresu `pushUrl`, `toPush` a `_bgClient`. Okolní blok ji volá jen s tokenem, známou adresou a po kontrole, že se nezměnil účet. Posílá POST na `/api/v1/glucose/readings/` s hlavičkami `Authorization: Bearer …` a `Content-Type: application/json`; tělem je JSON s polem `readings` obsahujícím `toPush`. Časový limit je 15 sekund. Vrací odpověď nebo výjimku; sama neopakuje požadavek ani nepotvrzuje uložení bodů. Okolní blok smí po 401/403 jednou obnovit token a požadavek opakovat. Po 200/201 zaznamená úspěch a HWM před čtením JSON; `accepted_count` použije jen pro výpis a `rejected_items` ignoruje. Ověřen byl tento přesný úzký blok s klientem v RAM, nikoli celá `_bgSyncCGM`.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [současné položkové omezení](../../technika/cgm-prenos-a-okna.md#potvrzeni-polozek), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-prenos-okna-20261023).

<a id="symbol-7972d3670d5558e3"></a>
### `BackgroundCgmService._bgPushSyai`

**ID:** `SYMBOL-7972d3670d5558e3` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1709`

```dart
/// 🔌 SYAI (fáze 2): push měření Syai na server (`POST /glucose/readings/`,
  /// stejný endpoint i tvar jako Libre). Kurzor se posune AŽ po 200/201 —
  /// jinak se stejná měření pošlou příště (server deduplikuje
  /// `idempotency_key`). ⛔ Nikdy nehází, ⛔ nepřepisuje stav Libre pushe.
  ///
  /// ⭐ B-2 (27. 10. 2026): posílá se JEN serveru, který ve `version-info`
  /// hlásí `modules.cgm_syai: true` ([_bgSyaiServerPodporuje]); jinak kurzor
  /// stojí a data čekají ve frontě. Odmítne-li server položku jako
  /// `unknown_source`, kurzor stojí taky. ⛔ Alarm na pushi nezávisí.
  static Future<void> _bgPushSyai(
    SharedPreferences prefs,
    SyaiKrokPozadi syai, {
    required String url,
    required String token,
  })
```

Pošle měření Syai za kurzorem na zvolený server.

**Vstupy, výsledek, účinky a meze:** Přebírá krok Syai, adresu a token zachycené pro push. Nejprve se zeptá na podporu serveru; bez kladné odpovědi zapíše důvod (server bez Syai, nevíme) a kurzor stojí. Jinak pošle `POST /api/v1/glucose/readings/` s polem `readings` a limitem 15 sekund; po 401/403 jednou obnoví token a zopakuje. Za přijetí bere jen 200/201. Pozná-li odmítnutí `unknown_source`, uloží nepodporu serveru a kurzor stojí; jinak kurzor posune, vymaže stav pushe a zkusí uklidit staré díly fronty. Jiný status jen vypíše. Každou výjimku zachytí. Volá se až po alarmech a jen s tokenem, adresou a nezměněným účtem; alarm na něm nezávisí. [Kdy se Syai smí posílat](../../technika/syai-server-podpora.md). Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `5240b2ef4`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [Syai: kdy se měření mohou posílat na server](../../technika/syai-server-podpora.md).

<a id="symbol-e8e04b257b52172a"></a>
### `BackgroundCgmService._bgSyaiServerPodporuje`

**ID:** `SYMBOL-e8e04b257b52172a` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1782`

```dart
/// B-2: hlásí server `modules.cgm_syai: true`? Uložené ověření pro týž
  /// server platí 6 h (ne: 1 h); jinak `GET /api/v1/version-info`. Síť
  /// selže ⇒ poslední známá hodnota téhož serveru, jinak `null` (nevíme ⇒
  /// ⛔ posílat). Nehází.
  static Future<bool?> _bgSyaiServerPodporuje(
    SharedPreferences prefs,
    String url,
  )
```

Zjistí, zda zvolený server přijímá měření Syai.

**Vstupy, výsledek, účinky a meze:** Nejprve přečte uložený výsledek pro přesně tentýž origin; je-li časově platný, vrátí jej bez sítě. Jinak pošle `GET /api/v1/version-info` s limitem 10 sekund a jen z odpovědi 200 rozpozná `modules.cgm_syai`; rozpoznaný výsledek uloží a vrátí. Při jiném statusu, nerozpoznaném těle nebo výjimce vrátí poslední uloženou hodnotu téhož serveru, i prošlou, a bez ní `null` (nevíme, neposílá se). Čtení uložené hodnoty není uvnitř vlastního catch. Na alarmy nemá vliv. [Cache a meze platnosti](../../technika/syai-server-podpora.md). Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `0a20899a7`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Datový průchod a rozhodovací karta](../../technika/cgm-prenos-a-okna.md), [Syai: kdy se měření mohou posílat na server](../../technika/syai-server-podpora.md).

