# Automatické označení prostřiku po skenu

[Technická příručka](README.md) · [NFC import](nfc-pera.md) · [Pravidlo a příklady](../medicina/prostriky.md) · [Uživatelský postup](../uzivatel/inzulin-a-pera.md)

Automatika mění klasifikaci již uloženého záznamu pera. Nevytváří nový záznam podání, nemění množství ani neodesílá příkaz peru. Příznak `isPrime` ovlivní následný výběr pro IOB; odečet náplně pracuje samostatně s inzulinem, který z pera odešel. Výchozí nastavení je vypnuto.

Úplná [reference pravidla a ovladače](../reference/mobile/pera-prostriky.md) zahrnuje 12 symbolů služby a 9 symbolů UI sekce. Datový typ nastavení byl popsán samostatně v [nastavení prostřiku](../reference/mobile/nastaveni-prostriku.md). Zdejší pravidlo bylo vykonáno s paměťovým DAO, nikoli se skutečným NFC perem nebo pacientskou databází.

## Od importu k příznaku

```mermaid
flowchart TD
    A[Skutečně nově vložené dávky skenu] --> B[Rozdělení podle sériového čísla]
    B --> C[Nastavení pera a značky vrácení]
    C --> D[Časové okolí nových řádků]
    D --> E[Stejné pero, novopen6, nesmazané]
    E --> F[Čisté pravidlo dvojic]
    F --> G[Jednotlivé zápisy isPrime]
    G --> H[Značka auto v místním nastavení]
    G --> I[Seznam pro hlášku a Vrátit]
```

`applyAutoPrimeAfterScan` přijímá právě vložené `InsulinDose`. Ignoruje chybějící/prázdný serial a zdroj jiný než `novopen6`; klíče rozdělí podle pera. Pro každé načte normalizované nastavení a UUID se značkou `reverted`. Nevrací se k libovolné dávné historii jen proto, že uživatel pravidlo nově zapnul.

`applyPenAutoPrime` vyhledá časové minimum a maximum skutečně nalezených nových klíčů. Okno rozšíří na obě strany o nastavené minuty. Z načtených řádků znovu vyřadí smazané, cizí serial a jiný zdroj. Samotný čistý helper tyto vlastnosti ve vstupním modelu nemá; musí je zajistit obálka.

Pravidlo zkopíruje a seřadí kandidáty. U každého dosud neoznačeného záznamu s kladným množstvím nejvýše limit+1e−6U hledá první přísně pozdější čas. Rovné časy přeskočí. Rozdíl musí být nejvýše nastavené okno včetně hranice a aspoň jeden člen dvojice musí být z nového skenu. Již ručně vrácené UUID je vyloučeno. Následník se nekontroluje na větší množství, kladnost ani dosavadní příznak prostřiku; může tedy spojit řetěz dvou prostřiků před dávkou.

Zápisy probíhají po řádcích přes `setIsPrimeByPenRule`. Původní DAO zachová stav `pending` u nové dávky bez serverového ID; jinak nastaví `pending_update` pro opravu serverového záznamu. Smazaný řádek neaktualizuje. Každý DAO zápis má vlastní transakci, celá série prostřiků ji ale nesdílí. Do výsledku vstupují pouze nenulové počty změněných řádků a výsledky se řadí podle času.

Skutečné volání je po skenu v `pen_scan_helper` a při vložení připravených dávek v průvodci přidáním pera. Ruční změna v historii používá doprovodnou funkci `recordManualPrimeChange`. Tyto volající cesty byly pro tuto kapitolu přečteny cíleně, nejsou tím nově prohlášeny za celé vykonané UI moduly.

## Dvě úložiště a částečné selhání

Příznak dávky leží v místní databázi, textové značky `auto`/`reverted` v nastavení. Série není společnou transakcí obou úložišť.

| Selhání | Doložený následek |
|---|---|
| Druhý DAO zápis vyhodí po úspěchu prvního | První řádek zůstane označený. Vnitřní metoda vyhodí a vnější obálka zachytí chybu pera, aniž by získala jeho částečný seznam. Návrat obálky proto může být prázdný, ačkoli jeden řádek změnila. |
| Zápis značky auto selže | DAO označení zůstává a řádek se přesto vrátí v seznamu pro hlášku. V historii může chybět doprovodné označení automatického původu. |
| Vrátit změní DAO, ale selže značka reverted | Vrátit vrátí true, avšak ochrana před novým automatickým označením není uložena. Další způsobilá dvojice jej může znovu označit. |
| Vrátit nenajde dávku | Vrací false, přesto se pokusí uložit reverted pro UUID předaného popisu. |
| DAO při Vrátit vyhodí | Výjimka se propaguje; značka se už nezapisuje. |
| Zápis ruční doprovodné změny selže | Chyba je pouze zalogovaná. Samotný příznak dávky mění předchozí operace historie. |

Komentář vnější obálky „chyba ⇒ nic se neoznačí“ tedy není obecná záruka. Ověření s řízenou chybou druhého DAO zápisu doložilo přetrvávající první změnu. Aplikace při dokumentování nebyla opravována.

Ruční přepnutí z dávky na prostřik smaže případnou doprovodnou značku, takže nejde o automatický původ. Odznačení nastaví reverted. Při nezměněném bool se nic neděje. Platnost ochrany závisí také na zachování mapy značek v místním nastavení; nejde o neměnný audit navždy.

## Ovladač v dialogu pera

`PenAutoPrimeSection` je bezstavový widget. Hodnotu normalizuje pro zobrazení a každou změnu vrátí rodiči přes callback. Sám ji neukládá. Přepínač zobrazuje vysvětlení i při vypnutí; při zapnutí přibydou tlačítka limitu a okna. Na dolní/horní hranici je příslušné tlačítko zakázané. Formát limitu ukazuje celé U bez desetinné části, poloviny s jedním místem; čeština/slovenština používají čárku.

Nastavení prostřiků není součástí [serverové zálohy konfigurací per](pera-zaloha-a-barvy.md). Po odstranění pera se jeho pravidlo uklízí; po opětovném přidání začíná vypnuté. Obnova modelu či barvy pera sama neobnoví tuto automatiku.

## Ověření

Dokumentační ověření podpory per má 101 izolovaných kontrol. Pro tuto službu zahrnuje časovou hranici, stejné časy, řetěz, starý/nový sken, množstevní toleranci, zdroj a serial, vynechání smazaných záznamů, částečné DAO selhání, značky a vrácení. Čisté pravidlo přijme i syntetické NaN, protože je neodmítne ani jedna číselná nerovnost; příslušnost takového vstupu do skutečného importu tím není doložena. Bez konečných validních vstupů helper nelze považovat za jejich obecný validátor.

Nebylo znovu vykonáno fyzické NFC čtení, serverová synchronizace změněné dávky, skutečné úložiště ani Flutter hláška. Klinickou správnost klasifikace pravidlový test sám nedokládá.
