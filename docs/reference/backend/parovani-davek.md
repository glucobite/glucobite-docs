# Přiřazení dávek: úplná reference obohacení a vazeb

[Reference](../README.md) · [Výklad a souvislosti](../../technika/parovani-davek.md)

Vlastník: backend, dávky a jejich vazby. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

67 kontrol vykonalo původní funkce nad vymyšlenými objekty. SQL výrazy se sestavily nad minimálními testovacími modely; výsledky dotazů, zámky, katalog, flush a savepointy byly explicitní náhrady. Změna kandidáta během zámku byla simulovaná; nešlo o skutečné souběžné transakce ani produkční data.


## `backend/services/dose_enrichment.py` — celý modul


<a id="symbol-843d432afb2ea618"></a>

### `resolve_meal_carbs`

Identita `SYMBOL-843d432afb2ea618`.

```python
resolve_meal_carbs(meal_event: MealEvent, catalog: Optional[Meal]) -> Optional[float]
```

Přepočte katalogové sacharidy poměrem zadané a výchozí porce; bez katalogu, kladných hodnot nebo shody jednotek vrátí None.

**Účinky, chyby a čas:** Čisté, estimated_carbs ignoruje. Neověřuje konečnost; dvě jednotky None se rovnají.

**Návaznosti a ověření:** Snímek dávky a výzkumný kontrakt; synteticky ověřen přepočet, nesoulad, nula a NaN.


<a id="symbol-5cc876f93ce76779"></a>

### `set_dose_meal_link`

Identita `SYMBOL-5cc876f93ce76779`.

```python
set_dose_meal_link(db: AsyncSession, dose: InsulinDose, meal_event: Optional[MealEvent]) -> None
```

Nastaví FK jídla, načte katalog a zapíše sacharidový snímek s aktuálním časem; při None všechny tři hodnoty vynuluje.

**Účinky, chyby a čas:** Čtení katalogu a mutace předané dávky, bez flush/commit a vlastní kontroly účtu. Čas je okamžik vazby, nikoli podání.

**Návaznosti a ověření:** Všechny běžné linkovací cesty; původní helper vykonán s explicitním katalogovým getterem.


<a id="symbol-2969f1eff3b1ad64"></a>

### `odpoj_prostrik`

Identita `SYMBOL-2969f1eff3b1ad64`.

```python
odpoj_prostrik(db: AsyncSession, dose: InsulinDose) -> Optional[int]
```

Vrátí staré jídlo, podle přítomnosti FK/hodnoty snímku jej odpojí a vždy odstraní návrh.

**Účinky, chyby a čas:** Mutace objektu bez commitu; příznak is_prime sám neověřuje. Pokud je osiřelý pouze čas snímku, podmínka odpojení jej nevymaže.

**Návaznosti a ověření:** Volající řeší označení, zásobu a další přepočet; odpojení a návrat starého ID skutečně ověřeny.


<a id="symbol-ce8b8fdaaa60e2b5"></a>

### `resolve_bolus_suggestion_id`

Identita `SYMBOL-ce8b8fdaaa60e2b5`.

```python
resolve_bolus_suggestion_id(db: AsyncSession, suggestion_id: Optional[int], user_id: int) -> Optional[int]
```

Vrátí explicitní ID pouze při existenci návrhu daného uživatele, jinak None; nezadané ID přeskočí bez dotazu.

**Účinky, chyby a čas:** Čtecí SQL, neověřuje čas/částku/přijetí ani obsazení jinou dávkou.

**Návaznosti a ověření:** Přímý batch i sync create/duplicate větve; výraz uživatelského filtru a chování nad dodaným výsledkem ověřeny, skutečný SQL zde neproveden.


<a id="symbol-13b9ad4334729944"></a>

### `load_pen_subtypes`

Identita `SYMBOL-13b9ad4334729944`.

```python
load_pen_subtypes(db: AsyncSession, user_id: int) -> dict
```

Načte pro účet mapu přesné jméno inzulinu → podtyp.

**Účinky, chyby a čas:** Jeden SQL dotaz, opakovaný klíč v dodaných řádcích přepíše dřívější hodnotu; žádná normalizace.

**Návaznosti a ověření:** Zápis dávky i výpočet IOB; původní mapování ověřeno fixture výsledkem.


<a id="symbol-31a5e52ab477e7f8"></a>

### `resolve_insulin_subtype`

Identita `SYMBOL-31a5e52ab477e7f8`.

```python
resolve_insulin_subtype(item_subtype: Optional[str], insulin_name: Optional[str], pen_subtypes: dict) -> Optional[str]
```

Vrátí neprázdný klientský podtyp, jinak hodnotu perové mapy podle jména, případně None.

**Účinky, chyby a čas:** Čisté, bez převodu velikosti písmen či validace povolených podtypů.

**Návaznosti a ověření:** Ukládaný per-dose podtyp; pozdější IOB má další detekci. Obě přednosti a chybění vykonány.


<a id="symbol-52ed7d8467e6136b"></a>

### `auto_link_dose_to_meal_event`

Identita `SYMBOL-52ed7d8467e6136b`.

```python
auto_link_dose_to_meal_event(db: AsyncSession, dose: InsulinDose, first_dose_window_min: int=30, followup_window_min: int=180, enable_followup: bool=False) -> bool
```

Volné rapid neprime dávce hledá nejbližší neobsazené jídlo v ±30 min a pod zámkem přiřadí snímek; volitelná druhá fáze dovoluje již obsazené jídlo 30–180 min před dávkou.

**Účinky, chyby a čas:** SQL, transakční try-lock, mutace, flush a log; bez commitu. Druhá fáze je standardně vypnutá; přesný typ rapid, nikoli celá množina IOB, a bez vlastního is_deleted guardu.

**Návaznosti a ověření:** Obě běžné ingest cesty používají výchozí režim; původní větve vykonány s explicitními query/lock adaptéry včetně kompatibilní druhé fáze.


<a id="symbol-c54d7741a3fa00fe"></a>

### `auto_link_dose_to_meal_event.lambda#1`

Identita `SYMBOL-c54d7741a3fa00fe`.

```python
lambda me
```

Vrací absolutní časovou vzdálenost jídla od dávky pro první fázi.

**Účinky, chyby a čas:** Čistý callback. Při shodě zůstává původní pořadí dotazu, bez dalšího ID klíče.

**Návaznosti a ověření:** Výběr nejbližšího neobsazeného jídla.


<a id="symbol-f49ef79f451ca27d"></a>

### `auto_link_dose_to_meal_event.lambda#2`

Identita `SYMBOL-f49ef79f451ca27d`.

```python
lambda me
```

Vrací stejnou absolutní vzdálenost pro zapnutou navazující fázi.

**Účinky, chyby a čas:** Čistý callback, v minulém okně je nejbližší nejnovější jídlo.

**Návaznosti a ověření:** Pouze kompatibilní enable_followup, běžná volání ji nezapínají.


<a id="symbol-7feb817a5e8a2b44"></a>

### `auto_link_meal_to_dose`

Identita `SYMBOL-7feb817a5e8a2b44`.

```python
auto_link_meal_to_dose(db: AsyncSession, meal_event: MealEvent, user_id: int, window_min: int=30) -> bool
```

Pro uložené jídlo bez rapid dávky vybere nejbližší volnou dávku účtu v ±30 min, zamkne jídlo, zopakuje počet jeho dávek a připojí kandidáta.

**Účinky, chyby a čas:** SQL/lock/mutace/flush/log, bez commitu. Po získání zámku znovu nekontroluje FK vybrané dávky, jen obsazenost cílového jídla.

**Návaznosti a ověření:** Symetrie při opačném pořadí ingestu; syntetická změna kandidáta během lock callbacku prokázala přepsání mezitím vzniklé jiné vazby, nikoli reálný souběh.


<a id="symbol-bd5ef8c56ed09e19"></a>

### `auto_link_meal_to_dose.lambda#1`

Identita `SYMBOL-bd5ef8c56ed09e19`.

```python
lambda d
```

Klíč absolutní vzdálenosti dávky od času jídla.

**Účinky, chyby a čas:** Čistý callback bez sekundárního řazení.

**Návaznosti a ověření:** Výběr prvního kandidáta před získáním zámku.


<a id="symbol-a180cd964c15fa2c"></a>

### `_suggestion_target_amount`

Identita `SYMBOL-a180cd964c15fa2c`.

```python
_suggestion_target_amount(sug: BolusSuggestion) -> Optional[float]
```

Použije actual_dose, jinak suggested_dose plus případný rozdíl override_amount; vrátí jen kladný cíl.

**Účinky, chyby a čas:** Čisté, nula actual blokuje fallback, konverzní chyby propouští. Override není absolutní dávka.

**Návaznosti a ověření:** Množstevní filtr návrhu; původní helper vykonán pro skutečné/rozdílové/nulové/chybějící větve.


<a id="symbol-6b625caf3e003645"></a>

### `auto_link_dose_to_suggestion`

Identita `SYMBOL-6b625caf3e003645`.

```python
auto_link_dose_to_suggestion(db: AsyncSession, dose: InsulinDose, user_id: int, window_min: int=_SUGGESTION_LINK_WINDOW_MIN, ambiguity_margin_min: float=_SUGGESTION_LINK_AMBIGUITY_MARGIN_MIN) -> bool
```

Volné rapid neprime dávce hledá návrhy účtu v ±90 min, s kladným suggested_dose, cílovou tolerancí max(1 U,20 %), bez jiné vazby a s časově jednoznačným vítězem; pod jeho lockem znovu ověří obsazení a uloží FK.

**Účinky, chyby a čas:** SQL/lock/mutace/flush/log bez commitu. Rozdíl prvních dvou vzdáleností ≤15 min odmítá; obsazenost počítá i jiné smazané/prime dávky. Nemá explicitní accepted filtr a při lock fail nezkouší další návrh.

**Návaznosti a ověření:** Původní množství, nejednoznačnost, obsazenost a recheck ověřeny s dodanými výsledky; nezaručuje skutečný úmysl uživatele ani klinickou správnost.


<a id="symbol-a87b2e84906067b2"></a>

### `auto_link_dose_to_suggestion.lambda#1`

Identita `SYMBOL-a87b2e84906067b2`.

```python
lambda e
```

Seřadí způsobilé trojice podle již spočtené časové vzdálenosti.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Následná kontrola rozdílu dvou nejbližších vzdáleností, nikoli pouhé absolutní blízkosti druhého.


<a id="symbol-7d7f08155a89ce1e"></a>

### `znovu_naparovat_po_prostriku`

Identita `SYMBOL-7d7f08155a89ce1e`.

```python
znovu_naparovat_po_prostriku(db: AsyncSession, user_id: int, *, uvolnena_jidla: 'list[Optional[int]] | tuple'=(), uvolnene_navrhy: 'list[Optional[int]] | tuple'=(), odznacene_davky: 'list[InsulinDose] | tuple'=()) -> int
```

Pro uvolněná jídla/návrhy a odznačené dávky obnovuje vazby stávajícími helpery; každý pokus má savepoint a běžná chyba nebrání dalšímu. Vrátí počet nových vazeb.

**Účinky, chyby a čas:** SQL a dílčí transakce bez celkového commitu. ID se sjednotí množinou; kandidát k uvolněnému návrhu může běžnou heuristikou získat jiný návrh. Dávka může přidat dvě vazby.

**Návaznosti a ověření:** Původní orchestrace vykonána s explicitními callee/savepoint recordery včetně chyby a pokračování. Rollback skutečné PostgreSQL transakce neověřen.


<a id="symbol-1b60ad83c0b91fd6"></a>

### `znovu_naparovat_po_prostriku.lambda#1`

Identita `SYMBOL-1b60ad83c0b91fd6`.

```python
lambda d
```

Řadí volné dávky podle vzdálenosti od času uvolněného návrhu.

**Účinky, chyby a čas:** Čistý callback, bez sekundárního ID klíče.

**Návaznosti a ověření:** Pořadí pokusů končících po získání právě původního návrhu.
