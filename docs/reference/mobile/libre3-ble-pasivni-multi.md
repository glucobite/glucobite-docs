# Libre 3 BLE: pasivní a multi průchody

[Reference](../README.md) · [Souvislý výklad](../../technika/libre3-ble-pasivni-multi.md) · [První okruh: základní tok, stav a DTO](libre3-ble-zakladni-tok.md)

Tato část vlastní dvě úplná vývojová těla, jejich vnořené jednotky a mapu kontraktu třídy. První samostatně posouzený okruh se neopakuje. Příklady jsou ručně odvozené **NOT_EXECUTED**; žádná aplikace, BLE, senzor, původní test ani kryptografické ověřování se nespouštělo. Názvy a UUID jsou zdrojové kontrakty, nikoli skutečné čtené hodnoty zařízení.

## Rozcestník jednotek

- [`Libre3BleDriver`](#symbol-d5934aef4fa19d41)
- [`Libre3BleDriver.startPassiveScanSpike`](#symbol-7f302a16c6c614c2)
- [`Libre3BleDriver.startPassiveScanSpike.log`](#symbol-e99e41f0596461fa)
- [`Libre3BleDriver.startPassiveScanSpike.@listen:1`](#symbol-3e5371e3aa641341)
- [`Libre3BleDriver.startPassiveScanSpike.@listen:1.@any:1`](#symbol-03b0b396849409fc)
- [`Libre3BleDriver.startPassiveScanSpike.@onTimeout:1`](#symbol-28197503038dd46a)
- [`Libre3BleDriver.startPassiveScanSpike.@listen:2`](#symbol-b7e51d59c3d2549f)
- [`Libre3BleDriver.startPassiveScanSpike.@onTimeout:2`](#symbol-b5463c4ac3c0db7b)
- [`Libre3BleDriver.startPassiveScanSpike.@map:1`](#symbol-cccafcee4471885a)
- [`Libre3BleDriver.startPassiveScanSpike.@listen:3`](#symbol-ec8091c6d798c944)
- [`Libre3BleDriver.startPassiveScanSpike.@onTimeout:3`](#symbol-b9f94c9bb7bd480e)
- [`Libre3BleDriver.startPassiveScanSpike.@map:2`](#symbol-a035bd128a122559)
- [`Libre3BleDriver.startMultiReceiverSpike`](#symbol-7759e75636ed1bf8)
- [`Libre3BleDriver.startMultiReceiverSpike.log`](#symbol-062d0b7b73e64729)
- [`Libre3BleDriver.startMultiReceiverSpike.updateStatus`](#symbol-77aa522674c98700)
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:1`](#symbol-83a0129df2a95d5e)
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:1.@map:1`](#symbol-e34d34b65255b0e4)
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:2`](#symbol-6bf5e531fb0afe60)
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:3`](#symbol-bf3c744035d17676)
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:3.@map:1`](#symbol-5f35fd6a7607e9e7)

<a id="symbol-d5934aef4fa19d41"></a>
## `Libre3BleDriver`

**ID:** `SYMBOL-d5934aef4fa19d41` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:40–1107`.

```dart
class Libre3BleDriver extends CgmSensorDriver
```

**Účel:** Spojuje tři vývojové BLE cesty a jejich místní stav do implementace rozhraní `CgmSensorDriver`.

**Vstupy a typy:** Konstruktor přijímá `PermissionService` a `UserSettingsService`. Pole, konstanty a metody jsou podrobně rozdělené níže; nejde o nový datový zdroj účtu na serveru.

**Výstup:** Instance hlásí legacy `SensorType.libre3` a poskytuje broadcast `Stream<GlucoseReading>`, do kterého tento soubor žádné `GlucoseReading` nevkládá. Tři malé výsledkové modely jsou popsané v prvním okruhu.

**Postup a větve:** Základní scan používá jmenné prefixy a případnou aktivační adresu, pasivně nazvaný experiment filtr služby a jeden vybraný senzor, multi experiment nefiltruje scan a prochází vybrané charakteristiky. Konstanty vlastní třída: prefixy ABBOTT/FSL3/FreeStyle, UUID služby a patnáctisekundový timeout základního scanu. Jednotlivá pole a vazby na všechna těla jsou mapována v této kartě a odkázané první části.

**Vedlejší účinky:** Třída sama při konstrukci pouze alokuje stav. Volání metod mohou žádat oprávnění, číst nastavení, měnit globální scan, připojovat a odpojovat GATT, zapínat notifications a zapisovat diagnostické logy. Jde o aktivní rádiové operace navzdory slovu passive.

**Chyby a meze:** Nemá společný dispose, zámek všech tří větví, zaručený atomický úklid ani dekódování měření. Některé diagnostické hodnoty zůstávají v paměti či logu; dokumentátor žádné skutečné hodnoty nečetl. Staré komentáře o již potvrzeném experimentu nejsou důkaz nynější funkčnosti nebo nasazení.

**Volající a návaznosti:** SensorRegistry může tuto implementaci vrátit pro Libre 3 i TODO větev Libre 2 Plus; konkrétní debug volající spouští multi cestu. První okruh vlastní konstruktor, základní scan, stavové gettery, úklid a DTO; druhý okruh dvě velká těla a jejich callbacky.

**Čas a souběh:** Oddělené flagy a seznamy jsou stav jedné instance, pluginové start/stop pracuje globálně. Tato karta je složený kontrakt polí a metod s odkazy na první již nezávisle přečtený okruh; nepřepisuje jeho 31 samostatných recenzí ani nezaručuje izolaci dvou instancí.

**Konkrétní příklad — NOT_EXECUTED:** Dvě instance driveru jsou vytvořené se stejnými službami.

**Očekávaný výsledek podle zdroje:** Mají vlastní flagy a logy, ale používají globální BLE scan. Není tím zaručeno, že spuštění druhé instance nenaruší scan první.

### Pole a konstanty pod vlastníkem třídy

| Pole nebo konstanta | Typ a počáteční stav | Vlastní účel a návaznost |
|---|---|---|
| `_permissionService`, `_settingsService` | `PermissionService`, `UserSettingsService`, `final` reference | Oprávnění všech scan cest; UID/patch čte legacy základní větev |
| `_knownPrefixes` | Konstantní `List<String>` ABBOTT/FSL3/FreeStyle | Basic a passive používají startsWith; multi má vlastní contains podmínku |
| `_libre3ServiceUuid` | Konstantní `String` UUID služby | Používá se v pasivním scan filtru; komentář unused sám nepopisuje skutečné použití |
| `_scanTimeout` | `Duration(seconds: 15)` | Jen základní scan; ostatní flow mají vlastní doby |
| `_glucoseController` | Broadcast `StreamController<GlucoseReading>` | Pouhý stream; soubor do něj nevkládá měření a nezavírá jej |
| `_scanSub`, `_connectedDevice`, `_isScanning` | `StreamSubscription<List<ScanResult>>?`, `BluetoothDevice?`, `bool` původně `false` | Prostředky pouze základní větve a jejího stopu |
| `_derivedKey`, `_blePin`, `_bleAddress` | `Uint8List?`, `Uint8List?`, `String?` | Legacy odvození a místní aktivační data, nikoli hotový handshake |
| `_lastScanSummary` | `Libre3ScanSummary?`, původně `null` | Poslední základní discovery nebo chyba |
| `_passiveScanLog`, `_isPassiveScanning` | `List<String>` původně prázdný, `bool` původně `false` | Vlastní pasivní flow; jeho device a odběry jsou lokální |
| `_multiStatus`, `_isMultiReceiverRunning`, `_multiLog` | `Libre3MultiReceiverStatus` Idle, `bool` původně `false`, prázdný `List<String>` | Stav a text multi větve; nový DTO se neslučuje automaticky |
| `_notifSubs`, `_multiDevice` | `List<StreamSubscription<List<int>>>`, `BluetoothDevice?` původně `null` | Jen evidované multi hodnotové listenery a device; connectionState listener do seznamu nepatří |

### Mapa samostatných jednotek a modelů

Třída má v tomto členění 43 jednotek uvnitř těla včetně vnořených callbacků. Samostatné modely pod třídou tvoří dalších sedm jednotek souboru. Následující odkazy určují jejich skutečné vlastníky; nejde o nové přezkoumání prvních karet.

- [`Libre3BleDriver.new`](libre3-ble-zakladni-tok.md#symbol-c6a35b03355aaeb9) — první okruh.
- [`Libre3BleDriver.hasRealKey`](libre3-ble-zakladni-tok.md#symbol-f27aa47e5e06cb6a) — první okruh.
- [`Libre3BleDriver.hasBlePin`](libre3-ble-zakladni-tok.md#symbol-f5552668d4374d50) — první okruh.
- [`Libre3BleDriver.lastScanSummary`](libre3-ble-zakladni-tok.md#symbol-cd844b338f3f5d70) — první okruh.
- [`Libre3BleDriver.type`](libre3-ble-zakladni-tok.md#symbol-05b2978b410e475e) — první okruh.
- [`Libre3BleDriver.glucoseStream`](libre3-ble-zakladni-tok.md#symbol-e6087c688eefbc80) — první okruh.
- [`Libre3BleDriver.setActivationData`](libre3-ble-zakladni-tok.md#symbol-3245f1d9f4a30bb2) — první okruh.
- [`Libre3BleDriver.startScanning`](libre3-ble-zakladni-tok.md#symbol-5c09c879adec4a8f) — první okruh.
- [`Libre3BleDriver.startScanning.@listen:1`](libre3-ble-zakladni-tok.md#symbol-49a16f7971d50c97) — první okruh.
- [`Libre3BleDriver.startScanning.@listen:1.@any:1`](libre3-ble-zakladni-tok.md#symbol-ee48043e0f778197) — první okruh.
- [`Libre3BleDriver.startScanning.@onError:1`](libre3-ble-zakladni-tok.md#symbol-1277533d1238601f) — první okruh.
- [`Libre3BleDriver._attemptConnection`](libre3-ble-zakladni-tok.md#symbol-e022141ee422711a) — první okruh.
- [`Libre3BleDriver._attemptConnection.@map:1`](libre3-ble-zakladni-tok.md#symbol-2580929135d55ff4) — první okruh.
- [`Libre3BleDriver.stopScanning`](libre3-ble-zakladni-tok.md#symbol-0c6fa3851645aaff) — první okruh.
- [`Libre3BleDriver.passiveScanLog`](libre3-ble-zakladni-tok.md#symbol-26c63905ee25eaad) — první okruh.
- [`Libre3BleDriver.isPassiveScanning`](libre3-ble-zakladni-tok.md#symbol-979769164ad6a2ca) — první okruh.
- [`Libre3BleDriver._safeDisconnect`](libre3-ble-zakladni-tok.md#symbol-6cd0c6068d260779) — první okruh.
- [`Libre3BleDriver.multiStatus`](libre3-ble-zakladni-tok.md#symbol-82b03401dd02dfe6) — první okruh.
- [`Libre3BleDriver.isMultiReceiverRunning`](libre3-ble-zakladni-tok.md#symbol-1e282441ca79a569) — první okruh.
- [`Libre3BleDriver.multiLog`](libre3-ble-zakladni-tok.md#symbol-c9dd4e79cde22675) — první okruh.
- [`Libre3BleDriver.disconnectMultiReceiver`](libre3-ble-zakladni-tok.md#symbol-62d598c94c47fc2f) — první okruh.
- [`Libre3BleDriver._cleanupMultiReceiver`](libre3-ble-zakladni-tok.md#symbol-91b0b32de92f9230) — první okruh.
- [`Libre3BleDriver._tryDeriveKey`](libre3-ble-zakladni-tok.md#symbol-4ac0b3d9a5da74eb) — první okruh.
- [`Libre3BleDriver.activateSensor`](libre3-ble-zakladni-tok.md#symbol-410bc2601e88cb9d) — první okruh.
- [`Libre3ScanSummary`](libre3-ble-zakladni-tok.md#symbol-6058f46b6c4f388f) — první okruh.
- [`Libre3ScanSummary.new`](libre3-ble-zakladni-tok.md#symbol-bd9185aa352407b3) — první okruh.
- [`Libre3PassiveScanResult`](libre3-ble-zakladni-tok.md#symbol-e3b687f5dbe780b2) — první okruh.
- [`Libre3PassiveScanResult.new`](libre3-ble-zakladni-tok.md#symbol-31a636d9dbe711c9) — první okruh.
- [`Libre3PassiveScanResult.authRequired`](libre3-ble-zakladni-tok.md#symbol-2ba835e011db6f95) — první okruh.
- [`Libre3MultiReceiverStatus`](libre3-ble-zakladni-tok.md#symbol-2196f6e0bec77ab4) — první okruh.
- [`Libre3MultiReceiverStatus.new`](libre3-ble-zakladni-tok.md#symbol-e8b65eb25725a4d3) — první okruh.
- [`Libre3BleDriver.startPassiveScanSpike`](#symbol-7f302a16c6c614c2) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.log`](#symbol-e99e41f0596461fa) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@listen:1`](#symbol-3e5371e3aa641341) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@listen:1.@any:1`](#symbol-03b0b396849409fc) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@onTimeout:1`](#symbol-28197503038dd46a) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@listen:2`](#symbol-b7e51d59c3d2549f) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@onTimeout:2`](#symbol-b5463c4ac3c0db7b) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@map:1`](#symbol-cccafcee4471885a) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@listen:3`](#symbol-ec8091c6d798c944) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@onTimeout:3`](#symbol-b9f94c9bb7bd480e) — tato část.
- [`Libre3BleDriver.startPassiveScanSpike.@map:2`](#symbol-a035bd128a122559) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike`](#symbol-7759e75636ed1bf8) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike.log`](#symbol-062d0b7b73e64729) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike.updateStatus`](#symbol-77aa522674c98700) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:1`](#symbol-83a0129df2a95d5e) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:1.@map:1`](#symbol-e34d34b65255b0e4) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:2`](#symbol-6bf5e531fb0afe60) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:3`](#symbol-bf3c744035d17676) — tato část.
- [`Libre3BleDriver.startMultiReceiverSpike.@listen:3.@map:1`](#symbol-5f35fd6a7607e9e7) — tato část.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-7f302a16c6c614c2"></a>
## `Libre3BleDriver.startPassiveScanSpike`

**ID:** `SYMBOL-7f302a16c6c614c2` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:326–643`.

```dart
Future<Libre3PassiveScanResult> startPassiveScanSpike({
    String? targetAddress,
  }) async
```

**Účel:** Provede vývojový pokus o scan, připojení a odběr prvních syrových dat bez bezpečnostního handshake.

**Vstupy a typy:** Volitelný `String?` `targetAddress`; `null` znamená výběr názvem v rámci UUID filtrovaného scanu, nenulová hodnota vyžaduje přesnou shodu adresy bez ohledu na velikost písmen. Závisí na službě oprávnění, adaptéru a pluginu.

**Výstup:** `Future<Libre3PassiveScanResult>`. Výsledek rozlišuje dosažené kroky, počty, hlavní `subscriptionError` a první OneMinute bytes; nejde o `GlucoseReading`. Pole `connected` může popisovat úspěšné dřívější připojení i po následném odpojení.

**Postup a větve:** Při již spuštěné větvi vrátí výchozí DTO s logem Already scanning. Jinak nastaví flag a vymaže log. Odmítnutí oprávnění či vypnutý adaptér vrátí výchozí příznaky a zprávu jen v logu. Zaregistruje scan listener, zavolá `startScan` s filtrem služby a timeoutem 20 s, poté čeká nejvýš 20 s na vlastní completer; chyba startu se pouze zaloguje. Zastaví globální scan a zruší lokální listener. Bez kandidáta vrací `scanCompleted`=`true` a `deviceFound`=`false`. Pro kandidáta zkusí connect s timeoutem 15 s a autoConnect=`false`; samostatně zpracuje connect a discovery chybu. Projde služby, sbírá všechna UUID a poslední výskyt OneMinute, PatchStatus a SecurityCommands prefixu. Na OneMinute zavolá `setNotifyValue(true)`, teprve potom naslouchá prvnímu eventu nejvýš 10 s; timeout vrací prázdný seznam. Vnitřní finally zruší tento odběr. U PatchStatus postup obdobně čeká 5 s; jeho bytes pouze loguje. Nakonec best effort odpojí, shodí flag a vrátí DTO.

**Vedlejší účinky:** Aktivní scan, GATT připojení/discovery, pokusy o zápis nastavení notifications, příjem a hex výpis dat, lokální seznam a výsledková data. Poskytovaný log může sdílet stejný mutable seznam s budoucím průchodem.

**Chyby a meze:** Chybí finally kolem celé operace. Selhání permission await, scan stop/cancel nebo jiné nepokryté místo může nechat flag nebo prostředky neuklizené. OneMinute catch zahrnuje i chybu listeneru, čekání či jeho cancel; log o potvrzené nutnosti autentizace proto přeceňuje zjištěnou příčinu. Chyba PatchStatus se pouze loguje a nenastaví hlavní `subscriptionError`. První prázdný event i timeout mohou dát bytes=[], takže authRequired může být `false` bez měření. Nepřevádí data na glukózu, netestuje šifrování a výrok logu o AES není zde provedené rozpoznání formátu.

**Volající a návaznosti:** Veřejná metoda bez nalezeného externího volání pod mobile/lib. Používá vlastní callbacky, `_safeDisconnect` a DTO/getter authRequired z první části; není totožná se `startScanning` ani `startMultiReceiverSpike`.

**Čas a souběh:** Doby 20/15/10/5 s jsou dílčí parametry a čekání, nikoli celkový časový limit; notify setup a discovery mají vlastní dependency kontrakt. Lokální flag brání běžnému opakování této větve v jedné instanci. Globální scan může kolidovat s ostatními větvemi a základní `stopScanning` nemá její lokální device či notification listenery.

**Konkrétní příklad — NOT_EXECUTED:** První OneMinute event je prázdný seznam; notify setup, cancel i ostatní větve proběhnou bez chyby.

**Očekávaný výsledek podle zdroje:** První bytes budou [], nikoli `null`. Výsledek může mít `connected`=`true` a authRequired=`false`, přesto není přítomná glukózová hodnota.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-e99e41f0596461fa"></a>
## `Libre3BleDriver.startPassiveScanSpike.log`

**ID:** `SYMBOL-e99e41f0596461fa` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:335–340`.

```dart
void log(String msg)
```

**Účel:** Přidá jednu diagnostickou zprávu do pasivního logu a debug výstupu.

**Vstupy a typy:** `String` msg a uzavřený `_passiveScanLog`; čas bere z místního `DateTime.now()`.

**Výstup:** `void`; položka [HH:mm:ss.SSS] zpráva v seznamu a samostatný debugPrint s prefixem Libre3Passive.

**Postup a větve:** Převede nynější čas do ISO textu, vezme znaky 11 až 22, složí položku, přidá ji do seznamu a vypíše samotnou zprávu s názvem větve.

**Vedlejší účinky:** Zvětšuje log a zapisuje debug výstup.

**Chyby a meze:** Neprovádí další maskování zprávy, neomezuje počet položek a nejde o auditní čas s datem nebo zónou.

**Volající a návaznosti:** Lokální helper volaný z různých větví `startPassiveScanSpike`; getter passiveScanLog vrací vlastní snapshot, ale výsledkové DTO může držet původní seznam.

**Čas a souběh:** Čas je okamžik logování, nikoli čas měření. Další start seznam clear vymaže a může změnit i starý výsledek, který jej sdílí.

**Konkrétní příklad — NOT_EXECUTED:** Lokální helper dostane pouze syntetickou zprávu DEMO.

**Očekávaný výsledek podle zdroje:** Do seznamu přibude [HH:mm:ss.SSS] DEMO podle okamžiku logování a do debug výstupu zpráva s prefixem Libre3Passive. Není to čas měření.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-3e5371e3aa641341"></a>
## `Libre3BleDriver.startPassiveScanSpike.@listen:1`

**ID:** `SYMBOL-3e5371e3aa641341` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:373–401`.

```dart
(results)
```

**Odvozený typ callbacku:** `void Function(List<ScanResult> results)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Vybere první odpovídající zařízení a dokončí scan completer.

**Vstupy a typy:** `List<ScanResult>`; uzavřené `String?` `targetAddress`, nalezené zařízení, RSSI, jméno a `Completer<void>`.

**Výstup:** `void`; případně naplní tři lokální hodnoty a dokončí completer.

**Postup a větve:** Každý výsledek zaloguje s maskovanou adresou. Při zadané adrese porovná pouze adresu bez ohledu na velikost písmen. Bez adresy použije prefixový predikát nebo libovolný neprázdný název. Jen pokud dosud zařízení nenašel, uloží první shodu a dokončí dosud nedokončený completer. Další výsledky nadále projde, ale volbu nemění.

**Vedlejší účinky:** Diagnostické logy, změna lokálních referencí a dokončení čekání.

**Chyby a meze:** Bez cíle projde i jiné neprázdné jméno; prázdný název neprojde jen díky UUID filtru. Nalezená reklama sama neověřuje výrobce nebo schopnost autentizace. Listener nemá vlastní onError obsluhu.

**Volající a návaznosti:** FlutterBluePlus.onScanResults uvnitř pasivní metody; prefixový callback je samostatná jednotka.

**Čas a souběh:** První shoda vyhrává podle pořadí doručených seznamů. Callback nezastaví scan sám; stop/cancel provede pokračující metoda.

**Konkrétní příklad — NOT_EXECUTED:** Bez `targetAddress` přijde přes UUID filtrovaný scan výsledek s názvem Other a potom druhý kandidát.

**Očekávaný výsledek podle zdroje:** První neprázdný název projde přes name.isNotEmpty a zůstane vybraný; druhý kandidát jej nenahradí. Prázdný název by jen díky filtru neprošel.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-03b0b396849409fc"></a>
## `Libre3BleDriver.startPassiveScanSpike.@listen:1.@any:1`

**ID:** `SYMBOL-03b0b396849409fc` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:389–389`.

```dart
(p) => name.toUpperCase().startsWith(p.toUpperCase())
```

**Odvozený typ callbacku:** `bool Function(String p)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Porovná jeden známý jmenný prefix v pasivním listeneru.

**Vstupy a typy:** `String` p z _knownPrefixes a vnější `String` name.

**Výstup:** `bool`.

**Postup a větve:** Oba řetězce převede na velká písmena a vrátí name.startsWith(p).

**Vedlejší účinky:** Bez I/O a změny stavu.

**Chyby a meze:** Výsledek `false` nemusí znamenat odmítnutí kandidáta: vnější podmínka ještě používá name.isNotEmpty.

**Volající a návaznosti:** _knownPrefixes.any v pasivním scan listeneru. Výraz je stejný jako jiný callback základního scanu, ale má jiného vlastníka a stabilní ID.

**Čas a souběh:** Synchronní predikát; any skončí při první shodě.

**Konkrétní příklad — NOT_EXECUTED:** Prefix p je FSL3 a name je Other.

**Očekávaný výsledek podle zdroje:** Samotný predikát vrátí `false`. Vnější listener přesto může Other přijmout druhou částí OR, protože název není prázdný.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-28197503038dd46a"></a>
## `Libre3BleDriver.startPassiveScanSpike.@onTimeout:1`

**ID:** `SYMBOL-28197503038dd46a` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:417–419`.

```dart
()
```

**Odvozený typ callbacku:** `void Function()`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Zaznamená vypršení čekání na nalezený senzor.

**Vstupy a typy:** Žádné argumenty; zachycený lokální log helper.

**Výstup:** `void` pro timeout `Future<void>`; původní completer sám nedokončuje.

**Postup a větve:** Zapíše, že během dvacetisekundového čekání nebylo nalezené zařízení.

**Vedlejší účinky:** Jeden log, bez změny scanu, flagu nebo nalezené reference.

**Chyby a meze:** Neposkytuje potvrzení fyzického zastavení ani sám nevyvolává řízenou reconnect větev. Po callbacku musí pokračovat hlavní stop/cancel cesta.

**Volající a návaznosti:** onTimeout pro scanCompleter.future.timeout v pasivním flow.

**Čas a souběh:** Je navázán na vlastní čekání 20 s zahájené až po návratu `startScan` setupu; nejde o callback pluginového timeru.

**Konkrétní příklad — NOT_EXECUTED:** Vlastní scan completer se během 20 s nedokončí.

**Očekávaný výsledek podle zdroje:** Callback pouze zaloguje timeout a sám nezastaví plugin ani nezruší listener. Stop a cancel jsou teprve následující příkazy hlavní metody.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-b7e51d59c3d2549f"></a>
## `Libre3BleDriver.startPassiveScanSpike.@listen:2`

**ID:** `SYMBOL-b7e51d59c3d2549f` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:533–537`.

```dart
(value)
```

**Odvozený typ callbacku:** `void Function(List<int> value)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Předá první událost OneMinute streamu čekajícímu completeru.

**Vstupy a typy:** `List<int>` value z `onValueReceived` a lokální `Completer<List<int>>`.

**Výstup:** `void`; první událost dokončí completer předaným seznamem.

**Postup a větve:** Zkontroluje isCompleted; pokud je `false`, zavolá complete(value). Další eventy ignoruje.

**Vedlejší účinky:** Dokončení čekání, reference na obdržené bytes bez obranné kopie.

**Chyby a meze:** Přijme i prázdný seznam. Nevaliduje délku, čas, hodnotu nebo kryptografii. Lokálně přečtený pluginový getter předává také odpovědi read(), nikoli pouze notifications.

**Volající a návaznosti:** Listener OneMinute po `setNotifyValue(true)`; jeho odběr ruší vnější finally.

**Čas a souběh:** Vítězí první event, ne první neprázdný či validní packet. Událost mezi notify setupem a registrací tohoto listeneru tento callback nezachytí.

**Konkrétní příklad — NOT_EXECUTED:** OneMinute listener postupně obdrží [] a potom syntetické [1].

**Očekávaný výsledek podle zdroje:** Completer zachová první [] a druhý event ignoruje. Metoda nečeká na první neprázdný paket.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-b5463c4ac3c0db7b"></a>
## `Libre3BleDriver.startPassiveScanSpike.@onTimeout:2`

**ID:** `SYMBOL-b5463c4ac3c0db7b` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:542–545`.

```dart
()
```

**Odvozený typ callbacku:** `List<int> Function()`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Ukončí čekání na OneMinute event prázdným výsledkem.

**Vstupy a typy:** Žádné argumenty; lokální log.

**Výstup:** `List<int>`, nově vytvořený prázdný seznam.

**Postup a větve:** Zaloguje chybějící event do 10 s a vrátí `<int>[]`.

**Vedlejší účinky:** Log a alokace prázdného seznamu.

**Chyby a meze:** Nevyhodí TimeoutException a nenastaví `subscriptionError`. Samotné prázdné bytes proto nelze číst jako úspěšné měření ani jako potvrzenou autentizační chybu.

**Volající a návaznosti:** onTimeout pro notifCompleter.future.timeout v OneMinute větvi.

**Čas a souběh:** Desetisekundové čekání začíná až po setNotifyValue a registraci listeneru; vnější finally následně zkouší cancel.

**Konkrétní příklad — NOT_EXECUTED:** Do 10 s nepřijde žádná OneMinute hodnota.

**Očekávaný výsledek podle zdroje:** Callback vrátí [], zaloguje chybějící event a sám nenastaví `subscriptionError`. Následuje cancel v okolním finally.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-cccafcee4471885a"></a>
## `Libre3BleDriver.startPassiveScanSpike.@map:1`

**ID:** `SYMBOL-cccafcee4471885a` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:550–550`.

```dart
(b) => b.toRadixString(16).padLeft(2, '0')
```

**Odvozený typ callbacku:** `String Function(int b)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Převede jednu syrovou OneMinute hodnotu na hex text.

**Vstupy a typy:** `int` b z `List<int>` přijaté události.

**Výstup:** `String`.

**Postup a větve:** Použije b.toRadixString(16).padLeft(2, '0'); vnější join spojuje položky mezerou.

**Vedlejší účinky:** Samotný převod bez I/O; výsledný řetězec následně loguje caller.

**Chyby a meze:** Minimální šířka dva není validace rozsahu bajtu ani dešifrování. Nepoužívá se pro výpočet mmol/L nebo maskování.

**Volající a návaznosti:** Map nad neprázdnými prvními OneMinute bytes.

**Čas a souběh:** Synchronní převod jedné položky, nemění vstupní seznam.

**Konkrétní příklad — NOT_EXECUTED:** Formatter dostane pouze syntetické hodnoty 0 a 15.

**Očekávaný výsledek podle zdroje:** Výsledky jsou 00 a 0f; vnější join je spojí na 00 0f. Jde o text bajtů, nikoli mmol/L.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-ec8091c6d798c944"></a>
## `Libre3BleDriver.startPassiveScanSpike.@listen:3`

**ID:** `SYMBOL-ec8091c6d798c944` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:578–582`.

```dart
(value)
```

**Odvozený typ callbacku:** `void Function(List<int> value)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Zachytí první událost PatchStatus odděleně od hlavních OneMinute dat.

**Vstupy a typy:** `List<int>` value a vlastní statusCompleter.

**Výstup:** `void`.

**Postup a větve:** Dokončí dosud nedokončený completer první předanou hodnotou včetně prázdného seznamu.

**Vedlejší účinky:** Změní pouze čekání PatchStatus a předá referenci na seznam.

**Chyby a meze:** Nevyplňuje vracené `rawNotificationBytes`, které patří OneMinute. Nevaliduje ani nedekóduje stav senzoru.

**Volající a návaznosti:** `onValueReceived` listener pro PatchStatus po zapnutí notifications; zrušení ve vlastním finally.

**Čas a souběh:** První event vyhraje; poslednější ani větší packet se do stejného completeru nepřepíše.

**Konkrétní příklad — NOT_EXECUTED:** OneMinute bytes jsou [], ale PatchStatus následně obdrží syntetické [1].

**Očekávaný výsledek podle zdroje:** PatchStatus completer předá [1] své větvi pro log; hlavní `rawNotificationBytes` zůstane [] z OneMinute.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-b9f94c9bb7bd480e"></a>
## `Libre3BleDriver.startPassiveScanSpike.@onTimeout:3`

**ID:** `SYMBOL-b9f94c9bb7bd480e` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:587–587`.

```dart
() => <int>[]
```

**Odvozený typ callbacku:** `List<int> Function()`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Nahradí chybějící PatchStatus event prázdným seznamem.

**Vstupy a typy:** Žádné argumenty.

**Výstup:** `List<int>`, nový prázdný seznam.

**Postup a větve:** Výrazový callback vrátí `<int>[]`. Další zprávu o prázdném výsledku vytváří pokračující caller.

**Vedlejší účinky:** Jen alokace seznamu; tento callback sám neloguje.

**Chyby a meze:** Nezmění `subscriptionError` ani hlavní OneMinute bytes; timeout není důkaz autentizačního problému.

**Volající a návaznosti:** onTimeout pro statusCompleter.future.timeout v PatchStatus větvi.

**Čas a souběh:** Čekání trvá podle této větve nejvýš 5 s po setupu odběru; cancel provádí okolní finally.

**Konkrétní příklad — NOT_EXECUTED:** PatchStatus neposkytne event do 5 s.

**Očekávaný výsledek podle zdroje:** Výraz vrátí [] bez vlastního logu; zprávu o chybějícím packetu zapíše caller. Hlavní `subscriptionError` se touto větví nemění.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-a035bd128a122559"></a>
## `Libre3BleDriver.startPassiveScanSpike.@map:2`

**ID:** `SYMBOL-a035bd128a122559` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:591–591`.

```dart
(b) => b.toRadixString(16).padLeft(2, '0')
```

**Odvozený typ callbacku:** `String Function(int b)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Připraví hex výpis jednoho PatchStatus prvku.

**Vstupy a typy:** `int` b ze statusBytes.

**Výstup:** `String`.

**Postup a větve:** toRadixString(16).padLeft(2, '0'); vnější join vloží mezery.

**Vedlejší účinky:** Bez vlastního I/O; caller vypíše zprávu s délkou a hex obsahem.

**Chyby a meze:** Neinterpretovaný výpis dat, nikoli glukóza, autentizace nebo maskování. Stejný výraz na jiném místě není totožná callable identita.

**Volající a návaznosti:** Map v neprázdné PatchStatus větvi; jiný callback než OneMinute formatter.

**Čas a souběh:** Synchronní převod, bez změny hlavního výsledku pasivní metody.

**Konkrétní příklad — NOT_EXECUTED:** Formatter PatchStatus dostane pouze syntetické hodnoty 1 a 255.

**Očekávaný výsledek podle zdroje:** Vrátí 01 a ff; caller vypíše 01 ff do patch diagnostiky, nikoli do pole hlavních OneMinute bytes.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-7759e75636ed1bf8"></a>
## `Libre3BleDriver.startMultiReceiverSpike`

**ID:** `SYMBOL-7759e75636ed1bf8` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:680–1031`.

```dart
Future<void> startMultiReceiverSpike({
    String? targetAddress,
    void Function(Libre3MultiReceiverStatus)? onStatusChange,
  }) async
```

**Účel:** Provede vývojové připojení dalšího přijímače a diagnostický odběr vybraných charakteristik.

**Vstupy a typy:** `String?` `targetAddress` a volitelný `void Function(Libre3MultiReceiverStatus)?` `onStatusChange`. Bez cíle hledá jména obsahující LIBRE, ABBOTT, FSL nebo FREESTYLE; s cílem vyžaduje pouze přesnou adresu bez ohledu na velikost písmen.

**Výstup:** `Future<void>`; průběžně nahrazuje místní status a synchronně volá callback. Návrat po čekání neodpojuje senzor a neznamená konec odběrů. Žádný `GlucoseReading` se nevkládá.

**Postup a větve:** Při running flagu vrátí bez akce. Jinak nastaví flag, vymaže log a ohlásí Checking permissions. Odmítnutí oprávnění či vypnutý adaptér normálně hlásí Failed, shodí flag a skončí. Registruje scan listener, spustí nefiltrovaný scan s timeoutem 30 s a chybu setupu jen zaloguje. Pak vždy čeká dalších 30 s pomocí delayed, zastaví scan a zruší listener. Bez kandidáta hlásí Failed. Prvního kandidáta připojí s timeoutem 15 s a autoConnect=`false`; uloží multi pointer. Registruje neukládaný `connectionState` listener a zkusí discovery; při jeho chybě best effort odpojí a hlásí Failed. Vybere známé UUID prefixy do mapy, kde poslední charakteristika stejného prefixu nahradí předchozí. Z vybrané mapy zkouší setNotifyValue jen u notify/indicate položek a eviduje listenery do `_notifSubs`. Potom hlásí Waiting, čeká celých 60 s a vypíše závěr. Závěrečný stav je Receiving při count>0, jinak Connected (no data); vždy předá `connected`=`true` a nechá spojení/flag běžet pro ruční odpojení.

**Vedlejší účinky:** Globální BLE scan, scan a connection listenery, GATT připojení/discovery a zapnutí odběru, status callbacky a logy obsahující diagnostické pakety.

**Chyby a meze:** Nemá finally celé operace ani generační token, který by ukončil starý producer po ručním disconnect. Chyba callbacku může přerušit postup po zápisu statusu; některé flagy tak nemusí být resetované. Komentář a log ALL neznamenají všechny objevené charakteristiky: vybírá nejvýš jednu pro každý z deseti známých prefixů a bez notify/indicate je přeskočí. Počty odběrů nejsou počet glukózových měření. Waiting report může obnovit výchozí count=0, i když event již přišel; závěrečný `lastPacketHex` nese celý formátovaný msg, zatímco event report nese jen hex. Žádná autentizace, validace nebo dešifrování zde neprobíhá.

**Volající a návaznosti:** DebugPage spouští ručně tlačítkem Connect a také po vhodném NFC výsledku. UI čte multiLog a callback; Disconnect/dispose používají úklid z první části. Route debug je mimo kDebugMode přesměrovaná.

**Čas a souběh:** Pluginový `startScan` pouze připraví scan a timer; zde má metoda navíc explicitní 30s čekání. Po všech subscribe pokusech má další pevné 60s čekání, nikoli čekání do prvního packetu. `scanDone` completer se může dokončit, ale jeho future se nikdy neawaituje. Starý delayed producer může přepsat Disconnected novým `connected`=`true` reportem. Celkové trvání zahrnuje ještě oprávnění, connect, discovery a subscribe setup; nejde o souhrnný limit 90 s.

**Konkrétní příklad — NOT_EXECUTED:** Multi metoda je v pevném 60s čekání a mezitím proběhne ruční disconnect.

**Očekávaný výsledek podle zdroje:** Úklid může spojení uzavřít, ale starý producer bez generačního tokenu později znovu předá `connected`=`true` report. Závěrečný status proto sám není nové ověření linky.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-062d0b7b73e64729"></a>
## `Libre3BleDriver.startMultiReceiverSpike.log`

**ID:** `SYMBOL-062d0b7b73e64729` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:688–692`.

```dart
void log(String msg)
```

**Účel:** Zaznamená jednu zprávu multi experimentu.

**Vstupy a typy:** `String` msg a uzavřený seznam `_multiLog`.

**Výstup:** `void`; časově označená položka v seznamu a debugPrint s prefixem Libre3Multi.

**Postup a větve:** Vezme místní ISO čas substringem 11–22, přidá [HH:mm:ss.SSS] a zprávu a vytiskne ji odděleně do debug výstupu.

**Vedlejší účinky:** Přidání do logu a debug výpis; getter multiLog poskytuje vlastní snapshot.

**Chyby a meze:** Žádná dodatečná redakce, limit délky či retence. Formát bez data a zóny není univerzální časová evidence měření.

**Volající a návaznosti:** Lokální helper hlavní metody a jejích callbacků.

**Čas a souběh:** Čas odpovídá vytvoření zprávy. Starší getter snapshot se automaticky neaktualizuje; nová metoda log clear vyprázdní interní seznam.

**Konkrétní příklad — NOT_EXECUTED:** Multi log helper dostane syntetickou zprávu DEMO; UI už drží starý snapshot seznamu.

**Očekávaný výsledek podle zdroje:** Interní log dostane časově označenou zprávu, ale starý getter snapshot se nezmění. UI musí log znovu načíst.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-77aa522674c98700"></a>
## `Libre3BleDriver.startMultiReceiverSpike.updateStatus`

**ID:** `SYMBOL-77aa522674c98700` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:694–697`.

```dart
void updateStatus(Libre3MultiReceiverStatus s)
```

**Účel:** Uloží nový stav a předá jej volitelnému volajícímu.

**Vstupy a typy:** `Libre3MultiReceiverStatus` s a uzavřený callback `onStatusChange`.

**Výstup:** `void`.

**Postup a větve:** Nejprve přiřadí `_multiStatus`=s, potom synchronně zavolá `onStatusChange`?.call(s). Neslučuje s předchozím DTO.

**Vedlejší účinky:** Změna lokálního slotu a případné vedlejší účinky callbacku, například setState v debug UI.

**Chyby a meze:** Chyba callbacku není zachycená. Stav se už uloží, ale navazující část hlavní metody se nemusí provést. Výchozí pole každého nového DTO mohou nahradit stará data.

**Volající a návaznosti:** Všechny reporty hlavního multi flow a jeho dvou stavových callbacků; ruční disconnect z první části tento helper nevolá.

**Čas a souběh:** Synchronní pořadí zápis→callback. Neobsahuje frontu, debounce, generační bariéru ani vlastní stream.

**Konkrétní příklad — NOT_EXECUTED:** `onStatusChange` vyhodí symbolickou chybu E při reportu Checking permissions.

**Očekávaný výsledek podle zdroje:** `_multiStatus` už obsahuje předaný DTO, ale další příkazy se nemusí vykonat. Bez celkového finally může running flag zůstat `true`.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-83a0129df2a95d5e"></a>
## `Libre3BleDriver.startMultiReceiverSpike.@listen:1`

**ID:** `SYMBOL-83a0129df2a95d5e` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:737–786`.

```dart
(results)
```

**Odvozený typ callbacku:** `void Function(List<ScanResult> results)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Zaloguje nová zařízení a vybere prvního multi kandidáta.

**Vstupy a typy:** `List<ScanResult>`, `String?` `targetAddress`, `Set<String>` `seenMacs` a lokální nalezený device/RSSI/jméno.

**Výstup:** `void`; první odpovídající výsledek uloží, čekání sám neukončí.

**Postup a větve:** Pro dosud neviděný přesný MAC řetězec přidá `seenMacs` a vypíše redacted zařízení, RSSI, advertised UUID a jen počet manufacturer entries. Samotné rozpoznání provádí u každého výsledku: cíl porovná case-insensitive přesně, jinak zkoumá contains LIBRE/ABBOTT/FSL/FREESTYLE ve velkém názvu. Uloží jen první match.

**Vedlejší účinky:** Lokální log, set pro dedup logu a tři reference; matched zpráva obsahuje skutečný název a maskovanou adresu při skutečném běhu.

**Chyby a meze:** `seenMacs` omezuje opakované logy, ne samotné posuzování výsledků, a klíč není case-normalizovaný. Se známým cílem není fallback na jiné pojmenované zařízení, na rozdíl od basic listeneru. Jmenná shoda není ověření senzoru a scan nepoužívá filtr služby.

**Volající a návaznosti:** onScanResults listen v multi metodě; formatter advertised UUID je vlastní callback.

**Čas a souběh:** První match zůstane uložený, scan pokračuje po celé vlastní 30s čekání kvůli diagnostice. Žádný předčasný complete `scanDone` se z tohoto callbacku nevolá.

**Konkrétní příklad — NOT_EXECUTED:** `targetAddress` je TEST-A; ve výsledcích je jiné zařízení s názvem ABBOTT-demo a potom adresa test-a.

**Očekávaný výsledek podle zdroje:** První zařízení se díky názvu nepřijme, protože target je zadaný. Uloží se až přesná shoda test-a bez ohledu na velikost písmen; scan nadále pokračuje.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-e34d34b65255b0e4"></a>
## `Libre3BleDriver.startMultiReceiverSpike.@listen:1.@map:1`

**ID:** `SYMBOL-e34d34b65255b0e4` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:749–749`.

```dart
(u) => u.toString()
```

**Odvozený typ callbacku:** `String Function(Guid u)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Převede jeden advertised service UUID na řetězec pro log.

**Vstupy a typy:** `Guid` u z advertisementData.serviceUuids.

**Výstup:** `String`.

**Postup a větve:** Vrátí u.toString(); vnější join vloží čárku a mezeru.

**Vedlejší účinky:** Samotný převod bez I/O; až caller vypisuje celý seznam.

**Chyby a meze:** Nejde o UUID charakteristiky, match predikát ani maskování adresy. Prázdný seznam callback nevolá a vnější větev použije (none).

**Volající a návaznosti:** Map v multi scan listeneru před manufacturer diagnostikou.

**Čas a souběh:** Synchronní převod jednoho prvku; nemění pořadí nebo výběr kandidáta.

**Konkrétní příklad — NOT_EXECUTED:** Advertised serviceUuids obsahuje dvě syntetická `Guid`; v další situaci je seznam prázdný.

**Očekávaný výsledek podle zdroje:** Dva převody toString spojí caller čárkou a mezerou. Pro prázdný seznam map neběží a caller zobrazí (none).

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-6bf5e531fb0afe60"></a>
## `Libre3BleDriver.startMultiReceiverSpike.@listen:2`

**ID:** `SYMBOL-6bf5e531fb0afe60` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:852–864`.

```dart
(state)
```

**Odvozený typ callbacku:** `void Function(BluetoothConnectionState state)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Reaguje na hlášené odpojení multi zařízení.

**Vstupy a typy:** `BluetoothConnectionState` state a zachycené jméno/MAC, log a `updateStatus`.

**Výstup:** `void`.

**Postup a větve:** Pouze pro disconnected zapíše zprávu, spustí `_cleanupMultiReceiver` bez await a hned předá nové DTO Disconnected s chybou Sensor disconnected a právě uloženým `notificationCount`. Ostatní stavy ignoruje.

**Vedlejší účinky:** Zahájení asynchronního úklidu a synchronní změna statusu/callback.

**Chyby a meze:** Vrácená `connectionState` subscription není uložená do `_notifSubs` ani samostatně rušená. Dokončení callbacku nepotvrzuje dokončený cancel/disconnect; chyba úklidu běží mimo tento callback. Převzatý count pochází z posledního DTO a může se lišit od lokálního `notifCount` produceru. Plugin předává stav spojení naší aplikace včetně počáteční cache, případně výchozího disconnected. Text by sensor ani chyba Sensor disconnected neurčují původ odpojení; také vlastní ruční disconnect může vyvolat stejnou reakci.

**Volající a návaznosti:** found.`connectionState`.listen po úspěšném připojení; úklid je jednotka první části.

**Čas a souběh:** Úklid běží souběžně s okamžitým reportem a zbytkem produceru. Není generační kontrola, takže starší callback či opožděný závěr mohou znovu měnit stav.

**Konkrétní příklad — NOT_EXECUTED:** Stream hlásí disconnected po našem ručním odpojení.

**Očekávaný výsledek podle zdroje:** Callback spustí úklid bez čekání a předá text Sensor disconnected. Tento text neprokazuje, že odpojení inicioval senzor; plugin popisuje stav naší aplikace.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-bf3c744035d17676"></a>
## `Libre3BleDriver.startMultiReceiverSpike.@listen:3`

**ID:** `SYMBOL-bf3c744035d17676` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:957–977`.

```dart
(value)
```

**Odvozený typ callbacku:** `void Function(List<int> value)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Zaznamená každou přijatou hodnotovou událost vybrané charakteristiky.

**Vstupy a typy:** `List<int>` value a zachycené označení charakteristiky, `notifCount`/`notifLog`, device metadata a `updateStatus`.

**Výstup:** `void`; zvyšuje počet a vytváří Receiving DTO s posledním packetem.

**Postup a větve:** Nejprve inkrementuje `notifCount`, převede všechny hodnoty na hex a spojí je mezerou. Přidá msg obsahující label, délku a hex do lokálního seznamu a logu. Předá Receiving s `connected`=`true`, počtem a raw hex, labelem a délkou.

**Vedlejší účinky:** Změny počtů/logů/statusu a callback do UI. Data při skutečném běhu mohou pocházet ze zařízení, nejsou obecně syntetická.

**Chyby a meze:** Počítá i prázdný seznam. Plugin `onValueReceived` zahrnuje i read odpovědi; tento callback nerozlišuje jejich původ a nekontroluje platnost, čas nebo glukózový formát. Nezadané subscribed/fail počty v novém DTO spadnou na default 0. Chyba callbacku není automaticky vyřešená okolním setup try.

**Volající a návaznosti:** `onValueReceived` listener po `setNotifyValue(true)`, subscription se ukládá do `_notifSubs`.

**Čas a souběh:** Události mohou přijít už při dalších subscribe pokusech; následný Waiting DTO může dočasně obnovit výchozí `notificationCount`. Žádné throttling, maximální log nebo generační fence zde nejsou.

**Konkrétní příklad — NOT_EXECUTED:** Hodnotový listener dostane prázdný syntetický seznam.

**Očekávaný výsledek podle zdroje:** Zvýší `notifCount` a vytvoří Receiving s `lastPacketLength`=0 a prázdným hex. Nejde o validovanou glukózu; nevyplněné subscription počty DTO mají default 0.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

<a id="symbol-5f35fd6a7607e9e7"></a>
## `Libre3BleDriver.startMultiReceiverSpike.@listen:3.@map:1`

**ID:** `SYMBOL-5f35fd6a7607e9e7` · **Zdroj:** `mobile/lib/core/drivers/libre3_ble_driver.dart:960–960`.

```dart
(b) => b.toRadixString(16).padLeft(2, '0')
```

**Odvozený typ callbacku:** `String Function(int b)`. Je to kontext skutečné deklarace, nikoli další funkce.

**Účel:** Připraví hex text jednoho prvku multi události.

**Vstupy a typy:** `int` b z přijatého `List<int>`.

**Výstup:** `String`.

**Postup a větve:** b.toRadixString(16).padLeft(2, '0'); vnější join použije mezeru.

**Vedlejší účinky:** Převod bez I/O, používaný ve zprávě a statusu callbacku.

**Chyby a meze:** Není validace rozsahu, šifrování, maskování nebo převod na mmol/L. Minimální šířka dva nenutí dvouznakový výstup pro libovolné `int`.

**Volající a návaznosti:** Map uvnitř multi value listeneru. Event status má jen raw hex; závěrečný report hlavní metody používá `notifLog`.last, tedy i label a délku.

**Čas a souběh:** Synchronní převod bez změny vstupního seznamu a bez vlastní deduplikace packetů.

**Konkrétní příklad — NOT_EXECUTED:** Map obdrží pouze syntetické hodnoty 1 a 10.

**Očekávaný výsledek podle zdroje:** Jednotkové výsledky jsou 01 a 0a a raw hex je 01 0a. Event report nese samotný hex; finální report hlavní metody může v `lastPacketHex` nést celý msg s labelem a délkou.

**Souvislosti:** [Souvislý výklad a časové meze](../../technika/libre3-ble-pasivni-multi.md) · [Základní úklid a DTO](libre3-ble-zakladni-tok.md).

