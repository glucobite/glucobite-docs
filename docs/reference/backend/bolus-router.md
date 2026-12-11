# HTTP kalkulačky: router, schémata a validátory — reference

[Reference](../README.md) · [Rozhraní kalkulačky](../../technika/bolus-router.md)

Úplných 18 symbolů routeru: čtyři schémata, dva validátory, sedm operací a pět pomocníků/závislostí. Původní těla byla vykonána ve 107 kontrolách s reálnými FastAPI/Pydantic a transportem ASGI v paměti; služby, identita a databázové odpovědi mají výslovné nosiče.


**Platnost bolusového modulu:** celý příslušný zdroj znovu porovnán 23. října 2026. Původní algoritmické doklady jsou zachované; nový přezkum pokrývá výběr vysvětlení chybějících sacharidů a vykání validačních hlášek. Nemění meze ani vstupy výpočtu. [Přesný rozsah 50 nových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023). Ostatní moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `backend/routers/bolus_calculator.py`

<a id="symbol-7ab3f1e60f2effeb"></a>
### `_iob_parametry_uzivatele`

**ID:** `SYMBOL-7ab3f1e60f2effeb` · **Umístění:** `backend/routers/bolus_calculator.py:31`

```python
_iob_parametry_uzivatele(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> EfektivniIobParametry
```

Načte efektivní nastavení IOB pro aktuálně přihlášený účet jako závislost požadavku.

**Vstupy, výsledek, účinky a meze:** Asynchronně dostává DB a current_user z FastAPI, předá user.id službě efektivni_iob_parametry. Úspěch vrací jako EfektivniIobParametry. Jakoukoli běžnou Exception zaloguje s ID účtu a typem chyby a převede na HTTP 503 s detail.kod=iob_parametry_nedostupne a českou zprávou. Nevrací staré implicitní parametry jako tichý fallback. Používají suggest, korekce i confirm, tedy i opakované potvrzení závisí na úspěchu této brány. Načítání skutečných parametrů má samostatnou službu; ASGI test zde dosazuje explicitní výsledek/chybu.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-83be5f1ca5d34859"></a>
### `_jen_parametry`

**ID:** `SYMBOL-83be5f1ca5d34859` · **Umístění:** `backend/routers/bolus_calculator.py:54`

```python
_jen_parametry(hodnota) -> Optional[EfektivniIobParametry]
```

Oddělí skutečně dodaný objekt parametrů IOB od značky Depends při přímém volání handleru.

**Vstupy, výsledek, účinky a meze:** Synchronní typový adaptér: vrací hodnotu jen při isinstance(EfektivniIobParametry), jinak None. Nemění parametry a nic nenačítá. V síťovém průchodu očekává výsledek předchozí dependency; při přímém testu může obdržet výchozí značku Depends. Není důkazem, že síťový požadavek při chybě načtení smí použít fallback — dependency vrací 503. Typová identita byla testována s výslovným nosičem třídy, nikoli novým provedením IOB výpočtu.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-43f3793e3ba3daab"></a>
### `_portions_hint`

**ID:** `SYMBOL-43f3793e3ba3daab` · **Umístění:** `backend/routers/bolus_calculator.py:128`

```python
_portions_hint(portions: float) -> str
```

Sestaví české vysvětlení množství nad absolutním limitem porce.

**Vstupy, výsledek, účinky a meze:** Vstup je množství jako číslo, formát :g; text zahrne PORTIONS_ABSOLUTE_MAX=2000 a rozlišení absolutních g/ml od kusů/porcí. Vrací string, neprovádí přepočet ani validaci. Volá portions validátor při překročení. Text není lokalizován přes profil nebo Accept-Language a označení stropu v chybové zprávě samo neprokazuje klinicky validovaný limit.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-73afab7a0b9465f2"></a>
### `_carbs_hint`

**ID:** `SYMBOL-73afab7a0b9465f2` · **Umístění:** `backend/routers/bolus_calculator.py:142`

```python
_carbs_hint(carbs_grams: float, limit: float) -> str
```

Sestaví české vysvětlení překročení zvoleného limitu sacharidů.

**Vstupy, výsledek, účinky a meze:** Přijímá sacharidy a konkrétní limit v g, oba formátuje :g. Vrací text o porci/jednotce, ICR a nastavení profilu. Používá jej tvrdý schématový limit 2000 g i nižší osobní limit, nejde tedy o jeden vždy stejný strop. Bez DB, bez změny čísel, bez lokalizačního výběru. Hodnotu limitu určí volající.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-0faf8fe57cc67087"></a>
### `_enforce_carbs_limit`

**ID:** `SYMBOL-0faf8fe57cc67087` · **Umístění:** `backend/routers/bolus_calculator.py:155`

```python
_enforce_carbs_limit(carbs_grams: Optional[float], profile: Optional[UserProfile]) -> None
```

Uplatní osobní limit sacharidů po základní validaci těla.

**Vstupy, výsledek, účinky a meze:** Přijímá carbs_grams a načtený profil. Null se přeskočí. Limit je float(profile.carbs_max_g), pokud existuje, jinak 500 g. Při sacharidy>limit vyhodí HTTP 422 se slovníkem error=carbs_over_user_limit, message, carbs_grams, limit_g a field=carbs_grams. Rovnost prochází. Funkce sama neověřuje kladnost/konečnost ani kvalitu limitu, spoléhá na schéma a profil. Nezapisuje. Volá suggest před čtením katalogu a dávkovací službou; samostatná korekce sacharidy nemá.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-ffabf1dc182090cb"></a>
### `SuggestRequest`

**ID:** `SYMBOL-ffabf1dc182090cb` · **Umístění:** `backend/routers/bolus_calculator.py:188`

```python
SuggestRequest(BaseModel)
```

Definuje validované JSON vstupy jídelního návrhu před jeho serverovým výpočtem.

**Vstupy, výsledek, účinky a meze:** Původní Pydantic model obsahuje 15 polí; úplný význam a jednotky jsou ve schématové stránce. Povinné meal_id≥0 a current_cgm1–30 mmol/l, portions default 1 s vlastním validátorem 0,01–2000. IOB0–50 U, konečná rychlost, optional sacharidy, aware časy a diagnostika klienta, lokální UUID a krok pera. Current_trend je volný text bez délkového maxima; není stejný kontrakt jako KorekceRequest. Vlastní dva validátory jsou samostatné karty. Výchozí Pydantic chování ignoruje neznámá pole; model je nenaplňuje jako medicínské podklady. Neprovádí výběr účtu/historie, čerstvost ani profilový limit.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-6e61a1222bc66706"></a>
### `SuggestRequest.validate_portions`

**ID:** `SYMBOL-6e61a1222bc66706` · **Umístění:** `backend/routers/bolus_calculator.py:250`

```python
validate_portions(cls, v: float) -> float
```

Odmítne nekonečné, příliš malé či příliš velké skutečné množství porce.

**Vstupy, výsledek, účinky a meze:** Pydantic field validator dostává již převedený float. Pořadí: NaN/±inf → PydanticCustomError portions_not_finite; méně než 0,01 → portions_not_positive; více než 2000 → portions_over_absolute_limit s vysvětlením. Meze 0,01 a2000 včetně procházejí. Vrací číselnou hodnotu beze škálování, neupravuje jednotku ani katalog. Chybové kontexty obsahují field a podle větve limit/value. Výsledek se při HTTP promítne do 422; neplatný typ může odmítnout Pydantic dříve.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-214f66a215881d9a"></a>
### `SuggestRequest.validate_carbs`

**ID:** `SYMBOL-214f66a215881d9a` · **Umístění:** `backend/routers/bolus_calculator.py:287`

```python
validate_carbs(cls, v: Optional[float]) -> Optional[float]
```

Ověří zadané gramy sacharidů před uplatněním osobního limitu.

**Vstupy, výsledek, účinky a meze:** Null ponechá. NaN/±inf, nekladné číslo nebo hodnota>2000 g vyvolají ValueError s českým textem. Kladné číslo až 2000 včetně vrací bez změny. Nenásobí portions a neopravuje katalog. Nižší profilový limit uplatní handler samostatně; validátor tedy sám neznamená povolení 2000 g pro každý účet. V síťové odpovědi jde o schématovou 422, odlišnou od strukturovaného detail slovníku osobního nadlimitu.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-43ad5409bb1c2806"></a>
### `ConfirmRequest`

**ID:** `SYMBOL-43ad5409bb1c2806` · **Umístění:** `backend/routers/bolus_calculator.py:311`

```python
ConfirmRequest(BaseModel)
```

Nese přijetí plánu nebo dodatečné pozorování dávky k existujícímu návrhu.

**Vstupy, výsledek, účinky a meze:** Povinné kladné suggestion_id a konečné actual_dose0–100 U; volitelné meal_event_id nemá v tomto modelu kladnou mez. Volitelné current_cgm1–30, aware timestamp a current_iob0–50 dovolují druhý režim observed_dose. První přijetí potřebnost všech tří polí kontroluje až služba, schéma je samo nevyžaduje. Nula je platná hodnota, null actual_dose není. Neověřuje vlastnictví ID, TTL ani hodnotu doporučení; význam obou režimů je v kapitole potvrzení.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-01d58fd0d24d7ca3"></a>
### `suggest`

**ID:** `SYMBOL-01d58fd0d24d7ca3` · **Umístění:** `backend/routers/bolus_calculator.py:332`

```python
suggest(body: SuggestRequest, request: Request, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user), iob_parametry=Depends(_iob_parametry_uzivatele)) -> dict
```

Propojí HTTP požadavek k jídlu s profilem, katalogem, hlavní službou a doplňky odpovědi.

**Vstupy, výsledek, účinky a meze:** Asynchronní handler POST/suggest. Načte vlastní profil, osobní sacharidový limit a jazyk; kladné meal_id dotazuje s user_id pro porci/sacharidy. Nedostupné jídlo normalizuje na 0 pro suggest_dose i historie_nabidka; nenalezení samo nevrací 404. Při úspěšném návratu vždy přidá bool meal_not_found; u nenalezení připojí na konec warnings lokalizovaný text. Není-li warnings seznam, nahradí je prázdným seznamem před přidáním. Vlastní jídlo a vstupní 0 mají false. Zachytí UTCgenerated_at před výpočtem, předá všechny validované vstupy a typově ověřené IOB parametry službě suggest_dose. Přidá generated_at/expires_at=+5min. Chyby doplňkových upozornění, Na pero a historie_nabidka zachytí do[]/None; klíčová služba se takto neobaluje. Pen_dose_u_k_ulozeni je mimo ochranný try, jeho případná chyba se šíří. Je-li číselná Na pero a ID, provede vlastní UPDATE s filtrem účtu a commit, chybu zachytí s rollbackem. Historie nabídky je poslední čtecí doplněk s min_podani3. Žádný celkový idempotentní klíč či atomická transakce přes hlavní návrh a všechny doplňky. API kapitola obsahuje úplný kontrakt a scénáře.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-2919458a1ec9588d"></a>
### `meal_history`

**ID:** `SYMBOL-2919458a1ec9588d` · **Umístění:** `backend/routers/bolus_calculator.py:520`

```python
meal_history(meal_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Předá přehled protokolů jídla pro UI kartě službě aktuálního účtu.

**Vstupy, výsledek, účinky a meze:** GET/meal-history/{meal_id}, integer v cestě bez další kladné meze. Předává db, current_user.id a meal_id do get_meal_history a vrací slovník. Žádná další validace existence jídla, cache, stránkování ani zápis. Chyby služby se šíří. Výběr posledních 20 protokolů a jmenovatele procent jsou odpovědností služby, handler je nepřepočítává.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-8c8b8259db44172b"></a>
### `confirm`

**ID:** `SYMBOL-8c8b8259db44172b` · **Umístění:** `backend/routers/bolus_calculator.py:532`

```python
confirm(body: ConfirmRequest, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user), iob_parametry=Depends(_iob_parametry_uzivatele)) -> dict
```

Předá přijetí návrhu s preferencí CGM a převede tři validační stavy na konflikt 409.

**Vstupy, výsledek, účinky a meze:** POST/confirm s ConfirmRequest a IOB dependency. Z vlastního profilu vybere data_source_preferences, převede parse_preference a předá do confirm_suggestion spolu s ID, actual_dose, událostí a revalidačními údaji. Expired, inputs_changed a revalidation_required převádí na HTTP 409, detail je přesný stavový string. Ostatní stavy včetně not_found vrátí beze změny s 200. Sám necommitne ani nezapisuje injekci. Zdroj preference a IOB dependency mohou selhat před službou; idempotentní/replay chování je uvnitř služby.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-277280973d241c51"></a>
### `KorekceRequest`

**ID:** `SYMBOL-277280973d241c51` · **Umístění:** `backend/routers/bolus_calculator.py:567`

```python
KorekceRequest(BaseModel)
```

Vymezuje vstupy samostatného korekčního návrhu bez jídla a sacharidů.

**Vstupy, výsledek, účinky a meze:** Povinná konečná CGM1–30 mmol/l, default IOB0 v rozsahu 0–50 U, current_trend stable maximálně 20 znaků, konečná rychlost default 0. Volitelné aware CGM/dávkové časy, cgm_fresh, nesynchronizované IOB0–50, počet 0–1000 a kladný pen_step_u≤5. Není tu meal_id, portions ani sacharidy/ICR. Čerstvost a autoritu posuzuje služba; platný typ timestampu sám nedokládá aktuální měření. Pydantic neznámá pole standardně ignoruje.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-5fd175886c324df7"></a>
### `korekce`

**ID:** `SYMBOL-5fd175886c324df7` · **Umístění:** `backend/routers/bolus_calculator.py:599`

```python
korekce(body: KorekceRequest, request: Request, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user), iob_parametry=Depends(_iob_parametry_uzivatele)) -> dict
```

Obslouží samostatnou korekci a doplní čas, upozornění a hodnotu Na pero.

**Vstupy, výsledek, účinky a meze:** POST/korekce s aktuálním účtem a parametry IOB. Načte profil/jazyk, UTCčas před výpočtem, zavolá korekce_dose se všemi korekčními vstupy. Přidá generated_at/expires_at, doplňkové upozornění a na_pero se zachycením chyb do[]/None. Není tu katalog ani historie_nabidka. Případnou číselnou hodnotu pera uloží pomocí vlastního účtem omezeného UPDATE/commitu; chybu i případnou chybu rollbacku zachytí. Hlavní chyba služby se šíří. Návrh bez čísla zůstává HTTP 200 s popsaným stavem, nejde o injekci ani potvrzení.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-9bec32810ea21bc0"></a>
### `StropOdkrytRequest`

**ID:** `SYMBOL-9bec32810ea21bc0` · **Umístění:** `backend/routers/bolus_calculator.py:681`

```python
StropOdkrytRequest(BaseModel)
```

Omezí záznam odkrytí na kladné ID návrhu.

**Vstupy, výsledek, účinky a meze:** Jedno povinné pole suggestion_id, integer>0. Model sám nekontroluje vlastníka, přítomnost G2, expiraci či možnost zobrazit hodnotu. Tyto vlastnosti nelze dovozovat z validního těla. Neznámá pole jsou podle výchozího Pydantic nastavení ignorována; zápis dělá navazující služba.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-5810e288fd272f64"></a>
### `strop_odkryt`

**ID:** `SYMBOL-5810e288fd272f64` · **Umístění:** `backend/routers/bolus_calculator.py:695`

```python
strop_odkryt(body: StropOdkrytRequest, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Zaznamená uživatelské odkrytí a převede nenalezený návrh na 404.

**Vstupy, výsledek, účinky a meze:** POST/strop-odkryt s validovaným kladným ID a přihlášeným účtem. Deleguje na zaznamenat_odkryti_stropu(db,user.id,id). Statusnot_found mapuje na HTTP 404/detailnot_found; ostatní slovník vrací. Na rozdíl od confirm nepoužívá IOB dependency a nenalezení není 200. První timestamp, sekvenční opakování a souběh jsou vlastnosti služby, nikoli nová transakce handleru.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-bce58648aae35a4a"></a>
### `backfill`

**ID:** `SYMBOL-bce58648aae35a4a` · **Umístění:** `backend/routers/bolus_calculator.py:717`

```python
backfill(days: int=Query(default=90, ge=1, le=365), db: AsyncSession=Depends(get_db), current_user=Depends(require_admin)) -> dict
```

Spustí přestavbu historických protokolů v omezeném okně pro přihlášeného správce.

**Vstupy, výsledek, účinky a meze:** POST/backfill vyžaduje require_admin; není zde vstup jiného user_id. Querydays default 90, rozsah 1–365 včetně. Zavolá prestav_okno(db,current_user.id,UTCnow−days,None). Vrací status=completed, protocols_created=v.prestaveno, outcomes_evaluated=v.vyhodnoceno a errors=v.chyb. Completed může současně obsahovat nenulové errors; neznamená rollback dílčích chyb. Bez těla, background job ID, stránkování či vlastní cache. Hranice commitů a opakované přestavby jsou ve službě; chyba volání mimo její ochrany se šíří. ASGI test ověřil původní require_admin na syntetické roli a hranice query, nepřestavoval skutečnou historii.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).

<a id="symbol-c73a390412e59f48"></a>
### `reevaluate_protocols`

**ID:** `SYMBOL-c73a390412e59f48` · **Umístění:** `backend/routers/bolus_calculator.py:754`

```python
reevaluate_protocols(reset_null: bool=Query(default=True, description='Znovu posoudit „nelze posoudit“ (success NULL, evaluated=true) — přímo, bez vrácení do fronty'), reset_all: bool=Query(default=False, description='Znovu vyhodnotit VŠECHNY protokoly podle pravidel C03'), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Znovu vyhodnotí vybranou dřívější historii a poté čekající protokoly vlastního účtu.

**Vstupy, výsledek, účinky a meze:** POST/reevaluate-protocols je dostupný přihlášenému účtu, nevyžaduje admin. Query reset_null defaulttrue, reset_all defaultfalse. Je-li kterýkoli true, zavolá prehodnot_protokoly s vse=reset_all; pak vždy evaluate_pending_outcomes. Mode má přednost smart_all, jinak null_only, jinak pending_only. Reset a recalculated přebírá z výsledku, reevaluated=count čekajících + počty USPECH/NEUSPECH dřívějšího přehodnocení; nelze_posoudit přebírá pouze z druhé části. Nelze proto všechny čítače sčítat jako jeden úplný počet nových vyhodnocení. Null-only nevrací neurčité výsledky do fronty, přehodnocuje přímo. Neexistuje idempotentní klíč/whole-request rollback; jednotlivé účinky dělají služby. Detailní výběr a hranice jejich transakcí jsou v API přestavby.

**Souvislosti:** [HTTP průchod](../../technika/bolus-router.md), [kontrakty všech 7 operací](../../api/operace/bolus_calculator.md), [přestavba](../../api/prestavba-jidel.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).
