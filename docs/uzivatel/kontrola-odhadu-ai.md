# Zkontrolovat sacharidy z odhadu AI

[Uživatelská příručka](README.md) · [Ruční zadání](jidlo-bez-katalogu.md) · [Karta návrhu](karta-navrhu.md) · [Katalog](katalog-jidel.md) · [Platnost vydání](../zmeny/vydani.md)

Obrazovka **🤖 Odhad AI — zkontrolujte** odděluje odpověď asistenta od uložení jídla a nabídky dávky. Samotné přijetí odpovědi ještě jídlo nezapisuje. AI může mít nesprávně rozpoznané potraviny, množství či výživové údaje; kontrolujte je podle toho, co skutečně jíte, a dostupných údajů o potravině.

## Položky a porce

U každé použitelné položky vidíte název, množství s jednotkou a sacharidy pro právě zadané množství. Změnou **Porce** se výživové hodnoty přepočítají. Použít lze čárku i tečku; platná porce je 0,01–2000 v uvedené jednotce. Jednotka se na této obrazovce nepřepíná.

Zaškrtnutí určuje, zda položka patří do zapsaného jídla. Vylučujte pouze části, které skutečně nechcete zahrnout. Pokud zahrnutá položka uvádí **sacharidy neznámé**, celkový údaj nelze potvrdit. Neznámé neznamená nulu. Pokud tuto část opravdu jíte, doplňte popis v rozhovoru nebo použijte **Zadat sacharidy ručně** s ověřeným celkovým množstvím.

Neplatná položka zůstane viditelná s větou, že má neplatné hodnoty a nepočítá se do součtu. Tato obrazovka nezobrazuje podrobný technický důvod každého odmítnutí. Ostatní platné položky lze potvrdit i vedle takového řádku; před potvrzením proto zkontrolujte, že se v součtu neztratila část skutečně snědeného jídla.

## Celkové sacharidy

Velké číslo **Sacharidy celkem** je součet zahrnutých položek po přepočtu porcí. Každá hodnota i výsledný součet se zaokrouhlují na desetinu gramu. Když některá zahrnutá hodnota chybí, zobrazí se místo čísla pomlčka s vysvětlením. Potvrzení je možné jen při známém součtu větším než 0 a nejvýše 500g a bez chyby některého pole porce.

Označení **(odhad)** se ukazuje při fotografii talíře nebo při příslušném označení názvu některé položky. Může zůstat i po odškrtnutí označené položky. Samotná nepřítomnost tohoto štítku není potvrzením správnosti hodnot.

Pole porce zobrazuje nejvýše dvě desetinná místa. Původní hodnota od AI může být přesnější. Pokud přepíšete pole přesně podle jeho zaokrouhleného zobrazení, sledujte nově vypočtený součet; může se tím změnit skutečně použitá porce.

## Potvrzení jídla

1. Zkontrolujte všechny zahrnuté části, jejich porce a výsledný součet.
2. Zkontrolujte **Čas jídla**. Přebírá se ze začátku postupu Jídlo s AI, tedy před čekáním na odpověď. Volbou času upravíte hodinu a minutu v přeneseném kalendářním dni.
3. Rozhodněte o volbě **Uložit do katalogu na příště**. Zde je předem zapnutá. Více zahrnutých částí se ukládá jako jedna společná předloha s množstvím 1 porce; jediná část zachová svou porci a jednotku.
4. Klepněte na **Sacharidy souhlasí → spočítat dávku**. Teprve nyní se zapisuje jídlo. Na kartu se předává stejný potvrzený součet, bez dalšího násobení porcí.
5. Na navazující kartě si všimněte označení **🍽️ Sacharidy: odhad AI, potvrzeno vámi** a pokračujte podle [návodu ke kartě návrhu](karta-navrhu.md).

Volitelný zápis do katalogu je samostatný. Odmítnutí katalogové položky, duplicita názvu nebo neúspěšné spojení pro katalog mohou doprovázet úspěšný zápis snědeného jídla. Přečtěte si hlášku a zkontrolujte obě místa podle potřeby. Existující položka se stejným názvem se touto importní cestou automaticky nepřipojí k novému výskytu jako ověřená shoda.

Karta dávky se nabídne jen při splnění společných podmínek, zejména spojení a času jídla. Pokud se nenabídne, aplikace vysvětlí proč; jídlo tím nepřestává být zapsané. Zrušení karty dávky jídlo nemaže.

## Když potvrzení nejde

| Co vidíte | Jak pokračovat |
|---|---|
| Neznámé sacharidy zahrnuté položky | Ověřte podklady; upravte popis pro AI nebo zadejte celkové sacharidy ručně. Pokud položku nejíte, odškrtněte ji. |
| Není zahrnutá žádná položka | Zahrňte skutečně snědenou část nebo se vraťte k zadání. |
| Chyba čísla porce | Zadejte úplné kladné číslo v povoleném rozsahu. |
| Chyba porce zůstává u odškrtnuté položky | Současné provedení ji stále započítává do blokace. Položku dočasně zaškrtněte, opravte porci a případně znovu odškrtněte. |
| Neplatné řádky nebo žádná použitelná položka | Zpět se vraťte k rozhovoru a upřesněte zadání, případně zvolte ruční zadání. |
| Chyba po klepnutí na potvrzení | Než akci zopakujete, zkontrolujte Deník a případně katalog. Část zápisu mohla již uspět. |

Návrat zpět před potvrzením nic neukládá. Rozběhnutý zápis se však samotným odchodem z této stránky neruší. Podrobné oddělení katalogu, výskytu a synchronizace najdete v [technické kapitole](../technika/rychle-jidlo.md).

## Rozsah ověření

Text a 77 izolovaných kontrol společného dokumentačního ověření vycházejí z aktuálního zdrojového kódu. Nejde o ověření kvality skutečné AI odpovědi, klinické převzetí ani nový průchod na telefonu. Stav sestavení a instalace uvádí [přehled vydání](../zmeny/vydani.md).
