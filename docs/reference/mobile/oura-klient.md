# Reference celého mobilního klienta Oura

[Reference](../README.md) · [Technický kontext](../../technika/oura-pripojeni-a-klient.md) · [Návod](../../uzivatel/oura.md)

Všech 50 definic má výklad podle současného kódu. Sada 59 kontrol vykonala původní klientské třídy, parsery a gettery s původní cache a RAM transportem. Nejde o HTTP, Flutter ani klinické ověření. Jedenáct starších karet má zachované identity a historii důkazů.

## Modul `mobile/lib/data/remote/oura_api_client.dart`

<a id="symbol-dd37ff470aa0f6e4"></a>
### `OuraApiClient`

**ID:** `SYMBOL-dd37ff470aa0f6e4` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:6`

```dart
class OuraApiClient
```

Zprostředkuje mobilní přístup k integraci Oura přes vlastní backend.

**Vstupy, výsledek, účinky a meze:** Vlastní injektované Dio a prefix /api/v1/oura. Tři odpovědi Přehledu sdílejí AsyncTtlCache s TTL 90 sekund. Adresu serveru, přihlašovací hlavičky a transportní timeouty dodává síťová vrstva. Třída sama nekomunikuje s cloudem Oura ani neukládá jeho tokeny.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Sdílená síťová závislost registrovaná pro připojení, Přehled a koordinátor Oury.


<a id="symbol-452217a33a9dc2ef"></a>
### `OuraApiClient.new`

**ID:** `SYMBOL-452217a33a9dc2ef` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:8`

```dart
OuraApiClient({required this.dio})
```

Převezme síťového klienta pro volání vlastního backendu.

**Vstupy, výsledek, účinky a meze:** Povinný parametr dio se uloží bez přihlášení nebo síťového požadavku. Různé instance přesto používají stejné globální klíče cache; oddělení účtů zajišťuje generace AccountScope.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Sdílená síťová závislost registrovaná pro připojení, Přehled a koordinátor Oury.


<a id="symbol-5218d2c714fa9366"></a>
### `OuraApiClient.getStatus`

**ID:** `SYMBOL-5218d2c714fa9366` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:17`

```dart
Future<OuraStatus> getStatus()
```

Načte stav nastavení připojení a udělených oprávnění.

**Vstupy, výsledek, účinky a meze:** GET /status převádí neprázdnou odpověď Map pomocí OuraStatus.fromJson. Null data nebo nesprávný typ vyvolají chybu; metoda nemá vlastní cache ani náhradní úspěch. Connected znamená existenci serverové konfigurace, nikoli potvrzení funkčního přenosu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraConnectionTile._loadStatus v oura_connection_tile.dart; návrat i ruční obnova připojení.


<a id="symbol-089182ec22ce5f49"></a>
### `OuraApiClient.getLoginUrl`

**ID:** `SYMBOL-089182ec22ce5f49` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:23`

```dart
String getLoginUrl(String baseUrl)
```

Sestaví starší přihlašovací adresu bez síťového požadavku.

**Vstupy, výsledek, účinky a meze:** Vrátí zadané baseUrl a /api/v1/oura/login prostým spojením. Koncové lomítko neořezává, adresu nevaliduje a nepřidá přihlašovací údaj. Serverový GET vyžaduje účet; otevření řetězce v externím prohlížeči samo nepřenese bearer hlavičku mobilu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Starší kompatibilní přihlašovací rozhraní; současná dlaždice volá createLoginUrl.


<a id="symbol-2f460b28e8f88f5d"></a>
### `OuraApiClient.createLoginUrl`

**ID:** `SYMBOL-2f460b28e8f88f5d` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:26`

```dart
Future<String> createLoginUrl()
```

Vyžádá autorizační adresu, kterou lze otevřít v externím prohlížeči.

**Vstupy, výsledek, účinky a meze:** POST /login-url čte authorize_url jako String z neprázdné Map. Vazbu state na účet vytváří server. Chybějící pole, chybný typ nebo transportní chyba se předají volajícímu; klient vrácenou URL sám nevaliduje.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraConnectionTile._connect při prvním spojení nebo obnovení oprávnění.


<a id="symbol-fb5e9f4bb22db766"></a>
### `OuraApiClient.triggerSync`

**ID:** `SYMBOL-fb5e9f4bb22db766` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:32`

```dart
Future<OuraSyncResult> triggerSync()
```

Požádá o ruční stažení posledních tří dní.

**Vstupy, výsledek, účinky a meze:** POST /sync nemá tělo. Odpověď převádí OuraSyncResult.fromJson; HTTP 200 s partial, skipped nebo error neznamená úplný úspěch. Výjimku transportu ani parsování zde nezachytává.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraConnectionTile._sync na tlačítku Synchronizovat.


<a id="symbol-1c9b5952fc8ad757"></a>
### `OuraApiClient.syncIfStale`

**ID:** `SYMBOL-1c9b5952fc8ad757` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:38`

```dart
Future<OuraSyncResult?> syncIfStale()
```

Požádá o doplnění dat při zastaralém stavu serverového stahování.

**Vstupy, výsledek, účinky a meze:** POST /sync-if-stale vrací při null těle null. Pouze DioException s HTTP 404 převede na null a ladicí zprávu pro kompatibilitu se starším backendem. Ostatní chyby vyhodí znovu. Stáří rozhoduje server; metoda sama neinvaliduje cache ani neověřuje stáří měření.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraForegroundSync._run pro návrat do popředí.


<a id="symbol-12749bce12c89d98"></a>
### `OuraApiClient.invalidateDashboardCache`

**ID:** `SYMBOL-12749bce12c89d98` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:66`

```dart
static void invalidateDashboardCache()
```

Zneplatní tři odpovědi Oury uložené pro Přehled.

**Vstupy, výsledek, účinky a meze:** Invaliduje přesné klíče oura:latest, oura:sick-day-check a oura:morning-strain. Nemění serverová data a sama neposílá GET ani oznámení widgetům. Následující čtení vyvolá nové načtení; generační ochranu vlastní společná cache.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraForegroundSync po completed/partial a při platné generaci účtu.


<a id="symbol-76a8b2f01462c58a"></a>
### `OuraApiClient.disconnect`

**ID:** `SYMBOL-76a8b2f01462c58a` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:74`

```dart
Future<void> disconnect()
```

Požádá server o odpojení integrace Oura.

**Vstupy, výsledek, účinky a meze:** Čeká na POST /disconnect a odpověď neparsuje. Chybu předá volajícímu. Sama nečistí cache Přehledu ani nemaže již staženou zdravotní historii.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraConnectionTile._disconnect na akci Odpojit.


<a id="symbol-6211f89e006c950f"></a>
### `OuraApiClient.getLatest`

**ID:** `SYMBOL-6211f89e006c950f` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:79`

```dart
Future<OuraLatest> getLatest()
```

Načte poslední údaje pro odznak Oury.

**Vstupy, výsledek, účinky a meze:** Používá AsyncTtlCache.run s klíčem oura:latest a TTL 90 sekund. Platný záznam sdílí výsledek i běžící Future. Chyby a změnu generace účtu řeší společná cache; 90 sekund není maximální stáří noci. Parsování vlastní OuraLatest.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Načtení odznaku Oury v dashboard_page.dart.


<a id="symbol-ce7827ed56f05946"></a>
### `OuraApiClient.getLatest.@run:1`

**ID:** `SYMBOL-ce7827ed56f05946` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:81`

```dart
()
```

Při chybějící platné cache provede GET posledních údajů.

**Vstupy, výsledek, účinky a meze:** Čeká na Dio GET /api/v1/oura/latest a převádí r.data! přes OuraLatest.fromJson. Chybu zde nezachytává. Null nebo vadná odpověď se nemění v nulové fyziologické hodnoty.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Načtení odznaku Oury v dashboard_page.dart.


<a id="symbol-46b9c0786a6623d0"></a>
### `OuraApiClient.getSickDayCheck`

**ID:** `SYMBOL-46b9c0786a6623d0` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:87`

```dart
Future<SickDayResult> getSickDayCheck()
```

Načte serverový výsledek známek nemoci či zátěže.

**Vstupy, výsledek, účinky a meze:** Používá AsyncTtlCache.run s klíčem oura:sick-day-check a TTL 90 sekund. Sdílí probíhající požadavek i platný výsledek. Neprovádí vlastní výpočet ani klinickou validaci; odpověď převádí SickDayResult.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Načtení panelu nemoci v dashboard_page.dart a BolusCalculatorCubit při doplnění kontextu.


<a id="symbol-69c36c55bcc77c36"></a>
### `OuraApiClient.getSickDayCheck.@run:1`

**ID:** `SYMBOL-69c36c55bcc77c36` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:89`

```dart
()
```

Při chybějící platné cache provede GET známek zátěže.

**Vstupy, výsledek, účinky a meze:** Čeká na Dio GET /api/v1/oura/sick-day-check a převádí r.data! přes SickDayResult.fromJson. Bez místního catch; neúspěch musí rozlišit volající UI. Tato closure neurčuje podmínku zobrazení panelu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Načtení panelu nemoci v dashboard_page.dart a BolusCalculatorCubit při doplnění kontextu.


<a id="symbol-ae3d07578d47bc10"></a>
### `OuraApiClient.getMorningStrain`

**ID:** `SYMBOL-ae3d07578d47bc10` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:95`

```dart
Future<MorningStrainResult> getMorningStrain()
```

Načte serverové skóre ranní zátěže a jeho dostupnost.

**Vstupy, výsledek, účinky a meze:** Používá AsyncTtlCache.run s klíčem oura:morning-strain a TTL 90 sekund. Sdílí výsledek i běžící požadavek. Stáří noci a dostupnost jednotlivých složek zůstávají vlastnostmi odpovědi, nikoli TTL cache.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Načtení odznaku ranní zátěže v dashboard_page.dart.


<a id="symbol-328c9bba68918ff4"></a>
### `OuraApiClient.getMorningStrain.@run:1`

**ID:** `SYMBOL-328c9bba68918ff4` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:97`

```dart
()
```

Při chybějící platné cache provede GET ranní zátěže.

**Vstupy, výsledek, účinky a meze:** Čeká na Dio GET /api/v1/oura/morning-strain a převádí r.data! pomocí MorningStrainResult.fromJson. Null nebo vadný typ vyvolá chybu. Chybějící složky parser ponechá jako neznámé, nedopočítává je nulou.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Načtení odznaku ranní zátěže v dashboard_page.dart.


<a id="symbol-5ff8751d443f25cf"></a>
### `OuraStatus`

**ID:** `SYMBOL-5ff8751d443f25cf` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:104`

```dart
class OuraStatus
```

Odděluje nastavené připojení, znalost oprávnění a potřebu opětovné autorizace.

**Vstupy, výsledek, účinky a meze:** Obsahuje connected, textový expiresAt a scopes, seznam grantedScopes a nullable spo2Authorized/needsReconnect. Null u dvou posledních polí je odlišné od false. Objekt sám neověřuje platnost tokenu u poskytovatele.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getStatus a OuraConnectionTile; callbacky parseru volá OuraStatus.fromJson.


<a id="symbol-146308f8bd1a7ea0"></a>
### `OuraStatus.new`

**ID:** `SYMBOL-146308f8bd1a7ea0` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:136`

```dart
const OuraStatus({
    this.connected = false,
    this.expiresAt,
    this.scopes,
    this.grantedScopes = const [],
    this.spo2Authorized,
    this.needsReconnect,
  })
```

Uloží stav připojení včetně neznámých polí.

**Vstupy, výsledek, účinky a meze:** Const konstruktor má connected=false, prázdný seznam oprávnění a ostatní pole null. ExpiresAt neparsuje na čas. Nevynucuje vzájemnou konzistenci příznaků.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getStatus a OuraConnectionTile; callbacky parseru volá OuraStatus.fromJson.


<a id="symbol-61d062b0b1c87d62"></a>
### `OuraStatus.fromJson`

**ID:** `SYMBOL-61d062b0b1c87d62` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:145`

```dart
factory OuraStatus.fromJson(Map<String, dynamic> json)
```

Převede backendový stav a zachová kompatibilitu se staršími odpověďmi.

**Vstupy, výsledek, účinky a meze:** Výslovný granted_scopes seznam má přednost, i když je prázdný; jinak rozdělí scopes podle mezer a čárek. Výslovný spo2_authorized má přednost před odvozením z podřetězce spo2. Prázdný seznam bez výslovného bool vede k null. U reconnectu má bool needs_reconnect přednost; bez něj chybějící connection_state vede k null, přesný needs_reconnect k true a každý jiný nenull údaj k false. Striktní přetypování nesprávných typů může vyvolat chybu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getStatus a OuraConnectionTile; callbacky parseru volá OuraStatus.fromJson.


<a id="symbol-a1bf4a5bdb3f169a"></a>
### `OuraStatus.fromJson.@map:1`

**ID:** `SYMBOL-a1bf4a5bdb3f169a` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:148`

```dart
(e)
```

Převede jednu položku seznamu oprávnění na text.

**Vstupy, výsledek, účinky a meze:** Volá e.toString bez validace nebo filtrování. Také null se změní na text null. Neprázdný seznam tím může splnit scopesKnown, aniž by obsahoval skutečně použitelné oprávnění.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getStatus a OuraConnectionTile; callbacky parseru volá OuraStatus.fromJson.


<a id="symbol-94a2f267f2242633"></a>
### `OuraStatus.fromJson.@where:1`

**ID:** `SYMBOL-94a2f267f2242633` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:153`

```dart
(s)
```

Vynechá prázdné části kompatibilního řetězce oprávnění.

**Vstupy, výsledek, účinky a meze:** Po rozdělení regulárním výrazem ponechá s.isNotEmpty. Neověřuje katalog povolených scopes a neodstraňuje duplicity.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getStatus a OuraConnectionTile; callbacky parseru volá OuraStatus.fromJson.


<a id="symbol-0f0d3b81b35fb5d4"></a>
### `OuraStatus.fromJson.@any:1`

**ID:** `SYMBOL-0f0d3b81b35fb5d4` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:166`

```dart
(s)
```

Rozpozná podřetězec oprávnění SpO₂ bez ohledu na velikost písmen.

**Vstupy, výsledek, účinky a meze:** Vyhodnotí s.toLowerCase().contains('spo2'), tedy také například extapi:spo2. Jde o kompatibilní podřetězcové pravidlo, nikoli kontrolu přesné identity scope.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getStatus a OuraConnectionTile; callbacky parseru volá OuraStatus.fromJson.


<a id="symbol-1936caa0603db9de"></a>
### `OuraStatus.scopesKnown`

**ID:** `SYMBOL-1936caa0603db9de` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:178`

```dart
bool get scopesKnown
```

Oznámí, zda je seznam oprávnění neprázdný.

**Vstupy, výsledek, účinky a meze:** Vrací pouze grantedScopes.isNotEmpty. Nevaliduje položky a nepotvrzuje udělení SpO₂ ani úplnost jiných potřebných oprávnění.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getStatus a OuraConnectionTile; callbacky parseru volá OuraStatus.fromJson.


<a id="symbol-9de48142da6c7885"></a>
### `OuraSyncResult`

**ID:** `SYMBOL-9de48142da6c7885` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:182`

```dart
class OuraSyncResult
```

Uchovává stav a dílčí výsledek serverového stahování.

**Vstupy, výsledek, účinky a meze:** Nese status, počty sleep/readiness/heartrate/spo2, mapu errors a nullable message. Počty jsou počty zpracovaných záznamů, nikoli fyziologické veličiny. Status a přítomnost chyb vyhodnocují samostatné gettery, které nemusí být vzájemně výlučné.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-24ff4e4be3186e7f"></a>
### `OuraSyncResult.new`

**ID:** `SYMBOL-24ff4e4be3186e7f` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:198`

```dart
const OuraSyncResult({
    this.status = '',
    this.sleep = 0,
    this.readiness = 0,
    this.heartrate = 0,
    this.spo2 = 0,
    this.errors = const {},
    this.message,
  })
```

Uloží surový výsledek stahování bez další validace.

**Vstupy, výsledek, účinky a meze:** Const konstruktor má prázdný status, nulové počty, prázdnou mapu chyb a null zprávu. Nevyžaduje soulad statusu s errors ani nezáporné počty. Prázdný výchozí status se nepovažuje za úspěch.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-ce8969f6b7192a31"></a>
### `OuraSyncResult.fromJson`

**ID:** `SYMBOL-ce8969f6b7192a31` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:208`

```dart
factory OuraSyncResult.fromJson(Map<String, dynamic> json)
```

Převede výsledek synchronizace včetně dílčích chyb.

**Vstupy, výsledek, účinky a meze:** Status má výchozí prázdný text a int počty výchozí nulu. Errors typu Map převede na textovou mapu, jiný typ nahradí prázdnou. Pro message upřednostní reason před message. Nesprávné typy statusu, počtů nebo vybrané zprávy mohou vyvolat chybu. Časová pole last_sync_at/latest_measurement_at zde neuchovává.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-66f41d960ae5e174"></a>
### `OuraSyncResult.fromJson.@map:1`

**ID:** `SYMBOL-66f41d960ae5e174` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:217`

```dart
(k, v)
```

Převede jeden pár mapy chyb na textový klíč a textovou hodnotu.

**Vstupy, výsledek, účinky a meze:** Vytvoří MapEntry(k.toString(), v.toString()), také pro null. Nevysvětluje příčinu a nefiltruje obsah zprávy; o vhodnosti jejího zobrazení rozhoduje další vrstva.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-226e1de702c246ca"></a>
### `OuraSyncResult.isFullSuccess`

**ID:** `SYMBOL-226e1de702c246ca` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:223`

```dart
bool get isFullSuccess
```

Rozpozná deklarovaný úplný úspěch bez dílčích chyb.

**Vstupy, výsledek, účinky a meze:** True pouze při status=='completed' a prázdné errors. Nepotvrzuje nové měření ani čerstvost všech kategorií.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-cef71de7d79a8553"></a>
### `OuraSyncResult.isPartial`

**ID:** `SYMBOL-cef71de7d79a8553` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:227`

```dart
bool get isPartial
```

Rozpozná deklarovaný částečný výsledek nebo přítomné dílčí chyby.

**Vstupy, výsledek, účinky a meze:** True při status=='partial' nebo neprázdné errors. Může současně platit isError či isSkipped; gettery nejsou jedna výlučná stavová množina.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-9d170789d853b5ed"></a>
### `OuraSyncResult.isSkipped`

**ID:** `SYMBOL-9d170789d853b5ed` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:229`

```dart
bool get isSkipped
```

Rozpozná přeskočenou synchronizaci.

**Vstupy, výsledek, účinky a meze:** Vrací pouze status=='skipped'. Nezkoumá chyby, počty ani čas posledního měření.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-62017a96ebe348b4"></a>
### `OuraSyncResult.isError`

**ID:** `SYMBOL-62017a96ebe348b4` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:231`

```dart
bool get isError
```

Rozpozná serverem vrácený stav error.

**Vstupy, výsledek, účinky a meze:** Vrací pouze status=='error'. Transportní DioException není instancí tohoto výsledku a musí se řešit odděleně.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-a359c2e77b19272c"></a>
### `OuraSyncResult.stahlNovaData`

**ID:** `SYMBOL-a359c2e77b19272c` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:233`

```dart
bool get stahlNovaData
```

Určí, zda má volající obnovit odznaky po stahování.

**Vstupy, výsledek, účinky a meze:** True při completed nebo partial, bez kontroly errors či počtů. Fresh, not_connected, skipped a error vrací false. Název neprokazuje, že byl zpracován alespoň jeden nový záznam.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.triggerSync/syncIfStale, OuraConnectionTile._sync a OuraForegroundSync; parser vytváří model a gettery čte volající.


<a id="symbol-cd42acabd23cbf5e"></a>
### `OuraLatest`

**ID:** `SYMBOL-cd42acabd23cbf5e` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:238`

```dart
class OuraLatest
```

Uchovává poslední spánkové údaje a readiness pro odznak.

**Vstupy, výsledek, účinky a meze:** Obsahuje available, nullable skóre, teplotní odchylku, průměrné HRV a lastDate. V GlucoBite jde o odchylku v °C a HRV v ms; skóre je bezrozměrné. Server vybírá datum ze spánku, pokud existuje, takže nemusí být společné pro každou hodnotu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getLatest a odznak Oury v Dashboardu.


<a id="symbol-b7e1f0e4964e196a"></a>
### `OuraLatest.new`

**ID:** `SYMBOL-b7e1f0e4964e196a` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:246`

```dart
const OuraLatest({
    this.available = false,
    this.readinessScore,
    this.sleepScore,
    this.temperatureDeviation,
    this.averageHrv,
    this.lastDate,
  })
```

Uloží případně neúplný poslední výsledek bez vymyšlených nul.

**Vstupy, výsledek, účinky a meze:** Const konstruktor má available=false a ostatní pole null. Neprovádí lokální výpočet teploty, HRV nebo skóre ani kontrolu jejich fyziologického rozsahu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getLatest a odznak Oury v Dashboardu.


<a id="symbol-644c7c739226fca4"></a>
### `OuraLatest.fromJson`

**ID:** `SYMBOL-644c7c739226fca4` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:255`

```dart
factory OuraLatest.fromJson(Map<String, dynamic> json)
```

Převede poslední serverové hodnoty se zachováním neznáma.

**Vstupy, výsledek, účinky a meze:** Available má výchozí false; skóre musí být int nebo null, teplotní odchylka a HRV num nebo null a datum String nebo null. Čísla převádí na double. Null se nemění na nulu; neověřuje datum, rozsah ani společnou noc všech veličin.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getLatest a odznak Oury v Dashboardu.


<a id="symbol-6b7e81e3e25f321e"></a>
### `SickDayResult`

**ID:** `SYMBOL-6b7e81e3e25f321e` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:276`

```dart
class SickDayResult
```

Uchovává serverové známky nemoci či zátěže a text pro zobrazení.

**Vstupy, výsledek, účinky a meze:** Nese detected, severity, teplotní odchylku v °C, změny HRV a klidového tepu v procentech, skóre, kompatibilní recommendedActions a nové serverové texty. Detected=false samo nerozliší normální stav a nedostatek dat. Objekt nepředstavuje diagnózu ani vlastní výpočet dávky.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getSickDayCheck, panel nemoci v Dashboardu a kontext BolusCalculatorCubit.


<a id="symbol-f13d1f1e98e475f8"></a>
### `SickDayResult.new`

**ID:** `SYMBOL-f13d1f1e98e475f8` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:294`

```dart
const SickDayResult({
    this.detected = false,
    this.severity,
    this.tempDeviation,
    this.hrvDropPct,
    this.rhrRisePct,
    this.sleepScore,
    this.readinessScore,
    this.recommendedActions = const [],
    this.nadpisServer,
    this.textServer,
  })
```

Uloží výsledek zátěže s oddělenými neznámými ukazateli.

**Vstupy, výsledek, účinky a meze:** Const konstruktor má detected=false, prázdný seznam doporučení a ostatní pole null. Starší doporučení zůstávají uložená pro kompatibilitu; aktuální getter text z nich odstavec nesestavuje.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getSickDayCheck, panel nemoci v Dashboardu a kontext BolusCalculatorCubit.


<a id="symbol-7f2b9558879d9282"></a>
### `SickDayResult.text`

**ID:** `SYMBOL-7f2b9558879d9282` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:307`

```dart
String get text
```

Vybere jednotný serverový text nebo aktuální záložní větu.

**Vstupy, výsledek, účinky a meze:** Ořízne textServer pomocí trim. Null nebo prázdný text nahradí kSickDayTextZaloha, jinak použije serverový text. RecommendedActions se zde nezobrazují. Změna proti předchozí doložené revizi upravila vykání záložní věty; práh 11,1 mmol/l se tím nezměnil.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getSickDayCheck, panel nemoci v Dashboardu a kontext BolusCalculatorCubit.


<a id="symbol-9e5e710e413f2a59"></a>
### `SickDayResult.nadpis`

**ID:** `SYMBOL-9e5e710e413f2a59` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:315`

```dart
String get nadpis
```

Vybere serverový nadpis nebo záložní označení závažnosti.

**Vstupy, výsledek, účinky a meze:** Neprázdný oříznutý nadpisServer má přednost. Jinak alert a urgent dávají Možná nemoc, ostatní hodnoty včetně null dávají Tělo pod zátěží. Getter nekontroluje detected; samotné zobrazení panelu určuje UI.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getSickDayCheck, panel nemoci v Dashboardu a kontext BolusCalculatorCubit.


<a id="symbol-f1dc1c2bb45cf15b"></a>
### `SickDayResult.fromJson`

**ID:** `SYMBOL-f1dc1c2bb45cf15b` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:324`

```dart
factory SickDayResult.fromJson(Map<String, dynamic> json)
```

Převede výsledek serverové detekce bez přepočtu ukazatelů.

**Vstupy, výsledek, účinky a meze:** Detected má výchozí false. Číselné odchylky zůstávají nullable double, skóre nullable int, texty nullable String a seznam doporučení se převádí na texty. Neprovádí převod procent na zlomek, kontrolu klinického rozsahu ani doplnění chybějících podkladů.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getSickDayCheck, panel nemoci v Dashboardu a kontext BolusCalculatorCubit.


<a id="symbol-2e6a7a37feb84915"></a>
### `SickDayResult.fromJson.@map:1`

**ID:** `SYMBOL-2e6a7a37feb84915` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:333`

```dart
(e)
```

Zachová jednu kompatibilní položku doporučení jako text.

**Vstupy, výsledek, účinky a meze:** Volá e.toString včetně null. Výsledek se uchová v recommendedActions, ale getter text z něj neobnovuje starší formulace o dávkování.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getSickDayCheck, panel nemoci v Dashboardu a kontext BolusCalculatorCubit.


<a id="symbol-4d93f32541e645bf"></a>
### `MorningStrainFreshness`

**ID:** `SYMBOL-4d93f32541e645bf` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:341`

```dart
enum MorningStrainFreshness
```

Pojmenovává kalendářní stáří noci z pohledu telefonu.

**Vstupy, výsledek, účinky a meze:** Hodnoty jsou dnes, vcera, stara a neznama. FreshnessAt zařazuje také budoucí datum jako dnes. Nejde o stáří posledního serverového pokusu ani o TTL síťové cache.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-7b689df323cb164f"></a>
### `MorningStrainResult`

**ID:** `SYMBOL-7b689df323cb164f` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:357`

```dart
class MorningStrainResult
```

Uchovává ranní skóre a vysvětlení dostupnosti jeho složek.

**Vstupy, výsledek, účinky a meze:** Nese available, nullable bezrozměrné skóre, riskLevel, prediction, tip, datum noci, reason, lastDate, neznámé složky a mapu jejich nullable hodnot. Chybějící komponenta není nula. Objekt neopakuje serverový algoritmus ani neupravuje dávku.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-00e165c0d191c651"></a>
### `MorningStrainResult.new`

**ID:** `SYMBOL-00e165c0d191c651` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:385`

```dart
const MorningStrainResult({
    this.available = false,
    this.score,
    this.riskLevel,
    this.prediction,
    this.tip,
    this.date,
    this.reason,
    this.lastDate,
    this.unknownComponents = const [],
    this.componentValues = const {},
  })
```

Uloží i nedostupný nebo neúplný ranní výsledek.

**Vstupy, výsledek, účinky a meze:** Const konstruktor má available=false, prázdný seznam a mapu, ostatní pole null. Nevynucuje soulad available se score nebo důvodem nedostupnosti. Jednotku komponent je nutné vykládat podle jména veličiny a serverové výpočetní karty.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-aab1c748325907af"></a>
### `MorningStrainResult.fromJson`

**ID:** `SYMBOL-aab1c748325907af` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:398`

```dart
factory MorningStrainResult.fromJson(Map<String, dynamic> json)
```

Převede ranní výsledek a zachová neznámé složky.

**Vstupy, výsledek, účinky a meze:** Číselné score zaokrouhlí na int; nullable texty čte striktně jako String. Unknown a components deleguje pomocným parserům. Ani při available=false nezahodí datum a důvod. Nekalibruje skóre a nevaliduje jeho rozsah 0 až 100.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-c9364ee6f642eb6d"></a>
### `MorningStrainResult._parseUnknown`

**ID:** `SYMBOL-c9364ee6f642eb6d` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:412`

```dart
static List<String> _parseUnknown(Object? raw)
```

Převede seznam neznámých složek nebo vrátí prázdný seznam.

**Vstupy, výsledek, účinky a meze:** Jiný vstup než List vrací jako const []. Položky seznamu převádí toString bez deduplikace a bez kontroly povolených názvů. Sám dostupnost výsledku nepřepočítává.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-78eae3e4f209c146"></a>
### `MorningStrainResult._parseUnknown.@map:1`

**ID:** `SYMBOL-78eae3e4f209c146` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:414`

```dart
(e)
```

Převede jednu identitu neznámé komponenty na text.

**Vstupy, výsledek, účinky a meze:** Volá e.toString, tedy i null převádí na text null. Nepřiřazuje této složce číslo ani náhradní zdravotní hodnotu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-6a3d7a9b98ab697a"></a>
### `MorningStrainResult._parseComponents`

**ID:** `SYMBOL-6a3d7a9b98ab697a` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:417`

```dart
static Map<String, double?> _parseComponents(Object? raw)
```

Vybere nullable číselné value z mapy komponent.

**Vstupy, výsledek, účinky a meze:** Jiný vstup než Map vrací jako const {}. Pro každou položku čte value pouze z vnořené mapy; num převede na double, jinak ponechá null. Zachová i neznámé klíče jako text. Neprovádí přepočet jednotek nebo doplnění složek.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-5f2960d906011cf8"></a>
### `MorningStrainResult._parseComponents.@forEach:1`

**ID:** `SYMBOL-5f2960d906011cf8` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:420`

```dart
(key, value)
```

Převede jednu komponentu a zachová nečíselný údaj jako null.

**Vstupy, výsledek, účinky a meze:** Klíč převede na text. U vnořené mapy přečte pole value; číselnou hodnotu převede na double, jiný nebo chybějící údaj uloží jako null. Nevymýšlí nulovou komponentu ani nepočítá skóre.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-4b04da2bf9c2fc32"></a>
### `MorningStrainResult.nightDate`

**ID:** `SYMBOL-4b04da2bf9c2fc32` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:427`

```dart
DateTime? get nightDate
```

Zkusí přečíst serverový text noci jako DateTime.

**Vstupy, výsledek, účinky a meze:** Null vrátí jako null, jinak použije DateTime.tryParse. Není to striktní validace výhradně YYYY-MM-DD; parser přijímá také časové a některé přetečené kalendářní podoby. Přijatý čas se zde nepřevádí do pásma telefonu.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.


<a id="symbol-974a8ece6c7d2c1b"></a>
### `MorningStrainResult.freshnessAt`

**ID:** `SYMBOL-974a8ece6c7d2c1b` · **Umístění:** `mobile/lib/data/remote/oura_api_client.dart:434`

```dart
MorningStrainFreshness freshnessAt(DateTime now)
```

Porovná noc s kalendářním dnem telefonu bez hodinového vlivu změny času.

**Vstupy, výsledek, účinky a meze:** Neznámá nightDate vrátí neznama. Z komponent roku, měsíce a dne noci i now vytvoří UTC půlnoci a odečte je. Rozdíl nejvýše nula vrací dnes, jedna vcera, jinak stara. Před porovnáním nepřevádí datum noci do pásma telefonu; očekává kalendářní datum. Samotná hodnota skóre klasifikaci stáří neovlivňuje.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** OuraApiClient.getMorningStrain, odznak ranní zátěže v Dashboardu; vnitřní parsery volá fromJson a nightDate používá freshnessAt.
