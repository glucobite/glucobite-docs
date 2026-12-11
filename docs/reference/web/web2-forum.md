# Reference fóra webu2: Worker, databáze, přihlášení a stránky

[Reference](../README.md) · [Worker webu2](web2-worker.md) · [Průchod požadavku](../../technika/web2-worker.md)

Fórum GlucoBite (W-40, od 11. 11. 2026) běží ve stejném Workeru jako web2 pod cestou `/forum`. Tato stránka popisuje 113 vlastních funkcí a objektů sedmi modulů `Web-GlucoBite/web2/worker/forum/`. Stav odpovídá revizi repozitáře webu `8d61f7d` (25. 11. 2026). Od dřívějšího popisu na HEAD `d2bcc1edc` (web2 0.100.0, 13. 11. 2026) se ve fóru změnily jen texty stránek (přihlášení jen účtem Google, odkaz Pomocník webu, ikona čekání na kontrolu), komentáře o ukládání e-mailu a nová kategorie Rodičovská verze; polohy funkcí jsou přepočtené. Kód fóra se často mění, proto polohy a popis platí jen k této revizi.

## Jak fórum funguje

`nahled` i `produkce` v `index.js` předají `/forum` a každou cestu `/forum/…` funkci `obsluzForum` a vrácenou odpověď doplní o hlavičky režimu. Stránka `/forum/pravidla` je statická stránka webu. Bez databáze D1 v bindingu `FORUM` vrátí fórum statickou šablonu s výchozím textem. Na popsané revizi to bylo oznámení, že se fórum teprve chystá; od revize webu `aa94eae` (7. 12. 2026, před vydáním Sestavy 1.0.0) šablona říká „Fórum se teď nepodařilo načíst. Zkuste to za chvíli, nebo: Kde hledat pomoc.“ HTML každé stránky vzniká v `stranky.js` a `vSablone` ho vloží do šablony `/forum-sablona`, kterou staví Astro, takže fórum má vzhled webu. Šablona je zvenku nedostupná (404).

Číst může každý. Psát může jen přihlášený uživatel s přezdívkou, kterého správce nezablokoval. Kód umí přihlášení přes Google a Facebook (OAuth se `state`, u Googlu i PKCE) a v náhledu také zkušebně podle identity Cloudflare Access. Texty stránek fóra nabízejí jen účet Google; tlačítko Facebooku se ale ukáže, když jsou nastavené jeho klíče (FIND-D3-3435). Po přihlášení vznikne relace na 60 dní: prohlížeč dostane náhodný token v cookie `gb_forum` (`HttpOnly`, `Secure`, `SameSite=Lax`, cesta `/forum`), databáze uloží jen jeho otisk SHA-256. E-mail účtu fórum trvale uloží jen se zapnutým upozorněním. Nový účet ho do výběru přezdívky drží dočasně v relaci; prošlé relace se samy nemažou, takže u účtu, který přezdívku nikdy nezvolil, tam e-mail zůstane. Zkušební účet v náhledu má identitu Cloudflare Access ve svém ID účtu (FIND-D3-2632). Správcem je účet, jehož ověřený e-mail je v tajemství `FORUM_SPRAVCE`. U jeho příspěvků server přidá odznak „Autor GlucoBite“, který přezdívkou napodobit nejde, a přezdívky připomínající autora nebo projekt smí použít jen správce.

Každý formulář POST nese token CSRF odvozený z relace. Fórum navíc odmítne formulář z cizí stránky podle hlaviček `Sec-Fetch-Site` a `Origin`. Zápisy omezuje limit `FORUM_LIMIT` na účet. Vše od uživatelů jde přes `esc` nebo `vykresliText`. Nové téma a odpověď uživatele, který není správce, posoudí hlídač: jasné případy (klíč, heslo, e-mail, telefon, rodné číslo) skryje pravidlem, ostatní posoudí Workers AI. Skrytý příspěvek vidí jen autor a správce a čeká na stránce Správa. Když hlídač selže, příspěvek zůstane vidět.

Upozornění e-mailem posílá transakční API Brevo. Člen je dostává, jen když si je zapne: jeden e-mail na téma, další až po návštěvě tématu, a v e-mailu není text příspěvku. Správci dostávají zprávu o novém tématu, skrytém příspěvku a nahlášení. Bez klíče `BREVO_API_KEY` se nic neposílá a fórum funguje dál.

Popis vychází z ručního čtení celých souborů `forum/*.js` a `index.js` na HEAD `d2bcc1edc` a z porovnání s revizí `8d61f7d`. Worker, D1, OAuth, Brevo, Workers AI ani testy `web2/test/forum.test.js` se nespouštěly a nasazení se neověřovalo. Rozpory, které čtení odhalilo, vede evidence nálezů: komentář o fóru bez databáze (FIND-D3-2630), počítadla odpovědí po skrytí a puštění příspěvku (FIND-D3-2631) a ukládání e-mailu (FIND-D3-2632); texty jen o Googlu vede FIND-D3-3435. Navazující testy, prohlížečová část pomocníka a stránky Astro mají vlastní [referenci](web2-pomocnik-a-testy-fora.md) (FIND-D3-2633).

## Modul `Web-GlucoBite/web2/worker/forum/index.js`

Rozcestník fóra: GET vrací stránky, POST provede akci a přesměruje (303). Konstanta `HLAVICKY` nastavuje HTML v UTF-8 a `Cache-Control: private, no-store`, `ZNACKA` najde v šabloně blok mezi značkami `<!--GB-FORUM-->` a `<!--/GB-FORUM-->`.

<a id="symbol-b77fbd6d7a7b7774"></a>
### `vSablone`

**ID:** `SYMBOL-b77fbd6d7a7b7774` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:15`

```javascript
async function vSablone(request, env, obsah, { titulek = "Fórum", status = 200, cookies = [] } = {})
```

Vloží HTML fóra do šablony webu, aby fórum mělo stejný vzhled.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`, `env`, HTML obsahu a volby `titulek` (výchozí „Fórum“), `status` (200) a `cookies`. Vrací `Promise<Response>` s HTML. Přes `env.ASSETS.fetch` načte `/forum-sablona`. Z obsahu vyjme první odstavec drobečků fóra; jeho části oddělené „ › “ vloží do drobečků šablony za odkaz Domů a poslední část označí jako aktuální stránku bez značek. Blok mezi značkami `<!--GB-FORUM-->` a `<!--/GB-FORUM-->` nahradí obsahem a do titulku doplní „ | Fórum GlucoBite“ (znak `<` escapuje). Přidá hlavičky `HLAVICKY` (`private, no-store`) a každou cookie jako `Set-Cookie`. Stav načtené šablony nekontroluje. Když v šabloně chybí značky, obsah se nevloží. Drobečky s jedinou částí z obsahu zmizí bez náhrady.

**Návaznosti:** Volají ji `obsluzForum`, `vypnoutZeMailu` a `akce`.

<a id="symbol-3443c65a4bd3e749"></a>
### `presmeruj`

**ID:** `SYMBOL-3443c65a4bd3e749` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:31`

```javascript
(kam, cookies = []) =>
```

Vrátí přesměrování 303 bez ukládání do mezipaměti.

**Vstupy, výsledek, účinky a meze:** Přijímá cílovou adresu a pole cookies. Vrací `Response` 303 bez těla. Nastaví `Location`, `Cache-Control: no-store` a každou cookie jako `Set-Cookie`. Nemá vedlejší účinky. Cíl nekontroluje; bezpečnost návratu řeší volající přes `bezpecnyNavrat`.

**Návaznosti:** Volají ho `obsluzForum` a `akce`.

<a id="symbol-ee82b7e4cd7f8005"></a>
### `bezpecnyNavrat`

**ID:** `SYMBOL-ee82b7e4cd7f8005` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:36`

```javascript
(s, vychozi = "/forum") =>
```

Propustí jen návratové adresy uvnitř fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu a výchozí adresu (výchozí `/forum`). Vrací zadanou adresu, nebo výchozí. Adresa musí začínat `/forum`, pokračovat cestou ze slovních znaků, pomlček a lomítek, může mít dotaz z písmen, číslic, `=`, `&` a `-` a kotvu `#p<číslo>`. Nemá vedlejší účinky. Stejnojmenná funkce v `prihlaseni.js` je přísnější: dotaz ani kotvu nepustí.

**Návaznosti:** Volají ji `obsluzForum` (parametr `zpet`) a `akce` (pole `zpet`).

<a id="symbol-21382fefa1d70964"></a>
### `csrfToken`

**ID:** `SYMBOL-21382fefa1d70964` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:38`

```javascript
async function csrfToken(request)
```

Odvodí token proti podvrženým formulářům z cookie relace.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`. Vrací `Promise<string>`; bez relace prázdný řetězec. Z cookie `gb_forum` spočítá `sha("csrf:" + token)` a vezme prvních 32 znaků. Nemá vedlejší účinky. Token je stejný po celou relaci a nezávisí na formuláři.

**Návaznosti:** Volá ho `obsluzForum`; `akce` ho porovnává s polem `csrf`.

<a id="symbol-e567329714aafe9c"></a>
### `obsluzForum`

**ID:** `SYMBOL-e567329714aafe9c` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:43`

```javascript
export async function obsluzForum(request, env, ctx)
```

Vstup fóra: vrátí stránky pro GET a předá akce POST.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`, `env` a `ctx`. Vrací `Promise` s `Response`, nebo `null`. Cestu zbaví koncových lomítek. `/forum/pravidla` vrátí `null`, takže se použije statická stránka Astro. Bez databáze `FORUM` vrátí šablonu s výchozím textem (200 pro `/forum`, jinak 404). Jinak připraví schéma, zjistí přihlášeného uživatele, token CSRF a roli správce. Odkaz `/forum/upozorneni/vypnout` vyřídí `vypnoutZeMailu`. Přihlášeného bez přezdívky pošle u GET na výběr přezdívky. POST předá `akce`, jiné metody než GET a HEAD vrátí 405. Stránky GET: úvod, kategorie (30 témat na stranu), téma (skryté jen autorovi a správci, přesměrování na adresu s textovou částí názvu), nové téma, hledání, přihlášení včetně zkušebního a návratu od poskytovatele, přezdívka, Můj účet, správa (jen správce, jinak 403); ostatní 404. Zakládá tabulky (jednou na instanci), po zobrazení tématu označí odběr jako přečtený a předává cookies relace. Chyby D1 nezachytává. HEAD jde stejnou cestou jako GET.

**Návaznosti:** Volají ho `nahled` a `produkce` v `index.js` pro `/forum` a `/forum/…`; vrácenou odpověď doplní `sHlavickami`.

<a id="symbol-9f465b5ba1c30119"></a>
### `naPozadi`

**ID:** `SYMBOL-9f465b5ba1c30119` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:147`

```javascript
async function naPozadi(ctx, slib)
```

Nechá dokončit odeslání e-mailu bez čekání odpovědi.

**Vstupy, výsledek, účinky a meze:** Přijímá `ctx` a rozběhnutý `Promise`. Vrací `Promise<void>`. Chybu slibu zahodí. S `ctx.waitUntil` ho předá runtime, bez `ctx` (testy) na něj počká. Nemá vlastní účinky. Chyba odeslání se ztratí; `posli` ji jen zapíše do logu.

**Návaznosti:** Volá ho `akce` u nového tématu, odpovědi a nahlášení.

<a id="symbol-0fd8c81e567154e2"></a>
### `vypnoutZeMailu`

**ID:** `SYMBOL-0fd8c81e567154e2` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:152`

```javascript
async function vypnoutZeMailu(request, env, url)
```

Vypne upozornění e-mailem z odkazu v e-mailu bez přihlášení.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`, `env` a `url` s parametry `u` (číslo účtu) a `p` (podpis). Vrací `Promise<Response>`. Odkaz platí, když existuje `FORUM_TAJEMSTVI`, `u` je číslo a `p` se rovná `podpisOdhlaseni`. Neplatný odkaz vrátí 400 s radou vypnout upozornění v Můj účet. POST vypne upozornění a smaže uložený e-mail. GET ukáže potvrzení s formulářem POST na stejnou adresu, takže pouhé otevření odkazu nic nezmění. Zapisuje do tabulky `uzivatele`. Oprávnění nese jen podpis, bez CSRF a bez časové platnosti. Podpis nejde odvolat jinak než změnou tajemství.

**Návaznosti:** Volá ho `obsluzForum`. Odkaz tvoří `odkazOdhlasit`; poštovní program může poslat POST přes hlavičku `List-Unsubscribe-Post`.

<a id="symbol-57c48b47394fa96b"></a>
### `akce`

**ID:** `SYMBOL-57c48b47394fa96b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/index.js:165`

```javascript
async function akce(request, env, url, cesta, u, token, ctx)
```

Provede akce fóra odeslané formulářem POST.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`, `env`, `url`, cestu, uživatele, token CSRF a `ctx`. Vrací `Promise<Response>`. Formulář z cizí stránky (hlavička `Sec-Fetch-Site` jiná než `same-origin` a `none`, nebo cizí `Origin`) odmítne 403; `Origin` s hodnotou `null` projde kvůli `Referrer-Policy: no-referrer`. Bez uživatele, tokenu nebo shody pole `csrf` přesměruje na přihlášení. Odhlášení, přezdívka, nastavení upozornění a smazání účtu jsou dostupné i blokovanému účtu. Ostatní akce vyžadují neblokovaný účet s přezdívkou (jinak 403) a projdou limitem `FORUM_LIMIT` podle účtu (429). Nové téma kontroluje kategorii (Novinky jen správce), název 5 až 120 a text 3 až 8 000 znaků, odpověď existující, neskryté a nezamčené téma. U uživatele, který není správce, rozhodne o skrytí hlídač `posud`. Pak zapíše záznam, přihlásí odběr a na pozadí upozorní správce nebo odběratele. Dále umí označit řešení (autor tématu nebo správce) a nahlásit příspěvek. Jen správce smí skrýt a pustit příspěvek, zamknout téma, smazat téma nebo příspěvek po potvrzení a zablokovat účet; jiná cesta vrátí 404. Zapisuje do D1, posílá e-maily a mění cookies relace. Přezdívku si nastaví i blokovaný účet bez přezdívky. Smazání prvního příspěvku vede na smazání celého tématu. Správce zablokovat nejde (SQL podmínka v `zablokuj`).

**Návaznosti:** Volá ji `obsluzForum` pro každý POST mimo odkaz z e-mailu.

## Modul `Web-GlucoBite/web2/worker/forum/prihlaseni.js`

Přihlášení přes Google a Facebook a správa relací. Konstanty: cookie relace `gb_forum`, cookie rozpracovaného přihlášení `gb_forum_oauth` (10 minut) a `PLATNOST_RELACE` 60 dní. Objekt `POSKYTOVATELE` má pro každého poskytovatele tři části: `pripraven`, `adresa` a `ucet`. Google používá rozsah `openid email` a PKCE, Facebook Graph API v23.0 a rozsah `public_profile,email`.

<a id="symbol-b7e2945c5ca6551b"></a>
### `b64u`

**ID:** `SYMBOL-b7e2945c5ca6551b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:14`

```javascript
(buf) =>
```

Zakóduje bajty do base64url bez zarovnání.

**Vstupy, výsledek, účinky a meze:** Přijímá `ArrayBuffer` nebo `Uint8Array`. Vrací řetězec. Stejný postup jako `b64` v `bot.js`. Nemá vedlejší účinky. Je určená pro krátké hodnoty.

**Návaznosti:** Volají ji `nahodne`, `sha`, `hmac` a `zacni`.

<a id="symbol-1333f9463a6130bd"></a>
### `nahodne`

**ID:** `SYMBOL-1333f9463a6130bd` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:15`

```javascript
(n = 32) =>
```

Vytvoří náhodný řetězec.

**Vstupy, výsledek, účinky a meze:** Přijímá počet bajtů (výchozí 32). Vrací řetězec base64url. Bajty vezme z `crypto.getRandomValues`. Nemá vedlejší účinky.

**Návaznosti:** Volají ji `vytvorRelaci` (32 bajtů) a `zacni` (state 24, verifier 48).

<a id="symbol-116ce72eb9f40bbd"></a>
### `sha`

**ID:** `SYMBOL-116ce72eb9f40bbd` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:16`

```javascript
async (s) =>
```

Spočítá otisk SHA-256 textu.

**Vstupy, výsledek, účinky a meze:** Přijímá text. Vrací `Promise<string>` v base64url. Text zakóduje UTF-8 a spočítá `crypto.subtle.digest`. Nemá vedlejší účinky.

**Návaznosti:** Volají ji `prihlasenyUzivatel`, `vytvorRelaci`, `odhlas` a `csrfToken` v `index.js`.

<a id="symbol-058e6261fffefd8b"></a>
### `hmac`

**ID:** `SYMBOL-058e6261fffefd8b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:18`

```javascript
export async function hmac(tajemstvi, text)
```

Spočítá podpis HMAC-SHA-256 s tajemstvím fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá tajemství a text. Vrací `Promise<string>` v base64url. Klíč je text `gb-forum:` a tajemství. Nemá vedlejší účinky. Bez tajemství by klíč obsahoval slovo „undefined“; volající proto tajemství kontrolují.

**Návaznosti:** Volají ji `zacni`, `dokonci` a `podpisOdhlaseni`.

<a id="symbol-4bf45a7e13c5cb3e"></a>
### `cookies`

**ID:** `SYMBOL-4bf45a7e13c5cb3e` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:23`

```javascript
export function cookies(request)
```

Přečte cookies z požadavku.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`. Vrací objekt jméno → hodnota. Rozdělí hlavičku `Cookie` podle středníků, hodnoty dekóduje `decodeURIComponent`. Pozdější cookie stejného jména přepíše dřívější. Nemá vedlejší účinky. Neplatné kódování vyhodí `URIError`, které nic nezachytí.

**Návaznosti:** Volají ji `prihlasenyUzivatel`, `odhlas`, `dokonci` a `csrfToken`.

<a id="symbol-8fa76acb2531b74e"></a>
### `cookie`

**ID:** `SYMBOL-8fa76acb2531b74e` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:31`

```javascript
(nazev, hodnota, maxAge) =>
```

Sestaví hlavičku `Set-Cookie` fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá jméno, hodnotu a `maxAge` v sekundách. Vrací řetězec. Hodnotu kóduje a přidá `Path=/forum`, `HttpOnly`, `Secure`, `SameSite=Lax` a `Max-Age`. Nemá vedlejší účinky. Cookie platí jen pod `/forum`.

**Návaznosti:** Volají ji `vytvorRelaci`, `odhlas`, `zacni` a `dokonci`.

<a id="symbol-edb8521b0fd4022b"></a>
### `prihlasenyUzivatel`

**ID:** `SYMBOL-edb8521b0fd4022b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:34`

```javascript
export async function prihlasenyUzivatel(request, env)
```

Zjistí přihlášeného uživatele z cookie relace.

**Vstupy, výsledek, účinky a meze:** Přijímá `request` a `env`. Vrací `Promise` s účtem, nebo `null`. Token z cookie `gb_forum` delší než 100 znaků odmítne. Jinak najde relaci podle otisku. Blokovaný účet vrátí s příznakem `jenCist: true`. Jen čte. Chyby databáze propaguje.

**Návaznosti:** Volá ho `obsluzForum`.

<a id="symbol-23ada384c8407a25"></a>
### `vytvorRelaci`

**ID:** `SYMBOL-23ada384c8407a25` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:41`

```javascript
export async function vytvorRelaci(env, uid, email = null)
```

Založí relaci přihlášení a vrátí její cookie.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, číslo účtu a volitelný e-mail. Vrací `Promise<string>` s hlavičkou `Set-Cookie`. Vytvoří náhodný token, do databáze uloží jen jeho otisk s platností 60 dní a případný dočasný e-mail. Cookie má `Max-Age` 5 184 000 s. Zapisuje do tabulky `relace`. Starší relace účtu nemaže.

**Návaznosti:** Volají ji `dokonci` a `zkusebni`; testy ji volají přímo.

<a id="symbol-e60075ca062383c5"></a>
### `odhlas`

**ID:** `SYMBOL-e60075ca062383c5` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:46`

```javascript
export async function odhlas(request, env)
```

Odhlásí uživatele.

**Vstupy, výsledek, účinky a meze:** Přijímá `request` a `env`. Vrací `Promise<string>` s mazací cookie. Když cookie relace existuje, smaže relaci podle otisku. Vrátí cookie s prázdnou hodnotou a `Max-Age=0`. Maže z tabulky `relace`. Ostatní relace účtu zůstávají.

**Návaznosti:** Volá ho `akce` při odhlášení a smazání účtu.

<a id="symbol-243cc5cb6e9aaa6f"></a>
### `jeSpravce`

**ID:** `SYMBOL-243cc5cb6e9aaa6f` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:52`

```javascript
(env, email, overeno) =>
```

Rozhodne, zda ověřený e-mail patří správci.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, e-mail a příznak ověření. Vrací boolean. Bez e-mailu nebo ověření vrátí false. Jinak porovná e-mail bez ohledu na velikost písmen se seznamem v tajemství `FORUM_SPRAVCE` (oddělovač čárka nebo mezera). Nemá vedlejší účinky. Rozhoduje jen při přihlášení; odebrání ze seznamu roli neodebere.

**Návaznosti:** Volá ji `dokonci`.

<a id="symbol-c80c2b23babae220"></a>
### `POSKYTOVATELE.google.pripraven`

**ID:** `SYMBOL-c80c2b23babae220` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:60`

```javascript
pripraven: (env) =>
```

Zjistí, zda je přihlášení přes Google nastavené.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`. Vrací pravdivou hodnotu, když existují `GOOGLE_CLIENT_ID` i `GOOGLE_CLIENT_SECRET`. Vrací výraz `a && b`, tedy tajemství, nikoli boolean. Nemá vedlejší účinky. Platnost údajů neověřuje.

**Návaznosti:** Volají ho `dostupniPoskytovatele`, `zacni` a `dokonci`.

<a id="symbol-c7cb7463341d9eec"></a>
### `POSKYTOVATELE.google.adresa`

**ID:** `SYMBOL-c7cb7463341d9eec` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:61`

```javascript
async adresa(env, zpet, state, challenge)
```

Sestaví adresu přihlášení u Googlu.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, adresu návratu, `state` a `challenge`. Vrací `Promise<string>`. Autorizační adresa s `client_id`, `redirect_uri`, `response_type=code`, rozsahem `openid email`, `state`, PKCE `S256` a `prompt=select_account`. Nemá vedlejší účinky. Od web2 0.95.0 se nežádá rozsah `profile`.

**Návaznosti:** Volá ji `zacni`.

<a id="symbol-f1a8d959ce03f797"></a>
### `POSKYTOVATELE.google.ucet`

**ID:** `SYMBOL-f1a8d959ce03f797` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:67`

```javascript
async ucet(env, code, zpet, verifier, fetchFn)
```

Zjistí účet Google po návratu z přihlášení.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, `code`, adresu návratu, `verifier` a `fetchFn`. Vrací `Promise` s `{ id, email, overeno }`. Vymění `code` za token (POST formulář s `code_verifier`); bez `access_token` vyhodí `google-token`. Načte údaje uživatele s tokenem Bearer; bez `sub` vyhodí `google-ucet`. `overeno` je true jen při `email_verified === true`. Volá servery Googlu. Stav HTTP ani `id_token` nekontroluje, jen přítomnost polí. Nemá časový limit.

**Návaznosti:** Volá ho `dokonci`.

<a id="symbol-bca4c333dcd1c612"></a>
### `POSKYTOVATELE.facebook.pripraven`

**ID:** `SYMBOL-bca4c333dcd1c612` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:78`

```javascript
pripraven: (env) =>
```

Zjistí, zda je přihlášení přes Facebook nastavené.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`. Vrací pravdivou hodnotu, když existují `FACEBOOK_APP_ID` i `FACEBOOK_APP_SECRET`. Vrací výraz `a && b`. Nemá vedlejší účinky. Platnost údajů neověřuje.

**Návaznosti:** Volají ho `dostupniPoskytovatele`, `zacni` a `dokonci`.

<a id="symbol-8a1848439728e509"></a>
### `POSKYTOVATELE.facebook.adresa`

**ID:** `SYMBOL-8a1848439728e509` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:79`

```javascript
async adresa(env, zpet, state)
```

Sestaví adresu přihlášení u Facebooku.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, adresu návratu a `state`. Vrací `Promise<string>`. Dialog OAuth Graph API v23.0 s `client_id`, `redirect_uri`, `state`, `response_type=code` a rozsahem `public_profile,email`. Nemá vedlejší účinky. PKCE se u Facebooku nepoužívá; parametr `challenge` funkce nepřijímá.

**Návaznosti:** Volá ji `zacni`.

<a id="symbol-f4677ec5a9685138"></a>
### `POSKYTOVATELE.facebook.ucet`

**ID:** `SYMBOL-f4677ec5a9685138` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:84`

```javascript
async ucet(env, code, zpet, _v, fetchFn)
```

Zjistí účet Facebook po návratu z přihlášení.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, `code`, adresu návratu, nepoužitý `verifier` a `fetchFn`. Vrací `Promise` s `{ id, email, overeno }`. Vymění `code` za token požadavkem GET s tajemstvím aplikace v dotazu; bez tokenu vyhodí `facebook-token`. Načte `/me` s poli `id` a `email`; bez `id` vyhodí `facebook-ucet`. `overeno` je true, když e-mail přišel (podle komentáře Facebook vrací jen potvrzené adresy). Volá servery Facebooku. Stav HTTP nekontroluje. Nemá časový limit.

**Návaznosti:** Volá ho `dokonci`.

<a id="symbol-4dd00ae06c9d6d36"></a>
### `dostupniPoskytovatele`

**ID:** `SYMBOL-4dd00ae06c9d6d36` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:98`

```javascript
(env) =>
```

Vrátí seznam nastavených poskytovatelů přihlášení.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`. Vrací pole z hodnot `google` a `facebook`. Ponechá klíče `POSKYTOVATELE`, jejichž `pripraven` je pravdivé. Nemá vedlejší účinky. `FORUM_TAJEMSTVI` nekontroluje; bez něj se tlačítko ukáže, ale přihlášení vrátí 503.

**Návaznosti:** Volá ji `obsluzForum` pro stránku přihlášení.

<a id="symbol-5c4c408de2f11dda"></a>
### `bezpecnyNavrat`

**ID:** `SYMBOL-5c4c408de2f11dda` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:100`

```javascript
(s) =>
```

Propustí jen jednoduchou návratovou cestu fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá hodnotu. Vrací ji, nebo `/forum`. Cesta musí začínat `/forum` a dál obsahovat jen slovní znaky, pomlčky a lomítka. Nemá vedlejší účinky. Dotaz a kotva se po přihlášení ztratí (například číslo strany kategorie).

**Návaznosti:** Volá ji `zacni`.

<a id="symbol-e597699c27258243"></a>
### `zacni`

**ID:** `SYMBOL-e597699c27258243` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:103`

```javascript
export async function zacni(request, env, poskytovatel)
```

Zahájí přihlášení u Googlu nebo Facebooku.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`, `env` a poskytovatele. Vrací `Promise` s přesměrováním 302, nebo `null`. Bez nastaveného poskytovatele nebo `FORUM_TAJEMSTVI` vrátí `null` (fórum ukáže 503). Jinak vytvoří `state` a PKCE `verifier` s `challenge`, zabalí je s poskytovatelem, návratem a platností 10 minut do JSON, zakóduje ho base64 a připojí podpis HMAC. Balík uloží do cookie `gb_forum_oauth` na 600 s a přesměruje na adresu poskytovatele. Nastavuje cookie. Balík není šifrovaný, jen podepsaný; obsahuje i `verifier`.

**Návaznosti:** Volá ho `obsluzForum`.

<a id="symbol-0a76aeb2a3699039"></a>
### `dokonci`

**ID:** `SYMBOL-0a76aeb2a3699039` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:118`

```javascript
export async function dokonci(request, env, poskytovatel, fetchFn = fetch)
```

Dokončí přihlášení po návratu od poskytovatele a založí relaci.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`, `env`, poskytovatele a `fetchFn` (výchozí `fetch`). Vrací `Promise` s `{ uzivatel, setCookie, navrat }`, nebo `{ chyba }`. Nenastavený poskytovatel vrátí `nepripraveno`. Balík z cookie musí jít dekódovat, mít platný podpis, nevypršet a sedět poskytovatelem i `state`; jinak `relace-vyprsela`. Bez `code` (například po odmítnutí) vrátí `zruseno`, selhání zjištění účtu `ucet`. Pak účet najde nebo založí s rolí podle `jeSpravce`, zpracuje ověřený e-mail a vrátí cookie nové relace a mazací cookie balíku. Zapisuje do D1 a nastavuje cookies. Blokovaný účet relaci dostane; omezení na čtení doplní `prihlasenyUzivatel`.

**Návaznosti:** Volá ho `obsluzForum`, které chyby převede na českou stránku 400.

<a id="symbol-e29458ebead747b9"></a>
### `zpracujEmail`

**ID:** `SYMBOL-e29458ebead747b9` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:137`

```javascript
async function zpracujEmail(env, u, email)
```

Rozhodne, co udělat s e-mailem z přihlášení.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, účet a ověřený e-mail nebo `null`. Vrací `Promise` s e-mailem pro relaci, nebo `null`. E-mail musí mít jednoduchý tvar (bez mezer a znaků `<` a `>`, lokální část nejvýš 64 a doména nejvýš 190 znaků) a převede se na malá písmena. Má-li účet zapnutá upozornění, uloží ho do účtu a vrátí `null`. Nový účet bez přezdívky dostane e-mail zpět, aby se dočasně uložil do relace. Jinak `null`. Může zapsat e-mail do tabulky `uzivatele`. Dočasný e-mail v relaci zůstane, dokud se nevybere přezdívka nebo relace nesmaže (FIND-D3-2632).

**Návaznosti:** Volají ji `dokonci` a `zkusebni`.

<a id="symbol-82d26238c2b1a274"></a>
### `zkusebni`

**ID:** `SYMBOL-82d26238c2b1a274` · **Umístění:** `Web-GlucoBite/web2/worker/forum/prihlaseni.js:145`

```javascript
export async function zkusebni(request, env, jako)
```

V náhledu přihlásí zkušební účet podle identity Cloudflare Access.

**Vstupy, výsledek, účinky a meze:** Přijímá `request`, `env` a volbu `jako` (`clen`, jinak autor). Vrací `Promise` s `{ uzivatel, setCookie }`, nebo `null`. V produkci vrátí `null`. Jinak vezme identitu z hlavičky `Cf-Access-Authenticated-User-Email` (bez ní `nahled`) a najde nebo založí účet poskytovatele `nahled` s ID `zkouska-clen:<identita>` nebo `zkouska-autor:<identita>` a rolí člen nebo správce. Pak zpracuje e-mail a založí relaci. Zapisuje do D1 a nastavuje cookie. Spoléhá na zámek Access náhledu. Identita se ukládá do ID účtu (FIND-D3-2632).

**Návaznosti:** Volá ho `obsluzForum` pro `/forum/prihlaseni/zkouska`.

## Modul `Web-GlucoBite/web2/worker/forum/db.js`

Databáze Cloudflare D1. Tabulky se založí samy při prvním požadavku (`SCHEMA`), takže majitel nic nespouští: `uzivatele` (poskytovatel a ID účtu u něj, přezdívka a její jedinečná kostra, role `clen` nebo `spravce`, blokace, smazání, čas vzniku, e-mail a upozornění), `relace` (otisk tokenu, účet, konec platnosti a dočasný e-mail), `temata` (kategorie, název, autor, vznik, poslední aktivita, počet odpovědí, řešení, zamčení, skrytí), `prispevky` (text, skrytí, důvod), `nahlaseni` (jedno na účet a příspěvek, vyřízení) a `odbery` (účet, téma, příznak `ceka`). `MIGRACE` doplní do starší databáze sloupce e-mailu a upozornění. Časy jsou v milisekundách od epochy. `VIDET` je podmínka viditelnosti tématu: neskryté, vlastní, nebo pro správce. Komentář v hlavičce souboru na revizi `8d61f7d` popisuje ukládání e-mailu shodně s kódem: trvale jen se zapnutým upozorněním, u nového účtu dočasně v relaci, kde zůstane, když přezdívku nikdo nezvolí (dřívější komentář tvrdil, že se e-maily neukládají; FIND-D3-2632).

<a id="symbol-a88674077ac7b0e3"></a>
### `priprav`

**ID:** `SYMBOL-a88674077ac7b0e3` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:39`

```javascript
export async function priprav(db)
```

Založí tabulky fóra a doplní nové sloupce, jednou pro každý objekt databáze.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi D1. Vrací `Promise<void>`. Když databáze ještě není ve `WeakSet` `pripraveno`, spustí dávku `SCHEMA` (`CREATE … IF NOT EXISTS`), zkusí každý příkaz `MIGRACE` a chybu ignoruje. Teprve potom databázi označí. Mění schéma databáze. Ignoruje každou chybu `ALTER`, nejen existující sloupec. Selhání dávky se propaguje a další požadavek to zkusí znovu.

**Návaznosti:** Volá ji `obsluzForum` na začátku požadavku s databází; testy ji volají nad SQLite.

<a id="symbol-ed2bbcca5175410f"></a>
### `ted`

**ID:** `SYMBOL-ed2bbcca5175410f` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:46`

```javascript
() =>
```

Vrátí aktuální čas pro zápisy fóra.

**Vstupy, výsledek, účinky a meze:** Nemá vstupy. Vrací `Date.now()` v ms od epochy. Jen deleguje na `Date.now()`. Nemá vedlejší účinky. Časy v databázi jsou v ms, nikoli v sekundách.

**Návaznosti:** Volají ji `zalozNeboNajdi`, `relace`, `zalozTema`, `odpovez` a `nahlas`.

<a id="symbol-872da5f9edc06b17"></a>
### `najdiUcet`

**ID:** `SYMBOL-872da5f9edc06b17` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:49`

```javascript
(db, poskytovatel, pid) =>
```

Najde účet podle poskytovatele přihlášení a ID účtu u něj.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, poskytovatele a ID účtu. Vrací `Promise` s řádkem `uzivatele`, nebo `null`. `SELECT *` s podmínkou na oba sloupce. Jen čte. Smazaný účet má ID přepsané na `smazano-<id>`, takže se už nenajde.

**Návaznosti:** Volá ji `zalozNeboNajdi`.

<a id="symbol-988c63e93881e53c"></a>
### `uzivatel`

**ID:** `SYMBOL-988c63e93881e53c` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:51`

```javascript
(db, id) =>
```

Načte účet podle interního čísla.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a číslo účtu. Vrací `Promise` s řádkem, nebo `null`. `SELECT *` podle `id`. Jen čte. Stav smazání ani blokace nefiltruje.

**Návaznosti:** Exportovaná funkce, kterou kód Workeru ani testy na HEAD nevolají.

<a id="symbol-7545eaef758968aa"></a>
### `zalozNeboNajdi`

**ID:** `SYMBOL-7545eaef758968aa` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:53`

```javascript
export async function zalozNeboNajdi(db, poskytovatel, pid, role)
```

Najde účet po přihlášení, nebo ho založí.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, poskytovatele, ID účtu a požadovanou roli. Vrací `Promise` s řádkem účtu. Existující účet vrátí. Když je požadovaná role `spravce` a účet ji nemá, povýší ho a vrátí kopii s touto rolí. Nový účet založí s rolí `spravce` nebo `clen` a časem vzniku (`RETURNING *`). Zapisuje do tabulky `uzivatele`. Roli správce nikdy neodebere, ani když adresa zmizí ze seznamu `FORUM_SPRAVCE`.

**Návaznosti:** Volají ji `dokonci` a `zkusebni`; testy ji používají pro přípravu dat.

<a id="symbol-e3d6c39ab1587293"></a>
### `nastavPrezdivku`

**ID:** `SYMBOL-e3d6c39ab1587293` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:64`

```javascript
export async function nastavPrezdivku(db, id, prezdivka, kostra)
```

Uloží přezdívku a její kostru, pokud účet ještě přezdívku nemá.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo účtu, přezdívku a kostru. Vrací `Promise<boolean>`. `UPDATE` s podmínkou `prezdivka IS NULL`. Výjimka (typicky obsazená jedinečná kostra) vrátí false. Zapisuje do tabulky `uzivatele`. Vrací true i tehdy, když se nic nezměnilo. Každá chyba databáze se hlásí jako obsazená přezdívka.

**Návaznosti:** Volá ji `akce` při uložení přezdívky.

<a id="symbol-5158c25a468678c4"></a>
### `ulozRelaci`

**ID:** `SYMBOL-5158c25a468678c4` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:72`

```javascript
(db, hash, uid, platiDo, email = null) =>
```

Uloží novou relaci přihlášení.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, otisk tokenu, číslo účtu, konec platnosti v ms a volitelný e-mail. Vrací `Promise` s výsledkem příkazu. `INSERT` do tabulky `relace`. Zapisuje relaci; e-mail tu leží jen dočasně u nového účtu. Chyby propaguje.

**Návaznosti:** Volá ji `vytvorRelaci`.

<a id="symbol-6e94095a253be8c8"></a>
### `smazEmailRelaci`

**ID:** `SYMBOL-6e94095a253be8c8` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:74`

```javascript
(db, uid) =>
```

Smaže dočasný e-mail ze všech relací účtu.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a číslo účtu. Vrací `Promise` s výsledkem příkazu. `UPDATE relace SET email = NULL` pro účet. Zapisuje do tabulky `relace`. Chyby propaguje.

**Návaznosti:** Volá ji `akce` po uložení přezdívky a po zapnutí upozornění.

<a id="symbol-a00743943a6ead5f"></a>
### `smazRelaci`

**ID:** `SYMBOL-a00743943a6ead5f` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:75`

```javascript
(db, hash) =>
```

Smaže jednu relaci podle otisku tokenu.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a otisk. Vrací `Promise` s výsledkem příkazu. `DELETE` z tabulky `relace`. Ruší přihlášení na serveru. Prošlé relace se jinde nemažou.

**Návaznosti:** Volá ji `odhlas`.

<a id="symbol-7a14022b2e6a6232"></a>
### `uvolniZkusebniPrezdivku`

**ID:** `SYMBOL-7a14022b2e6a6232` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:78`

```javascript
export async function uvolniZkusebniPrezdivku(db, kostra)
```

V náhledu uvolní přezdívku, kterou drží zkušební účet.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a kostru přezdívky. Vrací `Promise<boolean>`. Zkušebnímu účtu (poskytovatel `nahled`) se stejnou kostrou přepíše přezdívku na `Zkušební <číslo>` a kostru na `zkusebni<číslo>`. Vrací, zda se něco změnilo. Zapisuje do tabulky `uzivatele`. Když výsledek nenese počet změn, vrátí true.

**Návaznosti:** Volá ji `akce` jen mimo produkci, pro správce se skutečným účtem, když uložení přezdívky selže.

<a id="symbol-a768a67df412c535"></a>
### `relace`

**ID:** `SYMBOL-a768a67df412c535` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:84`

```javascript
(db, hash) =>
```

Najde přihlášeného uživatele podle otisku tokenu relace.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a otisk. Vrací `Promise` s řádkem účtu a polem `relace_email`, nebo `null`. Spojí `relace` a `uzivatele`; relace musí platit (`plati_do` v budoucnosti) a účet nesmí být smazaný. Jen čte. Blokovaný účet vrací; omezení doplní `prihlasenyUzivatel`.

**Návaznosti:** Volá ji `prihlasenyUzivatel`.

<a id="symbol-d92e161f22c6d2b0"></a>
### `temataKategorie`

**ID:** `SYMBOL-d92e161f22c6d2b0` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:91`

```javascript
(db, kat, strana, uid = 0, spravce = 0) =>
```

Načte jednu stránku témat kategorie.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, kategorii, číslo strany od 0, číslo účtu a příznak správce. Vrací `Promise` s výsledkem `all()` (pole `results`). Vybere témata kategorie s přezdívkou a rolí autora a s přezdívkou autora posledního viditelného příspěvku. Viditelnost podle `VIDET` (neskryté, vlastní nebo pro správce). Řadí podle poslední aktivity, 30 na stranu. Jen čte. Stránkování posunem může při současném zápisu ukázat téma dvakrát nebo ho přeskočit.

**Návaznosti:** Volá ji `obsluzForum` pro `/forum/k/<kategorie>`.

<a id="symbol-6e47b9e8ac862a03"></a>
### `posledniTemata`

**ID:** `SYMBOL-6e47b9e8ac862a03` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:98`

```javascript
(db, uid = 0, spravce = 0) =>
```

Načte 15 témat s nejnovější aktivitou napříč kategoriemi.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo účtu a příznak správce. Vrací `Promise` s výsledkem `all()`. Stejné sloupce a viditelnost jako `temataKategorie`, bez omezení kategorie. Jen čte. Chyby propaguje.

**Návaznosti:** Volá ji `obsluzForum` pro úvod fóra.

<a id="symbol-22a23c8ec8ecaa6a"></a>
### `pocetTemat`

**ID:** `SYMBOL-22a23c8ec8ecaa6a` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:106`

```javascript
(db) =>
```

Spočítá neskrytá témata v každé kategorii.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi. Vrací `Promise` s řádky `kategorie`, `n`, `posledni` a `posledni_nazev`. Seskupí neskrytá témata podle kategorie a doplní čas a název posledního neskrytého tématu. Jen čte. Kategorie bez témat ve výsledku chybí.

**Návaznosti:** Volá ji `obsluzForum` pro úvod fóra.

<a id="symbol-c23a86bca7a72b4a"></a>
### `tema`

**ID:** `SYMBOL-c23a86bca7a72b4a` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:112`

```javascript
(db, id) =>
```

Načte téma s přezdívkou a rolí autora.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a číslo tématu. Vrací `Promise` s řádkem, nebo `null`. Spojí `temata` a `uzivatele` podle autora. Jen čte. Skrytí nefiltruje; rozhoduje volající.

**Návaznosti:** Volají ji `obsluzForum` a `akce`.

<a id="symbol-d7a45543bc421b87"></a>
### `prispevkyTematu`

**ID:** `SYMBOL-d7a45543bc421b87` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:116`

```javascript
(db, temaId, uid = 0, spravce = 0) =>
```

Načte příspěvky tématu v pořadí vzniku.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo tématu, číslo účtu a příznak správce. Vrací `Promise` s výsledkem `all()`. Přidá přezdívku, roli a příznak smazání autora. Skryté příspěvky vidí jen jejich autor a správce. Nejvýš 500 příspěvků. Jen čte. Delší téma se bez upozornění zkrátí, stránkování příspěvků není.

**Návaznosti:** Volá ji `obsluzForum` pro stránku tématu.

<a id="symbol-e5d7005242c0d79d"></a>
### `zalozTema`

**ID:** `SYMBOL-e5d7005242c0d79d` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:121`

```javascript
export async function zalozTema(db, { kategorie, nazev, uid, text, skryto, duvod })
```

Založí téma a jeho první příspěvek.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a objekt `{ kategorie, nazev, uid, text, skryto, duvod }`. Vrací `Promise` s číslem tématu. Vloží téma s časem vzniku i poslední aktivity a potom první příspěvek se stejným časem, skrytím a důvodem. Zapisuje do tabulek `temata` a `prispevky`. Oba příkazy běží zvlášť bez dávky; při selhání druhého zůstane téma bez příspěvku.

**Návaznosti:** Volá ji `akce` pro nové téma.

<a id="symbol-1b5a014d07613915"></a>
### `odpovez`

**ID:** `SYMBOL-1b5a014d07613915` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:130`

```javascript
export async function odpovez(db, { temaId, uid, text, skryto, duvod })
```

Uloží odpověď do tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a objekt `{ temaId, uid, text, skryto, duvod }`. Vrací `Promise` s číslem příspěvku. Vloží příspěvek. Jen viditelná odpověď posune poslední aktivitu tématu a zvýší počet odpovědí. Zapisuje do tabulek `prispevky` a `temata`. Skrytá odpověď se do počtu nezapočte ani po pozdějším puštění (FIND-D3-2631).

**Návaznosti:** Volá ji `akce` pro odpověď.

<a id="symbol-8fbae89ed0a251b6"></a>
### `prispevek`

**ID:** `SYMBOL-8fbae89ed0a251b6` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:138`

```javascript
(db, id) =>
```

Načte jeden příspěvek.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a číslo příspěvku. Vrací `Promise` s řádkem, nebo `null`. `SELECT *` podle `id`. Jen čte. Skrytí nefiltruje.

**Návaznosti:** Volají ji `akce` (pole `p`) a `nastavSkryti`.

<a id="symbol-a108b8f1e8949f06"></a>
### `oznacVyreseno`

**ID:** `SYMBOL-a108b8f1e8949f06` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:139`

```javascript
(db, temaId, pid) =>
```

Označí příspěvek jako řešení tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo tématu a číslo příspěvku. Vrací `Promise` s výsledkem příkazu. Nastaví `vyreseno_id`. Zapisuje do tabulky `temata`. Předchozí řešení prostě přepíše.

**Návaznosti:** Volá ji `akce` pro „Tohle mi pomohlo“.

<a id="symbol-0a60c265bbf5725b"></a>
### `nahlas`

**ID:** `SYMBOL-0a60c265bbf5725b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:140`

```javascript
(db, pid, uid, duvod) =>
```

Zapíše nahlášení příspěvku.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo příspěvku, číslo účtu a důvod. Vrací `Promise` s výsledkem příkazu. `INSERT OR IGNORE`, takže jeden účet nahlásí příspěvek jen jednou. Zapisuje do tabulky `nahlaseni`. Volající posílá důvod `null`.

**Návaznosti:** Volá ji `akce`; e-mail správcům odejde i při opakovaném nahlášení.

<a id="symbol-2479d25c0b51c249"></a>
### `nastavSkryti`

**ID:** `SYMBOL-2479d25c0b51c249` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:145`

```javascript
export async function nastavSkryti(db, pid, skryto, duvod = null)
```

Skryje nebo zveřejní příspěvek a vyřídí jeho nahlášení.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo příspěvku, příznak skrytí a důvod (výchozí `null`). Vrací `Promise<void>`. Neexistující příspěvek nechá být. Jinak nastaví skrytí a důvod. Je-li to první příspěvek tématu, skryje nebo zveřejní i téma. Všechna nahlášení příspěvku označí jako vyřízená. Zapisuje do tabulek `prispevky`, `temata` a `nahlaseni`. Počet odpovědí ani poslední aktivitu nepřepočítá (FIND-D3-2631). Příkazy běží zvlášť bez dávky.

**Návaznosti:** Volá ji `akce` pro Skrýt a Pustit.

<a id="symbol-50f1802c7a315993"></a>
### `zamkni`

**ID:** `SYMBOL-50f1802c7a315993` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:154`

```javascript
(db, temaId, zamceno) =>
```

Zamkne nebo odemkne téma.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo tématu a příznak. Vrací `Promise` s výsledkem příkazu. Nastaví `zamceno` na 1 nebo 0. Zapisuje do tabulky `temata`. Chyby propaguje.

**Návaznosti:** Volá ji `akce` pro správce.

<a id="symbol-90a51307e4ecd7e7"></a>
### `zablokuj`

**ID:** `SYMBOL-90a51307e4ecd7e7` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:155`

```javascript
(db, uid, blok) =>
```

Zablokuje nebo odblokuje účet.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo účtu a příznak. Vrací `Promise` s výsledkem příkazu. Nastaví `blokovan`, ale jen účtu, který nemá roli správce. Zapisuje do tabulky `uzivatele`. U správce se nic nestane a volající to nehlásí.

**Návaznosti:** Volá ji `akce` pro správce.

<a id="symbol-c5d7998355898649"></a>
### `kKontrole`

**ID:** `SYMBOL-c5d7998355898649` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:157`

```javascript
(db) =>
```

Načte příspěvky, které čekají na správce.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi. Vrací `Promise` s výsledkem `all()`. Vybere nejvýš 100 nejnovějších příspěvků, které jsou skryté nebo mají nevyřízené nahlášení, s autorem, jeho blokací, názvem tématu a počtem nevyřízených nahlášení. Jen čte. Starší položky nad limit se nezobrazí.

**Návaznosti:** Volá ji `obsluzForum` pro `/forum/sprava`.

<a id="symbol-d7a7aa10417d3daf"></a>
### `hledej`

**ID:** `SYMBOL-d7a7aa10417d3daf` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:165`

```javascript
(db, dotaz) =>
```

Vyhledá témata podle názvu nebo textu viditelných příspěvků.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a dotaz. Vrací `Promise` s výsledkem `all()`. Znaky `%`, `_` a zpětné lomítko escapuje a hledá `LIKE` s `ESCAPE` v názvu tématu a v textu neskrytých příspěvků. Jen neskrytá témata, bez opakování, 30 podle poslední aktivity. Jen čte. Hledání rozlišuje diakritiku a velikost písmen mimo ASCII. Prochází celé tabulky bez fulltextového indexu.

**Návaznosti:** Volá ji `obsluzForum` pro `/forum/hledat`.

<a id="symbol-a05c24d8fe03260b"></a>
### `nastavUpozorneni`

**ID:** `SYMBOL-a05c24d8fe03260b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:175`

```javascript
(db, uid, zapnuto, email = null) =>
```

Zapne nebo vypne upozornění e-mailem.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo účtu, příznak a volitelný e-mail. Vrací `Promise` s výsledkem příkazu. Zapnutí nastaví `upozorneni = 1` a e-mail jen tehdy, když je zadaný (jinak ponechá dosavadní). Vypnutí nastaví 0 a e-mail smaže. Zapisuje do tabulky `uzivatele`. Tvar e-mailu nekontroluje.

**Návaznosti:** Volají ji `akce`, `vypnoutZeMailu` a `zpracujEmail`.

<a id="symbol-280fe739e5b67201"></a>
### `odebirej`

**ID:** `SYMBOL-280fe739e5b67201` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:178`

```javascript
(db, uid, temaId) =>
```

Přihlásí účet k odběru tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo účtu a číslo tématu. Vrací `Promise` s výsledkem příkazu. Vloží odběr, nebo u existujícího nastaví `ceka = 0`. Zapisuje do tabulky `odbery`. Odebírání nejde vypnout pro jedno téma.

**Návaznosti:** Volá ji `akce` po založení tématu a po odpovědi.

<a id="symbol-d74da9f909e828e9"></a>
### `precteno`

**ID:** `SYMBOL-d74da9f909e828e9` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:181`

```javascript
(db, uid, temaId) =>
```

Po návštěvě tématu znovu povolí upozornění na něj.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo účtu a číslo tématu. Vrací `Promise` s výsledkem příkazu. Odběr ve stavu `ceka = 1` přepne na 0. Zapisuje do tabulky `odbery`. Bez odběru se nic nestane.

**Návaznosti:** Volá ji `obsluzForum` po zobrazení tématu přihlášenému.

<a id="symbol-ee9c015f45320316"></a>
### `kUpozorneni`

**ID:** `SYMBOL-ee9c015f45320316` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:182`

```javascript
(db, temaId, autorId) =>
```

Najde odběratele, kterým má odejít e-mail o nové odpovědi.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo tématu a číslo autora odpovědi. Vrací `Promise` s řádky `id` a `email`. Odběratelé tématu kromě autora, s `ceka = 0`, zapnutým upozorněním a e-mailem, nesmazaní a neblokovaní; nejvýš 100. Jen čte. Chyby propaguje.

**Návaznosti:** Volá ji `upozorniNaOdpoved`.

<a id="symbol-36c97e9d9aff0d44"></a>
### `upozorneno`

**ID:** `SYMBOL-36c97e9d9aff0d44` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:187`

```javascript
(db, temaId, uid) =>
```

Poznamená, že odběrateli odešel e-mail.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo tématu a číslo účtu. Vrací `Promise` s výsledkem příkazu. Nastaví `ceka = 1`; další e-mail k tématu odejde až po návštěvě. Zapisuje do tabulky `odbery`. Zápis proběhne před odesláním, takže při selhání e-mailu se upozornění neopakuje.

**Návaznosti:** Volá ji `upozorniNaOdpoved`.

<a id="symbol-7b4c383a049dd855"></a>
### `emailySpravcu`

**ID:** `SYMBOL-7b4c383a049dd855` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:188`

```javascript
(db) =>
```

Načte e-maily správců se zapnutými upozorněními.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi. Vrací `Promise` s řádky `email`. Účty s rolí `spravce`, zapnutým upozorněním a e-mailem, nesmazané. Jen čte. Blokaci nekontroluje (správce zablokovat nejde).

**Návaznosti:** Volá ji `upozorniSpravce`.

<a id="symbol-b196c0e23fedcc30"></a>
### `smazTema`

**ID:** `SYMBOL-b196c0e23fedcc30` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:193`

```javascript
export async function smazTema(db, temaId)
```

Natrvalo smaže téma se vším, co k němu patří.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a číslo tématu. Vrací `Promise<void>`. V jedné dávce smaže nahlášení příspěvků tématu, odběry, příspěvky a téma. Nevratně maže data v D1. Kontrolu oprávnění a potvrzení dělá volající.

**Návaznosti:** Volá ji `akce` po potvrzení správcem.

<a id="symbol-316adcda42517911"></a>
### `smazPrispevek`

**ID:** `SYMBOL-316adcda42517911` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:202`

```javascript
export async function smazPrispevek(db, p)
```

Natrvalo smaže jeden příspěvek a přepočítá téma.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a řádek příspěvku. Vrací `Promise<void>`. V jedné dávce smaže nahlášení a příspěvek, zruší řešení, pokud ukazovalo na něj, a nastaví počet odpovědí na počet viditelných příspěvků minus jeden (nejméně 0) a poslední aktivitu na nejnovější viditelný příspěvek (jinak čas vzniku tématu). Nevratně maže data v D1. Na první příspěvek se nesmí použít; to hlídá volající.

**Návaznosti:** Volá ji `akce` po potvrzení správcem.

<a id="symbol-7215fc2d5d78d28c"></a>
### `pocetPrispevkuTematu`

**ID:** `SYMBOL-7215fc2d5d78d28c` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:213`

```javascript
async (db, temaId) =>
```

Spočítá všechny příspěvky tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi a číslo tématu. Vrací `Promise<number>`. `COUNT(*)` včetně skrytých příspěvků; bez výsledku 0. Jen čte. Chyby propaguje.

**Návaznosti:** Volá ji `akce` pro text potvrzení smazání.

<a id="symbol-4a2b75b473d2bb28"></a>
### `smazUcet`

**ID:** `SYMBOL-4a2b75b473d2bb28` · **Umístění:** `Web-GlucoBite/web2/worker/forum/db.js:217`

```javascript
export async function smazUcet(db, uid, iPrispevky)
```

Smaže účet uživatele, volitelně i text jeho příspěvků.

**Vstupy, výsledek, účinky a meze:** Přijímá databázi, číslo účtu a příznak `iPrispevky`. Vrací `Promise<void>`. V jedné dávce účet označí jako smazaný, vymaže přezdívku, kostru, e-mail a upozornění a ID účtu u poskytovatele nahradí `smazano-<číslo>`. Smaže odběry a relace. S `iPrispevky` nahradí text všech příspěvků větou „(Příspěvek smazal autor.)“ a zruší jejich skrytí. Nevratně mění data v D1. Řádek účtu, role a nahlášení zůstávají. Odkrytí příspěvků nepřepočítá počet odpovědí (FIND-D3-2631). Nové přihlášení týmž účtem založí nový účet.

**Návaznosti:** Volá ji `akce` pro smazání účtu.

## Modul `Web-GlucoBite/web2/worker/forum/pravidla.js`

Kategorie, pravidla přezdívek a bezpečné vykreslení textu. `KATEGORIE` má devět položek: Novinky od autora (píše jen správce, odpovídat smějí všichni), Server, Aplikace v telefonu, Senzory a data, Hodinky Garmin, Zkušenosti a tipy, Rodičovská verze (přání a zkušenosti rodin, podle komentáře pro zpětnou vazbu ze stránky pro rodiče), Nápady a Ostatní. `PREZDIVKA_RE` připouští 3 až 24 znaků z písmen české a slovenské abecedy, číslic, mezery, `_` a `-`. `REZERVOVANE_CELE` (19 jmen) a `REZERVOVANE_CAST` (10 částí) obsahují role, název projektu a jméno a příjmení majitele, převedené na kostru. `LIMITY` jsou 5 až 120 znaků názvu a 3 až 8 000 znaků textu.

<a id="symbol-529f5d007ac8104e"></a>
### `kategorie`

**ID:** `SYMBOL-529f5d007ac8104e` · **Umístění:** `Web-GlucoBite/web2/worker/forum/pravidla.js:20`

```javascript
(slug) =>
```

Najde kategorii fóra podle krátkého názvu.

**Vstupy, výsledek, účinky a meze:** Přijímá krátký název. Vrací objekt kategorie, nebo `undefined`. Hledá první shodu v `KATEGORIE`. Nemá vedlejší účinky. Rozlišuje velikost písmen.

**Návaznosti:** Volají ji `obsluzForum`, `akce`, `radekTematu` a `stranaTematu`.

<a id="symbol-ded098d3ace12c68"></a>
### `kostra`

**ID:** `SYMBOL-ded098d3ace12c68` · **Umístění:** `Web-GlucoBite/web2/worker/forum/pravidla.js:26`

```javascript
export function kostra(s)
```

Vytvoří kostru přezdívky pro porovnání podobných jmen.

**Vstupy, výsledek, účinky a meze:** Přijímá přezdívku. Vrací řetězec. Převede na malá písmena bez diakritiky, odstraní mezery, `_` a `-` a znaky podobné písmenům nahradí: 0 → o, 1, `!`, `|` a i → l, 3 → e, 4 → a, 5 → s, 7 → t, 8 → b. Nakonec rn → m a vv → w. Nemá vedlejší účinky. Splývá i a l, takže dvě různé přezdívky mohou mít stejnou kostru a druhá se odmítne jako obsazená.

**Návaznosti:** Volají ji `chybaPrezdivky`, seznamy rezervovaných jmen a `akce` (sloupec `kostra` je jedinečný).

<a id="symbol-7c1e285b9391a9d3"></a>
### `chybaPrezdivky`

**ID:** `SYMBOL-7c1e285b9391a9d3` · **Umístění:** `Web-GlucoBite/web2/worker/forum/pravidla.js:37`

```javascript
export function chybaPrezdivky(prezdivka, { spravce = false } = {})
```

Zkontroluje přezdívku a vrátí českou chybu.

**Vstupy, výsledek, účinky a meze:** Přijímá přezdívku a volbu `spravce` (výchozí false). Vrací `null`, nebo text chyby. Po oříznutí musí mít 3 až 24 znaků, odpovídat `PREZDIVKA_RE` (písmena české a slovenské abecedy, číslice, mezera, `_` a `-`, začátek a konec písmeno nebo číslice) a nesmí obsahovat dvě mezery za sebou. Kromě správce se kostra nesmí rovnat rezervovanému jménu ani obsahovat rezervovanou část (role, název projektu, jméno a příjmení majitele). Nemá vedlejší účinky. Obsazenost přezdívky nekontroluje; tu hlídá databáze.

**Návaznosti:** Volá ji `akce` při uložení přezdívky; testy ji volají přímo.

<a id="symbol-b3df383c424e5597"></a>
### `esc`

**ID:** `SYMBOL-b3df383c424e5597` · **Umístění:** `Web-GlucoBite/web2/worker/forum/pravidla.js:51`

```javascript
(s) =>
```

Escapuje text pro HTML.

**Vstupy, výsledek, účinky a meze:** Přijímá libovolnou hodnotu. Vrací řetězec. Hodnotu převede na řetězec (`null` a `undefined` na prázdný) a nahradí `&`, `<`, `>`, uvozovky a apostrof entitami. Nemá vedlejší účinky. Je určená pro text a hodnoty atributů v uvozovkách.

**Návaznosti:** Volají ji stránky `stranky.js`, `odstavce`, `vykresliText` a `akce`.

<a id="symbol-3bf6ded0730a6c28"></a>
### `vykresliText`

**ID:** `SYMBOL-3bf6ded0730a6c28` · **Umístění:** `Web-GlucoBite/web2/worker/forum/pravidla.js:54`

```javascript
export function vykresliText(text)
```

Převede text příspěvku na bezpečné HTML.

**Vstupy, výsledek, účinky a meze:** Přijímá text příspěvku. Vrací HTML. Nejdřív celý text escapuje. Pak ho rozdělí podle trojitých zpětných apostrofů: liché části jsou bloky kódu, sudé odstavce podle prázdného řádku se zalomením řádků. V odstavcích převede `` `kód` `` na kód, `**tučně**` na tučné písmo a adresy `https://` (na začátku, po mezeře nebo závorce, bez koncové interpunkce) na odkazy s `rel` `nofollow ugc noopener`. Nemá vedlejší účinky. Adresy `http://` odkazem nejsou. Neuzavřený blok kódu trvá do konce textu.

**Návaznosti:** Volají ji `stranaTematu`, `smazatPrispevek` a `sprava`; testy ji volají přímo.

<a id="symbol-0926597d0f08aed4"></a>
### `slug`

**ID:** `SYMBOL-0926597d0f08aed4` · **Umístění:** `Web-GlucoBite/web2/worker/forum/pravidla.js:67`

```javascript
(s) =>
```

Vytvoří krátký text do adresy tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá název. Vrací řetězec nejvýš 60 znaků. Malá písmena bez diakritiky, úseky mimo `a-z0-9` nahradí pomlčkou a krajní pomlčky odstraní. Prázdný výsledek nahradí `tema`. Nemá vedlejší účinky. Adresa tématu se řídí číslem; text slouží jen ke čtení a kanonické adrese.

**Návaznosti:** Volají ji `obsluzForum`, `akce` a `odkazTema`.

<a id="symbol-bc5058a40135686b"></a>
### `kdy`

**ID:** `SYMBOL-bc5058a40135686b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/pravidla.js:69`

```javascript
export function kdy(ms, ted = Date.now())
```

Napíše, jak dávno se něco stalo.

**Vstupy, výsledek, účinky a meze:** Přijímá čas v ms a `ted` (výchozí `Date.now()`). Vrací český text. Rozdíl (záporný jako 0) zaokrouhlí na minuty: pod 1 „právě teď“, pod 60 „před N min“, pod 24 h „před N h“, 1 den „včera“, pod 31 dní „před N dny“, jinak datum ve formátu cs-CZ v časové zóně Europe/Prague. Nemá vedlejší účinky. Zaokrouhluje matematicky, takže 90 s je „před 2 min“.

**Návaznosti:** Volají ji `datum`, `cas`, `radekTematu`, `uvod`, `stranaTematu` a `sprava`.

## Modul `Web-GlucoBite/web2/worker/forum/hlidac.js`

AI hlídač místo zástupce moderátora. Příspěvek se zveřejní hned a skryje se, jen když ho hlídač označí. `PRAVIDLA` jsou rychlá pravidla bez AI: soukromý klíč nebo certifikát, přiřazení hodnoty proměnné typu klíč, heslo nebo token, e-mailová adresa, devítimístné číslo jako telefon (volitelně s předvolbou +420 nebo +421) a rodné číslo. `HLIDAC_PROMPT` popisuje, co skrýt: spam, konkrétní rady k dávkování inzulinu nebo změně léčby (sdílení vlastní zkušenosti je v pořádku), celé jméno, adresu nebo rodné číslo, hesla a klíče, urážky a vydávání se za autora. Běžné dotazy a nesouhlas neskrývá.

<a id="symbol-ccd308dbd8085270"></a>
### `posud`

**ID:** `SYMBOL-ccd308dbd8085270` · **Umístění:** `Web-GlucoBite/web2/worker/forum/hlidac.js:26`

```javascript
export async function posud(env, text)
```

Rozhodne, zda nový příspěvek skrýt ke kontrole správcem.

**Vstupy, výsledek, účinky a meze:** Přijímá `env` a text příspěvku (u tématu název a text). Vrací `Promise` s objektem `{ skryt, duvod }`. První shoda s rychlými pravidly `PRAVIDLA` vrátí skrytí s důvodem „Automaticky: …“. Bez bindingu `AI` příspěvek neskryje. Jinak pošle model přes `spustAI` pokyny `HLIDAC_PROMPT` a prvních 4 000 znaků textu (80 tokenů, teplota 0). Z odpovědi vezme první objekt `{…}` bez vnoření; `skryt: true` vrátí s důvodem „AI hlídač: …“ (nejvýš 200 znaků), jinak neskryje. Volá Workers AI; nic neukládá. Selhání modelu nebo nečitelná odpověď příspěvek neskryje. Rychlá pravidla mohou skrýt i neškodný text, třeba devítimístné číslo; skrytý příspěvek jen čeká na správce.

**Návaznosti:** Volá ho `akce` pro nové téma a odpověď uživatele, který není správce.

## Modul `Web-GlucoBite/web2/worker/forum/posta.js`

Upozornění e-mailem přes transakční API Brevo. `MAX_PRIJEMCU` je 50 e-mailů na jednu odpověď, `PATA` žádá neodpovídat na e-mail. Chyba odeslání nikdy nezablokuje příspěvek.

<a id="symbol-53455faab758493e"></a>
### `postaPripravena`

**ID:** `SYMBOL-53455faab758493e` · **Umístění:** `Web-GlucoBite/web2/worker/forum/posta.js:14`

```javascript
(env) =>
```

Zjistí, zda se smí posílat e-maily fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`. Vrací boolean. Vyžaduje `BREVO_API_KEY` a `FORUM_POSTA` jinou než `vypnuto`. Nemá vedlejší účinky. Platnost klíče neověřuje.

**Návaznosti:** Volají ji `posli`, `upozorniNaOdpoved` a `upozorniSpravce`.

<a id="symbol-8756482df599e987"></a>
### `odstavce`

**ID:** `SYMBOL-8756482df599e987` · **Umístění:** `Web-GlucoBite/web2/worker/forum/posta.js:16`

```javascript
(text) =>
```

Převede text e-mailu na jednoduché HTML.

**Vstupy, výsledek, účinky a meze:** Přijímá text. Vrací HTML. Rozdělí text na odstavce podle prázdného řádku, každý escapuje `esc`, adresy `https://` převede na odkazy a konce řádků na zalomení. Nemá vedlejší účinky. Odkaz končí až mezerou nebo znakem `<`.

**Návaznosti:** Volá ji `posli`.

<a id="symbol-51c1c9c322e3127e"></a>
### `posli`

**ID:** `SYMBOL-51c1c9c322e3127e` · **Umístění:** `Web-GlucoBite/web2/worker/forum/posta.js:19`

```javascript
export async function posli(env, { komu, predmet, text, odhlasit })
```

Odešle jeden e-mail fóra přes transakční API Brevo.

**Vstupy, výsledek, účinky a meze:** Přijímá `env` a objekt `{ komu, predmet, text, odhlasit }`. Vrací `Promise<boolean>`. Bez připravené pošty nebo příjemce vrátí false. Jinak sestaví zprávu s odesílatelem „Fórum GlucoBite“ (adresa z `FORUM_ODESILATEL`, jinak výchozí adresa fóra na doméně projektu), textovou i HTML verzí a štítkem `forum`. S odkazem `odhlasit` přidá hlavičky `List-Unsubscribe` a `List-Unsubscribe-Post`. Pošle POST s klíčem API přes `env.FORUM_FETCH` nebo `fetch` s časovým limitem 8 s. Odesílá e-mail; do logu zapíše jen stav HTTP nebo obecnou větu, bez adresy. Neopakuje se. Výsledek je jen přijetí poskytovatelem, ne doručení.

**Návaznosti:** Volají ji `upozorniNaOdpoved` a `upozorniSpravce`.

<a id="symbol-7eeb1178180ac004"></a>
### `podpisOdhlaseni`

**ID:** `SYMBOL-7eeb1178180ac004` · **Umístění:** `Web-GlucoBite/web2/worker/forum/posta.js:45`

```javascript
(env, uid) =>
```

Spočítá podpis odkazu pro vypnutí upozornění.

**Vstupy, výsledek, účinky a meze:** Přijímá `env` a číslo účtu. Vrací `Promise<string>`. `hmac(FORUM_TAJEMSTVI, "upozorneni:" + číslo)`. Nemá vedlejší účinky. Podpis nemá časovou platnost.

**Návaznosti:** Volají ji `odkazOdhlasit` a `vypnoutZeMailu`.

<a id="symbol-63107d72b3357bb9"></a>
### `odkazOdhlasit`

**ID:** `SYMBOL-63107d72b3357bb9` · **Umístění:** `Web-GlucoBite/web2/worker/forum/posta.js:46`

```javascript
export async function odkazOdhlasit(env, origin, uid)
```

Sestaví odkaz pro vypnutí upozornění jedním kliknutím.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, původ webu a číslo účtu. Vrací `Promise<string>`. Adresa `/forum/upozorneni/vypnout` s parametry `u` a `p`. Nemá vedlejší účinky. Původ přebírá z adresy požadavku.

**Návaznosti:** Volá ji `upozorniNaOdpoved`.

<a id="symbol-5049a233566ad9cf"></a>
### `upozorniNaOdpoved`

**ID:** `SYMBOL-5049a233566ad9cf` · **Umístění:** `Web-GlucoBite/web2/worker/forum/posta.js:53`

```javascript
export async function upozorniNaOdpoved(env, origin, { tema, pid, autor })
```

Pošle odběratelům tématu e-mail o nové viditelné odpovědi.

**Vstupy, výsledek, účinky a meze:** Přijímá `env`, původ webu a objekt `{ tema, pid, autor }`. Vrací `Promise<number>` s počtem přijatých e-mailů. Bez pošty nebo `FORUM_TAJEMSTVI` vrátí 0. Jinak pro nejvýš 50 odběratelů z `kUpozorneni` postupně sestaví odkaz pro vypnutí, nejdřív poznamená odeslání (`upozorneno`) a potom pošle e-mail s přezdívkou autora, názvem tématu, odkazem na odpověď a odkazem pro vypnutí. Text příspěvku v e-mailu není. Zapisuje do tabulky `odbery` a posílá e-maily. Selhané odeslání se neopakuje; další e-mail přijde až po návštěvě tématu.

**Návaznosti:** Volá ji `akce` po viditelné odpovědi, na pozadí přes `naPozadi`.

<a id="symbol-61281668174e91cf"></a>
### `upozorniSpravce`

**ID:** `SYMBOL-61281668174e91cf` · **Umístění:** `Web-GlucoBite/web2/worker/forum/posta.js:76`

```javascript
export async function upozorniSpravce(env, { predmet, text })
```

Pošle zprávu správcům fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá `env` a objekt `{ predmet, text }`. Vrací `Promise<number>`. Adresy vezme z tajemství `FORUM_SPRAVCE` (oddělené čárkou nebo mezerou, jen s `@`) a ze správců se zapnutými upozorněními, převede na malá písmena a odstraní opakování. Pošle nejvýš 5 e-mailů s dovětkem pro správce. Posílá e-maily. Bez připravené pošty vrátí 0.

**Návaznosti:** Volá ji `akce` u nového tématu, skrytého příspěvku a nahlášení.

## Modul `Web-GlucoBite/web2/worker/forum/stranky.js`

HTML stránek fóra. Vše, co pochází od uživatelů, jde přes `esc` nebo `vykresliText`. Formuláře fungují bez JavaScriptu (POST a přesměrování). `STARE_TEMA` je 180 dní, `TEMAT` a `ODPOVEDI` jsou tvary slov pro skloňování. Ikony jsou vložené SVG, takže je CSP nebrání.

<a id="symbol-840ebd8650d57f82"></a>
### `svg`

**ID:** `SYMBOL-840ebd8650d57f82` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:10`

```javascript
(d, { w = 20, tl = 2.5, barva = "currentColor", tr = "" } = {}) =>
```

Vytvoří ikonu jako vložené SVG.

**Vstupy, výsledek, účinky a meze:** Přijímá cestu `d` a volby `w` (20), `tl` (2,5), `barva` (`currentColor`) a `tr` (třída). Vrací HTML. SVG 24 × 24 bez výplně, s tahem, zakulacenými konci a `aria-hidden`. Nemá vedlejší účinky. Parametry neescapuje; volají ho jen pevné ikony `IK`.

**Návaznosti:** Volá ho objekt `IK`.

<a id="symbol-59b693a799e0db24"></a>
### `IK`

**ID:** `SYMBOL-59b693a799e0db24` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:12`

```javascript
const IK = { fajfka, zamek, sipka, plus, lupa, info, kod, hodiny, chyba }
```

Sada devíti ikon fóra bez obrázků a bez JavaScriptu.

**Vstupy, výsledek, účinky a meze:** Každá ikona je funkce s nejvýš jedním parametrem. Vrací HTML ikony. `fajfka` (velikost, výchozí 14), `zamek`, `sipka` (velikost 20, třída `gb-forum-sipka`), `plus`, `lupa`, `info` (barva), `kod`, `hodiny` a `chyba`; každá volá `svg` s pevnou cestou. Nemá vedlejší účinky. Jednotlivé ikony nemají vlastní identitu.

**Návaznosti:** Používají ji štítky, hledání, úvod, kategorie, téma, nové téma, přihlášení, přezdívka a správa.

<a id="symbol-c83fc4027971589a"></a>
### `slovo`

**ID:** `SYMBOL-c83fc4027971589a` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:24`

```javascript
(n, [jedna, dve, pet]) =>
```

Vybere český tvar slova podle počtu.

**Vstupy, výsledek, účinky a meze:** Přijímá počet a trojici tvarů. Vrací tvar. 1 → první tvar, 2 až 4 → druhý, jinak třetí (i 0). Nemá vedlejší účinky. Záporná a desetinná čísla dostanou třetí tvar.

**Návaznosti:** Volají ji `sklonuj`, `radekTematu`, `uvod` a `smazatTema`.

<a id="symbol-e985b57dcead03d0"></a>
### `sklonuj`

**ID:** `SYMBOL-e985b57dcead03d0` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:25`

```javascript
(n, tvary) =>
```

Napíše počet se správným tvarem slova.

**Vstupy, výsledek, účinky a meze:** Přijímá počet a tvary. Vrací text `<počet> <tvar>`. Spojí počet a výsledek `slovo`. Nemá vedlejší účinky.

**Návaznosti:** Volá ji `stranaTematu`.

<a id="symbol-525458af5827574a"></a>
### `datum`

**ID:** `SYMBOL-525458af5827574a` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:28`

```javascript
(ms) =>
```

Napíše datum pro českého čtenáře.

**Vstupy, výsledek, účinky a meze:** Přijímá čas v ms. Vrací text. `toLocaleDateString("cs-CZ")` v časové zóně Europe/Prague; při výjimce použije `kdy`. Nemá vedlejší účinky.

**Návaznosti:** Volají ji `cas`, `radekTematu` a `stranaTematu`.

<a id="symbol-72c1a98e2a35d76c"></a>
### `cas`

**ID:** `SYMBOL-72c1a98e2a35d76c` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:31`

```javascript
(ms) =>
```

Napíše datum a v závorce, jak je to dávno.

**Vstupy, výsledek, účinky a meze:** Přijímá čas v ms. Vrací text. Když se datum a relativní text shodují (u starších záznamů), vrátí jen datum. Nemá vedlejší účinky.

**Návaznosti:** Volá ji `stranaTematu`.

<a id="symbol-42ff7c4c3ba61118"></a>
### `jmeno`

**ID:** `SYMBOL-42ff7c4c3ba61118` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:33`

```javascript
(r, { bezOdznaku = false } = {}) =>
```

Zobrazí jméno autora a případně odznak ověřeného autora.

**Vstupy, výsledek, účinky a meze:** Přijímá řádek s přezdívkou, rolí a příznakem smazání a volbu `bezOdznaku`. Vrací HTML. Smazaný účet ukáže „Smazaný uživatel“, účet bez přezdívky „zatím bez přezdívky“. Jinak escapovanou přezdívku a u role správce odznak „Autor GlucoBite“ s odkazem na pravidla, pokud není `bezOdznaku`. Nemá vedlejší účinky. Odznak přidává jen server podle role; přezdívkou ho napodobit nejde.

**Návaznosti:** Volají ji `lista`, `radekTematu`, `stranaTematu` a `ucet`.

<a id="symbol-644b6fdd9efc97fe"></a>
### `odkazTema`

**ID:** `SYMBOL-644b6fdd9efc97fe` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:38`

```javascript
(t) =>
```

Sestaví adresu tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá řádek tématu. Vrací `/forum/t/<číslo>-<slug>`. Spojí číslo a `slug` názvu. Nemá vedlejší účinky.

**Návaznosti:** Volají ji `radekTematu` a `stranaTematu`.

<a id="symbol-6a9f458ed645a25d"></a>
### `csrf`

**ID:** `SYMBOL-6a9f458ed645a25d` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:39`

```javascript
(token) =>
```

Vytvoří skryté pole s tokenem CSRF.

**Vstupy, výsledek, účinky a meze:** Přijímá token. Vrací HTML. Skryté pole `csrf` s escapovaným tokenem. Nemá vedlejší účinky.

**Návaznosti:** Volají ho všechny formuláře POST v modulu.

<a id="symbol-9f4f3e4349b1d180"></a>
### `drobecky`

**ID:** `SYMBOL-9f4f3e4349b1d180` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:40`

```javascript
(...casti) =>
```

Vytvoří drobečkovou navigaci fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá části jako HTML. Vrací HTML odstavce. Začne odkazem Fórum a připojí neprázdné části oddělené „ › “. Nemá vedlejší účinky. Části musí být už escapované. `vSablone` drobečky přesune do navigace šablony.

**Návaznosti:** Volají ji stránky kategorie, tématu, nového tématu, přihlášení, účtu a správy.

<a id="symbol-e3802a0eaba2cbdf"></a>
### `stitekVyreseno`

**ID:** `SYMBOL-e3802a0eaba2cbdf` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:41`

```javascript
(text = "Vyřešeno") =>
```

Vytvoří štítek vyřešeného tématu nebo řešení.

**Vstupy, výsledek, účinky a meze:** Přijímá text (výchozí „Vyřešeno“). Vrací HTML. Ikona fajfky a text. Nemá vedlejší účinky. Text neescapuje; dostává jen pevné texty.

**Návaznosti:** Volají ho `radekTematu` a `stranaTematu`.

<a id="symbol-988f4439c5ddd3fa"></a>
### `stitekZamceno`

**ID:** `SYMBOL-988f4439c5ddd3fa` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:42`

```javascript
() =>
```

Vytvoří štítek zamčeného tématu.

**Vstupy, výsledek, účinky a meze:** Nemá vstupy. Vrací HTML. Ikona zámku a text „Zamčeno“. Nemá vedlejší účinky.

**Návaznosti:** Volají ho `radekTematu` a `stranaTematu`.

<a id="symbol-3f9325e13b1cbd9d"></a>
### `pripominka`

**ID:** `SYMBOL-3f9325e13b1cbd9d` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:43`

```javascript
(texty) =>
```

Vytvoří seznam připomínek s ikonami.

**Vstupy, výsledek, účinky a meze:** Přijímá pole dvojic ikona a text. Vrací HTML seznamu. Každou dvojici vloží jako položku. Nemá vedlejší účinky. Text neescapuje; obsahuje pevné HTML.

**Návaznosti:** Volají ji `stranaTematu` a `noveTema`.

<a id="symbol-99bf1f6ff6b0eec5"></a>
### `lista`

**ID:** `SYMBOL-99bf1f6ff6b0eec5` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:45`

```javascript
export function lista(u, { navrat = "/forum" } = {})
```

Vytvoří horní lištu fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá uživatele a volbu `navrat` (výchozí `/forum`). Vrací HTML. Nepřihlášenému ukáže, že číst může každý, a odkaz na přihlášení s návratem. Přihlášenému jméno, poznámku o blokaci, u správce odkaz Správa a odkaz Můj účet. Nemá vedlejší účinky. Návrat kóduje `encodeURIComponent`.

**Návaznosti:** Volají ji `obsluzForum` a `akce` před obsahem stránky.

<a id="symbol-135e8d46aef5d6a2"></a>
### Funkce `hledani()`

**ID:** `SYMBOL-135e8d46aef5d6a2` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:54`

```javascript
export function hledani(q = "")
```

Vytvoří vyhledávací formulář fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá dotaz (výchozí prázdný). Vrací HTML. Formulář GET na `/forum/hledat` s polem `q` (3 až 80 znaků) a escapovanou hodnotou. Nemá vedlejší účinky. Délku hlídá prohlížeč i `obsluzForum`.

**Návaznosti:** Volají ho `uvod` a `obsluzForum` pro hledání.

<a id="symbol-324ca27166ec831e"></a>
### `radekTematu`

**ID:** `SYMBOL-324ca27166ec831e` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:62`

```javascript
function radekTematu(t, { sKategorii = false } = {})
```

Vytvoří řádek seznamu témat.

**Vstupy, výsledek, účinky a meze:** Přijímá téma a volbu `sKategorii`. Vrací HTML položky. Ukáže štítky Vyřešeno a Zamčeno, odkaz s escapovaným názvem, údaje (kategorie, kdo a kdy založil, u skrytého „čeká na kontrolu“), počet odpovědí se správným tvarem a poslední aktivitu se jménem posledního autora, nebo „zatím bez odpovědi“. Nemá vedlejší účinky. Výsledky hledání nemají přezdívku autora, takže údaj „založil(a)“ chybí.

**Návaznosti:** Volá ho `tabulkaTemat`.

<a id="symbol-b03714ad711235f3"></a>
### `tabulkaTemat`

**ID:** `SYMBOL-b03714ad711235f3` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:75`

```javascript
(temata, opts) =>
```

Vytvoří seznam témat s hlavičkou sloupců.

**Vstupy, výsledek, účinky a meze:** Přijímá pole témat a volby. Vrací HTML. Hlavička Téma, Odpovědi, Poslední aktivita (skrytá pro čtečky) a řádky `radekTematu`. Nemá vedlejší účinky.

**Návaznosti:** Volají ji `uvod`, `stranaKategorie` a `vysledkyHledani`.

<a id="symbol-2eaeadafffa39788"></a>
### `uvod`

**ID:** `SYMBOL-2eaeadafffa39788` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:79`

```javascript
export function uvod({ pocty, posledni })
```

Vytvoří úvodní stránku fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá objekt `{ pocty, posledni }`. Vrací HTML. Nadpis, hledání, rychlé odkazy (Časté otázky, Řešení potíží, Pomocník webu, pravidla), dlaždice devíti kategorií s počtem témat, popisem a posledním tématem, nejnovější aktivitu nebo výzvu a pruh s upozorněním, že fórum neradí s léčbou ani dávkováním. Nemá vedlejší účinky. Kategorie bez témat ukáže s nulou.

**Návaznosti:** Volá ho `obsluzForum` pro `/forum`.

<a id="novy-symbol-forum-stranky-radek"></a>
### Nový symbol mimo zmrazený inventář: `radek` (uvnitř `uvod`)

**ID:** žádné (nový symbol, není ve zmrazeném inventáři) · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:81–89`

```javascript
(k) =>
```

Vytvoří řádek kategorie na úvodní stránce fóra.

**Vstupy, výsledek, účinky a meze:** Lokální funkce uvnitř [`uvod`](#symbol-2eaeadafffa39788) (ř. 81–89). Pro kategorii `k` vrátí řádek seznamu kategorií s odkazem `/forum/k/<slug>`: počet témat z `pocty` (bez záznamu 0) se slovem ve správném tvaru, escapovaný název a popis, odznak „Píše jen autor“ u kategorie jen pro správce, poslední téma s časem nebo text „Zatím bez témat“ a ikonu šipky. `slug` pochází z pevného seznamu kategorií a neescapuje se. Nemá vedlejší účinky. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Návaznosti:** Volá ji jen `uvod` pro každou položku `KATEGORIE`.

<a id="symbol-07f88b0159cdc261"></a>
### `stranaKategorie`

**ID:** `SYMBOL-07f88b0159cdc261` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:106`

```javascript
export function stranaKategorie(k, temata, strana, u)
```

Vytvoří stránku kategorie.

**Vstupy, výsledek, účinky a meze:** Přijímá kategorii, pole témat, číslo strany od 0 a uživatele. Vrací HTML. Drobečky, nadpis a popis. Tlačítko Nové téma pro neblokovaného přihlášeného (u Novinek jen správce), jinak výzvu k přihlášení (ne u Novinek). Tabulka témat nebo prázdný text a stránkování Novější a Starší. Nemá vedlejší účinky. Odkaz Starší se ukáže, když je na straně přesně 30 témat, i když další strana bude prázdná.

**Návaznosti:** Volá ji `obsluzForum`.

<a id="symbol-0788aa4c2e02e027"></a>
### `stranaTematu`

**ID:** `SYMBOL-0788aa4c2e02e027` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:120`

```javascript
export function stranaTematu(t, prispevky, u, token)
```

Vytvoří stránku tématu s příspěvky a formulářem odpovědi.

**Vstupy, výsledek, účinky a meze:** Přijímá téma, příspěvky, uživatele a token CSRF. Vrací HTML. Drobečky, štítky, nadpis, kdo a kdy téma založil a počet odpovědí. Téma bez aktivity přes 180 dní dostane upozornění na možné změny návodů. Každý příspěvek má kotvu `p<číslo>`, pruh ověřeného autora nebo řešení, datum, pořadí a text přes `vykresliText`; skrytý příspěvek nese upozornění (správce vidí důvod). Akce: označit řešení (autor tématu nebo správce, ne u prvního a skrytého), nahlásit cizí příspěvek, Skrýt a Pustit a Smazat (správce, smazat ne u prvního). Správce má navíc zamknutí a smazání tématu. Dole formulář odpovědi, poznámka o zamčení nebo výzva k přihlášení účtem Google. Nemá vedlejší účinky. Pořadí `#n` se počítá jen z načtených příspěvků.

**Návaznosti:** Volá ji `obsluzForum`.

<a id="symbol-ba6a32b3aae0a754"></a>
### `noveTema`

**ID:** `SYMBOL-ba6a32b3aae0a754` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:173`

```javascript
export function noveTema(k, u, token, chyba = "", hodnoty = {})
```

Vytvoří formulář nového tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá kategorii, uživatele, token, chybu a dříve zadané hodnoty. Vrací HTML. Výběr kategorie (Novinky jen pro správce), název 5 až 120 znaků, text 3 až 8 000 znaků, chybová hláška a rady, jak napsat dobrý dotaz. Nemá vedlejší účinky. Uživatel musí existovat (čte se jeho role).

**Návaznosti:** Volají ho `obsluzForum` a `akce` při chybě.

<a id="symbol-35ba37a90322d024"></a>
### `kroky`

**ID:** `SYMBOL-35ba37a90322d024` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:200`

```javascript
(krok) =>
```

Vytvoří ukazatel tří kroků registrace.

**Vstupy, výsledek, účinky a meze:** Přijímá číslo aktuálního kroku. Vrací HTML. Přihlášení, Přezdívka a Můžete psát; hotové kroky mají fajfku, aktuální `aria-current`. Nemá vedlejší účinky.

**Návaznosti:** Volají ho `prihlaseni` (krok 1) a `prezdivka` (krok 2).

<a id="symbol-0be0451371ab6244"></a>
### `prihlaseni`

**ID:** `SYMBOL-0be0451371ab6244` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:203`

```javascript
export function prihlaseni(poskytovatele, navrat, nahled)
```

Vytvoří stránku přihlášení do fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá dostupné poskytovatele, návrat a příznak náhledu. Vrací HTML. Tlačítko každého nastaveného poskytovatele (Google, případně Facebook) s návratem, nebo upozornění „Přihlášení přes Google zatím není zapnuté.“ V náhledu odkazy na zkušební přihlášení jako autor nebo člen. Odpovědi na otázky, co fórum ukládá, proč není heslo a jak smazat účet, a odkaz na ochranu osobních údajů. Nemá vedlejší účinky. Odpověď o ukládání e-mailu uvádí i dočasné uložení u nového účtu a to, že bez zvolené přezdívky e-mail zůstane uložený (FIND-D3-2632). Texty zmiňují jen účet Google, i když kód umí i Facebook (FIND-D3-3435).

**Návaznosti:** Volá ji `obsluzForum`.

<a id="symbol-6a0371bad2af2c96"></a>
### `VOLBA_UPOZORNENI`

**ID:** `SYMBOL-6a0371bad2af2c96` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:225`

```javascript
(chce) =>
```

Vytvoří zaškrtávátko pro upozornění na odpovědi.

**Vstupy, výsledek, účinky a meze:** Přijímá příznak předvolby. Vrací HTML. Volba „Pošlete mi e-mail, když mi někdo odpoví“ s vysvětlením (e-mail účtu Google, jeden e-mail na téma, vypnutí jedním kliknutím). Nemá vedlejší účinky.

**Návaznosti:** Volá ji `prezdivka`, jen když je e-mail k dispozici.

<a id="symbol-d81188d4d076b97b"></a>
### `smazatTema`

**ID:** `SYMBOL-d81188d4d076b97b` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:230`

```javascript
export function smazatTema(token, t, pocet)
```

Vytvoří potvrzení nevratného smazání tématu.

**Vstupy, výsledek, účinky a meze:** Přijímá token, téma a počet příspěvků. Vrací HTML. Název, počet příspěvků se správným tvarem, varování a doporučení téma raději zamknout. Formulář posílá `potvrzeno=1`. Nemá vedlejší účinky.

**Návaznosti:** Volá ho `akce` pro smazání tématu i prvního příspěvku.

<a id="symbol-b04347418f7d9ef3"></a>
### `smazatPrispevek`

**ID:** `SYMBOL-b04347418f7d9ef3` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:241`

```javascript
export function smazatPrispevek(token, p, t, zpet = "")
```

Vytvoří potvrzení nevratného smazání příspěvku.

**Vstupy, výsledek, účinky a meze:** Přijímá token, příspěvek, téma a návrat. Vrací HTML. Citace textu, varování, doporučení použít Skrýt a formulář s `potvrzeno=1` a případným návratem. Nemá vedlejší účinky.

**Návaznosti:** Volá ho `akce`.

<a id="symbol-0bd343b469ea7357"></a>
### `vypnoutUpozorneni`

**ID:** `SYMBOL-0bd343b469ea7357` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:252`

```javascript
export function vypnoutUpozorneni(akce)
```

Vytvoří potvrzení vypnutí upozornění z e-mailu.

**Vstupy, výsledek, účinky a meze:** Přijímá adresu akce. Vrací HTML. Vysvětlení, že se smaže e-mail a účet zůstane, a formulář POST na escapovanou adresu. Nemá vedlejší účinky.

**Návaznosti:** Volá ho `vypnoutZeMailu` u GET.

<a id="symbol-00f53c82f8a5f364"></a>
### `prezdivka`

**ID:** `SYMBOL-00f53c82f8a5f364` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:259`

```javascript
export function prezdivka(token, chyba = "", hodnota = "", navrat = "/forum", { maEmail = true, chce = false, pripomenout = false } = {})
```

Vytvoří krok výběru přezdívky.

**Vstupy, výsledek, účinky a meze:** Přijímá token, chybu, hodnotu, návrat a volby `maEmail`, `chce` a `pripomenout`. Vrací HTML. Pole přezdívky (3 až 24 znaků), pravidla přezdívky, volba upozornění (jen s e-mailem) a povinné potvrzení pravidel. S `pripomenout` přidá dialog, zda uživatel opravdu nechce upozornění; obě tlačítka formulář znovu odešlou s rozhodnutím. Nemá vedlejší účinky. Přezdívku později změnit nejde (stránka to říká).

**Návaznosti:** Volají ji `obsluzForum` a `akce`.

<a id="symbol-9c8ed66a64f19778"></a>
### `ucet`

**ID:** `SYMBOL-9c8ed66a64f19778` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:289`

```javascript
export function ucet(u, token)
```

Vytvoří stránku Můj účet.

**Vstupy, výsledek, účinky a meze:** Přijímá uživatele a token. Vrací HTML. Přezdívka, poskytovatel přihlášení a odhlášení. Stav upozornění (zapnuto, čeká na e-mail, vypnuto) s formuláři. Smazání účtu s volbou smazat i text příspěvků a povinným potvrzením. Nemá vedlejší účinky.

**Návaznosti:** Volá ji `obsluzForum`.

<a id="symbol-61f592347157104e"></a>
### `sprava`

**ID:** `SYMBOL-61f592347157104e` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:314`

```javascript
export function sprava(polozky, token)
```

Vytvoří stránku správy fóra.

**Vstupy, výsledek, účinky a meze:** Přijímá položky ke kontrole a token. Vrací HTML. U každého příspěvku odkaz do tématu, autora, čas, počet nahlášení, skrytí, důvod a text. Akce Pustit, Nechat skryté, Smazat a Zablokovat nebo Odblokovat autora se vrací na správu. Bez položek „Nic nečeká na kontrolu“. Nemá vedlejší účinky.

**Návaznosti:** Volá ji `obsluzForum` jen pro správce.

<a id="symbol-de91a34460b2b9d2"></a>
### `vysledkyHledani`

**ID:** `SYMBOL-de91a34460b2b9d2` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:331`

```javascript
export function vysledkyHledani(q, temata)
```

Vytvoří výsledky hledání.

**Vstupy, výsledek, účinky a meze:** Přijímá dotaz a nalezená témata. Vrací HTML. Nadpis s escapovaným dotazem a tabulka s kategoriemi, nebo text „Nic nenalezeno“. Nemá vedlejší účinky.

**Návaznosti:** Volá ji `obsluzForum`.

<a id="symbol-25d3d42c36730a66"></a>
### `zprava`

**ID:** `SYMBOL-25d3d42c36730a66` · **Umístění:** `Web-GlucoBite/web2/worker/forum/stranky.js:336`

```javascript
(nadpis, text) =>
```

Vytvoří kartu se zprávou a odkazem zpět na fórum.

**Vstupy, výsledek, účinky a meze:** Přijímá nadpis a text. Vrací HTML. Nadpis escapuje, text vloží jako HTML. Nemá vedlejší účinky. Text se neescapuje; volající vkládají pevné HTML a proměnné části musí escapovat sami.

**Návaznosti:** Volají ji `obsluzForum`, `akce` a `vypnoutZeMailu`.
