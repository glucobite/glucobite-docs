# Jak mobilní SyncService řídí odeslání, obnovu a stav synchronizace

**Listopadový rozsah:** [Doplněk ručních změn](#manual-glucose-transport-20261105) popisuje tři malé nové metody a čtyřřádkové vložení do hlavního cyklu. Původní úplný průchod má vlastní starší posudek; tento dodatek neobnovuje celé synchronizační, serverové nebo databázové chování.

[Synchronizace telefonu](synchronizace.md) · [Úplná reference služby](../reference/mobile/synchronizacni-sluzba.md) · [Fronta a opakování](fronta-a-opakovani.md) · [Feed změn](feed-zmen.md) · [Snímek výživy](../medicina/vyziva-snimky.md)

Vlastník oblasti: mobilní synchronizace. Stav: zdrojově a nezávisle přezkoumáno 24. 10. 2026; aktuální pracovní kód, bez nového dokladu nasazení.

Záměr je položka čekající na odeslání. Potvrzení serveru může mít jiné podmínky pro různé druhy záznamů. Tombstone je zapamatované smazání a cursor je neprůhledná značka,odkud pokračovat ve čtení změn. Tyto pojmy dále označují konkrétní stav softwaru.

`SyncService` koordinuje jeden foreground cyklus napříč katalogem, jídelními událostmi, CGM, dávkami a doplňkovými zdravotními záznamy. Přijímá sdílené DAO a služby, používá frontu i přímé stavové výběry z tabulek a publikuje stav pro Přehled a další obrazovky. Neexistuje jeden společný potvrzovací protokol všech entit. Ani dokončení cyklu samo nedokazuje rovnost telefonu a serveru.

Tento popis vychází z celého aktuálního `mobile/lib/data/remote/sync_service.dart` a skutečných volajících, přečtených 24. října 2026. Syntaktický inventář má 229 vlastních definic. Nový blok popisuje chybějících 186, dalších 43 ponechává v jejich dřívějších kartách včetně dosavadních důkazů. Nově proběhlo pouze čtení a úzká syntax analýza, žádný test aplikace, SQL, HTTP, preference, nativní notifikace ani zařízení. Přesné SHA, Git data, definice a stabilní role callbacků patří do oddělené pracovní evidence.

## Kdo službu vytváří a spouští

`injection.dart:611–623` předá sdílený `Dio`, databázi, konektivitu, nastavení a dvě DAO, spolu s helpery obnovy a fotografií katalogu. Konstruktor sám nic neposílá. Inicializace zavolá `startListening()`, awaituje `loadLastSync()` a potom registruje singleton. Bez předaných volitelných helperů vytvoří konstruktor jejich výchozí instance nad stejným raw klientem.

Úvodní autentizovaný start v `main.dart` čeká na sync. Přihlášení a některé změny v QuickAdd jej vyvolávají bez čekání; wizard obaluje chybu a následně přejde na Přehled. Kalkulačka bolusu u příslušné větve čeká nejvýše 10 sekund, což samo neukončuje běžící operaci. Deník volá sync po změně nebo smazání rescue. Přehled používá také poslední pokus pro vlastní omezení četnosti a odebírá proudy služby. Panel čekajících změn nabízí starší samostatný postup `zkusitOdeslatZnovu`, který vrací dead-letter do fronty a dá uživateli strukturovanou odezvu.

Služba přímo neprovádí navigaci. Navigační pokračování i zobrazení chyb řídí její volající. Pole `SyncResult.details` je technický průběhový text; není univerzální uživatelskou hláškou. Existující jednotlivé významy retry panelu a aktuálních rescue hlášek se tímto blokem nepřepisují.

## Jeden cyklus a jeho skutečné pořadí

Paměťový `_isSyncing` odmítne druhý hlavní běh výsledkem `SyncResult.skipped()`. Offline guard vrátí `error='offline'`. Oba guardy jsou před začátkem běhu a neposunou jeho čas ani neemitují dvojici true/false. Nejde o mutex mezi procesy nebo isolaty.

Po získání mutexu služba emituje true, zachytí `AccountScope.currentGeneration`, založí `SyncOutcome` a nastaví čas pokusu. **Zápis `setLastSyncAttempt` je před hlavním `try/finally`.** Jestli tento await vyhodí chybu, kód se do finally nedostane a `_isSyncing` může zůstat true. Čtená implementace nastavení skutečně používá úložiště a není to bezchybná paměťová operace. Jde o konkrétní statickou mez, žádná chyba úložiště zde nebyla vyvolána.

| Pořadí | Kroky aktuálního hlavního běhu |
|---|---|
| Údržba a katalog | Oživení starých outage položek; DELETE katalogu; založení místního katalogu; izolované queued PUT editace; katalogové fotografie. |
| Události a dávky | DELETE jídelních událostí; izolovaný POST/PUT jídel; volitelné event fotografie; CGM batch; dávkové upserty, smazání a upozornění na neodeslatelné dávky. |
| Obnova základních dat | V2 feed; legacy jídla; izolované kategorie a katalog; best-effort hojení záporných mealId; legacy CGM a dávky; izolované vazby dávka–jídlo. |
| Další zdravotní data | Rescue push a pull; push tlaku, HbA1c a váhy; potom jejich pully; app-event batch; doplnění chybějící čerstvé Libre historie. |
| Doplňky | Obnova a push nastavení; pera; senzory a příslušné připomínky; vyprázdnění postmeal alert fronty. |
| Dokončení | Počet dead-letter, finishedAt, dokončovací markery, publikace času a outcome, návrat čítačů. |

Pořadí je sekvenční; callbacky pěti izolovaných kroků mají vlastní stabilní role. `_izolovanyKrok` zachytí chybu, zapíše failed doménu a vrátí nulu. Nevrací zpět předchozí zápisy. Mezi hlavními kroky jsou účtové checkpointy. Chyby některých doplňků se jen logují a nevstupují do failed domén. Čítač `totalPushed` například nezahrnuje každou fotografii, ačkoli její doména může mít vlastní počty v outcome.

## Pokus, dokončení a plný úspěch jsou různé značky

| Hodnota | Co skutečně znamená |
|---|---|
| `lastSyncAttempt` | Zahájený online pokus po získání mutexu; slouží i pro omezení četnosti v Přehledu. |
| `lastSyncTime` a `lastSyncStream` | Poslední dokončený hlavní cyklus včetně částečného. Starší komentář „full success“ není dnešní kontrakt. |
| `_lastFullSyncTime` | Samostatně načtený a ukládaný čas plného úspěchu. |
| `lastCompletedWasPartial` | Completed existuje a full chybí nebo je přísně starší. Rovnost obou časů znamená false. |
| `lastOutcome` a `outcomeStream` | Poslední publikovaný agregátor dokončení nebo tvrdého přerušení; po restartu může být null i při uložených časech. |
| `serverSupportsChangeFeedV2` | null dosud nerozhodnuto, false nedostupnost 404/neobjekt, true validní mapová větev; neprokazuje úplnost všech položek. |

`SyncOutcome` sčítá počty a selhání domény zachovává i po pozdějším OK stejné domény. Hlavní plný úspěch vyžaduje `outcome.fullSuccess && capability != false`. Hodnota null ve druhé podmínce nebrání úspěchu. Samotný `blockedCount` není podmínkou fullSuccess. Doména, kterou best-effort doplněk vůbec neohlásí jako failed, do této brány svou chybou nevstoupí.

Běžné dokončení posune lastCompleted i při dílčím selhání. Plný úspěch navíc posune lastFull a smaže uloženou chybu; částečný doběh uloží lastPartial a text chyby. Tvrdé přerušení se zachovanou generací používá `_finalizeAbortedOutcome`: best-effort countDead a lastPartial, potom publikuje outcome; neposune lastCompleted ani lastFull. Chyba přidání do zavřeného controlleru není tímto helperem potlačena.

Proudy bool, času i outcome jsou broadcast bez replay. UI proto současně čte příslušné gettery. Publikovaný `SyncOutcome` je stejný mutable objekt, nikoli hluboká neměnná kopie. `SyncResult` má final reference, ale tím hlubokou neměnnost svého outcome nezíská. Časy pocházejí převážně z hodin zařízení, na konci v UTC. V2 `server_time` se pro tyto značky nepoužije.

## Ochrana účtu má konkrétní hranice

Lazy `_DioVazanyNaUcet` čte generaci hlavního běhu, případně současnou generaci pro jednotlivý request mimo něj. Před requestem i po odpovědi ji ověří. Zápisové verbové callbacky předávají `GeneraceUctuPozadavku.oznacit(g)` do `Options.extra`; `AuthInterceptor` značku kontroluje i po načtení tokenu a před příslušným opakováním. GET značku v extra nenese a spoléhá na kontroly obalu.

Obal přemapuje Dio chybu při změně generace na account cancel; jinou Dio chybu přehodí. Ne-Dio chybu callbacku takto nepřemapuje. Nejde o fyzické zrušení HTTP přes CancelToken a již serverem provedený zápis se tím nevrátí. Následující databázové awaity nejsou automaticky v atomické účtové transakci. Generace `AccountScope` je paměťová a platí pro isolate.

Změna generace v hlavním catch vrátí zvláštní `error='account_changed'`, partial=true a výchozí nulové počty. Nepropublikuje starý outcome do nového UI ani neposune dokončovací markery. Nevrací však zpět už provedené kroky. Delegované služby nejsou automaticky všechny obaleny: například event-photo `ensureCached` dostává `_dioSurovy`. Účetní bezpečnost celého systému proto nelze odvodit jen z přítomnosti zdejšího obalu.

## Fronta, pořadí a rozdílná potvrzení

Orphan healer jídel čte `getAllQueued(limit:500)` včetně dead-letter a backoff a až potom filtruje `meal_event`. Běžný push čte globální `getPending(limit:500)` a rovněž filtruje typ až potom. Nejde o garantovanou dávku 500 jídel. Staré editační řádky se vybírají limitem 500 bez vlastního orderBy; jídelní tombstones limitem 200 rovněž bez vlastního řazení. Výběr fronty a následný enqueue nejsou jeden společný zámek.

| Větev | Co po serverové odpovědi potvrzuje | Meze dnešního kódu |
|---|---|---|
| Jídlo POST/409 | Transakčně načte současné UUID a podle porce, jednotky, času a note zvolí synced, pending_update nebo deleted. | Frontu maže před kontrolou nullable serverId; null ID může odstranit intent bez navázání. Generic 409 parser čte jen top-level id. |
| Jídlo PUT | Podmíněný update porovná localId, isDeleted=false, status, porci, jednotku a čas. Teprve při zásahu smaže entity frontu. | Neporovnává note, mealId, serverId ani výživu. Změna pouze note podmínku neporuší. PUT payload null note vynechá. |
| Jídlo PUT 404 | Smaže konkrétní intent a stále pending/pending_update řádek přepne na synced. | Bez obsahového ACK a bez isDeleted změny. Serverový tombstone se řeší jinde. |
| Katalog PUT | Úspěšný status zvýší count; pak kontrola neodeslaných polí, nebo smazání původního queue.id. | Neodeslaná pole mohou zůstat dead-letter bez failed domény; odstranění původního ID chrání novější nahrazující intent. |
| CGM batch | Při accepted+duplicate=N potvrzuje vše. Částečná větev vyžaduje rozsah indexů a úplný součet. | První větev neověřuje odmítnutou mapu; nesoulad nebo zbylé pending může doprovázet domainOk a foreground heartbeat. |
| Inzulin batch | Úplný součet accepted+duplicate+unikátní rejected=N, indexy v rozsahu; editace navíc potřebuje mutation ACK. DAO potvrzuje nezměněný snapshot. | Podmínka `ackVersion == 1` není typový `is int` guard a v Dart přijme i numericky rovné 1.0. Některý CAS s 0 zásahy nemusí sám zvýšit čekající čítač. |
| App-event batch | Celková shoda potvrdí všechny, jinak neprázdné rejected indexy a součet potvrzují ostatní. | Chybí kontrola rozsahu indexů; nesoulad může ponechat pending a doménu OK. Neplatný uložený JSON může odejít jako explicitní payload:null. |
| Rescue/BP/HbA1c/váha | Jednotlivé POST/PATCH potvrzují přes DAO snapshot; DELETE končí hard delete. | POST čítač může růst i bez vráceného ID. BP/HbA1c/váha nemají vlastní větev pending_update/deleted bez SID. |

Jídelní DELETE bez serverId uzavře lokální intent a zde nehledá ztracený POST. Dávkové DELETE naopak používá starší stránkovací dohledání klíčů: nenalezení v úplném výsledku a nenalezení v neúplném výsledku mají různé důsledky. Podrobný dohledávací helper a explicitní retry již mají platné karty ve [frontě synchronizace](../reference/mobile/fronta-synchronizace.md).

Generic `_pushWithRetry` udělá nejvýše tři POST pokusy. U dalších Dio chyb zapisuje outage/attempt a čeká 1 s a 2 s. HTTP 400/404/422 přes Dio odmítne do dead-letter; 409 zpracuje zvlášť jako duplicate. Neočekávaný status, který klient nevyhodil, se opakuje bez stejné prodlevy a attempt metadat. Ne-Dio chyba callbacku nebo DB unikne. `jePrechodnaChybaVazby` přijímá null, >=500, 401, 408 a 429; horní mez 599 v podmínce není.

Katalogové POST má jiný 409 parser: umí plochý i error/detail obal, serverové inactive ID odloží k rozhodnutí a chybějící ID se pokusí dohledat přesnou shodou jména ve search. Návrat count tedy není garantovaný počet nových serverových řádků. Čistá funkce `_mealNameToKey` zkrátí některé rozdíly názvů pomocí diakritické mapy a regexů; nezaručuje unikátnost klíče.

## V2 cursor a legacy obnova jsou různé cesty

V2 žádá limit 500 na proud, základní jídla/CGM/dávky a čtyři volitelné zdravotní proudy. Opaque cursor se posílá doslova a ukládá až po průchodu stránkou. To znamená pořadí zápisu, nikoli jednu DB transakci zahrnující všechny tabulky a settings. HTTP 400 s nenull uloženým cursorem dovolí jedno vymazání a restart. 404 nebo neobjektová odpověď nastaví capability=false. More bez neprázdného next_cursor nebo more po 1000 stránkách znamená incomplete. Neprázdný opakovaný cursor se sám neodhaluje, cyklus má jen strop.

Jídla, CGM a inzulin nemají ve v2 smyčce vlastní catch každé položky; výjimka může ukončit stránku před uložením nového cursoru. Tlak, HbA1c, váha a rescue naopak chytají jednotlivou chybu do logu, pokračují a mohou uložit cursor za vadným řádkem bez failed domény. Chybějící pole kolekcí se bere jako prázdné a chybějící has_more jako false. Ani capability=true tedy není potvrzení všech řádků.

| Doména | Tombstone a párování | Živý lokální čekající obsah |
|---|---|---|
| Jídla | Převod nenull deleted_at na is_deleted; společný upsert umí párovat UUID. | Pending edit má ochranu proti živému serveru; serverové smazání projde. |
| CGM | Soft delete podle SID, pak UUID fallback s navázáním ID. | Existující nonsynced se běžně nepřepisuje; párovací markSynced podle UUID však může stav změnit před tímto testem. |
| Inzulin | Soft delete podle SID, pak klíč; bezpečný helper může upravit připomínku. | V2 doplňuje klinická pole až na synced řádku. Legacy upsert může zvlášť upravit vazbu nebo typ. |
| Tlak, HbA1c, váha | Hard delete podle SID, pak klíč. | Pouhé navázání SID status zachová; obsahový upsert živého řádku vyžaduje synced. Tombstone pending kopii může smazat. |
| Rescue | V2 tombstone má pouze hard delete podle SID. | Živý upsert umí klíč; tato mazací větev stejný fallback ani pushovou notifikační historii nemá. |

Legacy časová cesta dál běží. Její podmínka `difference.inDays > 7` znamená nejméně osm celých dnů. Protože se lastPull po úspěšném čtení obvykle znovu posune, nejde o nezávislý pravidelný týdenní plán úplné obnovy.

| Legacy čtení | Okno a skutečný limit |
|---|---|
| Jídelní události | Deep 180 dnů podle lastFull/backfill; jinak lastFull−48 h. Strany 100, nejvýše 200. Chybějící total může ukončit po první stránce; cap sám nehlásí incomplete. |
| Katalog | Strany 100, nejvýše 50. Dosažení stropu samo nenastaví uplne=false, takže jednorázový comparison flag může být uložen i tehdy. |
| Kategorie | Jediný GET, přijímá list nebo paginovaný obal bez průchodu dalšími stránkami. |
| CGM | Full 90 dnů nebo překryv 48 h; jeden GET limit 1440, newest_first=true. Parametr glucoseLookback zúží jen inkrementální větev. Legacy upsert je insert-only. |
| Inzulin | Full 90 dnů nebo překryv 48 h; jeden GET limit 1440 bez newest_first. Při dosažení limitu posune marker na poslední parsovatelný přijatý timestamp, nikoli výslovné maximum. |
| Rescue | 3650 dnů nebo 48h překryv; jediný list request. |
| Tlak, HbA1c, váha | 365 dnů nebo 48h překryv; jediný list request každé domény. |

Legacy pulled čítače se často zvýší za každou mapovou položku předanou helperu, i když helper nic nezapsal. Libre gap-fill kontroluje pouze stáří posledního libovolného lokálního CGM řádku, nikoli všechny díry uvnitř série. Podmínka je gap.inMinutes>15 a přihlášené/připojené Libre; budoucí či čerstvý řádek větev potlačí. Chyba této pomoci se jen loguje.

## Vazby katalogu, snímek a lokální identita

Při odeslání jídla se lokální mealId překládá na serverové. Při obnově se dosud nenalezené kladné serverové ID ukládá jako záporná dočasná značka. Nula znamená položku mimo katalog. `_dohojitMealIdZaznamu` pak jedním SQL překládá známé záporné značky na lokální katalogové PK, při duplicitě podle nejnižšího lokálního ID. Nemění updatedAt, syncStatus, frontu nebo výživu a nefiltruje soft-deleted jídelní řádky. V tomto dokumentačním bloku se SQL nevykonávalo.

`snimekVyzivyProServer` deleguje společnému `NutritionValues`. Jakmile je známá některá živina, odejde mapa všech pěti polí včetně null u neznámých. V serverovém upsertu aktivuje přítomnost kteréhokoli nutrition klíče výměnu všech pěti hodnot; jejich úplná absence naopak nechá dosavadní snapshot. Nejde o nový výpočet aktuálního katalogu. Výpočet a pravidla již mají vlastní [dokumentaci snímků](../medicina/vyziva-snimky.md).

Katalogová makra rozlišují `Value.absent()` od `Value(null)`: chybějící klíč dosavadní hodnotu při update zachová, přítomná neplatná nebo null hodnota ji může vymazat. Sanitizer kontroluje konečnost a nezápornost, nikoli maxima každé jednotlivé živiny. Živý katalogový řádek chrání i dead-letter lokálního meal intentu. Jednorázové srovnání telefonu a serveru porovnává pouze pět původních polí, ne kategorie, makra a source. Ochrana místní inactive položky se týká živého serverového řádku; serverové smazání se zpracovává zvlášť.

Rescue bez UUID odvozuje klíč `rescue:<userId>:<localId>:<createdAtUTCepochSeconds>`. Klíč se opírá o konkrétní lokální identitu a čas, není náhodné UUID a sám nedokazuje absolutní jedinečnost mezi instalacemi. Přesný PATCH 404 „Rescue event not found“ a replay smazaného záznamu mají zvláštní postup s historií. DELETE rescue akceptuje i obecné 404. Existující [stavový popis rescue](../medicina/lecba-hypo-ukladani.md) zůstává autoritou jeho původního ACK pravidla.

## Životnost a rozsah důkazů

`startListening()` připojí online callback bez await/catch vráceného sync Future. Další volání předchozí subscription nezruší a přepíše uloženou referenci. `dispose()` zavolá cancel poslední subscription a close tří controllerů bez await. Nevytvoří disposed guard, nezakáže další sync a neukončí běžící HTTP. Pozdější add do uzavřeného controlleru proto může vyhodit chybu.

Paměťový `syncLog` drží nejvýše 20 řádků s místním HH:mm:ss. Getter vrací nemodifikovatelnou kopii. Nejde o proud ani sanitizovaný pacientský deník; některé větve zapisují chyby a odpovědi serveru. Zde se četl pouze kód tvorby hlášek, skutečné provozní logy se neotevíraly.

Zdrojové testovací wrappery jsou samostatně popsány, protože jsou skutečnými definicemi a mohou provádět IO. Anotace `visibleForTesting` není běhová ochrana. Přímé wrappery obcházejí hlavní mutex a vytvoření outcome; speciální outcome wrapper dočasně mění `_activeOutcome`. Statická rešerše nalezla 167 míst volání 21 wrapperů. Žádný z těchto testů zde neběžel a nevznikl nový aplikační případ ani canonical run.

## Časová platnost

Čtené změny Git z 2. října 2026 připojily připomínky k nově stažené dávce a rozšířily jejich aktualizaci po serverové opravě či smazání. Změna ze 7. října přidala explicitní retry se strukturovanou odezvou a dohledání ID pro čekající vazby. Změna z 11. října nese potvrzení AI katalogové položky v queue operation a přes PUT předá source=manual. Změny z 18. a 19. října upravily oslovení a text rescue historie; samy nemění potvrzovací algoritmus. Tato tvrzení byla porovnána s příslušnými diffy, neodvozují nasazení z názvu commitu.

Platnost je vázána na konkrétní čtený zdroj a [matici vydání](../zmeny/vydani.md). Výsledky dřívějších úzkých kontrol fronty a feedu se zachovávají v původních dokumentech; zde nejsou znovu přehrány ani počítány.


<a id="manual-glucose-transport-20261105"></a>
## Úpravy a smazání ručních glykémií: klientská fáze z 5. 11. 2026

Po stávajícím odeslání nových glucose řádků nyní `sync` čeká na `_pushRucniGlykemieZmeny`, přičte vrácený počet a zavolá `_hlidatUcetBehu` před pokračováním na insulin fázi. Přijatý nezměněný kontrakt kontroly generace účtu platí v daném okamžiku běhu; neruší rozběhnuté požadavky ani nevrací předchozí změny. `D77-SYNC-NR-14` je ručně odvozené očekávání označené **NOT_EXECUTED** tohoto vloženého pořadí, nikoli zkouška celého účtového toku.

Metoda nejprve požádá DAO o dva seznamy: úpravy a smazání. Výjimka při načítání vede k výpisu do předaného bufferu a návratu 0; oba prázdné seznamy také znamenají 0. Deklarace getterů mají pojmenovaný default `limit=200`, tento caller jinou hodnotu nepředává. To samo není důkaz vynuceného počtu, konkrétního SQL filtru, owner/server scopu nebo snapshotové kontroly; tyto věci patří samostatné DAO vrstvě.

### Význam HTTP větví a počtu

Následující tabulka popisuje pouze reakci klienta na dokončené Dio future nebo na skutečný `DioException`. Jiné nastavení `validateStatus` může ovlivnit, které odpovědi skončí jako výjimka. Zdrojové zpracování stavových kódů proto není nezávislé ověření serveru.

| Operace a zdrojový výsledek | Volaná lokální návaznost | Počet `hotovo` |
|---|---|---|
| PATCH future dokončené bez výjimky | `potvrditOdeslaniUpravy(r)` | +1 jen při `true` |
| PATCH DioException 404 | `vratitNaZalozeni(localUuid)` | Bez přírůstku; tato metoda sama nový POST neprovede |
| PATCH DioException 409 | `prijmoutSmazaniZeServeru(localUuid)` | Bez přírůstku |
| PATCH DioException 403 nebo 422 | `oznacitZmenuOdmitnutou(localUuid)` | Bez přírůstku |
| PATCH jiné nebo null status | Obecný příznak chyby a provozní výpis | Bez přírůstku této položky |
| DELETE future dokončené bez výjimky, nebo DioException 404 | `potvrditSmazani(localUuid)` | Přičte přesně vrácený `int`, i když je 0 |
| DELETE DioException 403 | `oznacitZmenuOdmitnutou(localUuid)` | Bez přírůstku |
| DELETE jiné nebo null status, včetně 409/422 | Obecný příznak chyby a provozní výpis | Bez přírůstku této položky |

Úpravy a pak smazání se provádějí sekvenčně. Vrácené `hotovo` není počet requestů ani všech HTTP úspěchů: závisí na konkrétních lokálních potvrzeních. Metoda může mít kladný počet a současně na konci zavolat `_domainFail` pro `glucose_manual`; počty do tohoto volání výslovně nepředává, takže používá default `pushed=0`, `pulled=0`. Přijatý nezměněný helper pouze označuje doménu v paměťovém agregátoru a neprovádí retry nebo rollback. Celkový výsledek všech domén má nadřazený starší kontrakt.

V úvodním načítání je obecný catch, ale uvnitř dvou transportních cyklů jen `on DioException`. Jiná chyba nebo chyba DAO uvnitř catch větve může průchod přerušit. Není zde společná transakce přes síť a obě sady lokálních změn ani vlastní automatický retry/timeout. Dříve dokončené účinky nejsou tímto kódem vráceny. [Přesná funkce a její ruční příklady](../reference/mobile/synchronizacni-sluzba.md#symbol-f60c4bddbec2d82d) označují všechny případy **NOT_EXECUTED**.

### Cesta, data a hranice serverového rozhraní

Klientský helper spojí konkrétní relativní konstantu `/api/v1/glucose/readings/`, `manual/` a `Uri.encodeComponent(localUuid)`. Neověřuje formát UUID, vlastnictví nebo existenci záznamu. PATCH tělo obsahuje jen `value: r.value`; tato vrstva neprovádí přepočet jednotek ani medicínské vyhodnocení. Skutečné hodnoty se při dokumentaci nečetly.

Úzký metadatový dohled našel deklarace PATCH a DELETE `/readings/manual/{klic}` v backendovém glucose routeru. Jejich těla ani kompletní prefixové propojení nebyly v tomto balíku posuzované. V hlavním registru se při vymezeném hledání nenašla kanonická shoda odpovídajícího rozhraní; různé prefixy a pojmenování parametrů mohou párování ovlivnit. Stav je **OPEN interface/registry match**, nikoli tvrzení, že backendová cesta neexistuje nebo nefunguje. Z konstrukce klienta samotné nevzniká nová serverová API karta.

Veřejný `pushRucniGlykemieZmenyForTest` vytvoří pouze nový `StringBuffer` a deleguje stejnou operaci s existujícími závislostmi instance. Jeho název a `visibleForTesting` nejsou mock nebo doklad spuštěné sady. [Individuální wrapper](../reference/mobile/synchronizacni-sluzba.md#symbol-c2e97d37d4e7c70b) nepředává buffer jako návratový výsledek. Žádné skutečné API, DAO, DB, síť, export, uživatelská data nebo testovací tělo se zde nevykonávaly.
