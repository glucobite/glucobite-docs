# Přímý rescue HTTP klient a jeho cache

[Reference 12 deklarací](../reference/mobile/lecba-hypo-http.md) · [Sdílená cache](mobilni-cache.md) · [Místní evidence léčby](../medicina/lecba-hypo-ukladani.md)

`RescueService` je přímé rozhraní POST `/api/v1/rescue/log`, GET `/api/v1/rescue/list`, PATCH/DELETE `/api/v1/rescue/{id}`. Aktuální nalezený produkční caller je dashboard, který pro feed čte poslední tři dny. Nejde o hlavní místní zápis léčby: dialog má DAO/sync cestu. Cílené hledání mobile/lib nenašlo přímé produkční invocation log/update/delete tohoto wrapperu; stejně pojmenované metody cubitu v deníku jsou jiné deklarace.

POST a PATCH posílají pouze nenull timestamp/unit_type/amount/note. POST navíc vynechá přesně prázdnou note, PATCH prázdnou note pošle; null znamená neodeslat, nikoli explicitní vymazání. Čas se převádí toIso8601String bez toUtc; chybějící čas klient sám nedosadí now. Množství, typ jednotky, délky, finite a kladnost ID nejsou zde validované. POST loguje celé response.data. Wrapper nemá vlastní timeout, catch, offline frontu, idempotency key ani cache invalidaci po změně.

`RescueResponse` má pouze id, timestamp String, unitType, amount, note, hypoEventId a paired. Nepřenese novější gramáž/source/typ cukru/itemKey/idempotenci/tombstone. Factory má povinné int/String casty, amount num.toDouble a paired defaultfalse. Datum neparsuje a neověřuje klinický kontext. Tato starší podmnožina se nemá popisovat jako celé současné serverové nebo DAO schéma.

## Seznam a hranice cache klíče

List používá statický `AsyncTtlCache.run` s TTL30s a klíčem `rescue:list:bucket(start):bucket(end)`. Skutečná query posílá celé ISO řetězce dodaných hranic, ne jejich bucket verzi. Výsledek vyžaduje seznam map; chyba jednoho řádku odmítne celou odpověď. Neprobíhá per-row fallback nebo stránkování.

Bucket není jednoznačný formát času. Pro null vrací pomlčku, jinak slepí `d.toUtc().year`, původní month/day/hour/minute bez oddělovačů či paddingu. Sekundy se vynechávají záměrně, ale ani rozdílné kalendářní hodnoty nejsou obecně odlišitelné: pro UTC2026-01-11 01:01 a UTC2026-11-01 01:01 vychází stejná konkatenace `202611111`. Jde o odvození z formátu, nikoli vykonaný případ nebo prokázaný produkční incident. Smísení UTCroku a ostatních původních polí je další mez kolem hranice roku. Pokud se dvě odlišná období pod stejným klíčem požádají v platném cache okně, mohou sdílet první výsledek místo druhého requestu. Tato podmíněná mez identity cache je zachycena jako `FIND-D3-754`; nebyla vykonána jako nový případ.

Cache izoluje nové reuse podle generace v jednom isolate a TTL měří od začátku fetch. Neobsahuje identitu Dio nebo serveru; nová ad-hoc instance wrapperu cache nevyprázdní. Při expiraci může začít nový request vedle dosud běžícího starého. Generační kontrola run při dalším volání nezruší původního čekatele ani neruší fyzický HTTP request. Již přijatá cache dokumentace tento rozdíl popisuje; její 9 významů a historické důkazy se tímto blokem nemění.

Dashboard po await testuje mounted, ale tento caller sám nemá nový generační guard. Místní změna se nemusí v serverovém feedu projevit před potvrzením sync; navíc přímé CRUD helpery neinvalidují 30s cache. Tvrzení o absolutně okamžitém aktuálním nebo univerzálně účetně izolovaném feedu by tedy překračovalo tento zdrojový důkaz.

## Stav ověření

Vlastník oblasti:mobil a evidence léčby. Celý vlastní modul a všechny jeho individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Nevykonávala se aplikace,Flutter test,prefs,SQL,HTTP ani zařízení. Popis souběhu je podmíněný rozbor kódu,nikoli potvrzený provozní incident nebo klinické schválení.
