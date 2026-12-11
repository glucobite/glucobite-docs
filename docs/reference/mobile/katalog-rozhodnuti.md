# Obnovení a rozdíly katalogu: reference

[Reference](../README.md) · [Technický průchod](../../technika/katalog-rozhodnuti.md) · [Návod](../../uzivatel/katalog-jidel.md)

Všech 28symbolů služby obnovení a14symbolů dialogu;13vybraných symbolů SyncService.93izolovaných kontrol původní logiky. Celé Flutter buildy, skutečný HTTP/SQL/preference a přepnutí účtu nebyly vykonány.

## Modul `mobile/lib/core/services/meal_restore_decision_service.dart`

<a id="symbol-cdfae0d45a767bc8"></a>
### `PendingMealRestore`

**ID:** `SYMBOL-cdfae0d45a767bc8` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:11`

```dart
class PendingMealRestore
```

Uchová jednu otázku o obnovení dříve smazané předlohy.

**Vstupy, výsledek, účinky a meze:** LocalId označuje řádek telefonu, serverId neaktivní předlohu serveru a name text otázky zachycený při odložení. Neobsahuje vlastníka účtu, čas ani verzi řádku; neslouží jako snímek výživy konzumace.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cc3d6725500a7304"></a>
### `PendingMealRestore.new`

**ID:** `SYMBOL-cc3d6725500a7304` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:34`

```dart
const PendingMealRestore({
    required this.localId,
    required this.serverId,
    required this.name,
  })
```

Vytvoří neměnný záznam čekajícího rozhodnutí.

**Vstupy, výsledek, účinky a meze:** Všechny tři argumenty jsou povinné. Constructor neověřuje kladnost ID ani existenci odpovídajících řádků.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-75fd4d61e426473b"></a>
### `PendingMealRestore.toJson`

**ID:** `SYMBOL-75fd4d61e426473b` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:49`

```dart
Map<String, dynamic> toJson()
```

Převede čekající otázku na tři položky JSON objektu.

**Vstupy, výsledek, účinky a meze:** Vrací local_id, server_id a name beze změny; žádná další výživa, identita účtu či stav synchronizace se do tohoto objektu neukládají.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ac55123f246f6923"></a>
### `PendingMealRestore.fromJson`

**ID:** `SYMBOL-ac55123f246f6923` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:55`

```dart
static PendingMealRestore? fromJson(Object? raw)
```

Načte jednu otázku z dekódovaného objektu.

**Vstupy, výsledek, účinky a meze:** Nemapa nebo některé ID jiného typu než int vrací null; 1.0 ani číselný text neprojdou. Nula a záporné int projdou. Název jiného typu se změní na prázdný text; nenahrazuje validaci skutečného serveru.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-03850415dcc88a18"></a>
### `MealRestorePendingStore`

**ID:** `SYMBOL-03850415dcc88a18` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:69`

```dart
class MealRestorePendingStore
```

Oddělí rozhodovací službu od místa uložení otázek.

**Vstupy, výsledek, účinky a meze:** Rozhraní asynchronního načtení a nahrazení celého seznamu. Nevyžaduje transakce, vlastnictví účtem, deduplikaci ani souběhový zámek.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-eec3515b6baadbc7"></a>
### `MealRestorePendingStore.load`

**ID:** `SYMBOL-eec3515b6baadbc7` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:72`

```dart
Future<List<PendingMealRestore>> load()
```

Vyžádá aktuální seznam čekajících otázek.

**Vstupy, výsledek, účinky a meze:** Bez argumentů, vrací Future seznamu. Chyby konkrétního úložiště zpracovává až služba; abstraktní deklarace nic nečte.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7fda81307223b6db"></a>
### `MealRestorePendingStore.save`

**ID:** `SYMBOL-7fda81307223b6db` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:73`

```dart
Future<void> save(List<PendingMealRestore> items)
```

Nahradí uložený seznam předanými otázkami.

**Vstupy, výsledek, účinky a meze:** Vstup je celý seznam, výstup Future\<void>. Smlouva sama neurčuje atomický read-modify-write ani potvrzení fyzické persistence.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d4c9bac01c0cf132"></a>
### `SharedPrefsMealRestorePendingStore`

**ID:** `SYMBOL-d4c9bac01c0cf132` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:76`

```dart
class SharedPrefsMealRestorePendingStore
```

Ukládá otázky jako JSON do preferencí zařízení.

**Vstupy, výsledek, účinky a meze:** Jediný klíč meal_restore_pending_v1 není doplněný ID účtu. Nejde o tabulku Drift ani o obecnou sync frontu. Seznam může obsahovat názvy jídel; současný seznam osobních klíčů úklidu účtu tento klíč neuvádí.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-86357498af7fc205"></a>
### `SharedPrefsMealRestorePendingStore.load`

**ID:** `SYMBOL-86357498af7fc205` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:80`

```dart
Future<List<PendingMealRestore>> load()
```

Přečte a rozparsuje JSON čekárny.

**Vstupy, výsledek, účinky a meze:** Chybějící/prázdný text nebo platný JSON jiný než seznam dává prázdný seznam. Neplatné jednotlivé položky odfiltruje přes fromJson. Poškozený JSON, chyba typu preference a chyba pluginu se z této metody šíří.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-595d527c38f25dfe"></a>
### `SharedPrefsMealRestorePendingStore.save`

**ID:** `SYMBOL-595d527c38f25dfe` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:93`

```dart
Future<void> save(List<PendingMealRestore> items)
```

Zapíše celý seznam nebo odstraní klíč prázdné čekárny.

**Vstupy, výsledek, účinky a meze:** Neprázdný seznam serializuje přes toJson. Čeká na setString/remove, ale ignoruje jejich bool výsledek; false se zde nepromění ve výjimku. Vyhozené chyby se šíří volajícímu.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1801276bc0fe4b53"></a>
### `SharedPrefsMealRestorePendingStore.save.@map:1`

**ID:** `SYMBOL-1801276bc0fe4b53` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:102`

```dart
(e)
```

Serializuje každou otázku v pořadí seznamu.

**Vstupy, výsledek, účinky a meze:** Deleguje toJson; nefiltruje duplicity ani nevalidní ID. Anonymní funkce patří k zápisu JSON pole.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5c024308781d6975"></a>
### `InMemoryMealRestorePendingStore`

**ID:** `SYMBOL-5c024308781d6975` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:107`

```dart
class InMemoryMealRestorePendingStore
```

Poskytuje jednoduché úložiště pro izolované ověření.

**Vstupy, výsledek, účinky a meze:** Veřejný seznam items žije jen v paměti. Není produkční obnovou po restartu; load i save vytvářejí kopii seznamu.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a593540fc697b2b3"></a>
### `InMemoryMealRestorePendingStore.load`

**ID:** `SYMBOL-a593540fc697b2b3` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:111`

```dart
Future<List<PendingMealRestore>> load()
```

Vrátí kopii paměťového seznamu.

**Vstupy, výsledek, účinky a meze:** Změna délky vráceného seznamu nepozmění items. Jednotlivé PendingMealRestore jsou sdílené neměnné objekty.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-fc737bdeda0a403b"></a>
### `InMemoryMealRestorePendingStore.save`

**ID:** `SYMBOL-fc737bdeda0a403b` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:114`

```dart
Future<void> save(List<PendingMealRestore> newItems)
```

Nahradí obsah kopií vstupního seznamu.

**Vstupy, výsledek, účinky a meze:** Pozdější změna délky newItems nepozmění uložený seznam. Bez skutečného souboru, pluginu nebo asynchronního zápisového potvrzení.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-6d327ea9b39631b9"></a>
### `MealRestoreDecisionService`

**ID:** `SYMBOL-6d327ea9b39631b9` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:120`

```dart
class MealRestoreDecisionService
```

Řídí odložení kolize a vědomou volbu uživatele.

**Vstupy, výsledek, účinky a meze:** Sync při kolizi s neaktivní serverovou předlohou odloží otázku; katalog načte pending a volá restore/keepDeleted. Služba vlastní úložiště a broadcast stream. Nemá zámek souběhu, kontrolu generace účtu ani transakci napříč HTTP a DB. Komentář každá chyba = nic se nestalo neplatí pro všechny větve.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ed439bf165e1a294"></a>
### `MealRestoreDecisionService.new`

**ID:** `SYMBOL-ed439bf165e1a294` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:121`

```dart
MealRestoreDecisionService({
    required Dio dio,
    required AppDatabase db,
    MealRestorePendingStore? store,
  })  : _dio = dio,
        _db = db,
        _store = store ?? SharedPrefsMealRestorePendingStore()
```

Propojí HTTP klienta, místní databázi a čekárnu.

**Vstupy, výsledek, účinky a meze:** Dio a AppDatabase jsou povinné; bez store použije SharedPrefsMealRestorePendingStore. Constructor síť ani seznam nečte. V produkci se služba registruje v dependency injection.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e11ba9dad976e6a3"></a>
### `MealRestoreDecisionService.changes`

**ID:** `SYMBOL-e11ba9dad976e6a3` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:135`

```dart
Stream<void> get changes
```

Zpřístupní oznámení, že UI má znovu načíst otázky.

**Vstupy, výsledek, účinky a meze:** Broadcast Stream\<void> nenese seznam ani výsledek trvalého zápisu. Odběratel katalogu reaguje novým čtením; minulá oznámení nejsou pro nového odběratele přehrávána.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-02a9592023258b0f"></a>
### `MealRestoreDecisionService.dispose`

**ID:** `SYMBOL-02a9592023258b0f` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:139`

```dart
void dispose()
```

Zavře proud změnových oznámení.

**Vstupy, výsledek, účinky a meze:** Nečeká na Future close a neruší rozběhlé HTTP nebo databázové operace. Pozdější volání služeb může ještě měnit úložiště, ale _emit již nic nepošle.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2fc1a7a1e21eb3e7"></a>
### `MealRestoreDecisionService.pending`

**ID:** `SYMBOL-2fc1a7a1e21eb3e7` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:143`

```dart
Future<List<PendingMealRestore>> pending()
```

Vrátí jen otázky k živým nepropojeným předlohám.

**Vstupy, výsledek, účinky a meze:** Načte čekárnu a postupně getById; zachová existující aktivní řádky s null serverId. Ostatní odstraní uložením kratšího seznamu. Název otázky zůstává původní a duplicity zachované. Při kterékoli výjimce včetně úklidového save vrátí prázdno, i když část živých položek našla; úklid neoznamuje streamem.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ea50ae97e14d1b63"></a>
### `MealRestoreDecisionService.pendingLocalIds`

**ID:** `SYMBOL-ea50ae97e14d1b63` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:166`

```dart
Future<Set<int>> pendingLocalIds()
```

Vrátí množinu ID, která má push přeskočit.

**Vstupy, výsledek, účinky a meze:** Čte přímo úložiště bez ověření existence, aktivity nebo serverId v DB. Duplicity sloučí do Set. Při chybě vrátí prázdnou množinu; neplatný záznam samo toto čtení neuklidí.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-497c52e250a816b7"></a>
### `MealRestoreDecisionService.pendingLocalIds.@map:1`

**ID:** `SYMBOL-497c52e250a816b7` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:173`

```dart
(e)
```

Vybere místní ID ze všech uložených otázek.

**Vstupy, výsledek, účinky a meze:** Nekontroluje serverId ani platnost řádku; následující toSet zajistí jedinečnost pro přeskočení při pushi.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a27383a59b6c0dcb"></a>
### `MealRestoreDecisionService.markPending`

**ID:** `SYMBOL-a27383a59b6c0dcb` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:180`

```dart
Future<void> markPending({
    required int localId,
    required int serverId,
    required String name,
  })
```

Odloží novou kolizi nebo aktualizuje první otázku stejného řádku.

**Vstupy, výsledek, účinky a meze:** Načte seznam, najde první shodné localId, nahradí/založí položku se serverId a názvem, uloží a oznámí změnu. Vyhozenou chybu jen loguje. Opakovaný stejný záznam znovu emituje; předchozí duplicity úplně neodstraní. Dva souběžné read-modify-write mohou přepsat jeden druhému novou položku.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1897cadafcc1feef"></a>
### `MealRestoreDecisionService.markPending.@indexWhere:1`

**ID:** `SYMBOL-1897cadafcc1feef` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:189`

```dart
(e)
```

Najde první otázku podle místního ID.

**Vstupy, výsledek, účinky a meze:** Porovnává pouze localId, nikoli účet, serverovou identitu nebo název. Vrací index používaný k nahrazení jedné položky.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c1c84f8a49328889"></a>
### `MealRestoreDecisionService.restore`

**ID:** `SYMBOL-c1c84f8a49328889` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:208`

```dart
Future<bool> restore(PendingMealRestore item)
```

Obnoví serverovou předlohu a propojí ji s místním řádkem.

**Vstupy, výsledek, účinky a meze:** PUT /api/v1/meals/{serverId} posílá pouze is_active:true. Jen odpověď 200 pokračuje k zápisu serverId/aktivity/místního času a odstranění otázky. DioException 404 odstraní otázku a vrátí true bez propojení, aby další push mohl založit nové jídlo. Jiná síťová chyba vrací false. DB zápis je mimo catch: může selhat po úspěšném serveru. Počet upravených řádků ani aktuální identita se nekontrolují; _remove chyby spolkne. Služba sama další sync nespouští.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ba8913ed79b239ad"></a>
### `MealRestoreDecisionService.keepDeleted`

**ID:** `SYMBOL-ba8913ed79b239ad` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:251`

```dart
Future<void> keepDeleted(PendingMealRestore item)
```

Odstraní čekající místní předlohu po výslovné volbě.

**Vstupy, výsledek, účinky a meze:** Zavolá hardDeleteMeal(localId), pak odstraní otázku. Před smazáním znovu nečte řádek: i mezitím upravený/propojený řádek je cílem stejného ID. DB chyba se šíří a úklid otázky se neprovede. Tato metoda sama nevolá server DELETE, fotografickou službu ani mazání jednotlivé konzumace.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5f723cc75a7d7e20"></a>
### `MealRestoreDecisionService._remove`

**ID:** `SYMBOL-5f723cc75a7d7e20` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:258`

```dart
Future<void> _remove(int localId)
```

Vyřadí všechny otázky stejného místního ID.

**Vstupy, výsledek, účinky a meze:** Načte, odfiltruje a uloží seznam včetně nezměněného. Chybu čtení/zápisu loguje a pohltí; _emit zavolá i po neúspěchu. Výsledné oznámení tedy neprokazuje vymazanou persistenci.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-332788802c33a437"></a>
### `MealRestoreDecisionService._remove.@where:1`

**ID:** `SYMBOL-332788802c33a437` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:261`

```dart
(e)
```

Zachová otázky ostatních místních řádků.

**Vstupy, výsledek, účinky a meze:** Všechny položky se shodným localId vypadnou bez ohledu na serverId. Nemění databázové řádky.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c931f1ab3ecdfde2"></a>
### `MealRestoreDecisionService._emit`

**ID:** `SYMBOL-c931f1ab3ecdfde2` · **Umístění:** `mobile/lib/core/services/meal_restore_decision_service.dart:269`

```dart
void _emit()
```

Oznámí změnu pouze do otevřeného proudu.

**Vstupy, výsledek, účinky a meze:** Přidá null do Stream\<void>, jestliže controller není zavřený. Bez zpětné vazby od UI a bez potvrzení ukládání.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart`

<a id="symbol-2cd3ed8fca46ba2a"></a>
### `VolbaRozdiluKatalogu`

**ID:** `SYMBOL-2cd3ed8fca46ba2a` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:23`

```dart
enum VolbaRozdiluKatalogu
```

Rozliší, který zdroj má u předlohy platit.

**Vstupy, výsledek, účinky a meze:** Telefon nebo server; odložení dialogu představuje null mimo enum. Volba není nastavení trvalé priority pro celý katalog.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4c82627c9986048b"></a>
### `popisPoleKatalogu`

**ID:** `SYMBOL-4c82627c9986048b` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:26`

```dart
String popisPoleKatalogu(String pole, AppLocalizations l10n)
```

Pojmenuje porovnávané pole pro uživatele.

**Vstupy, výsledek, účinky a meze:** Pět známých klíčů převádí na lokalizovaný název: název, sacharidy, porce, jednotka, oblíbené. Neznámý klíč vrátí doslova. Bez změny hodnot.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-357d053278d7204c"></a>
### `hodnotaPoleKatalogu`

**ID:** `SYMBOL-357d053278d7204c` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:36`

```dart
String hodnotaPoleKatalogu(
  String pole,
  Object? hodnota,
  AppLocalizations l10n,
)
```

Zformátuje jednu stranu rozdílu.

**Vstupy, výsledek, účinky a meze:** Null sacharidy jsou neznámé, jiné null pomlčka. Bool je Ano/Ne, celá čísla bez desetinné části, jiná čísla s čárkou; g přidává jen sacharidům. Jiný objekt převádí interpolací. Funkce nevaliduje klinickou vhodnost, rozsah ani konečnost vstupu.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-484c7fa552546fd6"></a>
### `radkyRozdiluKatalogu`

**ID:** `SYMBOL-484c7fa552546fd6` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:57`

```dart
List<String> radkyRozdiluKatalogu(
  RozdilKatalogu rozdil,
  AppLocalizations l10n,
)
```

Sestaví čitelné věty porovnání telefonu a serveru.

**Vstupy, výsledek, účinky a meze:** Projde aktuálně lisiciSePole ve stanoveném pořadí pěti klíčů a zkombinuje popisek s oběma hodnotami. Shodná pole nevypisuje; nepřidává energii, bílkoviny, tuky, vlákninu ani kategorii.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-76619b3a83c93379"></a>
### `zeptatSeNaRozdilyKatalogu`

**ID:** `SYMBOL-76619b3a83c93379` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:73`

```dart
Future<bool> zeptatSeNaRozdilyKatalogu(
  BuildContext context, {
  AppDatabase? db,
  int? jenJidlo,
})
```

Postupně vyžádá rozhodnutí k čekajícím rozdílům.

**Vstupy, výsledek, účinky a meze:** Volitelná DB nebo GetIt, volitelné omezení jenJidlo. Globální _ptamSe zabrání souběžným dialogům návratem false, požadavek nefrontuje. Načte rozdíly, před každým dialogem ověří mounted, null přeruší zbytek. Po volbě už mounted znovu neověří a aplikuje rozhodnutí. True znamená aspoň jeden místně vyřešený rozdíl. Finally uvolní zámek; výjimky se šíří. Po řádném konci s alespoň jednou volbou telefon spustí dostupný sync bez čekání. Výjimka pozdějšího dialogu tuto závěrečnou část přeskočí i po dřívějším zařazení změny.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="ui-c5b8dc63f9740ee7"></a>

**Místo otevření (dialog)** `UI-c5b8dc63f9740ee7` · `showDialog` · `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:93`: pro každý čekající rozdíl mezi telefonem a serverem otevře dialog „… — co platí?“ s rozpisem rozdílných polí a volbami „Rozhodnu později“, „Platí server“ a „Platí telefon“. Server nebo telefon rozdíl místně vyřeší a dotaz pokračuje dalším rozdílem; „Rozhodnu později“ nebo zavření zbytek přeruší beze změny.

<a id="symbol-6e8ab7dae8c7c0d9"></a>
### `zeptatSeNaRozdilyKatalogu.@builder:1`

**ID:** `SYMBOL-6e8ab7dae8c7c0d9` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:95`

```dart
(ctx)
```

Předá jeden snímek rozdílu dialogu.

**Vstupy, výsledek, účinky a meze:** Vytvoří KatalogRozdilDialog s konkrétním RozdilKatalogu. Snímek sám během otevřeného dialogu znovu nestahuje server.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-34f3824325f0a78d"></a>
### `zeptatSeNaRozdilyKatalogu.@then:1`

**ID:** `SYMBOL-34f3824325f0a78d` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:113`

```dart
(_)
```

Ukončí úspěšně dokončený sync bez další akce.

**Vstupy, výsledek, účinky a meze:** Návratová hodnota sync se zde nevyhodnocuje; žádné potvrzení všech odeslaných polí ani nová uživatelská hláška.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-22d83466b9ee1185"></a>
### `zeptatSeNaRozdilyKatalogu.@onError:1`

**ID:** `SYMBOL-22d83466b9ee1185` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:114`

```dart
(Object e)
```

Zapíše chybu následného sync jen do ladicího výpisu.

**Vstupy, výsledek, účinky a meze:** Zachytí chybu Future spuštěného bez čekání. Nemění už vrácené rozhodnuto ani nevrací vyřešený dialog.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f93131cbe0813f2a"></a>
### `KatalogRozdilDialog`

**ID:** `SYMBOL-f93131cbe0813f2a` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:121`

```dart
class KatalogRozdilDialog
```

Ukáže rozdílná pole jedné katalogové předlohy.

**Vstupy, výsledek, účinky a meze:** Bezstavový AlertDialog s názvem, vysvětlením a posuvným seznamem vět. Tři výsledky: odložit, server, telefon. Nenabízí slučování po jednotlivých polích.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-586e17819f017572"></a>
### `KatalogRozdilDialog.new`

**ID:** `SYMBOL-586e17819f017572` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:124`

```dart
const KatalogRozdilDialog({super.key, required this.rozdil})
```

Převezme podklady jednoho rozhodnutí.

**Vstupy, výsledek, účinky a meze:** Rozdil povinný, key volitelný. Constructor nic nemění v DB a neprovádí vlastní kontrolu stáří snímku.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-279e20e95c6d8760"></a>
### `KatalogRozdilDialog.build`

**ID:** `SYMBOL-279e20e95c6d8760` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:128`

```dart
Widget build(BuildContext context)
```

Sestaví obsah a tři rozhodovací tlačítka.

**Vstupy, výsledek, účinky a meze:** Lokalizace z context, řádky pomocí radkyRozdiluKatalogu; zvýrazněná volba telefon. Key dialogu a obou potvrzovacích tlačítek slouží UI ověření. Celý Flutter vizuální strom zde byl přečten, nikoli vykreslen.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5694fd36fcf2c451"></a>
### `KatalogRozdilDialog.build.@onPressed:1`

**ID:** `SYMBOL-5694fd36fcf2c451` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:154`

```dart
()
```

Odloží aktuální otázku zavřením bez výsledku.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(context) vrátí null; koordinátor přeruší další dialogy. Již dříve provedené volby ve stejné sérii se nevracejí zpět.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-15bb63aa20688a0f"></a>
### `KatalogRozdilDialog.build.@onPressed:2`

**ID:** `SYMBOL-15bb63aa20688a0f` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:159`

```dart
()
```

Vrátí koordinátoru volbu Platí server.

**Vstupy, výsledek, účinky a meze:** Navigator.pop s enum server sám ještě nemění DB; zápis uloženého serverového snímku provede navazující sync helper.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7c7f4dd9bc072cbd"></a>
### `KatalogRozdilDialog.build.@onPressed:3`

**ID:** `SYMBOL-7c7f4dd9bc072cbd` · **Umístění:** `mobile/lib/presentation/widgets/katalog_rozdil_dialog.dart:164`

```dart
()
```

Vrátí koordinátoru volbu Platí telefon.

**Vstupy, výsledek, účinky a meze:** Navigator.pop s enum telefon; následně se zařadí úprava předlohy do fronty. Toto zavření není potvrzením přijetí serverem.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/data/remote/sync_service.dart`

<a id="symbol-41fa824560bb57f1"></a>
### `RozdilKatalogu`

**ID:** `SYMBOL-41fa824560bb57f1` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:139`

```dart
class RozdilKatalogu
```

Propojí čekající záznam fronty se dvěma podobami předlohy.

**Vstupy, výsledek, účinky a meze:** QueueId identifikuje odložený konflikt, localMealId místní jídlo, nazev titulek. Telefon je aktuálně načtená mapa, server dříve odložená mapa; není to nový HTTP výsledek v okamžiku rozhodnutí.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-85b87f7d02b5f6ec"></a>
### `RozdilKatalogu.new`

**ID:** `SYMBOL-85b87f7d02b5f6ec` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:146`

```dart
const RozdilKatalogu({
    required this.queueId,
    required this.localMealId,
    required this.nazev,
    required this.telefon,
    required this.server,
  })
```

Složí snímek pro porovnání a navazující rozhodnutí.

**Vstupy, výsledek, účinky a meze:** Všech šest argumentů povinných. Mapy přebírá referencí bez obranné kopie, kontroly schématu nebo verze.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a2e8b554715429b0"></a>
### `RozdilKatalogu.lisiciSePole`

**ID:** `SYMBOL-a2e8b554715429b0` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:169`

```dart
List<String> get lisiciSePole
```

Znovu určí rozdílné klíče při každém čtení.

**Vstupy, výsledek, účinky a meze:** Deleguje rozdilnaPoleKatalogu(telefon,server). Není uložený fixní seznam: změna předané mapy změní i výsledek getteru.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d64324b714689488"></a>
### `SyncService.hodnotyJidlaKatalogu`

**ID:** `SYMBOL-d64324b714689488` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2053`

```dart
static Map<String, Object?> hodnotyJidlaKatalogu(MealsTableData m)
```

Připraví pět místních polí ke srovnání.

**Vstupy, výsledek, účinky a meze:** Z MealsTableData vrátí normalizovaný název, sacharidy g na výchozí porci, velikost porce, oříznutou jednotku a oblíbené. Ostatní živiny, zdroj, fotografie ani kategorie do této mapy nepatří.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5b000a1a38a725f4"></a>
### `SyncService.hodnotyJidlaZeServeru`

**ID:** `SYMBOL-5b000a1a38a725f4` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2063`

```dart
static Map<String, Object?> hodnotyJidlaZeServeru(Map<String, dynamic> s)
```

Připraví srovnatelnou mapu ze serverové odpovědi.

**Vstupy, výsledek, účinky a meze:** Stejných pět klíčů. Chybějící hodnoty: prázdný název, neznámé sacharidy, porce 1, jednotka ks, neoblíbené. Číselné hodnoty toDouble; přetypování nesprávného JSON typu může vyhodit chybu. Název/sacharidy normalizuje stejně jako telefon.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a7712dd8a8649dfa"></a>
### `SyncService._normalizovatNazev`

**ID:** `SYMBOL-a7712dd8a8649dfa` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2078`

```dart
static String _normalizovatNazev(String n)
```

Odstraní technické rozdíly názvu před srovnáním.

**Vstupy, výsledek, účinky a meze:** Nahradí doslovné &amp; za & a ořízne okolní mezery. Nemění velikost písmen, vnitřní mezery ani diakritiku; není serverovým klíčem deduplikace jídla.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c4a1e9b765821443"></a>
### `SyncService._normalizovatSacharidy`

**ID:** `SYMBOL-c4a1e9b765821443` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2088`

```dart
static double? _normalizovatSacharidy(double? g)
```

Zachová rozdíl mezi neznámými sacharidy a známou nulou.

**Vstupy, výsledek, účinky a meze:** Null, NaN a záporné hodnoty vrátí jako null; nulu i kladné číslo ponechá. Kladné nekonečno zde také projde, takže tato funkce sama není úplným nutričním validátorem.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1f3f2585448325d7"></a>
### `SyncService.rozdilnaPoleKatalogu`

**ID:** `SYMBOL-1f3f2585448325d7` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2091`

```dart
static List<String> rozdilnaPoleKatalogu(
    Map<String, Object?> a,
    Map<String, Object?> b,
  )
```

Porovná pět katalogových polí s číselnou tolerancí.

**Vstupy, výsledek, účinky a meze:** Pořadí name,carbs_grams,default_portion_value,default_portion_unit,is_favorite. Dvě čísla se liší jen při abs(x-y)>1e-6; ostatní hodnoty podle !=, chybějící klíč je null. Null versus 0 je rozdíl. Další klíče ignoruje. Přímý NaN vstup není normalizován a numerická nerovnost nemusí rozdíl odhalit.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-88936874922a0326"></a>
### `SyncService.nacistRozdilyKatalogu`

**ID:** `SYMBOL-88936874922a0326` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2172`

```dart
static Future<List<RozdilKatalogu>> nacistRozdilyKatalogu(
    AppDatabase db, {
    int? jenJidlo,
  })
```

Načte otázky rozdílů a uklidí už neplatné záznamy.

**Vstupy, výsledek, účinky a meze:** Vybere meal_rozdil vzestupně podle createdAt bez limitu. Volitelné jenJidlo se aplikuje před úklidem. Pro každou položku načte živé jídlo a mapu ze serverového JSON uloženého v lastError. Neexistující/neaktivní řádek, neplatnou mapu nebo shodných pět polí odstraní z fronty. Prázdná mapa je syntakticky platná. Vrací aktuální telefon a starší serverový snímek; DB chyby se šíří. I čtení může provádět úklidové zápisy.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1184cddb4b09ab1f"></a>
### `SyncService.nacistRozdilyKatalogu.@where:1`

**ID:** `SYMBOL-1184cddb4b09ab1f` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2179`

```dart
(t)
```

Vybere zvláštní typ fronty pro ruční rozhodnutí.

**Vstupy, výsledek, účinky a meze:** Predikát entityType==meal_rozdil; nevybírá obyčejné update/pending položky katalogu.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2bdce75cfbbc1339"></a>
### `SyncService.nacistRozdilyKatalogu.@callback:1`

**ID:** `SYMBOL-2bdce75cfbbc1339` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2180`

```dart
(t)
```

Určí pořadí dotazů od nejstaršího odložení.

**Vstupy, výsledek, účinky a meze:** OrderingTerm.asc(createdAt), bez druhého klíče pro stejný čas. Nosič ověřil předaný výraz, nikoli fyzický SQL plán.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1c6da5607f80a659"></a>
### `SyncService.vyresitRozdilKatalogu`

**ID:** `SYMBOL-1c6da5607f80a659` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2216`

```dart
static Future<void> vyresitRozdilKatalogu(
    AppDatabase db,
    RozdilKatalogu rozdil, {
    required bool platiTelefon,
  })
```

Převede volbu na místní přepis nebo odesílací frontu.

**Vstupy, výsledek, účinky a meze:** Telefon deleguje zaraditUpravuJidlaKatalogu a nemění přímo pole předlohy. Server v transakci odstraní konkrétní queueId a zapíše pět polí uložené mapy plus updatedAtLocal. Neprovádí nové HTTP čtení, kontrolu změněné předlohy/generace ani počtu aktualizací. Vyhozené chyby se šíří. Skutečné transakční vrácení Drift nebylo v RAM nosiči napodobeno.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-6d7cff4683f3db1e"></a>
### `SyncService.vyresitRozdilKatalogu.@transaction:1`

**ID:** `SYMBOL-6d7cff4683f3db1e` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2229`

```dart
()
```

Sloučí odstranění konfliktu a přijetí serverových hodnot do DB transakce.

**Vstupy, výsledek, účinky a meze:** Name při absenci vezme rozdil.nazev, sacharidy null, porce 1, jednotka ks, oblíbené false; zapíše všech pět polí, ne jen viditelné rozdíly. Ostatní výživa a kategorie zůstávají mimo tento companion. Starší snímek může přepsat novější místní editaci; nezařazuje další sync. Atomicita je vlastností skutečné DB, nikoli testovací náhrady callbacku.

**Souvislosti:** [Rozhodování o katalogu](../../technika/katalog-rozhodnuti.md), [obrazovka katalogu](../../technika/katalog-obrazovka.md), [fronta](../../technika/zmeny-u5-katalog.md), [návod](../../uzivatel/katalog-jidel.md) a [vydání](../../zmeny/vydani.md).

**Platnost dotčeného zdroje:** `mobile/lib/data/remote/sync_service.dart` — celý rozdíl ověřen 22. října 2026. Mění se pouze vymezené texty vykání, pravidla zůstávají shodná. Předchozí rozsah ověření se zachovává. [Nové cílené kontroly](../../vyvoj/overeni-dokumentace.md#overeni-mobilni-texty-20261022).
