# Nejnovější HbA1c v Kartě pacienta

[Technika](README.md) · [Uživatelský postup](../uzivatel/karta-pacienta.md) · [Laboratorní evidence](laboratore-a-dokumenty.md) · [Úplná reference souhrnu](../reference/mobile/nejnovejsi-hba1c.md)

Nahoře v záložce Hodnoty je čtecí karta „HbA1c — nejnovější hodnota“. Spojuje výběr ze serverových laboratorních řádků a posledního místního bodu HbA1c v profilu. Záznamy zůstávají ve dvou evidencích; souhrn žádný z nich neopravuje, nekopíruje ani neslučuje.

## Výběr jednoho výsledku

Z laboratorního seznamu bere pouze test_code po ořezu a změně na malá písmena rovný hba1c. Potřebuje nenull číslo a parsovatelné taken_at. Uvnitř tohoto seznamu vyhraje nejnovější přesný okamžik; shodné okamžiky ponechají první řádek. Jednotka se pouze ořízne. Chybějící jednotka je prázdný text.

Místní profil dodá Hba1cDao.getLatest: nejnovější measuredAt po vyřazení syncStatus=deleted. Dotaz nevyžaduje stav synced. Tato karta tedy nedokládá, že místní profilový bod už došel na server. Profilový bod se zde označí jednotkou %.

Pokud jsou oba kandidáti známí, převedou se jejich časy na místní kalendářní den telefonu. Novější den vyhraje; stejný den dává vždy přednost laboratorní Kartě pacienta, i kdyby profil měl pozdější hodinu. Je-li jeden kandidát neznámý, použije se druhý; žádný kandidát znamená null. Nejde o porovnání číselných velikostí ani průměr. Procenta a mmol/mol se nepřepočítávají. Hodnota a jednotka se zobrazují tak, jak je tato větev přijala.

Příklad pouze pro výběr: laboratorní bod 50 mmol/mol ráno a profilový 6,8 % večer stejného místního dne vedou na laboratorní bod. Profilový bod následujícího dne vyhraje. Tato dvě čísla se tím neprohlašují za navzájem ekvivalentní ani klinicky vhodná. Nula přijatá v mapě se nestává chybějícím údajem. Tady není kontrola fyziologického rozsahu, budoucnosti ani maximálního stáří.

## Načtení a neznámý profil

První načtení LabsPage postupně čeká na katalog markerů, laboratorní výsledky, dokumenty a potom profilový DAO. Když selže některý dřívější serverový krok, stránka skončí v celkové chybě; místní profil není samostatnou offline náhradou celé Karty pacienta. Chyba samotného profilu se zachytí a nezhodí jinak načtenou stránku.

Ruční obnova Hodnot nejprve zkusí profil a teprve potom obnoví serverové výsledky. Úspěšný zápis výsledků do State vyvolá překreslení. Pokud vzdálené čtení selže, profilová pole již mohla být změněná, ale tato větev po nich samostatný setState nevolá; ukáže hlášku o neúspěšném načtení. Helper profilu sám žádné překreslení neprovádí.

| Situace | Co karta sděluje |
|---|---|
| Oba zdroje načtené, žádný bod | Výslovně chybí hodnota v obou evidencích |
| Profil nešel zjistit a není známá laboratorní hodnota | Pomlčka a informace o nedostupném profilu; netvrdí prázdnost obou zdrojů |
| Laboratorní hodnota je známá, profil nedostupný | Známá hodnota i vysvětlení omezeného výběru |
| Profil je jediným známým bodem | Hodnota s jednotkou % a označením Pacientský profil |

Formát čísla používá celé číslo bez desetiny nebo jednu desetinu s pevnou čárkou. Datum je místní den, měsíc a rok. Lokalizují se názvy a vysvětlení, nikoli tento pevný číselný formát. Karta je bez vlastní akce klepnutí; vstup či opravu provádí odpovídající evidence.

## Důkaz a meze

Původní výběr, formátování a build souhrnné karty byly vykonané se syntetickými řádky a záznamovými widgety. Původní načítací metody měly výslovný RAM DAO, repository a State. Místní časové pásmo nosiče je uvedené v důkazu; neprokazuje všechny možné přechody pásma nebo letního času. Neproběhl skutečný Flutter render, provozní dotaz, synchronizace ani klinické posouzení. [Přesný rozsah](../vyvoj/overeni-dokumentace.md#overeni-hba1c-iob-souhrny).
