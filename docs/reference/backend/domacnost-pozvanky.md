<a id="domácnost-a-pozvánky--úplná-reference-30-nových-symbolů"></a>
# Domácnost a pozvánky — reference funkcí

[Ověření e-mailu a úklid vazeb pozvánek](overeni-emailu.md) doplňují registraci domácnosti a životní cyklus použitých kódů.

[Reference](../README.md) · [Technický průchod](../../technika/domacnost-pozvanky-a-prvni-spravce.md) · [API](../../api/domacnost.md)

Reference popisuje funkce a třídy čtyř nových souborů (služba pozvánek, ORM model, migrace 0107 a router domácnosti), čtyři nové metody registrační služby `AuthService` a seed helper `admin_seed_vypnut`. Později doplněnou funkci služby `anonymizuj_po_vymazu_uctu` popisuje [Ověření e-mailu a úklid vazeb pozvánek](overeni-emailu.md). Modulové konstanty a sloupce modelu nemají vlastní karty: jejich hodnoty a použití uvádějí karty funkcí a tříd, které s nimi pracují (například `vygeneruj_kod`, `vytvor_pozvanku` a `HouseholdInvite`), a [technický průchod](../../technika/domacnost-pozvanky-a-prvni-spravce.md). Limit aktivních pozvánek a tvar odpovědí popisuje [API](../../api/domacnost.md).

## `household_invite_service.py`

<a id="symbol-4f46eafb71a9effb"></a>
### `normalizuj_kod`

**ID:** `SYMBOL-4f46eafb71a9effb` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 49–51.

```python
normalizuj_kod(kod: str) -> str
```

**Účel:** Normalizuje opsaný kód odstraněním nealfanumerických znaků a převodem na uppercase.

**Vstupy:** Řetězec; null typově není povolen, ale výraz kod or prázdno kryje falsy hodnotu.

**Výsledek:** Alfanumerický uppercase řetězec, případně prázdný.

**Postup a kontext:** Převede `kod or ""` na velká písmena a ponechá pouze znaky, pro které Python vrátí `isalnum()`. Odstraňuje tedy pomlčky a mezery, ale není omezená pouze na ASCII abecedu generátoru; prázdný výsledek je prázdný řetězec.

**Účinky:** Bez I/O a bez změny vstupu.

**Chyby a meze:** isalnum přijímá i Unicode alfanumeriku, širší než generátorova ASCII abeceda.

**Volající a návaznosti:** Používá ji hashování a guard prázdného kódu.

<a id="symbol-f304e2f807000201"></a>
### `otisk_kodu`

**ID:** `SYMBOL-f304e2f807000201` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 54–55.

```python
otisk_kodu(kod: str) -> str
```

**Účel:** Po normalizaci počítá deterministický SHA-256 otisk kódu se serverovým JWT pepperem.

**Vstupy:** Libovolně formátovaný invitation kód.

**Výsledek:** 64 hex znaků vhodných pro unikátní index.

**Postup a kontext:** Předá normalizovaný kód `hash_token`, který počítá SHA-256 nad tokenem a `jwt_secret_key`. Vrací deterministických 64 hex znaků; sama neporovnává ani neukládá plaintext.

**Účinky:** Čte settings.jwt_secret_key přes hash_token; nic neukládá.

**Chyby a meze:** Rotace JWT secretu změní výsledek a zneplatní dříve vydané nevyužité kódy.

**Volající a návaznosti:** Vytvoření i vyhledání musí používat tentýž secret.

<a id="symbol-4a240652eb26dfed"></a>
### `vygeneruj_kod`

**ID:** `SYMBOL-4a240652eb26dfed` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 58–61.

```python
vygeneruj_kod() -> str
```

**Účel:** Vytvoří kryptograficky náhodný 16znakový kód ve čtyřech skupinách.

**Vstupy:** Žádné; používá konstantní 31znakovou abecedu.

**Výsledek:** Řetězec XXXX-XXXX-XXXX-XXXX.

**Postup a kontext:** Kryptograficky vybírá 16 znaků přes `secrets.choice(ABECEDA)` a formátuje je `4-4-4-4`. Neověřuje kolizi v DB a nemá retry; tu zachytí až unikátní index při flush.

**Účinky:** Čerpá náhodnost přes secrets.choice.

**Chyby a meze:** Neověřuje DB kolizi a nemá retry; kolize se projeví při flush unikátního hashe.

**Volající a návaznosti:** Volá ji vytvor_pozvanku; plaintext se vrátí create endpointem.

<a id="symbol-8eb49815a6351abd"></a>
### `odkaz_pozvanky`

**ID:** `SYMBOL-8eb49815a6351abd` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 64–70.

```python
odkaz_pozvanky(kod: str, public_base_url: str='') -> str
```

**Účel:** Sestaví deep link registrace a volitelně do něj zakóduje veřejný origin serveru.

**Vstupy:** Kód a nepovinná PUBLIC_BASE_URL.

**Výsledek:** glucobite://register URL s invite_code a případným server parametrem.

**Postup a kontext:** Vytvoří `glucobite://register?invite_code=…` s URL-encoded kódem. Neprázdnou trimovanou `public_base_url` přidá jako plně quoted parametr `server`; pouze odstraní koncová lomítka a neověřuje protokol ani dosažitelnost.

**Účinky:** Bez sítě; pouze textová transformace.

**Chyby a meze:** Neověřuje HTTPS, správnost ani dostupnost originu; pouze trimuje a odstraňuje trailing slash.

**Volající a návaznosti:** Create endpoint předává settings.public_base_url.

<a id="symbol-3d0af0f8a34dea6b"></a>
### `_ted`

**ID:** `SYMBOL-3d0af0f8a34dea6b` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 73–74.

```python
_ted() -> datetime
```

**Účel:** Vrací aktuální aware UTC čas pro životní cyklus pozvánek.

**Vstupy:** Žádné.

**Výsledek:** datetime.now(timezone.utc).

**Postup a kontext:** Vrací aktuální timezone-aware UTC čas. Je to zdroj času pro vytvoření, spotřebu, stav a počítání aktivních pozvánek; nemá injektovaný clock.

**Účinky:** Čte systémové hodiny.

**Chyby a meze:** Clock není injektovaný; přesnost závisí na hostiteli.

**Volající a návaznosti:** Používají jej expiry count, create, status a consume.

<a id="symbol-2a73bf07e8d11163"></a>
### `_aware`

**ID:** `SYMBOL-2a73bf07e8d11163` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 77–80.

```python
_aware(dt: Optional[datetime]) -> Optional[datetime]
```

**Účel:** Zachová aware čas a naivní čas označí jako UTC.

**Vstupy:** Optional datetime z ORM/DB.

**Výsledek:** None nebo timezone-aware datetime.

**Postup a kontext:** Vrátí `None` beze změny, aware datetime zachová a naivnímu přidá UTC bez převodu hodin. Neověřuje, zda naivní hodnota skutečně vznikla v UTC.

**Účinky:** Bez I/O; může vytvořit kopii přes replace.

**Chyby a meze:** Naivní lokální čas nepřevádí, pouze mu přiřadí UTC.

**Volající a návaznosti:** stav_pozvanky jej používá před porovnáním expiry.

<a id="symbol-40ae40f0dbb00644"></a>
## `stav_pozvanky`

**ID:** `SYMBOL-40ae40f0dbb00644` · **Zdroj:** `backend/services/household_invite_service.py:83–94`.

```python
def stav_pozvanky(row: HouseholdInvite, ted: Optional[datetime] = None) -> str:
```

**Účel:** Odvodí stav pozvánky v prioritě used, revoked, expired, active.

**Vstupy:** HouseholdInvite a volitelný ted; bez něj aktuální UTC čas.

**Výsledek:** Jeden ze čtyř stavových stringů.

**Postup:** used, pokud used_by_user_id není None NEBO used_at není None; potom revoked při revoked_at, expired při expires_at <= now, jinak active.

**Účinky:** Bez zápisu, s možným čtením hodin.

**Chyby a meze:** Nekonzistentní used+revoked stav ukáže used; neprovádí opravu. used_at zachová nepoužitelnost kódu po odstranění vazby mazaného účtu.

**Volající a návaznosti:** List household pozvánek a najdi_pouzitelnou.

**Čas a životní cyklus:** Každé čtení počítá stav z dat; nejde o nový stavový sloupec.



<a id="symbol-d3b57139048f08bd"></a>
## `pocet_aktivnich`

**ID:** `SYMBOL-d3b57139048f08bd` · **Zdroj:** `backend/services/household_invite_service.py:97–107`.

```python
async def pocet_aktivnich(db: AsyncSession, spravce_id: int) -> int:
```

**Účel:** Spočítá neprošlé nepoužité a neodvolané pozvánky konkrétního autora.

**Vstupy:** AsyncSession a spravce_id; čas _ted() z UTC hodin.

**Výsledek:** int skalárního COUNT výsledku.

**Postup:** WHERE created_by == spravce_id AND used_by_user_id IS NULL AND used_at IS NULL AND revoked_at IS NULL AND expires_at > ted. scalar_one se převede na int.

**Účinky:** Jeden čtecí SQL dotaz a čtení času; žádný zápis, commit ani zámek.

**Chyby a meze:** SQL chyby se nezachycují. Count a následné vložení nejsou atomický constraint, proto zde není tvrdá souběžná záruka limitu 20. Oproti úklidovému UPDATE obsahuje tato query výslovnou podmínku expirace.

**Volající a návaznosti:** Create household pozvánky porovnává počet s MAX_AKTIVNICH_NA_SPRAVCE; seznamové stavy používají stav_pozvanky.

**Čas a životní cyklus:** used_at IS NULL nově brání započtení použitého kódu po odstranění used_by_user_id při výmazu člena.



<a id="symbol-a0ae8119c94dfdb1"></a>
### `vytvor_pozvanku`

**ID:** `SYMBOL-a0ae8119c94dfdb1` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 110–124.

```python
vytvor_pozvanku(db: AsyncSession, *, spravce_id: int, note: Optional[str]=None) -> tuple[HouseholdInvite, str]
```

**Účel:** Připraví a flushne sedmidenní invitation řádek, ale commit nechá callerovi.

**Vstupy:** Session, creator ID a nepovinná poznámka.

**Výsledek:** ORM řádek po refresh a jediná kopie plaintext kódu.

**Postup a kontext:** Vygeneruje plaintext, uloží pouze hash, trimovanou poznámku nebo null, autora a `now+7 dní`; provede `add`, `flush`, `refresh` a vrátí `(row, kod)`. Necommituje. DB/unikátní chyba propaguje k volajícímu.

**Účinky:** Přidá/flushne/refreshne DB řádek; nastaví hash, trimovanou note a UTC expiry.

**Chyby a meze:** Unique collision či DB chyba propaguje; bez caller commitu není trvalost doložena.

**Volající a návaznosti:** Create endpoint následně commitne a sestaví deep link.

<a id="symbol-b9761ccbad16afff"></a>
### `seznam`

**ID:** `SYMBOL-b9761ccbad16afff` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 127–132.

```python
seznam(db: AsyncSession) -> list[HouseholdInvite]
```

**Účel:** Načte všechny invitation řádky instance od nejnovějšího.

**Vstupy:** DB session.

**Výsledek:** List ORM řádků řazený created_at a id sestupně.

**Postup a kontext:** Načte všechny pozvánky instance, nikoli jen od aktuálního správce, a řadí je podle `created_at DESC, id DESC`. Nemá stránkování, limit ani filtr stavu.

**Účinky:** Read query bez commitu.

**Chyby a meze:** Bez stránkování, limitu, creator filtru a status filtru; objem může růst.

**Volající a návaznosti:** List endpoint mapuje řádky na bezpečnější response bez hashů.

<a id="symbol-f2db8f47bffa96bf"></a>
### `najdi_pouzitelnou`

**ID:** `SYMBOL-f2db8f47bffa96bf` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 135–153.

```python
najdi_pouzitelnou(db: AsyncSession, kod: str) -> Optional[HouseholdInvite]
```

**Účel:** Pod row lockem vrátí pouze aktivní pozvánku od stále aktivního správce.

**Vstupy:** Session a plaintext/opsaný kód.

**Výsledek:** Locked HouseholdInvite nebo None bez rozlišení důvodu.

**Postup a kontext:** Prázdnou normalizaci ihned odmítne. Jinak hledá unikátní hash pod `FOR UPDATE`, vyžaduje aktivní stav a potom existujícího aktivního autora-správce. Vrací zamčený ORM řádek nebo `None`; nerozlišuje navenek důvod odmítnutí.

**Účinky:** Read a SELECT FOR UPDATE; drží lock do ukončení caller transakce.

**Chyby a meze:** Chybějící, used, revoked, expired i neplatný autor splývají do None; závisí na hash pepperu.

**Volající a návaznosti:** register_household jej volá před duplicate/new-user větví.

<a id="symbol-0f98418a4c03c38b"></a>
### `spotrebuj`

**ID:** `SYMBOL-0f98418a4c03c38b` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 156–160.

```python
spotrebuj(db: AsyncSession, row: HouseholdInvite, user_id: int) -> None
```

**Účel:** Označí zamčenou pozvánku jako použitou novým účtem a flushne změnu.

**Vstupy:** Session, ORM invitation row a user ID.

**Výsledek:** None po flush.

**Postup a kontext:** Nastaví `used_by_user_id`, `used_at=UTC now` a flushne. Necommituje a sama znovu nekontroluje stav; bezpečný caller jí předává řádek vrácený pod zámkem.

**Účinky:** Mutuje used_by_user_id a used_at; bez commitu.

**Chyby a meze:** Sama neověřuje předchozí stav ani vlastnictví locku; špatný caller by mohl přepsat použití.

**Volající a návaznosti:** Bezpečný caller používá výsledek najdi_pouzitelnou a commit až po auditu.

<a id="symbol-780317a61b45a210"></a>
### `server_je_prazdny_pod_zamkem`

**ID:** `SYMBOL-780317a61b45a210` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 163–174.

```python
server_je_prazdny_pod_zamkem(db: AsyncSession) -> bool
```

**Účel:** Serializuje rozhodnutí o prvním účtu PostgreSQL transaction advisory lockem.

**Vstupy:** Aktivní AsyncSession/transakce.

**Výsledek:** False při nalezeném účtu; jinak výsledek druhé kontroly po locku.

**Postup a kontext:** Při nalezeném uživateli vrátí false bez zámku. Jinak vykoná PostgreSQL `pg_advisory_xact_lock` s pevným klíčem a prázdnost zkontroluje znovu; true znamená prázdnost v aktuální transakci po získání zámku. Uvolnění není v helperu, závisí na ukončení transakce.

**Účinky:** Může čekat na pevný pg_advisory_xact_lock držený do transaction end.

**Chyby a meze:** PostgreSQL-specific, bez vlastního timeoutu; unit test pouze čte pořadí source a neprokazuje závod.

**Volající a návaznosti:** register_first_admin na true vytváří admina a commit lock uvolní.

<a id="symbol-0207d53c550bbcc5"></a>
### `_nejaky_uzivatel`

**ID:** `SYMBOL-0207d53c550bbcc5` · **Zdroj:** `backend/services/household_invite_service.py`, řádky 177–178.

```python
_nejaky_uzivatel(db: AsyncSession) -> bool
```

**Účel:** Zjistí existenci libovolného řádku users pomocí limitovaného selectu.

**Vstupy:** DB session.

**Výsledek:** Boolean existence.

**Postup a kontext:** Provede `SELECT users.id LIMIT 1` a vrátí, zda existuje řádek. Neomezuje se na aktivní nebo adminní uživatele: jakýkoli účet brání first-admin větvi.

**Účinky:** Jeden read query.

**Chyby a meze:** Neomezuje is_active/is_admin; i deaktivovaný účet ruší stav prázdného serveru.

**Volající a návaznosti:** Volá se před i po first-admin advisory locku.

## `household_invite.py`

<a id="symbol-14431350a4b8acd6"></a>
### `HouseholdInvite`

**ID:** `SYMBOL-14431350a4b8acd6` · **Zdroj:** `backend/models/household_invite.py`, řádky 23–50.

```python
HouseholdInvite(Base)
```

**Účel:** Mapuje stav invitation kódu, autora, spotřeby, odvolání a auditních časů.

**Vstupy:** ORM field assignments; deklarace nemá volací vstup.

**Výsledek:** SQLAlchemy mapping tabulky household_invites.

**Postup a kontext:** Mapuje tabulku `household_invites`, primární klíč, unikátní index hashe, poznámku, tři volné user ID reference, časy použití/expirace/odvolání a auditní timestamps. Nemá ORM relationships ani foreign keys; `updated_at` má ORM `onupdate`, zatímco migrační DDL pouze serverový default.

**Účinky:** Definuje metadata a unikátní code_hash index.

**Chyby a meze:** Tři user ID nejsou foreign keys; žádné cascade/check constraints; ORM onupdate není DB trigger.

**Volající a návaznosti:** Migrace 0107 vytváří odpovídající tabulku, service řádky čte a mění.

## Migrace `0107_household_invites.py`

<a id="symbol-cefdc702c73b587a"></a>
### `_has_table`

**ID:** `SYMBOL-cefdc702c73b587a` · **Zdroj:** `backend/migrations/versions/0107_household_invites.py`, řádky 30–31.

```python
_has_table() -> bool
```

**Účel:** Kontroluje pouze existenci tabulky přes inspector aktuálního Alembic bindu.

**Vstupy:** Implicitní Alembic connection.

**Výsledek:** Boolean has_table.

**Postup a kontext:** Přes SQLAlchemy inspector zjišťuje pouze existenci tabulky. Neověřuje sloupce, typy, nullability ani index.

**Účinky:** Metadata inspection query.

**Chyby a meze:** Neověřuje sloupce, index ani částečné schéma.

**Volající a návaznosti:** Guarduje upgrade i downgrade.

<a id="symbol-e396e9e84390e2e5"></a>
### `upgrade`

**ID:** `SYMBOL-e396e9e84390e2e5` · **Zdroj:** `backend/migrations/versions/0107_household_invites.py`, řádky 34–57.

```python
upgrade() -> None
```

**Účel:** Přidá tabulku pozvánek a unikátní index hashe, pokud tabulka chybí.

**Vstupy:** Alembic op context na revision 0106.

**Výsledek:** None; schema revision může pokračovat.

**Postup a kontext:** Při existující tabulce udělá no-op; jinak vytvoří 11 sloupců a unikátní index `code_hash`. Nevytváří foreign keys, backfill ani check constraint a nespouštěl se v tomto auditu.

**Účinky:** DDL create table plus unique index; žádný backfill ani změna jiné tabulky.

**Chyby a meze:** Existující neúplná tabulka způsobí no-op; bez FK/check constraints; DB chyba propaguje.

**Volající a návaznosti:** Revision 0107 navazuje na 0106 a model očekává stejné sloupce.

<a id="symbol-606b20de35d12cb9"></a>
### `downgrade`

**ID:** `SYMBOL-606b20de35d12cb9` · **Zdroj:** `backend/migrations/versions/0107_household_invites.py`, řádky 60–64.

```python
downgrade() -> None
```

**Účel:** Vrátí 0107 odstraněním indexu a celé invitation tabulky.

**Vstupy:** Alembic op context.

**Výsledek:** None.

**Postup a kontext:** Při chybějící tabulce udělá no-op; jinak explicitně dropne index a tabulku. Maže všechna invitation data a při částečném stavu tabulky bez indexu nemá vlastní guard proti chybě drop indexu.

**Účinky:** Destruktivně smaže všechny pozvánky a jejich časy.

**Chyby a meze:** Guarduje jen tabulku; chybějící index při existující tabulce může drop_index shodit.

**Volající a návaznosti:** Návrat směřuje na schema 0106.

## `routers/household.py`

<a id="symbol-80efcb511336f6bc"></a>
### `HouseholdInviteCreateRequest`

**ID:** `SYMBOL-80efcb511336f6bc` · **Zdroj:** `backend/routers/household.py`, řádky 35–36.

```python
HouseholdInviteCreateRequest(BaseModel)
```

**Účel:** Validuje nepovinnou poznámku create požadavku do 120 znaků.

**Vstupy:** JSON body note nebo absence.

**Výsledek:** Pydantic request object.

**Postup a kontext:** Pydantic tělo s jediným nepovinným `note`, maximálně 120 znaků. Whitespace přijde do služby a ta jej převede na null.

**Účinky:** Bez DB; Pydantic může odmítnout příliš dlouhý vstup 422.

**Chyby a meze:** Whitespace sama netrimuje; až service jej změní na null.

**Volající a návaznosti:** Vstup create_household_invite.

<a id="symbol-101e7e31b2d4f0bd"></a>
### `HouseholdInviteCreateResponse`

**ID:** `SYMBOL-101e7e31b2d4f0bd` · **Zdroj:** `backend/routers/household.py`, řádky 39–45.

```python
HouseholdInviteCreateResponse(BaseModel)
```

**Účel:** Definuje jednorázovou create odpověď s plaintext kódem a deep linkem.

**Vstupy:** Hodnoty z committed ORM řádku a service plaintextu.

**Výsledek:** JSON shape id/code/link/note/expiry/created.

**Postup a kontext:** Odpověď create obsahuje ID, jednorázový plaintext kód, deep link, poznámku, povinný ISO expiry a nepovinný ISO created čas. Kód ani link nejsou sloupce modelu.

**Účinky:** Serializace může zveřejnit kód oprávněnému správci právě v této odpovědi.

**Chyby a meze:** Model sám nebrání dalšímu logování či kopírování kódu; provozní caller musí zacházet bezpečně.

**Volající a návaznosti:** Response model POST /household/invites.

<a id="symbol-5b8527958816f08b"></a>
### `HouseholdInviteItem`

**ID:** `SYMBOL-5b8527958816f08b` · **Zdroj:** `backend/routers/household.py`, řádky 48–55.

```python
HouseholdInviteItem(BaseModel)
```

**Účel:** Definuje bezpečnější list položku bez plaintextu i hashe kódu.

**Vstupy:** Invitation row plus odvozený status.

**Výsledek:** JSON item s ID, note, status a časy.

**Postup a kontext:** Položka seznamu obsahuje ID, poznámku, odvozený stav a časy; neobsahuje code/hash ani user ID reference. `status` je obecný string, model neomezuje Literals.

**Účinky:** Pouze serializace.

**Chyby a meze:** status je neomezený str typ; user reference se nezobrazují.

**Volající a návaznosti:** List endpoint vytváří jednu položku pro každý řádek.

<a id="symbol-7a761b94a94ccafc"></a>
### `_iso`

**ID:** `SYMBOL-7a761b94a94ccafc` · **Zdroj:** `backend/routers/household.py`, řádky 58–63.

```python
_iso(dt: Optional[datetime]) -> Optional[str]
```

**Účel:** Převede optional datetime na ISO text a naivní hodnotu označí UTC.

**Vstupy:** Optional datetime z ORM.

**Výsledek:** None nebo isoformat string.

**Postup a kontext:** Null vrátí jako null, naivní datetime označí UTC a potom volá `isoformat`; aware offset nepřevádí na UTC. Neověřuje časové pořadí.

**Účinky:** Bez I/O.

**Chyby a meze:** Aware offset nepřevádí na UTC; naivní hodiny nepřepočítává.

**Volající a návaznosti:** Používají jej create/list response mapování.

<a id="symbol-880d78a0f9fbbc24"></a>
### `create_household_invite`

**ID:** `SYMBOL-880d78a0f9fbbc24` · **Zdroj:** `backend/routers/household.py`, řádky 76–99.

```python
create_household_invite(body: HouseholdInviteCreateRequest, admin=Depends(require_admin), db: AsyncSession=Depends(get_db)) -> HouseholdInviteCreateResponse
```

**Účel:** Adminovi vytvoří pozvánku, commitne ji a jednou vrátí kód i link.

**Vstupy:** Validované body, aktivní admin dependency a DB session.

**Výsledek:** HTTP 201 response model.

**Postup a kontext:** Vyžaduje admina, sekvenčně kontroluje count proti 20, vytvoří řádek, explicitně commitne, zaloguje ID a vrátí plaintext i deep link. Mezi count a insert není zámek; selhání flush/commit ani kolizi nepřekládá na vlastní response.

**Účinky:** Count query, insert/flush/refresh, explicit commit a ID-only info log.

**Chyby a meze:** Sekvenční limit 20 vrací 409, ale souběh jej může překročit; unique/commit chyby nemají vlastní mapping.

**Volající a návaznosti:** Router je v main pod /api/v1; require_admin používá bearer user.

<a id="symbol-e345aa75a842cdc3"></a>
### `list_household_invites`

**ID:** `SYMBOL-e345aa75a842cdc3` · **Zdroj:** `backend/routers/household.py`, řádky 108–124.

```python
list_household_invites(_admin=Depends(require_admin), db: AsyncSession=Depends(get_db)) -> list[HouseholdInviteItem]
```

**Účel:** Vrátí všem správcům stejný nepageovaný seznam invitation stavů bez kódů.

**Vstupy:** Admin dependency a DB session.

**Výsledek:** List response items se stavem vůči jednomu now.

**Postup a kontext:** Vyžaduje admina, vezme jeden UTC čas a nad všemi řádky sestaví response položky se stavem. Necommituje, nestránkuje a neskrývá poznámky jiných správců instance.

**Účinky:** Read query; bez commitu.

**Chyby a meze:** Bez creator izolace a stránkování; note všech pozvánek vidí každý admin instance.

**Volající a návaznosti:** Používá service seznam, stav_pozvanky a _iso.

<a id="symbol-e73f189df57af875"></a>
### `revoke_household_invite`

**ID:** `SYMBOL-e73f189df57af875` · **Zdroj:** `backend/routers/household.py`, řádky 137–156.

```python
revoke_household_invite(invite_id: int, admin=Depends(require_admin), db: AsyncSession=Depends(get_db)) -> Response
```

**Účel:** Pod row lockem odvolá nepoužitou pozvánku a opakování drží idempotentní.

**Vstupy:** Path invite_id, admin a DB session.

**Výsledek:** 204; nebo 404/409 HTTPException.

**Postup a kontext:** Načte ID pod row lockem. Chybějící vrátí 404, použitá (`used_by_user_id` není None, nebo nově `used_at` není None, R2-5: člen mezitím smazal účet) vrátí 409, první odvolání zapíše čas/správce a commitne, již revoked vrátí 204 bez změny. Nemaže účet ani invitation řádek.

**Účinky:** První revoke zapíše UTC/revoked_by, commitne a loguje ID; již revoked bez zápisu.

**Chyby a meze:** Used invite nelze odvolat; účet se tím nemaže a creator ownership se neomezuje.

**Volající a návaznosti:** Soutěží o tentýž row lock jako registrace pozvánky.

## Nové metody `AuthService`

<a id="symbol-e1331fd2e589361b"></a>
### `AuthService._zaloz_ucet`

**ID:** `SYMBOL-e1331fd2e589361b` · **Zdroj:** `backend/services/auth_service.py`, řádky 437–466.

```python
_zaloz_ucet(self, req, *, is_admin: bool, created_via: str, email_verified: bool) -> User
```

**Účel:** Připraví úplný účetní tenant pro first-admin i household větev bez vlastního commitu.

**Vstupy:** Request-like objekt a explicitní role/created_via/email_verified.

**Výsledek:** Flushed/refreshed User po přidání profilu, kategorií a IOB nastavení do session.

**Postup a kontext:** Hashuje heslo, vytváří User s náhodným dočasným username, po flush jej mění na `user_{id}`, nastaví `created_via` a `email_verified`, přidá profil, výchozí kategorie a kopii IOB šablony. Necommituje; caller určuje roli a transakční konec.

**Účinky:** Hash hesla, user flush, session adds a IOB template reads/adds; žádný commit.

**Chyby a meze:** Nedělá duplicate check ani password policy; caller musí pořadí zajistit. Timezone/locale jsou pouze bounded stringy.

**Volající a návaznosti:** Volají ji register_first_admin a register_household.

<a id="symbol-7dc8a0c3e3a81735"></a>
### `AuthService._over_heslo`

**ID:** `SYMBOL-7dc8a0c3e3a81735` · **Zdroj:** `backend/services/auth_service.py`, řádky 469–475.

```python
_over_heslo(req) -> None
```

**Účel:** Sjednotí kontrolu password policy a převod její chyby na HTTP 422.

**Vstupy:** Objekt s req.password.

**Výsledek:** None při validním hesle.

**Postup a kontext:** Použije společný password-policy validator a jeho chybu přeloží na HTTP 422 s textem pravidla. Nehashuje a nekontroluje e-mail.

**Účinky:** Bez hashování a DB.

**Chyby a meze:** Propaguje jiné chyby; kontroluje heslo před zjištěním platnosti household kódu.

**Volající a návaznosti:** Obě nové registrační služby ji volají před tvorbou účtu.

<a id="symbol-08227180102a5112"></a>
## `AuthService.register_first_admin`

**ID:** `SYMBOL-08227180102a5112` · **Zdroj:** `backend/services/auth_service.py:477–546`.

```python
async def register_first_admin(self, req, request: Optional[Request] = None) -> bool:
```

**Účel:** Na zcela prázdném serveru vytvoří první účet jako správce, ale jen s platným jednorázovým [instalačním kódem](instalacni-kod.md) v poli `invite_code`; případně navíc vyžaduje provozovatelem vyhrazenou adresu.

**Platnost:** popis odpovídá současnému kódu v repozitáři (R3-8, revize `b8523e44`). Backend 1.52.0 kontrolu instalačního kódu ještě neměl. R3-8 je nasazená od run5 1.53.0 (1. listopadu 2026); backend 1.55.1 (nasazen 12. listopadu 2026, revize `d240ba394`) i backend 1.56.0 (nasazen 18. listopadu 2026, revize `1dae80729`) jsou potomky revize `b8523e44`. [Stav vydání](../../zmeny/vydani.md#run5-nenasazeno).

**Vstupy:** Registrační request včetně `invite_code`, volitelný HTTP Request, session služby, stav `setup_token_service` v paměti procesu a aktuální `settings.enable_registration`, `settings.study_mode` a `settings.first_admin_email`. Router metodu zkouší u každé registrace, s kódem i bez něj.

**Výsledek:** False při neprázdných `users` bez vytvoření účtu. False také na prázdném serveru bez platného kódu, je-li zapnutá veřejná nebo studijní registrace; žádost pak pokračuje běžnou cestou a správce nevznikne. True po úspěšném commitu správce. Jinak HTTP 403 po commitu odmítacího auditu.

**Postup:** `server_je_prazdny_pod_zamkem`; při false ihned vrátí False. Jinak IP/UA a `setup_token_service.over(invite_code)`. Při neúspěchu a zapnutém `ENABLE_REGISTRATION` nebo `STUDY_MODE` zaloguje `auth.register_first_admin_skipped` a vrátí False. Při neúspěchu a vypnutých režimech zvolí důvod: neaktivní kód → `setup_token_neni_aktivni` a klíč zprávy `kod_neplati`, neprázdný špatný kód → `setup_token_neplatny`, chybějící kód → `setup_token_chybi`; oba poslední s klíčem `bez_kodu`. Text 403 vrací `zprava_prvniho_spravce(klic, req, request)` v jazyce žadatele (N-7: `locale` požadavku, jinak `Accept-Language`; `sk`, jinak `cs` nebo `en`). Následuje audit `auth.register_first_admin_rejected` bez user_id, commit, warning s důvodem a maskovaným e-mailem a 403. Při platném kódu `_over_heslo`, potom trim rezervace. Neprázdná rezervace a neúspěšný `_stejny_email` vedou na stejný audit, commit, warning `email_neni_FIRST_ADMIN_EMAIL` a 403 s větou `zprava_prvniho_spravce("jiny_email", req, request)`. Jinak `_zaloz_ucet(is_admin=True, created_via="first_admin", email_verified=False)`, audit `auth.register_first_admin`, commit, `setup_token_service.zanikni()`, log úspěchu a True.

**Účinky:** Delegovaný PostgreSQL advisory transaction lock a dotazy; ve zvolené větvi účet a výchozí data, nebo jen odmítací audit. Po úspěchu se instalační kód v procesu zneplatní. Kód se nikde neloguje ani nevrací.

**Chyby a meze:** Kontrola kódu předchází heslové policy: se špatným kódem přijde 403 i při slabém hesle. Se správným kódem může přijít 422 kvůli heslu nebo 403 kvůli vyhrazené adrese; v obou případech kód dál platí. Odmítnutí kvůli kódu nebo adrese nepokračuje do dalších větví. Metoda neobsahuje vlastní obecný catch ani rollback; DB/audit/commit chyby nejsou garantovanou 403. Při chybě commitu se kód nezneplatní. Skutečný souběh nebyl spuštěn.

**Volající a návaznosti:** POST /api/v1/auth/register ji volá jako první větev, před pozvánkou domácnosti, ENABLE_REGISTRATION a STUDY_MODE. Kód vytváří [`vypis_instalacni_kod`](instalacni-kod.md#symbol-f98217f6154b0886) při startu. _zaloz_ucet připravuje účet a výchozí data; prázdnost a souběžný nárok zjišťuje samostatný zámkový helper.

**Čas a životní cyklus:** Neúspěšný pokus kód nespálí. Kód zanikne vznikem správce; restart backendu na prázdném serveru vytvoří nový a starý zneplatní. Při zapnuté veřejné registraci může žádost bez kódu založit běžný účet, a tím cestu k prvnímu správci uzavřít. Rezervace adresy neověřuje vlastnictví schránky. Již neprázdnou DB metoda nepřejmenuje ani nepovýší. Registrace neprovádí automatické přihlášení.



[Porovnávací helper a pevná odmítací zpráva](registracni-brany.md) doplňují tuto registrační větev.

[Společné založení účtu, profilu, kategorií a kopie IOB nastavení](#symbol-e1331fd2e589361b) popisuje navazující vytvoření výchozích dat.

<a id="symbol-3867a2dff0382089"></a>
## `AuthService.register_household`

**ID:** `SYMBOL-3867a2dff0382089` · **Zdroj:** `backend/services/auth_service.py:548–598`.

```python
async def register_household(self, req, request: Optional[Request] = None) -> bool:
```

**Účel:** Rozpozná household kód a založí neadminní neověřený účet, nebo vyřídí duplicitní e-mail bez jeho prozrazení.

**Vstupy:** RegisterRequest, volitelný Request a session služby.

**Výsledek:** False při nerozpoznané použitelné household pozvánce; True pro duplicitní i nový účet.

**Postup:** Nejprve heslová policy; pak použitelná pozvánka pod row lockem. Při duplicitě dummy hash/audit/commit bez spotřeby kódu a bez e-mailu. Jinak _zaloz_ucet s email_verified=False, consume pozvánky, audit a commit; po commitu naplanuj_overeni(uid,email).

**Účinky:** DB účet a výchozí data, row lock, spotřeba pozvánky, audit/commit, log a asynchronní RAM úloha SMTP.

**Chyby a meze:** Chybějící SMTP či veřejná adresa novou registraci samo neblokuje. Metoda nemá vlastní obecný rollback/catch. Pozdější mail chyba nevrací commitnutý účet. Duplicate větev novou zprávu neplánuje.

**Volající a návaznosti:** Router register před public/study branch; _zaloz_ucet, najdi_pouzitelnou, spotrebuj, naplanuj_overeni.

**Čas a životní cyklus:** Vytvoření a consume sdílejí transakci; SMTP se neawaituje a neprokazuje doručení.




<a id="novy-seed-helper"></a>
<a id="nový-seed-helper"></a>
## Seed helper

<a id="symbol-e0368a00b103289b"></a>
### `admin_seed_vypnut`

**ID:** `SYMBOL-e0368a00b103289b` · **Zdroj:** `backend/seed.py`, řádky 82–90.

```python
admin_seed_vypnut() -> bool
```

**Účel:** Rozhodne, zda prázdné/whitespace ADMIN_PASSWORD vypíná seed správce.

**Vstupy:** Globální settings.admin_password.

**Výsledek:** True pro prázdnou hodnotu po trimu, jinak false.

**Postup a kontext:** Vrací true, pokud je `settings.admin_password` null-like/prázdný po trimu. Řídí pouze seed větev; sama nečte DB, nevytváří účet a nezapíná registrační endpoint.

**Účinky:** Pouze čtení settings.

**Chyby a meze:** Sama nekontroluje prázdnost users ani registrační dostupnost; změna za běhu není persistovaná operace.

**Volající a návaznosti:** _seed při true loguje důvod a vrací bez add/commit. Od R3-8 ji volá také run_seed_if_empty: při prázdných users a true spustí [výpis instalačního kódu](instalacni-kod.md#symbol-f98217f6154b0886).

## Omezení důkazu

Zdrojové hashe a přesné rozsahy jsou v pracovním source pin souboru. Testy byly pouze přečteny. Neběžel import aplikace, parser, AST, test, DB/SQL, HTTP, e-mail, build, deploy ani zařízení. V době tohoto rozboru používalo poslední doložené nasazení schéma 0106. Schéma 0107 nasadil backend 1.50.0 (29. října 2026) a od 1.54.2 (6. listopadu 2026) běží 0109, které tabulku pozvánek nemění. Backend 1.55.1 byl nasazen 12. listopadu 2026 v 07:31 se schématem 0109; naposledy je doložen backend 1.56.0 od 18. listopadu 2026 v 09:33, stále se schématem 0109.
