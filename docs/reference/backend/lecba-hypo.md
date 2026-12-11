# Reference serverové evidence léčby hypo

[Reference](../README.md) · [Technický popis](../../technika/lecba-hypo-server.md) · [API](../../api/operace/rescue.md)

Všech 26 definic routeru včetně vstupních modelů a jejich validátorů. Ověření obsahuje 91 syntetických kontrol původního kódu nad paměťovou SQLite. Nenahrazuje HTTP, souběh PostgreSQL, mobilní průchod ani klinickou validaci.

## Modul `backend/routers/rescue.py`

<a id="symbol-d810356c51f4e99e"></a>
### `_po_zmene_zachrany`

**ID:** `SYMBOL-d810356c51f4e99e` · **Umístění:** `backend/routers/rescue.py:71`

```python
_po_zmene_zachrany(user_id: int, casy: list) -> None
```

Po potvrzení změny oznámí navazujícím přepočtům dotčené časy.

**Vstupy, výsledek, účinky a meze:** user_id a seznam časů předá synchronně plánovači recalc_invalidation.naplanuj_po_zmene_zachrany. Nečeká na výsledek přepočtu ISF ani jídel. Import nebo plánování při běžné výjimce zachytí a zapíše varování s omezeným textem chyby; potvrzený záznam tím nevrací zpět. Create předá jeden čas, PATCH starý i nový, pokud se liší, DELETE původní. Izolovaný důkaz kontroluje předání a chybu plánovače, nikoli výpočet úloh.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-a19b990b68b46c46"></a>
### `_clean_unit_type`

**ID:** `SYMBOL-a19b990b68b46c46` · **Umístění:** `backend/routers/rescue.py:102`

```python
_clean_unit_type(value: Optional[str]) -> Optional[str]
```

Očistí krátký popisek jednotky před uložením nebo výstupem.

**Vstupy, výsledek, účinky a meze:** String nebo None: odstraní HTML přes sanitize_text, prázdný výsledek vrátí jako None, jinak prvních 20 znaků. Žádný whitelist názvů ani převod počtu na gramy zde není. Ve vstupním modelu záznamu může mít text až 100 znaků; katalog má již limit 20. Popisek se ukládá do historického snímku a report jej ještě samostatně escapuje.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-a5472a999102a54d"></a>
### `RescueItemIn`

**ID:** `SYMBOL-a5472a999102a54d` · **Umístění:** `backend/routers/rescue.py:123`

```python
RescueItemIn(FiniteFloatModel)
```

Vymezí jednu položku osobního katalogu prostředků na léčbu hypo.

**Vstupy, výsledek, účinky a meze:** Povinný item_key má 1–64 znaků a je neprůhledný identifikátor bez ořezání mezer. Name nejvýše 80, unit_label 20 s výchozí ks, grams_per_unit je null nebo konečné číslo >0 až 500 g na jednotku. Carb_type má nejvýše 12 znaků, výchozí other; grams_verified a is_default jsou výchozí False. Sort_order je 0–999, note nejvýše 200 nebo null. Jde o úplné hodnoty jedné upsertované položky: vynechaná pole dostanou default, nejde o částečný PATCH.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-317e67013d32017a"></a>
### `RescueItemIn._norm_carb_type`

**ID:** `SYMBOL-317e67013d32017a` · **Umístění:** `backend/routers/rescue.py:138`

```python
_norm_carb_type(cls, v: str) -> str
```

Převede přijatý typ cukru na podporovanou kategorii.

**Vstupy, výsledek, účinky a meze:** Validátor po základní validaci volá normalize_carb_type a při chybějícím výsledku použije other. Neznámý krátký název tedy nezablokuje katalog; překročená délka nebo nevhodný vstupní typ může být odmítnut již před validátorem. Typ sám nemění přepočítací koeficient gramů.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-928bde3f1e111051"></a>
### `RescueItemsPut`

**ID:** `SYMBOL-928bde3f1e111051` · **Umístění:** `backend/routers/rescue.py:144`

```python
RescueItemsPut(BaseModel)
```

Omezí velikost jedné hromadné úpravy katalogu.

**Vstupy, výsledek, účinky a meze:** Povinné items je pole RescueItemIn s nejvýše 50 položkami, prázdné pole je dovoleno. Nevyžaduje unikátní item_key ani jediný příznak is_default; tyto situace řeší handler. Chybějící položky katalogu se nemažou. Nejde o synchronizační snapshot celého katalogu.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-2d986493f90c26bf"></a>
### `RescueItemResponse`

**ID:** `SYMBOL-2d986493f90c26bf` · **Umístění:** `backend/routers/rescue.py:148`

```python
RescueItemResponse(BaseModel)
```

Vrátí veřejný stav jedné uložené katalogové položky.

**Vstupy, výsledek, účinky a meze:** Obsahuje item_key, name, unit_label, grams_per_unit, carb_type, grams_verified, is_default, sort_order, note a updated_at. Neobsahuje databázové id, user_id ani is_deleted. Nullable gramáž zůstává neznámá; grams_verified je uživatelská značka ověření, nikoli laboratorní doklad. Převod fallbacků z historických řádků provádí _item_to_response.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-f1011e4f055cb954"></a>
### `RescueItemSuggestion`

**ID:** `SYMBOL-f1011e4f055cb954` · **Umístění:** `backend/routers/rescue.py:161`

```python
RescueItemSuggestion(BaseModel)
```

Popíše předvyplněný návrh, který dosud není osobní položkou.

**Vstupy, výsledek, účinky a meze:** Používá key, nikoli item_key, dále name, unit_label, carb_type, grams_per_unit, grams_verified a note. U současných sedmi návrhů je verified vždy False; některé gramáže jsou null, jiné 5. Návrh se vrací vedle katalogu a ukládá se až vlastní akcí uživatele. Model ani seznam nejsou klinickou validací obsahu výrobku.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-0ee8979132ada023"></a>
### `RescueItemsResponse`

**ID:** `SYMBOL-0ee8979132ada023` · **Umístění:** `backend/routers/rescue.py:179`

```python
RescueItemsResponse(BaseModel)
```

Oddělí uložené položky od nabízených předloh.

**Vstupy, výsledek, účinky a meze:** Objekt se dvěma povinnými poli: items je seznam RescueItemResponse, suggestions seznam RescueItemSuggestion. Prázdný osobní katalog může mít stále všech sedm návrhů. Klient je nesmí sloučit tak, že návrh začne považovat za uložený nebo uživatelem ověřený údaj.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-ff26dba9489316db"></a>
### `_item_to_response`

**ID:** `SYMBOL-ff26dba9489316db` · **Umístění:** `backend/routers/rescue.py:184`

```python
_item_to_response(row: UserRescueItem) -> RescueItemResponse
```

Převede katalogový řádek na odpověď se zpětně kompatibilními defaulty.

**Vstupy, výsledek, účinky a meze:** Name bez hodnoty nahradí prázdným textem, unit_label hodnotou ks, carb_type hodnotou other, sort_order nulou. Boolean pole převede přes bool. Gramáž, note a updated_at ponechá. Nic neukládá ani nekontroluje vlastníka; ten musí být zajištěn dotazem volajícího.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-bdeac8c9ac1f623f"></a>
### `list_rescue_items`

**ID:** `SYMBOL-bdeac8c9ac1f623f` · **Umístění:** `backend/routers/rescue.py:213`

```python
list_rescue_items(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> RescueItemsResponse
```

Vrátí aktivní katalog přihlášeného účtu a nezapsané návrhy.

**Vstupy, výsledek, účinky a meze:** SELECT omezuje user_id a is_deleted=False; řadí sort_order, potom item_key. Každý řádek převede _item_to_response a přidá statický seznam sedmi návrhů. Prázdná databázová množina je úspěch, návrhy se při čtení neseedují. Chyby databáze se propouštějí.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-f78f7ea584f9e10b"></a>
### `upsert_rescue_items`

**ID:** `SYMBOL-f78f7ea584f9e10b` · **Umístění:** `backend/routers/rescue.py:241`

```python
upsert_rescue_items(body: RescueItemsPut, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> List[RescueItemResponse]
```

Zapíše dodanou sadu katalogových položek podle klíče účtu.

**Vstupy, výsledek, účinky a meze:** Prázdné items ihned vrátí [] bez dotazu a commitu. Jinak načte i smazané vlastní položky a aktualizuje nebo založí podle item_key. Očistí texty, přiřadí všechna pole vstupního modelu, obnoví is_deleted=False a čas. Poslední klíč označený v požadavku jako default vyhrává; pokud žádný není, dotčené řádky mají False, ostatní původní default zůstává. Ostatní řádky se nikdy nemažou. Duplicitní klíč v těle vede k témuž objektu a odpověď může obsahovat opakovaně jeho konečný stav. Commit je společný, refresh každého dotčeného objektu. Jediný default hlídá algoritmus, nikoli samostatná DB podmínka nebo zámek pro souběžné zápisy.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-4779c53d0cfe93ad"></a>
### `delete_rescue_item`

**ID:** `SYMBOL-4779c53d0cfe93ad` · **Umístění:** `backend/routers/rescue.py:307`

```python
delete_rescue_item(item_key: str=Path(..., min_length=1, max_length=64), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Skryje vlastní položku katalogu bez změny starých záznamů léčby.

**Vstupy, výsledek, účinky a meze:** Klíč v cestě má 1–64 znaků. Dotaz je omezen účtem, zahrnuje i smazané řádky. Chybějící, cizí nebo již smazaná položka znamená 204 bez zápisu. Jinak is_deleted=True, is_default=False, nový updated_at a commit. Historické snímky gramáže se nepřepočítávají. Pozdější PUT stejného klíče může položku obnovit.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-0b4cb07db2fbfcf5"></a>
### `RescueLogRequest`

**ID:** `SYMBOL-0b4cb07db2fbfcf5` · **Umístění:** `backend/routers/rescue.py:337`

```python
RescueLogRequest(FiniteFloatModel)
```

Přijme i neúplný nový záznam léčby.

**Vstupy, výsledek, účinky a meze:** Všechna pole jsou nepovinná a nullable, ale JSON tělo je povinné; {} je platný záznam s časem nyní. Timestamp musí mít časové pásmo. Amount je počet 0–100, carbs_grams přímé gramy 0–999, oboje konečné. Item_key do 64, unit_type do 100, carb_type do 12, note do 200 znaků. Klíč opakování má vlastní normalizaci. Volitelnost neodstraňuje validační chyby příliš dlouhých textů, mezí nebo NaN.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-132cbd03d95de036"></a>
### `RescueLogRequest._norm_idempotency_key`

**ID:** `SYMBOL-132cbd03d95de036` · **Umístění:** `backend/routers/rescue.py:360`

```python
_norm_idempotency_key(cls, v)
```

Rozhodne, zda se má opakované odeslání rozpoznávat.

**Vstupy, výsledek, účinky a meze:** Před validací přijme pouze string, ořízne krajní mezery a zachová 1–100 znaků. Ne-string, prázdný nebo příliš dlouhý klíč vrátí jako None bez chyby. Takový požadavek se pak chová jako nové vytvoření při každém odeslání. Klíč je identita v rámci účtu, nikoli hash obsahu těla.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-9cfce987f5bf2d81"></a>
### `RescueResponse`

**ID:** `SYMBOL-9cfce987f5bf2d81` · **Umístění:** `backend/routers/rescue.py:369`

```python
RescueResponse(BaseModel)
```

Vrátí záznam, původ gramáže a stav synchronizačního opakování.

**Vstupy, výsledek, účinky a meze:** ID, timestamp ISO text, jednotka, počet, gramy, zdroj gramů, odvozený odhad, typ cukru, klíč položky, poznámka, hypo_event_id, paired, idempotency_key, idempotent_replay a is_deleted. Neznámé hodnoty jsou null. Hypo_event_id je příznak 1, nikoli FK konkrétní epizody. Replay může vracet i smazaný záznam. Číselné výstupy nejsou samy klinickým doporučením.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-d114a6e07d88d019"></a>
### `RescueListItem`

**ID:** `SYMBOL-d114a6e07d88d019` · **Umístění:** `backend/routers/rescue.py:399`

```python
RescueListItem(RescueResponse)
```

Použije stejný veřejný kontrakt pro řádek seznamu.

**Vstupy, výsledek, účinky a meze:** Dědí RescueResponse bez nových polí a validátorů. Handler seznamu vytváří instance ze stejného _to_response, takže význam nul, odhadu a logického párování zůstává stejný. Aktivní seznam však smazané řádky filtruje před převodem a replay je False.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-9d4feb5ee4e2cac5"></a>
### `_find_hypo_pairing`

**ID:** `SYMBOL-9d4feb5ee4e2cac5` · **Umístění:** `backend/routers/rescue.py:403`

```python
_find_hypo_pairing(db: AsyncSession, user_id: int, rescue_ts: datetime) -> Optional[int]
```

Při založení hledá blízkou nízkou hodnotu CGM stejného účtu.

**Vstupy, výsledek, účinky a meze:** Od rescue_ts minus tři hodiny do plus 30 minut včetně obou hranic hledá libovolnou GlucoseReading.value <3,9 mmol/l. Dotaz vylučuje smazané řádky (`is_deleted` false, B11-F / K-U3-2, 3. 11. 2026: smazaná chybná ruční hodnota nesmí léčbu spárovat s hypem); filtr kvality nebo zdroje ani pořadí nemá, stačí limit 1. Nalezené číslo znamená návrat 1, absence None. Nevrací ID epizody. Pozdější PATCH času tuto funkci znovu nevolá.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-ef2125c26cd7b54f"></a>
### `_load_item`

**ID:** `SYMBOL-ef2125c26cd7b54f` · **Umístění:** `backend/routers/rescue.py:434`

```python
_load_item(db: AsyncSession, user_id: int, item_key: Optional[str]) -> Optional[UserRescueItem]
```

Načte katalogový podklad pro aktuální nebo opožděný zápis.

**Vstupy, výsledek, účinky a meze:** Prázdný/None klíč vrací None bez dotazu. Jinak SELECT vyžaduje user_id a item_key, ale nefiltruje is_deleted. Smazaná vlastní položka tedy může dodat gramáž záznamu čekajícímu ve frontě; cizí nebo neexistující klíč vrací None. Sám nic neobnovuje.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-e24dc207fa64ebc3"></a>
### `_resolve_carbs`

**ID:** `SYMBOL-e24dc207fa64ebc3` · **Umístění:** `backend/routers/rescue.py:455`

```python
_resolve_carbs(*, item: Optional[UserRescueItem], amount: Optional[float], unit_type: Optional[str], explicit_grams: Optional[float], explicit_carb_type: Optional[str]) -> tuple[Optional[float], Optional[str], Optional[str], Optional[str]]
```

Sestaví gramáž, její původ, typ a jednotku ze vstupů různé důvěry.

**Vstupy, výsledek, účinky a meze:** Vrací čtveřici gramy/zdroj/typ/jednotka. Explicitní gramy včetně nuly mají přednost a round na desetinu dává declared. Jinak položka × počet, zdroj declared při verified nebo catalog. Potom legacy kostky/lzicky z původního argumentu unit_type dávají odhad 5 g/jednotku, nikoli automaticky z katalogového fallback popisku. Bez převodu gramy i zdroj None. Explicitní typ přebíjí katalog, neznámý se normalizuje na other. Helper nekontroluje horní mez součinu; 500 g ×100 může vrátit 50000 g.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-fdf5c524b7488a82"></a>
### `_najit_podle_klice`

**ID:** `SYMBOL-fdf5c524b7488a82` · **Umístění:** `backend/routers/rescue.py:518`

```python
_najit_podle_klice(db: AsyncSession, user_id: int, klic: str) -> Optional[RescueEvent]
```

Najde stávající identitu události i po jejím smazání.

**Vstupy, výsledek, účinky a meze:** SELECT podle user_id a idempotency_key vrací první řádek, nefiltruje is_deleted. Neporovnává tělo požadavku a nic neobnovuje. Používá se před vytvářením a znovu po konfliktu unikátního klíče. Nenalezená identita vrací None.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-e27b275e5c88ad50"></a>
### `_to_response`

**ID:** `SYMBOL-e27b275e5c88ad50` · **Umístění:** `backend/routers/rescue.py:536`

```python
_to_response(event: RescueEvent, paired: bool, *, replay: bool=False) -> RescueResponse
```

Převede databázový snímek na veřejný záznam.

**Vstupy, výsledek, účinky a meze:** Timestamp převede isoformat, Decimal množství a gramů na float jen pokud nejsou None. Odhad určí sdíleným is_estimate; vše jiné než declared včetně neznámého zdroje je odhad. Paired přijímá od volajícího, samo CGM nečte. Replay je keyword s defaultem False a smazání bool z řádku. Neprovádí commit ani výpočet léčebné dávky.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-e2d6b9bb2d68d637"></a>
### `log_rescue`

**ID:** `SYMBOL-e2d6b9bb2d68d637` · **Umístění:** `backend/routers/rescue.py:572`

```python
log_rescue(body: RescueLogRequest, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> RescueResponse
```

Vytvoří záznam léčby nebo vrátí již známou identitu.

**Vstupy, výsledek, účinky a meze:** Nejprve hledá platný klíč u aktuálního účtu. Replay vrátí současný řádek včetně smazání bez porovnání nového těla a bez dalšího commitu či plánování. Jinak očistí texty, načte i smazanou vlastní položku, vypočítá snímek gramů a párování. S klíčem použije SAVEPOINT a flush; IntegrityError vyřeší opětovným lookupem, nalezený řádek vrátí, jinak chybu propustí. Bez klíče běžně add. Commit a refresh předcházejí plánování přepočtů a odpovědi. Log obsahuje metadata včetně jednotky, nikoli amount/carbs_grams. Souběh byl ověřen pouze řízenou náhradou konfliktu, ne živým PostgreSQL závodem.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-73407cc2f60f01cf"></a>
### `list_rescue`

**ID:** `SYMBOL-73407cc2f60f01cf` · **Umístění:** `backend/routers/rescue.py:667`

```python
list_rescue(start_date: Optional[datetime]=Query(None, description='Od data (ISO 8601, UTC)'), end_date: Optional[datetime]=Query(None, description='Do data (ISO 8601, UTC)'), limit: int=Query(1000, ge=1, le=5000, description='Strop počtu vrácených záznamů (nejnovější první)'), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> List[RescueListItem]
```

Vybere aktivní záznamy účtu podle skutečně předaných časových mezí.

**Vstupy, výsledek, účinky a meze:** Start přidá >= start. End přidá <= end; pouze při chybějícím end přidá >= nyní minus 30 dní, a to i když start existuje. Samotný starý start tedy historii nerozšíří za 30 dní, samotný end nemá dolní mez. Bez end není ani horní mez nyní a mohou projít budoucí záznamy. Hranice jsou včetně. Limit 1–5000, výchozí 1000; řazení timestamp sestupně bez druhého klíče nebo cursoru. Smazání se šíří jiným change feedem, ne tímto seznamem.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-f7fee55337a98465"></a>
### `RescueUpdateRequest`

**ID:** `SYMBOL-f7fee55337a98465` · **Umístění:** `backend/routers/rescue.py:713`

```python
RescueUpdateRequest(FiniteFloatModel)
```

Vymezí volitelná pole úpravy existující léčby.

**Vstupy, výsledek, účinky a meze:** Stejné nullable typy, délky a meze jako u RescueLogRequest, bez idempotency_key. Timestamp opět musí být aware. Handler však každé pole posuzuje přes is not None: explicitní null je stejný jako vynechání a nevymaže hodnotu. Prázdný objekt je přijat a přesto aktualizuje čas změny. Nadbytečný klíč není změnou identity.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-a2550ecebc5405ac"></a>
### `update_rescue`

**ID:** `SYMBOL-a2550ecebc5405ac` · **Umístění:** `backend/routers/rescue.py:730`

```python
update_rescue(rescue_id: int, body: RescueUpdateRequest, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> RescueResponse
```

Upraví aktivní vlastní záznam a podle dotčených polí přepočte jeho snímek.

**Vstupy, výsledek, účinky a meze:** Cizí, chybějící nebo smazané ID má 404. Non-null čas, jednotka, počet a poznámka se přiřadí. Gramy se řeší jen při non-null carbs_grams/item_key/amount/carb_type; samotná jednotka nebo poznámka přepočet nespustí. Nový výpočet nedostává staré explicitní gramy, proto změna počtu může declared přepsat katalogem. Neúspěšný výpočet zachová staré gramy/zdroj. Při změně položky se jako jednotka použije dosavadní popisek, pokud klient nový nepošle. Updated_at, commit a refresh proběhnou i pro {}. Plánují se starý a případně nový čas, ale hypo_event_id se nepřepáruje.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

<a id="symbol-fa960df661d3dbb5"></a>
### `delete_rescue`

**ID:** `SYMBOL-fa960df661d3dbb5` · **Umístění:** `backend/routers/rescue.py:812`

```python
delete_rescue(rescue_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Označí existující vlastní záznam jako smazaný pro synchronizaci.

**Vstupy, výsledek, účinky a meze:** ID a účet jsou v dotazu; is_deleted se nefiltruje. Cizí/neexistující ID vrací 404. První smazání nastaví is_deleted=True a updated_at, commitne a naplánuje přepočet původního času. Opakování již smazaného vrátí 204 bez commitu a bez dalšího posunu času, navzdory starší větě v docstringu. Řádek i klíč zůstávají; replay POST jej neobnoví.

**Souvislosti:** [Životní cyklus a návaznosti](../../technika/lecba-hypo-server.md), [gramová doména](../../medicina/zachranne-sacharidy.md), [všech sedm operací API](../../api/operace/rescue.md).

