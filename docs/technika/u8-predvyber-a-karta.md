# U8: předvýběr jídla, vstupní cesty a označení karty

[Technická příručka](README.md) · [Tok Jídla s AI](jidlo-s-ai.md) · [Rychlé přidání](rychle-pridani.md) · [Karta návrhu](karta-navrhu.md) · [Reference změn](../reference/mobile/u8-predvyber-a-karta.md)

Tento modulový doplněk uzavírá předání mezi novým postupem U8 a existujícími obrazovkami. Platnost odpovídá aktuálnímu [zdroji a doloženému vydání](../zmeny/vydani.md). Nezavádí jinou kalkulačku dávky.

## Otevření z nabídky

Trasy /meal-ai a /meal-manual se jmenují meal-ai a meal-manual a patří do první větve StatefulShellRoute vedle Přehledu a běžného QuickAdd. Vytvářejí JidloSAiPage a JidloBezKataloguPage bez extra údajů. Proto čas zachytí initState cílové stránky. Přístup nadále podléhá společnému přesměrování podle přihlášení a dokončení průvodce; samotné přidání těchto cest bránu neobchází.

[Upravitelná nabídka plus](nabidka-akci.md) používá stejné konstanty cest. Její mapování bylo ověřeno samostatně v U10. Číselné pořadí callbacků v inventuře se přidáním cest posunulo; U9 přihlašovací callbacky zůstaly při přezkumu samostatně zachované.

## QuickAdd s předvýběrem

QuickAddPage má dva nezávislé nullable vstupy: predvybraneJidlo a casJidla. Při vytvoření provideru vznikne QuickAddCubit s repository a userId současného AccountScope. Pokud je jídlo zadané, zavolá se selectMeal; potom případný updateEventTime. Čas lze předat i bez předvýběru a naopak. Defaulty zachovávají původní prázdný výběr a čas Cubitu.

SelectMeal nastaví jídlo a jeho výchozí porci/jednotku. Předaný objekt se tu znovu nevyhledává podle ID ani neověřuje jeho serverová aktuálnost. Nejde o uložení jídla; další validace, snímek potvrzení a práce s výskytem zůstávají v [běžném rychlém přidání](rychle-pridani.md).

## Příznak potvrzeného odhadu

MealInsightCard.show přijímá sacharidyOdhadAi, standardněfalse. Předá jej widgetu karty. Výpočetní Cubit dostává dosavadní mealId, portions, carbsGrams a mealEventLocalUuid; nový příznak není argumentem loadSuggestion. Kontrola obou hodnot příznaku se stejným vstupem zachytila totožný výpočetní požadavek.

Při true hlavička vloží řádek **🍽️ Sacharidy: odhad AI, potvrzeno vámi**. Přímá kontrola AI odhadu jej nastaví po potvrzení součtu. Běžná cesta z katalogu jej automaticky neodvozuje z původu katalogové položky. Nepřítomnost štítku tak sama nevypovídá o tom, zda někdy v minulosti vznikla předloha pomocí AI.

USDA upozornění a AI řádek jsou nezávislé. Hlavička může mít žádný, kterýkoli jeden nebo oba. AI text používá lokalizaci, velikost 13, váhu 600 a onPrimaryContainer. Byla ověřena volba barevného tokenu, nikoli skutečný kontrast a čitelnost vykreslených témat.

Zobrazená porce v hlavičce se nadále formátuje na jedno desetinné místo; tím se nemění číslo předané výpočtu. Modální list si zachovává vypnuté tažení, povolený dismiss a stávající ochrany v obsahu karty.

## Ověření

25/25 izolovaných kontrol vykonalo původní konstrukci QuickAdd, oba nové route callbacky a vybrané původní metody karty včetně hlavičky a textu AI. Widgety, providery, navigace a Cubity byly výslovné RAM nosiče. Ověřuje se pořadí a předání hodnot, nikoli skutečný Flutter render, router engine, SQL, účet nebo výpočet dávky. Zbylé dříve popsané uzly dvou upravených souborů byly zachované až po ověření původního SHA a shodného runtime tokenového zápisu.
