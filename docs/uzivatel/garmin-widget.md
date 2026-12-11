# Widget GlucoBite v hodinkách

[Připojení hodinek](garmin-parovani.md) · [Zdroje dat](zdravi-a-zdroje.md) · [Technický průchod](../technika/garmin-widget.md) · [IOB](../medicina/iob.md)

Widget má dva směry práce. Z hodinek odesílá dostupné údaje o pohybu a tělesných metrikách. Ze serveru stahuje glykémii, IOB a vybrané statistiky pro zobrazení. Úspěch jednoho směru není automaticky úspěchem druhého.

## Dostupnost a ovládání

Manifest widgetu **1.30.1**, který majitel hlásil na hodinkách od 26. 10. 2026, uvádí sedm modelů: Venu Sq 2, fēnix 8 43/47 mm, fēnix 8 Solar 47/51 mm, fēnix 8 Pro 47 mm a nově **vívoactive 6**; minimální API zůstává Connect IQ 5.0. Projektový doklad z 25. října 20:33 uvádí sestavení **7/7 modelů**. Majitel 26. října hlásí instalaci widgetu 1.30.1 a Face 0.2.1 na vívoactive 6; dvě fotky dokládají přechod a obsah widgetu, ne všechny deklarované modely. Novější verze 1.31.0 má v manifestu 69 modelů. Projekt ji 17. 11. 2026 sestavil pro sedm modelů výchozí sady a majitel ji 18. 11. 2026 ráno nahrál na své vívoactive 6. Sedm modelů je výchozí sada sestavovacího skriptu, ne celý seznam manifestu. [Postup přípravy správného modelového souboru](../instalace/garmin-widget.md) a [matice vydání](../zmeny/vydani.md) rozlišují sestavení, přenos a kontrolu na hodinkách.

Mezi stránkami přecházejte akcí další/předchozí podle ovládání hodinek. Widget používá akce pro dotyková i tlačítková zařízení. Akce výběru vykoná to, co ukazuje spodní řádek stránky. Zpět z vedlejší stránky vrací k první stránce; na první stránce předává návrat systému.

První spuštění vede přes [párování](garmin-parovani.md). Současná verze widgetu nemá nastavení aplikace v Garmin Connectu pro ruční vkládání kódu. Starší textové zmínky takové záložní cesty nejsou návodem pro aktuální sideloadovanou sestavu.

## Glykémie, IOB a krátký náhled

První stránka zobrazuje glykémii, jednotku, trendovou šipku a stáří měření. Hodinky přebírají výsledek ze serveru; nejsou přímo čtečkou CGM senzoru. Stáří se průběžně zvyšuje i bez nového spojení.

| Stav | Význam |
|---|---|
| Čerstvé měření | Stáří nejvýše 15 minut a server je neoznačil za zastaralé. |
| Starší číslo | Více než 15 minut; jde o starý podklad, i když jej hodinky právě stáhly. |
| Skryté číslo / bez dat | Po více než 60 minutách se hodnota skryje; samostatně existuje odpověď serveru „žádná CGM data“. |
| Neznámé stáří | Hodinky nedostaly použitelný údaj o stáří; číslo se neoznačí za čerstvé. |

Barvy glykémie vycházejí z mezí poslaných serverem. Pokud meze nepřišly, má widget náhradní hodnoty 3,9/10 mmol/l nebo 70/180 mg/dl. Barevná hodnota není alarmový zvuk ani potvrzení jeho doručení.

IOB má vlastní stáří: počítá se doba od stažení výpočtu, nikoli stáří posledního měření glykémie. Widget křivku inzulinu sám průběžně nepřepočítává. Do 15 minut může být výpočet označený jako čerstvý, poté zastaralý a po více než hodině skrytý jako **IOB ?** či **IOB neaktuální**. `IOB --` označuje chybějící údaj; není to nula jednotek. Čas poslední dávky je jiný údaj než stáří IOB.

Krátký náhled v seznamu hodinek (*glance*) používá stejný uložený podklad a stejná pravidla stáří. Potvrzené čerstvé IOB menší než 0,05 U může být v náhledu vynecháno jako nula po zaokrouhlení; nejistý nebo starý údaj se za potvrzenou nulu nevydává. Možnost průběžného síťového obnovení náhledu závisí na možnostech zařízení.

Ve zdroji widgetu **1.31.0** se IOB, které se nevejde vpravo vedle čísla a šipky, zkusí nejprve bez jednotky a potom vlevo dole. Někdy uvidíte pouze štítek **IOB**: otevřete plný widget a zkontrolujte hodnotu i její stáří. U mimořádně malé plochy může pravý údaj o stáří vytlačit i tento levý štítek. **Chybějící řádek IOB tedy sám neznamená nulu.** Nápis „načítám“ označuje plánovaný pokus o obnovu, ne potvrzené přijetí dat; při nedostatku místa jej může nahradit dolní IOB. Platnost konkrétní instalované verze ověřte ve [vydání](../zmeny/vydani.md).

Při přesném stáří 15 minut je údaj ještě čerstvý, pokud mu čerstvost neodebral server; při přesné hodině už je zastaralý, ale samotná hodinová hranice jej ještě neskryje. Skrytí nastane až po více než hodině. U neznámého stáří měření není číslo čerstvé a jeho zbývající viditelnost se řídí dobou od přijetí odpovědi. [Přesné rozlišení časů](../technika/garmin-zobrazeni.md#snapshot-a-casy).

## Všech 19 stránek

| Strana | Obsah a akce |
|---|---|
| 1 Glykémie / Párování | Hodnota, šipka, IOB, stáří a dostupný čas bolusu; výběr obnovuje data nebo otevře potvrzení čekajícího účtu. |
| 2 Statistiky | Rozdělení pod osobním cílem / v cíli / nad cílem; případná křivka, pokud ji server poskytne. Výběr žádá obnovu. |
| 3 Statistiky 2 | Podíl pod 3,9 mmol/l, průměr a počet měření. U průměru se uvádí jiné časové okno, pokud se liší. |
| 4 Spojení | Párování, maskovaný účet, stav komunikace. Výběr nabízí potvrzené místní odpárování. |
| 5 Naposledy | Oddělené časy odeslání, běhu služby a stažení, případně zaznamenané pády a vyčištění fronty. |
| 6 Přenos | Fronta, kapacita, velikost odesílané dávky a postup pro tep, vyšší z místní a serverové značky. Výběr nabízí reset kurzorů. |
| 7 Ztráty | Souhrny vyřazených, nepřečtených, serverem odmítnutých vzorků a chyb čtení; lokální počítadla, která se při odpárování mohou vyčistit. |
| 8 Chyby | Chyby posledního odesílání, stahování a párování, které nebyly překonány novým úspěchem. |
| 9 Chyby dříve | Nedávno vyřešené chyby za posledních šest hodin; nejsou aktuálním důkazem poruchy. |
| 10 Senzory | Dostupnost tepu, stresu, Body Battery a SpO₂; čas u metriky vyjadřuje potvrzený přenos. Výběr obnoví místní sondu. |
| 11 Denní data | Kroky, kalorie, patra a vzdálenost; rozlišuje nepodporovanou funkci, neměřenou hodnotu a neodeslaná data. |
| 12 Denní data 2 | Aktivní minuty, dechová frekvence a klidový tep. Výběr obnoví sondu. |
| 13 Aktivity | Sledování dokončení aktivity, poslední potvrzená aktivita, fronta, počet prohledaných a nových/přijatých položek. |
| 14 Aktivity 2 | Zařazené a vyřazené aktivity podle chybějícího času či délky; souhrny lokálního měření, které se při odpárování mohou vyčistit. |
| 15 Aktivity 3 | Další diagnostika ztrát a odkládání aktivit, včetně problematické vzdálenosti a fronty. |
| 16 Zařízení | Verze widgetu, model, displej, způsob ovládání a dostupná verze Connect IQ. |
| 17 Zdraví | Diagnostika vykreslení náhledu, jeho sítě, časovače a zaznamenaných přesahů řádků či legendy. Výběr resetuje záznam překročení prostoru. Název této stránky neoznačuje zdravotní stav člověka. |
| 18 Spotřeba | Baterie, doba měření, počet síťových operací a probuzení. Výběr resetuje měřiče. |
| 19 Rádio | Rozpad odesílání, stahování, stažení z náhledu a odpovědí s přiloženými aktuálními údaji. Výběr resetuje stejné měřiče jako Spotřeba. |

Statistiky se po více než 15 minutách od posledního stažení přestanou ukazovat jako aktuální. Widget chybějící statistiku nedopočítává z malé lokální křivky. „Pod cílem“ používá osobní dolní mez; „Pod 3,9 (hypo)“ používá pevnou hranici. Při osobním cíli 4,5 mmol/l proto mohou mít tyto dva podíly různé hodnoty.

## Obnova a výpadky

Na první či statistické stránce použijte akci obnovení. Ruční pokusy mají nejméně desetisekundový odstup; automatická obnova v popředí nejméně minutu. Plán pozadí je nastaven na pět minut, ale skutečné spuštění a spojení řídí platforma. Registrace plánu ani čas posledního spuštění nepotvrzují přijetí všech dat serverem.

Při přerušeném spojení zůstávají nové vzorky v omezené frontě. Po návratu připojení se mohou doplnit, dokud je ještě uchovává fronta nebo dostupná historie. Neomezená offline archivace není zaručena. Diagnostika rozlišuje potvrzený přenos a ztrátu; prázdná fronta sama není důkaz úplné historie, protože mohla být data také odmítnuta či vyřazena.

Historie senzorů se v jednom požadavku omezuje nejvýše na dvě hodiny a 30 použitelných vzorků jedné metriky; skutečnou dostupnost navíc omezuje model a stav hodinek. Místní fronta má nominálně nejvýše 150 vzorků a při paměťových potížích může být menší. Serverový limit stáří 48 hodin tedy není slib, že widget po dvoudenním výpadku obnoví všechna měření. [Jak se liší historie, fronta a kurzory](../technika/garmin-sber-fronta-kurzory.md).

Reset kurzorů na stránce **Přenos** maže značky postupu pro další čtení. Neopraví nepodporovaný senzor, neodstraní serverová data a nezaručí obnovení historie, kterou hodinky už neposkytují. Používejte jej jako konkrétní diagnostický zásah po zaznamenání výchozího stavu.

Místní odpárování vymaže vazbu widgetu a vede k novému kódu. Pro odvolání serverového přístupu použijte také [seznam zařízení v telefonu](garmin-parovani.md), zejména pokud hodinky ztratíte. Výmaz místního tokenu není automaticky důkaz úspěšného serverového odvolání.

Odhad úbytku baterie se zobrazuje až po nejméně hodině a při kladném poklesu. Vychází z rozdílu stavu baterie hodinek; nepřipisuje spotřebu měřením jen aplikaci GlucoBite. Rádio počítá operace, nikoli skutečně změřené jouly či všechny přenosy celého zařízení. Před srovnáváním verzí začněte měření ručně; automatická podmínka se porovnává s počátečním procentem a nezaručuje reset po každém nabití. [Přesný význam reference baterie](../technika/garmin-current-cache.md#baterie-reference).

Dokončení sportovní aktivity se nejprve poznamená v hodinkách; samo o sobě ještě neznamená odeslaný záznam. Historie se čte při dalších povolených cyklech a má vlastní frontu. Diagnostické počty „nové“, „přijaté k přípravě“ a čekající položky se mohou lišit, protože část záznamů už ve frontě je nebo čeká na místo.

Čas spuštění služby je začátek práce, ne potvrzení jejího dokončení. Také přenosová úspěchová stopa může vzniknout bez nové dávky, pokud služba nevidí nic k odeslání. Pro kontrolu porovnávejte časy přenosu, frontu, chyby i čerstvost zobrazených hodnot. [Podrobný význam kroků a časů](../technika/garmin-aktivity-pozadi.md#chyby-a-casy).

## IOB na ciferníku

Současný zdroj widgetu 1.31.0 obsahuje také publikování údaje **GB IOB** pro kompatibilní ciferník. Existence publikátoru a úspěšný build ještě neznamenají, že jej umí vybrat libovolný ciferník. U doloženého zkoušeného ciferníku omezoval výběr vlastní pevný seznam. Univerzální postup pro každý ciferník ani obecná kompatibilita nejsou ověřené; první a spolehlivě popsanou cestou zůstává widget a jeho náhled.

Widget poskytuje soukromé GB DATA pro [GlucoBite Face](garmin-cifernik.md). Současné zdrojové identity widgetu a Face jsou **1.31.0/0.3.0**; projekt je 17. 11. 2026 sestavil a od 18. 11. 2026 jsou na hodinkách majitele (předtím 1.30.1/0.2.1). Podpora posledního bolusu má vlastní protokol; tato čísla sama nedokládají instalaci nové dvojice na hodinkách. Minimální bolusový protokol vyžaduje widget 1.30.0 a backend 1.45.0. Ciferník rozlišuje stáří glykémie, staženého IOB a serverové znalosti bolusu; chybějící řada nebo neznámý bolus nejsou nuly. Build a historické hlášení instalace mají oddělené doklady ve [vydání](../zmeny/vydani.md).

Vlastník: Garmin. Stav: současná hlavní view a datová foreground vrstva zachovaná i ve widgetu 1.30.1 mají úplný výklad 67 deklarací proti kódu, včetně životního cyklu, statistik, bolusu a resetů. Cache, publikátor a manifest mají své dřívější oddělené přezkumy. Buildy a hlášení instalace jsou převzaté důkazy; nové sestavení, instalace ani vizuální průchod hodinkami zde provedené nebyly. [Platnost](../zmeny/vydani.md).

Serverový přehled za 24 hodin potřebuje nejméně 12 použitelných měření jednoho vybraného zdroje. Jejich procenta počítá bodově; při nepravidelných přenosech se proto mohou lišit od časově váženého reportu. Výsledek může server krátce uchovat až 60 sekund, takže opakované obnovení nemusí hned změnit počet měření. [Podrobné vysvětlení statistik hodinek](../technika/cgm-statistiky-knihovna.md) odděluje tuto serverovou mezipaměť od stáří posledního stažení na hodinkách.

Podrobnosti o časech a významu přenášených metrik jsou v [technickém výkladu serverového přenosu](../technika/garmin-ciq-prenos.md). Čas posledního spojení, čas měření a čas poslední dávky jsou tři odlišné údaje; nový přenos sám staré měření neomladí.

Verzové „nevíme“ v dohledu znamená, že konkrétní hlášená kombinace není rozhodnutá jeho verzovou maticí; samo neprokazuje nefunkčnost hodinek. Aktuální známé verze a doklady ověřte ve [vydání](../zmeny/vydani.md) a [pravidlech dohledu](../technika/dohled-verze.md). Nový widget 1.30.1 neposuzujte jen podle staršího rozpoznaného čísla.

## Stáří měření, podkladů IOB a posledního bolusu

Server rozlišuje stáří CGM měření, stáří poslední dávky libovolného typu jako podkladů IOB a samostatně čas posledního bolusu, tedy rychlého inzulínu. Tyto časy mohou být různé. Zná pouze dávky uložené na serveru; údaj sám nepotvrzuje úplnost synchronizace nebo skutečné podání inzulínu. Chybějící bolus je prázdný údaj, zatímco známá dávka právě nyní smí mít stáří 0 sekund. Dostupnost pole na serveru sama neprokazuje jeho zobrazení v libovolné instalované verzi hodinek. [Podrobný význam a příklad](../technika/garmin-posledni-bolus.md).

[Postupy otevřeného widgetu](garmin-otevreny-widget.md) popisují přesné akce, potvrzení a jejich kontrolu. [Technická pravidla](../technika/garmin-otevreny-widget.md) vysvětlují i známý bolus zobrazený jako ? při chybějícím IOB, stáří odpovědi statistik a omezené čtení po resetu kurzorů.

[Jak postupně číst diagnostiku](garmin-diagnostika.md) vysvětluje jednotlivé časy, rozdílné kurzory a význam stavů senzoru. Prázdná chyba nebo hlášení o žádné ztrátě nejsou nezávislý audit bezchybného provozu. [Plán diagnostických snímků](../media/garmin-diagnostika.md) je připravený, ale dosud nepořízený.
