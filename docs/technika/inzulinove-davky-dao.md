# Místní dávky inzulinu: DAO, synchronizace a vazba na jídlo

[Technická příručka](README.md) · [Reference všech 124 definic](../reference/mobile/inzulinove-davky-dao.md) · [Schéma a identity](inzulinove-davky-schema.md) · [Zápis a pera](../uzivatel/inzulin-a-pera.md)

`InsulinDoseDao` je místní databázová hranice pro dávky. Čte řádky pro přehled, Deník, výpočty IOB a práci s pery, ukládá připravené dávky a provádí přechody jejich synchronizačních stavů. Pro ruční vazbu dávka–jídlo navíc pracuje s vyhrazeným typem v `sync_queue`. Samotný DAO neprovádí HTTP, nepočítá dávkovou radu nebo IOB a neposílá notifikace.

Přezkum z 24. října 2026 zahrnuje celý současný `mobile/lib/data/local/dao/insulin_dose_dao.dart`: 51 metod, 70 callbacků, jeden enum, třídu a konstruktor. Úzký AST měl nula syntaktických diagnostik a zachoval všech 124 původních ID. Doložené jsou současné zdroje, konkrétní volající místa a čtecí historie Gitu. Nový skutečný běh Driftu, SQL transakce, synchronizace, přihlášení, telefonu nebo klinické ověření se v tomto bloku neprováděl. Tabulkové definice a generované nosiče nejsou připočtené k těmto 124 vlastním definicím.

Později přidaný [dotaz pro řádek posledního bolusu](posledni-bolus-radek.md#odkud-přijde-poslední-čas) má vlastní omezený přezkum. Výše uvedených 124 definic patří přezkumu z 24. října; nejde o nový úplný otisk dnešního DAO. Nový dotaz nejdřív omezuje počet řádků a teprve widget vyřazuje budoucnost.

## Vlastnictví a identita

`injection.dart` vytvoří DAO se sdílenou `AppDatabase` a zaregistruje singleton. Stejnou instanci dostane `SyncService` a služby pera; UI ji také získává přes DI. `AppDatabase` registruje tabulku i DAO. Generovaný `_$InsulinDoseDaoMixin` pouze zpřístupní tabulku připojené databáze a manager. Jeho přečtení není důkazem spuštění SQL ani hromadné schválení veškerého generovaného kódu projektu.

DAO nemá vlastní přihlášenou identitu a jeho dotazy nefiltrují `userId`. Správný účet proto není vlastnost prokázaná jednotlivým `WHERE`; závisí na životním cyklu aplikace, přepnutí účtu, vyčištění dat a callerově generaci účtu. V přečtené části `wipeAllHealthData` se maže i tabulka dávek. Tím se zde nedokládá skutečný průchod změnou účtu.

| Identita nebo údaj | Význam na této hranici |
|---|---|
| `localId` | Místní číselný primární klíč řádku; používají jej editor, lokální vazba a pravidlo prostřiku. |
| `localUuid` | Jedinečné místní UUID pro frontové záměry a synchronizační guardy. |
| `idempotencyKey` | Samostatně jedinečný klíč pro deduplikaci a navázání pullu; lookup vrací i tombstone. |
| `serverId` | Nullable serverová identita. Kladné id, `0` a `NULL` mají v některých přechodech odlišný význam. Není místně UNIQUE. |
| `mealEventId` | Uložené **serverové** ID výskytu jídla; `NULL` může doprovázet také dosud neodeslaný záměr přiřazení. |
| `bolusSuggestionId` | Volitelný odkaz návrhu; platnost návrhu a přiřazení fyzické dávky neověřuje samotný DAO. |
| `amount`, `timestamp` | Množství v U a čas dávky. Časy vytvoření a změny místního řádku jsou samostatná pole. |

Komentář `getByMealEventId` o místním ID a pouze rychlých dávkách neodpovídá současné query ani callerům. Query porovnává uložené `mealEventId`, vylučuje smazané a nefiltruje `insulinType` nebo `isPrime`. Deník ve skutečnosti předává `serverMealEventId`; `SyncService` ukládá serverové `meal_event_id` a ruční vazba předává `jidlo.serverId`. Tyto důkazy určují význam nynějšího textu.

## Vložení a běžné čtení

`insertDose` pouze předá companion Drift insertem. Caller musí dodat identitu, vlastníka, obsah a časy nebo využít tabulkový default. DAO nevyrábí UUID, neprovádí předběžnou deduplikaci a nepřidává univerzální validaci kladnosti či konečnosti U, typu, času nebo účtu. Constraint duplicity je samostatná databázová hranice; chyba insertu se předá calleru.

Doložené vstupní cesty se liší:

- Ruční formulář před insertem zkontroluje svůj stabilní klíč a sám uloží `pending`. Následné kroky odděluje od zprávy o úspěchu samotného insertu.
- Aktuální NFC import hledá již obsazený klíč i kandidáty přes `getByTimeRange`, rozlišuje řádky vložené či přiřazené v rámci skenu a podle potřeby volí další klíč. Teprve potom volá `insertDose`.
- Serverový upsert hledá nejprve `serverId`, poté `idempotencyKey`, jinak vloží nový `synced` řádek. Jeho výchozí hodnoty vznikají v calleru.
- `insertBatch` je v prohledaném vlastním `mobile/lib` volán `MockNfcPenDriver`. Tento fakt nedokládá aktivní dostupnost mock režimu běžnému uživateli.

`findNearDuplicate` není callerem nynějšího importu. Je to přítomný helper bez nalezeného přímého volání v prohledaném vlastním mobilním kódu. Jeho přesná rovnost množství, pera a typu v intervalu ani historický komentář o fyzické nemožnosti dvou dávek nejsou důkazem totožnosti dvou skutečných injekcí. Aktivní import a jeho vlastní heuristiky mají samostatnou kartu `CALC-PEN-IMPORT-DEDUP`.

| Čtení | Sada a pořadí |
|---|---|
| `watchRecent(limit:50)` | Nesmazané; timestamp DESC; nejvýše limit řádků; bez časového okna. `DashboardBloc` používá limit 30. |
| `getByTimeRange(from,to)` | Nesmazané; obě časové hrany včetně; timestamp DESC; bez limitu. |
| `watchAll()` | Všechny nesmazané; timestamp DESC; bez limitu či intervalu. Přímý caller této DAO metody nenalezen. |
| `getForStatistics(from,to)` | Nesmazané a neprostřiky; obě časové hrany včetně; timestamp DESC; typ a stav neomezuje. |
| `getByMealEventId` / `watchByMealEventId` | Nesmazané, shodné serverové ID jídla; timestamp ASC; typ, prostřik a sync status nefiltruje. Jednorázová varianta nemá nalezený přímý caller. |
| `watchByMealEventIds(ids)` | Totéž pro odduplikovanou sadu serverových ID; prázdný vstup vrátí jednorázové `[]` bez query. |
| `findByServerId` / `findByLocalUuid` / `findByIdempotencyKey` | Identitní lookup včetně tombstonů; limit 1; bez ORDER BY. `serverId` není UNIQUE, představitel případných více shod proto není určen. |
| `getRecentRapidInsulinNames(limit:500)` | Přesný typ rapid a nesmazané; nejprve DESC+limit řádků, pak trim, vynechání prázdných a case-sensitive odstranění opakovaných jmen. |
| `getLastRapidPenSerial()` | Poslední nesmazaná rapid dávka s nenull serialem, včetně prostřiku a rejected. Trim prázdného nejnovějšího serialu vrátí null, starší platný serial už nehledá. |

Shodný čas se v těchto řazeních nedořešuje druhým klíčem. Žádný limit sám neznamená časové pokrytí a počet řádků není automaticky počet skutečných podání. V `getByTimeRange` je zahrnuta také přesná horní hranice. Caller připomínek například předává půlnoc následujícího dne; DAO zde nepřepíná na polootevřený interval.

<a id="calc-insulin-local-state"></a>
## Stav dávky a cesta pushe

**Pravidlo `CALC-INSULIN-LOCAL-STATE`.** Vstupy jsou uložený řádek, odeslaný snímek, serverová identita a konkrétní operace. Výstupem je výběr nebo místní stav, nikoli potvrzení fyzického podání. Následující tabulka a větve určují přesné předpoklady, pořadí, nullable identity a meze ochrany. Jde o vlastní technický kontrakt; nový SQL/HTTP ani klinický případ mu připsán není.

| Stav | Běžný význam | Vybere `getPending`? |
|---|---|---|
| `pending` | Nový místní řádek; legacy pending s nenull serverId je v calleru považován za opravu. | Ano, je-li nesmazaný. |
| `pending_update` | Uživatelská oprava čekající na odeslání. | Ano, je-li nesmazaný. |
| `synced` | Caller potvrdil přijetí nebo přišel platný serverový refresh; tombstone může mít stejný stav. | Ne. |
| `rejected` | Nezměněný nesmazaný snímek trvale odmítnutý serverem. | Ne. |
| `deleted` | Lokální tombstone čekající na odeslání smazání. | Ne; vybírá `getPendingDeletes`. |
| `deleted_unresolved` | Tombstone, jehož serverové id se při neúplném dohledání nepodařilo určit. | Ne; zůstává hlášen jako vyžadující pozornost. |

`getPending` vybírá nejvýše 500 nesmazaných `pending/pending_update` podle `createdAtLocal` vzestupně. `SyncService._pushInsulinUpserts` z jeho snímků sestaví HTTP dávku. Množství je v U, čas převádí na UTC ISO, přenáší příznak prostřiku a volitelný odkaz návrhu. `update_existing` vychází z `pending_update` nebo legacy `pending` s nenull `serverId`.

Po odpovědi caller ověřuje generaci účtu, součet accepted/duplicate/rejected a indexy odmítnutých položek. Opravy čekají, pokud není potvrzená `mutation_ack_version==1`. Trvalé odmítnutí vede k `markRejectedIfUnchanged`, `dose_deleted` k `markDeletedFromServerIfPending`; ostatní přijetí vede k `markSyncedIfUnchanged`. Tyto síťové podmínky nejsou implementovány uvnitř DAO.

### Přesný rozsah obsahového ACK

`_stejnyObsah` není porovnáním celého řádku. Podmínky jsou:

1. stejné `localUuid` a stejný `syncStatus` jako snímek;
2. současné `isDeleted=false`;
3. stejné `amount`, `insulinType`, `timestamp` a `isPrime`.

Neporovnávají se místní časy, `userId`, `serverId`, název, podtyp, poznámka, zdroj, serial pera ani oba odkazy na jídlo a návrh. Změna pouze neporovnávaného pole tudíž není tímto ACK guardem chráněna. To je hranice nízké metody; neznamená to samo, že běžný caller dovoluje všechny takové změny za letu HTTP.

`markSyncedIfUnchanged` deklaruje transakci. První UPDATE se shodným obsahem nastaví `synced` a nynější čas. Jen pokud změnil řádek, druhý UPDATE pro stejné UUID a `serverId IS NULL OR serverId=0` doplní kladné id snímku, jinak 0. Kladné id doplněné mezitím pullem tento druhý guard nepřepíše. Návrat je počet z prvního UPDATE; neobsahuje počty dalších zápisů.

`markRejectedIfUnchanged` používá tentýž guard a nastaví `rejected`. Řádek se nesmaže a zůstává vstupem všech čtení, která jeho stav nevylučují. Následující uživatelská oprava přes `updateDoseFields` jej opět zařadí jako `pending_update`.

Odlišná je metoda `markDeletedFromServerIfPending`: porovnává pouze UUID a očekávaný status. Komentář o „téže opravě“ nesmí být vykládán jako porovnání obsahu. Dvě po sobě jdoucí změny se stejným `pending_update` tento guard od sebe nerozliší. Jde o staticky doloženou podmínku; skutečný souběžný incident ani SQL reprodukce zde nejsou doloženy.

Starší `markSynced` nemá obsahový guard vůbec. Přímý caller této konkrétní DAO metody v nynějším vlastním `mobile/lib` nalezen nebyl. Názvy stejného znění v CGM či provozním logu nejsou její callery. Přítomnost tohoto helperu proto nelze vydávat za nynější způsob potvrzování inzulinového pushe.

### Připárování serverové identity

`updateServerId` nejprve přepne na `synced` jen řádek s daným UUID, stavem `pending` a **původním serverId NULL**. Potom pro UUID zapíše serverId a čas. Oba kroky jsou v transakci v tomto pořadí. `pending_update`, `deleted`, `rejected` i legacy `pending+0` si proto touto metodou ponechají svůj status; serverová identita se jim přesto může navázat.

`updateTypeFields` a `refreshClinicalFieldsFromServer` mají naopak přímo v SQL podmínku `syncStatus=synced`. Chrání tak opravu, která přejde na `pending_update` mezi kontrolou calleru a zápisem. Nullable hodnoty předané jako `Value(null)` pole vymažou, nejde o `Value.absent`. Klinický refresh navíc nastavuje `isDeleted=false`, takže může znovu zviditelnit synced řádek podle živé serverové změny.

## Oprava a prostřik

`updateDoseFields` zapisuje množství, typ, čas a prostřik, přidá `pending_update` a nový čas změny. Název, podtyp, poznámku a identitu přitom nemění. Číselné a časové kontroly ve formuláři vlastní `ulozitOpravuDavky`; samotný DAO je neprovádí a nefiltruje `isDeleted`. Nemá obecný verzovací guard otevřeného editoru. Návrat `Future<void>` nerozlišuje nula nalezených řádků od dokončeného UPDATE s nalezeným řádkem.

`setIsPrimeByPenRule` má dvě větve v transakci se společným zachyceným `now`:

- Nesmazané `pending` se `serverId NULL` změní pouze prostřik a čas. První push tedy pošle nový řádek už s příznakem.
- Ostatní nesmazané řádky změní prostřik a čas a nastaví `pending_update`. `serverId=0` patří do této druhé větve.

Smazané řádky zůstanou beze změny a výsledek je 0. Callerem je skutečné automatické označení i jeho vrácení. Vlastní heuristiku dvojice a uživatelská nastavení tato DAO metoda nerozhoduje. Současný kalkulátor IOB prostřiky vynechává při výpočtu; nelze tvrdit, že všechny DAO výběry prostřiky univerzálně vyřazují. Samostatný `setIsPrime` zapisuje vždy `pending_update` a nemá filtr smazání, ale přímý caller v prohledaném mobilním kódu nalezen nebyl.

`nastavitNavrhNoveDavce` má jiné podmínky: shodný idempotencyKey, nesmazaný řádek, `pending`, `serverId NULL` a dosavadní `bolusSuggestionId NULL`. Neověřuje rychlý typ, prostřik, časové okno nebo platnost návrhu. Tyto podmínky volí `priraditKorekciPoSkenu` a jeho výběr kandidáta. Při výsledku 0 caller zaznamená chybějící link, spotřebuje token a dál zkouší hlásit skutečné podání; samotný návrat DAO není potvrzením těchto dalších úkonů.

## Lokální a serverové smazání

`markDeletedLocally` ponechá klíče a nastaví `isDeleted=true`, `deleted`, nový čas. Přehledová, intervalová, IOB a jídelní čtení jej díky svým filtrům nevrátí. Identitní lookup jej nadále vrátí; věta „všechna čtení filtrují smazání“ by tedy nebyla pravdivá.

Push smazání bere nejvýše 500 `isDeleted=true/status=deleted`, od nejstaršího `updatedAtLocal`. Caller buď zná kladný serverId, nebo jej hledá podle deduplikačního klíče. Po 200/204/404 nebo úplně prošlém seznamu bez aktivní dávky volá `finalizeDeleted`. Neúplné dohledání bez id vede k `markDeleteUnresolved`; síťové selhání ponechá čekání. `finalizeDeleted` i `markDeleteUnresolved` mají v SQL guard, že řádek stále nese čekající tombstone.

Serverový change feed je odlišná cesta. `markDeletedByServerId` nastaví tombstone a `synced` všem shodným serverovým identitám bez ohledu na lokální pending stav. Pokud změnil 0 a feed poskytl neprázdný klíč, caller použije `markDeletedByIdempotencyKey`, který zároveň naváže serverId. Klíče zůstávají a další replay může najít dávku rovnou podle serverId. Z toho plyne idempotentní výsledný stav, nikoli neměnný `updatedAtLocal` nebo důkaz přesného počtu fyzických podání.

`countNeodeslatelne` načítá celé řádky ve stavech `rejected/deleted_unresolved` a vrací jejich počet. `watchPocetNeodeslatelnych` provádí agregované COUNT nad stejnou množinou. Ani jedna metoda nepřidává datumový či isDeleted filtr. Výsledek používá sync hlášení a ikona pozornosti, ne dávkový výpočet.

`countByPenSerial` a `deleteByPenSerial` zahrnují i tombstony. Druhá metoda provádí fyzické DELETE bez serverového smazání a bez úklidu fronty záměrů. Nynější caller je debug cleanup chráněný `kDebugMode` a potvrzovacím dialogem; samotná DAO metoda tento build guard nemá. Po fyzickém smazání zmizí deduplikační klíč a pozdější pull může serverovou kopii opět vložit.

<a id="calc-insulin-meal-link-intent"></a>
## Ruční vazba dávky k jídlu

**Pravidlo `CALC-INSULIN-MEAL-LINK-INTENT`.** Vstupem je dávka, místní UUID cíle, případné serverové ID a frontový řádek. Výstupem je trvalý záměr, průběžný stav nebo uzavření konkrétní položky. Následující operace popisují poslední volbu, mez opakování, atomické a neatomické hranice i chybějící identitu. Ověření je zdrojové, bez nového běhu SQL, transportu nebo klinického posouzení.

Vazba má samostatný trvalý záměr v existující `sync_queue`, nikoli nový stav dávky:

| Pole nebo konstanta | Obsah |
|---|---|
| `frontaVazbaDavky` / entity_type | `insulin_link` |
| entity_local_uuid | místní UUID dávky |
| `zamerPrefixPriradit` / operation | `link:<místní UUID výskytu jídla>` |
| `zamerOdparovat` / operation | `unlink` |
| attempts při novém insertu | tabulkový default 0 |
| mez odmítnutí | `SyncQueueDao.maxSyncAttempts=8` |

`ulozitZamerVazby` v transakci smaže všechny staré záměry tohoto typu a UUID, vloží čerstvý záměr a nastaví místní `mealEventId` na předané serverové id nebo null. Poslední volba nahrazuje i starší odmítnutí. U jídla bez serverId může být místní odkaz null a přesto jde o **čekající přiřazení**, protože fronta nese místní UUID cíle.

`getZameryVazby` vrací i odmítnuté. Push si zvlášť vybere `attempts<8`, ověří existující nesmazanou dávku, kladné id dávky a serverové id cílového jídla a poté odešle PATCH. Přechodné a trvalé chyby rozlišuje `SyncService` a `SyncQueueDao`, nikoli enum stavu. Doložené přečtení této cesty neznamená, že HTTP nebo retry skutečně proběhly.

`watchZameryVazby` mapuje každé UUID dávky na `StavZameruVazby`. Odmítnutí má přednost při `attempts>=8`; jinak rozlišuje prefix link a ostatní operace. Parser `jidloZeZameru` nevaliduje UUID: `link:` vrátí prázdný text a každá neznámá operace bez prefixu se interpretuje jako odpárování. Běžná zapisovací cesta vytváří známé operace. Schéma fronty nemá UNIQUE typu a UUID; pokud by existovalo více řádků, mapování vyhraje posledním prvkem vrácené sady bez určeného pořadí.

`maZamerVazby` chrání místní odkaz před pullem jen pro `attempts<8`. Odmítnutý záměr zůstává v historii vidět, ale serverová vazba už může vyhrát. Kontrola `maZamerVazby` a následný `updateMealEventId` v calleru nejsou společná transakce ani vlastní guard v UPDATE.

`uzavritZamerVazby` v transakci smaže konkrétní `queueId`. Pokud už neexistuje, vrací false a vazbu nepřepisuje; novější nahrazující záměr má jiné id. Pokud existuje, zapíše předané serverové id jídla podle UUID dávky a vrací true. Neporovnává entityType nebo příslušnost queueId k dávce a nekontroluje počet aktualizovaných dávek. Tyto identity musí caller předat konzistentně; true není důkazem existence cílového řádku dávky.

## Okno pro místní IOB

`oknoIob(hoursBack:null)` čte `IobCalculator.oknoMin`: maximum DIA aktivních parametrů, nejméně 300 minut. Explicitní `hoursBack` převádí přímo na Duration; i 0 nebo záporné číslo tedy obchází toto minimum. Formulář inzulinu používá vědomě širší `hoursBack:720` pro nalezení posledního podtypu.

Všechny tři IOB dotazy zachytí `since=DateTime.now().toUtc()-oknoIob(...)`, vybírají nesmazané a řadí DESC. Nemají horní časovou mez, typový ani prostřikový filtr. `getUnsyncedRecentForIob` přidává `syncStatus != synced`, což zahrnuje také rejected a jiné případné nesynced texty.

To není totožné se vstupem, který se matematicky započítá. Přečtený `IobCalculator.calculateIobPresne` vynechá `isPrime`, ne-rapid a záporné stáří dávky. Kalkulačka zároveň používá seznamy pro počet, nejnovější timestamp a fingerprint; samotné vypuštění budoucí dávky z matematického součtu proto nelze zobecnit na všechna metadata ledgeru.

`watchRecentForIob` zachytí mez při vytvoření proudu a sám ji neposouvá. `DashboardBloc` má doložený zvláštní pětiminutový přepočet přes `getRecentForIob` a po `IobCalculator.zmenaParametru` obnoví odběr. Odebíraná tabulka nemusí změnou času sama vydat novou hodnotu. Uzavření blocu ruší odběr i časovač.

## Chyby, souběh a meze důkazu

DAO nemá vlastní catch, síťový retry, účetní generaci nebo obecnou recovery vrstvu. Chyba DB či mapování se předává Future/Stream cestou; null lookup a prázdný seznam jsou platné výsledky, nikoli univerzální náhrada výjimky. `count` fallback null→0 je pouze výslovný výraz nad agregací.

Pět zde deklarovaných transakcí pokrývá ACK plus id, připojení id, pravidlo prostřiku, nahrazení záměru a jeho uzavření. Zdrojový přezkum nedokládá skutečný commit/rollback, izolaci běžícího enginu, šifrování databáze nebo migraci zařízení. Časovou přesnost SQLite zde také neověřoval nový SQL případ. Původní ID a přesné UTF-16 offsets se vztahují k otisku v pracovní evidenci; změna zdroje vyžaduje znovu posoudit dotčené významy.

Poslední změna tohoto DAO v přečtené historii je commit `6a39bd2…` ze 7. října 2026, který přidal přiřazení návrhu nové dávce. Předchozí změna 2. října přešla z pevného pětihodinového výběru na aktivní maximum DIA. Oba časy autora a committera jsou v evidenci odlišně pojmenované; shodná hodnota není důkazem nasazení. Při uzávěrce přípravného bloku byl dotčený zdroj čistý proti Git HEAD; tato věta neoznačuje celé pracovní repo za čisté nebo sestavené vydání.
