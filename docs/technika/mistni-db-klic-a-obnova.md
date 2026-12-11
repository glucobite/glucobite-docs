# Místní databáze, šifrovací klíč a obnova

[Účet a vlastní data](../uzivatel/ucet-a-data.md) · [Moje data v mobilu](moje-data-mobil.md) · [Úklid při změně účtu](uklid-uctu.md) · [Technická příručka](README.md)

Telefon ukládá vlastní tabulky do souboru `glucobite.sqlite`. SQLCipher jej otevírá pomocí klíče uloženého v zabezpečeném úložišti telefonu. Preference drží pouze pomocný ukazatel slotu a diagnostické časy; tento ukazatel sám klíč neobsahuje. Serverová historie, dosud neodeslané místní řádky, klíč a odložená kopie souboru jsou čtyři různé věci.

**Založení nové čitelné databáze neobnovuje původní neodeslané záznamy.** Vymazání synchronizačních kurzorů připraví možnost budoucího plného načtení dostupných serverových dat. Samo takové načtení neprovede a nevrátí záznam, který server nikdy nepřijal. Odložený soubor se také automaticky nedešifruje a v obrazovce Moje data není tlačítko pro jeho vlastní obnovu.

## Co jednotlivé výsledky znamenají

| Krok nebo výsledek | Co opravdu potvrzuje | Co z něj neplyne |
|---|---|---|
| Kontrolní čtení secure storage bez výjimky | Jeden sentinel read se vrátil, třeba i jako null | Dostupnost všech klíčů, správný DB klíč ani schopnost zápisu |
| Úspěšná write/read probe | Danou hodnotu se právě podařilo zapsat a přečíst | Návrat starých klíčů; probe delete může samostatně selhat |
| Platný 64hex klíč | Přijatý formát nebo nově vygenerovaná hodnota | Shoda s klíčem původního DB souboru |
| Neprázdné `cipher_version` | Otevřený handle poskytuje informaci SQLCipher | Integrita řádků nebo dokončená migrace |
| Čtení schématu a `integrity_check` | Aktuální otevření prošlo danými kontrolami | Shoda každé hodnoty s původním souborem nebo serverem |
| Shodné počty tabulek | Stejná sada jmen a počet řádků každé tabulky | Porovnání hodnot řádků, původu dat nebo totožnosti pacienta |
| Přesun do karantény | Dokončené jednotlivé rename kroky, pokud nevyhodily chybu | Atomické zachování celé skupiny při libovolném přerušení |
| Nový soubor a migrační značka | Dokončená přípravná větev při úspěšném návratu | Hotový pull; vytvoření aplikačních tabulek zajišťuje následně Drift |

Úplné definice jsou rozdělené podle odpovědnosti: [databáze a migrace](../reference/mobile/mistni-databaze.md), [klíč](../reference/mobile/databazovy-klic.md), [odložené nečitelné databáze](../reference/mobile/databazova-karantena.md) a [obnova úložiště](../reference/mobile/obnova-zabezpeceneho-uloziste.md). Níže popsaná samostatná SQL karanténa neodeslaných záznamů je odlišná funkce. Anonymní role mají stálé identifikátory; pole a konstanty nejsou dalšími spuštěnými funkcemi.

## Start telefonu a kontrola úložiště

`main` nejdřív čeká na `SecureStorageRecovery.zkontrolujAObnov`. Úvodní sentinel read zkusí nejvýše dvakrát; mezi výjimkami je výchozí pauza 400 ms. Jakýkoli návrat bez výjimky, i null, stačí k true. Tato krátká kontrola ještě neotevírá SQLite ani nezjišťuje použitelnost konkrétního DB klíče.

Po dvou výjimkách následují tyto samostatné kroky:

1. Best-effort zápis času resetového zásahu do preferences.
2. Pokus odstranit jednotlivě `access_token`, `last_login_timestamp` a `background_refresh_token`. Chyba jedné položky nebrání pokusu o další.
3. Write/read probe na společném testovacím klíči s časovým textem. Přesná shoda rozhodne o bool výsledku; následný probe delete má samostatný catch.
4. Teprve neúspěšná probe vede k nouzovému `deleteAll` v konfiguraci dané storage a další probe.

Nouzové `deleteAll` může postihnout také DB sloty, CGM přístupy a jiné položky téhož úložiště. Jmenovité odstranění auth klíčů má menší rozsah, ale není společnou transakcí ani návratem dřívějšího stavu. True z kontroly neznamená, že starý klíč zůstal zachovaný. False zase `main` výslovně nepoužívá jako podmínku zastavení; další konfigurace pokračuje. Z toho nelze slíbit vždy úspěšné otevření DB nebo start všech funkcí.

Probe nemá vlastní mutex. Dvě současná volání nad stejným testovacím klíčem by se mohla ovlivnit; dokumentovaný produkční start ale obsahuje jednu přímou volací cestu. Jde o mez metody, nikoli o doložený incident.

<a id="calc-localdb-key-slot-selection"></a>

## Výběr klíče a slotů

**Referenční pravidlo:** `CALC-LOCALDB-KEY-SLOT-SELECTION`.

`DbEncryptionService` používá původní jméno `db_sqlcipher_key` pro slot 1. Další sloty mají příponu `_v2`, `_v3` a tak dále. Samotný helper pojmenování mapuje také sloty nejvýše 1 na původní jméno a nemá horní limit. Hledání nového slotu má samostatný limit 64. Ukazatel načtený z preferences kontroluje jen dolní mez, proto údaj 65 není automaticky opraven na 64.

Služba načte ukazatel nebo začne na 1. Čtení slotu při výjimce zkusí nejvýše třikrát; úspěšné null vrací okamžitě. Potom zkouší bezprostředně vyšší sloty a při první null hodnotě končí. Chyba vyššího read rovněž nenabídne hodnotu; nepřepisuje předchozího vybraného kandidáta. Tím lze zachytit osiřelý vyšší zápis po ztraceném ukazateli, ale nejde o zkoušení všech historických klíčů proti databázi.

Platný klíč má přesně 64 znaků z `0–9`, `a–f`, `A–F` a vrací se v malých písmenech. Neplatný formát, chyba vybraného čtení, dřívější značka vytvoření nebo vybraný slot vyšší než 1 vedou ve větvi bez použitelného klíče k hodnocení ztráty. Paměťový `klicBylZtracen` se při této větvi nastaví true a už se v instanci neresetuje. V prohledané produkční části nemá čtenáře, který by jím přepínal AppDatabase; ta rozhoduje podle souborových kontrol.

Nový klíč vzniká z 32 bajtů `Random.secure`, převedených na dvouznakové hex úseky. Před zápisem se hledá slot, který se skutečně vrátil jako prázdný bez chyby. Obsazené a nejisté kandidáty se přeskočí. Po detekované ztrátě hledání začíná výše, jinak od dosavadního kandidáta. Zápis až třikrát ověřuje read-back stejné hodnoty; chyby i neshoda mohou znamenat další pokus se stejným textem. Teprve potom se zkouší diagnostická značka a ukazatel.

Tento protokol nemá compare-and-swap ani společný lock více instancí. Podmínka prázdnosti platí v okamžiku příslušného read, nikoli jako trvalá rezervace slotu. Výchozí dvě pauzy u tří pokusů přidají nejvýše 800 ms samotného záměrného čekání, ale čtení nebo zápis pluginu nemá vlastní celkový timeout. Není to maximální doba otevření. Vyčerpané sloty nebo přetrvávající chyba mohou otevření přerušit.

## Odložené otevření a SQLCipher

`AppDatabase()` vytvoří `LazyDatabase`; samotný konstruktor ještě klíč ani soubor nečte. První požadavek spustí opener. Ten na Androidu čeká na knihovní workaround, nastaví resolver pro aktuální isolate, získá klíč a dokumentový adresář a připraví `glucobite.sqlite`.

Příprava předává některé operace přímo synchronnímu sqlite3. Není tedy správné označit celou přípravu za práci mimo hlavní isolate. Až vytvořené `NativeDatabase.createInBackground` používá DB isolate. Také ten dostane vlastní `isolateSetup`, protože resolver v původním isolate nenahrazuje jeho konfiguraci.

Worker setup nejdřív nastaví key pragma, vyžádá použitelnou cipher verzi a zkusí čtení schématu. Potom nastaví `journal_mode=WAL`, `synchronous=NORMAL` a `cache_size=-8000`. Chyba této části je jiná hranice než chyba před vytvořením background executor. Přípravný outer catch neawaituje budoucí worker setup jako část svého těla.

Verifier otevírá soubor pomocí knihovního defaultu sqlite3 `readWriteCreate`. Přes název „ověření“ proto není obecně bezúčinkovým read-only testem: při závodu a absenci může nový soubor vzniknout. To je popis knihovního kontraktu, nikoli úkon provedený při dokumentaci.

<a id="calc-localdb-open-recovery"></a>

## Rozhodovací tok přípravy souboru

**Referenční pravidlo:** `CALC-LOCALDB-OPEN-RECOVERY`.

Pomocné cesty jsou `<main>.sqlcipher-v1.tmp` a `<main>.plaintext-v1.bak`. Migrační storage značka `db_encrypted_v1=true` se načte na začátku, ale nepřeskakuje ověření souboru.

| Zjištěná situace | Současný postup | Významné omezení |
|---|---|---|
| Main chybí, temp jde ověřit klíčem | Temp přejmenuje na main, zkusí odstranit backup | Následně dál posuzuje soubor a zapisuje značku |
| Main chybí, použitelný temp není, backup existuje | Odstraní temp a přejmenuje backup na main | Samotný název backup neznamená ověřenou integritu |
| Main jde otevřít s klíčem | Ponechá jej, uklidí temp/backup, označí migraci | Neprovádí znovu export jen kvůli chybějící značce |
| Main je čitelný plaintext | Exportuje, ověří počty/integritu a vymění soubory | Selhání exportu/výměny vede na fresh recovery |
| Main nejde použít nebo po předchozích větvích chybí | Fresh recovery s vymazáním kurzorů | Staré řádky se do fresh souboru nekopírují |

Chyba čtení migrační značky se šíří před přípravou. Naopak zápis značky po dokončené plaintext výměně leží mimo catch exportu: jeho chyba nevyvolá nový fallback na prázdnou DB. Klíč, soubory, SQL a preferences netvoří společnou transakci.

### Převod plaintextu

Export nejdřív odstraní starý temp, ověří zdroj, zavolá `wal_checkpoint(TRUNCATE)`, sejme počty tabulek a `user_version`. Výsledek checkpointu dále nevyhodnocuje. Přes `ATTACH … KEY` a `sqlcipher_export` naplní šifrovaný soubor, přenese verzi, odpojí jej a po uzavření zdroje ověří cílovou integritu a počty. Toto ověření nepředstavuje porovnání každé hodnoty řádku. Seznam tabulek navíc vybírá `name NOT LIKE 'sqlite_%'`: `_` je jednoznakový wildcard, takže filtr vynechá i jméno jako `sqlitexdata`, nikoli pouze doslovný prefix `sqlite_`.

Výměna nejdřív odstraní starý backup a main sidecary, přesune main na backup a temp na main. Při selhání druhého rename zkusí backup vrátit, pokud main chybí. Ani tento pokus nevrací už smazané sidecary a může sám selhat. Přejmenování skupiny souborů není jedna atomická transakce. Pozdější chyba při mazání backup může přijít až po úspěšném přesunu nového main.

### Fresh recovery

Nejdřív se postupně odstraňuje třináct synchronizačních a watermark klíčů. První výjimka zastaví další mazání a již provedené kroky nevrátí. Pak se připraví nový šifrovaný temp, případný starý main projde odložením popsaným níže, odstraní se backup a temp se přesune na hlavní cestu. Ověření a značka přicházejí poté.

Nový základ pouze vytvoří a odstraní probe tabulku. Dvanáct deklarovaných aplikačních tabulek a samostatnou SQL karanténu cílového schématu 15 vytvoří až následující migrační strategie. Fresh recovery samo nevykonává pull ze serveru. Pokud se pozdější krok nepodaří, předchozí storage či souborové účinky nemají společný rollback.

## Karanténa má tři různé cesty

### Odložení nečitelného main

Nová archivní cesta končí `.necitelna-<epoch-ms>.bak`. Pokud je počet odpovídajících hlavních archivů menší než tři, nejdřív se přejmenují existující `-wal`, `-shm` a `-journal`, potom main. Do preferences se zkusí zapsat poslední cesta a čas. Vlastní přejmenování nemá skupinový rollback; přípony nebo main mohou po chybě skončit na různých místech.

**Jsou-li už alespoň tři hlavní archivy, current main a jeho sidecary se místo odložení zkusí odstranit.** Tato větev nezkoumá stáří ani prázdnost současné nečitelné DB. Neplatí pro ni tedy věta „starý soubor se vždy uchová 30 dnů“. Count zkoumá hlavní názvy, ne osiřelé sidecary; při chybě výpisu vrací 0. Jde o podmíněné chování dnešního zdroje, nikoli doklad události na telefonu.

<a id="calc-localdb-quarantine-retention"></a>

### Retenční úklid při startu

**Referenční pravidlo:** `CALC-LOCALDB-QUARANTINE-RETENTION`.

`main` spouští `KarantenaDb.uklidPoLhute` bez await. Nejde o přesný časovač třicátého dne. Čistý verdikt vyžaduje rozpoznané jméno, parsovatelný timestamp nejdříve od roku 2020 a ne z budoucnosti, stáří jména alespoň 30 dnů, známé mtime všech přítomných částí a nejnovější změnu také alespoň 30 dnů starou. Rovnost hranici splní. Čerstvý WAL, neznámé mtime nebo nejisté hodiny mazání zablokují. Vlastní předaná Duration má jiný práh bez dodatečné validační dolní meze. HodinyNesedi se vztahuje k razítku názvu před rokem 2020 nebo v budoucnosti. Budoucí mtime při výchozí kladné lhůtě vrátí souborJeCerstvy přes rozdíl časů; samostatná kontrola budoucnosti mtime zde není. Dostatečně záporná vlastní lhůta může tuto rozdílovou podmínku propustit.

Výpis bere v úvahu i osiřelé sidecary a sjednotí je na hlavní cestu. Chyba výpisu vrátí prázdný seznam; výsledek tedy nedokazuje absenci dat. Mazání postupuje přes sidecary k main a po každé části kontroluje nepřítomnost. Při zbývající nebo nejisté části zastaví danou skupinu. Výsledný počet znamená skupiny potvrzené jako nepřítomné po pokusu, nikoli záruku fyzického přepsání bajtů nebo počet odstranění provedených právě tímto callerem.

### Výslovný místní výmaz

`AuthRepositoryImpl.purgeLocalAccountData` vedle svého SQL výmazu a dalších kroků volá `smazNaZadostUzivatele`. Tato metoda používá stejné skupiny a pořadí, ale nečeká na věkovou lhůtu. Sama dialog nebo identitu neověřuje; podmínku uživatelské žádosti zajišťuje vnější tok. Běžné odhlášení a doložené přepnutí účtu tuto metodu v dané cestě nevolají.

Při kladném výsledném počtu může vzniknout záznam přes `NotificationCenter.record`; nejde o systémové zobrazení notifikace. Record umí chybu nebo třísekundový timeout potlačit, takže návrat nezaručuje trvalý historický zápis. Poslední cesta a čas v preferences se odstraňují až po zjištění nepřítomnosti všech příslušných částí. Tyto preference neurčují retenční stáří.

## Verze schématu a výmaz při změně účtu

`schemaVersion` je 15, což není číslo APK. `onCreate` čeká na `createAll` a potom na vlastní `customStatement(kSqlTabulkaKaranteny)`; karanténa není generovanou Drift tabulkou. Upgrade má nezávislé podmínky podle `from`; `to` v těle nečte. Drift 2.31.0 callback vyvolá při nerovnosti staré a nové verze včetně vyšší staré verze. Pro `from<15` navíc vytvoří samostatnou karanténu přes `CREATE TABLE IF NOT EXISTS`; pro `from>=15` žádná podmínka nepřidá krok. Callback sám nevolá `transaction`; otevírací kontext není příslibem společného rollbacku všech migračních příkazů. Schémata před 13 dostávají čtyři rescue sloupce a před 14 šest jídelních, pět snapshotových a jeden vlákninový. Helper kontroluje existenci názvu; neopraví sloupec téhož jména s jiným typem nebo defaultem. Starší větve v úplné referenci zahrnují další tabulky a označení dřívějších prostřiků jako smazaných/pending.

`beforeOpen` postupně provede jedenáct `CREATE INDEX IF NOT EXISTS`. Existující jméno zabrání nové tvorbě, ale samo neporovná definici. `wipeAllHealthData` ve své Drift transakci maže jedenáct tabulek včetně neodeslaných řádků a sync fronty. Veřejná potravinová cache zůstává. Tato transakce nemaže klíč, DB soubor, fotografie ani karantény; vnější účtový tok má další oddělené kroky.

`AppDatabase.forTesting(super.e)` může používat paměťový executor a obejít celou produkční přípravu. Historické testy těchto jiných cest proto nejsou dokladem otevření skutečné šifrované DB v dnešním prostředí.

<a id="appdb15-neodeslane-a-karantena"></a>

## Neodeslané položky a karanténa při změně serveru

Před změnou serveru nebo účtu aplikace potřebuje rozlišit, co už server zná a co stále existuje jen v telefonu. `pocetNeodeslanych` je společný zdroj počtů pro příslušné dialogy a účtovou pojistku. Samotný dotaz nepovoluje přepnutí a nic nezachraňuje nebo nemaže. Vyhodnocení konkrétní nabídky, potvrzovacího slova a čerstvá kontrola před úklidem jsou odpovědností volajícího.

### Co se skutečně sčítá

| Složka | Výběr a význam | Vstupuje do `blokujici` |
|---|---|---|
| Zdravotní tabulky | Sedm druhů: glykémie, dávky, události jídel, léčba hypo, tlak, HbA1c a váha; jen `pending`, `pending_update`, `deleted` | Ano |
| `sync_queue` | Všechny řádky, seskupené podle `entity_type`; i neznámý druh | Ano |
| Fotografie | Počet položek dvou front v preferencích; ne počet souborů ověřených na disku | Ano |
| Syai | Hodnoty souborové fronty za větším z DB a serverového kurzoru, při respektování hranice účtu | Ano |
| Diagnostika | Čekající změny `app_event_logs` se stejným stavovým filtrem | Ne; vede se zvlášť |

`blokujici = součet zdravotních počtů + součet všech operací fronty + fotky + syaiFronta`; `blokuje` je podmínka `blokujici > 0`. Jedna událost může mít řádek v tabulce i čekající operaci ve frontě. Číslo proto vyjadřuje součet položek a operací, nikoli počet různých zdravotních událostí. Součet neobsahuje deduplikaci. Český `popisCs` vypisuje známé zdravotní druhy a potom frontu, fotky a Syai, bez diagnostiky.

Počítání nebalí všechny zdroje do jedné transakce. Jednotlivé SQL dotazy, preference a souborová fronta se mohou mezi čteními změnit. SQL chyby se šíří k volajícímu. Fotovětev při výjimce použije náhradní počet 1; Syai také převede záporný/nejistý výsledek na 1. Tato jednička signalizuje překážku, ne prokázaný jediný záznam. Specifická chyba chybějící platformy při určování nepředaného adresáře Syai naopak tuto větev přeskočí. Předaný adresář tuto konkrétní větev nepotřebuje.

Fotohelper rozlišuje skutečné struktury. U fronty fotek jídel chybný JSON nebo jiný platný JSON než mapa přidá 1. U katalogu spočte `uploads`, pokud je to mapa či seznam; syntakticky platný JSON bez takové položky přidá 0. Chyba dekódování katalogu přidá 1. Ani tato metoda nepřezkoumá existenci obrázku nebo jeho odeslání.

### Živá data, zahození a oddělená karanténa

`zahodNeodeslane` nejprve zavolá převod Syai do DB a potom souhrn znovu načte. Návratový bool převodu zde nekontroluje; tento helper není sám o sobě dokladem úspěšného převodu všech hodnot. Jedna DB transakce pak maže čekající stavy ze sedmi zdravotních tabulek a diagnostiky a celou `sync_queue`. Následuje oddělená úprava preferencí fotografií. Soubory fotografií tato metoda sama nemaže. Vrací původní souhrn, nikoli ověřený rozdíl po smazání. Fotopreference, předchozí převod Syai a SQL nemají společný rollback.

Karanténa neodeslaných záznamů má vlastní tabulku `neodeslane_karantena`. Migrace cílového schématu 15 ji vytváří ručním SQL po deklarovaném Drift schématu; také upgrade z verze menší než 15 provede její `CREATE TABLE IF NOT EXISTS`. Živé tabulky se na tuto karanténu nepřejmenovávají. `wipeAllHealthData` maže živé tabulky, ale tuto samostatnou tabulku do seznamu DELETE nezahrnuje.

Každý řádek drží druh a klíč záznamu, čas události `cas_ms`, exportový JSON `data`, zdrojový otisk/server/nullable číslo účtu, cílový server/nullable klíč účtu, stav a čas vložení `vytvoreno_ms`. Oba časy jsou UTC epochové milisekundy a mají odlišný účel. Unikátní je trojice `(druh, klic, zdroj_otisk)`. Stejný zdrojový klíč pro jiný cílový server proto druhý INSERT automaticky neaktualizuje. Tabulka nemá vlastní pravidlo automatického stárnutí ani třicetidenní úklid `KarantenaDb`.

Vyšší tok `presunDoKaranteny` nejdřív vloží přenositelné záznamy v obalující DB transakci, pak ověří přítomnost požadovaných klíčů a až potom volá zahození živých neodeslaných. Toto pořadí a ověření patří vyššímu toku, ne jednotlivému `vlozDoKaranteny`. Nízká metoda používá `INSERT OR IGNORE` a návrat true odvozuje jen z růstu celkového COUNT před a po vložení. Sama nemá vlastní transakci, neověřuje JSON a při souběhu negarantuje přiřazení změny počtu konkrétnímu vložení.

`priradKarantenuUctu` nastaví dodaný klíč jen tam, kde přesně souhlasí `cil_server` a dosavadní `cil_ucet IS NULL`. Neověřuje skutečné přihlášení ani formát klíče. Nabídka přenosu vyšší vrstvy používá aktuální `origin|id` a stav `ceka`. `odmitniPrenosKaranteny` má naopak UPDATE bez WHERE: označí jako `odmitnuto` celou tabulku, nikoli jen aktuálně zobrazené řádky či účet. Data neodstraní. `smazZKaranteny` při `idcka=null` smaže vše; s výčtem smaže právě daná id v transakci a vrátí součet dotčených řádků. Prázdný výčet nic nemaže. Žádná z těchto nízkých metod sama nepotvrzuje úspěšný export nebo vědomý souhlas.

### Počet dávek pro upozornění u IOB

[Metoda počtu](../reference/mobile/mistni-databaze.md#symbol-168f69a5d310bda1) vypočte `od = UTC(ted) − okno` a vybere karanténní `druh='davky'`, `cas_ms >= od` a `stav != 'odmitnuto'`. Dolní mez je včetně rovnosti. Horní časová mez chybí, takže vyhovět může také budoucí řádek. Filtr neobsahuje účet, server ani cílovou identitu. `okno` samo nevaliduje; záporné okno by posunulo dolní mez do budoucnosti. Produkční widget dodává sdílené softwarové okno šesti hodin. Tato délka není lékařské doporučení ani přesná doba účinku jednotlivé dávky.

Každý vybraný JSON posoudí [samostatný predicate](../reference/mobile/mistni-databaze.md#symbol-69a3f9c8d5095d86). Prostřik vyřadí jen při `is_prime == true` nebo `== 1`. U řetězcového typu inzulinu používá malá písmena a sedm pojmenovaných rychlých typů, bez trim. Nečitelný/chybějící vnitřní objekt nebo null/neřetězcový typ konzervativně započte. Neznámý, prázdný nebo mezerami obalený textový typ vyřadí. Neověřuje jednotky dávky a nepřepočítává IOB.

Výstup je počet řádků; při zachycené chybě dotazu/průchodu vrací `-1` místo prohlášení, že je karanténa prázdná. Není to hodnota inzulinu v U. Karanténní řádky se tímto čtením do živého IOB nepřidávají; textové upozornění nezvyšuje návrh ani nemění výpočet. Skutečný IOB kalkulátor navíc vynechává budoucí živé dávky. Proto podobnost seznamu rychlých typů neznamená totožnost všech filtrů obou cest. Samostatný třísekundový čekací stav widgetu je jiný mechanismus než šestihodinový časový filtr dat.

### Ručně odvozené příklady

Následující příklady vysvětlují větve zdroje. Nebyly spuštěny jako program ani jako SQL test a nejsou klinickým ověřením.

| Syntetický vstup | Odvozený výsledek | Hranice významu |
|---|---|---|
| Jedna čekající dávka v živé tabulce, jedna související operace ve frontě, ostatní složky 0 | `blokujici=2`, `blokuje=true` | Dvě položky/operace mohou popisovat jedinou událost |
| Zdravotní tabulky, fronta, fotky i Syai 0; diagnostika 7 | `blokujici=0`, `blokuje=false`, `popisCs=''` | Diagnostika se vede zvlášť; objekt sám úklid nespouští |
| Fotojídla obsahují neplatný JSON, katalog má `uploads` jako prázdnou mapu | Fotohelper vrátí 1 | Pojistka nejistoty, nikoli potvrzená jediná fotografie |
| Katalog obsahuje platné `[]`, fotojídla chybí | Fotohelper vrátí 0 | Platná nesprávná struktura katalogu není v této větvi chyba dekódování |
| Dávka přesně na `ted−6h`, stav `ceka`, čitelný `fiasp`, bez prostřiku | Do počtu přispěje 1 | Rovnost dolní meze projde; počet není U |
| Dávka hodinu v budoucnosti, rychlý typ, stav `ceka` | Může přispět 1 | V tomto SQL není horní časová mez; IOB kalkulátor má jinou budoucí větev |
| Stejný čas, ale `stav='odmitnuto'` | SQL řádek do počtu nevybere | Odmítnutí data nemaže |
| Vnitřní `is_prime=true` nebo číslo 1 | Predicate false | Řetězec `"true"` ani `"1"` není tato podmínka |
| Nečitelný JSON nebo `insulin_type=null` | Predicate true | Konzervativní počet nepotvrzuje skutečný typ ani dávku |
| `insulin_type='Fiasp'` / `' fiasp '` | true / false | Používá se lowercase bez trim |
| `smazZKaranteny(idcka: [])` / `idcka:null` | Nic / všechny řádky | Ověření souhlasu a exportu musí předcházet mimo metodu |


## Co uvidí uživatel

V Moje data je pouze pasivní kladný údaj o dostupné velikosti karantény. Velikost je součet zjistitelných délek; nula může znamenat prázdno i nezjištěný obsah. Skrytý řádek tedy není potvrzením, že žádná odložená data neexistují. Text UI o 30 dnech nepopisuje čerstvější mtime, neznámé časy ani početní strop přípravné větve. Podrobný běžný průchod je v [účtu a vlastních datech](../uzivatel/ucet-a-data.md#nový-telefon-a-ztracený-klíč).

Při přechodu na nový telefon se přihlaste ke správnému serverovému účtu a ověřte dostupnou historii a účinné parametry. Samotná existence nového souboru nebo přihlašovací obrazovky nepotvrzuje vrácení všech starých záznamů. Pokud potřebujete zachránit neodeslaná data, nedělejte z pasivního údaje automatický závěr, že je lze z aplikace samoobslužně obnovit. Tato kapitola nedává příkaz k manipulaci s reálným klíčem nebo soubory.

## Knihovní a důkazní hranice

Výklad vychází z celých čtyř vlastních zdrojů a připnutých úseků přímých callerů. Knihovní smlouvy jsou ověřené v místních zdrojích Drift 2.31.0, FlutterSecureStorage 9.2.4, SharedPreferences 2.5.5, sqlite3 2.9.4 a sqlcipher_flutter_libs 0.6.8. Drift transakce se nevztahuje na soubory a trezor. Legacy SharedPreferences mění cache před platformním zápisem a vrací bool, který zdejší diagnostické zápisy nevyhodnocují. FlutterSecureStorage předává operace platformě; po vlastní mutaci mohou následovat další knihovní kroky. Z těchto smluv neplyne stav konkrétního telefonu.

Chybové helpery nahrazují úseky 64 hex znaků textem `[REDACTED]`; nejde o úplné odstranění cest, osobních údajů, kratších tokenů nebo stacků. Názvy storage položek v této kapitole jsou identifikátory z kódu, nikoli skutečné hodnoty klíčů.

Při tvorbě dokumentace nebyla aplikace, SQLCipher, DB soubor, WAL, secure storage, preference, test ani plugin spuštěn nebo otevřen. Syntaxe se znovu neparsovala; převzatá inventura shodného snímku má 75 vlastních jednotek. Následující situace jsou konkrétní ruční odvození a mají status **NOT_EXECUTED**. Datované doklady sestavení a instalace mají vlastní rozsah v [matici vydání](../zmeny/vydani.md); nejsou novým ověřením zdejší obnovy na telefonu.


## Neprovedené modelové situace

Všech 75 příkladů má stav **NOT_EXECUTED**. Čísla, názvy cest a chyby jsou syntetické; tabulka je čtenářský popis očekávání podle zdroje, nikoli výsledek testů. Žádný příklad nebyl importem nebo voláním aplikace ověřen.

| Příklad a vlastní jednotka | Syntetické podmínky | Ručně odvozené očekávání | Mez |
|---|---|---|---|
| <a id="localdb-example-01"></a>**1. Služba bez storage I/O při konstrukci**<br>`DbEncryptionService` | Nová služba s výchozími argumenty. | Má pauzu 400 ms a klicBylZtracen=false; klíč dosud není načten. | Dostupnost trezoru se z konstrukce neodvozuje. |
| <a id="localdb-example-02"></a>**2. Nulová pauza**<br>`DbEncryptionService.new` | Injected storage S; pauzaMeziPokusy=Duration.zero. | Odkazuje na S a retry později nečeká 400 ms. | Storage operace přesto mohou čekat libovolně dlouho. |
| <a id="localdb-example-03"></a>**3. Jména slotů**<br>`DbEncryptionService.nazevSlotu` | slot=0,1,2,65. | 0 a 1 → db_sqlcipher_key; 2 → db_sqlcipher_key_v2; 65 → db_sqlcipher_key_v65. | Helper sám nevynucuje limit 64. |
| <a id="localdb-example-04"></a>**4. Obnovení osiřelého vyššího slotu**<br>`DbEncryptionService.getOrCreateKeyHex` | Prefs aktivní slot 1; slot 1 prázdný; slot 2 má syntetický validní 64hex text; slot 3 je null. | Zvolí slot 2, vrátí lowercase text a pokusí se uložit ukazatel 2; nový klíč negeneruje. | Nezkouší tím, zda slot 2 otevře konkrétní starou DB; do příkladu nepatří skutečný klíč. |
| <a id="localdb-example-05"></a>**5. Jeden generovaný bajt**<br>`DbEncryptionService.getOrCreateKeyHex.@callback:1` | Index _=7; syntetický výsledek random.nextInt(256) je 15. | Callback vrátí int 15; index sám výsledek neurčuje. | Nejde o provedený ani reprodukovatelný kryptografický random test. |
| <a id="localdb-example-06"></a>**6. Dvouznakový hex bajtu**<br>`DbEncryptionService.getOrCreateKeyHex.@map:1` | byte=15 ze syntetického 0..255 zdroje. | Vrátí 0f; při byte=0 vrátí 00. | Samotná map closure nevynucuje bajtový rozsah. |
| <a id="localdb-example-07"></a>**7. Vyčerpaný prostor slotů**<br>`DbEncryptionService._najdiPrazdnySlot` | od=65. | Nenajde kandidáta v intervalu nejvýše 64 a vyhodí StateError. | Žádné přepsání obsazeného slotu touto větví. |
| <a id="localdb-example-08"></a>**8. Úspěšně prázdný read**<br>`DbEncryptionService._ctiSOpakovanim` | První read(klic) vrátí null. | Vrátí _Cteni.hodnota(null) hned; další dva pokusy a pauzy neprovede. | Null je úspěšné čtení, nikoli zachycená chyba. |
| <a id="localdb-example-09"></a>**9. Persistovaná hodnota a ztracené ověření**<br>`DbEncryptionService._zapisOverene` | První write uspěje, první read-back vyhodí chybu; druhý write/read stejné hodnoty uspěje. | Opakuje stejný text a po druhém shodném read-back skončí. | První mutace se nevrací a nejde o atomickou transakci s kontrolou prázdnosti. |
| <a id="localdb-example-10"></a>**10. Záporná Duration**<br>`DbEncryptionService._pockej` | _pauza=Duration(milliseconds:-1). | Podmínka kladné pauzy neprojde, helper nečeká Future.delayed. | To nevypíná čekání volané storage metody. |
| <a id="localdb-example-11"></a>**11. Ukazatel nad rozsahem**<br>`DbEncryptionService._nactiAktivniSlot` | Preferences getInt aktivního slotu vrátí 65. | Vrátí 65; neklesne automaticky na 64. | Omezení hledání slotů nastane jinde. |
| <a id="localdb-example-12"></a>**12. Bool false po zápisu ukazatele**<br>`DbEncryptionService._ulozAktivniSlot` | setInt(slot=2) vrátí false bez výjimky. | Metoda dojde do konce bez potvrzení trvalého zápisu. | Není důkaz, že další proces opravdu přečte ukazatel 2. |
| <a id="localdb-example-13"></a>**13. Existující nulová diagnostická hodnota**<br>`DbEncryptionService._klicTuUzByl` | Prefs created-at je int 0, nikoli null. | Vrátí true, protože testuje přítomnost hodnoty. | Nejde o validaci věrohodnosti timestampu. |
| <a id="localdb-example-14"></a>**14. Nejstarší značka se nepřepisuje**<br>`DbEncryptionService._oznacZeKlicExistuje` | created-at už obsahuje 1600000000000. | Ponechá dřívější hodnotu a nevolá nový setInt. | Značka nemusí být skutečným historickým datem prvního vytvoření klíče. |
| <a id="localdb-example-15"></a>**15. Opakovaná stopa ztráty**<br>`DbEncryptionService._zapisZtratu` | Dvě volání s různými nynějšími časy. | Druhý pokus přepíše lost-at čas novým časem. | Bool zápisu ani potlačená chyba nezaručují trvalou stopu. |
| <a id="localdb-example-16"></a>**16. Přesná migrační značka**<br>`DbEncryptionService.isMigrationMarkedComplete` | Storage hodnota TRUE, true nebo null. | Jen přesný text true vrací true, ostatní false. | Read výjimka není false fallback; propaguje. |
| <a id="localdb-example-17"></a>**17. Značka zapsána, ověření selže**<br>`DbEncryptionService.markMigrationComplete` | write true uspěje a následný read vyhodí chybu. | Metoda chybu propaguje, přesto mohl zápis zůstat uložený. | Není zde retry 3 ani vrácení předešlé hodnoty. |
| <a id="localdb-example-18"></a>**18. Dílčí smazání kurzorů**<br>`DbEncryptionService.clearSyncCursorsForFreshResync` | Ze 13 delegovaných delete třetí vyhodí výjimku. | První dva už mohou být odstraněné, další se nezpracují a chyba propaguje. | Nejde o provedený plný pull nebo rollback celého seznamu. |
| <a id="localdb-example-19"></a>**19. Read-result s chybou**<br>`_Cteni` | Objekt vytvořený _Cteni.chyba(E). | hodnota je null a chyba je E; objekt chybu pouze nese. | Caller musí rozlišit úspěšné null od chybového null. |
| <a id="localdb-example-20"></a>**20. Prázdný slot jako hodnota**<br>`_Cteni.hodnota` | _Cteni.hodnota(null). | hodnota=null a chyba=null. | Konstruktor nečte trezor. |
| <a id="localdb-example-21"></a>**21. Nenulový error carrier**<br>`_Cteni.chyba` | _Cteni.chyba(StateError se syntetickým popisem). | Uloží Object, hodnota=null; sám nevyhodí tento StateError. | Text erroru se tím nestává bezpečným pro všechny logy. |
| <a id="localdb-example-22"></a>**22. Statická retenční služba**<br>`KarantenaDb` | Pouze odkaz na KarantenaDb.lhutaVychozi. | Lze získat Duration 30 dnů bez otevření souboru nebo instance třídy. | Abstract final třída zde není background timer. |
| <a id="localdb-example-23"></a>**23. Přesná třicetidenní hranice**<br>`KarantenaDb.vyhodnot` | cesta=/synteticka/db.necitelna-1600000000000.bak; zmenenoMs=1600000000000; nyniMs=1602592000000. | Vrátí VerdiktUklidu.smazat, protože obě stáří se rovnají 30 dnům. | Je to verdikt, nikoli vykonaný delete; nenaznačuje skutečné soubory. |
| <a id="localdb-example-24"></a>**24. Dílčí velikost a chyba délky**<br>`KarantenaDb.velikostBajtu` | Syntetická skupina: main 100 B, wal délka vyhodí chybu, shm chybí, journal 20 B. | Součet dostupných délek může být 120 B. | Kladné číslo není potvrzená úplná velikost ani čitelnost obsahu. |
| <a id="localdb-example-25"></a>**25. Staré jméno, čerstvý WAL**<br>`KarantenaDb.uklidPoLhute` | Název starý 40 dnů; nejnovější mtime skupiny staré 1 den; lhuta 30 dnů. | Skupina se pro souborJeCerstvy nemaže a nezvýší count. | Plánovaný úklid používá jednou zachycené now a není přesný denní timer. |
| <a id="localdb-example-26"></a>**26. Výslovné odstranění čerstvé skupiny**<br>`KarantenaDb.smazNaZadostUzivatele` | Potvrzený vnější purge zavolá s duvod=synteticka-zadost; nalezený archiv je starý den. | Metoda nepoužije 30denní filtr a zkusí odstranit všechny nalezené skupiny. | Helper sám potvrzovací dialog nekontroluje; pořadí mazání může částečně selhat. |
| <a id="localdb-example-27"></a>**27. Osiřelý sidecar**<br>`KarantenaDb.soubory` | Adresář obsahuje pouze /synteticka/a.necitelna-1600000000000.bak-wal. | Seznam obsahuje jednu File hlavní cesty bez -wal, i když main neexistuje. | Seznam neotevírá SQLite a nepředstavuje zachované hlavní řádky. |
| <a id="localdb-example-28"></a>**28. Čtyři části**<br>`KarantenaDb._vsechnyCasti` | cestaHlavniho=/synteticka/a.bak. | Vrací postupně cesta-wal, cesta-shm, cesta-journal a nakonec hlavní cestu; při /synteticka/a.bak jsou přípony připojené za .bak. | Samotná funkce nepotvrzuje existenci cest. |
| <a id="localdb-example-29"></a>**29. Neznámá existence**<br>`KarantenaDb._neco` | FileSystemEntity.type pro cestu vyhodí chybu. | Vrátí true, aby nejistotu nepovažoval za bezpečně zjištěnou nepřítomnost. | Nemusí to znamenat běžný File nebo úspěšný přístup. |
| <a id="localdb-example-30"></a>**30. Neznámý mtime části**<br>`KarantenaDb._nejnovejsiZmenaMs` | Main lze statovat, existující WAL lastModified selže. | Vrátí null místo použití jen starého main času. | Bez známého času skupiny retenční verdikt mazání nepovolí. |
| <a id="localdb-example-31"></a>**31. Sidecar po delete stále existuje**<br>`KarantenaDb._smazCelouKarantenu` | První sidecar má delete chybu a následná _neco je true. | Vrátí false a nepokračuje k main souboru. | Dřívější části jiného pořadí mohou být odstraněny; neexistuje skupinový rollback. |
| <a id="localdb-example-32"></a>**32. Zbytkový WAL brání smazání prefs**<br>`KarantenaDb._uklidZaznamVPrefs` | Prefs ukazuje main path, main chybí a -wal zůstává. | Cestu a čas v prefs ponechá. | Neprokazuje obnovitelnost WAL nebo správný klíč. |
| <a id="localdb-example-33"></a>**33. Historická stopa bez systémové notifikace**<br>`KarantenaDb._zapisStopu` | pocet=2 a duvod=synteticky-uklid. | Volá NotificationCenter.record se stopou úklidu, nikoli systémové show. | Record může chybu/timeout potlačit; návrat není potvrzením trvalé stopy. |
| <a id="localdb-example-34"></a>**34. Neznámý čas jako enum výsledek**<br>`VerdiktUklidu` | vyhodnot se známým starým jménem, zmenenoMs=null. | Výsledek zmenaNezjistena je jiný než smazat. | Enum neobsahuje žádné vlastní mazací tělo. |
| <a id="localdb-example-35"></a>**35. Reset není odemčení staré DB**<br>`SecureStorageRecovery` | Dvě health read výjimky a následná úspěšná write probe. | Služba může odstranit tři auth položky a vrátit true; neověřila starý DB klíč. | Konkrétní čitelnost staré DB řeší až jiný tok. |
| <a id="localdb-example-36"></a>**36. Výchozí recovery objekt**<br>`SecureStorageRecovery.new` | storage=null, výchozí Duration. | Použije výchozí FlutterSecureStorage a pauzu 400 ms bez úvodního read. | Konstrukce není potvrzením zdravého keychainu. |
| <a id="localdb-example-37"></a>**37. Úvodní read vrátí null**<br>`SecureStorageRecovery.zkontrolujAObnov` | První health read vrátí null bez výjimky. | zkontrolujAObnov vrátí true a nespustí reset ani write probe. | Null na sentinel klíči nedokazuje dostupnost všech ostatních položek. |
| <a id="localdb-example-38"></a>**38. Probe delete selže po shodě**<br>`SecureStorageRecovery._daSeZasePsat` | Write a read vrátí stejný syntetický timestamp; následný delete vyhodí chybu. | Verdikt zůstane true; probe může zůstat uložená. | Dvě paralelní probe mohou sdílený klíč přepsat, bez tvrzení pozorovaného incidentu. |
| <a id="localdb-example-39"></a>**39. Resetová stopa před neúspěšným úklidem**<br>`SecureStorageRecovery._zapisPriznakResetu` | Zápis reset-at uspěje, pozdější reset storage selže. | Stopa může existovat i při konečném false ze zkontrolujAObnov. | Stopa není důkazem dokončené opravy nebo obnovy dat. |
| <a id="localdb-example-40"></a>**40. Produkční DB objekt ještě není otevřený**<br>`AppDatabase` | Pouze AppDatabase(), žádná DB operace. | Vzniká lazy executor; stav klíče a souboru není tímto úkonem doložený. | Nedokládá se tím přítomnost 12 fyzických tabulek konkrétní instalace. |
| <a id="localdb-example-41"></a>**41. První pozdější SELECT**<br>`AppDatabase.new` | Po konstrukci přijde první čtecí požadavek. | Teprve otevírací infrastruktura začne získávat klíč a připravovat soubor. | Příprava může selhat před provedením tohoto SELECT. |
| <a id="localdb-example-42"></a>**42. Paměťový test executor**<br>`AppDatabase.forTesting` | AppDatabase.forTesting s hypotetickým NativeDatabase.memory(). | Použije předaný executor a nevolá produkční _openConnection. | Žádný NativeDatabase se v této práci nevytváří; nejde o důkaz SQLCipher souborového toku. |
| <a id="localdb-example-43"></a>**43. Verze schématu**<br>`AppDatabase.schemaVersion` | Čtení schemaVersion. | Vrátí 15 bez dotazu na skutečný soubor. | Nejde o APK1.36 nebo výsledek runtime migrace. |
| <a id="localdb-example-44"></a>**44. Získání strategie**<br>`AppDatabase.migration` | Pouze čtení migration getteru. | Vrátí tři callbacky; onCreate/onUpgrade/beforeOpen ještě nevykonal SQL. | Konstrukce strategie není dokončením otevření. |
| <a id="localdb-example-45"></a>**45. Nový Drift soubor**<br>`AppDatabase.migration.@onCreate:1` | OnCreate dostane syntetický Migrator m. | Jeho tělo postupně awaituje m.createAll() a vytvoření samostatné SQL karantény. | Úspěch závisí na skutečném migrátoru; tento scénář není spuštěn. |
| <a id="localdb-example-46"></a>**46. Upgrade ze schématu 12**<br>`AppDatabase.migration.@onUpgrade:1` | from=12,to=15. | Splní větve <13, <14 a <15 včetně vytvoření karantény; <12 update dřívějších prostřiků neprovede. | to se v těle nepoužívá; nejde o srovnání obsahu staré a nové DB. |
| <a id="localdb-example-47"></a>**47. Znovu otevřená DB s indexy**<br>`AppDatabase.migration.@beforeOpen:1` | Pojmenované indexy již existují. | CREATE INDEX IF NOT EXISTS je znovu nevytvoří, ale příkazy se vyvolají. | Stejné jméno není porovnáním definice indexu. |
| <a id="localdb-example-48"></a>**48. Sloupec téhož jména jiného typu**<br>`AppDatabase._pridatSloupecPokudChybi` | PRAGMA vrátí name shodné s column.$name, jiný type. | Helper ALTER neprovede. | Name-only idempotence neopraví jiný typ, default nebo NULL omezení. |
| <a id="localdb-example-49"></a>**49. Neshodný název**<br>`AppDatabase._pridatSloupecPokudChybi.@any:1` | r.data["name"]=fiber_g; column.$name=kcal. | Predicate vrátí false. | Žádný ALTER nebo přístup k řádkovým hodnotám v této closure. |
| <a id="localdb-example-50"></a>**50. Výmaz včetně pending řádků**<br>`AppDatabase.wipeAllHealthData` | Místní tabulky obsahují pending glykemii a veřejnou potravinovou cache. | Transakční výmaz zahrne glykemii/syncQueue, veřejné potraviny ponechá. | Sám neodstraňuje fotografie, karantény ani klíč a nevykonává serverový DELETE. |
| <a id="localdb-example-51"></a>**51. Chyba pátého delete**<br>`AppDatabase.wipeAllHealthData.@transaction:1` | Pátý SQL delete v transaction callbacku vyhodí chybu. | Další mazání se nevolá, chyba jde do Drift transaction; rollback patří vnější infrastruktuře. | Nejde o rollback souborů nebo prefs z jiných kroků AuthRepository. |
| <a id="localdb-example-52"></a>**52. Odložená factory**<br>`_openConnection` | Zavolat jen _openConnection bez ensureOpen. | Vrátí LazyDatabase, vlastní opener ještě neběží. | Neprovádí se žádný reálný helper v této dokumentační práci. |
| <a id="localdb-example-53"></a>**53. Selhání získání klíče**<br>`_openConnection.@LazyDatabase:1` | getOrCreateKeyHex během openeru vyhodí StateError. | Opener rediguje/loguje chybu a rethrow; background executor se ještě nevytvoří. | Pozdější chyby již vytvořeného worker setupu jsou jiná hranice. |
| <a id="localdb-example-54"></a>**54. Chybějící cipher_version ve workeru**<br>`_openConnection.@LazyDatabase:1.@setup:1` | Key pragma projde, _requireSqlCipher selže. | Setup nepokračuje k WAL/NORMAL/cache, loguje redigovanou chybu a rethrow. | Není to úspěšně otevřená DB ani nová instalace. |
| <a id="localdb-example-55"></a>**55. Jiná platforma než Android**<br>`_configureSqlCipherForCurrentIsolate` | Platform.isAndroid=false. | Resolver override v tomto helperu neprovede. | Nevyvozuje se tím existence nebo neexistence SQLCipher na daném systému. |
| <a id="localdb-example-56"></a>**56. Pouze syntetický klíčový placeholder**<br>`_keyPragma` | keyHex je v textu označen jako SYNTHETICKY_HEX_64; nikoli skutečný storage obsah. | Helper pouze sestaví SQL řetězec; sám formát ani čitelnost DB neověří. | Placeholder není validní runtime klíč a žádné SQL se nevykoná. |
| <a id="localdb-example-57"></a>**57. Prázdná verze knihovny**<br>`_requireSqlCipher` | PRAGMA cipher_version vrátí první hodnotu s pouhými mezerami. | Po trim je prázdná, vyhodí StateError. | Není zde integrity_check nebo porovnání zdravotních dat. |
| <a id="localdb-example-58"></a>**58. Značka true, ale soubor nečitelný**<br>`_prepareEncryptedDatabase` | Storage marker=true; main existuje, keyed i plaintext ověření selžou. | Marker neobejde souborové ověření; kód zvolí fresh recovery. | Značka sama nechrání původní obsah před limitní větví karantény. |
| <a id="localdb-example-59"></a>**59. Stejné počty, změněná hodnota**<br>`_exportPlaintextDatabase` | Syntetická kopie má stejné tabulky a počty, integrity_check=ok, ale jinou jednu hodnotu. | Početní porovnání samo rozdíl hodnot neodhalí. | Tvrzení neříká, že sqlcipher_export takovou změnu skutečně způsobil. |
| <a id="localdb-example-60"></a>**60. Druhý rename selže**<br>`_replaceWithEncryptedFile` | Main již přesunut na backup; temp→main vyhodí chybu, main stále chybí. | Zkusí backup→main a chybu propaguje. | Předchozí odstranění sidecarů se tím nevrací a restore rename může také selhat. |
| <a id="localdb-example-61"></a>**61. Fresh DB bez historických řádků**<br>`_recoverWithFreshDatabase` | Nečitelný main a dostupný nový klíč; všechny kroky úspěšné. | Kurzor se vymaže, vznikne čerstvý soubor, starý se podle limitu odloží/odstraní; staré řádky se nekopírují. | Budoucí pull je jiný krok a nemůže obecně vrátit nikdy neodeslaný záznam. |
| <a id="localdb-example-62"></a>**62. Probe neznamená aplikační schéma**<br>`_createFreshEncryptedDatabase` | Nový pracovní soubor projde CREATE a DROP probe tabulky. | Šifrovaný základ se ověří, ale deklarované Drift tabulky a samostatnou karanténu cílového schématu vytvoří pozdější migrační strategie. | Nejde o provedený pull ani doklad hotové UI. |
| <a id="localdb-example-63"></a>**63. Potlačená ověřovací chyba**<br>`_canOpenEncrypted` | Verifier vyhodí chybu; logFailure=false. | Vrátí false bez místního chybového logu této větve. | Nerozliší příčinu a verification open není knihovně read-only. |
| <a id="localdb-example-64"></a>**64. Dispose výjimka v plaintext testu**<br>`_canOpenPlaintext` | Try tělo již zamýšlí vrátit false, dispose ve finally selže. | Finally výjimka může bool návrat překrýt a propagovat. | False není univerzální záruka, že helper žádnou výjimku nemůže dát. |
| <a id="localdb-example-65"></a>**65. Bez kontroly počtů**<br>`_verifyEncryptedDatabase` | expectedTableCounts=null a schema/integrita/key kontroly projdou. | Verifier skončí bez _readUserTableCounts porovnání. | Nejde o důkaz úplnosti původních tabulek nebo řádků. |
| <a id="localdb-example-66"></a>**66. Whitespace v integrity výsledku**<br>`_requireIntegrity` | První integrity text je " ok ". | Bez trim se s ok nerovná, StateError. | Skutečná SQLite odpověď se zde nevytváří ani nečte. |
| <a id="localdb-example-67"></a>**67. Identifikátor s uvozovkou**<br>`_readUserTableCounts` | Název syntetické tabulky je a"b, počet 7. | V count SQL zdvojí vnitřní uvozovku a do mapy uloží původní jméno s hodnotou 7. | Neprovádí obecný SQL parser ani důkaz identity pacienta. |
| <a id="localdb-example-68"></a>**68. Prázdné pragma řádky**<br>`_readIntPragma` | db.select vrátí prázdnou kolekci. | Vrátí 0. | Fallback0 se nesmí zaměnit za potvrzení čerstvě vytvořené verze konkrétního souboru. |
| <a id="localdb-example-69"></a>**69. Stejná suma, jiná tabulka**<br>`_sameCounts` | expected={a:2}, actual={b:2}. | Vrátí false i při stejné délce mapy a stejné sumě2. | Naopak stejný počet nezaručuje shodné hodnoty v a. |
| <a id="localdb-example-70"></a>**70. Apostrof v cestě**<br>`_escapeSqlString` | value=/synteticka/O'Brien.db. | Vrátí /synteticka/O''Brien.db. | Vnější SQL apostrofy přidává caller; nejde o shell escaping. |
| <a id="localdb-example-71"></a>**71. Omezená redakce**<br>`_redactDbError` | Text obsahuje syntetických 64 znaků a a vedle toho kratší osobní popis. | 64hex úsek se nahradí [REDACTED], ostatní text tímto regexem zůstává. | Nepoužívá se skutečný klíč a nejde o úplnou redakci stacku/cesty. |
| <a id="localdb-example-72"></a>**72. Naplněný početní limit**<br>`_odlozNecitelnouDb` | _pocetKaranten vrátí 3, current main obsah může být neprázdný. | Větev zkusí odstranit current sidecary a main místo vytvoření čtvrtého archivu. | Nečeká 30 dnů ani nezkoumá prázdnost; zdrojový podmíněný nález, nikoli pozorovaný incident. |
| <a id="localdb-example-73"></a>**73. Osiřelé sidecary v limitu**<br>`_pocetKaranten` | Adresář má dva odpovídající main archivy a tři osiřelé -wal. | Count hlavních archivů je 2, osiřelé -wal samy limit nezvyšují. | Selhání výpisu se mapuje na 0 a může změnit další větev. |
| <a id="localdb-example-74"></a>**74. Druhá sidecar chyba**<br>`_deleteSidecars` | -wal delete uspěje; -shm delete vyhodí chybu. | -journal už helper nezpracuje a chyba propaguje. | Předchozí smazaný -wal se nevrátí. |
| <a id="localdb-example-75"></a>**75. Soubor zmizí mezi exists a delete**<br>`_deleteIfExists` | exists=true; jiný účastník odstraní cestu před delete. | Výsledná FS chyba se bez lokálního catch šíří. | Samotný helper neposkytuje lock nebo bezpečný fyzický přepis. |
