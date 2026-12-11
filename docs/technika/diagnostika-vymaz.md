# Diagnostika: uložené chyby, součty a odvolání

[Technická příručka](README.md) · [Diagnostika pro uživatele](../uzivatel/diagnostika.md) · [Dohled nad chybami](../dohled/chyby.md) · [Souhlasy](souhlasy-server.md) · [Reference](../reference/backend/diagnostika-vymaz.md)

Diagnostická tabulka `app_error_log` ukládá technické události telefonu i serveru. Jeden řádek může zastupovat opakované výskyty stejné chyby. Přijetí nové mobilní diagnostiky, čtení přehledu a odstranění dřívějších dat jsou samostatné operace; úspěch jedné nepotvrzuje všechny ostatní.

Tato kapitola popisuje model, všechny dotazy repository a úklid vyvolaný odvoláním souhlasu. Vlastník oblasti: serverová diagnostika a souhlasy. Stav: významově zkontrolovaný kód dokumentovaného snímku; skutečný provozní výmaz na nasazené databázi nebyl proveden. [Rozlišení verzí](../zmeny/vydani.md) odděluje zdroj, sestavení a nasazení.

## Co řádek znamená

| Údaj | Význam |
|---|---|
| `user_id` | Vazba na vlastníka; NULL je běžný stav serverového záznamu bez této vazby. |
| `source` | Původ. Server používá server_exception, server_log a server_task. Výpis mobilních chyb je vylučuje i při shodném user_id. |
| `occurred_at` | Čas události, podle kterého se vybírá časové okno a řadí přehled. |
| `created_at` | Čas vložení záznamu do DB; je samostatný od času události a používá jej retenční úklid. |
| `occurrence_count` | Počet výskytů zastoupených řádkem. Nejde o počet uživatelů. |
| `fingerprint` | Skupina podobných chyb. Samotný otisk není unikátním klíčem řádku. |
| `idempotency_key` | Klíč opakovaného odeslání/slučování; databázové omezení se liší pro vlastníka a NULL. |
| `detail` | Volný technický detail předaný šifrovací funkci před INSERT. Repository jej při výpisu nedešifruje. |
| Typované technické sloupce | Druh chyby, endpoint, obrazovka, verze aplikace a kategorie zařízení jsou přístupné SQL agregacím. Jejich validace a redakce patří vstupní službě. |

Model sám nezaručuje bezpečný obsah volného textu. Šifrování, filtrování vstupu, oprávnění a odstranění vazeb jsou různé vrstvy. Výrok „user_id je NULL“ není sám o sobě důkazem úplné anonymity všech uložených informací.

## Nová dávka a opakování

Mobilní dávka používá jeden INSERT s pravidlem konfliktu `(user_id, idempotency_key) DO NOTHING`. Opakování stejného klíče se nepřičte jako další výskyt; počet v odpovědi repository odpovídá nově vloženým ID. Šifrování všech detailů předchází dotazu. Chyba šifrovací funkce se šíří a execute se nevolá. Vstupní slovník se přitom nepřepisuje.

Serverová dávka se rozdělí na řádky bez vlastníka a s vlastníkem. Bez vlastníka používá parciální unikátní index přes klíč při `user_id IS NULL`; s vlastníkem pojmenované omezení dvojice vlastníka a klíče. Nejvýše dva INSERTy provádějí při konfliktu tyto změny:

1. `occurrence_count` se přičte.
2. `occurred_at` zůstane dřívější z obou časů.
3. `detail` zůstane první nenulový vzorek.
4. Ostatní sloupce, včetně `created_at`, se tímto UPDATE nezmění.

V případě vlastníka smí konflikt změnit pouze existující řádek serverového původu. Kolidující mobilní řádek se nepřepíše. Šifrovací funkce se volá i pro nový detail, který následné COALESCE nepřevezme. Bez commitu volajícího nelze návrat počtu považovat za trvale uložený výsledek.

## Jak číst součty

`totals` vrací **počet řádků** a **součet výskytů**. Například dva záznamy s hodnotami 2 a 3 znamenají dva řádky a pět výskytů. Časový filtr je včetně hranice `occurred_at >= since`. Prázdný výběr vrací `(0, 0)`.

Agregace dovoluje dvanáct skupin: kind, endpoint, screen, version, fingerprint, source, status, device, manufacturer, os, os_sdk a platform. Neznámý klíč vyvolá chybu ještě před dotazem. Skupiny jsou řazeny podle součtu výskytů; shoda nemá další pevné pořadí. Výchozí limit je 25 skupin.

`device_variants` je počet různých nenulových hodnot modelu zařízení. Dva lidé se stejným modelem mohou přispět hodnotou jedna, neznámý model se nepřičte. Z této metriky nelze odvodit počet lidí ani fyzických telefonů.

Doprovodné vzorky jsou jednotlivá minima sloupců. V syntetickém ověření spojila agregace druh `AError` a endpoint `/a`, ačkoli tato dvojice v žádném původním řádku nebyla. Vzorky pomáhají orientaci; nejsou jednou rekonstruovanou událostí.

Bez zdrojového filtru repository zahrnuje i serverové řádky. `user_id=None` znamená všechny vlastníky; neznamená dotaz pouze na anonymní řádky. Prázdná množina sources nebo exclude_sources filtr nepřidává. Samotný uživatelský výpis `list_recent` naopak serverové zdroje vylučuje vždy. Autorizaci platformních součtů musí zajistit příslušná služba či route.

## Dva kroky úklidu při odvolání

```mermaid
sequenceDiagram
    participant S as Služba souhlasu
    participant P as Úklid diagnostiky
    participant D as Databáze
    participant M as Paměť telemetrie
    S->>P: odvolání analytics_diagnostics
    P->>M: zapomenout souhlas a kandidáty vlastníka
    P->>D: savepoint: smazat vlastní mobilní řádky
    P->>D: jiný savepoint: odpojit vlastní serverové řádky
    P->>D: audit obou nenulových účinků
    S->>D: commit odvolání a úklidu
    S->>P: dodatečný úklid po commitu
    P->>M: znovu zapomenout souhlas a kandidáty
    P->>D: savepoint: znovu odpojit serverové řádky
    opt změnil se alespoň jeden řádek
      P->>D: další commit
    end
    S->>S: deník odvolání a příprava odpovědi
```

První úklid neprovádí vlastní commit. Smazání omezuje na vlastníka a neserverové zdroje. Serverovým řádkům nastaví `user_id=NULL` a klíč `anon:<primární ID řádku>`. Tím odstraní také původní uživatelský suffix klíče a udrží jedinečnost. Událost, její počet výskytů, fingerprint a detail zůstávají. Druhé zavolání po dokončeném úklidu vrací nulu.

Druhá fáze je potřebná kvůli časovému oknu před prvním commitem: souběžný zápis serverové telemetrie může ještě pracovat se starším stavem souhlasu. Proto se paměť i uložené serverové řádky kontrolují znovu. Ověření této kapitoly provedlo kroky sekvenčně; úplný souběh běžícího sběrače se zde nesimuluje.

## Co znamená chyba

Každý databázový krok první fáze má vlastní savepoint a vlastní zachycení chyby. Selhání smazání nezabrání pokusu o odpojení serverových řádků a obráceně. Nula může být prázdný výsledek i zachycená chyba; rozhoduje současně log `diagnostics.purge_failed` a skutečný stav dat.

**Audit první fáze je mimo tyto ochranné bloky.** Když některý krok něco změnil a následně selže `AuditService.log`, výjimka opustí úklid ještě před commitem volající služby souhlasu. Není proto správné slibovat, že tato funkce zachytí jakoukoli chybu. Při nejasné odpovědi je třeba znovu načíst stav souhlasu; klient nemá předpokládat ani dokončené, ani neprovedené odvolání.

Dodatečná fáze po commitu zachytává běžnou chybu odpojení. Při chybě následného commitu zkusí rollback, zachytí i jeho selhání, varuje a vrátí nulu. Běžná chyba této fáze tedy sama nepřerušuje cestu k deníku odvolání. Logování nemá ještě další obal zachycující chybu loggeru. [Podrobnosti deníku](denik-odvolani.md) popisují jiné možné hranice mezi souborovým záznamem a potvrzeným souhlasem.

## Samostatné smazání diagnostiky

`DELETE /api/v1/app-errors` rovněž smaže vlastní mobilní řádky a pokusí se serverovým řádkům odstranit vazbu ve vlastním savepointu, potom commitne. Tato route sama neodvolává souhlas a nevolá dvojí invalidaci paměti jako ConsentService.revoke. Jestliže souhlas zůstává udělený, pozdější události mohou být znovu přijaty. Vymazat historii a vypnout další sběr jsou proto odlišné akce.

Výpis `/recent` vrací mobilní zdroje a teprve route dešifruje detail do odpovědního modelu. Repository z principu nemusí vracet stejné zdrojové výběry pro `list_recent`, `totals` a `aggregate`; volající musí zvolit odpovídající filtr.

## Doložení

[Reference sedmnácti symbolů](../reference/backend/diagnostika-vymaz.md) pokrývá všechny funkce, metody, uzávěry a model těchto tří souborů. Všech **86 izolovaných kontrol** prošlo. Čtení, agregace, DELETE, UPDATE, savepointy a rollback běžely skutečně v SQLite pouze v paměti nad syntetickými řádky. PostgreSQL INSERTy byly kompilovány a zkontrolovány, nikoli provedeny. Šifrování, audit a paměťový hook byly výslovné testovací závislosti; žádný skutečný účet, databáze ani telemetrie nebyly použity.

Časová osa dokládá zavedení diagnostického modelu 3. srpna, serverové větve 4. srpna, dodatečného úklidu 29. září a přepis klíče na anon:\<id> 1. října 2026. Současné chování vychází z poslední implementace, nikoli ze staršího komentáře, který uváděl pouze nulování user_id. Tato kontrola neprokazuje nasazení konkrétní migrace, úplnou redakci volného textu, právní anonymitu ani provozní souběh na PostgreSQL.

[Mobilní diagnostické cesty](diagnostika-mobil.md) vysvětlují vznik a přenos fronty. [Crash-report](hlaseni-padu.md) používá samostatný e-mailový pokus a nevkládá zprávu do zdejší app_error_log.

Před SQL vrstvou pracuje [normalizace a API příjmu](diagnostika-prijem.md). Rozlišuje chybu celého schématu 422 od servisního odmítnutí s 201 a popisuje, kdy mobil odmítnutou dávku již neopakuje.
