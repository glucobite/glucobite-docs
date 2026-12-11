# Platformní připravenost: připojení, oprávnění a čekání

[Souvislosti a pravidla](../../technika/platformni-pripravenost-a-polling.md) · [Reference](../README.md) · [Oura připojení](../../technika/oura-pripojeni-v-mobilu.md)

Tyto tři malé moduly zajišťují orientační síťový stav, Android permission wrapper a opakované potvrzování stavu pomocí callerem dodaného probe. Každý výsledek znamená něco jiného: transportní bool není dostupnost serveru, permission není zapnutý adaptér a skončení čekání samo nevypovídá o dokončení vzdálené operace.

Výklad 16 jednotek odpovídá zdrojům přečteným 5. listopadu 2026. Příklady jsou **NOT_EXECUTED**: nebyl vyvolán plugin, permission dialog, síťový požadavek, zařízení, aplikace nebo test. Dříve přijaté Oura pořadí čekání a celé Sync/Dashboard/BLE algoritmy zůstávají pouze souvislostí.

## Vlastní pole

| Pole | Typ | Vznik a změny |
| --- | --- | --- |
| `_connectivity` | `Connectivity` | `final`, dodaný plugin nebo `Connectivity()` |
| `_controller` | `StreamController<bool>` | `final`, broadcast s výchozím `sync: false` |
| `_subscription` | `StreamSubscription<List<ConnectivityResult>>?` | výchozí null, přepsán při každém init |
| `_isOnline` | `bool` | výchozí true, později prvním čtením a změnami |

Všechna čtyři pole patří `ConnectivityService`. `PermissionService` ani obecná funkce `pollUntil` vlastní instanční pole nepřidávají. Implicitní konstruktor permission třídy se zde nevydává za další RAW funkci.

## Přehled jednotek

- [`ConnectivityService`](#symbol-ece60a4be80c9280)
- [`ConnectivityService.new`](#symbol-c372938e896bafe7)
- [`ConnectivityService.isOnline`](#symbol-fb76aa80e96c8e77)
- [`ConnectivityService.onConnectivityChanged`](#symbol-96c9e209d6d30c97)
- [`ConnectivityService.init`](#symbol-115087225663a2ff)
- [`ConnectivityService.init.@listen:1`](#symbol-342f5d76dec9d875)
- [`ConnectivityService.dispose`](#symbol-37e9cc910f82b3a7)
- [`ConnectivityService._hasConnection`](#symbol-49a96cb0b4715497)
- [`ConnectivityService._hasConnection.@any:1`](#symbol-cb7def975757824a)
- [`PermissionService`](#symbol-b215c215d34aa977)
- [`PermissionService.requestBluetoothPermissions`](#symbol-ac217697d7317a1e)
- [`PermissionService.requestBluetoothPermissions.@every:1`](#symbol-23f1c1ac4c7445c6)
- [`PermissionService.hasBluetoothPermissions`](#symbol-6c24de3ef80a9cea)
- [`PermissionService.isNfcAvailable`](#symbol-d61c9557ecd50adb)
- [`pollUntil`](#symbol-edd2fc5f615949e2)
- [`pollUntil.@callback:1`](#symbol-2d7790182e97cbc8)

<a id="symbol-ece60a4be80c9280"></a>

## `ConnectivityService`

Převádí pluginový seznam druhů spojení na `bool` a stream změn.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 7–51.

```dart
class ConnectivityService
```

**Vstupy a typy:** Přijme volitelný plugin přes konstruktor; čtyři vlastní pole jsou vypsána v přehledu.

**Postup a větve:** Před init je výchozí `_isOnline` true. První pluginový výsledek se uloží bez události, další seznamy se redukují na wifi/mobile/ethernet a oznámí jen změnu bool. Neprobíhá ověření serveru.

**Výstup:** Objekt s `bool isOnline`, `Stream<bool> onConnectivityChanged`, init a dispose.

**Vedlejší účinky:** I/O je delegováno pluginu až při init; objekt vlastní controller a případný odběr.

**Chyby a meze:** Výchozí true není zjištěný Internet. Whitelist druhů spojení není HTTP healthcheck. Žádný catch, retry nebo automatické offline při chybě.

**Čas, stav a souběh:** Inicializace/likvidace nejsou chráněné stavem. Opakovaný init přepíše odkaz na odběr; pending init není disposem zrušen.

**Volající a návaznosti:** DI konstrukce→await init→registrace singletonu. Sync a Dashboard proud odebírají, jiné UI čte getter; jejich celé flow se neobnovuje.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-01):** Nová instance před init má isOnline true. Tento výchozí příznak není důkaz dostupného internetu.

<a id="symbol-c372938e896bafe7"></a>

## `ConnectivityService.new`

Přijme pluginovou instanci nebo vytvoří výchozí `Connectivity`.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 14–15.

```dart
ConnectivityService({Connectivity? connectivity})
```

**Vstupy a typy:** Volitelný pojmenovaný `Connectivity? connectivity`, výchozí null.

**Postup a větve:** Dodaný `Connectivity?` se použije přímo; při null vznikne `Connectivity()`. Dotaz i odběr se odkládají do init.

**Výstup:** `ConnectivityService` s dodanou instancí, jinak novou `Connectivity()`.

**Vedlejší účinky:** Vytvoří controller jako součást instančních polí; konstruktor sám nevolá checkConnectivity nebo listen.

**Chyby a meze:** Žádné potvrzení signálu/sítě či serveru, bez validačního nebo retry kroku.

**Čas, stav a souběh:** Konstrukce předchází asynchronní init. Původní `_isOnline` je true.

**Volající a návaznosti:** injection vytvoří bez argumentu; volitelnost umožňuje jinou pluginovou instanci, v tomto běhu žádná nebyla vytvářena.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-02):** Pokud by caller dodal vlastní pluginovou instanci, konstruktor použije právě ji. Samotné vytvoření stav sítě nezjistí.

<a id="symbol-fb76aa80e96c8e77"></a>

## `ConnectivityService.isOnline`

Vrací poslední klasifikovaný `bool`.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 18–18.

```dart
bool get isOnline => _isOnline;
```

**Vstupy a typy:** Bez argumentů, čte `_isOnline: bool`.

**Postup a větve:** Vrátí uložený `_isOnline`, který může stále obsahovat počáteční true nebo později klasifikovaný stav. Nevytvoří nový požadavek.

**Výstup:** Poslední uložený `bool`, před první úspěšnou init výchozí true.

**Vedlejší účinky:** Žádný plugin dotaz nebo síťové I/O.

**Chyby a meze:** Neříká, zda funguje Internet, účet či konkrétní endpoint. Při init chybě není vlastní fallback na false.

**Čas, stav a souběh:** Synchronní snapshot, nikoli čekání na init ani odběr změn.

**Volající a návaznosti:** Bounded Sync offline guard; další UI call-site lokátory v hledání čtou getter. Větve UI zde nejsou znovu posuzované.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-03):** Před dokončením první úspěšné init může getter vracet true, aniž je doložen pluginový výsledek.

<a id="symbol-96c9e209d6d30c97"></a>

## `ConnectivityService.onConnectivityChanged`

Zpřístupní broadcast proud `bool` změn.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 22–22.

```dart
Stream<bool> get onConnectivityChanged => _controller.stream;
```

**Vstupy a typy:** Bez argumentů.

**Postup a větve:** Vrátí pouze `_controller.stream`; nepřidá počáteční událost ani neopakuje minulý stav pozdním posluchačům.

**Výstup:** `Stream<bool>` z broadcast controlleru.

**Vedlejší účinky:** Getter nevytvoří další pluginový odběr a nic neemitne.

**Chyby a meze:** Bez počáteční hodnoty, replay a vlastní transformace chyb; proud nedokládá server reachability.

**Čas, stav a souběh:** Pozdní listener nedostane automaticky poslední `bool`; události bez posluchače se neuchovávají.

**Volající a návaznosti:** Sync.startListening při true spustí vlastní sync; Dashboard předává `bool` jako DashboardConnectivityChanged. To není nová přejímka jejich celých algoritmů.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-04):** Pozdě připojený posluchač nedostane automaticky poslední isOnline; nemá zde replay.

<a id="symbol-115087225663a2ff"></a>

## `ConnectivityService.init`

Získá první pluginový seznam a potom připojí listener změn.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 25–36.

```dart
Future<void> init()
```

**Vstupy a typy:** Bez argumentů, používá `_connectivity`.

**Postup a větve:** Awaituje checkConnectivity, uloží `_hasConnection(results)` a teprve potom založí listen. První uložení nepoužije add. Chybí catch i brána opakované nebo již likvidované instance.

**Výstup:** `Future<void>` po prvním check a nastavení odběru.

**Vedlejší účinky:** Await plugin check, uloží `bool` bez počáteční události a připojí pluginový listener.

**Chyby a meze:** Chyba check/listen propaguje; chybí onError/onDone. Pluginové stream chyby bez onError přecházejí do zone, nenastavují automaticky offline.

**Čas, stav a souběh:** Mezera mezi snapshotem a listen; bez guardu repeated init či disposed. Opakované volání může zanechat starý odběr mimo uložený odkaz.

**Volající a návaznosti:** injection init awaituje před registrací singletonu. Metoda sama neurčuje reakci celého startupu na propagovanou chybu.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-05):** První výsledek none uloží false bez události. Pozdější wifi může vyvolat true událost.

<a id="symbol-342f5d76dec9d875"></a>

## `ConnectivityService.init.@listen:1`

Oznámí pouze změnu výsledného `bool`.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 29–35.

```dart
(results) { final online = _hasConnection(results); if (online != _isOnline) { _isOnline = online; _controller.add(online); } }
```

**Vstupy a typy:** Implicitní `List<ConnectivityResult> results`; typed target `void Function(List<ConnectivityResult> results)`.

**Postup a větve:** Převede seznam přes `_hasConnection`. Jen při odlišném výsledku změní `_isOnline` a zavolá `_controller.add(online)`. Rozdíl wifi a mobile při stejném true se neoznámí.

**Výstup:** `void`; nová událost vznikne pouze při změně výsledného `bool`.

**Vedlejší účinky:** Změní `_isOnline` a vloží `bool` do `_controller`.

**Chyby a meze:** Neobsahuje catch ani disposed guard pro zápis do uzavřeného controlleru. Zachování stejného `bool` neznamená beze změny konkrétní sítě.

**Čas, stav a souběh:** Synchronní tělo event handleru; controller je default asynchronní broadcast. Po plugin list-distinct je ještě vlastní `bool` dedup.

**Volající a návaznosti:** Pluginový listen založený v init; dál posluchači veřejného `bool` streamu.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-06):** Po wifi přijde mobile: oba stavy mají true, takže nová bool událost nevznikne. Následné none způsobí false událost.

<a id="symbol-37e9cc910f82b3a7"></a>

## `ConnectivityService.dispose`

Požádá o zrušení uloženého odběru a zavření controlleru.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 38–41.

```dart
void dispose()
```

**Vstupy a typy:** Bez argumentů.

**Postup a větve:** Požádá o cancel uložené subscription a close controlleru. Na návratové Future nečeká, pole nenuluje a neblokuje pozdější dokončení init.

**Výstup:** `void`, nečeká na ukončení všech zdrojů.

**Vedlejší účinky:** Zavolá cancel na posledním uloženém odběru a close controlleru.

**Chyby a meze:** Žádný catch, stav disposed nebo potvrzení flush; nemá jak zrušit starší ztracený odkaz po opakované init.

**Čas, stav a souběh:** `Future` návraty cancel/close se ignorují. Pending init nemá generation/cancel bránu a může později pokračovat.

**Volající a návaznosti:** Lifecycle metoda služby; ve vybraném DI úseku není registrovaný dispose callback, to neprokazuje absenci všech možných externích callerů.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-07):** Metoda se vrátí bez awaitování cancel/close. Starší odběr z opakované init už nemusí být uložený v poli.

<a id="symbol-49a96cb0b4715497"></a>

## `ConnectivityService._hasConnection`

Vrátí any shodu na wifi/mobile/ethernet.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 43–50.

```dart
static bool _hasConnection(List<ConnectivityResult> results)
```

**Vstupy a typy:** Povinný poziční `List<ConnectivityResult> results`.

**Postup a větve:** Pomocí any hledá alespoň jednu hodnotu wifi, mobile nebo ethernet. Neověřuje konzistenci seznamu ani schopnost provést síťový požadavek.

**Výstup:** `bool` podle any: wifi/mobile/ethernet true, jinak false.

**Vedlejší účinky:** Žádné, pouze prochází předaný seznam.

**Chyby a meze:** Neověřuje konzistenci seznamu nebo Internet. Empty/mixed-none příklady jsou syntetické vstupy helperu; plugin dokumentuje neempty a none samostatně.

**Čas, stav a souběh:** Synchronní, any ukončí hledání při první shodě; žádné čekání nebo cache.

**Volající a návaznosti:** init a jeho listen callback.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-08):** Čistě hypotetické vstupy helperu: prázdný seznam dává false, pouze vpn false a none společně s wifi true. Není doloženo, že plugin takové prázdné nebo smíšené seznamy reálně vrací.

<a id="symbol-cb7def975757824a"></a>

## `ConnectivityService._hasConnection.@any:1`

Testuje jediný výsledek na tři povolené varianty.

Umístění: `mobile/lib/core/services/connectivity_service.dart`, řádky 45–48.

```dart
(r) => r == ConnectivityResult.wifi || r == ConnectivityResult.mobile || r == ConnectivityResult.ethernet
```

**Vstupy a typy:** Implicitní `ConnectivityResult r`; typed target `bool Function(ConnectivityResult r)`.

**Postup a větve:** Porovná jediný enum s wifi, mobile a ethernet a spojí rovnosti logickým OR.

**Výstup:** True právě pro wifi/mobile/ethernet.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ostatní enum varianty nevyhoví samostatně; neprovádí ping, DNS nebo server dotaz.

**Čas, stav a souběh:** Synchronní predikát any, bez mutable stavu.

**Volající a návaznosti:** Pouze vlastní _hasConnection.results.any.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-09):** Pro ethernet predikát vrátí true, pro samotné bluetooth, vpn nebo none false.

<a id="symbol-b215c215d34aa977"></a>

## `PermissionService`

Sdružuje Android BLE permission helpery a platformní NFC wrapper.

Umístění: `mobile/lib/core/services/permission_service.dart`, řádky 11–55.

```dart
class PermissionService
```

**Vstupy a typy:** Bez vlastních polí a bez explicitního vlastního konstruktoru ve zdroji.

**Postup a větve:** Oba BLE helpery vracejí mimo Android false. Request a has používají odlišné pluginové vstupy i predikáty. NFC wrapper pouze vrátí platformní příznak.

**Výstup:** Tři asynchronní `bool` helpery: request, has a Android-only NFC wrapper.

**Vedlejší účinky:** Request může vyvolat pluginový permission dialog/status dotaz. Wrapper NFC žádný plugin nevolá.

**Chyby a meze:** Komentáře o verzích Androidu nejsou API-level větvení v implementaci. NFC název nesmí znamenat ověřenou přítomnost čipu.

**Čas, stav a souběh:** Bez cache, mutexu, busy flagu nebo lifecycle state; souběh requestů neřeší.

**Volající a návaznosti:** DI registruje singleton; experimentální Libre3 BLE větve request volají před další kontrolou adaptéru. Jejich celé algoritmy zůstávají mimo revizi.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-10):** Na neAndroid platformě vracejí tyto helpery false. Nejde o vykonaný multiplatformní test.

<a id="symbol-ac217697d7317a1e"></a>

## `PermissionService.requestBluetoothPermissions`

Na Androidu vyžádá scan/connect/location a zredukuje vrácené statuses.

Umístění: `mobile/lib/core/services/permission_service.dart`, řádky 15–35.

```dart
Future<bool> requestBluetoothPermissions()
```

**Vstupy a typy:** Bez argumentů; používá `Platform.isAndroid` a tři položky `Permission`.

**Postup a větve:** Na Androidu požádá o bluetoothScan, bluetoothConnect a locationWhenInUse. Každá vrácená status hodnota musí být granted nebo limited. Při false vypíše diagnostický stav a výsledek vrátí.

**Výstup:** `Future<bool>`: neAndroid false, Android every nad vrácenými status hodnotami.

**Vedlejší účinky:** Na Androidu zavolá List.request pro scan/connect/locationWhenInUse; při false debugPrint celé statuses mapy.

**Chyby a meze:** Bez catch nebo vlastní opravy odmítnutí. Přijímá granted/limited, ale platformní dokumentace limited je iOS-only; skutečný Android limited výsledek zde doložen není.

**Čas, stav a souběh:** Jedno await requestu; vrácené klíče/výčet se samostatně neověřují. Empty every by bylo true, pouze hypotetický predikát, ne pozorované chování platformy.

**Volající a návaznosti:** Libre3BleDriver start/passive/multi flow; true není stav adaptéru, spojení nebo protokolové podpory.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-11):** Kdyby vrácené hodnoty byly všechny limited, predikát every by je přijal. Nejde o doložený výsledek Android pluginu.

<a id="symbol-23f1c1ac4c7445c6"></a>

## `PermissionService.requestBluetoothPermissions.@every:1`

Přijímá granted nebo limited status.

Umístění: `mobile/lib/core/services/permission_service.dart`, řádky 25–25.

```dart
(s) => s.isGranted || s.isLimited
```

**Vstupy a typy:** Implicitní `PermissionStatus s`; typed target `bool Function(PermissionStatus s)`.

**Postup a větve:** Vrátí OR getterů isGranted a isLimited. Každý z nich podle místní primární API porovnává přesnou enum hodnotu.

**Výstup:** `bool`: s.isGranted OR s.isLimited.

**Vedlejší účinky:** Žádné, callback sám nic nevyžaduje.

**Chyby a meze:** Podle lokální primární API jde o rovnost granted/limited enum hodnot; jiný stav se neakceptuje. Nelze z toho odvozovat dostupnost limited na Android BLE.

**Čas, stav a souběh:** Synchronní every predikát; jeden false může ukončit vyhodnocení.

**Volající a návaznosti:** statuses.values.every v requestBluetoothPermissions.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-12):** Limited vyhoví, denied nevyhoví. Jeden denied stačí pro false celého every.

<a id="symbol-6c24de3ef80a9cea"></a>

## `PermissionService.hasBluetoothPermissions`

Na Androidu načte scan.isGranted a connect.isGranted.

Umístění: `mobile/lib/core/services/permission_service.dart`, řádky 38–44.

```dart
Future<bool> hasBluetoothPermissions()
```

**Vstupy a typy:** Bez argumentů; na Androidu čte status scan a potom connect.

**Postup a větve:** Na Androidu nejprve awaituje scan.isGranted a pak connect.isGranted. Až po obou dotazech vrátí AND, bez kontroly location nebo akceptace limited.

**Výstup:** `Future<bool>`: scan.isGranted AND connect.isGranted, na neAndroid false.

**Vedlejší účinky:** Dva pluginové status dotazy, žádné List.request volání.

**Chyby a meze:** Neověřuje location a nepřijímá limited přes isGranted. Výjimky status dotazů propagují bez catch.

**Čas, stav a souběh:** Dva sekvenční await: connect se čte i při scanfalse, protože AND je až po obou přiřazeních. Není atomický snapshot.

**Volající a návaznosti:** Ve vybraném běžném driver flow je použit request; samostatné has zůstává veřejný helper, bez doložení konkrétního telefonního výsledku.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-13):** I při scan false se čtení connect provede. Samotný limited nesplňuje isGranted.

<a id="symbol-d61c9557ecd50adb"></a>

## `PermissionService.isNfcAvailable`

Vrátí pouze Platform.isAndroid.

Umístění: `mobile/lib/core/services/permission_service.dart`, řádky 50–54.

```dart
Future<bool> isNfcAvailable()
```

**Vstupy a typy:** Bez argumentů.

**Postup a větve:** Bez dotazu na NFC plugin vrátí pouze `Platform.isAndroid`.

**Výstup:** `Future<bool>` obsahující pouze Platform.isAndroid.

**Vedlejší účinky:** Žádný nfc_manager, oprávnění ani systémový dialog.

**Chyby a meze:** Nezjišťuje čip, vypnutý adaptér, NFC session nebo možnost číst pero/senzor. Android true není hardwareavailability proof.

**Čas, stav a souběh:** Async wrapper bez await; bez cache a posluchače změn.

**Volající a návaznosti:** Ve vlastněném zdroji je convenience helper; reálné NFC ověření jinde se tím nenahrazuje.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-14):** Android vede k true bez zde doložené přítomnosti čipu nebo zapnutého NFC; jiná platforma vede k false.

<a id="symbol-edd2fc5f615949e2"></a>

## `pollUntil`

Opakuje uživatelský asynchronní probe s intervalem a wall-clock deadline.

Umístění: `mobile/lib/core/utils/poll_until.dart`, řádky 23–46.

```dart
Future<bool> pollUntil({required Future<bool> Function() probe, required Duration interval, required Duration timeout, bool Function()? isActive, Future<void> Function(Duration)? sleep})
```

**Vstupy a typy:** Povinné `Future<bool> Function() probe`, `Duration interval`, `Duration timeout`; volitelné `bool Function()? isActive`, `Future<void> Function(Duration)? sleep`.

**Postup a větve:** Určí deadline a ověří aktivitu. Probe awaituje v try; jeho chybu změní na false. Po probe znovu kontroluje aktivitu, potom úspěch a až pak deadline. Po neúspěšném pokusu před deadline awaituje interval a opakuje.

**Výstup:** `Future<bool>`: true jen po probe true a následné aktivitě; false při inaktivitě nebo neúspěchu po deadline.

**Vedlejší účinky:** Volá probe a čekání dodané callerem. Vlastní helper neprovádí HTTP nebo změny UI, ale probe může mít takové účinky.

**Chyby a meze:** Jen probe exception je false. Activity či sleep výjimky propagují. Žádný hard timeout/cancel probe; hanging probe nebo sleep zadrží celé `Future`.

**Čas, stav a souběh:** Deadline přes `DateTime`.now, ne monotonic clock. Aktivita před a po probe; ok má prioritu před deadline. Po delay se deadline před dalším probe nekontroluje. Interval/timeout se nevalidují.

**Volající a návaznosti:** OuraConnectionTile._pollUntilConnected dodává probe/interval/timeout/mounted. CALC-OURA-CONNECT-POLL už má caller-specific pořadí, beze změny a bez QA replay.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-15):** Probe vrátí true až po deadline a aktivita zůstane true: přijme se true. Pokud následná aktivita vrátí false, výsledkem je false i po úspěšném probe.

<a id="symbol-2d7790182e97cbc8"></a>

## `pollUntil.@callback:1`

Poskytuje výchozí čekání, pokud sleep nebyl dodán.

Umístění: `mobile/lib/core/utils/poll_until.dart`, řádky 30–30.

```dart
(d) => Future<void>.delayed(d)
```

**Vstupy a typy:** Implicitní `Duration d`; typed target `Future<void> Function(Duration d)`.

**Postup a větve:** Je-li sleep null, nastaví se tento callback jako delay. Vytvoří `Future<void>.delayed(d)` a vrátí jeho Future, bez vlastního časového stropu.

**Výstup:** `Future<void>` z `Future`.delayed.

**Vedlejší účinky:** Naplánuje default čekání; žádné plugin/network volání.

**Chyby a meze:** Custom sleep tento callback nahrazuje. Chyba čekání není zachycena probe catch; bez vlastní cancel logiky.

**Čas, stav a souběh:** Dle čteného primárního API zero/negative delay dokončí nejdříve další event-loop iteraci. Nenutí total polling timeout.

**Volající a návaznosti:** pollUntil jej zvolí jen při sleep==null; interval předává do zvoleného delay.

**Konkrétní příklad — NOT_EXECUTED (PLAT16-16):** Bez vlastního sleep použije callback dodaný interval pro Future.delayed. Žádný plugin nebo síť tímto callbackem nevolá.
