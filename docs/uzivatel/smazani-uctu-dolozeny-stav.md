# Smazání účtu — co aplikace skutečně provede

Technické podrobnosti jsou v [technické kapitole](../technika/smazani-uctu-dolozeny-stav.md), názvy hlavních částí implementace v [mobilní referenci](../reference/mobile/smazani-uctu-dolozeny-stav.md) a obecná práce s účtem v [Účet a data](ucet-a-data.md).

Funkci najdete v **Nastavení → Moje data → Nevratně smazat účet a všechna data**.

## Než budete pokračovat

Chcete-li si ponechat serverový ZIP, spusťte a skutečně dokončete samostatný export na obrazovce Moje data ještě před smazáním. Hlavní varování export samo nespustí.

Aplikace může před hlavním varováním nabídnout uložení karantény z jiného serveru a odložených záchran Syai. Tato nabídka není úplným přehledem všech neodeslaných záznamů aktuálního účtu. Když její zdroj nelze přečíst, současný tok nemá zvláštní stav „nevíme“ a pokračuje.

## Potvrzení smazání

Hlavní varování vyjmenovává dopad na alarmy a upozornění, historii, podklady pro lékaře a naučené dávkování. Nezobrazuje počty neodeslaných záznamů a nemá přímé tlačítko pro ZIP ani uložení všech neodeslaných dat.

Pro pokračování uživatel zadá potvrzovací slovo `SMAZAT` a své heslo. Teprve potom mobil požádá server o nevratné smazání účtu.

## Co znamená úspěšná hláška

Po úspěchu serveru se aplikace pokusí best-effort odstranit lokální data a odhlásí uživatele. Některý lokální krok může selhat a část serverových souborů může čekat na dočištění. Hláška o úspěchu proto není technickým důkazem, že v témže okamžiku nezůstalo žádné reziduum.

Karanténa z jiného serveru uložená uvnitř aktuální lokální databáze není součástí vyjmenovaného wipe. U Syai se smažou pouze soubory, jejichž názvy aplikace zachytila před potvrzením smazání.
