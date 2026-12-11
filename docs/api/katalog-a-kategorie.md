# Katalog jídel a kategorie: rozhraní a chování

[API](README.md) · [Uživatelský katalog](../uzivatel/potraviny-a-katalog.md) · [Technický tok](../technika/katalog-a-kategorie.md) · [Význam statistik](../medicina/statistiky-katalogu.md)

Katalog uchovává opakovaně použitelnou definici jídla: název, referenční porci, známé živiny a případnou kategorii. Záznam snědeného jídla je jiná entita a používá vlastní rozhraní. Všechny následující operace vyžadují přihlášeného uživatele; jeho identita určuje vlastnictví dat. Cizí a chybějící položka se při běžném čtení nerozlišují. Popis vychází z úplného čtení obou routerů, služeb a repositories ve snímku 9. října 2026 a z přezkoumaného rozdílu U5-1 z 11. října. [U5-1](../technika/zmeny-u5-katalog.md) je doložený zdrojový stav; jeho nasazení dosud doložené není.

## Společný kontrakt

Běžné seznamy vracejí aktivní položky. Smazání nastavuje příznak neaktivity a nemaže historické záznamy jídel. Obnovení jídla je výslovná úprava s hodnotou is_active=true; nepřichází automaticky při konfliktu klíče. Kategorie mají vlastní pravidla pro neaktivní řádky.

Pydantic validuje vstup před handlerem; neplatný tvar obvykle končí 422. Vlastní HTTP výjimky následně zpracuje společný handler aplikace: detail s textovým klíčem error rozbalí, ostatní detail vloží pod error a přidá status_code. Popis služby proto není automaticky přesným tvarem odpovědi na drátu. Pro konflikt založení jídla je důležité číst vnořený objekt s id a is_active; mobil podporuje současný i starší tvar. Ověření níže nedokládá kompletní průchod HTTP middlewarem.

Vyhledávání a import používají odlišnou identitu. Vyhledávání normalizuje diakritiku a hledá část názvu či aliasu. Import porovnává normalizované názvy bez ohledu na velikost písmen, ale s diakritikou. Interní key je samostatný identifikátor, unikátní i mezi smazanými položkami téhož uživatele.

## Volající v telefonu

Synchronizační služba zakládá místní položky, odesílá jejich změny a smazání a stahuje katalog po 100 položkách. Při konfliktu se smazaným serverovým jídlem odloží rozhodnutí do uživatelské čekárny. Kategorie zde pouze stahuje; při odeslání jídla převádí místní ID kategorie na serverové. Nejednoznačná kategorie se při úpravě neposílá jako odhad.

Stránka katalogu čte statistiky zvlášť. Neznámá úspěšnost zůstává odlišná od nuly; chyba tohoto doplňkového čtení se loguje. Import a export obsluhuje MealCatalogApiClient. Pro import sám kontroluje velikost UTF-8 těla a opakuje parametr fill_empty pro jednotlivé indexy. Náhled i zápis jsou požadavky na stejnou operaci. Klient exportu ověří značku formátu a vrátí formátovaný JSON; nedokládá tím platnost všech položek pro nový import.

DelayedAbsorptionApiClient načítá nebo ukládá deklaraci druhého vzestupu přímo na serveru. GET může předat snědené množství a časové limity; PUT žádný kontext porce neposílá. Připomínka druhého vzestupu používá GET s množstvím po změně porce. Úplný seznam současných i budoucích klientů není odvozován z pouhé existence operace.

Fotografie přenáší MealCatalogPhotoSyncService. Nahrání používá multipart s polem file. Odpovědi 404, 413 a 415 ukončují pokus o dané nahrání; jiné chyby nechávají opakování. Při stahování má přednost existující místní fotografie a místní fronta změn. Tyto principy vycházejí z přečtených volajících metod; skutečný přenos nebyl proveden.

## Jednotlivé operace


<a id="api-06dfee5a5126907f"></a>
### GET /api/v1/meal-categories/

GET /api/v1/meal-categories/ načte vlastní aktivní kategorie a každou převede na MealCategoryRead.

Vrací 200 seznam; služba může u starého prázdného účtu líně vytvořit výchozí kategorie. Bez autentizace 401.

Pro katalogový filtr a formulář; nejde vždy o čistě čtecí databázový průchod.

Úplný registrovaný tvar požadavku a odpovědí: [API-06dfee5a5126907f](operace/meal_categories.md#api-06dfee5a5126907f).

<a id="api-2968dac43b003fe4"></a>
### POST /api/v1/meal-categories/

POST vytvoří kategorii z MealCategoryCreate pro current_user.id a vrátí 201model.

Aktivní duplicita 409, neaktivní duplicita 409s cestou obnovy; vstupní 422. Commit dělá služba.

Nezakládá jídlo; jméno je unikátní po normalizaci v účtu.

Úplný registrovaný tvar požadavku a odpovědí: [API-2968dac43b003fe4](operace/meal_categories.md#api-2968dac43b003fe4).

<a id="api-f990986153289f8e"></a>
### PUT /api/v1/meal-categories/{category_id}

PUT/{category_id} předá model a identitu účtu službě, vrátí 200.

404cizí/chybějící,409jiné stejné jméno,422model. Vlastní neaktivní kategorii lze obnovit.

null je ve službě pro tato pole ignorováno; není obecnou instrukcí k vymazání.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| category_id | path | ano | {"type":"integer","title":"Category Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-f990986153289f8e](operace/meal_categories.md#api-f990986153289f8e).

<a id="api-b487bed4422a5f49"></a>
### DELETE /api/v1/meal-categories/{category_id}

DELETE/{category_id} zneaktivní vlastní kategorii a vrátí 204 bez těla.

Jídla ani jejich historické snímky nemaže.404chybějící/cizí; již neaktivní lze opakovaně zneaktivnit.

Mazání organizace katalogu, nikoli zdravotní historie.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| category_id | path | ano | {"type":"integer","title":"Category Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-b487bed4422a5f49](operace/meal_categories.md#api-b487bed4422a5f49).

<a id="api-886812bce2c09b42"></a>
### GET /api/v1/meals/favorites

GET/favorites vrátí vlastní aktivní oblíbená jídla jako seznam MealRead.

200 může být prázdný; seznam není stránkovaný. Neoznačuje nic jako oblíbené.

Rychlý výběr podle příznaku, seřazený jménem.

Úplný registrovaný tvar požadavku a odpovědí: [API-886812bce2c09b42](operace/meals.md#api-886812bce2c09b42).

<a id="api-d4d12288fad25b6c"></a>
### GET /api/v1/meals/recent

GET/recent vrátí nejvýše 8nedávno použitých aktivních katalogových jídel z30dní.

Události bez meal_id a neaktivní katalogové položky nejsou výsledkem; detail výběru v repository.

Rychlý výběr odvozený z podání.

Úplný registrovaný tvar požadavku a odpovědí: [API-d4d12288fad25b6c](operace/meals.md#api-d4d12288fad25b6c).

<a id="api-03b444de55abdbb6"></a>
### GET /api/v1/meals/stats

GET/stats načte aktivní vlastní jídla a agreguje jejich protokoly: total, successful, evaluated, successful_evaluated a max created_at. Prázdný katalog vrací[]bez dalších 3 dotazů.

success_rate=round(successful_evaluated/evaluated,3), bez hodnoceníNone. avg_midi je průměr prvních bolusamount z úspěšných nesdílených protokolů při≥3 vzorcích, zaokrouhlený 1 desetinným místem; confidence low<3,medium 3–4,high≥5. Neprovádí zde runtime škálování porce, nejnovější-protokol filtr ani odlehlost.

Příznak druhého vzestupu je z protokolů a vlastní deklarace, která má přednost včetněfalse; true+detekce→both. last_eaten je datum vytvoření protokolu. Výklad těchto rozdílů patří ke statistikám katalogu, nikoli do záměny za aktivní doporučení dávky.

Úplný registrovaný tvar požadavku a odpovědí: [API-03b444de55abdbb6](operace/meals.md#api-03b444de55abdbb6).

<a id="api-1b3316bc98bbb2bd"></a>
### GET /api/v1/meals/search

GET/search vyžaduje q s min_length2, nechá službu oříznout a normalizovat text a vrátí seznam MealRead.

HTTP příliš krátký vstup může dostat 422 již od Query; po trim kratší→400. Výsledek používá jméno/alias a vlastní aktivní položky.

Bez stránkování; aktuální limit 20a pořadí dle repository.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| q | query | ano | {"type":"string","minLength":2,"description":"Hledaný výraz (min 2 znaky)","title":"Q"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-1b3316bc98bbb2bd](operace/meals.md#api-1b3316bc98bbb2bd).

<a id="api-28fcba095228b942"></a>
### POST /api/v1/meals/import

POST/import: nejprve účetní limit 10požadavků/600s, potom nejvýše 500parametrů fill_empty, bajtový limit, UTF-8/JSON, obálka a služba po položkách. dry_run má výchozí false. U5-1 přidává query source=import/ai s výchozím import; týká se pouze nových položek a nepřidává pole do obálky v1.

fill_empty jsou indexy od 0, opakované/hodnoty mimo seznam samy nepřidávají položky. Zpracování těla zde nevyžaduje konkrétní Content-Type. Neplatné JSON/UTF-8/rekurze či obálka 422, bajty 413, četnost 429;200 nese i dílčí odmítnutí.

Statická cesta registrována před/{meal_id}. Ověření náhledu není serverem vyžadovaný předchozí token; vlastní klient může volat skutečný import přímo.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| dry_run | query | ne | {"type":"boolean","description":"Jen vyhodnotit, nic nezapsat.","default":false,"title":"Dry Run"} |
| source | query | ne | import nebo ai, výchozí import; U5-1. |
| fill_empty | query | ne | {"type":"array","items":{"type":"integer"},"description":"Indexy položek (od 0), u kterých se u duplicity doplní jen prázdná pole.","default":[],"title":"Fill Empty"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-28fcba095228b942](operace/meals.md#api-28fcba095228b942).

<a id="api-0cdffed7516be952"></a>
### GET /api/v1/meals/export

GET/export načte všechna aktivní vlastní jídla a předá je build_export.

200formátv1; bez fotografií a interních identit, bez vlastní limitace500položek/1MiB. Historické hodnoty zachová i při nesplnění současného importu.

Samostatný přenos katalogových údajů, nikoli záloha celého účtu.

Úplný registrovaný tvar požadavku a odpovědí: [API-0cdffed7516be952](operace/meals.md#api-0cdffed7516be952).

<a id="api-452d5f0890c72aa9"></a>
### GET /api/v1/meals/

GET/ přijímá page≥1, page_size1–100s výchozí 20, volitelné kladné category_id a is_favorite.

Načte vlastní aktivní položky, převede na MealRead a sestaví PaginatedResponse s total/page/page_size. Polefalse je platný filtr, nikoli vynechání.

Běžný seznam katalogu; není změnový feed neaktivních záznamů.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| page | query | ne | {"type":"integer","minimum":1,"default":1,"title":"Page"} |
| page_size | query | ne | {"type":"integer","maximum":100,"minimum":1,"default":20,"title":"Page Size"} |
| category_id | query | ne | {"anyOf":[{"type":"integer","exclusiveMinimum":0},{"type":"null"}],"title":"Category Id"} |
| is_favorite | query | ne | {"anyOf":[{"type":"boolean"},{"type":"null"}],"title":"Is Favorite"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-452d5f0890c72aa9](operace/meals.md#api-452d5f0890c72aa9).

<a id="api-248b0cc1853eff9e"></a>
### POST /api/v1/meals/

POST/ převezme MealCreate a vrátí 201MealRead služby.

409 duplicitní vlastní key včetně neaktivních; osobní limit nebo schema 422. Stejné jméno s jiným klíčem nemusí být odmítnuto.

Vznik katalogové předlohy; nezapisuje snědení.

Úplný registrovaný tvar požadavku a odpovědí: [API-248b0cc1853eff9e](operace/meals.md#api-248b0cc1853eff9e).

<a id="api-f56149904e8e335e"></a>
### GET /api/v1/meals/{meal_id}

GET/{meal_id} vrátí 200 vlastní aktivní katalogovou položku.

404 je společné pro cizí, chybějící a neaktivní; HTTP vrstva sama nevysvětluje možnost obnovy.

Detail katalogu, oddělený od detailu meal_event.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-f56149904e8e335e](operace/meals.md#api-f56149904e8e335e).

<a id="api-acd0a9cfb0aeff49"></a>
### PUT /api/v1/meals/{meal_id}

PUT/{meal_id} předá MealUpdate a vrátí 200MealRead.

Obnovuje při is_active=true; ostatní změny neaktivního jídla 404. Nulové/nevložené nutriční pole mají různé účinky podle služby.

Key a aliases tento model neupravuje. Nové source dovoluje pouze manual nebo null; manual potvrzuje jen dosavadní AI původ vlastní položky. Příprava auditu a změny proběhne před službou a sdílí její commit. Samotné tělo {"source":"manual"} nevyžaduje změnu maker; [význam U5-1](../technika/zmeny-u5-katalog.md).

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-acd0a9cfb0aeff49](operace/meals.md#api-acd0a9cfb0aeff49).

<a id="api-2255a8c1cf49dd8a"></a>
### DELETE /api/v1/meals/{meal_id}

DELETE/{meal_id} použije soft-delete služby a vrátí 204.

Historie podání zůstává. Neaktivní položka při opakování 404; nejde o obecné idempotentní hard-delete rozhraní.

Obnova přesPUTis_active=true, původní klíč se neuvolňuje.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-2255a8c1cf49dd8a](operace/meals.md#api-2255a8c1cf49dd8a).

<a id="api-f88a5b21d0eea36d"></a>
### POST /api/v1/meals/{meal_id}/photo

POST/{meal_id}/photo: nejprve flag a vlastnictví aktivního jídla, pak omezené čtení 10MiB+1B, neprázdnost a JPEG/PNG/WebP magic.

Velikost 413, prázdný/špatný typ 415. Uložení přes asyncio.to_thread; InvalidPhotoError 415, jiné chyby úložiště 503. Teprve pak set_photo_path a commit, jeho pozdější chyba už nemá tento storagecatch.

Klientský název neurčuje cestu. Soubor/DB nejsou atomické; skutečné dekódování, šifrování a disk řeší storage_service.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-f88a5b21d0eea36d](operace/meals.md#api-f88a5b21d0eea36d).

<a id="api-8e6105f286a30de6"></a>
### GET /api/v1/meals/{meal_id}/photo

GET/{meal_id}/photo po flagu a vlastnictví vyžaduje photo_path a existující soubor odvozený z user_id/meal_id.

Chybějící vazba či soubor 404; čtení/dešifrování běží v threadu, vrací image/webp. Ostatní výjimky této cesty nejsou lokálně mapované na 503.

Nečte libovolnou klientskou cestu ani neposkytuje veřejné ID obrázku bez autentizace.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-8e6105f286a30de6](operace/meals.md#api-8e6105f286a30de6).

<a id="api-8d2335e8ae3c3499"></a>
### DELETE /api/v1/meals/{meal_id}/photo

DELETE/{meal_id}/photo ověří flag a vlastnictví, odstraní soubor v threadu, potom nastaví photo_path=None.

Vlastní aktivní jídlo bez fotografie je také 204. Výjimka úložiště nebo následné DB změny se zde nezachytává. Jídlo zůstává.

Na rozdíl od DELETE jídla jde o odstranění média; dvě vrstvy nejsou společná atomická transakce.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-8d2335e8ae3c3499](operace/meals.md#api-8d2335e8ae3c3499).

<a id="api-5f6a0bf9ec3e6433"></a>
### GET /api/v1/meals/{meal_id}/delayed-absorption

GET/{meal_id}/delayed-absorption po vlastnictví spočte případný kontext portions>0a≤2000 a vyžádá plnou detekci/sladění.

Samostatně zkusí TDD; chyba→None, pak pridej_tdd40 doplní informaci o druhé dávce nad 40%TDD. Výjimky samotné detekce zde nejsou potlačeny.

Vrací měření, deklaraci, původ a vysvětlení dostupných dat; není příkazem k podání.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |
| portions | query | ne | {"anyOf":[{"type":"number","maximum":2000,"exclusiveMinimum":0},{"type":"null"}],"description":"Snědené množství v katalogové jednotce jídla.","title":"Portions"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-5f6a0bf9ec3e6433](operace/meals.md#api-5f6a0bf9ec3e6433).

<a id="api-67c845b7f2f83dc7"></a>
### PUT /api/v1/meals/{meal_id}/delayed-absorption

PUT stejné cesty po vlastnictví řešíNoneodvoláním celé deklarace ireviewstopy a novou detekcí; jinak načte zvlášť měření, připraví deklarovaný čas a původ.

True se stejným naměřeným časem uloží source=detected, ostatní deklarované. acknowledge uloží review_key a čas; bez něj reviewmaže. Commit před vrácením reconcile; odvolání může mít následnou chybu detekce už po uloženém zrušení.

PUT nepřebírá portions a neprochází GETdoplněnímTDD40. Výstupy GET/PUTproto nemají totožný kontext škálování a volitelných informací.

Parametry podle registrovaného kontraktu:

| Parametr | Umístění | Povinný | Typ a meze |
|---|---|---|---|
| meal_id | path | ano | {"type":"integer","title":"Meal Id"} |

Úplný registrovaný tvar požadavku a odpovědí: [API-67c845b7f2f83dc7](operace/meals.md#api-67c845b7f2f83dc7).

## Hranice zpracování a ověření

Import má dvě úrovně výsledku: chyba obálky odmítne celý požadavek, ale výsledek jednotlivé položky může být rejected při HTTP 200. Soubor se nepovažuje za přijatý jen podle úspěšného HTTP kódu. Server nevyžaduje potvrzovací token z předchozího náhledu; před zápisem se současný stav posuzuje znovu.

Fotografie kombinují souborové a databázové operace, které nejsou jednou společnou transakcí. Uložení souboru může uspět před selháním zápisu photo_path. Smazání katalogové položky samo fotografii fyzicky nemaže. U deklarace druhého vzestupu může commit předcházet následné detekci potřebné pro odpověď: chyba odpovědi proto sama neprokazuje, že změna nebyla uložena.

Vlastní symboly a přesné podpisy: [handlery](../reference/backend/katalog-routery.md), [služby](../reference/backend/katalog-sluzby.md), [dotazy](../reference/backend/katalog-uloziste.md), [formát](../reference/backend/katalog-format.md), [importní orchestrace](../reference/backend/katalog-import.md). Doložené provedené kontroly a jejich náhradní závislosti zůstávají v pracovních výsledcích. Klinická vhodnost ani skutečný import do účtu nebyly těmito kontrolami posuzovány.

[Mobilní klient pozdního vzestupu](../technika/pozdni-vzestup-mobilni-kontrakt.md) popisuje přesný přenos porce, null deklarace, timeouty a význam chybějících polí odpovědi.
