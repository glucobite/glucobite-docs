# Libre 3 NFC: orchestrace, odpovědi a lokální helpery

[Reference](../README.md) · [Souvislý technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [Přijatá první část](libre3-nfc-adaptery-a-metadata.md)

Tato reference vlastní 15 zbývajících existujících jednotek stejného Dart souboru. Třída má kompozitní popis seskupených polí a všech členů; dříve přijatých 27 jednotek je kontextem s vlastními odkazy. Žádný nativní AES/JVM handshake ani BLE algoritmus se tím znovu neověřuje. Každá karta obsahuje konkrétní příklad **NOT_EXECUTED**; skutečné identifikátory ani naměřená data nejsou použity.

## Rozcestník

- [`Libre3NfcScanDriver`](#symbol-187f12c7ab888835)
- [`Libre3NfcScanDriver.scanAndActivate`](#symbol-01722f203ea54638)
- [`Libre3NfcScanDriver.scanAndActivate.@onDiscovered:1`](#symbol-def20de1bd3a25d8)
- [`Libre3NfcScanDriver.scanAndActivate.@onTimeout:1`](#symbol-d41f136d869cdd00)
- [`Libre3NfcScanDriver.sendFirstCommand`](#symbol-bec0e16ac82f7974)
- [`Libre3NfcScanDriver.sendFirstCommand.@onDiscovered:1`](#symbol-f09eadfc01c33ba0)
- [`Libre3NfcScanDriver.sendFirstCommand.@onTimeout:1`](#symbol-35e6e7f952a53fe8)
- [`Libre3NfcScanDriver._libre3StateName`](#symbol-9e51f9a5aec9e5b0)
- [`Libre3NfcScanDriver._attemptPinExtraction`](#symbol-2d4aad897dd15bad)
- [`Libre3NfcScanDriver._parseActivationResponse`](#symbol-9d8afff3bc357f6a)
- [`Libre3NfcScanDriver._parseActivationResponse.@map:1`](#symbol-8cd85cab26687468)
- [`Libre3NfcScanDriver._fnv32Hash`](#symbol-31eeb7ffdc49a3c3)
- [`Libre3NfcScanDriver._crc16`](#symbol-d00a48574bb31ed7)
- [`Libre3NfcScanDriver._activationErrorDescription`](#symbol-0f69e8b67523f510)
- [`Libre3NfcScanDriver.deriveEncryptionKey`](#symbol-f6c0d065387b8f5e)

<a id="symbol-187f12c7ab888835"></a>
## `Libre3NfcScanDriver`

**ID:** `SYMBOL-187f12c7ab888835` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:44–1100`.

```dart
class Libre3NfcScanDriver {
```

**Účel:** Sdružuje Dart NFC orchestrace, adaptéry nativního kanálu, pomocné převody a poslední metadata scan.

**Vstupy a typy:** Konstrukce nemá argumenty. Seskupené členy: `Libre3SensorInfo?` `_lastScanResult` a statický `MethodChannel` `_libre3Channel`; žádný nastavený uživatel, server nebo injektovaný transport.

**Výstup:** Instance s vlastním metadata slotem, ale se sdíleným globálním NFC pluginem a statickým nativním kanálem.

**Postup a větve:** Kompozitní výklad třídy: 31 vnitřních členských identit; 17 již přijatých členů z první části a 14 zde nově vysvětlených členů. Deset DTO identit mimo driver tvoří výsledkové kontrakty. `_lastScanResult` je zpočátku `null` a mění jej přijatý `scanSensor` callback; `scanAndActivate` ani native activation jej samy neobnovují. `_libre3Channel` se používá v přijatých nativních adaptérech. Pole nemají vlastní callable ID.

**Vedlejší účinky:** Samotná konstrukce bez NFC. Volání metod může číst tag, vysílat aktivační příkazy, měnit globální session a předávat logy či buffery.

**Chyby a meze:** Bez vlastního dispose, cancel, mutexu, owner/server scope či automatického ověření správnosti zařízení. Historické research komentáře nejsou doklad vendor protokolu, přijatelnosti libovolného receiver identifikátoru ani klinické funkčnosti.

**Volající a návaznosti:** DebugPage vytváří objekty pro single-session aktivaci a již přijaté Kotlin/Gen2 akce. Route /debug je chráněna kDebugMode. Nativní kanál a jeho AES/JVM implementace jsou oddělený přijatý kontext.

**Čas a souběh:** Instance oddělují metadata slot, nikoli globální ReaderMode. Tento kompozit nepřipíná první část znovu a neznamená nový přezkum celého NFC/BLE zařízení.

**Konkrétní příklad — NOT_EXECUTED:** Vzniknou dvě instance; druhá zahájí vlastní session.

**Očekávaný výsledek podle zdroje:** První instance tím nezíská izolovaný transport ani automaticky čerstvý lastScanResult; nelze z konstruktoru odvodit zabránění souběhu.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-01722f203ea54638"></a>
## `Libre3NfcScanDriver.scanAndActivate`

**ID:** `SYMBOL-01722f203ea54638` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:75–288`.

```dart
Future<Libre3ActivationResult?> scanAndActivate({
  required int receiverId,
  int? nfcCommand,
  void Function(String status)? onStatus,
}) async
```

**Účel:** Provede Dart cestu dvou příkazů v jednom discovered callbacku a vrátí zpracovaný aktivační výsledek.

**Vstupy a typy:** Povinný `receiverId` typu `int`, volitelný `int?` `nfcCommand` a synchronní status callback. Rozsah `receiverId` ani povolené příkazy sám nevaliduje.

**Výstup:** Deklarovaný `Future<Libre3ActivationResult?>`; explicitní normální větve vracejí DTO, nikoli `null`. Výjimka callbacku před try může Future odmítnout.

**Postup a větve:** Nejprve dostupnost. Při `false` failure DTO. Potom úvodní status mimo try, `completer`, await startSession pro ISO 15693 s async callbackem. Teprve po dokončení setupu čeká `completer`.future.timeout(30 s). `onDiscovered` dělá obě transceive bez mezilehlého stop; `onTimeout` vrací failure DTO. Outer catch převádí zachycený setup/await problém na Session error.

**Vedlejší účinky:** Aktivní NFC session a dva potenciálně zapisující příkazy; stavové zprávy a debug log. Nepersistuje nastavení ani nemění `_lastScanResult`.

**Chyby a meze:** Úvodní `onStatus` může vyhodit výjimku mimo try. Žádný automatický A0/A8 retry v této metodě. Neplatný patchInfo/CRC prvního příkazu sám neblokuje druhý. Selhání po přenosu není rollback senzoru.

**Volající a návaznosti:** Skutečný `DebugPage._scanLibre3Eu` předá ručně parsovaný nebo uložený/vygenerovaný `accountId` jako `receiverId` a volitelný příkaz; callback mění UI jen při `mounted`. UI persistuje nenull PIN/MAC při success a může navázat BLE bez CRC gate.

**Čas a souběh:** Žádný busy/generation guard či per-command timeout. Doba setupu je mimo 30 s čekání; timeout čeká na stop bez dalšího limitu. Staré async callbacky nejsou Future.timeout zrušeny.

**Konkrétní příklad — NOT_EXECUTED:** Dostupnost je `false`.

**Očekávaný výsledek podle zdroje:** Vrátí `success=false` s NFC not available; session ani status po availability větvi se nezahájí.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-def20de1bd3a25d8"></a>
## `Libre3NfcScanDriver.scanAndActivate.@onDiscovered:1`

**ID:** `SYMBOL-def20de1bd3a25d8` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:96–265`.

```dart
onDiscovered: (NfcTag tag) async {
```

**Typový kontrakt odvozený z těla a registrace:**

```text
Future<void> Function(NfcTag tag); plugin registration expects void Function(NfcTag tag)
```

**Účel:** Zpracuje jeden objevený tag, připraví dvojici příkazů a dokončí `completer` vlastníka.

**Vstupy a typy:** `NfcTag`; closure zachycuje `receiverId`, `nfcCommand`, `onStatus` a `completer`.

**Výstup:** Async callback s lokálním logem; výsledný `Libre3ActivationResult` je předán completerem, nikoli návratem pluginu.

**Postup a větve:** `NfcVAndroid`.from: `null` znamená stop a failure. Jinak odešle [0x02,0xA1,0x7A]. Výchozí `cmdByte` je `nfcCommand` nebo A0. A5 formát při délce>=28 bere posledních 24 info bajtů před posledními 2 CRC, CRC porovná; při shodě použije info[14]. Jiný neprazdný response s nulovým bit 0 a délkou>17 bere raw[17] bez této CRC kontroly. Stav 1 volí A8, jinak A0, jen když explicitní příkaz chybí. Error response či CRC mismatch pouze zaznamená. Pak vezme now v celých sekundách minus 1, timestamp a `receiverId` rozloží do osmi LE bajtů, připojí lokální CRC a vytvoří 13bajtový příkaz. Po druhé transceive zavolá parser, stopSession a při nehotovém completeru vrátí jeho výsledek doplněný `receiverId`, `cmdByte` a logem. Catch se pokusí o stop a dokončí failure.

**Vedlejší účinky:** Dva aktivní přenosy v jedné session, status callbacky, logy. Int do parametrů se bere po dolních 32 bitech; příkaz se ukládá do jednoho bajtu. Výsledek nic neukládá do nastavení.

**Chyby a meze:** Při chybě success-path stop může původně úspěšný parser skončit failure. Catch stop je best effort bez limitu. Explicitní `nfcCommand` není omezen na A0/A8. Parser může `success=true` při `crcValid`:`false`; to se nepřeklasifikuje.

**Volající a návaznosti:** Registruje `scanAndActivate`. Používá `_crc16`, `_libre3StateName`, `_parseActivationResponse` a již přijatý DTO.

**Čas a souběh:** Pluginový void dispatcher nečeká na Future těla. `isCompleted` chrání jen opakované complete, nikoli odeslání příkazů z dalšího callbacku. Po timeoutu může již spuštěné tělo pokračovat.

**Konkrétní příklad — NOT_EXECUTED:** A1 vrátí platný A5 patchInfo se stav 1 a `nfcCommand` nebyl zadán.

**Očekávaný výsledek podle zdroje:** Druhý příkaz zvolí A8. Kdyby byl příkaz explicitně A0, zůstane A0. Případný výsledek druhého kroku určí parser, nikoli samotný stav 1.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-d41f136d869cdd00"></a>
## `Libre3NfcScanDriver.scanAndActivate.@onTimeout:1`

**ID:** `SYMBOL-d41f136d869cdd00` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:270–279`.

```dart
onTimeout: () async {
```

**Typový kontrakt odvozený z těla a registrace:**

```text
Future<Libre3ActivationResult> Function()
```

**Účel:** Dodá neúspěšný výsledek při vypršení čekání single-session cesty.

**Vstupy a typy:** Bez argumentů, globální `NfcManager`; closure patří Future.timeout.

**Výstup:** `Future<Libre3ActivationResult>` se `success=false` a Timed out (30s).

**Postup a větve:** Zaloguje timeout, await stopSession uvnitř try/catch, pak vrátí konstantní failure DTO.

**Vedlejší účinky:** Pokusí se ukončit sdílenou NFC session; nevrací zachycený průběžný log.

**Chyby a meze:** Výjimka stop se ignoruje. Samotný stop nemá další časový limit. Timeout není potvrzení, zda druhý příkaz do senzoru dorazil.

**Volající a návaznosti:** `scanAndActivate` při čekání na `completer`.future.

**Čas a souběh:** Nevolá complete na původním completeru, nemění generaci ani ruší běžící callback. Celý Future.timeout se vrátí až po doběhnutí jeho async handleru.

**Konkrétní příklad — NOT_EXECUTED:** Čekání vyprší a stopSession vyhodí chybu.

**Očekávaný výsledek podle zdroje:** Chyba stop je pohlcena a vrátí se failure DTO; pozdější discovered callback není tímto kódem zrušen.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-bec0e16ac82f7974"></a>
## `Libre3NfcScanDriver.sendFirstCommand`

**ID:** `SYMBOL-bec0e16ac82f7974` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:493–671`.

```dart
Future<Libre3FirstCmdResult> sendFirstCommand({
  void Function(String status)? onPhaseUpdate,
}) async
```

**Účel:** Samostatná starší první fáze pošle A1 a vrátí pomocné údaje pro volbu druhého příkazu.

**Vstupy a typy:** Volitelný synchronní `onPhaseUpdate`; žádný `receiverId`.

**Výstup:** `Future<Libre3FirstCmdResult>`; success označuje dokončení této fáze, ne validní kompletní aktivaci.

**Postup a větve:** Availability `false` vrací failure. Úvodní `onPhaseUpdate` je mimo try. ISO 15693 session s vlastním discovered callbackem a completerem; po setupu čeká až 30 s s vlastním timeout handlerem. Outer catch vrací Phase 1 session error.

**Vedlejší účinky:** Aktivní A1 přenos, session, debug a UI status. Samotná metoda druhý aktivační příkaz neposílá a neukládá PIN.

**Chyby a meze:** Provozní dosažitelnost externím voláním nebyla v aktuálním mobile/lib nalezena. Komentář o resetu senzoru není ověřený hardwarový fakt; caller tu nemá vlastní error callback z iOS session.

**Volající a návaznosti:** Vlastní discovered/timeout callbacky, `_crc16` a `_libre3StateName`; výstupní DTO již přijaté v první části.

**Čas a souběh:** Setup je mimo timeout; žádný busy lock ani generation cancel. Opakované zahájení ovládá globální pluginový stav.

**Konkrétní příklad — NOT_EXECUTED:** Transceive vrátí prázdný buffer a stopSession se podaří.

**Očekávaný výsledek podle zdroje:** Callback může vrátit `success=true`, response prázdný, suggestedCommand A0 a sensorState/patchInfo `null`; nejde o potvrzenou aktivaci.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-f09eadfc01c33ba0"></a>
## `Libre3NfcScanDriver.sendFirstCommand.@onDiscovered:1`

**ID:** `SYMBOL-f09eadfc01c33ba0` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:512–648`.

```dart
onDiscovered: (NfcTag tag) async {
```

**Typový kontrakt odvozený z těla a registrace:**

```text
Future<void> Function(NfcTag tag); plugin registration expects void Function(NfcTag tag)
```

**Účel:** Provádí A1 první fáze, volí doporučený příkaz a klasifikuje některé výjimky jako `tagLost`.

**Vstupy a typy:** Objevený `NfcTag` a zachycený `completer`.

**Výstup:** `Libre3FirstCmdResult` přes `completer`; plugin nečeká na návrat async těla.

**Postup a větve:** Získá NfcV a tagId, odešle [0x02,A1,0x7A]. Pro A5 response>=28 vybere posledních 24 info+2 CRC, jen při shodě uloží `patchInfo24` a stav na indexu 14. Jinak při neprazdném response s nulovým bit 0 a délkou>17 použije raw index 17 bez CRC, stav 1→A8 jinak A0. Error bit pouze zaloguje. Vnitřní transceive catch s textem TagLost, tag was lost nebo IOException nastaví `tagLost`=`true` a pokračuje; ostatní chyby stop+failure a return. Nakonec stop a `success=true` s dostupnými údaji. Outer catch pokusí stop a vrátí Phase 1 exception.

**Vedlejší účinky:** Transceive, stop globální session, diagnostika. Ponechá tagId a raw response jako buffery ve výsledku.

**Chyby a meze:** `success=true` nevyžaduje response, validní CRC, nulový flag ani patchInfo. Řetězcová klasifikace IOException není průkaz resetu senzoru. Stop či decode chyby mohou skončit outer failure.

**Volající a návaznosti:** Pouze `sendFirstCommand`; nalezený externí caller není.

**Čas a souběh:** `isCompleted` omezuje opakované dokončení, nikoli souběžnou práci nebo další přenos. Timeout nezastaví již běžící tělo.

**Konkrétní příklad — NOT_EXECUTED:** Transceive vyhodí výjimku s textem IOException; následný stop je úspěšný.

**Očekávaný výsledek podle zdroje:** Vrátí `success=true` a `tagLost`:`true`, response:`null`, suggestedCommand:A0; toto není důkaz proběhlé aktivace ani platného patchInfo.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-35e6e7f952a53fe8"></a>
## `Libre3NfcScanDriver.sendFirstCommand.@onTimeout:1`

**ID:** `SYMBOL-35e6e7f952a53fe8` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:653–662`.

```dart
onTimeout: () async {
```

**Typový kontrakt odvozený z těla a registrace:**

```text
Future<Libre3FirstCmdResult> Function()
```

**Účel:** Ukončí čekání první fáze neúspěšným DTO.

**Vstupy a typy:** Bez argumentů, sdílený `NfcManager`.

**Výstup:** `Future<Libre3FirstCmdResult>` se `success=false` a Phase 1 timed out.

**Postup a větve:** Zaloguje, best-effort await stopSession a vrátí konstantní failure.

**Vedlejší účinky:** Pokus o ukončení session; nemění žádné nastavení ani metadata slot.

**Chyby a meze:** Nezachovává průběžné response ani tagId. Zachycená stop výjimka se ignoruje.

**Volající a návaznosti:** Future.timeout uvnitř `sendFirstCommand`.

**Čas a souběh:** 30 s od začátku čekání po setupu, stop může běžet déle. Původní `completer` se neukončí ani callback nezneplatní.

**Konkrétní příklad — NOT_EXECUTED:** Po 30 s stále chybí dokončení completeru; stop proběhne.

**Očekávaný výsledek podle zdroje:** Vrátí první fáze timeout failure; případný opožděný callback tím není automaticky zrušen.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-9e51f9a5aec9e5b0"></a>
## `Libre3NfcScanDriver._libre3StateName`

**ID:** `SYMBOL-9e51f9a5aec9e5b0` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:674–687`.

```dart
static String _libre3StateName(int state)
```

**Účel:** Převede lokální číselný state kód na diagnostický název.

**Vstupy a typy:** `int` state bez validace `int`ervalu.

**Výstup:** `String` názvu nebo unknown s původním číslem.

**Postup a větve:** Mapa: 0 manufacturing, 1 storage, 2 insertionDetection, 3 insertionFailed, 4 paired, 5 expired, 6 terminated, 7 error, 8 errorTerminated. Nenalezený klíč vrátí unknown(state).

**Vedlejší účinky:** Žádné I/O ani změna senzoru.

**Chyby a meze:** Jde o zdrojovou popisnou mapu převzatou komentářem z jiného projektu; není ověřením aktuálního skutečného stavu zařízení.

**Volající a návaznosti:** Oba discovered callbacky při validním A5 patchInfo pro log. Volba A0/A8 porovnává číselný state samostatně.

**Čas a souběh:** Synchronní deterministický lookup bez hodin.

**Konkrétní příklad — NOT_EXECUTED:** state je synteticky 9.

**Očekávaný výsledek podle zdroje:** Vrátí unknown(9); fallback není výjimka ani automatické blokování aktivační větve.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-2d4aad897dd15bad"></a>
## `Libre3NfcScanDriver._attemptPinExtraction`

**ID:** `SYMBOL-2d4aad897dd15bad` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:812–889`.

```dart
Future<Libre3ActivationResult?> _attemptPinExtraction(
  NfcVAndroid nfcV,
  Uint8List tagId,
  int receiverId,
  int command,
) async
```

**Účel:** Pošle starší samostatný 13bajtový aktivační příkaz a obalí výsledek parseru logem.

**Vstupy a typy:** Android NfcV transport, `Uint8List` tagId, `receiverId` `int` a command `int`. tagId se v těle nepoužívá.

**Výstup:** Deklarovaný `Future<Libre3ActivationResult?>`; všechny explicitní větve vracejí DTO.

**Postup a větve:** Sestaví timestamp seconds minus 1 a dolních 32 bitů `receiverId` LE do osmi bajtů, lokální CRC, hlavičku 02/command/7A a celkem 13 bajtů. Odešle jedinou transceive. Parseru předá strategii 13B-withCRC. Jeho výsledek zabalí s logem, `receiverId` a command. Inner catch vrací failure s použitými parametry/logem; outer catch prosté failure.

**Vedlejší účinky:** Aktivní příkaz a debug log. Nezahajuje ani nezastavuje session; tu vlastní caller.

**Chyby a meze:** Žádná vlastní availability kontrola, timeout, retry nebo validace uint32/command. CRCfalse z parseru nemění success. Nepoužitý tagId nepřidává adresování příkazu.

**Volající a návaznosti:** Přijatý deprecated _processTag; při nezadaném příkazu může tento caller po neúspěchu A0 s nenull error zkusit A8. Retry patří callerovi, ne tomuto helperu.

**Čas a souběh:** Čeká transport bez lokálního limitu. Nemá generation/owner scope ani rollback.

**Konkrétní příklad — NOT_EXECUTED:** Parser vrátí `success=true` a `crcValid`:`false`.

**Očekávaný výsledek podle zdroje:** Obal vrátí stejné `success=true`/`crcValid`:`false`, doplní `receiverId`, command a log; neprovede opakování ani odmítnutí CRC sám.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-9d8afff3bc357f6a"></a>
## `Libre3NfcScanDriver._parseActivationResponse`

**ID:** `SYMBOL-9d8afff3bc357f6a` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:896–1017`.

```dart
Libre3ActivationResult _parseActivationResponse(
  Uint8List response,
  int receiverId,
  int command,
  String strategyName,
)
```

**Účel:** Rozebere bajtovou odpověď na diagnostický aktivační DTO.

**Vstupy a typy:** `Uint8List` response, pouze k popisu/echo `receiverId` a command `int`, `strategyName` `String` pro chyby/log.

**Výstup:** `Libre3ActivationResult`; success může být `true` i při `crcValid`:`false` a některých nenulových flags.

**Postup a větve:** Původní délka menší než 2 bajty je chyba. Odstraní libovolný počet úvodních A5; samé padding je chyba. Oddělí flag a data. Flag 1 vždy chyba s prvním data byte nebo 0 a popiskem. Bez A5 navíc odmítne libovolný lichý flag. Další flag nevyžaduje přesnou 0. Délka dat menší než 16 bajtů je chyba. Z prvních 6 bajtů vyrobí obrácenou uppercase MAC; další 4 jsou PIN, další 4 uint32 LE sekundy→UTC `DateTime`. Poslední 2 v prvních 16 porovná s `_crc16` prvních 14. Vrátí `success=true` bez ohledu na `crcValid`. Data navíc ignoruje. Úspěch echo `receiverId`/command; chyby je běžně nevyplňují.

**Vedlejší účinky:** Synchronní diagnostické logy, předání raw response reference a nových sublist bufferů. Žádné NFC I/O nebo persistence.

**Chyby a meze:** Není validátor autentizace, UID/účtu, rozumnosti času či adresy. Flag 0x02 bez paddingu nebo 0x03 po A5 může projít při dostatečné délce; flag 1 zůstává chybou. Funkce nemá vlastní catch pro výjimky závislostí/`DateTime`. CRC je samostatná informativní hodnota ve vráceném DTO.

**Volající a návaznosti:** `scanAndActivate` callback a `_attemptPinExtraction`. Debug caller success větev může přenést metadata do nastavení bez kontroly CRC.

**Čas a souběh:** Použije timestamp z odpovědi, nikoli now. Synchronní bez retry. Jde o zdrojové omezení parseru, nikoli prokázaný incident.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická odpověď má flag 0 a 16 datových bajtů; poslední 2 jsou úmyslně jiné než lokální CRC prvních 14.

**Očekávaný výsledek podle zdroje:** Pokud žádná jiná podmínka neodmítne vstup, vrátí `success=true` a `crcValid`:`false`. Caller musí číst oba údaje; žádná oprava programu se zde neprovádí.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-8cd85cab26687468"></a>
## `Libre3NfcScanDriver._parseActivationResponse.@map:1`

**ID:** `SYMBOL-8cd85cab26687468` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:981–981`.

```dart
(b) => b.toRadixString(16).padLeft(2, '0').toUpperCase()
```

**Typový kontrakt odvozený z těla a registrace:**

```text
String Function(int b)
```

**Účel:** Formátuje jeden bajt obrácené adresy do dvou uppercase hex znaků.

**Vstupy a typy:** Inferred `int` b z bdAddr.reversed (`Uint8List`).

**Výstup:** `String`; minimálně dva znaky pro byte rozsah.

**Postup a větve:** Převede soustavě 16, vlevo doplní znak 0 na délku 2, převede uppercase. Caller prochází šest bajtů v opačném pořadí a spojuje je dvojtečkami.

**Vedlejší účinky:** Bez I/O, pouze nový řetězec.

**Chyby a meze:** Formátování nedokazuje přítomnost či příslušnost BLE zařízení; callback neřeší kontrolní součet.

**Volající a návaznosti:** `_parseActivationResponse` při skládání adresy z prvních 6 payload bajtů.

**Čas a souběh:** Synchronní callback map, bez času a účtového scope.

**Konkrétní příklad — NOT_EXECUTED:** Jedním syntetickým bajtem je 0x0f.

**Očekávaný výsledek podle zdroje:** Vrátí 0F. Obrácení pořadí všech 6 bajtů a dvojtečky dělá caller, nikoli tento jediný callback.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-31eeb7ffdc49a3c3"></a>
## `Libre3NfcScanDriver._fnv32Hash`

**ID:** `SYMBOL-31eeb7ffdc49a3c3` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1023–1030`.

```dart
static int _fnv32Hash(String input)
```

**Účel:** Vypočte zdrojovou legacy 32bitovou hodnotu z textu receiver účtu.

**Vstupy a typy:** `String` input; pracuje s UTF-16 code units, ne s UTF-8 bytes.

**Výstup:** `int` maskovaný do 32 bitů.

**Postup a větve:** hash začíná 0. Pro každý codeUnit z input: hash=(hash*0x811C9DC5)&0xFFFFFFFF, pak XOR s input.codeUnitAt(i). Nakonec maska 32 bitů. Přestože komentář říká FNV-1 variant, přesný násobitel je 0x811C9DC5; neměníme jej na jinou obvyklou konstantu.

**Vedlejší účinky:** Žádné úložiště ani síť.

**Chyby a meze:** Nevyhodnocuje platnost účtu ani autentizaci, není doloženou vendor key derivací. Empty a `null` jsou odlišné: `null` není platný parametr `String`.

**Volající a návaznosti:** Přijatý _processTag pouze pokud chybí `accountId` a je zadán legacy libreViewAccountId; explicitní `int` má přednost.

**Čas a souběh:** Synchronní loop podle počtu UTF-16 units, žádné hodiny ani náhoda.

**Konkrétní příklad — NOT_EXECUTED:** Prázdný vstupní řetězec.

**Očekávaný výsledek podle zdroje:** Smyčka neproběhne a vrátí 0. Je to zdrojový výsledek, nikoli schválený receiver identifikátor.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-d00a48574bb31ed7"></a>
## `Libre3NfcScanDriver._crc16`

**ID:** `SYMBOL-d00a48574bb31ed7` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1035–1047`.

```dart
static int _crc16(Uint8List data)
```

**Účel:** Vypočte lokální 16bitový kontrolní součet používaný ve zdejších příkazech a odpovědích.

**Vstupy a typy:** `Uint8List` data, tedy bajty; žádný implicitní trim nebo doplňování.

**Výstup:** `int` v `int`ervalu0..65535 podle závěrečné masky.

**Postup a větve:** crc=0xFFFF. Každý byte se zpracuje po bitech i=0..7: xorBit=((crc>>15)&1)^((byte>>i)&1); crc=(crc<<1)&0xFFFF; při xorBit rovné 1 pak crc^=0x1021. Na konci maska 0xFFFF. Toto je doslovný bitový postup, nikoli záměna za jménem podobnou CRC knihovnu.

**Vedlejší účinky:** Bez I/O, mutuje jen lokální akumulátor.

**Chyby a meze:** Záznam algoritmu není ověření vendor kompatibility, referenčních vektorů ani přípustnosti aktivního příkazu; nevykonal se výpočet/test ani změna funkce.

**Volající a návaznosti:** Callback `scanAndActivate` při kontrole patchInfo i přípravě parametrů, callback `sendFirstCommand` pouze pro patchInfo, `_attemptPinExtraction` při přípravě parametrů a `_parseActivationResponse` při kontrole odpovědi.

**Čas a souběh:** Synchronní osm kroků na byte; nezahrnuje čas ani účet.

**Konkrétní příklad — NOT_EXECUTED:** Prázdný `Uint8List`.

**Očekávaný výsledek podle zdroje:** Vrátí počáteční 0xFFFF, protože žádný byte loop neproběhne; ručně odvozený NOT_EXECUTED příklad.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-0f69e8b67523f510"></a>
## `Libre3NfcScanDriver._activationErrorDescription`

**ID:** `SYMBOL-0f69e8b67523f510` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1051–1071`.

```dart
static String _activationErrorDescription(int code)
```

**Účel:** Přiřadí lokální textový popis číselnému chybovému kódu.

**Vstupy a typy:** `int` code bez kontroly domény.

**Výstup:** `String` popisku nebo fallback s soustavě 16 číslem.

**Postup a větve:** 0x01 Command not supported (ISO 15693 framing issue); 0x02 Command not recognized; 0x0F Unknown ISO 15693 error; 0xB0 a 0xB2 Sensor expired; 0xB1 Sensor activated by reader (use 0xA0 instead of 0xA8); 0xC1 Missing CRC in command; 0xC2 CRC error in command; ostatní Unknown error (0x...).

**Vedlejší účinky:** Bez transportu.

**Chyby a meze:** Text B1 obsahuje doporučení příkazu jako doslovný zdrojový popisek, není to nová rada dokumentace nebo automatická retry akce. Popisek není důkaz fyzické příčiny chyby.

**Volající a návaznosti:** `_parseActivationResponse` pouze v chybových flag větvích.

**Čas a souběh:** Synchronní switch bez uloženého stavu.

**Konkrétní příklad — NOT_EXECUTED:** Neznámý syntetický kód 0x99.

**Očekávaný výsledek podle zdroje:** Vrátí Unknown error (0x99); nevyhodí chybu a automaticky nemění příkaz.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

<a id="symbol-f6c0d065387b8f5e"></a>
## `Libre3NfcScanDriver.deriveEncryptionKey`

**ID:** `SYMBOL-f6c0d065387b8f5e` · **Zdroj:** `mobile/lib/core/drivers/libre3_nfc_scan_driver.dart:1077–1098`.

```dart
Uint8List? deriveEncryptionKey(Libre3SensorInfo info)
```

**Účel:** Vytvoří deprecated demonstrační HMAC výstup z metadata DTO.

**Vstupy a typy:** `Libre3SensorInfo`; sensorUid a patchInfo mohou být `null`.

**Výstup:** `Uint8List?`; `null` pokud chybí alespoň jeden buffer, jinak prvních 16 bajtů digestu.

**Postup a větve:** Null guard před jakýmkoli odvozením. Použije pevný zdrojový řetězec výslovně pojmenovaný jako nereálný master-key placeholder; UTF-8 jej převede na key bytes. Message je concatenation UID a patchInfo. Hmac(sha256,key) spočte digest, vrátí kopii prvních 16 bytes. Empty nenull buffery guardem projdou.

**Vedlejší účinky:** Pouze paměťový výpočet a redigovaný debug log; žádná persistence, transceive nebo BLE session.

**Chyby a meze:** Není skutečná vendor klíčová derivace, důkaz párování, měření nebo dostupnosti tajného klíče. Výjimky knihovny zde nemají vlastní catch. Funkce je zdrojově deprecated, ale stále volatelná.

**Volající a návaznosti:** V aktuálním mobile/lib nebylo nalezeno externí volání; současná přijatá BLE/NFC autentizace má oddělené cesty a tato karta je znovu neposuzuje.

**Čas a souběh:** Synchronní, deterministické pro stejné buffers; nečte čas, náhodu, účet ani server.

**Konkrétní příklad — NOT_EXECUTED:** DTO má sensorUid:`null` a patchInfo jako prázdný nenull buffer.

**Očekávaný výsledek podle zdroje:** Vrátí `null` ještě před sestavením HMAC. Dva prázdné nenull buffery by místo toho pokračovaly placeholder výpočtem; konkrétní key bytes se neuvádějí.

**Souvislosti:** [Technický tok](../../technika/libre3-nfc-orchestrace-a-odpovedi.md) · [DTO a nativní adaptéry](libre3-nfc-adaptery-a-metadata.md).

## Kompozitní mapa třídy

Tato mapa spojuje zbývající vlastní členy s datovaným přijatým kontextem první části. Jednotlivé odkazy nejsou tvrzením o novém přezkumu všech dříve přijatých těles. Lokální pole `_lastScanResult` a statický `_libre3Channel` jsou popsány pod třídou, nemají umělé callable identity.

| Vnitřní člen | Odkaz na vlastníka |
|---|---|
| `Libre3NfcScanDriver.new` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-880d6bb8beef6748) |
| `Libre3NfcScanDriver.lastScanResult` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-b392229cb4302f52) |
| `Libre3NfcScanDriver.isNfcAvailable` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-111e3ab28eda4eea) |
| `Libre3NfcScanDriver.scanAndActivate` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-01722f203ea54638) |
| `Libre3NfcScanDriver.scanAndActivate.@onDiscovered:1` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-def20de1bd3a25d8) |
| `Libre3NfcScanDriver.scanAndActivate.@onTimeout:1` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-d41f136d869cdd00) |
| `Libre3NfcScanDriver.runKotlinActivation` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-c427902d11f8db6c) |
| `Libre3NfcScanDriver.runKotlinActivation.@map:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-2a072c4b3485a29b) |
| `Libre3NfcScanDriver._hexToBytes` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-c774da810c9c70c7) |
| `Libre3NfcScanDriver._hexToBytes.@map:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-3f4e812ebba05469) |
| `Libre3NfcScanDriver.runKotlinDiagnostic` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-22c349b4501e74c4) |
| `Libre3NfcScanDriver.runKotlinDiagnostic.@map:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-a5461603c07e0eba) |
| `Libre3NfcScanDriver.gen2ReadAttribute` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-59b3414095a54f60) |
| `Libre3NfcScanDriver.gen2ReadAttribute.@map:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-6c66527ab458b672) |
| `Libre3NfcScanDriver.gen2ReadChallenge` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-a79c4b46fe033f00) |
| `Libre3NfcScanDriver.gen2ReadChallenge.@map:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-5fdc06c34bbb3f08) |
| `Libre3NfcScanDriver.scanSensor` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-8acaa21207e3328f) |
| `Libre3NfcScanDriver.scanSensor.@onDiscovered:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-9609935f3178e702) |
| `Libre3NfcScanDriver.scanSensor.@onTimeout:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-84e658e26d161a5d) |
| `Libre3NfcScanDriver.sendFirstCommand` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-bec0e16ac82f7974) |
| `Libre3NfcScanDriver.sendFirstCommand.@onDiscovered:1` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-f09eadfc01c33ba0) |
| `Libre3NfcScanDriver.sendFirstCommand.@onTimeout:1` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-35e6e7f952a53fe8) |
| `Libre3NfcScanDriver._libre3StateName` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-9e51f9a5aec9e5b0) |
| `Libre3NfcScanDriver._processTag` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-6287da0bb8b8138c) |
| `Libre3NfcScanDriver._attemptPinExtraction` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-2d4aad897dd15bad) |
| `Libre3NfcScanDriver._parseActivationResponse` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-9d8afff3bc357f6a) |
| `Libre3NfcScanDriver._parseActivationResponse.@map:1` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-8cd85cab26687468) |
| `Libre3NfcScanDriver._fnv32Hash` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-31eeb7ffdc49a3c3) |
| `Libre3NfcScanDriver._crc16` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-d00a48574bb31ed7) |
| `Libre3NfcScanDriver._activationErrorDescription` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-0f69e8b67523f510) |
| `Libre3NfcScanDriver.deriveEncryptionKey` | [Karta](libre3-nfc-orchestrace-a-odpovedi.md#symbol-f6c0d065387b8f5e) |

### Externí výsledkové modely

| DTO jednotka | Přijatý kontrakt |
|---|---|
| `Libre3SensorInfo` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-f18e200baa15a4d3) |
| `Libre3SensorInfo.new` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-55b4029487eca6d4) |
| `Libre3SensorInfo.uidHex` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-be876047988d7a3d) |
| `Libre3SensorInfo.uidHex.@map:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-948c89fab09fefb7) |
| `Libre3ActivationResult` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-2a389a75cc430251) |
| `Libre3ActivationResult.new` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-15f7a35e4ddaaffc) |
| `Libre3ActivationResult.blePinHex` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-298a5fb620b6b728) |
| `Libre3ActivationResult.blePinHex.@map:1` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-4d4c4e5d0b5a4ace) |
| `Libre3FirstCmdResult` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-0c438220f2464605) |
| `Libre3FirstCmdResult.new` | [Karta](libre3-nfc-adaptery-a-metadata.md#symbol-18496452613ab74f) |

## Ověření a meze

Signatury, datové větve, volající a časové podmínky byly přečteny ručně. Historická AST pole se neregenerovala. Příklady ani krytí protokolu nejsou vykonané testy; neproběhlo NFC/BLE, zařízení, původní aplikace nebo kryptografická či klinická validace.
