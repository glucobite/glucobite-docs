# Obrázky serverových návodů: jedna funkce a vstup modulu

[Technický průběh](../../technika/web2-obrazky-server.md) · [Reference](../README.md) · [Sestavení webu2](../../technika/web2-sestaveni.md)

Soubor `Web-GlucoBite/web2/scripts/obrazky-server.mjs` připravuje WebP assety z názvů PNG ve zvolené zdrojové složce. Má jednu skutečnou anonymní funkci a samostatný nevolatelný vstup ES modulu. Následující dvě významové karty proto neznamenají dvě JavaScriptové funkce. Zdroj se při tomto přezkumu neimportoval ani nespouštěl a žádný obrázek se neotevřel.

**Zdrojový otisk:** `c19b00bc476d24c9cf4ddd5e813f8866decea483221d47f9d8560d7ac487f77e`, celkem 33 řádků. Ruční role jsou stabilní dokumentační názvy; nejsou pojmenované exporty nebo výstup parseru.

## Pole pod vlastníkem modulu

| Název | Řádek | Typový kontext | Význam |
|---|---:|---|---|
| `web2` | 11 | `string` | Základ web2 odvozený od adresáře samotného skriptu. |
| `zdroj` | 13 | `string` | Nepovinné přepsání prostředím nebo pevný zdrojový default; bez trim a vlastní validace cesty. |
| `cil` | 14 | `string` | Cesta k assetům serverových návodů pod odvozeným web2. |
| `VYNECHAT` | 17 | `RegExp` | Regex vynechávající case-insensitive prefix RPI-09-. |
| `soubory` | 20 | `string[]` | Nové pole vybraných jmen po filter a sort, bez ověření typu souboru. |
| `soubor` | 26 | `string` | Aktuální jméno položky sekvenční smyčky. |
| `vystup` | 27 | `string` | Odvozený cíl se stejným názvem a příponou nahrazenou na .webp. |
| `info` | 28 | `OutputInfo` | Metadata dokončeného toFile; log čte width, height a size. |

Typový kontext popisuje volaná rozhraní a použití; zdroj je JavaScript bez těchto TypeScriptových anotací. Proměnná `GB_OBRAZKY_SERVER` pouze přebíjí zdrojovou cestu. Nepovinná či prázdná hodnota vede přes `||` na zdrojový default; prázdný řetězec nelze použít jako vlastní cestu. Skutečné nastavení prostředí se při dokumentaci nečetlo.

## Dvě přesně odlišené jednotky

<a id="symbol-12c24a7e62ff30ee"></a>

### Vstup ES modulu — není funkce

**ID:** `SYMBOL-12c24a7e62ff30ee` · **Ruční role:** `obrazky_server.script_entry` · **Zdroj:** `Web-GlucoBite/web2/scripts/obrazky-server.mjs:7–34`

Tato jednotka nemá volatelnou signaturu nebo formální parametry. Zahrnuje top-level importy, konstanty, větvení a sekvenční smyčku; popis nevymýšlí `main()` ani export.

**Účel:** Orchestruje výběr zdrojových obrázkových názvů a jejich postupný převod do webových assetů. Jde o vyhodnocení ES modulu, nikoli o deklarovanou funkci main.

**Vstupy:** Bez formálních parametrů: Node ES module loader, import.meta.url, readdir/mkdir/path/fileURLToPath/Sharp a případná hodnota GB_OBRAZKY_SERVER. Čte zdrojový adresář podle konfigurace; tento dokument skutečnou env hodnotu ani adresář obrázků nečetl.

**Výstup:** Při dokončeném průchodu obrazové soubory na odvozených cestách a konzolový záznam každé dokončené položky. Modul nemá exportovaný návratový výsledek. Prázdný výběr má explicitní process.exit(1); jiné chyby zde nemají vlastní mapování na výstupní kód.

**Postup a větve:** Odvodí web2 ze souboru modulu; source vezme z env přes || nebo zdrojový default; sestaví cíl; await mkdir(recursive:true) před await readdir. Jména přefiltruje samostatným predikátem, seřadí, prázdné pole vypíše na stderr a skončí1. Ve for každou položku postupně předá sharp(input)→resize({width:1100,withoutEnlargement:true})→webp({quality:82})→await toFile(target). Potom loguje název, relativní target, width/height a Math.round(size/1024) s označením kB.

**Vedlejší účinky:** Při skutečném vyhodnocení modulu může vzniknout cílová složka, čtou se jména a obsah vstupních souborů, zapisují výstupy a konzole. Import není chráněn podmínkou pouze-pro-CLI. V tomto dokumentačním běhu nebyl modul, Sharp ani obrázek vykonán nebo otevřen.

**Chyby a meze:** Bez catch/retry/dry-run/rollback/transaction/lock, bez stat/filetype/obsahové či privacy/rights validace, bez existence guardu cíle a bez úklidu starých souborů. Selhání importu/čtení/adresáře/konverze/zápisu nemá v těle opravnou větev. Dřívější dokončené položky pozdější chybou tento skript nemaže. Filtr RPI-09 neodstraňuje staré výstupy; není schválením anonymizace nebo použití médií.

**Současný kód** (HEAD webu `10d4cd9a9`): Na HEAD jsou příkazy modulu na ř. 7–34. Výběr přijímá i obrázky s předponou DOH- (snímky dohledu, 10. 11. 2026). Hláška prázdného výběru tuto předponu nevyjmenovává.

**Volající a návaznosti:** Přímé spuštění souboru přes Node je uvedeno ve zdrojovém komentáři; vyhodnocení může vyvolat i import ES modulu. Jedinou vlastní funkcí uvnitř je filter predikát. Externí Node/Sharp kontrakty jsou doložené přes místní primární deklarace a lock/install metadata, nikoli import nebo test knihovny.

**Čas a souběh:** Top-level await řadí mkdir před readdir a každé await toFile před následující položku. Skript sám nezadává Promise.all, ale nezamyká druhý proces nebo jinou úlohu se stejným cílem. Vnitřní paralelismus či chování native knihovny se zde neposuzovalo.

**Příklad WEB2-OBRAZKY-ENTRY (`NOT_EXECUTED`):** Při hypoteticky prázdném nebo celém vyloučeném seznamu už může existovat vytvořený cíl a následuje explicitní exit1. Žádný adresář ani proces se pro příklad nevytvářel.

<a id="symbol-5af2caa0a83a8cff"></a>

### Anonymní filtr názvu

**ID:** `SYMBOL-5af2caa0a83a8cff` · **Ruční role:** `obrazky_server.input_name_filter` · **Zdroj:** `Web-GlucoBite/web2/scripts/obrazky-server.mjs:21–21`

Doslovná deklarace callbacku: úplný zdrojový výraz bez doplněného typu nebo názvu.

```javascript
(s) => /^(ST|MP|TS|RPI|ZAL|SY|DOH)-.*\.png$/i.test(s) && !VYNECHAT.test(s)
```

**Účel:** Rozhodne jen podle jména, zda položka vstupního adresáře patří do převodní sady a není vyloučena prefixem RPI-09-.

**Vstupy:** Jediný zapsaný parametr s, bez anotace/defaultu. Z konkrétního readdir bez options přicházejí podle místní primární Node deklarace string názvy. Zvláštní nullable/type guard tento callback nemá; kontrakt odvozený od volajícího není TypeScript anotace ve zdroji.

**Výstup:** Synchronní boolean z RegExp.test && !VYNECHAT.test; Array.filter podle něj vytvoří nové vybrané pole jmen. Nejde o ověření obrázkového formátu nebo obsahu.

**Postup a větve:** První regex s flag i vyžaduje prefix ST/MP/TS/RPI/ZAL/SY/DOH, pomlčku, libovolnou prostřední část a .png před kotvou $. Teprve při jeho true se vyhodnotí negovaný test společného /^RPI-09-/i. Přesná trailing pomlčka blacklistu má význam: RPI-09-model.png se vynechá, RPI-09.png tomuto blacklistu neodpovídá.

**Vedlejší účinky:** Vlastní tělo pouze vyhodnocuje jméno a zachycený RegExp; žádné I/O, výstupní soubor, konzolový zápis ani konverzi neprovádí.

**Chyby a meze:** Nepoužívá stat ani Dirent a nedokládá běžný soubor, platný PNG, redakci, práva nebo bezpečný obsah. .* dovolí i prázdnou prostřední část, tedy například SY-.png. Nevytváří obecnou validaci názvu nebo záruku pro vstupy mimo kontrakt volajícího.

**Volající a návaznosti:** Jediné Array.filter nad výsledkem await readdir(zdroj) na řádku 21; výsledné pole je poté sortováno a používá jej top-level smyčka. Ruční role input_name_filter není skutečné pojmenované JS export nebo parserový ordinal.

**Čas a souběh:** Synchronní callback při sestavení vybraného pole před zahájením převodní smyčky. Žádný await nebo vlastní asynchronní operace.

**Příklad WEB2-OBRAZKY-FILTER (`NOT_EXECUTED`):** Ručně z regexu: SY-model.PNG → true; RPI-09-model.png → false; RPI-09.png → true. Jsou to vymyšlená jména a NOT_EXECUTED, ne kontrola obrázků.

## Přesně použitá externí rozhraní

Přečteny byly místní primární deklarace Node a Sharp, bez jejich importu nebo vykonání. Konkrétní použití je odlišné od callbackové varianty `toFile`: zdroj předává jen cestu a awaituje Promise.

```typescript
function readdir(path: PathLike, options?: (ObjectEncodingOptions & { withFileTypes?: false | undefined; recursive?: boolean | undefined; }) | BufferEncoding | null): Promise<string[]>;
function mkdir(path: PathLike, options: MakeDirectoryOptions & { recursive: true }): Promise<string | undefined>;
toFile(fileOut: string): Promise<OutputInfo>;
```

První dvě deklarace zachycují použité overloady Node, poslední je metoda instance Sharp. Nejde o nové vlastní funkce nebo záruku běhu knihovny. `OutputInfo.width`, `height` a `size` jsou podle lokálního rozhraní čísla; size je počet byte. Logové číslo před štítkem kB je `Math.round(size / 1024)`, tedy zaokrouhlený počet bloků po 1024 B, nikoli přesná velikost v byte nebo důkaz komprese.

Při tomto datovaném čtení lock a instalovaný Sharp uváděly 0.35.5, místní Node typy 24.19.2. Sharp nebyl přímou dependencies/devDependencies položkou tohoto package.json. Nejde o tvrzení nejnovější verze, ověřené použitelnosti celé instalace nebo výsledku konverze.
