# Jak web2 připravuje a kontroluje statický výstup

[Technická příručka](README.md) · [Reference funkcí](../reference/web/web2-sestaveni.md) · [Worker a režimy](web2-worker.md) · [Zdroj vydání](web2-vydani.md)

Sestavovací vrstva vytváří statické soubory webu2 a kontroluje vymezená publikační pravidla. Je oddělená od Workeru, který rozhoduje o každém skutečném HTTP požadavku. Zde je popsaný zdroj Astro konfigurace, přepisu inline obsahu, kontrolního skriptu, režimového CLI a robots odpovědi. Nejde o tvrzení, že byl během dokumentování sestaven nebo nasazen skutečný web.

## Pořadí a odpovědnost částí

```mermaid
flowchart TD
  A[Režim nahled nebo produkce] --> B[Astro konfigurace]
  B --> C[Statické HTML, Starlight a hledání]
  C --> D[Hook bez-inline nad výstupním adresářem]
  D --> E[Samostatná kontrola-dist]
  E -->|chyby| F[Neúspěšný kontrolní proces]
  E -->|bez rozpoznaných chyb| G[Balík prošel těmito pravidly]
  G --> H[Samostatné převzetí a vydání]
```

Konfigurace má static výstup, soubory místo adresářových indexů, žádná koncová lomítka, vypnutý vývojový toolbar a nevkládá CSS či malá aktiva automaticky jako inline data. Pouze přesné WEB2_REZIM=produkce přidá veřejnou site a sitemap. Bez něj se sestavuje náhled. Produkční sitemap filtr vynechá čtyři přesné konce URL: potvrzeno, odhlaseno, hledat a404; nečte obecně HTML noindex.

Starlight dostává češtinu v root locale, Pagefind, vlastní 404, vypnutý Expressive Code, vlastní komponenty hlavy/patičky/tématu a tři oblasti navigace. V integračním poli je bezInline za Starlight. Toto pořadí je vlastnost konfigurace; úplný skutečný průchod Astro/Starlight/Pagefind nebyl vykonán. Ověření voleb používalo integrační recordery a původní výrazy konfigurace, nikoli hotový web.

## Přesun inline obsahu

BezInline při dokončení sestavení projde HTML v předaném výstupním adresáři. Původní prepisHtml zpracuje dva rozpoznané tvary. Neprázdný script bez rozpoznaného src, který není JSON datovým blokem, uloží do `/_astro/inline-<otisk>.js` a do HTML přidá src se zachováním atributového textu. Jméno používá prvních 12 hex znaků SHA-256 nad atributy a tělem. Totožné vstupy sdílejí stejný soubor v mapě.

Dvojitě uvozený style atribut nahradí třídou `gbs-<otisk>`. Deklarace rozdělí středníkem, ořízne, odstraní prázdné části a k těm bez koncového important přidá !important. Existující class rozšíří. Na stránku se styly vloží před přesné `</head>` odkaz na společný inline-styly.css, pokud takový odkaz ještě nemá. Hook potom zapíše odvozené JS a CSS a počty vypíše do loggeru.

Není to obecný HTML či CSS parser. Uvozovky, zápis atributů, velikost písmen a přesný head ovlivňují rozpoznání; středník uvnitř CSS řetězce nebo URL není samostatně chráněný. Skriptové importy uvnitř těla se nepřepisují. Zachovaný atributový text a pořadí proto nejsou zárukou obecně totožného prohlížečového chování po změně umístění skriptu. Přidané important samo nezaručuje stejnou kaskádu pro libovolný styl.

Přepis má vedlejší účinky v předaném dist. Nemá transakční rollback ani úklid všech nepoužitých odvozených aktiv. V ověřeném malém výstupu byl druhý průchod bajtově beze změny; není to důkaz všech možných vstupů. Továrna bezInline sama nepřepisuje soubory, činí to až její hook.

## Co kontrola-dist přijímá a odmítá

Funkce zkontroluj přijímá dist, režim, seznam deklarovaných stránek a volitelný stav formuláře. Neznámý režim nebo chybějící adresář vrátí jako chybu, jinak projde strom. Souborový výběr a HTML pravidla jsou pevné regexy a seznamy.

| Oblast | Přesný účel kontroly |
|---|---|
| Názvy a typy souborů | Vyjmenované veřejné přípony a technické soubory, zvláštní formáty Pagefind; zákaz interních cest, Markdownu, klíčových přípon a dalších jmen. Není to kontrola všech citlivých bajtů. |
| Skripty a styly | Žádný rozpoznaný vykonatelný inline script, style tag nebo style atribut. JSON/LD+JSON blok je datová výjimka. |
| Externí obsah | Zákaz iframe/embed; zdroje script podle tvaru a režimu, Turnstile jen v produkci a Analytics pouze přesně beacon.min.js v produkci. |
| Základ stránky | Čeština, neprázdný title a meta description ve vymezeném tvaru. |
| ID | Opakované rozpoznané id v téže stránce; neexistence kotvy v cílové stránce se tím neověří. |
| Stav náhledu | Noindex na HTML, žádná sitemap, robots s Disallow:/, žádný formulář odběru. Návrhové a zástupné stránky jsou přípustné. |
| Stav produkce | Zákaz noindex mimo čtyři technické HTML soubory, zákaz pripravuji/navrh a zástupných atributů/odkazu GitHub; robots nesmí zakázat celý web. Na revizi webu `9a19500` (přepínač `NAVRH_NA_WWW` v `src/zverejneni.mjs`, 1. 12. 2026) produkce stav navrh nehlásí; zakázané zůstávají pripravuji a zástupné údaje. |
| Návody a karty | Atributy verze a kontroly, text Nahlásit chybu v návodu; karty navíc bezpečnostní rámec. Neposuzuje pravdivost uvedeného data či odborné kontroly. |
| Produkční karty | Textové části Vstupy, Když údaj chybí, Modelová situace, Meze a Zdroje. Přítomnost názvu není validace vzorce či jeho odborné vhodnosti. Na revizi `9a19500` má všech pět karet výpočtu (bez rozcestníku) všech pět částí; Statistiky a Upozornění dostaly Vstupy, Když údaj chybí a Modelovou situaci 1. 12. 2026. |
| Formulace | Vyjmenované zakázané textové vzory včetně nepodložených slibů a distribuce binárek. Nejde o úplný jazykový nebo právní audit. |
| Sitemap | Odkazovaná existující HTML stránka nesmí mít rozpoznané noindex. |
| Odkazy | Kořenové href v a tagu se musí převést na existující soubor; /api/ se přeskočí. Fragment do jiného HTML se odmítá mimo vyjmenované výjimky. Existence cílového ID, všechny relativní odkazy ani obrázky se tím nekontrolují. |
| Úplnost mapy | Jen v náhledu musí existovat každá předaná deklarovaná cesta. Na revizi `9a19500` se s přepínačem kontroluje i v produkci, včetně všech stránek převzaté dokumentace. |

Kontrola script zdroje používá mimo jiné startsWith("/"). Tím statickou podmínkou může projít i protocol-relative //third-party.invalid/x.js. Původní checker nad takovým syntetickým HTML vrátil prázdný seznam chyb. Žádný skript se nenačítal ani nevykonával. To neprokazuje spustitelnost v nasazeném prohlížeči; CSP Workeru je další samostatná vrstva. Nula chyb tohoto prefixového testu není obecné potvrzení vlastního původu všech skriptů.

Pro existenci souboru se z kořenového href odstraní query a kotva. Přesný existující soubor má přednost, jinak se doplní .html. Neplatné percent kódování může při decodeURI vyhodit výjimku. Kromě úvodní kontroly adresáře zde není obecný catch nad každým čtením. Funkce vrací seznam, ale neočekávané I/O či parsovací výjimky mohou opustit tento kontrakt.

Pravidlo fragmentů pracuje nad původním kořenovým href získaným z atributů odkazu. Do jiného HTML dovolí přesné /#novinky a /#priklad, prefixy /slovnicek# a /vydani/zname-problemy# a odkazy s rozpoznaným markerem data-menu. Marker ruší pouze zákaz cizího fragmentu, ne kontrolu existence souboru. Používají jej menu a patička, ale regex skutečné umístění neověřuje.

Vzorem je whitespace + data-menu s hranicí slova a bez case-insensitive příznaku. Přijme i data-menu-other, hodnotu false či podobný text uvnitř jiného atributu; velká písmena markeru naopak nepozná. Není to HTML parser nebo bezpečnostní oprávnění. Samotná #kotva, relativní href a jednoduše uvozená href zůstávají mimo tuto kořenovou smyčku. Cílové ID se neověřuje ani u výjimek. Čtrnáct nových fixture případů vykonalo původní současný kontrolor výhradně v dokumentační složce bez skutečného sestavení webu.

## CLI a hranice výsledku

Přímý kontrolní skript načte režim z WEB2_REZIM, dist z KONTROLA_DIST nebo relativního dist, cesty z textového src/stranky.ts a volbu formuláře z veřejného override či textu nastaveni.ts. Čte pouze konkrétní zápisy; nevykonává obecně jejich TypeScript logiku. Při seznamu chyb vypíše důvody a exit 1, jinak počet mapovaných stránek. Sám nepouští testy importeru, neověřuje tag, podpis či úplnost manifestu.

Režimové sestavovací CLI nejprve spustí npx astro build a po nule kontrolní Node proces. Jakákoli chyba zastaví další postup. Neprovádí Git ani deploy. Robots GET vytváří podle sestavovacího boolean povolení se sitemap nebo zákaz všeho; skutečný náhledový Worker přesto ověřuje token před robots stejně jako před stránkou.

**Přepnutí náhledu na veřejný web 1:1** (revize webu `9a19500`, změny z 1. 12. 2026): Co smí do produkčního výstupu, rozhoduje jediný přepínač `NAVRH_NA_WWW` v novém modulu `src/zverejneni.mjs`; na této revizi má hodnotu `true`. Funkce `zverejnitelny(stav, produkce)` pustí v náhledu vše, v produkci stav hotovo a se zapnutým přepínačem i navrh. Funkce `dokumentaceVeVystupu(produkce)` z ní odvozuje, zda se staví převzatá dokumentace. Přepínač čte sedm souborů: mapa stránek `src/stranky.ts` (viditelnost odkazů), `src/content.config.ts` (které stránky Starlight vzniknou), `astro.config.mjs` (dokumentace v menu), `src/pages/dokumentace/[...cesta].astro` a `src/integrace/dokumentace-prilohy.mjs` (stránky a přílohy dokumentace), `scripts/kontrola-dist.mjs` a `src/data/vydani.ts`. Podle komentáře modulu je jediným schválením textů odpověď „ano“ u příkazu `scripts/web.ps1 www`; skript před ní vypíše, že se tím schvalují všechny texty tagu. Na revizi `9a19500` má mapa stránek 89 záznamů (4 hotovo, 85 navrh, žádná kostra pripravuji) a všech 66 souborů Starlight má stav navrh, takže produkční výstup má podle kódu tytéž stránky jako náhled.

Pro produkci `scripts/sestav.mjs` po pojistce větve volá i novou pojistku `chybaD1`. Ta v `wrangler.produkce.jsonc` hledá databázi s vazbou `FORUM` a ID ve tvaru UUID. Bez ní na Cloudflare (proměnné `WORKERS_CI`, `WORKERS_CI_BRANCH`, `CF_PAGES` nebo `CF_PAGES_BRANCH`) sestavení skončí kódem 2 ještě před `astro build`; mimo Cloudflare jen vypíše varování a pokračuje. Produkční konfigurace na této revizi databázi s takovým ID má, takže podle kódu pojistka sestavení nezastaví. CI webu (`.github/workflows/ci.yml`) ani místní `scripts/ci-lokalne.sh` už neúspěch produkčního sestavení nečekají: po sestavení náhledu jen ověří, že produkční kontrola výstup náhledu odmítne (noindex, robots se zákazem celého webu), a nakonec spustí `npm run build:produkce`, které musí projít. Nic z toho se při dokumentování nespouštělo.

Pro skutečné převzetí je třeba oddělit: obsahově vybraný balík, odborné/citační posouzení, statickou kontrolu, čitelnost a funkce v prohlížeči, skutečné hlavičky a režim Workeru a výsledek nasazení. Žádný jednotlivý krok ostatní neprokazuje. [Doložené kontroly](../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).


Základní cesty, viditelnost a čtyři kroky zprovoznění mají [samostatný navigační kontext](web2-navigace.md). Stav stránky není automaticky přístupové oprávnění ani nezávisle potvrzené odborné schválení.


[Vývojářský přehled testů webu2](../vyvoj/testy-web2.md) vysvětluje pomocné HTML/FSstavy a rozdíl mezi výstupní kontrolou a celým sestavením.


Požadavky na Node: projekt deklaruje>=22, uložené Astro vyžaduje>=22.12.0, CI používá 24. Samotný packageřádek není nejsilnější podmínka závislostí.
