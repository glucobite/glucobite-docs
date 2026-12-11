# Samostatná registrace zájmu o studii: všech 17 funkcí

[Reference implementace](../README.md) · [Tok formuláře, API a provozní meze](../../technika/studie-samostatna-registrace.md)

Tento modul je samostatný projekt v adresáři `Landing page - studie/cloudflare-pages`. Sběr zájmu vede k pokusu předat e-mail provozovateli přes externího poskytovatele. Není to registrace účtu GlucoBite, newsletter informačního webu ani automatické přijetí do studie. Kód a text checkboxu nedokládají schválení studie, informovaný souhlas, DPIA či skutečné nasazení.

Jsou zde čtyři zdroje: `functions/api/config.js`, `functions/api/signup.js`, `lib/shared.js` a `public/assets/app.js`. Původních osm pojmenovaných funkcí doplňuje devět skutečných anonymních callable těl; konstanty, DOMpole a vestavěné `Boolean` nejsou uměle nové funkce. Vlastní zdroje byly přečteny celé 5. listopadu 2026. Nic nebylo importováno ani spuštěno a žádný formulář, účet, token, mail či síťový požadavek nebyl vytvořen.

JavaScript zde nemá TypeScriptové anotace. U karet je skutečný zápis parametrů a odděleně odvozený dynamický kontrakt. Ten není běhovou typovou kontrolou ani slibem, že externí služba hodnoty skutečně dodala. U chráněných URL jsou v pracovních dokladech oddělené raw otisky a výslovně nedoslovné bezpečné výřezy; konkrétní endpointy, kontakty a projektové identifikátory se neopisují.

## Uzávěr a sdílené údaje

Browserová IIFE drží `form`, `submit`, `status`, `turnstileError`, měnitelný `turnstileToken` s počátkem `''` a `widgetId` s počátkem `null`. Přidává lokální `reduceMotion` a ve větvi animace `observer`. Pouze nepřítomný formulář má vnější nullguard. DOMselektory a lokální cesty jsou část algoritmu, nejsou účastnické údaje.

Serverové konstanty jsou množina sedmi povolených klíčů, množina pěti voleb zařízení a jednoduchý e-mailový regex. `JSON_HEADERS` obsahuje čtyři výchozí hlavičky, nikoli CORSautorizaci nebo zmrazený bezpečnostní objekt. Nastavení prostředí je popsáno jen názvy v technickém toku; skutečné hodnoty se nečetly.

<a id="symbol-f0487ecad303cc40"></a>

## 1. onRequestGet

ID: `SYMBOL-f0487ecad303cc40`. Zdroj `Landing page - studie/cloudflare-pages/functions/api/config.js:3`, konec jednotky na řádku 6.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
export const onRequestGet = async ({ env }) => {
```

Odvozený dynamický kontrakt: `({ env }) → Promise<Response>`.

**Účel.** Cloudflare GET veřejné konfigurace

**Vstupy.** Kontext s env; čte jen env.TURNSTILE_SITE_KEY.

**Výstup.** `Promise<Response>`;503 `configuration_unavailable` při vyhodnocený jako nepravdivý veřejný klíč widgetu, jinak200 JSON s jediným polem turnstileSiteKey.

**Postup a větve.** Testuje pouze pravdivost. Není zde typová kontrola klíče, autentizace ani kontrola Origin.

**Vedlejší účinky.** Serializace a sestavení odpovědi přes vlastní json; žádný externí fetch.

**Chyby a omezení.** Pravdivá nesprávně nakonfigurovaná hodnota se sama neověří. Chyby přístupu ke kontextu či serializace nejsou v této funkci zachyceny.

**Čas, souběh a životnost.** Bez uložení, cache či vlastního retry. Async obálka nepředstavuje background queue.

**Volající a návaznosti.** Browser loadTurnstile volá GET /api/config; Pages registruje GET podle umístění tohoto souboru, skutečné nasazení není doloženo.

**Ruční příklad `STUDY17-01` — neprovedený.** Sitekey chybí: ručně očekáváme503. Symbolický vyhodnocený jako pravdivý klíč vrátí200; žádný skutečný klíč nebyl čten.

<a id="symbol-9b76f3bf6f22523d"></a>

## 2. verifyTurnstile

ID: `SYMBOL-9b76f3bf6f22523d`. Zdroj `Landing page - studie/cloudflare-pages/functions/api/signup.js:10`, konec jednotky na řádku 22.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
const verifyTurnstile = async (token, request, env) => {
```

Odvozený dynamický kontrakt: `(token, request, env) → Promise<unknown | null>`.

**Účel.** Delegované ověření Turnstile

**Vstupy.** token bez vlastní validace, request s headers.get a env.TURNSTILE_SECRET_KEY.

**Výstup.** `Promise<unknown | null>`; JSONvýsledek poskytovatele, null při HTTP neúspěchu, případně odmítnutý Promise.

**Postup a větve.** Vytvoří FormData se secret a response, volitelně remoteip z CF-Connecting-IP. Odešle POST na pevný endpoint poskytovatele. Non-ok vrátínull; jinak await response.json.

**Vedlejší účinky.** Externí request se secret/tokenem a případnou IP adresou; Řádek 16 s URL je ve pracovním výřezu celý vynechán.

**Chyby a omezení.** Fetch nebo parsování JSON chyba se zde nechytá. Funkce sama nekontroluje success/hostname/action; to udělá caller. Žádný explicitní timeout/AbortController.

**Čas, souběh a životnost.** Awaited síťové volání, žádné zrušení, retry či lokální rate limit.

**Volající a návaznosti.** Pouze onRequestPost po lokálních validacích. Jeho catch převádí chybu ověření na odmítnutí400.

**Ruční příklad `STUDY17-02` — neprovedený.** Při symbolické HTTP neúspěšné odpovědi je výsledek `null`; při chyběparsování JSONru se Promise odmítne a caller nesmí pokračovat k mailu.

<a id="symbol-4be6a6cd214a7756"></a>

## 3. sendEmail

ID: `SYMBOL-4be6a6cd214a7756`. Zdroj `Landing page - studie/cloudflare-pages/functions/api/signup.js:24`, konec jednotky na řádku 54.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
const sendEmail = async (signup, env) => {
```

Odvozený dynamický kontrakt: `(signup, env) → Promise<Response>`.

**Účel.** Příprava a předání e-mailu poskytovateli

**Vstupy.** signup s email a wearables; env.RESEND_API_KEY,RESEND_FROM,SIGNUP_TO_EMAIL. Jejich skutečné hodnoty nebyly čteny.

**Výstup.** `Promise<Response>` z fetch; vlastní helper neověřuje ok a nečte potvrzení doručení.

**Postup a větve.** Přeloží přesnou volbu wearables do popisku, sestaví text a JSON požadavek: from, `to` s jednou adresou z prostředí,`reply_to` nastavené na e-mail uchazeče,subject,text. Hlavička Authorization používá Bearer z env.

**Vedlejší účinky.** Předává registrační údaje externímu mailovému poskytovateli a cílové schránce. Pevný endpoint řádek 40 se nekopíruje.

**Chyby a omezení.** Neodesílá uvítání uchazeči: uchazeč je reply_to, příjemce je env.SIGNUP_TO_EMAIL. Žádný timeout/retry/idempotence/durableoutbox. Textové tvrzení o kategorii dat není právním posouzením.

**Čas, souběh a životnost.** Async request může být poskytovatelem přijat i při pozdější chybě nebo chybějící odpovědi. Není zaručeno, že opakování nevytvoří druhý e-mail.

**Volající a návaznosti.** onRequestPost předá lokálně ověřený objekt s normalizovaným e-mailem a následně vyhodnotí response.ok.

**Ruční příklad `STUDY17-03` — neprovedený.** Poskytovatel vrátíúspěšnou HTTP odpověď: caller může oznámit200, ale není doloženo doručení do schránky. Při chybě spojení nelze tvrdit, že nic neodešlo.

<a id="symbol-f1d9163b47f64230"></a>

## 4. onRequestPost

ID: `SYMBOL-f1d9163b47f64230`. Zdroj `Landing page - studie/cloudflare-pages/functions/api/signup.js:56`, konec jednotky na řádku 99.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
export const onRequestPost = async ({ request, env }) => {
```

Odvozený dynamický kontrakt: `({ request, env }) → Promise<Response>`.

**Účel.** POST registrace zájmu

**Vstupy.** Kontext request/env; objekt JSON se sedmi povolenými klíči. Žádný uživatelský JWT nebo přihlášený účet není vstupní podmínkou tohoto vlastního kódu.

**Výstup.** `Promise<Response>`:200 s `ok: true` nebo podle přesné větve403/415/413/503/400/502.

**Postup a větve.** Nejprve prověří Origin, prefix Content-Type, číselnou hodnotu hlavičky Content-Length a pět povinných proměnných prostředí. Potom parsuje JSON, kontroluje objekt a názvy klíčů. Následuje povinný řetězec website a větev honeypotu. Teprve poté ověří e-mail, tři přesná true, volbu zařízení a délku tokenu. Nakonec zkontroluje výsledek Turnstile a úspěšný HTTP stav mailového poskytovatele. Technická karta uvádí přesné pořadí a návratové stavy.

**Vedlejší účinky.** Po úspěšných branách může externě ověřit token a předat mail. Nezapisuje vlastní DB/KV/D1/R2 ani seznam účastníků.

**Chyby a omezení.** Content-Length je jen Number(header||0)>8192, nikoli měření těla; chybějící hodnota 0 ani NaN limit nepřekročí. MIME je prefix, takže sám nevylučuje jiný text začínající application/json. Honeypot uspěje před email/consent/validací tokenu, ale až po dřívějších branách.

**Čas, souběh a životnost.** Žádný na účet/IP limit, idempotence, persistentní fronta, rollback nebo explicitní timeout. Honeypot/Turnstile nejsou přihlášení a tvrzení checkboxu není ověřená způsobilost.

**Volající a návaznosti.** Browser submitposílá POST /api/signup; importuje vlastní json/originAllowed a deleguje verifyTurnstile/sendEmail. Ostatní GlucoBite backend sem nepatří.

**Ruční příklad `STUDY17-04` — neprovedený.** Objekt s neprázdným textové pole websiteem a chybným emailem po průchodu vnějšími branami vrátí200bezmailu; objekt s neznámým klíčem je odmítnut ještě před honeypotem.

<a id="symbol-21851928b30b7189"></a>

## 5. json

ID: `SYMBOL-21851928b30b7189`. Zdroj `Landing page - studie/cloudflare-pages/lib/shared.js:8`, konec jednotky na řádku 11.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
export const json = (body, status = 200) => new Response(JSON.stringify(body), {
```

Odvozený dynamický kontrakt: `(body, status = 200) → Response`.

**Účel.** Společná JSON odpověď

**Vstupy.** body libovolná hodnota pro JSON.stringify; status má skutečný výchozí hodnotu 200.

**Výstup.** Response vytvořený z JSON.stringify(body), status a JSON_HEADERS.

**Postup a větve.** Používá čtyři sdílené hlavičky: JSON s UTF-8,no-store/max-age0,noindex/nofollow/noarchive/nosnippet,nosniff.

**Vedlejší účinky.** Pouze serializace a objekt odpovědi; nedělá síť ani úložiště.

**Chyby a omezení.** Výjimky JSON.stringify či Responsekonstruktoru se propagují. Helper nepřidává Access-Control-Allow-Origin nebo autentizaci. Sdílená constreference na hlavičkový objekt není Object.freeze.

**Čas, souběh a životnost.** Synchronní helper, bez vlastního cache nebo loggeru.

**Volající a návaznosti.** GET konfigurace a POST registrace používají stejnou obálku pro úspěchy i chyby.

**Ruční příklad `STUDY17-05` — neprovedený.** Předáme symbolické {ok:true} bez parametru status: vznikne odpověď s výchozí hodnotou 200 a deklarovanými čtyřmi hlavičkami; nic nebylo spuštěno.

<a id="symbol-bd8aefaed64e80fa"></a>

## 6. originAllowed

ID: `SYMBOL-bd8aefaed64e80fa`. Zdroj `Landing page - studie/cloudflare-pages/lib/shared.js:13`, konec jednotky na řádku 16.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
export const originAllowed = (request, env) => {
```

Odvozený dynamický kontrakt: `(request, env) → boolean`.

**Účel.** Přesná brána Origin

**Vstupy.** request.headers.get("Origin") a env.PUBLIC_ORIGIN.

**Výstup.** Boolean pro neprázdný nakonfigurovaný řetězec a přesnou shodu hlavičky.

**Postup a větve.** String(env.PUBLIC_ORIGIN||"") odstraní právě jeden poslední znakslash přes /\/$/; Origin požadavku se neupravuje. Porovnání je striktní ===.

**Vedlejší účinky.** Žádné I/O ani načtení skutečné konfigurace v této dokumentaci.

**Chyby a omezení.** Neověřuje URLschéma, hostname, port či identitu člověka; žádná normalizace case, žádný implicitní wildcard. Origin mimo prohlížeč lze nastavit, takže nejde o účetní autentizaci.

**Čas, souběh a životnost.** Synchronní výpočet nad jedním requestem, bez cookies/sessions/obsluhy preflight CORS.

**Volající a návaznosti.** První vlastní brána onRequestPost. GET konfigurace ji nevolá.

**Ruční příklad `STUDY17-06` — neprovedený.** Chybějící očekávaný Origin odmítne. Jiná velikost písmen nebo origin s dodatečným slash nemá zaručenou shodu; upravuje se pouze jednou nakonfigurovaná strana.

<a id="symbol-03fa95b6e68cecad"></a>

## 7. showStatus

ID: `SYMBOL-03fa95b6e68cecad`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:13`, konec jednotky na řádku 20.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
const showStatus = (kind, message) => {
```

Odvozený dynamický kontrakt: `(kind, message) → undefined`.

**Účel.** Zobrazení výsledkové zprávy

**Vstupy.** kind a message, sdílený statusprvek DOM zachycený v browserové IIFE.

**Výstup.** undefined; upraví text/atributy/styly nebo vyhodí při neplatném DOMpředpokladu.

**Postup a větve.** Odhalí status, nastaví textContent, rolealert pouze pro`kind === "error"` jinakstatus. Zelený styl jen při `kind === "success"`, všechny ostatní kind mají červený styl.

**Vedlejší účinky.** Mění DOM; nepoužívá innerHTML a neukládá ani neposílá data.

**Chyby a omezení.** Chybějící prvek stavu nemá guard. Textové vykreslení neznamená potvrzení doručené přihlášky; výjimku helper nezachytává.

**Čas, souběh a životnost.** Synchronní, žádný timer, odstranění zprávy či vlastní stav požadavku.

**Volající a návaznosti.** Submitcallback pro chybějící token, HTTPúspěch a catch.

**Ruční příklad `STUDY17-07` — neprovedený.** Pro neznámý symbolický kind je role status, ale chybové barvy; nejde o fallbacksuccess.

<a id="symbol-89a84c3943cb26f8"></a>

## 8. loadTurnstile

ID: `SYMBOL-89a84c3943cb26f8`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:22`, konec jednotky na řádku 39.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
const loadTurnstile = async () => {
```

Odvozený dynamický kontrakt: `() → Promise<void>`.

**Účel.** Načtení konfigurace a vytvoření widgetu

**Vstupy.** Bez parametrů; sdílené reference DOM a token/widgetId z IIFE. Očekává browserfetch a globální window.turnstile.

**Výstup.** `Promise<void>`; vnitřní catch běžných chyb, ale catchDOMoperace mohou samy vyhodit.

**Postup a větve.** GET/api/config se same-origincredentials/no-store, požaduje úspěšnou HTTP odpověď, načteJSONa vyhodnocený jako pravdivý veřejný klíč widgetu+SDK, renderuje #turnstile-widget s actionstudy_signup a třemi callbacks. Uloží vrácené widgetId.

**Vedlejší účinky.** Síťový GET a vykreslení SDK jsou pouze popsané; žádné skutečné volání ani prohlížeč neproběhly.

**Chyby a omezení.** Při chybě ukáže turnstileError a zakáže submit. Bez retry/čekánínapřipravenost SDK. Postup zaregistrován jen na windowload, takže dodatečné zaregistrování po události nemá vlastní okamžitou náhradu.

**Čas, souběh a životnost.** Listenerje once, ale funkce sama nemá guard proti opakovanému přímému volání/vytvoření dalšího widgetu ani cleanup.

**Volající a návaznosti.** IIFE registruje jako posluchač události load; tři callbacks spravují jen token/error.

**Ruční příklad `STUDY17-08` — neprovedený.** Chybný config nebo chybějící SDK vede na zobrazenou chybu a disabledsubmit. Žádný úspěšný budoucí callback automaticky neskryje dříve ukázanou chybovou oblast.

<a id="symbol-fdb965d0fed5e0fc"></a>

## 9. onRequestPost.@some:1

ID: `SYMBOL-fdb965d0fed5e0fc`. Zdroj `Landing page - studie/cloudflare-pages/functions/api/signup.js:68`, konec jednotky na řádku 68.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
(key) => !ALLOWED_FIELDS.has(key)
```

Odvozený dynamický kontrakt: `(key) → boolean`.

**Účel.** Test neznámého klíče JSON

**Vstupy.** key z Object.keys(signup), lexikální ALLOWED_FIELDS.

**Výstup.** Boolean, true právě pokud jméno klíče není v povolené množině.

**Postup a větve.** Neguje ALLOWED_FIELDS.has(key); Object.keys.some ukončí průchod při prvním neznámém klíči. Shape/object/nonarraygates v rodiči jsou před tímto callbackem.

**Vedlejší účinky.** Pouze čtení množiny, žádné změny objektu.

**Chyby a omezení.** Není kontrolou hodnot, povinnosti klíče ani symbolových/neenumerovatelných členů. Request.jsondává běžné JSONhodnoty, ale helper není samostatně veřejně volán.

**Čas, souběh a životnost.** Synchronní lokální callback, bez odběru nebo await.

**Volající a návaznosti.** Jen onRequestPostv Object.keys(signup).some. Builtin.every(Boolean) pro env není další vlastní closure.

**Ruční příklad `STUDY17-09` — neprovedený.** Neznámý symbolický klíč vrátítrue a rodič odmítne400; povolený emailvracífalse, i kdyby jeho hodnota byla neplatná.

<a id="symbol-72e7aef5573d4220"></a>

## 10. @iife:1

ID: `SYMBOL-72e7aef5573d4220`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:3`, konec jednotky na řádku 100.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
(() => {
```

Odvozený dynamický kontrakt: `() → undefined, okamžitě volaná IIFE`.

**Účel.** Okamžitá browserová inicializace

**Vstupy.** Bez parametrů; document/window. Konstformreference může být null.

**Výstup.** undefined; přihlásí listenery a případně animace.

**Postup a větve.** Vyhledá form, bez něj se vrátí před vším dalším. Jinak zachytí3prvek DOMy, inicializuje token/widgetId, nastaví submithandler, případně observer a na konci posluchač události load.

**Vedlejší účinky.** Registrace DOM/SDKcallbacků a stylů, bez vlastní komunikace s backendem při samotné definici helperů.

**Chyby a omezení.** Jen form má nullguard; ostatní IDjsou předpoklad šablony. Chyba během inicializace může zabránit registraci pozdějšího posluchače load. Nejde o obecný DOMContentLoaded/late-loadfallback.

**Čas, souběh a životnost.** Vlastní SDKlisteneronce; observerlifecycle má unobserve při reveal, ale žádný jednotný dispose. Parent IIFE je skutečně jednou vyvolaná v souboru.

**Volající a návaznosti.** public/index.html načítá /assets/app.js s defer; externí SDKscript je pouze statická deklarace, ne důkaz úspěšného načtení.

**Ruční příklad `STUDY17-10` — neprovedený.** Bez formu se nepřipojí submit ani loadTurnstile a neproběhne animace odhalení. Ostatní HTMLpředpoklady nebyly ověřeny vykonáním.

<a id="symbol-47883c587419db78"></a>

## 11. loadTurnstile.@callback:1

ID: `SYMBOL-47883c587419db78`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:31`, konec jednotky na řádku 31.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
callback: (token) => { turnstileToken = token; },
```

Odvozený dynamický kontrakt: `(token) → undefined`.

**Účel.** Převzetí ověřovacího tokenu

**Vstupy.** token z callbacku SDK, lexikální turnstileToken.

**Výstup.** undefined; přímo přiřadí token.

**Postup a větve.** Bez trim, typecheck či změny zprávy uloží přesně předanou hodnotu. V běžném SDKkontraktu je to text, místní kód však typ nevynucuje.

**Vedlejší účinky.** Změna uzávěru v paměti browseru, žádná persistence či request.

**Chyby a omezení.** Truthy hodnota jiného typu než String by prošla klientským kontrolou přítomnosti tokenu, server ale požaduje string. Neznamená to platnost tokenu či skrytí dřívější chyby.

**Čas, souběh a životnost.** Synchronní reakce SDK, žádná vazba na konkrétní budoucí generaci submitu.

**Volající a návaznosti.** volba callback v `window.turnstile.render` uvnitř `loadTurnstile`.

**Ruční příklad `STUDY17-11` — neprovedený.** Symbolický token se uloží; dříve zobrazená chyba se automaticky neschová.

<a id="symbol-82971e847c76eb1f"></a>

## 12. loadTurnstile.@expired-callback:1

ID: `SYMBOL-82971e847c76eb1f`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:32`, konec jednotky na řádku 32.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
"expired-callback": () => { turnstileToken = ""; },
```

Odvozený dynamický kontrakt: `() → undefined`.

**Účel.** Vypršení ověřovacího tokenu

**Vstupy.** Žádné parametry; sdílený turnstileToken.

**Výstup.** undefined; přiřadí prázdný řetězec.

**Postup a větve.** Pouze clear tokenu. Neodesílá nový request, nemění odesílací tlačítko ani zprávu.

**Vedlejší účinky.** Změna paměťové hodnoty.

**Chyby a omezení.** Nezruší už vytvořený payload nebo probíhající request; neblokuje sám potvrzení již odeslaného požadavku.

**Čas, souběh a životnost.** Synchronní SDKcallback bez vlastní časomíry.

**Volající a návaznosti.** expired-callback v `window.turnstile.render` uvnitř `loadTurnstile`.

**Ruční příklad `STUDY17-12` — neprovedený.** Při vypršení po sestavení payloadu callback vymaže proměnnou, ale nemá AbortController a nepřepisuje již serializované tělo.

<a id="symbol-54c7ea3d2e20f5e9"></a>

## 13. loadTurnstile.@error-callback:1

ID: `SYMBOL-54c7ea3d2e20f5e9`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:33`, konec jednotky na řádku 33.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
"error-callback": () => { turnstileToken = ""; turnstileError.hidden = false; },
```

Odvozený dynamický kontrakt: `() → undefined`.

**Účel.** Chybová reakce widgetu

**Vstupy.** Žádné parametry; token a turnstileErrorreference DOM.

**Výstup.** undefined; vynuluje token a odhalí chybu.

**Postup a větve.** Přiřadí prázdný token a nastaví turnstileError.hidden=false.

**Vedlejší účinky.** Mění paměť a DOM, nikoli server.

**Chyby a omezení.** Sám nedává submit.disabled=true a nevrací retry. Chybějící chybový prvek způsobí chybu; předchozí clear tokenu se tím nevrací.

**Čas, souběh a životnost.** Synchronní callback, bez čekání/recovery.

**Volající a návaznosti.** error-callbackv `window.turnstile.render` uvnitř `loadTurnstile`; odlišný od catch při samotném načítání.

**Ruční příklad `STUDY17-13` — neprovedený.** Při chyběwidgetu je token prázdný a chybový prvekviditelný, ale tlačítko tímto callbackem samo zakázáno není.

<a id="symbol-57841701681dfe23"></a>

## 14. @iife:1.@submit:1

ID: `SYMBOL-57841701681dfe23`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:41`, konec jednotky na řádku 79.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
form.addEventListener("submit", async (event) => {
```

Odvozený dynamický kontrakt: `async (event) → Promise<void>`.

**Účel.** Odeslání formuláře v prohlížeči

**Vstupy.** SubmitEvent event a aktuální form/token/reference DOM ze stejné IIFE.

**Výstup.** `Promise<void>`; při předčasných větvích skončí bezfetch. Některé chyby mimo try/finally se mohou propagovat.

**Postup a větve.** preventDefault→statushidden→reportValidity→tokenpresence→FormData7fields→disable+Odesílám→POSTJSON. Kontroluje pouze response.ok, ne body.ok. Při úspěšnou HTTP odpověď ukáže success a resetform, jinak genericerror. Finally odblokuje, obnoví label, vymaže token a případně reset widgetu.

**Vedlejší účinky.** Potenciální síťový POST, DOMzprávy a resetpolí. Credentials `same-origin` není samostatná authbrána.

**Chyby a omezení.** ReportValidity/FormData/payload/časné DOMoperace jsou před try; jejich chyba není tímto catch zachycena. Vnitřní catch po requestu nerozliší doručení; 2xx se považuje za úspěch bez čtení JSON. SDKresetv části finally může vyhodit.

**Čas, souběh a životnost.** Žádný explicitní busybool/idempotence/timeout/abort. Disabledbutton je UIstav, nikoli úplná serverová ochrana souběhu. Údaje z FormData jsou snapshot na začátku každého volání.

**Volající a návaznosti.** form.addEventListener("submit",...) v IIFE; používá showStatus a dodá sedm klíčů rodičovskému handleru registrace.

**Ruční příklad `STUDY17-14` — neprovedený.** Symbolická HTTP2xx odpověď s prázdným/neJSONtělem stále vede na success; konec vždy vymaže token a odblokuje tlačítko, pokud finally sám neselže.

<a id="symbol-3aded8b66c48b5a3"></a>

## 15. @iife:1.@IntersectionObserver:1

ID: `SYMBOL-3aded8b66c48b5a3`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:83`, konec jednotky na řádku 90.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
const observer = new IntersectionObserver((entries) => {
```

Odvozený dynamický kontrakt: `(entries) → undefined`.

**Účel.** Přijetí dávky průsečíků viditelnosti

**Vstupy.** entries dle IntersectionObservercallbacku; observerz uzávěru.

**Výstup.** undefined; deleguje entries.forEach.

**Postup a větve.** Pro každý záznam zavolá vlastní vnořený callback. Konstrukceobserveru má rootMargin0px0px−6%0px a threshold0.05.

**Vedlejší účinky.** Jen DOManimace, žádný registrační request.

**Chyby a omezení.** Očekává průchozí entries a validní cílový prvek entry; vlastní catch nebo náhradu při chybě nemá.

**Čas, souběh a životnost.** Callback se může opakovat pro další záznamy, jednotlivé odhalené targety se odpojí v podřízeném callbacku.

**Volající a návaznosti.** new IntersectionObserverv IIFE při nepředvoleném reducedmotion a existenci vlastnosti v window.

**Ruční příklad `STUDY17-15` — neprovedený.** Dávka se dvěma symbolickými entries projde v pořadí předané kolekce; jen intersectingcílový prvek se odhalí v podřízené jednotce.

<a id="symbol-6f57490b468c7b34"></a>

## 16. @iife:1.@IntersectionObserver:1.@forEach:1

ID: `SYMBOL-6f57490b468c7b34`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:84`, konec jednotky na řádku 89.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
entries.forEach((entry) => {
```

Odvozený dynamický kontrakt: `(entry) → undefined`.

**Účel.** Jednorázové odhalení jednoho prvku

**Vstupy.** entry s isIntersecting a target.

**Výstup.** undefined, případně časný return při neprotnutí.

**Postup a větve.** Pro !entry.isIntersecting ihned skončí; jinak nastaví target.style.opacity="1",transform="none" a observer.unobserve(target).

**Vedlejší účinky.** Mění styl a odpojí sledování daného targetu.

**Chyby a omezení.** Neověřuje správnost cílové reference DOM, žádný catch. Nejde o měření přístupnosti, rychlosti či skutečné viditelnosti na zařízení.

**Čas, souběh a životnost.** Po odhalení nemá obrácenou větev opětovného skrytí; nesleduje dále tentýž cílový prvek přes tentoobserver.

**Volající a návaznosti.** entries.forEach uvnitř observercallbacku.

**Ruční příklad `STUDY17-16` — neprovedený.** Neintersectingzáznam entry se nezmění; protínající záznam se odhalí a unobserve, bez dalšího requestu.

<a id="symbol-203e468a31716c36"></a>

## 17. @iife:1.@forEach:1

ID: `SYMBOL-203e468a31716c36`. Zdroj `Landing page - studie/cloudflare-pages/public/assets/app.js:91`, konec jednotky na řádku 96.

Zápis deklarace s úplnými parametry (tělo pokračuje ve zdroji):

```javascript
document.querySelectorAll("[data-reveal]").forEach((node) => {
```

Odvozený dynamický kontrakt: `(node) → undefined`.

**Účel.** Příprava animačního prvku

**Vstupy.** node z querySelectorAll("[data-reveal]").

**Výstup.** undefined; nastaví počáteční styly a přidá target k observeru.

**Postup a větve.** Opacity0, translateY22px, transitionopacity.7s/transform.7s, potom observer.observe(node).

**Vedlejší účinky.** DOMstyl a registrace sledování.

**Chyby a omezení.** Bez observercallbackumůže prvek zůstat skrytý. To není tvrzení o skutečně pozorované vadě; běh či vykreslení se neprováděl.

**Čas, souběh a životnost.** Spouští se jen ve větvi !reduceMotion a dostupné vlastnosti IntersectionObserver. Jinak tento kód původní styly nepřepisuje.

**Volající a návaznosti.** querySelectorAll.forEachv IIFE, jen pokud formulář existuje.

**Ruční příklad `STUDY17-17` — neprovedený.** Symbolický vybraný prvek dostane počáteční styly a observe. Není tím doložena výsledná animace ani obsluha formuláře.

## Platnost a hranice

Vlastní API odpověď ani zobrazená úspěšná hláška nejsou doručenka e-mailu, dokončení náboru nebo přijetí uchazeče. Vyplněný honeypot navíc záměrně dostane úspěch bez e-mailu. Chybějící odpověď po externím předání zase neprokazuje, že nic neodešlo. UI a server nemají vlastní společný idempotentní identifikátor.

Požadavky se nemají posílat podle této reference. Popis dokládá zdrojový stav, nikoli živý endpoint nebo konfigurované prostředí. Soubor účastníků, skutečné schránky, `.env`, `.dev.vars`, klíče, logy a databáze nebyly čteny. Existující testy byly v tomto okruhu pouze identifikovány podle sedmi názvů, jejich těla ani běh nejsou novým ověřením.
