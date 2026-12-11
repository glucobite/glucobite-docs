# Reference sestavení a kontroly webu2

[Reference](../README.md) · [Technický řetězec](../../technika/web2-sestaveni.md)

28 aktuálních významových karet. Změněné položky mají přezkum zdrojů 0.35.0; nezměněné části zachovávají vlastní datované důkazy. Pořadí anonymního callbacku samo není jeho identita. **Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026); karty modulů `kontrola-dist.mjs`, `bez-inline.mjs`, `sestav.mjs` a `astro.config.mjs` mají polohy z této revize a karty bez ID popisují nové symboly mimo zmrazený inventář. Web, sestavení, kontrolor ani testy se nespouštěly. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/scripts/kontrola-dist.mjs`

Na revizi webu `8d61f7d` modul exportuje i konstanty a funkce pro kontrolu převzaté dokumentace před sestavením: `ZAKAZANE_CESTY`, `ZAKAZANE_FORMULACE`, `MIRNE_V_DOKUMENTACI` (šest popisků pravidel, která se v převzaté dokumentaci nepoužijí), `PRIPONY_SESTAVENYCH` (24 přípon sestavených souborů), `CIZI_NASTROJE` (tři schválené předpony adres cizích nástrojů) a funkce popsané na konci modulu. Pravidlo VS-W7 zakazuje na webu odkaz na jakýkoli sestavený soubor. Polohy karet jsou z revize `8d61f7d` (422 řádků); pořadová jména callbacků zůstávají z dřívější inventury, i když v `zkontroluj` přibyly další anonymní funkce (popisuje je karta `zkontroluj`).

<a id="symbol-f1cb1fb0a3529f8b"></a>
### `nactiCesty`

**ID:** `SYMBOL-f1cb1fb0a3529f8b` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:181`

```javascript
async (soubor) =>
```

Vyčte seznam statických cest z textové mapy stránek pro přímý kontrolní příkaz.

**Vstupy, výsledek, účinky a meze:** Vstup soubor čte jako UTF-8; regulární výraz hledá pouze zápisy s("/cesta" a map vrací první zachycenou skupinu. Nevyhodnocuje TypeScript ani aktuální router. Chyba čtení se propaguje. Volá CLI kontrola-dist; tato část byla posouzená ze zdroje, zatímco zkontroluj dostal v testech explicitní pole stranky.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-07a50a05849848d1"></a>
### `nactiCesty.callback#1`

**ID:** `SYMBOL-07a50a05849848d1` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:183`

```javascript
(m) =>
```

Vybere text cesty z jedné regexové shody mapy stránek.

**Vstupy, výsledek, účinky a meze:** Parametr m je výsledek matchAll nad zdrojovým textem; vrací m[1]. Událost WEB2-DIST-EXTRACT-DECLARED-PATH nepřidává kontrolu existence, tu později provede zkontroluj. Má stejnou source-only mez jako nactiCesty.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-2e2bf939fe987cf4"></a>
### `htmlProCestu`

**ID:** `SYMBOL-2e2bf939fe987cf4` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:186`

```javascript
(cesta) => (
```

Převede deklarovanou webovou cestu na očekávané jméno statického HTML.

**Vstupy, výsledek, účinky a meze:** Přesné / vrací index.html; jinak odstraní první znak a přidá .html. Očekává vstup s počátečním lomítkem, neprovádí URL normalizaci. Používá závěrečná kontrola úplnosti mapy jen v náhledu; odpovídá build.format=file.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-97dcf7c73fb41b92"></a>
### `zkontroluj`

**ID přijaté karty:** `SYMBOL-97dcf7c73fb41b92`. Původní odkaz na řádek 57 patří k dřívější epoše této karty. **Současný zdrojový přezkum:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs`, řádky 190–401 v celém 422řádkovém souboru na revizi webu `8d61f7d`, SHA-256 `7d01cbe6645b089c4e2a5fd8c6edf62a7cd8b3fc8fd635355809c86e760edc6d`.

```javascript
async function zkontroluj({ dist, rezim = "nahled", stranky = [], formular = null, dokumentace = null })
```

Funkce čte sestavený adresář webu a sbírá zprávy o porušení vlastních pravidel. Rozlišuje náhled a produkci: například náhled má mít `noindex` a nemá obsahovat odběrový formulář, zatímco produkce vyžaduje jiné podmínky. Kontrolor soubory neopravuje ani nenasazuje a web neotevírá v prohlížeči. Následující doplnění vychází ze zdroje; současný kontrolor nebyl spuštěn.

**Současný kód** (revize webu `8d61f7d`): Funkce má pátý vstup `dokumentace`. Pravidla textu jedné stránky volá přes [`chybyTextuStranky`](#novy-symbol-kontrola-dist-chybytextustranky); stránky převzaté dokumentace (`dokumentace.html`, `dokumentace/…` a `vydani/zname-problemy.html`) dostanou mírnější sadu. Odkazy na sestavené soubory hlídá v HTML, v textových verzích návodů (`.txt`, [`chybyAdresVTextu`](#novy-symbol-kontrola-dist-chybyadresvtextu)) a v souboru `_redirects` po částech každého řádku. Na stránkách Vydání a Používám (bez Známých problémů) odmítne zástupné značky neznámého údaje a slovo „nevíme“. Mimo dokumentaci hlásí v textu zbylý zápis kotvy `{#…}` a odkaz na kotvu téže stránky, která na stránce není (kromě `#github`). Seznam `KOTVY_JINAM` povolených odkazů doprostřed jiné stránky má 28 vzorů (na revizi `0930da5` 29, přibyl `/navody/zalohy-a-obnova#ob-k0`; na revizi `acd4e90` 33, přibyly `/navody/zapomenute-heslo#deaktivovany-ucet`, `/navody/reseni-potizi#data-ze-senzoru` a `#aplikace-a-server` v jednom vzoru, `/navody/server/mini-pc#mp-k8` a `/navody/server/tailscale#ts-k5` a vzor Synology povoluje i `nas-k11` a `nas-env-obnova`), mimo jiné `/podporovana-zarizeni#jine-znacky` a `/ai-modely#darovani`. Kontrola formuláře odběru v náhledu u stránek `dokumentace/…` nehledá v ukázkách kódu. Na konci ověří, že pod `/dokumentace` jsou přesně stránky z manifestu převzetí a každá nese značku původu `data-dokumentace-zdroj` se 40znakovým commitem; bez manifestu tam nesmí být žádná stránka. Obsluha fóra (`ZE_WORKERU`) je stejná jako dřív. Dřívější stav (HEAD webu `10d4cd9a9`): od přezkumu 7. 11. 2026 přibyla ve funkci jen obsluha fóra (W-40). Mimo funkci se 9. 11. 2026 v seznamu zakázaných formulací rozšířila výjimka pro výstup `app-release.apk` na zápis, který zvýraznění kódu rozdělí i jinak. Odkazy na stránky fóra, které obsluhuje Worker (`/forum` a podstránky `k`, `t`, `nove`, `hledat`, `prihlaseni`, `prezdivka`, `ucet` a `sprava`, funkce `ZE_WORKERU`; pravidla fóra mezi nimi nejsou), se nekontrolují jako soubory. U deklarované stránky tohoto druhu kontrolor jen ověří, že výstup obsahuje šablonu `forum-sablona.html`.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Soubor má 429 řádků a funkce začíná na ř. 194 (polohy karet se nepřepinovaly). Má šestý vstup `navrhNaWww`; výchozí hodnota je přepínač `NAVRH_NA_WWW` ze `src/zverejneni.mjs` (na této revizi `true`), parametr slouží testům obou variant. Se zapnutým přepínačem produkce nehlásí stránku se stavem navrh jako neschválený návrh. Stránky pripravuji odmítá dál. Zástupný údaj hledá jen jako atribut `data-zastupne` uvnitř značky nebo odkaz `#github`, takže samotné slovo v textu převzaté dokumentace chybu nevyvolá. Úplnost mapy stránek i stránek dokumentace z manifestu kontroluje i v produkci, takže v produkčním výstupu nesmí nic chybět. Části karet výpočtu (Vstupy, Když údaj chybí, Modelová situace, Meze a Zdroje) žádá dál jen v produkci.

#### Vstupy a dva druhy neúspěchu

| Vstup | Účel |
|---|---|
| `dist` | Kořen adresáře, jehož jména, metadata a vybrané texty by funkce při skutečném volání četla. |
| `rezim` | Přesné `nahled` nebo `produkce`; výchozí je `nahled`. Jiný text vrací jednopoložkový seznam chyb ještě před čtením adresáře. |
| `stranky` | Pole deklarovaných cest, výchozí prázdné. Jen v náhledu se ověřuje jejich přítomnost přes `htmlProCestu`. Nejde o načtení živého routeru. |
| `formular` | Volitelné nastavení s `zapnuty`; výchozí `null` přeskočí zvláštní produkční kontrolu konfigurace odběru. Ostatní kontroly HTML tím nezanikají. |
| `dokumentace` | Volitelné `{ cesty }` se seznamem adres převzaté dokumentace (přímé spuštění ho bere z manifestu přes `jadro.mjs`). V náhledu musí každá z nich existovat; výchozí `null` znamená, že pod `/dokumentace` nesmí být žádná stránka. |

Běžným výsledkem je `Promise` s polem chybových zpráv; prázdné pole znamená, že žádné z provedených pravidel nepřidalo zprávu. Jediný soubor může přidat více zpráv. Funkce sama nevrací procesní kód 0 nebo 1.

Chyba úvodního `stat(dist)` se převádí na jednopoložkové pole se zprávou o chybějícím výstupu; tím se nerozlišuje nepřítomnost od jiné chyby tohoto dotazu. Po tomto místě chybí všeobecný `catch`. Nečitelný adresář či soubor, selhání pozdějšího `stat` nebo neplatné percent kódování při `decodeURI` proto mohou odmítnout `Promise`, místo aby vytvořily další položku výsledného pole.

#### Pořadí a skupiny současných pravidel

Nejdříve `projdi` rekurzivně shromáždí relativní jména. Pak se kontrolují jednotlivé soubory a nakonec vztahy mezi nimi. Všechny níže uvedené podmínky jsou pravidly přečteného kontroloru, nikoli novým potvrzením vlastností skutečného webového výstupu.

| Skupina | Co zdroj kontroluje a kde má mez |
|---|---|
| Jména a přípony | Zakazuje vybraná jména/cesty a přípony, například dokumentaci, `.md`, `.env`, `.csv`, klíče, certifikáty, sourcemapy, `node_modules`, interní a testovací názvy. Zvlášť používá whitelist `.html`, `.css`, `.js`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.avif`, `.ico`, `.xml`, `.txt`, `.woff2`, `.mp4`, výjimky `_headers`/`_redirects` a konkrétní pravidlo pro soubory Pagefind. Zakázané jméno může současně dostat další chybu typu nebo velikosti. Kontrola názvu nehledá tajemství uvnitř bajtů. |
| Velikost | Každou položku porovnává s hodnotou `25 * 1024 * 1024` bajtů. Chyba vzniká při `>`, nikoli při rovnosti. Nejde o limit celého adresáře. |
| Textové soubory | Pro `.txt` aplikuje dvojice regulární vzor/popisek z `PRAVIDLA_TEXTU` a hledá webové adresy na sestavené soubory (`chybyAdresVTextu`). Kontroluje tedy textový obsah i mimo HTML. Doslovné obsahové formulace z těchto polí zde nejsou převzaté jako lékařská pravidla. |
| Přesměrování | V souboru `_redirects` posoudí každou část každého neprázdného řádku mimo komentáře přes `jeSestavenySoubor`; přesměrování na sestavený soubor je chyba. |
| Skripty a styly | Hledá inline skripty kromě rozpoznané JSON datové podoby, `<style>` a atributy `style=`. Externí `src` připouští podle kořenové cesty; v produkci navíc konkrétní Turnstile prefix a přesnou analytickou URL. Prefix a přesná rovnost jsou odlišné podmínky. Jde o textové tvary atributů, nikoli ověřenou CSP či síťový přístup. |
| Vložená média | Hledá iframe a vybrané vložené přehrávače. U zachyceného `<video>` požaduje poster, `preload="none"`, při autoplay také muted a alespoň jeden `<source src>`. Poster i zdroje mají začínat `/` a jejich odvozené jméno má být v soupisu. Soubor videa ani obrázek obsahově nekontroluje a nic nestahuje. |
| Základ HTML | Vyžaduje rozpoznaný `lang="cs"`, neprázdný title a description. Z vybraného zápisu `id="..."` získá ID a hlásí opakované hodnoty v jedné stránce; ve zprávě vypíše první tři. Nejde o globální jedinečnost napříč webem ani o úplný DOM rozbor. |
| Režim a stav stránky | Náhled vyžaduje noindex. Produkce jej mimo konkrétní technické stránky odmítá a odmítá také rozpoznané stavy `pripravuji`/`navrh` či vybrané zástupné údaje. Kromě výjimky 404 požaduje rozpoznaný stav stránky. Není to samostatný doklad lidského schválení obsahu. Na revizi webu `9a19500` produkce stav `navrh` neodmítá, dokud je zapnutý přepínač `NAVRH_NA_WWW` (karta `zkontroluj`). |
| Návody a výpočtové karty | U rozpoznaných cest požaduje verzi a datum kontroly, u výpočtových karet bezpečnostní rámeček a v produkci části Vstupy, Když údaj chybí, Modelová situace, Meze a Zdroje. Požaduje také text odkazu pro nahlášení chyby. Přítomnost těchto textových značek nepotvrzuje správnost výpočtu či klinického obsahu. |
| Odkazy ke stažení a text | Volá `chybyTextuStranky`: odkazy na sestavené soubory v každém atributu s adresou, v textu odkazu a u atributu `download`, tlačítka/odkazy se zachyceným textem Stáhnout, slepení textu s vybranými tagy (mimo dokumentaci) a formulace z `ZAKAZANE_FORMULACE`. U převzaté dokumentace vynechá mírnější pravidla `MIRNE_V_DOKUMENTACI` a tykání a nedoplněný text nehledá v ukázkách kódu; jinak pro tykání používá text bez rozpoznaného kopírovatelného promptu. Není to obecná jazyková ani medicínská validace. |
| Stránky sestav a kotvy | Na stránkách Vydání a Používám odmítne zástupné značky neznámého údaje a slovo „nevíme“. Mimo dokumentaci odmítne viditelný zápis `{#…}` a odkaz na kotvu téže stránky bez cílového `id` (výjimka `#github`). |
| Sitemap a robots | Náhled odmítá soubor se jménem sitemap. Následná XML smyčka z regexově zachycených `loc` odvodí HTML a u existujících stránek hledá noindex; neodpovídající/neexistující odvozené soubory přeskočí. `robots.txt` musí existovat a v náhledu obsahovat úplný zákaz, zatímco v produkci jej takto zakazovat nesmí. Nejde o úplnou validaci XML, sitemap indexu ani chování crawleru. |
| Odběrový formulář | V náhledu hledá zakázaný Turnstile/formulář odběru. Při produkčním `formular` porovnává přítomnost odběru s `zapnuty`; u nalezeného formuláře požaduje rozpoznané pořadí atributů method/action a vypnuté tlačítko, kontroluje také starý kontaktní text. Není to odeslání formuláře, kontrola doručení ani ověření reálné konfigurace služby. |
| Interní odkazy a úplnost mapy | Kontroluje vybrané dvojitě uvozené kořenové `href`, existenci souboru a pravidlo cizího fragmentu popsané níže. V náhledu navíc kontroluje dodané `stranky`; produkční větev tuto závěrečnou kontrolu mapy přeskočí. |
| Převzatá dokumentace | Stránky pod `/dokumentace` musí přesně odpovídat `dokumentace.cesty` (nic navíc, v náhledu nic nechybí) a nést značku původu. Bez `dokumentace` je každá taková stránka chybou. |

#### Interní cíl, fragment a marker menu

Smyčka prochází zachycené elementy `a` a jejich dvojitě uvozené `href` s jediným úvodním `/`; `/api/` přeskočí. `cil` odstraní hash a query, provede `decodeURI`, pro `/` vrátí `index.html`, jinak použije existující přesné jméno nebo doplní `.html`. Není obecným resolverem relativních URL a neověřuje existenci cílového ID.

Existence souboru se kontroluje zvlášť. Cizí fragment funkce odmítne mimo pevné výjimky a marker odpovídající whitespace + `data-menu` s hranicí slova. Marker nemusí být skutečným atributem menu: rozpozná i `data-menu-other` nebo podobný text v hodnotě jiného atributu. Velká písmena tohoto markeru se nerozpoznávají. Chybějící neoznačený cizí cíl s fragmentem může dát dvě chyby; označený stále dává chybu chybějícího souboru. Výjimka tedy neověřuje kotvu ani neruší kontrolu souboru.

#### I/O, souběh a přímý CLI vstup

`projdi` používá `readdir` s Dirent, adresáře prochází rekurzivně a ostatní položky přidává jako relativní jména s `/`. Neprovádí vlastní bezpečnostní vyhodnocení symlinků. `zkontroluj` pak používá `stat` a opakovaná textová čtení; soupis a obsah nejsou atomickým snímkem ani zamčené proti souběžné změně.

Přímá CLI větev modulu je v současném zdroji na řádcích 404–422. Navíc dynamicky načte `src/dokumentace/jadro.mjs`, z manifestu převzetí sestaví seznam adres dokumentace (`vsechnyCesty`, jen `/dokumentace…`) a předá ho jako `dokumentace`; výpis OK uvádí i jejich počet. Je podmíněna `argv[1]` a shodou `import.meta.url` s jeho souborovou URL. Podle zdroje načte režim, cestu výstupu, textovou mapu a nastavení; skutečné soubory konfigurace ani hodnoty prostředí se při dokumentaci nečetly. Přesné texty `true`/`false` v `PUBLIC_SIGNUP_ENABLED` přepíšou volbu, jiné hodnoty používají zdrojový regex nad textem nastavení. Po výsledném neprázdném poli CLI vypíše chyby a použije `process.exit(1)`, jinak vypíše OK. Nemá obecný catch; odmítnutý příslib z čtení není totéž co tento řízený výstup 1. Zde žádný CLI příkaz ani import neproběhl.

#### Praktické hranice výkladu

- Kontroly značek jsou regexové a závisí na konkrétních tvarech, velikosti písmen, uvozovkách a někdy pořadí atributů. Neprokazují obecnou správnost HTML, CSP, přístupnost, bezpečnost ani nulový výskyt tajných údajů.
- Přípona se v hlavní souborové smyčce převádí na malá písmena, ale některé následné filtry používají přesné `endsWith(".html")`. Tyto větve se nemusejí shodně vztahovat k `.HTML`.
- Není zde síťové načítání cílových odkazů ani obsahová kontrola obrázků a videí. Kontrolované lokální jméno není důkazem funkčnosti služby či média.
- V tomto zdrojovém přezkumu se nepoužil parser, AST, import, test, build, skutečný dist, logy ani prohlížeč. Ručně odvozené hraniční případy jsou `NOT_EXECUTED`.

#### Dřívější ověření a současná epocha

[Doklad z 23. října 2026](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023) zaznamenává 14/14 případů původního kontroloru na syntetických stromech. Je to ponechané dřívější ověření, nikoli nový běh současného SHA `7d01cbe6…`. Současné doplnění je zdrojové. Ostatní karty tohoto modulu zachovávají svá původní ID a historické řádkové odkazy; nové pozice jsou výslovně omezené na přečtenou revizi webu `8d61f7d` (422 řádků).

#### Čtyři původní metadatové identity

Následující původní identifikátory pocházejí z jiné metadatové epochy. Původní názvy, `kind` i rozsahy zůstávají zachované; nejsou důkazem dnešního počtu funkcí či zanoření. Ručně popsaná souvislost s přijatou kartou neznamená kanonický alias, sloučení ID, nový LOCAL, obnovu RAW/SEM ani automatický C1 join.

<a id="historicka-metadata-symbol-25116fea3c44ec2b"></a>

- **`SYMBOL-25116fea3c44ec2b`**: původní `function`, `async.=.zkontroluj`, řádky 57–94. Současný vlastní kontext je `zkontroluj` na řádcích 190–401; jeho existující karta je [výše pod vlastním ID `SYMBOL-97dcf7c73fb41b92`](#symbol-97dcf7c73fb41b92). Historická kvalifikace ani krátký původní rozsah se tím nepřepisují.

<a id="historicka-metadata-symbol-5f1ad4e725a1b075"></a>

- **`SYMBOL-5f1ad4e725a1b075`**: původní `const`, `async.=.zkontroluj.projdi`, řádky 62–94. Současný ručně popsaný kontext `projdi` je na řádcích 195–201; souvisí s [již přijatou kartou `SYMBOL-ee2ad1fd580b4ed7`](#symbol-ee2ad1fd580b4ed7). Rozsah a druh původního záznamu zůstávají historické.

<a id="historicka-metadata-symbol-a7c1a92bec1878db"></a>

- **`SYMBOL-a7c1a92bec1878db`**: původní `const`, `cil`, řádky 179–185. Současný kontext `zkontroluj.cil` je na řádcích 355–361 a navazuje na [existující kartu `SYMBOL-a5ecff4a74578a92`](#symbol-a5ecff4a74578a92). Nezakládá to nový úplný resolver ani přejmenování původního ID.

<a id="historicka-metadata-symbol-e19ec8fd91829f16"></a>

- **`SYMBOL-e19ec8fd91829f16`**: původní `const`, `async.htmlProCestu`, řádky 53–94. Současný kontext `htmlProCestu` je na řádku 186 a souvisí s [existující kartou `SYMBOL-2e2bf939fe987cf4`](#symbol-2e2bf939fe987cf4). Podrobné převádění cest zůstává na této kartě; zde se druhá stejná příručka nevytváří.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah staršího ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).


<a id="symbol-ee2ad1fd580b4ed7"></a>
### `zkontroluj.projdi`

**ID:** `SYMBOL-ee2ad1fd580b4ed7` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:195`

```javascript
async (slozka) =>
```

Shromáždí relativní jména všech položek výstupu pro následné kontroly.

**Vstupy, výsledek, účinky a meze:** Parametr slozka čte přes readdir s Dirent. Adresáře rekurzivně projde; ostatní položky přidá do uzavřeného soubory relativně k dist a nahradí zpětná lomítka. Není samostatnou kontrolou symlinků ani obsahu. Chyba adresáře se propaguje; v dokumentačních případech vznikly jen vlastní známé souborové stromy.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-9e6cfb34771a3117"></a>
### `zkontroluj.callback#1`

**ID:** `SYMBOL-9e6cfb34771a3117` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:207`

```javascript
(vzor) =>
```

Zjistí, zda relativní název odpovídá některému zákazu výstupu.

**Vstupy, výsledek, účinky a meze:** Parametr vzor z pevného pole ZAKAZANE_CESTY testuje rel. Some skončí při první shodě a hlavní funkce přidá chybu. Událost WEB2-DIST-REJECT-FILENAME; jde o pravidla jmen a přípon, ne hledání tajných údajů v bajtech.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-04d04dd5f3598abd"></a>
### `zkontroluj.callback#2`

**ID:** `SYMBOL-04d04dd5f3598abd` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:262`

```javascript
(m) =>
```

Vybere hodnotu jednoho ID rozpoznaného v HTML textu.

**Vstupy, výsledek, účinky a meze:** Vstup m z regexového matchAll nad atributy `id` (hodnota v uvozovkách); vrací m[1]. Událost WEB2-DIST-COLLECT-ID sbírá jen zachycený zápis. Následný filtr hledá duplicity; nejde o prohlížečový DOM parser.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-e2c6585c8b7a958e"></a>
### `zkontroluj.callback#3`

**ID:** `SYMBOL-e2c6585c8b7a958e` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:263`

```javascript
(x, i) =>
```

Ponechá opakované ID pro chybový výpis.

**Vstupy, výsledek, účinky a meze:** Vstupy x,i ze získaného pole; indexOf(x)!==i označuje každý další výskyt. Set následně sloučí hodnoty a hláška vypíše první tři. Událost WEB2-DIST-DUPLICATE-ID; duplicita je v rámci jedné stránky, ne všech stránek dohromady.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-a7b02287ee2920ba"></a>
### `zkontroluj.callback#4`

**ID:** `SYMBOL-a7b02287ee2920ba` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:315`

```javascript
(r) =>
```

Vybere sitemap XML pro kontrolu odkazů na noindex stránky.

**Vstupy, výsledek, účinky a meze:** Parametr r je relativní název, regex přijímá sitemap*.xml v kořeni nebo podsložce. Událost WEB2-DIST-SELECT-SITEMAP. Vlastní následná smyčka čte loc a hledá odpovídající HTML; sitemap-index odkaz na ne-HTML soubor přeskočí.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-713d0218d1b06edb"></a>
### `zkontroluj.callback#5`

**ID:** `SYMBOL-713d0218d1b06edb` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:332`

```javascript
(r) =>
```

Vybere HTML soubory pro zákaz náhledového odběru.

**Vstupy, výsledek, účinky a meze:** Vrací přesné r.endsWith(.html). Událost WEB2-DIST-SELECT-FORM-CHECK. Smyčka pak v náhledu hledá Turnstile doménu nebo form action /api/odber (u stránek `dokumentace/…` bez ukázek kódu). Malá přípona se zde očekává; samotný filtr obsah nečte.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-021b09944c303696"></a>
### `zkontroluj.ZE_WORKERU`

**ID:** `SYMBOL-021b09944c303696` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:354`

```javascript
(cesta) =>
```

Rozpozná cesty fóra, které obsluhuje Worker, takže je kontrolor nehledá jako soubory ve výstupu sestavení.

**Vstupy, výsledek, účinky a meze:** Vrací výsledek testu regulárního výrazu nad textem `cesta`:

```javascript
/^\/forum(\/(k|t|nove|hledat|prihlaseni|prezdivka|ucet|sprava)(\/.*)?)?\/?$/
```

Pravdu dá `/forum` a podstránky `k`, `t`, `nove`, `hledat`, `prihlaseni`, `prezdivka`, `ucet` a `sprava`, každá s libovolným dalším pokračováním za lomítkem a s volitelným koncovým lomítkem. Pravidla fóra ani jiné podstránky výraz nezahrnuje, ty musí existovat jako soubory. Funkce nic nečte ani nezapisuje. Ve funkci `zkontroluj` ji používají dvě místa: smyčka nad kořenovými odkazy takový odkaz přeskočí (po odříznutí query a kotvy) a kontrola deklarovaných stránek v náhledu u takové cesty místo souboru stránky ověří jen přítomnost šablony `forum-sablona.html`. Na rozdíl od `zkontroluj.cil` cestu nedekóduje. Příklad (`NOT_EXECUTED`): `/forum/t/12` vrátí pravdu, `/forum/pravidla` nepravdu.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-a5ecff4a74578a92"></a>
### `zkontroluj.cil`

**ID:** `SYMBOL-a5ecff4a74578a92` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:355`

```javascript
(href) =>
```

Odvodí jméno místního cíle z kořenového href.

**Vstupy, výsledek, účinky a meze:** Odebere kotvu/query, decodeURI dekóduje cestu, prázdná vrací null a / index.html. Ostatním odebere počáteční a koncové lomítko, při existujícím přesném souboru vrátí jméno, jinak přidá .html. Používá jen následná smyčka nad odkazy začínajícími jedním /; není obecným řešením relativních URL. Nekontroluje cílovou kotvu. Neplatné percent kódování může vyhodit výjimku.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-a7e71c5e0122b9de"></a>
### `zkontroluj.callback#6`

**ID:** `SYMBOL-a7e71c5e0122b9de` · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:362`

```javascript
(r) =>
```

Vybere HTML pro kontrolu kořenových interních odkazů.

**Vstupy, výsledek, účinky a meze:** Vrací r.endsWith(.html). Událost WEB2-DIST-SELECT-LINK-CHECK spouští smyčku s regulárním výrazem pro kořenové odkazy v elementu a; /api/ se záměrně nebere jako souborový cíl. Relativní odkazy, samotné kotvy a zdroje img nejsou touto smyčkou úplně prověřené.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="novy-symbol-kontrola-dist-bezkodu"></a>
### Nový symbol mimo zmrazený inventář: `bezKodu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:84`

```javascript
export const bezKodu = (html) =>
```

Odstraní z HTML ukázky kódu: každý blok `<pre>…</pre>` a potom každý prvek `<code>…</code>` nahradí mezerou a vrátí zbylý text. Nic nečte ani nezapisuje. Používá ji `chybyTextuStranky` (pravidla tykání a nedoplněného textu se v převzaté dokumentaci nehledají v ukázkách kódu), kontrola formuláře odběru v náhledu u stránek `dokumentace/…`, kontrola zbylého zápisu kotvy a `scripts/dokumentace-kontrola.mjs`. Regulární výraz neřeší vnořené ani neuzavřené značky.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [rozsah staršího ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="novy-symbol-kontrola-dist-odentit"></a>
### Nový symbol mimo zmrazený inventář: `odEntit`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:104`

```javascript
const odEntit = (s) =>
```

Převede v adrese nebo textu odkazu entity `&amp;`, `&#x2F;` / `&#47;`, `&quot;` a `&#39;` zpět na znaky, aby pravidla sestavených souborů posuzovala skutečnou adresu. Jiné entity nemění. Volají ji `jeSestavenySoubor` a `chybyOdkazuNaSestavene`. Stejně pojmenovaná funkce v `src/dokumentace/jadro.mjs` je samostatná a převádí jinou sadu entit.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [rozsah staršího ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="novy-symbol-kontrola-dist-jesestavenysoubor"></a>
### Nový symbol mimo zmrazený inventář: `jeSestavenySoubor`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:106`

```javascript
export function jeSestavenySoubor(hodnota)
```

Rozhodne, zda adresa nebo název souboru vede na sestavený soubor (pravidlo VS-W7, ř. 106–114). Hodnotu ořízne a převede entity. Prázdná hodnota a adresa začínající jednou ze tří schválených předpon `CIZI_NASTROJE` (instalátory cizích nástrojů pro návod sestavení: runtime Microsoft Visual C++, Flutter SDK a archiv balíčků Dartu) vrátí `false`. Adresa příloh vydání, archivu zdrojů nebo úložiště příloh na GitHubu (`GITHUB_SOUBOR`) vrátí `true` i bez přípony. Jinak odřízne dotaz a kotvu, u plné adresy doménu, zkusí dekódovat procenta a porovná konec cesty bez koncových lomítek s příponami `PRIPONY_SESTAVENYCH` (24 přípon: balíčky Androidu, programy hodinek, knihovny, instalátory, obrazy disků a archivy). Obrázky, skripty a domény typu „něco.so/“ tím neprojdou jako sestavené. Nic nečte ani nezapisuje.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [rozsah staršího ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="novy-symbol-kontrola-dist-chybyodkazunasestavene"></a>
### Nový symbol mimo zmrazený inventář: `chybyOdkazuNaSestavene`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:117`

```javascript
export function chybyOdkazuNaSestavene(html)
```

Vrátí pole chybových zpráv o odkazech na sestavené soubory v HTML jedné stránky (ř. 117–144). Projde každý atribut s adresou (`href`, `src`, `srcset`, `action`, `formaction`, `poster`, `data`, `cite`, `ping`, `xlink:href`, `content` a všechny `data-*`); u `srcset` posoudí každou adresu zvlášť. Potom projde text každého odkazu, který nevede na kotvu téže stránky, a hledá slova tvaru název souboru s příponou (holá přípona v textu neplatí). Nakonec odmítne atribut `download` u odkazu, který nevede na vlastní textovou verzi návodu `.txt` nebo `.csv` na tomto webu. Každou adresu posoudí `jeSestavenySoubor`. Atributy hledá regulárním výrazem jen v uvozovkách; nejde o rozbor DOM.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [rozsah staršího ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="novy-symbol-kontrola-dist-chybyadresvtextu"></a>
### Nový symbol mimo zmrazený inventář: `chybyAdresVTextu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:148`

```javascript
export function chybyAdresVTextu(text)
```

Vrátí chybové zprávy o webových adresách `http(s)://…` v prostém textu, které vedou na sestavený soubor (ř. 148–155). Holé názvy souborů a cesty na serveru bez schématu neposuzuje. Z konce adresy odřízne interpunkci. Volá ji `zkontroluj` pro textové verze návodů (`.txt`).

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [rozsah staršího ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="novy-symbol-kontrola-dist-chybytextustranky"></a>
### Nový symbol mimo zmrazený inventář: `chybyTextuStranky`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/kontrola-dist.mjs:157`

```javascript
export function chybyTextuStranky(html, { dokumentace = false } = {})
```

Pravidla nad textem a značkami jedné stránky, která dřív byla přímo v `zkontroluj` (ř. 157–179). Vrátí pole zpráv bez jména souboru: nejdřív výsledky `chybyOdkazuNaSestavene`, potom tlačítko nebo odkaz začínající slovem „Stáhnout“, slepení textu s tagy `strong`, `a`, `em` a `b` (jen mimo dokumentaci) a formulace z `ZAKAZANE_FORMULACE`. S volbou `dokumentace` přeskočí šest mírnějších pravidel z `MIRNE_V_DOKUMENTACI` (sliby a nepodložená tvrzení, která v technickém textu chytala poctivé zápory) a pravidla tykání a nedoplněného textu posoudí bez ukázek kódu (`bezKodu`). Bez volby používá pro tykání text bez kopírovatelného promptu pro AI. Přísná pravidla formulací platí v obou případech. Volají ji `zkontroluj` (dokumentace = `dokumentace.html`, stránky `dokumentace/…` a `vydani/zname-problemy.html`) a `scripts/dokumentace-kontrola.mjs` před sestavením. Nejde o jazykovou ani odbornou kontrolu textu.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [rozsah staršího ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/integrace/bez-inline.mjs`

<a id="symbol-e3266be95d09e680"></a>
### `otisk`

**ID:** `SYMBOL-e3266be95d09e680` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:12`

```javascript
(text) =>
```

Vytvoří krátkou deterministickou část názvu externího skriptu či CSS třídy.

**Vstupy, výsledek, účinky a meze:** Z textu spočítá SHA-256 a vezme prvních 12 hex znaků. Nejde o manifest integrity či digitální podpis. Stejné atributy+tělo dají stejný název JS; stejný původní styl stejnou třídu. Používá prepisHtml.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-f2fbf802800af18a"></a>
### `sImportant`

**ID:** `SYMBOL-f2fbf802800af18a` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:14`

```javascript
(deklarace) =>
```

Připraví jednoduché stylové deklarace pro přesun do společného CSS.

**Vstupy, výsledek, účinky a meze:** Řetězec rozdělí na každém středníku, ořízne části, zahodí prázdné a přidá !important tam, kde jím deklarace podle koncového regexu již nekončí. Spojí pomocí středníku a mezery. Není CSS parser: středníky uvnitř řetězce/URL nejsou samostatně chráněné. Přidání important samo neprokazuje obecně totožnou kaskádu proti původnímu inline stylu. Volá stylový callback prepisHtml.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-0d456c69eeee7054"></a>
### `sImportant.callback#1`

**ID:** `SYMBOL-0d456c69eeee7054` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:15`

```javascript
(d) =>
```

Ořízne jednu část stylu rozděleného středníkem.

**Vstupy, výsledek, účinky a meze:** Parametr d vrací d.trim(); následný filter(Boolean) vyřadí prázdné položky. Událost WEB2-INLINE-TRIM-DECLARATION neparsuje hodnoty ani syntaxi CSS.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-5a0c26ed21b21c54"></a>
### `sImportant.callback#2`

**ID:** `SYMBOL-5a0c26ed21b21c54` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:16`

```javascript
(d) => (
```

Zachová nebo přidá important k jedné stylové části.

**Vstupy, výsledek, účinky a meze:** Parametr d ponechá, končí-li !important bez ohledu na velikost písmen; jinak připojí mezeru a !important. Událost WEB2-INLINE-MARK-IMPORTANT. Vstup už ořízl předchozí map; další prioritu/validitu deklarace neřeší.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-cf37603cdd57897f"></a>
### `prepisHtml`

**ID:** `SYMBOL-cf37603cdd57897f` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:19`

```javascript
function prepisHtml(html, skripty, styly)
```

Přepíše vymezené inline skripty a styly na odkazy do společných souborů.

**Vstupy, výsledek, účinky a meze:** Vstupy HTML řetězec a dvě mutovatelné Map skripty/styly. Přes regex přesune neprázdné script bez rozpoznaného src a mimo application/json či ld+json do /_astro/inline-hash.js, těla ukládá do mapy. Style atribut v rozpoznaném dvojitě uvozeném tvaru nahradí třídou gbs-hash, rozkóduje &quot; a uloží simple important deklarace. Existující class rozšíří; při stylu a chybějícím odkazu CSS jej vloží před přesné `</head>`. Na revizi webu `8d61f7d` navíc po přesunu skriptů v prvním elementu `html` přepíše hodnotu `data-theme` z `dark` na `light`, protože web tmavý režim nemá a stránky Starlight mají být světlé i bez JavaScriptu. Vrátí nový text, mapy zůstávají vedlejším účinkem pro celý build. Zápis atributů, velikost písmen a HTML regex omezují vstupní tvar. Zachování pořadí/atributů není důkaz obecně stejných účinků JS/CSS; relativní module importy a kaskáda mají vlastní pravidla. Volá build hook a čisté testy.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-089343c8593ce01a"></a>
### `prepisHtml.callback#1`

**ID:** `SYMBOL-089343c8593ce01a` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:20`

```javascript
(cely, atributy, telo) =>
```

Zpracuje jeden script blok při přesunu inline kódu.

**Vstupy, výsledek, účinky a meze:** Vstupy cely,atributy,telo z replace. Ponechá rozpoznané src, prázdné tělo a JSON data; jinak hash atributy+telo určí jméno, mapa ukládá nezměněné tělo a výstup zachová atributový text s přidaným src. Událost WEB2-INLINE-EXTERNALIZE-SCRIPT. Soubory s totožnými vstupy se deduplikují v Map, neprovádí se optimalizace či přepis importů uvnitř kódu.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-002d4fe64d58159d"></a>
### `prepisHtml.callback#2`

**ID:** `SYMBOL-002d4fe64d58159d` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:31`

```javascript
(cely, tag, pred, styl, po) =>
```

Nahradí jeden rozpoznaný atribut style vytvořenou CSS třídou.

**Vstupy, výsledek, účinky a meze:** Parametry cely,tag,pred,styl,po zachycují tag a atributy před/za style. Nastaví maStyl=true, třídu odvodí z původního stylu a uloží deklarace po rozkódování &quot; a sImportant. Slepí ostatní atributy; rozšíří existující class nebo přidá novou. Událost WEB2-INLINE-EXTERNALIZE-STYLE. Samotný callback do souboru nezapisuje.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-968a0455889a769d"></a>
### `prepisHtml.callback#2.callback#1`

**ID:** `SYMBOL-968a0455889a769d` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:36`

```javascript
(_, c) =>
```

Přidá vygenerovanou třídu k již existujícímu class atributu.

**Vstupy, výsledek, účinky a meze:** První argument je celá shoda, c jsou původní třídy; vrací class s c a novou trida. Událost WEB2-INLINE-APPEND-CLASS zachovává původní obsah a přidává jednu mezeru.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-6d56c771f258f23b"></a>
### `bezInline`

**ID:** `SYMBOL-6d56c771f258f23b` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:46`

```javascript
function bezInline()
```

Vytvoří integrační objekt Astro s dokončovacím hookem.

**Vstupy, výsledek, účinky a meze:** Bez vstupu vrací jméno glucobite-bez-inline a hooks astro:build:done. Továrna sama nic nečte ani nepřepisuje. Astro konfigurace ji přidává za Starlight; skutečný průběh sestavení je samostatná integrace. Dokumentační test zavolal původní hook přímo pouze pro malý umělý dist.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-fddaa88b1dea25fc"></a>
### `bezInline.astro:build:done`

**ID:** `SYMBOL-fddaa88b1dea25fc` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:50`

```javascript
async ({ dir, logger }) =>
```

Po získání výstupního adresáře přepíše jeho HTML a zapíše odvozená aktiva.

**Vstupy, výsledek, účinky a meze:** Vstup {dir,logger}, dir je file URL. Rekurze shromáždí .html, pro každý načte text a prepisHtml naplní společné mapy; změněný text zapíše zpět a zvýší čítač. Vytvoří _astro, vypíše všechny JS mapy a při neprázdných stylech společný inline-styly.css. Zaloguje počty změněných stránek a map. Nemá rollback, mazání starých nepoužitých aktiv ani obecný catch. Mapy vlastní právě tento hook, ne mezi různými buildy. V dokumentační zkoušce všechny zápisy směřovaly do nového dist uvnitř přidělené složky; skutečný web2/dist se neměnil.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-fbd2472d752ce7c8"></a>
### `bezInline.astro:build:done.projdi`

**ID:** `SYMBOL-fbd2472d752ce7c8` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:55`

```javascript
async (slozka) =>
```

Najde HTML výstupy pro hromadný přepis.

**Vstupy, výsledek, účinky a meze:** Slozka se čte přes Dirent, adresáře projde rekurzivně a ostatní jména s přesnou .html příponou přidá do html jako plné cesty. Nepřepisuje obsah a neověřuje obecně symlink containment. Hook očekává svůj důvěryhodný sestavovací výstup. Událost WEB2-INLINE-COLLECT-HTML; chyby čtení se propagují.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="symbol-5a33e3bab9727d77"></a>
### `bezInline.astro:build:done.callback#1`

**ID:** `SYMBOL-5a33e3bab9727d77` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bez-inline.mjs:75`

```javascript
([t, d]) =>
```

Vytvoří jedno pravidlo společného stylového souboru.

**Vstupy, výsledek, účinky a meze:** Z dvojice [t,d] mapy vrací .t{d}; vnější join přidá konce řádků a hook CSS zapíše. Událost WEB2-INLINE-EMIT-CSS-RULE nepřidává další escaping či CSS validaci.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

## Modul `Web-GlucoBite/web2/scripts/sestav.mjs`

<a id="symbol-4b5476295f36413c"></a>
### `main.sestav`

**ID:** `SYMBOL-4b5476295f36413c` · **Umístění:** `Web-GlucoBite/web2/scripts/sestav.mjs:22`

```javascript
module(argv[2], process.env, platform): npx astro build → node kontrola-dist
```

Provede sestavení a následnou kontrolu v jednom výslovném režimu.

**Vstupy, výsledek, účinky a meze:** Logická jednotka hlavního těla, bez vlastní pojmenované funkce. Na revizi webu `8d61f7d` je tělo v bloku přímého spuštění (ř. 22–39), takže import modulu (například v testu) nic nespustí. První argument procesu je režim, defaultnahled; jen nahled/produkce projdou, jiné vypíšou chybu a exit2 před dětmi. V režimu produkce se nejdřív volá [`chybaVetve`](#novy-symbol-sestav-chybavetve); její zpráva se vypíše a proces skončí kódem 2. Vytvoří kopii prostředí s WEB2_REZIM a v pořadí spustí npx astro build, potom node scripts/kontrola-dist.mjs, se zděděným stdio a cwd. Na Windows používá shell=true. Každý nenulový status ukončí proces tímto číslem, chybějící status kódem 1; druhý krok se nespustí po chybě prvního. Běžné dokončení obou vede k implicitnímu0. Žádný deploy ani Git tu není. Ve zkoušce byl celý původní modul vykonán s RAM náhradami spawnSync a process, skutečné děti se nespouštěly (pojistka větve tehdy neexistovala).

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

Konstanta `VETEV_PRODUKCE` (ř. 12) má hodnotu `www`: veřejný web se staví jen z této větve, kterou posouvá na tag webu `web-sestava-X.Y.Z` příkaz `web.ps1 www`.

<a id="novy-symbol-sestav-chybavetve"></a>
### Nový symbol mimo zmrazený inventář: `chybaVetve`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/sestav.mjs:13`

```javascript
export function chybaVetve(env = process.env)
```

Pojistka VS-W1 pro produkční sestavení (ř. 13–20). Přijme objekt prostředí, výchozí `process.env`. Mimo Cloudflare (chybí `WORKERS_CI`, `WORKERS_CI_BRANCH`, `CF_PAGES` i `CF_PAGES_BRANCH`) vrátí `null`, takže lokálně a v CI nic neblokuje. Na Cloudflare vezme jméno větve z `WORKERS_CI_BRANCH`, jinak z `CF_PAGES_BRANCH`. Bez jména větve vrátí zprávu, že produkci nestaví; jiná větev než `VETEV_PRODUKCE` (`www`) vrátí zprávu s odkazem na manuál vydání; větev `www` vrátí `null`. Nic nespouští ani nezapisuje. Volá ji blok přímého spuštění jen v režimu `produkce`; neprázdná zpráva ukončí proces kódem 2 ještě před `astro build`. Skutečné proměnné Cloudflare se při dokumentaci neověřovaly.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Soubor má 61 řádků. Přibyla konstanta `KONFIGURACE_PRODUKCE` (ř. 26, cesta k `wrangler.produkce.jsonc`) a funkce `chybaD1(text)` (ř. 30). Funkce přečte text konfigurace jako JSONC (komentáře jen na samostatných řádcích) a vrátí zprávu, když soubor nejde přečíst, když v `d1_databases` chybí databáze s vazbou `FORUM`, nebo když její `database_id` nemá tvar UUID; jinak vrátí `null`. Blok přímého spuštění ji v režimu `produkce` volá po `chybaVetve`. Na Cloudflare (`WORKERS_CI`, `WORKERS_CI_BRANCH`, `CF_PAGES` nebo `CF_PAGES_BRANCH`) zprávu vypíše a skončí kódem 2 před `astro build`; mimo Cloudflare ji vypíše jako varování a sestavení pokračuje. Produkční konfigurace na této revizi má databázi `FORUM` s ID ve tvaru UUID, stejnou jako náhled. Komentář nad funkcí ale dál mluví o vlastní databázi produkce. Nic se nespouštělo.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md).

## Modul `Web-GlucoBite/web2/src/pages/robots.txt.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `3e3e16234089119067155921c69bf50948fbbd2336d3f463caed93d5d7750e1b`, 10 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-832c3d773a2c51b4"></a>
### `GET`

**ID:** `SYMBOL-832c3d773a2c51b4` · **Umístění:** `Web-GlucoBite/web2/src/pages/robots.txt.ts:4`

```typescript
() =>
```

Vytvoří statickou odpověď robots podle režimu sestavení.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací Response 200 s text/plain UTF-8. PRODUKCE=true dává Allow:/ a hlavní sitemap-index URL, jinak Disallow:/. Neověřuje JWT ani doručení sitemap; náhledový Worker má zámek před všemi cestami včetně robots. Původní handler byl vykonán s oběma explicitními hodnotami režimu po odstranění typů.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

## Modul `Web-GlucoBite/web2/astro.config.mjs`

Na revizi webu `8d61f7d` konfigurace skládá jednu skupinu bočního menu „Návody“: hlavní cestu, sbalené podskupiny serveru a kapitol aplikace a sbalené méně používané skupiny; „Jak aplikace počítá“ je sbalená. Na revizi `0930da5` (25. 11. 2026) je šest návodů údržby serveru (`kontrola-serveru`, `vypadek-a-restart`, `aktualizace`, `udrzba`, `bezpecnost` a `stehovani` ve složce `navody/server`, pole `SERVER_UDRZBA`) mimo podskupinu „Krok 1 podrobně: vlastní server“, kde tvořily skupinu „Až server běží: údržba“. Mají vlastní sbalenou skupinu „Server běží: kontrola a údržba“ mezi „Když už GlucoBite máte“ a „Další“. Na revizi `acd4e90` (1. 12. 2026) začíná skupina „Pomůže na cestě“ návodem `navody/predani` (Nastavuji GlucoBite někomu blízkému). Mimo produkci načte převzatou dokumentaci (`nactiSadu` a `polozkyMenu` z `src/dokumentace/jadro.mjs`) a vloží ji jako podskupinu „Dokumentace“ pod „Pro vývojáře“; v produkci dokumentace nevzniká. Na revizi `9a19500` (ř. 76) o tom rozhoduje `dokumentaceVeVystupu` ze `src/zverejneni.mjs`; se zapnutým přepínačem se dokumentace načte a vloží do menu i v produkci. Přibyly komponenty `PageFrame` a `Sidebar`, styl `dokumentace.css` a integrace `dokumentacePrilohy` na konci pole integrací. Pomocné funkce menu popisují karty bez ID níže.

<a id="symbol-4f24e008ce8c2333"></a>
### `filter`

**ID:** `SYMBOL-4f24e008ce8c2333` · **Umístění:** `Web-GlucoBite/web2/astro.config.mjs:90`

```javascript
(stranka) =>
```

Vynechá pět technických konců adres z produkční sitemap.

**Vstupy, výsledek, účinky a meze:** Vstup stranka je URL řetězec od sitemap integrace. Vrací zápor regexu končícího /potvrzeno,/odhlaseno,/hledat,/404 nebo /forum-sablona. Nečte HTML noindex, nepřidává autentizaci a neodstraňuje obecně query či přípony. Callback je předán jen v produkční konfiguraci. Původní výraz byl vykonán na zaznamenaných integračních volbách; skutečný sitemap build se neprováděl.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-build-20261023).

<a id="novy-symbol-astro-config-souboryve"></a>
### Nový symbol mimo zmrazený inventář: `souboryVe`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/astro.config.mjs:23`

```javascript
const souboryVe = (slozka) =>
```

Synchronně přečte složku `src/content/docs/<slozka>` a vrátí adresy jejích stránek Markdown pro boční menu: `index.md` jako jméno složky, ostatní soubory `.md` jako `<slozka>/<jméno bez přípony>` (ř. 23–24). Podsložky ani jiné přípony nebere. Chyba čtení zastaví načtení konfigurace. Plní `NAVODY_VSE` (bez stránek v `MIMO_MENU`, dnes `navody/sestaveni`) a na revizi `8d61f7d` `SERVER_VSE`. Na revizi `0930da5` plní `SERVER_VSE_CELY`; `SERVER_VSE` z něj vznikne vynecháním stránek `SERVER_UDRZBA`.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md).

<a id="novy-symbol-astro-config-skupina"></a>
### Nový symbol mimo zmrazený inventář: `skupina`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/astro.config.mjs:30`

```javascript
const skupina = (label, slugy, vse) =>
```

Vytvoří skupinu bočního menu `{ label, items }` z pevného pořadí adres; adresy, které ve `vse` nejsou (soubor neexistuje nebo je mimo menu), vynechá. Nic nečte ani nezapisuje.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md).

<a id="novy-symbol-astro-config-doplnzbytek"></a>
### Nový symbol mimo zmrazený inventář: `doplnZbytek`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/astro.config.mjs:31`

```javascript
const doplnZbytek = (vse, skupiny) =>
```

Adresy z `vse`, které nejsou v žádné skupině (porovnává řetězec i pole `slug` položky), seřadí podle abecedy a přidá do poslední skupiny, aby žádná stránka z menu nezmizela; potom vrátí jen neprázdné skupiny (ř. 31–35). Mění pole `items` poslední předané skupiny. Sestavuje `SERVER_SKUPINY` a `NAVODY_SKUPINY`.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md).

<a id="novy-symbol-astro-config-vlozza"></a>
### Nový symbol mimo zmrazený inventář: `vlozZa`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/astro.config.mjs:65`

```javascript
const vlozZa = (skupiny, za, nova) =>
```

Vloží novou skupinu hned za skupinu s popiskem `za` (metodou `splice`, mění pole na místě). Když popisek neexistuje, `findIndex` vrátí −1 a skupina se vloží na začátek. Vkládá za „Hlavní cesta: kroky 1–5“ sbalenou skupinu „Krok 1 podrobně: vlastní server“ se `SERVER_SKUPINY` a za „Pomůže na cestě“ sbalenou skupinu „Návod k aplikaci po kapitolách“ s automatickým obsahem složky `navody/aplikace`.

**Souvislosti:** [Role, pořadí a meze](../../technika/web2-sestaveni.md).
