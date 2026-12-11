# API přijímací schránky

Tento protokol patří samostatnému přijímači `darovani-schranka`, nikoli přihlášenému mobilnímu API backendu. Základní URL závisí na budoucím schváleném nasazení; příklady používají výhradně nefunkční doménu `schranka.example.invalid`. Produktový stav je implementovaný zdroj, nové nasazení ani end-to-end doručení zde nebyly prokázány. Verze health odpovědi je `0.1.0`. [Technický tok](../technika/darovani-prijimaci-schranka.md) a [provozní návod](../provoz/prijimaci-schranka.md) vymezují souvislosti.

## Společné odpovědi

JSON odpovědi mají `cache-control: no-store`, `content-type: application/json; charset=utf-8` a `x-content-type-options: nosniff`. Binární GET a prázdné 204 mají vlastní uvedené hlavičky; automaticky nepřebírají všechny JSON hlavičky. Chyba má tvar:

```json
{"error":{"code":"not_found","message":"Nenalezeno."}}
```

Kód rozlišuje zamýšlený guard. Neočekávaná chyba uvnitř hlavního route try se převádí na `500` s `internal` a statickým textem bez detailu. Některé přípravy vstupních objektů jsou před tímto try; nejde o obecné zachycení všech chyb libovolných testových objektů. Odpovědi samy nepřidávají CORS ani cookies. Absence CORS není zákaz serverového klienta.

## Operace

### 1. GET /v1/health

Zdroj: `src/index.js`, řádky 431–434.

**Autentizace:** Bez autentizace.

**Vstupy:** MAX_BYTES je čtena a normalizována z env; R2 ani ADMIN_TOKEN se pro tuto větev nepoužívají.

**Úspěšná odpověď:** 200 JSON ok=true, version=0.1.0, max_bytes podle konfigurace; no-store a nosniff.

**Odmítnutí a chyby:** Jiná metoda na stejné cestě 405.

**Účinky a meze:** Žádné I/O bucketu; odpověď neověřuje přístup k R2, admin tajemství, logy, lifecycle ani dešifrování.

### 2. PUT /v1/drop/{key}

Zdroj: `src/index.js`, řádky 317–357.

**Autentizace:** Veřejný upload, bez účtu a bez admin Bearer. Hash slouží následnému mazání a není ověřením identity odesílatele.

**Vstupy:** Key přesně 32 malých hex znaků bez prefixu a percent decoding. Povinné Content-Length a platné X-GB-Delete-Hash; body projde počítanou délkou a strukturálním age filtrem.

**Úspěšná odpověď:** 201 JSON key=d/{key}, až po put objektu a případném bump kvóty.

**Odmítnutí a chyby:** 400 bad_key/bad_delete_hash/not_age, 411 missing_length, 413 too_large, 409 exists, 429 quota_exceeded, 500 internal při zachycené vnitřní chybě. Pořadí validací má přednost před pozdější chybou.

**Účinky a meze:** R2 objekt s octet-stream a delete_hash/kind=donation, případně q/den. Úspěšný put může předcházet chybě počítadla a odpovědi 500. Exists neporovnává tělo. Head a put nejsou jedna atomická create-only operace.

### 3. PUT /v1/revoke/{key}

Zdroj: `src/index.js`, řádky 317–357.

**Autentizace:** Veřejný upload odvolacího objektu, bez admin Bearer.

**Vstupy:** Stejný formát klíče, délky a body jako drop. X-GB-Delete-Hash je nepovinná; při přítomnosti musí být platná.

**Úspěšná odpověď:** 201 JSON key=r/{key}; oddělený namespace může použít stejných 32 znaků jako d/.

**Odmítnutí a chyby:** Stejná uploadová škála; DELETE této route má 405.

**Účinky a meze:** Objekt kind=revocation a sdílená denní kvóta. Bez hashe se metadata delete_hash uloží jako prázdný řetězec. Odvolání samo nic nedešifruje, nehledá dárce a nevymaže již importované údaje; příjemce je musí zpracovat další komponentou.

### 4. DELETE /v1/drop/{key}

Zdroj: `src/index.js`, řádky 359–370.

**Autentizace:** Znalost platného X-GB-Delete-Token pro uložený hash; bez uživatelského účtu.

**Vstupy:** Klíč po decodeURIComponent může být holých 32 hex nebo d/32hex včetně zakódovaného lomítka. Token se trimuje/lowercase, povoleny 2 až 256 hex znaky.

**Úspěšná odpověď:** 204 prázdná odpověď s no-store po delete.

**Odmítnutí a chyby:** Neplatný klíč, absence či nesprávný token mají stejnou 404 not_found odpověď. Vnitřní chyba může dát 500; časová shoda všech odmítnutí není zaručena.

**Účinky a meze:** Maže jen konkrétní d/ objekt. Nemění denní počítadlo ani r/ odvolání. Dřívější ověření head a pozdější delete mohou mít souběžné okno.

### 5. GET /v1/admin/list?prefix=d/|r/&cursor=…

Zdroj: `src/index.js`, řádky 372–387.

**Autentizace:** Přesný Bearer podle ADMIN_TOKEN, nakonfigurovaného jako řetězec délky alespoň 16. Guard předchází kontrole podcesty a metody.

**Vstupy:** Prefix výchozí d/, povolen d/ nebo r/. Cursor je opaque token předaný R2; limit požadován 1000.

**Úspěšná odpověď:** 200 JSON objects s key/size/uploaded; cursor při truncated, jinak null. Počet může být menší než limit, proto konec určuje cursor/truncated.

**Odmítnutí a chyby:** 401 při neplatném adminovi, 405 při jiné metodě, 404 pro nepovolený prefix, 500 při zachycené vnitřní chybě.

**Účinky a meze:** Čte metadata jedné stránky, nevydává delete_hash ani q/ objekty, nic nevyzvedává nebo nemaže.

### 6. GET /v1/admin/object/{key}

Zdroj: `src/index.js`, řádky 389–403.

**Autentizace:** Admin Bearer.

**Vstupy:** Po percent decoding přesně d/ a 32 malých hex znaků nebo r/ a 32 malých hex znaků.

**Úspěšná odpověď:** 200 stream octet-stream, Content-Length ze size a no-store.

**Odmítnutí a chyby:** 401, 404 nebo zachycené 500; další nepovolené metody má tato podcesta 405.

**Účinky a meze:** Čtení objektu. Žádný příznak stažení, doručení příjemci nebo automatický delete.

### 7. DELETE /v1/admin/object/{key}

Zdroj: `src/index.js`, řádky 404–410.

**Autentizace:** Admin Bearer.

**Vstupy:** Stejný omezený namespace klíče jako admin GET.

**Úspěšná odpověď:** 204 po head a delete; bez těla, no-store.

**Odmítnutí a chyby:** 401, 404 pro nepřítomný či vadný objekt, 500 pro zachycenou vnitřní chybu.

**Účinky a meze:** Maže konkrétní d/ nebo r/ objekt. Worker neověřuje předchozí uložení a dešifrování na počítači; tuto bránu vlastní vyzvedávací klient.

## Pořadí, opakování a potvrzení výsledku

U uploadu má přednost klíč, deklarace délky, hash, existence, kvóta, skutečné body a jeho filtr; teprve potom put a počítadlo. Dva vadné vstupy proto nemusí vrátit chybu, kterou člověk očekává podle pozdějšího kroku. Samotné PUT `/v1/drop` nebo `/v1/revoke` bez klíče mají 400, ostatní metody těchto přesných cest 405. Neznámá cesta má 404.

`409 exists` nepotvrzuje shodné bytes nebo delete hash. `500` po úspěšném put může znamenat uložený objekt s nedokončeným počítadlem. Opakovaný upload proto nemusí být bez dalších účinků a návrat se nesmí vydávat za ověření příjemce. GET object neoznačuje soubor za vyzvednutý; DELETE je samostatná operace. Odpověď 204 ze schránky není potvrzením výmazu již stažených nebo importovaných kopií.

## Syntetický příklad klíčů a metadat

```json
{"key":"d/0123456789abcdef0123456789abcdef"}
```

```json
{"objects":[{"key":"d/0123456789abcdef0123456789abcdef","size":128,"uploaded":"2026-10-25T10:00:00.000Z"}],"cursor":null}
```

Jde o ilustrace, které nebyly odeslány ani přijaty. Metadata času a velikosti zde neprokazují skutečný objekt. List požaduje nejvýše 1000 položek, ale konec se řídí `truncated` a cursorem, nikoli samotnou délkou stránky. Cursor je neprůhledný token; numerický offset falešného R2 helperu do skutečného protokolu nepatří.

## Kontrola a reference

Celý přijímač i syntetické testy byly přečtené a jednotlivě popsány. API registr obsahuje sedm místních source-only kandidátů; tato kapitola nemění sdílený OpenAPI backendu. Volání na schránku, testový běh nebo cloudové nastavení nebyly provedené. Přesné funkce a jejich vlastní chyby jsou v [referenci Workeru](../reference/schranka/worker.md), rozsah statických pojistek v [referenci testů](../reference/schranka/testy-a-falesne-r2.md).
