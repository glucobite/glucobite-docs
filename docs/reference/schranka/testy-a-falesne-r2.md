# Přijímací schránka: testy a falešné R2

Testová část má 13 jednotek paměťového helperu a 67 jednotek testového zdroje. Obsahuje 43 samostatných it případů ve čtyřech describe skupinách, všechny pojmenované pomocníky i vlastní vnořené role. Všech 80 jednotek je popsáno jednotlivě. Falešné R2 se do produkčního modulu neimportuje. Jeho pevné datum, numerický cursor a synchronní paměťové změny nejsou vlastnostmi skutečné cloudové služby.

Všechny zdejší karty vycházejí z jednoho pasivního Babel AST nad přesnými snímky a z osobního čtení celých souborů. Vykonání funkcí, testů, HTTP nebo R2 neproběhlo. Čisté hlavičky níže jsou výňatky deklarace bez těla; samy nejsou samostatně spustitelnou ukázkou. Identifikátory rozlišují každou vlastní funkci, metodu, class a closure; anonymní role se podruhé jako nové symboly nepřičítají.

[Technický tok](../../technika/darovani-prijimaci-schranka.md) · [API](../../api/prijimaci-schranka.md) · [Provoz](../../provoz/prijimaci-schranka.md)

## Individuální definice

<a id="symbol-88988615ea0aed74"></a>

### 1. Napodobuje minimum bucket rozhraní pro syntetické testy přijímacího Workeru.

`FalesnyR2` · **SYMBOL-88988615ea0aed74** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 4–74.

```javascript
class FalesnyR2
```

**Účel:** Napodobuje minimum bucket rozhraní pro syntetické testy přijímacího Workeru.

**Vstupy:** Operace put/get/head/delete/list, vstupní bajty a metadata; žádný cloudový binding ani tajemství skutečného účtu.

**Výstup:** Testová instance s Map objektů a seznamem zaznamenaných operací.

**Postup:** Ukládá celé bajty v paměti, vrací omezená metadata a stránkuje seřazené klíče numerickým offsetem. Má jen vlastnosti skutečně používané zdejšími testy.

**Vedlejší účinky:** Mění pouze vlastní paměť a volani. Je to test_support_only; produkční src/index.js jej neimportuje.

**Chyby a meze:** Neověřuje reálné R2 limity, chyby, atomické podmínky, čas nahrání ani neprůhledný skutečný cursor. Úspěch s tímto helperem není cloudový průchod.

**Volající a návaznosti:** Testové prostredi vytváří novou instanci; třída ani žádný její test při dokumentaci nebyly spuštěny.

**Čas a souběh:** Metody mají async rozhraní pro caller await, ale běžné změny Map se dějí okamžitě v jednom procesu bez simulace cloudové latence.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-4200dd584211ba8a"></a>

### 2. Založí izolovanou paměťovou testovou schránku.

`FalesnyR2.constructor` · **SYMBOL-4200dd584211ba8a** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 5–8.

```javascript
constructor()
```

**Účel:** Založí izolovanou paměťovou testovou schránku.

**Vstupy:** Žádné parametry ani okolní úložiště.

**Výstup:** Nová instance s prázdnou Map objekty a prázdným polem volani.

**Postup:** Přiřadí dva nové kontejnery; nic nepřednačítá a nesdílí je s jinou instancí.

**Vedlejší účinky:** Dva lokální instance field zápisy.

**Chyby a meze:** Nedodává env ADMIN_TOKEN nebo limity; ty skládá testové prostredi. Nejde o vytvoření bucketu Cloudflare.

**Volající a návaznosti:** new FalesnyR2 v prostredi; následné testy kontrolují obsah a případně záznam volání.

**Čas a souběh:** Synchronní konstrukce; žádný přístup k hodinám nebo síti.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-8099328a38575786"></a>

### 3. Uloží syntetický objekt a zaznamená volání put.

`FalesnyR2.put` · **SYMBOL-8099328a38575786** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 10–22.

```javascript
async put(key, value, opts = {})
```

**Účel:** Uloží syntetický objekt a zaznamená volání put.

**Vstupy:** Key, string nebo hodnota převoditelná na Uint8Array a opts s customMetadata/httpMetadata, výchozí prázdný objekt.

**Výstup:** Promise výsledku _meta nově uloženého klíče.

**Postup:** Zapíše put do volani, string UTF-8 zakóduje, jinou hodnotu převede na Uint8Array. Uloží novou kopii bytes, mělké kopie metadata a pevné uploaded=2026-10-25T10:00Z, potom vrátí _meta.

**Vedlejší účinky:** Přepíše záznam Map pod stejným klíčem a rozšíří pole volani; neprovádí cloudové I/O.

**Chyby a meze:** Neimplementuje onlyIf, verze ani chyby kvóty. Neočekávaná hodnota může mít jiné chování Uint8Array nebo vyvolat chybu; bez místního catch.

**Volající a návaznosti:** Worker handleUpload/bumpQuota v syntetickém env a přímé naplnění 1003 řádků testu stránkování.

**Čas a souběh:** Async metoda bez vnitřního await; pevné datum neodpovídá času skutečného uploadu a není měřeným výkonem R2.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-be4506ead61c35cf"></a>

### 4. Složí omezený popis jednoho paměťového objektu.

`FalesnyR2._meta` · **SYMBOL-be4506ead61c35cf** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 24–28.

```javascript
_meta(key)
```

**Účel:** Složí omezený popis jednoho paměťového objektu.

**Vstupy:** Key a současná Map objekty.

**Výstup:** Null při nepřítomnosti, jinak key,size, kopie customMetadata a uploaded.

**Postup:** Map.get, kontrola absence a délka uloženého bytes pole. httpMetadata ani tělo do této struktury nepřenáší.

**Vedlejší účinky:** Jen vytvoření návratového objektu a mělké kopie customMetadata; samo nepřidává položku do volani.

**Chyby a meze:** uploaded zůstává referencí Date uloženou v Map; nejde o plnou neměnnou kopii reálného R2Object.

**Volající a návaznosti:** put, head, get a list.map pro jednotný testový tvar metadat.

**Čas a souběh:** Synchronní čtení okamžitého lokálního stavu; bez společného snapshotu více metod.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-eb6d8009bed3e090"></a>

### 5. Napodobí dotaz pouze na metadata existujícího testového klíče.

`FalesnyR2.head` · **SYMBOL-eb6d8009bed3e090** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 30–33.

```javascript
async head(key)
```

**Účel:** Napodobí dotaz pouze na metadata existujícího testového klíče.

**Vstupy:** Key v testové Map.

**Výstup:** Promise _meta, tedy metadata nebo null.

**Postup:** Nejprve zaznamená head s key a vrátí _meta bez načtení těla.

**Vedlejší účinky:** Rozšíří seznam volani; nemění uložený objekt.

**Chyby a meze:** Nesimuluje chybové odpovědi, latenci či metadata verze. Jeho null je jen absence v konkrétní Map.

**Volající a návaznosti:** Worker kontrola existence uploadu, donor delete a admin delete.

**Čas a souběh:** Async rozhraní bez vnitřního čekání. Nevytváří zámek mezi callerovým head a pozdějším put/delete.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-7dc620cdf4029109"></a>

### 6. Vrátí testové metadata a tři způsoby čtení uloženého obsahu.

`FalesnyR2.get` · **SYMBOL-7dc620cdf4029109** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 35–55.

```javascript
async get(key)
```

**Účel:** Vrátí testové metadata a tři způsoby čtení uloženého obsahu.

**Vstupy:** Key a Map objektů; ReadableStream, TextDecoder a Uint8Array z testového runtime.

**Výstup:** Promise null nebo objekt s _meta, body streamem, text() a arrayBuffer().

**Postup:** Zaznamená get, vyhledá objekt a zachytí jeho bytes. Vytvoří nový stream a dvě metody pracující nad zachycenými bajty.

**Vedlejší účinky:** Přidá get do volani a vytvoří stream; nic nesmaže ani nevolá na síť.

**Chyby a meze:** Nedodává podmíněné/range varianty R2 get ani chyby služby. Nový stream je jen syntetický producent jedné kopie bajtů.

**Volající a návaznosti:** Worker readQuota a admin GET object; vnořené start/text/arrayBuffer mají samostatné individuální karty.

**Čas a souběh:** Async obal bez vnitřního await. Zachycené bytes mohou přežít následné přepsání Map novým objektem; nejde o měřenou realitu R2.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-e3645412863f9b86"></a>

### 7. Naplní nový syntetický stream celým zachyceným objektem.

`FalesnyR2.get.start` · **SYMBOL-e3645412863f9b86** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 43–46.

```javascript
start(c)
```

**Účel:** Naplní nový syntetický stream celým zachyceným objektem.

**Vstupy:** ReadableStream controller c a bytes zachycené v get.

**Výstup:** Void po enqueue nové kopie Uint8Array a close.

**Postup:** Po založení streamu vloží jediný chunk a uzavře jej. Nečeká na síť nebo další události.

**Vedlejší účinky:** Mění pouze stav nového streamu.

**Chyby a meze:** Nemá vlastní catch nebo cancel/backpressure model. Chyba controlleru se řídí hostitelským streamem, který zde nebyl spuštěn.

**Volající a návaznosti:** ReadableStream v FalesnyR2.get; tato pojmenovaná ObjectMethod je jedna již zahrnutá raw jednotka.

**Čas a souběh:** Synchronní start callback. Jednochunkové čtení helperu není simulací všech skutečných fragmentací sítě.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-4ad78c403adbb3d1"></a>

### 8. Převede testové uložené bajty na text pro čtení počítadla.

`FalesnyR2.get.text` · **SYMBOL-4ad78c403adbb3d1** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 48–50.

```javascript
async text()
```

**Účel:** Převede testové uložené bajty na text pro čtení počítadla.

**Vstupy:** Bytes zachycené get a výchozí TextDecoder.

**Výstup:** Promise dekódovaného textu.

**Postup:** Vytvoří TextDecoder a decode nad zachyceným polem; bez dalšího přístupu k Map.

**Vedlejší účinky:** Jen alokace a převod v paměti; seznam volani se znovu nerozšiřuje.

**Chyby a meze:** Výchozí dekódování nevaliduje obsah počítadla; parseIntVar v readQuota jej interpretuje samostatně.

**Volající a návaznosti:** Worker readQuota přes objekt vrácený get.

**Čas a souběh:** Async obal bez dalšího čekání; neověřuje, že se mezitím Map nezměnila.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-fdbbfc21c428667a"></a>

### 9. Vrátí kopii testových bajtů jako ArrayBuffer.

`FalesnyR2.get.arrayBuffer` · **SYMBOL-fdbbfc21c428667a** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 51–53.

```javascript
async arrayBuffer()
```

**Účel:** Vrátí kopii testových bajtů jako ArrayBuffer.

**Vstupy:** Zachycené bytes z get.

**Výstup:** Promise bufferu nové kopie bajtového pole.

**Postup:** Použije bytes.slice().buffer, aby výsledek nebyl původní přímo uložené pole.

**Vedlejší účinky:** Vytvoří kopii v paměti, bez nového get záznamu.

**Chyby a meze:** Neprovádí ověření age, velikosti či integrity. Chyba alokace není místně zachycená.

**Volající a návaznosti:** Možní syntetičtí čtenáři get výsledku; běžný Worker admin GET vrací body stream.

**Čas a souběh:** Async obal s okamžitou kopií konkrétních zachycených bajtů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-8eb107fc24838782"></a>

### 10. Odstraní klíč z testové Map.

`FalesnyR2.delete` · **SYMBOL-8eb107fc24838782** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 57–60.

```javascript
async delete(key)
```

**Účel:** Odstraní klíč z testové Map.

**Vstupy:** Key, bez další podmínky nebo tokenu.

**Výstup:** Promise dokončení bez explicitní návratové hodnoty.

**Postup:** Zaznamená delete a zavolá Map.delete; její boolean výsledek nevrací.

**Vedlejší účinky:** Mění Map a seznam volani, žádné diskové ani cloudové mazání.

**Chyby a meze:** Chybějící klíč nevyvolá chybu. Autorizaci a rozlišení 404 zajišťují callerovy guardy, nikoli tento helper.

**Volající a návaznosti:** Worker donor delete a admin delete v syntetickém env.

**Čas a souběh:** Async metoda bez await, nesimuluje souběh nebo fyzické smazání všech kopií.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-a73a62490c39fe12"></a>

### 11. Sestaví jednu syntetickou stránku klíčů a metadat.

`FalesnyR2.list` · **SYMBOL-a73a62490c39fe12** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 62–73.

```javascript
async list({ prefix = "", cursor, limit = 1000 } = {})
```

**Účel:** Sestaví jednu syntetickou stránku klíčů a metadat.

**Vstupy:** Volitelný objekt prefix výchozí prázdný, cursor a limit výchozí 1000.

**Výstup:** Promise objects,truncated,cursor; cursor je numerický index jako string nebo undefined.

**Postup:** Zaznamená list s prefixem, vyfiltruje keys.startsWith, lexikograficky seřadí, cursor převede Number a vezme slice. Truncated porovná start+limit s délkou a mapuje _meta.

**Vedlejší účinky:** Jen záznam volání a pomocná pole; nic nemaže ani neposílá.

**Chyby a meze:** Nevaliduje libovolný cursor či limit. Skutečné R2 může vrátit menší stránku a má opaque cursor; tento model tyto vlastnosti nedokazuje.

**Volající a návaznosti:** Worker handleAdmin list; statický test naplní 1003 klíče a očekává 1000+3.

**Čas a souběh:** Async obal bez vnitřního await; jiné změny Map mezi dvěma voláními mění další stránku.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-e0f945e3a3dd66df"></a>

### 12. Vybere klíče syntetické stránky podle požadovaného prefixu.

`FalesnyR2.list.callback:[...this.objekty.keys()].filter:arg0` · **SYMBOL-e0f945e3a3dd66df** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 64–64.

```javascript
(k) =>
```

**Účel:** Vybere klíče syntetické stránky podle požadovaného prefixu.

**Vstupy:** Jeden key k a prefix zachycený list.

**Výstup:** Bool k.startsWith(prefix).

**Postup:** Neprovádí další whitelist namespace; pouze porovná začátek řetězce.

**Vedlejší účinky:** Žádná samostatná mutace; filter tvoří nové pole klíčů.

**Chyby a meze:** Očekává string klíč. Namespace d/r omezuje Worker před list; helper sám může vypsat q/.

**Volající a návaznosti:** Array.filter v FalesnyR2.list; role odkazuje na stejnou již zahrnutou raw closure.

**Čas a souběh:** Synchronní callback konkrétního lokálního výběru, nikoli R2 serverové filtrování.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-50bf955e7b28e0f3"></a>

### 13. Převede klíč vybrané testové stránky na omezená metadata.

`FalesnyR2.list.callback:strana.map:arg0` · **SYMBOL-50bf955e7b28e0f3** · `darovani-schranka/pomucky/falesny-r2.js`, řádky 69–69.

```javascript
(k) =>
```

**Účel:** Převede klíč vybrané testové stránky na omezená metadata.

**Vstupy:** Key k ze strana a aktuální instance this.

**Výstup:** Výsledek this._meta(k), v běžné synchronní konstrukci stránky nenull.

**Postup:** Přímo deleguje _meta pro každý vybraný klíč.

**Vedlejší účinky:** Jen nové objekty metadat; samo nic nepřidává do volani.

**Chyby a meze:** Nevynucuje úplný R2Object kontrakt a nevrací tělo ani httpMetadata.

**Volající a návaznosti:** Array.map ve výsledku FalesnyR2.list; samostatná role se podruhé nepřičítá jako nový symbol.

**Čas a souběh:** Synchronní mapování po výběru stránky; žádné vlastní čekání nebo kopírování Date do nové instance.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `636d8e2e5b243b75216b4638831f6b41468c9489a796c8a15c6088b2a8c607f8`.

<a id="symbol-2925ed740ec09d9e"></a>

### 14. Vytvoří nekryptografický testový soubor s řádky podobnými hlavičce age.

`falesnyAge` · **SYMBOL-2925ed740ec09d9e** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 26–33.

```javascript
function falesnyAge({ stanza = "-> X25519 dGVzdG92YWNpLXZ5bXlzbGVueQ", payload = 64, magic = "age-encryption.org/v1\n" } = {})
```

**Účel:** Vytvoří nekryptografický testový soubor s řádky podobnými hlavičce age.

**Vstupy:** Volitelné stanza, payload výchozí 64 a magic výchozí age v1; testový TextEncoder.

**Výstup:** Uint8Array hlavičky a požadovaného počtu deterministických payload bajtů.

**Postup:** Složí magic, stanzu, pevné fake body a fake MAC s LF, zakóduje, alokuje a doplní bajty vzorcem (i*37+11)&255.

**Vedlejší účinky:** Pouze syntetická pole v paměti, žádné šifrování, soubor ani soukromý klíč.

**Chyby a meze:** Nejde o skutečně dešifrovatelný age balíček. Chybné parametry mohou vyvolat alokační chybu; testhelper je nevaliduje.

**Volající a návaznosti:** Většina statických kontrol age/upload/admin; záměrné změny magic/stanza/payload tvoří negativní případy.

**Čas a souběh:** Synchronní deterministická syntetika bez náhodnosti. Stejné vstupy dávají stejné bajty, což není vlastnost skutečného šifrování.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-7a41f6ff6a61509d"></a>

### 15. Zabalí testové bajty do více chunků čitelného streamu.

`telo` · **SYMBOL-7a41f6ff6a61509d** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 35–43.

```javascript
function telo(bytes, kusy = 3)
```

**Účel:** Zabalí testové bajty do více chunků čitelného streamu.

**Vstupy:** Bytes a počet kusy výchozí 3.

**Výstup:** ReadableStream se start metodou produkující jednotlivé slice.

**Postup:** Velikost chunku stanoví max(1,ceil(bytes.length/kusy)) a předá producer start. Sám nežádá HTTP.

**Vedlejší účinky:** Vytvoří stream nad syntetickými daty.

**Chyby a meze:** Kusy nejsou samostatně validovány. Nejde o simulaci každé možné chyby či fragmentace skutečného requestu.

**Volající a návaznosti:** req předává do telo body vyhodnocené jako truthy, tedy i instanci Uint8Array o nulové délce; privacy test jej používá také přímo.

**Čas a souběh:** Synchronní konstrukce streamu; producer je popsán vlastní kartou a síťové čekání se nesimuluje.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-703c35dbb142f5a9"></a>

### 16. Naplní syntetický request stream po připravených částech.

`telo.start` · **SYMBOL-703c35dbb142f5a9** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 38–41.

```javascript
start(c)
```

**Účel:** Naplní syntetický request stream po připravených částech.

**Vstupy:** Controller c, bytes a velikost zachycené v telo.

**Výstup:** Void po enqueue všech slice a close.

**Postup:** For smyčkou postupuje od nuly po velikostech chunku a vloží každou kopii části pole. Nakonec uzavře stream.

**Vedlejší účinky:** Změní pouze stav testového streamu.

**Chyby a meze:** Nemá vlastní I/O chyby, zpoždění ani zrušovací hook. Velikost určuje callerův výpočet.

**Volající a návaznosti:** ReadableStream v telo; je to samostatná ObjectMethod, nikoli nový externí modul.

**Čas a souběh:** Všechna enqueue proběhnou synchronně v producer start; test tak neověřuje časovou latenci sítě.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-68d9ea257b23366e"></a>

### 17. Složí minimální request objekt pro přímé statické plány volání handle.

`req` · **SYMBOL-68d9ea257b23366e** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 45–52.

```javascript
function req(method, path, { headers = {}, body = null } = {})
```

**Účel:** Složí minimální request objekt pro přímé statické plány volání handle.

**Vstupy:** Method, path a volitelné headers/body; body výchozí null.

**Výstup:** Objekt method,url,Headers a stream body či null; nejde o platformní Request vytvořený skutečným fetch.

**Postup:** Použije nefunkční základ https://schranka.example.invalid a cestu, vytvoří Headers a pro truthy body zavolá telo.

**Vedlejší účinky:** Pouze testová konstrukce v paměti, žádný DNS ani HTTP.

**Chyby a meze:** Model neprovádí platformní normalizaci všech vlastností URL/requestu. Neobvyklé hlavičky mohou vyvolat chybu hostitelské Headers.

**Volající a návaznosti:** API, admin, health a routovací testy; zvláštní nečtení body/CF používá ručně vytvořené objekty místo req.

**Čas a souběh:** Synchronní pomocník, nezajišťuje životní cyklus skutečné cloudové žádosti.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-ed471048114bedce"></a>

### 18. Spočítá kanonický hash syntetického mazacího tokenu pro testové uploady.

`hashTokenu` · **SYMBOL-ed471048114bedce** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 54–56.

```javascript
async function hashTokenu(token)
```

**Účel:** Spočítá kanonický hash syntetického mazacího tokenu pro testové uploady.

**Vstupy:** Token string a sdílený testový enc TextEncoder.

**Výstup:** Promise hex SHA-256 UTF-8 textu přes produkční helper sha256Hex.

**Postup:** Zakóduje token a vrátí sha256Hex bez další úpravy malých/velkých písmen.

**Vedlejší účinky:** Jen kryptografický výpočet v případném testovém běhu, zde nevyvolaném.

**Chyby a meze:** Přebírá výjimky sha256Hex; helper sám nevaliduje syntax tokenu.

**Volající a návaznosti:** nahraj a konkrétní testové konstrukce hlavičky; data TOKEN jsou výslovně vymyšlená.

**Čas a souběh:** Async delegace. Není aktuálním HMAC odvozením tajemství skutečného dárce.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-6fd920e7214e6013"></a>

### 19. Vytvoří syntetické env s izolovaným falešným bucketem a možností přepsat nastavení.

`prostredi` · **SYMBOL-6fd920e7214e6013** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 60–62.

```javascript
function prostredi(extra = {})
```

**Účel:** Vytvoří syntetické env s izolovaným falešným bucketem a možností přepsat nastavení.

**Vstupy:** Extra objekt, výchozí prázdný; testové ADMIN a FalesnyR2.

**Výstup:** Objekt SCHRANKA,ADMIN_TOKEN,MAX_BYTES="4096",DAILY_QUOTA="0" s override extra.

**Postup:** Pokaždé vytvoří new FalesnyR2 a vloží výchozí hodnoty, pak spread extra může přepsat i bucket nebo admin tajemství.

**Vedlejší účinky:** Konstrukce paměťových referencí; nečte skutečný env nebo cloudový secret.

**Chyby a meze:** Výchozích 4096 bajtů a vypnutá kvóta jsou testová nastavení, nikoli produkční wrangler defaulty 25 MiB/500.

**Volající a návaznosti:** Všechny API/admin/privacy plány; kvótové scénáře explicitně mění DAILY_QUOTA.

**Čas a souběh:** Synchronní nová izolace při každém zavolání, bez persistentního stavu mezi env instancemi.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-8abb50db88cea693"></a>

### 20. Dodá deterministický další klíč syntetického testového uploadu.

`novyKlic` · **SYMBOL-8abb50db88cea693** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 65–68.

```javascript
function novyKlic()
```

**Účel:** Dodá deterministický další klíč syntetického testového uploadu.

**Vstupy:** Sdílená proměnná poradi začínající nulou.

**Výstup:** Hex řetězec doplněný zleva znakem c na délku 32 pro používaný rozsah testu.

**Postup:** Zvýší poradi a zavolá toString(16).padStart(32,c). Neprovádí náhodnost ani HMAC.

**Vedlejší účinky:** Mění pouze testový modulový čítač.

**Chyby a meze:** Při extrémním počtu volání padStart nezkracuje dlouhý text; běžný omezený test takovou hranici neřeší.

**Volající a návaznosti:** nahraj, ručně složené invalid/privacy requesty a kvótový helper pis.

**Čas a souběh:** Synchronní sdílené pořadí případného testového procesu. Není časem, dárcem ani skutečným pořadím serverových balíčků.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-94d40527625d2e2c"></a>

### 21. Složí syntetickou PUT žádost a přímo deleguje na handle.

`nahraj` · **SYMBOL-94d40527625d2e2c** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 70–76.

```javascript
async function nahraj(env, bytes, { cesta = "/v1/drop", hash, delka, klic } = {})
```

**Účel:** Složí syntetickou PUT žádost a přímo deleguje na handle.

**Vstupy:** Env, bytes a volitelná cesta výchozí /v1/drop, hash, delka a klic.

**Výstup:** Promise Response vrácené handle, nikoli výsledek sítě.

**Postup:** Připojí zadaný nebo novyKlic, content-type a délku jako string. Hash se vynechá jen při explicitním null, jinak zadaný nebo hashTokenu(TOKEN). Req zabalí bytes do streamu.

**Vedlejší účinky:** Případné testové hashování a paměťové Worker/fakeR2 účinky. Žádný reálný upload.

**Chyby a meze:** Delka přes nullish používá bytes.length, takže explicitní nula není automaticky opravena. Selhání helperů propaguje; Worker vrací své routované chyby.

**Volající a návaznosti:** Většina API/admin testů, které porovnávají status, metadata a mapový obsah.

**Čas a souběh:** Async vytvoření hash hlavičky před přímým voláním handle. Nepředává override deps, kvótový test má proto vlastní helper pis.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-411b5d78b9171ce9"></a>

### 22. Zaregistruje tematickou skupinu testových případů: Čisté guardy, pomocný klíč a admin token.

`describe:schranka_kontroly_age_2026_10_25` · **SYMBOL-411b5d78b9171ce9** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 78–140.

```javascript
() =>
```

**Účel:** Zaregistruje tematickou skupinu testových případů: Čisté guardy, pomocný klíč a admin token.

**Vstupy:** Registrátor node:test describe/it a definice 13 přímých it případů.

**Výstup:** Void při registraci; žádný souhrnný výsledek prošlo/neprošlo se z této funkce nevrací.

**Postup:** Zavolá it s jednotlivými jmény a callbacky. Vnořené vlastní role mají samostatné raw jednotky a nezvyšují počet it případů.

**Vedlejší účinky:** Pouze registrace případných testů při testovém importu; v dokumentaci se testový modul neimportoval.

**Chyby a meze:** Chyba registrace by propagovala do test runneru; samotná přítomnost describe nedokládá vykonání žádného tvrzení.

**Volající a návaznosti:** Node test runner při načtení testového souboru; patří sem přesně 13 přímých pojmenovaných it callbacků.

**Čas a souběh:** Synchronní skupinová registrace. Async vlastnosti, sdílená console/poradi a jejich limity se popisují u jednotlivých případů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-e0000519fdded887"></a>

### 23. Zachytí přijetí syntetické hlavičky místním strukturálním filtrem.

`describe:schranka_kontroly_age_2026_10_25.it:platna_age_hlavicka_projde_2026_10_25` · **SYMBOL-e0000519fdded887** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 79–81.

```javascript
() =>
```

**Účel:** Zachytí přijetí syntetické hlavičky místním strukturálním filtrem.

**Vstupy:** Výchozí syntetika s fake stanzou, fake MAC a 64 bajty payloadu.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Strukturální filtr vrátí true.

**Postup:** Vytvoří falesnyAge a porovná výsledek checkAgeHeader s true.

**Vedlejší účinky:** Pouze paměťové pole bajtů.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: falesnyAge, checkAgeHeader, assert.equal.

**Čas a souběh:** Synchronní případ; skutečné dešifrování se nezkouší.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-5728b01604707c46"></a>

### 24. Odliší odmítnutý armored text od přijímaného binárního magic.

`describe:schranka_kontroly_age_2026_10_25.it:armored_age_neprojde_2026_10_25` · **SYMBOL-5728b01604707c46** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 82–85.

```javascript
() =>
```

**Účel:** Odliší odmítnutý armored text od přijímaného binárního magic.

**Vstupy:** Armored BEGIN/END AGE text s Base64 tělem.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Filtr vrátí false.

**Postup:** Text zakóduje přes enc a předá binárnímu filtru.

**Vedlejší účinky:** Pouze syntetické bytes.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: enc, checkAgeHeader, assert.equal.

**Čas a souběh:** Synchronní, bez age dekodéru.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-82eb178047ed2487"></a>

### 25. Vymezí projektový požadavek alespoň jedné X25519 stanzové předpony.

`describe:schranka_kontroly_age_2026_10_25.it:bez_stanzy_x25519_neprojde_2026_10_25` · **SYMBOL-82eb178047ed2487** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 86–88.

```javascript
() =>
```

**Účel:** Vymezí projektový požadavek alespoň jedné X25519 stanzové předpony.

**Vstupy:** Syntetická stanza scrypt místo X25519.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Filtr vrátí false.

**Postup:** Změní parametrem jen stanzu a porovná false.

**Vedlejší účinky:** Pouze vytvoření jiného pole.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: falesnyAge, checkAgeHeader.

**Čas a souběh:** Synchronní; vymezuje projektový filtr, nikoli obecnou neplatnost scrypt v age.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-fbd233631a1b5653"></a>

### 26. Požaduje zakončovací řádek před payloadem.

`describe:schranka_kontroly_age_2026_10_25.it:bez_radku_mac_neprojde_2026_10_25` · **SYMBOL-fbd233631a1b5653** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 89–92.

```javascript
() =>
```

**Účel:** Požaduje zakončovací řádek před payloadem.

**Vstupy:** Magic a X25519 stanza bez zakončovacího řádku MAC.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Filtr vrátí false.

**Postup:** Zakóduje sestavený text a ověří odmítnutí chybějícího zakončení.

**Vedlejší účinky:** Jen konstrukce bytes.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: enc, checkAgeHeader.

**Čas a souběh:** Synchronní; neověřuje autenticitu nebo správnou délku existující MAC.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-bd62a52d02acb12e"></a>

### 27. Zachytí přísné rozpoznání aktuálního magic v1.

`describe:schranka_kontroly_age_2026_10_25.it:spatna_verze_magic_neprojde_2026_10_25` · **SYMBOL-bd62a52d02acb12e** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 93–95.

```javascript
() =>
```

**Účel:** Zachytí přísné rozpoznání aktuálního magic v1.

**Vstupy:** Magic age-encryption.org/v2 s LF.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Filtr vrátí false.

**Postup:** Sestaví falesnyAge s odlišnou verzí a assertuje false.

**Vedlejší účinky:** Pouze syntetika.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: falesnyAge, checkAgeHeader.

**Čas a souběh:** Synchronní; kontroluje přísnou rovnost magic.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-d1f0da98254e50dc"></a>

### 28. Požaduje minimální délku části za hlavičkou.

`describe:schranka_kontroly_age_2026_10_25.it:prilis_kratky_payload_neprojde_2026_10_25` · **SYMBOL-d1f0da98254e50dc** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 96–98.

```javascript
() =>
```

**Účel:** Požaduje minimální délku části za hlavičkou.

**Vstupy:** Syntetická hlavička a jen 10 bajtů payloadu.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Filtr vrátí false.

**Postup:** Změní payload parametr a porovná odmítnutí pod hranicí 32 bajtů.

**Vedlejší účinky:** Paměťová alokace malého pole.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: falesnyAge, checkAgeHeader.

**Čas a souběh:** Synchronní délkový případ, bez ověření tagu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-83bbf90cdf7aef86"></a>

### 29. Odmítne obsah bez očekávaného magic.

`describe:schranka_kontroly_age_2026_10_25.it:nahodny_soubor_neprojde_2026_10_25` · **SYMBOL-83bbf90cdf7aef86** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 99–101.

```javascript
() =>
```

**Účel:** Odmítne obsah bez očekávaného magic.

**Vstupy:** Ne-age text s počátkem připomínajícím ZIP.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Filtr vrátí false.

**Postup:** Zakóduje jiný formát a porovná výsledek.

**Vedlejší účinky:** Jen textové bytes.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: enc, checkAgeHeader.

**Čas a souběh:** Synchronní; není vyčerpávající fuzzing.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-712f2e93aedda668"></a>

### 30. Zachytí základní prioritu a rovnost délkového guardu.

`describe:schranka_kontroly_age_2026_10_25.it:content_length_kontroly_2026_10_25` · **SYMBOL-712f2e93aedda668** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 102–107.

```javascript
() =>
```

**Účel:** Zachytí základní prioritu a rovnost délkového guardu.

**Vstupy:** Limit 100 bajtů, hlavičky null, abc, 101 a 100.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První dvě 411 missing_length, třetí 413 too_large, poslední ok s délkou 100.

**Postup:** Čtyři deepEqual nad úplnými návratovými objekty.

**Vedlejší účinky:** Žádné čtení streamu nebo bucketu.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: checkContentLength, assert.deepEqual.

**Čas a souběh:** Synchronní; nula a všechny okrajové textové formáty tímto případem pokryty nejsou.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-b57880fbc12c7ff8"></a>

### 31. Zachytí normalizaci a odmítnutí tvaru mazacího hashe.

`describe:schranka_kontroly_age_2026_10_25.it:delete_hash_jen_hex64_2026_10_25` · **SYMBOL-b57880fbc12c7ff8** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 108–113.

```javascript
() =>
```

**Účel:** Zachytí normalizaci a odmítnutí tvaru mazacího hashe.

**Vstupy:** 64 velkých hex znaků, prefix sha256, 62 hex znaků a null.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První vstup se převede na 64 malých hex znaků; ostatní vrátí null.

**Postup:** Čtyři porovnání normalizeDeleteHash.

**Vedlejší účinky:** Jen převod a test řetězců.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: normalizeDeleteHash, assert.equal.

**Čas a souběh:** Synchronní; není testem tokenu vůči hashi.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-a81f38b65ea26354"></a>

### 32. Zachytí délku/tvar pomocného náhodného klíče a odlišnost dvou vzorků.

`describe:schranka_kontroly_age_2026_10_25.it:klic_objektu_ma_128_bitu_2026_10_25` · **SYMBOL-a81f38b65ea26354** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 114–119.

```javascript
() =>
```

**Účel:** Zachytí délku/tvar pomocného náhodného klíče a odlišnost dvou vzorků.

**Vstupy:** Dvě volání newObjectKey s prefixem d/.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Oba výsledky mají d/32hex a nejsou shodné.

**Postup:** Dvě regex kontroly a notEqual; tvrzení není důkazem absolutní bezkoliznosti.

**Vedlejší účinky:** Použití náhodnosti jen v případném testu.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: newObjectKey, assert.match, assert.notEqual.

**Čas a souběh:** Synchronní dva vzorky; routovaný upload helper nevolá.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-ff97156d3f6d20f2"></a>

### 33. Zachytí místní výchozí limit a fallback neplatné konfigurace.

`describe:schranka_kontroly_age_2026_10_25.it:vychozi_max_bytes_25_mib_2026_10_25` · **SYMBOL-ff97156d3f6d20f2** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 120–124.

```javascript
() =>
```

**Účel:** Zachytí místní výchozí limit a fallback neplatné konfigurace.

**Vstupy:** Prázdné env a env s neplatným MAX_BYTES.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Oba výstupy odpovídají konstantě 25*1024*1024 bajtů.

**Postup:** Porovná maxBytes, DEFAULT_MAX_BYTES a výslovný násobek.

**Vedlejší účinky:** Žádná velká alokace nebo upload.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: maxBytes, DEFAULT_MAX_BYTES.

**Čas a souběh:** Synchronní; neověřuje reálnou paměť nebo výkon Workeru.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-f1ca8f2a22c8f5d5"></a>

### 34. Zachytí fail-closed guard a přesný schématický Bearer.

`describe:schranka_kontroly_age_2026_10_25.it:admin_bez_nastaveneho_tokenu_vzdy_odmitne_2026_10_25` · **SYMBOL-f1ca8f2a22c8f5d5** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 125–131.

```javascript
() =>
```

**Účel:** Zachytí fail-closed guard a přesný schématický Bearer.

**Vstupy:** Chybějící, prázdný a krátký admin token; správný syntetický Bearer a Basic alternativa.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První tři false, správný Bearer true, Basic false.

**Postup:** Pět equal nad isAdmin s vymezenými kombinacemi.

**Vedlejší účinky:** Jen porovnání vymyšlených řetězců.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: isAdmin, ADMIN.

**Čas a souběh:** Synchronní bez měření času nebo rate limitu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-ea2932df580a2ee6"></a>

### 35. Vymezí normalizaci donor delete namespace.

`describe:schranka_kontroly_age_2026_10_25.it:cesta_mazani_prijme_lomitko_i_kodovane_2026_10_25` · **SYMBOL-ea2932df580a2ee6** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 132–139.

```javascript
() =>
```

**Účel:** Vymezí normalizaci donor delete namespace.

**Vstupy:** Holý hex, d/hex, d%2Fhex, r/hex a d/../hex.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První tři vrátí d/hex; ostatní null.

**Postup:** Pět porovnání jednoho pevného 32znakového identifikátoru.

**Vedlejší účinky:** Žádné mazání.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: parseDropKeyFromPath.

**Čas a souběh:** Synchronní; platformní URL normalizace se skutečně nevolá.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-dc6c08d3ec9a859d"></a>

### 36. Zaregistruje tematickou skupinu testových případů: Upload, donor delete, routování a sekvenční denní kvóta.

`describe:schranka_api_2026_10_25` · **SYMBOL-dc6c08d3ec9a859d** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 142–369.

```javascript
() =>
```

**Účel:** Zaregistruje tematickou skupinu testových případů: Upload, donor delete, routování a sekvenční denní kvóta.

**Vstupy:** Registrátor node:test describe/it a definice 20 přímých it případů.

**Výstup:** Void při registraci; žádný souhrnný výsledek prošlo/neprošlo se z této funkce nevrací.

**Postup:** Zavolá it s jednotlivými jmény a callbacky. Vnořené vlastní role mají samostatné raw jednotky a nezvyšují počet it případů.

**Vedlejší účinky:** Pouze registrace případných testů při testovém importu; v dokumentaci se testový modul neimportoval.

**Chyby a meze:** Chyba registrace by propagovala do test runneru; samotná přítomnost describe nedokládá vykonání žádného tvrzení.

**Volající a návaznosti:** Node test runner při načtení testového souboru; patří sem přesně 20 přímých pojmenovaných it callbacků.

**Čas a souběh:** Synchronní skupinová registrace. Async vlastnosti, sdílená console/poradi a jejich limity se popisují u jednotlivých případů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-6bac208abc7d62a1"></a>

### 37. Zachytí JSON tvar zdravotní odpovědi Workeru.

`describe:schranka_api_2026_10_25.it:health_vrati_verzi_a_limit_2026_10_25` · **SYMBOL-6bac208abc7d62a1** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 143–147.

```javascript
async () =>
```

**Účel:** Zachytí JSON tvar zdravotní odpovědi Workeru.

**Vstupy:** GET /v1/health a testové MAX_BYTES=4096.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 200 s ok=true, version=0.1.0 a max_bytes=4096.

**Postup:** Await handle, status a deepEqual dekódovaného JSON.

**Vedlejší účinky:** Pouze Response; bucket není zkoušen.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: req, prostredi, handle, Response.json.

**Čas a souběh:** Async sekvenční plán, bez cloudové žádosti.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-6bfef2a666734a57"></a>

### 38. Vymezí uložené bytes a omezená vlastní metadata datového daru.

`describe:schranka_api_2026_10_25.it:upload_ulozi_objekt_s_metadaty_2026_10_25` · **SYMBOL-6bfef2a666734a57** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 149–160.

```javascript
async () =>
```

**Účel:** Vymezí uložené bytes a omezená vlastní metadata datového daru.

**Vstupy:** Syntetické age a pevný 32hex klíč v testovém env.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 201 a d/klíč; přesně delete_hash/kind metadata a shodné bytes.

**Postup:** Po nahraj a JSON načte Map objekt a porovná metadata, jejich jména a celý obsah.

**Vedlejší účinky:** Jeden paměťový put; kvóta testového env je vypnutá.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, hashTokenu, FalesnyR2.objekty.

**Čas a souběh:** Async sekvenční, bez souběhu nebo selhání po put.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-0c06ca348a3a3952"></a>

### 39. Oddělí odvolací namespace od datového.

`describe:schranka_api_2026_10_25.it:odvolani_jde_pod_prefix_r_2026_10_25` · **SYMBOL-0c06ca348a3a3952** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 162–170.

```javascript
async () =>
```

**Účel:** Oddělí odvolací namespace od datového.

**Vstupy:** Upload /v1/revoke s pevným klíčem a syntetickým age.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 201 s r/klíčem a kind=revocation.

**Postup:** Po uploadu načte key a porovná metadata Map.

**Vedlejší účinky:** Jeden paměťový odvolací objekt; žádná výzkumná DB.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, prostredi, FalesnyR2.objekty.

**Čas a souběh:** Async jeden pokus, bez zpracování odvolání příjemcem.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-aa9acdd9c4ca76f8"></a>

### 40. Vymezí sekvenční ochranu existujícího klíče a oddělení namespace.

`describe:schranka_api_2026_10_25.it:existujici_klic_409_a_neprepise_2026_10_25` · **SYMBOL-aa9acdd9c4ca76f8** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 172–183.

```javascript
async () =>
```

**Účel:** Vymezí sekvenční ochranu existujícího klíče a oddělení namespace.

**Vstupy:** Dva různé payloady pod stejným d/klíčem a následný r/stejnýklíč.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První 201, druhý 409 exists s původními bytes, odvolání 201.

**Postup:** Postupně provede tři uploady a mezi nimi porovná uložený obsah.

**Vedlejší účinky:** Dva různé mapové objekty d/r; druhý d se v tomto pořadí nepřepíše.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, falesnyAge, FalesnyR2.objekty.

**Čas a souběh:** Async sekvenční případ; atomická ochrana současných put se nezkouší.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-73f430bfeb82d883"></a>

### 41. Odmítne špatný upload klíč ještě před zápisem.

`describe:schranka_api_2026_10_25.it:neplatny_klic_400_bad_key_2026_10_25` · **SYMBOL-73f430bfeb82d883** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 185–198.

```javascript
async () =>
```

**Účel:** Odmítne špatný upload klíč ještě před zápisem.

**Vstupy:** Velký hex, krátký/dlouhý hex, d%2F prefix, nehex, chybějící klíč a vnořený d/klíč.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Každý pokus 400 bad_key a Map zůstane prázdná.

**Postup:** Projde pět klíčů helperem a dvě další cesty vytvoří ručně.

**Vedlejší účinky:** Jen odmítnuté testové žádosti.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, req, handle, FalesnyR2.objekty.

**Čas a souběh:** Async série bez síťové URL.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-dd617b400a32ae49"></a>

### 42. Prokáže záměr časné existence větve bez přístupu body v konkrétním plánu.

`describe:schranka_api_2026_10_25.it:existujici_klic_409_bez_cteni_tela_2026_10_25` · **SYMBOL-dd617b400a32ae49** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 200–219.

```javascript
async () =>
```

**Účel:** Prokáže záměr časné existence větve bez přístupu body v konkrétním plánu.

**Vstupy:** Existující klíč a body getter se sledováním cteno.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 409 a cteno=false.

**Postup:** Nejdřív nahraje objekt, potom ručním requestem kontroluje status a sentinel.

**Vedlejší účinky:** První put, následně jen head, pokud se plán chová dle očekávání.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, handle, vlastní body getter.

**Čas a souběh:** Async sekvence; getter nebyl při dokumentaci vyvolán.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-587160df74054a8c"></a>

### 43. Označí nepřípustné čtení těla při již existujícím klíči.

`describe:schranka_api_2026_10_25.it:existujici_klic_409_bez_cteni_tela_2026_10_25.get:body` · **SYMBOL-587160df74054a8c** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 210–213.

```javascript
get body()
```

**Účel:** Označí nepřípustné čtení těla při již existujícím klíči.

**Vstupy:** Zachycený cteno=false v konkrétním konfliktovém testu.

**Výstup:** Null po nastavení cteno=true.

**Postup:** Při přístupu k body změní sentinel; samotné vytvoření request objektu getter nespustí.

**Vedlejší účinky:** Jen změna lokálního sentinel stavu.

**Chyby a meze:** Nemá vlastní výjimku; test očekává, že se getter vůbec nevyvolá.

**Volající a návaznosti:** handleUpload pouze pokud se dostane ke čtení body, nadřazený test očekává 409 dříve.

**Čas a souběh:** Synchronní getter, samostatně součást raw počtu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-3939f32d24534ff0"></a>

### 44. Vymezí nepovinný mazací hash odvolání.

`describe:schranka_api_2026_10_25.it:odvolani_bez_delete_hash_projde_2026_10_25` · **SYMBOL-3939f32d24534ff0** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 221–225.

```javascript
async () =>
```

**Účel:** Vymezí nepovinný mazací hash odvolání.

**Vstupy:** Revoke upload s explicitním hash=null.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 201.

**Postup:** Helper vynechá hlavičku a případ zkontroluje status.

**Vedlejší účinky:** Jeden r/objekt bez mazacího hashe.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, prostredi.

**Čas a souběh:** Async jeden pokus; neověřuje donor delete odvolání.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-423e32a49b9cbdfc"></a>

### 45. Vyžaduje hash u datového daru.

`describe:schranka_api_2026_10_25.it:drop_bez_delete_hash_400_2026_10_25` · **SYMBOL-423e32a49b9cbdfc** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 227–233.

```javascript
async () =>
```

**Účel:** Vyžaduje hash u datového daru.

**Vstupy:** Drop upload s explicitním hash=null.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 400 bad_delete_hash a nulový počet Map objektů.

**Postup:** Po await porovná status, JSON code a velikost Map.

**Vedlejší účinky:** Žádný úspěšný put.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, prostredi, FalesnyR2.objekty.

**Čas a souběh:** Async odmítnutí před čtením body.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-51c817d2294de108"></a>

### 46. Zachytí odmítnutí body, které nesplní strukturální age filtr.

`describe:schranka_api_2026_10_25.it:neni_age_400_a_nic_neulozi_2026_10_25` · **SYMBOL-51c817d2294de108** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 235–243.

```javascript
async () =>
```

**Účel:** Zachytí odmítnutí body, které nesplní strukturální age filtr.

**Vstupy:** Dostatečně dlouhá ne-age věta jako bytes.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 400 not_age, message je řetězec a Map je prázdná.

**Postup:** Zakóduje text, volá nahraj a porovná status/kód/typ i Map.

**Vedlejší účinky:** Čtení testového streamu bez uložení.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: enc, nahraj, FalesnyR2.objekty.

**Čas a souběh:** Async s vypnutou testovou kvótou; není plnou validací age.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-ef2897a47e533220"></a>

### 47. Požaduje deklarovanou délku před čtením body.

`describe:schranka_api_2026_10_25.it:chybi_content_length_411_2026_10_25` · **SYMBOL-ef2897a47e533220** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 245–253.

```javascript
async () =>
```

**Účel:** Požaduje deklarovanou délku před čtením body.

**Vstupy:** Ručně sestavený PUT s hashem, body a bez Content-Length.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 411 missing_length.

**Postup:** Volá req/handle a porovná status i JSON kód.

**Vedlejší účinky:** Žádný úspěšný put.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: req, novyKlic, hashTokenu, handle.

**Čas a souběh:** Async plán; skutečný transport bez hlavičky neověřen.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-7bca54d8a090f20b"></a>

### 48. Požaduje odmítnutí nadlimitní deklarace bez čtení streamu.

`describe:schranka_api_2026_10_25.it:prilis_velky_podle_hlavicky_413_bez_cteni_tela_2026_10_25` · **SYMBOL-7bca54d8a090f20b** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 255–273.

```javascript
async () =>
```

**Účel:** Požaduje odmítnutí nadlimitní deklarace bez čtení streamu.

**Vstupy:** Content-Length=5000 proti limitu 4096 a body getter se sentinelem.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 413 a cteno=false.

**Postup:** Předá platný hash, volá handle a porovná status i nečtení těla.

**Vedlejší účinky:** Žádný body read nebo put.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: handle, hashTokenu, vlastní body getter.

**Čas a souběh:** Async kvůli hash/handle; velké tělo se nevytváří.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-9ef9d51d2f75cf63"></a>

### 49. Označí nepřípustné čtení těla při nadlimitní deklarované délce.

`describe:schranka_api_2026_10_25.it:prilis_velky_podle_hlavicky_413_bez_cteni_tela_2026_10_25.get:body` · **SYMBOL-9ef9d51d2f75cf63** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 263–266.

```javascript
get body()
```

**Účel:** Označí nepřípustné čtení těla při nadlimitní deklarované délce.

**Vstupy:** Cteno=false v testu limitu 5000 proti 4096.

**Výstup:** Null po nastavení cteno=true.

**Postup:** Getter mění sentinel jen při reálném přístupu k vlastnosti body.

**Vedlejší účinky:** Lokální změna cteno; žádný stream nebo síť.

**Chyby a meze:** Test má odmítnout 413 dříve a tento getter nevolat; zde neprovedeno.

**Volající a návaznosti:** handleUpload po vstupních guardech, pokud by byly nesprávně přeskočeny.

**Čas a souběh:** Synchronní getter odděleného testového requestu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-351f3284be6d58b5"></a>

### 50. Odmítne stream přesahující přiznanou délku.

`describe:schranka_api_2026_10_25.it:lzive_content_length_mensi_nez_telo_413_2026_10_25` · **SYMBOL-351f3284be6d58b5** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 275–281.

```javascript
async () =>
```

**Účel:** Odmítne stream přesahující přiznanou délku.

**Vstupy:** Syntetika s 200 bajty payloadu a deklarovanou délkou 100.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 413 a prázdná Map.

**Postup:** Čtení více chunků má přesáhnout deklaraci, potom se kontroluje status a absence objektu.

**Vedlejší účinky:** Čtení a pokus cancel testového readeru, bez put.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, falesnyAge, FalesnyR2.objekty.

**Čas a souběh:** Async fragmentovaný stream, bez síťového časování.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-b2d7c94f989a8b88"></a>

### 51. Odmítne stream kratší než přiznaná délka.

`describe:schranka_api_2026_10_25.it:lzive_content_length_vetsi_nez_telo_411_2026_10_25` · **SYMBOL-b2d7c94f989a8b88** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 283–289.

```javascript
async () =>
```

**Účel:** Odmítne stream kratší než přiznaná délka.

**Vstupy:** Výchozí syntetika a přiznaná délka o 50 bajtů větší.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 411 a prázdná Map.

**Postup:** Po EOF má guard odmítnout neshodnou délku; případ kontroluje status a Map.

**Vedlejší účinky:** Čtení těla bez put.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, falesnyAge, FalesnyR2.objekty.

**Čas a souběh:** Async EOF plán bez skutečného timeoutu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-0d066e6acdb36710"></a>

### 52. Vymezí routovací statusy jednotlivých nepovolených operací.

`describe:schranka_api_2026_10_25.it:spatna_metoda_405_neznama_cesta_404_2026_10_25` · **SYMBOL-0d066e6acdb36710** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 291–300.

```javascript
async () =>
```

**Účel:** Vymezí routovací statusy jednotlivých nepovolených operací.

**Vstupy:** GET drop bez/s klíčem, DELETE revoke, POST health a GET /nic.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První čtyři 405; neznámá cesta 404 not_found.

**Postup:** Pět volání handle; poslední kontroluje i JSON code.

**Vedlejší účinky:** Žádné úspěšné bucket mutace.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: req, handle, prostredi.

**Čas a souběh:** Async sekvenční výběr, nikoli všechny kombinace metod/cest.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-d1b1523a4c9fac53"></a>

### 53. Zachytí úspěšnou donor delete cestu pro přítomný objekt.

`describe:schranka_api_2026_10_25.it:smazani_spravnym_tokenem_204_2026_10_25` · **SYMBOL-d1b1523a4c9fac53** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 302–308.

```javascript
async () =>
```

**Účel:** Zachytí úspěšnou donor delete cestu pro přítomný objekt.

**Vstupy:** Přednahraný datový objekt a správný syntetický TOKEN.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 204 a objekt v Map již není.

**Postup:** Upload, přečtení key, DELETE a kontrola Map.has.

**Vedlejší účinky:** Paměťový put a následný delete.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, req, handle, TOKEN.

**Čas a souběh:** Async sekvence bez souběžného přepsání.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-965b951078707c40"></a>

### 54. Vymezí kompatibilní i kanonické mazací otisky.

`describe:schranka_api_2026_10_25.it:smazani_prijme_i_hash_z_bajtu_tokenu_2026_10_25` · **SYMBOL-965b951078707c40** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 310–316.

```javascript
async () =>
```

**Účel:** Vymezí kompatibilní i kanonické mazací otisky.

**Vstupy:** 32 bajtů 0xa1, odpovídající hex TOKEN a odlišný b2 token.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Správný token vyhoví oběma hash variantám; jiný nevyhoví.

**Postup:** Vypočítá dva očekávané otisky a provede tři porovnání deleteTokenMatches.

**Vedlejší účinky:** Jen potenciální digesty, bez bucket delete.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: sha256Hex, deleteTokenMatches, hashTokenu.

**Čas a souběh:** Async plán kryptografických helperů, zde neprovedený.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-f8d84df1a1e02747"></a>

### 55. Požaduje shodný status a tělo několika odmítnutých delete důvodů.

`describe:schranka_api_2026_10_25.it:smazani_spatnym_tokenem_i_neexistujici_stejna_404_2026_10_25` · **SYMBOL-f8d84df1a1e02747** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 318–334.

```javascript
async () =>
```

**Účel:** Požaduje shodný status a tělo několika odmítnutých delete důvodů.

**Vstupy:** Existující objekt se špatným/chybějícím tokenem a jiný neexistující klíč.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Všechny 404 se stejným tělem; původní objekt zůstává.

**Postup:** Tři delete, porovnání status/text, Set velikosti jedna a Map existence.

**Vedlejší účinky:** Head a digest podle větve, bez úspěšného mazání.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, req, handle, FalesnyR2.objekty.

**Čas a souběh:** Async sekvenční; dobu trvání větví neporovnává.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-b929e80d0592501c"></a>

### 56. Chrání odvolací namespace před donor drop delete cestou.

`describe:schranka_api_2026_10_25.it:odvolani_nejde_smazat_pres_drop_2026_10_25` · **SYMBOL-b929e80d0592501c** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 336–342.

```javascript
async () =>
```

**Účel:** Chrání odvolací namespace před donor drop delete cestou.

**Vstupy:** Přednahrané r/odvolání a pokus DELETE přes drop cestu.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 404 a r/objekt zůstane.

**Postup:** Získá key, předá jej do donor drop delete a porovná stav Map.

**Vedlejší účinky:** Odvolací put a odmítnutí bez delete.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, req, handle.

**Čas a souběh:** Async sekvence, bez skutečného odvolání výzkumných dat.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-32e07586542c12dc"></a>

### 57. Vymezí sekvenční kvótu a přechod na další UTC den.

`describe:schranka_api_2026_10_25.it:denni_kvota_429_2026_10_25` · **SYMBOL-32e07586542c12dc** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 344–362.

```javascript
async () =>
```

**Účel:** Vymezí sekvenční kvótu a přechod na další UTC den.

**Vstupy:** Kvóta dva, pevný UTC den 25.10. a potom začátek 26.10.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Dvě 201, třetí 429 quota_exceeded, další den opět 201.

**Postup:** Tři await helperu pis a poslední samostatný request s next-day now.

**Vedlejší účinky:** Paměťové objekty a q/počítadla dvou dnů.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: prostredi, falesnyAge, hashTokenu, handle, den/pis/now.

**Čas a souběh:** Async čtyři sekvenční pokusy; souběžné překročení netestuje.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-56ba6745fd6df65b"></a>

### 58. Dodá pevné hodiny pro první den sekvenčního kvótového testu.

`describe:schranka_api_2026_10_25.it:denni_kvota_429_2026_10_25.den` · **SYMBOL-56ba6745fd6df65b** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 346–346.

```javascript
() =>
```

**Účel:** Dodá pevné hodiny pro první den sekvenčního kvótového testu.

**Vstupy:** Žádný parametr; doslovný UTC čas 2026-10-25T12:00:00Z.

**Výstup:** Nová Date stejného okamžiku při každém volání.

**Postup:** Vrátí konstrukci Date z pevného stringu.

**Vedlejší účinky:** Pouze testový čas v paměti.

**Chyby a meze:** Neprokazuje synchronizaci skutečných hodin.

**Volající a návaznosti:** Deps.now v helperu pis uvnitř kvótového it.

**Čas a souběh:** Synchronní deterministické hodiny, nečasovač.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-a7eccae82a189317"></a>

### 59. Opakuje syntetický upload do stejného kvótového env s pevným dnem.

`describe:schranka_api_2026_10_25.it:denni_kvota_429_2026_10_25.pis` · **SYMBOL-a7eccae82a189317** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 347–350.

```javascript
async () =>
```

**Účel:** Opakuje syntetický upload do stejného kvótového env s pevným dnem.

**Vstupy:** Zachycené env,den,TOKEN a falesnyAge.

**Výstup:** Promise handleResponse konkrétního uploadu.

**Postup:** Složí délku/hash, nový klíč a req, předá deps.now=den.

**Vedlejší účinky:** Paměťový upload a q/počítadlo v téže env instanci.

**Chyby a meze:** Propaguje chybu hash helperu; guardové statusy vrátí handle.

**Volající a návaznosti:** Tři sekvenční await v testu kvóty 2.

**Čas a souběh:** Async nové hashování před každým handle; nejde o souběžné requesty.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-96fd7cfd583e007f"></a>

### 60. Přepne poslední kvótový request na následující UTC den.

`describe:schranka_api_2026_10_25.it:denni_kvota_429_2026_10_25.now` · **SYMBOL-96fd7cfd583e007f** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 359–359.

```javascript
() =>
```

**Účel:** Přepne poslední kvótový request na následující UTC den.

**Vstupy:** Doslovný čas 2026-10-26T00:00:01Z.

**Výstup:** Nová Date začátku dalšího dne.

**Postup:** Vrátí pevný okamžik a přepíše default deps.now.

**Vedlejší účinky:** Jen hodiny v paměti.

**Chyby a meze:** Neprovádí čekání do půlnoci ani mazání staré kvóty.

**Volající a návaznosti:** Poslední handle v denni_kvota_429.

**Čas a souběh:** Synchronní override pro jedinou žádost.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-241ddc034ba162c3"></a>

### 61. Nezvyšuje počítadlo při neplatném age body před skutečným put.

`describe:schranka_api_2026_10_25.it:neplatny_upload_kvotu_nespotrebuje_2026_10_25` · **SYMBOL-241ddc034ba162c3** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 364–368.

```javascript
async () =>
```

**Účel:** Nezvyšuje počítadlo při neplatném age body před skutečným put.

**Vstupy:** Kvóta jedna, 80 znaků x a potom strukturálně přijatá syntetika.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První 400, následující 201.

**Postup:** Dva await nahraj a kontrola obou statusů.

**Vedlejší účinky:** První bez put; druhý objekt i počítadlo.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, enc, falesnyAge.

**Čas a souběh:** Async sekvence bez selhání bump po úspěšném put.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-e6fd93d40bfa9c39"></a>

### 62. Zaregistruje tematickou skupinu testových případů: Administrátorská autorizace, metadata, stažení, delete a stránkování.

`describe:schranka_admin_2026_10_25` · **SYMBOL-e6fd93d40bfa9c39** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 371–430.

```javascript
() =>
```

**Účel:** Zaregistruje tematickou skupinu testových případů: Administrátorská autorizace, metadata, stažení, delete a stránkování.

**Vstupy:** Registrátor node:test describe/it a definice 5 přímých it případů.

**Výstup:** Void při registraci; žádný souhrnný výsledek prošlo/neprošlo se z této funkce nevrací.

**Postup:** Zavolá it s jednotlivými jmény a callbacky. Vnořené vlastní role mají samostatné raw jednotky a nezvyšují počet it případů.

**Vedlejší účinky:** Pouze registrace případných testů při testovém importu; v dokumentaci se testový modul neimportoval.

**Chyby a meze:** Chyba registrace by propagovala do test runneru; samotná přítomnost describe nedokládá vykonání žádného tvrzení.

**Volající a návaznosti:** Node test runner při načtení testového souboru; patří sem přesně 5 přímých pojmenovaných it callbacků.

**Čas a souběh:** Synchronní skupinová registrace. Async vlastnosti, sdílená console/poradi a jejich limity se popisují u jednotlivých případů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-bdfbea5e97479452"></a>

### 63. Vymezí ochranu seznamu i objektu bez správného admin přístupu.

`describe:schranka_admin_2026_10_25.it:admin_bez_tokenu_401_2026_10_25` · **SYMBOL-bdfbea5e97479452** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 372–381.

```javascript
async () =>
```

**Účel:** Vymezí ochranu seznamu i objektu bez správného admin přístupu.

**Vstupy:** List a object GET bez hlavičky a se špatným Bearer.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Všechny 401; tam, kde se čte JSON, unauthorized.

**Postup:** Loop dvou cest a dvou auth variant s příslušnými asserty.

**Vedlejší účinky:** Odmítnutí před bucket operací.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: req, handle, prostredi.

**Čas a souběh:** Async čtyři pokusy bez skutečného secretu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-b69238cf2e9eb33b"></a>

### 64. Odmítne admina při chybějící konfiguraci tajemství.

`describe:schranka_admin_2026_10_25.it:admin_bez_nastaveneho_admin_tokenu_401_2026_10_25` · **SYMBOL-b69238cf2e9eb33b** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 383–387.

```javascript
async () =>
```

**Účel:** Odmítne admina při chybějící konfiguraci tajemství.

**Vstupy:** Env ADMIN_TOKEN=undefined a hlavička Bearer undefined.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 401.

**Postup:** Přepíše testové env přes extra a zkusí list.

**Vedlejší účinky:** Žádný úspěšný R2 list.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: prostredi, req, handle.

**Čas a souběh:** Async jeden konfigurační případ.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-d9a59ea8e003f2ac"></a>

### 65. Vymezí základní administrátorský průchod metadat, stažení a odstranění.

`describe:schranka_admin_2026_10_25.it:admin_list_get_delete_2026_10_25` · **SYMBOL-d9a59ea8e003f2ac** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 389–407.

```javascript
async () =>
```

**Účel:** Vymezí základní administrátorský průchod metadat, stažení a odstranění.

**Vstupy:** Jeden d/ a jeden r/objekt se syntetickým ADMIN Bearer.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: List metadata/cursor, shodné stažené bytes, DELETE 204 a následný GET 404.

**Postup:** Dva uploady, dva prefixové listy, GET, DELETE a opakovaný GET.

**Vedlejší účinky:** Paměťové put/list/get/delete s pevným testovým uploaded.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, req, handle, ADMIN, FalesnyR2.

**Čas a souběh:** Async sekvence; Worker nekontroluje uložení/dešifrování na klientovi.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-18491b8ea7e6ae91"></a>

### 66. Omezí veřejné admin cesty na d/ a r/ namespace.

`describe:schranka_admin_2026_10_25.it:admin_list_nevidi_pocitadlo_kvoty_2026_10_25` · **SYMBOL-18491b8ea7e6ae91** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 409–415.

```javascript
async () =>
```

**Účel:** Omezí veřejné admin cesty na d/ a r/ namespace.

**Vstupy:** Kvóta pět vytvoří q/objekt; dotazy míří na prefix nebo object q/.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Oba dotazy 404.

**Postup:** Po platném uploadu složí auth a dvě nepovolené cesty.

**Vedlejší účinky:** Objekt a počítadlo zůstávají, nepovolené cesty je nevydají.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: nahraj, req, handle, ADMIN.

**Čas a souběh:** Async sekvence bez úklidu počítadla.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-bbea917acf917bad"></a>

### 67. Vymezí dvoustránkové čtení falešného R2.

`describe:schranka_admin_2026_10_25.it:admin_list_strankuje_kurzorem_2026_10_25` · **SYMBOL-bbea917acf917bad** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 417–429.

```javascript
async () =>
```

**Účel:** Vymezí dvoustránkové čtení falešného R2.

**Vstupy:** Přímo vložených 1003 d/klíčů a správný testový Bearer.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: První stránka 1000 s cursorem, druhá tři s null.

**Postup:** Naplní Map a naváže druhý list vráceným cursorem.

**Vedlejší účinky:** 1003 paměťových put a dva listy, bez stažení/mazání.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: FalesnyR2.put, req, handle.

**Čas a souběh:** Async sekvence; skutečný R2 cursor a proměnlivé velikosti stránek nejsou simulované.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-5e2325572e48db7e"></a>

### 68. Zaregistruje tematickou skupinu testových případů: Sledované privacy vlastnosti, hlavičky a statické konfigurační pojistky.

`describe:schranka_soukromi_2026_10_25` · **SYMBOL-5e2325572e48db7e** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 432–511.

```javascript
() =>
```

**Účel:** Zaregistruje tematickou skupinu testových případů: Sledované privacy vlastnosti, hlavičky a statické konfigurační pojistky.

**Vstupy:** Registrátor node:test describe/it a definice 5 přímých it případů.

**Výstup:** Void při registraci; žádný souhrnný výsledek prošlo/neprošlo se z této funkce nevrací.

**Postup:** Zavolá it s jednotlivými jmény a callbacky. Vnořené vlastní role mají samostatné raw jednotky a nezvyšují počet it případů.

**Vedlejší účinky:** Pouze registrace případných testů při testovém importu; v dokumentaci se testový modul neimportoval.

**Chyby a meze:** Chyba registrace by propagovala do test runneru; samotná přítomnost describe nedokládá vykonání žádného tvrzení.

**Volající a návaznosti:** Node test runner při načtení testového souboru; patří sem přesně 5 přímých pojmenovaných it callbacků.

**Čas a souběh:** Synchronní skupinová registrace. Async vlastnosti, sdílená console/poradi a jejich limity se popisují u jednotlivých případů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-d8c45ce08dbeeb2c"></a>

### 69. Vymezí konkrétní privacy pojistky při syntetickém úspěšném uploadu.

`describe:schranka_soukromi_2026_10_25.it:worker_necte_ip_ani_cf_a_nic_neloguje_2026_10_25` · **SYMBOL-d8c45ce08dbeeb2c** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 433–473.

```javascript
async () =>
```

**Účel:** Vymezí konkrétní privacy pojistky při syntetickém úspěšném uploadu.

**Vstupy:** Sledovaná Headers.get, házející cf getter, syntetická IP a pět náhrad console metod.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 201, žádné čtení IP hlaviček, žádné console volání, IP není v customMetadata.

**Postup:** Nahradí console, await handle a finally ji obnoví; potom kontroluje sentinely a metadata.

**Vedlejší účinky:** Testový put a dočasná globální console mutace jen v potenciálním testu.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: handle, telo, sledovací get/cf getter/console closure, FalesnyR2.

**Čas a souběh:** Async s finally; neověřuje provider logy nebo všechny request větve.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-e6c637b6a355baac"></a>

### 70. Zaznamená skutečně vyžádaná jména hlaviček v privacy plánu.

`describe:schranka_soukromi_2026_10_25.it:worker_necte_ip_ani_cf_a_nic_neloguje_2026_10_25.get` · **SYMBOL-e6c637b6a355baac** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 443–446.

```javascript
get(n)
```

**Účel:** Zaznamená skutečně vyžádaná jména hlaviček v privacy plánu.

**Vstupy:** Název n, zachycené ctene a skutečný Headers hlavicky.

**Výstup:** Návrat hlavicky.get(n).

**Postup:** Přidá lowercase jméno do ctene a deleguje get beze změny původního n.

**Vedlejší účinky:** Lokální seznam přístupů k hlavičkám.

**Chyby a meze:** Jiné Headers metody neproxyuje; Worker v tomto průchodu používá get.

**Volající a návaznosti:** Request.headers.get v úspěšném uploadu privacy testu.

**Čas a souběh:** Synchronní sledovací ObjectMethod, bez read skutečných síťových hlaviček.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-ac2da3721aba6e17"></a>

### 71. Způsobí chybu při nepovoleném čtení request.cf v testu.

`describe:schranka_soukromi_2026_10_25.it:worker_necte_ip_ani_cf_a_nic_neloguje_2026_10_25.get:cf` · **SYMBOL-ac2da3721aba6e17** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 453–455.

```javascript
get cf()
```

**Účel:** Způsobí chybu při nepovoleném čtení request.cf v testu.

**Vstupy:** Žádný explicitní vstup.

**Výstup:** Nevrací hodnotu, vyvolá nový Error se statickým textem.

**Postup:** Getter vždy throw; pouhé vložení getteru do objektu nic nevyvolá.

**Vedlejší účinky:** Případná konstrukce Error; neprovádí skutečný dotaz na provider data.

**Chyby a meze:** Pokud by byl zavolán v route try, Worker by mohl vrátit 500 a test 201 by neprošel.

**Volající a návaznosti:** Pouze případný přístup Workeru k request.cf, který současný kód neobsahuje.

**Čas a souběh:** Synchronní sentinel getter.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-57b8fd53583b9410"></a>

### 72. Zachytí případné console volání bez vypisování argumentů.

`describe:schranka_soukromi_2026_10_25.it:worker_necte_ip_ani_cf_a_nic_neloguje_2026_10_25.assigned:console[m]` · **SYMBOL-57b8fd53583b9410** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 459–459.

```javascript
(...a) =>
```

**Účel:** Zachytí případné console volání bez vypisování argumentů.

**Vstupy:** Rest argumenty a a zachycené pole logy.

**Výstup:** Číselná délka pole z logy.push(a), nikoli původní console void kontrakt.

**Postup:** Připojí celé argumentové pole; stejný AST tvar se v loopu vytváří pro pět metod.

**Vedlejší účinky:** Lokální logy; jeho dosazení je dočasná globální mutace console v testu.

**Chyby a meze:** Nevytváří runtime důkaz zákazu provider logů; nadřazený finally musí console obnovit.

**Volající a návaznosti:** Dočasně console.log/info/warn/error/debug v privacy testu.

**Čas a souběh:** Synchronní closure; pět dynamických instancí nepřidává pět raw symbolů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-72a451dd328bc4a8"></a>

### 73. Vymezí hlavičky health odpovědi.

`describe:schranka_soukromi_2026_10_25.it:odpovedi_bez_cors_2026_10_25` · **SYMBOL-72a451dd328bc4a8** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 475–479.

```javascript
async () =>
```

**Účel:** Vymezí hlavičky health odpovědi.

**Vstupy:** GET /v1/health s testovým env.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Chybějící Access-Control-Allow-Origin a cache-control=no-store.

**Postup:** Po await handle porovná dvě konkrétní hlavičky.

**Vedlejší účinky:** Jen syntetická Response.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: req, handle, prostredi.

**Čas a souběh:** Async; absence CORS není zákaz serverového klienta.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-f80a361cf83da4eb"></a>

### 74. Staticky hlídá vybrané zakázané řetězce po jednoduchém odstranění komentářových řádků.

`describe:schranka_soukromi_2026_10_25.it:zdrojak_neobsahuje_console_ani_cf_2026_10_25` · **SYMBOL-f80a361cf83da4eb** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 481–491.

```javascript
async () =>
```

**Účel:** Staticky hlídá vybrané zakázané řetězce po jednoduchém odstranění komentářových řádků.

**Vstupy:** Text src/index.js po jednoduchém vyřazení komentářových řádků.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: Žádné console., .cf nebo uvedené IP hlavičky ve zbylém textu.

**Postup:** Případný test načte fs modul, přečte zdroj, split/filter/join a provede tři doesNotMatch.

**Vedlejší účinky:** Pouze plán čtení veřejného zdroje; zde ani tento test neběžel.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: node:fs/promises, vlastní filter closure, assert.doesNotMatch.

**Čas a souběh:** Async fs čtení v testovém plánu; není AST analýzou ani runtime observability.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-aabfab7c2c2627c8"></a>

### 75. Odstraní celé komentářové řádky před textovou privacy pojistkou.

`describe:schranka_soukromi_2026_10_25.it:zdrojak_neobsahuje_console_ani_cf_2026_10_25.callback:src.split("\n").filter:arg0` · **SYMBOL-aabfab7c2c2627c8** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 486–486.

```javascript
(r) =>
```

**Účel:** Odstraní celé komentářové řádky před textovou privacy pojistkou.

**Vstupy:** Jeden řádek r ze zdroje a trim.

**Výstup:** Bool ponechat řádek, jen když nezačíná //, * nebo /**.

**Postup:** Tři startsWith po trim s logickou AND; neparsuje inline komentáře nebo stringy.

**Vedlejší účinky:** Jen nové pole řádků pro join.

**Chyby a meze:** Může mít odlišné chování od skutečného JS lexeru; nelze tvrdit úplnou analýzu všech komentářů.

**Volající a návaznosti:** Array.filter v testu zdrojak_neobsahuje_console_ani_cf.

**Čas a souběh:** Synchronní statický textový filtr, nikoli další AST parser.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-3385b2d55e64886e"></a>

### 76. Vymezí vstupní fetch delegaci pro jednoduché health.

`describe:schranka_soukromi_2026_10_25.it:default_export_fetch_funguje_2026_10_25` · **SYMBOL-3385b2d55e64886e** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 493–496.

```javascript
async () =>
```

**Účel:** Vymezí vstupní fetch delegaci pro jednoduché health.

**Vstupy:** Default worker.fetch s GET /v1/health a testovým env.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: 200.

**Postup:** Přímo zavolá export a porovná status.

**Vedlejší účinky:** Pouze případná syntetická Response.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: worker default export, req, prostredi.

**Čas a souběh:** Async delegace; není cloudovým deploymentem.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-7eaaeeee973bff91"></a>

### 77. Staticky hlídá deklarovaná nastavení a nevložená tajemství veřejné konfigurace.

`describe:schranka_soukromi_2026_10_25.it:wrangler_toml_eu_a_vypnute_logy_2026_10_25` · **SYMBOL-7eaaeeee973bff91** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 498–510.

```javascript
async () =>
```

**Účel:** Staticky hlídá deklarovaná nastavení a nevložená tajemství veřejné konfigurace.

**Vstupy:** Veřejný TOML jako řádky po odstranění # komentářů a trim.

**Výstup:** Callback nevrací vlastní hodnotový výsledek; očekávaná tvrzení jsou: EU/SCHRANKA, vypnuté logy/observability, žádné aktivní account_id ani ADMIN_TOKEN přiřazení.

**Postup:** Načte text, map/filter a kontroluje řádky, pořadí sekce a dva some predikáty.

**Vedlejší účinky:** Jen plán čtení veřejného configu, bez skutečných secretů.

**Chyby a meze:** Neshoda konkrétních assert nebo neočekávaná výjimka by označila tento případ jako neúspěšný. Tento zdrojový plán nebyl spuštěn; neprokazuje skutečný Cloudflare provoz.

**Volající a návaznosti:** Přímý it callback své describe skupiny. Závislosti: node:fs/promises, map, dva some predikáty, assert.

**Čas a souběh:** Async textový plán; není TOML parserem ani kontrolou dashboardu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-3b51934fa6b74846"></a>

### 78. Připraví normalizovaný řádek veřejné konfigurace pro jednoduché asserty.

`describe:schranka_soukromi_2026_10_25.it:wrangler_toml_eu_a_vypnute_logy_2026_10_25.callback:t.split(/\r?\n/).map:arg0` · **SYMBOL-3b51934fa6b74846** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 501–501.

```javascript
(r) =>
```

**Účel:** Připraví normalizovaný řádek veřejné konfigurace pro jednoduché asserty.

**Vstupy:** Jeden řádek r z TOML souboru.

**Výstup:** String po odstranění # a zbytku a trim.

**Postup:** Použije regex /#.*$/ a trim; následující filter(Boolean) je externí builtin, nikoliv další vlastní closure.

**Vedlejší účinky:** Jen pomocný text; skutečnou konfiguraci nemění.

**Chyby a meze:** Není plnohodnotný TOML parser a nerozlišuje # uvnitř libovolného quoted stringu.

**Volající a návaznosti:** Array.map v testu wrangler_toml_eu_a_vypnute_logy.

**Čas a souběh:** Synchronní normalizace; samotný test ani tento callback neběžel.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-e09e8d3291276cc4"></a>

### 79. Zjistí aktivní řádek account_id v normalizované veřejné konfiguraci.

`describe:schranka_soukromi_2026_10_25.it:wrangler_toml_eu_a_vypnute_logy_2026_10_25.callback:radky.some:arg0` · **SYMBOL-e09e8d3291276cc4** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 508–508.

```javascript
(r) =>
```

**Účel:** Zjistí aktivní řádek account_id v normalizované veřejné konfiguraci.

**Vstupy:** Jeden netriviální řádek r po odstranění komentáře a whitespace.

**Výstup:** Bool r.startsWith(account_id).

**Postup:** Some skončí při prvním true a nadřazený assert vyžaduje opačný výsledek.

**Vedlejší účinky:** Žádné čtení skutečného účtu nebo secret; pouze řádek veřejného souboru.

**Chyby a meze:** Jde o textovou pojistku, ne provider autorizaci nebo obecnou TOML validaci.

**Volající a návaznosti:** První radky.some v testu konfigurace; samostatné stabilní ID podle role.

**Čas a souběh:** Synchronní predikát s případným časným some návratem.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

<a id="symbol-e1989d26546ee5af"></a>

### 80. Zjistí text přiřazující ADMIN_TOKEN ve veřejné konfiguraci.

`describe:schranka_soukromi_2026_10_25.it:wrangler_toml_eu_a_vypnute_logy_2026_10_25.callback:radky.some:arg0#2` · **SYMBOL-e1989d26546ee5af** · `darovani-schranka/test/schranka_2026_10_25.test.js`, řádky 509–509.

```javascript
(r) =>
```

**Účel:** Zjistí text přiřazující ADMIN_TOKEN ve veřejné konfiguraci.

**Vstupy:** Jeden normalizovaný řádek r.

**Výstup:** Bool podle regex ADMIN_TOKEN s volitelnými mezerami a rovnítkem.

**Postup:** Some hledá špatně uložené tajemství jménem proměnné; assert vyžaduje, že žádný řádek tak neodpovídá.

**Vedlejší účinky:** Pouze čtení veřejného textu, ne hodnoty skutečné proměnné prostředí.

**Chyby a meze:** Neověřuje tajemství samotné a nenahrazuje úplný TOML parser nebo scan všech souborů.

**Volající a návaznosti:** Druhý radky.some v konfiguračním testu; původní AST explicitně rozlišuje roli #2.

**Čas a souběh:** Synchronní predikát, stejně jako první some není dalším testovým it případem.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `ac40a723d8a2b9ef1f2ca45e58c4219cc3dad944cf914307257969190a33b738`.

## Pole a konstanty

Tyto kontrakty jsou doplňkové deklarace, nikoli další raw funkce. Hodnoty testových ADMIN/TOKEN jsou výslovně syntetické; neslouží jako provozní secret.

### FalesnyR2.objekty

`FIELD-SCHRANKA-4c4b362a6ac5e732` · řádky 6–6.

```javascript
this.objekty = new Map();
```

**Účel:** Drží lokální paměťový obsah testového bucketu.

**Vstupy:** Nová Map po konstrukci, key→bytes/customMetadata/httpMetadata/uploaded.

**Výstup:** Sdílený stav jednotlivých metod téže testové instance.

**Postup:** put přepisuje, get/head/_meta/list čtou a delete odstraňuje.

**Vedlejší účinky:** Pouze paměťové změny syntetického procesu.

**Chyby a meze:** Není reálné úložiště, persistentní databáze ani simulace atomických podmínek.

**Volající a návaznosti:** Všechny metody FalesnyR2 a přímé testové asserty obsahu.

**Čas a souběh:** Žije s instancí; prostredi vytváří pro další env novou Map.

### FalesnyR2.volani

`FIELD-SCHRANKA-d32814d88bfe5677` · řádky 7–7.

```javascript
this.volani = [];
```

**Účel:** Zachová záznamy metod falešného bucketu pro případné testové posouzení.

**Vstupy:** Nové prázdné pole po konstrukci.

**Výstup:** Postupně připojované dvojice názvu operace a klíče/prefixu.

**Postup:** put/head/get/delete/list vloží svůj záznam před hlavním účinkem. _meta samostatný záznam nepřidává.

**Vedlejší účinky:** Jen pomocný testový log v paměti, bez console a bez reálného requestu.

**Chyby a meze:** Není provider audit, měření latence nebo důkaz absence ostatních cloudových logů.

**Volající a návaznosti:** Metody FalesnyR2 a případné testové čtení volani.

**Čas a souběh:** Pořadí odpovídá voláním jedné instance; nepředstavuje časové značky.

### ADMIN

`FIELD-SCHRANKA-bc069dfe53c7312b` · řádky 23–23.

```javascript
const ADMIN = "testovaci-admin-token-vymysleny-0123456789";
```

**Účel:** Dodá výslovně vymyšlený administrátorský řetězec testového env.

**Vstupy:** Pevný syntetický string testovaci-admin-token-vymysleny-0123456789.

**Výstup:** Výchozí ADMIN_TOKEN a Bearer v testových žádostech.

**Postup:** prostredi jej vloží do env, admin testy stejnou hodnotu skládají do hlavičky.

**Vedlejší účinky:** Žádné čtení skutečného tajemství.

**Chyby a meze:** Testový řetězec se nesmí použít jako provozní secret; nejde o doložený aktuální token účtu.

**Volající a návaznosti:** prostredi, isAdmin test a admin/privacy scénáře.

**Čas a souběh:** Pevná syntetika testového modulu, bez rotace nebo session životního cyklu.

### enc

`FIELD-SCHRANKA-494eebac58d6d86a` · řádky 24–24.

```javascript
const enc = new TextEncoder();
```

**Účel:** Sdílí UTF-8 kódování syntetických testových vstupů.

**Vstupy:** Jedna instance TextEncoder.

**Výstup:** Bajtová pole z encode textů a mazacího tokenu.

**Postup:** falesnyAge, hashTokenu a negativní případy volají enc.encode.

**Vedlejší účinky:** Jen tvorba paměťových bajtů.

**Chyby a meze:** Nešifruje data a nesměšuje se se skutečnou age identitou.

**Volající a návaznosti:** Testovací helpery a přímo některé it případy.

**Čas a souběh:** Instance se sdílí v testovém modulu; kód nepřidává persistentní stav encoderu.

### TOKEN

`FIELD-SCHRANKA-b4166fc12c951c2c` · řádky 58–58.

```javascript
const TOKEN = "a1".repeat(32);
```

**Účel:** Dodá opakovatelný syntetický mazací token.

**Vstupy:** String a1 opakovaný 32krát, tedy 64 hex znaků.

**Výstup:** Vzor pro kanonický textový hash a odpovídající bajtovou variantu.

**Postup:** nahraj jej použije při chybějícím override hashe; delete testy jej předávají v hlavičce.

**Vedlejší účinky:** Žádný skutečný mazací požadavek při dokumentaci.

**Chyby a meze:** Není tajemstvím dárce ani tokenem vytvořeným HMAC s reálným klíčem.

**Volající a návaznosti:** hashTokenu, nahraj a delete/privacy testy.

**Čas a souběh:** Pevný testový vstup; bez expirace či vazby na skutečný účet.

### poradi

`FIELD-SCHRANKA-2e188589f8b976c0` · řádky 64–64.

```javascript
let poradi = 0;
```

**Účel:** Odliší deterministické klíče jednotlivých syntetických uploadů.

**Vstupy:** Let číslo začínající nulou.

**Výstup:** Aktuální čítač použitý novyKlic.

**Postup:** novyKlic před převodem do hex zvýší hodnotu o jedna.

**Vedlejší účinky:** Mutace testového modulového stavu.

**Chyby a meze:** Není generátorem bezpečné náhodnosti ani zdrojem identity dárce.

**Volající a návaznosti:** novyKlic a přes něj nahraj či ruční requesty.

**Čas a souběh:** Sdílí se mezi případy téhož potenciálního procesu; testy zde neběžely.

## Rozsah kontroly

Přítomnost karty a syntakticky úspěšné AST nejsou důkazem cloudového nasazení, provedeného testu, skutečného šifrování nebo doručení dat. Zdrojové otisky, časová osa a neprovedená očekávání se uchovávají odděleně od aktivních návodů. Případné mezery v platformní a provozní kontrole se nezastupují celkovým tvrzením „ověřeno“.
