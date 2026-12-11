# Serverové párování Garminu — reference 37 definic

[Reference](../README.md) · [Výklad protokolu](../../technika/garmin-parovani-server.md)

Celá služba párování (19 definic) a 18 vybraných schémat/handlerů routeru. Zbývající router tím není převzat. 114 kontrol původních definic v paměti; autentizace, podpis a persistence device tokenů mají výslovné nosiče.

## Modul `backend/services/garmin_pair_service.py`

<a id="symbol-529ab6b5a3fabd35"></a>
### `_as_utc`

**ID:** `SYMBOL-529ab6b5a3fabd35` · **Umístění:** `backend/services/garmin_pair_service.py:170`

```python
_as_utc(value: Optional[datetime]) -> Optional[datetime]
```

Připraví čas z databáze pro porovnání s UTC.

**Vstupy, výsledek, účinky a meze:** None ponechá, naivní datetime označí jako UTC bez posunu hodin; již aware hodnotu vrátí beze změny, i když má jiné pásmo. Neprovádí korekci skutečně místně uloženého naivního času. Používá se kvůli rozdílu typů PostgreSQL a SQLite.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-74b3f88f24fd51a3"></a>
### `ClaimOutcome`

**ID:** `SYMBOL-74b3f88f24fd51a3` · **Umístění:** `backend/services/garmin_pair_service.py:185`

```python
ClaimOutcome()
```

Odliší úspěšné potvrzení od nepřítomného názvu modelu.

**Vstupy, výsledek, účinky a meze:** Neměnný dataclass s povinným ok a device_model default None. Úspěch může legitimně mít model None; proto se rozhoduje podle ok, nikoli pravdivosti modelu. CLAIM_FAILED je sdílený neúspěšný výsledek. Dataclass sám runtime nevaliduje anotované typy.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-259e94c7aef8ac5a"></a>
### `LookupOutcome`

**ID:** `SYMBOL-259e94c7aef8ac5a` · **Umístění:** `backend/services/garmin_pair_service.py:204`

```python
LookupOutcome()
```

Nese omezený výsledek náhledu před potvrzením.

**Vstupy, výsledek, účinky a meze:** Neměnný dataclass: ok, volitelný device_model, expires_in_seconds default 0 a volitelný pairing_id. Neobsahuje vlastníka, device_id ani interní ID řádku. LOOKUP_FAILED odlišuje neúspěch od úspěchu s neznámým modelem.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-f67ebfe712852fbc"></a>
### `pairing_id_for`

**ID:** `SYMBOL-f67ebfe712852fbc` · **Umístění:** `backend/services/garmin_pair_service.py:238`

```python
pairing_id_for(code: str) -> str
```

Odvodí neprůhlednou spojku mezi zobrazeným kódem a jeho potvrzením.

**Vstupy, výsledek, účinky a meze:** HMAC-SHA256 nad prefixem glucobite:garmin-pair-lookup:v1: a ASCII hex SHA256 normalizovaného kódu, klíč settings.jwt_secret_key v UTF-8. Vrací prvních 32 hex znaků, bez DB zápisu. Stejný kód/klíč dává stejné ID; neváže účet, konkrétní relaci ani čas. Samotný helper při None/prázdném secret použije prázdný klíč; vhodnost konfigurace musí zajistit vyšší vrstva.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-f185ca7db881584b"></a>
### `verify_pairing_id`

**ID:** `SYMBOL-f185ca7db881584b` · **Umístění:** `backend/services/garmin_pair_service.py:268`

```python
verify_pairing_id(code: str, pairing_id: Optional[str]) -> bool
```

Porovná předanou spojku s odvozením pro stejný kód.

**Vstupy, výsledek, účinky a meze:** Spočte očekávaný HMAC a compare_digest porovná se strip(pairing_id or prázdný text). Nesprávný ASCII řetězec vrátí False; ne-ASCII řetězec může vyvolat TypeError. Schéma potvrzení takový text neodmítá a handler tuto výjimku nechytá; doloženo původní definicí i handlerem v nosiči.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-293320fb014fbfdb"></a>
### `PollOutcome`

**ID:** `SYMBOL-293320fb014fbfdb` · **Umístění:** `backend/services/garmin_pair_service.py:275`

```python
PollOutcome()
```

Odliší čekání, připravené párování a neplatný požadavek hodinek.

**Vstupy, výsledek, účinky a meze:** Neměnný dataclass se status a volitelnými user_id/device_model. Pracovní významy jsou ready, pending a invalid; nejde o typově vynucený enum. Router vydává token jen pro ready s neprázdným user_id; jinak čekání 202 nebo invalid_code400.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-98a15fbb12bad085"></a>
### `format_code`

**ID:** `SYMBOL-98a15fbb12bad085` · **Umístění:** `backend/services/garmin_pair_service.py:295`

```python
format_code(raw: str) -> str
```

Rozdělí zobrazený kód po čtvrtém znaku.

**Vstupy, výsledek, účinky a meze:** Délku <=4 ponechá; delší vloží pomlčku mezi prvníčtyři a zbytek. Neověřuje délku 8, abecedu ani velikost písmen. Výstup je kosmetický formát, ne validátor.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-6e52ad3f2e5454d2"></a>
### `normalize_code`

**ID:** `SYMBOL-6e52ad3f2e5454d2` · **Umístění:** `backend/services/garmin_pair_service.py:302`

```python
normalize_code(code: str) -> str
```

Sjednotí přepis kódu před hashováním.

**Vstupy, výsledek, účinky a meze:** Vezme code nebo prázdný text, strip, upper a odstraní znaky pomlčka, mezera, podtržítko a tab. Vnitřní newline a jiné znaky zůstávají; Unicode upper může změnit tvar. Nepřevádí zakázané podobné znaky na jiné. Běžné databázové kódy vznikají z pevné abecedy.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-c4338c3246a5bf03"></a>
### `hash_code`

**ID:** `SYMBOL-c4338c3246a5bf03` · **Umístění:** `backend/services/garmin_pair_service.py:315`

```python
hash_code(code: str) -> str
```

Spočte indexovatelný otisk normalizovaného kódu.

**Vstupy, výsledek, účinky a meze:** SHA-256 UTF-8 normalizovaného textu vrací 64 hex znaků. Není solený ani pepperovaný. Determinismus umožňuje lookup; samotný hash není úplným důkazem ochrany proti offline hádání. Kód je krátkodobý a endpointy doplňují limity pokusů.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-fbae799d141cbae6"></a>
### `generate_code`

**ID:** `SYMBOL-fbae799d141cbae6` · **Umístění:** `backend/services/garmin_pair_service.py:327`

```python
generate_code() -> str
```

Vygeneruje osm znaků pro nové párování.

**Vstupy, výsledek, účinky a meze:** Osm nezávislých secrets.choice z31znakové abecedy bez 0/O/1/I/L. Vrací text bez pomlčky a sám nekontroluje DB jedinečnost; kolizi řeší zapisující větev. Prostor je 31^8=852891037441 kombinací.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-32d454e92bea25c2"></a>
### `create_code`

**ID:** `SYMBOL-32d454e92bea25c2` · **Umístění:** `backend/services/garmin_pair_service.py:332`

```python
create_code(db: AsyncSession, user_id: int, *, ttl: timedelta=DEFAULT_TTL) -> tuple[str, int]
```

Vydá desetiminutový kód staršího směru mobil → hodinky.

**Vstupy, výsledek, účinky a meze:** Smaže všechny řádky expires_at<now a dosavadní nepotvrzené kódy daného user_id, vytvoří hash s device_id legacy-app, vlastníkem a now+ttl, commitne a vrátí formátovaný kód/int sekund. Přímý ttl argument se nevaliduje. Potvrzený nový řádek stejného účtu zůstane. Stará větev nemá opakování IntegrityError jako nová; případná chyba commitu propaguje.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-4513c1c8820eed9a"></a>
### `create_init_code`

**ID:** `SYMBOL-4513c1c8820eed9a` · **Umístění:** `backend/services/garmin_pair_service.py:387`

```python
create_init_code(db: AsyncSession, *, device_id: str, device_model: Optional[str]=None, ttl: timedelta=INIT_TTL) -> tuple[str, int]
```

Vydá kód pro zařízení, které zatím není spojené s účtem.

**Vstupy, výsledek, účinky a meze:** Trimuje device_id, ořízne na 64 znaků a odmítne prázdný nebo legacy-app. Přes _insert_init_code provede nejvýše dva pokusy. Každý IntegrityError vyvolá rollback a varování, druhý se propustí; nejde jen o přesně rozpoznaný unikátní konflikt. Router delší ID naopak odmítne validací. Default ttl pět minut; jiné přímé ttl helper neomezuje.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-87996b93ad6ad718"></a>
### `_insert_init_code`

**ID:** `SYMBOL-87996b93ad6ad718` · **Umístění:** `backend/services/garmin_pair_service.py:469`

```python
_insert_init_code(db: AsyncSession, *, device_id: str, device_model: Optional[str], ttl: timedelta) -> tuple[str, int]
```

V jedné transakci uklidí staré řádky a založí nový kód hodinek.

**Vstupy, výsledek, účinky a meze:** Smaže expired<now napříč směry a všechny nepotvrzené řádky stejného nelegacy device_id; synchronize_session=False. Potvrzené nevyzvednuté řádky zachová. Nový řádek má user_id/claimed_at None, model prázdný→None, hash a expiry. Commit je součástí helperu. Jeden nový nepotvrzený kód tedy neznamená nejvýše jeden celkový živý řádek zařízení.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-aef76f5f0dc191d7"></a>
### `lookup_code`

**ID:** `SYMBOL-aef76f5f0dc191d7` · **Umístění:** `backend/services/garmin_pair_service.py:524`

```python
lookup_code(db: AsyncSession, code: str) -> LookupOutcome
```

Přečte model a zbývající čas nepotvrzeného kódu hodinek.

**Vstupy, výsledek, účinky a meze:** Po normalizaci vyžaduje délku 8, SELECT podle hash, claimed_at IS NULL a device_id!=legacy-app. Bez řádku/expiry nebo při int(zbývající sekundy)<=0 vrátí LOOKUP_FAILED; poslední necelá sekunda je už odmítnuta. Úspěch vrátí model, celé zbývající sekundy a HMAC spojku. Nemá vlastní DELETE/UPDATE/commit, ani neuklízí prošlý řádek; předpokládá čistou session bez čekajícího autoflush.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-2b8b7672e6fd1fa4"></a>
### `confirm_code`

**ID:** `SYMBOL-2b8b7672e6fd1fa4` · **Umístění:** `backend/services/garmin_pair_service.py:592`

```python
confirm_code(db: AsyncSession, *, code: str, pairing_id: Optional[str], user_id: int) -> ClaimOutcome
```

Vyžádá správnou spojku z náhledu a předá zápis potvrzení.

**Vstupy, výsledek, účinky a meze:** Nesedící pairing_id vrací CLAIM_FAILED a informační log bez samotného kódu. Při shodě volá claim_code s přihlášeným user_id. HMAC dokládá znalost spojky ke stejnému kódu, ne fyzické zobrazení dialogu či identitu hodinek. Neočekávanou výjimku compare_digest zde nechytá.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-ded1a2f1d0705187"></a>
### `claim_code`

**ID:** `SYMBOL-ded1a2f1d0705187` · **Umístění:** `backend/services/garmin_pair_service.py:615`

```python
claim_code(db: AsyncSession, code: str, user_id: int) -> ClaimOutcome
```

Jednorázově přiřadí nepotvrzený nový kód účtu.

**Vstupy, výsledek, účinky a meze:** Po délce 8 provede UPDATE podle hash, claimed_at NULL a nelegacy, nastaví user_id/claimed_at a vrátí id/expiry/model. Commitne i při nenalezení. Až po commitu posoudí expiry<=nové now; prošlý nalezený řádek smaže druhým commitem a vrátí neúspěch. Úspěch bez modelu je platný. Přímé volání nevyžaduje pairing_id; endpoint musí používat confirm_code.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-bb1545689b5ce86a"></a>
### `consume_claimed_code`

**ID:** `SYMBOL-bb1545689b5ce86a` · **Umístění:** `backend/services/garmin_pair_service.py:686`

```python
consume_claimed_code(db: AsyncSession, *, code: str, device_id: str) -> PollOutcome
```

Jednorázově převezme potvrzené párování pro správné zařízení.

**Vstupy, výsledek, účinky a meze:** Normalizuje kód a trim/ořez device_id; odmítne délku!=8, prázdné a legacy ID. DELETE RETURNING pro hash+device+claimed_at NOT NULL commitne před kontrolou expiry a vlastníka. Platný vrací ready, prošlý nebo bez vlastníka invalid s již smazaným řádkem. Bez nálezu SELECTuje nepotvrzený nelegacy řádek stejného zařízení a při expiry>now vrací pending. Prošlý nepotvrzený řádek v této větvi nemaže. Jiná zařízení nepoznají ani pending.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-3b742a38569bf592"></a>
### `consume_code`

**ID:** `SYMBOL-3b742a38569bf592` · **Umístění:** `backend/services/garmin_pair_service.py:785`

```python
consume_code(db: AsyncSession, code: str) -> Optional[int]
```

Spotřebuje pouze kód staršího směru a vrátí vlastníka.

**Vstupy, výsledek, účinky a meze:** Délka normalizovaného kódu musí být 8. DELETE RETURNING vyžaduje hash, device_id legacy-app a user_id NOT NULL, potom commit. Chybějící/vyčerpaný/prošlý kód vrací None; expiry se kontroluje až po smazání, rovnost now je neplatná. Naivní expiry se interpretuje UTC. Nových řádků hodinek se tato cesta nedotkne.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-9b0fc9e0f51d02fd"></a>
### `mask_email`

**ID:** `SYMBOL-9b0fc9e0f51d02fd` · **Umístění:** `backend/services/garmin_pair_service.py:847`

```python
mask_email(email: Optional[str]) -> str
```

Zobrazí omezenou nápovědu účtu pro kontrolu na hodinkách.

**Vstupy, výsledek, účinky a meze:** Trimuje text a při nepřítomnosti @, prázdné lokální části nebo domény vrátí***. Jinak první znak lokální části +***@+celá doména. Není obecný validátor emailu ani anonymizace domény; používá první rozdělení na@. Nápověda není přístupový token.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

## Modul `backend/routers/garmin_ciq.py`

<a id="symbol-603c798d350e775c"></a>
### `PairCodeResponse`

**ID:** `SYMBOL-603c798d350e775c` · **Umístění:** `backend/routers/garmin_ciq.py:528`

```python
PairCodeResponse(BaseModel)
```

Kód starší cesty a jeho platnost.

**Vstupy, výsledek, účinky a meze:** Povinné code:string a expires_in_seconds:int, služba standardně 600s. Schéma samo nekontroluje abecedu, délku nebo kladnost sekund.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-17468afb25e9e70c"></a>
### `create_pair_code`

**ID:** `SYMBOL-17468afb25e9e70c` · **Umístění:** `backend/routers/garmin_ciq.py:551`

```python
create_pair_code(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> PairCodeResponse
```

Zprostředkuje vydání staršího kódu přihlášenému účtu.

**Vstupy, výsledek, účinky a meze:** Uživatelský JWT a per-IP limit jsou dependencies. Předá current_user.id do create_code, zaloguje jen identitu uživatele a vrátí PairCodeResponse. Původní handler nebyl v tomto nosiči samostatně volán; service staré cesty ano.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-1d514ea18a0aa0f9"></a>
### `PairRequest`

**ID:** `SYMBOL-1d514ea18a0aa0f9` · **Umístění:** `backend/routers/garmin_ciq.py:566`

```python
PairRequest(BaseModel)
```

Vstup starší výměny kódu za token.

**Vstupy, výsledek, účinky a meze:** Povinné code a device_id mají 1–64 znaků, device_model je volitelný/null do 64 znaků. Na rozdíl od nového init/poll se globálně netrimují; device_id tvořený mezerou proto typově projde. Vlastníka určí spotřebovaný legacy kód.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-f3efcfa6bf599a0c"></a>
### `PairResponse`

**ID:** `SYMBOL-f3efcfa6bf599a0c` · **Umístění:** `backend/routers/garmin_ciq.py:574`

```python
PairResponse(BaseModel)
```

Přístupový údaj dokončeného párování.

**Vstupy, výsledek, účinky a meze:** Povinné device_token:string, expires_in_days:int a user_hint:string. Token je tajný, hint maskovaný email s celou doménou;365 dní v aktuální tokenové službě není životnost pětiminutového párovacího kódu.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-c1853c49049a0e49"></a>
### `_issue_paired_device_token`

**ID:** `SYMBOL-c1853c49049a0e49` · **Umístění:** `backend/routers/garmin_ciq.py:582`

```python
_issue_paired_device_token(db: AsyncSession, *, user_id: int, device_id: str, device_model: Optional[str]) -> PairResponse
```

Ověří účet a nahradí přístup téže instalace novým tokenem.

**Vstupy, výsledek, účinky a meze:** Načte User, chybějící/neaktivní odmítne 400. Vytvoří jti, nejprve revoke_superseded pro user/device/type s keep_jti, potom JWT se sub,device_type garmin_ciq,device_name nebounknown,device_id,jti a TTL. Zařadí nový token, společně commitne a vrátí tajný token, počet dní a maskovaný email. Párovací kód byl spotřebován v předchozí transakci; chyba podepsání/DB nevrátí kód. Nosič ověřil pořadí, ale podpis a tokenová persistence byly výslovné náhrady.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-b9ae1ae276870619"></a>
### `pair_device`

**ID:** `SYMBOL-b9ae1ae276870619` · **Umístění:** `backend/routers/garmin_ciq.py:683`

```python
pair_device(request: PairRequest, db: AsyncSession=Depends(get_db)) -> PairResponse
```

Vymění jednorázový kód starší cesty za device token.

**Vstupy, výsledek, účinky a meze:** Bez JWT, s přísným per-IP limitem. consume_code získá vlastníka pouzelegacy řádku, None vede 400 invalid_code. Úspěch předá vlastníka a request.device_id/model společnému tokenovému helperu. Starší kód není s konkrétním device_id svázán předem. Handler zde staticky, původní consume a společný helper izolovaně vykonány.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-281dbbb0da3deec2"></a>
### `PairInitRequest`

**ID:** `SYMBOL-281dbbb0da3deec2` · **Umístění:** `backend/routers/garmin_ciq.py:756`

```python
PairInitRequest(BaseModel)
```

Vstup vydání kódu z nepřipojených hodinek.

**Vstupy, výsledek, účinky a meze:** ConfigDict stripuje whitespace ve string polích. Povinné device_id1–64 znaků, volitelný/null device_model do 40 znaků. Validator odmítne legacy-app, prázdný po Trim neprojde. Nepožaduje prefix ciq-, kryptografickou náhodnost nebo důkaz fyzického zařízení.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-4cc47da9ec168cbd"></a>
### `PairInitRequest._refuse_the_reserved_device_id`

**ID:** `SYMBOL-4cc47da9ec168cbd` · **Umístění:** `backend/routers/garmin_ciq.py:774`

```python
_refuse_the_reserved_device_id(cls, value: str) -> str
```

Odmítne vyhrazené označení staršího směru.

**Vstupy, výsledek, účinky a meze:** Po modelovém Trim porovná value.strip s LEGACY_DEVICE_ID; shoda ValueError→Pydantic validační chyba. Jinak vrátí původní modelový text. Další tvary legitimního náhodného ID neověřuje.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-535e9b6872a4c629"></a>
### `PairInitResponse`

**ID:** `SYMBOL-535e9b6872a4c629` · **Umístění:** `backend/routers/garmin_ciq.py:789`

```python
PairInitResponse(BaseModel)
```

Kód zobrazený na hodinkách a celé původní TTL.

**Vstupy, výsledek, účinky a meze:** Povinné code:string, expires_in_seconds:int; aktuální service vrací formát 4-4 a300s. Model nemá další regex nebo kladnou mez sekund.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-de2c9f837e34f330"></a>
### `pair_init`

**ID:** `SYMBOL-de2c9f837e34f330` · **Umístění:** `backend/routers/garmin_ciq.py:818`

```python
pair_init(request: PairInitRequest, db: AsyncSession=Depends(get_db)) -> PairInitResponse
```

Vydá kód pro nepřihlášenou instalaci hodinek.

**Vstupy, výsledek, účinky a meze:** Bez uživatelského JWT, s rate-limit dependency. Předá validované device_id/model do create_init_code, zaloguje model bez kódu a vrátí 200 code/TTL. Při opakování zruší předchozí nepotvrzený kód; není idempotentní.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-8806aff77ac851e0"></a>
### `PairLookupRequest`

**ID:** `SYMBOL-8806aff77ac851e0` · **Umístění:** `backend/routers/garmin_ciq.py:833`

```python
PairLookupRequest(BaseModel)
```

Kód opsaný do přihlášeného telefonu.

**Vstupy, výsledek, účinky a meze:** Povinný string code 1–64 znaků. Samotný model neomezuje abecedu; service normalizuje a vyžaduje délku 8. Neplatný tvar těla je 422, nenalezený normalizovaný kód doménově 400.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-262c33021569b67d"></a>
### `PairLookupResponse`

**ID:** `SYMBOL-262c33021569b67d` · **Umístění:** `backend/routers/garmin_ciq.py:837`

```python
PairLookupResponse(BaseModel)
```

Náhled modelu a spojka pro následné potvrzení.

**Vstupy, výsledek, účinky a meze:** device_model volitelný/null, expires_in_seconds povinné celé zbývající sekundy a pairing_id povinný string. Neobsahuje owner/device_id. Klient spojku předá ke stejnému kódu; neprezentuje ji jako údaj pro uživatele nebo samostatný token.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-3330920373d5e829"></a>
### `pair_lookup`

**ID:** `SYMBOL-3330920373d5e829` · **Umístění:** `backend/routers/garmin_ciq.py:883`

```python
pair_lookup(request: PairLookupRequest, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> PairLookupResponse
```

Vrátí náhled před potvrzením z přihlášené aplikace.

**Vstupy, výsledek, účinky a meze:** Po per-IP dependency zavolá sdílený per-user limiter a lookup_code. Neúspěch 400 invalid_code; úspěch model, zbývající čas a pairing_id. Loguje user_id/model, ne kód. Žádné párování samo nepotvrdí; limit pokusů je přesto stavový a může skončit 429.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-2b4a737107837716"></a>
### `PairConfirmRequest`

**ID:** `SYMBOL-2b4a737107837716` · **Umístění:** `backend/routers/garmin_ciq.py:917`

```python
PairConfirmRequest(BaseModel)
```

Kód a spojka, které uživatel právě schválil.

**Vstupy, výsledek, účinky a meze:** Povinné code 1–64 a pairing_id1–128 znaků. Nepožaduje 32hex znaků nebo ASCII. Chybějící pairing_id neprojde schema validací 422, nesedící platný ASCII řetězec končí 400; ne-ASCII může v service vyvolat neobslouženou TypeError.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-ab1c92a54d76d4c7"></a>
### `PairConfirmResponse`

**ID:** `SYMBOL-ab1c92a54d76d4c7` · **Umístění:** `backend/routers/garmin_ciq.py:924`

```python
PairConfirmResponse(BaseModel)
```

Model zařízení po přiřazení kódu účtu.

**Vstupy, výsledek, účinky a meze:** Jediné pole device_model je volitelné/null. Úspěch 200 s null je legitimní neznámý model, nikoli selhání. Odpověď neobsahuje device token, ten si teprve vyzvednou hodinky.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-5ed6addfc078c14f"></a>
### `pair_confirm`

**ID:** `SYMBOL-5ed6addfc078c14f` · **Umístění:** `backend/routers/garmin_ciq.py:956`

```python
pair_confirm(request: PairConfirmRequest, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> PairConfirmResponse
```

Potvrdí kód pro aktuálně přihlášený účet.

**Vstupy, výsledek, účinky a meze:** Po per-IP a sdíleném per-user limitu předá code,pairing_id,current_user.id do confirm_code. Neúspěch 400 invalid_code, úspěch 200 s modelem. Chybějící povinné pole odmítá schema 422. Ne-ASCII proof výjimku nechytá. Předání záznamu na zařízení ještě neproběhlo.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-c02f71c8debc7f02"></a>
### `PairPollRequest`

**ID:** `SYMBOL-c02f71c8debc7f02` · **Umístění:** `backend/routers/garmin_ciq.py:985`

```python
PairPollRequest(BaseModel)
```

Kód a identita instalace při doptávání hodinek.

**Vstupy, výsledek, účinky a meze:** Oba povinné stringy code/device_id mají 1–64 znaků a procházejí globálním Trim. Rezervované legacy-app tu nemá vlastní schema validator, ale service jej vrátí jako invalid. Sériové číslo není zamýšleným device_id.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

<a id="symbol-f14ccd3b2821019d"></a>
### `pair_poll`

**ID:** `SYMBOL-f14ccd3b2821019d` · **Umístění:** `backend/routers/garmin_ciq.py:1016`

```python
pair_poll(request: PairPollRequest, response: Response, db: AsyncSession=Depends(get_db))
```

Vrátí čekání, odmítnutí nebo nově vydaný device token.

**Vstupy, výsledek, účinky a meze:** Bez JWT, s vlastní per-IP dependency. consume_claimed_code pending mění Response na 202 a vrací status pending; jiný než ready nebo prázdný vlastník 400 invalid_code. Ready volá _issue_paired_device_token a vrací model_dump PairResponse. Párovací řádek byl commitnutým DELETE spotřebován již před vydáním tokenu, takže následná chyba jej neobnoví.

**Souvislosti:** [Stavový průchod a transakce](../../technika/garmin-parovani-server.md), [API](../../api/operace/garmin_ciq.md), [uživatelský postup](../../uzivatel/garmin-parovani.md).

