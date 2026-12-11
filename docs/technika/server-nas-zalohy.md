# Server–NAS: kopie, šifrované archivy a trezor

[Reference všech 31 funkcí](../reference/provoz/server-nas-zalohy.md) · [Technická příručka](README.md) · [Přesný provozní rozsah záloh](../provoz/zalohy.md) · [Průchod zálohou a obnovou](../provoz/backup-obnova-pruchod.md)

Tento výklad doplňuje čtyři skripty: šifrovanou zálohu serveru, kopii aplikační sady na NAS, místní přisypávání do trezoru na NAS a zachovanou zamítnutou pull variantu. Vysvětluje jejich stavové a chybové návaznosti. Nepotvrzuje, který skript dnes běží v konkrétním cronu nebo Plánovači úloh.

Zdroj byl celý bezpečně přečten 5. listopadu 2026. Žádný zálohovací příkaz, SSH, konfigurace, klíč, log, DB, NAS, síť, GPG nebo obnova nebyly spuštěny či použity jako skutečný vstup. Pevné soukromé účty, adresy a cesty se neopisují. Dříve přijatý provozní výklad a jeho omezené důkazy zůstávají v platnosti ve svém rozsahu; nejde o nové vykonání starých kontrol.

## Čtyři cesty mají odlišný výsledek

| Zdroj | Co vlastní tělo připravuje | Důležité oddělení |
| --- | --- | --- |
| `scripts/server/backup-server.sh` | šifrované archivy stromu serveru a Docker volumes, inventář a kopii existujících HA záloh | `push` a `local` mění cíl; název helperu `push_to_nas` sám neznamená síťový přenos |
| `scripts/backup-to-nas.sh` | kopii vybrané denní aplikační sady do NAS adresáře | nevytváří nový DB dump; vlastní hlavní zálohu nevolá |
| `scripts/nas/vault-sync.sh` | místní kopii ze zdrojové složky NAS do jiné složky, s `--ignore-existing` | tento přenosový příznak není WORM ani ověření ACL, exportů a nepřístupnosti úložiště |
| `scripts/nas/pull-from-server.sh` | zdrojově zachovaný přenos přes SSH ze serveru | současná hlavička jej označuje jako zamítnutý od 3. září 2026; zde se neuvádí postup jeho nasazení |

Konfigurace těchto skriptů se může načítat jako shellový soubor. Není to pasivní JSON: při skutečném běhu skriptu se jeho obsah může vykonat. Tento přezkum žádný takový konfigurační soubor neotevřel. Zdrojové defaulty nejsou dokladem skutečného mountu, hesla, účtu, exportu nebo plánované úlohy.

## Zámek, úspěch a potvrzenka jsou různé věci

Skripty zkoušejí `flock` a společný soubor zámku. Obsazený použitelný zámek vede k ukončení s nulovým stavem **bez nové práce**. Když nástroj nebo soubor zámku nelze použít, zdroj může pokračovat bez něj. Volba záložního jména podle UID také sama nezaručuje společnou serializaci běhů různých uživatelů. Funkce pro jednotlivé kopie nepřidávají vlastní zámek.

Serverová záloha a NAS kopie oddělují log, úspěšnou `STATUS_FILE` a `FAIL_FILE` s posledním ohlášeným výsledkem. Funkce `fail` zapisuje důvod a končí s kódem 1. Nezapisuje přitom úspěšnou potvrzenku. Ne každé neošetřené ukončení shellu však musí projít helperem `fail`; deník není univerzální zachycení všech chyb.

Zápis logu, deníku a závěrečné potvrzenky je na více místech best-effort. Kopie tak může skončit bez nové potvrzenky. `denik_uspech` se na konci zkusí zapsat i tehdy, když vlastní zápis `STATUS_FILE` selhal. Proto se při posouzení čtou konkrétní soubory, jejich čas a rozsah, nikoli pouze návrat 0 nebo jedna zelená věta. Přímé přepsání JSON souboru není atomická společná transakce s daty zálohy.

NAS skripty používají jiný závěr: globální `FAILED` začne na 1 a teprve konec hlavní cesty jej změní na 0. EXIT handler `finish` zkouší odpovídající externí ping, pokud je nastavená URL a dostupný nástroj. Chyba pingu nezneplatní již provedenou kopii. Při ukončení kvůli obsazenému zámku se handler odregistruje, takže tento běh úspěchem nezakrývá cizí dosud běžící práci.

## Šifrovaná záloha serveru

Přijatý [výklad serverové zálohy](../provoz/zalohy.md) rozlišuje `push` do rozpoznaného síťového systému a `local` do místního adresáře. Helpery v této referenci nejsou samostatná instalace celé cesty.

Hlavní tělo provádí brány pro soubor hesla, nástroje, cíl a volné místo a zkoušku malého šifrovacího vzorku. Umístění souboru hesla kontroluje textovými cestovými podmínkami. Neověřuje samostatně, že existuje dostupné a správné oddělené escrow; to výslovně zůstává činností správce. Čtení zdroje není nové potvrzení bezpečnosti zvolených parametrů GPG ani obnovitelnosti skutečného hesla.

`tar_to_gpg` zachytí návrat taru a GPG odděleně. Při chybě GPG vrací 20; při tar kódu jiném než 0 nebo 1 vrací 21. Tar 1 dovolí pokračovat s evidovaným varováním. Takový archiv může obsahovat soubor měněný za běhu a není konzistentní zálohou živého PostgreSQL. Funkce dočasně mění `errexit`; ve skutečném těle nevypíná `pipefail`, i když komentář obě vlastnosti spojuje.

`verify_archive` má dvě různé úrovně. Přesné `quick` čte jen první část dešifrovaného proudu do 1 MiB a gzip značku; vlastní stav dešifrovací pipeline nevyhodnotí. Jiná hodnota režimu vede do plné větve, která vyžaduje úspěch dešifrování i čtení seznamu taru. Ani úplné čtení proudu neobnovuje DB, neporovnává vrácené řádky a nestartuje obnovený server.

`push_to_nas` ověřuje jeden soubor přes dočasné jméno a přejmenování. Má tři pokusy; po každém neúspěchu čeká 30 sekund, včetně třetího. Samotný `rsync` v tomto helperu nemá vlastní přenosový timeout. Globální volba určí porovnání hashe. Hotový dříve přejmenovaný archiv se při pozdějším selhání jiné části automaticky nevrací; celá sada nemá společnou atomickou transakci.

Inventář a existující HA zálohy se nešifrují dodatečně stejně jako vytvořené tar/GPG archivy. Marker cílového denního adresáře vzniká už při přípravě struktury a není dokladem dokončení. Retence později vybírá datumové adresáře s markerem podle zdrojového `find -mtime`; neúspěch jejich mazání může zůstat jen poznámkou. Zdrojové `encrypted=true` se proto nesmí vyložit jako šifrování všech doprovodných souborů nebo jako nová zkouška obnovy.

## Kopie aplikační sady na NAS

Provozní pravidla výběru `.done`, povinných DB/uploadů a podmíněného ledgeru či metriky jsou již uvedená v [kopii na NAS](../provoz/zalohy.md). Nové individuální karty je propojují s helpery; staré případy metriky se znovu nespouštěly.

`newest` vybírá podle názvu v pořadí C locale, ne podle mtime. `stamp_epoch_from_name` zkusí první datový substring převést přes `date` v pásmu procesu. Výsledná hlavní brána pracuje s celými hodinami a výchozí mezí 6. Posouzení budoucnosti provádí až nad tímto celočíselným výsledkem; jemnější rozdíl než celá hodina tedy není samostatnou sekundovou kontrolou.

`copy_one` má dvě úspěšné cesty. Existující soubor shodné velikosti a s platným gzip se přeskočí ještě před volitelným SHA-256, i když je kontrola hashe zapnutá. Nová kopie postupuje přes `.part`, velikost, gzip, případný hash a přejmenování. `LAST_SIZE`, `COPIED` a `SKIPPED` jsou globální výsledky; přímý caller je nesmí ztratit v subshellu. Nejde o obecný důkaz totožného obsahu všech přeskočených souborů.

Tentýž návrat 1 má podle calleru jiný dopad: povinná DB nebo uploads cesta končí přes `fail`, zatímco chyba vlastní kopie provozní metriky může jen varovat. Přítomná metrika však už předtím vstupuje do společné kapacitní brány. Nelze tedy tvrdit, že jakýkoli problém metriky nikdy nezastaví běh.

Retence ponechává výchozích 14 souborů **na vzor**, nikoli 14 prokazatelně kompletních sad. Značka `.done` se touto cestou nepřenáší a potvrzenka nemá samostatný výsledek každé volitelné položky. Toto je jiná politika než denní adresáře serverové zálohy a než stáří souborů v trezoru.

<a id="calc-nas-vault-freshness-retention"></a>

## CALC-NAS-VAULT-FRESHNESS-RETENTION — čerstvost a retence trezoru

**Druh:** vlastní technické rozhodovací pravidlo. Není klinickým algoritmem, doložením bezpečnosti úložiště ani schválením retenční lhůty. Vlastníkem je hlavní tělo `scripts/nas/vault-sync.sh`, nikoli nově vymyšlená funkce. Čtené zdrojové větve jsou 210–367; [log, finish a fail](../reference/provoz/server-nas-zalohy.md) jsou pomocné vazby.

Vstupy jsou nakonfigurované zdrojové a cílové cesty, soubory a jejich mtime, současný epochový čas, marker, výsledky nástrojů a volby `GB_VAULT_MAX_AGE_HOURS` (20), `GB_VAULT_KEEP_DAYS` (370) a `GB_VAULT_MIN_FREE_MB` (5000). Jde o výchozí hodnoty zdroje, nikoli zjištěné nastavení konkrétního NAS. Cesty a účty zůstávají symbolické. Parametry nemají v hlavním těle úplný obecný validační kontrakt pro libovolné chybné konfigurace.

1. Skript zkontroluje zdroj a vztah cest, připraví cíl a pokusí se vytvořit marker. Textové kontroly vnoření a ověření fyzické shody nejsou obecný audit všech symlinků, ACL a exportů. Změřená neprázdná volná kapacita pod minimem zastaví přenos; chybějící měření nemá stejnou vlastní stop větev.
2. Místní `rsync` používá `--ignore-existing` a nepoužívá mazání podle zdroje. Stávající jméno tím při této kopii nepřepíše, ale kód samostatně nevynucuje WORM ani nepřístupnost cíle jiným oprávněným procesům. Nepřidává vlastní seznam úplné sady `.done` ani výluku všech `*.part` souborů.
3. Po úspěšném přenosu následuje úklid odpovídajících tečkových dočasných souborů pomocí `find -mtime +1`. To ještě není hlavní dlouhodobá retence.
4. V cíli vybere nejnovější `glucobite_*.sql.gz` podle mtime. Neexistence takového souboru je chyba. `AGE_H` vypočítá jako celočíselný rozdíl epochových sekund dělený 3600. Chyba nastane až při `AGE_H > MAX_AGE_HOURS`; rovnost projde. Není zde samostatné odmítnutí budoucího mtime. **20 hodin je mez stáří souboru, nikoli timeout skriptu nebo přenosu.**
5. Pro `*.sql.gz` a `*.tar.gz`, které vrátí výběr `find -mtime -2`, se provede `gzip -t`. Počet špatných souborů větší než nula je chyba. Samostatná brána nevyžaduje kladný počet testů a nepotvrzuje úspěšnost každého procesu `find`. `*.gpg` se nerozšifrovávají a zálohy HA `*.tar` tímto gzip testem neprocházejí.
6. Až potom přichází retence. **Přítomnost markeru řídí mazání, nikoli povolení celé kopie nebo závěrečného úspěchu.** Když vytvoření markeru selhalo, retence se přeskočí s poznámkou. S markerem se vybírají všechny soubory kromě jeho jména pomocí `find -mtime +KEEP_DAYS`, ne jen čtyři archivní vzory. Přesné chování je podle tohoto predikátu; není to sekundově přesná lhůta. Následuje pokus odstranit prázdné podadresáře. Neúspěchy mazání jsou best-effort a nemusí zablokovat konec.
7. Teprve závěr nastaví `FAILED=0` pro EXIT handler. Číslo `FILES_TOTAL` však bylo získáno před retencí, takže nejde o čerstvý počet souborů po mazání. Úspěšný konec dokládá jen tuto zdrojovou cestu s jejími kontrolami a omezeními.

Z tohoto pravidla neplyne kompletní sada odpovídajících DB/uploadů/ledgeru, dešifrovatelný každý starší GPG soubor, správná registrace Plánovače úloh, nezměnitelnost celé druhé kopie ani obnova serveru. Zdrojová čerstvost 6 hodin v `backup-to-nas.sh` a cílová čerstvost 20 celých hodin v trezoru nejsou stejná brána. Zamítnutý pull má ještě jinou přenosovou a retenční větev; není aliasem této karty.

### Ruční hraniční příklady — NOT_EXECUTED

- **VAULT-RULE-EX-01:** syntetické stáří 20 h 59 min dává v celých hodinách 20 a při prahu 20 projde; 21 celých hodin už neprojde. Nejde o vykonaný běh ani přesný maximální čas operace.
- **VAULT-RULE-EX-02:** budoucí mtime může dát záporné stáří, které není větší než 20. Samotná tato brána tedy nepotvrzuje skutečný nedávný vznik dat.
- **VAULT-RULE-EX-03:** vytvoření markeru hypoteticky selže, ostatní vlastní brány projdou. Retence se neprovede, ale tato absence sama nezakáže závěrečné `FAILED=0`.
- **VAULT-RULE-EX-04:** čerstvý DB gzip je platný, odpovídající uploads chybí a starší GPG soubor není v gzip kontrole. Zelený závěr stále není doklad úplné obnovitelné sady.

## Nastavení trezoru podle role

| Proměnná | Co skutečně ovlivňuje |
| --- | --- |
| `GB_VAULT_CONF` | volitelný čitelný shellový konfigurační soubor; jeho obsah se zde neotvíral |
| `GB_VAULT_SRC`, `GB_VAULT_DEST` | místní zdroj a cíl; bezpečné skutečné cesty nelze odvodit jen ze jména skriptu |
| `GB_VAULT_LOCK`, `GB_LOCK_DIR` | zámek a jeho adresář; při nedostupnosti může běh pokračovat bez něj |
| `GB_VAULT_LOG` | soubor provozního logu; zápis je best-effort |
| `GB_VAULT_PING_URL` | volitelný koncový ping; skutečná URL může obsahovat tajemství a neopisuje se |
| `GB_VAULT_MARKER` | jméno markeru pro rozhodnutí o retenci; samo nepotvrzuje dokončenou kopii |
| `GB_VAULT_RSYNC`, `GB_VAULT_CURL` | použité programy; skript kontroluje jejich dostupnost podle konkrétní větve |
| `GB_VAULT_MAX_AGE_HOURS`, `GB_VAULT_KEEP_DAYS`, `GB_VAULT_MIN_FREE_MB` | čerstvost, retenční výběr a kapacitní brána; výchozí hodnoty 20/370/5000 mají odlišné jednotky a význam |

Názvy proměnných pro historický pull vysvětluje reference ve zdrojovém kontextu. Nejsou zde doporučením zřizovat jeho účet, klíč, SSH důvěru nebo plánovanou úlohu.

## Co má správce ověřit odděleně

Pro vlastní přejímku se musí oddělit konkrétní produkovaná sada, její přenos, výsledek každé kontroly, dostupnost oddělených klíčů a skutečná izolovaná obnova. Pouhý restart, výpis seznamu dumpu, úspěšný `rsync` nebo chybějící chybová hláška tento poslední krok neprovede. Projektový záznam `docs/self-host/NAVOD-SYNOLOGY-NAS.md` z 5. listopadu 2026 je jiný datovaný rozsah a není zkouškou těchto čtyř provozních skriptů ani obnovením kompletního serveru.

Vlastní zdrojové čtení nevykonalo žádný příkaz ani 31 individuálních příkladů z reference. Čtyři příklady pravidla trezoru jsou rovněž ruční. Přijaté širší provozní důkazy a původní izolované kontroly zůstávají zachované; jejich čísla se zde nepřičítají jako nové výsledky.
