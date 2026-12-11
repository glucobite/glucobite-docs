# API hledání, detailu a základního importu potravin

[API](README.md) · [Všechny operace foods](operace/foods.md) · [Serverová logika](../technika/potraviny-server.md) · [Reference](../reference/backend/potraviny-hledani.md)

Tyto operace pracují se společným veřejným katalogem. Nevytvářejí osobní předlohu ani záznam snědeného jídla. Vlastník: backend / potraviny. Přezkum aktuálního zdroje 22. října 2026; dostupnost konkrétního vydání viz [evidence](../zmeny/vydani.md).

## GET /api/v1/foods/search

Identita API-8d7631ebb2df4343. Veřejné hledání podle názvu používá DB dependency, ale nemá vlastní uživatelskou autorizaci.

| Parametr | Pravidlo |
|---|---|
| q | Povinný query string, délka 2..100znaků |
| limit | Nepovinný integer 1..50, default 20 |
| Tělo | Žádné vlastní JSON tělo |

FastAPI kontroluje délku před trimem služby. Dvě mezery tedy projdou HTTP validací, ale hlavní služba po oříznutí vrátí prázdný výsledek. Router může následně zkusit USDA, protože rozhoduje podle total<3. Není to stejné jako odmítnutí vstupu 422.

Odpověď má results, total a sources. Hlavní stav OFF chyba přidá source_unavailable=true a reason=off_unavailable. Vlastní omezení limit přidá stejný příznak s reason=off_rate_limited. Při odpovedel a nevolano tyto klíče chybějí; neposílá se výslovné false. Položky nesou původ ve vlastním source, zatímco sources shrnuje použité cesty požadavku.

~~~json
{
  "results": [{
    "name": "Syntetická potravina",
    "source": "off",
    "barcode": "00000000",
    "carbs_per_100g": 12,
    "confidence": "C",
    "carbs_include_fiber": null,
    "carbs_note": null,
    "needs_refresh": false
  }],
  "total": 1,
  "sources": ["off"]
}
~~~

Zkrácená syntetická ukázka neobsahuje všechny nullable živiny. Externě přidaný slovník nemusí mítid; místní ORM výsledek jej obvykle má. Klient nesmí odvozovat přítomnostid jen z200.

Pořadí je místní katalog → českéOFF → podmíněně světovéOFF. Když hlavní total zůstane menší než 3, router přidává USDA s vlastním limitem 5. Původní limit se potom znovu nevynucuje. Total může být odlišné od délky seznamu už kvůli oříznutí hlavní služby.

USDA doplněk porovnává jména malými písmeny jen s počátečním seznamem. Dvě stejně pojmenované položky uvnitř samotného doplňku mohou zůstat. Sources může obsahovat usda, i když všechny USDA položky nakonec odfiltruje. Tyto vlastnosti jsou ověřené původním handlerem.

<a id="nedostupnost-zdroje-a-dilci-vysledek"></a>

### Nedostupnost zdroje a dílčí výsledek

HTTP 200 může současně obsahovat dostupné potraviny i source_unavailable=true. Znamená to, že OFF nebyl pro hlavní hledání použitelný: buď neodpověděl, nebo vlastní omezovač nový pokus nepovolil. Neznamená to, že jsou všechny vrácené položky neplatné. Příznak zůstane i při úspěšném doplnění USDA. Metrika hledání se zapíše před přidáním příznaku a počítá již finální seznam.

Při prázdném výsledku s tímto příznakem nelze tvrdit, že potravina v databázi není. Zachycuje se například timeout,429,503, jiný neúspěšný HTTP status i chyba dekódování odpovědi. Konkrétní síťový důvod se uživateli nerozepisuje; reason je společné off_unavailable.

Nepřítomnost příznaku sama nepotvrzuje úplnost hledání. Vlastní minutový omezovač nyní používá reason=off_rate_limited. Příznak ovšem není souhrnem každého dílčího pokusu. Úspěšné české hledání následované chybou světového doplňku také ponechá stav odpovedel a příznak nepřidá. Tato odpověď tedy není soupisem úspěchu každého dílčího zdroje. Starší server nové klíče nemá vůbec.

| Stav hlavního OFF hledání | Přidané údaje při úspěšném návratu handleru |
|---|---|
| chyba | source_unavailable=true, reason=off_unavailable |
| limit | source_unavailable=true, reason=off_rate_limited |
| odpovedel nebo nevolano | Oba aditivní klíče chybějí |

Všechny tyto úspěšné návraty mají nadále HTTP 200. Hledání nepřidává retry_after_s ani automatické čekání; věta mobilu o jedné minutě není vypočtená záruka uvolnění omezovače. Částečný výsledek může zůstat i po USDA doplňku. [Nové ověření původního routeru a klienta](../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac).

### Chyby a vedlejší účinky

Neplatné q/limit vede na 422. Běžný prázdný výsledek je 200 s prázdným seznamem; od nedostupnosti se rozlišuje novým příznakem podle pravidel výše. Interní omezení či nedostupnost OFF se v textovém hledání nepromítá automaticky do stejné 503 jako u [skenu](potraviny-sken.md); často dostanete dostupné místní nebo částečné výsledky.

Výjimky, které nejsou zachyceny službou či routerem, přecházejí do společného zpracování. Například poškozená struktura USDA položky může selhat při práci s jejím jménem. OpenAPI není vyčerpávající seznam všech runtime chyb.

I když jde oGET, služba může obnovit či vložit veřejné cache řádky a provést commit. Po každém úspěšném sestavení odpovědi router zaznamenává metriku hledání podle skutečné délky finálního results, nikoli podle total. Opakované GET tedy nejsou bez vedlejších účinků.

Chyba commitu hybridního hledání může být zalogována a odpověď stále obsahovat výsledky.200 zde není potvrzení perzistence. Přesné transakční hranice jsou v [technickém výkladu](../technika/potraviny-server.md).

## GET /api/v1/foods/{food_id}

Identita API-73005faadc16c355. Food_id je povinný integer v cestě bez deklarované kladné meze. Negativní číslo projde převodem a použije se v dotazu; nečíselný text vede na 422 před DB.

Handler vybere řádek podleid. Nenalezený řádek vrací 404 s důvodem „Potravina nenalezena.“ Nalezený vrátí přes food_to_dict, tedy včetně příznaků carbs_include_fiber, carbs_note a needs_refresh.

Tato operace sama nepoužívá 30denní TTL, nestahuje OFF/USDA a nezapisuje metriku skenu/hledání. Vrácené needs_refresh=true není automaticky vyřešený refresh. Volající musí dodržet navazující postup, zejména při použití položky s čárovým kódem.

Úspěšný detail není novým záznamem jídla. Nemá požadavek na gramáž ani změnu výživových hodnot. Základní výstupní tvar sdílí s veřejnou potravinou v [mobilním kontraktu](../technika/potraviny-mobilni-kontrakt.md).

## POST /api/v1/foods/seed

Identita API-39ae61180bd78103. Operace má dependency require_admin a DB session. Je určena pro import základního společného katalogu, nikoli pro běžné vyhledávání člověka.

Router nevyžaduje JSON tělo. Po úspěšném splnění závislosti správce líně načte run_seed, předá mu stejnou session a vrátí jeho statistiku. Vlastní handler nevynucuje počet potravin, přesný seznam zdrojů ani vnější tvar každého čítače navíc; ty určuje importer.

Poznámka o idempotenci v docstringu není náhradou ověření run_seed. Router nemá vlastní deduplikaci, transakci, commit, rollback ani obnovu po chybě. Opakování importu je třeba posuzovat podle samotné implementace importera. Zdejší dokumentační ověření jej nespouštělo a žádné potraviny neimportovalo.

Dependency odmítnutí se uplatní před spuštěním importera. Přesná autentizace a role patří do [přihlašovacího a autorizačního kontraktu](autentizace.md). Izolovaný test této trasy použil umělé výsledky závislosti; nedokládá přihlášení skutečného správce.

## Doložení a rozsah

[37 kontrol routerů](../vyvoj/overeni-dokumentace.md#overeni-potraviny-router-zbytek) vykonalo původní dekorátory i těla přes skutečné FastAPI. Pokrývají query/path validaci, doplnění USDA, pořadí metriky, delegaci detailu, předání session importera a blokování při odmítnuté dependency.

Služby, výsledky DB, kontrola správce i importer byly řízené náhrady. Datový model pro sestavení detailového SQL byl záměrně omezený; skutečný ORM a převodník se ověřovaly odděleně ve 143 kontrolách služby. Formát produkčních chyb mohou dále měnit společné middleware.

[Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-potraviny-router-zbytek) a [Rozsah kontroly API kontraktu](../vyvoj/overeni-dokumentace.md#overeni-potraviny-router-zbytek) umožňují rozsah ověření zkontrolovat. Nebylo použito skutečné síťové API, účet, databáze ani importní dataset.

[Skutečný importer základního katalogu](../provoz/zakladni-katalog-potravin.md) doplňuje původní izolovanou kontrolu routeru: jeho vlastní tělo má 33 kontrol, včetně opakování, aktualizací a chyb. Produkční import neproběhl.
