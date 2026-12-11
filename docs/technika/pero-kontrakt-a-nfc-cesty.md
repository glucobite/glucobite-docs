# Kontrakt pera a skutečné NFC cesty

[Úplná reference 18 jednotek](../reference/mobile/pero-kontrakt-typy-adaptery.md) · [Technická příručka](README.md) · [Továrny a registry](cgm-kontrakty-zdroje-registr.md)

Soubor `insulin_pen_driver.dart` sdružuje typ pera, dávkové DTO a společné rozhraní. Sám neřeší celý sken, import ani nativní protokol. Zdroj byl přečten 5. listopadu 2026; následující rozdíly jsou chováním doloženým kódem, nikoli novým testem fyzického pera.

## Tři odlišná pojmenování

| Třída | Co skutečně dělá v doloženém rozsahu | Jak se k ní dostane volající |
| --- | --- | --- |
| `NovoPen6Driver` | Starší stub. `type` vrátí `PenType.novoPen6`, ale `readDoses()` okamžitě synchronně vyhodí `UnimplementedError`. | Přijatá `PenRegistry` jej vytváří pro `novoPen6` a v default větvi. |
| `NovoPenEchoPlusDriver` | Wrapper. Drží konkrétní `NovoPen6NfcDriver`; čtení předává bez vlastního převodu, filtru nebo catch. | `PenRegistry` jej vytváří pro `novoPenEchoPlus`. Konstruktor může přijmout již vytvořenou závislost. |
| `NovoPen6NfcDriver` | Samostatný již dříve popsaný NFC adaptér v jiném souboru. V této kapitole se čtou pouze omezené kontraktové vazby. | Běžný wizard a skenovací sheet jej vytvářejí nebo drží přímo a používají také jeho `onTransferStarted` a výsledek skenu. |

Podobný název neznamená zaměnitelné chování. Získání instance z továrny může uspět a následné zavolání staršího stubu může selhat, aniž by začalo jakékoli NFC čtení. Přímé UI cesty proto nelze odvodit pouze z existence továrny. Její dříve přijaté algoritmy se zde znovu nepřejímají.

## Typ pera a metadata nejsou měření hardwaru

`PenType` má šest skutečných konstant. `novoPen6` a legacy `novopen6` jsou různé hodnoty. Tento soubor je nesjednocuje; text `@Deprecated` stojí v komentáři a není zde připojenou Dart anotací. `mock`, `none` a `other` existují i přesto, že je getter běžných voleb nenabízí.

`PenTypeExtension.selectableTypes` vždy vytvoří nový měnitelný `List<PenType>` se dvěma položkami v pořadí NovoPen 6 a NovoPen Echo Plus. Debug z něj sestavuje `DropdownButtonFormField<PenType>`. Změna vybraného enumu se ukládá do místního stavu Debug; samotné metadata zde nepřipojují zařízení.

`displayName` dává pevný zobrazovací text, `manufacturer` u tří Novo variant text Novo Nordisk a u ostatních prázdný řetězec. `supportsNfc` je true pro `novoPen6`, `novopen6` a `novoPenEchoPlus`; neověřuje NFC telefonu, oprávnění ani dostupnost konkrétní implementace. Například true pro NovoPen 6 může současně existovat se starším stubem, který číst neumí. Nejde o nové potvrzení výrobce, modelu nebo protokolu.

## Co přesně smlouva čtení slibuje

Abstraktní `InsulinPenDriver` má jen `PenType get type` a `Future<List<InsulinDose>> readDoses()`. Deklarace neobsahují vykonávaný algoritmus. Není zde jednotný callback, cancel, timeout, busy příznak, zámek, generation token ani povinný formát chyby. Také neslibuje, zda implementace data uloží, nebo je pouze vrátí.

Návratový typ `Future<List<InsulinDose>>` nevylučuje synchronní throw před vrácením Future. Přesně to dělá `NovoPen6Driver.readDoses`: jeho tělo není async, nevrací `Future.error` ani prázdný seznam. Chyba se projeví již při volání. Není tím vyvrácena existence odlišného funkčního NFC adaptéru v jiném souboru.

Echo konstruktor přijímá `NovoPen6NfcDriver? nfc`. Při nenulovém argumentu zachová tutéž instanci; při null vytvoří `NovoPen6NfcDriver()` bez vlastních argumentů nastavení a logového zdroje. Není to automatický DI lookup ani závislost libovolného typu `InsulinPenDriver`. Final pole brání výměně reference, nikoli překryvu více operací v držené instanci.

Echo `readDoses` vrací přímo stejné Future od delegované metody. Nic neawaituje, nekopíruje výsledný seznam, nezaokrouhluje jednotky, nefiltruje dávky a nedoplňuje chybu do prázdného výsledku. Synchronní výjimka i chyba delegovaného Future projdou bez vlastního catch. Wrapper sám nepřidává serializaci ani ukončení. Jeho `type` je vždy Echo Plus, bez ohledu na pevný legacy štítek nebo výsledek detekce delegované instance.

Konkrétní NFC adaptér má rozšířený volitelný callback `void Function()? onTransferStarted`. Základní kontrakt a Echo wrapper ho nevystavují. Běžný wizard/sheet proto používá konkrétní driver přímo. Toto je pouze vazba rozhraní a callerů; celá dříve přijatá logika čtení, maskování, nativního protokolu a importu se zde znovu neověřuje.

## Dávka je přenos dat, nikoli potvrzení importu

`InsulinDose` má devět final polí. Povinné jsou `double amount`, `String insulinType`, `String insulinName`, `DateTime timestamp`, `String source` a `String idempotencyKey`. Volitelné `String? insulinSubtype`, `String? penSerial` a `String? note` mají při vynechání null.

Konstruktor pouze uloží předané hodnoty. Nevynucuje kladnost ani konečnost čísla, nevytváří čas nebo idempotency key a nepřevádí časové pásmo. Řetězcové komentáře rapid/long/mixed a novopen6/manual/mock nejsou skutečný validovaný výčet. Prázdný řetězec, nula nebo budoucí čas se zde neodmítají. To není doporučení takový záznam použít; další importní pravidla patří do skutečných callerů.

V omezeném přečteném kontextu NFC adaptér sestavuje DTO z dávkových dat a metadat konfigurace. Průvodce může vytvořit nové DTO se zvoleným inzulinem a zachovat částku, čas, zdroj a klíč. Skenovací helper přijímá a předává seznamy těchto objektů. Samotné vytvoření DTO neříká, že již prošlo deduplikací, bylo připsáno správnému účtu nebo uloženo do databáze.

## Ruční příklady a hranice

Všechny příklady mají stav **NOT_EXECUTED**. Změna jednoho seznamu vráceného z `selectableTypes` nepozmění příští nově vytvořený seznam. Konstrukce DTO bez note ponechá null, nikoli automaticky vygenerovanou poznámku. Samotné přečtení stubového `type` uspěje, ale jeho `readDoses` vyhodí synchronní chybu. Hypotetický úspěšný delegovaný záznam 1,5 U projde Echo wrapperem beze změny; tento mechanický závěr není doklad skutečného NFC čtení, přesnosti pera nebo podpory protokolu.

Doslovné kontrakty, všech deset polí a konkrétní příklad pro každou z 18 jednotek jsou v [referenčních kartách](../reference/mobile/pero-kontrakt-typy-adaptery.md). Žádné nové klinické, hardwarové ani bezpečnostní schválení z této dokumentace neplyne.
