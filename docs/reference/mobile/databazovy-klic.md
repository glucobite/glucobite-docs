# Klíč místní databáze a sloty

[Technický tok a meze obnovy](../../technika/mistni-db-klic-a-obnova.md) · [Účet a vlastní data](../../uzivatel/ucet-a-data.md) · [Reference](../README.md)

Zdroj: `mobile/lib/core/services/db_encryption_service.dart`, SHA-256 `51806a7ce685d3855a0be9e22e7184c51e0b4515d4ebc037e77058178fe911cc`. Celý vlastní soubor byl přečten. Tato stránka pokrývá **21 vlastních jednotek**; počet sekundárních deklarací je **11**. Identifikátory původní inventury jsou zachované; anonymní role už patří do počtu jednotek. Generované metody se nepřičítají.

**Ověření:** významy jsou odvozené staticky ze zdroje a přímých souvislostí. Aplikace, storage, preference, DB, test ani zařízení nebyly spuštěné. `NOT_EXECUTED` označuje tuto hranici důkazu a nenahrazuje níže popsané skutečné možné účinky metod. Stav sestavení či instalace má vlastní [matici vydání](../../zmeny/vydani.md).

## Jednotky

- [DbEncryptionService](#symbol-55ad321b50855e99)
- [DbEncryptionService.new](#symbol-54dd80ccff9da192)
- [DbEncryptionService.nazevSlotu](#symbol-2eb7347393b67071)
- [DbEncryptionService.getOrCreateKeyHex](#symbol-4dc474d166523fbb)
- [DbEncryptionService.getOrCreateKeyHex.@callback:1](#symbol-43b311cbadae8749)
- [DbEncryptionService.getOrCreateKeyHex.@map:1](#symbol-db798858e231a9a3)
- [DbEncryptionService._najdiPrazdnySlot](#symbol-5ee9e89e9ce0001c)
- [DbEncryptionService._ctiSOpakovanim](#symbol-384c485d4fb76cb0)
- [DbEncryptionService._zapisOverene](#symbol-60691b53f4f1bb8b)
- [DbEncryptionService._pockej](#symbol-815f6a41eb2cfa41)
- [DbEncryptionService._nactiAktivniSlot](#symbol-7357197565d365ce)
- [DbEncryptionService._ulozAktivniSlot](#symbol-bb4d948f4f247739)
- [DbEncryptionService._klicTuUzByl](#symbol-f06367cd6e588544)
- [DbEncryptionService._oznacZeKlicExistuje](#symbol-4cf89d80279cd0f7)
- [DbEncryptionService._zapisZtratu](#symbol-6586d06d1767a5a5)
- [DbEncryptionService.isMigrationMarkedComplete](#symbol-809c28bda5f63ca5)
- [DbEncryptionService.markMigrationComplete](#symbol-2918bcf29f1c54b8)
- [DbEncryptionService.clearSyncCursorsForFreshResync](#symbol-769540bd55cefb46)
- [_Cteni](#symbol-81e5744a154cc786)
- [_Cteni.hodnota](#symbol-08d3004839a15f74)
- [_Cteni.chyba](#symbol-8ad67c7fc16c939f)

<a id="symbol-55ad321b50855e99"></a>

## `DbEncryptionService`

`SYMBOL-55ad321b50855e99` · class · deklarace ř. 14, původní rozsah inventury 10–352 (může zahrnovat úvodní komentář).

```dart
class DbEncryptionService
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spravuje klíč SQLCipher, jeho verzované sloty a značku dokončení šifrovací migrace. |
| Vstupy | Instance má konkrétní FlutterSecureStorage, pauzu mezi opakovanými pokusy a paměťový příznak ztráty. Obsah klíče není vstupem konstruktoru. |
| Výstup | Objekt poskytující klíč jako hexadecimální text, operace migrační značky a čištění synchronizačních kurzorů. |
| Postup a větve | Odděluje čtení existujícího klíče, zjištění ztráty, nalezení prázdného slotu, generování a ověřený zápis. Diagnostické značky ukládá do preferences, samotný klíč do secure storage. |
| Možné účinky při volání | Volání jejích metod může číst nebo zapisovat storage a preferences, generovat náhodná data a odstranit synchronizační kurzory. Samotná deklarace třídy tyto operace neprovádí. |
| Chyby a meze | Není společnou transakcí klíče, ukazatele slotu a databázového souboru. Třída nezkouší všechny staré klíče proti DB a nezaručuje obnovení neodeslaných řádků. |
| Volající a souvislosti | _openConnection vytváří službu při prvním skutečném otevření; přípravné a recovery helpery ji pak používají. Testové factory předávají náhradu storage a nulovou pauzu. |
| Čas a souběh | Pole instance se inicializují synchronně. Asynchronní metody mají vlastní čekání; třída nemá společný in-flight zámek mezi dvěma instancemi nebo současnými žádostmi o klíč. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 1](../../technika/mistni-db-klic-a-obnova.md#localdb-example-01). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-54dd80ccff9da192"></a>

## `DbEncryptionService.new`

`SYMBOL-54dd80ccff9da192` · constructor · deklarace ř. 15, původní rozsah inventury 15–19 (může zahrnovat úvodní komentář).

```dart
DbEncryptionService({FlutterSecureStorage? storage, Duration pauzaMeziPokusy = const Duration(milliseconds: 400)})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří službu nad zvoleným zabezpečeným úložištěm a nastaví délku pauzy. |
| Vstupy | Nepovinné storage typu FlutterSecureStorage?; null zvolí const FlutterSecureStorage(). Nepovinná pauzaMeziPokusy má default Duration(milliseconds: 400). |
| Výstup | Nová DbEncryptionService s final odkazy _storage a _pauza; klicBylZtracen začíná false. |
| Postup a větve | Vybere injektovanou nebo výchozí storage a uloží předanou Duration. Hodnotu pauzy dále nevaliduje. |
| Možné účinky při volání | Inicializuje pouze objekt a jeho závislost. Nečte klíč, soubor ani preferences. |
| Chyby a meze | Záporná nebo nulová pauza je přijata a pozdější helper ji nečeká. Konstrukce nepotvrzuje dostupnost nativního trezoru. |
| Volající a souvislosti | _openConnection používá výchozí konstrukci; testové helpery například _sluzba předávají náhradu a Duration.zero. |
| Čas a souběh | Synchronní konstruktor bez await. První storage operace nastane až v později zavolané metodě. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `storage` | `FlutterSecureStorage?`; nepovinný pojmenovaný | `null` | Náhrada zabezpečeného úložiště; null vybere výchozí FlutterSecureStorage. Konstruktor neověřuje funkčnost nativní storage. | Nevztahuje se |
| `pauzaMeziPokusy` | `Duration`; nepovinný pojmenovaný | `const Duration(milliseconds: 400)` | Čekání mezi opakovanými pokusy. Bez dolní meze; pomocník čeká jen kladnou Duration. | duration |

[Konkrétní neprovedený příklad 2](../../technika/mistni-db-klic-a-obnova.md#localdb-example-02). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-2eb7347393b67071"></a>

## `DbEncryptionService.nazevSlotu`

`SYMBOL-2eb7347393b67071` · method · deklarace ř. 53, původní rozsah inventury 51–54 (může zahrnovat úvodní komentář).

```dart
static String nazevSlotu(int slot)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Převede číslo slotu na jméno úložného klíče. |
| Vstupy | Povinný poziční int slot. Hodnoty nejvýše 1 používají původní jméno, ostatní vlastní číselnou příponu. |
| Výstup | String db_sqlcipher_key nebo db_sqlcipher_key_v následovaný číslem slotu. |
| Postup a větve | Vyhodnotí slot <= 1; při false sestaví jméno interpolací. Neomezuje horní číslo na 64. |
| Možné účinky při volání | Žádné I/O ani změna instance; pouze vytvoření návratového řetězce. |
| Chyby a meze | Záporné číslo také mapuje na původní slot. Toto je pojmenování, nikoli kontrola oprávnění, existence nebo platnosti obsahu slotu. |
| Volající a souvislosti | getOrCreateKeyHex a _najdiPrazdnySlot; testy také volají veřejný visibleForTesting helper. |
| Čas a souběh | Synchronní převod při každém volání, bez await, časovače nebo cache výsledků. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `slot` | `int`; povinný poziční | `Bez defaultu` | Číslo jména klíčového slotu. <=1 mapuje na původní jméno; helper sám nemá horní limit. | Nevztahuje se |

[Konkrétní neprovedený příklad 3](../../technika/mistni-db-klic-a-obnova.md#localdb-example-03). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-4dc474d166523fbb"></a>

## `DbEncryptionService.getOrCreateKeyHex`

`SYMBOL-4dc474d166523fbb` · method · deklarace ř. 87, původní rozsah inventury 63–193 (může zahrnovat úvodní komentář).

```dart
Future<String> getOrCreateKeyHex()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Získá dosavadní použitelný klíč nebo vytvoří a ověří nový ve vybraném prázdném slotu. |
| Vstupy | Bez parametrů; používá storage, preferences s aktivním slotem a značkou vytvoření, formát 64 hex znaků, maximum hledání 64 slotů a pravidla opakování. |
| Výstup | Future\<String> s platným hex klíčem. Dosavadní hodnota se vrací malými písmeny; nová vzniká ze 32 náhodných bajtů. |
| Postup a větve | Načte aktivní slot a jeho hodnotu, pak přechází přes bezprostředně vyšší obsazené sloty. Platný nalezený klíč vrátí po pokusu doplnit diagnostickou značku a ukazatel. Jinak odvodí ztrátu ze značky, chyby čtení, čísla slotu nebo neplatného formátu. Vyhledá prokazatelně prázdný slot, vytvoří klíč, zapíše jej se zpětným ověřením a zkusí uložit značky. |
| Možné účinky při volání | Čtení storage a preferences; případný zápis nového klíče, značky vytvoření, poslední ztráty a aktivního slotu; generování Random.secure a logování průběhu bez výslovného logování návratového klíče. |
| Chyby a meze | Mezera nebo chyba ve vyšším slotu ukončí souvislé hledání. Chyby preferences se potlačují a bool zápisů se neověřuje. Vyčerpání slotů či přetrvávající zápisová chyba se šíří. Prázdnost a zápis nejsou zamčené proti druhému volajícímu. Úspěch není ověření staré DB ani obnova dat; příznak klicBylZtracen se při pozdějším úspěchu neresetuje. |
| Volající a souvislosti | Jediný produkční vstup je _openConnection před _prepareEncryptedDatabase. Náhrady ve zdrojích testů samostatně modelují čtení, ztrátu a sloty. |
| Čas a souběh | Jednotlivé storage a preference kroky čekají sekvenčně. Opakovaná čtení/zápisy mohou přidat pauzy, ale metoda nemá celkový timeout ani společnou závoru. Zápis klíče předchází ukazateli; přerušení mezi nimi může zanechat osiřelý vyšší slot. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 4](../../technika/mistni-db-klic-a-obnova.md#localdb-example-04). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-43b311cbadae8749"></a>

## `DbEncryptionService.getOrCreateKeyHex.@callback:1`

`SYMBOL-43b311cbadae8749` · callback · deklarace ř. 180, původní rozsah inventury 180–180 (může zahrnovat úvodní komentář).

```dart
int Function(int _)
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří jeden náhodný bajt nového šifrovacího klíče. |
| Vstupy | Callback List\<int>.generate dostane index, který ignoruje; zachycuje Random.secure vytvořený rodičem. |
| Výstup | Jedno celé číslo z nextInt(256), tedy od 0 do 255. |
| Postup a větve | Pro dané vyvolání přímo zavolá random.nextInt(256). Rodič žádá 32 prvků. |
| Možné účinky při volání | Spotřebuje stav generátoru náhody; sám nic neukládá do trezoru nebo databáze. |
| Chyby a meze | Nevybírá slot a neověřuje zápis. Případná chyba generátoru není uvnitř callbacku zachycena. |
| Volající a souvislosti | List\<int>.generate v getOrCreateKeyHex při nové generaci klíče. |
| Čas a souběh | Synchronní callback bez await. V této konkrétní konstrukci se vyvolá pro 32 pozic před skládáním hex řetězce. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `_` | `int`; povinný poziční, typ odvozený | `Bez defaultu` | Index generovaného bajtu; v callbacku nepoužitý. List\<int>.generate dodává index 0 až 31. | Nevztahuje se |

[Konkrétní neprovedený příklad 5](../../technika/mistni-db-klic-a-obnova.md#localdb-example-05). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-db798858e231a9a3"></a>

## `DbEncryptionService.getOrCreateKeyHex.@map:1`

`SYMBOL-db798858e231a9a3` · callback · deklarace ř. 182, původní rozsah inventury 182–182 (může zahrnovat úvodní komentář).

```dart
String Function(int byte)
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Převede jeden vytvořený bajt na dvouznakový hex úsek klíče. |
| Vstupy | Parametr byte je v tomto toku int z rozsahu 0–255, pocházející z předchozí generované List. |
| Výstup | Řetězec byte.toRadixString(16).padLeft(2, "0"); při daném vstupu má dva znaky. |
| Postup a větve | Převede číslo do soustavy 16 a zleva doplní nulu na délku alespoň dva. Rodič úseky spojí join do 64 znaků. |
| Možné účinky při volání | Pouze vytváří text; neprovádí I/O a nemění původní seznam bajtů. |
| Chyby a meze | Samotné padLeft nekrátí delší vstup. Dvouznakový výsledek vychází z konkrétního bajtového rozsahu rodiče, nikoli z obecné validace callbacku. |
| Volající a souvislosti | bytes.map v getOrCreateKeyHex při sestavování nového keyHex. |
| Čas a souběh | Synchronní převod při skládání výsledného řetězce, bez vnitřního await nebo samostatného časovače. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `byte` | `int`; povinný poziční, typ odvozený | `Bez defaultu` | Hodnota bajtu pro hex text. Caller generuje 0 až 255; callback sám rozsah neomezuje. | Nevztahuje se |

[Konkrétní neprovedený příklad 6](../../technika/mistni-db-klic-a-obnova.md#localdb-example-06). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-5ee9e89e9ce0001c"></a>

## `DbEncryptionService._najdiPrazdnySlot`

`SYMBOL-5ee9e89e9ce0001c` · method · deklarace ř. 199, původní rozsah inventury 195–206 (může zahrnovat úvodní komentář).

```dart
Future<int> _najdiPrazdnySlot(int od)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Najde první slot, jehož čtení bez výjimky vrátilo null. |
| Vstupy | Povinný int od; číslo menší než 1 se upraví na 1. Použije maximum 64 a _ctiSOpakovanim. |
| Výstup | Future\<int> s prvním ověřeně prázdným slotem; při nenalezení vyhodí StateError. |
| Postup a větve | Prochází rostoucí čísla do 64 včetně. Každý slot přečte s opakováním; vrátí jej jen při chyba==null a hodnota==null. Ostatní přeskočí. |
| Možné účinky při volání | Čte secure storage a loguje přeskakované názvy slotů. Žádný klíč nezapisuje ani nemaže. |
| Chyby a meze | Při od > 64 neprovede žádné čtení a skončí chybou. Výsledek není rezervací slotu: jiný volající jej může po kontrole obsadit. |
| Volající a souvislosti | getOrCreateKeyHex, s počátkem za dosavadním slotem při zjištěné ztrátě, jinak od aktuálního čísla. |
| Čas a souběh | Sekvenčně awaituje čtení jednotlivých slotů; jejich vlastní opakování může čekat pauzy. Mezi návratem výsledku a následným zápisem není společný zámek. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `od` | `int`; povinný poziční | `Bez defaultu` | Počáteční kandidát na prázdný slot. Normalizuje dolní mez na 1, prohledává nejvýše 64. | Nevztahuje se |

[Konkrétní neprovedený příklad 7](../../technika/mistni-db-klic-a-obnova.md#localdb-example-07). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-384c485d4fb76cb0"></a>

## `DbEncryptionService._ctiSOpakovanim`

`SYMBOL-384c485d4fb76cb0` · method · deklarace ř. 212, původní rozsah inventury 208–231 (může zahrnovat úvodní komentář).

```dart
Future<_Cteni> _ctiSOpakovanim(String klic)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odliší úspěšné čtení včetně null od chyby, která přetrvala opakované pokusy. |
| Vstupy | Povinný String klic, konkrétní storage a maximálně tři pokusy. Pauza se bere z instance. |
| Výstup | Future<_Cteni>: hodnota může být String i null; chyba nese poslední selhání po vyčerpání pokusů. |
| Postup a větve | Volá storage.read. Každý úspěšný návrat včetně null ihned zabalí jako hodnotu. Výjimku uloží a před dalším pokusem čeká; po třech selháních vytvoří chybový výsledek. |
| Možné účinky při volání | Čtení storage, logování chyb a případné zpoždění. Metoda klíč nezapisuje a nepotvrzuje čitelnost databáze. |
| Chyby a meze | Neopakují se null ani neplatně formátovaný vrácený řetězec. Chyba je výsledek, nikoli normálně znovu vyhozená původní výjimka; vnější logovací či čekací krok má vlastní chybové meze. |
| Volající a souvislosti | getOrCreateKeyHex při aktivním i vyšším slotu a _najdiPrazdnySlot při hledání prázdna. |
| Čas a souběh | Nejvýše tři sekvenční storage await a dvě pauzy přes _pockej. Doba samotného platformního čtení není tímto počtem pokusů časově omezena. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `klic` | `String`; povinný poziční | `Bez defaultu` | Jméno klíče v secure storage. Nevynucuje předponu ani číselný slot. | Nevztahuje se |

[Konkrétní neprovedený příklad 8](../../technika/mistni-db-klic-a-obnova.md#localdb-example-08). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-60691b53f4f1bb8b"></a>

## `DbEncryptionService._zapisOverene`

`SYMBOL-60691b53f4f1bb8b` · method · deklarace ř. 238, původní rozsah inventury 233–256 (může zahrnovat úvodní komentář).

```dart
Future<void> _zapisOverene(String klic, String hodnota)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zapíše jednu předanou hodnotu a potvrdí ji přesným zpětným čtením. |
| Vstupy | Povinné String klic a String hodnota. Volající zde dodává nově vybraný slot a vygenerovaný klíč; tento helper sám prázdnost slotu netestuje. |
| Výstup | Future\<void> po shodném zpětném čtení; po neúspěšných pokusech vyhodí poslední chybu nebo StateError. |
| Postup a větve | V každém z nejvýše tří pokusů zapíše stejnou hodnotu do stejného klíče a přečte ji. Při přesné shodě se vrátí; při chybě nebo neshodě uchová důvod a před dalším pokusem čeká. |
| Možné účinky při volání | Může opakovaně změnit obsah daného storage klíče. Selhání po zápisu neznamená, že se hodnota neuložila. |
| Chyby a meze | Nevaliduje formát hodnoty, nesynchronizuje jiné volající a neobnovuje původní obsah. Ochrana starších slotů závisí na výběru a pořadí v rodiči, nikoli na samostatném zápisovém API. |
| Volající a souvislosti | getOrCreateKeyHex po _najdiPrazdnySlot a generování keyHex. |
| Čas a souběh | Pořadí každého pokusu je await write → await read → případná pauza. Vrácení nastává až po shodě, ale při trvajícím platformním Future neexistuje vlastní deadline. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `klic` | `String`; povinný poziční | `Bez defaultu` | Jméno klíče v secure storage. Nevynucuje předponu ani číselný slot. | Nevztahuje se |
| `hodnota` | `String`; povinný poziční | `Bez defaultu` | Zapisovaný text ověřovaný následným čtením. Přesná rovnost po read-back; tento helper nekontroluje hex formát. | Nevztahuje se |

[Konkrétní neprovedený příklad 9](../../technika/mistni-db-klic-a-obnova.md#localdb-example-09). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-815f6a41eb2cfa41"></a>

## `DbEncryptionService._pockej`

`SYMBOL-815f6a41eb2cfa41` · method · deklarace ř. 258, původní rozsah inventury 258–260 (může zahrnovat úvodní komentář).

```dart
Future<void> _pockej()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vloží nastavenou kladnou pauzu mezi dvěma pokusy. |
| Vstupy | Bez parametrů; čte Duration _pauza nastavenou konstrukcí služby. |
| Výstup | Future\<void> po doběhnutí kladného delayed nebo bez zpoždění při nekladné Duration. |
| Postup a větve | Při _pauza > Duration.zero awaituje Future\<void>.delayed(_pauza); jinak tělo skončí bez čekacího kroku. |
| Možné účinky při volání | Pouze plánuje zpoždění. Nečte storage a nemění klíč, marker ani preference. |
| Chyby a meze | Pauza není celkovou horní mezí operace a nic neopravuje. Parametr se zde neomezuje na doporučované rozmezí ze zdrojového komentáře. |
| Volající a souvislosti | _ctiSOpakovanim a _zapisOverene mezi prvními dvěma neúspěchy a následujícím pokusem. |
| Čas a souběh | Asynchronní helper s jediným podmíněným await; default 400 ms se může při testové Duration.zero zcela vynechat. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 10](../../technika/mistni-db-klic-a-obnova.md#localdb-example-10). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-7357197565d365ce"></a>

## `DbEncryptionService._nactiAktivniSlot`

`SYMBOL-7357197565d365ce` · method · deklarace ř. 264, původní rozsah inventury 262–272 (může zahrnovat úvodní komentář).

```dart
Future<int?> _nactiAktivniSlot()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Načte diagnostický ukazatel aktivního slotu z preferences. |
| Vstupy | Bez parametrů; používá prefsAktivniSlot a SharedPreferences.getInstance(). |
| Výstup | Future<int?>: nalezené číslo alespoň 1, jinak null. |
| Postup a větve | Získá preferences, přečte getInt a vrátí jen nenull hodnotu >=1. Jakékoli zachycené selhání této větve převede na null. |
| Možné účinky při volání | Může načítat místní preferences; nic nezapisuje. |
| Chyby a meze | Null znamená nepřítomnost, nevyhovující hodnotu nebo chybu. Horní mez slotu nekontroluje, takže přijme i číslo vyšší než 64. |
| Volající a souvislosti | getOrCreateKeyHex na začátku; null tam vede k výchozímu slotu 1. |
| Čas a souběh | Čeká na získání instance preferences, potom čte její hodnotu synchronně. Nemá zámek vůči souběžnému zápisu ukazatele. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 11](../../technika/mistni-db-klic-a-obnova.md#localdb-example-11). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-bb4d948f4f247739"></a>

## `DbEncryptionService._ulozAktivniSlot`

`SYMBOL-bb4d948f4f247739` · method · deklarace ř. 274, původní rozsah inventury 274–281 (může zahrnovat úvodní komentář).

```dart
Future<void> _ulozAktivniSlot(int slot)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zkusí uložit číslo aktivního slotu mimo zabezpečený trezor. |
| Vstupy | Povinný int slot; žádné vlastní omezení rozsahu. Klíč je prefsAktivniSlot. |
| Výstup | Future\<void> po pokusu, i pokud zachycená chyba zabránila uložení. |
| Postup a větve | Získá preferences a awaituje setInt. Výjimky potlačí; návratový bool setInt nevyhodnocuje. |
| Možné účinky při volání | Může změnit preference a jejich procesovou cache. Neprovádí přejmenování DB ani změnu obsahu storage slotu. |
| Chyby a meze | Návrat není potvrzení trvalého zápisu. Neúspěšný ukazatel má další start hledat podle slotů, ale mezera nebo chyba ve vyšší řadě má vlastní omezení. |
| Volající a souvislosti | getOrCreateKeyHex při nalezeném vyšším nebo novém slotu, pokud se liší od původního ukazatele či defaultu 1. |
| Čas a souběh | Await získání preferences a zápisu je samostatný krok po získání či zápisu klíče. Přerušení mezi klíčem a ukazatelem není atomicky vráceno. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `slot` | `int`; povinný poziční | `Bez defaultu` | Nový ukazatel aktivního slotu v preferences. Zápisový helper nepřidává rozsahovou kontrolu. | Nevztahuje se |

[Konkrétní neprovedený příklad 12](../../technika/mistni-db-klic-a-obnova.md#localdb-example-12). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-f06367cd6e588544"></a>

## `DbEncryptionService._klicTuUzByl`

`SYMBOL-f06367cd6e588544` · method · deklarace ř. 283, původní rozsah inventury 283–292 (může zahrnovat úvodní komentář).

```dart
Future<bool> _klicTuUzByl()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zjišťuje, zda existuje dřívější značka vytvořeného databázového klíče. |
| Vstupy | Bez parametrů; čte int pod PrefKeys.dbKeyCreatedAt. |
| Výstup | Future\<bool>, true jen při nenull int; při chybě false. |
| Postup a větve | Získá preferences a testuje nenull getInt. Neověřuje stáří, soubor DB nebo skutečnou existenci kteréhokoli klíče. |
| Možné účinky při volání | Pouze čtení preferences; žádný zápis ani odstranění. |
| Chyby a meze | False může být nejistota čtení nebo ztracená značka. Nelze ji vydávat za důkaz čisté instalace bez starých souborů. |
| Volající a souvislosti | getOrCreateKeyHex při nevyhovujícím klíči jako jeden z podkladů diagnostiky ztráty. |
| Čas a souběh | Samostatné asynchronní získání preferences a následné okamžité čtení; nekoordinační snímek, nikoli transakce s trezorem. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 13](../../technika/mistni-db-klic-a-obnova.md#localdb-example-13). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-4cf89d80279cd0f7"></a>

## `DbEncryptionService._oznacZeKlicExistuje`

`SYMBOL-4cf89d80279cd0f7` · method · deklarace ř. 294, původní rozsah inventury 294–306 (může zahrnovat úvodní komentář).

```dart
Future<void> _oznacZeKlicExistuje()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Doplní chybějící čas první známé existence klíče. |
| Vstupy | Bez parametrů; používá nynější čas v epoch milisekundách a PrefKeys.dbKeyCreatedAt. |
| Výstup | Future\<void> po pokusu, také při potlačené chybě nebo neověřeném bool zápisu. |
| Postup a větve | Načte preferences; jen pokud getInt chybí, nastaví DateTime.now().millisecondsSinceEpoch. Již existující hodnotu nemění. |
| Možné účinky při volání | Může přidat diagnostický čas a změnit cache preferences. Neukládá samotný šifrovací klíč. |
| Chyby a meze | Nejde o důkaz přesného původního vytvoření u starší instalace: značka se doplňuje i při pozdějším úspěšném čtení klíče. Dvě současná chybějící čtení nejsou zamčená. |
| Volající a souvislosti | getOrCreateKeyHex jak při platném starším klíči, tak po ověřeném zápisu nového. |
| Čas a souběh | Awaituje preferences a podmíněný zápis. Značka vzniká odděleně od klíče a případného zápisu aktivního slotu. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 14](../../technika/mistni-db-klic-a-obnova.md#localdb-example-14). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-6586d06d1767a5a5"></a>

## `DbEncryptionService._zapisZtratu`

`SYMBOL-6586d06d1767a5a5` · method · deklarace ř. 308, původní rozsah inventury 308–316 (může zahrnovat úvodní komentář).

```dart
Future<void> _zapisZtratu()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zapíše poslední zjištěný okamžik ztráty nebo nevyhovujícího klíče. |
| Vstupy | Bez parametrů; PrefKeys.dbKeyLostAt a nynější epoch milisekundy. |
| Výstup | Future\<void> po pokusu o diagnostický zápis. |
| Postup a větve | Získá preferences a nastaví int aktuálního času. Zachycenou chybu potlačí. |
| Možné účinky při volání | Může přepsat předchozí diagnostický čas. Neopravuje storage a nepřesouvá databázový soubor. |
| Chyby a meze | Bool zápisu se neověřuje a selhání se nepropaguje. Nejde o záznam všech historických ztrát ani o skutečnou zkoušku dešifrování. |
| Volající a souvislosti | getOrCreateKeyHex po nastavení klicBylZtracen=true ve ztrátové větvi. |
| Čas a souběh | Samostatný awaitovaný preference krok před vyhledáním a zápisem náhradního klíče; úspěch zbytku řetězce jím není zajištěn. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 15](../../technika/mistni-db-klic-a-obnova.md#localdb-example-15). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-809c28bda5f63ca5"></a>

## `DbEncryptionService.isMigrationMarkedComplete`

`SYMBOL-809c28bda5f63ca5` · method · deklarace ř. 318, původní rozsah inventury 318–325 (může zahrnovat úvodní komentář).

```dart
Future<bool> isMigrationMarkedComplete()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přečte textovou značku dokončené šifrovací migrace. |
| Vstupy | Bez parametrů; storage klíč db_encrypted_v1. |
| Výstup | Future\<bool> s výsledkem přesné rovnosti načteného textu a true. |
| Postup a větve | Awaituje storage.read a porovná výsledek s literálem. Při výjimce zaloguje selhání a znovu ji vyhodí. |
| Možné účinky při volání | Čtení secure storage a chybový log; žádná oprava značky nebo DB. |
| Chyby a meze | Null, jiná velikost písmen nebo jiný text vrací false. Pravdivá značka sama není kontrolou integrity DB; ve _prepareEncryptedDatabase se pouze čte/loguje a větvení určuje skutečný soubor. |
| Volající a souvislosti | _prepareEncryptedDatabase při každém novém přípravném řetězci. |
| Čas a souběh | Jeden storage await bez opakování nebo vlastního timeoutu. Chyba čtení ukončí přípravu ještě před dalšími souborovými rozhodnutími. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 16](../../technika/mistni-db-klic-a-obnova.md#localdb-example-16). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-2918bcf29f1c54b8"></a>

## `DbEncryptionService.markMigrationComplete`

`SYMBOL-2918bcf29f1c54b8` · method · deklarace ř. 327, původní rozsah inventury 327–339 (může zahrnovat úvodní komentář).

```dart
Future<void> markMigrationComplete()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zapíše migrační značku a ověří její zpětnou hodnotu. |
| Vstupy | Bez parametrů; pevný storage klíč db_encrypted_v1 a řetězec true. |
| Výstup | Future\<void> jen po shodném zpětném čtení; jinak chyba. |
| Postup a větve | Awaituje write, pak read. Neshoda vyvolá StateError; výjimky se zalogují a znovu vyhodí. |
| Možné účinky při volání | Mění migrační značku v trezoru. Chyba pozdějšího čtení nevrací již provedený zápis. |
| Chyby a meze | Nemá trojnásobné opakování používané pro nový klíč. Selhání značky nepotvrzuje neúspěch již dokončeného exportu či přesunu DB; může zbýt čitelný šifrovaný soubor. |
| Volající a souvislosti | _prepareEncryptedDatabase po ověření existující DB nebo migraci a _recoverWithFreshDatabase na konci nové přípravy. |
| Čas a souběh | Pořadí je jeden await write a jeden await read. Volání je až po odpovídajících souborových krocích; marker a soubory nejsou společnou transakcí. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 17](../../technika/mistni-db-klic-a-obnova.md#localdb-example-17). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-769540bd55cefb46"></a>

## `DbEncryptionService.clearSyncCursorsForFreshResync`

`SYMBOL-769540bd55cefb46` · method · deklarace ř. 343, původní rozsah inventury 341–351 (může zahrnovat úvodní komentář).

```dart
Future<void> clearSyncCursorsForFreshResync()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odstraní synchronizační kurzory, aby další synchronizace mohla navázat cestami bez předchozího kurzoru. |
| Vstupy | Bez parametrů; UserSettingsService vytvořená nad stejnou _storage jako služba klíče. |
| Výstup | Future\<void> po clearSyncCursors; jeho chyba se šíří po zalogování. |
| Postup a větve | Vytvoří pomocnou službu a awaituje její sekvenci třinácti odstranění časových značek, pull kurzoru a watermarků per. |
| Možné účinky při volání | Může odstranit část nebo všechny uvedené storage položky. Nemění zdravotní řádky ani přímo nespouští síťovou synchronizaci. |
| Chyby a meze | Při dílčím selhání zůstávají dřívější odstranění provedená. Chybějící kurzor neslibuje dostupný server ani obnovu lokálních pending událostí. |
| Volající a souvislosti | _recoverWithFreshDatabase před odstraněním starého recovery temp a vytvořením nové DB. |
| Čas a souběh | Sekvenčně čeká na jednotlivé delete. Při chybě se fresh recovery zastaví v tomto prvním kroku; předchozí získání nebo zápis nového klíče tím nejsou vráceny. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 18](../../technika/mistni-db-klic-a-obnova.md#localdb-example-18). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-81e5744a154cc786"></a>

## `_Cteni`

`SYMBOL-81e5744a154cc786` · class · deklarace ř. 356, původní rozsah inventury 354–362 (může zahrnovat úvodní komentář).

```dart
class _Cteni
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Nese rozlišený výsledek čtení slotu bez nutnosti zaměnit chybu za prázdný obsah. |
| Vstupy | Použije se jeden ze dvou const konstruktorů: hodnota se String? nebo chyba s nenull Object. |
| Výstup | Neměnný objekt se dvěma final poli hodnota a chyba. |
| Postup a větve | Hodnotový konstruktor vždy nastaví chyba=null; chybový hodnota=null. Úspěšně prázdné čtení tak může mít obě pole null, zatímco chybový výsledek má nenull chybu. |
| Možné účinky při volání | Pouze vytvoření a čtení hodnotového objektu. Sám neprovádí storage operaci a nevyhazuje uloženou chybu. |
| Chyby a meze | Čtenář musí skutečně rozlišit obě pole. Pouhý test hodnota==null, použitý při hledání vyššího slotu, nerozlišuje úspěšné prázdno a chybu. |
| Volající a souvislosti | _ctiSOpakovanim vytváří objekty; getOrCreateKeyHex a _najdiPrazdnySlot je vyhodnocují. |
| Čas a souběh | Synchronní neměnná datová hodnota, bez await, časovače nebo vlastní historie předchozích pokusů. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 19](../../technika/mistni-db-klic-a-obnova.md#localdb-example-19). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-08d3004839a15f74"></a>

## `_Cteni.hodnota`

`SYMBOL-08d3004839a15f74` · constructor · deklarace ř. 357, původní rozsah inventury 357–357 (může zahrnovat úvodní komentář).

```dart
const _Cteni.hodnota(this.hodnota)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zabalí úspěšně vrácený obsah slotu včetně prázdného výsledku null. |
| Vstupy | Povinný poziční parametr hodnota, jehož String? typ plyne z pole this.hodnota. |
| Výstup | Const _Cteni s předanou hodnotou a chyba=null. |
| Postup a větve | Přiřadí předaný text nebo null a explicitně vynuluje chybové pole. Obsah textu dále nevaliduje. |
| Možné účinky při volání | Jen konstrukce hodnoty; žádné čtení, zápis ani logování trezoru. |
| Chyby a meze | Null zde znamená návrat bez výjimky. Platnost 64 hex znaků se kontroluje až v getOrCreateKeyHex, nikoli v konstruktoru. |
| Volající a souvislosti | _ctiSOpakovanim po jakémkoli úspěšném návratu storage.read. |
| Čas a souběh | Synchronní const konstrukce v okamžiku úspěšného čtení, bez dalšího čekání nebo opakování. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `hodnota` | `String?`; povinný poziční, typ odvozený | `Bez defaultu` | Výsledek čtení; null znamená úspěšně přečtené prázdno. Bez validace formátu; chyba se nastaví null. | Nevztahuje se |

[Konkrétní neprovedený příklad 20](../../technika/mistni-db-klic-a-obnova.md#localdb-example-20). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-8ad67c7fc16c939f"></a>

## `_Cteni.chyba`

`SYMBOL-8ad67c7fc16c939f` · constructor · deklarace ř. 358, původní rozsah inventury 358–358 (může zahrnovat úvodní komentář).

```dart
const _Cteni.chyba(Object this.chyba)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zabalí přetrvávající chybu čtení slotu jako hodnotový výsledek. |
| Vstupy | Povinný poziční Object this.chyba, tedy nenull chybový objekt. |
| Výstup | Const _Cteni s hodnota=null a předanou chybou. |
| Postup a větve | Uloží chybu a explicitně nastaví hodnotu na null; původní objekt chyby znovu nevyhazuje. |
| Možné účinky při volání | Pouze konstrukce výsledku, bez I/O nebo nového pokusu o čtení. |
| Chyby a meze | Neopravuje příčinu ani nezaručuje, že slot je prázdný. Volající může podle chyby další zápis přeskočit; vyšší-slotová smyčka však končí již podle nulové hodnoty. |
| Volající a souvislosti | _ctiSOpakovanim po vyčerpání tří pokusů, s poslední chybou nebo náhradním StateError. |
| Čas a souběh | Synchronní const konstrukce po skončení opakovaných čtení; doba pokusů je vlastností rodiče, nikoli této hodnoty. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `chyba` | `Object`; povinný poziční | `Bez defaultu` | Zachycená chyba čtení. Povinný nenulový Object; konstruktor ji nevyhazuje. | Nevztahuje se |

[Konkrétní neprovedený příklad 21](../../technika/mistni-db-klic-a-obnova.md#localdb-example-21). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

## Pole, konstanty a hodnoty výčtu

Tyto položky se **nepočítají jako další funkce**. U každé je rozlišená hodnota od jejího pozdějšího použití. Typy a defaulty pocházejí z deklarace; knihovní operace mají vlastní hranice vysvětlené v technickém toku.

### `_storage`

Ř. 21 · typ `FlutterSecureStorage` · hodnota/definice `storage ?? const FlutterSecureStorage()`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určuje konkrétní backend čtení/zápisu trezoru. |
| Vstupy | FlutterSecureStorage; storage ?? const FlutterSecureStorage() |
| Výstup | Čtení pole poskytuje hodnotu typu FlutterSecureStorage: storage ?? const FlutterSecureStorage(). Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Určuje konkrétní backend čtení/zápisu trezoru. |
| Možné účinky při volání | Final odkaz nastaví konstruktor; operace storage mohou později měnit nativní úložiště. |
| Chyby a meze | Final neznamená úložiště beze změn; nativní dostupnost není ověřena konstrukcí. |
| Volající a souvislosti | Asynchronní metody vlastní služby. |
| Čas a souběh | Odkaz se během života instance nemění, ale mezi await operacemi může storage změnit jiný caller. |

### `_pauza`

Ř. 25 · typ `Duration` · hodnota/definice `pauzaMeziPokusy, výchozí 400 ms`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určuje čekání mezi opakováními, nikoli timeout storage operace. |
| Vstupy | Duration; pauzaMeziPokusy, výchozí 400 ms |
| Výstup | Čtení pole poskytuje hodnotu typu Duration: pauzaMeziPokusy, výchozí 400 ms. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Určuje čekání mezi opakováními, nikoli timeout storage operace. |
| Možné účinky při volání | Final odkaz nastaví konstruktor, jinak se nemění. |
| Chyby a meze | Nulová/záporná Duration nečeká; čas volání storage není touto hodnotou omezen. |
| Volající a souvislosti | Opakovací větev služby. |
| Čas a souběh | Pauza se čeká jen mezi zbývajícími pokusy, nikoli po konečném pokusu. |

### `_keyStorageKey`

Ř. 29 · typ `String` · hodnota/definice `db_sqlcipher_key`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Pojmenovává původní slot a základ dalších jmen. |
| Vstupy | String; db_sqlcipher_key |
| Výstup | Čtení pole poskytuje hodnotu typu String: db_sqlcipher_key. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Pojmenovává původní slot a základ dalších jmen. |
| Možné účinky při volání | Deklarace konstanty/final regex; nemá vlastní I/O. |
| Chyby a meze | Jméno není obsah klíče a není tajemstvím. |
| Volající a souvislosti | nazevSlotu. |
| Čas a souběh | Synchronní sdílená deklarovaná hodnota, sama není lock ani atomická vazba trezoru a prefs. |

### `_migrationMarkerKey`

Ř. 30 · typ `String` · hodnota/definice `db_encrypted_v1`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odděluje storage značku šifrovací migrace od vlastního klíče. |
| Vstupy | String; db_encrypted_v1 |
| Výstup | Čtení pole poskytuje hodnotu typu String: db_encrypted_v1. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Odděluje storage značku šifrovací migrace od vlastního klíče. |
| Možné účinky při volání | Deklarace konstanty/final regex; nemá vlastní I/O. |
| Chyby a meze | Jen literal true se čte jako dokončení; soubor se přesto ověřuje. |
| Volající a souvislosti | isMigrationMarkedComplete/markMigrationComplete. |
| Čas a souběh | Synchronní sdílená deklarovaná hodnota, sama není lock ani atomická vazba trezoru a prefs. |

### `_validKey`

Ř. 31 · typ `RegExp` · hodnota/definice `^[0-9a-fA-F]{64}$`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Povoluje přesně 64 hex znaků klíče. |
| Vstupy | RegExp; ^[0-9a-fA-F]{64}$ |
| Výstup | Čtení pole poskytuje hodnotu typu RegExp: ^[0-9a-fA-F]{64}$. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Povoluje přesně 64 hex znaků klíče. |
| Možné účinky při volání | Deklarace konstanty/final regex; nemá vlastní I/O. |
| Chyby a meze | Formát sám nezaručuje shodu klíče se starou DB. |
| Volající a souvislosti | getOrCreateKeyHex. |
| Čas a souběh | Synchronní sdílená deklarovaná hodnota, sama není lock ani atomická vazba trezoru a prefs. |

### `pocetPokusu`

Ř. 36 · typ `int` · hodnota/definice `3`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Omezuje storage retry čtení a ověřeného zápisu. |
| Vstupy | int; 3 |
| Výstup | Čtení pole poskytuje hodnotu typu int: 3. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Omezuje storage retry čtení a ověřeného zápisu. |
| Možné účinky při volání | Deklarace konstanty/final regex; nemá vlastní I/O. |
| Chyby a meze | Neomezuje celkový čas nevracejícího se pluginového volání. |
| Volající a souvislosti | _ctiSOpakovanim/_zapisOverene. |
| Čas a souběh | Synchronní sdílená deklarovaná hodnota, sama není lock ani atomická vazba trezoru a prefs. |

### `_maxSlot`

Ř. 41 · typ `int` · hodnota/definice `64`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Omezuje hledání vyšších slotů a prázdného kandidáta. |
| Vstupy | int; 64 |
| Výstup | Čtení pole poskytuje hodnotu typu int: 64. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Omezuje hledání vyšších slotů a prázdného kandidáta. |
| Možné účinky při volání | Deklarace konstanty/final regex; nemá vlastní I/O. |
| Chyby a meze | Ukazatel načtený z prefs nemá horní clamp; start nad 64 nenajde slot. |
| Volající a souvislosti | getOrCreateKeyHex/_najdiPrazdnySlot. |
| Čas a souběh | Synchronní sdílená deklarovaná hodnota, sama není lock ani atomická vazba trezoru a prefs. |

### `prefsAktivniSlot`

Ř. 49 · typ `String` · hodnota/definice `PrefKeys.dbKeyActiveSlot`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Jméno preferences ukazatele slotu; nejde o uložení klíče samotného. |
| Vstupy | String; PrefKeys.dbKeyActiveSlot |
| Výstup | Čtení pole poskytuje hodnotu typu String: PrefKeys.dbKeyActiveSlot. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Jméno preferences ukazatele slotu; nejde o uložení klíče samotného. |
| Možné účinky při volání | Deklarace konstanty/final regex; nemá vlastní I/O. |
| Chyby a meze | Neúspěšný bool zápisu se vyhodnocením neověřuje. |
| Volající a souvislosti | _nactiAktivniSlot/_ulozAktivniSlot. |
| Čas a souběh | Synchronní sdílená deklarovaná hodnota, sama není lock ani atomická vazba trezoru a prefs. |

### `klicBylZtracen`

Ř. 61 · typ `bool` · hodnota/definice `false`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Paměťově označí detekovanou ztrátu vybraného klíče. |
| Vstupy | bool; false |
| Výstup | bool diagnostického stavu instance: zpočátku false, po detekované ztrátě true; při dalších úspěších se sám neresetuje. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Paměťově označí detekovanou ztrátu vybraného klíče. |
| Možné účinky při volání | getOrCreateKeyHex jej při ztrátě nastaví true; v instanci jej nevrací false. |
| Chyby a meze | Není potvrzení ztráty všech historických klíčů ani samostatný přepínač DB recovery. |
| Volající a souvislosti | Ve vlastní službě se nastavuje; v prohledaném production mobile/lib nemá čtenáře, který by jím řídil AppDatabase. |
| Čas a souběh | Stav žije jen s instancí a může být true i při pozdějším úspěšném volání. |

### `_Cteni.hodnota`

Ř. 360 · typ `String?` · hodnota/definice `Z konstruktoru hodnota; null v konstruktoru chyba`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rozlišuje vrácený text a úspěšně zjištěné prázdno při chyba=null. |
| Vstupy | String?; Z konstruktoru hodnota; null v konstruktoru chyba |
| Výstup | String? zachyceného čtení; null může být úspěšné prázdno nebo doprovod chybového výsledku, který rozliší pole chyba. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Rozlišuje vrácený text a úspěšně zjištěné prázdno při chyba=null. |
| Možné účinky při volání | Final hodnota nastavená konstruktorem, bez I/O. |
| Chyby a meze | Null samo nestačí bez souvisejícího pole chyba. |
| Volající a souvislosti | getOrCreateKeyHex/_najdiPrazdnySlot. |
| Čas a souběh | Synchronně vytvořený read-result snapshot, po vytvoření neměnný. |

### `_Cteni.chyba`

Ř. 361 · typ `Object?` · hodnota/definice `null při hodnota; Object při chyba`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Nese chybu vyčerpaných opakování jako hodnotu. |
| Vstupy | Object?; null při hodnota; Object při chyba |
| Výstup | Object? zachycené chyby; null u úspěšného čtení, nenulový Object u chybového výsledku. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Nese chybu vyčerpaných opakování jako hodnotu. |
| Možné účinky při volání | Final hodnota nastavená konstruktorem; není nově vyhozenou výjimkou. |
| Chyby a meze | Volající může chybu převést na větev ztráty či přeskočení slotu. |
| Volající a souvislosti | getOrCreateKeyHex/_najdiPrazdnySlot. |
| Čas a souběh | Snapshot dokončeného čtení, bez vlastního čekání. |
