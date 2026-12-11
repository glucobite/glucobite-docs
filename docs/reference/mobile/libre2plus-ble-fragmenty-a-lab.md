# Libre 2 Plus BLE: fragmenty a laboratorní diagnostika

[Tento tok krok za krokem](../../technika/libre2plus-ble-laboratorni-tok.md) · [Reference mobilu](../README.md) · [Dříve popsané ochrany a čtyři související metody](mobilni-ochrany-r1-md.md)

Tato stránka vysvětluje 37 vlastních jednotek laboratorního ovladače `Libre2PlusBleDriver` podle zdroje přečteného 5. listopadu 2026. Zahrnuje také samostatné callbacky a datovou třídu `F002Packet`. Příchozí bajty a číselné kandidáty v logu nelze zaměnit za ověřený proud glykémie pro aplikaci.

Driver je dostupný z vývojářské obrazovky Debug. Nedědí `CgmSensorDriver`, nevytváří `GlucoseReading` ani zde nezapisuje do databáze. `SensorRegistry` jej zmiňuje pouze v komentáři TODO. Názvy metod, hardwarové poznámky ani výpis „GLUCOSE“ nejsou dokladem podpory konkrétního senzoru, správnosti protokolu nebo klinické použitelnosti.

Čtyři metody `connectDirect`, `_processFullPacket`, `performAesHandshake` a `performA1Handshake` mají starší vlastní výklad v [mobilních ochranách](mobilni-ochrany-r1-md.md). Níže se obnovuje význam jejich dosud samostatně nepopsaných callbacků, nikoli celý dřívější algoritmický posudek. Aktuální volací vazby jsou vysvětleny v [technickém toku](../../technika/libre2plus-ble-laboratorni-tok.md).

Příklady jsou ruční rozbory zdroje se stavem **NOT_EXECUTED**. Nebylo provedeno připojení, dešifrování, čtení senzoru ani testování aplikace. Výřezy pevně zakódovaných vendor konstant a zachycených diagnostických vzorků jsou záměrně symbolické. U takového výřezu nejde o doslovný kód spustitelný beze změn; interní evidence odděluje otisk původního a bezpečného výřezu.

## Stavová pole

Typy zahrnují odvozené typy inicializátorů. `final` brání výměně reference, nikoli změně obsahu veřejného seznamu.

| Vlastník a pole | Typ | Výchozí stav nebo požadavek |
| --- | --- | --- |
| `Libre2PlusBleDriver._feistelKey` | `List<int>` | static const, čtyři slova; hodnoty symbolické |
| `Libre2PlusBleDriver.secret` | `int` | static const; hodnota symbolická |
| `Libre2PlusBleDriver._device` | `BluetoothDevice?` | null |
| `Libre2PlusBleDriver._charF001` | `BluetoothCharacteristic?` | null |
| `Libre2PlusBleDriver._charF002` | `BluetoothCharacteristic?` | null |
| `Libre2PlusBleDriver._f001Sub` | `StreamSubscription<List<int>>?` | null |
| `Libre2PlusBleDriver._f002Sub` | `StreamSubscription<List<int>>?` | null |
| `Libre2PlusBleDriver._connStateSub` | `StreamSubscription<BluetoothConnectionState>?` | null |
| `Libre2PlusBleDriver._logController` | `StreamController<String>` | broadcast() |
| `Libre2PlusBleDriver._f002Controller` | `StreamController<List<int>>` | broadcast() |
| `Libre2PlusBleDriver.detectedServiceUuid` | `String?` | null |
| `Libre2PlusBleDriver.logHistory` | `List<String>` | [] |
| `Libre2PlusBleDriver.f002Packets` | `List<F002Packet>` | [] |
| `Libre2PlusBleDriver._assemblyBuffer` | `List<int>` | [] |
| `Libre2PlusBleDriver.assembledPackets` | `List<F002Packet>` | [] |
| `Libre2PlusBleDriver.expectedPacketLength` | `int` | 46 |
| `Libre2PlusBleDriver._lastFullPacket` | `List<int>?` | null |
| `Libre2PlusBleDriver.f001Response` | `List<int>?` | null |
| `Libre2PlusBleDriver._cryptoChannel` | `MethodChannel` | com.glucobite/ble_crypto |
| `Libre2PlusBleDriver.sessionKey` | `Uint8List?` | null |
| `Libre2PlusBleDriver.sensorNonce` | `Uint8List?` | null |
| `Libre2PlusBleDriver._packetCounter` | `int` | 0 |
| `Libre2PlusBleDriver.patchInfo` | `List<int>?` | null |
| `Libre2PlusBleDriver.sensorUid` | `List<int>?` | null |
| `Libre2PlusBleDriver._connected` | `bool` | false |
| `F002Packet.timestamp` | `String` | required |
| `F002Packet.hex` | `String` | required |
| `F002Packet.bytes` | `List<int>` | required |

## Mapa jednotek

- [`Libre2PlusBleDriver`](#symbol-d17d4ce375c9e4ad)
- [`Libre2PlusBleDriver.logStream`](#symbol-e9739c92daa729a2)
- [`Libre2PlusBleDriver.f002Stream`](#symbol-7790e28de6540882)
- [`Libre2PlusBleDriver.hasAesSession`](#symbol-f05c36399fa33fc0)
- [`Libre2PlusBleDriver.isConnected`](#symbol-840e0663ab15af14)
- [`Libre2PlusBleDriver._log`](#symbol-e465a0257438ee78)
- [`Libre2PlusBleDriver.connectDirect.@listen:1`](#symbol-5c3d5c14b69c4b3b)
- [`Libre2PlusBleDriver._setupGatt`](#symbol-22b804865120c6bd)
- [`Libre2PlusBleDriver._setupGatt.@listen:1`](#symbol-6c030f8ec5679e28)
- [`Libre2PlusBleDriver._setupGatt.@listen:2`](#symbol-87289f7a984d7aa0)
- [`Libre2PlusBleDriver._handleF002Fragment`](#symbol-127e053c4681b40e)
- [`Libre2PlusBleDriver._tryAesDecrypt`](#symbol-3766de9c2d696c9a)
- [`Libre2PlusBleDriver.feistelBlockDecrypt`](#symbol-fe2d3a425f19ebee)
- [`Libre2PlusBleDriver.feistelBlockDecrypt.@callback:1`](#symbol-d341bc2910a5baae)
- [`Libre2PlusBleDriver.testAssembleAndDecrypt`](#symbol-42b3efa0958ab318)
- [`Libre2PlusBleDriver._u16`](#symbol-95f7524eefbbe45c)
- [`Libre2PlusBleDriver._prepareVariables`](#symbol-f36988280acb6e60)
- [`Libre2PlusBleDriver._op`](#symbol-fdb735c98f7ea443)
- [`Libre2PlusBleDriver._processCrypto`](#symbol-9a8cef67194eca94)
- [`Libre2PlusBleDriver.usefulFunction`](#symbol-0b9dd8bb7e33331a)
- [`Libre2PlusBleDriver.performHandshake`](#symbol-25bd413701dbece9)
- [`Libre2PlusBleDriver.performAesHandshake.@listen:1`](#symbol-7cb48087fd8e36f3)
- [`Libre2PlusBleDriver.performAesHandshake.@onTimeout:1`](#symbol-dbef5d55d6c82cf5)
- [`Libre2PlusBleDriver.aesDecryptF002`](#symbol-289f2ff024fc70ea)
- [`Libre2PlusBleDriver.setPatchInfo`](#symbol-d9b979643cdba671)
- [`Libre2PlusBleDriver.performA1Handshake.@listen:1`](#symbol-ef620f2ce47aea55)
- [`Libre2PlusBleDriver.performA1Handshake.@where:1`](#symbol-3669422387d63734)
- [`Libre2PlusBleDriver.performA1Handshake.@where:2`](#symbol-7aed99cb2d7775f3)
- [`Libre2PlusBleDriver.disconnect`](#symbol-34b94bdcb5d24b64)
- [`Libre2PlusBleDriver.analyzeF002Packets`](#symbol-6a41bc6000d95344)
- [`Libre2PlusBleDriver.analyzeF002Packets.@map:1`](#symbol-dcd70fabf8a6ac93)
- [`Libre2PlusBleDriver.analyzeF002Packets.@map:2`](#symbol-54b0a134e58eb437)
- [`Libre2PlusBleDriver.dispose`](#symbol-f75f4c02b089f47d)
- [`Libre2PlusBleDriver._bytesToHex`](#symbol-70107f99d44755d8)
- [`Libre2PlusBleDriver._bytesToHex.@map:1`](#symbol-a1cde604f63b9f82)
- [`F002Packet`](#symbol-60e513bc588b3f9b)
- [`F002Packet.new`](#symbol-7edf6b6f02644120)

<a id="symbol-d17d4ce375c9e4ad"></a>

## `Libre2PlusBleDriver`

**Identita:** `SYMBOL-d17d4ce375c9e4ad`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 30–1106.

**Deklarace:** `class Libre2PlusBleDriver`

**Vstupy a typy.** Samostatná třída bez explicitního konstruktoru; implicitní konstrukce nemá novou inventární identitu. Vlastní pole a členy jsou mapována zvlášť.

**Účel.** Sdružuje laboratorní Debug BLE spojení, raw fragmenty, diagnostické transformace a logy.

**Průběh.** Nedědí `CgmSensorDriver` a nevrací `GlucoseReading` proud ani DAO zápis. Kompozit má 34 nově vlastněných členů a 4 již přijaté metody `connectDirect`/_processFullPacket/`performAesHandshake`/`performA1Handshake`. Ty zůstávají pouze starším kontextem.

**Výsledek.** Instance laboratorního driveru; příjem raw byte eventů není validované měření.

**Vedlejší účinky.** Vytváří dva broadcast controllery a vlastní historii/fragmentové bufferování; fyzické operace až v příslušných metodách.

**Chyby a omezení.** Komentáře Gemini/Grok a historické HW poznámky nejsou nově ověřený vendor/protokolový důkaz. Seznamy/logy jsou veřejné a bez zdejšího limitu.

**Souběh a životní cyklus.** Rozběhnuté async úlohy, listenery a platformní volání nemají společnou generační ochranu. Část prostředků uklízí `disconnect`/`dispose` s odlišnými hranicemi.

**Návaznosti.** Debug vytváří instance pro přímý/guided connect a diagnostický vzorek; SensorRegistry jej má pouze v TODO komentáři.

**Ruční příklad L2BLE-01 — NOT_EXECUTED.** Instance může mít `isConnected`=false a přesto nenulový klíčový stav; jednotlivé příznaky nejsou celkové potvrzení provozu.

Kompozitní karta mapuje 34 nově vysvětlených vnitřních členů, čtyři již přijaté rodičovské metody a dvě jednotky samostatného DTO. Celé tělo třídy zde není podruhé opisováno. Stavová pole jsou v tabulce výše.

<a id="symbol-e9739c92daa729a2"></a>

## `Libre2PlusBleDriver.logStream`

**Identita:** `SYMBOL-e9739c92daa729a2`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 63–63.

**Deklarace:** `Stream<String> get logStream => _logController.stream;`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zpřístupní živé diagnostické řádky.

**Průběh.** Vrací broadcast stream; nevysílá zde uloženou historii jako počáteční event. Historie je zvláštní veřejný list.

**Výsledek.** `Stream<String>`.

**Vedlejší účinky.** Pouhé získání streamu nic nepřipojuje.

**Chyby a omezení.** Proud není sanitizovaný výpis ani potvrzení dokončené operace; bez listenera se neukládá replay do streamu.

**Souběh a životní cyklus.** Historie a životnost controlleru jsou oddělené; po close není nový log event povolen.

**Návaznosti.** Debug `listen` `callback` poté čte celé `logHistory` pro text obrazovky.

**Ruční příklad L2BLE-02 — NOT_EXECUTED.** Pozdě přihlášený listener nedostane staré eventy, ale caller může zvlášť přečíst `logHistory`.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  Stream<String> get logStream => _logController.stream;
```

<a id="symbol-7790e28de6540882"></a>

## `Libre2PlusBleDriver.f002Stream`

**Identita:** `SYMBOL-7790e28de6540882`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 66–66.

**Deklarace:** `Stream<List<int>> get f002Stream => _f002Controller.stream;`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zpřístupní raw F002 payloady z callbacku.

**Průběh.** Vrací broadcast byte stream bez dešifrování, převodu glykémie nebo počátečního replay.

**Výsledek.** `Stream<List<int>>`.

**Vedlejší účinky.** Bez vedlejších účinků při čtení getteru.

**Chyby a omezení.** Není to proud ověřených `GlucoseReading` a neprokazuje validní rámec.

**Souběh a životní cyklus.** Emitovaný list není v tomto add kopírován; historie si naopak vytváří vlastní listovou kopii.

**Návaznosti.** F002 listener v `_setupGatt` přidává value; případný spotřebitel je samostatný.

**Ruční příklad L2BLE-03 — NOT_EXECUTED.** Fragment může mít libovolnou délku; samotné přijetí do streamu není dokončený 46 B rámec.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  Stream<List<int>> get f002Stream => _f002Controller.stream;
```

<a id="symbol-f05c36399fa33fc0"></a>

## `Libre2PlusBleDriver.hasAesSession`

**Identita:** `SYMBOL-f05c36399fa33fc0`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 111–111.

**Deklarace:** `bool get hasAesSession => sessionKey != null && sensorNonce != null;`

**Vstupy a typy.** Bez argumentů, čte dvě nullable `Uint8List` pole.

**Účel.** Poskytne velmi úzký flag přítomnosti klíčových polí.

**Průběh.** True jen při obou hodnotách odlišných od null; nekontroluje délku, obsah, propojení s nynějším spojením, nonce nebo výsledek senzoru.

**Výsledek.** Bool.

**Vedlejší účinky.** Čisté čtení.

**Chyby a omezení.** Prázdné nenull listy také vyhoví. Nemá význam kryptograficky ověřené relace.

**Souběh a životní cyklus.** Disconnect pole nulová, neočekávaný disconnected `callback` mění jen spojovací flag; `dispose` pole sám neresetuje.

**Návaznosti.** `_handleF002Fragment` rozhoduje o pokusu AES; Debug z něj odvozuje status po přijatých handshake metodách.

**Ruční příklad L2BLE-04 — NOT_EXECUTED.** Dvě prázdné `Uint8List` by daly true, ale nejsou tím doloženým platným klíčem a nonce.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  bool get hasAesSession => sessionKey != null && sensorNonce != null;
```

<a id="symbol-840e0663ab15af14"></a>

## `Libre2PlusBleDriver.isConnected`

**Identita:** `SYMBOL-840e0663ab15af14`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 116–116.

**Deklarace:** `bool get isConnected => _connected;`

**Vstupy a typy.** Bez argumentů.

**Účel.** Vrátí poslední lokální spojovací příznak.

**Průběh.** Pouze přečte `_connected`; aktualizuje jej connection `callback` a starší connect/`disconnect` tok. Neprovádí nový OS/GATT dotaz.

**Výsledek.** Bool.

**Vedlejší účinky.** Čisté čtení.

**Chyby a omezení.** True neznamená nalezené charakteristiky, AES relaci, čerstvý paket nebo glukózu.

**Souběh a životní cyklus.** Po `dispose` se příznak explicitně neresetuje, proto není sondou aktuálního fyzického spojení.

**Návaznosti.** Debug stavové popisky a guardy před handshake akcemi.

**Ruční příklad L2BLE-05 — NOT_EXECUTED.** GATT setup může selhat po nastavení `_connected`=true; getter sám to nerozliší.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  bool get isConnected => _connected;
```

<a id="symbol-e465a0257438ee78"></a>

## `Libre2PlusBleDriver._log`

**Identita:** `SYMBOL-e465a0257438ee78`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 118–124.

**Deklarace:** `void _log(String msg)`

**Vstupy a typy.** Povinný `String` msg, bez sanitizačního kontraktu.

**Účel.** Sestaví časovaný logový řádek a rozešle jej.

**Průběh.** Vezme aktuální místní ISO čas, vyřízne HH:mm:ss, přidá msg, uloží do `logHistory`, potom add do log controlleru a debugPrint.

**Výsledek.** void, nikoli potvrzení zpracování UI.

**Vedlejší účinky.** Mění neomezenou historii, publikuje event a diagnostiku. Skutečné logy se zde nezískávaly.

**Chyby a omezení.** Nemaskuje libovolný msg; skuteční calleri mohou předat raw `bytes`/UID/klíčové údaje. Po uzavření controlleru může add selhat až po přidání do historie.

**Souběh a životní cyklus.** Čas je nástěnný, bez data/zóny v uloženém prefixu, ne monotónní čas měření. Callback nemá vlastní catch.

**Návaznosti.** Většina metod tohoto driveru; `connectDirect` má vlastní maskMac pouze pro své MAC sdělení.

**Ruční příklad L2BLE-06 — NOT_EXECUTED.** Po close může `logHistory` už obsahovat nový řádek, i když stream add vyhodí chybu a debugPrint se nedosáhne.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  void _log(String msg) {
    final ts = DateTime.now().toIso8601String().substring(11, 19);
    final entry = '[$ts] $msg';
    logHistory.add(entry);
    _logController.add(entry);
    debugPrint('BLE: $entry');
  }
```

<a id="symbol-5c3d5c14b69c4b3b"></a>

## `Libre2PlusBleDriver.connectDirect.@listen:1`

**Identita:** `SYMBOL-5c3d5c14b69c4b3b`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 150–158.

**Deklarace:** `(state) { ... }`

**Typ callbacku v této vazbě:** `void Function(BluetoothConnectionState state)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontextový typ void Function(`BluetoothConnectionState` state).

**Účel.** Převezme notifikaci spojovacího stavu.

**Průběh.** Nejdříve zaloguje state; disconnected nastaví false a connected true. Jiné stavy `_connected` nemění. Klíče, buffery a historii nečistí.

**Výsledek.** void.

**Vedlejší účinky.** Log a lokální bool.

**Chyby a omezení.** Pokud `_log` selže, nemusí následná změna flagu proběhnout. Callback nemá vlastní catch.

**Souběh a životní cyklus.** Připnutá knihovna connectionState vkládá i počáteční cache/default stav; nejde vždy o čerstvý fyzický přechod. Callback nehlídá generaci instance.

**Návaznosti.** Listener uvnitř již přijaté `connectDirect`; parent algoritmus se nepřejímá znovu.

**Ruční příklad L2BLE-07 — NOT_EXECUTED.** Disconnected nastaví flag false, ale `hasAesSession` může zůstat true, protože zde se klíče nemažou.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
      _connStateSub = _device!.connectionState.listen((state) {
        _log('Connection state: $state');
        if (state == BluetoothConnectionState.disconnected) {
          _connected = false;
        }
        if (state == BluetoothConnectionState.connected) {
          _connected = true;
        }
      });
```

<a id="symbol-22b804865120c6bd"></a>

## `Libre2PlusBleDriver._setupGatt`

**Identita:** `SYMBOL-22b804865120c6bd`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 212–305.

**Deklarace:** `Future<bool> _setupGatt()`

**Vstupy a typy.** Bez argumentů; používá nullable `_device` a pole charakteristik.

**Účel.** Objeví kandidátní službu/charakteristiky a připojí dva raw listenery.

**Průběh.** Bez zařízení false. Discover služby, prochází je a poslední substring shoda fde3/ffe0 vyhraje. Pak hledá charakteristiky podle substring f001/ffe1 a f002/ffe2; properties pouze loguje. Staré char reference předem nečistí. F002 a potom F001, pokud nenulové, await setNotifyValue(true) a attach listener. Bool návrat setNotify se nečte. Na konci true i při chybějících charakteristikách.

**Výsledek.** `Future<bool>`; true není potvrzení obou notifikací, handshake nebo dat.

**Vedlejší účinky.** GATT discovery, zapínání notifications/indications a subscriptiony, diagnostické záznamy.

**Chyby a omezení.** Chybějící service false; discover/notify chyby zde nemají vlastní catch. Může zůstat částečný setup nebo staré reference, například při opakování.

**Souběh a životní cyklus.** Nezruší předchozí subscription před přepsáním pole; no busy/generation guard. Pozdní callbacky a `dispose` nejsou společně serializované.

**Návaznosti.** Pouze přijatá `connectDirect` volá `_setupGatt`; její dřívější catch zůstává oddělený kontext.

**Ruční příklad L2BLE-08 — NOT_EXECUTED.** Existuje service, ale žádná charakteristika: vypíše jejich absenci a přesto vrátí true.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  Future<bool> _setupGatt() async {
    if (_device == null) return false;

    _log('Discovering services...');
    final services = await _device!.discoverServices();
    _log('Found ${services.length} services');

    // Find Abbott service (FDE3 or FFE0)
    BluetoothService? abbottService;
    for (final s in services) {
      final uuid = s.serviceUuid.toString().toLowerCase();
      _log('  Service: $uuid');
      if (uuid.contains('fde3')) {
        abbottService = s;
        detectedServiceUuid = '0xFDE3';
        _log('  ✅ Abbott 0xFDE3 found');
      } else if (uuid.contains('ffe0')) {
        abbottService = s;
        detectedServiceUuid = '0xFFE0';
        _log('  ✅ Abbott 0xFFE0 found');
      }
    }

    if (abbottService == null) {
      _log('❌ Abbott service NOT found (tried FDE3 + FFE0)');
      return false;
    }

    // Find F001 and F002 characteristics
    for (final c in abbottService.characteristics) {
      final uuid = c.characteristicUuid.toString().toLowerCase();
      final props = <String>[];
      if (c.properties.notify) props.add('NOTIFY');
      if (c.properties.write) props.add('WRITE');
      if (c.properties.read) props.add('READ');
      _log('  Char: $uuid [${props.join(",")}]');

      if (uuid.contains('f001') || uuid.contains('ffe1')) {
        _charF001 = c;
        _log('  → F001 (handshake/control) ✅');
      }
      if (uuid.contains('f002') || uuid.contains('ffe2')) {
        _charF002 = c;
        _log('  → F002 (glucose data) ✅');
      }
    }

    // Subscribe to F002 (glucose data stream)
    if (_charF002 != null) {
      await _charF002!.setNotifyValue(true);
      _f002Sub = _charF002!.onValueReceived.listen((value) {
        final hex = _bytesToHex(value);
        final ts = DateTime.now().toIso8601String().substring(11, 19);
        _log('F002 fragment: $hex (${value.length}B)');

        // Store raw fragment
        f002Packets.add(F002Packet(
          timestamp: ts,
          hex: hex,
          bytes: List<int>.from(value),
        ),);
        _f002Controller.add(value);

        // M79: Assemble fragments into full packets
        _handleF002Fragment(value);
      });
      _log('✅ F002 notifications enabled');
    } else {
      _log('❌ F002 NOT found');
    }

    // Subscribe to F001 (handshake/control)
    if (_charF001 != null) {
      await _charF001!.setNotifyValue(true);
      _f001Sub = _charF001!.onValueReceived.listen((value) {
        final hex = _bytesToHex(value);
        _log('F001 response (${value.length}B): $hex');
        _log('  → Sensor Nonce/ACK received!');
        f001Response = List<int>.from(value);
      });
      _log('✅ F001 notifications enabled');
    } else {
      _log('❌ F001 NOT found');
    }

    _log('');
    _log('=== GATT setup complete ===');
    _log('Service: ${detectedServiceUuid ?? "unknown"}');
    _log('F001: ${_charF001 != null ? "✅" : "❌"}');
    _log('F002: ${_charF002 != null ? "✅" : "❌"}');
    _log('Waiting for F002 glucose data...');

    return true;
  }
```

<a id="symbol-6c030f8ec5679e28"></a>

## `Libre2PlusBleDriver._setupGatt.@listen:1`

**Identita:** `SYMBOL-6c030f8ec5679e28`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 262–277.

**Deklarace:** `(value) { ... }`

**Typ callbacku v této vazbě:** `void Function(List<int> value)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontextový typ void Function(`List<int>` value).

**Účel.** Zaznamená a předá raw F002 event k assembleru.

**Průběh.** Vyrobí `hex` a místní HH:mm:ss, loguje, uloží `F002Packet` s `List`.from(value), do streamu add předá původní value a potom volá `_handleF002Fragment`.

**Výsledek.** void.

**Vedlejší účinky.** Přidává historii, raw stream a mění assembler.

**Chyby a omezení.** Žádný length/CRC/UID/quality guard nebo catch. Chyba logu/controlleru může zabránit pozdějším krokům.

**Souběh a životní cyklus.** Knihovní onValueReceived může zahrnovat read výsledky i notifikace, bez seed lastValue. Publikuje původní list, historie má kopii.

**Návaznosti.** `_charF002`.onValueReceived listener ze `_setupGatt`.

**Ruční příklad L2BLE-09 — NOT_EXECUTED.** Prázdný event se může objevit v historii i streamu; není to samo validní ani nevalidní glukózové měření.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
      _f002Sub = _charF002!.onValueReceived.listen((value) {
        final hex = _bytesToHex(value);
        final ts = DateTime.now().toIso8601String().substring(11, 19);
        _log('F002 fragment: $hex (${value.length}B)');

        // Store raw fragment
        f002Packets.add(F002Packet(
          timestamp: ts,
          hex: hex,
          bytes: List<int>.from(value),
        ),);
        _f002Controller.add(value);

        // M79: Assemble fragments into full packets
        _handleF002Fragment(value);
      });
```

<a id="symbol-87289f7a984d7aa0"></a>

## `Libre2PlusBleDriver._setupGatt.@listen:2`

**Identita:** `SYMBOL-87289f7a984d7aa0`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 286–291.

**Deklarace:** `(value) { ... }`

**Typ callbacku v této vazbě:** `void Function(List<int> value)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontextový typ void Function(`List<int>` value).

**Účel.** Uloží poslední F001 payload pro pozorování handshaku.

**Průběh.** Hex/log a obecná věta Sensor Nonce/ACK received; pak `f001Response`=`List`.from(value). Nekontroluje byte 0, délku nebo status.

**Výsledek.** void.

**Vedlejší účinky.** Logy a veřejné pole odpovědi.

**Chyby a omezení.** Logová věta o ACK není protokolová validace. Chyba `_log` může přerušit uložení.

**Souběh a životní cyklus.** Každý další event přepíše předchozí; není zde vazba na konkrétní žádost nebo generation.

**Návaznosti.** `_charF001`.onValueReceived listener ze `_setupGatt`.

**Ruční příklad L2BLE-10 — NOT_EXECUTED.** I prázdný value se uloží jako neprázdná reference na prázdný seznam; příznak přítomnosti odpovědi není validní ACK.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
      _f001Sub = _charF001!.onValueReceived.listen((value) {
        final hex = _bytesToHex(value);
        _log('F001 response (${value.length}B): $hex');
        _log('  → Sensor Nonce/ACK received!');
        f001Response = List<int>.from(value);
      });
```

<a id="symbol-127e053c4681b40e"></a>

## `Libre2PlusBleDriver._handleF002Fragment`

**Identita:** `SYMBOL-127e053c4681b40e`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 310–346.

**Deklarace:** `void _handleF002Fragment(List<int> fragment)`

**Vstupy a typy.** Povinný `List<int>` fragment; bez kontroly rozsahu jednotlivých int.

**Účel.** Složí souvislý byte tok po pevných46 položkách.

**Průběh.** AddAll do bufferu. Dokud len≥46, vezme prvních 46, zbytek ponechá, uloží assembled kopii a zavolá přijatý _processFullPacket. Nezávisle při `hasAesSession` spustí `_tryAesDecrypt` bez čekání. Dlouhý fragment jen dodatečně zaloguje; není zpracován podruhé.

**Výsledek.** void; žádný ACK nebo `GlucoseReading`.

**Vedlejší účinky.** Mění buffer a neomezenou assembled historii, zahajuje diagnostiku.

**Chyby a omezení.** Neověřuje hranice zpráv, sequence, časový odstup, CRC nebo původ fragmentu. Pokud některý synchronní log/proces vyhodí chybu, buffer už mohl být posunutý.

**Souběh a životní cyklus.** AES `Future` neawaituje, více paketů může běžet souběžně a použít stejný ještě nezvýšený counter. Nemá time-gap reset nebo session generation.

**Návaznosti.** F002 `callback`; vzorková metoda tento assembler naopak nevolá.

**Ruční příklad L2BLE-11 — NOT_EXECUTED.** Příchody 20 + 18 + 8 dají jeden 46 B kus; příchod 50 dá 46 B kus a 4 položky v bufferu, bez potvrzení správného rámce.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  void _handleF002Fragment(List<int> fragment) {
    _assemblyBuffer.addAll(fragment);
    _log('  Buffer: ${_assemblyBuffer.length}B '
        '(need ${expectedPacketLength}B)');

    // If we have enough bytes, extract full packet(s)
    while (_assemblyBuffer.length >= expectedPacketLength) {
      final fullPacket =
          _assemblyBuffer.sublist(0, expectedPacketLength);
      _assemblyBuffer =
          _assemblyBuffer.sublist(expectedPacketLength);

      final hex = _bytesToHex(fullPacket);
      final ts = DateTime.now().toIso8601String().substring(11, 19);
      _log('');
      _log('★ Full packet (${expectedPacketLength}B): $hex');

      assembledPackets.add(F002Packet(
        timestamp: ts,
        hex: hex,
        bytes: List<int>.from(fullPacket),
      ),);

      // M81: Try AES decrypt first, then Feistel fallback
      _processFullPacket(fullPacket);
      if (hasAesSession) {
        _tryAesDecrypt(fullPacket);
      }
    }

    // Also try treating single large notifications as complete packets
    // (if MTU was successfully increased, we get 46B in one notification)
    if (fragment.length >= expectedPacketLength) {
      _log('(Single notification ≥ ${expectedPacketLength}B — '
          'already processed above)');
    }
  }
```

<a id="symbol-3766de9c2d696c9a"></a>

## `Libre2PlusBleDriver._tryAesDecrypt`

**Identita:** `SYMBOL-3766de9c2d696c9a`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 448–484.

**Deklarace:** `Future<void> _tryAesDecrypt(List<int> packet)`

**Vstupy a typy.** Povinný `List<int>` packet.

**Účel.** Zaloguje laboratorní interpretace výsledku delegovaného AES pokusu.

**Průběh.** Awaituje `aesDecryptF002`, null jen zaloguje a skončí. Při alespoň 4 bytech zkusí LE `bytes` 2–3, raw/10 mg/dL a dělení sdílenou konstantou; striktní `40 < mgdl < 400` vede jen ke značce GLUCOSE v logu. Dále obdobně zkusí offset 0 a 6 podle délky.

**Výsledek.** `Future<void>`, pouze diagnostické texty; nevydává strukturovanou měřenou glukózu.

**Vedlejší účinky.** Pouze odvozené logy; skutečná decrypt operace je delegovaná a zde nebyla spuštěna.

**Chyby a omezení.** Odhad offsetu a plausibilní rozsah nejsou ověřená přesnost/validita protokolu nebo klinický guard. Vlastní catch chyb logu či práce po await chybí.

**Souběh a životní cyklus.** Po await nekontroluje `dispose` nebo novou session; opožděný výsledek může logovat po odpojení.

**Návaznosti.** `_handleF002Fragment` ji spouští bez čekání při nenulových session polích.

**Ruční příklad L2BLE-12 — NOT_EXECUTED.** Decrypted o délce 2 může projít alternativní offset 0, ale větev2–3 se vynechá; žádný výsledek se nevloží do DAO.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  Future<void> _tryAesDecrypt(List<int> packet) async {
    _log('--- AES-CTR decrypt (M81) ---');
    final decrypted = await aesDecryptF002(packet);
    if (decrypted == null) {
      _log('  ❌ AES decrypt failed');
      return;
    }
    _log('  Decrypted: ${_bytesToHex(decrypted)}');

    // Glucose at bytes[2-3] LE (Gemini specification)
    if (decrypted.length >= 4) {
      final raw23 = (decrypted[2] & 0xFF) | ((decrypted[3] & 0xFF) << 8);
      final mgdl23 = raw23 / 10.0;
      final mmol23 = mgdl23 / kMgdlNaMmol;
      _log('  bytes[2-3]: raw=$raw23 → '
          '${mmol23.toStringAsFixed(2)} mmol/L '
          '(${mgdl23.toStringAsFixed(1)} mg/dL)');
      if (mgdl23 > 40 && mgdl23 < 400) {
        _log('  ★ GLUCOSE: ${mmol23.toStringAsFixed(2)} mmol/L');
        _log('  COMPARE WITH JUGGLUCO/LIBRE!');
      }
    }

    // Also try bytes[0-1] and bytes[6-7]
    for (final off in [0, 6]) {
      if (decrypted.length > off + 1) {
        final raw = (decrypted[off] & 0xFF) |
            ((decrypted[off + 1] & 0xFF) << 8);
        final mgdl = raw / 10.0;
        if (mgdl > 40 && mgdl < 400) {
          _log('  bytes[$off-${off + 1}]: raw=$raw → '
              '${(mgdl / kMgdlNaMmol).toStringAsFixed(2)} mmol/L '
              '(${mgdl.toStringAsFixed(1)} mg/dL)');
        }
      }
    }
  }
```

<a id="symbol-fe2d3a425f19ebee"></a>

## `Libre2PlusBleDriver.feistelBlockDecrypt`

**Identita:** `SYMBOL-fe2d3a425f19ebee`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 490–510.

**Deklarace:** `static List<int> feistelBlockDecrypt(List<int> data, List<int> uid, int x, int y,)`

**Vstupy a typy.** `List<int>` data, `List<int>` uid, int x, int y; přímá helperová indexace potřebuje alespoň6 UID položek.

**Účel.** Provede vlastní experimentální XOR s odvozeným osmibajtovým blokem.

**Průběh.** Nejdřív `_prepareVariables` a `_processCrypto`, rozloží čtyři 16 bit slova do 8 LE bytů. Vrátí min(8,data.length) XOR položek, ne celý46 B paket. Vstupní data nemaskuje na bajt.

**Výsledek.** `List<int>` délky0–8 pro běžný nezáporný počet položek.

**Vedlejší účinky.** Čistý lokální výpočet, bez logu/platformního volání.

**Chyby a omezení.** Chybí length/byte guard; krátký UID může vyhodit `RangeError` i při prázdných data. Nejde o nově ověřený vendor standard nebo bezpečnostní audit kryptografie.

**Souběh a životní cyklus.** Synchronní, vrací nový list; nepracuje se `sessionKey` nebo BLE transportem.

**Návaznosti.** Přijatá laboratorní _processFullPacket volá obě své hypotézy; její celý algoritmus se zde neobnovuje.

**Ruční příklad L2BLE-13 — NOT_EXECUTED.** Data o 10 položkách vrátí jen 8 výsledků; zbytek není tímto helperem dešifrovaný.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  static List<int> feistelBlockDecrypt(
      List<int> data, List<int> uid, int x, int y,) {
    final vars = _prepareVariables(uid, x, y);
    final crypto = _processCrypto(vars);

    // crypto = [f4, f3, f2, f1] — each UInt16
    // Expand to 8 bytes (LE pairs)
    final blockKey = <int>[
      crypto[0] & 0xFF, (crypto[0] >> 8) & 0xFF, // f4
      crypto[1] & 0xFF, (crypto[1] >> 8) & 0xFF, // f3
      crypto[2] & 0xFF, (crypto[2] >> 8) & 0xFF, // f2
      crypto[3] & 0xFF, (crypto[3] >> 8) & 0xFF, // f1
    ];

    // XOR decrypt
    final len = data.length > 8 ? 8 : data.length;
    return List<int>.generate(
      len,
      (i) => data[i] ^ blockKey[i % 8],
    );
  }
```

<a id="symbol-d341bc2910a5baae"></a>

## `Libre2PlusBleDriver.feistelBlockDecrypt.@callback:1`

**Identita:** `SYMBOL-d341bc2910a5baae`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 508–508.

**Deklarace:** `(i) => data[i] ^ blockKey[i % 8]`

**Typ callbacku v této vazbě:** `int Function(int i)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontextový typ int Function(int i) pro `List<int>`.generate.

**Účel.** Spočítá jednu výstupní položku XOR transformace.

**Průběh.** Přístup do data a blockKey podle i, perioda 8; caller generuje nejvýše 8 položek.

**Výsledek.** int.

**Vedlejší účinky.** Bez I/O nebo mutace vstupního listu.

**Chyby a omezení.** Samotný výraz netruncuje data na 0–255 a nemá vlastní index guard.

**Souběh a životní cyklus.** Synchronní `callback`, používá zachycené lokální reference.

**Návaznosti.** `List`.generate uvnitř `feistelBlockDecrypt`.

**Ruční příklad L2BLE-14 — NOT_EXECUTED.** Pokud volající data nejsou skutečné byty, výsledek XOR se automaticky nemaskuje na 8 bit.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
      (i) => data[i] ^ blockKey[i % 8],
```

<a id="symbol-42b3efa0958ab318"></a>

## `Libre2PlusBleDriver.testAssembleAndDecrypt`

**Identita:** `SYMBOL-42b3efa0958ab318`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 518–550.

**Deklarace:** `void testAssembleAndDecrypt()`

**Vstupy a typy.** Bez argumentů; zdroj obsahuje pevné zachycené vzorky, jejich bajty se do nové dokumentace nekopírují.

**Účel.** Spustil by laboratorní logovací demonstraci nad uloženými fragmenty.

**Průběh.** Má tři pevné listy 20/18/8, ručně je spojí a zavolá přijatý _processFullPacket; nezavolá `_handleF002Fragment` ani AES decode a nemá asserts nebo porovnávací return. Očekávaná hodnota je jen logový text.

**Výsledek.** void, ne výsledek testovací sady.

**Vedlejší účinky.** Změnil by historii/log a stav přijaté diagnostické metody. Nebyl spuštěn.

**Chyby a omezení.** Název Test není doložený úspěšný test; source capture ani očekávaný text nejsou nový klinický nebo vendor důkaz.

**Souběh a životní cyklus.** Synchronní demonstrace bez BLE čtení, ale s reálným aplikačním kódem; neprováděla se ani jako dokumentační test.

**Návaznosti.** Debug _testL2pDecrypt vytvoří instanci, pokud chybí, a volá tuto metodu.

**Ruční příklad L2BLE-15 — NOT_EXECUTED.** Samotná existence vzorku neznamená otestovaný assembler20+18+8; metoda tento assembler obchází.

Bezpečný symbolický výřez: zachycené bajty a očekávaná hodnota jsou vynechány; nejde o doslovný původní vzorek ani provedený test.

```dart
  void testAssembleAndDecrypt() {
    final frag1 = [
    // <CAPTURED_SAMPLE_BYTES_OMITTED>
    // <CAPTURED_SAMPLE_BYTES_OMITTED>
    // <CAPTURED_SAMPLE_BYTES_OMITTED>
    ];
    final frag2 = [
    // <CAPTURED_SAMPLE_BYTES_OMITTED>
    // <CAPTURED_SAMPLE_BYTES_OMITTED>
    // <CAPTURED_SAMPLE_BYTES_OMITTED>
    ];
    final frag3 = [
    // <CAPTURED_SAMPLE_BYTES_OMITTED>
    ];

    _log('=== M79 Packet Assembly + Decrypt Test ===');
    _log('Fragment 1 (${frag1.length}B): ${_bytesToHex(frag1)}');
    _log('Fragment 2 (${frag2.length}B): ${_bytesToHex(frag2)}');
    _log('Fragment 3 (${frag3.length}B): ${_bytesToHex(frag3)}');
    _log('');

    // Assemble
    final full = [...frag1, ...frag2, ...frag3];
    _log('Assembled (${full.length}B): ${_bytesToHex(full)}');
    _log('Expected glucose: ~<CAPTURED_EXPECTATION_SYMBOLIC> mg/dL = ~<CAPTURED_EXPECTATION_SYMBOLIC> mmol/L');
    _log('');

    // Run full brute-force (both first 8B and last 8B)
    _processFullPacket(full);

    _log('');
    _log('=== End M80 test ===');
  }
```

<a id="symbol-95f7524eefbbe45c"></a>

## `Libre2PlusBleDriver._u16`

**Identita:** `SYMBOL-95f7524eefbbe45c`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 555–556.

**Deklarace:** `static int _u16(int hi, int lo) => ((hi & 0xFF) << 8) | (lo & 0xFF);`

**Vstupy a typy.** Dvě povinná int hi a lo.

**Účel.** Složí16 bit slovo z nízkých8 bit obou argumentů.

**Průběh.** Maskuje oba FF, hi posune o 8 a spojí OR.

**Výsledek.** int v rozsahu16 bit maskovaného složení.

**Vedlejší účinky.** Čistý výpočet.

**Chyby a omezení.** Nekontroluje původ argumentů, UID délku ani protokolový význam.

**Souběh a životní cyklus.** Synchronní a bez stavu.

**Návaznosti.** `_prepareVariables` používá páry UID indexů5/4,3/2,1/0.

**Ruční příklad L2BLE-16 — NOT_EXECUTED.** Syntetické hi=1,lo=2 odpovídají slovu 0x0102 podle výrazu; jde o neprovedený bitový příklad.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  static int _u16(int hi, int lo) =>
      ((hi & 0xFF) << 8) | (lo & 0xFF);
```

<a id="symbol-f36988280acb6e60"></a>

## `Libre2PlusBleDriver._prepareVariables`

**Identita:** `SYMBOL-f36988280acb6e60`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 559–566.

**Deklarace:** `static List<int> _prepareVariables(List<int> uid, int x, int y,)`

**Vstupy a typy.** UID `List<int>` potřebuje alespoň6 položek; int x,y.

**Účel.** Připraví čtyři slova vlastního byte-transform experimentu.

**Průběh.** Kombinuje UID páry, x/y a statické vendor konstanty do s1–s4; každý výsledek maskuje hodnotou 0xFFFF. UID není kopírován nebo ověřován. Hodnoty vendor klíčových literálů jsou ve výřezech symbolické.

**Výsledek.** `List<int>` čtyř16 bit slov.

**Vedlejší účinky.** Čistý výpočet bez uložení UID.

**Chyby a omezení.** Krátký UID vyvolá indexovou chybu. Neprokazuje správný výrobní klíč/protokol.

**Souběh a životní cyklus.** Synchronní, žádné platformní volání.

**Návaznosti.** `feistelBlockDecrypt` a `usefulFunction`.

**Ruční příklad L2BLE-17 — NOT_EXECUTED.** UID délky 5 je pro index5 nedostatečný; handshake rodiče mají vlastní přísnější8 B vstupní guard.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  static List<int> _prepareVariables(
      List<int> uid, int x, int y,) {
    final s1 = (_u16(uid[5], uid[4]) + x + y) & 0xFFFF;
    final s2 = (_u16(uid[3], uid[2]) + _feistelKey[2]) & 0xFFFF;
    final s3 = (_u16(uid[1], uid[0]) + x * 2) & 0xFFFF;
    final s4 = (0x241A ^ _feistelKey[3]) & 0xFFFF;
    return [s1, s2, s3, s4];
  }
```

<a id="symbol-fdb735c98f7ea443"></a>

## `Libre2PlusBleDriver._op`

**Identita:** `SYMBOL-fdb735c98f7ea443`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 569–574.

**Deklarace:** `static int _op(int value)`

**Vstupy a typy.** Povinný int value.

**Účel.** Provede lokální maskovaný bitový krok.

**Průběh.** Nejdříve vezme 16 bit value a posune vpravo o 2; podle bitu s hodnotou 1 XOR s vendor slovem K1, podle bitu s hodnotou 2 XOR s K0, výsledek maskuje hodnotou 0xFFFF. Dart bitwise AND má zde přednost před !=, nejde o bool operand XOR.

**Výsledek.** int maskovaný na16 bit.

**Vedlejší účinky.** Čistý výpočet.

**Chyby a omezení.** Žádná validace kryptografické bezpečnosti nebo vendor kompatibility.

**Souběh a životní cyklus.** Synchronní a bez stavu.

**Návaznosti.** `_processCrypto` opakovaně používá tento helper.

**Ruční příklad L2BLE-18 — NOT_EXECUTED.** Nulové dolní dva bity nepřidají podmíněné XOR větve; stále se provede počáteční posun a konečný mask.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  static int _op(int value) {
    var res = (value & 0xFFFF) >> 2;
    if (value & 1 != 0) res = res ^ _feistelKey[1];
    if (value & 2 != 0) res = res ^ _feistelKey[0];
    return res & 0xFFFF;
  }
```

<a id="symbol-9a8cef67194eca94"></a>

## `Libre2PlusBleDriver._processCrypto`

**Identita:** `SYMBOL-9a8cef67194eca94`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 577–591.

**Deklarace:** `static List<int> _processCrypto(List<int> input)`

**Vstupy a typy.** Povinný `List<int>` s alespoň 4 položkami.

**Účel.** Provede vlastní osm mezikroků a závěrečné XOR kombinace.

**Průběh.** Z input 0–3 a `_op` sestaví r0–r7 s 16 bit masky, potom f1–f4 a vrací [f4,f3,f2,f1]. Nevolá nativní AES.

**Výsledek.** Čtyřpoložkový `List<int>`.

**Vedlejší účinky.** Čistý výpočet.

**Chyby a omezení.** Krátký input má indexovou chybu; název crypto a komentář8 rounds nejsou formální audit nebo vendor potvrzení.

**Souběh a životní cyklus.** Synchronní, nový návratový list.

**Návaznosti.** `feistelBlockDecrypt` a `usefulFunction` po `_prepareVariables`.

**Ruční příklad L2BLE-19 — NOT_EXECUTED.** `List` o 3 položkách neposkytuje input[3]; návrat není garantován bez dodržení vstupní délky.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  static List<int> _processCrypto(List<int> input) {
    final r0 = (_op(input[0]) ^ input[3]) & 0xFFFF;
    final r1 = (_op(r0) ^ input[2]) & 0xFFFF;
    final r2 = (_op(r1) ^ input[1]) & 0xFFFF;
    final r3 = (_op(r2) ^ input[0]) & 0xFFFF;
    final r4 = _op(r3) & 0xFFFF;
    final r5 = _op((r4 ^ r0) & 0xFFFF) & 0xFFFF;
    final r6 = _op((r5 ^ r1) & 0xFFFF) & 0xFFFF;
    final r7 = _op((r6 ^ r2) & 0xFFFF) & 0xFFFF;
    final f1 = (r0 ^ r4) & 0xFFFF;
    final f2 = (r1 ^ r5) & 0xFFFF;
    final f3 = (r2 ^ r6) & 0xFFFF;
    final f4 = (r3 ^ r7) & 0xFFFF;
    return [f4, f3, f2, f1];
  }
```

<a id="symbol-0b9dd8bb7e33331a"></a>

## `Libre2PlusBleDriver.usefulFunction`

**Identita:** `SYMBOL-0b9dd8bb7e33331a`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 595–611.

**Deklarace:** `static List<int> usefulFunction(List<int> uid, int sub, {int secretVal = secret,})`

**Vstupy a typy.** `List<int>` uid (helper potřebuje alespoň6), int sub; volitelné int secretVal s deklarovaným statickým defaultem, jeho hodnota se neopisuje.

**Účel.** Vyrobí čtyřpoložkový experimentální auth payload.

**Průběh.** Připraví proměnné s sub/secretVal, použije čtyřslovný transform, vezme první dvě slova, XOR s dvěma pevnými protokolovými konstantami a vrátí jejich LE `bytes`.

**Výsledek.** `List<int>` délky 4.

**Vedlejší účinky.** Čistý výpočet, bez BLE zápisu.

**Chyby a omezení.** Nekontroluje vstupní délku nebo úspěšnou autorizaci; vendor správnost není doložena tímto čtením.

**Souběh a životní cyklus.** Synchronní, default je statický symbol, ne odvozená `sessionKey`.

**Návaznosti.** Vlastní `performHandshake` a přijatý A1 parent používají sub 0x1A.

**Ruční příklad L2BLE-20 — NOT_EXECUTED.** Vrácené 4 položky nejsou serverový ACK ani potvrzení přijetí senzorem.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  static List<int> usefulFunction(
      List<int> uid, int sub, {int secretVal = secret,}) {
    final vars = _prepareVariables(uid, sub, secretVal);
    final crypto = _processCrypto(vars);
    final low = crypto[0]; // f4
    final high = crypto[1]; // f3

    final r1 = (low ^ 0x4163) & 0xFFFF;
    final r2 = (high ^ 0x4344) & 0xFFFF;

    return [
      r1 & 0xFF,
      (r1 >> 8) & 0xFF,
      r2 & 0xFF,
      (r2 >> 8) & 0xFF,
    ];
  }
```

<a id="symbol-25bd413701dbece9"></a>

## `Libre2PlusBleDriver.performHandshake`

**Identita:** `SYMBOL-25bd413701dbece9`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 621–693.

**Deklarace:** `Future<void> performHandshake(List<int> uid)`

**Vstupy a typy.** `List<int>` uid, vlastní metoda vyžaduje alespoň 8 položek a dostupné `_charF001`.

**Účel.** Vyzkoušel by dvě laboratorní varianty F001 zprávy.

**Průběh.** Bez char nebo krátký UID log/return. Spočítá auth sub 1A. A je 12 B se 6 UID byty, B 20 B s 8 UID byty a 6 Random() položkami. Před každou nulová `f001Response`; await write s response a čeká 3 s. Chybu write každé varianty loguje a pokračuje; B zkusí i po přítomné odpovědi A. Na konci obecný log complete.

**Výsledek.** `Future<void>`, bez bool úspěchu a bez nastavení AES polí nebo `sensorUid`.

**Vedlejší účinky.** BLE write a čekání by nastaly při volání; zde metoda nebyla spuštěna.

**Chyby a omezení.** Response se jen kontroluje na null v logu, nevaliduje ACK/status. Random() není označen Random.secure; žádná vendor/crypto záruka. Před/po try může chyba `_log`/helperu uniknout.

**Souběh a životní cyklus.** Bez mutexu/generace a kontroly `dispose` po čekání. Veřejný UID list se nekopíruje pro celou metodu.

**Návaznosti.** Jde o veřejnou laboratorní metodu; v aktuálním literal lib hledání nebyl nalezen externí caller `performHandshake`.

**Ruční příklad L2BLE-21 — NOT_EXECUTED.** Odpověď A nepřeskočí B; log complete po obou pokusech není potvrzená relace.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  Future<void> performHandshake(List<int> uid) async {
    if (_charF001 == null) {
      _log('❌ F001 not available');
      return;
    }
    if (uid.length < 8) {
      _log('❌ UID too short (need 8 bytes, got ${uid.length})');
      return;
    }

    final auth1A = usefulFunction(uid, 0x1A);
    _log('auth1A (usefulFunction 0x1A): ${_bytesToHex(auth1A)}');

    // ── Varianta A (12B): cmd + auth4B + uid6B ──
    _log('');
    _log('=== F001 Handshake Varianta A (12B) ===');
    final payloadA = Uint8List(12);
    payloadA[0] = 0x01; // start streaming
    payloadA[1] = 0x00;
    payloadA[2] = auth1A[0];
    payloadA[3] = auth1A[1];
    payloadA[4] = auth1A[2];
    payloadA[5] = auth1A[3];
    for (int i = 0; i < 6; i++) {
      payloadA[6 + i] = uid[i];
    }
    _log('Challenge A: ${_bytesToHex(payloadA)}');

    f001Response = null;
    try {
      await _charF001!.write(payloadA.toList(), withoutResponse: false);
      _log('Write A ✅');
      await Future<void>.delayed(const Duration(seconds: 3));
      _log('F001 response after A: '
          '${f001Response != null ? "received ✅" : "none ❌"}');
    } catch (e) {
      _log('Write A error: $e');
    }

    // ── Varianta B (20B): cmd + auth4B + uid8B + nonce6B ──
    _log('');
    _log('=== F001 Handshake Varianta B (20B) ===');
    final rng = Random();
    final payloadB = Uint8List(20);
    payloadB[0] = 0x01;
    payloadB[1] = 0x00;
    payloadB[2] = auth1A[0];
    payloadB[3] = auth1A[1];
    payloadB[4] = auth1A[2];
    payloadB[5] = auth1A[3];
    for (int i = 0; i < 8; i++) {
      payloadB[6 + i] = uid[i];
    }
    for (int i = 0; i < 6; i++) {
      payloadB[14 + i] = rng.nextInt(256);
    }
    _log('Challenge B: ${_bytesToHex(payloadB)}');

    f001Response = null;
    try {
      await _charF001!.write(payloadB.toList(), withoutResponse: false);
      _log('Write B ✅');
      await Future<void>.delayed(const Duration(seconds: 3));
      _log('F001 response after B: '
          '${f001Response != null ? "received ✅" : "none ❌"}');
    } catch (e) {
      _log('Write B error: $e');
    }

    _log('');
    _log('=== Handshake complete ===');
    _log('Watching F002 for changes...');
  }
```

<a id="symbol-7cb48087fd8e36f3"></a>

## `Libre2PlusBleDriver.performAesHandshake.@listen:1`

**Identita:** `SYMBOL-7cb48087fd8e36f3`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 767–782.

**Deklarace:** `(value) { ... }`

**Typ callbacku v této vazbě:** `void Function(List<int> value)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontextový typ void Function(`List<int>` value).

**Účel.** Vybere nonce z F001 eventu pro přijatý AES parent.

**Průběh.** Loguje payload. Jen neprázdné value s byte 0=0x21 a délkou ≥9 převede `bytes` 1–8 na `Uint8List` a jednou dokončí completer. Při délce alespoň 12 zbylé status `bytes` pouze loguje; nevyžaduje je. Jiná data jen diagnosticky vypíše.

**Výsledek.** void, event může splnit completer.

**Vedlejší účinky.** Log a dokončení lokálního completeru.

**Chyby a omezení.** Nevaliduje konkrétní status nebo request generation. Délka 9–11 také vyhoví. Chyby callbackového logu nejsou lokálně chyceny.

**Souběh a životní cyklus.** Completer se dokončí nejvýše jednou; souvislosti zrušení/timeoutu vlastní původní parent.

**Návaznosti.** Listener uvnitř již přijaté `performAesHandshake`; parent beze změny.

**Ruční příklad L2BLE-22 — NOT_EXECUTED.** Devítibajtový event s 0x21 může dodat nonce bez status `bytes`; to není nový důkaz úspěšného vendor handshaku.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
    final sub = _charF001!.onValueReceived.listen((value) {
      final hex = _bytesToHex(value);
      _log('F001 response (${value.length}B): $hex');

      if (value.isNotEmpty && value[0] == 0x21 && value.length >= 9) {
        final nonce = Uint8List.fromList(value.sublist(1, 9));
        _log('✅ Sensor Nonce (0x21): ${_bytesToHex(nonce)}');
        if (value.length >= 12) {
          _log('  Status bytes: ${_bytesToHex(value.sublist(9))}');
        }
        if (!completer.isCompleted) completer.complete(nonce);
      } else {
        _log('  (unexpected response byte[0]='
            '0x${value.isNotEmpty ? value[0].toRadixString(16) : "??"})');
      }
    });
```

<a id="symbol-dbef5d55d6c82cf5"></a>

## `Libre2PlusBleDriver.performAesHandshake.@onTimeout:1`

**Identita:** `SYMBOL-dbef5d55d6c82cf5`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 790–794.

**Deklarace:** `() { ... throw TimeoutException(...); }`

**Typ callbacku v této vazbě:** `FutureOr<Uint8List> Function()`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Bez parametrů; kontext `FutureOr<Uint8List>` Function(), reálně větev končí throw.

**Účel.** Ukončí čekání parenta časovou výjimkou.

**Průběh.** Zaloguje 10 s timeout a doplňkový text, potom vyhodí `TimeoutException` bez náhradních nonce `bytes`.

**Výsledek.** Návratová hodnota nevznikne; throw.

**Vedlejší účinky.** Diagnostika a výjimka.

**Chyby a omezení.** Logový dotaz na jinou aplikaci není zjištění příčiny timeoutu. Pokud log selže, může být chybou jiná výjimka.

**Souběh a životní cyklus.** Samotná timeout větev neruší zdrojový hardware; parent má vlastní již přijatý cleanup.

**Návaznosti.** `Future`.timeout `callback` v přijaté `performAesHandshake`.

**Ruční příklad L2BLE-23 — NOT_EXECUTED.** Timeout nevyrobí prázdný platný nonce a sám nepotvrzuje, která aplikace drží spojení.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
        onTimeout: () {
          _log('⏱ Timeout (10s) — no 0x21 response');
          _log('  Juggluco stále drží session?');
          throw TimeoutException('No F001 0x21 response');
        },
```

<a id="symbol-289f2ff024fc70ea"></a>

## `Libre2PlusBleDriver.aesDecryptF002`

**Identita:** `SYMBOL-289f2ff024fc70ea`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 830–849.

**Deklarace:** `Future<Uint8List?> aesDecryptF002(List<int> encrypted)`

**Vstupy a typy.** `List<int>` encrypted; čte `sessionKey`, `sensorNonce` a int counter.

**Účel.** Deleguje pokus dekódování nativnímu kanálu.

**Průběh.** Při null key/nonce null. Invoke decryptF002 s `TypedData` encrypted/key/nonce a nynějším counter. Po úspěšném návratu platformy counter zvýší, teprve pak převádí výsledek `List` na `Uint8List`. Catch loguje a vrací null.

**Výsledek.** `Future<Uint8List?>`; null není totéž jako validní prázdný obsah.

**Vedlejší účinky.** Platformní volání a lokální counter; nebylo vykonáno.

**Chyby a omezení.** Nehlídá délku key/nonce/frame, autentizaci, counter rozsah nebo klinickou validitu. Chyba převodu výsledku nastane až po counter++; chyba platformy před ním. Catch `_log` může sám selhat po `dispose`.

**Souběh a životní cyklus.** Více paralelních volání může odeslat stejný původní counter. Po await není generation/closed/session check; `disconnect` nebo nový handshake může mezitím stav změnit.

**Návaznosti.** `_tryAesDecrypt`; nativní MainActivity dispatcher předá typed `bytes` a Kotlin Int, vlastní AES algoritmus se znovu neověřuje.

**Ruční příklad L2BLE-24 — NOT_EXECUTED.** Platforma vrátí nesprávný typ: counter už mohl vzrůst, ale výsledek skončí null.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  Future<Uint8List?> aesDecryptF002(List<int> encrypted) async {
    if (sessionKey == null || sensorNonce == null) return null;

    try {
      final r = await _cryptoChannel.invokeMethod<dynamic>(
        'decryptF002',
        {
          'sessionKey': sessionKey!,
          'encrypted': Uint8List.fromList(encrypted),
          'sensorNonce': sensorNonce!,
          'counter': _packetCounter,
        },
      );
      _packetCounter++;
      return Uint8List.fromList(List<int>.from(r as List));
    } catch (e) {
      _log('AES decrypt error: $e');
      return null;
    }
  }
```

<a id="symbol-d9b979643cdba671"></a>

## `Libre2PlusBleDriver.setPatchInfo`

**Identita:** `SYMBOL-d9b979643cdba671`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 854–860.

**Deklarace:** `void setPatchInfo(List<int> info)`

**Vstupy a typy.** Povinný `List<int>` info.

**Účel.** Uloží kopii metadat pro pozdější přijatý A1 parent.

**Průběh.** `patchInfo`=`List`.from(info), loguje `hex`; při délce>5 loguje také položku 5. Žádná kontrola konkrétního prefixu nebo délky.

**Výsledek.** void.

**Vedlejší účinky.** Mění veřejné `patchInfo`, vypisuje diagnostiku.

**Chyby a omezení.** Název from NFC nezaručuje původ argumentu; Debug má i vestavěný fallback. Pokud log selže, kopie už může být přiřazená.

**Souběh a životní cyklus.** Kopie omezuje přímou mutaci původního argumentu; pole samotné je veřejné a přežívá `disconnect`.

**Návaznosti.** Debug guided connect předá NFC text převedený z `hex`; A1 action může doplnit vestavěný vzorek.

**Ruční příklad L2BLE-25 — NOT_EXECUTED.** `List` délky 5 se uloží, ale větev položky 5 se neprovede.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  void setPatchInfo(List<int> info) {
    patchInfo = List<int>.from(info);
    _log('PatchInfo set: ${_bytesToHex(info)}');
    if (info.length > 5) {
      _log('  y param (byte[5]): 0x${info[5].toRadixString(16)}');
    }
  }
```

<a id="symbol-ef620f2ce47aea55"></a>

## `Libre2PlusBleDriver.performA1Handshake.@listen:1`

**Identita:** `SYMBOL-ef620f2ce47aea55`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 899–904.

**Deklarace:** `(value) { ... }`

**Typ callbacku v této vazbě:** `void Function(List<int> value)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontextový typ void Function(`List<int>` value).

**Účel.** Shromáždí F001 eventy pro přijatý A1 parent.

**Průběh.** Hex/log a diagnostiku prvního bajtu nebo zástupného znaku diagnostika, potom přidá `List`.from(value) do responseBuffer. Prázdné listy nefiltruje.

**Výsledek.** void.

**Vedlejší účinky.** Log a neomezený lokální responseBuffer.

**Chyby a omezení.** Neověřuje nonce, ACK, délku nebo vazbu na konkrétní write.

**Souběh a životní cyklus.** Callback nemá vlastní catch/generation; dobu existence listeneru určuje parent.

**Návaznosti.** Listener uvnitř přijaté `performA1Handshake`.

**Ruční příklad L2BLE-26 — NOT_EXECUTED.** Prázdná odpověď je v bufferu, ale pozdější `where` predikát ji nemusí přijmout.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
    final sub = _charF001!.onValueReceived.listen((value) {
      final hex = _bytesToHex(value);
      _log('F001 response (${value.length}B): $hex');
      _log('  byte[0]=0x${value.isNotEmpty ? value[0].toRadixString(16) : "??"}');
      responseBuffer.add(List<int>.from(value));
    });
```

<a id="symbol-3669422387d63734"></a>

## `Libre2PlusBleDriver.performA1Handshake.@where:1`

**Identita:** `SYMBOL-3669422387d63734`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 931–931.

**Deklarace:** `(r) => r.isNotEmpty && r[0] == 0xA2`

**Typ callbacku v této vazbě:** `bool Function(List<int> r)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontext bool Function(`List<int>` r).

**Účel.** Vybere kandidáty A2 odpovědi.

**Průběh.** Vyžaduje pouze neprázdnost a první byte A2; dále parent bere firstOrNull.

**Výsledek.** Bool.

**Vedlejší účinky.** Čistý predikát.

**Chyby a omezení.** Nemá minimální další délku nebo statusový test.

**Souběh a životní cyklus.** Synchronní, neporovnává čas nebo request ID.

**Návaznosti.** responseBuffer.where v přijatém A1 parentu.

**Ruční příklad L2BLE-27 — NOT_EXECUTED.** Jednopoložkový list [0xA2] tomuto filtru vyhoví.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
        .where((r) => r.isNotEmpty && r[0] == 0xA2)
```

<a id="symbol-7aed99cb2d7775f3"></a>

## `Libre2PlusBleDriver.performA1Handshake.@where:2`

**Identita:** `SYMBOL-7aed99cb2d7775f3`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 983–983.

**Deklarace:** `(r) => r.length >= 9 && (r.isEmpty || r[0] != 0xA2)`

**Typ callbacku v této vazbě:** `bool Function(List<int> r)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontext bool Function(`List<int>` r).

**Účel.** Vybere kandidátní odpověď pro extrakci nonce.

**Průběh.** Délka≥9 a první byte není A2; r.isEmpty je při splněné délce nedosažitelná kladná alternativa. Nevyžaduje 0x21. Parent bere první vyhovující list.

**Výsledek.** Bool.

**Vedlejší účinky.** Čistý predikát.

**Chyby a omezení.** Libovolný jiný prefix s dostatečnou délkou projde; nejde o vendor ověření statusu.

**Souběh a životní cyklus.** Synchronní, bez kontroly stáří/generace zprávy.

**Návaznosti.** Druhý responseBuffer.where v přijatém A1 parentu.

**Ruční příklad L2BLE-28 — NOT_EXECUTED.** Devítipoložkový list s prefixem jiným než A2 projde i bez 0x21.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
        .where((r) => r.length >= 9 && (r.isEmpty || r[0] != 0xA2))
```

<a id="symbol-34b94bdcb5d24b64"></a>

## `Libre2PlusBleDriver.disconnect`

**Identita:** `SYMBOL-34b94bdcb5d24b64`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1046–1068.

**Deklarace:** `Future<void> disconnect()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Provede sekvenční cleanup a reset vybrané části instance.

**Průběh.** Awaituje cancel tří uložených subs, potom je nulová. Device.disconnect má vlastní catch. Poté vymaže device/chars, connected, buffer, lastPacket, F001 response, key/nonce a counter. PatchInfo, `sensorUid`, `detectedServiceUuid` a historie nechává. Závěrem loguje.

**Výsledek.** `Future<void>`; nevymaže celou historii nebo metadata senzoru.

**Vedlejší účinky.** Ruší uložené subs, žádá odpojení a mění lokální pole.

**Chyby a omezení.** Chyba některého prvního cancel může zabránit zbývajícímu cleanupu; výjimka device `disconnect` se polkne. Finální log po uzavřeném controlleru může selhat i po resetu.

**Souběh a životní cyklus.** Neřeší zrušení už běžících platformních decrypt `Future` nebo lokálních handshake subscription držených v přijatých metodách.

**Návaznosti.** Debug `disconnect` akce; `dispose` tento logger používající tok záměrně nevolá.

**Ruční příklad L2BLE-29 — NOT_EXECUTED.** Po úspěšném běžném `disconnect` je `hasAesSession` false, ale stará `patchInfo`/`sensorUid` a zachycená historie mohou zůstat.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  Future<void> disconnect() async {
    await _f001Sub?.cancel();
    await _f002Sub?.cancel();
    await _connStateSub?.cancel();
    _f001Sub = null;
    _f002Sub = null;
    _connStateSub = null;
    try {
      await _device?.disconnect();
    } catch (_) {}
    _device = null;
    _charF001 = null;
    _charF002 = null;
    _connected = false;
    _assemblyBuffer = [];
    _lastFullPacket = null;
    f001Response = null;
    sessionKey = null;
    sensorNonce = null;
    _packetCounter = 0;
    // patchInfo NOT cleared — survives across reconnects
    _log('Disconnected');
  }
```

<a id="symbol-6a41bc6000d95344"></a>

## `Libre2PlusBleDriver.analyzeF002Packets`

**Identita:** `SYMBOL-6a41bc6000d95344`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1071–1084.

**Deklarace:** `String analyzeF002Packets()`

**Vstupy a typy.** Bez argumentů, čte veřejné `f002Packets` a `assembledPackets`.

**Účel.** Shrne počty a shodu `hex` řetězců, ne glykémii.

**Průběh.** Prázdné raw fragments vrátí No fragments. Jinak sestaví počty; pokud assembled prázdné, bere set raw `hex`, jinak set assembled `hex`. Právě jedna odlišná hodnota znamená STATIC, ostatní CHANGING.

**Výsledek.** `String` s diagnostickou klasifikací.

**Vedlejší účinky.** Jen čte existující seznamy.

**Chyby a omezení.** Static/changing označuje shodu stringů, nikoli klinický trend, čerstvost, správnost nebo dešifrování.

**Souběh a životní cyklus.** Historie přežívá reconnect, takže popis může míchat více dřívějších relací; veřejné listy lze měnit i zvenku.

**Návaznosti.** Debug text a raw export diagnostiky; export zde nebyl spuštěn.

**Ruční příklad L2BLE-30 — NOT_EXECUTED.** Dva stejné `hex` v historii jsou STATIC i když timestampy různé.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  String analyzeF002Packets() {
    if (f002Packets.isEmpty) return 'No fragments';
    final info = '${f002Packets.length} frags, '
        '${assembledPackets.length} assembled';

    if (assembledPackets.isEmpty) {
      final uniqueHex = f002Packets.map((p) => p.hex).toSet();
      return '${uniqueHex.length == 1 ? "STATIC" : "CHANGING"} ($info)';
    }

    final uniqueAssembled =
        assembledPackets.map((p) => p.hex).toSet();
    return '${uniqueAssembled.length == 1 ? "STATIC" : "CHANGING"} ($info)';
  }
```

<a id="symbol-dcd70fabf8a6ac93"></a>

## `Libre2PlusBleDriver.analyzeF002Packets.@map:1`

**Identita:** `SYMBOL-dcd70fabf8a6ac93`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1077–1077.

**Deklarace:** `(p) => p.hex`

**Typ callbacku v této vazbě:** `String Function(F002Packet p)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontext `String` Function(`F002Packet` p).

**Účel.** Získá raw `hex` pro jedinečnost.

**Průběh.** Vrací p.hex beze změny; caller vytvoří toSet.

**Výsledek.** `String`.

**Vedlejší účinky.** Čisté čtení.

**Chyby a omezení.** Neparsuje, nenormalizuje formát a nekontroluje `bytes`.

**Souběh a životní cyklus.** Synchronní.

**Návaznosti.** Map větev raw fragmentů v `analyzeF002Packets`.

**Ruční příklad L2BLE-31 — NOT_EXECUTED.** AA a aa by byly odlišné stringy, pokud je někdo vloží do veřejného DTO/historie; tento `map` je nesjednotí.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
      final uniqueHex = f002Packets.map((p) => p.hex).toSet();
```

<a id="symbol-54b0a134e58eb437"></a>

## `Libre2PlusBleDriver.analyzeF002Packets.@map:2`

**Identita:** `SYMBOL-54b0a134e58eb437`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1082–1082.

**Deklarace:** `(p) => p.hex`

**Typ callbacku v této vazbě:** `String Function(F002Packet p)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontext `String` Function(`F002Packet` p).

**Účel.** Získá assembled `hex` pro jedinečnost.

**Průběh.** Stejný výraz pro jiný list; vlastní identita role se neslučuje s raw `map`.

**Výsledek.** `String`.

**Vedlejší účinky.** Čisté čtení.

**Chyby a omezení.** Neověřuje délku 46 nebo CRC sestaveného DTO.

**Souběh a životní cyklus.** Synchronní.

**Návaznosti.** Map větev `assembledPackets` v `analyzeF002Packets`.

**Ruční příklad L2BLE-32 — NOT_EXECUTED.** Pokud assembled existují, raw rozdíly se pro výsledný STATIC/CHANGING nepoužijí.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
        assembledPackets.map((p) => p.hex).toSet();
```

<a id="symbol-f75f4c02b089f47d"></a>

## `Libre2PlusBleDriver.dispose`

**Identita:** `SYMBOL-f75f4c02b089f47d`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1087–1099.

**Deklarace:** `void dispose()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zahájí uvolnění spojení a uzavření obou controllerů bez logovacího `disconnect`.

**Průběh.** Zavolá cancel uložených subs bez await; pokud device existuje, unawaited `disconnect`; potom close log a F002 controllerů bez await. Pole ani klíče explicitně nenulová a nevrací completion `Future`.

**Výsledek.** void, nikoli potvrzení dokončeného odpojení.

**Vedlejší účinky.** Žádá cancel/`disconnect` a close, ale nevymazává už zachycené listy.

**Chyby a omezení.** Nemá catch/generation/closed flag. Pozdní `callback` může zkusit log/add do zavřeného controlleru; async chyby se touto metodou nevracejí.

**Souběh a životní cyklus.** Neawaituje konec subscription nebo zařízení; není garantovaný konec všech již rozběhnutých handshake/decrypt úloh.

**Návaznosti.** Debug `dispose` a výměna instance před novým connect; nikoli již přijatý `connectDirect` cleanup.

**Ruční příklad L2BLE-33 — NOT_EXECUTED.** Ihned po `dispose` může lokální `isConnected` zůstat true, přestože bylo odpojení zahájeno.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  void dispose() {
    // T1.1 (baterie): odpoj GATT + zruš subscriptiony, jinak BLE spojení +
    // notifikace dat visí po odchodu z Debug stránky (drží rádio, blokují
    // oficiální Libre appku). NEvoláme disconnect() (ta zapisuje do
    // _logControlleru) — uklidíme přímo, ať se nepíše do zavíraného controlleru.
    _f001Sub?.cancel();
    _f002Sub?.cancel();
    _connStateSub?.cancel();
    final device = _device;
    if (device != null) unawaited(device.disconnect());
    _logController.close();
    _f002Controller.close();
  }
```

<a id="symbol-70107f99d44755d8"></a>

## `Libre2PlusBleDriver._bytesToHex`

**Identita:** `SYMBOL-70107f99d44755d8`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1101–1105.

**Deklarace:** `static String _bytesToHex(List<int> bytes)`

**Vstupy a typy.** Povinný `List<int>` `bytes`.

**Účel.** Zformátuje položky pro diagnostické řetězce.

**Průběh.** Map každé int přes base 16, minimální šířku 2 s nulou vlevo a uppercase, potom spojí pomlčkou.

**Výsledek.** `String`, pro prázdný list prázdný.

**Vedlejší účinky.** Bez I/O; volající následně může výsledek logovat.

**Chyby a omezení.** Nemaskuje položky na 8 bit; záporné nebo větší int nemusí dát přesně dvouznakový byte. Nejde o redakci identifikátoru.

**Souběh a životní cyklus.** Synchronní, neuchovává argument.

**Návaznosti.** Logování fragmentů, handshake payloadů, klíčových dat a testovací diagnostika.

**Ruční příklad L2BLE-34 — NOT_EXECUTED.** Umělé [1,256] odpovídají textu 01-100, nikoli automaticky dvěma validním 8bitovým položkám.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  static String _bytesToHex(List<int> bytes) {
    return bytes
        .map((b) => b.toRadixString(16).padLeft(2, '0').toUpperCase())
        .join('-');
  }
```

<a id="symbol-a1cde604f63b9f82"></a>

## `Libre2PlusBleDriver._bytesToHex.@map:1`

**Identita:** `SYMBOL-a1cde604f63b9f82`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1103–1103.

**Deklarace:** `(b) => b.toRadixString(16).padLeft(2, '0').toUpperCase()`

**Typ callbacku v této vazbě:** `String Function(int b)`. Typ vyplývá z konkrétního listeneru, generátoru, filtru nebo mapování; název role odlišuje vnořené jednotky.

**Vstupy a typy.** Kontext `String` Function(int b).

**Účel.** Vytvoří jeden `hex` token.

**Průběh.** Base 16→padLeft minimálně 2→uppercase; žádné andFF nebo truncation.

**Výsledek.** `String`.

**Vedlejší účinky.** Čistý převod.

**Chyby a omezení.** PadLeft neznamená přesnou délku 2 nebo validaci byte.

**Souběh a životní cyklus.** Synchronní.

**Návaznosti.** `List`.map v `_bytesToHex`.

**Ruční příklad L2BLE-35 — NOT_EXECUTED.** Hodnota 256 dává token 100; tuto šířku `callback` nezkrátí.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
        .map((b) => b.toRadixString(16).padLeft(2, '0').toUpperCase())
```

<a id="symbol-60e513bc588b3f9b"></a>

## `F002Packet`

**Identita:** `SYMBOL-60e513bc588b3f9b`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1109–1119.

**Deklarace:** `class F002Packet`

**Vstupy a typy.** Tři final pole: `String` `timestamp`, `String` `hex`, `List<int>` `bytes`.

**Účel.** Uchová diagnostický raw nebo sestavený záznam.

**Průběh.** Pouze konstruktor a reference; netvrdí délku 46, shodu `hex`/`bytes` nebo skutečný čas senzoru.

**Výsledek.** DTO.

**Vedlejší účinky.** Bez I/O nebo automatického parsování.

**Chyby a omezení.** Final list reference neznamená hlubokou neměnnost; `timestamp` není `DateTime` a běžní calleri do něj vkládají místní HH:mm:ss.

**Souběh a životní cyklus.** Životnost podle historie; instance sama seznam nekopíruje.

**Návaznosti.** F002 `callback` a assembler vytvářejí kopie `bytes` před konstrukcí; analyzátor čte `hex`.

**Ruční příklad L2BLE-36 — NOT_EXECUTED.** Ručně dodané nesouhlasné `hex` a `bytes` konstruktor sám neodmítne.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
class F002Packet {
  const F002Packet({
    required this.timestamp,
    required this.hex,
    required this.bytes,
  });

  final String timestamp;
  final String hex;
  final List<int> bytes;
}
```

<a id="symbol-7edf6b6f02644120"></a>

## `F002Packet.new`

**Identita:** `SYMBOL-7edf6b6f02644120`. **Zdroj:** `mobile/lib/core/drivers/libre2plus_ble_driver.dart`, řádky 1110–1114.

**Deklarace:** `const F002Packet({required this.timestamp, required this.hex, required this.bytes,});`

**Vstupy a typy.** Povinné `String` `timestamp`, `String` `hex` a `List<int>` `bytes`.

**Účel.** Vytvoří záznam bez validace obsahu.

**Průběh.** Uloží reference; vlastní kopie je odpovědností calleru.

**Výsledek.** Instance `F002Packet`.

**Vedlejší účinky.** Bez vedlejších účinků.

**Chyby a omezení.** Neověří formát hodin, byte rozsah nebo synchronizaci s `hex` stringem.

**Souběh a životní cyklus.** Synchronní konstrukce.

**Návaznosti.** F002 listener a `_handleF002Fragment`.

**Ruční příklad L2BLE-37 — NOT_EXECUTED.** Změna dodaného proměnlivého `bytes` listu se může projevit přes tuto referenci; volající driver běžně předává `List`.from kopii.

Doslovný výřez aktuálně vlastněné jednotky:

```dart
  const F002Packet({
    required this.timestamp,
    required this.hex,
    required this.bytes,
  });
```
