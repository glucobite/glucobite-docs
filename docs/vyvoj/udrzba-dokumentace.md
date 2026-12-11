# Údržba a opravy dokumentace

[Rozcestník](../README.md) · [Vývoj](README.md) · [Platnost vydání](../zmeny/vydani.md) · [Testování](testovani.md)

Dokumentace má jeden upravitelný zdroj: soubory Markdown a jejich média ve složce `obsah`. Místní webový náhled je z tohoto zdroje odvozený výstup. Oprava stránky v náhledu by se při příštím sestavení ztratila; změna se proto provádí ve zdrojové kapitole a přenáší do nového výstupu.

## Co znamená pracovní vydání

V1 je průběžně ověřovaný český snímek. Dostupný přepínač vydání a jazyka zatím obsahuje pouze tuto kombinaci. Číslo dokumentace není číslo backendu, mobilní aplikace ani widgetu. [Přehled platnosti](../zmeny/vydani.md) rozlišuje doložený zdroj, sestavení a nasazení a uvádí omezení dosavadního ověření.

Místní náhled je jen pracovní kontrolní pomůcka a sám nic nezveřejňuje; na web se dokumentace přebírá z publikačního exportu. Zdrojový kód je ve dvou repozitářích a licence projektu jsou určené ([Práva a licence](prava-a-licence.md)). Otevřená licence knihovny použité pro zobrazení diagramu neurčuje licenci aplikace nebo textu dokumentace.

## Změna obsahu a její kontrola

1. Najděte kapitolu podle scénáře a její zdrojový název v patičce. Přečtěte návazné API, datové pole, pravidlo nebo referenční kartu, kterých se oprava týká.
2. Ověřte poslední doložený stav implementace a jeho časovou platnost. Starý plán ani komentář v kódu sám nepřebíjí novější vykonávanou logiku. Je-li stav nejasný, popište přesně hranici znalosti; nevydávejte plánované chování za dostupnou funkci.
3. Upravte kanonický Markdown a příslušné protějšky: uživatelský postup, technický tok a podle dopadu výpočetní nebo bezpečnostní výklad. Změna jednotky má dopad i na příklady, tabulky, import a report.
4. Aktualizujte pracovní evidenci zdroje, rozhodnutí o platnosti a skutečně provedených kontrol. Interní pracovní soubory se neodkazují z čtenářského obsahu.
5. Zkontrolujte význam, relativní odkazy včetně kotev, povolené soubory, média, hledání a čitelnost místního náhledu. Vizuální kontrola nenahrazuje ověření správnosti výpočtu nebo průchod fyzickým zařízením.

Při změně zdrojů porovnejte jejich otisky s posledním ověřeným snímkem. Neměnné kapitoly není třeba znovu prohlašovat za nově otestované; změněná závislost naopak může zneplatnit i stránku, jejíž vlastní text se nezměnil. Datum poslední úpravy souboru není samo datem změny funkce.

<a id="oprava-stranky"></a>

## Oprava stránky

Připomínku předejte správci dokumentace zavedeným kanálem projektu. Uveďte název nebo relativní cestu stránky, vydání, nadpis dotčeného oddílu, chybný výrok a navržené správné znění s podkladem. U nefunkčního postupu připojte očekávané a skutečné chování a verze použitých částí systému. Ukázky anonymizujte; přístupové tokeny, osobní zdravotní záznamy a soukromé adresy do připomínky nepatří.

Veřejný odkaz na hlášení chyby není dosud určen. Patička náhledu proto vede na tento postup a neslibuje odeslání formuláře nebo založení požadavku. Návrh opravy se nestává platným popisem funkce pouhým přijetím zprávy; správce jej musí porovnat se zdrojem a ověřit návaznosti.

## Formát přenositelný mezi prostředími

Kapitoly používají běžné nadpisy, seznamy, tabulky, odkazy a oplocené bloky kódu. Soubory a odkazy zůstávají relativní vůči zdrojové kapitole. Nadpisy s odkazy neměňte bez aktualizace příchozích odkazů; pro dlouhodobé identifikátory lze použít výslovnou kotvu. Schéma nebo referenční karta má zůstat dohledatelná i po přesunu souboru.

Diagram je uložen jako text v bloku `mermaid`, aby šel číst a upravovat spolu s dokumentací. GitHub umí takové bloky zobrazit jako diagramy; místní náhled používá vlastní lokální kopii Mermaid a současně nabízí původní text diagramu. Kompatibilita syntaxe se musí ověřit při změně použitých konstrukcí nebo verze rendereru. Dostupnost této funkce v GitHubu sama nedokládá zveřejnění či vizuální kontrolu konkrétního soukromého vydání. [Oficiální popis Mermaid a podpory GitHubu](https://mermaid.js.org/intro/getting-started.html).

Vzorce musí mít vysvětlení proměnných a jednotek čitelné i bez speciálního matematického rendereru. Obrázek potřebuje smysluplný alternativní text, popisek, původ a vazbu na ověřený stav. Snímek místního náhledu dokumentace není snímek aplikace v telefonu. Prázdný stav, chyba a omezené oprávnění jsou samostatné stavy rozhraní; ilustrační obrázek je nesmí vydávat za provedený průchod.

## Výběr pro náhled a pozdější publikaci

Výstup vzniká jednosměrně z výslovného seznamu povolených Markdown souborů a médií. Ke každé položce se uchovává otisk. Nesoulad zdroje s tímto seznamem musí sestavení zastavit nebo vést k novému vědomě vytvořenému snímku. Pracovní zápisky, zadání, kontroly, interní registry a neveřejné aplikační podklady se do čtenářského výstupu nekopírují.

Stejná hranice platí pro vyhledávací index, náhledy obrázků a stahovatelné zdroje. Nestačí skrýt odkaz v navigaci: interní soubor nesmí být přítomen ani jako neodkazovaný soubor výstupu. Každý místní odkaz musí mířit na povolený dokument nebo médium; odkaz mimo tento výběr je chyba. Externí citace zůstávají odkazy, nikoli automaticky stahovaným obsahem.

Před veřejným vydáním se samostatně schvaluje publikační výběr, údaje v textech a médiích, licence, verze i cílové umístění. Schválení místního pracovního náhledu tuto kontrolu nenahrazuje. Dosud nezveřejněný obsah se nevykazuje jako veřejně ověřený web. Přehled původu médií, licencí knihoven a otevřených rozhodnutí je v kapitole [Práva, licence a třetí strany](prava-a-licence.md).

## Odpovědnosti a opakování kontrol

Správce implementace dokládá chování a zdroje, autor dokumentace srozumitelný a provázaný výklad, provozovatel skutečné nasazení a odborný posuzovatel medicínské závěry. Tyto role mohou vykonávat různí lidé; zelený technický test nenahrazuje ostatní posouzení.

Kontrolu vyvolejte při změně funkce, rozhraní, výpočtu, výchozí hodnoty, oprávnění, instalačního postupu nebo verze rendereru. Před každým vydáním projděte stav úplnosti, odkazy, média, vyhledávání, dostupné verze a jazyky, úzkou obrazovku a publikační výběr. Po vydání ověřte skutečně dostupné stránky a odlište jejich identitu od právě rozpracovaných zdrojů. Automatizované sledování ani periodické zveřejňování není tímto textem zapnuto.
