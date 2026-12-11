# Nutriční snímky a denní souhrn

[Reference](../README.md) · [Deník](../../uzivatel/denik.md) · [Přestavba historie](../../technika/prestavba-historie-jidel.md)

Zdrojový stav: 9. října 2026. Celé uvedené moduly byly přečteny; výjimkou je rozsáhlý statistics.py, z něhož tato stránka pokrývá jen tři výslovně uvedené symboly nutričního dne. Popis aktuální implementace má přednost před zastaralými popisky API. Vykonaný rozsah je evidován odděleně od statického čtení.


**Platnost statistického routeru:** všech 48 současných definic má zachovanou identitu a přezkum celého zdroje z 23. října. Rozdíl obsahuje pouze dvě přídavná pole mezilehlých CGM pásem a jejich předání v obou odpovědích. Předchozí kontroly ostatních větví zůstaly zachované bez nového spuštění. [33 cílených kontrol a meze](../../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023). Přezkum nerozšiřuje platnost dalších zdrojů případně uvedených na této stránce.

## backend/services/meal_nutrition.py

<a id="symbol-70a3e2643e76d9d4"></a>
### _num

Identita `SYMBOL-70a3e2643e76d9d4`.

```python
_num(v: Any) -> Optional[float]
```

Převede hodnotu živiny nebo porce na konečné nezáporné číslo; neznámý, záporný či nekonečný údaj vrací jako None. Nulu zachovává.

**Účinky a omezení:** Odmítá bool, ale přijímá číselný řetězec přes float. Zachytává TypeError a ValueError; libovolně velký integer může při float konverzi vyvolat nezachycený OverflowError. Vnější vstupní schémata mají vlastní meze.

**Návaznosti:** Společná číselná brána všech pomocníků tohoto modulu; nejde o přísný validátor katalogového JSON.

<a id="symbol-ee26f4e6cadfc192"></a>
### _same_unit

Identita `SYMBOL-ee26f4e6cadfc192`.

```python
_same_unit(a: Any, b: Any) -> bool
```

Porovná dvě textové jednotky po odstranění okolních mezer a casefold.

**Účinky a omezení:** Netextový vstup neodpovídá žádné jednotce. Dva prázdné texty se považují za shodné; platnost jednotky musí zajistit volající. Nepřevádí ks na g ani ml na g.

**Návaznosti:** Rozhoduje, zda snapshot_from_catalog smí použít poměr porcí.

<a id="symbol-50cc554871f9a768"></a>
### snapshot_from_catalog

Identita `SYMBOL-50cc554871f9a768`.

```python
snapshot_from_catalog(catalog: Any, portion_value: Any, portion_unit: Any) -> Optional[dict[str, Optional[float]]]
```

Přepočte každou z pěti známých katalogových živin z výchozí na snědenou porci poměrem portion_value / default_portion_value. Hodnoty zaokrouhlí na tři desetinná místa.

**Účinky a omezení:** Chybějící katalog, nulová nebo neplatná porce a nestejná jednotka vracejí celý snímek None. Neznámá jednotlivá živina zůstává None. Katalogová portion_grams se zde k převodu jednotek nepoužívá.

**Návaznosti:** Výstup obsahuje sloupce nutrition_carbs_g, nutrition_kcal, nutrition_protein_g, nutrition_fat_g a nutrition_fiber_g pro konkrétní událost.

<a id="symbol-1a872b4aec77bfe6"></a>
### snapshot_fields

Identita `SYMBOL-1a872b4aec77bfe6`.

```python
snapshot_fields(*, catalog: Any, portion_value: Any, portion_unit: Any, client_values: Optional[dict[str, Optional[float]]]=None, now: Optional[datetime]=None) -> dict[str, Any]
```

Vybere zdroj nového snímku. Jakýkoli neprázdný či prázdný slovník client_values má přednost před katalogem; chybějící klientské živiny se uloží jako None. Jinak zkusí katalogový přepočet.

**Účinky a omezení:** Klientský snímek dostane source=client a čas i tehdy, jsou-li všechny hodnoty neznámé. Platný katalogový přepočet dostane source=catalog. Nemožný přepočet vyprázdní všech pět živin i zdroj a čas. Nezapisuje do DB.

**Návaznosti:** Používá create, synchronizační příjem i změna výživy události. Čas lze v izolovaném volání dodat; výchozí je aktuální UTC.

<a id="symbol-a4c31c12367371d7"></a>
### client_values_from

Identita `SYMBOL-a4c31c12367371d7`.

```python
client_values_from(data: Any) -> Optional[dict[str, Optional[float]]]
```

Rozpozná, zda klient výslovně zaslal alespoň jedno z pěti nutričních polí podle model_fields_set.

**Účinky a omezení:** Nepřítomnost všech polí znamená None a možnost dopočtu z katalogu. Výslovné null v jediném poli vrátí slovník všech pěti polí, ostatní také neznámé; neposlané živiny se nemíchají s katalogem.

**Návaznosti:** Odlišuje starého klienta bez podpory snímků od vědomého uživatelského „nevím“.

<a id="symbol-60afdf5b2791a885"></a>
### rescaled_snapshot

Identita `SYMBOL-60afdf5b2791a885`.

```python
rescaled_snapshot(event: Any, new_portion_value: float) -> Optional[dict[str, Optional[float]]]
```

Při stejné jednotce přepočte uložené živiny poměrem nové a původní porce, opět na tři desetinná místa.

**Účinky a omezení:** Vyžaduje nějaký nutrition_source a obě kladné porce. Jednotku samo nekontroluje a vrací jen pět nutričních sloupců: zdroj a čas se zachovají volajícím. Nečte aktuální katalog.

**Návaznosti:** MealEventService._nutrition_after_update předem rozhoduje, zda se jednotka nezměnila.

<a id="symbol-bfbfbc18bc4b53bd"></a>
### summarize_day

Identita `SYMBOL-bfbfbc18bc4b53bd`.

```python
summarize_day(events: Iterable[Any]) -> dict[str, Any]
```

Pro každou z pěti živin sečte známé nezáporné konečné hodnoty událostí, zaokrouhlí na jedno desetinné místo a spočítá známé a neznámé příspěvky.

**Účinky a omezení:** Žádná známá hodnota znamená sum=None, nikoli nulu. fully_known_count vyžaduje všech pět živin u události. Prázdný seznam vrací meal_count=0 a is_complete=true, ale všech pět součtů None. Sám nefiltruje datum, vlastníka ani smazání.

**Návaznosti:** Časový a uživatelský výběr dělá get_nutrition_day; souhrn neslouží jako bolusový vstup.

## backend/routers/statistics.py

<a id="symbol-37acddba0219a808"></a>
### NutrientDayTotal

Identita `SYMBOL-37acddba0219a808`.

```python
NutrientDayTotal(BaseModel)
```

Výstup jedné živiny: volitelný součet, počet známých a neznámých událostí a úplnost.

**Účinky a omezení:** Typ sum sám nevynucuje klinickou plausibilitu; význam hodnot vytváří summarize_day. None označuje nulový počet známých hodnot.

**Návaznosti:** Vnořený model pěti položek NutritionDayResponse.nutrients.

<a id="symbol-46506cd9cf2d5ec9"></a>
### NutritionDayResponse

Identita `SYMBOL-46506cd9cf2d5ec9`.

```python
NutritionDayResponse(BaseModel)
```

Odpověď denního souhrnu se zvoleným datem, skutečně použitou časovou zónou, počtem jídel, plně známých jídel a souhrny živin.

**Účinky a omezení:** Počet jídel zahrnuje také záznamy bez snímku; úplnost je odlišná od počtu. Typ date je zde text výstupu, nikoli vstupní validátor kalendáře.

**Návaznosti:** Mobilní MealCatalogApiClient.vyzivaDne jej převádí na VyzivaDne.

<a id="symbol-e61199c36fdfb000"></a>
### get_nutrition_day

Identita `SYMBOL-e61199c36fdfb000`.

```python
get_nutrition_day(date: str=Query(..., pattern='^\\d{4}-\\d{2}-\\d{2}$', description='Kalendářní den YYYY-MM-DD (zóna pacienta).'), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> NutritionDayResponse
```

Rozpozná datum, získá zónu pacienta a vytvoří obě místní půlnoci; převede je do UTC a vybere vlastní nesmazané události v intervalu od začátku včetně do dalšího dne výlučně.

**Účinky a omezení:** Další kalendářní den může mít při změně času 23 nebo 25 hodin. Neplatné datum či přetečení krajního dne vrací 422. Výsledný souhrn vychází z uložených snímků, ne z dnešního katalogu.

**Návaznosti:** Používá resolve_user_timezone a summarize_day. Tento popis pokrývá jen tuto část rozsáhlého statistics.py, nikoli jeho zbývající výpočty.
