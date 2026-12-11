# Připravit zálohování a ověřit úplnou obnovu

[Provoz](README.md) · [Přesné druhy záloh](zalohy.md) · [Obnovovací pravidla](obnova.md) · [První server](../instalace/prvni-server.md) · [Výpadky](vypadky.md)

Postup je určen správci vlastní sestavy. Spojuje přípravu tří skriptů s přejímkou obnovy. Postup vychází ze zdrojového přezkumu; podmíněná NAS kopie provozní metriky je doplněna statickým čtením aktuálního skriptu. Záloha, NAS, dešifrování skutečných archivů ani obnova nebyly v tomto přezkumu provedeny. Dřívější izolované kontroly skriptů nepředstavují nové provozní případy.

## Rozhodnout, co má být obnovitelné

Sepište cílový rozsah a odpovědného správce: SQL DB, soubory uploadů, případný modelový registr, nejnovější deník odvolání, identita zdrojů/schématu, vlastní provozní konfigurace a všechny potřebné klíče. Metrika food_not_found je oddělený provozní agregát; její výpadek není totéž jako ztráta pacientské události. Naplánujte přípustnou ztrátu nových dat a dobu návratu podle skutečně zkoušeného postupu. Skripty samy nezaručují konkrétní RPO/RTO.

| Cesta | Příprava před prvním během | Očekávaný výsledek |
|---|---|---|
| Aplikační backup.sh | Běžící vlastní glucobite_db a glucobite, přístup Docker, volné místo a práva GB_BACKUP_BASE, log a již existující zapisovatelná potvrzenka | SQL gzip + upload tar, případné další části, až poté denní set_*.done |
| Kopie backup-to-nas.sh | Již dokončená aplikační sada, skutečný NFS/CIFS/SMB mount, správné UID/ACL, místo a důvěryhodná shell konfigurace | Ověřená kopie vybraných archivů a samostatná evidence; .done nepřenáší, food_not_found vybírá podmíněně podle vybrané značky a přítomnosti archivu |
| Serverový backup-server.sh | Rozhodnuté push/local, gpg/tar/gzip/rsync/sha256sum, ověřeně dostupné heslo mimo zálohovaný/cílový strom, zdroje a pracovní místo | Šifrované archivy stromu a volume, inventář, případná kopie HA záloh; nejsou společným živým DB snapshotem |

Pevná jména databáze/kontejnerů nejsou těmito proměnnými obecně nahrazena. Na jiném hostu připravte zkontrolované mapování. Shellové nas-copy/server-backup konfigurace jsou načítané příkazem source; patří do důvěryhodné správy, nikoli mezi libovolné přijaté dokumenty. Jejich skutečný soukromý obsah se při dokumentačním přezkumu nečte.

## Připravit plánování a kontrolu výsledku

1. Nastavte zdroje/cíle, volné místo, vlastnictví a izolaci druhé kopie. Pro NAS ověřte skutečný mount a zápis; místní složka pod podobným názvem nestačí. Pro local serverovou zálohu naplánujte další oddělený přenos: tato volba jej sama neprovede.
2. U šifrované serverové zálohy správce připraví a odděleně zálohuje heslo. Skript vyžaduje existující čitelný neprázdný soubor s právy 600/400 a alespoň 20 bajty po odstranění LF (nového řádku). Kontroluje textové umístění mimo zdroj/cíl; samo to není obecný důkaz absence symlinků nebo nezávislosti úložišť. Úspěšné zkušební šifrování/dešifrování uvnitř běhu neověřuje dostupnost oddělené kopie hesla po havárii.
3. Připravte soubory potvrzenek a logů pro účty, které budou úlohy skutečně spouštět. Backup skripty mohou dokončit archivy i bez aktualizace potvrzenky. Ověřte novější deník selhání společně se starým úspěchem. Mounty dohledu jsou samostatná příprava a mohou potřebovat nové vytvoření jeho kontejneru.
4. Naplánujte pořadí aplikační sada → kopie na NAS. Nefixujte do nového návodu domnělý existující cron: skripty úlohy samy nezaregistrují. Zapište vlastní plán, časové pásmo, účet, závislosti a postup hlášení. Původní cron nebyl při tomto přezkumu otevřen. Současný backup.sh navíc nemá vlastní flock; souběh jeho spuštění z různých cest je třeba řešit zvoleným provozním plánem. NAS/serverový skript může při nedostupném zámku pokračovat bez něj.
5. Pro první řízenou zkoušku na izolovaném syntetickém hostu jsou zdrojové vstupy z kořene vlastní kopie:

   ```bash
   bash scripts/backup.sh
   bash scripts/backup-to-nas.sh
   bash scripts/server/backup-server.sh
   ```

   Každý spusťte jen po splnění jeho vlastních podmínek, nikoli jako slepý společný blok. První vytváří data, druhý kopíruje a provádí retenci, třetí šifruje/archivuje a rovněž retencí maže vlastní staré adresáře. Žádný z těchto příkazů nebyl v tomto přezkumu vykonán.
6. Po každém kroku zkontrolujte návrat, konkrétní soubory a skutečný rozsah kontroly. Exit 0 při obsazeném NAS/server zámku může znamenat ukončení bez práce. Marker .server-backup vzniká už při tvorbě složky. Nové set_*.done znamená dokončenou denní skupinu, ne společný okamžik DB a souborů ani kryptografický manifest. Full serverové ověření čte celý dešifrovaný tar stream; quick pouze začátek. Ani jedno není obnovená aplikace.

U metriky `food_not_found` na NAS zvlášť ověřte, zda ji vybraná denní .done uváděla a zda konkrétní archiv dorazil. Neuvedená položka se nepřenáší; uvedený, ale chybějící zdroj nebo neúspěch samotné kopie vyvolá varování a hlavní kopie může pokračovat. Předchozí společná kontrola volné kapacity však zahrnuje i přítomnou vybranou metriku a při nedostatku místa zastaví celý běh. Nová potvrzenka NAS nemá samostatný údaj o úspěchu této metriky a sama jej nedokládá. [Přesný výběr a rozsah kontroly](zalohy.md#kopie-na-nas).

Aplikační SQL/tar archivy ani jejich NAS kopie nejsou těmito dvěma skripty dodatečně šifrované. Serverový encrypted=true se vztahuje k vytvořeným GPG archivům, ne automaticky k inventáři a kopii existujících HA záloh. Ochrana přístupu, geografické oddělení a ochrana druhé kopie před smazáním jsou samostatné vlastnosti cílové infrastruktury. NAS v téže budově je jiný rozsah než nezávislá vzdálená kopie.

## Připravit zkoušku obnovy

Použijte výhradně samostatnou VM nebo jinak prokazatelně oddělený host, syntetická data, vlastní DB/data a testovací klíče. Stejná pevná jména jako ve skriptu jsou přijatelná jen v této izolované sestavě. Pouhé spuštění druhého Compose ve stejném Docker contextu neizoluje dnešní container_name a porty. Zablokujte přístup k pacientským službám a skutečným doručovacím cílům, včetně případů, kdy obnovená DB obsahuje aktivní příznaky.

Před zálohou připravte známý syntetický deník, dávku, jídlo, přílohu, fotografii, vybraná nastavení a souhlas. Zaznamenejte obsah, vazby, původní časy a očekávání. Po vytvoření sady proveďte další syntetické změny, odvolání a smazání testovacího účtu. Uchovejte nejnovější testovací ledger mimo starý DB dump. Připravte také klientský stav se starým synchronizačním kurzorem. Toto jsou **naplánované scénáře**, v tomto přezkumu se neprováděly.

Odděleně ověřte dostupnost správných dešifrovacích klíčů. SHA či čitelný tar nestačí: musí být možné dekódovat známý obsah. Neshodný Fernet klíč může některou kompatibilní čtecí cestou vrátit původní šifrované bajty bez výjimky. Nepovažujte jen nenulovou délku za obnovenou fotografii.

Před návratem klientů oddělte tyto fáze. Schéma zachycuje pořadí kontroly; není záznamem vykonaného běhu.

```mermaid
flowchart LR
  A[Izolovaný host a vybraná sada] --> B[Integrita a klíče]
  B --> C[Čistá DB a přílohy]
  C --> D[Nejnovější deník odvolání]
  D --> E[Schéma a pořadí synchronizace]
  E --> F[Start aplikace]
  F --> G[Syntetická přejímka a protokol]
  B -->|chyba| X[Zastavit a určit příčinu]
  C -->|chyba| X
  D -->|nevyřešený stav| X
  E -->|neprokázáno| X
  G -->|nesoulad| X
```

## Obnovovací průchod v odděleném prostředí

1. Zapište, zda jde o původní PostgreSQL cluster, nebo zcela nový cluster. Zachovejte vybranou sadu a nedotčený stav před zkouškou. Ověřte plnou integritu gzip/GPG a očekávané části; NAS .done nepřenáší a jeho přítomnost nemůže být podmínkou, kterou kopírovací skript splnil.
2. Zastavte aplikační procesy, které mohou zapisovat, a nepouštějte zatím klienty ani integrační plánovače. Samotný dotaz skriptu „Je backend zastavený?“ tento stav nezjišťuje. V adresáři docker izolované sestavy je zdrojově odpovídající přípravný krok:

   ```bash
   docker compose --env-file ../.env stop glucobite
   ```

   Ověřte skutečné zastavení a cílový cluster. Zastavení backendu neznamená zastavení DB ani všech externích klientů.
3. Pro čistý import je v kořeni izolované kopie zdrojový vstup:

   ```bash
   bash scripts/restore.sh /absolutni/cesta/testovaci-sada.sql.gz
   ```

   Cesta je zástupná. Skript nemá dry-run a po dvou yes ukončuje DB spojení, zahazuje pevně pojmenovanou DB a importuje SQL. Používá pipefail a ON_ERROR_STOP, **ne jednu společnou transakci celého importu**. Chyba může zanechat částečnou DB; nepřekládejte ji jako návrat původního stavu. Důvod a nový čistý cíl vyřešte před opakováním. Obecné chování psql a odlišný single-transaction režim vysvětluje [PostgreSQL 15 SQL Dump](https://www.postgresql.org/docs/15/backup-dump.html); tento režim zde není implementován.
4. Obnovte odpovídající uploads, případný modelový registr a testovací konfiguraci/klíče do připravených oddělených mountů při stále zastavené aplikaci. Archiv uploads je už tar.gz a rozbaluje se jednou. **Ukázkový docker exec do kontejneru glucobite z výpisu restore.sh nefunguje, když je tento kontejner zastavený.** Použijte zkontrolované servisní prostředí nebo hostitelskou obnovu do správného bind mountu; kvůli samotnému taru nespouštějte bez rozmyslu aplikační startup. Jednorázovou kontejnerovou variantu je třeba ověřit jako samostatný návrh, není to již vykonaný projektový postup.
5. Živý nejnovější ledger nepřepisujte starou archivní kopií. Kopie rozbalte bokem, případně připravte explicitní sloučení. Při původním pseudonymizačním klíči vyhodnoťte ledger z odděleného servisního prostředí s cílovou DB podle [obnovy](obnova.md#denik-odvolani-a-smazanych-uctu). CLI samo potřebuje DB a nastavení, nikoli běžící HTTP aplikaci. Nanečisto bez --zaloha pouze čte; --zaloha již vytváří tabulky a --ostre bez něj je odmítnuto. Po opravě proveďte další kontrolu a vyřešte všechny relevantní seznamy; návrat 0 není automaticky úplná náprava.
6. Nový cluster posuďte před návratem telefonů zvlášť. Uložené change_txid/change_seq, nový transakční vodoznak a staré klientské kurzory musí zachovat očekávané pořadí. Původní sandboxový postup s pg_resetwal -e byl doložen na PostgreSQL 16. Na PostgreSQL 15 ze vzoru compose jej prošla projektová zkouška z 9. 11. 2026 s vymyšlenými daty, nikoli skutečná instalace ([obnova](obnova.md)). Nástroj zasahuje WAL/řídicí údaje, musí mít stejný major a zastavený server; není správné popsat celý příkaz jako změnu „jen epochy“. [PostgreSQL 15 pg_resetwal](https://www.postgresql.org/docs/15/app-pgresetwal.html). V produkční cestě přes `restore.sh` tento zásah není automatickým krokem běžné obnovy. Veřejné skripty `deploy/stehovani/obnov_ze_zalohy.sh` a `rozbal.sh` jej provedou samy, když jsou nejvyšší obnovená čísla transakcí aspoň tak vysoká jako aktuální. Jejich zdrojové testy popisuje [reference testů RUN9](../reference/provoz/deploy-testy-run9.md).
7. Před startem porovnejte kód a skutečné schéma. Teprve poté spusťte aplikační proces; startup může znovu provést migraci a spustí plánované úlohy. U syntetické zkoušky musí izolace od skutečných služeb stále platit.
8. Ověřte tři backendové kontroly, skutečné dekódování souborů, počty/vazby/obsah, správný účet, souhlasy a blokace, report a neplatnost odvolaného odkazu, nový zápis a change-feed na klientu se starým kurzorem. Otestujte také změny, které byly v DB po starší záloze, a jejich vědomě očekávanou ztrátu či samostatné vyrovnání. Neukládejte nové reálné léčebné události kvůli testu.
9. Nakonec ověřte samostatný dohled, relevantní připojení, čas nového měření a telefonní oprávnění/pozadí/oznámení. Obnova serverové DB nevrací všechny lokální preference či neodeslané události telefonu. Bezpečný úklid syntetické sestavy proveďte až po uložení protokolu a podle výslovně ověřeného cíle.

## Vyhodnotit a uchovat důkaz

Protokol obsahuje identitu a otisky archivů, skutečné komponentové verze/image digesty/OS, major DB a migrační hlavy, role klíčů bez jejich hodnot, čas poslední zálohy a nejnovějšího ledgeru, dosažené kroky, očekávané vs skutečné výsledky, dobu obnovy, rozdíly a rozhodnutí správce. Nepište prosté „restore OK“, pokud selhala příloha, odvolání nebo sync. Neúspěšný krok zůstává konkrétní mezí a nevrací automaticky celý stav před pokusem.

Při selhání nepřipojujte klienty k částečnému výsledku. Uchovejte ověřený vstup a neúspěšný výsledek odděleně, určete chybnou fázi a připravte nový čistý cíl. Opakování restore.sh znovu zahazuje DB; není to pokračování od posledního úspěšného SQL řádku. Návrat starého image po aktualizaci není obnovení databáze, souborů, ledgeru ani jejich klíčů.

Celá procedura zůstává zdrojovým návrhem do provedení na izolované sestavě. Není důkazem právě existující zálohy, skutečně doručeného poplachu nebo zotavitelnosti produkčního serveru. [Matice výpadků](vypadky.md) zachycuje i odlišné následky sítí, cloudů, tokenů, oprávnění, času a hodinek.
