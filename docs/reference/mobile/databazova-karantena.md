# Karanténa místní databáze

[Technický tok a meze obnovy](../../technika/mistni-db-klic-a-obnova.md) · [Účet a vlastní data](../../uzivatel/ucet-a-data.md) · [Reference](../README.md)

Zdroj: `mobile/lib/core/services/karantena_db.dart`, SHA-256 `86d73acde660536043803585bcdabc979a1c2c37453a68ee5da0a9bd3fecf652`. Celý vlastní soubor byl přečten. Tato stránka pokrývá **13 vlastních jednotek**; počet sekundárních deklarací je **12**. Identifikátory původní inventury jsou zachované; anonymní role už patří do počtu jednotek. Generované metody se nepřičítají.

**Ověření:** významy jsou odvozené staticky ze zdroje a přímých souvislostí. Aplikace, storage, preference, DB, test ani zařízení nebyly spuštěné. `NOT_EXECUTED` označuje tuto hranici důkazu a nenahrazuje níže popsané skutečné možné účinky metod. Stav sestavení či instalace má vlastní [matici vydání](../../zmeny/vydani.md).

## Jednotky

- [KarantenaDb](#symbol-e3a3ef2e95457c39)
- [KarantenaDb.vyhodnot](#symbol-ef324c4c6c639d81)
- [KarantenaDb.velikostBajtu](#symbol-d45ac7a6613a42df)
- [KarantenaDb.uklidPoLhute](#symbol-6c8aedd02b4f953f)
- [KarantenaDb.smazNaZadostUzivatele](#symbol-fb435e9356519d30)
- [KarantenaDb.soubory](#symbol-fffefe9b3b840ab8)
- [KarantenaDb._vsechnyCasti](#symbol-4230e4e793f1756f)
- [KarantenaDb._neco](#symbol-1d2e208251a27814)
- [KarantenaDb._nejnovejsiZmenaMs](#symbol-2266d24a11314749)
- [KarantenaDb._smazCelouKarantenu](#symbol-0d952947f20c9b2e)
- [KarantenaDb._uklidZaznamVPrefs](#symbol-862539e3a935b57c)
- [KarantenaDb._zapisStopu](#symbol-4519ac0e34bded36)
- [VerdiktUklidu](#symbol-40c8dface4f04569)

<a id="symbol-e3a3ef2e95457c39"></a>

## `KarantenaDb`

`SYMBOL-e3a3ef2e95457c39` · class · deklarace ř. 46, původní rozsah inventury 10–333 (může zahrnovat úvodní komentář).

```dart
abstract final class KarantenaDb
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spojuje pravidlo stáří databázové karantény, výpis jejích částí, velikost a dvě cesty úklidu. |
| Vstupy | Statické metody dostávají cesty, časy, případně injektovaný Directory a Duration. Výchozí lhůta je 30 dní a rozpoznání používá suffix .necitelna-\<ms>.bak. |
| Výstup | Čistý retenční verdikt nebo Future s výpisem, velikostí či výsledným počtem zpracovaných skupin. |
| Postup a větve | Odděluje rozhodnutí podle jména a mtime od skutečného mazání. Při práci se soubory zahrnuje hlavní soubor i wal/shm/journal a osiřelé sidecary. Výmaz na žádost vynechává věkovou podmínku. |
| Možné účinky při volání | Její volané metody mohou procházet adresář, číst metadata, mazat soubory a preferences a zapisovat historii. Samotná abstract final třída nic nespouští. |
| Chyby a meze | Nejde o nástroj pro dešifrování nebo ruční obnovu záznamů. Úklid nespravuje všechny osobní exporty či zálohy a běžný třicetidenní postup nepopisuje zvláštní početní strop v app_database. |
| Volající a souvislosti | main spouští uklidPoLhute bez čekání; AuthRepositoryImpl.purgeLocalAccountData volá smazNaZadostUzivatele; _KarantenaRadek v Moje data čte velikost. |
| Čas a souběh | Třída nemá instanci ani společný zámek. Čisté pravidlo je synchronní, souborové a preference metody čekají na jednotlivé kroky; souběh několika úklidů nemá společný atomický snímek. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 22](../../technika/mistni-db-klic-a-obnova.md#localdb-example-22). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-ef324c4c6c639d81"></a>

## `KarantenaDb.vyhodnot`

`SYMBOL-ef324c4c6c639d81` · method · deklarace ř. 72, původní rozsah inventury 68–101 (může zahrnovat úvodní komentář).

```dart
static VerdiktUklidu vyhodnot({ required String cesta, required int? zmenenoMs, required int nyniMs, Duration lhuta = lhutaVychozi, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rozhodne, zda stáří jedné rozpoznané karantény dovoluje věkový úklid. |
| Vstupy | Povinné String cesta, nullable int zmenenoMs a int nyniMs. Nepovinná Duration lhuta má default 30 dní. Čas se do funkce předává, zde se nečte systémový čas. |
| Výstup | Jedna ze sedmi hodnot VerdiktUklidu; pouze smazat dovoluje následnou mazací větev. |
| Postup a větve | Ověří regex jména a kladné čitelné razítko, jeho spodní mez roku 2020 a nepřítomnost v budoucnosti. Požaduje věk jména alespoň lhuta, známý čas změny a také jeho věk alespoň lhuta. Přesná rovnost lhůty projde. |
| Možné účinky při volání | Žádné I/O, zápis ani smazání. Pouze odvozuje návratovou hodnotu. |
| Chyby a meze | Nekontroluje obsah SQLite ani skutečnou obnovitelnost. Vlastní parametr lhuta nemá validaci kladnosti, proto jiné předané hodnoty mění význam ochrany. Není to ověření důvěryhodnosti hodin mimo výslovné hranice v kódu. |
| Volající a souvislosti | uklidPoLhute po zjištění nejnovějšího mtime všech částí; také zdrojové syntetické testové případy. |
| Čas a souběh | Synchronní výpočet nad zadaným snímkem. Neawaituje metadata a mezi verdiktem a pozdějším mazáním nemá vlastní ochranu proti změně souboru. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `cesta` | `String`; povinný pojmenovaný | `Bez defaultu` | Cesta s názvem a timestampem karantény. Regex konce názvu, parsování čísla a minimální/časová kontrola. | Nevztahuje se |
| `zmenenoMs` | `int?`; povinný pojmenovaný | `Bez defaultu` | Nejnovější zjištěné mtime skupiny souborů. Null znamená neznámé a zakáže retenční smazání. | epoch_ms |
| `nyniMs` | `int`; povinný pojmenovaný | `Bez defaultu` | Nynější čas pro obě věkové podmínky. Razítko názvu před rokem 2020 nebo v budoucnosti vrací hodinyNesedi. Mtime se samostatně na budoucnost netestuje: používá rozdíl nyniMs-zmenenoMs < lhuta.inMilliseconds, který při výchozí kladné lhůtě vrátí souborJeCerstvy. Vlastní lhuta nemá dolní validaci. | epoch_ms |
| `lhuta` | `Duration`; nepovinný pojmenovaný | `lhutaVychozi (30 dnů)` | Nejnižší požadované stáří názvu i poslední změny. Vlastní Duration nemá validační dolní mez. | duration |

[Konkrétní neprovedený příklad 23](../../technika/mistni-db-klic-a-obnova.md#localdb-example-23). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-d45ac7a6613a42df"></a>

## `KarantenaDb.velikostBajtu`

`SYMBOL-d45ac7a6613a42df` · method · deklarace ř. 108, původní rozsah inventury 105–121 (může zahrnovat úvodní komentář).

```dart
static Future<int> velikostBajtu({Directory? adresar})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spočítá dostupnou velikost rozpoznané databázové karantény pro pasivní údaj v UI. |
| Vstupy | Nepovinný Directory? adresar; null použije adresář dokumentů přes soubory. Zahrnuje hlavní soubor a tři známé sidecary každé normalizované skupiny. |
| Výstup | Future\<int> s nezáporným součtem dostupných délek v bajtech. |
| Postup a větve | Načte skupiny soubory, postupně projde _vsechnyCasti a při existenci přičte File.length. Jednotlivé chyby při zjišťování existence nebo délky vynechá. |
| Možné účinky při volání | Výpis adresáře a čtení metadat souborů; neotevírá SQLite obsah a nic nemaže. |
| Chyby a meze | Nula může znamenat prázdno i selhání výpisu nebo čtení. Kladný součet může být neúplný a neprokazuje počet zdravotních záznamů ani jejich čitelnost. |
| Volající a souvislosti | _KarantenaRadek.build v Moje data přes FutureBuilder; zdrojové testy předávají oddělený adresář. |
| Čas a souběh | Sekvenčně awaituje výpis, existence a délky. Soubory se mezi kroky mohou změnit; opakovaný build widgetu vytváří nové Future a nečeká na společný atomický snímek. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `adresar` | `Directory?`; nepovinný pojmenovaný | `null` | Volitelná testovací/explicitní oblast hledání; null zvolí aplikační dokumentový adresář. Soubory vybírá soubory podle názvu, nikoli obsahu DB. | Nevztahuje se |

[Konkrétní neprovedený příklad 24](../../technika/mistni-db-klic-a-obnova.md#localdb-example-24). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-6c8aedd02b4f953f"></a>

## `KarantenaDb.uklidPoLhute`

`SYMBOL-6c8aedd02b4f953f` · method · deklarace ř. 130, původní rozsah inventury 125–169 (může zahrnovat úvodní komentář).

```dart
static Future<int> uklidPoLhute({ DateTime? ted, Duration lhuta = lhutaVychozi, Directory? adresar, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uklidí rozpoznané skupiny, které vyhoví věkovému pravidlu a kontrolám všech částí. |
| Vstupy | Nepovinný DateTime? ted, Duration lhuta s defaultem 30 dní a Directory? adresar. Null ted zachytí DateTime.now jednou před průchodem. |
| Výstup | Future\<int> s počtem skupin, u nichž _smazCelouKarantenu po pokusu zjistil nepřítomnost všech částí. |
| Postup a větve | Pro každou skupinu zjistí nejnovější čas změny a zavolá vyhodnot. Nevyhovující ponechá. Vyhovující předá mazání a úspěšný úplný výsledek přičte. Při kladném součtu zapíše stopu a nakonec zkusí uklidit poslední preference záznam. |
| Možné účinky při volání | Může mazat sidecary i hlavní soubory, zapisovat historii a odstranit poslední diagnostickou cestu a čas. Běžná chyba může nastat až po částečně provedeném úklidu. |
| Chyby a meze | Vnější catch ponechá dosavadní počet a zaloguje běžnou chybu; nejde o rollback souborů. Počet není potvrzení, že každý bajt odstranil právě tento volající. Změna souboru mezi kontrolou a mazáním není zamčená a spuštění při startu není přesný třicetidenní plánovač. |
| Volající a souvislosti | main po konfiguraci závislostí volá unawaited; testové zdroje předávají pevný čas a adresář. |
| Čas a souběh | Zachytí nynější čas jednou, potom sekvenčně awaituje skupiny a jejich části. main na dokončení nečeká. Vlastní metoda nemá společnou závoru s otevřením DB, přesunem nové karantény nebo dalším úklidem. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `lhuta` | `Duration`; nepovinný pojmenovaný | `lhutaVychozi (30 dnů)` | Nejnižší požadované stáří názvu i poslední změny. Vlastní Duration nemá validační dolní mez. | duration |
| `adresar` | `Directory?`; nepovinný pojmenovaný | `null` | Volitelná testovací/explicitní oblast hledání; null zvolí aplikační dokumentový adresář. Soubory vybírá soubory podle názvu, nikoli obsahu DB. | Nevztahuje se |
| `ted` | `DateTime?`; nepovinný pojmenovaný | `null` | Volitelný nynější okamžik; null použije DateTime.now jednou pro celý úklid. Bez další validace. | instant |

[Konkrétní neprovedený příklad 25](../../technika/mistni-db-klic-a-obnova.md#localdb-example-25). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-fb435e9356519d30"></a>

## `KarantenaDb.smazNaZadostUzivatele`

`SYMBOL-fb435e9356519d30` · method · deklarace ř. 181, původní rozsah inventury 173–198 (může zahrnovat úvodní komentář).

```dart
static Future<int> smazNaZadostUzivatele({ required String duvod, Directory? adresar, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zkusí odstranit databázové karantény při výslovně vyžádaném místním výmazu účtu. |
| Vstupy | Povinný String duvod pro historii a nepovinný Directory? adresar. Nepřijímá věkovou lhůtu ani parametr souhlasu. |
| Výstup | Future\<int> s počtem kompletně nepřítomných skupin po pokusu. |
| Postup a větve | Načte skupiny a pro každou bez vyhodnot zavolá _smazCelouKarantenu. Při kladném počtu zapíše stopu s předaným důvodem a potom uklidí poslední preference záznam. |
| Možné účinky při volání | Může odstranit i čerstvé nebo věkově nejisté karantény, zapisovat historii a měnit preference. Obsah hlavní otevřené Drift DB maže jiný krok volajícího. |
| Chyby a meze | Samotná metoda neověřuje, zda uživatel výmaz opravdu požádal; tuto podmínku zajišťuje produkční caller. Selhání nezaručuje zachování všech dřívějších částí. Nejde o odvolání výzkumného daru nebo serverovou obnovu. |
| Volající a souvislosti | AuthRepositoryImpl.purgeLocalAccountData po serverovém výmazu účtu. Běžné odhlášení ani _reconcileAccount ji v doložených cestách nevolají. |
| Čas a souběh | Sekvenčně awaituje výpis, mazání, případnou historii a preference. Není společnou transakcí s předchozím SQL wipem ani s konečným odhlášením. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `adresar` | `Directory?`; nepovinný pojmenovaný | `null` | Volitelná testovací/explicitní oblast hledání; null zvolí aplikační dokumentový adresář. Soubory vybírá soubory podle názvu, nikoli obsahu DB. | Nevztahuje se |
| `duvod` | `String`; povinný pojmenovaný | `Bez defaultu` | Důvod historické stopy po explicitním výmazu. Metoda sama neověřuje uživatelský dialog nebo identitu volajícího. | Nevztahuje se |

[Konkrétní neprovedený příklad 26](../../technika/mistni-db-klic-a-obnova.md#localdb-example-26). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-fffefe9b3b840ab8"></a>

## `KarantenaDb.soubory`

`SYMBOL-fffefe9b3b840ab8` · method · deklarace ř. 213, původní rozsah inventury 202–236 (může zahrnovat úvodní komentář).

```dart
static Future<List<File>> soubory({Directory? adresar})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vrátí unikátní hlavní cesty rozpoznaných karantén včetně skupin s pouhými sidecary. |
| Vstupy | Nepovinný Directory? adresar. Null zvolí getApplicationDocumentsDirectory; pravidla názvu a sidecar přípon jsou statická pole třídy. |
| Výstup | Future<List\<File>> s objekty hlavních cest; některý hlavní soubor už nemusí existovat. Při zachycené chybě prázdný seznam. |
| Postup a větve | Projde Directory.list a položky File. Přímý regex přidá hlavní cestu, známou příponu oddělí a testuje základ. Set\<String> odstraní duplicity; z cest pak vytvoří File objekty. |
| Možné účinky při volání | Výpis adresáře a konstrukce objektů cest. Samotné vytvoření File zde nečte DB obsah, nepřesouvá jej ani nemaže. |
| Chyby a meze | Při chybě během výpisu se nevrací dosud nasbíraná část, ale prázdný seznam. Shoda suffixu neověřuje SQLite formát, konkrétního vlastníka ani původ souboru. |
| Volající a souvislosti | velikostBajtu, uklidPoLhute a smazNaZadostUzivatele. |
| Čas a souběh | Awaituje získání adresáře a asynchronní proud výpisu. Čtená podoba adresáře není zamčená proti souběžným přesunům nebo mazání; další helpery existenci kontrolují znovu. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `adresar` | `Directory?`; nepovinný pojmenovaný | `null` | Volitelná testovací/explicitní oblast hledání; null zvolí aplikační dokumentový adresář. Soubory vybírá soubory podle názvu, nikoli obsahu DB. | Nevztahuje se |

[Konkrétní neprovedený příklad 27](../../technika/mistni-db-klic-a-obnova.md#localdb-example-27). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-4230e4e793f1756f"></a>

## `KarantenaDb._vsechnyCasti`

`SYMBOL-4230e4e793f1756f` · method · deklarace ř. 239, původní rozsah inventury 238–242 (může zahrnovat úvodní komentář).

```dart
static List<String> _vsechnyCasti(String cestaHlavniho)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví pevné pořadí částí jedné karantény s hlavním souborem na konci. |
| Vstupy | Povinný String cestaHlavniho; prefix je používán tak, jak byl předán. |
| Výstup | List\<String>: cesta-wal, cesta-shm, cesta-journal a nakonec cesta hlavního souboru. |
| Postup a větve | Ke vstupu postupně připojí tři položky postranni a potom přidá původní cestu. |
| Možné účinky při volání | Pouze konstrukce seznamu řetězců; žádné zjištění existence nebo souborová mutace. |
| Chyby a meze | Nevaliduje název ani neomezuje cestu do adresáře. Nepřítomná část je stále v seznamu; další helper podle potřeby ověří její stav. |
| Volající a souvislosti | velikostBajtu, _nejnovejsiZmenaMs, _smazCelouKarantenu a _uklidZaznamVPrefs. |
| Čas a souběh | Synchronní vytvoření pevného seznamu bez await. Pořadí je podstatné pro pozdější sekvenční mazání, nikoli pro okamžik konstrukce seznamu. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `cestaHlavniho` | `String`; povinný poziční | `Bez defaultu` | Základ skupiny main, -wal, -shm a -journal. Helper sám nepotvrzuje původ cesty; caller ji získává výběrem karantény. | Nevztahuje se |

[Konkrétní neprovedený příklad 28](../../technika/mistni-db-klic-a-obnova.md#localdb-example-28). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-1d2e208251a27814"></a>

## `KarantenaDb._neco`

`SYMBOL-1d2e208251a27814` · method · deklarace ř. 246, původní rozsah inventury 244–253 (může zahrnovat úvodní komentář).

```dart
static Future<bool> _neco(String cesta)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Konzervativně zjišťuje, zda na cestě stále leží nějaký souborový objekt. |
| Vstupy | Povinný String cesta; používá FileSystemEntity.type s followLinks:false. |
| Výstup | Future\<bool>; false pouze při vráceném notFound, true také při zachycené chybě. |
| Postup a větve | Awaituje zjištění typu a porovná je s FileSystemEntityType.notFound. Výjimku převede na true. |
| Možné účinky při volání | Čte metadata cesty bez následování cíle odkazu v tomto type dotazu. Nic nemaže. |
| Chyby a meze | True neznamená běžný čitelný soubor: zahrnuje adresář, odkaz i neznámý stav. Není to trvalá rezervace cesty proti změně po návratu. |
| Volající a souvislosti | _nejnovejsiZmenaMs, _smazCelouKarantenu před i po mazání a _uklidZaznamVPrefs. |
| Čas a souběh | Jeden asynchronní metadatový dotaz. Jeho výsledek je snímek daného kroku a neuzamyká pozdější File.lastModified nebo delete. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `cesta` | `String`; povinný poziční | `Bez defaultu` | Cesta zkoumané filesystem entity. type s followLinks=false; chyba se považuje za možnou přítomnost. | Nevztahuje se |

[Konkrétní neprovedený příklad 29](../../technika/mistni-db-klic-a-obnova.md#localdb-example-29). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-2266d24a11314749"></a>

## `KarantenaDb._nejnovejsiZmenaMs`

`SYMBOL-2266d24a11314749` · method · deklarace ř. 258, původní rozsah inventury 255–272 (může zahrnovat úvodní komentář).

```dart
static Future<int?> _nejnovejsiZmenaMs(String cestaHlavniho)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Najde nejnovější dostupný čas změny všech existujících částí skupiny. |
| Vstupy | Povinná cestaHlavniho; používá pevné pořadí _vsechnyCasti a konzervativní _neco. |
| Výstup | Future<int?> s nejvyšším epoch mtime; null při žádné nalezené části nebo nezjistitelném čase některé existující části. |
| Postup a větve | Každou část otestuje přes _neco. U existující získá File.lastModified a udržuje maximum. Chyba čtení jediného potřebného času ukončí metodu s null. |
| Možné účinky při volání | Čtení existence a mtime, případný chybový log. Obsah DB neotevírá. |
| Chyby a meze | Maximum mtime není důkaz obnovitelnosti a čtené části mohou být mezitím změněné. Neznámý výsledek se nemá změnit na starý nebo nulový čas, který by dovolil úklid. |
| Volající a souvislosti | uklidPoLhute jako druhý časový podklad pro vyhodnot. |
| Čas a souběh | Sekvenčně awaituje type a lastModified po jednotlivých částech; výsledek není atomický společný stat všech souborů. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `cestaHlavniho` | `String`; povinný poziční | `Bez defaultu` | Základ skupiny main, -wal, -shm a -journal. Helper sám nepotvrzuje původ cesty; caller ji získává výběrem karantény. | Nevztahuje se |

[Konkrétní neprovedený příklad 30](../../technika/mistni-db-klic-a-obnova.md#localdb-example-30). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-0d952947f20c9b2e"></a>

## `KarantenaDb._smazCelouKarantenu`

`SYMBOL-0d952947f20c9b2e` · method · deklarace ř. 282, původní rozsah inventury 274–299 (může zahrnovat úvodní komentář).

```dart
static Future<bool> _smazCelouKarantenu(String cestaHlavniho)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zkusí odstranit všechny části skupiny tak, aby zbylý sidecar zastavil odstranění dalších částí. |
| Vstupy | Povinný String cestaHlavniho; seznam částí obsahuje wal, shm, journal a hlavní soubor. |
| Výstup | Future\<bool>, true jen když po průchodu nebylo zjištěno nic zbývajícího; false při první stále přítomné nebo nejisté části. |
| Postup a větve | Pro každou část zkusí při _neco=true File.delete. Chybu zaloguje a potom vždy znovu ověří stav přes _neco. Zbývající část vrátí false; teprve úplný průchod vrátí true. |
| Možné účinky při volání | Může postupně odstranit část nebo celou skupinu a zapisuje diagnostické logy. Smazané předchozí sidecary se při pozdějším neúspěchu neobnovují. |
| Chyby a meze | True je zjištěná nepřítomnost, nikoli důkaz fyzického přepsání bajtů nebo toho, kdo odstranění provedl. Sama metoda neověřuje stáří, obsah či uživatelskou žádost; tyto podmínky patří callerům. |
| Volající a souvislosti | uklidPoLhute po věkovém verdiktu a smazNaZadostUzivatele bez něj. |
| Čas a souběh | Sekvenční await kontrola → případný delete → kontrola, po částech od sidecarů k hlavnímu souboru. Mezi kroky není zámek vůči jinému procesu nebo úklidu. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `cestaHlavniho` | `String`; povinný poziční | `Bez defaultu` | Základ skupiny main, -wal, -shm a -journal. Helper sám nepotvrzuje původ cesty; caller ji získává výběrem karantény. | Nevztahuje se |

[Konkrétní neprovedený příklad 31](../../technika/mistni-db-klic-a-obnova.md#localdb-example-31). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-862539e3a935b57c"></a>

## `KarantenaDb._uklidZaznamVPrefs`

`SYMBOL-862539e3a935b57c` · method · deklarace ř. 304, původní rozsah inventury 301–317 (může zahrnovat úvodní komentář).

```dart
static Future<void> _uklidZaznamVPrefs()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odstraní poslední diagnostický odkaz na karanténu, ze které už nic není zjištěno. |
| Vstupy | Bez parametrů; čte dbQuarantinePath a pracuje s jeho čtyřmi částmi. |
| Výstup | Future\<void> po ponechání záznamu nebo pokusu odstranit cestu a dbQuarantineAt. |
| Postup a větve | Při chybějící či prázdné cestě vrátí hned. Jinak otestuje každou část přes _neco; jakákoli přítomnost či nejistota záznam ponechá. Pouze při všech false postupně odstraní oba preference klíče. |
| Možné účinky při volání | Čtení preferences a metadat; může odstranit diagnostickou cestu a čas. Žádný soubor nemaže. |
| Chyby a meze | Bool z remove se neověřuje a chyby se pouze zalogují. Odstranění obou klíčů není atomické. Záznam zachycuje jen poslední karanténu, nikoli seznam všech dochovaných skupin. |
| Volající a souvislosti | Na konci uklidPoLhute a smazNaZadostUzivatele. |
| Čas a souběh | Postupně awaituje preferences, kontroly částí a dvě remove. Soubory se mohou po ověření změnit; návrat sám není potvrzení trvale uloženého preference stavu. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 32](../../technika/mistni-db-klic-a-obnova.md#localdb-example-32). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-4519ac0e34bded36"></a>

## `KarantenaDb._zapisStopu`

`SYMBOL-4519ac0e34bded36` · method · deklarace ř. 321, původní rozsah inventury 319–332 (může zahrnovat úvodní komentář).

```dart
static Future<void> _zapisStopu({ required int pocet, required String duvod, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Pokusí se zachovat srozumitelnou stopu po úklidu v místní historii. |
| Vstupy | Povinný int pocet a String duvod; vlastní metoda nevaliduje kladnost, produkční calleři ji volají jen při kladném součtu. |
| Výstup | Future\<void> z NotificationCenter.record; žádný doklad doručení OS notifikace. |
| Postup a větve | Vytvoří id přes newId a předá typ db_quarantine_expired, pevný titulek a tělo s počtem/důvodem do record. |
| Možné účinky při volání | Může změnit historii notifikací v preferences. Nevolá systémové show a nemaže serverová data. |
| Chyby a meze | NotificationCenter.record běžné chyby a třísekundový timeout potlačuje, takže dokončení není zárukou uložené stopy. Titulek smazání nepřidává důkaz dešifrování, fyzického přepsání disku nebo úplné obnovy. |
| Volající a souvislosti | uklidPoLhute a smazNaZadostUzivatele po kladném výsledném počtu. |
| Čas a souběh | Id a text vznikají synchronně, pak metoda čeká na record. Jeho ochranný timeout není transakcí historie s předchozím souborovým mazáním. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `pocet` | `int`; povinný pojmenovaný | `Bez defaultu` | Počet skupin potvrzených jako odstraněné. Nepotvrzuje fyzický přepis; caller běžně posílá kladný počet. | groups |
| `duvod` | `String`; povinný pojmenovaný | `Bez defaultu` | Rozlišení retenčního úklidu a výslovné žádosti. Pro historickou stopu; není autorizační kontrola. | Nevztahuje se |

[Konkrétní neprovedený příklad 33](../../technika/mistni-db-klic-a-obnova.md#localdb-example-33). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-40c8dface4f04569"></a>

## `VerdiktUklidu`

`SYMBOL-40c8dface4f04569` · enum · deklarace ř. 337, původní rozsah inventury 335–358 (může zahrnovat úvodní komentář).

```dart
enum VerdiktUklidu
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Pojmenuje důvody, proč věkové pravidlo soubor ponechá, a jediný přípustný mazací verdikt. |
| Vstupy | Bez volacích parametrů; enum deklaruje neniKarantena, razitkoNecitelne, hodinyNesedi, lhutaNeuplynula, zmenaNezjistena, souborJeCerstvy a smazat. |
| Výstup | Jedna neměnná symbolická hodnota, použitá jako výsledek vyhodnot. |
| Postup a větve | Enum sám neprovádí větvení. vyhodnot hodnotu vybere a uklidPoLhute propustí mazání pouze při rovnosti se smazat. |
| Možné účinky při volání | Žádné I/O ani automatické smazání při vytvoření nebo porovnání hodnoty. |
| Chyby a meze | Nejde o sedm dalších funkcí. Samotný smazat nepředstavuje vykonané odstranění a ostatní důvody nejsou diagnózou skutečné příčiny nečitelnosti DB. |
| Volající a souvislosti | vyhodnot vrací hodnoty; uklidPoLhute porovnává verdikt a loguje name. Testové zdroje používají stejné hodnoty. |
| Čas a souběh | Synchronní enum hodnoty a porovnání. Věk i nynější čas dodává volající čistého pravidla; enum nic průběžně nepřepočítává. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 34](../../technika/mistni-db-klic-a-obnova.md#localdb-example-34). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

## Pole, konstanty a hodnoty výčtu

Tyto položky se **nepočítají jako další funkce**. U každé je rozlišená hodnota od jejího pozdějšího použití. Typy a defaulty pocházejí z deklarace; knihovní operace mají vlastní hranice vysvětlené v technickém toku.

### `lhutaVychozi`

Ř. 48 · typ `Duration` · hodnota/definice `Duration(days: 30)`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Výchozí minimální stáří názvu i nejnovější změny pro retenční úklid. |
| Vstupy | Duration; Duration(days: 30) |
| Výstup | Čtení pole poskytuje hodnotu typu Duration: Duration(days: 30). Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Výchozí minimální stáří názvu i nejnovější změny pro retenční úklid. |
| Možné účinky při volání | Neměnná deklarace, sama nic nečte ani nemaže. |
| Chyby a meze | Nevztahuje se na výslovné smazání ani limitní větev fresh recovery. |
| Volající a souvislosti | vyhodnot/uklidPoLhute. |
| Čas a souběh | Hodnota se používá při konkrétním volání; není plánovač, který by spouštěl úklid přesně po 30 dnech. |

### `vzorJmena`

Ř. 52 · typ `RegExp` · hodnota/definice `\.necitelna-(\d+)\.bak$`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rozpozná konec hlavního jména a extrahuje epoch timestamp. |
| Vstupy | RegExp; \.necitelna-(\d+)\.bak$ |
| Výstup | Čtení pole poskytuje hodnotu typu RegExp: \.necitelna-(\d+)\.bak$. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Rozpozná konec hlavního jména a extrahuje epoch timestamp. |
| Možné účinky při volání | Neměnná deklarace, sama nic nečte ani nemaže. |
| Chyby a meze | Nečte obsah a nezaručuje správnost časového údaje. |
| Volající a souvislosti | soubory/vyhodnot. |
| Čas a souběh | Hodnota se používá při konkrétním volání; není plánovač, který by spouštěl úklid přesně po 30 dnech. |

### `postranni`

Ř. 57 · typ `List<String>` · hodnota/definice `['-wal', '-shm', '-journal']`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vymezuje tři standardní sidecary jedné skupiny. |
| Vstupy | List\<String>; ['-wal', '-shm', '-journal'] |
| Výstup | Čtení pole poskytuje hodnotu typu List\<String>: ['-wal', '-shm', '-journal']. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Vymezuje tři standardní sidecary jedné skupiny. |
| Možné účinky při volání | Neměnná deklarace, sama nic nečte ani nemaže. |
| Chyby a meze | Není seznam libovolných záloh nebo foto/export souborů. |
| Volající a souvislosti | soubory/_vsechnyCasti. |
| Čas a souběh | Hodnota se používá při konkrétním volání; není plánovač, který by spouštěl úklid přesně po 30 dnech. |

### `nejstarsiRozumneRazitkoMs`

Ř. 61 · typ `int` · hodnota/definice `1577836800000`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odmítne timestamp před začátkem roku 2020 UTC. |
| Vstupy | int; 1577836800000 |
| Výstup | Čtení pole poskytuje hodnotu typu int: 1577836800000. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Odmítne timestamp před začátkem roku 2020 UTC. |
| Možné účinky při volání | Neměnná deklarace, sama nic nečte ani nemaže. |
| Chyby a meze | Je to technická věrohodnost jména, ne skutečné měření doby zadržení. |
| Volající a souvislosti | vyhodnot. |
| Čas a souběh | Hodnota se používá při konkrétním volání; není plánovač, který by spouštěl úklid přesně po 30 dnech. |

### `typStopy`

Ř. 64 · typ `String` · hodnota/definice `db_quarantine_expired`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Pojmenuje historickou notifikační stopu úklidu. |
| Vstupy | String; db_quarantine_expired |
| Výstup | Čtení pole poskytuje hodnotu typu String: db_quarantine_expired. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Pojmenuje historickou notifikační stopu úklidu. |
| Možné účinky při volání | Neměnná deklarace, sama nic nečte ani nemaže. |
| Chyby a meze | Záznam do historie není systémový poplach nebo důkaz trvalého zápisu. |
| Volající a souvislosti | _zapisStopu. |
| Čas a souběh | Hodnota se používá při konkrétním volání; není plánovač, který by spouštěl úklid přesně po 30 dnech. |

### `VerdiktUklidu.neniKarantena`

Ř. 339 · typ `VerdiktUklidu` · hodnota/definice `neniKarantena`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Název nesplnil vzor karantény. |
| Vstupy | VerdiktUklidu; neniKarantena |
| Výstup | Čtení pole poskytuje hodnotu typu VerdiktUklidu: neniKarantena. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Název nesplnil vzor karantény. |
| Možné účinky při volání | Samotná enum hodnota nic nevykonává. |
| Chyby a meze | Nejde o důkaz uskutečněného delete; výsledek může následným FS selháním zastarat. |
| Volající a souvislosti | vyhodnot vrací; uklidPoLhute maže jen pro smazat. |
| Čas a souběh | Synchronně zvolený výsledek pravidla pro předané časy, ne živý watcher. |

### `VerdiktUklidu.razitkoNecitelne`

Ř. 342 · typ `VerdiktUklidu` · hodnota/definice `razitkoNecitelne`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Timestamp názvu nelze parsovat nebo je nejvýše nula. Kladný timestamp před rokem 2020 patří do hodinyNesedi, nikoli do této hodnoty. |
| Vstupy | VerdiktUklidu; razitkoNecitelne |
| Výstup | Čtení pole poskytuje hodnotu typu VerdiktUklidu: razitkoNecitelne. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Samotná hodnota nic nerozhoduje. Funkce vyhodnot ji vrací za podmínky: Timestamp názvu nelze parsovat nebo je nejvýše nula. Kladný timestamp před rokem 2020 patří do hodinyNesedi, nikoli do této hodnoty. |
| Možné účinky při volání | Samotná enum hodnota nic nevykonává. |
| Chyby a meze | Nejde o důkaz uskutečněného delete; výsledek může následným FS selháním zastarat. |
| Volající a souvislosti | vyhodnot vrací; uklidPoLhute maže jen pro smazat. |
| Čas a souběh | Synchronně zvolený výsledek pravidla pro předané časy, ne živý watcher. |

### `VerdiktUklidu.hodinyNesedi`

Ř. 345 · typ `VerdiktUklidu` · hodnota/definice `hodinyNesedi`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Kladný timestamp názvu leží před rokem 2020 nebo v budoucnosti vůči nyniMs. Budoucí mtime se zde netestuje a tuto hodnotu samo nevrací. |
| Vstupy | VerdiktUklidu; hodinyNesedi |
| Výstup | Čtení pole poskytuje hodnotu typu VerdiktUklidu: hodinyNesedi. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Samotná hodnota nic nerozhoduje. Funkce vyhodnot ji vrací za podmínky: Kladný timestamp názvu leží před rokem 2020 nebo v budoucnosti vůči nyniMs. Budoucí mtime se zde netestuje a tuto hodnotu samo nevrací. |
| Možné účinky při volání | Samotná enum hodnota nic nevykonává. |
| Chyby a meze | Nejde o důkaz uskutečněného delete; výsledek může následným FS selháním zastarat. |
| Volající a souvislosti | vyhodnot vrací; uklidPoLhute maže jen pro smazat. |
| Čas a souběh | Synchronně zvolený výsledek pravidla pro předané časy, ne živý watcher. |

### `VerdiktUklidu.lhutaNeuplynula`

Ř. 348 · typ `VerdiktUklidu` · hodnota/definice `lhutaNeuplynula`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Od timestampu názvu ještě neuběhla lhůta. |
| Vstupy | VerdiktUklidu; lhutaNeuplynula |
| Výstup | Čtení pole poskytuje hodnotu typu VerdiktUklidu: lhutaNeuplynula. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Od timestampu názvu ještě neuběhla lhůta. |
| Možné účinky při volání | Samotná enum hodnota nic nevykonává. |
| Chyby a meze | Nejde o důkaz uskutečněného delete; výsledek může následným FS selháním zastarat. |
| Volající a souvislosti | vyhodnot vrací; uklidPoLhute maže jen pro smazat. |
| Čas a souběh | Synchronně zvolený výsledek pravidla pro předané časy, ne živý watcher. |

### `VerdiktUklidu.zmenaNezjistena`

Ř. 351 · typ `VerdiktUklidu` · hodnota/definice `zmenaNezjistena`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Nejnovější změna skupiny není známá. |
| Vstupy | VerdiktUklidu; zmenaNezjistena |
| Výstup | Čtení pole poskytuje hodnotu typu VerdiktUklidu: zmenaNezjistena. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Nejnovější změna skupiny není známá. |
| Možné účinky při volání | Samotná enum hodnota nic nevykonává. |
| Chyby a meze | Nejde o důkaz uskutečněného delete; výsledek může následným FS selháním zastarat. |
| Volající a souvislosti | vyhodnot vrací; uklidPoLhute maže jen pro smazat. |
| Čas a souběh | Synchronně zvolený výsledek pravidla pro předané časy, ne živý watcher. |

### `VerdiktUklidu.souborJeCerstvy`

Ř. 354 · typ `VerdiktUklidu` · hodnota/definice `souborJeCerstvy`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Od poslední změny ještě neuběhla lhůta. |
| Vstupy | VerdiktUklidu; souborJeCerstvy |
| Výstup | Čtení pole poskytuje hodnotu typu VerdiktUklidu: souborJeCerstvy. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Od poslední změny ještě neuběhla lhůta. |
| Možné účinky při volání | Samotná enum hodnota nic nevykonává. |
| Chyby a meze | Nejde o důkaz uskutečněného delete; výsledek může následným FS selháním zastarat. |
| Volající a souvislosti | vyhodnot vrací; uklidPoLhute maže jen pro smazat. |
| Čas a souběh | Synchronně zvolený výsledek pravidla pro předané časy, ne živý watcher. |

### `VerdiktUklidu.smazat`

Ř. 357 · typ `VerdiktUklidu` · hodnota/definice `smazat`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Obě stáří dosáhla lhůty a předchozí ochrany prošly. |
| Vstupy | VerdiktUklidu; smazat |
| Výstup | Čtení pole poskytuje hodnotu typu VerdiktUklidu: smazat. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Obě stáří dosáhla lhůty a předchozí ochrany prošly. |
| Možné účinky při volání | Samotná enum hodnota nic nevykonává. |
| Chyby a meze | Nejde o důkaz uskutečněného delete; výsledek může následným FS selháním zastarat. |
| Volající a souvislosti | vyhodnot vrací; uklidPoLhute maže jen pro smazat. |
| Čas a souběh | Synchronně zvolený výsledek pravidla pro předané časy, ne živý watcher. |
