# Laboratoř a dokumenty — význam API

[API rozcestník](README.md) · [Surový kontrakt](operace/labs.md) · [Technické souvislosti](../technika/laboratore-a-dokumenty.md) · [Serverová reference](../reference/backend/laboratore.md)

Základ cesty je /api/v1/labs. Všech devět operací používá get_current_user. Kromě katalogu je zapojena brána labs_docs_processing; skutečné vynucení závisí na konfiguraci. Cizí ID a neexistující vlastní ID vrací stejnou 404. Datové čtení také zapisuje audit a commit. Níže uvedené úspěšné HTTP statusy vyplývají z registrace; test volal těla funkcí bez skutečného HTTP a bez vynucení auth/consent.

## Výsledky

<a id="api-0f2461b108b4fb01"></a>

### GET /catalog

200: pole 16 položek code, label, unit, ref_low, ref_high, category, decimals. Bez parametrů, bez auditu a datové souhlasové brány. Výchozí meze jsou [předvyplnění formuláře](../medicina/laboratorni-meze.md), ne serverová kontrola hodnot. Volá LabsApiClient.catalog.

<a id="api-4e8cee643238df99"></a>

### GET /results

200: seznam všech vlastních výsledků, taken_at sestupně a potom ID sestupně. Volitelný query test_code má nejvýše 50 znaků a neprázdný řetězec filtruje přesnou shodu. Bez stránky a limitu. Audit labs.read obsahuje počet a filtr. Vrácený výsledek má ID, kód, value, unit, meze, taken_at, source, note, created_at a updated_at; user_id se neposílá. Volá listResults.

<a id="api-feab524f638b37aa"></a>

### POST /results

201: nová hodnota. JSON vyžaduje test_code (1–50 znaků), value (konečné float), unit (1–30 znaků) a taken_at (čas s pásmem). Volitelné ref_low/ref_high, note do 500 znaků, source manual nebo doc s výchozím manual. Neznámý kód se přijme. Bez automatického doplnění katalogových mezí, kontroly kladnosti, shody jednotek, pořadí mezí či kalendářního rozsahu. Vloží řádek, audituje, commitne a obnoví. Opakovaný POST vytváří další řádek. Volá createResult.

<a id="api-1f2962212c299bdd"></a>

### PATCH /results/{result_id}

200: upravený vlastní řádek. Všechna pole vstupu jsou nepovinná; vynechání zachová uložený obsah. Null vymaže meze nebo poznámku. Null pro test_code/value/unit/taken_at/source projde modelem, ale poruší povinný DB sloupec a handler nemá vlastní mapování této chyby (FIND-D3-200). Prázdné tělo přesto změní updated_at a audituje. API dovoluje změnu kódu, mobilní editace ji nenabízí. Volá updateResult.

<a id="api-2e029ac77625dec6"></a>

### DELETE /results/{result_id}

204: fyzické odstranění vlastního výsledku. Jeho dokumentům se vazba linked_lab_id nastaví na null; obsah dokumentů zůstane. Audit labs.write. Opakování dokončeného smazání má 404 lab_result_not_found. Volá deleteResult.

## Dokumenty

<a id="api-ff6c617830da6efd"></a>

### POST /documents

201: metadata nahraného souboru. multipart obsahuje povinné file a volitelné kind (lab_report/discharge/imaging/other, výchozí other), taken_at jako datum YYYY-MM-DD a linked_lab_id. Propojený výsledek musí patřit aktuálnímu uživateli. Nejvýše 15 MiB; povolené formáty a pořadí kontrol podrobně uvádí [technická kapitola](../technika/laboratore-a-dokumenty.md).

Chyby handleru: 422 invalid_kind:…; 404 lab_result_not_found; 413 file_too_large; 415 unsupported_file_type, empty_file, invalid_file_content nebo file_type_mismatch. Šifrovaný soubor vznikne před DB metadaty. Při chybě v bloku flush/audit/commit se provede rollback a pokus o úklid souboru; chyba refresh až po commitu zachová uložená data. Opakování není idempotentní. Volá uploadDocument; současný mobilní formulář předává obrázek, druh a případně datum, ale linked_lab_id nepředává.

<a id="api-395b0d8ca5eed6e5"></a>

### GET /documents

200: všechna vlastní metadata podle uploaded_at a ID sestupně, bez stránkování. Odpověď obsahuje id, kind, original_name, content_type, size_bytes, taken_at, linked_lab_id a uploaded_at. Neobsahuje file_ref ani bajty. Dostupnost fyzického souboru nekontroluje. Audituje labs.read s počtem. Volá listDocuments.

<a id="api-f93cd1803da1028c"></a>

### GET /documents/{document_id}/download

200: bajty souboru, MIME znovu určené signaturou (fallback application/octet-stream), Content-Disposition attachment s ASCII i UTF-8 názvem a X-Content-Type-Options: nosniff. 404 document_not_found při cizím/chybějícím řádku; 404 document_file_missing při nepřítomném souboru. Další souborové/dešifrovací chyby nejsou takto mapované. Audit proběhne před návratem odpovědi. Přechodný dešifrovací fallback může vrátit původní šifrované bajty; 200 samo nepotvrzuje čitelnost dokumentu. Volá downloadDocument a mobil následně systémové sdílení.

<a id="api-47c1ee2f206de06b"></a>

### DELETE /documents/{document_id}

204: nejprve odstranění souboru, potom DB řádku s auditem a commitem. Chyba souborové operace vrací 503 document_delete_failed_retry a zachová řádek. Chybějící soubor neblokuje odstranění metadat. Selhání pozdější DB transakce však může zanechat řádek bez souboru. Po již dokončeném smazání je 404 document_not_found. Volá deleteDocument.

## Doložení a klienti

Původní zdroje: backend/routers/labs.py a utils/lab_catalog.py, mobile/lib/data/remote/labs_api_client.dart a data/repositories/labs_repository.dart. [89 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-laboratore) prověřilo validaci, vlastníka, pořadí, opakování, limity, hlavičky, cizí klíč a částečné chyby nad původními funkcemi a ORM v RAM SQLite. Úložiště a audit byly nahrazené. Nejde o HTTP, telefonní, klinickou ani provozní přejímku.

Mobilní formulář při editaci znovu odesílá také hodnotu a meze předvyplněné na dvě desetinná místa (FIND-D3-201). Klient samotný zaokrouhlení nepřidává. [Mobilní reference](../reference/mobile/laboratore-obrazovka.md) a [63 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-laboratore-dart) vymezují skutečně vykonané části.
