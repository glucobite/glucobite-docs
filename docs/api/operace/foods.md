# API — foods

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-d0b14e36b350e8d0"></a>
## GET /api/v1/foods/barcode/{barcode}

ID API-d0b14e36b350e8d0. [Úplný aktuální kontrakt](../potraviny-sken.md) odlišuje 200nález,404nenalezení a dvě 503: vlastní limit off_rate_limited nebo nedostupnost OFF off_unavailable. U druhé 503 metrika proběhne; u první ne. Bez přihlášení uživatele, DB závislost a string kód.32kontrol původního routeru a společného HTTP handleru; lookup sítě/DB v tomto běhu nahrazen.

<a id="api-8d7631ebb2df4343"></a>
## GET /api/v1/foods/search

ID API-8d7631ebb2df4343. [Úplný kontrakt hledání](../potraviny-hledani.md): q2..100,limit 1..50default20, bezuserauth. Místní výsledky → českéOFF → podmíněně světovéOFF; při total<3 doplněkUSDA. Results může poUSDA přesáhnoutlimit; total se nemusí rovnat délce. Metrika počítá finální seznam. Význam zdrojů, chyb a částečných odpovědí je v kontraktu.

<a id="api-f163c5b5db3c16ad"></a>
## GET /api/v1/foods/ops/not-found

ID API-f163c5b5db3c16ad. [Úplný provozní kontrakt](../potraviny-nenalezeno.md) uvádí klíč, top, odpověď, chyby i hranice agregace. Ověřen skutečný handler přes ASGI se syntetickým nastavením; bez provozních dat.

Top=50, rozsah 1..500. X-API-Key musí odpovídat nenulovému STATUS_API_KEY. Není to přihlášení správce dohledu.200 vrací agregát,401 neplatný/chybějící klíč,422 neplatné query. Prázdný agregát s200 sám nepotvrzuje bezchybnou perzistenci.

<a id="api-73005faadc16c355"></a>
## GET /api/v1/foods/{food_id}

ID API-73005faadc16c355. IntID bezkladnémeze;200modelspříznaky,404nenalezeno,422vadnýtyp. BezTTLobnovy a bezmetrikyskenu; používá uložený řádek afood_to_dict. [Úplný kontrakt a souvislosti](../potraviny-hledani.md).

<a id="api-39ae61180bd78103"></a>
## POST /api/v1/foods/seed

ID API-39ae61180bd78103. POST vyžaduje require_admin; beztěla předáDB do run_seed a vrátístatistiku. Skutečný importer určuje zápisy a opakovatelnost; zdejšíověření používá nosič a nic neimportovalo. [Úplný kontrakt a souvislosti](../potraviny-hledani.md).

Současné hledání při HTTP 200 přidá source_unavailable=true a reason=off_unavailable pro hlavní výpadek OFF, nebo reason=off_rate_limited pro vlastní omezovač. Zachová dílčí výsledky. Chyba světového doplňku po úspěšném českém OFF nadále nemusí příznak vytvořit. [Přesná sémantika](../potraviny-hledani.md#nedostupnost-zdroje-a-dilci-vysledek).
