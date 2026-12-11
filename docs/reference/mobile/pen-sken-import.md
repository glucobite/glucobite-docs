# Reference importu paměti pera a kolizí klíčů

[Celá obsluha skenu](pen-sken.md) · [Průchod](../../technika/nfc-sken-a-import.md) · [Návod](../../uzivatel/inzulin-a-pera.md)

Tato část obsahuje 13 z celkových 112 definic obsluhy skenu. Dalších třináct definic dvojího zápisu má vlastní dříve dokončenou referenci. Původní vybraná logika byla vykonána v sadě 62 kontrol s RAM okolím; Flutter panel, NFC, SQL a skutečná síť zůstávají mimo tuto exekuci.

## Modul `mobile/lib/presentation/utils/pen_scan_helper.dart`

<a id="symbol-8c4be6a59a36d9e6"></a>
### `PenScanImportResult`

**ID:** `SYMBOL-8c4be6a59a36d9e6` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1535`

```dart
class PenScanImportResult
```

Přenáší počty importu a skutečně vložené dávky do navazujících služeb.

**Vstupy, výsledek, účinky a meze:** newCount,dupCount,inserted,suspectedPrimeCount. Inserted obsahují případně změněný idempotencyKey, nikoli původní kolidující klíč; neočekává se stejná délka jako celý raw sken po M16 zastavení.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-9ace9edee8210cc0"></a>
### `PenScanImportResult.new`

**ID:** `SYMBOL-9ace9edee8210cc0` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1537`

```dart
const PenScanImportResult({
    required this.newCount,
    required this.dupCount,
    required this.inserted,
    required this.suspectedPrimeCount,
  })
```

Uloží čtyři povinné části výsledku importu.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez kopírování seznamu, kontroly počtů či vlastních účinků. Producentem konzistentních hodnot je importPenScanDoses.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-31282815a0b391de"></a>
### `PenScanImportResult.showPrimeHint`

**ID:** `SYMBOL-31282815a0b391de` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1558`

```dart
bool get showPrimeHint
```

Určí, zda nabídnout vysvětlení možné dvojice prostřiku a dávky.

**Vstupy, výsledek, účinky a meze:** suspectedPrimeCount>0; samotný počet nevytváří ani nemaže dávku. Orchestrace může upozornění skrýt, pokud už vznikla automatická označení.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-a41113af9e02741a"></a>
### `_samePenRecord`

**ID:** `SYMBOL-a41113af9e02741a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1563`

```dart
bool _samePenRecord(
  InsulinDose dose, {
  required String? penSerial,
  required double amount,
})
```

Porovná sérii a přesné množství dvou známých záznamů; typ inzulinu neporovnává.

**Vstupy, výsledek, účinky a meze:** Parametr penSerial musí být nenull, potom rovnost s dose.penSerial a amount. Typ inzulinu se od K-RUN-1 (`534d2f78a`, 29. 10. 2026; je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)) neporovnává: stejné pero a stejné množství se berou jako tatáž fyzická dávka i po přepnutí typu pera. Prázdný serial může při stejné prázdné hodnotě projít; čas řeší volající. Neověřuje typ, podtyp, skutečné podání, finiteness nebo účet.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-efbf6655a7d1cff4"></a>
### `_absDiff`

**ID:** `SYMBOL-efbf6655a7d1cff4` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1575`

```dart
Duration _absDiff(DateTime a, DateTime b)
```

Vrátí absolutní Duration mezi dvěma okamžiky.

**Vstupy, výsledek, účinky a meze:** a.difference(b).abs bez účinků; použije se pro řazení kandidátů, rezervaci a 90s upozornění.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-4e61bf57c167845d"></a>
### `importPenScanDoses`

**ID:** `SYMBOL-4e61bf57c167845d` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1577`

```dart
Future<PenScanImportResult> importPenScanDoses({
  required InsulinDoseDao dao,
  required List<InsulinDose> doses,
  required int userId,
  int? pendingSuggestionId,
})
```

Deduplikuje jeden sken vůči dřívější DB a zachová rozdílné události téhož skenu.

**Vstupy, výsledek, účinky a meze:** Kopii dávek seřadí od nejnovější. Pro každou vezme byKey (i mimo časové okno) a podle serialu další řádky stejného pera a množství v ±90s; typ inzulinu se od K-RUN-1 neporovnává a spárovaný starší řádek si ponechá svůj původní typ (nepřepisuje se). Před vyřazením zaznamená existenci aktivního neprostřikového staršího dvojčete. Vyřadí ID vložená nyní a již claimed; seřadí podle vzdálenosti, nechá kandidáta dosud nezpracované dávce s přísně menší vzdáleností. Shoda→dupCount a po 5duplikátechzařadou break. Jinak vloží nový pending řádek s UUID, userId, známým množstvím a případně volným klíčem; jídelní ID dá jen první nové rapid. Nově vložené se navzájem nededuplikují. Nakonec spočítá podezřelá dvojčata a await bezpečné připomínky každé vložené dávky. Bez transakce celého cyklu, bez validace kladnosti/konečnosti či účtu ve helperu. DAO chyba se propaguje a může ponechat část importu před připomínkami; síť, náplň a autoPrime jsou mimo tuto funkci.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-2fce87c8c9dec6fc"></a>
### `importPenScanDoses.@sort:1`

**ID:** `SYMBOL-2fce87c8c9dec6fc` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1588`

```dart
(a, b)
```

Seřadí kopii vstupu od nejnovějšího času.

**Vstupy, výsledek, účinky a meze:** b.timestamp.compareTo(a.timestamp), bez druhého tie-breakeru. Vstupní seznam nepřeskupí; řazení určí jídelní ID i M16 stop.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-d0412f695c8680e0"></a>
### `importPenScanDoses.@any:1`

**ID:** `SYMBOL-d0412f695c8680e0` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1620`

```dart
(c)
```

Zabrání dvojímu přidání stejného DB kandidáta.

**Vstupy, výsledek, účinky a meze:** Kontroluje localId mezi candidates z byKey a okolního časového dotazu. Nejde o deduplikaci vstupních dávek.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-2dd9ec54ce4aa55e"></a>
### `importPenScanDoses.@any:2`

**ID:** `SYMBOL-2dd9ec54ce4aa55e` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1626`

```dart
(r)
```

Zaznamená, zda nová událost má aktivní dvojče ze staršího skenu.

**Vstupy, výsledek, účinky a meze:** Vyloučí insertedIds,isDeleted,isPrime a vyžaduje shodné pero a množství; typ od K-RUN-1 neporovnává. Nevyřazuje ještě claimed a u byKey samostatně neověřuje 90s; příznak se používá až pro popisek nové dávky.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-67d54ad5d185e75a"></a>
### `importPenScanDoses.@removeWhere:1`

**ID:** `SYMBOL-67d54ad5d185e75a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1635`

```dart
(r)
```

Vyřadí kandidáty použité v aktuálním importu.

**Vstupy, výsledek, účinky a meze:** insertedIds nebo claimedIds. Smazání/prostřik zde nejsou filtrem: podle konkrétní DAO cesty může dřívější tombstone zabránit oživení re-skenem.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-f8bc34a8ca374ce8"></a>
### `importPenScanDoses.@sort:2`

**ID:** `SYMBOL-f8bc34a8ca374ce8` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1639`

```dart
(a, b)
```

Upřednostní časově nejbližší dřívější DB řádek.

**Vstupy, výsledek, účinky a meze:** Porovná _absDiff od aktuální dávky. Rovnost nemá druhý rozlišovač; žádné globální optimální párování.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-b3716d67e3b2fae4"></a>
### `importPenScanDoses.@any:3`

**ID:** `SYMBOL-b3716d67e3b2fae4` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1650`

```dart
(o)
```

Rezervuje kandidáta pro bližší dosud nezpracovanou dávku.

**Vstupy, výsledek, účinky a meze:** Na sorted.skip(i+1) požaduje _samePenRecord (stejné pero a množství, bez typu) a přísně menší vzdálenost od c. Rovnost vzdáleností nerezervuje; neověřuje, zda pro druhou dávku existuje jiný lepší kandidát.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-b9668554f6b39c7b"></a>
### `_nextFreePenKey`

**ID:** `SYMBOL-b9668554f6b39c7b` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1767`

```dart
Future<String> _nextFreePenKey(InsulinDoseDao dao, InsulinDose dose)
```

Najde rozlišující klíč dávky při kolizi původního klíče.

**Vstupy, výsledek, účinky a meze:** Zkouší occurrence 2..50 přes původní driverový idempotencyKeyFor; přeskočí původní klíč a ověří prázdné findByIdempotencyKey. Nenajde-li, vrátí nový UUID bez následné kontroly DB kolize. Bez zámku; cizí souběžný import může volný klíč mezitím obsadit.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

