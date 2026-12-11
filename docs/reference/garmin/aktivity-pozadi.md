# Reference Garminu: aktivity a běh na pozadí

[Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md)

Všech 45 deklarací dvou primárních souborů: modul aktivit, třída služby a 43 metod. Každá má vlastní význam, vstupy, účinky, výsledky a chybové meze. Zdrojový přezkum a vyvážený lexer nejsou Monkey C compiler AST, typecheck nebo vykonaný nativní běh. Žádné skutečné aktivity, tokeny, úložiště, síť nebo zařízení se zde nepoužily.

## Soubor `GlucoBiteActivities.mc`

<a id="symbol-e4e02c75ad1be233"></a>
### `GlucoBiteActivities`

**ID:** `SYMBOL-e4e02c75ad1be233` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:57`

```text
module GlucoBiteActivities
```

Udržuje oddělenou frontu dokončených aktivit a krátké záznamy událostí pro doplnění podtypu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Background modul vlastní qa_v2, serverový cur_activity, posledních až pět completion událostí a diagnostické stopy skenu. Historii získává z UserProfile, přijaté položky řadí vzestupně podle startu a uchovává nejvýše 20. Filtr 29 dní není záruka skutečně dostupné historie nebo úspěšného přenosu. Událost a hotový historický záznam jsou odlišné podklady; žádný token nebo vlastní HTTP zde není.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-de8b0a44c4908eb2"></a>
### `GlucoBiteActivities.noteCompleted`

**ID:** `SYMBOL-de8b0a44c4908eb2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:387`

```text
function noteCompleted(activity) as Void
```

Pokusí se uchovat sport a podtyp oznámené dokončené aktivity.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává SDK payload, požaduje Dictionary s Number :sport; :subSport Number nebo null. Přidá [sport,subSport,Time.now] do act_ev a odřízne nejstarší vložené události nad 5, uloží a zvýší event_count. Celý catch je tichý; událost neobsahuje zde ověřené start/duration/distance a nespouští sken nebo síť. Timestamp je čas převzetí události, ne nezávisle změřený přesný konec aktivity.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-bb7209bdb9b9b9cc"></a>
### `GlucoBiteActivities.shouldScan`

**ID:** `SYMBOL-bb7209bdb9b9b9cc` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:445`

```text
function shouldScan(now as Lang.Number) as Lang.Boolean
```

Rozhodne, zda je vhodné znovu projít dostupnou historii aktivit.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Now epochové sekundy. True při chybějícím scan_at, zpětném času, odstupu>=1800 s, scan_more==1, missing-start streak v 1..2 nebo nejnovější completion stopě přísně novější než scan_at. Ostatní false. Read výjimka vnější větve dává true, číselné gettery jiné typy sloučí na null. Není to pevný třicetiminutový scheduler; pouze predikát volaný z probuzení služby. Stejná sekunda completion a scan_at tuto poslední bránu neotevře.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-0d5f8042c8499914"></a>
### `GlucoBiteActivities._newestEventTs`

**ID:** `SYMBOL-0d5f8042c8499914` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:484`

```text
function _newestEventTs() as Lang.Number or Null
```

Vybere nejvyšší číselný timestamp z dostupných completion stop.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Načte pole událostí, ignoruje neArray/kratší než 3/neNumber čas. Maximum začíná−1; bez nezáporného výsledku null. Zde neprořezává TTL nebo budoucí čas a nepřidává vlastní storage catch. Používá shouldScan, nikoli kryptografické párování nebo zdravotní aktuálnost.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-2c07d2e007e787fa"></a>
### `GlucoBiteActivities._num`

**ID:** `SYMBOL-2c07d2e007e787fa` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:499`

```text
function _num(key as Lang.String) as Lang.Number or Null
```

Přečte pouze Number diagnostického klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue v catch; jiné typy včetně Float a storage chyba→null. Nevaliduje rozsah/stáří/znaménko a nic neopravuje. Chybějící scan_at tím může povolit nový sken.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-0b16fae7ee231073"></a>
### `GlucoBiteActivities.collect`

**ID:** `SYMBOL-0b16fae7ee231073` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:507`

```text
function collect(now as Lang.Number) as Lang.Number
```

Projde omezenou historii a pokusí se ponechat nejstarší dosud nepotvrzené aktivity.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejdřív shouldScan, jinak 0. Zapíše scan_at best effort a STAGE_ACT bez zdejšího catch ještě před hlavním try. From je serverový kurzor nebo now−29dní, nejméně tato 29denní podlaha; budoucí cursor zde nemá repair. Null iterátor zapíše scan_count−1 a vrátí 0. Jinak prune událostí, load fronty, až 250 položek skenu přes _toEntry. Stejný start ve frontě nepřidá. Plná fronta novější/equal odloží; starší vloží vzestupně a ponechá prvních 20, případné vyřazení započítá jako deferred. Save jen při změně, potom seen_count o added; added počítá vložení, ne čistý růst fronty, některé vložené mohou pozdější starší položky opět vytlačit. Nakonec uloží zbylé události, scan_more podle deferred, pět posledních statistik a streak chybějícího času do 3. Catch může přeskočit pozdější zápisy, přesto vrátit již zvýšené added. Samotný návrat není doručenka storage nebo serveru.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-1e239dbc68551f2e"></a>
### `GlucoBiteActivities._toEntry`

**ID:** `SYMBOL-1e239dbc68551f2e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:699`

```text
function _toEntry(item, from as Lang.Number, now as Lang.Number,
                      events as Lang.Array, stats as Lang.Array) as Lang.Array or Null
```

Převede jeden historický záznam na ověřenou základní aktivitu s volitelnými doplňky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává item/from/now/events a mutovatelnou stats mapovanou jako pole pěti čísel. Start přes _readSeconds, missing→skip_start/skip_total a stats3. Start<=from→old stats4; start>now+300→null. Teprve pak new stats0. Délka musí být čitelná a v 60..86400 s včetně, jinak příslušné skip/duration/short stopy a případně poslední špatná délka. Sport Number nebo Float.toNumber, jinak 0 a fallback stopa; mimo 0..255 také 0. End=start+duration, není další samostatný test end<=now. Match spotřebuje první podobnou completion událost a distance může být null. Good stats1 zvýší před návratem [start,end,duration,sport,subSport,meters], ještě před queue deduplikací nebo odložením. Nejde o posouzení zdravotního významu tréninku.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-6b99a35b94be7769"></a>
### `GlucoBiteActivities._readSeconds`

**ID:** `SYMBOL-6b99a35b94be7769` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:835`

```text
function _readSeconds(value) as Lang.Number or Null
```

Převede číselný nebo časový SDK podklad na celé sekundy.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null→null, Number přímo, Float/Double toNumber. Jinak zkusí value.value() v catch a stejné tři číselné typy uvnitř. Neparsuje String a nevyžaduje přesnou třídu Moment/Duration; rozsah a význam musí ověřit caller. Nenahrazuje chybějící start nulou.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-2d86403410a21700"></a>
### `GlucoBiteActivities._distance`

**ID:** `SYMBOL-2d86403410a21700` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:876`

```text
function _distance(item, duration as Lang.Number) as Lang.Number or Null
```

Ponechá kladnou dostupnou vzdálenost, pokud neprojde odfiltrováním nepravděpodobného podkladu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** UserActivity.distance má podle SDK metry; zde se nedělí 100 jako denní ActivityMonitor distance. Převede toNumber, null/nekladné→null. Při duration>0 porovnává výraz meters/duration>30, a při true zvýší dist_drop a vrátí null. Operandy jsou Number, nikoli explicitní Float; popis není nezávislé změření přesné reálné 30m/s hranice. Při jiné výjimce null. Nezamítá celou aktivitu a nepřidává pacientský nebo dopravní závěr.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-1291c2bcfe7da7ea"></a>
### `GlucoBiteActivities._matchSubSport`

**ID:** `SYMBOL-1291c2bcfe7da7ea` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:898`

```text
function _matchSubSport(events as Lang.Array, sport as Lang.Number,
                            end as Lang.Number) as Lang.Number or Null
```

Zkusí přiřadit podtyp z první časově blízké události stejného sportu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Projde events v jejich pořadí, ev[0] musí odpovídat sport a abs(ev[2]−end)<=300 s, přesná tolerance projde. Vrátí ev[1] a událost z pole odstraní. Nehledá nejbližší ze všech kandidátů a nevaliduje znovu strukturu/podtyp. Volá se před pozdější queue duplicitou/odložením, proto spotřeba není atomicky vázaná na konečné uložení nové aktivity.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-772e937a3669a11f"></a>
### `GlucoBiteActivities.snapshot`

**ID:** `SYMBOL-772e937a3669a11f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:933`

```text
function snapshot(budget as Lang.Number) as Lang.Dictionary or Null
```

Připraví neodebírající prefix aktivity pro dávkový přenos.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Načte qa_v2; prázdná/chyba→null. Cap=min(budget,20), take=min(size,cap), ze začátku seřazené fronty vytvoří start_ts/end_ts/duration_s/sport/src history a nenull sub_sport/distance_m. Vrací activities a count. Helper sám neošetřuje záporný nebo nulový budget; běžný caller actBudget dává alespoň 1. Neodstraní frontu a neověřuje serverový výsledek.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-da6ae2684b979a68"></a>
### `GlucoBiteActivities.noteDeferredByFloor`

**ID:** `SYMBOL-da6ae2684b979a68` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:973`

```text
function noteDeferredByFloor() as Void
```

Pokusí se zvýšit diagnostiku odložení kvůli minimu přenosové dávky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** V catch načte act_q_defer a zvýší Number nebo začne 1. Background ji volá při floorHit, před vytvořením activity snapshotu, nikoli jako důkaz přesného počtu nyní čekajících aktivit. Nic ze skutečné fronty nemaže a neprovádí síť.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-c11611dc125d4b0d"></a>
### `GlucoBiteActivities.clearSent`

**ID:** `SYMBOL-c11611dc125d4b0d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:981`

```text
function clearSent(count as Lang.Number) as Void
```

Pokusí se odebrat potvrzovanou délku prefixu activity fronty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Count<=0 ignoruje; načte q, při count>=size smaže klíč, jinak _saveQueue zbytku. Catch nemá úspěšný návrat. Background volá s pending_act_count v HTTP 200/201 větvi, nikoli jen s activities_accepted. Neověřuje identitu řádků nebo transakci se serverovým kurzorem.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-d83dbaef0106c577"></a>
### `GlucoBiteActivities.applyServerCursor`

**ID:** `SYMBOL-d83dbaef0106c577` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:998`

```text
function applyServerCursor(cursor as Lang.Dictionary or Null) as Void
```

Monotonně převezme Number kurzor activity ze serverové mapy.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Požaduje Dictionary a klíč activity s Number, chybějící/jiné typy ignoruje. Aktuální _cursor ponechá při ts<=current, vyšší uloží v catch. Nemá vlastní budoucí limit nebo rollback a neodstraňuje frontu; ta má samostatné clearSent.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-2ca42017589b0488"></a>
### `GlucoBiteActivities._cursor`

**ID:** `SYMBOL-2ca42017589b0488` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1018`

```text
function _cursor() as Lang.Number or Null
```

Přečte serverový activity cursor nebo null.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Storage cur_activity v catch, přijme jen Number. Nevaliduje rozsah, čas v budoucnosti nebo souvislost všech uložených aktivit. Local prefix jako u metrik zde neexistuje.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-4c18f8fc824e382a"></a>
### `GlucoBiteActivities._loadQueue`

**ID:** `SYMBOL-4c18f8fc824e382a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1026`

```text
function _loadQueue() as Lang.Array
```

Přečte pole activity fronty nebo prázdno pro jiný typ.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue qa_v2 bez vlastního catch, Array vrací bez validace řádků/řazení, jiný typ→[]. Výjimku zachytávají až vybraní callers. Neznamená potvrzenou skutečnou prázdnotu při poškozeném typu.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-e7b85901e18873ec"></a>
### `GlucoBiteActivities._saveQueue`

**ID:** `SYMBOL-e7b85901e18873ec` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1032`

```text
function _saveQueue(q as Lang.Array) as Void
```

Předá celé pole aktivity fronty k zápisu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** SetValue qa_v2=q bez catch nebo readbacku. Nezapisuje kurzor nebo diagnostiku v jedné transakci. Collect/snapshot callers mají rozdílnou práci s výjimkami; návrat není samostatná serverová potvrzenka.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-749177a2799e7a35"></a>
### `GlucoBiteActivities._insertAsc`

**ID:** `SYMBOL-749177a2799e7a35` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1067`

```text
function _insertAsc(q as Lang.Array, entry as Lang.Array) as Lang.Array
```

Vytvoří nové pole se zařazením aktivity podle začátku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Entry[0] bere jako Number. Před první řádek se startem přísně větším vloží novou položku, ostatní zachová v pořadí; pokud žádný nenajde, přidá na konec. Rovnost zde nevylučuje, caller dříve používá _alreadyQueued. Neprovádí kapacitní ořez ani storage, chybný starý řádek má přes _startOf sentinel.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-cd59abcc9cedacba"></a>
### `GlucoBiteActivities._startOf`

**ID:** `SYMBOL-cd59abcc9cedacba` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1086`

```text
function _startOf(row) as Lang.Number
```

Získá číselný start řádku nebo maximální sentinel.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Array alespoň 1 s Number prvním prvkem→ten; jiné→0x7FFFFFFF. Tím chybný řádek při vložení nevystupuje jako čas 0. Zde nevynucuje úplnou strukturu šesti polí a validní stejný sentinel není samostatně rozlišený.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-462eeff328953305"></a>
### `GlucoBiteActivities._alreadyQueued`

**ID:** `SYMBOL-462eeff328953305` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1107`

```text
function _alreadyQueued(q as Lang.Array, start as Lang.Number) as Lang.Boolean
```

Zjistí duplicitu podle jediného start timestampu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Projde q a srovná _startOf(row)==start. Nezahrnuje sport, duration nebo distance a existující položku nedoplňuje novým podtypem. Účet/instalace jsou oddělené jinými vrstvami; tohle není serverový idempotentní klíč.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-09865ff71b07ed32"></a>
### `GlucoBiteActivities._loadEvents`

**ID:** `SYMBOL-09865ff71b07ed32` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1114`

```text
function _loadEvents() as Lang.Array
```

Přečte uložené pole completion událostí nebo prázdno pro jiný typ.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue act_ev bez vlastního catch, Array vrací, jiný typ→[]. Neaplikuje TTL, limit 5 ani validaci jednotlivých prvků; tyto kroky patří jiným metodám. Storage chyba může opustit helper.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-e4b13635dd3a21ba"></a>
### `GlucoBiteActivities._pruneEvents`

**ID:** `SYMBOL-e4b13635dd3a21ba` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1121`

```text
function _pruneEvents(now as Lang.Number) as Lang.Array
```

Vybere správně tvarované časové stopy mladší šesti hodin.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Načte události a ponechá pouze Array velikosti přesně 3 s Number časem a now−ts<21600 s. Přesná 6h hranice už odpadne, budoucí timestamp se záporným rozdílem zůstane. Sport/podtyp zde znovu neověřuje a výsledek sám neukládá. Není shoda konkrétní aktivity, tu dělá _matchSubSport.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-192f0e333a73df1f"></a>
### `GlucoBiteActivities._bump`

**ID:** `SYMBOL-192f0e333a73df1f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1135`

```text
function _bump(key as Lang.String, by as Lang.Number) as Void
```

Pokusí se zvýšit diagnostické počítadlo aktivit.

**Vstupy, výsledek, účinky, chyby a návaznosti:** V jednom catch get/set; Number přičte by, jiný typ začne na by. Nemá readback a není ve společné transakci s uložením fronty nebo událostí. Nejde o nezávisle změřený počet skutečně přijatých aktivit.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-d63a7101878134d7"></a>
### `GlucoBiteActivities._note`

**ID:** `SYMBOL-d63a7101878134d7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1145`

```text
function _note(key as Lang.String, value as Lang.Number) as Void
```

Pokusí se zapsat číselnou diagnostickou hodnotu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** SetValue(key,value) v catch, bez srovnání předchozí hodnoty nebo potvrzení. Používá i scan_at a poslední špatnou délku; stejná signatura neznamená stejnou časovou jednotku všech klíčů.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-09568d6836b8a5a7"></a>
### `GlucoBiteActivities._noteIf`

**ID:** `SYMBOL-09568d6836b8a5a7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1159`

```text
function _noteIf(key as Lang.String, value as Lang.Number) as Void
```

Vynechá zápis stejné Number diagnostické hodnoty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue v catch; pokud stará je Number a rovná value, vrátí. Jinak setValue. Nenumber i při podobné hodnotě přepíše, chybu nepřenese. Neurčuje časový TTL ani neověřuje aktuálnost samotného měření.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-7fa615bc42a7ed9f"></a>
### `GlucoBiteActivities._saveEvents`

**ID:** `SYMBOL-7fa615bc42a7ed9f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteActivities.mc:1172`

```text
function _saveEvents(events as Lang.Array) as Void
```

Pokusí se uložit zbývající události bez zbytečného prázdného zápisu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Neprázdné pole zapíše rovnou. Pro prázdné nejprve čte old; neArray nebo již prázdné nezapisuje, jinak uloží prázdné pole. Nepoužívá deleteValue a má catch bez readbacku. Selhání může ponechat starou událost pro další pokus o shodu.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

## Soubor `GlucoBiteBackground.mc`

<a id="symbol-afad04f1965eb4f5"></a>
### `GlucoBiteBackground`

**ID:** `SYMBOL-afad04f1965eb4f5` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:125`

```text
class GlucoBiteBackground extends System.ServiceDelegate
```

Orchestrace sběru, párovacích bran, dávky a stažení current v systémové background službě.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ServiceDelegate s background anotací drží příznaky jednoho cyklu exited/currentTried/exitStatus/generation/recheck/staged. Vlastníci dat jsou jiné moduly. Temporal event čte a může přenášet, activity completion pouze poznamená událost. Platforma může ukončit návazné asynchronní zpracování; registrace ani objekt nejsou garantovaná doručenka. Adresu serveru třída nedrží: od widgetu 1.31.0 (Q6) skládá požadavky z `GlucoBitePairing.URL_API`, kterou do vygenerovaného `GlucoBiteServer.mc` zapisuje `build-widget.ps1` z `glucobite.config.json`; výklad uvádí jen API cesty.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-ee80d982bb1a80b9"></a>
### `GlucoBiteBackground.initialize`

**ID:** `SYMBOL-ee80d982bb1a80b9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:249`

```text
function initialize()
```

Inicializuje rodičovského delegáta a prázdný stav cyklu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Volá System.ServiceDelegate.initialize a nastaví exited/currentTried/recheck/staged false, exitStatus/gen null. Nečte síť, storage nebo senzory a neregistruje scheduler. Stejné lokální hodnoty později resetuje _beginCycle.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-312bdc20dca4d26a"></a>
### `GlucoBiteBackground._beginCycle`

**ID:** `SYMBOL-312bdc20dca4d26a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:263`

```text
function _beginCycle() as Void
```

Vynuluje procesní příznaky před jedním systémovým vstupem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nastaví šest polí stejně jako initialize, bez rodičovského konstruktoru. Nemění uložené kurzory/frontu ani starý stage marker. Volají temporal i completion event, ne každá síťová odpověď.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-4eb6d7722168e106"></a>
### `GlucoBiteBackground.onTemporalEvent`

**ID:** `SYMBOL-4eb6d7722168e106` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:272`

```text
function onTemporalEvent() as Void
```

Provede celý plánovaný cyklus od sběru k podmíněnému přenosu a current.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Reset, Time.now, unguarded last_bg_run, best-effort wake/battery, crashCheck a sběr přicházejí před token/párovacími branami. Při odeslaném pairing poll pouze unstage a return, dokončení vlastní PairRequest; při busy _exit. První tokenová brána odmítá null/prázdný String, jiný typ zde sama nevylučuje. Is_sending zkusí uvolnit při now−last_sync>240 nebo now−last_send_attempt>=240, pak přesné true blokuje. Tyto netypované reads/aritmetika nemají globální catch. Repair dovolí jen příslušný kontrolní GET po 6 h pravidle, bez batch. Potom stage SEND, floor případně odloží aktivity, sestaví oba snapshoty. Oba null→noteSendOk a endCycle; null ale může znamenat i jejich zachycenou chybu. Odložitelná malá dávka→endCycle, jinak last_send_attempt/is_sending/pending počty a _sendBatch. Nejde o jednu transakci nebo důkaz dokončení všech částí.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-a1b9b0bcaa00936f"></a>
### `GlucoBiteBackground._collectIntoQueue`

**ID:** `SYMBOL-a1b9b0bcaa00936f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:584`

```text
function _collectIntoQueue(now as Lang.Number, skip as Lang.Number) as Void
```

Podle recovery návratu oddělí vzorky a aktivity a zahájí práci se stage.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nastaví _staged=true. Skip 1 hned vrátí, tedy nic nesbírá. Jinak v try Samples.collect s prvním oknem 2 h a Queue.enqueue. Skip 2 potom vrátí, jinak další try Activities.collect. Chyby se pohltí odděleně; metoda nevrací počty nebo potvrzení storage. Nevyžaduje token, síťové brány přicházejí později.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-663381afd0388ad7"></a>
### `GlucoBiteBackground._unstage`

**ID:** `SYMBOL-663381afd0388ad7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:613`

```text
function _unstage() as Void
```

Zkusí odstranit marker rozpracované fáze právě sledovaného cyklu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pokud !_staged, nic. Jinak nejprve _staged=false a teprve pak deleteValue STAGE_KEY v catch. Selhání mazání může zanechat stopu a další volání ve stejném cyklu už ji přes false nezopakuje. Není to potvrzení čistého restartu nebo diagnostika příčiny pádu.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-0308e023023941f8"></a>
### `GlucoBiteBackground.onActivityCompleted`

**ID:** `SYMBOL-0308e023023941f8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:636`

```text
function onActivityCompleted(activity) as Void
```

Poznamená sportovní událost a ukončí samostatné krátké probuzení.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Začne nový cyklus, v catch Activities.noteCompleted(activity), potom _exit(null). Neprovádí rovnou UserProfile sken, batch, current, battery nebo last_bg_run zápis. Nová událost může povolit sken při dalším temporal cyklu; sama není uloženou dokončenou aktivitou na serveru.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-41591ad534c36b1d"></a>
### `GlucoBiteBackground._canDefer`

**ID:** `SYMBOL-41591ad534c36b1d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:681`

```text
function _canDefer(now as Lang.Number, batch as Lang.Dictionary or Null,
            acts as Lang.Dictionary or Null) as Lang.Boolean
```

Dovolí odložit pouze malý vzorkový batch ve zdravě vypadající přenosové větvi.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vyžaduje acts null a batch nenull. Při známém attached timestampu s nezáporným stářím<=1200 s odklad zakáže, aby fungující piggyback cesta zůstala v běžném cyklu. Jinak vyžaduje Number count<batchLimit, Number last_send_attempt bez budoucnosti a stáří<540 s, Number last_send_ok a žádný Number last_error_at novější než ok. Rovnost 540 odklad zakáže; jakákoli storage/typová výjimka takéfalse. True odkládá batch, nikoli celý cyklus: endCycle ještě může požádat o current. Nejde o změřenou úsporu baterie nebo náhradu pravidel alarmu.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-597dc1d2375675a3"></a>
### `GlucoBiteBackground._sampleBattery`

**ID:** `SYMBOL-597dc1d2375675a3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:752`

```text
function _sampleBattery(now as Lang.Number) as Void
```

Pokusí se převzít celé procento baterie do existujícího měřiče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetSystemStats a battery has/null v catch, přijme Float/Number/Double, desetinné převádí toNumber a předá Current.noteBattery(pct,now). Jiný typ ignoruje. Sám nepočítá energii tohoto requestu ani nezaručuje reset reference po každém nabití; pravidla měřiče jsou v Current.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-386a6de83d626fa6"></a>
### `GlucoBiteBackground._sendBatch`

**ID:** `SYMBOL-386a6de83d626fa6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:771–833`.

```text
function _sendBatch(token as Lang.String, batch as Lang.Dictionary or Null,
acts as Lang.Dictionary or Null) as Void
```

**Účel:** Předá připravené senzorové metriky a případné aktivity asynchronnímu přenosu na server zvolený při sestavení widgetu.

**Vstupy:** token je řetězec device tokenu. batch je mapa s metrics nebo null; acts je mapa s activities nebo null. Metoda zde samotné tvary vnořených map nevaliduje. Verzi přebírá z Current.WIDGET_VERSION, identitu zařízení z _deviceId.

**Výsledek:** Void; nevrací potvrzení přenosu ani přijetí. Odpověď pokračuje do onBatchReceive a její výsledek se rozhoduje odděleně.

**Postup:** Před request try sestaví device_id, widget_version a metrics (pro null batch prázdná mapa); activities přidá jen pro nenulovou acts. V try zachytí generaci, best effort zvýší radio čítač a zavolá POST na GlucoBitePairing.URL_API + /batch s JSON tělem, Bearer hlavičkou a callbackem onBatchReceive. URL_API pochází z generované části modulu Pairing, nikoli z odstraněného lokálního BASE.

**Vedlejší účinky:** Změní _gen a pokusí se zapsat čítač rádia; předá požadavek platformě. Při synchronní chybě request bloku nastaví is_sending=false a volá _endCycle(null). Stav front a pending počtů připravuje nadřazený cyklus.

**Chyby a meze:** Příprava těla je mimo request catch; chybné mapy, _deviceId či výjimka při následném odemykání mohou uniknout. Ani bezvýjimečné makeWebRequest nedokládá doručení nebo uložení na serveru. Tato změna adresy sama nedoplňuje novou autorizaci nebo obnovu po výpadku.

**Volající a návaznosti:** Služba GlucoBiteBackground sestavuje dávku v onTemporalEvent; metoda navazuje na fronty metrik/aktivit a onBatchReceive. Generovaný endpoint sdílí se samostatnou current cestou, WIDGET_VERSION s diagnostikou.

**Čas a souběh:** Asynchronní callback používá generaci zachycenou před requestem. Tato metoda sama nezakládá nový zámek ani timeout. Cyklus se řídí dříve založeným stavem a sériovým zpracováním služby; změna URL není nový důkaz souběhu.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-aktivity-pozadi.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-cf64285df265ac6a"></a>
### `GlucoBiteBackground.onBatchReceive`

**ID:** `SYMBOL-cf64285df265ac6a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:839`

```text
function onBatchReceive(responseCode as Lang.Number,
            data as Lang.Dictionary or Lang.String or Null) as Void
```

Rozliší úspěšnou batch větev a naváže potvrzení fronty i přiložené current.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejdřív unguarded is_sending=false, pak genOk; špatná generace exit bez dalších změn této větve. HTTP 200/201 převezme pending_count a pending_act_count pro prefixová clearSent, grow batch a nuluje pending_act_count. Nevyžaduje mapové tělo k tomuto úklidu. Z případné rejected mapy sečte pouze Number, při kladném součtu přičte s_rejected. Převzaté cursory aplikuje odděleně, last_sync zapisuje na nyní. Current Dictionary předá store/publish a následně background/attached stopám a currentTried=true; nevyhozený Void store ale není potvrzení každého kritického zápisu. NoteSendOk a endCycle(status ok) ukončí úspěšnou větev. Ostatní kódy _handleError. Zápisy/pořadí nejsou transakční, vybrané kroky mohou vyhodit mimo lokální catch; nepoužívá per-row accepted jako počet mazání.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-4524b3a0abf0334b"></a>
### `GlucoBiteBackground._endCycle`

**ID:** `SYMBOL-4524b3a0abf0334b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1033`

```text
function _endCycle(status as Lang.Dictionary or Null) as Void
```

Ukončí sběrovou fázi a zkusí nejvýše jeden následný current v tomto cyklu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejdřív _unstage, při _exited nic dalšího. Uloží předaný status. Pokud currentTried, _exit(status); jinak nastaví currentTried=true ještě před _fetchCurrent. Je to brána pokusu, nikoli úspěšně aktualizované cache. Při batch chybě může následný GET uspět, ale exitStatus zůstává původní hrubý stav.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-5ea39d7736b2e143"></a>
### `GlucoBiteBackground._exit`

**ID:** `SYMBOL-5ea39d7736b2e143` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1054`

```text
function _exit(status as Lang.Dictionary or Null) as Void
```

Zkusí ukončit background zpracování jen jednou za cyklus.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejdřív _unstage, potom při !_exited nastaví true před Background.exit(status) v catch. Chyba API nevrátí příznak zpět a pozdější stejné _exit už nepokusí znovu. Nezaručuje, že nadřazená aplikace obdržela data nebo síťový request dokončil odpověď.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-f3e0dd4b5defa66a"></a>
### `GlucoBiteBackground._fetchCurrent`

**ID:** `SYMBOL-f3e0dd4b5defa66a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1086–1135`.

```text
function _fetchCurrent() as Void
```

**Účel:** Po ověření místních párovacích bran požádá pozadí widgetu o aktuální údaje ze serveru zvoleného při sestavení.

**Vstupy:** Bez explicitních argumentů; čte sdílený token, Pairing.isBusy, Pairing.awaitingRepair, vlastní _recheck a _exitStatus. Neověřuje lokálně podpis tokenu ani dosažitelnost serveru.

**Výsledek:** Void. Při zablokování ukončí službu přes _exit; při požadavku předá výsledek callbacku onCurrentReceive, nikoli přímému návratu.

**Postup:** Busy zkouší v catch a při true končí. Token čte mimo tento catch a vyžaduje neprázdný String. Odmítnutý token blokuje, pokud nebyl povolen řídký _recheck. V request try zachytí generaci, zvýší vlastní background radio čítač a předá GET na GlucoBitePairing.URL_API + /current s prázdnou mapou parametrů, Bearer a JSON odpovědí.

**Vedlejší účinky:** Přepisuje _gen, zkouší zápis čítače a zahajuje asynchronní požadavek. Zablokování či synchronní chyba vede k _exit se stávajícím statusem; metoda sama neukládá novou HTTP chybu nebo zdravotní hodnotu.

**Chyby a meze:** Chyba čtení tokenu není v request catch. Chyba pomocného busy/repair čtení je pohlcená a výchozí false může dovolit další postup. Výsledek GET a jeho uložení určuje callback; samotná přítomnost URL nebo tokenu úspěch nepotvrzuje.

**Volající a návaznosti:** Volá ji zakončení background cyklu _endCycle podle předchozích výsledků. Odpověď pokračuje do onCurrentReceive a Current.store. Zdrojem adresy je generovaná část Pairing; tato metoda nepoužívá foreground Fetcher.

**Čas a souběh:** Generace patří mutovatelnému delegátovi. Párovací busy se kontroluje před požadavkem, ale nejde o atomickou transakci s jeho odesláním. _recheck je předem rozhodnutá výjimka pro odmítnutý token, nikoli obcházení přihlášení.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-aktivity-pozadi.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-452d601cd82e5840"></a>
### `GlucoBiteBackground.onCurrentReceive`

**ID:** `SYMBOL-452d601cd82e5840` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1143`

```text
function onCurrentReceive(responseCode as Lang.Number,
            data as Lang.Dictionary or Lang.String or Null) as Void
```

Předá current odpověď vlastní cache a ukončí původní cyklus.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Time.now mimo catch. Store(_gen,code,data,now) má vlastní catch a generační ochranu uvnitř Current; callback zde nemá předem vlastní genOk návrat. Při raw HTTP 200/204 pak zkusí noteBackgroundFetch a volá publish mimo tento catch, i když store mohl generaci odmítnout nebo tiše zaznamenat selhání storage. Tato diagnostická stopa proto není doklad všech uložených kritických polí. Nakonec _exit původního exitStatus; publish výjimka může tento poslední krok přeskočit. Není zde pozorovaný skutečný souběh nebo skutečný chybový údaj pacienta.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-25bb0886fa51de15"></a>
### `GlucoBiteBackground._handleError`

**ID:** `SYMBOL-25bb0886fa51de15` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1165`

```text
function _handleError(responseCode as Lang.Number) as Void
```

Zaznamená neúspěch batch a rozhodne o opravě dávky nebo dalším GET.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejdřív noteSendErr(code,now). Při −102 zkusí shrink a pokračuje.401 uloží needs_pairing=true a best-effort rejectAt, pak přímý error exit.−104/−300/−101 také přímý error exit bez current. Ostatní endCycle(error) mohou navázat GET current. Chybový kód je vstup ze síťového API, zde se skutečná příčina telefonu/serveru neměří. Vybrané storage/Time operace nemají globální catch.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-d9f31f82fe2b7a8b"></a>
### `GlucoBiteBackground._noteSendOk`

**ID:** `SYMBOL-d9f31f82fe2b7a8b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1309`

```text
function _noteSendOk(now as Lang.Number) as Void
```

Pokusí se zapsat čas překonání přenosové chyby.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Uloží last_send_ok=now v catch. Volá se nejen po HTTP 200/201, ale také při obou null snapshotech bez nového batch přenosu. Není totéž co last_sync nebo nezávislé potvrzení komunikace. Čtenář chyb porovnává tento čas s last_error_at.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-d4e83c412dc1a7c8"></a>
### `GlucoBiteBackground._noteSendErr`

**ID:** `SYMBOL-d4e83c412dc1a7c8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1322`

```text
function _noteSendErr(code as Lang.Number, now as Lang.Number) as Void
```

Pokusí se uložit kód a čas batch chyby.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dva setValue last_error a last_error_at v jednom catch; první chyba může přeskočit čas a neexistuje readback. Nevymaže úspěchovou stopu, neprovede retry sám a netvoří se každým synchronním selháním _sendBatch nebo _fetchCurrent.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

<a id="symbol-3b6dd75dde91eddf"></a>
### `GlucoBiteBackground._deviceId`

**ID:** `SYMBOL-3b6dd75dde91eddf` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteBackground.mc:1338`

```text
function _deviceId() as Lang.String
```

Předá získání identifikátoru instalace párovacímu vlastníkovi.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vrací Pairing.deviceId. Samostatně negeneruje druhé ID, nezískává účet z tokenu a neprovádí síť; trvalost má best-effort meze původního helperu. Používá se při přípravě batch těla ještě před request try.

**Ověření:** Individuální čtení původního těla, konkrétních vazeb a potřebného API kontextu. Bez nového vykonaného Monkey C, skutečné historie/storage/sítě, hodinek nebo klinického ověření.

**Souvislosti:** [Aktivity a služba](../../technika/garmin-aktivity-pozadi.md) · [Sběr a fronta](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-aktivity-pozadi-20261024).

