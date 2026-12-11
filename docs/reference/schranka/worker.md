# Přijímací Worker: individuální reference

Produkční modul `darovani-schranka/src/index.js` má 30 vlastních jednotek a 13 doplňkových konstant. Je určený pro Worker runtime; zde se nespouštěl.

Všechny zdejší karty vycházejí z jednoho pasivního Babel AST nad přesnými snímky a z osobního čtení celých souborů. Vykonání funkcí, testů, HTTP nebo R2 neproběhlo. Čisté hlavičky níže jsou výňatky deklarace bez těla; samy nejsou samostatně spustitelnou ukázkou. Identifikátory rozlišují každou vlastní funkci, metodu, class a closure; anonymní role se podruhé jako nové symboly nepřičítají.

[Technický tok](../../technika/darovani-prijimaci-schranka.md) · [API](../../api/prijimaci-schranka.md) · [Provoz](../../provoz/prijimaci-schranka.md)

## Individuální definice

<a id="symbol-30ec206a5db09e5d"></a>

### 1. Vytvoří společnou JSON odpověď bez ukládání do cache.

`jsonResponse` · **SYMBOL-30ec206a5db09e5d** · `darovani-schranka/src/index.js`, řádky 37–46.

```javascript
function jsonResponse(status, data)
```

**Účel:** Vytvoří společnou JSON odpověď bez ukládání do cache.

**Vstupy:** HTTP status a libovolná hodnota data pro JSON.stringify; používá platformní Response.

**Výstup:** Response s daným statusem, JSON tělem a content-type application/json; charset=utf-8, cache-control no-store a x-content-type-options nosniff.

**Postup:** Serializuje data a předá je konstruktoru Response se třemi pevnými hlavičkami. Nemění význam předaných dat ani jejich strukturu.

**Vedlejší účinky:** Vytvoří odpověď v paměti; nečte bucket, čas nebo token a nic samo neodesílá.

**Chyby a meze:** Chyba JSON.stringify nebo konstrukce Response se zde nechytá. Běžné routované použití leží v outer try handle; přímý test či volání ji může dostat.

**Volající a návaznosti:** errorResponse, úspěšný upload, admin list a health; binární GET a prázdné 204 používají jiné konstruktory.

**Čas a souběh:** Synchronní helper bez sdíleného proměnného stavu. No-store je hlavička odpovědi, nikoli ověření skutečných logů nebo všech cizích cache.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-179ea51cedf1f9a7"></a>

### 2. Sjednotí strojový kód chyby a její čitelný text.

`errorResponse` · **SYMBOL-179ea51cedf1f9a7** · `darovani-schranka/src/index.js`, řádky 61–63.

```javascript
function errorResponse(status, code, message)
```

**Účel:** Sjednotí strojový kód chyby a její čitelný text.

**Vstupy:** Status, code a volitelný message; katalog MESSAGES je implicitní vstup.

**Výstup:** JSON Response se strukturou error.code a error.message přes jsonResponse.

**Postup:** Vybere první truthy z message, MESSAGES[code] nebo samotného code. Prázdný message tedy nenahradí katalog prázdným textem.

**Vedlejší účinky:** Pouze vytvoření odpovědi; žádný log ani zahrnutí obsahu requestu není v tomto helperu.

**Chyby a meze:** Nevaliduje typ kódu ani status. Potíže serializace či Response deleguje na jsonResponse; většina volání je uvnitř routovaného catch.

**Volající a návaznosti:** Vstupní guardy uploadu, delete, admin, routování a poslední internal fallback.

**Čas a souběh:** Synchronní a bez I/O. Stejný text not_found sjednocuje obsah odmítnutí, nikoli dobu zpracování všech větví.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-8a627c36eff6750e"></a>

### 3. Převede textovou konfiguraci na nezáporné bezpečné celé číslo nebo fallback.

`parseIntVar` · **SYMBOL-8a627c36eff6750e** · `darovani-schranka/src/index.js`, řádky 69–75.

```javascript
function parseIntVar(value, fallback)
```

**Účel:** Převede textovou konfiguraci na nezáporné bezpečné celé číslo nebo fallback.

**Vstupy:** value, obvykle text env, a hodnota fallback. Undefined, null a prázdný text po trim mají zvláštní větev.

**Výstup:** Číslo n při výhradně desetinných číslicích a Number.isSafeInteger, jinak předaný fallback.

**Postup:** Po kontrole absence/trim použije regulární výraz pouze číslic, Number a kontrolu safe integer. Plus, minus, desetinná tečka a exponent nejsou přijaty.

**Vedlejší účinky:** Žádné čtení env samo: dostává hodnotu od calleru a nic nezapisuje.

**Chyby a meze:** Fallback ani obecné vstupní objekty nevaliduje. Vlastní String(value) může pro neobvyklý objekt vyvolat chybu; zde není catch.

**Volající a návaznosti:** maxBytes, dailyQuota a readQuota při interpretaci malého počítadla bucketu.

**Čas a souběh:** Synchronní, bez času. Nula je platný výsledek; její odlišný význam limit/kvóta se rozhoduje až v calleru.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-41505ed60bd98b72"></a>

### 4. Určí povolenou délku jednoho uploadu v bajtech.

`maxBytes` · **SYMBOL-41505ed60bd98b72** · `darovani-schranka/src/index.js`, řádky 77–80.

```javascript
function maxBytes(env)
```

**Účel:** Určí povolenou délku jednoho uploadu v bajtech.

**Vstupy:** env.MAX_BYTES nebo chybějící env, výchozí DEFAULT_MAX_BYTES=26 214 400 bajtů.

**Výstup:** Kladné safe integer z konfigurace, jinak 25 MiB jako počet bajtů.

**Postup:** Předá hodnotu parseIntVar a následně vyžaduje n>0. Nula tedy neznamená neomezené soubory, ale návrat k výchozímu limitu.

**Vedlejší účinky:** Pouze čtení předané konfigurace; žádné R2 ani HTTP.

**Chyby a meze:** Neurčuje reálnou kapacitu Workeru či RAM a nemá další horní clamp pod safe integer. Chyba getteru env se zde nechytá.

**Volající a návaznosti:** handleUpload pro hlavičku i skutečné tělo a health pro zveřejněnou hodnotu max_bytes.

**Čas a souběh:** Jednorázové synchronní čtení konfigurace konkrétního requestu; není runtime dokladem skutečného nasazení této hodnoty.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-5d307de85011cb86"></a>

### 5. Určí přibližný maximální denní počet úspěšně zapsaných uploadů.

`dailyQuota` · **SYMBOL-5d307de85011cb86** · `darovani-schranka/src/index.js`, řádky 82–84.

```javascript
function dailyQuota(env)
```

**Účel:** Určí přibližný maximální denní počet úspěšně zapsaných uploadů.

**Vstupy:** env.DAILY_QUOTA a DEFAULT_DAILY_QUOTA=500.

**Výstup:** Nezáporné safe integer, při neplatném textu výchozích 500; nula vypíná kvótovou větev calleru.

**Postup:** Deleguje převod na parseIntVar bez dalšího guardu kladnosti. Záporný text je neplatný a neznamená vypnutí.

**Vedlejší účinky:** Jen čtení předaného env; sama nečte ani nezvyšuje počítadlo.

**Chyby a meze:** Neposkytuje atomické počítání ani záruku dodržení přísného limitu. Chyby env/konverze se propagují.

**Volající a návaznosti:** handleUpload před readQuota a bumpQuota; dar a odvolání sdílejí stejné počítadlo dne.

**Čas a souběh:** Synchronní konfigurace; konkrétní UTC den určuje samostatně quotaDay.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-c1824e6db34f2be9"></a>

### 6. Odmítne chybějící, nesprávnou nebo příliš velkou deklarovanou délku před čtením souboru.

`checkContentLength` · **SYMBOL-c1824e6db34f2be9** · `darovani-schranka/src/index.js`, řádky 90–99.

```javascript
function checkContentLength(headerValue, limit)
```

**Účel:** Odmítne chybějící, nesprávnou nebo příliš velkou deklarovanou délku před čtením souboru.

**Vstupy:** Nullable text Content-Length a normalizovaný limit bajtů od maxBytes.

**Výstup:** Objekt ok:true,length nebo ok:false,status,code. Stav 411 znamená missing_length, 413 too_large a nulová délka 400 not_age.

**Postup:** Nejdřív absence, trim a výraz číslic; potom Number a safe integer, porovnání length>limit a nakonec length===0. Rovnost kladného limitu je přijata.

**Vedlejší účinky:** Žádné čtení těla a žádný storage zápis.

**Chyby a meze:** Ověřuje deklaraci, nikoli skutečný počet bajtů. Neshoda streamu se kontroluje později. Přímému calleru nevaliduje limit; běžný caller jej normalizuje.

**Volající a návaznosti:** handleUpload před hashem, head bucketu, kvótou a readBodyLimited; statický test kontroluje vybrané statusy i nečtení body.

**Čas a souběh:** Synchronní guard. Výsledek neopravňuje přeskočit následné počítání skutečně přijatých bajtů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-ab82a476c8d4cafa"></a>

### 7. Sjednotí zápis uloženého otisku mazacího tokenu.

`normalizeDeleteHash` · **SYMBOL-ab82a476c8d4cafa** · `darovani-schranka/src/index.js`, řádky 102–106.

```javascript
function normalizeDeleteHash(value)
```

**Účel:** Sjednotí zápis uloženého otisku mazacího tokenu.

**Vstupy:** Nullable hodnota hlavičky nebo customMetadata; běžný vstup je řetězec.

**Výstup:** Přesně 64 malých hex znaků po normalizaci, jinak null.

**Postup:** Undefined/null vrátí null. Jinak String, trim, lowercase a HEX64.test. Velká hex písmena jsou přijata po převodu, prefix sha256 nikoli.

**Vedlejší účinky:** Žádné hashování nebo I/O; pouze validace textu.

**Chyby a meze:** Platná syntaxe neznamená shodu s tokenem nebo obsahem souboru. Neobvyklá String konverze může vyvolat chybu bez místního catch.

**Volající a návaznosti:** handleUpload pro X-GB-Delete-Hash a deleteTokenMatches pro dříve uložená metadata.

**Čas a souběh:** Synchronní. U revocation může chybějící hash přeskočit validaci v calleru; u donation je povinný.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-a92d38aeade53e89"></a>

### 8. Provede omezený strukturální filtr očekávaného binárního age v1 před uložením.

`checkAgeHeader` · **SYMBOL-a92d38aeade53e89** · `darovani-schranka/src/index.js`, řádky 116–148.

```javascript
function checkAgeHeader(bytes)
```

**Účel:** Provede omezený strukturální filtr očekávaného binárního age v1 před uložením.

**Vstupy:** Uint8Array skutečných bajtů po přesném dočtení délky; AGE_MAGIC, limit hlavičky 16 384 bajtů a minimální payload 32 bajtů.

**Výstup:** Bool true pouze při splnění implementovaných prefixových, ASCII a délkových kontrol. Nejde o úplný parser nebo kryptografickou validaci age.

**Postup:** Ověří typ, délku a každý byte magic s LF. Čte tisknutelné ASCII řádky do limitu. Počítá řádky začínající -> a alespoň jeden -> X25519. Při --- následovaném mezerou požaduje alespoň jeden další znak a 32 bajtů za LF. Jiné řádky před první stanzou odmítá; po stanzách jejich Base64 obsah nekontroluje.

**Vedlejší účinky:** Prochází bajty v paměti a skládá řádky přes asciiLine. Nic nedešifruje ani nikam nezapisuje.

**Chyby a meze:** Neznámý formát, armored text, CRLF místo požadovaného magic LF, neASCII řádky či chybějící zakončení vedou false. Neověřuje délku ani Base64 MAC, recipient argument, autenticitu payloadu a příslušnost k našemu klíči. Tyto meze nelze zaměnit s potvrzeným šifrováním.

**Volající a návaznosti:** handleUpload po readBodyLimited a před put; syntetický falesnyAge v testu je záměrně nekryptografický.

**Čas a souběh:** Synchronní ohraničený scan hlavičky. Přítomnost 32 bajtů payloadu je pouze minimální velikost, nikoli důkaz platného závěrečného autentizačního bloku.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-3246722d6d6d5525"></a>

### 9. Převede vybraný řádek hlavičky na řetězec pouze při tisknutelném ASCII.

`asciiLine` · **SYMBOL-3246722d6d6d5525** · `darovani-schranka/src/index.js`, řádky 150–158.

```javascript
function asciiLine(bytes, start, end)
```

**Účel:** Převede vybraný řádek hlavičky na řetězec pouze při tisknutelném ASCII.

**Vstupy:** Pole bytes a indexy start/end, kde end ukazuje na LF a není součástí řádku.

**Výstup:** Řetězec znaků v intervalu [start,end), případně null pro bajt mimo 0x20 až 0x7e.

**Postup:** Sekvenčně načte každý bajt, zkontroluje rozsah a připojí String.fromCharCode. Prázdný interval vrátí prázdný text.

**Vedlejší účinky:** Pouze nový řetězec v paměti.

**Chyby a meze:** Není obecnou UTF-8 dekódovací funkcí ani validací Base64. Správné indexy předává checkAgeHeader; helper nepřidává vlastní normalizaci indexů.

**Volající a návaznosti:** Pouze checkAgeHeader při hledání konce jednotlivých řádků.

**Čas a souběh:** Synchronní průchod vybraným úsekem bez času nebo sdíleného stavu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-fb54cab1a53bc4a7"></a>

### 10. Omezí klíč veřejného uploadu na jediný holý identifikátor.

`parseUploadKey` · **SYMBOL-fb54cab1a53bc4a7** · `darovani-schranka/src/index.js`, řádky 165–167.

```javascript
function parseUploadKey(rest)
```

**Účel:** Omezí klíč veřejného uploadu na jediný holý identifikátor.

**Vstupy:** rest vyříznutý z URL pathname po /v1/drop/ nebo /v1/revoke/.

**Výstup:** Původní řetězec přesně 32 malých hex znaků, jinak null.

**Postup:** Po kontrole typeof string použije HEX32; netrimuje, nepřidává prefix a nevolá decodeURIComponent.

**Vedlejší účinky:** Bez I/O. Prefix d/ nebo r/ přidá až handleUpload podle kind.

**Chyby a meze:** Velká písmena, prefix d/, procentové kódování a chybějící znak nejsou přijaty. Neověřuje náhodnost, HMAC původ nebo vlastnictví klíče.

**Volající a návaznosti:** handleUpload jako první guard před jakýmkoli bucket/body I/O.

**Čas a souběh:** Synchronní. Stejných 32 znaků může tvořit dva různé objekty pod d/ a r/.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-502c67b2c9bebd6b"></a>

### 11. Poskytne pomocný náhodný klíč pro testy nebo jiné explicitní callery.

`newObjectKey` · **SYMBOL-502c67b2c9bebd6b** · `darovani-schranka/src/index.js`, řádky 170–174.

```javascript
function newObjectKey(prefix, cryptoImpl = globalThis.crypto)
```

**Účel:** Poskytne pomocný náhodný klíč pro testy nebo jiné explicitní callery.

**Vstupy:** Prefix a volitelné cryptoImpl, výchozí globalThis.crypto.

**Výstup:** Prefix zřetězený s 32 malými hex znaky vzniklými ze 16 náhodných bajtů.

**Postup:** Vytvoří Uint8Array(16), naplní jej getRandomValues a převede přes toHex. Prefix se nijak nevaliduje.

**Vedlejší účinky:** Spotřebuje zdroj náhodnosti; žádný objekt ve schránce nevytvoří.

**Chyby a meze:** Chybějící crypto/getRandomValues může vyvolat chybu. Metoda nezaručuje přijatelnou route pro libovolný prefix a nemá důkaz absolutní bezkoliznosti.

**Volající a návaznosti:** Statický test vytvoření 128bitového klíče; současné routované handleUpload volí key výhradně z klientské cesty.

**Čas a souběh:** Synchronní náhodný výstup; nepoužívá hodiny. Není současným serverovým HMAC odvozením klíče.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-0267082c7be150d5"></a>

### 12. Převede posloupnost bajtů na spojený malý hex text.

`toHex` · **SYMBOL-0267082c7be150d5** · `darovani-schranka/src/index.js`, řádky 176–180.

```javascript
function toHex(bytes)
```

**Účel:** Převede posloupnost bajtů na spojený malý hex text.

**Vstupy:** Iterovatelná posloupnost, v běžných callerech Uint8Array.

**Výstup:** Řetězec dvou hex znaků na běžný bajt.

**Postup:** Pro každou hodnotu zavolá toString(16), padStart(2,0) a připojí výsledek. Sama rozsah bajtů nevaliduje.

**Vedlejší účinky:** Jen vytváří nový řetězec, bez náhodnosti a I/O.

**Chyby a meze:** Neočekávané prvky mohou mít jinou délku či vyvolat chybu; skuteční calleři předávají výstup crypto jako bajty.

**Volající a návaznosti:** newObjectKey a sha256Hex pro jednotné malé hex zápisy.

**Čas a souběh:** Synchronní lineární převod; výstup se neukládá automaticky do metadat.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-200173fd2b9d854f"></a>

### 13. Spočítá SHA-256 vstupních bajtů a vrátí malý hex otisk.

`sha256Hex` · **SYMBOL-200173fd2b9d854f** · `darovani-schranka/src/index.js`, řádky 182–185.

```javascript
async function sha256Hex(bytes)
```

**Účel:** Spočítá SHA-256 vstupních bajtů a vrátí malý hex otisk.

**Vstupy:** BufferSource bytes pro globální Web Crypto subtle.digest.

**Výstup:** Promise řetězce se 64 hex znaky při standardním úspěšném digestu.

**Postup:** Await globalThis.crypto.subtle.digest(SHA-256,bytes), převede ArrayBuffer na Uint8Array a zavolá toHex.

**Vedlejší účinky:** Použije platformní kryptografický výpočet v paměti, bez sítě či storage.

**Chyby a meze:** Selhání crypto nebo typová chyba se zde nechytá a může se dostat do routovaného internal catch. Helper nečte deps.crypto.

**Volající a návaznosti:** deleteTokenMatches a testovací hashTokenu; žádný hash celého uploadu se v handleUpload tímto helperem neověřuje.

**Čas a souběh:** Asynchronní digest; není důkazem doby konstantní vůči jiné úrovni programu nebo zdroje souboru.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-ee1fb5f9c96224e6"></a>

### 14. Porovná dva řetězce bez předčasného návratu při prvním rozdílu obsahu.

`constantTimeEqual` · **SYMBOL-ee1fb5f9c96224e6** · `darovani-schranka/src/index.js`, řádky 188–197.

```javascript
function constantTimeEqual(a, b)
```

**Účel:** Porovná dva řetězce bez předčasného návratu při prvním rozdílu obsahu.

**Vstupy:** Dva řetězce a TextEncoder pro jejich UTF-8 bajty.

**Výstup:** Bool rovnosti délek a všech odpovídajících bajtů; neřetězcové vstupy false.

**Postup:** Zahájí diff XORem délek, projde max délku a do diff ORuje XOR bajtů, při chybějícím bajtu používá nulu. Nakonec testuje diff===0.

**Vedlejší účinky:** Vytváří dvě bajtová pole v paměti; nic neloguje ani neukládá.

**Chyby a meze:** Název a smyčka nejsou měřeným důkazem kryptografické časové konstantnosti JS/JIT. Délka je záměrně viditelná a neřetězcové typy mají časnou větev.

**Volající a návaznosti:** isAdmin a deleteTokenMatches; skutečné délky přístupových hodnot mohou být různé.

**Čas a souběh:** Synchronní průchod maximální UTF-8 délkou. Žádný zámek či ochrana celého HTTP requestu proti časovému rozlišení neexistuje.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-a8705b3d775f36cf"></a>

### 15. Dekóduje sudý hex řetězec pro kompatibilní variantu mazacího hashe.

`hexToBytes` · **SYMBOL-a8705b3d775f36cf** · `darovani-schranka/src/index.js`, řádky 199–203.

```javascript
function hexToBytes(hex)
```

**Účel:** Dekóduje sudý hex řetězec pro kompatibilní variantu mazacího hashe.

**Vstupy:** Hex text, běžně již zkontrolovaný HEX_TOKEN a podmínkou sudé délky v deleteTokenMatches.

**Výstup:** Uint8Array s jedním bajtem pro každý pár znaků.

**Postup:** Alokuje hex.length/2 a pro každý pár použije parseInt s radixem 16.

**Vedlejší účinky:** Pouze nové pole v paměti.

**Chyby a meze:** Sama neprovádí validaci hex ani explicitně neodmítá lichou délku. Správné omezení je odpovědností běžného calleru.

**Volající a návaznosti:** deleteTokenMatches pouze ve větvi t.length%2===0.

**Čas a souběh:** Synchronní převod. Kanonická hash varianta používá UTF-8 text a tento krok nepotřebuje.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-2d479b0e877cb6b1"></a>

### 16. Ověří předložený mazací token proti uloženému otisku.

`deleteTokenMatches` · **SYMBOL-2d479b0e877cb6b1** · `darovani-schranka/src/index.js`, řádky 210–222.

```javascript
async function deleteTokenMatches(token, storedHash)
```

**Účel:** Ověří předložený mazací token proti uloženému otisku.

**Vstupy:** Token z X-GB-Delete-Token a uložený delete_hash. Ukládaný hash se znovu normalizuje; token se převede na text, trimuje a lowercase.

**Výstup:** Promise bool; true při shodě kanonického SHA-256 textu nebo podporované kompatibilní bajtové varianty.

**Postup:** Chybějící/nesprávný hash nebo token odmítne. HEX_TOKEN povolí 2 až 256 hex znaků včetně liché délky. Vždy spočte hash UTF-8 textu; při sudé délce také hash dekódovaných bajtů a ORuje shody.

**Vedlejší účinky:** Jeden či dva kryptografické digesty, bez čtení bucketu a bez smazání.

**Chyby a meze:** Chyba digestu se propaguje. Podpora kratších a lichých hex tokenů není změnou serverového kanonického 64znakového odvození. Tato funkce neověřuje obsah datového balíčku.

**Volající a návaznosti:** handleDropDelete po head metadat; testy kanonické i kompatibilní varianty jsou jen přečtené.

**Čas a souběh:** Asynchronní. Sudá délka vede na druhý digest i při shodě prvního; délkovou větev nelze vydávat za shodnou dobu celého ověření.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-2bf4f98893b1129e"></a>

### 17. Zavře administrátorské operace bez dostatečného nastaveného tajemství a odpovídajícího Bearer.

`isAdmin` · **SYMBOL-2bf4f98893b1129e** · `darovani-schranka/src/index.js`, řádky 225–231.

```javascript
function isAdmin(authorizationHeader, adminToken)
```

**Účel:** Zavře administrátorské operace bez dostatečného nastaveného tajemství a odpovídajícího Bearer.

**Vstupy:** Text Authorization a env.ADMIN_TOKEN; minimum implementace je 16 znaků nastaveného tokenu.

**Výstup:** Bool úspěšného porovnání předaného Bearer s přesným nastaveným řetězcem.

**Postup:** Nejdřív kontroluje typ/délku adminToken a typ hlavičky. Po trim hlavičky použije case-sensitive výraz Bearer s mezerou a neprázdným zbytkem, zbytek trimuje a porovná.

**Vedlejší účinky:** Jen porovnání v paměti. Nedotazuje účet, identitu dárce ani poskytovatele.

**Chyby a meze:** Chybějící nebo krátké tajemství znamená false. Nastavený env token se sám netrimuje. README doporučuje 32 znaků, ale kód vynucuje jen 16; nejde o autorizační role po uživatelích.

**Volající a návaznosti:** handleAdmin před kontrolou podcesty a metody; všechny admin operace sdílejí stejné tajemství.

**Čas a souběh:** Synchronní guard. Neobsahuje rate limit, session životní cyklus nebo ověření změny tajemství za běhu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-6784bf0dbddb6181"></a>

### 18. Určí jméno globálního denního počítadla podle UTC data.

`quotaDay` · **SYMBOL-6784bf0dbddb6181** · `darovani-schranka/src/index.js`, řádky 234–236.

```javascript
function quotaDay(now = new Date())
```

**Účel:** Určí jméno globálního denního počítadla podle UTC data.

**Vstupy:** Date now nebo výchozí new Date při přímém vyvolání.

**Výstup:** Řetězec YYYY-MM-DD ze začátku ISO8601 času.

**Postup:** Zavolá now.toISOString().slice(0,10). Kalendářní den telefonu nebo dárce se nečte.

**Vedlejší účinky:** Pouze čtení předaných hodin; žádný zápis počítadla.

**Chyby a meze:** Neplatné Date nebo jiný objekt může vyvolat chybu. Není zde vlastní normalizace data ani fallback.

**Volající a návaznosti:** handleUpload před readBodyLimited přes deps.now; test kvóty dosazuje pevné UTC časy.

**Čas a souběh:** Synchronní zachycení dne před tělem. Přesun dokončení uploadu přes půlnoc jej nepřeřadí do nového dne.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-993c0267a34d1aa3"></a>

### 19. Načte stream do paměti a ověří skutečný počet bajtů proti deklaraci i limitu.

`readBodyLimited` · **SYMBOL-993c0267a34d1aa3** · `darovani-schranka/src/index.js`, řádky 242–272.

```javascript
async function readBodyLimited(body, declaredLength, limit)
```

**Účel:** Načte stream do paměti a ověří skutečný počet bajtů proti deklaraci i limitu.

**Vstupy:** ReadableStream body, kladná deklarovaná délka od checkContentLength a normalizovaný limit.

**Výstup:** Promise ok:true,bytes nebo ok:false se 411 missing_length či 413 too_large; streamová výjimka může propagovat.

**Postup:** Chybějící body vrátí 411. Alokuje přesný buffer a reader; v loopu čte chunky a případně je převede na Uint8Array. Překročení deklarace nebo limitu vyvolá pokus cancel a 413. Jinak kopíruje bajty. Po skončení vždy zkusí releaseLock a nakonec vyžaduje shodnou délku.

**Vedlejší účinky:** Čte tělo, alokuje buffer a při překročení ruší reader. Samotná metoda neukládá R2 objekt.

**Chyby a meze:** Cancel/release chyby jsou potlačené. Selhání alokace, getReader nebo reader.read může vyvolat outer 500. Není zde samostatný timeout a celý povolený soubor je v paměti.

**Volající a návaznosti:** handleUpload až po syntaxi hash/klíče, existence a kvóty. Testovací telo vrací více chunků; skutečný R2 či HTTP stream nebyl spuštěn.

**Čas a souběh:** Asynchronní čtení sekvenčních chunků. Kvóta byla zjištěna dříve a během streamu není rezervována.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-a2329f7d92ad6e3d"></a>

### 20. Znormalizuje omezený klíč pro mazání datového objektu dárcem.

`parseDropKeyFromPath` · **SYMBOL-a2329f7d92ad6e3d** · `darovani-schranka/src/index.js`, řádky 275–284.

```javascript
function parseDropKeyFromPath(rest)
```

**Účel:** Znormalizuje omezený klíč pro mazání datového objektu dárcem.

**Vstupy:** Zbytek cesty za /v1/drop/ v DELETE větvi.

**Výstup:** d/ následované 32 malými hex znaky, jinak null.

**Postup:** V chráněném bloku decodeURIComponent. Holému hex přidá d/ a pak vyžaduje DROP_KEY. Přijme také percent-encoded lomítko.

**Vedlejší účinky:** Bez I/O; neprovádí kontrolu existence ani tokenu.

**Chyby a meze:** Vadné percent kódování a mimoformátové cesty mají null. Prefix r/ není přípustný a normalizace není shodná s uploadem.

**Volající a návaznosti:** handleDropDelete převádí null na sjednocené 404 not_found.

**Čas a souběh:** Synchronní. Opakování mazání chybějícího klíče vrací stejnou chybovou formu, nikoli potvrzení dřívějšího úspěchu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-0dcff0664bd5250d"></a>

### 21. Povolí administrátorovi pouze datový nebo odvolací namespace objektů.

`parseAnyKeyFromPath` · **SYMBOL-0dcff0664bd5250d** · `darovani-schranka/src/index.js`, řádky 286–294.

```javascript
function parseAnyKeyFromPath(rest)
```

**Účel:** Povolí administrátorovi pouze datový nebo odvolací namespace objektů.

**Vstupy:** Zbytek za object/ v admin cestě.

**Výstup:** Dekódovaný klíč d/32hex nebo r/32hex, jinak null.

**Postup:** Zkusí decodeURIComponent a potom ANY_KEY. Na rozdíl od donor delete nepřidává prefix holému hex.

**Vedlejší účinky:** Žádné čtení ani úklid bucketu.

**Chyby a meze:** Vadné kódování, q/ počítadlo, traversal a jiný tvar jsou null. Typová konverze decodeURIComponent není obecným ověřením identity.

**Volající a návaznosti:** handleAdmin pro GET i DELETE object po admin guardu.

**Čas a souběh:** Synchronní. Jednotný whitelist omezuje oba administrátorské účinky na stejné dva namespace.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-bf501c4c22ffde82"></a>

### 22. Načte dosavadní počet uploadů zachyceného UTC dne.

`readQuota` · **SYMBOL-bf501c4c22ffde82** · `darovani-schranka/src/index.js`, řádky 301–306.

```javascript
async function readQuota(bucket, day)
```

**Účel:** Načte dosavadní počet uploadů zachyceného UTC dne.

**Vstupy:** R2 bucket a day řetězec od quotaDay; QUOTA_PREFIX=q/.

**Výstup:** Promise nezáporného safe integer, při nepřítomném nebo neplatném obsahu nula.

**Postup:** Await bucket.get(q/+day); null vrátí nulu. Jinak await obj.text a parseIntVar s fallback nula.

**Vedlejší účinky:** Jeden bucket get a čtení malého textového počítadla.

**Chyby a meze:** R2/read chyby se propagují; poškozený text se naopak mění na nulu a není zvlášť signalizován. Není rezervací dalšího uploadu.

**Volající a návaznosti:** handleUpload pouze při kladné dailyQuota před čtením těla.

**Čas a souběh:** Asynchronní samostatné čtení bez zámku; více requestů může načíst stejnou hodnotu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-9e01135de5f65d00"></a>

### 23. Zapíše příští hodnotu přibližného denního počítadla.

`bumpQuota` · **SYMBOL-9e01135de5f65d00** · `darovani-schranka/src/index.js`, řádky 308–312.

```javascript
async function bumpQuota(bucket, day, current)
```

**Účel:** Zapíše příští hodnotu přibližného denního počítadla.

**Vstupy:** Bucket, dříve zachycený day a current z readQuota.

**Výstup:** Promise s dokončením put; žádná nová číselná hodnota se nevrací calleru.

**Postup:** Zapíše String(current+1) do q/+day a contentType text/plain. Neporovnává mezitím změněnou hodnotu.

**Vedlejší účinky:** Samostatný R2 put počítadla, až po datovém/odvolacím objektu.

**Chyby a meze:** Chyba put se propaguje a může dát 500 poté, co balíček už existuje. Nepřidává rollback balíčku, atomickou increment operaci nebo ochranu proti ztracenému update.

**Volající a návaznosti:** handleUpload při kladné kvótě; při quota=0 se vůbec nevolá.

**Čas a souběh:** Asynchronní a neatomické read-modify-write rozdělené mezi více helperů. Počítadlo nevyjadřuje počet aktuálně zbývajících objektů.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-a63b0e70be38b65c"></a>

### 24. Přijme omezený datový nebo odvolací objekt a uloží jej pod klientem zvolený klíč.

`handleUpload` · **SYMBOL-a63b0e70be38b65c** · `darovani-schranka/src/index.js`, řádky 317–357.

```javascript
async function handleUpload(request, env, kind, rest, deps)
```

**Účel:** Přijme omezený datový nebo odvolací objekt a uloží jej pod klientem zvolený klíč.

**Vstupy:** Request s cestou rest, env.SCHRANKA/MAX_BYTES/DAILY_QUOTA, kind donation nebo revocation a deps.now.

**Výstup:** Promise JSON 201,key při dokončeném put i případném bump; jinak konkrétní guardová odpověď. Výjimku zachytí vnější handle.

**Postup:** Pořadí: parseUploadKey, délka, povinný/volitelný delete hash, head existence s 409, den/kvóta s 429, skutečné čtení, strukturální age filtr, put objektu s metadaty a bump počítadla. Prefix je d/ pro donation, jinak r/.

**Vedlejší účinky:** Bucket head, případný get počítadla, čtení request body, put objektu a případný put počítadla. Žádné donor účty, dešifrování nebo automatické doručení příjemci.

**Chyby a meze:** Existence znamená jen klíč, ne shodný obsah. Head a put nemají onlyIf, souběžné zápisy nejsou atomicky odmítnuty. Put může uspět a bump selhat; není rollback. Neplatné vstupy kvótu nezvýší, ale případný neúspěch po put může objekt ponechat.

**Volající a návaznosti:** handle pro PUT /v1/drop/{key} a /v1/revoke/{key}. Skutečný odesílatel backend bere 201 i 409 exists za úspěch; jeho zdrojový tok se dokumentuje odděleně.

**Čas a souběh:** Více await bez transakce. Den a used se zachytí před tělem; není rezervace kvóty ani důkaz stejného obsahu dvou requestů se stejným klíčem.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-7131f6641a6847d3"></a>

### 25. Smaže dosud přítomný datový objekt při znalosti správného mazacího tokenu.

`handleDropDelete` · **SYMBOL-7131f6641a6847d3** · `darovani-schranka/src/index.js`, řádky 359–370.

```javascript
async function handleDropDelete(request, env, rest)
```

**Účel:** Smaže dosud přítomný datový objekt při znalosti správného mazacího tokenu.

**Vstupy:** Request hlavička X-GB-Delete-Token, rest cesty a env.SCHRANKA.

**Výstup:** Promise 204 bez těla po delete; pro špatný klíč, absenci či nesprávný token jednotná 404 JSON odpověď.

**Postup:** Normalizuje key, await head, přečte customMetadata nebo prázdný objekt, await deleteTokenMatches a při true await delete. Nevydává rozdílný text pro jednotlivé důvody odmítnutí.

**Vedlejší účinky:** Bucket head, kryptografické digesty a případný delete. Počítadlo dne se nesnižuje.

**Chyby a meze:** Výjimka R2 či crypto jde do vnějšího 500 catch. Sjednocená 404 není garancí shodného času větví. Ověření staršího head a delete nejsou atomicky svázané; r/ odvolání nelze touto cestou mazat.

**Volající a návaznosti:** handle v DELETE větvi /v1/drop/{key}; serverový _smaz_ve_schrance rozlišuje 204/404/jiné bez přímého čtení obsahu.

**Čas a souběh:** Asynchronní pořadí head→hash→delete. Mezitím může proběhnout jiný upload/admin delete; 204 nepotvrzuje fyzický výmaz všech cizích kopií.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-97bcc61066fd004e"></a>

### 26. Obslouží privilegovaný seznam, stažení a smazání konkrétních objektů.

`handleAdmin` · **SYMBOL-97bcc61066fd004e** · `darovani-schranka/src/index.js`, řádky 372–413.

```javascript
async function handleAdmin(request, env, url, sub)
```

**Účel:** Obslouží privilegovaný seznam, stažení a smazání konkrétních objektů.

**Vstupy:** Request s Authorization, env.ADMIN_TOKEN/SCHRANKA, parsed URL a sub za /v1/admin/.

**Výstup:** Promise JSON seznamu, binárního streamu, 204 nebo konkrétní 401/404/405; chyby platformy do outer 500.

**Postup:** Nejdřív isAdmin. List povolí GET, prefix d/ nebo r/, cursor a limit 1000; mapuje jen key/size/uploaded a cursor při truncated. Object normalizuje d/r key, GET načte stream, DELETE provede head a delete; jiné metody 405, jiné subroute 404.

**Vedlejší účinky:** Podle větve R2 list/get/head/delete. GET neoznačuje vyzvednutí a nic nemaže; administrátor má společný token pro obě kategorie.

**Chyby a meze:** Auth guard předchází podcestě i metodě. Neověřuje, že příjemce před delete uložil nebo rozšifroval obsah; tuto bránu musí vlastnit klient. List je stránkovaný a q/ není vystaveno. Chyby R2 se propagují.

**Volající a návaznosti:** handle pro /v1/admin/; vyzkum/schranka/vyzvedni.py používá list/object GET/DELETE a svůj limit odpovědi.

**Čas a souběh:** Asynchronní jednotlivé operace bez společné vícestránkové nebo download-delete transakce. Opakovaný delete může dát 404 při již nepřítomném objektu.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-6ddaaf0fa7a09e36"></a>

### 27. Omezí zveřejněná metadata jednoho řádku administrátorského seznamu.

`handleAdmin.callback:(res.objects||[]).map:arg0` · **SYMBOL-6ddaaf0fa7a09e36** · `darovani-schranka/src/index.js`, řádky 381–385.

```javascript
(o) =>
```

**Účel:** Omezí zveřejněná metadata jednoho řádku administrátorského seznamu.

**Vstupy:** R2Object o z výsledku list; očekává key, size a uploaded.

**Výstup:** Nový objekt key/size/uploaded; datum Date převede toISOString, jinak String(uploaded).

**Postup:** Vybere jen tři uvedená pole, nepřenese customMetadata ani delete_hash. To není odstranění ostatních metadat z uloženého bucketu.

**Vedlejší účinky:** Pouze nové prezentační objekty v paměti.

**Chyby a meze:** Neplatné Date může vyvolat chybu a skončit outer 500. Callback nevaliduje formát klíče odpovědi R2 ani velikost.

**Volající a návaznosti:** Array.map uvnitř handleAdmin list; tato closure je již jeden raw symbol a role znovu nezvyšuje počty.

**Čas a souběh:** Synchronní mapování konkrétní stránky; neudržuje konzistenci mezi stránkami.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-06a8d6369d6e8941"></a>

### 28. Směruje všechny HTTP požadavky přijímací schránky a sjednotí běžné vnitřní chyby.

`handle` · **SYMBOL-06a8d6369d6e8941** · `darovani-schranka/src/index.js`, řádky 419–458.

```javascript
async function handle(request, env, deps = {})
```

**Účel:** Směruje všechny HTTP požadavky přijímací schránky a sjednotí běžné vnitřní chyby.

**Vstupy:** Request.url/method/headers/body, env a volitelné deps; default now je new Date a crypto je globální.

**Výstup:** Promise Response pro health, upload, donor delete, admin nebo 404/405/500. Vadná konstrukce URL má 404.

**Postup:** Sestaví d s override deps, zkusí URL, potom podle přesné cesty/prefixu a metody deleguje. PUT bez klíče má 400, známý prefix s jinou metodou 405. Vnitřní route try/catch vrací internal bez detailu.

**Vedlejší účinky:** Jen podle vybrané route delegované body/R2/crypto I/O; health sám R2 nevolá. Kód nečte IP hlavičky/request.cf a nemá console logy.

**Chyby a meze:** Vytvoření d a přístup k některým vlastnostem jsou mimo route try; smlouva není obecné zachycení každé chyby libovolného objektu. 200 health neověří bucket, admin secret či skutečné observability. Žádná CORS/cookie hlavička není přidána.

**Volající a návaznosti:** Default export fetch a statické testy. Produkční platforma má binding dodat; falešný test env není dokladem nasazení.

**Čas a souběh:** Asynchronní request dispatcher bez vlastní fronty či globálního zámku. Stejný env bucket může obsluhovat souběžné requesty.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-3278d5884b459673"></a>

### 29. Dodá výchozí hodiny pro denní kvótu při chybějícím override.

`handle.now` · **SYMBOL-3278d5884b459673** · `darovani-schranka/src/index.js`, řádky 420–420.

```javascript
() =>
```

**Účel:** Dodá výchozí hodiny pro denní kvótu při chybějícím override.

**Vstupy:** Žádný explicitní parametr; implicitně aktuální platformní čas.

**Výstup:** Nová instance Date při každém skutečném zavolání closure.

**Postup:** Vrátí new Date; není vyhodnocena už pouhým vložením funkce do d. Deps.now ji může v objektovém spread nahradit.

**Vedlejší účinky:** Jen načtení času; žádné I/O nebo plánovač.

**Chyby a meze:** Nesignalizuje časovou synchronizaci ani přesnost platformy. Nevolatelný override zjistí až upload při pokusu d.now().

**Volající a návaznosti:** handle vytvoří closure, handleUpload ji používá pro quotaDay. Jde o jednu již zahrnutou anonymní raw jednotku.

**Čas a souběh:** Synchronní zachycení času při pozdějším volání. Neurčuje konec uploadu a nemá intervalový timer.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

<a id="symbol-0e3bf844f69908e9"></a>

### 30. Přizpůsobí výchozí export modulu vstupnímu rozhraní Workeru.

`default.fetch` · **SYMBOL-0e3bf844f69908e9** · `darovani-schranka/src/index.js`, řádky 461–463.

```javascript
async fetch(request, env)
```

**Účel:** Přizpůsobí výchozí export modulu vstupnímu rozhraní Workeru.

**Vstupy:** Platformní request a env; třetí execution context tato metoda nepřijímá ani nepoužívá.

**Výstup:** Promise výsledku handle(request,env).

**Postup:** Přímo deleguje do handle bez vlastního deps override, dalšího guardu nebo transformace odpovědi.

**Vedlejší účinky:** Jen účinky delegovaného dispatcheru; neplánuje waitUntil ani vlastní background práci.

**Chyby a meze:** Vlastní catch nemá. Výjimka, která unikne handle, unikne i fetch; běžné route chyby už handle převádí na 500.

**Volající a návaznosti:** Produkční modulový vstup Cloudflare podle main v wrangler.toml; jeden statický test volá export pouze v testovém plánu, zde nevykonaném.

**Čas a souběh:** Asynchronní delegace jedné žádosti, nikoli proces zajišťující doručení příjemci.

**Stav a příklad:** zdrojově popsané, runtime neprovedený. Příslušný případ nebo syntetické očekávání ověřuje uvedený kontrakt jen v popsaném rozsahu; konkrétní metadata a vazby zachovávají původní ID. SHA-256 zdroje: `677fb4af85178e4d44581a0ea5669b4b23b37e639184e66b92469c2b0fef9a6f`.

## Pole a konstanty

Tyto kontrakty jsou doplňkové deklarace, nikoli další raw funkce. Hodnoty testových ADMIN/TOKEN jsou výslovně syntetické; neslouží jako provozní secret.

### VERSION

`FIELD-SCHRANKA-9361bb25982f3265` · řádky 18–18.

```javascript
const VERSION = "0.1.0";
```

**Účel:** Označí verzi zdrojového protokolu přijímače.

**Vstupy:** Pevný string 0.1.0, bez jednotky.

**Výstup:** Hodnota version v health odpovědi.

**Postup:** Health vloží tuto konstantu bez dotazu na deployment metadata.

**Vedlejší účinky:** Samotná konstanta nic nezapisuje.

**Chyby a meze:** Neprokazuje skutečné nasazení, verzi backendu ani commit běžícího Workeru.

**Volající a návaznosti:** handle větev /v1/health a statické očekávání testu.

**Čas a souběh:** Pevná hodnota snímku; sama neudržuje historii vydání.

### DEFAULT_MAX_BYTES

`FIELD-SCHRANKA-b4aed2e9e7281172` · řádky 19–19.

```javascript
const DEFAULT_MAX_BYTES = 26214400;
```

**Účel:** Dodá záložní maximální velikost jednoho souboru.

**Vstupy:** Číslo 26 214 400 bajtů, tedy 25 MiB.

**Výstup:** Fallback pro maxBytes.

**Postup:** Použije se při chybějícím/neplatném env a také při přijaté nule.

**Vedlejší účinky:** Sama nealokuje buffer ani soubor.

**Chyby a meze:** Není dokladem skutečného limitu platformy nebo dostupné RAM.

**Volající a návaznosti:** maxBytes → checkContentLength/readBodyLimited a health.

**Čas a souběh:** Technický pevný limit snímku, nikoli klinický nebo dárcovský parametr.

### DEFAULT_DAILY_QUOTA

`FIELD-SCHRANKA-40208538ef8f45b3` · řádky 20–20.

```javascript
const DEFAULT_DAILY_QUOTA = 500;
```

**Účel:** Stanoví fallback přibližného denního počtu uploadů.

**Vstupy:** Číslo 500, počet uploadů za UTC den.

**Výstup:** Výchozí výsledek dailyQuota.

**Postup:** Chybějící nebo neplatný env přejde na 500; explicitní nula se zachová zvlášť.

**Vedlejší účinky:** Sama nevytváří počítadlo.

**Chyby a meze:** Počet není striktní souběžný limit ani ověřená kapacita 500 dárců.

**Volající a návaznosti:** dailyQuota a následná readQuota/bumpQuota větev.

**Čas a souběh:** Obě kategorie sdílejí den; počet se neřídí časovým pásmem klienta.

### AGE_MAGIC

`FIELD-SCHRANKA-acfff34816307d7e` · řádky 21–21.

```javascript
const AGE_MAGIC = "age-encryption.org/v1\n";
```

**Účel:** Rozpozná přesný začátek přijímané binární varianty.

**Vstupy:** String age-encryption.org/v1 zakončený LF.

**Výstup:** Vzor bajtového porovnání začátku souboru.

**Postup:** checkAgeHeader porovná délku i každý znak magic proti vstupním bajtům.

**Vedlejší účinky:** Žádná dešifrovací nebo storage operace.

**Chyby a meze:** Armored formát a jiné zakončení/znění nejsou tímto vzorem přijaty.

**Volající a návaznosti:** checkAgeHeader a syntetická očekávání formátu.

**Čas a souběh:** Konstanta protokolového filtru, bez času či kryptografického tajemství.

### MAX_AGE_HEADER_BYTES

`FIELD-SCHRANKA-959a72b35ff9face` · řádky 23–23.

```javascript
const MAX_AGE_HEADER_BYTES = 16384;
```

**Účel:** Omezí počet bajtů pro hledání zakončení hlavičky.

**Vstupy:** Číslo 16 384 bajtů.

**Výstup:** Horní mez scan intervalu hlavičky.

**Postup:** checkAgeHeader použije min(bytes.length,konstanta); newline ukončovacího řádku musí ležet uvnitř intervalu.

**Vedlejší účinky:** Sama nemění maximální velikost celého payloadu.

**Chyby a meze:** Jde o projektový filtr, nikoli obecné normativní maximum všech age souborů.

**Volající a návaznosti:** checkAgeHeader a jeho ASCII loop.

**Čas a souběh:** Pevný scan limit nezávislý na trvání přenosu.

### MIN_AGE_PAYLOAD_BYTES

`FIELD-SCHRANKA-48b727f024c8ecf6` · řádky 25–25.

```javascript
const MIN_AGE_PAYLOAD_BYTES = 32;
```

**Účel:** Požaduje minimální délku za zakončovacím LF.

**Vstupy:** Číslo 32 bajtů.

**Výstup:** Dolní mez bytes.length-(end+1).

**Postup:** Po rozpoznání koncového řádku se testuje payload>=32.

**Vedlejší účinky:** Žádné čtení klíče ani autentizační výpočet.

**Chyby a meze:** Dostatek bajtů neověřuje nonce, tag, dešifrování nebo skutečný obsah.

**Volající a návaznosti:** checkAgeHeader před uložením objektu.

**Čas a souběh:** Konstanta délky, nikoli stáří nebo garance příjemce.

### HEX64

`FIELD-SCHRANKA-13b8855478e38c53` · řádky 27–27.

```javascript
const HEX64 = /^[0-9a-f]{64}$/;
```

**Účel:** Omezí syntaxi mazacího hashe.

**Vstupy:** RegExp pro přesně 64 malých hex znaků.

**Výstup:** Bool test použitý po trim/lowercase.

**Postup:** normalizeDeleteHash vrátí text jen při shodě celého řetězce.

**Vedlejší účinky:** Sama nic nehashuje.

**Chyby a meze:** Nejde o porovnání se skutečným tokenem; prefix sha256 není součástí povoleného textu.

**Volající a návaznosti:** normalizeDeleteHash v uploadu a mazání.

**Čas a souběh:** Bez stavového g/y flagu; opakovaný test neposouvá regex cursor.

### HEX32

`FIELD-SCHRANKA-90db00173522e5c7` · řádky 28–28.

```javascript
const HEX32 = /^[0-9a-f]{32}$/;
```

**Účel:** Omezí holý upload identifikátor.

**Vstupy:** RegExp pro přesně 32 malých hex znaků.

**Výstup:** Bool parseUploadKey.

**Postup:** Kontrola celého řetězce bez přidaného prefixu nebo URL decoding.

**Vedlejší účinky:** Žádné generování klíče ani head bucketu.

**Chyby a meze:** Neověřuje zdroj náhodnosti, HMAC odvození nebo vlastnictví.

**Volající a návaznosti:** parseUploadKey v handleUpload.

**Čas a souběh:** Pevná syntaxe; stejný identifikátor lze použít v oddělených namespace d/r.

### HEX_TOKEN

`FIELD-SCHRANKA-b2b47a7b5fa3a692` · řádky 29–29.

```javascript
const HEX_TOKEN = /^[0-9a-f]{2,256}$/;
```

**Účel:** Omezí tvar předloženého mazacího tokenu.

**Vstupy:** RegExp pro 2 až 256 malých hex znaků včetně liché délky.

**Výstup:** Bool guard před digesty.

**Postup:** deleteTokenMatches nejdřív normalizuje text a pak použije tento výraz.

**Vedlejší účinky:** Sama nepočítá digest.

**Chyby a meze:** Není to vynucení serverového 64znakového tokenu; lichá délka používá jen textovou variantu hashe.

**Volající a návaznosti:** deleteTokenMatches.

**Čas a souběh:** Bez času expirace tokenu; platnost plyne z přítomného objektu a hashe.

### DROP_KEY

`FIELD-SCHRANKA-325bddecca596d40` · řádky 30–30.

```javascript
const DROP_KEY = /^d\/[0-9a-f]{32}$/;
```

**Účel:** Omezí namespace donor mazání.

**Vstupy:** RegExp d/ a přesně 32 malých hex znaků.

**Výstup:** Bool kontroly klíče po decoding a případném doplnění prefixu.

**Postup:** parseDropKeyFromPath vrátí text pouze při shodě celého klíče.

**Vedlejší účinky:** Žádné smazání samo.

**Chyby a meze:** r/ a q/ nejsou přijaty; nejde o ověření mazacího tokenu.

**Volající a návaznosti:** parseDropKeyFromPath a handleDropDelete.

**Čas a souběh:** Statická syntaxe nezajišťuje atomickou vazbu dřívějšího head na delete.

### ANY_KEY

`FIELD-SCHRANKA-a7201591894b9215` · řádky 31–31.

```javascript
const ANY_KEY = /^[dr]\/[0-9a-f]{32}$/;
```

**Účel:** Omezí admin přístup na data a odvolání.

**Vstupy:** RegExp d/ nebo r/ a 32 malých hex znaků.

**Výstup:** Bool validace admin object klíče.

**Postup:** parseAnyKeyFromPath po decodeURIComponent použije tento whitelist.

**Vedlejší účinky:** Sama nic nečte.

**Chyby a meze:** Název any neznamená libovolný bucket klíč; počítadlo q/ je odmítnuté.

**Volající a návaznosti:** parseAnyKeyFromPath v admin GET/DELETE.

**Čas a souběh:** Pevný whitelist pro obě administrátorské operace.

### QUOTA_PREFIX

`FIELD-SCHRANKA-8333eddd1177b64f` · řádky 32–32.

```javascript
const QUOTA_PREFIX = "q/";
```

**Účel:** Oddělí interní denní počítadla od přijímaných souborů.

**Vstupy:** String q/.

**Výstup:** Začátek objektového klíče q/YYYY-MM-DD.

**Postup:** readQuota a bumpQuota připojí zachycený UTC den.

**Vedlejší účinky:** Sama nezapisuje R2.

**Chyby a meze:** Admin list/object whitelist počítadla nevystaví; automatický lifecycle zde nastaven není.

**Volající a návaznosti:** readQuota, bumpQuota a provozní návrh úklidu v README.

**Čas a souběh:** Datum se připojuje pro konkrétní request; starší denní objekty samy nezmizí.

### MESSAGES

`FIELD-SCHRANKA-295a6d6df6c11879` · řádky 48–59.

```javascript
const MESSAGES = {
  too_large: "Soubor je vetsi nez povoleny limit.",
  not_age: "Telo neni binarni age soubor (age-encryption.org/v1 se stanzou X25519).",
  missing_length: "Chybi nebo nesedi hlavicka Content-Length.",
  bad_delete_hash: "Hlavicka X-GB-Delete-Hash musi byt hex SHA-256 (64 znaku).",
  quota_exceeded: "Schranka dnes prijala maximalni pocet souboru, zkus to zitra.",
  unauthorized: "Chybi nebo nesedi pristupovy token.",
  not_found: "Nenalezeno.",
  method_not_allowed: "Metoda neni povolena.",
  bad_key: "Klic objektu musi byt presne 32 malych hex znaku.",
  exists: "Objekt s timto klicem uz ve schrance je (neprepisuje se).",
};
```

**Účel:** Zpřístupní katalog výchozích textů pro známé strojové chyby.

**Vstupy:** Objekt code→český text bez diakritiky podle zdroje.

**Výstup:** Fallback error.message pro errorResponse.

**Postup:** Přímý message má přednost, potom katalog, potom samotný code. Internal má vlastní explicitní text.

**Vedlejší účinky:** Sám nic neloguje.

**Chyby a meze:** Text not_age je širší než skutečný strukturální filtr; příručka nevydává tuto hlášku za kryptografickou validaci.

**Volající a návaznosti:** errorResponse ve všech chybových větvích.

**Čas a souběh:** Katalog je konstanta reference objektu; nikde se v tomto modulu nemění, ale nejde o Object.freeze.

## Rozsah kontroly

Přítomnost karty a syntakticky úspěšné AST nejsou důkazem cloudového nasazení, provedeného testu, skutečného šifrování nebo doručení dat. Zdrojové otisky, časová osa a neprovedená očekávání se uchovávají odděleně od aktivních návodů. Případné mezery v platformní a provozní kontrole se nezastupují celkovým tvrzením „ověřeno“.
