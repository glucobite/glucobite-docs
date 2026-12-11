# Místní úklid po smazání účtu

[Technická příručka](README.md) · [Přesná rozhraní dialogů](../reference/mobile/uklid-po-smazani-uctu-dialogy.md) · [Karanténa a přenos neodeslaných záznamů](neodeslane-prenos.md)

Tato kapitola popisuje samotnou nabídku úklidu a její datový souhrn ze zdroje z 5. listopadu 2026. Nepotvrzuje smazání serverového účtu ani skutečné uložení nebo odstranění souboru. Při posudku se neotevřela databáze, uživatelské soubory ani aplikace.

## Co nabídka zjišťuje

Funkce nejprve sestaví počet karanténních položek a dvě skupiny jmen záchrany Syai. Karanténa a její přenos mají vlastní dosavadní kapitolu; zde se jejich algoritmy znovu neposuzují. Datový objekt má final pole, ale předané seznamy nejsou hluboce zmrazené. Spojení čitelných a nečitelných jmen vytváří nový seznam a zachovává pořadí i duplicity.

Známá nula se liší od neznámého počtu. Při chybě čtení dostupné DB zůstane počet null, což podmínka „nic nezbylo“ nepovažuje za nulu. Když DB vůbec není dostupná, zdroj zde nastaví počet 0. Při chybě čtení záchrany mohou zůstat prázdné seznamy bez samostatného příznaku neúspěchu. Prázdný souhrn proto není úplný důkaz prázdného disku nebo úspěšného čtení všech zdrojů.

Volitelné `db` a `zachranaSyaiDir` s hodnotou `null` používají náhradní zdroj; neznamenají výslovný zákaz přístupu. Nadřazená funkce si závislosti vybere před smyčkou, ale vnořené načtení může při `null` znovu použít své náhrady.

## Tři volby a druhé potvrzení

1. Ponechání zbytků uzavře první dialog a funkce vrátí false.
2. Uložení otevře existující nabídku exportu. Po jejím dokončení se zbytky znovu načtou a nabídka se může opakovat. Pouhé dokončení této pomocné funkce s návratovým typem `Future<void>` nedokládá úspěšné uložení souboru.
3. Volba smazání otevře druhý potvrzovací dialog. Potvrzení true vede k pokusu o úklid. False nebo null vrátí smyčku k první nabídce.

Oba dialogy mají `barrierDismissible=false`: nejdou zavřít kliknutím na jejich pozadí. Samotný tento parametr nezakazuje každý návrat nebo programové uzavření navigační route. Neznámá nebo null volba prvního dialogu vede k false. Tlačítka sama pouze předají řídicí hodnotu do Navigator.pop; skutečné pomocné funkce volá nadřazená funkce.

## Co znamená výsledek

False může znamenat ponechání zbytků, podle souhrnu prázdný stav nebo ztrátu připojeného kontextu před dalším krokem. True znamená potvrzený a normálně dokončený pokus o úklid, nikoli jistotu úplného smazání. Chyba DB mazacího volání je zachycena a započte se jako 1. Návratovou int hodnotu mazání záchrany funkce přičte; nejde o nově ověřený počet všech nesmazaných DB řádků.

Je-li kontext stále připojený, funkce se pokusí přes dostupný `ScaffoldMessenger` zobrazit zprávu podle toho, zda je výsledný součet nula. I při nenulovém součtu pak funkce vrátí true. Výjimka z exportu, mazání záchrany nebo vytvoření dialogu se v tomto těle obecně nezachytává a může se propagovat. Po úklidu ztracený kontext potlačí zprávu, ale nezmění už větev návratu true.

## Rozsah tohoto posudku

Je popsáno 13 nových zdrojových rolí a třináct neprovedených příkladů. Dvě collection-for pro rozdělení jmen a seznam textových částí jsou data či výrazy, nikoli další funkce. Staré role karanténního pruhu, pomocné funkce exportu, skutečné úložiště, celý tok smazání účtu a běhové testy se neobnovovaly. Vlastní primární čtení pokrývá jen nově vložený úsek a nezbytné deklarace a volací místo. Texty lokalizačního katalogu se tímto znovu neschvalují.
