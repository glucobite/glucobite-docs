# Tabulky příhod v reportu

[Technická příručka](README.md) · [Reporty](reporty.md) · [Definice epizody](../medicina/epizody.md) · [Reference funkcí](../reference/backend/report-tabulky-prihod.md)

Tabulky převádějí již připravené epizody na čitelné řádky. Vysvětlují, kdy se příhoda objevila, co data zachytila, zda byl pozorován konec a jaké další údaje byly poblíž. **Sloupec Souvislost není diagnóza příčiny.** Řetězcové pole root_cause zůstává v datovém kontraktu, ale současné popisky mají popisovat zjištěné souběhy.

Tato kapitola odpovídá [dokumentovanému snímku](../zmeny/vydani.md). Ověření 18. října 2026 vykonalo 12 původních funkcí a několik přesných částí sestavení tabulek v 80 syntetických kontrolách. Nezahrnovalo nový výpočet epizod, jejich klasifikátory, odhad IOB, databázi nebo celý report.

## Pozdní večer a noc

Souhrnná tabulka má dva samostatné řádky: pozdní večer 22:00–23:59 a noc 00:00–05:59. Převzaté sloupce jsou minimum glykémie v mmol/L, počet hypo epizod, počet epizod úrovně 2, nejdelší hypo v minutách a počet příhod po pozdním bolusu.

Řádek potřebuje kladný počet měření a známé minimum. Jinak zobrazí přes pět číselných sloupců **bez dat**. Existující známé minimum je odlišný stav od chybějícího; samotný údaj o počtu epizod dostupnost řádku nezajistí.

| Minimum CGM | Barva čísla minima |
|---|---|
| < 3,0 mmol/L | Červená |
| ≥ 3,0 a < 3,9 mmol/L | Oranžová |
| ≥ 3,9 mmol/L | Zelená |

Rozhoduje přesná hodnota před vytištěním na jedno desetinné místo. Počet epizod má neutrální barvu, nezávisle na tom, zda je nula nebo kladný. Kladný počet přes půlnoc dostane doplňující text; při nule doplněk chybí.

Chybějící či nepravdivé dílčí počty a max_hypo_duration_min se v tomto dostupném řádku nahrazují nulou. Helper nedetekuje epizody, neověřuje jejich zařazení a u agregované maximální délky nepřidává značku nepozorovaného konce. To nelze zaměnit s jednotlivou epizodou, jejíž délku formátuje jiná funkce. [Pravidla a omezení jádra epizod](../medicina/epizody.md).

## Jednotlivá hypoglykémie: pokles a aktivní inzulin

Buňka poklesu potřebuje rate_of_fall. Když chybí, zobrazuje pomlčku. Jinak vypíše dodanou kategorii rapid jako Rychlý, moderate jako Střední a ostatní hodnoty jako Pomalý, následovanou rychlostí se znaménkem na dvě desetinná místa za minutu. Všechny tři varianty mají stejnou neutrální barvu.

Kategorie se zde z čísla znovu neodvozuje. Helper sám nepozná nesoulad mezi slovním typem a hodnotou; například předané kladné číslo stále vypíše s plusem. Jednotka glykémie vyplývá z dat epizody v mmol/L, tedy rychlost odpovídá mmol/L/min.

IOB buňka rozlišuje **existenci pole pro začátek příhody**:

| Vstup | Hlavní údaj | Doplněk |
|---|---|---|
| Klíč iob_pri_zacatku existuje a má číslo | Toto číslo v U | Známé iob_2h_before jako 2 h před |
| Klíč existuje, ale má neznámou hodnotu | Pomlčka | Známý údaj dvě hodiny před zůstane pod ní |
| Klíč chybí ve starším vstupu | iob_2h_before, pokud je známý | Bez druhého stejného údaje |
| Chybí obě hodnoty | Pomlčka | Žádný |

Známých 0 U se v českém reportu zobrazí jako 0,0 U; nula nezpůsobí náhradu starší hodnotou. Samotný řádek používá jedno desetinné místo a desetinnou čárku (anglická technická větev tečku). Číslo nemá barvu odvozenou z velikosti. Nejde o výpočet IOB ani o doporučení další dávky. [Model aktivního inzulinu](../medicina/iob.md) a parametry použitých dat jsou samostatná vrstva.

## Souvislost hypoglykémie

Krátký text pochází ze společné mapy současných popisků. Například vnitřní Stacking se zobrazí jako vysoký aktivní inzulin a další dávka; Overcorrection jako korekce před hypem. Původní pojmenování Bazální přeúčinek je přepsáno na noc s nízkým rychlým aktivním inzulinem a výslovně neurčenou příčinou. Není správné číst samotný interní klíč jako potvrzenou fyziologickou příčinu.

Doplňující detail z původního společného helperu uvádí jen dostupná data: dávku korekce a případnou glykémii při ní, jinak rychlý inzulin v předchozích dvou hodinách, odstup posledního jídla nejvýše 24 hodin a případný zaznamenaný vzestup CGM. Korekce má při současné dostupnosti obou dávkových polí přednost před obecným součtem rychlého inzulinu.

Historické barevné mapy jsou v aktuálním rendereru následně přepsány na neutrální barvu. Neznámý text kategorie je bezpečně zobrazen jako text s HTML escapováním a šedou zálohou. Jeden známý pozdní popisek má vlastní text v mapě názvů, ale nemá položku v mapě barev, a proto také využívá šedou zálohu. Nejde o nový stupeň rizika.

## Hyperglykemické epizody a osobní doplněk

Hlavní tabulka přebírá mezinárodní epizody. Zobrazuje místní datum a čas, délku, vrchol v mmol/L, typ a část dne a popis souvislosti. Vrchol má neutrální barvu. Při zapnutém zobrazení typu je označení TAR2 červené, ostatní dodané typy mají oranžový styl; helper samotnou úroveň nevypočítává.

Část dne vybírá podle příznaků: nejprve Noc, jinak Pozdní večer, jinak Den. Pokud by vstup obsahoval oba první příznaky, vyhraje noc. Převod času a správné vytvoření těchto příznaků je odpovědností producenta.

Délka používá společný formatter i pro hyper epizodu:

- Při ongoing_at_data_end=True vypíše dolní mez s vysvětlením konec mimo data.
- Jinak při konec_pozorovan=False vypíše dolní mez s vysvětlením konec nepozorován.
- Jinak vypíše dodané trvání jako běžnou délku.

Podrobnosti přesné priority a chybějícího trvání popisují [popisky reportu](report-popisky.md). Konec dostupných dat nelze vydávat za přesný konec fyziologické příhody.

Osobní doplněk „nad cílem pacienta“ vypíše vlastní horní mez a počet. Používá stejný řádek, ale vynechá štítek TAR1/TAR2; část dne zůstává. Známý prázdný seznam zobrazí doplněk s počtem 0 bez tabulky, zatímco neznámý seznam nebo neznámá mez jej skryje. Tyto stavy mají odlišný význam.

Obě tabulky vybírají posledních 20 položek již chronologického seznamu a zachovají jejich pořadí. Ze vzestupně časově uspořádaného seznamu se tedy zobrazí nejdříve nejstarší z vybraných dvaceti a na konci nejnovější. Delší seznam má informaci Zobrazeno 20 z N. Tento výběr seznam sám neřadí podle času; zadané pořadí musí být správné už při vytvoření dat.

## Popis souvislosti hyperglykémie

Neznámá kategorie se sjednotí na Bez zjištěné souvislosti; nevypisuje se libovolný původní název. Známé kategorie se vykreslují neutrálně, například Po jídle, Dávka po jídle, Menší dávka na 10 g, Po hypu nebo Stres (Garmin). Zda a proč klasifikátor kategorii vybral, musí doložit jeho vlastní pravidlo. V této prezentační vrstvě se nic takového nedopočítává.

Detail vychází z předaného slovníku souvislost:

| Dostupné pole | Co se vypíše |
|---|---|
| Odstup jídla, včetně 0 | Hodiny po jídle a bezpečně escapovaný název |
| Příznak pizza | Výslovný doplněk pizza příznak |
| Sacharidy | Celé gramy; zachovají se i známých 0 g a celé koncové nuly čísla |
| Dávka | Dávka v U; známá 0 U má přednost před příznakem bez dávky |
| Chybějící dávka a příznak bez_davky | Bez zapsané dávky s údajem ±90 min |
| Odstup první dávky po jídle | Celé minuty po odříznutí zlomku |
| Oba poměry dávky na 10 g | Daný a obvyklý poměr, nejvýše dvě desetinná místa |
| IOB při jídle | Předaný počet U, včetně známé nuly |
| Vzestup za 30 minut | Předaná změna v mmol/L |
| Čas předchozího hypa | Samostatně připojený bezpečně escapovaný čas |

Neprázdný slovník bez odstupu jídla se interpretuje jako větev bez zapsaného jídla čtyři hodiny před epizodou; může doplnit Garmin stres nebo ranní příznak. Helper tento fakt neověřuje v deníku. Producent proto nesmí poslat libovolný neúplný slovník, od kterého by čtenář očekával jiný význam.

Formátování TAR detailů odstraňuje koncovou desetinnou nulu jen v číslech s desetinnou tečkou. Celé číslo 100 se při přesnosti 0 zachová jako 100. Desetinný oddělovač se přizpůsobí číselnému jazykovému kontextu reportu. To je jiný formatter než některé starší obecné popisky.

## Záchranné sacharidy

Bez pravdivého has_rescue se buňka zobrazí jako pomlčka, i kdyby obsahovala další nepoužitá pole. Při přítomnosti záznamu ukáže neutrální symbol, připravený popis množství, případné gramy a odstup od začátku hypa. Známé 0 g se vypíše; neznámé gramy se vynechají. Nula minut se zobrazí s plusem, záporná hodnota se znaménkem mínus a neznámý čas bez čísla.

Barva ani symbol neurčují, zda byly sacharidy podány dostatečně rychle nebo v příslušném množství. Jedná se o popis záznamu. Poznámka je omezena na prvních 80 znaků a escapována pro atribut title; množství zahrnující vlastní text položky se také escapuje. Ověřeny byly uvozovky a znaky podobné HTML, bez spouštění uživatelského kódu.

## Seznam dávek při známém stackingu

Řádek ukazuje místní čas, aktivní inzulin při další dávce, novou dávku a kombinovaný IOB. Všechny hodnoty jsou dodané v U a tištěné na jedno místo; kombinovaný IOB se v řádku nepočítá součtem. Zobrazení nemá vlastní barevné prahy.

Náhled obsahuje posledních pět záznamů od nejnovějšího a další položky se připraví v opačném pořadí pro rozbalení. Samotný helper nefiltruje, zda dávka skutečně patří do stackingu. [Podmínky a jmenovatele](../medicina/report-souvislosti.md) jsou vyloženy zvlášť.

Datový kontrakt stále vyžaduje timestamp, i když obsahuje ts_local: náhradní výraz ve volání get se vyhodnotí před výběrem hodnoty. Nepřítomný timestamp tedy může vyvolat chybu. Běžný producent obě pole předává; tato sonda není tvrzením, že zobrazení nyní v provozu padá.

## Ověření a jeho hranice

80/80 kontrol vykonalo původní řádky, číselné formattery, escapování, délky a současné mapy včetně jejich následného přepsání na neutrální barvy. Přesné části volajícího ověřily rozdělení seznamu stackingu, limit dvaceti TAR příhod a rozdíl neznámého a známého prázdného osobního doplňku.

Nešlo o průchod skutečného účtu ani zjišťování příčin konkrétních příhod. Připravené syntetické události neověřují správnost jejich výběru z databáze nebo klinickou vhodnost klasifikace. [Záznam ověření](../vyvoj/overeni-dokumentace.md#overeni-report-tabulky-prihod).

