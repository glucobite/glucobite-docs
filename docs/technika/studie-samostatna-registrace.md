# Samostatný formulář zájmu o studii

[Technická příručka](README.md) · [Všech 17 funkcí a callbacků](../reference/web/studie-samostatna-registrace.md) · [Odlišný newsletter informačního webu](informacni-web.md)

Projekt `Landing page - studie/cloudflare-pages` je samostatná statická stránka a dvě Pages Functions. Po ověření formuláře se pokouší předat e-mail provozovateli. Není přihlášením do aplikace, automatickým zařazením do studie nebo potvrzením doručení e-mailu. Provoz, živá doména, nastavené klíče a schválení studie nebyly touto kontrolou doloženy.

## Cesta formulářem a co znamená výsledek

Za předpokladu skutečně nastaveného projektu stránka nabízí e-mail, tři potvrzení a volitelnou technickou volbu zařízení. První potvrzení odkazuje na věk a podmínky účasti, druhé na pravidelné používání, třetí na zpracování přihlášky. Browser může ověřit vyplnění, ale kód neověřuje skutečný věk, totožnost, pochopení textu ani právní platnost souhlasu.

HTML obsahuje nedoplněné označení správce/zadavatele a zásad ochrany soukromí na řádcích 423–424. Text rozlišuje zájem o účast od informovaného souhlasu se studií. Kód formuláře není podkladem pro tvrzení, že jsou tyto povinnosti vyřešeny. Zde se neprovádí nová právní, klinická či etická aprobace ani ověření finančních a léčebných tvrzení jiné části stránky.

1. Browserová IIFE najde formulář a připojí jeho obsluhu. Bez formuláře skončí i ostatní inicializace. Ostatní potřebná ID bere jako předpoklad šablony.
2. Na události `window.load` jednou zavolá načtení veřejné konfigurace a vytvoří widget Turnstile. Při chybě ukáže zprávu a zakáže tlačítko; nemá vlastní opakování ani dodatečné dohrání, pokud se listener zaregistruje až po události.
3. Při odeslání zabrání původnímu submitu, schová starou zprávu, zavolá `reportValidity()` a požaduje přítomný token. HTML má `novalidate`, ale explicitní `reportValidity()` přesto používá omezení formuláře.
4. Z aktuálního formuláře vytvoří sedm polí JSON, zakáže tlačítko a odešle `POST /api/signup`. Požadavek nemá vlastní timeout, abort ani idempotentní identifikátor.
5. **Jakákoli úspěšná HTTP odpověď** vede na zprávu „Přihláška přijata, ozveme se.“ a reset formuláře. Klient nečte tělo JSON a nekontroluje `body.ok`. Chybu převádí na obecnou zprávu; příčiny nerozlišuje.
6. V `finally` obnoví tlačítko, vymaže token a zkusí reset widgetu. Samotný SDK reset může vyhodit. Některé dřívější DOM operace a vytvoření `FormData` jsou před `try`, takže u jejich chyby není tento úklid zaručen.

Úspěch API může záměrně znamenat jen vyplněný honeypot bez e-mailu. Jinak dokládá nanejvýš úspěšný HTTP stav poskytovatele odeslání. Nedokládá schránkové doručení, ruční přezkoumání či přijetí do studie. Při chybě nebo chybějící odpovědi po externím předání zase nelze tvrdit, že nic neodešlo; rychlé opakování může vytvořit další zprávu.

<a id="api-6b62e944e91dd07d"></a>

## Rozhraní veřejné konfigurace

Canonical ID: `API-6b62e944e91dd07d`. Metoda a lokální cesta: `GET /api/config`. Registrace ve zdroji: `functions/api/config.js::onRequestGet`, v samostatném Pages projektu. Tato cesta není aliasem GlucoBite backendu nebo newsletteru.

| Podmínka | Odpověď zdrojového handleru |
|---|---|
| `env.TURNSTILE_SITE_KEY` se vyhodnotí jako nepravdivá hodnota | 503, `{"error":"configuration_unavailable"}` |
| Hodnota se vyhodnotí jako pravdivá | 200, JSON s `turnstileSiteKey` |

Handler nemá vlastní autentizaci, Origin bránu ani skutečné ověření formátu klíče. Jeho účelem je vydat **veřejný** klíč widgetu. Skutečný klíč nebyl v dokumentaci načten. Odpověď používá společné JSON hlavičky; nic neukládá a sama nevolá poskytovatele.

<a id="api-ce50735c1ae72ea4"></a>

## Rozhraní předání zájmu

Canonical ID: `API-ce50735c1ae72ea4`. Metoda a lokální cesta: `POST /api/signup`. Registrace ve zdroji: `functions/api/signup.js::onRequestPost`. Není zde vazba na přihlášený účet nebo bearer aplikace.

Pořadí kontrol je významné: pozdější větev se po dřívějším odmítnutí již neprovede.

| Pořadí | Kontrola | Odmítnutí nebo další postup |
|---|---|---|
| 1 | `originAllowed(request, env)` | 403 `request_rejected` |
| 2 | Dolní registr `Content-Type` začíná `application/json` | Jinak 415 `invalid_request`; jde o prefix, nikoli striktní parser MIME. |
| 3 | `Number(Content-Length || 0) > 8192` | 413 `invalid_request`; skutečné bajty těla se zde neměří. Chybějící hodnota či `NaN` tuto podmínku nesplní. |
| 4 | Pět mailových/ověřovacích env hodnot projde vestavěným `every(Boolean)` | Jinak 503 `service_unavailable`. Vestavěné `Boolean` není nová vlastní closure. |
| 5 | Úspěšné `request.json()`, neprázdný ve smyslu ne-`null` objekt, ne pole a žádné neznámé vlastní klíče | Jinak 400 `invalid_request`. Prázdný objekt dále selže na chybějícím `website`. |
| 6 | `website` je String | Jinak 400. Pokud je po trim neprázdný, **200 `ok:true` bez Turnstile a bez mailu**; další validace se nepoužijí. |
| 7 | E-mail je String, trim/lowercase, délka 3–254 a jednoduchý regex | Jinak 400 `invalid_request`; není to ověření vlastnictví schránky nebo úplná validace e-mailového standardu. |
| 8 | Všechna tři potvrzení jsou přesně `true` | Jinak 400; text `"true"` nebo číslo `1` nestačí. |
| 9 | `wearables` je přesně jedna z pěti povolených řetězcových voleb | Jinak 400, bez trim či změny velikosti písmen. |
| 10 | `turnstile_token` je String délky 10–2048 | Jinak 400 `verification_failed`; délka sama platnost tokenu nepotvrzuje. |
| 11 | Ověření má `success === true`, přesný hostname z prostředí a `action === "study_signup"` | Jinak 400 `verification_failed`, včetně zachycené chyby poskytovatele. |
| 12 | Mailový poskytovatel odpoví s `response.ok` | Jinak nebo při výjimce 502 `delivery_failed`; po úspěchu 200 `ok:true`. |

Tělo připouští přesně klíče `email`, `eligibility_confirmed`, `participation_confirmed`, `consent`, `wearables`, `website` a `turnstile_token`. Běžný průchod je všechny potřebuje; větev honeypotu končí dříve. Server normalizuje e-mail, ale nepotvrzuje jeho vlastníka. Zařízení má možnosti prázdný řetězec, `libre`, `dexcom`, `both`, `other`; jde o deklaraci zájemce, ne prokázané připojení senzoru.

Není zde vlastní kontrola četnosti na IP/účet, persistentní fronta, idempotence nebo opakování. Turnstile a honeypot jsou protipamové prvky, nikoli aplikované přihlášení, ověřený věk nebo právní souhlas. Vlastní soubory neimplementují obsluhu `OPTIONS` ani CORS povolovací hlavičky; chování nasazené platformy se z toho neodvozuje.

## Origin a odpovědi

Origin brána převede nakonfigurované `PUBLIC_ORIGIN` na řetězec a odstraní **jeden** koncový slash. Vyžaduje neprázdnou hodnotu a přesné `===` porovnání s hlavičkou požadavku. Hlavičku neřeže, neparsuje ani nenormalizuje její velikost písmen. Origin není dokladem účtu či osoby a mimo běžný browserový model jej nelze zaměňovat s autentizací.

`json(body, status = 200)` přidává `Content-Type: application/json; charset=utf-8`, `Cache-Control: no-store, max-age=0`, zákaz indexace a `X-Content-Type-Options: nosniff`. Neobsahuje CORS autorizaci. Chyby serializace nebo tvorby odpovědi nezachytává. Jde o běžný sdílený objekt hlaviček, nikoli `Object.freeze` nebo kompletní provozní bezpečnostní politiku.

## Co opouští vlastní projekt

Ověřovací helper sestaví `FormData` se serverovým secretem, tokenem a případně hlavičkou `CF-Connecting-IP` jako `remoteip`. Odešle je na pevný endpoint poskytovatele Turnstile. URL se neopisuje a žádný požadavek nebyl spuštěn. Helper vrací JSON poskytovatele; konečné kontroly hostname/action dělá až rodič.

Mailový helper použije serverový bearer, `from` a jednu cílovou adresu z prostředí. Uchazečův normalizovaný e-mail je `reply_to`, nikoli příjemce automatického potvrzení. Text obsahuje e-mail, tři pevné věty o potvrzeních a popisek technické volby. Honeypot ani token se do textu nekopírují.

Kód nemá vlastní DB/KV/D1/R2 nebo soubor účastníků. To neznamená nulové zpracování či retenci: poskytovatel a cílová schránka zprávu zpracovávají. Věta v šabloně mailu o nepřítomnosti zdravotních dat není novým právním posudkem, anonymizací nebo zárukou obsahu všech zadaných hodnot.

## Konfigurace a doložená dostupnost

| Název prostředí | Role ve zdroji |
|---|---|
| `PUBLIC_ORIGIN` | Přesná Origin brána POST |
| `TURNSTILE_SITE_KEY` | Veřejná konfigurace widgetu GET |
| `TURNSTILE_SECRET_KEY` | Ověřovací serverový secret |
| `TURNSTILE_EXPECTED_HOSTNAME` | Přesná kontrola ověřené odpovědi |
| `RESEND_API_KEY` | Serverový bearer mailové služby |
| `RESEND_FROM` | Odesílatel mailu |
| `SIGNUP_TO_EMAIL` | Cílová schránka provozovatele |

Skutečné hodnoty nebyly čteny. `wrangler.toml` deklaruje výstup `public` a kompatibilitu k datu 25. července 2026; `_routes.json` zahrnuje `/api/*`. Tyto statické soubory nejsou účtenkou nasazení, nastavením DNS/Access nebo důkazem doručování. Soubor `_headers` deklaruje politiku pro statické stránky; bez běhu platformy nelze tvrdit její plošné uplatnění na Functions. `package.json` označuje projekt jako soukromý ES modul a nabízí kontrolní příkazy, které nebyly spuštěny.

## Browserové callbacky a animace

Callback úspěchu widgetu pouze uloží dodaný token. Vypršení jej pouze vymaže; nezruší už vytvořený payload ani probíhající request. Chybový callback token vymaže a ukáže oblast chyby, ale sám nezakáže tlačítko. Catch při samotném načítání naopak tlačítko zakáže. Dříve zobrazenou chybu úspěšný callback automaticky neschovává.

Stavová zpráva se píše přes `textContent`, nikoli `innerHTML`. Role je `alert` jen pro `kind === "error"`; zelený styl je jen pro `kind === "success"`. Neznámá hodnota může proto mít roli `status` a červené barvy. To je přesné větvení helperu, nikoli nový výsledek testu přístupnosti.

Animace se připraví jen při nepředvoleném reduced motion a přítomnosti `IntersectionObserver` ve `window`. Vybrané `[data-reveal]` prvky dostanou počáteční průhlednost a posun; při průsečíku se odhalí a odpojí. Není to součást serverové validace nebo klinické funkce. Neprovádělo se měření ani browserový render.

## Ověření a limity

Sedmnáct individuálních a osmnáct hraničních příkladů je ručních a **neprovedených**. Úplná reference rozlišuje osm původních pojmenovaných funkcí a devět skutečných nových callable těl. Dvě canonical API identity mají vlastní záznamy; nejsou aliasem newsletteru `/api/odber` ani mobilního `/api/v1/auth/resend-verification`.

Byly přečteny vlastní JS zdroje a omezená HTML/konfigurační vazba. Sedm názvů existujících testů slouží pouze jako zdrojový rozcestník, nikoli nový PASS nebo přezkum jejich těl. Neběžel žádný JS import, parser/AST, SDK, test, formulář, request, DB, browser, sestavení ani nasazení. Marketingová tvrzení jiné části stránky nejsou tímto výkladem ověřena.
