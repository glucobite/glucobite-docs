# Katalog a kategorie: ukládání a dotazy

[Reference](../README.md) · [Import a export](../../uzivatel/import-katalogu.md) · [Katalog](../../uzivatel/potraviny-a-katalog.md)

Vlastník: backendový katalog. Zdrojový stav: snímek 9. října 2026; backend 1.37.9. Všechny vlastní symboly uvedených modulů byly přečteny. Níže je významová reference; hranice vykonaného ověření jsou vedeny odděleně, žádný skutečný import do účtu zde neproběhl.

## backend/repositories/meal_category_repo.py

<a id="symbol-9a6a5c1c4b3133e8"></a>
### MealCategoryRepository

Identita `SYMBOL-9a6a5c1c4b3133e8`.

```python
MealCategoryRepository()
```

Soustřeďuje SQL kategorií a základní ORM zápisy; každé čtení filtruje user_id.

**Účinky a omezení:** Repository samo neřeší HTTP, sanitizaci, duplicity ani commit; potvrzení drží služba.

**Návaznosti:** Kategorie a líný bootstrap účtu.

<a id="symbol-da9a6a0f6a695c34"></a>
### MealCategoryRepository.__init__

Identita `SYMBOL-da9a6a0f6a695c34`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží předanou session pro další operace.

**Účinky a omezení:** Bez okamžitého SQL.

**Návaznosti:** Vytváří ji MealCategoryService a také MealService pro snímek kategorie.

<a id="symbol-9decce2822f12844"></a>
### MealCategoryRepository.list_active

Identita `SYMBOL-9decce2822f12844`.

```python
list_active(self, user_id: int) -> list[MealCategory]
```

Vybere kategorie účtu s is_active přesněTrue a řadí sort_order,name.

**Účinky a omezení:** Vrací celý seznam bez stránkování; neaktivní zůstávají skryté.

**Návaznosti:** Seznam kategorií, případně druhé čtení po bootstrapu.

<a id="symbol-52360ed3a90de002"></a>
### MealCategoryRepository.get_by_id

Identita `SYMBOL-52360ed3a90de002`.

```python
get_by_id(self, category_id: int, user_id: int) -> Optional[MealCategory]
```

Vybere category_id a user_id, bez filtru is_active.

**Účinky a omezení:** Vrací jediný řádek neboNone; případná vícečetnost by se neignorovala.

**Návaznosti:** Obnova/úprava/mazání kategorií i ověření kategorie při zápisu jídla.

<a id="symbol-5111fe606af2a9f8"></a>
### MealCategoryRepository.get_by_name_normalized

Identita `SYMBOL-5111fe606af2a9f8`.

```python
get_by_name_normalized(self, name_normalized: str, user_id: int) -> Optional[MealCategory]
```

Hledá přesný normalizovaný název v účtu bez filtru aktivity.

**Účinky a omezení:** Vrací řádek neboNone, díky tomu lze rozlišit aktivní duplicitu a požadavek obnovy.

**Návaznosti:** Služba musí předat normalizaci; repository text sám nemění.

<a id="symbol-b5804224cba7c591"></a>
### MealCategoryRepository.create

Identita `SYMBOL-b5804224cba7c591`.

```python
create(self, user_id: int, name: str, name_normalized: str, color: Optional[str]=None, icon: Optional[str]=None, sort_order: int=0) -> MealCategory
```

Vytvoří MealCategory s uživatelem, názvem/normalizací, barvou, ikonou a pořadím; přidá do session.

**Účinky a omezení:** flush a refresh zpřístupní databázové hodnoty, ale nejde ocommit. Chyby omezení se předávají volajícímu.

**Návaznosti:** Výchozí sort_order0; vstup a duplicity zajišťuje služba.

<a id="symbol-bd6428ac2b5ba121"></a>
### MealCategoryRepository.update

Identita `SYMBOL-bd6428ac2b5ba121`.

```python
update(self, category: MealCategory, **fields) -> MealCategory
```

Přiřadí každé předané kwargs na daný ORM objekt, pak flush a refresh.

**Účinky a omezení:** Nemá seznam povolených polí ani kontrolu účtu uvnitř; spoléhá na předchozí výběr a sestavení fields službou. Bez commitu.

**Návaznosti:** Včetně is_active=true pro obnovu.

<a id="symbol-4b919bdc7970f020"></a>
### MealCategoryRepository.soft_delete

Identita `SYMBOL-4b919bdc7970f020`.

```python
soft_delete(self, category: MealCategory) -> None
```

Na předaném objektu nastaví is_active=False a flushne.

**Účinky a omezení:** Nevymaže řádek, jídla ani jejich snímky, necommitne.

**Návaznosti:** Služba předem ověřuje účet a následně potvrzuje transakci.

## backend/repositories/meal_repo.py

<a id="symbol-47eb10b55c30e27a"></a>
### MealRepository

Identita `SYMBOL-47eb10b55c30e27a`.

```python
MealRepository()
```

SQL katalogu Meal a aliasů, včetně seznamů, hledání a základních zápisů.

**Účinky a omezení:** Čtení účtu je povinností konkrétního dotazu; mutátory pracují s již ověřeným objektem. Commit drží služba/import.

**Návaznosti:** Katalog, import/export a historie jídel využívají odlišné čtecí metody.

<a id="symbol-298965108a4db074"></a>
### MealRepository.__init__

Identita `SYMBOL-298965108a4db074`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží session.

**Účinky a omezení:** Bez okamžitého dotazu či zápisu.

**Návaznosti:** Všechny metody sdílejí kontext transakce volajícího.

<a id="symbol-06a67d0eefdccc0a"></a>
### MealRepository.get_by_id

Identita `SYMBOL-06a67d0eefdccc0a`.

```python
get_by_id(self, meal_id: int, user_id: int) -> Optional[Meal]
```

Vybere vlastní položku podle meal_id,user_id a is_active=True.

**Účinky a omezení:** Vrátí řádek neboNone; cizí a neaktivní nerozlišuje jako veřejně nalezené.

**Návaznosti:** Běžný katalog, nabídky a služby; izolovaný původní SQL byl ověřen i v kontrolách změny U2-F1.

<a id="symbol-e875075fedbd1428"></a>
### MealRepository.get_by_id_any_state

Identita `SYMBOL-e875075fedbd1428`.

```python
get_by_id_any_state(self, meal_id: int, user_id: int) -> Optional[Meal]
```

Vybere meal_id a user_id bez filtru aktivity.

**Účinky a omezení:** Nereaktivuje položku a neukládá změnu. Cizí účet nadále nenajde.

**Návaznosti:** Výslovná obnova a příjem jídelní historie po smazání předlohy; nenahrazuje běžný aktivní seznam.

<a id="symbol-cca245dcb1b2da60"></a>
### MealRepository.get_by_key

Identita `SYMBOL-cca245dcb1b2da60`.

```python
get_by_key(self, key: str, user_id: int) -> Optional[Meal]
```

Najde klíč v rámci účtu i mezi neaktivními řádky.

**Účinky a omezení:** Vrací jeden neboNone; starý klíč nelze tiše znovu založit jen kvůli smazání.

**Návaznosti:** MealService.create vytváří 409 s existující identitou a stavem.

<a id="symbol-4c1045d01c529b3d"></a>
### MealRepository.list_active

Identita `SYMBOL-4c1045d01c529b3d`.

```python
list_active(self, user_id: int, category_id: Optional[int]=None, is_favorite: Optional[bool]=None, page: int=1, page_size: int=20) -> tuple[list[Meal], int]
```

Sestaví vlastní aktivní seznam s volitelným filtrem category_id a is_favorite; false je platný filtr.

**Účinky a omezení:** Nejprve spočte celý count, potom řadí name a aplikuje offset(page−1)×page_size/limit. Dva dotazy nejsou samostatným snapshot protokolem pro souběžné změny.

**Návaznosti:** Vrací seznam a total; validace kladných parametrů je v HTTP vrstvě.

<a id="symbol-073c648bc90d03c9"></a>
### MealRepository.search

Identita `SYMBOL-073c648bc90d03c9`.

```python
search(self, q: str, user_id: int, limit: int=20) -> list[Meal]
```

Provede dva limitované dotazy: normalizované jméno a alias přes JOIN; oba jen aktivní vlastní jídla s ILIKE %q%.

**Účinky a omezení:** Spojí nejprve shody jména, potom aliasu, odstraní opakované ID a nakonec zkrátí na limit. Bez explicitního řazení podobnosti či abecedy; wildcard znaky zůstávají významové.

**Návaznosti:** Normalizaci a minimum 2 znaků zajišťuje služba.

<a id="symbol-a85ab2f2e529dcb0"></a>
### MealRepository.get_favorites

Identita `SYMBOL-a85ab2f2e529dcb0`.

```python
get_favorites(self, user_id: int) -> list[Meal]
```

Vybere aktivní vlastní jídla s is_favorite=True, seřazená podle name.

**Účinky a omezení:** Bez stránkování a bez změny příznaku.

**Návaznosti:** GET/favorites.

<a id="symbol-284238cc8438dfce"></a>
### MealRepository.get_recent

Identita `SYMBOL-284238cc8438dfce`.

```python
get_recent(self, user_id: int, limit: int=8) -> list[Meal]
```

Ze skutečných nesmazaných událostí účtu za posledních 30 dní vybere nejvýše 8 odlišných meal_id podle posledního timestamp; pak je spojí s aktivním katalogem.

**Účinky a omezení:** Filtr aktivity katalogu je až po limitu poddotazu, proto může vrátit méně 8i při dalších starších aktivních kandidátech. Nevrací jídla jen s volným názvem bez meal_id.

**Návaznosti:** GET/recent; UTC now a čas podání, nikoli datum vytvoření katalogu.

<a id="symbol-6ddc28093d3f7f7f"></a>
### MealRepository.create

Identita `SYMBOL-6ddc28093d3f7f7f`.

```python
create(self, user_id: int, key: str, name: str, name_normalized: str, category_id: Optional[int]=None, category_snapshot: Optional[str]=None, default_portion_unit: str='porce', default_portion_value: float=1.0, notes: Optional[str]=None, carbs_grams: Optional[float]=None, kcal: Optional[float]=None, protein_g: Optional[float]=None, fat_g: Optional[float]=None, fiber_g: Optional[float]=None, portion_grams: Optional[float]=None, source: Optional[str]=None) -> Meal
```

Sestaví Meal se všemi předanými poli včetně živin a source, přidá do session, flushne a refreshne.

**Účinky a omezení:** Samo nekontroluje osobní limit, vlastnictví kategorie, název ani duplicity. Necommitne; omezení DB může vyvolat výjimku.

**Návaznosti:** Běžné založení i import; výchozí jednotka porce a velikost 1.

<a id="symbol-d235487177a1c1d5"></a>
### MealRepository.update

Identita `SYMBOL-d235487177a1c1d5`.

```python
update(self, meal: Meal, **fields) -> Meal
```

Přiřadí dynamické fields do vybraného objektu, flushne a refreshne.

**Účinky a omezení:** Bez vlastní autorizace či seznamu povolených polí; služba určuje null/vynechání. Commit není součástí.

**Návaznosti:** Editace, obnova, doplnění importu a cesta fotografie.

<a id="symbol-3d77ddaca1dd5e7a"></a>
### MealRepository.list_all_active

Identita `SYMBOL-3d77ddaca1dd5e7a`.

```python
list_all_active(self, user_id: int) -> list[Meal]
```

Vrátí všechna aktivní jídla účtu, seřazená name,id.

**Účinky a omezení:** Bez stránkování nebo limitu 500; limit importního souboru neomezuje tento exportní výběr.

**Návaznosti:** Export a přednačtení duplicit importu.

<a id="symbol-f3d80b43a2103120"></a>
### MealRepository.list_keys

Identita `SYMBOL-f3d80b43a2103120`.

```python
list_keys(self, user_id: int) -> set[str]
```

Vrátí množinu všech klíčů účtu včetně neaktivních.

**Účinky a omezení:** Bez změny stavu a bez uzamčení nových paralelních klíčů.

**Návaznosti:** Generátor importních klíčů se vyhne známým kolizím.

<a id="symbol-c603e36888b49e7b"></a>
### MealRepository.soft_delete

Identita `SYMBOL-c603e36888b49e7b`.

```python
soft_delete(self, meal: Meal) -> None
```

Nastaví is_active=False a flushne předaný objekt.

**Účinky a omezení:** Řádek, klíč, živiny, photo_path a historie zůstávají; zde se nemaže soubor ani necommitne.

**Návaznosti:** Služba přidá audit/commit; běžné čtení pak řádek skryje.

<a id="symbol-49155fd761f13dda"></a>
### MealRepository.add_alias

Identita `SYMBOL-49155fd761f13dda`.

```python
add_alias(self, meal_id: int, alias: str, alias_normalized: str) -> MealAlias
```

Vytvoří alias s meal_id, původním a normalizovaným textem; přidá a flushne.

**Účinky a omezení:** Nekontroluje zde účet, délku nebo duplicitu a neprovádírefresh/commit. Příslušné DB omezení může selhat.

**Návaznosti:** MealService.create předává již sanitizované neprázdné aliasy vlastního nového jídla.

