# Inzulinové dávky: reference místního schématu

[Reference](../README.md) · [Datový slovník a meze](../../technika/inzulinove-davky-schema.md) · [Ruční zápis](../../technika/rucni-zapis-davky.md) · [IOB v telefonu](../../technika/iob-mobil.md)

Přezkum 24. října 2026 zahrnuje celý vlastní `InsulinDosesTable`: třídu, getter názvu a 20 sloupcových getterů. Všech **22 původních ID** zůstává zachováno. Zdroj nemá vlastní explicitní konstruktor, zápisovou metodu ani callback. Jednorázové úzké syntaktické čtení mělo 0 diagnostik.

Jde o statické významové ověření. Nebyla spuštěna DB, migrace, SQL, aplikace, HTTP nebo telefon. Generovaná tabulka původní sloupcové gettery přepisuje; ani přečtení jejího constraintu není novým runtime případem.

## Obsah

- [`InsulinDosesTable`](#symbol-ac3262e6a4eea658).
- [`InsulinDosesTable.tableName`](#symbol-60112699a034f21a).
- [`InsulinDosesTable.localId`](#symbol-a54dfa20b9e03239).
- [`InsulinDosesTable.localUuid`](#symbol-38ae4b2b857c5a0b).
- [`InsulinDosesTable.serverId`](#symbol-6c3b7814010f8eaa).
- [`InsulinDosesTable.userId`](#symbol-a808d91e8b90889b).
- [`InsulinDosesTable.amount`](#symbol-edddc58824f5abfd).
- [`InsulinDosesTable.insulinType`](#symbol-f05ed6466d7f4c04).
- [`InsulinDosesTable.insulinName`](#symbol-2961a70cd2b48519).
- [`InsulinDosesTable.timestamp`](#symbol-e9c8df04f8b4bd4d).
- [`InsulinDosesTable.source`](#symbol-0354b8f49c210aa0).
- [`InsulinDosesTable.penSerial`](#symbol-8c17468e32055290).
- [`InsulinDosesTable.idempotencyKey`](#symbol-11758dffce1110b4).
- [`InsulinDosesTable.note`](#symbol-c79146dec37afd17).
- [`InsulinDosesTable.insulinSubtype`](#symbol-fca613f907cc3070).
- [`InsulinDosesTable.mealEventId`](#symbol-bad2e6db65405d15).
- [`InsulinDosesTable.bolusSuggestionId`](#symbol-0ded37c7b45f5062).
- [`InsulinDosesTable.isPrime`](#symbol-c3d561c2f60a07fb).
- [`InsulinDosesTable.isDeleted`](#symbol-2925944aabd13b92).
- [`InsulinDosesTable.syncStatus`](#symbol-0b972996fcef484c).
- [`InsulinDosesTable.createdAtLocal`](#symbol-256fc2c99a2cd419).
- [`InsulinDosesTable.updatedAtLocal`](#symbol-d6ce9a96d6bf1b10).

<a id="symbol-ac3262e6a4eea658"></a>
### `InsulinDosesTable`

**ID:** `SYMBOL-ac3262e6a4eea658` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:4`.

```dart
class InsulinDosesTable extends Table
```

Deklaruje místní dávkový záznam s identitami, množstvím, vazbami a odděleným smazáním.

**Vstupy:** Drift Table deklarace bez vlastního explicitního konstruktoru; anotace pojmenovává generovaný řádek InsulinDoseRow.

**Výsledek a jednotky:** Tabulka insulin_doses:20sloupců,14nenull/6nullable; běžný insert companion vyžaduje 10vstupů bez defaultu.

**Postup a omezení schématu:** Primární localId, dvě samostatné UNIQUE(localUuid)/(idempotencyKey), žádné UNIQUE serverId; defaulty isPrime=false,isDeleted=false,syncStatus=pending. Bez lokálních FK pro účet,jídlo,návrh.

**Vedlejší účinky:** Deklarace sama neotevírá DB. Vytvoření,migrace,indexy a výmaz vlastní AppDatabase.

**Chyby a meze:** Nevaliduje klinickou dávku,enumy,časový rozsah nebo účetní izolaci. Generovaná třída přepisuje sloupcové gettery; přezkum je statický.

**Volající a návaznosti:** AppDatabase,InsulinDoseDao,ruční formulář,import pera,synchronizace a IOB/Deník.

**Čas a souběh:** Současné AppDatabase schemaVersion14; migrace/indexy přečtené,nikoli provedené. Implicitní konstruktor ani generované třídy nejsou novými vlastními definicemi.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-60112699a034f21a"></a>
### `InsulinDosesTable.tableName`

**ID:** `SYMBOL-60112699a034f21a` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:6`.

```dart
String get tableName
```

Určí doslovný název místní dávkové tabulky.

**Vstupy:** Žádné argumenty.

**Výsledek a jednotky:** String insulin_doses.

**Postup a omezení schématu:** String get tableName => 'insulin_doses'; nemění verzi schématu ani databázový soubor.

**Vedlejší účinky:** Žádné I/O nebo otevření DB.

**Chyby a meze:** Název nedokládá existenci/naplnění tabulky v zařízení ani úspěšnou migraci.

**Volající a návaznosti:** Drift/generované mapování a indexy v AppDatabase.

**Čas a souběh:** Jméno tabulky není serverový endpoint nebo číslo migrace.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-a54dfa20b9e03239"></a>
### `InsulinDosesTable.localId`

**ID:** `SYMBOL-a54dfa20b9e03239` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:8`.

```dart
IntColumn get localId
```

Deklaruje místní celočíselnou identitu řádku.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: identifikátor.

**Výsledek a jednotky:** IntColumn get localId. Nullable=false, vlastní default="automatické přidělení".

**Postup a omezení schématu:** integer().autoIncrement()(); generovaný primární klíč je pouze localId. Omezení: PRIMARY KEY AUTOINCREMENT.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Nevytváří UUID a nedokládá globální unikátnost nebo serverovou identitu.

**Volající a návaznosti:** DAO updateDoseFields, markDeletedLocally, updateMealEventId a místní editory.

**Čas a souběh:** Stabilní odkaz uvnitř lokální tabulky; fyzické odstranění řádku odstraní i tuto identitu.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-38ae4b2b857c5a0b"></a>
### `InsulinDosesTable.localUuid`

**ID:** `SYMBOL-38ae4b2b857c5a0b` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:9`.

```dart
TextColumn get localUuid
```

Deklaruje povinnou textovou lokální identitu dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový identifikátor.

**Výsledek a jednotky:** TextColumn get localUuid. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** text().unique()(); neověřuje syntaxi UUID, délku ani vztah k idempotencyKey. Omezení: samostatný UNIQUE.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Místní unikátnost přesného textu není globální ani transportní garancí; rovnost s druhým klíčem není constraint.

**Volající a návaznosti:** DAO markSyncedIfUnchanged, fronta záměrů vazby, ruční _save a import pera.

**Čas a souběh:** Ruční zápis předává stejný zachycený uuid do obou klíčů. Pero má vlastní generované localUuid a samostatný deduplikační klíč.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-6c3b7814010f8eaa"></a>
### `InsulinDosesTable.serverId`

**ID:** `SYMBOL-6c3b7814010f8eaa` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:10`.

```dart
IntColumn get serverId
```

Deklaruje volitelnou serverovou identitu dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: serverový identifikátor.

**Výsledek a jednotky:** IntColumn get serverId. Nullable=true, bez vlastního defaultu.

**Postup a omezení schématu:** integer().nullable()(); beforeOpen přidává obyčejný index server_id, nikoli unikátní omezení. Omezení: bez UNIQUE, FK a kladnostního CHECK.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Schema připouští 0, záporné a duplicitní hodnoty. Nenull není automaticky platné kladné ID.

**Volající a návaznosti:** DAO findByServerId, updateServerId, markSyncedIfUnchanged a synchronizační tombstony.

**Čas a souběh:** Aktivní DAO používá NULL i 0 jako neznámé ID. Některé jeho větve testují NULL/0, jiné pouze NULL; nelze je ztotožnit.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-a808d91e8b90889b"></a>
### `InsulinDosesTable.userId`

**ID:** `SYMBOL-a808d91e8b90889b` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:11`.

```dart
IntColumn get userId
```

Deklaruje povinné uložené označení vlastníka dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: identifikátor účtu.

**Výsledek a jednotky:** IntColumn get userId. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** integer()(); zapisující cesta předává vlastníka, například ruční formulář z AccountScope. Omezení: bez lokální FK a vlastního účetního filtru.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Sloupec neprokazuje aktuální relaci ani izolaci účtu a nepřidává WHERE userId do dotazů.

**Volající a návaznosti:** Ruční _save, import pera, serverový import; účetní životní cyklus vlastní vyšší vrstvy.

**Čas a souběh:** AppDatabase.wipeAllHealthData fyzicky maže obsah tabulky v širší transakci; správné vyvolání není vlastností getteru.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-edddc58824f5abfd"></a>
### `InsulinDosesTable.amount`

**ID:** `SYMBOL-edddc58824f5abfd` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:12`.

```dart
RealColumn get amount
```

Deklaruje zaznamenané množství inzulinu.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: U, jednotky inzulinu.

**Výsledek a jednotky:** RealColumn get amount. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** real()(); ukládá předanou hodnotu bez vlastního převodu nebo zaokrouhlení. Omezení: REAL/Drift double; bez CHECK kladnosti, konečnosti a kroku.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Číslo je záznam, nikoli potvrzení fyzického podání, návrh léčby nebo klinicky validovaná hodnota.

**Volající a návaznosti:** Ruční _save, import pera, SyncService payload; IobCalculator násobí dose.amount účinkovou frakcí.

**Čas a souběh:** Ruční krok 0,5 U patří ovládání formuláře a není constraintem všech uložených dávek.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-f05ed6466d7f4c04"></a>
### `InsulinDosesTable.insulinType`

**ID:** `SYMBOL-f05ed6466d7f4c04` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:13`.

```dart
TextColumn get insulinType
```

Deklaruje povinné označení hlavního typu inzulinu.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový kód.

**Výsledek a jednotky:** TextColumn get insulinType. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** text()(); zapisující cesta předává svůj typ a spotřebitelé mají vlastní rozlišení rapid/ostatní. Omezení: bez enumového CHECK.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Komentář rapid|long|mixed není vynucený seznam. Jiné řetězce tato deklarace automaticky neodmítá.

**Volající a návaznosti:** Ruční zápis, DAO updateTypeFields, synchronizace a IobCalculator._isRapid.

**Čas a souběh:** Změna typu může změnit výběr spotřebitele; getter sám žádné IOB ani statistiku nepočítá.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-2961a70cd2b48519"></a>
### `InsulinDosesTable.insulinName`

**ID:** `SYMBOL-2961a70cd2b48519` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:14`.

```dart
TextColumn get insulinName
```

Deklaruje povinný název inzulinu uložený u dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový název.

**Výsledek a jednotky:** TextColumn get insulinName. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** text()(); předává se konkrétní text, nikoli automaticky reference na živý katalog. Omezení: bez UNIQUE/FK a seznamu povolených názvů.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Samotný getter text nenormalizuje, neopravuje a nedokládá skutečně použité léčivo.

**Volající a návaznosti:** Ruční _save, DAO updateTypeFields; IobCalculator používá název i při fallbacku podtypu.

**Čas a souběh:** Název historické dávky se nemusí shodovat s právě zvoleným perem.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-e9c8df04f8b4bd4d"></a>
### `InsulinDosesTable.timestamp`

**ID:** `SYMBOL-e9c8df04f8b4bd4d` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:15`.

```dart
DateTimeColumn get timestamp
```

Deklaruje čas zaznamenané dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: DateTime, okamžik události.

**Výsledek a jednotky:** DateTimeColumn get timestamp. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** dateTime()(); čas události se liší od místního vytvoření nebo aktualizace řádku. Omezení: bez automatického now a kontroly budoucnosti.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Getter nevynucuje UTC, správné hodiny nebo historii časového pásma; serializaci přenechává Driftu.

**Volající a návaznosti:** Intervalové a IOB dotazy, ruční _save a import pera; SyncService odesílá UTC ISO čas.

**Čas a souběh:** Časové okno a vyřazení budoucí dávky patří konkrétním dotazům nebo IOB výpočtu.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-0354b8f49c210aa0"></a>
### `InsulinDosesTable.source`

**ID:** `SYMBOL-0354b8f49c210aa0` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:16`.

```dart
TextColumn get source
```

Deklaruje textové označení vstupního zdroje dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový kód původu.

**Výsledek a jednotky:** TextColumn get source. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** text()(); ověřené zapisovací cesty předávají například manual a novopen6. Omezení: bez enumového CHECK.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Komentář novopen6|manual|mock neuzavírá množinu hodnot a neověřuje autenticitu zařízení ani kvalitu údajů.

**Volající a návaznosti:** Ruční _save, pen_scan_helper a synchronizační payload.

**Čas a souběh:** Je uloženým atributem řádku, nikoli důkazem nynější dostupnosti připojení.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-8c17468e32055290"></a>
### `InsulinDosesTable.penSerial`

**ID:** `SYMBOL-8c17468e32055290` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:17`.

```dart
TextColumn get penSerial
```

Deklaruje případné uložené sériové označení pera.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový identifikátor pera.

**Výsledek a jednotky:** TextColumn get penSerial. Nullable=true, bez vlastního defaultu.

**Postup a omezení schématu:** text().nullable()(); NULL se liší od prázdného řetězce a getter nic neořezává. Omezení: bez UNIQUE/FK, neprázdnosti a formátového pravidla.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** NULL znamená chybějící uložené označení, nikoli jistě ruční dávku nebo neexistenci pera.

**Volající a návaznosti:** Import pera, DAO getLastRapidPenSerial, countByPenSerial, deleteByPenSerial a updateTypeFields.

**Čas a souběh:** Pomáhá hledání historických dávek; nevyšetřuje současné vlastnictví pera.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-11758dffce1110b4"></a>
### `InsulinDosesTable.idempotencyKey`

**ID:** `SYMBOL-11758dffce1110b4` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:18`.

```dart
TextColumn get idempotencyKey
```

Deklaruje povinný textový klíč pro opakované přijetí či nalezení dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový klíč.

**Výsledek a jednotky:** TextColumn get idempotencyKey. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** text().unique()(); klíč nevyrábí a nevynucuje rovnost s localUuid. Omezení: druhý samostatný UNIQUE.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Místní ochrana přesné hodnoty není obecný důkaz stejné klinické události ani záruka serverové idempotence.

**Volající a návaznosti:** DAO findByIdempotencyKey, ruční _save, import pera; SyncService odesílá idempotency_key.

**Čas a souběh:** Běžný místní tombstone klíč zachová pro další rozpoznání; fyzický výmaz jej odstraní.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-c79146dec37afd17"></a>
### `InsulinDosesTable.note`

**ID:** `SYMBOL-c79146dec37afd17` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:19`.

```dart
TextColumn get note
```

Deklaruje volitelnou poznámku k dávce.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: text.

**Výsledek a jednotky:** TextColumn get note. Nullable=true, bez vlastního defaultu.

**Postup a omezení schématu:** text().nullable()(); nezaměňuje prázdný text a NULL. Trim a převod prázdného textu na NULL provádí až ruční _save. Omezení: bez délkového pravidla v getteru.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Povolení pole není garancí, že každá pozdější úprava vyvolá odeslání; rozhoduje konkrétní zapisovací a potvrzovací cesta.

**Volající a návaznosti:** Ruční formulář, editor dávky, zobrazení a synchronizační payload.

**Čas a souběh:** Aktuální InsulinDoseDao._stejnyObsah pro push potvrzení poznámku neporovnává.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-fca613f907cc3070"></a>
### `InsulinDosesTable.insulinSubtype`

**ID:** `SYMBOL-fca613f907cc3070` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:21`.

```dart
TextColumn get insulinSubtype
```

Deklaruje případný podtyp inzulinu uložený u konkrétní dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový kód podtypu.

**Výsledek a jednotky:** TextColumn get insulinSubtype. Nullable=true, bez vlastního defaultu.

**Postup a omezení schématu:** text().nullable()(); ruční rapid cesta uloží podtyp a nerapid NULL. IOB upřednostní nenull neprázdný podtyp řádku. Omezení: bez enumu/FK a vynuceného vztahu k insulinType.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** NULL neznamená nulové IOB: spotřebitel má další fallbacky. Kód podtypu není validační důkaz účinkového profilu.

**Volající a návaznosti:** Ruční _save, import pera, updateTypeFields a IobCalculator.calculateIobPresne.

**Čas a souběh:** Uložení per-dávka může zachovat historický údaj; schema ale nezakazuje pozdější změnu pole.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-bad2e6db65405d15"></a>
### `InsulinDosesTable.mealEventId`

**ID:** `SYMBOL-bad2e6db65405d15` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:26`.

```dart
IntColumn get mealEventId
```

Deklaruje případné serverové ID přiřazené jídelní události.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: serverový identifikátor jídelní události.

**Výsledek a jednotky:** IntColumn get mealEventId. Nullable=true, bez vlastního defaultu.

**Postup a omezení schématu:** integer().nullable()(); updateMealEventId ukládá předané serverové ID nebo NULL. ulozitZamerVazby může mít NULL, dokud jídlo serverové ID nemá. Omezení: bez lokální FK/UNIQUE a omezení rapid nebo prime.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Není místním meal_events.local_id. NULL sám neprokazuje korekční dávku ani neexistenci jídla. Getter nepáruje automaticky.

**Volající a návaznosti:** DAO updateMealEventId/ulozitZamerVazby; Deník volá watchByMealEventId(serverMealEventId); serverový import.

**Čas a souběh:** Lokální UUID jídla a čekající záměr mohou být zvlášť ve frontě, zatímco tento sloupec zůstává NULL.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-0ded37c7b45f5062"></a>
### `InsulinDosesTable.bolusSuggestionId`

**ID:** `SYMBOL-0ded37c7b45f5062` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:32`.

```dart
IntColumn get bolusSuggestionId
```

Deklaruje případný uložený odkaz na návrh kalkulačky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: identifikátor návrhu.

**Výsledek a jednotky:** IntColumn get bolusSuggestionId. Nullable=true, bez vlastního defaultu.

**Postup a omezení schématu:** integer().nullable()(); ruční _save může převzít návrh pro rapid bez backfillu. TTL kontroluje _peekPendingSuggestionId, nikoli schema. Omezení: bez lokální FK/UNIQUE a vlastní expirace.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** NULL pouze dokládá chybějící uložený odkaz. Neprokazuje, že návrh nebyl zobrazen či použit. Nenull není potvrzení serverem nebo fyzického podání.

**Volající a návaznosti:** Ruční _save/_peekPendingSuggestionId, import pera, DAO nastavitNavrhNoveDavce a SyncService payload.

**Čas a souběh:** Ruční helper odmítne stáří >30 minut, chybějící ID nebo chybu. Uložený sloupec potom automaticky neexpiruje.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-c3d561c2f60a07fb"></a>
### `InsulinDosesTable.isPrime`

**ID:** `SYMBOL-c3d561c2f60a07fb` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:34`.

```dart
BoolColumn get isPrime
```

Deklaruje označení záznamu jako prostřik/průtok pera.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: boolean.

**Výsledek a jednotky:** BoolColumn get isPrime. Nullable=false, vlastní default=false.

**Postup a omezení schématu:** boolean().withDefault(false)(); samotný getter nic nefiltruje. calculateIobPresne explicitně přeskočí dose.isPrime. Omezení: generovaný CHECK is_prime IN (0,1).

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Komentář excluded from statistics není univerzální vlastnost tabulky; každé čtení musí doložit vlastní filtr. False není potvrzení podání.

**Volající a návaznosti:** DAO updateDoseFields/_stejnyObsah, synchronizační payload a IobCalculator.

**Čas a souběh:** Údaj může změnit editor. Migrační větev from<12 označí nesmazané prime řádky pending.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-2925944aabd13b92"></a>
### `InsulinDosesTable.isDeleted`

**ID:** `SYMBOL-2925944aabd13b92` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:36`.

```dart
BoolColumn get isDeleted
```

Deklaruje samostatný příznak místního smazání dávky.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: boolean.

**Výsledek a jednotky:** BoolColumn get isDeleted. Nullable=false, vlastní default=false.

**Postup a omezení schématu:** boolean().withDefault(false)(); nezávisí na textu syncStatus. markDeletedLocally píše true/deleted, finalizeDeleted ponechá true a přepne synced. Omezení: generovaný CHECK is_deleted IN (0,1).

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Schema nevynucuje správnou kombinaci se syncStatus a samo řádek neskryje. Fyzický výmaz může odstranit i tombstone.

**Volající a návaznosti:** Viditelné a IOB výběry DAO, lokální/serverové tombstony; fyzicky deleteByPenSerial a wipeAllHealthData.

**Čas a souběh:** Řádek i idempotencyKey mohou zůstat po potvrzení smazání. Getter sám žádný řádek neodstraňuje.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-0b972996fcef484c"></a>
### `InsulinDosesTable.syncStatus`

**ID:** `SYMBOL-0b972996fcef484c` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:38`.

```dart
TextColumn get syncStatus
```

Deklaruje pracovní stav místního záznamu pro synchronizační tok.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: textový stav.

**Výsledek a jednotky:** TextColumn get syncStatus. Nullable=false, vlastní default="pending".

**Postup a omezení schématu:** text().withDefault('pending')(); DAO navíc používá pending_update,deleted,synced,rejected a deleted_unresolved. Omezení: bez enumu a vztahového CHECK k isDeleted/serverId.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Deklarace nemá trigger přepínající stav při změně množství nebo poznámky. Synced není důkaz přijetí všech pozdějších místních úprav.

**Volající a návaznosti:** Pending/deletion výběry, ACK, odmítnutí a finální tombstony DAO; vyšší SyncService.

**Čas a souběh:** Default znamená čekající práci, nikoli běžící transport. Synced může patřit i tombstonu nebo řádku se serverId=0.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-256fc2c99a2cd419"></a>
### `InsulinDosesTable.createdAtLocal`

**ID:** `SYMBOL-256fc2c99a2cd419` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:40`.

```dart
DateTimeColumn get createdAtLocal
```

Deklaruje místní čas vytvoření záznamu.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: DateTime, metadata vytvoření.

**Výsledek a jednotky:** DateTimeColumn get createdAtLocal. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** dateTime()(); ukládá čas předaný zapisovatelem, nikoli automaticky čas historické dávky. Omezení: bez automatického now, neměnnosti a vazby na timestamp.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Není časem podání ani přijetí serverem; getter nevynucuje UTC, monotónnost nebo automatické doplnění.

**Volající a návaznosti:** Ruční formulář, import pera a serverový import; getPending řadí createdAtLocal vzestupně.

**Čas a souběh:** Historická dávka může mít starší timestamp než vznik lokálního řádku. Schema nezaručuje shodu s updatedAtLocal.

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).

<a id="symbol-d6ce9a96d6bf1b10"></a>
### `InsulinDosesTable.updatedAtLocal`

**ID:** `SYMBOL-d6ce9a96d6bf1b10` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/insulin_doses_table.dart:41`.

```dart
DateTimeColumn get updatedAtLocal
```

Deklaruje místní čas poslední explicitně zapsané změny.

**Vstupy:** Bez argumentů; Drift schema builder. Jednotka/význam: DateTime, metadata aktualizace.

**Výsledek a jednotky:** DateTimeColumn get updatedAtLocal. Nullable=false, bez vlastního defaultu.

**Postup a omezení schématu:** dateTime()(); zapisující cesta údaj aktualizuje pouze tehdy, když ho sama předá. Omezení: bez automatického update triggeru a pořadového CHECK.

**Vedlejší účinky:** Pouze deklarace sloupce; žádný samostatný runtime/SQL případ nebo síťový účinek.

**Chyby a meze:** Změna jiného pole nezaručuje aktualizaci tohoto času. Metadata nejsou obecnou náhradou obsahového compare-and-set.

**Volající a návaznosti:** Mark/update/finalize helpery DAO; getPendingDeletes řadí updatedAtLocal vzestupně.

**Čas a souběh:** Obsahový ACK se o pole neopírá; při svém úspěchu explicitně zapisuje DateTime.now().

**Ověření:** celé vlastní tělo přečtené a přesně syntakticky lokalizované; source-only, nové aplikační/SQL případy 0.

**Kontext:** [uložení, klíče, stavy a migrace](../../technika/inzulinove-davky-schema.md).
