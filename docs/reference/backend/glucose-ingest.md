# Glykémie: úplná reference příjmu, schémat a historie

[Reference](../README.md) · [Výklad a souvislosti](../../api/glucose.md)

Vlastník: serverový příjem glykémie a společná vstupní validace. Platnost: [snímek V1](../../zmeny/vydani.md), současná statická revize navazující na původní kontrolu. Níže jsou všechny vlastní produkční symboly uvedených modulů, včetně tří nových B-3 jednotek služby. Sedmnáct jednotek ze dvou nových testových souborů je uvedeno odděleně jako statická evidence NOT_EXECUTED. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Historických 76 kontrol vykonalo původní modely, validaci, službu, repository a přímé handlery před změnou B-3. SQL a savepointy tehdy běžely na minimálním modelu v RAM SQLite s UTC adaptérem. Nová telefonní kontextová větev ani její dvě testové deklarace v této revizi spuštěny nebyly.


## `backend/schemas/base.py` — celý modul


<a id="symbol-821a4a0592fc26fa"></a>

### `FiniteFloatModel`

Identita `SYMBOL-821a4a0592fc26fa`.

```python
FiniteFloatModel(BaseModel)
```

Společný základ vstupních Pydantic modelů zakazující nekonečné a NaN hodnoty pomocí allow_inf_nan=False.

**Účinky, chyby a čas:** Pouze validační konfigurace; nezapíná obecný striktní režim, vlastní číselné rozsahy ani automaticky všechny výstupní modely.

**Návaznosti a ověření:** Glukóza i další vstupní schémata; odmítnutí NaN a obou nekonečen skutečně ověřeno na glukóze.


## `backend/schemas/batch_polozky.py` — celý modul


<a id="symbol-86abd37a7d6917cc"></a>

### `CasZBudoucnostiError`

Identita `SYMBOL-86abd37a7d6917cc`.

```python
CasZBudoucnostiError(ValueError)
```

Výjimka ValueError nesoucí odmítnutý čas pro určení opakovatelnosti položky.

**Účinky, chyby a čas:** Konstrukce výjimky bez I/O; samotné vyvolání řeší konkrétní validátor dávky nebo CGM.

**Návaznosti a ověření:** Pydantic ji vloží do kontextu validační chyby, který čte odmitnuti_z_validace.


<a id="symbol-0b77fc1b5a80d3ce"></a>

### `CasZBudoucnostiError.__init__`

Identita `SYMBOL-0b77fc1b5a80d3ce`.

```python
__init__(self, zprava: str, timestamp: datetime) -> None
```

Uloží text do základní výjimky a timestamp jako atribut.

**Účinky, chyby a čas:** Pouze stav objektu, čas nevaliduje.

**Návaznosti a ověření:** Předání přesného původního času klasifikátoru odmítnutí.


<a id="symbol-10566fc54d910b2d"></a>

### `CasZBudoucnostiError.je_trvale`

Identita `SYMBOL-10566fc54d910b2d`.

```python
je_trvale(self, ted: Optional[datetime]=None) -> bool
```

Vrátí, zda timestamp leží striktně více než 24 hodin za předaným nebo aktuálním UTC časem.

**Účinky, chyby a čas:** Čisté porovnání, očekává porovnatelné časy; rovnost 24 hodin není trvalá.

**Návaznosti a ověření:** Odlišná mez od samotného přijetí CGM do 15 minut a dávky do vlastního kratšího limitu; obě strany hranice ověřeny.


<a id="symbol-158073fd1dda6628"></a>

### `RejectedItem`

Identita `SYMBOL-158073fd1dda6628`.

```python
RejectedItem(BaseModel)
```

Model indexu původního odeslaného pole, lidského důvodu, volitelného kódu a příznaku permanent s výchozí False.

**Účinky, chyby a čas:** Serializace bez zápisu; samotný model nevnucuje délku reason ani enum code.

**Návaznosti a ověření:** Společné odmítnutí inzulinu a glukózy, zpětně kompatibilní s klienty čtoucími index a reason.


<a id="symbol-a84de829b257322c"></a>

### `odmitnuti_z_validace`

Identita `SYMBOL-a84de829b257322c`.

```python
odmitnuti_z_validace(index: int, exc: ValidationError) -> RejectedItem
```

Převede chyby jedné položky na strojový důvod a trvalost; kódem je první chyba jiná než budoucí čas, trvalost sjednotí přes všechny chyby.

**Účinky, chyby a čas:** Čisté kromě čtení hodin při klasifikaci budoucnosti. Důvod skládá z názvů polí a zpráv a ořízne na 300 znaků.

**Návaznosti a ověření:** Rozlišení out_of_range, future_timestamp a invalid_item; ověřena kombinace rozsahu a blízké budoucnosti.


<a id="symbol-9f076e2fdc87b5c2"></a>

### `_pole`

Identita `SYMBOL-9f076e2fdc87b5c2`.

```python
_pole(exc: ValidationError) -> str
```

Ze seznamu validačních chyb vypíše jedinečné první části cest polí, bez vstupních hodnot, nejvýše 120 znaků.

**Účinky, chyby a čas:** Čisté; prázdná cesta dostane název item.

**Návaznosti a ověření:** Stručná metadata logu jednotlivého odmítnutí, ověřeno value,timestamp.


<a id="symbol-29df3c3d06645141"></a>

### `rozdel_polozky`

Identita `SYMBOL-29df3c3d06645141`.

```python
rozdel_polozky(polozky: list[Any], model: type[M], *, udalost: str) -> tuple[list[tuple[int, M]], list[RejectedItem]]
```

Validuje položky jednotlivě zadaným modelem a vrátí platné dvojice původní index/model a odmítnutí ve vstupním pořadí.

**Účinky, chyby a čas:** Každou ValidationError zaznamená bez markeru error= a bez vstupních hodnot; jiné výjimky propouští. Nemění vstupní seznam.

**Návaznosti a ověření:** Mobilní příjem glukózy a inzulinu; skutečně ověřeny smíšené položky a zachování indexů.


## `backend/schemas/glucose.py` — celý modul


<a id="symbol-dba049f6fec29661"></a>

### `validate_glucose_timestamp`

Identita `SYMBOL-dba049f6fec29661`.

```python
validate_glucose_timestamp(timestamp: datetime | None) -> datetime | None
```

Ponechá None nebo čas nejvýše 15 minut v budoucnosti; vzdálenější čas odmítne CasZBudoucnostiError.

**Účinky, chyby a čas:** Čisté porovnání vůči serverovým hodinám; vlastní kontrolu přítomnosti a pásma zajišťuje pole AwareDatetime.

**Návaznosti a ověření:** Oba vstupní modely; přesná rovnost a překročení hranice skutečně vykonány.


<a id="symbol-4ba293ff5795730a"></a>

### `GlucoseReadingItem`

Identita `SYMBOL-4ba293ff5795730a`.

```python
GlucoseReadingItem(FiniteFloatModel)
```

Přísný serverový model měření: konečných 0,5–40 mmol/L, čas s pásmem, zdroj z výčtu, klíč 1–36 znaků a volitelná metadata.

**Účinky, chyby a čas:** Pydantic validace, bez DB. Extra pole se standardně ignorují; raw_value nemá vlastní kladnou mez. Parser připouští některé typové převody.

**Návaznosti a ověření:** Libre/Dexcom serverový příjem; nevystavuje klientský quality_flag ani příkaz smazání.


<a id="symbol-9cb40839f45a180e"></a>

### `GlucoseReadingIngestItem`

Identita `SYMBOL-9cb40839f45a180e`.

```python
GlucoseReadingIngestItem(GlucoseReadingItem)
```

Mobilní varianta stejného modelu s obecným source textem délky 1–50.

**Účinky, chyby a čas:** Ostatní zděděné meze zůstávají. Neznámý zdroj strukturou projde, aby jej služba odmítla samostatně.

**Návaznosti a ověření:** POST a prijmi_z_mobilu; unknown_source není chyba celé dávky.


<a id="symbol-a7e65f7244f3599c"></a>

### `GlucoseReadingsBatchCreate`

Identita `SYMBOL-a7e65f7244f3599c`.

```python
GlucoseReadingsBatchCreate(BaseModel)
```

Vnější model pole readings o 1–1440 prvcích typu Any.

**Účinky, chyby a čas:** Kontroluje pouze tvar a počet, vlastní prvky se zvalidují později.

**Návaznosti a ověření:** Vadná položka nevyvolá sama vnější 422; prázdný nebo příliš dlouhý seznam ano. Hranice vykonány.


<a id="symbol-35bbe65b71ce030e"></a>

### `GlucoseReadingsBatchResponse`

Identita `SYMBOL-35bbe65b71ce030e`.

```python
GlucoseReadingsBatchResponse(BaseModel)
```

Souhrn nových, duplicitních a odmítnutých položek s aditivními počty odmítnutí zdroje a validace.

**Účinky, chyby a čas:** Serializace; počty vypočítá služba a handler, nikoli tento konstruktor.

**Návaznosti a ověření:** HTTP 201 může nést dílčí chyby. Podmnožinová počítadla se nesčítají znovu s celým seznamem odmítnutí.


<a id="symbol-73ccbd5ed10c8928"></a>

### `GlucoseReadingRead`

Identita `SYMBOL-73ccbd5ed10c8928`.

```python
GlucoseReadingRead(BaseModel)
```

Výstupní atributový model řádku s ID, hodnotou, časy, obecným source a metadaty včetně is_deleted.

**Účinky, chyby a čas:** Požaduje časy s pásmem; nevrací quality_flag. Historický neznámý source je přípustný.

**Návaznosti a ověření:** GET a sdílené synchronizační použití; původní serializace skutečně vykonána na syntetickém modelu.


<a id="symbol-f4ec764ab2b5c39c"></a>

### `CursorResponse`

Identita `SYMBOL-f4ec764ab2b5c39c`.

```python
CursorResponse(BaseModel)
```

Obal items, volitelného next_cursor a server_time s pásmem.

**Účinky, chyby a čas:** Samotný datový model nevytváří pokračovací kurzor.

**Návaznosti a ověření:** GET handler vždy nastaví next_cursor=None; název třídy není důkaz úplného stránkování.


## `backend/repositories/glucose_reading_repo.py` — celý modul


<a id="symbol-d75ba1dbcb44ba18"></a>

### `GlucoseReadingRepository`

**ID:** `SYMBOL-d75ba1dbcb44ba18`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 20–199.

```python
class GlucoseReadingRepository:
```

**Účel:** Soustreďuje SQL čtení a vložení glykémie pro konkrétní účty.

**Vstupy:** Externě vlastněná AsyncSession.

**Výsledek:** Repository s metodami pro klíč, historii, arbitráž a změnový feed.

**Postup:** Dotazy vždy dostávají user_id; jednotlivé metody mají rozdílné filtry. create provede add/flush/refresh, ne vlastní commit.

**Účinky:** Udržuje odkaz na session a podle metody čte nebo vkládá řádky .

**Chyby a meze:** Není univerzální validační vrstva a jednotlivé dotazy nemají společný filtr kvality či kalibrace.

**Souvislosti:** GlucoseService a další serveroví spotřebitelé glykémie.

**Životní cyklus:** Session nevytváří ani nezavírá; transakci řídí volající.

<a id="symbol-6d5b61c046349fb8"></a>

### `GlucoseReadingRepository.__init__`

**ID:** `SYMBOL-6d5b61c046349fb8`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 23–24.

```python
__init__(self, db: AsyncSession) -> None
```

**Účel:** Přiřadí databázovou session repository.

**Vstupy:** AsyncSession db.

**Výsledek:** Inicializovaná instance.

**Postup:** Uloží self.db=db.

**Účinky:** Pouze přiřazení reference, bez dotazu.

**Chyby a meze:** Neověřuje připojení ani otevřenou transakci.

**Souvislosti:** Konstrukce GlucoseService a další přímé použití repository.

**Životní cyklus:** Session zůstává vlastnictvím vnějšího scope.

<a id="symbol-bec4bbc614845450"></a>

### `GlucoseReadingRepository.get_by_idempotency_key`

**ID:** `SYMBOL-bec4bbc614845450`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 26–35.

```python
get_by_idempotency_key(self, user_id: int, idempotency_key: str) -> Optional[GlucoseReading]
```

**Účel:** Najde již uloženou glykémii podle účtu a idempotency klíče.

**Vstupy:** user_id a přesný text idempotency_key.

**Výsledek:** ORM řádek nebo None.

**Postup:** SELECT omezený současně účtem a klíčem; scalar_one_or_none.

**Účinky:** Čte DB bez vlastního commitu.

**Chyby a meze:** Nefiltruje is_deleted ani příznak kvality; databázové chyby a neočekávanou vícenásobnost propaguje.

**Souvislosti:** GlucoseService.create_batch při rozpoznání duplicity.

**Životní cyklus:** Jednorázové čtení v transakčním kontextu volajícího.

<a id="symbol-c72a79ff5efa3049"></a>

### `GlucoseReadingRepository.create`

**ID:** `SYMBOL-c72a79ff5efa3049`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 37–68.

```python
create(self, user_id: int, value: float, timestamp: datetime, source: str, idempotency_key: str, sensor_serial: Optional[str]=None, raw_value: Optional[int]=None, is_calibration: bool=False, quality_flag: Optional[str]=None) -> GlucoseReading
```

**Účel:** Vloží glykémii včetně volitelného serverového příznaku kvality.

**Vstupy:** Účet, mmol/L hodnota, čas, zdroj, klíč; volitelný serial, raw mg/dL, kalibrace a quality_flag.

**Výsledek:** Přidaný a refreshnutý GlucoseReading.

**Postup:** Sestaví model se všemi poli, db.add, await flush a refresh, vrátí instanci.

**Účinky:** Vloží řádek v aktuální transakci; samostatně necommitne.

**Chyby a meze:** Nevynucuje schéma API ani známé zdroje; SQL chyby propaguje. Klient nemá pole quality_flag v ingest schématu.

**Souvislosti:** GlucoseService.create_batch; zdroj příznaku určují serveroví volající.

**Životní cyklus:** Per-item SAVEPOINT, audit a commit jsou odpovědností service.

<a id="symbol-bec068bb00d7180d"></a>

### `GlucoseReadingRepository.list_since`

**ID:** `SYMBOL-bec068bb00d7180d`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 70–93.

```python
list_since(self, user_id: int, since: Optional[datetime]=None, limit: int=1440, newest_first: bool=False) -> list[GlucoseReading]
```

**Účel:** Načte nesmazanou historii účtu s volitelnou dolní mezí.

**Vstupy:** user_id, since=None, limit=1440, newest_first=False.

**Výsledek:** Seznam ORM řádků.

**Postup:** Filtruje účet a is_deleted=false. Při since přidá timestamp>since; řadí ASC nebo DESC a omezí limit.

**Účinky:** Pouze DB čtení.

**Chyby a meze:** Nemá horní časovou mez ani filtr kalibrace, zdroje a kvality. Parametr limit zde sám nevaliduje; shodné timestamp nemají druhý řadicí klíč.

**Souvislosti:** GlucoseService.list_since a historie API.

**Životní cyklus:** Není změnový feed; časová historie je samostatná cesta od list_changes.

<a id="symbol-bda6b51d561ace63"></a>

### `GlucoseReadingRepository.list_recent_for_arbitration`

**ID:** `SYMBOL-bda6b51d561ace63`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 95–131.

```python
list_recent_for_arbitration(self, user_id: int, *, now: Optional[datetime]=None, lookback: timedelta=CURRENT_LOOKBACK) -> list[GlucoseReading]
```

**Účel:** Dodá kandidáty pro aktuální senzorovou glykémii a prioritní volbu.

**Vstupy:** user_id, now=None a lookback s defaultem 45 minut.

**Výsledek:** Nejvýše 200 řádků sestupně podle času.

**Postup:** Omezí účet, nesmazané a nekalibrační řádky , source!=manual a timestamp od now-lookback do now včetně.

**Účinky:** Čte DB.

**Chyby a meze:** quality_flag záměrně nefiltruje. Čerstvost 15 minut řeší navazující helper; dotazové okno 45 minut není totéž co tato hranice.

**Souvislosti:** get_current a get_alarm_worst_case; stejné kandidáty používají různé výběrové helpery.

**Životní cyklus:** Výchozí now získá při volání, nepoužívá cache.

<a id="symbol-b7ec63ae7a1d05da"></a>

### `GlucoseReadingRepository.get_current`

**ID:** `SYMBOL-b7ec63ae7a1d05da`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 133–153.

```python
get_current(self, user_id: int, preference: Optional[cgm_source_priority.CgmSourcePreference]=None, *, now: Optional[datetime]=None) -> cgm_source_priority.Selection
```

**Účel:** Vrátí výsledek aktuálního výběru CGM podle preference účtu.

**Vstupy:** user_id, preference=None, now=None.

**Výsledek:** cgm_source_priority.Selection včetně případného fallbacku.

**Postup:** Načte list_recent_for_arbitration a deleguje select_current.

**Účinky:** Jeden databázový výběr, žádné měnění preference.

**Chyby a meze:** Výsledek zobrazení nelze zaměnit s odesláním alarmu; select_current má jiné podmínky než select_for_alarm.

**Souvislosti:** Serverové zobrazení a další spotřebitelé aktuálního výběru.

**Životní cyklus:** Výběr se odvozuje při každém volání z právě vrácených kandidátů.

<a id="symbol-4a2ba7bb4e8cd7c6"></a>

### `GlucoseReadingRepository.get_alarm_worst_case`

**ID:** `SYMBOL-4a2ba7bb4e8cd7c6`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 155–171.

```python
get_alarm_worst_case(self, user_id: int, *, now: Optional[datetime]=None) -> Optional[cgm_source_priority.SourceReading]
```

**Účel:** Z kandidátů vrátí diagnostický nejnižší čerstvý bod napříč rodinami.

**Vstupy:** user_id a now=None.

**Výsledek:** SourceReading nebo None.

**Postup:** Načte stejné recent kandidáty a deleguje worst_case_per_source.

**Účinky:** Pouze DB čtení.

**Chyby a meze:** Název neznamená aktivní prioritní alarmový výběr: tato metoda volá worst_case_per_source, nikoli select_for_alarm.

**Souvislosti:** Kompatibilní a diagnostické rozhraní repository.

**Životní cyklus:** Nemění alarmovou preferenci ani nevytváří notifikaci.

<a id="symbol-e788c760537f5506"></a>

### `GlucoseReadingRepository.list_changes`

**ID:** `SYMBOL-e788c760537f5506`. Zdroj `backend/repositories/glucose_reading_repo.py`, řádky 173–199.

```python
list_changes(self, user_id: int, *, after_change_txid: Optional[int]=None, after_change_seq: int=0, limit: int=501, watermark: Optional[ChangeWatermark]=None) -> list[GlucoseReading]
```

**Účel:** Deleguje změnový feed glykémie včetně tombstonů.

**Vstupy:** Účet, after_change_txid=None, after_change_seq=0, limit=501 a watermark=None.

**Výsledek:** Seznam změněných řádků.

**Postup:** Předá session, model a kurzorové argumenty list_changes_by_seq.

**Účinky:** Čte DB přes společný keyset helper.

**Chyby a meze:** Nejde o timestamp stránkování list_since. Pořadí, watermark a transakční hrany vlastní navazující helper.

**Souvislosti:** Synchronizační změnový feed.

**Životní cyklus:** Nemění kurzor klienta ani řádky ; vrací data aktuálního čtecího kontextu.

## `backend/services/glucose_service.py` — celý modul


<a id="symbol-569fc988d8342c09"></a>

### `GlucoseService`

**ID:** `SYMBOL-569fc988d8342c09`. Zdroj `backend/services/glucose_service.py`, řádky 43–318.

```python
class GlucoseService:
```

**Účel:** Propojuje validaci, kvalitu, idempotentní uložení a audit glykémie.

**Vstupy:** AsyncSession db a konkrétní vstupní metody.

**Výsledek:** Služba s repository a AuditService.

**Postup:** Mobilní příjem validuje po položkách, doplní telefonní guard a předá create_batch. Historii deleguje repository.

**Účinky:** Podle metody DB čtení, zápisy, audit a commit.

**Chyby a meze:** Kontrola kvality sama neodmítá hodnotu, ale neplatná položka či neznámý zdroj mají vlastní odmítnutí.

**Souvislosti:** API glykémie a serverové ingest cesty.

**Životní cyklus:** Pracuje v session volajícího; nemá vlastní scheduler, poštovní či telefonní přenos.

<a id="symbol-b462a089d3429bf0"></a>

### `GlucoseService.__init__`

**ID:** `SYMBOL-b462a089d3429bf0`. Zdroj `backend/services/glucose_service.py`, řádky 46–49.

```python
__init__(self, db: AsyncSession) -> None
```

**Účel:** Připojí service ke společné session a vytvoří její pomocníky.

**Vstupy:** AsyncSession db.

**Výsledek:** Inicializovaná GlucoseService.

**Postup:** Přiřadí db a vytvoří GlucoseReadingRepository(db), AuditService(db).

**Účinky:** Lokální konstrukce referencí.

**Chyby a meze:** Samotné založení instance nepotvrzuje funkční databázi.

**Souvislosti:** Konstrukce service ve vstupních serverových cestách.

**Životní cyklus:** Nevytváří ani nezavírá session a nezačíná samostatný worker.

<a id="symbol-25ab2cddf5062e11"></a>

### `GlucoseService.prijmi_z_mobilu`

**ID:** `SYMBOL-25ab2cddf5062e11`. Zdroj `backend/services/glucose_service.py`, řádky 51–75.

```python
prijmi_z_mobilu(self, polozky: list[Any], user_id: int) -> tuple[int, int, list[RejectedItem]]
```

**Účel:** Zpracuje mobilní dávku po položkách a přidá serverové příznaky telefonních zdrojů.

**Vstupy:** Seznam libovolných vstupních položek a user_id.

**Výsledek:** Trojice accepted_count, duplicate_count, seřazené rejected_items.

**Postup:** rozdel_polozky s GlucoseReadingIngestItem; vybere platné objekty, získá _priznaky_telefonnich_zdroju a předá create_batch s původními indexy i dřívějšími odmítnutími.

**Účinky:** Může načíst kontext a uložit validní data přes create_batch.

**Chyby a meze:** Flags se zarovnávají k platným položkám, ne původnímu poli. Fail-open guardu není důkaz úspěšného následného auditu nebo commitu.

**Souvislosti:** Mobilní ingest endpoint.

**Životní cyklus:** Validace předchází guardu a uložení. Nepřebírá quality_flag od klienta.

<a id="symbol-b4c076ab3474e09c"></a>

### `GlucoseService.create_batch`

**ID:** `SYMBOL-b4c076ab3474e09c`. Zdroj `backend/services/glucose_service.py`, řádky 177–307.

```python
create_batch(self, items: list[GlucoseReadingItem], user_id: int, quality_flags: Optional[list[Optional[str]]]=None, *, _indexy: Optional[list[int]]=None, _odmitnuto_predem: Optional[list[RejectedItem]]=None) -> tuple[int, int, list[RejectedItem]]
```

**Účel:** Idempotentně uloží validní body a vrátí přijetí, duplicity i konkrétní odmítnutí.

**Vstupy:** items, účet, nullable quality_flags; volitelně původní indexy a předem odmítnuté položky.

**Výsledek:** accepted_count, duplicate_count, rejected_items podle původního indexu.

**Postup:** Neznámý zdroj odmítne po položce. Vybere případný flag podle pozice, hledá existující klíč. U duplicity doplní jen null flag neprázdnou hodnotou; jinak vloží v per-item SAVEPOINT. Při nových bodech audit, při nových bodech či změně flagu commit, potom seřadí odmítnutí.

**Účinky:** Vložení, případné doplnění kvality, audit, commit a log souhrnu.

**Chyby a meze:** Existující příznak nepřepisuje ani nemaže, nový hypo flag None ho nevyčistí. Duplicate update není uvnitř insert SAVEPOINT. Audit, commit a závěrečné řazení jsou mimo item catch; chyby mohou propagovat. Krátký flags seznam doplní chybějící pozice None; _indexy sám délkově nevaliduje.

**Souvislosti:** Mobilní příjem i serveroví polleroví volající.

**Životní cyklus:** Per-item chyba není atomický rollback celé dávky. Samotný quality_flag nevede k odmítnutí hodnoty.

<a id="symbol-1fc58279fd439a43"></a>

### `GlucoseService.create_batch.lambda#1`

**ID:** `SYMBOL-1fc58279fd439a43`. Zdroj `backend/services/glucose_service.py`, řádky 295–295.

```python
lambda r
```

**Účel:** Dodá původní index položky jako klíč řazení odmítnutí.

**Vstupy:** RejectedItem r.

**Výsledek:** r.index.

**Postup:** Vrátí atribut index beze změny.

**Účinky:** Samotný callback nic nemění; list.sort přeuspořádá lokální rejected.

**Chyby a meze:** Nemá vlastní catch či normalizaci neplatných interních objektů.

**Souvislosti:** rejected.sort na konci create_batch.

**Životní cyklus:** Synchronní callback po případném commitu, nikoli nová DB operace.

<a id="symbol-02b15b8ac3bae0fe"></a>

### `GlucoseService.list_since`

**ID:** `SYMBOL-02b15b8ac3bae0fe`. Zdroj `backend/services/glucose_service.py`, řádky 309–318.

```python
list_since(self, user_id: int, since: Optional[datetime]=None, limit: int=1440, newest_first: bool=False)
```

**Účel:** Zpřístupní historii přes repository.

**Vstupy:** Účet, since=None, limit=1440 a newest_first=False.

**Výsledek:** Výsledek repository.list_since.

**Postup:** Předá argumenty beze změny a awaitne výsledek.

**Účinky:** DB čtení v repository.

**Chyby a meze:** Nepřidává validaci, časový filtr navíc ani filtr kvality.

**Souvislosti:** Historie glykémie serverového API.

**Životní cyklus:** Jednorázová delegace bez vlastní cache.

## `backend/routers/glucose.py` — celý modul


<a id="symbol-c349be8c10cb7897"></a>

### `_service`

Identita `SYMBOL-c349be8c10cb7897`.

```python
_service(db: AsyncSession=Depends(get_db)) -> GlucoseService
```

Z requestové session vytvoří GlucoseService.

**Účinky, chyby a čas:** Konstrukce přes FastAPI dependency, bez vlastního dotazu.

**Návaznosti a ověření:** Oba endpointy používají společnou službu; přímá konstrukce ověřena.


<a id="symbol-9efcd3332d249446"></a>

### `create_readings_batch`

Identita `SYMBOL-9efcd3332d249446`.

```python
create_readings_batch(data: GlucoseReadingsBatchCreate, current_user=Depends(get_current_user), service: GlucoseService=Depends(_service)) -> GlucoseReadingsBatchResponse
```

Předá pole a identitu přihlášeného účtu službě, vrátí počty a dopočítá podmnožiny odmítnutí podle kódů.

**Účinky, chyby a čas:** Zápis delegovaný službě; HTTP 201, autentizace a deklarovaná podmíněná závislost souhlasu care_analytics.

**Návaznosti a ověření:** Původní přímý handler ověřen se skutečnými modely a RAM službou; HTTP autorizace a souhlasy byly explicitní náhrady.


<a id="symbol-cd94dc81ba56e814"></a>

### `list_readings`

Identita `SYMBOL-cd94dc81ba56e814`.

```python
list_readings(since: Optional[datetime]=Query(None, description='ISO8601 timestamp'), limit: int=Query(default=1440, ge=1, le=1440), newest_first: bool=Query(default=False, description='AUDIT-FIX 2026-06: vrátí NEJNOVĚJŠÍCH `limit` záznamů (DESC). Pro dashboard graf, ať appka dostane recent data, ne nejstarší.'), current_user=Depends(get_current_user), service: GlucoseService=Depends(_service)) -> CursorResponse
```

Požádá službu o historii, každý řádek validuje výstupním modelem a vrátí next_cursor=None s aktuálním UTC server_time.

**Účinky, chyby a čas:** Čtecí SQL přes službu; HTTP query omezuje limit na 1–1440, výchozí 1440. Nevytváří pokračovací kurzor.

**Návaznosti a ověření:** Přímý handler a serializace vykonány. Při neslučitelném řádku může selhat validace odpovědi; nejde o automaticky neomylný export.

## B-3: telefonní kontextový guard

<a id="symbol-31b4c0f6ace25ccf"></a>

### `_KontextovyBod`

**ID:** `SYMBOL-31b4c0f6ace25ccf`. Zdroj `backend/services/glucose_service.py`, řádky 31–36.

```python
class _KontextovyBod:
```

**Účel:** Přenese z databázového řádku jen údaje potřebné pro guard.

**Vstupy:** value v mmol/L, timestamp, raw_value v mg/dL nebo None.

**Výsledek:** Frozen dataclass instance.

**Postup:** Uloží tři anotovaná pole; raw_value má default None.

**Účinky:** Bez DB zápisu nebo IO.

**Chyby a meze:** Anotace nejsou runtime validace; samotná konstrukce neověřuje rozsah ani původ dat.

**Souvislosti:** GlucoseService._priznaky_telefonnich_zdroju pro kontext i novou dávku.

**Životní cyklus:** Krátkodobý nosič jednoho vyhodnocení, ne ORM instance.

<a id="symbol-6a9dc93218050033"></a>

### `_aware`

**ID:** `SYMBOL-6a9dc93218050033`. Zdroj `backend/services/glucose_service.py`, řádky 39–40.

```python
_aware(ts: datetime) -> datetime
```

**Účel:** Přiřadí UTC času bez časového pásma a ostatní časy zachová.

**Vstupy:** datetime ts.

**Výsledek:** datetime.

**Postup:** Při tzinfo!=None vrátí původní objekt; jinak ts.replace(tzinfo=UTC).

**Účinky:** Bez IO.

**Chyby a meze:** Nevykoná převod aware času na UTC. Naive čas interpretuje jako UTC, nedohledává jeho původní pásmo.

**Souvislosti:** Telefonní sestavení časového okna a kontextových bodů.

**Životní cyklus:** Čistá synchronní normalizace argumentu.

<a id="symbol-b5471dafc8390fcd"></a>

### `GlucoseService._priznaky_telefonnich_zdroju`

**ID:** `SYMBOL-b5471dafc8390fcd`. Zdroj `backend/services/glucose_service.py`, řádky 77–175.

```python
_priznaky_telefonnich_zdroju(self, items: list[GlucoseReadingItem], user_id: int) -> Optional[list[Optional[str]]]
```

**Účel:** Vyhodnotí telefonní CGM rodiny nad dávkou a omezeným historickým kontextem.

**Vstupy:** Validní items a user_id; registr phone_ingest_guards.

**Výsledek:** Zarovnaný seznam nullable flags, nebo None bez použité rodiny či při výjimce.

**Postup:** Přeskočí guard s nekladnými frozen mezemi. Pro každou rodinu vybere její pozice, SELECT stejného účtu a aliasů v okně min(dávky)-span až max(dávky), DESC limit 3000. V SAVEPOINT načte řádky , následně vyřadí klíče dávky, vytvoří nosiče, zavolá evaluate_with_context a přiřadí výsledek na původní pozice.

**Účinky:** DB čtení a log počtu označených bodů bez jejich hodnot.

**Chyby a meze:** Bez is_deleted/is_calibration/quality filtru. Limit se uplatní před odstraněním duplicit. Catch celé metody zahodí i dříve složené flags; není vlastní timeout. Překryté aliasy více rodin mohou stejné pozice později přepsat.

**Souvislosti:** prijmi_z_mobilu, potom create_batch.

**Životní cyklus:** Nezapisuje kvalitu do kontextových řádků. SAVEPOINT je ochranný pokus, nikoli záruka následné celé transakce.

### Změna `prijmi_z_mobilu`

Po `rozdel_polozky` vznikne seznam platných modelů. Právě k němu — ne k původnímu poli včetně odmítnutých prvků — se vypočtou `quality_flags` a předají `create_batch` spolu s původními indexy. Telefon tedy stále nemůže poslat vlastní `quality_flag`; příznak vzniká na serveru.

## Pole kontextového bodu a testového nosiče

Produkční `_KontextovyBod` i testový `R` mají povinné `value: float` v mmol/L a `timestamp: datetime`; `raw_value: Optional[int] = None` nese původní mg/dL. Produkční nosič je frozen, testový R je běžný mutable dataclass. Automatické konstruktory se řídí těmito poli; samotné anotace neověřují konečnost, rozsah, pásmo ani původ dat.

## Nové testové jednotky — pouze statická evidence

Soubor `test_b3_syai_prijem_z_telefonu_db_2026_10_28.py` má osm pojmenovaných jednotek: `_polozka`, `_uloz_kontext`, `_priznaky` a pět async scénářů pro frozen Syai, hypo Syai, proměnlivou řadu, Dexcom beze změny a oddělení zdrojů. Soubor `test_b3_syai_zamrzla_rada_kontext_2026_10_28.py` má devět jednotek: dataclass `R`, `_rada` a sedm scénářů výběru telefonních guardů, budoucího zdroje, 90minutového kontextu, hypo výjimky, proměnlivé řady, krátké řady a vracení jen nové dávky.

Všechny jsou **NOT_EXECUTED**. Jejich názvy, docstringy a assertions popisují zamýšlený kontrakt, ne proběhlý úspěšný běh. B-3 nebyl ověřen DB/SQL, importem ani runtime. Projektové prahy a absence příznaku nejsou klinická záruka.



## Podrobnosti statických testových případů

Následující karty popisují skutečnou přípravu a assertions ve zdroji. Žádný z těchto případů nebyl v tomto dokumentačním běhu spuštěn.

<a id="symbol-c850fd075fe59c7b"></a>

### `_polozka`

**ID:** `SYMBOL-c850fd075fe59c7b`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 21–27.

```python
_polozka(value: float, ts: datetime, source: str='syai_app') -> dict
```

**Účel:** Sestaví testový payload jednoho měření.

**Vstupy:** value, ts a source se zdrojovým defaultem syai_app.

**Výsledek:** Slovník value, ISO timestamp, source a nový UUID klíč.

**Postup:** Použije ts.isoformat() a uuid.uuid4(); samotné hodnoty nevaliduje.

**Účinky:** Lokální payload s náhodným idempotency klíčem.

**Chyby a meze:** Neukládá bod a nepotvrzuje jeho přijetí; případné chyby převodu propagují.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-e038e5dd47251cff"></a>

### `_uloz_kontext`

**ID:** `SYMBOL-e038e5dd47251cff`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 30–41.

```python
_uloz_kontext(db, user_id: int, value: float, n: int, konec: datetime, source: str='syai_app') -> None
```

**Účel:** Připraví uložený testový kontext před novou dávkou.

**Vstupy:** Testová session, účet, hodnota, počet n, konec a source=syai_app.

**Výsledek:** None po přidání řádků a flush.

**Postup:** Pro i v range(n) přidá bod s časem konec-5*(n-i) minut a vlastním klíčem `b3-` + prvních 30 hex znaků UUID (Z7: sloupec `String(36)`); flushne.

**Účinky:** Ve zdroji provádí DB add a flush testových řádků.

**Chyby a meze:** Poslední kontextový bod leží 5 minut před konec; samostatný commit zde není. Tento helper nebyl v dokumentačním běhu zavolán.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-5dd394cac2fe5adf"></a>

### `_priznaky`

**ID:** `SYMBOL-5dd394cac2fe5adf`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 44–51.

```python
_priznaky(db, user_id: int, klice: list[str]) -> list
```

**Účel:** Vrátí kvalitu testových bodů v pořadí zadaných klíčů.

**Vstupy:** Testová session, účet a seznam idempotency klíčů.

**Výsledek:** Seznam quality_flag, chybějící klíč označí CHYBI.

**Postup:** SELECT omezí účtem a klíči, vytvoří mapu a výstup podle vstupního pořadí.

**Účinky:** Ve zdroji pouze čte DB.

**Chyby a meze:** CHYBI není null příznak; rozlišuje nenalezený řádek od uloženého bodu bez kvality.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-2ebb295e5969d629"></a>

### `test_syai_zamrzla_rada_z_telefonu_oznacena_2026_10_28`

**ID:** `SYMBOL-2ebb295e5969d629`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 55–63.

```python
test_syai_zamrzla_rada_z_telefonu_oznacena_2026_10_28(db, test_user)
```

**Účel:** Definuje DB kontrolu označení zamrzlého Syai příjmu.

**Vstupy:** 18 starších bodů 7,4 mmol/L a dva nové body téže rodiny.

**Výsledek:** Assertions očekávají accepted==2, rejected==[] a dva FLAG_FROZEN.

**Postup:** Připraví kontext, zavolá prijmi_z_mobilu a načte kvalitu nových klíčů.

**Účinky:** Ve zdroji testu vzniká DB kontext i nové ingest řádky .

**Chyby a meze:** Neprokazuje jiné účty, všechny chyby ani provoz; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-267f33d0485dec35"></a>

### `test_syai_zamrzla_hypo_z_telefonu_neoznacena_2026_10_28`

**ID:** `SYMBOL-267f33d0485dec35`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 67–75.

```python
test_syai_zamrzla_hypo_z_telefonu_neoznacena_2026_10_28(db, test_user)
```

**Účel:** Definuje DB kontrolu neoznačení nízké zamrzlé řady.

**Vstupy:** 18 kontextových bodů 3,3 mmol/L a dva nové body stejné hodnoty.

**Výsledek:** Assertions očekávají accepted==2 a dva null příznaky.

**Postup:** Připraví stejnou časovou strukturu jako frozen test, provede ingest a čte příznaky.

**Účinky:** Ve zdroji testu zapisuje testová data přes service.

**Chyby a meze:** Případ používá nově vkládané body, netestuje čištění starého příznaku existující duplicity; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-a7d875cc35b6bce3"></a>

### `test_syai_normalni_rada_bez_priznaku_2026_10_28`

**ID:** `SYMBOL-a7d875cc35b6bce3`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 79–92.

```python
test_syai_normalni_rada_bez_priznaku_2026_10_28(db, test_user)
```

**Účel:** Definuje DB kontrolu proměnlivé Syai řady bez označení.

**Vstupy:** 18 střídajících se kontextových hodnot a nové 6,8/7,0 mmol/L.

**Výsledek:** Assertion očekává dva null příznaky nových bodů.

**Postup:** Vloží periodicky měněný kontext, flushne, zavolá mobilní příjem a porovná nové flags.

**Účinky:** Ve zdroji pracuje s DB fixture.

**Chyby a meze:** Není kontrolou každé možné fyziologické řady ani klinické správnosti; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-91b13153a74eebfc"></a>

### `test_dexcom_z_telefonu_beze_zmeny_2026_10_28`

**ID:** `SYMBOL-91b13153a74eebfc`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 96–106.

```python
test_dexcom_z_telefonu_beze_zmeny_2026_10_28(db, test_user)
```

**Účel:** Definuje DB kontrolu vynechání Dexcomu v telefonním guardu.

**Vstupy:** Zamrzlý kontext a dva nové body zdroje dexcom_share.

**Výsledek:** Assertion očekává dva null příznaky.

**Postup:** Připraví kontext 7,4 a nové body stejného zdroje; telefonní helper vynechá jeho server_poller rodinu.

**Účinky:** Ve zdroji ingestuje testová data.

**Chyby a meze:** Netestuje běh serverového Dexcom polleru ani Libre; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-a2befc9129b80650"></a>

### `test_syai_kontext_jineho_zdroje_se_nemicha_2026_10_28`

**ID:** `SYMBOL-a2befc9129b80650`. Zdroj `backend/tests/test_b3_syai_prijem_z_telefonu_db_2026_10_28.py`, řádky 110–119.

```python
test_syai_kontext_jineho_zdroje_se_nemicha_2026_10_28(db, test_user)
```

**Účel:** Definuje DB kontrolu oddělení zdrojů v kontextu.

**Vstupy:** Dexcom kontext 7,4 a dva nové Syai body 7,4 mmol/L.

**Výsledek:** Assertion očekává dva null příznaky Syai.

**Postup:** Uloží kontext pod dexcom_share, novou dávku pod defaultním syai_app a čte její kvalitu.

**Účinky:** Ve zdroji DB příprava a mobilní ingest.

**Chyby a meze:** Kontroluje různé zdroje v tomto případě; není sám důkazem všech autorizačních hranic účtů a zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-aa64d0a1a16426a7"></a>

### `R`

**ID:** `SYMBOL-aa64d0a1a16426a7`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 23–26.

```python
class R:
```

**Účel:** Poskytuje jednoduchý mutable nosič pro unit testy guardu.

**Vstupy:** value v mmol/L, timestamp a raw_value=None.

**Výsledek:** Dataclass instance se třemi poli.

**Postup:** Ukládá hodnoty pro rozhraní očekávané guardem; na rozdíl od produkčního nosiče není frozen.

**Účinky:** Bez DB a sítě.

**Chyby a meze:** Anotace samy nevalidují hodnotu, čas nebo raw jednotku.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-ddc05f6130a6b6ca"></a>

### `_rada`

**ID:** `SYMBOL-ddc05f6130a6b6ca`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 29–31.

```python
_rada(n: int, value: float, *, konec: datetime=NOW, krok_min: int=5) -> list[R]
```

**Účel:** Sestaví rovnoměrnou syntetickou řadu pro testy.

**Vstupy:** n, value; konec=NOW a krok_min=5.

**Výsledek:** Seznam n instancí R.

**Postup:** Začne konec-(n-1)*krok_min a pro každý index přičte příslušný krok.

**Účinky:** Pouze konstrukce lokálních objektů.

**Chyby a meze:** Počet, krok ani hodnoty nevaliduje; žádné skutečné měření.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-1d1f94c7d40de3e4"></a>

### `test_syai_je_telefonni_zdroj_dexcom_libre_ne_2026_10_28`

**ID:** `SYMBOL-1d1f94c7d40de3e4`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 34–39.

```python
test_syai_je_telefonni_zdroj_dexcom_libre_ne_2026_10_28()
```

**Účel:** Definuje kontrolu složení telefonního registru guardů.

**Vstupy:** Aktuální vestavěný registry snapshot.

**Výsledek:** Assertions vyžadují Syai a vylučují Dexcom i Libre.

**Postup:** Ze získaného tuple sestaví množinu ID a porovná členství.

**Účinky:** Pouze čte registr.

**Chyby a meze:** Neověřuje DB dotaz ani předání příznaků; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-fa9a0f134d8aab92"></a>

### `test_novy_zdroj_bez_polleru_dostane_kontrolu_automaticky_2026_10_28`

**ID:** `SYMBOL-fa9a0f134d8aab92`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 42–51.

```python
test_novy_zdroj_bez_polleru_dostane_kontrolu_automaticky_2026_10_28()
```

**Účel:** Definuje kontrolu zahrnutí nově registrovaného telefonního guardu.

**Vstupy:** Testový guard s frozen 90 minut/8 bodů a default server_poller=false.

**Výsledek:** Assertion vyžaduje nový guard v phone_ingest_guards.

**Postup:** Zaregistruje s replace=True, ověří členství a ve finally odstraní testové ID.

**Účinky:** Ve zdroji dočasně mění procesový registr.

**Chyby a meze:** Test používá kladné frozen meze; neprokazuje vyhodnocení výchozího guardu s nulovými mezemi. Případnou starou hodnotu stejného ID neobnovuje; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-aea2a702e7f219fb"></a>

### `test_zamrzla_rada_syai_90_min_s_kontextem_oznacena_2026_10_28`

**ID:** `SYMBOL-aea2a702e7f219fb`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 54–62.

```python
test_zamrzla_rada_syai_90_min_s_kontextem_oznacena_2026_10_28()
```

**Účel:** Definuje kontrolu frozen výsledku s historickým kontextem.

**Vstupy:** 20 bodů 7,4 mmol/L přes 95 minut,18 kontextových a dva nové.

**Výsledek:** Assertions porovnají nulu bez kontextu, dva FLAG_FROZEN s kontextem a délku nové dávky.

**Postup:** Vyhodnotí samotné dva body a potom context+items přes evaluate_with_context.

**Účinky:** Pouze místní výpočet ve zdroji testu.

**Chyby a meze:** Jméno uvádí hranici 90 minut, konkrétní připravená řada trvá 95; přesnou rovnost tímto případem neověřuje. Zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-62473cf55f5963d7"></a>

### `test_zamrzla_hypo_rada_se_neoznaci_nikdy_2026_10_28`

**ID:** `SYMBOL-62473cf55f5963d7`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 65–69.

```python
test_zamrzla_hypo_rada_se_neoznaci_nikdy_2026_10_28()
```

**Účel:** Definuje kontrolu odznačení nízkých bodů při kontextovém guardu.

**Vstupy:** 20 stejných bodů 3,2 mmol/L rozdělených18/2.

**Výsledek:** Assertion očekává [None,None] pro nové dva body.

**Postup:** Sestaví řadu a zavolá evaluate_with_context.

**Účinky:** Pouze lokální výpočet ve zdroji.

**Chyby a meze:** Název nikdy není klinický důkaz; testuje tento konkrétní syntetický případ a zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-241593283866d9c7"></a>

### `test_normalni_rada_nic_neoznaci_2026_10_28`

**ID:** `SYMBOL-241593283866d9c7`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 72–79.

```python
test_normalni_rada_nic_neoznaci_2026_10_28()
```

**Účel:** Definuje kontrolu proměnlivých kontextových hodnot bez frozen.

**Vstupy:** 20 hodnot 6,0+0,1*(i%7), nová část poslední dva body.

**Výsledek:** Assertion očekává dva null příznaky.

**Postup:** Sestaví explicitně proměnlivou řadu a předá její části guardu.

**Účinky:** Pouze konstrukce a lokální výpočet ve zdroji.

**Chyby a meze:** Neprokazuje obecné rozpoznání správných či nesprávných CGM dat; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-5b01225695c14a2a"></a>

### `test_kratka_rada_pod_90_min_neoznaci_2026_10_28`

**ID:** `SYMBOL-5b01225695c14a2a`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 82–86.

```python
test_kratka_rada_pod_90_min_neoznaci_2026_10_28()
```

**Účel:** Definuje kontrolu nedostatečného časového rozpětí.

**Vstupy:** 12 stejných bodů 8,1 mmol/L po 5 minutách, celkem 55 minut.

**Výsledek:** Assertion očekává dva null příznaky poslední části.

**Postup:** Rozdělí 10 kontextových a dva nové body, zavolá evaluate_with_context.

**Účinky:** Pouze lokální testové objekty.

**Chyby a meze:** Počet bodů překročí minimum 8, ale čas nepokryje 90 minut. Neověřuje přesnou časovou rovnost; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

<a id="symbol-238097a1e636058b"></a>

### `test_kontext_se_nevraci_a_nic_se_nezahazuje_2026_10_28`

**ID:** `SYMBOL-238097a1e636058b`. Zdroj `backend/tests/test_b3_syai_zamrzla_rada_kontext_2026_10_28.py`, řádky 89–95.

```python
test_kontext_se_nevraci_a_nic_se_nezahazuje_2026_10_28()
```

**Účel:** Definuje kontrolu délky nové části a nezahazovací konstanty.

**Vstupy:** 30 stejných bodů 9,0 mmol/L,25 kontextových a pět nových.

**Výsledek:** Assertions vyžadují len(flags)==len(davka) a POLICY_DROP_SUSPECT is False.

**Postup:** Zavolá evaluate_with_context a kontroluje délku i konstantu.

**Účinky:** Pouze lokální výpočet ve zdroji.

**Chyby a meze:** Neassertuje obsah všech pěti flags, DB přijetí nebo klinickou bezpečnost; zde nebyl spuštěn.

**Souvislosti:** Pouze tento testový modul a jeho test runner; žádná produkční registrace.

**Životní cyklus:** Popis deklarace ve zdroji. V tomto dokumentačním běhu nebyla funkce ani fixture spuštěna.

