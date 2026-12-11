# Reference prohlížečového pomocníka, znalostí a testů fóra webu2

[Reference](../README.md) · [Worker webu2](web2-worker.md) · [Fórum webu2](web2-forum.md) · [Průchod /api/bot a /forum](../../technika/web2-worker.md) · [Testovací pomocníci webu2](web2-testy.md)

Tato stránka popisuje 41 vlastních funkcí a testů čtyř souborů, které obklopují zkušebního AI pomocníka a fórum webu2: prohlížečový skript `public/pomocnik.js`, sestavení znalostí `src/integrace/bot-znalosti.mjs` a testy `test/bot.test.js` a `test/forum.test.js` (17 testů). Na konci jsou tři stránky Astro fóra a pomocníka, které vlastní funkce nemají. Stav odpovídá HEAD repozitáře webu `3426e5f63` (web2 0.101.0, 13. 11. 2026); soubory se od `d2bcc1edc` nezměnily. Na revizi webu `acd4e90` (1. 12. 2026) jsou `bot-znalosti.mjs`, `bot.test.js` a `forum.test.js` beze změny. `pomocnik.js` se změnil (215 řádků, polohy karet se nepřepinovaly; změny jsou v kartách `callback#1`, `bezpecnyOdkaz` a `radek`). Přibyl testovací soubor `test/rychle.test.js` s 8 testy pevných odpovědí bubliny (`worker/rychle.js`). Na revizi `9a19500` (změny z 1. 12. 2026) má `pomocnik.js` 218 řádků (změna v kartě `callback#1`) a `rychle.test.js` dál 8 testů: test `rychle_odpovedi_z_testu` má o 17 vzorových otázek víc (nová pravidla a sedm nových podob žádosti o interní pokyny) a test `rychle_odpovedi_nechytaji_bezne_otazky` o dvě běžné otázky víc (verze serveru, chyba při sestavení APK na notebooku).

Popis vychází z ručního čtení celých souborů. Testy, sestavení, prohlížeč, Worker, Workers AI, Turnstile ani D1 se nespouštěly a nasazení se neověřovalo. Vnořené anonymní funkce (posluchače, callbacky `map` a `filter`, exekutory `Promise`, pomocné funkce uvnitř testů) vlastní identitu nemají; popisuje je karta nadřazené funkce (pravidlo N3E-03).

## Jak části souvisejí

Při sestavení vyrobí `botZnalosti` soubory znalostí. Stránky vkládají `pomocnik.js`, který znalosti prohledá, pošle otázku a čísla kousků na `/api/bot` a odpověď vykreslí. Serverovou část (`obsluzBota` a další funkce `bot.js`) popisuje [reference Workeru](web2-worker.md). Fórum vykresluje Worker do šablony Astro; funkce fóra popisuje [reference fóra](web2-forum.md). Celý průchod obou cest popisuje [technická stránka Workeru](../../technika/web2-worker.md).

| Testový soubor | Testy | Co pokrývá |
|---|---|---|
| `test/bot.test.js` | 10 | `tokeny`, `sestavIndex`, `najdi`, `SYSTEM`, `sestavZpravy`, `cislaKousku`, `ocistiSlova`, `SLOVA_PROMPT`, vstupenku, produkční ochranu `obsluzBota` a `jeDenniLimit` ve `worker/bot.js`; `rozsekej` v `bot-znalosti.mjs` |
| `test/forum.test.js` | 7 | pravidla přezdívek a vykreslení textu (`forum/pravidla.js`), celý průchod `obsluzForum` včetně CSRF, Origin, hlídače a správy, upozornění e-mailem, převzetí přezdívky v náhledu a mazání témat a příspěvků |
| `test/rychle.test.js` (od revize `acd4e90`) | 8 | `rychlaOdpoved` na vzorových otázkách a běžné otázky bez pevné odpovědi, `dulezitaUpozorneni`, `navrhniNavody`, `mistniOdkazy` (i holé `/pomoc`), texty `RYCHLE` a `DULEZITE` bez zakázaných slov a jen s relativními odkazy a shoda `AKUTNI_RE` v `public/pomocnik.js` s `worker/rychle.js` |

Prohlížečový skript `pomocnik.js` žádný test nemá; jeho hledání je kopie funkcí `bot.js`, které testované jsou. Na revizi `acd4e90` test `rychle_akutni_stejne_v_prohlizeci` čte zdroj `pomocnik.js` jako text a hlídá, že výraz `AKUTNI_RE` je stejný jako ve `worker/rychle.js`; skript se při tom nespouští.

## Modul `Web-GlucoBite/web2/public/pomocnik.js`

Prohlížečová část zkušebního AI pomocníka. Celý soubor je jedna okamžitě volaná anonymní funkce (`callback#1`); její pojmenované vnitřní funkce mají vlastní karty, protože tvoří rozhraní skriptu. Anonymní posluchače a callbacky (včetně hlavního posluchače odeslání) popisuje karta `callback#1`. Hledání BM25 běží v prohlížeči, protože Worker má na bezplatném tarifu jen asi 10 ms výpočtu na požadavek. Statický soubor `public/pomocnik.js` (W-39, 11. 11. 2026). Stránky ho načítají s `defer`, dokud je v `src/nastaveni.ts` zapnutý přepínač `POMOCNIK_ZAPNUTY`. Popis vychází z ručního čtení; v prohlížeči se nespouštěl.

<a id="symbol-4a54b74b734c4c0b"></a>
### `callback#1`

**ID:** `SYMBOL-4a54b74b734c4c0b` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:5`

```javascript
() =>
```

Celý prohlížečový pomocník „Zeptejte se“: bublina vpravo dole, hledání ve znalostech webu, dva požadavky na `/api/bot`, ověření Turnstile a vykreslení odpovědi. Jde o okamžitě volanou anonymní funkci, která tvoří rozsah celého souboru.

**Vstupy, výsledek, účinky a meze:** DOM stránky; atribut `data-turnstile` vlastního prvku script (`document.currentScript`), který vyplní jen produkční sestavení; soubor `/bot/znalosti.txt`; odpovědi `/api/bot`. Nic nevrací. Vloží do stránky tlačítko a okno pomocníka a zaregistruje posluchače. Když už ve stránce je prvek s identifikátorem `gb-pomocnik`, hned skončí (ochrana před dvojím vložením). Jinak vloží tlačítko „💬 Zeptejte se“ a skryté okno se záhlavím, logem zpráv (`aria-live`) a formulářem s polem na nejvýš 600 znaků. Tlačítko okno otevře, křížek a klávesa Escape ho zavřou, Enter bez Shiftu odešle otázku a každý odkaz na `/zeptat-se` kdekoli na stránce otevře bublinu místo přechodu. Odeslání obsluhuje anonymní posluchač `submit`: otázku kratší než 3 znaky tiše ignoruje, jinak ji zobrazí a přidá zprávu „Hledám v návodech…“. Krok 1 pošle `{krok: "slova"}`; kód `overeni`, `prilis-casto` nebo `denni-limit` ukončí dotaz hláškou, jiná chyba kroku 1 se přeskočí a hledá se jen se slovy otázky. Krok 2 vybere funkcí `najdi` čísla kousků podle poslední předchozí otázky, dvakrát opakované otázky a slov z kroku 1 a pošle otázku, čísla a nejvýš tři předchozí otázky. Úspěšnou odpověď vykreslí funkcí `vykresli`, přidá nejvýš tři zdroje s bezpečnou adresou a poznámku „Odpověděla AI — ověřte si to v návodu“; bez klíče Turnstile (náhled) připojí i krátký název modelu. Zdroje vynechá, když odpověď obsahuje „nenacházím“, „nemůžu/nemohu odpovědět“ nebo číslo 155. Otázku nakonec uloží do pole `historie` v paměti stránky. Mění DOM. Síť: `/bot/znalosti.txt`, `/api/bot` a s klíčem Turnstile i skript z `challenges.cloudflare.com`. Nic neukládá do úložiště prohlížeče; rozhovor zmizí se zavřením stránky. Chyby sítě a neúspěšné odpovědi převede na hlášku v okně: známé kódy z `HLASKY`, jinak „Odpověď se nepodařilo získat“ s kódem a případným detailem. Tlačítko Odeslat se v bloku `finally` vždy znovu povolí.

**Současný kód** (revize webu `acd4e90`, 1. 12. 2026): Tlačítko „Zeptejte se“ má místo ikony 💬 kresbu robota a záhlaví okna se jmenuje Pomocník webu. Před krokem 1 posluchač `submit` převede otázku na malá písmena bez diakritiky a porovná ji s `AKUTNI_RE` (stejný výraz jako ve `worker/rychle.js`). Při shodě vykreslí pevnou odpověď `AKUTNI_ODPOVED`, která začíná „Volejte ihned 155.“, uloží otázku do historie a skončí bez síťového požadavku, tedy i při vyčerpaném denním limitu. Když už krok 1 vrátí pevnou odpověď Workeru (`rychla`), vykreslí ji s poznámkou „Připravená odpověď z návodů.“ a krok 2 nepošle. Adresy zdrojů i odkazů převádí vnitřní funkce `mistni` z absolutních adres webu na relativní. Hláška `denni-limit` končí odkazem `[Kde hledat pomoc](/pomoc)`. Chybové hlášky se vykreslují funkcí `vykresli`, takže odkaz v nich funguje.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Posluchač `submit` před krokem 1 určí, zda jde o navazující otázku: v paměti je předchozí otázka a nová začíná (malými písmeny bez diakritiky) slovy „a“, „a co“, „a jak“, „a kolik“, „a kde“, „a kdy“, „a musi“, „a muze“, „co kdyz“, „a kdyz“ nebo „a to“, případně má nejvýš čtyři slova. Jen u navazující otázky pošle v kroku 1 předchozí otázku v poli `predtim` a jen u ní ji přidá do hledání kousků; dřív se poslední předchozí otázka přidávala do hledání vždy. Do kroku 2 dál posílá nejvýš tři předchozí otázky. Hláška `denni-limit` už nemá název stránky dvakrát.

**Návaznosti:** Skript vkládají `src/layouts/Zaklad.astro` (ř. 67) a `src/components/sl/Hlava.astro` (ř. 12), když platí `POMOCNIK_ZAPNUTY` (na HEAD `true`). Vkládá se v náhledu i v produkčním sestavení, v produkci s klíčem Turnstile. Komentář v hlavičce souboru („jen náhled, vkládá se jen při sestavení bez WEB2_REZIM=produkce“) kódu neodpovídá (FIND-D3-2850). Protějšek na serveru je `obsluzBota` ve `web2/worker/bot.js`. Anonymní posluchače a callbacky uvnitř (`submit`, `click`, `keydown`, `map`, `filter`, `sort`, `reduce`, `catch`, exekutory `Promise`) mají podle N3E-03 popis zde, ne vlastní identitu. Konstanty: `KOUSKU` 7, `STOP` (stejný seznam stop-slov jako `bot.js`) a `HLASKY` se šesti českými hláškami.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-059effed5e0e262a"></a>
### `callback#1.normalizuj`

**ID:** `SYMBOL-059effed5e0e262a` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:10`

```javascript
(s) =>
```

Převede text na malá písmena bez diakritiky.

**Vstupy, výsledek, účinky a meze:** Řetězec `s`. Nový řetězec. Volá `toLowerCase`, rozklad Unicode NFD a odstraní kombinující znaky v rozsahu U+0300 až U+036F. Řádek je totožný s exportem `normalizuj` ve `web2/worker/bot.js`. Hodnota, která není řetězec, vyhodí výjimku (volající předávají řetězce).

**Návaznosti:** Volá ji `callback#1.tokeny`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-0b4651e13a374001"></a>
### `callback#1.tokeny`

**ID:** `SYMBOL-0b4651e13a374001` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:11`

```javascript
(t) =>
```

Rozdělí text na krátké kmeny pro hledání.

**Vstupy, výsledek, účinky a meze:** Řetězec `t`. Pole kmenů (nejvýš 4 znaky). Normalizuje text, rozdělí ho podle všech znaků mimo a–z a 0–9, ponechá slova o nejméně 3 znacích, která nejsou v `STOP`, a každé zkrátí na první 4 znaky. Tělo i seznam `STOP` jsou shodné s `tokeny` ve `web2/worker/bot.js` (porovnáno po řádcích na HEAD), takže prohlížeč a testy pracují se stejnými kmeny. Callbacky `filter` a `map` jsou popsány zde (N3E-03). Jako `normalizuj`.

**Návaznosti:** Volají ji `callback#1.nactiIndex` a `callback#1.najdi`. Testem `bot_tokeny_bez_diakritiky_a_vyplnovych_slov` je ověřena jen kopie v `bot.js`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-db347c72fc51fad4"></a>
### `callback#1.nactiIndex`

**ID:** `SYMBOL-db347c72fc51fad4` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:14`

```javascript
async function nactiIndex()
```

Jednou za načtení stránky stáhne znalosti pomocníka a postaví nad nimi index BM25.

**Vstupy, výsledek, účinky a meze:** Nic; čte proměnnou `index` v rozsahu skriptu. Promise s indexem `{docs, df, n, prumer}`. Když `index` existuje, vrátí ho. Jinak načte `/bot/znalosti.txt` jako JSON pole kousků. Pro každý kousek spočítá četnosti kmenů textu a k nim třikrát kmeny řetězce „nadpis název“ (nadpis a název tak mají větší váhu), dále počet kousků s daným kmenem (`df`), počet kousků a průměrnou délku. Výsledek uloží do `index`. Jeden požadavek GET na `/bot/znalosti.txt`; uloží index do paměti stránky. Chyba sítě nebo JSON se předá volajícímu a `index` zůstane prázdný, takže příští volání to zkusí znovu. HTTP stav se nekontroluje; chybová stránka místo JSON skončí výjimkou v `json()`.

**Návaznosti:** Volá ji `callback#1.otevri` (na pozadí, chyba se tiše zahodí) a posluchač `submit` před krokem 2 (chyba skončí hláškou). Soubor vyrábí `botZnalosti.astro:build:done`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-92d2c45fd13326bf"></a>
### `callback#1.najdi`

**ID:** `SYMBOL-92d2c45fd13326bf` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:28`

```javascript
function najdi(ix, otazka)
```

Vybere nejvýš 7 kousků znalostí nejbližších otázce (BM25).

**Vstupy, výsledek, účinky a meze:** Index z `nactiIndex` a text dotazu. Pole čísel kousků (indexy v `znalosti.txt`) seřazené podle skóre. Vezme jedinečné kmeny dotazu. Pro každý kousek sečte příspěvky kmenů, které obsahuje: idf = ln(1 + (n − df + 0,5) / (df + 0,5)) a složka četnosti s parametry k1 = 1,4 a b = 0,75 vztažená k průměrné délce. Kousky se skóre 0 vynechá, ostatní seřadí sestupně a vrátí prvních `KOUSKU` (7). Vzorec je stejný jako `najdi` ve `bot.js`, ta ale vrací samotné kousky a počet má jako parametr. Callbacky `map`, `filter` a `sort` jsou popsány zde (N3E-03). Při prázdném indexu vrátí prázdné pole.

**Návaznosti:** Volá ho posluchač `submit`; čísla dostane Worker v poli `kousky` a ověří je funkcí `cislaKousku`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-c1f4568c6ee5f8a8"></a>
### `callback#1.esc`

**ID:** `SYMBOL-c1f4568c6ee5f8a8` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:43`

```javascript
(s) =>
```

Escapuje text pro vložení do HTML.

**Vstupy, výsledek, účinky a meze:** Řetězec. Řetězec s `&`, `<`, `>` a dvojitou uvozovkou nahrazenými entitami. Čtyři po sobě jdoucí náhrady; apostrof se nemění. Stačí pro text a pro hodnoty atributů v dvojitých uvozovkách, jak je skript používá. Hodnota, která není řetězec, vyhodí výjimku; volající proto u názvu modelu předávají `String(...)`.

**Návaznosti:** Volají ho `callback#1.vykresli` a posluchač `submit` (otázka uživatele, adresy a názvy zdrojů, chybová hláška).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-850c30a3f397b763"></a>
### `callback#1.bezpecnyOdkaz`

**ID:** `SYMBOL-850c30a3f397b763` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:44`

```javascript
(u) =>
```

Rozhodne, zda smí adresa vzniknout jako odkaz.

**Vstupy, výsledek, účinky a meze:** Adresa. `true` jen pro adresu začínající `https://` bez mezer, dvojitých uvozovek a lomených závorek. Jediný regulární výraz přes celý řetězec. Odkazy jiného schématu (například `javascript:` nebo `http:`) neprojdou. Na revizi `acd4e90` projde i relativní adresa začínající jedním lomítkem (`/cesta`, ne `//`) bez mezer, uvozovek a lomených závorek. Hodnotu, která není řetězec, převede `test` na text.

**Návaznosti:** Volají ho `callback#1.radek` (odkazy v textu odpovědi) a posluchač `submit` (zdroje pod odpovědí).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-641e50a78980903b"></a>
### `callback#1.radek`

**ID:** `SYMBOL-641e50a78980903b` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:45`

```javascript
(t) =>
```

Převede jeden řádek už escapovaného textu odpovědi na jednoduché HTML.

**Vstupy, výsledek, účinky a meze:** Escapovaný řádek textu. Řádek s HTML značkami. Postupně: text v obrácených apostrofech na `<code>`, text mezi dvojicí hvězdiček na `<strong>`, odkaz ve tvaru Markdownu s adresou `https://` na odkaz, jen když adresa projde `bezpecnyOdkaz` (jinak zůstane jen text), a holé adresy `https://` za začátkem řádku, mezerou nebo závorkou na odkazy (koncová tečka, čárka a závorka do adresy nepatří). Odkazy nemají atribut `rel` ani cíl v novém panelu. Callbacky `replace` jsou popsány zde (N3E-03). Na revizi `acd4e90` převádí na odkaz Markdown s adresou `https://` i s relativní adresou `/…`; adresu nejdřív upraví funkce `mistni` (absolutní adresu webu na relativní) a teprve pak ji ověří `bezpecnyOdkaz`. Holé adresy `https://` zůstávají beze změny.

**Návaznosti:** Volá ho `callback#1.vykresli` pro každý řádek odstavce.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-3f04767d54102961"></a>
### `callback#1.vykresli`

**ID:** `SYMBOL-3f04767d54102961` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:50`

```javascript
(text) =>
```

Vykreslí celou odpověď AI jako bezpečné HTML.

**Vstupy, výsledek, účinky a meze:** Text odpovědi. HTML řetězec. Nejdřív celý text escapuje (`esc`), takže žádné HTML z odpovědi neprojde. Pak ho rozdělí podle plotů tří obrácených apostrofů (s nepovinným názvem jazyka): liché části vloží jako oříznutý blok `<pre><code>`, sudé rozdělí podle prázdných řádků na odstavce `<p>` a řádky uvnitř spojí `<br>` po úpravě funkcí `radek`. Neuzavřený plot vede k tomu, že zbytek textu je blok kódu. Callbacky `map` a `filter` jsou popsány zde (N3E-03).

**Návaznosti:** Volá ho posluchač `submit`; výsledek se vkládá přes `innerHTML`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-195a864f62af868f"></a>
### `callback#1.nactiTurnstile`

**ID:** `SYMBOL-195a864f62af868f` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:99`

```javascript
() =>
```

Jednou za stránku načte skript Cloudflare Turnstile.

**Vstupy, výsledek, účinky a meze:** Promise s objektem `window.turnstile`. Přiřazení `??=` zajistí jediný slib: vloží do hlavičky skript Turnstile s explicitním vykreslením a slib splní po načtení. Při chybě načtení slib odmítne; odmítnutý slib zůstane uložený, takže další pokus na téže stránce skript znovu nenačte. Exekutor `Promise` a obsluhy `onload` a `onerror` jsou popsány zde (N3E-03). Vloží prvek script do `document.head`; jeden požadavek na `challenges.cloudflare.com`. Odmítnutí s chybou „turnstile“.

**Návaznosti:** Volá ho `callback#1.tokenTurnstile`, jen když má stránka klíč Turnstile (produkční sestavení).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-70d07020927fcc9c"></a>
### `callback#1.tokenTurnstile`

**ID:** `SYMBOL-70d07020927fcc9c` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:105`

```javascript
async function tokenTurnstile()
```

Získá token Turnstile pro první ověření pomocníka.

**Vstupy, výsledek, účinky a meze:** Nic; čte `KLIC_TURNSTILE`. Promise s tokenem; bez klíče prázdný řetězec. Bez klíče hned vrátí prázdný řetězec. Jinak načte Turnstile, před formulář vloží dočasný prvek a vykreslí do něj widget s akcí `pomocnik`, češtinou a vzhledem `interaction-only` (zobrazí se jen při nutné interakci). Vrátí token z obsluhy `callback`. Obsluhy chyby a vypršení slib odmítnou s chybou „overeni“. Dočasný prvek v bloku `finally` vždy odstraní. Exekutor `Promise` a obě obsluhy jsou popsány zde (N3E-03). Dočasně mění DOM; síť přes Turnstile. Odmítnutí při chybě načtení skriptu, chybě nebo vypršení ověření.

**Návaznosti:** Volá ji `callback#1.posli` po odpovědi s kódem `overeni`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-e913202ba52d7abe"></a>
### `callback#1.posli`

**ID:** `SYMBOL-e913202ba52d7abe` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:118`

```javascript
async function posli(telo, znovu = true)
```

Pošle jeden požadavek na `/api/bot` a v produkci případně jednou zopakuje s tokenem Turnstile.

**Vstupy, výsledek, účinky a meze:** `telo` (objekt otázky nebo kroku), `znovu` (výchozí `true`). Promise s rozparsovanou odpovědí JSON nebo `null`. Pošle POST s JSON tělem a aktuální vstupenkou. Neplatný JSON v odpovědi dá `null`. Novou vstupenku z odpovědi uloží. Když odpověď nese kód `overeni`, `znovu` platí a stránka má klíč Turnstile, získá token (při chybě vrátí původní odpověď), pošle tentýž požadavek s tokenem (bez vstupenky), uloží případnou novou vstupenku a vrátí druhou odpověď. HTTP stav nečte, rozhoduje pole `ok` a `kod`. V produkci první požadavek na nové stránce vstupenku nemá a skončí kódem `overeni`; první otázka proto stojí tři požadavky, další dva. Konfigurace `BOT_LIMIT` (8 za minutu) v komentáři počítá dva požadavky na otázku. Callbacky `catch` jsou popsány zde (N3E-03). Jeden nebo dva požadavky POST na `/api/bot`; mění proměnnou `vstupenka` v paměti stránky. Síťová chyba `fetch` se předá volajícímu (posluchač `submit` ji převede na hlášku).

**Návaznosti:** Volá ji posluchač `submit` dvakrát na otázku (krok `slova` a odpověď). Serverová strana: `obsluzBota`, `ochrana`, `vydejVstupenku` a `overVstupenku` ve `bot.js`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-1642e5f644b3f499"></a>
### `callback#1.otevri`

**ID:** `SYMBOL-1642e5f644b3f499` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:133`

```javascript
(ano) =>
```

Otevře nebo zavře okno pomocníka.

**Vstupy, výsledek, účinky a meze:** Logická hodnota `ano`. Při otevření zobrazí okno, skryje tlačítko, nastaví `aria-expanded` na true, přesune fokus do pole otázky a na pozadí začne načítat index (chyba se zahodí). Při zavření postupuje opačně a vrátí fokus na tlačítko. Callback `catch` je popsán zde (N3E-03). Mění DOM a fokus; může spustit načtení `/bot/znalosti.txt`.

**Návaznosti:** Volají ji posluchače tlačítka, křížku, klávesy Escape a kliknutí na odkaz `/zeptat-se`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-47eb365a02d53653"></a>
### `callback#1.pridej`

**ID:** `SYMBOL-47eb365a02d53653` · **Umístění:** `Web-GlucoBite/web2/public/pomocnik.js:149`

```javascript
(html, kdo) =>
```

Přidá zprávu do logu rozhovoru.

**Vstupy, výsledek, účinky a meze:** HTML zprávy a označení odesílatele (například `ja` nebo `bot gb-pomocnik-ceka`). Nový prvek zprávy. Vytvoří div s třídami podle `kdo`, vloží HTML přes `innerHTML`, připojí ho do logu a posune log na konec. Escapování je věcí volajícího. Mění DOM.

**Návaznosti:** Volá ji posluchač `submit` (otázka escapovaná funkcí `esc` a čekací zpráva s pevným textem).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

## Modul `Web-GlucoBite/web2/src/integrace/bot-znalosti.mjs`

Sestavení znalostí pomocníka z návodů a častých otázek. Pomocník i stránky čtou stejné zdrojové soubory, takže se jejich obsah nerozejde. Integrace Astro (W-39, 11. 11. 2026), běží jen při `astro build`. V této dávce se build nespouštěl, počet kousků znalostí proto není znám.

<a id="symbol-017bf53a27755be5"></a>
### `rozsekej`

**ID:** `SYMBOL-017bf53a27755be5` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bot-znalosti.mjs:16`

```javascript
export function rozsekej(text, { nazev, adresa })
```

Rozseká textovou verzi návodu na kousky znalostí podle nadpisů druhé a třetí úrovně.

**Vstupy, výsledek, účinky a meze:** Text (Markdown převedený funkcí `naText` z `textovy-navod.mjs`) a objekt s názvem a adresou stránky. Pole kousků `{nazev, adresa, nadpis, text}`. Prochází řádky. Nadpis `##` nebo `###` uloží rozpracovaný kousek a začne nový; nadpis zbaví hvězdiček a obrácených apostrofů. Řádky H1 a řádek začínající „(Textová verze návodu“ přeskočí. Text před prvním nadpisem patří kousku s nadpisem rovným názvu stránky. Vnořená funkce `uloz` (popsána zde podle N3E-03) spojí řádky, sloučí tři a více prázdných řádků, ořízne okraje a text kratší než 40 znaků zahodí. Delší text dělí po odstavcích do bloků do `MAX_ZNAKU` (1 800 znaků); odstavec delší než limit tvoří samostatný blok. Jen poslední blok sekce se zkrátí na 3 600 znaků, dřívější bloky se nezkracují.

**Návaznosti:** Volá ji `botZnalosti.astro:build:done`; test `bot_rozsekej_podle_nadpisu`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-04f95eca2134b143"></a>
### `otazkyZeZdroje`

**ID:** `SYMBOL-04f95eca2134b143` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bot-znalosti.mjs:42`

```javascript
export function otazkyZeZdroje(ts, web)
```

Přidá časté otázky z `src/data/otazky.ts` jako kousky znalostí.

**Vstupy, výsledek, účinky a meze:** Text souboru `otazky.ts` a základní adresa webu. Pole kousků s názvem „Časté otázky“. Jeden regulární výraz najde dvojice `otazka` a `odpoved` v dvojitých uvozovkách a nepovinný první prvek pole `odkaz`. Adresa je odkaz převedený na absolutní URL, bez odkazu `/pomoc`. Nadpis je otázka a text odpověď. Escapované znaky v řetězcích zůstanou v syrové podobě se zpětným lomítkem. Soubor nečte jako TypeScript, spoléhá na jeho pevný tvar (na HEAD 14 položek `otazka`; další výskyt `otazka:` v souboru je typ rozhraní). Položka v jiném tvaru (jiné pořadí klíčů, jiné uvozovky) se tiše vynechá.

**Návaznosti:** Volá ji `botZnalosti.astro:build:done`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-adbae060262b0726"></a>
### `botZnalosti`

**ID:** `SYMBOL-adbae060262b0726` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bot-znalosti.mjs:51`

```javascript
export default function botZnalosti()
```

Integrace Astro `glucobite-bot-znalosti`, která při sestavení vyrobí znalosti pomocníka.

**Vstupy, výsledek, účinky a meze:** Objekt integrace s názvem a dvěma háčky. Uzávěr drží kořen projektu a adresu webu mezi háčky `astro:config:done` a `astro:build:done`.

**Návaznosti:** Registruje ji `web2/astro.config.mjs` v poli integrací za `textovyNavod()`. Konstanty: `NAVODY` (`src/content/docs/navody`), `OTAZKY` (`src/data/otazky.ts`) a `MAX_ZNAKU` 1 800.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-9a4cdd578c12dce7"></a>
### `botZnalosti.astro:config:done`

**ID:** `SYMBOL-9a4cdd578c12dce7` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bot-znalosti.mjs:57`

```javascript
({ config }) =>
```

Zapamatuje si kořen projektu a adresu webu.

**Vstupy, výsledek, účinky a meze:** Objekt s konfigurací Astro. Kořen převede z URL na cestu. Adresa je `config.site`, jinak `https://glucobite.app`. Náhled `site` nenastavuje (`astro.config.mjs` ř. 76 na revizi webu `8d61f7d`), takže adresy zdrojů pomocníka vedou na hlavní doménu i v náhledu. Mění proměnné uzávěru.

**Návaznosti:** Volá ho Astro po načtení konfigurace.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-c8facc0a70a7ea17"></a>
### `botZnalosti.astro:build:done`

**ID:** `SYMBOL-c8facc0a70a7ea17` · **Umístění:** `Web-GlucoBite/web2/src/integrace/bot-znalosti.mjs:61`

```javascript
async ({ dir, logger }) =>
```

Po sestavení zapíše znalosti pomocníka do `dist/bot/`.

**Vstupy, výsledek, účinky a meze:** Výstupní složka sestavení a logger Astro. Promise bez hodnoty. Rekurzivně projde `src/content/docs/navody` (na HEAD 56 souborů `.md`, jiné přípony přeskočí). Z frontmatteru vezme `title`, jinak název souboru. Adresa je `/navody/<jméno>` bez přípony a bez koncového `index`. Text převede `naText` a rozseká `rozsekej`. Přidá časté otázky (`otazkyZeZdroje`). Celé pole zapíše jako JSON do `bot/znalosti.txt` (přípona `.txt` kvůli kontrole typů souborů) a každý kousek zvlášť do `bot/k/<číslo>.txt`. Nakonec zaloguje počet kousků. Číslo kousku je jeho pořadí v poli, které určuje pořadí `readdir`; prohlížeč i Worker proto musí pracovat se soubory z téhož sestavení. Worker přijme jen čísla menší než 5 000 (`MAX_CISLO` v `bot.js`). Callbacky `map` jsou popsány zde (N3E-03). Čte zdrojové soubory, zapisuje do výstupní složky sestavení (`znalosti.txt` a jeden soubor na kousek). Chyba čtení nebo zápisu shodí sestavení.

**Návaznosti:** Volá ho Astro po sestavení. Soubory čtou `callback#1.nactiIndex` (`znalosti.txt`) a `nactiKousky` ve `bot.js` (`k/<číslo>.txt`).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

## Modul `Web-GlucoBite/web2/test/bot.test.js`

Deset testů zkušebního pomocníka bez volání AI: kmeny, BM25, text pokynů modelu, dělení návodů, ověření čísel kousků, čištění slov, vstupenka a produkční ochrana. Test zkušebního AI pomocníka (W-39, 11. 11. 2026). Patří do sady `web2/test`, spouští se příkazem `node --test`. V této dávce se nespouštěl (jen statické čtení na HEAD webu).

<a id="symbol-a52e5abdfea8bceb"></a>
### `test::bot_tokeny_bez_diakritiky_a_vyplnovych_slov`

**ID:** `SYMBOL-a52e5abdfea8bceb` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:7`

```javascript
() =>
```

Ověřuje, že `tokeny` z `worker/bot.js` převede českou otázku na krátké kmeny bez diakritiky a bez výplňových slov.

**Vstupy, výsledek, účinky a meze:** Pevná otázka „Jak poznám, že mi běží server?“. Nic nevrací; výsledkem je úspěch nebo selhání testu. Čeká přesně kmeny `pozn`, `bezi` a `serv`: krátká slova a stop-slova vypadnou, zbytek se zkrátí na 4 znaky. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `tokeny` a `normalizuj` v `bot.js`; prohlížečovou kopii `callback#1.tokeny` nevolá.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-c551dd31f8afb9c1"></a>
### `test::bot_najde_spravny_kousek`

**ID:** `SYMBOL-c551dd31f8afb9c1` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:11`

```javascript
() =>
```

Ověřuje, že hledání `sestavIndex` a `najdi` ve `worker/bot.js` dá na první místo kousek správného návodu.

**Vstupy, výsledek, účinky a meze:** Dva syntetické kousky (Alarmy, Zálohy) s názvem, adresou, nadpisem a textem a dvě otázky. Nic nevrací; výsledkem je úspěch nebo selhání testu. Otázka o alarmech v režimu Nerušit musí mít jako první kousek Alarmy, otázka o zálohování databáze kousek Zálohy. Kontroluje se jen první výsledek, ne skóre ani počet. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `sestavIndex`, `najdi` a `tokeny` v `bot.js`; prohlížečovou kopii `callback#1.najdi`, která vrací čísla, nevolá.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-5c7e48333f4e932f"></a>
### `test::bot_pravidla_odmita_davkovani_a_hesla`

**ID:** `SYMBOL-5c7e48333f4e932f` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:20`

```javascript
() =>
```

Ověřuje text pokynů modelu: odmítnutí rad k dávkování, odpovědi jen z podkladů a zmínku o souboru `.env`.

**Vstupy, výsledek, účinky a meze:** Konstanta `SYSTEM` a volání `sestavZpravy("x", [])`. Nic nevrací; výsledkem je úspěch nebo selhání testu. Tři regulární výrazy nad `SYSTEM` a kontrola, že uživatelská zpráva bez podkladů obsahuje „nic nenalezeno“. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje konstantu `SYSTEM` a `sestavZpravy`. Ověřuje jen text pokynů, ne chování modelu Workers AI.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-dcfc352324eb01ea"></a>
### `test::bot_rozsekej_podle_nadpisu`

**ID:** `SYMBOL-dcfc352324eb01ea` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:27`

```javascript
() =>
```

Ověřuje, že `rozsekej` z `src/integrace/bot-znalosti.mjs` rozdělí Markdown podle nadpisů druhé úrovně.

**Vstupy, výsledek, účinky a meze:** Krátký Markdown s H1 a dvěma nadpisy `## Krok 1 · A` a `## Krok 2 · B`, každý s větou delší než 40 znaků. Nic nevrací; výsledkem je úspěch nebo selhání testu. Čeká právě dva kousky s nadpisy „Krok 1 · A“ a „Krok 2 · B“. Anonymní callback, který z kousků vybere nadpisy, je popsán zde (N3E-03). Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `rozsekej` včetně vnořeného `uloz`. Dělení dlouhých sekcí podle `MAX_ZNAKU` ani nadpisy `###` netestuje.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-dce2d32954a99b01"></a>
### `test::bot_cisla_kousku_jen_platna`

**ID:** `SYMBOL-dce2d32954a99b01` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:33`

```javascript
async () =>
```

Ověřuje filtr čísel kousků, která Workeru posílá prohlížeč.

**Vstupy, výsledek, účinky a meze:** Dynamický import `worker/bot.js`; vstup s opakováním, zápornou, desetinnou a textovou hodnotou a 12 prvky; vstup, který není pole. Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Čeká `[3, 9, 1, 2, 4, 5, 6]`: neplatné hodnoty a opakování vypadnou, pořadí zůstane a výsledek se ořízne na 7 (`KOUSKU`). Pro vstup, který není pole, čeká prázdné pole. Horní mez 5 000 (`MAX_CISLO`) netestuje. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `cislaKousku`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-e1e0f33cc98ae906"></a>
### `test::bot_slova_jen_text`

**ID:** `SYMBOL-e1e0f33cc98ae906` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:39`

```javascript
async () =>
```

Ověřuje čištění slov z prvního kroku AI a pokyn `SLOVA_PROMPT`.

**Vstupy, výsledek, účinky a meze:** Dynamický import `worker/bot.js`; řetězec s interpunkcí a lomenými závorkami. Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Čeká, že `ocistiSlova` nahradí interpunkci a lomené závorky mezerou a mezery sloučí, a že `SLOVA_PROMPT` obsahuje „JEN slova“. Zkrácení na 250 znaků netestuje. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `ocistiSlova` a konstantu `SLOVA_PROMPT`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-53340f4d23dfd542"></a>
### `test::bot_vyka`

**ID:** `SYMBOL-53340f4d23dfd542` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:45`

```javascript
async () =>
```

Ověřuje, že pokyny modelu vyžadují vykání.

**Vstupy, výsledek, účinky a meze:** Dynamický import `worker/bot.js`. Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Čeká „VŽDY VYKEJ“ v `SYSTEM` a „VYKEJ“ v uživatelské zprávě ze `sestavZpravy`. Chování modelu neověřuje. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `SYSTEM` a `sestavZpravy`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-7b812ca88b31d8b2"></a>
### `test::bot_vstupenka_plati_30_minut_a_nejde_podvrhnout`

**ID:** `SYMBOL-7b812ca88b31d8b2` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:51`

```javascript
async () =>
```

Ověřuje vydání a ověření vstupenky podepsané HMAC, kterou produkce vydává po úspěšném Turnstile.

**Vstupy, výsledek, účinky a meze:** Dynamický import `worker/bot.js`; pevný čas 1 800 000 000 000 ms a syntetické tajemství testu (zde neopsané). Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Vstupenka vydaná k času t platí o sekundu později. Neplatí po 31 minutách, s jiným tajemstvím, s podvrženým podpisem ani jako chybějící hodnota. Výpočet běží přes WebCrypto (`crypto.subtle`) v Node. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `vydejVstupenku`, `overVstupenku` a `podpis`. Přesnou hranici 30 minut ani vstupenku platnou příliš daleko do budoucna netestuje.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-b01e483992e74c93"></a>
### `test::bot_produkce_bez_turnstile_neodpovi_a_limit_hlasi_429`

**ID:** `SYMBOL-b01e483992e74c93` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:62`

```javascript
async () =>
```

Ověřuje produkční ochranu `obsluzBota`: bez tokenu Turnstile nebo vstupenky odmítne a při vyčerpaném limitu vrátí 429, aniž zavolá AI.

**Vstupy, výsledek, účinky a meze:** Továrna na POST `/api/bot` s krátkou otázkou; náhrada `AI.run`, která při zavolání vyhodí chybu; produkční env s testovacími hodnotami Turnstile a očekávaným hostname; druhé env s `BOT_LIMIT.limit`, který vrací neúspěch. Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Bez limiteru a bez tokenu musí odpověď mít stav 401 (kód `overeni`). S odmítajícím limiterem stav 429 (kód `prilis-casto`), protože limit se kontroluje před Turnstile. Vnořené funkce `pozadavek`, `ai.run` a `BOT_LIMIT.limit` jsou popsány zde (N3E-03). K ověření Turnstile ani k volání AI nedojde; síť se nepoužije. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `obsluzBota`, `ochrana` a `vystup`. Úspěšnou cestu s tokenem nebo vstupenkou a odpovědí AI netestuje; kontroluje jen stavové kódy, ne tělo JSON.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-863e315f6ed90ae4"></a>
### `test::bot_denni_limit_srozumitelne`

**ID:** `SYMBOL-863e315f6ed90ae4` · **Umístění:** `Web-GlucoBite/web2/test/bot.test.js:72`

```javascript
async () =>
```

Ověřuje rozpoznání vyčerpaného denního limitu Workers AI.

**Vstupy, výsledek, účinky a meze:** Dynamický import `worker/bot.js`; dvě chybové zprávy (4006 o denní bezplatné kvótě, 5018 o nepovoleném přístupu k modelu). Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Čeká `true` pro 4006 a `false` pro 5018. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `jeDenniLimit`; převod na kód `denni-limit` v `chybaAI` přímo nevolá.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

## Modul `Web-GlucoBite/web2/test/forum.test.js`

Pět pomocných funkcí a sedm testů fóra nad databází v paměti (`node:sqlite` místo Cloudflare D1). Testy volají `obsluzForum` přímo, takže zámek Access a hlavičky vstupního souboru Workeru netestují. Konstanty: `SABLONA_` (minimální šablona fóra) a `O` (adresa náhledu). Jména, přezdívky a e-mailové adresy z testů se zde neopisují. Test fóra (W-40 od 11. 11. 2026; doplňky 0.93.0 a 0.95.0 až 0.97.0 z 12. 11. 2026). Potřebuje Node s modulem `node:sqlite` (`engines` v `package.json`: Node 22 a vyšší). V této dávce se nespouštěl.

<a id="symbol-42aca5946a57c455"></a>
### `d1`

**ID:** `SYMBOL-42aca5946a57c455` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:12`

```javascript
function d1()
```

Testová napodobenina Cloudflare D1 nad `node:sqlite` s databází jen v paměti.

**Vstupy, výsledek, účinky a meze:** Objekt s `prepare(sql)` a `batch(prikazy)`. Vytvoří `DatabaseSync(":memory:")`. `prepare` vrátí příkaz s metodami `bind` (nový příkaz s parametry), `first` (první řádek nebo `null`), `all` (`{results}`) a `run` (`{success: true}`); každé volání SQL znovu připraví. `batch` spouští příkazy postupně, bez transakce. Vnořené funkce `stmt`, `bind`, `first`, `all`, `run`, `prepare` a `batch` jsou popsány zde (N3E-03). Databáze v paměti procesu testu; zanikne s ním. Chyby SQL vyhodí `node:sqlite` vlastní výjimkou. Na rozdíl od D1 není `batch` atomický a `run` nevrací `meta.changes`; `uvolniZkusebniPrezdivku` proto v testu vrátí `true` i bez změněného řádku.

**Návaznosti:** Volá ji `prostredi`. Shoda se skutečnou D1 (typy, chyby, limity, atomicita) se neověřuje.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-47e729b9d52f8d93"></a>
### `prostredi`

**ID:** `SYMBOL-47e729b9d52f8d93` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:23`

```javascript
function prostredi(extra = {})
```

Sestaví env pro `obsluzForum` v testech.

**Vstupy, výsledek, účinky a meze:** `extra`: klíče, které přepíšou nebo doplní výchozí. Objekt env. Výchozí env má novou databázi `d1()`, `REZIM` „nahled“ a `ASSETS.fetch`, který vždy vrátí šablonu `SABLONA_` (minimální HTML s titulkem a značkami `GB-FORUM`). Bez `extra` chybí `AI` (hlídač použije jen pravidla), `FORUM_LIMIT`, `BREVO_API_KEY` i tajemství fóra. Callback `ASSETS.fetch` je popsán zde (N3E-03). Vytvoří databázi v paměti.

**Návaznosti:** Volají ji všechny průchodové testy fóra.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-c59bde57170150f6"></a>
### `pozadavek`

**ID:** `SYMBOL-c59bde57170150f6` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:27`

```javascript
async function pozadavek(env, cesta, { method = "GET", form, cookie, origin = "null", site = "same-origin", hlavicky = {} } = {})
```

Pošle jeden požadavek přímo do `obsluzForum`, bez vstupního souboru Workeru a bez zámku Access.

**Vstupy, výsledek, účinky a meze:** env, cesta (připojí se k pevné adrese náhledu), volitelně metoda, formulář, cookie, Origin, Sec-Fetch-Site a další hlavičky. Promise s odpovědí `obsluzForum` (pro `/forum/pravidla` `null`). Vytvoří hlavičky, doplní cookie. U POST nastaví Origin (výchozí řetězec „null“) a Sec-Fetch-Site, pokud není prázdná. Formulář zakóduje jako `application/x-www-form-urlencoded`. `obsluzForum` dostane `ctx` nedefinované, takže e-maily se odesílají synchronně (`naPozadi` čeká přímo). Chyby `obsluzForum` se předají testu.

**Návaznosti:** Volají ji všechny průchodové testy. Hlavičky doplňované ve `web2/worker/index.js` (`sHlavickami`) se tak netestují.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-c7b0576c58fcf981"></a>
### `cookieZ`

**ID:** `SYMBOL-c7b0576c58fcf981` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:35`

```javascript
(r) =>
```

Vytáhne z odpovědi cookie pro další požadavek.

**Vstupy, výsledek, účinky a meze:** Odpověď. Řetězec `jméno=hodnota` nebo prázdný řetězec. Vezme hlavičku Set-Cookie a vrátí část před prvním středníkem; při více cookies v jedné hlavičce jen první.

**Návaznosti:** Volají ji kroky přihlášení v testech.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-a5b8a5463a233b1b"></a>
### `csrfZ`

**ID:** `SYMBOL-a5b8a5463a233b1b` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:36`

```javascript
async (r) =>
```

Přečte token CSRF ze stránky fóra.

**Vstupy, výsledek, účinky a meze:** Odpověď. Promise s hodnotou skrytého pole `csrf`, nebo `undefined`. Přečte tělo jako text (tím ho spotřebuje) a hodnotu najde regulárním výrazem.

**Návaznosti:** Volají ji testy před každým formulářem.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-f1a5fa507215a526"></a>
### `test::forum_prezdivka_nikdo_se_nevyda_za_autora`

**ID:** `SYMBOL-f1a5fa507215a526` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:38`

```javascript
() =>
```

Ověřuje pravidla přezdívek: nikdo kromě správce nesmí použít jméno autora, název projektu ani role.

**Vstupy, výsledek, účinky a meze:** 23 pevných přezdívek (jména a adresy se zde neopisují). Nic nevrací; výsledkem je úspěch nebo selhání testu. 12 tvarů připomínajících autora, projekt nebo role (s mezerami, číslicemi místo písmen, velkými písmeny nebo s příponou) musí `chybaPrezdivky` odmítnout; 4 běžné přezdívky projdou. Jméno autora se správcovskou volbou projde. Dalších 7 vstupů je odmítnuto z jiných důvodů: emoji, HTML, azbuka, jeden znak, 25 znaků, dvojitá mezera a tečka. `kostra` dá stejnou kostru pro varianty lišící se diakritikou, velikostí písmen a pomlčkou. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `chybaPrezdivky` a `kostra` (`forum/pravidla.js`).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-b30d38da00adc62b"></a>
### `test::forum_text_bez_html_a_jen_https_odkazy`

**ID:** `SYMBOL-b30d38da00adc62b` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:48`

```javascript
() =>
```

Ověřuje bezpečné vykreslení textu příspěvku.

**Vstupy, výsledek, účinky a meze:** Text se značkou script, tučným textem, odkazem `javascript:`, adresou https a uvozovkami. Nic nevrací; výsledkem je úspěch nebo selhání testu. Značka script se escapuje, dvojice hvězdiček se změní na `<strong>`, adresa https se stane odkazem s `rel` „nofollow ugc noopener“ a `javascript:` odkazem nebude. `esc` musí escapovat dvojitou uvozovku, apostrof, `<`, `>` a `&`. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `vykresliText` a `esc` (`forum/pravidla.js`).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-2d1fe07492cf010d"></a>
### `test::forum_cely_pruchod_odznak_jen_autor_hlidac_csrf`

**ID:** `SYMBOL-2d1fe07492cf010d` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:58`

```javascript
async () =>
```

Prochází celé fórum nad databází v paměti: čtení bez přihlášení, přezdívku, CSRF a Origin, hlídač, kategorii Novinky, odznak autora a správu.

**Vstupy, výsledek, účinky a meze:** Prostředí `prostredi()` bez AI a bez Brevo; zkušební přihlášení člena a autora přes `/forum/prihlaseni/zkouska`. Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Postupně ověří: GET `/forum` bez přihlášení vrátí 200. Člen bez přezdívky je z kategorie přesměrován na přezdívku (303); přezdívka autora mu vrátí 400, běžná 303. Formulář se špatným CSRF přesměruje na přihlášení (303), formulář s cizím Origin nebo s Origin „null“ a `cross-site` vrátí 403. Téma člena s HTML v textu se zobrazí escapované a bez odznaku autora. Druhé téma s e-mailovou adresou hlídač skryje pravidlem, anonym ho nevidí (404). Téma do Novinek vrátí členovi 400. Autor (správce) si vezme přezdívku autora; jeho odpověď má rámeček a odznak „Autor GlucoBite“ s odkazem na pravidla. Správa autorovi ukáže skryté téma s důvodem. Člen do Správy nesmí (403) a skrytý příspěvek pustit nesmí (403). Databáze v paměti; e-maily se neposílají (bez `BREVO_API_KEY`). Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `obsluzForum`, `akce`, `vSablone`, `zkusebni`, `chybaPrezdivky`, `posud` (jen pravidla bez AI) a stránky ze `stranky.js`. OAuth Google ani Facebook, Access JWT a skutečná D1 se nezkouší; zkušební přihlášení funguje jen mimo produkci.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-f612cca722cf6815"></a>
### `test::forum_upozorneni_emailem_jen_se_souhlasem`

**ID:** `SYMBOL-f612cca722cf6815` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:126`

```javascript
async () =>
```

Ověřuje upozornění e-mailem jen se souhlasem (0.93.0): připomenutí před uložením, jeden e-mail na téma, vypnutí odkazem a doplnění e-mailu novým přihlášením.

**Vstupy, výsledek, účinky a meze:** Prostředí s testovacím klíčem Brevo, tajemstvím fóra o 40 znacích, adresou správce a náhradou `FORUM_FETCH`, která jen ukládá odeslaná těla; syntetické e-maily v hlavičce Access (adresy se zde neopisují). Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Člen A: formulář přezdívky nabízí upozornění nezaškrtnuté; odeslání bez volby vrátí 200 s připomenutím, s rozhodnutím a souhlasem 303. Člen B upozornění odmítne: jeho e-mail v `uzivatele` je prázdný a žádná relace e-mail nemá. Téma člena A pošle jeden e-mail správci (předmět „Nové téma“, odesílatel adresa fóra). Odpověď člena B pošle členovi A e-mail „Nová odpověď: …“ bez textu odpovědi a s hlavičkou List-Unsubscribe na `/forum/upozorneni/vypnout`. Další odpověď před návštěvou tématu nic nepošle, po návštěvě ano. Odpověď člena A nepošle nic (B upozornění nemá, autor odpovědi nedostává). GET odkazu na vypnutí se jen zeptá, POST s podvrženým podpisem vrátí 400, platný POST vypne upozornění a smaže e-mail; další odpověď už nic nepošle. Zapnutí upozornění v Můj účet bez známého e-mailu přesměruje na zkušební přihlášení a nové přihlášení e-mail doplní. Vnořené funkce `FORUM_FETCH`, `prihlas`, `csrf` a `odpovez` jsou popsány zde (N3E-03). Databáze v paměti; síť jen přes náhradu `FORUM_FETCH`, nic se neodešle. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `posta.*`, `nastavUpozorneni`, odběry témat, `vypnoutZeMailu`, `zkusebni` a `zpracujEmail`. Brevo API ani doručení se neověřují.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-271d59b8b43c3257"></a>
### `test::forum_nahled_spravce_z_googlu_prevezme_prezdivku_zkusebniho_uctu`

**ID:** `SYMBOL-271d59b8b43c3257` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:205`

```javascript
async () =>
```

Ověřuje převzetí přezdívky zkušebního účtu správcem přihlášeným přes Google (0.95.0), jen v náhledu.

**Vstupy, výsledek, účinky a meze:** Prostředí náhledu a produkce; účty založené přímo funkcí `zalozNeboNajdi` a relace z `vytvorRelaci` (OAuth se nevolá). Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Zkušební autor si vezme přezdívku autora. Člen přihlášený přes Google stejné jméno bez diakritiky nedostane (400). Správce přes Google ho dostane (303); v databázi má přezdívku autora a zkušební účet dostal přezdívku „Zkušební“ s číslem účtu. V produkci s předem vloženým zkušebním účtem se nic nepřebírá (409). Databáze v paměti. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `zalozNeboNajdi`, `uvolniZkusebniPrezdivku`, `nastavPrezdivku`, `vytvorRelaci` a akci přezdívky. Napodobenina D1 nevrací `meta.changes` (viz `d1`).

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-b941a2657d62fb71"></a>
### `test::forum_spravce_smaze_tema_po_potvrzeni_clen_ne`

**ID:** `SYMBOL-b941a2657d62fb71` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:237`

```javascript
async () =>
```

Ověřuje smazání tématu správcem po potvrzení (0.96.0); člen mazat nesmí.

**Vstupy, výsledek, účinky a meze:** Prostředí náhledu; zkušební člen a autor. Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Člen založí téma a nahlásí jeho první příspěvek. Smazání členem vrátí 403. Správce vidí u tématu „Smazat téma…“; bez potvrzení dostane stránku s textem „Vrátit to nejde“ a téma zůstane; s potvrzením „Téma je smazané“ a v databázi nezůstane téma, jeho příspěvky, odběry ani nahlášení. Čtenář bez přihlášení pak dostane 404. Komentář „Čtenář i člen dostanou 404“ slibuje i kontrolu člena, kterou test nedělá (FIND-D3-2852). Databáze v paměti. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `smazTema`, `pocetPrispevkuTematu` a stránku `smazatTema`.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

<a id="symbol-74bcecfc868f074d"></a>
### `test::forum_spravce_smaze_prispevek_prepocita_tema_prvni_vede_na_tema`

**ID:** `SYMBOL-74bcecfc868f074d` · **Umístění:** `Web-GlucoBite/web2/test/forum.test.js:269`

```javascript
async () =>
```

Ověřuje smazání jednotlivého příspěvku správcem (0.97.0) s přepočtem tématu.

**Vstupy, výsledek, účinky a meze:** Prostředí náhledu; zkušební člen a autor s přezdívkami. Nic nevrací (Promise); výsledkem je úspěch nebo selhání testu. Člen založí téma, autor a člen odpovědí; člen označí druhou odpověď jako řešení, autor ji nahlásí; téma má 2 odpovědi. Smazání členem vrátí 403. Správce vidí „Smazat…“ jen u dvou odpovědí; bez potvrzení dostane otázku s textem příspěvku, s potvrzením 303: příspěvek zmizí, počet odpovědí je 1, řešení je zrušené a nahlášení jsou smazaná. Pokus smazat první příspěvek (je to téma) jen nabídne smazání celého tématu a nic nesmaže. Vnořená funkce `prihlas` a callback `map` jsou popsány zde (N3E-03). Databáze v paměti. Selhání asertace vyhodí výjimku a test selže.

**Návaznosti:** Spouští ho `node --test` (skript `test` v `web2/package.json`); v této dávce se nespouštěl. Kryje `smazPrispevek` a stránku `smazatPrispevek`. Přepočet poslední aktivity ani skrytí a puštění odpovědi (FIND-D3-2631) netestuje.

**Souvislosti:** [Průchod /api/bot a /forum](../../technika/web2-worker.md), [Worker webu2 a bot.js](web2-worker.md), [fórum](web2-forum.md).

## Stránky Astro fóra a pomocníka

Tyto stránky nemají vlastní funkce, a proto ani identitu symbolu. Popis odpovídá blobům na HEAD `3426e5f63`.

**`Web-GlucoBite/web2/src/pages/forum-sablona.astro`** (blob `9436d4d68fbf`, 17 řádků). Šablona fóra na adrese `/forum-sablona`. Bere údaje stránky `/forum` ze `stranky.ts` a mezi značky `GB-FORUM` dává výchozí text s odkazem na Kde hledat pomoc; na popsané revizi to bylo oznámení, že se fórum teprve chystá, od revize webu `aa94eae` (7. 12. 2026, před vydáním Sestavy 1.0.0) „Fórum se teď nepodařilo načíst. Zkuste to za chvíli, nebo: Kde hledat pomoc.“ Worker obsah mezi značkami nahradí stránkou fóra a zvenku šablonu nepustí (404). Bez databáze `FORUM` zůstane výchozí text. Produkční sitemap ji vynechává a `scripts/kontrola-dist.mjs` vyžaduje soubor `forum-sablona.html`, pokud jsou ve výstupu cesty fóra.

**`Web-GlucoBite/web2/src/pages/forum/pravidla.astro`** (blob `6252ac4151ee`, 64 řádků). Statická stránka Pravidla fóra (štítek „čeká na právníka“). Popisuje, jak poznat autora (rámeček a odznak přidává jen fórum podle ověřeného účtu, vyhrazené přezdívky, autor nikdy nežádá hesla ani klíče, upozornění chodí jen z adresy fóra na doméně projektu), co do fóra patří a nepatří (rady k léčbě a dávkování, osobní údaje, hesla a klíče, reklama), jak hlídač příspěvky skrývá a co fórum ukládá. Worker ji obsluhovat nechá (`obsluzForum` pro tuto cestu vrací `null`). Věta o ukládání e-mailu jen při zapnutí upozornění odpovídá kódu jen zčásti (FIND-D3-2632).

**`Web-GlucoBite/web2/src/pages/zeptat-se.astro`** (blob `b7e722004d2b`, 25 řádků). Vysvětlující stránka pomocníka: bublina vpravo dole, odpovědi jen z návodů webu, upozornění, že AI se může splést, odmítnutí dávkování a léčby, zákaz hesel a zdravotních údajů a zmínka o zpracování ve Workers AI. Odkaz „Otevřít pomocníka“ vede na tutéž adresu; když je `pomocnik.js` načtený, kliknutí otevře bublinu. Bez JavaScriptu stránka napíše, že pomocník ho potřebuje. Komentář ve frontmatteru „zatím jen náhled za zámkem“ popisuje plán nasazení, ne kód vkládání skriptu (FIND-D3-2850).

## Meze

Polohy, piny a popis platí k uvedené revizi webu. Fórum i pomocník se často mění (FIND-D3-1712). Rozpory, které čtení odhalilo, vede evidence nálezů: komentář „jen náhled“ v hlavičce `pomocnik.js` (FIND-D3-2850), další soubory webu2 bez identity (FIND-D3-2851) a komentář testu mazání tématu (FIND-D3-2852).
