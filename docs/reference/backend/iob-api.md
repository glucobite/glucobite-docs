# IOB: úplná reference routeru a vstupních schémat

[Reference](../README.md) · [Výklad a souvislosti](../../api/iob.md)

Vlastník: backend, API IOB. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

66 kontrol provedlo původní Pydantic modely a těla handlerů. Registrace HTTP, autentizace, locale, služby, DB a fronta byly explicitní recordery. SQL výrazy sestaveny, neprovedeny; výchozí chyba naivního konce vykonána v původním začátku časové služby před DB. Nešlo o HTTP integrační ani produkční test.


## `backend/routers/iob.py` — celý modul


<a id="symbol-3e939afc5050a98a"></a>

### `_floor_from_timestamp`

Identita `SYMBOL-3e939afc5050a98a`.

```python
_floor_from_timestamp(value: Optional[datetime], max_days: int) -> Optional[datetime]
```

None ponechá, naive začátek opatří UTC a příliš starý čas posune na hranici zadaného počtu dní.

**Účinky, chyby a čas:** Čistý výpočet a upozornění v logu při omezení; budoucí čas nezkracuje.

**Návaznosti a ověření:** Validace obou vstupních schémat; vykonány meze 90 a 400 dní i budoucí vstup.


<a id="symbol-5f3c58ff9c3216e7"></a>

### `RecalculateRequest`

Identita `SYMBOL-5f3c58ff9c3216e7`.

```python
RecalculateRequest(BaseModel)
```

Pydantic tělo s volitelným začátkem, koncem a nejvýše 500 novými časy dávek.

**Účinky, chyby a čas:** Parsuje datetime; začátek má další validátor, konec nikoli. Pořadí mezí neověřuje.

**Návaznosti a ověření:** POST recalculate; ověřeno 500/501 časů i naive konec. Seznam časů není seznam skutečně uložených dávek.


<a id="symbol-e64c6610ba39c36b"></a>

### `RecalculateRequest._clamp_from`

Identita `SYMBOL-e64c6610ba39c36b`.

```python
_clamp_from(cls, v: Optional[datetime]) -> Optional[datetime]
```

Deleguje normalizaci a omezení začátku na 90 dní.

**Účinky, chyby a čas:** Čisté plus případný log společného helperu.

**Návaznosti a ověření:** Nezadané pole zachová None; nové časy dávek mají další pravidla ve službě.


<a id="symbol-8254fec1f0301cba"></a>

### `IOBPointResponse`

Identita `SYMBOL-8254fec1f0301cba`.

```python
IOBPointResponse(BaseModel)
```

Schéma bodu s časem, IOB, volitelnou CGM a počtem dávek; umí číst atributy objektu.

**Účinky, chyby a čas:** Serializace bez výpočtu; nevystavuje created_at ani calculation_basis.

**Návaznosti a ověření:** Odpověď GET timeline; schéma přečteno, samotná HTTP serializace při tvorbě dokumentace nebyla vykonána.


<a id="symbol-f47724bf1decc163"></a>

### `FullRecalculateRequest`

Identita `SYMBOL-f47724bf1decc163`.

```python
FullRecalculateRequest(BaseModel)
```

Pydantic tělo s jediným volitelným začátkem plného přepočtu.

**Účinky, chyby a čas:** Parsuje čas, neobsahuje seznam dávek ani konec.

**Návaznosti a ověření:** POST full; prázdné tělo ponechá None a tím nevnucuje celé službě 400denní limit.


<a id="symbol-e633a923f57f84bb"></a>

### `FullRecalculateRequest._clamp_from`

Identita `SYMBOL-e633a923f57f84bb`.

```python
_clamp_from(cls, v: Optional[datetime]) -> Optional[datetime]
```

Explicitní začátek předá společnému helperu s limitem 400 dní.

**Účinky, chyby a čas:** Čisté, při omezení vznikne log.

**Návaznosti a ověření:** Starý začátek i nezadaná hodnota skutečně ověřeny.


<a id="symbol-7b96cd447b0a186e"></a>

### `_parse_dt`

Identita `SYMBOL-7b96cd447b0a186e`.

```python
_parse_dt(value) -> Optional[datetime]
```

Nepravdivou hodnotu nahradí None, text převede pomocí fromisoformat a jiný objekt vrátí.

**Účinky, chyby a čas:** Čisté; vadný text vyvolá ValueError, naive času nepřidává UTC.

**Návaznosti a ověření:** Obnova časů z uloženého slovníku požadavku pro úlohu na pozadí.


<a id="symbol-5e06468c6ad069d8"></a>

### `_bg_recalculate`

Identita `SYMBOL-5e06468c6ad069d8`.

```python
_bg_recalculate(user_id: int, request_data: dict)
```

Neprázdné nové časy předá jako new_doses; jinak požádá o window se zadanými mezemi nebo posledními 24 hodinami do nyní.

**Účinky, chyby a čas:** Logování a asynchronní delegace společné bráně, bez vlastní DB session. Chyby parsování nemají vlastní zachycení.

**Návaznosti a ověření:** Původní tělo vykonáno se záznamníkem run_iob_recalc; ověřena přednost nových dávek i výchozí interval.


<a id="symbol-a0a461cf782cac60"></a>

### `_bg_recalculate_full`

Identita `SYMBOL-a0a461cf782cac60`.

```python
_bg_recalculate_full(user_id: int, from_timestamp: Optional[str])
```

Předá účet a parsovaný začátek společné bráně jako kind full se zdrojem api_full.

**Účinky, chyby a čas:** Logování a delegace; nepřidává vlastní limit ani zápis do DB.

**Návaznosti a ověření:** Obal pro BackgroundTasks plné operace; cesta se začátkem None vykonána se záznamníkem.


<a id="symbol-d7e27c0bf59c5fa1"></a>

### `_queue_while_running`

Identita `SYMBOL-d7e27c0bf59c5fa1`.

```python
_queue_while_running(user_id: int, *, full: bool=False, from_time: Optional[datetime]=None, new_dose_timestamps: Optional[List[datetime]]=None) -> dict
```

Synchronně sloučí plný požadavek, nejstarší nový čas nebo začátek okna a vrátí queued se zprávou.

**Účinky, chyby a čas:** Mění sdílenou paměťovou frontu přes _merge_pending a loguje. Konec okna neuchovává.

**Návaznosti a ověření:** Obsazená větev obou endpointů; směrování a normalizace ověřeny s explicitním záznamníkem sloučení, nikoli skutečným souběhem.


<a id="symbol-7a89826312d8b5e2"></a>

### `recalculate_iob`

Identita `SYMBOL-7a89826312d8b5e2`.

```python
recalculate_iob(request: RecalculateRequest, background_tasks: BackgroundTasks, current_user=Depends(get_current_user))
```

Při běžícím přepočtu přihlášeného účtu zařadí požadavek; jinak serializuje zadané časové vstupy, naplánuje úlohu a vrátí started.

**Účinky, chyby a čas:** Paměťová fronta nebo plánování; dekorátor určuje HTTP 202. Odpověď neznamená dokončený přepočet.

**Návaznosti a ověření:** Rozhodovací větve přímo vykonány se syntetickým uživatelem a Tasks; HTTP a autentizační integrace nebyly spuštěny.


<a id="symbol-5926cf1ac57d9c05"></a>

### `recalculate_iob_full_endpoint`

Identita `SYMBOL-5926cf1ac57d9c05`.

```python
recalculate_iob_full_endpoint(request: FullRecalculateRequest, background_tasks: BackgroundTasks, current_user=Depends(get_current_user))
```

Zařadí přihlášenému účtu plný požadavek nebo naplánuje obal s ISO začátkem či None.

**Účinky, chyby a čas:** Plánování a logická fronta, HTTP 202; další stav výpočtu zůstává v interních stavech a logu.

**Návaznosti a ověření:** Přímé větve queued/started ověřeny; žádný skutečný provozní přepočet se nespouštěl.


<a id="symbol-d883757a26ab0ce6"></a>

### `get_iob_timeline`

Identita `SYMBOL-d883757a26ab0ce6`.

```python
get_iob_timeline(hours: int=Query(default=24, ge=1, le=168), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí uložené body účtu od nyní minus požadovaný počet hodin, vzestupně podle času.

**Účinky, chyby a čas:** Jeden čtecí SQL dotaz bez horní meze, limitu, deduplikace a přepočtu. HTTP Query dovoluje 1–168 hodin, výchozí 24.

**Návaznosti a ověření:** Původní výraz a dodaný výsledek ověřeny záznamníkem, nikoli provedením SQL tohoto handleru. Přímé volání nenahrazuje HTTP validaci.


<a id="symbol-4e23fe660835e9ae"></a>

### `IobNastaveniPolozka`

Identita `SYMBOL-4e23fe660835e9ae`.

```python
IobNastaveniPolozka(BaseModel)
```

Schéma podtypu o délce 1–50 znaků a volitelných celých DIA/peak v rozsahu 0–10000.

**Účinky, chyby a čas:** Strukturální validace; skutečné povolené kombinace a kroky kontroluje až služba.

**Návaznosti a ověření:** PUT normalizuje podtyp a doplní zvolené přednastavení před významovou validací.


<a id="symbol-6c62440bc1c0a505"></a>

### `IobNastaveniRequest`

Identita `SYMBOL-6c62440bc1c0a505`.

```python
IobNastaveniRequest(BaseModel)
```

Schéma nejvýše 12 položek, jedné ze čtyř předvoleb a poznámky nejvýše 500 znaků; výchozí vlastní režim s prázdným seznamem.

**Účinky, chyby a čas:** Pydantic kontrola; sama netvoří šest podtypů předvolby ani neodmítá duplicity.

**Návaznosti a ověření:** Ověřeno odmítnutí 13 položek, neznámé předvolby a dlouhé poznámky.


<a id="symbol-6d51f5250ae3e26f"></a>

### `_locale_uzivatele`

Identita `SYMBOL-6d51f5250ae3e26f`.

```python
_locale_uzivatele(db: AsyncSession, user_id: int, request) -> str
```

Načte profil účtu a spolu s požadavkem jej předá společnému rozhodnutí o jazyce.

**Účinky, chyby a čas:** Jeden čtecí SQL dotaz; chyby předává. Bez profilu rozhoduje hlavička nebo výchozí jazyk.

**Návaznosti a ověření:** Celé tělo i resolver přečteny; kontroly handlerů měly explicitní český callback, DB načítání profilu nevykonáno.


<a id="symbol-d79cf076fff41e28"></a>

### `get_iob_nastaveni`

Identita `SYMBOL-d79cf076fff41e28`.

```python
get_iob_nastaveni(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> dict
```

Načte efektivní historii a sadu parametrů přihlášeného účtu a vrátí jejich API popis.

**Účinky, chyby a čas:** Čtení přes službu, bez vlastního commitu nebo zachycení chyb.

**Návaznosti a ověření:** Předání identity přímo ověřeno záznamníkem služby; samotná parametrická služba má oddělené RAM SQL ověření.


<a id="symbol-8d9fe5727745fb67"></a>

### `get_iob_nabeh_nanecisto`

Identita `SYMBOL-8d9fe5727745fb67`.

```python
get_iob_nabeh_nanecisto(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> dict
```

Načte 60 nejnovějších odhadů účtu, vybere první každého podtypu a serializuje; chyba dotazu vede k dostupne=False a prázdnému seznamu.

**Účinky, chyby a čas:** Čtení DB; po chybě rollback a log typu výjimky. Záchyt nepokrývá pozdější popis_radku; úspěšný prázdný dotaz znamená dostupne=True.

**Návaznosti a ověření:** Handler vykonán s dodanými řádky, explicitní serializací a simulovanou chybou session. Výpočet náběhu má samostatnou referenci.


<a id="symbol-f7662a0e4d338a9d"></a>

### `put_iob_nastaveni`

Identita `SYMBOL-f7662a0e4d338a9d`.

```python
put_iob_nastaveni(body: IobNastaveniRequest, request: Request, background_tasks: BackgroundTasks, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> dict
```

Normalizuje položky, rozvine předvolbu a deleguje validaci a zápis pro daný účet. Specializovanou chybu převede na 422, jinak commitne, při změně naplánuje devítihodinový přepočet a znovu načte nastavení.

**Účinky, chyby a čas:** DB delegace, commit/rollback, audit ve službě a úloha na pozadí. Explicitní čísla mají přednost před pevnými předvolbami Loop a 5 h. I beze změny commitne, ale úlohu nepřidá; další chyby předává.

**Návaznosti a ověření:** Dokumentační ověření s 66 kontrolami ověřilo původní modely a přímé větve s explicitními závislostmi, rozšíření šesti podtypů, chyby i plánování. Nešlo o HTTP nebo produkční test.
