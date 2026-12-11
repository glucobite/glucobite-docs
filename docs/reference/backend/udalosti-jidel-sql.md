# Záznamy jídel: dotazy a transakce

[Reference](../README.md) · [Deník](../../uzivatel/denik.md) · [Přestavba historie](../../technika/prestavba-historie-jidel.md)

Zdrojový stav: 9. října 2026. Celé uvedené moduly byly přečteny; výjimkou je rozsáhlý statistics.py, z něhož tato stránka pokrývá jen tři výslovně uvedené symboly nutričního dne. Popis aktuální implementace má přednost před zastaralými popisky API. Vykonaný rozsah je evidován odděleně od statického čtení.

## backend/repositories/meal_event_repo.py

<a id="symbol-7376ca52303acbaf"></a>
### MealEventRepository

Identita `SYMBOL-7376ca52303acbaf`.

```python
MealEventRepository()
```

Soubor databázových dotazů pro konkrétní záznamy jídel a jejich odstraněné odvozené výsledky.

**Účinky a omezení:** Většina zápisů pouze flushuje; commit řídí služba. Modelové a databázové limity jsou oddělené od této orchestrace.

**Návaznosti:** Používá jej interaktivní služba, synchronizace a pomocné historické výběry.

<a id="symbol-e7d08dbb70449483"></a>
### MealEventRepository.__init__

Identita `SYMBOL-e7d08dbb70449483`.

```python
__init__(self, db: AsyncSession) -> None
```

Uchová předanou databázovou session.

**Účinky a omezení:** Neotevírá další spojení a neprovádí dotaz.

**Návaznosti:** Všechny následné metody sdílejí transakční kontext volajícího.

<a id="symbol-3b0b0ed99e90016f"></a>
### MealEventRepository.get_by_id

Identita `SYMBOL-3b0b0ed99e90016f`.

```python
get_by_id(self, event_id: int, user_id: int) -> Optional[MealEvent]
```

Vybere ID pouze pro daného uživatele a deleted_at IS NULL.

**Účinky a omezení:** Cizí či smazaná událost vrací None; žádné automatické obnovení.

**Návaznosti:** Služba tento výsledek převádí na 404.

<a id="symbol-075b6991937dc27a"></a>
### MealEventRepository.list_paginated

Identita `SYMBOL-075b6991937dc27a`.

```python
list_paginated(self, user_id: int, page: int=1, page_size: int=20, from_dt: Optional[datetime]=None, to_dt: Optional[datetime]=None, category_id: Optional[int]=None) -> tuple[list[MealEvent], int]
```

Vrátí počet a stránku vlastních nesmazaných událostí, nejnovější čas první; volitelně včetně obou hranic from_dt/to_dt.

**Účinky a omezení:** Parametr category_id v podpisu se v těle nepoužije. Při shodném timestamp není druhý řadicí klíč; neplatné pořadí časových hranic se samostatně neodmítá.

**Návaznosti:** Časový filtr a stránkování používá seznam historie, nikoli nutriční den s výlučnou horní hranicí.

<a id="symbol-c80d3d7142a1226c"></a>
### MealEventRepository.search

Identita `SYMBOL-c80d3d7142a1226c`.

```python
search(self, user_id: int, q: str, limit: int=50) -> list[MealEvent]
```

Hledá část původního názvu nebo poznámky přes ILIKE ve vlastních nesmazaných událostech a vrací nejnovější do limitu.

**Účinky a omezení:** Diakritika se neodstraňuje. Procento a podtržítko v dotazu zůstávají SQL zástupnými znaky. Prázdný výraz vede k obecnému vzoru procento-procento.

**Návaznosti:** Router hlídá délku před oříznutím, služba pak jen ořízne a omezí počet.

<a id="symbol-ffad64a5771df165"></a>
### MealEventRepository.create

Identita `SYMBOL-ffad64a5771df165`.

```python
create(self, user_id: int, idempotency_key: str, meal_name_snapshot: str, timestamp: datetime, portion_value: float, portion_unit: str, meal_id: Optional[int]=None, category_snapshot: Optional[str]=None, note: Optional[str]=None, source: str='web', nutrition: Optional[dict]=None) -> MealEvent
```

Nejprve hledá existující kombinaci uživatele a idempotency_key. Při shodě vrátí původní řádek bez přepsání snímků; jinak vloží novou událost a provede flush/refresh.

**Účinky a omezení:** Hledání nevyřazuje smazané řádky: opakování klíče může vrátit tombstone. Není zde atomický upsert ani lokální řešení souběžné unikátní kolize; ochranu doplňuje databázový unikátní klíč.

**Návaznosti:** Služba nad vráceným řádkem pokračuje i při deduplikační shodě.

<a id="symbol-a0e12ade5d7337c4"></a>
### MealEventRepository.update

Identita `SYMBOL-a0e12ade5d7337c4`.

```python
update(self, event: MealEvent, **fields) -> MealEvent
```

Přiřadí předané atributy objektu a provede flush/refresh.

**Účinky a omezení:** Neověřuje vlastnictví ani seznam povolených polí samo; přijímá interní důvěryhodné volání služby. Bez vlastního commitu.

**Návaznosti:** Validace a výběr měněných sloupců patří službě a schématu.

<a id="symbol-2224b0552cefaf3c"></a>
### MealEventRepository.soft_delete

Identita `SYMBOL-2224b0552cefaf3c`.

```python
soft_delete(self, event: MealEvent) -> None
```

Zapíše současný UTC do deleted_at a flushne změnu.

**Účinky a omezení:** Sama neodpojí dávky ani neodstraní odvozená data. Na rozdíl od komentáře „never hard-delete“ existuje samostatná retenční cesta cleanup_deleted.

**Návaznosti:** Služba ve stejné transakci volá invalidate_derived_for_meal.

<a id="symbol-0f4b99076e6bdd0e"></a>
### MealEventRepository.invalidate_derived_for_meal

Identita `SYMBOL-0f4b99076e6bdd0e`.

```python
invalidate_derived_for_meal(self, user_id: int, meal_event_id: int) -> None
```

Smaže vlastní meal_responses, missed_bolus_events a meal_protocols patřící dané události a načte navázané vlastní dávky.

**Účinky a omezení:** Každou dávku odpojí přes set_dose_meal_link, aby se vyčistily i odvozené sacharidové snímky, potom flushne. Vše je bez commitu a s filtrem uživatele; při chybě může volající vrátit celou mazací transakci.

**Návaznosti:** Pouhý update deleted_at neaktivuje FK ondelete; tuto práci proto nelze vynechat. Přesný význam odpojení je popsán v párování dávek.

<a id="symbol-6c4bbd9176f830b0"></a>
### MealEventRepository.get_last_for_user

Identita `SYMBOL-6c4bbd9176f830b0`.

```python
get_last_for_user(self, user_id: int) -> Optional[MealEvent]
```

Vybere nejnovější vlastní nesmazanou událost s limitem jedna.

**Účinky a omezení:** Shodné časy nemají druhý pořadový klíč. Bez záznamu vrací None.

**Návaznosti:** Obaluje jej MealEventService.get_last.

<a id="symbol-9b76d9176f23d2d8"></a>
### MealEventRepository.cleanup_deleted

Identita `SYMBOL-9b76d9176f23d2d8`.

```python
cleanup_deleted(self, older_than_days: int=90) -> int
```

Fyzicky odstraní události se smazáním starším než zadaný počet dní, výchozích 90. Vrátí počet smazaných řádků.

**Účinky a omezení:** Nemá filtr uživatele a je to interní globální úklid; hranice je přísné deleted_at < cutoff. Bez commitu. Počet dní zde není validován. Neprovádí souborový úklid fotografií.

**Návaznosti:** Přítomnost této metody neprokazuje její naplánované volání. Provozní cleanup_tasks má vlastní obdobné tělo a samostatnou orchestraci.

<a id="symbol-ee2f867f5bf5a799"></a>
### MealEventRepository.list_changes

Identita `SYMBOL-ee2f867f5bf5a799`.

```python
list_changes(self, user_id: int, *, after_change_txid: Optional[int]=None, after_change_seq: int=0, limit: int=501, watermark: Optional[ChangeWatermark]=None) -> list[MealEvent]
```

Deleguje výběr změn na kanonický keyset helper s uživatelem, dvojicí kurzoru a volitelným watermarkem.

**Účinky a omezení:** Přenáší také tombstones; není to seznam podle času jídla. Výchozí limit 501 slouží stránkovanému feedu.

**Návaznosti:** Pravidla bezpečného pořadí zápisů a hranice stránky vysvětluje technická kapitola feed-zmen.

## Test odstranění sacharidového snímku po smazání události

<a id="meal-delete-carb-snapshot-testy-modul"></a>
### Modul `test_meal_delete_carb_snapshot_2026_07.py`

**Účel a souvislosti:** Soubor `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 1–155, obsahuje jeden regresní test propojení jídelní události, dávky a vybraných polí exportu. Nejprve připraví událost a navázanou dávku, potom výslovně volá [měkké smazání události](#symbol-2224b0552cefaf3c) i [odstranění odvozených vazeb](#symbol-0f4b99076e6bdd0e). Zamýšleným výsledkem testu je zachovaný řádek exportu s očekávaným množstvím dávky, ale bez sacharidového snímku, a vyprázdněné vazební i snímkové atributy dávky.

Nejde o smazání katalogové předlohy `Meal`. Tělo scénáře předává repozitáři vybraný objekt `MealEvent`; samotné názvy souboru a testu tuto hranici nevysvětlují. Produkční karty výše mají vlastní dřívější zdrojový stav. Tento oddíl popisuje současný text testu, ne nový přezkum těl importovaného repozitáře, exportu nebo modelů. Výživové souvislosti mají vlastní [referenci snímků](vyziva-snimky.md), obecné vrstvy důkazu vysvětluje [čtenářský přehled testů](../../vyvoj/testy-jidla-a-prihlaseni.md).

**Struktura, vstupy a výstup:** Modul má sedm deklarací funkcí: jednu fixture, pět pomocníků a jeden test. Pět deklarací je synchronních, dvě asynchronní. Osm katalogových kontextů tvoří těchto sedm původních symbolů a souborový kontext; nejde o osm testů nebo nových produkčních funkcí. Importuje asyncio, pytest, časové typy, SQLAlchemy a šest ORM modelů, dále repozitář událostí a `_insulin_rows`. Těla závislostí zůstávají v tomto přezkumu nepřečtená.

**Importní účinky:** Už případný import vyhodnocuje dekorátory, vytváří sdílené `_DDL_META = MetaData()` a šestkrát volá `_portable` pro tabulky `Meal`, `MealEvent`, `InsulinDose`, `MealResponse`, `MissedBolusEvent` a `MealProtocol`. Také váže skryté testovací UID a pevný čas s UTC zónou. Přizpůsobení metadat tedy není odložené až do spuštění testu. Chyba importu, registrace či úpravy některé tabulky může zanechat rozpracovaný globální stav; vlastní obnova zde není.

**Stav ověření a hranice:** Soubor nebyl importován, sbírán pytestem ani spuštěn. Všechny níže popsané kontroly představují záměr zdrojového textu, `NOT_EXECUTED`. Hodnoty testovací dávky, sacharidů, porcí, identit, času, databázové adresy a vraceného SQL typu zůstaly skryté. Značka kompilátoru pro SQLite sama neprokazuje skutečné připojení do paměťové databáze, její izolaci ani shodu s produkčními omezeními. Žádný skutečný SQL příkaz, klient nebo databázová operace v tomto přezkumu neproběhly.

<a id="symbol-60e5c5e79397f13b"></a>
### `setup_schema` — Fixture s rozsahem relace

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 36–38; `()`.

**Vstupy, postup a výstup:** Na ř. 35 je dekorátor `pytest.fixture(scope="session")`; vlastní tělo jen předá řízení pomocí `yield` bez hodnoty a po běžném pokračování skončí. Výsledkem předání je `None`. Nemá výslovný argument `autouse`.

**Účinky, návaznosti a meze:** Ve vlastním těle nejsou příkazy pro vytvoření nebo odstranění schématu ani databázové volání. Název či komentář neprokazují přepsání jiné fixture nebo skutečné použití při sběru. Vlastní `finally`, obnova po chybě a časové řízení nejsou uvedeny; další fixtures a plánování závisí na nepřečteném prostředí pytest.

<a id="symbol-2a1022ec658e0372"></a>
### `_jsonb_on_sqlite` — Kompilační pomocník pro JSONB

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 42–44; `(type_, compiler, **kw)`.

**Vstupy, postup a výstup:** Dekorátor `compiles(JSONB, "sqlite")` určuje softwarovou značku dialektu. Tělo ignoruje přijaté argumenty a vrací jeden pevný řetězcový literál určený kompilátoru. Jeho přesná hodnota SQL typu v tomto výkladu zůstává skrytá.

**Účinky, návaznosti a meze:** Samotné tělo pomocníka neprovádí DB ani čekání; registrace dekorátoru by ale proběhla už při importu. Chybu registrace, vyvolání či zpracování výsledku vlastní funkce nezachytává. Z tohoto textu nelze potvrdit skutečný vykreslený SQL příkaz, připojení do SQLite nebo kompatibilitu produkčních tabulek; importovaná implementace kompilátoru nebyla prověřena.

<a id="symbol-eb5c5077a553d350"></a>
### `_portable` — Přizpůsobení tabulkových metadat

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 50–64; `(table)`.

**Vstupy, postup a výstup:** Přijímá objekt tabulky. Zavolá `table.to_metadata(_DDL_META)` a výsledek uloží do `t`. Ze snímku kolekce omezení vybere instance `CheckConstraint` a `ForeignKeyConstraint` a postupně je odstraní pomocí `discard`. Každému sloupci nastaví `foreign_keys` na novou prázdnou množinu. Vrací upravené `t`.

**Účinky, návaznosti a meze:** Mění vrácenou tabulku a její sloupce ve sdíleném metadatovém prostoru. Výběr omezení do samostatného seznamu odděluje procházení od následné změny kolekce. Šest volání pro `_TABLES` proběhne už při případném importu. Chyba převodu, atributu, typu či přiřazení může zanechat část změn; rollback a ochrana souběhu zde nejsou. Chování kopírování nebo opětovného použití při kolizi jmen závisí na nepřečteném `to_metadata`, proto není tvrzena absolutní nedotčenost původních objektů. Odstraněná omezení současně omezují důkazní hodnotu scénáře vůči produkční DB.

<a id="symbol-1ed75961caf0a1e4"></a>
### `_seed` — Příprava navázané události a dávky

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 80–108; `async (session: AsyncSession) -> tuple[int, int]`.

**Vstupy, postup a výstup:** Přijme session a uvnitř těla importuje `set_dose_meal_link`. Vytvoří katalogové `Meal`, přidá je a provede flush; poté obdobně vytvoří `MealEvent` s vazbou na `meal.id`. Následuje `InsulinDose`, další přidání a flush, pak `await set_dose_meal_link(session, dose, event)` a závěrečný flush. Vrací dvojici `event.id, dose.id`, nikoli identifikátor katalogové předlohy.

**Účinky, návaznosti a meze:** Jde o tři přidání ORM objektů a čtyři výslovná volání flush, navíc účinky importovaného pomocníka. Při skutečném vykonání by šlo o databázovou práci, nikoli jen o seznam náhrad v paměti. Vlastní commit, rollback či retry zde nejsou. Selhání konstrukce, importu, flush nebo navázání přeruší postup a předchozí změny mohou zůstat rozpracované v předané transakci. Hodnoty porcí, živin, dávky, identity a příznaků fixture zůstávají skryté. Událost používá pevné `NOW`, dávka časový posun o skrytou hodnotu; neprobíhá vlastní čtení systémových hodin. Algoritmus propojení a výchozí hodnoty modelů nebyly z tohoto souboru odvozeny.

<a id="symbol-95c5a263d298a391"></a>
### `_run` — Synchronní vstup do asynchronního scénáře

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 111–112; `(coro)`.

**Vstupy, postup a výstup:** Předanou hodnotu přímo předá do `asyncio.run(coro)` a vrátí jeho výsledek. Jediný test zde tímto způsobem předává `_scenario()`. Funkce nevytváří protokol PASS a nezkoumá pouze popis korutiny.

**Účinky, návaznosti a meze:** Při skutečném zavolání by řídila provádění celé korutiny včetně DB účinků. Nemá vlastní timeout, zachycení výjimky, úklid ani opakování. Chyba běhového prostředí, vstupu či korutiny se šíří ven a dřívější účinky scénáře tím nejsou odvolány. Kompatibilita s konkrétním nastavením smyčky pytest nebyla vykonáním ověřena.

<a id="symbol-7045a49ddc0ee02f"></a>
### `_scenario` — Databázový scénář před a po smazání

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 115–140; `async ()`.

**Vstupy, postup a výstup:** Vytvoří engine se skrytou adresou. V kontextu `engine.begin()` postupně prochází šest připravených tabulek a vyčkává na `conn.run_sync(t.create)`. Poté nastaví sessionmaker s `expire_on_commit=False` a `autoflush=False`. Uvnitř session vyčká na `_seed`, načte dávku a kontroluje její sacharidový snímek proti skryté hodnotě. Zavolá `_insulin_rows(session, UID)` a kontroluje `before[0]["carbs"]` proti další skryté očekávané hodnotě.

**Účinky, návaznosti a meze:** Pak vytvoří `MealEventRepository(session)`, načte událost podle vráceného ID, vyčká na `soft_delete(ev)`, `invalidate_derived_for_meal(UID, event_id)` a výslovný commit. Znovu načte exportní řádky, synchronně zavolá `session.expire_all()`, načte dávku znovu a vrátí `after, dose`. Návratová dvojice se vyhodnotí uvnitř kontextu session; před předáním volajícímu se tento kontext opouští. Dostupnost všech ORM atributů po jeho opuštění nelze bez znalosti skutečného stavu objektu zaručit.

**Chyby a částečný stav:** Účinky zahrnují engine, vytváření tabulek, naplnění dat, dvě volání exportního pomocníka, mazací kroky, commit a opětovné načtení. Vlastní `finally`, výslovný rollback ani `engine.dispose()` nejsou uvedeny. Kontexty řídí část životního cyklu spojení a session, jejich knihovní úklid však nebyl prověřen. Chyba před commitem a chyba exportu či opuštění kontextu po commitu mají odlišné důsledky: pozdější chyba sama nevrací již potvrzené změny. Není tvrzeno odstranění databáze nebo izolace celého běhu.

**Čas a odlišné vyhodnocování:** Kroky běží postupně bez vlastního timeoutu, retry a souběžné transakce. Při `-O` dvě vstupní kontroly pomocí `assert` zmizí; vytváření tabulek, naplnění, obě exportní volání, mazání, commit i načtení zůstávají. Odstraněná CHECK/FK omezení a nepřečtené importované metody brání vydávat scénář za plný důkaz produkční integrity.

<a id="symbol-6ce214f0ecccc81b"></a>
### `test_soft_delete_clears_carb_snapshot_from_ml_export` — Zamýšlené koncové kontroly

**Umístění a ručně přepsaný prototyp:** `backend/tests/test_meal_delete_carb_snapshot_2026_07.py`, ř. 143–155; `()`.

**Vstupy, postup a výstup:** Bez parametru fixture zavolá `_run(_scenario())` a rozbalí výsledek na `after, dose`. Očekává právě jeden exportní řádek, shodu `after[0]["amount"]` se skrytou testovací hodnotou dávky a `after[0]["carbs"] is None`. Následně vyžaduje `None` pro `dose.meal_event_id`, `dose.meal_carbs_snapshot` a `dose.meal_carbs_snapshot_at`. Při dokončení implicitně vrací `None`.

**Účinky, návaznosti a meze:** Tím odděluje zachování vybraného exportního řádku a množství dávky od zrušení sacharidového kontextu a vazby. Nekontroluje všechna pole exportu, obecnou redakci, klinickou správnost ani fyzické odstranění všech souvisejících záznamů. Hodnoty výchozího snímku a množství nebyly zveřejněny ani nezávisle přepočteny. Shoda skrytého očekávaného množství s hodnotou použitou při přípravě dat nebyla tímto čtením nezávisle porovnána. Název testu je jeho záměrem, ne výsledkem nového spuštění.

**Chyby a částečný stav:** Selhání scénáře či rozbalení nastane před těmito kontrolami. Běžně nejprve selže nesprávná délka seznamu, takže při prázdném výstupu nenásleduje kontrola prvního řádku. Chyba klíče, atributu nebo diagnostiky může předcházet chybě assertu či ji nahradit; první neúspěšná kontrola zastaví další. Při `-O` zůstane scénář i rozbalení dvojice, ale všechny koncové asserty včetně výrazů pro délku, indexy a atributy odpadají. Vlastní čekání či opakování test nezavádí.

### Co tento testový výklad dokládá

Text dokládá, jak jeden konkrétní test skládá přípravu dat, dvě repozitářová volání a vybrané kontroly exportu a dávky. Nejde o doklad skutečného PASS, izolovaného spuštění DB, celé implementace `_insulin_rows` ani pravidel léčby. Záměr testu se nesmí zaměnit za nový audit produkčních závislostí. Původní produkční karty, jejich zdrojové epochy a starší důkazy zůstávají oddělené.

