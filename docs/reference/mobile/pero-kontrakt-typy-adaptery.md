# Kontrakt pera: typy, dávka a adaptéry

[Jak spolu souvisejí cesty čtení pera](../../technika/pero-kontrakt-a-nfc-cesty.md) · [Reference](../README.md) · [Přijaté továrny a registry](cgm-kontrakty-zdroje-registr.md)

Tento malý modul určuje společný slovník pro typy per, přenos jednoho dávkového záznamu a základní rozhraní čtení. Obsahuje také starší neimplementovaný adaptér `NovoPen6Driver` a delegující `NovoPenEchoPlusDriver`. Od skutečného NFC adaptéru `NovoPen6NfcDriver` jde o odlišné třídy.

Výklad všech 18 jednotek odpovídá zdroji `mobile/lib/core/drivers/insulin_pen_driver.dart` přečtenému 5. listopadu 2026. Příklady jsou **NOT_EXECUTED**: čtení pera, platformní algoritmy ani aplikace nebyly spuštěny. Komentáře o historickém ověření hardware, protokolu nebo kroku 0,5 U zde nejsou novým dokladem těchto tvrzení.

## Datová pole a volitelnost

`InsulinDose` má šest povinných a tři volitelná pole. U volitelných je výchozí hodnota null. Všechna pole jsou final; neprobíhá validace částky, časové zóny, modelu, řetězců nebo jedinečnosti klíče.

| Pole | Typ | Povinnost / vznik |
| --- | --- | --- |
| `InsulinDose.amount` | `double` | povinné |
| `InsulinDose.insulinType` | `String` | povinné |
| `InsulinDose.insulinName` | `String` | povinné |
| `InsulinDose.insulinSubtype` | `String?` | volitelné, výchozí null |
| `InsulinDose.timestamp` | `DateTime` | povinné |
| `InsulinDose.source` | `String` | povinné |
| `InsulinDose.penSerial` | `String?` | volitelné, výchozí null |
| `InsulinDose.idempotencyKey` | `String` | povinné |
| `InsulinDose.note` | `String?` | volitelné, výchozí null |
| `NovoPenEchoPlusDriver._nfc` | `NovoPen6NfcDriver` | dodaná instance nebo nový konkrétní NFC adaptér |

`amount` se používá jako počet jednotek inzulinu. `insulinType` a `source` jsou řetězce, nikoli uzavřené enumy; komentáře uvádějí obvyklé hodnoty, ale konstruktor je nevynucuje. `timestamp` nese předaný `DateTime`, bez vlastní konverze na UTC nebo místní čas. `idempotencyKey` se zde pouze ukládá. Samotné DTO není doklad úspěšného importu do databáze.

## Přehled jednotek

- [`PenType`](#symbol-25372d0848389e75)
- [`PenTypeExtension`](#symbol-4ea83dfdd7113461)
- [`PenTypeExtension.displayName`](#symbol-c84e6522bbb9f86b)
- [`PenTypeExtension.supportsNfc`](#symbol-adc9e7eaa5f656f5)
- [`PenTypeExtension.manufacturer`](#symbol-7e16c82753ec6a9d)
- [`PenTypeExtension.selectableTypes`](#symbol-e87dddae52fc0aa8)
- [`InsulinDose`](#symbol-0d3b9ce738759f71)
- [`InsulinDose.new`](#symbol-69eee6ea0066a932)
- [`InsulinPenDriver`](#symbol-00190684215e11cd)
- [`InsulinPenDriver.type`](#symbol-6f1509b34c57ae1d)
- [`InsulinPenDriver.readDoses`](#symbol-f401f2b6bc925b0d)
- [`NovoPen6Driver`](#symbol-b5bb09d155938e7a)
- [`NovoPen6Driver.type`](#symbol-1e69e0a4e8f32903)
- [`NovoPen6Driver.readDoses`](#symbol-ac8c36eb078f9c67)
- [`NovoPenEchoPlusDriver`](#symbol-51996b766a319dd5)
- [`NovoPenEchoPlusDriver.new`](#symbol-e00c603434bf332f)
- [`NovoPenEchoPlusDriver.type`](#symbol-9478533f4013aee9)
- [`NovoPenEchoPlusDriver.readDoses`](#symbol-f73fa847a8836567)

<a id="symbol-25372d0848389e75"></a>

## `PenType`

**Identita:** `SYMBOL-25372d0848389e75`. **Umístění:** `insulin_pen_driver.dart:10–30`.

**Deklarace:** `enum PenType`

**Účel.** Rozlišuje typ pera pro metadata a rozhraní.

**Vstupy a typy.** Žádné parametry. Šest konstant: novoPen6, novoPenEchoPlus, mock, none, novopen6 a other.

**Průběh.** Samotná konstanta nic nečte. Legacy novopen6 je jiná hodnota než novoPen6; tato deklarace je nekanonizuje. Poznámky @Deprecated jsou jen dokumentační komentáře, nikoli zde použité anotace.

**Výsledek.** Hodnota typu PenType.

**Vedlejší účinky.** Bez IO, ukládání nebo detekce hardwaru.

**Chyby a omezení.** Výčet a komentář o dřívějším HW ověření nedokládají dostupnost ani úspěch NFC.

**Souběh a životní cyklus.** Konstanty nemají vlastní proměnlivý stav.

**Návaznosti.** PenTypeExtension, typové gettery implementací; Debug používá výběr dvou běžných hodnot.

**Ruční příklad PEN18-01 — NOT_EXECUTED.** PenType.none je platná konstanta, ale tím nevzniká driver bez hardwaru.

Doslovný výřez jednotky:

```dart
enum PenType {
  /// NovoPen 6 — NFC (ISO 15693, TI protocol)
  /// ✅ Verified on real hardware (M36)
  novoPen6,

  /// NovoPen Echo Plus — NFC (similar protocol to NovoPen 6)
  novoPenEchoPlus,

  /// Mock pen for testing
  mock,

  /// No pen selected
  none,

  // Legacy aliases
  /// @Deprecated('Use novoPen6 instead')
  novopen6,

  /// @Deprecated('Use specific pen type instead')
  other,
}
```

<a id="symbol-4ea83dfdd7113461"></a>

## `PenTypeExtension`

**Identita:** `SYMBOL-4ea83dfdd7113461`. **Umístění:** `insulin_pen_driver.dart:33–63`.

**Deklarace:** `extension PenTypeExtension on PenType`

**Účel.** Sdružuje zobrazovací metadata typu pera.

**Vstupy a typy.** Receiver je konkrétní PenType; statický selectableTypes receiver nepotřebuje.

**Průběh.** Čtyři gettery dodávají text názvu, NFC příznak, výrobce a seznam voleb. Neprovádí platformní dotaz.

**Výsledek.** Rozšiřující členy, nikoli nová instance driveru.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Metadata podpory se mohou lišit od skutečného factory výsledku; nerozhodují o úspěchu čtení.

**Souběh a životní cyklus.** Gettery nepoužívají společnou cache.

**Návaznosti.** Debug dropdown a text s NFC/výrobcem.

**Ruční příklad PEN18-02 — NOT_EXECUTED.** novoPen6 a legacy novopen6 mohou mít podobný název, ale stále jde o různé enum hodnoty.

Doslovný výřez jednotky:

```dart
extension PenTypeExtension on PenType {
  /// Human-readable display name.
  String get displayName => switch (this) {
        PenType.novoPen6 => 'NovoPen 6',
        PenType.novoPenEchoPlus => 'NovoPen Echo Plus',
        PenType.mock => 'Mock Pen',
        PenType.none => 'Žádné pero',
        PenType.novopen6 => 'NovoPen 6 (legacy)',
        PenType.other => 'Jiné pero',
      };

  /// Whether this pen supports NFC scanning.
  bool get supportsNfc => switch (this) {
        PenType.novoPen6 || PenType.novopen6 => true,
        PenType.novoPenEchoPlus => true,
        _ => false,
      };

  /// Manufacturer name for display.
  String get manufacturer => switch (this) {
        PenType.novoPen6 || PenType.novoPenEchoPlus || PenType.novopen6 =>
          'Novo Nordisk',
        _ => '',
      };

  /// User-selectable pen types (excludes mock/none/legacy).
  static List<PenType> get selectableTypes => [
        PenType.novoPen6,
        PenType.novoPenEchoPlus,
      ];
}
```

<a id="symbol-c84e6522bbb9f86b"></a>

## `PenTypeExtension.displayName`

**Identita:** `SYMBOL-c84e6522bbb9f86b`. **Umístění:** `insulin_pen_driver.dart:35–42`.

**Deklarace:** `String get displayName`

**Účel.** Přeloží všech šest hodnot na uživatelský text.

**Vstupy a typy.** Receiver PenType.

**Průběh.** Switch: NovoPen 6, NovoPen Echo Plus, Mock Pen, Žádné pero, NovoPen 6 (legacy), Jiné pero podle konkrétní konstanty.

**Výsledek.** String; tento soubor nevolá lokalizační službu.

**Vedlejší účinky.** Žádné IO ani změna receiveru.

**Chyby a omezení.** Název je popisek, nikoli rozpoznání skutečného modelu.

**Souběh a životní cyklus.** Bez stavové změny.

**Návaznosti.** Debug vytváří Text pro položky dropdownu.

**Ruční příklad PEN18-03 — NOT_EXECUTED.** PenType.novopen6 vrací NovoPen 6 (legacy), nikoli totožný text jako novoPen6.

Doslovný výřez jednotky:

```dart
  String get displayName => switch (this) {
        PenType.novoPen6 => 'NovoPen 6',
        PenType.novoPenEchoPlus => 'NovoPen Echo Plus',
        PenType.mock => 'Mock Pen',
        PenType.none => 'Žádné pero',
        PenType.novopen6 => 'NovoPen 6 (legacy)',
        PenType.other => 'Jiné pero',
      };
```

<a id="symbol-adc9e7eaa5f656f5"></a>

## `PenTypeExtension.supportsNfc`

**Identita:** `SYMBOL-adc9e7eaa5f656f5`. **Umístění:** `insulin_pen_driver.dart:45–49`.

**Deklarace:** `bool get supportsNfc`

**Účel.** Vrací statický NFC příznak typu.

**Vstupy a typy.** Receiver PenType.

**Průběh.** True jen pro novoPen6, novopen6 a novoPenEchoPlus; zbytek false.

**Výsledek.** bool, bez testu oprávnění, adaptéru, telefonu nebo pera.

**Vedlejší účinky.** Žádné NFC volání.

**Chyby a omezení.** True není záruka implementovaného driveru: starší NovoPen6Driver stále hází UnimplementedError.

**Souběh a životní cyklus.** Bez čekání a cache.

**Návaznosti.** Debug zobrazuje značku NFC.

**Ruční příklad PEN18-04 — NOT_EXECUTED.** PenType.novoPen6.supportsNfc je true i bez zahájeného skenu.

Doslovný výřez jednotky:

```dart
  bool get supportsNfc => switch (this) {
        PenType.novoPen6 || PenType.novopen6 => true,
        PenType.novoPenEchoPlus => true,
        _ => false,
      };
```

<a id="symbol-7e16c82753ec6a9d"></a>

## `PenTypeExtension.manufacturer`

**Identita:** `SYMBOL-7e16c82753ec6a9d`. **Umístění:** `insulin_pen_driver.dart:52–56`.

**Deklarace:** `String get manufacturer`

**Účel.** Dodá statický text výrobce pro zobrazení.

**Vstupy a typy.** Receiver PenType.

**Průběh.** Pro tři Novo varianty vrací Novo Nordisk; pro mock, none a other prázdný řetězec.

**Výsledek.** String; prázdno není zjištěná chyba čtení.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Nečte skutečné ID výrobce ani neověřuje původ zařízení.

**Souběh a životní cyklus.** Bez stavové změny.

**Návaznosti.** Debug informační text.

**Ruční příklad PEN18-05 — NOT_EXECUTED.** PenType.other vrací prázdný String, nikoli odhad výrobce.

Doslovný výřez jednotky:

```dart
  String get manufacturer => switch (this) {
        PenType.novoPen6 || PenType.novoPenEchoPlus || PenType.novopen6 =>
          'Novo Nordisk',
        _ => '',
      };
```

<a id="symbol-e87dddae52fc0aa8"></a>

## `PenTypeExtension.selectableTypes`

**Identita:** `SYMBOL-e87dddae52fc0aa8`. **Umístění:** `insulin_pen_driver.dart:59–62`.

**Deklarace:** `static List<PenType> get selectableTypes`

**Účel.** Dodá dvě běžné volby typu pera pro UI.

**Vstupy a typy.** Bez receiveru a parametrů.

**Průběh.** Pokaždé vytvoří nový list v pořadí novoPen6, novoPenEchoPlus. Mock, none i legacy hodnoty vynechá.

**Výsledek.** Nový měnitelný `List<PenType>`.

**Vedlejší účinky.** Vytvoření seznamu, bez IO nebo zápisu preference.

**Chyby a omezení.** Vyřazení z tohoto seznamu nebrání ostatnímu kódu pracovat s ostatními enum hodnotami.

**Souběh a životní cyklus.** Změna jedné vrácené instance neovlivňuje další getter call.

**Návaznosti.** Debug `DropdownButtonFormField<PenType>` mapuje seznam na položky.

**Ruční příklad PEN18-06 — NOT_EXECUTED.** Po změně jednoho vráceného seznamu další čtení opět vytvoří původní dvě volby.

Doslovný výřez jednotky:

```dart
  static List<PenType> get selectableTypes => [
        PenType.novoPen6,
        PenType.novoPenEchoPlus,
      ];
```

<a id="symbol-0d3b9ce738759f71"></a>

## `InsulinDose`

**Identita:** `SYMBOL-0d3b9ce738759f71`. **Umístění:** `insulin_pen_driver.dart:66–89`.

**Deklarace:** `class InsulinDose`

**Účel.** Přenáší jeden dávkový záznam mezi čtením pera a dalšími vrstvami.

**Vstupy a typy.** Devět final polí; šest required a tři nullable volitelná. Typy jsou vypsané v tabulce.

**Průběh.** Pouze ukládá hodnoty předané konstruktoru. Komentáře rapid/long/mixed a novopen6/manual/mock nejsou typový enum ani validátor.

**Výsledek.** DTO InsulinDose, nikoli potvrzení uloženého importu.

**Vedlejší účinky.** Sama nic neukládá, nečte, negeneruje idempotency key ani nepřepočítává jednotky.

**Chyby a omezení.** Neověřuje kladnost/finite amount, časovou zónu, budoucnost, názvy, sériové číslo ani jedinečnost klíče.

**Souběh a životní cyklus.** Final reference pole se nemění; DTO nemá vlastní async stav.

**Návaznosti.** NovoPen6NfcDriver, mock driver a průvodce vytvářejí objekty; pen_scan_helper a další služby je dále zpracovávají.

**Ruční příklad PEN18-07 — NOT_EXECUTED.** Konstruktor přijme i 0.0 a prázdný idempotencyKey; jejich následný import závisí na jiném kódu.

Doslovný výřez jednotky:

```dart
class InsulinDose {
  final double amount; // units
  final String insulinType; // rapid|long|mixed
  final String insulinName;
  /// Immutable subtype snapshot captured from the pen config at scan time.
  final String? insulinSubtype;
  final DateTime timestamp;
  final String source; // novopen6|manual|mock
  final String? penSerial;
  final String idempotencyKey;
  final String? note;

  const InsulinDose({
    required this.amount,
    required this.insulinType,
    required this.insulinName,
    this.insulinSubtype,
    required this.timestamp,
    required this.source,
    this.penSerial,
    required this.idempotencyKey,
    this.note,
  });
}
```

<a id="symbol-69eee6ea0066a932"></a>

## `InsulinDose.new`

**Identita:** `SYMBOL-69eee6ea0066a932`. **Umístění:** `insulin_pen_driver.dart:78–88`.

**Deklarace:** `const InsulinDose({required this.amount, required this.insulinType, required this.insulinName, this.insulinSubtype, required this.timestamp, required this.source, this.penSerial, required this.idempotencyKey, this.note,})`

**Účel.** Přiřadí předaná data do final polí DTO.

**Vstupy a typy.** Required: double amount; String insulinType, insulinName, source, idempotencyKey; DateTime timestamp. Volitelné String? insulinSubtype, penSerial a note mají implicitní null.

**Průběh.** Field-formal parametry ukládají hodnoty bez dalšího těla, defaultního času nebo výpočtu klíče.

**Výsledek.** Nová, případně konstantní instance InsulinDose.

**Vedlejší účinky.** Jen konstrukce objektu; bez persistence, callbacků a kopírovací normalizace.

**Chyby a omezení.** Žádný runtime guard pro dávku, řetězce nebo timestamp. Null je typově povolen jen u tří uvedených polí.

**Souběh a životní cyklus.** Synchronní konstrukce; bez sdílené cache.

**Návaznosti.** Nativní Dart adaptér a importní UI předávají metadata původu; průvodce může vytvořit nové DTO s vybraným typem inzulinu.

**Ruční příklad PEN18-08 — NOT_EXECUTED.** Vyvolání bez note ponechá note=null; nevytváří automaticky poznámku ani nový klíč.

Doslovný výřez jednotky:

```dart
  const InsulinDose({
    required this.amount,
    required this.insulinType,
    required this.insulinName,
    this.insulinSubtype,
    required this.timestamp,
    required this.source,
    this.penSerial,
    required this.idempotencyKey,
    this.note,
  });
```

<a id="symbol-00190684215e11cd"></a>

## `InsulinPenDriver`

**Identita:** `SYMBOL-00190684215e11cd`. **Umístění:** `insulin_pen_driver.dart:92–95`.

**Deklarace:** `abstract class InsulinPenDriver`

**Účel.** Poskytuje společný typ pro konkrétní ovladače pera.

**Vstupy a typy.** Abstraktní kontrakt má type a bezparametrické readDoses.

**Průběh.** Deklaruje PenType getter a `Future<List<InsulinDose>>` metodu; nemá vykonané tělo čtení.

**Výsledek.** Typové rozhraní; abstraktní třídu nelze přímo instanciovat.

**Vedlejší účinky.** Samo žádné IO.

**Chyby a omezení.** Neslibuje formát chyb, validaci, uložení, zrušení, detekci modelu ani callback o přenosu.

**Souběh a životní cyklus.** Nezavádí mutex, lifecycle ani generační ochranu.

**Návaznosti.** Starší NovoPen6Driver, Echo wrapper, samostatný NovoPen6NfcDriver a mock implementace.

**Ruční příklad PEN18-09 — NOT_EXECUTED.** Volající přes InsulinPenDriver nemá v tomto kontraktu parametr onTransferStarted.

Doslovný výřez jednotky:

```dart
abstract class InsulinPenDriver {
  PenType get type;
  Future<List<InsulinDose>> readDoses();
}
```

<a id="symbol-6f1509b34c57ae1d"></a>

## `InsulinPenDriver.type`

**Identita:** `SYMBOL-6f1509b34c57ae1d`. **Umístění:** `insulin_pen_driver.dart:93–93`.

**Deklarace:** `PenType get type`

**Účel.** Vyžaduje typový štítek implementace.

**Vstupy a typy.** Abstraktní getter bez argumentů.

**Průběh.** Nemá tělo; hodnotu určuje konkrétní override.

**Výsledek.** PenType.

**Vedlejší účinky.** Samotná deklarace nic nevykoná.

**Chyby a omezení.** Nezaručuje, že typ byl fyzicky detekován nebo odpovídá novému skenu.

**Souběh a životní cyklus.** Žádný zde definovaný stav.

**Návaznosti.** Konkrétní implementace vracejí pevný enum; přijatý NFC adaptér používá legacy novopen6.

**Ruční příklad PEN18-10 — NOT_EXECUTED.** Echo wrapper může vracet novoPenEchoPlus bez předchozího čtení zařízení.

Doslovný výřez jednotky:

```dart
  PenType get type;
```

<a id="symbol-f401f2b6bc925b0d"></a>

## `InsulinPenDriver.readDoses`

**Identita:** `SYMBOL-f401f2b6bc925b0d`. **Umístění:** `insulin_pen_driver.dart:94–94`.

**Deklarace:** `Future<List<InsulinDose>> readDoses();`

**Účel.** Vyžaduje operaci vracející dávkové DTO.

**Vstupy a typy.** Bez argumentů; abstraktní deklarace.

**Průběh.** Nestanovuje algoritmus, pořadí, rozsah historie, jednotný catch ani filtr.

**Výsledek.** `Future<List<InsulinDose>>`, pokud implementace při volání nejprve synchronně nevyhodí chybu.

**Vedlejší účinky.** Účinky a persistence jsou věcí implementace, nikoli zárukou deklarace.

**Chyby a omezení.** Statický návratový typ nevylučuje synchronní throw; konkrétní stub jej používá.

**Souběh a životní cyklus.** Kontrakt nezavádí serializaci, timeout ani cancel.

**Návaznosti.** PenRegistry vrací tento typ; běžné UI používá konkrétní NFC driver přímo.

**Ruční příklad PEN18-11 — NOT_EXECUTED.** Prázdný seznam, chyba Future a synchronní chyba nejsou tímtéž výsledkem a kontrakt je nesjednocuje.

Doslovný výřez jednotky:

```dart
  Future<List<InsulinDose>> readDoses();
```

<a id="symbol-b5bb09d155938e7a"></a>

## `NovoPen6Driver`

**Identita:** `SYMBOL-b5bb09d155938e7a`. **Umístění:** `insulin_pen_driver.dart:98–111`.

**Deklarace:** `class NovoPen6Driver extends InsulinPenDriver`

**Účel.** Zachovává starší pojmenovaný stub, odlišný od NovoPen6NfcDriver.

**Vstupy a typy.** Bez explicitního konstruktoru; dědí kontrakt.

**Průběh.** type vrací novoPen6 a readDoses bez async okamžitě hází UnimplementedError.

**Výsledek.** Instance stubu, nikoli funkční NFC skener.

**Vedlejší účinky.** Při konstrukci žádné platformní IO.

**Chyby a omezení.** Pahýl nic nečte a čtení vždy skončí chybou. V APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) komentář uvnitř třídy uvádí, že skutečné čtení NovoPen 6 přes NFC je hotové v NovoPen6NfcDriver (jiný soubor) a pahýl zůstal jen kvůli PenRegistry.getDriver; v APK 1.46.2+62 nainstalovaném 17. 11. 2026 je na tomtéž místě starší poznámka TODO o budoucím platformním řešení. Komentář není implementace, chování třídy je v obou verzích stejné.

**Souběh a životní cyklus.** Nemá lokální mutable stav ani cleanup.

**Návaznosti.** Přijatá PenRegistry vrací tento stub pro novoPen6 a default větev.

**Ruční příklad PEN18-12 — NOT_EXECUTED.** Získání stubu z factory se může podařit, ale následné readDoses skončí chybou.

Doslovný výřez jednotky:

```dart
class NovoPen6Driver extends InsulinPenDriver {
  @override
  PenType get type => PenType.novoPen6;

  // ℹ️ M12: skutečné čtení NovoPen 6 přes NFC je HOTOVÉ v
  // `NovoPen6NfcDriver` (`novopen6_nfc_driver.dart`) a appka ho volá napřímo.
  // Tenhle pahýl zůstal jen kvůli `PenRegistry.getDriver` (v produkci ho
  // nikdo nevolá, jen testy přes Echo Plus) ⇒ nic nečte a hází
  // `UnimplementedError`. Kandidát na úklid (napojit na NFC driver nebo
  // odstranit spolu s `PenRegistry`).
  @override
  Future<List<InsulinDose>> readDoses() =>
      throw UnimplementedError('NovoPen6Driver: real NFC not implemented yet');
}
```

<a id="symbol-1e69e0a4e8f32903"></a>

## `NovoPen6Driver.type`

**Identita:** `SYMBOL-1e69e0a4e8f32903`. **Umístění:** `insulin_pen_driver.dart:100–100`.

**Deklarace:** `PenType get type => PenType.novoPen6;`

**Účel.** Vrátí pevný štítek staršího stubu.

**Vstupy a typy.** Bez argumentů.

**Průběh.** Vrací novoPen6 bez čtení zařízení.

**Výsledek.** PenType.novoPen6.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Typ neprokazuje implementované readDoses ani detekci skutečného pera.

**Souběh a životní cyklus.** Bez stavové změny.

**Návaznosti.** Implementuje abstraktní type; factory jej vrací přes InsulinPenDriver.

**Ruční příklad PEN18-13 — NOT_EXECUTED.** Čtení type nevyhodí tutéž UnimplementedError jako readDoses.

Doslovný výřez jednotky:

```dart
  PenType get type => PenType.novoPen6;
```

<a id="symbol-ac8c36eb078f9c67"></a>

## `NovoPen6Driver.readDoses`

**Identita:** `SYMBOL-ac8c36eb078f9c67`. **Umístění:** `insulin_pen_driver.dart:109–110`.

**Deklarace:** `Future<List<InsulinDose>> readDoses() => throw UnimplementedError('NovoPen6Driver: real NFC not implemented yet');`

**Účel.** Výslovně odmítne dosud neimplementované čtení této starší třídy.

**Vstupy a typy.** Bez argumentů.

**Průběh.** Arrow tělo nemá async a přímo throw. Nenavazuje na NovoPen6NfcDriver a nevrací prázdný seznam.

**Výsledek.** Normální návrat nenastane; chyba je synchronní ještě před vrácením Future.

**Vedlejší účinky.** Žádné NFC, DB ani nový dávkový záznam.

**Chyby a omezení.** UnimplementedError se zde nechytá ani neobaluje do Future.error.

**Souběh a životní cyklus.** Nezahajuje async úlohu, kterou by bylo možné zrušit.

**Návaznosti.** Potenciální čtení přes přijatou PenRegistry; vlastní volání readDoses přímo na tomto stubu nebylo v prohledaném mobile/lib nalezeno.

**Ruční příklad PEN18-14 — NOT_EXECUTED.** Zavolání bez await přesto okamžitě vyhodí chybu; nejde o budoucí úspěch s prázdným výsledkem.

Doslovný výřez jednotky:

```dart
  Future<List<InsulinDose>> readDoses() =>
      throw UnimplementedError('NovoPen6Driver: real NFC not implemented yet');
```

<a id="symbol-51996b766a319dd5"></a>

## `NovoPenEchoPlusDriver`

**Identita:** `SYMBOL-51996b766a319dd5`. **Umístění:** `insulin_pen_driver.dart:120–131`.

**Deklarace:** `class NovoPenEchoPlusDriver extends InsulinPenDriver`

**Účel.** Přizpůsobí společnému kontraktu čtení přes již existující NFC driver.

**Vstupy a typy.** Konstruktor přijímá volitelný konkrétní NovoPen6NfcDriver; final _nfc je nenulový.

**Průběh.** Drží dodanou nebo nově vytvořenou instanci; type je Echo Plus, readDoses přímo deleguje.

**Výsledek.** Wrapper instance.

**Vedlejší účinky.** Konstrukce může vytvořit závislost, samotná data se čtou až při delegaci.

**Chyby a omezení.** Tělo samo neověřuje model pera, poloviční jednotky, protokol ani komentářové tvrzení shody s NovoPen 6.

**Souběh a životní cyklus.** Jedna instance drží stejný _nfc; nemá vlastní busy/cancel/dispose nebo generační guard.

**Návaznosti.** Přijatá PenRegistry vytváří wrapper pro novoPenEchoPlus. Jiný přímý constructor caller v mobile/lib nebyl nalezen.

**Ruční příklad PEN18-15 — NOT_EXECUTED.** Štítek Echo Plus se nemění podle výsledku skenu; wrapper sám detekci modelu neprovádí.

Doslovný výřez jednotky:

```dart
class NovoPenEchoPlusDriver extends InsulinPenDriver {
  NovoPenEchoPlusDriver({NovoPen6NfcDriver? nfc})
      : _nfc = nfc ?? NovoPen6NfcDriver();

  final NovoPen6NfcDriver _nfc;

  @override
  PenType get type => PenType.novoPenEchoPlus;

  @override
  Future<List<InsulinDose>> readDoses() => _nfc.readDoses();
}
```

<a id="symbol-e00c603434bf332f"></a>

## `NovoPenEchoPlusDriver.new`

**Identita:** `SYMBOL-e00c603434bf332f`. **Umístění:** `insulin_pen_driver.dart:121–122`.

**Deklarace:** `NovoPenEchoPlusDriver({NovoPen6NfcDriver? nfc}) : _nfc = nfc ?? NovoPen6NfcDriver();`

**Účel.** Zvolí konkrétní delegovanou instanci.

**Vstupy a typy.** Volitelný pojmenovaný NovoPen6NfcDriver? nfc, implicitní null.

**Průběh.** Nenulové nfc zachová beze změny; při null vytvoří NovoPen6NfcDriver bez vlastních settingsService/logSource argumentů.

**Výsledek.** Wrapper s final _nfc typu NovoPen6NfcDriver.

**Vedlejší účinky.** Případná konstrukce závislosti, žádný zdejší scan.

**Chyby a omezení.** Není to GetIt lookup ani obecná dependency typu InsulinPenDriver; chybám konstrukce nepřidává catch.

**Souběh a životní cyklus.** Závislost se později nevyměňuje; vlastnictví ani ukončení není explicitně řešeno.

**Návaznosti.** PenRegistry volá konstruktor bez argumentu.

**Ruční příklad PEN18-16 — NOT_EXECUTED.** Dodaný objekt se nepřekopíruje; opakovaná readDoses volání jdou do téže instance.

Doslovný výřez jednotky:

```dart
  NovoPenEchoPlusDriver({NovoPen6NfcDriver? nfc})
      : _nfc = nfc ?? NovoPen6NfcDriver();
```

<a id="symbol-9478533f4013aee9"></a>

## `NovoPenEchoPlusDriver.type`

**Identita:** `SYMBOL-9478533f4013aee9`. **Umístění:** `insulin_pen_driver.dart:127–127`.

**Deklarace:** `PenType get type => PenType.novoPenEchoPlus;`

**Účel.** Vrátí pevný štítek wrapperu.

**Vstupy a typy.** Bez argumentů.

**Průběh.** Vrací novoPenEchoPlus, nikoli _nfc.type nebo novou detekci.

**Výsledek.** PenType.novoPenEchoPlus.

**Vedlejší účinky.** Žádné NFC volání.

**Chyby a omezení.** Může se lišit od legacy štítku delegované instance; není výsledkem měření modelu.

**Souběh a životní cyklus.** Bez stavové změny.

**Návaznosti.** Implementuje InsulinPenDriver.type.

**Ruční příklad PEN18-17 — NOT_EXECUTED.** Před prvním readDoses již vrací Echo Plus.

Doslovný výřez jednotky:

```dart
  PenType get type => PenType.novoPenEchoPlus;
```

<a id="symbol-f73fa847a8836567"></a>

## `NovoPenEchoPlusDriver.readDoses`

**Identita:** `SYMBOL-f73fa847a8836567`. **Umístění:** `insulin_pen_driver.dart:130–130`.

**Deklarace:** `Future<List<InsulinDose>> readDoses() => _nfc.readDoses();`

**Účel.** Předá čtení do drženého NFC driveru.

**Vstupy a typy.** Bez argumentů, na rozdíl od konkrétního NFC driveru nevystavuje onTransferStarted.

**Průběh.** Vrací přímo Future od _nfc.readDoses(); neawaituje, nekopíruje list a nemění částky, pořadí ani metadata.

**Výsledek.** Stejný `Future<List<InsulinDose>>` a stejný úspěšný výsledek, jaký vrátí delegovaná instance.

**Vedlejší účinky.** Zahajuje účinky delegovaného čtení; vlastní vrstva nepřidává DB zápis ani UI.

**Chyby a omezení.** Nemá catch: případný synchronní throw i budoucí chyba procházejí beze změny. Prázdný list není wrapperem dodaná náhrada chyby.

**Souběh a životní cyklus.** Nezavádí zámek, timeout, cancellation ani ochranu souběžných volání.

**Návaznosti.** Metoda wrapperu dosažitelná přes PenRegistry; běžný wizard/sheet používá konkrétní NFC driver s callbackem přímo.

**Ruční příklad PEN18-18 — NOT_EXECUTED.** Hypotetický úspěšný delegovaný list s 1,5 U projde beze změny; nejde o nově provedené čtení nebo důkaz klinické přesnosti.

Doslovný výřez jednotky:

```dart
  Future<List<InsulinDose>> readDoses() => _nfc.readDoses();
```
