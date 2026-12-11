# Karta veřejné potraviny: gramáž, původ a zápis

[Technika](README.md) · [Návod](../uzivatel/karta-potraviny.md) · [Veřejný klient](potraviny-mobilni-kontrakt.md) · [Reference 37 symbolů](../reference/mobile/karta-potraviny.md)

NutritionCard je spodní panel, který otevře hledání nebo skener nad PublicFood. Přepočítává údaje ze 100 g na aktuální gramáž a nabízí dvě různé operace: zaznamenat konzumaci, nebo vložit jen předlohu do vlastního katalogu. Ani jedna operace sama nevytváří záznam podaného inzulinu.

Celý modul má 37 významových karet. Jeho helpery a vybrané původní řídicí metody prošly 62 izolovanými kontrolami s explicitními paměťovými náhradami služeb, databázových volání, lokalizací, hodin a navigace. Původní závislosti výživy a parseru byly použity znovu, ale jejich karty se znovu nepočítají. Úplný Flutter render, skutečná transakce ani účet nebyly vykonány.

## Jaké informace karta ukazuje

Hlavička obsahuje preferovaný název, případnou značku, ikonu poskytovatele a štítek důvěry. Pod ní je čitelný zdroj a EAN, pokud barcode není null. Značka i EAN mohou být prázdné řetězce; zobrazení je netrimuje.

| Zdroj | Text | Význam zvláštního upozornění |
|---|---|---|
| off | Open Food Facts | Samotný název zdroje nepotvrzuje etiketu |
| usda | USDA | Při chybějícím explicitním příznaku se použije upozornění na vlákninu |
| bls | Obecná tabulka (BLS) | Tabulkový průměr, nikoli etiketa konkrétního výrobku |
| restaurant | Lokalizovaný název restaurace/zdroje | Ostatní pravidla důvěry zůstávají stejná |
| manual | GlucoBite DB | Označení poskytovatele |
| Jiný | Původní kód | Obecná ikona grafu |

Důvěra A/B/C se běžně zobrazuje jako Ověřeno / Etiketové / Komunitní, jiný kód jako Odhad. U BLS má A text Tabulkové a B Průměr (recept). Barvy se řídí pouze písmenem: zelená, modrá, šedá nebo oranžová. Štítek je metadata zdroje, nikoli výsledek nezávislého ověření aplikací.

## Cache, vláknina a průměr

Datum ulozenoDne přidá oznámení hodnoty z telefonu. ServerNenasel rozliší, zda server výrobek právě nenašel, nebo hodnotu nyní neověřil. Bez data se žádná z těchto vět nezobrazí. Datum se převede toLocal a formátuje d. M. yyyy nezávisle na jazyku.

O upozornění na sacharidy včetně vlákniny rozhodne explicitní carbsIncludeFiber; pouze při null se použije source == usda. Výslovné false tedy potlačí i zálohu pro USDA. Chybějící upozornění u ostatních zdrojů nepotvrzuje, že jejich sacharidy vlákninu neobsahují.

Karta může předat hotový carbsNote do sdíleného výstražného boxu. **Vlákninu od sacharidů neodečítá.** Při zaznamenání označí UUID události v registru telefonu, aby navazující dávková karta mohla upozornění převzít.

BLS má samostatné upozornění na průměr. Obě větve jsou nezávislé: syntetická BLS položka s explicitním příznakem vlákniny může ukázat obě.

## Gramáž a čísla

Výchozí množství je servingSizeG, jinak 100 g. Textové pole se při inicializaci zaokrouhlí na celé gramy, zatímco vnitřní _portion zůstává původní double. Hodnota 12,5 g tak začne s textem 13, ale makra jsou pro 12,5 g. Hodnota 0,1 g začne s textem 0 a validační chybou. To je FIND-D3-405.

Po editaci funguje společný [parser čárky a tečky](cisla-a-vyzivovy-formular.md). Neplatný vstup ponechá poslední číselnou porci, zobrazí chybu a zakáže obě akce. Platný vstup aktualizuje porci i makra. Samotné ukládací metody text znovu neparsují a nepřezkoumávají _porceChyba.

Zobrazené hmotnostní živiny mají jednu desetinu a energii celé kcal. Neznámé makro je „?“. Vláknina se ukáže jen při nenull, takže známá nula je viditelná a neznámá hodnota celý řádek skryje. Hodnoty pocházejí přímo z PublicFood a nejsou zde zaokrouhlením přepsány do modelu.

VyzivaPotravinyNaPorci zvlášť očistí pět výsledných živin přes platneCislo. Sacharidy pro katalog a návratový výsledek ale ukládací metoda bere přímo z _macros. Při syntetickém záporném modelu se proto katalogové sacharidy a návratová hodnota mohou lišit od očištěného snímku události. Nejde o důkaz, že formulář přijímá zápornou gramáž.

## Zaznamenat jídlo

1. Metoda nastaví _saving a zachytí sacharidy, pět živin, aktuální čas jídla a příznak vlákniny.
2. Vloží vlastní katalogovou předlohu s jednotkou g a přepočtenými živinami. Pole source je barcode při neprázdném kódu, jinak food_db; neuchovává v něm poskytovatele USDA/BLS/OFF.
3. V nové transakci vloží událost a zařadí meal_event/create do fronty se stejným místním UUID.
4. Po návratu transakce případně označí příznak vlákniny a spustí synchronizaci na pozadí.
5. Pokud kontext stále žije, zavře kartu s NutritionCardResult(recorded=true).

Katalogový insert je **před transakcí události**, takže do ní nepatří. MealDao.insertMeal je obyčejné vložení; zdejší komentář „or find existing“ neodpovídá volané implementaci. Místní název nemá unikátní omezení. Opakování po chybě události může proto přidávat další předlohy, i když konzumace nevznikla. Nosný test prokázal pořadí volání; skutečný rollback Drift nebyl spouštěn. FIND-D3-408.

Odeslání serveru se nečeká. Asynchronní chyba sync se jen zapíše do debug výstupu a nezmění místní úspěch. Chybějící registrace služby je jiná, podmíněná chyba: může být zachycena až po návratu transakce a zabránit vrácení výsledku. Běžná aplikace službu registruje.

Navazující živá obrazovka použije [společnou nabídku dávky](rychle-pridani.md). Karta potraviny sama MealInsightCard neotevírá. Jídlo už v této chvíli bylo zapsáno; zrušení pozdějšího návrhu je nemaže.

## Jen přidat do katalogu

Druhá metoda vloží stejnou předlohu, ukáže potvrzení a vrátí recorded=false. Nevytváří jídelní událost, její UUID ani frontu událostí; sama nespouští okamžitou synchronizaci.

Katalog se později odesílá běžnou synchronizací, která vyhledává aktivní místní předlohy bez serverId a vynechá položky čekající na rozhodnutí o obnovení. Samotná absence fronty události tedy neznamená, že se předloha nikdy nesynchronizuje.

Čas v katalogovém výsledku vzniká až po dokončení vložení. Je to čas návratové struktury, nikoli evidovaná konzumace.

## Změny během čekání

Obě tlačítka jsou při saving zakázána, ale pole gramáže zůstává editovatelné. Metody nemají samostatnou ochranu proti opakovanému vstupu. Při dvou přímých souběžných voláních první dokončení může nastavit _saving=false, zatímco druhé stále čeká. Test neprokazuje, kolik fyzických klepnutí propustí skutečný Flutter mezi vykresleními. FIND-D3-409.

Živiny se zachytí před prvním await; množství pro událost a návrat se čte později. V kontrolovaném scénáři začátek s 100 g a 20 g sacharidů, změna na 200 g během insertMeal, vedly k události s množstvím 200 g a snímkem 20 g sacharidů. Katalog přitom dostal původních 100 g. Stejný rozpor gramáže a sacharidů může nést výsledek přidání do katalogu. FIND-D3-406.

AccountScope.userId se čte až uvnitř následné transakce události. Změna účtu během předchozího čekání proto může poslat událost pod novou identitou. Tato metoda neporovnává generaci ani původního uživatele; předmětem testu byla syntetická změna scope, nikoli skutečný přepnutý účet. FIND-D3-407.

## Zavření a chyby

Spodní panel nemá vlastní PopScope ani vypnutí isDismissible/enableDrag během ukládání. Místní Flutter má obě volby ve výchozím stavu true. Dispose uvolní pouze textový kontrolér.

Po odpojení UI může rozběhnutá metoda dál vložit událost, frontu a spustit sync. Kontrola mounted zabrání až vrácení výsledku nebo hlášce. V takovém případě se nemusí uskutečnit navazující nabídka dávky, přestože jídlo už vzniklo. FIND-D3-410.

Chyba při živém kontextu zobrazí lokalizovanou větu s textem výjimky. Finally odemkne živý State. U katalogové akce se po úspěchu zobrazí potvrzení; záznam jídla úspěch předává hlavně návratovou strukturou.

## Časová platnost

Aktuální tok předává výsledek rodiči; stará větev otevírající dávku ze zavíraného kontextu se v příručce nepoužívá. Git dokládá tuto změnu 23. září, parser porce 25. září, výživové snímky v zářijovém balíku, štítky BLS 1. října a úpravy barev 7. října. [Matice vydání](../zmeny/vydani.md) odděluje zdroj, sestavení a instalaci.
