# Konfigurace per: zálohovací služba a klient

[Reference](../README.md) · [Technické souvislosti](../../technika/pera-zaloha-a-barvy.md) · [Návod per](../../uzivatel/inzulin-a-pera.md)

Všech 21 symbolů obou celých modulů. Vykonány s výslovnými úložišti a hodinami; žádný skutečný server, účet ani trezor.

## Modul `mobile/lib/core/services/pen_config_sync_service.dart`

<a id="symbol-0ade31cc5938f1f1"></a>
### `PenConfigSyncService`

**ID:** `SYMBOL-0ade31cc5938f1f1` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:11`

```dart
class PenConfigSyncService
```

Zálohuje místní konfiguraci per a obnovuje ji jen do prázdného seznamu.

**Vstupy, výsledek, účinky a meze:** Vlastní debounce 3s, throttle úspěšného push 5min, odklad prázdného pull 6h a příznaky push/aplikace pull. Používá API, místní nastavení a volitelný AccountScope. Nejde o transakční synchronizaci ani úplnou zálohu všech dat pera; model a automatické prostřiky se touto mapou nepřenášejí.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-06a56f278f8be66c"></a>
### `PenConfigSyncService.new`

**ID:** `SYMBOL-06a56f278f8be66c` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:35`

```dart
PenConfigSyncService({
    required PenConfigsApiClient api,
    required UserSettingsService settings,
    AccountScope? accountScope,
  })  : _api = api,
        _settings = settings,
        _accountScope = accountScope
```

Propojí serverového klienta, místní nastavení a případné vlastnictví účtu.

**Vstupy, výsledek, účinky a meze:** API a settings povinné, scope volitelný. Konstrukce sama nezaregistruje hooky, nic nestahuje a neobnovuje vnitřní časy po změně účtu. Hooky připojuje injection.dart.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-69507fc57406c602"></a>
### `PenConfigSyncService.onLocalChange`

**ID:** `SYMBOL-69507fc57406c602` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:77`

```dart
void onLocalChange()
```

Sloučí blízké místní změny do odloženého vynuceného push.

**Vstupy, výsledek, účinky a meze:** Během _applyingPull nic. Jinak zruší předchozí Timer a založí nový 3s. Odklad začíná každou další změnou znovu; po zániku služby jej dispose zruší.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-45546df9995ed17c"></a>
### `PenConfigSyncService.onLocalChange.@Timer:1`

**ID:** `SYMBOL-45546df9995ed17c` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:83`

```dart
()
```

Po době klidu spustí vynucenou zálohu aktuálních per.

**Vstupy, výsledek, účinky a meze:** Nečekaně volá push(force:true), který obsluhuje vlastní chyby. Vynucení obejde 5min throttle, neplatí ale jako fronta změn přijatých během již běžícího push.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-70b8156defc8094c"></a>
### `PenConfigSyncService.onLocalRemove`

**ID:** `SYMBOL-70b8156defc8094c` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:88`

```dart
void onLocalRemove(String penId)
```

Po místním odstranění požádá o serverový tombstone konkrétního pera.

**Vstupy, výsledek, účinky a meze:** Prázdné ID nebo aplikovaný pull ignoruje. Jinak nečekaně _deleteRemote; opakování neúspěšného smazání se v této službě neukládá. Chybějící pero v pozdějším PUT server samo nemaže.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-ae2e80d79a101416"></a>
### `PenConfigSyncService.push`

**ID:** `SYMBOL-ae2e80d79a101416` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:97`

```dart
Future<void> push({bool force = false})
```

Odešle neprázdnou místní sadu po kontrole vlastnictví.

**Vstupy, výsledek, účinky a meze:** První kontrola busy předchází asynchronnímu načtení a kontrole vlastníka; busy se nastaví až později, takže dvě časná volání mohou projít. Nevynucený push potlačí méně než 5min od úspěchu. Chyby zachytí, po úspěšném návratu API nastaví čas i při prázdném parsovaném výsledku. Generaci účtu během požadavku nekontroluje.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-a14969d9a908b0de"></a>
### `PenConfigSyncService.pullIfEmpty`

**ID:** `SYMBOL-a14969d9a908b0de` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:128`

```dart
Future<int> pullIfEmpty({bool force = false})
```

Obnoví parsovatelné serverové konfigurace, pokud dvakrát zjistí prázdný místní seznam.

**Vstupy, výsledek, účinky a meze:** První neprázdný lokál vede hned na 0, bez push. Prázdná serverová odpověď nastaví 6h backoff; neparsovatelná neprázdná bez obnovených řádků nikoli. Před zápisem čte lokál znovu, avšak kontrola a async zápis nejsou atomické. Po zápisu nastaví vlastníka dle tehdy aktivního účtu. Výjimka vrátí 0, neznamená nutně žádnou dřívější změnu.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-5da46c1e72161f9e"></a>
### `PenConfigSyncService._ownsLocalPens`

**ID:** `SYMBOL-5da46c1e72161f9e` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:183`

```dart
Future<bool> _ownsLocalPens()
```

Porovná uloženého vlastníka místní sady s aktuálním účtem před push nebo DELETE.

**Vstupy, výsledek, účinky a meze:** Bez scope/ID nebo při chybě dovolí pokračovat. Chybějící vlastník se adoptuje zápisem aktuálního ID; neshoda zablokuje. Nekontroluje generaci po dalších await a návrat prefs.setInt=false nevyhodnocuje. Nejde o kontrolu každého pole v konfiguraci.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-2299fd82f7fc350e"></a>
### `PenConfigSyncService._setOwner`

**ID:** `SYMBOL-2299fd82f7fc350e` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:207`

```dart
Future<void> _setOwner()
```

Po obnově zapíše ID aktuálního účtu jako vlastníka místní sady.

**Vstupy, výsledek, účinky a meze:** Při null ID nic; výjimky zachytí. Identitu přečte až po obnově, takže bez dalšího guardu nedokládá, že data přišla z téhož účtu.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-bc282132794797d6"></a>
### `PenConfigSyncService._deleteRemote`

**ID:** `SYMBOL-bc282132794797d6` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:218`

```dart
Future<void> _deleteRemote(String penId)
```

Po kontrole vlastnictví odešle explicitní smazání pera.

**Vstupy, výsledek, účinky a meze:** Čeká API DELETE a chybu jen zapíše do debug logu. Neudržuje frontu ani plán opakování; lokální odstranění se tím nevrátí.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-b9664c29cd217544"></a>
### `PenConfigSyncService.dispose`

**ID:** `SYMBOL-b9664c29cd217544` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:228`

```dart
void dispose()
```

Zruší dosud čekající odloženou zálohu.

**Vstupy, výsledek, účinky a meze:** Ruší pouze _debounce Timer. Neodpojuje statické hooky settings, neruší probíhající HTTP, neresetuje throttle a neblokuje pozdější přímá volání.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-d27fa783a4a67a9e"></a>
### `PenConfigSyncService.toWire`

**ID:** `SYMBOL-d27fa783a4a67a9e` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:233`

```dart
static Map<String, dynamic> toWire(PenConfig p)
```

Převede PenConfig na serverovou mapu se snake_case klíči.

**Vstupy, výsledek, účinky a meze:** Přenáší identitu, název, typ/podtyp, barvu, stav náplně a jehly; časy převádí do UTC. Krok dávky jen pokud není null. Model/modelRaw a automatické prostřiky chybějí. Hodnoty nevaliduje a většinu nullable polí posílá explicitně.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-3943611b5d00895a"></a>
### `PenConfigSyncService.fromWire`

**ID:** `SYMBOL-3943611b5d00895a` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:258`

```dart
static PenConfig? fromWire(Map<String, dynamic> j)
```

Sestaví místní PenConfig ze serverového záznamu.

**Vstupy, výsledek, účinky a meze:** Prázdné/oříznuté ID vrátí null; typy polí přetypovává a vadný typ může vyhodit. Chybějící/prázdný insulin_type → rapid, barva → none, hlídání false, počitadlo 0. Nekontroluje rozsahy, záporné objemy ani podporovaný podtyp. Model se neobnoví. Timestamps převádí do lokálního času.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-043e26838eb1bdea"></a>
### `PenConfigSyncService.fromWire.parseTs`

**ID:** `SYMBOL-043e26838eb1bdea` · **Umístění:** `mobile/lib/core/services/pen_config_sync_service.dart:263`

```dart
DateTime? parseTs(Object? v)
```

Rozpozná volitelné datum serverové konfigurace.

**Vstupy, výsledek, účinky a meze:** Prázdný/neřetězcový vstup vrátí null; jinak DateTime.tryParse a toLocal. Vadné datum nevyhodí vlastní validační hlášku a nebrání obnově ostatních polí.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

## Modul `mobile/lib/data/remote/pen_configs_api_client.dart`

<a id="symbol-a5b1a27438896b8b"></a>
### `PenConfigsApiClient`

**ID:** `SYMBOL-a5b1a27438896b8b` · **Umístění:** `mobile/lib/data/remote/pen_configs_api_client.dart:10`

```dart
class PenConfigsApiClient
```

Zprostředkuje síťovou zálohu konfigurací per bez znalosti místního PenConfig.

**Vstupy, výsledek, účinky a meze:** Přijímá Dio s vnější autentizací; GET/PUT vracejí seznam map, DELETE nemá tělo výsledku. Sama nehlídá účet, souběh, retries ani lokální data. Význam převodu má PenConfigSyncService.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-55f2d32bd953b1ee"></a>
### `PenConfigsApiClient.new`

**ID:** `SYMBOL-55f2d32bd953b1ee` · **Umístění:** `mobile/lib/data/remote/pen_configs_api_client.dart:11`

```dart
PenConfigsApiClient({required this.dio})
```

Převezme Dio používané pro konfigurace per.

**Vstupy, výsledek, účinky a meze:** Dio je povinné, konstrukce nic neposílá. Interceptory a timeouty jsou odpovědností předané instance.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-fa5da91a650d2bab"></a>
### `PenConfigsApiClient.list`

**ID:** `SYMBOL-fa5da91a650d2bab` · **Umístění:** `mobile/lib/data/remote/pen_configs_api_client.dart:17`

```dart
Future<List<Map<String, dynamic>>> list()
```

Načte serverový seznam aktivních konfigurací.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/pens/configs. Ne-list/null tělo vrátí jako prázdný seznam, ne-map prvky zahodí. Mapy s neřetězcovými klíči mohou při převodu vyhodit. HTTP chyby propouští.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-bbbb22bb20473c6a"></a>
### `PenConfigsApiClient.list.@map:1`

**ID:** `SYMBOL-bbbb22bb20473c6a` · **Umístění:** `mobile/lib/data/remote/pen_configs_api_client.dart:24`

```dart
(e)
```

Zkopíruje každý mapový řádek odpovědi do řetězcově klíčované mapy.

**Vstupy, výsledek, účinky a meze:** Převod Map<String,dynamic>.from nevynucuje povinná pole, pouze typ klíčů. Chybný typ klíče ukončí celý seznam chybou.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-6f2e427f48e8e9e2"></a>
### `PenConfigsApiClient.putAll`

**ID:** `SYMBOL-6f2e427f48e8e9e2` · **Umístění:** `mobile/lib/data/remote/pen_configs_api_client.dart:28`

```dart
Future<List<Map<String, dynamic>>> putAll(
    List<Map<String, dynamic>> pens,
  )
```

Odešle celou aktuálně předanou sadu k upsertu na serveru.

**Vstupy, výsledek, účinky a meze:** PUT stejné cesty s tělem {pens:seznam}. Vstup nevaliduje a chybějící pera sama nesmaže. Zpracování odpovědi jako list; ne-list se považuje za prázdný úspěšný návrat. Chybu sítě nepolyká.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-4cc4089e671279d8"></a>
### `PenConfigsApiClient.putAll.@map:1`

**ID:** `SYMBOL-4cc4089e671279d8` · **Umístění:** `mobile/lib/data/remote/pen_configs_api_client.dart:38`

```dart
(e)
```

Převede vrácené mapové řádky po upsertu.

**Vstupy, výsledek, účinky a meze:** Stejný typový převod jako GET; vynechání ne-map neznamená potvrzení, že server uložil všechny předané konfigurace.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-1664d7284ea81b0a"></a>
### `PenConfigsApiClient.delete`

**ID:** `SYMBOL-1664d7284ea81b0a` · **Umístění:** `mobile/lib/data/remote/pen_configs_api_client.dart:42`

```dart
Future<void> delete(String penId)
```

Vyžádá explicitní serverové smazání konfigurace podle ID.

**Vstupy, výsledek, účinky a meze:** DELETE /api/v1/pens/configs/{URI-encoded penId}. Prázdné ID zde samo neodmítá, HTTP chyby předává volajícímu. Lokální konfiguraci ani dávky nemění.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

