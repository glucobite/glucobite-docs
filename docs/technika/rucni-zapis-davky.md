# Ruční dávka: od návrhu k místnímu zápisu

[Technika](README.md) · [Návod](../uzivatel/inzulin-a-pera.md#zadat-dávku-ručně) · [Karta návrhu](karta-navrhu.md) · [Reference všech funkcí](../reference/mobile/rucni-zapis-davky.md)

Formulář **Přidat dávku** zaznamenává množství, typ a čas inzulinu. Záznam následně vstupuje do synchronizace a výpočtů. Přijetí návrhu kalkulačky a uložení dávky jsou dva samostatné kroky; žádný z nich fyzicky nepodává inzulin.

Zdrojový mobil **1.32.0+46** přidává na kartu volbu **Zapsat dávku ručně**. Předvyplní stávající formulář a nechá jej zkontrolovat a uložit uživatelem. Produkční instalace této verze není doložena; [evidence vydání](../zmeny/vydani.md) odděluje zdroj, hlášenou zkušební APK a provozní stav. Průchod formuláře na telefonu v tomto dokumentačním běhu neproběhl.

## Vstupní cesty a vlastnictví

| Vstup | Počáteční čas a množství | Vazba při uložení |
|---|---|---|
| Běžná akce Přidat dávku | Nynější čas, 1 U jako výchozí vyplnění | U rychlé dávky se může použít právě čekající návrh |
| Doplnit dávku neznámé velikosti | Čas neúplného záznamu; bez zadaného množství opět 1 U | UnknownDoseId zakáže připojení čekajícího návrhu a po uložení označí záznam jako vyřešený |
| Zapsat dávku ručně z karty | Vybrané množství z karty, nynější čas formuláře | Stejná společná dvojice pending klíčů jako u běžné rychlé dávky |

Příznak **Předvyplněno z karty dávky** řídí jen vysvětlení původu. Sám nenese ID jídla, návrhu ani účtu. Běžné otevření tedy není bez vazby jen proto, že nebylo vyvoláno kartou; naopak otevření z karty nezaručuje vazbu, pokud zápis pomocných preferencí selhal.

## Výběr předvyplněných jednotek

Tlačítko existuje pouze tehdy, když `davkaKRucnimuZapisu` vrátí hodnotu. Zobrazená dávka pod 0,05 U je vyřazena. U ostatních hodnot selector projde serverové řádky Na pero v pořadí **návrh → historie → gramy**. Shodu určuje `NaPero.patriK`: absolutní rozdíl od čísla karty je menší než 0,05 U a základ řádku není v nulovém pásmu.

První odpovídající řádek vrátí své `davkaU`, pokud má stav `davka` a číslo nejméně 0,05 U. Při jiném stavu nebo chybějícím čísle skončí s null; další shodné řádky už nezkouší. Bez odpovídajícího řádku převezme hlavní číslo karty. Aktivní záložka není samostatným argumentem. Pokud by nekonzistentní podklady nabízely více odlišných shod, rozhodne uvedené pořadí.

Selector sám nepočítá novou dávku, nezaokrouhluje na krok ani nečte příznak stropu. Obvyklá nula na stropu je vyřazena přes číselnou podmínku. Původní komentář o převzetí přesně zobrazeného řádku nesmí zastřít tyto skutečné podmínky. Syntetický příklad: karta 2,8 U a odpovídající Na pero 2,5 U předvyplní **2,5 U**, zatímco původní `onConfirm` stále dostane **2,8 U**.

## Přijetí a otevření formuláře

~~~mermaid
sequenceDiagram
  participant U as Uživatel
  participant K as Karta návrhu
  participant C as Cubit a API
  participant P as Místní preference
  participant F as Ruční formulář
  participant D as Místní databáze
  U->>K: Zapsat dávku ručně
  K->>C: Přijmout návrh a znovu ověřit podklady
  C-->>K: Přijatý návrh nebo null
  K->>P: Pomocné ID a čas návrhu
  K->>K: Zavřít kartu, předat onConfirm
  K->>F: Otevřít s vybraným množstvím
  U->>F: Zkontrolovat množství, typ a čas
  U->>F: Uložit
  F->>D: Nová ruční dávka ve frontě
  F->>C: Spustit sync a actualDose bez čekání
~~~

Diagram zachycuje úspěšnou větev. Null po potvrzení nebo odpojený context formulář neotevře. Chyba uložení pomocných preferencí může ponechat přijatý návrh bez místní vazby; helper ji nepřevádí na zrušení serverového přijetí. Množství pro formulář je zachycené před potvrzením a po jeho návratu se z nové odpovědi znovu nevybírá.

Navigátor se získá před čekáním a zavřením karty. Otevření formuláře se neawaituje až do jeho návratu. Případný dialog pozdního vzestupu se může následně nabídnout, je-li původní context ještě mounted a původní návrh má příslušný příznak i čas. Není doloženo, že skutečný Flutter průchod vždy zobrazuje oba dialogy ve stejném pořadí; izolované ověření pouze ukazuje, že metoda na zavření formuláře nečeká.

**Zavření formuláře před Uložit nevytvoří dávku.** Předchozí serverové přijetí ani pomocné pending klíče tím tato stránka nevrací. Uložení jídla vlastní rodičovský průchod a probíhá odděleně; vazby popisuje [rychlé přidání](rychle-pridani.md).

## Pole, krok a čas

Kladné počáteční množství se přebírá beze změny, jinak se použije 1 U. Ovladače přičítají nebo odečítají 0,5 U. Pro výchozí celou nebo půljednotkovou hodnotu vede minus nejníže k 0,5 U; obecné předvyplnění se ale na tuto mřížku nenormalizuje. Při 0,7 U je minus povolené a odečte 0,5 U. Plus nemá vlastní horní mez a `_save` množství znovu nevaliduje.

Text množství má nejvýše jednu desetinnou číslici, interní číslo se tím nemění. Například syntetických 2,25 U se zobrazí jako 2,3 U. Jde o popis formátovacího kontraktu, nikoli doporučenou hodnotu nebo důkaz, že současný server takový konkrétní návrh vytvoří.

Výchozí typ je rychlý a podtyp Fiasp. Na pozadí se načte první nedávná rychlá dávka s neprázdným podtypem v pořadí DAO; pokud je její kód podporovaný, nahradí počáteční volbu. Čtení nemá ochranu před přepsáním mezitím změněné volby uživatele. Pomalý typ podtyp skrývá a při ukládání posílá null.

Datum běžně nabízí posledních sedm dní. Při již předvyplněném starším záznamu prodlouží dolní mez na jeho čas. Budoucnost kontroluje vůči okamžiku před otevřením obou dialogů. Výsledek skládá v místním pásmu s nulovými sekundami. Popisky Dnes/Včera/před N dny jsou pouze zobrazení; poslední používá rozdíl místních půlnocí v celých 24 hodinách, což má mez při změně letního času.

Nová jehla se nabízí, pokud existuje libovolné pero se zapnutým hlídáním jehly, i jiného typu inzulinu. Zatržení samo nezapisuje výměnu. Vlastní spotřeba náplně a případný náhradní výběr první sledované jehly nastávají až po dávce; [příručka per](../uzivatel/inzulin-a-pera.md) vysvětluje jejich odlišný význam.

## Co přesně znamená Uložit

`_save` nastaví synchronní zámek ještě před prvním await. Zachytí množství, typ, podtyp, čas, poznámku a UUID jednoho formuláře. Čekající návrh čte pouze pro rychlý inzulin a mimo doplňování neznámé dávky. Před insertem vyhledá stejné UUID; nalezený řádek znovu nevkládá.

Nový místní řádek má původ `manual`, stav `pending`, aktuálně přečtené ID účtu a případné ID návrhu. Množství a čas jsou skutečně zachycené vstupy formuláře; během čekání je změna polí tohoto pokusu nepřepíše. Prázdná trimovaná poznámka se ukládá jako null. Rapid nese podtyp a odpovídající název, long podtyp null a název Pomalý.

Po této fázi se dávka považuje za uloženou. Odděleně se spouští reakce připomínek, označení doplněné dávky, synchronizace, odečet náplně a potvrzení skutečné dávky návrhu. Závada těchto pozdějších kroků již nemá tvrdit, že místní dávka nevznikla. Opakované UUID také přeskočí nový odečet a potvrzení, ale znovu spustí synchronizaci.

| Situace | Chování formuláře |
|---|---|
| Chyba získání DAO, vyhledání klíče nebo insertu | Při mounted odemkne, zobrazí neúspěch, nezavře |
| Nelze synchronizaci vůbec spustit | Dávka zůstává; použije text o pozdějším odeslání |
| Synchronizace selže až v asynchronním výsledku | Pouze log; původní hláška Uloženo se nemusí změnit |
| Potvrzení actualDose selže | Dávka zůstává, chyba se loguje a pending klíče obvykle zůstanou |
| Formulář je po čekání odpojený | UI se již nezavírá, samotný místní insert se tím ale neruší |

Stabilní UUID chrání jedno otevření a jeho opakování. Nový formulář získá nový klíč. Rovněž záznam téže dávky následným NFC není totožný klíč, takže tato ochrana sama obě cesty neslučuje. Pokyn vedle nové akce na kartě proto výslovně říká dávku z pera znovu ručně nezapisovat.

## Pomocná vazba a souběh

`_peekPendingSuggestionId` přečte ID a čas bez konzumace. Stáří přísně přes 30 minut znamená null, rovnost ještě projde. Budoucí značka není zvlášť odmítnuta. Rozhoduje čas uložení návrhu, nikoli zadaný čas injekce. Samotná dvojice klíčů nemá v tomto helperu vlastní kontrolu účtu.

`_confirmPendingSuggestion` dvojici znovu načte. Při expiraci ji odstraní; jinak po úspěšném HTTP potvrzení odstraní oba klíče. Neověřuje, zda se během čekání nezměnily. V řízeném souběhu potvrzení ID 55 dokončilo po zapsání nového ID 66 a odstranilo i novou dvojici. Navíc ID vložené do řádku a později potvrzované ID nemusejí při takové změně být shodná. Toto omezení je evidováno jako FIND-D3-620; neproběhl telefonní incident ani skutečné API volání.

Samostatný nález FIND-D3-619 se týká vlastníka dávky: `_save` jej nezachytí s ostatními poli a nepoužije generaci účtu. Po čekání na DAO čte nové `AccountScope.userId`. Původní tělo v řízeném prostředí vložilo zachycené údaje původního formuláře pod změněným ID 22 i při mounted=false. Je to doložená vlastnost tohoto místa zápisu; skutečné odhlášení, router, úklid databáze a přihlášení jiného účtu nebyly společně vykonány, takže nelze tvrdit reprodukovaný únik dat v celém telefonu.

## Rozsah ověření

**43 kontrol** pokrývá původní výběr Na pero, přijetí, předání formuláři a inicializační výraz. **33 kontrol** vykonává původní ukládání, oba pending helpery a formátovač. Závislosti DAO, preferencí, identity, API, navigace, připomínek a úložišť jsou výslovné paměťové nosiče. Původních 148 nezměněných definic karty má doloženou shodu tokenů i metadat; tři změněné byly nově přezkoumány a přesunutý callback má zachovaný odkaz.

Všech 37 definic formuláře má významovou referenci. Vykreslení, dialogy data, načítání podtypu, skutečná náplň/jehla, uložiště, synchronizace a telefonní průchod jsou od vykonaných těl odlišené. Tato kontrola není ověření klinické vhodnosti dávky. Vlastník: mobilní evidence inzulinu. [Podrobný záznam ověření](../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka).

[Přesný místní DAO kontrakt](inzulinove-davky-dao.md) a [sloupce, identity a defaulty](inzulinove-davky-schema.md) rozlišují kontrolu formuláře od samotného databázového zápisu.
