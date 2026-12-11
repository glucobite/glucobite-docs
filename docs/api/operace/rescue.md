# API evidence léčby hypoglykémie

[Přehled API](../README.md) · [Technický popis](../../technika/lecba-hypo-server.md) · [Uživatelský postup](../../uzivatel/lecba-hypo.md) · [Reference](../../reference/backend/lecba-hypo.md)

Všech sedm operací používá přihlášeného uživatele z get_current_user a serverovou databázovou dependency. Účet se nepřebírá z těla. Neplatné přihlášení řeší společná autentizace; při tvorbě dokumentace se znovu nespouštěla. Neplatná struktura, meze či délky vstupu mají standardní validační odpověď 422. Nepředané a null mají význam popsaný níže, nikoli jednotné pravidlo pro všechny operace.

<a id="api-6116a8df834ec881"></a>
## GET /api/v1/rescue/items

Bez vlastního těla nebo query. Vrací 200 [RescueItemsResponse](../schema/RescueItemsResponse.md): aktivní vlastní položky seřazené sort_order/item_key a sedm předvyplněných návrhů. Prázdný osobní katalog je úspěch. Návrhy se neukládají a jejich grams_verified je False. Smazané položky se v items neobjeví.

<a id="api-2913b6fb1e552614"></a>
## PUT /api/v1/rescue/items

Povinné tělo [RescueItemsPut](../schema/RescueItemsPut.md), nejvýše 50 [RescueItemIn](../schema/RescueItemIn.md). Vrací 200 pole [RescueItemResponse](../schema/RescueItemResponse.md) dotčených položek, nikoli celý katalog. Příklad jednoho ověřeného syntetického výrobku:

    {"items":[{"item_key":"tableta-a","name":"Vlastní tableta","unit_label":"tableta","grams_per_unit":4,"grams_verified":true,"carb_type":"glucose","is_default":true}]}

Položka se podle klíče založí, přepíše nebo obnoví ze smazané. Vynechané řádky zůstávají. Vynechaná pole dodané položky se naproti tomu doplní defaulty modelu. Poslední klíč s is_default=true vyhrává a ostatní defaulty zhasnou; bez takového klíče se zhasnou jen dotčené položky. Duplicitní klíč v těle není konflikt: poslední hodnoty vyhrají a odpověď může opakovat stejný výsledný objekt. {"items":[]} vrátí [] bez DB zápisu. Nejde o záruku jediné výchozí položky při skutečném souběhu více požadavků.

<a id="api-199aaaea0e656b20"></a>
## DELETE /api/v1/rescue/items/{item_key}

Klíč v cestě má 1–64 znaků. Bez těla. Vlastní existující položku označí smazanou a zruší její default; odpověď 204 bez těla. Chybějící, cizí i již smazaný klíč také vrací 204 bez zápisu. Staré události nemění. Znovu ji může obnovit PUT a opožděný záznam léčby ji stále může použít jako podklad gramáže.

<a id="api-b14e3ee886090247"></a>
## POST /api/v1/rescue/log

Povinné JSON tělo [RescueLogRequest](../schema/RescueLogRequest.md); všechna jeho pole lze vynechat. {} uloží čas nyní a neznámé množství. Vrací 200 [RescueResponse](../schema/RescueResponse.md), ne 201. Například:

    {"timestamp":"2026-10-17T12:00:00Z","item_key":"tableta-a","amount":3,"idempotency_key":"synteticky-zaznam-1"}

Gramáž se určí z přímého carbs_grams, jinak katalogu × počtu, jinak kompatibilních jednotek. Neznámý klíč položky nevyvolá 404, pouze neposkytne katalogový podklad. Vlastní smazaná položka se použít může. Nízké CGM se při založení hledá v intervalu −3 h až +30 min.

Klíč opakování je pole těla, nikoli hlavička. Po Trim se uzná 1–100 znaků; prázdný, dlouhý a ne-string se ignoruje. Stejný platný klíč u stejného účtu vrátí současný existující záznam s idempotent_replay=true i při rozdílném novém těle. Nevrací 409 kvůli jinému množství. Může vrátit is_deleted=true a smazání neobnovuje. Bez platného klíče může každý POST vytvořit nový řádek. SAVEPOINT větev zachytí IntegrityError a vrací nalezenou existující identitu; při nenalezení původní chybu propustí.

<a id="api-1af54551cf44c5e7"></a>
## GET /api/v1/rescue/list

Vrací 200 pole [RescueListItem](../schema/RescueListItem.md), pouze aktivní vlastní záznamy. Query:

| Parametr | Typ a výchozí stav | Význam |
|---|---|---|
| start_date | Volitelné ISO datetime | Timestamp záznamu musí být ≥ této hodnotě. |
| end_date | Volitelné ISO datetime | Timestamp musí být ≤ této hodnotě. Pokud chybí, přidá se dolní mez nyní minus 30 dní. |
| limit | Integer 1–5000, výchozí 1000 | Nejvýše tolik řádků; nejnovější první. |

| Zadané meze | Skutečný interval |
|---|---|
| žádné | Od nyní −30 dní, bez horní hranice. |
| pouze start_date | Od pozdější z hodnot start_date a nyní −30 dní, bez horní hranice. |
| pouze end_date | Veškerá dostupná historie do end_date včetně. |
| obě | Od start_date do end_date včetně. |

Pro starší historii musí klient poslat i end_date. Obrácený interval nemá zvláštní vlastní chybu a dotaz vrátí prázdnou množinu. Budoucí záznamy nejsou bez end_date vyloučeny. Seznam nemá cursor ani stabilní druhý řadicí klíč při stejném timestamp. Smazané řádky se přenášejí přes synchronizační feed, nikoli tento seznam. Query je deklarováno datetime; na rozdíl od timestamp v těle se zde nepoužívá Pydantic AwareDatetime.

<a id="api-8b90560b1253673d"></a>
## PATCH /api/v1/rescue/{rescue_id}

Číselné ID vlastní aktivní události a povinné tělo [RescueUpdateRequest](../schema/RescueUpdateRequest.md). Vrací 200 [RescueResponse](../schema/RescueResponse.md). Cizí, chybějící nebo smazané ID vrací 404 s detail Rescue event not found. Všechna null se ignorují; pole jimi nelze vymazat. Prázdná poznámka se uloží. {} přesto aktualizuje updated_at, commitne a plánuje přepočet.

Samotný timestamp, unit_type nebo note nemění gramy. Non-null amount/item_key/carb_type/carbs_grams nový výpočet spouští. Staré přímé gramy nemají při tomto přepočtu automatickou přednost: klient, který je chce zachovat, je musí znovu výslovně předat. Neúspěšný výpočet je nevynuluje. Změna katalogové položky sama nepřebere nový popisek jednotky, protože dosavadní popisek vstupuje jako explicitní hodnota. Příklad související změny:

    {"item_key":"napoj-b","unit_type":"100 ml","amount":2}

Posun času nepřepočítá hypo_event_id ani paired. Pro návazné úlohy se ale oznámí starý i nový čas. Identitu idempotency_key PATCH nemění.

<a id="api-17437bf9721c7db5"></a>
## DELETE /api/v1/rescue/{rescue_id}

Číselné ID, bez těla. Existující vlastní záznam označí is_deleted=true, aktualizuje čas změny, potvrdí a oznámí přepočet. Odpověď 204 bez těla. Opakovaný DELETE stejného již smazaného řádku je 204 bez nového commitu a bez posunu času. Cizí nebo nikdy neexistující ID má 404 Rescue event not found. Jde o měkké smazání; klíč opakování zůstává a pozdější POST s ním vrátí smazaný stav.

## Ověření a známé meze

91 syntetických kontrol původních definic a SQL nad RAM SQLite doložilo uvedené větve. Nespouštěly se HTTP dependency, produkční server, migrace, souběh PostgreSQL ani zdravotní data. Pole s konečnými čísly odmítají NaN a nekonečno. Katalogový součin však nemá stejný horní limit jako přímo zadané gramy: 500 ×100 dosáhne 50000, nad rozsahem sloupce NUMERIC(5,1). Tento rozpor rozsahů je doložen výpočtem a modelem, nikoli skutečným chybovým zápisem PostgreSQL. Podrobnosti a návaznosti obsahuje [technická příručka](../../technika/lecba-hypo-server.md).
