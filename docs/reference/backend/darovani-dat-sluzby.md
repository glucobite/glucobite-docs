# Orchestrace darování a souborový outbox: úplná reference

[Technický tok](../../technika/darovani-dat-balicky.md) · [Datový formát](../../technika/darovani-dat-format.md) · [Provoz](../../provoz/darovani-dat-exporter.md) · [API](../../api/darovani-dat.md)

Tato část má 40 vlastních zdrojových definic. Každá má samostatně popsaných osm významových oblastí. Generované dataclass metody a doplňková pole nejsou nové ručně napsané funkce. Jde o čtení zdrojového stavu 25. října 2026, nikoli provedení exportu, databáze, šifrování nebo přístupu k účtu. Všechny definice patří do společné funkce darování dat; kritéria a nevykonané příklady jsou vedené v pracovní evidenci.

## Modul `sluzba`

[`semafor`](#symbol-0ade1a8b58c9f7eb) · [`_ted`](#symbol-c92760181a82bf2e) · [`_verze_backendu`](#symbol-7662917b2dc0c362) · [`nastaveni`](#symbol-bc05de3574141f25) · [`_nastaveni_nebo_nove`](#symbol-f48b772c05be150f) · [`balicek_out`](#symbol-cbe7653e4cd880f3) · [`nastaveni_out`](#symbol-1a1acce93ca9b4aa) · [`_verze_souhlasu`](#symbol-316cfc4e63ab10e4) · [`_ma_data`](#symbol-8d2a94a8e44248b6) · [`stav`](#symbol-f133dcb81ae127b7) · [`household_id`](#symbol-76945b070712e656) · [`uloz_nastaveni`](#symbol-9c9e571bae85de02) · [`DarovaniChyba`](#symbol-e83659d81d137efc) · [`DarovaniChyba.__init__`](#symbol-92b7f5ce3e3e62da) · [`zapnout`](#symbol-dcced3f3d8804632) · [`vypnout`](#symbol-e22accb91c60ddbd) · [`_pokryti`](#symbol-45705263c3dd3dd6) · [`sestav_soubory`](#symbol-778ff53564d84fbc) · [`_oznac`](#symbol-7d9104dd499bfc11) · [`zaloz_balicek`](#symbol-711a09fe3ef133c6) · [`_cti_read_only`](#symbol-8a715bbdc206f8a1) · [`_postav`](#symbol-08a584011b83c686) · [`_rotace`](#symbol-98675c19a2360e30) · [`postav_balicek`](#symbol-64462e5cb7883611) · [`nahled`](#symbol-f0a12739e0b494fa) · [`_soubory_odvolani`](#symbol-5f7ad1f22fd0dba8) · [`vyrob_odvolaci_balicek`](#symbol-6ba1ca0e487e5124) · [`odvolat`](#symbol-a6be53369c137a19) · [`due_uzivatele`](#symbol-e8c908bc5d3139cb)

<a id="symbol-0ade1a8b58c9f7eb"></a>

### `semafor`

**ID:** `SYMBOL-0ade1a8b58c9f7eb` · **Zdroj:** `backend/services/donation/sluzba.py:70–77`.

```python
def semafor() -> asyncio.Semaphore:
```

**Účel:** Vrátí sdílený limit jedné souběžné stavby v aktuální event loop procesu.

**Vstupy:** Běžící asyncio loop a modulový dict podle id(loop).

**Výstup:** asyncio.Semaphore(1).

**Postup a větve:** Při neznámé loop vyčistit mapu, vytvořit semafor a uložit pod id; jinak vrátit existující.

**Vedlejší účinky:** Mění modulový paměťový registr.

**Chyby a meze:** Není distribuovaný zámek mezi procesy nebo všemi instancemi serveru; bez running loop může selhat.

**Volající a souvislosti:** postav_balicek.

**Čas a souběh:** Čekání na semafor je mimo wait_for čas stavby; při přepínání více loop map.clear nezachovává zámek každé dřívější loop.

<a id="symbol-c92760181a82bf2e"></a>

### `_ted`

**ID:** `SYMBOL-c92760181a82bf2e` · **Zdroj:** `backend/services/donation/sluzba.py:80–81`.

```python
def _ted() -> datetime:
```

**Účel:** Odečte nynější čas pro stavové operace darování.

**Vstupy:** Systémové hodiny procesu.

**Výstup:** Aware datetime v UTC.

**Postup a větve:** datetime.now(timezone.utc).

**Vedlejší účinky:** Pouze čtení hodin.

**Chyby a meze:** Neověřuje synchronizaci nebo správnost hodin serveru.

**Volající a souvislosti:** Stavové změny, příští termíny, náhled a odvolání.

**Čas a souběh:** Nový odečet při každém volání, nikoli společný zamrazený čas celé operace.

<a id="symbol-7662917b2dc0c362"></a>

### `_verze_backendu`

**ID:** `SYMBOL-7662917b2dc0c362` · **Zdroj:** `backend/services/donation/sluzba.py:84–90`.

```python
def _verze_backendu() -> Optional[str]:
```

**Účel:** Připojí dostupnou konstantu verze backendu do metadat.

**Vstupy:** Lokální import build_info.BACKEND_VERSION.

**Výstup:** str verze nebo None.

**Postup a větve:** Import v try, str, při Exception None.

**Vedlejší účinky:** Skutečný běh může importovat build_info.

**Chyby a meze:** Nezjišťuje nasazený commit nebo provozní zdraví a neomezuje délku jako history helper.

**Volající a souvislosti:** sestav_soubory a _soubory_odvolani.

**Čas a souběh:** Konstanta procesu není samostatný doklad nového nasazení.

<a id="symbol-bc05de3574141f25"></a>

### `nastaveni`

**ID:** `SYMBOL-bc05de3574141f25` · **Zdroj:** `backend/services/donation/sluzba.py:95–97`.

```python
async def nastaveni(db: AsyncSession, user_id: int) -> Optional[DonationSettings]:
```

**Účel:** Najde uložené nastavení darování vlastníka.

**Vstupy:** AsyncSession a user_id.

**Výstup:** DonationSettings nebo None.

**Postup a větve:** SELECT podle user_id a scalar_one_or_none.

**Vedlejší účinky:** SQL SELECT.

**Chyby a meze:** DB nebo více než jeden řádek mohou vyhodit chybu; model deklaruje unique user. Žádná samostatná autentizace uvnitř helperu.

**Volající a souvislosti:** Stav, změny nastavení, export, náhled, odvolání a _oznac.

**Čas a souběh:** Bez FOR UPDATE; další operace mohou souběžně nastavení změnit.

<a id="symbol-f48b772c05be150f"></a>

### `_nastaveni_nebo_nove`

**ID:** `SYMBOL-f48b772c05be150f` · **Zdroj:** `backend/services/donation/sluzba.py:100–108`.

```python
async def _nastaveni_nebo_nove(db: AsyncSession, user_id: int) -> DonationSettings:
```

**Účel:** Zajistí nastavení pro uživatele se základními hodnotami.

**Vstupy:** AsyncSession a user_id.

**Výstup:** Existující nebo nová flushnutá DonationSettings.

**Postup a větve:** Použije nastaveni; při None vytvoří disabled, výchozí patnáct kategorií, explicitní interval 1 a prázdný cursor, přidá a flushne. Existující interval nemění.

**Vedlejší účinky:** Může vložit DB řádek; necommitne.

**Chyby a meze:** Souběžné založení může narazit na unique constraint; nevkládá ochranný lock nebo vlastní retry.

**Volající a souvislosti:** uloz_nastaveni, zapnout a vypnout.

**Čas a souběh:** Flush není commit; životnost transakce určuje caller.

<a id="symbol-cbe7653e4cd880f3"></a>

### `balicek_out`

**ID:** `SYMBOL-cbe7653e4cd880f3` · **Zdroj:** `backend/services/donation/sluzba.py:111–120`.

```python
def balicek_out(p: DonationPackage) -> dict:
```

**Účel:** Připraví veřejný stavový popis balíčku bez tajemství nebo souborových bajtů.

**Vstupy:** DonationPackage.

**Výstup:** Mapa ID, druhu, stavu, důvodu, časů, počtů, velikosti a krátkého hashe; nově také nullable sent_at a send_error.

**Postup a větve:** Explicitně převezme pole; hash zkrátí na prvních 16 hex znaků nebo None. Sent pole čte pomocí getattr s výchozím None.

**Vedlejší účinky:** Nový dict, bez I/O.

**Chyby a meze:** Krátký hash není úplná kontrola integrity. Downloaded_at je zápis před odpovědí; sent_at je značka přijetí senderem, nikoli převzetí/import výzkumníkem nebo důkaz místního výmazu.

**Volající a souvislosti:** stav, root API package seznam/create a odvolat.

**Čas a souběh:** Nevyvolává další refresh objektu nebo ověření existence souboru.

<a id="symbol-1a1acce93ca9b4aa"></a>

### `nastaveni_out`

**ID:** `SYMBOL-1a1acce93ca9b4aa` · **Zdroj:** `backend/services/donation/sluzba.py:123–136`.

```python
def nastaveni_out(s: Optional[DonationSettings]) -> dict:
```

**Účel:** Připraví normalizovanou projekci nastavení pro klienta.

**Vstupy:** DonationSettings nebo None.

**Výstup:** Mapa enabled, kategorií, intervalu a dobrovolného kontaktu/domácnosti; existující řádek doplní další časové a důvodové údaje.

**Postup a větve:** None vrací disabled, výchozí kategorie, interval 1, kontakt None a oba opt-in příznaky False. Existující kategorie omezí na katalog a normalizuje jádro; starý uložený interval vrátí beze změny.

**Vedlejší účinky:** Čistá paměťová projekce; uložený řádek nepřepisuje.

**Chyby a meze:** Projekce sama neopravuje neznámé uložené klíče. Contact_email přebírá jako uložený údaj, není to samostatné potvrzení jeho platnosti nebo souhlasu příjemce.

**Volající a souvislosti:** stav a uloz_nastaveni.

**Čas a souběh:** Výchozí hodnota bez řádku je kontrakt aplikace, nikoli odečet skutečného souhlasu.

<a id="symbol-316cfc4e63ab10e4"></a>

### `_verze_souhlasu`

**ID:** `SYMBOL-316cfc4e63ab10e4` · **Zdroj:** `backend/services/donation/sluzba.py:139–143`.

```python
async def _verze_souhlasu(db: AsyncSession, user_id: int) -> Optional[int]:
```

**Účel:** Načte uložené číslo verze souhlasu pro darování.

**Vstupy:** AsyncSession a user_id.

**Výstup:** Verze nebo None.

**Postup a větve:** SELECT UserConsent.consent_version podle vlastníka a purpose=data_donation.

**Vedlejší účinky:** SQL SELECT.

**Chyby a meze:** Sama neověřuje granted, paused ani soulad s aktuálním textem; platnost řeší ma_souhlas_darovani.

**Volající a souvislosti:** stav a zapnout.

**Čas a souběh:** Jde o uloženou verzi v okamžiku dotazu; nemá zamknutí proti pozdějšímu odvolání.

<a id="symbol-8d2a94a8e44248b6"></a>

### `_ma_data`

**ID:** `SYMBOL-8d2a94a8e44248b6` · **Zdroj:** `backend/services/donation/sluzba.py:146–169`.

```python
async def _ma_data(db: AsyncSession, user_id: int) -> dict[str, Optional[bool]]:
```

**Účel:** Zjistí, zda v alespoň jedné zdrojové tabulce kategorie existuje řádek uživatele.

**Vstupy:** AsyncSession, user_id a katalog s modelovou mapou rozšířenou o profil/IOB nastavení.

**Výstup:** Mapa kategorie → True/False/None.

**Postup a větve:** Pro každou kategorii první SELECT id LIMIT1, nalezený řádek ukončí její průchod; při Exception None.

**Vedlejší účinky:** Více SELECT bez exportu obsahu.

**Chyby a meze:** Chyba konkrétního testu dává None, nikoli jistou absenci. Zjišťuje existenci libovolného řádku katalogové tabulky, ne konkrétní neprazdnou hodnotu, nesmazaný exportní řádek nebo zvláštní souhlas; samotný profil proto může dát True pro body/cycle.

**Volající a souvislosti:** stav.

**Čas a souběh:** Bodová evidence existence, nikoli celková úplnost dat nebo nová synchronizace.

<a id="symbol-f133dcb81ae127b7"></a>

### `stav`

**ID:** `SYMBOL-f133dcb81ae127b7` · **Zdroj:** `backend/services/donation/sluzba.py:172–238`.

```python
async def stav(db: AsyncSession, user_id: int) -> dict:
```

**Účel:** Sestaví kombinovaný stav dostupnosti, souhlasu, nastavení, identity a posledního balíčku.

**Vstupy:** AsyncSession a user_id; serverová konfigurace dostupnosti.

**Výstup:** Kombinovaný stav nebo nevime fallback; dropbox_configured, last_sent_at a podmíněný next_send_after jsou samostatná nová pole.

**Postup a větve:** Před try vyhodnotí serverovou dostupnost a syntaxi schránkové adresy. Pak postupně načte settings, identitu, obecný souhlas/verzi, poslední balíček, příznaky dat a MAX datového sent_at. Zachová prioritu důvodu; přidá katalog, příjemce a schránková pole.

**Vedlejší účinky:** SQL SELECT a případný log typu chyby.

**Chyby a meze:** Available je serverová dostupnost. Dropbox_configured není síťový test; last_sent_at může patřit záznamu s později změněným stavem a last_package může být odvolací. Next_send_after přebírá termín příští stavby, nikoli jistý čas uploadu. Chyby před try nebo loggeru nemají absolutní záruku potlačení.

**Volající a souvislosti:** Root GET donation/status.

**Čas a souběh:** Stav čte postupně bez aplikačního zámku; existující building je pouze poslední vybraný balíček.

<a id="symbol-76945b070712e656"></a>

### `household_id`

**ID:** `SYMBOL-76945b070712e656` · **Zdroj:** `backend/services/donation/sluzba.py:243–271`.

```python
async def household_id(session_factory: Callable) -> Optional[str]:
```

**Účel:** Získá společný náhodný identifikátor serverové instalace pro dobrovolné spojování balíčků.

**Vstupy:** Callable session_factory a serverová tabulka DonationServer, řádek id=1.

**Výstup:** Nullable household_id; při zachycené chybě None.

**Postup a větve:** Načte řádek. Při absenci vytvoří secrets.token_hex(16); PostgreSQL používá on_conflict_do_nothing, jiná větev add. Po commitu znovu načte s populate_existing=True.

**Vedlejší účinky:** Může použít náhodnost, založit DB řádek a commitnout vlastní session; chyba se typově loguje a zkouší rollback.

**Chyby a meze:** Není ověřené rodinné členství, adresa nebo jiný osobní identifikátor. Chyba může ponechat existující dříve vytvořený řádek; helper neposkytuje samostatný uživatelský výběr domácnosti.

**Volající a souvislosti:** _postav pouze pokud byl share_household pravdivý; postav_manifest dostává výsledek jako volitelný argument.

**Čas a souběh:** Identifikátor je společný celé instalaci, má přetrvat po prvním úspěšném založení. PostgreSQL řeší konflikt vložení, nikoli obecnou transakci celé stavby balíčku.

<a id="symbol-9c9e571bae85de02"></a>

### `uloz_nastaveni`

**ID:** `SYMBOL-9c9e571bae85de02` · **Zdroj:** `backend/services/donation/sluzba.py:274–295`.

```python
async def uloz_nastaveni(db: AsyncSession, user_id: int, categories: dict, interval_days: int, *, contact_email: Optional[str]=None, contact_opt_in: Optional[bool]=None, share_household: Optional[bool]=None) -> dict:
```

**Účel:** Uloží kategorie, interval a dobrovolný kontakt nebo společné označení pro další balíčky.

**Vstupy:** AsyncSession, user_id, categories, interval_days a keyword-only nullable contact_email/contact_opt_in/share_household.

**Výstup:** Veřejná projekce nastavení.

**Postup a větve:** Zajistí řádek, přísně normalizuje kategorie a převede interval na int. Nenull opt-in příznaky přepíše. Vypnutý kontakt vymaže email; při zapnutí contact_email=None zachová starý, prázdný řetězec jej vymaže. Přepočte due při známém last_package a enabled, commitne.

**Vedlejší účinky:** DB zápis a commit.

**Chyby a meze:** Vlastní interval allowlist neprovádí; patří API schema. None u nových polí není univerzální vymazání. Již hotové soubory ani dříve zachycený stav builderu se tímto commitem nepřepisují.

**Volající a souvislosti:** Root settings PUT.

**Čas a souběh:** Změna intervalu bez posledního balíčku zde next_due nepřepočítá; probíhající builder už mohl zkopírovat staré nastavení.

<a id="symbol-e83659d81d137efc"></a>

### `DarovaniChyba`

**ID:** `SYMBOL-e83659d81d137efc` · **Zdroj:** `backend/services/donation/sluzba.py:298–301`.

```python
class DarovaniChyba(Exception):
```

**Účel:** Přenáší stavovou chybu darování s HTTP kódem a strojovým důvodem.

**Vstupy:** status, code a volitelný reason_code.

**Výstup:** Exception objekt s veřejnými atributy.

**Postup a větve:** Deklaruje vlastní konstruktor, který nastavuje tři hodnoty.

**Vedlejší účinky:** Pouze paměťový objekt.

**Chyby a meze:** Sama neprovádí rollback nebo HTTP odpověď; převod je odpovědnost root routeru.

**Volající a souvislosti:** zapnout, root router catch.

**Čas a souběh:** Neobsahuje čas ani retry mechanismus.

<a id="symbol-92b7f5ce3e3e62da"></a>

### `DarovaniChyba.__init__`

**ID:** `SYMBOL-92b7f5ce3e3e62da` · **Zdroj:** `backend/services/donation/sluzba.py:299–301`.

```python
def __init__(self, status: int, code: str, reason_code: Optional[str]=None):
```

**Účel:** Inicializuje podrobnou chybu požadavku.

**Vstupy:** Int status, text code a volitelný reason_code.

**Výstup:** None; nastavená Exception zpráva a atributy.

**Postup a větve:** super().__init__(code), poté tuple assignment status/code/reason_code.

**Vedlejší účinky:** Mutuje pouze novou výjimku.

**Chyby a meze:** Nevaliduje HTTP rozsah ani důvod proti katalogu.

**Volající a souvislosti:** Konstrukce DarovaniChyba v zapnout.

**Čas a souběh:** Synchronní bez I/O a souběhového stavu.

<a id="symbol-dcced3f3d8804632"></a>

### `zapnout`

**ID:** `SYMBOL-dcced3f3d8804632` · **Zdroj:** `backend/services/donation/sluzba.py:304–349`.

```python
async def zapnout(db: AsyncSession, user_id: int, *, categories: dict, interval_days: int, adult_and_own_data: bool, consent_version: str) -> dict:
```

**Účel:** Zapne přípravu darování po kontrole prohlášení, serveru a souhlasu.

**Vstupy:** AsyncSession, user_id, categories, interval_days, adult_and_own_data a consent_version.

**Výstup:** Enabled, donor UUID, případný jednorázový revocation_code, already_shown a next_due.

**Postup a větve:** Ověří prohlášení, server, obecný souhlas a shodu major části zaslané verze. Nastaví enabled/kategorie/interval a due=now, zajistí aktivní identitu a jednorázové ukázání kódu. Pak se pokusí zmrazit pásma; chybu loguje a pokračuje ke commitu. Kontakt/domácnost samo nezmění.

**Vedlejší účinky:** Zápis nastavení, případná nová identita/tajemství, nyní i pokus o přiřazení pásem/markeru, flush a commit.

**Chyby a meze:** Nečitelné tajemství odmítne; přímý helper nemá interval allowlist. Chyba zmrazení je zachycená, ale při poškozené DB transakci může selhat následný commit. Ztracená odpověď může přijít až po označení odvolacího kódu za ukázaný.

**Volající a souvislosti:** Root enable endpoint po samostatném udělení souhlasu v mobilním toku.

**Čas a souběh:** Bez FOR UPDATE; DB unique active identity omezuje některé souběhy, ne všechny částečné účinky. Nová identita po odvolání mění posun/UID a čte od začátku.

<a id="symbol-e22accb91c60ddbd"></a>

### `vypnout`

**ID:** `SYMBOL-e22accb91c60ddbd` · **Zdroj:** `backend/services/donation/sluzba.py:352–356`.

```python
async def vypnout(db: AsyncSession, user_id: int) -> None:
```

**Účel:** Pozastaví přípravu změnou enabled.

**Vstupy:** AsyncSession a user_id.

**Výstup:** None.

**Postup a větve:** Zajistit nastavení, enabled=False, disabled_at a updated_at=now, commit.

**Vedlejší účinky:** DB zápis a commit.

**Chyby a meze:** Neodvolává souhlas nebo identitu a nemaže balíčky; neobsahuje cancel již běžícího builderu.

**Volající a souvislosti:** Root disable endpoint.

**Čas a souběh:** Builder kontroluje enabled na začátku, před konečným zápisem znovu ověřuje pouze souhlas; pozastavení nemá atomickou hranici se stavbou.

<a id="symbol-45705263c3dd3dd6"></a>

### `_pokryti`

**ID:** `SYMBOL-45705263c3dd3dd6` · **Zdroj:** `backend/services/donation/sluzba.py:361–369`.

```python
def _pokryti(pm) -> dict:
```

**Účel:** Sestaví popis časového pokrytí již pseudonymizovaného modelu.

**Vstupy:** PseudonymniModel.

**Výstup:** days_with_cgm, cgm_gaps_over_30_min, sensor_changes, first a last.

**Postup a větve:** Seřadit epoch ms glukózy; dny podle ISO prefixu; mezery pouze při rozdílu >30 minut, sensor_changes počítá starty senzoru; first/last z pm period.

**Vedlejší účinky:** Nové pomocné seznamy a množiny.

**Chyby a meze:** Nejde o klinickou kvalitu, důkaz nepřetržitého měření nebo počet skutečných fyzických výměn. Přesně 30 minut se nezapočítá.

**Volající a souvislosti:** sestav_soubory → postav_meta.

**Čas a souběh:** Dny a first/last jsou posunuté; period vychází pouze z bodových událostí.

<a id="symbol-778ff53564d84fbc"></a>

### `sestav_soubory`

**ID:** `SYMBOL-778ff53564d84fbc` · **Zdroj:** `backend/services/donation/sluzba.py:372–410`.

```python
def sestav_soubory(model, tajemstvi: Tajemstvi, *, donation_id: str, donor_id: str, package_seq: int, recipients: list[K.Prijemce], contact_email: Optional[str]=None, household_id: Optional[str]=None) -> tuple[dict[str, bytes], dict]:
```

**Účel:** Z modelu vytvoří všechny nešifrované členy datového ZIP a souhrn.

**Vstupy:** ExportniModel, Tajemstvi, ID dárce/balíčku, sekvence, veřejní příjemci a nově nullable contact_email/household_id.

**Výstup:** Tuple dict filename→bytes a souhrn counts/period/hash/missing/dropped.

**Postup a větve:** Pseudonymizace, Nightscout včetně subject/body, meta s případným kontaktem a deterministické JSON byty. Ze souhrnných counts vynechá meta a subject. Z přesných bytů vytvoří preview a hash; manifest popíše existující soubory včetně preview a připojí volitelné household_id. Manifest.json přidá až nakonec.

**Vedlejší účinky:** Drží modely, JSON a text v paměti; schema fingerprint helper čte kontraktní soubory. Nevytváří outbox ani DB commit.

**Chyby a meze:** Čte projektová schema/verzi; není bezpodmínečně I/O-free. Přímé argumenty kontaktu/domácnosti nepředstavují kontrolu opt-in. Preview může obsahovat skutečný opt-in email navzdory pevnému textu ODSTRANENO. Manifest sebe nehashuje a není podpisem.

**Volající a souvislosti:** _postav v asyncio.to_thread.

**Čas a souběh:** Stejné obsahové bytes mohou být deterministické, následné age šifrování má vlastní náhodnost. Preview je odvozené od konkrétního skutečného obsahu tohoto balíčku.

<a id="symbol-7d9104dd499bfc11"></a>

### `_oznac`

**ID:** `SYMBOL-7d9104dd499bfc11` · **Zdroj:** `backend/services/donation/sluzba.py:413–428`.

```python
async def _oznac(session_factory, package_id: int, status: str, reason: Optional[str], user_id: int) -> None:
```

**Účel:** Pokusí se zapsat stav a důvod selhání ve vlastní Session.

**Vstupy:** Session factory, package_id, status, reason a user_id.

**Výstup:** None.

**Postup a větve:** Najít balíček, případně přepsat status/reason; settings last_reason, při failed a enabled next_due=now+1h; commit. Exception jen logovat.

**Vedlejší účinky:** DB zápisy a commit, případně log.

**Chyby a meze:** Catch může skrýt nemožnost zapsat stav; nenalezený balíček neobnovuje. Nečistí soubory ani nevrací odebranou sekvenci.

**Volající a souvislosti:** _postav a postav_balicek při chybách.

**Čas a souběh:** Nová transakce nezajišťuje atomické svázání se soubory původního běhu.

<a id="symbol-711a09fe3ef133c6"></a>

### `zaloz_balicek`

**ID:** `SYMBOL-711a09fe3ef133c6` · **Zdroj:** `backend/services/donation/sluzba.py:431–443`.

```python
async def zaloz_balicek(db: AsyncSession, user_id: int, trigger: str) -> Optional[DonationPackage]:
```

**Účel:** Založí a trvale označí novou datovou přípravu jako building.

**Vstupy:** AsyncSession, user_id a trigger.

**Výstup:** Refreshnutá DonationPackage nebo None bez aktivní identity.

**Postup a větve:** Aktivní identitě zvýšit package_seq; nový UUID, kind data/status building, verze formátu; add, commit, refresh.

**Vedlejší účinky:** DB změna identity a package řádku před samotnou stavbou.

**Chyby a meze:** Bez FOR UPDATE, bez zdejší kontroly enabled/consent a bez vlastní unikátní kombinace identity/seq. Caller musí ověřit podmínky; souběh může přepsat sekvenci nebo založit více building.

**Volající a souvislosti:** Root ruční package POST a _postav pro plánovač.

**Čas a souběh:** Pád po tomto commit může ponechat building; pozdější rollback stavby tento předchozí commit nevrátí.

<a id="symbol-8a715bbdc206f8a1"></a>

### `_cti_read_only`

**ID:** `SYMBOL-8a715bbdc206f8a1` · **Zdroj:** `backend/services/donation/sluzba.py:446–464`.

```python
async def _cti_read_only(session_factory, user_id, kategorie, kurzor, limit, *, pasma: Optional[dict]=None, cyklus_bez_souhlasu: bool=False):
```

**Účel:** Otevře oddělenou Session pro zdrojové čtení balíčku.

**Vstupy:** Session factory, user_id, kategorie, kurzor, limit a nově keyword-only nullable pasma/cyklus_bez_souhlasu.

**Výstup:** Výsledek nacti_model; žádný trvalý kurzor.

**Postup a větve:** V čerstvé session zkusí při PostgreSQL a nezačaté transakci READ ONLY a lokální statement_timeout 30 s. Tyto chyby potlačí; předá všechny nové argumenty nacti_model a ve finally provede rollback.

**Vedlejší účinky:** SQL nastavení transakce a SELECT; vždy pokus o rollback.

**Chyby a meze:** Potlačení chyby SQL nastavení samo neopravuje aborted transaction. Readonly příkaz se při již začaté transakci přeskočí; skutečná DB konfigurace se v dokumentaci neprováděla.

**Volající a souvislosti:** _postav při každém velikostním pokusu.

**Čas a souběh:** Samostatné pokusy znovu čtou data; nejde o jeden společný snapshot všech šesti pokusů.

<a id="symbol-08a584011b83c686"></a>

### `_postav`

**ID:** `SYMBOL-08a584011b83c686` · **Zdroj:** `backend/services/donation/sluzba.py:467–625`.

```python
async def _postav(user_id: int, trigger: str, package_id: Optional[int], session_factory: Callable) -> str:
```

**Účel:** Provede přípravu, šifrování a publikaci jednoho darovacího balíčku.

**Vstupy:** user_id, trigger, optional package_id a factory.

**Výstup:** Strojový reason_code, typicky ok; neošetřené chyby propagují wrapperu.

**Postup a větve:** Zajistí building a zkontroluje server, obecný souhlas, enabled a aktivní identitu. Zachytí tajemství, kategorie, kurzor, interval i opt-in metadata; zvlášť omezí cycle a použije nebo uloží pásma. Podle opt-in získá společné household_id. Projde nejvýše šest velikostních pokusů. Před soubory znovu ověří obecný souhlas a disk, zapíše cipher/preview a commitne ready/kurzor/termíny.

**Vedlejší účinky:** DB transakce a možný nový serverový household řádek či zmrazení pásem, thread práce, šifrování, dva oddělené souborové zápisy a logy.

**Chyby a meze:** Finální kontrola neopakuje zvláštní cyklický souhlas, enabled, aktivitu identity, kategorie, kontakt/domácnost nebo příjemce. Zachycené hodnoty se mohou během práce změnit. Soubory a DB nejsou atomické; bool části úklidu se ignorují. Dřívější limitový nález okénkového kurzoru platí i pro body.

**Volající a souvislosti:** postav_balicek jako společný vstup ruční/plánované stavby.

**Čas a souběh:** Semafor/timeout přidává wrapper v rámci loop. Zvláštní souhlas se kontroluje před delší prací; obecný znovu před zápisy. Zmrazení může commitnout dříve; building/sekvence také vznikají před finálním ready commitem.

<a id="symbol-98675c19a2360e30"></a>

### `_rotace`

**ID:** `SYMBOL-98675c19a2360e30` · **Zdroj:** `backend/services/donation/sluzba.py:628–650`.

```python
async def _rotace(db: AsyncSession, user_id: int, *, vynutit: bool=False) -> int:
```

**Účel:** Omezí hotové datové balíčky podle přednostních kandidátů.

**Vstupy:** AsyncSession, user_id a vynutit=False.

**Výstup:** Počet odstraněných datových balíčků.

**Postup a větve:** SELECT ready data podle created/id. Nadbytek=count−max; běžně kandidáti pouze downloaded. Forced přidá nestažené a nadbytek alespoň 1. Smazaný hlavní soubor→pokus smazat preview, DB deleted/rotace/time; flush.

**Vedlejší účinky:** Filesystem delete a DB změny bez vlastního commit.

**Chyby a meze:** Limit 12 je měkký při nedostatku stažených kandidátů; gbrevoke není v rotaci. Forced odstraní i pod limitem a řeší pouze aktuálního uživatele, ne všechny původce globálního zaplnění.

**Volající a souvislosti:** _postav před globálním stropem a před závěrečným commit.

**Čas a souběh:** Mazání souboru může předcházet pozdějšímu rollback DB; downloaded_at je serverová značka, nikoli potvrzené převzetí člověkem.

<a id="symbol-64462e5cb7883611"></a>

### `postav_balicek`

**ID:** `SYMBOL-64462e5cb7883611` · **Zdroj:** `backend/services/donation/sluzba.py:653–687`.

```python
async def postav_balicek(user_id: int, trigger: str, package_id: Optional[int]=None, session_factory: Optional[Callable]=None) -> str:
```

**Účel:** Obalí stavbu sériovým vstupem a zpracováním většiny chyb.

**Vstupy:** user_id, trigger, optional package_id a optional session_factory.

**Výstup:** Reason code výsledku nebo timeout/nevime.

**Postup a větve:** Při chybějící factory import AsyncSessionLocal; async with semafor, wait_for _postav s build timeout. Úspěšný return i běžný reason vrátí hned. Jen zachycená výjimka/timeout pokračuje cleanup tmp, případné dohledání nejnovějšího building a _oznac failed.

**Vedlejší účinky:** Může importovat DB factory, spustit asynchronní práci, filesystem cleanup a stavový zápis.

**Chyby a meze:** Timeout neruší již běžící to_thread práci; zpožděný zápis může vytvořit osiřelý soubor. Semafor/DB import jsou mimo vnitřní try, takže komentář nikdy nevyhodí není univerzální garance. Cleanup není finally úspěšné větve.

**Volající a souvislosti:** Root fire-and-forget package POST a donation_export_monitor.

**Čas a souběh:** Čekání na semafor není součástí 300s limitu. Při chybě bez známého package_id dohledává poslední building daného uživatele, ne důkaz jedinečné identity běhu.

<a id="symbol-f0a12739e0b494fa"></a>

### `nahled`

**ID:** `SYMBOL-f0a12739e0b494fa` · **Zdroj:** `backend/services/donation/sluzba.py:692–770`.

```python
async def nahled(db: AsyncSession, user_id: int, categories: Optional[dict]) -> dict:
```

**Účel:** Vrátí předběžné počty a ukázku bez trvalé identity nebo archivu.

**Vstupy:** AsyncSession, user_id a optional categories; při None uložené nastavení.

**Výstup:** counts, period, removed, preview_text a sample_window_days=1.

**Postup a větve:** Normalizuje kategorie, zvlášť omezí cycle a načte aktivní identitu. Existující zmrazená pásma použije; jinak je čtecí model vypočte bez zmrazení. SQLCOUNT zahrnuje i body, ukázka má 24 hodin / limit 2000, dodatečné filtry a dočasné tajemství. Subject vynechá ze souhrnných počtů, profile count doplní podle objektů.

**Vedlejší účinky:** SELECT, lokální náhodné dočasné tajemství a paměťová serializace; nic zde necommitne ani nezapisuje do outboxu.

**Chyby a meze:** COUNT má jiné filtry než skutečný obsah; některé smazané/mocks/prime/senzorové události se liší. Profil ani subjektové seznamy nejsou omezené stejným 24hodinovým filtrem. Tento náhled nepředává opt-in kontakt/domácnost do meta/manifest, proto není přesnou ukázkou všech metadat budoucího hotového balíčku.

**Volající a souvislosti:** Root preview endpoint; přístupové/consent podmínky určuje router.

**Čas a souběh:** Funguje bez age server dostupnosti; dočasný posun a UID se liší od skutečného dárce. Není závazný hash nebo velikost budoucího balíčku.

<a id="symbol-5f7ad1f22fd0dba8"></a>

### `_soubory_odvolani`

**ID:** `SYMBOL-5f7ad1f22fd0dba8` · **Zdroj:** `backend/services/donation/sluzba.py:775–789`.

```python
def _soubory_odvolani(donor_id: str, code: str, donation_id: str, recipients) -> dict[str, bytes]:
```

**Účel:** Vytvoří dva nešifrované členy odvolacího archivu.

**Vstupy:** Donor UUID, přesný revocation code, donation UUID a příjemci.

**Výstup:** Dict revocation.json a manifest.json bytes.

**Postup a větve:** Revocation formát/verze/kind/donor/code/scope=all. Manifest kind revocation, seq 1, period None, žádné kategorie/counts, hash revocation, withdrawal_proof a recipients; preview hash None.

**Vedlejší účinky:** Pouze paměťové bytes a metadatové čtení verze/schémat.

**Chyby a meze:** Kód je uvnitř plaintext revocation.json před šifrováním, nesmí se vypisovat do logu. Odvolací soubor nemá vlastní preview.txt. Manifest není potvrzení výmazu u příjemce.

**Volající a souvislosti:** Přímo vyrob_odvolaci_balicek před sestav_balicek; nepřímo odvolat a odesli_odvolani ze služby schránky.

**Čas a souběh:** Neobsahuje časové omezení scope; případné zpracování u příjemce je oddělený krok.

<a id="symbol-6ba1ca0e487e5124"></a>

### `vyrob_odvolaci_balicek`

**ID:** `SYMBOL-6ba1ca0e487e5124` · **Zdroj:** `backend/services/donation/sluzba.py:792–828`.

```python
async def vyrob_odvolaci_balicek(db: AsyncSession, user_id: int, ident: DonationIdentity, code: Optional[str], *, trigger: str) -> tuple[Optional[DonationPackage], Optional[str]]:
```

**Účel:** Připraví sdílenou místní odvolací zprávu a její DB řádek.

**Vstupy:** AsyncSession, user_id, odvolaná identita, nullable odvolací code a keyword-only trigger.

**Výstup:** Dvojice nullable balíčku a nullable důvodu; úspěšný návrat je před callerovým commitem.

**Postup a větve:** Code None odmítne; vybere příjemce a UUID. V chráněné části sestaví soubory, zašifruje je v threadu, zapíše .gbrevoke, vytvoří ready řádek a flushne jej.

**Vedlejší účinky:** Čte příjemce, používá UUID a šifrování, zapisuje místní soubor a přidává/flushe DB řádek. Sama necommitne a nic neposílá do schránky.

**Chyby a meze:** Obecné chyby uvnitř try mapuje na outbox_unwritable. Importy, volba příjemců a UUID jsou před tímto try. Po chybě za zápisem může zůstat soubor bez úspěšného DB řádku; helper jej sám neuklidí.

**Volající a souvislosti:** odvolat se spouštěčem revoke a Root20 odesli_odvolani se spouštěčem revocation_send při doplňování chybějící zprávy.

**Čas a souběh:** Pořadí soubor→flush→caller commit není společná transakce. Návrat ready neprokazuje vnější přijetí, zpracování odvolání nebo výmaz všech kopií.

<a id="symbol-a6be53369c137a19"></a>

### `odvolat`

**ID:** `SYMBOL-a6be53369c137a19` · **Zdroj:** `backend/services/donation/sluzba.py:831–870`.

```python
async def odvolat(db: AsyncSession, user_id: int) -> dict:
```

**Účel:** Odvolá souhlas a identitu a pokusí se vytvořit podklad pro odvolání již předaných dat.

**Vstupy:** AsyncSession a user_id; potvrzení požadavku řeší root router.

**Výstup:** revoked=True, počet smazaných balíčků, optional revocation_package/reason a donor/code podle dostupnosti identity.

**Postup a větve:** Nejprve odvolá obecný darovací souhlas přes ConsentService s jeho vlastním commitem. Pak vypne nastavení, zkusí smazat ready/building data, odvolá aktivní identitu a nový sdílený helper požádá o .gbrevoke; nakonec commitne. Chybějící identita má vlastní null důvod.

**Vedlejší účinky:** Odvolání souhlasu a audit, DB změny, výmaz datových souborů, možný nový odvolací archiv a log.

**Chyby a meze:** Obecný souhlas již může být trvale odvolaný při pozdější chybě. Helper mapuje chyby svého try na outbox_unwritable; finální commit může selhat. Souhlas cycle se touto funkcí sám neodvolává, ale obecné darování skončí. Sent objekty zde nevybírá mezi ready/building; atomické zastavení builderu a výmaz všech vnějších kopií neslibuje.

**Volající a souvislosti:** Revoke API. Vnější DELETE a odeslání odvolací zprávy zajišťuje samostatně Root20 odesli_odvolani, případně příjemcovo zpracování ručně předaného podkladu.

**Čas a souběh:** Nepoužívá builder semafor/300s/25MB/globální strop. Úspěšná místní revokace není doručení nebo potvrzení výmazu u výzkumníka; filesystem a DB zůstávají oddělené.

<a id="symbol-e8c908bc5d3139cb"></a>

### `due_uzivatele`

**ID:** `SYMBOL-e8c908bc5d3139cb` · **Zdroj:** `backend/services/donation/sluzba.py:873–878`.

```python
async def due_uzivatele(db: AsyncSession, limit: int=3) -> list[int]:
```

**Účel:** Vybere uživatele, kterým již nastal plánovaný termín.

**Vstupy:** AsyncSession a limit default 3.

**Výstup:** List user_id.

**Postup a větve:** SELECT enabled True a next_due_at <= nynější UTC, ORDER BY next_due_at, LIMIT.

**Vedlejší účinky:** SQL SELECT.

**Chyby a meze:** Sám nekontroluje platnost souhlasu, server dostupnost nebo existenci jiného building; kontroly následují v monitoru/builderu. Pořadí shodných termínů nemá druhý klíč.

**Volající a souvislosti:** donation_export_monitor v root scope.

**Čas a souběh:** Bez SKIP LOCKED/FOR UPDATE zde; monitor má samostatný advisory lock pro svůj tick, ne jednotný zámek všech HTTP staveb.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ nebo výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `logger` | `get_logger(__name__)` | Modulový strukturovaný logger; popsané služby uvádějí typ chyby a provozní ID, nikoli tajný obsah. |
| `<module>` | `R_NO_IDENTITY` | `"no_identity"  # ⚠️ doplněno k §7 (odvolání bez dřívější identity)` | Lokální reason no_identity pro chybějící aktivní identitu při přípravě/odvolání. |
| `<module>` | `MAX_PULENI` | `6` | Šest velikostních pokusů; po posledním snížení se 1875 již nepoužije. |
| `<module>` | `_semafory` | `dict[int, asyncio.Semaphore]` | Paměťový registr semaforů podle aktuální loop ID, ne meziprocesový zámek. |

## Modul `odchozi`

[`MaloMista`](#symbol-718d1f166961efe0) · [`NelzeZapsat`](#symbol-ecc6acaa137f19eb) · [`koren`](#symbol-c30f806cbcfb64a4) · [`slozka_uzivatele`](#symbol-a2a4d531fe1e9ea7) · [`cesta_souboru`](#symbol-c6c81bc17475b53f) · [`volne_misto`](#symbol-a2b7b946738b5a69) · [`celkova_velikost`](#symbol-6c348a58d2e1eea3) · [`zapis_atomicky`](#symbol-7ffe4ed723221a28) · [`smaz`](#symbol-ddc4d31c22b59156) · [`precti`](#symbol-08b2d06022be02ac) · [`uklid_tmp`](#symbol-95160d15373047a0)

<a id="symbol-718d1f166961efe0"></a>
### `MaloMista`

**ID:** `SYMBOL-718d1f166961efe0` · **Zdroj:** `backend/services/donation/odchozi.py:21` · **Konec těla:** 22

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
class MaloMista(Exception):
```

**Účel:** Rozlišuje nedostatek volného místa od jiných chyb zápisu.

**Vstupy a předpoklady:** Dědí standardní Exception bez vlastního explicitního konstruktoru.

**Výstup:** Výjimka používaná při porušení minimální diskové rezervy.

**Postup a větve:** Pouhá deklarace podtřídy.

**Vedlejší účinky:** Žádný I/O při definici.

**Chyby a meze:** Sama nic nemaže ani neopravuje; hodnota zprávy může být počet volných bajtů.

**Volající a návaznosti:** zapis_atomicky, zachycení v _postav a odvolat.

**Čas a souběh:** Nezaručuje, že souběžný proces nezmění volné místo po kontrole.

<a id="symbol-ecc6acaa137f19eb"></a>
### `NelzeZapsat`

**ID:** `SYMBOL-ecc6acaa137f19eb` · **Zdroj:** `backend/services/donation/odchozi.py:25` · **Konec těla:** 26

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
class NelzeZapsat(Exception):
```

**Účel:** Označí chybu vytvoření složky, odečtu místa nebo zápisu.

**Vstupy a předpoklady:** Standardní Exception bez vlastního explicitního konstruktoru.

**Výstup:** Výjimka s obecným typem příčiny.

**Postup a větve:** Pouhá podtřída, zdrojové OSError se předávají přes chaining.

**Vedlejší účinky:** Žádný I/O při definici.

**Chyby a meze:** Není transakční rollback databáze nebo potvrzení, že nezůstal dílčí soubor.

**Volající a návaznosti:** zapis_atomicky; orchestrace ji mapuje na stav balíčku.

**Čas a souběh:** Synchronní chybová značka pro konkrétní operaci.

<a id="symbol-c30f806cbcfb64a4"></a>
### `koren`

**ID:** `SYMBOL-c30f806cbcfb64a4` · **Zdroj:** `backend/services/donation/odchozi.py:29` · **Konec těla:** 33

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def koren() -> str:
```

**Účel:** Vybere kořen souborového outboxu.

**Vstupy a předpoklady:** settings.donation_outbox_dir a upload_dir.

**Výstup:** Absolutní cesta nakonfigurovaného outboxu nebo sourozence upload_dir/donation_outbox.

**Postup a větve:** Explicitní hodnotu absolutizuje; jinak absolutní upload_dir, jeho rodič a donation_outbox.

**Vedlejší účinky:** Jen čtení konfiguračních objektů a výpočet cesty.

**Chyby a meze:** Tvrzení komentáře nikdy pod upload_dir neplatí jako kontrola explicitního nastavení; kód neověřuje vztah obou cest. Nečte aktuální oprávnění služby.

**Volající a návaznosti:** Všechny outbox helpery.

**Čas a souběh:** Vrací konfiguraci procesu v okamžiku volání, ne důkaz skutečného serverového umístění.

<a id="symbol-a2a4d531fe1e9ea7"></a>
### `slozka_uzivatele`

**ID:** `SYMBOL-a2a4d531fe1e9ea7` · **Zdroj:** `backend/services/donation/odchozi.py:36` · **Konec těla:** 37

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def slozka_uzivatele(user_id: int) -> str:
```

**Účel:** Oddělí outbox soubory podle číselného vlastníka.

**Vstupy a předpoklady:** user_id převoditelný na int.

**Výstup:** Cesta kořen/str(int(user_id)).

**Postup a větve:** Spojí koren a normalizované číslo.

**Vedlejší účinky:** Bez vytvoření složky.

**Chyby a meze:** Převod int může selhat; samostatně nekontroluje přihlášeného vlastníka nebo kladnost ID.

**Volající a návaznosti:** cesta_souboru, zapis_atomicky a uklid_tmp.

**Čas a souběh:** Není zámek ani obnova vlastnického oprávnění při více procesech.

<a id="symbol-c6c81bc17475b53f"></a>
### `cesta_souboru`

**ID:** `SYMBOL-c6c81bc17475b53f` · **Zdroj:** `backend/services/donation/odchozi.py:40` · **Konec těla:** 43

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def cesta_souboru(user_id: int, file_name: str) -> str:
```

**Účel:** Sestaví cestu souboru při základní kontrole názvu.

**Vstupy a předpoklady:** user_id a neprázdný file_name.

**Výstup:** Cesta ve složce uživatele, jinak ValueError.

**Postup a větve:** Vyžaduje basename(file_name)==file_name a neprázdný text, potom join.

**Vedlejší účinky:** Pouze výpočet, žádné otevření souboru.

**Chyby a meze:** Tento guard neodmítá všechny zvláštní basename hodnoty, například samotné ..; běžní callery používají generované UUID názvy. Nejde o nezávislý audit symlinků nebo autorizace.

**Volající a návaznosti:** zapis_atomicky, smaz a precti.

**Čas a souběh:** Kontrola názvu a pozdější otevření nejsou atomický filesystem bezpečnostní zámek.

<a id="symbol-a2b7b946738b5a69"></a>
### `volne_misto`

**ID:** `SYMBOL-a2b7b946738b5a69` · **Zdroj:** `backend/services/donation/odchozi.py:46` · **Konec těla:** 51

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def volne_misto(cesta: str) -> Optional[int]:
```

**Účel:** Pokusí se zjistit volné bajty cílového disku.

**Vstupy a předpoklady:** Cesta složky.

**Výstup:** Počet volných bajtů nebo None při OSError.

**Postup a větve:** os.makedirs exist_ok, poté shutil.disk_usage(cesta).free.

**Vedlejší účinky:** Může vytvořit složku i při pouhém zjištění místa.

**Chyby a meze:** OSError se potlačí do None; neurčuje podrobnou příčinu nebo kapacitu kvóty všech budoucích zápisů.

**Volající a návaznosti:** zapis_atomicky.

**Čas a souběh:** Bodový odečet před zápisem bez rezervace místa proti jiným procesům.

<a id="symbol-6c348a58d2e1eea3"></a>
### `celkova_velikost`

**ID:** `SYMBOL-6c348a58d2e1eea3` · **Zdroj:** `backend/services/donation/odchozi.py:54` · **Konec těla:** 62

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def celkova_velikost() -> int:
```

**Účel:** Sečte velikosti všech nalezených souborů outboxu.

**Vstupy a předpoklady:** Kořen z konfigurace.

**Výstup:** Int součet bajtů.

**Postup a větve:** os.walk celého kořene a getsize jednotlivých souborů, OSError u velikosti přeskočí.

**Vedlejší účinky:** Čte metadata souborového systému.

**Chyby a meze:** Zahrnuje náhledy, tmp i osiřelé soubory, nejen databázově ready balíčky. Vynechané chyby a souběžné změny mohou součet snížit nebo změnit; není garantovaná kvóta.

**Volající a návaznosti:** _postav před kontrolou globálního limitu.

**Čas a souběh:** Žádný zámek nad součtem a následujícím zápisem.

<a id="symbol-7ffe4ed723221a28"></a>
### `zapis_atomicky`

**ID:** `SYMBOL-7ffe4ed723221a28` · **Zdroj:** `backend/services/donation/odchozi.py:65` · **Konec těla:** 91

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def zapis_atomicky(user_id: int, file_name: str, data: bytes) -> str:
```

**Účel:** Zapíše jedny bajty přes dočasný soubor a přejmenování.

**Vstupy a předpoklady:** user_id, file_name a bytes data.

**Výstup:** Cesta cílového souboru.

**Postup a větve:** Vytvořit složku, odečíst volno, vyžadovat volno−len(data) >= minimum. Otevřít cíl.tmp wb, write/flush/fsync souboru, os.replace na cíl. Při OSError pokus smazat tmp a NelzeZapsat.

**Vedlejší účinky:** Zápis souboru a případné přepsání existujícího cíle.

**Chyby a meze:** MaloMista, NelzeZapsat a ValueError názvu; nevytváří vlastní chmod ani fsync rodičovského adresáře. Dva soubory balíčku a DB nejsou jednou atomickou transakcí.

**Volající a návaznosti:** Přímo sluzba._postav pro šifrovaný datový soubor a nešifrovaný náhled; sluzba.vyrob_odvolaci_balicek pro .gbrevoke. Odvolat a sender odesli_odvolani tuto druhou cestu používají nepřímo.

**Čas a souběh:** Atomické přejmenování jednotlivého souboru není rezervace místa, globální zámek ani zrušení již běžícího threadu při timeoutu.

<a id="symbol-ddc4d31c22b59156"></a>
### `smaz`

**ID:** `SYMBOL-ddc4d31c22b59156` · **Zdroj:** `backend/services/donation/odchozi.py:94` · **Konec těla:** 105

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def smaz(user_id: int, file_name: Optional[str]) -> bool:
```

**Účel:** Pokusí se odstranit jeden soubor a vrátí výsledek.

**Vstupy a předpoklady:** user_id a volitelný file_name.

**Výstup:** True při prázdném názvu, úspěšném výmazu nebo FileNotFoundError; jinak False.

**Postup a větve:** os.remove kontrolované cesty; OSError/ValueError loguje pouze typ chyby a user_id.

**Vedlejší účinky:** Maže soubor, při chybě může logovat.

**Chyby a meze:** False není vyhozená výjimka; některý caller přesto může označit DB řádek deleted. Výmaz databáze a disku proto nejsou automaticky stejný důkaz.

**Volající a návaznosti:** _postav cleanup, _rotace, odvolat a root API delete.

**Čas a souběh:** Soubor může být souběžně čten nebo vytvořen; helper nesdílí DB transakci.

<a id="symbol-08b2d06022be02ac"></a>
### `precti`

**ID:** `SYMBOL-08b2d06022be02ac` · **Zdroj:** `backend/services/donation/odchozi.py:108` · **Konec těla:** 113

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def precti(user_id: int, file_name: str) -> Optional[bytes]:
```

**Účel:** Načte celý dostupný outbox soubor do paměti.

**Vstupy a předpoklady:** user_id a file_name.

**Výstup:** bytes nebo None při OSError/ValueError.

**Postup a větve:** Kontrolovaná cesta, rb a f.read bez dílčího streamování.

**Vedlejší účinky:** Filesystem čtení a alokace celého souboru.

**Chyby a meze:** Neprovádí hash, velikostní limit, decrypt ani potvrzení příjemce; None nerozlišuje chybějící soubor a jinou chybu.

**Volající a návaznosti:** Root API download a lokální preview čtení podle calleru.

**Čas a souběh:** Výsledek je okamžitý obsah souboru, ne záruka následného doručení klientovi.

<a id="symbol-95160d15373047a0"></a>
### `uklid_tmp`

**ID:** `SYMBOL-95160d15373047a0` · **Zdroj:** `backend/services/donation/odchozi.py:116` · **Konec těla:** 123

**Pravidla:** [CALC-DONATION-LIFECYCLE](../../technika/darovani-dat-balicky.md#calc-donation-lifecycle)

```python
def uklid_tmp(user_id: int) -> None:
```

**Účel:** Pokusí se odstranit všechny .tmp soubory uživatele.

**Vstupy a předpoklady:** user_id a jeho outbox složka.

**Výstup:** None.

**Postup a větve:** os.listdir a os.remove pro názvy končící .tmp; vnější OSError potlačí.

**Vedlejší účinky:** Maže dočasné soubory; při první chybě může přeskočit další položky.

**Chyby a meze:** Neřeší osiřelé finální soubory nebo building DB řádky. Probíhající thread nemusí být timeoutem zastaven; cleanup není obecná záruka absence zbytků.

**Volající a návaznosti:** postav_balicek pouze po zachyceném timeoutu nebo jiné Exception a po opuštění semaforu. Běžný návrat výsledku z try tuto větev přeskočí.

**Čas a souběh:** Bez ověření stáří nebo vlastnictví konkrétního běhu; při více procesech nesdílí zámek.

### Datová pole a konstanty modulu

| Vlastník | Pole | Typ / výchozí deklarace | Význam |
|---|---|---|---|
| `<module>` | `logger` | `get_logger(__name__)` | Modulový strukturovaný logger; popsané služby uvádějí typ chyby a provozní ID, nikoli tajný obsah. |

## Důkazní vrstva a další ověření

Přesné source SHA a UTF-8 byte rozsahy každé definice jsou součástí pracovního manifestu; zde se neprezentují jako nový runtime důkaz. Ručně odvozené příklady nebyly vykonány. Pro propojení s produktem platí společný technický tok, pro stav sestavení a nasazení [evidence vydání](../../zmeny/vydani.md).
