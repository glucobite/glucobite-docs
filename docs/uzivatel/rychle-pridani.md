# Rychle zaznamenat jídlo

[Uživatelská příručka](README.md) · [Katalog](potraviny-a-katalog.md) · [Karta návrhu](karta-navrhu.md) · [Technický průchod](../technika/rychle-pridani.md)

Rychlé přidání zapisuje konkrétní snědené jídlo s časem a množstvím. Položka katalogu je předloha pro opakované použití. Návrh dávky a záznam skutečně podaného inzulinu se vedou odděleně.

Návod vychází z aktuálního doloženého kódu. Skener, hledání a předvýběr jídla mají různé doložené kroky vydání; konkrétní dostupnost v telefonu uvádí [přehled vydání](../zmeny/vydani.md). Nový průchod na skutečném telefonu zatím není ověřen.

## Vybrat jídlo

1. Z rychlých akcí přehledu otevřete **Přidat jídlo**.
2. Vyberte všechny položky, oblíbené nebo konkrétní kategorii. Hledání se kombinuje s tímto filtrem.
3. Zadejte část názvu. Každé slovo dotazu se hledá uvnitř názvu bez ohledu na pořadí, velikost písmen a podporovanou diakritiku. Pokud nic nenajdete, vymažte celý text a zkontrolujte kategorii i oblíbené.
4. Klepněte na jídlo. Otevře se formulář s jeho výchozím množstvím a jednotkou.

Oblíbené mají v této cestě limit 50 položek. Hledání probíhá uvnitř načteného seznamu. Neúspěšné hledání proto samo neprokazuje, že jídlo není v celém katalogu.

Pokud vlastní katalog ještě nemáte, nabídka prázdného seznamu vede do databáze potravin nebo do katalogu pro vytvoření předlohy. Dalšími vstupy jsou **Skenovat** a **Hledat v DB**.

## Vyplnit množství, čas a poznámku

Zadejte množství v jednotce uvedené vedle pole. Například při jednotce „porce“ znamená 0,5 polovinu výchozí porce. Při jednotce „g“ jde o gramy. Jednotku v tomto formuláři nepřepínáte; její předlohu upravuje [detail katalogu](detail-jidla.md).

Čárka i tečka fungují. Prázdné pole, nula, záporné číslo, exponent nebo nesrozumitelný text zablokují **Uložit** a ukážou chybu. Původní množství se nepoužije jako tichá náhrada chybného textu.

Zkontrolujte čas **u každého záznamu**. Při výběru jiného jídla ani po uložení se automaticky nenastavuje nové „teď“. Klepnutí na čas mění hodinu a minutu zobrazeného dne; tento dialog nemá výběr jiného dne. Volitelnou poznámku rovněž zkontrolujte, protože se při samotné změně výběru zachovává.

## Co udělá Uložit

| Podklady a spojení | Následující krok |
|---|---|
| Předloha má přesně 0 g sacharidů | Zapíše se jídlo bez nabídky dávky, objeví se vysvětlení |
| Bez sítě | Spustí se místní zápis, návrh serverové kalkulačky se nenabídne |
| Jídlo zadané příliš zpětně | Spustí se zápis bez návrhu a ukáže se důvod |
| Neznámé sacharidy a žádná synchronizovaná historie předlohy | Zápis bez nabídky, s vysvětlením chybějícího podkladu |
| Dostupný podklad pro kalkulačku | Otevře se karta návrhu; jídlo z této ruční cesty ještě není zapsané |
| Neplatný přepočet sacharidů | Zápis se nespustí, zkontrolujte množství a předlohu |

Časová brána pracuje s celými minutami: stáří 60 minut 59 sekund ještě neodmítne, 61 minut ano. Tento technický detail neznamená potvrzení vhodnosti návrhu. Další blokace vysvětluje přímo karta.

V otevřené kartě postupujte podle [samostatného návodu](karta-navrhu.md). Přijetí doporučení nebo nabídnuté pokračování bez dávky spustí uložení původně zadaného jídla. **Zrušit** v této ruční cestě nechá jídlo nezapsané. Přijetí samo nevytvoří injekci.

## Skener a databáze mají jiný okamžik zápisu

Potravinová karta z databáze přepočítá živiny ze 100 g na zadané gramy. Pokud v ní zvolíte zaznamenání, **jídlo se uloží už před otevřením dávkové karty**. Návrh se nabídne po návratu do rodičovské obrazovky. Zrušení tohoto návrhu tedy jídlo nemaže.

Když v potravinové kartě přidáte jen předlohu do katalogu, nevznikne tím konzumace a tento návrat sám nenabízí dávku.

Nulové nebo neznámé sacharidy mohou v této cestě vést k jinému vysvětlujícímu textu než u ručního výběru předlohy. Z hlášky o nenabídnuté dávce nevyvozujte, že se již uložené jídlo ztratilo; ověřte deník.

## Ověřit výsledek a řešit potíž

Po spuštění zápisu vyčkejte. Předčasné opakované klepání není spolehlivě zajištěné proti všem duplicitám. Stejné jídlo ve stejné minutě může naopak vyvolat hlášku duplicity i při změně množství. Pro opravu použijte existující záznam v deníku.

Hláška „Jídlo uloženo…“ v některých větvích může předběhnout dokončení místního zápisu. V deníku proto ověřte název, množství, čas a počet událostí. Místní zápis a pozdější synchronizace jsou samostatné kroky.

Pokud se po chybě formulář nezavře nebo se nezobrazí vysvětlení, nejprve zkontrolujte deník. Některé chyby ukládání tento formulář nezobrazuje samostatnou hláškou. Opakování bez kontroly může vytvořit další událost, zatímco po některých částečných úspěších může být další pokus označen za duplicitu.

Během ukládání neměňte znovu stejné jídlo a jeho poznámku: dokončení původního zápisu může nově rozepsaná pole vyčistit. Křížek ruší výběr formuláře, už rozběhnuté ukládání tím nezastaví.

Pro opravu předlohy použijte [detail jídla](detail-jidla.md), pro evidenci skutečného inzulinu [pera a dávky](inzulin-a-pera.md). Změna předlohy automaticky nepřepisuje minulou konzumaci.

Předcházející [karta veřejné potraviny](karta-potraviny.md) má vlastní postup kontroly gramáže a uložení. Během jejího zápisu gramáž neměňte a panel nezavírejte.

Při příchodu z [Jídla s AI](jidlo-s-ai.md) může být jídlo už vybrané a čas převzatý ze začátku rozhovoru. Zkontrolujte obojí před pokračováním; nabídka podobnosti sama nepotvrzuje shodné složení nebo porci.
