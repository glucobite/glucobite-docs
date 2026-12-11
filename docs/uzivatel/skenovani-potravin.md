# Skenování potravin

[Uživatelská příručka](README.md) · [Rychlé přidání](rychle-pridani.md) · [Karta potraviny](karta-potraviny.md) · [Platnost verzí](../zmeny/vydani.md)

Skenování hledá veřejnou potravinu podle čárového kódu a otevře její kartu. Samotné namíření kamery ještě nezapisuje jídlo ani inzulin. O záznamu rozhodnete až na [kartě potraviny](karta-potraviny.md), kde také zkontrolujete název, složení a množství.

Popsaný novější skener používá knihovnu ZXing po změně RUN4-ZX z run5. Druhé sestavení APK 1.42.0+56 vzniklo 31. října 2026 ve 20:52 a majitel hlásí jeho instalaci 1. listopadu v 08:35. Následovalo APK 1.43.0+57, postavené 3. listopadu ve 22:43 a hlášené jako instalované 4. listopadu v 07:16. Starší APK do 1.41.0+55 používalo dřívější knihovnu se svítilnou v horní liště; historické rozdíly jsou v postupu označené. Sestavení ani hlášení instalace nenahrazuje skutečný kamerový průchod na telefonu.

Skener potřebuje přístup ke kameře; zvuk nenahrává ani neukládá soubory. Zdrojový manifest odebírá také oprávnění mikrofonu a čtení/zápisu úložiště přinesená závislostmi. První sestavení 1.42.0+56 bylo po projektovém hlášení o čtení úložiště zrušeno a neopustilo počítač. Projekt pro druhé sestavení uvádí shodu 29 oprávnění s 1.41 a pro novější 1.43 dochovaný souhrn G7 „shoda 30“. U APK 1.42.0+56 i 1.41.0+55 dokumentace položkový seznam přečetla přímo z archivního souboru: 29 oprávnění, kamera ano, mikrofon ani čtení či zápis úložiště ne. Souhrn pro 1.43 zůstává jen údajem projektu; rozdíl čísel neprokazuje přidané oprávnění; G7 navíc nekontroluje vlastnosti zařízení `uses-feature`. APK 1.46.0+60, které majitel používal od 12. listopadu 2026, má podle stejného, nezávisle zopakovaného čtení 31 oprávnění: navíc dvě oprávnění Health Connect, ke čtení glykémie a ke čtení dat na pozadí; kamera zůstává a mikrofon ani úložiště nepřibyly. U předchozího APK 1.46.1+61 i u APK 1.46.2+62 nainstalovaného 17. listopadu 2026 uvádí projekt kontrolu G7 „oprávnění beze změny“; jejich položkový seznam dokumentace nečetla. [Podrobnosti a trvající mezery oprávnění](../technika/skener-potravin.md#skener-opravneni) zůstávají oddělené od doložené instalace.

Rozlišení vlastního limitu a výpadku externí databáze vyžaduje backend U7-1b; stav sestavení a instalací posuzujte podle [evidence vydání](../zmeny/vydani.md).

## Otevření a běžný postup

**Než začnete:** potřebujete přihlášenou aplikaci, telefon se zadní kamerou a povolený přístup aplikace ke kameře. Bez spojení se hledá jen v údajích uložených v telefonu.

1. V rychlém přidání zvolte **Skenovat**. Otevře se obrazovka **Naskenovat čárový kód**. Při prvním použití se telefon může zeptat na přístup ke kameře; povolte jej.
2. Namiřte zadní kameru na čárový kód výrobku. Rámeček a nápověda „Namiřte kameru na čárový kód produktu“ jsou jen vodítko; kód se čte z celého záběru. Svítilnu ve starším APK do 1.41.0+55 přepnete ikonou v horní liště, v novějším zdrojovém chování po RUN4-ZX tlačítkem skeneru nahoře uprostřed. Tlačítko chybí, pokud telefon svítilnu skeneru nenabídne.
3. Po přečtení kódu se zobrazí „Hledám produkt...“. Dokud se tento pokus nedokončí, aplikace další kód nezpracuje. Nečitelný nebo poškozený kód žádnou hlášku nevyvolá; skener zkouší dál.
4. Je-li potravina nalezena, otevře se její karta. Zkontrolujte, že název, porce i výživové údaje odpovídají výrobku, který chcete použít. Ve starším APK do 1.41.0+55 se kamera pod kartou zastaví; v novějším zdrojovém chování běží dál, ale další kódy se do zavření karty nezpracují.
5. Po zavření karty bez výsledku se skenování obnoví. Zůstane-li stejný kód v záběru, karta se může otevřít znovu; odkloňte kameru. Pokud karta vrátí výsledek provedené akce, skener se zavře a předá jej rychlému přidání. Případnou návaznou nabídku dávky řeší až tato nadřazená obrazovka.

Kód identifikuje produkt, nikoli velikost snědené porce. Údaj na 100 g a skutečně zvolená gramáž jsou odlišné hodnoty. Význam polí, neznámých hodnot a původu údajů vysvětluje [karta veřejné potraviny](karta-potraviny.md).

Rámeček je vizuální pomůcka a neomezuje oblast, v níž se kódy rozpoznávají. Pokud je v záběru více kódů, zpracuje se jen jeden; který, určuje knihovna rozpoznávání. Kód jde k vyhledání přesně v podobě, v jaké jej knihovna přečetla. U kódů UPC-A a UPC-E vrací knihovna ZXing třináctimístnou podobu s úvodní nulou; zda je dřívější verze četla stejně, ověřené není.

## Odkud pocházejí zobrazené údaje

Při dostupném spojení se telefon vždy pokusí zeptat serveru, i když má výrobek již uložený. Server však může použít svou vlastní databázi; „odpověď serveru“ neznamená nové přečtení etikety ani zaručenou aktuálnost všech hodnot.

| Situace | Výsledek v telefonu |
|---|---|
| Server vrátí použitelnou potravinu | Otevře se její karta a telefon se pokusí uložit údaje pro příště. |
| Není spojení a výrobek je uložený | Otevře se karta místních údajů s datem uložení. |
| Server výrobek nenajde, telefon jej má | Otevře se místní karta s datem a vysvětlením, že server výrobek nyní nenašel. |
| Server označí odpověď za nutnou k obnově | Telefon ji nepřebere a zkusí vlastní uloženou hodnotu. |
| Vlastní limit je vyčerpán nebo externí databáze nedostupná, telefon výrobek má | Otevře se uložená karta s datem; samostatná hláška o přetížení se při tomto nálezu neukazuje. |
| Není použitelný výsledek ani uložená hodnota | Zobrazí se zpráva odpovídající důvodu neúspěchu. |

Datum „uloženo dne“ označuje poslední uložení dané kopie do telefonu. Není datem spotřeby, ověření výrobcem ani zárukou aktuálnosti složení. Skener nemá vlastní maximální stáří, po jehož překročení by uloženou kopii odmítl.

Nepodařený zápis do místní paměti nezabrání otevření právě získané serverové potraviny. Samotná otevřená karta proto nepotvrzuje, že bude výrobek příště dostupný bez spojení.

## Když se potravina neotevře

**Bez spojení:** zpráva říká, že výrobek s daným kódem není uložený v telefonu. Neříká, že neexistuje ve veřejné databázi. Zkuste sken znovu po obnovení spojení nebo se vraťte k ručnímu zadání.

**Nenalezený výrobek:** server neposkytl použitelnou potravinu a telefon nemá zálohu. Zkontrolujte kód a případně použijte ruční zadání. Aktuální větev U7-1b již odlišuje nedostupnost externí databáze pomocí 503. Neúplná odpověď výrobku, například bez požadovaného názvu, ale stále nemusí dát použitelný nález.

**Přetížená databáze:** v nové větvi U7 se zobrazí „Databáze výrobků je teď přetížená. Zkuste to prosím za minutu, nebo zadejte hodnoty ručně.“ Stejná zpráva označuje buď vyčerpaný vlastní limit serveru, nebo nedostupnost odpovědi Open Food Facts. Z jejího textu nelze oba důvody odlišit a nelze z něj dovodit neexistenci výrobku. Zůstává naplánovaná na osm sekund; běžné nenalezení či nedostupnost na čtyři sekundy.

Volba **Zadat ručně** zavře skener a vrátí vás na předchozí obrazovku. Sama neotevírá vyplněný formulář a nevytvoří záznam. Na předchozí obrazovce pokračujte běžným [ručním zadáním](rychle-pridani.md).

Po nenalezeném výsledku skener po dvou sekundách uvolní kód k dalšímu zpracování. Není zde automatické čekání přesně jednu minutu ani časovač nového serverového dotazu. Pokud ponecháte kód stále před kamerou, další záchyt může vyvolat další pokus.

## Chyba a opakování

Při neočekávané chybě se může ukázat obecná zpráva s podrobností chyby. Poslední kód pak zůstane blokovaný proti opakování; jiný kód projde. Ve starším APK do 1.41.0+55 může po selhání karty zůstat zastavená i kamera. Zavřete skener a otevřete jej znovu. Pouhé ponechání stejného kódu před kamerou nemusí pokus obnovit.

Odchod z obrazovky během hledání zabrání následnému otevření karty z této obrazovky. Již zahájené načtení a uložení do místní zálohy ale může dokončit práci i po odchodu. Pozdější klepnutí na akci staré zprávy již zavřený skener znovu neovládá.

<a id="kamera-se-nespusti"></a>
## Když se kamera nespustí

**V kódu repozitáře po RUN4-ZX** se místo náhledu zobrazí karta s ikonou přeškrtnutého fotoaparátu a důvodem:

| Text na kartě | Co znamená | Co udělat |
|---|---|---|
| „Aplikace nemá přístup ke kameře…“ s tlačítky **Otevřít nastavení** a **Zadat ručně** | Telefon aplikaci přístup ke kameře nedal. | **Otevřít nastavení** otevře nastavení aplikace v telefonu; povolte kameru. Po návratu skener zavřete a znovu zvolte **Skenovat**, stejná obrazovka se sama nespustí. Nebo zvolte **Zadat ručně**. |
| „Kamera se nespustila (telefon žádnou nenabídl nebo neodpověděla včas)…“ | Kamera se do 15 sekund neohlásila. Spustí-li se později, karta zmizí. | Chvíli počkejte, případně skener zavřete a otevřete znovu, nebo zvolte **Zadat ručně**. |
| „Kamera se nespustila… (Důvod: …)“ | Jiná chyba kamery; text v závorce je technický popis z telefonu. | Skener zavřete a otevřete znovu, nebo zvolte **Zadat ručně**. |

**Zadat ručně** zavře skener bez záznamu a vrátí vás do rychlého přidání, kde pokračujete běžným [ručním zadáním](rychle-pridani.md).

**Ve starším APK do 1.41.0+55** tato karta není. Při odepřeném přístupu nebo poruše kamery se ukáže jen ikona chyby s obecnou anglickou větou, bez důvodu a bez tlačítek. Vraťte se zpět, přístup ke kameře povolte v systémovém nastavení aplikace a skener otevřete znovu, nebo pokračujte ručním zadáním.

Chování systémového oprávnění, kvalita rozpoznávání, svítilna a vzhled na skutečném telefonu nejsou zde doložené telefonním průchodem.

## Jak byl návod ověřen

Původní rozhodovací funkce a obsluha skenu prošly 96 izolovanými kontrolami. Ty ověřily také pozdní návraty, zrušení karty, selhání místního uložení a blokování stejného kódu po chybě. Kamera, síť, databáze a navigace byly nahrazeny řízenými objekty; skutečné snímání, zápis jídla ani návrh dávky se nespouštěly. Části s kamerou ZXing a kartou „kamera se nespustila“ jsou popsané jen podle zdrojového kódu; na telefonu ani emulátoru je tato dokumentace neověřila.

Podrobné vztahy, hranice a odkazy na funkce uvádí [technický průchod skenerem](../technika/skener-potravin.md).
