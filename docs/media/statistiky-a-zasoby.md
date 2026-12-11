# Obrazové scénáře Statistik a Zásob

[Statistiky](../uzivatel/statistiky.md) · [Zásoby](../uzivatel/zasoby.md) · [Uživatelská příručka](../uzivatel/README.md).

Tyto scénáře určují potřebné ukázky. Snímky telefonu dosud nebyly pořízeny; tato stránka nedokládá nativní průchod ani klinickou platnost výsledků. Každý budoucí snímek musí uvést skutečnou verzi, jazyk, zařízení, datum a syntetické prostředí.

## Den a kalendář

**ID `MEDIA-STATISTICS-DAY`.** Ze syntetického dne otevřít kalendář, ukázat české OK/Zrušit, změnu dne a návrat do výživové karty. Zvlášť zachytit prázdný den a chybu, bez skutečných zdravotních údajů.

Soubor zatím neexistuje. Navržený alternativní text: Den a kalendář — ovladače, zvolený stav a výsledek konkrétního kroku.

## Místní dávky a souhrny

**ID `MEDIA-STATISTICS-DOSES`.** Porovnat Týden a Měsíc, rychlý a dlouhý inzulin, celkem, průměr a tooltip. Syntetický dnešní záznam nesmí být vydáván za zahrnutý. Nulový sloupec nedokazuje nepodání dávky.

Soubor zatím neexistuje. Navržený alternativní text: Místní dávky a souhrny — ovladače, zvolený stav a výsledek konkrétního kroku.

## CGM a TIR

**ID `MEDIA-STATISTICS-CGM`.** Ukázat osobní cíle, pevnou podmez3,9, TITR, GMI a jeho nedostatečný stav; vedle toho vývoj TIR. Popisky a grid zachytit podle skutečného vykreslení, bez domyšlené čáry 70.

Soubor zatím neexistuje. Navržený alternativní text: CGM a TIR — ovladače, zvolený stav a výsledek konkrétního kroku.

## Odlišná okna IOB a stresu

**ID `MEDIA-STATISTICS-IOB-STRESS`.** Při volbě 3měsíce zachytit samostatné omezení IOB7dní a stresu 30dní, legendy a pomocné měřítko IOB×2. Doplnit nedostatek bodů; neoznačovat vztah za příčinu.

Soubor zatím neexistuje. Navržený alternativní text: Odlišná okna IOB a stresu — ovladače, zvolený stav a výsledek konkrétního kroku.

## ISF a kategorie jídel

**ID `MEDIA-STATISTICS-ISF-MEAL`.** Ukázat odhad i pomlčku, blok a spolehlivost; odděleně počet jídel a jednotlivé dávky v kategorii. Změna období nesmí předstírat filtrování uloženého ISF.

Soubor zatím neexistuje. Navržený alternativní text: ISF a kategorie jídel — ovladače, zvolený stav a výsledek konkrétního kroku.

## Nápověda a neúplné výsledky

**ID `MEDIA-STATISTICS-HELP-ERROR`.** Otevřít skutečný informační dialog a zavřít Rozumím. Zachytit částečný výpadek a obnovu aktivní volbou, s rozlišením počátečního prázdna a dokončené odpovědi. Semantics ověřit zvlášť skutečnou čtečkou.

Soubor zatím neexistuje. Navržený alternativní text: Nápověda a neúplné výsledky — ovladače, zvolený stav a výsledek konkrétního kroku.

## Seznam, prázdno a chyba

**ID `MEDIA-SUPPLIES-LIST`.** Zachytit prázdný i naplněný seznam a chybu načtení. Ukázat, že Přidat v chybové kartě opakuje načtení; odhad neznámý není nulová zásoba.

Soubor zatím neexistuje. Navržený alternativní text: Seznam, prázdno a chyba — ovladače, zvolený stav a výsledek konkrétního kroku.

## Formulář zásoby senzorů

**ID `MEDIA-SUPPLIES-SENSOR`.** Přidat syntetickou zásobu senzoru, zkontrolovat typ a dobu jednoho kusu, množství, chybu a Zrušit. Při úpravě ukázat, že množství znamená nový celkový stav.

Soubor zatím neexistuje. Navržený alternativní text: Formulář zásoby senzorů — ovladače, zvolený stav a výsledek konkrétního kroku.

## Formulář zásoby inzulinu

**ID `MEDIA-SUPPLIES-INSULIN`.** Přepnout rychlý/dlouhý inzulin, ukázat výběr pera a jeho plnou kapacitu, pozdní předvyplnění a kontrolu před Uložit. Nezaměnit kapacitu za zbývající náplň otevřeného pera.

Soubor zatím neexistuje. Navržený alternativní text: Formulář zásoby inzulinu — ovladače, zvolený stav a výsledek konkrétního kroku.

## Doplnění a nabídka Znovu

**ID `MEDIA-SUPPLIES-RESTOCK-RETRY`.** V izolovaném syntetickém prostředí ukázat dialog Doplnit s předvyplněnou 1, Zrušit a řízenou chybu. Opakování musí zachovat stejnou operaci i množství; nové klepnutí je další operace. Nepoužívat skutečnou zásobu.

Soubor zatím neexistuje. Navržený alternativní text: Doplnění a nabídka Znovu — ovladače, zvolený stav a výsledek konkrétního kroku.

## Smazání a neznámý odhad

**ID `MEDIA-SUPPLIES-DELETE-UNKNOWN`.** Předem připravit nepotřebnou syntetickou položku, ukázat přímé smazání bez potvrzovacího dialogu a nový seznam. Zvlášť zachytit pomlčku odhadu a nízkou zásobu; bez slibu zrušení všech systémových oznámení.

Soubor zatím neexistuje. Navržený alternativní text: Smazání a neznámý odhad — ovladače, zvolený stav a výsledek konkrétního kroku.

## Naskladnění v průvodci

[Úplný postup](../uzivatel/naskladneni-v-pruvodci.md) rozlišuje vytvoření nového řádku od doplnění zásoby. Následující snímky jsou připravené scénáře; nebyly pořízeny.

### Nepovinný krok Zásoby

**ID `MEDIA-STOCK-WIZARD`.** Ukázat skutečný krok za perem, načítání a seznam, Senzory/Inzulín a pokračování Další. Prázdno po řízeném selhání GET doložit odděleně; neoznačit je za jistě prázdný sklad.

Soubor zatím neexistuje. Navržený alternativní text: Nepovinný krok Zásoby – skutečné ovladače, jednotky a stav výsledku.

### Náhradní senzory a změna štítku

**ID `MEDIA-STOCK-SENSOR`.** Zvolit Libre a Dexcom, ukázat změnu doby 14/10 a zachovaný počet, práh v kusech, chybějící množství a Teď ne. Nezahrnout nasazený senzor.

Soubor zatím neexistuje. Navržený alternativní text: Náhradní senzory a změna štítku – skutečné ovladače, jednotky a stav výsledku.

### Náhradní náplně a plná kapacita

**ID `MEDIA-STOCK-INSULIN`.** Porovnat neutrální vstup průvodce a nabídku po peru, ověřit typ, název a plnou kapacitu. Pole Náplně / pera navíc nezahrnuje náplň v peru; práh je ve dnech.

Soubor zatím neexistuje. Navržený alternativní text: Náhradní náplně a plná kapacita – skutečné ovladače, jednotky a stav výsledku.

### Čekání, zavření a ověření výsledku

**ID `MEDIA-STOCK-UNCERTAIN`.** Jen v izolovaném syntetickém prostředí zachytit průběh, vypnutá tlačítka, řízenou chybu po uložení a kontrolu hlavního seznamu před dalším vytvořením. Zavření nevydávat za zrušení požadavku.

Soubor zatím neexistuje. Navržený alternativní text: Čekání, zavření a ověření výsledku – skutečné ovladače, jednotky a stav výsledku.
