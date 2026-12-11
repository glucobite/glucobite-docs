# Reference serveru zásob

[Reference](../README.md) · [Technický popis](../../technika/zasoby.md) · [API](../../api/operace/supplies.md)

Všech 19 vlastních definic routeru zásob včetně vnořeného výpočtu. Ověření:109 syntetických kontrol původních definic nad paměťovou databází a výslovnými náhradami chyb; HTTP server ani souběh PostgreSQL se nespouštěly.

## Modul `backend/routers/supplies.py`

<a id="symbol-709df2a90a03e574"></a>
### `_normalize_idempotency_key`

**ID:** `SYMBOL-709df2a90a03e574` · **Umístění:** `backend/routers/supplies.py:76`

```python
_normalize_idempotency_key(raw: Optional[str]) -> Optional[str]
```

Připraví volitelný klíč pro rozpoznání opakované skladové operace.

**Vstupy, výsledek, účinky a meze:** raw je string nebo None. Ořízne krajní mezery; neprázdný výsledek nejvýše 100 znaků vrací beze změny, jinak None. U dlouhého neprázdného klíče loguje pouze délku. Neodmítne požadavek: ignorovaný klíč způsobí stejný režim jako chybějící hlavička, takže opakování může znovu změnit množství. Používají consume a restock před transakcí.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-7fe814c74dbdece3"></a>
### `_find_receipt`

**ID:** `SYMBOL-7fe814c74dbdece3` · **Umístění:** `backend/routers/supplies.py:88`

```python
_find_receipt(db: AsyncSession, supply_id: int, key: str) -> Optional[SupplyOperationReceipt]
```

Najde účtenku jedné operace uvnitř konkrétní zásoby.

**Vstupy, výsledek, účinky a meze:** db, supply_id a normalizovaný key: SELECT filtruje obě hodnoty a vrací scalar_one_or_none. Vlastnictví zde nekontroluje, předchází mu _get_owned. Unique(supply_id,key) je databázová vazba. Chyby dotazu propouští; účtenku samo nevytváří ani neuklízí. Stejný klíč může existovat u jiné zásoby.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-53e1de1133a7caed"></a>
### `_receipt_conflict`

**ID:** `SYMBOL-53e1de1133a7caed` · **Umístění:** `backend/routers/supplies.py:100`

```python
_receipt_conflict() -> HTTPException
```

Sestaví jednotnou chybu pro opětovné použití klíče k jiné změně.

**Vstupy, výsledek, účinky a meze:** Bez vstupů vrací HTTPException 409 s detail idempotency_key_reused_for_different_operation. Samo výjimku nevyhazuje ani neprovádí rollback; vyhazují ji větve _apply_supply_operation před zápisem nebo po zotavení z IntegrityError.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-9ba7b8bdc9e387e9"></a>
### `_apply_supply_operation`

**ID:** `SYMBOL-9ba7b8bdc9e387e9` · **Umístění:** `backend/routers/supplies.py:107`

```python
_apply_supply_operation(db: AsyncSession, supply_id: int, user_id: int, *, operation: Literal['consume', 'restock'], amount: float, key: Optional[str]) -> tuple[UserSupply, bool]
```

Provede jeden odečet nebo doplnění a případně uloží účtenku opakování.

**Vstupy, výsledek, účinky a meze:** Vstupy db, vlastněné supply_id/user_id, operation consume/restock, amount a již normalizovaný key. Zamkne zásobu přes FOR UPDATE. Existující účtenka se stejnou operací a rozdílem částky nejvýše 1e-9 vrací současný řádek a True bez dalšího commitu; rozdíl vyvolá 409. Nový consume ořízne množství dolů na 0, restock nahoru na 10000; aktualizuje čas a s klíčem ukládá požadované amount i při menší skutečné změně vlivem ořezu. Commit zahrnuje změnu i účtenku, potom refresh a False. Při IntegrityError rollback, nové ověření vlastníka a účtenky: shoda vrací replay, rozdíl 409, absence původní výjimku. Není to obecný validátor přímých interních vstupů: jiné operation spadne do větve restock. Souběh PostgreSQL nebyl spuštěn; doložen SQL zámek a izolované chybové větve.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-90969d5b08c69fa2"></a>
### `SupplyCreate`

**ID:** `SYMBOL-90969d5b08c69fa2` · **Umístění:** `backend/routers/supplies.py:157`

```python
SupplyCreate(FiniteFloatModel)
```

Popíše vstup založení skladové položky.

**Vstupy, výsledek, účinky a meze:** Povinné kind insulin/sensor a quantity 0–10000; počet smí být zlomkový. Volitelný label do 100 znaků, units_per_item 1–10000 IU, days_per_item celé 1–90, insulin_type rapid/long, low_threshold 0–10000, auto_track boolean; nepovinná pole přijímají null. FiniteFloatModel odmítá NaN a nekonečno. Default prahu podle druhu a True pro auto_track nastavuje až handler; sensor tam ztratí insulin_type. Nadbytečná pole se ignorují. Model nevypočítává výdrž.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-5b8e23ba743693fc"></a>
### `SupplyUpdate`

**ID:** `SYMBOL-5b8e23ba743693fc` · **Umístění:** `backend/routers/supplies.py:169`

```python
SupplyUpdate(FiniteFloatModel)
```

Vyjádří částečnou úpravu existující položky.

**Vstupy, výsledek, účinky a meze:** Stejná omezení jako při založení, ale bez kind a všechna pole jsou nepovinná i nullable. exclude_unset odliší nepředaný údaj od explicitního null. Null u quantity, low_threshold a auto_track projde modelem, ale odporuje NOT NULL v databázi; handler tuto chybu nepřevádí na validační 422. Kind jako extra pole se ignoruje. Typ inzulinu na sensor při úpravě neočišťuje.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-8b5f5cbe34a3df07"></a>
### `SupplyRestock`

**ID:** `SYMBOL-8b5f5cbe34a3df07` · **Umístění:** `backend/routers/supplies.py:179`

```python
SupplyRestock(FiniteFloatModel)
```

Omezí kladný přírůstek při doplnění.

**Vstupy, výsledek, účinky a meze:** amount je konečné číslo větší než 0 a nejvýše 10000, výchozí 1. Model kontroluje přírůstek, nikoli budoucí celkový stav. Ten helper ořízne na 10000. Nepřítomné tělo nebo null řeší endpoint stejně jako přírůstek 1; libovolný záporný odečet sem nepatří.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-699f07180d8fd9a3"></a>
### `SupplyResponse`

**ID:** `SYMBOL-699f07180d8fd9a3` · **Umístění:** `backend/routers/supplies.py:184`

```python
SupplyResponse(BaseModel)
```

Vrátí uloženou položku spolu s vypočteným stavem.

**Vstupy, výsledek, účinky a meze:** Obsahuje id, kind, label, quantity, obě kapacity, insulin_type, low_threshold, auto_track, updated_at, is_low, days_left, reserve_iu, avg_daily, avg_daily_use a idempotent_replay. Nezveřejňuje user_id ani created_at. Neznámé veličiny zůstávají null; obě avg pole jsou stejné. Výchozí replay False mění jen consume/restock. Volitelná kapacita může být null i při výpočtu s fallbackem. Jde o Pydantic kontrakt odpovědi, nikoli důkaz skutečné fyzické zásoby.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-a9d3d92fcece2c70"></a>
### `_InsulinAverages`

**ID:** `SYMBOL-a9d3d92fcece2c70` · **Umístění:** `backend/routers/supplies.py:207`

```python
_InsulinAverages(NamedTuple)
```

Přenese tři samostatné průměry z jediného dotazu.

**Vstupy, výsledek, účinky a meze:** NamedTuple rapid, long a total, každá složka float nebo None. Rapid/bazál mají vlastní množiny dní s daty, total navíc zahrnuje mixed. Proto total obecně není součet obou průměrů. Žádnou validaci nebo dotaz třída sama nedělá.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-b0d4f922e3bf4348"></a>
### `_avg_daily_insulin`

**ID:** `SYMBOL-b0d4f922e3bf4348` · **Umístění:** `backend/routers/supplies.py:217`

```python
_avg_daily_insulin(db: AsyncSession, user_id: int) -> _InsulinAverages
```

Spočítá denní spotřebu jednotlivých typů pro odhad skladové výdrže.

**Vstupy, výsledek, účinky a meze:** db a user_id: jedním dotazem vybere vlastní nesmazané a neprostřikové dávky s timestamp >= UTC now minus 14 dní. Horní časovou mez nemá. Sdílené filtry rozlišují rychlé, bazální a celkové typy; bez explicitní časové zóny se použije Europe/Prague. Denní součty a jejich průměry se zvlášť zaokrouhlí na desetinu; dělí se počtem zastoupených dní, nikoli 14. Vrací _InsulinAverages, prázdná/nekladná složka None. Chyby dotazu propouští, v mutačních handlerech tento dotaz následuje až po commitu.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-50ad93417bf7a546"></a>
### `_avg_daily_insulin._avg`

**ID:** `SYMBOL-50ad93417bf7a546` · **Umístění:** `backend/routers/supplies.py:237`

```python
_avg(daily: dict) -> Optional[float]
```

Převede denní součty na použitelný kladný průměr.

**Vstupy, výsledek, účinky a meze:** daily je mapa místního data na již zaokrouhlené jednotky. Prázdná mapa vrací None; jinak volá avg_tdd_from_daily a přijme pouze pravdivý kladný výsledek. Nulová i drobná hodnota zaokrouhlená na nulu vrací None. Nula tedy nezpůsobí dělení nulou při výpočtu výdrže. Neurčuje dostupnost historie ostatních typů.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-58638b7c76d6de95"></a>
### `_to_response`

**ID:** `SYMBOL-58638b7c76d6de95` · **Umístění:** `backend/routers/supplies.py:250`

```python
_to_response(s: UserSupply, avgs: Optional[_InsulinAverages]) -> SupplyResponse
```

Sestaví odhad výdrže a příznak docházející zásoby.

**Vstupy, výsledek, účinky a meze:** s je databázový řádek, avgs volitelné průměry. Sensor: dny round(quantity*(days_per_item or 14),1), nízký stav podle quantity <= low_threshold. Insulin: rezerva round(quantity*(units_per_item or 300),1), výběr rapid/long/total podle typu, dny round(reserve/avg,1) jen pro kladný průměr. Nízký stav se porovnává až ze zaokrouhlených dní; quantity <= 0 jej vynutí i bez průměru. Jinak chybějící spotřeba znamená days_left=None a is_low=False. Neznámý druh nevypočítá nic. Původní kapacity vrací beze změny včetně null. Funkce nemění databázi.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-d4da30eeeccf9cf2"></a>
### `_get_owned`

**ID:** `SYMBOL-d4da30eeeccf9cf2` · **Umístění:** `backend/routers/supplies.py:304`

```python
_get_owned(db: AsyncSession, supply_id: int, user_id: int, *, for_update: bool=False) -> UserSupply
```

Ověří existenci a vlastnictví před přístupem ke konkrétní zásobě.

**Vstupy, výsledek, účinky a meze:** db, supply_id, user_id a volitelný for_update=False. SELECT vyžaduje současně ID i účet; při for_update přidá řádkový zámek. Chybějící i cizí řádek mají stejnou 404 supply_not_found. Vrací objekt UserSupply, sám neprovádí commit. Obyčejný PATCH/DELETE tuto cestu volají bez zámku, consume/restock se zámkem.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-5b3106d0dbf1502b"></a>
### `list_supplies`

**ID:** `SYMBOL-5b3106d0dbf1502b` · **Umístění:** `backend/routers/supplies.py:330`

```python
list_supplies(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> list[SupplyResponse]
```

Načte sklad přihlášeného uživatele v pevném pořadí.

**Vstupy, výsledek, účinky a meze:** Z dependency current_user vezme id, db provede filtrovaný SELECT a pořadí kind/id. Pokud je alespoň jeden insulin, jednou načte všechny průměry pro celé zobrazení; čistě senzorový či prázdný seznam druhý dotaz nepotřebuje. Vrací seznam SupplyResponse, prázdný seznam je platný úspěch. Chyba dotazu nebo převodu přeruší celou odpověď.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-1f7cb1bbf21c2b75"></a>
### `create_supply`

**ID:** `SYMBOL-1f7cb1bbf21c2b75` · **Umístění:** `backend/routers/supplies.py:352`

```python
create_supply(body: SupplyCreate, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> SupplyResponse
```

Založí vlastní skladovou položku a dopočítá její stav.

**Vstupy, výsledek, účinky a meze:** SupplyCreate, current_user a db. Owner vždy z přihlášení. Neuvedený/null práh dostane sensor 2 kusy nebo insulin 14 dní, auto_track dostane True; explicitní False/0 se zachovají. Sensor ukládá insulin_type None. Přidá řádek, commit, refresh a log; pro insulin teprve potom dotaz spotřeby. Výsledek 201 SupplyResponse. Nemá účtenku, takže opakování po chybě odpovědi může vytvořit druhý řádek. DB a následné chyby nejsou lokálně zachyceny.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-a1f1f47edd95f044"></a>
### `update_supply`

**ID:** `SYMBOL-a1f1f47edd95f044` · **Umístění:** `backend/routers/supplies.py:391`

```python
update_supply(supply_id: int, body: SupplyUpdate, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> SupplyResponse
```

Zapíše pouze výslovně předaná pole vlastněné položky.

**Vstupy, výsledek, účinky a meze:** supply_id, SupplyUpdate, current_user a db. Po _get_owned nastaví model_dump(exclude_unset=True) včetně null a vždy updated_at=UTC now. Commit/refresh/log proběhne i pro prázdné tělo. Inzulinový průměr a odpověď následují po uložení. Kind změnit nelze; insulin_type u senzoru zůstane bez očištění. Chyby NOT NULL nebo následného výpočtu propouští; ochranu účtenkou nemá. Současná běžná úprava množství nevyužívá stejný row-lock protokol jako consume/restock.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-7b251535dd100c2b"></a>
### `delete_supply`

**ID:** `SYMBOL-7b251535dd100c2b` · **Umístění:** `backend/routers/supplies.py:419`

```python
delete_supply(supply_id: int, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Natrvalo odstraní vlastněnou položku ze skladu.

**Vstupy, výsledek, účinky a meze:** supply_id, current_user a db. Po ověření vlastnictví delete a commit, potom log. HTTP deklarace je 204 bez těla. Cizí/chybějící ID 404; druhé smazání téhož ID rovněž 404. Databázový FK odstraní navázané účtenky. Historii dávek handler nemění; nejde o pohyb zboží nebo záznam podání.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-4162c29416621595"></a>
### `consume_supply`

**ID:** `SYMBOL-4162c29416621595` · **Umístění:** `backend/routers/supplies.py:432`

```python
consume_supply(supply_id: int, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db), idempotency_key: Optional[str]=Header(None, alias='Idempotency-Key')) -> SupplyResponse
```

Odečte jeden zásobní kus při výměně nebo načetí náplně.

**Vstupy, výsledek, účinky a meze:** supply_id, current_user, db a hlavička Idempotency-Key. Normalizuje klíč a zavolá _apply_supply_operation s consume a amount=1. Vrací 200 SupplyResponse s replay příznakem, množství nejméně nula. Tělo požadavku nevyužívá. Po commitu následují log, případný průměr inzulinu a sestavení odpovědi; selhání odpovědi neruší uložený odečet. Stejný platný klíč pak umožní bezpečné opakování; nový nebo ignorovaný klíč nikoli.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

<a id="symbol-03b66532f4435664"></a>
### `restock_supply`

**ID:** `SYMBOL-03b66532f4435664` · **Umístění:** `backend/routers/supplies.py:464`

```python
restock_supply(supply_id: int, body: Optional[SupplyRestock]=None, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db), idempotency_key: Optional[str]=Header(None, alias='Idempotency-Key')) -> SupplyResponse
```

Přičte zadané množství zásobních kusů.

**Vstupy, výsledek, účinky a meze:** supply_id, volitelný SupplyRestock, current_user, db a Idempotency-Key. Nepředané/null tělo znamená 1, jinak body.amount. Helper provede restock s horní mezí 10000 a účtenkou. Potom log, případný průměr a 200 SupplyResponse včetně replay. Stejný klíč s jiným přírůstkem nebo operací dává 409, vlastnictví 404. Ani zde následná chyba odpovědi nevrátí již potvrzený skladový pohyb.

**Souvislosti:** [Výpočet, transakce a navazující mobil](../../technika/zasoby.md), [matematická karta](../../medicina/vydrz-zasob.md), [kontrakty všech šesti operací](../../api/operace/supplies.md).

