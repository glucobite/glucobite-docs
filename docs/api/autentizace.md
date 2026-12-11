# Přihlášení, heslo a přístupy zařízení

[API](README.md) · [Pole a formální kontrakty](operace/auth.md) · [Reset hesla](operace/password_reset.md) · [Technický tok](../technika/bezpecnost.md) · [Každý symbol autentizace](../reference/backend/autentizace.md)

Platnost: [snímek V1](../zmeny/vydani.md), správci klientů a backendu. Kontrola základního toku 7. října, změny odhlášení 15. října a platnosti relace 17. října 2026: těla routerů, služby, repozitáře a význam parametrů. Obnova má 137 izolovaných kontrol; [podrobné pravidlo a meze](../technika/platnost-prihlaseni-server.md). Skutečné přihlášení, e-mail ani živá DB nebyly použity. V této kapitole jsou jen syntetické ukázky.

Všechny cesty začínají `/api/v1/auth`. Těla jsou JSON. Není implementován obecný idempotency key ani cache odpovědí těchto operací. Opakování zápisů proto posuzujte jednotlivě. Všechny operace mohou kromě uvedených větví selhat při nedostupnosti DB; globální handler pak vrací obecnou serverovou chybu. Validační 422 může vzniknout již před tělem funkce.

Podrobné [chování mobilního přihlášení](../technika/prihlaseni-mobilu.md) odlišuje odpověď serveru, uložení tokenu, místní identitu a následnou obnovu monitoringu. Úspěšná odpověď serveru sama nedokládá dokončení těchto místních kroků.

## Přístup a běžný sled

Přihlášení nevyžaduje předchozí JWT. Naopak `/me`, změna hesla, seznam/vydání/odvolání tokenů potřebují běžný Bearer JWT existujícího aktivního účtu. Device JWT tato dependency odmítá. Studijní pozvánky vyžadují ještě `is_admin` a zapnutý `STUDY_MODE`. Brány souhlasů se v samotných těchto auth dependencies neprovádějí; chrání jiné konkrétní operace.

1. Klient pošle e-mail a heslo na `/login`.
2. Uloží přístupový token z odpovědi pro hlavičku `Authorization: Bearer …`; současně uchová cookie `refresh_token`.
3. `/me` načte identitu účtu. To není úplný zdravotní profil.
4. Po vypršení krátkého JWT může `/refresh` s dosud platnou cookie vydat další JWT a prodloužit tutéž obnovovací relaci; vrací její skutečný konec platnosti.
5. `/logout` zpracuje obnovovací token podle [kontraktu odhlášení](odhlaseni.md), který vymezuje i zdrojovou verzi U7. Lokální odstranění tokenů je odpovědností klienta.

Časy JWT jsou v UTC. Výchozí access platnost je 60 minut, nová refresh relace 30 dní. Při obnově se počítá dalších 30 dní s hranicí 365 dní od vzniku a bez zkracování dosavadního konce. Cookie dostane počet zbývajících sekund podle vráceného data. [Přesný výpočet a výjimky](../technika/platnost-prihlaseni-server.md) vysvětlují i neúspěšný zápis. Změna serverového JWT klíče mění také otisky refresh a reset tokenů používající společný `hash_token`.

## Přihlášení a registrace

### `POST /login`

Identita `API-a9fe6cce1db098e1`. Tělo [LoginRequest](schema/LoginRequest.md), odpověď [TokenResponse](schema/TokenResponse.md). Příklad požadavku:

```json
{"email":"ucastnik@example.invalid","password":"Synteticke-Heslo-42"}
```

Server ověří bcrypt hash. Úspěch 200 vytvoří nový refresh řádek a audit v jednom commitu, vrátí access token a refresh_expires_at (ISO UTC) a nastaví cookie HttpOnly, Secure, SameSite=Strict s dobou do konce relace. Chybné údaje vracejí obecnou 401 a auditují se; backend 1.56.5 a starší vracely obecnou 401 i neaktivnímu účtu. Backend 1.56.6 (nasazený 25. 11. 2026) i dnes nasazený backend 1.56.11 (8. 12. 2026, Sestava 1.0.0) vrací neaktivnímu účtu se správným heslem 403 s kódem `account_deactivated` v poli `error` těla odpovědi, se špatným heslem dál obecnou 401 `invalid_credentials`, takže bez hesla se o stavu účtu nic nedozví. Log neúspěšných přihlašovacích údajů obsahuje e-mail/IP, úspěšný log obsahuje user_id; nejde o anonymní evidenci. Limit je 5 pokusů/60 s/IP. Opakované úspěšné přihlášení vytváří další relaci. `email_verified` se v této kontrole nevyžaduje.

Skuteční klienti: mobilní `AuthApi`, serverový klient dohledu `BackendClient`; navazující mobilní repozitář ukládá přístup a cookie. Server tím nepotvrzuje, že je klient bezpečně uchoval.

### `POST /register`

Identita `API-d814a93629a4afd0`. [RegisterRequest](schema/RegisterRequest.md) obsahuje e-mail, heslo, případně časové pásmo, jazyk a pozvánku. Příklad studijní žádosti:

```json
{"email":"novy@example.invalid","password":"Synteticke-Heslo-42","timezone":"Europe/Prague","locale":"cs","invite_code":"synteticky-kod"}
```

Handler nejprve ořízne kód a vždy zkusí vytvořit prvního správce, pokud je server úplně prázdný; neprázdný server v této větvi žádného správce nevytvoří. V současném kódu repozitáře (R3-8) je k tomu nutný jednorázový [instalační kód](../reference/backend/instalacni-kod.md) v `invite_code`; bez něj při vypnuté veřejné i studijní registraci přijde 403 a při zapnuté žádost pokračuje běžnou cestou bez role správce. Doložený backend 1.52.0 zkouší prvního správce jen bez kódu. Se zadaným kódem nejprve zkusí registraci z platné pozvánky domácnosti. Tyto dvě větve předcházejí `ENABLE_REGISTRATION` i `STUDY_MODE`. Teprve pokud žádná z nich žádost nevyřídí, následuje veřejná registrace při `ENABLE_REGISTRATION`, jinak studijní při `STUDY_MODE`. Bez obou vrátí zadaný nepoužitelný kód 403 a žádost bez kódu 404. Při zapnuté veřejné registraci tedy neplatný household kód může skončit samostatným self-signup účtem, ne členstvím podle pozvánky. [Přesná pravidla domácnosti](domacnost.md). Limit zůstává 5/60 s/IP, heslová či strukturální validace může vrátit 422. Vyřízené větve vracejí obecnou 202 bez tokenu a bez automatického přihlášení; stejná odpověď při obsazeném e-mailu není důkazem vytvoření nového účtu ani přesně shodné doby odezvy. V prázdné first-admin větvi může neprázdné FIRST_ADMIN_EMAIL po platném instalačním kódu a heslové policy vrátit 403 při neshodě; tento výsledek již nepokračuje do dalších flagů. Rezervace je volitelná a není ověřením vlastnictví adresy.

Novému účtu vznikne profil, kategorie jídel a kopie výchozích IOB parametrů. První správce vzniká s is_admin=True; household účet správce nevytváří a nyní začíná s email_verified=False. Po commitu pouze nového household účtu naplánuje služba ověřovací e-mail, pokud má potřebnou konfiguraci. Duplicitní adresa kód nespotřebuje a novou zprávu neplánuje. Studijní účet používá email_verified=True. Popsané plánování zprávy patří household větvi; samo nemění ověření účtů vytvořených jinými registračními cestami. Samotný konfigurační příznak nezajišťuje doručení a email_verified v přečteném přihlášení není blokovací podmínka.

Studijní pozvánka se kontroluje běžným SELECT a spotřebuje následným zápisem. Chybí zamčení řádku nebo podmíněná atomická změna nepoužitého stavu. Jednorázové použití je doloženo pro následné požadavky; odolnost vůči dvěma současným registracím není touto implementací prokázána. Mobilní registrační formulář je známý klient; automatické přihlášení po 202 nelze předpokládat. Při dosažené studijní větvi samotná absence/whitespace kódu předchází lookup: audit auth.register_study_missing_invite, commit a 403 s vlastní větou. Nejde o nový účet ani spotřebu kódu. [Přesné serverové zprávy a jejich mobilní převod](../technika/registrace-reset-hlasky.md#r2-registracni-brany).

## Obnovení, odhlášení a identita

| Operace / ID | Vstup a výsledek | Účinky a opakování |
|---|---|---|
| `POST /refresh`, `API-43d75ccae7f5e721` | Cookie `refresh_token`, bez JSON hesla. 200 TokenResponse; chybějící/neplatná/odvolaná/expirovaná cookie nebo neaktivní vlastník 401. Limit 30/60 s/IP. | Nový access JWT; případné prodloužení stejného refresh řádku a commit, cookie se stejnou hodnotou a aktualizovaným Max-Age. 200 obsahuje refresh_expires_at; při selhání prodloužení zůstane původní datum. Bez rotace, po expiraci obnova neprojde. Používá mobil, jeho pozadí a dohled. |
| `POST /logout`, `API-66ebac9459f05830` | Volitelný Bearer, cookie nebo nepovinné tělo. [Úplný kontrakt a dostupnost](odhlaseni.md). | Odvolání jednoho refresh; kontrola známého vlastníka, audit podle větve, cookie po úspěšném dokončení. Access/device JWT nemění. |
| `GET /me`, `API-413f053051f94323` | Bearer, 200 [UserRead](schema/UserRead.md); neplatný přístup 401. | Pouze validace a serializace aktuálního uživatele. Bez zápisu a stránkování. Mobilní AccountApiClient a přihlašovací tok. |

Hlavička `WWW-Authenticate` vytvořená při chybě dependency se v globálním HTTP handleru ztrácí. Klient se proto nemá spoléhat jen na její přítomnost. Základní význam stavových kódů a JSON zůstává oddělený od této hlavičky.

## Změna a reset hesla

### `POST /change-password`

Identita `API-5fd9e6fcccc4dd30`; Bearer a [ChangePasswordRequest](schema/ChangePasswordRequest.md). Například:

```json
{"current_password":"Synteticke-Stare-42","new_password":"Synteticke-Nove-73"}
```

Nové heslo musí projít délkou 8–128 znaků a blocklistem. Server ověří staré a odmítne stejné nové 400; neplatná politika 422. Úspěch 200 zapíše bcrypt hash, odvolá všechny refresh tokeny a commitne audit. Stávající access a device tokeny se tím přímo neodvolají. Opakovat po úspěchu se starým heslem znamená očekávané odmítnutí. Mobilní AccountApiClient volá tuto cestu z účtu. Význam bajtového limitu bcrypt vysvětluje [bezpečnostní kapitola](../technika/bezpecnost.md).

### `POST /request-reset`

Identita `API-d5a626f490038744`; bez přihlášení, [RequestResetRequest](schema/RequestResetRequest.md), například `{"email":"ucastnik@example.invalid"}`. Limit 3/60 s/IP. Vyhledá pouze aktivního uživatele. Není-li žádný, vrátí stejnou obecnou 200 zprávu jako při nalezení.

Má-li uživatel nepoužitý, stále platný token vytvořený během posledních pěti minut, nový nevznikne a zpráva se znovu neposílá. Jinak vznikne náhodný token z 64 bajtů, do DB se uloží jeho otisk a hodinová expirace; **commit nastává před pokusem o e-mail**. Chyba SMTP se zaloguje a běžná odpověď zůstane 200. Chybějící SMTP přihlašovací údaje pošlou jen varování a helper se vrátí bez odeslání; následný log `email_sent` proto sám není důkazem doručení.

E-mail obsahuje HTTPS odkaz `/reset-password?token=…`, alternativní `glucobite://reset-password?token=…` a text tokenu pro ruční zadání. Otevření samotného odkazu není spotřebováním tokenu. Zdrojová výchozí adresa je autorská, proto nová instalace musí explicitně nastavit vlastní `PUBLIC_BASE_URL`, odesílatele a SMTP přístup. SMTP helper používá implicitní TLS (`use_tls=True`), timeout 10 s; jiné chování nelze získat samotnou změnou čísla portu.

Při nedoručení může opakování v pěti minutách skončit potlačením dalšího pokusu. Více současných žádostí nemá atomický zámek; odpověď 200 tedy ani zde neslibuje jediný vytvořený token za souběhu. Známý klient je mobilní obrazovka zapomenutého hesla.

### `POST /reset-password`

Identita `API-5c9b3fceb815e56b`; bez Bearer, [ResetPasswordRequest](schema/ResetPasswordRequest.md):

```json
{"token":"synteticky-reset-token","new_password":"Synteticke-Nove-73"}
```

Limit 5/60 s/IP. Vyhledá nepoužitý otisk. Chybějící token nebo vlastník 400; expirace je odmítnuta při `expires_at < now` (přesná rovnost v této větvi projde). Heslová politika 422. Úspěšná 200 změní hash, označí právě tento token použitý, odvolá refresh tokeny a commitne. Nekontroluje znovu aktivitu účtu; jeho neaktivní stav tím však nemění. Jiné reset tokeny ani device tokeny tato větev neodvolává. Není zde zamčení tokenu ani atomická podmíněná spotřeba, proto souběžné použití nelze prohlásit za ověřeně jednorázové. Sekvenční opakování již použitého tokenu vrátí 400.

## Pozvánky správce

`POST /study/invite` (`API-87076110ab88d767`) přijímá [StudyInviteCreateRequest](schema/StudyInviteCreateRequest.md), například `{"note":"Synteticky ucastnik","ttl_days":7}`. 200 [StudyInviteCreateResponse](schema/StudyInviteCreateResponse.md) vrátí kód právě při vytvoření; každý nový POST vytváří další pozvánku. Zapisuje a commituje řádek. Tělo omezuje délku poznámky a platnost, přesné hranice jsou v kontraktu. Služba bez kladného ttl nastavuje neomezenou expiraci. Kód se ukládá jako SHA-256 trimnutého textu; změna velikosti písmen se neztrácí.

`GET /study/invites` (`API-0bb71d3e3a2ef9df`) vrací 200 seznam [StudyInviteItem](schema/StudyInviteItem.md), nejnovější první, včetně použitých/expirovaných. Plaintext ani hash kódu nevrací. Prázdný seznam je platný úspěch, server nemá stránkování ani limit. Dohledový klient čte tento seznam; ruční správní příklad v dohledu ukazuje vytvoření kódu. Obě cesty odmítají běžného uživatele 403 a vypnutý studijní režim 404; předchozí autentizace může vrátit 401.

## Zařízení

| Operace / ID | Kontrakt | Účinky, limity a návrat |
|---|---|---|
| `POST /device-token`, `API-dfc27327fffbea21` | [DeviceTokenRequest](schema/DeviceTokenRequest.md); např. `{"device_type":"garmin_ciq","device_name":"Synteticke hodinky"}`; 200 [DeviceTokenResponse](schema/DeviceTokenResponse.md). | Běžný Bearer. Vydá 365denní JWT s novým jti a commitne jeho evidenci. Typ není enum, název není důkaz fyzického zařízení. Opakování vydá další token. Starší mobilní GarminTokenService tuto cestu používá. |
| `GET /device-tokens`, `API-a0a2cc7c212d6754` | 200 seznam [DeviceTokenItem](schema/DeviceTokenItem.md). | Pouze vlastní řádky včetně odvolaných, nejnovější první; bez stránkování. Prázdný seznam neprokazuje absenci starého JWT bez jti. GarminPairApiClient čte správu zařízení. |
| `DELETE /device-tokens/{token_id}`, `API-3857ccb3a0f01ad1` | ID řádku jako celé číslo; 200 status/ID. | Jen dosud neodvolaný vlastní řádek; chybějící/cizí/již odvolaný 404. Úspěch commit. Opakování má 404, stav zůstává odvolaný. Mobilní GarminPairApiClient vyvolává odpojení. |

Tyto tři operace nemají vlastní routerový limiter jako login; mohou podléhat síťovým omezením nasazení. Nejde o celý [párovací protokol Garmin](../uzivatel/garmin-parovani.md). JWT a evidence jsou dvě vrstvy: podpis může být stále kryptograficky platný, ale odvolané jti přístup odmítne. Aktuální kompatibilní výjimky a omezená četnost zápisu kontaktu jsou v [technické kapitole](../technika/bezpecnost.md).

<a id="overeni-emailu"></a>
## `GET /api/v1/auth/verify-email`

Identita `API-150532f4229cbf5f`. `GET /api/v1/auth/verify-email` má nepovinný query `token: str = ""` a nevyžaduje Bearer přihlášení. Platný odkaz dosud neověřeného aktivního účtu vrátí HTML 200 s tlačítkem **Potvrdit / Confirm**; účet se v tomto GET těle nemění, nevzniká vlastní audit a nevolá se commit. Již ověřený platný účet dostane hotovou stránku 200. Neplatný výsledek společného helperu znamená HTML 400. Limiter dependency může vrátit 429 mimo tyto HTML stránky. Nový tok je otevřít odkaz a následně potvrdit tlačítkem; nejde o automatické přihlášení.

Ve společném `_overeni_uzivatel`, volaném GET i POST, musí před vlastním `db.get` token projít parserem: přesně tři části `uid.exp.podpis`, uid a exp převoditelné přes `int()`, uid včetně obou mezí **1 až 2 147 483 647** a podpis přesně 64 znaků 0–9/a–f. UID mimo rozsah znamená HTML 400 bez tohoto `db.get(User, uid)`. Platný tvar ještě neopravňuje potvrzení; po načtení aktivního účtu se ověří HMAC pro jeho aktuální normalizovaný e-mail. Parser přijímá `exp == int(now)`, ale druhá kontrola času při ověření podpisu už může zjistit expiraci. Jednotlivé chyby DB nebo helperů se obecně nepřevádějí na HTML 400.

[Úplný kontrakt tokenu, SMTP a obou HTML textů](../technika/overeni-emailu-a-vymaz-pozvanek.md) · [Funkce endpointu](../reference/backend/overeni-emailu.md#symbol-4c0e0500b52ce5d7). GET /me nyní přes [UserRead](schema/UserRead.md) vrací také bool email_verified s defaultem False; serverový údaj není doklad nové mobilní ikony. Dostupnost na konkrétním serveru sleduje [matice vydání](../zmeny/vydani.md).

<a id="potvrzeni-emailu"></a>
## `POST /api/v1/auth/verify-email`

Identita `API-01310b28049d23ac`, handler `verify_email_confirm`. Jde o stejnou cestu jako GET, rozlišenou metodou. Přijímá query `token: str = ""`, `Request`, limiter dependency a DB session; nemá deklarovaný `Form` parametr ani vstupní model těla. Formulář GET má `method="post"`, relativní `action="verify-email?token={token}"` a `enctype="text/plain"`, bez skrytého inputu. Token pro action vzniká přes strip, URL quote se `safe=""` a HTML escape s `quote=True`.

POST znovu validuje token a uživatele. Neplatná větev vrátí HTML 400. Dosud neověřenému účtu nastaví příznak, počká na audit a commit, zaloguje úspěch a vrátí hotové HTML 200. Již ověřený účet vlastní zápis/audit/commit přeskočí a vrátí také 200. GET i POST používají stejnou limiter dependency. DB/helper/audit chyby zde nemají obecný catch; není doložena nejvýše jedna auditní událost při souběhu.

HTML stránky obsahují meta `referrer=no-referrer`, `robots=noindex` a response helper nastaví `Cache-Control: no-store`. Jsou to vytvořené zdrojové atributy a hlavička, nikoli provedené ověření prohlížeče, CSRF ochrany nebo nasazení. Ruční příklady jsou **NOT_EXECUTED**: platný neověřený GET pouze zobrazí formulář; teprve platný POST provede uvedené zápisy. [Funkce POST](../reference/backend/overeni-emailu.md#symbol-128e9f2ec9be1d63) · [Postup pro uživatele](../uzivatel/ucet-a-data.md#poslat-overeni-znovu).


<a id="poslat-overeni-znovu"></a>
## `POST /api/v1/auth/resend-verification`

Identita `API-62ffb844e6c24dc8`, routers.auth.resend_verification. Požadavek bez těla, query nebo cílové adresy; potřebuje běžný Bearer existujícího aktivního účtu, nikoli device JWT. Skutečný klient je AccountApiClient.resendVerification z mobilního Účtu.

| Výsledek | Kontrakt a účinek |
|---|---|
|200 `already_verified`|JSON status=already_verified a message; bez další úlohy a kontroly SMTP.|
|200 `scheduled`|JSON status=scheduled a message o sedmi dnech; naplánování bez čekání na SMTP, nikoli doklad předání či doručení.|
|401|Chybějící/neplatný/device token nebo neaktivní/chybějící účet v dependency.|
|429|Vedle dosavadního IP bucketu `pwreset_req:<IP>` (3 přijaté pokusy / 60 sekund/proces, společný s request-reset) také dodatečný limit účtu a otisku normalizované e-mailové adresy: každý 3 průchody / 3 600 sekund/proces před naplánováním zprávy. Pár kontrol není atomický; také může nastat kapacitní odmítnutí limiteru.|
|503|RootJSON error=email_verification_unavailable, reason=smtp_not_configured nebo public_base_url_not_configured, message, status_code=503. Globální handler rozbalí dict, nevytváří vnější detail obálku.|

Syntetická odpověď 200: `{"status":"scheduled","message":"Odkaz k ověření jsme poslali na váš e-mail (platí 7 dní)."}`. Toto znění není důkaz doručení. Handler nemění email_verified, necommituje, neprovádí audit potvrzení a neuděluje login nebo souhlas. Autentizační čtení DB není atomická transakce s poštou. Nemá vlastní idempotency key, trvalou frontu nebo zámek jediné úlohy; opakování může naplánovat další zprávu a staré platné odkazy neodvolá. Pozdější SMTP chyba či restart nezmění již vrácenou 200. Důvod running_under_pytest endpoint nepřevádí na 503, služba však pod testy skutečnou poštu nepošle.

[Úplný tok](../technika/overeni-emailu-a-vymaz-pozvanek.md#poslat-overeni-znovu) · [Backendová funkce](../reference/backend/overeni-emailu.md#symbol-77326bacc982de78) · [Mobilní funkce](../reference/mobile/overeni-emailu.md). Ručně přečtený kontrakt, prefixy, auth, limiter a error handler; žádný nový export OpenAPI ani HTTP test. Příklady **NOT_EXECUTED**.

## Ověření a známé hranice

Syntetické kontroly potvrdily vydání/ověření JWT, změnu otisku po změně klíče, bcrypt limit, obnovu bez rotace, přijetí neověřeného e-mailu aktivního uživatele a odmítnutí neaktivního účtu/device tokenu v běžné cestě. Statické čtení samostatně dokládá commit hranice, dostupnost a chybějící souběhové zámky. Žádný úspěch této dokumentační kontroly neznamená provedený pokus proti reálným účtům nebo potvrzené doručení SMTP.

Mobilní [registrace a reset](../technika/registrace-reset-hlasky.md) mají vlastní validaci a rozdílný výběr serverových zpráv. Nesmějí se zaměnit se všemi validačními pravidly tohoto API.

Syntetická odpověď loginu i refresh: `{"access_token":"synteticky-neplatny-jwt","token_type":"bearer","refresh_expires_at":"2026-11-16T12:00:00+00:00"}`. Datum patří obnovovací relaci. JSON obnovovací tajemství neobsahuje; předává se cookie. Samotné schéma dovoluje `null` a nekontroluje ISO formát; současný router posílá UTC text.
