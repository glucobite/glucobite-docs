# Zálohy a jejich skutečný rozsah

[Individuální funkce a pravidla trezoru server–NAS](../technika/server-nas-zalohy.md)

[Provoz](README.md) · [Obnova](obnova.md) · [Zdraví serveru](zdravi-serveru.md) · [Dohled systému](../dohled/system.md)

Vlastník: provozní správce. Vydání: [snímek V1](../zmeny/vydani.md). Ověření: zachovaný původní přezkum tří zálohovacích skriptů; aktuální doplnění NAS kopie provozní metriky je doloženo pouze statickým čtením. Aplikační backup.sh má navíc 71 izolovaných kontrol se syntetickými soubory. Nebyla provedena skutečná záloha, připojení NAS, dešifrování soukromých archivů ani obnova.

Samostatná [záloha pro Raspberry Pi na USB](../instalace/raspberry-pi-a-usb-zalohy.md#usb-zaloha-co-je-navod-a-co-bylo-opravdu-vyzkouseno) je skript vložený do nového projektového návodu. Není jedním ze tří níže ověřených provozních skriptů. Jeho projektová zkouška používala soubor jako náhradní disk, nikoli fyzickou flashku; výpis `pg_restore -l` není úplná obnova a DB s tarem netvoří společnou transakci.

## Co patří k obnovitelné sestavě

Databázový dump obsahuje řádky a schéma; neobsahuje samotné soubory fotografií a lékařských dokumentů. K obnově potřebujete rovněž odpovídající uploady, použité šifrovací klíče, konfiguraci a identitu sestavení. Registr modelů je další samostatný adresář. Deník odvolání souhlasů stojí mimo DB, aby stará záloha nevrátila člověka do zpracování, které později odmítl.

| Cesta | Co vytvoří | Co její úspěch nedokládá |
|---|---|---|
| `scripts/backup.sh` | Komprimovaný SQL dump, uploady, případný modelový registr, deník odvolání a uložená metrika nenalezených potravin; denní značka sady | Obnovení dat, zálohu šifrovacích klíčů ani atomický společný okamžik DB a souborů |
| `scripts/backup-to-nas.sh` | Kopii vybrané denní sady na síťové úložiště | Nový databázový dump; zašifrování kopírovaných SQL a tar souborů |
| `scripts/server/backup-server.sh` | Šifrované archivy adresářového stromu serveru a Docker svazků, provozní inventář a kopii HA záloh | Konzistentní živou databázi jen z archivu jejího svazku; šifrování úplně každého doprovodného souboru |

Všechny skripty mají konkrétní předpoklady autorovy serverové sestavy. Obsahují názvy kontejnerů, adresáře a konfigurace. Před použitím na jiné instanci je nutné ověřit mapování; tento přehled není dokladem přenositelnosti beze změn.

## Aplikační sada

`backup.sh` bere dump příkazem `pg_dump` z databázového kontejneru. Od R9-2 (backend 1.55.0) si hned na začátku nastaví `umask 077`, takže nové soubory zálohy vznikají jen pro vlastníka bez ohledu na umask cronu nebo nasazení. Zapnuté `pipefail` brání tomu, aby úspěšný gzip zakryl selhání dumpu. Soubor nejprve vzniká jako `.part`; před přejmenováním skript zkouší gzip, velikost alespoň 1 000 B a závěrečnou značku dokončeného dumpu v posledních 4 096 rozbalených bajtech.

Uploady balí z `/app/data/uploads`. Pokud existuje `/app/data/model-registry`, zahrne jej. Pokud existuje soubor `erasure_ledger.jsonl`, pořídí jeho kopii a zabalí ji zvlášť. Sonda rozlišuje skutečnou nepřítomnost od selhání přístupu; při nejasném výsledku nevznikne dokončovací značka. U kopie deníku odstraní nedokončený poslední řádek bez koncového nového řádku. Taková právě zapisovaná událost se v této sadě nemusí objevit.

Současný skript zahrnuje také uložený agregát food_not_found.json. Chyba jeho čtení/komprese dovolí pokračovat bez něj; chyba sondy nebo přejmenování zastaví celý běh. Neprovádí flush počítadel backendu ani validaci JSON. Archiv se kopíruje do místních kalendářních větví. NAS jej také může převzít jako volitelnou část vybrané dokončené denní sady podle pravidel níže. [Přesné stavy sady a této metriky](aplikacni-zaloha.md).

Teprve po všech povinných částech vznikne `set_<razítko>.done`. Obsahuje názvy a velikosti souborů. Není kryptografickým podpisem ani SHA-256 manifestem. Soubory mají stejné razítko, ale vznikají postupně za běhu aplikace. To je seskupení souborů, nikoli společný databázový a souborový snapshot.

Denně se ponechává nejvýše 30 souborů každého vzoru. V neděli vznikají týdenní kopie a první den měsíce měsíční kopie; pro ty se ponechává nejvýše 12 souborů na vzor. Týdenní/měsíční větev kopíruje archivy, ne denní `.done` značku. Retence podle jednotlivých vzorů není kontrola úplnosti všech historických sad. Chyby rotace se potlačují, takže ani nová potvrzenka negarantuje dodržení počtů. Značka denní sady navíc může zůstat i po neúspěšné týdenní nebo měsíční kopii.

Potvrzenku `backup_status.json` skript přepíše jen tehdy, když již existuje a je zapisovatelná. Hotová sada proto může existovat i bez nové potvrzenky. Neúspěšný zápis logu rovněž nezastaví zálohu. Samotné úspěšné ukončení procesu se nemá zaměňovat za vyplněný dohled.

### Nastavení aplikační sady

| Proměnná | Účel a změna |
|---|---|
| `GB_BACKUP_BASE` | Kořen denních/týdenních/měsíčních souborů; přesun vyžaduje místo a práva. |
| `GB_BACKUP_LOG` | Souborový log; pokud není zapisovatelný, zůstane výstup procesu. |
| `GB_BACKUP_STATUS` | Potvrzenka pro dohled; její cesta musí odpovídat připojenému datovému adresáři. |

Výchozí jména kontejnerů a databáze nejsou těmito třemi proměnnými parametrizovaná. Soubory `.sql.gz` a `.tar.gz` vznikají komprimované, bez dalšího šifrování tímto skriptem; přístup k adresáři a k přenosové cestě proto patří do ochrany dat.

## Kopie na NAS

NAS skript nejprve načte volitelný shellový konfigurační soubor. Ten je spustitelnou konfigurací pro shell, nikoli pasivním JSON. Zkontroluje mount, rozpoznaný síťový typ NFS/CIFS/SMB, zápis malého zkušebního souboru a zdrojový adresář. Neznámý nebo místní souborový systém odmítá, aby neoznačil kopii na stejný disk za druhé úložiště.

Přednost má nejnovější značka `.done` podle názvu. DB a uploady musí mít její razítko. Modelový archiv je volitelný podle přítomnosti souboru; deník je povinný, pokud jej značka uvádí. Archiv `food_not_found_<razítko>.json.gz` se vybírá jen tehdy, když je jeho přesné jméno v prvním sloupci této značky a soubor ve zdrojové složce existuje. Pokud jej značka neuvádí, přeskočí se. Pokud jej uvádí, ale soubor chybí, skript pouze varuje a pokračuje bez této metriky. Starší větev bez .done metriku nevybírá. Obsah značky tedy není obecně porovnán se všemi velikostmi a všemi vyjmenovanými částmi. Bez značek má skript ve výchozím stavu zapnutou starší větev, která bere nejnovější soubory jednotlivých druhů samostatně. Tu lze zakázat `NAS_COPY_ALLOW_LEGACY=0`.

Stáří zdrojového dumpu odvozuje z razítka v názvu. Výchozí limit je 6 **celých** hodin, chyba až při překročení. Dělení na hodiny je celočíselné; přesnost není jedna sekunda. Předběžná kontrola místa přidává přibližně 10 % k velikostem vybraných archivů; zahrne i přítomný vybraný archiv nenalezených potravin. Nedostatek místa proto může zastavit celou kopii ještě před přenosem. Teprve při následném kopírování této metriky je neúspěch copy_one jen varováním: DB a uploady se tím nezneplatní. Nelze tedy tvrdit, že jakákoli potíž metriky nikdy neovlivní celý běh.

Nová kopie jde do `.part`, kontroluje velikost a gzip a pak se přejmenuje. Volitelný SHA-256 se porovnává při nové kopii; u deníku je tento režim vynucen, pokud je nástroj dostupný. **Již existující cíl stejné velikosti a platného gzip se přeskočí před touto SHA-256 větví.** Zapnutí volby proto není důkazem, že byl při daném běhu hash znovu porovnán u všech přeskočených souborů.

Výchozí retence je 14 souborů na každý archivní vzor, nyní také na `food_not_found_*.json.gz`. Potvrzenka NAS kopie neobsahuje samostatnou velikost ani příznak úspěchu této metriky; její přenos ověřte podle konkrétního souboru a relevantních zpráv běhu. Značka `.done` se na NAS touto cestou nekopíruje. Pro obnovu z NAS proto ověřte shodu razítek a úplnost očekávaných částí samostatně. Potvrzenka kopie obsahuje velikosti DB/uploadů/modelového registru a počty kopírovaných/přeskočených souborů; velikost deníku se do ní nepřidává.

| Nastavení | Výchozí význam | Dopad změny |
|---|---|---|
| `NAS_COPY_CONF` | Soubor s volbami shellu | Načítá se před dalšími výchozími hodnotami. |
| `NAS_COPY_SRC`, `NAS_COPY_MOUNT`, `NAS_COPY_DEST` | Zdroj, skutečný mount, cílová podsložka | Musejí ukazovat na správnou instanci a síťové úložiště. |
| `NAS_COPY_KEEP` | 14 souborů na vzor | Retence archivů; nikoli počet úplných sad. |
| `NAS_COPY_MAX_SRC_AGE_HOURS` | 6 celých hodin | Maximální přijaté stáří zdroje. |
| `NAS_COPY_ALLOW_LEGACY` | 1 | Povolení cesty bez dokončovací značky. |
| `NAS_COPY_VERIFY_SHA256` | 0 | Hash nově kopírovaných archivů; omezení přeskočení výše. |
| `NAS_COPY_LOCK`, `GB_LOCK_DIR` | Zámek souběžného spuštění | Pokud nelze použít flock/zámek, skript může pokračovat bez něj. |
| `NAS_COPY_LOG`, `NAS_COPY_STATUS`, `NAS_COPY_FAILURES` | Log, potvrzenka, deník selhání | Různé soubory; starý úspěch a novější selhání se mají číst společně. |
| `NAS_COPY_PING_URL` | Prázdno | Volitelný koncový ping; URL může obsahovat tajemství. Chyba pingu neruší hotovou kopii. |

## Šifrovaná záloha serveru

Režim `push` zapisuje na ověřený síťový mount, režim `local` do místního adresáře a síťový typ odmítá. Případný následný přenos z místního adresáře na oddělené úložiště je další cesta, nikoli součást samotné volby `local`.

Skript požaduje existující neprázdný soubor hesla s právy 600/400 a délkou nejméně 20 bajtů po odstranění nových řádků. Kontroluje textovou cestu mimo zdrojový a cílový strom. Před balením vyzkouší zašifrování a dešifrování malého vzorku a přesnou shodu. Heslo a jeho oddělená dostupná záloha jsou nutné pro budoucí obnovu.

Archivy používají symetrické GPG AES-256. Režim ověření `full` dešifruje celý stream a čte seznam taru; `quick` kontroluje jen neprázdný začátek do 1 MiB a gzip značku. Ani full není spuštění obnovené aplikace. Výchozí kontrola cíle porovnává SHA-256; přenos má tři pokusy, po neúspěchu čeká 30 sekund.

Adresářový archiv používá `--one-file-system` a výjimky pro vybrané cache, aplikační zálohy, `.venv` a `node_modules`. Docker svazky se archivují zvlášť přes dočasný kontejner s připojením pouze pro čtení. Služby se tímto skriptem nezastavují. Návrat taru 1 se zapisuje jako varování a dovolí pokračovat; soubory měněné za běhu mohou být uvnitř nekonzistentní. Logický DB dump má proto vlastní roli.

Inventář Dockeru, mountů a cronu je uložen samostatně. HA zálohy se kopírují tak, jak existují; skript je dodatečně nešifruje. Pole `encrypted=true` tedy popisuje vytvořené archivy, ne automaticky všechny soubory cílového dne.

| Nastavení | Význam |
|---|---|
| `SERVER_BACKUP_CONF` | Načítaná shellová konfigurace; musí být důvěryhodná. |
| `SERVER_BACKUP_MODE`, `SERVER_BACKUP_NAS`, `SERVER_BACKUP_LOCAL_DIR` | `push`/`local` a příslušný cíl. |
| `SERVER_BACKUP_DOCKER_ROOT`, `SERVER_BACKUP_HA` | Zdrojový strom a složka existujících HA záloh. |
| `SERVER_BACKUP_TMP` | Pracovní šifrované archivy a ověřovací výstupy; potřebuje volné místo. |
| `SERVER_BACKUP_PASSFILE`, `SERVER_BACKUP_GNUPGHOME` | Heslo a pracovní konfigurace GPG; heslo nesmí být zveřejněno ani ztraceno s jedinou kopií dat. |
| `SERVER_BACKUP_VERIFY`, `SERVER_BACKUP_DEST_SHA256` | Výchozí `full` a `1`; změna snižuje nebo mění rozsah skutečné kontroly. |
| `SERVER_BACKUP_MIN_FREE_MB`, `SERVER_BACKUP_MIN_TAR_BYTES` | Výchozí 5 000 MB a 1 000 000 B. Zná-li minulou velikost, odhad místa nahradí hodnotou 150 % minulého objemu. |
| `SERVER_BACKUP_KEEP_DAYS` | Výchozí 14 pro push, 3 pro local; mažou se staré datumové adresáře s markerem vytvoření. |
| `SERVER_BACKUP_EXCLUDES` | Vlastní seznam nahrazuje výchozí adresářové výjimky, společné globální výjimky zůstávají. |
| `SERVER_BACKUP_LOG`, `SERVER_BACKUP_STATUS`, `SERVER_BACKUP_FAILURES`, `SERVER_BACKUP_LOCK`, `GB_LOCK_DIR` | Provozní evidence a koordinační zámek. Potvrzenka se přepisuje jen při zapisovatelném existujícím souboru. |

Marker `.server-backup` vzniká už při vytvoření cílové struktury. Slouží pro rozpoznání vlastního adresáře při retenci, **není značkou úspěšného dokončení všech archivů**.

<a id="verejne-rozlozeni-glucobite-py"></a>
## Veřejné rozložení `deploy/`: záloha, aktualizace a obnova

Pro instalaci podle `deploy/README.md` (Compose `deploy/docker-compose.yml`, `.env` v kořeni repa) existuje samostatná cesta, oddělená od `backup.sh` výše. Popis vychází jen ze čtení zdroje na HEAD `c23642ff8`; dokumentátor nic nespouštěl. Jednotlivé funkce pomocníka `deploy/glucobite.py` a jeho testů P2 popisuje [reference pomocníka vlastního serveru](../reference/provoz/deploy-glucobite.md) (HEAD `bee0ab97b`). Zdrojové testy denní zálohy `zaloha.sh` a posunu epochy při obnově popisují [testy RUN9 pomocníka, obnovy a záloh](../reference/provoz/deploy-testy-run9.md), testy z Run7 a RUN8 včetně zálohy `data/` přes kontejner backendu [provozní testy](../reference/provoz/deploy-testy-provoz.md); dokumentátor je nespouštěl.

- `python3 deploy/glucobite.py backup [--cil SLOŽKA] [--dny N]` ověří `.env`, compose, `deploy/stehovani/zaloha.sh`, `docker` a `bash` a pak zavolá `zaloha.sh`. Ten uloží `glucobite-<datum>.dump` (`pg_dump -Fc`) a `glucobite-data-<datum>.tar.gz` s obsahem `/app/data`, zabaleným uvnitř kontejneru backendu. Oba soubory vznikají jako `.tmp` a na konečné jméno se přejmenují až po kontrole `pg_restore -l` a `tar -tzf`, které musí najít aspoň jednu položku. Při chybě smaže jen své dva rozpracované soubory. Výchozí cíl je `zalohy/` v kořeni repa a ponechává se 14 dní. Přepínač `--pripojeno CESTA` (nic nezapíše, když disk není připojený) má jen přímo spuštěný `zaloha.sh`; `glucobite.py backup` předává jen `--cil` a `--dny`. Společný `spolecne.sh` nastavuje `umask 077`. `.env` se nezálohuje; nástroj radí uložit ho jednou zvlášť offline.
- `python3 deploy/glucobite.py update [--verze ZNAČKA] [--dohled] [--jen-ukaz]` odmítne repo se změněnými sledovanými soubory. Od RUN10 B (`b1fae5e01`, 13. 11. 2026, ZK-2; přečteno na HEAD `087d726fa`) odmítne bez `--verze` i repo, které po minulém `update --verze` zůstalo na značce vydání (odpojený HEAD, `git symbolic-ref -q HEAD` selže): skončí kódem 2 ještě před zálohou, nic nezmění a poradí `update --verze <znacka>` a výpis značek. Teprve pak provede sedm kroků: zálohu, uložení stávajícího obrazu pod značkou `pred-aktualizaci`, `git fetch --tags` a `git checkout` (bez značky `git pull --ff-only`), build, `up -d`, `alembic upgrade head` (až 12 pokusů) a kontrolu `/api/v1/version-info` uvnitř kontejneru. Při chybě nic samo nevrací; jen vypíše příkazy návratu a upozorní, že po migraci je k návratu potřeba i záloha databáze. `--jen-ukaz` kroky pouze vypíše. Commit `94be2cb83` (20. 11. 2026) přidal výpis postupu návratu i po úspěšné aktualizaci a v ukázce `--jen-ukaz`; návrat kódu je `git reset --keep <stará verze>` (repozitář zůstane na větvi, další `update` proběhne normálně), s `--dohled` se schová a při návratu vrací i obraz dohledu `glucobite-dohled`. Na odpojeném HEAD hláška STOP nově radí `git checkout main` a nový `update`, nebo `update --verze <znacka>`. V revizi `a2f4d1a74` (25. 11. 2026, revize backendu 1.56.6, nasazeného do 2. 12. 2026; `deploy/` není součástí obrazu backendu) `update` po zálohovacím kroku zkopíruje dnešní zálohu ještě pod jménem `zalohy/pred-aktualizaci-<datum>-<HHMM>.dump` a `zalohy/pred-aktualizaci-data-<datum>-<HHMM>.tar.gz`; noční záloha téhož dne ji nepřepíše, rotace `zaloha.sh` ji nesmaže a postup návratu ji jmenuje. Když kopie selže, `update` jen upozorní a pokračuje; kopii po čase smaže správce ručně. Po úspěšné aktualizaci vypíše značku, na které server běží (`git describe --tags --always`, značky vydání `sestava-X.Y.Z`), sám spustí `doctor` (jen čte; jeho výsledek hotovou aktualizaci neshodí) a když najde starý obraz nginx ve vlastní kopii `deploy/docker-compose.yml`, nabídne u terminálu opravu jako `doctor --oprav`; bez terminálu jen upozorní. V repozitáři od 26. 11. 2026 si `update` do `zalohy/pred-aktualizaci-obraz.txt` zapíše, z jaké verze kódu je schovaný obraz `pred-aktualizaci`. Když další `update` nic nového nestáhne a schovaný obraz je ze starší verze, ponechá ho a postup návratu vypíše na tu starší verzi. Bez záznamu (první aktualizaci na tuto verzi ještě řídí starý pomocník) porovná ID obrazů `pred-aktualizaci` a `latest` a verzi pro návrat vezme z `ORIG_HEAD`, jinak poradí `git reflog`. Když cokoli z toho nejde zjistit, postupuje jako dřív. Po `up -d` `update` restartuje nginx, dokud vlastní kopie `deploy/nginx.conf` zjišťuje adresu backendu jen při startu ([Instalace](../instalace/README.md)). Od 7. 12. 2026 (revize `d1c8b141b` a `902195e52`; obsahuje je Sestava 1.0.0, vydaná 8. 12. 2026) `update` po aktualizaci u terminálu nabídne obě opravy nginx, obraz ve vlastní kopii `deploy/docker-compose.yml` i zjišťování adresy backendu ve vlastní kopii `deploy/nginx.conf`, každou zvlášť s odpovědí a/n. Když na serveru je obraz dohledu a `update` běží bez `--dohled`, zeptá se u terminálu „Aktualizovat i dohled? (a/n)“; bez terminálu jen upozorní a dohled nemění. Existující kopii `zalohy/pred-aktualizaci-*` nepřepíše: druhá kopie v téže minutě dostane jméno se sekundami. Když `update` nic nového nestáhne, kopii zálohy nedělá a postup návratu jmenuje zálohu z minulé skutečné aktualizace, kterou si zapsal do `zalohy/pred-aktualizaci-zaloha.txt`. Bez terminálu vypisuje pomocník po řádcích, takže jeho hlášky jsou ve výpisu ve stejném pořadí jako v terminálu.
- `bash deploy/stehovani/obnov_ze_zalohy.sh <dump> <data.tar.gz>` obnoví denní zálohu na nový nebo znovu nainstalovaný server. Podle návodu ve skriptu předpokládá `.env` z offline zálohy (ne nově vytvořený) a postavený, ale ještě nespuštěný backend; když v `.env` chybí šifrovací klíče nebo heslo databáze, zastaví se (hodnoty nevypisuje). Kódem 10 bez jakékoli změny skončí, když databáze nového serveru není prázdná (bez `--prepsat-db`) nebo kód nezná schéma zálohy. `--prepsat-db` napřed uloží pojistku a databázi nahradí. Po `pg_restore` a rozbalení `data/` (od commitu `a2f4d1a74` z 25. 11. 2026 srovná vlastníka i u `logs/`) posune epochu transakcí, je-li potřeba (viz [obnova](obnova.md), oddíl o novém PostgreSQL clusteru), spustí `alembic upgrade head` a `over.sh --bez-manifestu`. Programy Python, které `obnov_ze_zalohy.sh` a `over.sh` předávají kontejneru backendu (`pomocnik.py`, `over_sifrovani.py`), popisují [skripty stěhování](../reference/provoz/deploy-stehovani.md). Stejný krok epochy dostal i stěhovací `rozbal.sh`.

Projektový záznam Zkušebny z 9. 11. 2026 (`zkusebna/obnova_na_novy_server_2026_11_09_vysledek.md`) hlásí na izolovaných serverech s vymyšlenými daty 75 / 75 kontrol: bez posunu epochy nová aplikace neviděla obnovené záznamy a nový zápis dostal nižší číslo, než si pamatoval telefon; s posunem obojí prošlo. Jde o převzatý výsledek na backendu 1.54.2 (běh 9. 11. 22:34–22:41, commit `0cac95330`), nikoli o obnovu skutečné instalace ani o běh dokumentátora. Záznam sám jako neověřené uvádí skutečné Pi, mini PC, NAS a VPS, nginx s certifikátem, skutečnou aplikaci v telefonu, práva bind mountu na Linuxu a `zaloha.sh` spouštěný z cronu nebo Plánovače úloh. Podrobnosti uvádí [obnova](obnova.md).

## Kontrola před spoléháním na zálohu

Správce musí znát vybranou sadu, její čas, rozsah souborů a umístění klíčů. Zkontroluje dokončení, novější deník selhání, gzip/šifrovací integritu a dostupnost druhé kopie. Teprve [izolovaná obnova](obnova.md) prokazuje, že konkrétní data, přílohy a návaznosti lze opravdu použít. Čerstvá potvrzenka sama tento poslední důkaz neposkytuje.

[Praktická příprava záloh a obnovy](backup-obnova-pruchod.md) doplňuje počáteční plán, oprávnění, samostatné vstupy skriptů a kontrolu každého výsledku. Skripty samy nezakládají vlastní cron; nový čtenář musí doložit svůj plán a odlišit dokončenou sadu od ukončení bez práce při obsazeném zámku.

Zdrojové kotvy: `scripts/backup.sh`, `scripts/backup-to-nas.sh`, `scripts/server/backup-server.sh`; pravidla čtení stavů v `backend/main.py` a `admin-dashboard/app/backup_status.py`.

Čteč dohledu nepovažuje chybějící velikost za stejnou chybu jako přítomnou nulu. U serverové zálohy navíc nevynucuje verified=full a stejný čerstvý popisek používá i pro quick. [Výklad potvrzenek](../technika/dohled-provozni-potvrzenky.md) byl ověřen se syntetickými soubory; samotná zelená věta nenahrazuje kontrolu konkrétní sady.
