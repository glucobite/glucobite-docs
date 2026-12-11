# Technický tok detailu výskytu a katalogového repository

[Technická příručka](README.md) · [Legacy detail s CGM a IOB](../reference/mobile/detail-vyskytu-jidla-cgm-iob.md) · [Repository katalogu](../reference/mobile/katalog-jidel-repository.md) · [Běžný záznam jídla](../uzivatel/vyskyt-jidla.md)

Vlastník: mobilní jídla a místní data. Stav kontroly: zdrojově ověřeno 26. října 2026, průchod aplikací nebo databází se zde neprováděl. Stav sestavení, instalace a nasazení vymezuje [evidence vydání](../zmeny/vydani.md).

## Detail výskytu

`MealEventRow` → route builder → `MealDetailPage` → `initState` → `_load` → lokální `GlucoseReadingDao` a `InsulinDoseDao` → inkluzivní viditelné okno + širší IOB vstup → `_MealContext` → `FutureBuilder` → hlavička, dávky, CGM/IOB graf.

Vytvoření widgetů a grafových callbacků je synchronní. DAO čtení je asynchronní a sekvenční. Výpočet IOB je lokální vzorkování; síť ani zápis zde nejsou. Současná historie běžně otevírá jinou stránku `MealOccurrencePage`, proto registrovanou route nelze vydávat za potvrzený aktuální uživatelský vstup.

## Katalogové repository

`configureDependencies` → singleton `MealRepositoryImpl` → doménové rozhraní → DAO stream/get → mapovací callback řádek→entita → Quick Add nebo výchozí katalog. Offline hranice tohoto souboru končí u lokální DAO vrstvy. Synchronizaci, serverové potvrzení, tombstone a fotografie realizují jiné komponenty a tento zdroj je nezaručuje.

## Vazba 61 identit

Celkem 61 raw ID tvoří 9 tříd, 8 konstruktorů, 20 metod, 1 lokální funkce a 23 callbacků. Každý callback má vlastní význam u původního raw ID a současně vazbu na lexikálního vlastníka; role se nepřičítá jako další identita.

## Z čeho vychází načítání a IOB

`GlucoseReadingDao.getByTimeRange` filtruje `isDeleted=false` a obě časové hranice včetně, řadí vzestupně. `InsulinDoseDao.getByTimeRange` má stejné filtry, ale vrací sestupné časy; detail si svůj nový viditelný seznam řadí vzestupně. CGM a dávky se nečtou v jedné snapshot transakci. Nejprve se dokončí CGM, pak se přečte `IobCalculator.oknoMin`, potom se dokončí dávky.

`oknoMin` je maximum DIA aktivní tabulky, nejméně 300 minut. `calculateIob` používá implicitní účetní parametry nebo záložní tabulku, přesnou variantu zaokrouhlí na jednu desetinu U. Vyřazuje prime, ne-rapid a dávky budoucí vůči příslušnému vzorku; per-dose subtype má prioritu před dalšími možnostmi. Detail sám neodebírá změny parametrů ani nezobrazuje vlastní upozornění na jejich nenačtení. Model a jeho klinická validita jsou samostatný již popsaný kontrakt, nikoli nová metoda tohoto grafu.

## Model grafu není nové měření

CGM `timestamp.difference(mealTime).inMinutes` zkrátí čas na celé minuty, hodnotu `value` nepřepočítá. Nastavení osy clampuje odvozené meze, nikoli vstupní CGM body. Po rozšíření zahrnuje alespoň 3,4…10,5 mmol/l a minimální rozpětí 4; při prázdném CGM je 3…12. Pevné pásy mají hranice 3,9 a 10.

Maximum IOB se hledá foldem se začátkem 0. Pro maximum menší než 1 je pravý rozsah 1 U, jinak 1,2násobek maxima. Převod je `y_left = cgmMin + (iob/iobMax)*(cgmMax-cgmMin)` a pravé popisky používají jeho inverzi. Obě operace jsou pouze prezentační transformace již spočteného IOB. Zdroj neprovádí vlastní kontrolu numerické konečnosti vstupů.

Knihovní callbacky mají konkrétní pozdější vyvolávající API: `FutureBuilder.builder`, `FlGridData.getDrawing*`, `SideTitles.getTitlesWidget`, `VerticalLineLabel.labelResolver`. Lexikální vlastník callback zaregistruje; není tím vždy jeho přímým runtime vyvolávačem. Vodorovná mřížka s intervalem 2 negarantuje vyvolání callbacku právě na 3,9. Vlastní ID callbacku se zachovává i při tomto překryvu rolí.

## Životnost, chyby a provozní meze

`initState` vytvoří jediný Future. Stránka nemá refresh/retry, DB stream, `didUpdateWidget` ani odběr změn IOB parametrů. Flutter `FutureBuilder` při dispose zneplatní svou callback identitu; tím se neprokazuje zrušení původního DAO dotazu. GetIt/DAO/výpočetní chyby přejdou do Future a chybové větve UI. Dokončení Future samo nevyvolává vlastní `setState` této stránky.

Repository nemá vlastní zavírání DB, serverové potvrzení ani obnovu katalogu po účtu. V běžné injekci je registrované, výchozí seed však zůstává vypnutým komentářem. Neexistenci jiného explicitního externího klienta nelze odvodit jen z textového scanu; dokumentace proto říká „aktivní caller nebyl nalezen“, ne „metodu nelze zavolat“.

Úplné individuální reference: [legacy detail 45](../reference/mobile/detail-vyskytu-jidla-cgm-iob.md) a [repository 16](../reference/mobile/katalog-jidel-repository.md). Pro běžného uživatele platí [výskyt jídla](../uzivatel/vyskyt-jidla.md). Tato technická reference vedle běžné cesty popisuje i registrovanou legacy stránku.
