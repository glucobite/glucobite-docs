# Serverová evidence léčby hypoglykémie

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/lecba-hypo.md) · [API](../api/operace/rescue.md) · [Reference všech definic](../reference/backend/lecba-hypo.md) · [Gramová doména](../medicina/zachranne-sacharidy.md)

Modul uchovává, kdy člověk zaznamenal léčbu hypo, čím ji provedl a kolik gramů sacharidů je doloženo. Osobní katalog pomáhá přepočítat počet tablet, dávek nápoje či jiných jednotek. Není kalkulačkou potřebného množství pro konkrétní hypoglykémii. Záznam může existovat bez gramáže: neznámé množství se nesmí vydávat za nulu.

## Dvě oddělené datové oblasti

Katalogová položka má stabilní item_key v rámci účtu. Obsahuje vlastní název, jednotku, gramáž na jednotku, typ cukru, značku ověření, pořadí a volbu výchozí položky. Předvyplněné návrhy jsou samostatný seznam, nikoli automaticky založené položky. Všech sedm současných návrhů vyžaduje ověření gramáže uživatelem; některé nemají číselný údaj vůbec.

Událost léčby má vlastní číselné ID, čas, počet, uložené gramy a jejich původ, jednotku a případnou vazbu item_key. Tyto hodnoty tvoří snímek v okamžiku zápisu. Pozdější přejmenování nebo smazání katalogové položky samo nepřepíše staré události. Synchronizovaný záznam může použít i vlastní smazanou položku, aby opožděné odeslání neztratilo dostupnou gramáž.

## Uložení katalogu

PUT přijímá nejvýše 50 položek. Každou dodanou položku založí nebo přepíše podle item_key; vynechané řádky ponechá. Vynechaná pole uvnitř dodané položky naproti tomu dostanou výchozí hodnotu vstupního modelu. Je proto nutné rozlišovat nedodanou položku od dodané položky s neúplnými poli.

Pokud požadavek označí více výchozích položek, vyhrává poslední označený klíč. Server zruší jiný dosavadní default i mimo zaslanou sadu. Když není označen žádný, dotčené položky přestanou být výchozí, ale jiná nedotčená výchozí položka zůstane. Duplicitní item_key v jednom těle není odmítnut: poslední hodnoty vyhrají a odpověď může obsahovat týž konečný řádek vícekrát. Prázdný seznam nic nedělá.

Jeden default je aplikační pravidlo tohoto průchodu. Samostatná databázová podmínka ani řádkový zámek pro vzájemně současné změny různých položek jej zde nevynucují. Syntetické ověření proto neprokazuje stejné pravidlo při skutečném souběhu.

## Nová událost a bezpečné opakování

Prázdný JSON objekt uloží událost s časem nyní a neznámým množstvím. Samotné tělo požadavku musí existovat. Vyplněné údaje podléhají validaci: finite čísla, rozsahy, délky a čas s pásmem. Záměr přijímat neúplnou léčbu tedy neznamená přijímat libovolný neplatný vstup.

Pro jeden zamýšlený záznam má klient držet stejný idempotency_key. Server uzná neprázdný string do 100 znaků po oříznutí; ostatní hodnoty ignoruje. Platný klíč je jedinečný v rámci účtu. Existující identita se vrací ještě před hledáním katalogu a párováním CGM. Nové tělo se s původním neporovnává: stejný klíč s odlišnými gramy vrátí současný dřívější řádek, nikoli konflikt nebo úpravu. Změnu klient provádí následným PATCH.

Replay může vrátit is_deleted=true. Smazaná událost se tak znovu nezaloží ani neoživí. Pokud klient klíč nemá nebo mu server příliš dlouhý klíč ignoruje, další POST může vytvořit další událost. S klíčem probíhá vytvoření ve vnořeném SAVEPOINT; při konfliktu unikátního klíče se server pokusí existující řádek znovu načíst. Toto zotavení je v dokumentačním ověření řízeně navozené, nikoli pozorované v živém souběhu.

## Gramáž a změna události

Přednost má přímá gramáž, potom katalog × počet, potom kompatibilní kostky/lzicky s odhadem 5 g na jednotku. Vše vysvětluje [matematická karta](../medicina/zachranne-sacharidy.md). Původ declared vyjadřuje deklarovaný údaj, nikoli klinickou jistotu. Popisek jednotky sám o sobě obecně není přepočítacím koeficientem.

PATCH ignoruje null: tímto způsobem nelze vymazat existující počet nebo gramáž. Prázdná poznámka je od null odlišná a uloží se jako prázdný text. Samotná změna poznámky, času či jednotky ponechá gramy. Změna počtu, položky, typu cukru nebo přímých gramů spustí nový výpočet; stará přímo deklarovaná gramáž se do něj nepředává. Při položce 4 g/kus tak původních přímých 17 g a nový počet 3 může skončit jako 12 g z katalogu. Pokud nový výpočet žádné gramy neurčí, staré gramy a jejich zdroj zůstanou.

Při změně položky se jako vstup jednotky použije již uložený popisek. Nová položka proto automaticky nepřepíše například tableta na 100 ml, i když z ní server převezme gramáž. Klient, který mění položku a chce odpovídající popisek, musí poslat také unit_type. Jde o doloženou smlouvu serveru; konkrétní mobilní formulář může posílat více polí společně.

## Párování s nízkou glykémií

Při novém zápisu se hledá vlastní CGM hodnota pod 3,9 mmol/l včetně krajů intervalu od tří hodin před léčbou do 30 minut po ní. Hodnota přesně 3,9 nestačí. Stačí jediný vyhovující řádek; dotaz nemá filtr kvality nebo zdroje. Hypo_event_id=1 zde znamená logický příznak, nikoli cizí klíč konkrétní epizody.

PATCH času toto párování nepočítá znovu. Příznak tedy může po přesunu léčby odrážet původní čas. Ani opožděný příchod CGM tímto routerem automaticky nepřepáruje již uloženou léčbu. Plánování následných výpočtů nelze zaměnit za doloženou aktualizaci tohoto sloupce.

## Čtení historie a smazání

Seznam vrací aktivní vlastní události sestupně podle času, nejvýše 1000 výchozích nebo 5000 výslovně požadovaných. Nemá stránkovací cursor ani druhé řazení pro shodné časy. Obě časové hranice jsou včetně. Chybějící end_date vždy přidá dolní mez nyní minus 30 dní, i pokud start_date požaduje starší historii. S pouhým end_date naopak dolní mez chybí. Bez koncového data není horní mez nyní, takže mohou projít i budoucí události.

DELETE události zachová řádek a klíč, nastaví smazání a čas změny; další zařízení se o něm dozvědí přes synchronizační change feed. Opakované smazání již smazaného řádku vrátí 204 bez nového zápisu. Cizí či neexistující ID události vrací 404. U katalogu je chování jiné: cizí/neexistující klíč také vrací 204 jako prázdná operace.

## Přepočty, selhání a důkazy

Po commitu nové léčby, úpravy nebo prvního smazání se oznámí dotčené časy plánovači ISF a jídel. Úprava času předává starý i nový okamžik. Chyba plánování se zachytí do varování; událost už je uložená. Výpadek následného refresh nebo sestavení odpovědi obecně nelze vydávat za důkaz, že se zápis neuskutečnil. Klient proto používá stabilní klíč a synchronizaci.

91 syntetických kontrol původních definic ověřilo validaci, katalog, gramovou prioritu, vlastníky, SQL filtry, párování, změny, smazání, opakování a řízený konflikt při flush. Paměťová SQLite nemá všechny vlastnosti PostgreSQL, zejména nevynucuje rozsah NUMERIC(5,1). Součin povolených 500 g na jednotku a 100 jednotek může být 50000 g, což přesahuje přímý vstupní limit 999 g i rozsah tohoto sloupce. Rozpor plyne z ověřeného součinu a modelu; skutečný PostgreSQL zápis takové hodnoty spuštěn nebyl.

Historie dokládá dubnové založení a úpravy, červencové měkké mazání, srpnovou gramovou doménu a finite validaci, zářijové klíče opakování a návazné přepočty. Dnešní platné chování určuje přezkoumaný zdroj, nikoli staré komentáře. Zejména starší docstring o opětovném orazítkování při druhém DELETE neodpovídá současné větvi. [Přehled vydání](../zmeny/vydani.md) samostatně rozlišuje zdroj, nasazení a instalaci.
