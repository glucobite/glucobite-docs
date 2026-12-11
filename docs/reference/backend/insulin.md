# Inzulin: úplná reference příjmu, oprav, mazání a štítků

[Reference](../README.md) · [Výklad a souvislosti](../../api/insulin.md)

Vlastník: serverový příjem a správa inzulinových záznamů. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

105 kontrol vykonalo původní schémata, službu, repository a přímé handlery. SQL, omezení a savepointy běžely v RAM SQLite na minimálních modelech s UTC adaptérem. Vybrané původní linkovací a pizza helpery rovněž vykonány. Audit, konfigurace per, automatické párování, přestavby, úlohy, HTTP závislosti a okamžité async čekání byly výslovné náhrady. Nejde o integrační zkoušku PostgreSQL, telefonu ani léčebné vhodnosti.


## `backend/schemas/insulin.py` — celý modul


<a id="symbol-98967e079e88bc41"></a>

### `validate_dose_timestamp`

Identita `SYMBOL-98967e079e88bc41`.

```python
validate_dose_timestamp(timestamp: datetime | None) -> datetime | None
```

Vrací None nebo čas nejvýše dvě minuty v budoucnosti vůči serverovým hodinám; překročení odmítne CasZBudoucnostiError.

**Účinky, chyby a čas:** Čisté porovnání, bez minulého věkového limitu. Pásmo a přítomnost řeší pole konkrétního modelu.

**Návaznosti a ověření:** Používají nový batch i PATCH. Přesná hranice dvou minut a překročení skutečně vykonány s řízenými hodinami.


<a id="symbol-f9bc84ed45ab17f3"></a>

### `InsulinDoseItem`

Identita `SYMBOL-f9bc84ed45ab17f3`.

```python
InsulinDoseItem(FiniteFloatModel)
```

Model jedné dávky: konečných 0,1–300 U, známý typ, jméno, čas s pásmem, zdroj, klíč, metadata, prostřik a záměr update_existing.

**Účinky, chyby a čas:** Pydantic validace, bez DB. Typ rapid/long/slow/mixed, ale source a subtype jsou délkově omezené obecné řetězce. Běžné typové konverze nejsou striktně vypnuty.

**Návaznosti a ověření:** Přímý příjem i starší bulk sync sdílejí schéma, nikoli stejné provedení oprav. Prostřik default False a update_existing default False.


<a id="symbol-befe20da513061ec"></a>

### `InsulinDosesBatchCreate`

Identita `SYMBOL-befe20da513061ec`.

```python
InsulinDosesBatchCreate(BaseModel)
```

Vnější pole doses s 1–500 libovolnými prvky; každý se validuje až v příjmové službě.

**Účinky, chyby a čas:** Vadná položka sama neodmítne celé tělo; prázdné či příliš dlouhé pole je vnější validační chyba.

**Návaznosti a ověření:** Mobilní POST s dílčími výsledky, zachováním původních indexů a pokračováním platných položek.


<a id="symbol-8e47d90c48e5c819"></a>

### `InsulinDosesBatchResponse`

Identita `SYMBOL-8e47d90c48e5c819`.

```python
InsulinDosesBatchResponse(BaseModel)
```

Počty přijetí/duplicit, seznam odmítnutí, počet validačních odmítnutí a mutation_ack_version s výchozí 1.

**Účinky, chyby a čas:** Serializace bez uložení; seznam odmítnutí záměrně přijímá starší index/reason i novější code/permanent.

**Návaznosti a ověření:** Verze 1 potvrzuje kontrakt explicitních neodmítnutých oprav před odpovědí. Opravená existující dávka zvyšuje duplicate_count, zvláštní updated_count tento výstup nemá.


<a id="symbol-12c8afb7cd67ca14"></a>

### `InsulinDoseRead`

Identita `SYMBOL-12c8afb7cd67ca14`.

```python
InsulinDoseRead(BaseModel)
```

Atributový výstup dávky, časů, zdroje, metadat, prostřiku, smazání a vazeb na jídlo/návrh.

**Účinky, chyby a čas:** Časy musejí mít pásmo; historické typy jsou obecný text. Neobsahuje pizza_label ani snímek sacharidů na dávce.

**Návaznosti a ověření:** Seznam, PATCH i feed změn; pizza odpověď se čte zvláštním endpointem. Původní serializace vykonána na syntetické RAM dávce.


## `backend/repositories/insulin_dose_repo.py` — celý modul


<a id="symbol-f3aa8ee679703cdd"></a>

### `InsulinDoseRepository`

Identita `SYMBOL-f3aa8ee679703cdd`.

```python
InsulinDoseRepository()
```

Vlastní základní vyhledání, vytvoření, časový seznam a delegaci změnového feedu inzulinu.

**Účinky, chyby a čas:** Session přebírá; samo necommitne. Další routerové mutace používají i přímé SQL mimo tuto třídu.

**Návaznosti a ověření:** InsulinService a kompatibilní SyncService; název ani komentář o jediném místě SQL nevylučují jiné dotazy.


<a id="symbol-847f36ae5ba39347"></a>

### `InsulinDoseRepository.__init__`

Identita `SYMBOL-847f36ae5ba39347`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží předanou session.

**Účinky, chyby a čas:** Bez SQL.

**Návaznosti a ověření:** Životní cyklus DB zajišťuje volající.


<a id="symbol-30024939762b1593"></a>

### `InsulinDoseRepository.get_by_idempotency_key`

Identita `SYMBOL-30024939762b1593`.

```python
get_by_idempotency_key(self, user_id: int, idempotency_key: str) -> Optional[InsulinDose]
```

Vyhledá přesnou dvojici účet/klíč a vrátí jeden řádek nebo None.

**Účinky, chyby a čas:** Čtecí SQL, zahrnuje i smazané dávky. Porušená jedinečnost může vyvolat chybu scalar_one_or_none.

**Návaznosti a ověření:** Replay proto automaticky nezakládá druhou dávku ani neobnovuje smazanou.


<a id="symbol-97096568d4f6d662"></a>

### `InsulinDoseRepository.create`

Identita `SYMBOL-97096568d4f6d662`.

```python
create(self, user_id: int, amount: float, insulin_type: str, insulin_name: str, timestamp: datetime, source: str, idempotency_key: str, pen_serial: Optional[str]=None, note: Optional[str]=None, insulin_subtype: Optional[str]=None, is_prime: bool=False, bolus_suggestion_id: Optional[int]=None) -> InsulinDose
```

Vytvoří ORM dávku z předaných hodnot, add/flush/refresh a vrátí ji.

**Účinky, chyby a čas:** DB zápis bez commitu; vlastní deduplikaci nemá. Chyby omezení předává volajícímu savepointu.

**Návaznosti a ověření:** Původní tělo vykonáno na minimálním RAM modelu se stejným rozsahem množství a jedinečností účtu/klíče.


<a id="symbol-abbc2d42729d8d50"></a>

### `InsulinDoseRepository.list_since`

Identita `SYMBOL-abbc2d42729d8d50`.

```python
list_since(self, user_id: int, since: Optional[datetime]=None, limit: int=500) -> list[InsulinDose]
```

Čte nesmazané dávky účtu, volitelně s timestamp striktně po since, vzestupně a s limitem.

**Účinky, chyby a čas:** Čtecí SQL; nefiltruje prostřik, typ ani budoucí čas a nemá druhý řadicí klíč ID.

**Návaznosti a ověření:** Historické GET, nikoli plný změnový feed. Synteticky doloženo přeskočení zbývajícího stejnočasového řádku při naivním pokračování samotným since.


<a id="symbol-7f02d9c1cffbdd3f"></a>

### `InsulinDoseRepository.list_changes`

Identita `SYMBOL-7f02d9c1cffbdd3f`.

```python
list_changes(self, user_id: int, *, after_change_txid: Optional[int]=None, after_change_seq: int=0, limit: int=501, watermark: Optional[ChangeWatermark]=None) -> list[InsulinDose]
```

Předá model, účet, dvojici transakce/pořadí, limit a vodoznak společnému helperu.

**Účinky, chyby a čas:** Delegace čtecího feedu včetně smazání.

**Návaznosti a ověření:** Při tvorbě dokumentace ověřeny předané argumenty; vlastní společné SQL má samostatné ověření synchronizace.


## `backend/services/insulin_service.py` — celý modul


<a id="symbol-b75fd3cc6cd87b85"></a>

### `prestav_protokoly_po_prostriku`

Identita `SYMBOL-b75fd3cc6cd87b85`.

```python
prestav_protokoly_po_prostriku(db: AsyncSession, user_id: int, casy_davky: Iterable[datetime], meal_event_ids: Iterable[Optional[int]]=()) -> int
```

Zachovaný wrapper přestavby protokolů po změně prostřiku; předá časy/ID a důvod prostrik, vrátí počet přestavěných nebo nulu.

**Účinky, chyby a čas:** Delegovaná DB práce po commitu. Vlastní catch nemá a spoléhá na kontrakt sdílené bezpečné přestavby.

**Návaznosti a ověření:** Původní wrapper vykonán s explicitním výsledkem přestavby; celé vyhodnocení jídla se tím netestuje.


<a id="symbol-12c6e59b36d49004"></a>

### `InsulinService`

Identita `SYMBOL-12c6e59b36d49004`.

```python
InsulinService()
```

Koordinuje současný mobilní příjem a explicitní opravy dávek, přijetí, odmítnutí, audit a následné přepočty.

**Účinky, chyby a čas:** DB, logy a plánování; odděluje idempotentní replay od záměru opravit klinická pole.

**Návaznosti a ověření:** Na rozdíl od starého SyncService skutečně zpracuje update_existing pro množství, typ a čas.


<a id="symbol-52f0b6356a959311"></a>

### `InsulinService.__init__`

Identita `SYMBOL-52f0b6356a959311`.

```python
__init__(self, db: AsyncSession) -> None
```

Vytvoří repository a audit nad stejnou session.

**Účinky, chyby a čas:** Konstrukce bez SQL.

**Návaznosti a ověření:** Audit je v dokumentačním běhu explicitní náhrada, repository používá původní SQL.


<a id="symbol-855c6e5d34e6a4ec"></a>

### `InsulinService.prijmi_z_mobilu`

Identita `SYMBOL-855c6e5d34e6a4ec`.

```python
prijmi_z_mobilu(self, polozky: list[Any], user_id: int) -> tuple[int, int, list]
```

Validuje jednotlivé prvky, uchová jejich původní indexy a předá platné modely i dosavadní odmítnutí create_batch.

**Účinky, chyby a čas:** Validace a následná DB práce; chyby jednotlivých polí nepřehazují indexy odpovědi.

**Návaznosti a ověření:** Smíšený balík s neplatným množstvím, blízkou budoucností a None skutečně vykonán.


<a id="symbol-77194a1e3045291f"></a>

### `InsulinService.create_batch`

Identita `SYMBOL-77194a1e3045291f`.

```python
create_batch(self, items: list[InsulinDoseItem], user_id: int, *, _indexy: Optional[list[int]]=None, _odmitnuto_predem: Optional[list[RejectedItem]]=None) -> tuple[int, int, list]
```

Deduplikuje po účtu/klíči; nové dávky zapisuje v savepointu a izolovaně páruje. U existujících nejprve odmítne zakázanou opravu, potom mění výslovná klinická pole, prostřik a příslušné vazby.

**Účinky, chyby a čas:** Audituje nové dávky; commit při accepted nebo updated. Poté IOB, opětovné párování a protokoly. Existující změny nemají svůj celý savepoint: při chybě helperu může zůstat dílčí změna v session a pozdější commit ji uložit i přes odmítnutí.

**Návaznosti a ověření:** 105 kontrol dokumentačního ověření zahrnuje skutečné SQL/savepointy a konkrétní injektované selhání odpojení. Finální audit/commit i plánovač oprav mohou propustit chybu; aplikace neopravována.


<a id="symbol-29a5d0c2e9f95bef"></a>

### `InsulinService.create_batch.lambda#1`

Identita `SYMBOL-29a5d0c2e9f95bef`.

```python
lambda r
```

Vrací index odmítnutí jako klíč závěrečného řazení.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Sjednotí předběžné validační chyby a pozdější chyby uložení ve směru původního odeslaného pole.


<a id="symbol-36b1725514fd2b0c"></a>

### `InsulinService.list_since`

Identita `SYMBOL-36b1725514fd2b0c`.

```python
list_since(self, user_id: int, since: Optional[datetime]=None, limit: int=500)
```

Předá účet, since a limit repository.

**Účinky, chyby a čas:** Čtecí delegace bez vlastního filtru.

**Návaznosti a ověření:** GET seznamu a navazující klientské dohledání ID pro smazání.


## `backend/routers/insulin.py` — celý modul


<a id="symbol-45dec2ccd0f1a180"></a>

### `_service`

Identita `SYMBOL-45dec2ccd0f1a180`.

```python
_service(db: AsyncSession=Depends(get_db)) -> InsulinService
```

Z requestové session vytvoří InsulinService.

**Účinky, chyby a čas:** Konstrukce závislosti bez vlastního dotazu.

**Návaznosti a ověření:** Používají dávkový POST a seznam; přímá konstrukce skutečně vykonána.


<a id="symbol-511df6a33776dc40"></a>

### `create_doses_batch`

Identita `SYMBOL-511df6a33776dc40`.

```python
create_doses_batch(data: InsulinDosesBatchCreate, current_user=Depends(get_current_user), service: InsulinService=Depends(_service)) -> InsulinDosesBatchResponse
```

Předá surové pole a účet per-položkové službě, vrátí přijetí/duplicity/odmítnutí a počet odmítnutí s validačními kódy.

**Účinky, chyby a čas:** Zápisy delegované službě, HTTP 201. Deklaruje podmíněný souhlas care_analytics a autentizaci.

**Návaznosti a ověření:** Původní přímý handler a Pydantic odpověď vykonány s RAM službou; skutečné HTTP/auth/souhlasy byly nahrazeny.


<a id="symbol-62184151cb181b21"></a>

### `list_doses`

Identita `SYMBOL-62184151cb181b21`.

```python
list_doses(since: Optional[datetime]=Query(None, description='ISO8601 timestamp'), limit: int=Query(default=500, ge=1, le=1440), current_user=Depends(get_current_user), service: InsulinService=Depends(_service))
```

Vrátí časový seznam jako InsulinDoseRead, next_cursor=None a aktuální UTC server_time.

**Účinky, chyby a čas:** Čtení; query limit 1–1440, výchozí 500. since má obecný datetime, bez výslovného požadavku AwareDatetime.

**Návaznosti a ověření:** Neobsahuje pizza_label a nepředstavuje úplnou obnovu smazání; pro tu slouží V2 feed.


<a id="symbol-152f58f475440245"></a>

### `InsulinDoseUpdate`

Identita `SYMBOL-152f58f475440245`.

```python
InsulinDoseUpdate(FiniteFloatModel)
```

Částečný PATCH model množství, času, subtype, typu a prostřiku; None znamená ponechat původní pole.

**Účinky, chyby a čas:** Zakazuje NaN/Infinity, množství vyžaduje >0 a ≤100. Tím připouští i 0,05, které nevyhoví databázové dolní mezi 0,1.

**Návaznosti a ověření:** Rozpor schema/DB skutečně vykonán až do IntegrityError při commitu na RAM modelu. Čas používá stejnou budoucí mez dvě minuty.


<a id="symbol-d3c4f3c01a180f85"></a>

### `update_dose`

Identita `SYMBOL-d3c4f3c01a180f85`.

```python
update_dose(dose_id: int, body: InsulinDoseUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> InsulinDoseRead
```

Vyhledá vlastní dávku, zachytí starý čas, upraví neprázdná pole, případně odpojí prostřik; commitne, vytvoří odpověď, obnoví protokoly a naplánuje invalidaci.

**Účinky, chyby a čas:** 404 pro nenalezenou/cizí dávku; lookup nevylučuje smazané, ale PATCH je sám neoživí. I prázdné tělo commitne a invaliduje. Závěrečné create_task není v catch.

**Návaznosti a ověření:** Vykonán PATCH, nulová změna, oprava smazané dávky, účetní filtr a selhání plánovače až po uložení. Původní vstupní meze nejsou terapeutické doporučení.


<a id="symbol-28acdeccde1bb702"></a>

### `delete_dose`

Identita `SYMBOL-28acdeccde1bb702`.

```python
delete_dose(dose_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Vyhledá vlastní dávku, nastaví is_deleted, commitne a spustí obnovu protokolů i IOB invalidaci od původního času.

**Účinky, chyby a čas:** Soft delete, HTTP 204; opakované smazání existujícího řádku znovu commitne. Cizí/neexistující je 404. Nevyprazdňuje zde vazby.

**Návaznosti a ověření:** Vykonáno původní SQL a smazání. Závěrečné plánování stejně jako PATCH může při samotném selhání create_task propustit chybu po commitu.


<a id="symbol-7a09b6de9432460c"></a>

### `PizzaLabelUpdate`

Identita `SYMBOL-7a09b6de9432460c`.

```python
PizzaLabelUpdate(BaseModel)
```

Vyžaduje klíč pizza_label, jehož hodnota je ano, ne nebo null.

**Účinky, chyby a čas:** Validace bez I/O; prázdné tělo je chyba, null záměrně bere odpověď zpět.

**Návaznosti a ověření:** Rozlišuje „neodpověděl“ od výslovného označení korekce. Povinný klíč i nepovolený text ověřeny.


<a id="symbol-c5b426282e94d5c4"></a>

### `list_pizza_dotazy`

Identita `SYMBOL-c5b426282e94d5c4`.

```python
list_pizza_dotazy(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Vrátí položky z původního pizza_dotazy pro přihlášený účet.

**Účinky, chyby a čas:** Čtecí delegace s importem až při volání.

**Návaznosti a ověření:** Vybrané skutečné pizza helpery a jejich SQL běžely na umělých dávkách/jídle, nikoli celý protokolový modul.


<a id="symbol-935b684ace3c7c42"></a>

### `_vlastni_davka`

Identita `SYMBOL-935b684ace3c7c42`.

```python
_vlastni_davka(db: AsyncSession, dose_id: int, uid: int) -> InsulinDose
```

Vyhledá nesmazanou dávku účtu a ID, jinak vrátí HTTP 404.

**Účinky, chyby a čas:** Čtecí SQL; nevyžaduje rapid ani ne-prime.

**Návaznosti a ověření:** Společná autorizační větev GET/PATCH pizza odpovědi. Smazané dávky zde mají jiný přístup než obecný PATCH dávky.


<a id="symbol-440ed2c2391bd4d2"></a>

### `get_pizza_label`

Identita `SYMBOL-440ed2c2391bd4d2`.

```python
get_pizza_label(dose_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Vrátí uloženou odpověď a případný aktuálně způsobilý dotaz k vlastní dávce.

**Účinky, chyby a čas:** Čte dávku a případně jídla/dávky pro dotaz. Po odpovědi bývá dotaz None, uložená odpověď zůstává dostupná.

**Návaznosti a ověření:** Vykonáno před označením, po ne a po vymazání odpovědi.


<a id="symbol-11f524078231fc90"></a>

### `update_pizza_label`

Identita `SYMBOL-11f524078231fc90`.

```python
update_pizza_label(dose_id: int, body: PizzaLabelUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

U vlastní nesmazané dávky zapíše ano/ne/null a commitne; při skutečné změně odpovědi obnoví související jídelní protokoly.

**Účinky, chyby a čas:** Nemění amount, čas ani prostřik a přímo nepřepočítává IOB. Samotná route dovolí uložit štítek i bazální dávce; způsobilost zobrazení dotazu hlídá čtecí helper.

**Návaznosti a ověření:** Původní commit, opakovaná odpověď bez přestavby a nullable reset vykonány. Význam labelu je vstup klasifikace druhé dávky, ne změna podané dávky.


<a id="symbol-aa7460f745484193"></a>

### `DoseLinkUpdate`

Identita `SYMBOL-aa7460f745484193`.

```python
DoseLinkUpdate(BaseModel)
```

Tělo ruční vazby s volitelným meal_event_id, výchozí None.

**Účinky, chyby a čas:** Nemá kladnou číselnou mez; i prázdný objekt znamená odpojit.

**Návaznosti a ověření:** Vlastnictví a existence jídla se ověřují SQL v handleru, nikoli zde.


<a id="symbol-2de3dae7b09c7958"></a>

### `update_dose_link`

Identita `SYMBOL-2de3dae7b09c7958`.

```python
update_dose_link(dose_id: int, body: DoseLinkUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Ověří vlastní nesmazanou dávku a případné vlastní nesmazané jídlo, přes společný helper nastaví FK i snímek sacharidů a commitne.

**Účinky, chyby a čas:** Při změně vazby invaliduje navazující výpočty bez přepočtu celkového IOB a obnoví obě jídla. Chybí podmínka vylučující prostřik nebo typ jiný než rapid.

**Návaznosti a ověření:** Na původním handleru i set_dose_meal_link doloženo navázání prostřiku. Platné vlastnictví se nezaměňuje za automatická pravidla klinického párování.
