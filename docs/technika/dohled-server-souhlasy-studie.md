# Jak backend skládá souhlasy a náborové údaje

**Výpočtové identity:** `CALC-DASHBOARD-CONSENT-COUNTS` — Rozpis souhlasů podle účelu; `CALC-DASHBOARD-RECONSENT` — Počty čekajících a osob po lhůtě; `CALC-DASHBOARD-STUDY-REGISTRATIONS` — Účty přes pozvánku a denní kumulace.

[Technika](README.md) · [Reference sedmi funkcí](../reference/dohled/server-souhlasy-studie.md) · [Účty a souhlasy](../dohled/ucty-a-souhlasy.md) · [Studie](../dohled/studie.md) · [Historie](dohled-server-historie.md)

Stránka souhlasů kombinuje několik různých zdrojů. Čas udělení, dnešní stav, číslo znění, úplnost katalogu a aktivní připojení nejsou zaměnitelné. Server navíc odděleně vytváří souhrn účtů založených přes studijní pozvánku. Vlastník kapitoly je vývoj backendu a souhlasových procesů; [platnost vydání](../zmeny/vydani.md) neurčuje právní vhodnost jednotlivých textů.

## Rozpis podle účelů a jeho mez

Rozpis se vztahuje k aktivním účtům, včetně případných servisních účtů. Pro každý současný účel z kanonického seznamu čte časy granted_at a revoked_at. Vyplněné revoked_at má přednost, potom vyplněné granted_at, jinak vzniká interní stav unknown. Sloupec status a verze textu nejsou vstupem této konkrétní klasifikace.

Sloupec unknown se však vypočítá jako počet aktivních účtů minus počet účtů, které mají pro účel jakýkoli řádek. **Existující řádek bez obou časů se proto nezapočte do žádného ze tří sloupců.** Čtyři syntetické účty — jeden granted, jeden revoked, jeden s prázdnými časy a jeden bez řádku — daly granted 1, revoked 1, unknown 1. Součet 3 tak nepokryl všechny čtyři účty. Nulový sloupec unknown není za této okolnosti důkazem úplně známého stavu.

Duplicita uživatel–účel nastaví conflict. Do samotné mapy ale vstoupí poslední načtený řádek dané dvojice a dotaz nemá řazení. Proto při conflict není bezpečné vyvozovat přesný rozpis podle toho, který duplicitní stav právě vyhrál. Funkce duplicitu ani chybějící časy neopravuje. Její SQL nemá vlastní _probe nebo except a nadřazené sestavení tento call také nezachytí.

## Kdo čeká na potvrzení nového znění

Reconsent nejprve dostane seznam aktivních ID. Nezjištěný seznam dává neznámé počty, úspěšně prázdný seznam známou nulu čekajících. Použijí se pouze účely s dostupným textem a aktivní verzí. Pokud je aktivních verzí více, vybere se nejvyšší číslo každého účelu.

Do čekajících patří pouze řádky status=granted s verzí chybějící nebo nižší než aktivní verze. Odvolaný souhlas a zcela chybějící řádek nejsou v této skupině. Jedna osoba s více zastaralými účely se počítá jednou. To je jiná otázka než počty timestampů v rozpisu nebo aktivní integrace bez dokladu.

Věk čekání se odvozuje od vytvoření vybrané aktivní verze. Počet dní je dolní celá část uplynulých sekund dělených 86 400. Lhůta je překročena až při přísně větším počtu celých dní: s lhůtou 10 dní je 10 dní 23 hodin ještě bez překročení, 11 celých dní už po lhůtě. Čas bez pásma se považuje za UTC. Neznámý vznik verze zachová čekající osobu, ale nedá stáří a nepřičte ji do počtu po lhůtě.

Výchozí hodnota ve zdrojové konfiguraci je **10 dní**, přepínač zastavování je **False**. Starý komentář, který říká výchozí None, není dnešní specifikací. Skutečná instance může hodnotu změnit; dohled přenáší její oznámenou hodnotu. Při neurčené lhůtě zůstává počet po lhůtě None. Tato funkce nic nezastavuje, pouze oznamuje součty a přepínač. Vlastní účinnost pravidla je popsána v [souhlasových službách](../reference/backend/souhlasy-obnoveni.md).

Prázdný seznam dostupných textů znamená neznámé zjištění. Naproti tomu úspěšně zjištěná absence aktivní verze pro tyto účely vrací nuly. Každý ze dvou SQL dotazů reconsentu má vlastní _probe; jejich chyba vrací všechny počty jako neznámé.

## Katalog textů a aktivní integrace

Textový panel předá locale oběma katalogovým funkcím, seřadí účely s textem a připojí seznam chybějících s důvody. Uplny=True vzniká při prázdném seznamu chyb; výjimka dává uplny=None. Tento helper neposuzuje právní správnost a nezjišťuje, jaké znění viděla konkrétní osoba. Historická poznámka ve zdroji o někdejším report_sharing nepřidává tento účel do dnešního seznamu.

Panel sběru je samostatná delegace do reconsent_potreba.prehled_pro_dohled. Předá aktivní ID včetně None a převezme výsledek beze změny. Výjimka vytvoří čtyři nedostupné počty. Nejde o druhý výpočet reconsentu a samotná existence aktivního připojení není potvrzenkou právě přeneseného vzorku. [Návod správce](../dohled/ucty-a-souhlasy.md) vysvětluje význam jednotlivých skupin.

## Co znamená hlavní stav odpovědi

Při neznámém počtu aktivních účtů se vrátí hlavní unknown, neznámý enforcement a dostupný panel katalogu; reconsent a sběr v této zkrácené odpovědi nejsou. Alternativní privacy suppression ponechá účty, enforcement a katalog, ale schová další osobní agregáty. V aktuálním vypnutém k-potlačování se tato větev běžně nepoužívá.

Běžná odpověď má conflict při duplicitě rozpisu, jinak ok. **Ok neříká, že všechny dílčí panely byly zjištěny.** Katalog může mít uplny=None a reconsent nebo sběr neznámý počet, zatímco hlavní odpověď je ok. Čtěte proto vlastní výsledek každého panelu a nepřekládejte hlavní stav jako úplné potvrzení souhlasů.

Žádná z těchto čtecích projekcí neuděluje ani neodvolává souhlas, nepublikuje nové znění a nenahrazuje rozhodnutí člověka. Technická kontrola katalogu není právní schválení obsahu.

## Studijní souhrn a registrace

Studijní dotaz vybírá pouze účty s created_via=study_invite, nejvýše 200 000 řádků bez vlastního řazení. Total je počet vrácených řádků, active aktuální pravdivé is_active a inactive rozdíl. Active_last_7d je vždy None, protože zde není implementovaná schválená definice takové aktivity. Počet přihlášení ani přítok měření se místo ní nedosazuje.

Registrační řada seskupí created_at podle UTC dne; čas bez pásma považuje za UTC. Vypisuje pouze dny s registrací, jako samotné datum bez času. Nejprve vypočítá kumulaci přes všechny známé dny a až pak případně ponechá posledních 200 bodů. První viditelný bod proto může mít kumulaci vyšší než svůj denní počet.

Řádek bez created_at se započte do total, ale ne do časové řady. Tvrzení o rovnosti poslední kumulace a total proto předpokládá úplné časy všech vrácených účtů. Při 201 registračních dnech a jednom účtu denně mají poslední 200 bodů kumulaci od 2 do 201; nejde o reset náboru. Prázdná studie má ok s nulovými počty a prázdnou řadou. K-potlačování se na tuto provozní projekci neuplatňuje.

Služba nevrací osoby, pozvánkové kódy, jejich hashe ani zdravotní výsledky. Počet registrací není dokončení studie nebo důkaz aktivity účastníka. Náborový cíl, procento a graf obstará [samostatná šablona Studie](dohled-studie.md).

## Provedené ověření

Sedm původních funkcí prošlo 51 kontrolami s explicitními syntetickými výsledky SQL, katalogu a delegovaných služeb. Použit byl původní enum účelů. Zdrojové defaulty byly přečteny bez importu skutečné konfigurace. Žádné skutečné účty, souhlasy, pacientské údaje nebo připojení nebyly čteny ani změněny. Ověření je technické a výpočetní, bez právního nebo klinického závěru.
