# Prohlédnout konkrétní jídlo a jeho okolí

[Uživatelská příručka](README.md) · [Deník a opravy](denik.md) · [Historie jídla](historie-jidla.md) · [Výklad grafu](../medicina/graf-vyskytu.md)

**Výskyt jídla** ukazuje jednu konkrétní konzumaci s jejím časem, porcí a okolními událostmi. Katalogová předloha může mít více takových výskytů. Tato obrazovka slouží k prohlížení a nic sama neukládá.

## Otevřít správný záznam

V **Deníku klepněte na hlavní řádek jídla**. Stejný detail otevřete z části **Historie** katalogového jídla nebo z historie v kartě návrhu dávky. Přehled s listováním zobrazuje stejný obsah pro postupně vybrané výskyty.

V hlavičce ověřte název, datum, čas a množství. Čas se zobrazuje v místní zóně telefonu. Známé živiny představují uložený snímek dané konzumace; pozdější změna předlohy v katalogu zde sama nevytváří nový snímek.

Fotografie může pocházet přímo z této konzumace, nebo jako náhradní obrázek z katalogové předlohy. Samotný obrázek proto nestačí k určení záznamu. Chybějící fotografie neznamená chybějící jídlo.

## Číst Události v okně

Seznam zahrnuje období **1 hodina před jídlem až 4 hodiny po něm**. Vybrané jídlo je zvýrazněné jako **toto jídlo**. Ostatní jídla, dávky a léčby hypo jsou seřazené od nejstarší události.

Zobrazená dávka patří do časového okolí. Nemusí být přiřazená právě k tomuto jídlu. Seznam obsahuje také pomalý inzulin a označené prostřiky; tyto záznamy se v křivce aktivního rychlého inzulinu neuplatňují stejně jako běžný bolus.

Text **pre-bolus** zde vzniká podle času před jídlem, nikoli podle vámi potvrzeného účelu dávky. Ve starší verzi 1.41.0+55 jej dostane každá dávka podaná víc než pět minut před jídlem, i pomalý (dlouhodobý) inzulin. Novější zdrojově popsaná verze ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) píše pre-bolus jen u rychlého inzulinu; u pomalého ukáže jen „X min před jídlem“. Týká se to tohoto seznamu Události v okně; časový text dávky pod jídlem v Deníku se nezměnil. Podobně **při jídle** připouští časovou toleranci: u dávek rychlého inzulinu (ve starší verzi 1.41.0+55 u všech dávek) téměř šest minut na obě strany, u ostatních událostí téměř dvě. Přesný čas události čtěte vpravo v řádku.

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

U novější léčby hypo může řádek ukázat samotné číslo, například **2.0**, bez původního slova „tableta“. Nepovažujte je automaticky za gramy sacharidů. Jednotku, poznámku a skutečný záznam ověřte v [Deníku](denik.md) a [léčbě hypo](lecba-hypo.md).

Okno vychází z dat dostupných v telefonu. Není důkazem úplné serverové historie. Jídla a léčby mají navíc limit 500 záznamů každého typu v okně; běžné zobrazení případné omezení neoznámí.

## Číst Průběh CGM + IOB

Nula časové osy označuje vybrané jídlo. Vlevo od ní je předcházející hodina, vpravo následující čtyři. Hodinové popisky jsou relativní, nikoli běžný čas dne.

- **Zelená křivka** používá levou osu glykémie v mmol/l.
- **Přerušovaná křivka v barvě aplikace** používá pravou osu IOB v jednotkách inzulinu.
- Svislá zelená značka je vybrané jídlo, modrá další jídlo, jantarová dávka a červená léčba hypo.

Každá křivka má jiné měřítko. Jejich průsečík neznamená, že se glykémie rovná množství aktivního inzulinu. Barevné pásmo zde používá pevné hranice 3,9 a 10 mmol/l; samotný graf tím nepotvrzuje vaše osobní nastavení cíle.

IOB je místní odhad přepočítaný pro tehdejší časy z dostupných dávek **s právě aktivními parametry aplikace**. Není to uložená kopie tehdejšího návrhu ani serverového výpočtu. Při změně parametrů může nově otevřený historický graf vypadat jinak; samotná stránka neukazuje jejich verzi. Význam odhadu rozvádí [IOB](../medicina/iob.md).

Text dávky přímo v grafu je zaokrouhlený na celé jednotky. Například 1,5 U může být označeno 2 U a 0,4 U jako 0 U. Přesnější množství čtěte v seznamu nad grafem nebo v původním záznamu. Značka sama nerozlišuje prostřik.

Graf nemá dotykové okno s přesnou hodnotou bodu. Spojuje také měření oddělená dlouhou mezerou a nerozlišuje v této sérii všechny původy glykémie. Hladká spojnice tedy nedokládá nepřetržité měření jedním senzorem. Velmi nízké nebo vysoké hodnoty mohou ležet mimo číselný rozsah osy; nespoléhejte jen na vzhled křivky pro přečtení krajního čísla.

## Když chybí data nebo je graf starý

Hláška **Žádná CGM data ani IOB v tomto okně** může být zobrazena i vedle seznamu událostí. Znamená prázdnou řadu glykémie a nulový odhad IOB, nikoli vymazání jídla, pomalého inzulinu nebo prostřiku.

Při chybě načtení se nemusí zobrazit ani částečně dostupný graf. Vraťte se, ověřte stav [synchronizace](synchronizace.md) a výskyt znovu otevřete. Tato stránka nemá vlastní tlačítko opakovaného načtení.

Po synchronizaci, úpravě času události nebo změně IOB parametrů detail zavřete a znovu otevřete. Otevřená obrazovka tyto změny automaticky nesleduje. Před porovnáváním více výskytů vždy zkontrolujte datum, čas a množství v hlavičce.

## Opravit nebo smazat událost

Vraťte se do **Deníku a hlavní řádek jídla podržte**. Tím otevřete **Upravit jídlo**, kde jsou změna času/porce a odstranění s potvrzením. Klepnutí otevírá tento přehled. [Návod Deníku](denik.md) vysvětluje místní uložení a následnou synchronizaci.

Úprava katalogové předlohy má samostatný [postup](detail-jidla.md). Nezaměňujte ji s opravou konkrétní konzumace.

Ověřeno proti celému modulu a 76 izolovaným kontrolám původní logiky. Nový telefonní průchod a snímky nebyly provedeny. [Technický popis](../technika/vyskyt-jidla.md) uvádí zdroje dat a meze; dostupnost popisuje [matice vydání](../zmeny/vydani.md).
