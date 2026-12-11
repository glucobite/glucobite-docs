# Záznamy jídel: služba a odvozené výsledky

[Reference](../README.md) · [Deník](../../uzivatel/denik.md) · [Přestavba historie](../../technika/prestavba-historie-jidel.md)

Zdrojový stav: 9. října 2026. Celé uvedené moduly byly přečteny; výjimkou je rozsáhlý statistics.py, z něhož tato stránka pokrývá jen tři výslovně uvedené symboly nutričního dne. Popis aktuální implementace má přednost před zastaralými popisky API. Vykonaný rozsah je evidován odděleně od statického čtení.

## backend/services/meal_event_service.py

<a id="symbol-e1c09dec62f1be41"></a>
### MealEventService

Identita `SYMBOL-e1c09dec62f1be41`.

```python
MealEventService()
```

Řídí životní cyklus konkrétního snědeného jídla a návazné odvozené výsledky.

**Účinky a omezení:** Základní změnu potvrzuje před následnou přestavbou. Příjem již neodesílá každé jídlo do původních integrací HA/Influx; popis routeru je v tomto zastaralý.

**Návaznosti:** Spojuje repositories, audit, nutriční snímek, párování dávky, přestavbu protokolů a invalidaci.

<a id="symbol-37d4ddddb6019778"></a>
### MealEventService.__init__

Identita `SYMBOL-37d4ddddb6019778`.

```python
__init__(self, db: AsyncSession) -> None
```

Sestaví repository událostí, katalogu a kategorií a audit nad předanou databázovou session.

**Účinky a omezení:** Samo žádné SQL ani commit nespouští. Všechny tyto části sdílejí jednu requestovou session.

**Návaznosti:** Session dodává router přes databázovou závislost.

<a id="symbol-33e2bb3f4ae098ba"></a>
### MealEventService._obnov

Identita `SYMBOL-33e2bb3f4ae098ba`.

```python
_obnov(self, event: MealEvent) -> None
```

Po přestavbě obnoví ORM objekt, aby případný rollback v navazující práci neznemožnil serializaci odpovědi.

**Účinky a omezení:** Výjimku refresh zachytí a zaloguje se zkráceným textem; při selhání neprokazuje, že objekt je použitelný.

**Návaznosti:** Používají create, update a duplicate po inline přestavbě.

<a id="symbol-82f742a3d39c298e"></a>
### MealEventService.get_or_404

Identita `SYMBOL-82f742a3d39c298e`.

```python
get_or_404(self, event_id: int, user_id: int) -> MealEvent
```

Najde nesmazanou událost přihlášeného vlastníka, jinak vrátí HTTP 404 EVENT_NOT_FOUND.

**Účinky a omezení:** Cizí, smazaný a neexistující řádek mají shodný výsledek.

**Návaznosti:** Společná brána detailu, úpravy, kopírování, smazání a fotografií.

<a id="symbol-943ffc593be41dc3"></a>
### MealEventService.list_paginated

Identita `SYMBOL-943ffc593be41dc3`.

```python
list_paginated(self, user_id: int, page: int=1, page_size: int=20, from_dt=None, to_dt=None) -> tuple[list[MealEvent], int]
```

Předá stránkování a časový rozsah repository, velikost stránky omezí nejvýše na 100.

**Účinky a omezení:** Dolní meze hlídá HTTP schéma. Nezavádí sedmidenní omezení celé historie ani filtr kategorie.

**Návaznosti:** Repository vrací řádky a samostatný celkový počet.

<a id="symbol-3709d3c15a4f2ce8"></a>
### MealEventService.search

Identita `SYMBOL-3709d3c15a4f2ce8`.

```python
search(self, user_id: int, q: str, limit: int=50) -> list[MealEvent]
```

Ořízne dotaz a omezí limit do rozsahu 1–200; předá hledání názvu a poznámky repository.

**Účinky a omezení:** Po strip znovu nekontroluje minimální délku. Dvě mezery tak splní routerové min_length=2 a vytvoří prázdný hledaný výraz. Diakritiku nenormalizuje.

**Návaznosti:** Deník tak může hledat starší historii nedostupnou místně; SQL LIKE si ponechává význam zástupných znaků.

<a id="symbol-f1aea1e89a2235a3"></a>
### MealEventService.create

Identita `SYMBOL-f1aea1e89a2235a3`.

```python
create(self, data: MealEventCreate, user_id: int) -> MealEvent
```

Vyřeší název a kategorii z vlastního katalogu včetně neaktivní položky, nebo použije vlastní název mimo katalog. Uloží čas, porci, poznámku a klientský či katalogový nutriční snímek.

**Účinky a omezení:** Následuje pokus o párování dávky v savepointu, audit a commit. Pak inline přestavba nového protokolu, refresh a invalidace okolního času. Idempotentní repository může vrátit existující řádek, ale služba se po takovém zásahu neukončí před dalšími účinky.

**Návaznosti:** Vlastní neaktivní katalog se zápisem historie neobnovuje; cizí/neexistující meal_id zůstává 404. Předchozí izolované důkazy U2-F1 zůstávají platné.

<a id="symbol-65c1e71c7f02f8cf"></a>
### MealEventService.update

Identita `SYMBOL-65c1e71c7f02f8cf`.

```python
update(self, event_id: int, data: MealEventUpdate, user_id: int) -> MealEvent
```

Upraví zadaný čas, porci, jednotku a poznámku a rozhodne o novém nutričním snímku.

**Účinky a omezení:** Po commitu naplánuje širší invalidaci a přestaví událost i sousedy kolem starého a nového času, pak obnoví objekt. Null v poznámce ignoruje, prázdný řetězec poznámku vyprázdní. I prázdná změna projde touto orchestrací.

**Návaznosti:** Nemění identitu katalogu ani název snímku; výživu řeší _nutrition_after_update.

<a id="symbol-2f41fbaf5e1a4e52"></a>
### MealEventService._nutrition_after_update

Identita `SYMBOL-2f41fbaf5e1a4e52`.

```python
_nutrition_after_update(self, event: MealEvent, data: MealEventUpdate, user_id: int) -> dict
```

Má-li klient výslovný nutriční snímek, nahradí jím všech pět hodnot. Jinak při stejné jednotce a změně porce škáluje uložený snímek.

**Účinky a omezení:** Při nezměněné porci/jednotce nic nevrací. Pokud škálovat nelze nebo se mění jednotka, počítá nový snímek z právě aktivního vlastního katalogu; neaktivní katalog se zde nenajde. Neúspěch dopočtu vyprázdní zdroj, čas a hodnoty.

**Návaznosti:** Přeškálování zachová historický zdroj a čas; nový výpočet použije současný katalog. To vysvětluje rozdíl mezi opravou předlohy a opravou minulé události.

<a id="symbol-5e8c7ea31a883ec6"></a>
### MealEventService.set_photo_path

Identita `SYMBOL-5e8c7ea31a883ec6`.

```python
set_photo_path(self, event_id: int, user_id: int, path: str) -> MealEvent
```

Uloží relativní cestu k fotografii vlastní nesmazané události a potvrdí transakci.

**Účinky a omezení:** Samo soubor netvoří ani nemaže. Souborové uložení routeru předchází tomuto databázovému commitu.

**Návaznosti:** Fotografie je oddělená od fotografie katalogové předlohy.

<a id="symbol-36cb0c900cb14d0b"></a>
### MealEventService.delete

Identita `SYMBOL-36cb0c900cb14d0b`.

```python
delete(self, event_id: int, user_id: int) -> None
```

Označí událost časem smazání a ve stejné transakci odstraní její odvozené výsledky a odpojí dávky, potom zapíše audit a commit.

**Účinky a omezení:** Po commitu běží invalidace a přestavba sousedů. Opakované smazání je 404. Nemění katalogové jídlo a v této službě fyzicky nemaže fotografii.

**Návaznosti:** invalidate_derived_for_meal výslovně odstraňuje výsledky, protože pouhé soft delete nespouští databázový FK cascade.

<a id="symbol-e9ad62a59117f51f"></a>
### MealEventService.duplicate

Identita `SYMBOL-e9ad62a59117f51f`.

```python
duplicate(self, event_id: int, user_id: int) -> MealEvent
```

Z vlastní nesmazané události vytvoří nové jídlo s aktuálním UTC, novým UUID klíčem a source=duplicate.

**Účinky a omezení:** Kopíruje název, kategorii, katalogové ID, porci, poznámku i všech pět živin včetně původu a původního času snímku. Nekopíruje photo_path. Pokus o párování dávky, audit, commit a přestavba odpovídají novému příjmu.

**Návaznosti:** Nepočítá výživu z dnešní předlohy; opakuje původní historický snímek.

<a id="symbol-426518be4920b0c1"></a>
### MealEventService.get_last

Identita `SYMBOL-426518be4920b0c1`.

```python
get_last(self, user_id: int) -> Optional[MealEvent]
```

Vrátí poslední vlastní nesmazanou událost podle času z repository.

**Účinky a omezení:** Bez historie vrátí None; není zde samostatná HTTP cesta tohoto jména.

**Návaznosti:** Pomocná služba pro scénáře opakování nebo další interní volání.

<a id="symbol-8e230be8b239c5ec"></a>
### _build_meal_protocol

Identita `SYMBOL-8e230be8b239c5ec`.

```python
_build_meal_protocol(db: AsyncSession, user_id: int, meal_event_id: int) -> None
```

Starší pomocník vytvoří vlastní session a zavolá build_protocol pro událost.

**Účinky a omezení:** Parametr původní requestové db nevyužije. Aktuální create používá místo něj po_zalozeni_jidel inline; tento symbol se nemá vydávat za současnou hlavní cestu příjmu.

**Návaznosti:** Přímé výjimky zde nezachytává; případnou ochranu musí zajistit externí volající.

