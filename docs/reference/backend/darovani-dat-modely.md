# Darování dat: modely a datový slovník

[Reference](../README.md) · [Backend a hranice](../../technika/darovani-dat-backend.md) · [API](../../api/darovani-dat.md)

Každá níže uvedená jednotka má vlastní významový popis současného zdroje. Čtení a pasivní inventura nejsou spuštění aplikace, DB, migrace nebo kryptografie. Datové položky jsou doplňkové kontrakty, nezvyšují počet pojmenovaných funkcí.


<a id="symbol-59730c467df708ed"></a>

## `DonationIdentity`

**ID:** `SYMBOL-59730c467df708ed` · `backend/models/donation.py:49–88` · SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
class DonationIdentity(Base):
```

**Účel:** Uchovává oddělenou darovací identitu účtu včetně tajemství a odvolacího otisku.

**Vstupy:** Čtrnáct datových sloupců: původní identita/tajemství/stavy a nová nullable pásma věku/délky diabetu, chybové důvody a čas zmrazení.

**Výsledek:** ORM donation_identity se 14 datovými sloupci; nová pásma jsou String 8, důvody JSONB a frozen timestamp s pásmem.

**Postup:** PK a jedinečné donor UUID, partial unique aktivní user_id, FK CASCADE. Nové čtyři sloupce jsou nullable bez výpočtu, enum CHECK nebo DB neměnnosti. Jednorázové doplnění řeší zmraz_pasma ve službě.

**Vedlejší účinky:** Deklarace se registruje v SQLAlchemy metadatech; sama tajemství nevygeneruje ani nezašifruje.

**Chyby a meze:** JSONB tajemství samo nešifruje a JSONB důvodů neověřuje katalog. Pásma nejsou přesný věk nebo klinicky schválený standard. None může být historicky nevyplněné nebo zmrazené s důvodem; rozlišuje se frozen timestamp.

**Návaznosti:** Identitní služba, zapnout a builder→subjekt.zmraz_pasma, schránkové odesílání/odvolání a migrace 0105/0106. Výpočtový callee vlastní samostatná rodičovská oblast.

**Čas a souběh:** Nový callee spočítá pásma při enable nebo starší identitě před stavbou, vůči prvnímu dostupnému UTC dni CGM a jinak dnešku. Nenull bands_frozen_at vrací již uložené hodnoty i důvody; doplnění profilu je pak samo nepřepočítá. DB sloupce nemají vlastní zámek proti přímému přepsání.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `id` · `id: Mapped[int] = mapped_column(Integer, primary_key=True)` | Interní primární klíč řádku, odlišný od veřejného donor UUID. |
| `user_id` · `user_id: Mapped[int] = mapped_column(         Integer, ForeignKey("users.id", ondelete="CASCADE"), nullable=False     )` | Vlastník z users; povinný FK s CASCADE. Právě aktivní stav omezuje samostatný partial unique index. |
| `donor_id` · `donor_id: Mapped[uuid.UUID] = mapped_column(         UUID(as_uuid=True), nullable=False, unique=True     )` | Náhodná veřejná UUID identita dárce, jedinečná i mezi různými účty; sama není občanskou identitou. |
| `secret_enc` · `secret_enc: Mapped[dict] = mapped_column(JSONB, nullable=False)` | Povinný JSONB nosič šifrovaného tajemství; pole samo šifrování nevynucuje. HMAC, posun a odvolací kód spravuje identitní služba. |
| `revocation_code_hash` · `revocation_code_hash: Mapped[str] = mapped_column(String(80), nullable=False)` | Povinný text do 80 znaků pro ověření odvolacího kódu; není samotný kód v otevřeném textu. |
| `revocation_code_shown_at` · `revocation_code_shown_at: Mapped[Optional[datetime]] = mapped_column(         DateTime(timezone=True), nullable=True     )` | Nullable čas zaznamenaného prvního vydání kódu; nezaručuje jeho přečtení nebo uložení telefonem. |
| `state` · `state: Mapped[str] = mapped_column(         String(16), nullable=False, server_default=IDENTITY_ACTIVE     )` | String 16 s DB default active; zde bez CHECK enumu. Umožňuje oddělit aktivní a odvolanou identitu. |
| `package_seq` · `package_seq: Mapped[int] = mapped_column(Integer, nullable=False, server_default="0")` | Povinné celé pořadové číslo s DB default 0; změnu a souběh řeší služba, nejde o automatický DB counter této deklarace. |
| `created_at` · `created_at: Mapped[datetime] = mapped_column(         DateTime(timezone=True), server_default=func.now(), nullable=False     )` | Povinný čas s pásmem a server_default now při vložení. |
| `revoked_at` · `revoked_at: Mapped[Optional[datetime]] = mapped_column(         DateTime(timezone=True), nullable=True     )` | Nullable čas odvolání identity; pouhá existence řádku neznamená aktivní stav. |
| `age_band_at_start` · `age_band_at_start: Mapped[Optional[str]] = mapped_column(String(8), nullable=True)` | Uchová jednou vypočtené projektové pásmo věku pro konkrétní darovací identitu. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-abb15210a0f9122b). |
| `diabetes_duration_band_at_start` · `diabetes_duration_band_at_start: Mapped[Optional[str]] = mapped_column(         String(8), nullable=True)` | Uchová jednorázové pásmo délky diabetu při referenčním začátku dat. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-3667af66df2b7c26). |
| `bands_missing` · `bands_missing: Mapped[Optional[dict]] = mapped_column(JSONB, nullable=True)` | Oddělí důvody chybějících pásem od známých textových pásem. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-29c7b6ba1a901073). |
| `bands_frozen_at` · `bands_frozen_at: Mapped[Optional[datetime]] = mapped_column(         DateTime(timezone=True), nullable=True)` | Rozliší dosud neprovedené zmrazení od jednou zaznamenaných pásem a důvodů. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-b8601be59edaab26). |

<a id="symbol-71a24ec6236f3cf1"></a>

## `DonationSettings`

**ID:** `SYMBOL-71a24ec6236f3cf1` · `backend/models/donation.py:91–121` · SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
class DonationSettings(Base):
```

**Účel:** Uchovává darovací nastavení, postup exportu a oddělené volby kontaktu/domácnosti pro jeden účet.

**Vstupy:** Šestnáct datových sloupců: původních třináct a contact_email, contact_opt_in, share_household.

**Výsledek:** ORM donation_settings s user_id unique a FK CASCADE.

**Postup:** Unikátní user_id s FK CASCADE. DB defaults enabled=false, categories={}, interval_days=1 (RUN8 B8, migrace 0109; dřív 7 z 0105), cursor={}; ORM klientský default intervalu je také 1. Obě kontaktní volby mají DB false, e-mail je nullable varchar 254. Nová služba při chybějícím nastavení explicitně vloží interval 1.

**Vedlejší účinky:** Mapování samo nemění nastavení nebo neplánuje úlohu.

**Chyby a meze:** Python/ORM default, DB server_default, aktuální API i nová služba mají shodně 1. Již uložené 7 nebo explicitních 30 se nemigruje automaticky na 1. Updated_at má jen server_default a interval nemá DB CHECK 1/7/30; opt-in vazby ověřuje služba.

**Návaznosti:** uloz_nastaveni, zapnout/vypnout, stav, builder, due_uzivatele a schránkový callee; volby určují obsah až dalšího balíčku.

**Čas a souběh:** Nastavení a příští splatnost mohou být commitnuté před dalším sestavením. Změna voleb nepřepisuje již připravené/odeslané bajty. Celé JSON mapy nemají zdejší verzovou ochranu souběžných změn.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `id` · `id: Mapped[int] = mapped_column(Integer, primary_key=True)` | Interní primární klíč nastavení. |
| `user_id` · `user_id: Mapped[int] = mapped_column(         Integer, ForeignKey("users.id", ondelete="CASCADE"), nullable=False, unique=True     )` | Povinný a unikátní FK do users s CASCADE; nejvýše jeden řádek nastavení pro účet. |
| `enabled` · `enabled: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default="false")` | DB bool default false; samostatný přepínač uživatele vedle dostupnosti serveru a souhlasu. |
| `categories` · `categories: Mapped[dict] = mapped_column(JSONB, nullable=False, server_default="{}")` | Povinný JSONB výběr s DB default {}; klíče a povinné jádro ověřují služby. |
| `interval_days` · `interval_days: Mapped[int] = mapped_column(Integer, nullable=False, default=1,                                                server_default="1")` | Povinné celé dny. ORM default i DB server_default jsou 1 (migrace 0109) a aktuální služba při nové volbě explicitně vloží 1. Žádný CHECK 1/7/30 a žádná automatická migrace již uložených intervalů. |
| `cursor` · `cursor: Mapped[dict] = mapped_column(JSONB, nullable=False, server_default="{}")` | Povinný interní JSONB postup čtení s default {}; nevystupuje v DonationSettingsOut. |
| `next_due_at` · `next_due_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable naplánovaná splatnost; není potvrzení skutečného času spuštění. |
| `last_package_at` · `last_package_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable značka posledního dokončeného balíčku podle služby. |
| `last_reason_code` · `last_reason_code: Mapped[Optional[str]] = mapped_column(String(48), nullable=True)` | Nullable text do 48 znaků pro poslední důvod; žádný zdejší Enum nebo cizí klíč do katalogu. |
| `adult_confirmed_at` · `adult_confirmed_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable čas uživatelského potvrzení plnoletosti/vlastních dat; nejde o doklad věku. |
| `enabled_at` · `enabled_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable čas zapnutí, oddělený od vytvoření identity. |
| `disabled_at` · `disabled_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable čas vypnutí; nevypovídá sám o dokončení již rozběhnutého buildu. |
| `updated_at` · `updated_at: Mapped[datetime] = mapped_column(         DateTime(timezone=True), server_default=func.now(), nullable=False     )` | Povinný server_default now při vložení, bez onupdate v této deklaraci; další změny jej musí nastavit výslovně. |
| `contact_email` · `contact_email: Mapped[Optional[str]] = mapped_column(String(254), nullable=True)` | Uložená dobrovolná kontaktní adresa dárce. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-c024ed07fb70565f). |
| `contact_opt_in` · `contact_opt_in: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default="false")` | Oddělená výslovná volba připojit kontakt k budoucím balíčkům. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-7a46d71569b31129). |
| `share_household` · `share_household: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default="false")` | Dobrovolně připojí společné serverové označení domácnosti. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-5e10d15a272e788b). |

<a id="symbol-4a540b652fc48a20"></a>

## `DonationPackage`

**ID:** `SYMBOL-4a540b652fc48a20` · `backend/models/donation.py:140–188` · SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
class DonationPackage(Base):
```

**Účel:** Eviduje stav a metadata jednoho datového nebo odvolacího balíčku.

**Vstupy:** Vlastník a identita, UUID, stav, druh, otisky, skutečné i posunuté období a souborový název.

**Výsledek:** ORM donation_packages s 29 datovými sloupci, unikátním donation UUID a indexem user_id/created_at.

**Postup:** FK vlastníka i identity mají CASCADE. Sent_at a send_error jsou nullable; nový stav sent je textová hodnota vedle původních. Soubory a schránku tato deklarace nemění.

**Vedlejší účinky:** Jen registrace modelu; žádný zápis, download nebo diskový úklid při samotné deklaraci.

**Chyby a meze:** Kind/status nemají DB CHECK enum, neexistuje unique building index. Absence objektového klíče/mazacího tokenu nezruší vazbu row→user_id/identity_id. Nullable velikosti a časy nejsou nula.

**Návaznosti:** Builder, balicek_out, vlastnický router, rotace, odvolání a donation_schranka; původní migrace 0105 plus aditivní 0106.

**Čas a souběh:** Created/ready/downloaded/sent/deleted jsou různé kroky. Sent_at značí lokální evidenci přijetí schránkou, nikoli vyzvednutí či výzkumný import. DB a vzdálená schránka nemají společnou transakci.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `id` · `id: Mapped[int] = mapped_column(BigInteger, primary_key=True, autoincrement=True)` | BigInteger autoincrement primární klíč používaný v API cestě; není donation UUID. |
| `user_id` · `user_id: Mapped[int] = mapped_column(         Integer, ForeignKey("users.id", ondelete="CASCADE"), nullable=False     )` | Vlastník users s povinným FK CASCADE; router navíc srovnává s current_user.id. |
| `identity_id` · `identity_id: Mapped[int] = mapped_column(         Integer, ForeignKey("donation_identity.id", ondelete="CASCADE"), nullable=False     )` | Povinný FK na konkrétní donation_identity s CASCADE; dovoluje přiřadit balíček i ke starší odvolané identitě. |
| `donation_id` · `donation_id: Mapped[uuid.UUID] = mapped_column(         UUID(as_uuid=True), nullable=False, unique=True     )` | Povinné unikátní UUID balíčku, používá se také v názvu souboru. |
| `kind` · `kind: Mapped[str] = mapped_column(String(16), nullable=False)` | Povinný String 16 pro data/revocation; zde bez DB CHECK. API výstup má užší Literal. |
| `status` · `status: Mapped[str] = mapped_column(String(24), nullable=False)` | Povinný String 24 životního stavu; nepředstavuje sám kontrolu existence bajtů na disku. |
| `reason_code` · `reason_code: Mapped[Optional[str]] = mapped_column(String(48), nullable=True)` | Nullable důvod do 48 znaků; odlišuje technickou příčinu od obecného stavu. |
| `trigger` · `trigger: Mapped[Optional[str]] = mapped_column(String(16), nullable=True)` | Nullable zdroj do 16 znaků, např. manual/schedule; neprokazuje samotnou událost odeslání. |
| `package_seq` · `package_seq: Mapped[Optional[int]] = mapped_column(Integer, nullable=True)` | Nullable pořadí datového balíčku pro identitu, odlišné od PK a UUID. |
| `period_from_utc` · `period_from_utc: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Skutečný začátek období pouze na serveru dárce; nullable čas s pásmem. |
| `period_to_utc` · `period_to_utc: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Skutečný konec období na serveru dárce; není posunutý čas pro příjemce. |
| `categories` · `categories: Mapped[Optional[Any]] = mapped_column(JSONB, nullable=True)` | Nullable JSONB snímek kategorií balíčku; samostatně neověřuje allowlist jednotlivých dat. |
| `counts` · `counts: Mapped[Optional[Any]] = mapped_column(JSONB, nullable=True)` | Nullable JSONB počtů; nezjištěné counts nejsou automaticky prázdné nebo nulové. |
| `missing` · `missing: Mapped[Optional[Any]] = mapped_column(JSONB, nullable=True)` | Nullable JSONB chybějících oblastí; odlišuje nedostupnost od úspěšně prázdných výsledků. |
| `size_bytes` · `size_bytes: Mapped[Optional[int]] = mapped_column(BigInteger, nullable=True)` | Nullable BigInteger velikosti hotové zašifrované obálky v bajtech. |
| `uncompressed_bytes` · `uncompressed_bytes: Mapped[Optional[int]] = mapped_column(BigInteger, nullable=True)` | Nullable BigInteger součtu rozbalených obsahů před šifrováním; jiná veličina než size_bytes. |
| `sha256` · `sha256: Mapped[Optional[str]] = mapped_column(String(64), nullable=True)` | Nullable plný hex hash o 64 znacích výsledných bajtů; jeho uložení samo nekontroluje pozdější diskovou integritu. |
| `manifest_sha256` · `manifest_sha256: Mapped[Optional[str]] = mapped_column(String(64), nullable=True)` | Nullable hash o 64 znacích manifestu; odlišný od otisku celé obálky. |
| `preview_sha256` · `preview_sha256: Mapped[Optional[str]] = mapped_column(String(64), nullable=True)` | Nullable hash o 64 znacích náhledu; není hash pacientské identity. |
| `recipients` · `recipients: Mapped[Optional[Any]] = mapped_column(JSONB, nullable=True)` | Nullable JSONB snímek příjemců použitých při sestavení; změna současného katalogu nepřepisuje staré zašifrování. |
| `format_version` · `format_version: Mapped[Optional[str]] = mapped_column(String(16), nullable=True)` | Nullable verze formátu do 16 znaků; není verze backendu, aplikace či textu souhlasu. |
| `file_name` · `file_name: Mapped[Optional[str]] = mapped_column(String(80), nullable=True)` | Nullable basename do 80 znaků pro odchozí soubor; ověřování cesty provádí odchozi helper. |
| `period_shifted` · `period_shifted: Mapped[Optional[Any]] = mapped_column(JSONB, nullable=True)` | Nullable posunuté období určené pro UI a příjemce; neprohazovat se skutečnými period_from/to_utc. |
| `created_at` · `created_at: Mapped[datetime] = mapped_column(         DateTime(timezone=True), server_default=func.now(), nullable=False     )` | Povinný serverový čas vytvoření řádku; může předcházet hotovému souboru. |
| `ready_at` · `ready_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable čas připravenosti po službovém dokončení. |
| `downloaded_at` · `downloaded_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable serverový čas zapsaný před HTTP Response; nepotvrzuje telefonní uložení ani příjem výzkumníkem. |
| `deleted_at` · `deleted_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Nullable značka místního znepřístupnění/smazání; sama nezaručuje odstranění všech externích kopií. |
| `sent_at` · `sent_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True)` | Místní čas zaznamenaného přijetí balíčku schránkou. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-81da3589222b364e). |
| `send_error` · `send_error: Mapped[Optional[str]] = mapped_column(String(48), nullable=True)` | Poslední uložený důvod neúspěšného schránkového odeslání. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-1bfb374e56d226fc). |

<a id="symbol-9e5976cfb1be30d7"></a>

## `DonationServer`

**ID:** `SYMBOL-9e5976cfb1be30d7` · `backend/models/donation.py:124–137` · SHA-256 `d8b0b3be62ac6c30d858b2fb40fb5032be6509fc91cea7b13a6d7e3111eba655`.

```python
class DonationServer(Base):
```

**Účel:** Mapuje trvalý společný identifikátor tohoto serveru pro dobrovolné propojení balíčků domácnosti.

**Vstupy:** Id:int, household_id:str do 32 znaků a created_at:datetime s pásmem; aplikační služba používá řádek id=1.

**Výsledek:** SQLAlchemy model donation_server se třemi datovými sloupci.

**Postup:** PK je id, household_id je nenull varchar 32, created_at má DB now. Náhodný údaj generuje teprve samostatná služba.

**Vedlejší účinky:** Při importu aplikace registruje metadata; samotná deklarace nevytváří řádek ani balíček.

**Chyby a meze:** Není zde CHECK id=1, UNIQUE household_id ani hexový validátor. Stejný server nemusí znamenat skutečnou rodinu; sdílení umožňuje korelaci dat.

**Návaznosti:** Sluzba.household_id, builder se share_household a migrace 0106.

**Čas a souběh:** Callee vytváří řádek lazy s vlastním commitem, může vrátit None po chybě. Downgrade tabulku odstraní; jiný nově vytvořený údaj by změnil budoucí propojení.

### Jednotlivá datová pole

| Pole a současná deklarace | Význam a meze |
|---|---|
| `id` · `id: Mapped[int] = mapped_column(Integer, primary_key=True)` | Primární klíč pomocného serverového řádku. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-1617eb5eeb7ceee9). |
| `household_id` · `household_id: Mapped[str] = mapped_column(String(32), nullable=False)` | Společný náhodný identifikátor serveru pro opt-in propojení. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-cf95469a5a1b0b61). |
| `created_at` · `created_at: Mapped[datetime] = mapped_column(         DateTime(timezone=True), server_default=func.now(), nullable=False     )` | DB čas vytvoření řádku společného identifikátoru. [Osm podrobných kontraktů](darovani-dat-schranka-pole.md#field-f9s-5121da3bbb9cf63b). |

## Konstanty, indexové a validační vazby

| Zdroj a vlastník | Jméno | Význam |
|---|---|---|
| `backend/models/donation.py:34 / module` | `IDENTITY_ACTIVE` | Jméno aktivního stavu identity; samo nezajišťuje oprávnění. |
| `backend/models/donation.py:35 / module` | `IDENTITY_REVOKED` | Jméno odvolaného stavu; doručení odvolání je zvlášť. |
| `backend/models/donation.py:37 / module` | `PKG_BUILDING` | Sestavovaný lokální záznam, nikoli hotové bajty. |
| `backend/models/donation.py:38 / module` | `PKG_READY` | Připravený balíček před případným odesláním. |
| `backend/models/donation.py:39 / module` | `PKG_FAILED` | Neúspěšná stavba s odděleným důvodem. |
| `backend/models/donation.py:40 / module` | `PKG_DELETED` | Lokální znepřístupnění, nikoli vzdálené odvolání. |
| `backend/models/donation.py:41 / module` | `PKG_DELETED_REVOKED` | Znepřístupnění spojené s odvoláním; stav neprokazuje výmaz výzkumné DB. |
| `backend/models/donation.py:43 / module` | `PKG_SENT` | Evidence přijetí schránkou; pokus o lokální smazání může selhat. |
| `backend/models/donation.py:45 / module` | `KIND_DATA` | Datový druh balíčku, odlišný od stavu. |
| `backend/models/donation.py:46 / module` | `KIND_REVOCATION` | Druh odvolací zprávy se samostatným doručením. |
| `backend/models/donation.py:50 / DonationIdentity` | `__tablename__` | Název tabulky v SQLAlchemy metadatech; sám tabulku nevytváří. |
| `backend/models/donation.py:51 / DonationIdentity` | `__table_args__` | Index metadat: partial unique aktivní identity podle user_id; nejde o zámek celého zapnutí. |
| `backend/models/donation.py:92 / DonationSettings` | `__tablename__` | Název tabulky v SQLAlchemy metadatech; sám tabulku nevytváří. |
| `backend/models/donation.py:130 / DonationServer` | `__tablename__` | Název tabulky v SQLAlchemy metadatech; sám tabulku nevytváří. |
| `backend/models/donation.py:140 / DonationPackage` | `__tablename__` | Název tabulky v SQLAlchemy metadatech; sám tabulku nevytváří. |
| `backend/models/donation.py:141 / DonationPackage` | `__table_args__` | Index user_id/created_at pro výpis balíčků; nezaručuje jediný building ani pořadí souběžného send. |
