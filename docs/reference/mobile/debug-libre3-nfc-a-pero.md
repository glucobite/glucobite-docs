# Debug: Libre 3, NFC diagnostika a čtení pera

[Jak akce navazují a co mění](../../technika/debug-libre3-nfc-a-pero.md) · [Reference](../README.md) · [Debug počty, sync a export](debug-pocty-sync-export.md) · [NFC orchestrace](libre3-nfc-orchestrace-a-odpovedi.md)

Sedm metod a 29 vnořených callbacků propojuje diagnostickou obrazovku s již popsanými NFC/BLE a pen drivery. Zde je důležité zejména pořadí předání, zápisy nastavení, sdílený UI stav a fyzické mazání po potvrzení. Composite State/build a 27 dříve přijatých jednotek souboru zůstávají kontextem.

Výklad odpovídá zdroji přečtenému 5. listopadu 2026. Všechny příklady jsou **NOT_EXECUTED**. Aplikace, NFC/BLE, čtení pera, zápisy nastavení a DB operace nebyly spuštěny. V příkladech nejsou skutečné série, UID, MAC, PIN, receiver ID, logy nebo dávky. Pevné protokolové labely jsou označení příkazů, nikoli zachycená data nebo nový důkaz podpory zařízení.

## Stav používaný těmito akcemi

| Pole | Typ | Počáteční stav a účel |
| --- | --- | --- |
| `_nfcScanResult` | `String` | prázdný společný výsledkový text |
| `_lastScannedPenId` | `String?` | null; později nullable identita úspěšně zobrazeného pera |
| `_accountIdController` | `TextEditingController` | bezargumentová final instance; override receiveru |
| `_bleDriver` | `Libre3BleDriver?` | null; sdílená aktuální reference |
| `_isBleRunning` | `bool` | false; UI příznak, ne ověření spojení |
| `_bleStatus` | `String` | text Idle, později phase |
| `_bleScanResult` | `String` | prázdný text logu |
| `_bleNotifCount` | `int` | 0; počet z driver statusu |

Jde o osm dotčených polí existujícího State, nikoli nový úplný význam této velké třídy. Žádná skutečná hodnota controlleru nebo poslední identity nebyla čtena.

## Přehled jednotek

- [`_DebugPageState._scanLibre3Eu`](#symbol-d5316badd504248b)
- [`_DebugPageState._scanLibre3Eu.@setState:1`](#symbol-bd2262e7f64d7fc3)
- [`_DebugPageState._scanLibre3Eu.@setState:2`](#symbol-9e42e8af4ad6c0bd)
- [`_DebugPageState._scanLibre3Eu.@onStatus:1`](#symbol-cb677af76e392637)
- [`_DebugPageState._scanLibre3Eu.@onStatus:1.@setState:1`](#symbol-f2335780e780de62)
- [`_DebugPageState._scanLibre3Eu.@setState:3`](#symbol-3aefeb5c5c01103c)
- [`_DebugPageState._scanLibre3Eu.@setState:4`](#symbol-f2f5184e50923330)
- [`_DebugPageState._scanLibre3Eu.@setState:5`](#symbol-c1ab4476d02884d5)
- [`_DebugPageState._scanLibre3Eu.@setState:6`](#symbol-c66156a5920e1b9d)
- [`_DebugPageState._scanLibre3Eu.@onStatusChange:1`](#symbol-f293c24c864c3eca)
- [`_DebugPageState._scanLibre3Eu.@onStatusChange:1.@setState:1`](#symbol-6e5f456a17227229)
- [`_DebugPageState._scanLibre3Eu.@setState:7`](#symbol-73b49f130588dd13)
- [`_DebugPageState._runNfcDiagnostic`](#symbol-4b3be1410e0d029b)
- [`_DebugPageState._runNfcDiagnostic.@setState:1`](#symbol-310af0bfb34403db)
- [`_DebugPageState._runNfcDiagnostic.@setState:2`](#symbol-38aacd956858f3e5)
- [`_DebugPageState._gen2ReadAttribute`](#symbol-47a625eee1972e9b)
- [`_DebugPageState._gen2ReadAttribute.@setState:1`](#symbol-45cd648020b19716)
- [`_DebugPageState._gen2ReadAttribute.@setState:2`](#symbol-a822860ee28c4db5)
- [`_DebugPageState._gen2ReadChallenge`](#symbol-5e51694a7f260af2)
- [`_DebugPageState._gen2ReadChallenge.@setState:1`](#symbol-7c31c35032f1705a)
- [`_DebugPageState._gen2ReadChallenge.@setState:2`](#symbol-050557be48504047)
- [`_DebugPageState._scanLibre3Kotlin`](#symbol-1f0919c5a6b84e4b)
- [`_DebugPageState._scanLibre3Kotlin.@setState:1`](#symbol-7c8fa3878a5d5bb2)
- [`_DebugPageState._scanLibre3Kotlin.@setState:2`](#symbol-4f444fab4111027a)
- [`_DebugPageState._scanLibre3Kotlin.@setState:3`](#symbol-87e853a7bba7503b)
- [`_DebugPageState._scanNovoPen`](#symbol-79449014a94ad355)
- [`_DebugPageState._scanNovoPen.@setState:1`](#symbol-9919a80d2b2366a7)
- [`_DebugPageState._scanNovoPen.@sort:1`](#symbol-28575b6c512b5d9f)
- [`_DebugPageState._scanNovoPen.@setState:2`](#symbol-554e7618ed4c1271)
- [`_DebugPageState._scanNovoPen.@setState:3`](#symbol-364d974025cc68fa)
- [`_DebugPageState._scanNovoPen.@setState:4`](#symbol-e151d5d920fc5622)
- [`_DebugPageState._deletePenDoses`](#symbol-39132a38a404f204)
- [`_DebugPageState._deletePenDoses.@builder:1`](#symbol-32e29664d01aa133)
- [`_DebugPageState._deletePenDoses.@builder:1.@onPressed:1`](#symbol-1236485af1bede1b)
- [`_DebugPageState._deletePenDoses.@builder:1.@onPressed:2`](#symbol-5f02fe6644eb2847)
- [`_DebugPageState._deletePenDoses.@setState:1`](#symbol-fda279f6a40c2763)

<a id="symbol-d5316badd504248b"></a>

## `_DebugPageState._scanLibre3Eu`

Zprostředkuje Dart NFC aktivaci a podmíněně naváže experimentální BLE.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 622–736. Signatura metody:

```dart
Future<void> _scanLibre3Eu({int? nfcCommand})
```

**Vstupy a typy:** Volitelný pojmenovaný `int? nfcCommand`; text z `_accountIdController` a `UserSettingsService` z DI.

**Postup a větve:** Trim override. Neprázdný text se zkusí převést na int; úspěch se uloží, neúspěch jen zobrazí chybu a vrátí se. Prázdný text použije getOrCreate. Nový NFC driver dostane receiver a command, status callback a po await následuje mounted kontrola. Výsledek se sestaví do bufferu; při success se ukládají nenull PIN/MAC. Pak lze zahájit BLE při success+address+mounted, bez vlastní podmínky nenull PIN či CRC.

**Výstup:** `Future<void>`; výsledky se promítají do sdílených UI polí a případně nastavení, nevrací se jako doménová data.

**Vedlejší účinky:** Může zapisovat receiver/PIN/adresu do nastavení a delegovat aktivní NFC/BLE operace. UI obsahuje raw strategy log, receiver, adresu a PIN z výsledku; nejde o redigovaný export.

**Chyby a meze:** GetIt, parse-helper storage, NFC a BLE volání nemají vlastní catch. Část nastavení může být uložená před pozdější chybou; UI neprovádí rollback senzoru. Žádná vlastní validace kladnosti/range parsed int. Úvodní setState po settings await nemá mounted guard.

**Čas, stav a souběh:** Bez busy nebo generation guardu. Mounted chrání vybrané UI aktualizace, neukončuje NFC a nevrací storage účinky. `_bleDriver` se může přepsat a starší callback čte jeho aktuální pole. Při úspěšném dokončení se running automaticky nevynuluje touto finální callback.

**Volající a návaznosti:** Tři tlačítka Auto/0xA0/0xA8 v omezeném build kontextu. Driverové algoritmy a jejich podporované varianty jsou již přijatý kontext; název tlačítka není nový hardware proof.

**Konkrétní příklad — NOT_EXECUTED (DBG36-01):** Symbolický nečíselný override končí chybovým textem bez NFC; success s adresou a bez PIN stále může vstoupit do autoBLE větve.

<a id="symbol-bd2262e7f64d7fc3"></a>

## `_DebugPageState._scanLibre3Eu.@setState:1`

Zobrazí chybný číselný override.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 636–636. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Zdrojové tělo zapisuje chybové hlášení včetně dynamického override; samotná callback neprovádí parsování ani NFC.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-02):** Při neparsovatelném symbolickém vstupu se změní _nfcScanResult a rodič se vrátí.

<a id="symbol-9e42e8af4ad6c0bd"></a>

## `_DebugPageState._scanLibre3Eu.@setState:2`

Nastaví úvodní NFC instrukci a receiver kontext.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 647–652. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Proběhne po asynchronní práci s nastavením, bez samostatného mounted guardu v této počáteční větvi.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-03):** Po vyřešení receiver R se nastaví prompt; nejde o potvrzený scan.

<a id="symbol-cb677af76e392637"></a>

## `_DebugPageState._scanLibre3Eu.@onStatus:1`

Přebírá textový stav NFC helperu.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 657–659. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function(String status)
```

**Vstupy a typy:** Povinný callbackový `String status`; typed target `void Function(String status)`.

**Postup a větve:** `void Function(String status)`; při !mounted nezavolá setState. Bez operation generation, status starší souběžné akce může při mounted přepsat novější text.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Při mounted vyvolá vnitřní setState pro _nfcScanResult; jinak nic.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-04):** Hypotetický status S při mounted vede k textu S; při unmounted se ignoruje.

<a id="symbol-f2335780e780de62"></a>

## `_DebugPageState._scanLibre3Eu.@onStatus:1.@setState:1`

Uloží přijatý status do sdíleného textu.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 658–658. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** `void Function()`; guard mounted má vnější status callback. Žádná persist/network akce uvnitř.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-05):** Vnější callback předá symbolický S: pole získá S.

<a id="symbol-3aefeb5c5c01103c"></a>

## `_DebugPageState._scanLibre3Eu.@setState:3`

Zobrazí null výsledek aktivace.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 664–664. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Volá se po mounted guardu; rodič pak skončí bez BLE větve.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-06):** Nullable výsledek null vede k neúspěšnému textu, nikoli pokusu autoBLE.

<a id="symbol-f2f5184e50923330"></a>

## `_DebugPageState._scanLibre3Eu.@setState:4`

Zveřejní sestavený NFC výsledek.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 695–695. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Guard mounted je znovu po případných storage await. Buf může obsahovat raw strategy log, dynamický PIN/adresu/receiver; žádná redakce.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-07):** Mounted po výsledku => výsledný buffer; unmounted => tato aktualizace se vynechá, dřívější storage efekty tím nemizí.

<a id="symbol-c1ab4476d02884d5"></a>

## `_DebugPageState._scanLibre3Eu.@setState:5`

Doplní informaci o zahajovaném BLE připojení.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 703–703. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Je uvnitř success+address+mounted větve před vytvořením BLE driveru. Text není potvrzení připojení.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-08):** Po vstupu do větve se ukáže connecting text, i když další BLE metoda později selže.

<a id="symbol-c66156a5920e1b9d"></a>

## `_DebugPageState._scanLibre3Eu.@setState:6`

Inicializuje sdílené BLE UI flagy.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 709–713. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Vynuluje počet a označí zahajování. Neověřuje adaptér, sensor ani příjem glukózy.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-09):** Před prvním statusem se počet nastaví na0 a running na true.

<a id="symbol-f293c24c864c3eca"></a>

## `_DebugPageState._scanLibre3Eu.@onStatusChange:1`

Přebírá typované multi-receiver BLE stavy.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 717–727. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function(Libre3MultiReceiverStatus status)
```

**Vstupy a typy:** Povinný `Libre3MultiReceiverStatus status`; typed target `void Function(Libre3MultiReceiverStatus status)`. Využité hodnoty: `String phase`, `int notificationCount` a `String? error`.

**Postup a větve:** `void Function(Libre3MultiReceiverStatus status)`; mounted guard a vnitřní setState. Čte log přes aktuální _bleDriver!, nikoli zachycenou lokální instanci.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Při mounted vyvolá vnitřní setState. Log se čte z aktuálního mutable _bleDriver, ne z neměnné lokální reference.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-10):** Status s error nastaví runningfalse; normální status bezerror jej sám nevypíná.

<a id="symbol-6e5f456a17227229"></a>

## `_DebugPageState._scanLibre3Eu.@onStatusChange:1.@setState:1`

Přepíše fázi, počet notifikací a BLE log.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 719–726. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Přebírá phase/notificationCount, log aktuálního driveru; jen nenull error nastaví _isBleRunning=false. Bez validace obsahu/statusu.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-11):** Následný status bezerror aktualizuje pole, ale neprokazuje naměřenou glukózu nebo ukončení běhu.

<a id="symbol-73b49f130588dd13"></a>

## `_DebugPageState._scanLibre3Eu.@setState:7`

Po návratu BLE metody načte její aktuální log.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 731–733. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Eu`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Mounted guard má rodič; nevypne _isBleRunning a čte mutable pole driveru.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Eu`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-12):** Dokončení bez error callbacku samo touto callback runningfalse neudělá.

<a id="symbol-4b3be1410e0d029b"></a>

## `_DebugPageState._runNfcDiagnostic`

Spustí diagnostický NFC wrapper a zobrazí jeho log.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 739–751. Signatura metody:

```dart
Future<void> _runNfcDiagnostic()
```

**Vstupy a typy:** Bez parametrů; nový `Libre3NfcScanDriver`.

**Postup a větve:** Nastaví prompt, zavolá runKotlinDiagnostic a awaituje seznam. Po mounted kontrole jej spojí newline do textu.

**Výstup:** `Future<void>` s textovým logem v `_nfcScanResult` při mounted.

**Vedlejší účinky:** Deleguje aktivní NFC diagnostiku; vlastní UI nepersistuje log ani neodesílá síť. Raw text se nerediguje.

**Chyby a meze:** Nemá catch nebo retry. Vykreslený log nemusí znamenat úspěch senzoru; wrapper může vracet i chybové řádky.

**Čas, stav a souběh:** Není busy/generation kontrola. Unmount po await přeskočí jen výsledný setState, nezruší platformní operaci.

**Volající a návaznosti:** Tlačítko Diag; runKotlinDiagnostic je samostatně přijatý wrapper bez nové algorithm QA.

**Konkrétní příklad — NOT_EXECUTED (DBG36-13):** Unmount během helperu přeskočí konečný setState; již zahájenou platformní operaci tím nezruší.

<a id="symbol-310af0bfb34403db"></a>

## `_DebugPageState._runNfcDiagnostic.@setState:1`

Vloží diagnostickou úvodní instrukci.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 740–744. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_runNfcDiagnostic`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** `void Function()`; před NFC await, bez vlastního ověření výsledku.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_runNfcDiagnostic`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-14):** Okamžitý text je jen prompt, nikoli úspěšný výsledek.

<a id="symbol-38aacd956858f3e5"></a>

## `_DebugPageState._runNfcDiagnostic.@setState:2`

Zobrazí diagnostický seznam jako text.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 750–750. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_runNfcDiagnostic`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Po mounted guardu, bez redakce či persistence tímto callbackem.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_runNfcDiagnostic`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-15):** Dvě symbolické log položky se spojí newline; nejsou to naše skutečné logy.

<a id="symbol-47a625eee1972e9b"></a>

## `_DebugPageState._gen2ReadAttribute`

Deleguje Gen2 attribute diagnostiku.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 754–766. Signatura metody:

```dart
Future<void> _gen2ReadAttribute()
```

**Vstupy a typy:** Bez parametrů; nový NFC driver.

**Postup a větve:** Zobrazí instrukci attribute, awaituje driver.gen2ReadAttribute, při mounted spojí log newline a zobrazí jej.

**Výstup:** `Future<void>`; log ve sdíleném textovém poli.

**Vedlejší účinky:** Může zahájit nativní NFC příkaz přes již popsanou závislost. Vlastní metoda nesestavuje nový protokol.

**Chyby a meze:** Bez vlastní catch/retry větve. Label commandu je instrukce, nikoli doklad proběhlého přenosu nebo kompatibility.

**Čas, stav a souběh:** Bez společného mutexu s ostatními diagnostikami; pozdní výsledek při mounted může přepsat novější obsah.

**Volající a návaznosti:** Tlačítko 0x22 a již přijatý driver wrapper.

**Konkrétní příklad — NOT_EXECUTED (DBG36-16):** Helper error bez vlastního catch může propagovat; nevznikne automatický retry.

<a id="symbol-45cd648020b19716"></a>

## `_DebugPageState._gen2ReadAttribute.@setState:1`

Zobrazí prompt pro attribute akci.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 755–759. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_gen2ReadAttribute`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** `void Function()`; protokolový label není zachycený vzorek nebo důkaz přenosu.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_gen2ReadAttribute`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-17):** Prompt nezaručuje, že už proběhl NFC přenos.

<a id="symbol-a822860ee28c4db5"></a>

## `_DebugPageState._gen2ReadAttribute.@setState:2`

Zobrazí attribute log.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 765–765. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_gen2ReadAttribute`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Mounted guard v rodiči, bez redakce.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_gen2ReadAttribute`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-18):** Při mounted se pole nahradí spojeným symbolickým logem.

<a id="symbol-5e51694a7f260af2"></a>

## `_DebugPageState._gen2ReadChallenge`

Deleguje Gen2 challenge diagnostiku.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 769–781. Signatura metody:

```dart
Future<void> _gen2ReadChallenge()
```

**Vstupy a typy:** Bez parametrů; nový NFC driver.

**Postup a větve:** Prompt challenge, await driver.gen2ReadChallenge a mounted guard, potom log.join newline.

**Výstup:** `Future<void>`; textový seznam výsledků ve sdíleném poli.

**Vedlejší účinky:** Delegovaná aktivní NFC operace, nikoli jen lokální výpis. Žádný nový kryptografický algoritmus v tomto těle.

**Chyby a meze:** Nemá vlastní catch/retry ani validaci logu jako protokolového úspěchu.

**Čas, stav a souběh:** Stejná sdílená textová plocha bez operation generation, mounted jen hlídá výsledné setState.

**Volající a návaznosti:** Tlačítko 0x20; dříve popsaná závislost zůstává mimo úplnou revizi.

**Konkrétní příklad — NOT_EXECUTED (DBG36-19):** Při unmounted po návratu se finální zobrazení vynechá.

<a id="symbol-7c31c35032f1705a"></a>

## `_DebugPageState._gen2ReadChallenge.@setState:1`

Zobrazí prompt pro challenge akci.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 770–774. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_gen2ReadChallenge`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** `void Function()`; bez vlastního pluginového nebo kryptografického volání.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_gen2ReadChallenge`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-20):** Pole obsahuje instrukci, nikoli potvrzenou odpověď senzoru.

<a id="symbol-050557be48504047"></a>

## `_DebugPageState._gen2ReadChallenge.@setState:2`

Zobrazí challenge log.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 780–780. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_gen2ReadChallenge`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Po rodičovském mounted guardu; nezkracuje/rediguje text.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_gen2ReadChallenge`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-21):** Dodaný seznam se promítne do textu ve stávajícím pořadí.

<a id="symbol-1f0919c5a6b84e4b"></a>

## `_DebugPageState._scanLibre3Kotlin`

Zprostředkuje Kotlin aktivaci s vyřešeným receiverem.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 784–845. Signatura metody:

```dart
Future<void> _scanLibre3Kotlin()
```

**Vstupy a typy:** Bez parametrů; receiver override z controlleru a settings z DI.

**Postup a větve:** Trim override, int.tryParse a případné uložení ruční hodnoty, nebo getOrCreate. Nastaví prompt a awaituje runKotlinActivation(receiverId). Po mounted sestaví strategy log; success doplní MAC/PIN a uloží jejich nenull varianty, failure doplní error. Nakonec při mounted zobrazí buffer. Odtud autoBLE nespouští.

**Výstup:** `Future<void>`; raw výsledkový text a případné storage efekty.

**Vedlejší účinky:** Nastavení receiveru a případně PIN/adresy; aktivní platformní NFC přes driver. Zobrazuje dynamické identifikátory/log beze společného masker helperu.

**Chyby a meze:** Bez catch, vlastní CRC/range-validace nebo rollback. Úvodní prompt po storage await nemá místní mounted guard. Pozdější settings chyba může zabránit závěrečnému zobrazení i po proběhlé aktivaci.

**Čas, stav a souběh:** Bez busy/generation. Po návratu z driveru se kontroluje mounted, ale další storage await nejsou cancel bariéra. Finální mounted kontrola chrání jen UI.

**Volající a návaznosti:** Tlačítko Kotlin; runKotlinActivation vrací již popsaný ne-null DTO, jeho převod/algoritmus není nově přejímán.

**Konkrétní příklad — NOT_EXECUTED (DBG36-22):** Success bez nenull PIN/adresy nevyvolá odpovídající storage setter; výsledek není kontrolou CRC tohoto UI.

<a id="symbol-7c8fa3878a5d5bb2"></a>

## `_DebugPageState._scanLibre3Kotlin.@setState:1`

Zobrazí chybu parse receiver override.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 797–797. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Kotlin`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Před návratem rodiče, bez NFC při neplatném parsování.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Kotlin`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-23):** Symbolický nečíselný override se jen ohlásí, nepředá se driveru.

<a id="symbol-4f444fab4111027a"></a>

## `_DebugPageState._scanLibre3Kotlin.@setState:2`

Zobrazí Kotlin aktivaci a receiver kontext.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 805–809. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Kotlin`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Po storage await bez samostatného mounted guardu na tomto místě; dynamické ID se zde nedokládá skutečnou hodnotou.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Kotlin`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-24):** Zobrazený receiver R označuje předaný argument, nikoli výsledek aktivace.

<a id="symbol-87e853a7bba7503b"></a>

## `_DebugPageState._scanLibre3Kotlin.@setState:3`

Zobrazí kompletní Kotlin výsledek.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 843–843. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanLibre3Kotlin`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Mounted guard po dalších storage await, bez redakce surového logu.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanLibre3Kotlin`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-25):** Po error větvi zobrazí text chyby; nevrací již provedené NFC účinky zpět.

<a id="symbol-79449014a94ad355"></a>

## `_DebugPageState._scanNovoPen`

Zobrazí diagnostický výsledek čtení pera bez přímého importu dávek v tomto UI.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 847–926. Signatura metody:

```dart
Future<void> _scanNovoPen()
```

**Vstupy a typy:** Bez parametrů; lokalizace z `BuildContext` před await; nový `NovoPen6NfcDriver()` bez explicitně dodaných settings.

**Postup a větve:** Prompt, await readDoses a mounted. Při scan!=null a error==null zobrazí tag/pen metadata, počet a status. Kopii scan.doses seřadí sestupně, vezme nejvýše deset a formátuje místní čas na sekundy a amount na jednu desetinu. Přidá raw packet/log a display-only text; uloží nullable penId. Error a fallback mají vlastní textové větve.

**Výstup:** `Future<void>`; textová diagnostika a případně `_lastScannedPenId`.

**Vedlejší účinky:** Deleguje čtení pera a může nepřímo způsobit diagnostické logování driveru. V tomto UI není DAO insert/import dávek. Text o neukládání proto platí pro import dávek, nikoli pro všechny delegované efekty.

**Chyby a meze:** Bez catch, bez vlastní kontroly serialMatchedConfig jako podmínky zobrazení. Metadata/raw packet/log mohou být citlivý diagnostický obsah; zde se nepřebírají skutečné hodnoty. Error/fallback nezruší předchozí lastpenID.

**Čas, stav a souběh:** Mounted kontrola po readDoses, lokalizace zachycená před await. Sdílené výsledkové pole bez generation; současná akce může přepsat text. Nový scan předchozí lastpenID na začátku neresetuje.

**Volající a návaznosti:** Tlačítko NovoPen; readDoses a DTO jsou přijatý kontext. Zde se nereviduje nativní protokol, klasifikace inzulinu nebo běžný importní helper.

**Konkrétní příklad — NOT_EXECUTED (DBG36-26):** Předchozí lastpenID není na novém startu/error větvi resetován; po chybě může zůstat předchozí identita pro cleanup.

<a id="symbol-9919a80d2b2366a7"></a>

## `_DebugPageState._scanNovoPen.@setState:1`

Nastaví instrukci čtení pera.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 851–854. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanNovoPen`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Neresetuje _lastScannedPenId.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanNovoPen`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-27):** Opakované spuštění přepíše text, ale nevymaže dřívější lastpenID.

<a id="symbol-28575b6c512b5d9f"></a>

## `_DebugPageState._scanNovoPen.@sort:1`

Řadí kopii dose seznamu od nejnovějšího timestampu.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 874–874. Typované rozhraní callbacku odvozené z calleru:

```dart
int Function(InsulinDose a, InsulinDose b)
```

**Vstupy a typy:** Dva `InsulinDose` z kopie seznamu; typed target `int Function(InsulinDose a, InsulinDose b)`.

**Postup a větve:** `int Function(InsulinDose a, InsulinDose b)`; nepřerovnává originální scan.doses; neprovádí klinický výpočet.

**Výstup:** `int` z b.timestamp.compareTo(a.timestamp); rovnost dává0.

**Vedlejší účinky:** Comparator nic neukládá a originální scan.doses nemění; sort v rodiči přerovnává novou kopii.

**Chyby a meze:** Nepožaduje nebo neověřuje klinickou správnost časů/dávek; shodné časy samy nezajišťují stabilní pořadí sortu.

**Čas, stav a souběh:** Synchronní porovnání DateTime, bez aktuálního času, zdroje nebo uživatele.

**Volající a návaznosti:** Pouze příslušné místo `_scanNovoPen`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-28):** Novější timestamp se posune před starší; při shodě samotný comparator vrací0.

<a id="symbol-554e7618ed4c1271"></a>

## `_DebugPageState._scanNovoPen.@setState:2`

Uloží úspěšně zobrazený souhrn a nullable penID.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 906–909. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanNovoPen`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Ve větvi scan!=null/errornull; serialMatchedConfig není podmínka tohoto zobrazení.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanNovoPen`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-29):** Nenull penID umožní pozdější cleanup button; null jej znepřístupní.

<a id="symbol-364d974025cc68fa"></a>

## `_DebugPageState._scanNovoPen.@setState:3`

Zobrazí error výsledku pera.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 919–919. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanNovoPen`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Nemění lastpenID; pouze chybu a dostupný komunikční log.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanNovoPen`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-30):** Chyba po dřívějším úspěchu zachová dřívější identitu pro tlačítko cleanup.

<a id="symbol-e151d5d920fc5622"></a>

## `_DebugPageState._scanNovoPen.@setState:4`

Zobrazí fallback s počtem vrácených dávek bez detailního scan výsledku.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 921–924. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_scanNovoPen`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** lastpenID se zde neaktualizuje; nejde o import nebo uložení dávek.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_scanNovoPen`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-31):** Null scan bezerror použije doses.length a upozorní na chybějící detail.

<a id="symbol-39132a38a404f204"></a>

## `_DebugPageState._deletePenDoses`

V debug režimu potvrdí a fyzicky smaže místní dávky zachycené série pera.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 936–981. Signatura metody:

```dart
Future<void> _deletePenDoses(BuildContext context)
```

**Vstupy a typy:** Povinný `BuildContext context`; nullable `_lastScannedPenId`, po nenull kontrole lokálně zachycený `String penId`.

**Postup a větve:** Nejprve kDebugMode a nenull penId. Získá DAO, awaituje countByPenSerial, ověří context.mounted a zobrazí dialogbool. Jen confirmed==true a mounted pokračuje na deleteByPenSerial. Po await delete při mounted připojí výsledek a awaituje již popsané _loadCounts.

**Výstup:** `Future<void>`; při potvrzení již provedený počet delete do textu a obnovené počty.

**Vedlejší účinky:** Fyzické místní smazání podle série. Obě předložené DAO metody mají pouze penSerial rovnost, bez explicitního účtu/serveru/isDeleted filtru. UI zde nevolá tombstone, outbox nebo API sync.

**Chyby a meze:** Bez catch nebo transakce count-dialog-delete. Nenull není validace neprázdné/správné série. Počet může mezitím zastarat; metoda znovu nečte současné lastpenID a nepoužívá ho místo zachyceného ID. Chyba _loadCounts by byla až po již provedeném delete.

**Čas, stav a souběh:** kDebugMode je nezávislá druhá brána vedle route redirectu. Mounted po delete pouze rozhodne o zobrazení, mazání nevrátí. Bez busy/generation nebo count recheck; potvrzení/počet jsou snapshot.

**Volající a návaznosti:** Tlačítko cleanup je viditelné při lastpenID!=null, i když předchozí nový scan chyboval a staré ID zůstalo. Dialog tlačítka sama nemažou, pouze vracejí false/true rodiči.

**Konkrétní příklad — NOT_EXECUTED (DBG36-32):** Počet může mezi dialogem a delete zastarat; smazání je již vykonané před případným unmounted přeskočením zobrazení.

<a id="symbol-32e29664d01aa133"></a>

## `_DebugPageState._deletePenDoses.@builder:1`

Sestaví potvrzovací dialog pro zachycenou sérii a počet.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 949–968. Typované rozhraní callbacku odvozené z calleru:

```dart
Widget Function(BuildContext ctx)
```

**Vstupy a typy:** `BuildContext ctx`; typed target `Widget Function(BuildContext ctx)`. Zachycuje count:int a penId:String ze snapshotu před dialogem.

**Postup a větve:** `Widget Function(BuildContext ctx)`; count/ID jsou snapshot před dialogem, bez nového DB dotazu.

**Výstup:** `Widget`, konkrétně AlertDialog s Cancel/Delete tlačítky.

**Vedlejší účinky:** Sestaví dialog, nic nemaže a znovu nečte DB.

**Chyby a meze:** Zobrazený count/penId nejsou průběžně obnovovaná data. Metoda nevaliduje, že se od count nic nezměnilo.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_deletePenDoses`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-33):** Dialog ukazuje původní count i pokud se mezitím seznam změnil.

<a id="symbol-1236485af1bede1b"></a>

## `_DebugPageState._deletePenDoses.@builder:1.@onPressed:1`

Vrátí odmítnutí dialogu.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 957–957. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Bez argumentů; typed target `void Function()`; uzavírá dialogový `BuildContext ctx`.

**Postup a větve:** `void Function()`; samotný callback DB nemaže.

**Výstup:** `void`; bool se předává jako výsledek dialogu přes Navigator.pop, není návrat callbacku.

**Vedlejší účinky:** Uzavře dialog s hodnotou `false`. Samotný callback DB nemaže.

**Chyby a meze:** Bez vlastního catch/mounted guardu. Další podmínky kontroluje rodič po návratu showDialog.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_deletePenDoses`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-34):** False vede rodiče k návratu bez delete.

<a id="symbol-5f02fe6644eb2847"></a>

## `_DebugPageState._deletePenDoses.@builder:1.@onPressed:2`

Vrátí potvrzení dialogu.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 964–964. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Bez argumentů; typed target `void Function()`; uzavírá dialogový `BuildContext ctx`.

**Postup a větve:** `void Function()`; delete se spouští až v pokračování rodiče po mounted podmínce.

**Výstup:** `void`; bool se předává jako výsledek dialogu přes Navigator.pop, není návrat callbacku.

**Vedlejší účinky:** Uzavře dialog s hodnotou `true`. Samotný callback DB nemaže.

**Chyby a meze:** Bez vlastního catch/mounted guardu. Další podmínky kontroluje rodič po návratu showDialog.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_deletePenDoses`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-35):** True samo není potvrzení úspěšného smazání.

<a id="symbol-fda279f6a40c2763"></a>

## `_DebugPageState._deletePenDoses.@setState:1`

Připojí počet již provedeného fyzického smazání do sdíleného výsledku.

Umístění: `mobile/lib/presentation/pages/debug/debug_page.dart`, řádky 975–978. Typované rozhraní callbacku odvozené z calleru:

```dart
void Function()
```

**Vstupy a typy:** Typed target `void Function()`. Parametry a zachycené hodnoty určuje konkrétní rodič `_deletePenDoses`; přesný bezpečný fyzický výřez je doložen samostatně.

**Postup a větve:** Mounted guard v rodiči; lokálně zachycený penID, ne později přepsané pole. Poté rodič awaituje již přijatý _loadCounts.

**Výstup:** Rozhraní `void`; callback slouží k UI účinku, nevrací doménový výsledek. Přiřazovací výraz může mít hodnotu, kterou caller nepoužije.

**Vedlejší účinky:** Mění jen uvedená lokální pole přes setState; samotný callback neprovádí persist, NFC, DB nebo síť.

**Chyby a meze:** Nemá vlastní catch nebo operation generation. Příslušný mounted/branch guard je odpovědností popsaného rodiče, nikoli univerzální ochrana všech callbacků.

**Čas, stav a souběh:** Synchronní tělo. Používá zachycené proměnné a sdílený State; pozdější stav jiného běhu se automaticky neověřuje.

**Volající a návaznosti:** Pouze příslušné místo `_deletePenDoses`. Není to nový algoritmus delegovaného driveru.

**Konkrétní příklad — NOT_EXECUTED (DBG36-36):** Jiný souběžný výsledek v _nfcScanResult může dostat cleanup dovětek; není tu operation generation.
