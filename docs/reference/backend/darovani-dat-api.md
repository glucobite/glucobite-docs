# Darování dat: individuální handlery

[Reference](../README.md) · [Backend a hranice](../../technika/darovani-dat-backend.md) · [API](../../api/darovani-dat.md)

Každá níže uvedená jednotka má vlastní významový popis současného zdroje. Čtení a pasivní inventura nejsou spuštění aplikace, DB, migrace nebo kryptografie. Datové položky jsou doplňkové kontrakty, nezvyšují počet pojmenovaných funkcí.


<a id="symbol-a605f40343f3904e"></a>

## `_chyba`

**ID:** `SYMBOL-a605f40343f3904e` · `backend/routers/donation.py:58–62` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
def _chyba(status_code: int, code: str, message: str, reason_code: str | None = None):
```

**Účel:** Sestaví strukturovanou HTTPException darovacího routeru.

**Vstupy:** status_code:int,code/message:str a volitelný reason_code.

**Výsledek:** Objekt HTTPException; sama funkce jej nevyhodí.

**Postup:** Vloží code/message do detail, reason_code jen není-li None.

**Vedlejší účinky:** Bez logu, SQL a rollbacku.

**Chyby a meze:** V hlavní aplikaci handler balí tento dict pod error a přidává status_code; routerový docstring detail není konečný tvar HTTP těla.

**Návaznosti:** Větve všech donation endpointů a vlastnický helper.

**Čas a souběh:** Bez retry a hodin; status se vrací teprve po raise ve volajícím.

<a id="symbol-6e8a895469a4b2f9"></a>

## `_vlastni_balicek`

**ID:** `SYMBOL-6e8a895469a4b2f9` · `backend/routers/donation.py:65–70` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def _vlastni_balicek(db: AsyncSession, user_id: int, package_id: int) -> DonationPackage:
```

**Účel:** Načte balíček pouze pro jeho vlastníka.

**Vstupy:** Requestová AsyncSession, aktuální user_id a package_id:int.

**Výsledek:** DonationPackage nebo vyhozená 404 donation_package_not_found.

**Postup:** db.get podle PK, potom explicitní shoda user_id; cizí i chybějící řádek odmítá stejně.

**Vedlejší účinky:** DB čtení bez commitu či zamknutí řádku.

**Chyby a meze:** Nenahrazuje kontrolu status/filename/bytes; ta je v konkrétním endpointu. Samotná shoda vlastníka neprokazuje existenci souboru.

**Návaznosti:** Preview/download/delete a nové ruční send konkrétního balíčku. I send nejprve vrací stejnou 404 pro cizí a neexistující ID.

**Čas a souběh:** Nezamyká stav proti souběžné rotaci nebo odvolání.

<a id="symbol-e5f993957cd71ac0"></a>

## `get_status`

**ID:** `SYMBOL-e5f993957cd71ac0` · `backend/routers/donation.py:74–75` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def get_status(current_user=Depends(get_current_user), db: AsyncSession = Depends(get_db)):
```

**Účel:** Vrátí sjednocený stav darování přihlášeného účtu.

**Vstupy:** Depends(get_current_user), requestová DB; GET bez těla.

**Výsledek:** DonationStatus z await sluzba.stav, nově včetně konfigurace schránky a oddělených časů odeslání/plánu.

**Postup:** Předá jen current_user.id a DB; vlastní feature gate nepřidává. Služba rozliší configured URL, dostupnost, zapnutí, souhlas a MAX sent_at pouze datových balíčků.

**Vedlejší účinky:** Volá službu stavu; handler sám nic necommitne.

**Chyby a meze:** Handler sám výjimky neobaluje. Configured neověřuje síť, last_sent_at neověřuje import a next_send_after neslibuje skutečné doručení; chybný callee stav může vrátit nevime.

**Návaznosti:** GET /api/v1/donation/status; mobilní načtení a refresh.

**Čas a souběh:** Stav je snímek dotazu, nikoli potvrzení dokončení budoucí stavby.

<a id="symbol-c092e939f161dd38"></a>

## `put_settings`

**ID:** `SYMBOL-c092e939f161dd38` · `backend/routers/donation.py:79–89` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def put_settings(body: DonationSettingsIn, current_user=Depends(get_current_user),
                       db: AsyncSession = Depends(get_db)):
```

**Účel:** Uloží kategorie, interval a dobrovolný kontakt/domácnost přihlášeného vlastníka.

**Vstupy:** DonationSettingsIn a auth/DB závislosti.

**Výsledek:** DonationSettingsOut po službě.

**Postup:** Předá categories/interval i tři nové hodnoty do uloz_nastaveni; JadroNelzeVypnout → 422 donation_core_category_required, další ValueError → 422 donation_unknown_category.

**Vedlejší účinky:** Zápis a commit provádí služba; router nemá nový všeobecný rollback catch.

**Chyby a meze:** Vstupní e-mailové validační chyby vznikají před handlerem. Model_fields_set se nečte: None se nerozliší podle explicitní přítomnosti JSON klíče. Ostatní DB chyby propagují, server availability ani grant zde nejsou vlastní brána.

**Návaznosti:** PUT /api/v1/donation/settings; mobilní nastavení.

**Čas a souběh:** Samostatný commit ve službě, bez revize či idempotency klíče. Výsledný false opt-in maže e-mail; true+None jej zachová. Nové volby platí od dalšího sestavovaného balíčku.

<a id="symbol-53199a884b17d1d7"></a>

## `post_preview`

**ID:** `SYMBOL-53199a884b17d1d7` · `backend/routers/donation.py:93–107` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def post_preview(body: DonationPreviewIn, current_user=Depends(get_current_user),
                       db: AsyncSession = Depends(get_db)):
```

**Účel:** Spočítá dočasný náhled vybraných kategorií.

**Vstupy:** DonationPreviewIn, auth a requestová DB; limit 6 za 60 sekund podle účtu.

**Výsledek:** DonationPreviewOut nebo chyby limitu/kategorií/callee.

**Postup:** Limit je před try; nepovinné categories validuje, do nahled předá pouze categories. Kategorické chyby mapuje 422, finally await rollback.

**Vedlejší účinky:** Čte data; rollback ukončí DB práci této větve. Neukládá potvrzené nastavení.

**Chyby a meze:** Limit před try není krytý finally, interval_days se nepředává a rollback může překrýt výsledek. Nová služba čte existující zmrazená pásma, ale preview je při chybění samo nezmrazí; zvláštní cyklický souhlas může omezit účinné kategorie.

**Návaznosti:** POST /api/v1/donation/preview; průvodce před enable.

**Čas a souběh:** Vzorek není celý export ani příslib dalšího obsahu. Stavba může starší identitě pásma teprve doplnit, proto samotné preview nepotvrzuje již uložený frozen stav.

<a id="symbol-74e15369097d90a3"></a>

## `post_enable`

**ID:** `SYMBOL-74e15369097d90a3` · `backend/routers/donation.py:111–123` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def post_enable(body: DonationEnableIn, current_user=Depends(get_current_user),
                      db: AsyncSession = Depends(get_db)):
```

**Účel:** Zapne darování po samostatném udělení souhlasu.

**Vstupy:** DonationEnableIn, current_user a DB.

**Výsledek:** DonationEnableOut; při DarovaniChyba strukturovaný status/code/reason.

**Postup:** Předá kategorii, interval, potvrzení a consent_version do zapnout. Dvě kategorické chyby mapuje 422; DarovaniChyba provede rollback a raise se službovým statusem.

**Vedlejší účinky:** Služba vytváří/obnoví nastavení a identitu, může doplnit jejich pásma před commitem. Chybu pomocného zmrazení sice loguje, to však není záruka úspěšného SQL commitu při poškozené transakci. Telefonní grant/trezor tento handler nevrací.

**Chyby a meze:** Rollback catch neplatí pro všechny možné chyby. Udělení a zapnutí nejsou společná transakce s mobilem.

**Návaznosti:** POST /api/v1/donation/enable; mobilní průvodce.

**Čas a souběh:** Jednorázový kód a frozen pásma mají odlišné podmínky i timestampy. Při dříve zmrazené identitě se pásma nepočítají znovu; přerušení spojení po commitu neprokazuje neprovedené zapnutí.

<a id="symbol-115f06a587053a80"></a>

## `post_disable`

**ID:** `SYMBOL-115f06a587053a80` · `backend/routers/donation.py:127–129` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def post_disable(current_user=Depends(get_current_user), db: AsyncSession = Depends(get_db)):
```

**Účel:** Vypne automatické darování a vrátí nový stav.

**Vstupy:** Auth a requestová DB bez těla.

**Výsledek:** DonationStatus po dvou sekvenčních voláních.

**Postup:** Nejdříve await vypnout, potom nový stav s údaji o schránce. Nevolá odvolání identity ani vzdálený DELETE.

**Vedlejší účinky:** Perzistuje službové vypnutí; nezaručuje odstranění všech hotových souborů.

**Chyby a meze:** Druhé čtení může selhat po již provedeném vypnutí. Síťová chyba tedy neprokazuje, že darování zůstalo zapnuté.

**Návaznosti:** POST /api/v1/donation/disable; mobilní přepínač.

**Čas a souběh:** Vypnutí omezí nové datové odesílání při jeho další službové kontrole, nevrátí však dokončený příjem ani přeruší libovolný již běžící send. Odvolací zpráva je samostatná cesta.

<a id="symbol-e5a27e573c70869f"></a>

## `post_package`

**ID:** `SYMBOL-e5a27e573c70869f` · `backend/routers/donation.py:133–155` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def post_package(current_user=Depends(get_current_user), db: AsyncSession = Depends(get_db)):
```

**Účel:** Přijme ruční požadavek na vytvoření nového balíčku.

**Vstupy:** Auth/DB, bez těla; limit 3 za 3 600 sekund až po kontrolách dostupnosti.

**Výsledek:** 202 PackageOut pro založený záznam; ne hotové bajty.

**Postup:** Dostupnost→existující building→enabled→souhlas→limit→zaloz_balicek manual→DTO→create_task fire_and_forget postav_balicek→návrat.

**Vedlejší účinky:** Založí lokální řádek a plánuje samostatnou asynchronní stavbu. Tento handler sám HTTP do schránky nevolá; pozdější scheduler může hotový ready balíček odeslat.

**Chyby a meze:** Unavailable/building/off/consent/noidentity vrací 409 s různým kódem a důvodem. Kontrolní SELECT sám nezajišťuje unique building v DB ani atomické přijetí dvou požadavků.

**Návaznosti:** POST /api/v1/donation/packages; mobilní Vytvořit balíček.

**Čas a souběh:** HTTP 202 není ready ani sent. Builder používá vlastní session/semafor; plánovač schránky a výzkumné vyzvednutí jsou další různé události.

<a id="symbol-3aaf04e7413bdcdd"></a>

## `list_packages`

**ID:** `SYMBOL-3aaf04e7413bdcdd` · `backend/routers/donation.py:159–163` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def list_packages(current_user=Depends(get_current_user), db: AsyncSession = Depends(get_db)):
```

**Účel:** Vypíše všechna vlastní metadata balíčků.

**Vstupy:** Auth a requestová DB bez stránkovacích parametrů.

**Výsledek:** List[PackageOut] včetně nových nullable sent_at/send_error a stavů ready/sent/deleted či dalších str hodnot.

**Postup:** SELECT vlastní user_id, ORDER BY created_at DESC,id DESC, pro každou položku balicek_out. Samostatná list comprehension je doplňkový výraz, nikoli nová primární funkce.

**Vedlejší účinky:** DB čtení bez přenosu souborů.

**Chyby a meze:** Obsahuje všechny stavy a oba druhy, bez vlastního enabled filtru a bez stránkování. Sent záznam může zůstat bez místního souboru; prázdný seznam neprokazuje neexistenci vzdálených kopií.

**Návaznosti:** GET /api/v1/donation/packages; mobilní seznam.

**Čas a souběh:** Řazení má rozhodovací ID při shodě časů; není živý stream ani konzistentní s následným souborem při souběhu.

<a id="symbol-7f5e1025af069469"></a>

## `package_preview`

**ID:** `SYMBOL-7f5e1025af069469` · `backend/routers/donation.py:167–176` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def package_preview(package_id: int, current_user=Depends(get_current_user),
                          db: AsyncSession = Depends(get_db)):
```

**Účel:** Vrátí textový náhled již hotového vlastního balíčku.

**Vstupy:** package_id:int v cestě, auth a DB.

**Výsledek:** PlainTextResponse text/plain z UTF-8 preview souboru.

**Postup:** Own helper→status ready jinak 410→odvozený donation_id.preview.txt→precti→None 410→decode UTF8.

**Vedlejší účinky:** Čte celý textový soubor; nezapisuje downloaded_at.

**Chyby a meze:** 404 pro cizí/chybějící, 410 pro stav odlišný od ready či nepřítomné bajty. Také sent vrátí 410, i kdyby preview po neúspěšném úklidu ještě leželo na disku. Neplatné UTF-8 má nechráněné decode.

**Návaznosti:** GET /api/v1/donation/packages/{package_id}/preview.

**Čas a souběh:** Náhled může zaniknout rotací, odvoláním či odesláním mezi DB a diskem; ready výpis soubor nezamyká.

<a id="symbol-9c55a03478235b25"></a>

## `package_download`

**ID:** `SYMBOL-9c55a03478235b25` · `backend/routers/donation.py:180–192` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def package_download(package_id: int, current_user=Depends(get_current_user),
                           db: AsyncSession = Depends(get_db)):
```

**Účel:** Připraví stažení bajtů vlastního hotového balíčku.

**Vstupy:** package_id,auth,DB a dostupný soubor.

**Výsledek:** Response application/octet-stream s Content-Disposition filename.

**Postup:** Own helper→ready a filename→precti všechny bajty→nastav UTC downloaded_at→commit→Response.

**Vedlejší účinky:** Čtení souboru a DB zápis značky ještě před skutečným předáním odpovědi.

**Chyby a meze:** 404 pro cizí/chybějící, 410 pro nestav ready/filename/None bytes; sent nelze stáhnout touto cestou. Commit může zablokovat odpověď, downloaded_at není důkaz síťového doručení.

**Návaznosti:** GET /api/v1/donation/packages/{package_id}/download; mobilní uložení/sdílení.

**Čas a souběh:** Každý úspěšný serverový průchod aktualizuje čas. Schránkové sent a výzkumné vyzvednutí jsou jiné události; soubor/DB nejsou společně zamknuté proti souběhu.

<a id="symbol-36eaa2aaefa8804b"></a>

## `delete_package`

**ID:** `SYMBOL-36eaa2aaefa8804b` · `backend/routers/donation.py:196–206` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def delete_package(package_id: int, current_user=Depends(get_current_user),
                         db: AsyncSession = Depends(get_db)):
```

**Účel:** Zkusí odstranit místní soubory a znepřístupnit vlastní balíček.

**Vstupy:** package_id,auth a requestová DB.

**Výsledek:** 204 bez těla po DB commitu.

**Postup:** Ověří vlastníka; building → 409; požádá o lokální smazání filename i preview; pouze ready přepne na deleted a UTC čas. I sent může vrátit 204 beze změny sent stavu; vzdálené mazání tato route nevolá.

**Vedlejší účinky:** Diskové mazání před DB commitem; návratové bool obou smaz ignoruje.

**Chyby a meze:** Ignorované bool výsledky smaz znamenají, že 204 nedokazuje fyzický výmaz. Při SQL chybě mohly lokální soubory už zmizet. Tato akce neruší souhlas a nevymaže kopii ve schránce či výzkumu.

**Návaznosti:** DELETE /api/v1/donation/packages/{package_id}.

**Čas a souběh:** Disk a SQL nemají společný rollback. Neodvolává již předané kopie u výzkumníka.

<a id="symbol-4aeb2f37e36e1e2c"></a>

## `post_revoke`

**ID:** `SYMBOL-4aeb2f37e36e1e2c` · `backend/routers/donation.py:210–214` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def post_revoke(body: DonationRevokeIn, current_user=Depends(get_current_user),
                      db: AsyncSession = Depends(get_db)):
```

**Účel:** Přijme potvrzené odvolání darování vlastníka.

**Vstupy:** DonationRevokeIn,auth a DB.

**Výsledek:** DonationRevokeOut ze služby, nebo 422 confirmation_required.

**Postup:** Odmítne false confirm; jinak await odvolat bez další obecné feature gate v routeru.

**Vedlejší účinky:** Služba odvolá souhlas/identitu, vypne účet a řeší lokální ready/building i vytvoření odvolacího balíčku. Tento handler nový schránkový send automaticky nevolá.

**Chyby a meze:** Cesta je dostupná i při vypnutém feature flagu, ale tvrzení funguje vždy nepokrývá chyby DB, souborů, příjemců nebo šifrování.

**Návaznosti:** POST /api/v1/donation/revoke; mobilní odvolání.

**Čas a souběh:** Serverové revoked není potvrzení odeslání .gbrevoke. Nový POST/revocation/send vyžaduje už odvolaný stav; automatická cesta při globálním vypnutí neběží. Výzkumný výmaz musí mít samostatný důkaz.

<a id="symbol-8610f35819796a38"></a>

## `send_package`

**ID:** `SYMBOL-8610f35819796a38` · `backend/routers/donation.py:220–234` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def send_package(package_id: int, current_user=Depends(get_current_user),
                       db: AsyncSession = Depends(get_db)):
```

**Účel:** Předá explicitní požadavek vlastníka odeslat jeden ready datový balíček do přijímací schránky.

**Vstupy:** Cestový package_id:int, aktuální přihlášený uživatel a requestová AsyncSession; bez body.

**Výsledek:** DonationSendOut sent/already_sent nebo strukturovaná HTTP chyba.

**Postup:** Nejprve _vlastni_balicek, poté oddělený limit 10 / 3 600 s na účet. Await odesli_balicek v try; OdeslaniChyba mapuje její status/message/reason pod AppError.DONATION_SEND_FAILED (JSON code donation_send_failed), jinou Exception rollback/log/502 nevime.

**Vedlejší účinky:** Callee může commitnout před sítí i po příjmu, odeslat PUT a zkusit místní úklid. Router sám nevytváří export nebo grant.

**Chyby a meze:** Vlastnictví a limiter jsou před try. Known send chyba nemá routerový rollback; neočekávaná větev může také selhat při rollbacku. Chyba po PUT nevrací vzdálený příjem. Already_sent není nový healthcheck.

**Návaznosti:** POST /api/v1/donation/packages/{package_id}/send; mobilní Odeslat teď / opakování, schránkový callee vlastní rodič.

**Čas a souběh:** Limit i DB jsou lokální hranice; HTTP a FS nejsou jedna transakce. Nezamyká balíček po celou síť proti souběžnému odvolání nebo druhému send.

<a id="symbol-dc07be86d2eb5bb7"></a>

## `send_revocation`

**ID:** `SYMBOL-dc07be86d2eb5bb7` · `backend/routers/donation.py:238–251` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def send_revocation(current_user=Depends(get_current_user),
                          db: AsyncSession = Depends(get_db)):
```

**Účel:** Odešle již vytvořené odvolání a zkusí odstranit dosud dostupné datové objekty ve schránce.

**Vstupy:** Auth a DB bez těla; už odvolaný darovací stav, příslušné podklady a konfigurace schránky v callee.

**Výsledek:** DonationRevocationSendOut se samostatným výsledkem zprávy a třemi čítači vzdáleného mazání, nebo HTTP chyba.

**Postup:** Limit 5 / 3 600 s na účet před try; await odesli_odvolani. OdeslaniChyba převádí status a reason pod AppError.DONATION_SEND_FAILED (JSON code donation_send_failed), jiná Exception rollback/log pouze typu/502 nevime.

**Vedlejší účinky:** Může dodatečně vytvořit odvolací soubor, provést několik DELETE, commitnout jejich výsledky a pak PUT odvolání. Sama route nevolá první odvolání souhlasu.

**Chyby a meze:** Globální vypnutí neblokuje manuální odvolací send, ale active identita je 409 not_revoked a chybějící schránka 409. Výsledek není atomický: vzdálená data mohla být smazána před pozdější chybou zprávy.

**Návaznosti:** POST /api/v1/donation/revocation/send; mobil po POST/revoke nebo při dodatečném retry.

**Čas a souběh:** Opakování může vrátit already_sent a znovu řešit zbylé sent objekty. Stav schránky neurčuje čas výzkumného provedení odvolání; automatická cesta má vlastní flag a interval.

<a id="symbol-e2d9fb1b96104c1c"></a>

## `get_documents`

**ID:** `SYMBOL-e2d9fb1b96104c1c` · `backend/routers/donation.py:255–259` · SHA-256 `e438aabc22c56750890cebb18689ac85ab81d076ee95465edf75095ee949a908`.

```python
async def get_documents(lang: str | None = Query(default=None, max_length=16),
                        current_user=Depends(get_current_user)):
```

**Účel:** Poskytne přihlášenému uživateli aktuální lokalizované texty k darování i při vypnuté funkci.

**Vstupy:** Query lang: str nebo None, default None a strop 16; current_user auth dependency, bez DB parametru.

**Výsledek:** DonationDocumentsOut s draft/approved/unavailable, skutečným vráceným jazykem a dokumenty.

**Postup:** Předá lang do dokumenty.dokumenty; nepoužívá Accept-Language ani feature availability gate. Helper normalizuje allowlist cs/en/sk a podle potřeby fallback cs.

**Vedlejší účinky:** Helper čte bezpečné zdrojové JSON texty a může logovat nečitelný formát; žádný grant, DB commit, HTTP send nebo Markdown render.

**Chyby a meze:** Chybějící Bearer je stále 401 a příliš dlouhý query vstup validační 422. Approved není automatický právní důkaz. Helperovy chráněné parse větve nejsou obecnou garancí zachycení libovolné frameworkové chyby.

**Návaznosti:** GET /api/v1/donation/documents; mobilní stránka dokumentů a verze z backend/contracts/donation/texts.

**Čas a souběh:** Vrací načtený verzovaný snímek při požadavku. Zobrazení textu není zaznamenané udělení souhlasu ani důkaz schváleného nasazení.

## Konstanty, indexové a validační vazby

| Zdroj a vlastník | Jméno | Význam |
|---|---|---|
| `backend/routers/donation.py:53 / module` | `logger` | Modulový logger; není důkaz provedené události. |
| `backend/routers/donation.py:55 / module` | `router` | Prefix /donation; main přidává /api/v1 a společné HTTP handlery. |
