# Výsledek jednoho synchronizačního cyklu

[Reference](../README.md) · [Celá synchronizační služba](synchronizacni-sluzba.md) · [Technický kontext](../../technika/synchronizacni-sluzba.md) · [Fronta a opakování](../../technika/fronta-a-opakovani.md)

Reference 28 existujících identit. Runtime **NEPROVEDENO**. `SyncOutcome` pouze agreguje in-memory výsledky; síť, DB, preference a stream vlastní `SyncService`. Nejde o ověření skutečně přenesených dat. `SyncDomainOutcome` má final pole, ale agregátor `SyncOutcome` zůstává mutable; kopii poskytuje pouze getter `domains`. Běžný `SyncService` přidává před plným úspěchem ještě vlastní bránu podpory v2 change feedu. Počet blokovaných položek je samostatný signál.

<a id="symbol-f58492573cc481b7"></a>

## SYMBOL-f58492573cc481b7 — SyncDomainState

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 3:11; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `enum`; běh **NEPROVEDENO**.

```dart
enum SyncDomainState
```

**Účel:** Dva stavy jedné domény.

**Vstupy:** Žádné funkční parametry, enum ok/failed.

**Výstup:** SyncDomainState.

**Postup a větve:** Konstantní hodnoty pro doménový výsledek.

**Účinky:** Žádné I/O ani stav sítě.

**Chyby a meze:** Neexistuje zvláštní stav blocked; ten má agregátor jako počet.

**Volající:** SyncDomainOutcome, recordOk/recordFail a _record.

**Čas a souběh:** Synchronní deklarace.

<a id="symbol-60c70dea5f73faa5"></a>

## SYMBOL-60c70dea5f73faa5 — SyncDomainOutcome

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 13:54; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `class`; běh **NEPROVEDENO**.

```dart
class SyncDomainOutcome
```

**Účel:** Neměnný popis jedné domény.

**Vstupy:** String domain, enum state,int pushed/pulled,String? error.

**Výstup:** SyncDomainOutcome.

**Postup a větve:** Final pole, failed getter a ne-mutující merge.

**Účinky:** Objekt v paměti, bez streamu nebo timestamp zápisů.

**Chyby a meze:** Sama nezjišťuje HTTP/DB výsledek, pouze přijímá hlášení callera.

**Volající:** SyncOutcome._record a merge.

**Čas a souběh:** Synchronní hodnotové operace.

<a id="symbol-02358b4215944ba9"></a>

## SYMBOL-02358b4215944ba9 — SyncDomainOutcome.new

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 21:27; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `constructor`; běh **NEPROVEDENO**.

```dart
const SyncDomainOutcome({ required this.domain, required this.state, this.pushed = 0, this.pulled = 0, this.error})
```

**Účel:** Uložení doménového výsledku.

**Vstupy:** required domain/state; pushed=0,pulled=0,error=null.

**Výstup:** Nová SyncDomainOutcome.

**Postup a větve:** Přiřadí přesně vstupy do final polí.

**Účinky:** Pouze inicializace polí.

**Chyby a meze:** Nekontroluje záporné counts, prázdné domain ani soulad error/state.

**Volající:** SyncOutcome._record pro první doménu a merge pro novou kopii.

**Čas a souběh:** Synchronní const konstrukce.

Parametry:

- `domain` (`String`): Povinný přesný název domény; prázdný řetězec je typově povolený.
- `state` (`SyncDomainState`): Povinný ok/failed, error text jej sám nemění.
- `pushed` (`int`): Default 0; přenese se bez validace znaménka.
- `pulled` (`int`): Default 0; nezjišťuje se počet skutečných řádků.
- `error` (`String?`): Default null; constructor zachová i empty či whitespace.

<a id="symbol-529a3c677a25b852"></a>

## SYMBOL-529a3c677a25b852 — SyncDomainOutcome.failed

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 29:29; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
bool get failed
```

**Účel:** Selhala tato doména.

**Vstupy:** Bez parametrů, state.

**Výstup:** bool.

**Postup a větve:** state==SyncDomainState.failed.

**Účinky:** Bez mutace.

**Chyby a meze:** Error text, počty ani blocked stav nepřezkoumává.

**Volající:** merge a agregátorové predikáty/summary.

**Čas a souběh:** Čistý synchronní getter.

<a id="symbol-36e0bcc4a7de8002"></a>

## SYMBOL-36e0bcc4a7de8002 — SyncDomainOutcome.merge

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 31:53; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `method`; běh **NEPROVEDENO**.

```dart
SyncDomainOutcome merge({ required SyncDomainState state, int pushed = 0, int pulled = 0, String? error})
```

**Účel:** Sloučení dalšího hlášení téže domény.

**Vstupy:** required state, pushed/pulled default 0,error nullable; původní instance.

**Výstup:** Nová SyncDomainOutcome, původní nedotčená.

**Postup a větve:** Failure OR je sticky, counts sečte, starý+nový neprázdný error spojí ' | ', domain zachová.

**Účinky:** Alokuje novou hodnotu a error řetězec, nemění DB ani původní objekt.

**Chyby a meze:** Netrimuje whitespace, neodstraňuje duplicity, nevaliduje counts; success nesmaže předchozí fail ani jeho text.

**Volající:** SyncOutcome._record pro existující domain.

**Čas a souběh:** Synchronní zpracování dvou hodnot, bez await.

Parametry:

- `state` (`SyncDomainState`): Povinný nový stav; původní nebo nový failed drží výsledek failed.
- `pushed` (`int`): Default 0, přičte k původnímu pushed.
- `pulled` (`int`): Default 0, přičte k původnímu pulled.
- `error` (`String?`): Default null; null/empty se vyřadí, whitespace projde, texty se spojí v pořadí starý→nový.

<a id="symbol-75d332151dd29947"></a>

## SYMBOL-75d332151dd29947 — SyncDomainOutcome.merge.@where:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 44:44; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
bool Function(String? e)
```

**Účel:** Filtr textů chyb.

**Vstupy:** String? e, bez capture.

**Výstup:** bool.

**Postup a větve:** e!=null&&e.isNotEmpty.

**Účinky:** Pouhé bool rozhodnutí, nevytváří UI ani stream.

**Chyby a meze:** Whitespace řetězec projde, pouze null/empty se vyřadí.

**Volající:** Iterable.where v merge, materializace přes join.

**Čas a souběh:** Synchronně při join nad dvěma prvky.

Parametry:

- `e` (`String?`): Jedna ze dvou error hodnot, projde jen nonnull a nonempty.

<a id="symbol-6bf74e48bfb46c09"></a>

## SYMBOL-6bf74e48bfb46c09 — SyncOutcome

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 56:146; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `class`; běh **NEPROVEDENO**.

```dart
class SyncOutcome
```

**Účel:** Mutable agregátor jednoho běhu.

**Vstupy:** startedAt final,finishedAt nullable,blockedCount=0,_domains={}.

**Výstup:** SyncOutcome.

**Postup a větve:** record metody aktualizují mapu, gettery odvozují souhrny.

**Účinky:** Jen paměť; persistence a outcomeStream patří callerovi.

**Chyby a meze:** Třída sama nefinišuje běh, nepublikuje stream a není hluboce immutable po dokončení.

**Volající:** SyncService.sync/aborted finalize; Dashboard čte výsledky.

**Čas a souběh:** Mutace/gettery synchronní, zámek jednoho sync běhu vlastní SyncService.

<a id="symbol-e1dd8328b4013c16"></a>

## SYMBOL-e1dd8328b4013c16 — SyncOutcome.new

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 70:71; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `constructor`; běh **NEPROVEDENO**.

```dart
SyncOutcome({DateTime? startedAt})
```

**Účel:** Založení prázdného agregátoru.

**Vstupy:** DateTime? startedAt=null.

**Výstup:** SyncOutcome.

**Postup a větve:** Předaný čas zachová; pouze při null vezme now().toUtc.

**Účinky:** Inicializuje paměťový stav, ne časové značky v prefs.

**Chyby a meze:** Předaný lokální DateTime nekonvertuje ani nevaliduje; finishedAt zůstane null.

**Volající:** SyncService.sync a source-only helper pushInsulinDosesOutcomeForTest.

**Čas a souběh:** Synchronní konstrukce s jedním časovým čtením při defaultu.

Parametry:

- `startedAt` (`DateTime?`): Default null => aktuální UTC, zadaný DateTime se zachová beze změny zóny.

<a id="symbol-2e02a07f6194d50c"></a>

## SYMBOL-2e02a07f6194d50c — SyncOutcome.domains

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 73:73; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
Map<String, SyncDomainOutcome> get domains
```

**Účel:** Read-only kopie domén.

**Vstupy:** Bez parametrů,_domains.

**Výstup:** `Map<String,SyncDomainOutcome>`.

**Postup a větve:** Map.unmodifiable(_domains) vytvoří nemodifikovatelnou kopii aktuálního mapování.

**Účinky:** Alokace mapy, původní mapu nemění.

**Chyby a meze:** Není freeze celého SyncOutcome ani živý view; vrácené hodnoty mají final pole, agregátor dál může zapisovat nové hodnoty.

**Volající:** Vnější konzumenti používající domains; ověřené hlavní callery používají agregované gettery.

**Čas a souběh:** Synchronní nový snapshot při každém čtení.

<a id="symbol-789a4455ac70bc9f"></a>

## SYMBOL-789a4455ac70bc9f — SyncOutcome.recordOk

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 75:77; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `method`; běh **NEPROVEDENO**.

```dart
void recordOk(String domain, {int pushed = 0, int pulled = 0})
```

**Účel:** Záznam úspěšného kroku.

**Vstupy:** String domain,int pushed=0,pulled=0.

**Výstup:** void.

**Postup a větve:** Deleguje _record se state.ok.

**Účinky:** Mění jen mapu v paměti.

**Chyby a meze:** Starý fail zůstane sticky; neznamená DB/HTTP úspěch bez pravdivého hlášení callera.

**Volající:** SyncService._domainOk přes _activeOutcome?.recordOk.

**Čas a souběh:** Synchronní mutace právě aktivního objektu.

Parametry:

- `domain` (`String`): Klíč domény bez normalizace.
- `pushed` (`int`): Default 0, příspěvek do pushed.
- `pulled` (`int`): Default 0, příspěvek do pulled.

<a id="symbol-c7c47e216e9506ee"></a>

## SYMBOL-c7c47e216e9506ee — SyncOutcome.recordFail

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 79:92; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `method`; běh **NEPROVEDENO**.

```dart
void recordFail( String domain, String error, { int pushed = 0, int pulled = 0})
```

**Účel:** Záznam neúspěšného kroku.

**Vstupy:** String domain,String error,int pushed=0,pulled=0.

**Výstup:** void.

**Postup a větve:** Deleguje _record se state.failed a předaným textem.

**Účinky:** Mění jen paměťový výsledek.

**Chyby a meze:** Prázdný error nebrání failed, hlášení samo nemusí zastavit další sync kroky.

**Volající:** SyncService._domainFail včetně izolovaných kroků/top-level chyby.

**Čas a souběh:** Synchronně, žádné vyhození výjimky jen kvůli oznámenému failed.

Parametry:

- `domain` (`String`): Klíč chybující domény.
- `error` (`String`): Povinný text, může být prázdný; state bude přesto failed.
- `pushed` (`int`): Default 0, počty se ponechají i při failure.
- `pulled` (`int`): Default 0, počty se ponechají i při failure.

<a id="symbol-ae5f53278e98cd1d"></a>

## SYMBOL-ae5f53278e98cd1d — SyncOutcome._record

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 94:118; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `method`; běh **NEPROVEDENO**.

```dart
void _record( String domain, SyncDomainState state, { int pushed = 0, int pulled = 0, String? error})
```

**Účel:** Uložení nebo sloučení domény.

**Vstupy:** domain,state,pushed/pulled=0,error nullable.

**Výstup:** void.

**Postup a větve:** Nový klíč vytvoří hodnotu přímo, existující nahradí existing.merge.

**Účinky:** Přidává/nahradí mapový záznam, ne fyzická data.

**Chyby a meze:** Stejný přesný rozlišující velká a malá písmena String je stejná doména; první error se nenormalizuje, až merge vyřadí empty.

**Volající:** recordOk a recordFail.

**Čas a souběh:** Synchronní map lookup/update, žádný lock navíc.

Parametry:

- `domain` (`String`): Přesný case-sensitive klíč mapy.
- `state` (`SyncDomainState`): Předaný stav nového hlášení.
- `pushed` (`int`): Default 0, vloží či přičte.
- `pulled` (`int`): Default 0, vloží či přičte.
- `error` (`String?`): Default null; při první doméně se uloží přímo, při další přes merge.

<a id="symbol-36f8652a3d4c1b71"></a>

## SYMBOL-36f8652a3d4c1b71 — SyncOutcome.anyFailed

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 120:120; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
bool get anyFailed
```

**Účel:** Existuje failed doména.

**Vstupy:** Bez parametrů,_domains.values.

**Výstup:** bool.

**Postup a větve:** any(d.failed).

**Účinky:** Pouze čtení.

**Chyby a meze:** Prázdná mapa false, blockedCount a error text mimo tuto logiku.

**Volající:** allOk; přes něj fullSuccess; obecní čtenáři.

**Čas a souběh:** Synchronní iterace se zkratkou.

<a id="symbol-ce33e963bfa243e6"></a>

## SYMBOL-ce33e963bfa243e6 — SyncOutcome.anyFailed.@any:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 120:120; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
bool Function(SyncDomainOutcome d)
```

**Účel:** Test failure jednotlivé domény.

**Vstupy:** SyncDomainOutcome d, bez capture.

**Výstup:** bool d.failed.

**Postup a větve:** Předá stavový getter.

**Účinky:** Bez mutace.

**Chyby a meze:** Nevyhodnocuje žádný transport ani počet.

**Volající:** Iterable.any v anyFailed.

**Čas a souběh:** Synchronně při průchodu, zkratku řídí any.

Parametry:

- `d` (`SyncDomainOutcome`): Doména pro any predikát d.failed.

<a id="symbol-7834c2b9cfd579e2"></a>

## SYMBOL-7834c2b9cfd579e2 — SyncOutcome.allOk

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 121:121; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
bool get allOk
```

**Účel:** Všechny zaznamenané domény bez fail.

**Vstupy:** Bez parametrů.

**Výstup:** bool.

**Postup a větve:** !anyFailed.

**Účinky:** Žádný I/O.

**Chyby a meze:** Prázdný agregátor true; nevyžaduje žádný očekávaný seznam domén, finishedAt ani blockedCount.

**Volající:** fullSuccess.

**Čas a souběh:** Synchronní delegace.

<a id="symbol-bc53030d3e065ed0"></a>

## SYMBOL-bc53030d3e065ed0 — SyncOutcome.failedCount

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 122:122; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
int get failedCount
```

**Účel:** Počet selhaných domén.

**Vstupy:** Bez parametrů.

**Výstup:** int.

**Postup a větve:** values.where(d.failed).length.

**Účinky:** Pouze počet.

**Chyby a meze:** Počítá domény, nikoli chyby textu/položky/blockedCount; empty 0.

**Volající:** SyncService logs/result a Dashboard status.

**Čas a souběh:** Synchronně projde mapu.

<a id="symbol-287e858ddcc8a3b8"></a>

## SYMBOL-287e858ddcc8a3b8 — SyncOutcome.failedCount.@where:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 122:122; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
bool Function(SyncDomainOutcome d)
```

**Účel:** Filtr pro počet fail domén.

**Vstupy:** SyncDomainOutcome d.

**Výstup:** bool.

**Postup a větve:** Vrátí d.failed.

**Účinky:** Bez účinků.

**Chyby a meze:** Není filtrem datové tabulky.

**Volající:** Iterable.where ve failedCount, vynucené length.

**Čas a souběh:** Synchronně pro každou doménu.

Parametry:

- `d` (`SyncDomainOutcome`): Doména pro výběr failedCount.

<a id="symbol-9fed8b25054e74fc"></a>

## SYMBOL-9fed8b25054e74fc — SyncOutcome.domainCount

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 123:123; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
int get domainCount
```

**Účel:** Počet různých klíčů domén.

**Vstupy:** Bez parametrů.

**Výstup:** int.

**Postup a větve:** _domains.length.

**Účinky:** Pouze čtení mapy.

**Chyby a meze:** Opakovaný record téže domény počet nezvedne.

**Volající:** Obecní konzumenti; model má vlastní getter.

**Čas a souběh:** Synchronní.

<a id="symbol-89b7c09e431b9e69"></a>

## SYMBOL-89b7c09e431b9e69 — SyncOutcome.failedDomains

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 125:126; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
List<String> get failedDomains
```

**Účel:** Názvy selhaných domén.

**Vstupy:** Bez parametrů.

**Výstup:** `List<String>`.

**Postup a větve:** Filtr failed a map domain, pak toList.

**Účinky:** Alokuje seznam názvů.

**Chyby a meze:** Prázdno => [], bez třídění/normalizace názvů; nový seznam lze měnit bez změny agregátoru.

**Volající:** SyncService partial error text; možní diagnostici.

**Čas a souběh:** Synchronně materializuje filtr/mapu.

<a id="symbol-d73447e79ba5e6df"></a>

## SYMBOL-d73447e79ba5e6df — SyncOutcome.failedDomains.@where:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 126:126; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
bool Function(SyncDomainOutcome d)
```

**Účel:** Filtr pro failedDomains.

**Vstupy:** SyncDomainOutcome d.

**Výstup:** bool.

**Postup a větve:** d.failed.

**Účinky:** Bez mutace.

**Chyby a meze:** Nečte error string ani counts.

**Volající:** Iterable.where ve failedDomains, vynucené toList.

**Čas a souběh:** Synchronně během materializace.

Parametry:

- `d` (`SyncDomainOutcome`): Doména pro výběr failedDomains.

<a id="symbol-640dfa82e5df3c6a"></a>

## SYMBOL-640dfa82e5df3c6a — SyncOutcome.failedDomains.@map:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 126:126; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
String Function(SyncDomainOutcome d)
```

**Účel:** Název selhané domény.

**Vstupy:** SyncDomainOutcome d.

**Výstup:** String d.domain.

**Postup a větve:** Přímý výběr pole po filtru.

**Účinky:** Jen hodnota pole.

**Chyby a meze:** Nevyrobí uživatelský překlad ani SQL identifikátor.

**Volající:** Iterable.map ve failedDomains, vynucené toList.

**Čas a souběh:** Synchronně.

Parametry:

- `d` (`SyncDomainOutcome`): Již vybraná failed doména, vrátí její název.

<a id="symbol-633c6aa3295c3c33"></a>

## SYMBOL-633c6aa3295c3c33 — SyncOutcome.totalPushed

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 128:128; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
int get totalPushed
```

**Účel:** Součet odeslaných položek z hlášení.

**Vstupy:** Bez parametrů,_domains.

**Výstup:** int.

**Postup a větve:** fold se seed 0 a s+d.pushed.

**Účinky:** Pouze součet čísel v paměti.

**Chyby a meze:** Není počet HTTP requestů ani unikátních položek; záporné či opakovaně nahlášené počty nefiltruje.

**Volající:** Možní konzumenti hodnotové vrstvy; main SyncService result používá i vlastní lokální totalPushed.

**Čas a souběh:** Synchronní iterace všech domén.

<a id="symbol-1d2f7dc181311d66"></a>

## SYMBOL-1d2f7dc181311d66 — SyncOutcome.totalPushed.@fold:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 128:128; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
int Function(int s, SyncDomainOutcome d)
```

**Účel:** Příspěvek do součtu pushed.

**Vstupy:** int s,SyncDomainOutcome d.

**Výstup:** int s+d.pushed.

**Postup a větve:** Sčítá průběžný součet a doménové pole.

**Účinky:** Bez mutace.

**Chyby a meze:** Při failure nevyřazuje počty, žádné dedup.

**Volající:** Iterable.fold v totalPushed.

**Čas a souběh:** Synchronně pro každou doménu se seed 0.

Parametry:

- `s` (`int`): Dosavadní součet, seed 0.
- `d` (`SyncDomainOutcome`): Doména, jejíž pushed se přičítá.

<a id="symbol-44fae0ccb7619be8"></a>

## SYMBOL-44fae0ccb7619be8 — SyncOutcome.totalPulled

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 129:129; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
int get totalPulled
```

**Účel:** Součet přijatých položek z hlášení.

**Vstupy:** Bez parametrů,_domains.

**Výstup:** int.

**Postup a větve:** fold se seed 0 a s+d.pulled.

**Účinky:** Jen aritmetický součet.

**Chyby a meze:** Není kontrola reálného DB obsahu ani unikátnosti, počty z failed domén jsou zahrnuté.

**Volající:** Možní konzumenti hodnotové vrstvy; main SyncService má také vlastní totalPulled.

**Čas a souběh:** Synchronní iterace.

<a id="symbol-8b37b978f9f25b2d"></a>

## SYMBOL-8b37b978f9f25b2d — SyncOutcome.totalPulled.@fold:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 129:129; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
int Function(int s, SyncDomainOutcome d)
```

**Účel:** Příspěvek do součtu pulled.

**Vstupy:** int s,SyncDomainOutcome d.

**Výstup:** int s+d.pulled.

**Postup a větve:** Sčítá hodnoty bez dalších větví.

**Účinky:** Bez účinků.

**Chyby a meze:** Nekontroluje záporné hodnoty ani stav domény.

**Volající:** Iterable.fold v totalPulled.

**Čas a souběh:** Synchronně pro každou doménu se seed 0.

Parametry:

- `s` (`int`): Dosavadní součet, seed 0.
- `d` (`SyncDomainOutcome`): Doména, jejíž pulled se přičítá.

<a id="symbol-15befedfa4c5dcf1"></a>

## SYMBOL-15befedfa4c5dcf1 — SyncOutcome.fullSuccess

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 131:135; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `getter`; běh **NEPROVEDENO**.

```dart
bool get fullSuccess
```

**Účel:** Hodnotový plný úspěch.

**Vstupy:** Bez parametrů.

**Výstup:** bool.

**Postup a větve:** Deleguje allOk.

**Účinky:** Sám neposune lastFullSuccess a nic nepersistuje.

**Chyby a meze:** Nezahrnuje blockedCount, finishedAt ani v2capability. SyncService přidává vlastní bránu v2CapabilityOk, proto to není shodné s každým SyncResult.fullSuccess.

**Volající:** SyncService dokončení; Dashboard čte outcome.fullSuccess přímo.

**Čas a souběh:** Synchronní getter.

<a id="symbol-a6e90da612e984fc"></a>

## SYMBOL-a6e90da612e984fc — SyncOutcome.summary

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 137:145; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `method`; běh **NEPROVEDENO**.

```dart
String summary()
```

**Účel:** Krátké shrnutí pro log.

**Vstupy:** Bez parametrů; domény a blockedCount.

**Výstup:** String.

**Postup a větve:** Prázdno => 'no-op' hned. Jinak každá domain=FAIL/ok(pushed/pulled), join ', ', blocked suffix jen při >0.

**Účinky:** Vytváří řetězec, sám neloguje.

**Chyby a meze:** V empty větvi se blocked i při > 0 vůbec nevypíše; neobsahuje error text nebo čas dokončení; žádná lokalizace.

**Volající:** SyncService log po dokončení.

**Čas a souběh:** Synchronní materializace mapu při join.

<a id="symbol-2e5f36b12a9752b9"></a>

## SYMBOL-2e5f36b12a9752b9 — SyncOutcome.summary.@map:1

Zdroj `mobile/lib/data/remote/sync_outcome.dart`; rozsah 141:141; SHA-256 `7c827ca48cff13dd7211deb01b5f5fcdf675f3b5f921ecb7453f25d4e5168118`. Druh `callback`; běh **NEPROVEDENO**.

```dart
String Function(SyncDomainOutcome d)
```

**Účel:** Formát jedné domény do summary.

**Vstupy:** SyncDomainOutcome d.

**Výstup:** String.

**Postup a větve:** domain + stav FAIL/ok + (pushed/pulled).

**Účinky:** Pouze formátování, žádné IO.

**Chyby a meze:** Text chyby se nezahrnuje; název se neescapuje ani netrimuje.

**Volající:** Iterable.map v summary, vynucené join.

**Čas a souběh:** Lazy synchronní při join.

Parametry:

- `d` (`SyncDomainOutcome`): Doména pro souhrnný text; error se nevypisuje.

## Syntetické příklady
- **NEPROVEDENO:** ok(2/1) sloučené s failed(0/3, timeout) dává failed(2/4, timeout).
- **NEPROVEDENO:** prázdný agregát má `allOk/fullSuccess=true`, `summary=no-op`; blockedCount plný úspěch nemění.

## Pole a životnost

- `SyncDomainOutcome.domain` (`String`, ř. 15, required constructor, final): Přesný název domény, zachová se v merge; bez validace či lokalizace.
- `SyncDomainOutcome.state` (`SyncDomainState`, ř. 16, required constructor, final): Stav ok/failed; getter failed čte jen toto pole.
- `SyncDomainOutcome.pushed` (`int`, ř. 17, default 0, final): Hlášené odeslané položky; merge přičítá, neověřuje je.
- `SyncDomainOutcome.pulled` (`int`, ř. 18, default 0, final): Hlášené přijaté položky; merge přičítá bez dedup.
- `SyncDomainOutcome.error` (`String?`, ř. 19, default null, final): Volitelný text chyby, nezávislý na stavu; merge spojuje nonempty.
- `SyncOutcome.startedAt` (`DateTime`, ř. 61, final; param nebo now UTC): Čas založení agregátoru; žádná automatická persistence.
- `SyncOutcome.finishedAt` (`DateTime?`, ř. 62, default null, mutable): Nastavuje SyncService při dokončení/finalizaci; gettery jej nevyžadují.
- `SyncOutcome.blockedCount` (`int`, ř. 66, default 0, mutable): Externě zjištěný dead-letter počet. FullSuccess jej nečte; summary jen u neprázdných domén.
- `SyncOutcome._domains` (`Map<String, SyncDomainOutcome>`, ř. 68, final reference na mutable {}): Soukromá mapa; _record nahrazuje doménové hodnoty, domains getter poskytne kopii.

Vlastní zdroj nepublikuje stream a neposouvá persistované časy. To dělá `SyncService`: po doménových krocích stanoví blockedCount/finishedAt, ukládá časové značky a stejný outcome objekt přidá do streamu. Dashboard převede příslušné hodnoty na stav UI. Označení „snapshot“ zde znamená konvenci použití po běhu, nikoli zmrazení typu.

## Další ručně odvozené příklady — NEPROVEDENO

- **Sticky failure** — vstup: ok pushed 2/pulled1 pak fail pushed 0/pulled3 timeout. Očekávání podle zdroje: Výsledek failed pushed 2/pulled4 a timeout; původní hodnotový objekt merge nezmění. Žádná metoda ani synchronizace nebyla spuštěná.
- **Success po fail** — vstup: failed s timeout pak recordOk stejné domény. Očekávání podle zdroje: Počty se přičtou, failed i starý timeout zůstanou. Žádná metoda ani synchronizace nebyla spuštěná.
- **Whitespace chyba** — vstup: error=" " proti error="". Očekávání podle zdroje: Whitespace projde where a může se připojit přes oddělovač, empty se při merge vyřadí. Žádná metoda ani synchronizace nebyla spuštěná.
- **První empty error** — vstup: recordFail("x", "") při prázdné mapě. Očekávání podle zdroje: Stav failed a error prázdný řetězec; další merge s null jej změní na null při zachování failure. Žádná metoda ani synchronizace nebyla spuštěná.
- **Empty blocked** — vstup: Žádná doména a blockedCount3. Očekávání podle zdroje: fullSuccess=true, failedCount0, domainCount0, summary no-op bez blocked suffixu. Žádná metoda ani synchronizace nebyla spuštěná.
- **Neprázdné blocked** — vstup: Jedna ok doména a blockedCount3. Očekávání podle zdroje: fullSuccess=true, summary obsahuje doménu a blocked=3. Žádná metoda ani synchronizace nebyla spuštěná.
- **Čas a dokončení** — vstup: Constructor dostane lokální DateTime, finishedAt se nenastaví. Očekávání podle zdroje: startedAt zůstane daným lokálním časem, finishedAt null neblokuje fullSuccess. Žádná metoda ani synchronizace nebyla spuštěná.
- **Mapa versus agregátor** — vstup: Vzít domains a pak recordFail další domény. Očekávání podle zdroje: Vrácená read-only kopie neobsahuje pozdější klíč; agregátor je dál mutable. Žádná metoda ani synchronizace nebyla spuštěná.
- **Počty bez validace** — vstup: Opakovaně hlásit stejnou doménu s counts včetně záporné hodnoty. Očekávání podle zdroje: domainCount se nezvýší, počty se algebraicky sečtou; nejde o důkaz unikátních DB změn. Žádná metoda ani synchronizace nebyla spuštěná.
- **Brána calleru** — vstup: outcome.fullSuccess true, serverSupportsChangeFeedV2 false. Očekávání podle zdroje: SyncService fullSuccess ve výsledku je false kvůli v2CapabilityOk; modelový getter tím není změněn. Žádná metoda ani synchronizace nebyla spuštěná.

Hodnoty nehodnotí klinickou úplnost historie ani použitelnost alarmů. Starší commitový záměr vysvětluje vznik vrstvy, nenahrazuje dnešní zdrojový kontrakt nebo nový běhový důkaz.
