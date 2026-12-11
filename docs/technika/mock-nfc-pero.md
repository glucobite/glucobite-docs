# Mock NFC pera: generování, ukládání a hranice použití

[Reference všech čtyř jednotek](../reference/mobile/mock-nfc-pero.md) · [Technická příručka](README.md) · [Kontrakt pera a skutečné NFC cesty](pero-kontrakt-a-nfc-cesty.md)

Tento modul vytváří syntetickou historii dávek. Název NFC nepřidává skutečnou komunikaci s perem: vlastní tělo nevolá platformní kanál ani NFC službu. Přitom jeho `readDoses()` má konkrétní persistenci — připravené položky vloží prostřednictvím místního DAO před vrácením seznamu. Proto se liší jak od fyzického skenu, tak od čistě paměťového testovacího objektu.

## Registrace není běžný sken

V `injection.dart:571–572` se vytvoří `MockNfcPenDriver(dao: insulinDoseDao)` a zaregistruje singleton konkrétního typu. Není zde registrace jako výchozí `InsulinPenDriver`. Cílené hledání přímých referencí na mock našlo pouze vlastní definici, import a tuto registraci; neprokazuje absolutní nedosažitelnost nepřímým kódem.

Omezeně přečtené skutečné callery používají jiné objekty: Debug vytváří `NovoPen6NfcDriver`, add-pen wizard a scan sheet rovněž drží konkrétní fyzický adaptér. Přijatá `PenRegistry` pro běžné Novo varianty vrací vlastní adaptéry a v default větvi starší `NovoPen6Driver`; mock z této továrny automaticky nevzniká. `selectableTypes` mock nezahrnuje. To jsou vztahy k již popsanému kontraktu, nikoli nové ověření celých UI a NFC algoritmů.

## Jeden výslovný readDoses

Metoda nemá parametry. Zachytí jeden `DateTime.now()` a připraví nový seznam DTO a nový seznam companionů pro DAO. Počet vychází z `3 + nextInt(3)`, tedy 3 až 5 položek. Smyčka pouze generuje; v jejím těle ještě nevolá DAO.

Pro každou položku volí samostatný počet hodin od 0 do 23 a minut od 0 do 59. Odčítá je od stejného zachyceného času. Výsledný čas tedy může být shodný s tímto `now` nebo až o 23 h 59 min starší. Položky zůstávají v pořadí vygenerování, ne v časově seřazeném pořadí. Neprobíhá převod na UTC, kontrola časové zóny ani výběr skutečné poslední dávky.

Další náhodná volba rozliší rychlý a dlouhý typ. Pro první větev je částka převedená na `double` z celého výrazu `2 + nextInt(10)`, pro druhou z `6 + nextInt(20)`. Vznikají tedy celé syntetické částky 2–11 U nebo 6–25 U. **Jde pouze o mechaniku ukázkového generátoru. Čísla nemají význam doporučení, doložení vhodné léčby ani validace fyzického pera.** Názvy inzulinu jsou pevné fixture štítky; nevybírají se z aktuálního uživatelského katalogu.

Každé DTO obsahuje částku, zvolený typ a název, čas, mock zdroj, pevný testovací serial a nový v4 `idempotencyKey`. Volitelné `insulinSubtype` a `note` se nepředávají, takže podle přijatého DTO zůstávají null. Metoda nedoplňuje skutečnou identitu přiloženého pera nebo uživatele.

## Co se předává místnímu DAO

| Companion pole | Původ a význam |
| --- | --- |
| `localUuid` | další samostatné volání `v4()`; není přebráno z `idempotencyKey` |
| `userId` | pevná mock fixture hodnota, nikoli lookup právě přihlášeného účtu |
| `amount`, `insulinType`, `insulinName`, `timestamp` | z odpovídajícího nově vytvořeného DTO |
| `source`, `penSerial`, `idempotencyKey` | z téhož DTO; pevný fixture serial se zde neopisuje |
| `isDeleted` | false |
| `syncStatus` | počáteční označení pending; není potvrzením serveru |
| `createdAtLocal`, `updatedAtLocal` | stejné zachycené `now`, nikoli čas jednotlivé starší dávky |

Metoda po přípravě celé sady jednou provede `await _dao.insertBatch(companions)`. Omezený přijatý DAO kontrakt deleguje do `batch` a `insertAll`. V této cestě se nepřidává vlastní deduplikace, vyhledání existující dávky, režim upsert, samostatný rollback protokol nebo potvrzení synchronizace serveru. Nejde o nové ověření atomické DB transakce ani o telefonní test vlastnictví záznamů.

Teprve po úspěšném dokončení DAO Future vrací metoda svůj původní měnitelný `List<InsulinDose>`. V seznamu nejsou companion pole `localUuid` a `userId`; samotný návrat také neobsahuje nové číslo lokálního řádku či serverový receipt. Generované DTO může existovat v místní proměnné už před uložením, ale při selhání není úspěšně vráceno volajícímu.

## Selhání, opakování a souběh

Vlastní tělo nemá catch nebo retry. Chyba přípravy či selhání DAO vede k chybě `Future`, nikoli k náhradnímu prázdnému seznamu. Zdroj nedává vlastní smlouvu o částečném zápisu nebo vrácení po chybě; tuto otázku nelze uzavřít pouhým přečtením wrapperu DAO.

`Random` má pevný zdrojový seed a žije po dobu instance. Při dalším volání se spotřebovává další stav; nevytváří se znovu pro každý read. Seed zároveň nefixuje čas telefonu ani UUID, takže není zárukou totožných uložených záznamů. Metoda generuje nové klíče při každém běhu a sama opakování nededuplikuje proti historii.

Neexistuje vlastní busy flag, zámek, časový limit, cancel callback, účetní generation token nebo disposal protokol. Dvě souběžná volání mohou mít vlastní připravené seznamy a samostatné DAO Future; tato implementace je neřadí ani nepodmiňuje stejným účtem. Nejde tím o doložený provozní incident — pravidelná UI cesta na mock při tomto omezeném hledání nalezena nebyla.

## Ruční příklady a stav ověření

Všechny příklady jsou **NOT_EXECUTED** a nevytvářejí žádnou dávku. [Samotná deklarace](../reference/mobile/mock-nfc-pero.md#symbol-60fa7e46a6aa16e9) nemá IO účinek. [Konstrukce s DAO A](../reference/mobile/mock-nfc-pero.md#symbol-918a59436a48a4d1) zachová jeho referenci, ale nic nevloží. [Getter bez fyzického pera](../reference/mobile/mock-nfc-pero.md#symbol-02d082906c5f003e) stále vrací mock. [Hypotetická chyba batch zápisu](../reference/mobile/mock-nfc-pero.md#symbol-80451d3c450c8dad) skončí chybou Future; úspěšný seznam následuje až po úspěšném DAO.

Přečteny byly všechny čtyři vlastní jednotky a pouze nutný omezený kontext DI, rozhraní, metadat pera, továrny, DAO a přímých UI callerů. Aplikace, generátor, DAO, databáze, SDK, Git, fyzické pero, síť ani widgety se nespouštěly. Pevné testovací identifikátory a historické soukromé RAW hodnoty se nepřenesly do čistopisu. Nová CALC karta nevzniká: číselná fixture mechanika je vysvětlena u svého vlastníka, ne jako zdravotní pravidlo.
