# Denní karta výživy: zdroj, úplnost a obnova

[Technika](README.md) · [Statistiky pro uživatele](../uzivatel/statistiky.md) · [Výživové jádro](vyziva-mobilni-jadro.md) · [Reference 20 symbolů](../reference/mobile/karta-vyzivy-dne.md)

NutritionDayCard zobrazuje souhrn výživových snímků jídel ve Statistikách při rozsahu Den. Nečte živiny z dnešní katalogové předlohy místo historického snímku. Sama nezapisuje jídlo, neupravuje parametry a nepřidává žádný člen do výpočtu dávky.

Celý modul má 20 významových karet. Původní volba zdroje, formátování řádku a vybrané metody načítání prošly 46 izolovanými kontrolami. Databázové/API služby a State byly paměťové náhrady. Skutečné DAO, rodičovská stránka, izolace účtu a lokální Flutter porovnání data byly přečteny jako souvislosti; celý render ani telefon se nepoužily.

## Pořadí načítání

Karta nejprve vždy načte místní jídelní události. Interval začíná místní půlnocí a končí další místní půlnocí minus jednu mikrosekundu, protože skutečné DAO přijímá horní mez včetně. Den se vymezuje kalendářem, nikoli pevným přičtením 24 hodin.

Výchozí dotaz getByDateRange filtruje nesmazané události a čas, řadí podle času sestupně a vrací nejvýše 500 řádků. Helper navíc vyřadí případné smazané řádky z předaného seznamu. Žádný z těchto kroků sám nefiltruje userId.

Izolace účtů této cesty spoléhá na úklid lokální databáze při přepnutí účtu. AccountScope tento návrh výslovně popisuje, AuthRepositoryImpl volá wipeAllHealthData a ten maže i jídelní události a katalog. Je to vlastnost celého přihlašovacího toku, nikoli záruka vyplývající z denního SQL dotazu. Podrobnosti a meze obsahuje [přihlášení mobilu](prihlaseni-mobilu.md).

| Výsledek místního čtení | Další krok |
|---|---|
| Alespoň jeden nesmazaný řádek má serverId null | Místní součet všech načtených řádků, server se nevolá |
| Všechny načtené řádky mají nenull serverId | Pokus o serverový souhrn |
| Místní seznam je prázdný | Rovněž pokus o serverový souhrn |
| Serverová operace vyhodí chybu | Debug záznam a místní součet |
| Samotné místní čtení vyhodí chybu | Chyba se propaguje do stavu karty; server se vůbec nezkusí |

I při dostupném serveru je tedy funkční místní čtení předpokladem tohoto průchodu. FIND-D3-411.

## Co rozhodnutí o zdroji neověřuje

Kontrola „má server ID“ znamená výhradně nenull. ID 0 nebo záporné ID rovněž projde do serverové větve. Stav pending_update s platným ID nevynutí místní součet. Smazaný řádek je vyřazen před rozhodnutím, takže ani čekající smazání samo nezabrání návratu dosud staršího serverového souhrnu. FIND-D3-412.

Při místním součtu se nic nedoplňuje ze serveru: neslučují se dvě množiny událostí. Zdroj je pro celý souhrn buď server, nebo telefon. Pokud jsou v telefonu pouze částečná data, výsledek sám neprokazuje úplnost konzumace.

Limit 500 platí už pro zjištění čekajících nových událostí i pro případný místní součet. Starší událost mimo tento výběr tedy neovlivní výběr zdroje. Při více než 500 událostech dne může místní součet zahrnout jen nejnovější část a přesto označit její živiny jako úplné. Karta nemá samostatný příznak ořezu seznamu. Limit a pořadí jsou doloženy skutečným DAO; skutečný databázový průchod 501 událostmi nebyl vykonán. FIND-D3-414.

## Význam jednoho řádku

RadekZiviny vrací stav, volitelnou hodnotu a počet záznamů bez údaje. Pořadí pravidel je součástí kontraktu:

1. known_count + unknown_count == 0 → žádné jídlo.
2. Součet null nebo known_count == 0 → nevíme.
3. unknown_count > 0 → nejméně známá hodnota.
4. Jinak → přesný součet zahrnutých známých hodnot.

| Příklad | Zobrazení |
|---|---|
| Žádný příspěvek | — |
| Známých 0 g a nic neznámého | 0 g |
| Známých 0 g a dva neznámé záznamy | nejméně 0 g · 2 bez údaje |
| Žádná známá hodnota ze dvou záznamů | nevím · 2 bez údaje |
| Známý součet 12,6 g bez chybějících údajů | 13 g podle zobrazovacího zaokrouhlení |

„Přesný“ zde znamená součet všech zahrnutých evidovaných hodnot. Není to posouzení správnosti etikety, skutečně snědeného množství ani úplnosti deníku.

Helper neopravuje nekonzistentní záporné počty ani nevaliduje znovu součet. Takové odpovědi musí řešit kontrakt zdroje; [parser modelu](vyziva-mobilni-jadro.md) má zdokumentované meze. Ukázka v komentáři s oddělovačem tisíců není přesný popis cisloVyzivy: tento helper oddělovač tisíců nevkládá.

## Stav karty a přepínání dne

Při vytvoření se spustí _nacist. Každé načítání zvýší vlastní čítač _gen. Po úspěchu i chybě se stav mění jen tehdy, pokud widget stále žije a čítač odpovídá právě dokončenému požadavku. Pozdní úspěch ani chyba pro starý den tak nepřepíší nový výsledek.

Při změně kalendářního dne didUpdateWidget vymaže data i chybu a zahájí nový dotaz. Porovnávají se rok, měsíc a den, bez převodu časového pásma. Výchozí rodič předává místní den.

**Stejný den nezpůsobí nové načtení.** Samotná nová hodina, nový injected loader nebo běžné překreslení rodiče nestačí. Karta nemá odběr jídelních událostí, události synchronizace ani vlastní tlačítko obnovy. Změna záznamu při otevřené kartě proto sama neobnoví její čísla. FIND-D3-413.

Vlastní _gen není generace účtu. Karta nemá další přímý posluchač AccountScope; životnost při přihlášení a navigaci je záležitostí širšího UI.

Přímé soukromé opakované _nacist nemaže předchozí chybu. Po následném úspěchu mohou být současně _data i _selhalo=true; build pak dává přednost chybě. Standardní cesta změny dne chybu maže před načtením, takže tento izolovaný případ se nevydává za existující tlačítko opakování.

## Co se vykreslí

Karta má titulek Výživa a následující pořadí větví: zpráva o chybě, indikátor načítání, zpráva o nulovém počtu jídel, nebo vlastní souhrn.

V souhrnu může být věta „Z N jídel má údaje M“. M označuje jídla se všemi pěti známými živinami. Jedna živina tedy může mít přesný součet, i když celková věta hlásí neúplnost kvůli jiné živině.

Řádky jsou energie, sacharidy, bílkoviny, tuky a vláknina. Každý si vypočte svůj text nezávisle. Místní souhrn s jídly přidá „Spočítáno z telefonu…“. Při nulovém počtu jídel se tato věta nepřidává, protože už se vykreslila samostatná prázdná větev. Upozornění, že výživa nevstupuje do dávky, se ukáže ve všech stavech.

## Časová platnost a ověření

Git váže tento modul na výživový balík T2-C, zachycený commitem z 30. září. Současná revize nepřebírá komentáře jako záruku úplnosti, ale popisuje skutečné větve. Stav instalace a nasazení určuje [společná evidence vydání](../zmeny/vydani.md).

Kontroly pokryly známou nulu, neznámé a částečné hodnoty, pořadí místního/serverového volání, chyby, pending update, prázdný den, přesné předávané časové meze, limit volání a souběh starší/novější odpovědi. Skutečná SQL izolace, úplný životní cyklus obrazovky a vizuální přístupnost zůstávají odlišnými, neprovedenými kontrolami.
