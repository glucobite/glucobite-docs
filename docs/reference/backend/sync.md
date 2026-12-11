# Synchronizace: úplná reference služby, schémat, routeru a feedu

[Reference](../README.md) · [Výklad a souvislosti](../../api/sync.md)

Vlastník: backendová synchronizace a datové kontrakty. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října a revize změny příjmu jídel 9. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

128 kontrol vykonalo původní těla a Pydantic modely. Keyset, starý feed a výběr backfillu použily skutečné SQL na minimálním modelu v RAM SQLite. PostgreSQL funkce, repository pro push, savepointové obaly, audit, párování, výpočtové úlohy, HTTP závislosti a okamžité async čekání byly explicitní náhrady. Nejde o test databázové souběžnosti, migrací, autentizace nebo telefonu.


## `backend/repositories/change_feed_keyset.py` — celý modul


<a id="symbol-effffda7846518d0"></a>

### `ChangeWatermark`

Identita `SYMBOL-effffda7846518d0`.

```python
ChangeWatermark(NamedTuple)
```

Dvojice xmin a own_txid, která popisuje hranici bezpečně čitelných transakcí a případnou vlastní transakci.

**Účinky, chyby a čas:** Neměnný NamedTuple bez I/O; None u xmin vypíná transakční bránu.

**Návaznosti a ověření:** Jeden snímek pro všechny proudy jednoho pullu. Nepředstavuje trvalý potvrzovací bod klienta.


<a id="symbol-b3df7e28b8429379"></a>

### `read_change_watermark`

Identita `SYMBOL-b3df7e28b8429379`.

```python
read_change_watermark(db: AsyncSession) -> ChangeWatermark
```

Jediným SQL dotazem získá nejnižší otevřené transakční ID a ID vlastní transakce, pokud už bylo přiděleno.

**Účinky, chyby a čas:** Čtení PostgreSQL. Výjimku execute/first zaloguje a vrátí obě None; převody int leží mimo catch. Neprovádí rollback ani savepoint.

**Návaznosti a ověření:** V testu byly explicitní odpovědi/selhání dotazu. Skutečné chování PostgreSQL transakcí se zde nevykonalo; návrat None sám neopraví databázovou transakci v chybovém stavu.


<a id="symbol-1de3428fd0df243e"></a>

### `supports_change_seq`

Identita `SYMBOL-1de3428fd0df243e`.

```python
supports_change_seq(model) -> bool
```

Ověří přítomnost obou atributů change_txid a change_seq na modelu.

**Účinky, chyby a čas:** Čisté hasattr, bez dotazu na skutečné schéma DB; hodnoty atributů nezkoumá.

**Návaznosti a ověření:** Volba větve služby. Není to detekce, zda na nasazené databázi skutečně doběhla migrace.


<a id="symbol-eb66c5dee495399d"></a>

### `_watermark_gate`

Identita `SYMBOL-eb66c5dee495399d`.

```python
_watermark_gate(model, watermark: Optional[ChangeWatermark])
```

Sestaví SQL výraz change_txid < xmin, s výjimkou rovnosti own_txid; při chybějící hranici vrátí None.

**Účinky, chyby a čas:** Čistá stavba výrazu, bez provedení SQL.

**Návaznosti a ověření:** Oddaluje ještě [varovné slovo] část feedu. Obě větve skutečně ověřeny původním SQL na syntetických transakčních číslech.


<a id="symbol-cb1e702abdd1a20a"></a>

### `_keyset_after`

Identita `SYMBOL-cb1e702abdd1a20a`.

```python
_keyset_after(model, after_change_txid: Optional[int], after_change_seq: int)
```

Sestaví lexikografickou podmínku za dvojicí transakce a pořadí; bez hlavy kurzoru vrací None.

**Účinky, chyby a čas:** Čistá stavba SQL; při after_change_txid=None se ignoruje i nenulový tail.

**Návaznosti a ověření:** Stejné transakční ID se stránkuje přes striktně větší change_seq, další transakce přes větší change_txid.


<a id="symbol-39499bce5617c77a"></a>

### `list_changes_by_seq`

Identita `SYMBOL-39499bce5617c77a`.

```python
list_changes_by_seq(db: AsyncSession, model, user_id: int, *, after_change_txid: Optional[int]=None, after_change_seq: int=0, limit: int=501, watermark: Optional[ChangeWatermark]=None) -> list
```

Načte jednu stránku daného modelu a účtu za kurzorem a pod vodoznakem; řadí transakce/pořadí vzestupně.

**Účinky, chyby a čas:** Čtecí SQL bez commitů; zahrnuje smazané řádky, nefiltruje klinický čas. Výchozí limit 501, vlastní validaci rozsahu limitu zde nemá.

**Návaznosti a ověření:** Společné jádro sedmi proudů. Původní SQL ověřilo izolaci účtu, tombstone, dvě části klíče, limit i bránu; nikoli skutečnou souběžnost zápisů PostgreSQL.


<a id="symbol-bf8d53b07ee907f6"></a>

### `convert_time_position`

Identita `SYMBOL-bf8d53b07ee907f6`.

```python
convert_time_position(db: AsyncSession, model, user_id: int, *, after_updated_at: datetime, watermark: Optional[ChangeWatermark]=None) -> tuple
```

Převede starý časový kurzor: v okně updated_at > starý čas minus 48 hodin hledá nejnižší transakční pozici a vrátí ji s pořadím minus jedna; bez okna vezme aktuální maximum účtu.

**Účinky, chyby a čas:** Jeden nebo dva čtecí dotazy a ořez na vodoznak. Bez jediného řádku vrátí None/0. Dotaz samotný vodoznakem omezen není.

**Návaznosti a ověření:** Jednorázový překryv při aktualizaci klienta. Zachrání řádky vybraného okna, není důkaz obnovy libovolně starého předchozího výpadku. Hrana 48 hodin je striktní.


<a id="symbol-a49f5e81b8c713d0"></a>

### `clamp_position_to_watermark`

Identita `SYMBOL-a49f5e81b8c713d0`.

```python
clamp_position_to_watermark(position: tuple, watermark: Optional[ChangeWatermark]) -> tuple
```

Ponechá prázdnou, nižší nebo vlastní transakční pozici; ostatní omezí na xmin−1 a největší bigint.

**Účinky, chyby a čas:** Čisté; při chybějícím xmin vrací původní dvojici.

**Návaznosti a ověření:** Používá se při převodu časové pozice. Není automatickým ořezem libovolného již číselného kurzoru klienta.


## `backend/repositories/sync_change_repo.py` — celý modul


<a id="symbol-151c3768a81c4af5"></a>

### `_ChangeSeqRepository`

Identita `SYMBOL-151c3768a81c4af5`.

```python
_ChangeSeqRepository()
```

Společný základ repository vedlejších zdravotních proudů; potomci určují ORM model.

**Účinky, chyby a čas:** Předanou session nevlastní ani nezavírá; model v základu je None.

**Návaznosti a ověření:** Tlak, HbA1c, váha a rescue sdílejí stejnou sekvenční implementaci jako hlavní proudy.


<a id="symbol-63f8b4ee567b7a10"></a>

### `_ChangeSeqRepository.__init__`

Identita `SYMBOL-63f8b4ee567b7a10`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží DB session.

**Účinky, chyby a čas:** Bez dotazu a bez commitu.

**Návaznosti a ověření:** Konstrukce SyncService nebo samostatného repository.


<a id="symbol-0ca88fee5c7a26ed"></a>

### `_ChangeSeqRepository.list_changes`

Identita `SYMBOL-0ca88fee5c7a26ed`.

```python
list_changes(self, user_id: int, *, after_change_txid: Optional[int]=None, after_change_seq: int=0, limit: int=501, watermark: Optional[ChangeWatermark]=None) -> list
```

Předá model, účet, obě části kurzoru, limit a vodoznak společnému list_changes_by_seq.

**Účinky, chyby a čas:** Čtecí delegace, výjimky propouští.

**Návaznosti a ověření:** Všechny čtyři konkrétní třídy vykonány proti původnímu SQL na jednom minimálním syntetickém modelu.


<a id="symbol-3afcb0e58422aca6"></a>

### `_UpdatedAtChangeRepository`

Identita `SYMBOL-3afcb0e58422aca6`.

```python
_UpdatedAtChangeRepository()
```

Zachovaný základ staršího feedu podle updated_at a id; současné čtyři konkrétní třídy z něj nedědí.

**Účinky, chyby a čas:** Použití nemá transakční ochranu xmin. Existence této třídy není důkaz aktivní staré databázové cesty.

**Návaznosti a ověření:** Historická kompatibilita a případný model bez sekvenčních atributů; provozní předpoklady vysvětluje technická kapitola.


<a id="symbol-25d69324f3f78079"></a>

### `_UpdatedAtChangeRepository.__init__`

Identita `SYMBOL-25d69324f3f78079`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží DB session staršího repository.

**Účinky, chyby a čas:** Bez I/O.

**Návaznosti a ověření:** Potomek nebo explicitní volající musí určit model.


<a id="symbol-557bf08bbf0b4ec4"></a>

### `_UpdatedAtChangeRepository.list_changes`

Identita `SYMBOL-557bf08bbf0b4ec4`.

```python
list_changes(self, user_id: int, *, after_updated_at: Optional[datetime]=None, after_id: int=0, limit: int=501, watermark: Optional[ChangeWatermark]=None) -> list
```

Vybere řádky účtu po dvojici updated_at/id, řadí podle stejné dvojice a omezí počet.

**Účinky, chyby a čas:** Čtecí SQL včetně smazaných řádků. Přijatý watermark záměrně zahodí.

**Návaznosti a ověření:** Ověřena rovnost času s rozlišením ID a ignorování hranice transakcí; neřeší pozdější commit dříve zahájené transakce.


<a id="symbol-10832ce45b05e847"></a>

### `BloodPressureChangeRepository`

Identita `SYMBOL-10832ce45b05e847`.

```python
BloodPressureChangeRepository(_ChangeSeqRepository)
```

Určí model BloodPressureReading pro společný sekvenční feed tlaku.

**Účinky, chyby a čas:** Vlastní metody nepřidává; dědí session a SQL delegaci.

**Návaznosti a ověření:** Proud blood_pressure; smazání nese is_deleted.


<a id="symbol-616f11fe99a2722d"></a>

### `Hba1cChangeRepository`

Identita `SYMBOL-616f11fe99a2722d`.

```python
Hba1cChangeRepository(_ChangeSeqRepository)
```

Určí model Hba1cReading pro feed laboratorních měření.

**Účinky, chyby a čas:** Vlastní metody nepřidává.

**Návaznosti a ověření:** Proud hba1c_readings; API používá společný SyncHealthReadingChange.


<a id="symbol-22163f44e87f22cc"></a>

### `WeightChangeRepository`

Identita `SYMBOL-22163f44e87f22cc`.

```python
WeightChangeRepository(_ChangeSeqRepository)
```

Určí model WeightReading pro feed hmotnosti.

**Účinky, chyby a čas:** Vlastní metody nepřidává.

**Návaznosti a ověření:** Proud weight_readings; požádání o tuto doménu nemění pozici jiné nevyžádané domény.


<a id="symbol-7266ab96e9890112"></a>

### `RescueEventChangeRepository`

Identita `SYMBOL-7266ab96e9890112`.

```python
RescueEventChangeRepository(_ChangeSeqRepository)
```

Určí model RescueEvent pro feed léčby hypo; dnes dědí sekvenční základ.

**Účinky, chyby a čas:** Vlastní metody nepřidává; přechod zajistila migrace 0071.

**Návaznosti a ověření:** Proud rescue_events se přihlašuje výslovně. Staré časové kurzory převádí služba, nikoli tato třída.


## `backend/schemas/sync.py` — celý modul


<a id="symbol-c919580f2c603d13"></a>

### `SyncPushMealEvent`

Identita `SYMBOL-c919580f2c603d13`.

```python
SyncPushMealEvent(NutritionSnapshotIn)
```

Vstup starého hromadného pushe jídla: klíč, čas s pásmem, porce, jednotka, volitelné jméno/meal_id/note a snímek výživy.

**Účinky, chyby a čas:** Validace bez DB. Porce 0,01–2000, klíč 1–36, jednotka 1–50, jméno nejvýše 255 a poznámka 1000. Nedědí časové ani jmenné podmínky MealEventCreate.

**Návaznosti a ověření:** Dědí NutritionSnapshotIn a zákaz NaN/Infinity; může přijmout budoucí čas, záporné meal_id i prázdné jméno. Samotný server později ověřuje vlastníka katalogového odkazu.


<a id="symbol-3dffbc1d683c0c55"></a>

### `SyncPushRequest`

Identita `SYMBOL-3dffbc1d683c0c55`.

```python
SyncPushRequest(BaseModel)
```

Tři plně typované seznamy, výchozí prázdné; jídla nejvýše 500, glykémie 1440 a dávky 500.

**Účinky, chyby a čas:** Pydantic validuje každý prvek ještě před handlerem; jediný vadný prvek odmítne celý request. Minima počtů nejsou nastavena.

**Návaznosti a ověření:** Odlišné od současných přímých mobilních endpointů s per-položkovým odmítáním; obě hrany všech tří stropů vykonány.


<a id="symbol-dc7f43ff64335b40"></a>

### `SyncEntityResult`

Identita `SYMBOL-dc7f43ff64335b40`.

```python
SyncEntityResult(BaseModel)
```

Souhrn accepted, duplicates, updated a konfliktních položek pro jednu entitu.

**Účinky, chyby a čas:** Výchozí čítače nula, nový seznam conflicts pro instanci. Model sám nevynucuje součet ani nezápornost.

**Návaznosti a ověření:** Význam počítadel určuje služba. updated může počítat více změn jednoho inzulinového řádku; není to vždy počet unikátních dávek.


<a id="symbol-9f26faea8f3be48f"></a>

### `SyncPushResponse`

Identita `SYMBOL-9f26faea8f3be48f`.

```python
SyncPushResponse(BaseModel)
```

Sjednotí tři výsledky pushe a čas serveru s pásmem.

**Účinky, chyby a čas:** Serializace bez zápisu; není podrobným potvrzením jednotlivých uložených ID.

**Návaznosti a ověření:** HTTP 200 u legacy bulk pushe neznamená, že každý požadovaný zápis prošel.


<a id="symbol-904c2b41230aeb99"></a>

### `SyncPullResponse`

Identita `SYMBOL-904c2b41230aeb99`.

```python
SyncPullResponse(BaseModel)
```

Obal tří hlavních seznamů starého pullu, serverového času a volitelného kurzoru.

**Účinky, chyby a čas:** Serializace; seznamy mají nezávislé výchozí hodnoty v Pydantic.

**Návaznosti a ověření:** Služba vrací next_cursor=None a smíšená pravidla času jednotlivých domén. Nenahrazuje v2 feed.


<a id="symbol-ff9e5c108818f53b"></a>

### `SyncBloodPressureChange`

Identita `SYMBOL-ff9e5c108818f53b`.

```python
SyncBloodPressureChange(BaseModel)
```

Výstup tlaku s časem měření, systolou/diastolou, pulsem, kontextem, klíčem, is_deleted a updated_at.

**Účinky, chyby a čas:** Atributový model, časy musejí mít pásmo. Vlastní validační klinické rozsahy zde nejsou.

**Návaznosti a ověření:** Klient propojí svůj řádek klíčem i při ztracené odpovědi původního zápisu a může přenést smazání.


<a id="symbol-93289b77ea0cfa89"></a>

### `SyncHealthReadingChange`

Identita `SYMBOL-93289b77ea0cfa89`.

```python
SyncHealthReadingChange(BaseModel)
```

Společný výstup HbA1c a hmotnosti: id, measured_at, value, note, klíč, is_deleted, updated_at.

**Účinky, chyby a čas:** Atributová serializace bez jednotkového převodu. Není podtřídou FiniteFloatModel.

**Návaznosti a ověření:** Význam jednotky určuje proud, nikoli toto společné schéma. Čas změny je jiný než measured_at.


<a id="symbol-72c1d97f096e6947"></a>

### `SyncRescueEventChange`

Identita `SYMBOL-72c1d97f096e6947`.

```python
SyncRescueEventChange(BaseModel)
```

Výstup léčby hypo s původním popisem/počtem a volitelnou gramáží, původem gramáže, typem sacharidu, katalogovým klíčem, vazbou hypo a idempotency_key.

**Účinky, chyby a čas:** Atributová serializace; nullable pole nejsou nula, carbs_source není zde omezen výčtem. Čas a updated_at vyžadují pásmo.

**Návaznosti a ověření:** Aktuálně obsahuje i nullable idempotency_key z V4/migrace 0091. Starší úvodní komentář souboru, že rescue klíč nemá, již neplatí.


<a id="symbol-53374acf66ab54ca"></a>

### `SyncChangeFeedResponse`

Identita `SYMBOL-53374acf66ab54ca`.

```python
SyncChangeFeedResponse(BaseModel)
```

Výstup sedmi proudů, serverového času, neprůhledného kurzoru a společného has_more.

**Účinky, chyby a čas:** Serializace bez vytvoření kurzoru. Chybějící volitelné proudy handler doplní prázdnými seznamy.

**Návaznosti a ověření:** Současné řazení určuje služba podle change_txid/change_seq; starý docstring o updated_at/id není dnešní algoritmus. Výchozí seznamy mezi instancemi nesdílejí stav.


## `backend/services/sync_service.py` — celý modul


<a id="symbol-a67ec3483f9e04cd"></a>

### `SyncService`

Identita `SYMBOL-a67ec3483f9e04cd`.

```python
SyncService()
```

Koordinuje kompatibilní bulk push, starý časový pull, správní zpětné párování a současný sedmiproudový feed změn.

**Účinky, chyby a čas:** Drží jednu session, repository a audit; způsoby transakcí a potvrzování se mezi operacemi liší.

**Návaznosti a ověření:** Aktuální mobil píše přímými doménovými endpointy; z tohoto routeru používá zejména pull/v2. Celý modul přečten, ne všechny větve mají integrační test.


<a id="symbol-9d3db744abb17779"></a>

### `SyncService.__init__`

Identita `SYMBOL-9d3db744abb17779`.

```python
__init__(self, db: AsyncSession) -> None
```

Vytvoří čtyři hlavní repository, čtyři změnové repository a audit nad předanou session.

**Účinky, chyby a čas:** Konstrukce bez vlastního SQL a bez commitu.

**Návaznosti a ověření:** Životnost session zajišťuje requestová závislost. Syntetický běh repository pro push a audit výslovně nahrazuje.


<a id="symbol-27362d58ecd723e9"></a>

### `SyncService.push_meal_events`

Identita `SYMBOL-27362d58ecd723e9`.

```python
push_meal_events(self, items: list[SyncPushMealEvent], user_id: int) -> SyncEntityResult
```

Pro každé jídlo ověří vlastní katalogový odkaz včetně neaktivní položky. Její ID zachová a katalog neobnoví. Cizí nebo neexistující ID zahodí; pro text použije klientský přepis nebo Unknown. Sestaví jméno/kategorii a výživový snímek, v savepointu zavolá idempotentní create a samostatně zkusí zpětné párování dávky.

**Účinky, chyby a čas:** DB, sanitizace, logy, vnitřní seznam ID pro následnou přestavbu. Chyby create se vracejí jako conflicts; katalogový lookup je před hlavním try. Duplicitní stejný zdroj se chybně počítá jako accepted.

**Návaznosti a ověření:** Ověřena syntetická idempotentní odpověď, cizí katalog, jméno a konflikty. Aktuální celé tělo znovu vykonáno v rámci 28 kontrol U2-F1, včetně neaktivního vlastního katalogu a chyby lookupu. Funkce sama necommitne. Výživa patří snímku historie, ne přímo výpočtu dávky.


<a id="symbol-e37b5178bc1c20a9"></a>

### `SyncService.push_glucose`

Identita `SYMBOL-e37b5178bc1c20a9`.

```python
push_glucose(self, items, user_id: int) -> SyncEntityResult
```

Po účtu a klíči přeskočí existující bod; nové body vytváří jednotlivě v savepointu.

**Účinky, chyby a čas:** Lookup je před try a může ukončit běh. Chybu create pouze loguje; výsledek neobsahuje konkrétní odmítnutí ani conflicts. Kvalitu tato cesta nepředává.

**Návaznosti a ověření:** Legacy bulk vstup je již validován schématem. Přímý mobilní GlucoseService má podrobnější odlišnou odpověď.


<a id="symbol-85709c6033df31bc"></a>

### `SyncService._load_pen_subtypes`

Identita `SYMBOL-85709c6033df31bc`.

```python
_load_pen_subtypes(self, user_id: int) -> dict
```

Předá session a účet společnému načtení subtype konfigurace per.

**Účinky, chyby a čas:** Čtecí delegace, chyby propouští.

**Návaznosti a ověření:** Mapa se načítá jednou pro celé push_insulin, i při prázdném seznamu.


<a id="symbol-88e763780db36a38"></a>

### `SyncService.push_insulin`

Identita `SYMBOL-88e763780db36a38`.

```python
push_insulin(self, items, user_id: int) -> SyncEntityResult
```

U nových dávek řeší subtype, vlastnictví návrhu a izolované párování; u existujících synchronizuje prostřik, odpojení vazeb a případné ID návrhu.

**Účinky, chyby a čas:** DB a logy; vytváří seznamy pro přepočet IOB, přestavbu a opětovné párování. Lookup i změny existující dávky nejsou uvnitř novopoložkového savepointu. update_existing zde neopravuje amount/type/time.

**Návaznosti a ověření:** Synteticky ověřeno nové uložení, změna prostřiku, odpojení, cizí návrh i ignorovaná explicitní oprava množství. updated je počet změnových větví, ne vždy počet řádků.


<a id="symbol-0610d996730d2230"></a>

### `SyncService._auto_link_dose_to_meal_event`

Identita `SYMBOL-0610d996730d2230`.

```python
_auto_link_dose_to_meal_event(self, dose: InsulinDose, first_dose_window_min: int=30, followup_window_min: int=180) -> bool
```

Deleguje párování dávky k jídlu se dvěma časovými okny, výchozí 30 a 180 minut.

**Účinky, chyby a čas:** Databázové účinky vlastní sdílený helper; wrapper sám necommitne.

**Návaznosti a ověření:** Nový inzulin i admin backfill. Pravidla všech fází jsou v samostatném výkladu párování dávek.


<a id="symbol-c3252b30a6597f1d"></a>

### `SyncService.backfill_dose_meal_links`

Identita `SYMBOL-c3252b30a6597f1d`.

```python
backfill_dose_meal_links(self, user_id: int, limit: int=500) -> dict
```

Vybere nejnovější nesmazané rapid dávky účtu bez jídla, pokusí se je spárovat a při alespoň jednom úspěchu commitne.

**Účinky, chyby a čas:** DB a logy; výchozí limit 500. Chyby jednotlivých pokusů loguje, ale nejsou přičteny k no_match a nemají vlastní čítač; tento loop nemá vlastní savepoint.

**Návaznosti a ověření:** Admin endpoint pracuje jen nad ID přihlášeného správce. Součet linked a no_match proto nemusí být examined; API meze 1–5000 ověřuje router.


<a id="symbol-d44b039b5e68d767"></a>

### `SyncService.push`

Identita `SYMBOL-d44b039b5e68d767`.

```python
push(self, data, user_id: int) -> dict
```

Provede jídla, glykémie a inzulin v tomto pořadí; nové záznamy audituje, při accepted nebo změnách inzulinu commitne, pak spouští navazující obnovu výpočtů.

**Účinky, chyby a čas:** Po commitu plánuje IOB, opětovně páruje prostřiky a obnovuje protokoly; opětovné párování může mít druhý commit. Čisté duplicity bez změn necommitne. Selhání hlavního auditu/commitu propouští.

**Návaznosti a ověření:** Synteticky ověřeny hlavní podmínky commitu a auditování s explicitními náhradami. Počáteční uložení a pozdější výpočty netvoří jednu atomickou operaci.


<a id="symbol-5d48dd95ee1515ea"></a>

### `SyncService.pull`

Identita `SYMBOL-5d48dd95ee1515ea`.

```python
pull(self, user_id: int, since: Optional[datetime]=None, limit: int=500) -> dict
```

Pro jídla vybírá podle updated_at vzestupně včetně smazaných; glykémie a inzulin předá jejich list_since s týmž since a limitem.

**Účinky, chyby a čas:** Čtecí SQL, rozdílné doménové časové filtry, žádné vlastní stránkovací ID. Vrací aktuální server_time a next_cursor=None.

**Návaznosti a ověření:** Legacy endpoint; jeho obecný popisek all changes nepopisuje záruky dnešního v2. Původní jídelní SQL ověřeno na RAM modelu.


<a id="symbol-6485bd1f355e5f99"></a>

### `SyncService.parse_change_streams`

Identita `SYMBOL-6485bd1f355e5f99`.

```python
parse_change_streams(cls, raw: Optional[str]) -> tuple[str, ...]
```

Vždy vrátí tři hlavní názvy a připojí známé vyžádané doplňkové proudy v pevném pořadí.

**Účinky, chyby a čas:** Čisté rozdělení čárkou a trim; duplicity sloučí, neznámé názvy ignoruje, rozlišuje velikost písmen.

**Návaznosti a ověření:** HTTP vstup je text. bp/hba1c z historického příkladu nejsou podporované aliasy; vyžaduje plné názvy.


<a id="symbol-c1c7bfdff568ea8b"></a>

### `SyncService._decode_change_cursor`

Identita `SYMBOL-c1c7bfdff568ea8b`.

```python
_decode_change_cursor(cursor: Optional[str]) -> dict
```

Dekóduje base64url JSON verze 1/2 a obnoví pozici všech sedmi proudů; chybějící proud začíná od nuly.

**Účinky, chyby a čas:** Čisté; časové pozice vyžadují pásmo a převádějí se do UTC. Číselná hlava nesmí být bool ani float. Některé chybné tvary listu propouštějí AttributeError/IndexError mimo normalizovaný ValueError.

**Návaznosti a ověření:** Starší kurzory jsou čitelné, kurzor není podepsaný ani navázaný na účet. Původní tělo i únik chyby přes handler skutečně vykonány.


<a id="symbol-78ffa164c6b588ab"></a>

### `SyncService._encode_change_cursor`

Identita `SYMBOL-78ffa164c6b588ab`.

```python
_encode_change_cursor(positions: dict) -> str
```

Vydá kompaktní JSON verze 2 zakódovaný base64url bez paddingu; prázdné pozice zapíše null, časové převede do UTC.

**Účinky, chyby a čas:** Čistá serializace bez podpisu. Číselné části převádí int; výstup verze 2 může stále nést čas nevyžádaného legacy proudu.

**Návaznosti a ověření:** Klient jej ukládá a vrací beze změny. Není to přístupový token ani serverem ověřená identita.


<a id="symbol-61eb724bd30a3c75"></a>

### `SyncService.pull_change_feed`

Identita `SYMBOL-61eb724bd30a3c75`.

```python
pull_change_feed(self, user_id: int, *, cursor: Optional[str]=None, limit: int=500, streams: Optional[tuple[str, ...]]=None) -> dict
```

Zkontroluje limit 1–2000, rozbalí pozice, jednou načte watermark, pro každý požadovaný proud vyžádá limit+1, případně převede starý čas a sestaví další pozice.

**Účinky, chyby a čas:** Čtení DB bez commitu. Limit je pro každý proud; has_more je sjednocení všech proudů. Nevyžádané pozice ponechá. Prázdná stránka uchová dokončený převod času.

**Návaznosti a ověření:** Ověřeno původní řízení s repository recordery. HTTP parser zajišťuje hlavní proudy; přímé interní volání s neprázdným streams je samo nepřidá. Skutečná souběžnost PostgreSQL se netestovala.


## `backend/routers/sync.py` — celý modul


<a id="symbol-4104ca386aae14b1"></a>

### `_service`

Identita `SYMBOL-4104ca386aae14b1`.

```python
_service(db: AsyncSession=Depends(get_db)) -> SyncService
```

Z requestové session vytvoří SyncService.

**Účinky, chyby a čas:** Konstrukce závislosti bez vlastní databázové operace.

**Návaznosti a ověření:** Všechny čtyři operace; přímá konstrukce vykonána.


<a id="symbol-2d1a2bec60b2748c"></a>

### `sync_push`

Identita `SYMBOL-2d1a2bec60b2748c`.

```python
sync_push(data: SyncPushRequest, current_user=Depends(get_current_user), service: SyncService=Depends(_service)) -> SyncPushResponse
```

Předá již validovaný SyncPushRequest a ID přihlášeného účtu do bulk služby, výsledek obalí SyncPushResponse.

**Účinky, chyby a čas:** Zápisy a commity delegované službě, běžné HTTP 200. V tomto routeru není zvláštní dependency souhlasu.

**Návaznosti a ověření:** Současný mobil touto cestou běžně neposílá; obecný popisek from mobile app je historický.


<a id="symbol-c73e66d53f83e189"></a>

### `admin_link_doses`

Identita `SYMBOL-c73e66d53f83e189`.

```python
admin_link_doses(limit: int=Query(default=500, ge=1, le=5000), current_user=Depends(require_admin), service: SyncService=Depends(_service)) -> dict
```

Předá limit a ID přihlášeného správce zpětnému párování.

**Účinky, chyby a čas:** Zápis vazeb, commit při nalezené vazbě. Require_admin je deklarovaná závislost; HTTP limit 1–5000, výchozí 500.

**Návaznosti a ověření:** Nevolí libovolný cílový účet; pracuje nad vlastním user_id správce. Dokumentační běh autorizaci nespouštěl.


<a id="symbol-1fd5184a3bddd307"></a>

### `sync_pull`

Identita `SYMBOL-1fd5184a3bddd307`.

```python
sync_pull(since: Optional[datetime]=Query(None, description='ISO8601 timestamp'), limit: int=Query(default=500, ge=1, le=2000), current_user=Depends(get_current_user), service: SyncService=Depends(_service)) -> SyncPullResponse
```

Zavolá starý agregovaný pull a každý ze tří seznamů serializuje vlastním Read modelem.

**Účinky, chyby a čas:** Čtení, výstupní validace, HTTP limit 1–2000. Parametr since je datetime bez výslovného AwareDatetime.

**Návaznosti a ověření:** Předává next_cursor služby, dnes None. Ztrátové pokračování přes samotný čas není stejné jako v2.


<a id="symbol-6e6199e34f469ede"></a>

### `sync_pull_v2`

Identita `SYMBOL-6e6199e34f469ede`.

```python
sync_pull_v2(cursor: Optional[str]=Query(None, description='Opaque base64url cursor from prior pull'), limit: int=Query(default=500, ge=1, le=2000, description='Per-stream page size'), streams: Optional[str]=Query(None, description='Opt-in extra streams, comma-separated: blood_pressure, hba1c_readings, weight_readings, rescue_events. The 3 core streams (meal_events, glucose_readings, insulin_doses) are always included.'), current_user=Depends(get_current_user), service: SyncService=Depends(_service)) -> SyncChangeFeedResponse
```

Zvaliduje výběr proudů, zavolá službu a serializuje sedm seznamů i další kurzor a has_more.

**Účinky, chyby a čas:** Čtení; ValueError služby mění na HTTP 400. Další výjimky ani chyby serializace tímto catch neprojdou. Limit na HTTP vrstvě 1–2000.

**Návaznosti a ověření:** Původní handler vykonán přímo s explicitními závislostmi. Vadný JSON list v kurzoru může uniknout jako AttributeError; nebyl proveden skutečný HTTP integrační test.

<a id="sync-v2-testy-modul"></a>
## Regresní testy změnového feedu V2: výklad současného zdroje

Modul `backend/tests/test_sync_change_feed_v2_2026_08.py` popisuje scénáře příjmu historie, stránkování, smazání, izolace účtů a práce s kurzorem. Obsahuje **35 deklarací: jedenáct pomocníků, dvě asynchronní fixture a 22 testovacích funkcí**. Z testů je šest běžných a šestnáct asynchronních. Spolu s kontextem modulu jde o 36 evidovaných jednotek. Počet funkcí není počet skutečně provedených či parametrizovaných běhů.

**Zdrojová platnost:** celé ručně čtené znění z 8. listopadu 2026, řádky 1–734, SHA-256 `e284d0662b5e7ea87adf8a1827daa010209b93e2ebffcd8dc0f1d6755b24d110`. Tento autorův přezkum modul ani jeho závislosti neimportoval, nespustil sběr testů a nevykonal test, HTTP požadavek ani databázovou operaci. Uvedené aserce jsou zamýšlenými kontrolami; současný výsledek běhu není doložen.

[Kontrakt API](../../api/sync.md) a [výklad změnového feedu](../../technika/feed-zmen.md) vysvětlují produkční cestu. Výše zůstávají její dosavadní karty i starší omezený doklad 128 dokumentačních kontrol. Samostatná [karta izolace z jiného testovacího modulu](testy-f9/multiuser-isolation.md#symbol-c5a28be8ccd268c1) má vlastní původ. Nový výklad tyto epochy neobnovuje a nepřebírá jejich výsledky za běh zde popsaného souboru.

### Společný kontext a hranice všech karet

Modul importuje modely, `SyncService`, `hash_password`, pytest a další knihovny. Jejich těla ani prostředí klienta a databázových fixture nejsou součástí tohoto čtení. Skutečné načtení by zpracovalo importy, dekorátory, anotace, výchozí vazby a pevný testovací čas `_BASE`. Vlastní nejvyšší úroveň souboru testy nevolá, klienta nevytváří a požadavek neodesílá.

Vlastní `CORE` tvoří `meal_events`, `glucose_readings` a `insulin_doses`; `OPTIONAL` obsahuje `blood_pressure`, `hba1c_readings`, `weight_readings` a `rescue_events`. `EVERY_STREAM` spojuje oba seznamy názvů. `ALL_STREAMS` je text se čtyřmi doplňkovými názvy oddělenými čárkami. Tato lokální konstanta se v tomto souboru neporovnává se zdrojem mobilu.

Pomocníci se jmény `_glucose` až `_rescue` vytvářejí objekty a volají `db.add` a `await db.flush()`. Nejde o pouhé čtení databáze. Soubor nemá vlastní commit, rollback, závěrečné vymazání testovacích dat ani uzavření klienta. Izolace, skutečné SQL, triggery, autentizace a úklid dodaných fixture zůstávají neověřené. Vytvořený objekt ani `flush` samy nedokládají dokončený commit.

Při chybě se právě vykonávaná funkce zastaví a dosud připravené změny mohou zůstat v předané session. Pořadí dalších testů a úklid určuje okolní prostředí. Chyba při vyhodnocení diagnostické zprávy může nahradit běžnou chybu aserce. Karty tedy neslibují výhradní typ každé možné výjimky.

Úspěšné běžné dokončení testovací funkce vrací implicitní `None`; nevytváří objekt PASS ani samostatný protokol. Označení „požaduje“ níže znamená podmínku v přečteném zdroji, nikoli pozorovaný výsledek. Konkrétní zdravotní hodnoty, testovací data účtů, hesla, tokeny, časové literály a chybové kurzorové řetězce se neopisují. Nejsou klinickými očekáváními.

**Optimalizace `-O`:** odstraní celou aserci včetně volání uvnitř jejího výrazu a sestavení její zprávy. Přiřazení, požadavky a změny mimo aserce zůstanou. Zvlášť důležité jsou vynechaný první požadavek v testu resetu a odstraněná pojistka počtu stránek. Kontexty `pytest.raises` nejsou asercemi jazyka a tímto způsobem se neodstraní.

### Mapa deklarací

| Jednotka | Úloha | Současné řádky |
| --- | --- | --- |
| [`_at`](#symbol-839ead9f7074fdcf) | Pomocník | 49–57 |
| [`_glucose`](#symbol-54441b747fdb81b7) | Pomocník | 62–74 |
| [`_insulin`](#symbol-703ab7a930769a6d) | Pomocník | 77–91 |
| [`_meal_event`](#symbol-fe8108e31dffce27) | Pomocník | 94–108 |
| [`_bp`](#symbol-ce52580c11f8ae46) | Pomocník | 111–124 |
| [`_hba1c`](#symbol-712cf68233633d3b) | Pomocník | 127–138 |
| [`_weight`](#symbol-1b23aa957bbd75ad) | Pomocník | 141–152 |
| [`_rescue`](#symbol-ff6611fadec9eb29) | Pomocník | 155–166 |
| [`_seed_one_of_each`](#symbol-01fabec53eef11d2) | Pomocník | 190–196 |
| [`_pull`](#symbol-3aeb07f1d6463400) | Pomocník | 199–207 |
| [`_ids`](#symbol-a03e33ee93eb88b9) | Pomocník | 210–211 |
| [`user_b`](#symbol-8428c20e889b0702) | Fixture | 220–230 |
| [`headers_b`](#symbol-49fc2e1aa650bece) | Fixture | 234–239 |
| [`test_novy_telefon_stahne_kompletni_historii_vsech_streamu`](#symbol-58e8bc11e7ced1d6) | Test | 245–269 |
| [`test_novy_telefon_dostane_i_zaznamy_starsi_nez_legacy_okno`](#symbol-22cd3663d6759cda) | Test | 273–288 |
| [`test_prirustkovy_pull_nic_nezdvoji_a_nic_nevynecha`](#symbol-2345db86f3cd79bd) | Test | 294–336 |
| [`test_shodny_updated_at_se_nepreskoci`](#symbol-2c806f6b5d577709) | Test | 340–363 |
| [`test_tombstone_dorazi_a_uz_se_nevrati`](#symbol-34d323af27506c65) | Test | 369–429 |
| [`test_tombstone_na_novem_telefonu_nevzkrisi_data`](#symbol-3af82facd4cd6fde) | Test | 433–448 |
| [`test_rozbity_kurzor_vraci_400_ne_500`](#symbol-4ef621fb1e690489) | Test | 463–471 |
| [`test_naivni_timestamp_v_kurzoru_vraci_400`](#symbol-ece63b5cd783dd47) | Test | 475–484 |
| [`test_po_resetu_kurzoru_dojedou_kompletni_data`](#symbol-e928a5f1308b4d70) | Test | 488–502 |
| [`test_strankovani_poslada_vsechny_stranky`](#symbol-cf0f02c067dd6d30) | Test | 508–534 |
| [`test_has_more_zohlednuje_i_vedlejsi_streamy`](#symbol-24bfd032bcc9b916) | Test | 538–557 |
| [`test_feed_nikdy_nevrati_cizi_data`](#symbol-bc72beb9de0aabb0) | Test | 563–579 |
| [`test_cizi_kurzor_neprosakne_data`](#symbol-1b7a1b0fa2eca0ce) | Test | 583–597 |
| [`test_feed_bez_tokenu_nic_nevyda`](#symbol-446d0f751fbca4d8) | Test | 601–604 |
| [`test_starsi_klient_neposune_kurzor_novych_streamu`](#symbol-7c99397ecbfee2c7) | Test | 610–635 |
| [`test_preklep_ve_streams_nezastavi_glukozu`](#symbol-c1c0e24f7656675d) | Test | 639–652 |
| [`test_parse_change_streams_je_fail_open`](#symbol-7fd2e5fcf74fafaf) | Test | 657–668 |
| [`test_parse_change_streams_prijme_mobilni_konstantu`](#symbol-77c6a4df6ea2af86) | Test | 671–680 |
| [`test_kurzor_prezije_round_trip_vcetne_volitelnych_streamu`](#symbol-28a013779031de30) | Test | 683–697 |
| [`test_stary_kurzor_bez_novych_streamu_je_dotahne_od_nuly`](#symbol-bd0da935f2670fef) | Test | 700–715 |
| [`test_rozbity_kurzor_hodi_valueerror`](#symbol-b76104a366549a69) | Test | 719–722 |
| [`test_naivni_timestamp_v_kurzoru_je_odmitnut`](#symbol-4665a1a459afa4a6) | Test | 725–734 |

### Pomocníci a příprava prostředí

<a id="symbol-839ead9f7074fdcf"></a>
### `_at`

**Účel a vstup:** převádí zadaný počet minut na čas vzhledem k pevné testovací základně `_BASE`. Anotace `int` sama nevynucuje typ vstupu.

**Postup a výstup:** vrátí `_BASE + timedelta(minutes=minutes)`. Nečte aktuální hodiny a neprovádí převod časového pásma. Konkrétní základní datum a zadané testovací časy zůstávají skryté.

**Účinky, chyby a čas:** vlastní tělo nevykonává I/O. Chyba konstrukce časového rozdílu nebo aritmetiky se šíří dál. Nevzniká tím důkaz časového chování skutečného serveru.

<a id="symbol-54441b747fdb81b7"></a>
### `_glucose`

**Účel a vstupy:** připraví testovací řádek glykémie. Přijímá `db`, `user_id`, povinný pojmenovaný `updated` a přepínač `deleted`, jehož výchozí vazba je `False`.

**Postup a výstup:** vytvoří `GlucoseReading` pro předaný účet. Předává skrytou testovací hodnotu a zdroj, `timestamp=updated`, `updated_at=updated`, `is_deleted=deleted` a nový textový klíč z `uuid4()`. Objekt přidá přes `db.add`, počká na `db.flush` a vrátí stejný objekt.

**Účinky a meze:** připravuje databázový zápis. Konstruktor, generování klíče, čtení atributu nebo flush mohou selhat bez místního rollbacku. Neprovádí vlastní commit, refresh, úklid ani klinickou validaci. Čas dokončení flush a vlastnosti modelu určuje nepřečtené okolní prostředí.

<a id="symbol-703ab7a930769a6d"></a>
### `_insulin`

**Účel a vstupy:** připraví testovací řádek inzulinu. Přijímá `db`, `user_id`, povinný pojmenovaný `updated` a přepínač `deleted`, jehož výchozí vazba je `False`.

**Postup a výstup:** vytvoří `InsulinDose` pro předaný účet. Předává skryté množství, druh, jméno a zdroj, `timestamp=updated`, `updated_at=updated`, `is_deleted=deleted` a klíč z `uuid4()`. Objekt přidá přes `db.add`, počká na `db.flush` a vrátí stejný objekt.

**Účinky a meze:** připravuje databázový zápis. Konstruktor, generování klíče, čtení atributu nebo flush mohou selhat bez místního rollbacku. Neprovádí vlastní commit, refresh, úklid ani klinickou validaci. Čas dokončení flush a vlastnosti modelu určuje nepřečtené okolní prostředí.

<a id="symbol-fe8108e31dffce27"></a>
### `_meal_event`

**Účel a vstupy:** připraví testovací řádek jídelní události. Přijímá `db`, `user_id`, povinný pojmenovaný `updated` a přepínač `deleted`, jehož výchozí vazba je `False`.

**Postup a výstup:** vytvoří `MealEvent` pro předaný účet. Předává skrytý název, porci, jednotku a zdroj, klíč z `uuid4()` a oba časové atributy z `updated`. Při `deleted=True` nastaví `deleted_at=updated`, jinak `None`. Objekt přidá přes `db.add`, počká na `db.flush` a vrátí stejný objekt.

**Účinky a meze:** připravuje databázový zápis. Konstruktor, generování klíče, čtení atributu nebo flush mohou selhat bez místního rollbacku. Neprovádí vlastní commit, refresh, úklid ani klinickou validaci. Čas dokončení flush a vlastnosti modelu určuje nepřečtené okolní prostředí.

<a id="symbol-ce52580c11f8ae46"></a>
### `_bp`

**Účel a vstupy:** připraví testovací řádek krevního tlaku. Přijímá `db`, `user_id`, povinný pojmenovaný `updated` a přepínač `deleted`, jehož výchozí vazba je `False`.

**Postup a výstup:** vytvoří `BloodPressureReading` pro předaný účet. Předává skryté hodnoty tlaku a pulsu, `timestamp=updated`, `updated_at=updated`, `is_deleted=deleted` a klíč z `uuid4()`. Objekt přidá přes `db.add`, počká na `db.flush` a vrátí stejný objekt.

**Účinky a meze:** připravuje databázový zápis. Konstruktor, generování klíče, čtení atributu nebo flush mohou selhat bez místního rollbacku. Neprovádí vlastní commit, refresh, úklid ani klinickou validaci. Čas dokončení flush a vlastnosti modelu určuje nepřečtené okolní prostředí.

<a id="symbol-712cf68233633d3b"></a>
### `_hba1c`

**Účel a vstupy:** připraví testovací řádek HbA1c. Přijímá `db`, `user_id`, povinný pojmenovaný `updated` a přepínač `deleted`, jehož výchozí vazba je `False`.

**Postup a výstup:** vytvoří `Hba1cReading` pro předaný účet. Předává skrytou testovací hodnotu, `measured_at=updated`, `updated_at=updated`, `is_deleted=deleted` a klíč z `uuid4()`. Objekt přidá přes `db.add`, počká na `db.flush` a vrátí stejný objekt.

**Účinky a meze:** připravuje databázový zápis. Konstruktor, generování klíče, čtení atributu nebo flush mohou selhat bez místního rollbacku. Neprovádí vlastní commit, refresh, úklid ani klinickou validaci. Čas dokončení flush a vlastnosti modelu určuje nepřečtené okolní prostředí.

<a id="symbol-1b23aa957bbd75ad"></a>
### `_weight`

**Účel a vstupy:** připraví testovací řádek hmotnosti. Přijímá `db`, `user_id`, povinný pojmenovaný `updated` a přepínač `deleted`, jehož výchozí vazba je `False`.

**Postup a výstup:** vytvoří `WeightReading` pro předaný účet. Předává skrytou testovací hodnotu, `measured_at=updated`, `updated_at=updated`, `is_deleted=deleted` a klíč z `uuid4()`. Objekt přidá přes `db.add`, počká na `db.flush` a vrátí stejný objekt.

**Účinky a meze:** připravuje databázový zápis. Konstruktor, generování klíče, čtení atributu nebo flush mohou selhat bez místního rollbacku. Neprovádí vlastní commit, refresh, úklid ani klinickou validaci. Čas dokončení flush a vlastnosti modelu určuje nepřečtené okolní prostředí.

<a id="symbol-ff6611fadec9eb29"></a>
### `_rescue`

**Účel a vstupy:** připraví testovací řádek léčby hypo. Přijímá `db`, `user_id`, povinný pojmenovaný `updated` a přepínač `deleted`, jehož výchozí vazba je `False`.

**Postup a výstup:** vytvoří `RescueEvent` pro předaný účet. Předává skrytý druh jednotky a množství, `timestamp=updated`, `updated_at=updated` a `is_deleted=deleted`. V tomto vlastním volání konstruktoru není argument `idempotency_key`; chování případného modelového výchozího nastavení tím není zjištěno. Objekt přidá přes `db.add`, počká na `db.flush` a vrátí stejný objekt.

**Účinky a meze:** připravuje databázový zápis. Konstruktor, čtení atributu nebo flush mohou selhat bez místního rollbacku. Neprovádí vlastní commit, refresh, úklid ani klinickou validaci. Čas dokončení flush a vlastnosti modelu určuje nepřečtené okolní prostředí.

<a id="symbol-01fabec53eef11d2"></a>
### `_seed_one_of_each`

**Účel a vstupy:** z předané session, účtu a jednoho `updated` připraví sadu sedmi proudů pomocí vlastní mapy `_SEEDERS`.

**Postup a výstup:** postupně čeká na každý pomocník a ukládá `out[name]=row.id`. Po dokončení vrátí slovník názvů proudů a ID. Vlastní `_MODELS` při pozdějších testech spojuje stejné názvy s modelovými třídami.

**Částečný průběh:** jde o posloupnost až sedmi přidání a flushů, nikoli místní atomickou transakci. Při pozdější chybě se částečný slovník nevrátí, ale dřívější změny mohou v session zůstat. Funkce nemá vlastní časový limit ani obnovu.

<a id="symbol-3aeb07f1d6463400"></a>
### `_pull`

**Účel a vstupy:** společný asynchronní obal klientského GET pro `/api/v1/sync/pull/v2`. Přijímá klienta, hlavičky a volitelné `cursor`, `limit`, `streams`; výchozí `streams` je místní text `ALL_STREAMS`.

**Postup a výstup:** vytvoří nový slovník parametrů. Každý z klíčů `cursor`, `limit`, `streams` vloží právě tehdy, když odpovídající vstup není `None`. Prázdný řetězec nebo nula se tím automaticky nevynechají. Vrátí výsledek `await client.get(V2, params=params, headers=headers)`.

**Meze:** neposuzuje HTTP stav, JSON, platnost kurzoru ani oprávnění. Klienta nevytváří, nezavírá, nenastavuje timeout a nezkouší požadavek znovu. Skutečné síťové, aplikační a databázové účinky dodaného klienta nejsou doložené.

<a id="symbol-a03e33ee93eb88b9"></a>
### `_ids`

**Účel a vstupy:** z objektu `body` a jména proudu vytvoří přehled ID.

**Postup a výstup:** čte `body.get(stream, [])` a vrací v původním pořadí `item["id"]` každé položky. Výsledky neřadí a neodstraňuje duplicity.

**Chyby a mez:** chybějící proud a přítomný prázdný seznam oba vedou k `[]`. Chybějící `id`, nesprávný tvar těla či neiterovatelná hodnota se nepřeskakují, mohou vyvolat chybu. Prázdný výsledek proto sám nepotvrzuje přítomnost pole ve schématu odpovědi.

<a id="symbol-8428c20e889b0702"></a>
### `user_b`

**Účel a vstupy:** asynchronní fixture druhého uživatele nad dodanou `db`. Identifikační hodnoty a `_PW_B` jsou skryté.

**Postup a výstup:** vytvoří `User` s heslem předaným importovanému `hash_password`, nastaví `is_active=True`, `is_admin=False`, přidá jej, počká na flush a vrátí objekt uživatele.

**Účinky a úklid:** jde o hashování a přípravu zápisu, pokud se fixture spustí. Funkce používá `return`, nemá vlastní větev po `yield`, odstranění účtu ani rollback při chybě. Přidělení session a její izolace zůstávají úlohou nepřečtené vnější fixture.

<a id="symbol-49fc2e1aa650bece"></a>
### `headers_b`

**Účel a vstupy:** asynchronní fixture přihlašovacích hlaviček pro předané `client` a `user_b`.

**Postup a výstup:** odešle POST na `/api/v1/auth/login` s poli `email` a `password` ze zkušebního uživatele a skrytého `_PW_B`. Požaduje stav `200`; pak sestaví slovník s klíčem `Authorization` z `r.json()["access_token"]`. Prefix i skutečný obsah hlavičky se neopisují.

**Chyby a meze:** HTTP odpověď, JSON, přítomnost klíče a formátování mohou selhat. Samotný návrat hlavičky není kontrolou formátu či oprávnění tokenu. Při `-O` kontrola stavu odpadne, ale POST a sestavení hlavičky zůstanou. Fixture neodvolává token ani neuklízí klienta.

### Testovací scénáře přes klienta

Každý následující test vrací při běžném dokončení implicitní `None`. Platí společné meze výjimek, diagnostiky, transakcí, klienta a úklidu uvedené výše. Žádný zde nemá vlastní časový limit požadavku.

<a id="symbol-58e8bc11e7ced1d6"></a>
### `test_novy_telefon_stahne_kompletni_historii_vsech_streamu`

**Vstupy a cíl:** `client`, `db`, `test_user`, `auth_headers`; první příjem bez kurzoru pro dvě vlastní testovací sady všech sedmi proudů.

**Postup a výsledek:** připraví obě sady, vyžádá GET bez kurzoru, požaduje stav `200` a pro každý proud přesně seřazenou dvojici ID první a druhé sady. Dále požaduje `has_more is False` a neprázdný `next_cursor`.

**Mez:** jde o podmínky pro tyto vložené řádky. Neověřuje reálný telefon, obnovu skutečné historie, dekódovatelnost kurzoru ani všechna pole odpovědi.

<a id="symbol-22cd3663d6759cda"></a>
### `test_novy_telefon_dostane_i_zaznamy_starsi_nez_legacy_okno`

**Vstupy a cíl:** stejná čtveřice klienta a fixture; scénář je pojmenovaný jako příjem záznamů starších než staré časové okno.

**Postup a výsledek:** se zadaným pevným testovacím časem připraví tlak a glykémii. Z odpovědi bez kurzoru požaduje přítomnost obou ID v příslušných proudech. Samostatnou aserci HTTP stavu nemá.

**Mez:** nepožaduje přesnou délku seznamů ani ostatní proudy. Konkrétní časové literály zůstaly skryté; jejich stáří vůči jiným fixture nebylo při tomto přezkumu nezávisle zjišťováno.

<a id="symbol-2345db86f3cd79bd"></a>
### `test_prirustkovy_pull_nic_nezdvoji_a_nic_nevynecha`

**Vstupy a cíl:** klient a běžné databázové fixture; navazující příjmy s vráceným kurzorem.

**Postup a výsledek:** první odpověď musí obsahovat právě připravenou glykémii a tlak. Opakování s jejím kurzorem má prázdné seznamy všech sedmi proudů a `has_more is False`. Potom přidá další glykémii s odděleně zadaným časem události a změny; třetí příjem s kurzorem opakování má vrátit právě její ID.

**Mez:** závěrečná kontrola se týká jen glukózového proudu. Neobnovuje ověření stáří skrytých časů, všech dalších polí nebo všech proudů; prázdné seznamy přes `_ids` neprokazují přítomnost prázdných polí.

<a id="symbol-2c806f6b5d577709"></a>
### `test_shodny_updated_at_se_nepreskoci`

**Vstupy a cíl:** klient a databázové fixture; tři řádky glykémie dostanou stejný vstup `updated`.

**Postup a výsledek:** nejvýše v pěti iteracích požaduje stránky s limitem jedna, sbírá ID a pokračuje vráceným kurzorem. Při nepravdivém `has_more` přestane. Nakonec porovnává seřazené seznamy a samostatně nepřítomnost duplicit.

**Mez a čas:** konečný seznam vyžaduje úplnou množinu tří testovacích ID, nikoli jejich pořadí v odpovědi. Neověřuje poslední `has_more is False` ani skutečné transakční pozice triggerů. Smyčka zůstane konečná i při `-O`, ale závěrečné aserce odpadnou.

<a id="symbol-34d323af27506c65"></a>
### `test_tombstone_dorazi_a_uz_se_nevrati`

**Vstupy a cíl:** klient a databázové fixture; oprava již jednou přečtených sedmi testovacích řádků na smazané.

**Postup a výsledek:** po prvním příjmu uloží kurzor, přes `_MODELS` načte řádky, u jídel vyplní `deleted_at`, jinde `is_deleted=True`, změní `updated_at`, provede flush a zavolá `db.expire_all()`. Druhý příjem musí u každého proudu obsahovat právě stejné ID a příznak smazání. Třetí příjem s dalším kurzorem má prázdné seznamy ID.

**Mez:** u jídla stačí nenulový `deleted_at`, u dalších proudů pravdivost příznaku, nikoli přesné `is True`. Volání `expire_all` není důkazem databázové izolace ani skutečného smazání v telefonu. Po odstranění asercí může i nadále selhat přístup k první položce prázdného seznamu.

<a id="symbol-3af82facd4cd6fde"></a>
### `test_tombstone_na_novem_telefonu_nevzkrisi_data`

**Vstupy a cíl:** klient a databázové fixture; jeden předem smazaný záznam tlaku při příjmu bez kurzoru.

**Postup a výsledek:** ze seznamu tlaku vybere řádky se zadaným ID. Jen pokud nějaký najde, požaduje u prvního `is_deleted is True`.

**Důležitá mez:** prázdný výběr kontrolou projde bez této aserce. Test tedy nevyžaduje doručení tombstonu ani neprovádí skutečnou obnovu lokální databáze; kontroluje příznak případně vráceného prvního řádku.

<a id="symbol-4ef621fb1e690489"></a>
### `test_rozbity_kurzor_vraci_400_ne_500`

**Vstupy a cíl:** `client`, `auth_headers`, parametr `bad_cursor` z uložených skrytých variant.

**Postup a výsledek:** předá parametr `_pull` a požaduje HTTP stav `400`. Neprovádí vlastní dekódování vstupu ani čtení těla chyby.

**Mez:** jde o konečnou sadu konkrétních variant, nikoli důkaz odmítnutí všech chybných tvarů nebo přesného důvodu chyby. Parametrizace není v tomto přezkumu spuštěná.

<a id="symbol-ece63b5cd783dd47"></a>
### `test_naivni_timestamp_v_kurzoru_vraci_400`

**Vstupy a cíl:** klient a hlavičky; scénář je pojmenovaný jako kurzor s časem bez pásma.

**Postup a výsledek:** sestaví JSON s klíči `v` a `glucose_readings`, zakóduje jej jako base64url a odstraní koncové `=`. Vyžádá GET s tímto kurzorem a požaduje stav `400`.

**Mez:** konkrétní časový řetězec i testovací pozice zůstaly skryté. Přezkum nezjišťoval vlastnost časového pásma tohoto literálu a aserce neověřuje důvod odpovědi; neprokazuje úplnou validaci dekodéru.

<a id="symbol-e928a5f1308b4d70"></a>
### `test_po_resetu_kurzoru_dojedou_kompletni_data`

**Vstupy a cíl:** klient a databázové fixture; příjem po chybném kurzoru a následném vynechání kurzoru.

**Postup a výsledek:** připraví sedm řádků. Přímo uvnitř aserce čeká na požadavek se skrytým chybným kurzorem a požaduje `400`. Druhý požadavek kurzor neposílá a u každého proudu se kontroluje přítomnost připraveného ID.

**Mez a optimalizace:** neresetuje uložený kurzor skutečného klienta, pouze jej v druhém volání vynechá. Při `-O` zmizí celá první aserce i její HTTP volání. Přítomnost ID v druhé odpovědi není přesným porovnáním všech řádků či duplicit.

<a id="symbol-cf0f02c067dd6d30"></a>
### `test_strankovani_poslada_vsechny_stranky`

**Vstupy a cíl:** klient a databázové fixture; pět testovacích glykémií a limit dvě na stránku.

**Postup a výsledek:** v `while True` sbírá ID, bere další kurzor a zvyšuje počet stránek. Asercí požaduje nejvýše šest vrácených stránek; skončí při nepravdivém `has_more`. Nakonec požaduje přesně původní pořadí pěti ID a žádné duplicity.

**Mez a čas:** pojistka po šesté stránce je aserce, nikoli timeout. Při `-O` zmizí; stále pravdivé `has_more` pak může vést k nekonečnému opakování. Tento zdroj neposuzuje stejný průchod všech ostatních proudů.

<a id="symbol-24bfd032bcc9b916"></a>
### `test_has_more_zohlednuje_i_vedlejsi_streamy`

**Vstupy a cíl:** klient a databázové fixture; tři řádky tlaku mají prověřit stránkování vedlejšího proudu.

**Postup a výsledek:** první stránka s limitem dvě musí vrátit první dvě ID a `has_more is True`. Druhá se získaným kurzorem má zbylé ID a `has_more is False`.

**Mez:** vyžaduje přesné booleany, ale scénář pokrývá právě dvě stránky tlaku. Neověřuje všechny vedlejší proudy, smíšenou zátěž ani nezávisle HTTP stav odpovědí.

<a id="symbol-bc72beb9de0aabb0"></a>
### `test_feed_nikdy_nevrati_cizi_data`

**Vstupy a cíl:** klient, databáze, oba testovací uživatelé a jejich hlavičky. Vlastní tělo deklarované `auth_headers` nepoužije.

**Postup a výsledek:** připraví po sedmi řádcích pro účet A a B. Požadavek odešle s `headers_b`; v každém proudu zakáže ID řádku A a vyžaduje právě jediný vlastní řádek B.

**Mez:** jde o dva konkrétní účty a tuto přípravu dat, nikoli všeobecnou prověrku autorizace nebo důkaz izolace skutečných fixture. Odpověď pro účet A zde není samostatně kontrolována.

<a id="symbol-1b7a1b0fa2eca0ce"></a>
### `test_cizi_kurzor_neprosakne_data`

**Vstupy a cíl:** klient, databáze, oba uživatelé a obě sady hlaviček.

**Postup a výsledek:** nejprve připraví data A a načte jeho kurzor. Potom připraví data B, použije hlavičky B spolu s kurzorem A a u každého proudu požaduje přesný seznam s jediným ID B.

**Mez:** kontroluje dané pořadí přípravy a konkrétní cizí kurzor. Nezkoumá všechny ručně změněné vysoké pozice, podpisy kurzoru ani všechny způsoby úniku dat.

<a id="symbol-446d0f751fbca4d8"></a>
### `test_feed_bez_tokenu_nic_nevyda`

**Vstupy a cíl:** pouze dodaný `client`.

**Postup a výsledek:** zavolá přímo `client.get(V2)` bez výslovně předaných hlaviček a požaduje stav `401` nebo `403`. Tělo odpovědi neposuzuje.

**Mez:** vynechání parametru hlaviček nedokládá nepřítomnost výchozích cookies či autentizace v dodaném klientovi. Při `-O` požadavek zůstane, stavová aserce odpadne.

<a id="symbol-7c99397ecbfee2c7"></a>
### `test_starsi_klient_neposune_kurzor_novych_streamu`

**Vstupy a cíl:** klient a databázové fixture; první volání bez výslovně požadovaných doplňkových proudů.

**Postup a výsledek:** připraví sedm řádků a zavolá `_pull(streams=None)`, což vynechá dotazový klíč. Hlavní proudy mají svá ID, vedlejší prázdné seznamy ID. Další volání s vráceným kurzorem a výchozím `ALL_STREAMS` musí vrátit vedlejší ID.

**Mez:** neporovnává dekódované pozice ani neaktualizuje skutečný telefon. První prázdná kontrola přes `_ids` může projít i při nepřítomném poli. Závěrečné hlavní proudy se neporovnávají.

<a id="symbol-c1c0e24f7656675d"></a>
### `test_preklep_ve_streams_nezastavi_glukozu`

**Vstupy a cíl:** klient a databázové fixture; textový výběr proudů odlišný od místních známých názvů.

**Postup a výsledek:** připraví sedm řádků a odešle skrytou variantu `streams`. Dodatečné jednotlivé čtení softwarového formátu před čistopisem potvrdilo, že její čtyři části nejsou žádným ze sedmi vlastních názvů proudů. Test požaduje `200` a přesný seznam vlastních ID všech tří hlavních proudů.

**Mez:** neporovnává výstup vedlejších proudů ani soubor s mobilní konstantou. Přezkum nově nepřečetl implementaci serverového parseru a jeho obecnou toleranci z jediného scénáře nevyvozuje.

### Přímé kontroly parseru a kurzoru

Následující funkce volají importované metody `SyncService` přímo. Jejich implementace zůstává v tomto zdrojovém přezkumu nepřečtená; dosavadní produkční karty výše mají vlastní platnost.

<a id="symbol-7fd2e5fcf74fafaf"></a>
### `test_parse_change_streams_je_fail_open`

**Vstupy a postup:** bez argumentů porovnává `parse_change_streams(None)`, prázdný text a zadaný neznámý softwarový název s `CORE_CHANGE_STREAMS`. U požadavku na `blood_pressure` vyžaduje, aby výsledek stále obsahoval všechny hlavní proudy.

**Výstup a mez:** zamýšleným výsledkem jsou tyto konečné rovnosti a zahrnutí množiny; nejsou důkazem tolerance všech typů chybných vstupů. Při `-O` zmizí všechna tato volání služby, protože leží uvnitř asercí.

<a id="symbol-77c6a4df6ea2af86"></a>
### `test_parse_change_streams_prijme_mobilni_konstantu`

**Vstupy a postup:** bez argumentů předá vlastní `ALL_STREAMS` parseru a požaduje množinovou rovnost výsledku se sjednocením importovaných hlavních a vedlejších proudů.

**Mez a optimalizace:** množina neověřuje pořadí ani duplicity. Název funkce neprokazuje, že byl čten či porovnán skutečný mobilní soubor. Při `-O` zůstane přiřazení s voláním parseru, pouze následná kontrola zmizí.

<a id="symbol-28a013779031de30"></a>
### `test_kurzor_prezije_round_trip_vcetne_volitelnych_streamu`

**Vstupy a postup:** vytvoří sedmiproudový slovník testovacích pozic obsahujících UTC datum nebo `None` a skrytá pořadí. Výsledek `_encode_change_cursor` ihned předá `_decode_change_cursor` a požaduje rovnost se vstupním slovníkem.

**Výstup a mez:** rovnost se týká zadané konečné sady. Neověřuje podpis, vazbu na uživatele, všechny formáty ani skutečnou komunikaci klienta. Při `-O` oba převody zůstanou, aserce rovnosti odpadne.

<a id="symbol-bd0da935f2670fef"></a>
### `test_stary_kurzor_bez_novych_streamu_je_dotahne_od_nuly`

**Vstupy a postup:** kodéru předá pouze tři hlavní pozice, výstup dekóduje a pro každou položku importovaného `OPTIONAL_CHANGE_STREAMS` požaduje dvojici `(None, 0)`. Číslice nula je softwarovým počátečním posunem, nikoli zdravotní hodnotou; byla dočtena samostatně až v doplňku před čistopisem.

**Mez:** nepředává přímo archivovaný řetězec staré verze. Scénář vychází z neúplného slovníku předaného importovanému kodéru; jeho samotné jméno neprokazuje pokrytí všech historických verzí. Při `-O` převody zůstanou, jednotlivé aserce pozic zmizí.

<a id="symbol-b76104a366549a69"></a>
### `test_rozbity_kurzor_hodi_valueerror`

**Vstupy a postup:** parametr `bad` pochází z uložených skrytých variant. U přímého volání dekodéru používá `with pytest.raises(ValueError)`.

**Výstup a mez:** požaduje výjimku této rodiny, ne konkrétní zprávu či příčinu. Návrat bez výjimky nebo jiná neslučitelná chyba neodpovídají zamýšlené kontrole. Kontext zůstává i při `-O`; není zde proveden skutečný běh importovaného dekodéru.

<a id="symbol-4665a1a459afa4a6"></a>
### `test_naivni_timestamp_v_kurzoru_je_odmitnut`

**Vstupy a postup:** sestaví JSON se značkou verze a pozicí glukózového proudu, zakóduje jej do base64url bez koncového `=` a požaduje při přímém dekódování `ValueError` pomocí kontextu pytest.

**Mez:** konkrétní testovací časový řetězec zůstal skrytý; jeho časové pásmo nebylo nezávisle zjištěno. Požadovaná výjimka sama nerozlišuje příčinu. Konstrukce i kontext dekódování zůstanou při `-O`; neprokazují univerzální validaci nebo skutečný výsledek běhu.

### Platnost a doklady tohoto doplnění

Vlastní zdrojový podklad obsahuje 36 kontraktů a 79 ručně popsaných případů; všechny případy mají stav **NEPROVEDENO** a skutečný výsledek `NULL`. Sada nepřidává klinické očekávání ani výsledek instalace, telefonu, transakční souběžnosti nebo obnovy.

Původní zdrojová pečeť zůstává zachovaná. Dvě následné softwarové upřesňující informace — charakter varianty `streams` a počáteční posun kurzoru — mají samostatné doložení před vytvořením tohoto textu. Původní čtení tím zpětně nerozšiřují. Identifikátory 35 symbolů a souborový kontext modulu se nepřejmenovávají ani neslučují s produkčními kartami nebo jiným testem.
