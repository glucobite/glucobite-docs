# Reference převzetí dokumentace do nového webu

[Reference](../README.md) · [Mechanismus](../../technika/web-prevzeti-dokumentace.md)

Celých 11 vlastních definic modulu má výklad podle přesné AST inventury. Devět definic bylo vykonáno v původním modulu s RAM souborovým systémem a Git recorderem; dvě CLI funkce jsou ověřené čtením. Sada32RAM kontrol zůstává zachovaná. Doplněné původní testy a omezené nativní Git případy pracovaly pouze nad umělými soubory uvnitř dokumentace, nikoli skutečným webem. [Současný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-prevzeti-20261023).

## Modul `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs`

**Dokumentovaný stav:** kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026). Modul od 16. 11. 2026 zná druhou, nezávislou sadu převzetí: `--sada dokumentace` přebírá celou dokumentaci z exportu pro GitHub podle `prevzeti-dokumentace.json` do manifestu `prevzato-dokumentace.json`; bez sady platí dál převzetí z repa aplikace. Sady si navzájem nemažou soubory. Nové soubory sady dokumentace (kontrola před sestavením, vykreslení na webu, Známé problémy a přílohy) popisují oddíly za tímto modulem; karty bez ID popisují nové symboly mimo zmrazený inventář. Nic z webu se nespouštělo.

<a id="symbol-1a031c9580da163f"></a>
### `sha`

**ID:** `SYMBOL-1a031c9580da163f` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:21`

```javascript
const sha = (buf) =>
```

Vypočte SHA-256 přesných převzatých bajtů.

**Vstupy, výsledek, účinky a meze:** Buffer předá createHash('sha256').update(buf).digest('hex'). Výsledkem je hexadecimální otisk pro manifest a pozdější porovnání; funkce sama soubor nečte ani neověřuje identitu vydavatele. Původní tělo vykonané v VM se skutečným Node crypto.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-dc5fe2d1fa118723"></a>
### `git`

**ID:** `SYMBOL-dc5fe2d1fa118723` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:22`

```javascript
const git = (repo, ...arg) =>
```

Provede synchronní čtecí Git dotaz do zvoleného zdrojového repozitáře.

**Vstupy, výsledek, účinky a meze:** Předává execFileSync('git',['-C',repo,'-c','gc.auto=0',...arg],{maxBuffer:64*1024*1024}); nevyužívá shell a volbou `gc.auto=0` vypíná automatický úklid repozitáře. Vrací Buffer, výjimky předává. Volající používá rev-parse, ls-tree a show. Síť, vytvoření tagu ani zápis do repozitáře zde nejsou. Dřívější 32 kontrol má výslovný RAM recorder; doplňkové nativní Git případy běží jen v umělém repozitáři pod přidělenou dokumentací.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-bd5b830c7bc1f79e"></a>
### `prevzit`

**ID:** `SYMBOL-bd5b830c7bc1f79e` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:30`

```javascript
async function prevzit({ tag, repo, web, sada })
```

Převezme povolené soubory určené Git revize a zapíše nový webový manifest.

**Vstupy, výsledek, účinky a meze:** Jména souboru pravidel a manifestu určí [`souborySady`](#novy-symbol-prevzit-dokumentaci-souborysady): bez sady `prevzeti.json` a `prevzato.json`, se sadou `prevzeti-<sada>.json` a `prevzato-<sada>.json` (neplatné jméno sady vyhodí chybu). Vyžaduje neprázdný tag s povolenými znaky, načte a parsuje soubor pravidel a rev-parse ověří commit. Když volající nezadá `repo`, vezme zdrojové repo z pole `repo` pravidel, jinak `../..` od složky webu. Argument může být i větev, jméno refs/tags ani podpis se nevynucuje. Potom načte starý manifest, při chybě jej bere jako null, a odstraní všechny jím vyjmenované cíle. Teprve následně projde mapování povolených cest, ls-tree seznam a zakázané části/sufixy. Cíl sestaví z mapování, odmítne substring '..', přečte git show konkrétního commitu, vytvoří adresář a zapíše bytes. Otisk týchž bytes přidá do mapy; po neprázdném výběru zapíše tag,commit,UTCdatum,soubory do manifestu sady. Sady se navzájem nemažou: staré cíle bere jen z manifestu téže sady. Žádný vybraný soubor znamená výjimku až po mazání starých kopií. Kroky nejsou transakční, původní manifest může zůstat při částečném novém obsahu. Staré mazací cesty se neořezávají do kořene web. Žádný obsahový ani odborný přezkum textů se tu neprovádí.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-1bfbaaa3dc02e6c4"></a>
### `prevzit.@catch:1`

**ID:** `SYMBOL-1bfbaaa3dc02e6c4` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:40`

```javascript
() =>
```

Nahradí nečitelný předchozí manifest prázdnou informací.

**Vstupy, výsledek, účinky a meze:** Catch čtení/JSON.parse starého manifestu zvolené sady vrací null. Převzetí pokračuje bez mazání dříve evidovaných cest; staré nezaznamenané kopie proto mohou zůstat. Callback neukazuje chybu a nepotvrzuje, že předchozí výstup byl čistý.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-67d2d0a1851336bd"></a>
### `prevzit.@some:1`

**ID:** `SYMBOL-67d2d0a1851336bd` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:47`

```javascript
(z) =>
```

Zkontroluje jednu zakázanou položku proti komponentám zdrojové cesty.

**Vstupy, výsledek, účinky a meze:** Pro každé z pravidla z vrací výsledek vnořeného some nad f.split('/'). Jakákoli shoda vyřadí soubor. Jde o jmennou kontrolu podle konfigurace, ne prohledání obsahu nebo metadat.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-d874e85e468746ca"></a>
### `prevzit.@some:1.@some:1`

**ID:** `SYMBOL-d874e85e468746ca` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:47`

```javascript
(cast) =>
```

Odmítne komponentu cesty přesnou nebo koncovou shodou s pravidlem.

**Vstupy, výsledek, účinky a meze:** cast===z nebo cast.endsWith(z), rozlišuje velikost písmen. Například .key zachytí i název s tímto sufixem; pravidlo tester neznamená obecné rozpoznání libovolné soukromé složky. Povolena je i jiná přípona souboru, pokud ji seznam zvlášť nezakáže.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-4567d466f0f4e15e"></a>
### `overPrevzeti`

**ID:** `SYMBOL-4567d466f0f4e15e` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:64`

```javascript
async function overPrevzeti(web, sada)
```

Porovná existující převzaté soubory s uloženým webovým manifestem.

**Vstupy, výsledek, účinky a meze:** Manifest určí podle sady `souborySady`. Nečitelný nebo chybějící manifest vrací [] bez chyby. U čitelného ověří pravdivý tag a commit tvaru 40malýchhexznaků (hláška uvádí jméno manifestu), potom pro každou položku mapy načte cíl a porovná SHA. Chybějící soubor i rozdíl vrátí v seznamu českých hlášek. Prázdná mapa soubory je přípustná. Nekontroluje Git, podpis, pravost tagu, nevyjmenované soubory ani souhlas se zveřejněním. Současná změna bytes a otisku proto může projít. Vrací seznam, sama neukončuje build proces.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-5b42e09504190e81"></a>
### `overPrevzeti.@catch:1`

**ID:** `SYMBOL-5b42e09504190e81` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:66`

```javascript
() =>
```

Považuje chybějící či vadný manifest za nepřítomné převzetí.

**Vstupy, výsledek, účinky a meze:** Vrátí null a nadřazený helper následně []. Tato větev umožňuje náhled bez převzatého veřejného balíku; sama není vynucením povinného manifestu pro produkci.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-6d600dc2c92b6dc1"></a>
### `overPrevzeti.@catch:2`

**ID:** `SYMBOL-6d600dc2c92b6dc1` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:71`

```javascript
() =>
```

Převede chybu čtení konkrétního cíle na hlášku o chybějícím souboru.

**Vstupy, výsledek, účinky a meze:** Jakýkoli readFile error vrací null; výpis nerozliší skutečnou neexistenci od odepřeného přístupu. Nadřazená funkce přidá chybu do seznamu a pokračuje dalšími cíli.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-733ccb254db319d0"></a>
### `volba`

**ID:** `SYMBOL-733ccb254db319d0` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:80`

```javascript
const volba = (jmeno, vychozi) =>
```

Vybere hodnotu jednoho CLI přepínače nebo výchozí cestu.

**Vstupy, výsledek, účinky a meze:** Uzávěr zachytí arg=process.argv.slice(2). indexOf(jmeno) najde první výskyt; při nalezení vrátí bez kontroly následující argument, jinak vychozi. Závěrečný přepínač bez hodnoty proto může vrátit undefined. Na revizi webu `8d61f7d` CLI čte i `--sada`; výchozí `--repo` `../..` platí jen bez sady (se sadou rozhodne pole `repo` pravidel). CLI pak cesty zpracuje path.resolve uvnitř try/catch a vypíše jméno zapsaného manifestu. Tato soukromá CLI větev byla přezkoumaná čtením, ne spuštěná ve VM testech.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="symbol-402c0814aae300a0"></a>
### `@find:1`

**ID:** `SYMBOL-402c0814aae300a0` · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:81`

```javascript
(a, i) =>
```

Vybere první poziční argument CLI jako označení zdrojové revize.

**Vstupy, výsledek, účinky a meze:** Argument nesmí začínat -- a předchozí argument rovněž nesmí začínat --. Tím přeskočí hodnoty po přepínačích, neprovádí plnohodnotné parsování variant příkazové řádky. Výsledek používá přímý vstup pouze při shodě import.meta.url s cestou spouštěného souboru; knihovní import CLI nespouští. Ověřeno staticky.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md), [návrhový stav veřejného vydání](../../zmeny/priprava-verejneho-vydani.md).

<a id="novy-symbol-prevzit-dokumentaci-souborysady"></a>
### Nový symbol mimo zmrazený inventář: `souborySady`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/prevzit-dokumentaci.mjs:25`

```javascript
export const souborySady = (sada) =>
```

Vrátí jména souboru pravidel a manifestu pro sadu převzetí (ř. 25–28). Bez sady (`undefined`) původní dvojici `prevzeti.json` a `prevzato.json` (repo aplikace), se sadou `prevzeti-<sada>.json` a `prevzato-<sada>.json`. Jméno sady musí začínat malým písmenem a dál obsahovat jen malá písmena, číslice a pomlčky, jinak funkce vyhodí chybu „neplatná sada“. Prázdný řetězec není platné jméno sady a vyhodí tutéž chybu; bez sady je jen nezadaná hodnota (`undefined`). Volají ji `prevzit`, `overPrevzeti` a výpis přímého spuštění. Nic nečte ani nezapisuje.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/scripts/dokumentace-kontrola.mjs`

Nový modul (od 16. 11. 2026, revize webu `8d61f7d`, 90 řádků). Kontrola převzaté dokumentace před sestavením: každý převzatý soubor vykreslí stejně jako web (`jadro.mjs`) a pustí na něj pravidla kontroly výstupu z `kontrola-dist.mjs`. Soubor, který neprojde, se neupravuje: zapíše se s důvodem do `dokumentace-vyrazene.json`, web ho nevykreslí a odkazy na něj se změní v prostý text. Množiny `ID_STARLIGHT` (šest id šablony Starlight) a `ID_ZAKLAD` (`obsah` šablony webu) slouží kontrole duplicitních id. Přímé spuštění (ř. 65–90) bez `--zapis` porovná uložený seznam vyřazených a jeho commit se snímkem a při neshodě skončí kódem 1; s `--zapis` seznam přepočítá a zapíše. Bez manifestu `prevzato-dokumentace.json` skončí kódem 1. Nic se nespouštělo.

<a id="novy-symbol-dokumentace-kontrola-ukazka"></a>
### Nový symbol mimo zmrazený inventář: `ukazka`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/dokumentace-kontrola.mjs:23`

```javascript
function ukazka(html, popis)
```

K důvodu „zakázaná formulace“ přidá výřez textu, který pravidlo zachytilo (ř. 23–29). Z HTML odstraní značky, najde vzor `ZAKAZANE_FORMULACE`, jehož popisek končí stejně jako důvod, a vrátí důvod doplněný o asi 40 znaků před shodou a 30 za ní. Bez shody vrátí důvod beze změny. Výřez vzniká jen v paměti a ukládá se do seznamu vyřazených.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-dokumentace-kontrola-duvodyvyrazeni"></a>
### Nový symbol mimo zmrazený inventář: `duvodyVyrazeni`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/dokumentace-kontrola.mjs:32`

```javascript
export async function duvodyVyrazeni(soubor, md, mapa)
```

Vrátí pole důvodů, proč převzatý soubor nesmí na web; prázdné pole znamená v pořádku (ř. 32–51). Soubor bez adresy na webu (`cestaWebu` vrátí `null`) projde. Jinak zkontroluje zakázanou cestu výstupu (`ZAKAZANE_CESTY`), soubor vykreslí (`vykresli`; chyba vykreslení je důvod) a nad nadpisem, popisem a HTML použije `chybyTextuStranky` s volbou `dokumentace` (důvody formulací doplní `ukazka`). Dále odmítne formulář odběru nebo adresu Turnstile mimo ukázky kódu, vložený přehrávač nebo `iframe`, značku `video` a duplicitní id včetně id, která už má šablona (`ID_ZAKLAD` u Známých problémů, jinak `ID_STARLIGHT`). Nic nezapisuje.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-dokumentace-kontrola-spocitejvyrazene"></a>
### Nový symbol mimo zmrazený inventář: `spocitejVyrazene`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/scripts/dokumentace-kontrola.mjs:54`

```javascript
export async function spocitejVyrazene(sada)
```

Projde všechny stránky snímku a vrátí objekt `{ soubor: [důvody] }` jen pro soubory, které neprojdou (ř. 54–63). Mapu odkazů sestaví bez vyřazených (`sestavMapu(sada.soubory, {})`), protože pravidla textu na cíli odkazu nezávisí. Soubory čte přes `ctiSoubor` v abecedním pořadí. Sama nic nezapisuje; zápis dělá přímé spuštění s `--zapis`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/dokumentace-vyrazene.json`

Nový soubor (generovaný, od 16. 11. 2026, revize webu `8d61f7d`, 27 řádků). Seznam převzatých souborů dokumentace, které neprošly pravidly webu: zapisuje ho `node scripts/dokumentace-kontrola.mjs --zapis`, bez přepínače ho tentýž skript porovná se snímkem. Jádro (`SOUBOR_VYRAZENYCH` v `src/dokumentace/jadro.mjs`) ho čte, vyřazené soubory nemají adresu a odkazy na ně se změní v prostý text; test [`dokumentace_web_ma_neporuseny_snimek_a_aktualni_seznam_vyrazenych_2026_11_16`](web2-testy.md#novy-symbol-dokumentace-web-ma-neporuseny-snimek-a-aktualni-seznam-vyrazenych-2026-11-16) ho porovná s výpočtem. Převzaté soubory se neupravují.

<a id="novy-symbol-dokumentace-vyrazene-seznam"></a>
### Nový symbol mimo zmrazený inventář: `config.document_set_excluded`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/dokumentace-vyrazene.json:1`

```json
# config.document_set_excluded (generated list)
```

Objekt `{ popis, commit, vyrazene }`. Na revizi `8d61f7d` uvádí plný commit `23568f5` zdrojového repa exportu dokumentace a v `vyrazene` 7 souborů, každý s jedním důvodem; důvod jmenuje porušené pravidlo a obsahuje výřez textu, proto se seznam ani výřezy neopisují. Soubor nic neschvaluje a neupravuje; je výstupem kontroly převzatého snímku. Na revizi webu `9a19500` (převzetí 1. 12. 2026) uvádí commit `78417ea` a 6 vyřazených souborů.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/src/dokumentace/jadro.mjs`

Nový modul (od 16. 11. 2026, revize webu `8d61f7d`, 325 řádků). Převzatá dokumentace na webu: zdrojem je zapečetěný snímek exportu ve `web2/dokumentace/` s otisky v `prevzato-dokumentace.json`; převzaté soubory se neupravují a vše, co web potřebuje jinak než GitHub (adresa stránky, titulek, přepis relativních odkazů, obrázky, výzvy a úklid syrového HTML kvůli přísné CSP), se děje až při vykreslení. Čistý JavaScript bez Astro: používá ho stránka `src/pages/dokumentace/[...cesta].astro`, konfigurace menu, `dokumentace-kontrola.mjs`, `kontrola-dist.mjs` a testy. Konstanty: `SADA` `dokumentace`, `SLOZKA` `dokumentace/`, `PREFIX` `/dokumentace`, `ZNAME_PROBLEMY` `ZNAME-PROBLEMY.md`, `CESTA_ZNAMYCH_PROBLEMU` `/vydani/zname-problemy`, `SOUBOR_VYRAZENYCH` `dokumentace-vyrazene.json`, `PORADI_ODDILU` (11 oddílů od čtenáře k vývojáři), `VYZVY` (české nadpisy pěti výzev) a `NAZVY_SLOZEK` (názvy pěti složek bez vlastního rozcestníku). Nic se nespouštělo.

<a id="novy-symbol-jadro-cestaweb"></a>
### Nový symbol mimo zmrazený inventář: `cestaWebu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:25`

```javascript
export function cestaWebu(soubor)
```

Adresa stránky na webu pro soubor exportu (ř. 25–37). Jen soubory `.md`, jinak `null`. `README.md` dá `/dokumentace`, `ZNAME-PROBLEMY.md` `/vydani/zname-problemy`, ostatní kořenové soubory `/dokumentace/<jméno malými písmeny>`. Soubory mimo kořen a mimo `docs/` dají `null`. `docs/README.md` dá `/dokumentace/rozcestnik`, `README.md` složky adresu složky, ostatní `/dokumentace/<cesta bez přípony>`. Velikost písmen ve `docs/` nemění.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-cestaprilohy"></a>
### Nový symbol mimo zmrazený inventář: `cestaPrilohy`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:40`

```javascript
export function cestaPrilohy(soubor)
```

Adresa souboru, který není stránka (obrázek ve `docs/`), na webu: `docs/<cesta>` dá `/dokumentace/<cesta>` (ř. 40–43). Soubory `.md` a soubory mimo `docs/` dají `null`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-sestavmapu"></a>
### Nový symbol mimo zmrazený inventář: `sestavMapu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:49`

```javascript
export function sestavMapu(soubory, vyrazene = {})
```

Sestaví mapu `{ stranky, prilohy, obsahy }` (ř. 49–80). Soubory projde v abecedním pořadí a vyřazené (klíče objektu `vyrazene`) přeskočí, takže odkaz na ně se později vykreslí jako prostý text. Stránkám přiřadí `cestaWebu`, ostatním `cestaPrilohy`. Dvě stránky se stejnou adresou bez ohledu na velikost písmen vyhodí chybu. Každé složce stránky, která na webu nemá vlastní `README.md` (chybí nebo je vyřazený) a jejíž adresa není obsazená, přiřadí adresu vyrobeného obsahu složky, aby její stránky byly dosažitelné. Nic nečte ani nezapisuje.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-vsechnycesty"></a>
### Nový symbol mimo zmrazený inventář: `vsechnyCesty`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:83`

```javascript
export const vsechnyCesty = (mapa) =>
```

Vrátí pole všech adres dokumentace na webu: adresy stránek a vyrobených obsahů složek (bez příloh). Používá ho přímé spuštění `kontrola-dist.mjs`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-nactisadu"></a>
### Nový symbol mimo zmrazený inventář: `nactiSadu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:86`

```javascript
export async function nactiSadu(web2 = process.cwd())
```

Načte manifest `prevzato-dokumentace.json` a seznam vyřazených `dokumentace-vyrazene.json` ze složky web2 (ř. 86–92). Bez čitelného manifestu vrátí `null` a web se sestaví bez dokumentace. Nečitelný seznam vyřazených se bere jako prázdný. Ze souborů manifestu vezme ty pod `dokumentace/` bez této předpony a vrátí `{ web2, commit, prevzato, soubory, vyrazene, mapa }` s mapou ze `sestavMapu`. Otisky souborů tu neověřuje (to dělá `overPrevzeti` a test). Volají ji `astro.config.mjs`, `kontrola-dist.mjs`, `dokumentace-kontrola.mjs`, `dokumentacePrilohy` a `sadaJednou`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-ctisoubor"></a>
### Nový symbol mimo zmrazený inventář: `ctiSoubor`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:94`

```javascript
export const ctiSoubor = (sada, soubor) =>
```

Přečte převzatý soubor sady jako UTF-8 z `web2/dokumentace/<soubor>` a vrátí `Promise` s textem. Chyba čtení se propaguje.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-escatr"></a>
### Nový symbol mimo zmrazený inventář: `escAtr`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:96`

```javascript
const escAtr = (s) =>
```

Escapuje text do atributu nebo prostého textu HTML: znaky `&`, `"`, `<` a `>` nahradí entitami. Apostrof nemění. Používají ji `upravHtml` a `vykresliObsah`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-odentit"></a>
### Nový symbol mimo zmrazený inventář: `odEntit`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:97`

```javascript
const odEntit = (s) =>
```

Převede entity `&quot;`, `&#x27;`, `&#39;`, `&lt;`, `&gt;` a nakonec `&amp;` zpět na znaky. Používají ji `upravHtml` (adresy a data obrázků) a `naText`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-prelozodkaz"></a>
### Nový symbol mimo zmrazený inventář: `prelozOdkaz`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:107`

```javascript
export function prelozOdkaz(href, zSouboru, mapa)
```

Určí, kam vede odkaz ze souboru `zSouboru` (ř. 107–133). Prázdný odkaz, kotvu, adresu se schématem (`http`, `mailto`…) a adresu začínající `//` nechá beze změny (`null`). Jinak oddělí kotvu, odřízne dotaz, dekóduje procenta (chyba = mrtvý odkaz), cestu vyřeší relativně ke složce zdroje (nebo od kořene exportu u `/`) a cestu mimo export odmítne. Odkaz bez přípony nebo končící lomítkem zkusí i jako `README.md` složky. Nalezená stránka dá `{ href }` s adresou webu; kotvu zachová jen na téže stránce a u Známých problémů, jinak odkaz vede na začátek stránky. Příloha dá svou adresu, složka bez rozcestníku adresu vyrobeného obsahu. Ostatní dají `{ mrtvy: true }`. Nic nečte.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-upravhtml"></a>
### Nový symbol mimo zmrazený inventář: `upravHtml`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:141`

```javascript
export function upravHtml(html, zSouboru, mapa, { kotvaTitulku } = {})
```

Upraví hotové HTML jedné stránky (ř. 141–182, čistá funkce). Odstraní prvky `script`, `style`, `iframe`, `object`, `embed` a `form` i s obsahem a samostatné značky těchto prvků, `link`, `meta` a `base`; ze všech značek odstraní atributy `style` a `on…`. Obrázky se značkou Astro převede na obyčejné `img` s adresou webu, `loading="lazy"` a escapovaným popisem; obrázek bez cíle na webu nahradí textem „(Obrázek: …)“ nebo vynechá. Ostatní `img` mimo `/dokumentace/` přeloží přes `prelozOdkaz`, nepřeložitelné vynechá. Odkazy přeloží přes `prelozOdkaz`; mrtvý odkaz změní v `span` s vysvětlujícím titulkem, odkaz na kotvu odstraněného titulku nasměruje na `#_top`. Výzvy GitHubu `[!NOTE]` až `[!CAUTION]` převede na rámeček s českým nadpisem a poznámky pod čarou nadepíše česky. Regulární výrazy nejsou úplný rozbor HTML.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-natext"></a>
### Nový symbol mimo zmrazený inventář: `naText`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:184`

```javascript
const naText = (html) =>
```

Převede HTML na prostý text: značky nahradí mezerou, převede entity (`odEntit`), sloučí mezery a ořízne. Používá ji `vykresli` pro popis stránky.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-md2html"></a>
### Nový symbol mimo zmrazený inventář: `md2html`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:188`

```javascript
async function md2html(md)
```

Vykreslí Markdown na HTML stejným strojem jako zbytek webu (procesor Markdownu Sätteri z Astro) se zapnutým GFM, bez zvýrazňování kódu (to by vkládalo `style=`) a bez typografických úprav (ř. 188–194). Procesor vytvoří jednou (dynamický import) a uloží do proměnné modulu `procesor`. Vrací výsledek vykreslení s HTML a metadaty nadpisů.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-vykresli"></a>
### Nový symbol mimo zmrazený inventář: `vykresli`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:200`

```javascript
export async function vykresli(soubor, md, mapa)
```

Vykreslí jeden převzatý soubor a vrátí `{ titulek, popis, html, nadpisy }` (ř. 200–216). Titulek je text prvního nadpisu první úrovně, který z těla zmizí (zobrazí ho šablona); bez něj jméno souboru. HTML upraví `upravHtml` s kotvou titulku. Popis je text prvního odstavce; kratší než 30 znaků nahradí větou „Dokumentace GlucoBite: …“, delší než 200 znaků zkrátí na hranici slova a přidá znak výpustky. Nadpisy jsou úrovně 2 a 3 bez titulku, nadpis poznámek pod čarou dostane český text. Chyby vykreslení se propagují.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-titulekzmarkdownu"></a>
### Nový symbol mimo zmrazený inventář: `titulekZMarkdownu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:219`

```javascript
export function titulekZMarkdownu(md, nahradni)
```

Vrátí text prvního řádku `# …` bez vykreslení (pro menu, obsahy složek a drobečky): odstraní znaky `*`, `_` a zpětné apostrofy a odkazy Markdownu nahradí jejich textem. Bez nadpisu vrátí `nahradni`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-nazevslozky"></a>
### Nový symbol mimo zmrazený inventář: `nazevSlozky`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:229`

```javascript
export const nazevSlozky = (slozka) =>
```

Název složky bez vlastního rozcestníku: pět pevných názvů z `NAZVY_SLOZEK` (například „Rozcestník dokumentace“ pro `docs`), jinak „Složka“ a cesta složky bez předpony `docs/`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-vykresliobsah"></a>
### Nový symbol mimo zmrazený inventář: `vykresliObsah`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:235`

```javascript
export async function vykresliObsah(sada, slozka)
```

Vyrobí obsah složky, která na webu nemá vlastní rozcestník, ve tvaru výsledku `vykresli` (ř. 235–266). Obsahuje jen pevnou úvodní větu a seznamy odkazů: oddíly a podsložky (s vlastním `README.md` jeho titulek, jinak `nazevSlozky`) a stránky přímo ve složce s titulky z `titulekZMarkdownu`; oba seznamy seřadí česky podle titulku. Žádný vlastní text dokumentace nepřidává. Soubory čte přes `ctiSoubor`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-razeni"></a>
### Nový symbol mimo zmrazený inventář: `razeni` (uvnitř `vykresliObsah`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:252`

```javascript
(a, b) =>
```

Lokální funkce uvnitř [`vykresliObsah`](#novy-symbol-jadro-vykresliobsah) (ř. 252). Porovná dvě položky podle titulku českým řazením (`localeCompare` s `"cs"`); používá ji `seznam`. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-seznam"></a>
### Nový symbol mimo zmrazený inventář: `seznam` (uvnitř `vykresliObsah`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:253`

```javascript
(radky) =>
```

Lokální funkce uvnitř `vykresliObsah` (ř. 253). Vrátí HTML seznam `ul`: položky seřadí podle titulku (`razeni`; řadí přímo předané pole) a každou vypíše jako odkaz, adresu zakóduje `encodeURI` a escapuje, titulek escapuje. Používá se pro oddíly a podsložky i pro stránky vyrobeného obsahu složky. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-oddily"></a>
### Nový symbol mimo zmrazený inventář: `oddily`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:269`

```javascript
export async function oddily(sada)
```

Vrátí oddíly dokumentace pro boční menu: složky `docs/<oddíl>/` s vlastním `README.md` (titulek z něj) nebo s vyrobeným obsahem (název `nazevSlozky`), seřazené podle `PORADI_ODDILU`; neznámé oddíly na konci podle abecedy (ř. 269–282).

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-poradi"></a>
### Nový symbol mimo zmrazený inventář: `poradi` (uvnitř `oddily`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:280`

```javascript
(id) =>
```

Lokální funkce uvnitř [`oddily`](#novy-symbol-jadro-oddily) (ř. 280). Vrátí pozici id oddílu v `PORADI_ODDILU`; neznámý oddíl dostane délku pole, takže skončí na konci. Oddíly se řadí podle ní a při shodě podle id. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-polozkymenu"></a>
### Nový symbol mimo zmrazený inventář: `polozkyMenu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:286`

```javascript
export const polozkyMenu = (sada) =>
```

Vrátí `Promise` s položkami bočního menu „Dokumentace“; výsledek `sestavMenu` uloží pro danou sadu do `WeakMap` `menuSady`, takže se pro jednu sadu počítá jednou. Volá ji `astro.config.mjs`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-sestavmenu"></a>
### Nový symbol mimo zmrazený inventář: `sestavMenu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:287`

```javascript
async function sestavMenu(sada)
```

Sestaví horní úroveň menu dokumentace (ř. 287–298): Úvod do dokumentace, Rozcestník, Architektura (jen když stránky existují), oddíly z `oddily`, Známé problémy a Změny dokumentace (jen když jsou soubory v mapě). Každý oddíl má vlastní rozcestník, hlubší úrovně menu nemá.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-je"></a>
### Nový symbol mimo zmrazený inventář: `je` (uvnitř `sestavMenu`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:288`

```javascript
(soubor) =>
```

Lokální funkce uvnitř [`sestavMenu`](#novy-symbol-jadro-sestavmenu) (ř. 288). Vrátí `true`, když je soubor mezi stránkami mapy sady; podle ní menu přidá Úvod, Rozcestník, Architekturu, Známé problémy a Změny dokumentace. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-sadajednou"></a>
### Nový symbol mimo zmrazený inventář: `sadaJednou`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:302`

```javascript
export const sadaJednou = () =>
```

Vrátí `Promise` sady načtené jednou za sestavení (`nactiSadu` z aktuální složky procesu, uložené v proměnné `jednou`); stránky dokumentace ji sdílejí.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-jadro-drobeckydokumentace"></a>
### Nový symbol mimo zmrazený inventář: `drobeckyDokumentace`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/jadro.mjs:306`

```javascript
export async function drobeckyDokumentace(sada, soubor, titulek)
```

Vrátí drobečky stránky dokumentace jako pole `{ cesta, titulek }` (ř. 306–325): Domů, Dokumentace (kromě úvodní stránky a jen když existuje `README.md`), každá nadřazená složka pod `docs/` s vlastní stránkou nebo vyrobeným obsahem a nakonec tato stránka. Složku s vyrobeným obsahem bere jako její `README.md`. Titulky rozcestníků čte jednou a ukládá do mapy `titulky` modulu.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs`

Nový modul (od 18. 11. 2026, revize webu `8d61f7d`, 290 řádků). Přeskupí hotové HTML Známých problémů pro stránku `/vydani/zname-problemy` do očíslovaných karet s odznaky součástí a stavu, obsahem oblastí a filtrem. Převzatý soubor `ZNAME-PROBLEMY.md` ani jeho text se nemění: modul jen obaluje výstup `vykresli` a každý přidaný prvek s textem má třídu `zp-plus`, aby test mohl porovnat text před a po. Blok, který neodpovídá vzoru (nadpis třetí úrovně a seznam s tučnými štítky), zůstane beze změny těla. Konstanty: `SOUCASTI` (pět součástí s emoji a vzorem: telefon, hodinky, dohled, server, web; pořadí je přednost), `STAVY` (emoji stavů prověřujeme, opraveno, zčásti opraveno), `STITKY` (čtyři štítky řádků karty), `VERZE` a `NAZEV_VERZE` (rozpoznání verzí v textu „Týká se“), `NAZVY_SOUCASTI` a `NAZVY_STAVU` (popisky filtru). Čistá funkce bez Astro a bez JavaScriptu v prohlížeči; filtr odkrývá klientský skript. Nic se nespouštělo.

<a id="novy-symbol-zname-problemy-escatr"></a>
### Nový symbol mimo zmrazený inventář: `escAtr`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:10`

```javascript
const escAtr = (s) =>
```

Escapuje znaky `&`, `"`, `<` a `>` pro atributy přidaných prvků. Samostatná kopie stejnojmenné funkce `jadro.mjs`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-bezznacek"></a>
### Nový symbol mimo zmrazený inventář: `bezZnacek`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:11`

```javascript
const bezZnacek = (html) =>
```

Odstraní značky HTML, sloučí mezery a ořízne text. Entity nepřevádí.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-soucast"></a>
### Nový symbol mimo zmrazený inventář: `soucast`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:23`

```javascript
export const soucast = (text) =>
```

Vrátí první součást ze `SOUCASTI`, jejíž vzor v textu najde, jinak `null`. Pořadí `SOUCASTI` určuje přednost, když text zmíní víc součástí.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-druhstavu"></a>
### Nový symbol mimo zmrazený inventář: `druhStavu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:32`

```javascript
export function druhStavu(text)
```

Určí druh stavu podle začátku textu malými písmeny (ř. 32–38): „prověřujeme…“ dá `proveruje`, „opraveno…“ `opraveno`, jiný text obsahující „oprav“ `castecne`, jinak `jiny`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-mnozne"></a>
### Nový symbol mimo zmrazený inventář: `mnozne`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:42`

```javascript
export const mnozne = (n) =>
```

Vrátí počet s tvarem slova: „1 problém“, „2 až 4 problémy“, jinak „problémů“.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-oblastislovy"></a>
### Nový symbol mimo zmrazený inventář: `oblastiSlovy`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:43`

```javascript
const oblastiSlovy = (n) =>
```

Vrátí počet oblastí v šestém pádě: „1 oblasti“, jinak „N oblastech“ (pro větu „… v N oblastech“).

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-plus"></a>
### Nový symbol mimo zmrazený inventář: `plus`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:45`

```javascript
const plus = (trida, text, tag = "span", atributy = "") =>
```

Vytvoří přidaný prvek s třídou `zp-plus` a zadanou třídou, textem a atributy. Text ani atributy neescapuje; volající předávají vlastní bezpečné hodnoty.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-emoji"></a>
### Nový symbol mimo zmrazený inventář: `emoji`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:46`

```javascript
const emoji = (znak) =>
```

Vytvoří přidaný prvek s emoji a `aria-hidden="true"` (čtečky ho přeskočí); prázdný znak dá prázdný řetězec.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-konecprvku"></a>
### Nový symbol mimo zmrazený inventář: `konecPrvku`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:49`

```javascript
function konecPrvku(html, od, tag)
```

Vrátí index za uzavírací značkou prvku `tag`, který začíná na pozici `od`; počítá vnoření stejné značky (ř. 49–59). Nevyvážené značky dají −1.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-polozky"></a>
### Nový symbol mimo zmrazený inventář: `polozky`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:62`

```javascript
function polozky(vnitrek)
```

Rozdělí vnitřek seznamu `ul` na vnitřky položek `li` první úrovně (ř. 62–75). Mezery mezi položkami přeskočí. Cokoli jiného než samé položky `li` nebo nevyvážená položka dá `null`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-segmenty"></a>
### Nový symbol mimo zmrazený inventář: `segmenty`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:78`

```javascript
function segmenty(html)
```

Rozdělí text na segmenty `{ text, oddelovac }` podle čárky s mezerou mimo značky a závorky (ř. 78–99). Čárka bez mezery (desetinné číslo) oddělovačem není. Poslední segment má prázdný oddělovač.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-verzevtextu"></a>
### Nový symbol mimo zmrazený inventář: `verzeVTextu`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:105`

```javascript
export function verzeVTextu(text)
```

Vrátí bez opakování verze zmíněné v textu ve tvaru název součásti a verze `X.Y.Z` (případně s `+N`) pro APK, server, dohled, widget a ciferník; název součásti sjednotí (ř. 105–107). Slouží jen filtru, text se nemění.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-tykase"></a>
### Nový symbol mimo zmrazený inventář: `tykaSe`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:109`

```javascript
function tykaSe(html)
```

Zpracuje obsah řádku „Týká se“ (ř. 109–124). Vždy vrátí verze z `verzeVTextu`. Blokový obsah (seznam, odstavec, tabulka, citace, kód, `div`) nebo prázdný segment nechá beze změny. Jinak každý segment obalí odznakem součásti s emoji (`soucast`); čárky a závěrečná tečka zůstanou v textu v samostatném prvku. Vrátí `{ html, soucasti, verze }`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-stav"></a>
### Nový symbol mimo zmrazený inventář: `stav`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:126`

```javascript
function stav(html)
```

Zpracuje obsah řádku „Stav“: blokový obsah vrátí beze změny s druhem `jiny`, jinak určí druh (`druhStavu`) a obalí text odznakem stavu s emoji (ř. 126–130).

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-karta"></a>
### Nový symbol mimo zmrazený inventář: `karta`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:133`

```javascript
function karta(kus, cislo, oblast)
```

Vytvoří jednu kartu problému z nadpisu třetí úrovně a jeho těla (ř. 133–172). Přidá kotvu `problem-<číslo>` a odkaz s číslem. Když tělo začíná seznamem, jehož každá položka má tučný štítek s dvojtečkou, převede ho na řádky karty (štítky „Týká se“ a „Stav“ zpracuje `tykaSe` a `stav`) a obsah za seznamem vrátí jako zbytek. Jinak tělo ponechá beze změny a za kartu přesune vše od prvního oddělovače `hr`. Karta nese atributy oblasti, součástí, verzí a stavu pro filtr a střídá třídu liché a sudé karty. Vrátí `{ html, zbytek, druh, soucasti, verze }`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-uvod"></a>
### Nový symbol mimo zmrazený inventář: `uvod`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:175`

```javascript
function uvod(html)
```

Upraví úvod stránky před první oblastí (ř. 175–205): řádek rozcestníkových odkazů nahoře dostane vlastní třídu, tabulku se dvěma sloupci převede na tabulku verzí s rolemi pro přístupnost a emoji součásti v první buňce, odstavec „Stav k …“ s tabulkou sbalí do rozbalovacího bloku „Kdy byl seznam naposledy zkontrolován“ (text zůstává) a v legendě stavů obalí rozpoznané stavy stejnými odznaky jako karty. Celek obalí prvkem `zp-uvod`.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-filtr"></a>
### Nový symbol mimo zmrazený inventář: `filtr`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:213`

```javascript
function filtr(karty, oblasti)
```

Vytvoří skrytý blok filtru s tlačítky ve skupinách Čeho se týká, Verze, Oblast a Stav, s počty karet a stavovým řádkem „Zobrazeno N z N“ (ř. 213–238). Blok má atribut `hidden`; odkryje ho klientský skript, bez JavaScriptu je vidět celý seznam. V jedné skupině platí „nebo“, mezi skupinami „a zároveň“ (vyhodnocuje klientský skript).

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-pocty"></a>
### Nový symbol mimo zmrazený inventář: `pocty` (uvnitř `filtr`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:214–218`

```javascript
(klic) =>
```

Lokální funkce uvnitř [`filtr`](#novy-symbol-zname-problemy-filtr) (ř. 214–218). Pro zadaný klíč karty (`soucasti`, `verze` nebo `druh`) vrátí `Map` hodnota → počet karet; pole hodnot rozloží a prázdné hodnoty přeskočí. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-tlacitko"></a>
### Nový symbol mimo zmrazený inventář: `tlacitko` (uvnitř `filtr`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:219–220`

```javascript
(skupina, hodnota, popis, n) =>
```

Lokální funkce uvnitř `filtr` (ř. 219–220). Vrátí HTML tlačítka volby filtru s datovými atributy skupiny a hodnoty, `aria-pressed="false"`, popisem a počtem. Hodnotu escapuje, popis vkládá tak, jak ho volající připraví. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-skupina"></a>
### Nový symbol mimo zmrazený inventář: `skupina` (uvnitř `filtr`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:221`

```javascript
(nadpis, obsah) =>
```

Lokální funkce uvnitř `filtr` (ř. 221). Vrátí HTML skupiny voleb s rolí `group`, escapovaným popiskem pro čtečky, viditelným nadpisem a předanými tlačítky. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-emojiverze"></a>
### Nový symbol mimo zmrazený inventář: `emojiVerze` (uvnitř `filtr`)

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:225`

```javascript
(v) =>
```

Lokální funkce uvnitř `filtr` (ř. 225). Vrátí emoji součásti, kterou `soucast` rozpozná v textu verze, jinak prázdný řetězec; doplňuje popisky voleb skupiny Verze. Nová lokální definice mimo zmrazený inventář, nespouštěla se.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

<a id="novy-symbol-zname-problemy-preskupznameproblemy"></a>
### Nový symbol mimo zmrazený inventář: `preskupZnameProblemy`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/dokumentace/zname-problemy.mjs:244`

```javascript
export function preskupZnameProblemy(html)
```

Přeskupí vykreslené HTML Známých problémů a vrátí `{ html, pocet, oblasti }` (ř. 244–290). Bez nadpisu druhé úrovně nebo bez jakéhokoli nadpisu třetí úrovně vrátí HTML beze změny s nulovým počtem. Jinak rozdělí stránku na oblasti podle nadpisů druhé úrovně, v každé oblasti vytvoří karty (`karta`) s průběžným číslováním a počtem problémů, obsah mezi kartami zachová jako poznámky a závěr od posledního oddělovače `hr` přesune na konec. Před oblasti vloží upravený úvod (`uvod`), obsah oblastí s počty a filtr (`filtr`). Když nevznikne žádná karta, vrátí původní HTML.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/src/integrace/dokumentace-prilohy.mjs`

Nový modul (od 16. 11. 2026, revize webu `8d61f7d`, 28 řádků). Integrace Astro, která po sestavení zkopíruje přílohy převzaté dokumentace (soubory manifestu, které nejsou stránky, například obrázky v `docs/media/`) na adresy, na které vedou přepsané odkazy (`/dokumentace/media/…`). V produkci nekopíruje nic, protože tam dokumentace nevzniká. Registruje ji `astro.config.mjs` na konci pole integrací. Nic se nespouštělo. Na revizi webu `9a19500` (29 řádků, změna z 1. 12. 2026) háček kopíruje i v produkci, když to dovolí `dokumentaceVeVystupu` ze `src/zverejneni.mjs`; se zapnutým přepínačem `NAVRH_NA_WWW` ano. Stejnou podmínkou se řídí stránky `src/pages/dokumentace/[...cesta].astro` a načtení dokumentace do menu v `astro.config.mjs`.

<a id="novy-symbol-dokumentace-prilohy-dokumentaceprilohy"></a>
### Nový symbol mimo zmrazený inventář: `dokumentacePrilohy`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/integrace/dokumentace-prilohy.mjs:9`

```javascript
export default function dokumentacePrilohy()
```

Vrátí integraci s názvem `glucobite-dokumentace-prilohy` a dvěma háčky (ř. 9–28). Háček `astro:config:done` uloží kořen projektu do uzávěru. Háček `astro:build:done` v režimu `produkce` (`WEB2_REZIM`) nic nedělá; jinak načte sadu (`nactiSadu`), bez manifestu skončí, každou přílohu z mapy zkopíruje z `web2/dokumentace/` do výstupní složky (vytvoří i nadřazené složky) a zaloguje jejich počet. Otisky příloh neověřuje, stará kopie ve výstupu se přepíše. Chyby kopírování se propagují.

**Souvislosti:** [Tok, výběr a hranice manifestu](../../technika/web-prevzeti-dokumentace.md).
