# Deník: datový řadič, hledání a životní cyklus

[Technická příručka](README.md) · [Zobrazení a editory](denik-zaznamy.md) · [Reference 34 definic](../reference/mobile/denik-cubit.md) · [Uživatelský postup](../uzivatel/denik.md) · [Přesná pravidla období a importu](../medicina/denik-rozsahy-a-nacitani.md)

`RecordHistoryCubit` je datový řadič jedné otevřené Historie záznamů. Rozhoduje, která místní data načíst, skládá je do společného seznamu a při hledání může doplnit jídelní události ze serveru. Většinu editorů vlastní samotná stránka; tento Cubit přímo ukládá jen opravu a odstranění léčby hypo. Jeho stav není úplnou databází, synchronizační frontou ani průkazem přijetí serverem.

Současný soubor byl celý přezkoumán 24. října 2026: sedm typů, tři třídy a jejich konstruktory, čtyři časové helpery, metody i všech šest callbacků. Každá z 34 definic má samostatný popis vstupů, výsledku, účinků, chyb, volajících a času. Původní identifikátory z inventury zůstaly zachované; callbacky navíc mají stálé jméno podle účelu. [Platnost podkladů](../zmeny/vydani.md) odděluje zdrojový stav od konkrétního sestavení a instalace.

## Odpovědnosti a závislosti

Stránka vytváří Cubit s DAO inzulinu, jídelních událostí, léčby hypo, tlaku, HbA1c a váhy, dále se `SyncService` a `ApiClient`. Nepovinný `MealDao` slouží překladu serverové identity katalogového jídla; `GlucoseReadingDao` dodává ruční glykémii. Jeho nepřítomnost daný druh pouze vynechá. Cubit při konstrukci nastaví sedmidenní období, přidá posluchač generace účtu a spustí první načtení bez čekání konstruktoru na výsledek.

```mermaid
flowchart TD
    F[Typy, období a poznámka] --> L[loadData: postupné DAO dotazy]
    L --> S[Společný sestupně řazený stav]
    S --> P[Page: textové hledání a výřez zobrazení]
    Q[Text dotazu] --> T[Odklad 400 ms]
    T --> H[HTTP hledání jídel]
    A[Generace účtu a zavření] --> G[Kontroly a zrušení requestu]
    G --> H
    H --> I[Jen dosud neznámé nesmazané řádky]
    I --> L
    R[Oprava léčby hypo] --> D[Místní pending nebo pending_update]
    D --> L
    D --> Y[Samostatný pokus o sync]
```

Diagram vyjadřuje návaznost kroků. Generační ochrana serverového hledání není automaticky společnou ochranou všech větví na obrázku.

## Jak vzniká místní seznam

`loadData` nejprve publikuje načítání a vymaže předchozí chybu. Zachytí `dateFrom` a `dateTo`, poté postupně žádá zapnuté DAO v pořadí inzulin, jídla, léčba hypo, tlak, HbA1c, váha a ruční glykémie. Nejde o jeden společný databázový snapshot ani souběžný `Future.wait`. Jídelní dotaz dostává limit 500, v režimu hledání 5 000. Skutečné podmínky vyřazení smazaných řádků a výběru ruční glykémie patří jednotlivým DAO; RAM zkouška tohoto řadiče jejich SQL nevykonává.

Každý výsledek se obalí `RecordItem`. Společný čas je u jídla `eventTime`, u HbA1c a váhy `measuredAt`, u ostatních `timestamp`. Řazení porovnává čas sestupně bez druhého klíče při shodě. Zapnutý filtr Poznámka následně vyžaduje neprázdný oříznutý text; ruční glykémie žádnou poznámku v tomto výběru nemá. Text dotazu se zde neporovnává: to dělá následně Page, a ještě později může přesunout přiřazené dávky pod jídlo či skrýt prostřiky.

Při chybě jednoho DAO se zbývající část tohoto načítání nedokončí. Do stavu se uloží text chyby a `isLoading=false`, ale předchozí `items` zůstanou. Částečně sestavený nový seznam se nepublikuje. Současná Page nemá pro `state.error` samostatné vysvětlení, takže z pouhého seznamu nebo prázdné plochy nelze určit, že všechny dotazy uspěly. `copyWith` chybu maže také při vynechaném argumentu `error`; ostatní nepředané argumenty většinou zachovává.

## Období a paměť hledání

Časové helpery vytvářejí místní `DateTime` z kalendářních komponent vstupu, bez předchozího `toLocal`. Dnes začíná půlnocí. Jiný počet dní se odečítá jako `Duration(days: days)` od předaného okamžiku; začátek se nezaokrouhluje na půlnoc. Horní mez je přesně 23:59:59.999, tedy s nulovými dalšími mikrosekundami. Vlastní interval prohodí obrácené dny a zahrne jejich mezní časy podle téhož pravidla. Podrobné hranice a syntetické příklady uvádí [karta období](../medicina/denik-rozsahy-a-nacitani.md#calc-history-date-range).

Přechod do hledání uloží původní interval do `_rozsahPredHledanim`, nastaví začátek na rok 2000 a konec na konec dneška. Opakované nastavení stejného režimu nic nenačte. Při vypnutí hledání se kladná předvolba spočítá znovu podle nynějšího času; vlastní předvolba s `presetDays=0` se obnoví z uloženého intervalu. Rozsah hledání ani limit jídel tedy neznamenají neomezenou a úplnou historii.

**Změna období během hledání:** `setCustomRange` nepřepíše uložený předhledací interval ani nevypne `isSearching`. Po jeho pozdějším vypnutí se proto může vrátit starší interval místo právě vybrané vlastní volby. To doložil řízený průchod původními metodami s RAM DAO. Pro předvídatelnou novou volbu nejprve hledání vymažte a pak nastavte období. Jde o aktuální omezení, nikoli o ztrátu uložených událostí.

## Serverové hledání a import

`searchServerDebounced` zruší předchozí timer, ořízne dotaz a pro alespoň dva znaky naplánuje spuštění za 400 ms. Tato hodnota není síťový timeout. Krátký dotaz zruší čekající timer, nikoli již běžící request. Křížek Page volá pouze vypnutí režimu hledání. Přijaté jídelní výsledky tak mohou zůstat v místní databázi i po vymazání dotazu; hledání je užitečně doplňuje, nevytváří jen dočasný panel HTTP odpovědi.

Samotný `_searchServer` při startu zachytí aktuální generaci účtu, zruší předchozí token a zavolá GET na cestu jídelních událostí `search` s `q` a limitem 100. Přijme status 200 a buď přímo seznam, nebo mapu `results` či `items`. Před zpracováním odpovědi i před každým řádkem ověří, že Cubit není zavřený a generace zůstala stejná. `finally` odstraní token pouze při shodě identity; starší request tak nesmaže token novějšího hledání.

Každý řádek prochází těmito podmínkami:

1. Musí jít o mapu s celočíselným `id`. Dva známé rozdílné účtové identifikátory znamenají odmítnutí.
2. Už místně existující `serverId` se ponechá beze změny. Jméno `_upsertSearchResult` a starý komentář „server wins“ zde neznamenají přepis existujícího záznamu. Reconciliaci vlastní synchronizace.
3. Smazaný neexistující záznam se nevytvoří. U zbývajícího se serverové katalogové `meal_id` překládá přes službu synchronizace na místní identitu nebo její náhradní značku.
4. Po asynchronních lookupech se znovu zkontroluje uzavření a generace. Pak se zahájí insert s novým UUID, stavem `synced`, časy, snapshoty a výživovými údaji.
5. Po alespoň jednom dokončeném insertu se znovu načte seznam. Tento počet není počtem všech serverových shod.

Chybějící `user_id` se doplní známým aktivním ID; nejsou-li známá obě, zůstává v této větvi fallback 1. Dva chybějící identifikátory nejsou důkazem ověřeného vlastnictví. Chybějící porce používá 1, jednotka `ks`, název `Unknown`, čas nynější okamžik a nepřeložené nenull katalogové ID má význam podle překladové služby. Tato náhradní data se nesmějí zaměnit za přesně doložený původní záznam. Sanitizace pěti živin přijme pouze konečné nezáporné číslo; nulu zachová, neplatné pole nechá neznámé.

Celá odpověď není transakcí. Neplatný čas nebo chybně typované pole může ukončit zbytek dávky, zatímco předchozí inserty zůstanou. Chyby Dio i ostatní chyby serverového hledání se pouze logují, do `state.error` nevstoupí. Generační kontrola před insertem je kontrolou řídicího toku; není zde atomickou SQL podmínkou po celou dobu běžícího zápisu. [Karta hledání](../medicina/denik-rozsahy-a-nacitani.md#calc-history-search-import) odděluje tyto meze od vlastností reálného transportu a databáze.

## Souběh a zavření stránky

Lokální `loadData` nemá generační číslo požadavku, společný zámek ani kontrolu zastaralosti před závěrečným emit. Období si uchová ze začátku, ale další typové příznaky a režim hledání čte průběžně po awaitech a `noteOnly` až na konci. Při rychlých změnách tedy může jeden běh spojit různě staré volby. Řízený RAM scénář navíc doložil, že dříve spuštěné pomalejší načtení může dokončit později a přepsat výsledek novějšího načtení. Po nečekaném výsledku ověřte filtry a obnovte seznam; nelze z něj automaticky dovodit změnu serverových dat.

`close` zruší debounce timer a aktuální hledací token a odstraní posluchač účtu, potom zavře rodičovský Cubit. Nečeká na všechny starší DAO operace. V původním `loadData` se po dokončení čekání může ještě pokusit emitovat. Tato možnost byla zachycena RAM záznamníkem volání; skutečná odezva knihovny Bloc při emit po close se v těchto zkouškách neprováděla. Není to důkaz konkrétního pádu telefonu.

Posluchač změny účtu ruší pouze již vytvořený token. Nezruší dosud čekající debounce timer; ten může později spustit hledání se zachyceným starším textem, ale už s generací z okamžiku nového startu. Není správné tvrdit, že tento listener sám ruší všechny zpožděné operace relace. Skutečné přesměrování po odhlášení a zavření widgetu má další životní cyklus mimo tento izolovaný průchod.

## Oprava a odstranění léčby hypo

`updateRescue` nejprve přečte řádek podle místního ID. Známé serverové ID znamená `pending_update`, jinak `pending`; chybějící řádek se zde explicitně neodmítá. Nenull čas se zapíše, null čas znamená `Value.absent` a zachování. U jednotky, množství a poznámky naproti tomu i vynechaný/null argument vytvoří výslovnou null hodnotu. To je rozdíl důležitý při jiném volání než ze současného formuláře. Metoda sama nevaliduje množství ani jednotku, nepřepočítává zde živiny a nemá obecný účtový guard.

Po místním update čeká na `loadData`, potom spustí sync bez čekání. Selhání DAO propustí; samostatná chyba pozdějšího sync se zaloguje a nevrací místní změnu. Protože `loadData` své běžné chyby převádí do stavu, sync může následovat i po neúspěšném obnovení seznamu. `deleteRescue` obdobně čeká na DAO tombstone a obnovení, teprve pak požádá o sync. Potvrzení mazání a okamžik zavření editoru patří Page. Podrobnosti číselného vstupu a jednotek vysvětluje [zobrazení a legacy editor](denik-zaznamy.md#léčba-hypo-a-ruční-glykémie).

## Co bylo skutečně ověřeno

Přesný parser zkontroloval 34 definic bez syntaktické chyby. Dalších **52 nových izolovaných případů** vykonalo nezměněné tělo tohoto zdroje a původní `platneCislo` nad výslovnými RAM náhradami. Ověřily kalendářní meze, kopírování stavu, sedm druhů a poznámky, obnovení intervalu, debounce, zahození pozdní odpovědi po změně účtu nebo zavření, import chybějících řádků, částečný neplatný batch, zachování starých items při chybě, opačné pořadí dokončení a opravy/mazání hypo.

Použitý `Cubit` byl záznamníkem emitů, nikoli knihovnou Bloc. Timer se spouštěl řízeně, DAO vracela určené řádky bez vykonání skutečného SQL, klient vracel syntetické odpovědi a katalogový překlad byl přiznanou náhradou závislosti. Neproběhl Flutter build ani render, HTTP/autentizace, skutečná databáze, preference, přihlášení, oznámení, telefon či klinická zkouška. Dřívějších 69 kontrol Page zůstává samostatnou jednou započtenou sadou; nové případy je neopakovaly.

[Samostatný výklad jídelního DAO a tabulky](jidelni-udalosti-uloziste.md) doplňuje skutečné zdrojové podmínky místních dotazů, identity a tombstone. Jeho 54 významových definic neznamená nový SQL průchod; výše popsaných 52 RAM případů si zachovává svůj původní rozsah.

[Samostatná vrstva místní léčby hypo](lecba-hypo-uloziste.md) doplňuje 51 definic a nových 44 skutečných paměťových Drift/SQLite případů. Tyto DB případy jsou jiným rozsahem než zdejších 52 kontrol s RAM DAO; oba první výsledky zůstávají neměnné.
