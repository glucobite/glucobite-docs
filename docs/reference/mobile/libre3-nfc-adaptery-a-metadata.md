# Libre 3 NFC: adaptéry, metadata a výsledkové modely

[Reference](../README.md) · [Souvislý technický tok](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Oddělená nativní reference](../android/main-activity.md)

Tato část vlastní 27 skutečných Dart jednotek. Třída driveru jako celek a zbývající aktivační/legacy helpery jsou jiný rozsah; přijaté nativní NFC/AES/BLE funkce se neopakují. Každá karta má vlastní konkrétní ruční příklad **NOT_EXECUTED**. Žádný senzor, původní test nebo aplikace se nespouštěly a žádné skutečné identifikátory nebo přístupové hodnoty nebyly použity.

## Rozcestník

- [`Libre3NfcScanDriver.new`](#symbol-880d6bb8beef6748)
- [`Libre3NfcScanDriver.lastScanResult`](#symbol-b392229cb4302f52)
- [`Libre3NfcScanDriver.isNfcAvailable`](#symbol-111e3ab28eda4eea)
- [`Libre3NfcScanDriver.runKotlinActivation`](#symbol-c427902d11f8db6c)
- [`Libre3NfcScanDriver.runKotlinActivation.@map:1`](#symbol-2a072c4b3485a29b)
- [`Libre3NfcScanDriver._hexToBytes`](#symbol-c774da810c9c70c7)
- [`Libre3NfcScanDriver._hexToBytes.@map:1`](#symbol-3f4e812ebba05469)
- [`Libre3NfcScanDriver.runKotlinDiagnostic`](#symbol-22c349b4501e74c4)
- [`Libre3NfcScanDriver.runKotlinDiagnostic.@map:1`](#symbol-a5461603c07e0eba)
- [`Libre3NfcScanDriver.gen2ReadAttribute`](#symbol-59b3414095a54f60)
- [`Libre3NfcScanDriver.gen2ReadAttribute.@map:1`](#symbol-6c66527ab458b672)
- [`Libre3NfcScanDriver.gen2ReadChallenge`](#symbol-a79c4b46fe033f00)
- [`Libre3NfcScanDriver.gen2ReadChallenge.@map:1`](#symbol-5fdc06c34bbb3f08)
- [`Libre3NfcScanDriver.scanSensor`](#symbol-8acaa21207e3328f)
- [`Libre3NfcScanDriver.scanSensor.@onDiscovered:1`](#symbol-9609935f3178e702)
- [`Libre3NfcScanDriver.scanSensor.@onTimeout:1`](#symbol-84e658e26d161a5d)
- [`Libre3NfcScanDriver._processTag`](#symbol-6287da0bb8b8138c)
- [`Libre3SensorInfo`](#symbol-f18e200baa15a4d3)
- [`Libre3SensorInfo.new`](#symbol-55b4029487eca6d4)
- [`Libre3SensorInfo.uidHex`](#symbol-be876047988d7a3d)
- [`Libre3SensorInfo.uidHex.@map:1`](#symbol-948c89fab09fefb7)
- [`Libre3ActivationResult`](#symbol-2a389a75cc430251)
- [`Libre3ActivationResult.new`](#symbol-15f7a35e4ddaaffc)
- [`Libre3ActivationResult.blePinHex`](#symbol-298a5fb620b6b728)
- [`Libre3ActivationResult.blePinHex.@map:1`](#symbol-4d4c4e5d0b5a4ace)
- [`Libre3FirstCmdResult`](#symbol-0c438220f2464605)
- [`Libre3FirstCmdResult.new`](#symbol-18496452613ab74f)

<a id="symbol-880d6bb8beef6748"></a>
## `Libre3NfcScanDriver.new`

**ID:** `SYMBOL-880d6bb8beef6748` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:45–45`.

```dart
Libre3NfcScanDriver();
```

**Účel:** Vytvoří místní objekt pro metadata scan a laboratorní NFC adaptéry.

**Vstupy a typy:** Žádné argumenty. Služba `NfcManager` i `MethodChannel` se získávají jinak než injekcí tohoto konstruktoru.

**Výstup:** `Libre3NfcScanDriver`; `_lastScanResult` začíná `null`.

**Postup a větve:** Prázdný konstruktor. Inicializuje pouze stav instance; statický kanál patří třídě.

**Vedlejší účinky:** Alokace objektu, bez NFC session, čtení nastavení nebo požadavku na senzor.

**Chyby a meze:** Nová instance nezajišťuje izolaci globální NFC session nebo nativního ReaderMode. Nemá vlastní dispose či cancel kontrakt.

**Volající a návaznosti:** DebugPage vytváří nové instance pro Kotlin aktivaci, diagnostiku a Gen2 akce. Metadata `scanSensor` v aktuálním mobile/lib externího volajícího nemá.

**Čas a souběh:** Samostatné `_lastScanResult` mezi instancemi, ale sdílené transporty; konstruktor nemá busy příznak.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoření nové instance bez dalších volání.

**Očekávaný výsledek podle zdroje:** `lastScanResult` je `null` a žádná NFC session se tím nespustí. Jiná instance může stále používat sdílený transport.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-b392229cb4302f52"></a>
## `Libre3NfcScanDriver.lastScanResult`

**ID:** `SYMBOL-b392229cb4302f52` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:51–51`.

```dart
Libre3SensorInfo? get lastScanResult => _lastScanResult;
```

**Účel:** Vrátí poslední uložený výsledek metadata `scanSensor`.

**Vstupy a typy:** Žádný argument; čte `_lastScanResult`.

**Výstup:** `Libre3SensorInfo`?; na nové instanci `null`.

**Postup a větve:** Vrátí uloženou referenci. `_lastScanResult` zapisuje callback `scanSensor`, také hodnotou `null`; nativní adaptéry ji neaktualizují.

**Vedlejší účinky:** Bez transportu, kopie nebo obnovení dat.

**Chyby a meze:** Začátek nového scanu, timeout či Kotlin výsledek starý slot automaticky nemažou. Getter není důkaz čerstvého zpracování nebo živé session.

**Volající a návaznosti:** `scanSensor`.@onDiscovered:1 je nalezený zapisující callback; samostatný externí odběratel getteru nebyl nalezen.

**Čas a souběh:** Souběžný nebo opožděný callback může slot později přepsat. Vrácené DTO může sdílet mutable buffery.

**Konkrétní příklad — NOT_EXECUTED:** Metadata scan dříve uložil DTO; potom caller spustí `runKotlinActivation`.

**Očekávaný výsledek podle zdroje:** Nativní aktivační wrapper tento slot nepřepíše. Getter stále vrátí dřívější metadata, nikoli novou čerstvou odpověď.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-111e3ab28eda4eea"></a>
## `Libre3NfcScanDriver.isNfcAvailable`

**ID:** `SYMBOL-111e3ab28eda4eea` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:54–62`.

```dart
Future<bool> isNfcAvailable() async
```

**Účel:** Zjistí, zda obecné NFC API vrací stav enabled.

**Vstupy a typy:** Žádné argumenty; `NfcManager`.instance.checkAvailability().

**Výstup:** `Future<bool>`; pouze `NfcAvailability.enabled` vede na `true`.

**Postup a větve:** V try čeká na dostupnost a porovná enum. Catch zaloguje chybu a vrátí `false`.

**Vedlejší účinky:** Dotaz na NFC platformu a případný debug log. Nezapíná session.

**Chyby a meze:** False nerozlišuje disabled, unsupported ani chybu dotazu. True nedokládá Android NfcV kompatibilitu tagu, registraci vlastního Kotlin kanálu nebo oprávnění k aktivační operaci.

**Volající a návaznosti:** `scanSensor`, `scanAndActivate` a `sendFirstCommand` kontrolují tuto dostupnost; čtyři Kotlin adaptéry ji před svým invokeMethod nevolají.

**Čas a souběh:** Jde o okamžitý dotaz, nikoli trvalou subscription stavu. Lokálně čtený nfc_manager 4.1.1 vybírá platformu podle defaultTargetPlatform.

**Konkrétní příklad — NOT_EXECUTED:** Obecný checkAvailability vrátí disabled, unsupported nebo vyhodí symbolickou chybu E.

**Očekávaný výsledek podle zdroje:** Ve všech třech případech helper vrátí `false`. Z tohoto návratu nepoznáme důvod nedostupnosti.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-c427902d11f8db6c"></a>
## `Libre3NfcScanDriver.runKotlinActivation`

**ID:** `SYMBOL-c427902d11f8db6c` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:301–357`.

```dart
Future<Libre3ActivationResult> runKotlinActivation({
    int receiverId = DEFAULT_RECEIVER_ID,
  }) async
```

**Symbolický default:** `DEFAULT_RECEIVER_ID` zde zastupuje existující pevný číselný výchozí identifikátor; není to nová konstanta aplikace. Typ `int`, volitelnost a existence defaultu jsou zachované, doslovný zdroj má pracovní otisk.

**Účel:** Předá aktivaci vlastnímu Kotlin kanálu a převede mapovou odpověď na typovaný výsledek.

**Vstupy a typy:** Volitelný `int` `receiverId` s pevným zdrojovým defaultem. Číselný identifikátor se v dokumentaci zapisuje symbolicky jako `DEFAULT_RECEIVER_ID`; DebugPage běžně předává hodnotu z vlastního vstupu nebo nastavení.

**Výstup:** `Future<Libre3ActivationResult>`, nikoli nullable návrat. `success` je převzatá `bool` hodnota nativní mapy nebo `false` ve zpracované chybové větvi.

**Postup a větve:** `invokeMethod<Map>` volá runActivationSequence s mapou `receiverId`. Null odpověď vrátí neúspěšný DTO. Přetypuje `success` na `bool?` s default `false` a log na `List?`, jehož prvky převede toString. Při `success` vybere nullable `bleMac`, hex `blePin` a `resp2Hex`, `receiverId` a hex `cmdUsed`; chybějící `cmdUsed` používá zdrojový text a0, neparsovatelný dává `null`. Při vnitřním neúspěchu vrátí error nebo Unknown Kotlin error, raw `resp1Hex` a log. `PlatformException` má vlastní Platform prefix; ostatní zachycené chyby se převádějí na `success`=`false`.

**Vedlejší účinky:** Platform-channel požadavek na aktivní nativní NFC operaci, dekódování a diagnostické logy. Samotný Dart wrapper neukládá PIN/adresu do nastavení ani nemění `_lastScanResult`.

**Chyby a meze:** Převzatý `success`=`true` nevyžaduje nenulový PIN/adresu nebo CRC. Vadný typ mapy či hex může po proběhlé nativní operaci vytvořit nový failure DTO a zahodit původní log; nejde o rollback senzoru. Kód nemá vlastní timeout, retry, busy guard nebo automatický cancel.

**Volající a návaznosti:** DebugPage._scanLibre3Kotlin; aktuální registrace com.glucobite/libre3nfc mapuje runActivationSequence na runLibre3Activation. Nativní procedura je samostatně přijatý kontrakt, nikoli nově ověřený kryptografický algoritmus.

**Čas a souběh:** Future čeká na nativní odpověď a následný decode. Bez explicitního celkového limitu; jiná operace a zánik obrazovky nejsou tímto wrapperem synchronizované.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická mapová odpověď obsahuje `success`=`true`, ale neobsahuje `blePin`, `bleMac`, `resp2Hex` ani `cmdUsed`.

**Očekávaný výsledek podle zdroje:** Vznikne `success`=`true` DTO s `null` PIN/adresou/raw odpovědí a s výchozím příkazem A0. CRC ani `activationTime` se zde nevyplní a není tím ověřený senzor.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-2a072c4b3485a29b"></a>
## `Libre3NfcScanDriver.runKotlinActivation.@map:1`

**ID:** `SYMBOL-2a072c4b3485a29b` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:319–319`.

```dart
(e) => e.toString()
```

**Typový kontext callbacku:** `String Function(dynamic e)`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Převede jednu položku nativního aktivačního logu na text.

**Vstupy a typy:** `dynamic` e z raw List mapové odpovědi.

**Výstup:** `String`.

**Postup a větve:** Zavolá e.toString(); vnější toList materializuje seznam.

**Vedlejší účinky:** Samotný převod bez dalšího NFC.

**Chyby a meze:** Nezkoumá FATAL, úspěch, formát protokolu ani redakci obsahu. Null položka je text `null`, nikoli chybějící seznam.

**Volající a návaznosti:** Map v `runKotlinActivation`; stejně zapsané callbacky dalších adaptérů mají jiného vlastníka a ID.

**Čas a souběh:** Synchronní převod po návratu nativní odpovědi.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické položky logu jsou celé číslo 1 a `null`.

**Očekávaný výsledek podle zdroje:** Map vytvoří textové položky 1 a `null`. Samotný převod neurčí úspěch aktivace nebo čerstvost údajů.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-c774da810c9c70c7"></a>
## `Libre3NfcScanDriver._hexToBytes`

**ID:** `SYMBOL-c774da810c9c70c7` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:360–366`.

```dart
static Uint8List? _hexToBytes(String? hex)
```

**Účel:** Převede nepovinný hex text oddělený jednoduchými mezerami na byte buffer.

**Vstupy a typy:** `String?` hex.

**Výstup:** `Uint8List?`; `null` pro `null` nebo přesně prázdný řetězec.

**Postup a větve:** Rozdělí text literalem jedné mezery, parsuje každý token v soustavě 16 a předá seznam `Uint8List`.fromList.

**Vedlejší účinky:** Alokace seznamu a bufferu; nemění zdrojový text.

**Chyby a meze:** Neprovádí trim, sloučení mezer, kontrolu délky PIN ani vlastní catch. Bílé znaky či dvojité mezery mohou dát prázdný nebo neparsovatelný token a `FormatException`. Výsledný byte kontejner není kontrola věcné platnosti odpovědi.

**Volající a návaznosti:** `runKotlinActivation` používá pro `blePin`, `resp2Hex` nebo `resp1Hex`. Jeho try zachytí i výjimku tohoto decoderu.

**Čas a souběh:** Synchronní parser bez retry; nezajišťuje atomickou platnost celé nativní odpovědi.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické vstupy jsou hex text 01 0a a potom stejný text s dvojitou mezerou mezi tokeny.

**Očekávaný výsledek podle zdroje:** První vytvoří dva bajty. Druhý obsahuje prázdný token a může vyvolat `FormatException`; v `runKotlinActivation` se chyba převádí na failure DTO.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-3f4e812ebba05469"></a>
## `Libre3NfcScanDriver._hexToBytes.@map:1`

**ID:** `SYMBOL-3f4e812ebba05469` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:364–364`.

```dart
(h) => int.parse(h, radix: 16)
```

**Typový kontext callbacku:** `int Function(String h)`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Parsuje jeden token hex decoderu.

**Vstupy a typy:** `String` h po split jednou mezerou.

**Výstup:** `int` z `int`.parse(h, radix:16).

**Postup a větve:** Volá `int`.parse v soustavě 16. Následný převod na `Uint8List` probíhá až v calleru.

**Vedlejší účinky:** Bez I/O a bez změny session.

**Chyby a meze:** Prázdný nebo vadný token vyvolá `FormatException`. Callback sám nevynucuje rozsah bajtu nebo délku celého PIN.

**Volající a návaznosti:** parts.map v `_hexToBytes`.

**Čas a souběh:** Synchronní; první parsovací chyba přeruší materializaci seznamu.

**Konkrétní příklad — NOT_EXECUTED:** Tokeny jsou syntetické 0a a prázdný řetězec.

**Očekávaný výsledek podle zdroje:** První `int`.parse vrátí 10; druhý vyhodí `FormatException`. Callback sám nekontroluje výslednou délku PIN.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-22c349b4501e74c4"></a>
## `Libre3NfcScanDriver.runKotlinDiagnostic`

**ID:** `SYMBOL-22c349b4501e74c4` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:369–386`.

```dart
Future<List<String>> runKotlinDiagnostic() async
```

**Účel:** Získá textový log nativní laboratorní diagnostiky.

**Vstupy a typy:** Žádné argumenty; vlastní statický `MethodChannel`.

**Výstup:** `Future<List<String>>`; také chyby jsou vrácené jako seznam textů.

**Postup a větve:** Volá runDiagnostic přes `invokeMethod<Map>`. Null mapa vrací Error: `null` `response`. Chybějící nebo `null` log má fallback Error: no log in `response`; jinak převede všechny položky toString. `PlatformException` vrátí vlastní text s message, ostatní catch Error s výjimkou.

**Vedlejší účinky:** Požádá nativní diagnostiku o skutečnou NFC komunikaci; samotný wrapper jen převádí odpověď a vypisuje začátek. Přijatá nativní procedura zahrnuje i aktivní příkazy, název diagnostic neznamená read only.

**Chyby a meze:** Nekontroluje vnitřní `success` ani význam řádků, takže log obsahující FATAL může být normální úspěšně vrácený seznam. Prázdný seznam zůstane prázdný; fallback se týká `null`. Není vlastní timeout, retry nebo ukládání metadata výsledku.

**Volající a návaznosti:** DebugPage._runNfcDiagnostic; channel registrace předává runDiagnostic do runLibre3Diagnostic. Nativní výpočet či vendor kompatibilita se tímto okruhem znovu neschvalují.

**Čas a souběh:** Čeká na nativní odpověď bez vlastního limitu; zánik UI neruší tento požadavek.

**Konkrétní příklad — NOT_EXECUTED:** Nativní log má jedinou syntetickou položku FATAL DEMO a odpověď je jinak platná mapa.

**Očekávaný výsledek podle zdroje:** Dart vrátí běžný seznam obsahující FATAL DEMO. Nezavede samostatný `success`=`false` jen podle významu zprávy.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-a5461603c07e0eba"></a>
## `Libre3NfcScanDriver.runKotlinDiagnostic.@map:1`

**ID:** `SYMBOL-a5461603c07e0eba` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:377–377`.

```dart
(e) => e.toString()
```

**Typový kontext callbacku:** `String Function(dynamic e)`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Změní jednu diagnostickou položku na `String`.

**Vstupy a typy:** `dynamic` e z nativního log List.

**Výstup:** `String` z toString().

**Postup a větve:** Pouze převod jedné hodnoty; caller skládá `List<String>`.

**Vedlejší účinky:** Bez nového NFC příkazu.

**Chyby a meze:** Není parser stavu, měření ani maskování. Textová přítomnost chyb není převedena na samostatný `bool`.

**Volající a návaznosti:** `runKotlinDiagnostic` map.

**Čas a souběh:** Synchronní část po dokončení nativního Future.

**Konkrétní příklad — NOT_EXECUTED:** Diagnostický map callback dostane syntetické celé číslo 7.

**Očekávaný výsledek podle zdroje:** Vrátí `String` 7. Nejde o vypočtenou glukózovou metriku.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-59b3414095a54f60"></a>
## `Libre3NfcScanDriver.gen2ReadAttribute`

**ID:** `SYMBOL-59b3414095a54f60` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:389–405`.

```dart
Future<List<String>> gen2ReadAttribute() async
```

**Účel:** Předá nativní Gen2 readAttribute požadavek a vrátí jeho textový log.

**Vstupy a typy:** Žádné Dart argumenty; název `gen2ReadAttribute` ve vlastním kanálu.

**Výstup:** `Future<List<String>>` včetně textových chyb.

**Postup a větve:** Null odpověď vrací Error: `null` `response`. Jinak mapuje `response`.log přes toString; `null` log má fallback Error: no log. `PlatformException` a ostatní výjimky převádí na odlišně prefixované seznamy.

**Vedlejší účinky:** Nativní požadavek na NFC komunikaci a lokální zpracování logu. V Dart wrapperu se UID, stav ani atributy nedekódují.

**Chyby a meze:** Neověřuje úspěch obsahu nebo čerstvost UID. Prázdný log je platný prázdný seznam z pohledu adapteru. Žádný vlastní timeout, retry, availability precheck či busy guard.

**Volající a návaznosti:** DebugPage._gen2ReadAttribute a také _l2pGuideNfcScan. Nativní handler volá runGen2SingleCmd s label readAttribute. Průvodce pak zvlášť hledá UID v textu, při nenalezení používá uložené Libre3 UID a stav OK odvozuje z uid!=`null`; to není potvrzení nového NFC čtení.

**Čas a souběh:** Future dokončení znamená nativní odpověď/obslouženou chybu. Bounded caller může použít dříve uložená metadata; žádný nový pozorovaný incident se tím netvrdí.

**Konkrétní příklad — NOT_EXECUTED:** Odpověď readAttribute má log=[], zatímco v druhé situaci chybí celá mapa.

**Očekávaný výsledek podle zdroje:** První výsledek zůstane prázdný seznam; druhý vrátí seznam s Error: `null` `response`. Nejde o shodný stav.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-6c66527ab458b672"></a>
## `Libre3NfcScanDriver.gen2ReadAttribute.@map:1`

**ID:** `SYMBOL-6c66527ab458b672` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:397–397`.

```dart
(e) => e.toString()
```

**Typový kontext callbacku:** `String Function(dynamic e)`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Převede jeden řádek readAttribute odpovědi na text.

**Vstupy a typy:** `dynamic` e z `List?` `response`.log.

**Výstup:** `String`.

**Postup a větve:** e.toString(), bez další interpretace.

**Vedlejší účinky:** Bez I/O navíc.

**Chyby a meze:** Neparsuje UID, `patchInfo`, chybu nebo číselný atribut. Případné zpracování textu provádí až caller v debug průvodci.

**Volající a návaznosti:** Map v `gen2ReadAttribute`.

**Čas a souběh:** Synchronní převod; nepřidává časovou či účetní validaci.

**Konkrétní příklad — NOT_EXECUTED:** Položka readAttribute logu je syntetická mapa s nenumerickým obsahem.

**Očekávaný výsledek podle zdroje:** Vrátí se její toString reprezentace. UID z ní tento callback sám nevybere; průvodce má vlastní textové hledání a fallback.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-a79c4b46fe033f00"></a>
## `Libre3NfcScanDriver.gen2ReadChallenge`

**ID:** `SYMBOL-a79c4b46fe033f00` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:408–424`.

```dart
Future<List<String>> gen2ReadChallenge() async
```

**Účel:** Vyžádá nativní Gen2 readChallenge a zpřístupní diagnostický log.

**Vstupy a typy:** Žádné Dart argumenty; method-channel jméno `gen2ReadChallenge`.

**Výstup:** `Future<List<String>>`, nikoli typovaný nebo ověřený nonce buffer.

**Postup a větve:** Volá `invokeMethod<Map>`, zpracuje `null` mapu a log stejně jako readAttribute s vlastními fallback texty, `PlatformException` a obecným catch.

**Vedlejší účinky:** NFC operace provedená nativním handlerem, debug log a převod odpovědi.

**Chyby a meze:** Samotný komentář o délce nonce neznamená, že tato metoda délku nebo správnost nonce ověřuje. Vnitřní `success`/FATAL text nevyhodnocuje. Bez vlastního timeoutu/retry.

**Volající a návaznosti:** DebugPage._gen2ReadChallenge; MainActivity směruje na runGen2SingleCmd s label readChallenge a jinou požadovanou větví.

**Čas a souběh:** Čekání na kanál je samostatné od obsluhy UI. Dvě podobné metody nejsou alias jedné nativní operace.

**Konkrétní příklad — NOT_EXECUTED:** Nativní readChallenge vrátí textový log Error: DEMO bez `PlatformException`.

**Očekávaný výsledek podle zdroje:** Wrapper jej předá jako seznam řádků. Nevytvoří ověřený nonce buffer ani zvláštní chybový typ.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-5fdc06c34bbb3f08"></a>
## `Libre3NfcScanDriver.gen2ReadChallenge.@map:1`

**ID:** `SYMBOL-5fdc06c34bbb3f08` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:416–416`.

```dart
(e) => e.toString()
```

**Typový kontext callbacku:** `String Function(dynamic e)`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Převede položku challenge logu na text.

**Vstupy a typy:** `dynamic` e.

**Výstup:** `String` z e.toString().

**Postup a větve:** Jediný synchronní převod, vnější caller vytvoří seznam.

**Vedlejší účinky:** Bez I/O a bez dešifrování.

**Chyby a meze:** Nevytváří nonce kontrakt ani validovaný autentizační výsledek.

**Volající a návaznosti:** Map pod `gen2ReadChallenge`; odlišná lexikální identita od dalších map callbacků.

**Čas a souběh:** Bez cache, časů nebo vlastního retry.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická položka challenge logu je `null`.

**Očekávaný výsledek podle zdroje:** Vznikne doslovný `String` `null`, nikoli chybějící celý log nebo flag neúspěchu.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-8acaa21207e3328f"></a>
## `Libre3NfcScanDriver.scanSensor`

**ID:** `SYMBOL-8acaa21207e3328f` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:430–484`.

```dart
Future<Libre3SensorInfo?> scanSensor({
    int? accountId,
    int? nfcCommand,
    String? libreViewAccountId,
    bool skipFirstCommand = false,
    bool skipBlockRead = false,
  }) async
```

**Účel:** Provede starší metadata NFC scan s volitelným pokusem o PIN.

**Vstupy a typy:** `int?` `accountId`, `int?` `nfcCommand`, `String?` `libreViewAccountId`, `bool` `skipFirstCommand`=`false` a `bool` `skipBlockRead`=`false`. Parametry předá `_processTag`.

**Výstup:** `Future<Libre3SensorInfo?>`; `null` pokrývá nedostupnost, timeout, nekompatibilní/krátký tag i různé chyby.

**Postup a větve:** Ověří `isNfcAvailable`. Založí Completer a startSession pro iso15693 se svým async onDiscovered. Po návratu setupu čeká na completer.future.timeout 30 s; timeout callback zkusí stopSession a vrátí `null`. Outer catch chyby session také vrací `null`.

**Vedlejší účinky:** Globální NFC session, čtení metadata a případně aktivační příkaz v `_processTag`; callback zapisuje `_lastScanResult`. Není zaručeně pasivní čtení.

**Chyby a meze:** Metoda je zdrojem označená deprecated a v aktuálním mobile/lib nemá nalezené externí volání. Nemá busy guard ani finally celého flow; timeout nedokončí původní completer nebo nezneplatní callback. Chyba async callbacku není automaticky chybou setup Future.

**Volající a návaznosti:** `NfcManager` a `_processTag`; současná DebugPage místo této cesty používá jinou Dart aktivaci nebo Kotlin adaptéry. Zastaralá deklarace zůstává skutečnou implementovanou jednotkou.

**Čas a souběh:** 30 s čekání začíná až po startSession. Timeout obsluha navíc awaituje stopSession bez vlastního limitu; nejde o pevný celkový limit. Globální session a opožděný callback nemají generační ochranu a mohou ovlivnit jiný scan.

**Konkrétní příklad — NOT_EXECUTED:** Metadata scan čeká na completer a vyprší jeho 30 s limit; starý async callback může ještě běžet.

**Očekávaný výsledek podle zdroje:** Výsledkem timeout obsluhy je `null` po pokusu o stopSession. Původní completer tím není dokončený a opožděný callback nemá generační zákaz zápisu.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-9609935f3178e702"></a>
## `Libre3NfcScanDriver.scanSensor.@onDiscovered:1`

**ID:** `SYMBOL-9609935f3178e702` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:450–467`.

```dart
(NfcTag tag) async
```

**Typový kontext callbacku:** `void Function(NfcTag tag)`. Plugin očekává void callback, ale skutečná closure má async tělo; Android dispatcher nečeká na jeho návratové Future.

**Účel:** Zpracuje nalezený tag, uloží metadata a dokončí čekající scan.

**Vstupy a typy:** `NfcTag` tag; closure používá parametry `scanSensor` a `Completer<Libre3SensorInfo?>`. Plugin očekává `void Function(NfcTag)`, skutečná async closure má asynchronní tělo.

**Výstup:** Asynchronní průchod s možností complete(info) či complete(`null`); plugin dispatcher jeho návratové Future neawaituje.

**Postup a větve:** Await `_processTag`, uloží výsledek včetně `null` do `_lastScanResult`, teprve potom await stopSession a dokončí dosud nedokončený completer. Catch zaloguje chybu, znovu awaituje stopSession s errorMessageIos a poté dokončí `null`.

**Vedlejší účinky:** Může komunikovat se senzorem přes `_processTag`, přepsat cache výsledku, zastavit globální session a dokončit čekání.

**Chyby a meze:** StopSession v catch není chráněný dalším try; druhé selhání může zabránit complete. Slot už může obsahovat info i když caller později dostane `null` přes timeout. Kontrola isCompleted brání dvojímu complete, ne duplicitnímu zpracování nebo pozdnímu zápisu.

**Volající a návaznosti:** onDiscovered argument `NfcManager`.startSession ve `scanSensor`. Android dispatcher 4.1.1 volá uložený `void` callback bez await.

**Čas a souběh:** Více doručených tagů může zahájit překrývající se async těla. Callback po timeoutu nemá vlastní cancel/generation kontrolu.

**Konkrétní příklad — NOT_EXECUTED:** Zpracování tagu vrátí info, první stopSession vyhodí E a druhý stopSession uvnitř catch vyhodí další chybu.

**Očekávaný výsledek podle zdroje:** `_lastScanResult` už obsahuje info, ale callback nemusí dokončit completer. Vnější čekání může později vrátit `null` přes timeout.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-84e658e26d161a5d"></a>
## `Libre3NfcScanDriver.scanSensor.@onTimeout:1`

**ID:** `SYMBOL-84e658e26d161a5d` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:472–478`.

```dart
() async
```

**Typový kontext callbacku:** `FutureOr<Libre3SensorInfo?> Function()`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Zkusí uzavřít session po vypršení čekání a poskytne `null`.

**Vstupy a typy:** Žádné argumenty; používá globální `NfcManager`.

**Výstup:** `Future<Libre3SensorInfo?>` ve skutečné async timeout obsluze, výsledná hodnota `null`.

**Postup a větve:** Zaloguje timeout, zkusí await stopSession, zachycenou chybu pohltí a vrátí `null`.

**Vedlejší účinky:** Pokus o zastavení NFC session a debug výpis.

**Chyby a meze:** Neprovede complete původního completeru ani nezruší již běžící async zpracování tagu. Pohlcená chyba není potvrzení fyzického ukončení NFC.

**Volající a návaznosti:** onTimeout completer.future.timeout ve `scanSensor`.

**Čas a souběh:** Po 30 s vypršení může obsluha ještě čekat na stopSession; pozdější callback může dál zapisovat `_lastScanResult`.

**Konkrétní příklad — NOT_EXECUTED:** Po vypršení čekání stopSession vyhodí symbolickou chybu E.

**Očekávaný výsledek podle zdroje:** Timeout callback tuto chybu pohltí a vrátí `null`. Nevytvoří důkaz fyzického ukončení ani nezruší již běžící zpracování tagu.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-6287da0bb8b8138c"></a>
## `Libre3NfcScanDriver._processTag`

**ID:** `SYMBOL-6287da0bb8b8138c` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:691–805`.

```dart
Future<Libre3SensorInfo?> _processTag(
    NfcTag tag,
    int? accountId,
    String? libreViewAccountId,
    int? nfcCommand, {
    bool skipFirstCommand = false,
    bool skipBlockRead = false,
  }) async
```

**Účel:** Složí metadata z Android NFC V tagu a podle identifikátoru případně zkusí získat PIN.

**Vstupy a typy:** `NfcTag`, `int?` `accountId`, `String?` `libreViewAccountId`, `int?` `nfcCommand`; named `bool` `skipFirstCommand`=`false` a `skipBlockRead`=`false`. `accountId` je zde receiver identifikátor, nikoli ověřené přihlášení k backendu.

**Výstup:** `Future<Libre3SensorInfo?>`. Null pro nepoužitelnou technologii nebo UID kratší než osm bajtů; jinak může být DTO i bez `patchInfo` nebo úspěšné aktivace.

**Postup a větve:** Převede tag na `NfcVAndroid`, přečte UID a kontroluje jen minimální délku. Pokud `skipBlockRead` není `true`, sekvenčně zkouší bloky 0–15; každou chybu pouze loguje a pokračuje. U odpovědi delší než čtyři bajty odstraní první bajt bez ověření flagu/CRC, kratší ponechá celou. `patchInfo` vybere z prvních šesti bajtů bloku 0, případně z prvních šesti bajtů spojení dostupných bloků 0–2. `accountId` má přednost; jinak neprázdný `libreViewAccountId` předá legacy hash helperu. Při vyřešeném receiver ID volá explicitní command jednou, nebo A0 a poté A8 pouze když první nenulový výsledek obsahuje `success`=`false` a nenulový error. Vrátí UID, patch, `rawBlocks` a poslední `activationResult`.

**Vedlejší účinky:** Aktivní čtení bloků, diagnostické logy a případné aktivační transceive v delegovaném helperu. Výsledek uchovává UID a surové buffery v paměti.

**Chyby a meze:** `skipFirstCommand` je přijatý parametr, ale v tomto těle se nepoužívá; neblokuje PIN větev. `skipBlockRead` potlačí pouze blokové čtení, nikoli identifikaci nebo aktivaci. Dílčí či neověřené odpovědi mohou stále vytvořit DTO; návrat není garance úplné paměti, platného protokolu, CRC, BLE spojení nebo glykémie. Android adaptér nemusí být použitelný jen proto, že obecná dostupnost na jiné platformě vyšla `true`.

**Volající a návaznosti:** `scanSensor` callback; `_attemptPinExtraction` a legacy hash jsou zde jen potřebný kontext samostatně odložených jednotek, jejich kryptografie nebo vendor správnost se tímto nerozhoduje.

**Čas a souběh:** Bloky se čtou sekvenčně, chyby mají pokračování bez vlastního retry stejného bloku. Automatické A0→A8 je omezená podmíněná strategie, nikoli neomezené opakování. Žádný vlastní celkový timeout nebo account/server fence.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický kompatibilní tag má UID dostatečné délky, je předaný receiver identifikátor, `skipFirstCommand`=`true` a `skipBlockRead`=`true`.

**Očekávaný výsledek podle zdroje:** Bloková smyčka se přeskočí a `patchInfo` může zůstat `null`, ale `skipFirstCommand` se v těle nepoužívá a PIN větev může pokračovat. Příklad není provedená NFC aktivace.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-f18e200baa15a4d3"></a>
## `Libre3SensorInfo`

**ID:** `SYMBOL-f18e200baa15a4d3` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1103–1127`.

```dart
class Libre3SensorInfo
```

**Účel:** Uchová metadata tagu a případný výsledek samostatného pokusu o PIN.

**Vstupy a typy:** Čtyři pole: `Uint8List?` `sensorUid`, `Uint8List?` `patchInfo`, `Map<int, Uint8List>` `rawBlocks` a `Libre3ActivationResult`? `activationResult`.

**Výstup:** Objekt se čtyřmi final referencemi a odvozeným `String` `uidHex`.

**Postup a větve:** Konstruktor uloží data bez jejich změny. `_processTag` může naplnit UID a dílčí bloky, patch i `activationResult` mohou zůstat `null`.

**Vedlejší účinky:** Samotný model nic neodesílá a neukládá; drží raw údaje v paměti.

**Chyby a meze:** Nekontroluje délku UID/patch, úplnost bloků, CRC nebo shodu flagů. Final reference nejsou obranná kopie mapy a byte bufferů. Není to měření glykémie ani potvrzení aktivace.

**Volající a návaznosti:** `_processTag` a cache `scanSensor`; metadata getter `lastScanResult` vrací tento objekt. Legacy deriveEncryptionKey mimo vlastní rozsah používá metadata jinak a není tímto modelem validovaný.

**Čas a souběh:** Bez vlastního času nebo expiry. Předaný mutable obsah se může později změnit i při stejné final referenci.

**Konkrétní příklad — NOT_EXECUTED:** Caller předá mutable mapu `rawBlocks` a po konstrukci změní jednu položku nebo její buffer.

**Očekávaný výsledek podle zdroje:** Stejná final reference v DTO může novou změnu vidět; konstrukce nevytvořila hlubokou kopii.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-55b4029487eca6d4"></a>
## `Libre3SensorInfo.new`

**ID:** `SYMBOL-55b4029487eca6d4` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1104–1109`.

```dart
const Libre3SensorInfo({
    this.sensorUid,
    this.patchInfo,
    this.rawBlocks = const {},
    this.activationResult,
  });
```

**Rozvinutý typový kontrakt:**

```dart
const Libre3SensorInfo({Uint8List? sensorUid, Uint8List? patchInfo, Map<int, Uint8List> rawBlocks = const {}, Libre3ActivationResult? activationResult})
```

Skutečný field-formal zápis výše zůstává oddělený od tohoto doplnění typů polí.

**Účel:** Vytvoří metadata DTO s volitelnými položkami.

**Vstupy a typy:** Named optional `sensorUid`, `patchInfo`, `activationResult` mají default `null`; `rawBlocks` má default const {}. Typy jsou rozepsané vedle skutečné field-formal deklarace.

**Výstup:** `Libre3SensorInfo`; const instance při konstantních argumentech.

**Postup a větve:** Pouze přímé přiřazení čtyř field-formal parametrů.

**Vedlejší účinky:** Konstrukce objektu bez NFC, derivace klíče nebo serializace.

**Chyby a meze:** Nepředané UID dává v getteru text unknown, explicitně prázdný buffer dává prázdný text. Konstruktor délku neověřuje a předanou mapu nekopíruje.

**Volající a návaznosti:** `_processTag` a případný jiný explicitní caller; model nemá další tovární validaci.

**Čas a souběh:** Synchronní konstrukce. Const výchozí mapa nezaručuje neměnitelnost mapy, kterou caller předá místo ní.

**Konkrétní příklad — NOT_EXECUTED:** První `Libre3SensorInfo` je bez argumentů, druhý má výslovně prázdný `sensorUid`.

**Očekávaný výsledek podle zdroje:** První `uidHex` je text unknown, druhý prázdný `String`. Ani jeden nevytváří ověřený osmibajtový UID.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-be876047988d7a3d"></a>
## `Libre3SensorInfo.uidHex`

**ID:** `SYMBOL-be876047988d7a3d` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1124–1126`.

```dart
String get uidHex => sensorUid != null
      ? sensorUid!.map((b) => b.toRadixString(16).padLeft(2, '0')).join(':')
      : 'unknown';
```

**Účel:** Vytvoří čitelný hex zápis uloženého UID.

**Vstupy a typy:** `Uint8List?` `sensorUid`.

**Výstup:** `String`; pro `null` doslovný text unknown.

**Postup a větve:** Při nenulovém bufferu převede každý bajt na lowercase hex šířky alespoň dva a spojí dvojtečkou. Prázdný buffer vede na prázdný řetězec.

**Vedlejší účinky:** Alokace textu, bez dalšího čtení tagu.

**Chyby a meze:** Neověřuje osmibajtovou délku a nemaskuje identifikátor. unknown je zástupný text, nikoli obnovené UID.

**Volající a návaznosti:** Getter metadata DTO, případné vývojové zobrazení; není to nový transportní nebo přihlašovací identifikátor.

**Čas a souběh:** Synchronní odvození z momentálního bufferu; po jeho vnější změně může další getter vrátit jiný text.

**Konkrétní příklad — NOT_EXECUTED:** Pouze syntetické `sensorUid` hodnoty jsou [1,10], `null` a prázdný buffer.

**Očekávaný výsledek podle zdroje:** Getter postupně vrátí 01:0a, unknown a prázdný `String`. Příklady nepoužívají skutečný senzorový identifikátor.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-948c89fab09fefb7"></a>
## `Libre3SensorInfo.uidHex.@map:1`

**ID:** `SYMBOL-948c89fab09fefb7` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1125–1125`.

```dart
(b) => b.toRadixString(16).padLeft(2, '0')
```

**Typový kontext callbacku:** `String Function(int b)`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Převede jeden UID bajt do hex textu.

**Vstupy a typy:** `int` b z `Uint8List`.

**Výstup:** `String`.

**Postup a větve:** b.toRadixString(16).padLeft(2, '0'); spojení dvojtečkami je až v calleru.

**Vedlejší účinky:** Bez I/O a změny bufferu.

**Chyby a meze:** Formátování není redakce, hash ani ověření původu identifikátoru.

**Volající a návaznosti:** `sensorUid`.map v getteru `uidHex`.

**Čas a souběh:** Synchronní převod jednoho prvku.

**Konkrétní příklad — NOT_EXECUTED:** UID map callback dostane pouze syntetický bajt 10.

**Očekávaný výsledek podle zdroje:** Výsledkem je lowercase text 0a. Spojení dvojtečkami provádí až caller a obsah se nemaskuje.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-2a389a75cc430251"></a>
## `Libre3ActivationResult`

**ID:** `SYMBOL-2a389a75cc430251` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1130–1178`.

```dart
class Libre3ActivationResult
```

**Účel:** Rozliší formátový výsledek aktivační cesty a související diagnostická data.

**Vstupy a typy:** Deset polí celkem: required `bool` `success`; `String?` `bleAddress`, `Uint8List?` `blePin`, `DateTime?` `activationTime`, `bool?` `crcValid`, `String?` error, `Uint8List?` `rawResponse`, `int?` `usedReceiverId`, `int?` `usedCommand` a `List<String>` `strategyLog`.

**Výstup:** DTO s final referencemi a `String` getterem `blePinHex`.

**Postup a větve:** Neodvozuje žádná další pole. Jednotliví produceři mají různé kontrakty: Kotlin wrapper mapuje jen vybrané položky a `activationTime`/CRC sám nevyplňuje; oddělený Dart parser může uvést CRC jako informaci, aniž by `false` samo změnilo `success` na `false`.

**Vedlejší účinky:** Samotný model jen drží data. Může obsahovat adresu, PIN a raw odpověď bez maskování, přestože některé transportní logy jsou redacted.

**Chyby a meze:** `success` není záruka nenulového PIN/adresy, platného CRC, BLE handshake nebo glykémie. Null `crcValid` znamená nepředané hodnocení, nikoli `true`. Seznam i buffery mohou být sdílené a mutable.

**Volající a návaznosti:** `runKotlinActivation` a oddělené Dart aktivační cesty. DebugPage zobrazuje výsledek a ukládá jen nenulový PIN/adresu po `success`; BLE setActivationData má vlastní samostatný kontrakt.

**Čas a souběh:** Nemá vlastní životnost, časovou platnost údajů ani account/server vazbu. `activationTime` je pouze předaná hodnota, ne čas vytvoření DTO.

**Konkrétní příklad — NOT_EXECUTED:** DTO obsahuje `success`=`true`, `blePin`=`null` a `crcValid`=`false`.

**Očekávaný výsledek podle zdroje:** Model tuto kombinaci uchová; sám nepřehodnotí úspěch, neobnoví PIN a nic nepošle senzoru.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-15f7a35e4ddaaffc"></a>
## `Libre3ActivationResult.new`

**ID:** `SYMBOL-15f7a35e4ddaaffc` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1131–1142`.

```dart
const Libre3ActivationResult({
    required this.success,
    this.bleAddress,
    this.blePin,
    this.activationTime,
    this.crcValid,
    this.error,
    this.rawResponse,
    this.usedReceiverId,
    this.usedCommand,
    this.strategyLog = const [],
  });
```

**Rozvinutý typový kontrakt:**

```dart
const Libre3ActivationResult({required bool success, String? bleAddress, Uint8List? blePin, DateTime? activationTime, bool? crcValid, String? error, Uint8List? rawResponse, int? usedReceiverId, int? usedCommand, List<String> strategyLog = const []})
```

Skutečný field-formal zápis výše zůstává oddělený od tohoto doplnění typů polí.

**Účel:** Sestaví aktivační DTO bez skryté validace.

**Vstupy a typy:** Povinný named `bool` `success` a devět volitelných named parametrů. `strategyLog` má default const [], zbývající položky `null`; přesné typy jsou v rozvinutém kontraktu.

**Výstup:** `Libre3ActivationResult`; při konstantních argumentech může být const.

**Postup a větve:** Field-formals přímo přiřadí všechny hodnoty.

**Vedlejší účinky:** Pouze konstrukce a držení referencí v paměti.

**Chyby a meze:** Přijme i `success`=`true` s `blePin`=`null` nebo `crcValid`=`false`. Nespojuje hodnoty z jiného výsledku a nevytváří validaci délky, pořadí příkazů nebo vlastnictví senzoru.

**Volající a návaznosti:** Chybové a úspěšné větve Kotlin/Dart aktivačních cest; přesný caller určuje význam vyplněných polí.

**Čas a souběh:** Synchronní. Předaný mutable `strategyLog` není konstrukcí hluboce zmrazený.

**Konkrétní příklad — NOT_EXECUTED:** Caller vytvoří neúspěšný aktivační DTO se symbolickou BLE adresou a mutable `strategyLog`.

**Očekávaný výsledek podle zdroje:** Konstruktor neověřuje soulad adresy se `success`. Pozdější změna původního logu se může projevit i v DTO.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-298a5fb620b6b728"></a>
## `Libre3ActivationResult.blePinHex`

**ID:** `SYMBOL-298a5fb620b6b728` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1175–1177`.

```dart
String get blePinHex => blePin != null
      ? blePin!.map((b) => b.toRadixString(16).padLeft(2, '0')).join(' ')
      : 'null';
```

**Účel:** Připraví hex text PIN bufferu pro vývojové zobrazení.

**Vstupy a typy:** `Uint8List?` `blePin`.

**Výstup:** `String`, pro `null` doslovný text `null`; nejde o nullable návrat.

**Postup a větve:** Nenulové bytes převede lowercase hex po dvou znacích a spojí jednoduchou mezerou. Prázdný buffer vede na prázdný řetězec.

**Vedlejší účinky:** Alokace textu, bez NFC nebo ukládání.

**Chyby a meze:** Není maskování a neověřuje čtyřbajtovou délku PIN. Doslovný text `null` se musí odlišit od skutečně chybějícího bufferu.

**Volající a návaznosti:** DebugPage aktivaci vypisuje; do nastavení ukládá `blePinHex` až po samostatné podmínce `blePin`!=`null`. Samotný getter nic nepersistuje.

**Čas a souběh:** Synchronní odvození; při změně sdíleného bufferu se může příští výsledek změnit.

**Konkrétní příklad — NOT_EXECUTED:** Pouze syntetický PIN buffer je [0,15]; další dvě situace mají `null` a prázdný buffer.

**Očekávaný výsledek podle zdroje:** `blePinHex` vrátí 00 0f, doslovný text `null` a prázdný `String`. Není to maskování a samotný getter nic neukládá.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-4d4c4e5d0b5a4ace"></a>
## `Libre3ActivationResult.blePinHex.@map:1`

**ID:** `SYMBOL-4d4c4e5d0b5a4ace` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1176–1176`.

```dart
(b) => b.toRadixString(16).padLeft(2, '0')
```

**Typový kontext callbacku:** `String Function(int b)`. Jde o kontrakt použití, nikoli další pojmenovanou funkci.

**Účel:** Naformátuje jeden PIN bajt.

**Vstupy a typy:** `int` b z `Uint8List`.

**Výstup:** `String`.

**Postup a větve:** toRadixString(16).padLeft(2, '0'); vnější join vkládá mezery.

**Vedlejší účinky:** Bez I/O a bez změny vstupu.

**Chyby a meze:** Výstup je přímo čitelný hex, nikoli bezpečné začernění nebo nový autentizační materiál. Dokumentační příklad používá pouze syntetické hodnoty.

**Volající a návaznosti:** `blePin`.map v `blePinHex`; jde o jinou identitu než podobný UID formatter.

**Čas a souběh:** Synchronní jednotkový převod.

**Konkrétní příklad — NOT_EXECUTED:** PIN map callback dostane pouze syntetický bajt 255.

**Očekávaný výsledek podle zdroje:** Výsledkem je text ff; nejedná se o skutečný přístupový údaj ani kryptografickou operaci.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-0c438220f2464605"></a>
## `Libre3FirstCmdResult`

**ID:** `SYMBOL-0c438220f2464605` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1181–1216`.

```dart
class Libre3FirstCmdResult
```

**Účel:** Uchová dílčí výsledek staršího prvního NFC příkazu.

**Vstupy a typy:** Osm polí: `bool` `success`, `bool` `tagLost`, `Uint8List?` `response`, `int` `suggestedCommand`, `Uint8List?` tagId, `String?` error, `Uint8List?` `patchInfo` a `int?` `sensorState`.

**Výstup:** Výsledkový objekt první fáze, nikoli hotová aktivace s PIN.

**Postup a větve:** Neprovádí vlastní interpretaci. Odložený producer `sendFirstCommand` může vrátit `success`=`true` i s `tagLost`=`true` a `response`=`null`; také návrh příkazu je jen pole výsledku.

**Vedlejší účinky:** Samotný model žádnou session nezahajuje a nepřepíná příkaz.

**Chyby a meze:** TagLost flag v produceru vychází z vybraných textů výjimky včetně IOException; není tím prokázaný reset konkrétního senzoru. Success samo neznamená bezchybnou odpověď, platné CRC nebo dokončení druhé fáze. Buffery zůstávají mutable referencemi.

**Volající a návaznosti:** `sendFirstCommand` a jeho callbacky z odloženého okruhu; v aktuálním mobile/lib nebyl nalezen jejich externí caller. Model zůstává platnou zdrojovou jednotkou.

**Čas a souběh:** Bez vlastního času/expiry nebo zajištění návaznosti další session. Stará fáze je oddělená od nynější single-session a Kotlin cesty.

**Konkrétní příklad — NOT_EXECUTED:** Výsledek první fáze má `success`=`true`, `tagLost`=`true` a `response`=`null`.

**Očekávaný výsledek podle zdroje:** Takovou kombinaci může vytvořit odložený producer; neprokazuje dokončenou aktivaci nebo získaný PIN. Model ji neodmítne.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

<a id="symbol-18496452613ab74f"></a>
## `Libre3FirstCmdResult.new`

**ID:** `SYMBOL-18496452613ab74f` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1182–1191`.

```dart
const Libre3FirstCmdResult({
    required this.success,
    this.tagLost = false,
    this.response,
    this.suggestedCommand = 0xA0,
    this.tagId,
    this.error,
    this.patchInfo,
    this.sensorState,
  });
```

**Rozvinutý typový kontrakt:**

```dart
const Libre3FirstCmdResult({required bool success, bool tagLost = false, Uint8List? response, int suggestedCommand = 0xA0, Uint8List? tagId, String? error, Uint8List? patchInfo, int? sensorState})
```

Skutečný field-formal zápis výše zůstává oddělený od tohoto doplnění typů polí.

**Účel:** Vytvoří dílčí první-fázový DTO s explicitním `success`.

**Vstupy a typy:** Required `bool` `success`; `tagLost`=`false`, `suggestedCommand`=0xA0, ostatní nullable argumenty `null`.

**Výstup:** `Libre3FirstCmdResult`; const pro konstantní argumenty.

**Postup a větve:** Přímo přiřadí osm field-formal argumentů.

**Vedlejší účinky:** Pouze konstrukce objektu.

**Chyby a meze:** Default A0 se nevypočítává z `patchInfo`. Konstruktor nehlídá CRC, délky ani konzistenci `success`/`tagLost`/`response`; případné rozhodnutí udělal caller.

**Volající a návaznosti:** Úspěšné, chybové a timeout větve `sendFirstCommand`; samotný konstruktor žádný příkaz neodesílá.

**Čas a souběh:** Synchronní a bez vlastního úklidu nebo potvrzení předchozí session.

**Konkrétní příklad — NOT_EXECUTED:** `Libre3FirstCmdResult` je vytvořený jen s povinným `success`=`true`.

**Očekávaný výsledek podle zdroje:** `tagLost` je `false`, `suggestedCommand` A0 a ostatní pole `null`. Výchozí command se nevypočítal z `patchInfo` a sám nebyl odeslaný.

**Souvislosti:** [Technický tok a hranice výsledků](../../technika/libre3-nfc-adaptery-a-metadata.md) · [Přijatý nativní kontext](../../technika/libre-laboratorni-nfc.md).

