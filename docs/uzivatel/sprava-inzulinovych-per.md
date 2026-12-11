# Správa inzulinových per, náplně a jehly

[Inzulin a pera](inzulin-a-pera.md) · [Zásoby](zasoby.md) · [Ruční zápis dávky](../technika/rucni-zapis-davky.md)

Stránka **Inzulínová pera** spravuje uložené konfigurace a orientační evidenci náplně a jehly. Klepnutí na pero otevře úpravu. Samo nevybírá aktivní pero pro příští podání, nespouští NFC ani nezapisuje dávku.

Tento postup je ověřený čtením současného kódu. Nový průchod na telefonu, NFC a snímky nejsou provedené. [Platnost vydání](../zmeny/vydani.md) se vede samostatně.

## Příprava a otevření

Přihlaste se do vlastního účtu a připravte správné označení fyzického pera a jeho obsahu. Pro načtení nebo změnu serverového mapování typu a skladový odečet je potřeba internet. Místní úprava konfigurace a následná serverová záloha jsou různé kroky; samotné uložení není potvrzení zálohy.

1. Otevřete **Menu → Inzulínová pera**.
2. Vyčkejte na načtení. Stránka nemá vlastní tlačítko pro obnovení ani zvláštní chybovou větev počátečního načtení. Pokud kolečko přetrvává, vraťte se a otevřete stránku znovu; po opakovaném selhání pokračujte [diagnostikou](diagnostika.md).
3. Bez per uvidíte **Žádná pera nejsou nakonfigurována** a **Přidat pero**. Při neprázdném seznamu je přidání dole pod kartami.
4. U každého pera zkontrolujte **Název**, typ, **Pen ID** a případně **Model pera**. Dále může být odhad zbývajících U a údaj jehly.

Název pomáhá rozlišení, Pen ID zajišťuje místní přiřazení konfigurace. U pera přidaného bez načtení ukazuje popsaný novější zdrojový stav místo technického manual-… text **přidáno ručně (bez NFC)**; uložené ID se tím nemění. [Doložená vydání run5/run6](../zmeny/vydani.md#run5-nenasazeno) už uvádějí instalace 1.42.0+56 a 1.43.0+57; samotná instalace neprokazuje průchod touto obrazovkou ani čtení fyzického pera. Barva není typ inzulinu. Seznam zvlášť odlišuje modrou; jiné uložené barvy mohou v jeho malém kolečku vypadat šedě. Zkontrolujte proto také název a ID.

Oznámení náplně nebo jehly vás může přivést na tento seznam. Neotevře automaticky konkrétní pero ani nezaznamená jeho výměnu. Vyberte správnou kartu a pokračujte úpravou.

## Přidání a skutečné čtení pera

**Přidat pero** otevře samostatný průvodce. Podrobný postup modelu, typu, barvy, náplně a NFC je v [přidání pera](inzulin-a-pera.md#přidat-pero). Do správy se vraťte po dokončení. Úspěšné dokončení obnoví seznam i nabídky typů a názvů; zrušení průvodce samo nový výsledek do seznamu nepotvrzuje.

Tato stránka nemá tlačítko **Skenovat**. Běžný NFC import má [vlastní postup](inzulin-a-pera.md#načíst-dávky-přes-nfc). Rozlišujte uložení konfigurace, vložení dávek ze skenu, přepočet náplně a serverové potvrzení. Ani označení modelu **NovoPen Echo Plus** v nastavení samo nedokládá úspěšné fyzické čtení tohoto modelu.

## Úprava názvu, modelu a obsahu

1. Klepněte na kartu správného pera. V dialogu je zobrazené **Pen ID**; v tomto editoru se nemění.
2. V poli **Název** upravte označení. Zadejte neprázdný text; prázdné jméno může dialog pouze zavřít bez uložení.
3. V **Model pera** vyberte **Nevím**, **NovoPen 6** nebo **NovoPen Echo Plus** podle skutečného pera. Text upozornění u Echo Plus je aplikační rada ke čtení pera, nikoli nové ověření vašeho zařízení.
4. Vyberte **Rychlý (rapid)** nebo **Pomalý (bazální)** podle obsahu (v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71); starší APK psalo **Pomalý (long)**). Tento editor nabízí tyto dvě volby; nejde o podání dávky ani změnu dříve uložených řádků historie.
5. U rychlého pera zkontrolujte **Název dávky pro IOB**. Výchozí je jméno tohoto pera. Další názvy pocházejí z nedávné historie rychlých dávek a jsou pouze nabídkou; samotné zobrazení názvu neprokazuje obsah tohoto pera.
6. V **Typ inzulínu (pro IOB výpočet)** vyberte skutečný typ. Nabídka obsahuje Fiasp / Faster Aspart, NovoRapid / Aspart, Humalog / Lispro, Apidra / Glulisine, Lyumjev / Ultra-rapid Lispro a Jiný rychlý inzulín. **Nevyplněno (auto-detekce)** ponechá místní podtyp nevyplněný a zahájí odstranění příslušného serverového mapování.
7. V **Krok pera (pro „Na pero“)** zkontrolujte **0,5 U** nebo **1 U**. U nenastaveného kroku se zobrazí předvolba podle modelu. Úprava modelu nesmaže již výslovně zvolený krok. Tato volba patří zaokrouhlenému řádku „Na pero“, nemění základní výpočet návrhu.
8. Barvu upravte sdíleným voličem podle [návodu barvy](inzulin-a-pera.md#barva-a-obnova-pera). Potvrzení barevného editoru ještě není uložení celého pera.
9. Nakonec stiskněte **OK**. **Zrušit** běžné neuložené změny konfigurace zahodí; zvláštní mez výměny jehly je níže.

Při prvním příslušném otevření může vyskočit **Sedí typ inzulinu u per?**. Prohlédněte seznam a zavřete jej pomocí **Sedí**. Toto tlačítko typ neopravuje ani neověřuje fyzický obsah. Změnu udělejte klepnutím na konkrétní pero. Přehled se nemusí znovu ukázat po každé změně pera nebo účtu.

Chybějící či neznámý rychlý podtyp může v seznamu vypadat jen jako **?**. Nespoléhejte na červené zvýraznění. Starý text dialogu o pevných DIA 240/300 min není popisem všech současných osobních parametrů; jejich význam vysvětluje [IOB](../medicina/iob.md).

Serverové mapování používá vybraný název, nikoli samotné Pen ID. Více per se stejným názvem proto může sdílet mapovací klíč. Po přejmenování a změně typu zkontrolujte následnou hlášku; samotný změněný odznak není potvrzení serveru. **Uloženo ✓** potvrzuje úspěšnou cestu mapování. Hláška **Typ inzulínu uložen lokálně. Synchronizace se serverem se nezdařila…** znamená oddělený neúspěch. Opakované potvrzení musí odpovídat skutečnému požadovanému nastavení; nemažte a znovu nevytvářejte dávku kvůli této hlášce.

## Náplň: odhad, práh a výměna

1. V editoru zapněte **Hlídat zbývající inzulín**. Chybějící hodnoty mohou dostat předvolby 300 U plné náplně a 50 U prahu. Tyto hodnoty nejsou měřením ani potvrzením objemu vašeho pera.
2. Přečtěte **Zbývá: … / … U**. Grafický proužek a barvy se vztahují k evidovanému prahu, ne ke klinickému posouzení. Zobrazené celé U mohou být zaokrouhlené.
3. U **Upozornit při:** nastavte posuvníkem vlastní zásobní práh. **Doporučit** převezme odhad z dosavadních dávek stejného typu. Pokud není kladný odhad, tlačítko je neaktivní. Nejde o doporučení dávky inzulinu.
4. Při skutečné výměně zvolte **Náplň vyměněna**. Otevře se **Vyměnit náplň**. V poli **Objem náplně (U)** zadejte známou kladnou hodnotu a potvrďte vnitřní **OK**. Vnější dialog nyní ukazuje novou náplň jako plnou a datum výměny.
5. Má-li se pouze opravit odhad nynějšího zůstatku, zvolte **Upravit zbývající**. Zadejte známé **Zbývající inzulín (U)** a potvrďte. Nula je pro korekci přípustná; datum výměny se tím nemění. Korekce není výměna náplně a sama neodečítá skladovou položku.
6. Ověřte konečné údaje a stiskněte hlavní **OK** celého pera. Vnitřní číselné potvrzení samo konfiguraci neuloží. **Zrušit** hlavního dialogu rozpracovanou náplň zahodí bez odečtu skladu.

Číselný dialog přijímá i desetinnou čárku. Neplatný text může dialog zavřít bez změny a bez vlastní chybové hlášky. Horní objemové meze a správnost čísla formulář spolehlivě nedokládá; před hlavním potvrzením údaj zkontrolujte. Ručně opravený zůstatek se zde automaticky neomezuje na plný objem.

Orientační **≈ … dávek / ≈ … dní** vychází z místních nesmazaných neprostřikových dávek stejného typu v posledních 30 dnech, nikoli jen z tohoto fyzického pera. Počet dnů v dělícím základu není vždy 30. Předpověď se zaokrouhluje dolů a při chybě či nedostatku dat může chybět nebo zůstat starší. **Doporučit** používá vlastní zásobní rezervu aplikace. Není to zjištění skutečného objemu ani záruka, jak dlouho náplň vydrží.

### Co se stane se zásobami

Po úspěšném místním uložení výměny může aplikace odečíst jednu náplň z první odpovídající položky **Zásob** podle typu rychlý/pomalý. Nevybírá zde značku podle podtypu nebo názvu pera. Bez odpovídající zásoby může výměna proběhnout bez skladového dialogu. Více výměn potvrzených uvnitř jednoho neuloženého editoru se vede jako jeden příznak výměny, ne jako několik samostatných skladových operací.

Při úspěchu se ukáže **Odečteno ze zásob** s vráceným množstvím a případným odhadem dní. **OK** tento výsledek pouze zavře. Při chybě **Zásobu inzulínu se nepodařilo odečíst** použijte její **Zkusit znovu**. Tento pokus zachová klíč téže operace a již vybrané ID zásoby; nové zapsání výměny by vytvořilo novou operaci. Pokud se první pokus nedostal ani k výběru položky, může opakování výběr provést teprve potom.

Skladový zápis, odpověď, obnovení zrcadla pro monitor a doručení upozornění jsou rozdílné výsledky. Při nejisté odpovědi zkontrolujte také [Zásoby](zasoby.md). Již uloženou konfiguraci pera znovu nepřepisujte jako další výměnu jen proto, že následný skladový krok selhal.

## Jehla a připomínka

1. V editoru zapněte **Hlídat jehlu**. Uvidíte **Vpichů: … / …**.
2. U **Vyměnit po:** měňte připomínkový limit tlačítky minus/plus. Ovladače nabízejí 1 až 30; výchozí hodnota aplikace je 4. Je to nastavení připomínky, nikoli odborné schválení opakovaného používání jehly.
3. Při zaznamenání skutečné výměny zvolte **Jehla vyměněna**. Pracovní počet se nastaví na 0 a datum na nynější čas. Neotvírá se další potvrzovací dialog.
4. Dokončete hlavní **OK** pera a po návratu ověřte čítač. Oranžová značí dosažení nastaveného limitu; nepotvrzuje skutečné doručení připomínky.

U této akce je důležitá mez: **Jehla vyměněna** se již před hlavním uložením pokusí zrušit připomínku jehly a její odložení. Následné **Zrušit** zahodí konfiguraci počtu, ale toto zrušení připomínky nevrátí. Pokud jste akci stiskli omylem, znovu otevřete správné pero, zkontrolujte skutečný evidovaný stav a potvrďte požadované nastavení. Nevydávejte zrušení dialogu za úplný návrat všech účinků.

Zapnutí hlídání bez předchozího data může přiřadit aktuální čas, aniž samo vynuluje počet. Počet záznamů navíc není přímé měření skutečných vpichů do těla. [Technický popis](../technika/napln-a-jehla-jadro.md) vysvětluje jeho původ.

## Automaticky rozpoznat prostřik

V témže editoru je **Automaticky rozpoznat prostřik**. Výchozí stav je vypnuto. Zapnutí, limit i časové okno upravte podle [samostatného vysvětlení prostřiků](inzulin-a-pera.md#automaticky-rozpoznat-prostřik). Změna ovladače jen upraví draft a uloží se po hlavním potvrzení pera. Ukládání tohoto nastavení probíhá odděleně od samotné konfigurace; jeho chyba může přijít až po úspěšném zápisu pera.

Tato stránka samotná neklasifikuje nové záznamy a nepřepočítá fyzickou dávku. Skutečná klasifikace patří k importu nebo historii. Pravidlo je vlastní odhad aplikace, nikoli měření, kam inzulin odešel.

## Dávky neznámé velikosti

[Podrobný výklad uchování a rozlišení neznámých záznamů](../technika/pero-nezname-davky-uloziste.md) doplňuje tento postup.

Nad seznamem může být karta **Dávky neznámé velikosti**. U položky se zobrazuje jméno pera, případně samotný serial, a původní čas. Tato položka není 0 U dávka v místní historii a sama nepřispívá do IOB.

- **Doplnit** otevře ruční formulář s původním časem. Množství ani typ se z neúplného záznamu nepřebírají: formulář může začít na 1 U a rychlém typu. Před uložením zkontrolujte známý skutečný údaj, typ a čas. Otevření ani zrušení formuláře dávku nevytvoří. [Podrobný ruční zápis](../technika/rucni-zapis-davky.md) rozlišuje místní uložení od synchronizace.
- Po místním uložení se samostatně zkusí označit neúplný záznam za vyřešený. Při chybě tohoto kroku může položka zůstat otevřená, přestože dávka už je uložená. Než doplníte znovu, ověřte historii.
- **Nebyla to dávka** změní stav položky bez dalšího potvrzení a bez zdejšího **Vrátit**. Nevytváří náhradní číselnou dávku. Při chybě úložiště může položka zůstat; tato karta nemá vlastní chybovou hlášku.

Prázdná karta může být skrytá, ale při chybě čtení může také vypadat jako prázdná. Není to důkaz úplné historie. Časová okna importu a výstrahy IOB nejsou filtry této karty. Aplikační varovný text u neznámé velikosti má vlastní význam; neznámá velikost neznamená, že se podání nestalo.

### Varování u aktivního inzulinu a návrhu

Na Přehledu, Korekci nebo kartě návrhu se může objevit **V posledních 6 h je dávka neznámé velikosti — IOB může být vyšší.** Toto varování má jiné okno než výše uvedený seznam všech otevřených položek. Samo množství IOB ani návrh dávky nepřepočítává.

1. Před použitím **Doplnit** ověřte v Deníku, zda jste skutečnou dávku již nezapsali.
2. Tlačítko otevře ruční zápis pro nejnovější položku varovného seznamu a předá její čas. Velikost ani typ z neúplného záznamu nezná; zkontrolujte a vyplňte skutečný údaj.
3. Formulář potvrďte pouze pro skutečně chybějící zápis. Jeho zrušení samo dávku nevytváří.
4. Po návratu se varování znovu načte. U více otevřených položek může zůstat viditelné i po vyřešení jedné. Pokud označení položky selhalo po úspěšném zápisu dávky, nejprve ověřte již uložený řádek a neopakujte zápis jen kvůli varování.

Současný zdroj obnovuje varování také po návratu z pozadí se společným časovým omezením. Bez nového načtení nemá vlastní odpočet do zmizení po šesti hodinách. Výchozí úložiště může chybu čtení předat jako prázdný seznam, takže ani zmizení varování nedokládá úplnou historii. [Technické časové hranice a chyby](../technika/prehled-dotazy-a-varovani.md#upozornění-na-neúplnou-dávku-a-doplnit).

## Uložení, návrat a chyba

Během potvrzování hlavním **OK** už pole neměňte a vyčkejte. Dvě akční tlačítka se mohou vypnout, ale ostatní pole a systémové zavření tím nejsou spolehlivě uzamčené. Pozdější změna draftu během čekání může oddělit uloženou konfiguraci od navazujícího mapování či skladu.

Hláška **Pero se nepodařilo uložit — nic se nezměnilo, zkuste to znovu.** je obecný text. Může se použít také při chybě odděleného nastavení prostřiku po uložení pera; sama tedy neprokazuje, že se žádný krok nezapsal. Nejprve zkontrolujte konfiguraci a teprve potom opakujte požadovanou změnu. Vynulování starého neodečteného množství je další samostatný pokus, jehož neúspěch nemusí hlavní potvrzení zastavit.

Hlavní **OK** není společné potvrzení serverového typu, zálohy, skladu a doručení připomínek. Zavření stránky již zahájené síťové kroky nevrací zpět. Po návratu zkontrolujte kartu i případnou následnou hlášku.

## Smazání a obnova konfigurace

1. U správného pera klepněte na ikonu s popiskem **Smazat**.
2. V dialogu **Smazat?** zkontrolujte jméno.
3. **Zrušit** akci opustí. **Smazat** zahájí odstranění a dialog se hned zavře; nečeká na úložiště ani serverové potvrzení a nenabízí místní **Vrátit**.
4. Ověřte výsledek seznamu. Historické dávky a otevřené neúplné položky se touto akcí automaticky nemažou. Nejde o vymazání fyzické paměti pera nebo o obecné odpojení všech dat.

Odstranění z konfigurace se pokouší odstranit i místní nastavení automatického prostřiku. Samostatně se zkouší serverové smazání zálohy. Při výpadku se stará serverová kopie může při pozdější obnově znovu objevit. Na této stránce není tlačítko **Obnovit**. Serverová obnova jinde pracuje jen při úplně prázdném místním seznamu a má další omezení popsaná v [barvě a obnově pera](inzulin-a-pera.md#barva-a-obnova-pera).

Před dalším použitím obnovené konfigurace zkontrolujte identitu, obsah, model a krok. Místní úspěch není potvrzením správnosti fyzického pera nebo úplné serverové zálohy.

[Úplná technika této stránky](../technika/inzulinova-pera-stranka.md) a [reference 149 definic](../reference/mobile/inzulinova-pera-stranka.md) uvádějí přesné větve a zdrojový rozsah. Nové snímky, nový čtenář a zařízení zůstávají samostatným ověřením.

[Plán obrazových ukázek](../media/sprava-inzulinovych-per.md). Scénáře zatím nejsou pořízené snímky.
