# Výživa a životní cyklus záznamu jídla

[Technická příručka](README.md) · [Deník](../uzivatel/denik.md) · [Statistiky](../uzivatel/statistiky.md) · [API](../api/zaznamy-jidel.md) · [Matematika snímků](../medicina/vyziva-snimky.md)

Historický záznam odpovídá tomu, co člověk snědl v konkrétní chvíli. Katalog dodává opakovaně použitelnou předlohu; protokol a další odvozené výsledky přidávají hodnocení. Jména, nutriční snímky a katalogové reference je proto třeba sledovat odděleně.

## Nový záznam

Služba ověří vlastní katalogové jídlo v libovolném stavu, nebo přijme samostatný název. Z katalogu převezme jméno a případnou vlastní kategorii. Výslovný vlastní název se použije jako náhrada, pokud katalogové jméno chybí. Příjem neaktivní vlastní předlohy je od U2-F1 dovolen pro historii a neobnovuje ji v nabídce.

Výživa se uloží buď z výslovně dodaného klientského snímku, nebo přepočtem katalogu na snědenou porci. Porce s jinou jednotkou se v tomto helperu nepřevádí podle hmotnosti kusu: bez shody jednotek zůstane snímek neznámý. Zápis původních hodnot umožňuje, aby pozdější oprava katalogu nepřepsala minulý den.

Repository před vložením hledá stejný idempotency_key v rámci účtu, včetně smazaných událostí. Při shodě vrací starý záznam beze změny. Služba však i tehdy pokračuje. Pokusí se v savepointu spojit jídlo s dávkou, zapíše audit a commit. Po něm inline vytvoří či obnoví protokol, obnoví ORM objekt a naplánuje invalidaci odvozených výsledků kolem času jídla. [Párování](parovani-davek.md) a [přestavba](prestavba-historie-jidel.md) mají vlastní pravidla.

## Oprava množství nebo času

Uživatel může změnit čas, porci, jednotku a poznámku. Název a katalogové ID se přes toto schéma nemění. Změna času přestaví jak původní, tak nové okolí jídla; další přepočty se plánují po potvrzení základní změny.

| Změna vstupu | Nutriční snímek |
|---|---|
| Pouze čas či poznámka | Zachová se |
| Alespoň jedno výslovné nutriční pole, i null | Všech pět hodnot nahradí klientský snímek; neposlané jsou neznámé |
| Množství při stejné jednotce a platném starém snímku | Přepočítá se poměrem nové a staré porce; zdroj a čas zůstávají |
| Jiná jednotka nebo nepoužitelný starý snímek | Nový výpočet ze současné aktivní předlohy, pokud je možný |
| Nemožný nový výpočet | Neznámé živiny, chybějící zdroj i čas snímku |

Příklad: starý záznam obsahuje 40 g sacharidů na jednu porci. Oprava této události na dvě porce při stejné jednotce dá 80 g i po změně katalogu na 45 g za porci. Změna jednotky může naopak vyžadovat současný katalog. Pokud byla předloha mezitím smazána, tento nový dopočet ji běžným aktivním dotazem nenajde.

## Opakování a fotografie

Operace duplicate tvoří nové jídlo v aktuálním čase s novým UUID. Přenáší historický název, kategorii, poznámku, množství a výživu včetně původního času jejího snímku. Fotografie se nekopíruje. Stejné opakované volání vytvoří další událost, protože tato operace nepřijímá klientský deduplikační klíč.

Fotografie má samostatný zápis: nejprve souborové zpracování, pak cesta v DB. Neplatný obrázek a dočasná chyba úložiště mají odlišné kódy, aby klient věděl, zda má přenos opakovat. Získání fotografie ověřuje vlastní nesmazanou událost. V tomto routeru není samostatná operace smazání pouze fotografie.

## Smazání a retence

Smazání nastaví deleted_at. Ve stejné transakci se výslovně odstraní vlastní výsledky reakce na jídlo, chybějícího bolusu a protokoly; navázané vlastní dávky se odpojí kanonickým helperem, který ruší i sacharidový snímek vazby. Samotné logické smazání by FK ondelete nespustilo. Po potvrzení následují přepočty sousedních jídel a dalších souvislostí. Katalogová předloha zůstává.

Fyzický úklid je samostatná provozní činnost. Repository obsahuje globální helper se základní hranicí 90 dní od smazání a přísným porovnáním starší než; vlastní commit nedělá. cleanup_tasks má samostatné provozní tělo. Existence helperu ani text API nejsou důkazem úspěšně provedeného úklidu konkrétního serveru. Fotografie se v metodě smazání události fyzicky nemaže.

## Denní souhrn

Server vezme datum v pacientově zóně a dvě po sobě následující místní půlnoci. V UTC tak může okno mít 23, 24 nebo 25 hodin. Vybere pouze vlastní nesmazané události od první půlnoci včetně do druhé výlučně a sčítá jejich uložené snímky. Žádný další dotaz na současný katalog při tom neprobíhá. Neznámé hodnoty mají vlastní počty a souhrn neskrývá neúplnost.

Zdrojový stav byl ověřen 9. října 2026. Izolované testy používají vymyšlené hodnoty a SQLite v paměti, s výslovnými náhradami okolních služeb. Nejde o průchod skutečným účtem, telefonem, PostgreSQL ani klinické posouzení.

[Společný formulář výživy](cisla-a-vyzivovy-formular.md) popisuje samotný vstup v katalogu a detailu včetně přesných mezí a životního cyklu kontrolérů.

Samostatný [výklad mobilního jádra](vyziva-mobilni-jadro.md) doplňuje místní snímek a součet včetně doložených rozdílů zaokrouhlení, typů a parsování. Není správné bez další podmínky považovat oba jazyky za totožnou implementaci.
