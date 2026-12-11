# Inzulinové dávky — reference všech 124 definic DAO

[Reference](../README.md) · [Technický kontext](../../technika/inzulinove-davky-dao.md) · [22 definic schématu](inzulinove-davky-schema.md)

Přezkum 24. října 2026: 51 metod, 70 callbacků, enum, třída a konstruktor. Později přidaná metoda `watchPosledniRychleDavky` se dvěma callbacky má [samostatnou současnou referenci](posledni-bolus-radek.md); následujících 124 původních definic tím není nově přezkoumáno ani rozšířeno na celý dnešní DAO. Všech 124 původních ID je zachováno. Rozsah důkazu je statické čtení a úzký syntaktický AST; žádný nový SQL, runtime, síťový, účtový nebo telefonní případ. Schéma má samostatnou referenci a není započteno do 124.

Zdroj: `mobile/lib/data/local/dao/insulin_dose_dao.dart` · SHA-256 `06a6a17f0151f8103216a36797702653b0d9c8323d142887953a00c5d9e2e256`.

## Obsah

- [`StavZameruVazby`](#symbol-e62d88b58bfa6361).
- [`InsulinDoseDao`](#symbol-cc9d2f4a5a313e12).
- [`InsulinDoseDao.new`](#symbol-d86d51cd40444eb7).
- [`InsulinDoseDao.watchRecent`](#symbol-bf224919ef263562).
- [`@event:insulinDao.recentVisible`](#symbol-147a675180aac280).
- [`@event:insulinDao.recentNewest`](#symbol-d5af846903e8e856).
- [`InsulinDoseDao.getByTimeRange`](#symbol-01c8eca332b6c044).
- [`@event:insulinDao.rangeVisible`](#symbol-df7c7fe88a79586d).
- [`@event:insulinDao.rangeNewest`](#symbol-aa4c94ab340ca8e2).
- [`InsulinDoseDao.insertDose`](#symbol-62c9ed20b486f1bf).
- [`InsulinDoseDao.insertBatch`](#symbol-8ceb26ec87aeff77).
- [`@event:insulinDao.batchInsertEntries`](#symbol-339072e9c250ee5d).
- [`InsulinDoseDao.getPending`](#symbol-45ef295a70a84702).
- [`@event:insulinDao.pendingUpserts`](#symbol-9661a5dbb2d9b22d).
- [`@event:insulinDao.pendingCreatedFirst`](#symbol-90b72e0b09f0714e).
- [`InsulinDoseDao.getPendingDeletes`](#symbol-f14860a78289e047).
- [`@event:insulinDao.pendingDeletes`](#symbol-36af50c592fb7eff).
- [`@event:insulinDao.pendingDeletesOldest`](#symbol-6ca9dbdebe254870).
- [`InsulinDoseDao.markSyncedIfUnchanged`](#symbol-eb171dad27a56fb4).
- [`@event:insulinDao.ackSnapshotTransaction`](#symbol-1d88f52875bc7cf4).
- [`@event:insulinDao.ackSnapshotContent`](#symbol-2086cdde1766a953).
- [`@event:insulinDao.ackFillMissingServerId`](#symbol-18bdb220c9004efa).
- [`InsulinDoseDao._stejnyObsah`](#symbol-1c66e62aa2b93768).
- [`InsulinDoseDao.markRejectedIfUnchanged`](#symbol-0b3c8975b68559c0).
- [`@event:insulinDao.rejectedSnapshotContent`](#symbol-110ca73435ac44b2).
- [`InsulinDoseDao.markDeleteUnresolved`](#symbol-01c5ef50e3774480).
- [`@event:insulinDao.unresolvedDeleteGuard`](#symbol-87d4c1d062184936).
- [`InsulinDoseDao.countNeodeslatelne`](#symbol-3f022b406286fc25).
- [`@event:insulinDao.permanentFailureRows`](#symbol-5dff8c0f90521ac5).
- [`InsulinDoseDao.watchPocetNeodeslatelnych`](#symbol-91a1b3e045185c35).
- [`@event:insulinDao.permanentFailureCountMap`](#symbol-0e846d1e4931844e).
- [`InsulinDoseDao.markDeletedLocally`](#symbol-04ccac52fc88ad8b).
- [`@event:insulinDao.deleteLocalIdGuard`](#symbol-6b3c05064becbc39).
- [`InsulinDoseDao.finalizeDeleted`](#symbol-e5c3d65863817b36).
- [`@event:insulinDao.finalizeDeleteGuard`](#symbol-180e49354ae98989).
- [`InsulinDoseDao.markDeletedFromServerIfPending`](#symbol-97489d90782c67f9).
- [`@event:insulinDao.serverPendingStatusGuard`](#symbol-10566f22912c8138).
- [`InsulinDoseDao.getRecentRapidInsulinNames`](#symbol-09d4e753bd2ec9db).
- [`@event:insulinDao.rapidNamesVisible`](#symbol-1dbcd8544724e4a0).
- [`@event:insulinDao.rapidNamesNewest`](#symbol-09ac52ca449afa43).
- [`InsulinDoseDao.markSynced`](#symbol-841f5c1ad37cb6f3).
- [`@event:insulinDao.unconditionalSyncUuidGuard`](#symbol-83a3639af1ffe4ce).
- [`InsulinDoseDao.updateServerId`](#symbol-171feeb00013eceb).
- [`@event:insulinDao.linkServerIdTransaction`](#symbol-da8d45683df227f3).
- [`@event:insulinDao.linkFirstPendingNullId`](#symbol-fd0c39fb2a00cacd).
- [`@event:insulinDao.linkServerIdByUuid`](#symbol-e8a7edcfd5924ab7).
- [`InsulinDoseDao.findByServerId`](#symbol-5f1fac1c4bc30e65).
- [`@event:insulinDao.serverIdLookup`](#symbol-9497523a8f87b088).
- [`InsulinDoseDao.findByLocalUuid`](#symbol-4194509d09e6aa04).
- [`@event:insulinDao.localUuidLookup`](#symbol-be90481cc123829e).
- [`InsulinDoseDao.findByIdempotencyKey`](#symbol-7cd0655db90dc771).
- [`@event:insulinDao.idempotencyLookup`](#symbol-f8cf2e1ece077f77).
- [`InsulinDoseDao.findNearDuplicate`](#symbol-d213e18402f0087c).
- [`@event:insulinDao.nearDuplicateGuard`](#symbol-e6b3a7867c6ba154).
- [`InsulinDoseDao.updateDose`](#symbol-b1f8edaccc875614).
- [`InsulinDoseDao.watchAll`](#symbol-b8d8d11a86e31adc).
- [`@event:insulinDao.allVisible`](#symbol-1803c1df70cecf3c).
- [`@event:insulinDao.allNewest`](#symbol-5bc1b5c1ceae942b).
- [`InsulinDoseDao.getForStatistics`](#symbol-5d7d2245584c7b14).
- [`@event:insulinDao.statisticsVisibleNonPrime`](#symbol-9532cdf8dce9d4d7).
- [`@event:insulinDao.statisticsNewest`](#symbol-bf489440b83d1e83).
- [`InsulinDoseDao.setIsPrime`](#symbol-693a70698127b54d).
- [`@event:insulinDao.manualPrimeLocalIdGuard`](#symbol-d705f3ce0d26c3d6).
- [`InsulinDoseDao.setIsPrimeByPenRule`](#symbol-5f85f6f3bdb45e34).
- [`@event:insulinDao.penPrimeTransaction`](#symbol-afd7fc7a9151ca1d).
- [`@event:insulinDao.penPrimeNeverPushed`](#symbol-19502f857e746d96).
- [`@event:insulinDao.penPrimeExistingVisible`](#symbol-cd4fa38958b14fcc).
- [`InsulinDoseDao.nastavitNavrhNoveDavce`](#symbol-879f423cbf052616).
- [`@event:insulinDao.newSuggestionGuard`](#symbol-01b4d3e63b992103).
- [`InsulinDoseDao.updateDoseFields`](#symbol-39db7406f5b14c6c).
- [`@event:insulinDao.doseEditLocalIdGuard`](#symbol-4162f02723bba9dd).
- [`InsulinDoseDao.jidloZeZameru`](#symbol-18401c8502a6b2f0).
- [`InsulinDoseDao.ulozitZamerVazby`](#symbol-fb46f90fcfdb4043).
- [`@event:insulinDao.storeLinkIntentTransaction`](#symbol-3ae09f261cd03c11).
- [`@event:insulinDao.replaceOlderLinkIntents`](#symbol-9ba960b2e4b1ae2c).
- [`InsulinDoseDao.getZameryVazby`](#symbol-d39b1288a2035d25).
- [`@event:insulinDao.linkIntentRows`](#symbol-48d75098c283fb45).
- [`@event:insulinDao.linkIntentsOldest`](#symbol-c31081a98270dcb4).
- [`InsulinDoseDao.watchZameryVazby`](#symbol-0fbbcba859790268).
- [`@event:insulinDao.linkIntentWatchRows`](#symbol-960a4f4501eb5fdf).
- [`@event:insulinDao.linkIntentStateMap`](#symbol-aa894cbd0507d4e8).
- [`InsulinDoseDao.stavZameru`](#symbol-184be966cd223dc5).
- [`InsulinDoseDao.maZamerVazby`](#symbol-5d1583d12ed20f59).
- [`@event:insulinDao.activeLinkIntentGuard`](#symbol-b6d3c7ba15b6c778).
- [`InsulinDoseDao.uzavritZamerVazby`](#symbol-5cec50e24ef6aab7).
- [`@event:insulinDao.closeLinkIntentTransaction`](#symbol-6771aa190fe74daf).
- [`@event:insulinDao.closeExactQueueRow`](#symbol-3016233623a2a3b3).
- [`@event:insulinDao.closeLinkedDoseUuid`](#symbol-9e29576f8023c8d0).
- [`InsulinDoseDao.updateMealEventId`](#symbol-d33c0f0d64fa3cdc).
- [`@event:insulinDao.mealLinkLocalIdGuard`](#symbol-c89cb3e010ad52af).
- [`InsulinDoseDao.updateTypeFields`](#symbol-fab0552026edc3dd).
- [`@event:insulinDao.serverTypeSyncedGuard`](#symbol-48cd3255318b4d2a).
- [`InsulinDoseDao.getByMealEventId`](#symbol-638022079ea63494).
- [`@event:insulinDao.mealSingleRows`](#symbol-b53bdd985c4bb4f4).
- [`@event:insulinDao.mealSingleChronological`](#symbol-cd0d79f574f613c2).
- [`InsulinDoseDao.watchByMealEventId`](#symbol-151441b3dc4d0547).
- [`@event:insulinDao.mealWatchRows`](#symbol-4a3e12ac68fa6cd5).
- [`@event:insulinDao.mealWatchChronological`](#symbol-943f7c422a672990).
- [`InsulinDoseDao.watchByMealEventIds`](#symbol-69f2411a019abe6f).
- [`@event:insulinDao.mealManyRows`](#symbol-fb045e7c499b3da4).
- [`@event:insulinDao.mealManyChronological`](#symbol-b90e1f8ece990b84).
- [`InsulinDoseDao.oknoIob`](#symbol-64e6a706fa9556db).
- [`InsulinDoseDao.getRecentForIob`](#symbol-a4ba98460daf1229).
- [`@event:insulinDao.iobRecentRows`](#symbol-ae4ac8913fc9b96b).
- [`@event:insulinDao.iobRecentNewest`](#symbol-8ac4b44b325a5505).
- [`InsulinDoseDao.getUnsyncedRecentForIob`](#symbol-4daccb42ef230e3a).
- [`@event:insulinDao.iobUnsyncedRows`](#symbol-f50fbdd78b562fb7).
- [`@event:insulinDao.iobUnsyncedNewest`](#symbol-6cd368bb6e278e6a).
- [`InsulinDoseDao.watchRecentForIob`](#symbol-1a4266e4662ec4d4).
- [`@event:insulinDao.iobWatchRows`](#symbol-8a5135b6dc9cde0f).
- [`@event:insulinDao.iobWatchNewest`](#symbol-19b9153747f15019).
- [`InsulinDoseDao.getLastRapidPenSerial`](#symbol-53501b5cad40614e).
- [`@event:insulinDao.lastRapidPenRows`](#symbol-f6d94eabb173a5e2).
- [`@event:insulinDao.lastRapidPenNewest`](#symbol-08c8d3726bc04963).
- [`InsulinDoseDao.countByPenSerial`](#symbol-cba6a54ac0e96292).
- [`@event:insulinDao.countPenSerialRows`](#symbol-4fcd53715a551700).
- [`InsulinDoseDao.deleteByPenSerial`](#symbol-87c95f0daa14969a).
- [`@event:insulinDao.deletePenSerialRows`](#symbol-474dccaa4d85f22c).
- [`InsulinDoseDao.markDeletedByServerId`](#symbol-6ec57e16557e4b2a).
- [`@event:insulinDao.serverTombstoneIdGuard`](#symbol-97e3825826cea7f3).
- [`InsulinDoseDao.markDeletedByIdempotencyKey`](#symbol-defdf8f68c5a9edc).
- [`@event:insulinDao.serverTombstoneKeyGuard`](#symbol-e4c63b2fda1cd855).
- [`InsulinDoseDao.refreshClinicalFieldsFromServer`](#symbol-66fcfb50b655a8a8).
- [`@event:insulinDao.serverClinicalSyncedGuard`](#symbol-f835063480a748ef).

<a id="symbol-e62d88b58bfa6361"></a>
### `StavZameruVazby`

**ID:** `SYMBOL-e62d88b58bfa6361` · **Druh:** `enum` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:11`.

```dart
enum StavZameruVazby
```

Vyjadřuje viditelný stav nevyřízeného ručního přiřazení dávky.

**Vstupy:** Hodnotu vybírá stavZameru podle attempts a operation.

**Výsledek:** Enum cekaPrirazeni, cekaOdparovani, odmitnuto.

**Postup a invarianty:** Přiřazení/odpárování jsou čekající směry; odmitnuto označuje attempts>=8. Nejde o syncStatus řádku dávky.

**Vedlejší účinky:** Žádný zápis.

**Chyby a limity:** Enum sám neprovádí retry ani validaci operace.

**Volající:** watchZameryVazby; record_history_page.dart zobrazuje záměry.

**Závislosti:** stavZameru; SyncQueueDao.maxSyncAttempts.

**Čas a souběh:** Odmítnutý řádek fronty zůstává čitelný, dokud ho jiná operace neodstraní.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-cc9d2f4a5a313e12"></a>
### `InsulinDoseDao`

**ID:** `SYMBOL-cc9d2f4a5a313e12` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:25`.

```dart
class InsulinDoseDao extends DatabaseAccessor<AppDatabase>
    with _$InsulinDoseDaoMixin
```

Vlastní místní dotazy nad dávkami a transakční kroky jejich synchronizace a ruční vazby na jídlo.

**Vstupy:** Sdílená AppDatabase; dávky InsulinDoseRow/Companion; sync_queue; hodiny a IobCalculator.oknoMin.

**Výsledek:** 51 metod a 70 callbacků (inventura revize pinu) nad insulin_doses a vybranými záměry sync_queue; HEAD přidává metodu `watchPosledniRychleDavky` se dvěma callbacky (`where`, `orderBy`).

**Postup a invarianty:** Odděluje čtení viditelných dávek, identitní lookup včetně tombstonů, dávkové uložení, ACK/odmítnutí, tombstone a záměr vazby. Výpočet IOB a HTTP vlastní navazující vrstvy.

**Vedlejší účinky:** Lokální DB čtení/zápisy/odběry; žádné přímé HTTP, notifikace nebo logování.

**Chyby a limity:** Nemá obecnou kontrolu účtu, userId, kladnosti či konečnosti U, časů nebo správnosti typu. Identita a odpověď serveru jsou kontrakt calleru.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `insulin_dose_dao.dart` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): `watchPosledniRychleDavky({int limit = 5})` (RUN6-IOB-BOLUS, 3. 11. 2026) vrací `Stream<List<InsulinDoseRow>>` nejnovějších dávek s `isDeleted == false`, `isPrime == false` a `insulinType == 'rapid'`, seřazených od nejnovější, nejvýš `limit`. Podmínku „ne v budoucnu“ dělá až zobrazení. Podle komentáře kódu slouží jen řádku „poslední bolus“ pod IOB; IOB ani výpočet dávky tento dotaz nečtou.

**Volající:** injection.dart:268–269; SyncService, DashboardBloc, Deník, formulář inzulinu, NFC, služby pera a připomínek.

**Závislosti:** Drift; AppDatabase; _$InsulinDoseDaoMixin; InsulinDosesTable; SyncQueueDao; IobCalculator.

**Čas a souběh:** Žije se sdílenou DB; odběry ukončují calleři. Transakce deklaruje v pěti operacích; skutečný SQL běh zde neproveden.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-d86d51cd40444eb7"></a>
### `InsulinDoseDao.new`

**ID:** `SYMBOL-d86d51cd40444eb7` · **Druh:** `constructor` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:27`.

```dart
InsulinDoseDao(super.db)
```

Předá sdílenou databázi základnímu DatabaseAccessor.

**Vstupy:** AppDatabase db přes super parametr.

**Výsledek:** Instance InsulinDoseDao se zděděným attachedDatabase.

**Postup a invarianty:** Volá zděděný konstruktor; neotevírá zde konkrétní úložiště ani síť.

**Vedlejší účinky:** Paměťová reference na DB.

**Chyby a limity:** Bez vlastní validace nebo zachycení chyby konstrukce základní třídy.

**Volající:** injection.dart:268; AppDatabase generovaný accessor; debug_page.dart:908.

**Závislosti:** DatabaseAccessor\<AppDatabase>, generovaný mixin.

**Čas a souběh:** Neřídí životní cyklus či uzavření AppDatabase.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-bf224919ef263562"></a>
### `InsulinDoseDao.watchRecent`

**ID:** `SYMBOL-bf224919ef263562` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:30`.

```dart
Stream<List<InsulinDoseRow>> watchRecent({int limit = 50})
```

Poskytne proud nejnovějších nesmazaných dávek pro přehled.

**Vstupy:** int limit=50; aktuální insulin_doses.

**Výsledek:** Stream<List\<InsulinDoseRow>>; prázdný seznam je platný výsledek.

**Postup a invarianty:** Filtruje isDeleted=false, řadí timestamp sestupně a omezuje limit. Nezavádí časové okno.

**Vedlejší účinky:** Reaktivní DB čtení.

**Chyby a limity:** Nevaliduje limit; chyby DB/odběru se nepřevádějí na prázdný seznam.

**Volající:** DashboardBloc:419 používá limit 30 pro markery.

**Závislosti:** select, where, orderBy, limit, watch; role recentVisible/recentNewest.

**Čas a souběh:** Při změně tabulky přicházejí nové snapshoty; pro shodné timestamp není další řazení.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-147a675180aac280"></a>
### `@event:insulinDao.recentVisible`

**ID:** `SYMBOL-147a675180aac280` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:32`.

```dart
(t)
```

Vyloučí tombstony z posledních dávek.

**Zdrojová identita:** `InsulinDoseDao.watchRecent.@where:1` · **Stálá role:** `insulinDao.recentVisible`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.isDeleted.equals(false).

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.watchRecent; funkční role insulinDao.recentVisible.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchRecent; select, where, orderBy, limit, watch; role recentVisible/recentNewest.

**Čas a souběh:** Při změně tabulky přicházejí nové snapshoty; pro shodné timestamp není další řazení.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-d5af846903e8e856"></a>
### `@event:insulinDao.recentNewest`

**ID:** `SYMBOL-d5af846903e8e856` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:33`.

```dart
(t)
```

Určí pořadí markerů přehledu od nejnovější dávky.

**Zdrojová identita:** `InsulinDoseDao.watchRecent.@callback:1` · **Stálá role:** `insulinDao.recentNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp).

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.watchRecent; funkční role insulinDao.recentNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchRecent; select, where, orderBy, limit, watch; role recentVisible/recentNewest.

**Čas a souběh:** Při změně tabulky přicházejí nové snapshoty; pro shodné timestamp není další řazení.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-01c8eca332b6c044"></a>
### `InsulinDoseDao.getByTimeRange`

**ID:** `SYMBOL-01c8eca332b6c044` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:39`.

```dart
Future<List<InsulinDoseRow>> getByTimeRange({
    required DateTime from,
    required DateTime to,
  })
```

Načte nesmazané dávky v uzavřeném časovém intervalu.

**Vstupy:** required DateTime from, to; hranice jsou včetně; ostatní typy/prostřiky/sync stavy zůstávají.

**Výsledek:** Future<List\<InsulinDoseRow>> sestupně podle timestamp.

**Postup a invarianty:** isDeleted=false AND timestamp>=from AND timestamp<=to; bez limitu, filtru vlastníka nebo normalizace na místní den.

**Vedlejší účinky:** Jednorázové DB čtení.

**Chyby a limity:** Neopravuje from>to a nevaliduje časové pásmo; chyby DB propagují.

**Volající:** RecordHistoryCubit.loadData:526; importPenScanDoses:1589; applyPenAutoPrime:166; najdiDvojiZapisy:119; dnesniDavkyZDao:659; MealOccurrenceView:133 a MealDetailPage:80.

**Závislosti:** InsulinDosesTable; předané from/to; role rangeVisible/rangeNewest.

**Čas a souběh:** Mezní půlnoc volajícího je zahrnuta; více navazujících čtení netvoří automaticky jeden snapshot.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-df7c7fe88a79586d"></a>
### `@event:insulinDao.rangeVisible`

**ID:** `SYMBOL-df7c7fe88a79586d` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:45`.

```dart
(t)
```

Vymezí viditelné dávky oběma včetně zahrnutými hranami.

**Zdrojová identita:** `InsulinDoseDao.getByTimeRange.@where:1` · **Stálá role:** `insulinDao.rangeVisible`.

**Vstupy:** $InsulinDosesTableTable t; zachycené from, to.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** !isDeleted AND timestamp>=from AND timestamp<=to; bez dalšího filtru.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getByTimeRange; funkční role insulinDao.rangeVisible.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getByTimeRange; InsulinDosesTable; předané from/to; role rangeVisible/rangeNewest.

**Čas a souběh:** Mezní půlnoc volajícího je zahrnuta; více navazujících čtení netvoří automaticky jeden snapshot.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-aa4c94ab340ca8e2"></a>
### `@event:insulinDao.rangeNewest`

**ID:** `SYMBOL-aa4c94ab340ca8e2` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:50`.

```dart
(t)
```

Seřadí intervalový snapshot od nejnovější.

**Zdrojová identita:** `InsulinDoseDao.getByTimeRange.@callback:1` · **Stálá role:** `insulinDao.rangeNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp).

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getByTimeRange; funkční role insulinDao.rangeNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getByTimeRange; InsulinDosesTable; předané from/to; role rangeVisible/rangeNewest.

**Čas a souběh:** Mezní půlnoc volajícího je zahrnuta; více navazujících čtení netvoří automaticky jeden snapshot.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-62c9ed20b486f1bf"></a>
### `InsulinDoseDao.insertDose`

**ID:** `SYMBOL-62c9ed20b486f1bf` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:55`.

```dart
Future<int> insertDose(InsulinDosesTableCompanion entry)
```

Vloží jeden připravený místní řádek dávky.

**Vstupy:** InsulinDosesTableCompanion entry se všemi povinnými poli; amount v U, čas v timestamp.

**Výsledek:** Future\<int> místního localId.

**Postup a invarianty:** Deleguje into(insulinDosesTable).insert(entry). UUID, idempotencyKey, userId, časy i počáteční stav dodává caller nebo default tabulky.

**Vedlejší účinky:** Insert jednoho řádku; nefrontuje samostatnou položku sync_queue.

**Chyby a limity:** UNIQUE localUuid/idempotencyKey a jiné chyby DB propagují; žádné ignore/upsert nebo vlastní klinické validace.

**Volající:** InsulinEntryPage:217; importPenScanDoses:1681; SyncService._upsertInsulinFromServer:6018.

**Závislosti:** InsulinDosesTableCompanion; Drift insert.

**Čas a souběh:** Kontrola duplicity před insertem v calleru není sama tento insert; platí constraint tabulky.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-8ceb26ec87aeff77"></a>
### `InsulinDoseDao.insertBatch`

**ID:** `SYMBOL-8ceb26ec87aeff77` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:60`.

```dart
Future<void> insertBatch(List<InsulinDosesTableCompanion> entries)
```

Předá dávky k hromadnému vložení Drift batchi.

**Vstupy:** List\<InsulinDosesTableCompanion> entries; companiony se předávají beze změny.

**Výsledek:** Future\<void> po dokončení batch.

**Postup a invarianty:** batch callback volá b.insertAll(insulinDosesTable, entries). Žádné vlastní slučování nebo vytvoření UUID.

**Vedlejší účinky:** Dávkové DB inserty.

**Chyby a limity:** Chyby batch/unikátnosti propagují; žádná vlastní strategie ignore/replace.

**Volající:** MockNfcPenDriver.readDoses:67; není doložený aktivní reálný NFC caller této metody.

**Závislosti:** DatabaseAccessor.batch; Batch.insertAll.

**Čas a souběh:** Samotný DAO nevolá následný sync; mock caller vrací dávky až po await.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-339072e9c250ee5d"></a>
### `@event:insulinDao.batchInsertEntries`

**ID:** `SYMBOL-339072e9c250ee5d` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:61`.

```dart
(b)
```

Přidá všechny předané companiony do dávkové operace.

**Zdrojová identita:** `InsulinDoseDao.insertBatch.@batch:1` · **Stálá role:** `insulinDao.batchInsertEntries`.

**Vstupy:** Batch b; zachycené entries a insulinDosesTable.

**Výsledek:** void.

**Postup a invarianty:** b.insertAll(insulinDosesTable, entries); nepřepisuje pole ani nezvolí InsertMode.ignore.

**Vedlejší účinky:** Registrace insertAll do předaného batch objektu; DB účinek vlastní dokončení rodičovského batch.

**Chyby a limity:** Vlastní catch ani ignore konfliktů nemá; chyby dokončení propaguje rodičovský Future.

**Volající:** Callback definovaný v InsulinDoseDao.insertBatch; funkční role insulinDao.batchInsertEntries.

**Závislosti:** Rodičovská metoda InsulinDoseDao.insertBatch; DatabaseAccessor.batch; Batch.insertAll.

**Čas a souběh:** Samotný DAO nevolá následný sync; mock caller vrací dávky až po await.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-45ef295a70a84702"></a>
### `InsulinDoseDao.getPending`

**ID:** `SYMBOL-45ef295a70a84702` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:78`.

```dart
Future<List<InsulinDoseRow>> getPending({int limit = 500})
```

Vybere nové dávky a uživatelské opravy pro push.

**Vstupy:** int limit=500; syncStatus pending nebo pending_update a isDeleted=false.

**Výsledek:** Future<List\<InsulinDoseRow>> nejstarší createdAtLocal první.

**Postup a invarianty:** Použije pevnou množinu stavů; rejected a tombstony nevrací. Řazení oprav zůstává podle založení, ne podle času poslední opravy.

**Vedlejší účinky:** DB čtení snímku fronty dávek.

**Chyby a limity:** Nevaliduje limit; výjimka DB propaguje.

**Volající:** SyncService._pushInsulinUpserts:2419.

**Závislosti:** stavCekaOprava; role pendingUpserts/pendingCreatedFirst.

**Čas a souběh:** Vrácené řádky se během HTTP mohou změnit; následný ACK kontroluje obsah.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-9661a5dbb2d9b22d"></a>
### `@event:insulinDao.pendingUpserts`

**ID:** `SYMBOL-9661a5dbb2d9b22d` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:81`.

```dart
(t)
```

Vybere první push a opravy bez tombstonů.

**Zdrojová identita:** `InsulinDoseDao.getPending.@where:1` · **Stálá role:** `insulinDao.pendingUpserts`.

**Vstupy:** $InsulinDosesTableTable t; stavCekaOprava=pending_update.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** isDeleted=false AND syncStatus IN[pending, pending_update].

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getPending; funkční role insulinDao.pendingUpserts.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getPending; stavCekaOprava; role pendingUpserts/pendingCreatedFirst.

**Čas a souběh:** Vrácené řádky se během HTTP mohou změnit; následný ACK kontroluje obsah.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-90b72e0b09f0714e"></a>
### `@event:insulinDao.pendingCreatedFirst`

**ID:** `SYMBOL-90b72e0b09f0714e` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:85`.

```dart
(t)
```

Upřednostní dávky vytvořené lokálně dříve.

**Zdrojová identita:** `InsulinDoseDao.getPending.@callback:1` · **Stálá role:** `insulinDao.pendingCreatedFirst`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm ASC createdAtLocal.

**Postup a invarianty:** OrderingTerm.asc(t.createdAtLocal); nikoli updatedAtLocal nebo timestamp.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getPending; funkční role insulinDao.pendingCreatedFirst.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getPending; stavCekaOprava; role pendingUpserts/pendingCreatedFirst.

**Čas a souběh:** Vrácené řádky se během HTTP mohou změnit; následný ACK kontroluje obsah.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-f14860a78289e047"></a>
### `InsulinDoseDao.getPendingDeletes`

**ID:** `SYMBOL-f14860a78289e047` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:91`.

```dart
Future<List<InsulinDoseRow>> getPendingDeletes({int limit = 500})
```

Vybere tombstony dosud čekající na odeslání smazání.

**Vstupy:** int limit=500; isDeleted=true a syncStatus=deleted.

**Výsledek:** Future<List\<InsulinDoseRow>> vzestupně updatedAtLocal.

**Postup a invarianty:** Nezahrnuje deleted_unresolved ani již synced tombstony. Limit použije před vrácením snapshotu.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Bez vlastního dohledávání serverId či HTTP; chyby DB propagují.

**Volající:** SyncService._pushInsulinDeletes:2599.

**Závislosti:** stavCekaSmazani; role pendingDeletes/pendingDeletesOldest.

**Čas a souběh:** Pořadí je od nejdříve změněných čekajících tombstonů.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-36af50c592fb7eff"></a>
### `@event:insulinDao.pendingDeletes`

**ID:** `SYMBOL-36af50c592fb7eff` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:94`.

```dart
(t)
```

Vybere právě čekající lokální smazání.

**Zdrojová identita:** `InsulinDoseDao.getPendingDeletes.@where:1` · **Stálá role:** `insulinDao.pendingDeletes`.

**Vstupy:** $InsulinDosesTableTable t; stavCekaSmazani=deleted.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** isDeleted=true AND syncStatus=deleted.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getPendingDeletes; funkční role insulinDao.pendingDeletes.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getPendingDeletes; stavCekaSmazani; role pendingDeletes/pendingDeletesOldest.

**Čas a souběh:** Pořadí je od nejdříve změněných čekajících tombstonů.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-6ca9dbdebe254870"></a>
### `@event:insulinDao.pendingDeletesOldest`

**ID:** `SYMBOL-6ca9dbdebe254870` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:98`.

```dart
(t)
```

Řadí čekající tombstony od nejstaršího místního updatu.

**Zdrojová identita:** `InsulinDoseDao.getPendingDeletes.@callback:1` · **Stálá role:** `insulinDao.pendingDeletesOldest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm ASC updatedAtLocal.

**Postup a invarianty:** OrderingTerm.asc(t.updatedAtLocal).

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getPendingDeletes; funkční role insulinDao.pendingDeletesOldest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getPendingDeletes; stavCekaSmazani; role pendingDeletes/pendingDeletesOldest.

**Čas a souběh:** Pořadí je od nejdříve změněných čekajících tombstonů.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-eb171dad27a56fb4"></a>
### `InsulinDoseDao.markSyncedIfUnchanged`

**ID:** `SYMBOL-eb171dad27a56fb4` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:116`.

```dart
Future<int> markSyncedIfUnchanged(InsulinDoseRow snapshot)
```

Potvrdí push shodného obsahu a doplní dosud neplatnou serverovou identitu.

**Vstupy:** InsulinDoseRow snapshot před HTTP; očekávané běžné stavy pending/pending_update.

**Výsledek:** Future\<int> počet řádků z prvního UPDATE; 0 znamená neshodu nebo nepřítomnost.

**Postup a invarianty:** V transaction první UPDATE přes _stejnyObsah nastaví synced a now. Jen při zmeneno>0 druhý UPDATE stejného localUuid se serverId NULL/0 zapíše snapshot.serverId>0, jinak 0. Platné mezitím doplněné id zůstává.

**Vedlejší účinky:** Až dva UPDATE v deklarované transakci.

**Chyby a limity:** DB chyba propaguje; nepřezkoumává odpověď serveru. Guard nezahrnuje všechny sloupce; přímý snapshot již synced není metodou zakázán.

**Volající:** SyncService._pushInsulinUpserts:2543 až po ověření počtů, odmítnutí, generace účtu a ACK oprav.

**Závislosti:** transaction; _stejnyObsah; role ackSnapshotTransaction/ackSnapshotContent/ackFillMissingServerId.

**Čas a souběh:** Uživatelská změna amount/type/time/prime nebo status/smazání během letu zabrání ACK. Změna neporovnávaného pole není tímto guardem chráněna.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-1d88f52875bc7cf4"></a>
### `@event:insulinDao.ackSnapshotTransaction`

**ID:** `SYMBOL-1d88f52875bc7cf4` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:117`.

```dart
()
```

Spojí obsahový ACK a podmíněné doplnění serverId.

**Zdrojová identita:** `InsulinDoseDao.markSyncedIfUnchanged.@transaction:1` · **Stálá role:** `insulinDao.ackSnapshotTransaction`.

**Vstupy:** Zachycený snapshot; insulinDosesTable; hodiny now.

**Výsledek:** Future\<int> počet prvního UPDATE.

**Postup a invarianty:** Nejprve write(synced, now) přes _stejnyObsah. Jen při zmeneno>0 druhý UPDATE vyplní serverIdNULL/0 hodnotou snapshotId>0, jinak 0; vrátí zmeneno.

**Vedlejší účinky:** Až dva UPDATE v deklarované transakci.

**Chyby a limity:** DB chyba propaguje; nepřezkoumává odpověď serveru. Guard nezahrnuje všechny sloupce; přímý snapshot již synced není metodou zakázán.

**Volající:** Callback definovaný v InsulinDoseDao.markSyncedIfUnchanged; funkční role insulinDao.ackSnapshotTransaction.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markSyncedIfUnchanged; transaction; _stejnyObsah; role ackSnapshotTransaction/ackSnapshotContent/ackFillMissingServerId.

**Čas a souběh:** Uživatelská změna amount/type/time/prime nebo status/smazání během letu zabrání ACK. Změna neporovnávaného pole není tímto guardem chráněna.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-2086cdde1766a953"></a>
### `@event:insulinDao.ackSnapshotContent`

**ID:** `SYMBOL-2086cdde1766a953` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:119`.

```dart
(t)
```

Omezí ACK na obsahově shodný nesmazaný snímek.

**Zdrojová identita:** `InsulinDoseDao.markSyncedIfUnchanged.@transaction:1.@where:1` · **Stálá role:** `insulinDao.ackSnapshotContent`.

**Vstupy:** $InsulinDosesTableTable t; zachycený snapshot.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** Deleguje _stejnyObsah(t, snapshot); zahrnuje UUID, status, !deleted, amount, type, time, prime.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markSyncedIfUnchanged; funkční role insulinDao.ackSnapshotContent.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markSyncedIfUnchanged; transaction; _stejnyObsah; role ackSnapshotTransaction/ackSnapshotContent/ackFillMissingServerId.

**Čas a souběh:** Uživatelská změna amount/type/time/prime nebo status/smazání během letu zabrání ACK. Změna neporovnávaného pole není tímto guardem chráněna.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-18bdb220c9004efa"></a>
### `@event:insulinDao.ackFillMissingServerId`

**ID:** `SYMBOL-18bdb220c9004efa` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:131`.

```dart
(t)
```

Zabrání přepsání serverId, které už mezitím navázal pull.

**Zdrojová identita:** `InsulinDoseDao.markSyncedIfUnchanged.@transaction:1.@where:2` · **Stálá role:** `insulinDao.ackFillMissingServerId`.

**Vstupy:** $InsulinDosesTableTable t; snapshot.localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localUuid shodné AND(serverId IS NULL OR serverId=0). Neověřuje znovu celý obsah.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markSyncedIfUnchanged; funkční role insulinDao.ackFillMissingServerId.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markSyncedIfUnchanged; transaction; _stejnyObsah; role ackSnapshotTransaction/ackSnapshotContent/ackFillMissingServerId.

**Čas a souběh:** Uživatelská změna amount/type/time/prime nebo status/smazání během letu zabrání ACK. Změna neporovnávaného pole není tímto guardem chráněna.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-1c66e62aa2b93768"></a>
### `InsulinDoseDao._stejnyObsah`

**ID:** `SYMBOL-1c66e62aa2b93768` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:142`.

```dart
static Expression<bool> _stejnyObsah(
    $InsulinDosesTableTable t,
    InsulinDoseRow snapshot,
  )
```

Sestaví společný obsahový guard pro ACK nebo trvalé odmítnutí snímku.

**Vstupy:** $InsulinDosesTableTable t; InsulinDoseRow snapshot.

**Výsledek:** Expression\<bool> pro SQL WHERE.

**Postup a invarianty:** Spojí localUuid==snapshot.localUuid, syncStatus==snapshot.syncStatus, isDeleted=false, amount==snapshot.amount, insulinType==snapshot.insulinType, timestamp==snapshot.timestamp, isPrime==snapshot.isPrime.

**Vedlejší účinky:** Jen konstrukce SQL výrazu.

**Chyby a limity:** Neporovnává updatedAtLocal ani userId, serverId, název, podtyp, note, source, penSerial, mealEventId, bolusSuggestionId nebo createdAtLocal.

**Volající:** markSyncedIfUnchanged a markRejectedIfUnchanged.

**Závislosti:** Drift Expression, equals a operátor &.

**Čas a souběh:** Není časovým nebo verzovacím zámkem; ochrana se omezuje na vyjmenovaná pole.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-0b3c8975b68559c0"></a>
### `InsulinDoseDao.markRejectedIfUnchanged`

**ID:** `SYMBOL-0b3c8975b68559c0` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:168`.

```dart
Future<int> markRejectedIfUnchanged(InsulinDoseRow snapshot)
```

Vyřadí nezměněnou odmítnutou dávku z normálního pushe.

**Vstupy:** InsulinDoseRow snapshot, pro který caller doložil trvalé odmítnutí.

**Výsledek:** Future\<int> počet shodných aktualizovaných řádků.

**Postup a invarianty:** UPDATE přes _stejnyObsah nastaví syncStatus=rejected a updatedAtLocal=now; obsah ani isDeleted nemění.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Důvod odmítnutí neukládá a sám trvalost neposuzuje; chyby DB propagují.

**Volající:** SyncService._pushInsulinUpserts:2526 pro permanent nebo konkrétní trvalý důvod.

**Závislosti:** stavOdmitnuto; _stejnyObsah; rejectedSnapshotContent.

**Čas a souběh:** Nová editace amount/type/time/prime se stejným stavem chrání obsahový guard; pozdější updateDoseFields vrátí rejected na pending_update.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-110ca73435ac44b2"></a>
### `@event:insulinDao.rejectedSnapshotContent`

**ID:** `SYMBOL-110ca73435ac44b2` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:170`.

```dart
(t)
```

Omezí trvalé odmítnutí na obsahově shodnou nesmazanou dávku.

**Zdrojová identita:** `InsulinDoseDao.markRejectedIfUnchanged.@where:1` · **Stálá role:** `insulinDao.rejectedSnapshotContent`.

**Vstupy:** $InsulinDosesTableTable t; snapshot.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** _stejnyObsah(t, snapshot); nerozšiřuje guard o důvod odmítnutí ani updatedAtLocal.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markRejectedIfUnchanged; funkční role insulinDao.rejectedSnapshotContent.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markRejectedIfUnchanged; stavOdmitnuto; _stejnyObsah; rejectedSnapshotContent.

**Čas a souběh:** Nová editace amount/type/time/prime se stejným stavem chrání obsahový guard; pozdější updateDoseFields vrátí rejected na pending_update.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-01c5ef50e3774480"></a>
### `InsulinDoseDao.markDeleteUnresolved`

**ID:** `SYMBOL-01c5ef50e3774480` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:181`.

```dart
Future<int> markDeleteUnresolved(String localUuid)
```

Zastaví opakování čekajícího tombstonu bez dohledané serverové identity.

**Vstupy:** String localUuid; očekává isDeleted=true, syncStatus=deleted.

**Výsledek:** Future\<int> počet změněných řádků.

**Postup a invarianty:** Podmíněný UPDATE nastaví deleted_unresolved a now; ponechá klíče, obsah i tombstone.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Sám neprovádí hledání na serveru; stav vyjadřuje callerovo rozhodnutí, ne chybový výsledek DAO.

**Volající:** SyncService._pushInsulinDeletes:2643 při neúplném dohledání bez id.

**Závislosti:** stavCekaSmazani, stavSmazaniNedohledano; unresolvedDeleteGuard.

**Čas a souběh:** Finální guard brání zásahu po změně čekajícího stavu; metoda nemá vlastní retry.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-87d4c1d062184936"></a>
### `@event:insulinDao.unresolvedDeleteGuard`

**ID:** `SYMBOL-87d4c1d062184936` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:184`.

```dart
(t)
```

Pustí stav nedohledaného smazání jen na stále čekající tombstone.

**Zdrojová identita:** `InsulinDoseDao.markDeleteUnresolved.@where:1` · **Stálá role:** `insulinDao.unresolvedDeleteGuard`.

**Vstupy:** $InsulinDosesTableTable t; localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localUuid==param AND isDeleted=true AND syncStatus=deleted.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markDeleteUnresolved; funkční role insulinDao.unresolvedDeleteGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markDeleteUnresolved; stavCekaSmazani, stavSmazaniNedohledano; unresolvedDeleteGuard.

**Čas a souběh:** Finální guard brání zásahu po změně čekajícího stavu; metoda nemá vlastní retry.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-3f022b406286fc25"></a>
### `InsulinDoseDao.countNeodeslatelne`

**ID:** `SYMBOL-3f022b406286fc25` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:199`.

```dart
Future<int> countNeodeslatelne()
```

Spočte lokálně evidované trvale neodeslatelné dávky a smazání.

**Vstupy:** insulin_doses se syncStatus rejected nebo deleted_unresolved.

**Výsledek:** Future\<int> rows.length.

**Postup a invarianty:** Načte všechny odpovídající řádky a spočte seznam; neomezuje isDeleted, čas nebo vlastníka.

**Vedlejší účinky:** DB čtení a alokace celých řádků.

**Chyby a limity:** Chyby se nezachytávají v DAO; _hlasitNeodeslatelneDavky je zachytává v calleru.

**Volající:** SyncService._hlasitNeodeslatelneDavky:2398.

**Závislosti:** stavOdmitnuto, stavSmazaniNedohledano; permanentFailureRows.

**Čas a souběh:** Výsledek je okamžitý snapshot, nikoli trvalý celkový počet selhání v historii.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-5dff8c0f90521ac5"></a>
### `@event:insulinDao.permanentFailureRows`

**ID:** `SYMBOL-5dff8c0f90521ac5` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:202`.

```dart
(t)
```

Vybere trvale neodeslatelné dávky bez ohledu na jejich viditelnost.

**Zdrojová identita:** `InsulinDoseDao.countNeodeslatelne.@where:1` · **Stálá role:** `insulinDao.permanentFailureRows`.

**Vstupy:** $InsulinDosesTableTable t; dva statické odmítnuté stavy.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** syncStatus IN[rejected, deleted_unresolved]; bez isDeleted a času.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.countNeodeslatelne; funkční role insulinDao.permanentFailureRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.countNeodeslatelne; stavOdmitnuto, stavSmazaniNedohledano; permanentFailureRows.

**Čas a souběh:** Výsledek je okamžitý snapshot, nikoli trvalý celkový počet selhání v historii.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-91a1b3e045185c35"></a>
### `InsulinDoseDao.watchPocetNeodeslatelnych`

**ID:** `SYMBOL-91a1b3e045185c35` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:214`.

```dart
Stream<int> watchPocetNeodeslatelnych()
```

Vydává živý počet stejné množiny trvale neodeslatelných řádků pro ikonu pozornosti.

**Vstupy:** syncStatus rejected nebo deleted_unresolved; count nad localId.

**Výsledek:** Stream\<int>; read(count)==null se mapuje na 0.

**Postup a invarianty:** selectOnly přidá COUNT(localId), filtruje oba stavy, mapuje agregovaný TypedResult a watchSingle. Nečte všechny dávkové sloupce.

**Vedlejší účinky:** Agregované reaktivní DB čtení.

**Chyby a limity:** Nulu používá pouze jako fallback null agregace; streamová chyba není automaticky 0.

**Volající:** SyncPozornostIkona/_zalozStream v pending_sync_indicator.dart:315.

**Závislosti:** localId.count; selectOnly; permanentFailureCountMap.

**Čas a souběh:** COUNT nemá datumový filtr; vlastník UI řídí odběr.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-0e846d1e4931844e"></a>
### `@event:insulinDao.permanentFailureCountMap`

**ID:** `SYMBOL-0e846d1e4931844e` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:223`.

```dart
(row)
```

Převede agregovaný řádek na počet pro ikonu pozornosti.

**Zdrojová identita:** `InsulinDoseDao.watchPocetNeodeslatelnych.@map:1` · **Stálá role:** `insulinDao.permanentFailureCountMap`.

**Vstupy:** TypedResult row; zachycený cnt=localId.count().

**Výsledek:** int.

**Postup a invarianty:** row.read(cnt) ??0; chyba streamu se tímto výrazem nezachytává.

**Vedlejší účinky:** Převod vydaného DB snapshotu v paměti; žádný zápis.

**Chyby a limity:** Bez catch; případné čtecí či mapovací výjimky přejdou do navazujícího streamu.

**Volající:** Callback definovaný v InsulinDoseDao.watchPocetNeodeslatelnych; funkční role insulinDao.permanentFailureCountMap.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchPocetNeodeslatelnych; localId.count; selectOnly; permanentFailureCountMap.

**Čas a souběh:** COUNT nemá datumový filtr; vlastník UI řídí odběr.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-04ccac52fc88ad8b"></a>
### `InsulinDoseDao.markDeletedLocally`

**ID:** `SYMBOL-04ccac52fc88ad8b` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:232`.

```dart
Future<int> markDeletedLocally(int localId)
```

Označí dávku lokálním tombstonem čekajícím na sync.

**Vstupy:** int localId.

**Výsledek:** Future\<int> počet nalezených řádků.

**Postup a invarianty:** WHERE localId; nastaví isDeleted=true, syncStatus=deleted, updatedAtLocal=now; ponechá localUuid a idempotencyKey.

**Vedlejší účinky:** DB UPDATE, bez přímého HTTP nebo změny fronty vazeb.

**Chyby a limity:** Nekontroluje původní stav či předchozí smazání; chyby DB propagují.

**Volající:** smazatDavkuZHistorie:207; tuto cestu využije i potvrzené řešení dvojího zápisu.

**Závislosti:** stavCekaSmazani; deleteLocalIdGuard.

**Čas a souběh:** Opakované volání znovu nastaví čekající deleted; není bezpodmínečný no-op pro již potvrzený tombstone.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-6b3c05064becbc39"></a>
### `@event:insulinDao.deleteLocalIdGuard`

**ID:** `SYMBOL-6b3c05064becbc39` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:233`.

```dart
(t)
```

Zvolí dávku k místnímu tombstonu podle lokálního číselného klíče.

**Zdrojová identita:** `InsulinDoseDao.markDeletedLocally.@where:1` · **Stálá role:** `insulinDao.deleteLocalIdGuard`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId); bez guardu původního statusu nebo isDeleted.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markDeletedLocally; funkční role insulinDao.deleteLocalIdGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markDeletedLocally; stavCekaSmazani; deleteLocalIdGuard.

**Čas a souběh:** Opakované volání znovu nastaví čekající deleted; není bezpodmínečný no-op pro již potvrzený tombstone.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-e5c3d65863817b36"></a>
### `InsulinDoseDao.finalizeDeleted`

**ID:** `SYMBOL-e5c3d65863817b36` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:247`.

```dart
Future<int> finalizeDeleted({required String localUuid, int? serverId})
```

Uzavře právě čekající lokální smazání po serverové odpovědi či doložené absenci.

**Vstupy:** required localUuid; volitelné int? serverId.

**Výsledek:** Future\<int> počet stále čekajících tombstonů.

**Postup a invarianty:** Guard UUID AND isDeleted=true AND status=deleted; synced+now, serverId přepíše pouze pokud parametr není null. IsDeleted=true zůstává.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Nevaliduje kladnost předaného serverId; chyby propagují.

**Volající:** SyncService._pushInsulinDeletes:2638, 2657, 2670 po odpovědi 200/204/404 nebo úplném dohledání bez dávky.

**Závislosti:** stavCekaSmazani; Value.absent; finalizeDeleteGuard.

**Čas a souběh:** Po mezitím změněném statusu vrátí 0; nevymaže deduplikační klíč.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-180e49354ae98989"></a>
### `@event:insulinDao.finalizeDeleteGuard`

**ID:** `SYMBOL-180e49354ae98989` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:250`.

```dart
(t)
```

Vybere pouze dosud čekající tombstone k uzavření ACK smazání.

**Zdrojová identita:** `InsulinDoseDao.finalizeDeleted.@where:1` · **Stálá role:** `insulinDao.finalizeDeleteGuard`.

**Vstupy:** $InsulinDosesTableTable t; localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localUuid==param AND isDeleted=true AND syncStatus=deleted.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.finalizeDeleted; funkční role insulinDao.finalizeDeleteGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.finalizeDeleted; stavCekaSmazani; Value.absent; finalizeDeleteGuard.

**Čas a souběh:** Po mezitím změněném statusu vrátí 0; nevymaže deduplikační klíč.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-97489d90782c67f9"></a>
### `InsulinDoseDao.markDeletedFromServerIfPending`

**ID:** `SYMBOL-97489d90782c67f9` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:268`.

```dart
Future<int> markDeletedFromServerIfPending({
    required String localUuid,
    required String expectedSyncStatus,
  })
```

Promítne serverové odmítnutí dose_deleted do lokální dávky s očekávaným stavem.

**Vstupy:** required String localUuid, expectedSyncStatus ze snímku pushe.

**Výsledek:** Future\<int> počet shodných řádků.

**Postup a invarianty:** Guard UUID+syncStatus; nastaví isDeleted=true, synced, now. Neprovádí _stejnyObsah.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Při další opravě se stejným statusem nepozná odlišný obsah; komentář o téže opravě je silnější než tento guard. DB chyba propaguje.

**Volající:** SyncService._pushInsulinUpserts:2506 při dose_deleted; caller po změně řeší připomínku.

**Závislosti:** serverPendingStatusGuard; žádný snapshot-content helper.

**Čas a souběh:** Změna statusu během HTTP brání zápisu; změna jen amount/time/prime při stejném statusu sama nebrání.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-10566f22912c8138"></a>
### `@event:insulinDao.serverPendingStatusGuard`

**ID:** `SYMBOL-10566f22912c8138` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:274`.

```dart
(t)
```

Připustí serverové smazání podle UUID a očekávaného statusu.

**Zdrojová identita:** `InsulinDoseDao.markDeletedFromServerIfPending.@where:1` · **Stálá role:** `insulinDao.serverPendingStatusGuard`.

**Vstupy:** $InsulinDosesTableTable t; localUuid, expectedSyncStatus.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localUuid==param AND syncStatus==expectedSyncStatus; neporovnává amount, time, prime ani jiný obsah.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markDeletedFromServerIfPending; funkční role insulinDao.serverPendingStatusGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markDeletedFromServerIfPending; serverPendingStatusGuard; žádný snapshot-content helper.

**Čas a souběh:** Změna statusu během HTTP brání zápisu; změna jen amount/time/prime při stejném statusu sama nebrání.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-09d4e753bd2ec9db"></a>
### `InsulinDoseDao.getRecentRapidInsulinNames`

**ID:** `SYMBOL-09d4e753bd2ec9db` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:288`.

```dart
Future<List<String>> getRecentRapidInsulinNames({int limit = 500})
```

Sestaví seznam názvů přesného typu rapid pro nabídku pera.

**Vstupy:** int limit=500; nesmazané řádky insulinType==rapid.

**Výsledek:** Future<List\<String>> trimovaných neprázdných jmen, bez opakování; pořadí prvního výskytu od nejnovější dávky.

**Postup a invarianty:** Nejprve DB časové DESC a limit řádků, poté trim, skip empty a case-sensitive Set seen.

**Vedlejší účinky:** DB čtení a alokace seznamu/Set.

**Chyby a limity:** Limit je počet řádků před deduplikací, ne počet unikátních jmen. Prostřiky i rejected jsou zahrnuté; chyby propagují.

**Volající:** InsulinPensPage._loadRapidDoseInsulinNames:232.

**Závislosti:** rapidNamesVisible/rapidNamesNewest; String.trim; Set\<String>.

**Čas a souběh:** Stejná jména s jinými velkými písmeny zůstávají různá; žádný filtr platnosti inzulinového přípravku.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-1dbcd8544724e4a0"></a>
### `@event:insulinDao.rapidNamesVisible`

**ID:** `SYMBOL-1dbcd8544724e4a0` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:291`.

```dart
(t)
```

Vybere viditelné dávky přesného typu rapid pro seznam názvů.

**Zdrojová identita:** `InsulinDoseDao.getRecentRapidInsulinNames.@where:1` · **Stálá role:** `insulinDao.rapidNamesVisible`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** isDeleted=false AND insulinType=rapid; prime a rejected se nevylučují.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getRecentRapidInsulinNames; funkční role insulinDao.rapidNamesVisible.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getRecentRapidInsulinNames; rapidNamesVisible/rapidNamesNewest; String.trim; Set\<String>.

**Čas a souběh:** Stejná jména s jinými velkými písmeny zůstávají různá; žádný filtr platnosti inzulinového přípravku.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-09ac52ca449afa43"></a>
### `@event:insulinDao.rapidNamesNewest`

**ID:** `SYMBOL-09ac52ca449afa43` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:293`.

```dart
(t)
```

Určí pořadí zdrojových řádků před limitem a deduplikací názvů.

**Zdrojová identita:** `InsulinDoseDao.getRecentRapidInsulinNames.@callback:1` · **Stálá role:** `insulinDao.rapidNamesNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp); neposuzuje samotný text názvu.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getRecentRapidInsulinNames; funkční role insulinDao.rapidNamesNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getRecentRapidInsulinNames; rapidNamesVisible/rapidNamesNewest; String.trim; Set\<String>.

**Čas a souběh:** Stejná jména s jinými velkými písmeny zůstávají různá; žádný filtr platnosti inzulinového přípravku.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-841f5c1ad37cb6f3"></a>
### `InsulinDoseDao.markSynced`

**ID:** `SYMBOL-841f5c1ad37cb6f3` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:309`.

```dart
Future<int> markSynced({
    required String localUuid,
    required int serverId,
  })
```

Bez obsahového guardu zapíše serverovou identitu a synced k danému UUID.

**Vstupy:** required String localUuid, int serverId.

**Výsledek:** Future\<int> počet aktualizovaných řádků.

**Postup a invarianty:** WHERE localUuid; zapíše serverId, synced a now; nechá ostatní obsah a isDeleted.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Nechrání novější editaci ani tombstone; při přímém použití může potlačit čekající změnu. Aktuální push používá bezpečnější markSyncedIfUnchanged.

**Volající:** V prohledaném vlastním mobile/lib nebyl nalezen přímý caller této DAO metody; podobné názvy patří jiným DAO.

**Závislosti:** unconditionalSyncUuidGuard; Drift write.

**Čas a souběh:** Žádná kontrola původního statusu; historické komentáře o batch markSynced(serverId0) nejsou dnešní callgraph.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-83a3639af1ffe4ce"></a>
### `@event:insulinDao.unconditionalSyncUuidGuard`

**ID:** `SYMBOL-83a3639af1ffe4ce` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:314`.

```dart
(t)
```

Vybere UUID pro nepodmíněné starší potvrzení.

**Zdrojová identita:** `InsulinDoseDao.markSynced.@where:1` · **Stálá role:** `insulinDao.unconditionalSyncUuidGuard`.

**Vstupy:** $InsulinDosesTableTable t; localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localUuid.equals(localUuid); nechrání změny během HTTP.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markSynced; funkční role insulinDao.unconditionalSyncUuidGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markSynced; unconditionalSyncUuidGuard; Drift write.

**Čas a souběh:** Žádná kontrola původního statusu; historické komentáře o batch markSynced(serverId0) nejsou dnešní callgraph.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-171feeb00013eceb"></a>
### `InsulinDoseDao.updateServerId`

**ID:** `SYMBOL-171feeb00013eceb` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:332`.

```dart
Future<void> updateServerId(String localUuid, int serverId)
```

Naváže serverId z pullu a potvrdí pouze dosud nepotvrzenou novou dávku.

**Vstupy:** String localUuid, int serverId.

**Výsledek:** Future\<void>; vlastní počet změn nevrací.

**Postup a invarianty:** V transaction nejprve synced jen pro UUID, status pending a původní serverId NULL. Poté bez statusového guardu nastaví serverId a now pro UUID. Pořadí je závazné.

**Vedlejší účinky:** Dva DB UPDATE v transakci.

**Chyby a limity:** ServerId0 není NULL, takže pending+0 se prvním krokem nepotvrdí. ID se nevaliduje; chyba propaguje.

**Volající:** SyncService._dohledatIdDavekProVazby:3198; _upsertInsulinFromServer:5999.

**Závislosti:** linkServerIdTransaction/linkFirstPendingNullId/linkServerIdByUuid.

**Čas a souběh:** Pending_update/deleted/rejected status druhý UPDATE ponechá; může jim doplnit serverovou identitu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-da8d45683df227f3"></a>
### `@event:insulinDao.linkServerIdTransaction`

**ID:** `SYMBOL-da8d45683df227f3` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:333`.

```dart
()
```

Rozhodne stav podle původního serverId před jeho navázáním.

**Zdrojová identita:** `InsulinDoseDao.updateServerId.@transaction:1` · **Stálá role:** `insulinDao.linkServerIdTransaction`.

**Vstupy:** Zachycené localUuid, serverId; DB a hodiny.

**Výsledek:** Future\<void>.

**Postup a invarianty:** Nejprve pending+serverIdNULL=>synced; teprve potom přiřadí serverId a now všem řádkům UUID.

**Vedlejší účinky:** Dva DB UPDATE v transakci.

**Chyby a limity:** ServerId0 není NULL, takže pending+0 se prvním krokem nepotvrdí. ID se nevaliduje; chyba propaguje.

**Volající:** Callback definovaný v InsulinDoseDao.updateServerId; funkční role insulinDao.linkServerIdTransaction.

**Závislosti:** Rodičovská metoda InsulinDoseDao.updateServerId; linkServerIdTransaction/linkFirstPendingNullId/linkServerIdByUuid.

**Čas a souběh:** Pending_update/deleted/rejected status druhý UPDATE ponechá; může jim doplnit serverovou identitu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-fd0c39fb2a00cacd"></a>
### `@event:insulinDao.linkFirstPendingNullId`

**ID:** `SYMBOL-fd0c39fb2a00cacd` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:337`.

```dart
(t)
```

Rozpozná jedinou větev, kterou pull smí potvrdit jako novou.

**Zdrojová identita:** `InsulinDoseDao.updateServerId.@transaction:1.@where:1` · **Stálá role:** `insulinDao.linkFirstPendingNullId`.

**Vstupy:** $InsulinDosesTableTable t; localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** UUID shodné AND syncStatus=pending AND serverId IS NULL; 0 se neshoduje.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.updateServerId; funkční role insulinDao.linkFirstPendingNullId.

**Závislosti:** Rodičovská metoda InsulinDoseDao.updateServerId; linkServerIdTransaction/linkFirstPendingNullId/linkServerIdByUuid.

**Čas a souběh:** Pending_update/deleted/rejected status druhý UPDATE ponechá; může jim doplnit serverovou identitu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-e8a7edcfd5924ab7"></a>
### `@event:insulinDao.linkServerIdByUuid`

**ID:** `SYMBOL-e8a7edcfd5924ab7` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:348`.

```dart
(t)
```

Vybere řádek k navázání id i při jiném čekajícím statusu.

**Zdrojová identita:** `InsulinDoseDao.updateServerId.@transaction:1.@where:2` · **Stálá role:** `insulinDao.linkServerIdByUuid`.

**Vstupy:** $InsulinDosesTableTable t; localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localUuid.equals(localUuid); bez status nebo isDeleted filtru.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.updateServerId; funkční role insulinDao.linkServerIdByUuid.

**Závislosti:** Rodičovská metoda InsulinDoseDao.updateServerId; linkServerIdTransaction/linkFirstPendingNullId/linkServerIdByUuid.

**Čas a souběh:** Pending_update/deleted/rejected status druhý UPDATE ponechá; může jim doplnit serverovou identitu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-5f1fac1c4bc30e65"></a>
### `InsulinDoseDao.findByServerId`

**ID:** `SYMBOL-5f1fac1c4bc30e65` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:359`.

```dart
Future<InsulinDoseRow?> findByServerId(int serverId)
```

Najde jeden místní řádek podle serverové identity včetně tombstonu.

**Vstupy:** int serverId.

**Výsledek:** Future<InsulinDoseRow?>; null při absenci.

**Postup a invarianty:** WHERE serverId==param, limit 1, getSingleOrNull. Nepřidává isDeleted ani status.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** ServerId v tabulce nemá UNIQUE; při více shodách bez ORDER BY je představitel neurčený. DB chyba není null.

**Volající:** SyncService._upsertInsulinFromServer:5971 a _applyInsulinChangeV2:5243, 5294.

**Závislosti:** serverIdLookup; InsulinDosesTable.serverId nullable, index nonunique.

**Čas a souběh:** Čtení samo nezamyká pozdější zápis; následné operace mají vlastní guardy.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-9497523a8f87b088"></a>
### `@event:insulinDao.serverIdLookup`

**ID:** `SYMBOL-9497523a8f87b088` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:361`.

```dart
(t)
```

Vybere kandidáty představitele serverové identity.

**Zdrojová identita:** `InsulinDoseDao.findByServerId.@where:1` · **Stálá role:** `insulinDao.serverIdLookup`.

**Vstupy:** $InsulinDosesTableTable t; serverId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.serverId.equals(serverId); tombstony jsou přípustné a serverId není UNIQUE.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.findByServerId; funkční role insulinDao.serverIdLookup.

**Závislosti:** Rodičovská metoda InsulinDoseDao.findByServerId; serverIdLookup; InsulinDosesTable.serverId nullable, index nonunique.

**Čas a souběh:** Čtení samo nezamyká pozdější zápis; následné operace mají vlastní guardy.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-4194509d09e6aa04"></a>
### `InsulinDoseDao.findByLocalUuid`

**ID:** `SYMBOL-4194509d09e6aa04` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:367`.

```dart
Future<InsulinDoseRow?> findByLocalUuid(String localUuid)
```

Najde řádek podle jedinečného místního UUID bez filtru viditelnosti.

**Vstupy:** String localUuid.

**Výsledek:** Future<InsulinDoseRow?> nebo null.

**Postup a invarianty:** WHERE localUuid, limit 1, getSingleOrNull; tombstone se vrací.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Žádný výchozí řádek při absenci; chyba DB propaguje.

**Volající:** SyncService._pushVazbyDavek:3002, _dohledatIdDavekProVazby:3185, _upsertInsulinFromServer:6008; panel pozornosti:72.

**Závislosti:** localUuidLookup; UNIQUE localUuid.

**Čas a souběh:** Caller znovu posuzuje stav a smazání; nalezení není potvrzení serverového přijetí.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-be90481cc123829e"></a>
### `@event:insulinDao.localUuidLookup`

**ID:** `SYMBOL-be90481cc123829e` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:369`.

```dart
(t)
```

Najde jednoznačnou místní identitu včetně skrytého řádku.

**Zdrojová identita:** `InsulinDoseDao.findByLocalUuid.@where:1` · **Stálá role:** `insulinDao.localUuidLookup`.

**Vstupy:** $InsulinDosesTableTable t; localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localUuid.equals(localUuid); žádný filtr smazání.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.findByLocalUuid; funkční role insulinDao.localUuidLookup.

**Závislosti:** Rodičovská metoda InsulinDoseDao.findByLocalUuid; localUuidLookup; UNIQUE localUuid.

**Čas a souběh:** Caller znovu posuzuje stav a smazání; nalezení není potvrzení serverového přijetí.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-7cd0655db90dc771"></a>
### `InsulinDoseDao.findByIdempotencyKey`

**ID:** `SYMBOL-7cd0655db90dc771` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:375`.

```dart
Future<InsulinDoseRow?> findByIdempotencyKey(String key)
```

Vrátí již evidovanou dávku pro deduplikaci nebo navázání pullu včetně smazaných.

**Vstupy:** String key přesně podle idempotencyKey.

**Výsledek:** Future<InsulinDoseRow?>.

**Postup a invarianty:** WHERE idempotencyKey, limit 1, getSingleOrNull; bez trim nebo přepočtu klíče.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Přítomný tombstone není totéž co žádný záznam. DB chyba propaguje.

**Volající:** NFC import:1586, _nextFreePenKey:1760; ruční formulář:214; applyPenAutoPrime:157; SyncService:5270, 5991.

**Závislosti:** idempotencyLookup; UNIQUE idempotencyKey.

**Čas a souběh:** Kontrola unikátního klíče sama neřeší závod dvou insertů; constraint je konečná hranice.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-f8cf2e1ece077f77"></a>
### `@event:insulinDao.idempotencyLookup`

**ID:** `SYMBOL-f8cf2e1ece077f77` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:377`.

```dart
(t)
```

Najde obsazený deduplikační klíč včetně tombstonu.

**Zdrojová identita:** `InsulinDoseDao.findByIdempotencyKey.@where:1` · **Stálá role:** `insulinDao.idempotencyLookup`.

**Vstupy:** $InsulinDosesTableTable t; key.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.idempotencyKey.equals(key); nepočítá ani neořezává klíč.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.findByIdempotencyKey; funkční role insulinDao.idempotencyLookup.

**Závislosti:** Rodičovská metoda InsulinDoseDao.findByIdempotencyKey; idempotencyLookup; UNIQUE idempotencyKey.

**Čas a souběh:** Kontrola unikátního klíče sama neřeší závod dvou insertů; constraint je konečná hranice.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-d213e18402f0087c"></a>
### `InsulinDoseDao.findNearDuplicate`

**ID:** `SYMBOL-d213e18402f0087c` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:388`.

```dart
Future<InsulinDoseRow?> findNearDuplicate({
    required double amount,
    required String insulinType,
    required String penSerial,
    required DateTime from,
    required DateTime to,
  })
```

Poskytuje pomocný lookup jednoho nesmazaného záznamu stejného pera, množství a typu v intervalu.

**Vstupy:** required double amount v U, String insulinType, penSerial, DateTime from, to včetně.

**Výsledek:** Future<InsulinDoseRow?> bez zaručeného pořadí při více shodách.

**Postup a invarianty:** WHERE !deleted, stejné serial/type/amount a obě časové hrany; limit 1. Neodlišuje priming, status nebo další fyzické dávky.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Přesná rovnost double není toleranční ani klinický důkaz totožnosti. Žádná validace intervalu; chyby propagují.

**Volající:** Žádný přímý caller v prohledaném mobile/lib; dnešní importPenScanDoses používá getByTimeRange a vlastní rezervace kandidátů.

**Závislosti:** nearDuplicateGuard; nepatří automaticky k provedenému dnešnímu NFC algoritmu.

**Čas a souběh:** Historický komentář fyzické nemožnosti dvou dávek nepovažovat za zaručený invariant.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-e6b3a7867c6ba154"></a>
### `@event:insulinDao.nearDuplicateGuard`

**ID:** `SYMBOL-e6b3a7867c6ba154` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:396`.

```dart
(t)
```

Sestaví historický přesný filtr blízkého záznamu stejného pera.

**Zdrojová identita:** `InsulinDoseDao.findNearDuplicate.@where:1` · **Stálá role:** `insulinDao.nearDuplicateGuard`.

**Vstupy:** $InsulinDosesTableTable t; penSerial, insulinType, amount v U, from, to.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** !deleted AND serial/type/amount přesně shodné AND from<=timestamp<=to; bez prime/status filtru.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.findNearDuplicate; funkční role insulinDao.nearDuplicateGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.findNearDuplicate; nearDuplicateGuard; nepatří automaticky k provedenému dnešnímu NFC algoritmu.

**Čas a souběh:** Historický komentář fyzické nemožnosti dvou dávek nepovažovat za zaručený invariant.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-b1f8edaccc875614"></a>
### `InsulinDoseDao.updateDose`

**ID:** `SYMBOL-b1f8edaccc875614` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:408`.

```dart
Future<bool> updateDose(InsulinDosesTableCompanion entry)
```

Nahradí řádek podle Drift replace z předaného companionu.

**Vstupy:** InsulinDosesTableCompanion entry s identitou a poli požadovanými replace.

**Výsledek:** Future\<bool> podle úspěchu replace.

**Postup a invarianty:** Deleguje update(insulinDosesTable).replace(entry); nepřidává pending_update, now ani obsahový guard.

**Vedlejší účinky:** DB replace/update.

**Chyby a limity:** Constraint a validace Driftu propagují; není obecný bezpečný editor dávky se synchronizační smlouvou.

**Volající:** Přímý caller této DAO metody v mobile/lib nenalezen; BolusCalculatorCubit.updateDose je jiný symbol.

**Závislosti:** Drift UpdateStatement.replace.

**Čas a souběh:** Případná práce se stavem a časem je na calleru; nenahrazuje updateDoseFields.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-b8d8d11a86e31adc"></a>
### `InsulinDoseDao.watchAll`

**ID:** `SYMBOL-b8d8d11a86e31adc` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:413`.

```dart
Stream<List<InsulinDoseRow>> watchAll()
```

Nabízí proud všech nesmazaných dávek bez limitu.

**Vstupy:** Celá insulin_doses, isDeleted=false.

**Výsledek:** Stream<List\<InsulinDoseRow>>, timestamp sestupně.

**Postup a invarianty:** Jeden reaktivní select bez časového, typového nebo statusového filtru.

**Vedlejší účinky:** DB odběr celého viditelného souboru.

**Chyby a limity:** Bez vlastního catch či stránkování; chyby propagují.

**Volající:** Přímý caller této DAO metody v mobile/lib nenalezen; aktuální Deník čte getByTimeRange.

**Závislosti:** allVisible/allNewest; Drift watch.

**Čas a souběh:** Životní cyklus streamu by vlastnil odběratel; shodné timestamp nemají tie-breaker.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-1803c1df70cecf3c"></a>
### `@event:insulinDao.allVisible`

**ID:** `SYMBOL-1803c1df70cecf3c` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:415`.

```dart
(t)
```

Omezí neomezený proud dávek na nesmazané.

**Zdrojová identita:** `InsulinDoseDao.watchAll.@where:1` · **Stálá role:** `insulinDao.allVisible`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.isDeleted.equals(false); nezavádí datum nebo stav odeslání.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.watchAll; funkční role insulinDao.allVisible.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchAll; allVisible/allNewest; Drift watch.

**Čas a souběh:** Životní cyklus streamu by vlastnil odběratel; shodné timestamp nemají tie-breaker.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-5bc1b5c1ceae942b"></a>
### `@event:insulinDao.allNewest`

**ID:** `SYMBOL-5bc1b5c1ceae942b` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:416`.

```dart
(t)
```

Seřadí celou viditelnou historii od nejnovější.

**Zdrojová identita:** `InsulinDoseDao.watchAll.@callback:1` · **Stálá role:** `insulinDao.allNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp).

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.watchAll; funkční role insulinDao.allNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchAll; allVisible/allNewest; Drift watch.

**Čas a souběh:** Životní cyklus streamu by vlastnil odběratel; shodné timestamp nemají tie-breaker.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-5d7d2245584c7b14"></a>
### `InsulinDoseDao.getForStatistics`

**ID:** `SYMBOL-5d7d2245584c7b14` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:421`.

```dart
Future<List<InsulinDoseRow>> getForStatistics({
    required DateTime from,
    required DateTime to,
  })
```

Načte místní dávky určené pro statistiky bez tombstonů a prostřiků.

**Vstupy:** required DateTime from, to včetně; všechny insulinType i sync stavy.

**Výsledek:** Future<List\<InsulinDoseRow>>, DESC timestamp.

**Postup a invarianty:** isDeleted=false AND isPrime=false AND from<=timestamp<=to. Samotný součet ani rozlišení rychlý/bazální zde nepočítá.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Bez validace pořadí hran nebo DB catch; rejected zůstává v sadě.

**Volající:** InsulinStatisticsPage._loadData:103; InsulinCartridgeService.averageDailyU:441 a averageDoseU:460.

**Závislosti:** statisticsVisibleNonPrime/statisticsNewest.

**Čas a souběh:** Caller volí místní začátek dne či 30 dní a typové filtrování; DAO nevyplňuje chybějící dny.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-9532cdf8dce9d4d7"></a>
### `@event:insulinDao.statisticsVisibleNonPrime`

**ID:** `SYMBOL-9532cdf8dce9d4d7` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:427`.

```dart
(t)
```

Vyřadí tombstony a prostřiky ze statistického intervalu.

**Zdrojová identita:** `InsulinDoseDao.getForStatistics.@where:1` · **Stálá role:** `insulinDao.statisticsVisibleNonPrime`.

**Vstupy:** $InsulinDosesTableTable t; from, to.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** !deleted AND !prime AND from<=timestamp<=to; všechny typy a sync stavy zůstávají.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getForStatistics; funkční role insulinDao.statisticsVisibleNonPrime.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getForStatistics; statisticsVisibleNonPrime/statisticsNewest.

**Čas a souběh:** Caller volí místní začátek dne či 30 dní a typové filtrování; DAO nevyplňuje chybějící dny.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-bf489440b83d1e83"></a>
### `@event:insulinDao.statisticsNewest`

**ID:** `SYMBOL-bf489440b83d1e83` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:433`.

```dart
(t)
```

Určí sestupné pořadí podkladů statistik.

**Zdrojová identita:** `InsulinDoseDao.getForStatistics.@callback:1` · **Stálá role:** `insulinDao.statisticsNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp); neprovádí agregaci nebo součet U.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getForStatistics; funkční role insulinDao.statisticsNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getForStatistics; statisticsVisibleNonPrime/statisticsNewest.

**Čas a souběh:** Caller volí místní začátek dne či 30 dní a typové filtrování; DAO nevyplňuje chybějící dny.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-693a70698127b54d"></a>
### `InsulinDoseDao.setIsPrime`

**ID:** `SYMBOL-693a70698127b54d` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:442`.

```dart
Future<void> setIsPrime({required int localId, required bool isPrime})
```

Zapíše ručně zvolený prostřik jako čekající opravu.

**Vstupy:** required int localId, bool isPrime.

**Výsledek:** Future\<void>; počet změněných řádků se calleru nevrací.

**Postup a invarianty:** WHERE localId; isPrime=param, now, status=pending_update i pro dosud novou dávku.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Bez guardu isDeleted či předchozího stavu; nevylučuje chybějící localId samostatnou chybou. DB chyba propaguje.

**Volající:** Přímý caller v mobile/lib nenalezen; aktuální editor používá updateDoseFields a pravidlo pera setIsPrimeByPenRule.

**Závislosti:** stavCekaOprava; manualPrimeLocalIdGuard.

**Čas a souběh:** Opakovaná stejná hodnota opět označí pending_update; neprovádí přepočet IOB přímo.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-d705f3ce0d26c3d6"></a>
### `@event:insulinDao.manualPrimeLocalIdGuard`

**ID:** `SYMBOL-d705f3ce0d26c3d6` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:443`.

```dart
(t)
```

Vybere řádek pro nepodmíněnou ruční opravu prostřiku.

**Zdrojová identita:** `InsulinDoseDao.setIsPrime.@where:1` · **Stálá role:** `insulinDao.manualPrimeLocalIdGuard`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId); nezavádí isDeleted=false.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.setIsPrime; funkční role insulinDao.manualPrimeLocalIdGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.setIsPrime; stavCekaOprava; manualPrimeLocalIdGuard.

**Čas a souběh:** Opakovaná stejná hodnota opět označí pending_update; neprovádí přepočet IOB přímo.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-5f85f6f3bdb45e34"></a>
### `InsulinDoseDao.setIsPrimeByPenRule`

**ID:** `SYMBOL-5f85f6f3bdb45e34` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:465`.

```dart
Future<int> setIsPrimeByPenRule({
    required int localId,
    required bool isPrime,
  })
```

Označí nebo vrátí prostřik a zachová první push skutečně nové dávky.

**Vstupy:** required int localId, bool isPrime; nesmazaný řádek.

**Výsledek:** Future\<int> počet změn z první úspěšné větve nebo z fallback UPDATE.

**Postup a invarianty:** V transaction zachytí now. První UPDATE pro !deleted, pending, serverIdNULL mění jen prime+now. Je-li počet>0, vrací ho. Jinak UPDATE pro !deleted mění prime+now+pending_update.

**Vedlejší účinky:** Jedna nebo dvě DB aktualizace v transakci.

**Chyby a limity:** ID 0 není NULL a vede do opravné větve. Nevaliduje klinické pravidlo prostřiku; DB chyba propaguje.

**Volající:** applyPenAutoPrime:197 a undoAutoPrime:273 v pen_auto_prime_service.dart.

**Závislosti:** penPrimeTransaction/penPrimeNeverPushed/penPrimeExistingVisible; stavCekaOprava.

**Čas a souběh:** Smazané dávky nemění; změna prime za letu pushe je zahrnuta v _stejnyObsah.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-afd7fc7a9151ca1d"></a>
### `@event:insulinDao.penPrimeTransaction`

**ID:** `SYMBOL-afd7fc7a9151ca1d` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:469`.

```dart
()
```

Odliší nový řádek od opravy již evidované dávky při pravidle prostřiku.

**Zdrojová identita:** `InsulinDoseDao.setIsPrimeByPenRule.@transaction:1` · **Stálá role:** `insulinDao.penPrimeTransaction`.

**Vstupy:** Zachycené localId, isPrime; jediné now uvnitř transakce.

**Výsledek:** Future\<int>.

**Postup a invarianty:** První UPDATE !deleted, pending, serverIdNULL ponechá pending. Při úspěchu se vrátí; jinak druhý UPDATE !deleted nastaví pending_update.

**Vedlejší účinky:** Jedna nebo dvě DB aktualizace v transakci.

**Chyby a limity:** ID 0 není NULL a vede do opravné větve. Nevaliduje klinické pravidlo prostřiku; DB chyba propaguje.

**Volající:** Callback definovaný v InsulinDoseDao.setIsPrimeByPenRule; funkční role insulinDao.penPrimeTransaction.

**Závislosti:** Rodičovská metoda InsulinDoseDao.setIsPrimeByPenRule; penPrimeTransaction/penPrimeNeverPushed/penPrimeExistingVisible; stavCekaOprava.

**Čas a souběh:** Smazané dávky nemění; změna prime za letu pushe je zahrnuta v _stejnyObsah.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-19502f857e746d96"></a>
### `@event:insulinDao.penPrimeNeverPushed`

**ID:** `SYMBOL-19502f857e746d96` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:473`.

```dart
(t)
```

Pozná nesmazanou novou dávku, která má zůstat v první insert větvi.

**Zdrojová identita:** `InsulinDoseDao.setIsPrimeByPenRule.@transaction:1.@where:1` · **Stálá role:** `insulinDao.penPrimeNeverPushed`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localId shodné AND !deleted AND syncStatus=pending AND serverId IS NULL; 0 tuto větev nesplní.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.setIsPrimeByPenRule; funkční role insulinDao.penPrimeNeverPushed.

**Závislosti:** Rodičovská metoda InsulinDoseDao.setIsPrimeByPenRule; penPrimeTransaction/penPrimeNeverPushed/penPrimeExistingVisible; stavCekaOprava.

**Čas a souběh:** Smazané dávky nemění; změna prime za letu pushe je zahrnuta v _stejnyObsah.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-cd4fa38958b14fcc"></a>
### `@event:insulinDao.penPrimeExistingVisible`

**ID:** `SYMBOL-cd4fa38958b14fcc` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:488`.

```dart
(t)
```

Povolí opravnou větev pravidla pouze pro nesmazaný řádek.

**Zdrojová identita:** `InsulinDoseDao.setIsPrimeByPenRule.@transaction:1.@where:2` · **Stálá role:** `insulinDao.penPrimeExistingVisible`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localId shodné AND isDeleted=false; může zahrnout synced, pending+0 i rejected.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.setIsPrimeByPenRule; funkční role insulinDao.penPrimeExistingVisible.

**Závislosti:** Rodičovská metoda InsulinDoseDao.setIsPrimeByPenRule; penPrimeTransaction/penPrimeNeverPushed/penPrimeExistingVisible; stavCekaOprava.

**Čas a souběh:** Smazané dávky nemění; změna prime za letu pushe je zahrnuta v _stejnyObsah.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-879f423cbf052616"></a>
### `InsulinDoseDao.nastavitNavrhNoveDavce`

**ID:** `SYMBOL-879f423cbf052616` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:505`.

```dart
Future<int> nastavitNavrhNoveDavce({
    required String idempotencyKey,
    required int suggestionId,
  })
```

Doplní odkaz návrhu korekce pouze k dosud nové dávce bez odkazu.

**Vstupy:** required String idempotencyKey, int suggestionId.

**Výsledek:** Future\<int> počet změn; 0 znamená nenalezený nebo již nezpůsobilý řádek.

**Postup a invarianty:** WHERE key, !deleted, pending, serverIdNULL, bolusSuggestionIdNULL; zapíše suggestionId a now, stav ponechá pending.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Neověřuje rapid, prostřik, časové okno, platnost návrhu ani kladné id. Tyto podmínky volí caller; chyba propaguje.

**Volající:** priraditKorekciPoSkenu:208 v korekce_token.dart po vyberDavkuProKorekci.

**Závislosti:** newSuggestionGuard; bolusSuggestionId; žádný HTTP confirm uvnitř DAO.

**Čas a souběh:** Při již uloženém odkazu, návaznosti na server či tombstonu nic nezapíše. Caller i při 0 spotřebuje token a zkusí hlásit skutečné podání.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-01b4d3e63b992103"></a>
### `@event:insulinDao.newSuggestionGuard`

**ID:** `SYMBOL-01b4d3e63b992103` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:511`.

```dart
(t)
```

Omezí doplnění návrhu na novou nesmazanou dávku bez jiného odkazu.

**Zdrojová identita:** `InsulinDoseDao.nastavitNavrhNoveDavce.@where:1` · **Stálá role:** `insulinDao.newSuggestionGuard`.

**Vstupy:** $InsulinDosesTableTable t; idempotencyKey.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** key shodný AND !deleted AND pending AND serverIdNULL AND bolusSuggestionIdNULL; bez rapid/prime/TTL filtru.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.nastavitNavrhNoveDavce; funkční role insulinDao.newSuggestionGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.nastavitNavrhNoveDavce; newSuggestionGuard; bolusSuggestionId; žádný HTTP confirm uvnitř DAO.

**Čas a souběh:** Při již uloženém odkazu, návaznosti na server či tombstonu nic nezapíše. Caller i při 0 spotřebuje token a zkusí hlásit skutečné podání.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-39db7406f5b14c6c"></a>
### `InsulinDoseDao.updateDoseFields`

**ID:** `SYMBOL-39db7406f5b14c6c` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:531`.

```dart
Future<void> updateDoseFields({
    required int localId,
    required double amount,
    required String insulinType,
    required DateTime timestamp,
    required bool isPrime,
  })
```

Uloží uživatelskou opravu množství, typu, času a prostřiku do trvalého stavu pending_update.

**Vstupy:** required int localId, double amount v U, String insulinType, DateTime timestamp, bool isPrime.

**Výsledek:** Future\<void>; 0 nalezených řádků se samostatně neoznamuje.

**Postup a invarianty:** WHERE localId; zapíše pět předaných polí, status pending_update a now; název, podtyp, poznámku, klíče a isDeleted nemění.

**Vedlejší účinky:** DB UPDATE; bez bezprostředního PATCH.

**Chyby a limity:** DAO nevaliduje U, čas ani povolený typ a nefiltruje isDeleted. UI helper provádí vlastní číselnou a budoucí časovou kontrolu. Chyba DB propaguje.

**Volající:** ulozitOpravuDavky v record_history_page.dart:158; poté caller best-effort upraví připomínku.

**Závislosti:** stavCekaOprava; doseEditLocalIdGuard; SyncService posílá update_existing.

**Čas a souběh:** Nová oprava rejected se znovu zařadí. Zápis z dosud otevřeného editoru nemá v DAO verzi ani guard proti tombstonu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-4162f02723bba9dd"></a>
### `@event:insulinDao.doseEditLocalIdGuard`

**ID:** `SYMBOL-4162f02723bba9dd` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:538`.

```dart
(t)
```

Vybere dávku pro přepsání editačních polí a pending_update.

**Zdrojová identita:** `InsulinDoseDao.updateDoseFields.@where:1` · **Stálá role:** `insulinDao.doseEditLocalIdGuard`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId); bez verze, původního stavu nebo tombstone guardu.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.updateDoseFields; funkční role insulinDao.doseEditLocalIdGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.updateDoseFields; stavCekaOprava; doseEditLocalIdGuard; SyncService posílá update_existing.

**Čas a souběh:** Nová oprava rejected se znovu zařadí. Zápis z dosud otevřeného editoru nemá v DAO verzi ani guard proti tombstonu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-18401c8502a6b2f0"></a>
### `InsulinDoseDao.jidloZeZameru`

**ID:** `SYMBOL-18401c8502a6b2f0` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:575`.

```dart
static String? jidloZeZameru(String operation)
```

Vyjme lokální UUID jídla z operace ruční vazby.

**Vstupy:** String operation.

**Výsledek:** String?; null pro každý řetězec bez prefixu link:, jinak zbytek i prázdný.

**Postup a invarianty:** startsWith(zamerPrefixPriradit) ? substring(prefix.length) : null.

**Vedlejší účinky:** Žádný; práce s řetězcem.

**Chyby a limity:** Nevaliduje UUID ani známou hodnotu unlink; link: vrátí prázdný řetězec.

**Volající:** stavZameru; SyncService._pushVazbyDavek:3019; panel pozornosti:73.

**Závislosti:** zamerPrefixPriradit=link:.

**Čas a souběh:** Parsování nemá stav nebo DB; null interpretují calleři jako odpárování.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-fb46f90fcfdb4043"></a>
### `InsulinDoseDao.ulozitZamerVazby`

**ID:** `SYMBOL-fb46f90fcfdb4043` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:585`.

```dart
Future<void> ulozitZamerVazby({
    required InsulinDoseRow dose,
    required String? mealEventLocalUuid,
    required int? mealEventServerId,
  })
```

Uloží poslední ruční volbu vazby a ihned ji promítne do místního řádku dávky.

**Vstupy:** InsulinDoseRow dose; required String? mealEventLocalUuid; required int? mealEventServerId.

**Výsledek:** Future\<void> po transakci; null místní UUID znamená unlink.

**Postup a invarianty:** V transaction smaže všechny insulin_link řádky pro dose.localUuid, vloží čerstvý link:\<localUUID> nebo unlink s now a default attempts 0, pak updateMealEventId(dose.localId, mealEventServerId).

**Vedlejší účinky:** DELETE+INSERT sync_queue a UPDATE insulin_doses v jedné deklarované transakci.

**Chyby a limity:** Nekontroluje soulad dose.localId a localUuid, existenci jídla/dávky ani konzistenci obou parametrů jídla. DB chyba propaguje.

**Volající:** ulozitRucniVazbu:332 v record_history_page.dart předává jidlo.localUuid a jidlo.serverId.

**Závislosti:** attachedDatabase.syncQueueTable; SyncQueueTableCompanion.insert; updateMealEventId; storeLinkIntentTransaction/replaceOlderLinkIntents.

**Čas a souběh:** Nahrazuje i odmítnutý starý záměr; lokální null u dosud neodeslaného jídla se od záměru unlink odlišuje frontou.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-3ae09f261cd03c11"></a>
### `@event:insulinDao.storeLinkIntentTransaction`

**ID:** `SYMBOL-3ae09f261cd03c11` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:591`.

```dart
()
```

Nahradí záměr vazby a lokální zobrazení jako jednu deklarovanou změnu.

**Zdrojová identita:** `InsulinDoseDao.ulozitZamerVazby.@transaction:1` · **Stálá role:** `insulinDao.storeLinkIntentTransaction`.

**Vstupy:** dose, mealEventLocalUuid, mealEventServerId; sync_queue; hodiny.

**Výsledek:** Future\<void>.

**Postup a invarianty:** DELETE starých insulin_link pro UUID; INSERT link:\<UUID> nebo unlink s now; await updateMealEventId(dose.localId, serverId).

**Vedlejší účinky:** DELETE+INSERT sync_queue a UPDATE insulin_doses v jedné deklarované transakci.

**Chyby a limity:** Nekontroluje soulad dose.localId a localUuid, existenci jídla/dávky ani konzistenci obou parametrů jídla. DB chyba propaguje.

**Volající:** Callback definovaný v InsulinDoseDao.ulozitZamerVazby; funkční role insulinDao.storeLinkIntentTransaction.

**Závislosti:** Rodičovská metoda InsulinDoseDao.ulozitZamerVazby; attachedDatabase.syncQueueTable; SyncQueueTableCompanion.insert; updateMealEventId; storeLinkIntentTransaction/replaceOlderLinkIntents.

**Čas a souběh:** Nahrazuje i odmítnutý starý záměr; lokální null u dosud neodeslaného jídla se od záměru unlink odlišuje frontou.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-9ba960b2e4b1ae2c"></a>
### `@event:insulinDao.replaceOlderLinkIntents`

**ID:** `SYMBOL-9ba960b2e4b1ae2c` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:594`.

```dart
(t)
```

Vybere všechny starší záměry stejné dávky, které nová volba nahradí.

**Zdrojová identita:** `InsulinDoseDao.ulozitZamerVazby.@transaction:1.@where:1` · **Stálá role:** `insulinDao.replaceOlderLinkIntents`.

**Vstupy:** $SyncQueueTableTable t; dose.localUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** entityType=insulin_link AND entityLocalUuid=dose.localUuid; včetně attempts>=8.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.ulozitZamerVazby; funkční role insulinDao.replaceOlderLinkIntents.

**Závislosti:** Rodičovská metoda InsulinDoseDao.ulozitZamerVazby; attachedDatabase.syncQueueTable; SyncQueueTableCompanion.insert; updateMealEventId; storeLinkIntentTransaction/replaceOlderLinkIntents.

**Čas a souběh:** Nahrazuje i odmítnutý starý záměr; lokální null u dosud neodeslaného jídla se od záměru unlink odlišuje frontou.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-d39b1288a2035d25"></a>
### `InsulinDoseDao.getZameryVazby`

**ID:** `SYMBOL-d39b1288a2035d25` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:615`.

```dart
Future<List<SyncQueueRow>> getZameryVazby()
```

Načte všechny neuzavřené záměry vazeb včetně odmítnutých.

**Vstupy:** sync_queue s entityType=insulin_link.

**Výsledek:** Future<List\<SyncQueueRow>> ASC createdAt.

**Postup a invarianty:** Select pouze podle typu; žádný attempts/backoff/limit.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Nevylučuje chybné operation ani neexistující dávku; caller řeší použití a chyby DB.

**Volající:** SyncService._pushVazbyDavek:2985 filtruje attempts<8; odeslatNevyrizeneZnovu:3244 používá seznam pro sledování.

**Závislosti:** frontaVazbaDavky; linkIntentRows/linkIntentsOldest.

**Čas a souběh:** Výsledek není sám sada způsobilá k okamžitému odeslání.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-48d75098c283fb45"></a>
### `@event:insulinDao.linkIntentRows`

**ID:** `SYMBOL-48d75098c283fb45` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:618`.

```dart
(t)
```

Vybere celý typ fronty ručních vazeb.

**Zdrojová identita:** `InsulinDoseDao.getZameryVazby.@where:1` · **Stálá role:** `insulinDao.linkIntentRows`.

**Vstupy:** $SyncQueueTableTable t.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.entityType.equals(frontaVazbaDavky); žádný attempts filtr.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getZameryVazby; funkční role insulinDao.linkIntentRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getZameryVazby; frontaVazbaDavky; linkIntentRows/linkIntentsOldest.

**Čas a souběh:** Výsledek není sám sada způsobilá k okamžitému odeslání.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-c31081a98270dcb4"></a>
### `@event:insulinDao.linkIntentsOldest`

**ID:** `SYMBOL-c31081a98270dcb4` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:619`.

```dart
(t)
```

Seřadí neuzavřené záměry podle založení.

**Zdrojová identita:** `InsulinDoseDao.getZameryVazby.@callback:1` · **Stálá role:** `insulinDao.linkIntentsOldest`.

**Vstupy:** $SyncQueueTableTable t.

**Výsledek:** OrderingTerm ASC createdAt.

**Postup a invarianty:** OrderingTerm.asc(t.createdAt); bez dodatečného id tie-breakeru.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getZameryVazby; funkční role insulinDao.linkIntentsOldest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getZameryVazby; frontaVazbaDavky; linkIntentRows/linkIntentsOldest.

**Čas a souběh:** Výsledek není sám sada způsobilá k okamžitému odeslání.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-0fbbcba859790268"></a>
### `InsulinDoseDao.watchZameryVazby`

**ID:** `SYMBOL-0fbbcba859790268` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:624`.

```dart
Stream<Map<String, StavZameruVazby>> watchZameryVazby()
```

Vydává mapu místního UUID dávky na stav jejího neuzavřeného záměru.

**Vstupy:** Všechny sync_queue řádky entityType=insulin_link.

**Výsledek:** Stream<Map<String, StavZameruVazby>>; při žádných řádcích prázdná mapa.

**Postup a invarianty:** watch vybraných řádků, map comprehension r.entityLocalUuid:stavZameru(r).

**Vedlejší účinky:** DB odběr a alokace mapy.

**Chyby a limity:** Nemá ORDER BY ani UNIQUE pro typ+UUID ve schématu; při duplicitách vyhraje poslední položka vráceného seznamu bez určeného pořadí. Chyba není prázdná mapa.

**Volající:** RecordHistoryPage:504; stavZameru.

**Závislosti:** linkIntentWatchRows/linkIntentStateMap; stavZameru.

**Čas a souběh:** Běžná cesta ulozitZamerVazby staré záměry maže; mapování samo duplicity nedokazuje ani neopravuje.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-960a4f4501eb5fdf"></a>
### `@event:insulinDao.linkIntentWatchRows`

**ID:** `SYMBOL-960a4f4501eb5fdf` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:627`.

```dart
(t)
```

Omezí živý seznam na všechny ruční vazby dávky.

**Zdrojová identita:** `InsulinDoseDao.watchZameryVazby.@where:1` · **Stálá role:** `insulinDao.linkIntentWatchRows`.

**Vstupy:** $SyncQueueTableTable t.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** entityType=insulin_link; zahrnuje odmítnuté záměry.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.watchZameryVazby; funkční role insulinDao.linkIntentWatchRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchZameryVazby; linkIntentWatchRows/linkIntentStateMap; stavZameru.

**Čas a souběh:** Běžná cesta ulozitZamerVazby staré záměry maže; mapování samo duplicity nedokazuje ani neopravuje.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-aa894cbd0507d4e8"></a>
### `@event:insulinDao.linkIntentStateMap`

**ID:** `SYMBOL-aa894cbd0507d4e8` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:630`.

```dart
(rows)
```

Přeloží frontový snapshot do mapy pro stav u dávky v Deníku.

**Zdrojová identita:** `InsulinDoseDao.watchZameryVazby.@map:1` · **Stálá role:** `insulinDao.linkIntentStateMap`.

**Vstupy:** List\<SyncQueueRow> rows.

**Výsledek:** Map<String, StavZameruVazby>.

**Postup a invarianty:** Pro každý r map entry r.entityLocalUuid:stavZameru(r). Případné duplicitní klíče přepíše poslední položka bez zaručeného SQL pořadí.

**Vedlejší účinky:** Převod vydaného DB snapshotu v paměti; žádný zápis.

**Chyby a limity:** Bez catch; případné čtecí či mapovací výjimky přejdou do navazujícího streamu.

**Volající:** Callback definovaný v InsulinDoseDao.watchZameryVazby; funkční role insulinDao.linkIntentStateMap.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchZameryVazby; linkIntentWatchRows/linkIntentStateMap; stavZameru.

**Čas a souběh:** Běžná cesta ulozitZamerVazby staré záměry maže; mapování samo duplicity nedokazuje ani neopravuje.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-184be966cd223dc5"></a>
### `InsulinDoseDao.stavZameru`

**ID:** `SYMBOL-184be966cd223dc5` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:637`.

```dart
static StavZameruVazby stavZameru(SyncQueueRow r)
```

Vybere viditelnou čekající nebo odmítnutou roli záměru.

**Vstupy:** SyncQueueRow r s attempts a operation.

**Výsledek:** StavZameruVazby.

**Postup a invarianty:** Nejprve attempts>=SyncQueueDao.maxSyncAttempts => odmitnuto; jinak jidloZeZameru(operation)==null => cekaOdparovani, jinak cekaPrirazeni.

**Vedlejší účinky:** Žádný.

**Chyby a limity:** Nekontroluje entityType, validitu UUID, chybu nebo backoff. Neznámá operation pod prahem se zobrazí jako čekající odpárování.

**Volající:** watchZameryVazby map callback.

**Závislosti:** StavZameruVazby; jidloZeZameru; SyncQueueDao.maxSyncAttempts=8.

**Čas a souběh:** Prahová hodnota 8 z jiné DAO třídy; nejde o síťový pokus provedený touto funkcí.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-5d1583d12ed20f59"></a>
### `InsulinDoseDao.maZamerVazby`

**ID:** `SYMBOL-5d1583d12ed20f59` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:649`.

```dart
Future<bool> maZamerVazby(String doseLocalUuid)
```

Zjistí, zda aktivní záměr dávky chrání její mealEventId před pullem.

**Vstupy:** String doseLocalUuid.

**Výsledek:** Future\<bool> zda existuje alespoň jeden příslušný řádek attempts<8.

**Postup a invarianty:** Select sync_queue:entityType insulin_link, entityLocalUuid shodné, attempts<max; limit 1; vrátí r!=null.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Nekontroluje operation, backoff ani existenci dávky; chyba DB propaguje.

**Volající:** SyncService._upsertInsulinFromServer:5976 a6001 před updateMealEventId.

**Závislosti:** activeLinkIntentGuard; SyncQueueDao.maxSyncAttempts.

**Čas a souběh:** Odmítnutý záměr zůstává viditelný, ale přestává chránit lokální vazbu. Kontrola a následný update v calleru nejsou jedna transakce.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-b6d3c7ba15b6c778"></a>
### `@event:insulinDao.activeLinkIntentGuard`

**ID:** `SYMBOL-b6d3c7ba15b6c778` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:653`.

```dart
(t)
```

Vymezí aktivní záměr, který dosud chrání vazbu před pullem.

**Zdrojová identita:** `InsulinDoseDao.maZamerVazby.@where:1` · **Stálá role:** `insulinDao.activeLinkIntentGuard`.

**Vstupy:** $SyncQueueTableTable t; doseLocalUuid; maxSyncAttempts8.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** entityType=insulin_link AND entityLocalUuid=doseLocalUuid AND attempts<8; operation/backoff neřeší.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.maZamerVazby; funkční role insulinDao.activeLinkIntentGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.maZamerVazby; activeLinkIntentGuard; SyncQueueDao.maxSyncAttempts.

**Čas a souběh:** Odmítnutý záměr zůstává viditelný, ale přestává chránit lokální vazbu. Kontrola a následný update v calleru nejsou jedna transakce.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-5cec50e24ef6aab7"></a>
### `InsulinDoseDao.uzavritZamerVazby`

**ID:** `SYMBOL-5cec50e24ef6aab7` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:667`.

```dart
Future<bool> uzavritZamerVazby({
    required int queueId,
    required String doseLocalUuid,
    required int? mealEventServerId,
  })
```

Uzavře konkrétní odeslaný záměr a promítne serverem přijatou vazbu.

**Vstupy:** required int queueId, String doseLocalUuid, int? mealEventServerId.

**Výsledek:** Future\<bool>; false pokud queueId už neexistuje, true po smazání existujícího záměru a pokusu o UPDATE dávky.

**Postup a invarianty:** V transaction DELETE sync_queue WHERE id. Je-li0, vrátífalse. Jinak UPDATE dávky WHERE UUID s mealEventId a now, vrátítrue bez kontroly počtu dávek.

**Vedlejší účinky:** DELETE fronty a případný UPDATE dávky v transakci.

**Chyby a limity:** Nekontroluje entityType ani příslušnost queueId k doseLocalUuid; caller musí předat konzistentní dvojici. DB chyba propaguje.

**Volající:** SyncService._pushVazbyDavek:3053 po 200/204 a kontrole generace účtu.

**Závislosti:** closeLinkIntentTransaction/closeExactQueueRow/closeLinkedDoseUuid.

**Čas a souběh:** Novější záměr má jiné id, staré ACK po jeho nahrazení vrátífalse. True samo nedokazuje existenci aktualizované dávky.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-6771aa190fe74daf"></a>
### `@event:insulinDao.closeLinkIntentTransaction`

**ID:** `SYMBOL-6771aa190fe74daf` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:673`.

```dart
()
```

Vyhodnotí, zda se odeslaný záměr stále může uzavřít.

**Zdrojová identita:** `InsulinDoseDao.uzavritZamerVazby.@transaction:1` · **Stálá role:** `insulinDao.closeLinkIntentTransaction`.

**Vstupy:** queueId, doseLocalUuid, mealEventServerId; fronta a dávky.

**Výsledek:** Future\<bool>.

**Postup a invarianty:** Smaže přesný queueId; při 0 false. Jinak nastaví vazbu a now dávce podle UUID a vrátítrue i při 0 upravených dávkách.

**Vedlejší účinky:** DELETE fronty a případný UPDATE dávky v transakci.

**Chyby a limity:** Nekontroluje entityType ani příslušnost queueId k doseLocalUuid; caller musí předat konzistentní dvojici. DB chyba propaguje.

**Volající:** Callback definovaný v InsulinDoseDao.uzavritZamerVazby; funkční role insulinDao.closeLinkIntentTransaction.

**Závislosti:** Rodičovská metoda InsulinDoseDao.uzavritZamerVazby; closeLinkIntentTransaction/closeExactQueueRow/closeLinkedDoseUuid.

**Čas a souběh:** Novější záměr má jiné id, staré ACK po jeho nahrazení vrátífalse. True samo nedokazuje existenci aktualizované dávky.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-3016233623a2a3b3"></a>
### `@event:insulinDao.closeExactQueueRow`

**ID:** `SYMBOL-3016233623a2a3b3` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:675`.

```dart
(t)
```

Vybere konkrétní odeslaný řádek fronty bez zásahu novějšího id.

**Zdrojová identita:** `InsulinDoseDao.uzavritZamerVazby.@transaction:1.@where:1` · **Stálá role:** `insulinDao.closeExactQueueRow`.

**Vstupy:** $SyncQueueTableTable t; queueId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.id.equals(queueId); entityType a UUID se zde znovu neověřují.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.uzavritZamerVazby; funkční role insulinDao.closeExactQueueRow.

**Závislosti:** Rodičovská metoda InsulinDoseDao.uzavritZamerVazby; closeLinkIntentTransaction/closeExactQueueRow/closeLinkedDoseUuid.

**Čas a souběh:** Novější záměr má jiné id, staré ACK po jeho nahrazení vrátífalse. True samo nedokazuje existenci aktualizované dávky.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-9e29576f8023c8d0"></a>
### `@event:insulinDao.closeLinkedDoseUuid`

**ID:** `SYMBOL-9e29576f8023c8d0` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:678`.

```dart
(t)
```

Vybere dávku pro lokální promítnutí potvrzené vazby.

**Zdrojová identita:** `InsulinDoseDao.uzavritZamerVazby.@transaction:1.@where:2` · **Stálá role:** `insulinDao.closeLinkedDoseUuid`.

**Vstupy:** $InsulinDosesTableTable t; doseLocalUuid.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localUuid.equals(doseLocalUuid); bez status a isDeleted filtru.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.uzavritZamerVazby; funkční role insulinDao.closeLinkedDoseUuid.

**Závislosti:** Rodičovská metoda InsulinDoseDao.uzavritZamerVazby; closeLinkIntentTransaction/closeExactQueueRow/closeLinkedDoseUuid.

**Čas a souběh:** Novější záměr má jiné id, staré ACK po jeho nahrazení vrátífalse. True samo nedokazuje existenci aktualizované dávky.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-d33c0f0d64fa3cdc"></a>
### `InsulinDoseDao.updateMealEventId`

**ID:** `SYMBOL-d33c0f0d64fa3cdc` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:691`.

```dart
Future<int> updateMealEventId(int localId, int? mealEventId)
```

Zapíše nebo vymaže serverové ID přiřazeného výskytu jídla.

**Vstupy:** int localId; int? mealEventId je serverové id jídla, null vymaže vazbu.

**Výsledek:** Future\<int> počet řádků dávky.

**Postup a invarianty:** UPDATE WHERE localId s Value(mealEventId) a now; status ani tombstone nemění.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Nekontroluje serverovou existenci, kladnost ID nebo aktivní záměr; tyto podmínky řeší caller. Chyba propaguje.

**Volající:** ulozitZamerVazby; SyncService._upsertInsulinFromServer:5977, 6002.

**Závislosti:** mealLinkLocalIdGuard; Value(null) znamená SQL NULL.

**Čas a souběh:** Pull před voláním zvlášť zjišťuje maZamerVazby; tento UPDATE nemá vlastní SQL guard záměru.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-c89cb3e010ad52af"></a>
### `@event:insulinDao.mealLinkLocalIdGuard`

**ID:** `SYMBOL-c89cb3e010ad52af` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:692`.

```dart
(t)
```

Vybere lokální řádek, kterému se zapíše serverová vazba.

**Zdrojová identita:** `InsulinDoseDao.updateMealEventId.@where:1` · **Stálá role:** `insulinDao.mealLinkLocalIdGuard`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId); fronta záměrů se v tomto predikátu nečte.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.updateMealEventId; funkční role insulinDao.mealLinkLocalIdGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.updateMealEventId; mealLinkLocalIdGuard; Value(null) znamená SQL NULL.

**Čas a souběh:** Pull před voláním zvlášť zjišťuje maZamerVazby; tento UPDATE nemá vlastní SQL guard záměru.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-fab0552026edc3dd"></a>
### `InsulinDoseDao.updateTypeFields`

**ID:** `SYMBOL-fab0552026edc3dd` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:711`.

```dart
Future<int> updateTypeFields({
    required int localId,
    required String insulinType,
    required String insulinName,
    String? insulinSubtype,
    String? penSerial,
  })
```

Promítne serverový typ, název, podtyp a pero pouze do stále synced dávky.

**Vstupy:** required localId, insulinType, insulinName; nullable insulinSubtype, penSerial s default null.

**Výsledek:** Future\<int> počet shodných synced řádků.

**Postup a invarianty:** WHERE localId AND syncStatus=synced; nastaví všechna čtyři pole a now. Omitted nullable parametr se zapisuje jako NULL.

**Vedlejší účinky:** DB UPDATE bez vytvoření nové čekající opravy.

**Chyby a limity:** Typ/název nevaliduje; isDeleted není guard. Chyba DB propaguje.

**Volající:** Lokální refreshTypeIfSynced uvnitř SyncService._upsertInsulinFromServer:5955; caller nejprve kontroluje rozdíl.

**Závislosti:** serverTypeSyncedGuard; Value pro nullable podtyp/pero.

**Čas a souběh:** SQL status chrání editaci, která mezi kontrolou calleru a zápisem přešla na pending_update.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-48cd3255318b4d2a"></a>
### `@event:insulinDao.serverTypeSyncedGuard`

**ID:** `SYMBOL-48cd3255318b4d2a` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:722`.

```dart
(t)
```

Ochrání čekající uživatelskou opravu před serverovým přepsáním typu.

**Zdrojová identita:** `InsulinDoseDao.updateTypeFields.@where:1` · **Stálá role:** `insulinDao.serverTypeSyncedGuard`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localId shodné AND syncStatus=synced; smazání samostatně nefiltruje.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.updateTypeFields; funkční role insulinDao.serverTypeSyncedGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.updateTypeFields; serverTypeSyncedGuard; Value pro nullable podtyp/pero.

**Čas a souběh:** SQL status chrání editaci, která mezi kontrolou calleru a zápisem přešla na pending_update.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-638022079ea63494"></a>
### `InsulinDoseDao.getByMealEventId`

**ID:** `SYMBOL-638022079ea63494` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:739`.

```dart
Future<List<InsulinDoseRow>> getByMealEventId(int mealEventId)
```

Načte nesmazané dávky přiřazené k serverovému ID výskytu jídla.

**Vstupy:** int mealEventId odpovídá uloženému serverovému odkazu.

**Výsledek:** Future<List\<InsulinDoseRow>>, ASC timestamp.

**Postup a invarianty:** WHERE mealEventId shodné AND !deleted; žádný rapid/non-prime/status filtr.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Komentář v kódu říká lokální ID a rapid, ale query to nedokládá a skutečné streamové callery předávají serverová ID. Chyba DB propaguje.

**Volající:** Přímý caller této jednorázové metody v mobile/lib nenalezen; Deník používá watchByMealEventId.

**Závislosti:** mealSingleRows/mealSingleChronological; InsulinDosesTable.mealEventId.

**Čas a souběh:** Při více dávkách je pořadí od nejstarší; shodný čas bez dalšího řazení.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-b53bdd985c4bb4f4"></a>
### `@event:insulinDao.mealSingleRows`

**ID:** `SYMBOL-b53bdd985c4bb4f4` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:742`.

```dart
(t)
```

Vybere nesmazané dávky konkrétní uložené serverové vazby.

**Zdrojová identita:** `InsulinDoseDao.getByMealEventId.@where:1` · **Stálá role:** `insulinDao.mealSingleRows`.

**Vstupy:** $InsulinDosesTableTable t; mealEventId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** mealEventId shodné AND isDeleted=false; nefiltruje rapid nebo prime.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getByMealEventId; funkční role insulinDao.mealSingleRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getByMealEventId; mealSingleRows/mealSingleChronological; InsulinDosesTable.mealEventId.

**Čas a souběh:** Při více dávkách je pořadí od nejstarší; shodný čas bez dalšího řazení.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-cd0d79f574f613c2"></a>
### `@event:insulinDao.mealSingleChronological`

**ID:** `SYMBOL-cd0d79f574f613c2` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:745`.

```dart
(t)
```

Seřadí jednorázový seznam dávek jídla časově vzestupně.

**Zdrojová identita:** `InsulinDoseDao.getByMealEventId.@callback:1` · **Stálá role:** `insulinDao.mealSingleChronological`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm ASC timestamp.

**Postup a invarianty:** OrderingTerm.asc(t.timestamp).

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getByMealEventId; funkční role insulinDao.mealSingleChronological.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getByMealEventId; mealSingleRows/mealSingleChronological; InsulinDosesTable.mealEventId.

**Čas a souběh:** Při více dávkách je pořadí od nejstarší; shodný čas bez dalšího řazení.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-151441b3dc4d0547"></a>
### `InsulinDoseDao.watchByMealEventId`

**ID:** `SYMBOL-151441b3dc4d0547` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:750`.

```dart
Stream<List<InsulinDoseRow>> watchByMealEventId(int mealEventId)
```

Vydává nesmazané dávky jednoho serverového výskytu jídla pro Deník.

**Vstupy:** int mealEventId je serverové id.

**Výsledek:** Stream<List\<InsulinDoseRow>>, ASC timestamp.

**Postup a invarianty:** Stejný predikát jako getByMealEventId a watch; nefiltruje typ ani prostřiky.

**Vedlejší účinky:** DB odběr.

**Chyby a limity:** Samo neřeší jídlo, které ještě nemá serverId; bez statusového filtru mohou být vidět lokální opravy. Streamová chyba propaguje.

**Volající:** RecordHistoryPage:1578 jen pokud serverMealEventId!=null.

**Závislosti:** mealWatchRows/mealWatchChronological.

**Čas a souběh:** Reaguje na tabulku dávek; nepočítá znovu jídlo nebo dávkovou radu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-4a3e12ac68fa6cd5"></a>
### `@event:insulinDao.mealWatchRows`

**ID:** `SYMBOL-4a3e12ac68fa6cd5` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:753`.

```dart
(t)
```

Vybere nesmazané dávky pro živý podvýpis jednoho serverového jídla.

**Zdrojová identita:** `InsulinDoseDao.watchByMealEventId.@where:1` · **Stálá role:** `insulinDao.mealWatchRows`.

**Vstupy:** $InsulinDosesTableTable t; mealEventId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** mealEventId shodné AND isDeleted=false; stejné podmínky jako jednorázové čtení.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.watchByMealEventId; funkční role insulinDao.mealWatchRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchByMealEventId; mealWatchRows/mealWatchChronological.

**Čas a souběh:** Reaguje na tabulku dávek; nepočítá znovu jídlo nebo dávkovou radu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-943f7c422a672990"></a>
### `@event:insulinDao.mealWatchChronological`

**ID:** `SYMBOL-943f7c422a672990` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:756`.

```dart
(t)
```

Určí vzestupné časové pořadí podřádků dávek v Deníku.

**Zdrojová identita:** `InsulinDoseDao.watchByMealEventId.@callback:1` · **Stálá role:** `insulinDao.mealWatchChronological`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm ASC timestamp.

**Postup a invarianty:** OrderingTerm.asc(t.timestamp); žádná časová podobnost se zde nehledá.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.watchByMealEventId; funkční role insulinDao.mealWatchChronological.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchByMealEventId; mealWatchRows/mealWatchChronological.

**Čas a souběh:** Reaguje na tabulku dávek; nepočítá znovu jídlo nebo dávkovou radu.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-69f2411a019abe6f"></a>
### `InsulinDoseDao.watchByMealEventIds`

**ID:** `SYMBOL-69f2411a019abe6f` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:765`.

```dart
Stream<List<InsulinDoseRow>> watchByMealEventIds(
    Iterable<int> mealEventServerIds,
  )
```

Jedním proudem načte nesmazané dávky všech předaných serverových výskytů jídla.

**Vstupy:** Iterable\<int> mealEventServerIds.

**Výsledek:** Stream<List\<InsulinDoseRow>>, ASC timestamp; prázdný vstup =>jedna hodnota const[] bez DB dotazu.

**Postup a invarianty:** Nejprve toSet().toList odstraní duplicitní ID; neprázdné WHERE mealEventId IN ids AND !deleted; bez prime/type/status filtru.

**Vedlejší účinky:** DB odběr pouze u neprázdného seznamu.

**Chyby a limity:** Bez validace kladných ID; caller musí vytvořit nový stream při změně sady. Chyba neprázdného dotazu propaguje.

**Volající:** DashboardPage._vazaneDavky:3161 cacheuje stream podle serverIdJidel.join.

**Závislosti:** mealManyRows/mealManyChronological; Stream.value.

**Čas a souběh:** Sada ID je zachycena při volání; samotná změna původního Iterable neobnoví query.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-fb045e7c499b3da4"></a>
### `@event:insulinDao.mealManyRows`

**ID:** `SYMBOL-fb045e7c499b3da4` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:772`.

```dart
(t)
```

Vybere nesmazané dávky všech zachycených serverových id jídel.

**Zdrojová identita:** `InsulinDoseDao.watchByMealEventIds.@where:1` · **Stálá role:** `insulinDao.mealManyRows`.

**Vstupy:** $InsulinDosesTableTable t; odduplikovaný List\<int> ids.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** mealEventId IN ids AND isDeleted=false; žádný filtr rapid/prime/syncStatus.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.watchByMealEventIds; funkční role insulinDao.mealManyRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchByMealEventIds; mealManyRows/mealManyChronological; Stream.value.

**Čas a souběh:** Sada ID je zachycena při volání; samotná změna původního Iterable neobnoví query.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-b90e1f8ece990b84"></a>
### `@event:insulinDao.mealManyChronological`

**ID:** `SYMBOL-b90e1f8ece990b84` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:774`.

```dart
(t)
```

Řadí společný proud přiřazených dávek od nejstarší.

**Zdrojová identita:** `InsulinDoseDao.watchByMealEventIds.@callback:1` · **Stálá role:** `insulinDao.mealManyChronological`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm ASC timestamp.

**Postup a invarianty:** OrderingTerm.asc(t.timestamp); skupiny jídel zde samostatně neřadí.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.watchByMealEventIds; funkční role insulinDao.mealManyChronological.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchByMealEventIds; mealManyRows/mealManyChronological; Stream.value.

**Čas a souběh:** Sada ID je zachycena při volání; samotná změna původního Iterable neobnoví query.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-64e6a706fa9556db"></a>
### `InsulinDoseDao.oknoIob`

**ID:** `SYMBOL-64e6a706fa9556db` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:783`.

```dart
static Duration oknoIob({int? hoursBack})
```

Určí délku okna nabírání dávek pro IOB nebo explicitní historii.

**Vstupy:** int? hoursBack; implicitní aktivní IobCalculator.oknoMin v minutách.

**Výsledek:** Duration.

**Postup a invarianty:** Nenull hoursBack přímo Duration(hours:hoursBack); jinak Duration(minutes:IobCalculator.oknoMin), které je max aktivních DIA nejméně 300 min.

**Vedlejší účinky:** Žádný DB zápis; čtení statických parametrů.

**Chyby a limity:** Explicitní 0 či záporná hodnota není DAO odmítnuta a obchází minimum 300 min. Neprokazuje klinickou vhodnost DIA.

**Volající:** getRecentForIob, getUnsyncedRecentForIob, watchRecentForIob; formulář dávky používá hoursBack720.

**Závislosti:** IobCalculator.oknoMin/oknoProParametry; Duration.

**Čas a souběh:** Bez explicitního okna čte aktuální parametry při vytvoření dotazu, nikoli při každé pozdější emisi.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-a4ba98460daf1229"></a>
### `InsulinDoseDao.getRecentForIob`

**ID:** `SYMBOL-a4ba98460daf1229` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:789`.

```dart
Future<List<InsulinDoseRow>> getRecentForIob({int? hoursBack})
```

Načte nesmazané dávky od časové dolní meze pro výpočet IOB či historii.

**Vstupy:** int? hoursBack; now.toUtc; oknoIob.

**Výsledek:** Future<List\<InsulinDoseRow>>, DESC timestamp.

**Postup a invarianty:** Zachytí since=nowUTC-okno; WHERE !deleted AND timestamp>=since. Bez horní meze, bez filtru prime/type/status nebo limitu.

**Vedlejší účinky:** Jednorázové DB čtení.

**Chyby a limity:** Vrácená sada není již spočtené IOB; IobCalculator zvlášť vynechá prime, ne-rapid i budoucí dávky. Chyba propaguje.

**Volající:** DashboardBloc timer:429; BolusCalculatorCubit:505, 833, 1078; InsulinEntryPage:156 s hoursBack720.

**Závislosti:** oknoIob; iobRecentRows/iobRecentNewest; IobCalculator.calculateIobPresne:282–292.

**Čas a souběh:** Mez se počítá pro každé volání; caller může použít širší historii než aktuální DIA.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-ae4ac8913fc9b96b"></a>
### `@event:insulinDao.iobRecentRows`

**ID:** `SYMBOL-ae4ac8913fc9b96b` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:794`.

```dart
(t)
```

Vybere nesmazaný ledger od aktuální dolní meze IOB.

**Zdrojová identita:** `InsulinDoseDao.getRecentForIob.@where:1` · **Stálá role:** `insulinDao.iobRecentRows`.

**Vstupy:** $InsulinDosesTableTable t; zachycené since.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** isDeleted=false AND timestamp>=since; budoucí časy, prime i všechny typy/statusy jsou možné.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getRecentForIob; funkční role insulinDao.iobRecentRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getRecentForIob; oknoIob; iobRecentRows/iobRecentNewest; IobCalculator.calculateIobPresne:282–292.

**Čas a souběh:** Mez se počítá pro každé volání; caller může použít širší historii než aktuální DIA.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-8ac4b44b325a5505"></a>
### `@event:insulinDao.iobRecentNewest`

**ID:** `SYMBOL-8ac4b44b325a5505` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:798`.

```dart
(t)
```

Uspořádá načtený ledger od nejnovějšího časového záznamu.

**Zdrojová identita:** `InsulinDoseDao.getRecentForIob.@callback:1` · **Stálá role:** `insulinDao.iobRecentNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp); výstup není pořadí klinické důležitosti.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getRecentForIob; funkční role insulinDao.iobRecentNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getRecentForIob; oknoIob; iobRecentRows/iobRecentNewest; IobCalculator.calculateIobPresne:282–292.

**Čas a souběh:** Mez se počítá pro každé volání; caller může použít širší historii než aktuální DIA.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-4daccb42ef230e3a"></a>
### `InsulinDoseDao.getUnsyncedRecentForIob`

**ID:** `SYMBOL-4daccb42ef230e3a` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:810`.

```dart
Future<List<InsulinDoseRow>> getUnsyncedRecentForIob({int? hoursBack})
```

Načte část místního dávkového ledgeru, která nemá stav synced.

**Vstupy:** int? hoursBack; nowUTC-oknoIob; syncStatus !=synced.

**Výsledek:** Future<List\<InsulinDoseRow>>, DESC timestamp.

**Postup a invarianty:** WHERE !deleted, status!=synced, timestamp>=since. Zahrnuje pending, pending_update i rejected a jakýkoli jiný nesynced text.

**Vedlejší účinky:** DB čtení.

**Chyby a limity:** Bez upper-now, prime/type filtru nebo validace statusové množiny; neoznačuje sadu automaticky za klinicky aktivní. Chyby propagují.

**Volající:** BolusCalculatorCubit před best-effort syncem a pro client_unsynced_iob:472, 516, 819, 837.

**Závislosti:** oknoIob; iobUnsyncedRows/iobUnsyncedNewest; následný IobCalculator.

**Čas a souběh:** Po syncu caller sadu znovu načítá; více DAO dotazů není jediná read transakce.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-f50fbdd78b562fb7"></a>
### `@event:insulinDao.iobUnsyncedRows`

**ID:** `SYMBOL-f50fbdd78b562fb7` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:815`.

```dart
(t)
```

Vymezí místní nesynced část ledgeru ve stejném IOB okně.

**Zdrojová identita:** `InsulinDoseDao.getUnsyncedRecentForIob.@where:1` · **Stálá role:** `insulinDao.iobUnsyncedRows`.

**Vstupy:** $InsulinDosesTableTable t; since.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** !deleted AND NOT(syncStatus=synced) AND timestamp>=since. Zahrnuje i rejected.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getUnsyncedRecentForIob; funkční role insulinDao.iobUnsyncedRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getUnsyncedRecentForIob; oknoIob; iobUnsyncedRows/iobUnsyncedNewest; následný IobCalculator.

**Čas a souběh:** Po syncu caller sadu znovu načítá; více DAO dotazů není jediná read transakce.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-6cd368bb6e278e6a"></a>
### `@event:insulinDao.iobUnsyncedNewest`

**ID:** `SYMBOL-6cd368bb6e278e6a` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:820`.

```dart
(t)
```

Seřadí lokálně nepotvrzenou část ledgeru od nejnovější.

**Zdrojová identita:** `InsulinDoseDao.getUnsyncedRecentForIob.@callback:1` · **Stálá role:** `insulinDao.iobUnsyncedNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp); nepočítá client_unsynced_iob.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getUnsyncedRecentForIob; funkční role insulinDao.iobUnsyncedNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getUnsyncedRecentForIob; oknoIob; iobUnsyncedRows/iobUnsyncedNewest; následný IobCalculator.

**Čas a souběh:** Po syncu caller sadu znovu načítá; více DAO dotazů není jediná read transakce.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-1a4266e4662ec4d4"></a>
### `InsulinDoseDao.watchRecentForIob`

**ID:** `SYMBOL-1a4266e4662ec4d4` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:829`.

```dart
Stream<List<InsulinDoseRow>> watchRecentForIob({int? hoursBack})
```

Poskytne reaktivní sadu místních dávek od zachycené dolní meze IOB.

**Vstupy:** int? hoursBack; DateTime.now().toUtc; oknoIob.

**Výsledek:** Stream<List\<InsulinDoseRow>>, DESC timestamp.

**Postup a invarianty:** Zachytí since při volání; query !deleted, timestamp>=since, watch. Neposouvá mez vlastním časovačem ani po změně parametru.

**Vedlejší účinky:** DB odběr.

**Chyby a limity:** Nefiltruje prime/type/status ani budoucí čas; stream sám neodčítá ubývání IOB. Chyby propagují.

**Volající:** DashboardBloc._prihlasOdberIob:1184 obnovuje po změně parametrů; 5 min timer zvlášť používá getRecentForIob.

**Závislosti:** oknoIob; iobWatchRows/iobWatchNewest; životní cyklus DashboardBloc.

**Čas a souběh:** Změna parametrů vyvolá nový odběr přes IobCalculator.zmenaParametru; pouhý běh času zde novou hodnotu nezaručí.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-8a5135b6dc9cde0f"></a>
### `@event:insulinDao.iobWatchRows`

**ID:** `SYMBOL-8a5135b6dc9cde0f` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:834`.

```dart
(t)
```

Použije zachycenou dolní mez na reaktivní ledger.

**Zdrojová identita:** `InsulinDoseDao.watchRecentForIob.@where:1` · **Stálá role:** `insulinDao.iobWatchRows`.

**Vstupy:** $InsulinDosesTableTable t; since vypočtené při volání watchRecentForIob.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** !deleted AND timestamp>=since; nemá now horní mez ani samo posuvné okno.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.watchRecentForIob; funkční role insulinDao.iobWatchRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchRecentForIob; oknoIob; iobWatchRows/iobWatchNewest; životní cyklus DashboardBloc.

**Čas a souběh:** Změna parametrů vyvolá nový odběr přes IobCalculator.zmenaParametru; pouhý běh času zde novou hodnotu nezaručí.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-19b9153747f15019"></a>
### `@event:insulinDao.iobWatchNewest`

**ID:** `SYMBOL-19b9153747f15019` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:838`.

```dart
(t)
```

Určí sestupné pořadí reaktivního ledgeru.

**Zdrojová identita:** `InsulinDoseDao.watchRecentForIob.@callback:1` · **Stálá role:** `insulinDao.iobWatchNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp); samotný odběr bez změny tabulky nerozpohybuje časový rozpad IOB.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.watchRecentForIob; funkční role insulinDao.iobWatchNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.watchRecentForIob; oknoIob; iobWatchRows/iobWatchNewest; životní cyklus DashboardBloc.

**Čas a souběh:** Změna parametrů vyvolá nový odběr přes IobCalculator.zmenaParametru; pouhý běh času zde novou hodnotu nezaručí.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-53501b5cad40614e"></a>
### `InsulinDoseDao.getLastRapidPenSerial`

**ID:** `SYMBOL-53501b5cad40614e` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:865`.

```dart
Future<String?> getLastRapidPenSerial()
```

Vybere serial poslední nesmazané dávky přesného typu rapid s nenull serialem.

**Vstupy:** Aktuální insulin_doses; časové pořadí timestamp DESC.

**Výsledek:** Future<String?> trimovaný serial nebo null.

**Postup a invarianty:** WHERE !deleted, type rapid, penSerial IS NOT NULL; limit 1; trim, je-li prázdné vrátínull.

**Vedlejší účinky:** DB čtení jednoho řádku.

**Chyby a limity:** Prime/rejected jsou přípustné; při nejnovějším prázdném serialu už nehledá starší neprázdný. Chyba DB propaguje.

**Volající:** BolusCalculatorCubit._krokVychozihoPera:438 pro výchozí pero kroku Na pero.

**Závislosti:** lastRapidPenRows/lastRapidPenNewest; String.trim.

**Čas a souběh:** Neověřuje přítomnost pera v konfiguraci nebo aktuální náplň; následující caller má vlastní fallback.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-f6d94eabb173a5e2"></a>
### `@event:insulinDao.lastRapidPenRows`

**ID:** `SYMBOL-f6d94eabb173a5e2` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:868`.

```dart
(t)
```

Vybere dávky způsobilé pro hledání výchozího pera.

**Zdrojová identita:** `InsulinDoseDao.getLastRapidPenSerial.@where:1` · **Stálá role:** `insulinDao.lastRapidPenRows`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** !deleted AND insulinType=rapid AND penSerial IS NOT NULL; prázdný text a prostřik projdou.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.getLastRapidPenSerial; funkční role insulinDao.lastRapidPenRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getLastRapidPenSerial; lastRapidPenRows/lastRapidPenNewest; String.trim.

**Čas a souběh:** Neověřuje přítomnost pera v konfiguraci nebo aktuální náplň; následující caller má vlastní fallback.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-08c8d3726bc04963"></a>
### `@event:insulinDao.lastRapidPenNewest`

**ID:** `SYMBOL-08c8d3726bc04963` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:873`.

```dart
(t)
```

Vybere podle časového pořadí poslední dávku s nenull serialem.

**Zdrojová identita:** `InsulinDoseDao.getLastRapidPenSerial.@callback:1` · **Stálá role:** `insulinDao.lastRapidPenNewest`.

**Vstupy:** $InsulinDosesTableTable t.

**Výsledek:** OrderingTerm DESC timestamp.

**Postup a invarianty:** OrderingTerm.desc(t.timestamp); platnost/neprázdnost serialu se posuzuje až po limit 1.

**Vedlejší účinky:** Konstrukce řadicího výrazu; žádný zápis.

**Chyby a limity:** Bez validačního fallbacku; stejné hodnoty řazeného pole nemají tímto výrazem další pořadí.

**Volající:** Callback definovaný v InsulinDoseDao.getLastRapidPenSerial; funkční role insulinDao.lastRapidPenNewest.

**Závislosti:** Rodičovská metoda InsulinDoseDao.getLastRapidPenSerial; lastRapidPenRows/lastRapidPenNewest; String.trim.

**Čas a souběh:** Neověřuje přítomnost pera v konfiguraci nebo aktuální náplň; následující caller má vlastní fallback.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-cba6a54ac0e96292"></a>
### `InsulinDoseDao.countByPenSerial`

**ID:** `SYMBOL-cba6a54ac0e96292` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:881`.

```dart
Future<int> countByPenSerial(String penSerial)
```

Spočte všechny místní řádky přesného serialu pro debug cleanup.

**Vstupy:** String penSerial.

**Výsledek:** Future\<int> délka načtených řádků.

**Postup a invarianty:** WHERE penSerial, bez filtrů isDeleted, prime, status, čas; načte celé řádky.

**Vedlejší účinky:** DB čtení a alokace.

**Chyby a limity:** Není počet fyzických injekcí ani jen viditelných dávek; chyba propaguje.

**Volající:** DebugPage._deletePenDoses:909 po kDebugMode guardu.

**Závislosti:** countPenSerialRows; debug caller.

**Čas a souběh:** Počet a pozdější smazání nejsou jediná transakce; mezitím se sada může změnit.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-4fcd53715a551700"></a>
### `@event:insulinDao.countPenSerialRows`

**ID:** `SYMBOL-4fcd53715a551700` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:883`.

```dart
(t)
```

Vybere všechny řádky pera k debug počtu.

**Zdrojová identita:** `InsulinDoseDao.countByPenSerial.@where:1` · **Stálá role:** `insulinDao.countPenSerialRows`.

**Vstupy:** $InsulinDosesTableTable t; penSerial.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.penSerial.equals(penSerial); zahrnuje tombstony, prostřiky a všechny statusy.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.countByPenSerial; funkční role insulinDao.countPenSerialRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.countByPenSerial; countPenSerialRows; debug caller.

**Čas a souběh:** Počet a pozdější smazání nejsou jediná transakce; mezitím se sada může změnit.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-87c95f0daa14969a"></a>
### `InsulinDoseDao.deleteByPenSerial`

**ID:** `SYMBOL-87c95f0daa14969a` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:889`.

```dart
Future<int> deleteByPenSerial(String penSerial)
```

Fyzicky odstraní všechny místní řádky pera pro debug cleanup.

**Vstupy:** String penSerial.

**Výsledek:** Future\<int> počet smazaných řádků.

**Postup a invarianty:** DELETE insulin_doses WHERE penSerial; žádné tombstony nebo sync položky.

**Vedlejší účinky:** Trvalé místní DELETE včetně klíčů.

**Chyby a limity:** Sama metoda nemá kDebugMode; dostupnost chrání caller. Neodešle serverové smazání ani nečistí záměry fronty; DB chyba propaguje.

**Volající:** DebugPage._deletePenDoses:939 po kDebugMode a potvrzení dialogu.

**Závislosti:** deletePenSerialRows; Drift go.

**Čas a souběh:** Není náhradou produkčního markDeletedLocally; následný pull může serverové řádky opět vložit.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-474dccaa4d85f22c"></a>
### `@event:insulinDao.deletePenSerialRows`

**ID:** `SYMBOL-474dccaa4d85f22c` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:891`.

```dart
(t)
```

Vybere fyzicky mazané řádky debug cleanupu.

**Zdrojová identita:** `InsulinDoseDao.deleteByPenSerial.@where:1` · **Stálá role:** `insulinDao.deletePenSerialRows`.

**Vstupy:** $InsulinDosesTableTable t; penSerial.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.penSerial.equals(penSerial); bez ochrany tombstonu nebo serverové identity.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.deleteByPenSerial; funkční role insulinDao.deletePenSerialRows.

**Závislosti:** Rodičovská metoda InsulinDoseDao.deleteByPenSerial; deletePenSerialRows; Drift go.

**Čas a souběh:** Není náhradou produkčního markDeletedLocally; následný pull může serverové řádky opět vložit.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-6ec57e16557e4b2a"></a>
### `InsulinDoseDao.markDeletedByServerId`

**ID:** `SYMBOL-6ec57e16557e4b2a` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:900`.

```dart
Future<int> markDeletedByServerId(int serverId)
```

Promítne serverový tombstone do všech místních řádků se shodným serverId.

**Vstupy:** int serverId.

**Výsledek:** Future\<int> počet aktualizovaných řádků, 0 při absenci.

**Postup a invarianty:** WHERE serverId; isDeleted=true, synced, now bez obsahového guardu. Lokální klíče zůstanou.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** ServerId není UNIQUE, takže může aktualizovat více řádků. Neověřuje původ tombstonu ani účet; chyba propaguje.

**Volající:** SyncService._applyInsulinChangeV2:5238; při 0 zkusí fallback idempotencyKey.

**Závislosti:** serverTombstoneIdGuard; change feed caller.

**Čas a souběh:** Serverové smazání přebije i čekající lokální změnu; opakování zachová smazaný synced stav a aktualizuje now.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-97e3825826cea7f3"></a>
### `@event:insulinDao.serverTombstoneIdGuard`

**ID:** `SYMBOL-97e3825826cea7f3` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:902`.

```dart
(t)
```

Vybere všechny místní kopie identity pro serverový tombstone.

**Zdrojová identita:** `InsulinDoseDao.markDeletedByServerId.@where:1` · **Stálá role:** `insulinDao.serverTombstoneIdGuard`.

**Vstupy:** $InsulinDosesTableTable t; serverId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.serverId.equals(serverId); absence znamená 0 a případný callerův fallback podle key.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markDeletedByServerId; funkční role insulinDao.serverTombstoneIdGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markDeletedByServerId; serverTombstoneIdGuard; change feed caller.

**Čas a souběh:** Serverové smazání přebije i čekající lokální změnu; opakování zachová smazaný synced stav a aktualizuje now.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-defdf8f68c5a9edc"></a>
### `InsulinDoseDao.markDeletedByIdempotencyKey`

**ID:** `SYMBOL-defdf8f68c5a9edc` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:925`.

```dart
Future<int> markDeletedByIdempotencyKey({
    required String idempotencyKey,
    required int serverId,
  })
```

Dohledá tombstone podle deduplikačního klíče a zároveň naváže serverId.

**Vstupy:** required String idempotencyKey, int serverId.

**Výsledek:** Future\<int> počet aktualizovaných řádků.

**Postup a invarianty:** Jeden UPDATE podle key nastaví serverId, isDeleted=true, synced, now; bez guardu předchozího id/stavu.

**Vedlejší účinky:** DB UPDATE.

**Chyby a limity:** Sama nevaliduje shodu identity ze serveru; chyba propaguje. Při absenci legitimní 0.

**Volající:** SyncService._applyInsulinChangeV2:5262 pouze pokud primární serverId aktualizace změnila 0 a key není prázdný.

**Závislosti:** serverTombstoneKeyGuard; UNIQUE idempotencyKey.

**Čas a souběh:** Další replay může najít tentýž tombstone již podle serverId; fyzické klíče nemaže.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-e4c63b2fda1cd855"></a>
### `@event:insulinDao.serverTombstoneKeyGuard`

**ID:** `SYMBOL-e4c63b2fda1cd855` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:930`.

```dart
(t)
```

Dohledá místní dávku tombstonu podle jejího deduplikačního klíče.

**Zdrojová identita:** `InsulinDoseDao.markDeletedByIdempotencyKey.@where:1` · **Stálá role:** `insulinDao.serverTombstoneKeyGuard`.

**Vstupy:** $InsulinDosesTableTable t; idempotencyKey.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.idempotencyKey.equals(idempotencyKey); neomezuje dosavadní serverId, status ani smazání.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.markDeletedByIdempotencyKey; funkční role insulinDao.serverTombstoneKeyGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.markDeletedByIdempotencyKey; serverTombstoneKeyGuard; UNIQUE idempotencyKey.

**Čas a souběh:** Další replay může najít tentýž tombstone již podle serverId; fyzické klíče nemaže.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-66fcfb50b655a8a8"></a>
### `InsulinDoseDao.refreshClinicalFieldsFromServer`

**ID:** `SYMBOL-66fcfb50b655a8a8` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:947`.

```dart
Future<int> refreshClinicalFieldsFromServer({
    required int localId,
    required double amount,
    required DateTime timestamp,
    String? note,
    required bool isPrime,
  })
```

Obnoví serverové množství, čas, poznámku, prostřik a viditelnost stále synced řádku.

**Vstupy:** required localId, amount v U, timestamp, isPrime; String? note default null.

**Výsledek:** Future\<int> počet shodných synced řádků.

**Postup a invarianty:** WHERE localId AND status=synced; zapíše amount, timestamp, note včetněNULL, isPrime, isDeleted=false, now. Status ponechá.

**Vedlejší účinky:** DB UPDATE a případné lokální znovuzviditelnění tombstonu.

**Chyby a limity:** Nevytváří frontu opravy, nevaliduje množství či čas; DB chyba propaguje.

**Volající:** SyncService._applyInsulinChangeV2:5308 po rich upsertu, lookupu synced a porovnání změn.

**Závislosti:** serverClinicalSyncedGuard; InsulinDosesTableCompanion.

**Čas a souběh:** SQL synced guard brání přepsání mezitím pending_update. Samotná serverová undelete je aktivní chování metody.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).


<a id="symbol-f835063480a748ef"></a>
### `@event:insulinDao.serverClinicalSyncedGuard`

**ID:** `SYMBOL-f835063480a748ef` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/insulin_dose_dao.dart:958`.

```dart
(t)
```

Povolí serverové obnovení klinických polí jen stále synced řádku.

**Zdrojová identita:** `InsulinDoseDao.refreshClinicalFieldsFromServer.@where:1` · **Stálá role:** `insulinDao.serverClinicalSyncedGuard`.

**Vstupy:** $InsulinDosesTableTable t; localId.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localId shodné AND syncStatus=synced; následný write může nastavit isDeleted=false.

**Vedlejší účinky:** Konstrukce SQL WHERE výrazu; tento callback sám neprovádí SQL.

**Chyby a limity:** Nevrací chybu typu bool ani fallback; SQL chyby z použití výrazu vlastní rodičovská operace.

**Volající:** Callback definovaný v InsulinDoseDao.refreshClinicalFieldsFromServer; funkční role insulinDao.serverClinicalSyncedGuard.

**Závislosti:** Rodičovská metoda InsulinDoseDao.refreshClinicalFieldsFromServer; serverClinicalSyncedGuard; InsulinDosesTableCompanion.

**Čas a souběh:** SQL synced guard brání přepsání mezitím pending_update. Samotná serverová undelete je aktivní chování metody.

**Kontrola:** individuální význam nad přesným současným tělem; syntaktický parser bez diagnostik. SQL a běhové chování se v tomto bloku nespouštělo.

**Kontext:** [místní dávky, synchronizace a ruční vazby](../../technika/inzulinove-davky-dao.md).
