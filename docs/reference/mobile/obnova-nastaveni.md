# Obnova nastavení a její stav v telefonu

[Reference mobilu](../README.md) · [Souvislosti obnovy](../../technika/obnova-nastaveni.md) · [Postup uživatele](../../uzivatel/obnova-nastaveni.md) · [API](../../api/app-settings.md)

Každá níže uvedená položka byla vyložena po přečtení celého souboru. Pozice řádků se vztahují k dokumentovanému snímku; stabilní identitu nese SYMBOL. Přímá volání z inventury jsou vyhledávací pomůcka, nikoli důkaz vyřešeného dynamického volání.

Mobilní služba má 93 izolovaných kontrol původního Dartu s výslovnými náhradami Dio, preferencí a trezoru. Banner a serverové soubory jsou při tvorbě dokumentace ověřené čtením, bez spuštění Flutteru, HTTP a databáze.

## Modul `mobile/lib/core/services/app_settings_sync_service.dart`

<a id="symbol-9b036112cc1750a3"></a>
### `AppSettingsRestoreState`

**ID:** `SYMBOL-9b036112cc1750a3` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:14`

```dart
enum AppSettingsRestoreState
```

Rozlišuje poslední doložený úspěch obnovy, pokus bez platného úspěchu a dosud nezkoušenou obnovu.

Enum ok/problem/unknown je výsledek interpretace markerů readStatus, nikoli živá dostupnost sítě; starý ok může přetrvat přes pozdější chybu.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-8d91f21f23f0ea97"></a>
### `AppSettingsRestoreStatus`

**ID:** `SYMBOL-8d91f21f23f0ea97` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:53`

```dart
class AppSettingsRestoreStatus
```

Přenáší souhrn obnovy do banneru, ochrany push a periodického retry.

Obsahuje časy pokusu/úspěchu, technický kód, počet selhání, prázdnou zálohu, zástupné klíče, přepnutí účtu a neobnovené položky trezoru. Seznamy nejsou v konstruktoru kopírovány ani zamykány.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-ea31c2f0b0656523"></a>
### `AppSettingsRestoreStatus.new`

**ID:** `SYMBOL-ea31c2f0b0656523` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:56`

```dart
const AppSettingsRestoreStatus({
    required this.state,
    this.lastOkAt,
    this.lastAttemptAt,
    this.lastErrorCode,
    this.failures = 0,
    this.serverEmpty = false,
    this.seededKeys = const <String>[],
    this.poPrepnutiUctu = false,
    this.trezorNeobnoven = const <String>[],
  })
```

Vytvoří stav s povinným enum state a volitelnými markery.

Výchozí časy a chyba jsou null, počítadlo 0, příznaky false a seznamy prázdné; nekontroluje vzájemnou konzistenci předaných hodnot.

**Návaznost:** Součást soukromé operace AppSettingsRestoreStatus. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-3a69eda6bf49a9e7"></a>
### `AppSettingsRestoreStatus.isKnownGood`

**ID:** `SYMBOL-3a69eda6bf49a9e7` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:99`

```dart
bool get isKnownGood
```

Vrátí true právě pro state=ok.

Neověřuje stáří úspěchu ani prázdnost trezorNeobnoven. Banner musí zbývající problém trezoru zkontrolovat zvlášť.

**Návaznost:** Součást soukromé operace AppSettingsRestoreStatus. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-6b85499e84daf3c1"></a>
### `AppSettingsRestoreStatus.thresholdsMayBeDefaults`

**ID:** `SYMBOL-6b85499e84daf3c1` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:101`

```dart
bool get thresholdsMayBeDefaults
```

Určuje, zda odložit nahrazení serverové zálohy a zvýraznit možné výchozí prahy.

True pouze při state!=ok a současně neprázdných seededKeys nebo poPrepnutiUctu. Samotný unknown bez obou značek push neblokuje.

**Návaznost:** Součást soukromé operace AppSettingsRestoreStatus. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-ebc7a07c6fef831d"></a>
### `AppSettingsSyncService`

**ID:** `SYMBOL-ebc7a07c6fef831d` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:123`

```dart
class AppSettingsSyncService
```

Vlastní zálohování vybraných místních nastavení a obnovu jejich omezené podmnožiny.

Dio obdrží z DI; vlastní paměťový čas posledního úspěšného push, dvousekundový timer a single-flight pull podle generace účtu. Zdravotní záznamy ani přihlašovací údaje tímto blobem nepřenáší; rozhraní a rozsah tabulky viz technická kapitola.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-c3c745713365864b"></a>
### `AppSettingsSyncService.new`

**ID:** `SYMBOL-c3c745713365864b` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:124`

```dart
AppSettingsSyncService({
    required Dio dio,
    required UserSettingsService settings,
  })  : _dio = dio,
        _settings = settings
```

Uloží předaný autentizovaný Dio a službu místních nastavení.

Konstruktor nevolá server, nevytváří timer a nic neobnovuje. Síť spouštějí push/pull a jejich volající.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-a5e8c3e36d9ee91e"></a>
### `AppSettingsSyncService.readStatus`

**ID:** `SYMBOL-a5e8c3e36d9ee91e` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:218`

```dart
static AppSettingsRestoreStatus readStatus(SharedPreferences prefs)
```

Přečte markery ze zadaného SharedPreferences bez reload a sestaví AppSettingsRestoreStatus.

Úspěch platí při shodě účtu nebo chybějícím jednom z ID; jinak se jeho čas ignoruje. Platný ok má přednost před novější chybou; bez něj pokus znamená problem, bez pokusu unknown. Časy jsou epoch ms a neplatný rozsah DateTime může vyhodit; raw chybu neformátuje.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-3ce163a2fa24fd5b"></a>
### `AppSettingsSyncService._trezorNeobnovenKlice`

**ID:** `SYMBOL-3ce163a2fa24fd5b` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:250`

```dart
static List<String> _trezorNeobnovenKlice(SharedPreferences prefs)
```

Z JSON markeru vrátí abecedně seřazené textové klíče neobnovených položek.

Chybějící/prázdný/neplatný JSON či jiný kořen vrátí prázdný seznam. Nekontroluje hodnoty ani whitelist klíčů, čtení prefs je před try. Volá readStatus.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-22b3985b2503c268"></a>
### `AppSettingsSyncService.markSeededDefault`

**ID:** `SYMBOL-22b3985b2503c268` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:265`

```dart
static Future<void> markSeededDefault(
    SharedPreferences prefs,
    String key,
  )
```

Přidá prefKey do seznamu hodnot zapsaných aplikací jako výchozí zástupka.

Existující výskyt nepřidává znovu; neukládá vlastní hodnotu klíče. Await zápisu může vyhodit a není atomický s jiným souběžným přidáním. Volá průvodce pro nezobrazené prahy.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-8109631b54f6e109"></a>
### `AppSettingsSyncService.isSeededDefault`

**ID:** `SYMBOL-8109631b54f6e109` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:276`

```dart
static bool isSeededDefault(SharedPreferences prefs, String key)
```

Zjistí přesnou přítomnost prefKey v seznamu zástupek.

Chybějící seznam znamená false; klíče nenormalizuje. Pomocník missing tak dovolí nahradit i existující automatický default.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-387dea89280ccc52"></a>
### `AppSettingsSyncService.markUserSet`

**ID:** `SYMBOL-387dea89280ccc52` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:279`

```dart
static Future<void> markUserSet(SharedPreferences prefs, String key)
```

Označí vědomou místní volbu časem nyní a případně odstraní její klíč ze zástupek.

Zapisuje čas i u klíče, který v seznamu nikdy nebyl; číslo nebo přepínač ukládá volající. Jednominutové ochranné okno používá jen pullIfNeverRestored, přímý pull ne. Chyby zápisu nejsou zde zachyceny.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-534e7ba02d168669"></a>
### `AppSettingsSyncService.markUserSet.@where:1`

**ID:** `SYMBOL-534e7ba02d168669` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:290`

```dart
(k)
```

Ponechá všechny značky kromě právě vědomě nastaveného klíče.

Přesné porovnání řetězce odstraní i případné duplicitní výskyty; mění seznam markerů, ne samotná nastavení.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.markUserSet. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-63e543c3f7807187"></a>
### `AppSettingsSyncService.clearSeededDefaults`

**ID:** `SYMBOL-63e543c3f7807187` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:294`

```dart
static Future<void> clearSeededDefaults(SharedPreferences prefs)
```

Odstraní celý seznam zástupek po přijaté obnově nebo po platně prázdné záloze.

Když klíč seznamu chybí, neprovádí remove. Volá _markOk; samo nesděluje, zda každé pole serveru mělo platný typ.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-cffbcb11e2a8d382"></a>
### `AppSettingsSyncService.push`

**ID:** `SYMBOL-cffbcb11e2a8d382` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:302`

```dart
Future<void> push({bool force = false})
```

Zálohuje aktuální sestavenou mapu celým PUT /api/v1/app-settings.

Bez force nejprve pětiminutový throttle; potom retry prahu po jídle a priorit do profilu, potom ochrana zástupek/přepnutí účtu a build mapy. Úspěch nastaví paměťový čas, každá zachycená výjimka se jen loguje. Force obchází čas, nikoli ochranu obnovy. Není single-flight ani kontrola generace napříč await.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-7f2dc96283f3f0bf"></a>
### `AppSettingsSyncService.push.@flushPendingPostMealThreshold:1`

**ID:** `SYMBOL-7f2dc96283f3f0bf` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:332`

```dart
(fields)
```

Předá čekající vědomě nastavený práh po jídle na PUT /api/v1/profile.

Callback vrací Dio future a neposílá blob app-settings. Při dokumentačním ověření je profilový flush výslovně náhradou; detail má profilová reference.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.push. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-a6d4dee645eeeb1e"></a>
### `AppSettingsSyncService.push.putProfil`

**ID:** `SYMBOL-a6d4dee645eeeb1e` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:340`

```dart
Future<void> putProfil(Map<String, dynamic> body)
```

Poskytne prioritním synchronizátorům společný asynchronní PUT profilu.

Obdrží mapu fields/body, počká na Dio a návratová data zahodí. Výjimku řeší nadřazený synchronizátor nebo vnější push.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.push. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-cea9d0cc8688aa26"></a>
### `AppSettingsSyncService.pushDebounced`

**ID:** `SYMBOL-cea9d0cc8688aa26` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:363`

```dart
void pushDebounced()
```

Odloží vynucený push o dvě sekundy od poslední změny.

Zruší předchozí timer a vytvoří nový; neřeší již běžící PUT. Volá SettingsCubit.onChange. dispose ruší pouze čekající timer.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-618731a7eb825df7"></a>
### `AppSettingsSyncService.pushDebounced.@Timer:1`

**ID:** `SYMBOL-618731a7eb825df7` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:367`

```dart
()
```

Po doběhnutí timeru spustí nečekaný push(force:true).

Vyvolá službu s obvyklým catch a ochrannou podmínkou. Není periodický timer.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.pushDebounced. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-0dd8c663025efac7"></a>
### `AppSettingsSyncService.pull`

**ID:** `SYMBOL-0dd8c663025efac7` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:372`

```dart
Future<int> pull({bool onlyMissing = true})
```

Stáhne zálohu a obnoví 14 notif polí a 3 textové položky trezoru.

onlyMissing=true zachová vědomé místní hodnoty, nahradí chybějící/zástupné. Stejná generace sdílí jeden běh, nový účet smí začít další. 404/prázdný objekt jsou platně prázdná záloha. Chyba nebo změněný účet vrátí 0, i po již provedeném dílčím zápisu; úspěch vrací počet přijatých zápisů, nikoli úplnost zálohy. Úplný postup a výjimky třetího neúspěchu viz technická kapitola.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-6f43e5ab2dfd8e99"></a>
### `AppSettingsSyncService.pull.hlidejUcet`

**ID:** `SYMBOL-6f43e5ab2dfd8e99` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:401`

```dart
void hlidejUcet()
```

Porovná zachycenou generaci s aktuální a při rozdílu vyhodí interní signál.

Volá se po GET/reload a před vybranými zápisy. Nezruší fyzický HTTP požadavek ani již zahájený await zápisu; nejde o transakční izolaci.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.pull. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-60cabead1202bd1c"></a>
### `AppSettingsSyncService.pull.missing`

**ID:** `SYMBOL-60cabead1202bd1c` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:460`

```dart
bool missing(String prefKey)
```

Za chybějící považuje neexistující místní klíč nebo jeho přítomnost mezi zástupkami.

Používají číselné/boolean helpery; secure řetězce mají jinou kontrolu null/prázdno přes raw getter.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.pull. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-5287c5e67e7ee9a6"></a>
### `AppSettingsSyncService.pull.setD`

**ID:** `SYMBOL-5287c5e67e7ee9a6` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:464`

```dart
Future<void> setD(String prefKey, Object? v)
```

Pro číselný vstup zapíše double, pokud politika onlyMissing dovolí.

Nečíselný vstup včetně číselného řetězce přeskočí; neověřuje konečnost ani rozsah. Po await zvýší applied i při false výsledku setDouble. Prahy jsou mmol/l nebo u rapid mmol/l/min podle konkrétního klíče.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.pull. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-50b9ec0598308b74"></a>
### `AppSettingsSyncService.pull.setB`

**ID:** `SYMBOL-50b9ec0598308b74` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:471`

```dart
Future<void> setB(String prefKey, Object? v)
```

Pro skutečný bool zapíše přepínač při splněné politice chybějící hodnoty.

Text true/false ani číslo nepřevádí. Generaci hlídá před await, návratový bool úložiště ignoruje; applied zvýší po dokončení.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.pull. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-3514869bbb905c07"></a>
### `AppSettingsSyncService.pull.setI`

**ID:** `SYMBOL-3514869bbb905c07` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:478`

```dart
Future<void> setI(String prefKey, Object? v)
```

Pro num zapíše celé minuty ztráty signálu přes toInt.

Desetinnou část odřízne směrem k nule, záporný výsledek neodmítá. Neplatné typy přeskočí; neúspěšný bool zápisu nepoužije. Výjimka převodu nebo úložiště jde do vnějšího catch pull.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.pull. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-d08fe6a99629c708"></a>
### `AppSettingsSyncService.pull.restoreString`

**ID:** `SYMBOL-d08fe6a99629c708` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:529`

```dart
Future<bool> restoreString(
        Future<String?> Function() getRaw,
        Future<void> Function(String) set,
        Object? v,
      )
```

Obnoví jeden neprázdný text přes raw getter a setter bezpečného úložiště.

Neřetězec/prázdný serverový text či existující neprázdná místní hodnota při onlyMissing znamená hotovo bez zápisu. Chybu setteru nebo prázdný následný raw vrací false; jiný neprázdný raw považuje za úspěch, rovnost s požadovaným textem netestuje. Getter může vyhodit do vnějšího catch.

**Návaznost:** Součást soukromé operace AppSettingsSyncService.pull. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-ac8e2ac003f587b8"></a>
### `AppSettingsSyncService.pullIfNeverRestored`

**ID:** `SYMBOL-ac8e2ac003f587b8` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:641`

```dart
Future<int> pullIfNeverRestored({DateTime? now})
```

Při běžné synchronizaci opakuje obnovu do prvního platného markeru ok.

Z keše nejdřív rychlá cesta; pak reload a kontrola znovu. Čeká při 0<od-pokusu<15min, ale přesná rovnost času pokusu ani budoucí pokus neblokují. Vědomá změna blokuje při 0≤od-změny<1min. Vstup now usnadňuje mezní testy; samotný pull značkuje reálný čas. Chyby chytá a vrací 0.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-27fbbd8952ab1664"></a>
### `AppSettingsSyncService._markOk`

**ID:** `SYMBOL-27fbbd8952ab1664` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:681`

```dart
Future<void> _markOk(
    SharedPreferences prefs, {
    required bool serverEmpty,
    required int generace,
    required int? ucet,
  })
```

Zapíše účet a čas přijaté obnovy, vyčistí chyby/zástupky a uvolní obnovu po přepnutí účtu.

Kontrola generace je před celou sekvencí a znovu až u accountSwitchedAt; jednotlivé await uvnitř nejsou transakce. Výjimku uvnitř pouze loguje, takže caller může vrátit applied i při neúplné sadě markerů. Současně smaže marker neobnoveného trezoru, třetí neúspěch ho následně založí znovu.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-80d7bec24bcfa66c"></a>
### `AppSettingsSyncService._markFailure`

**ID:** `SYMBOL-80d7bec24bcfa66c` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:720`

```dart
Future<void> _markFailure(Object error)
```

Uloží bezpečný technický kód chyby a zvýší počet selhání.

Neodstraňuje starý marker ok ani sama nekontroluje generaci účtu. Chyby persistence zachytí; počet nemusí být přesný při souběhu. Volá pull po své kontrole generace.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-c7ea5e21323de610"></a>
### `AppSettingsSyncService.errorCode`

**ID:** `SYMBOL-c7ea5e21323de610` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:730`

```dart
static String errorCode(Object error)
```

Převede výjimku na krátký kód pro uživatelský stav.

HTTP status má přednost před typem Dio chyby; timeout/network/cancel/tls mají pevné kódy, ostatní unknown_error. Interní neúplná obnova dává restore_incomplete. Text výjimky se do kódu nevkládá.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-b05223e1cd0120e6"></a>
### `AppSettingsSyncService.dispose`

**ID:** `SYMBOL-b05223e1cd0120e6` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:758`

```dart
void dispose()
```

Zruší čekající debounce timer.

Nezastaví již probíhající pull/PUT, nenuluje markery ani paměťový throttle a nevytváří nový stav účtu.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-5cc1957976961630"></a>
### `AppSettingsSyncService._buildSettingsMap`

**ID:** `SYMBOL-5cc1957976961630` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:762`

```dart
Future<Map<String, dynamic>> _buildSettingsMap()
```

Sestaví širší mapu preferencí, stavů a souhrnu per pro nahrazení serverové zálohy.

Zdroje: UserSettingsService a kanonické notif prefs, monitoring podle bgcgm_enabled. Pro chybějící 3secure klíče případně zachová dříve neobnovenou serverovou hodnotu. Ostatní nepřítomné hodnoty používají gettery/defaulty; jen souhrn per má nepovinný catch. Klíč `alarm_snooze_minutes` má od commitu `5bc4eda02` (APK 1.48.0+64) pevnou hodnotu 15 z konstanty `kAlarmSnoozeMinutesServer`: místní nastavení odkladu už neexistuje, klíč zůstává kvůli historii parametrů na serveru a starším APK; dříve se četl z místního nastavení s výchozí hodnotou 15. Přesný seznam a neobnovované položky viz technická tabulka. Příznak monitoringu nedokládá živost služby.

**Návaznost:** Součást soukromé operace AppSettingsSyncService. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-099a86d8ee1980a6"></a>
### `AppSettingsSyncService._buildSettingsMap.@map:1`

**ID:** `SYMBOL-099a86d8ee1980a6` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:898`

```dart
(p)
```

Z každého pera vybere ID, jméno, typ/subtyp inzulinu a přepínače sledování náplně/jehly.

Vrací nový objekt pro pole pens; neobsahuje stav zbývající náplně, dávky, přístupové tokeny ani celé zařízení. Podrobné obnovování per řeší jiná služba. Jméno pera je uživatelský text, zálohu nelze označovat za anonymní.

**Návaznost:** Součást soukromé operace AppSettingsSyncService._buildSettingsMap. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-1653359f1742cf4c"></a>
### `_UcetSeZmenil`

**ID:** `SYMBOL-1653359f1742cf4c` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:915`

```dart
class _UcetSeZmenil
```

Interní výjimka označuje výsledek patřící již opuštěné generaci účtu.

Vnější pull ji převede na 0 bez nového markeru chyby; samotná existence výjimky nevrací již provedené zápisy.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-4638a23b602b925e"></a>
### `_UcetSeZmenil.new`

**ID:** `SYMBOL-4638a23b602b925e` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:918`

```dart
const _UcetSeZmenil()
```

Vytvoří bezstavový konstantní signál změny účtu.

Nemá vstupy, text zdravotních dat ani samostatné vedlejší účinky.

**Návaznost:** Součást soukromé operace _UcetSeZmenil. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-734d6c79bb732745"></a>
### `_ObnovaNeuplna`

**ID:** `SYMBOL-734d6c79bb732745` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:921`

```dart
class _ObnovaNeuplna
```

Bezstavový nosič typu chyby při neúspěšném zápisu položky trezoru.

Nepoužívá se k vyhození v běžné větvi; _markFailure z něj vytvoří restore_incomplete pro první dva nedokončené pokusy.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.

<a id="symbol-4b8ffa360e856a6a"></a>
### `_ObnovaNeuplna.new`

**ID:** `SYMBOL-4b8ffa360e856a6a` · **Umístění:** `mobile/lib/core/services/app_settings_sync_service.dart:925`

```dart
const _ObnovaNeuplna()
```

Vytvoří konstantní značku neúplné obnovy.

Bez vstupů, sama nezapisuje a neopakuje stažení.

**Návaznost:** Součást soukromé operace _ObnovaNeuplna. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Původní služba vykonána v syntetickém nosiči; jednotlivé scénáře a limity v technické kapitole.


## Modul `mobile/lib/presentation/widgets/settings_restore_status_banner.dart`

<a id="symbol-706aa5a6d20599b0"></a>
### `SettingsRestoreStatusBanner`

**ID:** `SYMBOL-706aa5a6d20599b0` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:10`

```dart
class SettingsRestoreStatusBanner
```

Zobrazuje neblokující řádek stavu obnovy a ruční opakování.

Službu získává přes GetIt a markery přes SharedPreferences; nezakazuje uživateli používat jiné části aplikace.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-1e262165183baeb1"></a>
### `SettingsRestoreStatusBanner.new`

**ID:** `SYMBOL-1e262165183baeb1` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:31`

```dart
const SettingsRestoreStatusBanner({super.key, this.dense = false})
```

Vytvoří banner s volitelným key a dense=false.

Dense mění pouze odsazení, nikoli pravidla zálohy nebo obnovy.

**Návaznost:** Součást soukromé operace SettingsRestoreStatusBanner. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-c0efbdd4837bedbc"></a>
### `SettingsRestoreStatusBanner.createState`

**ID:** `SYMBOL-c0efbdd4837bedbc` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:36`

```dart
State<SettingsRestoreStatusBanner> createState()
```

Vytvoří stav načteného statusu a právě běžícího ručního retry.

Bez síťové operace v této konstrukci; první načtení spouští initState.

**Návaznost:** Součást soukromé operace SettingsRestoreStatusBanner. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-356784dfe8f655d3"></a>
### `_SettingsRestoreStatusBannerState`

**ID:** `SYMBOL-356784dfe8f655d3` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:41`

```dart
class _SettingsRestoreStatusBannerState
```

Vlastní nullable _status a bool _retrying.

První status nezná a proto řádek nekreslí; po načtení nemá periodický odběr změn markerů.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-c2b55fdd6b3a9d79"></a>
### `_SettingsRestoreStatusBannerState.initState`

**ID:** `SYMBOL-c2b55fdd6b3a9d79` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:46`

```dart
void initState()
```

Po běžné inicializaci spustí _load bez čekání.

Neregistruje periodický timer ani listenery; další čtení provede ruční retry nebo vytvoření nového stavu widgetu.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-fa80ad10d96d1973"></a>
### `_SettingsRestoreStatusBannerState._load`

**ID:** `SYMBOL-fa80ad10d96d1973` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:52`

```dart
Future<void> _load()
```

Reloadne prefs, odvodí readStatus a při mounted vloží výsledek do stavu.

Chyba se jen loguje; při prvním selhání status zůstane null a banner skrytý, při dalším zůstane starý stav. Celá větev má catch.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-eec5113c49fd89d8"></a>
### `_SettingsRestoreStatusBannerState._load.@setState:1`

**ID:** `SYMBOL-eec5113c49fd89d8` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:57`

```dart
()
```

Přiřadí právě přečtený status po ověření mounted.

Změní pouze UI cache, nikoli marker obnovy.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState._load. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-c5f74a976d3122ed"></a>
### `_SettingsRestoreStatusBannerState._retry`

**ID:** `SYMBOL-c5f74a976d3122ed` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:63`

```dart
Future<void> _retry()
```

Zablokuje opakované klepnutí, přímo zavolá pull dostupné služby a znovu načte status.

Přímý pull obchází 15min/1min brány periodického retry, zachovává onlyMissing=true. Nezaregistrovaná služba pouze přeskočí síť; chyba je zachycena. Nakonec při mounted zruší _retrying a volá _load i po unmount.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-5736174a143b51b3"></a>
### `_SettingsRestoreStatusBannerState._retry.@setState:1`

**ID:** `SYMBOL-5736174a143b51b3` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:65`

```dart
()
```

Před ručním pokusem nastaví _retrying=true.

Změní popisek na Zkouším… a vypne tlačítko, první if brání druhému pokusu.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState._retry. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-5ad7d0d1e9373750"></a>
### `_SettingsRestoreStatusBannerState._retry.@setState:2`

**ID:** `SYMBOL-5ad7d0d1e9373750` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:74`

```dart
()
```

Po pokusu při mounted znovu dovolí tlačítko.

Nedokládá úspěch; následující _load teprve přepočítá zobrazovaný stav.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState._retry. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-c2fe060e8fb9a7a4"></a>
### `_SettingsRestoreStatusBannerState.build`

**ID:** `SYMBOL-c2fe060e8fb9a7a4` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:78`

```dart
Widget build(BuildContext context)
```

Vybere skrytý, oranžový nebo červený řádek podle lokálně načteného stavu.

Null a ok bez neobnoveného trezoru skryje. Ok s trezorem ukáže oranžové konkrétní položky; jiný stav červeně při riziku defaultů, jinak oranžově. Přidá technický kód a počet jen při chybě a počtu>1. Samotné skrytí není průkaz kompletní obnovy.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-e3fa4e2e1e6dff2b"></a>
### `_SettingsRestoreStatusBannerState._radek`

**ID:** `SYMBOL-e3fa4e2e1e6dff2b` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:131`

```dart
Widget _radek(AppLocalizations l10n, String text, Color color)
```

Vykreslí ikonu cloud_off, text a tlačítko Zkusit teď/Zkouším….

Dense ovlivní padding. Retry při práci nemá aktivní onPressed; barva řádku se přebírá z rozhodnutí build. Žádný systémový alarm.

**Návaznost:** Součást soukromé operace _SettingsRestoreStatusBannerState. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-0eba2b514f99154c"></a>
### `textNeobnovenychKlicu`

**ID:** `SYMBOL-0eba2b514f99154c` · **Umístění:** `mobile/lib/presentation/widgets/settings_restore_status_banner.dart:163`

```dart
String textNeobnovenychKlicu(AppLocalizations l10n, List<String> klice)
```

Převede tři známé klíče trezoru na lokalizované názvy a spojí je čárkami a posledním a.

Prázdný seznam vrátí prázdný text, neznámý klíč ponechá jako text. Nemění pořadí ani neodstraňuje duplicity vstupu.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.


