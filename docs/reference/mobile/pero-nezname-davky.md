# Neznámé dávky z pera — úplná reference úložiště

[Souvislosti a tok](../../technika/pero-nezname-davky-uloziste.md#souvislosti-a-tok) · [Uživatelský postup](../../uzivatel/sprava-inzulinovych-per.md#dávky-neznámé-velikosti) · [Reference](../README.md)

Celý vlastní soubor `mobile/lib/core/services/pen_unknown_dose_store.dart` má SHA-256 `c7e46bd883a52f8a0391b5e1819b4421888aa4558b25cc3ba1cff44936b8db80` a 282 řádků. Převzatá shodná inventura obsahuje 24 jednotek: 4 třídy, 3 konstruktory, 2 gettery, 11 metod a 4 již započítané callbacky. Pole 20 a parametry 32 se nepřičítají jako funkce.

Vše je source-only a **NOT_EXECUTED**. Žádná skutečná dávka, storage, účet, databáze, NFC, aplikace, telefon nebo test nebyly použité. Callback prototyp je tam, kde zdroj nemá explicitní typ, označeným odvozením call-site kontraktu.

## Jednotky

- [`PenUnknownDoseStatus`](#symbol-1570d0c007795d9d)
- [`PenUnknownDose`](#symbol-0e01b124ae2d2db9)
- [`PenUnknownDose.new`](#symbol-d92d390a704c94ca)
- [`PenUnknownDose.isOpen`](#symbol-c97ca5b0fe8eeab4)
- [`PenUnknownDose.copyWith`](#symbol-35d9542ec7f6d5f3)
- [`PenUnknownDose.toJson`](#symbol-bb7a07c38d5709a5)
- [`PenUnknownDose.fromJson`](#symbol-2992b64956b311c5)
- [`PenUnknownImportResult`](#symbol-017608ebd1a3fe9c)
- [`PenUnknownImportResult.new`](#symbol-cce68b87ed3a1ebf)
- [`PenUnknownImportResult.total`](#symbol-17cec8a4c6e2c3f5)
- [`PenUnknownDoseStore`](#symbol-8bdb5b4b99b8a6aa)
- [`PenUnknownDoseStore.new`](#symbol-792bddbad3643807)
- [`PenUnknownDoseStore.all`](#symbol-78885acd12c161fd)
- [`PenUnknownDoseStore.all.@sort:1`](#symbol-879f4348eba0c9ff)
- [`PenUnknownDoseStore.open`](#symbol-171d2be98a0b876e)
- [`PenUnknownDoseStore.openWithin`](#symbol-19b7f8fab74bb633)
- [`PenUnknownDoseStore.addFromScan`](#symbol-7ffcbca167c674e6)
- [`PenUnknownDoseStore.addFromScan.@any:1`](#symbol-ab35e4a9c8b5b442)
- [`PenUnknownDoseStore.markResolved`](#symbol-49014d7f53e0e50a)
- [`PenUnknownDoseStore.markDismissed`](#symbol-a769b25a9a2080b4)
- [`PenUnknownDoseStore._setStatus`](#symbol-5be26c9c2db09357)
- [`PenUnknownDoseStore._write`](#symbol-81e83339e577a23a)
- [`PenUnknownDoseStore._write.@sort:1`](#symbol-d30d48e4e96cef8e)
- [`PenUnknownDoseStore._write.@lastIndexWhere:1`](#symbol-6a4edbb191c51396)

<a id="symbol-1570d0c007795d9d"></a>

## `PenUnknownDoseStatus`

`SYMBOL-1570d0c007795d9d` · class · deklarace ř. 41; raw rozsah 41–45.

```dart
abstract final class PenUnknownDoseStatus
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Jmenuje tři používané textové stavy místního úkolu neznámé dávky. |
| Vstupy | Bez instančních vstupů; statické řetězce open, resolved a dismissed. |
| Výstup | Jmenný prostor konstant, nikoli instance nebo enum. |
| Postup a větve | Open označuje čekající úkol, resolved doplněný, dismissed vědomě zavřený. |
| Možné účinky při volání | Samotná deklarace nic nečte ani neukládá. |
| Chyby a meze | Model ani parser neomezují status pouze na tyto tři hodnoty; jiný String není isOpen. |
| Volající a souvislosti | PenUnknownDose default a isOpen; store markResolved/markDismissed. |
| Čas a souběh | Synchronní konstanty, bez časovače či přechodového automatu. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-01).

<a id="symbol-0e01b124ae2d2db9"></a>

## `PenUnknownDose`

`SYMBOL-0e01b124ae2d2db9` · class · deklarace ř. 48; raw rozsah 47–112.

```dart
class PenUnknownDose
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Drží evidenci času z pera bez známé číselné velikosti. |
| Vstupy | id, penSerial, timestamp, detectedAt, textový status a volitelný resolvedAt. |
| Výstup | Neměnná pole jednoho modelu; žádné amount nebo U pole. |
| Postup a větve | Nabízí odvození isOpen, omezené copyWith a vlastní JSON mapování. |
| Možné účinky při volání | Deklarace/model neprovádí storage, DB, sync nebo výpočet IOB. |
| Chyby a meze | Konstruktor nezaručuje UTC, platnost serial/id nebo konzistenci status a resolvedAt. |
| Volající a souvislosti | addFromScan a fromJson; UI čte model pro doplnění či zavření. |
| Čas a souběh | Model uchovává předané DateTime; časové filtry provádí store, serializace převádí UTC. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-02).

<a id="symbol-d92d390a704c94ca"></a>

## `PenUnknownDose.new`

`SYMBOL-d92d390a704c94ca` · constructor · deklarace ř. 49; raw rozsah 49–56.

```dart
const PenUnknownDose({required this.id, required this.penSerial, required this.timestamp, required this.detectedAt, this.status = PenUnknownDoseStatus.open, this.resolvedAt})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví model neznámého záznamu. |
| Vstupy | Required String id/penSerial, DateTime timestamp/detectedAt; status default open a resolvedAt default null. |
| Výstup | PenUnknownDose se šesti final poli. |
| Postup a větve | Přímo přiřadí parametry bez validace či normalizace. |
| Možné účinky při volání | Jen vytvoření modelu v paměti. |
| Chyby a meze | Přijímá i prázdné identifikátory, vlastní status nebo lokální DateTime. Nevzniká skutečná dávka. |
| Volající a souvislosti | addFromScan, fromJson a copyWith. |
| Čas a souběh | Synchronní const konstrukce; nic nečeká na zařízení nebo úložiště. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `id` | `String`; required_named | Bez defaultu | Identifikátor místního úkolu. Prázdný text není odmítnutý. |
| `penSerial` | `String`; required_named | Bez defaultu | Přesný serial pera; není účet. Žádný trim nebo case normalizace. |
| `timestamp` | `DateTime`; required_named | Bez defaultu | Čas záznamu z pera. Konstruktor nepřevádí UTC. Jednotka: časový okamžik. |
| `detectedAt` | `DateTime`; required_named | Bez defaultu | Čas zachycení záznamu aplikací. Přímé přiřazení. Jednotka: časový okamžik. |
| `status` | `String`; optional_named | `PenUnknownDoseStatus.open` | Textový stav úkolu. Žádný allowlist. |
| `resolvedAt` | `DateTime?`; optional_named | `null` | Volitelný čas uzavření. Nezaručuje isOpen=false. Jednotka: časový okamžik. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-03).

<a id="symbol-c97ca5b0fe8eeab4"></a>

## `PenUnknownDose.isOpen`

`SYMBOL-c97ca5b0fe8eeab4` · getter · deklarace ř. 67; raw rozsah 67–67.

```dart
bool get isOpen
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určí, zda položka zůstává otevřeným úkolem. |
| Vstupy | Uložený String status. |
| Výstup | bool, true pouze pro přesné open. |
| Postup a větve | Pouhé porovnání status == PenUnknownDoseStatus.open. |
| Možné účinky při volání | Žádná mutace nebo I/O. |
| Chyby a meze | Neřeší stáří ani resolvedAt; neznámý či prázdný status je false. |
| Volající a souvislosti | open filtr a _write výběr odstranitelné položky. |
| Čas a souběh | Synchronní čtení bez hodin nebo přepnutí statusu. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-04).

<a id="symbol-35d9542ec7f6d5f3"></a>

## `PenUnknownDose.copyWith`

`SYMBOL-35d9542ec7f6d5f3` · method · deklarace ř. 69; raw rozsah 69–77.

```dart
PenUnknownDose copyWith({String? status, DateTime? resolvedAt})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří kopii s případně změněným stavem a časem uzavření. |
| Vstupy | Nullable pojmenované status a resolvedAt, obojí default null. |
| Výstup | Nový PenUnknownDose se stejným id, serialem, timestamp a detectedAt. |
| Postup a větve | Každé nenull pole přebere; null použije původní hodnotu přes ??. |
| Možné účinky při volání | Alokuje model, neukládá jej. |
| Chyby a meze | Null nelze použít k vymazání existujícího resolvedAt; nekontroluje kombinaci status/času. |
| Volající a souvislosti | _setStatus pro každé shodné id. |
| Čas a souběh | Synchronně; kdy je status zapsaný, určuje až následující _write. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `status` | `String?`; optional_named | `null` | Nenull nahradí původní status; null ponechá. Bez vlastní dodatečné validace. |
| `resolvedAt` | `DateTime?`; optional_named | `null` | Nenull nahradí čas uzavření. Null nelze použít k vymazání. Jednotka: časový okamžik. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-05).

<a id="symbol-bb7a07c38d5709a5"></a>

## `PenUnknownDose.toJson`

`SYMBOL-bb7a07c38d5709a5` · method · deklarace ř. 79; raw rozsah 79–87.

```dart
Map<String, Object?> toJson()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Převede model na vlastní úložnou mapu. |
| Vstupy | Šest polí modelu. |
| Výstup | `Map<String,Object?>` s id, penSerial, ts, detected, status a jen nenull resolved. |
| Postup a větve | DateTime převede do UTC epoch milisekund; null resolved klíč vynechá. |
| Možné účinky při volání | Vytváří mapu v paměti; samo nic nepersistuje. |
| Chyby a meze | Milisekundový formát nezachová jemnější časovou přesnost. Žádný číselný objem dávky se nedoplňuje. |
| Volající a souvislosti | JSON encoding v _write. |
| Čas a souběh | Synchronní převod bez hodin; toUtc zachovává okamžik, nikoli původní zónové označení. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-06).

<a id="symbol-2992b64956b311c5"></a>

## `PenUnknownDose.fromJson`

`SYMBOL-2992b64956b311c5` · method · deklarace ř. 89; raw rozsah 89–111.

```dart
static PenUnknownDose? fromJson(Object? raw)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Načte jednu úložnou položku nebo odmítne její základní tvar. |
| Vstupy | Object? raw; mapa potřebuje String id/penSerial a num ts. |
| Výstup | PenUnknownDose?; null pro ne-map nebo chybné povinné typy. |
| Postup a větve | Číselné časy toInt převede jako UTC epoch ms; detected bez num použije ts; status bez String použije open; resolved bez num je null. |
| Možné účinky při volání | Jen konstrukce DateTime/modelu, žádná storage. |
| Chyby a meze | Neověřuje prázdné texty, status allowlist, datum/stáří ani rozsah čísel. NaN/infinity nebo mimo rozsah DateTime mohou vyhodit chybu; metoda sama nemá catch. |
| Volající a souvislosti | all pro jednotlivé elementy jsonDecode seznamu. |
| Čas a souběh | Synchronní parse bez hodin. Výjimka v jedné položce může přes vnější all zneplatnit výsledek celého čtení. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `raw` | `Object?`; required_positional | Bez defaultu | Jeden dekódovaný objekt. Map + String id/penSerial + num ts; zbytek má fallback. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-07).

<a id="symbol-017608ebd1a3fe9c"></a>

## `PenUnknownImportResult`

`SYMBOL-017608ebd1a3fe9c` · class · deklarace ř. 116; raw rozsah 114–139.

```dart
class PenUnknownImportResult
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Popíše výsledek importu záznamů neznámé velikosti z jednoho skenu. |
| Vstupy | Seznam added a čítače alreadyKnown/tooOld. |
| Výstup | Výsledkový objekt, statická none s prázdným seznamem a nulami. |
| Postup a větve | Total se odvozuje ze současné délky added a obou čítačů. |
| Možné účinky při volání | Samotný výsledek neprovádí zápis ani zobrazení. |
| Chyby a meze | None může znamenat prázdný vstup i zachycené selhání. Ordinary added List není defenzivně kopírovaný jen kvůli @immutable. |
| Volající a souvislosti | addFromScan a jeho scan sheet/wizard callers. |
| Čas a souběh | Seznam added sleduje pořadí vstupu; na rozdíl od uložené kopie nemusí být seřazený podle času. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-08).

<a id="symbol-cce68b87ed3a1ebf"></a>

## `PenUnknownImportResult.new`

`SYMBOL-cce68b87ed3a1ebf` · constructor · deklarace ř. 117; raw rozsah 117–121.

```dart
const PenUnknownImportResult({required this.added, required this.alreadyKnown, required this.tooOld})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví souhrn jednoho pokusu. |
| Vstupy | Required `List<PenUnknownDose>` added a int alreadyKnown/tooOld. |
| Výstup | PenUnknownImportResult se zachovaným předaným seznamem. |
| Postup a větve | Přiřadí tři pole, bez vlastní korekce počtů. |
| Možné účinky při volání | Jen paměťový objekt. |
| Chyby a meze | Nevynucuje nezáporné počty ani neměnnost předaného neconst seznamu. |
| Volající a souvislosti | addFromScan po případném await _write; static none. |
| Čas a souběh | Synchronní konstrukce; sama nepotvrzuje trvalost předchozího zápisu. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `added` | `List<PenUnknownDose>`; required_named | Bez defaultu | Seznam nových úkolů v pořadí importu. Nevytváří defenzivní kopii. |
| `alreadyKnown` | `int`; required_named | Bez defaultu | Počet vstupů nalezených v zachovaném/novém seznamu. Nevaliduje nezápornost. Jednotka: počet záznamů. |
| `tooOld` | `int`; required_named | Bez defaultu | Počet nespojených vstupů za věkovou mezí. Nevaliduje nezápornost. Jednotka: počet záznamů. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-09).

<a id="symbol-17cec8a4c6e2c3f5"></a>

## `PenUnknownImportResult.total`

`SYMBOL-17cec8a4c6e2c3f5` · getter · deklarace ř. 138; raw rozsah 138–138.

```dart
int get total
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sečte kategorie výsledku importu. |
| Vstupy | added.length, alreadyKnown, tooOld. |
| Výstup | int jejich součtu. |
| Postup a větve | added.length + alreadyKnown + tooOld. |
| Možné účinky při volání | Žádné I/O nebo cache. |
| Chyby a meze | Není počtem skutečných inzulinových dávek ani jednotek. Při mutaci added nebo nekorektních čítačích se výsledek změní. |
| Volající a souvislosti | Ve vlastním store se getter nevolá. Prověřený scan sheet používá added/tooOld přímo; v přečtených produktových callerech není doložené samostatné čtení total. |
| Čas a souběh | Synchronně z aktuálního seznamu; nefixuje počet při konstrukci. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-10).

<a id="symbol-8bdb5b4b99b8a6aa"></a>

## `PenUnknownDoseStore`

`SYMBOL-8bdb5b4b99b8a6aa` · class · deklarace ř. 141; raw rozsah 141–282.

```dart
class PenUnknownDoseStore
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Udržuje lokální úkoly neznámých dávek v jednom secure storage klíči. |
| Vstupy | Zvolený FlutterSecureStorage, statická storageOverride a parametry jednotlivých metod. |
| Výstup | Operace pro všechny/otevřené/nedávné položky, import a označení uzavření. |
| Postup a větve | Čte celý JSON seznam; zapisuje celou seřazenou kopii a případně ořezává nejstarší neotevřené záznamy. |
| Možné účinky při volání | Volané metody čtou/zapisují secure storage a logují chyby. Nevytváří dávku v DB ani HTTP. |
| Chyby a meze | Není singleton, transakce, account namespace, mutex ani koordinace více instancí. Chyba all je nerozlišitelná od prázdného stavu. |
| Volající a souvislosti | Přímé konstrukce scan sheetu/wizardu, karty per, varování Přehledu a ručního zápisu; není GetIt registrace této služby. |
| Čas a souběh | Read-modify-write operace mohou běžet současně a ztratit cizí změnu; životnost UI neruší storage Future. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-11).

<a id="symbol-792bddbad3643807"></a>

## `PenUnknownDoseStore.new`

`SYMBOL-792bddbad3643807` · constructor · deklarace ř. 142; raw rozsah 142–143.

```dart
PenUnknownDoseStore({FlutterSecureStorage? storage})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vybere závislost pro tuto instanci úložiště. |
| Vstupy | Nullable nepovinný FlutterSecureStorage storage. |
| Výstup | Instance s final _storage. |
| Postup a větve | Priorita je explicit storage, pak tehdejší statická storageOverride, pak const FlutterSecureStorage s default options. |
| Možné účinky při volání | Pouhá konstrukce obalu, bez čtení nebo zápisu hodnot. |
| Chyby a meze | Pozdější změna storageOverride již vybranou závislost instance nepřepne. Nepotvrzuje dostupnost platformního trezoru. |
| Volající a souvislosti | UI/store callery vytvářejí samostatné instance bez parametru; testovací zdroje mohou dodat storage. |
| Čas a souběh | Synchronní výběr před první async metodou, bez společného in-flight zámku. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `storage` | `FlutterSecureStorage?`; optional_named | `null` | Explicitní závislost s předností před storageOverride a defaultem. Výběr se zachytí v konstruktoru. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-12).

<a id="symbol-78885acd12c161fd"></a>

## `PenUnknownDoseStore.all`

`SYMBOL-78885acd12c161fd` · method · deklarace ř. 156; raw rozsah 156–170.

```dart
Future<List<PenUnknownDose>> all()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Načte a seřadí všechny zachované položky bez filtru stavu nebo stáří. |
| Vstupy | Secure storage řetězec pod pen_unknown_doses. |
| Výstup | `Future<List<PenUnknownDose>>`, od nejnovější timestamp; při chybě prázdný seznam. |
| Postup a větve | Await read; null/empty nebo non-list JSON vrátí []; jinak fromJson každého elementu, null přeskočí a přijaté modely seřadí. |
| Možné účinky při volání | Jeden storage read a případný debugPrint chybového objektu. |
| Chyby a meze | Invalidní JSON nebo výjimka fromJson/sort vrátí [] za celý seznam. Čtení chybu neopravuje ani nemaže; callers však mohou později prázdno použít jako základ přepisu. |
| Volající a souvislosti | open, addFromScan a _setStatus. |
| Čas a souběh | Jeden await bez cache, mutexu nebo generačního guardu; třídění proběhne synchronně po načtení. |

Bez explicitních parametrů; zachycené hodnoty jsou popsané ve vstupech.

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-13).

<a id="symbol-879f4348eba0c9ff"></a>

## `PenUnknownDoseStore.all.@sort:1`

`SYMBOL-879f4348eba0c9ff` · callback · deklarace ř. 165; raw rozsah 165–165.

```dart
int Function(PenUnknownDose a, PenUnknownDose b)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Řadí načtené záznamy od novějšího času pera. |
| Vstupy | Dva PenUnknownDose a/b ze stejného načteného seznamu. |
| Výstup | int z b.timestamp.compareTo(a.timestamp). |
| Postup a větve | Porovná pouze timestamp v obráceném pořadí. |
| Možné účinky při volání | Žádné vlastní I/O nebo mutace modelu; sort v rodiči mění pořadí nového seznamu. |
| Chyby a meze | Nemá sekundární rozhodování při stejném timestamp a neupřednostňuje open. |
| Volající a souvislosti | List.sort v all. |
| Čas a souběh | Synchronní opakované porovnávání během sort po storage read. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `a` | `PenUnknownDose`; inferred_positional | Bez defaultu | První porovnávaná položka. Bez vlastní dodatečné validace. |
| `b` | `PenUnknownDose`; inferred_positional | Bez defaultu | Druhá porovnávaná položka. Bez vlastní dodatečné validace. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-14).

<a id="symbol-171d2be98a0b876e"></a>

## `PenUnknownDoseStore.open`

`SYMBOL-171d2be98a0b876e` · method · deklarace ř. 173; raw rozsah 172–179.

```dart
Future<List<PenUnknownDose>> open({String? penSerial})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vybere otevřené položky, případně jednoho pera. |
| Vstupy | Optional String? penSerial default null. |
| Výstup | `Future<List<PenUnknownDose>>` zachovávající newest-first pořadí all. |
| Postup a větve | Await all; ponechá isOpen a při nenull serialu přesnou rovnost penSerial. |
| Možné účinky při volání | Storage read přes all, sama nic nezapisuje. |
| Chyby a meze | Prázdný String je skutečný filtr, nikoli všechna pera; bez trim/case normalizace. Prázdno může pocházet z chyby all. |
| Volající a souvislosti | openWithin, scan sheet po skenu/reload a _PenUnknownDosesCardState._reload. |
| Čas a souběh | Async jeden load, bez cache; nefiltruje stáří otevřených položek. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `penSerial` | `String?`; optional_named | `null` | Null znamená všechna pera, nenull přesný filtr. Prázdný String je platný filtr. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-15).

<a id="symbol-19b7f8fab74bb633"></a>

## `PenUnknownDoseStore.openWithin`

`SYMBOL-19b7f8fab74bb633` · method · deklarace ř. 182; raw rozsah 181–194.

```dart
Future<List<PenUnknownDose>> openWithin(Duration window, {DateTime? now})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vybere otevřené položky v časovém okně pro zobrazované varování. |
| Vstupy | Required Duration window; optional DateTime? now, default skutečné hodiny. |
| Výstup | `Future<List<PenUnknownDose>>` pro všechna pera s timestamp mezi ref-window a ref + 5 min včetně mezí. |
| Postup a větve | Před await zachytí UTC ref, await open bez serialu, vyloučí jen isBefore spodní a isAfter horní mez. |
| Možné účinky při volání | Čte storage přes open/all, neukládá ani nemění IOB. |
| Chyby a meze | Není automaticky omezeno na 6 h: tuto hodnotu volí caller. Window nevaliduje; nejde o dávkový algoritmus a zmizení varování není důkaz vyřešení. |
| Volající a souvislosti | _PenUnknownIobWarningState._reload a _IobHiddenWarningSlotState._load předávají kIobWarningWindow = 6 h. |
| Čas a souběh | Referenční čas je před čekáním na read; žádný vlastní timer. UI obnovuje při mountu a přes ObnovaPrehledu mixin. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `window` | `Duration`; required_positional | Bez defaultu | Dolní mez je ref-window. Bez požadavku na kladnost; zdejší produkční calleři předávají 6 h. Jednotka: časová délka. |
| `now` | `DateTime?`; optional_named | `null` | Injektovaný referenční čas, null skutečné hodiny. Převede do UTC před await open. Jednotka: časový okamžik. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-16).

<a id="symbol-7ffcbca167c674e6"></a>

## `PenUnknownDoseStore.addFromScan`

`SYMBOL-7ffcbca167c674e6` · method · deklarace ř. 198; raw rozsah 196–243.

```dart
Future<PenUnknownImportResult> addFromScan(List<({String penSerial, DateTime timestamp})> records, {DateTime? now})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přidá dosud neznámé dostatečně nové záznamy bez velikosti. |
| Vstupy | Required list recordů serial/timestamp a optional now; žádné amount. |
| Výstup | `Future<PenUnknownImportResult>` s added v pořadí vstupu, alreadyKnown a tooOld; none i při zachycené chybě. |
| Postup a větve | Empty vstup hned none; UTC ref; await all; pro každý UTC timestamp nejprve match proti existing i právě added se stejným serialem a abs rozdílem<=90 s, pak odmítnutí staršího než 14 d; jinak id serial@epochMs, detectedAt=ref, open. Při added await _write celého spojení. |
| Možné účinky při volání | Storage read a při nových položkách write; případně log chyby. Žádná DB dávka, sync nebo IOB přepočet. |
| Chyby a meze | Known má přednost před tooOld. Budoucí časy, prázdné serialy ani maximální délku vstupu nevaliduje. All chyba může vést k přepisu bez starých položek; dedup uzavřených platí jen dokud jsou uložené. |
| Volající a souvislosti | Scan sheet _startScan a AddPenWizardPage cesta po validním scan.error; výsledky zdroje se mapují na record list. |
| Čas a souběh | Bez společného locku read-modify-write; dva skeny/změna statusu mohou přepsat cizí změnu. Ref se zachytí před read, write nemá read-back ověření. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `records` | `List<({String penSerial, DateTime timestamp})>`; required_positional | Bez defaultu | Jeden seznam serial/čas bez velikosti. Empty hned none; bez horní budoucí meze nebo serial validace. |
| `now` | `DateTime?`; optional_named | `null` | Čas zjištění a věková reference pro celý import. UTC se zachytí před read. Jednotka: časový okamžik. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-17).

<a id="symbol-ab35e4a9c8b5b442"></a>

## `PenUnknownDoseStore.addFromScan.@any:1`

`SYMBOL-ab35e4a9c8b5b442` · callback · deklarace ř. 212; raw rozsah 212–214.

```dart
bool Function(PenUnknownDose d)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určí, zda jedna zachovaná nebo právě přidaná položka odpovídá vstupnímu záznamu. |
| Vstupy | PenUnknownDose d a zachycené r.penSerial/UTC ts; kMatchWindow=90s. |
| Výstup | bool pro přesný serial a absolutní časový rozdíl nejvýše 90 s. |
| Postup a větve | Nejdřív serial==, potom difference(ts).abs()<=kMatchWindow. |
| Možné účinky při volání | Sama pouze čte modely; parent .any může skončit na prvním true. |
| Chyby a meze | Nezkoumá status, id, detectedAt ani velikost; i uzavřený zachovaný záznam zabrání importu. |
| Volající a souvislosti | Iterable.any nad novým rozbaleným [...existing,...added] v addFromScan. |
| Čas a souběh | Synchronně pro každý vstup před age kontrolou; porovnává absolutní Duration včetně přesné meze. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `d` | `PenUnknownDose`; inferred_positional | Bez defaultu | Jeden již zachovaný nebo právě přidaný záznam. Status se při párování nepoužívá. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-18).

<a id="symbol-49014d7f53e0e50a"></a>

## `PenUnknownDoseStore.markResolved`

`SYMBOL-49014d7f53e0e50a` · method · deklarace ř. 246; raw rozsah 245–247.

```dart
Future<void> markResolved(String id, {DateTime? now})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označí místní úkol jako doplněný. |
| Vstupy | Required String id; optional now. |
| Výstup | `Future<void>` delegované _setStatus, bez úspěchového bool. |
| Postup a větve | Předá id, konstantu resolved a now. |
| Možné účinky při volání | Deleguje storage read a celý write; sama nevloží ruční dávku. |
| Chyby a meze | Chyby _setStatus se potlačí, takže dokončená Future nepotvrzuje viditelnou/trvalou změnu. |
| Volající a souvislosti | _InsulinEntryPageState._save až po úspěšném místním uložení či nalezení idempotentní dávky. Teprve poté tato metoda formuláře spouští background sync přes unawaited; resolved samo nepotvrzuje stav na serveru. |
| Čas a souběh | Async delegace mimo transakci ruční DB dávky; UI zánik nepřeruší storage. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `id` | `String`; required_positional | Bez defaultu | Přesný identifikátor všech položek určených k uzavření. Neexistence id není chyba. |
| `now` | `DateTime?`; optional_named | `null` | Čas uzavření; null zvolí hodiny až po read. Stejné resolvedAt pole i pro dismissed. Jednotka: časový okamžik. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-19).

<a id="symbol-a769b25a9a2080b4"></a>

## `PenUnknownDoseStore.markDismissed`

`SYMBOL-a769b25a9a2080b4` · method · deklarace ř. 250; raw rozsah 249–251.

```dart
Future<void> markDismissed(String id, {DateTime? now})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vědomě zavře místní úkol bez tvrzení, že šlo o číselnou dávku. |
| Vstupy | Required String id; optional now. |
| Výstup | `Future<void>` bez úspěchového bool. |
| Postup a větve | Deleguje _setStatus s dismissed; stejný resolvedAt slouží jako čas uzavření. |
| Možné účinky při volání | Čte/přepisuje secure storage; nemaže samotnou položku přímo a nevytváří DB dávku. |
| Chyby a meze | Tiché zachycené selhání může ponechat položku open. Uchovaný dismissed stále páruje další skeny, ale může později podlehnout ořezu. |
| Volající a souvislosti | _PenUnknownDosesCardState._dismiss a scan sheet _dismissUnknown, potom vlastní reload. |
| Čas a souběh | Async read-modify-write bez zámku; reload je práce callera, nikoli této metody. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `id` | `String`; required_positional | Bez defaultu | Přesný identifikátor všech položek určených k uzavření. Neexistence id není chyba. |
| `now` | `DateTime?`; optional_named | `null` | Čas uzavření; null zvolí hodiny až po read. Stejné resolvedAt pole i pro dismissed. Jednotka: časový okamžik. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-20).

<a id="symbol-5be26c9c2db09357"></a>

## `PenUnknownDoseStore._setStatus`

`SYMBOL-5be26c9c2db09357` · method · deklarace ř. 253; raw rozsah 253–267.

```dart
Future<void> _setStatus(String id, String status, DateTime? now)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přepíše stav všech uložených položek se shodným id. |
| Vstupy | Required positional id/status a nullable now. |
| Výstup | `Future<void>`; při chybě pouze debugPrint. |
| Postup a větve | Await all; pro každý d.id==id copyWith status a UTC čas now/nebo DateTime.now; ostatní zachová; vždy await _write i bez shody. |
| Možné účinky při volání | Storage read a write celého seznamu; může současně spustit retenční ořez. |
| Chyby a meze | Nehledá jediný index, nezaručí existenci id ani status allowlist. All chyba může přepsat seznam prázdnem; výjimky jsou potlačené. |
| Volající a souvislosti | markResolved a markDismissed. |
| Čas a souběh | Čas default se vyhodnocuje u každého shodného elementu až po read; souběžný import/uzavření může změnu přepsat. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `id` | `String`; required_positional | Bez defaultu | Přesný klíč položky. Bez vlastní dodatečné validace. |
| `status` | `String`; required_positional | Bez defaultu | Nový text statusu. Bez allowlistu. |
| `now` | `DateTime?`; required_positional | Bez defaultu | Povinně předaný nullable čas. Null vyhodnotí DateTime.now u každé shody po read. Jednotka: časový okamžik. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-21).

<a id="symbol-81e83339e577a23a"></a>

## `PenUnknownDoseStore._write`

`SYMBOL-81e83339e577a23a` · method · deklarace ř. 269; raw rozsah 269–281.

```dart
Future<void> _write(List<PenUnknownDose> list)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uloží celou seřazenou kopii s prioritou zachování otevřených úkolů. |
| Vstupy | Required `List<PenUnknownDose>` list; maxEntries=300 a storageKey. |
| Výstup | `Future<void>` dokončení SDK write; sama chyby nezachytává. |
| Postup a větve | Kopie seznamu, newest-first sort; dokud přes 300, smaže nejstarší !isOpen přes lastIndexWhere; když nejsou uzavřené, break. JSON encode modelů a await write. |
| Možné účinky při volání | Přepíše jeden secure storage klíč, může ztratit nejstarší uzavřené párovací tombstones. Původní argument seznamu nesortuje. |
| Chyby a meze | 300 je měkký strop: 301 otevřených zůstane 301. Neprovádí age cleanup, DB transakci nebo merge s novějším storage. Volající try/catch řeší selhání. |
| Volající a souvislosti | addFromScan jen při novém added; _setStatus vždy. |
| Čas a souběh | Async zápis až po synchronním třídění/ořezu; bez CAS, retry nebo read-back ověření. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `list` | `List<PenUnknownDose>`; required_positional | Bez defaultu | Celý seznam, z něhož se uloží upravená kopie. Nevaliduje unikátnost id ani věk. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-22).

<a id="symbol-d30d48e4e96cef8e"></a>

## `PenUnknownDoseStore._write.@sort:1`

`SYMBOL-d30d48e4e96cef8e` · callback · deklarace ř. 270; raw rozsah 270–270.

```dart
int Function(PenUnknownDose a, PenUnknownDose b)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Řadí kopii před zápisem a retenčním ořezem. |
| Vstupy | Dva PenUnknownDose a/b ze sorted kopie. |
| Výstup | int obráceného porovnání timestamp. |
| Postup a větve | b.timestamp.compareTo(a.timestamp). |
| Možné účinky při volání | Sama bez I/O; rodičovský sort mění jen kopii listu. |
| Chyby a meze | Nesrovnává status ani detectedAt a nemá druhotné pravidlo pro rovné časy. |
| Volající a souvislosti | List.sort v _write před while. |
| Čas a souběh | Synchronní porovnávání před jakýmkoli storage await této metody. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `a` | `PenUnknownDose`; inferred_positional | Bez defaultu | První porovnávaná položka. Bez vlastní dodatečné validace. |
| `b` | `PenUnknownDose`; inferred_positional | Bez defaultu | Druhá porovnávaná položka. Bez vlastní dodatečné validace. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-23).

<a id="symbol-6a4edbb191c51396"></a>

## `PenUnknownDoseStore._write.@lastIndexWhere:1`

`SYMBOL-6a4edbb191c51396` · callback · deklarace ř. 273; raw rozsah 273–273.

```dart
bool Function(PenUnknownDose d)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vybere, zda je položka odstranitelná při překročení stropu. |
| Vstupy | PenUnknownDose d ze seznamu seřazeného od nejnovějšího. |
| Výstup | bool negace d.isOpen. |
| Postup a větve | Vrátí !d.isOpen; lastIndexWhere v rodiči určí nejstarší takový index. |
| Možné účinky při volání | Sama neodstraňuje ani neukládá; removeAt a write provádí rodič. |
| Chyby a meze | Za uzavřené považuje i neznámý status, nejen resolved/dismissed. Vše open dá index -1 a rodič zachová nadlimitní seznam. |
| Volající a souvislosti | List.lastIndexWhere v _write while(sorted.length>maxEntries). |
| Čas a souběh | Synchronně při každém průchodu ořezem; může se vyvolat vícekrát, není timer ani async callback. |

### Parametry

| Název | Typ a vazba | Default | Význam a meze |
|---|---|---|---|
| `d` | `PenUnknownDose`; inferred_positional | Bez defaultu | Jedna položka pro test !isOpen. I jiný status než resolved/dismissed je neotevřený. |

[Konkrétní neprovedený příklad](../../technika/pero-nezname-davky-uloziste.md#pen24-ex-24).

## Pole, konstanty a formát dat

Následujících 20 deklarací jsou podpůrná data, nikoli další funkce. Hodnoty jsou z kódu, ne ze skutečného trezoru.

| Pole | Typ | Výchozí/konstantní hodnota | Konkrétní význam |
|---|---|---|---|
| `kIobWarningWindow` | `Duration` | `Duration(hours: 6)` | Hodnota předávaná UI callerem; žádný klinicky přezkoumaný nový DIA parametr. |
| `kMatchWindow` | `Duration` | `Duration(seconds: 90)` | Včetně přesných 90 s pro stejné pero; nejde o časový timeout. |
| `kUnknownMaxAge` | `Duration` | `Duration(days: 14)` | Věkový filtr jen nových nespárovaných vstupů; uložené položky zpětně nemaže. |
| `PenUnknownDoseStatus.open` | `String` | `'open'` | Jediný text považovaný za otevřený. |
| `PenUnknownDoseStatus.resolved` | `String` | `'resolved'` | Konstanta pro dokončené doplnění. |
| `PenUnknownDoseStatus.dismissed` | `String` | `'dismissed'` | Vědomé zavření, nikoli přímé smazání modelu. |
| `PenUnknownDose.id` | `String` | `required` | Klíč místního úkolu, generovaný importem jako serial@epochMs. |
| `PenUnknownDose.penSerial` | `String` | `required` | Přesný serial; store neposkytuje účetní prefix. |
| `PenUnknownDose.timestamp` | `DateTime` | `required` | Čas pera; filtrování používá tento čas, nikoli detectedAt. |
| `PenUnknownDose.detectedAt` | `DateTime` | `required` | Čas zachycení aplikací; při importu UTC ref. |
| `PenUnknownDose.status` | `String` | `open` | Text bez allowlist validace, který určuje isOpen. |
| `PenUnknownDose.resolvedAt` | `DateTime?` | `null` | Čas uzavření resolved i dismissed; copyWith null jej nevymaže. |
| `PenUnknownImportResult.none` | `PenUnknownImportResult` | `const added[]/0/0` | Stejný výsledek pro empty vstup i zachycené selhání. |
| `PenUnknownImportResult.added` | `List<PenUnknownDose>` | `required` | Nové úkoly v pořadí vstupu; obyčejný předaný List se nekopíruje. |
| `PenUnknownImportResult.alreadyKnown` | `int` | `required` | Počet spárovaných vstupů, i dříve uzavřených a případně starých. |
| `PenUnknownImportResult.tooOld` | `int` | `required` | Počet starých vstupů bez předchozí shody. |
| `PenUnknownDoseStore.storageOverride` | `FlutterSecureStorage?` | `null` | Statická testovací závislost; explicitní constructor storage má přednost. |
| `PenUnknownDoseStore.storageKey` | `String` | `'pen_unknown_doses'` | Jeden sdílený klíč tohoto lokálního úložiště; cleanup jej má v trezorOsobni. |
| `PenUnknownDoseStore.maxEntries` | `int` | `300` | Měkký strop, chrání všechny open položky a maže jen nejstarší !isOpen. |
| `PenUnknownDoseStore._storage` | `FlutterSecureStorage` | `constructor selected` | Final závislost vybraná pro jednu instanci. |

Úložná JSON položka používá String klíče `id`, `penSerial`, `status` a číselné epoch milisekundy `ts`, `detected`, případně `resolved`. Chybějící `detected` může při čtení převzít `ts`; chybějící/neřetězcový status se nastaví na `open`. Přítomný libovolný řetězec se přijme. Přečtené DateTime jsou UTC. Přesné typové odmítnutí a možné výjimky mají [vlastní kartu](#symbol-2992b64956b311c5).
