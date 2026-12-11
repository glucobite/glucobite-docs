# Katalog: import, duplicity a export

[Reference](../README.md) · [Import a export](../../uzivatel/import-katalogu.md) · [Katalog](../../uzivatel/potraviny-a-katalog.md)

Vlastník: backendový katalog. Zdrojový základ z 9. října 2026 doplněný o U5-1 z 11. října; pozdější nasazení backendu (poslední doložené je 1.56.4, revize `54018eb58`, 20. 11. 2026) tato reference znovu nepřezkoumala, takže neříká, jak se moduly od tohoto základu změnily. Všechny vlastní symboly uvedených modulů byly přečteny. Níže je významová reference; hranice vykonaného ověření jsou vedeny odděleně, žádný skutečný import do účtu zde neproběhl.


**Platnost dotčených modulů:** `backend/services/meal_catalog_io.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## backend/services/meal_catalog_io.py

<a id="symbol-bd89944c248e702e"></a>
### key_from_name

Identita `SYMBOL-bd89944c248e702e`.

```python
key_from_name(name: str, taken: set[str]) -> str
```

Normalizuje bez diakritiky, mezery/pomlčky→podtržítko, ostatní nepovolené znaky odstraní. Krátký základ doplní meal, zkrátí základ na 94 znaků a při kolizi zkouší _2,_3…

**Účinky a omezení:** Předané taken nemění; import přidá vybraný klíč před pokusem o zápis. Klíče smazaných položek jsou také rezervované. Nechrání souběh zámkem.

**Návaznosti:** Používá normalize_text; podobné názvy mohou kolidovat i bez duplicity name_key.

<a id="symbol-e3156498149e9641"></a>
### _same_portion

Identita `SYMBOL-e3156498149e9641`.

```python
_same_portion(meal: Meal, item: rules.CatalogItem) -> bool
```

Srovná trim/casefold jednotku a absolutní rozdíl porce≤1e−6.

**Účinky a omezení:** Hmotnost portion_grams zde neporovnává. Neshodná jednotka vracífalse; chybný existující float může vyvolat výjimku.

**Návaznosti:** Podmínka doplnění; sama nekontroluje výsledný součet starých a nových maker.

<a id="symbol-ad8e98fcd90fef07"></a>
### _carbs_max_for

Identita `SYMBOL-ad8e98fcd90fef07`.

```python
_carbs_max_for(db: AsyncSession, user_id: int) -> float
```

Líně vytvoří MealService nad toutéž session a načte jeho osobní strop.

**Účinky a omezení:** Nevymýšlí druhý fallback; chybějící profil/limit řeší MealService jako 500g. Chybu zde nezachytává.

**Návaznosti:** Import načítá jednou před smyčkou.

<a id="symbol-de287c7d39c76154"></a>
### import_catalog

Identita `SYMBOL-de287c7d39c76154`.

```python
import_catalog(db: AsyncSession, user_id: int, raw_items: list, *, fill_empty_indexes: Iterable[int]=(), dry_run: bool=False, source: str=SOURCE_IMPORT) -> MealImportResponse
```

Přijímá source s výchozím import; dovolí pouze import/ai a ostatní odmítne ValueError ještě před repository. Načte aktivní vlastní jídla, všechny vlastní klíče a strop. Po položkách validuje, ověří limit, duplicitu souboru a duplicitu katalogu. Každá položka má svůj původní index.

**Účinky a omezení:** Jednotlivé create/update používají savepoint; chyba konkrétního zápisu→rejected a pokračování. Název se rezervuje před zápisem, takže jeho pozdější duplicita se může přeskočit i po selhání prvního zápisu. Limit platí před kontrolou duplicity. Nově vytvořená položka dostane zvolený source, existující duplicita jej zachová.

**Návaznosti:** dry_run neprovádí create/update/audit/commit. Při skutečné změně audit souhrnu a commit; chyby počátečního načtení, auditu či finálního commitu nejsou zde převáděny na dílčí řádek. Audit meal.imported i závěrečný log nově obsahují požadovaný source; formát v1 se nemění.

**Současný text a význam:** Odmítnutá položka nad osobním limitem nese reason_code=carbs_over_user_limit, field=carbs_g a text „Sacharidy (…) překračují váš bezpečnostní strop … na jídlo.“ Stejná zpráva platí pro náhled dry_run; nejde o změnu číselného limitu.

<a id="symbol-c6bd8cb10418a546"></a>
### _handle_duplicate

Identita `SYMBOL-c6bd8cb10418a546`.

```python
_handle_duplicate(db: AsyncSession, idx: int, item: rules.CatalogItem, meal: Meal, *, fill: bool, dry_run: bool) -> MealImportItemResult
```

Bez fill přeskočí; s fill vyžaduje shodnou porci a vybere jen pole FILLABLE s původnímNone a novou hodnotou.

**Účinky a omezení:** Nulu nepřepíše. Neshoda porce→rejected; žádná změna→nothing_to_fill; dry_run pouze popis; chyba update v savepointu→db_error.

**Návaznosti:** Nemění jméno/source/kategorii/porci a nevaliduje znovu sloučenou kombinaci původních a doplněných maker.

<a id="symbol-55cbcb9fb3568521"></a>
### _num_out

Identita `SYMBOL-55cbcb9fb3568521`.

```python
_num_out(v: Optional[float]) -> Optional[float]
```

None ponechá jako neznámo, ostatní převede nafloat.

**Účinky a omezení:** Bez kontroly konečnosti/mezí a bez zachycení převodní chyby.

**Návaznosti:** build_export pro nullable hodnoty.

<a id="symbol-caa6511d6d65ea8b"></a>
### build_export

Identita `SYMBOL-caa6511d6d65ea8b`.

```python
build_export(meals: Iterable[Meal], now: Optional[datetime]=None) -> dict
```

Z iterable vytvoří formátv1 s časem bez mikrosekund, jménem/porcí/jednotkou a šesti nullable čísly. Výchozí časUTC, dodaný čas zachová; koncové+00:00→Z.

**Účinky a omezení:** Samo nefiltruje vlastnictví/aktivitu. Bez fotek,ID/klíčů,aliasů,kategorií,poznámek,source a historie; bez omezení 500položek či 1MiB. Zachovává i staré neimportovatelné hodnoty.

**Návaznosti:** Export není úplná záloha ani zaručený roundtrip importem; výběr aktivních řádků dělá router/repository.

## Vykonané ověření

Společný běh schémat, importu a vybraných HTTP pomocníků dokončil 118/118kontrol. Původní těla pracovala se syntetickými položkami; repository, savepoint, audit a limit uživatele byly výslovné paměťové náhrady. Coroutine se dokončovaly přímo bez smyčky událostí, takže se neověřuje souběh. MealRead, MealCategoryUpdate/Read a MealCatalogItemV1/FileV1 byly načteny a staticky popsány, nikoli instančně otestovány. Žádný skutečný účet, databáze, síť, fotografie nebo zařízení nebyly použity.

## Doplnění U5-1

[Původ AI a potvrzení člověkem](../../technika/zmeny-u5-katalog.md): tři změněné moduly byly porovnány se starým snímkem a aktuálním commitem. Rozdíl má 41/41 izolovaných kontrol; starší výsledky výše zůstávají dokladem dřívějšího běhu.
