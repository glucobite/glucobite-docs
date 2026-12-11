# Reference místního katalogu léčby hypoglykémie

[Technický kontrakt](../../technika/katalog-lecby-hypo.md) · [Evidence gramáže](../../medicina/zachranne-sacharidy.md)

34 individuálních karet pokrývá celé dva vlastní moduly: službu 27 a API7;2třídy,2konstruktory,26metod a4callbacky. Původní ID, názvy, druhy a inventární signatury jsou zachované v JSON. Zde se čte prototyp bez doccomments a anotací; nejde o změnu zdroje. Pole/konstanty bez samostatného inventárního ID jsou vysvětlené u vlastní třídy.

Ověření je source-only: celé zdroje a přesné regiony návazností byly staticky přečteny. Žádný parser, aplikace, test, HTTP, prefs nebo SQL nebyl spuštěn. Text neslibuje klinickou vhodnost ani univerzální doručení či izolaci všech souběhů.

<a id="symbol-4c6d240a61d55680"></a>

## `RescueCatalogService`

**ID:** `SYMBOL-4c6d240a61d55680` · **Druh:** `class` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:38–458` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
class RescueCatalogService
```

**Účel:** Spravuje místní paměť/prefs katalogu léčby, předvyplněné návrhy a odložené upsert/delete požadavky.

**Vstupy:** API klient a optional AccountScope; pět globálních prefs klíčů items/suggestions/owner/dirty/pending_deletes; lokální generace, revize a dva inFlight příznaky.

**Výstup:** Seznamy RescueItem, výchozí/byKey výběr a Future výsledky save/delete/refresh/push/clear.

**Postup:** Paměť čte bez sítě; save normalizuje a označí dirty; push nejdřív odesílá tombstony, potom neprázdný seznam; refresh nejdřív zkusí push a při nedirty přebírá server. Změna generace při vybraných vstupech zahodí paměť a čas čerstvosti.

**Vedlejší účinky:** SharedPreferences, HTTP přes API klienta a debug log; nepřistupuje k DAO záznamů léčby.

**Chyby a meze:** Není univerzální fail-open/transakční záruka: řada helperů chyby pohltí a bool zápisů ignoruje. Generační kontroly jsou jen na konkrétních místech; save/delete a await návraty paměti nejsou atomické. Owner je fail-open při neznámém/chybějícím účtu. Katalogová gramáž není klinické schválení.

**Volající a návaznosti:** DI injection.dart registruje jednu instanci se sdíleným Dio/AccountScope; nastavení a průvodce editují; rescue_dialog čte. AccountSwitchCleanup odstraňuje klicePrefs.

**Čas a souběh:** Interval 6h je paměťová brzda refresh, ne klinická expirace. Generace AccountScope platí jen v jednom isolate; flags/revize jsou per instance, bez obecného mutexu nebo CancelToken.

<a id="symbol-34db32b3345ea1e5"></a>

## `RescueCatalogService.new`

**ID:** `SYMBOL-34db32b3345ea1e5` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:39–43` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
RescueCatalogService({
    required RescueItemsApiClient api,
    AccountScope? accountScope,
  })  : _api = api,
        _accountScope = accountScope
```

**Účel:** Připojí API a případný účetní scope k nové instanci katalogu.

**Vstupy:** Required RescueItemsApiClient api; AccountScope? accountScope defaultnull.

**Výstup:** Nová služba s uloženými final závislostmi a výchozím stavem polí.

**Postup:** Inicializační seznam přiřadí _api/_accountScope; inicializace _memGenerace čte statickou aktuální generaci, revize 0/flagsfalse/paměťnull.

**Vedlejší účinky:** Pouze konstrukce, bez prefs nebo HTTP.

**Chyby a meze:** Bez scope _ownsCache vrací true; konstruktor neověřuje autentizaci Dio ani nezavádí automatický background refresh.

**Volající a návaznosti:** mobile/lib/injection.dart:678–686 s apiClient.dio a accountScope.

**Čas a souběh:** Zachytí počáteční generaci, nikoli vlastníka prefs nebo globální účetní zámek.

<a id="symbol-83ad3cabbbd9be6d"></a>

## `RescueCatalogService._hlidejGeneraci`

**ID:** `SYMBOL-83ad3cabbbd9be6d` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:95–104` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
void _hlidejGeneraci()
```

**Účel:** Zneplatní místní paměť a čas čerstvosti při jiné generaci účtu/session.

**Vstupy:** Statické AccountScope.currentGeneration a _memGenerace instance.

**Výstup:** void; při shodě no-op, při změně memItems/memSuggestions/lastRefresh=null a nová memGenerace.

**Postup:** Porovná dvě int generace a synchronně přepíše uvedená pole.

**Vedlejší účinky:** Mění pouze paměť služby, žádné prefs/HTTP.

**Chyby a meze:** Neruší in-flight requesty, nečistí dirty/deletes, neresetuje revizi ani push/refresh flags. Kontrola na začátku nezaručuje stejné podmínky po dalších awaitech.

**Volající a návaznosti:** items, suggestions, save a refresh.

**Čas a souběh:** Synchronní invalidace v jednom isolate; nejde o notifikovaný listener nebo generační guard každého zápisu.

<a id="symbol-e7dd065e0803b86b"></a>

## `RescueCatalogService.items`

**ID:** `SYMBOL-e7dd065e0803b86b` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:107–113` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<List<RescueItem>> items()
```

**Účel:** Vrací místní uživatelský katalog bez síťového požadavku.

**Vstupy:** Mem cache nebo prefs pod rescue_catalog_items; účetní scope pro _readList.

**Výstup:** Future<List\<RescueItem>> z paměti nebo dekódované cache.

**Postup:** Nejprve _hlidejGeneraci; nenull memItems vrátí přímo. Jinak await _readList a výsledek uloží do memItems.

**Vedlejší účinky:** Případné prefs čtení/úklid cizí cache v callee, žádný HTTP.

**Chyby a meze:** Vrací původní mutovatelný list, ne defensive copy. Po await _readList nemá další generační guard; souběžné čtení/clear/přepnutí není atomické. _readList chyby převede na prázdný seznam.

**Volající a návaznosti:** defaultItem/byKey, push, nastavení, průvodce a dialog léčby.

**Čas a souběh:** Paměť nemá vlastní TTL;6h brzda se týká explicitního refresh. Paralelní cache čtení se neslučují.

<a id="symbol-c929d90943ad0450"></a>

## `RescueCatalogService.suggestions`

**ID:** `SYMBOL-c929d90943ad0450` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:115–124` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<List<RescueItem>> suggestions()
```

**Účel:** Vrací serverové návrhy katalogových položek z místní cache.

**Vstupy:** MemSuggestions nebo prefs rescue_catalog_suggestions.

**Výstup:** Future<List\<RescueItem>>, prázdný při neexistující/nepoužitelné cache.

**Postup:** _hlidejGeneraci; nenull paměť vrátí, jinak await _readList a přiřadí. Nepřidává vestavěné výchozí položky ani nevolá server.

**Vedlejší účinky:** Prefs čtení v callee, bez sítě.

**Chyby a meze:** Prázdno samo nedokazuje, že server nebyl kontaktován: může vzniknout i chybou/nesprávným JSON. Vrací list přímo; po await není nová kontrola generace.

**Volající a návaznosti:** Nastavení a průvodce potlačují návrhy s itemKey již přítomným v uživatelském katalogu.

**Čas a souběh:** Odpovídá poslední místní kopii; neověřuje čerstvost návrhů při každém volání.

<a id="symbol-5b0ab880d9c104ca"></a>

## `RescueCatalogService.defaultItem`

**ID:** `SYMBOL-5b0ab880d9c104ca` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:126–135` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<RescueItem?> defaultItem()
```

**Účel:** Vybere předvolbu položky pro nový záznam léčby.

**Vstupy:** Seznam z await items().

**Výstup:** První isDefault položka; jinak list.first; null pouze pro prázdný list.

**Postup:** Prázdný seznam ukončí; průchod pořadím vrátí první příznak; fallbackprvní. Žádné sortování.

**Vedlejší účinky:** Případné cache čtení v items, jinak bez změn.

**Chyby a meze:** Nevaliduje gramáž, key ani clinical suitability, více defaultů neopravuje. Platí pořadí aktuálního seznamu.

**Volající a návaznosti:** rescue_dialog._loadCatalog:203 pro preselected.

**Čas a souběh:** Asynchronní výběr ze snímku seznamu, bez zámku proti pozdějším editacím.

<a id="symbol-99f03bb6af914ab1"></a>

## `RescueCatalogService.byKey`

**ID:** `SYMBOL-99f03bb6af914ab1` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:137–144` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<RescueItem?> byKey(String? itemKey)
```

**Účel:** Vyhledá první katalogovou položku podle přesného stabilního itemKey.

**Vstupy:** String? itemKey, místní items.

**Výstup:** Future<RescueItem?>; null pro null/prázdný nebo nenalezený klíč.

**Postup:** Null/isEmpty guard; lineární průchod await items() a přímé == porovnání.

**Vedlejší účinky:** Případné prefs čtení přes items; bez sítě.

**Chyby a meze:** Netrimuje ani nemění case, neřeší duplicitní klíče; vrátí první shodu. Nehledá historické záznamy léčby ani serverové id.

**Volající a návaznosti:** Veřejný katalogový helper bez nalezené přímé aktivní invokace v mobile/lib. Přesné hledání byKey našlo tuto deklaraci a nesouvisející lokální proměnné, jiné volání této metody nikoli.

**Čas a souběh:** Výsledek odpovídá aktuálnímu seznamu, bez atomické vazby na pozdější zápis.

<a id="symbol-2715ef1b4b6b39a3"></a>

## `RescueCatalogService.save`

**ID:** `SYMBOL-2715ef1b4b6b39a3` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:147–158` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> save(List<RescueItem> newItems)
```

**Účel:** Přijme celou místní sadu katalogu a následně se pokusí o serverový upsert.

**Vstupy:** List\<RescueItem> newItems v požadovaném pořadí.

**Výstup:** Future\<void>, paměť normalizované sady a pokus o cache/owner/dirty/push.

**Postup:** _hlidejGeneraci; _normalize; zvýší revizi, nastaví memItems; postupně await _writeList, _setOwner, _setDirty(true), pushIfDirty.

**Vedlejší účinky:** Mění paměť/prefs a může spustit DELETE/PUT v push.

**Chyby a meze:** Prefs helpery chyby pohltí: dokončené save nezaručuje trvalé uložení. Nahrazení seznamu ani save([]) nevytváří tombstony chybějících serverových položek; k mazání slouží delete. Mezi awaity není generační snapshot/CAS.

**Volající a návaznosti:** Nastavení _persist:79 a průvodce _addOrEdit:118.

**Čas a souběh:** Revize chrání pozdější dirty reset jen při korektně zachycené změně; není transakce celé operace.

<a id="symbol-b95d88ac12c99821"></a>

## `RescueCatalogService.delete`

**ID:** `SYMBOL-b95d88ac12c99821` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:160–171` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> delete(String itemKey)
```

**Účel:** Odstraní klíč z místního katalogu a zařadí explicitní serverový DELETE.

**Vstupy:** String itemKey, seznam z items().

**Výstup:** Future\<void>; nová mem/cache sada a pokus o tombstone push.

**Postup:** Vyfiltruje všechny položky se shodným klíčem, zvýší revizi a normalizuje zbytek; zapíše cache, zařadí pendingDelete a volá pushIfDirty.

**Vedlejší účinky:** Prefs a HTTP DELETE v callee; tento kód neaktualizuje záznamy léčby.

**Chyby a meze:** Samo nezapisuje owner ani dirty=true. Selhání queue helperu se pohltí a vzdálená položka může zůstat. Null není povolený typ, prázdný klíč zde ale neodmítá. Není ochrana celé operace před přepnutím účtu.

**Volající a návaznosti:** Nastavení _delete:134 po potvrzení dialogu. Server DELETE 307–329 soft-maže jen katalogový řádek svého uživatele.

**Čas a souběh:** Místní odstranění předchází síťovému pokusu; další retry závisí na zachované pendingDeletes cache.

<a id="symbol-5390bf6bc1e94c47"></a>

## `RescueCatalogService.delete.@where:1`

**ID:** `SYMBOL-5390bf6bc1e94c47` · **Druh:** `callback` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:163–163` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
(i)
```

**Role callbacku:** `rescue.catalog.filterDeletedKey`.

**Účel:** Vybere katalogové položky s odlišným klíčem pro místní odstranění.

**Vstupy:** RescueItem i a uzavřený itemKey.

**Výstup:** bool i.itemKey!=itemKey.

**Postup:** Přímé nerovná se; where následně materializuje seznam.

**Vedlejší účinky:** Žádné IO ani změna položky.

**Chyby a meze:** Nefiltruje klinická data a nesestavuje serverový tombstone; odstraní všechny přesně shodné klíče, bez trimu.

**Volající a návaznosti:** delete přes List.where.

**Čas a souběh:** Synchronní callback během jednoho průchodu seznamem.

<a id="symbol-55fdda6ceb5028be"></a>

## `RescueCatalogService.refresh`

**ID:** `SYMBOL-55fdda6ceb5028be` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:174–235` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<bool> refresh({bool force = false})
```

**Účel:** Pokusí se o push lokálních změn a pak o načtení serverového katalogu/návrhů.

**Vstupy:** force=false; flags,lastRefresh,AccountScope generace; API GET.

**Výstup:** Future\<bool>: false při brzdě/chybě/změně generace, true po přijetí dat nebo při zachovaném dirty katalogu po stažení návrhů.

**Postup:** Po invalidaci paměti odmítne další refresh i s force; bez force brzdí rozdíl now−lastRefresh<6h. Nastaví inFlight a zachytí g. V try await pushIfDirty a GET; guardg; dekóduje obě řady; nastaví lastRefresh/memSuggestions a cache. Dirty=>true bez přepisu items. Jinak guardg, normalizuje/zapíše items, test seam, guardg s úklidem, _setOwner atrue. Catch false; finally reset flagu.

**Vedlejší účinky:** HTTP, prefs/paměť, případné push/delete a debug seam.

**Chyby a meze:** Bool neznamená přesné porovnání obsahové změny ani trvalý zápis: lastRefresh je už nastaven před některými pozdějšími kroky a helpery IO chyby pohltí. Dirty fallback _isDirty=false při chybě může povolit přepis. Nejde o atomickou ochranu všech awaitů účtu.

**Volající a návaznosti:** Nastavení/průvodce force:true; dialog unawaited běžný refresh. V současném kódu repozitáře (N5, [nevydáno](../../zmeny/vydani.md#run5-nenasazeno)) dialog volá refresh z [`_obnovZeServeru`](dialog-lecby-hypo.md#symbol-9859f7e4fe6ff815) s `force` rovným prázdné cache a výsledek `true` bere jako odpověď serveru.

**Čas a souběh:** 6h je technická paměťová brzda; záporný rozdíl hodin také brzdí. force neobchází inFlight. Guardy neruší request a finally doběhne i po návratu.

<a id="symbol-cc6b79edd35b6954"></a>

## `RescueCatalogService._zahodZapisPoPrepnuti`

**ID:** `SYMBOL-cc6b79edd35b6954` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:242–252` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> _zahodZapisPoPrepnuti()
```

**Účel:** Pokusí se odstranit právě zapsanou items cache po zjištěné změně generace refresh.

**Vstupy:** Prefs dirty flag a items klíč.

**Výstup:** Future\<void>, případný výmaz items.

**Postup:** V try nejprve await _isDirty; pokudtrue návrat. Jinak získá prefs a remove(_itemsKey); catch jen loguje.

**Vedlejší účinky:** Jeden možný prefs výmaz.

**Chyby a meze:** Nemaže suggestions/owner/deletes a nepřezkoumá vlastníka právě mazaného seznamu. _isDirty při chybě vracífalse, remove bool se ignoruje; nejde o úplnou rollback transakci.

**Volající a návaznosti:** refresh po post-write generační neshodě na 223–225.

**Čas a souběh:** Asynchronní úklid bez dalšího generačního guardu nebo CAS po await.

<a id="symbol-01bffa72c60994c2"></a>

## `RescueCatalogService.pushIfDirty`

**ID:** `SYMBOL-01bffa72c60994c2` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:254–273` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> pushIfDirty()
```

**Účel:** Serializuje push pokusy v jedné instanci a zachytí požadavek opakovat nejnovější stav.

**Vstupy:** _pushInFlight/_pushZnovu a výsledek _pushJednou.

**Výstup:** Future\<void>; při již běžícím push nastaví rerun a ihned se vrátí.

**Postup:** První volání nastaví inFlight; do-loop maže rerun a awaituje _pushJednou, opakuje jen když ok&&rerun. Finally uvolní flag.

**Vedlejší účinky:** HTTP/prefs přes callee; mění paměťové flags.

**Chyby a meze:** Souběžné volání nečeká na dokončení existujícího push. False pokus smyčku ukončí i s nově požadovaným rerun; pozdější externí trigger musí zkusit znovu. Bez globálního/isolate mutexu.

**Volající a návaznosti:** save, delete a refresh.

**Čas a souběh:** Serializace je per-instance; opakované úpravy mohou vyvolat více průchodů, pevný počet/retry interval není.

<a id="symbol-023a50ef613f182d"></a>

## `RescueCatalogService._pushJednou`

**ID:** `SYMBOL-023a50ef613f182d` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:275–313` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<bool> _pushJednou()
```

**Účel:** Provede jeden pokus o explicitní deletions a případný upsert dirty katalogu.

**Vstupy:** Aktuální generaceg, owner, pendingDeletes, dirty, revize a items.

**Výstup:** Future\<bool>: false po odchycené výjimce; true i pro cizí cache, nedirty, prázdný katalog nebo změnu generace.

**Postup:** V try ověří owner; cizí=>clearLocal atrue. Postupně DELETE každého klíče, guardg a dequeue. Nedirty=>true. Zachytí revizi, await items; neprázdný list=>PUT map. Guardg; shodná revize=>dirtyfalse, jiná=>reruntrue. Catchfalse.

**Vedlejší účinky:** HTTP DELETE/PUT, cache/dequeue/dirty změny a logy.

**Chyby a meze:** PUT odpověď ignoruje, serverem očištěné hodnoty nepřebírá. Prázdný list PUT přeskočí a může shodit dirty; neodstraní vzdálené opomenuté položky. Owner/prefs helpery mají fail-open/fallback. Guardy nejsou atomické s následujícími awaity, není CancelToken.

**Volající a návaznosti:** pushIfDirty v řízené smyčce.

**Čas a souběh:** DELETE předchází PUT. Revize chrání pouze dirty reset při místních save/delete; přímá mutace vráceného listu revizi nezvýší.

<a id="symbol-ecf62c542512c59e"></a>

## `RescueCatalogService._pushJednou.@map:1`

**ID:** `SYMBOL-ecf62c542512c59e` · **Druh:** `callback` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:297–297` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
(i)
```

**Role callbacku:** `rescue.catalog.serializePushItem`.

**Účel:** Převede položku na mapu pro API PUT.

**Vstupy:** RescueItem i z aktuálního místního seznamu.

**Výstup:** Map<String,dynamic> z i.toJson().

**Postup:** Přímé delegování toJson, rodič materializuje seznam.

**Vedlejší účinky:** Pouze mapování; HTTP provede putAll.

**Chyby a meze:** Nevaliduje meze/finite a nepřebírá serverovou normalizaci. Chyba se může zachytit až v _pushJednou.

**Volající a návaznosti:** _pushJednou při list.isNotEmpty.

**Čas a souběh:** Synchronní callback při přípravě jedné PUT sady.

<a id="symbol-b6dc040b70cd03f2"></a>

## `RescueCatalogService.clearLocal`

**ID:** `SYMBOL-b6dc040b70cd03f2` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:315–329` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> clearLocal()
```

**Účel:** Zahodí paměťové katalogy a pokusí se smazat všech pět prefs klíčů.

**Vstupy:** Statická klicePrefs a currentGeneration.

**Výstup:** Future\<void>; memItems/memSuggestions/lastRefresh=null a memGenerace aktuální.

**Postup:** Paměť nastaví před try; pak získá prefs a sekvenčně remove každého klíče; catch loguje.

**Vedlejší účinky:** Výmazy místní cache/owner/dirty/deletes; bez HTTP.

**Chyby a meze:** Neruší in-flight refresh/push a neresetuje revizi nebo jejich flags. Částečný nebo neúspěšný výmaz je možný; bool remove se ignoruje. Není smazání serverového katalogu.

**Volající a návaznosti:** _readList a _pushJednou při prokazatelně cizím owner; veřejný logout/switch helper. AccountSwitchCleanup může klíče odstraňovat samostatně bez instance.

**Čas a souběh:** Mění generation snapshot, ale nedává bariéru proti pozdějšímu návratu již běžící async operace.

<a id="symbol-98d0e331e0d68ca1"></a>

## `RescueCatalogService._normalize`

**ID:** `SYMBOL-98d0e331e0d68ca1` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:332–344` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
static List<RescueItem> _normalize(List<RescueItem> input)
```

**Účel:** Vytvoří nové pořadí a ponechá nejvýše první výchozí položku v příchozím seznamu.

**Vstupy:** List\<RescueItem> input v jeho skutečném pořadí.

**Výstup:** Nový list kopií, sortOrder=0..n−1, nanejvýš jeden isDefault.

**Postup:** Průchod indexem; keepDefault=item.isDefault&&!seenDefault; první true nastaví seenDefault; copyWith s výsledkem a indexem.

**Vedlejší účinky:** Jen nové hodnoty v paměti.

**Chyby a meze:** Nesortuje podle starého sortOrder, nededuplikuje itemKey a nevaliduje gramy/maximální počet. Komentář stejné jako server není přesný pro více defaultů: server 260–277 vybírá POSLEDNÍ incoming default, mobil PRVNÍ. Konkrétní settings editor v rescue_items_page._edit před save ostatní defaulty odznačí; wizard rescue_step._addOrEdit toto explicitně nedělá a spoléhá na službu.

**Volající a návaznosti:** save, delete a refresh uživatelských items; suggestions se tímto helperem nenormalizují.

**Čas a souběh:** Čistý synchronní průchod; pořadí je technický kontrakt, nikoli klinické pořadí léčby.

<a id="symbol-b7e91b0ae08def08"></a>

## `RescueCatalogService._readList`

**ID:** `SYMBOL-b7e91b0ae08def08` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:346–368` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<List<RescueItem>> _readList(String key)
```

**Účel:** Načte jeden katalogový seznam z prefs s kontrolou vlastníka a dekódováním entity.

**Vstupy:** String key; _ownsCache, JSON prefs a RescueItem.fromJson.

**Výstup:** Future<List\<RescueItem>>; prázdný při cizím owner, chybějícím/neplatném top-level seznamu nebo jakékoli zachycené výjimce.

**Postup:** V try cizíowner=>clearLocal a[]; jinak getString, jsonDecode, List guard. Non-Map členy přeskočí; Map<String,dynamic>.from a fromJson; nenull položky přidá.

**Vedlejší účinky:** Prefs čtení a případný výmaz celé místní cache.

**Chyby a meze:** Chyba jednoho mapového řádku může shodit celý seznam na[]; nejde o per-row catch. Bez reload a bez pozdější generace. Null/chybné typy uvnitř entity mohou vyhodit.

**Volající a návaznosti:** items a suggestions při cache miss; suggestions jsou uloženy běžným toJson tvarem s item_key.

**Čas a souběh:** Asynchronní cache čtení bez síťového čekání; účetní rozhodnutí a načtení JSON nejsou jeden snímek.

<a id="symbol-94d7daafd2f07eee"></a>

## `RescueCatalogService._writeList`

**ID:** `SYMBOL-94d7daafd2f07eee` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:370–380` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> _writeList(String key, List<RescueItem> list)
```

**Účel:** Zakóduje katalogové hodnoty do jednoho prefs JSON řetězce.

**Vstupy:** key a List\<RescueItem>.

**Výstup:** Future\<void>, pokus o setString.

**Postup:** V try získá prefs, list.map(toJson).toList, jsonEncode a await setString; catch loguje.

**Vedlejší účinky:** Prefs zápis; žádný HTTP.

**Chyby a meze:** Nefinite nebo jiné neenkódovatelné hodnoty mohou encoding shodit; chyba je pohlcena. Bool výsledku se neověřuje, takže dokončení není důkaz durability.

**Volající a návaznosti:** save/delete a refresh pro items/suggestions.

**Čas a souběh:** Bez reload, owner guardu, revize nebo atomické vazby k ostatním prefs klíčům.

<a id="symbol-d6af748d4ffa4487"></a>

## `RescueCatalogService._writeList.@map:1`

**ID:** `SYMBOL-d6af748d4ffa4487` · **Druh:** `callback` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:375–375` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
(i)
```

**Role callbacku:** `rescue.catalog.serializeCacheItem`.

**Účel:** Převede jednu položku do běžného cache JSON tvaru.

**Vstupy:** RescueItem i.

**Výstup:** Map z i.toJson().

**Postup:** Pouhé delegování na entitu.

**Vedlejší účinky:** Žádné IO v callbacku; parent teprve kóduje a zapisuje.

**Chyby a meze:** Nevaliduje obsah a netvoří návrhový key tvar; toJson používá item_key.

**Volající a návaznosti:** _writeList uvnitř jsonEncode.

**Čas a souběh:** Synchronní callback při jednom ukládání seznamu.

<a id="symbol-ed2d944a033bb0d1"></a>

## `RescueCatalogService._isDirty`

**ID:** `SYMBOL-ed2d944a033bb0d1` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:382–389` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<bool> _isDirty()
```

**Účel:** Přečte příznak nedoručené místní změny katalogu.

**Vstupy:** Prefs rescue_catalog_dirty.

**Výstup:** Future\<bool>, chybí=>false; výjimka=>false.

**Postup:** V try getInstance/getBool??false; catchfalse.

**Vedlejší účinky:** Prefs čtení.

**Chyby a meze:** Chyba čtení se nerozliší od čistého stavu. Není to konzervativní dirty fallback a může ovlivnit rozhodnutí přijmout server či neprovést PUT.

**Volající a návaznosti:** refresh, _zahodZapisPoPrepnuti a _pushJednou.

**Čas a souběh:** Nedělá reload; hodnota není CAS svázaná s revizí nebo vlastníkem.

<a id="symbol-dd96fe4275045d57"></a>

## `RescueCatalogService._setDirty`

**ID:** `SYMBOL-dd96fe4275045d57` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:391–398` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> _setDirty(bool value)
```

**Účel:** Pokusí se uložit bool příznak místní nedoručené změny.

**Vstupy:** bool value.

**Výstup:** Future\<void>, bez potvrzení bool výsledku.

**Postup:** getInstance a await setBool v try; catch loguje.

**Vedlejší účinky:** Prefs zápis.

**Chyby a meze:** Pohlcená chyba znamená, že caller nemá potvrzeno označení ani odstranění dirty. Nezvyšuje revizi sám.

**Volající a návaznosti:** save(true), _pushJednou(false) při shodě revize.

**Čas a souběh:** Asynchronní jediný klíč; guard revize je v calleru před await, nikoli atomický zápis.

<a id="symbol-0a4d4a76d9ca0f4c"></a>

## `RescueCatalogService._readPendingDeletes`

**ID:** `SYMBOL-0a4d4a76d9ca0f4c` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:400–407` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<List<String>> _readPendingDeletes()
```

**Účel:** Přečte lokální seznam klíčů čekajících na serverový DELETE.

**Vstupy:** Prefs rescue_catalog_pending_deletes.

**Výstup:** Future<List\<String>>; chybí/chyba=>prázdný seznam.

**Postup:** getStringList??[] v try, catch[].

**Vedlejší účinky:** Prefs čtení.

**Chyby a meze:** Neváže každý klíč na vlastníka/revizi, neověřuje obsah klíčů a neodlišuje chybu od žádné práce. Owner guard je v nadřazeném push.

**Volající a návaznosti:** _pushJednou před dirty/PUT větví.

**Čas a souběh:** Bez reload nebo transakce s pozdějším dequeue.

<a id="symbol-81695fad0231df5d"></a>

## `RescueCatalogService._queuePendingDelete`

**ID:** `SYMBOL-81695fad0231df5d` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:409–418` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> _queuePendingDelete(String itemKey)
```

**Účel:** Zařadí jeden klíč do prefs fronty explicitních mazání bez duplicit přes contains.

**Vstupy:** String itemKey.

**Výstup:** Future\<void>; pokus o stringList zápis.

**Postup:** Načte dosavadní list nebo[], přidá klíč pokud chybí, uloží celý list.

**Vedlejší účinky:** Prefs read/modify/write.

**Chyby a meze:** Netrimuje/nekontroluje prázdný klíč, nezapisuje owner ani dirty. Catchpohltí i chybu listu/zápisu; souběžné read-modify-write se mohou přepsat.

**Volající a návaznosti:** delete po místním odstranění položky.

**Čas a souběh:** Bez reload, locku či generačního guardu kolem read a setStringList.

<a id="symbol-120469ce863feb64"></a>

## `RescueCatalogService._dequeuePendingDelete`

**ID:** `SYMBOL-120469ce863feb64` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:420–429` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> _dequeuePendingDelete(String itemKey)
```

**Účel:** Pokusí se odstranit potvrzený klíč z místní fronty mazání.

**Vstupy:** String itemKey.

**Výstup:** Future\<void>; pokus o zápis zbývajícího listu.

**Postup:** Načte list nebo[], list.remove(itemKey), uloží celý list; catch loguje.

**Vedlejší účinky:** Prefs read/modify/write.

**Chyby a meze:** remove odstraní první shodu; poškozené duplicity nezaručeně odstraní všechny. Neúspěšný zápis se pohlcuje, takže serverový DELETE se může později opakovat. Bez atomické vazby k HTTP odpovědi.

**Volající a návaznosti:** _pushJednou po úspěšném DELETE a generačním guardu.

**Čas a souběh:** Bez reload/locku; stav mohl během sítě změnit jiný caller.

<a id="symbol-9cbc6f72fa1351fa"></a>

## `RescueCatalogService._ownsCache`

**ID:** `SYMBOL-9cbc6f72fa1351fa` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:431–446` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<bool> _ownsCache()
```

**Účel:** Rozhodne, zda známý vlastník cache souhlasí se známým uloženým účtem.

**Vstupy:** Optional _accountScope a prefs owner_user_id; getStoredAccountUserId.

**Výstup:** Future\<bool>; false jen při obou známých nerovných ID; všechny neznámé větve/chyba=>true.

**Postup:** Bez scope true; currentnull true; ownernull true (adopce); jinak owner==current; catch true.

**Vedlejší účinky:** Prefs čtení prostřednictvím scope i přímo, log při chybě.

**Chyby a meze:** Je záměrně fail-open, nikoli důkaz identity/autorizace při chybě či chybějícím owner. Nevyžaduje aktivní login a nedělá reload; scope čte poslední uložený účet.

**Volající a návaznosti:** _readList a _pushJednou.

**Čas a souběh:** Žádné vázání celé následné operace ke stejné generaci; AccountScope čítač je per isolate.

<a id="symbol-6740d79462b82027"></a>

## `RescueCatalogService._setOwner`

**ID:** `SYMBOL-6740d79462b82027` · **Druh:** `method` · **Zdroj:** `mobile/lib/core/services/rescue_catalog_service.dart:448–457` · **SHA256:** `7b018109fba1d6cb8cffa0c508167a73ef13fdfda3ef1e2da6884d126077fb2d`.

```dart
Future<void> _setOwner()
```

**Účel:** Pokusí se označit cache právě uloženým account user ID.

**Vstupy:** Optional AccountScope.getStoredAccountUserId a owner prefs klíč.

**Výstup:** Future\<void>; currentnull=>no-op.

**Postup:** Získá current přes nullable scope, při nenull získá prefs a setInt; catch loguje.

**Vedlejší účinky:** Prefs owner zápis.

**Chyby a meze:** Neoznačí data při chybějícím scope/current, bool výsledek ignoruje. ID je čtené během operace, není zachycené spolu se zdrojovým seznamem ani chráněné následným generačním CAS.

**Volající a návaznosti:** save a úspěšná items větev refresh.

**Čas a souběh:** Mezi čtením účtu a zápisem owner jsou awaity; nejde o atomickou účetní značku všech klíčů.

<a id="symbol-cd14c591658e1a01"></a>

## `RescueItemsApiClient`

**ID:** `SYMBOL-cd14c591658e1a01` · **Druh:** `class` · **Zdroj:** `mobile/lib/data/remote/rescue_items_api_client.dart:9–54` · **SHA256:** `36a794415df9ea6943c8ddadd4b4f27d5f864c07808c7657e55d29b5a1315e1e`.

```dart
class RescueItemsApiClient
```

**Účel:** Poskytuje úzké REST operace pro katalog položek léčby bez entity mapování.

**Vstupy:** Injected Dio, fixní path /api/v1/rescue/items; položkové JSON mapy a itemKey.

**Výstup:** GET record items/suggestions, PUT seznam map, DELETE void.

**Postup:** Metody delegují HTTP a pomocný _rows; typování/gramáž/normalizace patří službě/entitě/serveru.

**Vedlejší účinky:** HTTP přes předané Dio.

**Chyby a meze:** Nemá vlastní catch, retry, timeout, AccountScope/CancelToken ani validaci gramáže. JWT/user scope nelze dokázat tímto wrapperem samotným; skutečné DI předává sdílené apiClient.dio a backend predikáty používají current_user.id.

**Volající a návaznosti:** RescueCatalogService; DI injection.dart:678–686.

**Čas a souběh:** Asynchronní HTTP podle nastavení dodaného Dio; jednotlivé requesty nejsou zde spojeny transakcí.

<a id="symbol-34a9fed1c49ea0df"></a>

## `RescueItemsApiClient.new`

**ID:** `SYMBOL-34a9fed1c49ea0df` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/data/remote/rescue_items_api_client.dart:10–10` · **SHA256:** `36a794415df9ea6943c8ddadd4b4f27d5f864c07808c7657e55d29b5a1315e1e`.

```dart
RescueItemsApiClient({required this.dio})
```

**Účel:** Uloží poskytnuté Dio pro katalogové HTTP operace.

**Vstupy:** Required Dio dio.

**Výstup:** Nový RescueItemsApiClient s final dio.

**Postup:** Přímé přiřazení this.dio.

**Vedlejší účinky:** Pouze konstrukce bez HTTP.

**Chyby a meze:** Neověřuje base URL/interceptory/timeouty/účet a nepřidává je samo.

**Volající a návaznosti:** injection.dart:678 používá apiClient.dio.

**Čas a souběh:** Synchronní reference sdíleného klienta, bez generačního snapshotu.

<a id="symbol-13f1510f4eb38b43"></a>

## `RescueItemsApiClient.list`

**ID:** `SYMBOL-13f1510f4eb38b43` · **Druh:** `method` · **Zdroj:** `mobile/lib/data/remote/rescue_items_api_client.dart:16–30` · **SHA256:** `36a794415df9ea6943c8ddadd4b4f27d5f864c07808c7657e55d29b5a1315e1e`.

```dart
Future<({List<Map<String, dynamic>> items, List<Map<String, dynamic>> suggestions})>
      list()
```

**Účel:** Stáhne obě katalogové řady a částečně přizpůsobí tvar odpovědi.

**Vstupy:** Bez argumentů; GET fixnípath.

**Výstup:** Future record dvou List<Map<String,dynamic>> items/suggestions.

**Postup:** await dio.get\<dynamic>; data non-Map=>oba const[]. Pro Map použije _rows na jednotlivé klíče.

**Vedlejší účinky:** HTTP GET a alokace map/listů.

**Chyby a meze:** HTTP/typová chyba z _rows není zde odchycena. Nesprávný top-level tvar se tiše mění na prázdné seznamy, nikoli potvrzený prázdný serverový katalog. Neparsuje RescueItem.

**Volající a návaznosti:** RescueCatalogService.refresh uvnitř try/catch.

**Čas a souběh:** Žádný vlastní timeout/čerstvost/generační guard; ten má služba po await.

<a id="symbol-1f71006cbb487297"></a>

## `RescueItemsApiClient.putAll`

**ID:** `SYMBOL-1f71006cbb487297` · **Druh:** `method` · **Zdroj:** `mobile/lib/data/remote/rescue_items_api_client.dart:32–39` · **SHA256:** `36a794415df9ea6943c8ddadd4b4f27d5f864c07808c7657e55d29b5a1315e1e`.

```dart
Future<List<Map<String, dynamic>>> putAll(
    List<Map<String, dynamic>> items,
  )
```

**Účel:** Odešle položky jako upsert sadu a přečte seznam map serverové odpovědi.

**Vstupy:** List<Map<String,dynamic>> items, pole payload items.

**Výstup:** Future<List<Map<String,dynamic>>> z _rows(response.data).

**Postup:** dio.put\<dynamic>(_path,data:{items:items}); návrat _rows. Zde neprovádí výběr defaultu ani deduplikaci.

**Vedlejší účinky:** HTTP PUT.

**Chyby a meze:** Název All není replace/delete kontrakt: backend 241–299 upsertuje přijaté klíče, opomenuté nemaže. Wrapper to sám nevynucuje ani negarantuje idempotenci. Chyby propadnou; služba návrat ignoruje.

**Volající a návaznosti:** RescueCatalogService._pushJednou jen pro list.isNotEmpty.

**Čas a souběh:** Bez vlastní verze/CAS, timeoutu nebo generačního guardu kolem requestu.

<a id="symbol-1a5f508c80c37108"></a>

## `RescueItemsApiClient.delete`

**ID:** `SYMBOL-1a5f508c80c37108` · **Druh:** `method` · **Zdroj:** `mobile/lib/data/remote/rescue_items_api_client.dart:41–45` · **SHA256:** `36a794415df9ea6943c8ddadd4b4f27d5f864c07808c7657e55d29b5a1315e1e`.

```dart
Future<void> delete(String itemKey)
```

**Účel:** Odešle explicitní DELETE katalogového klíče.

**Vstupy:** String itemKey.

**Výstup:** Future\<void> po dokončení dio.delete.

**Postup:** Připojí Uri.encodeComponent(itemKey) k fixnípath; awaituje delete\<dynamic>; odpověď nepřevádí.

**Vedlejší účinky:** HTTP DELETE; backend 307–329 soft-maže nalezený katalogový řádek daného uživatele.

**Chyby a meze:** Wrapper klíč nevaliduje a chybu neodchytí. Fyzické odstranění, přepis historické léčby nebo úspěšné potvrzení serverového no-op nelze dovozovat jen z této metody; predikáty jsou v serveru.

**Volající a návaznosti:** _pushJednou pro každý pending klíč, pak guardgenerace/dequeue.

**Čas a souběh:** Bez vlastního retry/CancelToken; pořadí a opakování řídí služba.

<a id="symbol-4c91095cc5539544"></a>

## `RescueItemsApiClient._rows`

**ID:** `SYMBOL-4c91095cc5539544` · **Druh:** `method` · **Zdroj:** `mobile/lib/data/remote/rescue_items_api_client.dart:47–53` · **SHA256:** `36a794415df9ea6943c8ddadd4b4f27d5f864c07808c7657e55d29b5a1315e1e`.

```dart
static List<Map<String, dynamic>> _rows(dynamic data)
```

**Účel:** Převede pouze mapové členy top-level seznamu na string-key mapy.

**Vstupy:** dynamic data z HTTP odpovědi.

**Výstup:** Const prázdný list pro non-List; jinak nový list Map<String,dynamic>.

**Postup:** List guard; whereType\<Map>(), map(Map<String,dynamic>.from), toList().

**Vedlejší účinky:** Pouze transformace dat v paměti.

**Chyby a meze:** Non-Map členy ignoruje; mapa s nekompatibilními klíči může při kopii vyhodit type error. Nevaliduje item_key, gramáž ani serverové schéma.

**Volající a návaznosti:** list pro items/suggestions a putAll pro response.data.

**Čas a souběh:** Synchronní helper bez účtového, časového nebo síťového stavu.

<a id="symbol-f7fe06022ec56ff5"></a>

## `RescueItemsApiClient._rows.@map:1`

**ID:** `SYMBOL-f7fe06022ec56ff5` · **Druh:** `callback` · **Zdroj:** `mobile/lib/data/remote/rescue_items_api_client.dart:51–51` · **SHA256:** `36a794415df9ea6943c8ddadd4b4f27d5f864c07808c7657e55d29b5a1315e1e`.

```dart
(e)
```

**Role callbacku:** `rescue.catalog.copyResponseMap`.

**Účel:** Vytvoří string-key kopii jednoho mapového řádku HTTP odpovědi.

**Vstupy:** Map e po whereType\<Map>().

**Výstup:** Map<String,dynamic>.from(e).

**Postup:** Přímý konstruktor typované mapy, bez dalšího fallbacku.

**Vedlejší účinky:** Pouze nová mapa.

**Chyby a meze:** whereType\<Map> negarantuje string klíče; type chyba může propadnout _rows/list/putAll. Neprovádí RescueItem.fromJson.

**Volající a návaznosti:** _rows map callback.

**Čas a souběh:** Synchronní callback při materializaci jedné odpovědi.
