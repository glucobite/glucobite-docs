# Reference místního úložiště glykémie

[Reference](../README.md) · [Místní glykémie a odmítnutí](../../technika/glykemie-uloziste-a-odmitnuti.md) · [Uživatelský postup](../../uzivatel/synchronizace.md)

Úplný významový přezkum souboru ze snímku 20. října 2026. Společná sada 27 kontrol vykonává pouze potvrzovací helper a vybrané DAO/UI metody s RAM závislostmi. Skutečný Drift, Flutter, plugin a telefon se nepoužily; ostatní definice jsou ověřené čtením.

## Modul `mobile/lib/data/local/dao/glucose_reading_dao.dart`

<a id="symbol-6dbc882f192db601"></a>
### `GlucoseReadingDao`

**ID:** `SYMBOL-6dbc882f192db601` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:7`

```dart
class GlucoseReadingDao
```

Spravuje místní řádky glykémie pro grafy, výběr zdroje, Deník a synchronizaci.

**Vstupy, výsledek, účinky a meze:** Drift DatabaseAccessor nad AppDatabase používá vygenerovaný mixin tabulky. Poskytuje jednorázové Future dotazy i živé Stream výstupy, vkládání, změny synchronizačního stavu a serverové tombstony. Sám neprovádí síť, nepočítá dávku ani nevybírá definitivní aktuální CGM podle priority; k tomu slouží další vrstvy. Obecné dotazy mají různá pravidla: např. kontroly existence nefiltrují tombstony. Časy jsou DateTime; value je hodnota glykémie v mmol/l. Nové dokumentační ověření vykonalo pouze metody klíčů odmítnutí s RAM query nosičem, ostatní těla jsou staticky přezkoumaná.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `glucose_reading_dao.dart` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): RUN8 B11 (5. 11. 2026) přidává úpravu a smazání ruční glykémie (jen `source == 'manual'`): stavy `stavCekaOprava = 'pending_update'` a `stavCekaSmazani = 'deleted'`, metody `upravitRucni`, `smazatRucni`, `getRucniCekajiciOprava`, `getRucniCekajiciSmazani`, `potvrditOdeslaniUpravy`, `vratitNaZalozeni`, `potvrditSmazani`, `prijmoutSmazaniZeServeru` a `oznacitZmenuOdmitnutou`. `markSynced` čekající úpravu nebo smazání nepřepíše na `synced`, jen doplní `serverId`.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-7856b66cc265cc35"></a>
### `GlucoseReadingDao.new`

**ID:** `SYMBOL-7856b66cc265cc35` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:10`

```dart
GlucoseReadingDao(super.db)
```

Připojí DAO k předané databázi aplikace.

**Vstupy, výsledek, účinky a meze:** Konstruktor předá db nadtřídě. Sám soubor DB neotevírá, nenastavuje vlastní účet ani nevytváří migraci. Životní cyklus databáze a výměnu účtu vlastní nadřazená sestava závislostí.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-b2974202bc352468"></a>
### `GlucoseReadingDao.watchRecent`

**ID:** `SYMBOL-b2974202bc352468` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:12`

```dart
Stream<List<GlucoseReadingRow>> watchRecent({int limit = 200})
```

Sleduje poslední nesmazané glykémie pro přehled.

**Vstupy, výsledek, účinky a meze:** Vrací Stream<List\<GlucoseReadingRow>> přes watch. Filtr isDeleted=false, řazení timestamp sestupně, limit default 200. Nemá filtr source, calibration ani syncStatus; nejde o rozhodnutí o prioritě senzoru. Nevaliduje kladnost limitu. Chyby emituje databázová vrstva.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-d869ba10fc063f7b"></a>
### `GlucoseReadingDao.watchRecent.@where:1`

**ID:** `SYMBOL-d869ba10fc063f7b` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:15`

```dart
(t)
```

Vynechá měření označená jako smazaná.

**Vstupy, výsledek, účinky a meze:** Vrací Drift výraz isDeleted=false pro watchRecent; nejde o filtrování již načteného seznamu.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-e8c8d7455300fbc2"></a>
### `GlucoseReadingDao.watchRecent.@callback:1`

**ID:** `SYMBOL-e8c8d7455300fbc2` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:16`

```dart
(t)
```

Řadí sledovaná měření od nejnovějšího.

**Vstupy, výsledek, účinky a meze:** Vrací OrderingTerm.desc(timestamp); shodný čas nemá další explicitní řadicí klíč.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-687161d2eb9c02ca"></a>
### `GlucoseReadingDao.getByTimeRange`

**ID:** `SYMBOL-687161d2eb9c02ca` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:21`

```dart
Future<List<GlucoseReadingRow>> getByTimeRange({
    required DateTime from,
    required DateTime to,
  })
```

Načte nesmazané glykémie včetně obou hranic období.

**Vstupy, výsledek, účinky a meze:** Povinné from/to jsou DateTime. Spojí isDeleted=false, timestamp>=from a <=to; řadí vzestupně pro graf. Future seznam nemá limit ani kontrolu from<=to. Zdroj, kalibrace a stav synchronizace se zde nerozlišují.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-5f4485d4c8f5f7cf"></a>
### `GlucoseReadingDao.getByTimeRange.@where:1`

**ID:** `SYMBOL-5f4485d4c8f5f7cf` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:28`

```dart
(t)
```

Spojí nesmazaný stav s inkluzivním časovým rozsahem.

**Vstupy, výsledek, účinky a meze:** Vrací průnik tří Drift výrazů; mezní měření přesně ve from i to zůstává zahrnuté.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-97544f690d8c7fde"></a>
### `GlucoseReadingDao.getByTimeRange.@callback:1`

**ID:** `SYMBOL-97544f690d8c7fde` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:33`

```dart
(t)
```

Řadí interval měření chronologicky.

**Vstupy, výsledek, účinky a meze:** Vrací OrderingTerm.asc(timestamp); graf dostává starší body před novějšími.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-57b25ff1bad1b74d"></a>
### `GlucoseReadingDao.watchLastHours`

**ID:** `SYMBOL-57b25ff1bad1b74d` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:37`

```dart
Stream<List<GlucoseReadingRow>> watchLastHours(int hours)
```

Sleduje měření od jednorázově vypočtené časové hranice.

**Vstupy, výsledek, účinky a meze:** Při zavolání spočte cutoff=DateTime.now()-Duration(hours:hours), pak watch nesmazaných timestamp>=cutoff, vzestupně. Horní hranici nepřidává. Hranice se samotným průběhem času neposouvá; pro nové klouzavé okno musí volající dotaz založit znovu. Záporný počet hodin sám neodmítá.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-0a135d28d0b0f48b"></a>
### `GlucoseReadingDao.watchLastHours.@where:1`

**ID:** `SYMBOL-0a135d28d0b0f48b` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:42`

```dart
(t)
```

Vymezí nesmazané body od zachyceného cutoff.

**Vstupy, výsledek, účinky a meze:** Uzavírá čas z okamžiku založení streamu; při pozdější změně dat znovu nepřepočítává DateTime.now.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-9bcbb111775a56c6"></a>
### `GlucoseReadingDao.watchLastHours.@callback:1`

**ID:** `SYMBOL-9bcbb111775a56c6` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:46`

```dart
(t)
```

Řadí hodinový přehled vzestupně podle času.

**Vstupy, výsledek, účinky a meze:** Vrací OrderingTerm.asc(timestamp) pro původní databázový dotaz.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-0f5d2aa48ccbbe71"></a>
### `GlucoseReadingDao.insertReading`

**ID:** `SYMBOL-0f5d2aa48ccbbe71` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:50`

```dart
Future<int> insertReading(GlucoseReadingsTableCompanion entry)
```

Vloží jeden předaný záznam glykémie.

**Vstupy, výsledek, účinky a meze:** Deleguje do into(glucoseReadingsTable).insert(entry) a vrací Future\<int> lokálního identifikátoru. Doplňující validaci hodnoty, původu nebo času zde neprovádí; uplatní se companion a databázová omezení. Chyba se propaguje.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-8df5d9000ed4b610"></a>
### `GlucoseReadingDao.insert`

**ID:** `SYMBOL-8df5d9000ed4b610` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:55`

```dart
Future<int> insert(GlucoseReadingsTableCompanion entry)
```

Nabízí stejné vložení pod obecným názvem.

**Vstupy, výsledek, účinky a meze:** Toto tělo stejně jako insertReading volá into(...).insert(entry), nic navíc nepřidává. Používá se mimo jiné pro ruční zadání. Nevytváří síťovou synchronizaci samo.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-9c87a189c7cb1917"></a>
### `GlucoseReadingDao.insertBatch`

**ID:** `SYMBOL-9c87a189c7cb1917` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:60`

```dart
Future<void> insertBatch(List<GlucoseReadingsTableCompanion> entries)
```

Předá více companion záznamů do dávkového zápisu Drift.

**Vstupy, výsledek, účinky a meze:** Přijímá List\<GlucoseReadingsTableCompanion>, vrací Future\<void> z batch. Neobsahuje vlastní deduplikaci, časovou kontrolu ani obsluhu chyby. Skutečná DB dávka v nové dokumentační sadě nebyla spuštěna.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-2072030780d9e92b"></a>
### `GlucoseReadingDao.insertBatch.@batch:1`

**ID:** `SYMBOL-2072030780d9e92b` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:62`

```dart
(b)
```

Naplní databázovou dávku příkazem insertAll.

**Vstupy, výsledek, účinky a meze:** Uzavírá původní entries a předává je b.insertAll nad tabulkou glykémie. Sám nepočítá počet vložených řádků a nevybírá konfliktovou politiku.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-ee40d7c1d59bffea"></a>
### `GlucoseReadingDao.getPending`

**ID:** `SYMBOL-ee40d7c1d59bffea` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:67`

```dart
Future<List<GlucoseReadingRow>> getPending({
    int limit = 500,
    Set<String> bezZdroju = const <String>{},
  })
```

Vybere místní glykémie čekající na odeslání.

**Vstupy, výsledek, účinky a meze:** Nesmazané syncStatus=pending, seřazené createdAtLocal vzestupně, limit default 500. Volitelná množina bezZdroju vyloučí source přímo v SQL před limitem; prázdná nepřidá omezení zdroje. Řádky rejected se nevracejí. Nic nemaže, neoznačuje jako odeslané a nesleduje prioritní zdroj aktuálního CGM.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-9b43bc8c860b6179"></a>
### `GlucoseReadingDao.getPending.@where:1`

**ID:** `SYMBOL-9b43bc8c860b6179` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:78`

```dart
(t)
```

Sestaví základní a volitelný zdrojový filtr odesílací fronty.

**Vstupy, výsledek, účinky a meze:** Základ isDeleted=false a syncStatus=pending; při neprázdné bezZdroju přidá source.isNotIn. Díky tomu vyloučený starý zdroj nezabírá limit výsledků.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-3892a6f6cf69c1f0"></a>
### `GlucoseReadingDao.getPending.@callback:1`

**ID:** `SYMBOL-3892a6f6cf69c1f0` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:85`

```dart
(t)
```

Upřednostní nejdříve místně vytvořené čekající řádky.

**Vstupy, výsledek, účinky a meze:** Řadí createdAtLocal vzestupně, nikoli čas samotného měření.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-5e13992bf073711a"></a>
### `GlucoseReadingDao.markRejectedIfPending`

**ID:** `SYMBOL-5e13992bf073711a` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:97`

```dart
Future<int> markRejectedIfPending(String localUuid)
```

Označí dosud čekající nesmazaný řádek jako trvale odmítnutý.

**Vstupy, výsledek, účinky a meze:** Podle localUuid aktualizuje jen isDeleted=false a syncStatus=pending. Zapíše stav rejected a DateTime.now do updatedAtLocal, vrací Future\<int> počtu změněných řádků. Samotnou glykémii nemaže ani nemění její hodnotu. Pokud už jiná cesta stav změnila, filtr dovolí nulový výsledek. Nový čas je součástí klíče pozdějšího potvrzení.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-db7a745b826cdd7b"></a>
### `GlucoseReadingDao.markRejectedIfPending.@where:1`

**ID:** `SYMBOL-db7a745b826cdd7b` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:102`

```dart
(t)
```

Omezí odmítnutí na odpovídající ještě čekající řádek.

**Vstupy, výsledek, účinky a meze:** Průnik localUuid, nesmazaného stavu a pending chrání před přepsáním již synchronizovaného nebo odstraněného záznamu.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-06052aeac7bace4b"></a>
### `GlucoseReadingDao.watchPocetOdmitnutych`

**ID:** `SYMBOL-06052aeac7bace4b` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:115`

```dart
Stream<int> watchPocetOdmitnutych()
```

Sleduje celkový počet nesmazaných řádků rejected.

**Vstupy, výsledek, účinky a meze:** selectOnly počítá localId s filtrem isDeleted=false a syncStatus=stavOdmitnuto. Výsledek mapuje na int a watchSingle; null count převádí na nulu. Neodečítá uživatelská potvrzení. Aktuální ikona používá novou variantu klíčů, takže tento starší helper není přímo počtem jejího viditelného upozornění.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-842dfd2a8fd1beff"></a>
### `GlucoseReadingDao.watchPocetOdmitnutych.@map:1`

**ID:** `SYMBOL-842dfd2a8fd1beff` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:125`

```dart
(row)
```

Převede výsledek agregace počtu na celé číslo.

**Vstupy, výsledek, účinky a meze:** Přečte dříve vytvořený výraz cnt, chybějící hodnotu nahrazuje 0. Význam odmítnutí určuje filtr nadřazeného dotazu.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-cdc39cd32ebb84b8"></a>
### `GlucoseReadingDao.watchKliceOdmitnutych`

**ID:** `SYMBOL-cdc39cd32ebb84b8` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:129`

```dart
Stream<List<String>> watchKliceOdmitnutych()
```

Sleduje identity všech aktuálně odmítnutých nesmazaných glykémií.

**Vstupy, výsledek, účinky a meze:** Filtr isDeleted=false a syncStatus=rejected, bez řazení a limitu. watch emituje řádky a map je převede na localUuid@updatedAtLocal v milisekundách. Jen čte DB, potvrzení ani měření nemění. Ikona následně odečítá potvrzené identity. Původní predikát a mapování byly vykonány nad RAM query a syntetickými řádky; skutečná Drift databáze nebyla použita.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-252bfb61f3ae1be2"></a>
### `GlucoseReadingDao.watchKliceOdmitnutych.@where:1`

**ID:** `SYMBOL-252bfb61f3ae1be2` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:139`

```dart
(t)
```

Omezí seznam potvrditelných identit na platné rejected řádky.

**Vstupy, výsledek, účinky a meze:** Vrací isDeleted=false & syncStatus=stavOdmitnuto. Pending, synced i smazaná rejected měření v novém RAM scénáři zůstala mimo výsledek.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-ea678bc13ce374b7"></a>
### `GlucoseReadingDao.watchKliceOdmitnutych.@map:1`

**ID:** `SYMBOL-ea678bc13ce374b7` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:145`

```dart
(rows)
```

Vytvoří seznam klíčů z aktuálních odmítnutých řádků.

**Vstupy, výsledek, účinky a meze:** Pro každý řádek volá klicOdmitnuti(localUuid, updatedAtLocal), zachová pořadí dodané DB. Neodstraňuje duplicitní klíče a nevytváří další DB zápis.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-384615ae9cdff310"></a>
### `GlucoseReadingDao.klicOdmitnuti`

**ID:** `SYMBOL-384615ae9cdff310` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:151`

```dart
static String klicOdmitnuti(String localUuid, DateTime updatedAtLocal)
```

Spojí identitu měření a čas poslední místní změny.

**Vstupy, výsledek, účinky a meze:** Vrací přesný řetězec localUuid@millisecondsSinceEpoch. Časové pásmo téhož okamžiku nemění epochu. Změna času vytvoří jiný klíč, shodné UUID a čas další odmítnutí neodliší. Komentář zdroje upozorňuje na sekundovou přesnost ukládání Drift; skutečná serializace času není v této RAM sadě ověřená. Nevaliduje neprázdnost UUID.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-a04566b917dbcd59"></a>
### `GlucoseReadingDao.markSynced`

**ID:** `SYMBOL-a04566b917dbcd59` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:155`

```dart
Future<int> markSynced({
    required String localUuid,
    required int serverId,
  })
```

**Změna z 5. listopadu 2026:** podle UUID doplní serverové ID a zachová čekající opravu nebo smazání. Aktuální tělo je na řádcích 162–189; [úplný nový kontrakt](rucni-glykemie-dao-zmeny.md#symbol-a04566b917dbcd59) navazuje na tuto historickou kartu.

**Vstupy, výsledek, účinky a meze — nová úzká změna:** V transakci pro shodné localUuid a stav mimo pending_update/deleted zapíše serverId, synced a místní čas. Pro stejné UUID ve stavu pending_update/deleted zapíše jen serverId. Vrací součet počtů obou aktualizací. Neomezuje source, kalibraci nebo isDeleted a neřeší celou síťovou revizi. Starý přezkum ostatních metod se neopakuje.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-0e688a54c57d4137"></a>
### `GlucoseReadingDao.markSynced.@where:1`

**ID:** `SYMBOL-0e688a54c57d4137` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:349`

```dart
(t)
```

**Změna z 5. listopadu 2026:** první filtr potvrzení vyžaduje UUID a vylučuje čekající opravu i smazání. Aktuální callback je na řádcích 169–171; [úplný nový kontrakt](rucni-glykemie-dao-zmeny.md#symbol-0e688a54c57d4137) zachovává stejné ID.

**Vstupy, výsledek, účinky a meze — nová úzká změna:** Sestaví SQL výraz t.localUuid.equals(localUuid) AND t.syncStatus.isNotIn(_cekajiciZmenyRucni). Sama nic nezapisuje; druhá nová větev markSynced používá opačnou stavovou podmínku. Nejde o Dart filtr nad jednotlivými datovými řádky.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-60a45e9fd61dd583"></a>
### `GlucoseReadingDao.findByServerId`

**ID:** `SYMBOL-60a45e9fd61dd583` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:376`

```dart
Future<GlucoseReadingRow?> findByServerId(int serverId)
```

Vyhledá nejvýše jeden místní záznam podle serverového ID.

**Vstupy, výsledek, účinky a meze:** limit(1), getSingleOrNull. Nevynechává tombstony, rejected ani kalibrace. Vrací řádek nebo null; nejde o ověření, že řádek má být zobrazen jako aktuální CGM.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-6be3916b12f4f842"></a>
### `GlucoseReadingDao.findByServerId.@where:1`

**ID:** `SYMBOL-6be3916b12f4f842` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:379`

```dart
(t)
```

Omezí hledání na serverové ID.

**Vstupy, výsledek, účinky a meze:** Vrací t.serverId.equals(serverId); nevyhodnocuje místní UUID ani účet samostatně.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-fee428e969fc0b96"></a>
### `GlucoseReadingDao.findByLocalUuid`

**ID:** `SYMBOL-fee428e969fc0b96` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:384`

```dart
Future<GlucoseReadingRow?> findByLocalUuid(String localUuid)
```

Vyhledá nejvýše jeden místní záznam podle místního UUID.

**Vstupy, výsledek, účinky a meze:** limit(1), getSingleOrNull. Vrací i uložený smazaný či odmítnutý řádek, pokud odpovídá. Přístup k databázi správného účtu zajišťuje okolní vlastnictví AppDatabase.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-d2763912d1e9bca9"></a>
### `GlucoseReadingDao.findByLocalUuid.@where:1`

**ID:** `SYMBOL-d2763912d1e9bca9` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:387`

```dart
(t)
```

Omezí hledání na místní UUID.

**Vstupy, výsledek, účinky a meze:** Vrací rovnost localUuid bez dalších stavových podmínek.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-9965cee71627d8f2"></a>
### `GlucoseReadingDao.getLastReading`

**ID:** `SYMBOL-9965cee71627d8f2` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:392`

```dart
Future<GlucoseReadingRow?> getLastReading()
```

Najde poslední nesmazané měření libovolného zdroje.

**Vstupy, výsledek, účinky a meze:** Řazení timestamp sestupně, limit 1, Future řádek nebo null. Neaplikuje prioritu zdrojů, kalibraci ani požadavek čerstvosti. Slouží mimo jiné k detekci mezer; pro zobrazenou/kalkulační glykémii je potřeba getRecentForArbitration a CGM selektor.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-619b707f2f7d4b39"></a>
### `GlucoseReadingDao.getLastReading.@where:1`

**ID:** `SYMBOL-619b707f2f7d4b39` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:402`

```dart
(t)
```

Vyřadí tombstony z obecně posledního měření.

**Vstupy, výsledek, účinky a meze:** Filtruje jen isDeleted=false. Neznamená to způsobilost bodu pro kalkulačku.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-b7da789713ea1b61"></a>
### `GlucoseReadingDao.getLastReading.@callback:1`

**ID:** `SYMBOL-b7da789713ea1b61` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:403`

```dart
(t)
```

Vybere nejnovější čas pro dotaz s limitem jedna.

**Vstupy, výsledek, účinky a meze:** Vrací OrderingTerm.desc(timestamp); shodné časy nemají další explicitní prioritu zdrojů.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-5a215a89472c8121"></a>
### `GlucoseReadingDao.getRecentForArbitration`

**ID:** `SYMBOL-5a215a89472c8121` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:408`

```dart
Future<List<GlucoseReadingRow>> getRecentForArbitration({
    Duration lookback = const Duration(minutes: 45),
    int limit = 200,
  })
```

Načte kandidáty pro navazující rozhodnutí o zdroji CGM.

**Vstupy, výsledek, účinky a meze:** cutoff=DateTime.now()-lookback, default 45 minut; nesmazané timestamp>=cutoff, sestupně, limit default 200. Filtr neodstraňuje kalibrace ani nevyžaduje konkrétní source nebo syncStatus; toto rozhodování patří selektoru. Cutoff je spodní hranice, nikoli kontrola budoucího času. Návrat není sám konečné aktuální měření.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-89b0cb07246de254"></a>
### `GlucoseReadingDao.getRecentForArbitration.@where:1`

**ID:** `SYMBOL-89b0cb07246de254` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:424`

```dart
(t)
```

Vymezí nesmazané kandidáty od časové hranice.

**Vstupy, výsledek, účinky a meze:** Vrací isDeleted=false & timestamp>=cutoff. Horní časový limit ani kalibrační podmínka zde nejsou.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-da5f0e530e033dfa"></a>
### `GlucoseReadingDao.getRecentForArbitration.@callback:1`

**ID:** `SYMBOL-da5f0e530e033dfa` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:428`

```dart
(t)
```

Řadí kandidáty před omezením jejich počtu.

**Vstupy, výsledek, účinky a meze:** timestamp sestupně zajistí předání novějších bodů; pořadí nevyjadřuje uživatelskou prioritu senzoru.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-9c6dfef15c568a6b"></a>
### `GlucoseReadingDao.existsByTimestamp`

**ID:** `SYMBOL-9c6dfef15c568a6b` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:433`

```dart
Future<bool> existsByTimestamp(DateTime timestamp)
```

Zjistí, zda tabulka obsahuje jakýkoli řádek se stejným časem.

**Vstupy, výsledek, účinky a meze:** Agreguje počet localId nad přesnou rovností timestamp, výsledek count??0 porovná >0. Nezohledňuje source, isDeleted ani kalibraci. Není univerzální deduplikací souběžných senzorů; pro zdrojově rozlišené použití je samostatná metoda.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-4b88bc481905d8e0"></a>
### `GlucoseReadingDao.existsByTimestamp.@map:1`

**ID:** `SYMBOL-4b88bc481905d8e0` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:438`

```dart
(row)
```

Přečte počet řádků pro kontrolu časové duplicity.

**Vstupy, výsledek, účinky a meze:** Vrací row.read(localId.count()); null zpracuje až vnější metoda. Sama nevrací bool ani nemaže duplicitní data.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-867637e1d782ab0f"></a>
### `GlucoseReadingDao.existsByTimestampAndSource`

**ID:** `SYMBOL-867637e1d782ab0f` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:443`

```dart
Future<bool> existsByTimestampAndSource(
      DateTime timestamp, String source,)
```

Kontroluje časovou duplicitu pouze uvnitř téhož zdroje.

**Vstupy, výsledek, účinky a meze:** Počet řádků s timestamp a source, bez filtru isDeleted, se převádí na bool >0. Umožní zachovat Libre a Dexcom měření stejného okamžiku jako různé zdroje. Nenormalizuje řetězec source ani nezaokrouhluje čas.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-675b8facf959e4b3"></a>
### `GlucoseReadingDao.existsByTimestampAndSource.@map:1`

**ID:** `SYMBOL-675b8facf959e4b3` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:457`

```dart
(row)
```

Přečte agregaci zdrojově rozlišené duplicity.

**Vstupy, výsledek, účinky a meze:** Vrací nullable počet podle stejného výrazu localId.count(); vnější metoda zpracuje null jako nulu.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-7768b58c076774c6"></a>
### `GlucoseReadingDao.getRecentBySource`

**ID:** `SYMBOL-7768b58c076774c6` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:462`

```dart
Future<List<GlucoseReadingRow>> getRecentBySource(
    String source, {
    int limit = 12,
  })
```

Načte krátkou historii jednoho zdroje.

**Vstupy, výsledek, účinky a meze:** Nesmazané řádky source==předaná hodnota, timestamp sestupně, limit default 12. Nemá časovou spodní mez ani samostatný filtr kalibrace či syncStatus. Nepředstavuje rozhodování mezi zdroji; používá se pro detail konkrétního senzoru.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-7b31e6a1f4ba35e5"></a>
### `GlucoseReadingDao.getRecentBySource.@where:1`

**ID:** `SYMBOL-7b31e6a1f4ba35e5` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:472`

```dart
(t)
```

Spojí nesmazaný stav s přesným názvem zdroje.

**Vstupy, výsledek, účinky a meze:** Vrací dva Drift výrazy spojené &; source se neupravuje.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-8b1a3caf77768a6c"></a>
### `GlucoseReadingDao.getRecentBySource.@callback:1`

**ID:** `SYMBOL-8b1a3caf77768a6c` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:474`

```dart
(t)
```

Řadí historii zdroje od nejnovějšího měření.

**Vstupy, výsledek, účinky a meze:** Vrací OrderingTerm.desc(timestamp) před limitem výsledků.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-be3a5df8cddde828"></a>
### `GlucoseReadingDao.getManualByTimeRange`

**ID:** `SYMBOL-be3a5df8cddde828` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:482`

```dart
Future<List<GlucoseReadingRow>> getManualByTimeRange({
    required DateTime from,
    required DateTime to,
  })
```

Načte ruční nekalibrační glykémie pro Deník.

**Vstupy, výsledek, účinky a meze:** Povinné DateTime from/to včetně obou hranic. isDeleted=false, isCalibration=false, source=manual; timestamp sestupně. Nemá limit ani validaci pořadí hranic, nerozlišuje syncStatus. Nejde o obecnou historii CGM. Volá RecordHistoryCubit při zapnutém filtru ruční glykémie.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-fc9f735501d39f62"></a>
### `GlucoseReadingDao.getManualByTimeRange.@where:1`

**ID:** `SYMBOL-fc9f735501d39f62` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:493`

```dart
(t)
```

Sestaví pět podmínek ručního přehledu.

**Vstupy, výsledek, účinky a meze:** Průnik nesmazaného, nekalibračního a manual řádku s timestamp>=from a <=to. Vrací SQL výraz Drift, ne paměťový filtr již načtených dat.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-2551705e7b53d871"></a>
### `GlucoseReadingDao.getManualByTimeRange.@callback:1`

**ID:** `SYMBOL-2551705e7b53d871` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:500`

```dart
(t)
```

Řadí ruční měření v Deníku od nejnovějšího.

**Vstupy, výsledek, účinky a meze:** OrderingTerm.desc(timestamp); při shodě času bez dalšího explicitního klíče.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-72b91bc728c1b46b"></a>
### `GlucoseReadingDao.updateReading`

**ID:** `SYMBOL-72b91bc728c1b46b` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:504`

```dart
Future<bool> updateReading(GlucoseReadingsTableCompanion entry)
```

Nahradí existující řádek podle předaného companion.

**Vstupy, výsledek, účinky a meze:** Deleguje update(glucoseReadingsTable).replace(entry), vrací Future\<bool>. Sama nepřidá pending, updatedAtLocal, validaci mmol/l ani síťovou frontu. Identitu a obsah zápisu musí dodat volající podle pravidel Drift.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-306fff591b89a964"></a>
### `GlucoseReadingDao.markDeletedByServerId`

**ID:** `SYMBOL-306fff591b89a964` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:509`

```dart
Future<int> markDeletedByServerId(int serverId)
```

Promítne serverový tombstone do místního řádku.

**Vstupy, výsledek, účinky a meze:** Podle serverId zapíše isDeleted=true, syncStatus=synced a nynější updatedAtLocal. Hodnotu měření nemaže z tabulky; běžné filtrované čtecí cesty ji nezobrazí a pending ji neodešle. Neexistující ID dovoluje výsledek 0. Řádky nezajištěné serverovým ID řeší druhá metoda podle UUID.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-451a0fa4897bde52"></a>
### `GlucoseReadingDao.markDeletedByServerId.@where:1`

**ID:** `SYMBOL-451a0fa4897bde52` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:516`

```dart
(t)
```

Vybere všechny řádky odpovídající serverovému ID.

**Vstupy, výsledek, účinky a meze:** Samotná rovnost ID; nevyžaduje aktuálně nesmazaný nebo synchronizovaný stav.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-b135d106196cbdab"></a>
### `GlucoseReadingDao.markDeletedByLocalUuid`

**ID:** `SYMBOL-b135d106196cbdab` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:526`

```dart
Future<int> markDeletedByLocalUuid({
    required String localUuid,
    required int serverId,
  })
```

Propojí serverové ID a označí smazání podle místního UUID.

**Vstupy, výsledek, účinky a meze:** Povinné localUuid a serverId. Jedním update zapíše serverId, isDeleted=true, syncStatus=synced, updatedAtLocal=now. Řeší příjem tombstonu před doplněním serverového ID po pushi. Žádné existující místní UUID znamená nulu. Sám neověřuje podpis události ani účet ze sítě.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-cc2778c64fd8b89f"></a>
### `GlucoseReadingDao.markDeletedByLocalUuid.@where:1`

**ID:** `SYMBOL-cc2778c64fd8b89f` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:543`

```dart
(t)
```

Najde tombstone cíl podle původní místní identity.

**Vstupy, výsledek, účinky a meze:** Rovnost localUuid je jediný filtr; navazující write současně doplní serverId.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-b2755bd2c1f339b6"></a>
### `GlucoseReadingDao.applyServerEditByServerId`

**ID:** `SYMBOL-b2755bd2c1f339b6` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:554`

```dart
Future<int> applyServerEditByServerId({
    required int serverId,
    required double value,
    required DateTime timestamp,
    required String source,
    String? sensorSerial,
    int? rawValue,
    bool isCalibration = false,
  })
```

Promítne obsah upraveného serverového měření do telefonu.

**Vstupy, výsledek, účinky a meze:** Povinné serverId, value v mmol/l, timestamp a source; volitelné sensorSerial/rawValue a isCalibration default false. Zapíše je, nastaví isDeleted=false, syncStatus=synced a místní čas aktualizace. Nevyžaduje uvnitř metody původní synced: kontrolu proti přepsání neodeslané místní úpravy má volající. Obnoví i lokální tombstone. Vrací počet zasažených řádků, bez vlastní validace rozsahu či čerstvosti.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-9b49895e27a5227d"></a>
### `GlucoseReadingDao.applyServerEditByServerId.@where:1`

**ID:** `SYMBOL-9b49895e27a5227d` · **Umístění:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:571`

```dart
(t)
```

Vybere řádek serverové úpravy podle serverového ID.

**Vstupy, výsledek, účinky a meze:** Filtr neobsahuje syncStatus ani isDeleted; nezávislé volání metody bez kontroly okolí by tyto stavy nechránilo.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

