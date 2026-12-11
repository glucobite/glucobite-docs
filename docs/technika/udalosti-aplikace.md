# Události používání aplikace

[Technická příručka](README.md) · [API událostí](../api/operace/app_events.md) · [Souhlasy serveru](souhlasy-server.md) · [Diagnostické chyby](diagnostika-mobil.md) · [Synchronizace](synchronizace.md)

AppEventLogger ukládá doplňkové události o tom, co aplikace nabídla a jaký úkon člověk provedl. Vzniká například záznam zobrazeného návrhu dávky, potvrzení, zadání jídla nebo diskrétní změny nastavení. Nejde o zdroj všech událostí Androidu, automatický záznam každé obrazovky ani náhradu typovaných tabulek dávek a jídel.

Tato data se od technické telemetrie app-errors liší účelem, obsahem, souhlasem i přenosem. Payload může obsahovat glykémii, IOB nebo návrh dávky. Logger ani serverová služba zde neaplikují diagnostický allowlist a klinickou redakci. Označení „log“ proto není důvodem považovat obsah za anonymní technickou zprávu.

Vlastník: mobilní datová vrstva a analytika péče. Stav:46nových karet osmi souborů,37serverových a30mobilních izolovaných kontrol. Serverový výběr se provedl skutečným SQL nad SQLite pouze v paměti; PostgreSQL bulk příkaz byl zkompilován, nikoli spuštěn. Mobilní DAO a síť měly paměťové náhrady. Lokální tabulka a migrace 0049 jsou zde ověřeny staticky. [Evidence vydání](../zmeny/vydani.md) určuje snímek; kontrola tří vybraných sync metod neznamená uzavření celého právě měněného SyncService.

## Kde události vznikají

| Volající | Doložené události a význam |
|---|---|
| Kalkulačka dávky | Zobrazení a potvrzení návrhu, volba glukometru, konflikt a staré CGM, neodeslané dávky/IOB a návrh korekce. |
| Repository jídel | meal_logged po místním uložení jídla a jeho synchronizačního požadavku. |
| Nastavení | settings_changed z vybraných diskrétních setterů; kód záměrně nepoužívá tento helper pro každý posun slideru. |

Bolus_suggestion_shown předává ID návrhu/jídla, porce, suggested_dose, CGM, IOB, trend a příznak glukometru. Potvrzení předává suggested_dose, actual_dose, override_delta a overridden. Dávkové hodnoty mají význam a jednotky původní [kalkulačky](../api/kalkulacka.md); tato obecná tabulka jednotky sama neukládá ani nevaliduje. Meal_logged nese identifikaci jídla, velikost a jednotku porce, příznak přítomné poznámky a čas jídla, nikoli text poznámky. Settings_changed nese key/value.

Logger je registrován jako singleton v hlavním isolátu a volající ověřují dostupnost DI registrace. Lokální logování je typicky unawaited a vlastní log metoda zachytí chybu serializace či zápisu. Chyba logu se tedy nemá stát chybou potvrzení samotného uživatelského úkonu; opačně úspěšný úkon nedokládá, že doplňkový log vznikl.

## Místní fronta a účet

Každý log vytvoří UUID idempotence, event_ts v UTC a dva místní časy vytvoření/aktualizace. Payload je null nebo JSON text. Výchozí sync_status je pending. Tabulka app_event_logs nemá vlastní user_id ani deklarovanou jedinečnost idempotency_key; izolace účtů závisí na širší správě místní databáze a [změně účtu](../uzivatel/ucet-a-data.md).

LocalId je místní primární klíč. ServerId může zůstat null i u synced, protože dávková odpověď jednotlivá serverová ID nevrací. Nulové serverId tedy nelze samostatně použít jako indikátor čekání. DAO vybírá pouze přesné pending, nejstarší podle eventTs, výchozí maximum 200. Není zde samostatný stav in-flight ani per-row timer opakování.

```mermaid
sequenceDiagram
    participant U as Uživatelský úkon
    participant L as AppEventLogger
    participant D as Místní DB
    participant S as Synchronizace
    participant A as Server API
    participant R as Serverová repository
    U->>L: log(type,payload)
    L->>D: pending,UUID,časy,JSON
    S->>D: nejvýše200nejstarších pending
    S->>A: events s původními klíči
    A->>A: účet,care_analytics,schéma
    A->>R: zašifrovat payload a INSERT
    R-->>A: nově vložená ID
    A-->>S: 201,accepted,duplicate,rejected
    S->>D: jednotlivě markSynced pro vyřízené
    S->>D: úklid starších synced podle eventTs
```

## Jak mobil vyhodnotí odpověď

Jedno volání _pushAppEvents vybere jednu dávku. Nemá vlastní smyčku přes celou frontu; například 250 čekajících znamená nejvýše 200 odeslaných v tomto kroku a další zůstávají. Další pokus řídí širší synchronizace.

Neprázdný payload se dekóduje JSON parserem. Neplatný text se odešle jako přítomný null, přestože komentář říká „vynech“. Parser přijme také platný seznam nebo skalár; server vyžaduje objekt. Taková neplatná místní položka tedy může odmítnout celé tělo s422 a zůstat pending. Běžný AppEventLogger vytváří mapu; scénář jiného typu se týká neplatného či jinak vytvořeného lokálního řádku.

Při 200/201 se z odpovědi čtou čítače a množina odmítnutých indexů:

1. Jestliže accepted+duplicates odpovídá celé dávce, všechny řádky se postupně označí synced.
2. Pokud počet přijetí, duplicit a různých odmítnutých indexů odpovídá dávce, označí se řádky mimo odmítnuté indexy.
3. Při nesouladu se celá dávka ponechá pending a v logu se zaznamená count mismatch.

Odmítnutí se stavem 201 je zde skutečně ponecháno k dalšímu přenosu. Totéž nelze přenést na ErrorTelemetry: [technické chyby](diagnostika-prijem.md) mají jinou implementaci.

**Doménový ukazatel úspěchu není potvrzení vyřízení všech místních řádků.** I při všech odmítnutých nebo nesouladu čítačů volá tato metoda _domainOk a vrací serverem tvrzené accepted+duplicates. Kontrola na dvou pending řádcích a odpovědi accepted 1/rejected0 ponechala oba pending, ale vrátila 1 a zaznamenala domainOk.

Parser odmítnutých indexů přijímá pouze int a odstraní duplicity, neověřuje však rozsah 0…N−1. Nekonzistentní odpověď s indexem 99 pro dvě položky může projít součtovou podmínkou a neochránit žádnou skutečnou položku. Původní server vytváří indexy podle vstupního seznamu; jde o mez odolnosti klienta proti vadné odpovědi.

Označení řádků není společnou transakcí celé dávky. Když selže druhý místní update, první může už být synced a další zůstane pending. Obecná chyba DAO se v tomto helperu nechytá jako DioException. Opakovaný přenos čekajících chrání původní UUID a serverové omezení vlastníka/klíče. Síťová DioException zaznamená domainFail a vrátí 0.

## Serverové uložení a idempotence

POST vyžaduje přihlášeného uživatele a používá společnou bránu care_analytics. Ta se řídí konfigurací vynucování souhlasů; není to vždy povinná diagnostická brána analytics_diagnostics z app-errors. Server odvozuje user_id z přihlášení. V lokálním loggeru se serverový souhlas neověřuje před zápisem fronty.

Schéma přijímá 1–500položek. Povinné jsou typ1–60znaků, timezone-aware event_ts a klíč 1–64znaků. Payload je volitelný libovolně vnořený objekt, bez pravidel jednotlivých klinických polí. Prázdný typ neprojde, whitespace typ minimální délkou projde. Jediná schema-invalid položka odmítne celé JSON tělo.

Služba nejprve odliší klíče uvnitř dávky: první vyhrává i při jiném payloadu pozdějšího výskytu. Repository zkopíruje řádky a zašifruje každý payload před jediným PostgreSQL INSERT. Konflikt dvojice user_id/idempotency_key provede DO NOTHING, payload existujícího řádku se nepřepisuje. Accepted je počet ID z RETURNING, ostatní se počítají jako duplicity. Commit provádí služba pouze při accepted>0.

Při chybě šifrování se execute nevolá. Při zachycené chybě hromadného zápisu se provede rollback a pending indexy se vrátí jako rejected. Důvod je zde **celé str(exc)**, na rozdíl od pouhé třídy chyby v app-errors; stejný text jde do běžného warning logu. Nelze proto předpokládat, že libovolný důvod odmítnutí je bezpečný pro veřejné sdílení. Chyba rollbacku nebo následného commitu se může šířit místo běžné 201 odpovědi.

## Čtení má omezené stránkování

GET filtruje vlastníka a volitelné event_ts>since, řadí vzestupně pouze event_ts a použije limit. Odpověď má next_cursor, ale route jej vždy nastavuje na null, také při naplněném limitu. Název CursorResponse není důkazem úplné implementované paginace.

Pokud dvě události mají stejný čas a první stránka se zastaví mezi nimi, posun since na poslední viděný čas přeskočí druhou. Bylo to ověřeno skutečným SQL v paměti: řádky1a2 měly stejný čas, řádek 3 pozdější; čtení po jednom přes since vrátilo1a3. Tento endpoint nelze bez dalšího použít jako zaručeně úplný export libovolně velké historie.

Payload se dešifruje až v odděleném odpovědním modelu. ORM řádek se nepřepíše. Chyba dešifrování jedné události může přerušit celý výpis; handler nepřipravuje částečný seznam. Výstup obsahuje idempotency_key, nikoli user_id. Server_time je čas odpovědi, ne klientské události.

## Uchování dat

| Vrstva | Doložené pravidlo |
|---|---|
| Mobil | Po větvi 200/201 se zkusí odstranit synced s eventTs před nyní−14dní. Pending se tím nemažou. Bez dalších takových průchodů nejde o pevný 14denní timer. |
| Server | cleanup_app_event_log používá default 90 dní a created_at<cutoff. Jde o čas vložení na server, nikoli event_ts. Tuto funkci volá společný úklid. |
| Index0049 | Podporuje serverový dotaz přes created_at. Samotná migrace nevykonává retenci ani neprokazuje nasazení. |

Přesná rovnost místní cutoff zůstává. Úspěšná dávka se starými událostmi může být po označení synced hned lokálně odstraněna, protože místní hranice používá eventTs. Na serveru má opožděně doručená událost nové created_at a jiné retenční okno. Širší výmaz účtu je samostatný mechanismus.

## Ověření a návaznosti

37serverových kontrol zahrnuje původní repository nad paměťovým SQL, kompilaci hromadného PostgreSQL příkazu, schémata, službu a ASGI router. Šifrování a oprávnění byly výslovně nahrazeny, takže tato sada není testem produkčního klíče ani přístupu.30mobilních kontrol provádí původní logger, DAO predikáty a vybrané sync metody s paměťovým nosičem; netvrdí provedení Drift migrace nebo skutečné databáze telefonu.

[Reference mobilu](../reference/mobile/udalosti-aplikace.md) a [reference serveru](../reference/backend/udalosti-aplikace.md) rozepisují odpovědnost každého symbolu. Původní staré per-item savepointy byly v doložené červencové implementaci nahrazeny hromadným zápisem; čistopis výše popisuje pouze současnou cestu.

Úplný [přehled serverového uchování a úklidu](uchovani-a-uklid.md) vysvětluje také pořadí úloh, čas přijetí, možné přerušení před app-events a meze potvrzenky.
