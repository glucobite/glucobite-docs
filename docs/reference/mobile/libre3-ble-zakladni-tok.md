# Libre 3 BLE: základní tok, stav a odpojení

[Reference](../README.md) · [Souvislý technický tok](../../technika/libre3-ble-zivotni-cyklus.md) · [Příbuzné laboratorní NFC](../../technika/libre-laboratorni-nfc.md)

Tato reference popisuje vymezené vlastní jednotky laboratorního ovladače `libre3_ble_driver.dart`. Nevydává jej za dokončený produkční CGM zdroj. GATT discovery, packet notification, autentizace, dešifrovaná glukóza a slyšitelný alarm jsou různé výsledky. Výklad vychází z ručně přečteného kódu; ruční příklady jsou **NOT_EXECUTED**. Žádný senzor, BLE adaptér ani skutečné přístupové hodnoty se při dokumentování nepoužily.

Vlastní rozsah zahrnuje základní scan/discovery, vybrané stavové gettery, odpojení a tři malé datové modely. Třída `Libre3BleDriver` jako celek a velké implementace `startPassiveScanSpike`/`startMultiReceiverSpike` se svými callbacky zůstávají mimo úplný významový přezkum této kapitoly. Jejich relevantní produceři a volající jsou vysvětlení jako kontext, ne jako nově uzavřené vlastní jednotky. Starší AST inventura se zde znovu nespouští.

## Jednotky a návaznosti

- [`Libre3BleDriver.new`](#symbol-c6a35b03355aaeb9)
- [`Libre3BleDriver.hasRealKey`](#symbol-f27aa47e5e06cb6a)
- [`Libre3BleDriver.hasBlePin`](#symbol-f5552668d4374d50)
- [`Libre3BleDriver.lastScanSummary`](#symbol-cd844b338f3f5d70)
- [`Libre3BleDriver.type`](#symbol-05b2978b410e475e)
- [`Libre3BleDriver.glucoseStream`](#symbol-e6087c688eefbc80)
- [`Libre3BleDriver.setActivationData`](#symbol-3245f1d9f4a30bb2)
- [`Libre3BleDriver.startScanning`](#symbol-5c09c879adec4a8f)
- [`Libre3BleDriver.startScanning.@listen:1`](#symbol-49a16f7971d50c97)
- [`Libre3BleDriver.startScanning.@listen:1.@any:1`](#symbol-ee48043e0f778197)
- [`Libre3BleDriver.startScanning.@onError:1`](#symbol-1277533d1238601f)
- [`Libre3BleDriver._attemptConnection`](#symbol-e022141ee422711a)
- [`Libre3BleDriver._attemptConnection.@map:1`](#symbol-2580929135d55ff4)
- [`Libre3BleDriver.stopScanning`](#symbol-0c6fa3851645aaff)
- [`Libre3BleDriver.passiveScanLog`](#symbol-26c63905ee25eaad)
- [`Libre3BleDriver.isPassiveScanning`](#symbol-979769164ad6a2ca)
- [`Libre3BleDriver._safeDisconnect`](#symbol-6cd0c6068d260779)
- [`Libre3BleDriver.multiStatus`](#symbol-82b03401dd02dfe6)
- [`Libre3BleDriver.isMultiReceiverRunning`](#symbol-1e282441ca79a569)
- [`Libre3BleDriver.multiLog`](#symbol-c9dd4e79cde22675)
- [`Libre3BleDriver.disconnectMultiReceiver`](#symbol-62d598c94c47fc2f)
- [`Libre3BleDriver._cleanupMultiReceiver`](#symbol-91b0b32de92f9230)
- [`Libre3BleDriver._tryDeriveKey`](#symbol-4ac0b3d9a5da74eb)
- [`Libre3BleDriver.activateSensor`](#symbol-410bc2601e88cb9d)
- [`Libre3ScanSummary`](#symbol-6058f46b6c4f388f)
- [`Libre3ScanSummary.new`](#symbol-bd9185aa352407b3)
- [`Libre3PassiveScanResult`](#symbol-e3b687f5dbe780b2)
- [`Libre3PassiveScanResult.new`](#symbol-31a636d9dbe711c9)
- [`Libre3PassiveScanResult.authRequired`](#symbol-2ba835e011db6f95)
- [`Libre3MultiReceiverStatus`](#symbol-2196f6e0bec77ab4)
- [`Libre3MultiReceiverStatus.new`](#symbol-e8b65eb25725a4d3)

<a id="symbol-c6a35b03355aaeb9"></a>
## `Libre3BleDriver.new`

**ID:** `SYMBOL-c6a35b03355aaeb9` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:41–45`.

```dart
Libre3BleDriver({
    required PermissionService permissionService,
    required UserSettingsService settingsService,
  })  : _permissionService = permissionService,
        _settingsService = settingsService;
```

**Účel:** Vytvoří oddělenou instanci laboratorního BLE ovladače.

**Vstupy a typy:** Povinné PermissionService a UserSettingsService; bez výchozích služeb.

**Výstup:** Libre3BleDriver s vlastními flagy, seznamy a broadcast controllerem.

**Postup a větve:** Uloží obě reference. Inicializátory založí controller a prázdné logy/subscription seznam; pointery a nullable údaje jsou `null`, flagy `false`, multiStatus Idle.

**Vedlejší účinky:** Alokace v paměti, bez scanu, žádosti o oprávnění či úložiště.

**Chyby a meze:** Předané závislosti nekontroluje zkušebním voláním; nemá vlastní dispose/close kontrakt.

**Volající a návaznosti:** SensorRegistry.getDriver pro Libre3 a TODO Libre2Plus; DebugPage přímo pro multi flow.

**Čas a souběh:** Nová instance nesdílí své soukromé logy/stav se starou. Globální BLE plugin ale není izolovaný touto instancí.

**Konkrétní ruční příklad — NOT_EXECUTED:** Dvě konstrukce se stejnými service referencemi.

**Očekávaný výsledek podle zdroje:** Dva vlastní controllery/logy a počáteční Idle stav; žádný automatický scan.


<a id="symbol-f27aa47e5e06cb6a"></a>
## `Libre3BleDriver.hasRealKey`

**ID:** `SYMBOL-f27aa47e5e06cb6a` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:76–76`.

```dart
bool get hasRealKey
```

**Účel:** Hlásí negaci placeholder politiky helperu, nikoli přítomnost odvozených bajtů.

**Vstupy a typy:** Žádný argument; čte Libre3KeyDerivation.isPlaceholderKey().

**Výstup:** `bool`; v současném helperu `false`.

**Postup a větve:** Vrací !isPlaceholderKey(); přečtený helper přímo vrací `true`.

**Vedlejší účinky:** Žádné BLE, storage ani změna _derivedKey.

**Chyby a meze:** Nekontroluje délku, původ nebo funkčnost klíče; starý komentář always `false` není důkazem fyzické autentizace.

**Volající a návaznosti:** Dostupný getter; externí čtení pod mobile/lib nebylo nalezené.

**Čas a souběh:** Synchronní dotaz bez cache či hodin; nezávislý na dřívějším _tryDeriveKey.

**Konkrétní ruční příklad — NOT_EXECUTED:** _derivedKey je `null` nebo obsahuje syntetickou předchozí hodnotu; helper vrací `true`.

**Očekávaný výsledek podle zdroje:** V obou případech getter `false`; samotná přítomnost bajtů jej nezmění.


<a id="symbol-f5552668d4374d50"></a>
## `Libre3BleDriver.hasBlePin`

**ID:** `SYMBOL-f5552668d4374d50` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:79–79`.

```dart
bool get hasBlePin
```

**Účel:** Rozpozná pouze nenulovou referenci na PIN.

**Vstupy a typy:** Soukromé _blePin: `Uint8List?`.

**Výstup:** `bool`.

**Postup a větve:** Vrátí _blePin != `null`.

**Vedlejší účinky:** Žádná autentizace ani validace bajtů.

**Chyby a meze:** Prázdný `Uint8List` projde jako `true`, ačkoliv nemá čtyři bajty; `true` nedokládá použitelnost.

**Volající a návaznosti:** setActivationData mění vstup; vnější čtení getteru nebylo nalezené.

**Čas a souběh:** Synchronní okamžitý stav; nečte znovu nastavení.

**Konkrétní ruční příklad — NOT_EXECUTED:** Úspěšný activation result dodá prázdný `Uint8List`.

**Očekávaný výsledek podle zdroje:** hasBlePin je `true`; délková kontrola se zde neprovádí.


<a id="symbol-cd844b338f3f5d70"></a>
## `Libre3BleDriver.lastScanSummary`

**ID:** `SYMBOL-cd844b338f3f5d70` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:83–83`.

```dart
Libre3ScanSummary? get lastScanSummary
```

**Účel:** Zpřístupní poslední souhrn standardního discovery pokusu.

**Vstupy a typy:** Žádný argument; _lastScanSummary nullable.

**Výstup:** `Libre3ScanSummary?`; na nové instanci `null`.

**Postup a větve:** Vrací stejnou uloženou referenci, nevytváří další souhrn.

**Vedlejší účinky:** Bez nového scanu, sítě a čtení senzoru.

**Chyby a meze:** Souhrn může být starý, chybový nebo obsahovat diagnostické identifikátory/hex; není aktuální live BLE stav.

**Volající a návaznosti:** _attemptConnection zapisuje success/error summary; externí getter caller nenalezen.

**Čas a souběh:** Více souběžných attempts přepisuje stejný slot podle dokončení, bez generation fence.

**Konkrétní ruční příklad — NOT_EXECUTED:** Pokus A skončí úspěchem, později pokus B chybou.

**Očekávaný výsledek podle zdroje:** Getter vrátí chybový souhrn B, nikoli kombinaci obou ani záruku dostupnosti A.


<a id="symbol-05b2978b410e475e"></a>
## `Libre3BleDriver.type`

**ID:** `SYMBOL-05b2978b410e475e` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:86–86`.

```dart
SensorType get type
```

**Účel:** Vrací historický alias typu driveru.

**Vstupy a typy:** Žádný vstup.

**Výstup:** SensorType.libre3.

**Postup a větve:** Vrací konstantní enum hodnotu, nikoli canonical freestyleLibre3.

**Vedlejší účinky:** Bez I/O a změn stavu.

**Chyby a meze:** Vytvoření této třídy z TODO Libre2Plus větve factory nezmění její hlášený typ; alias není potvrzení konkrétního senzoru.

**Volající a návaznosti:** CgmSensorDriver rozhraní; SensorRegistry vytváří třídu podle canonical vstupu.

**Čas a souběh:** Konstanta po celou dobu života instance.

**Konkrétní ruční příklad — NOT_EXECUTED:** Factory z TODO větve Libre2Plus vrátí Libre3BleDriver.

**Očekávaný výsledek podle zdroje:** Getter stále libre3; jde o vlastnost této implementace, ne detekci hardware.


<a id="symbol-e6087c688eefbc80"></a>
## `Libre3BleDriver.glucoseStream`

**ID:** `SYMBOL-e6087c688eefbc80` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:89–89`.

```dart
Stream<GlucoseReading> get glucoseStream
```

**Účel:** Poskytne broadcast stream připravený pro GlucoseReading.

**Vstupy a typy:** _glucoseController vytvořený při konstrukci.

**Výstup:** `Stream<GlucoseReading>`.

**Postup a větve:** Vrátí _glucoseController.stream. V tomto souboru nebyl nalezen žádný add/readings producer ani close.

**Vedlejší účinky:** Samotné získání streamu neotevírá BLE ani nevkládá data.

**Chyby a meze:** Discovery a raw notifications nejsou převáděné na GlucoseReading touto třídou; stream neprokazuje měření.

**Volající a návaznosti:** CgmSensorDriver rozhraní; žádný nalezený externí odběratel této konkrétní instance.

**Čas a souběh:** Broadcast dovoluje více odběratelů; driver nenabízí uzavření controlleru a negarantuje první událost/periodu.

**Konkrétní ruční příklad — NOT_EXECUTED:** Přihlášení ke streamu a dokončené GATT discovery bez jiné implementace.

**Očekávaný výsledek podle zdroje:** Tato třída nevloží žádný GlucoseReading; nepředpokládá se automatická událost po discovery.


<a id="symbol-3245f1d9f4a30bb2"></a>
## `Libre3BleDriver.setActivationData`

**ID:** `SYMBOL-3245f1d9f4a30bb2` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:92–102`.

```dart
void setActivationData(Libre3ActivationResult result)
```

**Účel:** Přenese výsledek oddělené NFC aktivace do lokálních pointerů.

**Vstupy a typy:** Libre3ActivationResult; čte success, nullable blePin a bleAddress.

**Výstup:** void.

**Postup a větve:** Jen při success=`true` přiřadí obě pole, včetně `null`; při `false` ponechá dosavadní hodnoty. Log používá maskMac a doslovné `pin=<redacted>`.

**Vedlejší účinky:** Mění lokální reference a píše debug log; neukládá nastavení ani nekomunikuje se senzorem.

**Chyby a meze:** Neověřuje CRC, délku PIN, adresní formát, receiverId ani skutečné dokončení BLE handshake; mutable byte buffer nekopíruje.

**Volající a návaznosti:** Jde o veřejný setter, ale pod mobile/lib nebylo nalezené jeho externí volání. Debug multi dostává adresu jinou cestou.

**Čas a souběh:** Synchronní; změna v průběhu scanu nemá generation guard.

**Konkrétní ruční příklad — NOT_EXECUTED:** Starý PIN je uložen; přijde success=`false` a potom success=`true` s blePin=`null`.

**Očekávaný výsledek podle zdroje:** První volání starý PIN zachová; druhé jej vynuluje a hasBlePin bude `false`.


<a id="symbol-5c09c879adec4a8f"></a>
## `Libre3BleDriver.startScanning`

**ID:** `SYMBOL-5c09c879adec4a8f` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:109–185`.

```dart
Future<void> startScanning() async
```

**Účel:** Zahájí základní laboratorní hledání a naváže výsledky na discovery pokusy.

**Vstupy a typy:** Žádné argumenty; uložené služby a případná adresa/PIN. Timeout pluginu15s.

**Výstup:** `Future<void>`; dokončení Future neznamená konec15s scanu.

**Postup a větve:** Guard _isScanning; nastaví `true`, await permissions a adapterState.first, při odmítnutí/off resetfalse. Await _tryDeriveKey, přihlásí onScanResults+onError a await startScan(timeout15s,androidUsesFineLocation:`true`), potom log a flagfalse. Bez UUID filtru.

**Vedlejší účinky:** Oprávnění, čtení nastavení, globální BLE scan, subscription a unawaited connection attempts.

**Chyby a meze:** Chybí finally/catch kolem většiny setupu; výjimka může ponechat flagtrue. Předchozí subscription se při novém startu neruší; ukazatel se přepíše. Log Scan completed není scan-end evidence.

**Volající a návaznosti:** CgmSensorDriver interface; externí call v mobile/lib nebyl nalezen. Callbacky a stopScanning tvoří vlastní návaznost.

**Čas a souběh:** Lokální dependency1.36.8 po setupu založí Timer(timeout,stopScan) a vrátí se. Flag tak není spolehlivé měřidlo trvajícího scanu; plugin mutex nechrání driver attempts.

**Konkrétní ruční příklad — NOT_EXECUTED:** Oprávnění/on a startScan setup uspějí, timer15s ještě nevypršel.

**Očekávaný výsledek podle zdroje:** Metoda může již skončit a _isScanning být `false`; plugin scan stále čeká na timer či explicitní stop.


<a id="symbol-49a16f7971d50c97"></a>
## `Libre3BleDriver.startScanning.@listen:1`

**ID:** `SYMBOL-49a16f7971d50c97` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:143–172`.

```dart
(results)
```

**Odvozený typ callbacku:** `void Function(List<ScanResult> results)`. Jde o typový kontext volání; ne o další pojmenovanou funkci.

**Účel:** Vybere objevené kandidáty pro neawaitované připojení.

**Vstupy a typy:** `List<ScanResult>`; device platformName, remoteId.str a RSSI.

**Výstup:** void callback.

**Postup a větve:** Přesná case-insensitive shoda známé adresy spustí attempt a return celého callbacku. Jinak vždy zkouší prefixy názvu; každý prefixmatch spustí attempt a pokračuje dalšími výsledky.

**Vedlejší účinky:** Debug logy s maskovaným ID a zahájení async attempts.

**Chyby a meze:** Známý target nevylučuje jiná prefix zařízení; neprobíhá dedup, bezpečnostní autentizace ani čekání na attempt. Výjimka callbacku není obecně zachycená onError větví zdrojového streamu.

**Volající a návaznosti:** startScanning registruje listener; _attemptConnection přijímá zařízení.

**Čas a souběh:** Více výsledků/emisí může překrývat připojení a přepisovat _connectedDevice/summary; bez locku nebo generačního tokenu.

**Konkrétní ruční příklad — NOT_EXECUTED:** Target TEST-A; seznam obsahuje deviceId TEST-B s názvem ABBOTT-demo a potom target test-a.

**Očekávaný výsledek podle zdroje:** Spustí se attempt pro prefix kandidáta a poté pro target; teprve target větev callback ukončí.


<a id="symbol-ee48043e0f778197"></a>
## `Libre3BleDriver.startScanning.@listen:1.@any:1`

**ID:** `SYMBOL-ee48043e0f778197` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:162–162`.

```dart
(p) => name.toUpperCase().startsWith(p.toUpperCase())
```

**Odvozený typ callbacku:** `bool Function(String p)`. Jde o typový kontext volání; ne o další pojmenovanou funkci.

**Účel:** Porovná jeden známý prefix s názvem zařízení.

**Vstupy a typy:** `String` p z ABBOTT/FSL3/FreeStyle a vnější `String` name.

**Výstup:** `bool`.

**Postup a větve:** Oba texty převede toUpperCase a vyhodnotí startsWith.

**Vedlejší účinky:** Bez I/O a změny stavu.

**Chyby a meze:** Jde o prefix, nikoli contains; prázdný či neodpovídající název neprojde podle skutečných prefixů. Název není autentizovaná identita.

**Volající a návaznosti:** _knownPrefixes.any v listeneru základního scanu.

**Čas a souběh:** Synchronní predikát; any může skončit po prvním `true`.

**Konkrétní ruční příklad — NOT_EXECUTED:** p=FSL3; name=fsl3-demo a druhý název xFSL3-demo.

**Očekávaný výsledek podle zdroje:** První `true`, druhý `false`; porovnání ignoruje velikost písmen, ne pozici prefixu.


<a id="symbol-1277533d1238601f"></a>
## `Libre3BleDriver.startScanning.@onError:1`

**ID:** `SYMBOL-1277533d1238601f` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:173–175`.

```dart
onError: (Object e)
```

**Odvozený typ callbacku:** `void Function(Object e)`. Jde o typový kontext volání; ne o další pojmenovanou funkci.

**Účel:** Zapíše chybu přijatou ze scan streamu.

**Vstupy a typy:** Object e, bez stacktrace parametru.

**Výstup:** void callback.

**Postup a větve:** Jen debugPrint Scan error s interpolovanou výjimkou.

**Vedlejší účinky:** Jeden debug log.

**Chyby a meze:** Neresetuje flag ani summary a neruší subscription/scan; není univerzálním catch pro chyby startScan nebo _attemptConnection.

**Volající a návaznosti:** onError argument listen v startScanning.

**Čas a souběh:** Asynchronní stream error; bez retry/debounce/throttle.

**Konkrétní ruční příklad — NOT_EXECUTED:** Zdrojový stream ohlásí syntetickou chybu E po setupu.

**Očekávaný výsledek podle zdroje:** Vznikne log E; driver touto větví sám neprovede stop nebo reconnect.


<a id="symbol-e022141ee422711a"></a>
## `Libre3BleDriver._attemptConnection`

**ID:** `SYMBOL-e022141ee422711a` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:192–289`.

```dart
Future<void> _attemptConnection(BluetoothDevice device) async
```

**Účel:** Krátce připojí GATT, vypíše služby a vytvoří diagnostický summary.

**Vstupy a typy:** BluetoothDevice z listeneru; nullable activation/derived data instance.

**Výstup:** `Future<void>`, chybová větev nevrací úspěch/measurement DTO.

**Postup a větve:** Try connect(timeout10s), uloží pointer, discoverServices; lower-case UUID prefixy vyberou SecurityCommands/Challenge/Certificate/OneMinute. Sečte všechny characteristics a sestaví summary; vhodný PIN+security jen log ready. Potom await disconnect a nullpointer. Catch uloží error summary a nullpointer.

**Vedlejší účinky:** BLE connect/discover/disconnect, debug logy a summary obsahující nemaskovaný deviceId a případné PIN/key hex řetězce v paměti.

**Chyby a meze:** Žádné subscribe/auth/decrypt/glucose add. Catch bez finally disconnect může ztratit pointer i při stále otevřeném spojení; selhání závěrečného disconnect nahradí předchozí summary chybou. Prefix UUID není validace výrobce.

**Volající a návaznosti:** Neawaitované volání základního scan listeneru; není hlavní multi receiver implementace.

**Čas a souběh:** Connect má10s parametr; discover/disconnect nemají zde vlastní explicitní timeout. Více attempts závodí o dva lokální sloty.

**Konkrétní ruční příklad — NOT_EXECUTED:** Connect a discovery uspějí se2službami a celkem3characteristics, ale závěrečný disconnect vyhodí E.

**Očekávaný výsledek podle zdroje:** Catch nastaví error summary a nullpointer; nelze z toho dovodit fyzické odpojení nebo GlucoseReading.


<a id="symbol-2580929135d55ff4"></a>
## `Libre3BleDriver._attemptConnection.@map:1`

**ID:** `SYMBOL-2580929135d55ff4` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:259–259`.

```dart
(b) => b.toRadixString(16).padLeft(2, '0')
```

**Odvozený typ callbacku:** `String Function(int b)`. Jde o typový kontext volání; ne o další pojmenovanou funkci.

**Účel:** Převede jeden PIN bajt na dvoumístný hex text pro summary.

**Vstupy a typy:** `int` b z `Uint8List`; rozsah0..255 plyne z kontejneru.

**Výstup:** `String`.

**Postup a větve:** Použije `toRadixString(16).padLeft(2, '0')`; vnější join spojuje výsledky mezerami.

**Vedlejší účinky:** Samotný callback bez I/O; výsledek je diagnostický obsah v paměti.

**Chyby a meze:** Není šifrování ani maskování; zobrazení skutečného PIN tím není autorizované touto dokumentací.

**Volající a návaznosti:** Null-aware _blePin.map v _attemptConnection.

**Čas a souběh:** Synchronní převod, nemění původní buffer.

**Konkrétní ruční příklad — NOT_EXECUTED:** Pouze syntetické bajty0,10,255.

**Očekávaný výsledek podle zdroje:** Map vytvoří00,0a,ff; vnější join dá00 0a ff. Žádný reálný PIN použit.


<a id="symbol-0c6fa3851645aaff"></a>
## `Libre3BleDriver.stopScanning`

**ID:** `SYMBOL-0c6fa3851645aaff` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:292–306`.

```dart
Future<void> stopScanning() async
```

**Účel:** Ukončí základní scan a jeho aktuálně uloženou subscription/pointer.

**Vstupy a typy:** Žádný argument; _scanSub a _connectedDevice.

**Výstup:** `Future<void>`.

**Postup a větve:** Flagfalse, await global stopScan, await nullable cancel, nullsubscription; pokud pointer existuje, awaitdisconnect s lokálním catch a pak nullpointer. Log stopped.

**Vedlejší účinky:** Globální scan stop, cancel listeneru a možný BLE disconnect.

**Chyby a meze:** StopScan/cancel chyba před pozdější větví není zachycená. Nečistí passive lokální listenery, multi subscriptions ani controller; probíhající attempt může pointer později znovu nastavit.

**Volající a návaznosti:** CgmSensorDriver interface; vlastní cleanup základní větve.

**Čas a souběh:** Sekvenční await bez celé finally/fence; není atomický shutdown všech zařízení/instancí.

**Konkrétní ruční příklad — NOT_EXECUTED:** FlutterBluePlus.stopScan vyhodí E a _connectedDevice je nenull.

**Očekávaný výsledek podle zdroje:** Flag už `false`, ale cancel i pozdější disconnect se neprovedou; Future skončí chybou.


<a id="symbol-26c63905ee25eaad"></a>
## `Libre3BleDriver.passiveScanLog`

**ID:** `SYMBOL-26c63905ee25eaad` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:312–312`.

```dart
List<String> get passiveScanLog
```

**Účel:** Poskytne neměnitelnou kopii dosavadního passive logu.

**Vstupy a typy:** Interní `List<String>` _passiveScanLog.

**Výstup:** `List<String>`.

**Postup a větve:** List.unmodifiable z aktuálního seznamu.

**Vedlejší účinky:** Jen alokace snapshotu; bez BLE akce.

**Chyby a meze:** Není stream živých aktualizací ani potvrzení úspěšného scanu; log může obsahovat diagnostický obsah podle produceru.

**Volající a návaznosti:** startPassiveScanSpike log producer; getter je veřejný bez nalezeného externího calleru.

**Čas a souběh:** Starý vrácený seznam se dalším přidáním do interního logu nezmění; zápis do vráceného seznamu není povolen.

**Konkrétní ruční příklad — NOT_EXECUTED:** Interní log má A; getter vrátí snapshot a producer potom přidá B.

**Očekávaný výsledek podle zdroje:** Starý snapshot obsahuje jen A; nové čtení má A,B.


<a id="symbol-979769164ad6a2ca"></a>
## `Libre3BleDriver.isPassiveScanning`

**ID:** `SYMBOL-979769164ad6a2ca` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:316–316`.

```dart
bool get isPassiveScanning
```

**Účel:** Vrací lokální flag passive flow.

**Vstupy a typy:** _isPassiveScanning začíná`false`.

**Výstup:** `bool`.

**Postup a větve:** Přímé vrácení flagu; producer jej nastavuje před permission a resetuje ve svých dosažených větvích.

**Vedlejší účinky:** Bez plugin dotazu a bez změny scanu.

**Chyby a meze:** Není fyzické BLE health měřidlo; nepokryté chyby/await mohou nechat flagtrue. Stop základního scanu tento flag nečistí.

**Volající a návaznosti:** startPassiveScanSpike mění flag; vnější getter caller nenalezen.

**Čas a souběh:** Snapshot proměnné, bez vypršení nebo synchronizace s jinou instancí.

**Konkrétní ruční příklad — NOT_EXECUTED:** Passive flow nastaví `true` a před explicitní reset větví vyhodí výjimku.

**Očekávaný výsledek podle zdroje:** Getter může zůstat `true`; samo o sobě to nedokazuje běžící rádio.


<a id="symbol-6cd0c6068d260779"></a>
## `Libre3BleDriver._safeDisconnect`

**ID:** `SYMBOL-6cd0c6068d260779` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:645–651`.

```dart
Future<void> _safeDisconnect(BluetoothDevice device) async
```

**Účel:** Zkusí odpojit konkrétní zařízení s potlačením chyby.

**Vstupy a typy:** BluetoothDevice device.

**Výstup:** `Future<void>`.

**Postup a větve:** Try await device.disconnect; catch ignoruje zachycenou chybu.

**Vedlejší účinky:** Pokus o BLE disconnect.

**Chyby a meze:** Neověří výsledný connectionState a nemá vlastní timeout; dokončení není důkaz fyzického odpojení.

**Volající a návaznosti:** Passive error/success větve, multi discovery failure a _cleanupMultiReceiver.

**Čas a souběh:** Await může trvat podle dependency; helper neřídí ostatní subscription/stavy.

**Konkrétní ruční příklad — NOT_EXECUTED:** device.disconnect vyhodí syntetickou chybu E.

**Očekávaný výsledek podle zdroje:** Helper chybu nepropaguje; stavový callback ani potvrzení odpojení nevytváří.


<a id="symbol-82b03401dd02dfe6"></a>
## `Libre3BleDriver.multiStatus`

**ID:** `SYMBOL-82b03401dd02dfe6` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:657–657`.

```dart
Libre3MultiReceiverStatus get multiStatus
```

**Účel:** Vrací poslední uložený multi status DTO.

**Vstupy a typy:** _multiStatus, inicializovaný const Idle.

**Výstup:** `Libre3MultiReceiverStatus`.

**Postup a větve:** Vrátí stejný status objekt; sám nevolá callback ani plugin.

**Vedlejší účinky:** Bez BLE nebo zápisu.

**Chyby a meze:** Status je reportovaný snapshot, nikoli ověření linky či dešifrované glukózy; některé nové DTO resetují nevyplněná pole na defaulty.

**Volající a návaznosti:** Multi updateStatus/disconnect zapisují; UI dostává také callback přímo, nikoli polling tohoto getteru.

**Čas a souběh:** Pozdější async producer může přepsat ručně nastavené Disconnected; getter nemá generační fence.

**Konkrétní ruční příklad — NOT_EXECUTED:** Nová instance a potom ruční disconnect bez úspěšného spojení.

**Očekávaný výsledek podle zdroje:** Nejdřív phase Idle, potom Disconnected; není tím prokázané dřívější connected.


<a id="symbol-1e282441ca79a569"></a>
## `Libre3BleDriver.isMultiReceiverRunning`

**ID:** `SYMBOL-1e282441ca79a569` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:661–661`.

```dart
bool get isMultiReceiverRunning
```

**Účel:** Vrátí lokální spuštěný příznak multi experimentu.

**Vstupy a typy:** _isMultiReceiverRunning začíná`false`.

**Výstup:** `bool`.

**Postup a větve:** Přímé vrácení pole, které producer drží`true` i po svém60s čekání až do cleanup.

**Vedlejší účinky:** Bez změny stavu.

**Chyby a meze:** True nerozlišuje scanning/connecting/waiting/receiving a neověřuje senzor; mimořádné neuklizené selhání může flag ponechat.

**Volající a návaznosti:** startMultiReceiverSpike a _cleanupMultiReceiver mění hodnotu.

**Čas a souběh:** Není timeout healthcheck ani společný lock více instancí; základní scan má jiný flag.

**Konkrétní ruční příklad — NOT_EXECUTED:** Multi flow dokončil své60s čekání bez automatického disconnect.

**Očekávaný výsledek podle zdroje:** Flag může zůstat `true`; Future návrat není automatický konec experimentu.


<a id="symbol-c9dd4e79cde22675"></a>
## `Libre3BleDriver.multiLog`

**ID:** `SYMBOL-c9dd4e79cde22675` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:665–665`.

```dart
List<String> get multiLog
```

**Účel:** Poskytne oddělený neměnitelný snapshot multi logu.

**Vstupy a typy:** Interní `List<String>` _multiLog.

**Výstup:** `List<String>`.

**Postup a větve:** List.unmodifiable z aktuálního obsahu.

**Vedlejší účinky:** Alokace seznamu, bez nového BLE čtení.

**Chyby a meze:** Nevrací čerstvě ověřenou glukózu; producer vypisuje diagnostické raw packet bytes z notifikací. Ty se zde nedešifrují ani nepřevádějí na GlucoseReading. Syntetické jsou kontrolní příklady této dokumentace, nikoli obecný původ notifikací.

**Volající a návaznosti:** DebugPage _startBleMultiReceiver/_disconnectBle a NFC autostart čtou join logu.

**Čas a souběh:** Jedno čtení je snapshot; další události vyžadují nové čtení, seznam nemá vlastní retenci/max.

**Konkrétní ruční příklad — NOT_EXECUTED:** UI načte log A a producer později doplní Manual disconnect.

**Očekávaný výsledek podle zdroje:** Původní snapshot zůstane A; příští čtení uvidí novou položku.


<a id="symbol-62d598c94c47fc2f"></a>
## `Libre3BleDriver.disconnectMultiReceiver`

**ID:** `SYMBOL-62d598c94c47fc2f` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1034–1046`.

```dart
Future<void> disconnectMultiReceiver() async
```

**Účel:** Zkusí uklidit multi spojení a vytvořit odpojený report.

**Vstupy a typy:** Žádné argumenty; aktuální multi log/status/subscriptions/device.

**Výstup:** `Future<void>`.

**Postup a větve:** Loguje, přidá lokální čas HH:mm:ss.SSS Manual disconnect, awaitcleanup; novému DTO dáphaseDisconnected a zachová pouze name,MAC,notificationCount.

**Vedlejší účinky:** Log, cancel subscriptions/disconnect přes helper, změna _multiStatus.

**Chyby a meze:** Pokud cleanup selže, nový DTO se nenastaví. Nevolá původní onStatusChange; neslibuje idempotentní jediný log.

**Volající a návaznosti:** DebugPage _disconnectBle a dispose unawaited; nezaměňovat se stopScanning.

**Čas a souběh:** Bez zámku/generační bariéry; dřívější multi Future může po60s znovu psát status a callbacks.

**Konkrétní ruční příklad — NOT_EXECUTED:** Předchozí stav má `phase=Receiving`, `rssi=-50`, `subscribedCount=2` a `notificationCount=7`; úklid se dokončí.

**Očekávaný výsledek podle zdroje:** Nový stav má `phase=Disconnected`, zachované jméno, MAC a `notificationCount=7`. Výchozí `connected=false`, `rssi=null`, oba počty subscriptions 0 a packet/error pole `null`; callback se v této metodě nevolá.


<a id="symbol-91b0b32de92f9230"></a>
## `Libre3BleDriver._cleanupMultiReceiver`

**ID:** `SYMBOL-91b0b32de92f9230` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1048–1058`.

```dart
Future<void> _cleanupMultiReceiver() async
```

**Účel:** Sekvenčně ruší evidované notification listenery a pointer.

**Vstupy a typy:** `List<StreamSubscription<List<int>>>` _notifSubs a _multiDevice.

**Výstup:** `Future<void>`.

**Postup a větve:** Pro každý sub awaitcancel, pak clear; pokud device existuje, await_safeDisconnect a `null`; nakonec runningfalse.

**Vedlejší účinky:** Cancel notification odběrů a pokus o BLE disconnect.

**Chyby a meze:** První cancel výjimka přeruší zbytek bez clear/device/flag reset; connectionState listener z jiné části není v _notifSubs. Bez celého finally a bez uzamčení.

**Volající a návaznosti:** disconnectMultiReceiver a unawaited connectionState callback.

**Čas a souběh:** Souběžné cleanup/producer změny seznamu nejsou serializované; _safeDisconnect chybu pohltí, ale může čekat.

**Konkrétní ruční příklad — NOT_EXECUTED:** Dva subs A,B; A.cancel vyhodí E a device není `null`.

**Očekávaný výsledek podle zdroje:** B.cancel, clear, device disconnect a runningfalse se v této cestě neprovedou.


<a id="symbol-4ac0b3d9a5da74eb"></a>
## `Libre3BleDriver._tryDeriveKey`

**ID:** `SYMBOL-4ac0b3d9a5da74eb` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1061–1097`.

```dart
Future<void> _tryDeriveKey() async
```

**Účel:** Připraví legacy derived key z uložených NFC textů, bez implementace nové autentizace.

**Vstupy a typy:** `Future<String?>` UID a patchInfo ze settings služby.

**Výstup:** `Future<void>`; případně změní _derivedKey.

**Postup a větve:** Sekvenčně čte obě hodnoty a loguje je; `null` vrací, parse helpery s `null` výsledkem vrací; jinak deriveKey přiřadí do _derivedKey a u nenull loguje keyToHex.

**Vedlejší účinky:** Storage reads přes služby, debug log UID/patch/derivedhex a lokální pole; žádný zápis nastavení nebo BLE handshake.

**Chyby a meze:** Missing/invalid větev starý _derivedKey nevynuluje. Helper kryptografie není tímto okruhem revidován; driver nemá vlastní catch ani nulování citlivého bufferu.

**Volající a návaznosti:** Základní startScanning před přihlášením scan listeneru.

**Čas a souběh:** Dvě await čtení nejsou společná atomická identity snapshot transakce; není account/server fence.

**Konkrétní ruční příklad — NOT_EXECUTED:** Dřívější _derivedKey je symbolická OLD hodnota; aktuální UID `null`.

**Očekávaný výsledek podle zdroje:** Po návratu zůstane OLD, ne nové odvození ani `null`; hasRealKey přesto zůstává podle placeholder helperu `false`.


<a id="symbol-410bc2601e88cb9d"></a>
## `Libre3BleDriver.activateSensor`

**ID:** `SYMBOL-410bc2601e88cb9d` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1100–1106`.

```dart
Future<bool> activateSensor(Uint8List nfcData) async
```

**Účel:** Odmítne rozhraním požadovanou aktivaci v tomto BLE driveru.

**Vstupy a typy:** `Uint8List` nfcData; v těle jej nečte.

**Výstup:** `Future<bool>` s `false`.

**Postup a větve:** DebugPrint unsupported a returnfalse.

**Vedlejší účinky:** Pouze debug log; neodesílá NFC/BLE příkaz.

**Chyby a meze:** Není fallbackem do Libre3NfcScanDriver a nevaliduje obsah/délku vstupu. Výrok logu není obecný přehled všech projektových NFC možností.

**Volající a návaznosti:** CgmSensorDriver interface; externí call této implementace nebyl nalezen.

**Čas a souběh:** Async bez await, bez timeru nebo změny polí.

**Konkrétní ruční příklad — NOT_EXECUTED:** Prázdný i neprázdný syntetický byte buffer.

**Očekávaný výsledek podle zdroje:** V obou případech `false`; žádná aktivace senzoru se neprovede.


<a id="symbol-6058f46b6c4f388f"></a>
## `Libre3ScanSummary`

**ID:** `SYMBOL-6058f46b6c4f388f` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1110–1138`.

```dart
class Libre3ScanSummary
```

**Účel:** Nese diagnostický souhrn jediného základního discovery pokusu.

**Vstupy a typy:** Nullable `String` deviceName/deviceId/derivedKeyHex/blePinHex/error, `int?` rssi; `int` servicesFound/characteristicsFound default0; `bool` isKeyPlaceholder defaulttrue, hasBlePin/hasSecurityChars/hasOneMinuteReading defaultfalse.

**Výstup:** Hodnotový objekt se všemi final poli; žádný automatický JSON nebo BLE stream.

**Postup a větve:** Pouze pole a constructor; _attemptConnection vyplní služby/charactery, PIN/key řetězce a nenastavuje rssi, nebo vytvoří error-only summary.

**Vedlejší účinky:** Alokace v paměti; žádný senzor, storage, dešifrování nebo veřejné logování samotným modelem.

**Chyby a meze:** Nenutí nezápornost počtů, soulad flagů/error ani formát adres/hex. PIN/key nejsou maskované v samotném DTO, přestože některé logy MAC maskují.

**Volající a návaznosti:** _attemptConnection a getter lastScanSummary; nejde o `Libre3PassiveScanResult` ani multi status.

**Čas a souběh:** Je snapshot bez času/expiry a bez vztahu k živému connectionState.

**Konkrétní ruční příklad — NOT_EXECUTED:** `Libre3ScanSummary(error: E)` se symbolickou chybou E nebo úspěšný souhrn bez argumentu `rssi`.

**Očekávaný výsledek podle zdroje:** Chybová varianta má oba počty 0, `hasBlePin`, `hasSecurityChars` a `hasOneMinuteReading` jsou `false`; `isKeyPlaceholder` zůstává `true`. V obou uvedených konstrukcích je `rssi=null`.


<a id="symbol-bd9185aa352407b3"></a>
## `Libre3ScanSummary.new`

**ID:** `SYMBOL-bd9185aa352407b3` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1111–1124`.

```dart
const Libre3ScanSummary({
    this.deviceName,
    this.deviceId,
    this.rssi,
    this.servicesFound = 0,
    this.characteristicsFound = 0,
    this.derivedKeyHex,
    this.isKeyPlaceholder = true,
    this.hasBlePin = false,
    this.blePinHex,
    this.hasSecurityChars = false,
    this.hasOneMinuteReading = false,
    this.error,
  });
```

**Rozvinutý typový kontrakt:**

```dart
const Libre3ScanSummary({String? deviceName, String? deviceId, int? rssi, int servicesFound = 0, int characteristicsFound = 0, String? derivedKeyHex, bool isKeyPlaceholder = true, bool hasBlePin = false, String? blePinHex, bool hasSecurityChars = false, bool hasOneMinuteReading = false, String? error})
```

Field-formal zdroj výše ponechává `this` parametry; rozvinutí zde doplňuje typy podle úplně přečtených polí, nikoli nový aplikační kód.

**Účel:** Vytvoří summary s explicitními nullable poli a nulovými/`false` defaulty.

**Vstupy a typy:** Volitelné named argumenty podle plné signatury; isKeyPlaceholder=`true`, dva počty0, tři ostatní boolfalse, ostatnínullable `null`.

**Výstup:** const `Libre3ScanSummary`, pokud jsou argumenty konstantní.

**Postup a větve:** Inicializační field-formals přiřadí hodnoty, bez výpočtu a odvozování dalších flagů.

**Vedlejší účinky:** Pouze konstrukce objektu.

**Chyby a meze:** Přijetí nepravdivých či protichůdných hodnot není odmítnuté; constructor nepotvrzuje odvození reálného klíče.

**Volající a návaznosti:** Success/error větev _attemptConnection.

**Čas a souběh:** Synchronní bez clock/I/O; konstantnost instance neosvědčuje správnost obsahu.

**Konkrétní ruční příklad — NOT_EXECUTED:** const `Libre3ScanSummary`(servicesFound:-1,hasBlePin:`true`,blePinHex:`null`).

**Očekávaný výsledek podle zdroje:** Objekt zachová -1 a `true`/`null` kombinaci; nevaliduje soulad a nepřipraví žádný PIN.


<a id="symbol-e3b687f5dbe780b2"></a>
## `Libre3PassiveScanResult`

**ID:** `SYMBOL-e3b687f5dbe780b2` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1141–1178`.

```dart
class Libre3PassiveScanResult
```

**Účel:** Uchová více dílčích výsledků pasivně nazvaného aktivního BLE experimentu.

**Vstupy a typy:** `List<String>` log/characteristicUuids defaultconst[]; scanCompleted/deviceFound/connected/hasOneMinuteReading/hasSecurityService boolfalse; servicesCount int0; nullable name/MAC/RSSI/errors/rawNotificationBytes.

**Výstup:** Objekt se seznamy, příznaky a getterem authRequired.

**Postup a větve:** Pole mají final reference, constructor data nekopíruje. connected označuje zaznamenané připojení: producer může mezitím již odpojit. authRequired je samostatná jednoduchá heuristika.

**Vedlejší účinky:** Model sám nemá BLE účinky; producer ale reálně plánuje scan/connect/subscribe/disconnect, název passive neznamená read-only komunikaci.

**Chyby a meze:** Seznamy mohou být mutable a sdílené; rawNotificationBytes `null` a prázdný seznam se významově liší. Není to GlucoseReading ani potvrzení výrobního autentizačního protokolu.

**Volající a návaznosti:** startPassiveScanSpike vytváří výsledky v dílčích návratech; vnější volání tohoto flow pod mobile/lib nenalezené.

**Čas a souběh:** Neobsahuje timestamp/TTL ani live subscription; staré log reference se mohou změnit pozdějším clear stejného producer seznamu.

**Konkrétní ruční příklad — NOT_EXECUTED:** Volající předá mutable log=[A] a poté původní seznam doplní B.

**Očekávaný výsledek podle zdroje:** Výsledný objekt nyní vidí A,B; final field nevytváří obrannou kopii.


<a id="symbol-31a636d9dbe711c9"></a>
## `Libre3PassiveScanResult.new`

**ID:** `SYMBOL-31a636d9dbe711c9` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1142–1157`.

```dart
const Libre3PassiveScanResult({
    this.log = const [],
    this.scanCompleted = false,
    this.deviceFound = false,
    this.deviceName,
    this.deviceMac,
    this.deviceRssi,
    this.connected = false,
    this.connectionError,
    this.servicesCount = 0,
    this.characteristicUuids = const [],
    this.hasOneMinuteReading = false,
    this.hasSecurityService = false,
    this.subscriptionError,
    this.rawNotificationBytes,
  });
```

**Rozvinutý typový kontrakt:**

```dart
const Libre3PassiveScanResult({List<String> log = const [], bool scanCompleted = false, bool deviceFound = false, String? deviceName, String? deviceMac, int? deviceRssi, bool connected = false, String? connectionError, int servicesCount = 0, List<String> characteristicUuids = const [], bool hasOneMinuteReading = false, bool hasSecurityService = false, String? subscriptionError, List<int>? rawNotificationBytes})
```

Field-formal zdroj výše ponechává `this` parametry; rozvinutí zde doplňuje typy podle úplně přečtených polí, nikoli nový aplikační kód.

**Účel:** Sestaví výsledek passive flow s konzervativními výchozími příznaky.

**Vstupy a typy:** Volitelné named field-formals; log a characteristicUuids const[], servicesCount0, pět boolfalse, nullable údaje `null`.

**Výstup:** const `Libre3PassiveScanResult` nebo běžná instance dle argumentů.

**Postup a větve:** Přímé přiřazení všech14polí, žádná validace nebo deep copy.

**Vedlejší účinky:** Pouze alokace; žádná změna subscription.

**Chyby a meze:** scanCompleted=`false` není doložené selhání: může být default návratu po nedostupném oprávnění či Already scanning. Počty a flags mohou být ručně nekonzistentní.

**Volající a návaznosti:** Dílčí return větve startPassiveScanSpike, včetně Already scanning a permission odmítnutí.

**Čas a souběh:** Synchronní; ručně dodané mutable listy si drží původní referenci.

**Konkrétní ruční příklad — NOT_EXECUTED:** const `Libre3PassiveScanResult`() bez argumentů.

**Očekávaný výsledek podle zdroje:** Prázdné defaultseznamy, všechny uvedenéboolfalse,servicesCount0,nullable údaje `null`; authRequiredfalse.


<a id="symbol-2ba835e011db6f95"></a>
## `Libre3PassiveScanResult.authRequired`

**ID:** `SYMBOL-2ba835e011db6f95` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1175–1177`.

```dart
bool get authRequired
```

**Účel:** Vypočte orientační příznak podle chyby subscription nebo chybějících bytes.

**Vstupy a typy:** `String?` subscriptionError, `bool` connected, `List<int>?` rawNotificationBytes.

**Výstup:** `bool`.

**Postup a větve:** subscriptionError != `null` \|\| (connected && rawNotificationBytes == `null`).

**Vedlejší účinky:** Bez I/O a změny výsledku.

**Chyby a meze:** EmptyString error je stále nenull; prázdný byte list není `null`. True není důkaz specifické autentizační příčiny a `false` není potvrzení dešifrované glukózy.

**Volající a návaznosti:** Getter výsledku passive experimentu; nemění BLE handshake.

**Čas a souběh:** Synchronní; connected je snapshot/historický flag, nikoli nové měření stavu.

**Konkrétní ruční příklad — NOT_EXECUTED:** Varianta A: `connected=true`, bytes `null`, chyba `null`. Varianta B: `connected=true`, bytes `[]`, chyba `null`. Varianta C: `connected=false`, chyba je prázdný řetězec.

**Očekávaný výsledek podle zdroje:** Výsledky jsou A: `true`, B: `false`, C: `true`. Vyhodnocení nerozpozná skutečnou příčinu případného selhání.


<a id="symbol-2196f6e0bec77ab4"></a>
## `Libre3MultiReceiverStatus`

**ID:** `SYMBOL-2196f6e0bec77ab4` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1181–1209`.

```dart
class Libre3MultiReceiverStatus
```

**Účel:** Nese zobrazovaný stav multi receiver vývojového experimentu.

**Vstupy a typy:** `String` phase defaultIdle; nullable name/MAC/RSSI/packetHex/packetLabel/packetLength/error; connectedfalse a notification/subscribed/fail počty0.

**Výstup:** Objekt s12final poli bez copyWith nebo serializace.

**Postup a větve:** UpdateStatus v produceru předá nový objekt a callback; disconnectMultiReceiver jej vytváří přímo bez callbacku. Chybějící argumenty obnoví své defaulty.

**Vedlejší účinky:** Samotný DTO bez BLE nebo ukládání; nezpracovává packet bytes do mmol/L.

**Chyby a meze:** connected může být jen reportovaná hodnota; nullable raw packet text není dešifrovaná glukóza. Nevaliduje phase, nezápornost ani soulad flagů/počtů.

**Volající a návaznosti:** Multi producer, getter multiStatus, DebugPage onStatusChange a disconnect.

**Čas a souběh:** Snapshot bez vlastního času; pozdější stav může přijít po manuálním odpojení z dosud běžícího Future.

**Konkrétní ruční příklad — NOT_EXECUTED:** Receiving report má count3 a packetHextext; následuje nová instance phaseWaiting bez těchto argumentů.

**Očekávaný výsledek podle zdroje:** Nový objekt má count0 a packetHexnull; nejde o merge s předchozím stavem.


<a id="symbol-e8b65eb25725a4d3"></a>
## `Libre3MultiReceiverStatus.new`

**ID:** `SYMBOL-e8b65eb25725a4d3` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:1182–1195`.

```dart
const Libre3MultiReceiverStatus({
    this.phase = 'Idle',
    this.deviceName,
    this.deviceMac,
    this.rssi,
    this.connected = false,
    this.notificationCount = 0,
    this.subscribedCount = 0,
    this.subscribeFailCount = 0,
    this.lastPacketHex,
    this.lastPacketLabel,
    this.lastPacketLength,
    this.error,
  });
```

**Rozvinutý typový kontrakt:**

```dart
const Libre3MultiReceiverStatus({String phase = 'Idle', String? deviceName, String? deviceMac, int? rssi, bool connected = false, int notificationCount = 0, int subscribedCount = 0, int subscribeFailCount = 0, String? lastPacketHex, String? lastPacketLabel, int? lastPacketLength, String? error})
```

Field-formal zdroj výše ponechává `this` parametry; rozvinutí zde doplňuje typy podle úplně přečtených polí, nikoli nový aplikační kód.

**Účel:** Sestaví jednu úplnou stavovou zprávu s vlastními defaulty.

**Vstupy a typy:** Všechny argumenty named/optional; phaseIdle, connectedfalse, notificationCount/subscribedCount/subscribeFailCount0, ostatní`null`.

**Výstup:** const `Libre3MultiReceiverStatus` pro konstantní argumenty.

**Postup a větve:** Inicializační field-formals přiřadí všechny hodnoty; neodvozují connected z názvu phase.

**Vedlejší účinky:** Jen konstrukce objektu.

**Chyby a meze:** Libovolný phase text a záporné počty projdou bez kontroly; phaseDisconnected tedy sama nevynucuje `false`, pokud caller pošle `true`.

**Volající a návaznosti:** Nová instance driveru i všechny multi reporty; manual disconnect vynecháním argumentů spoléhá na defaulty.

**Čas a souběh:** Synchronní bez timeru a bez propojení na plugin.

**Konkrétní ruční příklad — NOT_EXECUTED:** `const Libre3MultiReceiverStatus(phase: 'Disconnected', connected: true, notificationCount: -2)`.

**Očekávaný výsledek podle zdroje:** Objekt zachová `connected=true` i počet -2; konstruktor sám nekontroluje fyzické spojení ani rozsah počtu.

