# Laboratorní výsledky a dokumenty — úplná serverová reference

[Reference](../README.md) · [Vydání a platnost](../../zmeny/vydani.md)

Úplný zdrojový výklad uvedených modulů podle pracovního stromu ověřeného 9. října 2026. Každá karta má původní identitu a podpis; účel a souvislosti byly doplněny ruční četbou těla. Provedené izolované kontroly a přesné náhrady závislostí uvádí [výsledek](../../vyvoj/overeni-dokumentace.md#overeni-laboratore). Toto ověření nezastupuje HTTP autorizaci, PostgreSQL, skutečný telefon ani nasazení.

## `backend/routers/labs.py` — celý modul

<a id="symbol-9c85dc110fac584d"></a>

### `_detect_document_content_type`

Identita `SYMBOL-9c85dc110fac584d`.

```python
_detect_document_content_type(raw: bytes) -> Optional[str]
```

Předá původní bajty společnému detektoru signatur souborů a vrátí MIME nebo None.

**Účinky, chyby a čas:** Nedekóduje celý dokument, neprovádí OCR ani antivirovou kontrolu. Neznámý obsah se při uploadu odmítne; při downloadu se vrátí jako application/octet-stream.

**Návaznosti a ověření:** Společný detektor je úplně popsán v referenci úložiště; tato obálka zachovává lokální rozhraní routeru.

<a id="symbol-a5b7b137e3da516f"></a>

### `LabMarkerOut`

Identita `SYMBOL-a5b7b137e3da516f`.

```python
LabMarkerOut(BaseModel)
```

Výstup jednoho ze 16 katalogových markerů: kód, název, jednotka, volitelné dolní/horní meze, skupina a počet desetinných míst.

**Účinky, chyby a čas:** Meze jsou data pro předvyplnění formuláře, nikoli validátor vloženého výsledku nebo individuální léčebný cíl. Počet desetinných míst sám nezaokrouhluje uložené číslo.

**Návaznosti a ověření:** GET catalog vytváří tyto modely ze statického LAB_CATALOG.

<a id="symbol-e7fb9ec5cc6c51af"></a>

### `LabResultCreate`

Identita `SYMBOL-e7fb9ec5cc6c51af`.

```python
LabResultCreate(FiniteFloatModel)
```

Přijme kód 1–50 znaků, konečné číslo value, jednotku 1–30 znaků, aware taken_at a volitelné meze, zdroj manual/doc a poznámku do 500 znaků.

**Účinky, chyby a čas:** NaN a nekonečna odmítá FiniteFloatModel. Neověřuje kladnost hodnoty, pořadí mezí, shodu jednotky s markerem, známý kód ani stáří či budoucnost data. Řetězce pouze délkově omezuje, neodstraňuje prázdné mezery.

**Návaznosti a ověření:** Formulář má další omezení vstupu; API přijímá širší množinu hodnot. Označení doc samo neznamená automatické čtení zprávy.

<a id="symbol-71c6efa0451de5e7"></a>

### `LabResultUpdate`

Identita `SYMBOL-71c6efa0451de5e7`.

```python
LabResultUpdate(FiniteFloatModel)
```

Částečný PATCH má stejné typy a délky jako vytvoření, ale každé pole je nepovinné a nullable.

**Účinky, chyby a čas:** exclude_unset odliší vynechaný klíč od výslovného null. Null smí vyčistit ref_low/ref_high/note; u test_code/value/unit/taken_at/source projde schématem, ale původní DB sloupec jej zakazuje. Izolované ověření zachycuje IntegrityError.

**Návaznosti a ověření:** Nález FIND-D3-200 popisuje tento rozdíl; není to zaručená odpověď HTTP 422.

<a id="symbol-f2e60bd56b7fdf8d"></a>

### `LabResultResponse`

Identita `SYMBOL-f2e60bd56b7fdf8d`.

```python
LabResultResponse(BaseModel)
```

Vrací ID a uloženou hodnotu včetně jednotky, mezí, času odběru, původu, poznámky a časů vytvoření/úpravy.

**Účinky, chyby a čas:** Neobsahuje user_id. Časové výstupy jsou datetime, nikoli AwareDatetime, a odpověď sama nezaručuje konverzi do uživatelského pásma.

**Návaznosti a ověření:** Handler načte původní ORM objekt pomocí model_validate(from_attributes=True); přístup k cizím datům musí omezit SQL.

<a id="symbol-e8e8178126bde877"></a>

### `DocumentResponse`

Identita `SYMBOL-e8e8178126bde877`.

```python
DocumentResponse(BaseModel)
```

Vrací metadata dokumentu: ID, druh, zobrazovaný název, MIME, velikost, volitelné datum a propojené laboratorní ID, čas nahrání.

**Účinky, chyby a čas:** Neobsahuje bajty dokumentu, cestu file_ref ani user_id. Stažení má samostatnou operaci.

**Návaznosti a ověření:** Po uploadu i při seznamu vzniká stejná odpověď z ORM modelu.

<a id="symbol-96299fd101b23dea"></a>

### `_client_context`

Identita `SYMBOL-96299fd101b23dea`.

```python
_client_context(request: Request) -> tuple[Optional[str], Optional[str]]
```

Získá klientskou IP společným helperem a User-Agent ořízne na prvních 500 znaků; chybějící hlavička znamená None.

**Účinky, chyby a čas:** Sám nepřepisuje pravidla důvěry proxy. Dokumentární test nahrazuje _client_ip syntetickou IP; skutečný proxy řetězec není tímto testován.

**Návaznosti a ověření:** Výstupy se připojí k citlivým auditním událostem.

<a id="symbol-ee3303a098858ca7"></a>

### `_audit`

Identita `SYMBOL-ee3303a098858ca7`.

```python
_audit(db: AsyncSession, request: Request, user_id: int, action: str, *, entity_type: Optional[str]=None, entity_id: Optional[int]=None, meta: Optional[dict]=None) -> None
```

Přidá audit labs.read nebo labs.write s vlastníkem, druhem/ID entity a zadanými metadaty operace.

**Účinky, chyby a čas:** Commit provádí volající, a proto i čtení seznamu nebo souboru zapisuje audit a potvrzuje transakci. Router předává kód markeru, názvy změněných polí, počty, druh a velikost, nikoli samotnou číselnou hodnotu nebo obsah souboru.

**Návaznosti a ověření:** Izolované ověření zachytává argumenty AuditService; nevytváří produkční auditní tabulku.

<a id="symbol-550f966e66237f31"></a>

### `_get_owned_result`

Identita `SYMBOL-550f966e66237f31`.

```python
_get_owned_result(db: AsyncSession, result_id: int, user_id: int) -> LabResult
```

Vybere laboratorní řádek současně podle ID a user_id.

**Účinky, chyby a čas:** Chybějící i cizí řádek vrátí stejnou HTTPException 404 lab_result_not_found; neprozrazuje existenci cizího ID.

**Návaznosti a ověření:** Sdílená brána úpravy, smazání a propojení nahraného dokumentu.

<a id="symbol-94e7a096f8820acd"></a>

### `_get_owned_document`

Identita `SYMBOL-94e7a096f8820acd`.

```python
_get_owned_document(db: AsyncSession, doc_id: int, user_id: int) -> MedicalDocument
```

Vybere dokument současně podle ID a user_id.

**Účinky, chyby a čas:** Chybějící i cizí řádek znamená 404 document_not_found; existenci fyzického souboru neověřuje.

**Návaznosti a ověření:** Používá stažení a smazání; až potom se pracuje s file_ref.

<a id="symbol-a6ffd3d8fb0959ca"></a>

### `_sanitize_header_filename`

Identita `SYMBOL-a6ffd3d8fb0959ca`.

```python
_sanitize_header_filename(name: Optional[str]) -> str
```

Pro hlavičku odstraní netisknutelné znaky, dvojitou uvozovku a zpětné lomítko, ořízne okraje a prázdný výsledek nahradí document.

**Účinky, chyby a čas:** Dopředné lomítko neodstraňuje; jde o zobrazovaný název v hlavičce, nikoli cestu používanou úložištěm. Odstranění CR/LF brání přidání další hlavičky.

**Návaznosti a ověření:** Další helper připraví ASCII náhradu a UTF-8 parametr filename*.

<a id="symbol-8d57be0a327a5e76"></a>

### `_content_disposition_attachment`

Identita `SYMBOL-8d57be0a327a5e76`.

```python
_content_disposition_attachment(name: Optional[str]) -> str
```

Vytvoří attachment se dvěma názvy: ASCII filename pro starší klienty a procentově kódovaný UTF-8 filename* pro původní čitelný název.

**Účinky, chyby a čas:** NFKD odstraňuje diakritiku; středník v ASCII variantě mění na podtržítko. Zůstane-li jen přípona, doplní document, například 文档.pdf → document.pdf. Výsledek lze zapsat do latin-1 HTTP hlavičky.

**Návaznosti a ověření:** Řeší stahování českých a dalších Unicode názvů; reálné chování prohlížečů není izolovaným testem potvrzeno.

<a id="symbol-57db08d87ec6e562"></a>

### `get_catalog`

Identita `SYMBOL-57db08d87ec6e562`.

```python
get_catalog(current_user=Depends(get_current_user)) -> list[LabMarkerOut]
```

Vrátí všech 16 statických markerů jako LabMarkerOut pro přihlášeného uživatele.

**Účinky, chyby a čas:** Nepoužívá datovou souhlasovou bránu ani audit, protože vrací společný katalog bez uživatelových hodnot. Nemění databázi.

**Návaznosti a ověření:** Mobil katalog používá pro volbu markeru a předvyplnění jednotky a mezí; server je při vytvoření automaticky nedoplňuje.

<a id="symbol-483278f9adeeea26"></a>

### `list_results`

Identita `SYMBOL-483278f9adeeea26`.

```python
list_results(request: Request, test_code: Optional[str]=Query(None, max_length=50), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> list[LabResultResponse]
```

Vrátí všechny vlastní laboratorní hodnoty, volitelně omezené neprázdným přesným test_code, řazené taken_at sestupně a potom ID sestupně.

**Účinky, chyby a čas:** Nemá stránkování ani limit. Prázdný řetězec filtr nevytvoří; kód se nenormalizuje. Zapíše labs.read s počtem a filtrem a provede commit ještě před sestavením odpovědi.

**Návaznosti a ověření:** Mobilní repository je serverová; seznam neslouží jako lokální fronta synchronizace.

<a id="symbol-a1faf279cf426f2d"></a>

### `create_result`

Identita `SYMBOL-a1faf279cf426f2d`.

```python
create_result(body: LabResultCreate, request: Request, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> LabResultResponse
```

Z přijatých polí vloží nový vlastní laboratorní řádek, flush získá ID, zapíše audit, commitne, obnoví řádek a vrátí odpověď.

**Účinky, chyby a čas:** Neznámý kód pouze zaloguje a přijme. Katalogové meze ani jednotku nedosazuje a nemá idempotency key; opakované POST vytváří další hodnotu. Chyba refresh po commitu nemusí znamenat neuložení.

**Návaznosti a ověření:** Záznam je samostatný; upload dokumentu tuto operaci automaticky nevyvolává.

<a id="symbol-a88b75279e810069"></a>

### `update_result`

Identita `SYMBOL-a88b75279e810069`.

```python
update_result(result_id: int, body: LabResultUpdate, request: Request, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> LabResultResponse
```

Po ověření vlastníka přepíše právě přítomná pole, nastaví updated_at na aktuální UTC, audituje názvy polí, commitne a obnoví odpověď.

**Účinky, chyby a čas:** I prázdný PATCH aktualizuje čas a potvrzuje transakci. Výslovný null nepovoleného DB pole vyvolá databázovou chybu; handler ji nemapuje na vlastní validační HTTP odpověď.

**Návaznosti a ověření:** Mobil při úpravě posílá i volitelné meze a poznámku; jejich null je legitimní vymazání. API umožňuje měnit kód, i když jej mobil při editaci zamyká.

<a id="symbol-d1c78c314b5dd4ea"></a>

### `delete_result`

Identita `SYMBOL-d1c78c314b5dd4ea`.

```python
delete_result(result_id: int, request: Request, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Po kontrole vlastníka fyzicky smaže laboratorní řádek, přidá audit a provede commit; HTTP registrace vrací 204.

**Účinky, chyby a čas:** Cizí či opakovaně smazané ID vrací 404. Cizí klíč MedicalDocument.linked_lab_id má ON DELETE SET NULL: dokument i soubor zůstávají zachované.

**Návaznosti a ověření:** Původní ORM cizí klíč i SQL byly ověřeny na syntetické RAM SQLite se zapnutými foreign keys; nikoli v produkci.

<a id="symbol-f5f8ad78ef7eee4c"></a>

### `upload_document`

Identita `SYMBOL-f5f8ad78ef7eee4c`.

```python
upload_document(request: Request, file: UploadFile=File(...), kind: str=Form('other'), taken_at: Optional[date]=Form(None), linked_lab_id: Optional[int]=Form(None), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> DocumentResponse
```

Ověří druh, deklarovaný typ/příponu a vlastníka volitelně propojeného výsledku; přečte nejvýše 15 MiB + 1 bajt, ověří velikost a signaturu, uloží soubor a poté metadata s auditem.

**Účinky, chyby a čas:** Limit je 15 × 1024 × 1024 bajtů. Prázdné/neznámé/nesouhlasné typy mají 415, překročení 413, neplatný druh 422, cizí propojení 404. Při chybě flush/audit/commit provede rollback a smaže nový soubor; refresh je až mimo tento ochranný blok.

**Návaznosti a ověření:** Soubor ukládá storage_service šifrovaně v původních bajtech, bez OCR a bez převodu obrázku. Test routeru nahrazuje úložiště paměťovým záznamníkem; skutečné šifrování má vlastní oddělené ověření.

<a id="symbol-1e9d17d73b5bbfa6"></a>

### `list_documents`

Identita `SYMBOL-1e9d17d73b5bbfa6`.

```python
list_documents(request: Request, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> list[DocumentResponse]
```

Vrátí metadata všech vlastních dokumentů od nejnovějšího uploaded_at, při shodě vyšší ID první.

**Účinky, chyby a čas:** Bez stránkování a bez čtení souborů. Audituje počet a provede commit; chybějící fyzický blob tím neodhalí.

**Návaznosti a ověření:** Mobil z těchto metadat vytváří seznam dokumentů; obsah získá až samostatným downloadem.

<a id="symbol-162ab9b780836c36"></a>

### `download_document`

Identita `SYMBOL-162ab9b780836c36`.

```python
download_document(document_id: int, request: Request, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> Response
```

Po ověření vlastnictví načte a dešifruje dokument přes úložiště, audituje stažení, commitne a vrátí bajty s Content-Disposition attachment a nosniff.

**Účinky, chyby a čas:** Chybějící soubor mapuje na 404 document_file_missing, ostatní chyby propaguje. MIME odvozuje z vrácených bajtů, ne z uložené deklarace; nerozpoznané bajty dostanou application/octet-stream. Fallback dešifrování může propustit původní token.

**Návaznosti a ověření:** Nález FIND-D3-199 a kapitola souborů popisují omezení chybného klíče; samotná úspěšná HTTP odpověď nemusí dokazovat platný PDF obsah.

<a id="symbol-81c192226e6d04a1"></a>

### `delete_document`

Identita `SYMBOL-81c192226e6d04a1`.

```python
delete_document(document_id: int, request: Request, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Ověří vlastníka, nejprve odstraní fyzický soubor a až potom databázový řádek s auditem a commitem.

**Účinky, chyby a čas:** Chyba úložiště se převádí na 503 document_delete_failed_retry a řádek zůstává pro opakování. Nepřítomný soubor helper toleruje. Selže-li až DB commit, soubor už může být pryč; úspěšné opakování po dokončeném smazání vrací 404.

**Návaznosti a ověření:** Dva prostředky nemají společnou atomickou transakci. Dokumentární test zahrnuje úspěch, chybějící blob, chybu souboru i následnou chybu DB.

## `backend/utils/lab_catalog.py` — celý modul

<a id="symbol-b6999597cb5c0d81"></a>

### `LabMarker`

Identita `SYMBOL-b6999597cb5c0d81`.

```python
LabMarker(TypedDict)
```

Typový popis položky katalogu: code, label, unit, volitelné číselné meze, category a decimals.

**Účinky, chyby a čas:** TypedDict pomáhá nástrojům při práci s kódem; sám při běhu nevynucuje medicínskou správnost ani konzistenci markeru a jednotky.

**Návaznosti a ověření:** Přesné hodnoty všech 16 položek uvádí kapitola laboratorních mezí.

<a id="symbol-c462d41a2257567d"></a>

### `is_known_code`

Identita `SYMBOL-c462d41a2257567d`.

```python
is_known_code(code: str) -> bool
```

Ověří přesnou přítomnost kódu v mapě sestavené ze statického LAB_CATALOG.

**Účinky, chyby a čas:** Netrimuje a nemění velikost písmen. False pouze spustí informační log při vytvoření, není zákaz uložit rozšiřující kód.

**Návaznosti a ověření:** Souvislost s API je záměrně slabá: katalog předvyplňuje formulář, databázové pole zůstává rozšiřitelné.
