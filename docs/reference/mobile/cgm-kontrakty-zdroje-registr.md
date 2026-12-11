# CGM kontrakty, označené zdroje a továrny: všech 32 deklarací

[Technický tok a heuristika páru](../../technika/cgm-kontrakty-zdroje-registr.md) · [Libre 3 BLE](libre3-ble-zakladni-tok.md) · [Odlišné Libre 3 NFC výsledky](libre3-nfc-adaptery-a-metadata.md) · [Technická příručka](../../technika/README.md)

Vlastní rozsah tvoří celé `cgm_sensor_driver.dart` (129 řádků), `cgm_data_source.dart` (152 řádků) a `sensor_registry.dart` (79 řádků), doslovně čtené 5. listopadu 2026. Mají 32 existujících identit: tři enumy, extension, sedm tříd, čtyři explicitní konstruktory, deset getterů a sedm metod. Abstraktní deklarace a enumy nejsou vydávány za vykonané algoritmy.

**Metadata nejsou důkazem podpory zařízení.** Debug používá názvy a příznaky senzorů; true neznamená funkční driver. V aktuálním doslovném hledání `mobile/lib` nebyl nalezen externí caller manageru, jeho modelů ani obou továren. Jejich deklarace nejsou doloženou běžnou produkční orchestrací. Existující BLE/NFC a cloudové služby mají vlastní přezkum, který se zde nepřebírá znovu.

Všech 32 jednotek má plné parametry, výstup, chyby, čas, použití a neprovedený příklad. Čtyři další příklady patří technické heuristice. Všech 36 je `NOT_EXECUTED`; neproběhlo zařízení, import aplikace, parser/AST, analyzér ani test.

## Pole a úplné typy

| Vlastník | Pole | Typ | Inicializace / požadavek |
|---|---|---|---|
| `SensorActivationResult` | `success` | `bool` | povinné, final |
| `SensorActivationResult` | `bleMacAddress` | `String?` | null, final |
| `SensorActivationResult` | `blePin` | `String?` | null, final |
| `SensorActivationResult` | `sensorUid` | `String?` | null, final |
| `SensorActivationResult` | `error` | `String?` | null, final |
| `CgmManager` | `mode` | `ConnectionMode` | auto, final |
| `CgmManager` | `activeSourceType` | `CgmSourceType?` | null, měnitelné |
| `CgmManager` | `lastBleReading` | `GlucoseReading?` | null, měnitelné |
| `CgmManager` | `lastApiReading` | `GlucoseReading?` | null, měnitelné |
| `CgmManager` | `_glucoseController` | `StreamController<CgmReading>` | broadcast(), final; typ ručně odvozen z doslovného inicializátoru |
| `CgmReading` | `reading` | `GlucoseReading` | povinné, final |
| `CgmReading` | `source` | `CgmSourceType` | povinné, final |
| `GlucoseValidation` | `bleValue` | `double` | povinné, final |
| `GlucoseValidation` | `apiValue` | `double` | povinné, final |
| `GlucoseValidation` | `diff` | `double` | povinné, final |
| `GlucoseValidation` | `diffPercent` | `double` | povinné, final |
| `GlucoseValidation` | `isValid` | `bool` | povinné, final |
| `GlucoseValidation` | `bleTimestamp` | `DateTime` | povinné, final |
| `GlucoseValidation` | `apiTimestamp` | `DateTime` | povinné, final |

`GlucoseReading` z navazujícího souboru obsahuje `DateTime timestamp` a `double value`; komentář uvádí mmol/L. Tento manager jednotku neověřuje. Pole manageru nemají automatický account/server namespace nebo trvalou synchronizaci.

## Rozcestník

- [`SensorType`](#symbol-729410085bddd13e)
- [`SensorTypeExtension`](#symbol-c96051b33c469c55)
- [`SensorTypeExtension.displayName`](#symbol-1220e701fb2066d8)
- [`SensorTypeExtension.supportsNfc`](#symbol-2123cc775ddecfca)
- [`SensorTypeExtension.supportsBle`](#symbol-27e2038c843e5c0a)
- [`SensorTypeExtension.manufacturer`](#symbol-87e96b006391f42a)
- [`SensorTypeExtension.canonical`](#symbol-929b0281685ef965)
- [`SensorTypeExtension.selectableTypes`](#symbol-d205911b7fa4df9c)
- [`CgmSensorDriver`](#symbol-f033258ed41182f5)
- [`CgmSensorDriver.type`](#symbol-19683fa74fff9a66)
- [`CgmSensorDriver.glucoseStream`](#symbol-f1ffb1357e391506)
- [`CgmSensorDriver.startScanning`](#symbol-0dbbe0bc2dc0b348)
- [`CgmSensorDriver.stopScanning`](#symbol-e20dfcd09ce7131b)
- [`CgmSensorDriver.activateSensor`](#symbol-f8b87f21bde941d6)
- [`SensorActivationResult`](#symbol-85c4bc8f1bbf99b5)
- [`SensorActivationResult.new`](#symbol-8db453b3b4ad28c0)
- [`SensorRegistry`](#symbol-0e17cd25ddeb0845)
- [`SensorRegistry.getDriver`](#symbol-16daa3958fb7ea47)
- [`PenRegistry`](#symbol-c00e3df14161b772)
- [`PenRegistry.getDriver`](#symbol-2c00b40b34a7f151)
- [`ConnectionMode`](#symbol-88de5456dacf1a5a)
- [`CgmSourceType`](#symbol-d581964de8245a23)
- [`CgmManager`](#symbol-f5f23a8ebedb32ad)
- [`CgmManager.new`](#symbol-c174236f6c694f45)
- [`CgmManager.glucoseStream`](#symbol-a557a59d83547546)
- [`CgmManager.addReading`](#symbol-8dd4fcb231e522bc)
- [`CgmManager.validation`](#symbol-8ea34d6686636b2d)
- [`CgmManager.dispose`](#symbol-882a767a7c774ec8)
- [`CgmReading`](#symbol-b8359839d21de934)
- [`CgmReading.new`](#symbol-0a665705eb766908)
- [`GlucoseValidation`](#symbol-66655fd68617673e)
- [`GlucoseValidation.new`](#symbol-0baca0d94b05cc5e)

<a id="symbol-729410085bddd13e"></a>

## `SensorType`

**Úplná deklarace / smlouva:** `enum SensorType { freestyleLibre2Plus, freestyleLibre3, dexcomG6, dexcomG7, dexcomOnePlus, mock, none, libre3, libre2 }`

**Parametry a typy:** Devět pojmenovaných hodnot enumu; libre3/libre2 jsou samostatné legacy hodnoty.

**Účel:** Pojmenuje rodiny pro typové rozhraní, továrnu a debug zobrazení.

**Tok a rozhodování:** Deklaruje hodnoty, nikoli jejich připojovací implementace. Komentované @Deprecated není skutečná anotace nad hodnotou. Canonical převod provádí až extension getter.

**Výstup:** Hodnoty SensorType; nejsou výsledkem rozpoznání telefonu nebo senzoru.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Komentář Supported sensor families a existence Dexcom hodnot nezaručují implementované BLE čtení.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Debug drží vybraný typ a staví dropdown; továrna a implementace Libre3/Mock vracejí či přijímají typ.

**Příklad `CGMC-01`, `NOT_EXECUTED`:** SensorType.none je hodnota enumu; sama nezaručuje, že továrna vrátí null nebo že se zastaví čtení.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
enum SensorType {
  /// FreeStyle Libre 2 Plus (Gen2) — NFC + BLE
  /// NFC protocol: ISO 15693, custom A1 subcommands, Feistel auth
  freestyleLibre2Plus,

  /// FreeStyle Libre 3 — NFC + BLE (different protocol from Libre 2 Plus!)
  /// NFC: 0xA0/0xA8 commands, ECDH P-256 handshake
  freestyleLibre3,

  /// Dexcom G6 — BLE only (no NFC)
  dexcomG6,

  /// Dexcom G7 — BLE only (no NFC)
  dexcomG7,

  /// Dexcom ONE+ — BLE only (no NFC)
  dexcomOnePlus,

  /// Mock sensor for testing
  mock,

  /// No sensor selected
  none,

  // Legacy aliases (kept for backward compat with existing code)
  /// @Deprecated('Use freestyleLibre3 instead')
  libre3,

  /// @Deprecated('Use freestyleLibre2Plus instead')
  libre2,
}
```

<a id="symbol-c96051b33c469c55"></a>

## `SensorTypeExtension`

**Úplná deklarace / smlouva:** `extension SensorTypeExtension on SensorType`

**Parametry a typy:** Receiver SensorType; šest getterů včetně jednoho statického seznamu.

**Účel:** Přidá deklarativní popisky, příznaky, výrobce a kanonické mapování.

**Tok a rozhodování:** Gettery používají switch nad hodnotou enumu, bez dotazu na zařízení nebo runtime DI.

**Výstup:** Řetězce, bool hodnoty, SensorType a seznam typů.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Metadata nejsou důkazem ovladače, oprávnění, příjmu dat nebo klinické přesnosti.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Debug dropdown/text a SensorRegistry canonical; jiné gettery mají jen deklarovaný kontrakt.

**Příklad `CGMC-02`, `NOT_EXECUTED`:** Dexcom může mít supportsBle=true a přesto SensorRegistry vrátit mock driver.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
extension SensorTypeExtension on SensorType {
  /// Human-readable display name.
  String get displayName => switch (this) {
```

<a id="symbol-1220e701fb2066d8"></a>

## `SensorTypeExtension.displayName`

**Úplná deklarace / smlouva:** `String get displayName`

**Parametry a typy:** Receiver SensorType; žádné argumenty.

**Účel:** Vrátí pevný zobrazovací název typu.

**Tok a rozhodování:** Pět rodin má anglické obchodní názvy, mock Mock Sensor, none Žádný senzor a legacy Libre názvy končí (legacy). Neprovádí lokalizační lookup.

**Výstup:** Nenull String podle enumu.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Nezjišťuje skutečný model přiloženého senzoru a neověřuje dostupnost.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Debug dropdown pro selectableTypes.

**Příklad `CGMC-03`, `NOT_EXECUTED`:** SensorType.libre2 vrátí FreeStyle Libre 2 (legacy), nikoli automaticky popisek kanonického Libre 2 Plus.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  String get displayName => switch (this) {
        SensorType.freestyleLibre2Plus => 'FreeStyle Libre 2 Plus',
        SensorType.freestyleLibre3 => 'FreeStyle Libre 3',
        SensorType.dexcomG6 => 'Dexcom G6',
        SensorType.dexcomG7 => 'Dexcom G7',
        SensorType.dexcomOnePlus => 'Dexcom ONE+',
        SensorType.mock => 'Mock Sensor',
        SensorType.none => 'Žádný senzor',
        SensorType.libre3 => 'FreeStyle Libre 3 (legacy)',
        SensorType.libre2 => 'FreeStyle Libre 2 (legacy)',
      };
```

<a id="symbol-2123cc775ddecfca"></a>

## `SensorTypeExtension.supportsNfc`

**Úplná deklarace / smlouva:** `bool get supportsNfc`

**Parametry a typy:** Receiver SensorType.

**Účel:** Poskytne deklarovaný NFC příznak pro zobrazení.

**Tok a rozhodování:** True vrací pro obě FreeStyle hodnoty a oba legacy Libre aliasy; pro Dexcom, mock a none false.

**Výstup:** Bool z pevné tabulky.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Neptá se na NFC adaptér telefonu, zapnutí, oprávnění, firmware nebo úspěch aktivace.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Debug text řádku Senzor: NFC=… .

**Příklad `CGMC-04`, `NOT_EXECUTED`:** Libre3 má v této tabulce true i na telefonu bez NFC; getter telefon nekontroluje.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  bool get supportsNfc => switch (this) {
        SensorType.freestyleLibre2Plus => true,
        SensorType.freestyleLibre3 => true,
        SensorType.libre3 => true,
        SensorType.libre2 => true,
        _ => false,
      };
```

<a id="symbol-27e2038c843e5c0a"></a>

## `SensorTypeExtension.supportsBle`

**Úplná deklarace / smlouva:** `bool get supportsBle`

**Parametry a typy:** Receiver SensorType.

**Účel:** Poskytne deklarovaný BLE příznak.

**Tok a rozhodování:** Pouze none a mock vrátí false; všechny ostatní hodnoty včetně Dexcom a legacy true.

**Výstup:** Bool metadata, nikoli výsledek BLE relace.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** True nedokládá existenci konkrétního implementovaného driveru; registry Dexcom větev vrací MockCgmDriver.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Debug text Senzor: BLE=… .

**Příklad `CGMC-05`, `NOT_EXECUTED`:** SensorType.dexcomG7 vrátí true; podle této hodnoty nelze vyhlásit fungující přímé Dexcom BLE.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  bool get supportsBle => switch (this) {
        SensorType.none => false,
        SensorType.mock => false,
        _ => true,
      };
```

<a id="symbol-87e96b006391f42a"></a>

## `SensorTypeExtension.manufacturer`

**Úplná deklarace / smlouva:** `String get manufacturer`

**Parametry a typy:** Receiver SensorType.

**Účel:** Vybere pevné jméno výrobce pro metadata.

**Tok a rozhodování:** Libre včetně aliasů vrací Abbott, tři Dexcom varianty Dexcom a mock/none prázdný text.

**Výstup:** String, případně prázdný.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Není to výsledek skenu ani detekce výrobce.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Debug text za NFC/BLE příznaky.

**Příklad `CGMC-06`, `NOT_EXECUTED`:** Typ none vrátí prázdný řetězec, nikoli chybovou zprávu.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  String get manufacturer => switch (this) {
        SensorType.freestyleLibre2Plus ||
        SensorType.freestyleLibre3 ||
        SensorType.libre3 ||
        SensorType.libre2 =>
          'Abbott',
        SensorType.dexcomG6 ||
        SensorType.dexcomG7 ||
        SensorType.dexcomOnePlus =>
          'Dexcom',
        _ => '',
      };
```

<a id="symbol-929b0281685ef965"></a>

## `SensorTypeExtension.canonical`

**Úplná deklarace / smlouva:** `SensorType get canonical`

**Parametry a typy:** Receiver SensorType.

**Účel:** Sjednotí dvě historické hodnoty pro výběr driveru.

**Tok a rozhodování:** libre3 mapuje na freestyleLibre3, libre2 na freestyleLibre2Plus; ostatní vrací beze změny. Neprovádí změnu uložených dat.

**Výstup:** SensorType.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Je to mapování kódového označení, ne důkaz stejného hardwarového protokolu.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** SensorRegistry.getDriver po přednostní mockCgm větvi.

**Příklad `CGMC-07`, `NOT_EXECUTED`:** SensorType.libre2.canonical je freestyleLibre2Plus; původní enum proměnná se sama nepřepíše.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  SensorType get canonical => switch (this) {
        SensorType.libre3 => SensorType.freestyleLibre3,
        SensorType.libre2 => SensorType.freestyleLibre2Plus,
        _ => this,
      };
```

<a id="symbol-d205911b7fa4df9c"></a>

## `SensorTypeExtension.selectableTypes`

**Úplná deklarace / smlouva:** `static List<SensorType> get selectableTypes`

**Parametry a typy:** Žádné argumenty, statický getter extension.

**Účel:** Sestaví pevné pořadí položek debug výběru.

**Tok a rozhodování:** Vrátí novou list literal s freestyleLibre2Plus, freestyleLibre3, dexcomG6, dexcomG7, dexcomOnePlus; bez mock, none a aliasů.

**Výstup:** `List<SensorType>` s pěti položkami.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Seznam nefiltruje skutečně implementované nebo dostupné drivery a není obalen jako unmodifiable.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Debug `DropdownButtonFormField<SensorType>` při sestavení menu.

**Příklad `CGMC-08`, `NOT_EXECUTED`:** Odstranění položky z jednoho vráceného seznamu nemění enum; další getter znovu sestaví list literal.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  static List<SensorType> get selectableTypes => [
        SensorType.freestyleLibre2Plus,
        SensorType.freestyleLibre3,
        SensorType.dexcomG6,
        SensorType.dexcomG7,
        SensorType.dexcomOnePlus,
      ];
```

<a id="symbol-f033258ed41182f5"></a>

## `CgmSensorDriver`

**Úplná deklarace / smlouva:** `abstract class CgmSensorDriver`

**Parametry a typy:** Dva abstraktní gettery type/glucoseStream a tři abstraktní metody start/stop/activate.

**Účel:** Vymezí společný typ CGM driveru bez vlastní implementace transportu.

**Tok a rozhodování:** Potomci dodají typ, proud, zahájení/zastavení a bool aktivace; základ nemá konkrétní stav, timeout, cancel nebo kontrolu oprávnění.

**Výstup:** Abstraktní kontrakt; ne instance připraveného senzoru.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Z těchto deklarací nelze odvodit konkrétní potvrzení aktivace, příjem dat nebo jednotnou chybovou politiku.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Libre3BleDriver a MockCgmDriver dědí tento základ; SensorRegistry vrací jeho typ.

**Příklad `CGMC-09`, `NOT_EXECUTED`:** Stejné rozhraní nevytváří stejný způsob aktivace v mock a skutečném driveru.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
abstract class CgmSensorDriver {
  SensorType get type;
  Stream<GlucoseReading> get glucoseStream;
```

<a id="symbol-19683fa74fff9a66"></a>

## `CgmSensorDriver.type`

**Úplná deklarace / smlouva:** `SensorType get type;`

**Parametry a typy:** Žádné argumenty; implementace potomka vrací SensorType.

**Účel:** Požaduje typové označení driveru.

**Tok a rozhodování:** Abstraktní getter nemá vlastní větev ani detekci.

**Výstup:** SensorType dodané potomkem.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Nedokládá identitu připojeného kusu senzoru.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Libre3BleDriver implementuje legacy libre3; MockCgmDriver mock.

**Příklad `CGMC-10`, `NOT_EXECUTED`:** Návrat legacy libre3 lze kanonizovat extension getterem, ale samotný type to zde neprovádí.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  SensorType get type;
```

<a id="symbol-f1ffb1357e391506"></a>

## `CgmSensorDriver.glucoseStream`

**Úplná deklarace / smlouva:** `Stream<GlucoseReading> get glucoseStream;`

**Parametry a typy:** Žádné argumenty; GlucoseReading nese DateTime timestamp a double value.

**Účel:** Požaduje proud hodnot pro spotřebitele.

**Tok a rozhodování:** Rozhraní nestanoví buffer, replay, chyby, frekvenci ani vlastnictví subscription.

**Výstup:** `Stream<GlucoseReading>` podle implementace.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Přítomnost streamu neznamená přihlášeného listenera, novou hodnotu ani trvalý zápis.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Implementace Libre3 a Mock poskytují vlastní proudy.

**Příklad `CGMC-11`, `NOT_EXECUTED`:** Čtení getteru samo podle tohoto kontraktu není potvrzením spuštěného skenu.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  Stream<GlucoseReading> get glucoseStream;
```

<a id="symbol-0dbbe0bc2dc0b348"></a>

## `CgmSensorDriver.startScanning`

**Úplná deklarace / smlouva:** `Future<void> startScanning();`

**Parametry a typy:** Žádné argumenty.

**Účel:** Požaduje asynchronní vstup do zahájení podle konkrétní implementace.

**Tok a rozhodování:** Nemá vlastní tělo, retry, timeout ani logiku permission request.

**Výstup:** `Future<void>`, jejíž přesný dokončovací význam musí určit potomek.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Není zde společná záruka, že Future skončí až po prvním měření.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Konkrétní drivery implementují metodu; jejich existující karty zůstávají oddělené.

**Příklad `CGMC-12`, `NOT_EXECUTED`:** Dokončený abstraktní start kontrakt sám nedokládá validní hodnotu nebo aktivovaný senzor.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  Future<void> startScanning();
```

<a id="symbol-e20dfcd09ce7131b"></a>

## `CgmSensorDriver.stopScanning`

**Úplná deklarace / smlouva:** `Future<void> stopScanning();`

**Parametry a typy:** Žádné argumenty.

**Účel:** Požaduje asynchronní zastavení podle konkrétního driveru.

**Tok a rozhodování:** Abstraktní deklarace neurčuje, které subscription nebo spojení se ruší.

**Výstup:** `Future<void>` implementace.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Neimplikuje výmaz uložených hodnot, uzavření všech proudů nebo odvolání účtu.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Libre3 a Mock mají vlastní implementace a samostatné přijaté smlouvy.

**Příklad `CGMC-13`, `NOT_EXECUTED`:** Z tohoto podpisu nelze tvrdit, že po návratu skončily všechny možné pozdní callbacky.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  Future<void> stopScanning();
```

<a id="symbol-f8b87f21bde941d6"></a>

## `CgmSensorDriver.activateSensor`

**Úplná deklarace / smlouva:** `Future<bool> activateSensor(Uint8List nfcData);`

**Parametry a typy:** Povinné Uint8List nfcData; rozhraní nevaliduje délku ani obsah.

**Účel:** Požaduje aktivační operaci se vstupními bajty.

**Tok a rozhodování:** Nemá vlastní protokol nebo parser; potomek určí význam bool a chyb.

**Výstup:** `Future<bool>`, nikoli SensorActivationResult.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Neprokazuje kompatibilitu bajtů, zařízení nebo klinickou správnost dat.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Konkrétní driver, nikoli CgmManager; jeho přijatá implementace se zde nepřejímá znovu.

**Příklad `CGMC-14`, `NOT_EXECUTED`:** Bool výsledek tohoto rozhraní nelze automaticky zaměnit za obecný DTO s PIN/MAC.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  Future<bool> activateSensor(Uint8List nfcData);
```

<a id="symbol-85c4bc8f1bbf99b5"></a>

## `SensorActivationResult`

**Úplná deklarace / smlouva:** `class SensorActivationResult`

**Parametry a typy:** Pět final polí: bool success; String? bleMacAddress, blePin, sensorUid, error.

**Účel:** Definuje samostatný kontejner aktivačních metadat.

**Tok a rozhodování:** Pouze konstruktor a pole; žádná serializace, validace formátu, vazba na stream nebo uložení. V aktuálním literal lib hledání nebyl mimo vlastní deklaraci doložen uživatel tohoto jména.

**Výstup:** DTO, nikoli provedená NFC aktivace.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Nesmí se zaměnit s odlišnými Libre3ActivationResult nebo bool rozhraní activateSensor.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Jen vlastní deklarace a konstruktor podle aktuálního doslovného hledání.

**Příklad `CGMC-15`, `NOT_EXECUTED`:** success=true a neprázdné error konstruktor sám nezakazuje; konzistence je odpovědností volajícího.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
class SensorActivationResult {
  final bool success;
  final String? bleMacAddress;
```

<a id="symbol-8db453b3b4ad28c0"></a>

## `SensorActivationResult.new`

**Úplná deklarace / smlouva:** `const SensorActivationResult({required this.success, this.bleMacAddress, this.blePin, this.sensorUid, this.error,});`

**Parametry a typy:** Povinné bool success; čtyři volitelné String? parametry s výchozím null.

**Účel:** Vytvoří kontejner bez dalšího protokolového zpracování.

**Tok a rozhodování:** Přiřadí argumenty beze změny; neparsuje MAC/PIN/UID a nic neukládá.

**Výstup:** Instance SensorActivationResult.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Nevynucuje soulad success/error ani přítomnost PIN při úspěchu.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Nové aktuální použití mimo vlastní deklaraci nedoloženo.

**Příklad `CGMC-16`, `NOT_EXECUTED`:** Vynechaný blePin zůstane null; není to potvrzení, že aktivace PIN nepotřebuje.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  const SensorActivationResult({
    required this.success,
    this.bleMacAddress,
    this.blePin,
    this.sensorUid,
    this.error,
  });
```

<a id="symbol-0e17cd25ddeb0845"></a>

## `SensorRegistry`

**Úplná deklarace / smlouva:** `class SensorRegistry`

**Parametry a typy:** Statická getDriver a žádná vlastní pole nebo cache.

**Účel:** Seskupí továrnu typu CgmSensorDriver.

**Tok a rozhodování:** Třída nepřipojuje transport sama; getDriver pouze vybírá a vytváří instance podle flagu/typu. Není doložen externí caller v aktuální lib.

**Výstup:** Jmenný prostor továrny, nikoli DI registrace nebo připojený senzor.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Komentář factory není důkazem užití touto aplikací; injection má vlastní explicitní drivery.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Pouze vlastní deklarace a getDriver; externí lib použití nenalezeno.

**Příklad `CGMC-17`, `NOT_EXECUTED`:** Existence SensorRegistry není tvrzením, že běžné přihlášení touto továrnou vybírá skutečný senzor.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
class SensorRegistry {
  static CgmSensorDriver getDriver({
    required SensorType type,
```

<a id="symbol-16daa3958fb7ea47"></a>

## `SensorRegistry.getDriver`

**Úplná deklarace / smlouva:** `static CgmSensorDriver getDriver({required SensorType type, required MockCgmService mockCgmService, required GlucoseReadingDao glucoseReadingDao, required PermissionService permissionService, required UserSettingsService settingsService,})`

**Parametry a typy:** Pět povinných named parametrů: SensorType type a čtyři uvedené služby/DAO, bez vlastního GetIt lookupu.

**Účel:** Vytvoří konkrétní návratovou implementaci, nikoli spuštěný sken.

**Tok a rozhodování:** AppConfig.mockCgm má přednost a vrací MockCgmDriver. Jinak kanonizuje typ. Libre3 i Libre2Plus vrací Libre3BleDriver s permission/settings. Tři Dexcom hodnoty i default mock/none vrací MockCgmDriver s mockService/DAO. Alias case po canonical zůstává jen redundantní větev.

**Výstup:** CgmSensorDriver; může být mock i pro reálně pojmenovaný typ.

**Účinky:** Vytvoří novou instanci vybraného driveru; nevrací sdílenou registry cache.

**Chyby a nepřítomné údaje:** Libre2Plus větev není jeho vlastní implementace a Dexcom BLE je zde TODO. Neověřuje kompatibilitu ani oprávnění a nevolá startScanning/activateSensor.

**Čas a životnost:** Synchronní metoda bez catch nebo lifecycle vlastnictví vytvořené instance; následné start/stop řídí případný volající.

**Použití a volající:** V prohledané aktuální lib není doložen externí caller továrny.

**Příklad `CGMC-18`, `NOT_EXECUTED`:** type=dexcomG7 bez mock flagu stále vrátí MockCgmDriver; supportsBle=true tento výsledek nemění.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  static CgmSensorDriver getDriver({
    required SensorType type,
    required MockCgmService mockCgmService,
    required GlucoseReadingDao glucoseReadingDao,
    required PermissionService permissionService,
    required UserSettingsService settingsService,
  }) {
    if (AppConfig.mockCgm) {
      return MockCgmDriver(
        cgmService: mockCgmService,
        dao: glucoseReadingDao,
      );
    }

    // Resolve legacy aliases
    final canonical = type.canonical;

    switch (canonical) {
      case SensorType.freestyleLibre3:
      case SensorType.libre3:
        return Libre3BleDriver(
          permissionService: permissionService,
          settingsService: settingsService,
        );

      case SensorType.freestyleLibre2Plus:
      case SensorType.libre2:
        // TODO(M65+): Libre2PlusBleDriver when BLE streaming implemented
        return Libre3BleDriver(
          permissionService: permissionService,
          settingsService: settingsService,
        );

      // Dexcom types — not yet implemented
      case SensorType.dexcomG6:
      case SensorType.dexcomG7:
      case SensorType.dexcomOnePlus:
        // TODO(future): DexcomBleDriver
        return MockCgmDriver(
          cgmService: mockCgmService,
          dao: glucoseReadingDao,
        );

      default:
        return MockCgmDriver(
          cgmService: mockCgmService,
          dao: glucoseReadingDao,
        );
    }
  }
```

<a id="symbol-c00e3df14161b772"></a>

## `PenRegistry`

**Úplná deklarace / smlouva:** `class PenRegistry`

**Parametry a typy:** Statická getDriver, bez vlastních polí nebo DI registrace.

**Účel:** Seskupí starší továrnu per vedle CGM továrny.

**Tok a rozhodování:** Nevolá čtení; konkrétní větev volí getDriver. V aktuálním lib hledání není doložen externí caller jména.

**Výstup:** Jmenný prostor, ne skutečný sken.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Není totožná s explicitně registrovaným NovoPen6NfcDriver ani se skutečným scan panelem.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Pouze vlastní deklarace a metoda.

**Příklad `CGMC-19`, `NOT_EXECUTED`:** Sama přítomnost PenRegistry neprokazuje funkční NFC všech typů pera.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
class PenRegistry {
  static InsulinPenDriver getDriver({
    required PenType type,
```

<a id="symbol-2c00b40b34a7f151"></a>

## `PenRegistry.getDriver`

**Úplná deklarace / smlouva:** `static InsulinPenDriver getDriver({required PenType type,})`

**Parametry a typy:** Povinný PenType type; bez další DI/služby.

**Účel:** Vytvoří zvolený objekt driveru pera.

**Tok a rozhodování:** novoPen6 vrátí NovoPen6Driver, novoPenEchoPlus NovoPenEchoPlusDriver; default včetně mock/none/legacy/other vrátí NovoPen6Driver. NovoPen6Driver.readDoses je stub s UnimplementedError; EchoPlus wrapper deleguje NovoPen6NfcDriver. Továrna sama readDoses nevolá.

**Výstup:** InsulinPenDriver, nikoli načtené dávky.

**Účinky:** Vytvoří wrapper/driver a případně jeho defaultní závislost; explicitně nezahájí readDoses.

**Chyby a nepřítomné údaje:** Default nevrací null a neznamená mock čtení. Neodvozovat odsud aktuální běžný scan nebo podporu zařízení.

**Čas a životnost:** Synchronní výběr bez cache, catch nebo vlastního zrušení následných operací.

**Použití a volající:** Externí lib caller PenRegistry nenalezen; produkční DI registruje vlastní NovoPen6NfcDriver odděleně.

**Příklad `CGMC-20`, `NOT_EXECUTED`:** type=none vrátí starší NovoPen6Driver a jeho případné readDoses vyhodí UnimplementedError; továrna sama čtení nespouští.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  static InsulinPenDriver getDriver({
    required PenType type,
  }) {
    switch (type) {
      case PenType.novoPen6:
        return NovoPen6Driver();
      case PenType.novoPenEchoPlus:
        return NovoPenEchoPlusDriver();
      default:
        return NovoPen6Driver(); // default
    }
  }
```

<a id="symbol-88de5456dacf1a5a"></a>

## `ConnectionMode`

**Úplná deklarace / smlouva:** `enum ConnectionMode { auto, ble, libreApi }`

**Parametry a typy:** Tři pojmenované hodnoty režimu.

**Účel:** Poskytne označení zamýšleného režimu manageru.

**Tok a rozhodování:** Komentáře popisují AUTO fallback, ale enum ho neimplementuje a CgmManager pouze uloží mode bez dalšího čtení ve vlastním těle.

**Výstup:** Hodnoty ConnectionMode.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Existence auto není funkční orchestrace BLE/API.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Výchozí parametr a final pole CgmManager; mimo vlastní soubor jméno v lib nedoloženo.

**Příklad `CGMC-21`, `NOT_EXECUTED`:** ConnectionMode.ble neblokuje addReading s libreApi, protože žádná taková větev v manageru není.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
enum ConnectionMode {
  /// AUTO: try BLE → fallback to LibreLinkUp API.
  auto,

  /// BLE only — direct Bluetooth sensor connection.
  ble,

  /// LibreLinkUp API only — cloud data.
  libreApi,
}
```

<a id="symbol-d581964de8245a23"></a>

## `CgmSourceType`

**Úplná deklarace / smlouva:** `enum CgmSourceType { ble, libreApi, nfc, mock }`

**Parametry a typy:** Čtyři označení původu hodnoty.

**Účel:** Pojmenuje zdroj předaný addReading a uložený do CgmReading.

**Tok a rozhodování:** Není to detektor transportu; volající předá vybraný enum.

**Výstup:** Hodnoty CgmSourceType.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Nfc označení samo neprokazuje sken, mock automaticky neoznačí fyzické zařízení.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Pouze vlastní CgmManager/CgmReading v aktuálním literal lib hledání.

**Příklad `CGMC-22`, `NOT_EXECUTED`:** Předání source=nfc jen změní štítek události a activeSourceType; neotevře NFC relaci.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
enum CgmSourceType {
  /// BLE GATT notifications from sensor.
  ble,

  /// LibreLinkUp cloud API.
  libreApi,

  /// NFC scan (one-shot, not continuous).
  nfc,

  /// Mock data for development.
  mock,
}
```

<a id="symbol-f5f23a8ebedb32ad"></a>

## `CgmManager`

**Úplná deklarace / smlouva:** `class CgmManager`

**Parametry a typy:** Pět polí: final ConnectionMode mode; CgmSourceType? activeSourceType; GlucoseReading? lastBleReading, lastApiReading; final `StreamController<CgmReading>` _glucoseController.

**Účel:** Shromáždí předané hodnoty do lokálního broadcast proudu a nabídne porovnání posledního páru.

**Tok a rozhodování:** Nevlastní driver, HTTP klient, timer ani transport subscription. Mode jen uchová, neprovádí komentářem slíbený AUTO výběr nebo fallback. addReading vždy předá událost, validation počítá z dvojice cache.

**Výstup:** Objekt manageru; v aktuálním literal lib hledání nebyl nalezen externí caller.

**Účinky:** Vytvoří broadcast controller a mění vlastní cache; nepřipojuje zařízení ani síť.

**Chyby a nepřítomné údaje:** Nedoložené zapojení do produkční datové cesty není klinickou validací ani aktivním fallbackem.

**Čas a životnost:** Bez zámku, account/server namespace, validity filteru nebo vlastního clocku. Async doručení controlleru není ACK spotřebitele.

**Použití a volající:** Vlastní metody v souboru; externí konstrukce/použití v prohledané lib nedoloženo.

**Příklad `CGMC-23`, `NOT_EXECUTED`:** Manager v režimu ble přijme API událost stejně jako v auto; nic automaticky nepřipojí.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
class CgmManager {
  CgmManager({
    this.mode = ConnectionMode.auto,
```

<a id="symbol-c174236f6c694f45"></a>

## `CgmManager.new`

**Úplná deklarace / smlouva:** `CgmManager({this.mode = ConnectionMode.auto,});`

**Parametry a typy:** Volitelné ConnectionMode mode, default auto.

**Účel:** Vytvoří manager s prázdnými cache a vlastním proudem.

**Tok a rozhodování:** Uloží mode; nullable activeSourceType a obě hodnoty začínají null. Inicializátor vytvoří broadcast StreamController bez vlastních onListen/onCancel a bez sync=true.

**Výstup:** Instance CgmManager.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Nepřipojí BLE, LLU nebo zařízení a nezjistí dostupnost.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Mimo vlastní deklaraci nebyl v prohledané lib nalezen caller.

**Příklad `CGMC-24`, `NOT_EXECUTED`:** Nový manager má validation=null, dokud nedostane obě cache hodnoty.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  CgmManager({
    this.mode = ConnectionMode.auto,
  });
```

<a id="symbol-a557a59d83547546"></a>

## `CgmManager.glucoseStream`

**Úplná deklarace / smlouva:** `Stream<CgmReading> get glucoseStream => _glucoseController.stream;`

**Parametry a typy:** Žádné argumenty.

**Účel:** Poskytne proud označených událostí více odběratelům.

**Tok a rozhodování:** Vrátí tentýž stream controlleru; nedoplňuje cache nebo počáteční událost. Defaultní broadcast se doručuje asynchronně a události bez listenera neuchová.

**Výstup:** `Stream<CgmReading>`.

**Účinky:** Pouhé vrácení streamu nečte zařízení ani nemění cache.

**Chyby a nepřítomné údaje:** Není replay poslední hodnoty, fronta trvalého doručení nebo ACK uložení.

**Čas a životnost:** Doručení proběhne později; paused subscription má vlastní buffer podle Dart API, nikoli tento manager.

**Použití a volající:** Potenciální listener manageru; externí použití v lib nedoloženo.

**Příklad `CGMC-25`, `NOT_EXECUTED`:** addReading před přihlášením listenera není pozdějšímu listenerovi zpětně přehráno.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  Stream<CgmReading> get glucoseStream => _glucoseController.stream;
```

<a id="symbol-8dd4fcb231e522bc"></a>

## `CgmManager.addReading`

**Úplná deklarace / smlouva:** `void addReading(GlucoseReading reading, CgmSourceType source)`

**Parametry a typy:** Povinné GlucoseReading reading a CgmSourceType source.

**Účel:** Označí zdroj a odešle právě dodanou hodnotu.

**Tok a rozhodování:** Ble přepíše lastBleReading, libreApi lastApiReading, nfc/mock ani jednu. Každá větev nastaví activeSourceType a přidá CgmReading do controlleru. Mode se nečte, není deduplikace, řazení nebo porovnání kvality před emission.

**Výstup:** void, ne výsledek zápisu nebo ověření příjemcem.

**Účinky:** Mění vlastní pole a naplánuje proudovou událost; neprovádí DB ani síť.

**Chyby a nepřítomné údaje:** Po close je přidání zakázané; cache a activeSourceType se mění před add, takže chyba nezaručuje nulové účinky.

**Čas a životnost:** Bez catch, finite/unit/age guardu a bez čekání na listenera. Pořadí add ve streamu není potvrzení provozní priority zdroje.

**Použití a volající:** Vlastní veřejná metoda, externí caller v prohledané lib nedoložen.

**Příklad `CGMC-26`, `NOT_EXECUTED`:** Nová nfc událost se vysílá a nastaví aktivní štítek, ale validation dál používá předchozí BLE/API pár.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  void addReading(GlucoseReading reading, CgmSourceType source) {
    if (source == CgmSourceType.ble) {
      lastBleReading = reading;
    } else if (source == CgmSourceType.libreApi) {
      lastApiReading = reading;
    }

    activeSourceType = source;
    _glucoseController.add(CgmReading(
      reading: reading,
      source: source,
    ),);
  }
```

<a id="symbol-8ea34d6686636b2d"></a>

## `CgmManager.validation`

**Úplná deklarace / smlouva:** `GlucoseValidation? get validation`

**Parametry a typy:** Čte poslední nullable lastBleReading a lastApiReading, bez argumentů.

**Účel:** Spočítá vlastní technické porovnání dvojice, nikoli správnost měření.

**Tok a rozhodování:** Chybí-li jedna hodnota, null. Absolutní rozdíl timestampů nad pět minut vrací null; přesná rovnost projde. Pak absdiff=abs(BLE-API), avg=(BLE+API)/2, diffPercent=avg>0 ? diff/avg*100 :0. isValid je pouze diff<0.5. Vrátí i obě hodnoty a časy.

**Výstup:** GlucoseValidation?; null znamená chybějící nebo časově příliš vzdálený pár.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Neověřuje stáří vůči nyní, jednotky, finite/kladnost hodnot ani skutečnou přesnost senzoru. Název isValid není klinické schválení.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** Pouze deklarovaný getter manageru, externí použití v lib nedoloženo; nová technická CALC rozepisuje tuto vlastní heuristiku.

**Příklad `CGMC-27`, `NOT_EXECUTED`:** Dvojice starých časů vzdálených přesně pět minut se může porovnat. Rozdíl přesně 0,5 má isValid=false; nejde o toleranci schválenou pro léčbu.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  GlucoseValidation? get validation {
    if (lastBleReading == null || lastApiReading == null) return null;

    // Only compare if readings are within 5 minutes of each other
    final timeDiff = lastBleReading!.timestamp
        .difference(lastApiReading!.timestamp)
        .abs();
    if (timeDiff > const Duration(minutes: 5)) return null;

    final diff = (lastBleReading!.value - lastApiReading!.value).abs();
    final avg = (lastBleReading!.value + lastApiReading!.value) / 2;
    final diffPercent = avg > 0 ? (diff / avg * 100) : 0.0;

    return GlucoseValidation(
      bleValue: lastBleReading!.value,
      apiValue: lastApiReading!.value,
      diff: diff,
      diffPercent: diffPercent,
      isValid: diff < 0.5, // threshold: 0.5 mmol/L
      bleTimestamp: lastBleReading!.timestamp,
      apiTimestamp: lastApiReading!.timestamp,
    );
  }
```

<a id="symbol-882a767a7c774ec8"></a>

## `CgmManager.dispose`

**Úplná deklarace / smlouva:** `void dispose()`

**Parametry a typy:** Žádné argumenty.

**Účel:** Zahájí uzavření vlastního controlleru.

**Tok a rozhodování:** Zavolá _glucoseController.close() a návratovou Future nevrátí ani neawaituje. Nemění mode, cache nebo activeSourceType a nezastavuje driver, který manager nevlastní.

**Výstup:** void; nečeká na zpracování done všemi listenery.

**Účinky:** Zahájí uzavření streamu; nemaže žádnou DB nebo účet.

**Chyby a nepřítomné údaje:** Nemá vlastní closed guard ani catch. Pozdější addReading je zakázaný controllerem a může zanechat již změněná pole.

**Čas a životnost:** Dokončení Future close může podle Dart API čekat na listenery; void metoda toto dokončení volajícímu nepředá.

**Použití a volající:** Vlastní veřejná cleanup metoda; externí caller v lib nedoložen.

**Příklad `CGMC-28`, `NOT_EXECUTED`:** Po dispose může validation stále číst starý pár, ale nové add do uzavřeného proudu není dovoleno.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  void dispose() {
    _glucoseController.close();
  }
```

<a id="symbol-b8359839d21de934"></a>

## `CgmReading`

**Úplná deklarace / smlouva:** `class CgmReading`

**Parametry a typy:** Dvě final pole: GlucoseReading reading a CgmSourceType source.

**Účel:** Sváže objekt hodnoty se zdrojovým štítkem.

**Tok a rozhodování:** Pouze konstruktor a reference; nekopíruje měření, nepřidává vlastní timestamp ani normalizaci.

**Výstup:** DTO jedné události.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Štítek je tvrzení volajícího, nikoli ověřený původ.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** CgmManager.addReading vytváří událost před controller.add.

**Příklad `CGMC-29`, `NOT_EXECUTED`:** Stejný objekt reading lze označit různými source; třída tomu nebrání.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
class CgmReading {
  const CgmReading({
    required this.reading,
```

<a id="symbol-0a665705eb766908"></a>

## `CgmReading.new`

**Úplná deklarace / smlouva:** `const CgmReading({required this.reading, required this.source,});`

**Parametry a typy:** Povinné GlucoseReading reading a CgmSourceType source, oba nenull.

**Účel:** Vytvoří zdrojově označený obal.

**Tok a rozhodování:** Uloží předané reference bez kontroly hodnot nebo stáří.

**Výstup:** Instance CgmReading.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Neprovádí kalibraci, jednotkový převod ani serializaci.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** CgmManager.addReading.

**Příklad `CGMC-30`, `NOT_EXECUTED`:** source=mock neprovede generování nové hodnoty; jen označí již dodané reading.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  const CgmReading({
    required this.reading,
    required this.source,
  });
```

<a id="symbol-66655fd68617673e"></a>

## `GlucoseValidation`

**Úplná deklarace / smlouva:** `class GlucoseValidation`

**Parametry a typy:** Sedm final polí: double bleValue, apiValue, diff, diffPercent; bool isValid; DateTime bleTimestamp, apiTimestamp.

**Účel:** Přenese výsledek technického porovnání včetně vstupů.

**Tok a rozhodování:** Pouze DTO, žádná přepočítávací logika nebo platnost v čase. Hodnoty může konstruktor přijmout i nekonzistentní.

**Výstup:** Objekt výsledku, nikoli certifikát správnosti.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Pole isValid nevynucuje zbytek DTO a nedokládá klinickou přesnost.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** CgmManager.validation konstruuje výsledek; jiné aktuální lib použití nenalezeno.

**Příklad `CGMC-31`, `NOT_EXECUTED`:** Změna času po vytvoření objektu sama nepřepočítá jeho isValid ani rozdíl.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
class GlucoseValidation {
  const GlucoseValidation({
    required this.bleValue,
```

<a id="symbol-0baca0d94b05cc5e"></a>

## `GlucoseValidation.new`

**Úplná deklarace / smlouva:** `const GlucoseValidation({required this.bleValue, required this.apiValue, required this.diff, required this.diffPercent, required this.isValid, required this.bleTimestamp, required this.apiTimestamp,});`

**Parametry a typy:** Sedm povinných named parametrů: double bleValue, double apiValue, double diff, double diffPercent, bool isValid, DateTime bleTimestamp, DateTime apiTimestamp.

**Účel:** Sestaví DTO z již vypočtených nebo dodaných hodnot.

**Tok a rozhodování:** Přiřadí argumenty, bez vlastní validace mezi diff a isValid.

**Výstup:** Instance GlucoseValidation.

**Účinky:** Bez vlastního volání sítě, databáze nebo zařízení; deklarace nebo lokální sestavení hodnot.

**Chyby a nepřítomné údaje:** Neodmítá nesoulad hodnot a flagu, chybí samostatný finite nebo klinický guard.

**Čas a životnost:** Synchronní smlouva bez vlastního časovače a asynchronního úkolu.

**Použití a volající:** CgmManager.validation.

**Příklad `CGMC-32`, `NOT_EXECUTED`:** Ručně zadané diff=1 a isValid=true konstruktor sám nezmění; pouze běžný getter je sestavuje podle své heuristiky.

Doslovný aktuální výřez (u třídy/extension začátek; členové mají vlastní karty):

```dart
  const GlucoseValidation({
    required this.bleValue,
    required this.apiValue,
    required this.diff,
    required this.diffPercent,
    required this.isValid,
    required this.bleTimestamp,
    required this.apiTimestamp,
  });
```

## Primární knihovní kontrakty a hranice důkazu

Výchozí [Dart broadcast controller](https://api.dart.dev/dart-async/StreamController/StreamController.broadcast.html) je asynchronní; události bez listenera neuchová. Nejde o přehrání poslední cache. Pozastavený listener má vlastní buffer. [Add](https://api.dart.dev/dart-async/StreamController/add.html) nepotvrzuje zpracování příjemcem.

[Close](https://api.dart.dev/dart-async/StreamController/close.html) vrací Future dokončení, kterou void dispose nepředá. [Uzavřený controller](https://api.dart.dev/dart-async/StreamController/isClosed.html) nové události nepřijímá, i když done ještě nebylo doručené. Změny polí před chybným add se tím nevracejí. Uvedené oficiální stránky byly skutečně čtené 5. listopadu 2026, uváděly Dart 3.13.7; nejsou důkazem SDK konkrétního APK nebo vykonaným testem.

Porovnání páru má [technickou kartu](../../technika/cgm-kontrakty-zdroje-registr.md#calc-cgm-source-pair-comparison). IsValid není klinická validace senzoru. [Vydání](../../zmeny/vydani.md) samostatně rozlišují zdroj, sestavení a instalaci.
