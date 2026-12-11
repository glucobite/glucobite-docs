# Katalog léčby: místní cache, účet a synchronizace

[Reference 34 deklarací](../reference/mobile/katalog-lecby-hypo.md) · [Gramáž a původ záznamu](../medicina/zachranne-sacharidy.md)

`RescueCatalogService` spravuje vlastní katalog a oddělené návrhy, které načítá `RescueItemsApiClient`. Položka je `RescueItem` s vlastním stabilním itemKey, jednotkovým popiskem a nullable gramáží g/jednotku; její dekodér a gramové helpery mají samostatné karty. Tento modul nepočítá potřebné léčebné množství, bolus ani COB. Jeho vlastní pravidla se týkají místního stavu a HTTP transportu.

## Paměť a pět klíčů

Prefs obsahují `rescue_catalog_items`, `rescue_catalog_suggestions`, `rescue_catalog_owner_user_id`, `rescue_catalog_dirty` a `rescue_catalog_pending_deletes`. Nejsou to záznamy jednotlivých podání léčby. Paměť navíc drží oba seznamy, lastRefresh, generaci, revizi a příznaky refresh/push/rerun. KlicePrefs obsahuje právě všech pět klíčů pro samostatný účetní úklid.

`items` a `suggestions` nejprve zkontrolují generaci a vrátí místní seznam. Nečekají na síť; jejich případné prefs čtení však obsahuje awaity. Vrací samotný list, nikoli jeho neměnnou kopii. Přímá mutace vráceného listu proto může obejít revizi/dirty mechanismus. `defaultItem` vybere první označenou položku, jinak první v pořadí; `byKey` první přesnou shodu bez trim/case normalizace. Ani výchozí příznak nedokládá platnou gramáž.

Šest hodin je pouze brzda opakovaného GET v paměti stejné instance. Po restartu/generační invalidaci je lastRefresh null; čas nepochází ze serverového updated_at a není klinickou expirací položky. `force:true` neobchází již běžící refresh. Zpětný posun hodin může porovnání now−lastRefresh dále brzdit.

## Save, delete a serverový kontrakt

Save nejprve vytvoří nový normalizovaný seznam, zvýší revizi, uloží paměť a postupně zkusí prefs, owner, dirty=true a push. Uspělé `Future<void>` není potvrzení trvalého uložení: vnitřní write helpery chybu logují a bool výsledky prefs zápisů ignorují.

Delete z místního seznamu odstraní všechny shodné itemKey, zvýší revizi, uloží zbytek a zařadí explicitní pendingDelete. Samo nenastaví dirty ani owner. Upsert chybějící položky nemaže; ani save([]) nevytváří serverové tombstony. `_pushJednou` prázdný seznam PUT přeskočí. K odstranění vzdáleného řádku tedy slouží skutečná delete cesta, nikoli pouhé vynechání v nové sadě.

API má pevnou cestu `/api/v1/rescue/items`. GET vrací items/suggestions record, PUT odesílá `{items:[...]}` a očekává top-level seznam map, DELETE připojí `Uri.encodeComponent(itemKey)`. Klient sám nemá catch, retry, nový timeout, cancel token nebo owner guard. Skutečné DI přidává sdílené `apiClient.dio` a AccountScope. Serverové GET/PUT/DELETE predikáty jsou v přečtených funkcích omezené `current_user.id`; wrapper sám tyto predikáty nenahrazuje.

`_rows` přeskočí non-Map členy, ale mapa s nekompatibilními klíči může při `Map<String,dynamic>.from` vyhodit výjimku. Chybný top-level GET/část odpovědi se převádí na prázdné seznamy. Služba dekóduje entity; chyba jednoho mapového řádku cache může zrušit celý načtený seznam na prázdno. To není doklad úmyslně prázdného serverového katalogu.

## Výchozí položka a pořadí

Mobilní `_normalize` prochází skutečné pořadí input, nanejvýš první `isDefault=true` ponechá a sortOrder nastaví na index. Nesortuje podle původního sortOrder, nededuplikuje itemKey a nevaliduje gramy nebo velikost seznamu.

Zdrojový komentář o stejném pravidlu jako server je pro více výchozích klíčů nepřesný: backend při upsertu vybírá poslední incoming default klíč, mobil první. Z obou kódových větví lze bez vykonání odvodit odlišnou volbu při vstupu se dvěma různými výchozími klíči. Nejde o prokázaný produkční incident. Editor v rescue_items_page._edit při označení nové výchozí položky ostatní klíče před save odznačí. Tělo wizard rescue_step._addOrEdit toto explicitně nedělá a spoléhá na normalizaci služby. Z pomocníků to nedělá totožné funkce pro všechny vstupy. Lokální nález se předává bez rezervace globálního FIND ID.

## Push a refresh

PushIfDirty serializuje pokusy jen v jedné instanci. Souběžné volání nastaví rerun a okamžitě se vrátí, nečeká na výsledek předchozího volání. Jeden průchod nejprve ověří známého owner, pak postupně DELETE/dequeue. Teprve potom testuje dirty, zachytí revizi a případně odešle aktuální neprázdný katalog. PUT odpověď neaplikuje; serverem očištěné hodnoty se proto nezavádějí tímto výsledkem do paměti.

Dirty se odstraní jen při stejné revizi jako před přípravou odeslaného seznamu; jiná revize požaduje další průchod. Výjimka ukončí pokus false a smyčka nepokračuje, i když mezitím vznikl rerun požadavek. Další pokus závisí na externím triggeru a skutečně zachovaném místním stavu. Není zde pevný počet retry ani časovač. Čtení dirty při výjimce vrací false a čtení pendingDeletes prázdný seznam, takže chybový stav není konzervativně označený jako čekající práce.

Refresh nejprve zkusí push a potom GET. Po generačním guardu parsuje obě řady, nastaví lastRefresh a návrhy. Pokud dirty trvá, vrátí true bez přijetí serverových items. Jinak normalizuje a zapisuje items, awaituje volitelný test seam a znovu ověří generaci; při neshodě zkusí zahodit právě zapsaný items klíč. Návrhy se mohou obnovit i při zachování místních uživatelských položek. Bool true neznamená obsahový diff ani doklad durable zápisu. Chyba pozdějšího kroku může vrátit false po již provedené částečné změně.

## Účet a meze souběhu

`_hlidejGeneraci` synchronně zahodí oba paměťové seznamy a lastRefresh. Nezruší rozpracovaný request a neresetuje inFlight/rerun/revizi. `_ownsCache` odmítne pouze známý owner odlišný od známého uloženého účtu. Chybějící scope, current nebo owner i výjimka znamenají true; nejde o úplný doklad autentizace nebo izolace při chybě.

Generační guardy refresh/push jsou důležité konkrétní kontroly, ale nejsou společnou transakcí se všemi následnými awaity. Save/delete mají jiný průběh bez zachycení vlastního g po celou operaci; cache-read návrat může doběhnout po změně stavu. `_setOwner` čte účet během svého volání a nemá atomickou vazbu ke zdrojovému seznamu. ClearLocal odstraní paměť a postupně klíče, nikoli běžící async práci. AccountScope generace je statická v jednom isolate; žádná z těchto funkcí sama nedokládá obecnou ochranu libovolného proložení operací nebo všech isolate.

## Skutečné návaznosti a druh ověření

Nastavení i průvodce nejprve čtou cache a pak vynucují refresh. Dialog léčby čte items/defaultItem a refresh spustí bez čekání; při prázdném katalogu volí vlastní legacy nabídku. V současném kódu repozitáře (N5, [nevydáno](../zmeny/vydani.md#run5-nenasazeno)) dialog volá refresh s `force` rovným prázdné cache a po jeho doběhnutí znovu čte items/defaultItem; podmínky výměny nabídky popisuje [technika dialogu](dialog-lecby-hypo.md#n5-obnova-katalogu). Účetní úklid odstraňuje KlicePrefs bez nutnosti získat instanci služby. Přečtené regiony a otisky těchto callerů i celých obou vlastních souborů jsou v pracovní evidenci.

## Stav ověření

Vlastník oblasti:mobil a evidence léčby. Celý vlastní modul a všechny jeho individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Nevykonávala se aplikace,Flutter test,prefs,SQL,HTTP ani zařízení. Popis souběhu je podmíněný rozbor kódu,nikoli potvrzený provozní incident nebo klinické schválení.

<a id="calc-rescue-catalog-state"></a>
## Výchozí položka a stav přenosu katalogu

**ID `CALC-RESCUE-CATALOG-STATE`.** Seznamy a stabilní itemKey, výchozí příznaky, čas poslední obnovy, dirty, fronta smazání, revize a generace účtu. Obnovovací mez je 6 hodin.

Normalizace ponechá první označenou výchozí položku a přepíše pořadí. Obnova respektuje paměťové šestihodinové okno, není-li vynucená. Přenos nejprve řeší explicitní smazání, potom upsert; dirty vyčistí jen při odpovídající revizi. Známý rozdílný vlastník odmítne cache, chybějící údaje a zachycená chyba jsou fail-open.

Dva různé výchozí klíče v raw mobilním vstupu ponechají první; serverový raw vstup vybírá poslední. Mobil před běžným PUT normalizuje, proto to samo nedokazuje rozpor běžného requestu. Statický rozbor, bez nového vykonání.

Meze: Nejde o jednu transakci přes všechna await ani o obecný důkaz izolace účtů. Dokončený Future nezaručuje trvalý prefs zápis nebo přijetí serverem. Historické DAO/Sync důkazy se nepřičítají znovu.
