# Obnova dat a návrat do provozu

[První migrační kroky a ztráty při návratu](../technika/migrace-zaklad-0001-0005.md): downgrade odstraňuje tabulky nebo sloupec; není obnovou zálohy.

[Provoz](README.md) · [Zálohy](zalohy.md) · [Synchronizace](../technika/synchronizace.md) · [Souhlasy](../technika/souhlasy.md)

Vlastník: správce databáze a provozu. Vydání: [snímek V1](../zmeny/vydani.md). Stav: ověřen popis skutečných skriptů a závislostí. **Nová zkouška obnovy v oddělené sestavě dosud neproběhla.** Níže je postup a přejímací scénář; není to potvrzení připravenosti konkrétního serveru.

Nový [projektový pokus s Pi a USB zálohou](../instalace/raspberry-pi-a-usb-zalohy.md#sd-karta-obnova-a-budouci-ssd) dokládá podle návodu vytvoření archivů a jejich omezenou kontrolu. Nepředstavuje úplnou obnovu z fyzické flashky, obnovení `data/` ani dokončený přechod SD → SSD. Starší emulované obnovovací pokusy a nynější provozní přejímka mají vlastní rozsah; neuzavírají se samotným listováním dumpu.

## Rozhodnutí před prvním zápisem

Určete, zda obnovujete data do téhož PostgreSQL clusteru, nebo vytváříte nový cluster. Sepište čas zálohy a nejnovější dochovaný deník odvolání, odpovídající uploady, případný registr modelů, použité šifrovací klíče a verzi kódu/schématu. Zjistěte, jaké novější změny uživatelů by obnovení staré DB nahradilo a jak naložíte s neodeslanými změnami telefonu.

Obnova šifrovaných hodnot potřebuje klíč, kterým byly opravdu zašifrovány. Nový náhodný `CREDENTIALS_ENCRYPTION_KEY` nebo `DATA_ENCRYPTION_KEY` je nerozšifruje. JWT klíč, klíče dat/připojení, heslo zálohy a podpis mobilní aplikace mají různé účely. Uchovávejte jejich identifikaci a postup obnovy odděleně; neprovádějte souhrnnou „rotaci všeho“ jako součást obnovy.

## Izolovaná zkouška

Zkušební sestava musí mít vlastní databázi, datový adresář, adresy a konfiguraci, bez spojení na pacientské účty, senzory a doručovací služby. Použijte syntetický účet se známým počtem událostí, poznámkou, přílohou, fotografií, souhlasem a jeho následným odvoláním. `scripts/restore.sh` není cvičný nástroj: používá pevné produkční názvy kontejneru a databáze a databázi zahazuje.

Přejímací scénář:

1. Vložte syntetická data, zaznamenejte přesné počty, obsah a referenční časy, vytvořte sadu. Po ní proveďte odvolání souhlasu a smazání dalšího syntetického účtu, aby vznikla situace novějšího deníku než DB.
2. Ověřte kompresi a soupis archivů. Při šifrované variantě ověřte dešifrování celého obsahu. Připravte prázdnou oddělenou DB se zastaveným aplikačním procesem.
3. Importujte SQL s `ON_ERROR_STOP=1` a kontrolou návratového kódu celé pipeline. Obnovte odpovídající přílohy do odděleného datového adresáře. Nevyhodnocujte úspěch pouze podle nenulového počtu řádků; musí souhlasit očekávané počty, vazby a obsah.
4. Obnovte původní šifrovací klíče testovací sestavy a ověřte čtení konkrétního souboru a šifrovaného pole. Zkontrolujte migrační revizi proti kódu. Automatický startup umí migraci spustit, proto jej nepouštějte před rozmyšlením cílové verze.
5. Před výzkumným exportem přehrajte nejnovější deník a ověřte blokaci obnoveného smazaného účtu, potlačení tréninku a zrušení připojení/tokenu v odpovídajících větvích. Jiná odvolání řešte podle výsledku ručně.
6. Ověřte health/readiness/ops, přihlášení, deník, detail přílohy, výpočet, report i odvolání odkazu. Na novém clusteru ověřte také pořadí synchronizace a příjem nového zápisu klientem s uloženým starým kurzorem.
7. Uložte verze, otisky sady, přesné kroky, časy obnovy a výsledky. Teprve tento záznam může doložit zkoušku obnovy; tento text ji nenahrazuje.

## Co dělá existující restore.sh

Skript vezme jednu cestu k `.sql.gz`, ověří existenci a gzip a vyžádá dvě textová potvrzení `yes`. Druhé se ptá na zastavený backend; **sám jeho zastavení neověří ani neprovede**. Potom ukončí připojení k pevně pojmenované DB, provede `DROP DATABASE`, `CREATE DATABASE` a import přes `psql -v ON_ERROR_STOP=1`.

Při chybě importu může zůstat částečně naplněná DB. Nespouštějte nad ní aplikaci jen proto, že vytvoření databáze uspělo. Obnovovací zásah pokračuje od určení příčiny a nové prázdné cílové DB. Při úspěchu skript vypíše další kroky; automaticky neobnoví uploady, modelový registr, klíče, deník ani epochu.

Přílohový archiv je už gzip tar, tedy se rozbaluje právě jednou. Kombinace předchozího `zcat` s následným `tar -z` by jej zpracovala jako gzip dvakrát. Stejné razítko DB a uploadů identifikuje sadu; neodstraňuje případnou nekonzistenci souborů měněných během jejího pořizování.

Výpis restore.sh uvádí příklad docker exec pro obnovu uploads do kontejneru glucobite. Do zastaveného kontejneru jej nelze použít. Pro obnovu při stále zastavené aplikaci připravte zkontrolované servisní prostředí nebo hostitelské rozbalení do správného odděleného bind mountu; kvůli taru nespouštějte bez rozmyslu startup s migracemi a plánovanými úlohami. [Souvislý obnovovací průchod](backup-obnova-pruchod.md) uvádí pořadí i zbývající provozní zkoušku.

<a id="denik-odvolani-a-smazanych-uctu"></a>
## Deník odvolání a smazaných účtů

Živý `erasure_ledger.jsonl` je v nadřazené složce uploadů. Pokud přežil, nepřepisujte jej starší kopií z archivu. Kopii rozbalte vedle, případně připravte sloučený soubor a předejte explicitní cestu. Chybějící deník může znamenat, že dosud nevznikla událost, nebo že se ztratil; samotná absence nerozhodne mezi těmito možnostmi.

Příkazy níže patří do **již izolovaného servisního prostředí backendu**, pracovní adresář `backend`, nakonfigurovaná cílová DB a cesta ke správnému deníku. Nespouštějí síťovou aplikaci ani její startup; používají její modely a nastavení. Zástupnou cestu nahraďte konkrétní cestou uvnitř této sestavy.

```bash
python -m scripts.prehraj_denik_odvolani --denik /cesta/ke/sloucenemu-deniku.jsonl
python -m scripts.prehraj_denik_odvolani --denik /cesta/ke/sloucenemu-deniku.jsonl --zaloha --ostre
python -m scripts.prehraj_denik_odvolani --denik /cesta/ke/sloucenemu-deniku.jsonl
```

První a třetí příkaz bez `--zaloha` jen vyhodnotí stav. Prostřední vytvoří v DB pomocné tabulkové kopie a provede opravu. Samotné `--zaloha` **už zapisuje pomocné tabulky**, i bez `--ostre`; neoznačujte takové spuštění jako zcela bez zápisu. `--ostre` bez `--zaloha` CLI odmítá.

Po kontrole očekávejte prázdné `potlacit` a `zablokovat_ucty`; zvlášť vyřešte `vadne_radky` a `jina_odvolani_k_rucni_kontrole`. Návratový kód 0 sám neznamená, že jsou tyto seznamy prázdné. Odvolání tréninku se přenáší do potlačení; obnovený smazaný účet se blokuje, odpojí integrace a odvolají refresh tokeny. Skutečné odstranění účtu se tímto skriptem neopakuje automaticky. Nový účet vytvořený až po staré události se stejným číselným ID má ochranu podle času vytvoření.

Pseudonymy deníku se musí shodovat s pseudonymy obnovené sestavy. Proto se při obnově nesmí bez rozmyslu změnit jejich odvozovací klíč. Nečitelný řádek se vykáže číslem, ostatní události se dál vyhodnotí. Časové řazení a výběr poslední tréninkové události řeší i opakované udělení souhlasu, ale nelze je chápat jako rekonstrukci každého účelu souhlasu.

## Nový PostgreSQL cluster a synchronizační kurzor

GlucoBite používá uložené `change_txid` a `change_seq`; feed vpouští jen transakce pod vodoznakem, s výjimkou vlastního právě zapsaného obsahu. Obnova vysokých starých čísel do clusteru s nižším čítačem může skrýt obnovené řádky a nové změny před klientem. Je nutné porovnat nejvyšší obnovené hodnoty, nový transakční čítač a uložené kurzory; samotný úspěšný SQL import nestačí.

Projektový provozní postup počítá na novém clusteru s posunem epochy přes `pg_resetwal -e` po zastavení databáze. V projektu je uveden sandboxový důkaz na PostgreSQL 16; deklarovaná kontejnerová sestava zde používá PostgreSQL 15. Tato dokumentace sama průchod nespouštěla. **Ověřeno v projektové zkoušce dne 9. 11. 2026** podle `zkusebna/obnova_na_novy_server_2026_11_09_vysledek.md` (commit `0cac95330`, SHA-256 souboru `3fdf1487423b…`): na izolovaných serverech Zkušebny s vymyšlenými daty a backendem 1.54.2 prošlo 75 ze 75 kontrol. Compose vznikl ze vzoru `deploy/docker-compose.example.yml`, který v tomto commitu používá `postgres:15-alpine`. Bez posunu epochy nový telefon nedostal ze synchronizace žádnou z 288 obnovených glykémií a nový zápis dostal nižší `change_txid` než kurzor starého telefonu. S posunem, který provádějí veřejné skripty `deploy/stehovani/obnov_ze_zalohy.sh` a `rozbal.sh`, se obnovená i nová data synchronizovala. Posun až po startu backendu a novém zápisu nechal zápis z mezidobí pro telefon se starým kurzorem ztracený; krok proto patří před start backendu. Zkouška nepokrývá skutečný hardware, nginx s certifikátem, skutečnou aplikaci v telefonu (zastoupenou stejnými API voláními), práva bind mountu na Linuxu, zálohu z cronu ani `scripts/restore.sh`.

Oficiální PostgreSQL 15 popisuje `-e` jako nastavení epochy příštího ID transakce. Zároveň popisuje `pg_resetwal` jako zásah do WAL a řídicích údajů, vyžaduje zastavený server a shodnou hlavní verzi nástroje; nabízí `--dry-run`. Proto není přesné převzít tvrzení, že celý příkaz mění „jen epochu“ a nemá další provozní souvislosti. Podrobný zásah musí být nejprve ověřen v oddělené kopii, včetně návazného change-feedu. [Dokumentace PostgreSQL 15: pg_resetwal](https://www.postgresql.org/docs/15/app-pgresetwal.html), ověřeno 7. 10. 2026.

Při běžné obnově do původního clusteru se epochový zásah automaticky nepřidává. Před přístupem telefonů musí být prokázáno, že nové změny dostávají pořadí za obnovenými daty a že klient s předchozím kurzorem obdrží očekávané výsledky. Pro veřejné skripty `deploy/stehovani/` tuto zkoušku popisuje projektový záznam z 9. 11. 2026 výše. Zdrojové testy posunu epochy v `rozbal.sh` a `obnov_ze_zalohy.sh` popisuje [reference testů RUN9](../reference/provoz/deploy-testy-run9.md); dokumentace je nespouštěla. V revizi `a2f4d1a74` (25. 11. 2026, z níž byl nasazen backend 1.56.6, dnes je nasazený 1.56.11 ze Sestavy 1.0.0; `deploy/` není součástí obrazu backendu) `obnov_ze_zalohy.sh` po rozbalení `data/` vytvoří i složku `/app/logs` a srovná vlastníka obou složek na uživatele backendu; bez toho po obnově chyběl trvalý log backendu (výpis na standardní výstup běžel dál). Pro produkční `scripts/restore.sh`, který epochu sám neposouvá, a pro obnovu skutečné instalace zůstává obnova na nový cluster konkrétním otevřeným bodem provozního převzetí.

Zdrojové kotvy: `scripts/restore.sh`, `backend/scripts/prehraj_denik_odvolani.py`, `services/erasure_ledger.py`, `repositories/change_feed_keyset.py`, migrace `0070`; časově rozlišené provozní záznamy jsou v pracovní evidenci.

## Návrat po sloučení jídelních protokolů

[Jednorázová přestavba historie](prestavba-historie-jidel.md) archivuje starší duplicitní protokoly a přepojí návrhy na ponechaný řádek. Obnova proto musí řešit i původní vazby návrhů; samotná kopie tabulky protokolů není úplný návrat všech účinků tohoto zásahu.


Při kontrole příloh ověřte také skutečné dekódování známého testovacího obsahu. Čtecí kompatibilní režim může při jiném klíči vrátit původní šifrované bajty bez výjimky. Přesné chování popisuje [souborové úložiště](../technika/soubory-a-fotografie.md).

## Obnova konfigurace per na telefonu

Serverová kopie per se použije pouze do místně prázdného seznamu. Nepřenáší model pera ani nastavení automatických prostřiků. Výslovně uložený krok dávky se přenáší; krok odvozený pouze z neobnoveného modelu může vyjít jinak. Při přejímce nového telefonu ověřte podtyp, model, krok „Na pero“, náplň/jehlu a dostupnost správného vlastníka. Přesný rozsah, smazání a asynchronní meze má [technická kapitola zálohy per](../technika/pera-zaloha-a-barvy.md). Žádná skutečná obnova telefonu se při této dokumentaci neprovedla.

[Výmaz a koš](vymaz-a-kos.md) vysvětluje ochranu živého účtu po obnově, odložené značky a rozdíl mezi neexistující a neověřitelnou cestou.

## Co ještě ověřit po přehrání deníku

Úplný [výklad přehrávače](../technika/denik-odvolani.md) dokládá následující meze původní implementace:

- Pokud tombstone už aktivně platí, přehrání jej nepřidává a samo kvůli němu nemusí spustit dočištění artefaktů. Vedle plánu potlačení ověřte také evidované živé kopie a výsledek jejich samostatné úklidové větve.
- Pozdější regrant v deníku pouze zabrání novému potlačení; nezruší starý aktivní tombstone z obnovené DB. Posuďte skutečný výslovný souhlas a stav této druhé brány.
- U už neaktivního obnoveného účtu přehrávač znovu nevolá odpojení integrací ani odvolání refresh tokenů. Ověřte jejich skutečný stav samostatně.
- Při neověřené integritě deníku nestačí návratový kód 0. Čtečka vypisuje vadné řádky, ale nevaliduje všechny verze a hodnoty; současný zapisovač navíc nekontroluje délku os.write. Kontrolujte návaznost událostí a záznamy selhání, aniž byste přepsali nejnovější dochovanou kopii.

Tyto větve byly vykonány jen v dokumentačním nosiči nad syntetickými soubory. Reálné odpojování, oprava DB a nasazení provedeny nebyly.
