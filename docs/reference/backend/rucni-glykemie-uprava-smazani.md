# Ruční glykémie: serverová úprava a smazání

[Reference implementace](../README.md) · [Postup, rozhraní a souvislosti](../../technika/rucni-glykemie-server.md) · [Příjem a historie](glucose-ingest.md)

Server rozlišuje založení nového měření od opravy nebo smazání již existujícího ručního měření. Tyto operace používají identitu přihlášeného účtu a jeho `idempotency_key`. Cesta sama nepřijímá nový zdroj měření ani nový klíč. Automaticky přijaté měření nelze tímto rozhraním změnit na ruční.

Níže je jedenáct vlastních deklarací ze tří souborů, včetně dvou datových deklarací. Jde o statický výklad jejich aktuálních těl a vymezených návazností. HTTP, validace modelu, databáze, audit ani mobilní synchronizace nebyly v tomto průchodu spuštěny. Číselné příklady jsou syntetické a mají stav **NOT_EXECUTED**. Starší příjem a výpočty nejsou touto kapitolou znovu ověřeny.


<a id="symbol-2991773df5f66975"></a>

## `_KLIC_RUCNI`

Společná FastAPI deklarace povinného klíče pro PATCH a DELETE.

Zdroj `backend/routers/glucose.py:98–98`. Druh: `data_declaration`.

```python
_KLIC_RUCNI = Path(..., min_length=1, max_length=36, description="idempotency_key")
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `klic` | `str`; povinný argument; min_length=1, max_length=36; bez UUID patternu v této deklaraci |

**Výstup:** Objekt Path vytvořený při zavedení routeru; nejde o funkci ani měření.

**Průběh a větve:** Ellipsis označuje povinný argument; oba handlery tuto stejnou hodnotu používají jako default svého parametru klic.

**Vedlejší účinky:** Připravuje metadata HTTP validace; sama nečte databázi, nemění záznam a neodesílá požadavek.

**Chyby a hranice:** Nekontroluje existenci, vlastnictví, zdroj ani formát UUID. Chybné vstupy může zastavit framework ještě před handlerem.

**Návaznosti:** Default klic v update_manual_reading a delete_manual_reading.

**Čas a životní cyklus:** Deklarace modulu; validaci konkrétního požadavku provede framework.

**Příklad / kontrola — NOT_EXECUTED:** klic o 37 znacích. Očekávání podle zdroje: Path descriptor deklaruje horní délku 36; přesná framework odpověď nebyla spuštěna.

<a id="symbol-efa89781b4aaf1cc"></a>

## `_audit_kontext`

Sestaví dvojici IP a omezeného user-agent pro předání auditu.

Zdroj `backend/routers/glucose.py:101–103`. Druh: `function`.

```python
def _audit_kontext(request: Request) -> tuple[Optional[str], Optional[str]]:
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `request` | `Request`; povinný argument |

**Výstup:** tuple[Optional[str], Optional[str]]: delegovaná IP a nejvýše prvních 500 znaků user-agent nebo None.

**Průběh a větve:** Čte hlavičku user-agent, vyhodnotí _client_ip(request), potom vrátí původní řetězec zkrácený [:500], je-li truthy.

**Vedlejší účinky:** Čte předaný request; neprovádí vlastní auditní zápis ani anonymizaci, neukládá ani nečte skutečné hlavičky během této dokumentační práce.

**Chyby a hranice:** Žádný vlastní catch; neověřuje původ či pravdivost hlaviček. Prázdný řetězec přechází na None, řetězec složený z mezer zůstává.

**Návaznosti:** Oba nové ruční handlery; IP pravidla deleguje existujícímu _client_ip.

**Čas a životní cyklus:** Synchronně jednou na začátku handleru, před await service.

**Příklad / kontrola — NOT_EXECUTED:** request s user-agent delším než 500 znaků. Očekávání podle zdroje: Vrátí dvojici delegované IP a prvních 500 znaků řetězce; nečte se skutečný request.

<a id="symbol-2b6a11793a50beaf"></a>

## `update_manual_reading`

Předá změnu konkrétního ručního záznamu službě a přeloží její stav na odpověď API.

Zdroj `backend/routers/glucose.py:114–132`. Druh: `async_function`.

```python
async def update_manual_reading(
    body: ManualGlucoseUpdate,
    request: Request,
    klic: str = _KLIC_RUCNI,
    current_user=Depends(get_current_user),
    service: GlucoseService = Depends(_service),
) -> GlucoseReadingRead:
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `body` | `ManualGlucoseUpdate`; povinný argument |
| `request` | `Request`; povinný argument |
| `klic` | `str`; výchozí `_KLIC_RUCNI` |
| `current_user` | `bez lokální anotace; Depends(get_current_user)` |
| `service` | `GlucoseService`; výchozí `Depends(_service)` |

**Výstup:** GlucoseReadingRead po model_validate(r); běžná úspěšná odpověď PATCH používá výchozí 200.

**Průběh a větve:** Sestaví auditní kontext; await service.uprav_rucni(current_user.id,klic,value=body.value,timestamp=body.timestamp,ip_address=ip,user_agent=ua). nenalezeno ->404 reading_not_found; neni_rucni ->403 not_manual; smazano ->409 reading_deleted; jinak model_validate(r).

**Vedlejší účinky:** Deleguje skutečný zápis, audit, commit a refresh službě. Identitu uživatele nebere z JSON; nepřidává pole source ani jiný klíč.

**Chyby a hranice:** Vlastní obecný catch chybí; propagují chyby služby i výstupní validace. Neznámý status není výslovně odmítnut a přejde na model_validate. Vstupní validace může selhat před vstupem do těla.

**Návaznosti:** PATCH /api/v1/glucose/readings/manual/{klic}; navazuje na ManualGlucoseUpdate a GlucoseService.uprav_rucni.

**Čas a životní cyklus:** Jeden asynchronní požadavek; nepřidává vlastní lock, timeout nebo retry.

**Příklad / kontrola — NOT_EXECUTED:** service.uprav_rucni vrátí nenalezeno,None. Očekávání podle zdroje: Handler vyvolá HTTPException404/reading_not_found, neprovádí model_validate.

<a id="symbol-9a99d6f2685fc2e3"></a>

## `delete_manual_reading`

Vyžádá soft delete ručního záznamu a vrátí prázdnou odpověď.

Zdroj `backend/routers/glucose.py:143–155`. Druh: `async_function`.

```python
async def delete_manual_reading(
    request: Request,
    klic: str = _KLIC_RUCNI,
    current_user=Depends(get_current_user),
    service: GlucoseService = Depends(_service),
) -> Response:
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `request` | `Request`; povinný argument |
| `klic` | `str`; výchozí `_KLIC_RUCNI` |
| `current_user` | `bez lokální anotace; Depends(get_current_user)` |
| `service` | `GlucoseService`; výchozí `Depends(_service)` |

**Výstup:** Response se statusem 204 a bez vlastního JSON těla.

**Průběh a větve:** Předá current_user.id, klíč a auditní kontext službě. nenalezeno ->404 reading_not_found; neni_rucni ->403 not_manual; všechny ostatní statusy ->204, v současné službě ok nebo uz_smazano.

**Vedlejší účinky:** Změnu tombstone a audit deleguje službě; klientský požadavek zde neprovádí fyzický DELETE řádku.

**Chyby a hranice:** Žádný obecný catch. Neznámý stav by také prošel do 204; tato mez je smlouva handleru, nikoli tvrzení o pozorované vadě.

**Návaznosti:** DELETE /api/v1/glucose/readings/manual/{klic}; GlucoseService.smaz_rucni.

**Čas a životní cyklus:** Jeden await služby; opakovaný ruční tombstone může vrátit 204 bez dalšího auditu.

**Příklad / kontrola — NOT_EXECUTED:** service.smaz_rucni vrátí uz_smazano. Očekávání podle zdroje: Handler vrátí prázdnou Response204 stejně jako pro ok.

<a id="symbol-969e66d6febae71b"></a>

## `GlucoseService.ZDROJ_RUCNI`

Jedno společné porovnávací označení zdroje povoleného pro ruční mutace.

Zdroj `backend/services/glucose_service.py:333–333`. Druh: `data_declaration`.

```python
    ZDROJ_RUCNI = "manual"
```

**Parametry:** žádné; jde o datovou deklaraci.

**Výstup:** Řetězec manual; nejde o callable ani samostatnou kontrolu.

**Průběh a větve:** uprav_rucni i smaz_rucni porovnávají r.source != self.ZDROJ_RUCNI před větví is_deleted.

**Vedlejší účinky:** Konstanta sama nemění zdroj měření ani nepřevádí automatické měření na ruční.

**Chyby a hranice:** Porovnání je přesné a neprovádí strip ani změnu velikosti písmen.

**Návaznosti:** GlucoseService.uprav_rucni a GlucoseService.smaz_rucni.

**Čas a životní cyklus:** Třídní deklarace, použitá při každé ruční mutaci.

**Příklad / kontrola — NOT_EXECUTED:** r.source obsahuje jiný řetězec než manual. Očekávání podle zdroje: Obě service metody zamítnou před kontrolou is_deleted; konstanta sama nic neukládá.

<a id="symbol-56c17f48fbc14b91"></a>

## `GlucoseService._rucni_podle_klice`

Předá identitu záznamu existujícímu repository.

Zdroj `backend/services/glucose_service.py:335–338`. Druh: `async_function`.

```python
    async def _rucni_podle_klice(
        self, user_id: int, klic: str
    ) -> Optional[GlucoseReading]:
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `self` | `instance GlucoseService` |
| `user_id` | `int`; povinný argument |
| `klic` | `str`; povinný argument |

**Výstup:** Optional[GlucoseReading], přímo await výsledku repository.

**Průběh a větve:** Volá get_by_idempotency_key(user_id,klic). Převzatá přesně připnutá repository smlouva omezuje čtení účtem i klíčem a zahrnuje smazané řádky. Helper sám nekontroluje source, tuto kontrolu provedou jeho callerové.

**Vedlejší účinky:** Delegované DB čtení bez vlastního commitu.

**Chyby a hranice:** Databázové chyby a neočekávaná vícenásobnost z repository mohou propagovat. Nenalezení je None.

**Návaznosti:** Obě ruční service metody. Kanonické repository SYMBOL-bec4bbc614845450 je převzatý kontext, bez nové body QA.

**Čas a životní cyklus:** Asynchronní vyhledání před kontrolou zdroje a tombstone.

**Příklad / kontrola — NOT_EXECUTED:** uživatel a neprázdný klíč jsou předány helperu. Očekávání podle zdroje: Vrací await výsledku repo.get_by_idempotency_key s oběma argumenty, další omezení vyžaduje převzetí existující smlouvy repo.

<a id="symbol-ea51c47d434d3e56"></a>

## `GlucoseService.uprav_rucni`

Změní dodanou hodnotu nebo čas existujícího ručního měření a vytvoří auditní událost.

Zdroj `backend/services/glucose_service.py:340–378`. Druh: `async_function`.

```python
    async def uprav_rucni(
        self,
        user_id: int,
        klic: str,
        *,
        value: Optional[float],
        timestamp: Optional[datetime],
        ip_address: Optional[str] = None,
        user_agent: Optional[str] = None,
    ) -> tuple[str, Optional[GlucoseReading]]:
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `self` | `instance GlucoseService` |
| `user_id` | `int` |
| `klic` | `str` |
| `value` | `Optional[float]`; výchozí `žádný; argument je povinný, ale může být None`; pouze klíčové slovo |
| `timestamp` | `Optional[datetime]`; výchozí `žádný; argument je povinný, ale může být None`; pouze klíčové slovo |
| `ip_address` | `Optional[str]`; výchozí `None`; pouze klíčové slovo |
| `user_agent` | `Optional[str]`; výchozí `None`; pouze klíčové slovo |

**Výstup:** tuple[str, Optional[GlucoseReading]]: nenalezeno,None; neni_rucni,r; smazano,r; nebo ok,r.

**Průběh a větve:** Lookup; přesný source check; tombstone check. Vytvoří původní mapu value/timestamp. Hodnotu value odlišnou od None převede pomocí float, timestamp odlišný od None přiřadí bez vlastní další validace. Vytvoří novou mapu, await audit.log(glucose.manual_updated,...), await db.commit(), await db.refresh(r), info log s ID, potom ok,r. Auditní časový text používá existující _aware(...).isoformat().

**Vedlejší účinky:** Mění ORM objekt, žádá auditní zápis/flush, commit, refresh a strukturovaný info log. Auditní old/new mapy obsahují hodnotu a čas; existence tohoto zdrojového toku není privacy či provozní schválení.

**Chyby a hranice:** Žádný vlastní rollback/catch/lock. Chyby převodu, auditu, DB, refresh nebo loggeru propagují. Refresh či logger může selhat po commitu, proto chyba odpovědi sama nedokazuje neuložení. Přímý caller může dodat obě None; služba sama neprovádí vstupní schema validaci ani zákaz nulové změny.

**Návaznosti:** update_manual_reading; _rucni_podle_klice; AuditService.log; _aware.

**Čas a životní cyklus:** Kontroly před mutací; audit před commitem; refresh a info log až po commitu. Žádný vlastní optimistický revision guard nebo retry.

**Příklad / kontrola — NOT_EXECUTED:** nalezený ruční aktivní řádek a value=6.2,timestamp=None. Očekávání podle zdroje: Přepíše value na float, vytvoří old/new audit mapy, await audit.log, commit, refresh a info log, vrátí ok,r.

<a id="symbol-2addbb5e0fd2a0ee"></a>

## `GlucoseService.smaz_rucni`

Označí existující ruční měření jako smazané a zapíše audit.

Zdroj `backend/services/glucose_service.py:380–410`. Druh: `async_function`.

```python
    async def smaz_rucni(
        self,
        user_id: int,
        klic: str,
        *,
        ip_address: Optional[str] = None,
        user_agent: Optional[str] = None,
    ) -> str:
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `self` | `instance GlucoseService` |
| `user_id` | `int` |
| `klic` | `str` |
| `ip_address` | `Optional[str]`; výchozí `None`; pouze klíčové slovo |
| `user_agent` | `Optional[str]`; výchozí `None`; pouze klíčové slovo |

**Výstup:** str: nenalezeno, neni_rucni, uz_smazano nebo ok.

**Průběh a větve:** Lookup a source check před tombstone. U již smazaného ručního řádku vrátí uz_smazano. Jinak nastaví is_deleted=True, await audit.log(glucose.manual_deleted,old_value={value,timestamp},new_value={is_deleted:True},...), await db.commit(), info log a ok.

**Vedlejší účinky:** Tombstone v ORM, delegovaný auditní flush, commit a info log; neprovádí vlastní fyzické odstranění ani db.refresh.

**Chyby a hranice:** Žádný vlastní catch/rollback/lock. Opakovaná sekvenční větev uz_smazano nepřidává audit ani vlastní commit; to není důkaz obecné souběžné idempotence. Log může selhat po commitu.

**Návaznosti:** delete_manual_reading, repository lookup a AuditService.log.

**Čas a životní cyklus:** Nalezení -> zdroj -> již smazáno -> mutace -> audit -> commit -> log.

**Příklad / kontrola — NOT_EXECUTED:** nalezený ruční řádek s is_deleted=True. Očekávání podle zdroje: Vrátí uz_smazano před audit.log a commit.

<a id="symbol-60a5465391f6c6ac"></a>

## `ManualGlucoseUpdate`

Omezí editaci na hodnotu a čas, aniž vytváří nový záznam nebo mění jeho identitu.

Zdroj `backend/schemas/glucose.py:92–115`. Druh: `class`.

```python
class ManualGlucoseUpdate(FiniteFloatModel):
    value: Optional[float] = Field(None, ge=0.5, le=40.0, description="mmol/L")
    timestamp: Optional[AwareDatetime] = None

    _timestamp_not_in_future = field_validator("timestamp")(validate_glucose_timestamp)
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `value` | `Optional[float]`; výchozí `None`; Field ge=0.5, le=40.0, description mmol/L; explicitní None odmítá vlastní before validator |
| `timestamp` | `Optional[AwareDatetime]`; výchozí `None`; existující validate_glucose_timestamp; čas s pásmem, nejvýše 15 minut v budoucnosti; None se dále řídí kontrolou přítomnosti |

**Výstup:** Validovaná instance ManualGlucoseUpdate při úspěšné konstrukci.

**Průběh a větve:** Dědí FiniteFloatModel s allow_inf_nan=False. Registruje _timestamp_not_in_future na existující časový validátor. Before validator odmítá explicitní value=None; after validator požaduje alespoň jedno pole odlišné od None. Lokální model_config neexistuje. Dvě pole a registrace patří ke třídě, nejsou tři nové funkce.

**Vedlejší účinky:** Modelová validace a případná konverze vstupu bez DB, auditu nebo volání sítě. Při časové validaci se přebírá existující serverová časová hranice; nebyla znovu vykonána.

**Chyby a hranice:** ValueError vlastních validátorů, chyby typů/rozmezí či časové zóny mohou být frameworkem převedeny na validační odpověď. Číselná mez je softwarová vstupní smlouva, nikoli doporučený léčebný cíl.

**Návaznosti:** Request body update_manual_reading; FiniteFloatModel a validate_glucose_timestamp jsou převzaté přesné kontexty.

**Čas a životní cyklus:** Validace před handlerem; nevytváří samostatný trvalý stav ani vlastní retry.

**Příklad / kontrola — NOT_EXECUTED:** požadavek bez obou měněných polí. Očekávání podle zdroje: After model validator explicitně odmítá dvojici None.

<a id="symbol-cef51ed02012346f"></a>

## `ManualGlucoseUpdate._value_neni_null`

Rozliší neposlané volitelné pole od explicitní hodnoty null, když Pydantic vyvolá tento before validator.

Zdroj `backend/schemas/glucose.py:106–109`. Druh: `method`.

```python
    @field_validator("value", mode="before")
    @classmethod
    def _value_neni_null(cls, v):
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `cls` | `bez anotace, classmethod` |
| `v` | `bez anotace, původní vstup před konverzí` |

**Výstup:** Původní v beze změny, nebo vyvolaný ValueError. Návrat nemá zdrojovou anotaci.

**Průběh a větve:** Pouze v is None -> ValueError(value cannot be null); jinak return v. Nulu, false nebo text tento helper sám nepřevádí ani nezamítá. Další typové/číselné podmínky patří modelu.

**Vedlejší účinky:** Žádné I/O ani změna měření; jen validační návrat nebo výjimka.

**Chyby a hranice:** Explicitní None vyvolá ValueError. Není to obecná kontrola všech nedodaných/nesprávně typovaných vstupů.

**Návaznosti:** @field_validator(value,mode=before) a @classmethod v ManualGlucoseUpdate.

**Čas a životní cyklus:** Před konverzí dodaného value; nejedná se o HTTP handler.

**Příklad / kontrola — NOT_EXECUTED:** explicitní value=null. Očekávání podle zdroje: Before validator vyvolá ValueError; value=0 není zaměňováno za None a následné Field ge jej omezuje.

<a id="symbol-91bbd919877ad57d"></a>

## `ManualGlucoseUpdate._aspon_jedno_pole`

Odmítne model, jehož obě upravitelná pole jsou None.

Zdroj `backend/schemas/glucose.py:112–115`. Druh: `method`.

```python
    @model_validator(mode="after")
    def _aspon_jedno_pole(self):
```

| Parametr nebo pole | Typ a smlouva |
|---|---|
| `self` | `bez anotace, instance ManualGlucoseUpdate po validaci polí` |

**Výstup:** Stejná instance self, nebo ValueError; návrat nemá zdrojovou anotaci.

**Průběh a větve:** Jen pokud self.value is None and self.timestamp is None, vyvolá ValueError(nothing to update); jinak vrátí self. Neporovnává se starým DB řádkem.

**Vedlejší účinky:** Žádné I/O ani zápis; neporovnává, zda se dodaná hodnota skutečně liší od uložené.

**Chyby a hranice:** Dvojice None je odmítnuta. Změna na stejnou numerickou hodnotu z tohoto helperu sama nevyplývá jako chyba.

**Návaznosti:** @model_validator(mode=after) v ManualGlucoseUpdate.

**Čas a životní cyklus:** Po validaci polí a před předáním request modelu handleru.

**Příklad / kontrola — NOT_EXECUTED:** self.value=None a self.timestamp je nenulový datetime. Očekávání podle zdroje: Vrátí self; případnou časovou validaci vykonává samostatně registrovaný existující validátor.

## Převzaté závislosti a meze

Repository hledá současně podle účtu a klíče a nefiltruje tombstone. Jeho [přijatá smlouva](glucose-ingest.md#symbol-bec4bbc614845450) zůstává samostatná. [AuditService.log](export-audit-kontrakty.md#SYMBOL-6b5e2d6220c9c097) deleguje vytvoření a flush bez vlastního commitu; tento výklad neprokazuje skutečné uložení auditu ani integrační atomický průchod.

`FiniteFloatModel` zakazuje nekonečna a NaN; neznamená obecný striktní režim. Existující `validate_glucose_timestamp` připouští čas nejvýše 15 minut v budoucnosti vůči serverovým hodinám. `_aware` zachovává aware datetime a naive datetime opatří UTC, nepřevádí každý aware čas do UTC. Zde slouží k textu v auditní mapě. Jde o převzaté přesně připnuté smlouvy, nikoli o nové vykonání starších kontrol.

Autentizaci a životní cyklus DB závislostí tato kapitola znovu neposuzuje. Přítomnost `Depends(get_current_user)` se nevykládá jako nová bezpečnostní aprobace. Rovněž nezaručuje doručení změny do telefonu, historii změn, přepočet dřívějších návrhů nebo chování souběžných požadavků.
