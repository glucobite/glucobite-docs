# Web: konfigurace a logické soubory

[Reference](../README.md) · [Architektura](../../technika/informacni-web.md)

Vlastník: správce webu. Nastavení mají samostatné datum kontroly; podcast a nové šablony odpovídají současnému snímku v [matici vydání](../../zmeny/vydani.md). Skutečná konfigurace poskytovatelů nebyla čtena. Hodnoty jsou stavem repozitáře, nikoli univerzálními výchozími hodnotami služby. Tajemství se nečerpají z autorovy konfigurace.

## Konkrétní nastavení

Související deklarativní volby jsou seskupeny jen tam, kde řídí jednu společnou věc; každá jmenovaná položka má uvedenou hodnotu a důsledek. Příklady s example.org jsou záměrně zástupné a samy nevytvářejí fungující instalaci.

### CONFIG-WEB-001: ODBER_ZAPNUTY

Výchozí vložení formuláře při sestavení; přebije jej přesný veřejný override.

- Typ a povinnost: boolean; ano.
- Stav zdrojů: true.
- Příjemce: build. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: true.
- Implementace: `Web-GlucoBite/src/nastaveni.ts`.

### CONFIG-WEB-002: PUBLIC_SIGNUP_ENABLED

Přesné true/false přepíše výchozí přepínač; jiná hodnota jej nemění.

- Typ a povinnost: string; ne.
- Stav zdrojů: nenastaveno.
- Příjemce: build → HTML. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: false.
- Implementace: `Web-GlucoBite/src/components/OdberFormular.astro`.

### CONFIG-WEB-003: TURNSTILE_SITE_KEY

Veřejný klíč ochrany; neprázdný PUBLIC_TURNSTILE_SITE_KEY má přednost.

- Typ a povinnost: string; pro zapnutý formulář.
- Stav zdrojů: veřejný klíč instance.
- Příjemce: prohlížeč → Turnstile. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: vlastní veřejný klíč.
- Implementace: `Web-GlucoBite/src/nastaveni.ts`.

### CONFIG-WEB-004: PUBLIC_TURNSTILE_SITE_KEY

Neprázdný override veřejného klíče; CI používá explicitní testovací klíč.

- Typ a povinnost: string; ne.
- Stav zdrojů: nenastaveno.
- Příjemce: build → prohlížeč. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: 1x00000000000000000000AA (test z CI).
- Implementace: `Web-GlucoBite/src/components/OdberFormular.astro`.

### CONFIG-WEB-005: PODCAST_URL

Neprázdná hodnota vloží odkaz na podcast, prázdná skryje tuto část.

- Typ a povinnost: string; ne.
- Stav zdrojů: vyplněno, odkaz na rozhovor s autorem projektu v podcastu (14. 10. 2026).
- Příjemce: HTML. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: https://example.org/epizoda.
- Implementace: `Web-GlucoBite/src/nastaveni.ts`.

### CONFIG-WEB-006: PODCAST_NAZEV

Popisek podcastového odkazu; bez URL se sekce nevloží.

- Typ a povinnost: string; ne.
- Stav zdrojů: vyplněno, název rozhovoru s autorem projektu.
- Příjemce: HTML. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: Příklad rozhovoru.
- Implementace: `Web-GlucoBite/src/nastaveni.ts`.

### CONFIG-WEB-007: KONTAKT

Adresa mailto; sestavení vytváří odkazy včetně předmětu, samo nic neodesílá.

- Typ a povinnost: string; ano.
- Stav zdrojů: veřejná adresa projektu.
- Příjemce: HTML → poštovní klient. Citlivost: veřejný osobní údaj.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: kontakt@example.org.
- Implementace: `Web-GlucoBite/src/nastaveni.ts`.

### CONFIG-WEB-008: LEKARKA

Prázdné znamená obecný text; jméno se smí zveřejnit jen podle obsahového rozhodnutí a souhlasu.

- Typ a povinnost: string; ne.
- Stav zdrojů: prázdný.
- Příjemce: HTML. Citlivost: osobní údaj.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: ponechat prázdné.
- Implementace: `Web-GlucoBite/src/nastaveni.ts`.

### CONFIG-WEB-009: SIGNUP_ENABLED

Serverový vstup přijímá pouze přesné true; jinak 503 vypnuto. Nevytváří nové HTML.

- Typ a povinnost: string; ano.
- Stav zdrojů: true.
- Příjemce: Worker. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: false.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-010: BREVO_MODE

live volá Brevo; simulate jej vynechá po úspěšném Turnstile; jiné hodnoty neprojdou.

- Typ a povinnost: string; ano.
- Stav zdrojů: live.
- Příjemce: Worker. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: simulate.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-011: PUBLIC_ORIGIN

Server z konce odstraní jeden lomítkový znak a vyžaduje přesnou shodu Origin. Nejde o seznam více povolených původů.

- Typ a povinnost: string; ano.
- Stav zdrojů: https://glucobite.app.
- Příjemce: Worker. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: https://example.org.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-012: TURNSTILE_SECRET_KEY

Tajemství serverového ověření; neposílat prohlížeči ani do veřejného klíče.

- Typ a povinnost: string; ano.
- Stav zdrojů: bez hodnoty v repozitáři.
- Příjemce: Worker → Turnstile. Citlivost: tajné.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: vlastní secret uložený mimo repo.
- Implementace: `Web-GlucoBite/worker/odber.js`.

### CONFIG-WEB-013: TURNSTILE_EXPECTED_HOSTNAME

Přesné očekávání hostname z výsledku Turnstile, bez schématu a cesty.

- Typ a povinnost: string; ano.
- Stav zdrojů: glucobite.app.
- Příjemce: Worker. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: example.org.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-014: TURNSTILE_ACTION

Serverové očekávání action; musí souhlasit s pevnou action formuláře.

- Typ a povinnost: string; ano.
- Stav zdrojů: odber_novinek.
- Příjemce: Worker a Turnstile. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: odber_novinek.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-015: BREVO_API_KEY

Tajemství live volání Brevo; v simulate jej validační větev nepotřebuje.

- Typ a povinnost: string; pro live.
- Stav zdrojů: bez hodnoty v repozitáři.
- Příjemce: Worker → Brevo. Citlivost: tajné.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: vlastní secret uložený mimo repo.
- Implementace: `Web-GlucoBite/worker/odber.js`.

### CONFIG-WEB-016: BREVO_LIST_ID

Cílový seznam; přítomnost a číselný tvar nepotvrzují, že seznam existuje.

- Typ a povinnost: string převoditelný na integer >0; pro live.
- Stav zdrojů: 4 (konkrétní instance).
- Příjemce: Worker → Brevo. Citlivost: identifikátor konfigurace.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: ID vlastního seznamu.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-017: BREVO_DOI_TEMPLATE_ID

Potvrzovací šablona double opt-in, nikoli šablona následné rozesílky.

- Typ a povinnost: string převoditelný na integer >0; pro live.
- Stav zdrojů: 1 (konkrétní instance).
- Příjemce: Worker → Brevo. Citlivost: identifikátor konfigurace.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: ID vlastní aktivní šablony.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-018: BREVO_REDIRECT_URL

Cíl po potvrzení e-mailu; zde se ověřuje přítomnost, nikoli dostupnost nebo vlastnictví URL.

- Typ a povinnost: string; pro live.
- Stav zdrojů: https://glucobite.app/potvrzeno.
- Příjemce: Brevo → prohlížeč. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: https://example.org/potvrzeno.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-019: CONSENT_VERSION

Verze souhlasu odeslaná jen společně s neprázdným názvem atributu.

- Typ a povinnost: string; ne.
- Stav zdrojů: 2026-10-v1.
- Příjemce: Worker → Brevo. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: 2026-10-v1.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-020: BREVO_CONSENT_ATTRIBUTE

Název atributu pro verzi souhlasu; musí být vytvořen u poskytovatele. Bez dvojice se atribut neodešle.

- Typ a povinnost: string; ne.
- Stav zdrojů: SOUHLAS_VERZE.
- Příjemce: Worker → Brevo. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: SOUHLAS_VERZE.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-021: ODBER_LIMIT

Volá limit pro IP z CF-Connecting-IP nebo společný klíč neznama. Chybějící binding znamená přeskočení této ochrany; výjimka bindingu není zachycena.

- Typ a povinnost: rate-limit binding; volitelné v kódu.
- Stav zdrojů: 5 pokusů /60s; namespace1001.
- Příjemce: Worker / platforma. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: samostatný binding vlastní instance.
- Implementace: `Web-GlucoBite/worker/odber.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-022: ASSETS

Předá požadavky na statické soubory po směrování Workeru; bez bindingu není běžná větev funkční.

- Typ a povinnost: static-assets binding; ano.
- Stav zdrojů: dist;404-page;drop-trailing-slash;run_worker_first=true.
- Příjemce: Worker / platforma. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: vlastní sestavený ./dist.
- Implementace: `Web-GlucoBite/worker/index.js`, `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-023: site

Základ canonical a OG adres, uložený při sestavení; není konfigurací serverového Origin.

- Typ a povinnost: URL; ano.
- Stav zdrojů: https://glucobite.app.
- Příjemce: Astro → HTML. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: https://example.org.
- Implementace: `Web-GlucoBite/astro.config.mjs`.

### CONFIG-WEB-024: output / trailingSlash / build.format

Vytvoří statické soubory bez koncového lomítka v adresách; dynamické API vlastní Worker.

- Typ a povinnost: enum; ano.
- Stav zdrojů: static / never / file.
- Příjemce: Astro build. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: static / never / file.
- Implementace: `Web-GlucoBite/astro.config.mjs`.

### CONFIG-WEB-025: build.inlineStylesheets / vite.build.assetsInlineLimit

Odděluje styly a aktiva do souborů kvůli přísné CSP; nevytváří povolení pro libovolný externí skript.

- Typ a povinnost: enum / number; ano.
- Stav zdrojů: never /0.
- Příjemce: Astro build. Citlivost: ne.
- Účinnost: Při sestavení; serverové části zvlášť podle konfigurace nasazení.
- Bezpečný příklad: never /0.
- Implementace: `Web-GlucoBite/astro.config.mjs`.

### CONFIG-WEB-026: devToolbar.enabled

Nezahrnuje vývojový panel Astro do příslušného prostředí.

- Typ a povinnost: boolean; ne.
- Stav zdrojů: false.
- Příjemce: vývojový server. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: false.
- Implementace: `Web-GlucoBite/astro.config.mjs`.

### CONFIG-WEB-027: name / main / compatibility_date

Identita Workeru, vstupní modul a datum platformové kompatibility; změna ovlivní další nasazení.

- Typ a povinnost: string / cesta / datum; ano.
- Stav zdrojů: glucobite-web /worker/index.js /2026-10-01.
- Příjemce: Wrangler → platforma. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: vlastní název; stejný modul; ověřené datum.
- Implementace: `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-028: routes

Vazba domén nasazení. Worker má současně pevnou množinu alternativních hostitelů; změna pouze routes nepřepíše jeho kód.

- Typ a povinnost: pole custom_domain; ano pro tuto sestavu.
- Stav zdrojů: hlavní .app, www.app, .cz a www.cz.
- Příjemce: platforma / DNS. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: vlastní schválené domény.
- Implementace: `Web-GlucoBite/wrangler.jsonc`, `Web-GlucoBite/worker/index.js`.

### CONFIG-WEB-029: workers_dev / preview_urls

Konfigurace nepovoluje veřejnou workers.dev adresu ani preview URL. Není to autentizace vlastních domén.

- Typ a povinnost: boolean; ano pro tuto sestavu.
- Stav zdrojů: false /false.
- Příjemce: platforma. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: false /false.
- Implementace: `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-030: observability.enabled

Zapíná platformovou observability; aplikace loguje omezené kódy, což samo nedokládá obsah všech platformových logů.

- Typ a povinnost: boolean; ne.
- Stav zdrojů: true.
- Příjemce: platforma. Citlivost: provozní metadata.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: true.
- Implementace: `Web-GlucoBite/wrangler.jsonc`.

### CONFIG-WEB-031: ASTRO_TELEMETRY_DISABLED / WRANGLER_SEND_METRICS

Potlačení telemetrie nástrojů v příslušném procesu. Nejde o přepínač analytiky návštěvníků.

- Typ a povinnost: string; ne.
- Stav zdrojů: 1 /false v uvedených skriptech a CI.
- Příjemce: nástroje sestavení. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: 1 /false.
- Implementace: `Web-GlucoBite/scripts/web.ps1`, `Web-GlucoBite/.github/workflows/ci.yml`.

### CONFIG-WEB-032: GIT_ASK_YESNO

Při dotazu Git na opakování se očekává záporná odpověď; nezaručuje úspěch operace.

- Typ a povinnost: string; ne.
- Stav zdrojů: false nastaví obal s-pauzou.
- Příjemce: podřízený Git proces. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: false.
- Implementace: `Web-GlucoBite/scripts/s-pauzou.ps1`.

### CONFIG-WEB-033: GCM_INTERACTIVE / credential.username

Ve větvi push potlačí interaktivní získávání credentials a zvolí pevného uživatele. Cizí instalace musí použít vlastní identitu; nepřebírat autorův účet.

- Typ a povinnost: string; jen daný obal.
- Stav zdrojů: never /pevný účet správce.
- Příjemce: Git credential helper. Citlivost: identita účtu, ne heslo.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: vlastní účet správce.
- Implementace: `Web-GlucoBite/scripts/web.ps1`.

### CONFIG-WEB-034: Cache-Control pro /_astro/*

Dlouhá cache pojmenovaných sestavených aktiv; nepotvrzuje čerstvost HTML.

- Typ a povinnost: hlavička; ano v této sestavě.
- Stav zdrojů: public,max-age=31536000,immutable.
- Příjemce: prohlížeč / cache. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: hodnota současné politiky.
- Implementace: `Web-GlucoBite/public/_headers`.

### CONFIG-WEB-035: no-store / noindex koncových stránek

Neukládat odpověď a neindexovat koncové stránky. Není to přihlášení ani potvrzení odběru.

- Typ a povinnost: hlavičky a metadata; ano v této sestavě.
- Stav zdrojů: potvrzeno,odhlaseno; Worker také přesné .html varianty.
- Příjemce: prohlížeč / robot. Citlivost: ne.
- Účinnost: Při běhu příslušného procesu nebo nasazení konfigurace.
- Bezpečný příklad: zachovat pro vlastní koncové cesty.
- Implementace: `Web-GlucoBite/public/_headers`, `Web-GlucoBite/worker/index.js`, `Web-GlucoBite/src/pages`.

### CONFIG-WEB-036: PODCAST_VIDEO_URL

Volitelný veřejný odkaz na video. Jeho prázdná hodnota skryje druhé tlačítko. Hlavní PODCAST_URL musí být také neprázdný. Současný cíl je uveden ve zdroji nastaveni.ts; URL se použije při sestavení a nevolá žádné video API. Bezpečný příklad: https://example.org/video.

## Mapa souborů

| Zdroj | Významový výklad | Vlastní symboly v referenci |
|---|---|---|
| `Web-GlucoBite/.github/dependabot.yml` | — | 0 |
| `Web-GlucoBite/.github/workflows/ci.yml` | — | 0 |
| `Web-GlucoBite/astro.config.mjs` | — | 0 |
| `Web-GlucoBite/package-lock.json` | — | 0 |
| `Web-GlucoBite/package.json` | — | 0 |
| `Web-GlucoBite/public/_headers` | — | 0 |
| `Web-GlucoBite/public/_redirects` | — | 0 |
| `Web-GlucoBite/public/robots.txt` | — | 0 |
| `Web-GlucoBite/public/sitemap.xml` | — | 0 |
| `Web-GlucoBite/scripts/kontrola-dist.mjs` | [Výklad](../../reference/web/sablony-a-kontrola.md) | 3 |
| `Web-GlucoBite/scripts/s-pauzou.ps1` | — | 2 |
| `Web-GlucoBite/scripts/web.ps1` | — | 5 |
| `Web-GlucoBite/src/components/Galerie.astro` | [Výklad](../../technika/informacni-web.md) | 8 |
| `Web-GlucoBite/src/components/Lista.astro` | [Výklad](../../technika/web-obsah-podcast-jidlo.md) | 1 |
| `Web-GlucoBite/src/components/OdberFormular.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/components/Paticka.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/components/Pribeh.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/components/Snimek.astro` | [Výklad](../../technika/informacni-web.md) | 1 |
| `Web-GlucoBite/src/components/Telefon.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/components/Vyvoj.astro` | [Výklad](../../technika/informacni-web.md) | 3 |
| `Web-GlucoBite/src/layouts/Zaklad.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/nastaveni.ts` | — | 0 |
| `Web-GlucoBite/src/pages/404.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/pages/index.astro` | [Výklad](../../technika/informacni-web.md) | 6 |
| `Web-GlucoBite/src/pages/odhlaseno.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/pages/potvrzeno.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/pages/soukromi.astro` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/src/scripts/galerie.js` | [Výklad](../../reference/web/informacni-web.md) | 3 |
| `Web-GlucoBite/src/scripts/odber.js` | [Výklad](../../reference/web/informacni-web.md) | 8 |
| `Web-GlucoBite/src/scripts/odhaleni.js` | [Výklad](../../reference/web/informacni-web.md) | 4 |
| `Web-GlucoBite/src/styles/global.css` | [Výklad](../../technika/informacni-web.md) | 0 |
| `Web-GlucoBite/test/domeny.test.js` | [Výklad](../../reference/web/testy.md) | 7 |
| `Web-GlucoBite/test/odber.test.js` | [Výklad](../../reference/web/testy.md) | 36 |
| `Web-GlucoBite/worker/index.js` | [Výklad](../../api/web-odber.md) | 2 |
| `Web-GlucoBite/worker/odber.js` | [Výklad](../../api/web-odber.md) | 11 |
| `Web-GlucoBite/worker/odpovedi.js` | [Výklad](../../api/web-odber.md) | 3 |
| `Web-GlucoBite/wrangler.jsonc` | — | 0 |

Lockfile je deklarativní zámek cizích závislostí. Jeho položky nejsou vlastní funkce GlucoBite. Veřejná obrazová aktiva jsou mediální podklady; jejich osobní zdravotní obsah se do dokumentace nepřebírá. Historické návrhy a auditní záznamy webu slouží jako důkaz časové osy, nikoli jako současný návod.

Nové logické jednotky: [Podcast.astro, JidloDavka.astro a menu.js](../../technika/web-obsah-podcast-jidlo.md); první má jeden callback, druhá pouze statickou šablonu a třetí čtyři funkční uzly.
