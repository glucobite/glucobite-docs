# Ověření e-mailu: reference funkcí a konstant

[Technický průchod](../../technika/overeni-emailu-a-vymaz-pozvanek.md) · [Autentizace](autentizace.md) · [Pozvánky](domacnost-pozvanky.md) · [API](../../api/autentizace.md#overeni-emailu)

E-mailová služba připravuje, podepisuje a odesílá ověřovací odkaz. Endpoint potvrdí adresu aktivního účtu; úklidový helper odstraňuje vazby účtu z uchovaných pozvánek. Jednotlivé karty oddělují vstupy, výsledek, chyby a návaznosti těchto kroků.


<a id="symbol-81aef8ce0b8763bc"></a>
## `_klic`

**ID:** `SYMBOL-81aef8ce0b8763bc` · **Zdroj:** `backend/services/email_verification_service.py:54–55`.

```python
def _klic() -> bytes:
```

**Účel:** Oddělí podpisový klíč e-mailových odkazů od ostatního použití společného tajemství.

**Vstupy:** Aktuální settings.jwt_secret_key jako UTF-8 a pevná doména _DOMENA.

**Výsledek:** Bytes HMAC-SHA256 digest, nikoli hex text.

**Postup:** Spočítá HMAC nad doménou glucobite-email-verify-v1 s JWT secret jako klíčem.

**Účinky:** Pouze čte nastavení; neukládá token ani klíč.

**Chyby a meze:** Není zde vlastní zachycení chyb nastavení nebo převodu. Oddělení domény nenahrazuje ochranu společného tajemství.

**Volající a návaznosti:** _podpis; použitý klíč mění platnost všech dříve vydaných e-mailových odkazů.

**Čas a životní cyklus:** Vypočte se při každém volání; nejde o samostatný JWT podpis.




<a id="symbol-abb3248b5617d779"></a>
## `_podpis`

**ID:** `SYMBOL-abb3248b5617d779` · **Zdroj:** `backend/services/email_verification_service.py:62–64`.

```python
def _podpis(uid: int, email: str, exp: int) -> str:
```

**Účel:** Naváže ověřovací odkaz na identitu účtu, normalizovaný e-mail a okamžik expirace.

**Vstupy:** uid, email a exp; e-mail se stripne a převede na malá písmena, uid i exp na int.

**Výsledek:** 64znakový malý hexadecimální HMAC-SHA256.

**Postup:** Podepíše UTF-8 email-verify-v1|uid|normalizovaný_email|exp pomocí _klic.

**Účinky:** Žádná databáze ani síť; používá aktuální tajemství.

**Chyby a meze:** Změna pouze velikosti písmen či krajních mezer nezmění normalizovaný e-mail. Konverzní chyby se zde nezachycují.

**Volající a návaznosti:** vytvor_token a token_plati_pro; aktuální e-mail dodává ověřující endpoint z User.

**Čas a životní cyklus:** Podpis je deterministický pro stejné vstupy; neobsahuje náhodný nonce.




<a id="symbol-64de0b1c08cae966"></a>
## `vytvor_token`

**ID:** `SYMBOL-64de0b1c08cae966` · **Zdroj:** `backend/services/email_verification_service.py:67–69`.

```python
def vytvor_token(uid: int, email: str, ted: Optional[float] = None) -> str:
```

**Účel:** Sestaví text odkazu pro ověření e-mailu.

**Vstupy:** uid a email, volitelný ted v sekundách; jinak time.time().

**Výsledek:** Text uid.exp.podpis.

**Postup:** exp nastaví na int(ted + PLATNOST_SEKUND), poté připojí _podpis.

**Účinky:** Při chybějícím ted čte hodiny; nic neukládá.

**Chyby a meze:** Sám nekontroluje kladné uid. Nejde o JWT ani databázově jednorázový token; jeho další přijetí kontrolují rozeber_token a token_plati_pro.

**Volající a návaznosti:** posli_overeni vytvoří token právě při přípravě zprávy.

**Čas a životní cyklus:** Sedmidenní expirace běží od tohoto výpočtu, nikoli od otevření nebo doručení zprávy.




<a id="symbol-eafa87af9498d9c8"></a>
## `rozeber_token`

**ID:** `SYMBOL-eafa87af9498d9c8` · **Zdroj:** `backend/services/email_verification_service.py:72–88`.

```python
def rozeber_token(token: str, ted: Optional[float] = None) -> Optional[tuple[int, int, str]]:
```

**Účel:** Oddělí kontrolu tvaru, rozsahu identifikátoru a času od kryptografického ověření e-mailového odkazu.

**Vstupy:** token: str ve tvaru uid.exp.podpis a volitelný ted v sekundách; bez ted použije time.time().

**Výsledek:** Trojice (uid: int, exp: int, sig: str) nebo None při rozpoznané neplatnosti. Přijetí parserem samo neprokazuje platný HMAC.

**Postup:** Ořízne celý token a rozdělí jej na přesně tři části; uid a exp převede int(). Vyžaduje 1 ≤ uid ≤ MAX_UID, kde MAX_UID = 2**31 − 1 = 2 147 483 647, a podpis přesně 64 znaků 0–9/a–f. Odmítne exp < int(ted nebo aktuální čas). Horní mez uid se prověří před případným db.get(User, uid) ve společném `_overeni_uzivatel` pro GET i POST. Tato revize mění caller kontext, ne pravidla parseru.

**Účinky:** Jen čtení hodin při chybějícím ted; žádná DB, síť, podpisová kontrola ani spotřeba tokenu.

**Chyby a meze:** Pouze úvodní strip/split a int převody uid/exp zachycují ValueError a AttributeError. TypeError například u neprázdného bytes tokenu se obecně nezachytí; převod int(ted) a čtení času leží mimo tento try. Nejde o záruku, že libovolný chybný typ nebo čas vrátí None.

**Volající a návaznosti:** token_plati_pro a nově společný `_overeni_uzivatel`, který používají GET i POST ověření. Při falsy rozboru tento helper přeskočí vlastní `db.get(User, uid)` a vrátí None; handler potom vytvoří neplatnou stránku. Tím není vyloučena práce DB dependency nebo middleware. Tato caller revize neobnovuje algoritmus parseru.

**Čas a životní cyklus:** exp == int(now) ještě projde jedním voláním. int() není kontrola čistě desítkového zápisu: například +1 nebo 01 dávají stejné uid. Podpisový helper používá int(uid), int(exp) a strip/lower e-mailu, takže ekvivalentní celočíselný zápis sám HMAC nemění. token_plati_pro parser volá znovu a může mezitím zaznamenat expiraci.



<a id="symbol-abdc150c2cd7e358"></a>
## `token_plati_pro`

**ID:** `SYMBOL-abdc150c2cd7e358` · **Zdroj:** `backend/services/email_verification_service.py:91–95`.

```python
def token_plati_pro(token: str, uid: int, email: str, ted: Optional[float] = None) -> bool:
```

**Účel:** Ověří, že časově a syntakticky přijatý token patří současnému účtu a jeho současnému normalizovanému e-mailu.

**Vstupy:** Token, uid, email a volitelný ted; uid/e-mail od endpointu pocházejí z existujícího User.

**Výsledek:** Bool.

**Postup:** Vyvolá rozeber_token, porovná uid a přes hmac.compare_digest porovná podpis s novým _podpis.

**Účinky:** Žádný zápis ani spotřeba tokenu.

**Chyby a meze:** Chybějící či expirovaný token vrátí False. Neřeší is_active ani email_verified; tyto podmínky vlastní endpoint. Chyby mimo parserem zachycené typy se neproměňují automaticky na False.

**Volající a návaznosti:** nově `_overeni_uzivatel`, používaný GET i POST ověření. Jde o změnu místa volání v auth toku, nikoli o nový algoritmický posudek podpisového helperu.

**Čas a životní cyklus:** Opakované použití platného odkazu zůstává možné; změna normalizované adresy nebo klíče jej zneplatní.




<a id="symbol-294fe056a79280ba"></a>
## `_bezi_testy`

**ID:** `SYMBOL-294fe056a79280ba` · **Zdroj:** `backend/services/email_verification_service.py:98–100`.

```python
def _bezi_testy() -> bool:
```

**Účel:** Rozpozná dvě konkrétní prostředí pytest, v nichž se má vynechat SMTP.

**Vstupy:** Proměnné prostředí PYTEST_CURRENT_TEST a PYTEST_VERSION.

**Výsledek:** Bool z jejich neprázdné hodnoty.

**Postup:** Vrátí bool(os.environ.get(...) or os.environ.get(...)).

**Účinky:** Čte prostředí procesu.

**Chyby a meze:** Nejde o univerzální detekci všech testovacích procesů; jiné prostředí bez těchto hodnot tím není rozpoznáno.

**Volající a návaznosti:** proc_nelze_poslat.

**Čas a životní cyklus:** Čte se při každé kontrole odeslání.




<a id="symbol-6e6c7d44228d79fc"></a>
## `_verejna_adresa`

**ID:** `SYMBOL-6e6c7d44228d79fc` · **Zdroj:** `backend/services/email_verification_service.py:103–106`.

```python
def _verejna_adresa() -> str:
```

**Účel:** Zvolí veřejnou základní adresu, ze které se sestaví webový ověřovací odkaz.

**Vstupy:** settings.public_base_url, jinak importní PUBLIC_BASE_URL z password_reset.

**Výsledek:** Oříznutý string bez koncových lomítek.

**Postup:** První pravdivou hodnotu vezme z Settings či fallbacku, poté strip a rstrip("/").

**Účinky:** Lazy import password_reset a čtení konfigurace.

**Chyby a meze:** Neověřuje schéma URL, dosažitelnost ani TLS. Pravdivá hodnota složená jen z mezer po strip skončí prázdná; fallback se v této větvi už nezkouší. Importní chyby zde nejsou zachycené.

**Volající a návaznosti:** odkaz a proc_nelze_poslat.

**Čas a životní cyklus:** Fallback proměnné password_reset vznikají při importu, nejde o nový reload prostředí.




<a id="symbol-b8c783df0b8035b6"></a>
## `odkaz`

**ID:** `SYMBOL-b8c783df0b8035b6` · **Zdroj:** `backend/services/email_verification_service.py:109–113`.

```python
def odkaz(token: str) -> Optional[str]:
```

**Účel:** Vytvoří úplnou URL pro otevření ověření v prohlížeči.

**Vstupy:** Text tokenu a výsledek _verejna_adresa.

**Výsledek:** None při prázdné adrese, jinak base + /api/v1/auth/verify-email?token= + quote(token).

**Postup:** Získá základní adresu, případně vrátí None, jinak sestaví pevnou cestu a URL kódování tokenu.

**Účinky:** Jen konfigurační čtení/import; žádný HTTP požadavek.

**Chyby a meze:** Token zde nekontroluje. Nevydává bearer token, nepřihlašuje a neposílá zprávu. quote používá knihovní výchozí parametry.

**Volající a návaznosti:** posli_overeni; cestu registruje auth router pod /api/v1.

**Čas a životní cyklus:** URL může obsahovat citlivý ověřovací token; vlastní logger služby jej neuvádí, což není záruka všech proxy či prohlížečových záznamů.




<a id="symbol-8dbb89732b6c28ec"></a>
## `proc_nelze_poslat`

**ID:** `SYMBOL-8dbb89732b6c28ec` · **Zdroj:** `backend/services/email_verification_service.py:116–126`.

```python
def proc_nelze_poslat() -> Optional[str]:
```

**Účel:** Vrátí první rozpoznaný důvod, proč se v této konfiguraci nemá e-mail odeslat.

**Vstupy:** smtp_nastaveno(), veřejná adresa a _bezi_testy().

**Výsledek:** smtp_not_configured, public_base_url_not_configured, running_under_pytest, jinak None.

**Postup:** Kontroluje v pevném pořadí SMTP, základní adresu a pytest.

**Účinky:** Lazy import a konfigurační čtení.

**Chyby a meze:** Důvody se nesbírají do seznamu. None není důkaz dostupnosti SMTP ani doručení; importní či konfigurační chyby zde nejsou obecně zachycené.

**Volající a návaznosti:** posli_overeni ji volá před svým try blokem.

**Čas a životní cyklus:** Kontrola před každým pokusem o zprávu.




<a id="symbol-8f39c5c063b5368b"></a>
## `posli_overeni`

**ID:** `SYMBOL-8f39c5c063b5368b` · **Zdroj:** `backend/services/email_verification_service.py:129–168`.

```python
async def posli_overeni(uid: int, email: str) -> Optional[str]:
```

**Účel:** Pokusí se poslat novému členovi domácnosti dvojjazyčnou zprávu s ověřovacím odkazem.

**Vstupy:** uid a email; SMTP nastavení password_reset, veřejná adresa a aktuální čas.

**Výsledek:** None při úspěšném návratu SMTP send, jinak rozpoznaný důvod přeskočení nebo smtp_error.

**Postup:** Před try importuje mask_email a vyhodnotí proc_nelze_poslat. Při důvodu zaloguje skip a vrátí jej. V try sestaví EmailMessage se subject GlucoBite — ověření e-mailu / e-mail verification, From/To a českým/anglickým textem. Await aiosmtplib.send používá use_tls=True a timeout=10.

**Účinky:** Síťové odeslání SMTP, čas a logy. Úspěšný log uvádí uid; chyba uid, typ a maskovanou adresu.

**Chyby a meze:** Exception uvnitř try se změní na smtp_error. Předchozí import/check jsou mimo try, proto nelze převzít komentář „nikdy nevyhazuje“ jako absolutní kontrakt. Úspěch send neprokazuje přijetí nebo přečtení zprávy člověkem.

**Volající a návaznosti:** naplanuj_overeni vytváří úlohu; register_household ji plánuje až po commitu účtu.

**Čas a životní cyklus:** Není zde retry ani trvalá fronta. Sedm dní je software platnost odkazu, nikoli provozní záruka času doručení.

**Úzké doplnění z 5. listopadu 2026:** Novější revize mění řetězcové literály textu e-mailu v argumentu `msg.set_content(...)`. Tím se může změnit znění odesílané zprávy; nejde o změnu komentáře. Přesné znění se zde nereprodukuje. Kontrola pokryla tuto změnu šablony a shodu ostatních úseků vůči bezprostředně předchozí revizi. Návaznost staršího úplného výkladu funkce na tuto předchozí revizi dosud není doložena. Uvedený starší rozsah řádků proto zůstává historickým lokátorem; současná deklarace začíná na řádku 129. Doplnění neobnovuje ověření celého současného chování funkce ani nepotvrzuje doručení e-mailu.




<a id="symbol-cf254cb64b5ec302"></a>
## `naplanuj_overeni`

**ID:** `SYMBOL-cf254cb64b5ec302` · **Zdroj:** `backend/services/email_verification_service.py:171–180`.

```python
def naplanuj_overeni(uid: int, email: str) -> None:
```

**Účel:** Oddělí dokončení registrace od asynchronního SMTP pokusu.

**Vstupy:** uid, email a právě běžící asyncio event loop.

**Výsledek:** None; vytvořenou Task volajícímu nevrací.

**Postup:** get_running_loop().create_task(posli_overeni(...)); RuntimeError zachytí a zaloguje no_event_loop. Task vloží do _bezici a při dokončení používá callback _bezici.discard.

**Účinky:** Vytvoření RAM úlohy, silná reference v globální množině a případný log.

**Chyby a meze:** Bez běžící smyčky se nic neodešle. Úloha není perzistentní; restart ji může ztratit. Callback pouze odstraňuje referenci a zde nevyzvedává výjimku úlohy.

**Volající a návaznosti:** AuthService.register_household, jen větev skutečně nového účtu po commitu; duplicitní e-mail tuto cestu nevolá.

**Čas a životní cyklus:** Registrace nečeká na SMTP a při jeho selhání se již commitnutý účet automaticky nevrací.




<a id="symbol-4c0e0500b52ce5d7"></a>

## `verify_email`

**ID:** `SYMBOL-4c0e0500b52ce5d7` · **Zdroj:** `backend/routers/auth.py:320–340`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
async def verify_email(
    token: str = "",
    _rl: None = Depends(password_reset_rate_limit),
    db: AsyncSession = Depends(get_db),
):
```

**Typ / rozhraní:** Po dokončení await vrací objekt `HTMLResponse`. Zdroj nemá návratovou anotaci; jde o pozorovaný návrat těla, nikoli o část podpisu.

**Parametry:**

- `token`: `str`; výchozí `""`. Query hodnota použitá pro společnou validaci a potvrzovací action.
- `_rl`: `None`; výchozí `Depends(password_reset_rate_limit)`. Sdílená limiter dependency.
- `db`: `AsyncSession`; výchozí `Depends(get_db)`. Session pro vyhledání uživatele.

**Účel:** Čtecí GET stránka s výzvou k potvrzení.

**Postup a větve:** Po importech escape/quote čeká na _overeni_uzivatel. None vede na neplatnou stránku. Již ověřený účet vede na hotovou stránku. Jinak tvoří výzvu a form=_OVERENI_FORM.format(token=escape(quote(token.strip(),safe=""),quote=True)).

**Výstup:** HTML 400 při neplatném výsledku, HTML 200 pro formulář nebo již ověřený účet.

**Účinky:** Ve vlastním těle nenastavuje email_verified, nevytváří audit a nevolá commit. Deleguje čtení/validaci a případné logování; limiter může měnit vlastní procesový stav.

**Chyby a meze:** Dependency může odmítnout 429 před tělem. Výjimky helperu/DB/formátování nejsou univerzálně chycené. Nejde o CSRF nebo bezpečnostní schválení.

**Volající a návaznosti:** E-mailový odkaz→GET; tlačítko z formuláře→POST stejné cesty. _overeni_uzivatel a tři response helpery.

**Čas a životní cyklus:** Otevření odkazu samo v této nové větvi příznak neověří. POST provede novou kontrolu, takže stav/platnost se mezitím mohou změnit.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-08`: Platný dosud neověřený účet dostane stránku 200 s tlačítkem; ve vlastním GET těle není nastavení příznaku, audit ani commit. `D77-AUTH-NR-09`: Platný již ověřený účet dostane hotovou stránku; neplatný token dostane 400. Neplatnost neznamená automatické přihlášení. `D77-AUTH-NR-10`: Syntetický token s okrajovými mezerami a znakem & jde při tvorbě action postupně přes strip, quote(safe="") a escape(quote=True); neočekává se neescapované připojení do HTML. Výsledek transformace se nepočítá.

<a id="symbol-b0169e250a97f8eb"></a>

## `_OVERENI_FORM`

**ID:** `SYMBOL-b0169e250a97f8eb` · **Zdroj:** `backend/routers/auth.py:268–272`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
_OVERENI_FORM = (
    "<form method=\"post\" action=\"verify-email?token={token}\" enctype=\"text/plain\">"
    "<button type=\"submit\" style=\"font-size:1.1rem;padding:.6rem 1.4rem\">"
    "Potvrdit / Confirm</button></form>"
)
```

**Typ / rozhraní:** `str`; jde o datovou deklaraci, nikoli o funkci.

**Parametry:** Žádné parametry volání; vložky popisuje postup.

**Účel:** Šablona tlačítka pro explicitní potvrzení.

**Postup a větve:** Tvoří form method=post, relativní action=verify-email?token={token}, enctype=text/plain a jediné tlačítko Potvrdit / Confirm. Neobsahuje skrytý input.

**Výstup:** str s jedním formátovacím klíčem token.

**Účinky:** Sama nic neodesílá; pouze popisuje atributy formuláře.

**Chyby a meze:** Token je v query cílové adresy. Bez skutečného prohlížeče nebo infrastruktury není doložena cesta doručení, CSRF ochrana nebo způsob logování.

**Volající a návaznosti:** GET verify_email do šablony dosadí escapovaný URL-encoded token a vloží ji do _overeni_stranka.

**Čas a životní cyklus:** Formulář sám nekontroluje expiraci; POST token znovu ověřuje.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-02`: Šablona při dosazení tokenu vytváří method=post, action=verify-email?token=… a enctype=text/plain; žádný hidden input není přítomen. Příklad je strukturální, nic se neodesílá.

<a id="symbol-af9331e13fc0de7f"></a>

## `_overeni_stranka`

**ID:** `SYMBOL-af9331e13fc0de7f` · **Zdroj:** `backend/routers/auth.py:275–279`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
def _overeni_stranka(cs: str, en: str, *, form: str = "", kod: int = 200):
```

**Typ / rozhraní:** Vrací nově vytvořený objekt `HTMLResponse`. Zdroj nemá návratovou anotaci; jde o pozorovaný návrat těla, nikoli o část podpisu.

**Parametry:**

- `cs`: `str`; povinný. Český obsah odstavce.
- `en`: `str`; povinný. Anglický obsah odstavce.
- `form`: `str`; výchozí prázdný řetězec `""`, pouze pojmenovaný argument. Volitelná vložka formuláře.
- `kod`: `int`; výchozí `200`, pouze pojmenovaný argument. HTTP status předaný HTMLResponse.

**Účel:** Vytvoření jednotné HTML odpovědi.

**Postup a větve:** Importuje HTMLResponse, provede _OVERENI_HTML.format(cs=cs,en=en,form=form), předá status_code=kod a headers={Cache-Control:no-store}.

**Výstup:** HTMLResponse se zadaným statusem a hlavičkou; výchozí status 200.

**Účinky:** Lokální import a vytvoření objektu odpovědi, žádný vlastní zápis účtu nebo commit.

**Chyby a meze:** Žádný vlastní catch nebo automatické escapování cs/en/form; neplatné vstupy/formátování/response konstrukce mohou selhat. Hlavička je zdrojově vytvořená, bez síťové zkoušky.

**Volající a návaznosti:** _overeni_neplatne, _overeni_hotovo a GET verify_email.

**Čas a životní cyklus:** Odpověď se tvoří synchronně; nevydává přihlášení, token ani doručení e-mailu.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-03`: Při vynechaných form/kod vytvoří HTMLResponse s prázdným formulářem, statusem 200 a Cache-Control:no-store; samo neescapuje dodané cs/en/form.

<a id="symbol-bb9bb275a91fd9dd"></a>

## `_overeni_neplatne`

**ID:** `SYMBOL-bb9bb275a91fd9dd` · **Zdroj:** `backend/routers/auth.py:282–288`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
def _overeni_neplatne():
```

**Typ / rozhraní:** Vrací odpověď `HTMLResponse` přes `_overeni_stranka`. Zdroj nemá návratovou anotaci; jde o pozorovaný návrat těla, nikoli o část podpisu.

**Parametry:** Žádné.

**Účel:** Obecná stránka neplatného odkazu.

**Postup a větve:** Předá pevnou českou a anglickou větu a kod=HTTP_400_BAD_REQUEST do _overeni_stranka.

**Výstup:** HTMLResponse 400, výchozí prázdný form.

**Účinky:** Pouze vytváří odpověď; neprovádí sama validaci tokenu nebo DB lookup.

**Chyby a meze:** Důvody neplatnosti nerozepisuje. Chyby delegovaného helperu nejsou zachycené.

**Volající a návaznosti:** GET/POST při None ze společného _overeni_uzivatel.

**Čas a životní cyklus:** Pevný text není důkaz skutečné expirace každého jednotlivého neplatného vstupu.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-04`: Vrátí obecnou dvojjazyčnou neplatnou stránku 400; neprovádí DB lookup a neuvádí konkrétní důvod neplatnosti.

<a id="symbol-83479dd8ddd1b330"></a>

## `_overeni_hotovo`

**ID:** `SYMBOL-83479dd8ddd1b330` · **Zdroj:** `backend/routers/auth.py:291–294`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
def _overeni_hotovo():
```

**Typ / rozhraní:** Vrací odpověď `HTMLResponse` přes `_overeni_stranka`. Zdroj nemá návratovou anotaci; jde o pozorovaný návrat těla, nikoli o část podpisu.

**Parametry:** Žádné.

**Účel:** Hotová stránka pro ověřený účet.

**Postup a větve:** Předá pevné dvojjazyčné věty do _overeni_stranka bez kod, tedy s výchozím 200 a bez formuláře.

**Výstup:** HTMLResponse 200 s větou o ověřeném e-mailu.

**Účinky:** Sama nezapisuje email_verified, audit ani commit.

**Chyby a meze:** Text výsledku nenahrazuje validaci volajícího; chyby pomocné tvorby odpovědi se nechytají.

**Volající a návaznosti:** GET již ověřeného účtu; POST po zápisu nebo již ověřeného účtu.

**Čas a životní cyklus:** Není automatické přihlášení ani udělení role/souhlasu.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-05`: Vrátí hotovou stránku 200; neprovádí samo změnu email_verified ani audit.

<a id="symbol-4bdbd37caf727fec"></a>

## `_overeni_uzivatel`

**ID:** `SYMBOL-4bdbd37caf727fec` · **Zdroj:** `backend/routers/auth.py:297–307`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
async def _overeni_uzivatel(db: AsyncSession, token: str):
```

**Typ / rozhraní:** Po dokončení await vrací objekt uživatele nebo `None`. Zdroj nemá návratovou anotaci; jde o pozorovaný návrat těla, nikoli o část podpisu.

**Parametry:**

- `db`: `AsyncSession`; povinný. Předaná databázová session; skutečná DB se při dokumentaci neotevírá.
- `token`: `str`; povinný. Token k delegovanému rozboru a ověření podpisu.

**Účel:** Společné nalezení aktivního uživatele platného odkazu.

**Postup a větve:** Importuje User a ověřovací službu, volá ev.rozeber_token(token). Jen pokud se výsledek vyhodnotí jako pravdivý, čeká na db.get(User,rozbor[0]); jinak user=None. Podmínka s postupným vyhodnocením odmítne neexistujícího nebo neaktivního uživatele, případně neshodu ev.token_plati_pro(token,user.id,user.email). Odmítnutí loguje auth.email_verification_invalid a vrací None; jinak vrací user.

**Výstup:** Při await objekt uživatele nebo None; žádná HTML odpověď.

**Účinky:** Může číst DB a logovat obecný štítek neplatnosti. Nevlastní zápis příznaku, audit nebo commit.

**Chyby a meze:** Není zde vlastní catch. Chyby parseru/importu/DB/podpisového helperu se obecně nepřevádějí na None. Algoritmy služeb mají oddělené posudky.

**Volající a návaznosti:** GET verify_email a POST verify_email_confirm. Parser a token_plati_pro jsou závislosti, jejich body zde nejsou znovu kontrolované.

**Čas a životní cyklus:** Token se kontroluje při každém volání GET i POST; nejde o spotřebu nonce nebo uchování výsledku mezi požadavky.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-06`: Při falsy rozboru tokenu se db.get nevolá a výsledek je None; při neaktivním účtu se kontrola podpisu díky short-circuit nemusí provést. `D77-AUTH-NR-07`: Při aktivním nalezeném uživateli, ale neshodném token_plati_pro, helper zaloguje obecnou neplatnost a vrátí None. Chyba db.get nemá v tomto helperu vlastní catch.

<a id="symbol-128e9f2ec9be1d63"></a>

## `verify_email_confirm`

**ID:** `SYMBOL-128e9f2ec9be1d63` · **Zdroj:** `backend/routers/auth.py:353–370`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
async def verify_email_confirm(
    request: Request,
    token: str = "",
    _rl: None = Depends(password_reset_rate_limit),
    db: AsyncSession = Depends(get_db),
):
```

**Typ / rozhraní:** Po dokončení await vrací objekt `HTMLResponse`. Zdroj nemá návratovou anotaci; jde o pozorovaný návrat těla, nikoli o část podpisu.

**Parametry:**

- `request`: `Request`; povinný. Z request.client.host nebo None se bere IP pro audit.
- `token`: `str`; výchozí `""`. Token nese query v action; není deklarován Form ani model těla.
- `_rl`: `None`; výchozí `Depends(password_reset_rate_limit)`. Stejná limiter dependency jako u GET.
- `db`: `AsyncSession`; výchozí `Depends(get_db)`. Session pro načtení, audit a commit.

**Účel:** POST potvrzení e-mailu po explicitním tlačítku.

**Postup a větve:** Čeká na _overeni_uzivatel; None vrátí neplatnou stránku. Jen pokud není email_verified, nastaví True, vytvoří AuditRepository(db), vezme IP z request.client.host nebo None, čeká na audit.create(action=auth.email_verified,user_id=user.id,ip_address=ip), čeká na db.commit a loguje auth.email_verified. Nakonec vrátí _overeni_hotovo.

**Výstup:** HTML 400 při neplatném výsledku; HTML 200 po úspěšné větvi nebo při již ověřeném účtu.

**Účinky:** Mění příznak a přidává audit v session, provádí commit. Při již ověřeném účtu vlastní zápis/audit/commit přeskočí.

**Chyby a meze:** Nezachytává výjimky, neprovádí vlastní rollback ani explicitně nezamyká řádek. Chyba auditu/commitu se může propagovat a nelze slíbit jediný audit při souběhu. Rate dependency může vrátit 429.

**Volající a návaznosti:** POST /api/v1/auth/verify-email, vytvořený formulářem GET; používá stejné tokenové/response helpery.

**Čas a životní cyklus:** Po await auditu následuje commit, až pak log a hotová odpověď. Nevydává přihlášení nebo souhlas a neodvolává staré odkazy.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-11`: Dosud neověřený platný aktivní účet nastaví příznak, čeká na vytvoření auditu a db.commit a až poté vrací hotovou stránku. `D77-AUTH-NR-12`: Již ověřený účet přeskočí příznak/audit/commit a vrátí hotovou stránku; validace tokenu předchází této větvi. `D77-AUTH-NR-13`: Chyba vytvoření auditu nebo commitu se zde univerzálně nechytá; hotová stránka v tomto průchodu nenásleduje. Není prokázáno chování DB rollbacku nebo souběžných požadavků. `D77-AUTH-NR-16`: GET a POST deklarují tentýž password_reset_rate_limit; oba tak mohou narazit na stejnou sdílenou kontrolu před vlastním handlerem. Žádný skutečný HTTP požadavek se neprovádí.

<a id="symbol-77326bacc982de78"></a>
## `resend_verification`

**ID:** `SYMBOL-77326bacc982de78` · **Zdroj:** `backend/routers/auth.py:372–416`.

```python
async def resend_verification(_rl: None = Depends(password_reset_request_rate_limit), current_user=Depends(get_current_user))
```

**Účel a vstupy:** Přihlášený aktivní účet požádá o další odkaz pro svou současnou adresu. Router /auth pod /api/v1 dává **POST /api/v1/auth/resend-verification**, identitu `API-62ffb844e6c24dc8`. Nemá deklarovaný vstupní model těla ani parametr pro cizí UID či e-mail; příjemce bere z přihlášeného účtu. Běžný Bearer; device JWT je odmítnutý. Limiter sdílí s žádostí o reset bucket `pwreset_req`, **3 přijaté pokusy / 60 sekund/IP v procesu**. GET potvrzení má jiný bucket 5 / 60. Flag EMAIL_VERIFICATION_ENABLED handler nečte.

**Algoritmus a výstup:** Již ověřený vrátí 200 `already_verified` bez kontroly SMTP. Jinak proc_nelze_poslat kontroluje SMTP, veřejnou URL a pytest. Důvod kromě running_under_pytest vede na 503 s logem. Globální HTTP handler rozbalí error/reason/message do kořene JSON se status_code. Bez blokujícího důvodu nejprve provede `verification_resend_account_limit(current_user.id, current_user.email)` se dvěma oddělenými hodinovými klíči (účet a otisk upravené adresy, každý tři průchody v procesu), teprve poté zavolá naplanuj_overeni a ihned vrátí 200 `scheduled` bez čekání na SMTP. Při odmítnutí druhého klíče se průchod prvního nevrací; obě kontroly netvoří jednu transakci. Toto doplnění dokládá omezené čtení volání a limiteru, nikoli novou úplnou revizi handleru. Nejde o SMTP výsledek nebo doručení.

**Účinky a transakce:** Handler nemění email_verified, nemá vlastní audit potvrzení nebo commit a neuděluje login, roli či souhlas. Auth dependency čte účet, get_db session zavírá. Plánuje úlohu v paměti se silnou referencí; bez trvalé fronty, automatického retry, nonce, odvolání starých odkazů nebo záruky jediné zprávy při souběhu. Příznak ověření nyní mění až platný POST po stisku Potvrdit; GET pouze zobrazí stránku. Úzký kontext této revize také dokládá nové volání `verification_resend_account_limit` před plánováním zprávy; vlastní algoritmy limiteru zůstávají v [samostatné kartě](bezpecnost-zaklad.md). Příklady **NOT_EXECUTED**: `D77-AUTH-NR-14`: Již ověřený účet nepřejde na novou kontrolu účtu/adresy. Při nedostupné poště s blokujícím důvodem se kontrola také ještě nevolá. `D77-AUTH-NR-15`: Na připravené neověřené větvi se zavolá verification_resend_account_limit před naplanuj_overeni. Propagovaná 429 přeruší cestu před plánováním; algoritmy dvou klíčů jsou samostatný přijatelný rate balík, nikoli zde znovu provedené testy.

**Chyby, čas a souběh:** Dependencies mohou 401/429, předběžná kontrola 503; další výjimky nejsou univerzálně zachycené. Pozdější SMTP try má vlastní smtp_error a nepřepíše dřívější 200. Bez eventloopu plánovač jen loguje a vrací se. Restart může úlohu ztratit; timeout klienta nedokládá nepřijetí žádosti serverem. Chyba po zahájení není atomická transakce s odesíláním.

**Volající, příklady, stav:** AccountPage → OvereniEmailuPolozka → AccountApiClient.resendVerification → autentizovaný Dio. Ruční příklady jsou **NOT_EXECUTED**, piny a rozsah v pracovní evidenci. Staré tokenové helpery mají své původní karty; tento nový caller není jejich plošná obnova. [API](../../api/autentizace.md#poslat-overeni-znovu) · [Mobilní reference](../mobile/overeni-emailu.md) · [Technický tok](../../technika/overeni-emailu-a-vymaz-pozvanek.md#poslat-overeni-znovu).

<a id="symbol-65d91d0112524229"></a>
## `anonymizuj_po_vymazu_uctu`

**ID:** `SYMBOL-65d91d0112524229` · **Zdroj:** `backend/services/household_invite_service.py:181–230`.

```python
async def anonymizuj_po_vymazu_uctu(db: AsyncSession, uid: int) -> dict[str, int]:
```

**Účel:** Odstraní přímé číselné vazby mazaného účtu a vybrané poznámky z uchovaných pozvánek, aniž by znovu zpřístupnila použitý kód.

**Vstupy:** AsyncSession a uid mazaného účtu, společný aktuální UTC okamžik.

**Výsledek:** Dict pouzite_clenem, zrusene_aktivni, vydane_spravcem, zrusene_spravcem; každá hodnota int(rowcount or 0).

**Postup:** Čtyři seřazené UPDATE: (1) used_by==uid nastaví used_by=None, note=None, used_at=coalesce(used_at,now); (2) created_by==uid a used_by/used_at/revoked_at všechny NULL nastaví revoked_at=now; (3) created_by==uid vynuluje created_by a note; (4) revoked_by==uid vynuluje revoked_by.

**Účinky:** SQL změny se synchronize_session=False; neprovádí vlastní commit a neodstraňuje řádky pozvánek.

**Chyby a meze:** Druhá podmínka nemá expires_at a zahrne i prošlé nepoužité pozvánky. Čtyři počty se mohou překrývat, nejsou počtem unikátních řádků. None se změní na 0, záporná hodnota se neclampuje. Výjimky přecházejí volajícímu.

**Volající a návaznosti:** DataSubjectService.hard_delete mezi user-owned DELETE a DELETE User, ve společném try/commit/rollback. stav_pozvanky nyní považuje used_at za dostatečný znak used.

**Čas a životní cyklus:** Coalesce zachová existující čas nebo doplní chybějící; stav used má přednost před revoked. Programový název anonymizace není právní ověření úplné anonymity.




<a id="symbol-d3a09eee9f51aba1"></a>
## `PLATNOST_SEKUND`

**ID:** `SYMBOL-d3a09eee9f51aba1` · **Zdroj:** `backend/services/email_verification_service.py:42–42`.

```python
PLATNOST_SEKUND = 7 * 24 * 3600
```

**Účel:** Určuje sedmidenní kódovou platnost ověřovacího odkazu.

**Vstupy:** Bez vstupních parametrů; pojmenovaná deklarace modulu.

**Výsledek:** 604800 sekund (7 * 24 * 3600)

**Postup:** Inicializace podle doslovné deklarace; hodnota se zde za běhu nemění.

**Účinky:** Místní paměť procesu.

**Chyby a meze:** Nejde o trvalou frontu, záruku doručení ani klinickou dobu.

**Volající a návaznosti:** vytvor_token

**Čas a životní cyklus:** Inicializuje se při importu modulu v procesu.




<a id="symbol-96949f44e6a39895"></a>
## `_DOMENA`

**ID:** `SYMBOL-96949f44e6a39895` · **Zdroj:** `backend/services/email_verification_service.py:43–43`.

```python
_DOMENA = b"glucobite-email-verify-v1"
```

**Účel:** Odděluje odvozený HMAC klíč pro tento druh odkazu.

**Vstupy:** Bez vstupních parametrů; pojmenovaná deklarace modulu.

**Výsledek:** bytes b"glucobite-email-verify-v1"

**Postup:** Inicializace podle doslovné deklarace; hodnota se zde za běhu nemění.

**Účinky:** Místní paměť procesu.

**Chyby a meze:** Samotná hodnota neprovádí SMTP ani kontrolu tokenu.

**Volající a návaznosti:** _klic

**Čas a životní cyklus:** Inicializuje se při importu modulu v procesu.




<a id="symbol-3983689ce30afa0d"></a>
## `DUVOD_SMTP`

**ID:** `SYMBOL-3983689ce30afa0d` · **Zdroj:** `backend/services/email_verification_service.py:46–46`.

```python
DUVOD_SMTP = "smtp_not_configured"
```

**Účel:** Pojmenovává první důvod přeskočení při chybějící SMTP konfiguraci.

**Vstupy:** Bez vstupních parametrů; pojmenovaná deklarace modulu.

**Výsledek:** smtp_not_configured

**Postup:** Inicializace podle doslovné deklarace; hodnota se zde za běhu nemění.

**Účinky:** Místní paměť procesu.

**Chyby a meze:** Samotná hodnota neprovádí SMTP ani kontrolu tokenu.

**Volající a návaznosti:** proc_nelze_poslat → posli_overeni log/return

**Čas a životní cyklus:** Inicializuje se při importu modulu v procesu.




<a id="symbol-0cee9e54f50f023b"></a>
## `DUVOD_ADRESA_SERVERU`

**ID:** `SYMBOL-0cee9e54f50f023b` · **Zdroj:** `backend/services/email_verification_service.py:47–47`.

```python
DUVOD_ADRESA_SERVERU = "public_base_url_not_configured"
```

**Účel:** Pojmenovává chybějící veřejnou základní adresu po úspěšné kontrole SMTP.

**Vstupy:** Bez vstupních parametrů; pojmenovaná deklarace modulu.

**Výsledek:** public_base_url_not_configured

**Postup:** Inicializace podle doslovné deklarace; hodnota se zde za běhu nemění.

**Účinky:** Místní paměť procesu.

**Chyby a meze:** Samotná hodnota neprovádí SMTP ani kontrolu tokenu.

**Volající a návaznosti:** proc_nelze_poslat → posli_overeni log/return

**Čas a životní cyklus:** Inicializuje se při importu modulu v procesu.




<a id="symbol-eb2ffe8ec92890b7"></a>
## `DUVOD_TESTY`

**ID:** `SYMBOL-eb2ffe8ec92890b7` · **Zdroj:** `backend/services/email_verification_service.py:48–48`.

```python
DUVOD_TESTY = "running_under_pytest"
```

**Účel:** Pojmenovává přeskočení při jedné ze dvou rozpoznaných pytest proměnných.

**Vstupy:** Bez vstupních parametrů; pojmenovaná deklarace modulu.

**Výsledek:** running_under_pytest

**Postup:** Inicializace podle doslovné deklarace; hodnota se zde za běhu nemění.

**Účinky:** Místní paměť procesu.

**Chyby a meze:** Samotná hodnota neprovádí SMTP ani kontrolu tokenu.

**Volající a návaznosti:** proc_nelze_poslat → posli_overeni log/return

**Čas a životní cyklus:** Inicializuje se při importu modulu v procesu.




<a id="symbol-cf902f79ddcbfa31"></a>
## `_bezici`

**ID:** `SYMBOL-cf902f79ddcbfa31` · **Zdroj:** `backend/services/email_verification_service.py:51–51`.

```python
_bezici: set[asyncio.Task] = set()
```

**Účel:** Drží silné reference na právě naplánované RAM úlohy odeslání.

**Vstupy:** Bez vstupních parametrů; pojmenovaná deklarace modulu.

**Výsledek:** set[asyncio.Task], zpočátku prázdná množina

**Postup:** Inicializace podle doslovné deklarace; později add/discard úloh.

**Účinky:** Místní paměť procesu.

**Chyby a meze:** Nejde o trvalou frontu, záruku doručení ani klinickou dobu.

**Volající a návaznosti:** naplanuj_overeni.add a done callback discard

**Čas a životní cyklus:** Inicializuje se při importu modulu v procesu.




<a id="symbol-ebfdc80924983e41"></a>
## `MAX_UID`

**ID:** `SYMBOL-ebfdc80924983e41` · **Zdroj:** `backend/services/email_verification_service.py:59–59`.

```python
MAX_UID = 2**31 - 1
```

**Účel:** Horní mez identifikátoru účtu, kterou ověřovací odkaz smí nést. Odpovídá největší hodnotě sloupce `users.id` typu PostgreSQL INTEGER (int32).

**Vstupy:** Bez vstupních parametrů; pojmenovaná deklarace modulu. Komentář na ř. 58 ji vztahuje k R3-7.

**Výsledek:** int 2147483647 (2**31 − 1).

**Postup:** Inicializace podle doslovné deklarace; hodnota se zde za běhu nemění. `rozeber_token` (ř. 83) vrátí None, když je uid větší.

**Účinky:** Místní paměť procesu.

**Chyby a meze:** Mez hlídá jen rozsah typu sloupce, ne existenci účtu ani podpis. Je zapsaná pevně: model `User` má `id: Mapped[int]` bez širšího typu a konstanta by se změně typu sloupce sama nepřizpůsobila.

**Volající a návaznosti:** [rozeber_token](#symbol-eafa87af9498d9c8); jinde v backendu se nepoužívá.

**Čas a životní cyklus:** Inicializuje se při importu modulu. Přidána commitem `c297cf509` (3. 11. 2026, R3-7); na HEAD `d11b6634b` leží na ř. 59.




<a id="symbol-3e87919c6bdf6ee0"></a>

## `_OVERENI_HTML`

**ID:** `SYMBOL-3e87919c6bdf6ee0` · **Zdroj:** `backend/routers/auth.py:258–266`. Zdrojová revize 5. 11. 2026, **NOT_EXECUTED**.

```python
_OVERENI_HTML = (
    "<!doctype html><html lang=\"cs\"><head><meta charset=\"utf-8\">"
    "<meta name=\"viewport\" content=\"width=device-width,initial-scale=1\">"
    "<meta name=\"referrer\" content=\"no-referrer\">"
    "<meta name=\"robots\" content=\"noindex\">"
    "<title>GlucoBite</title></head><body style=\"font-family:sans-serif;"
    "max-width:32rem;margin:2rem auto;padding:0 1rem\"><h1>GlucoBite</h1>"
    "<p>{cs}</p><p lang=\"en\">{en}</p>{form}</body></html>"
)
```

**Typ / rozhraní:** `str`; jde o datovou deklaraci, nikoli o funkci.

**Parametry:** Žádné parametry volání; vložky popisuje postup.

**Účel:** HTML obálka společná potvrzovacím stránkám.

**Postup a větve:** Spojené doslovné řetězce tvoří dokument s lang=cs, viewport, meta referrer=no-referrer, robots=noindex, nadpisem a vložkami cs/en/form. Nové form je samostatná HTML vložka.

**Výstup:** str používaný přes str.format(cs=…, en=…, form=…).

**Účinky:** Samotná deklarace nemá DB, síť ani změnu účtu; vykreslení deleguje HTMLResponse.

**Chyby a meze:** Vložky samy nejsou escapované touto šablonou. Chybějící format klíč může selhat; HTML metadata nejsou ověření chování prohlížeče.

**Volající a návaznosti:** _overeni_stranka; obsahy jsou dány pevnými texty a případným _OVERENI_FORM.

**Čas a životní cyklus:** Žádná doba platnosti nebo stav účtu není uložen v šabloně.

**Příklad / kontrola — NOT_EXECUTED:** `D77-AUTH-NR-01`: Šablona vyžaduje dosazení cs, en a form; obsahuje meta no-referrer/noindex. Samotná šablona neprovede ověření nebo zápis.

