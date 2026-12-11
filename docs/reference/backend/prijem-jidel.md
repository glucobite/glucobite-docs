# Příjem historie jídel a smazaná položka katalogu

[Reference](../README.md) · [Synchronizační API](../../api/sync.md) · [Katalog](../../uzivatel/potraviny-a-katalog.md) · [Platnost vydání](../../zmeny/vydani.md)

Tyto tři vybrané karty vysvětlují opravu U2-F1-2 v backendu 1.37.9. Historický záznam může odkazovat na vlastní položku, která byla mezitím smazána z nabídky. Vytvoření takového záznamu samo neobnoví katalog. Zbytek repository ani služby tato stránka dosud úplně nepokrývá.

28 izolovaných kontrol obsahuje původní SQL obou vyhledávacích metod, celé tělo create a celé tělo bulk push_meal_events. Transakční a zapisující okolí bylo výslovně nahrazeno; nejde o kontrolu HTTP autentizace, PostgreSQL ani nového nasazení.

## `backend/repositories/meal_repo.py` — vybrané symboly

<a id="symbol-06a67d0eefdccc0a"></a>

### `MealRepository.get_by_id`

Identita `SYMBOL-06a67d0eefdccc0a`.

```python
get_by_id(self, meal_id: int, user_id: int) -> Optional[Meal]
```

Vrátí vlastní aktivní Meal podle meal_id a user_id, jinak None. Filtr is_active IS TRUE je součástí SQL.

**Účinky, chyby a čas:** Pouze čtecí SQL, bez commitu či obnovení položky. Chyba dotazu propaguje; scalar_one_or_none může odmítnout více výsledků.

**Návaznosti a ověření:** Běžné katalogové čtení. Původní tělo bylo vykonáno na minimálním syntetickém modelu v RAM SQLite; ověřeny vlastnictví, aktivita a chybějící ID.

<a id="symbol-e875075fedbd1428"></a>

### `MealRepository.get_by_id_any_state`

Identita `SYMBOL-e875075fedbd1428`.

```python
get_by_id_any_state(self, meal_id: int, user_id: int) -> Optional[Meal]
```

Vrátí vlastní Meal se shodným ID bez omezení is_active, nebo None. Umožňuje najít i dříve smazanou katalogovou položku.

**Účinky, chyby a čas:** Čtecí SQL zachovává účetní izolaci a stav položky. Samo nic neobnovuje, neukládá a necommitne. Výjimky čtení propouští.

**Návaznosti a ověření:** Používá cesta obnovy katalogu a od backendu 1.37.9 také interaktivní a hromadný příjem historie jídel. Původní SQL vykonáno pro aktivní, neaktivní, cizí a neexistující položku.

## `backend/services/meal_event_service.py` — vybrané symboly

<a id="symbol-f1aea1e89a2235a3"></a>

### `MealEventService.create`

Identita `SYMBOL-f1aea1e89a2235a3`.

```python
create(self, data: MealEventCreate, user_id: int) -> MealEvent
```

Z MealEventCreate a identity uživatele vytvoří jídelní událost a vrátí MealEvent. Při nenulovém katalogovém ID vyhledá i vlastní neaktivní položku; cizí nebo chybějící ID odmítne 404 MEAL_NOT_FOUND. Katalogové jméno má přednost, textový přepis doplní jen prázdné jméno. Bez výsledného názvu odmítne 422 VALIDATION_ERROR.

**Účinky, chyby a čas:** Uloží sanitizované jméno/jednotku/poznámku, snímek kategorie, porci, čas, zdroj, idempotentní klíč, katalogové ID a snímek výživy. Zkusí párování dávky v savepointu, jeho chybu pouze zaloguje. Potom zapisuje audit a commitne; tyto chyby neobaluje. Po commitu volá přestavbu protokolu, obnoví objekt a naplánuje invalidaci. Úspěch primárního commitu a pozdější výpočty nejsou jedna transakce.

**Návaznosti a ověření:** Interaktivní vytvoření, včetně současného mobilního odesílání jídel. Vlastní smazaný katalog se tím neobnoví. Celé tělo vykonáno s výslovnými náhradami zápisu/auditu/párování/přestavby/úloh; SQL katalogového lookupu ověřeno samostatně. Hromadný SyncService.push_meal_events se liší: cizí ID zahodí a může uložit textový záznam.

