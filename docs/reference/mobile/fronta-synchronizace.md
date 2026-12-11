# Fronta synchronizace a výslovné opakování

[Reference](../README.md) · [Vydání a platnost](../../zmeny/vydani.md)

Celý SyncQueueDao a výslovně vybrané celé symboly velkého SyncService. [Technický průchod](../../technika/fronta-a-opakovani.md) určuje rozsah všech čítačů. 102 kontrol Dartu má explicitní náhrady DAO/sítě; 33 kontrol vykonalo původní generované SQL nad RAM SQLite. SQL transakce a streamy Drift ani celý SyncService tím vykonány nejsou. Vlastník: mobilní synchronizace. Platnost: současné zdroje porovnané s [evidencí vydání](../../zmeny/vydani.md). Vybraných 20 těl SyncService zůstalo proti dřívějšímu snímku beze změny; nové helpery potvrzení mají [samostatnou referenci](katalog-potvrzeni-sync.md).

## `mobile/lib/data/local/dao/sync_queue_dao.dart` — celý modul

<a id="symbol-6af2e2e4d567b579"></a>

### `SyncQueueDao`

Identita `SYMBOL-6af2e2e4d567b579`.

```dart
class SyncQueueDao
```

Spravuje místní frontu operací, její pokusy, důvody čekání a výběry pro odesílání či upozornění.

**Účinky, chyby a čas:** Drift přístup do účtové AppDatabase; některé domény mají vlastní stavy mimo tuto tabulku. Práh pozastavení je 8 pokusů.

**Návaznosti a ověření:** Technický průchod vysvětluje různé počty odznaku, varování a výsledku. SQL zápisy částečně vykonány v RAM, watchers jen přečteny.

<a id="symbol-eabce92b4762e13c"></a>

### `SyncQueueDao.new`

Identita `SYMBOL-eabce92b4762e13c`.

```dart
SyncQueueDao(super.db)
```

Připojí DAO k předané databázi.

**Účinky, chyby a čas:** Vlastní konstruktor neprovádí migraci ani síť.

**Návaznosti a ověření:** Databáze a generovaný mixin dodávají tabulku a transakce.

<a id="symbol-bcfab0291628c4ab"></a>

### `SyncQueueDao.getPending`

Identita `SYMBOL-bcfab0291628c4ab`.

```dart
/// Vrátí nejstarší položky připravené k pushi.
  ///
  /// L-04: FILTRUJE „mrtvé" položky (`attempts >= maxSyncAttempts`) — ty už se
  /// neopakují (dead-letter). Navíc jednoduchý per-položkový backoff: položku,
  /// která nedávno selhala (`attempts > 0`), přeskočí, dokud neuplyne
  /// exponenciální okno od posledního pokusu ([_backoffWindow]). Backoff čte
  /// `last_attempt` z EXISTUJÍCÍHO sloupce (žádná schema změna).
  ///
  /// POZN.: filtr dead + backoff se dělá v Dartu AŽ po SQL selectu (řazeno dle
  /// `created_at`), takže `limit` platí na už-připravené položky, ne na syrové
  /// řádky — mrtvé/čekající položky tedy nikdy nevyplýtvají okno `limit`.
  Future<List<SyncQueueRow>> getPending({int limit = 50})
```

Načte všechny řádky pod prahem 8 podle stáří, přeskočí backoff a vrátí nejvýše limit připravených, výchozí 50.

**Účinky, chyby a čas:** SQL filtruje dead-letter před čtením, Dart filtruje backoff až následně. Limit není ověřen: při nule může vrátit první připravený řádek. Nevytváří další pokus.

**Návaznosti a ověření:** Používá běžné odesílání, ne úplný diagnostický výpis. Čas se zachytí jednou na začátku.

<a id="symbol-0fbda14a77b87ada"></a>

### `SyncQueueDao.getPending.@where:1`

Identita `SYMBOL-0fbda14a77b87ada`.

```dart
(t)
```

Vybere attempts <8.

**Účinky, chyby a čas:** Čistá konstrukce SQL podmínky.

**Návaznosti a ověření:** Trvale odmítnuté řádky neodejdou jen spuštěním běžného sync.

<a id="symbol-92f9818be229a1f4"></a>

### `SyncQueueDao.getPending.@callback:1`

Identita `SYMBOL-92f9818be229a1f4`.

```dart
(t)
```

Určí vzestupné createdAt pro kandidáty pushe.

**Účinky, chyby a čas:** SQL řazení bez druhého klíče při shodném čase.

**Návaznosti a ověření:** Backoff se posuzuje v tomto pořadí.

<a id="symbol-067548768b55d852"></a>

### `SyncQueueDao.getAllQueued`

Identita `SYMBOL-067548768b55d852`.

```dart
/// Všechny položky ve frontě (VČETNĚ dead-letter i backoff), nejstarší první.
  ///
  /// Používá self-heal orphan-detekce v `SyncService._pushMealEvents`: musí
  /// vidět i mrtvé/čekající položky, jinak by je považovala za „nezařazené" a
  /// znovu je enqueovala (= duplikát + reset dead-letteru). NEpoužívat pro push.
  Future<List<SyncQueueRow>> getAllQueued({int limit = 500})
```

Vrátí nejstarší frontu včetně backoff a odmítnutých řádků, nejvýše limit, výchozí 500.

**Účinky, chyby a čas:** Pouze čtení, žádný filtr připravenosti. Omezený výřez nemusí obsahovat hledané ID.

**Návaznosti a ověření:** Self-heal a souhrn retry s explicitním limitem 2000; nepoužívat jako důkaz nepřítomnosti v celé tabulce.

<a id="symbol-cb0d3f79e3a0c840"></a>

### `SyncQueueDao.getAllQueued.@callback:1`

Identita `SYMBOL-cb0d3f79e3a0c840`.

```dart
(t)
```

Seřadí úplný výběr podle createdAt vzestupně.

**Účinky, chyby a čas:** SQL řazení bez dalšího ID.

**Návaznosti a ověření:** Limit se uplatní po řazení.

<a id="symbol-bcde3f5e2ad78c21"></a>

### `SyncQueueDao.watchPending`

Identita `SYMBOL-bcde3f5e2ad78c21`.

```dart
/// Živý stream „aktivní" fronty (bez dead-letter položek), pro UI odznak.
  /// Backoff se ZDE NEaplikuje — počet by jinak blikal podle časování.
  Stream<List<SyncQueueRow>> watchPending({int limit = 50})
```

Sleduje nejvýše 50 aktivních řádků, volitelně jiný limit; backoff neodečítá.

**Účinky, chyby a čas:** Reaktivní čtení, pod prahem 8. Počet odznaku není úplný počet celé fronty nad limitem.

**Návaznosti a ověření:** PendingSyncIndicator ukazuje délku tohoto výběru, nikoli aggregate COUNT.

<a id="symbol-a0cad0b1a4d42b6e"></a>

### `SyncQueueDao.watchPending.@where:1`

Identita `SYMBOL-a0cad0b1a4d42b6e`.

```dart
(t)
```

Omezí stream na attempts <8.

**Účinky, chyby a čas:** SQL filtr, ne kontrola časového backoffu.

**Návaznosti a ověření:** Odznak proto zůstává i během čekací pauzy.

<a id="symbol-c061024b7d8d4c70"></a>

### `SyncQueueDao.watchPending.@callback:1`

Identita `SYMBOL-c061024b7d8d4c70`.

```dart
(t)
```

Řadí aktivní stream od nejstarších.

**Účinky, chyby a čas:** SQL pořadí pro omezený seznam.

**Návaznosti a ověření:** Nevyjadřuje prioritu podle závažnosti chyby.

<a id="symbol-4c5167289df13330"></a>

### `SyncQueueDao.countDead`

Identita `SYMBOL-4c5167289df13330`.

```dart
/// L-04: počet dead-letter položek (attempts >= max) — „X položek vyžaduje
  /// pozornost". Napojeno na O-02 outcome + debug screen.
  Future<int> countDead()
```

Spočítá řádky attempts ≥8, při chybějící agregované hodnotě vrací nulu.

**Účinky, chyby a čas:** Jediný agregovaný čtecí dotaz; výjimky nezachytává.

**Návaznosti a ověření:** Diagnostika může na rozdíl od limitovaných seznamů znát úplný počet této kategorie.

<a id="symbol-6f679472688c7ef3"></a>

### `SyncQueueDao.watchDeadCount`

Identita `SYMBOL-6f679472688c7ef3`.

```dart
/// Živý stream počtu dead-letter položek (pro UI varování).
  Stream<int> watchDeadCount()
```

Reaktivně sleduje agregovaný počet pozastavených řádků.

**Účinky, chyby a čas:** Výstup Stream\<int>, bez síťového volání.

**Návaznosti a ověření:** Zápisy přes customUpdate deklarují změněnou tabulku, aby se stream obnovil.

<a id="symbol-07c9c1541a67954c"></a>

### `SyncQueueDao.watchDeadCount.@map:1`

Identita `SYMBOL-07c9c1541a67954c`.

```dart
(row)
```

Z agregovaného řádku přečte count, null nahradí nulou.

**Účinky, chyby a čas:** Čisté mapování dotazu.

**Návaznosti a ověření:** Nejde o převod chyby načtení na nulu; výjimku samotného streamu tím nechytá.

<a id="symbol-42e262a711cd5c94"></a>

### `SyncQueueDao.watchVyzadujePozornost`

Identita `SYMBOL-42e262a711cd5c94`.

```dart
/// ⭐ V2b-8 + O-V4O-2 (V5-Z1): položky, které vyžadují pozornost člověka —
  /// dead-letter (`attempts >= max`, např. rozdíl katalogu Q11 i),
  /// neodeslatelná vazba dávky) ⭐ a navíc položky, které čekají déle než
  /// [nejdeOdeslatPo] a poslední pokus selhal. [ted] = hodiny (testy).
  ///
  /// ⭐ V5-OPRAVY L4: „poslední pokus selhal" = `last_attempt` + `last_error`
  /// (úspěšná položka se z fronty maže), ⛔ ne `attempts > 0` — vazby dávek
  /// (M30, [zaznamenatPrechodnouChybu]) záměrně drží `attempts = 0` a jinak
  /// by se jako „nejde odeslat" nikdy neukázaly.
  /// ⚠️ V5-OPRAVY L3: `hranice` se počítá při ZALOŽENÍ streamu ⇒ dlouho
  /// otevřená obrazovka musí stream občas založit znovu
  /// (`SyncPozornostIkona` — časovač + návrat appky do popředí).
  ///
  /// ⭐ U2-2 (7. 10. 2026): navíc záměr vazby dávky k jídlu, který čeká
  /// déle než [vazbaKriciPo] (2 h) — bez ohledu na `last_error` (čekání
  /// na serverové id dřív žádnou chybu nezapsalo a viselo potichu).
  Stream<List<SyncQueueRow>> watchVyzadujePozornost({DateTime? ted})
```

Vybere pozastavené řádky, přes sedm dní chybující řádky nebo záměry vazby starší než dvě hodiny; nejstarších nejvýše 500.

**Účinky, chyby a čas:** Časové hranice jsou pevné při založení streamu; stáří používá createdAt. Dvě hodiny i sedm dní jsou přísně překročeny, rovnost nestačí.

**Návaznosti a ověření:** UI stream obnovuje po 15 minutách a při návratu do popředí. Věk vazby nevyžaduje lastError ani lastAttempt.

<a id="symbol-17e464a9563a20c6"></a>

### `SyncQueueDao.watchVyzadujePozornost.@where:1`

Identita `SYMBOL-17e464a9563a20c6`.

```dart
(t)
```

Složí OR tří důvodů pozornosti: attempts≥8; lastAttempt a lastError neprázdné plus stáří; insulin_link plus stáří.

**Účinky, chyby a čas:** SQL logika nezdvojuje řádek splňující několik větví. Prázdný řetězec je stále non-null.

**Návaznosti a ověření:** Samotný klasifikátor SyncPozornost.z už stáří znovu neověřuje.

<a id="symbol-c382ccf27ccd4d5c"></a>

### `SyncQueueDao.watchVyzadujePozornost.@callback:1`

Identita `SYMBOL-c382ccf27ccd4d5c`.

```dart
(t)
```

Řadí upozornění vzestupně podle vytvoření.

**Účinky, chyby a čas:** SQL pořadí určuje, které položky limit zobrazí první.

**Návaznosti a ověření:** Není to řazení podle posledního pokusu.

<a id="symbol-2cc810e8cad7cb17"></a>

### `SyncQueueDao.getDead`

Identita `SYMBOL-2cc810e8cad7cb17`.

```dart
/// Dead-letter položky (attempts >= max) pro diagnostiku / ruční řešení.
  Future<List<SyncQueueRow>> getDead({int limit = 100})
```

Vrátí nejstarší pozastavené řádky, výchozí limit 100.

**Účinky, chyby a čas:** Čtení pro diagnostiku, zachovává obsah a důvod.

**Návaznosti a ověření:** Opakovaný pokus musí explicitně změnit attempts nebo uživatel záznam opraví.

<a id="symbol-59ba30070082b419"></a>

### `SyncQueueDao.getDead.@where:1`

Identita `SYMBOL-59ba30070082b419`.

```dart
(t)
```

Vybere attempts ≥8.

**Účinky, chyby a čas:** SQL podmínka.

**Návaznosti a ověření:** Opačná k běžnému výběru getPending.

<a id="symbol-f1563208cd014997"></a>

### `SyncQueueDao.getDead.@callback:1`

Identita `SYMBOL-f1563208cd014997`.

```dart
(t)
```

Určí nejstarší pořadí pozastavených položek.

**Účinky, chyby a čas:** SQL řazení před limitem.

**Návaznosti a ověření:** Neurčuje důvod odmítnutí.

<a id="symbol-adfeca99a8f1d95f"></a>

### `SyncQueueDao.enqueue`

Identita `SYMBOL-adfeca99a8f1d95f`.

```dart
Future<int> enqueue({
    required String entityType,
    required String entityLocalUuid,
    required String operation,
  })
```

Vloží typ entity, její místní UUID, operaci a aktuální čas vytvoření.

**Účinky, chyby a čas:** Zápis vrací ID řádku. Neobsahuje vlastní deduplikaci ani ověření existence cílové entity.

**Návaznosti a ověření:** Doménoví volající řeší nahrazení staršího záměru a transakční vazby.

<a id="symbol-67d0735a8f0f0579"></a>

### `SyncQueueDao.markAttempt`

Identita `SYMBOL-67d0735a8f0f0579`.

```dart
/// Neklasifikovaná chyba (např. 403, 409 mimo duplicitu, 2xx bez těla):
  /// inkrementuj `attempts` + zaznamenej čas a chybu. Po [maxSyncAttempts]
  /// inkrementech položka spadne do dead-letter (vyfiltruje ji [getPending]).
  /// ⭐ M65 (V4-F1): VÝPADEK (síť, timeout, 5xx) sem ⛔ nepatří — ten jde přes
  /// [zaznamenatVypadek], který položku z fronty nikdy nevyřadí.
  ///
  /// POZOR: `last_attempt` je Drift `DateTimeColumn` → Drift ji (bez
  /// `storeDateTimeAsText`) ukládá jako UNIX čas v SEKUNDÁCH. Píšeme proto
  /// `~/ 1000`, aby raw UPDATE souhlasil s Drift kodekem a `last_attempt` šla
  /// zpětně přečíst pro backoff (dřív se psaly milisekundy → nekonzistence).
  ///
  /// ⭐ V5-OPRAVY L3: všechny raw UPDATE fronty jdou přes `customUpdate`
  /// s `updates: {syncQueueTable}` — ⛔ ne `customStatement`, který Drift
  /// streamům NEohlásí (ikona „vyžaduje pozornost" / odznak fronty by se
  /// po selhání položky neobnovily, dokud nepřibude jiná položka).
  Future<void> markAttempt({
    required int id,
    String? error,
  })
```

Přičte jeden pokus a uloží čas v unixových sekundách i nullable chybu.

**Účinky, chyby a čas:** Raw SQL s deklarovanou změnou tabulky. Nemá strop ani filtr starého počtu; osm a více vypadne z běžného výběru.

**Návaznosti a ověření:** Pro neklasifikované chyby; výpadky mají vlastní helper. Původní SQL vykonáno v RAM.

<a id="symbol-658753406e5eb894"></a>

### `SyncQueueDao.zaznamenatPrechodnouChybu`

Identita `SYMBOL-658753406e5eb894`.

```dart
/// V2b-OPRAVY (revize V2b, vazby dávek): PŘECHODNÁ chyba, která se
  /// ⛔ NEpočítá do [maxSyncAttempts] — zapíše jen čas a chybu (diagnostika),
  /// `attempts` zůstává. Pro záměry, které nesmí výpadek serveru zahodit
  /// (ruční vazba dávka ↔ jídlo, M30). Dead-letter jen [markDeadLetter].
  Future<void> zaznamenatPrechodnouChybu({
    required int id,
    String? error,
  })
```

Uloží čas a chybu bez změny attempts.

**Účinky, chyby a čas:** Zápis nemá filtr na dead-letter; nulové attempts neaktivují backoff pomocníka.

**Návaznosti a ověření:** Používá trvalé záměry vazeb, které nesmí výpadek sám vyřadit. Dlouhé čekání zviditelní samostatný stream.

<a id="symbol-3a536dabef915952"></a>

### `SyncQueueDao.zaznamenatVypadek`

Identita `SYMBOL-3a536dabef915952`.

```dart
/// ⭐ M65 (V4-F1, audit 2026-09-23): VÝPADEK (síť, timeout, 5xx,
  /// 401/408/429 — [SyncService.jePrechodnaChybaVazby]) ⛔ nesmí položku
  /// vyřadit z fronty jen proto, že trval dlouho.
  ///
  /// Dřív šel výpadek přes [markAttempt]: 3 pokusy za sync × 3 syncy = 9
  /// ⇒ položka natrvalo v dead-letter, i když ji server po návratu přijme
  /// (jídlo v telefonu je, na serveru a v dohledu chybí, appka hlásí
  /// „synchronizováno").
  ///
  /// Teď se `attempts` dál zvyšuje (roste backoff — [_backoffWindow]), ale
  /// zastaví se na `maxSyncAttempts - 1` ⇒ položka zůstává v [getPending]
  /// a zkouší se nejvýš jednou za ~16 min, dokud server nepřijme nebo trvale
  /// neodmítne ([markDeadLetter]). Podmínka `attempts < max` v UPDATE
  /// zaručí, že opožděná chyba ⛔ nepřepíše už zapsaný dead-letter.
  /// Bez nového sloupce, bez migrace.
  Future<void> zaznamenatVypadek({
    required int id,
    String? error,
  })
```

Zvýší attempts nejvýše na 7 a zaznamená čas/chybu pouze u dosud aktivního řádku.

**Účinky, chyby a čas:** Podmínka attempts<8 chrání již pozastavený stav před opožděnou chybou. Čas v sekundách.

**Návaznosti a ověření:** U běžné fronty zachovává neomezené opakování výpadku s maximálním dosažitelným backoffem 16 minut.

<a id="symbol-f3b4920d82379e54"></a>

### `SyncQueueDao.vratitObetiVypadku`

Identita `SYMBOL-f3b4920d82379e54`.

```dart
/// ⭐ M65 (V4-F1): jednorázové (a idempotentní) vrácení položek, které do
  /// dead-letter dostal JEN výpadek — starší verze appky počítala i výpadek
  /// do [maxSyncAttempts]. Poznají se podle `last_error`, který zapsal
  /// přechodný [markAttempt]: `DioExceptionType.<bez odpovědi>` nebo
  /// `DioExceptionType.badResponse` s kódem 5xx / 401 / 408 / 429.
  /// ⛔ Trvalé chyby (`HTTP 4xx (permanent)`, rozdíly katalogu, neodeslatelná
  /// pole…) mají jiný text a zůstávají, kde jsou. [vynechatTypy] = typy
  /// fronty s vlastním pravidlem (vazby dávek, rozdíly katalogu).
  /// Vrací počet vrácených položek.
  Future<int> vratitObetiVypadku({
    List<String> vynechatTypy = const [],
  })
```

Vrátí dříve pozastavené řádky s rozpoznaným Dio výpadkem na attempts=7; volitelně vynechá typy.

**Účinky, chyby a čas:** SQL LIKE rozeznává konkrétní texty timeoutů/sítě a kódy 5xx/401/408/429. Čas a chyba zůstávají. Vzory kódů očekávají mezeru za číslem; obecné HTTP texty ani jiné 4xx neodpovídají.

**Návaznosti a ověření:** Kompatibilní oprava starého chování, odlišná od výslovného retry. Původní dynamické SQL včetně vynechaných typů vykonáno v RAM.

<a id="symbol-5d374e3fb8253a5c"></a>

### `SyncQueueDao.markDeadLetter`

Identita `SYMBOL-5d374e3fb8253a5c`.

```dart
/// L-04: TRVALÁ chyba (permanent 4xx — 400/404/422): rovnou dead-letter.
  /// Nastaví `attempts = maxSyncAttempts`, takže položka okamžitě vypadne z
  /// [getPending] a přestane se opakovat (žádné další retry). 409 (duplikát)
  /// řeší `SyncService._pushWithRetry` vlastní cestou (onDuplicate).
  Future<void> markDeadLetter({
    required int id,
    String? error,
  })
```

Nastaví attempts=8, čas a konkrétní důvod odmítnutí.

**Účinky, chyby a čas:** Řádek zůstává v tabulce; nemění jeho obsah ani nemaže doménový záznam.

**Návaznosti a ověření:** Trvalé 400/404/422 a doménové blokace. Obnovení je samostatná akce.

<a id="symbol-f86352907ed02205"></a>

### `SyncQueueDao.vratitDeadLetterDoFronty`

Identita `SYMBOL-f86352907ed02205`.

```dart
/// ⭐ U2-2 (7. 10. 2026): VÝSLOVNÉ „Zkusit odeslat znovu" uživatele —
  /// dead-letter položky (`attempts >= max`) se vrátí do fronty
  /// (`attempts = 0`, `last_attempt = NULL` ⇒ bez backoffu, další sync je
  /// zkusí hned). Dřív tlačítko jen spustilo sync a [getPending] je dál
  /// vynechával ⇒ „nic se nestalo". `last_error` zůstává (diagnostika,
  /// přepíše ho další pokus). ⛔ Nic se nemaže. [vynechatTypy] = typy, které
  /// čekají na ROZHODNUTÍ uživatele (rozdíl katalogu Q11 i)), ne na pokus.
  /// Vrací id vrácených položek.
  Future<List<int>> vratitDeadLetterDoFronty({
    List<String> vynechatTypy = const [],
  })
```

V transakci vybere pozastavené řádky mimo vynechané typy, vynuluje attempts/lastAttempt a vrátí jejich ID.

**Účinky, chyby a čas:** LastError zůstává, obsah se nemění. Prázdný výběr bez UPDATE. Výjimky propouští. V tomto ověření vykonána SQL aktualizační část, nikoli Drift transakce/výběr.

**Návaznosti a ověření:** Výslovné tlačítko retry vynechává meal_rozdil, který potřebuje rozhodnutí o katalogu.

<a id="symbol-191c367a23b5e2af"></a>

### `SyncQueueDao.vratitDeadLetterDoFronty.@transaction:1`

Identita `SYMBOL-191c367a23b5e2af`.

```dart
()
```

Uzavírá čtení ID a jejich reset do databázové transakce.

**Účinky, chyby a čas:** Atomicita se vztahuje na tento reset, nikoli následný síťový sync.

**Návaznosti a ověření:** Při chybě následujícího síťového kroku již vrácené položky zůstávají aktivní.

<a id="symbol-cf748ae30648b63c"></a>

### `SyncQueueDao.vratitDeadLetterDoFronty.@transaction:1.@where:1`

Identita `SYMBOL-cf748ae30648b63c`.

```dart
(t)
```

Vybere attempts≥8 a při neprázdném seznamu současně typ mimo vynechatTypy.

**Účinky, chyby a čas:** SQL podmínka; bez seznamu neaplikuje omezení entity.

**Návaznosti a ověření:** Katalogové rozdíly volající explicitně vynechá.

<a id="symbol-de0f0be14e6428ad"></a>

### `SyncQueueDao.vratitDeadLetterDoFronty.@transaction:1.@map:1`

Identita `SYMBOL-de0f0be14e6428ad`.

```dart
(r)
```

Převede vybrané řádky na ID pro UPDATE a návrat.

**Účinky, chyby a čas:** Čisté mapování, neobsahuje nový doménový identifikátor.

**Návaznosti a ověření:** Retry tato ID sleduje v následném souhrnu.

<a id="symbol-d723b2b2290301e3"></a>

### `SyncQueueDao.vratitPolozkuDoFronty`

Identita `SYMBOL-d723b2b2290301e3`.

```dart
/// ⭐ U2-2: uživatel záznam znovu uložil (oprava v historii) ⇒ jeho
  /// trvale odmítnutá položka [entityType] / [entityLocalUuid] dostane novou
  /// šanci (`attempts = 0`). Jen dead-letter řádky; vrací počet vrácených.
  Future<int> vratitPolozkuDoFronty({
    required String entityType,
    required String entityLocalUuid,
  })
```

Obnoví jen pozastavené položky shodného typu a místního UUID.

**Účinky, chyby a čas:** Nastaví attempts=0,lastAttempt=null, zachová chybu. Může zasáhnout více shodných řádků; vrací počet změn.

**Návaznosti a ověření:** Oprava dosud serveru neznámého jídla v Deníku; SQL ověřeno včetně ochrany jiného typu/UUID.

<a id="symbol-9c7eaaf9fbb92bfb"></a>

### `SyncQueueDao.zapsatDuvodCekani`

Identita `SYMBOL-9c7eaaf9fbb92bfb`.

```dart
/// ⭐ U2-2: důvod, proč položka (záměr vazby) zatím neodešla —
  /// strojový kód (`SyncService.duvodCeka…`), panel ho přeloží lidsky.
  /// ⛔ Nepočítá se do pokusů, nemění `last_attempt` (backoff) a zapisuje se
  /// jen při změně (ať každý sync zbytečně nepřepočítává streamy UI).
  /// Dead-letter řádek nemění (nese důvod odmítnutí).
  Future<int> zapsatDuvodCekani({
    required int id,
    required String duvod,
  })
```

Změní lastError na důvod čekání u aktivního řádku pouze při skutečné změně textu.

**Účinky, chyby a čas:** Nezvýší pokusy ani neposune lastAttempt. Pozastavený řádek chrání jeho původní důvod.

**Návaznosti a ověření:** Pravidelný sync tím nezpůsobuje zbytečnou obnovu streamu při stejném důvodu.

<a id="symbol-c7cebfdd9c005cd6"></a>

### `SyncQueueDao.deleteById`

Identita `SYMBOL-c7cebfdd9c005cd6`.

```dart
Future<int> deleteById(int id)
```

Odstraní položku fronty podle jejího ID a vrátí počet změn.

**Účinky, chyby a čas:** Skutečný DELETE pouze frontového řádku, ne automaticky entity.

**Návaznosti a ověření:** Doménové potvrzení nebo zánik důvodu operace; oprávnění určuje účtová DB a volající.

<a id="symbol-caeb438eff1c2643"></a>

### `SyncQueueDao.deleteById.@where:1`

Identita `SYMBOL-caeb438eff1c2643`.

```dart
(t)
```

Vybere přesné ID fronty.

**Účinky, chyby a čas:** SQL predikát.

**Návaznosti a ověření:** Novější záměr s jiným ID tím není stejnou položkou.

<a id="symbol-ba2f26f7914cda9d"></a>

### `SyncQueueDao.deleteByEntity`

Identita `SYMBOL-ba2f26f7914cda9d`.

```dart
Future<int> deleteByEntity({
    required String entityType,
    required String entityLocalUuid,
  })
```

Odstraní všechny položky shodného typu a UUID.

**Účinky, chyby a čas:** DELETE může zahrnout aktivní i pozastavené operace, bez filtru attempts.

**Návaznosti a ověření:** Používá doménový úklid či nahrazení; není veřejným tlačítkem vše zahodit.

<a id="symbol-fa83e39d4600a615"></a>

### `SyncQueueDao.deleteByEntity.@where:1`

Identita `SYMBOL-fa83e39d4600a615`.

```dart
(t)
```

Vyžaduje současně typ i místní UUID.

**Účinky, chyby a čas:** SQL AND izoluje jiný typ se stejným UUID.

**Návaznosti a ověření:** Neověřuje obsah operation.

<a id="symbol-f80c875668edc33e"></a>

### `SyncQueueDao._isBackingOff`

Identita `SYMBOL-f80c875668edc33e`.

```dart
bool _isBackingOff(SyncQueueRow r, DateTime now)
```

Rozhodne o čekání podle attempts a posledního pokusu.

**Účinky, chyby a čas:** Attempts≤0, chybějící čas a čas≥now neblokují. Jinak čeká jen při rozdílu menším než okno; přesná hranice už dovolí pokus.

**Návaznosti a ověření:** Ochrana i pro staré chybné milisekundové časy dekódované do budoucnosti. Původní Dart vykonán.

<a id="symbol-42592608f903c4f7"></a>

### `SyncQueueDao._backoffWindow`

Identita `SYMBOL-42592608f903c4f7`.

```dart
Duration _backoffWindow(int attempts)
```

Vrátí 15·2^clamp(attempts−1,0,8) sekund, nanejvýše 3600.

**Účinky, chyby a čas:** Čisté pravidlo; dosažitelná živá hodnota attempts=7 dává 960 sekund. Vyšší přímé vstupy mají vlastní strop.

**Návaznosti a ověření:** Neřídí všechny doménové retry, například záměry s attempts=0 nečekají tímto helperem.

## `mobile/lib/data/remote/sync_service.dart` — vybrané symboly

<a id="symbol-e2e90360d058c938"></a>

### `StavOdeslaniZnovu`

Identita `SYMBOL-e2e90360d058c938`.

```dart
enum StavOdeslaniZnovu
```

Rozlišuje hotovo, běží, offline a chyba pro výslovný nový pokus.

**Účinky, chyby a čas:** Hotovo neznamená prázdnou frontu; čekající či blokované počty zůstávají vedle stavu.

**Návaznosti a ověření:** Lokalizovaný souhrn textVysledkuOdeslaniZnovu.

<a id="symbol-8cd755552480ac80"></a>

### `VysledekOdeslaniZnovu`

Identita `SYMBOL-8cd755552480ac80`.

```dart
class VysledekOdeslaniZnovu
```

Nese počet vrácených, odvozeně odeslaných, blokovaných a čekajících operací plus první důvody a chybu.

**Účinky, chyby a čas:** Datový nosič, ne potvrzení všech záznamů telefonu. Odesláno vychází z rozdílu ID fronty.

**Návaznosti a ověření:** Podrobný rozsah čítačů a limit 2000 vysvětluje technický průchod.

<a id="symbol-6ab19d06d182dec4"></a>

### `VysledekOdeslaniZnovu.new`

Identita `SYMBOL-6ab19d06d182dec4`.

```dart
const VysledekOdeslaniZnovu({
    required this.stav,
    this.vraceno = 0,
    this.odeslano = 0,
    this.blokovano = 0,
    this.duvodBlokace,
    this.ceka = 0,
    this.duvodCekani,
    this.chyba,
  })
```

Vyžaduje stav; čítače nastavuje výchozí na nulu a důvody/chybu na null.

**Účinky, chyby a čas:** Const konstruktor bez validace záporných počtů nebo konzistence stavu.

**Návaznosti a ověření:** Zpráva může nést počty i při chybě, ale chybový renderer je nevypisuje.

<a id="symbol-b5302d65ef50769c"></a>

### `SyncService._dohledatIdDavekProSmazani`

Identita `SYMBOL-b5302d65ef50769c`.

```dart
/// 🟠 V2a-OPRAVY: dohledá serverová id dávek podle `idempotency_key`
  /// stránkováním `GET /insulin/doses/?since=&limit=` (backend řadí
  /// vzestupně podle času, `since` je ostře „po"). Vrací `null`, když
  /// dohledání selhalo (síť / 5xx ⇒ zkusit příště). `uplny == true` =
  /// prošlo se celé okno až do současnosti (co v mapě není, server jako
  /// aktivní nemá).
  Future<({Map<String, int> nalezene, bool uplny})?>
      _dohledatIdDavekProSmazani(
    List<InsulinDoseRow> bezId,
    StringBuffer log,
  )
```

Stránkuje běžný seznam aktivních dávek od nejstaršího hledaného času minus osm dní a sestaví mapu idempotencyKey→ID.

**Účinky, chyby a čas:** GET, ne mazání. Kratší stránka znamená úplné okno; nalezení všech klíčů, stagnace či dosažení limitu vrací uplny=false. Od další stránky ubere od posledního času mikrosekundu. Dio výjimka vrací null, jiné tvarové chyby zde mohou uniknout.

**Návaznosti a ověření:** Sdílené pro tombstones a nové přiřazování; při tvorbě dokumentace celé tělo staticky přečteno, síťovou odpověď nahrazuje kontrolovaný adaptér.

<a id="symbol-2c50263b08bea1cf"></a>

### `SyncService._dohledatIdDavekProSmazani.@map:1`

Identita `SYMBOL-2c50263b08bea1cf`.

```dart
(t)
```

Vybere timestamp kandidátních dávek.

**Účinky, chyby a čas:** Čistá iterace.

**Návaznosti a ověření:** Prázdný vstup následný reduce nezvládne; volající poskytuje neprázdné kandidáty.

<a id="symbol-1d05befb751aa221"></a>

### `SyncService._dohledatIdDavekProSmazani.@reduce:1`

Identita `SYMBOL-1d05befb751aa221`.

```dart
(a, b)
```

Najde nejstarší čas kandidátů.

**Účinky, chyby a čas:** Čisté porovnání DateTime.

**Návaznosti a ověření:** Od tohoto času se po převodu do UTC odečte osmidenní rezerva.

<a id="symbol-1ece66fdd0c16714"></a>

### `SyncService._dohledatIdDavekProSmazani.@map:2`

Identita `SYMBOL-1ece66fdd0c16714`.

```dart
(t)
```

Vytvoří množinu hledaných idempotentních klíčů.

**Účinky, chyby a čas:** Čisté mapování a deduplikace množinou.

**Návaznosti a ověření:** Umožní ukončení při nalezení všech, i když okno nebylo celé přečtené.

<a id="symbol-e079e3ee1e821175"></a>

### `SyncService._pushVazbyDavek`

Identita `SYMBOL-e079e3ee1e821175`.

```dart
/// Odešle nevyřízené záměry vazby (`PATCH /insulin/doses/{id}/link`),
  /// jakmile mají dávka i jídlo serverové id. Server po změně vazby sám
  /// přestaví historii obou jídel (V2b-A2). Do té doby záměr čeká —
  /// ⛔ nic se nezahodí potichu.
  Future<int> _pushVazbyDavek(StringBuffer log)
```

Zpracuje aktivní záměry: dohledá chybějící ID, zaznamená čekání, blokuje smazané cílové jídlo a odešle PATCH link nebo odpárování.

**Účinky, chyby a čas:** Záměr chybějící/smazané dávky odstraní. Úspěch 200/204 uzavře frontu; výjimky 400/404/422 blokují, přechodné nezvyšují attempts, jiné zvyšují. Nečekané statusy bez výjimky jsou přechodné. Sleduje generaci účtu v průchodu a před potvrzením.

**Návaznosti a ověření:** Celý handler staticky přečten. Pouhé čekání na ID nastavuje domainOk, nikoli anyFailed; proto obecné dokončení sync neznamená, že odešla každá vazba.

<a id="symbol-fef011d2219f8b32"></a>

### `SyncService._pushVazbyDavek.@where:1`

Identita `SYMBOL-fef011d2219f8b32`.

```dart
(z)
```

Vybere záměry pod osmi pokusy.

**Účinky, chyby a čas:** Čistý filtr bez backoffového času.

**Návaznosti a ověření:** Záměr s dlouhým čekáním zůstává aktivní a má vlastní upozornění.

<a id="symbol-3b3424c5d35e42c1"></a>

### `SyncService._davkaCekaNaId`

Identita `SYMBOL-3b3424c5d35e42c1`.

```dart
/// Dávka „odeslaná, ale bez serverového id" (`synced` s `serverId`
  /// 0 / null) — jen ta se dohledává; neodeslaná (`pending*`) počká na push.
  static bool _davkaCekaNaId(InsulinDoseRow d)
```

Vybere nesmazanou dávku ve stavu synced se serverId null nebo ≤0.

**Účinky, chyby a čas:** Čistý predikát; pending/rejected neodesílá do dohledávání.

**Návaznosti a ověření:** Dohledání se týká chybějící identity již odeslaného záznamu, nikoli nového zaslání jeho obsahu.

<a id="symbol-508094769f26e86d"></a>

### `SyncService._duvodCekaniNaDavku`

Identita `SYMBOL-508094769f26e86d`.

```dart
String _duvodCekaniNaDavku(InsulinDoseRow d, Set<String> naServeruNeni)
```

Určí důvod v pořadí rejected, jiný stav než synced, prokázaná nepřítomnost v předané množině, jinak chybějící ID.

**Účinky, chyby a čas:** Čistá volba textového kódu, žádný zápis.

**Návaznosti a ověření:** Množina nepřítomných je jen výstup aktuálního dohledání, při throttlingu se neuchovává.

<a id="symbol-95e4a297791f4848"></a>

### `SyncService._duvodCekaniNaJidlo`

Identita `SYMBOL-95e4a297791f4848`.

```dart
Future<String> _duvodCekaniNaJidlo(String jidloUuid)
```

Načte frontu konkrétní události jídla a vrátí odmítnuto, pokud alespoň jedna položka má attempts≥8, jinak neodesláno.

**Účinky, chyby a čas:** Čtecí dotaz, výjimky propouští; neověřuje zde serverový stav jídla.

**Návaznosti a ověření:** Volá se, když cílové místní jídlo dosud nemá serverId. Zde staticky, nikoli vykonané SQL.

<a id="symbol-9bf3b7097f3b63cd"></a>

### `SyncService._duvodCekaniNaJidlo.@where:1`

Identita `SYMBOL-9bf3b7097f3b63cd`.

```dart
(t)
```

Vybere meal_event se zadaným místním UUID.

**Účinky, chyby a čas:** SQL AND dvou podmínek.

**Návaznosti a ověření:** Položka jiného typu není důkaz odmítnutí tohoto jídla.

<a id="symbol-3870d54167da16dc"></a>

### `SyncService._duvodCekaniNaJidlo.@any:1`

Identita `SYMBOL-3870d54167da16dc`.

```dart
(q)
```

Hledá alespoň jeden řádek attempts≥8.

**Účinky, chyby a čas:** Čistý boolean nad načteným seznamem.

**Návaznosti a ověření:** Prázdný seznam vrátí false a výsledkem je důvod neodesláno.

<a id="symbol-f3a5ce41286051ec"></a>

### `SyncService._dohledatIdDavekProVazby`

Identita `SYMBOL-f3a5ce41286051ec`.

```dart
/// ⭐ U2-2 Ⓐ: dávky čekajících záměrů, které server má, ale telefon nezná
  /// jejich id (`serverId = 0` po batch pushi, pull je nenavázal), se
  /// dohledají stránkovaným `GET /insulin/doses/` podle `idempotency_key`
  /// (stejné dohledání jako u tombstonů, [_dohledatIdDavekProSmazani]).
  /// Nalezené ⇒ [InsulinDoseDao.updateServerId] (záměr hned odejde).
  /// Vrací lokální UUID dávek, které server jako aktivní PROKAZATELNĚ nemá
  /// (celé okno prošlé) — typicky `duplicate` na dřív smazanou dávku se
  /// stejným klíčem pera; ty appka sama nenaváže ⇒ důvod
  /// [duvodCekaDavkaNaServeruNeni] (hlásí se, ⛔ nic se nemaže).
  /// Chyba sítě ⇒ prázdná množina, zkusí se příště. ⛔ Nehází.
  Future<Set<String>> _dohledatIdDavekProVazby(
    List<SyncQueueRow> aktivni,
    StringBuffer log,
  )
```

Nejvýše jednou za 30 minut dohledá dávky synced bez ID pro záměry staré alespoň 10 minut; nalezená ID uloží.

**Účinky, chyby a čas:** Čas posledního pokusu nastaví ještě před síťovým dohledáním. Chyby uvnitř dohledání/zápisu chytí, chyby prvotního načítání kandidátů před try mohou uniknout. Prázdné kandidáty neoznačí jako pokus.

**Návaznosti a ověření:** Původní orchestrace vykonána s náhradní DAO/sítí. Pouze úplně prohledané okno dovolí vrátit množinu nepřítomných dávek; při dalším throttlovaném průchodu vrací prázdnou množinu.

<a id="symbol-a946dbf7f9ec8e47"></a>

### `SyncService.zkusitOdeslatZnovu`

Identita `SYMBOL-a946dbf7f9ec8e47`.

```dart
/// ⭐ U2-2 Ⓒ: „Zkusit odeslat znovu" z panelu „Vyžaduje pozornost".
  ///
  /// Dřív tlačítko jen spustilo [sync] — trvale odmítnuté (dead-letter)
  /// položky [SyncQueueDao.getPending] dál vynechával, při běžícím syncu /
  /// offline se nestalo nic a uživatel neviděl žádnou odezvu (⛔ DK11).
  /// Teď:
  ///  1. sync už běží ⇒ [StavOdeslaniZnovu.bezi] (nic se nemění),
  ///  2. dead-letter položky (mimo rozdíly katalogu — ty čekají na
  ///     rozhodnutí) se VÝSLOVNĚ vrátí do fronty
  ///     ([SyncQueueDao.vratitDeadLetterDoFronty]); ⛔ obsah se nemění,
  ///  3. offline ⇒ [StavOdeslaniZnovu.offline] (odejdou po připojení),
  ///  4. jinak sync, počká se na výsledek a spočítá „odesláno N /
  ///     blokováno: důvod / čeká: důvod".
  /// Co server znovu trvale odmítne, spadne zpátky do dead-letter
  /// (⛔ nic se nemaže).
  Future<VysledekOdeslaniZnovu> zkusitOdeslatZnovu()
```

Vrátí pozastavené položky mimo katalogové rozdíly, zahrne aktivní vazby do sledovaných ID, resetuje limit dohledání a spustí sync, pokud je síť.

**Účinky, chyby a čas:** Při již běžícím syncu nic nemění. Offline může vrátit řádky do fronty před návratem. Po běhu čte nejstarších 2000 položek: rozdíl ID počítá jako odeslané, zbývající blokované a aktivní vazby samostatně. Chyba syncu může následovat po dílčím úspěchu.

**Návaznosti a ověření:** Původní funkce vykonána s řízenými návraty periferií, ne skutečný sync. Zmizelá položka není přímý HTTP ACK a výřez nad 2000 může součet zkreslit.

<a id="symbol-a1263b0c02253798"></a>

### `SyncService.zkusitOdeslatZnovu.@map:1`

Identita `SYMBOL-a1263b0c02253798`.

```dart
(q)
```

Vytvoří množinu ID z omezeného následného výběru fronty.

**Účinky, chyby a čas:** Čisté mapování.

**Návaznosti a ověření:** Položky mimo výřez se do množiny nedostanou, i když v databázi stále jsou.

<a id="symbol-e0753a2814db6795"></a>

### `SyncService.zkusitOdeslatZnovu.@where:1`

Identita `SYMBOL-e0753a2814db6795`.

```dart
(q)
```

Vybere zbývající pozastavené řádky mimo meal_rozdil.

**Účinky, chyby a čas:** Čistý filtr nad již omezenými 2000 řádky, ne nový SQL dotaz.

**Návaznosti a ověření:** První lastError se použije jako společný důvod blokace.

<a id="symbol-f51ff79234198f1d"></a>

### `SyncService.zkusitOdeslatZnovu.@where:2`

Identita `SYMBOL-f51ff79234198f1d`.

```dart
(q)
```

Vybere aktivní záměry insulin_link pod prahem 8.

**Účinky, chyby a čas:** Neomezuje je na dvě hodiny ani na původně sledovaná ID.

**Návaznosti a ověření:** Počet čeká může zahrnout i nově vzniklou vazbu.

<a id="symbol-88a10c63c74cfe68"></a>

### `SyncService.zkusitOdeslatZnovu.@where:3`

Identita `SYMBOL-88a10c63c74cfe68`.

```dart
(id)
```

Spočítá sledovaná ID, která nejsou v množině načtených zbývajících ID.

**Účinky, chyby a čas:** Čistý rozdíl množin, nikoli ověření odpovědi jednotlivého endpointu.

**Návaznosti a ověření:** Při více než 2000 zbývajících řádcích potvrzené omezení souhrnu.

**Platnost dotčeného zdroje:** `mobile/lib/data/remote/sync_service.dart` — celý rozdíl ověřen 22. října 2026. Mění se pouze vymezené texty vykání, pravidla zůstávají shodná. Předchozí rozsah ověření se zachovává. [Nové cílené kontroly](../../vyvoj/overeni-dokumentace.md#overeni-mobilni-texty-20261022).

[Celý kontext SyncService](synchronizacni-sluzba.md) doplňuje ostatních 186 individuálních výkladů. Původní zdejší karty a jejich konkrétní starší důkazy zůstávají zachované.
