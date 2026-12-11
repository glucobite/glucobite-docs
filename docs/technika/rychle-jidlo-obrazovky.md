# Formuláře rychlého jídla a předání kartě návrhu

[Technická příručka](README.md) · [Jádro zápisu](rychle-jidlo.md) · [Výpočet sacharidů](../medicina/sacharidy-rychleho-jidla.md) · [Ruční návod](../uzivatel/jidlo-bez-katalogu.md) · [Kontrola AI](../uzivatel/kontrola-odhadu-ai.md) · [Reference](../reference/mobile/rychle-jidlo-obrazovky.md)

Vlastník: mobil / jídlo a nabídka dávky. Platnost: současná implementace U8 podle [evidence vydání](../zmeny/vydani.md). Tři moduly oddělují vstup člověka, potvrzení odhadu a následné otevření existující MealInsightCard. Samy nezavádějí nový výpočet inzulinu.

## Ruční formulář

JidloBezKataloguPage zachytí čas při initState, nebo převezme explicitní cas z AI postupu. Výchozí jednotka je porce, katalog vypnutý. Čtyři textové controllery se uvolní v dispose; odchod nezruší běžící Future zápisu.

Uložení nejprve ověří název, sacharidy a porci. Prázdný název vznikne z lokalizovaného Jídlo HH:MM; neprázdný projde vycistitNazev. Prázdné sacharidy mají vlastní chybu, ostatní neplatnosti společnou větu o rozsahu 0<g≤500. Parser přijímá desetinnou čárku/tečku, nikoli exponent, znaménko nebo neúplný zlomek. Porce je při prázdném poli 1, jinak 0,01–2000. Vstupní sacharidy se nezaokrouhlují ani nenásobí porcí; i0,001g je kladný platný vstup této větve.

Chyby se zapíší společně do stavu a před writerem vracejí metodu. Při platnosti se nastaví _ukladam a zavolá zapsatRucne. Zápisová výjimka při mounted odblokuje opakování a ukáže nutritionError; odpojená stránka již nic nezobrazuje. Po úspěchu se ukáže katalogová hláška, posoudí nabídka dávky a teprve poté se bez čekání vyžádá maybePop(true). Busy na úspěšné cestě zůstává true, takže přímé druhé uložení se ignoruje.

## Stav formuláře během čekání

U ručního formuláře zámek vypíná katalogový checkbox a ukládací tlačítko. Textová pole, změna jednotky a časový callback tento zámek nepoužívají. Název, sacharidy a číselná porce se pro kartu drží v lokálních proměnných před await, zatímco jednotka a čas se po návratu writeru čtou znovu ze stavu. To může vytvořit rozdíl mezi uloženým eventem a následující kartou.

V řízeném původním toku se event ukládal s jednotkou porce a časem 12:34:56. Během čekání původní callback změnil jednotku na g a čas na 12:30. Karta následně dostala g/12:30, zatímco event zachoval porce/12:34:56. Při změně na 11:00 se karta kvůli stáří nenabídla, ačkoli event původně vznikal jako čerstvý. Důkaz se týká řídicích metod a callbacků s RAM čekáním, ne skutečně naměřeného časování telefonu.

## Kontrola AI odhadu

InitState projde návrh přes rozebratNavrhAi. Neplatné řádky zachová v _radky, do _polozky vloží pouze platné a vytvoří pro ně controllery porcí. Výchozí _doKatalogu je true. Porce v controlleru je formátovaná na dvě desetinná místa, objekt však zachovává původní přesnost. Například 0,014porce s20g se zobrazí jako 0,01, ale součet je stále 20g; přepsání na zobrazených 0,01 pak dá 14,3g.

Změna porce ukládá chybu, ale při neplatném textu zachová poslední číselnou hodnotu. _chybaPorce prochází všechny platné řádky bez filtru zahrnuta. Odškrtnutí chybného řádku tedy samo neumožní potvrzení a současně vypne jeho pole; je nutné jej znovu zahrnout, opravit a případně vyloučit. _jeOdhad se také dívá na všechny platné položky, takže značka odhadu může zůstat i po vyloučení jejího nositele.

Neplatný raw řádek dostane v UI obecnou lokalizovanou větu, nikoli detail RadekOdhadu.chyba. Do součtu nevstupuje a sám neblokuje potvrzení ostatních platných řádků. Zahrnutý řádek s neznámými sacharidy naopak součet blokuje. Tyto dvě situace musí uživatelský výklad rozlišovat.

## Co přesně potvrzení uloží

Potvrzení má bránu busy/chyby porcí a dále chybu/absenci součtu. Zahrnuté položky vytvoří jedno jídlo: u jediné jméno, porce a jednotka zůstávají; u více se názvy spojí a použije 1 porce. Sacharidy jsou přesně potvrzený součet. Kcal, bílkoviny, tuky, vláknina a hmotnost se sčítají samostatně a při jediném null zůstává celé příslušné makro neznámé.

Volitelný katalogový kandidát vznikne před writerem. Když jeho vlastní validace neprojde, jídlo může být přesto zapsané a UI vysvětlí neuložení katalogu. Výsledek importu, zápis eventu a synchronizace zůstávají [oddělené operace](rychle-jidlo.md). AI karta dostane mealEventLocalUuid, sacharidyOdhadAi=true a stejný součet; případné importní serverové ID se zde nepředává jako localMealId.

Při ukládání AI kontrola vypíná porce, zahrnutí, čas, katalog a potvrzení. Již otevřený časový dialog však po návratu kontroluje mounted, nikoli znovu busy; celkové souběhy nad skutečnou navigací nejsou touto izolovanou zkouškou převzaté.

## Chyba může přijít po uložení

Oba formuláře zachytávají chyby writeru. Původní výchozí callback sync je neasync uzávěr `() => getIt<SyncService>().sync()`. Pokud vyhodí ještě před vrácením Future, původní writer chybu propustí po eventovém commitu. Původní ruční UI následně odblokovalo ukládání a další pokus vytvořil druhé UUID i druhý event. To potvrzuje dosažitelnost nálezu 559 z výchozího adapteru při syntetickém synchronním selhání závislosti; nejde o tvrzení, že běžný SyncService tuto chybu právě vykazuje v provozu.

Chyby po návratu writeru, například zjištění spojení nebo otevření karty, už neleží v catch zápisu. Mohou se šířit po úspěšném uložení a ponechat _ukladam=true. Proto hláška ani neotevřená karta samy nejsou důkazem absence jídla. Před opakováním je potřeba ověřit Deník a případnou katalogovou předlohu.

## Společné rozhodnutí nabídnout dávku

Předání vždy používá decideBolusOffer s hasServerId=false. Pořadí je offline, příliš staré jídlo, přítomnost kladných sacharidů. Stáří se vyhodnocuje přes celé minuty:60min59s ještě projde,61min již vrací tooOld. Budoucí čas tato brána samostatně nezakazuje. Samotná brána nevaliduje konečnost či horní mez sacharidů; ty se řeší před ní.

Neúspěšný verdikt vyvolá společnou lokalizovanou hlášku a kartu neotevře. Při offer se předá MealInsightCard.show s mealId=0, explicitními carbsGrams, porcí/jednotkou, časem, UUID a případnou lokální PK. Nedochází k novému násobení sacharidů. Callbacky onConfirm/onCancel jsou prázdné, protože jídlo již existuje; vlastní práce karty s dávkou má samostatnou implementaci.

Časový picker zachová year/month/day vstupního DateTime, ne automaticky dnešek, a vytvoří nový lokální DateTime s vybranou hodinou/minutou a nulovými sekundami. hhmmRychle naopak pro zobrazení provede toLocal a doplní nuly. Rozdíl je významný, pokud by caller předal UTC datum.

## Ověření

77/77 izolovaných kontrol vykonalo původní stavové metody obou formulářů, ruční časový a jednotkový callback, celý výživový výpočet, writer a předávací modul. DAO/transakce, State, navigace, zjištění spojení a karta jsou explicitní RAM nosiče. Nepoužil se skutečný Flutter render, SQLite engine, síť, účet, fotografie ani výpočet dávky. Vizuální stromy byly přečtené a mají vlastní popis, nikoli tvrzený vykonaný widgetový test.
