# Odeslání do schránky a dokumentové podklady: úplná reference

[Reference](../README.md) · [Datové balíčky](../../technika/darovani-dat-balicky.md) · [Přenos a částečné výsledky](../../technika/darovani-schrankou.md) · [Darování pro uživatele](../../uzivatel/darovani-dat.md)

Dvacet jedna vlastních deklarací ze dvou celých zdrojů; `_over_prijemce` přibyla v RUN9 (`e93022954`). Polohy v `donation_schranka.py` odpovídají HEAD `c23642ff8`, který je pro tento soubor shodný s backendem 1.55.0 (`ca77f873d`) i s backendem 1.55.1 (`d240ba394`, nasazen 12. 11. 2026). Polohy v `dokumenty.py` odpovídají `f3c66a4dc` (na HEAD `087d726fa` beze změny): RUN10 (13. 11. 2026) rozšířil jen docstring modulu o řádek, proto jsou všechny definice o řádek níž. Docstring na `f3c66a4dc` říká, že stav `draft` je technické označení „zatím neschváleno advokátem“ a aplikace pruh NÁVRH neukazuje. Commit `7507213ed` (backend 1.56.7, nasazen 2. 12. 2026) docstring přepsal a prodloužil o dva řádky: dodávané texty mají stav `approved` (texty i verze `0.3.0-2026-11-13` beze změny) a `draft` zůstává povolený stav. Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026). Kód `dokumenty.py` se nezměnil, definice jsou na této revizi jen o dva řádky níž, než uvádějí polohy na této stránce. Nový kód odesílání je samostatný od výroby balíčku a od přijímací služby. Tento popis dokládá připnutý zdrojový stav; sám nepotvrzuje nasazení nebo doručení.

Na úrovni modulu `donation_schranka.py` se při importu navíc volá [ztlum_http_knihovny](logovani-a-redakce.md#symbol-24d297e68e961263). Zkusí nastavit konkrétní loggery httpx/httpcore na WARNING i při vstupu bez setup_logging. Nerediguje URL a samo nic neodesílá. Tento úzký importní doplněk neznamená nové ověření ostatních 17 těl odesílací služby.

<a id="symbol-49f409a2141ca5bd"></a>

## `OdeslaniChyba`

**ID:** SYMBOL-49f409a2141ca5bd. **Zdroj:** `backend/services/donation_schranka.py:86–100`.

```python
class OdeslaniChyba(Exception):
```

**Účel:** Přenese řízené odmítnutí odeslání mezi službou a API vrstvou.

**Vstupy:** HTTP status, veřejný reason_code, zpráva a volitelný kód přijímací schránky.

**Výstup:** Vlastní Exception se čtyřmi atributy a odvozeným kod_pro_zapis.

**Postup a větve:** Konstruktor nastaví Exception argument na reason_code; property připraví databázový kód.

**Vedlejší účinky:** Sama neprovede HTTP odpověď, rollback ani zápis.

**Chyby a hranice:** Neznamená obecné zachycení každé Python výjimky; ostatní chyby řeší outer router nebo automat.

**Volající a souvislosti:** _nahraj, preflight odesli_balicek/odesli_odvolani a API catch větve.

**Životní cyklus:** Objekt vzniká pro jednotlivý neúspěšný pokus a může se dále vyhodit volajícímu.

<a id="symbol-a79ea765373a8cc4"></a>

## `OdeslaniChyba.__init__`

**ID:** SYMBOL-a79ea765373a8cc4. **Zdroj:** `backend/services/donation_schranka.py:89–93`.

```python
def __init__(self, status: int, reason_code: str, message: str, kod_schranky: Optional[str]=None):
```

**Účel:** Uloží podklady řízené chyby odeslání.

**Vstupy:** self; int status; řetězce reason_code a message; Optional kod_schranky výchozí None.

**Výstup:** Inicializovaná OdeslaniChyba; standardní __init__ vrací None.

**Postup a větve:** super().__init__(reason_code), potom přiřazení status/reason_code/message a kod_schranky.

**Vedlejší účinky:** Mění jen atributy nového chybového objektu.

**Chyby a hranice:** Nevynucuje číselný HTTP rozsah, whitelist zprávy nebo maximální délku; typy jsou anotace.

**Volající a souvislosti:** Všechna explicitní raise OdeslaniChyba v modulu.

**Životní cyklus:** Není to výjimkový handler; nezapisuje send_error při konstrukci.

<a id="symbol-835626f7548cf6ff"></a>

## `OdeslaniChyba.kod_pro_zapis`

**ID:** SYMBOL-835626f7548cf6ff. **Zdroj:** `backend/services/donation_schranka.py:96–100`.

```python
@property
def kod_pro_zapis(self) -> str:
```

**Účel:** Připraví kód neúspěchu pro send_error.

**Vstupy:** self.reason_code a nullable self.kod_schranky.

**Výstup:** String; při truthy kódu schránky reason_code:kod_schranky oříznutý na 48 znaků.

**Postup a větve:** Podmíněná konkatenace a slice; bez kódu schránky vrátí samotný reason_code.

**Vedlejší účinky:** Bez zápisu do DB, síťové aktivity nebo změny výjimky.

**Chyby a hranice:** Samotná větev bez suffixu netrimuje délku; _zapis_chybu ořízne ukládanou hodnotu znovu.

**Volající a souvislosti:** Catch odesli_balicek a odesli_odvolani před _zapis_chybu.

**Životní cyklus:** @property se počítá jako jedna původní definice, nikoli další pole či callback.

<a id="symbol-61fe6c10b800eb0e"></a>

## `_ted`

**ID:** SYMBOL-61fe6c10b800eb0e. **Zdroj:** `backend/services/donation_schranka.py:103–104`.

```python
def _ted() -> datetime:
```

**Účel:** Dodá čas úspěšného odeslání nebo místního označení výmazu.

**Vstupy:** Bez argumentu; systémové hodiny procesu.

**Výstup:** Timezone-aware datetime nyní v UTC.

**Postup a větve:** datetime.now(timezone.utc).

**Vedlejší účinky:** Jen čtení hodin; nenastavuje čas zařízení.

**Chyby a hranice:** Neověřuje správnost hodin a není časem měření ani potvrzením převzetí výzkumníkem.

**Volající a souvislosti:** Úspěšné datové odeslání, mazání odvolaných balíčků a upload odvolání.

**Životní cyklus:** Hodnota se zachytí v příslušném kroku po síti, ne už při zařazení do fronty.

<a id="symbol-4300117edd43fd1a"></a>

## `klic_objektu`

**ID:** SYMBOL-4300117edd43fd1a. **Zdroj:** `backend/services/donation_schranka.py:109–112`.

```python
def klic_objektu(hmac_key: bytes, donation_id: str) -> str:
```

**Účel:** Odvodí neprůhledný klíč objektu pro jeden balíček.

**Vstupy:** bytes hmac_key identity a str donation_id bez vlastní validace UUID.

**Výstup:** 32 malých hex znaků, tedy reprezentace prvních 128 bitů HMAC digestu.

**Postup a větve:** HMAC-SHA256 nad UTF-8 gb-drop-key: následovaným donation_id; hexdigest[:32].

**Vedlejší účinky:** Nevytváří objekt ve schránce, neukládá ani neloguje klíč.

**Chyby a hranice:** Samo neposuzuje entropii klíče, autentizaci volajícího nebo anonymitu celého protokolu.

**Volající a souvislosti:** Datové odeslání, revokační upload a odvození mazání dříve odeslaných dat.

**Životní cyklus:** Stejný klíč identity a stejné donation_id dají stejný objektový klíč pro idempotentní pokus.

<a id="symbol-63a888bd6e8a402c"></a>

## `mazaci_token`

**ID:** SYMBOL-63a888bd6e8a402c. **Zdroj:** `backend/services/donation_schranka.py:115–118`.

```python
def mazaci_token(hmac_key: bytes, donation_id: str) -> str:
```

**Účel:** Odvodí schopnost požádat o smazání datového objektu.

**Vstupy:** bytes hmac_key a str donation_id.

**Výstup:** 64 malých hex znaků celého HMAC-SHA256.

**Postup a větve:** Použije oddělený textový prefix gb-drop-delete:, UTF-8 a stejný standardní HMAC.

**Vedlejší účinky:** Jen vrátí tajný derivát volajícímu; funkce jej nepersistuje.

**Chyby a hranice:** Znalost tokenu je citlivá; rozdílný prefix sám není důkaz bezpečnosti celé implementace.

**Volající a souvislosti:** otisk_tokenu při uploadu dat a _smaz_ve_schrance při odvolání.

**Životní cyklus:** Při smazání se znovu odvodí ze zachovaného tajemství identity, nečte se z databázového sloupce tokenu.

<a id="symbol-a1c51c54ab443a3f"></a>

## `otisk_tokenu`

**ID:** SYMBOL-a1c51c54ab443a3f. **Zdroj:** `backend/services/donation_schranka.py:121–124`.

```python
def otisk_tokenu(token: str) -> str:
```

**Účel:** Vytvoří otisk mazacího tokenu pro metadata uploadu.

**Vstupy:** Str token, v běžné cestě hex řetězec mazaci_token.

**Výstup:** 64 hex znaků SHA-256 nad UTF-8 textem token.lower().

**Postup a větve:** Nejprve lower, potom encode UTF-8, hashlib.sha256 a hexdigest.

**Vedlejší účinky:** Nevyšle token ani otisk; volající přidá pouze otisk do upload headeru.

**Chyby a hranice:** Nejde o hash syrových 32 bytů HMAC ani o validátor libovolného tokenového formátu.

**Volající a souvislosti:** odesli_balicek před _nahraj; přijímací služba porovnává stejnou textovou konvenci.

**Životní cyklus:** Skutečný token se předává až v samostatném mazacím požadavku, ne v počátečním PUT dat.

<a id="symbol-f300fd53ad6525e8"></a>

## `_klient`

**ID:** SYMBOL-f300fd53ad6525e8. **Zdroj:** `backend/services/donation_schranka.py:129–132`.

```python
def _klient() -> httpx.AsyncClient:
```

**Účel:** Vytvoří krátce žijícího HTTPX klienta pro jednu síťovou operaci.

**Vstupy:** settings.donation_dropbox_timeout_s a privátní test seam _transport.

**Výstup:** httpx.AsyncClient s numerickým timeoutem, follow_redirects=False a user-agent GlucoBite-donation.

**Postup a větve:** Převede timeout přes float a předá konstruktoru klienta spolu s případným transportem.

**Vedlejší účinky:** Alokuje klienta; vlastní síť začíná až v async with a PUT/DELETE.

**Chyby a hranice:** Konstrukce/konverze může selhat; numerický HTTPX timeout není jeden celkový wall-clock deadline.

**Volající a souvislosti:** _nahraj a _smaz_ve_schrance; každý klient je uzavřen async with.

**Životní cyklus:** Defaultní _transport=None je produkční cesta; při dokumentaci nebyl klient ani test transport spuštěn.

<a id="symbol-e6da1385cec9e8f4"></a>

## `_kod_odpovedi`

**ID:** SYMBOL-e6da1385cec9e8f4. **Zdroj:** `backend/services/donation_schranka.py:135–143`.

```python
def _kod_odpovedi(r: httpx.Response) -> str:
```

**Účel:** Získá krátký kód odmítnutí z odpovědi přijímací schránky.

**Vstupy:** httpx.Response se statusem a případným JSON error.code.

**Výstup:** Přijatý String kód při regex.match, jinak server_error pro >=500 nebo http_N.

**Postup a větve:** Try JSON indexování; String a _KOD_SCHRANKY.match; výjimka/neshoda přejde na statusový fallback.

**Vedlejší účinky:** Jen čtení již přijaté odpovědi, bez nového požadavku nebo logu jejího těla.

**Chyby a hranice:** Není validací celého JSON, integrity balíčku nebo všech povolených příčin. Používá match s přesným uloženým regexem, nikoli obecnou sanitizaci zpráv.

**Volající a souvislosti:** _nahraj při každé odpovědi jiné než 201.

**Životní cyklus:** Výsledek rozhoduje zvláštní úspěch 409/exists a suffix send_error pro další retry výběr.

<a id="symbol-ad6494a402de75d6"></a>

## `_nahraj`

**ID:** SYMBOL-ad6494a402de75d6. **Zdroj:** `backend/services/donation_schranka.py:146–164`.

```python
async def _nahraj(cesta: str, data: bytes, headers: dict[str, str]) -> None:
```

**Účel:** Odešle zadané šifrované bytes do zvolené schránkové cesty.

**Vstupy:** Str cesta začínající příslušným /v1 prefixem, bytes data a hlavičky od volajícího.

**Výstup:** None pro 201 nebo 409 s kódem exists; jinak řízená OdeslaniChyba.

**Postup a větve:** Získá základ URL, otevře klienta, provede PUT octet-stream; po síti vyhodnotí status a _kod_odpovedi.

**Vedlejší účinky:** Vnější HTTP PUT; neprovádí vlastní DB commit ani lokální výmaz.

**Chyby a hranice:** Nenastavená URL→409; HTTPError→502 unreachable; jiné HTTP statusy→502 rejected. InvalidURL a další výjimky mimo HTTPError mohou dojít outer handleru.

**Volající a souvislosti:** odesli_balicek pro /v1/drop a odesli_odvolani pro /v1/revoke.

**Životní cyklus:** Přijetí exists spoléhá na deterministický klíč; funkce neporovná uložený obsah, hash těla ani převzetí výzkumníkem.

<a id="symbol-9d851a6c2b388e93"></a>

## `_smaz_ve_schrance`

**ID:** SYMBOL-9d851a6c2b388e93. **Zdroj:** `backend/services/donation_schranka.py:167–182`.

```python
async def _smaz_ve_schrance(klic: str, token: str) -> str:
```

**Účel:** Zkusí smazat jeden dosud uložený datový objekt přijímací schránky.

**Vstupy:** Objektový klic a skutečný mazací token; konfigurovaný základ URL.

**Výstup:** String deleted pro 204, not_found pro 404, failed pro jiné odpovědi/nedostupnou URL/HTTPError.

**Postup a větve:** DELETE /v1/drop/{klic} s x-gb-delete-token přes krátký klientský kontext.

**Vedlejší účinky:** Vnější mazací požadavek bez místní DB změny.

**Chyby a hranice:** Odpověď HTTP 404 zde helper interpretuje jako not_found; nejde o nezávislou kontrolu fyzické absence objektu nebo smazání dříve vyzvednuté výzkumné kopie. Ostatní ne-HTTPError výjimky zde nemají obecný catch.

**Volající a souvislosti:** odesli_odvolani pro sent data neaktivních identit.

**Životní cyklus:** Výsledek se počítá zvlášť a teprve některé větve později změní stav řádku DonationPackage.

<a id="symbol-d689fa275c350202"></a>

## `_over_prijemce`

**ID:** SYMBOL-d689fa275c350202. **Zdroj:** `backend/services/donation_schranka.py:187–204`.

```python
def _over_prijemce() -> None:
```

**Účel:** Fail-closed kontrola: bez platného veřejného klíče příjemce se do schránky nic neodešle.

**Vstupy:** Žádné parametry; čte K.dostupnost_serveru() (flag, příjemci, šifrovací knihovna).

**Výstup:** None, nebo výjimka OdeslaniChyba 409 s reason_code.

**Postup a větve:** Zavolá dostupnost_serveru; není-li dostupné, vyhodí OdeslaniChyba(409, reason_code, „Na serveru chybí platný veřejný klíč příjemce darovaných dat — nic se neodesílá.“). Kódy jsou no_recipients, recipients_invalid nebo encryption_unavailable (případně server_disabled či nevime podle dostupnosti).

**Vedlejší účinky:** Žádné vlastní; dostupnost_serveru čte soubor příjemců nebo DONATION_RECIPIENTS a zjišťuje knihovnu pyrage.

**Chyby a hranice:** Nevolá HTTP ani databázi. Ruční odesli_odvolani ji záměrně nevolá, aby smazání dřív odeslaných dat dárce šlo i bez klíče.

**Volající a souvislosti:** odesli_balicek (před čtením nastavení dárce) a odesli_cekajici (před otevřením session).

**Životní cyklus:** Vyhodnocuje se při každém volání; změna souboru příjemců se projeví bez restartu, změna nastavení Settings až novou instancí.

**Dostupnost:** Ve zdroji backendu 1.55.0 (`ca77f873d`) i backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026); soubor je shodný. Backend 1.54.2 a starší tuto kontrolu nemají. Zapnutí darování v produkci dokládají jen changelogy 1.55.0 a 1.55.1; `.env` nebyl čten.

<a id="symbol-920207d582d002ea"></a>

## `_tajemstvi`

**ID:** SYMBOL-920207d582d002ea. **Zdroj:** `backend/services/donation_schranka.py:209–217`.

```python
async def _tajemstvi(db: AsyncSession, p: DonationPackage):
```

**Účel:** Vyhledá identitu příslušnou balíčku a rozšifruje její tajemství.

**Vstupy:** AsyncSession db a DonationPackage p s identity_id.

**Výstup:** Dvojice identity a rozšifrovaného tajemství z existujícího helperu.

**Postup a větve:** db.get podle identity_id; při absenci řízené revoked odmítnutí; jinak rozsifruj(secret_enc).

**Vedlejší účinky:** Čtení ORM a práce s tajemstvím v paměti; žádné nové síťové odeslání.

**Chyby a hranice:** TajemstviNecitelne mapuje na řízený identity_secret_unreadable; ostatní DB/crypto chyby nepokrývá tímto catch. Aktivitu identity posuzuje až caller.

**Volající a souvislosti:** odesli_balicek po souhlasových preflight podmínkách.

**Životní cyklus:** Identita je pro daný pokus zachycena před síťovým čekáním; tato funkce nemá vlastní následnou revalidaci.

<a id="symbol-08735e331a57a5e5"></a>

## `_zapis_chybu`

**ID:** SYMBOL-08735e331a57a5e5. **Zdroj:** `backend/services/donation_schranka.py:220–229`.

```python
async def _zapis_chybu(db: AsyncSession, package_id: int, kod: str) -> None:
```

**Účel:** Pokusí se uchovat krátký důvod selhání v samostatném DB kroku.

**Vstupy:** AsyncSession db, int package_id a str kod.

**Výstup:** None; při úspěchu p.send_error obsahuje nejvýše 48 znaků.

**Postup a větve:** Rollback, opakované get balíčku, případné přiřazení kod[:48], commit; outer Exception catch jen zaloguje typ.

**Vedlejší účinky:** Rollback/commit mohou ovlivnit rozpracovanou session a databázový chybový sloupec.

**Chyby a hranice:** Absence řádku přesto vede k commit bez zápisu; chyba samotného markování se pohltí. Nelze tvrdit, že důvod je vždy uložen.

**Volající a souvislosti:** Příliš velký datový balíček a řízené selhání PUT dat/odvolání.

**Životní cyklus:** Není obecná kompenzace již proběhlého HTTP nebo dřívějšího commitu jiných kroků.

<a id="symbol-c953653f657f40e6"></a>

## `odesli_balicek`

**ID:** SYMBOL-c953653f657f40e6. **Zdroj:** `backend/services/donation_schranka.py:232–289`.

```python
async def odesli_balicek(db: AsyncSession, user_id: int, package_id: int) -> dict:
```

**Účel:** Odešle vlastní připravený datový balíček a zaznamená přijetí schránkou.

**Vstupy:** db, autentizovaný user_id a package_id; nastavení, souhlas, identita, lokální šifrovaný soubor a limit bytes.

**Výstup:** Dict status sent nebo already_sent se sent_at; podle větve řízená chyba.

**Postup a větve:** Ověří vlastnictví; already_sent vrací hned. Jinak vyžaduje data/ready/file, schránku a flag; pak _over_prijemce (bez platného veřejného klíče příjemce 409 no_recipients / recipients_invalid / encryption_unavailable). Dál enabled, souhlas, aktivní identitu a soubor≤max. Odvodí klíč/otisk, commitne, pak PUT; po úspěchu označí sent, commitne a zkusí dva lokální výmazy.

**Vedlejší účinky:** DB čtení/commity, síťový upload, místní soubor/preview smazání a provozní log user_id/package_id/size.

**Chyby a hranice:** Překročení max zkusí uložit package_too_large; řízená PUT chyba zkusí uložit send_error. _zapis_chybu může vlastní chybu pohltit, takže úspěch zápisu není zaručen. Po síti není nová kontrola souhlasu/identity/statusu, delete bool se ignoruje a další výjimky řeší outer router/automat. Kontrola příjemců běží až po načtení balíčku (db.get), ale před čtením nastavení dárce, souhlasu, identity a před jakýmkoli HTTP.

**Volající a souvislosti:** Autentizovaný send_package po ownership/rate gate a odesli_cekajici.

**Životní cyklus:** already_sent není nový upload. Sent potvrzuje tuto schránkovou odpověď, nikoli downstream převzetí, úplný lokální výmaz nebo atomický souběh s odvoláním.

<a id="symbol-c4d3d4e1e0c84e56"></a>

## `_posledni_odvolana_identita`

**ID:** SYMBOL-c4d3d4e1e0c84e56. **Zdroj:** `backend/services/donation_schranka.py:294–299`.

```python
async def _posledni_odvolana_identita(db: AsyncSession, user_id: int) -> Optional[DonationIdentity]:
```

**Účel:** Vybere nejnovější neaktivní identitu pro dodatečnou revokační zprávu.

**Vstupy:** AsyncSession db a user_id.

**Výstup:** Optional DonationIdentity podle revoked_at DESC NULLS LAST a potom id DESC.

**Postup a větve:** Filtr user_id a state != active; limit 1, scalar_one_or_none.

**Vedlejší účinky:** Pouze DB SELECT bez změny identity.

**Chyby a hranice:** Neaktivní zahrnuje všechny jiné stavy, nejen jeden přesný revoked enum; chyby DB se zde nechytají.

**Volající a souvislosti:** odesli_odvolani jen pokud dosud nenašlo vhodný ready/sent revokační balíček.

**Životní cyklus:** Výběr identity a výběr již existující revokační zprávy jsou dvě různé cesty a množiny.

<a id="symbol-c5e89ee93b8e518f"></a>

## `odesli_odvolani`

**ID:** SYMBOL-c5e89ee93b8e518f. **Zdroj:** `backend/services/donation_schranka.py:302–405`.

```python
async def odesli_odvolani(db: AsyncSession, user_id: int) -> dict:
```

**Účel:** Předá odvolání a zkusí odstranit dosud nevyzvednuté datové objekty.

**Vstupy:** db a user_id; schránka, existující nebo nově vytvořená revokační zpráva a tajemství neaktivních identit.

**Výstup:** Dict revocation, reason_code_if_null, drops_deleted/not_found/failed; případně OdeslaniChyba.

**Postup a větve:** Vyžaduje schránku a žádnou aktivní identitu; vybere poslední ready/sent revocation nebo ji zkusí vytvořit. Nejdřív zkusí smazat všechny datové balíčky ve stavu sent neaktivních identit a commitne hotové. Pak řeší null/already_sent nebo čte revocation a PUT /v1/revoke bez otisku mazacího tokenu; označí sent a zkusí lokální výmaz.

**Vedlejší účinky:** Několik DB commitů, síťové DELETE a případný PUT, lokální výmaz odvolacího souboru a provozní log.

**Chyby a hranice:** Může fungovat při globálním flagu false, ne při chybějící schránce/aktivní identitě. Částečné mazání zůstává i když pozdější PUT selže; null/missingsecret/file mají vlastní důvody. Nepotvrzuje výmaz převzatých výzkumných kopií.

**Volající a souvislosti:** Ruční send_revocation a automatická část odesli_cekajici.

**Životní cyklus:** Mazací pokusy předcházejí i already_sent návratu. Existující revocation se vybírá napříč uživatelem, mazání napříč neaktivními identitami; nejde o jednu atomickou transakci všech kopií. Po SELECT seznamu není před jednotlivými DELETE výslovný commit/rollback; commit před PUT se nesmí zobecnit na tuto mazací fázi.

<a id="symbol-4e556c9e73b09b1a"></a>

## `odesli_cekajici`

**ID:** SYMBOL-4e556c9e73b09b1a. **Zdroj:** `backend/services/donation_schranka.py:410–468`.

```python
async def odesli_cekajici(session_factory: Callable, limit: int=MAX_ODESLANI_ZA_TIK) -> int:
```

**Účel:** Vybere a zkusí odeslat čekající datové a odvolací balíčky.

**Vstupy:** Callable session_factory a int limit výchozí MAX_ODESLANI_ZA_TIK=3.

**Výstup:** Int čítače úspěšných návratů dat a nově sent odvolání.

**Postup a větve:** Při vypnutém flagu/neconfig vrátí 0 před DB. Pak _over_prijemce: bez platného veřejného klíče zaloguje donation_dropbox.auto_skip_server s reason_code a vrátí 0 bez DB i HTTP. Jinak v session vybere až limit datové balíčky zapnutých dárců ve stavu ready bez sent_at a zvlášť limit odvolací balíčky ve stavu ready bez sent_at s povoleným send_error; rollbackne výběr, pak každou akci provede v nové session; revocation UID deduplikuje.

**Vedlejší účinky:** DB SELECT/rollback a jednotlivé send operace s vlastními commity/sítí/logy.

**Chyby a hranice:** Chyba výběru→0, chyba jednotlivé akce→log a pokračování. Retry jen null/unreachable/quota_exceeded/server_error. Limit je pro dvě sady zvlášť, není univerzální celkový strop 3. Bez platného příjemce automat vynechá i čekající odvolací zprávy; ruční odvolání (odesli_odvolani) kontrolu příjemců nedělá.

**Volající a souvislosti:** jeden_tik donation_export_monitor po výrobě due balíčků.

**Životní cyklus:** Datový úspěch se počítá i při already_sent, odvolání jen při status sent. Čítač není nezávisle ověřený počet nově uložených či převzatých objektů.

<a id="symbol-e738ea12e0a98949"></a>

## `normalizuj_jazyk`

**ID:** SYMBOL-e738ea12e0a98949. **Zdroj:** `backend/services/donation/dokumenty.py:28–30`.

```python
def normalizuj_jazyk(lang: Optional[str]) -> str:
```

**Účel:** Normalizuje jazyk požadavku na jeden podporovaný základ.

**Vstupy:** Optional str lang; běžný router omezuje délku vstupního řetězce na 16.

**Výstup:** cs, en nebo sk; unsupported/prázdno/None dávají cs.

**Postup a větve:** Trim, lower, underscore→hyphen, první jazykový subtag, pak členství JAZYKY.

**Vedlejší účinky:** Žádný souborový nebo síťový přístup.

**Chyby a hranice:** Nepřijímá libovolný objekt bez str metod; není to obecný runtime typový validátor ani kontrola právního stavu textu.

**Volající a souvislosti:** dokumenty před vytvořením názvu bezpečně vybraného jazykového souboru.

**Životní cyklus:** Například EN_us se mapuje na en; nepodporovaný jazyk se nezkouší jako libovolná cesta.

<a id="symbol-f3a8ab29b6c7dadb"></a>

## `_nacti`

**ID:** SYMBOL-f3a8ab29b6c7dadb. **Zdroj:** `backend/services/donation/dokumenty.py:33–56`.

```python
def _nacti(cesta: Path) -> Optional[dict]:
```

**Účel:** Načte a strukturálně ověří jeden soubor dokumentových textů.

**Vstupy:** Path cesta na veřejný projektový JSON dokumentů.

**Výstup:** Omezený dict status/version/documents nebo None.

**Postup a větve:** json.loads UTF8; vyžaduje dict, stav draft nebo approved, neprázdnou řetězcovou version a neprázdný seznam. Každý doc musí mít řetězce id, title a body_markdown, které po trim nejsou prázdné; id musí být přesně jedinečná; vrátí jen tato pole.

**Vedlejší účinky:** Čtení souboru; při výjimce loguje jen název typu chyby.

**Chyby a hranice:** Chybná struktura vrací None bez logované výjimky. Version se netrimuje, validované řetězce dokumentů se vracejí původní; approved není externí právní ověření.

**Volající a souvislosti:** dokumenty pro requested a případný český fallback.

**Životní cyklus:** Neprovádí Markdown sanitizaci, šifrování nebo HTTP; zobrazení přebírá mobilní dokumentová stránka.

<a id="symbol-c870f8a4e701e1e7"></a>

## `_dosad`

**ID:** SYMBOL-c870f8a4e701e1e7. **Zdroj:** `backend/services/donation/dokumenty.py:81–88`.

```python
def _dosad(data: dict, jazyk: str) -> dict:
```

**Účel:** Dosadí do dokumentů darování jméno a kontakt správce darovaných dat z konfigurace serveru.

**Vstupy:** `data` ve tvaru z `_nacti` (status, version a seznam documents s id, title a body_markdown) a `jazyk`, tedy jazyk skutečně použitého souboru (cs, en nebo sk).

**Výstup:** Nový dict se stejnými klíči. Seznam documents tvoří kopie dokumentů, v jejichž body_markdown jsou zástupné značky `{spravce_email}` a `{spravce}` nahrazeny.

**Postup a větve:** Zavolá [`spravce_z_konfigurace(jazyk)`](zivotni-cyklus.md#symbol-4411d2d601614b40), který vrátí oříznuté DONATION_CONTROLLER_NAME a DONATION_CONTROLLER_EMAIL, nebo větu „nenastaveno“ v daném jazyce. V každém body_markdown nahradí nejprve všechny výskyty značky e-mailu a potom všechny výskyty značky jména. Ostatní pole dokumentu i výsledku zůstávají.

**Vedlejší účinky:** Vstup nemění, pracuje s mělkými kopiemi. Čte jen již vytvořené Settings, bez souboru, DB a sítě.

**Chyby a hranice:** Spoléhá na tvar ověřený v `_nacti`; bez documents nebo body_markdown by skončila výjimkou KeyError, `dokumenty` ji ale volá až po úspěšném `_nacti`. Nenastavený správce není chyba, text řekne „nenastaveno“. Kdyby dosazený e-mail obsahoval značku jména, druhý krok ji nahradí také.

**Volající a souvislosti:** [`dokumenty`](#symbol-d46e8fdc7310778f) pro první validní soubor, požadovaný nebo český fallback, s jazykem tohoto souboru.

**Životní cyklus:** Dosazení proběhne při každém volání. Změna proměnných prostředí se projeví až v nové instanci Settings. Dosazený údaj nedokládá schválení textu ani totožnost správce.

<a id="symbol-d46e8fdc7310778f"></a>

## `dokumenty`

**ID:** SYMBOL-d46e8fdc7310778f. **Zdroj:** `backend/services/donation/dokumenty.py:91–103`.

```python
def dokumenty(lang: Optional[str], slozka: Optional[Path]=None) -> dict:
```

**Účel:** Vrátí dokumenty darování s řízeným jazykovým fallbackem.

**Vstupy:** Optional lang a testovací override Path slozka, jinak SLOZKA_TEXTU.

**Výstup:** Validní obsah s lang/reason_code=None; nebo unavailable, version=None, documents=[], reason=documents_unavailable.

**Postup a větve:** Znormalizuje jazyk; v zachovaném pořadí unique(requested, cs) zkouší existující jazykový soubor a _nacti. První validní obsah vrátí s dosazenými údaji správce (`_dosad`: v `body_markdown` každého dokumentu nahradí zástupné značky e-mailu a jména správce hodnotami `spravce_z_konfigurace(jazyk)`), jinak unavailable s požadovaným normalizovaným jazykem.

**Vedlejší účinky:** Místní čtení nejvýše dvou jazykových souborů, bez DB a sítě.

**Chyby a hranice:** Vadný/neexistující jazyk může použít cs. Není zde jeden obecný catch kolem všech kroků; validace/čtecí výjimky uvnitř _nacti jsou samostatná vrstva.

**Volající a souvislosti:** Autentizovaný GET /api/v1/donation/documents i při vypnutém darování.

**Životní cyklus:** Stav a verze popisují vrácený textový podklad; nedokládají aktuální souhlas účtu, úspěšný export ani schválení konkrétního právníka.

## Konstanty a sekundární pole

- `R_DROPBOX_NOT_CONFIGURED` (reason_code string) — Chybí přijatelný základ URL. Zdroj `backend/services/donation_schranka.py:56`; FIELD-DONATION-SEND-01.
- `R_DONATION_DISABLED` (reason_code string) — Globální vypnutí datového darování v send preflight. Zdroj `backend/services/donation_schranka.py:57`; FIELD-DONATION-SEND-02.
- `R_PACKAGE_NOT_READY` (reason_code string) — Chybějící/vlastnictvím nepřijatelný nebo nepřipravený balíček podle konkrétní status větve. Zdroj `backend/services/donation_schranka.py:58`; FIELD-DONATION-SEND-03.
- `R_PACKAGE_TOO_LARGE` (reason_code string) — Překročen konfigurovaný byte limit odeslání. Zdroj `backend/services/donation_schranka.py:59`; FIELD-DONATION-SEND-04.
- `R_DROPBOX_UNREACHABLE` (reason_code string) — HTTPError během síťového pokusu. Zdroj `backend/services/donation_schranka.py:60`; FIELD-DONATION-SEND-05.
- `R_DROPBOX_REJECTED` (reason_code string) — Odmítnutý status přijímací schránky, případně se suffixem jejího kódu. Zdroj `backend/services/donation_schranka.py:61`; FIELD-DONATION-SEND-06.
- `R_NOT_REVOKED` (reason_code string) — Aktivní identita brání ručnímu revokačnímu sendu. Zdroj `backend/services/donation_schranka.py:62`; FIELD-DONATION-SEND-07.
- `SEND_REASON_CODES` (tuple[str]) — Sedm místních kódů odesílání vedle kódů konfigurace; nejde o kompletní samostatný seznam všech příčin. Zdroj `backend/services/donation_schranka.py:67`; FIELD-DONATION-SEND-08.
- `OPAKOVATELNE` (tuple[str]) — Automat zkouší znovu jen unreachable, rejected:quota_exceeded a rejected:server_error; ostatní send_error při výběru přeskočí. Zdroj `backend/services/donation_schranka.py:74`; FIELD-DONATION-SEND-09.
- `MAX_ODESLANI_ZA_TIK` (row count) — Výchozí 3 položky pro každý ze dvou SELECT limitů, nikoli celkově 3 HTTP volání; parametr funkce může být jiný. Zdroj `backend/services/donation_schranka.py:77`; FIELD-DONATION-SEND-10.
- `_transport` (Optional HTTPX transport) — Výchozí None; testovací vstup pro vložení transportu. Při této dokumentaci nebyl použit skutečný ani falešný transport. Zdroj `backend/services/donation_schranka.py:80`; FIELD-DONATION-SEND-11.
- `_KOD_SCHRANKY` (compiled regex) — Regex ^[a-z_]{1,31}$ používaný přes match; není obecnou validací celého serverového protokolu. Zdroj `backend/services/donation_schranka.py:83`; FIELD-DONATION-SEND-12.
- `logger` (logger reference) — Provozní logger; zprávy mohou mít user_id/package_id, důvody a typy výjimek, nikoli deklarovaný neomezený privacy proof. Zdroj `backend/services/donation_schranka.py:51`; FIELD-DONATION-SEND-13.
- `OdeslaniChyba.status` (instance attribute) — HTTP status navržený řízenou chybou; odpověď vytváří až router. Zdroj `backend/services/donation_schranka.py:92`; FIELD-DONATION-SEND-14.
- `OdeslaniChyba.reason_code` (instance attribute) — Krátký základní kód, který je současně argumentem Exception.args. Zdroj `backend/services/donation_schranka.py:92`; FIELD-DONATION-SEND-15.
- `OdeslaniChyba.message` (instance attribute) — Lidská zpráva předaná routeru; není to samotné str(exception). Zdroj `backend/services/donation_schranka.py:92`; FIELD-DONATION-SEND-16.
- `OdeslaniChyba.kod_schranky` (instance attribute) — Volitelná příčina ze schránky pro složený send_error. Zdroj `backend/services/donation_schranka.py:93`; FIELD-DONATION-SEND-17.
- `JAZYKY` (tuple[str]) — Povolené základní jazyky cs/en/sk; další jazykový subtag se odstraní. Zdroj `backend/services/donation/dokumenty.py:20`; FIELD-DONATION-SEND-18.
- `VYCHOZI_JAZYK` (language code) — Český fallback pro nepodporovaný jazyk i nečitelný preferovaný podklad. Zdroj `backend/services/donation/dokumenty.py:21`; FIELD-DONATION-SEND-19.
- `STAVY` (tuple[str]) — Přijaté zdrojové stavy draft/approved; samotný řetězec neověřuje totožnost schvalujícího. Docstring na `f3c66a4dc` označuje stav draft jako „zatím neschváleno advokátem“; v backendu 1.56.7 (`7507213ed`) a v 1.56.8, 1.56.9, 1.56.10 i v nasazeném 1.56.11 mají dodávané texty stav approved a draft zůstává povolený. Aplikace stav od RUN10 (13. 11. 2026) neukazuje jako pruh NÁVRH a texty dokumentů označení návrhu nenesou. Zdroj `backend/services/donation/dokumenty.py:22`; FIELD-DONATION-SEND-20.
- `R_DOCUMENTS_UNAVAILABLE` (reason_code string) — Kód pro případ, kdy neprošel požadovaný ani český podklad. Zdroj `backend/services/donation/dokumenty.py:23`; FIELD-DONATION-SEND-21.
- `SLOZKA_TEXTU` (Path) — Veřejný projektový adresář backend/contracts/donation/texts, nikoli uživatelský datový adresář. Zdroj `backend/services/donation/dokumenty.py:25`; FIELD-DONATION-SEND-22.
- `logger` (logger reference) — Loguje název typu chyby čtení nebo parsování; toto volání neposílá celé tělo dokumentu do logu. Zdroj `backend/services/donation/dokumenty.py:18`; FIELD-DONATION-SEND-23.
