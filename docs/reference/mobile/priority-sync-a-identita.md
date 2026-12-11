# Synchronizace priorit a identity CGM: úplná reference

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/priority-zdroju.md)

Původní výklad a syntetické ověření uvedených modulů pochází z 9. října 2026. Katalog CGM, sestavení jeho kontrol a nový Syai callback jsou doplněné statickým přezkumem z 29. října 2026. Dřívější náhrady prostředí pokrývají původní rozsah; třetí callback zde nově spuštěn nebyl. Nejde o produkční účet ani telefon.

## `mobile/lib/core/services/priorita_zdroju_server_sync.dart` — celý modul

<a id="symbol-b704f4382e19983a"></a>

### `CgmPriorityServerSync`

Identita `SYMBOL-b704f4382e19983a`.

```dart
class CgmPriorityServerSync
```

Zajišťuje místní prioritu CGM a její následné odeslání do profilu bez přepsání čekající volby odpovědí serveru.

**Účinky, chyby a čas:** Stav tvoří dvě běžné předvolby a JSON marker pref+user. Síť je předána callbacky; marker není samostatná transakční fronta a není úplnou ochranou souběhu změny účtu.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-a608b65e1d7d2a69"></a>

### `CgmPriorityServerSync.body`

Identita `SYMBOL-a608b65e1d7d2a69`.

```dart
  static Map<String, dynamic> body(CgmSourcePreference pref)
```

Zabalí CgmSourcePreference.toJson do data_source_preferences.cgm pro částečný PUT profilu.

**Účinky, chyby a čas:** Vytvoří novou mapu; neodesílá požadavek a nepřidává jiná pole profilu. Server má mělké sloučení vnější mapy.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-439e0871dac44482"></a>

### `CgmPriorityServerSync.isPending`

Identita `SYMBOL-439e0871dac44482`.

```dart
  static bool isPending(SharedPreferences prefs)
```

Vrátí, zda lze přečíst marker patřící aktuálně uloženému ID účtu.

**Účinky, chyby a čas:** Nesrovnává marker.pref s místní hodnotou. Chyba getString před vnitřním try se může šířit; null identita markeru a prefs se považuje za shodu.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-e70c6f4101939021"></a>

### `CgmPriorityServerSync.saveAndPush`

Identita `SYMBOL-e70c6f4101939021`.

```dart
  static Future<bool> saveAndPush(
    SharedPreferences prefs,
    CgmSourcePreference next, {
    required Future<void> Function(Map<String, dynamic> body) put,
  })
```

Nejprve uloží marker nové volby, potom místní prioritu, následně vyčká PUT a zpracuje potvrzení.

**Účinky, chyby a čas:** Síťovou výjimku mění na false a marker zachová. Počáteční zápis i zpracování ACK jsou mimo tento catch a mohou hodit. True znamená dokončené PUT, nikoli nutně prázdnou frontu, neboť novější místní volba se znovu označí.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-058b335f4ad171e3"></a>

### `CgmPriorityServerSync.hydrate`

Identita `SYMBOL-058b335f4ad171e3`.

```dart
  static Future<CgmSourcePreference> hydrate(
    SharedPreferences prefs, {
    required Future<Map<String, dynamic>?> Function() getProfile,
    required Future<void> Function(Map<String, dynamic> body) put,
  })
```

Načte místní volbu. Při čekajícím markeru ji pošle a vrátí; jinak odstraní neplatný marker a zkusí převzít profil ze serveru.

**Účinky, chyby a čas:** Před zápisem odpovědi hlídá generaci účtu a novou čekající volbu; po dvoukrokovém save obnoví případnou novou volbu z markeru. Generaci po save už nekontroluje. Počáteční čtení markeru a remove jsou mimo catch; jiná zachycená chyba vrací původní local.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-6fd285d9e61522ba"></a>

### `CgmPriorityServerSync.flushPending`

Identita `SYMBOL-6fd285d9e61522ba`.

```dart
  static Future<bool> flushPending(
    SharedPreferences prefs, {
    required Future<void> Function(Map<String, dynamic> body) put,
  })
```

Odešle aktuální místní prioritu, pokud existuje marker stejného účtu; vrací, zda po pokusu již nic nečeká.

**Účinky, chyby a čas:** Bez platného markeru nevolá síť a cizí/poškozený marker odstraní. Celá metoda zachytává výjimky a vrací false. Nepoužívá marker.pref jako odesílanou hodnotu.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-b3b14d156c49198a"></a>

### `CgmPriorityServerSync._zapisPending`

Identita `SYMBOL-b3b14d156c49198a`.

```dart
static Future<void> _zapisPending(
    SharedPreferences prefs,
    CgmSourcePreference pref,
  )
```

Zapíše JSON s předanou prioritou a právě uloženým ID účtu.

**Účinky, chyby a čas:** await na setString; bool výsledku se zahodí. Marker nezaručuje fyzickou perzistenci ani vazbu na identitu, se kterou byl dříve zahájen síťový požadavek.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-833177d991b832a6"></a>

### `CgmPriorityServerSync._poOdeslani`

Identita `SYMBOL-833177d991b832a6`.

```dart
  static Future<void> _poOdeslani(
    SharedPreferences prefs,
    CgmSourcePreference odeslano,
  )
```

Po PUT porovná odeslanou prioritu s právě načtenou místní volbou.

**Účinky, chyby a čas:** Při rovnosti marker odstraní; při rozdílu označí aktuální místní volbu pro další odeslání. Tím opravuje opačné pořadí potvrzení. Nemá vlastní kontrolu generace účtu ani catch.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-4fd08f816a80f720"></a>

### `CgmPriorityServerSync._pendingProUcet`

Identita `SYMBOL-4fd08f816a80f720`.

```dart
  static Map<String, dynamic>? _pendingProUcet(SharedPreferences prefs)
```

Dekóduje JSON mapu markeru a přijme ji jen při shodě user s uloženým ID.

**Účinky, chyby a čas:** Nekontroluje tvar pref; {} při neznámé identitě může být platný marker. Parse chyba a chyba čtení ID uvnitř try vrací null; první getString stojí před try.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-cf9047bdeb9a7581"></a>

### `WearablePriorityServerSync`

Identita `SYMBOL-cf9047bdeb9a7581`.

```dart
class WearablePriorityServerSync
```

Udržuje množinu čekajících serverových klíčů rodin wearable metrik a odesílá jejich aktuální místní hodnoty.

**Účinky, chyby a čas:** Marker nese účet a seřazené keys; hodnoty zůstávají pod health_data_source_*. Změna priorit denních metrik zde neřídí CGM alarmy ani výpočet dávky.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-757a1f6a8470274a"></a>

### `WearablePriorityServerSync.pendingKeys`

Identita `SYMBOL-757a1f6a8470274a`.

```dart
  static Set<String> pendingKeys(SharedPreferences prefs)
```

Načte klíče markeru stejného účtu a vrátí množinu neprázdných řetězců.

**Účinky, chyby a čas:** Neodstraňuje mezery ani neověřuje rodiny; duplicity zaniknou. Neplatný JSON/tvar/účet vrátí prázdno. Úvodní getString může hodit.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-9560189a78552a4c"></a>

### `WearablePriorityServerSync.oznacitCekajici`

Identita `SYMBOL-9560189a78552a4c`.

```dart
  static Future<void> oznacitCekajici(
    SharedPreferences prefs,
    Iterable<String> keys,
  )
```

Sloučí nově předané klíče s dosavadními čekajícími a zapíše marker před změnou místních hodnot.

**Účinky, chyby a čas:** Odvozuje identitu při zápisu. Výjimky předává volajícímu; UI je u tohoto kroku potlačuje, ale následující místní zápis má jiný režim chyb.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-051f4805174adc1b"></a>

### `WearablePriorityServerSync._zapis`

Identita `SYMBOL-051f4805174adc1b`.

```dart
static Future<void> _zapis(SharedPreferences prefs, Set<String> keys)
```

Prázdnou množinu vyřeší odstraněním markeru, neprázdnou uloží jako user a abecedně seřazený seznam keys.

**Účinky, chyby a čas:** Neukládá hodnoty rodin; bool úspěchu preferences se nekontroluje, výjimky se šíří.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-1b70090ce690c086"></a>

### `WearablePriorityServerSync.push`

Identita `SYMBOL-1b70090ce690c086`.

```dart
  static Future<bool> push(
    SharedPreferences prefs,
    Map<String, String> payload, {
    required Future<void> Function(Map<String, dynamic> body) put,
  })
```

Označí klíče payload, odešle mapu data_source_preferences a po potvrzení odstraní čekající klíče, jejichž místní hodnota odpovídá payload.

**Účinky, chyby a čas:** Prázdný payload je true bez sítě. První fáze při chybě vrací false; chyba úklidu markeru se potlačí a výsledek zůstává true. Porovnává všechny čekající klíče: chybějící místní hodnota i neobsažený payload jsou null a mohou tak být odstraněny společně.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-b05b96e702f6b70c"></a>

### `WearablePriorityServerSync.push.@removeWhere:1`

Identita `SYMBOL-b05b96e702f6b70c`.

```dart
(k)
```

Rozhodne o odstranění každého čekajícího klíče porovnáním současného řetězce prefs s odeslanou hodnotou payload[k].

**Účinky, chyby a čas:** Novější odlišná hodnota zůstává čekající. Callback není omezen jen na klíče skutečně zahrnuté v payload.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

<a id="symbol-ec053768f8c22c4c"></a>

### `WearablePriorityServerSync.flushPending`

Identita `SYMBOL-ec053768f8c22c4c`.

```dart
  static Future<Set<String>> flushPending(
    SharedPreferences prefs, {
    required Future<void> Function(Map<String, dynamic> body) put,
  })
```

Sestaví payload z aktuálních nenulových místních hodnot čekajících klíčů, zavolá push a vrátí zbývající množinu.

**Účinky, chyby a čas:** Prázdný/cizí/poškozený marker odstraní; když chybí všechny místní hodnoty, odstraní jej bez sítě. Nemá celkový catch navzdory komentáři; chyby preferences před/po push mohou odejít ven. AppSettingsSyncService.push má vlastní nadřazený catch.

**Návaznosti a ověření:** Volající: CGM sekce, otázka na dashboardu, DataSourcePrioritySection a AppSettingsSyncService.push. [Technický průchod](../../technika/priority-zdroju.md); původní synchronizační metody spuštěny s řízenými callbacks a paměťovým úložištěm.

## `mobile/lib/core/services/cgm_source_liveness.dart` — celý modul

<a id="symbol-8d3e9a65ca96e8a9"></a>

### `CgmSourceDescriptor`

Identita `SYMBOL-8d3e9a65ca96e8a9`.

```dart
class CgmSourceDescriptor
```

Vymezuje identitu senzoru nezávisle na přihlášení: ID pro preference, popisek a štítky zdrojových řádků.

**Účinky, chyby a čas:** Nezjišťuje dostupnost dat. ID musí být společné s backendovým registrem, aby přenos priority zachoval význam.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-12d4624bad949e38"></a>

### `CgmSourceDescriptor.new`

Identita `SYMBOL-12d4624bad949e38`.

```dart
const CgmSourceDescriptor({
    required this.id,
    required this.label,
    required this.sourceValues,
  })
```

Sestaví identitu z id, label a sourceValues.

**Účinky, chyby a čas:** Bez validace, kopie seznamu, čtení úložiště či sítě.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-78b00881c68f29ea"></a>

### `CgmSourceLiveness`

Identita `SYMBOL-78b00881c68f29ea`.

```dart
class CgmSourceLiveness
```

Spojuje descriptor s asynchronní funkcí, která odhaduje připravenost připojení.

**Účinky, chyby a čas:** Není vlastním pollingem ani důkazem, že poslední měření je čerstvé. Chyby mají ošetřit implementace isLive.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-7d7f93d873c3a301"></a>

### `CgmSourceLiveness.new`

Identita `SYMBOL-7d7f93d873c3a301`.

```dart
const CgmSourceLiveness({
    required this.descriptor,
    required this.isLive,
  })
```

Převezme identitu a callback Future\<bool> pro kontrolu připojení.

**Účinky, chyby a čas:** Callback při konstrukci nespouští; nosič sám jeho výjimky nechytá.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-f5aae7b36983e9f4"></a>

### `CgmSourceLiveness.id`

Identita `SYMBOL-f5aae7b36983e9f4`.

```dart
String get id
```

Vrací descriptor.id.

**Účinky, chyby a čas:** Bez účinků; zkontrolováno zdrojově, v novém dokumentačním ověření se tento getter nevyvolává samostatně.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-a0a6faa38813aa50"></a>

### `CgmSourceLiveness.label`

Identita `SYMBOL-a0a6faa38813aa50`.

```dart
String get label
```

Vrací descriptor.label pro seznam připojených/známých zdrojů.

**Účinky, chyby a čas:** Bez vlastní lokalizace a bez účinků.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-492c6f769fb0dff9"></a>

### `CgmSourceRegistry`

Identita `SYMBOL-492c6f769fb0dff9`. Umístění: `mobile/lib/core/services/cgm_source_liveness.dart:90–281`. Změněný rozsah staticky přečten 29. 10. 2026; bez nového spuštění aplikace.

```dart
class CgmSourceRegistry
```

**Účel.** Drží společné mobilní identity CGM pro mapování řádků, nabídku priorit a sestavení kontrol místní živosti.

**Vstupy a předpoklady.** Statický catalog obsahuje Libre, Dexcom, Syai v tomto pořadí. Libre ID=libre_linkup, Dexcom ID=dexcom_share, Syai ID=SyaiKlice.idZdroje=syai. Syai používá label Syai a jediný sourceValue syai_app. Metody mapování přijímají nullable str; liveness přijímá settings a prefs.

**Výstup.** forSourceValue vrací descriptor nebo null podle přesné příslušnosti sourceValues; byId podle přesné identity. allLabels dává všechny tři názvy bez vyvolání isLive; liveSourceLabels jen názvy s true; anyLive pouze neprázdnost tohoto výsledku.

**Postup a pravidla.** catalog propojí tři descriptory. _syai přebírá identitu a popisek z SyaiKlice. forSourceValue/byId nepoužívají trim/lower ani prefixy. _sources vytváří odpovídající tři callbacky. liveSourceLabels je vyčkává postupně, bez short-circuit či dalšího timeoutu. Historické juggluco_bridge zůstává aliasem Libre a je současně v historickeZdrojeBezOdesilani.

**Vedlejší účinky.** Čtení katalogu a mapování nemění stav. Vyvolané callbacky čtou lokální preferences nebo stav přes settings; samotný registr neprovádí síťový polling, DB zápis ani odeslání notifikace. Dashboard zvlášť zrcadlí stav pro pozadí.

**Chyby a meze.** Null/prázdný/neznámý identifikátor mapování dává null. Každý současný callback chytá své chyby a vrací false, vnější loop další catch nemá. Registr sám neblokuje historický juggluco alias při hypoteticky čerstvém selector vstupu a neověřuje integritu uložených timestampů.

**Skuteční volající a návaznosti.** CgmSourcePreference používá byId pro validaci a popisek, CgmSourceSelector.candidates/_seriesBySource mapují řádky a řadí podle catalog. CgmSourcePrioritySection generuje z catalog nabídky. Dashboard volá liveSourceLabels a allLabels. Backend guard má odpovídající syai/syai_app, ale je samostatným registrem.

**Čas a souběh.** Katalog je podpora, nikoli důkaz dat. Libre/Dexcom liveness je místní připojení; Syai navíc stav čerstvosti z prefs. Loop běží sekvenčně a Syai nynější čas získá až ve svém callbacku, takže nejde o jeden atomický snímek tří zdrojů. Staré syntetické kontroly původního dvouzdrojového registru se na třetí zdroj nepřenášejí.

[Společné rozlišení katalogu, rodiny a živosti](../../technika/priority-zdroju.md#katalog-rodina-zivost).

<a id="symbol-e0f08f5ecdbf3859"></a>

### `CgmSourceRegistry._`

Identita `SYMBOL-e0f08f5ecdbf3859`.

```dart
const CgmSourceRegistry._()
```

Zakazuje běžnou instanci statického registru.

**Účinky, chyby a čas:** Bez stavu; pouze zdrojově zkontrolovaný soukromý konstruktor.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-b6e1fbae49bce9aa"></a>

### `CgmSourceRegistry.forSourceValue`

Identita `SYMBOL-b6e1fbae49bce9aa`.

```dart
  static CgmSourceDescriptor? forSourceValue(String? sourceValue)
```

Najde descriptor, jehož sourceValues přesně obsahuje předaný štítek měření.

**Účinky, chyby a čas:** Null, prázdné nebo neznámé vrací null. Bez trim/case převodu. Identita libre_linkup sama není syrovým aliasem řádku.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-cad3271f7d1ce667"></a>

### `CgmSourceRegistry.byId`

Identita `SYMBOL-cad3271f7d1ce667`.

```dart
  static CgmSourceDescriptor? byId(String? id)
```

Najde descriptor podle přesné identity používané v preferencích.

**Účinky, chyby a čas:** Null/prázdno/neznámé dává null; neporovnává seznam sourceValues.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-45f9d60a64cd56df"></a>

### `CgmSourceRegistry._sources`

Identita `SYMBOL-45f9d60a64cd56df`. Umístění: `mobile/lib/core/services/cgm_source_liveness.dart:194–245`. Změněný rozsah staticky přečten 29. 10. 2026; bez nového spuštění aplikace.

```dart
static List<CgmSourceLiveness> _sources({
    required UserSettingsService settings,
    required SharedPreferences prefs,
  })
```

**Účel.** Sestaví lokální kontroly pro tři podporované CGM zdroje, bez jejich okamžitého spuštění.

**Vstupy a předpoklady.** Povinné UserSettingsService settings a SharedPreferences prefs. Pořadí odpovídá současnému katalogu Libre, Dexcom, Syai. Callbacky zachytí tyto závislosti pro pozdější vyvolání.

**Výstup.** Nový List\<CgmSourceLiveness> se třemi descriptory a třemi async isLive callbacky. Není to seznam právě fungujících zdrojů.

**Postup a pravidla.** Libre callback čte neprázdný token, neprázdný patient a false llu_patient_missing. Dexcom callback awaituje settings.isDexcomConnected(). Syai callback vrací SyaiNastaveni.jeZivy(prefs,DateTime.now()). Každý má vlastní catch false. Pouhá konstrukce seznamu nečte credentials ani nevyhodnocuje časy.

**Vedlejší účinky.** Konstrukce vytváří objekty a closures v paměti. Při pozdějším vyvolání čtou stav; neprobíhá server request, zápis prefs ani notifikace.

**Chyby a meze.** Jednotlivé callbacky převádějí zachycenou chybu na false. Libre kontrola neověřuje platnost tokenu a mezery jsou neprázdný text; Dexcom bool je uložený místní flag. Syai čerstvost má jen horní mez stáří a budoucí kladný timestamp může projít. Samotný seznam nepředstavuje timeout nebo záruku doručení dat.

**Skuteční volající a návaznosti.** liveSourceLabels postupně volá isLive; anyLive na ně navazuje. allLabels využije seznam pouze pro popisky, aniž by spustil callbacky. Syai je třetí callback @isLive:3, první dva zachovávají předchozí chování.

**Čas a souběh.** Čas Syai se zachytí až při jeho vyvolání. Vnější sekvenční await může prodloužit celkové čtení; callbacky nejsou společný atomický snapshot. Liveness se liší od freshness filtrů selectoru a od Model A label path mezer.

[Společné rozlišení katalogu, rodiny a živosti](../../technika/priority-zdroju.md#katalog-rodina-zivost).

<a id="symbol-26a1b044611c2c38"></a>

### `CgmSourceRegistry._sources.@isLive:1`

Identita `SYMBOL-26a1b044611c2c38`.

```dart
()
```

Považuje Libre za připojené, pokud token i patient nejsou prázdné a příznak zmizelého člověka je false.

**Účinky, chyby a čas:** Chyba preferences vrací false. Nekontroluje platnost tokenu, server ani timestamp měření; mezery jsou neprázdný řetězec.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-b8de4ad368cd5c2a"></a>

### `CgmSourceRegistry._sources.@isLive:2`

Identita `SYMBOL-b8de4ad368cd5c2a`.

```dart
()
```

Převezme bool z UserSettingsService.isDexcomConnected.

**Účinky, chyby a čas:** Při výjimce vrátí false. Význam skutečného trezoru zůstává odpovědností této závislosti; test používá řízený stav.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-f33f00bb370e5118"></a>

### `CgmSourceRegistry._sources.@isLive:3`

Identita `SYMBOL-f33f00bb370e5118`. Umístění: `mobile/lib/core/services/cgm_source_liveness.dart:236–242`. Změněný rozsah staticky přečten 29. 10. 2026; bez nového spuštění aplikace.

```dart
() async
```

**Účel.** Zapojí stav místního příjmu Syai do pozitivní detekce CGM zdrojů.

**Vstupy a předpoklady.** Closure zachytí prefs předané do _sources; při vyvolání získá DateTime.now(). Nemá vlastní argumenty ani sensor source string.

**Výstup.** Async Future\<bool>: true pouze pokud SyaiNastaveni.jeZivy v daný čas vyhodnotí stav jako pripojeno; zachycená chyba dává false.

**Postup a pravidla.** V try zavolá SyaiNastaveni.jeZivy(prefs,DateTime.now()). Ten vyhodnotí zapnutí a uložený kladný timestamp poslední hodnoty přes stav/vyhodnotStavSyai. Připojeno vyžaduje zapnuto a ted-minus-timestamp <= mlciPo15min. Vypnuto, čekání na první hodnotu, nicNeprislo nebo mlci dávají false.

**Vedlejší účinky.** Čte lokální prefs a čas. Nezapíná Syai, nečte frontu měření, nekontroluje podpis broadcastu a neodesílá serverový request ani upozornění.

**Chyby a meze.** Vlastní catch false doplňuje catch uvnitř jeZivy. Z podmínky stari <=15min neplyne dolní mez: i daleko budoucí kladné razítko může projít; komentář o posunu do 15min tuto mez nevynucuje. Stav pripojeno zde není potvrzení nové skutečné hodnoty, serverového přijetí ani biologické platnosti.

**Skuteční volající a návaznosti.** Třetí CgmSourceLiveness v CgmSourceRegistry._sources. liveSourceLabels jej vyvolá po Libre a Dexcom; allLabels jej při získání názvů nevyvolává. Dashboard následně samostatně rozhoduje text a zrcátko pro background.

**Čas a souběh.** Limit přesně 15min včetně je programová heuristika. now není sdílený s ostatními callbacky; používá čas telefonu při tomto volání. Tato podmínka se nesmí zaměnit s R-1 desetiminutovou hysterezí upozornění, selector čerstvostí nebo Model A desetiminutovou mezerou label cesty.

[Společné rozlišení katalogu, rodiny a živosti](../../technika/priority-zdroju.md#katalog-rodina-zivost).

<a id="symbol-fb17fdffd36e8c8e"></a>

### `CgmSourceRegistry.liveSourceLabels`

Identita `SYMBOL-fb17fdffd36e8c8e`.

```dart
  static Future<List<String>> liveSourceLabels({
    required UserSettingsService settings,
    required SharedPreferences prefs,
  })
```

Postupně vyčká kontroly všech položek a vrátí popisky těch s true.

**Účinky, chyby a čas:** Kontroly neběží souběžně. Neobsahuje další catch/timeout; built-in callbacky chytají vlastní chyby. Prázdný výsledek znamená neprokázané připojení v těchto predikátech.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-5b0b1558bb6f43a9"></a>

### `CgmSourceRegistry.anyLive`

Identita `SYMBOL-5b0b1558bb6f43a9`.

```dart
  static Future<bool> anyLive({
    required UserSettingsService settings,
    required SharedPreferences prefs,
  })
```

Převede výsledek liveSourceLabels na neprázdnost.

**Účinky, chyby a čas:** Vyčká všechny zdroje, nezastaví se při prvním true. Neprokazuje probíhající přenos.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-ab77c18f7d9e464e"></a>

### `CgmSourceRegistry.allLabels`

Identita `SYMBOL-ab77c18f7d9e464e`.

```dart
  static List<String> allLabels({
    required UserSettingsService settings,
    required SharedPreferences prefs,
  })
```

Vrací pevný seznam všech popisků vytvořených zdrojů bez vyvolání isLive.

**Účinky, chyby a čas:** Vstupy settings/prefs jsou předány konstrukci, ale stav připojení zde výběr nefiltruje. Výsledný seznam má neměnnou délku.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.

<a id="symbol-5c2854bb9eac7b0f"></a>

### `CgmSourceRegistry.allLabels.@map:1`

Identita `SYMBOL-5c2854bb9eac7b0f`.

```dart
(s)
```

Převede nosič kontroly zdroje na jeho label.

**Účinky, chyby a čas:** Callback bez úložiště a sítě; používá se pouze při tvorbě úplného seznamu názvů.

**Návaznosti a ověření:** Kontext: [výběr a připojení CGM](../../technika/priority-zdroju.md), volající selector a upozornění o chybějícím připojení. Celý zdroj přečten, základní predikáty prověřeny s náhradou úložiště a Dexcom statusu.
