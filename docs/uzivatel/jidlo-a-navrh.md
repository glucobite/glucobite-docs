# Zaznamenat jídlo a přečíst návrh dávky

[Rozcestník](../README.md) · [Uživatelská příručka](README.md) · [Matematika návrhu](../medicina/davka.md)

ID: GUIDE-JIDLO-NAVRH. Vlastník: mobil a dávkovací průchod. Platnost: [snímek V1](../zmeny/vydani.md). Ověření: přečtena navigace, texty, obsluha karty a serverová implementace; průchod na telefonu se syntetickým účtem zatím neproveden.

## Co vzniká

Katalogové jídlo je opakovatelná předloha, například „Kaše“. Záznam jídla je událost s časem a skutečným množstvím, například dnešní kaše v 8:00. Návrh dávky je další, samostatný záznam. Přijetí návrhu není záznam podané dávky; ta se zaznamenává zvlášť, ručně nebo načtením pera. Tyto rozdíly jsou důležité při opravě i při kontrole deníku.

Před návrhem musí být telefon přihlášený a připojený k serveru. Kalkulačka potřebuje použitelnou čerstvou glykémii a důvěryhodný přehled inzulinu. Základ pro jídlo získává ze sacharidů a poměru ICR nebo z osobní historie stejného jídla. Chybějící podklady nejsou nulovou potřebou inzulinu.

## Zadání z předlohy, hledání nebo čárového kódu

1. Otevřete **Přidat jídlo** z rychlých akcí přehledu. Opakované jídlo lze vybírat také v **Katalogu jídel**. Zkontrolujte, zda upravujete předlohu, nebo zapisujete dnešní konzumaci.
2. Vyberte jídlo nebo vyhledejte potravinu; pro balený výrobek je dostupný skener čárového kódu. Skener potřebuje oprávnění fotoaparátu. Nalezený kód sám nepotvrzuje správnost výživových údajů.
3. Zkontrolujte název, čas, množství a jednotku. Číslo „150 g“ není totéž jako „1,5 porce“. Pro výpočet je rozhodující i velikost výchozí porce předlohy.
4. Zkontrolujte sacharidy pro skutečně zadané množství. Výživová karta potraviny již přepočítává hodnoty ze 100 g na zadanou gramáž. Kalkulačka tuto hodnotu znovu nepřepočítává ze 100 g.
5. Dokončete zápis ovládáním příslušné karty. Cesta ze skeneru a databáze potravin nejprve zapíše jídlo; pak nad stále otevřenou nadřazenou obrazovkou nabídne kartu doporučení. U této cesty zrušení doporučení už uložené jídlo nemaže.
6. V deníku ověřte čas, množství a název události. Případnou chybu opravte v záznamu; pouhá změna předlohy není zárukou opravy již zaznamenané události.

Telefon nabízí kalkulačku v tomto pořadí: připojení → stáří jídla → dostupné sacharidy nebo serverové ID předlohy. Bez sítě vysvětlí, že návrh nenabízí. Při zadání zpětně přes hranici 60 celých minut návrh nenabízí; implementace používá `inMinutes > 60`, takže rozhoduje zaokrouhlení dolů na celé minuty. Bez kladných sacharidů a bez serverového ID chybí podklad pro obě větve.

## Karta doporučení

U IOB může karta zobrazit **Poslední bolus před …** z místních záznamů telefonu. Řádek nepočítá další dávku a jeho nepřítomnost nebo „nevíme“ neprokazuje, že žádná dávka nebyla podána. Vkládá se do hotového návrhu i do jeho zvláštní větve bez podkladů MIDI/ICR, ne automaticky do všech chybových stavů. [Jak číst čas a nejistotu](prehled.md#čas-posledního-bolusu), [přesný místní výběr](../technika/posledni-bolus-radek.md).

Karta může zobrazit návrh, skutečnou nulu, požadavek na doplnění dat, starou glykémii, nesynchronizovaný inzulin, volbu mezi ručním měřením a CGM nebo chybu spojení. Každý stav má jiný význam:

| Stav | Co znamená a co udělat |
|---|---|
| Číslo dávky | Přečtěte původ, rozklad a upozornění; výsledek je závislý na vstupních datech |
| **0 U — další inzulin není potřeba** | Výpočet skutečně vyšel nulový; nejde o náhradu neznámé hodnoty |
| Nula kvůli stropu IOB | Zásah ochranného pravidla; odlišuje se od nulové potřeby a má vlastní důvod |
| Nedostatek historie / sacharidů / ICR | Není podklad pro návrh; lze zaznamenat jídlo bez návrhu |
| Stará nebo chybějící glykémie | Obnovte zdroj nebo použijte podporovanou cestu ručního měření; staré číslo se nestane čerstvým otevřením karty |
| Nesynchronizovaný inzulin | Nejprve dokončete přenos dávek; server a telefon mohou znát rozdílné dávky |
| Konflikt glukometru a CGM | Vyberte zdroj v zobrazené volbě; dokud není zvolen, návrh se nevyžádá. Karta může současně upozornit na dávku pera neznámé velikosti nebo mladé dávky v karanténě; tato upozornění [pouze doplňují kontext IOB](mobilni-ochrany-r1-md.md#volba-cgm-nebo-glukometru-obsahuje-kontext-iob) a sama dávku ani zvolenou glykémii nemění. |
| Výzva k sacharidům | Jiný výstup algoritmu než kladný návrh inzulinu; čtěte uvedený důvod |
| Chyba serveru | Jídlo lze podle nabízené akce zaznamenat bez výpočtu dávky; chybová odpověď není dávka 0 U |

Rozklad odlišuje dávku na jídlo, korekci, odečet IOB a změnu podle trendu. Sekce z historie a z gramů mohou mít rozdílné výsledky a jednu předvolenou větev. „Na pero“ je další převod na krok pera; stav „méně než krok“ není pokyn zaokrouhlit automaticky nahoru. Rozpad aktivního inzulinu mezi jídlo a korekci je informační; nanečisto počítaná větev se nesmí zaměnit za aktivní návrh.

<a id="zdroj-glykemie-a-davky-v-karantene"></a>
## Zdroj glykémie a dávky v karanténě

Řádek **Zdroj glykémie** vysvětluje původ už zobrazeného měření. Může uvést Libre, Dexcom, Syai, ruční měření glukometrem, neznámý kód nebo **nevíme — hodnotu se v telefonu nepodařilo dohledat**. Když je ve stejném čase více různých zdrojů, vypíše jejich názvy a vysvětlí, že nelze určit původ hodnoty výše. Podobné cesty jednoho zdroje, například Libre přes API a BLE, se pro tento popisek sloučí. Popisek sám nemění použitou glykémii a není novou kontrolou její čerstvosti.

**Syai (neověřený odesílatel)** je samostatné výstražné znění podle uloženého stavu příjmu. Nezaměňujte je za běžný popisek známé značky. Během dohledávání může být řádek krátce prázdný; trvá-li čtení déle než tři sekundy, zobrazí nevíme. Pozdější dokončení jej může upřesnit.

Žluté upozornění **Z jiného serveru čekají na potvrzení dávky z posledních 6 h (…) — IOB je neobsahuje** znamená, že vybrané dávky v karanténě nejsou součástí zobrazeného IOB. Přečtěte jejich evidenci v Nastavení a rozhodněte o nich v průchodu karantény. Varování je neimportuje ani nepřepočítá návrh. Když počet nelze přečíst nebo se dlouho načítá, text výslovně uvede **Nevíme, zda z jiného serveru nečekají na potvrzení dávky…**. Neznámý stav není potvrzením, že žádná dávka neexistuje. Šest hodin je hranice tohoto softwarového upozornění, nikoli obecný údaj o účinku každého inzulinu.

Zdrojový řádek a karanténní upozornění se nezobrazují ve všech stavech karty stejně. [Přesné stavy, texty a meze](../technika/davkove-karty-zdroj-a-karantena.md) odlišují nalezený zdroj, více zdrojů, chybu a čekání. Jejich pouhé zmizení není potvrzením úplnosti všech vstupních dat.

## Přijetí a skutečné podání

1. Před přijetím ještě jednou zkontrolujte vybranou větev a případně upravené číslo. Akce se jmenuje **Přijmout doporučení**; jde o výpočet podle vašich nastavení a o dávce rozhodujete vy podle plánu od lékaře.
2. Po klepnutí aplikace znovu ověří glykémii, přehled dávek a IOB. Během potvrzování jsou hlavní tlačítka a běžný návrat blokované. Vyčkejte na dokončení a neotevírejte historii; její tlačítko nemá stejný zámek.
3. Při vypršení nebo změně vstupů se zobrazí důvod a je nutný nový výpočet. Návrh má serverovou platnost pět minut; mobil může změnu vstupů odmítnout ještě dříve. Nový výpočet může vyžádat nejen změna glykémie, ale i nové měření se stejnou hodnotou, jiný zdroj měření, nová nebo změněná dávka v historii nebo malá změna glykémie, která přejde přes rozhodovací hranici výpočtu.
4. Po přijetí zaznamenejte **skutečné** podání podporovaným způsobem. Karta výslovně připomíná samostatné načtení pera. V deníku zkontrolujte dávku, její čas a přiřazený inzulin. Samotná přijatá nabídka se do IOB nezapočítává jako injekce.
5. Pokud se nabídne připomínka pozdní reakce jídla, přečtěte čas a podklad. Připomínka je odvozena od času jídla a může existovat i bez číselného návrhu druhé dávky.

Tlačítko **Zrušit** zavře kartu a vyvolá obsluhu zrušení dané vstupní cesty. U již uložené potravinové události ji neodstraňuje. V chybových stavech se objevuje **Zaznamenat jídlo bez dávky** nebo **Zaznamenat jídlo**; záznam jídla neznamená automatické zadání inzulinu.

## Oprava a kontrola výsledku

V deníku ověřujte jídlo i inzulin samostatně. Opakované potvrzení stejného serverového návrhu vrací již přijatý výsledek; není cestou k přepsání první přijaté hodnoty. Změna skutečné dávky patří do opravy záznamu dávky. Při nejistotě po výpadku sítě nejprve zkontrolujte existující záznamy a synchronizaci, teprve potom vytvářejte další událost.

Snímky k pořízení: zadání porce; potravinová karta; běžný návrh s rozkladem; nulový návrh; nedostatek dat; nesynchronizovaný IOB; konflikt měření; zamčená karta při potvrzování; deník s odděleným jídlem a dávkou. Scénáře používají výhradně syntetická data.

Implementace: `quick_add_page.dart`, `nutrition_card.dart`, `bolus_offer_after_meal.dart`, `BolusCalculatorCubit.loadSuggestion/confirmDose`, `MealInsightCard.potvrditNavrh`, server `suggest_dose/confirm_suggestion`. Navazuje [API kalkulačky](../api/kalkulacka.md), [IOB](../medicina/iob.md) a [průchod systémem](../technika/pruchody.md).

## Proč se Z historie nenabízí

[Historie jídla a její důvody](historie-jidla.md) vysvětluje počty započtených podání, čekání, nehodnotitelné protokoly, vlastní dávku a rozdíl mezi místními výskyty a serverovou historií. Rozlišuje také místní identitu a doplňkovou shodu názvu, dostupnou v doloženém APK 1.25.1+35, a chování při starším serveru. Poslední doloženou instalaci a připravované změny rozlišuje [evidence vydání](../zmeny/vydani.md).

Při odmítnutí potvrzení kvůli změně měření nebo dávek vytvořte nový návrh z aktuálních podkladů. Přijetí návrhu a záznam skutečně podaného inzulinu jsou samostatné kroky. [Podrobné řízení a meze](../technika/kalkulacka-rizeni.md).

Podrobný [návod karty návrhu](karta-navrhu.md) vysvětluje všechny její varianty, přepínání historie a gramů i postup při chybě potvrzení.

[Podrobný postup rychlého přidání](rychle-pridani.md) vysvětluje filtry, přesnou nulu, zachovaný čas, okamžik uložení a řešení duplicity.

Pro jednorázové jídlo se známým celkovým množstvím sacharidů použijte [Jídlo bez katalogu](jidlo-bez-katalogu.md). Návrh z AI před zápisem prochází [kontrolou položek a součtu](kontrola-odhadu-ai.md). Katalogová předloha, záznam snědení a návrh dávky jsou samostatné výsledky.

[Jídlo s AI](jidlo-s-ai.md) vede od textu či fotografie přes případnou katalogovou shodu na kontrolu odhadu; samotná odpověď jídlo nezapisuje.

## Množství a upozornění v kartě

U jídla s jednotkou g zadáváte gramáž, například 150 g. Nezadáváte tím 150 porcí. Historická větev porovnává množství s katalogovou porcí a přepočítává i dřívější podání. Pokud chybí potřebná reference nebo se jednotky rozcházejí, může být „Z historie“ nedostupné; dostupnost větve ze známých sacharidů se posuzuje samostatně.

Hláška o omezení, úpravě a upozornění popisuje různé situace. Samotné upozornění na podíl denní dávky číslo nesnižuje. Při zásahu stropu aktivního inzulinu základní text ukazuje omezený výsledek; původní spočtená hodnota patří pod samostatné odkrytí popsané v [návodu karty](karta-navrhu.md). Rozklad ani starší událost v historii nejsou potvrzením skutečně podané injekce.

## Proč se oba podklady mohou chovat jinak

Od tří použitelných podání se předvolí „Z historie“. Při řidší historii má přednost dostupný výpočet ze sacharidů; bez použitelného ICR však může zbýt historický návrh. Při záporné potřebě se některé větve ukončí výzvou k sacharidům ještě před porovnáním obou čísel. Hlášení „nelze určit“ není doporučením 0 U, i kdyby na serveru vznikl záznam výpočtu. [Příklady a přesný výběr](../medicina/vyber-navrhu-jidla.md) vysvětlují tyto stavy bez nutnosti číst kód. Nezvyšujte množství jídla jen proto, aby se změnila programová brána.

## Sacharidy v katalogu jsou uložené, ale návrh je přesto postrádá

Když hláška říká, že do návrhu nepřišly gramy sacharidů, nemusí to znamenat chybějící údaj v katalogu. Předloha může sacharidy obsahovat, ale do aktuálního výpočtu se samy nedosadí. Zkontrolujte sacharidy skutečně zadaného množství v aktuálním vstupu a případně údaje svého profilu. Samotné opětovné otevření nebo uložení předlohy nezaručuje dostupný návrh.

Bez dostatečné historie a bez sacharidů v požadavku server vrátí vysvětlení bez čísla. Takový stav není 0 U. Pokud katalog obsahuje kladné sacharidy, současná hláška výslovně odlišuje jejich uložení v předloze od jejich použití v tomto návrhu. [Co server skutečně posuzuje](../technika/bolus-navrh-jidla.md#chybejici-sacharidy-a-vysvetleni).
