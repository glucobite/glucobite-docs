# Katalog a kategorie: aplikační služby

[Reference](../README.md) · [Import a export](../../uzivatel/import-katalogu.md) · [Katalog](../../uzivatel/potraviny-a-katalog.md)

Vlastník: backendový katalog. Zdrojová platnost: [dokumentované vydání](../../zmeny/vydani.md). Všechny vlastní symboly uvedených modulů byly přečteny. Níže je významová reference; hranice vykonaného ověření jsou vedeny odděleně, žádný skutečný import do účtu zde neproběhl.


**Platnost dotčených modulů:** `backend/services/meal_category_service.py`, `backend/services/meal_service.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## backend/services/meal_category_service.py

<a id="symbol-232626ac9991167a"></a>
### MealCategoryService

Identita `SYMBOL-232626ac9991167a`.

```python
MealCategoryService()
```

Řídí účetní izolaci, normalizaci, duplicity, obnovu a potvrzení změn kategorií. Kategorie organizuje katalog; nesmazává podání jídel.

**Účinky a omezení:** SQL deleguje repository, některé GET mohou líně založit výchozí kategorie. Chyby DB se zde obecně nepřekládají.

**Návaznosti:** Volá router meal_categories a používá společný bootstrap účtu.

<a id="symbol-0f149a3406bba746"></a>
### MealCategoryService.__init__

Identita `SYMBOL-0f149a3406bba746`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží session a vytvoří repository kategorií nad toutéž session.

**Účinky a omezení:** Bez dotazu nebo commitu při konstrukci.

**Návaznosti:** Závislost routeru; všechny následující operace sdílejí tuto session.

<a id="symbol-168c25a89affc2a6"></a>
### MealCategoryService.list_active

Identita `SYMBOL-168c25a89affc2a6`.

```python
list_active(self, user_id: int) -> list[MealCategory]
```

Načte aktivní kategorie. Pokud žádné nejsou, požádá ensure_default_meal_categories a při úspěchu seznam načte znovu.

**Účinky a omezení:** Bootstrap respektuje i neaktivní existující kategorie, takže úmyslně smazané nezakládá znovu. GET tudíž není za všech okolností čisté čtení.

**Návaznosti:** Náprava starých účtů bez kategorií; přesné selhání bootstrapu popisuje životní cyklus serveru.

<a id="symbol-a493643ad70b78d4"></a>
### MealCategoryService.get_or_404

Identita `SYMBOL-a493643ad70b78d4`.

```python
get_or_404(self, category_id: int, user_id: int) -> MealCategory
```

Vyhledá category_id v rámci user_id včetně neaktivních kategorií.

**Účinky a omezení:** Chybějící či cizí vrací 404/CATEGORY_NOT_FOUND.

**Návaznosti:** Společná brána update/delete a obnovy.

<a id="symbol-15cfee5658062af0"></a>
### MealCategoryService.create

Identita `SYMBOL-15cfee5658062af0`.

```python
create(self, data: MealCategoryCreate, user_id: int) -> MealCategory
```

Sanitizuje jméno a normalizuje jej pro vyhledání duplicity vlastníka. Aktivní duplicita→409; neaktivní→409 s category_inactive_restore_required, ID a popisem PUT obnovy.

**Účinky a omezení:** Nová kategorie uloží barvu, ikonu a pořadí, commitne a zaloguje ID. Neaktivní duplicitu tiše neobnoví. Po sanitizaci znovu nekontroluje minimální délku jména.

**Návaznosti:** POST; unikátnost je podle normalizovaného názvu, nikoli jen doslovné velikosti písmen.

**Současný text a význam:** Pro existující neaktivní kategorii používá větev 409 zprávu „Kategorie s tímto názvem existuje, ale je smazaná. Obnovte ji (is_active=true) místo založení nové.“ Odpověď zachovává category_id, restore_via a restore_fields; tento pokus sám kategorii neobnoví.

<a id="symbol-643116c90dc70302"></a>
### MealCategoryService.update

Identita `SYMBOL-643116c90dc70302`.

```python
update(self, category_id: int, data: MealCategoryUpdate, user_id: int) -> MealCategory
```

Načte vlastní kategorii včetně neaktivní. Nové jméno sanitizuje/normalizuje a odmítne jinou kategorii stejného normalizovaného jména.

**Účinky a omezení:** Předává pouze nenulové name/color/icon/sort_order/is_active, takže null nevymaže barvu/ikonu. Update i prázdná změna skončí commit; is_active=true obnovuje původní řádek.

**Návaznosti:** PUT; změna kategorie nepřepisuje historické snímky jmen u jídel.

<a id="symbol-97cd331100c2f265"></a>
### MealCategoryService.delete

Identita `SYMBOL-97cd331100c2f265`.

```python
delete(self, category_id: int, user_id: int) -> None
```

Najde vlastní kategorii, nastaví její neaktivitu a commitne.

**Účinky a omezení:** Neodstraňuje jídelní položky ani jejich historické snímky. Už neaktivní kategorii lze znovu stejnou cestou zneaktivnit.

**Návaznosti:** DELETE vrací 204; repository get_by_id zde nepoužívá filtr aktivity.

## backend/services/meal_service.py

<a id="symbol-0583b418e0959a82"></a>
### MealService

Identita `SYMBOL-0583b418e0959a82`.

```python
MealService()
```

Řídí katalogová jídla, vlastní kategorie, limit sacharidů, aliasy, audit a změny aktivity/fotografické cesty.

**Účinky a omezení:** Katalog je oddělen od jídelních událostí. Služba neprovádí samotný upload souboru ani návrh dávky.

**Návaznosti:** Router meals a importní helper limitu; repository drží databázové dotazy.

<a id="symbol-882d4ee56e4ebce0"></a>
### MealService.__init__

Identita `SYMBOL-882d4ee56e4ebce0`.

```python
__init__(self, db: AsyncSession) -> None
```

Nad jednou session připraví MealRepository, MealCategoryRepository a AuditService.

**Účinky a omezení:** Konstrukce sama nečte ani nemění DB.

**Návaznosti:** Základ pro create/update/delete a další operace katalogu.

<a id="symbol-f53fc3f46f8ee91e"></a>
### MealService.get_or_404

Identita `SYMBOL-f53fc3f46f8ee91e`.

```python
get_or_404(self, meal_id: int, user_id: int) -> Meal
```

Najde vlastní aktivní jídlo podle ID.

**Účinky a omezení:** Cizí, neexistující i neaktivní položka končí 404/MEAL_NOT_FOUND.

**Návaznosti:** Běžný detail, změny, mazání, fotografie a deklarace; obnova má vlastní větev.

<a id="symbol-14d9370560379402"></a>
### MealService._carbs_max_for

Identita `SYMBOL-14d9370560379402`.

```python
_carbs_max_for(self, user_id: int) -> float
```

Načte carbs_max_g z profilu účtu; bez profilu nebo přiNULL použije 500g.

**Účinky a omezení:** Jde o čtení v session. Neprovádí zde další opravu rozsahu či konečnosti již uloženého profilu.

**Návaznosti:** Volají běžné zápisy i hromadný import. Číselný fallback je pravidlo implementace, ne doporučení příjmu.

<a id="symbol-f51a9d86d47b4cd8"></a>
### MealService._enforce_carbs_limit

Identita `SYMBOL-f51a9d86d47b4cd8`.

```python
_enforce_carbs_limit(self, carbs_grams: Optional[float], user_id: int) -> None
```

None přeskočí, jinou hodnotu porovná s limitem účtu. Přesná rovnost projde; vyšší hodnota vrátí 422 s vysvětlením.

**Účinky a omezení:** Nula je známá hodnota a není automaticky None. Konečnost a absolutní meze vstupu řeší schéma.

**Návaznosti:** Běžné create/update; import používá stejný limit, ale vlastní per-item důvod odmítnutí.

**Současný text a význam:** Text nad osobním limitem nyní vyká: „Sacharidy na jídlo (…) překračují váš bezpečnostní strop … Pokud opravdu jíte víc, zvyšte limit v pacientském profilu.“ Jde o doslovný popis implementované hlášky. Striktní porovnání >, povolená rovnost i přeskočení při None se nemění.

<a id="symbol-79a226aa6288cf74"></a>
### MealService.list_active

Identita `SYMBOL-79a226aa6288cf74`.

```python
list_active(self, user_id: int, category_id: Optional[int]=None, is_favorite: Optional[bool]=None, page: int=1, page_size: int=20) -> tuple[list[Meal], int]
```

Předá stránku a volitelné category_id/is_favorite repository, page_size omezí shora na 100.

**Účinky a omezení:** Sama nehlídá kladnou stránku nebo dolní mez velikosti; HTTP vrstva je validuje.

**Návaznosti:** Stránkovaný katalog s celkovým počtem před stránkováním.

<a id="symbol-5c57bcfa7ca9fba9"></a>
### MealService.search

Identita `SYMBOL-5c57bcfa7ca9fba9`.

```python
search(self, q: str, user_id: int) -> list[Meal]
```

Ořízne dotaz, vyžaduje alespoň 2 znaky a předá normalize_text do hledání jména/aliasu.

**Účinky a omezení:** Krátký oříznutý dotaz→400; nefiltruje SQL wildcard % a _. Parametrizace chrání strukturu SQL, tyto znaky ale stále mohou rozšířit shodu LIKE.

**Návaznosti:** Výsledky jen aktivní vlastní jídla; repository spojí jména a aliasy a odstraní dvojí ID.

<a id="symbol-5f4942c9eb2a91cb"></a>
### MealService.get_favorites

Identita `SYMBOL-5f4942c9eb2a91cb`.

```python
get_favorites(self, user_id: int) -> list[Meal]
```

Předá user_id repository oblíbených aktivních jídel.

**Účinky a omezení:** Bez vlastního zápisu, stránkování nebo dalšího přepočtu.

**Návaznosti:** GET/favorites, řazení podle jména.

<a id="symbol-531043b3ab5ed143"></a>
### MealService.get_recent

Identita `SYMBOL-531043b3ab5ed143`.

```python
get_recent(self, user_id: int) -> list[Meal]
```

Předá user_id do výběru nedávných katalogových jídel.

**Účinky a omezení:** Nejde o obecnou historii všech podání; repository vybírá nejvýše 8ID za 30dní a pak aktivní katalog.

**Návaznosti:** GET/recent pro rychlý výběr.

<a id="symbol-2e4df27b3b193aef"></a>
### MealService.create

Identita `SYMBOL-2e4df27b3b193aef`.

```python
create(self, data: MealCreate, user_id: int) -> Meal
```

Nejprve zkontroluje klíč účtu včetně smazaných; duplicita 409 vrací ID,jméno,is_active. Potom osobní limit, vlastní kategorii a její textový snímek, sanitizované jméno/jednotku/poznámku a živiny.

**Účinky a omezení:** Neexistující/cizí kategorie se nahradíNone; vlastní neaktivní kategorii dotaz sám neodmítá. Neprázdné sanitizované aliasy ukládá jednotlivě. Audit meal.created a commit následují až po zápisech; výjimky této sekvence se zde nezachytávají.

**Návaznosti:** POST běžného založení. Jiný klíč se stejným názvem není touto cestou automaticky duplicitou jako v importu.

<a id="symbol-49a4af997e98dfc1"></a>
### MealService.update

Identita `SYMBOL-49a4af997e98dfc1`.

```python
update(self, meal_id: int, data: MealUpdate, user_id: int) -> Meal
```

is_active=true hledá vlastní řádek bez ohledu na aktivitu; všechny jiné úpravy vyžadují aktivní jídlo. Skládá jen dodaná pole, sanitizuje text a normalizuje jméno.

**Účinky a omezení:** U carbs_grams a pěti dalších nutričních polí vynechané znamená beze změny a výslovnénull neznámo. U category_id/notes a běžných nenutričních polí null změnu nezadá; neplatná nenulová kategorie ji naopak vyčistí. Pouze nenulové sacharidy znovu kontrolují osobní strop.

**Návaznosti:** Obnova původně neaktivního řádku navíc loguje meal.restored; běžná editace nemá tento audit. Každá úspěšná cesta commitne. Křížová importní pravidla se na výsledný sloučený stav neprovádějí.

<a id="symbol-139b6ebb2652d041"></a>
### MealService.set_photo_path

Identita `SYMBOL-139b6ebb2652d041`.

```python
set_photo_path(self, meal_id: int, user_id: int, path: Optional[str]) -> Meal
```

Ověří aktivní vlastnictví a uloží relativní cestu neboNone do photo_path.

**Účinky a omezení:** Commitne a loguje pouze existenci cesty; neukládá, nešifruje ani nemaže samotný soubor.

**Návaznosti:** Volá upload/delete fotografie po práci úložiště; soubor a DB nejsou jedna atomická transakce.

<a id="symbol-d10601bd7bb789f3"></a>
### MealService.delete

Identita `SYMBOL-d10601bd7bb789f3`.

```python
delete(self, meal_id: int, user_id: int) -> None
```

Ověří aktivní vlastní jídlo, soft-delete, audit meal.deleted a commit.

**Účinky a omezení:** Historické meal_events nesmaže a klíč zůstává rezervovaný. Opakování na už neaktivním jídle přes běžnou bránu skončí 404.

**Návaznosti:** DELETE katalogu; následná obnova jde přes PUT is_active=true.
