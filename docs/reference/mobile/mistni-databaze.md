# Místní databáze a šifrované otevření

[Technický tok a meze obnovy](../../technika/mistni-db-klic-a-obnova.md) · [Účet a vlastní data](../../uzivatel/ucet-a-data.md) · [Reference](../README.md)

Zdroj: `mobile/lib/data/local/app_database.dart`. Referenční identifikátory jsou stálé; přesné zdrojové otisky patří do pracovního manifestu. K původním 36 jednotkám přibývá 35 individuálně popsaných deklarací: 22 volatelných rolí a 13 datových deklarací včetně polí, konstant a modelu. Generované metody se nepřičítají. Aktuální rozšíření pokrývá schéma 15, počty neodeslaných a samostatnou SQL karanténu; neznačí ostatní těla souboru za nově zkontrolovaná.

**Ověření:** významy jsou odvozené staticky ze zdroje a přímých souvislostí. Aplikace, storage, preference, DB, test ani zařízení nebyly spuštěné. `NOT_EXECUTED` označuje tuto hranici důkazu a nenahrazuje níže popsané skutečné možné účinky metod. Stav sestavení či instalace má vlastní [matici vydání](../../zmeny/vydani.md).

Aktualizace N-4 přidává čtyři přesně vymezené deklarace a obnovuje šest souvisejících jednotek počítání/modelu/mazání. Původní počty a přezkumy ostatních jednotek zůstávají historické; celý app_database.dart se znovu neověřoval. [Výklad a omezení přenosu](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru).

## Jednotky

- [AppDatabase](#symbol-48c23745da35dfd4)
- [AppDatabase.new](#symbol-1ac4f05c5b712cd3)
- [AppDatabase.forTesting](#symbol-64c53bee31af1d78)
- [AppDatabase.schemaVersion](#symbol-b66662adefc7ef6c)
- [AppDatabase.migration](#symbol-c8a1c5121f97165c)
- [AppDatabase.migration.@onCreate:1](#symbol-b070c472c633b342)
- [AppDatabase.migration.@onUpgrade:1](#symbol-cf0acfcd5968a7be)
- [AppDatabase.migration.@beforeOpen:1](#symbol-354875c54e6ddd16)
- [AppDatabase._pridatSloupecPokudChybi](#symbol-63e8fb734983ee73)
- [AppDatabase._pridatSloupecPokudChybi.@any:1](#symbol-72c55153659f846d)
- [AppDatabase.wipeAllHealthData](#symbol-f4b66ddae0998d15)
- [AppDatabase.wipeAllHealthData.@transaction:1](#symbol-054e962c398391c0)
- [_openConnection](#symbol-5817fbb8b37e8bc4)
- [_openConnection.@LazyDatabase:1](#symbol-67880cba4ad48c08)
- [_openConnection.@LazyDatabase:1.@setup:1](#symbol-a08db50246b26a34)
- [_configureSqlCipherForCurrentIsolate](#symbol-04b70dbd8fbbd597)
- [_keyPragma](#symbol-4ebcde2865a84612)
- [_requireSqlCipher](#symbol-38d872bae49830a5)
- [_prepareEncryptedDatabase](#symbol-10e3bccbfab55a8c)
- [_exportPlaintextDatabase](#symbol-ea6c38ece45ea188)
- [_replaceWithEncryptedFile](#symbol-586781636f647a7a)
- [_recoverWithFreshDatabase](#symbol-981263dd65223813)
- [_createFreshEncryptedDatabase](#symbol-b0d34b56e637b6a3)
- [_canOpenEncrypted](#symbol-8808a35ead7b4135)
- [_canOpenPlaintext](#symbol-d669f8155815965c)
- [_verifyEncryptedDatabase](#symbol-7d4a20bc73819666)
- [_requireIntegrity](#symbol-083bbe5aae83527d)
- [_readUserTableCounts](#symbol-0845519ff652cb4e)
- [_readIntPragma](#symbol-60128dce44b2795d)
- [_sameCounts](#symbol-a524814324478cf3)
- [_escapeSqlString](#symbol-acb004b5605960e8)
- [_redactDbError](#symbol-e1f52cfda68622df)
- [_odlozNecitelnouDb](#symbol-bb7ef2a65cc1e61a)
- [_pocetKaranten](#symbol-ff4f75ae5e80dd0a)
- [_deleteSidecars](#symbol-1f056235efb798c1)
- [_deleteIfExists](#symbol-f898677e336aaa0d)

- [AppDatabase.pocetNeodeslanych](#symbol-af7c48ca5b3a3272)
- [AppDatabase.pocetNeodeslanych.pocet](#symbol-8ba204786ba8fda8)
- [AppDatabase.zahodNeodeslane](#symbol-7062631d058d0107)
- [AppDatabase.zahodNeodeslane.@transaction:1](#symbol-632160a6b43ac5b3)
- [AppDatabase.pocetDavekVKaranteneMladsich](#symbol-168f69a5d310bda1)
- [AppDatabase.radkyKaranteny](#symbol-e96f1a839fa01155)
- [AppDatabase.vlozDoKaranteny](#symbol-17efea9246202aa3)
- [AppDatabase.priradKarantenuUctu](#symbol-d72c6308559125c6)
- [AppDatabase.odmitniPrenosKaranteny](#symbol-6a598f671944695d)
- [AppDatabase.smazZKaranteny](#symbol-f18f14fd0e8724b7)
- [AppDatabase.smazZKaranteny.@transaction:1](#symbol-50d1b742f4d8de06)
- [kTabulkaKaranteny](#symbol-2fbbeec4a2f254c0)
- [kRychleTypyInzulinuKaranteny](#symbol-37fc4b5feb5b59d6)
- [davkaKarantenyPatriDoIob](#symbol-69a3f9c8d5095d86)
- [kSqlTabulkaKaranteny](#symbol-9d90ccbe4273ef11)
- [PocetNeodeslanych.prefSenzory](#symbol-ee442f97d8429c68)
- [PocetNeodeslanych.prefSenzoryList](#symbol-fef077d3b768aca8)
- [PocetNeodeslanych.senzoryZPrefs](#symbol-931519dede66e03b)
- [PocetNeodeslanych.senzory](#symbol-b0935e51baafe615)
- [PocetNeodeslanych](#symbol-78221238d890a961)
- [PocetNeodeslanych.new](#symbol-0766ccd2710ea70d)
- [PocetNeodeslanych.nic](#symbol-77490f766b952572)
- [PocetNeodeslanych.tabulkyDruhu](#symbol-fcdc2de7286a6c65)
- [PocetNeodeslanych.prefFotkyJidel](#symbol-f91ecdb3ed8d9949)
- [PocetNeodeslanych.prefFotkyKatalogu](#symbol-75761dd96e75141b)
- [PocetNeodeslanych.fotkyZPrefs](#symbol-319b2868e6ac5b74)
- [PocetNeodeslanych.podleDruhu](#symbol-611aa41f25682f6a)
- [PocetNeodeslanych.fronta](#symbol-f2869e85c03aa53d)
- [PocetNeodeslanych.fotky](#symbol-cae37d785670b51b)
- [PocetNeodeslanych.telemetrie](#symbol-4bba11f156e39e4d)
- [PocetNeodeslanych.syaiFronta](#symbol-5f10376f6d26a736)
- [PocetNeodeslanych._soucetDruhu](#symbol-29fba9c03d081381)
- [PocetNeodeslanych._soucetDruhu.@fold:1](#symbol-dc8651de89b96137)
- [PocetNeodeslanych._soucetFronty](#symbol-6ca229126bbbd280)
- [PocetNeodeslanych._soucetFronty.@fold:1](#symbol-667251e5b9815542)
- [PocetNeodeslanych.blokujici](#symbol-aee28a30416d6cfb)
- [PocetNeodeslanych.blokuje](#symbol-1ced63323479c677)
- [PocetNeodeslanych.popisCs](#symbol-d09397669efa33ea)
- [PocetNeodeslanych.popisCs.pridej](#symbol-faab81c8e2b03f3e)

<a id="symbol-48c23745da35dfd4"></a>

## `AppDatabase`

`SYMBOL-48c23745da35dfd4` · class · aktuální deklarace/rozsah ř. 76–633; zdrojové otisky v pracovním manifestu.

```dart
class AppDatabase extends _$AppDatabase
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Poskytuje vlastní mobilní databázi Drift nad dvanácti tabulkami a dvanácti DAO a propojuje ji se šifrovaným otevřením. |
| Vstupy | Produkční konstruktor používá místní odložený executor; forTesting přijímá QueryExecutor zvenčí. Deklarace tabulek a DAO pocházejí z anotace a generovaného předka _$AppDatabase. |
| Výstup | Instance AppDatabase s cílovým schématem 15, migrační strategií, výmazem živých dat, souhrnem neodeslaných a samostatnou SQL karanténou. |
| Postup a větve | Zděděné operace používají generovanou Drift vrstvu. Vlastní kód volí připojení, vytváří a mění schéma, přidává indexy a poskytuje wipeAllHealthData; generované metody nejsou nové vlastní jednotky této reference. Verze 15 přidává surovou tabulku neodeslane_karantena mimo generovaný seznam dvanácti Drift tabulek; její CRUD a početní varování jsou vlastní metody. Model PocetNeodeslanych je oddělený hodnotový kontrakt. |
| Možné účinky při volání | Použití instance může otevřít nebo změnit soubory SQLite, provést migrace a SQL, získat klíč či zahájit větev s novou prázdnou DB. Samotná deklarace třídy nic takového nevykonává. |
| Chyby a meze | Úspěšná konstrukce objektu nepotvrzuje otevření souboru ani obnovení dat. Testový executor může zcela obejít produkční šifrovací cestu. |
| Volající a souvislosti | Registrace configureDependencies poskytuje singleton, DAO a repository jej používají; AuthRepository používá výmaz při změně či odstranění účtu. Testy někdy dodávají paměťový NativeDatabase. |
| Čas a souběh | Produkční executor je lazy a jeho otevření začne až při požadavku na DB. SQL uvnitř přípravy může být synchronní ještě před vznikem background executor; async označení neznamená vše mimo původní isolate. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 40](../../technika/mistni-db-klic-a-obnova.md#localdb-example-40). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `app_database.dart` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): `pocetNeodeslanych` počítá i neodeslanou změnu senzorů (N-4, 3. 11. 2026): ze SharedPreferences čte `PocetNeodeslanych.senzoryZPrefs` (značka `sensor_sessions_unsent_v1`), při chybě čtení dosadí 1 (blokovat, chybějící údaj není nula) a předá ji jako `senzory`. Vědomé zahození neodeslaných smaže i tuto značku (`PocetNeodeslanych.prefSenzory`); samotný seznam senzorů smaže až úklid přepnutí účtu.

<a id="symbol-1ac4f05c5b712cd3"></a>

## `AppDatabase.new`

`SYMBOL-1ac4f05c5b712cd3` · constructor · deklarace ř. 77, současný zdrojový rozsah 77–77.

```dart
AppDatabase()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří produkční objekt databáze s odloženým připojením. |
| Vstupy | Bez parametrů; předkovi předá výsledek _openConnection(). |
| Výstup | Nová AppDatabase nad LazyDatabase. |
| Postup a větve | Zavolá factory odloženého executoru a předá jej konstruktoru _$AppDatabase. Neprovádí vlastní SELECT ani migraci. |
| Možné účinky při volání | Vytvoří executor a objekty; skutečné soubory, klíč a schéma řeší až později spuštěný opener. |
| Chyby a meze | Návrat konstruktoru není test dostupnosti SQLCipher, storage ani souboru. |
| Volající a souvislosti | configureDependencies registruje AppDatabase přes tento konstruktor pro běžný mobilní běh. |
| Čas a souběh | Synchronní konstruktor. První DB operace později spustí otevření LazyDatabase; více čekajících požadavků dané instance sdílí jeho open completer. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 41](../../technika/mistni-db-klic-a-obnova.md#localdb-example-41). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-64c53bee31af1d78"></a>

## `AppDatabase.forTesting`

`SYMBOL-64c53bee31af1d78` · constructor · deklarace ř. 79, současný zdrojový rozsah 79–79.

```dart
AppDatabase.forTesting(super.e)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Umožní zvolit executor pro test nebo jinou výslovnou konstrukci. |
| Vstupy | Povinný poziční QueryExecutor e předaný pomocí super.e do generovaného předka. |
| Výstup | AppDatabase používající přesně dodaný executor. |
| Postup a větve | Jen deleguje konstrukci předkovi; nevolá _openConnection ani přípravné souborové helpery. |
| Možné účinky při volání | Uloží executor; jeho pozdější použití může provádět SQL podle konkrétní implementace. Samotný konstruktor nic nemaže. |
| Chyby a meze | Paměťový nebo nešifrovaný executor neověří chování produkčního SQLCipher otevření. Jméno forTesting nezakazuje jiné použití. |
| Volající a souvislosti | Zdrojový setUp v mobile/test/core/services/prepnuti_uctu_2026_09_2x_test.dart:582–584 předává NativeDatabase.memory(). Cesta mobile/test/helpers/test_db.dart v aktuálním snímku neexistuje, proto se jako caller neuvádí. |
| Čas a souběh | Synchronní delegace. Časování a izolace následných operací závisejí na předaném executoru a Drift. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `e` | `QueryExecutor`; povinný poziční, typ odvozený | `Bez defaultu` | Executor zděděného konstruktoru _$AppDatabase; zdroj používá super.e. Libovolný QueryExecutor; může obejít produkční šifrování. | Nevztahuje se |

[Konkrétní neprovedený příklad 42](../../technika/mistni-db-klic-a-obnova.md#localdb-example-42). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-b66662adefc7ef6c"></a>

## `AppDatabase.schemaVersion`

`SYMBOL-b66662adefc7ef6c` · getter · aktuální deklarace/rozsah ř. 86–86; zdrojové otisky v pracovním manifestu.

```dart
int get schemaVersion
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Oznámí Drift cílovou verzi vlastního schématu. |
| Vstupy | Bez parametrů nebo I/O; pevná celočíselná hodnota. |
| Výstup | `int` 15. |
| Postup a větve | Vrátí literál 15. Sama nezjišťuje aktuální user_version souboru. |
| Možné účinky při volání | Žádná mutace; migrační infrastruktura podle hodnoty později rozhoduje o otevření. |
| Chyby a meze | Hodnota není verze APK, šifrovacího formátu ani důkaz dokončené migrace konkrétní instalace. |
| Volající a souvislosti | Generovaná Drift databáze a její otevírací migrace. |
| Čas a souběh | Synchronní getter bez await a zámku. Stejná hodnota pro všechna čtení této verze zdroje. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 43](../../technika/mistni-db-klic-a-obnova.md#localdb-example-43). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-c8a1c5121f97165c"></a>

## `AppDatabase.migration`

`SYMBOL-c8a1c5121f97165c` · getter · aktuální deklarace/rozsah ř. 89–319; zdrojové otisky v pracovním manifestu.

```dart
MigrationStrategy get migration
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví pravidla vytvoření, upgradu a úpravy indexů při otevření databáze. |
| Vstupy | Bez parametrů; zachycuje instanci DB a její tabulky. Vrací callbacky pro Migrator a OpeningDetails. |
| Výstup | MigrationStrategy s onCreate, onUpgrade a beforeOpen. |
| Postup a větve | Vrátí onCreate, onUpgrade a beforeOpen. onCreate po createAll doplní vlastní SQL karanténu; onUpgrade totéž přidává při from<15 po předchozích nezávislých krocích. beforeOpen zůstává samostatnou indexovou fází. Getter těla callbacků ještě neprovádí. |
| Možné účinky při volání | Vytvoří objekty a closure; SQL účinky nastávají až při volání příslušného callbacku Drift vrstvou. |
| Chyby a meze | Strategie nepřevádí sama nečitelnou DB na čitelnou a nenahrazuje předchozí přípravu SQLCipher. |
| Volající a souvislosti | Drift otevírací infrastruktura; konkrétní onCreate/onUpgrade/beforeOpen jsou samostatně doložené role. |
| Čas a souběh | Getter je synchronní. Asynchronní callbacky čekají své SQL kroky postupně; nelze jeho návrat považovat za dokončení migrace. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 44](../../technika/mistni-db-klic-a-obnova.md#localdb-example-44). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-b070c472c633b342"></a>

## `AppDatabase.migration.@onCreate:1`

`SYMBOL-b070c472c633b342` · callback · aktuální deklarace/rozsah ř. 90–95; zdrojové otisky v pracovním manifestu.

```dart
Future<void> Function(Migrator m)
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří celé aktuálně deklarované schéma nové databáze. |
| Vstupy | Povinný Migrator m předaný Drift při onCreate. |
| Výstup | Future\<void> po dokončení createAll a následného vytvoření samostatné SQL karantény. |
| Postup a větve | Postupně awaituje m.createAll() a customStatement(kSqlTabulkaKaranteny). Karanténa není v anotovaném seznamu Drift tabulek, samotné createAll ji proto nepokrývá. |
| Možné účinky při volání | Vytvoří deklarované Drift schéma a surovou SQL tabulku karantény. Neobnovuje zdravotní historii, nevkládá karanténní řádky a nezačíná pull ze serveru. |
| Chyby a meze | Chyba kteréhokoli kroku propaguje do otevírání. IF NOT EXISTS neporovnává existující strukturu karantény; callback neobsahuje vlastní transaction. |
| Volající a souvislosti | Callback MigrationStrategy.onCreate při nově vytvářeném schématu. |
| Čas a souběh | Dva await v pevném pořadí; nejde o souborovou transakci s přípravou klíče nebo s budoucí synchronizací. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `m` | `Migrator`; povinný poziční, typ odvozený | `Bez defaultu` | Drift migrátor konkrétního otevření. Předává infrastruktura, helper nepřidává kontrolu identity DB. | Nevztahuje se |

[Konkrétní neprovedený příklad 45](../../technika/mistni-db-klic-a-obnova.md#localdb-example-45). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-cf0acfcd5968a7be"></a>

## `AppDatabase.migration.@onUpgrade:1`

`SYMBOL-cf0acfcd5968a7be` · callback · aktuální deklarace/rozsah ř. 96–254; zdrojové otisky v pracovním manifestu.

```dart
Future<void> Function(Migrator m, int from, int to)
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Postupně doplní chybějící části starších verzí schématu až do dnešní verze. |
| Vstupy | Migrator m, int from a int to; větvení používá from, parametr to v těle nečte. |
| Výstup | Future\<void> po sekvenci odpovídajících migračních kroků. |
| Postup a větve | Pro from<2 přidá CGM a inzulin, <3 prostřik, <4 podtyp, <5 rescue, <6 jídla/sacharidy, <7 tlak, <8 veřejné potraviny, <9 vazbu dávky na jídlo, <10 HbA1c a váhu, <11 bolusové návrhy a logy, <12 označí dřívější prostřiky jako smazané/pending, <13 čtyři rescue sloupce a <14 šest jídelních, pět snapshotových a jeden vlákninový sloupec. Poslední sloupce používají kontrolu názvu před přidáním. Dále pro from<15 awaituje customStatement(kSqlTabulkaKaranteny), tedy CREATE TABLE IF NOT EXISTS pro oddělenou karanténu. Starší podmínky se nepřepisují novým cílovým to. |
| Možné účinky při volání | Vytváří tabulky/sloupce a u kroku <12 mění existující inzulinové řádky. Schéma ani data nekopíruje do karantény. |
| Chyby a meze | Neznámé nekonzistentní typy existujících sloupců name-only kontrola neopraví. SQL chyba přeruší další kroky a propaguje; není zde vlastní fallback na prázdnou DB ani výslovná transakce celé migrační sekvence. Již provedené samostatné kroky nelze jen z tohoto callbacku prohlásit za vrácené. |
| Volající a souvislosti | Drift GeneratedDatabase.beforeOpen volá tento callback při změně verze již existující DB: OpeningDetails.hadUpgrade testuje nerovnost versionBefore a versionNow, tedy i vyšší původní verzi. Pro from>=15 žádná zdejší větev from<2 až from<15 neprojde. |
| Čas a souběh | Samostatné podmínky se vyhodnocují proti stejnému from a provádějí postupně s await, takže from=12 splní <13, <14 i <15. Callback nevolá transaction a připnutá cesta GeneratedDatabase.beforeOpen jej přímo awaituje v BeforeOpenRunner; nelze mu připsat automatickou společnou transakci nebo rollback všech kroků. Otevírací lock jedné Drift instance není společný zámek jiných instancí. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `m` | `Migrator`; povinný poziční, typ odvozený | `Bez defaultu` | Drift migrátor konkrétního otevření. Předává infrastruktura, helper nepřidává kontrolu identity DB. | Nevztahuje se |
| `from` | `int`; povinný poziční, typ odvozený | `Bez defaultu` | Původní verze schématu. from řídí nezávislé prahy <2 až <15. | Nevztahuje se |
| `to` | `int`; povinný poziční, typ odvozený | `Bez defaultu` | Cílová verze předaná Drift; v těle nepoužitá. Neřídí místní podmínky; getter aktuálně vrací 15. | Nevztahuje se |

[Konkrétní neprovedený příklad 46](../../technika/mistni-db-klic-a-obnova.md#localdb-example-46). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-354875c54e6ddd16"></a>

## `AppDatabase.migration.@beforeOpen:1`

`SYMBOL-354875c54e6ddd16` · callback · deklarace ř. 255, současný zdrojový rozsah 255–318.

```dart
Future<void> Function(OpeningDetails details)
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zajistí očekávané indexy před běžným použitím otevřené DB. |
| Vstupy | OpeningDetails details je předán callbacku, tělo jej nečte; používá customStatement této DB. |
| Výstup | Future\<void> po jedenácti CREATE INDEX IF NOT EXISTS. |
| Postup a větve | Postupně vytváří tři server_id indexy, tři indexy glykemie, dva inzulinu, dva jídelních událostí a index aktivních jídel. IF NOT EXISTS brání opětovnému vytvoření stejného pojmenovaného indexu. |
| Možné účinky při volání | Může měnit schéma a zabrat čas při vytvoření indexu; nemění zdravotní hodnoty ani nezačíná síťovou synchronizaci. |
| Chyby a meze | Existující index stejného jména nepřezkoumá podle definice. Chyba kteréhokoli SQL přeruší další příkazy. |
| Volající a souvislosti | Callback MigrationStrategy.beforeOpen při otevření včetně již aktuálního schématu. |
| Čas a souběh | Jedenáct awaitovaných příkazů za sebou před návratem callbacku. Nevynucuje novou stavbu všech indexů při každém otevření. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `details` | `OpeningDetails`; povinný poziční, typ odvozený | `Bez defaultu` | Údaje o otevření předané Drift; v těle nepoužité. Indexy se tvoří bez větvení podle details. | Nevztahuje se |

[Konkrétní neprovedený příklad 47](../../technika/mistni-db-klic-a-obnova.md#localdb-example-47). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-63e8fb734983ee73"></a>

## `AppDatabase._pridatSloupecPokudChybi`

`SYMBOL-63e8fb734983ee73` · method · deklarace ř. 325, současný zdrojový rozsah 321–336.

```dart
Future<void> _pridatSloupecPokudChybi( Migrator m, TableInfo table, GeneratedColumn column, )
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přidá sloupec pouze pokud v dané tabulce dosud není sloupec téhož jména. |
| Vstupy | Povinné Migrator m, TableInfo table a GeneratedColumn column; jde o objekty známého schématu, nikoli uživatelský SQL text. |
| Výstup | Future\<void>; bez změny při nalezeném názvu, jinak po m.addColumn. |
| Postup a větve | Načte PRAGMA table_info s escapovaným názvem tabulky, pomocí any porovná data["name"] s column.$name a při nenalezení awaituje addColumn. |
| Možné účinky při volání | Čte schéma a případně provede ALTER TABLE prostřednictvím Drift. Nevyhodnocuje hodnoty řádků. |
| Chyby a meze | Kontroluje jen existenci názvu, nikoli typ, default nebo nullability. Mezi kontrolou a změnou není vlastní zámek; chyba SQL propaguje. |
| Volající a souvislosti | Migrační callback onUpgrade pro dodatky verze 13 a 14. |
| Čas a souběh | Po awaitovaném načtení následuje synchronní any a případný druhý await. Opakovaný postup po existujícím názvu je beze změny, současné jiné připojení může výsledek kontroly před změnou zastarat. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `m` | `Migrator`; povinný poziční | `Bez defaultu` | Drift migrátor konkrétního otevření. Předává infrastruktura, helper nepřidává kontrolu identity DB. | Nevztahuje se |
| `table` | `TableInfo`; povinný poziční | `Bez defaultu` | Tabulka pro PRAGMA table_info a případný ALTER. Název identifikátoru se escapuje. | Nevztahuje se |
| `column` | `GeneratedColumn`; povinný poziční | `Bez defaultu` | Deklarace cílového sloupce. Kontrola existence porovnává pouze $name. | Nevztahuje se |

[Konkrétní neprovedený příklad 48](../../technika/mistni-db-klic-a-obnova.md#localdb-example-48). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-72c55153659f846d"></a>

## `AppDatabase._pridatSloupecPokudChybi.@any:1`

`SYMBOL-72c55153659f846d` · callback · deklarace ř. 333, současný zdrojový rozsah 333–333.

```dart
bool Function(QueryRow r)
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rozpozná řádek metadat odpovídající přidávanému sloupci. |
| Vstupy | QueryRow r z PRAGMA table_info; zachycený GeneratedColumn column. |
| Výstup | bool rovnosti r.data["name"] a column.$name. |
| Postup a větve | Jednou porovná název; nezkoumá další metadata sloupce. |
| Možné účinky při volání | Žádné SQL ani mutace; jen čte mapu řádku a vlastnost deklarace. |
| Chyby a meze | Shodný název neprokazuje shodný typ nebo omezení. Jiné pole name se nerovná cílovému názvu. |
| Volající a souvislosti | Iterable.any uvnitř _pridatSloupecPokudChybi. |
| Čas a souběh | Synchronní predicate vyhodnocovaný do první shody. Nemá await ani vlastní asynchronní závod. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `r` | `QueryRow`; povinný poziční, typ odvozený | `Bez defaultu` | Řádek PRAGMA s name metadatem. Porovnává data["name"] bez dalších normalizací. | Nevztahuje se |

[Konkrétní neprovedený příklad 49](../../technika/mistni-db-klic-a-obnova.md#localdb-example-49). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-f4b66ddae0998d15"></a>

## `AppDatabase.wipeAllHealthData`

`SYMBOL-f4b66ddae0998d15` · method · aktuální deklarace/rozsah ř. 367–381; zdrojové otisky v pracovním manifestu.

```dart
Future<void> wipeAllHealthData()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odstraní vybraná místní zdravotní a osobní data v databázové transakci. |
| Vstupy | Bez parametrů; instance DB se svými tabulkami. Metoda sama nepřijímá ani neověřuje souhlas uživatele. |
| Výstup | Future\<void> po dokončení transaction; při chybě nehlásí úspěch. |
| Postup a větve | Awaituje jednu transakci s jedenácti delete(...).go() operacemi v určeném pořadí. Veřejnou potravinovou cache ponechá. |
| Možné účinky při volání | Maže řádky glykemie, inzulinu, jídelních událostí, jídel, kategorií jídel, rescue, tlaku, HbA1c, váhy, aplikačních logů a sync fronty. Sama nemaže DB soubor, klíč, fotografie, preference ani karanténu. |
| Chyby a meze | Jde o nízkoúrovňový výmaz: sám neověřuje export, souhlas ani úspěšnou synchronizaci. Neodeslané živé řádky by byly smazány spolu s ostatními; dnešní vnější účtové pojistky je musí před úklidem vyřešit. Chyby DB propagují. Karanténní tabulka neodeslane_karantena není mezi DELETE a přežije tuto metodu. |
| Volající a souvislosti | Účtový úklid volaný AuthRepository a související tok změny identity; pojistka neodeslaných a případný přesun do karantény běží vnější vrstvou. Metoda sama nevolá smazZKaranteny ani fyzický výmaz odložených nečitelných DB souborů. |
| Čas a souběh | Jedna awaitovaná Drift transakce, její callback provádí mazaní sériově. Její atomická hranice nezahrnuje pozdější soubory/preferences ani vnější API; vnější existující transakce může podle Drift sdílet transakční kontext. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 50](../../technika/mistni-db-klic-a-obnova.md#localdb-example-50). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-054e962c398391c0"></a>

## `AppDatabase.wipeAllHealthData.@transaction:1`

`SYMBOL-054e962c398391c0` · callback · deklarace ř. 368, současný zdrojový rozsah 368–380.

```dart
Future<void> Function()
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Provede vlastní sekvenci SQL mazání zdravotních a účtových tabulek. |
| Vstupy | Bez explicitních parametrů; zachycuje AppDatabase a transaction kontext. |
| Výstup | Future\<void> po jedenáctém delete(...).go(). |
| Postup a větve | Sériově maže glucoseReadingsTable, insulinDosesTable, mealEventsTable, mealsTable, mealCategoriesTable, rescueEventsTable, bloodPressureTable, hba1cTable, weightTable, appEventLogsTable a syncQueueTable. |
| Možné účinky při volání | Odstraňuje řádky těchto tabulek; žádnou tabulku nedropuje, veřejné potraviny neodstraňuje a nedělá souborové mazání. |
| Chyby a meze | První SQL chyba ukončí další příkazy a propaguje do transaction. Počet smazaných řádků se nevrací. |
| Volající a souvislosti | Callback AppDatabase.wipeAllHealthData předaný metodě transaction. |
| Čas a souběh | Každý delete je awaitován před dalším. Commit/rollback řídí vnější transaction, nikoli tento callback samostatně. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 51](../../technika/mistni-db-klic-a-obnova.md#localdb-example-51). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-5817fbb8b37e8bc4"></a>

## `_openConnection`

`SYMBOL-5817fbb8b37e8bc4` · function · deklarace ř. 849, současný zdrojový rozsah 849–909.

```dart
LazyDatabase _openConnection()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Připraví odložené produkční připojení databáze. |
| Vstupy | Bez parametrů; vlastní opener closure používá platformu, storage a aplikační dokumentový adresář až při spuštění. |
| Výstup | QueryExecutor implementovaný LazyDatabase. |
| Postup a větve | Vrátí LazyDatabase nad async openerem; její konstrukce nespouští přípravný SQLCipher tok. |
| Možné účinky při volání | Vytvoří executor a closure, zatím bez získání klíče nebo otevírání souboru. |
| Chyby a meze | Nemá okamžitou validaci souboru a případná chyba nastane později při otevření. Vlastní LazyDatabase bez volby background nezaručuje přesunutí přípravy mimo původní isolate. |
| Volající a souvislosti | AppDatabase.new. |
| Čas a souběh | Synchronní factory. Připnutý Drift LazyDatabase2.31.0 sdílí otevření v rámci jedné instance; chybu otevření uchovává její completer a tato factory nepřidává retry. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 52](../../technika/mistni-db-klic-a-obnova.md#localdb-example-52). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-67880cba4ad48c08"></a>

## `_openConnection.@LazyDatabase:1`

`SYMBOL-67880cba4ad48c08` · callback · deklarace ř. 850, současný zdrojový rozsah 850–908.

```dart
Future<QueryExecutor> Function()
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Získá klíč, připraví místní soubor a vytvoří executor se samostatným DB isolate. |
| Vstupy | Bez explicitních parametrů; platforma, DbEncryptionService, getApplicationDocumentsDirectory a pevné jméno glucobite.sqlite. |
| Výstup | Future\<QueryExecutor> s NativeDatabase.createInBackground, nebo propagovaná chyba přípravné části. |
| Postup a větve | Na Androidu awaituje workaround, nastaví SQLCipher resolver pro současný isolate, získá klíč, určí soubor, awaituje _prepareEncryptedDatabase a vrátí background executor s isolateSetup a setup callbackem. |
| Možné účinky při volání | Může komunikovat se storage a Android pluginem, přenastavit SQLite resolver, číst/psát/přejmenovat DB soubory a vytvořit executor pro pracovní isolate. Loguje diagnostiku. |
| Chyby a meze | Catch loguje redigovanou chybu přípravného těla a stack a rethrow. Pozdější výjimka worker setupu není tímto neawaitovaným vytvořením executoru automaticky pokryta. Není příslibem vždy úspěšného startu. |
| Volající a souvislosti | Opener callback LazyDatabase vrácené _openConnection. |
| Čas a souběh | Přípravné await kroky jdou za sebou. Některé sqlite3 operace uvnitř přípravy jsou synchronní v tomto isolate; až následné NativeDatabase používá background isolate. Neexistuje jeden společný lock více nezávislých AppDatabase instancí. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 53](../../technika/mistni-db-klic-a-obnova.md#localdb-example-53). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-a08db50246b26a34"></a>

## `_openConnection.@LazyDatabase:1.@setup:1`

`SYMBOL-a08db50246b26a34` · callback · deklarace ř. 872, současný zdrojový rozsah 872–899.

```dart
void Function(sqlite.Database rawDb)
```

U anonymní role je uveden odvozený funkční typ z konkrétního call site; původní zdroj nemá takto pojmenovanou deklaraci. Role se nepřičítá podruhé.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Nastaví klíč a pracovní pragmata surového připojení v DB isolate. |
| Vstupy | Database rawDb z NativeDatabase setup; zachycený keyHex z openeru. |
| Výstup | void po SQLCipher kontrole a třech pracovních pragma nastaveních. |
| Postup a větve | Provede key pragma, vyžádá neprázdnou cipher_version, přečte count ze sqlite_master a nastaví journal_mode=WAL, synchronous=NORMAL a cache_size=-8000. |
| Možné účinky při volání | Nastavuje připojení; WAL může vytvářet nebo používat sidecary a měnit provozní stav souborů. Diagnosticky loguje, neodesílá data na server. |
| Chyby a meze | Při chybě rediguje text do logu, připojí stack a rethrow. Samotná cipher_version nedokazuje dostupnost dřívějších dat; následující čtení schématu je jiný krok. Záporná cache_size znamená požadavek v KiB podle SQLite, nikoli počet zdravotních řádků. |
| Volající a souvislosti | NativeDatabase.createInBackground setup callback v openeru. |
| Čas a souběh | Synchronní SQL sekvence uvnitř DB isolate před Drift čtením verze schématu. Neobsahuje await ani vlastní opakovací smyčku. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `rawDb` | `sqlite.Database`; povinný poziční, typ odvozený | `Bez defaultu` | Nativní SQLite handle v DB isolate. Klíč se nastavuje před čtením schématu; ověří cipher_version. | Nevztahuje se |

[Konkrétní neprovedený příklad 54](../../technika/mistni-db-klic-a-obnova.md#localdb-example-54). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-04b70dbd8fbbd597"></a>

## `_configureSqlCipherForCurrentIsolate`

`SYMBOL-04b70dbd8fbbd597` · function · deklarace ř. 911, současný zdrojový rozsah 911–915.

```dart
void _configureSqlCipherForCurrentIsolate()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zvolí SQLCipher knihovnu pro sqlite3 resolver aktuálního isolate na Androidu. |
| Vstupy | Bez parametrů; Platform.isAndroid a openCipherOnAndroid z připnutého sqlcipher_flutter_libs0.6.8. |
| Výstup | void; na jiné platformě bez změny resolveru. |
| Postup a větve | Pouze při Androidu volá open.overrideFor(OperatingSystem.android, openCipherOnAndroid). |
| Možné účinky při volání | Mění resolver knihovny v daném isolate; samo ještě neotevírá DB soubor. |
| Chyby a meze | Neověřuje skutečný cipher_version ani přístupnost souboru. Resolver a workaround jsou knihovní kontrakty, nikoli důkaz konkrétního zařízení. |
| Volající a souvislosti | Opener v původním isolate i NativeDatabase.createInBackground isolateSetup. |
| Čas a souběh | Synchronní nastavení lokální isolate konfigurace; musí proběhnout před otevřením přes tento resolver. Nastavení původního isolate se nepovažuje za automatické nastavení jiného isolate. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 55](../../technika/mistni-db-klic-a-obnova.md#localdb-example-55). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-4ebcde2865a84612"></a>

## `_keyPragma`

`SYMBOL-4ebcde2865a84612` · function · deklarace ř. 917, současný zdrojový rozsah 917–917.

```dart
String _keyPragma(String keyHex)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví SQLCipher příkaz pro předání hexadecimálního klíče. |
| Vstupy | Povinný String keyHex; v produkčním toku přichází z validovaného storage klíče, helper sám formát nekontroluje. |
| Výstup | String SQL příkazu PRAGMA key s raw hex zápisem x'…'. Obsah je citlivý údaj, do příkladů patří jen syntetický placeholder. |
| Postup a větve | Interpoluje vstup do přesného řetězce příkazu; nevolá SQL. |
| Možné účinky při volání | Pouze vytvoří nový citlivý řetězec v paměti. Nesmaže dřívější kopii a nezapisuje log. |
| Chyby a meze | Libovolný nevalidovaný vstup by se vložil do SQL; vlastní ochranu zajišťuje očekávaný caller. Návrat sám neprokazuje nastavení klíče. |
| Volající a souvislosti | Worker setup, vytvoření nové šifrované DB a ověřovací helper. |
| Čas a souběh | Synchronní čisté sestavení bez await. Řetězec musí caller použít před příslušným čtením šifrované DB. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `keyHex` | `String`; povinný poziční | `Bez defaultu` | Hex text SQLCipher klíče; není vhodný do logu ani veřejného příkladu. Helper předpokládá validovaný výstup DbEncryptionService; ne všechny helpery znovu validují formát. | Nevztahuje se |

[Konkrétní neprovedený příklad 56](../../technika/mistni-db-klic-a-obnova.md#localdb-example-56). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-38d872bae49830a5"></a>

## `_requireSqlCipher`

`SYMBOL-38d872bae49830a5` · function · deklarace ř. 919, současný zdrojový rozsah 919–929.

```dart
String _requireSqlCipher(sqlite.Database database)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odmítne připojení, které nevrací použitelnou informaci SQLCipher. |
| Vstupy | Povinná sqlite.Database database, již otevřená; klíč jako parametr nepřijímá. |
| Výstup | String neprázdné cipher_version; jinak vyhodí StateError. |
| Postup a větve | Provede PRAGMA cipher_version, ověří neprázdný výsledek a první hodnotu, převede ji na String a trimuje; prázdnou verzi odmítne. |
| Možné účinky při volání | Provede synchronní metadata dotaz; sám nekontroluje integritu ani nespojuje soubor s původním klíčem. |
| Chyby a meze | SQL chyby propagují; platná verze knihovny není důkaz správnosti všech řádků nebo klíče konkrétního souboru. |
| Volající a souvislosti | Worker setup, export plaintext DB, vytváření nové DB, zkouška plaintextu a šifrovaný verifier. |
| Čas a souběh | Synchronní dotaz a kontroly bez retry. Volá se po otevření a podle větve po key pragma. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `database` | `sqlite.Database`; povinný poziční | `Bez defaultu` | Otevřené SQLite připojení pro konkrétní dotazy. Životnost otevírá a uzavírá vnější caller. | Nevztahuje se |

[Konkrétní neprovedený příklad 57](../../technika/mistni-db-klic-a-obnova.md#localdb-example-57). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-10e3bccbfab55a8c"></a>

## `_prepareEncryptedDatabase`

`SYMBOL-10e3bccbfab55a8c` · function · deklarace ř. 931, současný zdrojový rozsah 931–1017.

```dart
Future<void> _prepareEncryptedDatabase( File databaseFile, String keyHex, DbEncryptionService encryption, )
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rozhodne, zda použít čitelnou šifrovanou DB, převést plaintext, obnovit připravený soubor nebo založit nový. |
| Vstupy | Povinné poziční File databaseFile, String keyHex a DbEncryptionService encryption. Pracuje s databaseFile.sqlcipher-v1.tmp a databaseFile.plaintext-v1.bak. |
| Výstup | Future\<void> po přípravě hlavní cesty a označení migrace, nebo propagovaná chyba; výstup neříká, kolik starých řádků zůstalo. |
| Postup a větve | Nejdřív načte migrační značku jen pro diagnostiku. Chybí-li main, preferuje ověřený keyed temp, jinak vrátí zálohu do main. Čitelný šifrovaný main ponechá a uklidí temp/backup. Čitelný plaintext exportuje a vymění; výjimka exportu/výměny přejde na fresh recovery. Nečitelný nebo chybějící main rovněž jde do fresh recovery. |
| Možné účinky při volání | Může otevřít DB, exportovat data, mazat pomocné soubory, přejmenovat main/zálohu, odložit nečitelný obsah, změnit kurzory a zapsat migrační značku. |
| Chyby a meze | Značka true nepřeskakuje ověření souboru. Chyba čtení značky propaguje před přípravou; markMigrationComplete po úspěšné plaintext výměně je mimo catch exportu a nezpůsobí nový fresh fallback. Čerstvá DB neobsahuje obnovené staré neodeslané řádky. |
| Volající a souvislosti | Opener LazyDatabase před vytvořením background executor. |
| Čas a souběh | Větve čekají FS/storage kroky v určeném pořadí, ale synchronní sqlite ověření/export blokují tento isolate. Soubor, trezor a preferences netvoří společnou transakci a jiná instance nemá vlastní společný zámek. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `keyHex` | `String`; povinný poziční | `Bez defaultu` | Hex text SQLCipher klíče; není vhodný do logu ani veřejného příkladu. Helper předpokládá validovaný výstup DbEncryptionService; ne všechny helpery znovu validují formát. | Nevztahuje se |
| `databaseFile` | `File`; povinný poziční | `Bez defaultu` | Hlavní DB cesta; podle helperu také základ pracovních/sidecar názvů. Není kontrola vlastnictví pacienta nebo scope cesty uvnitř helperu. | Nevztahuje se |
| `encryption` | `DbEncryptionService`; povinný poziční | `Bez defaultu` | Služba migrační značky a kurzorů. Její selhání může přijít po již provedených souborových změnách. | Nevztahuje se |

[Konkrétní neprovedený příklad 58](../../technika/mistni-db-klic-a-obnova.md#localdb-example-58). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-ea6c38ece45ea188"></a>

## `_exportPlaintextDatabase`

`SYMBOL-ea6c38ece45ea188` · function · deklarace ř. 1019, současný zdrojový rozsah 1019–1068.

```dart
Future<void> _exportPlaintextDatabase({ required File sourceFile, required File encryptedFile, required String keyHex, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vyexportuje čitelnou nešifrovanou DB do nového souboru šifrovaného daným klíčem. |
| Vstupy | File sourceFile, File encryptedFile a String keyHex. encryptedFile je pracovní cíl, jeho předchozí obsah se nejdřív odstraňuje. |
| Výstup | Future\<void> po exportu a ověření integrity i počtů uživatelských tabulek. |
| Postup a větve | Smaže starý pracovní soubor, otevře zdroj, ověří SQLCipher a integritu, provede wal_checkpoint(TRUNCATE), zapamatuje počty a user_version, připojí šifrovaný cíl a zavolá sqlcipher_export. Přenese user_version, odpojí cíl, uzavře zdroj a ověří nový soubor proti počtům. |
| Možné účinky při volání | Čte zdrojové řádky, checkpoint může měnit zdroj/WAL, vytváří šifrovaný cíl a mění jeho schéma i data. Klíč se předává do SQL; není vypsán do dokumentace. |
| Chyby a meze | Výsledný status checkpointu se nevyhodnocuje. Shodné počty a integrity_check nejsou porovnání všech hodnot. V finally zkusí odpojit dosud attached cíl, chybu detach jen loguje, dispose nebo jiné SQL/FS chyby mohou propagovat a neúplný cíl může zůstat. |
| Volající a souvislosti | _prepareEncryptedDatabase pouze pro čitelnou plaintext větev. |
| Čas a souběh | FS smazání je awaitované; otevření, SQL export a závěrečné ověření jsou synchronní mezi await kroky. Současné jiné připojení či proces není touto metodou vlastní globální uzávěrou vyloučen. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `keyHex` | `String`; povinný pojmenovaný | `Bez defaultu` | Hex text SQLCipher klíče; není vhodný do logu ani veřejného příkladu. Helper předpokládá validovaný výstup DbEncryptionService; ne všechny helpery znovu validují formát. | Nevztahuje se |
| `encryptedFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Pracovní šifrovaný cíl exportu nebo přesunu. Existující cíl může být odstraněn v přípravě; žádná obecná ochrana uživatelské cesty. | Nevztahuje se |
| `sourceFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Předpokládaný čitelný plaintext zdroj. Před exportem se ověřuje integrita; proběhne checkpoint. | Nevztahuje se |

[Konkrétní neprovedený příklad 59](../../technika/mistni-db-klic-a-obnova.md#localdb-example-59). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-586781636f647a7a"></a>

## `_replaceWithEncryptedFile`

`SYMBOL-586781636f647a7a` · function · deklarace ř. 1070, současný zdrojový rozsah 1070–1090.

```dart
Future<void> _replaceWithEncryptedFile({ required File databaseFile, required File encryptedFile, required File backupFile, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přesune vyexportovaný šifrovaný soubor na hlavní cestu s pokusem vrátit zdroj při selhání druhého přejmenování. |
| Vstupy | File databaseFile, File encryptedFile a File backupFile. |
| Výstup | Future\<void> po výměně a odstranění zálohy; při chybě může vrátit výjimku i po částečném přesunu. |
| Postup a větve | Smaže starou zálohu a hlavní sidecary, přejmenuje main na backup a poté temp na main. Selže-li druhý rename a main chybí, zkusí backup přejmenovat zpět a rethrow. Po úspěchu smaže backup. |
| Možné účinky při volání | Mění názvy a existenci souborů. Před druhým rename už jsou sidecary odstraněny a zdroj přejmenován. |
| Chyby a meze | Nejde o atomickou výměnu všech souborů. Chyba obnovovacího rename může překrýt původní chybu; pozdější smazání backup může selhat po již úspěšné výměně. |
| Volající a souvislosti | _prepareEncryptedDatabase po úspěšném plaintext exportu. |
| Čas a souběh | Všechny dílčí FS kroky jsou awaitovány sériově. Try pokrývá jen přesun encryptedFile, nikoli dřívější mazání nebo první rename; není společná rollback transakce s úložištěm klíče. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `databaseFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Hlavní DB cesta; podle helperu také základ pracovních/sidecar názvů. Není kontrola vlastnictví pacienta nebo scope cesty uvnitř helperu. | Nevztahuje se |
| `encryptedFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Pracovní šifrovaný cíl exportu nebo přesunu. Existující cíl může být odstraněn v přípravě; žádná obecná ochrana uživatelské cesty. | Nevztahuje se |
| `backupFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Dočasná záloha původní main cesty. Metoda může dřívější zálohu odstranit; není to trvalý uživatelský archiv. | Nevztahuje se |

[Konkrétní neprovedený příklad 60](../../technika/mistni-db-klic-a-obnova.md#localdb-example-60). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-981263dd65223813"></a>

## `_recoverWithFreshDatabase`

`SYMBOL-981263dd65223813` · function · deklarace ř. 1092, současný zdrojový rozsah 1092–1130.

```dart
Future<void> _recoverWithFreshDatabase({ required File databaseFile, required File tempFile, required File backupFile, required String keyHex, required DbEncryptionService encryption, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Založí místo nepoužitelné DB novou prázdnou šifrovanou DB a připraví budoucí plný pull. |
| Vstupy | Povinné pojmenované File databaseFile, File tempFile, File backupFile, String keyHex a DbEncryptionService encryption. |
| Výstup | Future\<void> po přesunu nového souboru, ověření a označení migrace. Nevrací obnovené staré záznamy. |
| Postup a větve | Nejdřív awaituje vymazání sync kurzorů, smaže temp a vytvoří v něm fresh SQLCipher soubor. Existující main odloží nebo při naplněném limitu odstraní pomocí _odlozNecitelnouDb, smaže backup, přejmenuje temp na main, ověří jej a zapíše migrační značku. |
| Možné účinky při volání | Maže kurzory, pracovní/záložní soubory a případně dosavadní main, vytváří a přesouvá nový DB soubor, zapisuje diagnostiku a značku. Staré řádky do nového souboru nekopíruje. |
| Chyby a meze | Vymazání kurzorů není provedený pull ani záruka jeho úspěchu. Selhání pozdějšího kroku nevrací už smazané kurzory, backup ani všechny předchozí FS změny. Při limitu karantén se původní main neuchová. |
| Volající a souvislosti | _prepareEncryptedDatabase pro chybějící/nečitelný main a po selhání plaintext exportu či výměny. |
| Čas a souběh | Kurzory se odstraní před přípravou temp; poté následují jednotlivé await a synchronní ověřovací kroky. Návrat nepotvrzuje hotové aplikační schéma: createAll/migrace provede teprve později Drift. Všechny účinky nemají společnou transakci. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `keyHex` | `String`; povinný pojmenovaný | `Bez defaultu` | Hex text SQLCipher klíče; není vhodný do logu ani veřejného příkladu. Helper předpokládá validovaný výstup DbEncryptionService; ne všechny helpery znovu validují formát. | Nevztahuje se |
| `databaseFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Hlavní DB cesta; podle helperu také základ pracovních/sidecar názvů. Není kontrola vlastnictví pacienta nebo scope cesty uvnitř helperu. | Nevztahuje se |
| `encryption` | `DbEncryptionService`; povinný pojmenovaný | `Bez defaultu` | Služba migrační značky a kurzorů. Její selhání může přijít po již provedených souborových změnách. | Nevztahuje se |
| `backupFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Dočasná záloha původní main cesty. Metoda může dřívější zálohu odstranit; není to trvalý uživatelský archiv. | Nevztahuje se |
| `tempFile` | `File`; povinný pojmenovaný | `Bez defaultu` | Pracovní cesta nové prázdné šifrované DB. Před vytvořením se starý temp odstraní. | Nevztahuje se |

[Konkrétní neprovedený příklad 61](../../technika/mistni-db-klic-a-obnova.md#localdb-example-61). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-b0d34b56e637b6a3"></a>

## `_createFreshEncryptedDatabase`

`SYMBOL-b0d34b56e637b6a3` · function · deklarace ř. 1132, současný zdrojový rozsah 1132–1148.

```dart
void _createFreshEncryptedDatabase(File file, String keyHex)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří a ověří základní šifrovaný soubor pro fresh recovery. |
| Vstupy | Povinné File file a String keyHex; očekává pracovní cestu připravenou callerem. |
| Výstup | void po vytvoření testovací tabulky, jejím odstranění, uzavření a ověření souboru. |
| Postup a větve | Otevře sqlite3 soubor, nastaví key pragma, ověří cipher_version, vytvoří a dropne probe tabulku, v finally dispose a poté zavolá _verifyEncryptedDatabase. |
| Možné účinky při volání | Může vytvořit soubor a krátkodobě měnit jeho schéma; neplní zdravotní tabulky ani nekontaktuje server. |
| Chyby a meze | Nevytváří aplikační tabulky; deklarované Drift tabulky a samostatnou karanténu cílového schématu vytváří až následující migrace. SQL/otevírací/dispose chyby propagují a neúplný soubor může zůstat. |
| Volající a souvislosti | _recoverWithFreshDatabase pro pracovní temp soubor. |
| Čas a souběh | Celá metoda je synchronní. Probe CREATE/DROP není důkazem dokončení pozdější Drift migrace nebo síťové obnovy. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `keyHex` | `String`; povinný poziční | `Bez defaultu` | Hex text SQLCipher klíče; není vhodný do logu ani veřejného příkladu. Helper předpokládá validovaný výstup DbEncryptionService; ne všechny helpery znovu validují formát. | Nevztahuje se |
| `file` | `File`; povinný poziční | `Bez defaultu` | Soubor otevření, ověření nebo jednotlivého odstranění. Existence a dostupnost mohou mezi dílčími FS operacemi změnit stav. | Nevztahuje se |

[Konkrétní neprovedený příklad 62](../../technika/mistni-db-klic-a-obnova.md#localdb-example-62). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-8808a35ead7b4135"></a>

## `_canOpenEncrypted`

`SYMBOL-8808a35ead7b4135` · function · deklarace ř. 1150, současný zdrojový rozsah 1150–1167.

```dart
bool _canOpenEncrypted( File file, String keyHex, { required bool logFailure, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Převede výsledek šifrovaného ověření na bool. |
| Vstupy | File file, String keyHex a povinný pojmenovaný bool logFailure. |
| Výstup | bool true po úspěšném verifieru, false při zachycené výjimce. |
| Postup a větve | V try zavolá _verifyEncryptedDatabase; při chybě podle logFailure vypíše redigovanou diagnostiku a vrátí false. |
| Možné účinky při volání | Verifier může otevřít soubor v knihovním default readWriteCreate režimu; nejde o helper s read-only flagem. Při zvolené volbě navíc loguje. |
| Chyby a meze | false nerozlišuje špatný klíč, poškození, nepřítomnost SQLCipher nebo I/O problém. Pravdivý návrat nedokazuje shodu s libovolným dřívějším obsahem. |
| Volající a souvislosti | _prepareEncryptedDatabase při zkoušce pracovního a hlavního souboru. |
| Čas a souběh | Synchronní otevření/SQL/dispose; žádný await nebo retry. Catch nemění společně již provedené vnější FS operace. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `keyHex` | `String`; povinný poziční | `Bez defaultu` | Hex text SQLCipher klíče; není vhodný do logu ani veřejného příkladu. Helper předpokládá validovaný výstup DbEncryptionService; ne všechny helpery znovu validují formát. | Nevztahuje se |
| `file` | `File`; povinný poziční | `Bez defaultu` | Soubor otevření, ověření nebo jednotlivého odstranění. Existence a dostupnost mohou mezi dílčími FS operacemi změnit stav. | Nevztahuje se |
| `logFailure` | `bool`; povinný pojmenovaný | `Bez defaultu` | Zda při neúspěšném ověření logovat redigovanou chybu. Neovlivňuje samotnou bool interpretaci chyby. | Nevztahuje se |

[Konkrétní neprovedený příklad 63](../../technika/mistni-db-klic-a-obnova.md#localdb-example-63). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-d669f8155815965c"></a>

## `_canOpenPlaintext`

`SYMBOL-d669f8155815965c` · function · deklarace ř. 1169, současný zdrojový rozsah 1169–1183.

```dart
bool _canOpenPlaintext(File file)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zjistí, zda lze soubor bez key pragma číst jako použitelný plaintext SQLite. |
| Vstupy | Povinný File file; žádný klíč. |
| Výstup | bool true při SQLCipher dostupnosti, čtení sqlite_master a úspěšné integritě; false při zachycené chybě try těla. |
| Postup a větve | Otevře soubor bez klíče, vyžádá cipher_version, přečte schéma a ověří integritu; chybu zaloguje a vrátí false, v finally uzavírá handle. |
| Možné účinky při volání | Otevírá soubor knihovním readWriteCreate defaultem a loguje. Sám jej neexportuje ani nezašifruje. |
| Chyby a meze | False slučuje více příčin. Default open může při souborovém závodu vytvořit nový soubor; dispose ve finally může vyhodit výjimku i po zamýšleném bool návratu. |
| Volající a souvislosti | _prepareEncryptedDatabase až po neúspěšném keyed otevření existujícího main. |
| Čas a souběh | Synchronní dotazy a dispose v finally; bez retry nebo společného zámku vůči jinému přístupu. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `file` | `File`; povinný poziční | `Bez defaultu` | Soubor otevření, ověření nebo jednotlivého odstranění. Existence a dostupnost mohou mezi dílčími FS operacemi změnit stav. | Nevztahuje se |

[Konkrétní neprovedený příklad 64](../../technika/mistni-db-klic-a-obnova.md#localdb-example-64). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-7d4a20bc73819666"></a>

## `_verifyEncryptedDatabase`

`SYMBOL-7d4a20bc73819666` · function · deklarace ř. 1185, současný zdrojový rozsah 1185–1210.

```dart
void _verifyEncryptedDatabase( File file, String keyHex, { Map<String, int>? expectedTableCounts, })
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Ověří čitelnost, integritu a volitelně počty tabulek šifrovaného souboru. |
| Vstupy | File file, String keyHex a nepovinná pojmenovaná Map<String,int>? expectedTableCounts s default null. |
| Výstup | void při úspěchu; při nesouladu nebo SQL chybě vyhodí výjimku. |
| Postup a větve | Otevře soubor, nastaví klíč, zkontroluje cipher_version a čtení sqlite_master, provede integrity_check. Je-li předána mapa, načte skutečné počty a vyžaduje _sameCounts; v finally dispose. |
| Možné účinky při volání | Otevírá SQLite s knihovním readWriteCreate defaultem, čte schéma/řádky a uzavírá handle. Sám neprovádí export, mazání ani obnovu. |
| Chyby a meze | Shoda počtů neověřuje každou hodnotu řádků, identitu pacienta ani úplnost neodeslaných dat. Mapa null kontrolu počtů vypíná. Chyba dispose může propagovat. |
| Volající a souvislosti | _canOpenEncrypted, _exportPlaintextDatabase po exportu, _createFreshEncryptedDatabase a _recoverWithFreshDatabase. |
| Čas a souběh | Synchronní sekvence nad jedním handlem; expectedTableCounts vzniká dříve v jiném kroku, takže celé srovnání není uzavřením všech souběžných writerů. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `keyHex` | `String`; povinný poziční | `Bez defaultu` | Hex text SQLCipher klíče; není vhodný do logu ani veřejného příkladu. Helper předpokládá validovaný výstup DbEncryptionService; ne všechny helpery znovu validují formát. | Nevztahuje se |
| `file` | `File`; povinný poziční | `Bez defaultu` | Soubor otevření, ověření nebo jednotlivého odstranění. Existence a dostupnost mohou mezi dílčími FS operacemi změnit stav. | Nevztahuje se |
| `expectedTableCounts` | `Map<String, int>?`; nepovinný pojmenovaný | `null` | Očekávaná jména tabulek a počty exportovaného zdroje. Null kontrolu počtů vypne; shoda nezaručuje shodné hodnoty řádků. | rows_per_table |

[Konkrétní neprovedený příklad 65](../../technika/mistni-db-klic-a-obnova.md#localdb-example-65). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-083bbe5aae83527d"></a>

## `_requireIntegrity`

`SYMBOL-083bbe5aae83527d` · function · deklarace ř. 1212, současný zdrojový rozsah 1212–1220.

```dart
void _requireIntegrity(sqlite.Database database)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odmítne soubor, jehož integrity_check nevrátí očekávané první potvrzení. |
| Vstupy | Povinná sqlite.Database database. |
| Výstup | void po prvním výsledku "ok" při převodu na malá písmena; jinak StateError. |
| Postup a větve | Provede PRAGMA integrity_check, vezme první hodnotu prvního řádku a porovná její lowercase řetězec s ok. Prázdný výsledek odmítne; text netrimuje. |
| Možné účinky při volání | Provádí synchronní kontrolní čtení DB, nevytváří zálohu a nic neopravuje. |
| Chyby a meze | Neprochází všechny výsledné řádky kvůli vlastní agregaci. " ok " podmínkou neprojde; SQL chyby propagují. Není to šifra, synchronizace ani porovnání se serverem. |
| Volající a souvislosti | _exportPlaintextDatabase, _canOpenPlaintext a _verifyEncryptedDatabase. |
| Čas a souběh | Synchronní operace bez timeoutu nebo retry, její dobu určuje kontrolovaná DB a SQLite. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `database` | `sqlite.Database`; povinný poziční | `Bez defaultu` | Otevřené SQLite připojení pro konkrétní dotazy. Životnost otevírá a uzavírá vnější caller. | Nevztahuje se |

[Konkrétní neprovedený příklad 66](../../technika/mistni-db-klic-a-obnova.md#localdb-example-66). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-0845519ff652cb4e"></a>

## `_readUserTableCounts`

`SYMBOL-0845519ff652cb4e` · function · deklarace ř. 1222, současný zdrojový rozsah 1222–1236.

```dart
Map<String, int> _readUserTableCounts(sqlite.Database database)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví mapu počtů řádků uživatelských tabulek pro následné porovnání exportu. |
| Vstupy | Povinná sqlite.Database database. |
| Výstup | Map<String,int> název vybrané tabulky → COUNT(*). Výběr používá SQL name NOT LIKE 'sqlite_%'; podtržítko je zde jednoznakový wildcard, ne doslovně escapované podtržítko. |
| Postup a větve | Načte jména z sqlite_master pro type=table mimo sqlite_% v pořadí jména. Null/prázdné přeskočí, identifikátor escapuje zdvojením uvozovek a pro každou tabulku přečte count jako num.toInt(). |
| Možné účinky při volání | Provádí schématový a více řádkových dotazů; neukládá samotné zdravotní hodnoty do návratové mapy a nemění tabulky. |
| Chyby a meze | Chybný typ výsledku nebo SQL chyba propaguje. Počty neodhalí změnu hodnot při zachování velikosti; pohledy se nezahrnují. Vzor sqlite_% vynechá i jméno jako sqlitexdata, protože _ odpovídá jednomu znaku; nelze tedy zaručit výběr každé neinterní tabulky podle doslovného prefixu. |
| Volající a souvislosti | _exportPlaintextDatabase před exportem a _verifyEncryptedDatabase při očekávaných počtech. |
| Čas a souběh | Synchronní postupný loop, jedna tabulka po druhé. Samotný helper nevytváří nový transakční snapshot všech tabulek. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `database` | `sqlite.Database`; povinný poziční | `Bez defaultu` | Otevřené SQLite připojení pro konkrétní dotazy. Životnost otevírá a uzavírá vnější caller. | Nevztahuje se |

[Konkrétní neprovedený příklad 67](../../technika/mistni-db-klic-a-obnova.md#localdb-example-67). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-60128dce44b2795d"></a>

## `_readIntPragma`

`SYMBOL-60128dce44b2795d` · function · deklarace ř. 1238, současný zdrojový rozsah 1238–1242.

```dart
int _readIntPragma(sqlite.Database database, String pragma)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přečte celočíselnou hodnotu z daného pragma. |
| Vstupy | Povinná sqlite.Database database a String pragma; současný caller předává user_version. |
| Výstup | int z první hodnoty pomocí num.toInt(), nebo 0 pro prázdné řádky/hodnoty podle větve. |
| Postup a větve | Provede db.select s interpolovaným PRAGMA, vezme první buňku a převede číselný výsledek. |
| Možné účinky při volání | Provede SQL dotaz. Sám nezapisuje user_version ani nevaliduje název pragma allowlistem. |
| Chyby a meze | Nevhodný nenumerický typ může selhat při castu; prázdný výsledek jako 0 je odlišný od potvrzené verze schématu konkrétního souboru. |
| Volající a souvislosti | _exportPlaintextDatabase pro přenos původního user_version do šifrované kopie. |
| Čas a souběh | Synchronní čtení bez retry. Výsledek je hodnota v okamžiku tohoto dotazu, nikoli průběžně sledovaný stav. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `database` | `sqlite.Database`; povinný poziční | `Bez defaultu` | Otevřené SQLite připojení pro konkrétní dotazy. Životnost otevírá a uzavírá vnější caller. | Nevztahuje se |
| `pragma` | `String`; povinný poziční | `Bez defaultu` | Jméno pragma interpolované do SQL; současný caller používá user_version. Bez obecného allowlistu; návrat předpokládá num nebo prázdný výsledek. | Nevztahuje se |

[Konkrétní neprovedený příklad 68](../../technika/mistni-db-klic-a-obnova.md#localdb-example-68). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-a524814324478cf3"></a>

## `_sameCounts`

`SYMBOL-a524814324478cf3` · function · deklarace ř. 1244, současný zdrojový rozsah 1244–1250.

```dart
bool _sameCounts(Map<String, int> expected, Map<String, int> actual)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Porovná úplnou sadu jmen a počtů ve dvou mapách. |
| Vstupy | Dvě povinné Map<String,int> expected a actual. |
| Výstup | bool: stejná délka a každá očekávaná hodnota shodná pro stejný klíč. |
| Postup a větve | Při různé délce vrátí false, jinak projde expected.entries a hledá jakýkoli nesoulad actual[entry.key]; po průchodu vrátí true. |
| Možné účinky při volání | Žádné I/O ani změna map; pouze čte předané struktury. |
| Chyby a meze | Neověří identické řádky nebo schéma. Obě prázdné mapy se rovnají. Klíč navíc a klíč chybějící nemohou projít jen díky stejné celkové sumě. |
| Volající a souvislosti | _verifyEncryptedDatabase, jen pokud caller předal expectedTableCounts. |
| Čas a souběh | Synchronní loop bez await. Neuchovává kopii map pro pozdější změny. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `expected` | `Map<String, int>`; povinný poziční | `Bez defaultu` | Očekávané počty zdroje. Kontroluje délku a každou hodnotu pro shodné jméno. | rows_per_table |
| `actual` | `Map<String, int>`; povinný poziční | `Bez defaultu` | Skutečné počty nového souboru. Kontroluje délku a každou hodnotu pro shodné jméno. | rows_per_table |

[Konkrétní neprovedený příklad 69](../../technika/mistni-db-klic-a-obnova.md#localdb-example-69). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-acb004b5605960e8"></a>

## `_escapeSqlString`

`SYMBOL-acb004b5605960e8` · function · deklarace ř. 1252, současný zdrojový rozsah 1252–1252.

```dart
String _escapeSqlString(String value)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Escapuje apostrofy v SQL textovém literálu cesty. |
| Vstupy | Povinný String value. |
| Výstup | String, v němž každý apostrof nahradí dvojicí apostrofů. |
| Postup a větve | Použije replaceAll pro jediný znak. Nepřidává vnější apostrofy ani neescapuje SQL identifikátor. |
| Možné účinky při volání | Pouze vytváří řetězec; žádné souborové nebo SQL I/O. |
| Chyby a meze | Není obecnou parametrizací SQL a neřeší shell nebo URL escaping. Správné uvozování celé hodnoty přidává caller. |
| Volající a souvislosti | _exportPlaintextDatabase při ATTACH cílové souborové cesty. |
| Čas a souběh | Synchronní čistý převod. Prázdný vstup vrátí prázdný text. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `value` | `String`; povinný poziční | `Bez defaultu` | Text cesty pro SQL literál. Zdvojuje pouze apostrof, vnější uvozování přidá caller. | Nevztahuje se |

[Konkrétní neprovedený příklad 70](../../technika/mistni-db-klic-a-obnova.md#localdb-example-70). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-e1f52cfda68622df"></a>

## `_redactDbError`

`SYMBOL-e1f52cfda68622df` · function · deklarace ř. 1254, současný zdrojový rozsah 1254–1257.

```dart
String _redactDbError(Object error)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zkrátí riziko vypsání celého hexadecimálního klíče v textu DB chyby. |
| Vstupy | Povinný Object error, převedený toString(). |
| Výstup | String, kde každou shodu 64 hex znaků bez ohledu na case nahradí [REDACTED]. |
| Postup a větve | Použije replaceAll nad regulárním výrazem délky 64; nevyžaduje hranice slova. |
| Možné účinky při volání | Vytváří redigovanou textovou kopii. Sama nic neloguje a nemaže původní Object ani jiné paměťové kopie. |
| Chyby a meze | Neodstraňuje všechny možné osobní údaje, cesty, kratší tokeny nebo stack. Delší hex posloupnost může být redigována jen po shodných úsecích. toString může mít vlastní chování předaného objektu. |
| Volající a souvislosti | Opener catch, worker setup a přípravné/ověřovací DB chybové logy. |
| Čas a souběh | Synchronní převod bez await; nejde o systémovou sanitizaci všech logů ani dodatečné smazání již vypsaných hodnot. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `error` | `Object`; povinný poziční | `Bez defaultu` | Chybový objekt pro omezenou redakci textu. Pouze regex 64 hex znaků; není univerzální odosobnění. | Nevztahuje se |

[Konkrétní neprovedený příklad 71](../../technika/mistni-db-klic-a-obnova.md#localdb-example-71). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-bb7ef2a65cc1e61a"></a>

## `_odlozNecitelnouDb`

`SYMBOL-bb7ef2a65cc1e61a` · function · deklarace ř. 1285, současný zdrojový rozsah 1267–1321.

```dart
Future<void> _odlozNecitelnouDb(File databaseFile)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odloží aktuální nečitelný DB soubor, pokud není dosažen početní limit karantén. |
| Vstupy | Povinný File databaseFile; čas DateTime.now().millisecondsSinceEpoch, vlastní limit tři main archivy a standardní sidecary. |
| Výstup | Future\<void> po přejmenování a best-effort stopě, nebo po odstranění current main při naplněném limitu. |
| Postup a větve | Sestaví cestu .necitelna-<čas>.bak. Je-li _pocetKaranten>=3, smaže aktuální sidecary a main a vrátí se. Jinak přejmenuje existující wal/shm/journal na cílové přípony, pak main, a zkusí uložit poslední cestu a čas do preferences. |
| Možné účinky při volání | Přejmenovává nebo skutečně maže soubory. Přepisuje diagnostické preference, pokud se podaří, a loguje. Při limitu současný nečitelný main neuchová. |
| Chyby a meze | Limitní větev nečeká 30 dnů a nezkoumá prázdnost starého obsahu. Přejmenování skupiny není atomické; selhání pozdějšího rename nevrací dřívější. Chyby diagnostických prefs potlačí a bool zápisů nevyhodnotí; stejné timestampy mohou mít stejný cíl. |
| Volající a souvislosti | _recoverWithFreshDatabase pouze pokud main právě existuje. |
| Čas a souběh | Počet se čte před změnou, pak awaituje jednotlivé sidecary před main. Není společný lock mezi dvěma recovery ani mezi kontrolou limitu a rename. Popisuje podmíněnou větev zdroje, nikoli pozorovanou ztrátu dat na telefonu. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `databaseFile` | `File`; povinný poziční | `Bez defaultu` | Hlavní DB cesta; podle helperu také základ pracovních/sidecar názvů. Není kontrola vlastnictví pacienta nebo scope cesty uvnitř helperu. | Nevztahuje se |

[Konkrétní neprovedený příklad 72](../../technika/mistni-db-klic-a-obnova.md#localdb-example-72). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-ff4f75ae5e80dd0a"></a>

## `_pocetKaranten`

`SYMBOL-ff4f75ae5e80dd0a` · function · deklarace ř. 1323, současný zdrojový rozsah 1323–1337.

```dart
Future<int> _pocetKaranten(File databaseFile)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spočítá hlavní archivní soubory karantény v adresáři databáze. |
| Vstupy | Povinný File databaseFile určuje parent adresář; regex konce .necitelna-číslice.bak bez omezení na přesný základ main jména. |
| Výstup | Future\<int> počtu odpovídajících File položek; při zachycené chybě 0. |
| Postup a větve | Projde parent.list a u souborů počítá regexovou shodu hlavní přípony; sidecary s další příponou nepočítá. |
| Možné účinky při volání | Čte metadata adresáře a případně loguje chybu, obsah DB ani klíč neotevírá. |
| Chyby a meze | Nula může znamenat selhání výpisu, nikoli potvrzenou absenci. Osiřelé sidecary se do tohoto limitu nezapočítají; jiné základní jméno se stejnou příponou ano. |
| Volající a souvislosti | _odlozNecitelnouDb pro rozhodnutí o limitu tří. |
| Čas a souběh | Asynchronní stream výpisu; count není zámek ani trvale platný snapshot pro následný přesun. Chyba výpisu vrátí fallback 0. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `databaseFile` | `File`; povinný poziční | `Bez defaultu` | Hlavní DB cesta; podle helperu také základ pracovních/sidecar názvů. Není kontrola vlastnictví pacienta nebo scope cesty uvnitř helperu. | Nevztahuje se |

[Konkrétní neprovedený příklad 73](../../technika/mistni-db-klic-a-obnova.md#localdb-example-73). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-1f056235efb798c1"></a>

## `_deleteSidecars`

`SYMBOL-1f056235efb798c1` · function · deklarace ř. 1339, současný zdrojový rozsah 1339–1346.

```dart
Future<void> _deleteSidecars(File databaseFile)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odstraní tři standardní vedlejší soubory konkrétní DB cesty. |
| Vstupy | Povinný File databaseFile. Důvod logu pro každý sidecar sestavuje uvnitř jako SQLite sidecar a konkrétní příponu; reason není parametrem této funkce. |
| Výstup | Future\<void> po zpracování -wal, -shm a -journal. |
| Postup a větve | Pro každou příponu -wal, -shm a -journal vytvoří File a awaituje _deleteIfExists s reason sestaveným pro tuto příponu. |
| Možné účinky při volání | Může mazat sidecary; hlavní soubor nemaže a neprovádí checkpoint ani čtení obsahu. |
| Chyby a meze | První propagovaná FS chyba zabrání zpracování zbývajících přípon. Smazání sidecaru není fyzický bezpečný přepis dat. |
| Volající a souvislosti | _replaceWithEncryptedFile a limitní větev _odlozNecitelnouDb. |
| Čas a souběh | Sériová await sekvence. Není transakcí celé skupiny a mezi exists/delete může soubor změnit jiné připojení. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `databaseFile` | `File`; povinný poziční | `Bez defaultu` | Hlavní DB cesta; podle helperu také základ pracovních/sidecar názvů. Není kontrola vlastnictví pacienta nebo scope cesty uvnitř helperu. | Nevztahuje se |

[Konkrétní neprovedený příklad 74](../../technika/mistni-db-klic-a-obnova.md#localdb-example-74). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-f898677e336aaa0d"></a>

## `_deleteIfExists`

`SYMBOL-f898677e336aaa0d` · function · deklarace ř. 1348, současný zdrojový rozsah 1348–1353.

```dart
Future<void> _deleteIfExists(File file, {required String reason})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odstraní jednotlivý soubor pouze pokud kontrola existence vyjde kladně. |
| Vstupy | Povinný File file a pojmenovaný String reason pro diagnostický log. |
| Výstup | Future\<void>; při nepřítomnosti bez operace, při úspěšném delete po logu. |
| Postup a větve | Awaituje file.exists, při true awaituje file.delete a vypíše důvod. |
| Možné účinky při volání | Může odebrat adresářový záznam souboru a zalogovat předaný důvod. Tento helper do cleanup logu nepřidává file.path; jiné DB logy mají vlastní obsah. Sám neověřuje stáří nebo oprávnění uživatelského požadavku. |
| Chyby a meze | Nemá lokální catch; soubor může zmizet mezi exists a delete a vzniklá chyba se propaguje. Neprokazuje fyzický přepis ani odstranění záložních kopií. |
| Volající a souvislosti | _prepareEncryptedDatabase, _exportPlaintextDatabase, _replaceWithEncryptedFile, _recoverWithFreshDatabase a _deleteSidecars. |
| Čas a souběh | Dva samostatně awaitované FS kroky s možným mezikrokem jiného účastníka. Opakované volání při skutečné nepřítomnosti neprovádí delete, ale obecně není zámkem vůči souběžnému vytvoření souboru. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `file` | `File`; povinný poziční | `Bez defaultu` | Soubor otevření, ověření nebo jednotlivého odstranění. Existence a dostupnost mohou mezi dílčími FS operacemi změnit stav. | Nevztahuje se |
| `reason` | `String`; povinný pojmenovaný | `Bez defaultu` | Důvod vypsaný po úspěšném odstranění souboru. Žádná autorizační nebo časová kontrola podle tohoto textu. | Nevztahuje se |

[Konkrétní neprovedený příklad 75](../../technika/mistni-db-klic-a-obnova.md#localdb-example-75). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

## Pole, konstanty a hodnoty výčtu

Tyto položky se **nepočítají jako další funkce**. U každé je rozlišená hodnota od jejího pozdějšího použití. Typy a defaulty pocházejí z deklarace; knihovní operace mají vlastní hranice vysvětlené v technickém toku.

### `_maxKaranten`

Ř. 774 · typ `int` · hodnota/definice `3`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Počet hlavních archivů, při němž se aktuální nečitelný soubor už neodkládá. |
| Vstupy | int; 3 |
| Výstup | Čtení pole poskytuje hodnotu typu int: 3. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Počet hlavních archivů, při němž se aktuální nečitelný soubor už neodkládá. |
| Možné účinky při volání | Konstanta nemá I/O; její větev ale odstraní current main a sidecary. |
| Chyby a meze | Nejde o 30denní retenci ani kontrolu prázdné DB; count nepočítá osiřelé sidecary. |
| Volající a souvislosti | _odlozNecitelnouDb po _pocetKaranten. |
| Čas a souběh | Počet se změnou netvoří atomickou operaci a může zastarat. |

[Pole Server](server-pole.md) používá souhrnný počet neodeslaných před přepnutím; [konfigurace](server-config.md) vymezuje identitu origin + účet.

## Neodeslané položky a samostatná karanténa

Karanténa zde znamená řádky v oddělené SQL tabulce, nikoli odložené nečitelné soubory `KarantenaDb`. [Technický průchod a příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena).

<a id="symbol-af7c48ca5b3a3272"></a>

## `AppDatabase.pocetNeodeslanych`

`SYMBOL-af7c48ca5b3a3272` · method · zdroj `mobile/lib/data/local/app_database.dart:399`.

```dart
Future<PocetNeodeslanych> pocetNeodeslanych({SharedPreferences? prefs, Directory? syaiSlozka})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Získá souhrn místních položek, které se musí vyřešit před změnou účtu či serveru, a odděleně diagnostiku. |
| Vstupy a jednotky | Nepovinné prefs nahrazuje SharedPreferences.getInstance(); syaiSlozka nahrazuje adresář Syai. Další vstupy jsou aktuální SQL tabulky, obě preference front fotografií a souborová fronta Syai. Metoda nevkládá filtr uživatele: spoléhá na izolaci místní databáze v účtovém toku. Dále marker sensor_sessions_unsent_v1 a seznam sensor_sessions_v1. |
| Výsledek | Future&lt;PocetNeodeslanych&gt;: sedm zdravotních počtů podle druhu, celá sync_queue podle entity_type, fotky, telemetrie a Syai. Jde o počty položek/operací, nikoli počet různých pacientských událostí; tabulka a fronta mohou reprezentovat související změnu dvakrát. Navíc senzory0/1 jako změna seznamu nepotvrzená serverem, ne počet sezení. |
| Postup a větve | Pro každou ze sedmi položek tabulkyDruhu postupně SELECT COUNT(*) WHERE sync_status IN ('pending','pending_update','deleted'). Poté seskupí všechny řádky sync_queue podle entity_type bez filtru stavu; null typ pojmenuje '?'. Stejným stavovým filtrem zvlášť spočte app_event_logs. Fotky čte přes fotkyZPrefs; jakákoli výjimka této části nastaví fotky=1. Syai používá počet hodnot za větším z DB a serverového kurzoru; záporný výsledek převádí na1 a vnější chybu také na1. Pouze MissingPluginException/FlutterError při získání nepředaného adresáře ponechají adresář null a tuto větev na0. Nakonec sestaví model; samo Syai nepřenáší. N4 větev samostatně čte senzoryZPrefs; chyba získání/čtení prefs dává1. Předaná prefs se v této metodě výslovně nereloadují. |
| Možné účinky při volání | SELECTy, čtení preferencí a souborové fronty; bez mazání či přesunu. Pořízení instance preferencí/určení adresáře deleguje službám. |
| Chyby a meze | SQL a typové chyby před větvemi fotek/Syai propagují. Nenulová pojistka1 znamená nejistotu, nikoli prokázanou jednu fotografii či jednu hodnotu. Výjimka při získání prefs může být v každé větvi samostatná. Metoda nemá vlastní timeout, společnou transakci ani kontrolu změny účtu. |
| Volající a souvislosti | ServerPole, registrace/přihlášení, AuthRepository, potvrzení odhlášení, dialogy neodeslaných dat; sber/přenos v neodeslane_prenos.dart a zahodNeodeslane. Závisí na tabulkyDruhu, fotkyZPrefs a SyaiNastaveni.pocetNeodeslanychZFronty. N4 senzoryZPrefs pouze čte marker a seznam; obsah senzorů se tím neexportuje. |
| Čas a souběh | Asynchronní postupné dotazy bez konzistentního společného snapshotu. Mezitím se data mohou změnit; návrat není trvalé povolení přepnutí. Volající před ničivou akcí počty znovu kontrolují podle svého toku. |

**Příklad/kontrola (NOT_EXECUTED):** Zdravotní tabulky, fronta, fotky i Syai jsou prázdné; marker existuje a seznam má tři senzorová sezení. Očekávání: senzory=1 a blokujici=1, nikoli3. Pokud místo toho getString vyhodí, příslušná vnější větev rovněž nastaví1 jako nejistotu.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-8ba204786ba8fda8"></a>

## `AppDatabase.pocetNeodeslanych.pocet`

`SYMBOL-8ba204786ba8fda8` · local_function · `app_database.dart` ř. 403–409.

```dart
Future<int> pocet(String tabulka)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spočte neodeslané změny jedné pevně vybrané tabulky. |
| Vstupy | String tabulka pochází ze sedmi interních konstant nebo z app_event_logs. Není veřejným přijímačem libovolného SQL názvu. |
| Výstup | Future\<int>, sloupec c jako int nebo 0 při null. |
| Postup a větve | Sestaví COUNT(*) pro sync_status pending/pending_update/deleted a čeká getSingle. Nevybírá rejected ani deleted_unresolved; neověřuje is_deleted odděleně. |
| Možné účinky při volání | Jeden čtecí SQL dotaz. |
| Chyby a meze | Nenulová hodnota nesprávného typu ve sloupci c může vyhodit chybu; SQL chyby nepolyká. |
| Volající a souvislosti | Lokální funkce uvnitř pocetNeodeslanych, použitá pro zdravotní tabulky a telemetrii. |
| Čas a souběh | Každé volání je samostatný await; lokální funkce nepřidává transakci ani zámek. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-7062631d058d0107"></a>

## `AppDatabase.zahodNeodeslane`

`SYMBOL-7062631d058d0107` · method · zdroj `mobile/lib/data/local/app_database.dart:482`.

```dart
Future<PocetNeodeslanych> zahodNeodeslane({SharedPreferences? prefs})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Odstraní živé čekající změny a jejich fronty po rozhodnutí, které musí zajistit vnější uživatelský tok. |
| Vstupy a jednotky | Nepovinné prefs, jinak aktuální SharedPreferences. Implicitně DB a Syai. Neobsahuje parametr potvrzovacího slova, ověření identity ani omezení cílovým serverem. |
| Výsledek | Původní souhrn po pokusu převést Syai do DB a před mazáním. Není to změřený rozdíl po operaci ani potvrzení smazání každého souboru. |
| Postup a větve | Nejdřív await prevedFrontuSyaiPredPrepnutim; návratový bool se zde nevyhodnocuje, vyhozená chyba však přeruší postup. Pak znovu spočte neodeslané. Jedna DB transakce maže ze sedmi zdravotních tabulek a app_event_logs jen stavy pending/pending_update/deleted a smaže celou sync_queue. Po jejím dokončení odstraní klíč fronty fotek jídel. U neprázdného katalogového JSON Map nastaví uploads na prázdnou mapu a uloží ostatní pole; chyba dekódování/zpracování vede k odstranění celého katalogového klíče. Platný JSON, který není Map, ponechá. Nakonec loguje jen počty a vrátí původní souhrn. Po DB commitu a odstranění prefFotkyJidel odstraní také prefSenzory; samotný seznam senzorů zde nemaže, ten následně řeší účetní cleanup. |
| Možné účinky při volání | Může nejdřív vložit měření Syai do DB; maže čekající DB řádky/frontu, mění preference a zapisuje diagnostický počet. Soubory fotografií tato metoda sama neodstraňuje a karanténní tabulku nemaže. N4 maže příznak neodeslaných senzorů, nikoli jejich seznam ani serverovou kopii. |
| Chyby a meze | Není atomická napříč Syai, SQL a preferencemi. Chyba DB může vrátit DB transakci, ale předchozí přenos Syai už proběhl; chyba preference může přijít po potvrzeném DB mazání. Bool výsledky remove/setString se neověřují. Pouhá existence metody není potvrzením vědomého souhlasu uživatele. |
| Volající a souvislosti | ServerPole a přihlášení, ZahoditNeodeslaneDialog a presunDoKaranteny po ověření uložení přenositelných záznamů. Samostatné wipeAllHealthData je širší úklid živých dat. |
| Čas a souběh | Postupné await; DB část má vlastní transakci. Souhrn před ní a preference po ní do stejné transakce nepatří, metoda nemá vlastní globální zámek ani timeout. |

**Příklad/kontrola (NOT_EXECUTED):** Po převodu Syai a předpočtu stavu proběhne DB mazání, pak čtení nebo zápis prefs vyhodí. Očekávání: DB transakce již mohla být potvrzena; selhání prefs ji nevrátí. Metoda maže marker, ale senzorový seznam sama nemaže. Toto je rozbor fází, nikoli spuštěné mazání.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-632160a6b43ac5b3"></a>

## `AppDatabase.zahodNeodeslane.@transaction:1`

`SYMBOL-632160a6b43ac5b3` · callback · `app_database.dart` ř. 490–501.

```dart
() async
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Provede společnou databázovou část vědomého zahození. |
| Vstupy | Zachycená instance DB, sedm hodnot tabulkyDruhu a app_event_logs. |
| Výstup | Future\<void> po dokončení jednotlivých DELETE a delete(syncQueueTable).go(). |
| Postup a větve | Pro osm tabulek včetně telemetrie smaže pouze sync_status pending/pending_update/deleted; potom vyprázdní celou synchronizační frontu. Synchronizované a serverem odmítnuté řádky těmito stavovými DELETE nezahrne. |
| Možné účinky při volání | Mazání DB řádků uvnitř transaction. |
| Chyby a meze | Chyba se šíří z callbacku; fotografie, Syai soubory ani preference nejsou součástí této DB transakce. |
| Volající a souvislosti | Jediná role transaction uvnitř zahodNeodeslane, nejde o druhou veřejně volatelnou metodu. |
| Čas a souběh | DELETE probíhají postupně; transakční hranice je volání obalující metody. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-168f69a5d310bda1"></a>

## `AppDatabase.pocetDavekVKaranteneMladsich`

`SYMBOL-168f69a5d310bda1` · method · `app_database.dart` ř. 535–555.

```dart
Future<int> pocetDavekVKaranteneMladsich(Duration okno, {DateTime? ted})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Dodá počet karanténních řádků dávek pro textové upozornění u karty dávky; nedopočítává IOB. |
| Vstupy | Povinné okno typu Duration; nepovinné ted, jinak DateTime.now(). UTC čas a surové JSON záznamy v neodeslane_karantena. Metoda neověřuje kladnost okna ani aktuální účet/server. |
| Výstup | Future\<int>: nezáporný počet vybraných řádků, nebo -1 při zachycené chybě. Počet nemá jednotku U a nedokládá množství aktivního inzulinu. |
| Postup a větve | od=(ted??now).toUtc()-okno. SQL vybere jen sloupec data tam, kde druh='davky', cas_ms>=od v UTC milisekundách a stav!='odmitnuto'. Rovnost dolní hranici vyhoví. Horní mez cas_ms<=ted chybí: budoucí řádky mohou projít. Nefiltruje cil_server, cil_ucet ani zdroj_otisk. Každý vybraný řádek započte právě tehdy, když davkaKarantenyPatriDoIob vrátí true; neváží jednotkami a neslučuje stejné dávky podle času. |
| Možné účinky při volání | Čte karanténu; při výjimce debugPrint se zprávou a návrat -1. Nevkládá nic do živé insulin_doses ani do IOB kalkulátoru. |
| Chyby a meze | Celý dotaz a průchod chrání catch; porušená JSON data běžně nevedou k -1, protože predicate je konzervativně započte. Záporná Duration posune spodní mez do budoucnosti; není zde validační větev. |
| Volající a souvislosti | KarantenaDavkyIobVarovani volá s kIobWarningWindow (softwarové okno6h); vlastní třísekundový UI timer je odlišný mechanismus. Predicate a seznam rychlých typů jsou samostatné karty; skutečný IobCalculator čte živé dávky. |
| Čas a souběh | Async SELECT a následný synchronní průchod. Nemá vlastní timeout či timer a neposkytuje konzistentní snapshot s následným výpočtem IOB. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-e96f1a839fa01155"></a>

## `AppDatabase.radkyKaranteny`

`SYMBOL-e96f1a839fa01155` · method · `app_database.dart` ř. 558–563.

```dart
Future<List<Map<String, Object?>>> radkyKaranteny()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Načte surovou karanténu pro zobrazení, export či přenos vyšší vrstvou. |
| Vstupy | Bez parametrů; celá samostatná karanténní tabulka v právě otevřené DB. |
| Výstup | Nový seznam nových map sloupců, nejstarší podle cas_ms a při shodě id. Mapy ani seznam zde nejsou obalené jako neměnné. |
| Postup a větve | SELECT * ORDER BY cas_ms,id a pro každý QueryRow Map.of(x.data). JSON sloupce data nedekóduje. |
| Možné účinky při volání | Čtení DB a alokace kopií map. |
| Chyby a meze | Bez catch či tichého prázdného fallbacku. Nefiltruje účet, server, stav, druh ani stáří; oprávnění/přenositelnost řeší vyšší tok. |
| Volající a souvislosti | nactiKarantenu v neodeslane_prenos.dart dekóduje exportový záznam; při poškození ponechá řádek jako neplatný místo tichého odstranění. |
| Čas a souběh | Jeden await; žádné stránkování, lokální limit ani vlastní lock. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-17efea9246202aa3"></a>

## `AppDatabase.vlozDoKaranteny`

`SYMBOL-17efea9246202aa3` · method · `app_database.dart` ř. 567–601.

```dart
Future<bool> vlozDoKaranteny({required String druh, required String klic, required DateTime cas, required String dataJson, required String zdrojOtisk, required String zdrojServer, required int? zdrojUcet, required String cilServer, DateTime? ted})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uloží exportový záznam odděleně od živých dat, s idempotencí určenou schématem. |
| Vstupy | Povinné druh/klic, čas události cas, JSON text dataJson, zdrojOtisk/zdrojServer, nullable ale povinný zdrojUcet a cilServer. Nepovinné ted určuje čas vložení; cas i ted převádí na UTC epoch-ms. Samotná metoda neověřuje strukturu JSON, podporovaný druh ani pravdivost identity. |
| Výstup | Future\<bool>, true právě když globální COUNT po INSERT převyšuje COUNT před ním. Není to ID řádku ani izolované SQLite changes(). |
| Postup a větve | Přečte počet všech řádků, provede parametrizovaný INSERT OR IGNORE s cil_ucet=NULL, stav='ceka' a časem vytvoření, pak znovu přečte celkový počet. UNIQUE(druh,klic,zdroj_otisk) ignoruje druhý konflikt; cil_server není součástí klíče, takže stejný původ/klíč pro jiný cíl se tímto voláním nepřepíše. |
| Možné účinky při volání | Možný INSERT, alokace automatického id; neodstraňuje původní živý řádek a neposílá data na server. |
| Chyby a meze | Chyby propagují. Bez vlastní transakce se mezilehlý souběh může promítnout do bool výsledku; metoda neověřuje, že uložený existující JSON odpovídá vstupu. OR IGNORE není oprava již přítomného obsahu. |
| Volající a souvislosti | presunDoKaranteny volá v obalující DB transakci a následně kontroluje přítomnost klíčů před zahodNeodeslane. Toto vnější ověření se nesmí přisoudit samotnému INSERT helperu. |
| Čas a souběh | Tři postupné SQL operace; samostatné volání nepřidává zámek/transakci ani compare-and-swap. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-d72c6308559125c6"></a>

## `AppDatabase.priradKarantenuUctu`

`SYMBOL-d72c6308559125c6` · method · `app_database.dart` ř. 605–615.

```dart
Future<int> priradKarantenuUctu({required String origin, required String klicUctu})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rezervuje dosud nepřiřazené řádky přesně zadaného cílového serveru pro dodaný klíč účtu. |
| Vstupy | Povinné origin a klicUctu jsou String. Očekávaný klíč origin\|id skládá volající; metoda neověřuje formát, přihlášení ani adresu serveru. |
| Výstup | Future\<int> z customUpdate, počet dotčených řádků. |
| Postup a větve | UPDATE neodeslane_karantena SET cil_ucet=? WHERE cil_server=? AND cil_ucet IS NULL. Porovnává uložený server přímo, bez trim/lower. Nevybírá stav, druh, stáří ani zdroj. |
| Možné účinky při volání | Upraví cil_ucet; nedekóduje záznam a nevytváří živé zdravotní řádky. |
| Chyby a meze | SQL chyby propagují. Také odmítnutý dosud nepřiřazený řádek může získat klíč; tím se mu stav nezmění a sám se nestane přenositelným. K cizímu již neprázdnému cil_ucet se tento UPDATE nevrací. |
| Volající a souvislosti | nabidnoutPrenosKaranteny získá ServerConfig.origin a uložené userId, sestaví klicUctu a potom filtruje přes KarantenaSouhrn.prenositelneUctem. |
| Čas a souběh | Jeden SQL UPDATE bez samostatného zámku nebo změny relace; updates:const{} neohlašuje konkrétní Drift table pro reaktivní invalidaci. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-6a598f671944695d"></a>

## `AppDatabase.odmitniPrenosKaranteny`

`SYMBOL-6a598f671944695d` · method · `app_database.dart` ř. 619–624.

```dart
Future<int> odmitniPrenosKaranteny()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Označí řádky karantény jako odmítnuté pro přenos bez fyzického odstranění. |
| Vstupy | Bez parametrů a bez filtru aktuálního účtu, serveru či vybraných id. |
| Výstup | Future\<int> dotčených řádků z customUpdate. |
| Postup a větve | UPDATE celé neodeslane_karantena SET stav='odmitnuto' bez WHERE. Obsah a původní i cílové identity zůstávají. |
| Možné účinky při volání | Mění stav všech řádků; nemaže je a nepřenáší do živé DB. |
| Chyby a meze | Výjimky propagují. UI text „nepatří mně“ není ochrana v této metodě: dotaz je globální nad tabulkou, ne jen nad zobrazeným výběrem. |
| Volající a souvislosti | nabidnoutPrenosKaranteny při odmítnutí/bez potvrzení náhledu. KarantenaSouhrn pro přenos vyžaduje ceka a shodu cílového klíče; počet pro IOB varování vynechá odmitnuto. |
| Čas a souběh | Jeden UPDATE, bez vlastního timeoutu či undo; updates je prázdná sada Drift tabulek. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-f18f14fd0e8724b7"></a>

## `AppDatabase.smazZKaranteny`

`SYMBOL-f18f14fd0e8724b7` · method · `app_database.dart` ř. 628–646.

```dart
Future<int> smazZKaranteny({Iterable<int>? idcka})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Smaže všechny nebo výslovně zadané řádky samostatné karantény. |
| Vstupy | Nepovinné nullable Iterable\<int> idcka: null znamená vše, prázdné iterable nic. Neověřuje export, souhlas, účet, stav ani přenos. |
| Výstup | Future\<int>: výsledek celotabulkového DELETE, nebo součet výsledků jednotlivých DELETE. |
| Postup a větve | Při null jediný DELETE bez WHERE. Jinak transaction a postupné parametrizované DELETE WHERE id=?; duplicita id po prvním úspěšném smazání další řádek nepřidá a neexistující id obvykle přispěje 0. |
| Možné účinky při volání | Nevratné DB mazání karanténních řádků; žádné mazání fotografií nebo zdrojového souboru exportu. |
| Chyby a meze | SQL/iterace chyby propagují. Vybranou větev obaluje DB transakce, ale methoda sama nezaručuje bezpečné dokončení předchozího exportu/importu. |
| Volající a souvislosti | prenesZKaranteny maže vyřízené klíče po importu; dialogy po svém potvrzení exportu či zahození. Wipe živých dat tuto metodu nevolá. |
| Čas a souběh | Větev null nemá explicitní transaction; vybrané id probíhají v jedné DB transakci a bez vlastního account epoch guard. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-50d1b742f4d8de06"></a>

## `AppDatabase.smazZKaranteny.@transaction:1`

`SYMBOL-50d1b742f4d8de06` · callback · `app_database.dart` ř. 636–644.

```dart
() async
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Provede výmaz konkrétního výčtu karanténních id v jedné DB transakci. |
| Vstupy | Zachycené nenulové idcka a počítadlo n, instance DB. |
| Výstup | Future\<void>; mění zachycené n součtem affected rows. |
| Postup a větve | Pro každé id postupně awaituje parametrizovaný DELETE WHERE id=? a přičte výsledek. Prázdný výčet nic nemaže. |
| Možné účinky při volání | Mazání pouze podle id, updates:const{}. |
| Chyby a meze | Bez vlastní kontroly příslušnosti, existence nebo typu záznamu; chyba propaguje obalující transakci. |
| Volající a souvislosti | Anonymní role jediné transaction v smazZKaranteny, nikoli druhý veřejný endpoint. |
| Čas a souběh | Postupný async průchod sdílí transakci; nepokrývá dřívější export ani import. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-2fbbeec4a2f254c0"></a>

## `kTabulkaKaranteny`

`SYMBOL-2fbbeec4a2f254c0` · constant · `app_database.dart` ř. 651–651.

```dart
const String kTabulkaKaranteny = 'neodeslane_karantena'
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Pojmenuje samostatnou SQL tabulku neodeslaných záznamů. |
| Vstupy | Pevný interní String bez konfigurace. |
| Výstup | neodeslane_karantena. |
| Postup a větve | Sdílený doslovný název pro CREATE/SELECT/INSERT/UPDATE/DELETE v tomto modulu. |
| Možné účinky při volání | Žádné při deklaraci; SQL účinky mají až jednotlivé metody. |
| Chyby a meze | Není cesta k souboru, KarantenaDb ani odložená nečitelná databáze. Není zařazena mezi generované Drift tables. |
| Volající a souvislosti | kSqlTabulkaKaranteny a karanténní CRUD/počet AppDatabase. |
| Čas a souběh | Konstanta bez časové účinnosti či automatického úklidu. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-37fc4b5feb5b59d6"></a>

## `kRychleTypyInzulinuKaranteny`

`SYMBOL-37fc4b5feb5b59d6` · constant · `app_database.dart` ř. 657–659.

```dart
const Set<String> kRychleTypyInzulinuKaranteny
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určí pojmenované typy, jejichž karanténní dávky mohou vyvolat početní upozornění. |
| Vstupy | Sedm doslovných řetězců rapid, novorapid, humalog, apidra, fiasp, lispro, aspart. |
| Výstup | Neměnná konstantní Set\<String>. |
| Postup a větve | Predicate zkouší přesnou příslušnost po toLowerCase, bez trim. Stejná sedmice je v IobCalculator._rapidTypes; nejde o celou parametrizaci IOB. |
| Možné účinky při volání | Žádné IO ani změna kalkulátoru. |
| Chyby a meze | Seznam ani shoda s kódem samy nedokládají klinickou vhodnost. Neznámý textový typ nesplní; null/neřetězcový typ řeší predicate jinak. |
| Volající a souvislosti | davkaKarantenyPatriDoIob; souvislost s filtrem IobCalculator._isRapid, nikoli přímý import konstanty. |
| Čas a souběh | Konstanta bez runtime konfigurace. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-69a3f9c8d5095d86"></a>

## `davkaKarantenyPatriDoIob`

`SYMBOL-69a3f9c8d5095d86` · function · `app_database.dart` ř. 666–682.

```dart
bool davkaKarantenyPatriDoIob(Object? dataJson)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Rozhodne konzervativně, zda daný karanténní JSON přičíst do počtu pro upozornění na dávku. |
| Vstupy | Nullable Object dataJson ze sloupce data. Očekává String dekódovatelný jako Map, v něm data jako Map s is_prime a insulin_type. Připravená Map místo řetězce se nepoužije a spadne do konzervativní true větve. |
| Výstup | bool příslušnosti pro upozornění, nikoli počet jednotek ani fyziologická aktivita. |
| Postup a větve | Dekóduje pouze String. Chybějící/nečitelná vnitřní Map znamená true. is_prime == true nebo ==1 znamená false; řetězec "1" ani "true" tuto podmínku nesplní. Pak null insulin_type znamená true, jiný než String také true. String zmenší toLowerCase bez trim a zkouší sedm rychlých typů. Prázdný, neznámý nebo mezerami obalený text nesplní. |
| Možné účinky při volání | Pouze dekódování a čtení; žádný DB zápis či medicínský výpočet. |
| Chyby a meze | Chyby dekódování zachytí a započte nejasný řádek. Neověřuje dávku units, čas, identitu ani úplnost exportového schématu; o dolní časové mezi rozhoduje SQL volajícího. |
| Volající a souvislosti | pocetDavekVKaranteneMladsich. Skutečný IobCalculator navíc počítá z živých DTO, vylučuje prime a jiné typy; tento helper mu žádná data nepředává. |
| Čas a souběh | Synchronní čistý průchod bez hodin, lokální cache či zámku. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-9d90ccbe4273ef11"></a>

## `kSqlTabulkaKaranteny`

`SYMBOL-9d90ccbe4273ef11` · constant · `app_database.dart` ř. 687–701.

```dart
const String kSqlTabulkaKaranteny
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Popíše SQL vytvoření oddělené karantény v cílovém schématu 15. |
| Vstupy | Pevný String s interpolovaným interním kTabulkaKaranteny. |
| Výstup | CREATE TABLE IF NOT EXISTS neodeslane_karantena (...). |
| Postup a větve | Sloupce: id INTEGER PRIMARY KEY AUTOINCREMENT; druh,klic TEXT NOT NULL; cas_ms INTEGER NOT NULL; data,zdroj_otisk,zdroj_server TEXT NOT NULL; zdroj_ucet INTEGER nullable; cil_server TEXT NOT NULL; cil_ucet TEXT nullable; stav TEXT NOT NULL DEFAULT 'ceka'; vytvoreno_ms INTEGER NOT NULL. Unikátní je trojice (druh,klic,zdroj_otisk), ne cíl. SQL nemá FOREIGN KEY, enum CHECK stavu/druhu ani validaci JSON. |
| Možné účinky při volání | Samotný String nic nezaloží. onCreate/onUpgrade jej předají customStatement. |
| Chyby a meze | IF NOT EXISTS neověřuje správnost již existujícího schématu téhož názvu. Tato deklarace nepřidává retenční úklid nebo automatický sync. |
| Volající a souvislosti | AppDatabase.migration.onCreate a onUpgrade pro from<15, následně vlastní SQL metody. |
| Čas a souběh | cas_ms je čas události a vytvoreno_ms čas vložení, oba uložené jako UTC epoch-ms; nejde o DB trigger. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-78221238d890a961"></a>

## `PocetNeodeslanych`

`SYMBOL-78221238d890a961` · class · zdroj `mobile/lib/data/local/app_database.dart:705`.

```dart
class PocetNeodeslanych
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Nese oddělené složky počtu pro rozhodování před přepnutím a pro vysvětlení člověku. |
| Vstupy a jednotky | podleDruhu a fronta jsou Map&lt;String,int&gt;; fotky,telemetrie,syaiFronta jsou int. Konstruktor nevaliduje nezápornost ani neudělá neměnnou kopii map; anotace immutable a final odkaz nezamykají obsah dodané mapy. N4 přidává int senzory s default0; běžný count dodává0/1. |
| Výsledek | Objekt s blokujici, blokuje a českým výpisem; telemetrie je samostatná neblokující složka. |
| Postup a větve | Počítá součet hodnot zdravotních druhů + všech frontových operací + fotek + Syai + senzory. Nemá deduplikaci, ověření identity ani důkaz synchronizace; položky různých kategorií mohou souviset se stejnou událostí. |
| Možné účinky při volání | Samotný model neprovádí IO a nic nemaže. Gettery znovu čtou aktuální hodnoty předaných map. |
| Chyby a meze | Libovolné vstupní záporné hodnoty model neodmítá. popisCs vynechává nekladné počty a neznámé zdravotní klíče, a proto text nemusí být úplným opisem součtu u ručně sestaveného objektu. |
| Volající a souvislosti | AppDatabase.pocetNeodeslanych/zahodNeodeslane, sber a dialogy, ServerPole, AuthRepository. |
| Čas a souběh | Synchronní hodnotový obal; při změně obsahu dodané mapy se mohou změnit odvozené gettery i bez nového objektu. |

**Příklad/kontrola (NOT_EXECUTED):** Model má prázdné mapy, fotky0, telemetrie8, syaiFronta0 a senzory1. Očekávání: blokujici je1, blokuje je true a popisCs může uvést1 změna senzoru. Telemetrie je samostatná; model neurčuje skutečný počet senzorů.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-0766ccd2710ea70d"></a>

## `PocetNeodeslanych.new`

`SYMBOL-0766ccd2710ea70d` · constructor · zdroj `mobile/lib/data/local/app_database.dart:706`.

```dart
const PocetNeodeslanych({required Map<String,int> podleDruhu, required Map<String,int> fronta, required int fotky, required int telemetrie, int syaiFronta=0, int senzory=0})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sestaví souhrn z explicitně dodaných počtů. |
| Vstupy a jednotky | Čtyři povinné pojmenované hodnoty podleDruhu/fronta/fotky/telemetrie; syaiFronta má default0. Nenulové typy, žádné vlastní kontroly rozsahu. N4 senzory má default0 a neprovádí ořez na0/1. |
| Výsledek | PocetNeodeslanych se stejnými odkazy na mapy a stejnými počty. |
| Postup a větve | Inicializační field formals ukládají vstupy přímo, bez kopírování, clamping nebo doměření. |
| Možné účinky při volání | Žádné IO. Pouze vznik objektu. |
| Chyby a meze | const použití vyžaduje konstantní argumenty, běžné volání může dostat měnitelné mapy; immutable není runtime zámek. |
| Volající a souvislosti | pocetNeodeslanych, konstanta nic a souhrny vyšších vrstev. |
| Čas a souběh | Synchronní, bez času nebo own mutexu. |

**Příklad/kontrola (NOT_EXECUTED):** Volání konstruktoru dodá všechny povinné složky0 a vynechá syaiFronta i senzory. Očekávání: Obě volitelné složky zůstanou0. Pozdější změna prefs tento již vytvořený objekt automaticky nezmění.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-77490f766b952572"></a>

## `PocetNeodeslanych.nic`

`SYMBOL-77490f766b952572` · constant · `app_database.dart` ř. 716–721.

```dart
static const PocetNeodeslanych nic
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Poskytne konstantní nulový souhrn. |
| Vstupy | Dvě prázdné konstantní mapy, fotky 0,telemetrie 0 a default syaiFronta0. |
| Výstup | Objekt s blokujici 0, blokuje false a popisCs prázdným textem. |
| Postup a větve | Sestaví model, nečte DB ani preference. |
| Možné účinky při volání | Žádné. |
| Chyby a meze | Není důkazem, že skutečné úložiště je prázdné nebo dostupné; je to explicitní hodnota. |
| Volající a souvislosti | Volající, kteří potřebují výchozí souhrn; stejný konstruktor jako reálný výsledek. |
| Čas a souběh | Konstantní objekt bez platnosti vůči hodinám. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-fcdc2de7286a6c65"></a>

## `PocetNeodeslanych.tabulkyDruhu`

`SYMBOL-fcdc2de7286a6c65` · constant · `app_database.dart` ř. 724–732.

```dart
static const Map<String,String> tabulkyDruhu
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sdílí pevnou mapu sedmi zdravotních kategorií pro počet a výmaz. |
| Vstupy | Pevné klíče a SQL názvy. |
| Výstup | glykemie→glucose_readings, davky→insulin_doses, jidla→meal_events, hypo→rescue_events, tlak→blood_pressure_readings, hba1c→hba1c_readings, vaha→weight_readings. |
| Postup a větve | Sedm položek. app_event_logs se řeší zvlášť; meals a meal_categories do této mapy nepatří. Celá sync_queue, fotky a Syai jsou další samostatné složky. |
| Možné účinky při volání | Konstanta nic sama nečte nebo nemaže. |
| Chyby a meze | Obecné komentáře u metod o osmi tabulkách nejsou autoritou pro počet zdravotních položek: implementace iteruje těchto sedm, osmý DELETE je telemetrie. |
| Volající a souvislosti | pocetNeodeslanych a transaction v zahodNeodeslane; popisCs používá stejné názvy druhů. |
| Čas a souběh | Neměnná mapa v kódu, žádná uživatelská konfigurace. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-f91ecdb3ed8d9949"></a>

## `PocetNeodeslanych.prefFotkyJidel`

`SYMBOL-f91ecdb3ed8d9949` · constant · `app_database.dart` ř. 735–735.

```dart
static const String prefFotkyJidel
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sdílí klíč preference pro JSON mapa uuid→cesta čekající fotografie události jídla. |
| Vstupy | Pevný String, nikoli cesta k fyzickému souboru. |
| Výstup | meal_event_pending_photo_v1. |
| Postup a větve | fotkyZPrefs čte tento klíč; po doběhnutí databázové části zahodNeodeslane volá prefs.remove(prefFotkyJidel). Obsah této preference nepřepisuje na prázdnou mapu; to patří jinému katalogovému klíči. |
| Možné účinky při volání | Deklarace nemá IO; čtení a zápis provádějí volající. |
| Chyby a meze | Prázdná preference nedokazuje fyzickou nepřítomnost fotografie na disku. Obě fronty mají odlišnou strukturu. |
| Volající a souvislosti | fotkyZPrefs/zahodNeodeslane a odpovídající photo queue služby. |
| Čas a souběh | Konstanta, bez timeoutu/retence. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-75761dd96e75141b"></a>

## `PocetNeodeslanych.prefFotkyKatalogu`

`SYMBOL-75761dd96e75141b` · constant · `app_database.dart` ř. 738–738.

```dart
static const String prefFotkyKatalogu
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sdílí klíč preference pro JSON objekt katalogové fotofronty s položkou uploads. |
| Vstupy | Pevný String, nikoli cesta k fyzickému souboru. |
| Výstup | meal_catalog_photo_queue_v1. |
| Postup a větve | fotkyZPrefs čte tento klíč; zahodNeodeslane jej odstraní nebo upraví frontu. |
| Možné účinky při volání | Deklarace nemá IO; čtení a zápis provádějí volající. |
| Chyby a meze | Prázdná preference nedokazuje fyzickou nepřítomnost fotografie na disku. Obě fronty mají odlišnou strukturu. |
| Volající a souvislosti | fotkyZPrefs/zahodNeodeslane a odpovídající photo queue služby. |
| Čas a souběh | Konstanta, bez timeoutu/retence. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-319b2868e6ac5b74"></a>

## `PocetNeodeslanych.fotkyZPrefs`

`SYMBOL-319b2868e6ac5b74` · method · `app_database.dart` ř. 766–788.

```dart
static int fotkyZPrefs(SharedPreferences prefs)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Spočte položky dvou front fotografií z již poskytnutých preferencí. |
| Vstupy | Povinná SharedPreferences instance. Jídla očekávají JSON Map, katalog očekává objekt s uploads jako Map či List. |
| Výstup | int součtu obou větví;1 může být konzervativní náhrada za chybu, ne přesný počet. |
| Postup a větve | U neprázdné fronty jídel přičte délku dekódované Map, jiný platný JSON nebo dekódovací chyba přidá 1. U neprázdné katalogové fronty přičte délku uploads Map/List; platný JSON bez takové položky, včetně ne-Map, přidá 0. Dekódovací chyba katalogu přidá 1. Null/prázdný text v obou větvích přidá 0. |
| Možné účinky při volání | Čte dvě preference, nedotýká se souborů a nic nezapisuje. |
| Chyby a meze | getString je před lokálním try: chyba čtení může uniknout do pocetNeodeslanych, kde celou fotovětev nahradí 1. Syntakticky platný, ale nesprávně strukturovaný katalog není obecně pojistka 1. Fronty nededuplikuje ani nekontroluje existenci/velikost souboru. |
| Volající a souvislosti | AppDatabase.pocetNeodeslanych. Klíče prefFotkyJidel a prefFotkyKatalogu. |
| Čas a souběh | Synchronní přístup k poskytnutým preferencím bez společného snapshotu s DB. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-611aa41f25682f6a"></a>

## `PocetNeodeslanych.podleDruhu`

`SYMBOL-611aa41f25682f6a` · field · `app_database.dart` ř. 791–791.

```dart
final Map<String,int> podleDruhu
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zdravotní počty podle druhu bez diagnostiky. |
| Vstupy | podleDruhu: povinná pojmenovaná Map<String,int> konstruktoru, bez defaultu; pole převezme stejný odkaz bez kopie. |
| Výstup | Map<String,int> uložený v objektu. |
| Postup a větve | Pouhé uložení hodnoty, bez validace a bez změny na základě hodin. U map se zachovává předaný odkaz. |
| Možné účinky při volání | Žádné IO ani zápis do původního úložiště. |
| Chyby a meze | final chrání přiřazení pole, nikoli obsah Map; neprokazuje stav skutečné DB ani kladnost počtu. |
| Volající a souvislosti | Konstruktor pole nastaví; _soucetDruhu čte všechny hodnoty a popisCs čte vyjmenované známé klíče. Přes _soucetDruhu se mapa promítá do blokujici. |
| Čas a souběh | Odvozená hodnota v paměti; sama se automaticky neobnovuje. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-f2869e85c03aa53d"></a>

## `PocetNeodeslanych.fronta`

`SYMBOL-f2869e85c03aa53d` · field · `app_database.dart` ř. 794–794.

```dart
final Map<String,int> fronta
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Počty všech sync_queue podle entity_type, včetně neznámých druhů. |
| Vstupy | fronta: povinná pojmenovaná Map<String,int> konstruktoru, bez defaultu; pole převezme stejný odkaz bez kopie. |
| Výstup | Map<String,int> uložený v objektu. |
| Postup a větve | Pouhé uložení hodnoty, bez validace a bez změny na základě hodin. U map se zachovává předaný odkaz. |
| Možné účinky při volání | Žádné IO ani zápis do původního úložiště. |
| Chyby a meze | final chrání přiřazení pole, nikoli obsah Map; neprokazuje stav skutečné DB ani kladnost počtu. |
| Volající a souvislosti | Konstruktor pole nastaví; _soucetFronty čte všechny hodnoty. Jeho výsledek používají blokujici a popisCs. |
| Čas a souběh | Odvozená hodnota v paměti; sama se automaticky neobnovuje. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-cae37d785670b51b"></a>

## `PocetNeodeslanych.fotky`

`SYMBOL-cae37d785670b51b` · field · `app_database.dart` ř. 797–797.

```dart
final int fotky
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Počet čekajících fotopoložek či konzervativní náhrada. |
| Vstupy | fotky: povinný pojmenovaný int konstruktoru, bez defaultu; hodnota se uloží přímo a nevaliduje. |
| Výstup | int uložený v objektu. |
| Postup a větve | Pouhé uložení hodnoty, bez validace a bez změny na základě hodin. U map se zachovává předaný odkaz. |
| Možné účinky při volání | Žádné IO ani zápis do původního úložiště. |
| Chyby a meze | final chrání přiřazení pole, nikoli obsah Map; neprokazuje stav skutečné DB ani kladnost počtu. |
| Volající a souvislosti | Konstruktor pole nastaví; blokujici jej přímo přičte a popisCs z něho vytvoří položku fotek, je-li kladné. |
| Čas a souběh | Odvozená hodnota v paměti; sama se automaticky neobnovuje. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-4bba11f156e39e4d"></a>

## `PocetNeodeslanych.telemetrie`

`SYMBOL-4bba11f156e39e4d` · field · `app_database.dart` ř. 800–800.

```dart
final int telemetrie
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Neodeslaná diagnostika, která se z blokujícího součtu vynechává. |
| Vstupy | telemetrie: povinný pojmenovaný int konstruktoru, bez defaultu; jde o samostatný neblokující diagnostický počet. |
| Výstup | int uložený v objektu. |
| Postup a větve | Pouhé uložení hodnoty, bez validace a bez změny na základě hodin. U map se zachovává předaný odkaz. |
| Možné účinky při volání | Žádné IO ani zápis do původního úložiště. |
| Chyby a meze | final chrání přiřazení pole, nikoli obsah Map; neprokazuje stav skutečné DB ani kladnost počtu. |
| Volající a souvislosti | Konstruktor pole nastaví; zahodNeodeslane čte pred.telemetrie pro diagnostický výpis. Vyšší účetní tok jej může předat do nového modelu. Součtové gettery, blokujici ani popisCs toto pole nečtou. |
| Čas a souběh | Odvozená hodnota v paměti; sama se automaticky neobnovuje. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-5f10376f6d26a736"></a>

## `PocetNeodeslanych.syaiFronta`

`SYMBOL-5f10376f6d26a736` · field · `app_database.dart` ř. 805–805.

```dart
final int syaiFronta
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Hodnoty Syai zatím nepokryté DB ani serverovým kurzorem či náhrada při nejistotě. |
| Vstupy | syaiFronta: nepovinný pojmenovaný int konstruktoru s defaultem 0; hodnota se uloží přímo a nevaliduje. |
| Výstup | int uložený v objektu. |
| Postup a větve | Pouhé uložení hodnoty, bez validace a bez změny na základě hodin. U map se zachovává předaný odkaz. |
| Možné účinky při volání | Žádné IO ani zápis do původního úložiště. |
| Chyby a meze | final chrání přiřazení pole, nikoli obsah Map; neprokazuje stav skutečné DB ani kladnost počtu. |
| Volající a souvislosti | Konstruktor pole nastaví; blokujici jej přímo přičte a popisCs z něho vytvoří položku hodnot Syai, je-li kladné. |
| Čas a souběh | Odvozená hodnota v paměti; sama se automaticky neobnovuje. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-29fba9c03d081381"></a>

## `PocetNeodeslanych._soucetDruhu`

`SYMBOL-29fba9c03d081381` · getter · `app_database.dart` ř. 811–811.

```dart
int get _soucetDruhu
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sečte všechny hodnoty mapy podleDruhu. |
| Vstupy | Aktuální int hodnoty mapy; nevybírá pouze známé klíče. |
| Výstup | int součtu, prázdná mapa dává 0. |
| Postup a větve | podleDruhu.values.fold(0, (a,b)=>a+b). |
| Možné účinky při volání | Žádné IO ani mutace. |
| Chyby a meze | Nevaliduje záporné vstupy a nededuplikuje související operace. |
| Volající a souvislosti | blokujici; _soucetFronty navíc popisCs. |
| Čas a souběh | Synchronní přepočet při každém čtení, bez cache. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-dc8651de89b96137"></a>

## `PocetNeodeslanych._soucetDruhu.@fold:1`

`SYMBOL-dc8651de89b96137` · callback · `app_database.dart` ř. 811–811.

```dart
(a, b) => a + b
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přičte jednu hodnotu mapy k průběžnému součtu. |
| Vstupy | int akumulátor a a právě čtená int hodnota b; počáteční akumulátor 0 zadává fold. |
| Výstup | a+b. |
| Postup a větve | Jednoduchý součet bez filtru a normalizace. |
| Možné účinky při volání | Žádné. |
| Chyby a meze | Neřeší znaménko ani unikátní události. |
| Volající a souvislosti | Anonymní callback getteru _soucetDruhu, nikoli další veřejná metoda. |
| Čas a souběh | Synchronní pro každou hodnotu mapy. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-6ca229126bbbd280"></a>

## `PocetNeodeslanych._soucetFronty`

`SYMBOL-6ca229126bbbd280` · getter · `app_database.dart` ř. 812–812.

```dart
int get _soucetFronty
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Sečte všechny hodnoty mapy fronta. |
| Vstupy | Aktuální int hodnoty mapy; nevybírá pouze známé klíče. |
| Výstup | int součtu, prázdná mapa dává 0. |
| Postup a větve | fronta.values.fold(0, (a,b)=>a+b). |
| Možné účinky při volání | Žádné IO ani mutace. |
| Chyby a meze | Nevaliduje záporné vstupy a nededuplikuje související operace. |
| Volající a souvislosti | blokujici; _soucetFronty navíc popisCs. |
| Čas a souběh | Synchronní přepočet při každém čtení, bez cache. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-667251e5b9815542"></a>

## `PocetNeodeslanych._soucetFronty.@fold:1`

`SYMBOL-667251e5b9815542` · callback · `app_database.dart` ř. 812–812.

```dart
(a, b) => a + b
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přičte jednu hodnotu mapy k průběžnému součtu. |
| Vstupy | int akumulátor a a právě čtená int hodnota b; počáteční akumulátor 0 zadává fold. |
| Výstup | a+b. |
| Postup a větve | Jednoduchý součet bez filtru a normalizace. |
| Možné účinky při volání | Žádné. |
| Chyby a meze | Neřeší znaménko ani unikátní události. |
| Volající a souvislosti | Anonymní callback getteru _soucetFronty, nikoli další veřejná metoda. |
| Čas a souběh | Synchronní pro každou hodnotu mapy. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-aee28a30416d6cfb"></a>

## `PocetNeodeslanych.blokujici`

`SYMBOL-aee28a30416d6cfb` · getter · zdroj `mobile/lib/data/local/app_database.dart:815`.

```dart
int get blokujici
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vyčíslí blokující složky před změnou serveru nebo účtu. |
| Vstupy a jednotky | _soucetDruhu, _soucetFronty, fotky, syaiFronta, senzory; telemetrie není vstupem součtu. |
| Výsledek | int počtu položek/operací; žádné zdravotní jednotky. |
| Postup a větve | _soucetDruhu+_soucetFronty+fotky+syaiFronta+senzory. Každá složka přispívá přímo, bez max(0), deduplikace či odečtu diagnostiky. |
| Možné účinky při volání | Žádné IO. |
| Chyby a meze | Číslo není počet unikátních zdravotních událostí ani důkaz bezpečné zálohy. Ručně předané záporné hodnoty mohou změnit výsledek. |
| Volající a souvislosti | blokuje a uživatelské pojistky/diagnostika v účtovém toku. |
| Čas a souběh | Synchronně od aktuálních hodnot modelu. |

**Příklad/kontrola (NOT_EXECUTED):** Součet zdravotních druhů2, součet fronty1, fotky0, syaiFronta0, senzory1, telemetrie20. Očekávání: blokujici je4. Žádná složka se nededuplikuje podle skutečné události a telemetrie se nepřičítá.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-1ced63323479c677"></a>

## `PocetNeodeslanych.blokuje`

`SYMBOL-1ced63323479c677` · getter · `app_database.dart` ř. 819–819.

```dart
bool get blokuje
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Převede součet na podmínku přítomnosti blokujících položek. |
| Vstupy | Getter blokujici. |
| Výstup | true právě když blokujici>0;0 a záporné hodnoty dávají false. |
| Postup a větve | Jediné porovnání s nulou, telemetrie sama neblokuje. |
| Možné účinky při volání | Žádné IO nebo přepnutí. |
| Chyby a meze | False není trvalé povolení přepnout, pokud se úložiště následně změnilo; ochrany a čerstvé přepočtení má volající. |
| Volající a souvislosti | ServerPole, AuthRepository a dialogy před úklidem či přenosem. |
| Čas a souběh | Synchronní okamžitý výsledek bez časové platnosti. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

<a id="symbol-d09397669efa33ea"></a>

## `PocetNeodeslanych.popisCs`

`SYMBOL-d09397669efa33ea` · method · zdroj `mobile/lib/data/local/app_database.dart:823`.

```dart
String popisCs()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří českou větu vysvětlující počty člověku. |
| Vstupy a jednotky | Známé klíče podleDruhu, součet celé fronta, fotky a syaiFronta; nevypisuje telemetrii. Zahrnuje také senzory. |
| Výsledek | String položek spojených čárkou a mezerou, případně prázdný String. |
| Postup a větve | Ve fixním pořadí přidává jídla,dávky,glykémie,léčbu hypo,tlak,HbA1c,váhu,čekající operace,fotky a hodnoty Syai. Každou nekladnou položku vynechá. Pro1 bere jednotné číslo, pro2–4 druhý tvar, jinak třetí. Neznámé zdravotní klíče do textu nevstupují, i když je _soucetDruhu započítá. Na konec přidává senzory se slovy změna/změny/změn senzoru stejným pravidlem1/2–4/ostatní. |
| Možné účinky při volání | Alokace lokálního seznamu a výsledného textu; žádné IO. |
| Chyby a meze | Pevně česká implementace bez l10n výběru. Text může být prázdný i při samotné telemetrii. Je to přehled počtů, nikoli obsah pacientských hodnot. |
| Volající a souvislosti | Dialogy a popisy neodeslaných; lokální pridej nese volbu slovních tvarů. |
| Čas a souběh | Synchronní čtení aktuálního obsahu modelu bez cache. |

**Příklad/kontrola (NOT_EXECUTED):** Senzory=1 a všechny vypisované ostatní složky0; alternativně senzory=0 a pouze telemetrie. Očekávání: První text je1 změna senzoru; druhý je prázdný string. Popisek nerozhoduje o odeslání seznamu a nelokalizuje se podle jazyka UI.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-faab81c8e2b03f3e"></a>

## `PocetNeodeslanych.popisCs.pridej`

`SYMBOL-faab81c8e2b03f3e` · local_function · `app_database.dart` ř. 825–829.

```dart
void pridej(int n, String jedno, String malo, String mnoho)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přidá jednu kladnou položku s českým tvarem do výpisu. |
| Vstupy | int n; tři předané String tvary, zachycený seznam casti. |
| Výstup | void; při n>0 přidá text n a vybraného tvaru. |
| Postup a větve | n<=0 okamžitě vrátí. n==1 použije jedno; jinak n<5 malo; ostatní mnoho. Do casti přidá jednu položku. |
| Možné účinky při volání | Mění pouze lokální seznam v popisCs. |
| Chyby a meze | Není obecný jazykový pluralizační engine a neformátuje číslo podle locale. |
| Volající a souvislosti | Deset explicitních volání v popisCs. |
| Čas a souběh | Synchronní, bez vnějšího stavu či času. |

[Souvislosti a ručně odvozené příklady](../../technika/mistni-db-klic-a-obnova.md#appdb15-neodeslane-a-karantena). Zdrojový přezkum této jednotky je statický; aplikace, testy, databáze ani preference nebyly spuštěny.

## N-4: nepřenositelná změna senzorů

Tři nové datové deklarace a jedna čtecí metoda doplňují počty před změnou účtu/serveru. Jde o příznak0/1 a názvy prefs, nikoli senzorová měření, nový zdravotní druh nebo aktualizaci ostatních databázových metod.

<a id="symbol-ee442f97d8429c68"></a>

## `PocetNeodeslanych.prefSenzory`

`SYMBOL-ee442f97d8429c68` · field · zdroj `mobile/lib/data/local/app_database.dart:743`.

```dart
static const String prefSenzory
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Pojmenuje značku neodeslané změny senzorového seznamu. |
| Vstupy a jednotky | Konstanta sensor_sessions_unsent_v1; stejné jméno jako SensorSessionService.unsentKey. |
| Výsledek | String klíče SharedPreferences. |
| Postup a větve | Pouze veřejná konstanta, nikoli načtení markeru. |
| Možné účinky při volání | Deklarace nečte ani nemění preference. |
| Chyby a meze | Konstanta není vázaná suffixem na účet; owner a účetní cleanup jsou samostatné souvislosti. |
| Volající a souvislosti | senzoryZPrefs čte, zahodNeodeslane odstraňuje; senzorová služba používá vlastní shodnou konstantu. |
| Čas a souběh | Bez hodin a I/O; pořadí zápisu marker/seznam určuje senzorová služba. |

**Příklad/kontrola (NOT_EXECUTED):** Čte se deklarace prefSenzory. Očekávání: Hodnota je sensor_sessions_unsent_v1, shodný název jako SensorSessionService.unsentKey. Deklarace samotná žádnou hodnotu prefs nečte; existence klíče se kontroluje až helperem.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-fef077d3b768aca8"></a>

## `PocetNeodeslanych.prefSenzoryList`

`SYMBOL-fef077d3b768aca8` · field · zdroj `mobile/lib/data/local/app_database.dart:746`.

```dart
static const String prefSenzoryList
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Pojmenuje JSON seznam senzorových sezení pro ověření, zda má marker co chránit. |
| Vstupy a jednotky | Konstanta sensor_sessions_v1, stejná jako SensorSessionService.storageKey. |
| Výsledek | String názvu preference. |
| Postup a větve | Pevný klíč, nepřenáší hodnotu seznamu. |
| Možné účinky při volání | Bez I/O při deklaraci. |
| Chyby a meze | Sama neověřuje owner seznamu ani jeho validitu. |
| Volající a souvislosti | senzoryZPrefs, senzorová služba a účetní cleanup přes odpovídající konstantu. |
| Čas a souběh | Konstantní název; není cache nebo transakční spojení s markerem. |

**Příklad/kontrola (NOT_EXECUTED):** Čte se deklarace prefSenzoryList. Očekávání: Hodnota je sensor_sessions_v1, shodný název jako SensorSessionService.storageKey. Není to obsah seznamu ani account suffix.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-931519dede66e03b"></a>

## `PocetNeodeslanych.senzoryZPrefs`

`SYMBOL-931519dede66e03b` · method · zdroj `mobile/lib/data/local/app_database.dart:750`.

```dart
static int senzoryZPrefs(SharedPreferences prefs)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Převede marker a uložený seznam na blokující příznak změny senzorů0/1. |
| Vstupy a jednotky | Předaná SharedPreferences; getString(prefSenzory), potom podmíněně getString(prefSenzoryList). |
| Výsledek | 0 při markeru null nebo seznamu null/prázdný String/prázdné JSON List; jinak1. |
| Postup a větve | Chybějící marker okamžitě0. Následuje seznam; prázdné hodnoty0. JSON dekóduje v lokálním try a jen prázdný List vrací0. NonList nebo poškozený neprázdný obsah při markeru dává1. |
| Možné účinky při volání | Pouze synchronní čtení prefs; nic nemaže a nereloaduje. |
| Chyby a meze | GetString jsou před JSON catch, takže typová/storage chyba může uniknout; vnější pocetNeodeslanych ji převede na1. Obsah markeru se neparsuje a prázdný marker stále není null. Nezjišťuje počet/owner sezení. |
| Volající a souvislosti | AppDatabase.pocetNeodeslanych v samostatné N4 try/catch větvi. |
| Čas a souběh | Dvě oddělená čtení aktuální cache bez reload, hodin nebo zámku; neporovnává čas markeru ani věk seznamu. |

**Příklad/kontrola (NOT_EXECUTED):** Marker není null; seznam je [] nebo neprázdný poškozený JSON; samostatně marker chybí. Očekávání: Výsledky jsou0,1,0. Marker může být i prázdný string. Neprázdný seznam s jedním i více sezeními stále dává1; chyba getString může uniknout do vnějšího count catch.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-b0935e51baafe615"></a>

## `PocetNeodeslanych.senzory`

`SYMBOL-b0935e51baafe615` · field · zdroj `mobile/lib/data/local/app_database.dart:809`.

```dart
final int senzory
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Uchová senzorovou složku souhrnu před přepnutím. |
| Vstupy a jednotky | int pole z konstruktoru s default0; běžná count větev dodává0/1. |
| Výsledek | Stejná int hodnota pole, ne seznam a ne počet jednotlivých senzorů. |
| Postup a větve | Final field; blokujici ji přičte a popisCs vypíše jako změnu senzoru. |
| Možné účinky při volání | Bez I/O, neodesílá ani nemaže senzory. |
| Chyby a meze | Ručně sestavený objekt může mít jiné číslo či zápornou hodnotu; typ sám nevynucuje0/1. |
| Volající a souvislosti | Model, auth fallback zachovávající pocet.senzory, seberNeodeslane předávající do nepreneseno a přenosové dialogy. |
| Čas a souběh | Hodnota zachycená při vytvoření souhrnu; nezmění se automaticky při pozdějším potvrzení senzorů serverem. |

**Příklad/kontrola (NOT_EXECUTED):** Konstruktor uloží senzory=1 a server později potvrdí aktuální senzorový seznam. Očekávání: Pole tohoto souhrnu zůstane1; nový počet potřebuje nové načtení. Pole je int, takže libovolně ručně vytvořený objekt není typově omezen na0/1.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.
