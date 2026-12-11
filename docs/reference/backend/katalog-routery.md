# Katalog a kategorie: HTTP handlery a pomocníci

[Reference](../README.md) · [Import a export](../../uzivatel/import-katalogu.md) · [Katalog](../../uzivatel/potraviny-a-katalog.md)

Vlastník: backendový katalog. Zdrojová platnost: [dokumentované vydání](../../zmeny/vydani.md). Všechny vlastní symboly uvedených modulů byly přečteny. Níže je významová reference; hranice vykonaného ověření jsou vedeny odděleně, žádný skutečný import do účtu zde neproběhl.


**Platnost dotčených modulů:** `backend/routers/meals.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## backend/routers/meal_categories.py

<a id="symbol-73cc063b3ed78e57"></a>
### _service

Identita `SYMBOL-73cc063b3ed78e57`.

```python
_service(db: AsyncSession=Depends(get_db)) -> MealCategoryService
```

Z požadavkové session vytvoří MealCategoryService.

**Účinky a omezení:** Závislost get_db dodává kontext transakce; konstrukce není vlastní dotaz.

**Návaznosti:** Používá všech 4kategorických operací.

<a id="symbol-bcea6962beff96fd"></a>
### list_categories

Identita `SYMBOL-bcea6962beff96fd`.

```python
list_categories(current_user=Depends(get_current_user), service: MealCategoryService=Depends(_service)) -> list[MealCategoryRead]
```

GET /api/v1/meal-categories/ načte vlastní aktivní kategorie a každou převede na MealCategoryRead.

**Účinky a omezení:** Vrací 200 seznam; služba může u starého prázdného účtu líně vytvořit výchozí kategorie. Bez autentizace 401.

**Návaznosti:** Pro katalogový filtr a formulář; nejde vždy o čistě čtecí databázový průchod.

<a id="symbol-eb3e680747b5786f"></a>
### create_category

Identita `SYMBOL-eb3e680747b5786f`.

```python
create_category(data: MealCategoryCreate, current_user=Depends(get_current_user), service: MealCategoryService=Depends(_service)) -> MealCategoryRead
```

POST vytvoří kategorii z MealCategoryCreate pro current_user.id a vrátí 201model.

**Účinky a omezení:** Aktivní duplicita 409, neaktivní duplicita 409s cestou obnovy; vstupní 422. Commit dělá služba.

**Návaznosti:** Nezakládá jídlo; jméno je unikátní po normalizaci v účtu.

<a id="symbol-074d3cf16db586f3"></a>
### update_category

Identita `SYMBOL-074d3cf16db586f3`.

```python
update_category(category_id: int, data: MealCategoryUpdate, current_user=Depends(get_current_user), service: MealCategoryService=Depends(_service)) -> MealCategoryRead
```

PUT/{category_id} předá model a identitu účtu službě, vrátí 200.

**Účinky a omezení:** 404cizí/chybějící,409jiné stejné jméno,422model. Vlastní neaktivní kategorii lze obnovit.

**Návaznosti:** null je ve službě pro tato pole ignorováno; není obecnou instrukcí k vymazání.

<a id="symbol-14a86f0d579f4ece"></a>
### delete_category

Identita `SYMBOL-14a86f0d579f4ece`.

```python
delete_category(category_id: int, current_user=Depends(get_current_user), service: MealCategoryService=Depends(_service)) -> None
```

DELETE/{category_id} zneaktivní vlastní kategorii a vrátí 204 bez těla.

**Účinky a omezení:** Jídla ani jejich historické snímky nemaže.404chybějící/cizí; již neaktivní lze opakovaně zneaktivnit.

**Návaznosti:** Mazání organizace katalogu, nikoli zdravotní historie.

## backend/routers/meals.py

<a id="symbol-5b1ebffdc6b69c12"></a>
### _service

Identita `SYMBOL-5b1ebffdc6b69c12`.

```python
_service(db: AsyncSession=Depends(get_db)) -> MealService
```

Z get_db vytvoří MealService pro konkrétní požadavek.

**Účinky a omezení:** Bez vlastního SQL; autentizace je samostatná závislost operace.

**Návaznosti:** Sdílený kontext katalogových operací.

<a id="symbol-832682c15307358c"></a>
### get_favorites

Identita `SYMBOL-832682c15307358c`.

```python
get_favorites(current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> list[MealRead]
```

GET/favorites vrátí vlastní aktivní oblíbená jídla jako seznam MealRead.

**Účinky a omezení:** 200 může být prázdný; seznam není stránkovaný. Neoznačuje nic jako oblíbené.

**Návaznosti:** Rychlý výběr podle příznaku, seřazený jménem.

<a id="symbol-78b74083f73a8eee"></a>
### get_recent

Identita `SYMBOL-78b74083f73a8eee`.

```python
get_recent(current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> list[MealRead]
```

GET/recent vrátí nejvýše 8nedávno použitých aktivních katalogových jídel z30dní.

**Účinky a omezení:** Události bez meal_id a neaktivní katalogové položky nejsou výsledkem; detail výběru v repository.

**Návaznosti:** Rychlý výběr odvozený z podání.

<a id="symbol-f9a549b04ec313c8"></a>
### meal_stats

Identita `SYMBOL-f9a549b04ec313c8`.

```python
meal_stats(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> list[dict]
```

GET/stats načte aktivní vlastní jídla a agreguje jejich protokoly: total, successful, evaluated, successful_evaluated a max created_at. Prázdný katalog vrací[]bez dalších 3 dotazů.

**Účinky a omezení:** success_rate=round(successful_evaluated/evaluated,3), bez hodnoceníNone. avg_midi je průměr prvních bolusamount z úspěšných nesdílených protokolů při≥3 vzorcích, zaokrouhlený 1 desetinným místem; confidence low<3,medium 3–4,high≥5. Neprovádí zde runtime škálování porce, nejnovější-protokol filtr ani odlehlost.

**Návaznosti:** Příznak druhého vzestupu je z protokolů a vlastní deklarace, která má přednost včetněfalse; true+detekce→both. last_eaten je datum vytvoření protokolu. Výklad těchto rozdílů patří ke statistikám katalogu, nikoli do záměny za aktivní doporučení dávky.

<a id="symbol-fe7b5115f1160a39"></a>
### search_meals

Identita `SYMBOL-fe7b5115f1160a39`.

```python
search_meals(q: str=Query(min_length=2, description='Hledaný výraz (min 2 znaky)'), current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> list[MealRead]
```

GET/search vyžaduje q s min_length2, nechá službu oříznout a normalizovat text a vrátí seznam MealRead.

**Účinky a omezení:** HTTP příliš krátký vstup může dostat 422 již od Query; po trim kratší→400. Výsledek používá jméno/alias a vlastní aktivní položky.

**Návaznosti:** Bez stránkování; aktuální limit 20a pořadí dle repository.

<a id="symbol-5e4980002101ad18"></a>
### _import_error

Identita `SYMBOL-5e4980002101ad18`.

```python
_import_error(status_code: int, code: str, message: str) -> HTTPException
```

Složí HTTPException s daným stavem a detail mapou error/message.

**Účinky a omezení:** Sám ji nevyvolá; volající použije raise. Jednotný obal může globální handler rozbalit do odpovědi.

**Návaznosti:** Chyby velikosti, JSON a obálky importu.

<a id="symbol-e40339e8b706af4f"></a>
### _read_body_capped

Identita `SYMBOL-e40339e8b706af4f`.

```python
_read_body_capped(request: Request, limit: int) -> bytes
```

Pokud číselný Content-Length přesahuje limit, odmítne před streamem; jinak sbírá stream a kontroluje skutečný počet bajtů.

**Účinky a omezení:** Přesná rovnostlimit projde, překročení→413/payload_too_large. Chybějící, nečíselný nebo podhodnocený header nepřeskočí skutečnou kontrolu. Jeden přijatý chunk se přidá před kontrolou, takže nejde o absolutní záruku velikosti každé mezilehlé alokace.

**Návaznosti:** Importlimit1MiB; původní tělo vykonáno na syntetickém streamu v118kontrolách.

<a id="symbol-b598e66146dd20d2"></a>
### import_meal_catalog

Identita `SYMBOL-b598e66146dd20d2`.

```python
import_meal_catalog(request: Request, dry_run: bool=Query(False, description='Jen vyhodnotit, nic nezapsat.'), fill_empty: list[int]=Query(default=[], description='Indexy položek (od 0), u kterých se u duplicity doplní jen prázdná pole.'), source: Literal['import', 'ai']=Query('import', description='Původ položek: `import` (soubor) nebo `ai` (návrh AI asistenta).'), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> MealImportResponse
```

POST/import: nejprve účetní limit 10požadavků/600s, potom nejvýše 500parametrů fill_empty, bajtový limit, UTF-8/JSON, obálka a služba po položkách. dry_runvýchozífalse. Query source dovoluje pouze import/ai, výchozí import; handler jej předá import_catalog.

**Účinky a omezení:** fill_empty jsou indexy od 0, opakované/hodnoty mimo seznam samy nepřidávají položky. Zpracování těla zde nevyžaduje konkrétní Content-Type. Neplatné JSON/UTF-8/rekurze či obálka 422, bajty 413, četnost 429;200 nese i dílčí odmítnutí.

**Návaznosti:** Statická cesta registrována před/{meal_id}. Ověření náhledu není serverem vyžadovaný předchozí token; vlastní klient může volat skutečný import přímo. AI původ nevzniká přidáním klíče do obálky; ta zůstává přísná a nový klíč odmítne.

<a id="symbol-0347e35090d93c5b"></a>
### export_meal_catalog

Identita `SYMBOL-0347e35090d93c5b`.

```python
export_meal_catalog(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

GET/export načte všechna aktivní vlastní jídla a předá je build_export.

**Účinky a omezení:** 200formátv1; bez fotografií a interních identit, bez vlastní limitace500položek/1MiB. Historické hodnoty zachová i při nesplnění současného importu.

**Návaznosti:** Samostatný přenos katalogových údajů, nikoli záloha celého účtu.

<a id="symbol-88c8fb69bc531dbd"></a>
### list_meals

Identita `SYMBOL-88c8fb69bc531dbd`.

```python
list_meals(page: int=Query(default=1, ge=1), page_size: int=Query(default=20, ge=1, le=100), category_id: Optional[int]=Query(default=None, gt=0), is_favorite: Optional[bool]=Query(default=None), current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> PaginatedResponse[MealRead]
```

GET/ přijímá page≥1, page_size1–100s výchozí 20, volitelné kladné category_id a is_favorite.

**Účinky a omezení:** Načte vlastní aktivní položky, převede na MealRead a sestaví PaginatedResponse s total/page/page_size. Polefalse je platný filtr, nikoli vynechání.

**Návaznosti:** Běžný seznam katalogu; není změnový feed neaktivních záznamů.

<a id="symbol-8bb72500c6456e16"></a>
### create_meal

Identita `SYMBOL-8bb72500c6456e16`.

```python
create_meal(data: MealCreate, current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> MealRead
```

POST/ převezme MealCreate a vrátí 201MealRead služby.

**Účinky a omezení:** 409 duplicitní vlastní key včetně neaktivních; osobní limit nebo schema 422. Stejné jméno s jiným klíčem nemusí být odmítnuto.

**Návaznosti:** Vznik katalogové předlohy; nezapisuje snědení.

<a id="symbol-0249efcc69b984c8"></a>
### get_meal

Identita `SYMBOL-0249efcc69b984c8`.

```python
get_meal(meal_id: int, current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> MealRead
```

GET/{meal_id} vrátí 200 vlastní aktivní katalogovou položku.

**Účinky a omezení:** 404 je společné pro cizí, chybějící a neaktivní; HTTP vrstva sama nevysvětluje možnost obnovy.

**Návaznosti:** Detail katalogu, oddělený od detailu meal_event.

<a id="symbol-75591f5bbde89144"></a>
### update_meal

Identita `SYMBOL-75591f5bbde89144`.

```python
update_meal(meal_id: int, data: MealUpdate, current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> MealRead
```

PUT/{meal_id} nejprve zavolá _potvrdit_ai_puvod, potom MealService.update a vrátí MealRead. Příprava původu sdílí session a commit běžné úpravy.

**Účinky a omezení:** Obnovuje při is_active=true; ostatní změny neaktivního jídla vedou k 404. Source=manual mění jen ai; jiné původy zachová. Přípravný helper vlastní commit neprovádí, výjimku běžné úpravy router nezachytává.

**Návaznosti:** Key a aliases model neupravuje. Vynechaný/null source nic nepotvrzuje. Rozlišení nutričního null zůstává ve službě; syntetické ověření nenahrazuje skutečný SQL rollback.

<a id="symbol-64bc82fbe6dfff61"></a>
### _potvrdit_ai_puvod

Identita `SYMBOL-64bc82fbe6dfff61`.

```python
_potvrdit_ai_puvod(service: MealService, meal_id: int, user_id: int, data: MealUpdate) -> None
```

Připraví výslovné potvrzení AI původu člověkem. Pouze při data.source==manual vyhledá vlastní položku podle ID včetně neaktivní; chybějící položku nebo původ odlišný od ai nechá beze změny.

**Účinky a omezení:** Nastaví meal.source=manual a zapíše do téže session audit meal.ai_confirmed s entity_id a dvojicí old ai/new manual. Necommituje ani neověřuje změnu nutričních hodnot. Výjimka dotazu/auditu se šíří; běžná úprava až poté ověří aktivitu a další pole.

**Návaznosti:** Volá pouze update_meal před MealService.update. Jde o deklaraci úmyslu klienta, ne důkaz lidského posouzení. Neaktivní položku sám neobnoví; další průchod bez is_active=true selže.

<a id="symbol-46e4576dc4e2bff9"></a>
### delete_meal

Identita `SYMBOL-46e4576dc4e2bff9`.

```python
delete_meal(meal_id: int, current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> None
```

DELETE/{meal_id} použije soft-delete služby a vrátí 204.

**Účinky a omezení:** Historie podání zůstává. Neaktivní položka při opakování 404; nejde o obecné idempotentní hard-delete rozhraní.

**Návaznosti:** Obnova přesPUTis_active=true, původní klíč se neuvolňuje.

<a id="symbol-394e0a1721a9dc4d"></a>
### _require_photo_upload_enabled

Identita `SYMBOL-394e0a1721a9dc4d`.

```python
_require_photo_upload_enabled() -> None
```

Zkontroluje společný settings.enable_photo_upload.

**Účinky a omezení:** Při vypnutí 503 se zprávou; jinak bez výsledku. Tato brána platí i pro čtení a odstranění fotografie.

**Návaznosti:** Všechny tři katalogové photoendpointy.

<a id="symbol-a72302479d02daf0"></a>
### upload_catalog_photo

Identita `SYMBOL-a72302479d02daf0`.

```python
upload_catalog_photo(meal_id: int, file: UploadFile=File(...), current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> MealRead
```

POST/{meal_id}/photo: nejprve flag a vlastnictví aktivního jídla, pak omezené čtení 10MiB+1B, neprázdnost a JPEG/PNG/WebP magic.

**Účinky a omezení:** Velikost 413, prázdný/špatný typ 415. Uložení přes asyncio.to_thread; InvalidPhotoError 415, jiné chyby úložiště 503. Teprve pak set_photo_path a commit, jeho pozdější chyba už nemá tento storagecatch.

**Návaznosti:** Klientský název neurčuje cestu. Soubor/DB nejsou atomické; skutečné dekódování, šifrování a disk řeší storage_service.

**Současný text a význam:** Obecná chyba samotného úložiště má stav 503 a text „Fotku se teď nepodařilo uložit, zkuste to později.“ InvalidPhotoError zůstává samostatnou chybou 415; samostatná kontrola magic bytes v katalogové cestě také zůstává. Popisy odpovědí v dekorátoru (OpenAPI) od commitu `ff281cb91` vykají: 404 „Jídlo nenalezeno (nebo není vaše)“ a 503 „Nahrávání fotek je vypnuté / úložiště teď nejde (zkuste znovu)“ (verze backendu 1.56.0, nasazená 18. 11. 2026 z revize `1dae80729`; dřívější backend 1.55.3 z revize `035b7b1a9` tuto změnu neměl); stavové kódy se nemění.

<a id="symbol-cd327f19343f99f1"></a>
### get_catalog_photo

Identita `SYMBOL-cd327f19343f99f1`.

```python
get_catalog_photo(meal_id: int, current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> Response
```

GET/{meal_id}/photo po flagu a vlastnictví vyžaduje photo_path a existující soubor odvozený z user_id/meal_id.

**Účinky a omezení:** Chybějící vazba či soubor 404; čtení/dešifrování běží v threadu, vrací image/webp. Ostatní výjimky této cesty nejsou lokálně mapované na 503.

**Návaznosti:** Nečte libovolnou klientskou cestu ani neposkytuje veřejné ID obrázku bez autentizace. Popis operace v dekorátoru (OpenAPI) od commitu `ff281cb91` vyká („… nebo jídlo není vaše“; verze backendu 1.56.0, nasazená 18. 11. 2026 z revize `1dae80729`; dřívější backend 1.55.3 z revize `035b7b1a9` tuto změnu neměl).

<a id="symbol-abca1a1261dbd74c"></a>
### delete_catalog_photo

Identita `SYMBOL-abca1a1261dbd74c`.

```python
delete_catalog_photo(meal_id: int, current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> None
```

DELETE/{meal_id}/photo ověří flag a vlastnictví, odstraní soubor v threadu, potom nastaví photo_path=None.

**Účinky a omezení:** Vlastní aktivní jídlo bez fotografie je také 204. Výjimka úložiště nebo následné DB změny se zde nezachytává. Jídlo zůstává. Popis odpovědi 404 v dekorátoru (OpenAPI) od commitu `ff281cb91` vyká: „Jídlo nenalezeno (nebo není vaše)“ (je v nasazeném backendu 1.56.0, revize `1dae80729`, nasazeno 18. 11. 2026; dřívější backend 1.55.3 tuto změnu neměl); stavové kódy 204, 401, 404 a 503 se nemění.

**Návaznosti:** Na rozdíl od DELETE jídla jde o odstranění média; dvě vrstvy nejsou společná atomická transakce.

<a id="symbol-59ed7026b70a7246"></a>
### _second_dose_portion_context

Identita `SYMBOL-59ed7026b70a7246`.

```python
_second_dose_portion_context(meal, portions: float | None) -> tuple[float | None, float | None]
```

Bez portions nebo kladné konečné katalogové reference vrátí(None,None). Jinak volá stejný _resolve_portion_multiplier jako kalkulačka s katalogovou jednotkou.

**Účinky a omezení:** Neúspěšný násobitel→oběNone; úspěch→násobitel i reference. Nedosazuje chybějící referenci 1 jako některé větve první dávky.

**Návaznosti:** GET delayed-absorption; neškálovaný údaj se označuje unscaled_no_portion_context.

<a id="symbol-fdd18a097a37f6f6"></a>
### get_meal_delayed_absorption

Identita `SYMBOL-fdd18a097a37f6f6`.

```python
get_meal_delayed_absorption(meal_id: int, portions: Optional[float]=Query(None, gt=0, le=2000, description='Snědené množství v katalogové jednotce jídla.'), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> dict
```

GET/{meal_id}/delayed-absorption po vlastnictví spočte případný kontext portions>0a≤2000 a vyžádá plnou detekci/sladění.

**Účinky a omezení:** Samostatně zkusí TDD; chyba→None, pak pridej_tdd40 doplní informaci o druhé dávce nad 40%TDD. Výjimky samotné detekce zde nejsou potlačeny.

**Návaznosti:** Vrací měření, deklaraci, původ a vysvětlení dostupných dat; není příkazem k podání.

<a id="symbol-3b2bfb2b64b67ee5"></a>
### set_meal_delayed_absorption

Identita `SYMBOL-3b2bfb2b64b67ee5`.

```python
set_meal_delayed_absorption(meal_id: int, data: SecondRiseDeclarationUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user), service: MealService=Depends(_service)) -> dict
```

PUT stejné cesty po vlastnictví řešíNoneodvoláním celé deklarace ireviewstopy a novou detekcí; jinak načte zvlášť měření, připraví deklarovaný čas a původ.

**Účinky a omezení:** True se stejným naměřeným časem uloží source=detected, ostatní deklarované. acknowledge uloží review_key a čas; bez něj reviewmaže. Commit před vrácením reconcile; odvolání může mít následnou chybu detekce už po uloženém zrušení.

**Návaznosti:** PUT nepřebírá portions a neprochází GETdoplněnímTDD40. Výstupy GET/PUTproto nemají totožný kontext škálování a volitelných informací.


## Doplnění U5-1

[Původ AI a potvrzení člověkem](../../technika/zmeny-u5-katalog.md): tři změněné moduly byly porovnány se starým snímkem a aktuálním commitem. Rozdíl má 41/41 izolovaných kontrol; starší výsledky výše zůstávají dokladem dřívějšího běhu.
